Slug: sqlite_write_lock
Date: 2026/11/29
Category: Python
Tags: python, sqlite, concurrency
Summary: Несколько процессов пишут в один файл SQLite. WAL снимает блокировки с читателей, но не с писателей, а multiprocessing.Lock зависает навсегда, если владелец умер. Решение — файловая блокировка fcntl.flock плюс threading.Lock.
Title: SQLite, несколько процессов и почему WAL сам по себе не спасает

Небольшой агент работает в несколько процессов с одним файлом SQLite.
Внутри части процессов есть ещё и потоки.

## Что сломалось {#problem}

Запись защищал `multiprocessing.Lock`. Это POSIX-семафор, у которого нет
владельца: если процесс умирает, держа блокировку, её никто не отпустит.
Остальные писатели ждут вечно. Однажды процесс упал посреди записи, и агент
встал целиком.

## Почему WAL не хватает {#wal}

Режим `PRAGMA journal_mode=WAL` убирает блокировки с читателей: они читают
снимок и не мешают писателю. Но писатель в базе по-прежнему один. Если
транзакция начинается с чтения и потом переходит к записи, а базу в этот
момент уже изменил другой писатель, SQLite сразу возвращает `SQLITE_BUSY`
и не ждёт `busy_timeout`.

Поэтому писателям всё равно нужна общая очередь. Требование к ней одно:
блокировка должна сниматься сама, когда процесс умирает.

## Файловая блокировка {#flock}

Такое свойство есть у `flock` на файловом дескрипторе. Ядро снимает её при
закрытии дескриптора, в том числе когда процесс убит. В Python это
`fcntl.flock` из стандартной библиотеки.

Для потоков одного процесса добавлен `threading.Lock`: потоки ждут друг друга
в памяти, а не опрашивают файл. Порядок захвата у писателя: поток, файл,
транзакция. Читатели работают без блокировок.

```python
import fcntl
import os
import threading
import time
from collections.abc import Generator
from contextlib import contextmanager
from pathlib import Path

_LOCK_FILE_MODE = 0o600
_RETRY_DELAY_S = 0.05
_THREAD_LOCK = threading.Lock()


class DbWriteLockTimeoutError(TimeoutError):
    pass


def _acquire_file_lock(*, fd: int, deadline: float) -> None:
    while True:
        try:
            fcntl.flock(fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
            return
        except BlockingIOError:
            if time.monotonic() >= deadline:
                raise DbWriteLockTimeoutError from None
            time.sleep(_RETRY_DELAY_S)


@contextmanager
def db_write_lock(*, sqlite_path: Path, timeout_s: float) -> Generator[None, None, None]:
    lock_path = sqlite_path.with_name(f"{sqlite_path.name}.lock")
    deadline = time.monotonic() + timeout_s

    if not _THREAD_LOCK.acquire(timeout=timeout_s):
        raise DbWriteLockTimeoutError

    fd: int | None = None
    try:
        lock_path.parent.mkdir(parents=True, exist_ok=True)
        fd = os.open(lock_path, os.O_CREAT | os.O_RDWR, _LOCK_FILE_MODE)
        _acquire_file_lock(fd=fd, deadline=deadline)
        yield
    finally:
        if fd is not None:
            fcntl.flock(fd, fcntl.LOCK_UN)
            os.close(fd)
        _THREAD_LOCK.release()
```

`LOCK_NB` делает попытку неблокирующей, поэтому у ожидания есть общий дедлайн
с потоковой блокировкой. Блокируется отдельный файл `app.db.lock`, а не сама
база: так блокировка не пересекается с внутренними блокировками SQLite.

Запись выглядит так:

```python
import sqlite3
from contextlib import closing

with db_write_lock(sqlite_path=DB_PATH, timeout_s=10.0):
    with closing(sqlite3.connect(DB_PATH)) as conn, conn:
        conn.execute("UPDATE counter SET v = v + 1")
```

## Проверка {#check}

Четыре процесса по четыре потока, каждый поток делает 50 инкрементов через
чтение и запись. Ожидаемое значение счётчика — 800, получено 800. Процесс,
убитый через `os._exit` с захваченной блокировкой, не мешает следующему
писателю: блокировка берётся сразу.

## Ограничения {#limits}

- `flock` работает только в пределах одной машины. На сетевых файловых
  системах вроде NFS полагаться на него нельзя, но и SQLite там не место.
- Блокировка сериализует писателей. Если записей много и они долгие, это
  повод уходить с SQLite, а не усложнять блокировки.
- Альтернатива без внешнего файла — начинать запись с `BEGIN IMMEDIATE`
  и задавать `busy_timeout`. Внешняя блокировка проще, когда писатели
  разбросаны по коду и не все транзакции под контролем.
