# Security, Administration and Operations

This guide covers what happens around the SQL: who may connect and what they may touch (roles, privileges, row-level security, authentication, TLS), how to keep application code from handing control of the database to an attacker (SQL injection, safe dynamic SQL, secrets), and how to run a database server day to day (configuration, connections, VACUUM, monitoring, killing queries, backups and restores, point-in-time recovery, replication, upgrades, extensions, sizes). PostgreSQL is the main engine; MySQL 8.4, MariaDB 11.4 and SQLite are shown where they differ.

Neighbouring topics live in sibling guides: security-definer functions, triggers and audit triggers in [Views, functions, procedures and triggers](12-views-functions-procedures-and-triggers.md); locks, `lock_timeout` and isolation in [Transactions, concurrency and locking](11-transactions-concurrency-and-locking.md); `EXPLAIN`, indexes and planner statistics in [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md); the sample schema in [The sample database](00-sample-database.md).

> **Every example was run.** PostgreSQL 19.0, MySQL 8.4.13, MariaDB 11.4.14 and SQLite 3.55.0, December 2026, against the `shop` sample database (copied into a private database `g13`). Outputs are copied from the runs; values that change between runs (PIDs, LSNs, timestamps, hashes, timings, sizes) will differ on your machine. psql shows NULL as `(null)`. Role names carry a `g13_` prefix because roles are cluster-wide in PostgreSQL and the server was shared with other databases. Physical backup, PITR, streaming and logical replication and `pg_upgrade` were run on a throw-away PostgreSQL 19 instance started inside the same container (port 5433, socket directory `/tmp/g13pg`), so the main server never had to be restarted. Snippets labelled "not run" are configuration-file excerpts or SQL Server/Oracle syntax.

## Table of Contents

