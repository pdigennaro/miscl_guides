# Transactions, Concurrency and Locking

This guide is about what happens when more than one thing touches the database at the same time. It starts with the single-session basics (what `BEGIN`, `COMMIT`, `ROLLBACK` and `SAVEPOINT` really promise, how clients and drivers decide where a transaction starts, what an error does to a transaction, which DDL can be rolled back) and then moves to concurrency: the isolation levels, every classic anomaly reproduced with two real concurrent sessions, MVCC internals, serialization failures and retry loops, row and table locks, lock queues, deadlocks, advisory locks, and the patterns that use all of this in practice (job queues with `SKIP LOCKED`, hot counters, idempotency keys, check-then-insert races, sequence gaps). It ends with SQLite's very different, file-level locking model.

Neighbouring topics live in sibling guides: `INSERT ... ON CONFLICT`, `MERGE` and `RETURNING` in depth are in [Modifying data](07-modifying-data.md); unique, foreign-key and check constraints in [Data types, tables and constraints](02-data-types-tables-and-constraints.md); how indexes affect which rows get locked and how `EXPLAIN` works in [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md); transaction control inside procedures and triggers in [Views, functions, procedures and triggers](12-views-functions-procedures-and-triggers.md); `VACUUM` tuning, monitoring and backups in [Security, administration and operations](13-security-administration-and-operations.md). The sample schema is described in [the sample database](00-sample-database.md).

> **Every example was run.** PostgreSQL 19.0 is the primary dialect; MySQL 8.4.13 (InnoDB), MariaDB 11.4.14 and SQLite 3.55.0 are shown where they differ. All outputs are real, copied from the runs, and psql shows NULL as `(null)`. Concurrent demos were driven by a small Python script that feeds two (or more) psql, mysql or sqlite3 processes and prints what each one returns, in the order it happened. Process IDs, transaction IDs, thread IDs, timings and benchmark numbers will be different on your machine. SQL Server 2025 and Oracle 23ai snippets are marked `(not run)`.

## Table of Contents