1. [Roles and users in PostgreSQL](#1-roles-and-users-in-postgresql)
2. [Privileges: GRANT and REVOKE](#2-privileges-grant-and-revoke)
3. [A least-privilege role layout and default privileges](#3-a-least-privilege-role-layout-and-default-privileges)
4. [Row-level security](#4-row-level-security)
5. [MySQL and MariaDB accounts, hosts and roles](#5-mysql-and-mariadb-accounts-hosts-and-roles)
6. [Authentication and transport security](#6-authentication-and-transport-security)
7. [SQL injection and safe dynamic SQL](#7-sql-injection-and-safe-dynamic-sql)
8. [Secrets and encryption](#8-secrets-and-encryption)
9. [Auditing and statement logging](#9-auditing-and-statement-logging)
10. [Server configuration](#10-server-configuration)
11. [Connections and pooling](#11-connections-and-pooling)
12. [VACUUM, autovacuum, ANALYZE and bloat](#12-vacuum-autovacuum-analyze-and-bloat)
13. [Monitoring, slow queries and killing queries](#13-monitoring-slow-queries-and-killing-queries)
14. [Logical backups and restores](#14-logical-backups-and-restores)
15. [Physical backups, WAL archiving and point-in-time recovery](#15-physical-backups-wal-archiving-and-point-in-time-recovery)
16. [Replication and high availability](#16-replication-and-high-availability)
17. [Major version upgrades](#17-major-version-upgrades)
18. [Extensions and object sizes](#18-extensions-and-object-sizes)
19. [SQLite operations](#19-sqlite-operations)
20. [Common pitfalls](#common-pitfalls)
21. [Cheat sheet](#cheat-sheet)
22. [Official references](#official-references)

---

## 1. Roles and users in PostgreSQL

### 1.1 One concept: the role

PostgreSQL has no separate "user" and "group" objects. Everything is a **role**. A role that may log in is what other systems call a user; a role that cannot log in and is granted to others is a group. `CREATE USER` is just `CREATE ROLE ... LOGIN`.

Roles belong to the **cluster** (the whole server), not to a database. A role created while connected to `g13` exists in every database on that server; what it can do inside each database is controlled by privileges. That is why every role in this guide is prefixed `g13_`.

```sql
CREATE ROLE g13_alice LOGIN PASSWORD 'alice-secret-1';
CREATE ROLE g13_sales NOLOGIN;
CREATE USER g13_bob PASSWORD 'bob-secret-1';   -- same as CREATE ROLE ... LOGIN
GRANT g13_sales TO g13_alice;                  -- alice becomes a member of the group

SELECT rolname, rolcanlogin, rolinherit, rolsuper, rolcreatedb, rolcreaterole, rolconnlimit
FROM pg_roles WHERE rolname LIKE 'g13\_%' ORDER BY rolname;
```

```text
  rolname  | rolcanlogin | rolinherit | rolsuper | rolcreatedb | rolcreaterole | rolconnlimit 
-----------+-------------+------------+----------+-------------+---------------+--------------
 g13_alice | t           | t          | f        | f           | f             |           -1
 g13_bob   | t           | t          | f        | f           | f             |           -1
 g13_sales | f           | t          | f        | f           | f             |           -1
(3 rows)
```

The psql shortcut `\du` shows the same thing more compactly:

```sql
\du g13_*
```

```text
      List of roles
 Role name |  Attributes  
-----------+--------------
 g13_alice | 
 g13_bob   | 
 g13_sales | Cannot login
```

### 1.2 Role attributes

Attributes are set by `CREATE ROLE` / `ALTER ROLE` and are **not** inherited through membership: being a member of a superuser role does not make you a superuser.

| Attribute | Meaning | Default |
|---|---|---|
| `LOGIN` / `NOLOGIN` | May open a session | `NOLOGIN` for `CREATE ROLE`, `LOGIN` for `CREATE USER` |
| `SUPERUSER` | Bypasses every permission check (and RLS) | off |
| `CREATEDB` | May create databases | off |
| `CREATEROLE` | May create roles, and manage the roles it created (PG16+ narrowed this) | off |
| `REPLICATION` | May open replication connections and create slots | off |
| `BYPASSRLS` | Ignores row-level security policies | off |
| `INHERIT` / `NOINHERIT` | Default for the `INHERIT` option of new memberships | `INHERIT` |
| `CONNECTION LIMIT n` | Max concurrent sessions for this role (-1 = unlimited) | -1 |
| `PASSWORD '...'`, `VALID UNTIL 'ts'` | Password and its expiry | none |

Keep `SUPERUSER` for the cluster administrator only. Applications never need it, and a SQL injection in a superuser session can read files and run programs on the server (`COPY ... TO PROGRAM`).

### 1.3 Passwords are stored hashed

```sql
SELECT rolname, left(rolpassword, 14) AS hash_prefix FROM pg_authid WHERE rolname LIKE 'g13\_%' ORDER BY 1;
```

```text
  rolname  |  hash_prefix   
-----------+----------------
 g13_alice | SCRAM-SHA-256$
 g13_bob   | SCRAM-SHA-256$
 g13_sales | (null)
(3 rows)
```

`pg_authid` is readable by superusers only; `pg_roles` is the public view of it with the password masked. The hash format comes from `password_encryption` (default `scram-sha-256`, see [section 6](#6-authentication-and-transport-security)). The plain text you typed in `CREATE ROLE ... PASSWORD '...'` is, however, visible to anything that logs statements; [section 9](#9-auditing-and-statement-logging) shows the leak and the psql `\password` command avoids it by hashing on the client.

### 1.4 Membership options: INHERIT, SET, ADMIN

Since PostgreSQL 16 each membership grant carries three independent options:

| Option | Effect |
|---|---|
| `INHERIT TRUE` | The member automatically uses the group's privileges |
| `SET TRUE` | The member may `SET ROLE` to the group (act as it, create objects owned by it) |
| `ADMIN TRUE` | The member may grant/revoke membership in the group to others |

```sql
GRANT CONNECT ON DATABASE g13 TO g13_sales;
GRANT SELECT ON employees TO g13_sales;

CREATE ROLE g13_carol LOGIN;
GRANT g13_sales TO g13_carol WITH INHERIT FALSE;           -- must SET ROLE to use it

CREATE ROLE g13_dave LOGIN;
GRANT g13_sales TO g13_dave WITH INHERIT TRUE, SET FALSE;  -- uses it, may not become it

SELECT r.rolname AS role, m.rolname AS member, a.inherit_option, a.set_option, a.admin_option, g.rolname AS grantor
FROM pg_auth_members a
JOIN pg_roles r ON r.oid = a.roleid
JOIN pg_roles m ON m.oid = a.member
JOIN pg_roles g ON g.oid = a.grantor
WHERE r.rolname LIKE 'g13\_%';
```

The query above was run right after `GRANT g13_sales TO g13_alice`, before carol and dave existed:

```text
   role    |  member   | inherit_option | set_option | admin_option | grantor  
-----------+-----------+----------------+------------+--------------+----------
 g13_sales | g13_alice | t              | t          | f            | postgres
(1 row)
```

psql 16+ has `\drg` for the same information (this is the full list at the end of the guide's role work):

```sql
\drg g13_*
```

```text
                    List of role grants
   Role name   |    Member of     |   Options    | Grantor  
---------------+------------------+--------------+----------
 g13_alice     | g13_sales        | INHERIT, SET | postgres
 g13_analyst   | g13_ro           | INHERIT, SET | postgres
 g13_bob       | pg_read_all_data | INHERIT, SET | postgres
 g13_carol     | g13_sales        | SET          | postgres
 g13_dave      | g13_sales        | INHERIT      | postgres
 g13_migrator  | g13_owner        | INHERIT, SET | postgres
 g13_reporting | g13_ro           | INHERIT, SET | postgres
 g13_web       | g13_rw           | INHERIT, SET | postgres
(8 rows)
```

### 1.5 SET ROLE, current_user and session_user

`session_user` is who authenticated; `current_user` is whose privileges are checked right now. `SET ROLE` changes `current_user` for the rest of the session (or `SET LOCAL ROLE` for the transaction); `RESET ROLE` goes back. A superuser can `SET ROLE` to anyone, which is a convenient way to test privileges:

```sql
SET ROLE g13_alice;
SELECT current_user, session_user, count(*) FROM employees;
RESET ROLE;
```

```text
 current_user | session_user | count 
--------------+--------------+-------
 g13_alice    | postgres     |    12
(1 row)
```

`SET ROLE` permission is checked against the **session** user, so to see the `INHERIT`/`SET` options really work you have to log in as carol and dave themselves:

```sql
-- logged in as g13_carol (INHERIT FALSE, SET TRUE)
SELECT count(*) FROM employees;
SET ROLE g13_sales;
SELECT current_user, session_user, count(*) FROM employees;
```

```text
ERROR:  permission denied for table employees
SET
 current_user | session_user | count 
--------------+--------------+-------
 g13_sales    | g13_carol    |    12
(1 row)
```

```sql
-- logged in as g13_dave (INHERIT TRUE, SET FALSE)
SELECT count(*) FROM employees;
SET ROLE g13_sales;
```

```text
 count 
-------
    12
(1 row)

ERROR:  permission denied to set role "g13_sales"
```

The functions `pg_has_role(role, group, 'USAGE' | 'MEMBER' | 'SET')` answer the same questions without logging in. `USAGE` means "has the privileges now" (inherited), `MEMBER` means "is a member, directly or indirectly":

```sql
SELECT pg_has_role('g13_carol', 'g13_sales', 'USAGE') AS carol_usage,
       pg_has_role('g13_carol', 'g13_sales', 'MEMBER') AS carol_member,
       pg_has_role('g13_dave',  'g13_sales', 'USAGE') AS dave_usage,
       pg_has_role('g13_dave',  'g13_sales', 'SET') AS dave_set;
```

```text
 carol_usage | carol_member | dave_usage | dave_set 
-------------+--------------+------------+----------
 f           | t            | t          | f
(1 row)
```

Why the options matter: `INHERIT FALSE` is how you model "privileged role you must consciously switch into" (like `sudo`); `SET FALSE` is how you let someone use a group's privileges without letting them create objects owned by that group or impersonate it.

### 1.6 Predefined roles

PostgreSQL ships roles whose names start with `pg_`. Granting one is the clean way to give a capability without superuser.

| Predefined role | Grants |
|---|---|
| `pg_read_all_data` | `SELECT` on every table, view and sequence, `USAGE` on every schema (does not bypass RLS) |
| `pg_write_all_data` | `INSERT`/`UPDATE`/`DELETE` everywhere |
| `pg_monitor` | Read all `pg_stat_*` views fully, including other users' query text; includes `pg_read_all_settings`, `pg_read_all_stats`, `pg_stat_scan_tables` |
| `pg_signal_backend` | Cancel/terminate other (non-superuser) sessions |
| `pg_maintain` (PG17+) | `VACUUM`, `ANALYZE`, `CLUSTER`, `REFRESH MATERIALIZED VIEW`, `REINDEX`, `LOCK TABLE` on all relations |
| `pg_checkpoint` | Run `CHECKPOINT` |
| `pg_create_subscription` | Create logical replication subscriptions |
| `pg_use_reserved_connections` | Use the `reserved_connections` slots |
| `pg_read_server_files`, `pg_write_server_files`, `pg_execute_server_program` | Server file access and `COPY ... PROGRAM`; treat as equivalent to superuser |
| `pg_database_owner` | Implicit member: the owner of the current database (owns `public` schema) |
| `pg_signal_autovacuum_worker` (PG18+) | Cancel or terminate autovacuum workers |

```sql
GRANT pg_read_all_data TO g13_bob;
```

```sql
-- logged in as g13_bob
SELECT count(*) AS orders FROM orders;
SELECT count(*) AS customers FROM customers;
UPDATE products SET price = 0 WHERE product_id = 1;
CREATE TABLE public.bob_scratch (x int);
```

```text
 orders 
--------
     18
(1 row)

 customers 
-----------
        10
(1 row)

ERROR:  permission denied for table products
ERROR:  permission denied for schema public
LINE 1: CREATE TABLE public.bob_scratch (x int);
                     ^
```

`pg_read_all_data` is ideal for backup and reporting accounts: it also covers tables created in the future, which explicit grants do not (see default privileges in [section 3](#3-a-least-privilege-role-layout-and-default-privileges)). The last error is the PostgreSQL 15 change to the `public` schema, explained next.

---

## 2. Privileges: GRANT and REVOKE

### 2.1 The model

Every object has an **owner** (the role that created it, changeable with `ALTER ... OWNER TO`). The owner can do anything with the object, including `DROP`, `ALTER` and granting privileges; nobody else can do anything until granted. Privileges are stored as an ACL (access control list) on the object; psql displays it as `grantee=privileges/grantor`, where an empty grantee means `PUBLIC` (every role).

| Letter | Privilege | Applies to |
|---|---|---|
| `r` | SELECT | tables, views, columns, sequences (`currval`) |
| `a` | INSERT | tables, columns |
| `w` | UPDATE | tables, columns, sequences (`setval`, `nextval`) |
| `d` | DELETE | tables |
| `D` | TRUNCATE | tables |
| `x` | REFERENCES | tables, columns (create a foreign key pointing at it) |
| `t` | TRIGGER | tables |
| `m` | MAINTAIN (PG17+) | tables (VACUUM, ANALYZE, REINDEX...) |
| `U` | USAGE | schemas, sequences, types, languages, FDWs |
| `C` | CREATE | databases (schemas, trusted extensions), schemas (objects) |
| `c` | CONNECT | databases |
| `T` | TEMPORARY | databases |
| `X` | EXECUTE | functions, procedures |
| `s` | SET | configuration parameters (PG15+) |
| `A` | ALTER SYSTEM | configuration parameters (PG15+) |

To reach a table a role needs **all of**: `CONNECT` on the database, `USAGE` on the schema, and the table privilege. Missing any one gives "permission denied".

### 2.2 Database-level privileges and the defaults for PUBLIC

New databases grant `CONNECT` and `TEMPORARY` to `PUBLIC`. This is the ACL of `g13` before it was locked down in section 3 (`=Tc/postgres` is "PUBLIC has T and c, granted by postgres"):

```sql
\l g13
```

```text
                                                  List of databases
 Name |  Owner   | Encoding | Locale Provider |  Collate   |   Ctype    | Locale | ICU Rules |   Access privileges   
------+----------+----------+-----------------+------------+------------+--------+-----------+-----------------------
 g13  | postgres | UTF8     | libc            | en_US.utf8 | en_US.utf8 |        |           | =Tc/postgres         +
      |          |          |                 |            |            |        |           | postgres=CTc/postgres+
      |          |          |                 |            |            |        |           | g13_sales=c/postgres
(1 row)
```

Defaults granted to `PUBLIC` on other objects:

| Object | Default for PUBLIC |
|---|---|
| Database | `CONNECT`, `TEMPORARY` |
| Functions and procedures | `EXECUTE` |
| Languages | `USAGE` |
| Types and domains | `USAGE` |
| `public` schema (PG15+) | `USAGE` only (before 15: `USAGE` and `CREATE`) |
| Tables, views, sequences, other schemas | nothing |

### 2.3 The public schema since PostgreSQL 15

Up to PostgreSQL 14 every role could `CREATE` objects in the `public` schema of every database it could connect to. That let one user plant a function or operator named like a built-in in a schema everybody searches, a classic privilege-escalation path (CVE-2018-1058). Since PostgreSQL 15 the `public` schema is owned by `pg_database_owner` (whoever owns the database) and `PUBLIC` only has `USAGE`:

```sql
\dn+ public
SELECT nspname, nspowner::regrole, nspacl FROM pg_namespace WHERE nspname = 'public';
```

```text
                                       List of schemas
  Name  |       Owner       |           Access privileges            |      Description       
--------+-------------------+----------------------------------------+------------------------
 public | pg_database_owner | pg_database_owner=UC/pg_database_owner+| standard public schema
        |                   | =U/pg_database_owner                   | 
(1 row)

 nspname |     nspowner      |                            nspacl                             
---------+-------------------+---------------------------------------------------------------
 public  | pg_database_owner | {pg_database_owner=UC/pg_database_owner,=U/pg_database_owner}
(1 row)
```

Consequences: an application role that used to create its tables in `public` now gets `permission denied for schema public` (as bob did above). Either make the application's owner role own the database, grant `CREATE ON SCHEMA public` to that role explicitly, or, better, create a dedicated schema owned by the owner role (section 3). A database upgraded from 14 or older with `pg_dump`/`pg_upgrade` keeps its old, permissive ACL; run `REVOKE CREATE ON SCHEMA public FROM PUBLIC;` yourself.

### 2.4 Table and column privileges

```sql
CREATE ROLE g13_support LOGIN;
GRANT CONNECT ON DATABASE g13 TO g13_support;
GRANT SELECT (customer_id, name, country) ON customers TO g13_support;
GRANT UPDATE (city) ON customers TO g13_support;

SET ROLE g13_support;
SELECT customer_id, name, country FROM customers WHERE customer_id <= 3;
```

```text
 customer_id |      name      | country 
-------------+----------------+---------
           1 | Alice Martin   | FR
           2 | Bruno Rossi    | IT
           3 | Chiara Bianchi | IT
(3 rows)
```

```sql
SELECT * FROM customers WHERE customer_id = 1;
SELECT email FROM customers WHERE customer_id = 1;
UPDATE customers SET city = 'Lyon' WHERE customer_id = 1;
UPDATE customers SET email = 'x@example.com' WHERE customer_id = 1;
RESET ROLE;
```

```text
ERROR:  permission denied for table customers
ERROR:  permission denied for table customers
UPDATE 1
ERROR:  permission denied for table customers
```

(The `city` change was set back to `'Paris'` right afterwards so the sample data is unchanged.)

Notes:

- `SELECT *` fails as soon as one column is not granted; column privileges force explicit column lists. A view exposing only the allowed columns is often friendlier (see [guide 12](12-views-functions-procedures-and-triggers.md)).
- The `UPDATE ... WHERE customer_id = 1` needed `SELECT` on `customer_id` too: any column read in `WHERE` or `RETURNING` needs `SELECT`.
- A table-level `GRANT SELECT` covers all columns; revoking a column privilege does not take away a table-level grant.

Inspect privileges with the `has_*_privilege` family or `\dp`:

```sql
SELECT has_table_privilege('g13_support', 'customers', 'SELECT') AS table_select,
       has_column_privilege('g13_support', 'customers', 'name', 'SELECT') AS name_select,
       has_column_privilege('g13_support', 'customers', 'email', 'SELECT') AS email_select,
       has_any_column_privilege('g13_support', 'customers', 'SELECT') AS any_select;
\dp customers
```

```text
 table_select | name_select | email_select | any_select 
--------------+-------------+--------------+------------
 f            | t           | f            | t
(1 row)

                                  Access privileges
 Schema |   Name    | Type  | Access privileges |    Column privileges     | Policies 
--------+-----------+-------+-------------------+--------------------------+----------
 public | customers | table | (null)            | customer_id:            +| 
        |           |       |                   |   g13_support=r/postgres+| 
        |           |       |                   | name:                   +| 
        |           |       |                   |   g13_support=r/postgres+| 
        |           |       |                   | country:                +| 
        |           |       |                   |   g13_support=r/postgres+| 
        |           |       |                   | city:                   +| 
        |           |       |                   |   g13_support=w/postgres | 
(1 row)
```

A NULL ACL (shown `(null)` here because of the psql null setting, blank by default) means "default privileges": only the owner.

### 2.5 Sequences: serial needs a grant, identity does not

```sql
CREATE TABLE public.seqtest_ident (id int GENERATED ALWAYS AS IDENTITY, v text);
CREATE TABLE public.seqtest_serial (id serial, v text);
GRANT INSERT ON public.seqtest_ident, public.seqtest_serial TO g13_web;
SET ROLE g13_web;
INSERT INTO public.seqtest_ident (v) VALUES ('a');
INSERT INTO public.seqtest_serial (v) VALUES ('a');
RESET ROLE;
DROP TABLE public.seqtest_ident, public.seqtest_serial;
```

```text
INSERT 0 1
ERROR:  permission denied for sequence seqtest_serial_id_seq
```

A `serial` column is a plain `DEFAULT nextval('...')`, evaluated with the inserting user's privileges, so that user needs `USAGE` on the sequence. An identity column's sequence is internal to the table and covered by `INSERT`. One more reason to prefer identity columns ([guide 2](02-data-types-tables-and-constraints.md)).

### 2.6 Functions: EXECUTE is granted to PUBLIC by default

```sql
CREATE FUNCTION public.total_salary() RETURNS numeric LANGUAGE sql
  AS 'SELECT sum(salary) FROM employees';
SELECT has_function_privilege('g13_support', 'public.total_salary()', 'EXECUTE') AS support_can_execute;
REVOKE EXECUTE ON FUNCTION public.total_salary() FROM PUBLIC;
SELECT has_function_privilege('g13_support', 'public.total_salary()', 'EXECUTE') AS support_can_execute;
DROP FUNCTION public.total_salary();
```

```text
 support_can_execute 
---------------------
 t
(1 row)

REVOKE
 support_can_execute 
---------------------
 f
(1 row)
```

For an ordinary (`SECURITY INVOKER`) function this is harmless: the body runs with the caller's privileges, so support would still get "permission denied for table employees". It matters for `SECURITY DEFINER` functions, which run with the owner's privileges: always `REVOKE EXECUTE ... FROM PUBLIC` on them and pin `search_path` (details in [guide 12](12-views-functions-procedures-and-triggers.md)).

### 2.7 Bulk grants, WITH GRANT OPTION, REVOKE semantics

```sql
GRANT SELECT ON ALL TABLES IN SCHEMA public TO g13_ro;
GRANT USAGE ON SCHEMA public TO g13_ro;
```

`ON ALL TABLES IN SCHEMA` is a one-off loop over the tables that exist now; tables created later are not covered (use default privileges for those). The same form exists for `SEQUENCES`, `FUNCTIONS`, `PROCEDURES` and `ROUTINES`.

Rules worth knowing about `REVOKE`:

- `GRANT ... WITH GRANT OPTION` lets the grantee re-grant. `REVOKE` of a privilege that others received through that grantee fails unless you add `CASCADE`.
- Privileges are additive across all paths. `REVOKE SELECT ON t FROM alice` does nothing if alice gets `SELECT` through `PUBLIC` or a group; there is no "deny" entry in PostgreSQL.
- Only the grantor (or the owner, or a superuser acting as grantor) can revoke a grant; the `/grantor` part of the ACL tells you who.

### 2.8 Ownership changes and dropping roles

A role that owns objects or holds privileges cannot be dropped. The supported sequence is `REASSIGN OWNED` (give its objects to someone else), then `DROP OWNED` (remove its remaining privileges), then `DROP ROLE`, repeated in **each database** where the role owns or was granted something.

```sql
CREATE ROLE g13_temp LOGIN;
GRANT CREATE ON SCHEMA app TO g13_temp;
SET ROLE g13_temp;
CREATE TABLE app.temp_report (x int);
RESET ROLE;
DROP ROLE g13_temp;
```

```text
ERROR:  role "g13_temp" cannot be dropped because some objects depend on it
DETAIL:  privileges for schema app
owner of table app.temp_report
```

```sql
REASSIGN OWNED BY g13_temp TO g13_owner;
DROP OWNED BY g13_temp;
DROP ROLE g13_temp;
```

```text
REASSIGN OWNED
DROP OWNED
DROP ROLE
```

`DROP OWNED` also drops objects still owned by the role, which is why `REASSIGN OWNED` goes first.

---

## 3. A least-privilege role layout and default privileges

### 3.1 The pattern

A robust layout separates *who owns the schema* from *who changes it* and *who uses it*:

| Role | LOGIN | Purpose |
|---|---|---|
| `g13_owner` | no | Owns schema `app` and every object in it. Nobody logs in as it. |
| `g13_migrator` | yes | Runs migrations; member of `g13_owner`, creates objects *as* the owner |
| `g13_rw` | no | Group: read/write data, execute functions |
| `g13_ro` | no | Group: read only |
| `g13_web` | yes | The application's login, member of `g13_rw` |
| `g13_analyst` | yes | A reporting login, member of `g13_ro` |

Why: if the application logs in as the owner, a SQL injection can `DROP TABLE`, `ALTER TABLE ... DISABLE ROW LEVEL SECURITY` or `TRUNCATE`. Owners also bypass RLS by default. Logins that are members of groups make rotating credentials easy (create `g13_web2`, grant `g13_rw`, switch the app, drop `g13_web`) without touching object privileges.

```sql
-- file: roles-setup.sql
CREATE ROLE g13_owner    NOLOGIN;
CREATE ROLE g13_migrator LOGIN PASSWORD 'migrator-pw' IN ROLE g13_owner;
CREATE ROLE g13_rw       NOLOGIN;
CREATE ROLE g13_ro       NOLOGIN;
CREATE ROLE g13_web      LOGIN PASSWORD 'web-pw'     IN ROLE g13_rw;
CREATE ROLE g13_analyst  LOGIN PASSWORD 'analyst-pw' IN ROLE g13_ro;

REVOKE ALL ON DATABASE g13 FROM PUBLIC;
GRANT CONNECT, TEMPORARY ON DATABASE g13 TO g13_rw;
GRANT CONNECT ON DATABASE g13 TO g13_ro, g13_owner;

CREATE SCHEMA app AUTHORIZATION g13_owner;
REVOKE ALL ON SCHEMA app FROM PUBLIC;
GRANT USAGE ON SCHEMA app TO g13_rw, g13_ro;

ALTER DEFAULT PRIVILEGES FOR ROLE g13_owner IN SCHEMA app
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO g13_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE g13_owner IN SCHEMA app
  GRANT USAGE, SELECT ON SEQUENCES TO g13_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE g13_owner IN SCHEMA app
  GRANT SELECT ON TABLES TO g13_ro;
ALTER DEFAULT PRIVILEGES FOR ROLE g13_owner
  REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC;
ALTER DEFAULT PRIVILEGES FOR ROLE g13_owner IN SCHEMA app
  GRANT EXECUTE ON FUNCTIONS TO g13_rw;
```

`IN ROLE g13_owner` in `CREATE ROLE` is shorthand for `GRANT g13_owner TO g13_migrator`. `REVOKE ALL ON DATABASE ... FROM PUBLIC` stops every other role in the cluster from even connecting to this database. Granting `TEMPORARY` to `g13_rw` is a choice: drop it if the application does not use temporary tables.

### 3.2 ALTER DEFAULT PRIVILEGES

Default privileges are ACL templates applied when **a specific role** creates an object. `FOR ROLE g13_owner` means "objects that `g13_owner` creates"; `IN SCHEMA app` limits it to that schema (the function rule without `IN SCHEMA` applies everywhere). `REVOKE ... FROM PUBLIC` in default privileges is the only way to change the built-in PUBLIC defaults for future objects, and it is only accepted without `IN SCHEMA`.

```sql
\ddp
```

```text
               Default access privileges
   Owner   | Schema |   Type   |   Access privileges   
-----------+--------+----------+-----------------------
 g13_owner | app    | function | g13_rw=X/g13_owner
 g13_owner | app    | sequence | g13_rw=rU/g13_owner
 g13_owner | app    | table    | g13_rw=arwd/g13_owner+
           |        |          | g13_ro=r/g13_owner
 g13_owner |        | function | g13_owner=X/g13_owner
(4 rows)
```

### 3.3 The migrator must create objects as the owner

Default privileges key on the role that creates the object. The migrator logged in and created one table directly, then switched to the owner role:

```sql
-- logged in as g13_migrator
CREATE TABLE app.oops (id int);
SET ROLE g13_owner;
CREATE TABLE app.tickets (
    ticket_id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id integer NOT NULL,
    subject     text    NOT NULL,
    created_at  timestamptz NOT NULL DEFAULT now()
);
CREATE TABLE app.notes (note_id serial PRIMARY KEY, body text);
CREATE FUNCTION app.open_ticket(p_customer int, p_subject text) RETURNS bigint
LANGUAGE sql AS $$
  INSERT INTO app.tickets (customer_id, subject) VALUES (p_customer, p_subject) RETURNING ticket_id
$$;
RESET ROLE;
\dp app.*
```

```text
                                            Access privileges
 Schema |         Name          |   Type   |      Access privileges       | Column privileges | Policies 
--------+-----------------------+----------+------------------------------+-------------------+----------
 app    | notes                 | table    | g13_owner=arwdDxtm/g13_owner+|                   | 
        |                       |          | g13_rw=arwd/g13_owner       +|                   | 
        |                       |          | g13_ro=r/g13_owner           |                   | 
 app    | notes_note_id_seq     | sequence | g13_owner=rwU/g13_owner     +|                   | 
        |                       |          | g13_rw=rU/g13_owner          |                   | 
 app    | oops                  | table    |                              |                   | 
 app    | tickets               | table    | g13_owner=arwdDxtm/g13_owner+|                   | 
        |                       |          | g13_rw=arwd/g13_owner       +|                   | 
        |                       |          | g13_ro=r/g13_owner           |                   | 
 app    | tickets_ticket_id_seq | sequence | g13_owner=rwU/g13_owner     +|                   | 
        |                       |          | g13_rw=rU/g13_owner          |                   | 
(5 rows)
```

`app.oops` is owned by `g13_migrator` and got no grants: the default privileges were defined for `g13_owner`, not for the migrator. This is the single most common default-privileges surprise. Two fixes:

```sql
ALTER TABLE app.oops OWNER TO g13_owner;          -- repair the stray object (existing grants are not re-applied)
ALTER ROLE g13_migrator SET role = 'g13_owner';   -- every migrator session starts as the owner
```

After the second statement, a fresh migrator session behaves correctly without having to remember `SET ROLE`:

```sql
-- new session as g13_migrator
SELECT session_user, current_user;
CREATE TABLE app.audit_events (id bigint GENERATED ALWAYS AS IDENTITY, event text);
SELECT tableowner FROM pg_tables WHERE tablename = 'audit_events';
```

```text
 session_user | current_user 
--------------+--------------
 g13_migrator | g13_owner
(1 row)

CREATE TABLE
 tableowner 
------------
 g13_owner
(1 row)
```

```sql
\dp app.audit_events
```

```text
                                      Access privileges
 Schema |     Name     | Type  |      Access privileges       | Column privileges | Policies 
--------+--------------+-------+------------------------------+-------------------+----------
 app    | audit_events | table | g13_owner=arwdDxtm/g13_owner+|                   | 
        |              |       | g13_rw=arwd/g13_owner       +|                   | 
        |              |       | g13_ro=r/g13_owner           |                   | 
(1 row)
```

Note that `app.oops` still has an empty ACL after the `OWNER TO`: changing the owner does not apply default privileges retroactively. Grant explicitly (or `GRANT ... ON ALL TABLES IN SCHEMA app`) after fixing ownership.

### 3.4 What the application role can and cannot do

```sql
-- logged in as g13_web
SELECT current_user;
INSERT INTO app.tickets (customer_id, subject) VALUES (1, 'Where is my order?') RETURNING ticket_id;
INSERT INTO app.notes (body) VALUES ('serial needs USAGE on the sequence') RETURNING note_id;
SELECT app.open_ticket(2, 'Refund request');
SELECT * FROM app.oops;
DROP TABLE app.tickets;
```

```text
 current_user 
--------------
 g13_web
(1 row)

 ticket_id 
-----------
         1
(1 row)

INSERT 0 1
 note_id 
---------
       1
(1 row)

INSERT 0 1
 open_ticket 
-------------
           2
(1 row)

ERROR:  permission denied for table oops
ERROR:  must be owner of table tickets
```

```sql
-- logged in as g13_analyst
SELECT ticket_id, customer_id, subject FROM app.tickets ORDER BY ticket_id;
DELETE FROM app.tickets;
SELECT app.open_ticket(3, 'x');
```

```text
 ticket_id | customer_id |      subject       
-----------+-------------+--------------------
         1 |           1 | Where is my order?
         2 |           2 | Refund request
(2 rows)

ERROR:  permission denied for table tickets
ERROR:  permission denied for function open_ticket
```

The application can change data but not schema; the analyst can only read. Neither can drop, truncate, alter or disable RLS, and neither can create objects anywhere.

### 3.5 Variations

- **Several applications sharing a database**: one owner + rw + ro set per schema, never one login per many apps.
- **Managed services** (RDS, Cloud SQL, Azure): you get a pseudo-admin that is not a real superuser; the same layout works, and `pg_read_all_data` / `pg_monitor` are usually grantable.
- **Read replicas**: privileges replicate physically with the data; you cannot grant differently on a physical standby.
- **Superuser-free operations**: give the DBA team `pg_maintain`, `pg_monitor`, `pg_signal_backend` and `CREATEROLE` instead of `SUPERUSER`.

### 3.6 Removing a whole role set

When an application is retired, its roles must go too; this is how all the `g13_` roles were removed at the end of the work on this guide. `REASSIGN OWNED` and `DROP OWNED` accept a list of roles:

```sql
-- file: cleanup-roles.sql  (run in every database where the roles own or were granted anything)
REASSIGN OWNED BY g13_owner, g13_migrator, g13_rw, g13_ro, g13_web, g13_analyst,
                  g13_support, g13_reporting, g13_sales, g13_alice, g13_bob, g13_carol, g13_dave
    TO postgres;
DROP OWNED BY g13_owner, g13_migrator, g13_rw, g13_ro, g13_web, g13_analyst,
              g13_support, g13_reporting, g13_sales, g13_alice, g13_bob, g13_carol, g13_dave;
```

```text
REASSIGN OWNED
ERROR:  could not find tuple for default ACL 17567
```

The multi-role `DROP OWNED` failed on a default-privileges entry that involved two of the listed roles (`g13_owner` granting to `g13_rw`): the first role's pass removed it and the second pass could not find it. Running it one role at a time worked:

```sql
DROP OWNED BY g13_owner;
DROP OWNED BY g13_migrator;
DROP OWNED BY g13_rw;
-- ... one statement per role ...
DROP OWNED BY g13_dave;
DROP ROLE g13_alice, g13_bob, g13_carol, g13_dave, g13_sales, g13_support, g13_reporting,
          g13_web, g13_analyst, g13_migrator, g13_rw, g13_ro, g13_owner;
SELECT count(*) AS g13_roles_left FROM pg_roles WHERE rolname LIKE 'g13\_%';
SELECT count(*) AS parameter_acls FROM pg_parameter_acl;
```

```text
DROP OWNED
DROP OWNED
DROP OWNED
DROP OWNED
DROP ROLE
 g13_roles_left 
----------------
              0
(1 row)

 parameter_acls 
----------------
              0
(1 row)
```

`DROP OWNED` also removed the cluster-wide `GRANT SET ON PARAMETER` of section 10.5. Objects reassigned to `postgres` (schema `app` and its tables) stay in the database.

---
## 4. Row-level security

Privileges decide *which tables and columns* a role may touch. **Row-level security (RLS)** decides *which rows*. It is the database-enforced version of "every query must have `WHERE tenant_id = ?`", and it keeps working when someone forgets that `WHERE`, writes an ad-hoc report, or exploits an injection.

### 4.1 Enabling RLS: default deny

```sql
-- file: rls-setup.sql  (run as postgres; objects owned by g13_owner)
SET ROLE g13_owner;
CREATE TABLE app.documents (
    doc_id         integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id      integer NOT NULL,
    title          text    NOT NULL,
    classification text    NOT NULL DEFAULT 'internal'
                   CHECK (classification IN ('public','internal','secret'))
);
CREATE INDEX ON app.documents (tenant_id);
INSERT INTO app.documents (tenant_id, title, classification) VALUES
  (1, 'Acme price list',        'public'),
  (1, 'Acme roadmap',           'internal'),
  (1, 'Acme acquisition plan',  'secret'),
  (2, 'Globex price list',      'public'),
  (2, 'Globex payroll',         'secret'),
  (3, 'Initech TPS reports',    'internal');
ALTER TABLE app.documents ENABLE ROW LEVEL SECURITY;
RESET ROLE;
```

The table got `g13_rw`/`g13_ro` grants from the default privileges of section 3. With RLS enabled and **no policy**, non-owners see nothing and can write nothing; the owner is unaffected:

```sql
SET ROLE g13_web;
SELECT count(*) FROM app.documents;
INSERT INTO app.documents (tenant_id, title) VALUES (1, 'test');
RESET ROLE;
SET ROLE g13_owner;
SELECT count(*) FROM app.documents;
RESET ROLE;
```

```text
 count 
-------
     0
(1 row)

ERROR:  new row violates row-level security policy for table "documents"
 count 
-------
     6
(1 row)
```

RLS never raises an error for reads: filtered rows are simply invisible, so `UPDATE` and `DELETE` affect zero rows rather than failing. Writes of rows that do not pass a policy do fail.

### 4.2 A multi-tenant policy with current_setting

The application tells the database which tenant it is serving by setting a custom configuration parameter (any name with a dot, such as `app.tenant_id`). The policy compares each row with it.

```sql
CREATE POLICY tenant_isolation ON app.documents
    AS PERMISSIVE
    FOR ALL
    TO g13_rw, g13_ro
    USING      (tenant_id = current_setting('app.tenant_id', true)::integer)
    WITH CHECK (tenant_id = current_setting('app.tenant_id', true)::integer);
```

- `USING` filters existing rows: it applies to `SELECT`, and to the rows `UPDATE` and `DELETE` can see.
- `WITH CHECK` validates new row versions: it applies to `INSERT` and to the result of `UPDATE`. If omitted, `USING` is used for both.
- `FOR ALL` covers every command; use `FOR SELECT`, `FOR INSERT`, `FOR UPDATE`, `FOR DELETE` for per-command rules.
- `TO` lists roles the policy applies to (default `PUBLIC`).
- `current_setting(name, true)` returns NULL instead of an error when the parameter was never set, so a forgotten setting means "no rows" (fail closed) rather than an error.

```sql
SET ROLE g13_web;
SELECT doc_id, tenant_id, title FROM app.documents;
SET app.tenant_id = '1';
SELECT doc_id, tenant_id, title, classification FROM app.documents ORDER BY doc_id;
SET app.tenant_id = '2';
SELECT doc_id, tenant_id, title, classification FROM app.documents ORDER BY doc_id;
```

```text
 doc_id | tenant_id | title 
--------+-----------+-------
(0 rows)

 doc_id | tenant_id |         title         | classification 
--------+-----------+-----------------------+----------------
      1 |         1 | Acme price list       | public
      2 |         1 | Acme roadmap          | internal
      3 |         1 | Acme acquisition plan | secret
(3 rows)

 doc_id | tenant_id |       title       | classification 
--------+-----------+-------------------+----------------
      4 |         2 | Globex price list | public
      5 |         2 | Globex payroll    | secret
(2 rows)
```

Still as tenant 2, attempts to cross the boundary:

```sql
INSERT INTO app.documents (tenant_id, title) VALUES (1, 'Smuggled into Acme');
UPDATE app.documents SET tenant_id = 3 WHERE doc_id = 4;
UPDATE app.documents SET title = 'Acme roadmap v2' WHERE doc_id = 2;
DELETE FROM app.documents WHERE tenant_id = 1;
INSERT INTO app.documents (tenant_id, title) VALUES (2, 'Globex onboarding') RETURNING doc_id, tenant_id, title;
RESET ROLE;
RESET app.tenant_id;
```

```text
ERROR:  new row violates row-level security policy for table "documents"
ERROR:  new row violates row-level security policy for table "documents"
UPDATE 0
DELETE 0
 doc_id | tenant_id |       title       
--------+-----------+-------------------
      9 |         2 | Globex onboarding
(1 row)

INSERT 0 1
```

The `INSERT` into tenant 1 and the `UPDATE` moving a row to tenant 3 fail `WITH CHECK`. The `UPDATE` and `DELETE` on tenant 1's rows fail silently: `USING` hides those rows. The new row got `doc_id` 9 because the two failed inserts (the `'test'` one in 4.1 and the smuggled one) still consumed identity values 7 and 8; sequences are not transactional.

### 4.3 Permissive and restrictive policies

Several **permissive** policies for the same command are combined with `OR` (any one admits the row). **Restrictive** policies are combined with `AND` and are applied on top of the permissive ones: a row must pass at least one permissive policy and every restrictive one. With only restrictive policies and no permissive one, nothing is visible.

Add a rule that secret documents are hidden unless the session has a clearance:

```sql
CREATE POLICY hide_secret ON app.documents
    AS RESTRICTIVE
    FOR SELECT
    TO g13_rw, g13_ro
    USING (classification <> 'secret'
           OR current_setting('app.clearance', true) = 'high');

SET ROLE g13_web;
BEGIN;
SET LOCAL app.tenant_id = '1';
SELECT doc_id, title, classification FROM app.documents ORDER BY doc_id;
SELECT set_config('app.clearance', 'high', true);
SELECT doc_id, title, classification FROM app.documents ORDER BY doc_id;
COMMIT;
```

```text
 doc_id |      title      | classification 
--------+-----------------+----------------
      1 | Acme price list | public
      2 | Acme roadmap    | internal
(2 rows)

 set_config 
------------
 high
(1 row)

 doc_id |         title         | classification 
--------+-----------------------+----------------
      1 | Acme price list       | public
      2 | Acme roadmap          | internal
      3 | Acme acquisition plan | secret
(3 rows)
```

`SET LOCAL` and `set_config(name, value, true)` are the transaction-scoped forms; the value disappears at `COMMIT` or `ROLLBACK`. They are what you want behind a connection pool, where the next transaction on the same server connection may belong to a different tenant ([section 11](#11-connections-and-pooling)).

Had the secret rule been created as `PERMISSIVE`, it would have been `OR`-ed with tenant isolation and every tenant would have seen every non-secret document of every other tenant. Choosing the wrong kind is the most dangerous RLS mistake, because nothing errors.

### 4.4 The empty-string trap after SET LOCAL

Once a custom parameter has been set in a session, it exists for the rest of that session. After the transaction that used `SET LOCAL` ends, its value reverts to the empty string, not to "unset":

```sql
SELECT current_setting('app.nonexistent');
SELECT current_setting('app.nonexistent', true) AS missing_ok;
```

```text
ERROR:  unrecognized configuration parameter "app.nonexistent"
 missing_ok 
------------
 (null)
(1 row)
```

```sql
-- new session
SET ROLE g13_web;
SELECT current_setting('app.tenant_id', true) AS before_any_set;
BEGIN;
SET LOCAL app.tenant_id = '1';
SELECT count(*) FROM app.documents;
COMMIT;
SELECT current_setting('app.tenant_id', true) = '' AS is_empty_string;
SELECT count(*) FROM app.documents;
RESET ROLE;
```

```text
 before_any_set 
----------------
 (null)
(1 row)

BEGIN
SET
 count 
-------
     2
(1 row)

COMMIT
 is_empty_string 
-----------------
 t
(1 row)

ERROR:  invalid input syntax for type integer: ""
```

The policy's `''::integer` cast now raises an error in every query outside a tenant transaction. It still fails closed, but noisily. The robust form wraps the lookup in a small function that maps both NULL and `''` to NULL:

```sql
CREATE FUNCTION app.current_tenant() RETURNS integer
LANGUAGE sql STABLE
AS $$ SELECT nullif(current_setting('app.tenant_id', true), '')::integer $$;

ALTER POLICY tenant_isolation ON app.documents
    USING      (tenant_id = app.current_tenant())
    WITH CHECK (tenant_id = app.current_tenant());

GRANT EXECUTE ON FUNCTION app.current_tenant() TO g13_ro;

SET ROLE g13_web;
BEGIN;
SET LOCAL app.tenant_id = '2';
SELECT count(*) FROM app.documents;
COMMIT;
SELECT count(*) FROM app.documents;
```

```text
 count 
-------
     2
(1 row)

COMMIT
 count 
-------
     0
(1 row)
```

(The function was created by `postgres`, so the `g13_owner` default privileges did not apply; `PUBLIC` keeps `EXECUTE` on it, and the explicit grant to `g13_ro` documents the intent. Tenant 2 sees 2 rows: its price list and the new onboarding document; the payroll is secret.)

### 4.5 Policies and the planner

Policy conditions are added to the query like extra `WHERE` clauses, so they can use indexes. A `STABLE` SQL function such as `app.current_tenant()` is inlined:

```sql
EXPLAIN (COSTS OFF) SELECT * FROM app.documents WHERE title LIKE 'A%';
```

```text
                                                                 QUERY PLAN                                                                  
---------------------------------------------------------------------------------------------------------------------------------------------
 Index Scan using documents_tenant_id_idx on documents
   Index Cond: (tenant_id = (NULLIF(current_setting('app.tenant_id'::text, true), ''::text))::integer)
   Filter: (((classification <> 'secret'::text) OR (current_setting('app.clearance'::text, true) = 'high'::text)) AND (title ~~ 'A%'::text))
(3 rows)
```

Performance rules for RLS:

- Index the columns the policies filter on (`tenant_id` here), usually as the leading column of composite indexes.
- Keep policy expressions simple and `STABLE`; a `VOLATILE` function or a correlated subquery runs per row.
- User-supplied conditions are only pushed below the policy filter if their operators are `LEAKPROOF` (cannot reveal values through errors). Most built-in comparison operators are; many functions are not, which can prevent index use.

### 4.6 Owners, FORCE, BYPASSRLS and views

Who is exempt from RLS:

| Role | Subject to policies? |
|---|---|
| Superuser | Never |
| Role with `BYPASSRLS` | Never |
| Table owner | No, unless `ALTER TABLE ... FORCE ROW LEVEL SECURITY` |
| Everyone else | Yes |

Views are the subtle case. A normal view accesses its tables with the **view owner's** privileges, and that includes RLS: if the view owner is the table owner, the view bypasses RLS for everyone who can select from it. PostgreSQL 15 added `security_invoker` views, which check privileges and policies as the querying user.

```sql
SET ROLE g13_owner;
CREATE VIEW app.documents_v AS SELECT doc_id, tenant_id, title FROM app.documents;
CREATE VIEW app.documents_inv WITH (security_invoker = true) AS
    SELECT doc_id, tenant_id, title FROM app.documents;
RESET ROLE;

SET ROLE g13_web;
SET app.tenant_id = '3';
SELECT count(*) AS via_table   FROM app.documents;
SELECT count(*) AS via_definer_view FROM app.documents_v;
SELECT count(*) AS via_invoker_view FROM app.documents_inv;
RESET ROLE;
```

```text
 via_table 
-----------
         1
(1 row)

 via_definer_view 
------------------
                7
(1 row)

 via_invoker_view 
------------------
                1
(1 row)
```

The ordinary view leaked all 7 rows to tenant 3. `FORCE ROW LEVEL SECURITY` makes the owner subject to policies too, which also closes the view hole:

```sql
ALTER TABLE app.documents FORCE ROW LEVEL SECURITY;
SET ROLE g13_owner;
SELECT count(*) AS owner_sees FROM app.documents;
SELECT count(*) AS definer_view_now FROM app.documents_v;
RESET ROLE;
SELECT count(*) AS superuser_sees FROM app.documents;
```

```text
 owner_sees 
------------
          0
(1 row)

 definer_view_now 
------------------
                0
(1 row)

 superuser_sees 
----------------
              7
(1 row)
```

The owner now sees 0 rows: no policy is defined `TO g13_owner`, so it falls under default deny. In practice you either add a policy for the owner/migrator or let maintenance run as a `BYPASSRLS` role.

```sql
CREATE ROLE g13_reporting LOGIN BYPASSRLS;
GRANT g13_ro TO g13_reporting;
SET ROLE g13_reporting;
SELECT count(*) AS bypassrls_sees FROM app.documents;
RESET ROLE;

SET ROLE g13_web;
SET row_security = off;
SELECT count(*) FROM app.documents;
RESET ROLE;
```

```text
 bypassrls_sees 
----------------
              7
(1 row)

ERROR:  query would be affected by row-level security policy for table "documents"
```

`row_security = off` does not disable RLS for ordinary roles; it makes queries that *would* be filtered fail instead of returning partial results. `pg_dump` sets it, which is why a dump taken by a non-bypass role errors rather than silently producing an incomplete backup ([section 14](#14-logical-backups-and-restores)).

Catalog views for auditing your policies:

```sql
SELECT relname, relrowsecurity, relforcerowsecurity FROM pg_class WHERE oid = 'app.documents'::regclass;
SELECT policyname, permissive, roles, cmd FROM pg_policies WHERE tablename = 'documents';
```

```text
  relname  | relrowsecurity | relforcerowsecurity 
-----------+----------------+---------------------
 documents | t              | t
(1 row)

    policyname    | permissive  |      roles      |  cmd   
------------------+-------------+-----------------+--------
 hide_secret      | RESTRICTIVE | {g13_ro,g13_rw} | SELECT
 tenant_isolation | PERMISSIVE  | {g13_ro,g13_rw} | ALL
(2 rows)
```

`\d app.documents` lists the policies too, with their expressions.

### 4.7 Per-user rows with current_user

When each database login is a real person, policies can compare a column with `current_user` directly:

```sql
SET ROLE g13_owner;
CREATE TABLE app.private_notes (
    note_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    author  name NOT NULL DEFAULT current_user,
    body    text NOT NULL
);
ALTER TABLE app.private_notes ENABLE ROW LEVEL SECURITY;
CREATE POLICY own_rows ON app.private_notes
    USING (author = current_user);
RESET ROLE;

SET ROLE g13_web;
INSERT INTO app.private_notes (body) VALUES ('web: call back customer 4');
INSERT INTO app.private_notes (author, body) VALUES ('g13_analyst', 'forged');
SELECT note_id, author, body FROM app.private_notes;
RESET ROLE;
SET ROLE g13_analyst;
SELECT note_id, author, body FROM app.private_notes;
RESET ROLE;
```

```text
INSERT 0 1
ERROR:  new row violates row-level security policy for table "private_notes"
 note_id | author  |           body            
---------+---------+---------------------------
       1 | g13_web | web: call back customer 4
(1 row)

 note_id | author | body 
---------+--------+------
(0 rows)
```

The policy has no `TO` clause (so it applies to `PUBLIC`) and no `WITH CHECK` (so `USING` is reused for writes, which is what blocked the forged author).

### 4.8 What RLS does not protect

- **Constraint side channels.** A unique or foreign-key violation can reveal that a hidden row exists ("duplicate key value violates unique constraint"). Use per-tenant unique constraints (`UNIQUE (tenant_id, code)`) and surrogate keys that do not encode information.
- **Statistics.** The `pg_stats` view hides the statistics (most common values, histograms) of tables on which RLS is active for you, but `EXPLAIN` row estimates still hint at the volume of hidden data.
- **The setting itself.** `app.tenant_id` is a plain user-settable parameter: any code that can run SQL can `SET app.tenant_id = '2'`. RLS on a session variable protects against bugs and forgotten `WHERE` clauses, not against an attacker who can run arbitrary SQL in that session. For hard isolation, map tenants to database roles (policy on `current_user` or `pg_has_role`) or to separate schemas/databases.
- **Superusers, owners without FORCE, BYPASSRLS roles, and definer views/functions.**

MySQL and MariaDB have no row-level security; the usual substitutes are views with `WHERE` clauses tied to `CURRENT_USER()` plus `SQL SECURITY DEFINER`, or application-side enforcement. SQL Server has `CREATE SECURITY POLICY` with predicate functions, and Oracle has Virtual Private Database (`DBMS_RLS`):

```sql
-- SQL Server 2025 (not run)
CREATE FUNCTION sec.fn_tenant(@tenant_id int) RETURNS TABLE WITH SCHEMABINDING AS
    RETURN SELECT 1 AS ok WHERE @tenant_id = CAST(SESSION_CONTEXT(N'tenant_id') AS int);
CREATE SECURITY POLICY sec.tenant_filter
    ADD FILTER PREDICATE sec.fn_tenant(tenant_id) ON dbo.documents,
    ADD BLOCK  PREDICATE sec.fn_tenant(tenant_id) ON dbo.documents AFTER INSERT
    WITH (STATE = ON);
```

---

## 5. MySQL and MariaDB accounts, hosts and roles

### 5.1 An account is user@host

In MySQL and MariaDB the unit of authentication is the **account** `'user'@'host'`. The same user name from different hosts can be different accounts with different passwords and privileges. `%` is a wildcard host; `localhost` means "connected through the Unix socket" (and, with name resolution on, TCP from the loopback address).

```sql
-- MySQL 8.4
CREATE USER 'g13_web'@'%'         IDENTIFIED BY 'Web-pw-123';
CREATE USER 'g13_web'@'localhost' IDENTIFIED BY 'Other-pw-456';
SELECT user, host, plugin FROM mysql.user WHERE user LIKE 'g13%' ORDER BY user, host;
```

MySQL 8.4:

```text
+---------+-----------+-----------------------+
| user    | host      | plugin                |
+---------+-----------+-----------------------+
| g13_web | %         | caching_sha2_password |
| g13_web | localhost | caching_sha2_password |
+---------+-----------+-----------------------+
```

When a client connects, the server sorts accounts from most specific host to least specific and uses the **first match**. So a socket connection as `g13_web` matches `'g13_web'@'localhost'`, and the `%` account's password is rejected:

```text
$ mysql -ug13_web -pWeb-pw-123 -h localhost g13     # Unix socket
ERROR 1045 (28000): Access denied for user 'g13_web'@'localhost' (using password: YES)

$ mysql -ug13_web -pWeb-pw-123 -h 127.0.0.1 g13     # TCP; skip_name_resolve=ON in this container
+-------------------+----------------+----------------+
| USER()            | CURRENT_USER() | CURRENT_ROLE() |
+-------------------+----------------+----------------+
| g13_web@127.0.0.1 | g13_web@%      | `g13_rw`@`%`   |
+-------------------+----------------+----------------+
```

`USER()` is what the client claimed (user and client host); `CURRENT_USER()` is the account the server matched and checks privileges against. When debugging "access denied", compare the two. A classic variant of this trap is an anonymous account `''@'localhost'` (left by old installers) that matches before `'bob'@'%'`.

### 5.2 Privilege levels and roles

MySQL grants at global (`*.*`), database (`db.*`), table, column and routine level. Roles (MySQL 8.0+, MariaDB 10.0.5+) are named privilege bundles.

```sql
-- MySQL 8.4
CREATE ROLE 'g13_rw', 'g13_ro';
GRANT SELECT, INSERT, UPDATE, DELETE ON g13.* TO 'g13_rw';
GRANT SELECT ON g13.* TO 'g13_ro';
GRANT 'g13_rw' TO 'g13_web'@'%';
SET DEFAULT ROLE 'g13_rw' TO 'g13_web'@'%';

CREATE USER 'g13_support'@'%' IDENTIFIED BY 'Support-pw-789';
GRANT SELECT (customer_id, name, country), UPDATE (city) ON g13.customers TO 'g13_support'@'%';

SHOW GRANTS FOR 'g13_web'@'%';
SHOW GRANTS FOR 'g13_web'@'%' USING 'g13_rw';
SHOW GRANTS FOR 'g13_support'@'%';
```

MySQL 8.4:

```text
+-------------------------------------+
| Grants for g13_web@%                |
+-------------------------------------+
| GRANT USAGE ON *.* TO `g13_web`@`%` |
| GRANT `g13_rw`@`%` TO `g13_web`@`%` |
+-------------------------------------+

+------------------------------------------------------------------+
| Grants for g13_web@%                                             |
+------------------------------------------------------------------+
| GRANT USAGE ON *.* TO `g13_web`@`%`                              |
| GRANT SELECT, INSERT, UPDATE, DELETE ON `g13`.* TO `g13_web`@`%` |
| GRANT `g13_rw`@`%` TO `g13_web`@`%`                              |
+------------------------------------------------------------------+

+------------------------------------------------------------------------------------------------------------+
| Grants for g13_support@%                                                                                   |
+------------------------------------------------------------------------------------------------------------+
| GRANT USAGE ON *.* TO `g13_support`@`%`                                                                    |
| GRANT SELECT (`country`, `customer_id`, `name`), UPDATE (`city`) ON `g13`.`customers` TO `g13_support`@`%` |
+------------------------------------------------------------------------------------------------------------+
```

`USAGE ON *.*` means "no privileges"; every account has it. A role is a `'name'@'%'` account that cannot log in.

The big difference from PostgreSQL: **granted roles are not active by default in MySQL**. A session has only the roles in its default-role list (or all of them if `activate_all_roles_on_login = ON`, which is `0` here). A user granted `g13_ro` without a default role:

```sql
-- MySQL 8.4, as root
CREATE USER 'g13_analyst'@'%' IDENTIFIED BY 'Analyst-pw-1';
GRANT 'g13_ro' TO 'g13_analyst'@'%';
```

```sql
-- MySQL 8.4, logged in as g13_analyst
SELECT CURRENT_ROLE();
SELECT COUNT(*) FROM g13.orders;
SET ROLE 'g13_ro';
SELECT CURRENT_ROLE();
SELECT COUNT(*) FROM g13.orders;
DELETE FROM g13.orders;
```

MySQL 8.4:

```text
+----------------+
| CURRENT_ROLE() |
+----------------+
| NONE           |
+----------------+
ERROR 1142 (42000): SELECT command denied to user 'g13_analyst'@'127.0.0.1' for table 'orders'
+----------------+
| CURRENT_ROLE() |
+----------------+
| `g13_ro`@`%`   |
+----------------+
+----------+
| COUNT(*) |
+----------+
|       18 |
+----------+
ERROR 1142 (42000): DELETE command denied to user 'g13_analyst'@'127.0.0.1' for table 'orders'
```

Connecting with `g13` as the default database even failed outright for this user (`ERROR 1044 (42000): Access denied for user 'g13_analyst'@'%' to database 'g13'`) because no active role gave access to it. Always pair `GRANT role` with `SET DEFAULT ROLE` (or `ALTER USER ... DEFAULT ROLE`).

Column privileges behave as in PostgreSQL:

```text
-- MySQL 8.4, as g13_support
SELECT email FROM customers WHERE customer_id = 1;
ERROR 1143 (42000): SELECT command denied to user 'g13_support'@'127.0.0.1' for column 'email' in table 'customers'
```

And the application account cannot do DDL:

```text
-- MySQL 8.4, as g13_web
DROP TABLE orders;
ERROR 1142 (42000): DROP command denied to user 'g13_web'@'127.0.0.1' for table 'orders'
```

### 5.3 MariaDB differences

```sql
-- MariaDB 11.4
CREATE ROLE g13_ro;
GRANT SELECT ON g13.* TO g13_ro;
CREATE USER 'g13_analyst'@'%' IDENTIFIED BY 'Analyst-pw-1';
GRANT g13_ro TO 'g13_analyst'@'%';
SET DEFAULT ROLE g13_ro FOR 'g13_analyst'@'%';
SELECT user, host, plugin, is_role, default_role FROM mysql.user WHERE user LIKE 'g13%';
SHOW GRANTS FOR 'g13_analyst'@'%';
```

MariaDB 11.4:

```text
+-------------+------+-----------------------+---------+--------------+
| User        | Host | plugin                | is_role | default_role |
+-------------+------+-----------------------+---------+--------------+
| g13_ro      |      |                       | Y       |              |
| g13_analyst | %    | mysql_native_password | N       | g13_ro       |
+-------------+------+-----------------------+---------+--------------+

+------------------------------------------------------------------------------------------------------------+
| Grants for g13_analyst@%                                                                                   |
+------------------------------------------------------------------------------------------------------------+
| GRANT `g13_ro` TO `g13_analyst`@`%`                                                                        |
| GRANT USAGE ON *.* TO `g13_analyst`@`%` IDENTIFIED BY PASSWORD '*D75173B59778B3EB66E97D326AD4F63B6ED2D969' |
| SET DEFAULT ROLE `g13_ro` FOR `g13_analyst`@`%`                                                            |
+------------------------------------------------------------------------------------------------------------+
```

```text
-- MariaDB 11.4, logged in as g13_analyst
+----------------+----------------+
| CURRENT_USER() | CURRENT_ROLE() |
+----------------+----------------+
| g13_analyst@%  | g13_ro         |
+----------------+----------------+
```

| | MySQL 8.4 | MariaDB 11.4 |
|---|---|---|
| Role name | account-like, `'r'@'%'` | plain name, no host |
| Default roles | `SET DEFAULT ROLE r TO u` (several allowed) | `SET DEFAULT ROLE r FOR u` (one) |
| `activate_all_roles_on_login` | yes | no |
| Default auth plugin | `caching_sha2_password`; `mysql_native_password` disabled by default | `mysql_native_password` by default; `ed25519` and `parsec` (11.6+) recommended |
| Partial revokes (`REVOKE ... ON db.*` under a global grant) | yes, `partial_revokes=ON` | no |
| Account locking, password expiry | `ACCOUNT LOCK`, `PASSWORD EXPIRE`, `FAILED_LOGIN_ATTEMPTS` | `ACCOUNT LOCK`, `PASSWORD EXPIRE`, `max_password_errors` |

### 5.4 Least privilege in MySQL

- Never let applications connect as `root`. Grant on `db.*` (not `*.*`), and avoid `FILE`, `PROCESS`, `SUPER`, `SYSTEM_VARIABLES_ADMIN`, `GRANT OPTION` for application accounts.
- Restrict the host part to the application network (`'app'@'10.0.%'`) as defence in depth.
- Use separate accounts for migrations (DDL) and the running application (DML).
- MySQL's `FILE` privilege allows `SELECT ... INTO OUTFILE` and `LOAD_FILE()` on server files, limited by `secure_file_priv`; keep both closed.

---

## 6. Authentication and transport security

### 6.1 pg_hba.conf

PostgreSQL decides how to authenticate each connection from `pg_hba.conf` (host-based authentication). Each line is `type database user address method`; the **first** matching line wins, and no match means rejection. The file is re-read on reload (`pg_reload_conf()` or `pg_ctl reload`), not per connection. `pg_hba_file_rules` shows the parsed file and any errors:

```sql
SELECT line_number, type, database, user_name, address, netmask, auth_method, error
FROM pg_hba_file_rules ORDER BY rule_number;
```

```text
 line_number | type  |   database    | user_name |  address  |                 netmask                 |  auth_method  | error  
-------------+-------+---------------+-----------+-----------+-----------------------------------------+---------------+--------
         117 | local | {all}         | {all}     | (null)    | (null)                                  | trust         | (null)
         119 | host  | {all}         | {all}     | 127.0.0.1 | 255.255.255.255                         | trust         | (null)
         121 | host  | {all}         | {all}     | ::1       | ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff | trust         | (null)
         124 | local | {replication} | {all}     | (null)    | (null)                                  | trust         | (null)
         125 | host  | {replication} | {all}     | 127.0.0.1 | 255.255.255.255                         | trust         | (null)
         126 | host  | {replication} | {all}     | ::1       | ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff | trust         | (null)
         128 | host  | {all}         | {all}     | all       | (null)                                  | scram-sha-256 | (null)
(7 rows)
```

This is the official Docker image's default: `trust` (no password at all) for the Unix socket and loopback, `scram-sha-256` for everything else. That is why the examples in this guide could log in as any role through `docker exec` without a password. Fine for a lab, never for production.

A production-shaped file (configuration, not run here):

```text
# TYPE    DATABASE     USER              ADDRESS          METHOD
local     all          postgres                           peer
local     all          all                                scram-sha-256
hostssl   g13          +g13_rw           10.0.1.0/24      scram-sha-256
hostssl   g13          g13_analyst       10.0.9.0/24      scram-sha-256
hostssl   replication  replicator        10.0.2.10/32     scram-sha-256
hostssl   all          all               0.0.0.0/0        cert
host      all          all               0.0.0.0/0        reject
```

| Field | Notes |
|---|---|
| type | `local` (Unix socket), `host` (TCP, TLS or not), `hostssl` (TCP with TLS only), `hostnossl`, `hostgssenc` |
| database | name, `all`, `sameuser`, `replication` (physical replication connections), `@file` |
| user | name, `all`, `+group` (members of a role) |
| method | `scram-sha-256`, `md5` (deprecated), `peer` (OS user = DB user, sockets only), `cert` (client certificate), `ldap`, `gss`, `radius`, `pam`, `oauth` (PG18+), `trust`, `reject` |

The password check against the catch-all scram line, over TCP to the container's own address:

```text
$ PGPASSWORD=wrong psql -h 172.17.0.2 -U g13_web -d g13 -c 'select 1'
psql: error: connection to server at "172.17.0.2", port 5432 failed: FATAL:  password authentication failed for user "g13_web"

$ PGPASSWORD=web-pw psql -h 172.17.0.2 -U g13_web -d g13 -c 'select current_user, inet_client_addr(), ssl from pg_stat_ssl where pid = pg_backend_pid()'
 current_user | inet_client_addr | ssl 
--------------+------------------+-----
 g13_web      | 172.17.0.2       | f
(1 row)

$ PGPASSWORD=x psql -h 172.17.0.2 -U g13_rw -d g13 -c 'select 1'
psql: error: connection to server at "172.17.0.2", port 5432 failed: FATAL:  password authentication failed for user "g13_rw"
```

`g13_rw` is `NOLOGIN` and has no password, but the error message is the same as for a wrong password: the server deliberately does not tell clients which part failed. The real reason ("role is not permitted to log in") is in the server log.

### 6.2 SCRAM and the md5 deprecation

`scram-sha-256` (default since PostgreSQL 14) is a challenge-response protocol: the password never crosses the network, the stored verifier cannot be replayed as a password, and with TLS it supports channel binding (`channel_binding=require` on the client) against man-in-the-middle attacks. `md5` stored `md5(password || username)`, which is replayable if stolen and weak against brute force. PostgreSQL 18 deprecated it, and the server now warns:

```sql
SET password_encryption = 'md5';
CREATE ROLE g13_legacy LOGIN PASSWORD 'legacy-pw';
RESET password_encryption;
SELECT rolname, left(rolpassword, 3) AS prefix FROM pg_authid WHERE rolname = 'g13_legacy';
```

```text
SET
WARNING:  setting an MD5-encrypted password
DETAIL:  MD5 password support is deprecated and will be removed in a future release of PostgreSQL.
HINT:  Refer to the PostgreSQL documentation for details about migrating to another password type.
CREATE ROLE
RESET
  rolname   | prefix 
------------+--------
 g13_legacy | md5
(1 row)
```

Migration: set `password_encryption = 'scram-sha-256'` (the default), have each user reset the password (or reset it yourself), then change `md5` to `scram-sha-256` in `pg_hba.conf`. A `md5` line in `pg_hba.conf` already accepts SCRAM verifiers, so you can migrate users first and the file last.

```sql
ALTER ROLE g13_legacy PASSWORD 'legacy-pw';
SELECT rolname, left(rolpassword, 14) AS prefix FROM pg_authid WHERE rolname = 'g13_legacy';
DROP ROLE g13_legacy;
```

```text
  rolname   |     prefix     
------------+----------------
 g13_legacy | SCRAM-SHA-256$
(1 row)
```

### 6.3 TLS in transit

Without TLS, queries, results and (for `password`/`md5` methods) credentials travel in clear text. The server in this container had `ssl = off`:

```sql
SELECT pid, ssl, version, cipher FROM pg_stat_ssl WHERE pid = pg_backend_pid();
SHOW ssl;
```

```text
 pid  | ssl | version | cipher 
------+-----+---------+--------
 2487 | f   | (null)  | (null)
(1 row)

 ssl 
-----
 off
(1 row)
```

`ssl` and the certificate settings are reloadable, so TLS can be switched on without a restart. A self-signed certificate (made with `openssl req -new -x509 -days 30 -nodes -subj "/CN=sqlguide-pg" -newkey rsa:2048 -keyout server.key -out server.crt`) was copied into the container, owned by the `postgres` OS user with mode `0600` on the key (the server refuses group/world-readable keys), then:

```sql
ALTER SYSTEM SET ssl_cert_file = '/tmp/g13tls/server.crt';
ALTER SYSTEM SET ssl_key_file  = '/tmp/g13tls/server.key';
ALTER SYSTEM SET ssl = on;
SELECT pg_reload_conf();
SELECT name, setting, pending_restart FROM pg_settings WHERE name IN ('ssl', 'ssl_cert_file');
```

```text
     name      |        setting         | pending_restart 
---------------+------------------------+-----------------
 ssl           | on                     | f
 ssl_cert_file | /tmp/g13tls/server.crt | f
(2 rows)
```

```text
$ PGPASSWORD=web-pw psql "host=172.17.0.2 user=g13_web dbname=g13 sslmode=require" \
    -c 'select ssl, version, cipher, bits from pg_stat_ssl where pid = pg_backend_pid()'
 ssl | version |         cipher         | bits 
-----+---------+------------------------+------
 t   | TLSv1.3 | TLS_AES_256_GCM_SHA384 |  256
(1 row)

$ PGPASSWORD=web-pw psql "host=172.17.0.2 user=g13_web dbname=g13 sslmode=verify-full" -c 'select 1'
psql: error: connection to server at "172.17.0.2", port 5432 failed: root certificate file "/root/.postgresql/root.crt" does not exist
Either provide the file, use the system's trusted roots with sslrootcert=system, or change sslmode to disable server certificate verification.

$ PGPASSWORD=web-pw psql "host=172.17.0.2 user=g13_web dbname=g13 sslmode=verify-full sslrootcert=/tmp/g13tls/root.crt" -c 'select 1'
psql: error: connection to server at "172.17.0.2", port 5432 failed: server certificate for "sqlguide-pg" does not match host name "172.17.0.2"
```

Before TLS was enabled, `sslmode=require` failed with `server does not support SSL, but SSL was required`. The settings were reverted afterwards with `ALTER SYSTEM RESET ssl; ALTER SYSTEM RESET ssl_cert_file; ALTER SYSTEM RESET ssl_key_file; SELECT pg_reload_conf();`.

The client `sslmode` matters as much as the server:

| sslmode | Encrypts | Verifies server cert | Verifies host name | Protects against MITM |
|---|---|---|---|---|
| `disable` | no | no | no | no |
| `prefer` (libpq default) | if the server offers | no | no | no |
| `require` | yes | no (unless a root cert file exists) | no | no |
| `verify-ca` | yes | yes | no | partly |
| `verify-full` | yes | yes | yes | yes |

Only `verify-full` with a certificate whose CN/SAN matches the host name you connect to stops an active attacker; the two failures above are that check doing its job. On the server side, use `hostssl` lines in `pg_hba.conf` to refuse unencrypted TCP, and `ssl_min_protocol_version` (default `TLSv1.2`).

MySQL 8.4 generates a self-signed certificate at initialisation, so TLS is on by default and clients use it unless told otherwise. To *require* it per account or globally:

```sql
-- MySQL 8.4
ALTER USER 'g13_web'@'%' REQUIRE SSL FAILED_LOGIN_ATTEMPTS 3 PASSWORD_LOCK_TIME 1;
SELECT user, host, ssl_type, plugin FROM mysql.user WHERE user='g13_web';
SHOW VARIABLES LIKE 'require_secure_transport';
SELECT PLUGIN_NAME, PLUGIN_STATUS FROM information_schema.plugins WHERE PLUGIN_NAME='mysql_native_password';
```

MySQL 8.4:

```text
+---------+-----------+----------+-----------------------+
| user    | host      | ssl_type | plugin                |
+---------+-----------+----------+-----------------------+
| g13_web | %         | ANY      | caching_sha2_password |
| g13_web | localhost |          | caching_sha2_password |
+---------+-----------+----------+-----------------------+
+--------------------------+-------+
| Variable_name            | Value |
+--------------------------+-------+
| require_secure_transport | OFF   |
+--------------------------+-------+
+-----------------------+---------------+
| PLUGIN_NAME           | PLUGIN_STATUS |
+-----------------------+---------------+
| mysql_native_password | DISABLED      |
+-----------------------+---------------+
```

```text
$ mysql -ug13_web -pWeb-pw-123 -h 127.0.0.1 --ssl-mode=DISABLED -e "SELECT 1"
ERROR 1045 (28000): Access denied for user 'g13_web'@'127.0.0.1' (using password: YES)

$ mysql -ug13_web -pWeb-pw-123 -h 127.0.0.1 -e "SHOW SESSION STATUS WHERE Variable_name IN ('Ssl_version','Ssl_cipher')"
+---------------+------------------------+
| Variable_name | Value                  |
+---------------+------------------------+
| Ssl_cipher    | TLS_AES_128_GCM_SHA256 |
| Ssl_version   | TLSv1.3                |
+---------------+------------------------+
```

`require_secure_transport = ON` enforces TLS for every TCP account. The client equivalent of `verify-full` is `--ssl-mode=VERIFY_IDENTITY`.

SQLite has no network protocol and therefore no authentication: access control is file-system permissions on the database file (and its `-wal`/`-shm` side files).

---
## 7. SQL injection and safe dynamic SQL

### 7.1 The vulnerability

SQL injection happens when untrusted text is pasted into the *text* of a SQL statement, so that data becomes code. The fix is equally simple to state: send values separately from the statement, as **parameters**, so the server never parses them as SQL.

A minimal Python program against the SQLite copy of `shop`, using only the standard library:

```python
# file: injection.py
import sqlite3

conn = sqlite3.connect("shop.db")

def find_customer_unsafe(email):
    sql = f"SELECT customer_id, name FROM customers WHERE email = '{email}'"
    print("SQL sent:", sql)
    return conn.execute(sql).fetchall()

def find_customer_safe(email):
    sql = "SELECT customer_id, name FROM customers WHERE email = ?"
    return conn.execute(sql, (email,)).fetchall()

attack = "x' OR '1'='1"

print(find_customer_unsafe("alice@example.com"))
print(find_customer_unsafe(attack))
print(find_customer_safe("alice@example.com"))
print(find_customer_safe(attack))

# named parameters work too
print(conn.execute(
    "SELECT count(*) FROM orders WHERE customer_id = :cid AND status = :st",
    {"cid": 1, "st": "delivered"}).fetchone())

# identifiers cannot be parameters: allow-list them
ALLOWED_SORT = {"name": "name", "country": "country", "created": "created_at"}
def list_customers(sort_key):
    col = ALLOWED_SORT[sort_key]          # KeyError for anything unexpected
    return conn.execute(f"SELECT name FROM customers ORDER BY {col} LIMIT 3").fetchall()

print(list_customers("country"))
try:
    list_customers("name; DROP TABLE customers")
except KeyError as e:
    print("rejected sort key:", e)
```

```text
$ python3 injection.py
SQL sent: SELECT customer_id, name FROM customers WHERE email = 'alice@example.com'
[(1, 'Alice Martin')]
SQL sent: SELECT customer_id, name FROM customers WHERE email = 'x' OR '1'='1'
[(1, 'Alice Martin'), (2, 'Bruno Rossi'), (3, 'Chiara Bianchi'), (4, 'David Smith'), (5, 'Eva Novak'), (6, 'Frank Müller'), (7, 'Grace Lee'), (8, 'Hugo Silva'), (9, 'Ines García'), (10, 'Jonas Berg')]
[(1, 'Alice Martin')]
[]
(3,)
[('Eva Novak',), ('Frank Müller',), ('Ines García',)]
rejected sort key: 'name; DROP TABLE customers'
```

The attack string closed the quote and appended `OR '1'='1'`, turning a lookup into "every customer". With a `?` placeholder the same string is just an e-mail address that matches nothing. The same pattern breaks login checks (`... AND password = '' OR '1'='1'`), and with drivers that allow several statements per call, `'; DROP TABLE customers; --` does what it says. Python's `sqlite3` refuses multiple statements in `execute()`:

```text
ProgrammingError: You can only execute one statement at a time.
```

That is a mitigation, not a defence: `UNION SELECT` injections need only one statement and can read any table the connection can.

Why escaping by hand is not the answer: each engine has different quoting rules (`''` versus `\'` in MySQL depending on `NO_BACKSLASH_ESCAPES`, character-set tricks with multi-byte encodings), and every code path must remember to do it. Parameters are correct by construction.

### 7.2 Server-side prepared statements

Drivers implement parameters either client-side (safely quoting values into the text) or with the protocol's extended query mode (statement and values travel in separate messages). You can do the latter by hand in SQL with `PREPARE`/`EXECUTE`:

```sql
PREPARE find_customer(text) AS
    SELECT customer_id, name FROM customers WHERE email = $1;
EXECUTE find_customer('bruno@example.com');
EXECUTE find_customer($$x' OR '1'='1$$);
SELECT name, parameter_types, generic_plans, custom_plans FROM pg_prepared_statements;
DEALLOCATE find_customer;
```

```text
 customer_id |    name     
-------------+-------------
           2 | Bruno Rossi
(1 row)

 customer_id | name 
-------------+------
(0 rows)

     name      | parameter_types | generic_plans | custom_plans 
---------------+-----------------+---------------+--------------
 find_customer | {text}          |             0 |            2
(1 row)
```

psql 16+ can send any statement through the extended protocol with `\bind` (values are never interpolated into the SQL text):

```sql
SELECT customer_id, name FROM customers WHERE email = $1 \bind 'chiara@example.com' \g
SELECT customer_id, name FROM customers WHERE email = $1 \bind 'x'' OR ''1''=''1' \g
```

```text
 customer_id |      name      
-------------+----------------
           3 | Chiara Bianchi
(1 row)

 customer_id | name 
-------------+------
(0 rows)
```

MySQL's SQL-level prepared statements take parameters from user variables:

```sql
-- MySQL 8.4
PREPARE find_customer FROM 'SELECT customer_id, name FROM customers WHERE email = ?';
SET @e = 'david@example.com';
EXECUTE find_customer USING @e;
SET @e = 'x'' OR ''1''=''1';
EXECUTE find_customer USING @e;
DEALLOCATE PREPARE find_customer;
```

MySQL 8.4:

```text
+-------------+-------------+
| customer_id | name        |
+-------------+-------------+
|           4 | David Smith |
+-------------+-------------+
Empty set (0.00 sec)
```

Placeholder syntax by driver/engine:

| Environment | Placeholder |
|---|---|
| PostgreSQL protocol, psql `\bind`, `PREPARE` | `$1, $2` |
| Python DB-API: sqlite3 | `?` or `:name` |
| Python psycopg 3 | `%s` or `%(name)s` (the driver converts to `$n`) |
| JDBC | `?` |
| Go `database/sql` with pgx | `$1` |
| MySQL protocol, `PREPARE` | `?` |
| SQL Server (ADO.NET) | `@name` |
| Oracle | `:name` or `:1` |

### 7.3 Dynamic identifiers

Parameters can carry only **values**. Table names, column names, sort directions and `IN`-list lengths are part of the statement's structure. Options, safest first:

1. **Allow-list** in the application (the `ALLOWED_SORT` dictionary above). Map user input to a fixed set of known identifiers.
2. **Quote identifiers** with the server's quoting function when the set is not fixed: PostgreSQL `format('%I')` / `quote_ident()`, MySQL backticks with doubled inner backticks, SQL Server `QUOTENAME()`.
3. **Validate** by casting to a catalog type: `'name'::regclass` fails unless the relation exists and the name is syntactically a name.

```sql
SELECT format('SELECT count(*) FROM %I WHERE %I = %L', 'orders', 'status', 'paid') AS q1;
SELECT format('SELECT * FROM %I', 'Order Items; DROP TABLE x') AS q2;
SELECT format('... WHERE name = %L', $$O'Brien$$) AS q3, format('%L', NULL) AS q4;
SELECT quote_ident('orders') AS a, quote_ident('Orders') AS b, quote_literal($$it's$$) AS c, quote_nullable(NULL) AS d;
```

```text
                        q1                         
---------------------------------------------------
 SELECT count(*) FROM orders WHERE status = 'paid'
(1 row)

                    q2                     
-------------------------------------------
 SELECT * FROM "Order Items; DROP TABLE x"
(1 row)

             q3              |  q4  
-----------------------------+------
 ... WHERE name = 'O''Brien' | NULL
(1 row)

   a    |    b     |    c    |  d   
--------+----------+---------+------
 orders | "Orders" | 'it''s' | NULL
(1 row)
```

`%I` double-quotes only when needed, so the malicious name becomes one (non-existent) identifier. `%L` quotes a literal and turns NULL into the keyword `NULL`. `%s` inserts text unquoted: never use it with untrusted input.

### 7.4 Dynamic SQL inside PL/pgSQL

Stored code is not immune. Here is the same bug inside a function, and the fix that combines `%I` for identifiers with `EXECUTE ... USING` for values:

```sql
CREATE FUNCTION count_by_status_unsafe(p_status text) RETURNS bigint
LANGUAGE plpgsql AS $$
DECLARE n bigint;
BEGIN
    EXECUTE 'SELECT count(*) FROM orders WHERE status = ''' || p_status || '''' INTO n;
    RETURN n;
END $$;

CREATE FUNCTION count_where(p_table text, p_column text, p_value text) RETURNS bigint
LANGUAGE plpgsql AS $$
DECLARE n bigint;
BEGIN
    EXECUTE format('SELECT count(*) FROM %I WHERE %I = $1', p_table, p_column)
       INTO n
      USING p_value;
    RETURN n;
END $$;

SELECT count_by_status_unsafe('paid') AS paid,
       count_by_status_unsafe($$x' OR 'a'='a$$) AS injected;
SELECT count_where('orders', 'status', 'paid') AS paid,
       count_where('orders', 'status', $$x' OR 'a'='a$$) AS not_injected;
SELECT count_where('orders; DROP TABLE orders', 'status', 'paid');
```

```text
 paid | injected 
------+----------
    2 |       18
(1 row)

 paid | not_injected 
------+--------------
    2 |            0
(1 row)

ERROR:  relation "orders; DROP TABLE orders" does not exist
LINE 1: SELECT count(*) FROM "orders; DROP TABLE orders" WHERE statu...
                             ^
QUERY:  SELECT count(*) FROM "orders; DROP TABLE orders" WHERE status = $1
CONTEXT:  PL/pgSQL function count_where(text,text,text) line 4 at EXECUTE
```

`regclass` is a cheap validator for a table-name argument:

```sql
SELECT 'public.orders'::regclass AS ok;
SELECT 'orders; drop table x'::regclass;
```

```text
   ok   
--------
 orders
(1 row)

ERROR:  invalid name syntax
LINE 1: SELECT 'orders; drop table x'::regclass;
               ^
```

Even with safe quoting, a function that accepts any table name lets the caller read any table the function's executing role can read. If the function is `SECURITY DEFINER`, that is the owner's privileges; restrict the allowed tables explicitly.

### 7.5 Defence in depth

Parameterisation is the fix; the rest limits damage when something slips through:

- Least-privilege application roles (section 3): an injected `DROP TABLE` fails with "must be owner".
- RLS (section 4): an injected `OR 1=1` still only sees the tenant's rows (unless the attacker can also `SET app.tenant_id`).
- No superuser applications: superuser injection can use `COPY ... TO PROGRAM` to run shell commands.
- `statement_timeout` limits `pg_sleep`-style blind injection and runaway queries.
- ORMs and query builders parameterise by default, but every one of them has a raw-SQL escape hatch (`raw()`, `text()`, `execute(f"...")`); review those.

---

## 8. Secrets and encryption

### 8.1 Handling database credentials

- **Never in source control.** Use environment variables, a secrets manager (Vault, AWS Secrets Manager, GCP Secret Manager, Kubernetes secrets) or a `~/.pgpass` file with mode `0600` (libpq ignores it otherwise). MySQL's equivalent is `mysql_config_editor` (`~/.mylogin.cnf`) or an option file readable only by the user.
- **Not on the command line.** `psql "password=..."` and `mysql -pSecret` are visible in `ps` output and shell history; MySQL even prints a warning for `-p` with a value.
- **Not in statement logs.** `CREATE ROLE ... PASSWORD '...'` and `ALTER ROLE ... PASSWORD` are logged in clear text when `log_statement` covers them (demonstrated in section 9). Use psql's `\password rolename`, which hashes the password on the client and sends only the SCRAM verifier, or set `password_encryption` and send a pre-hashed `SCRAM-SHA-256$...` string.
- **Rotation** works best with the login/group split of section 3: create the new login, deploy, drop the old one. For short-lived credentials, use `VALID UNTIL`, IAM database authentication on cloud services, or Vault's dynamic database secrets.
- `pg_dumpall --globals-only` includes password hashes (shown in section 14); treat it as a secret.

### 8.2 Encryption in transit and at rest

| Layer | PostgreSQL | MySQL / MariaDB | SQLite |
|---|---|---|---|
| In transit | TLS (`ssl=on`, `hostssl`, client `sslmode=verify-full`) | TLS on by default in MySQL 8+, `REQUIRE SSL`, `require_secure_transport` | n/a (no network) |
| At rest, whole server | Disk/volume encryption (LUKS, cloud KMS volumes); no built-in TDE in community PostgreSQL | InnoDB tablespace encryption with keyring component (MySQL), data-at-rest encryption plugins (MariaDB) | SQLCipher or the SQLite Encryption Extension (separate builds) |
| At rest, backups | Encrypt the dump/backup files (`gpg`, `age`, encrypted object storage) | same | same |
| Per column | `pgcrypto` | `AES_ENCRYPT()` / `AES_DECRYPT()` | application side |

Disk or volume encryption protects against stolen disks and discarded hardware. It does nothing against someone who can log in to the database, which is where column-level encryption and access control come in.

### 8.3 pgcrypto

`pgcrypto` is a trusted contrib extension (database owners can install it without superuser, see section 18).

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
SELECT extversion FROM pg_extension WHERE extname = 'pgcrypto';
```

```text
 extversion 
------------
 1.4
(1 row)
```

**Password hashing** for an application's own user table (if you must store passwords at all) uses `crypt()` with an adaptive algorithm such as bcrypt (`bf`); the salt and cost are stored inside the hash string:

```sql
CREATE TABLE app_users (
    username text PRIMARY KEY,
    pw_hash  text NOT NULL
);
INSERT INTO app_users VALUES ('alice', crypt('correct horse', gen_salt('bf', 10)));
SELECT username, left(pw_hash, 7) AS algo_and_cost, length(pw_hash) AS len FROM app_users;
SELECT username, pw_hash = crypt('correct horse', pw_hash) AS good_pw,
                 pw_hash = crypt('wrong guess',   pw_hash) AS bad_pw
FROM app_users;
DROP TABLE app_users;
```

```text
 username | algo_and_cost | len 
----------+---------------+-----
 alice    | $2a$10$       |  60
(1 row)

 username | good_pw | bad_pw 
----------+---------+--------
 alice    | t       | f
(1 row)
```

Hashing in the database means the plain password travels to the server and can appear in logs; hashing in the application (bcrypt, scrypt, Argon2 libraries) is usually preferable.

**Digests and MACs** (`digest()` is a plain hash; `hmac()` adds a key so outsiders cannot recompute it):

```sql
SELECT encode(digest('hello', 'sha256'), 'hex') AS sha256;
SELECT encode(hmac('order:42', 'server-side-key', 'sha256'), 'hex') AS hmac;
```

```text
                              sha256                              
------------------------------------------------------------------
 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
(1 row)

                               hmac                               
------------------------------------------------------------------
 f422feb311c7e5ef74ffe799a8e83f546075f8ced162c9a4858fbd5acd9da158
(1 row)
```

**Symmetric encryption** of a column value with OpenPGP:

```sql
CREATE TEMP TABLE vault AS
SELECT 1 AS id, pgp_sym_encrypt('IBAN IT60X0542811101000000123456', 'demo-key') AS secret;
SELECT id, length(secret) AS cipher_bytes, left(encode(secret, 'hex'), 20) AS cipher_hex FROM vault;
SELECT pgp_sym_decrypt(secret, 'demo-key') AS plain FROM vault;
SELECT pgp_sym_decrypt(secret, 'wrong-key') FROM vault;
SELECT encode(gen_random_bytes(16), 'hex') AS token;
```

```text
 id | cipher_bytes |      cipher_hex      
----+--------------+----------------------
  1 |           98 | c30d04070302c55ee1cd
(1 row)

              plain               
----------------------------------
 IBAN IT60X0542811101000000123456
(1 row)

ERROR:  Wrong key or corrupt data
              token               
----------------------------------
 cc25bdf478a6e8df231756883668d68b
(1 row)
```

The weak point is the key. If it is written in the SQL, it lands in `pg_stat_statements`, in the server log under `log_statement`, and in `pg_stat_activity` while the query runs. Pass it as a bind parameter at least, and prefer encrypting in the application so the database never sees key or plaintext. Encrypted columns cannot be indexed or searched meaningfully; store an HMAC alongside if you need equality lookups.

---

## 9. Auditing and statement logging

### 9.1 log_statement and log_min_duration_statement

PostgreSQL's built-in logging is controlled by a few parameters (`log_statement` and `log_min_duration_statement` are `superuser` context: settable per session by superusers, or per role/database with `ALTER ROLE/DATABASE ... SET`):

| Parameter | Values | Logs |
|---|---|---|
| `log_statement` | `none`, `ddl`, `mod`, `all` | statement text when it starts (`mod` = DDL + data-modifying) |
| `log_min_duration_statement` | ms, `-1` off, `0` all | statements that ran at least this long, with duration |
| `log_connections`, `log_disconnections` | on/off (PG18: list of aspects) | session start/end, authentication |
| `log_lock_waits` | on/off | waits longer than `deadlock_timeout` |
| `log_line_prefix` | format | prefix with time, PID, user, db, application |

```sql
SET log_statement = 'all';
SELECT count(*) FROM orders WHERE status = 'paid';
ALTER ROLE g13_analyst PASSWORD 'analyst-pw-2';
RESET log_statement;
SET log_min_duration_statement = '100ms';
SELECT pg_sleep(0.2), 'slow one' AS label;
SELECT 'fast one' AS label;
RESET log_min_duration_statement;
```

Server log (the container's stderr, read with `docker logs`):

```text
2026-12-13 21:43:25.643 UTC [4044] LOG:  statement: SELECT count(*) FROM orders WHERE status = 'paid';
2026-12-13 21:43:25.645 UTC [4044] LOG:  statement: ALTER ROLE g13_analyst PASSWORD 'analyst-pw-2';
2026-12-13 21:43:25.659 UTC [4044] LOG:  statement: RESET log_statement;
2026-12-13 21:43:25.860 UTC [4044] LOG:  duration: 200.600 ms  statement: SELECT pg_sleep(0.2), 'slow one' AS label;
```

Two lessons: the new password is now in the log file in clear text, and only the slow statement was logged by `log_min_duration_statement`. `log_statement = 'all'` on a busy server produces enormous logs and some overhead; `ddl` is the usual production setting, with `log_min_duration_statement` around 100 ms to 1 s for performance work.

### 9.2 pgaudit

`log_statement` logs what the client sent, not what was executed: a function that deletes rows, or dynamic SQL in a `DO` block, shows only the outer call. The **pgaudit** extension (separate project, packaged by most distributions and cloud providers; not installed in this container) logs at execution time with a structured, classifiable format:

```text
# postgresql.conf (not run: requires installing pgaudit and a restart for shared_preload_libraries)
shared_preload_libraries = 'pgaudit'
pgaudit.log = 'ddl, role, write'      # classes: read, write, function, role, ddl, misc, misc_set, all
pgaudit.log_relation = on             # one entry per table touched
pgaudit.role = 'auditor'              # object audit: log what this role has been granted
```

Session audit logs classes of statements for everyone; object audit logs access to particular tables by granting privileges on them to a dummy auditor role. Log entries look like `AUDIT: SESSION,1,1,WRITE,UPDATE,TABLE,public.orders,...`.

### 9.3 Other audit approaches

- **Trigger-based audit tables** record old and new rows with the user and time; they live inside the database (and can be tampered with by its owner). See [guide 12](12-views-functions-procedures-and-triggers.md).
- **Logical decoding / CDC** (Debezium, `wal2json`) streams every change out of the database.
- **Ship logs off the server** (syslog, a log collector) so that a compromised database account cannot erase its tracks.
- MySQL: the general query log (`general_log`, everything, very heavy), the slow query log, and audit plugins (MySQL Enterprise Audit in the commercial edition, Percona Server's audit log plugin, and MariaDB's `server_audit` plugin, which ships with MariaDB).

---

## 10. Server configuration

### 10.1 Where settings come from

PostgreSQL reads settings, in increasing priority, from: built-in defaults, `postgresql.conf`, `postgresql.auto.conf` (written by `ALTER SYSTEM`), command-line options, then per-database, per-role and per-role-in-database settings at connection time, and finally `SET` in the session. `pg_settings` shows the effective value and where it came from:

```sql
SHOW work_mem;
SHOW config_file;
SELECT name, setting, unit, context, source, boot_val, reset_val
FROM pg_settings
WHERE name IN ('shared_buffers','work_mem','maintenance_work_mem','effective_cache_size',
               'max_connections','wal_buffers','autovacuum_work_mem','random_page_cost')
ORDER BY name;
```

```text
 work_mem 
----------
 4MB
(1 row)

                  config_file                  
-----------------------------------------------
 /var/lib/postgresql/19/docker/postgresql.conf
(1 row)

         name         | setting |  unit  |  context   |       source       | boot_val | reset_val 
----------------------+---------+--------+------------+--------------------+----------+-----------
 autovacuum_work_mem  | -1      | kB     | sighup     | default            | -1       | -1
 effective_cache_size | 524288  | 8kB    | user       | default            | 524288   | 524288
 maintenance_work_mem | 65536   | kB     | user       | default            | 65536    | 65536
 max_connections      | 100     | (null) | postmaster | configuration file | 100      | 100
 random_page_cost     | 4       | (null) | user       | default            | 4        | 4
 shared_buffers       | 16384   | 8kB    | postmaster | configuration file | 16384    | 16384
 wal_buffers          | 512     | 8kB    | postmaster | default            | -1       | 512
 work_mem             | 4096    | kB     | user       | default            | 4096     | 4096
(8 rows)
```

`setting` is in `unit`: `shared_buffers` = 16384 x 8 kB = 128 MB. `SHOW` formats it for humans.

### 10.2 Context: what needs a reload, a restart, or nothing

```sql
SELECT context, count(*) FROM pg_settings GROUP BY context ORDER BY count(*) DESC;
```

```text
      context      | count 
-------------------+-------
 user              |   155
 sighup            |   116
 postmaster        |    72
 superuser         |    54
 internal          |    22
 superuser-backend |     4
 backend           |     2
(7 rows)
```

| context | Who can change it, and how |
|---|---|
| `user` | Any user with `SET`; also per role/database |
| `superuser` | Superusers (or roles granted `SET` on the parameter) with `SET` |
| `sighup` | Config file or `ALTER SYSTEM`, then reload (`SELECT pg_reload_conf()`, `pg_ctl reload`, `SIGHUP`) |
| `superuser-backend`, `backend` | At connection start only |
| `postmaster` | Config file or `ALTER SYSTEM`, then **restart** |
| `internal` | Read-only, fixed at compile time or initdb |

Trying a restart-only setting in a session, and a superuser-only one as an ordinary role:

```sql
SET shared_buffers = '1GB';
SET ROLE g13_web;
SET log_min_duration_statement = 0;
RESET ROLE;
```

```text
ERROR:  parameter "shared_buffers" cannot be changed without restarting the server
SET
ERROR:  permission denied to set parameter "log_min_duration_statement"
RESET
```

### 10.3 ALTER SYSTEM and reload

`ALTER SYSTEM` writes `postgresql.auto.conf` in the data directory; it takes effect at the next reload or restart, depending on the context. A reloadable parameter, changed and reverted:

```sql
ALTER SYSTEM SET log_min_duration_statement = '250ms';
SELECT sourcefile, name, setting, applied, error FROM pg_file_settings
WHERE name = 'log_min_duration_statement';
SELECT pg_reload_conf();
SELECT name, setting, unit, source, pending_restart FROM pg_settings
WHERE name = 'log_min_duration_statement';
```

```text
                     sourcefile                     |            name            | setting | applied | error  
----------------------------------------------------+----------------------------+---------+---------+--------
 /var/lib/postgresql/19/docker/postgresql.auto.conf | log_min_duration_statement | 250ms   | t       | (null)
(1 row)

 pg_reload_conf 
----------------
 t
(1 row)

            name            | setting | unit |       source       | pending_restart 
----------------------------+---------+------+--------------------+-----------------
 log_min_duration_statement | 250     | ms   | configuration file | f
(1 row)
```

```sql
ALTER SYSTEM RESET log_min_duration_statement;
SELECT pg_reload_conf();
SELECT name, setting, source FROM pg_settings WHERE name = 'log_min_duration_statement';
```

```text
 pg_reload_conf 
----------------
 t
(1 row)

            name            | setting | source  
----------------------------+---------+---------
 log_min_duration_statement | -1      | default
(1 row)
```

`pg_file_settings` is the tool for "I edited the file, why did nothing change?": it shows every setting in the files, whether it can be applied, and parse errors, before you reload. For a `postmaster` parameter changed with `ALTER SYSTEM` and reloaded, `pg_settings.pending_restart` turns `t` until the restart (not demonstrated here: the shared server was not to be restarted).

`ALTER SYSTEM` is only for superusers (or roles granted `ALTER SYSTEM ON PARAMETER`), and can be disabled entirely with `allow_alter_system = off` (PG17+) when configuration is managed by tooling.

### 10.4 Per-session, per-transaction, per-role and per-database settings

```sql
SET work_mem = '64MB';
SELECT current_setting('work_mem') AS now, source FROM pg_settings WHERE name = 'work_mem';
BEGIN;
SET LOCAL work_mem = '256MB';
SHOW work_mem;
COMMIT;
SHOW work_mem;
RESET work_mem;
SHOW work_mem;
```

```text
 now  | source  
------+---------
 64MB | session
(1 row)

BEGIN
SET
 work_mem 
----------
 256MB
(1 row)

COMMIT
 work_mem 
----------
 64MB
(1 row)

RESET
 work_mem 
----------
 4MB
(1 row)
```

Persistent defaults for a database, a role, or a role in one database:

```sql
ALTER DATABASE g13 SET statement_timeout = '30s';
ALTER ROLE g13_web IN DATABASE g13 SET statement_timeout = '5s';
ALTER ROLE g13_analyst SET work_mem = '32MB';
SELECT coalesce(d.datname, '(all)') AS db, coalesce(r.rolname, '(all)') AS role, s.setconfig
FROM pg_db_role_setting s
LEFT JOIN pg_database d ON d.oid = s.setdatabase
LEFT JOIN pg_roles r ON r.oid = s.setrole
WHERE d.datname = 'g13' OR r.rolname LIKE 'g13\_%'
ORDER BY 1, 2;
```

```text
  db   |     role     |        setconfig        
-------+--------------+-------------------------
 (all) | g13_analyst  | {work_mem=32MB}
 (all) | g13_migrator | {role=g13_owner}
 g13   | (all)        | {statement_timeout=30s}
 g13   | g13_web      | {statement_timeout=5s}
(4 rows)
```

New sessions pick these up (role-in-database beats role, which beats database):

```sql
-- new session as g13_web, then a new session as g13_analyst
SHOW statement_timeout;
SHOW work_mem;
```

```text
 statement_timeout 
-------------------
 5s
(1 row)

 work_mem 
----------
 4MB
(1 row)
```

```text
 statement_timeout 
-------------------
 30s
(1 row)

 work_mem 
----------
 32MB
(1 row)
```

(`\drds` in psql lists these settings.) The database-wide `statement_timeout = 30s` is a sensible guard rail; remember it also applies to your own maintenance sessions in that database. It cancelled a 75-second `pg_sleep` during the work on section 12.

### 10.5 Granting SET on a parameter

Since PostgreSQL 15 a superuser can let a non-superuser change a `superuser`-context parameter:

```sql
GRANT SET ON PARAMETER log_min_duration_statement TO g13_web;
SELECT parname, paracl FROM pg_parameter_acl;
```

```text
          parname           |                  paracl                   
----------------------------+-------------------------------------------
 log_min_duration_statement | {postgres=sA/postgres,g13_web=s/postgres}
(1 row)
```

```sql
-- logged in as g13_web
SET log_min_duration_statement = '1s';
SHOW log_min_duration_statement;
```

```text
SET
 log_min_duration_statement 
----------------------------
 1s
(1 row)
```

The check uses `current_user`. A first attempt granted it to `g13_migrator`, whose sessions start as `g13_owner` (section 3.3), and the `SET` failed with "permission denied": the grant has to reach the role that is current when `SET` runs.

### 10.6 Key memory and resource settings

| Setting | Context | Default | What it is | Starting point |
|---|---|---|---|---|
| `shared_buffers` | restart | 128MB | PostgreSQL's own page cache, shared by all sessions | ~25% of RAM on a dedicated server; more rarely helps because the OS cache also holds data |
| `effective_cache_size` | user | 4GB | Planner hint: how much data the OS + shared buffers can cache. Allocates nothing | 50-75% of RAM |
| `work_mem` | user | 4MB | Memory **per sort/hash node per query**, before spilling to temp files | 16-64MB; raise per session for reports. A query with 5 hash joins in 4 parallel workers can use 20x this |
| `hash_mem_multiplier` | user | 2.0 | Hash nodes may use `work_mem` times this | leave |
| `maintenance_work_mem` | user | 64MB | `VACUUM`, `CREATE INDEX`, `ALTER TABLE ADD FOREIGN KEY` | 256MB-1GB |
| `autovacuum_work_mem` | reload | -1 (= maintenance_work_mem) | Per autovacuum worker | leave or cap |
| `max_connections` | restart | 100 | Each connection is a process with its own memory | keep low, use a pooler (section 11) |
| `wal_buffers` | restart | -1 (auto, 1/32 of shared_buffers up to 16MB) | WAL write buffer | leave |
| `max_wal_size` | reload | 1GB | Checkpoint distance | raise (4-16GB) on write-heavy systems to reduce checkpoints and full-page writes |
| `random_page_cost` | user | 4 | Planner cost of a random read | 1.1-1.5 on SSDs |
| `io_method` (PG18+) | restart | `worker` | Asynchronous I/O implementation (`sync`, `worker`, `io_uring`) | leave |

Total memory is roughly `shared_buffers + max_connections x (per-session overhead + work_mem x nodes)`. The multiplicative `work_mem` is the usual cause of out-of-memory kills. Watch `temp_files` in `pg_stat_database` and `log_temp_files` to see when queries spill.

### 10.7 MySQL configuration

MySQL reads `my.cnf` option files; `SET GLOBAL` changes a dynamic variable until restart; `SET PERSIST` also writes it to `mysqld-auto.cnf` in the data directory (the analogue of `ALTER SYSTEM`):

```sql
-- MySQL 8.4
SHOW VARIABLES WHERE Variable_name IN ('innodb_buffer_pool_size','max_connections','long_query_time',
                                       'slow_query_log','sort_buffer_size','tmp_table_size');
SET PERSIST long_query_time = 2;
SELECT * FROM performance_schema.persisted_variables;
SELECT @@GLOBAL.long_query_time, @@SESSION.long_query_time;
RESET PERSIST long_query_time;
SET GLOBAL long_query_time = DEFAULT;
```

MySQL 8.4:

```text
+-------------------------+-----------+
| Variable_name           | Value     |
+-------------------------+-----------+
| innodb_buffer_pool_size | 134217728 |
| long_query_time         | 10.000000 |
| max_connections         | 151       |
| slow_query_log          | OFF       |
| sort_buffer_size        | 262144    |
| tmp_table_size          | 16777216  |
+-------------------------+-----------+

+-----------------+----------------+
| VARIABLE_NAME   | VARIABLE_VALUE |
+-----------------+----------------+
| long_query_time | 2.000000       |
+-----------------+----------------+

+--------------------------+---------------------------+
| @@GLOBAL.long_query_time | @@SESSION.long_query_time |
+--------------------------+---------------------------+
|                 2.000000 |                 10.000000 |
+--------------------------+---------------------------+
```

A global change does not affect sessions that are already open (their session copy was taken at connect), as the last result shows. `SET PERSIST_ONLY` writes the file without changing the running value, for read-only variables that need a restart. The InnoDB buffer pool (`innodb_buffer_pool_size`, typically 50-75% of RAM on a dedicated server) is the counterpart of `shared_buffers` and can be resized online in MySQL. MariaDB has `SET GLOBAL` but no `SET PERSIST`; edit the option files.

SQLite has no server: settings are per-connection `PRAGMA`s (`cache_size`, `journal_mode`, `synchronous`, `busy_timeout`, `foreign_keys`), and must be issued by every connection that needs them (except `journal_mode=WAL`, which is persistent).

---
## 11. Connections and pooling

### 11.1 Why connections are expensive in PostgreSQL

PostgreSQL forks one operating-system process per connection. Each costs a few MB of private memory even when idle, plus caches that grow with the number of tables touched, and every active process competes for CPU and locks. Throughput typically peaks at a few times the number of CPU cores of *active* sessions and then falls. `max_connections` (restart to change) is a hard cap, with `superuser_reserved_connections` and `reserved_connections` (for members of `pg_use_reserved_connections`) kept back so an administrator can still get in when it is reached.

```sql
SELECT name, setting FROM pg_settings
WHERE name IN ('max_connections','superuser_reserved_connections','reserved_connections');
SELECT backend_type, count(*) FROM pg_stat_activity GROUP BY 1 ORDER BY 2 DESC, 1;
```

```text
              name              | setting 
--------------------------------+---------
 max_connections                | 100
 reserved_connections           | 0
 superuser_reserved_connections | 3
(3 rows)

         backend_type         | count 
------------------------------+-------
 io worker                    |     3
 client backend               |     2
 autovacuum launcher          |     1
 background writer            |     1
 checkpointer                 |     1
 logical replication launcher |     1
 walwriter                    |     1
(7 rows)
```

`pg_stat_activity` lists background processes too; filter on `backend_type = 'client backend'` to count real sessions.

### 11.2 Per-role and per-database limits

```sql
ALTER ROLE g13_analyst CONNECTION LIMIT 1;
```

With one `g13_analyst` session already running `pg_sleep(4)` in the background, a second login is refused:

```text
$ psql -U g13_analyst -d g13 -c "select 1"
psql: error: connection to server on socket "/run/postgresql/.s.PGSQL.5432" failed: FATAL:  too many connections for role "g13_analyst"
```

```sql
SELECT usename, datname, state, wait_event_type, wait_event, left(query, 30) AS query
FROM pg_stat_activity WHERE usename LIKE 'g13\_%';
ALTER ROLE g13_analyst CONNECTION LIMIT -1;
```

```text
   usename   | datname | state  | wait_event_type | wait_event |       query        
-------------+---------+--------+-----------------+------------+--------------------
 g13_analyst | g13     | active | Timeout         | PgSleep    | select pg_sleep(4)
(1 row)
```

`ALTER DATABASE ... CONNECTION LIMIT n` does the same per database. Use these to stop one runaway client (a misconfigured pool, a cron job in a loop) from taking every slot.

### 11.3 Connection pooling

A **connection pool** keeps a small number of server connections open and lends them to many clients. Two places to put it:

- **In the application** (HikariCP, SQLAlchemy's pool, pgx pool, Npgsql). Simple, but every application instance has its own pool: 20 pods x 20 connections = 400 server connections.
- **An external pooler** between applications and the server: **PgBouncer** (the most common), Pgpool-II, PgCat, Odyssey, Supavisor, or the RDS/Cloud SQL proxies. Thousands of client connections share tens of server connections.

PgBouncer pool modes:

| Mode | A server connection is assigned for | Breaks |
|---|---|---|
| `session` | the whole client session | nothing; but saves little |
| `transaction` | one transaction | session state: `SET` (non-`LOCAL`), session advisory locks, `LISTEN`, temp tables kept across transactions, `WITH HOLD` cursors. Protocol-level prepared statements are supported since PgBouncer 1.21 (`max_prepared_statements`) |
| `statement` | one statement | multi-statement transactions |

Transaction pooling is the one that scales, and it is why section 4 used `SET LOCAL` / `set_config(..., true)` for the tenant: a plain `SET app.tenant_id` would stay on the server connection and leak into another client's transaction. Rules for code behind a transaction pooler: set session state inside each transaction with `SET LOCAL`, keep transactions short, and never leave one open while waiting on a user or a remote service.

A minimal PgBouncer configuration (not run here):

```text
; pgbouncer.ini
[databases]
g13 = host=10.0.1.5 port=5432 dbname=g13

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432
auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt
pool_mode = transaction
default_pool_size = 20
max_client_conn = 2000
server_reset_query =             ; not used in transaction mode
max_prepared_statements = 200
```

### 11.4 Timeouts that protect the server

| Parameter | Ends |
|---|---|
| `statement_timeout` | any statement running longer than this |
| `lock_timeout` | waiting for a lock longer than this ([guide 11](11-transactions-concurrency-and-locking.md)) |
| `idle_in_transaction_session_timeout` | sessions idle inside an open transaction (they hold locks and block VACUUM) |
| `idle_session_timeout` | idle sessions outside a transaction (careful with poolers, which keep idle connections on purpose) |
| `transaction_timeout` (PG17+) | whole transactions longer than this |

```sql
-- as g13_web
SET statement_timeout = '1s';
SELECT pg_sleep(3);
RESET statement_timeout;
```

```text
ERROR:  canceling statement due to statement timeout
```

```sql
-- as g13_web
SET idle_in_transaction_session_timeout = '1s';
BEGIN;
SELECT count(*) FROM app.tickets;
\! sleep 2
SELECT 1;
```

```text
SET
BEGIN
 count 
-------
     2
(1 row)

FATAL:  terminating connection due to idle-in-transaction timeout
server closed the connection unexpectedly
	This probably means the server terminated abnormally
	before or while processing the request.
connection to server was lost
```

The idle-in-transaction timeout terminates the whole session, not just the transaction, because the server cannot tell the client its transaction was rolled back any other way.

MySQL's equivalents: `max_connections` (151 by default), `max_user_connections` and per-account `WITH MAX_USER_CONNECTIONS n`, `wait_timeout` for idle sessions, `max_execution_time` (milliseconds, `SELECT` only). MySQL uses threads rather than processes, so connections are cheaper, but pooling (ProxySQL, MySQL Router, application pools) is still standard.

---

## 12. VACUUM, autovacuum, ANALYZE and bloat

### 12.1 Why PostgreSQL needs VACUUM

PostgreSQL's MVCC ([guide 11](11-transactions-concurrency-and-locking.md)) never overwrites a row in place. An `UPDATE` writes a new row version and marks the old one dead; a `DELETE` only marks. Dead versions stay in the table file until **VACUUM** confirms no running transaction can still see them and marks their space reusable. VACUUM also:

- updates the **visibility map**, which makes index-only scans possible and lets later vacuums skip clean pages;
- **freezes** old rows so that 32-bit transaction IDs can wrap around safely;
- updates the free space map used to place new rows.

**ANALYZE** is separate: it samples the table and refreshes the planner statistics in `pg_statistic` ([guide 10](10-indexes-query-planning-and-performance.md)).

### 12.2 Watching dead tuples accumulate

A table with autovacuum switched off so nothing interferes:

```sql
CREATE TABLE events (
    event_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    kind     text NOT NULL,
    payload  text NOT NULL
) WITH (autovacuum_enabled = false);
INSERT INTO events (kind, payload)
SELECT (ARRAY['view','click','buy'])[1 + g % 3], repeat('x', 100)
FROM generate_series(1, 100000) AS g;
ANALYZE events;
SELECT pg_size_pretty(pg_relation_size('events')) AS heap, n_live_tup, n_dead_tup
FROM pg_stat_user_tables WHERE relname = 'events';
```

```text
 heap  | n_live_tup | n_dead_tup 
-------+------------+------------
 14 MB |     100000 |          0
(1 row)
```

```sql
UPDATE events SET payload = repeat('y', 100);
UPDATE events SET payload = repeat('z', 100) WHERE kind = 'view';
SELECT pg_size_pretty(pg_relation_size('events')) AS heap, n_live_tup, n_dead_tup
FROM pg_stat_user_tables WHERE relname = 'events';
```

```text
 heap  | n_live_tup | n_dead_tup 
-------+------------+------------
 33 MB |     200000 |     133333
(1 row)
```

The two updates rewrote 133,333 rows, and the file grew from 14 MB to 33 MB. (`n_live_tup` is a running estimate maintained by the statistics system; it is off here and gets corrected by the next VACUUM or ANALYZE.) The `pgstattuple` extension measures the file exactly, at the cost of reading all of it:

```sql
CREATE EXTENSION IF NOT EXISTS pgstattuple;
SELECT table_len, tuple_count, dead_tuple_count, round(dead_tuple_percent::numeric, 1) AS dead_pct,
       round(free_percent::numeric, 1) AS free_pct
FROM pgstattuple('events');
```

```text
 table_len | tuple_count | dead_tuple_count | dead_pct | free_pct 
-----------+-------------+------------------+----------+----------
  34758656 |      100000 |           133333 |     52.9 |      0.4
(1 row)
```

### 12.3 VACUUM versus VACUUM FULL

```sql
VACUUM (VERBOSE) events;
```

```text
INFO:  vacuuming "g13.public.events"
INFO:  finished vacuuming "g13.public.events": index scans: 1
pages: 0 removed, 4243 remain, 4243 scanned (100.00% of total), 0 eagerly scanned
tuples: 133333 removed, 100000 remain, 0 are dead but not yet removable
removable cutoff: 1554, which was 0 XIDs old when operation ended
new relfrozenxid: 1550, which is 4 XIDs ahead of previous value
frozen: 0 pages from table (0.00% of total) had 0 tuples frozen
visibility map: 4243 pages set all-visible, 1818 pages set all-frozen (0 were all-visible)
index scan needed: 3637 pages from table (85.72% of total) had 133333 dead item identifiers removed
index "events_pkey": pages: 551 in total, 0 newly deleted, 0 currently deleted, 0 reusable
avg read rate: 0.000 MB/s, avg write rate: 0.535 MB/s
buffer usage: 12699 hits, 0 reads, 5 dirtied
WAL usage: 8433 records, 5 full page images, 1561386 bytes, 40960 full page image bytes, 0 buffers full
memory usage: dead item storage 0.27 MB accumulated across 1 reset (limit 64.00 MB each)
system usage: CPU: user: 0.07 s, system: 0.00 s, elapsed: 0.07 s
INFO:  vacuuming "g13.pg_toast.pg_toast_21806"
INFO:  finished vacuuming "g13.pg_toast.pg_toast_21806": index scans: 0
...
VACUUM
```

Read the key lines: 133,333 dead tuples removed, `0 are dead but not yet removable` (nothing held them back), and all pages are now all-visible. If that "not yet removable" number is large, some old transaction, prepared transaction, replication slot or standby with `hot_standby_feedback` is holding the cleanup horizon back; VACUUM cannot help until it goes away.

```sql
SELECT pg_size_pretty(pg_relation_size('events')) AS heap, n_live_tup, n_dead_tup, last_vacuum IS NOT NULL AS vacuumed
FROM pg_stat_user_tables WHERE relname = 'events';
SELECT tuple_count, dead_tuple_count, round(free_percent::numeric, 1) AS free_pct FROM pgstattuple('events');
```

```text
 heap  | n_live_tup | n_dead_tup | vacuumed 
-------+------------+------------+----------
 33 MB |     100000 |          0 | t
(1 row)

 tuple_count | dead_tuple_count | free_pct 
-------------+------------------+----------
      100000 |                0 |     56.7
(1 row)
```

Plain VACUUM does **not** shrink the file (except for empty pages at the very end); it turns dead space into free space (56.7% here) that future inserts and updates reuse. That is the steady state you want: a table that stays at a stable size. To give space back to the operating system you must rewrite the table:

```sql
VACUUM FULL events;
SELECT pg_size_pretty(pg_relation_size('events')) AS heap_after_full;
```

```text
 heap_after_full 
-----------------
 14 MB
(1 row)
```

| | `VACUUM` | `VACUUM FULL` (also `CLUSTER`) | `pg_repack` / `pg_squeeze` (extensions) |
|---|---|---|---|
| Lock | `SHARE UPDATE EXCLUSIVE`: reads and writes continue | `ACCESS EXCLUSIVE`: table unusable for the duration | brief exclusive lock at start and end |
| Returns space to OS | only trailing empty pages | yes | yes |
| Extra disk needed | no | a full copy of table and indexes | a full copy |
| Rebuilds indexes | no (cleans them) | yes | yes |
| Use | routinely (autovacuum) | one-off after a mass delete, in a maintenance window | large tables that must stay online |

### 12.4 Autovacuum

The autovacuum launcher wakes every `autovacuum_naptime` and starts workers for tables whose counters cross thresholds:

- vacuum when dead tuples > `autovacuum_vacuum_threshold + autovacuum_vacuum_scale_factor x reltuples` (capped by `autovacuum_vacuum_max_threshold`, PG18+);
- vacuum when rows inserted since the last vacuum > `autovacuum_vacuum_insert_threshold + autovacuum_vacuum_insert_scale_factor x reltuples` (for freezing and the visibility map on insert-only tables);
- analyze when rows changed > `autovacuum_analyze_threshold + autovacuum_analyze_scale_factor x reltuples`.

```sql
SELECT name, setting FROM pg_settings
WHERE name IN ('autovacuum_vacuum_threshold','autovacuum_vacuum_scale_factor',
               'autovacuum_vacuum_insert_threshold','autovacuum_vacuum_insert_scale_factor',
               'autovacuum_analyze_threshold','autovacuum_analyze_scale_factor',
               'autovacuum_vacuum_max_threshold','autovacuum_naptime','autovacuum_max_workers',
               'autovacuum_freeze_max_age','vacuum_cost_limit','autovacuum_vacuum_cost_delay')
ORDER BY name;
```

```text
                 name                  |  setting  
---------------------------------------+-----------
 autovacuum_analyze_scale_factor       | 0.1
 autovacuum_analyze_threshold          | 50
 autovacuum_freeze_max_age             | 200000000
 autovacuum_max_workers                | 3
 autovacuum_naptime                    | 60
 autovacuum_vacuum_cost_delay          | 2
 autovacuum_vacuum_insert_scale_factor | 0.2
 autovacuum_vacuum_insert_threshold    | 1000
 autovacuum_vacuum_max_threshold       | 100000000
 autovacuum_vacuum_scale_factor        | 0.2
 autovacuum_vacuum_threshold           | 50
 vacuum_cost_limit                     | 200
(12 rows)
```

When will each table be vacuumed?

```sql
SELECT s.relname, s.n_live_tup, s.n_dead_tup,
       least(current_setting('autovacuum_vacuum_threshold')::bigint
             + current_setting('autovacuum_vacuum_scale_factor')::float8 * c.reltuples,
             current_setting('autovacuum_vacuum_max_threshold')::bigint)::bigint AS vacuum_trigger_at,
       s.last_autovacuum, s.autovacuum_count
FROM pg_stat_user_tables s JOIN pg_class c ON c.oid = s.relid
WHERE s.schemaname = 'public'
ORDER BY s.relname;
```

```text
   relname   | n_live_tup | n_dead_tup | vacuum_trigger_at | last_autovacuum | autovacuum_count 
-------------+------------+------------+-------------------+-----------------+------------------
 categories  |          0 |          0 |                50 | (null)          |                0
 customers   |          0 |          2 |                50 | (null)          |                0
 employees   |          0 |          0 |                50 | (null)          |                0
 events      |     100000 |          0 |             20050 | (null)          |                0
 order_items |          0 |          0 |                50 | (null)          |                0
 orders      |          0 |          0 |                50 | (null)          |                0
 products    |          0 |          0 |                50 | (null)          |                0
(7 rows)
```

(The small tables show 0 live tuples because `g13` was cloned from `shop` with `CREATE DATABASE ... TEMPLATE`, which does not copy the cumulative statistics; their `reltuples` is still -1, "unknown", so the computed trigger is the bare threshold.)

The default 20% scale factor means a 100-million-row table accumulates 20 million dead rows before autovacuum starts. Per-table storage parameters lower it for big or hot tables:

```sql
ALTER TABLE events SET (autovacuum_enabled = true,
                        autovacuum_vacuum_scale_factor = 0.01,
                        autovacuum_vacuum_threshold = 1000);
SELECT relname, reloptions FROM pg_class WHERE relname = 'events';
UPDATE events SET kind = 'buy' WHERE event_id <= 5000;
```

```text
 relname |                                           reloptions                                           
---------+------------------------------------------------------------------------------------------------
 events  | {autovacuum_enabled=true,autovacuum_vacuum_scale_factor=0.01,autovacuum_vacuum_threshold=1000}
(1 row)

UPDATE 5000
```

New trigger point: 1000 + 0.01 x 100,000 = 2,000 dead rows. About a minute later (one naptime):

```sql
SELECT relname, n_dead_tup, last_autovacuum IS NOT NULL AS autovacuumed, autovacuum_count, autoanalyze_count
FROM pg_stat_user_tables WHERE relname = 'events';
```

```text
 relname | n_dead_tup | autovacuumed | autovacuum_count | autoanalyze_count 
---------+------------+--------------+------------------+-------------------
 events  |          0 | t            |                1 |                 1
(1 row)
```

Tuning autovacuum, in order of usefulness:

1. Never disable it globally. Disabling it on a table is only for short experiments like the one above.
2. Lower `autovacuum_vacuum_scale_factor` (0.01-0.05) on large, frequently updated tables.
3. Raise the I/O budget: `autovacuum_vacuum_cost_limit` (default -1, meaning `vacuum_cost_limit` = 200, shared by all workers) to 1000-2000 on SSDs. The 2 ms default `autovacuum_vacuum_cost_delay` throttles workers heavily.
4. More `autovacuum_max_workers` only helps when many tables need vacuum at once (PG18 made it reloadable up to `autovacuum_worker_slots`).
5. Find and remove what blocks cleanup: long transactions (`pg_stat_activity.xact_start`), idle-in-transaction sessions, abandoned replication slots, forgotten prepared transactions (`pg_prepared_xacts`).

### 12.5 Transaction ID wraparound

Transaction IDs are 32-bit. Rows older than about 2 billion transactions would appear to be "in the future" and vanish, so VACUUM must freeze old rows first. When a table's oldest unfrozen XID is older than `autovacuum_freeze_max_age` (200 million), autovacuum runs an aggressive anti-wraparound vacuum even if autovacuum is disabled, and it cannot be cancelled by lock conflicts. If that still does not keep up, the server eventually refuses new XIDs to protect the data. Monitor the age:

```sql
SELECT datname, age(datfrozenxid) AS xid_age,
       round(100.0 * age(datfrozenxid) / current_setting('autovacuum_freeze_max_age')::int, 2) AS pct_to_forced_vacuum
FROM pg_database ORDER BY xid_age DESC LIMIT 3;
```

```text
  datname  | xid_age | pct_to_forced_vacuum 
-----------+---------+----------------------
 shop      |     922 |                 0.00
 template1 |     922 |                 0.00
 postgres  |     922 |                 0.00
(3 rows)
```

On a lab server the numbers are tiny; on a busy production server, alert when any database passes about 50% of `autovacuum_freeze_max_age` and investigate what is preventing freezing.

### 12.6 Other engines

InnoDB also keeps old row versions, but in the separate undo log, purged by background threads; the table itself does not bloat from updates the same way. Fragmentation after mass deletes is reclaimed with `OPTIMIZE TABLE` (which rebuilds the table; online for InnoDB), and statistics with `ANALYZE TABLE`. SQLite reuses free pages internally and shrinks the file only with `VACUUM` or `auto_vacuum` (section 19).

---

## 13. Monitoring, slow queries and killing queries

### 13.1 The statistics views

| View | Answers |
|---|---|
| `pg_stat_activity` | Who is connected, what are they running, since when, what are they waiting on |
| `pg_stat_database` | Per-database commits, rollbacks, cache hits, temp files, deadlocks, checksum failures |
| `pg_stat_user_tables` / `_indexes` | Per-table scans (seq vs index), rows inserted/updated/deleted, dead tuples, last (auto)vacuum/analyze |
| `pg_statio_user_tables` | Per-table buffer hits versus reads |
| `pg_stat_statements` (extension) | Per normalised query: calls, total/mean time, rows, buffers, WAL |
| `pg_stat_io` (PG16+) | I/O by backend type, object and context |
| `pg_stat_wal`, `pg_stat_checkpointer` (PG17+), `pg_stat_bgwriter` | WAL generation, checkpoints, background writes |
| `pg_stat_replication`, `pg_replication_slots`, `pg_stat_subscription` | Replication (section 16) |
| `pg_stat_progress_vacuum`, `_analyze`, `_create_index`, `_basebackup`, `_copy`, `_cluster` | Progress of long operations |
| `pg_locks`, `pg_blocking_pids(pid)` | Lock waits ([guide 11](11-transactions-concurrency-and-locking.md)) |

Counters are cumulative since the last reset (`pg_stat_reset()`, `pg_stat_statements_reset()`); monitoring systems sample them and compute rates.

### 13.2 pg_stat_statements

The most useful single tool for finding what to optimise. It must be in `shared_preload_libraries` (it is in this container) and created per database with `CREATE EXTENSION`. Queries are normalised: constants become `$1`, so all calls of one query shape are aggregated.

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
SELECT count(*) FROM orders WHERE customer_id = 1 \g /dev/null
SELECT count(*) FROM orders WHERE customer_id = 2 \g /dev/null
SELECT count(*) FROM orders WHERE customer_id = 3 \g /dev/null
SELECT kind, count(*) FROM events GROUP BY kind \g /dev/null
SELECT kind, count(*) FROM events GROUP BY kind \g /dev/null

SELECT left(regexp_replace(query, '\s+', ' ', 'g'), 50) AS query, calls, rows,
       round(total_exec_time::numeric, 2) AS total_ms,
       round(mean_exec_time::numeric, 3) AS mean_ms,
       shared_blks_hit, shared_blks_read
FROM pg_stat_statements
WHERE dbid = (SELECT oid FROM pg_database WHERE datname = current_database())
  AND query ~* '^select (count|kind)'
ORDER BY total_exec_time DESC;
```

```text
                       query                        | calls | rows | total_ms | mean_ms | shared_blks_hit | shared_blks_read 
----------------------------------------------------+-------+------+----------+---------+-----------------+------------------
 SELECT kind, count(*) FROM events GROUP BY kind    |     2 |    6 |    41.82 |  20.909 |            1910 |             1910
 SELECT count(*) FROM orders WHERE customer_id = $1 |     3 |    3 |     0.19 |   0.064 |               4 |                2
(2 rows)
```

Sort by `total_exec_time` to find what costs the server the most overall (often a fast query called millions of times), by `mean_exec_time` for the slowest individual statements, and by `shared_blks_read` for I/O. The query text is visible only to superusers, the statement's own user, and members of `pg_read_all_stats`.

### 13.3 Database, table and I/O statistics

```sql
SELECT datname, numbackends, xact_commit, xact_rollback, blks_read, blks_hit,
       round(100.0 * blks_hit / nullif(blks_hit + blks_read, 0), 2) AS cache_hit_pct,
       temp_files, deadlocks
FROM pg_stat_database WHERE datname = 'g13';
```

```text
 datname | numbackends | xact_commit | xact_rollback | blks_read | blks_hit | cache_hit_pct | temp_files | deadlocks 
---------+-------------+-------------+---------------+-----------+----------+---------------+------------+-----------
 g13     |           1 |         477 |            36 |      8043 |  1454769 |         99.45 |          2 |         0
(1 row)
```

A cache hit ratio well below 99% on an OLTP database suggests the working set does not fit in `shared_buffers` (but `blks_read` includes reads served by the OS cache, so it overstates disk reads). A growing `temp_files` count means sorts and hashes are spilling: look at `work_mem` and the queries in `pg_stat_statements` with `temp_blks_written > 0`. `xact_rollback` counts every error in this guide's demos.

```sql
SELECT relname, seq_scan, seq_tup_read, idx_scan, n_tup_ins, n_tup_upd, n_tup_hot_upd, n_tup_del
FROM pg_stat_user_tables WHERE schemaname = 'public' ORDER BY seq_tup_read DESC LIMIT 4;
```

```text
  relname  | seq_scan | seq_tup_read | idx_scan | n_tup_ins | n_tup_upd | n_tup_hot_upd | n_tup_del 
-----------+----------+--------------+----------+-----------+-----------+---------------+-----------
 events    |        8 |       733333 |        1 |    100000 |    138333 |             0 |         0
 orders    |        7 |          126 |        0 |         0 |         0 |             0 |         0
 employees |        5 |           60 |        0 |         0 |         0 |             0 |         0
 customers |        3 |           30 |        6 |         0 |         2 |             2 |         0
(4 rows)
```

A big table with a large `seq_tup_read` and few `idx_scan` is a candidate for an index. `n_tup_hot_upd` counts HOT updates (heap-only tuple: no index changes needed because no indexed column changed and the page had room); a low HOT ratio on an update-heavy table suggests lowering its `fillfactor` or dropping unneeded indexes on updated columns ([guide 10](10-indexes-query-planning-and-performance.md)).

`pg_stat_io` breaks I/O down by who did it and why:

```sql
SELECT backend_type, object, context, reads, writes, extends, hits
FROM pg_stat_io
WHERE backend_type IN ('client backend', 'autovacuum worker', 'checkpointer')
  AND object = 'relation' AND (reads > 0 OR writes > 0 OR hits > 0)
ORDER BY backend_type, context;
```

```text
   backend_type    |  object  |  context  | reads  | writes | extends |   hits   
-------------------+----------+-----------+--------+--------+---------+----------
 autovacuum worker | relation | normal    |   2076 |    320 |      44 |    47637
 autovacuum worker | relation | vacuum    |   1565 |   6441 |       0 |     1760
 checkpointer      | relation | normal    | (null) |  94431 |  (null) |   (null)
 client backend    | relation | bulkread  |  35810 |  12541 |  (null) |   150535
 client backend    | relation | bulkwrite |     26 |  25500 |     758 |    41527
 client backend    | relation | normal    | 182106 | 125659 |  128278 | 53533606
 client backend    | relation | vacuum    |  12756 |  34235 |       0 |   169308
(7 rows)
```

`pg_stat_io` is cluster-wide (this server also served other databases). Healthy systems have the checkpointer and background writer doing most writes; many `writes` by client backends in `normal` context mean sessions had to evict dirty buffers themselves, a sign that `shared_buffers` or the background writer settings are too small.

### 13.4 Logging slow queries and their plans

`log_min_duration_statement` (section 9) logs slow statements. The `auto_explain` module also logs their execution plans. It is a loadable module rather than an extension; a superuser can load it into one session for diagnosis, or add it to `session_preload_libraries` / `shared_preload_libraries` for everyone:

```sql
LOAD 'auto_explain';
SET auto_explain.log_min_duration = '10ms';
SET auto_explain.log_analyze = on;
SELECT kind, count(*) FROM events GROUP BY kind ORDER BY kind;
```

```text
 kind  | count 
-------+-------
 buy   | 36666
 click | 31667
 view  | 31667
(3 rows)
```

Server log:

```text
2026-12-13 21:47:01.726 UTC [11911] LOG:  duration: 22.610 ms  plan:
	Query Text: SELECT kind, count(*) FROM events GROUP BY kind ORDER BY kind;
	Sort  (cost=3410.05..3410.06 rows=3 width=12) (actual time=22.600..22.601 rows=3.00 loops=1)
	  Sort Key: kind
	  Sort Method: quicksort  Memory: 25kB
	  ->  HashAggregate  (cost=3410.00..3410.03 rows=3 width=12) (actual time=22.557..22.558 rows=3.00 loops=1)
	        Group Key: kind
	        Batches: 1  Memory Usage: 32kB
	        ->  Seq Scan on events  (cost=0.00..2910.00 rows=100000 width=4) (actual time=0.094..5.330 rows=100000.00 loops=1)
```

`log_analyze` adds timing overhead to every statement in the session; in production enable it with sampling (`auto_explain.sample_rate`) or not at all.

MySQL's slow query log is controlled by `slow_query_log=ON`, `long_query_time` (seconds), `log_queries_not_using_indexes`; `mysqldumpslow` or `pt-query-digest` summarise it. The `performance_schema` digest table is the counterpart of `pg_stat_statements`:

```sql
-- MySQL 8.4
SELECT schema_name, left(digest_text, 55) AS digest_text, count_star,
       round(sum_timer_wait / 1e9, 2) AS total_ms
FROM performance_schema.events_statements_summary_by_digest
WHERE schema_name = 'g13' AND digest_text LIKE 'SELECT%'
ORDER BY sum_timer_wait DESC LIMIT 3;
```

MySQL 8.4:

```text
+-------------+---------------------------------------------------------+------------+----------+
| schema_name | digest_text                                             | count_star | total_ms |
+-------------+---------------------------------------------------------+------------+----------+
| g13         | SELECT `SLEEP` (?) AS `slow_report`                     |          1 |  1664.06 |
| g13         | SELECT `VARIABLE_NAME` , `VARIABLE_SOURCE` FROM `perfor |          1 |      1.7 |
| g13         | SELECT @@`version_comment` LIMIT ?                      |         11 |     0.78 |
+-------------+---------------------------------------------------------+------------+----------+
```

(Timer columns are in picoseconds, hence the division by 1e9 for milliseconds. The `SLEEP` entry is the query killed in 13.6.)

### 13.5 Cancelling and terminating sessions in PostgreSQL

Two background sessions as `g13_analyst` run long queries:

```sql
SELECT pid, usename, state, now() - query_start AS running_for, query
FROM pg_stat_activity
WHERE usename = 'g13_analyst'
ORDER BY query;
```

```text
 pid  |   usename   | state  |   running_for   |               query                
------+-------------+--------+-----------------+------------------------------------
 6929 | g13_analyst | active | 00:00:01.496592 | SELECT pg_sleep(30) /* report A */
 6930 | g13_analyst | active | 00:00:01.496246 | SELECT pg_sleep(30) /* report B */
(2 rows)
```

```sql
SELECT pg_cancel_backend(pid) FROM pg_stat_activity
WHERE usename = 'g13_analyst' AND query LIKE '%report A%';
SELECT pg_terminate_backend(pid, 5000) FROM pg_stat_activity
WHERE usename = 'g13_analyst' AND query LIKE '%report B%';
```

```text
 pg_cancel_backend 
-------------------
 t
(1 row)

 pg_terminate_backend 
----------------------
 t
(1 row)
```

What each client saw:

```text
-- session A (cancelled)
ERROR:  canceling statement due to user request

-- session B (terminated)
FATAL:  terminating connection due to administrator command
server closed the connection unexpectedly
	This probably means the server terminated abnormally
	before or while processing the request.
connection to server was lost
```

| | `pg_cancel_backend(pid)` | `pg_terminate_backend(pid [, timeout_ms])` |
|---|---|---|
| Effect | cancels the current statement (its transaction is aborted) | ends the whole session |
| Session survives | yes | no |
| Use first? | yes | when cancel does not work, or for idle-in-transaction sessions holding locks |
| Timeout argument | no | waits up to timeout ms for the process to exit, returns false if it did not |

Who may signal whom: superusers anyone; a role may signal sessions of roles whose privileges it has (including its own); members of `pg_signal_backend` may signal any non-superuser session. An ordinary role also cannot see other users' query text:

```sql
-- as g13_web, looking at a g13_analyst session (pid 7815)
SELECT pid, usename, state, query FROM pg_stat_activity WHERE pid = 7815;
SELECT pg_cancel_backend(7815);
```

```text
 pid  |   usename   | state  |          query           
------+-------------+--------+--------------------------
 7815 | g13_analyst | (null) | <insufficient privilege>
(1 row)

ERROR:  permission denied to cancel query
DETAIL:  Only roles with privileges of the role whose query is being canceled or with privileges of the "pg_signal_backend" role may cancel this query.
```

After `GRANT pg_monitor TO g13_web` the same query shows everything (the grant was revoked afterwards):

```text
 pid  |   usename   | state  |               query               
------+-------------+--------+-----------------------------------
 7815 | g13_analyst | active | SELECT pg_sleep(5) /* report C */
(1 row)
```

Useful selections for `pg_cancel_backend` / `pg_terminate_backend`:

```sql
-- sessions idle in a transaction for more than 10 minutes
SELECT pid, usename, now() - state_change AS idle_for
FROM pg_stat_activity
WHERE state = 'idle in transaction' AND now() - state_change > interval '10 minutes';
-- who blocks whom
SELECT pid, pg_blocking_pids(pid) AS blocked_by, left(query, 40) FROM pg_stat_activity
WHERE cardinality(pg_blocking_pids(pid)) > 0;
```

```text
 pid | usename | idle_for 
-----+---------+----------
(0 rows)

 pid | blocked_by | left 
-----+------------+------
(0 rows)
```

Both were empty when run here; [guide 11](11-transactions-concurrency-and-locking.md) shows blocking with real lock waits.

### 13.6 Killing queries in MySQL

```sql
-- MySQL 8.4 (a session is running SELECT SLEEP(20) AS slow_report)
SELECT id, user, db, command, time, state, info FROM information_schema.processlist WHERE info LIKE 'SELECT SLEEP%';
KILL QUERY 475;
```

MySQL 8.4:

```text
+-----+------+------+---------+------+------------+---------------------------------+
| id  | user | db   | command | time | state      | info                            |
+-----+------+------+---------+------+------------+---------------------------------+
| 475 | root | g13  | Query   |    1 | User sleep | SELECT SLEEP(20) AS slow_report |
+-----+------+------+---------+------+------------+---------------------------------+
1 row in set, 1 warning (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

The interrupted `SLEEP()` returned `1` to its client instead of `0`. `KILL QUERY id` is `pg_cancel_backend`; `KILL id` (or `KILL CONNECTION id`) is `pg_terminate_backend`. The warning is the deprecation of `information_schema.processlist`; `performance_schema.processlist` and `SHOW PROCESSLIST` are the current forms. Killing other users' threads needs the `CONNECTION_ADMIN` privilege.

---
## 14. Logical backups and restores

A **logical** backup is a description of the data as SQL or an archive of table contents (`pg_dump`, `mysqldump`, SQLite `.dump`). It is portable across versions and architectures, can restore single objects, but restores slowly on big databases and is a snapshot of one moment. A **physical** backup copies the data files plus WAL (section 15): fast, whole-cluster, and the basis of point-in-time recovery.

### 14.1 pg_dump formats

`pg_dump` takes a consistent snapshot of **one database** using a `REPEATABLE READ` transaction, so it does not block readers or writers (it takes `ACCESS SHARE` locks, which only conflict with DDL such as `DROP` or `ALTER TABLE`).

```text
$ cd /tmp/g13bk
$ pg_dump -U postgres -d g13 -Fc -f g13.dump        # custom: one compressed file, selective restore
$ pg_dump -U postgres -d g13 -Fd -j 2 -f g13.dir    # directory: one file per table, parallel dump and restore
$ pg_dump -U postgres -d g13 -Fp -f g13.sql         # plain SQL script, restore with psql
$ ls -l
drwx------    1 postgres postgres       322 Dec 13 21:47 g13.dir
-rw-rw-rw-    1 postgres postgres    335023 Dec 13 21:47 g13.dump
-rw-rw-rw-    1 postgres postgres  11213138 Dec 13 21:47 g13.sql
```

| Format | Flag | Compressed | Parallel dump | Parallel restore | Selective restore | Restore with |
|---|---|---|---|---|---|---|
| plain | `-Fp` (default) | optional (`-Z`) | no | no | edit the file | `psql` |
| custom | `-Fc` | yes | no | yes (`-j`) | yes | `pg_restore` |
| directory | `-Fd` | yes, per file | yes (`-j`) | yes | yes | `pg_restore` |
| tar | `-Ft` | no | no | no | yes | `pg_restore` |

The 11 MB plain file versus the 335 kB custom file is mostly the 100,000-row `events` table compressing well. Use custom or directory format for anything you might need to restore selectively; use plain SQL for small schemas you want to read or diff. Useful options: `-n schema` / `-N schema`, `-t table` / `-T table`, `--exclude-table-data=pattern`, `--schema-only`, `--data-only`, `--no-owner`, `--no-privileges`, `--column-inserts` (portable `INSERT`s instead of `COPY`), `-Z zstd:3` / `--compress`, `--snapshot`, and `--statistics` (PG18+) to include planner statistics, which are not dumped by default (checked here: `pg_dump -t events` contained no `pg_restore_relation_stats` calls, `pg_dump -t events --statistics` contained 5).

### 14.2 Inspecting an archive

```text
$ pg_restore -l g13.dump | head -12
;
; Archive created at 2026-12-13 21:47:36 UTC
;     dbname: g13
;     TOC Entries: 124
;     Compression: gzip
;     Dump Version: 1.16-0
;     Format: CUSTOM
;     Integer: 4 bytes
;     Offset: 8 bytes
;     Dumped from database version: 19.0
;     Dumped by pg_dump version: 19.0
;
```

Each later line is a table-of-contents entry; the dump carries ownership, ACLs, policies and default privileges:

```text
$ pg_restore -l g13.dump | grep -E "TABLE (DATA )?(public|app) (orders|documents)|POLICY|ACL app|DEFAULT ACL"
3729; 0 0 ACL app FUNCTION current_tenant() postgres
3730; 0 0 ACL app FUNCTION open_ticket(p_customer integer, p_subject text) g13_owner
3731; 0 0 ACL app TABLE audit_events g13_owner
...
249; 1259 18779 TABLE app documents g13_owner
3733; 0 0 ACL app TABLE documents g13_owner
237; 1259 16452 TABLE public orders postgres
3711; 0 18779 TABLE DATA app documents g13_owner
3699; 0 16452 TABLE DATA public orders postgres
3690; 3256 19565 POLICY app documents hide_secret g13_owner
3692; 3256 19636 POLICY app private_notes own_rows g13_owner
3691; 3256 19564 POLICY app documents tenant_isolation g13_owner
2219; 826 17565 DEFAULT ACL app DEFAULT PRIVILEGES FOR SEQUENCES g13_owner
2222; 826 17567 DEFAULT ACL app DEFAULT PRIVILEGES FOR FUNCTIONS g13_owner
2220; 826 17564 DEFAULT ACL app DEFAULT PRIVILEGES FOR TABLES g13_owner
2221; 826 17566 DEFAULT ACL - DEFAULT PRIVILEGES FOR FUNCTIONS g13_owner
```

What a database dump does **not** contain: roles and tablespaces (cluster-wide, see `pg_dumpall --globals-only` below), and database-level settings such as `ALTER DATABASE g13 SET statement_timeout` or the database's own ACL unless you dump with `--create`.

### 14.3 Selective restore: bringing back one dropped table

The classic accident:

```sql
SELECT count(*) FROM app.tickets;
DROP TABLE app.tickets CASCADE;
```

```text
 count 
-------
     2
(1 row)

DROP TABLE
```

Build a list file with just the entries you need, then restore from it with `-L`:

```text
$ pg_restore -l g13.dump | grep -E "app (tickets|tickets_ticket_id_seq)|tickets_pkey" > tickets.list
$ cat tickets.list
242; 1259 17582 TABLE app tickets g13_owner
241; 1259 17581 SEQUENCE app tickets_ticket_id_seq g13_owner
3704; 0 17582 TABLE DATA app tickets g13_owner
3758; 0 0 SEQUENCE SET app tickets_ticket_id_seq g13_owner
3515; 2606 17593 CONSTRAINT app tickets tickets_pkey g13_owner
$ pg_restore -U postgres -d g13 -L tickets.list g13.dump && echo restored
restored
```

```sql
SELECT ticket_id, customer_id, subject FROM app.tickets ORDER BY 1;
\dp app.tickets
```

```text
 ticket_id | customer_id |      subject       
-----------+-------------+--------------------
         1 |           1 | Where is my order?
         2 |           2 | Refund request
(2 rows)

                              Access privileges
 Schema |  Name   | Type  | Access privileges | Column privileges | Policies 
--------+---------+-------+-------------------+-------------------+----------
 app    | tickets | table |                   |                   | 
(1 row)
```

The data is back but the **grants are not**: ACLs are separate TOC entries, and the application would now get "permission denied". Restore them too:

```text
$ pg_restore -l g13.dump | grep -E "ACL app (TABLE|SEQUENCE) tickets" > tickets_acl.list
$ cat tickets_acl.list
3742; 0 0 ACL app TABLE tickets g13_owner
3743; 0 0 ACL app SEQUENCE tickets_ticket_id_seq g13_owner
$ pg_restore -U postgres -d g13 -L tickets_acl.list g13.dump
```

```text
                                   Access privileges
 Schema |  Name   | Type  |      Access privileges       | Column privileges | Policies 
--------+---------+-------+------------------------------+-------------------+----------
 app    | tickets | table | g13_owner=arwdDxtm/g13_owner+|                   | 
        |         |       | g13_rw=arwd/g13_owner       +|                   | 
        |         |       | g13_ro=r/g13_owner           |                   | 
(1 row)
```

When restoring one table, also look for its indexes, triggers, policies, comments and foreign keys in the list (`grep` the table name), and for objects that `CASCADE` dropped with it (views, foreign keys from other tables). `pg_restore -t table` is a shortcut but restores only the table definition and data, not indexes or ACLs. Any rows written to the table after the dump are lost; combine with PITR (section 15) when that matters.

### 14.4 Full restore into a new database, and verifying it

```text
$ createdb -U postgres g13_restore
$ time pg_restore -U postgres -d g13_restore -j 4 --exit-on-error /tmp/g13bk/g13.dump && echo "restore ok"
real	0m 0.91s
user	0m 0.02s
sys	0m 0.01s
restore ok
```

`-j 4` restores data and builds indexes in four parallel sessions (custom and directory formats). `--exit-on-error` stops at the first error instead of carrying on and reporting a count at the end. `--single-transaction` makes the restore all-or-nothing (incompatible with `-j`). Add `--no-owner --no-privileges` when the target cluster lacks the original roles.

A restore that has never been tested is not a backup. Check it with queries whose results you can compare:

```sql
-- in g13_restore
SELECT 'orders' AS t, count(*) FROM orders
UNION ALL SELECT 'order_items', count(*) FROM order_items
UNION ALL SELECT 'events', count(*) FROM events
UNION ALL SELECT 'app.documents', count(*) FROM app.documents;
SELECT sum(quantity * unit_price) AS revenue_checksum FROM order_items;
SELECT md5(string_agg(o::text, ',' ORDER BY order_id)) AS orders_fingerprint FROM orders o;
```

```text
       t       | count  
---------------+--------
 orders        |     18
 order_items   |     31
 events        | 100000
 app.documents |      7
(4 rows)

 revenue_checksum 
------------------
         11840.63
(1 row)

        orders_fingerprint        
----------------------------------
 8f3ff26a6fa0b5b399fb64af553c5e52
(1 row)
```

The same fingerprint query on the source database returned `8f3ff26a6fa0b5b399fb64af553c5e52`: identical rows. Automate this: restore the latest backup nightly into a scratch server, run row counts and checksums, run the application's smoke tests, and alert on failure. Measure how long the restore takes; that is your real recovery time.

### 14.5 Dumping a table protected by RLS

`pg_dump` sets `row_security = off`, so a role that is subject to policies gets an error instead of a silently partial dump:

```text
$ pg_dump -U g13_web -d g13 -t app.documents --data-only -f docs.sql
pg_dump: error: query failed: ERROR:  query would be affected by row-level security policy for table "documents"
pg_dump: detail: Query was: COPY app.documents (doc_id, tenant_id, title, classification) TO stdout;

$ PGOPTIONS="-c app.tenant_id=1" pg_dump -U g13_web -d g13 -t app.documents --data-only --enable-row-security -f docs.sql
$ grep -A4 "^COPY" docs.sql
COPY app.documents (doc_id, tenant_id, title, classification) FROM stdin;
1	1	Acme price list	public
2	1	Acme roadmap	internal
\.
```

`--enable-row-security` deliberately dumps only what the policies allow (here tenant 1 without its secret document), useful for per-tenant exports. Full backups must run as a superuser or a `BYPASSRLS` role. (A first attempt as `g13_analyst` failed earlier with `failed to get data for sequence "documents_doc_id_seq"`: dumping a table also needs `SELECT` on its sequences, which `g13_ro` does not have.)

### 14.6 pg_dumpall and globals

`pg_dumpall` dumps every database as one plain script, including roles and tablespaces. In practice it is used for the globals only, next to per-database `pg_dump -Fc` files:

```text
$ pg_dumpall -U postgres --globals-only | grep -E "g13_(owner|migrator|rw|web)\b" | head -12
CREATE ROLE g13_migrator;
ALTER ROLE g13_migrator WITH NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB LOGIN NOREPLICATION NOBYPASSRLS PASSWORD 'SCRAM-SHA-256$4096:VB4Uf7GgMzjCTmISVXXz3g==$VAKW+N8OiPW0IC104DAfUlrJDKj6gmodB5SrBQ6ZO88=:/FDb+6QOzUpU0qmLDivqCPj9JrDvvzvy4On2ie5USMY=';
CREATE ROLE g13_owner;
ALTER ROLE g13_owner WITH NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB NOLOGIN NOREPLICATION NOBYPASSRLS;
CREATE ROLE g13_rw;
ALTER ROLE g13_rw WITH NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB NOLOGIN NOREPLICATION NOBYPASSRLS;
CREATE ROLE g13_web;
ALTER ROLE g13_web WITH NOSUPERUSER INHERIT NOCREATEROLE NOCREATEDB LOGIN NOREPLICATION NOBYPASSRLS PASSWORD 'SCRAM-SHA-256$4096:3ox3EEL6kMacpgZTIcJtrw==$qKojnnXxrqKyEHYx80mW0+12Jx8nn6idlVzCKeYh1gY=:tSAVWeR8ZwhuHKBhukn1CG4Hge+sWwY4gSzkHlX1WnM=';
-- User Config "g13_migrator"
ALTER ROLE g13_migrator SET role TO 'g13_owner';
GRANT g13_owner TO g13_migrator WITH INHERIT TRUE GRANTED BY postgres;
GRANT g13_rw TO g13_web WITH INHERIT TRUE GRANTED BY postgres;
```

The password verifiers are included (store the file as a secret); `--no-role-passwords` leaves them out. A complete logical backup of a cluster is therefore `pg_dumpall --globals-only` + `pg_dump -Fc` per database. Restore order: globals with `psql`, then `createdb` and `pg_restore` per database.

A data-only dump of a table with a self-referencing foreign key gets a warning, because rows might load in an order that violates the constraint:

```text
$ pg_dump -U postgres -d g13 -t categories --data-only --column-inserts | grep -E "^INSERT" | head -3
pg_dump: warning: there are circular foreign-key constraints on this table:
pg_dump: detail: categories
pg_dump: hint: You might not be able to restore the dump without using --disable-triggers or temporarily dropping the constraints.
pg_dump: hint: Consider using a full dump instead of a --data-only dump to avoid this problem.
INSERT INTO public.categories (category_id, name, parent_id) VALUES (1, 'Electronics', NULL);
INSERT INTO public.categories (category_id, name, parent_id) VALUES (2, 'Computers', 1);
INSERT INTO public.categories (category_id, name, parent_id) VALUES (3, 'Laptops', 2);
```

### 14.7 mysqldump

For InnoDB, `--single-transaction` gives a consistent snapshot without locking tables (the equivalent of `pg_dump`'s snapshot). Without it, `mysqldump` locks each table while dumping it and different tables come from different moments. Routines, triggers and events need explicit flags.

```text
$ mysqldump -uroot --single-transaction --routines --triggers --events --set-gtid-purged=OFF g13 > /tmp/g13.sql
$ grep -E "^-- (MySQL dump|Server version|Host)|^CREATE TABLE|^INSERT INTO .customers. " /tmp/g13.sql | cut -c1-90
-- MySQL dump 10.13  Distrib 8.4.13, for Linux (x86_64)
-- Host: localhost    Database: g13
-- Server version	8.4.13
CREATE TABLE `categories` (
CREATE TABLE `customers` (
INSERT INTO `customers` VALUES (1,'Alice Martin','alice@example.com','FR','Paris','2025-01
CREATE TABLE `employees` (
CREATE TABLE `order_items` (
CREATE TABLE `orders` (
CREATE TABLE `products` (

$ mysql -uroot -e "DROP DATABASE IF EXISTS g13_restore; CREATE DATABASE g13_restore"
$ mysql -uroot g13_restore < /tmp/g13.sql && echo restored
restored
```

```sql
-- MySQL 8.4
CHECKSUM TABLE g13.orders, g13_restore.orders;
SELECT (SELECT COUNT(*) FROM g13.order_items) AS src, (SELECT COUNT(*) FROM g13_restore.order_items) AS restored;
```

MySQL 8.4:

```text
+--------------------+------------+
| Table              | Checksum   |
+--------------------+------------+
| g13.orders         | 2682072556 |
| g13_restore.orders | 2682072556 |
+--------------------+------------+
+------+----------+
| src  | restored |
+------+----------+
|   31 |       31 |
+------+----------+
```

Dumping without a database name argument in the file (`mysqldump db`) lets you restore under another name; `--databases db` adds `CREATE DATABASE`/`USE` lines. `--set-gtid-purged=OFF` omits the GTID statement that would otherwise fail on a server with its own GTID history. For large MySQL databases, MySQL Shell's `util.dumpInstance()` / `util.loadDump()` dump and load in parallel. MariaDB's tools are `mariadb-dump` (same options) and, for physical backups, `mariadb-backup`; for MySQL, Percona XtraBackup, MySQL Enterprise Backup or the clone plugin.

### 14.8 SQLite backups

Never copy a SQLite file with `cp` while a program may be writing it: you can copy a half-written page or miss the `-wal` file. Use the online backup API (the CLI's `.backup`) or `VACUUM INTO`, both of which read a consistent snapshot:

```sql
-- sqlite3 shop.db
.backup backup1.db
VACUUM INTO 'snap.db';
```

```text
$ ls -l shop.db backup1.db snap.db
-rw-r--r--. 1 pietro pietro 57344 Dec 13 22:48 backup1.db
-rw-r--r--. 1 pietro pietro 57344 Dec 13 22:48 shop.db
-rw-r--r--. 1 pietro pietro 57344 Dec 13 22:48 snap.db
$ sqlite3 -box snap.db "SELECT count(*) AS orders FROM orders; PRAGMA journal_mode;"
```

```text
╭────────╮
│ orders │
╞════════╡
│     18 │
╰────────╯
╭──────────────╮
│ journal_mode │
╞══════════════╡
│ delete       │
╰──────────────╯
```

`.backup` copies pages as they are; `VACUUM INTO` writes a fresh, defragmented copy (and, as shown, in rollback-journal mode even though the source was in WAL mode). `.dump` produces a SQL script, the most portable form:

```text
$ sqlite3 shop.db ".dump categories" | head -8
PRAGMA foreign_keys=OFF;
BEGIN TRANSACTION;
CREATE TABLE categories (
    category_id  INTEGER PRIMARY KEY,
    name         TEXT NOT NULL UNIQUE,
    parent_id    INTEGER REFERENCES categories (category_id)
) STRICT;
INSERT INTO categories VALUES(1,'Electronics',NULL);
```

For continuous SQLite backups, Litestream streams WAL changes to object storage.

---

## 15. Physical backups, WAL archiving and point-in-time recovery

### 15.1 Concepts

PostgreSQL writes every change to the **write-ahead log** (WAL, 16 MB segment files in `pg_wal/`) before changing data files. A physical backup is a copy of the data directory taken while the server runs (so the files are inconsistent) plus the WAL generated during the copy, which makes them consistent on restore. If you also keep **every WAL segment** after the backup (WAL archiving), you can replay forward to any moment: **point-in-time recovery (PITR)**.

| | Logical (`pg_dump`) | Physical (`pg_basebackup` + WAL) |
|---|---|---|
| Granularity | object, schema, database | whole cluster |
| Restore to | any moment the dump was taken | any moment covered by the archive |
| Cross-version / architecture | yes | no (same major version, same platform) |
| Restore speed on 1 TB | hours (rebuilds indexes) | copy speed + WAL replay |
| Detects corruption | yes (reads every row) | no; copies corrupt pages faithfully (enable data checksums, run `pg_amcheck`) |

The demos below ran on a scratch cluster created inside the container with `initdb` and these settings appended to its `postgresql.conf` (`archive_mode` needs a restart, which was not possible on the shared main server):

```text
port = 5433
listen_addresses = ''
unix_socket_directories = '/tmp/g13pg'
shared_buffers = 32MB
max_connections = 20
wal_level = logical
archive_mode = on
archive_command = 'cp %p /tmp/g13pg/archive/%f'
summarize_wal = on
```

`archive_command` runs for each completed WAL segment; it must return success only once the file is safely stored, and it must never overwrite an existing file. `cp` is fine for a demo; in production use a tool that does this correctly and ships off-site: **pgBackRest**, **Barman** or **WAL-G**, or `archive_library` modules. They also manage retention, compression, encryption, parallelism and restore.

### 15.2 pg_basebackup and verification

```text
$ pg_basebackup -D /tmp/g13pg/base_full -c fast -P -v
pg_basebackup: initiating base backup, waiting for checkpoint to complete
pg_basebackup: checkpoint completed
pg_basebackup: write-ahead log start point: 0/02000028 on timeline 1
pg_basebackup: starting background WAL receiver
pg_basebackup: created temporary replication slot "pg_basebackup_17698"
   66/32022 kB (0%), 0/1 tablespace (/tmp/g13pg/base_full/global/2967   )
32032/32032 kB (100%), 0/1 tablespace (...13pg/base_full/global/pg_control)
32032/32032 kB (100%), 1/1 tablespace
pg_basebackup: write-ahead log end point: 0/02000128
pg_basebackup: waiting for background process to finish streaming ...
pg_basebackup: syncing data to disk ...
pg_basebackup: renaming backup_manifest.tmp to backup_manifest
pg_basebackup: base backup completed

$ pg_verifybackup /tmp/g13pg/base_full
backup successfully verified

$ cat /tmp/g13pg/base_full/backup_label
START WAL LOCATION: 0/02000028 (file 000000010000000000000002)
CHECKPOINT LOCATION: 0/02000080
BACKUP METHOD: streamed
BACKUP FROM: primary
START TIME: 2026-12-13 21:48:56 UTC
LABEL: pg_basebackup base backup
START TIMELINE: 1
```

`-c fast` requests an immediate checkpoint instead of waiting for a spread one. `-X stream` (the default) streams the WAL needed for consistency into the backup, so the backup is self-contained even without an archive. `backup_manifest` lists every file with a checksum; `pg_verifybackup` checks the backup against it. `-Ft -z` writes compressed tar files instead of a directory. `pg_basebackup` needs a role with `REPLICATION` and a `replication` line in `pg_hba.conf`.

The archiver's status:

```sql
SELECT * FROM pg_stat_archiver;   -- \x expanded display
```

```text
-[ RECORD 1 ]------+-----------------------------------------
archived_count     | 3
last_archived_wal  | 000000010000000000000002.00000028.backup
last_archived_time | 2026-12-13 21:48:56.311663+00
failed_count       | 0
last_failed_wal    | 
last_failed_time   | 
stats_reset        | 2026-12-13 21:48:41.126766+00
```

Alert on `failed_count` increasing: if archiving fails, WAL accumulates in `pg_wal` until the disk fills and the server stops.

### 15.3 Incremental backups (PostgreSQL 17+)

With `summarize_wal = on` (reloadable), the server records which blocks each WAL range modified. `pg_basebackup --incremental` then copies only changed blocks since a previous backup, and `pg_combinebackup` reconstructs a full backup from the chain.

Some work after the full backup (in database `shop` of the scratch cluster):

```sql
INSERT INTO orders (customer_id, status, ordered_at) VALUES (10, 'pending', '2026-12-01 09:00+00') RETURNING order_id;
INSERT INTO order_items VALUES (19, 15, 2, 14.50);
```

```text
 order_id 
----------
       19
(1 row)

INSERT 0 1
INSERT 0 1
```

```text
$ pg_basebackup -D /tmp/g13pg/base_incr1 -c fast --incremental=/tmp/g13pg/base_full/backup_manifest
$ du -sh base_full base_incr1 base_incr1/base base_incr1/pg_wal base_full/base
46.9M	base_full
23.5M	base_incr1
6.9M	base_incr1/base
16.0M	base_incr1/pg_wal
30.1M	base_full/base
$ pg_combinebackup /tmp/g13pg/base_full /tmp/g13pg/base_incr1 -o /tmp/g13pg/combined && echo combined
combined
$ pg_verifybackup /tmp/g13pg/combined
backup successfully verified
```

The data part of the incremental is 6.9 MB against 30.1 MB (on a tiny cluster most files are small catalogs that change anyway; on a large database with a small daily change rate the saving is far bigger). The 16 MB `pg_wal` is the one WAL segment the backup needs for consistency. A chain is full + incr1 + incr2 ...; `pg_combinebackup` takes them oldest first. Lose any link and the later ones are useless, so verify and retain chains as a unit.

### 15.4 Point-in-time recovery

More changes, a named restore point, then the "mistake":

```sql
UPDATE products SET price = price * 1.10 WHERE category_id = 8;
SELECT pg_create_restore_point('before_cleanup');
SELECT now() AS wall_clock_before_mistake;
DELETE FROM order_items;
SELECT pg_switch_wal();
SELECT count(*) FROM order_items;
```

```text
UPDATE 3
 pg_create_restore_point 
-------------------------
 0/05000A70
(1 row)

   wall_clock_before_mistake   
-------------------------------
 2026-12-13 21:49:28.956858+00
(1 row)

DELETE 32
 pg_switch_wal 
---------------
 0/05001A88
(1 row)

 count 
-------
     0
(1 row)
```

`pg_switch_wal()` closes the current segment so it is archived now rather than when it fills up. The archive now holds:

```text
000000010000000000000001
000000010000000000000002
000000010000000000000002.00000028.backup
000000010000000000000003
000000010000000000000004
000000010000000000000004.00000028.backup
000000010000000000000005
```

To recover: copy the (combined) base backup to a new data directory, tell it where WAL comes from and where to stop, create `recovery.signal`, and start it:

```text
$ cp -a combined pitr
$ cat >> pitr/postgresql.conf <<EOF
port = 5434
archive_mode = off
restore_command = 'cp /tmp/g13pg/archive/%f %p'
recovery_target_name = 'before_cleanup'
recovery_target_action = 'promote'
EOF
$ touch pitr/recovery.signal
$ pg_ctl -D /tmp/g13pg/pitr -l /tmp/g13pg/pitr.log -w start
```

An excerpt of the log (timestamps and PIDs stripped, checkpoint lines omitted):

```text
LOG:  restored log file "000000010000000000000004" from archive
LOG:  starting point-in-time recovery to "before_cleanup"
LOG:  restored log file "000000010000000000000005" from archive
LOG:  consistent recovery state reached at 0/04000128
LOG:  database system is ready to accept read-only connections
LOG:  recovery stopping at restore point "before_cleanup", time 2026-12-13 21:49:28.956727+00
LOG:  redo done at 0/05000A08 system usage: CPU: user: 0.00 s, system: 0.00 s, elapsed: 0.03 s
cp: can't stat '/tmp/g13pg/archive/00000002.history': No such file or directory
LOG:  selected new timeline ID: 2
cp: can't stat '/tmp/g13pg/archive/00000001.history': No such file or directory
LOG:  archive recovery complete
LOG:  database system is ready to accept connections
```

```sql
-- connected to the recovered instance on port 5434
SELECT count(*) AS order_items FROM order_items;
SELECT order_id, status FROM orders WHERE order_id = 19;
SELECT sku, price FROM products WHERE category_id = 8 ORDER BY sku;
SELECT pg_is_in_recovery(), timeline_id FROM pg_control_checkpoint();
```

```text
 order_items 
-------------
          32
(1 row)

 order_id | status  
----------+---------
       19 | pending
(1 row)

   sku   | price 
---------+-------
 BOK-001 | 43.99
 BOK-002 | 60.49
 BOK-003 | 15.95
(3 rows)

 pg_is_in_recovery | timeline_id 
-------------------+-------------
 f                 |           2
(1 row)
```

Everything up to the restore point is there: the order added after the full backup (from the incremental), the 10% book price rise (replayed from archived WAL), and all 32 order items. (The very first `pg_is_in_recovery()` query, run while promotion was still finishing, returned `t`; a second later the server was promoted and on timeline 2, as shown.)

Points to understand:

- **Recovery targets**: `recovery_target_time = '2026-12-13 21:49:28+00'`, `recovery_target_name` (restore point), `recovery_target_lsn`, `recovery_target_xid`, or `recovery_target = 'immediate'` (stop as soon as consistent). `recovery_target_inclusive` decides whether the target transaction itself is replayed. Restore points are the most precise; times are what you usually have ("just before 09:42").
- **`recovery_target_action`**: `pause` (default: stop read-only so you can inspect, then `SELECT pg_wal_replay_resume()` to promote), `promote`, or `shutdown`.
- **Timelines**: after recovery the server starts timeline 2, so its new WAL cannot be confused with the original history in the same archive. The `cp: can't stat ... .history` lines are normal: the server probes the archive for timeline history files. The recovered server was given `archive_mode = off` here so that it would not write into the original archive; in production a recovered server usually gets its own archive location.
- **Typical recovery for "someone deleted rows"**: restore to a separate instance, as here, and copy the missing rows back into production (`pg_dump -t` from the recovered instance, or `postgres_fdw`), instead of rewinding the whole production cluster and losing everything written since.

### 15.5 Backup strategy checklist

- A base backup schedule (for example weekly full, daily incremental) plus continuous WAL archiving gives PITR to any second within retention.
- Keep backups **off the database host**, ideally in another region and with immutability (object-lock) against ransomware and mistakes.
- Define **RPO** (how much data you may lose: archive frequency, `archive_timeout` for idle systems, or synchronous replication for zero) and **RTO** (how long recovery may take: measured by actual restore tests).
- Test restores regularly and automatically (section 14.4); verify with `pg_verifybackup` and `pg_amcheck`.
- Back up configuration (`postgresql.conf`, `pg_hba.conf`, certificates) and globals too; they are not all inside a logical dump.
- Enable data checksums (`initdb --data-checksums`, the default since PostgreSQL 18) so corruption is detected rather than replicated and backed up silently.

---
## 16. Replication and high availability

### 16.1 Physical versus logical replication

| | Physical (streaming) replication | Logical replication |
|---|---|---|
| Ships | WAL records (byte-level page changes) | decoded row changes (INSERT/UPDATE/DELETE per table) |
| Scope | the whole cluster | chosen tables (a publication), optionally filtered rows and columns |
| Replica | byte-identical, read-only (hot standby) | an independent, writable database |
| Versions | same major version and platform | can differ (upgrades, migrations) |
| DDL, sequences, large objects | replicated | DDL not replicated; sequences only via `FOR ALL SEQUENCES` (PG19); large objects not |
| `wal_level` | `replica` | `logical` (on PG19 also raised automatically, see 16.4) |
| Typical use | HA failover, read scaling, physical backups | upgrades, consolidation, partial copies, CDC |

### 16.2 A streaming standby

On the scratch cluster, `pg_basebackup -R` writes the connection settings and the `standby.signal` file; `-C -S standby1` creates a physical **replication slot** for it:

```text
$ pg_basebackup -D /tmp/g13pg/standby -c fast -R -C -S standby1
$ cat standby/postgresql.auto.conf
# Do not edit this file manually!
# It will be overwritten by the ALTER SYSTEM command.
primary_conninfo = 'user=postgres passfile=''/var/lib/postgresql/.pgpass'' channel_binding=prefer host=''/tmp/g13pg'' port=5433 sslmode=prefer sslnegotiation=postgres sslcompression=0 sslcertmode=allow sslsni=1 ssl_min_protocol_version=TLSv1.2 gssencmode=prefer krbsrvname=postgres gssdelegation=0 target_session_attrs=any load_balance_hosts=disable'
primary_slot_name = 'standby1'
$ ls standby/standby.signal
standby/standby.signal
$ echo "port = 5435" >> standby/postgresql.conf
$ echo "archive_mode = off" >> standby/postgresql.conf
$ pg_ctl -D /tmp/g13pg/standby -l /tmp/g13pg/standby.log -w start
```

On the primary:

```sql
SELECT application_name, state, sync_state, sent_lsn, replay_lsn,
       pg_wal_lsn_diff(sent_lsn, replay_lsn) AS replay_lag_bytes
FROM pg_stat_replication;
INSERT INTO order_items SELECT 1, 4, 1, 29.90;
SELECT pg_current_wal_lsn();
```

```text
 application_name |   state   | sync_state |  sent_lsn  | replay_lsn | replay_lag_bytes 
------------------+-----------+------------+------------+------------+------------------
 walreceiver      | streaming | async      | 0/08000000 | 0/08000000 |                0
(1 row)

INSERT 0 1
 pg_current_wal_lsn 
--------------------
 0/08001BE8
(1 row)
```

On the standby, a moment later:

```sql
SELECT pg_is_in_recovery(), pg_last_wal_replay_lsn();
SELECT count(*) FROM order_items;
DELETE FROM order_items;
SELECT status, sender_host, slot_name FROM pg_stat_wal_receiver;
```

```text
 pg_is_in_recovery | pg_last_wal_replay_lsn 
-------------------+------------------------
 t                 | 0/08001BE8
(1 row)

 count 
-------
     1
(1 row)

ERROR:  cannot execute DELETE in a read-only transaction
  status   | sender_host | slot_name 
-----------+-------------+-----------
 streaming | /tmp/g13pg  | standby1
(1 row)
```

(The primary still carried the accidental `DELETE` of section 15.4, which was only undone on the separate PITR copy, so it had one order item: the one just inserted.) The standby replayed up to exactly the primary's LSN.

Replication is **asynchronous** by default: a commit returns before the standby has the WAL, so a failover can lose the last few transactions. `synchronous_standby_names` (for example `'FIRST 1 (standby_a, standby_b)'` or `'ANY 1 (...)'`) plus `synchronous_commit` (`remote_write`, `on`, `remote_apply`) trade commit latency for zero data loss. Lag columns in `pg_stat_replication` (`write_lag`, `flush_lag`, `replay_lag`) are what to monitor.

### 16.3 Replication slots and their risk

A slot makes the primary keep WAL until the consumer has confirmed it. That guarantees the standby can always catch up, but a **dead consumer makes WAL pile up forever**. The standby was stopped and some WAL generated:

```sql
SELECT slot_name, slot_type, active, wal_status,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained
FROM pg_replication_slots;
CREATE TABLE wal_filler AS SELECT g, repeat('x', 500) AS pad FROM generate_series(1, 200000) g;
CHECKPOINT;
SELECT slot_name, active, wal_status,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained
FROM pg_replication_slots;
SELECT pg_size_pretty(sum(size)) AS pg_wal_size FROM pg_ls_waldir();
SHOW max_slot_wal_keep_size;
SELECT pg_drop_replication_slot('standby1');
```

```text
 slot_name | slot_type | active | wal_status | retained 
-----------+-----------+--------+------------+----------
 standby1  | physical  | f      | reserved   | 0 bytes
(1 row)

SELECT 200000
CHECKPOINT
 slot_name | active | wal_status | retained 
-----------+--------+------------+----------
 standby1  | f      | reserved   | 109 MB
(1 row)

 pg_wal_size 
-------------
 176 MB
(1 row)

 max_slot_wal_keep_size 
------------------------
 -1
(1 row)

 pg_drop_replication_slot 
--------------------------
 
(1 row)
```

With `max_slot_wal_keep_size = -1` (the default) there is no limit: an abandoned slot fills the disk and takes the primary down. Set `max_slot_wal_keep_size` (the slot becomes `wal_status = lost` instead), consider `idle_replication_slot_timeout` (PG18+), alert on `active = f` and on retained WAL, and drop slots for consumers that are gone. Logical slots also hold back `catalog_xmin`, which blocks VACUUM of system catalogs.

### 16.4 Logical replication: publications and subscriptions

Same scratch cluster, two databases: `shop` publishes, `shop_sub` subscribes. The subscriber needs the table definitions first (DDL is not replicated):

```text
$ createdb shop_sub
$ pg_dump -d shop --schema-only -t categories -t products | psql -X -q -d shop_sub
```

```sql
-- in shop (publisher)
CREATE PUBLICATION shop_catalog FOR TABLE categories, products;
SELECT pubname, schemaname, tablename FROM pg_publication_tables;
SELECT * FROM pg_create_logical_replication_slot('catalog_sub', 'pgoutput');
```

```text
CREATE PUBLICATION
   pubname    | schemaname | tablename  
--------------+------------+------------
 shop_catalog | public     | categories
 shop_catalog | public     | products
(2 rows)

  slot_name  |    lsn     
-------------+------------
 catalog_sub | 0/0F155898
(1 row)
```

```sql
-- in shop_sub (subscriber)
CREATE SUBSCRIPTION catalog_sub
    CONNECTION 'host=/tmp/g13pg port=5433 dbname=shop user=postgres'
    PUBLICATION shop_catalog
    WITH (create_slot = false, slot_name = 'catalog_sub');
SELECT count(*) AS products FROM products;
SELECT s.subname, r.srrelid::regclass AS rel, r.srsubstate
FROM pg_subscription_rel r JOIN pg_subscription s ON s.oid = r.srsubid ORDER BY 2;
```

```text
CREATE SUBSCRIPTION
 products 
----------
       15
(1 row)

   subname   |    rel     | srsubstate 
-------------+------------+------------
 catalog_sub | categories | r
 catalog_sub | products   | r
(2 rows)
```

Normally `CREATE SUBSCRIPTION` creates the slot on the publisher itself. When publisher and subscriber are databases of the **same cluster**, that call would wait forever for its own transaction to finish, so the slot is created separately and the subscription uses `create_slot = false`. The initial copy ran automatically (`copy_data = true` by default); state `r` means "ready", streaming changes.

Changes on the publisher:

```sql
-- in shop
UPDATE products SET price = 1199.00 WHERE sku = 'LAP-001';
INSERT INTO categories VALUES (9, 'Garden', NULL);
DELETE FROM products WHERE sku = 'BOK-003';
```

```sql
-- in shop_sub
SELECT sku, price FROM products WHERE sku IN ('LAP-001', 'BOK-003');
SELECT * FROM categories WHERE category_id = 9;
SELECT subname, worker_type, received_lsn, latest_end_lsn FROM pg_stat_subscription;
```

```text
   sku   |  price  
---------+---------
 LAP-001 | 1199.00
(1 row)

 category_id |  name  | parent_id 
-------------+--------+-----------
           9 | Garden |          
(1 row)

   subname   | worker_type | received_lsn | latest_end_lsn 
-------------+-------------+--------------+----------------
 catalog_sub | apply       | 0/0F1AC9C8   | 0/0F1AC9C8
(1 row)
```

(`parent_id` shows blank because this psql session used the default null display.) On the publisher the slot is now active:

```sql
SELECT slot_name, plugin, slot_type, database, active, confirmed_flush_lsn FROM pg_replication_slots;
```

```text
  slot_name  |  plugin  | slot_type | database | active | confirmed_flush_lsn 
-------------+----------+-----------+----------+--------+---------------------
 catalog_sub | pgoutput | logical   | shop     | t      | 0/0F1AC9C8
(1 row)
```

**DDL is not replicated**, and a schema mismatch stops the apply worker:

```sql
-- in shop
ALTER TABLE products ADD COLUMN weight_kg numeric(6,2);
INSERT INTO products (sku, name, category_id, price, weight_kg) VALUES ('GAR-001', 'Hose 25m', 9, 34.00, 2.10);
```

The row does not arrive (`SELECT count(*) FROM products WHERE sku = 'GAR-001'` in `shop_sub` returned 0) and the log repeats:

```text
ERROR:  logical replication target relation "public.products" is missing replicated column: "weight_kg"
```

Fix the subscriber's schema and the worker retries and catches up on its own:

```sql
-- in shop_sub
ALTER TABLE products ADD COLUMN weight_kg numeric(6,2);
SELECT sku, name, weight_kg FROM products WHERE sku = 'GAR-001';
SELECT subname, apply_error_count FROM pg_stat_subscription_stats;
```

```text
   sku   |   name   | weight_kg 
---------+----------+-----------
 GAR-001 | Hose 25m |      2.10
(1 row)

   subname   | apply_error_count 
-------------+-------------------
 catalog_sub |                 2
(1 row)
```

The rule: apply additive DDL to subscribers first, then publishers; destructive DDL the other way round.

**Sequences** (PostgreSQL 19). Sequence values are not part of the row stream, which used to make logical-replication cutovers need a manual `setval` step. PostgreSQL 19 can publish them:

```sql
-- in shop
CREATE PUBLICATION all_seqs FOR ALL SEQUENCES;
\dRp
```

```text
                                                     List of publications
     Name     |  Owner   | All tables | All sequences | Inserts | Updates | Deletes | Truncates | Generated columns | Via root 
--------------+----------+------------+---------------+---------+---------+---------+-----------+-------------------+----------
 all_seqs     | postgres | f          | t             | t       | t       | t       | t         | none              | f
 shop_catalog | postgres | f          | f             | t       | t       | t       | t         | none              | f
(2 rows)
```

Adding it to the subscription first failed with `ERROR:  relation "public.customers_customer_id_seq" does not exist`: every published sequence must exist on the subscriber. After creating the two missing sequences there (plain `CREATE SEQUENCE`, so `bigint` rather than the publisher's `integer`):

```sql
-- in shop_sub
ALTER SUBSCRIPTION catalog_sub ADD PUBLICATION all_seqs;
SELECT sequencename, last_value FROM pg_sequences ORDER BY 1;
```

```text
       sequencename        | last_value 
---------------------------+------------
 customers_customer_id_seq |           
 orders_order_id_seq       |           
 products_product_id_seq   |         16
(3 rows)
```

`products_product_id_seq` was synchronised to the publisher's value 16; the two hand-made sequences were rejected, and the log said why:

```text
WARNING:  mismatched or renamed sequences on subscriber ("public.customers_customer_id_seq", "public.orders_order_id_seq")
ERROR:  logical replication sequence synchronization failed for subscription "catalog_sub"
```

Sequence values are copied when the subscription synchronises, not continuously; run `ALTER SUBSCRIPTION ... REFRESH SEQUENCES` just before a cutover.

Other logical replication features worth knowing: row filters (`FOR TABLE orders WHERE (status <> 'cancelled')`; for `UPDATE`/`DELETE` the filter columns must be in the replica identity), column lists (`FOR TABLE customers (customer_id, name, country)`), `FOR TABLES IN SCHEMA s`, `REPLICA IDENTITY` (tables without a primary key need `REPLICA IDENTITY FULL` or a unique index to replicate `UPDATE`/`DELETE`), conflict statistics (`confl_*` columns in `pg_stat_subscription_stats`), and `pg_createsubscriber`, which converts a physical standby into a logical subscriber without the initial copy.

### 16.5 PostgreSQL 19 raises wal_level on demand

The main server of this guide runs with `wal_level = replica`, a restart-only setting. Creating a logical slot still worked:

```sql
SHOW wal_level;
CREATE PUBLICATION g13_pub FOR TABLE products;
SELECT pg_create_logical_replication_slot('g13_slot', 'pgoutput');
SELECT name, setting, context, short_desc FROM pg_settings WHERE name LIKE '%wal_level%';
SELECT pg_drop_replication_slot('g13_slot');
DROP PUBLICATION g13_pub;
```

```text
 wal_level 
-----------
 replica
(1 row)

CREATE PUBLICATION
 pg_create_logical_replication_slot 
------------------------------------
 (g13_slot,1/3C9711C0)
(1 row)

        name         | setting |  context   |                    short_desc                     
---------------------+---------+------------+---------------------------------------------------
 effective_wal_level | logical | internal   | Shows effective WAL level.
 wal_level           | replica | postmaster | Sets the level of information written to the WAL.
(2 rows)
```

PostgreSQL 19 raises the effective WAL level to `logical` while a logical slot exists and lowers it again when the last one is dropped (`SHOW effective_wal_level` returned `replica` again shortly after the drop). On older versions, `wal_level = logical` must be set and the server restarted before logical replication can start.

### 16.6 High availability

Replication provides copies; **high availability** is the machinery that decides when the primary is dead and promotes a standby without creating two primaries ("split brain").

- **Failover** is promoting a standby (`pg_ctl promote` or `SELECT pg_promote()`) and redirecting clients. Clients find the current primary via a virtual IP, DNS, a proxy (HAProxy, PgBouncer), or libpq multi-host strings: `host=db1,db2,db3 target_session_attrs=read-write`.
- **Patroni** is the most widely used PostgreSQL HA manager: it runs beside each server, keeps the cluster state and a leader lock in a distributed store (etcd, Consul, ZooKeeper or Kubernetes), promotes a standby when the leader lock expires, and fences the old primary. Alternatives: repmgr, pg_auto_failover, CloudNativePG and other Kubernetes operators, and managed services (RDS Multi-AZ, Aurora, Cloud SQL HA, Azure Flexible Server).
- **The old primary** must not come back as a primary. `pg_rewind` rewinds it to the point where timelines diverged so it can rejoin as a standby without a full re-clone.
- **Logical replication failover** (PG17+): logical slots can be synchronised to standbys (`failover = true` on the subscription, `sync_replication_slots = on` on the standby) so subscribers survive a primary failover.
- **Async failover loses the tail** of transactions not yet replicated; synchronous replication to at least one standby avoids it at the cost of commit latency.
- MySQL's equivalents: source/replica binlog replication (GTID-based), Group Replication / InnoDB Cluster with MySQL Router; MariaDB: replication plus Galera Cluster and MaxScale.

---

## 17. Major version upgrades

Minor releases (19.0 to 19.1) only replace binaries: same data format, restart and done; apply them promptly, they contain security and data-corruption fixes. **Major** versions change the on-disk catalog format, so one of three methods is needed:

| Method | Downtime | Notes |
|---|---|---|
| `pg_dump` / `pg_restore` | full dump + restore time | simplest, works across any versions and platforms; slow for large databases |
| `pg_upgrade` | minutes (`--link`, `--clone`, `--swap`) | rewrites catalogs, reuses data files; same platform |
| Logical replication | seconds (the cutover) | new-version cluster subscribes to the old, then you switch clients; DDL freeze during the migration, sequences need syncing, large objects are not replicated |

### 17.1 pg_upgrade

Only PostgreSQL 19 binaries exist in this container, so the demonstration upgrades a 19 cluster into a freshly initialised 19 cluster. The steps and checks are the ones a real 18-to-19 upgrade performs; with two versions you pass the old version's `bin` directory as `-b`. The old (scratch) cluster was stopped first, and a new one created with `initdb`:

```text
$ pg_upgrade --check -b /usr/local/bin -B /usr/local/bin -d /tmp/g13pg/primary -D /tmp/g13pg/newcluster -s /tmp/g13pg -p 5436 -P 5437
Performing Consistency Checks
-----------------------------
Checking cluster versions                                     ok
Checking database connection settings                         ok
Checking for unsupported encodings                            ok
Checking database user is the install user                    ok
Checking for prepared transactions                            ok
Checking oldestXID and oldestMultiXid consistency             ok
Checking for contrib/isn with bigint-passing mismatch         ok
Checking logical replication slots                            ok
Checking subscription state                                   ok
Checking data type usage                                      ok
Checking for objects affected by Unicode update               ok
Checking for presence of required libraries                   ok
Checking database user is the install user                    ok
Checking for prepared transactions                            ok
Checking new cluster tablespace directories                   ok
Checking new cluster replication slots                        ok
Checking new cluster configuration for subscriptions          ok

*Clusters are compatible*
```

Then the real run with `--link` (hard links instead of copying data files):

```text
$ pg_upgrade --link -b /usr/local/bin -B /usr/local/bin -d /tmp/g13pg/primary -D /tmp/g13pg/newcluster -s /tmp/g13pg -p 5436 -P 5437
...
Performing Upgrade
------------------
Setting locale and encoding for new cluster                   ok
Analyzing all rows in the new cluster                         ok
Freezing all rows in the new cluster                          ok
Deleting files from new pg_xact                               ok
Copying old pg_xact to new server                             ok
Setting oldest XID for new cluster                            ok
Setting next transaction ID and epoch for new cluster         ok
Deleting files from new pg_multixact/offsets                  ok
Copying old pg_multixact/offsets to new server                ok
Deleting files from new pg_multixact/members                  ok
Copying old pg_multixact/members to new server                ok
Setting next multixact ID and offset for new cluster          ok
Resetting WAL archives                                        ok
Setting frozenxid and minmxid counters in new cluster         ok
Restoring global objects in the new cluster                   ok
Restoring database schemas in the new cluster                 ok
Adding ".old" suffix to old "global/pg_control"               ok

If you want to start the old cluster, you will need to remove
the ".old" suffix from "/tmp/g13pg/primary/global/pg_control.old".
Because "link" mode was used, the old cluster cannot be safely
started once the new cluster has been started.
Linking user relation files                                   ok
Setting next OID for new cluster                              ok
Restoring logical replication slots in the new cluster        ok
Sync data directory to disk                                   ok
Creating script to delete old cluster                         ok
Checking for extension updates                                ok

Upgrade Complete
----------------
Some statistics are not transferred by pg_upgrade.
Once you start the new server, consider running these two commands:
    /usr/local/bin/vacuumdb --all --analyze-in-stages --missing-stats-only
    /usr/local/bin/vacuumdb --all --analyze-only
Running this script will delete the old cluster's data files:
    ./delete_old_cluster.sh
```

After copying the port and socket settings into the new cluster's `postgresql.conf` and starting it:

```sql
SELECT count(*) FROM orders;
SELECT slot_name, slot_type FROM pg_replication_slots;
```

```text
 count 
-------
    19
(1 row)

  slot_name  | slot_type 
-------------+-----------
 catalog_sub | logical
(1 row)
```

The data, and even the logical replication slot (carried over since PostgreSQL 17), arrived. Practical notes:

- Always run `--check` first, on a copy if possible; it catches missing extensions, `reg*` columns, incompatible encodings and so on.
- `--link` is fastest but the old cluster is unusable once the new one starts: have a backup. `--clone` (copy-on-write file systems) and `--copy-file-range` are fast and keep the old cluster intact; `--swap` (PG18+) moves directories.
- Configuration files are not migrated: port your `postgresql.conf` and `pg_hba.conf` settings by hand.
- Since PostgreSQL 18, optimizer statistics are transferred for most objects; run the suggested `vacuumdb --analyze-in-stages --missing-stats-only` for the rest before opening the database to heavy traffic.
- Update extensions afterwards (`ALTER EXTENSION ... UPDATE`, pg_upgrade writes a script if any need it), and upgrade standbys with the `rsync` procedure in the docs or by re-cloning them.

### 17.2 Upgrading with logical replication

1. Build the new-version cluster; copy roles (`pg_dumpall --globals-only`) and schema (`pg_dump --schema-only`).
2. Publish all tables on the old cluster (`CREATE PUBLICATION up FOR ALL TABLES`), subscribe from the new one, wait for every table in `pg_subscription_rel` to reach state `r`.
3. Freeze DDL. Watch lag until it is near zero.
4. Stop writes on the old cluster, wait for the subscriber to catch up, synchronise sequences (`ALTER SUBSCRIPTION ... REFRESH SEQUENCES` with a `FOR ALL SEQUENCES` publication on 19, or `setval` from a script on older versions).
5. Point applications at the new cluster; keep the old one for rollback (optionally replicate back the other way).

`pg_createsubscriber` shortens step 2 for large databases by starting from a physical standby instead of copying all data again.

---

## 18. Extensions and object sizes

### 18.1 Managing extensions

An extension packages SQL objects and often a shared library. It is installed per database with `CREATE EXTENSION`, versioned, upgraded with `ALTER EXTENSION ... UPDATE`, and dumped by `pg_dump` as a single `CREATE EXTENSION` line.

```sql
\dx
```

```text
                                                     List of installed extensions
        Name        | Version | Default version |   Schema   |                              Description                               
--------------------+---------+-----------------+------------+------------------------------------------------------------------------
 pg_stat_statements | 1.13    | 1.13            | public     | track planning and execution statistics of all SQL statements executed
 pgcrypto           | 1.4     | 1.4             | public     | cryptographic functions
 pgstattuple        | 1.5     | 1.5             | public     | show tuple-level statistics
 plpgsql            | 1.0     | 1.0             | pg_catalog | PL/pgSQL procedural language
(4 rows)
```

Who may install what: extensions marked **trusted** can be installed by any role with `CREATE` on the database; the rest need a superuser.

```sql
SELECT v.name, v.version, v.trusted, v.superuser
FROM pg_available_extension_versions v
JOIN pg_available_extensions a ON a.name = v.name AND a.default_version = v.version
WHERE v.name IN ('pgcrypto','citext','pg_trgm','pg_stat_statements','postgres_fdw','pgstattuple')
ORDER BY v.name;
```

```text
        name        | version | trusted | superuser 
--------------------+---------+---------+-----------
 citext             | 1.8     | t       | t
 pg_stat_statements | 1.13    | f       | t
 pg_trgm            | 1.6     | t       | t
 pgcrypto           | 1.4     | t       | t
 pgstattuple        | 1.5     | f       | t
 postgres_fdw       | 1.3     | f       | t
(6 rows)
```

```sql
SET ROLE g13_owner;
CREATE EXTENSION citext SCHEMA app;
RESET ROLE;
GRANT CREATE ON DATABASE g13 TO g13_owner;
SET ROLE g13_owner;
CREATE EXTENSION citext SCHEMA app;
CREATE EXTENSION postgres_fdw;
RESET ROLE;
```

```text
ERROR:  permission denied to create extension "citext"
HINT:  Must have CREATE privilege on current database to create this extension.
RESET
GRANT
SET
CREATE EXTENSION
ERROR:  permission denied to create extension "postgres_fdw"
HINT:  Must be superuser to create this extension.
RESET
```

```sql
SELECT e.extname, e.extversion, e.extowner::regrole AS owner, n.nspname AS schema
FROM pg_extension e JOIN pg_namespace n ON n.oid = e.extnamespace ORDER BY 1;
ALTER EXTENSION pgcrypto UPDATE;
DROP EXTENSION citext;
REVOKE CREATE ON DATABASE g13 FROM g13_owner;
```

```text
      extname       | extversion |   owner   |   schema   
--------------------+------------+-----------+------------
 citext             | 1.8        | g13_owner | app
 pg_stat_statements | 1.13       | postgres  | public
 pgcrypto           | 1.4        | postgres  | public
 pgstattuple        | 1.5        | postgres  | public
 plpgsql            | 1.0        | postgres  | pg_catalog
(5 rows)

NOTICE:  version "1.4" of extension "pgcrypto" is already installed
ALTER EXTENSION
DROP EXTENSION
REVOKE
```

Guidelines:

- Install extensions into a dedicated schema (`CREATE EXTENSION x SCHEMA extensions`) rather than `public`, and add it to `search_path` where needed.
- Extensions with a shared library that hooks into the server (`pg_stat_statements`, `auto_explain`, `pgaudit`, `pg_cron`, TimescaleDB) must be listed in `shared_preload_libraries`, which needs a restart.
- After upgrading the server packages, `installed_version` and `default_version` may differ; `ALTER EXTENSION ... UPDATE` brings each database's copy up to date.
- Managed services allow only an approved list; check it before designing around an extension.

### 18.2 Database and object sizes

```sql
SELECT datname, pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database WHERE datname IN ('g13', 'shop') ORDER BY datname;

SELECT c.oid::regclass AS relation,
       pg_size_pretty(pg_relation_size(c.oid))       AS heap,
       pg_size_pretty(pg_indexes_size(c.oid))        AS indexes,
       pg_size_pretty(pg_table_size(c.oid) - pg_relation_size(c.oid)) AS toast_fsm_vm,
       pg_size_pretty(pg_total_relation_size(c.oid)) AS total
FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relkind IN ('r', 'p', 'm') AND n.nspname IN ('public', 'app')
ORDER BY pg_total_relation_size(c.oid) DESC
LIMIT 5;

SELECT pg_size_pretty(sum(size)) AS wal_on_disk, count(*) AS segments FROM pg_ls_waldir();
```

```text
 datname |  size   
---------+---------
 g13     | 26 MB
 shop    | 8271 kB
(2 rows)

  relation  |    heap    | indexes | toast_fsm_vm | total 
------------+------------+---------+--------------+-------
 events     | 15 MB      | 2320 kB | 40 kB        | 17 MB
 products   | 8192 bytes | 48 kB   | 8192 bytes   | 64 kB
 categories | 8192 bytes | 32 kB   | 8192 bytes   | 48 kB
 customers  | 8192 bytes | 32 kB   | 8192 bytes   | 48 kB
 orders     | 8192 bytes | 32 kB   | 8192 bytes   | 48 kB
(5 rows)

 wal_on_disk | segments 
-------------+----------
 624 MB      |       39
(1 row)
```

| Function | Measures |
|---|---|
| `pg_relation_size(rel)` | main data fork only |
| `pg_table_size(rel)` | table + TOAST + free space map + visibility map, without indexes |
| `pg_indexes_size(rel)` | all indexes of the table |
| `pg_total_relation_size(rel)` | everything: `pg_table_size + pg_indexes_size` |
| `pg_database_size(db)` | all files of a database |
| `pg_tablespace_size(ts)` | a tablespace |
| `pg_ls_waldir()` | WAL segment files (needs `pg_monitor` or superuser) |

Even an empty-looking table takes 8 kB (one page) plus its indexes. Sizes are cheap to read (they stat files) but do not say how much is bloat; use `pgstattuple` (section 12) for that. `\dt+` and `\l+` show the same information in psql:

```sql
\dt+ public.events
```

```text
                                     List of tables
 Schema |  Name  | Type  |  Owner   | Persistence | Access method | Size  | Description 
--------+--------+-------+----------+-------------+---------------+-------+-------------
 public | events | table | postgres | permanent   | heap          | 15 MB | (null)
(1 row)
```

MySQL keeps approximate sizes in `information_schema.tables` (`TABLE_ROWS` is an estimate for InnoDB, sizes are in bytes, minimum one 16 kB page):

```sql
-- MySQL 8.4
SELECT table_name, table_rows, data_length, index_length,
       ROUND((data_length + index_length) / 1024, 0) AS total_kb
FROM information_schema.tables
WHERE table_schema = 'g13' ORDER BY data_length + index_length DESC LIMIT 4;
```

MySQL 8.4:

```text
+------------+------------+-------------+--------------+----------+
| TABLE_NAME | TABLE_ROWS | DATA_LENGTH | INDEX_LENGTH | total_kb |
+------------+------------+-------------+--------------+----------+
| categories |          8 |       16384 |        32768 |       48 |
| products   |         15 |       16384 |        32768 |       48 |
| customers  |         10 |       16384 |        16384 |       32 |
| employees  |         12 |       16384 |        16384 |       32 |
+------------+------------+-------------+--------------+----------+
```

SQLite: `PRAGMA page_count` x `PRAGMA page_size`, or the `dbstat` virtual table (when compiled in) for per-table pages.

---

## 19. SQLite operations

SQLite is a library writing to one file, so "administration" is mostly about the file and its journal.

### 19.1 Journal mode and WAL

```sql
-- sqlite3 shop.db
PRAGMA journal_mode;
PRAGMA journal_mode = WAL;
```

```text
╭──────────────╮
│ journal_mode │
╞══════════════╡
│ delete       │
╰──────────────╯
╭──────────────╮
│ journal_mode │
╞══════════════╡
│ wal          │
╰──────────────╯
```

The default rollback journal (`delete`) blocks readers while a writer commits. **WAL mode** lets readers continue during writes (still one writer at a time), usually makes writes faster, and is persistent: it is stored in the database file. It adds two side files, `shop.db-wal` and `shop.db-shm`, that belong to the database: copy, move and delete them together with it, or better use `.backup` (section 14.8). WAL mode does not work on network file systems.

The WAL file grows until a **checkpoint** copies its pages back into the main file (automatically every 1000 pages by default, `PRAGMA wal_autocheckpoint`):

```sql
CREATE TABLE log_lines (id INTEGER PRIMARY KEY, line TEXT);
WITH RECURSIVE n(i) AS (SELECT 1 UNION ALL SELECT i + 1 FROM n WHERE i < 20000)
INSERT INTO log_lines (line) SELECT printf('%.200c', 'x') FROM n;
SELECT page_count, freelist_count FROM pragma_page_count, pragma_freelist_count;
.shell ls -l shop.db shop.db-wal
PRAGMA wal_checkpoint(TRUNCATE);
.shell ls -l shop.db shop.db-wal
```

```text
╭────────────┬────────────────╮
│ page_count │ freelist_count │
╞════════════╪════════════════╡
│       1071 │              0 │
╰────────────┴────────────────╯
-rw-r--r--. 1 pietro pietro 4386816 Dec 13 22:48 shop.db
-rw-r--r--. 1 pietro pietro 4367232 Dec 13 22:48 shop.db-wal
╭──────┬─────┬──────────────╮
│ busy │ log │ checkpointed │
╞══════╪═════╪══════════════╡
│    0 │   0 │            0 │
╰──────┴─────┴──────────────╯
-rw-r--r--. 1 pietro pietro 4386816 Dec 13 22:48 shop.db
-rw-r--r--. 1 pietro pietro       0 Dec 13 22:48 shop.db-wal
```

`TRUNCATE` checkpoints and truncates the WAL file to zero bytes. A long-running read transaction prevents checkpoints from completing, so the WAL can grow without bound; keep read transactions short.

### 19.2 Integrity checks

```sql
PRAGMA integrity_check;
PRAGMA quick_check;
PRAGMA foreign_key_check;
```

```text
╭─────────────────╮
│ integrity_check │
╞═════════════════╡
│ ok              │
╰─────────────────╯
╭─────────────╮
│ quick_check │
╞═════════════╡
│ ok          │
╰─────────────╯
╭───────┬───────┬────────┬──────╮
│ table │ rowid │ parent │ fkid │
╘═══════╧═══════╧════════╧══════╛
```

`integrity_check` verifies the b-tree structure, index consistency and constraints (`NOT NULL`, `CHECK`, `STRICT` types); `quick_check` skips the index-to-table cross-check and is much faster. `foreign_key_check` lists violating rows (none here); it matters because SQLite enforces foreign keys only when each connection runs `PRAGMA foreign_keys = ON`. For a damaged file, the CLI's `.recover` command extracts as much data as possible into SQL.

### 19.3 VACUUM and free pages

Deleting data leaves free pages inside the file; the file does not shrink by itself:

```sql
DROP TABLE log_lines;
SELECT page_count, freelist_count FROM pragma_page_count, pragma_freelist_count;
VACUUM;
SELECT page_count, freelist_count FROM pragma_page_count, pragma_freelist_count;
PRAGMA auto_vacuum;
```

```text
╭────────────┬────────────────╮
│ page_count │ freelist_count │
╞════════════╪════════════════╡
│       1071 │           1057 │
╰────────────┴────────────────╯
╭────────────┬────────────────╮
│ page_count │ freelist_count │
╞════════════╪════════════════╡
│         14 │              0 │
╰────────────┴────────────────╯
╭─────────────╮
│ auto_vacuum │
╞═════════════╡
│           0 │
╰─────────────╯
```

```text
$ ls -l shop.db*
-rw-r--r--. 1 pietro pietro 57344 Dec 13 22:48 shop.db
```

`VACUUM` rebuilds the whole file (needs up to twice the space temporarily and an exclusive lock), back to 14 pages of 4 kB. `PRAGMA auto_vacuum = FULL | INCREMENTAL` (must be set before the first table is created, or followed by a `VACUUM`) returns free pages at commit time or on `PRAGMA incremental_vacuum`, but can increase fragmentation. `PRAGMA optimize` (run before closing long-lived connections) refreshes planner statistics where useful, the counterpart of `ANALYZE`.

| Task | PostgreSQL | MySQL (InnoDB) | SQLite |
|---|---|---|---|
| Reclaim dead space for reuse | `VACUUM` (autovacuum) | purge threads (automatic) | automatic (free list) |
| Shrink the file | `VACUUM FULL`, `pg_repack` | `OPTIMIZE TABLE` | `VACUUM`, `auto_vacuum` |
| Refresh statistics | `ANALYZE` (autovacuum) | `ANALYZE TABLE` (automatic persistent stats) | `ANALYZE`, `PRAGMA optimize` |
| Check integrity | `pg_amcheck`, `amcheck` extension, checksums | `CHECK TABLE` | `PRAGMA integrity_check` |
| Online backup | `pg_dump`, `pg_basebackup` | `mysqldump --single-transaction`, XtraBackup, clone | `.backup`, `VACUUM INTO` |

---
## Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Application connects as a superuser or the table owner | An injection or bug can drop tables, read server files, bypass RLS | Owner / migrator / rw / ro roles (section 3); no `SUPERUSER` for apps |
| Migrator creates objects as itself | New tables have no grants; app gets "permission denied for table" after a deploy | `ALTER ROLE migrator SET role = 'owner'`, or `SET ROLE owner` in migrations; default privileges are keyed `FOR ROLE owner` |
| Expecting `GRANT ... ON ALL TABLES` to cover future tables | Works until the next table is created | `ALTER DEFAULT PRIVILEGES` |
| `serial` columns with only table privileges | "permission denied for sequence ..._seq" on INSERT | Grant `USAGE` on sequences or use identity columns |
| Forgetting that functions are `EXECUTE` to `PUBLIC` | `SECURITY DEFINER` function callable by everyone | `REVOKE EXECUTE ... FROM PUBLIC`, default privileges |
| Assuming PG14 `public` schema rules on PG15+ (or the reverse after an upgrade) | "permission denied for schema public", or everyone can create objects in an upgraded database | Dedicated schema owned by the owner role; `REVOKE CREATE ON SCHEMA public FROM PUBLIC` on upgraded clusters |
| RLS enabled but table owner used by the app | Every tenant sees every row | Non-owner app role, or `FORCE ROW LEVEL SECURITY` |
| Restrictive rule created as `PERMISSIVE` | Policies are OR-ed; tenants see each other's rows, no error | `AS RESTRICTIVE`; test each policy as each role |
| Ordinary views over RLS tables | View returns all tenants' rows | `WITH (security_invoker = true)` (PG15+) or `FORCE ROW LEVEL SECURITY` |
| `current_setting('x', true)::int` after `SET LOCAL` | "invalid input syntax for type integer: """ outside tenant transactions | `nullif(current_setting('x', true), '')::int` in a `STABLE` function |
| Plain `SET app.tenant_id` behind a transaction pooler | Next client on the same server connection inherits the tenant | `SET LOCAL` / `set_config(..., true)` inside each transaction |
| MySQL roles without default roles | "Access denied" / "SELECT command denied" although the role was granted | `SET DEFAULT ROLE ... TO user` or `activate_all_roles_on_login` |
| Two MySQL accounts `u@localhost` and `u@%` | Correct password rejected over the socket | Remove the stray account; compare `USER()` with `CURRENT_USER()` |
| `trust` or `md5` in `pg_hba.conf` | Passwordless access or replayable hashes | `scram-sha-256`, `hostssl`, `peer` for local admin |
| `sslmode=require` considered safe | Encrypted, but no protection against a man in the middle | `sslmode=verify-full` with a proper CA |
| String-built SQL | SQL injection | Parameters (`?`, `$1`, `%s` in drivers), `EXECUTE ... USING`, `format('%I')`, allow-lists for identifiers |
| Passwords or keys in SQL text | Clear text in `log_statement` output, `pg_stat_statements`, `pg_stat_activity` | psql `\password`, bind parameters, encrypt in the application |
| `ALTER SYSTEM` on a `postmaster` parameter without restart | Setting "does nothing" | Check `pg_settings.context` and `pending_restart` |
| Huge `work_mem` globally | Out-of-memory kills under concurrency | Modest global value, raise per session/role for reports |
| Hundreds of direct connections | High memory, contention, "too many clients already" | PgBouncer in transaction mode, small app pools |
| Long or idle-in-transaction sessions | Bloat, VACUUM "dead but not yet removable", lock pile-ups | `idle_in_transaction_session_timeout`, `transaction_timeout`, monitoring |
| Expecting `VACUUM` to shrink files | Table stays large after mass delete | Normal; `VACUUM FULL`/`pg_repack` only when space must return to the OS |
| Default autovacuum on very large tables | Millions of dead rows before vacuum starts | Per-table `autovacuum_vacuum_scale_factor`, higher cost limit |
| Selective `pg_restore` without ACL entries | Restored table, app gets "permission denied" | Include `ACL` (and index/constraint/policy) entries in the `-L` list |
| Backing up without testing restores | Backup unusable on the day it is needed | Automated restore + verification, measured RTO |
| `pg_dump` alone as the backup | Roles, passwords and DB settings missing; no PITR | `pg_dumpall --globals-only` too; physical backups + WAL archive for PITR |
| `mysqldump` without `--single-transaction` | Inconsistent dump across tables, table locks | `--single-transaction` for InnoDB, plus `--routines --triggers --events` |
| `cp` of a live SQLite file | Corrupt or stale copy, missing `-wal` contents | `.backup` or `VACUUM INTO` |
| Abandoned replication slot | `pg_wal` grows until the disk is full | `max_slot_wal_keep_size`, monitor `pg_replication_slots`, drop unused slots |
| DDL applied only on the logical publisher | Subscriber stops applying: "missing replicated column" | Add columns on subscribers first |
| `pg_upgrade --link` then starting the old cluster | Corruption of both | Keep a backup; never start the old cluster after the new one has started |

---

## Cheat sheet

```sql
-- Roles
CREATE ROLE app_owner NOLOGIN;
CREATE ROLE app_rw NOLOGIN;  CREATE ROLE app_ro NOLOGIN;
CREATE ROLE web LOGIN PASSWORD '...' IN ROLE app_rw CONNECTION LIMIT 50;
GRANT app_owner TO migrator WITH INHERIT TRUE, SET TRUE, ADMIN FALSE;
ALTER ROLE migrator SET role = 'app_owner';
SET ROLE app_owner;  RESET ROLE;  SELECT current_user, session_user;
GRANT pg_read_all_data, pg_monitor TO reporting;
REASSIGN OWNED BY old_role TO app_owner;  DROP OWNED BY old_role;  DROP ROLE old_role;

-- Privileges
REVOKE ALL ON DATABASE db FROM PUBLIC;
GRANT CONNECT ON DATABASE db TO app_rw, app_ro;
CREATE SCHEMA app AUTHORIZATION app_owner;
GRANT USAGE ON SCHEMA app TO app_rw, app_ro;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA app TO app_rw;   -- existing
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_rw;                    -- future
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner IN SCHEMA app GRANT USAGE, SELECT ON SEQUENCES TO app_rw;
ALTER DEFAULT PRIVILEGES FOR ROLE app_owner REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC;
GRANT SELECT (id, name) ON customers TO support;          -- column privileges
REVOKE EXECUTE ON FUNCTION f(int) FROM PUBLIC;
GRANT SET ON PARAMETER log_min_duration_statement TO dba;
-- psql: \du \drg \dp \ddp \dn+ \l+ \drds
SELECT has_table_privilege('r', 't', 'SELECT'), pg_has_role('u', 'g', 'USAGE');

-- Row-level security
ALTER TABLE t ENABLE ROW LEVEL SECURITY;  ALTER TABLE t FORCE ROW LEVEL SECURITY;
CREATE POLICY p ON t AS PERMISSIVE FOR ALL TO app_rw
  USING (tenant_id = nullif(current_setting('app.tenant_id', true), '')::int)
  WITH CHECK (tenant_id = nullif(current_setting('app.tenant_id', true), '')::int);
CREATE POLICY r ON t AS RESTRICTIVE FOR SELECT USING (NOT hidden);
BEGIN; SET LOCAL app.tenant_id = '42'; ... COMMIT;     -- or set_config('app.tenant_id', '42', true)
CREATE VIEW v WITH (security_invoker = true) AS SELECT ...;
SELECT * FROM pg_policies;

-- Safe SQL
PREPARE q(text) AS SELECT * FROM customers WHERE email = $1;  EXECUTE q('a@b.c');
SELECT * FROM customers WHERE email = $1 \bind 'a@b.c' \g
EXECUTE format('SELECT count(*) FROM %I WHERE %I = $1', tbl, col) INTO n USING val;  -- PL/pgSQL
SELECT quote_ident(x), quote_literal(y), 'public.orders'::regclass;

-- pgcrypto
CREATE EXTENSION pgcrypto;
SELECT crypt('pw', gen_salt('bf', 10)), digest('data', 'sha256'), hmac('data', 'key', 'sha256');
SELECT pgp_sym_decrypt(pgp_sym_encrypt('text', 'key'), 'key'), gen_random_bytes(16);
SELECT pw_hash = crypt('attempt', pw_hash) FROM app_users WHERE username = 'alice';  -- verify

-- Configuration
SHOW work_mem;  SELECT name, setting, unit, context, source, pending_restart FROM pg_settings;
SET work_mem = '64MB';  SET LOCAL work_mem = '256MB';  RESET work_mem;
ALTER SYSTEM SET x = 'v';  ALTER SYSTEM RESET x;  SELECT pg_reload_conf();
ALTER DATABASE db SET statement_timeout = '30s';  ALTER ROLE r IN DATABASE db SET ...;
SELECT * FROM pg_file_settings WHERE error IS NOT NULL;   SELECT * FROM pg_hba_file_rules;

-- Monitoring and control
SELECT pid, usename, state, wait_event, now() - query_start, query FROM pg_stat_activity;
SELECT pg_cancel_backend(pid);  SELECT pg_terminate_backend(pid, 5000);
SELECT query, calls, total_exec_time, mean_exec_time FROM pg_stat_statements ORDER BY 3 DESC LIMIT 10;
SELECT relname, n_live_tup, n_dead_tup, last_autovacuum FROM pg_stat_user_tables;
SELECT datname, age(datfrozenxid) FROM pg_database;
VACUUM (VERBOSE, ANALYZE) t;  VACUUM FULL t;  ANALYZE t;
ALTER TABLE t SET (autovacuum_vacuum_scale_factor = 0.01);
SET statement_timeout = '5s';  SET lock_timeout = '2s';  SET idle_in_transaction_session_timeout = '1min';
SELECT pg_size_pretty(pg_total_relation_size('t')), pg_size_pretty(pg_database_size('db'));

-- Replication
CREATE PUBLICATION pub FOR TABLE a, b;      -- or FOR ALL TABLES / FOR TABLES IN SCHEMA s / FOR ALL SEQUENCES
CREATE SUBSCRIPTION sub CONNECTION 'host=... dbname=...' PUBLICATION pub;
ALTER SUBSCRIPTION sub REFRESH PUBLICATION;  ALTER SUBSCRIPTION sub REFRESH SEQUENCES;
SELECT * FROM pg_stat_replication;  SELECT * FROM pg_replication_slots;  SELECT pg_drop_replication_slot('s');
SELECT pg_create_restore_point('before_change');  SELECT pg_switch_wal();  SELECT pg_promote();
```

```text
# Backups (shell)
pg_dump -Fc -f db.dump db                    pg_restore -l db.dump > list; edit; pg_restore -L list -d db db.dump
pg_dump -Fd -j 4 -f db.dir db                pg_restore -j 4 --exit-on-error -d newdb db.dump
pg_dumpall --globals-only > globals.sql      pg_restore --no-owner --no-privileges ...
pg_basebackup -D dir -c fast -P              pg_verifybackup dir
pg_basebackup -D incr --incremental=full/backup_manifest;  pg_combinebackup full incr -o combined
PITR: copy base backup; restore_command + recovery_target_{time,name,lsn,xid}; touch recovery.signal; start
standby: pg_basebackup -D dir -R -C -S slotname
pg_upgrade --check -b OLD/bin -B NEW/bin -d OLDDATA -D NEWDATA; then --link | --clone | --swap
mysqldump --single-transaction --routines --triggers --events db > db.sql
sqlite3 db.sqlite ".backup copy.sqlite"      sqlite3 db.sqlite "VACUUM INTO 'copy.sqlite'"
```

```sql
-- MySQL 8.4
CREATE USER 'web'@'10.0.%' IDENTIFIED BY '...' REQUIRE SSL;
CREATE ROLE 'app_rw';  GRANT SELECT, INSERT, UPDATE, DELETE ON db.* TO 'app_rw';
GRANT 'app_rw' TO 'web'@'10.0.%';  SET DEFAULT ROLE 'app_rw' TO 'web'@'10.0.%';
SHOW GRANTS FOR 'web'@'10.0.%' USING 'app_rw';  SELECT USER(), CURRENT_USER(), CURRENT_ROLE();
SET PERSIST long_query_time = 1;  RESET PERSIST long_query_time;
KILL QUERY id;  KILL id;  OPTIMIZE TABLE t;  ANALYZE TABLE t;  CHECKSUM TABLE t;

-- SQLite
PRAGMA journal_mode = WAL;  PRAGMA wal_checkpoint(TRUNCATE);
PRAGMA integrity_check;  PRAGMA quick_check;  PRAGMA foreign_key_check;
VACUUM;  PRAGMA optimize;
```

---

## Official references

PostgreSQL 19:

- Database roles and role membership: https://www.postgresql.org/docs/19/user-manag.html and https://www.postgresql.org/docs/19/role-membership.html
- Predefined roles: https://www.postgresql.org/docs/19/predefined-roles.html
- Privileges: https://www.postgresql.org/docs/19/ddl-priv.html, `GRANT`: https://www.postgresql.org/docs/19/sql-grant.html, `ALTER DEFAULT PRIVILEGES`: https://www.postgresql.org/docs/19/sql-alterdefaultprivileges.html
- Schemas and the public schema: https://www.postgresql.org/docs/19/ddl-schemas.html
- Row security policies: https://www.postgresql.org/docs/19/ddl-rowsecurity.html, `CREATE POLICY`: https://www.postgresql.org/docs/19/sql-createpolicy.html
- Client authentication and `pg_hba.conf`: https://www.postgresql.org/docs/19/client-authentication.html
- Password authentication (SCRAM, md5): https://www.postgresql.org/docs/19/auth-password.html
- Secure TCP/IP connections with SSL: https://www.postgresql.org/docs/19/ssl-tcp.html, libpq SSL support: https://www.postgresql.org/docs/19/libpq-ssl.html
- `format()` and string functions: https://www.postgresql.org/docs/19/functions-string.html, PL/pgSQL dynamic commands: https://www.postgresql.org/docs/19/plpgsql-statements.html#PLPGSQL-STATEMENTS-EXECUTING-DYN
- pgcrypto: https://www.postgresql.org/docs/19/pgcrypto.html
- Error reporting and logging: https://www.postgresql.org/docs/19/runtime-config-logging.html
- Setting parameters, `ALTER SYSTEM`, `pg_settings`: https://www.postgresql.org/docs/19/config-setting.html, https://www.postgresql.org/docs/19/sql-altersystem.html
- Resource consumption (memory): https://www.postgresql.org/docs/19/runtime-config-resource.html
- Connections and authentication settings: https://www.postgresql.org/docs/19/runtime-config-connection.html
- Routine vacuuming: https://www.postgresql.org/docs/19/routine-vacuuming.html, `VACUUM`: https://www.postgresql.org/docs/19/sql-vacuum.html
- Cumulative statistics system: https://www.postgresql.org/docs/19/monitoring-stats.html
- pg_stat_statements: https://www.postgresql.org/docs/19/pgstatstatements.html, auto_explain: https://www.postgresql.org/docs/19/auto-explain.html, pgstattuple: https://www.postgresql.org/docs/19/pgstattuple.html
- Server signaling functions: https://www.postgresql.org/docs/19/functions-admin.html
- Backup and restore: https://www.postgresql.org/docs/19/backup.html; `pg_dump`: https://www.postgresql.org/docs/19/app-pgdump.html; `pg_restore`: https://www.postgresql.org/docs/19/app-pgrestore.html; `pg_dumpall`: https://www.postgresql.org/docs/19/app-pg-dumpall.html
- Continuous archiving and PITR: https://www.postgresql.org/docs/19/continuous-archiving.html; `pg_basebackup`: https://www.postgresql.org/docs/19/app-pgbasebackup.html; `pg_combinebackup`: https://www.postgresql.org/docs/19/app-pgcombinebackup.html; `pg_verifybackup`: https://www.postgresql.org/docs/19/app-pgverifybackup.html
- Recovery configuration: https://www.postgresql.org/docs/19/runtime-config-wal.html#RUNTIME-CONFIG-WAL-RECOVERY-TARGET
- High availability and streaming replication: https://www.postgresql.org/docs/19/high-availability.html
- Logical replication: https://www.postgresql.org/docs/19/logical-replication.html
- Replication slots: https://www.postgresql.org/docs/19/warm-standby.html#STREAMING-REPLICATION-SLOTS
- `pg_upgrade`: https://www.postgresql.org/docs/19/pgupgrade.html; upgrading a cluster: https://www.postgresql.org/docs/19/upgrading.html
- Extensions: https://www.postgresql.org/docs/19/sql-createextension.html, https://www.postgresql.org/docs/19/extend-extensions.html
- Database object size functions: https://www.postgresql.org/docs/19/functions-admin.html#FUNCTIONS-ADMIN-DBSIZE
- Third-party tools named in this guide: PgBouncer https://www.pgbouncer.org/, pgaudit https://www.pgaudit.org/, Patroni https://patroni.readthedocs.io/, pgBackRest https://pgbackrest.org/

MySQL 8.4:

- Access control and account management: https://dev.mysql.com/doc/refman/8.4/en/access-control.html
- Roles: https://dev.mysql.com/doc/refman/8.4/en/roles.html
- `GRANT`: https://dev.mysql.com/doc/refman/8.4/en/grant.html
- Connection access, account matching: https://dev.mysql.com/doc/refman/8.4/en/connection-access.html
- Encrypted connections: https://dev.mysql.com/doc/refman/8.4/en/encrypted-connections.html
- Caching SHA-2 authentication: https://dev.mysql.com/doc/refman/8.4/en/caching-sha2-pluggable-authentication.html
- Prepared statements: https://dev.mysql.com/doc/refman/8.4/en/sql-prepared-statements.html
- `SET` and persisted system variables: https://dev.mysql.com/doc/refman/8.4/en/persisted-system-variables.html
- Slow query log: https://dev.mysql.com/doc/refman/8.4/en/slow-query-log.html
- `KILL`: https://dev.mysql.com/doc/refman/8.4/en/kill.html
- mysqldump: https://dev.mysql.com/doc/refman/8.4/en/mysqldump.html
- Backup and recovery: https://dev.mysql.com/doc/refman/8.4/en/backup-and-recovery.html
- Replication: https://dev.mysql.com/doc/refman/8.4/en/replication.html

MariaDB 11.4:

- Account management SQL statements: https://mariadb.com/kb/en/account-management-sql-commands/
- Roles: https://mariadb.com/kb/en/roles_overview/
- Authentication plugins: https://mariadb.com/kb/en/authentication-plugins/
- mariadb-dump: https://mariadb.com/kb/en/mariadb-dump/
- mariadb-backup: https://mariadb.com/kb/en/mariadb-backup-overview/
- Server audit plugin: https://mariadb.com/kb/en/mariadb-audit-plugin/

SQLite:

- Write-ahead logging: https://www.sqlite.org/wal.html
- PRAGMA statements (integrity_check, journal_mode, auto_vacuum, optimize): https://www.sqlite.org/pragma.html
- VACUUM and VACUUM INTO: https://www.sqlite.org/lang_vacuum.html
- Online backup API: https://www.sqlite.org/backup.html
- CLI (`.backup`, `.dump`, `.recover`): https://www.sqlite.org/cli.html
- How to corrupt an SQLite database file: https://www.sqlite.org/howtocorrupt.html