1. [What a transaction guarantees: ACID, concretely](#1-what-a-transaction-guarantees-acid-concretely)
2. [Starting and ending transactions; autocommit](#2-starting-and-ending-transactions-autocommit)
3. [Savepoints](#3-savepoints)
4. [Errors inside a transaction](#4-errors-inside-a-transaction)
5. [Transactional DDL](#5-transactional-ddl)
6. [Isolation levels and the anomalies they prevent](#6-isolation-levels-and-the-anomalies-they-prevent)
7. [MySQL and MariaDB InnoDB: how they differ](#7-mysql-and-mariadb-innodb-how-they-differ)
8. [MVCC internals](#8-mvcc-internals)
9. [Serialization failures and retry loops](#9-serialization-failures-and-retry-loops)
10. [Row-level locks](#10-row-level-locks)
11. [Table-level locks, lock queues and timeouts](#11-table-level-locks-lock-queues-and-timeouts)
12. [Deadlocks](#12-deadlocks)
13. [Inspecting locks and blocked sessions](#13-inspecting-locks-and-blocked-sessions)
14. [Advisory locks](#14-advisory-locks)
15. [Optimistic versus pessimistic concurrency control](#15-optimistic-versus-pessimistic-concurrency-control)
16. [Concurrency patterns](#16-concurrency-patterns)
17. [Long-running and idle transactions](#17-long-running-and-idle-transactions)
18. [Two-phase commit](#18-two-phase-commit)
19. [SQLite locking](#19-sqlite-locking)
20. [Common pitfalls](#common-pitfalls)
21. [Cheat sheet](#cheat-sheet)
22. [Official references](#official-references)

---

## 1. What a transaction guarantees: ACID, concretely

A transaction is a group of statements that the database treats as one unit. The four ACID properties are often recited as slogans; here is what each one means in terms you can observe.

| Property | What it promises | What actually provides it (PostgreSQL / InnoDB) | What it does NOT promise |
|---|---|---|---|
| **Atomicity** | Either every change in the transaction becomes visible, or none does. | Every row version is tagged with the transaction ID that created it; an aborted transaction's versions are simply never visible (PostgreSQL). InnoDB applies changes in place and undoes them from the undo log on rollback. | That your *application* side effects (emails, HTTP calls) are undone. |
| **Consistency** | A transaction moves the database from one state that satisfies all declared constraints to another. | Constraints (`CHECK`, `UNIQUE`, `FOREIGN KEY`, `NOT NULL`, exclusion constraints) checked per statement or at commit (`DEFERRABLE`). | Business rules you never declared. "At least one doctor on call" is only enforced if you make the database enforce it (section 6.5). |
| **Isolation** | Concurrent transactions do not see each other's partial work, to a degree set by the isolation level. | MVCC snapshots plus locks; Serializable Snapshot Isolation (SSI) at `SERIALIZABLE` in PostgreSQL. | That the result equals *some* serial order, unless you run at `SERIALIZABLE`. |
| **Durability** | Once `COMMIT` returns, the change survives a crash or power loss. | The commit record is written to the write-ahead log (WAL in PostgreSQL, redo log in InnoDB) and flushed to disk before `COMMIT` returns. | Survival of a disk failure (that is what replicas and backups are for). |

A worked example. The shop schema has no money-moving table, so this guide creates its own:

```sql
CREATE TABLE accounts (
    account_id  integer PRIMARY KEY,
    owner       text    NOT NULL,
    balance     numeric(12,2) NOT NULL CHECK (balance >= 0)
);
INSERT INTO accounts VALUES (1, 'Alice', 500.00), (2, 'Bruno', 100.00);

-- a transfer that succeeds
BEGIN;
UPDATE accounts SET balance = balance - 200 WHERE account_id = 1;
UPDATE accounts SET balance = balance + 200 WHERE account_id = 2;
COMMIT;
SELECT * FROM accounts ORDER BY account_id;
```

```text
CREATE TABLE
INSERT 0 2
BEGIN
UPDATE 1
UPDATE 1
COMMIT
 account_id | owner | balance 
------------+-------+---------
          1 | Alice |  300.00
          2 | Bruno |  300.00
(2 rows)
```

Now a transfer that breaks a constraint half way. The credit to Bruno succeeds, the debit from Alice violates `CHECK (balance >= 0)`:

```sql
BEGIN;
UPDATE accounts SET balance = balance + 400 WHERE account_id = 2;
UPDATE accounts SET balance = balance - 400 WHERE account_id = 1;
COMMIT;
SELECT * FROM accounts ORDER BY account_id;
```

```text
BEGIN
UPDATE 1
ERROR:  new row for relation "accounts" violates check constraint "accounts_balance_check"
DETAIL:  Failing row contains (1, Alice, -100.00).
ROLLBACK
 account_id | owner | balance 
------------+-------+---------
          1 | Alice |  300.00
          2 | Bruno |  300.00
(2 rows)
```

Two things to notice. First, atomicity: Bruno's +400 is gone, even though that statement itself succeeded. Second, the `COMMIT` reported `ROLLBACK`: in PostgreSQL a transaction that hit an error can only be rolled back, and `COMMIT` on it quietly does a rollback (section 4). Code that checks only "did COMMIT raise an exception?" will miss this; check the command tag or let the driver raise on the earlier error.

Durability is controlled by settings you should know exist:

```sql
SHOW synchronous_commit;
SHOW fsync;
```

```text
 synchronous_commit 
--------------------
 on
(1 row)

 fsync 
-------
 on
(1 row)
```

| Engine | Setting (safe default) | Relaxed value and its effect |
|---|---|---|
| PostgreSQL | `synchronous_commit = on` | `off`: `COMMIT` returns before the WAL flush. A crash can lose the last few hundred milliseconds of commits, but never corrupts data. Can be set per transaction (`SET LOCAL synchronous_commit = off`) for low-value writes. |
| PostgreSQL | `fsync = on` | `off`: a crash can corrupt the whole cluster. Never in production. |
| MySQL/InnoDB | `innodb_flush_log_at_trx_commit = 1`, `sync_binlog = 1` (both 1 here) | `2` or `0`: up to about a second of commits lost on OS crash or power loss. |
| SQLite | `PRAGMA synchronous = FULL` (2) | `NORMAL` is safe from corruption in WAL mode but may lose the last commits on power loss. |

---

## 2. Starting and ending transactions; autocommit

### 2.1 The statements

| Purpose | PostgreSQL | MySQL / MariaDB | SQLite | Standard |
|---|---|---|---|---|
| Start | `BEGIN` / `START TRANSACTION` | `START TRANSACTION` / `BEGIN` | `BEGIN [DEFERRED \| IMMEDIATE \| EXCLUSIVE]` | `START TRANSACTION` |
| Start with options | `BEGIN ISOLATION LEVEL REPEATABLE READ, READ ONLY` | `START TRANSACTION READ ONLY` (level via `SET TRANSACTION` first) | not applicable | `START TRANSACTION ISOLATION LEVEL ...` |
| Commit | `COMMIT` / `END` | `COMMIT` | `COMMIT` / `END` | `COMMIT [WORK]` |
| Roll back | `ROLLBACK` / `ABORT` | `ROLLBACK` | `ROLLBACK` | `ROLLBACK [WORK]` |
| Commit and start a new one with the same characteristics | `COMMIT AND CHAIN` | `COMMIT AND CHAIN` | no | `COMMIT AND CHAIN` |
| Consistent snapshot taken at start | at first statement (lazily) | `START TRANSACTION WITH CONSISTENT SNAPSHOT` (otherwise at first read) | at first read | |

`COMMIT` or `ROLLBACK` with no open transaction is harmless but warns in PostgreSQL:

```sql
COMMIT;
ROLLBACK;
```

```text
WARNING:  there is no transaction in progress
COMMIT
WARNING:  there is no transaction in progress
ROLLBACK
```

Transaction characteristics can be set at the start, just after the start, or as session defaults:

```sql
BEGIN READ ONLY;
UPDATE accounts SET balance = 0;
ROLLBACK;

START TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ WRITE;
SHOW transaction_isolation;
COMMIT AND CHAIN;            -- commits, and the new transaction is again REPEATABLE READ
SHOW transaction_isolation;
COMMIT;
SHOW transaction_isolation;  -- back to the session default
```

```text
BEGIN
ERROR:  cannot execute UPDATE in a read-only transaction
ROLLBACK
START TRANSACTION
 transaction_isolation 
-----------------------
 repeatable read
(1 row)

COMMIT
 transaction_isolation 
-----------------------
 repeatable read
(1 row)

COMMIT
 transaction_isolation 
-----------------------
 read committed
(1 row)
```

`SET TRANSACTION` must come before the first query of the transaction, because that is when the snapshot is taken:

```sql
SET SESSION CHARACTERISTICS AS TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SHOW default_transaction_isolation;
BEGIN;
SHOW transaction_isolation;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SHOW transaction_isolation;
SELECT 1;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
COMMIT;
```

```text
SET
 default_transaction_isolation 
-------------------------------
 repeatable read
(1 row)

BEGIN
 transaction_isolation 
-----------------------
 repeatable read
(1 row)

SET
 transaction_isolation 
-----------------------
 serializable
(1 row)

 ?column? 
----------
        1
(1 row)

ERROR:  SET TRANSACTION ISOLATION LEVEL must be called before any query
ROLLBACK
```

(`SHOW` does not count as a query for this purpose; `SELECT 1` does.) In PostgreSQL the server-wide default is the `default_transaction_isolation` setting; `default_transaction_read_only` and `default_transaction_deferrable` exist too, and all three can be set per database or role with `ALTER DATABASE/ROLE ... SET`.

MySQL has three scopes: `SET TRANSACTION ...` (next transaction only), `SET SESSION TRANSACTION ...` and `SET GLOBAL TRANSACTION ...`. The read-only error in MySQL 8.4:

```sql
START TRANSACTION READ ONLY;
UPDATE accounts SET balance = 0;
ROLLBACK;
```

MySQL 8.4:

```text
ERROR 1792 (25006) at line 10: Cannot execute statement in a READ ONLY transaction.
```

### 2.2 Autocommit: where does a transaction start?

Outside an explicit `BEGIN`, every SQL database runs each statement in its own transaction: if the statement succeeds it is committed immediately, if it fails it is rolled back. This is **autocommit**. Whether you are in autocommit mode is decided by the *client* (psql, a driver, an ORM) as much as by the server, which is why "my change disappeared" and "my table is locked by an idle connection" are such common bugs.

PostgreSQL has no server-side autocommit switch; psql emulates "autocommit off" by sending `BEGIN` before your first statement:

```sql
\set AUTOCOMMIT off
UPDATE accounts SET owner = 'Alice M.' WHERE account_id = 1;
SELECT pg_current_xact_id_if_assigned() IS NOT NULL AS in_tx;
ROLLBACK;
\set AUTOCOMMIT on
SELECT owner FROM accounts WHERE account_id = 1;
```

```text
UPDATE 1
 in_tx 
-------
 t
(1 row)

ROLLBACK
 owner 
-------
 Alice
(1 row)
```

A PostgreSQL detail that surprises people: several statements sent in **one query string** (the simple query protocol, as `psql -c "a; b"` does) run in a single implicit transaction. If any fails, all are rolled back:

```sh
psql -c "INSERT INTO accounts VALUES (3, 'Chiara', 50); SELECT 1/0;"
psql -c "SELECT count(*) FROM accounts"
```

```text
INSERT 0 1
ERROR:  division by zero
 count 
-------
     2
(1 row)
```

With separate `-c` options each statement is its own transaction, so the insert survives:

```sh
psql -c "INSERT INTO accounts VALUES (3, 'Chiara', 50)" -c "SELECT 1/0;" -c "SELECT count(*) FROM accounts" -c "DELETE FROM accounts WHERE account_id=3"
```

```text
INSERT 0 1
ERROR:  division by zero
 count 
-------
     3
(1 row)

DELETE 1
```

MySQL does have a server-side switch, the session variable `autocommit` (default 1). With `autocommit = 0` the first statement silently opens a transaction that stays open until `COMMIT`, `ROLLBACK`, or any statement that causes an implicit commit (section 5). Here session A turns autocommit off, updates a row, and session B does not see it until A runs an unrelated `CREATE TABLE`, which commits A's pending update as a side effect. A's later `ROLLBACK` has nothing left to undo:

The MySQL demos in this guide use the same `accounts` table, created in MySQL as `CREATE TABLE accounts (account_id int PRIMARY KEY, owner varchar(40) NOT NULL, balance decimal(12,2) NOT NULL CHECK (balance >= 0))` with both balances at 300.00.

MySQL 8.4 (two sessions; `A>` and `B>` show who ran what, see section 6.2 for the notation):

```text
A> SET autocommit = 0;
A> UPDATE accounts SET balance = balance - 50 WHERE account_id = 1;
B> SELECT * FROM accounts;
+------------+-------+---------+
| account_id | owner | balance |
+------------+-------+---------+
|          1 | Alice |  300.00 |
|          2 | Bruno |  300.00 |
+------------+-------+---------+
A> CREATE TABLE audit_log (id int PRIMARY KEY);
B> SELECT * FROM accounts;
+------------+-------+---------+
| account_id | owner | balance |
+------------+-------+---------+
|          1 | Alice |  250.00 |
|          2 | Bruno |  300.00 |
+------------+-------+---------+
A> ROLLBACK;
A> SELECT * FROM accounts;
+------------+-------+---------+
| account_id | owner | balance |
+------------+-------+---------+
|          1 | Alice |  250.00 |
|          2 | Bruno |  300.00 |
+------------+-------+---------+
-- cleanup
A> UPDATE accounts SET balance = 300 WHERE account_id = 1; COMMIT; DROP TABLE audit_log;
```

The defaults of common clients and drivers (check your version's documentation; these are the documented defaults as of late 2026):

| Client / driver | Default | How a transaction starts | Notes |
|---|---|---|---|
| psql | autocommit | explicit `BEGIN` | `\set AUTOCOMMIT off` makes psql send `BEGIN` for you. |
| mysql / mariadb CLI | autocommit (`autocommit=1`) | `START TRANSACTION` or `SET autocommit=0` | |
| sqlite3 CLI | autocommit | `BEGIN` | |
| psycopg 2 and 3 (Python) | **not** autocommit | implicit `BEGIN` before the first statement | Nothing is saved until `conn.commit()`; an idle connection sits "idle in transaction". `conn.autocommit = True` or `with conn.transaction():` (psycopg 3). |
| Python `sqlite3` | legacy mode: implicit `BEGIN` before DML only | `autocommit=True/False` parameter since Python 3.12 | Demonstrated below. |
| mysql-connector-python, PyMySQL | **not** autocommit | server `autocommit=0` set at connect | |
| JDBC | autocommit | `conn.setAutoCommit(false)` | Commit with `conn.commit()`. |
| Go `database/sql` | autocommit | `db.BeginTx` returns a `*sql.Tx` | Statements on `db` (not `tx`) may run on a different pooled connection. |
| node-postgres (`pg`) | autocommit | `BEGIN` on a checked-out `client` | Sending `BEGIN` through `pool.query` may put the statements on different connections. |
| SQLAlchemy 2.x | begins implicitly ("commit as you go") | `with engine.begin():` or `conn.commit()` | |
| Django | autocommit | `transaction.atomic()` | Nested `atomic()` blocks become savepoints. |
| SQL Server (server default) | autocommit | `BEGIN TRANSACTION` | `SET IMPLICIT_TRANSACTIONS ON` changes it. |
| Oracle | no autocommit | every DML starts a transaction implicitly | DDL commits implicitly. SQL*Plus has `SET AUTOCOMMIT`. |

The Python `sqlite3` module is a good illustration of how much the driver decides. This script was run with Python 3.13 against a copy of the shop database:

```python
# file: py_sqlite_tx.py -- how Python's sqlite3 module manages transactions
import sqlite3, sys
print(sys.version.split()[0], sqlite3.sqlite_version)
DB = 'py.db'

legacy = sqlite3.connect(DB)                    # default: legacy transaction control
print('autocommit attr:', legacy.autocommit, '| isolation_level:', repr(legacy.isolation_level))
legacy.execute("UPDATE products SET stock = stock - 1 WHERE product_id = 9")
print('in_transaction after UPDATE:', legacy.in_transaction)   # an implicit BEGIN was issued
legacy.close()                                   # closing without commit() discards the change

check = sqlite3.connect(DB)
print('stock after close without commit:', check.execute(
    "SELECT stock FROM products WHERE product_id = 9").fetchone()[0])

pep249 = sqlite3.connect(DB, autocommit=False)   # Python 3.12+: always inside a transaction
print('in_transaction right after connect:', pep249.in_transaction)
pep249.close()

auto = sqlite3.connect(DB, autocommit=True)      # Python 3.12+: you issue BEGIN yourself
auto.execute("BEGIN IMMEDIATE")
auto.execute("UPDATE products SET stock = stock - 1 WHERE product_id = 9")
auto.execute("ROLLBACK")
print('in_transaction after explicit ROLLBACK:', auto.in_transaction)

with sqlite3.connect(DB) as conn:                # the context manager commits or rolls back,
    conn.execute("UPDATE products SET stock = 8 WHERE product_id = 9")   # but does NOT close
print('stock:', check.execute("SELECT stock FROM products WHERE product_id = 9").fetchone()[0])
```

```text
3.13.18 3.55.0
autocommit attr: -1 | isolation_level: ''
in_transaction after UPDATE: True
stock after close without commit: 8
in_transaction right after connect: True
in_transaction after explicit ROLLBACK: False
stock: 8
```

(`-1` is the constant `sqlite3.LEGACY_TRANSACTION_CONTROL`.) The rule of thumb for every driver: know whether you are in a transaction after each call, keep transactions short, and always end them, including on error paths (a `try/finally` or a context manager).

---

## 3. Savepoints

A savepoint marks a point inside a transaction that you can roll back to without abandoning the whole transaction. `RELEASE` forgets the savepoint (its changes stay part of the enclosing transaction; nothing is committed yet).

```sql
BEGIN;
INSERT INTO accounts VALUES (3, 'Chiara', 75.00);
SAVEPOINT before_bonus;
UPDATE accounts SET balance = balance + 1000 WHERE account_id = 3;
SELECT * FROM accounts WHERE account_id = 3;
ROLLBACK TO SAVEPOINT before_bonus;
SELECT * FROM accounts WHERE account_id = 3;
SAVEPOINT s2;
UPDATE accounts SET balance = balance + 10 WHERE account_id = 3;
RELEASE SAVEPOINT s2;
ROLLBACK TO SAVEPOINT s2;
ROLLBACK;
```

```text
BEGIN
INSERT 0 1
SAVEPOINT
UPDATE 1
 account_id | owner  | balance 
------------+--------+---------
          3 | Chiara | 1075.00
(1 row)

ROLLBACK
 account_id | owner  | balance 
------------+--------+---------
          3 | Chiara |   75.00
(1 row)

SAVEPOINT
UPDATE 1
RELEASE
ERROR:  savepoint "s2" does not exist
ROLLBACK
```

Semantics worth knowing:

- `ROLLBACK TO SAVEPOINT x` undoes everything after `x`, destroys savepoints created after `x`, but **keeps `x` itself**, so you can roll back to it again (a retry loop inside a transaction).
- Savepoint names can be reused; in PostgreSQL and the standard the newest one with that name wins, and releasing it makes the older one visible again.
- In PostgreSQL, locks acquired after a savepoint belong to that subtransaction and are released by `ROLLBACK TO` (demo below). MySQL 8.4 released the row lock in the same test, but the MySQL manual still warns that InnoDB may keep row locks that were taken after the savepoint, so do not design around lock release on `ROLLBACK TO` there.
- In PostgreSQL every savepoint is a **subtransaction** with its own transaction ID (once it writes). They are cheap, but not free: more than 64 active subtransactions in one transaction overflow a per-backend cache and can slow down every other session that checks visibility. ORMs that wrap every statement in a savepoint, and PL/pgSQL `EXCEPTION` blocks inside loops (each one is a savepoint), are the usual causes.
- MySQL: `SAVEPOINT`, `ROLLBACK TO [SAVEPOINT]`, `RELEASE SAVEPOINT` work the same way. SQLite: `SAVEPOINT` outside a transaction starts one (and `RELEASE` of that outermost savepoint commits it).

The lock release, with two sessions (notation explained in section 6):

```text
A> BEGIN;
BEGIN
A> SAVEPOINT s;
SAVEPOINT
A> SELECT balance FROM accounts WHERE account_id = 2 FOR UPDATE;
 balance 
---------
  300.00
(1 row)

A> ROLLBACK TO SAVEPOINT s;
ROLLBACK
B> SELECT balance FROM accounts WHERE account_id = 2 FOR UPDATE NOWAIT;
 balance 
---------
  300.00
(1 row)

A> ROLLBACK;
ROLLBACK
```

MySQL 8.4, same idea:

```sql
START TRANSACTION;
INSERT INTO accounts VALUES (3, 'Chiara', 75.00);
SAVEPOINT sp1;
UPDATE accounts SET balance = 0 WHERE account_id = 3;
ROLLBACK TO SAVEPOINT sp1;
SELECT * FROM accounts WHERE account_id = 3;
RELEASE SAVEPOINT sp1;
ROLLBACK;
```

```text
+------------+--------+---------+
| account_id | owner  | balance |
+------------+--------+---------+
|          3 | Chiara |   75.00 |
+------------+--------+---------+
```

---

## 4. Errors inside a transaction

This is the single biggest behavioural difference between PostgreSQL and MySQL.

### 4.1 PostgreSQL: the aborted-transaction state

In PostgreSQL, any error inside a transaction block puts the whole transaction into the *aborted* state. Every following statement is refused until you end the transaction, and the only possible ending is a rollback:

```sql
BEGIN;
INSERT INTO accounts VALUES (3, 'Chiara', 75.00);
INSERT INTO accounts VALUES (3, 'Chiara again', 10.00);
SELECT * FROM accounts;
COMMIT;
SELECT count(*) FROM accounts;
```

```text
BEGIN
INSERT 0 1
ERROR:  duplicate key value violates unique constraint "accounts_pkey"
DETAIL:  Key (account_id)=(3) already exists.
ERROR:  current transaction is aborted, commands ignored until end of transaction block
ROLLBACK
 count 
-------
     2
(1 row)
```

The first, successful insert is gone too. This is a deliberate design: after an unexpected error the application cannot know what state its transaction is in, so PostgreSQL refuses to guess. If you *expect* an error and want to continue, wrap the risky statement in a savepoint:

```sql
BEGIN;
INSERT INTO accounts VALUES (3, 'Chiara', 75.00);
SAVEPOINT try_insert;
INSERT INTO accounts VALUES (3, 'Chiara again', 10.00);
ROLLBACK TO SAVEPOINT try_insert;
SELECT * FROM accounts ORDER BY account_id;
ROLLBACK;
```

```text
BEGIN
INSERT 0 1
SAVEPOINT
ERROR:  duplicate key value violates unique constraint "accounts_pkey"
DETAIL:  Key (account_id)=(3) already exists.
ROLLBACK
 account_id | owner  | balance 
------------+--------+---------
          1 | Alice  |  300.00
          2 | Bruno  |  300.00
          3 | Chiara |   75.00
(3 rows)

ROLLBACK
```

For this specific case (`duplicate key`) the better tool is `INSERT ... ON CONFLICT DO NOTHING`, which never raises the error at all ([Modifying data](07-modifying-data.md)). psql can do the savepoint dance automatically: `\set ON_ERROR_ROLLBACK on` (or `interactive`, which does it only in interactive sessions) wraps every statement in an implicit savepoint:

```sql
\set ON_ERROR_ROLLBACK on
BEGIN;
INSERT INTO accounts VALUES (3, 'Chiara', 75.00);
INSERT INTO accounts VALUES (3, 'Chiara again', 10.00);
SELECT account_id, owner FROM accounts ORDER BY account_id;
ROLLBACK;
```

```text
BEGIN
INSERT 0 1
ERROR:  duplicate key value violates unique constraint "accounts_pkey"
DETAIL:  Key (account_id)=(3) already exists.
 account_id | owner  
------------+--------
          1 | Alice
          2 | Bruno
          3 | Chiara
(3 rows)

ROLLBACK
```

Some drivers offer the same thing (for example the pgJDBC connection option `autosave=always`); it costs a savepoint per statement, so use it for interactive work and tools, not as a substitute for proper error handling.

### 4.2 MySQL and MariaDB: statement-level rollback

InnoDB rolls back only the **failing statement**. The transaction stays open and earlier work stays in it, so `COMMIT` commits whatever succeeded:

```sql
START TRANSACTION;
INSERT INTO accounts VALUES (3, 'Chiara', 75.00);
INSERT INTO accounts VALUES (3, 'Chiara again', 10.00);
SELECT * FROM accounts;
COMMIT;
```

MySQL 8.4:

```text
ERROR 1062 (23000) at line 3: Duplicate entry '3' for key 'accounts.PRIMARY'
+------------+--------+---------+
| account_id | owner  | balance |
+------------+--------+---------+
|          1 | Alice  |  300.00 |
|          2 | Bruno  |  300.00 |
|          3 | Chiara |   75.00 |
+------------+--------+---------+
```

That is convenient interactively and dangerous in applications: code that ignores one error and commits can persist half of a logical operation. The rule for portable code is the same on both engines: **on any error, roll back the whole transaction** unless you deliberately used a savepoint.

There are exceptions where InnoDB rolls back the entire transaction:

| Error | PostgreSQL | MySQL / MariaDB InnoDB |
|---|---|---|
| Constraint violation, division by zero, bad cast | whole transaction aborted | statement rolled back, transaction continues |
| Deadlock | whole transaction aborted (`40P01`) | **whole transaction rolled back** (`1213`, SQLSTATE `40001`) |
| Lock wait timeout | whole transaction aborted (`55P03` from `lock_timeout`) | statement only (`1205`), unless `innodb_rollback_on_timeout = ON` (default OFF) |
| Serialization failure | whole transaction aborted (`40001`) | not applicable (InnoDB uses deadlocks instead); MariaDB snapshot-isolation error `1020` rolls back the statement |

Section 13 shows the lock wait timeout case: the timed-out statement is rolled back, but the earlier `UPDATE` in the same transaction is still there.

### 4.3 SQLite

SQLite behaves like MySQL for most errors (the statement is undone, the transaction stays open) but some errors (`SQLITE_FULL`, `SQLITE_IOERR`, `SQLITE_BUSY` in certain situations, `SQLITE_NOMEM`) may roll back the whole transaction automatically. Check `sqlite3_get_autocommit()` (Python: `conn.in_transaction`) after an error if you need to know.

---

## 5. Transactional DDL

In PostgreSQL almost all DDL is transactional: `CREATE`, `ALTER`, `DROP`, even `DROP TABLE` of a table full of data, can be rolled back. That makes schema migrations atomic: either the whole migration applies or none of it does.

```sql
BEGIN;
ALTER TABLE accounts ADD COLUMN note text;
CREATE TABLE audit_log (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, msg text);
CREATE INDEX ON accounts (owner);
DROP TABLE employees CASCADE;
\d accounts
ROLLBACK;
\d accounts
SELECT count(*) FROM employees;
SELECT to_regclass('audit_log');
```

```text
BEGIN
ALTER TABLE
CREATE TABLE
CREATE INDEX
DROP TABLE
                   Table "public.accounts"
   Column   |     Type      | Collation | Nullable | Default 
------------+---------------+-----------+----------+---------
 account_id | integer       |           | not null | 
 owner      | text          |           | not null | 
 balance    | numeric(12,2) |           | not null | 
 note       | text          |           |          | 
Indexes:
    "accounts_pkey" PRIMARY KEY, btree (account_id)
    "accounts_owner_idx" btree (owner)
Check constraints:
    "accounts_balance_check" CHECK (balance >= 0::numeric)

ROLLBACK
                   Table "public.accounts"
   Column   |     Type      | Collation | Nullable | Default 
------------+---------------+-----------+----------+---------
 account_id | integer       |           | not null | 
 owner      | text          |           | not null | 
 balance    | numeric(12,2) |           | not null | 
Indexes:
    "accounts_pkey" PRIMARY KEY, btree (account_id)
Check constraints:
    "accounts_balance_check" CHECK (balance >= 0::numeric)

 count 
-------
    12
(1 row)

 to_regclass 
-------------
 (null)
(1 row)
```

The price: DDL takes strong locks (mostly `ACCESS EXCLUSIVE`, section 11) and holds them until the transaction ends. A migration that alters ten tables inside one transaction blocks all ten for its whole duration.

A few commands refuse to run inside a transaction block, because they commit internally or must not hold locks for long:

```sql
BEGIN;
CREATE INDEX CONCURRENTLY ON accounts (owner);
ROLLBACK;
BEGIN;
VACUUM accounts;
ROLLBACK;
```

```text
BEGIN
ERROR:  CREATE INDEX CONCURRENTLY cannot run inside a transaction block
ROLLBACK
BEGIN
ERROR:  VACUUM cannot run inside a transaction block
ROLLBACK
```

The same applies to `CREATE DATABASE`, `DROP DATABASE`, `CREATE TABLESPACE`, `REINDEX ... CONCURRENTLY`, `DROP INDEX CONCURRENTLY`, `ALTER SYSTEM`, and `ALTER TYPE ... ADD VALUE` used in the same transaction as the new value. Migration tools need a "no transaction" mode for these.

**MySQL and MariaDB: DDL causes an implicit commit.** Any DDL statement (and several others: `LOCK TABLES`, `START TRANSACTION` itself, `SET autocommit = 1`, user-management statements...) first commits the open transaction, then runs. Rolling back afterwards does nothing:

```sql
START TRANSACTION;
DELETE FROM accounts WHERE account_id = 3;
ALTER TABLE accounts ADD COLUMN note varchar(20);
ROLLBACK;
SELECT * FROM accounts;
```

MySQL 8.4:

```text
+------------+-------+---------+------+
| account_id | owner | balance | note |
+------------+-------+---------+------+
|          1 | Alice |  300.00 | NULL |
|          2 | Bruno |  300.00 | NULL |
+------------+-------+---------+------+
```

Both the `DELETE` (committed by the implicit commit) and the `ALTER` (DDL) survived the `ROLLBACK`. MySQL 8.0+ has *atomic DDL* (a single DDL statement either completes fully or not at all, even across a crash), which is not the same thing as transactional DDL: you still cannot group several DDL statements, or DDL with DML, into one unit. A multi-step migration that fails half way on MySQL leaves the schema half migrated; write migrations so each step is idempotent and can be re-run.

**SQLite** DDL is fully transactional:

```sql
BEGIN;
CREATE TABLE audit_log (id INTEGER PRIMARY KEY, msg TEXT);
ALTER TABLE products ADD COLUMN note TEXT;
DROP TABLE employees;
ROLLBACK;
SELECT name FROM sqlite_schema WHERE type = 'table' ORDER BY name;
SELECT count(*) AS cols FROM pragma_table_info('products');
```

SQLite 3.55:

```text
╭─────────────╮
│    name     │
╞═════════════╡
│ categories  │
│ customers   │
│ employees   │
│ order_items │
│ orders      │
│ products    │
╰─────────────╯
╭──────╮
│ cols │
╞══════╡
│    8 │
╰──────╯
```

| Engine | DDL in a transaction | Notes |
|---|---|---|
| PostgreSQL | transactional | except the commands listed above |
| MySQL 8.4 / MariaDB 11.4 | implicit commit before and after | single statements are atomic (crash-safe) |
| SQLite | transactional | |
| SQL Server | transactional (most DDL) | |
| Oracle | implicit commit before and after | |

---

## 6. Isolation levels and the anomalies they prevent

### 6.1 The levels and the standard's definition

The SQL standard defines four isolation levels by which "phenomena" each one forbids. The standard's definitions were written with lock-based databases in mind, and they miss several anomalies (lost update, write skew, read-only anomaly) that matter in MVCC databases, so the table below lists those as well, with PostgreSQL's actual behaviour.

| Anomaly | What happens | READ UNCOMMITTED | READ COMMITTED | REPEATABLE READ | SERIALIZABLE |
|---|---|---|---|---|---|
| Dirty read | You see another transaction's uncommitted change | standard: allowed; **PG: no** | no | no | no |
| Non-repeatable read | Re-reading a row returns a different committed value | yes | yes | no | no |
| Phantom read | Re-running a query returns new or vanished rows | yes | yes | standard: allowed; **PG: no** | no |
| Lost update | Two read-modify-write cycles overwrite each other | yes | yes | **PG: no** (error `40001`) | no |
| Write skew | Two transactions read overlapping data, write disjoint rows, break an invariant together | yes | yes | yes | no |
| Read-only anomaly | A read-only transaction sees a state that no serial order could produce | yes | yes | yes | no |

PostgreSQL implements three distinct levels: `READ UNCOMMITTED` is accepted but behaves as `READ COMMITTED`; `REPEATABLE READ` is snapshot isolation; `SERIALIZABLE` is Serializable Snapshot Isolation (SSI), snapshot isolation plus tracking of read/write dependencies that aborts a transaction when a cycle could make the result non-serializable. The default is `READ COMMITTED`. MySQL/MariaDB InnoDB default to `REPEATABLE READ` but mean something different by it (section 7). SQLite is always serializable, because only one writer exists at a time (section 19).

The difference between the two snapshot levels, which explains most of what follows:

- **READ COMMITTED**: each *statement* takes a new snapshot. A statement sees everything committed before it started, nothing after. Two statements in the same transaction may see different data.
- **REPEATABLE READ** and **SERIALIZABLE**: the transaction takes one snapshot at its *first statement* and uses it to the end. It never sees changes committed by others after that point, and if it tries to modify a row that someone else changed after its snapshot, it fails with a serialization error instead of overwriting.

### 6.2 How to read the two-session demos

Every demo below is a real run. Two or three connections (`A`, `B`, `C`) were opened at the same time and fed one statement at a time, in the order shown. `A> ...` is a statement typed into session A, followed by what A printed. When a statement had to wait for a lock, the transcript shows `... (B is blocked, waiting)`; when it finally completes, `... (B unblocks:)` is followed by the delayed output. `--` lines are comments added by the script. The mysql and sqlite3 clients print nothing for a successful `INSERT`, `UPDATE`, `BEGIN` or `COMMIT` in this mode, so in MySQL and SQLite transcripts a statement followed by no output (or an empty `unblocks:`) succeeded. All demos start from the documented shop data and restore it at the end (the `cleanup` steps).

### 6.3 Dirty read

A dirty read means reading data that another transaction has written but not committed (and might roll back). PostgreSQL never does this; asking for `READ UNCOMMITTED` gives you `READ COMMITTED`:

```text
B> BEGIN ISOLATION LEVEL READ UNCOMMITTED;
BEGIN
A> BEGIN;
BEGIN
A> UPDATE products SET price = 999.00 WHERE product_id = 1;
UPDATE 1
B> SELECT price FROM products WHERE product_id = 1;
  price  
---------
 1299.00
(1 row)

A> ROLLBACK;
ROLLBACK
B> COMMIT;
COMMIT
```

MySQL honours `READ UNCOMMITTED`. Session B sees a price that never existed in any committed state:

MySQL 8.4:

```text
B> SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
   START TRANSACTION;
A> START TRANSACTION;
A> UPDATE products SET price = 999.00 WHERE product_id = 1;
B> SELECT price FROM products WHERE product_id = 1;
+--------+
| price  |
+--------+
| 999.00 |
+--------+
A> ROLLBACK;
B> SELECT price FROM products WHERE product_id = 1;
+---------+
| price   |
+---------+
| 1299.00 |
+---------+
B> COMMIT;
```

There is almost no legitimate use for `READ UNCOMMITTED` in an MVCC engine (it does not even make reads cheaper in InnoDB). In SQL Server, the common `WITH (NOLOCK)` hint is the same thing and returns rows twice or not at all during page splits, besides dirty values.

### 6.4 Non-repeatable read

In `READ COMMITTED`, reading the same row twice inside one transaction can give two different answers, because each statement gets a fresh snapshot:

```text
A> BEGIN ISOLATION LEVEL READ COMMITTED;
BEGIN
A> SELECT price FROM products WHERE product_id = 2;
  price  
---------
 2199.00
(1 row)

B> UPDATE products SET price = 1999.00 WHERE product_id = 2;
UPDATE 1
A> SELECT price FROM products WHERE product_id = 2;
  price  
---------
 1999.00
(1 row)

A> COMMIT;
COMMIT
-- cleanup
B> UPDATE products SET price = 2199.00 WHERE product_id = 2;
UPDATE 1
```

In `REPEATABLE READ`, A's snapshot is fixed at its first query; B's committed change is invisible to A until A's transaction ends:

```text
A> BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
A> SELECT price FROM products WHERE product_id = 2;
  price  
---------
 2199.00
(1 row)

B> UPDATE products SET price = 1999.00 WHERE product_id = 2;
UPDATE 1
A> SELECT price FROM products WHERE product_id = 2;
  price  
---------
 2199.00
(1 row)

A> COMMIT;
COMMIT
-- cleanup
B> UPDATE products SET price = 2199.00 WHERE product_id = 2;
UPDATE 1
```

This is exactly what you want for reports and exports that issue several queries and need them to agree with each other (a header total and the detail lines, say). For that purpose `REPEATABLE READ READ ONLY` is cheap: read-only snapshot transactions never fail with serialization errors.

### 6.5 Phantom read

A phantom is a *row* that appears in (or disappears from) a repeated query because another transaction inserted (or deleted) a matching row. In `READ COMMITTED`:

```text
A> BEGIN ISOLATION LEVEL READ COMMITTED;
BEGIN
A> SELECT count(*), sum(stock) FROM products WHERE category_id = 8;
 count | sum 
-------+-----
     3 | 165
(1 row)

B> INSERT INTO products (sku, name, category_id, price, stock)
   VALUES ('BOK-004', 'SQL Antipatterns', 8, 34.95, 10);
INSERT 0 1
A> SELECT count(*), sum(stock) FROM products WHERE category_id = 8;
 count | sum 
-------+-----
     4 | 175
(1 row)

A> COMMIT;
COMMIT
-- cleanup
B> DELETE FROM products WHERE sku = 'BOK-004';
DELETE 1
```

PostgreSQL's `REPEATABLE READ` prevents phantoms too, which the standard does not require:

```text
A> BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
A> SELECT count(*), sum(stock) FROM products WHERE category_id = 8;
 count | sum 
-------+-----
     3 | 165
(1 row)

B> INSERT INTO products (sku, name, category_id, price, stock)
   VALUES ('BOK-004', 'SQL Antipatterns', 8, 34.95, 10);
INSERT 0 1
A> SELECT count(*), sum(stock) FROM products WHERE category_id = 8;
 count | sum 
-------+-----
     3 | 165
(1 row)

A> COMMIT;
COMMIT
-- cleanup
B> DELETE FROM products WHERE sku = 'BOK-004';
DELETE 1
```

(The demo's insert and delete consumed values from the `products` identity sequence, so if you insert products later, the new `product_id` is higher than you might expect; see section 16.5 on gaps.)

### 6.6 Lost update

The most common real-world concurrency bug. Two transactions read a value, compute a new value in the application, and write it back. The second write silently overwrites the first. Here two clerks each sell one espresso machine (product 9, stock 8):

```text
A> BEGIN ISOLATION LEVEL READ COMMITTED;
BEGIN
B> BEGIN ISOLATION LEVEL READ COMMITTED;
BEGIN
A> SELECT stock FROM products WHERE product_id = 9;
 stock 
-------
     8
(1 row)

B> SELECT stock FROM products WHERE product_id = 9;
 stock 
-------
     8
(1 row)

-- both applications compute 8 - 1 = 7 and write it back
A> UPDATE products SET stock = 7 WHERE product_id = 9;
UPDATE 1
B> UPDATE products SET stock = 7 WHERE product_id = 9;
  ... (B is blocked, waiting)
A> COMMIT;
COMMIT
  ... (B unblocks:)
UPDATE 1
B> COMMIT;
COMMIT
A> SELECT stock FROM products WHERE product_id = 9;
 stock 
-------
     7
(1 row)

-- cleanup
A> UPDATE products SET stock = 8 WHERE product_id = 9;
UPDATE 1
```

Two machines were sold and the stock went down by one. Note that B *did* wait for A's row lock, but in `READ COMMITTED` it then simply applied its update on top of A's committed row. The update itself was correct; the value it wrote was computed from a stale read.

In `REPEATABLE READ`, PostgreSQL refuses to update a row that changed after the transaction's snapshot:

```text
A> BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
B> BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
A> SELECT stock FROM products WHERE product_id = 9;
 stock 
-------
     8
(1 row)

B> SELECT stock FROM products WHERE product_id = 9;
 stock 
-------
     8
(1 row)

-- both applications compute 8 - 1 = 7 and write it back
A> UPDATE products SET stock = 7 WHERE product_id = 9;
UPDATE 1
B> UPDATE products SET stock = 7 WHERE product_id = 9;
  ... (B is blocked, waiting)
A> COMMIT;
COMMIT
  ... (B unblocks:)
ERROR:  could not serialize access due to concurrent update
B> COMMIT;
ROLLBACK
A> SELECT stock FROM products WHERE product_id = 9;
 stock 
-------
     7
(1 row)

-- cleanup
A> UPDATE products SET stock = 8 WHERE product_id = 9;
UPDATE 1
```

B must now retry the whole transaction (section 9), and on retry it reads 7 and writes 6. The other two fixes work at any level. Either let the database do the arithmetic, so there is no stale read at all, or lock the row when you read it so the second reader waits:

```text
-- fix 1: let the database do the arithmetic
A> BEGIN;
BEGIN
B> BEGIN;
BEGIN
A> UPDATE products SET stock = stock - 1 WHERE product_id = 9 RETURNING stock;
 stock 
-------
     7
(1 row)

UPDATE 1
B> UPDATE products SET stock = stock - 1 WHERE product_id = 9 RETURNING stock;
  ... (B is blocked, waiting)
A> COMMIT;
COMMIT
  ... (B unblocks:)
 stock 
-------
     6
(1 row)

UPDATE 1
B> COMMIT;
COMMIT
-- fix 2: lock the row when reading it
A> BEGIN;
BEGIN
B> BEGIN;
BEGIN
A> SELECT stock FROM products WHERE product_id = 9 FOR UPDATE;
 stock 
-------
     6
(1 row)

B> SELECT stock FROM products WHERE product_id = 9 FOR UPDATE;
  ... (B is blocked, waiting)
A> UPDATE products SET stock = 5 WHERE product_id = 9;
UPDATE 1
A> COMMIT;
COMMIT
  ... (B unblocks:)
 stock 
-------
     5
(1 row)

B> UPDATE products SET stock = 4 WHERE product_id = 9;
UPDATE 1
B> COMMIT;
COMMIT
-- cleanup
A> UPDATE products SET stock = 8 WHERE product_id = 9;
UPDATE 1
```

A related `READ COMMITTED` subtlety: when an `UPDATE`, `DELETE` or `SELECT ... FOR UPDATE` waits for a row lock and the other transaction commits, PostgreSQL re-reads the *new* version of that row and re-checks the `WHERE` clause against it before acting (the docs call this re-evaluation; the code calls it EvalPlanQual). Rows that no longer match are skipped. Here B wants to discount laptops that are in stock while A is setting product 1's stock to zero:

```text
A> BEGIN;
BEGIN
A> UPDATE products SET stock = 0 WHERE product_id = 1;
UPDATE 1
-- B: 10% off every laptop that is in stock
B> UPDATE products SET price = price * 0.9
   WHERE category_id = 3 AND stock > 0
   RETURNING product_id, price;
  ... (B is blocked, waiting)
A> COMMIT;
COMMIT
  ... (B unblocks:)
 product_id |  price  
------------+---------
          2 | 1979.10
(1 row)

UPDATE 1
-- cleanup
A> UPDATE products SET stock = 12 WHERE product_id = 1;
   UPDATE products SET price = 2199.00 WHERE product_id = 2;
UPDATE 1
UPDATE 1
```

Only product 2 was discounted: product 1 no longer matched after A's commit, product 3 had stock 0 from the start. This is usually what you want, but note that the re-check only looks at the row that was locked; the statement does not see *new* rows that A might have inserted, and other tables referenced in the query are read from the original snapshot.

### 6.7 Write skew

Snapshot isolation (`REPEATABLE READ`) prevents lost updates on the *same* row but not conflicts between *different* rows that depend on each other. The textbook case: a hospital requires at least one doctor on call. Alice and Bob are both on call, both feel unwell, and both ask to go off duty at the same moment. The application checks "is there still someone else?" before letting each one go.

```sql
CREATE TABLE on_call (
    doctor   text PRIMARY KEY,
    on_duty  boolean NOT NULL
);
INSERT INTO on_call VALUES ('alice', true), ('bob', true), ('carol', false);
```

```text
A> BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
B> BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
A> SELECT count(*) FROM on_call WHERE on_duty;
 count 
-------
     2
(1 row)

B> SELECT count(*) FROM on_call WHERE on_duty;
 count 
-------
     2
(1 row)

-- both see 2 doctors on duty, so each thinks it is safe to leave
A> UPDATE on_call SET on_duty = false WHERE doctor = 'alice';
UPDATE 1
B> UPDATE on_call SET on_duty = false WHERE doctor = 'bob';
UPDATE 1
A> COMMIT;
COMMIT
B> COMMIT;
COMMIT
A> SELECT * FROM on_call ORDER BY doctor;
 doctor | on_duty 
--------+---------
 alice  | f
 bob    | f
 carol  | f
(3 rows)

-- cleanup
A> UPDATE on_call SET on_duty = (doctor <> 'carol');
UPDATE 3
```

Each transaction was consistent on its own; together they broke the invariant. No row was written by both, so there is no write-write conflict for snapshot isolation to detect. `SERIALIZABLE` detects the read-write dependency cycle (A read what B wrote, B read what A wrote) and aborts one of them:

```text
A> BEGIN ISOLATION LEVEL SERIALIZABLE;
BEGIN
B> BEGIN ISOLATION LEVEL SERIALIZABLE;
BEGIN
A> SELECT count(*) FROM on_call WHERE on_duty;
 count 
-------
     2
(1 row)

B> SELECT count(*) FROM on_call WHERE on_duty;
 count 
-------
     2
(1 row)

-- both see 2 doctors on duty, so each thinks it is safe to leave
A> UPDATE on_call SET on_duty = false WHERE doctor = 'alice';
UPDATE 1
B> UPDATE on_call SET on_duty = false WHERE doctor = 'bob';
UPDATE 1
A> COMMIT;
COMMIT
B> COMMIT;
ERROR:  could not serialize access due to read/write dependencies among transactions
DETAIL:  Reason code: Canceled on identification as a pivot, during commit attempt.
HINT:  The transaction might succeed if retried.
A> SELECT * FROM on_call ORDER BY doctor;
 doctor | on_duty 
--------+---------
 alice  | f
 bob    | t
 carol  | f
(3 rows)

-- cleanup
A> UPDATE on_call SET on_duty = (doctor <> 'carol');
UPDATE 3
```

Bob's retry will see one doctor on duty and refuse. Alternatives to `SERIALIZABLE` for write skew: lock the rows the decision depends on (`SELECT ... FOR UPDATE` over all on-duty rows, so the second transaction waits and then re-reads), or *materialize the conflict* by making both transactions update a common row (for example a per-shift counter row), or move the invariant into a constraint the database enforces. The locking version, at plain `READ COMMITTED`:

```text
A> BEGIN;
BEGIN
B> BEGIN;
BEGIN
A> SELECT doctor FROM on_call WHERE on_duty FOR UPDATE;
 doctor 
--------
 bob
 alice
(2 rows)

B> SELECT doctor FROM on_call WHERE on_duty FOR UPDATE;
  ... (B is blocked, waiting)
A> UPDATE on_call SET on_duty = false WHERE doctor = 'alice';
UPDATE 1
A> COMMIT;
COMMIT
  ... (B unblocks:)
 doctor 
--------
 bob
(1 row)

-- B now sees only one doctor on duty and must not leave
B> ROLLBACK;
ROLLBACK
A> UPDATE on_call SET on_duty = (doctor <> 'carol');
UPDATE 3
```

Locking only works when there are rows to lock. If the invariant were "at most N bookings for this room" and the conflicting transactions *insert* rows, there is nothing to lock in advance; then use `SERIALIZABLE`, an exclusion constraint, a unique constraint, or lock a parent row (the room).

### 6.8 The read-only anomaly

The most surprising anomaly: even a transaction that only reads can observe a state that could never exist under any serial execution, when two other transactions run concurrently with it. The classic example (Fekete, O'Neil and O'Neil, 2004) is a receipts system with a "current batch" number. Cashiers add receipts to the current batch; a supervisor closes a batch by incrementing the number; a report totals a batch once it is closed and assumes that total is final.

```sql
CREATE TABLE batch_control (current_batch integer NOT NULL);
INSERT INTO batch_control VALUES (1);
CREATE TABLE receipts (
    receipt_id  integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    batch       integer NOT NULL,
    amount      numeric(10,2) NOT NULL
);
INSERT INTO receipts (batch, amount) VALUES (1, 100.00), (1, 50.00);
```

Three sessions under `REPEATABLE READ`:

```text
-- A: a cashier adds a receipt to the current batch
A> BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
A> SELECT current_batch FROM batch_control;
 current_batch 
---------------
             1
(1 row)

-- B: the supervisor closes batch 1
B> BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
B> UPDATE batch_control SET current_batch = current_batch + 1;
UPDATE 1
B> COMMIT;
COMMIT
-- C: a read-only report for the batch that is now closed
C> BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY;
BEGIN
C> SELECT current_batch FROM batch_control;
 current_batch 
---------------
             2
(1 row)

C> SELECT sum(amount) AS batch_1_total FROM receipts WHERE batch = 1;
 batch_1_total 
---------------
        150.00
(1 row)

C> COMMIT;
COMMIT
-- A finishes, inserting into batch 1 as it read earlier
A> INSERT INTO receipts (batch, amount) VALUES (1, 25.00);
INSERT 0 1
A> COMMIT;
COMMIT
A> SELECT sum(amount) AS batch_1_total FROM receipts WHERE batch = 1;
 batch_1_total 
---------------
        175.00
(1 row)

-- cleanup
A> DELETE FROM receipts WHERE amount = 25.00; UPDATE batch_control SET current_batch = 1;
DELETE 1
UPDATE 1
```

The report C saw batch 1 as closed and totalled it at 150.00, yet batch 1 now totals 175.00. In any serial order, either A ran before B (and C would see 175.00) or A ran after B (and A would have put the receipt in batch 2). C's view matches neither. Remove C and the same history is perfectly serializable (A before B), which is why this is called the *read-only* anomaly: the read-only transaction is what makes the cycle.

Under `SERIALIZABLE` PostgreSQL detects the dangerous structure and cancels A, the cashier, whose retry will read batch 2:

```text
-- A: a cashier adds a receipt to the current batch
A> BEGIN ISOLATION LEVEL SERIALIZABLE;
BEGIN
A> SELECT current_batch FROM batch_control;
 current_batch 
---------------
             1
(1 row)

-- B: the supervisor closes batch 1
B> BEGIN ISOLATION LEVEL SERIALIZABLE;
BEGIN
B> UPDATE batch_control SET current_batch = current_batch + 1;
UPDATE 1
B> COMMIT;
COMMIT
-- C: a read-only report for the batch that is now closed
C> BEGIN ISOLATION LEVEL SERIALIZABLE READ ONLY;
BEGIN
C> SELECT current_batch FROM batch_control;
 current_batch 
---------------
             2
(1 row)

C> SELECT sum(amount) AS batch_1_total FROM receipts WHERE batch = 1;
 batch_1_total 
---------------
        150.00
(1 row)

C> COMMIT;
COMMIT
-- A finishes, inserting into batch 1 as it read earlier
A> INSERT INTO receipts (batch, amount) VALUES (1, 25.00);
ERROR:  could not serialize access due to read/write dependencies among transactions
DETAIL:  Reason code: Canceled on identification as a pivot, during write.
HINT:  The transaction might succeed if retried.
A> COMMIT;
ROLLBACK
A> SELECT sum(amount) AS batch_1_total FROM receipts WHERE batch = 1;
 batch_1_total 
---------------
        150.00
(1 row)

-- cleanup
A> DELETE FROM receipts WHERE amount = 25.00; UPDATE batch_control SET current_batch = 1;
DELETE 0
UPDATE 1
```

A read-only report can also avoid being part of such a cycle altogether with `SERIALIZABLE READ ONLY DEFERRABLE`: its first query waits until it can get a snapshot that is guaranteed safe (no concurrent read-write serializable transaction can make it anomalous), and then runs with no SSI overhead and no risk of serialization failure. That is the recommended mode for long reports and `pg_dump --serializable-deferrable`:

```text
A> BEGIN ISOLATION LEVEL SERIALIZABLE;
BEGIN
A> SELECT current_batch FROM batch_control;
 current_batch 
---------------
             1
(1 row)

B> BEGIN ISOLATION LEVEL SERIALIZABLE;
BEGIN
B> UPDATE batch_control SET current_batch = current_batch + 1;
UPDATE 1
B> COMMIT;
COMMIT
C> BEGIN ISOLATION LEVEL SERIALIZABLE READ ONLY DEFERRABLE;
BEGIN
C> SELECT sum(amount) AS batch_1_total FROM receipts WHERE batch = 1;
  ... (C is blocked, waiting)
A> INSERT INTO receipts (batch, amount) VALUES (1, 25.00);
INSERT 0 1
A> COMMIT;
COMMIT
  ... (C unblocks:)
 batch_1_total 
---------------
        175.00
(1 row)

C> COMMIT;
COMMIT
-- cleanup
A> DELETE FROM receipts WHERE amount = 25.00; UPDATE batch_control SET current_batch = 1;
DELETE 1
UPDATE 1
```

The report waited until the cashier's transaction was finished and then saw the final total.

### 6.9 Choosing a level

| Use case | Recommended level |
|---|---|
| Typical OLTP with single-statement updates (`SET x = x + 1`), unique constraints and `FOR UPDATE` where needed | `READ COMMITTED` (PostgreSQL default) |
| Multi-statement reports and exports that must be internally consistent | `REPEATABLE READ READ ONLY`, or `SERIALIZABLE READ ONLY DEFERRABLE` |
| Business rules that span rows ("at least one", "no overlap", "balance across accounts") and are not expressible as constraints | `SERIALIZABLE` with a retry loop |
| Read-modify-write in the application | either `REPEATABLE READ` with retry, or `READ COMMITTED` with `SELECT ... FOR UPDATE`, or optimistic version checks (section 15) |

`SERIALIZABLE` in PostgreSQL costs some CPU and memory for predicate tracking (`SIReadLock` entries in `pg_locks`) and produces some false-positive aborts, more so with sequential scans (the whole relation is then a read dependency) than with index scans. It only protects transactions that all run at `SERIALIZABLE`; a `READ COMMITTED` writer is invisible to the conflict detector. If you adopt it, set it as the database default (`ALTER DATABASE ... SET default_transaction_isolation = 'serializable'`) and wrap every transaction in a retry loop.

Other engines, briefly (not run):

```sql
-- SQL Server 2025 (not run)
ALTER DATABASE shop SET READ_COMMITTED_SNAPSHOT ON;  -- make READ COMMITTED use row versions instead of shared locks
ALTER DATABASE shop SET ALLOW_SNAPSHOT_ISOLATION ON;
SET TRANSACTION ISOLATION LEVEL SNAPSHOT;           -- snapshot isolation; update conflicts raise error 3960
```

```sql
-- Oracle Database 23ai (not run)
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;  -- actually snapshot isolation: write skew is possible;
                                                -- conflicts raise ORA-08177 "can't serialize access"
```

---

## 7. MySQL and MariaDB InnoDB: how they differ

InnoDB is also an MVCC engine, but its `REPEATABLE READ` (the default) mixes two kinds of reads, and its locking reads lock *ranges* of an index, not only rows.

### 7.1 Consistent reads versus locking reads

- A plain `SELECT` is a **consistent read** (non-locking). In `REPEATABLE READ` it reads from a snapshot (a *read view*) created by the transaction's first consistent read (or by `START TRANSACTION WITH CONSISTENT SNAPSHOT`). In `READ COMMITTED` each statement gets a new read view, as in PostgreSQL.
- `SELECT ... FOR SHARE`, `SELECT ... FOR UPDATE`, `UPDATE`, `DELETE` and `INSERT ... SELECT`'s source in some modes are **locking reads**: they always read the *latest committed* version of each row, whatever the snapshot says, and lock what they read.

So in InnoDB's `REPEATABLE READ` a transaction can see two different worlds at once. A demo on MySQL 8.4 with the books category (category 8):

```text
A> START TRANSACTION;
A> SELECT product_id, stock FROM products WHERE category_id = 8;
+------------+-------+
| product_id | stock |
+------------+-------+
|         13 |   100 |
|         14 |    45 |
|         15 |    20 |
+------------+-------+
B> INSERT INTO products (sku, name, category_id, price, stock, attributes)
   VALUES ('BOK-004', 'SQL Antipatterns', 8, 34.95, 10, '{}');
B> UPDATE products SET stock = 99 WHERE product_id = 13;
-- consistent (snapshot) read: nothing changed
A> SELECT product_id, stock FROM products WHERE category_id = 8;
+------------+-------+
| product_id | stock |
+------------+-------+
|         13 |   100 |
|         14 |    45 |
|         15 |    20 |
+------------+-------+
-- locking read: reads the LATEST committed versions
A> SELECT product_id, stock FROM products WHERE category_id = 8 FOR SHARE;
+------------+-------+
| product_id | stock |
+------------+-------+
|         13 |    99 |
|         14 |    45 |
|         15 |    20 |
|         21 |    10 |
+------------+-------+
-- an UPDATE also works on the latest versions, including the 'invisible' new row
A> UPDATE products SET stock = stock + 1 WHERE category_id = 8;
A> SELECT product_id, stock FROM products WHERE category_id = 8;
+------------+-------+
| product_id | stock |
+------------+-------+
|         13 |   100 |
|         14 |    46 |
|         15 |    21 |
|         21 |    11 |
+------------+-------+
A> ROLLBACK;
-- cleanup
B> DELETE FROM products WHERE sku = 'BOK-004'; UPDATE products SET stock = 100 WHERE product_id = 13;
```

Three things happened that PostgreSQL's `REPEATABLE READ` would never allow. The locking read showed B's committed changes, which the plain read hid. The `UPDATE` modified product 21, a row that A's snapshot does not contain (its id is 21, not 16, because earlier rolled-back demo inserts had consumed `AUTO_INCREMENT` values; see section 16.5). And afterwards A's *plain* `SELECT` suddenly showed product 21, because a transaction always sees its own changes: a phantom appeared in the middle of a "repeatable read" transaction. Product 13 shows 100, which is B's 99 plus A's increment, not the 100 A saw at first plus one.

### 7.2 Lost updates under MySQL's REPEATABLE READ

Because `UPDATE` works on the latest version and never checks whether that version is newer than the transaction's snapshot, InnoDB's `REPEATABLE READ` does **not** prevent the lost update of section 6.6:

MySQL 8.4:

```text
A> START TRANSACTION;  -- default REPEATABLE READ
B> START TRANSACTION;
A> SELECT stock FROM products WHERE product_id = 9;
+-------+
| stock |
+-------+
|     8 |
+-------+
B> SELECT stock FROM products WHERE product_id = 9;
+-------+
| stock |
+-------+
|     8 |
+-------+
A> UPDATE products SET stock = 7 WHERE product_id = 9;
B> UPDATE products SET stock = 7 WHERE product_id = 9;
  ... (B is blocked, waiting)
A> COMMIT;
  ... (B unblocks:)
B> COMMIT;
A> SELECT stock FROM products WHERE product_id = 9;
+-------+
| stock |
+-------+
|     7 |
+-------+
A> UPDATE products SET stock = 8 WHERE product_id = 9;
```

The stock is 7 after two sales; PostgreSQL's `REPEATABLE READ` raised a serialization error in the same situation. The fixes in MySQL are the same as in `READ COMMITTED` anywhere: atomic `SET stock = stock - 1`, `SELECT ... FOR UPDATE` before computing, or an optimistic version check.

MariaDB 11.4 has the same default behaviour (`innodb_snapshot_isolation = OFF`). Turning `innodb_snapshot_isolation` on (available in the 11.4 series, and on by default from the 11.6 series onwards) makes a locking read or update of a row that changed after the snapshot fail, much like PostgreSQL:

MariaDB 11.4:

```text
B> SET SESSION innodb_snapshot_isolation = ON;
A> START TRANSACTION;
B> START TRANSACTION;
A> SELECT stock FROM products WHERE product_id = 9;
+-------+
| stock |
+-------+
|     8 |
+-------+
B> SELECT stock FROM products WHERE product_id = 9;
+-------+
| stock |
+-------+
|     8 |
+-------+
A> UPDATE products SET stock = 7 WHERE product_id = 9;
B> UPDATE products SET stock = 7 WHERE product_id = 9;
  ... (B is blocked, waiting)
A> COMMIT;
  ... (B unblocks:)
--------------
UPDATE products SET stock = 7 WHERE product_id = 9
--------------

ERROR 1020 (HY000) at line 7: Record has changed since last read in table 'products'; try restarting transaction
B> ROLLBACK;
A> UPDATE products SET stock = 8 WHERE product_id = 9;
```

(The mariadb client in `--force` mode repeats the failing statement before the error, which is why the `UPDATE` appears twice.)

### 7.3 Gap locks and next-key locks

InnoDB locks *index records*, and in `REPEATABLE READ` and `SERIALIZABLE` its locking reads and searched updates/deletes also lock the **gaps** between index records, so that no other transaction can insert into the range that was scanned. A record lock plus the gap before it is a *next-key lock*. This is how InnoDB prevents phantoms for locking reads, at the cost of blocking inserts that do not conflict with any existing row.

A locks "all products with id 14 or more" (14 and 15 exist). B's insert gets the next `AUTO_INCREMENT` value, which falls in the locked range above 15:

MySQL 8.4:

```text
A> SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
   START TRANSACTION;
A> SELECT product_id, sku FROM products WHERE product_id >= 14 FOR UPDATE;
+------------+---------+
| product_id | sku     |
+------------+---------+
|         14 | BOK-002 |
|         15 | BOK-003 |
+------------+---------+
B> SET SESSION innodb_lock_wait_timeout = 3;
B> INSERT INTO products (sku, name, category_id, price, stock, attributes)
   VALUES ('BOK-004', 'SQL Antipatterns', 8, 34.95, 10, '{}');
  ... (B is blocked, waiting)
C> SELECT thread_id, index_name, lock_type, lock_mode, lock_status, lock_data
   FROM performance_schema.data_locks
   WHERE object_name = 'products' ORDER BY thread_id, lock_data;
+-----------+------------+-----------+--------------------+-------------+------------------------+
| thread_id | index_name | lock_type | lock_mode          | lock_status | lock_data              |
+-----------+------------+-----------+--------------------+-------------+------------------------+
|       862 | NULL       | TABLE     | IX                 | GRANTED     | NULL                   |
|       862 | PRIMARY    | RECORD    | X,INSERT_INTENTION | WAITING     | supremum pseudo-record |
|       863 | NULL       | TABLE     | IX                 | GRANTED     | NULL                   |
|       863 | PRIMARY    | RECORD    | X,REC_NOT_GAP      | GRANTED     | 14                     |
|       863 | PRIMARY    | RECORD    | X                  | GRANTED     | 15                     |
|       863 | PRIMARY    | RECORD    | X                  | GRANTED     | supremum pseudo-record |
+-----------+------------+-----------+--------------------+-------------+------------------------+
  ... (B unblocks:)
ERROR 1205 (HY000) at line 3: Lock wait timeout exceeded; try restarting transaction
A> ROLLBACK;
```

`performance_schema.data_locks` shows the details: A holds a table-level intention lock `IX`, a record-only lock on 14 (`REC_NOT_GAP`), a next-key lock on 15 (`X` = record plus the gap before it), and a lock on the *supremum pseudo-record*, which represents the gap after the largest key, i.e. "anything above 15". B waits for an `INSERT_INTENTION` lock on that same gap. The insert eventually failed with a lock wait timeout (`innodb_lock_wait_timeout`, default 50 s, lowered to 3 s here).

In `READ COMMITTED`, InnoDB takes no gap locks for searches (only for foreign-key and duplicate-key checks), and the insert goes through immediately:

MySQL 8.4:

```text
A> SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
   START TRANSACTION;
A> SELECT product_id, sku FROM products WHERE product_id >= 14 FOR UPDATE;
+------------+---------+
| product_id | sku     |
+------------+---------+
|         14 | BOK-002 |
|         15 | BOK-003 |
+------------+---------+
B> SET SESSION innodb_lock_wait_timeout = 3;
B> INSERT INTO products (sku, name, category_id, price, stock, attributes)
   VALUES ('BOK-004', 'SQL Antipatterns', 8, 34.95, 10, '{}');
C> SELECT thread_id, index_name, lock_type, lock_mode, lock_status, lock_data
   FROM performance_schema.data_locks
   WHERE object_name = 'products' ORDER BY thread_id, lock_data;
+-----------+------------+-----------+---------------+-------------+-----------+
| thread_id | index_name | lock_type | lock_mode     | lock_status | lock_data |
+-----------+------------+-----------+---------------+-------------+-----------+
|       872 | NULL       | TABLE     | IX            | GRANTED     | NULL      |
|       872 | PRIMARY    | RECORD    | X,REC_NOT_GAP | GRANTED     | 14        |
|       872 | PRIMARY    | RECORD    | X,REC_NOT_GAP | GRANTED     | 15        |
+-----------+------------+-----------+---------------+-------------+-----------+
B> SELECT product_id, sku FROM products WHERE product_id > 15;
+------------+---------+
| product_id | sku     |
+------------+---------+
|         23 | BOK-004 |
+------------+---------+
A> ROLLBACK;
```

Consequences to remember:

- **Which index is scanned decides what is locked.** A locking statement without a usable index scans, and next-key-locks, the whole clustered index: effectively a table lock for writers. See [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md).
- Gap locks are a common source of deadlocks between transactions that insert into the same range (`INSERT ... ON DUPLICATE KEY UPDATE` and "select then insert if missing" patterns in particular).
- Many large MySQL deployments run with `transaction_isolation = 'READ-COMMITTED'` (and row-based binary logging) for exactly this reason.
- Gap locks never conflict with each other; they only block inserts.

### 7.4 MySQL's SERIALIZABLE

InnoDB's `SERIALIZABLE` is plain two-phase locking for reads: with autocommit disabled (or inside `START TRANSACTION`), every plain `SELECT` is executed as `SELECT ... FOR SHARE`. Readers block writers and writers block readers. The write-skew demo of section 6.7 does not produce a serialization failure in MySQL; it produces a **deadlock**, because both transactions hold shared next-key locks on the rows they counted and each wants an exclusive lock on one of them:

MySQL 8.4:

```text
A> SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
   START TRANSACTION;
B> SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
   START TRANSACTION;
A> SELECT count(*) FROM on_call WHERE on_duty;
+----------+
| count(*) |
+----------+
|        2 |
+----------+
B> SELECT count(*) FROM on_call WHERE on_duty;
+----------+
| count(*) |
+----------+
|        2 |
+----------+
A> UPDATE on_call SET on_duty = false WHERE doctor = 'alice';
  ... (A is blocked, waiting)
B> UPDATE on_call SET on_duty = false WHERE doctor = 'bob';
ERROR 1213 (40001) at line 6: Deadlock found when trying to get lock; try restarting transaction
  ... (A unblocks:)
A> COMMIT;
A> SELECT * FROM on_call;
+--------+---------+
| doctor | on_duty |
+--------+---------+
| alice  |       0 |
| bob    |       1 |
| carol  |       0 |
+--------+---------+
A> UPDATE on_call SET on_duty = (doctor <> 'carol');
```

The deadlock error rolled back B's whole transaction, A's `UPDATE` then went through, and the invariant held. In MySQL the "retry on SQLSTATE `40001`" loop therefore handles both deadlocks and the effect of `SERIALIZABLE`.

| | PostgreSQL 19 | MySQL 8.4 / MariaDB 11.4 InnoDB |
|---|---|---|
| Default level | READ COMMITTED | REPEATABLE READ |
| READ UNCOMMITTED | same as READ COMMITTED | real dirty reads |
| REPEATABLE READ plain `SELECT` | snapshot of the transaction | snapshot of the transaction (read view) |
| REPEATABLE READ `UPDATE`/locking read | fails with `40001` if the row changed after the snapshot | reads and modifies the latest version (lost updates possible) unless MariaDB `innodb_snapshot_isolation=ON` |
| Phantoms at REPEATABLE READ | none | none for plain reads; locking reads see new rows, but gap locks block inserts into scanned ranges |
| SERIALIZABLE | SSI, optimistic, aborts with `40001` | all reads take shared locks; conflicts become lock waits and deadlocks (`1213`, SQLSTATE `40001`) |
| Old row versions stored in | the table itself (removed by VACUUM) | undo log (removed by purge) |

---

## 8. MVCC internals

### 8.1 PostgreSQL: row versions, xmin and xmax

PostgreSQL never updates a row in place. An `UPDATE` writes a new version of the row (a *tuple*) and marks the old one as deleted; a `DELETE` only marks. Each tuple carries hidden system columns:

| Column | Meaning |
|---|---|
| `xmin` | ID of the transaction that created this version |
| `xmax` | ID of the transaction that deleted or updated it, or locked it (0 if none) |
| `ctid` | physical location: (page, item) |

```sql
CREATE TABLE mvcc_demo (id integer PRIMARY KEY, val text) WITH (autovacuum_enabled = off);
INSERT INTO mvcc_demo VALUES (1, 'one'), (2, 'two');
SELECT ctid, xmin, xmax, * FROM mvcc_demo;
BEGIN;
SELECT pg_current_xact_id();
UPDATE mvcc_demo SET val = 'ONE' WHERE id = 1;
SELECT ctid, xmin, xmax, * FROM mvcc_demo;
COMMIT;
```

```text
CREATE TABLE
INSERT 0 2
 ctid  | xmin | xmax | id | val 
-------+------+------+----+-----
 (0,1) | 1356 |    0 |  1 | one
 (0,2) | 1356 |    0 |  2 | two
(2 rows)

BEGIN
 pg_current_xact_id 
--------------------
               1357
(1 row)

UPDATE 1
 ctid  | xmin | xmax | id | val 
-------+------+------+----+-----
 (0,2) | 1356 |    0 |  2 | two
 (0,3) | 1357 |    0 |  1 | ONE
(2 rows)

COMMIT
```

The updated row moved from `(0,1)` to `(0,3)`. The old version is still physically on the page; the `pageinspect` extension shows every item on page 0, visible or not:

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;
SELECT lp, t_ctid, t_xmin, t_xmax,
       CASE WHEN lp_flags = 1 THEN 'normal' ELSE lp_flags::text END AS state
FROM heap_page_items(get_raw_page('mvcc_demo', 0));
```

```text
 lp | t_ctid | t_xmin | t_xmax | state  
----+--------+--------+--------+--------
  1 | (0,3)  |   1356 |   1357 | normal
  2 | (0,2)  |   1356 |      0 | normal
  3 | (0,3)  |   1357 |      0 | normal
(3 rows)
```

Item 1 is the dead version: created by 1356, deleted by 1357, and its `t_ctid` points to its successor `(0,3)`. Concurrent transactions whose snapshot predates 1357 still read item 1; newer ones read item 3.

A **snapshot** is essentially three things, shown by `pg_current_snapshot()` as `xmin:xmax:xip_list`: every transaction ID below `xmin` is finished; every ID at or above `xmax` had not started (so is invisible); IDs listed in `xip_list` were in progress. A tuple version is visible to a snapshot if its `xmin` committed and is visible to the snapshot, and its `xmax` is either empty, aborted, or not visible to the snapshot. The commit status of each transaction ID is looked up in the commit log (`pg_xact`) and then cached in "hint bits" on the tuple, which is why the first read after a big write can generate disk writes.

Here session B has updated row 2 but not committed. Session A sees the old version, with B's transaction ID already stamped in `xmax`:

```text
B> BEGIN;
BEGIN
B> UPDATE mvcc_demo SET val = 'TWO' WHERE id = 2;
UPDATE 1
B> SELECT pg_current_xact_id();
 pg_current_xact_id 
--------------------
               1372
(1 row)

A> SELECT pg_current_snapshot();
 pg_current_snapshot 
---------------------
 1372:1372:
(1 row)

A> SELECT ctid, xmin, xmax, * FROM mvcc_demo ORDER BY id;
 ctid  | xmin | xmax | id | val 
-------+------+------+----+-----
 (0,3) | 1357 |    0 |  1 | ONE
 (0,2) | 1356 | 1372 |  2 | two
(2 rows)

B> COMMIT;
COMMIT
```

`xmax = 1372` on the row A sees means "B is deleting this version"; since 1372 is not visible to A's snapshot (it is `>= xmax` of the snapshot `1372:1372:`), the version is still alive for A. Row locks (`SELECT ... FOR UPDATE`) are stored the same way, by writing the locker's ID into `xmax` with a lock-only flag; that is why PostgreSQL can lock millions of rows without a lock table, and why locking rows dirties pages.

### 8.2 Why VACUUM exists

Dead tuples are not removed by the transaction that made them dead, because other snapshots may still need them. `VACUUM` (normally run by the autovacuum daemon) later finds tuples that are dead to *every* possible snapshot and frees their space for reuse. The oldest snapshot still in use anywhere in the cluster (the *xmin horizon*) limits what it can remove. Continuing the demo:

```sql
VACUUM (VERBOSE) mvcc_demo;
SELECT lp, t_ctid, t_xmin, t_xmax, lp_flags
FROM heap_page_items(get_raw_page('mvcc_demo', 0));
```

```text
INFO:  vacuuming "g11.public.mvcc_demo"
INFO:  finished vacuuming "g11.public.mvcc_demo": index scans: 0
pages: 0 removed, 1 remain, 1 scanned (100.00% of total), 0 eagerly scanned
tuples: 1 removed, 2 remain, 0 are dead but not yet removable
...(output trimmed)...
 lp | t_ctid | t_xmin | t_xmax | lp_flags 
----+--------+--------+--------+----------
  1 | (null) | (null) | (null) |        2
  2 | (0,2)  |   1356 |      0 |        1
  3 | (0,3)  |   1357 |      0 |        1
(3 rows)
```

Item 1 became a *redirect* (`lp_flags = 2`) pointing to item 3. This update was a **HOT** (heap-only tuple) update: no indexed column changed and the new version fit on the same page, so the index still points to item 1, which forwards to item 3, and no new index entry was needed. HOT updates are a major reason to leave free space in pages (`fillfactor`) on heavily updated tables.

Now the effect of a long-running transaction. A opens a `REPEATABLE READ` transaction and holds its snapshot while B updates both rows twice and vacuums:

```text
-- a long-running REPEATABLE READ transaction holds an old snapshot
A> BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
A> SELECT count(*) FROM mvcc_demo;
 count 
-------
     2
(1 row)

B> UPDATE mvcc_demo SET val = val || '!';
UPDATE 2
B> UPDATE mvcc_demo SET val = val || '!';
UPDATE 2
B> VACUUM (VERBOSE, PROCESS_TOAST false) mvcc_demo;
INFO:  vacuuming "g11.public.mvcc_demo"
INFO:  finished vacuuming "g11.public.mvcc_demo": index scans: 0
pages: 0 removed, 1 remain, 1 scanned (100.00% of total), 0 eagerly scanned
tuples: 1 removed, 6 remain, 4 are dead but not yet removable
removable cutoff: 1373, which was 2 XIDs old when operation ended
...(output trimmed)...
VACUUM
A> COMMIT;
COMMIT
B> VACUUM (VERBOSE, PROCESS_TOAST false) mvcc_demo;
INFO:  vacuuming "g11.public.mvcc_demo"
INFO:  finished vacuuming "g11.public.mvcc_demo": index scans: 0
pages: 0 removed, 1 remain, 1 scanned (100.00% of total), 0 eagerly scanned
tuples: 4 removed, 2 remain, 0 are dead but not yet removable
removable cutoff: 1375, which was 0 XIDs old when operation ended
...(output trimmed)...
VACUUM
```

With A's snapshot alive, VACUUM reported 4 dead tuples as "dead but not yet removable". As soon as A committed, they were removed. One forgotten open transaction (an "idle in transaction" connection, a stuck report, an abandoned replication slot, a prepared transaction) holds back cleanup for the *whole cluster*: tables and indexes bloat, queries slow down, and disk usage grows. Section 17 shows how to find such sessions.

### 8.3 Transaction ID wraparound (briefly)

Transaction IDs are 32-bit counters compared modulo 2^32: each ID sees about 2 billion IDs as "in the past" and 2 billion as "in the future". A tuple whose `xmin` is older than 2 billion transactions would suddenly appear to be from the future, i.e. invisible. To prevent this, VACUUM **freezes** old tuples (marks them as visible to everyone, independent of their `xmin`). Autovacuum forces an anti-wraparound vacuum on any table whose oldest unfrozen ID is older than `autovacuum_freeze_max_age` (default 200 million). If freezing cannot keep up (typically because a long-running transaction or a stale replication slot holds back the horizon), PostgreSQL first warns and finally refuses to assign new transaction IDs until a manual VACUUM is run. Monitor the age:

```sql
SELECT datname, age(datfrozenxid) AS xid_age,
       current_setting('autovacuum_freeze_max_age') AS freeze_max_age
FROM pg_database WHERE datname IN ('g11', 'postgres', 'template1') ORDER BY datname;
SELECT relname, age(relfrozenxid) FROM pg_class WHERE relname IN ('products', 'mvcc_demo');
```

```text
  datname  | xid_age | freeze_max_age 
-----------+---------+----------------
 g11       |     727 | 200000000
 postgres  |     727 | 200000000
 template1 |     727 | 200000000
(3 rows)

  relname  | age 
-----------+-----
 products  | 705
 mvcc_demo |   8
(2 rows)
```

On a fresh test server the ages are tiny; on a busy production system, alert when `age(datfrozenxid)` passes roughly half of the hard limit and find out what is holding the horizon back. Read-only transactions do not consume transaction IDs (they use virtual IDs), so wraparound pressure comes from write volume. PostgreSQL uses 64-bit "full" transaction IDs in functions such as `pg_current_xact_id()`, but tuple headers still store 32 bits.

### 8.4 InnoDB: undo logs and purge

InnoDB takes the opposite approach: it updates rows **in place** in the clustered index and copies the previous version into the **undo log**. Each row has hidden `DB_TRX_ID` (last modifying transaction) and `DB_ROLL_PTR` (pointer to the previous version in the undo log) fields. A consistent read that needs an older version follows the roll pointer chain backwards until it finds a version visible to its read view. Rollback applies the undo records. When no read view needs old versions any more, the **purge** threads discard them (and physically remove delete-marked rows).

So the costs are the mirror image of PostgreSQL's: no table bloat from updates and no VACUUM, but a long-running read view makes the undo history grow and makes old-version reads slower (longer chains to walk). The *history list length* measures it. Session A opens a consistent snapshot and sits on it while B commits 500 single-row updates:

MySQL 8.4 (the exact counts depend on other activity on the server):

```text
B> SELECT count AS history_list_length FROM information_schema.innodb_metrics
   WHERE name = 'trx_rseg_history_len';
+---------------------+
| history_list_length |
+---------------------+
|                  14 |
+---------------------+
A> START TRANSACTION WITH CONSISTENT SNAPSHOT;
-- B commits 500 single-row updates (autocommit)
B> SELECT count AS history_list_length FROM information_schema.innodb_metrics
   WHERE name = 'trx_rseg_history_len';
+---------------------+
| history_list_length |
+---------------------+
|                 501 |
+---------------------+
A> SELECT n FROM hot WHERE id = 1;
+------+
| n    |
+------+
|    0 |
+------+
A> COMMIT;
-- a few seconds later, after purge has run
B> SELECT count AS history_list_length FROM information_schema.innodb_metrics
   WHERE name = 'trx_rseg_history_len';
+---------------------+
| history_list_length |
+---------------------+
|                   0 |
+---------------------+
```

The same advice applies to both engines: no long-running transactions on the primary, especially not idle ones.

---

## 9. Serialization failures and retry loops

### 9.1 Which errors mean "try again"

Under `REPEATABLE READ` and `SERIALIZABLE`, and with deadlocks at any level, the database resolves conflicts by aborting a transaction. The aborted transaction did nothing wrong; running it again (from the beginning, including the reads) will usually succeed. These are the error codes to retry on:

| SQLSTATE | PostgreSQL condition | Cause | MySQL / MariaDB |
|---|---|---|---|
| `40001` | `serialization_failure` | "could not serialize access due to concurrent update" (RR/SER write conflict) or "... due to read/write dependencies among transactions" (SSI) | `40001` is also MySQL's SQLSTATE for deadlock (error 1213); MariaDB 1020 "Record has changed since last read" (snapshot isolation) has SQLSTATE `HY000` |
| `40P01` | `deadlock_detected` | deadlock (section 12) | MySQL 1213 |
| `55P03` | `lock_not_available` | `NOWAIT` or `lock_timeout` | MySQL 1205 lock wait timeout (`HY000`), 3572 for `NOWAIT` |
| `23505` | `unique_violation` | normally not retryable; but under `SERIALIZABLE`, if the transaction had already checked that the key was absent, PostgreSQL reports the concurrent duplicate as `40001` instead, so the retry loop handles it | 1062 |

Rules for a correct retry loop:

1. Retry the **whole transaction**, starting with `BEGIN` and including every read. Replaying only the failed statement is wrong: the decisions made from earlier reads are what is stale.
2. Do not perform non-transactional side effects (emails, HTTP calls, messages) inside the retried code, or make them idempotent.
3. Back off with jitter between attempts so that the same transactions do not collide again, and cap the number of attempts.
4. Also retry if the failure arrives at `COMMIT`; under SSI it often does.
5. Do not retry on errors you did not anticipate. A constraint violation from bad input will fail every time.

### 9.2 A real retry loop

The script below runs the on-call write skew from section 6.7 as two threads, each with its own connection, both at `SERIALIZABLE`, each wrapped in a retry loop. To keep the guide's toolchain small, a 20-line psql-based "driver" stands in for psycopg or JDBC; with a real driver, `execute` would raise an exception carrying `sqlstate` (psycopg: `psycopg.errors.SerializationFailure`, whose `.sqlstate` is `'40001'`), and the structure of `run_transaction` would be identical.

```python
# file: retry_demo.py -- a serializable transaction with a retry loop.
# A tiny psql-based "driver" stands in for psycopg/JDBC so the demo needs no extra packages.
import subprocess, threading, time, random, itertools

class Conn:
    _n = itertools.count()
    def __init__(self):
        self.p = subprocess.Popen(
            ['docker', 'exec', '-i', 'sqlguide-pg', 'sh', '-c',
             'psql -X -q -At -U postgres -d g11 -v VERBOSITY=sqlstate 2>&1'],
            stdin=subprocess.PIPE, stdout=subprocess.PIPE, text=True, bufsize=1)
    def execute(self, sql):
        """Run one statement; return (rows, sqlstate or None)."""
        m = f'__end{next(self._n)}__'
        self.p.stdin.write(f'{sql};\n\\echo {m}\n'); self.p.stdin.flush()
        rows, state = [], None
        for line in self.p.stdout:
            line = line.rstrip('\n')
            if line == m:
                return rows, state
            if line.startswith('ERROR:'):
                state = line.split()[-1]
            else:
                rows.append(line)

class SerializationFailure(Exception):
    pass

RETRYABLE = {'40001', '40P01'}   # serialization_failure, deadlock_detected

def run_transaction(conn, body, name, max_attempts=5):
    for attempt in range(1, max_attempts + 1):
        conn.execute('BEGIN ISOLATION LEVEL SERIALIZABLE')
        try:
            result = body(conn, attempt)
            _, state = conn.execute('COMMIT')
            if state in RETRYABLE:
                raise SerializationFailure(state)
            print(f'{name}: attempt {attempt} committed -> {result}')
            return result
        except SerializationFailure as e:
            conn.execute('ROLLBACK')
            delay = random.uniform(0, 0.05 * 2 ** attempt)    # exponential backoff with jitter
            print(f'{name}: attempt {attempt} failed with SQLSTATE {e}, retrying in {delay:.3f}s')
            time.sleep(delay)
    raise RuntimeError(f'{name}: gave up after {max_attempts} attempts')

barrier = threading.Barrier(2)   # only to force both first attempts to overlap

def go_off_duty(doctor):
    def body(conn, attempt):
        rows, state = conn.execute('SELECT count(*) FROM on_call WHERE on_duty')
        if state in RETRYABLE:
            raise SerializationFailure(state)
        if attempt == 1:
            barrier.wait()
        if int(rows[0]) < 2:
            return 'refused: last doctor on duty'
        _, state = conn.execute(f"UPDATE on_call SET on_duty = false WHERE doctor = '{doctor}'")
        if state in RETRYABLE:
            raise SerializationFailure(state)
        return 'went off duty'
    return body

threads = [threading.Thread(target=run_transaction, args=(Conn(), go_off_duty(d), d))
           for d in ('alice', 'bob')]
for t in threads: t.start()
for t in threads: t.join()
print(Conn().execute('SELECT doctor, on_duty FROM on_call ORDER BY doctor')[0])
```

```text
alice: attempt 1 failed with SQLSTATE 40001, retrying in 0.064s
bob: attempt 1 committed -> went off duty
alice: attempt 2 committed -> refused: last doctor on duty
['alice|t', 'bob|f', 'carol|f']
```

Which doctor loses the race varies from run to run; exactly one goes off duty every time. (The f-string SQL is acceptable only because the doctor names are constants here; real code must use bind parameters.)

### 9.3 Making serialization failures rare

- Keep serializable transactions short, and declare read-only ones `READ ONLY` (a read-only transaction can only be a victim in very specific patterns, and with `DEFERRABLE` never).
- Make sure the conflict detection works on index ranges, not whole tables: SSI takes predicate locks on the index pages it scans, but on the *whole relation* when it does a sequential scan, so a missing index turns every concurrent writer into a conflict.
- `max_pred_locks_per_transaction` and `max_pred_locks_per_relation` control when fine-grained predicate locks are promoted to coarser ones (more false positives).
- Do the conflict-prone write as early as possible in the transaction, or take an explicit row lock, so the conflict shows up as a short lock wait instead of an abort at commit.

---

## 10. Row-level locks

### 10.1 The four PostgreSQL row lock modes

Every `UPDATE` and `DELETE` locks the rows it modifies until the end of the transaction; `SELECT ... FOR <mode>` locks rows without modifying them. PostgreSQL has four modes, from strongest to weakest:

| Clause | Taken implicitly by | Purpose |
|---|---|---|
| `FOR UPDATE` | `DELETE`; `UPDATE` that changes a column used by a unique index that can be referenced by a foreign key | "I am going to change or delete this row, including its key" |
| `FOR NO KEY UPDATE` | `UPDATE` that changes only non-key columns | "I will change this row but not its identity" |
| `FOR SHARE` | (nothing implicit) | "Nobody may change this row while I rely on it" |
| `FOR KEY SHARE` | foreign-key checks (inserting or updating a referencing row) | "Nobody may delete this row or change its key" |

Conflict matrix (X = the requested mode must wait for the held mode):

| Requested \ Held | FOR KEY SHARE | FOR SHARE | FOR NO KEY UPDATE | FOR UPDATE |
|---|---|---|---|---|
| FOR KEY SHARE | | | | X |
| FOR SHARE | | | X | X |
| FOR NO KEY UPDATE | | X | X | X |
| FOR UPDATE | X | X | X | X |

Row locks never block plain `SELECT`s: readers see the last committed version through MVCC. They only block other lockers and writers.

The split between `FOR UPDATE` and `FOR NO KEY UPDATE` exists so that foreign-key checks do not serialize behind ordinary updates. Updating a product's price does not block someone inserting an order line for that product; locking the product `FOR UPDATE` does. The `pgrowlocks` extension (in contrib) shows row locks, which are not in `pg_locks` because they live in the tuple headers:

```text
-- 1. a non-key UPDATE does not block foreign-key checks
A> BEGIN;
BEGIN
A> UPDATE products SET price = price * 1.10 WHERE product_id = 15;
UPDATE 1
B> BEGIN;
BEGIN
B> INSERT INTO order_items VALUES (4, 15, 1, 14.50);
INSERT 0 1
C> SELECT * FROM pgrowlocks('products');
 locked_row | locker | multi |     xids      |               modes               |     pids      
------------+--------+-------+---------------+-----------------------------------+---------------
 (0,41)     |      3 | t     | {16804,16805} | {"No Key Update","For Key Share"} | {23018,23016}
(1 row)

B> ROLLBACK;
ROLLBACK
A> ROLLBACK;
ROLLBACK
-- 2. SELECT ... FOR UPDATE does block them
A> BEGIN;
BEGIN
A> SELECT price FROM products WHERE product_id = 15 FOR UPDATE;
 price 
-------
 14.50
(1 row)

B> BEGIN;
BEGIN
B> INSERT INTO order_items VALUES (4, 15, 1, 14.50);
  ... (B is blocked, waiting)
C> SELECT * FROM pgrowlocks('products');
 locked_row | locker | multi |  xids   |     modes      |  pids   
------------+--------+-------+---------+----------------+---------
 (0,41)     |  16806 | f     | {16806} | {"For Update"} | {23018}
(1 row)

A> ROLLBACK;
ROLLBACK
  ... (B unblocks:)
INSERT 0 1
B> ROLLBACK;
ROLLBACK
-- 3. FOR SHARE: readers share, writers wait
A> BEGIN;
BEGIN
A> SELECT stock FROM products WHERE product_id = 15 FOR SHARE;
 stock 
-------
    20
(1 row)

B> SELECT stock FROM products WHERE product_id = 15 FOR SHARE;
 stock 
-------
    20
(1 row)

B> UPDATE products SET stock = stock - 1 WHERE product_id = 15;
  ... (B is blocked, waiting)
A> COMMIT;
COMMIT
  ... (B unblocks:)
UPDATE 1
B> UPDATE products SET stock = 20 WHERE product_id = 15;
UPDATE 1
-- 4. NOWAIT
A> BEGIN;
BEGIN
A> SELECT stock FROM products WHERE product_id = 15 FOR UPDATE;
 stock 
-------
    20
(1 row)

B> SELECT stock FROM products WHERE product_id = 15 FOR UPDATE NOWAIT;
ERROR:  could not obtain lock on row in relation "products"
A> ROLLBACK;
ROLLBACK
```

In part 1, `pgrowlocks` reports a **multixact** (`multi = t`): when several transactions lock the same row, PostgreSQL stores a "multixact ID" in `xmax` that stands for the set of lockers and their modes. Heavy use of `FOR SHARE`/`FOR KEY SHARE` on hot rows (typically by foreign keys pointing at a popular parent row) creates many multixacts, which have their own wraparound and vacuum considerations. The lesson for your own code: use `FOR NO KEY UPDATE` rather than `FOR UPDATE` when you lock a row to update non-key columns, so you do not block foreign-key checks.

### 10.2 NOWAIT and SKIP LOCKED

By default a lock request waits (up to `lock_timeout`, section 11). Two modifiers change that, both supported by PostgreSQL, MySQL 8.0+, MariaDB 10.6+ and Oracle:

- `NOWAIT`: if any row cannot be locked immediately, raise an error at once (part 4 above: SQLSTATE `55P03`; MySQL error 3572).
- `SKIP LOCKED`: silently skip rows that cannot be locked immediately. The result is an *inconsistent view* of the table by design; it is meant for queue-like workloads where any unlocked row will do (section 16.1).

```sql
SELECT ... FOR UPDATE NOWAIT;
SELECT ... FOR UPDATE SKIP LOCKED;
SELECT ... FOR UPDATE OF orders SKIP LOCKED;   -- lock only rows of one table in a join (PostgreSQL, MySQL)
```

In a join, `FOR UPDATE` without `OF` locks rows of every table in the `FROM` clause; `OF table_name` restricts it. `FOR UPDATE` is not allowed with `GROUP BY`, `DISTINCT`, aggregates, `UNION` or window functions in the same query level, because the result rows do not correspond to single table rows.

### 10.3 MySQL row locks

InnoDB has two record lock modes, shared (`S`, from `FOR SHARE`, formerly `LOCK IN SHARE MODE`) and exclusive (`X`, from `FOR UPDATE`, `UPDATE`, `DELETE`), plus the gap, next-key and insert-intention variants shown in section 7.3. There is no equivalent of `FOR NO KEY UPDATE`: foreign-key checks take shared locks on the parent row, so they conflict with any update of the parent row. Locks are taken on *index records*, so the same statement locks different things depending on the index the optimizer chose.

The contrast with part 1 of the PostgreSQL demo above: in MySQL 8.4, a pending price update on product 15 *does* block an order line that references product 15, and `NOWAIT` fails with error 3572:

MySQL 8.4:

```text
A> START TRANSACTION;
A> UPDATE products SET price = price * 1.10 WHERE product_id = 15;
B> SET SESSION innodb_lock_wait_timeout = 2;
B> START TRANSACTION;
B> INSERT INTO order_items VALUES (4, 15, 1, 14.50);
ERROR 1205 (HY000) at line 5: Lock wait timeout exceeded; try restarting transaction
B> ROLLBACK;
A> SELECT 1 FROM products WHERE product_id = 15 FOR UPDATE NOWAIT;
+---+
| 1 |
+---+
| 1 |
+---+
B> SELECT 1 FROM products WHERE product_id = 15 FOR UPDATE NOWAIT;
ERROR 3572 (HY000) at line 9: Statement aborted because lock(s) could not be acquired immediately and NOWAIT is set.
A> ROLLBACK;
```

---

## 11. Table-level locks, lock queues and timeouts

### 11.1 PostgreSQL's eight table lock modes

Every statement takes a table-level lock on each table it touches, released at the end of the transaction. Most of the time you never notice, because the modes taken by ordinary DML do not conflict with each other. They matter for DDL and maintenance.

The modes actually taken by common statements, measured by running each one inside a transaction and querying `pg_locks` (table `lk`, with `lk_parent` as foreign-key target):

```sql
CREATE TABLE lk (id int PRIMARY KEY, ref int, v int);
CREATE TABLE lk_parent (id int PRIMARY KEY);
CREATE VIEW my_table_locks AS
SELECT relation::regclass AS rel, mode
FROM pg_locks
WHERE pid = pg_backend_pid() AND locktype = 'relation'
  AND relation IN ('lk'::regclass, 'lk_parent'::regclass);
-- then, for each statement:  BEGIN; <statement>; SELECT ... FROM my_table_locks; ROLLBACK;
```

```text
SELECT * FROM lk => lk:AccessShareLock
SELECT * FROM lk FOR UPDATE => lk:RowShareLock
SELECT * FROM lk FOR SHARE => lk:RowShareLock
INSERT INTO lk VALUES (1, 1, 1) => lk:RowExclusiveLock
UPDATE lk SET v = 1 => lk:RowExclusiveLock
DELETE FROM lk => lk:RowExclusiveLock
MERGE INTO lk USING (VALUES (1)) s(x) ON lk.id = s.x WHEN NOT MATCHED THEN INSERT VALUES (s.x, 1, 1) => lk:RowExclusiveLock
CREATE INDEX ON lk (v) => lk:ShareLock
ANALYZE lk => lk:ShareUpdateExclusiveLock
ALTER TABLE lk ADD CONSTRAINT lk_ref_fk FOREIGN KEY (ref) REFERENCES lk_parent (id) NOT VALID => lk:AccessShareLock, lk:ShareRowExclusiveLock, lk_parent:AccessShareLock, lk_parent:ShareRowExclusiveLock
ALTER TABLE lk ALTER COLUMN v SET STATISTICS 500 => lk:ShareUpdateExclusiveLock
ALTER TABLE lk ADD COLUMN w int => lk:AccessExclusiveLock
ALTER TABLE lk ALTER COLUMN v TYPE bigint => lk:AccessExclusiveLock, lk:ShareLock
TRUNCATE lk => lk:AccessExclusiveLock, lk:ShareLock
LOCK TABLE lk => lk:AccessExclusiveLock
LOCK TABLE lk IN SHARE MODE => lk:ShareLock
CLUSTER lk USING lk_pkey => lk:AccessExclusiveLock, lk:ShareLock
ALTER TABLE lk ADD CONSTRAINT v_pos CHECK (v > 0) NOT VALID => lk:AccessExclusiveLock
ALTER TABLE lk ENABLE TRIGGER ALL => lk:ShareRowExclusiveLock
REINDEX TABLE lk => lk:ShareLock
ALTER TABLE lk SET (fillfactor = 90) => lk:ShareUpdateExclusiveLock
```

And `ALTER TABLE lk VALIDATE CONSTRAINT v_pos` takes `ShareUpdateExclusiveLock`. (When a mode appears twice, the statement took the weaker one first, e.g. while looking the table up, and then the stronger one; the strongest is what counts. `REINDEX TABLE` takes `ShareLock` on the table and `AccessExclusiveLock` on each index.)

The full picture, from the documentation, with what takes each mode and what it conflicts with:

| Mode | Typical statements | Conflicts with |
|---|---|---|
| ACCESS SHARE | `SELECT` | ACCESS EXCLUSIVE |
| ROW SHARE | `SELECT ... FOR UPDATE/SHARE` | EXCLUSIVE, ACCESS EXCLUSIVE |
| ROW EXCLUSIVE | `INSERT`, `UPDATE`, `DELETE`, `MERGE` | SHARE, SHARE ROW EXCL., EXCLUSIVE, ACCESS EXCL. |
| SHARE UPDATE EXCLUSIVE | `VACUUM` (not FULL), `ANALYZE`, `CREATE INDEX CONCURRENTLY`, `REINDEX CONCURRENTLY`, `VALIDATE CONSTRAINT`, `ALTER TABLE SET (storage params)`, `SET STATISTICS` | SHARE UPDATE EXCL. and everything stronger |
| SHARE | `CREATE INDEX` (non-concurrent) | ROW EXCL., SHARE UPDATE EXCL., SHARE ROW EXCL., EXCLUSIVE, ACCESS EXCL. |
| SHARE ROW EXCLUSIVE | `CREATE TRIGGER`, `ADD FOREIGN KEY`, `ENABLE/DISABLE TRIGGER` | ROW EXCL. and everything stronger, plus itself |
| EXCLUSIVE | `REFRESH MATERIALIZED VIEW CONCURRENTLY` | everything except ACCESS SHARE |
| ACCESS EXCLUSIVE | `DROP TABLE`, `TRUNCATE`, `VACUUM FULL`, `CLUSTER`, `REFRESH MATERIALIZED VIEW`, most `ALTER TABLE` forms, `LOCK TABLE` (default mode) | everything, including plain `SELECT` |

Practical consequences: `CREATE INDEX` blocks writes (but not reads) for its whole duration, so on a live table use `CREATE INDEX CONCURRENTLY`. Adding a foreign key or check constraint scans the whole table under a strong lock; use `ADD CONSTRAINT ... NOT VALID` (brief lock, no scan) followed by `VALIDATE CONSTRAINT` (weaker lock, scan). `ALTER TABLE ... ADD COLUMN` with a constant or no default is a quick catalog change but still needs `ACCESS EXCLUSIVE` for a moment; `ALTER COLUMN ... TYPE` usually rewrites the table under that lock.

### 11.2 The lock queue: why a waiting ALTER blocks everyone

Lock requests on a table are granted in order. A request that conflicts with a lock that is *waiting* in the queue also waits, even if it would be compatible with every lock currently *held*. So a quick `ALTER TABLE` that has to wait for a long-running reader turns into a complete outage for that table: every new query queues up behind the `ALTER`.

```text
A> BEGIN;
BEGIN
A> SELECT count(*) FROM products;
 count 
-------
    15
(1 row)

-- A is now 'idle in transaction', still holding AccessShareLock on products
B> ALTER TABLE products ADD COLUMN weight_kg numeric(6,2);
  ... (B is blocked, waiting)
C> SELECT name FROM products WHERE product_id = 1;
  ... (C is blocked, waiting)
M> SELECT pid, application_name AS app, state, wait_event_type AS wtype,
          pg_blocking_pids(pid) AS blocked_by, left(query, 40) AS query
   FROM pg_stat_activity
   WHERE application_name LIKE 'session_%' AND pid <> pg_backend_pid()
   ORDER BY application_name;
  pid  |    app    |        state        | wtype  | blocked_by |                  query                   
-------+-----------+---------------------+--------+------------+------------------------------------------
 23744 | session_A | idle in transaction | Client | {}         | SELECT count(*) FROM products;
 23745 | session_B | active              | Lock   | {23744}    | ALTER TABLE products ADD COLUMN weight_k
 23743 | session_C | active              | Lock   | {23745}    | SELECT name FROM products WHERE product_
(3 rows)

M> SELECT a.application_name AS app, l.mode, l.granted
   FROM pg_locks l JOIN pg_stat_activity a USING (pid)
   WHERE l.locktype = 'relation' AND l.relation = 'products'::regclass
   ORDER BY a.application_name;
    app    |        mode         | granted 
-----------+---------------------+---------
 session_A | AccessShareLock     | t
 session_B | AccessExclusiveLock | f
 session_C | AccessShareLock     | f
(3 rows)

A> COMMIT;
COMMIT
  ... (B unblocks:)
ALTER TABLE
  ... (C unblocks:)
     name     
--------------
 UltraBook 14
(1 row)

-- cleanup
B> ALTER TABLE products DROP COLUMN weight_kg;
ALTER TABLE
```

Read the chain from `pg_blocking_pids`: C (a trivial primary-key lookup) is blocked by B, the `ALTER`, which is blocked by A, a session that ran one `SELECT` and is now sitting idle inside its transaction. `pg_locks` shows the same thing: A's `AccessShareLock` is granted, B's `AccessExclusiveLock` and C's `AccessShareLock` are not. C's lock is compatible with A's; it waits only because B is ahead of it in the queue. On a busy table, connection pools fill up within seconds.

The defence is to never let DDL wait long. Set `lock_timeout` for migration sessions, and retry the migration in a loop:

```text
A> BEGIN;
BEGIN
A> SELECT count(*) FROM products;
 count 
-------
    15
(1 row)

B> SET lock_timeout = '2s';
SET
B> ALTER TABLE products ADD COLUMN weight_kg numeric(6,2);
ERROR:  canceling statement due to lock timeout
CONTEXT:  waiting for AccessExclusiveLock on relation 16424 of database 16745
C> SELECT name FROM products WHERE product_id = 1;
     name     
--------------
 UltraBook 14
(1 row)

A> COMMIT;
COMMIT
-- statement_timeout limits total run time, not only lock waits
B> SET statement_timeout = '1s';
SET
B> SELECT pg_sleep(5);
ERROR:  canceling statement due to statement timeout
B> RESET statement_timeout; RESET lock_timeout;
RESET
RESET
-- idle_in_transaction_session_timeout ends sessions that sit idle inside a transaction
B> SET idle_in_transaction_session_timeout = '1s';
SET
B> BEGIN;
BEGIN
B> SELECT 1;
 ?column? 
----------
        1
(1 row)

B> SELECT 2;
FATAL:  terminating connection due to idle-in-transaction timeout
server closed the connection unexpectedly
	This probably means the server terminated abnormally
	before or while processing the request.
connection to server was lost
```

With `lock_timeout = '2s'`, B gave up after two seconds, C got through immediately afterwards, and a migration tool can simply retry B later. (The `CONTEXT` line names the table by OID; `SELECT 16424::regclass` turns it into a name.)

### 11.3 The timeout settings

| Setting (PostgreSQL) | What it limits | Error |
|---|---|---|
| `lock_timeout` | how long any single lock wait may last (table, row, advisory...) | `55P03` canceling statement due to lock timeout |
| `statement_timeout` | total run time of each statement, including lock waits | `57014` canceling statement due to statement timeout |
| `idle_in_transaction_session_timeout` | time a session may sit idle *inside* an open transaction; the session is **terminated** | `25P03` (FATAL, connection closed) |
| `transaction_timeout` (PostgreSQL 17+) | total duration of a transaction, idle or not; the session is terminated | `25P04` (FATAL) |
| `idle_session_timeout` | time a session may sit idle *outside* a transaction | `57P05` (FATAL) |
| `deadlock_timeout` | how long to wait before running the deadlock detector (default 1 s); also the threshold for `log_lock_waits` | |

All of them can be set per session, per transaction (`SET LOCAL`), per role or per database (`ALTER ROLE app SET statement_timeout = '30s'`). A sensible production baseline: a `statement_timeout` for application roles, a short `lock_timeout` for migrations, `idle_in_transaction_session_timeout` of a few minutes for everyone, and `log_lock_waits = on` (it is on by default since PostgreSQL 18).

MySQL equivalents: `innodb_lock_wait_timeout` (row locks, default 50 s), `lock_wait_timeout` (metadata locks such as those taken by DDL, default 31536000 s, i.e. one year), `max_execution_time` (milliseconds, `SELECT` only), and `wait_timeout` (idle connection). MySQL also has the metadata-lock queue problem; section 13 reproduces it.

### 11.4 LOCK TABLE

You can take a table lock explicitly. It lasts until the end of the transaction (there is no `UNLOCK TABLE` in PostgreSQL):

```sql
BEGIN;
LOCK TABLE products IN SHARE ROW EXCLUSIVE MODE;   -- blocks other writers and other SHARE ROW EXCLUSIVE lockers
-- ...
COMMIT;
```

`LOCK TABLE ... NOWAIT` fails immediately instead of waiting. MySQL's `LOCK TABLES t WRITE` is different: it is session-level, implicitly commits the open transaction, and restricts the session to the locked tables until `UNLOCK TABLES`; with InnoDB it is rarely needed.

---

## 12. Deadlocks

A deadlock is a cycle of lock waits: A waits for B, B waits for A. Neither can proceed, so the database must abort one of them. PostgreSQL checks for cycles after a lock wait has lasted `deadlock_timeout` (1 s); InnoDB checks immediately on every lock wait (`innodb_deadlock_detect = ON`). The classic cause is two transactions updating the same rows in opposite orders, for example two transfers between the same accounts in opposite directions:

```text
A> BEGIN;
BEGIN
B> BEGIN;
BEGIN
A> UPDATE accounts SET balance = balance - 10 WHERE account_id = 1;
UPDATE 1
B> UPDATE accounts SET balance = balance - 20 WHERE account_id = 2;
UPDATE 1
A> UPDATE accounts SET balance = balance + 10 WHERE account_id = 2;
  ... (A is blocked, waiting)
B> UPDATE accounts SET balance = balance + 20 WHERE account_id = 1;
ERROR:  deadlock detected
DETAIL:  Process 25117 waits for ShareLock on transaction 16985; blocked by process 25116.
Process 25116 waits for ShareLock on transaction 16986; blocked by process 25117.
HINT:  See server log for query details.
CONTEXT:  while updating tuple (0,35) in relation "accounts"
  ... (A unblocks:)
UPDATE 1
A> ROLLBACK;
ROLLBACK
B> ROLLBACK;
ROLLBACK
```

The error tells you which processes and which transaction IDs formed the cycle, and the server log (with `log_lock_waits` on) adds the statements:

```text
ERROR:  deadlock detected
DETAIL:  Process 11944 waits for ShareLock on transaction 1846; blocked by process 11943.
	Process 11943 waits for ShareLock on transaction 1847; blocked by process 11944.
	Process 11944: UPDATE accounts SET balance = balance + 20 WHERE account_id = 1;
	Process 11943: UPDATE accounts SET balance = balance + 10 WHERE account_id = 2;
HINT:  See server log for query details.
CONTEXT:  while updating tuple (0,3) in relation "accounts"
```

("ShareLock on transaction N" is how a row lock wait looks in PostgreSQL: the waiter waits for the *transaction* that holds the row lock to end. The process IDs in this log excerpt are from an earlier run of the same demo.) The victim's transaction is aborted entirely; the survivor continues as if nothing happened.

MySQL 8.4, the same demo:

```text
A> START TRANSACTION;
B> START TRANSACTION;
A> UPDATE accounts SET balance = balance - 10 WHERE account_id = 1;
B> UPDATE accounts SET balance = balance - 20 WHERE account_id = 2;
A> UPDATE accounts SET balance = balance + 10 WHERE account_id = 2;
  ... (A is blocked, waiting)
B> UPDATE accounts SET balance = balance + 20 WHERE account_id = 1;
ERROR 1213 (40001) at line 5: Deadlock found when trying to get lock; try restarting transaction
  ... (A unblocks:)
A> ROLLBACK;
B> ROLLBACK;
```

In MySQL the deadlock rolls back the victim's **whole transaction** (unlike most other errors), and `SHOW ENGINE INNODB STATUS` has a `LATEST DETECTED DEADLOCK` section with both transactions, their statements and their locks. `innodb_print_all_deadlocks = ON` writes every deadlock to the error log.

How to avoid deadlocks:

1. **Lock in a consistent order.** If every transaction touches accounts in ascending `account_id` order, a cycle cannot form. The simplest way is to lock everything up front with one ordered statement:

```text
A> BEGIN;
BEGIN
B> BEGIN;
BEGIN
A> SELECT account_id FROM accounts WHERE account_id IN (1, 2)
   ORDER BY account_id FOR UPDATE;
 account_id 
------------
          1
          2
(2 rows)

B> SELECT account_id FROM accounts WHERE account_id IN (2, 1)
   ORDER BY account_id FOR UPDATE;
  ... (B is blocked, waiting)
A> UPDATE accounts SET balance = balance - 10 WHERE account_id = 1;
UPDATE 1
A> UPDATE accounts SET balance = balance + 10 WHERE account_id = 2;
UPDATE 1
A> COMMIT;
COMMIT
  ... (B unblocks:)
 account_id 
------------
          1
          2
(2 rows)

B> UPDATE accounts SET balance = balance - 20 WHERE account_id = 2;
UPDATE 1
B> UPDATE accounts SET balance = balance + 20 WHERE account_id = 1;
UPDATE 1
B> COMMIT;
COMMIT
A> SELECT * FROM accounts ORDER BY account_id;
 account_id | owner | balance 
------------+-------+---------
          1 | Alice |  310.00
          2 | Bruno |  290.00
(2 rows)

-- cleanup
A> UPDATE accounts SET balance = 300;
UPDATE 2
```

   B waited instead of deadlocking, then did its work. (A single `UPDATE ... WHERE account_id IN (1, 2)` also locks rows in whatever order the scan returns them, which is usually but not reliably index order; the explicit `ORDER BY ... FOR UPDATE` makes it deterministic.)
2. Keep transactions short, so the window for a cycle is small.
3. In MySQL, prefer `READ COMMITTED` if gap-lock deadlocks are frequent, and make sure locking statements use selective indexes.
4. Treat deadlock errors as retryable (SQLSTATE `40P01` in PostgreSQL, `40001` / error 1213 in MySQL). Occasional deadlocks are normal in busy systems; frequent ones point to an ordering problem.
5. Foreign keys can participate in deadlocks: inserting child rows takes `FOR KEY SHARE` on the parents; two transactions inserting children of the same two parents and then updating the parents can deadlock.

---

## 13. Inspecting locks and blocked sessions

### 13.1 PostgreSQL

| View / function | Shows |
|---|---|
| `pg_stat_activity` | one row per backend: `state` (`active`, `idle`, `idle in transaction`, `idle in transaction (aborted)`), `wait_event_type`/`wait_event` (`Lock` means a heavyweight lock wait), `xact_start`, `query_start`, `state_change`, `backend_xid`, `backend_xmin`, `query` |
| `pg_locks` | every heavyweight lock held or awaited: `locktype` (`relation`, `transactionid`, `tuple`, `advisory`, `virtualxid`, ...), `mode`, `granted`, `pid`, `waitstart` |
| `pg_blocking_pids(pid)` | array of PIDs that block the given PID, including those ahead of it in the lock queue |
| `pg_safe_snapshot_blocking_pids(pid)` | the same for `SERIALIZABLE READ ONLY DEFERRABLE` waiters |
| `pgrowlocks('table')` (extension) | row locks in a table (reads the table: expensive on big tables) |

A query worth keeping at hand, the blocking tree:

```sql
SELECT a.pid,
       pg_blocking_pids(a.pid)       AS blocked_by,
       a.state,
       a.wait_event_type || ':' || a.wait_event AS waiting_on,
       now() - a.xact_start          AS xact_age,
       left(a.query, 60)             AS query
FROM pg_stat_activity a
WHERE a.pid <> pg_backend_pid()
  AND (cardinality(pg_blocking_pids(a.pid)) > 0
       OR a.pid IN (SELECT unnest(pg_blocking_pids(b.pid)) FROM pg_stat_activity b))
ORDER BY a.xact_start;
```

Run from a third session while A holds a row lock and B waits for it:

```text
A> BEGIN;
BEGIN
A> UPDATE accounts SET balance = balance WHERE account_id = 1;
UPDATE 1
B> UPDATE accounts SET balance = balance + 0 WHERE account_id = 1;
  ... (B is blocked, waiting)
M> SELECT a.pid,
          pg_blocking_pids(a.pid)       AS blocked_by,
          a.state,
          a.wait_event_type || ':' || a.wait_event AS waiting_on,
          now() - a.xact_start          AS xact_age,
          left(a.query, 60)             AS query
   FROM pg_stat_activity a
   WHERE a.pid <> pg_backend_pid()
     AND (cardinality(pg_blocking_pids(a.pid)) > 0
          OR a.pid IN (SELECT unnest(pg_blocking_pids(b.pid)) FROM pg_stat_activity b))
   ORDER BY a.xact_start;
  pid  | blocked_by |        state        |     waiting_on     |    xact_age     |                            query                             
-------+------------+---------------------+--------------------+-----------------+--------------------------------------------------------------
 53946 | {}         | idle in transaction | Client:ClientRead  | 00:00:01.003216 | UPDATE accounts SET balance = balance WHERE account_id = 1;
 53947 | {53946}    | active              | Lock:transactionid | 00:00:01.000369 | UPDATE accounts SET balance = balance + 0 WHERE account_id =
(2 rows)

A> ROLLBACK;
ROLLBACK
  ... (B unblocks:)
UPDATE 1
```

`Lock:transactionid` is a row-lock wait (B waits for A's transaction to finish); `Client:ClientRead` on an `idle in transaction` session means the server is waiting for the *application* to send the next statement. The lock-queue demo in section 11.2 shows the same building blocks for a table lock. To end a blocker: `SELECT pg_cancel_backend(pid)` cancels its current statement (useless for an idle-in-transaction session, which has no statement running), `SELECT pg_terminate_backend(pid)` closes its connection and rolls back its transaction.

### 13.2 MySQL and MariaDB

| MySQL 8.4 | Shows |
|---|---|
| `performance_schema.data_locks` | every InnoDB lock held or awaited: `lock_type` (`TABLE`/`RECORD`), `lock_mode` (`S`, `X`, `IX`, `X,GAP`, `X,REC_NOT_GAP`, `X,INSERT_INTENTION`...), `lock_status`, `lock_data` (the index key) |
| `performance_schema.data_lock_waits` | who waits for whom (pairs of lock IDs / threads) |
| `sys.innodb_lock_waits` | a friendly join of the two, with the blocking statement and a ready-made `KILL` |
| `performance_schema.metadata_locks` | metadata (table-definition) locks, the ones DDL waits for |
| `information_schema.innodb_trx` | open InnoDB transactions, their start time, state, rows locked |
| `SHOW ENGINE INNODB STATUS` | text dump including `LATEST DETECTED DEADLOCK` and `TRANSACTIONS` |

MariaDB 11.4 does not have `data_locks`; it uses `information_schema.innodb_locks` / `innodb_lock_waits` (populated only while a wait exists) plus `innodb_trx`, and `metadata_lock_info` with the plugin of that name.

A row-lock wait and a metadata-lock pile-up on MySQL 8.4:

```text
-- row lock wait
A> START TRANSACTION;
A> UPDATE products SET stock = stock - 1 WHERE product_id = 9;
B> SET SESSION innodb_lock_wait_timeout = 5;
B> START TRANSACTION;
B> UPDATE products SET stock = stock + 1 WHERE product_id = 2;
B> UPDATE products SET stock = stock - 1 WHERE product_id = 9;
  ... (B is blocked, waiting)
M> SELECT waiting_pid, waiting_query, blocking_pid, blocking_query,
          wait_age, sql_kill_blocking_connection
   FROM sys.innodb_lock_waits\G
*************************** 1. row ***************************
                 waiting_pid: 869
               waiting_query: UPDATE products SET stock = stock - 1 WHERE product_id = 9
                blocking_pid: 872
              blocking_query: NULL
                    wait_age: 00:00:01
sql_kill_blocking_connection: KILL 872
  ... (B unblocks:)
ERROR 1205 (HY000) at line 7: Lock wait timeout exceeded; try restarting transaction
-- the timed-out statement was rolled back, but B's earlier UPDATE is still pending
B> SELECT product_id, stock FROM products WHERE product_id IN (2, 9);
+------------+-------+
| product_id | stock |
+------------+-------+
|          2 |     6 |
|          9 |     8 |
+------------+-------+
B> ROLLBACK;
A> ROLLBACK;
-- metadata lock queue: the MySQL version of the ALTER TABLE pile-up
A> START TRANSACTION;
A> SELECT count(*) FROM products;
+----------+
| count(*) |
+----------+
|       15 |
+----------+
B> ALTER TABLE products ADD COLUMN weight_kg decimal(6,2);
  ... (B is blocked, waiting)
C> SELECT name FROM products WHERE product_id = 1;
  ... (C is blocked, waiting)
M> SELECT id, state, left(info, 50) AS info FROM information_schema.processlist
   WHERE db = 'g11' AND command = 'Query' AND id <> CONNECTION_ID() ORDER BY id;
+-----+---------------------------------+----------------------------------------------------+
| id  | state                           | info                                               |
+-----+---------------------------------+----------------------------------------------------+
| 869 | Waiting for table metadata lock | ALTER TABLE products ADD COLUMN weight_kg decimal( |
| 870 | Waiting for table metadata lock | SELECT name FROM products WHERE product_id = 1     |
+-----+---------------------------------+----------------------------------------------------+
A> COMMIT;
  ... (B unblocks:)
  ... (C unblocks:)
+--------------+
| name         |
+--------------+
| UltraBook 14 |
+--------------+
B> ALTER TABLE products DROP COLUMN weight_kg;
```

Notes on this output: `blocking_query` is `NULL` because the blocking session is idle (its statement already finished; only its transaction is still open), which is the most common real-world case and the reason `sql_kill_blocking_connection` is provided. After the lock wait timeout, B's *first* update (product 2: stock 5 to 6) is still part of its open transaction: only the timed-out statement was rolled back. And the processlist shows the MySQL version of section 11.2: the `ALTER TABLE` waits for A's metadata lock, and the plain `SELECT` queues behind the `ALTER`. Set `lock_wait_timeout` low (for example `SET SESSION lock_wait_timeout = 5`) in migration sessions.

---

## 14. Advisory locks

Advisory locks are locks on *numbers* that mean whatever your application decides: "only one instance of the nightly job runs", "only one process rebuilds the cache for customer 42". The database enforces mutual exclusion but attaches no meaning. They avoid the need for a dummy "locks" table, they are not tied to any row, and they do not cause table bloat.

PostgreSQL functions (all take one `bigint` key or two `int` keys):

| Function | Scope | Waits? |
|---|---|---|
| `pg_advisory_lock(k)` / `pg_advisory_unlock(k)` | session (held until unlocked or disconnect, survives `COMMIT` and `ROLLBACK`) | yes |
| `pg_try_advisory_lock(k)` | session | no, returns `true`/`false` |
| `pg_advisory_xact_lock(k)` | transaction (released automatically at commit/rollback; cannot be unlocked manually) | yes |
| `pg_try_advisory_xact_lock(k)` | transaction | no |
| `..._shared` variants | shared instead of exclusive | |
| `pg_advisory_unlock_all()` | releases all session-level advisory locks | |

Session-level locks are re-entrant (locking twice needs two unlocks). Map a name to a number with `hashtext()` or your own table of constants:

```text
A> SELECT pg_advisory_lock(hashtext('nightly-report'));
 pg_advisory_lock 
------------------

(1 row)

B> SELECT pg_try_advisory_lock(hashtext('nightly-report'));
 pg_try_advisory_lock 
----------------------
 f
(1 row)

B> BEGIN;
BEGIN
B> SELECT pg_advisory_xact_lock(hashtext('nightly-report'));
  ... (B is blocked, waiting)
M> SELECT a.application_name AS app, l.locktype, l.objid, l.mode, l.granted
   FROM pg_locks l JOIN pg_stat_activity a USING (pid)
   WHERE l.locktype = 'advisory' ORDER BY app;
    app    | locktype |   objid   |     mode      | granted 
-----------+----------+-----------+---------------+---------
 session_A | advisory | 759228614 | ExclusiveLock | t
 session_B | advisory | 759228614 | ExclusiveLock | f
(2 rows)

A> SELECT pg_advisory_unlock(hashtext('nightly-report'));
 pg_advisory_unlock 
--------------------
 t
(1 row)

  ... (B unblocks:)
 pg_advisory_xact_lock 
-----------------------

(1 row)

B> COMMIT;
COMMIT
-- the xact-level lock was released at COMMIT; the session-level unlock now finds nothing
B> SELECT pg_advisory_unlock(hashtext('nightly-report'));
WARNING:  you don't own a lock of type ExclusiveLock
 pg_advisory_unlock 
--------------------
 f
(1 row)
```

Prefer the transaction-scoped variants: they cannot leak. Session-level advisory locks are dangerous behind a transaction-mode connection pooler (PgBouncer in `transaction` mode), because the lock stays with the server connection after your client has moved on, and another client may be handed that connection, lock and all.

MySQL and MariaDB have named locks, always session-scoped (not released by `COMMIT`), with a timeout in seconds:

MySQL 8.4:

```text
A> SELECT GET_LOCK('nightly-report', 0) AS got;
+------+
| got  |
+------+
|    1 |
+------+
B> SELECT GET_LOCK('nightly-report', 2) AS got, IS_USED_LOCK('nightly-report') = CONNECTION_ID() AS mine;
+------+------+
| got  | mine |
+------+------+
|    0 |    0 |
+------+------+
A> SELECT RELEASE_LOCK('nightly-report') AS released;
+----------+
| released |
+----------+
|        1 |
+----------+
B> SELECT GET_LOCK('nightly-report', 0) AS got;
+------+
| got  |
+------+
|    1 |
+------+
B> SELECT RELEASE_LOCK('nightly-report') AS released;
+----------+
| released |
+----------+
|        1 |
+----------+
```

`GET_LOCK(name, timeout)` returns 1 (acquired), 0 (timed out) or `NULL` (error); `IS_FREE_LOCK`, `IS_USED_LOCK` and `RELEASE_ALL_LOCKS()` complete the set. Since MySQL 5.7 a session can hold several named locks at once.

---

## 15. Optimistic versus pessimistic concurrency control

There are two broad strategies for "two people edit the same thing":

- **Pessimistic**: lock first, then work. `SELECT ... FOR UPDATE` (or `FOR NO KEY UPDATE`) inside a transaction; the second user waits. Correct and simple, but only works while a transaction is open, so it is suitable for work that takes milliseconds, not for a user who opens an edit form and goes to lunch.
- **Optimistic**: do not lock; detect at write time that someone else changed the row since you read it, and reject or merge. The usual implementation is a **version column** (or an `updated_at` timestamp, or comparing all old values) checked in the `UPDATE`'s `WHERE` clause. The read and the write can be in different transactions, even different HTTP requests.

```sql
CREATE TABLE documents (
    doc_id   integer PRIMARY KEY,
    body     text    NOT NULL,
    version  integer NOT NULL DEFAULT 1
);
INSERT INTO documents VALUES (1, 'Draft of the returns policy', 1);
```

```text
-- both users open the edit form (no transaction is held open)
A> SELECT body, version FROM documents WHERE doc_id = 1;
            body             | version 
-----------------------------+---------
 Draft of the returns policy |       1
(1 row)

B> SELECT body, version FROM documents WHERE doc_id = 1;
            body             | version 
-----------------------------+---------
 Draft of the returns policy |       1
(1 row)

-- A saves first
A> UPDATE documents
   SET body = 'Returns accepted within 30 days', version = version + 1
   WHERE doc_id = 1 AND version = 1
   RETURNING version;
 version 
---------
       2
(1 row)

UPDATE 1
-- B saves with the version it read: zero rows match, so the app reports a conflict
B> UPDATE documents
   SET body = 'Returns accepted within 14 days', version = version + 1
   WHERE doc_id = 1 AND version = 1
   RETURNING version;
 version 
---------
(0 rows)

UPDATE 0
B> SELECT body, version FROM documents WHERE doc_id = 1;
              body               | version 
---------------------------------+---------
 Returns accepted within 30 days |       2
(1 row)
```

The conditional `UPDATE` is atomic: the version check and the write happen under the row lock, so two writers can never both succeed with the same old version. The application turns "0 rows updated" into an HTTP 409 Conflict or a "someone else changed this document, reload?" dialog. `RETURNING version` hands the new version back for the next edit. In MySQL, use `ROW_COUNT()` or the driver's affected-row count (careful: MySQL reports *changed* rows by default, so an update that writes identical values reports 0 unless the client sets `CLIENT_FOUND_ROWS`; including `version = version + 1` avoids the ambiguity).

| | Optimistic (version check) | Pessimistic (`FOR UPDATE`) |
|---|---|---|
| Holds locks between read and write | no | yes, for the whole transaction |
| Works across requests / user think time | yes | no |
| Behaviour under high contention | many rejected writes, retries | waiting, possible deadlocks |
| Best for | low-conflict edits, web forms, APIs (`ETag`/`If-Match`) | short critical sections with real contention (stock, balances, queues) |

ORMs implement optimistic locking natively: JPA/Hibernate `@Version`, Entity Framework concurrency tokens, Rails `lock_version`, Django via third-party packages or a manual `filter(version=v).update(...)`.

---

## 16. Concurrency patterns

### 16.1 A job queue with SKIP LOCKED

A table used as a work queue, with several workers claiming jobs concurrently:

```sql
CREATE TABLE jobs (
    job_id     bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    payload    text   NOT NULL,
    status     text   NOT NULL DEFAULT 'queued' CHECK (status IN ('queued','running','done','failed')),
    locked_by  text,
    created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX jobs_queued_idx ON jobs (job_id) WHERE status = 'queued';
INSERT INTO jobs (payload) VALUES ('send invoice 1'), ('send invoice 2'), ('send invoice 3'), ('send invoice 4');
```

The naive version uses `FOR UPDATE` without `SKIP LOCKED`: both workers want "the oldest queued job", so the second one waits for the first to *finish its whole job*:

```text
A> BEGIN;
BEGIN
A> UPDATE jobs SET status = 'running', locked_by = 'worker-A'
   WHERE job_id = (
       SELECT job_id FROM jobs
       WHERE status = 'queued'
       ORDER BY job_id
       LIMIT 1
       FOR UPDATE
   )
   RETURNING job_id, payload;
 job_id |    payload     
--------+----------------
      1 | send invoice 1
(1 row)

UPDATE 1
B> BEGIN;
BEGIN
B> UPDATE jobs SET status = 'running', locked_by = 'worker-B'
   WHERE job_id = (
       SELECT job_id FROM jobs
       WHERE status = 'queued'
       ORDER BY job_id
       LIMIT 1
       FOR UPDATE
   )
   RETURNING job_id, payload;
  ... (B is blocked, waiting)
-- A does the work, marks the job done and commits
A> UPDATE jobs SET status = 'done' WHERE job_id = 1;
UPDATE 1
A> COMMIT;
COMMIT
  ... (B unblocks:)
 job_id |    payload     
--------+----------------
      2 | send invoice 2
(1 row)

UPDATE 1
B> COMMIT;
COMMIT
A> SELECT job_id, status, locked_by FROM jobs ORDER BY job_id;
 job_id | status  | locked_by 
--------+---------+-----------
      1 | done    | worker-A
      2 | running | worker-B
      3 | queued  | (null)
      4 | queued  | (null)
(4 rows)

-- cleanup
A> UPDATE jobs SET status = 'queued', locked_by = NULL;
UPDATE 4
```

The workers are serialized: B did nothing until A committed. (When A committed, B re-checked job 1, found it was no longer `queued`, and moved on to job 2. That is `READ COMMITTED` re-evaluation from section 6.6 at work; without it B would have claimed nothing.) With `SKIP LOCKED`, B ignores the locked row and takes the next one immediately:

```text
A> BEGIN;
BEGIN
A> UPDATE jobs SET status = 'running', locked_by = 'worker-A'
   WHERE job_id = (
       SELECT job_id FROM jobs
       WHERE status = 'queued'
       ORDER BY job_id
       LIMIT 1
       FOR UPDATE SKIP LOCKED
   )
   RETURNING job_id, payload;
 job_id |    payload     
--------+----------------
      1 | send invoice 1
(1 row)

UPDATE 1
B> BEGIN;
BEGIN
B> UPDATE jobs SET status = 'running', locked_by = 'worker-B'
   WHERE job_id = (
       SELECT job_id FROM jobs
       WHERE status = 'queued'
       ORDER BY job_id
       LIMIT 1
       FOR UPDATE SKIP LOCKED
   )
   RETURNING job_id, payload;
 job_id |    payload     
--------+----------------
      2 | send invoice 2
(1 row)

UPDATE 1
-- A does the work, marks the job done and commits
A> UPDATE jobs SET status = 'done' WHERE job_id = 1;
UPDATE 1
A> COMMIT;
COMMIT
B> COMMIT;
COMMIT
A> SELECT job_id, status, locked_by FROM jobs ORDER BY job_id;
 job_id | status  | locked_by 
--------+---------+-----------
      1 | done    | worker-A
      2 | running | worker-B
      3 | queued  | (null)
      4 | queued  | (null)
(4 rows)

-- cleanup
A> UPDATE jobs SET status = 'queued', locked_by = NULL;
UPDATE 4
```

Design notes for production queues:

- Two styles. (a) Hold the row lock for the duration of the job, as above: if the worker crashes, its transaction rolls back and the job becomes `queued` again automatically, but you hold a transaction open for the job's duration. (b) Claim in a short transaction (`UPDATE ... SET status = 'running', locked_by = ..., locked_at = now() ... RETURNING`), commit, do the work, then mark it `done` in another short transaction; a reaper re-queues `running` jobs whose `locked_at` is too old. Style (b) scales better and survives long jobs.
- A partial index on the queued rows keeps the claim query fast as the table fills with finished jobs; delete or archive finished jobs regularly (dead tuples in a queue table are a classic vacuum problem).
- `DELETE FROM jobs WHERE job_id = (SELECT ... FOR UPDATE SKIP LOCKED LIMIT 1) RETURNING *` is the minimal "pop" if you do not need history.
- `LISTEN`/`NOTIFY` (PostgreSQL) lets idle workers sleep until a job arrives instead of polling.
- MySQL 8.0+ and MariaDB 10.6+ support `FOR UPDATE SKIP LOCKED` too, but MySQL refuses an `UPDATE` whose subquery reads the table being updated (`ERROR 1093 (HY000): You can't specify target table 'jobs' for update in FROM clause`); claim with `SELECT job_id ... FOR UPDATE SKIP LOCKED LIMIT 1` first, then `UPDATE ... WHERE job_id = ?` in the same transaction.

### 16.2 Counters and hot rows

A single row that every transaction updates (a global counter, an inventory row for a best-seller, a "last invoice number" row) serializes all those transactions: each must wait for the previous holder of the row lock to commit. Throughput is then bounded by commit latency, regardless of how many cores you have.

A measurement with `pgbench`, 16 clients for 10 seconds, each transaction a single `UPDATE`:

```sql
CREATE TABLE page_views (page text PRIMARY KEY, views bigint NOT NULL DEFAULT 0);
INSERT INTO page_views VALUES ('/home', 0);
CREATE TABLE page_views_sharded (
    page  text     NOT NULL,
    shard smallint NOT NULL,
    views bigint   NOT NULL DEFAULT 0,
    PRIMARY KEY (page, shard)
);
INSERT INTO page_views_sharded SELECT '/home', s, 0 FROM generate_series(0, 15) AS s;
```

```text
-- hot.sql
UPDATE page_views SET views = views + 1 WHERE page = '/home';
-- sharded.sql
\set shard random(0, 15)
UPDATE page_views_sharded SET views = views + 1 WHERE page = '/home' AND shard = :shard;
```

```sh
pgbench -n -c 16 -j 4 -T 10 -f hot.sql g11
pgbench -n -c 16 -j 4 -T 10 -f sharded.sql g11
```

```text
number of transactions actually processed: 1266
latency average = 127.719 ms
tps = 125.275153 (without initial connection time)
number of transactions actually processed: 7249
latency average = 22.103 ms
tps = 723.886342 (without initial connection time)
```

```sql
SELECT (SELECT views FROM page_views) AS hot_total,
       (SELECT sum(views) FROM page_views_sharded) AS sharded_total;
```

```text
 hot_total | sharded_total 
-----------+---------------
      1266 |          7249
```

Spreading the counter over 16 rows gave almost six times the throughput on this (shared, modest) test server; absolute numbers will differ on yours, the shape will not. Reading the total costs a `sum()` over 16 rows. A first attempt at the sharded script used `WHERE shard = floor(random() * 16)::int` directly in SQL, and lost about half the increments: `random()` is volatile, so it is evaluated *per row*, and the `WHERE` clause matched zero, one or several shards at random. Compute the random shard once, outside the predicate (here with pgbench's `\set`; in an application, in the client or a CTE).

Other ways to cool a hot row:

- **Batch**: accumulate increments in the application or in an append-only table (`INSERT` never conflicts) and fold them into the counter periodically.
- **Shorten the lock hold time**: do the hot `UPDATE` as the *last* statement before `COMMIT`, not the first, so the lock is held only for the commit itself.
- **Avoid the counter**: `count(*)` on demand, or an estimate (`pg_class.reltuples`), may be good enough.
- **Do not use a counter row for gapless numbering** unless the law requires gapless numbers (some invoice regimes do); then accept the serialization and keep those transactions tiny.

### 16.3 Check-then-insert races and how unique constraints fix them

"If the e-mail is not yet registered, insert it" written as two statements is a race at every isolation level below `SERIALIZABLE`, because the check reads a snapshot in which the other transaction's insert does not exist yet:

```sql
CREATE TABLE newsletter_naive (email text NOT NULL);
CREATE TABLE newsletter (email text PRIMARY KEY);
```

```text
-- naive: check, then insert -- no constraint
A> BEGIN;
BEGIN
B> BEGIN;
BEGIN
A> SELECT count(*) FROM newsletter_naive WHERE email = 'eva@example.com';
 count 
-------
     0
(1 row)

B> SELECT count(*) FROM newsletter_naive WHERE email = 'eva@example.com';
 count 
-------
     0
(1 row)

A> INSERT INTO newsletter_naive VALUES ('eva@example.com');
INSERT 0 1
B> INSERT INTO newsletter_naive VALUES ('eva@example.com');
INSERT 0 1
A> COMMIT;
COMMIT
B> COMMIT;
COMMIT
A> SELECT email, count(*) FROM newsletter_naive GROUP BY email;
      email      | count 
-----------------+-------
 eva@example.com |     2
(1 row)

-- with a PRIMARY KEY the second insert waits for the first, then fails
A> BEGIN;
BEGIN
B> BEGIN;
BEGIN
A> INSERT INTO newsletter VALUES ('eva@example.com');
INSERT 0 1
B> INSERT INTO newsletter VALUES ('eva@example.com');
  ... (B is blocked, waiting)
A> COMMIT;
COMMIT
  ... (B unblocks:)
ERROR:  duplicate key value violates unique constraint "newsletter_pkey"
DETAIL:  Key (email)=(eva@example.com) already exists.
B> ROLLBACK;
ROLLBACK
-- ON CONFLICT DO NOTHING turns the race into a no-op
B> INSERT INTO newsletter VALUES ('eva@example.com')
   ON CONFLICT (email) DO NOTHING;
INSERT 0 0
-- cleanup
A> TRUNCATE newsletter, newsletter_naive;
TRUNCATE TABLE
```

With no constraint, both inserts succeeded and the "unique" e-mail is stored twice. With a primary key (or unique constraint, or unique index), the database resolves the race: the second insert sees the first one's *uncommitted* index entry, waits for that transaction to finish, and then fails (or, if the first one rolled back, succeeds). Unique indexes are the one place where PostgreSQL deliberately looks beyond the snapshot, and that is what makes them a concurrency tool, not only a data-quality tool. `INSERT ... ON CONFLICT DO NOTHING` / `DO UPDATE` (PostgreSQL, SQLite), `INSERT IGNORE` / `ON DUPLICATE KEY UPDATE` (MySQL) or `MERGE` let you handle the conflict without an error (see [Modifying data](07-modifying-data.md); note that PostgreSQL's `MERGE` does not by itself guarantee freedom from unique-violation races, while `ON CONFLICT` does).

The same principle generalizes: whenever the invariant can be written as a constraint (unique, exclusion constraint for overlapping ranges, foreign key, check), let the constraint enforce it instead of application checks. For invariants that cannot (the on-call rule), use `SERIALIZABLE` or explicit locks.

### 16.4 Idempotency keys

Networks fail after the server has done the work but before the client got the answer; the client retries; without protection the customer is charged twice. The client sends a unique **idempotency key** (a UUID generated once per logical operation) and the server stores it with the result under a unique constraint:

```sql
CREATE TABLE payments (
    payment_id       bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    idempotency_key  uuid   NOT NULL UNIQUE,
    order_id         integer NOT NULL REFERENCES orders,
    amount           numeric(10,2) NOT NULL,
    created_at       timestamptz NOT NULL DEFAULT now()
);
```

Here the retry arrives while the first attempt is still in flight:

```text
-- the client retries a payment request (same key) while the first attempt is still running
A> BEGIN;
BEGIN
A> INSERT INTO payments (idempotency_key, order_id, amount)
   VALUES ('5f1c6a1e-8d1b-4b7e-9a51-3f0c2d9e7a10', 9, 249.00)
   ON CONFLICT (idempotency_key) DO NOTHING
   RETURNING payment_id;
 payment_id 
------------
          1
(1 row)

INSERT 0 1
B> BEGIN;
BEGIN
B> INSERT INTO payments (idempotency_key, order_id, amount)
   VALUES ('5f1c6a1e-8d1b-4b7e-9a51-3f0c2d9e7a10', 9, 249.00)
   ON CONFLICT (idempotency_key) DO NOTHING
   RETURNING payment_id;
  ... (B is blocked, waiting)
A> COMMIT;
COMMIT
  ... (B unblocks:)
 payment_id 
------------
(0 rows)

INSERT 0 0
-- no row returned: B looks up the stored result and returns it to the client
B> SELECT payment_id, order_id, amount FROM payments
   WHERE idempotency_key = '5f1c6a1e-8d1b-4b7e-9a51-3f0c2d9e7a10';
 payment_id | order_id | amount 
------------+----------+--------
          1 |        9 | 249.00
(1 row)

B> COMMIT;
COMMIT
```

The second request waited on the unique index for the first transaction, then inserted nothing; `RETURNING` produced no row, which tells the server to look up and return the stored result instead of charging again. In `READ COMMITTED` the follow-up `SELECT` is a new statement with a new snapshot, so it sees the committed payment. Under `REPEATABLE READ` the same pattern raises a serialization error, because the conflicting row is not visible in the transaction's snapshot:

```text
B> BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
B> SELECT 1;
 ?column? 
----------
        1
(1 row)

A> INSERT INTO payments (idempotency_key, order_id, amount)
   VALUES ('0b7d3c52-1f43-4c55-8f0e-6a2b9c1d4e77', 10, 39.99)
   ON CONFLICT (idempotency_key) DO NOTHING
   RETURNING payment_id;
 payment_id 
------------
          1
(1 row)

INSERT 0 1
B> INSERT INTO payments (idempotency_key, order_id, amount)
   VALUES ('0b7d3c52-1f43-4c55-8f0e-6a2b9c1d4e77', 10, 39.99)
   ON CONFLICT (idempotency_key) DO NOTHING
   RETURNING payment_id;
ERROR:  could not serialize access due to concurrent update
B> ROLLBACK;
ROLLBACK
```

so at that level the retry loop (section 9) is part of the pattern. Production versions also store the response body and a request fingerprint (to reject the same key reused with different parameters), and expire old keys.

### 16.5 Sequences and gaps

Sequences (and `GENERATED ... AS IDENTITY`, `serial`, MySQL `AUTO_INCREMENT`) are deliberately **non-transactional**: `nextval()` is never rolled back, so that concurrent inserts never wait for each other to decide who gets which number. Gaps are normal:

```sql
CREATE TABLE tickets (ticket_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, subject text NOT NULL);
INSERT INTO tickets (subject) VALUES ('first');
BEGIN;
INSERT INTO tickets (subject) VALUES ('rolled back');
ROLLBACK;
INSERT INTO tickets (subject) VALUES ('second');
INSERT INTO tickets (subject) VALUES (NULL);
INSERT INTO tickets (subject) VALUES ('third');
SELECT * FROM tickets;
```

```text
CREATE TABLE
INSERT 0 1
BEGIN
INSERT 0 1
ROLLBACK
INSERT 0 1
ERROR:  null value in column "subject" of relation "tickets" violates not-null constraint
DETAIL:  Failing row contains (4, null).
INSERT 0 1
 ticket_id | subject 
-----------+---------
         1 | first
         3 | second
         5 | third
(3 rows)
```

A rolled-back transaction consumed 2, a failed insert consumed 4. Other sources of gaps: `CACHE n` (each session pre-allocates n values and discards unused ones on disconnect), crashes (PostgreSQL logs sequence advances ahead in batches of 32, so up to 32 values can be skipped after a crash), `INSERT ... ON CONFLICT` (the value is drawn before the conflict is known), and in MySQL, rolled-back inserts and `INSERT IGNORE`/`ON DUPLICATE KEY UPDATE` (this is why the MySQL demos above produced product ids 21 and 23).

The second surprise: **IDs are not in commit order.** A transaction that took a lower ID can commit after one that took a higher ID:

```text
A> BEGIN;
BEGIN
A> INSERT INTO tickets (subject) VALUES ('slow writer') RETURNING ticket_id;
 ticket_id 
-----------
         6
(1 row)

INSERT 0 1
B> INSERT INTO tickets (subject) VALUES ('fast writer') RETURNING ticket_id;
 ticket_id 
-----------
         7
(1 row)

INSERT 0 1
-- a reader polling 'WHERE ticket_id > last_seen' now records last_seen = 7
B> SELECT max(ticket_id) FROM tickets;
 max 
-----
   7
(1 row)

A> COMMIT;
COMMIT
-- ticket 6 appears later, behind the reader's watermark
B> SELECT * FROM tickets ORDER BY ticket_id;
 ticket_id |   subject   
-----------+-------------
         1 | first
         3 | second
         5 | third
         6 | slow writer
         7 | fast writer
(5 rows)
```

A consumer that polls `WHERE ticket_id > :last_seen` and remembered 7 will never see ticket 6. The same applies to `created_at DEFAULT now()` (which is the transaction *start* time). Reliable change consumption uses logical replication / change data capture, an outbox table processed with `SKIP LOCKED` and deleted or flagged as processed, or a "safe watermark" (only read up to the oldest ID still in flight, e.g. using `pg_snapshot_xmin(pg_current_snapshot())` together with stored transaction IDs).

If you truly need gapless numbers, use a counter row updated in the same transaction (`UPDATE invoice_counter SET last = last + 1 RETURNING last`), which serializes all such transactions (section 16.2), and never delete numbered rows (void them instead).

---

## 17. Long-running and idle transactions

An open transaction, even one that is doing nothing, costs the whole system:

1. **It holds every lock it took** until it ends, including the `AccessShareLock` from a mere `SELECT`. Section 11.2 showed what that does to the next `ALTER TABLE` and everyone after it.
2. **It holds back the MVCC horizon** (if it has a snapshot or a transaction ID): VACUUM cannot remove dead tuples that it might still see (section 8.2), InnoDB cannot purge undo (section 8.4). Hours-long transactions on a busy database mean measurable bloat.
3. **It holds a connection**, often from a limited pool.

The typical culprits are application code paths that forget to commit or roll back (especially on error paths), drivers that are not in autocommit mode (psycopg, JDBC with `setAutoCommit(false)`) where the application only reads and therefore "does not need" to commit, interactive sessions left open in a GUI tool, and long reports on the primary.

Finding them:

```sql
SELECT pid, application_name AS app, state,
       now() - xact_start AS xact_age,
       now() - state_change AS idle_for,
       backend_xmin
FROM pg_stat_activity
WHERE state = 'idle in transaction' AND datname = 'g11'
ORDER BY xact_start;
```

Run while session A had a `REPEATABLE READ` transaction open after one `SELECT`:

```text
A> BEGIN ISOLATION LEVEL REPEATABLE READ;
BEGIN
A> SELECT count(*) FROM orders;
 count 
-------
    18
(1 row)

M> SELECT pid, application_name AS app, state,
          now() - xact_start AS xact_age,
          now() - state_change AS idle_for,
          backend_xmin
   FROM pg_stat_activity
   WHERE state = 'idle in transaction' AND datname = 'g11'
   ORDER BY xact_start;
  pid  |    app    |        state        |    xact_age     |    idle_for     | backend_xmin 
-------+-----------+---------------------+-----------------+-----------------+--------------
 29553 | session_A | idle in transaction | 00:00:02.002217 | 00:00:02.000631 |        17426
(1 row)

A> COMMIT;
COMMIT
```

A non-null `backend_xmin` means the session holds a snapshot that pins the vacuum horizon. (In `READ COMMITTED`, an idle-in-transaction session that has only read holds no snapshot between statements, so `backend_xmin` is null; it still holds its locks.) For the whole cluster, `SELECT max(age(backend_xmin)) FROM pg_stat_activity`, together with `pg_replication_slots.xmin` and `pg_prepared_xacts`, tells you what holds the horizon back.

Defences, in order of preference: fix the code (context managers, `try/finally`), enable autocommit for read-only code paths, set `idle_in_transaction_session_timeout` (section 11.3 showed the session being terminated), set `transaction_timeout` for roles that should never run long transactions, monitor `xact_age`, and run long reports on a replica (with `hot_standby_feedback` understood: when on, the replica's queries hold back vacuum on the primary).

---

## 18. Two-phase commit

Two-phase commit (2PC) makes one transaction span several independent resource managers (two databases, or a database and a message broker) under an external transaction manager. Phase one: each participant *prepares*, i.e. does all the work, writes it durably, and promises it can commit. Phase two: the coordinator tells all of them to commit (or all to roll back).

PostgreSQL exposes the participant side with `PREPARE TRANSACTION 'gid'`, `COMMIT PREPARED 'gid'`, `ROLLBACK PREPARED 'gid'` and the `pg_prepared_xacts` view. It is disabled by default:

```sql
SHOW max_prepared_transactions;
BEGIN;
UPDATE accounts SET balance = balance - 25 WHERE account_id = 1;
PREPARE TRANSACTION 'transfer-0042';
SELECT gid, prepared, owner, database FROM pg_prepared_xacts;
```

```text
 max_prepared_transactions 
---------------------------
 0
(1 row)

BEGIN
UPDATE 1
ERROR:  prepared transactions are disabled
HINT:  Set "max_prepared_transactions" to a nonzero value.
 gid | prepared | owner | database 
-----+----------+-------+----------
(0 rows)
```

(The failed `PREPARE TRANSACTION` ended the transaction with a rollback.) Enabling it needs a server restart with `max_prepared_transactions` set to at least `max_connections` if you use it seriously. Once prepared, a transaction is detached from the session: it survives disconnects and server restarts, keeps holding its locks and its place in the MVCC horizon, and stays there until someone runs `COMMIT PREPARED` or `ROLLBACK PREPARED`. An orphaned prepared transaction (the coordinator crashed and nobody resolved it) is the most dangerous kind of "long-running transaction", because it does not even show up in `pg_stat_activity`. Monitor `pg_prepared_xacts` if you enable the feature; leave it disabled if you do not need it.

MySQL and MariaDB implement the X/Open XA interface:

```sql
XA START 'transfer-0042';
UPDATE accounts SET balance = balance - 25 WHERE account_id = 1;
XA END 'transfer-0042';
XA PREPARE 'transfer-0042';
XA RECOVER;
XA COMMIT 'transfer-0042';
SELECT * FROM accounts;
```

MySQL 8.4:

```text
+----------+--------------+--------------+---------------+
| formatID | gtrid_length | bqual_length | data          |
+----------+--------------+--------------+---------------+
|        1 |           13 |            0 | transfer-0042 |
+----------+--------------+--------------+---------------+
+------------+-------+---------+
| account_id | owner | balance |
+------------+-------+---------+
|          1 | Alice |  275.00 |
|          2 | Bruno |  300.00 |
+------------+-------+---------+
```

(The demo then restored Alice's balance to 300.) In practice, most systems avoid 2PC and use the **outbox pattern** instead: write the business change and an "event to publish" row in one local transaction, and have a separate process publish outbox rows to the broker idempotently (consumers deduplicate with the idempotency techniques of section 16.4).

---

## 19. SQLite locking

SQLite is an embedded library: there is no server process to arbitrate, so concurrency is coordinated through file locks on the database file. The model is simple and strict: **any number of readers, at most one writer**, and the whole database (not a table or a row) is the unit of locking. As a consequence every transaction is serializable; there are no isolation levels to choose (except `PRAGMA read_uncommitted` in the rarely used shared-cache mode).

### 19.1 Journal modes

| `PRAGMA journal_mode` | How a commit works | Concurrency |
|---|---|---|
| `DELETE` (default), `TRUNCATE`, `PERSIST` | original pages are copied to a rollback journal (`db-journal`), the database file is modified in place, the journal is deleted/truncated/zeroed at commit | readers and the single writer exclude each other at commit time: a writer must wait until no reader holds a lock, and readers cannot read while the writer commits |
| `WAL` | changes are appended to a write-ahead log (`db-wal`); readers read the database plus the WAL up to the point where their transaction started; a checkpoint copies WAL pages back into the database | readers never block the writer and the writer never blocks readers; still one writer at a time |
| `MEMORY`, `OFF` | journal in memory / none | not crash-safe |

`WAL` is persistent (set it once per database file) and is the right choice for almost every application with concurrent access. It needs shared memory (`db-shm`), so all processes must be on the same host (not a network file system). `PRAGMA wal_autocheckpoint` (default 1000 pages) controls checkpointing; a reader that never finishes prevents the checkpoint from completing and the WAL file grows, the SQLite version of "long-running transactions are bad".

### 19.2 Transaction types and SQLITE_BUSY

| Statement | Lock taken at `BEGIN` | Upgrade |
|---|---|---|
| `BEGIN` / `BEGIN DEFERRED` | none; a read lock at the first read, a write lock at the first write | may fail with `SQLITE_BUSY` when upgrading to write |
| `BEGIN IMMEDIATE` | the write (RESERVED) lock immediately | none needed |
| `BEGIN EXCLUSIVE` | in rollback mode, an exclusive lock that also keeps readers out; in WAL mode, same as `IMMEDIATE` | |

When SQLite cannot get a lock it returns `SQLITE_BUSY` ("database is locked") immediately, unless a **busy timeout** is set, in which case it retries with sleeps for up to that many milliseconds (`PRAGMA busy_timeout = ms`, `sqlite3_busy_timeout()`, Python `sqlite3.connect(timeout=5.0)` which defaults to 5 seconds, the CLI's `.timeout ms`).

All five behaviours, with two sqlite3 processes on a copy of the shop database:

SQLite 3.55:

```text
-- 1. rollback-journal mode: an open read transaction blocks a writer's commit
A> PRAGMA journal_mode;
╭──────────────╮
│ journal_mode │
╞══════════════╡
│ delete       │
╰──────────────╯
A> BEGIN;
A> SELECT stock FROM products WHERE product_id = 9;
╭───────╮
│ stock │
╞═══════╡
│     8 │
╰───────╯
B> UPDATE products SET stock = 7 WHERE product_id = 9;
Error near line 1: database is locked
-- 2. with a busy timeout the writer retries instead of failing at once
B> PRAGMA busy_timeout = 5000;
╭─────────╮
│ timeout │
╞═════════╡
│    5000 │
╰─────────╯
B> UPDATE products SET stock = 7 WHERE product_id = 9;
  ... (B is blocked, waiting)
A> COMMIT;
  ... (B unblocks:)
-- 3. two writers: BEGIN IMMEDIATE takes the write lock up front
A> BEGIN IMMEDIATE;
B> PRAGMA busy_timeout = 0;
╭─────────╮
│ timeout │
╞═════════╡
│       0 │
╰─────────╯
B> BEGIN IMMEDIATE;
Error near line 9: database is locked
A> ROLLBACK;
-- 4. WAL mode: readers and the writer no longer block each other
A> PRAGMA journal_mode = WAL;
╭──────────────╮
│ journal_mode │
╞══════════════╡
│ wal          │
╰──────────────╯
A> PRAGMA busy_timeout = 5000;
╭─────────╮
│ timeout │
╞═════════╡
│    5000 │
╰─────────╯
A> BEGIN;
A> SELECT stock FROM products WHERE product_id = 9;
╭───────╮
│ stock │
╞═══════╡
│     7 │
╰───────╯
B> UPDATE products SET stock = 6 WHERE product_id = 9;
A> SELECT stock FROM products WHERE product_id = 9;
╭───────╮
│ stock │
╞═══════╡
│     7 │
╰───────╯
-- 5. ...but a deferred transaction that read old data cannot upgrade to a writer
A> UPDATE products SET stock = stock - 1 WHERE product_id = 9;
Error near line 23: database is locked
A> ROLLBACK;
A> SELECT stock FROM products WHERE product_id = 9;
╭───────╮
│ stock │
╞═══════╡
│     6 │
╰───────╯
```

What each part shows:

1. In rollback-journal mode, A's open read transaction (a SHARED lock) stopped B's autocommit `UPDATE` from committing, and with no busy timeout B failed at once.
2. With `busy_timeout`, B kept retrying and succeeded as soon as A committed. (The CLI prints nothing for a successful `UPDATE`; part 4 shows the stock is now 7.)
3. `BEGIN IMMEDIATE` grabs the write lock at `BEGIN`; a second `BEGIN IMMEDIATE` fails (or waits, with a busy timeout). This is the way to start any transaction that will write: the conflict surfaces at `BEGIN`, where retrying is trivial, instead of in the middle of the transaction.
4. In WAL mode, B wrote and committed while A's read transaction was open, and A kept seeing its snapshot (7).
5. A's *deferred* transaction then tried to write. Its snapshot is older than the latest commit, so it can never become the writer without losing B's change; SQLite returns `SQLITE_BUSY_SNAPSHOT` immediately, **busy timeout or not** (A had 5000 ms). The only fix is to roll back and retry the whole transaction, or to have started it with `BEGIN IMMEDIATE`.

Practical SQLite settings for an application with concurrent access: `PRAGMA journal_mode = WAL`, `PRAGMA busy_timeout = 5000` (on every connection, it is not persistent), `BEGIN IMMEDIATE` for every transaction that writes, short write transactions, and `PRAGMA synchronous = NORMAL` if losing the last commits on power loss is acceptable. Within one process, give each thread its own connection.

The SQLite project maintains an experimental `BEGIN CONCURRENT` on a separate branch (not part of the standard releases) that lets several writers proceed when they touch different pages; do not count on it being available.

---

## Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Driver not in autocommit mode, code never commits | Writes "disappear"; `idle in transaction` sessions pile up; vacuum stops cleaning | Use the driver's transaction context manager; commit or roll back on every path; enable autocommit for read-only code |
| Ignoring an error inside a PostgreSQL transaction | `current transaction is aborted, commands ignored until end of transaction block`; `COMMIT` reports `ROLLBACK` | Roll back and retry, or use a savepoint around the statement that may fail, or `ON CONFLICT` |
| Ignoring an error inside a MySQL transaction and committing | Half of a logical operation is committed | Roll back the whole transaction on any error |
| DDL inside a MySQL transaction | Earlier DML committed implicitly; `ROLLBACK` does nothing | Keep DDL out of transactions; make migration steps idempotent |
| Read-modify-write in application code at `READ COMMITTED` (or InnoDB `REPEATABLE READ`) | Lost updates: stock or balances drift | `SET x = x - 1` in SQL, `SELECT ... FOR UPDATE`, version column, or PostgreSQL `REPEATABLE READ` with retry |
| Check-then-insert without a unique constraint | Duplicate rows under load | Unique constraint plus `ON CONFLICT` / handle `23505` |
| Invariant across rows checked in the application | Write skew (two doctors leave) | `SERIALIZABLE` with retry, lock the rows read, or a constraint |
| Using `SERIALIZABLE`/`REPEATABLE READ` without a retry loop | Sporadic `40001` errors surface to users | Retry the whole transaction with backoff on `40001` and `40P01` |
| Retrying only the failed statement | Same anomaly, or the retry fails again | Retry from `BEGIN`, re-running the reads |
| `ALTER TABLE` on a busy table without `lock_timeout` | Every query on the table hangs; connection pool exhausted | `SET lock_timeout = '2s'` (MySQL: `lock_wait_timeout`) and retry; find and end long transactions first |
| `CREATE INDEX` on a live table | Writes blocked for minutes | `CREATE INDEX CONCURRENTLY` (outside a transaction) |
| Updating rows in different orders in different code paths | Deadlocks | Lock in a consistent order (`ORDER BY id FOR UPDATE`); retry on `40P01` / 1213 |
| `FOR UPDATE` when only non-key columns will change | Foreign-key inserts into child tables block | `FOR NO KEY UPDATE` |
| Queue workers with `FOR UPDATE` but no `SKIP LOCKED` | Workers run one at a time | `FOR UPDATE SKIP LOCKED` |
| One hot counter row | Throughput capped by commit latency; lock waits | Shard the counter, batch increments, update it last |
| Volatile function in a `WHERE` (`random()`, `clock_timestamp()`) | Matches 0 or several rows, silently | Compute the value once (variable, CTE, parameter) |
| Assuming sequences are gapless or in commit order | Missing numbers; consumers skip rows | Accept gaps; use a counter row only when gapless is required; use CDC or an outbox for change feeds |
| Long-running transactions and forgotten prepared transactions | Table bloat, growing undo history, wraparound warnings | Monitor `xact_start`, `backend_xmin`, `pg_prepared_xacts`; set `idle_in_transaction_session_timeout`, `transaction_timeout` |
| Session-level advisory locks behind a transaction-mode pooler | Locks leak to other clients | Use `pg_advisory_xact_lock` |
| InnoDB locking statement without a usable index | Whole table effectively locked; gap-lock deadlocks | Index the predicate columns; consider `READ COMMITTED` |
| SQLite without WAL or busy timeout | `database is locked` under light concurrency | `journal_mode=WAL`, `busy_timeout`, `BEGIN IMMEDIATE` |
| SQLite deferred transaction that reads then writes | `database is locked` despite busy timeout (`SQLITE_BUSY_SNAPSHOT`) | `BEGIN IMMEDIATE` for transactions that will write |

---

## Cheat sheet

```sql
-- Transaction control (PostgreSQL)
BEGIN;  START TRANSACTION;  COMMIT;  ROLLBACK;  COMMIT AND CHAIN;
BEGIN ISOLATION LEVEL {READ COMMITTED | REPEATABLE READ | SERIALIZABLE} [READ ONLY | READ WRITE] [[NOT] DEFERRABLE];
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;          -- first statement in the transaction
SET SESSION CHARACTERISTICS AS TRANSACTION ISOLATION LEVEL REPEATABLE READ;
ALTER DATABASE db SET default_transaction_isolation = 'serializable';
SHOW transaction_isolation;
SAVEPOINT s;  ROLLBACK TO SAVEPOINT s;  RELEASE SAVEPOINT s;
SET LOCAL synchronous_commit = off;                     -- this transaction only
SELECT pg_current_xact_id(), pg_current_xact_id_if_assigned(), pg_current_snapshot();
-- psql
\set AUTOCOMMIT off      \set ON_ERROR_ROLLBACK interactive      \set ON_ERROR_STOP on

-- MySQL / MariaDB
START TRANSACTION [READ ONLY | READ WRITE | WITH CONSISTENT SNAPSHOT];
SET [SESSION | GLOBAL] TRANSACTION ISOLATION LEVEL READ COMMITTED;   -- without scope: next transaction only
SET autocommit = 0;   SELECT @@transaction_isolation, @@autocommit;
XA START 'g'; ... XA END 'g'; XA PREPARE 'g'; XA COMMIT 'g';  XA RECOVER;

-- SQLite
BEGIN [DEFERRED | IMMEDIATE | EXCLUSIVE];  PRAGMA journal_mode = WAL;  PRAGMA busy_timeout = 5000;

-- Row locks
SELECT ... FOR UPDATE | FOR NO KEY UPDATE | FOR SHARE | FOR KEY SHARE   -- last two: PostgreSQL
           [OF table [, ...]] [NOWAIT | SKIP LOCKED];
UPDATE t SET x = x - 1 WHERE id = $1;                                    -- atomic, no lost update
UPDATE t SET ..., version = version + 1 WHERE id = $1 AND version = $2;  -- optimistic; 0 rows = conflict

-- Table locks and timeouts (PostgreSQL)
LOCK TABLE t IN {ACCESS SHARE | ROW SHARE | ROW EXCLUSIVE | SHARE UPDATE EXCLUSIVE | SHARE
               | SHARE ROW EXCLUSIVE | EXCLUSIVE | ACCESS EXCLUSIVE} MODE [NOWAIT];
SET lock_timeout = '2s';  SET statement_timeout = '30s';
SET idle_in_transaction_session_timeout = '5min';  SET transaction_timeout = '10min';
-- MySQL: SET innodb_lock_wait_timeout = 5; SET lock_wait_timeout = 5; SET max_execution_time = 30000;

-- Queue claim
UPDATE jobs SET status = 'running' WHERE job_id = (
  SELECT job_id FROM jobs WHERE status = 'queued' ORDER BY job_id
  LIMIT 1 FOR UPDATE SKIP LOCKED) RETURNING *;

-- Idempotent insert
INSERT INTO payments (idempotency_key, ...) VALUES ($1, ...) ON CONFLICT (idempotency_key) DO NOTHING RETURNING payment_id;

-- Advisory locks
SELECT pg_advisory_xact_lock(hashtext('job')), pg_try_advisory_lock(42), pg_advisory_unlock(42);
SELECT GET_LOCK('job', 10), RELEASE_LOCK('job');                         -- MySQL / MariaDB

-- Inspection (PostgreSQL)
SELECT pid, state, wait_event_type, wait_event, pg_blocking_pids(pid), xact_start, backend_xmin, query
FROM pg_stat_activity WHERE datname = current_database();
SELECT locktype, relation::regclass, mode, granted, pid FROM pg_locks;
SELECT * FROM pgrowlocks('t');                                            -- CREATE EXTENSION pgrowlocks
SELECT pg_cancel_backend(pid), pg_terminate_backend(pid);
SELECT datname, age(datfrozenxid) FROM pg_database;
SELECT gid, prepared FROM pg_prepared_xacts;
-- Inspection (MySQL 8.4)
SELECT * FROM performance_schema.data_locks;   SELECT * FROM sys.innodb_lock_waits;
SELECT * FROM information_schema.innodb_trx;   SHOW ENGINE INNODB STATUS;
SELECT * FROM performance_schema.metadata_locks;
```

| Retryable error | PostgreSQL SQLSTATE | MySQL / MariaDB |
|---|---|---|
| serialization failure | `40001` | MariaDB 1020 (snapshot isolation) |
| deadlock | `40P01` | 1213 (SQLSTATE `40001`) |
| lock timeout / NOWAIT | `55P03` | 1205 / 3572 |
| SQLite | | `SQLITE_BUSY` (5), `SQLITE_BUSY_SNAPSHOT` (517) |

---

## Official references

PostgreSQL 19:

- Transactions tutorial: https://www.postgresql.org/docs/19/tutorial-transactions.html
- Concurrency control (MVCC, isolation, explicit locking, advisory locks, serialization failure handling): https://www.postgresql.org/docs/19/mvcc.html, https://www.postgresql.org/docs/19/transaction-iso.html, https://www.postgresql.org/docs/19/explicit-locking.html, https://www.postgresql.org/docs/19/mvcc-serialization-failure-handling.html
- `BEGIN`, `SET TRANSACTION`, `SAVEPOINT`, `LOCK`, `PREPARE TRANSACTION`: https://www.postgresql.org/docs/19/sql-begin.html, https://www.postgresql.org/docs/19/sql-set-transaction.html, https://www.postgresql.org/docs/19/sql-savepoint.html, https://www.postgresql.org/docs/19/sql-lock.html, https://www.postgresql.org/docs/19/sql-prepare-transaction.html
- `SELECT` locking clause: https://www.postgresql.org/docs/19/sql-select.html#SQL-FOR-UPDATE-SHARE
- Routine vacuuming and wraparound: https://www.postgresql.org/docs/19/routine-vacuuming.html
- Client connection defaults (timeouts, `default_transaction_isolation`): https://www.postgresql.org/docs/19/runtime-config-client.html
- `pg_locks`, `pg_stat_activity`, lock functions: https://www.postgresql.org/docs/19/view-pg-locks.html, https://www.postgresql.org/docs/19/monitoring-stats.html, https://www.postgresql.org/docs/19/functions-info.html, https://www.postgresql.org/docs/19/functions-admin.html#FUNCTIONS-ADVISORY-LOCKS
- `pgrowlocks`, `pageinspect`: https://www.postgresql.org/docs/19/pgrowlocks.html, https://www.postgresql.org/docs/19/pageinspect.html
- Error codes: https://www.postgresql.org/docs/19/errcodes-appendix.html

MySQL 8.4:

- InnoDB locking and transaction model: https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-transaction-model.html
- Transaction isolation levels: https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html
- Consistent nonlocking reads / locking reads: https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html, https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html
- Deadlocks: https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks.html
- Statements that cause an implicit commit: https://dev.mysql.com/doc/refman/8.4/en/implicit-commit.html
- `START TRANSACTION`, `SAVEPOINT`, XA: https://dev.mysql.com/doc/refman/8.4/en/commit.html, https://dev.mysql.com/doc/refman/8.4/en/savepoint.html, https://dev.mysql.com/doc/refman/8.4/en/xa.html
- Undo logs and purge: https://dev.mysql.com/doc/refman/8.4/en/innodb-undo-logs.html, https://dev.mysql.com/doc/refman/8.4/en/innodb-purge-configuration.html
- `performance_schema.data_locks`: https://dev.mysql.com/doc/refman/8.4/en/performance-schema-data-locks-table.html
- Locking functions (`GET_LOCK`): https://dev.mysql.com/doc/refman/8.4/en/locking-functions.html

MariaDB:

- Transactions and isolation levels: https://mariadb.com/kb/en/transactions/, https://mariadb.com/kb/en/set-transaction/
- `innodb_snapshot_isolation`: https://mariadb.com/kb/en/innodb-system-variables/#innodb_snapshot_isolation
- `SELECT ... SKIP LOCKED` / `NOWAIT`: https://mariadb.com/kb/en/select/, https://mariadb.com/kb/en/wait-and-nowait/

SQLite:

- Transactions: https://www.sqlite.org/lang_transaction.html
- File locking and concurrency: https://www.sqlite.org/lockingv3.html
- Write-ahead logging: https://www.sqlite.org/wal.html
- Isolation: https://www.sqlite.org/isolation.html
- `busy_timeout` and journal mode pragmas: https://www.sqlite.org/pragma.html#pragma_busy_timeout, https://www.sqlite.org/pragma.html#pragma_journal_mode
- Result codes (`SQLITE_BUSY`, `SQLITE_BUSY_SNAPSHOT`): https://www.sqlite.org/rescode.html
