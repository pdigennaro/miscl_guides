# SQL Fundamentals and SELECT

This is the first guide of the SQL reference series. It explains what a relational database is and where SQL came from, shows how to install and connect to PostgreSQL, MySQL, MariaDB and SQLite, and then covers the single-table `SELECT` statement in depth: the lexical rules of the language, the logical order in which a query is evaluated, select lists and aliases, `DISTINCT`, filtering with `WHERE`, `NULL` and three-valued logic, sorting, limiting and paging, and `VALUES` lists. Every concept is shown on the shared "shop" database described in [The sample database](00-sample-database.md).

Neighbouring topics live in their own guides: data types and `CREATE TABLE` in [Data types, tables and constraints](02-data-types-tables-and-constraints.md), joins and subqueries in [Joins, set operations and subqueries](03-joins-set-operations-and-subqueries.md), `GROUP BY` and aggregates in [Aggregation and grouping](04-aggregation-and-grouping.md), operators and functions in [Expressions and built-in functions](05-expressions-and-built-in-functions.md), and the differences between engines in [Dialects compared and portability](14-dialects-compared-and-portability.md).

> **Every example was run.** The outputs below were produced by PostgreSQL 19.0, MySQL 8.4.13, MariaDB 11.4.14 and SQLite 3.55.0 against the "shop" sample database, and copied verbatim. Unlabelled outputs come from PostgreSQL's `psql`, which is configured here to display NULL as `(null)`; MySQL and MariaDB outputs come from the `mysql`/`mariadb` client with `--table`, SQLite outputs from `sqlite3 -box` with `.nullvalue (null)`. The examples ran in a private copy of the shop database named `g01`, which is why that name appears in a few outputs. SQL Server and Oracle snippets are marked "not run".

## Table of Contents

1. [What SQL and relational databases are](#1-what-sql-and-relational-databases-are)
2. [A short history of SQL](#2-a-short-history-of-sql)
3. [The sub-languages: DDL, DML, DQL, DCL, TCL](#3-the-sub-languages-ddl-dml-dql-dcl-tcl)
4. [Installing and connecting](#4-installing-and-connecting)
5. [Lexical structure](#5-lexical-structure)
6. [The logical order of evaluation of SELECT](#6-the-logical-order-of-evaluation-of-select)
7. [The select list: columns, expressions and aliases](#7-the-select-list-columns-expressions-and-aliases)
8. [DISTINCT and DISTINCT ON](#8-distinct-and-distinct-on)
9. [Filtering rows with WHERE](#9-filtering-rows-with-where)
10. [NULL and three-valued logic](#10-null-and-three-valued-logic)
11. [Sorting with ORDER BY](#11-sorting-with-order-by)
12. [LIMIT, OFFSET, FETCH FIRST and pagination](#12-limit-offset-fetch-first-and-pagination)
13. [VALUES lists and SELECT without FROM](#13-values-lists-and-select-without-from)
14. [Reading a query step by step](#14-reading-a-query-step-by-step)
15. [Common pitfalls](#common-pitfalls)
16. [Cheat sheet](#cheat-sheet)
17. [Official references](#official-references)

## 1. What SQL and relational databases are

SQL (Structured Query Language, usually pronounced "ess-cue-ell" or "sequel") is the language used to define, query and modify data in a relational database management system (RDBMS). It is *declarative*: you describe the result you want ("the names of Italian customers, sorted by name") and the database's query planner decides how to produce it (which index to use, in what order to read tables, which join algorithm to apply). This separation between the *what* and the *how* is the single most important idea in SQL, and most of the surprises in this guide come from forgetting it.

### 1.1 Relations, tuples and attributes

The relational model was defined by Edgar F. Codd in 1970. Its vocabulary maps onto everyday SQL terms like this:

| Relational model | SQL term | In the shop database |
|---|---|---|
| Relation | Table (or the result of a query) | `customers` |
| Tuple | Row | one customer |
| Attribute | Column | `email` |
| Domain | Data type (plus constraints) | `char(2)` for `country` |
| Relation schema / heading | Table definition | the list of columns and their types |
| Degree | Number of columns | 6 for `customers` |
| Cardinality | Number of rows | 10 for `customers` |

A relation is a *set* of tuples that all share the same heading. Two properties follow from that definition, and SQL keeps only one of them:

- **Rows have no inherent order.** A table is not a list. Without `ORDER BY`, a query may return rows in any order, and that order may change between runs, after an `UPDATE`, after `VACUUM`, or when the planner chooses a different plan. SQL keeps this property.
- **Rows are unique.** A set cannot contain the same element twice. SQL does *not* keep this property: tables and query results are *bags* (multisets) unless you add a key or use `DISTINCT` (see [1.3](#13-sets-versus-bags)).

Every query result is itself a table (a "derived relation"), which is why queries compose: the output of one `SELECT` can be the input of another.

```sql
SELECT customer_id, name, country, city
FROM customers
WHERE country = 'IT';
```
```text
 customer_id |      name      | country | city
-------------+----------------+---------+-------
           2 | Bruno Rossi    | IT      | Milan
           3 | Chiara Bianchi | IT      | Rome
(2 rows)
```

The result has a heading (three named, typed columns) and a body (two rows). It is just as much a relation as `customers` itself.

### 1.2 Keys

A *key* is a set of columns whose values identify a row uniquely.

| Kind of key | Meaning | Shop example |
|---|---|---|
| Superkey | Any set of columns that is unique | `(customer_id, email)` |
| Candidate key | A minimal superkey (remove any column and it stops being unique) | `customer_id`; `email` |
| Primary key | The candidate key chosen as the main identifier; `NOT NULL` and `UNIQUE` | `customers.customer_id` |
| Alternate key | A candidate key that is not the primary key, enforced with `UNIQUE` | `customers.email`, `products.sku` |
| Composite key | A key made of more than one column | `order_items (order_id, product_id)` |
| Foreign key | Columns whose values must match a key in another (or the same) table | `orders.customer_id` references `customers` |
| Natural key | A key that has meaning in the real world | `products.sku` |
| Surrogate key | An artificial key with no meaning, usually a generated integer or UUID | `products.product_id` |

Keys matter to querying because they tell you how many rows to expect: filtering on a key returns at most one row, and joining along a foreign key towards its parent never multiplies rows. Declaring keys and constraints is covered in [Data types, tables and constraints](02-data-types-tables-and-constraints.md); choosing them is covered in [Database design and modeling](09-database-design-and-modeling.md).

In PostgreSQL you can list the keys of a table with `\d`:

```sql
\d order_items
```
```text
                 Table "public.order_items"
   Column   |     Type      | Collation | Nullable | Default
------------+---------------+-----------+----------+---------
 order_id   | integer       |           | not null |
 product_id | integer       |           | not null |
 quantity   | integer       |           | not null |
 unit_price | numeric(10,2) |           | not null |
Indexes:
    "order_items_pkey" PRIMARY KEY, btree (order_id, product_id)
    "order_items_product_id_idx" btree (product_id)
Check constraints:
    "order_items_quantity_check" CHECK (quantity > 0)
    "order_items_unit_price_check" CHECK (unit_price >= 0::numeric)
Foreign-key constraints:
    "order_items_order_id_fkey" FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE
    "order_items_product_id_fkey" FOREIGN KEY (product_id) REFERENCES products(product_id)
```

### 1.3 Sets versus bags

In relational theory, a projection (choosing some columns) removes duplicates automatically. SQL does not, because removing duplicates costs a sort or a hash, and because duplicates are often meaningful (two order lines that look the same are still two order lines).

```sql
SELECT country FROM customers ORDER BY country;
```
```text
 country
---------
 CZ
 DE
 ES
 FR
 GB
 IT
 IT
 PT
 SE
 US
(10 rows)
```

`IT` appears twice. `DISTINCT` turns the bag back into a set:

```sql
SELECT DISTINCT country FROM customers ORDER BY country;
```
```text
 country
---------
 CZ
 DE
 ES
 FR
 GB
 IT
 PT
 SE
 US
(9 rows)
```

The same split exists in the set operators: `UNION`, `INTERSECT` and `EXCEPT` return sets (duplicates removed), while `UNION ALL`, `INTERSECT ALL` and `EXCEPT ALL` keep bag semantics. They are covered in [Joins, set operations and subqueries](03-joins-set-operations-and-subqueries.md); here is a one-line preview:

```sql
SELECT 'IT' AS c UNION     SELECT 'IT';
SELECT 'IT' AS c UNION ALL SELECT 'IT';
```
```text
 c
----
 IT
(1 row)

 c
----
 IT
 IT
(2 rows)
```

SQL departs from the pure model in two more ways worth knowing from day one:

- **NULL.** The relational model has no missing values; SQL has `NULL` and a three-valued logic to go with it ([section 10](#10-null-and-three-valued-logic)).
- **Column order and duplicate names.** A relation's attributes are an unordered set of unique names. SQL columns have a position (that is what `SELECT *` and `ORDER BY 1` rely on), and a query result may even contain two columns with the same name.

```sql
SELECT name, name FROM categories WHERE category_id = 1;
```
```text
    name     |    name
-------------+-------------
 Electronics | Electronics
(1 row)
```

### 1.4 Declarative, set-at-a-time thinking

Because SQL is declarative, a single statement processes whole sets of rows. A beginner coming from procedural languages tends to think "for each order, look up the customer, then ...". In SQL you write the condition once and the engine applies it to every row. The query below never mentions a loop, an index or a read order:

```sql
SELECT name, price
FROM products
WHERE price > 1000 AND NOT discontinued;
```
```text
     name     |  price
--------------+---------
 UltraBook 14 | 1299.00
 ProBook 16   | 2199.00
(2 rows)
```

How the engine actually executed it is visible with `EXPLAIN`, which is covered in [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md).

## 2. A short history of SQL

| Year | Event |
|---|---|
| 1970 | Edgar F. Codd (IBM San Jose) publishes "A Relational Model of Data for Large Shared Data Banks" in *Communications of the ACM*. |
| 1974 | Donald Chamberlin and Raymond Boyce publish SEQUEL (Structured English Query Language) as part of IBM's System R research prototype. |
| 1974-1979 | System R is built and evaluated; it proves that a relational system with a high-level query language can perform well, and introduces cost-based query optimization (Selinger et al., 1979). |
| 1976-1977 | SEQUEL/2 appears; the name is shortened to SQL because "SEQUEL" was a trademark of a UK aircraft company. |
| 1979 | Relational Software, Inc. (later Oracle Corporation) ships Oracle V2, the first commercial SQL database. |
| 1981-1983 | IBM ships SQL/DS and then DB2. |
| 1986 | ANSI publishes the first SQL standard (SQL-86); ISO adopts it in 1987. |
| 1989 | SQL-89 adds referential integrity. |
| 1992 | SQL-92 (SQL2): a large revision. Joins in the `FROM` clause (`JOIN ... ON`), `CASE`, `CAST`, new data types, `information_schema`. Most "standard SQL" people know is SQL-92. |
| 1999 | SQL:1999 (SQL3): recursive queries (`WITH RECURSIVE`), triggers, `BOOLEAN`, user-defined types, `ROLLUP`/`CUBE`. |
| 2003 | SQL:2003: window functions, `MERGE`, `SEQUENCE`, identity columns, SQL/XML. |
| 2006, 2008 | SQL:2006 extends XML support; SQL:2008 adds `TRUNCATE`, `FETCH FIRST`, `INSTEAD OF` triggers. |
| 2011 | SQL:2011: temporal tables (system-versioned and application-time periods). |
| 2016 | SQL:2016: JSON functions (`JSON_VALUE`, `JSON_TABLE`, ...), row pattern recognition (`MATCH_RECOGNIZE`), `LISTAGG`. |
| 2019 | SQL/MDA (multi-dimensional arrays), published as a separate part. |
| 2023 | SQL:2023: a native `JSON` data type and simplified JSON accessor syntax, `ANY_VALUE`, `GREATEST`/`LEAST`, `LPAD`/`RPAD`/`LTRIM`/`RTRIM`, `UNIQUE NULLS [NOT] DISTINCT`, `ORDER BY` in grouped queries relaxed, underscores in numeric literals (`1_000_000`), hex/octal/binary integer literals, and Part 16, SQL/PGQ (property graph queries). |

The standard is published by ISO/IEC JTC 1/SC 32 as ISO/IEC 9075, split into parts (Part 1 Framework, Part 2 Foundation, Part 4 PSM, Part 9 MED, Part 11 Schemata, Part 14 XML, Part 15 MDA, Part 16 PGQ). The documents are not free, and no product implements all of it. Every engine implements a large common core plus its own extensions, and sometimes implements a feature before it is standardized with a different syntax (MySQL's `LIMIT` versus the standard `FETCH FIRST`, PostgreSQL's `DISTINCT ON`). This guide always shows the standard form when there is one, and points out where engines diverge.

The four engines used in this series:

| Engine | First release | Notes |
|---|---|---|
| PostgreSQL | 1996 (from the Berkeley POSTGRES project, 1986) | Very close to the standard; rich types and extensions. Primary dialect of this series. |
| MySQL | 1995 | The most widely deployed open-source server; owned by Oracle since 2010. |
| MariaDB | 2009 | A fork of MySQL created by MySQL's original author; still largely compatible, but diverging. |
| SQLite | 2000 | An embedded library, not a server; the database is a single file. The most deployed database engine in the world. |

## 3. The sub-languages: DDL, DML, DQL, DCL, TCL

SQL statements are traditionally grouped into sub-languages. The grouping is a convention (the standard uses different categories), but it is useful because the groups behave differently with respect to transactions and permissions.

| Sub-language | Purpose | Main statements | Covered in |
|---|---|---|---|
| DDL, Data Definition Language | Create and change schema objects | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `COMMENT`, `RENAME` | [02](02-data-types-tables-and-constraints.md), [12](12-views-functions-procedures-and-triggers.md) |
| DQL, Data Query Language | Read data | `SELECT` (with `WITH`, `VALUES`, `TABLE`) | this guide, [03](03-joins-set-operations-and-subqueries.md)-[06](06-window-functions-and-ctes.md) |
| DML, Data Manipulation Language | Change data | `INSERT`, `UPDATE`, `DELETE`, `MERGE` (often `SELECT` is counted here too) | [07](07-modifying-data.md) |
| DCL, Data Control Language | Permissions | `GRANT`, `REVOKE` | [13](13-security-administration-and-operations.md) |
| TCL, Transaction Control Language | Transaction boundaries | `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `SET TRANSACTION` | [11](11-transactions-concurrency-and-locking.md) |

One statement of each kind, run on a scratch table so the shop data stays untouched:

```sql
-- file: sublanguages.sql
DROP TABLE IF EXISTS notes;
DROP ROLE IF EXISTS g01_reader;

-- DDL
CREATE TABLE notes (note_id integer PRIMARY KEY, body text NOT NULL);

-- DML
INSERT INTO notes VALUES (1, 'first'), (2, 'second');

-- TCL + DML: a change that is undone
BEGIN;
DELETE FROM notes WHERE note_id = 2;
ROLLBACK;

-- DQL
SELECT * FROM notes ORDER BY note_id;

-- DCL
CREATE ROLE g01_reader;
GRANT SELECT ON notes TO g01_reader;
REVOKE SELECT ON notes FROM g01_reader;
DROP ROLE g01_reader;
DROP TABLE notes;
```
```text
NOTICE:  table "notes" does not exist, skipping
DROP TABLE
DROP ROLE
NOTICE:  role "g01_reader" does not exist, skipping
CREATE TABLE
INSERT 0 2
BEGIN
DELETE 1
ROLLBACK
 note_id |  body
---------+--------
       1 | first
       2 | second
(2 rows)

CREATE ROLE
GRANT
REVOKE
DROP ROLE
DROP TABLE
```

The `DELETE` was rolled back, so both rows are still there. One important difference between engines: in PostgreSQL (and SQLite) DDL is transactional, so a `CREATE TABLE` inside a transaction can be rolled back. In MySQL and MariaDB most DDL statements cause an *implicit commit*: they commit any open transaction before and after themselves, and cannot be rolled back.

```sql
BEGIN;
CREATE TABLE ddl_test (x int);
ROLLBACK;
SELECT to_regclass('ddl_test') AS still_exists;
```
```text
BEGIN
CREATE TABLE
ROLLBACK
 still_exists
--------------
 (null)
(1 row)
```

MySQL 8.4:

```sql
DROP TABLE IF EXISTS ddl_test;
START TRANSACTION;
CREATE TABLE ddl_test (x int);
ROLLBACK;
SHOW TABLES LIKE 'ddl_test';
DROP TABLE ddl_test;
```
```text
+--------------------------+
| Tables_in_g01 (ddl_test) |
+--------------------------+
| ddl_test                 |
+--------------------------+
```

The table survived the `ROLLBACK` in MySQL. This is covered further in [Transactions, concurrency and locking](11-transactions-concurrency-and-locking.md).

## 4. Installing and connecting

### 4.1 Running the servers with Docker

For learning and testing, containers are the quickest way to get a clean server of a precise version. These are the commands used to create the servers for this series (the `-v` volume keeps the data when the container is removed):

```bash
# PostgreSQL 19
docker run -d --name pg -e POSTGRES_PASSWORD=secret -p 5432:5432 \
  -v pgdata:/var/lib/postgresql postgres:19

# MySQL 8.4 LTS
docker run -d --name mysql -e MYSQL_ROOT_PASSWORD=secret -p 3306:3306 \
  -v mysqldata:/var/lib/mysql mysql:8.4

# MariaDB 11.4 LTS (published on 3307 so it can coexist with MySQL)
docker run -d --name maria -e MARIADB_ROOT_PASSWORD=secret -p 3307:3306 \
  -v mariadata:/var/lib/mysql mariadb:11.4

# SQLite needs no server: install the CLI
sudo apt install sqlite3        # Debian/Ubuntu
sudo zypper install sqlite3     # openSUSE
brew install sqlite             # macOS
```

To get a shell inside a running container without installing any client on the host:

```bash
docker exec -it pg    psql -U postgres
docker exec -it mysql mysql -uroot -p
docker exec -it maria mariadb -uroot -p
```

Native packages work just as well: PostgreSQL publishes repositories for every major distribution (apt.postgresql.org, yum.postgresql.org), Oracle publishes MySQL APT/YUM repositories, and MariaDB has its own repository configurator. On Windows and macOS, the official installers (EDB for PostgreSQL, MySQL Installer, the MariaDB MSI) bundle the server and the command-line client.

Loading the sample database, once the servers run, is a matter of piping the script into the client (scripts are in [The sample database](00-sample-database.md)):

```bash
createdb -h localhost -U postgres shop
psql   -h localhost -U postgres -d shop -f shop-postgres.sql
mysql  -h 127.0.0.1 -uroot -p -e 'CREATE DATABASE shop'
mysql  -h 127.0.0.1 -uroot -p shop < shop-mysql.sql
sqlite3 shop.db < shop-sqlite.sql
```

### 4.2 Connecting: parameters and connection strings

All three servers need the same five pieces of information: host, port, user, password and database name.

| | PostgreSQL `psql` | MySQL `mysql` / MariaDB `mariadb` | SQLite `sqlite3` |
|---|---|---|---|
| Host | `-h host` (default: Unix socket) | `-h host` (`localhost` means the socket; use `127.0.0.1` to force TCP) | n/a |
| Port | `-p 5432` | `-P 3306` (capital P) | n/a |
| User | `-U user` | `-u user` | n/a |
| Password | prompted, or `PGPASSWORD`, or `~/.pgpass` | `-p` (prompt; `-psecret` with no space works but leaks into `ps`), `MYSQL_PWD`, or `~/.my.cnf` | n/a |
| Database | `-d db` or last argument | last argument, or `-D db` | the file name |
| URI | `postgresql://user:pw@host:5432/db?sslmode=require` | `mysql://user:pw@host:3306/db` (MySQL Shell, drivers) | `file:shop.db?mode=ro` (with `-cmd` / `.open --uri`) |
| Run one statement | `-c 'SELECT 1'` | `-e 'SELECT 1'` | `sqlite3 shop.db 'SELECT 1'` |
| Run a file | `-f file.sql` | `< file.sql` or `source file.sql` inside | `.read file.sql` or `< file.sql` |
| Skip startup file | `-X` (ignore `~/.psqlrc`) | `--no-defaults` | `-init /dev/null` |

Note that the MySQL client's `-p` means *password*, while `psql`'s `-p` means *port*. A classic mistake is `mysql -p 3306`, which prompts for a password and then tries to use a database called `3306`.

### 4.3 psql, the PostgreSQL client

`psql` is more than a query window: it has its own *meta-commands*, which start with a backslash, are interpreted by the client (not sent to the server) and end at the end of the line, without a semicolon.

The meta-commands you will use every day:

| Command | What it does |
|---|---|
| `\?` | Help on meta-commands |
| `\h SELECT` | SQL syntax help for a statement (built into psql) |
| `\l` | List databases |
| `\c dbname` | Connect to another database (also `\c dbname user host port`) |
| `\conninfo` | Show current connection |
| `\dn` | List schemas |
| `\dt`, `\dt+` | List tables (with sizes and descriptions) |
| `\d name` | Describe a table, view, index or sequence: columns, types, indexes, constraints, references |
| `\d+ name` | Same plus storage, statistics target, description |
| `\di`, `\dv`, `\ds`, `\df`, `\du` | Indexes, views, sequences, functions, roles |
| `\x` | Toggle expanded output (one column per line); `\x auto` switches automatically for wide rows |
| `\timing` | Toggle timing of each statement |
| `\e` | Open the last query (or a new one) in `$EDITOR`; run it when you save and quit |
| `\ef fn` | Edit a function definition in `$EDITOR` |
| `\i file.sql` | Execute a file |
| `\o file` | Send query output to a file (`\o` alone resets) |
| `\g`, `\gx` | Execute the query buffer (`\gx` with expanded output once) |
| `\gset` | Store the columns of a one-row result in psql variables |
| `\watch 5` | Re-run the last query every 5 seconds |
| `\pset null '(null)'` | Display NULL as a visible marker instead of an empty string |
| `\pset format csv` | Output format: `aligned`, `csv`, `html`, `markdown`, `unaligned`, `wrapped`, ... |
| `\set ECHO_HIDDEN on` | Show the catalog queries that `\d` and friends run (a good way to learn the system catalogs) |
| `\copy` | Client-side `COPY` (reads/writes files on your machine, not the server) |
| `\q` | Quit (Ctrl-D works too) |

`\dt` lists the tables of the current database:

```sql
\dt
```
```text
             List of tables
 Schema |    Name     | Type  |  Owner
--------+-------------+-------+----------
 public | categories  | table | postgres
 public | customers   | table | postgres
 public | employees   | table | postgres
 public | order_items | table | postgres
 public | orders      | table | postgres
 public | products    | table | postgres
(6 rows)
```

`\d` on a table shows everything about its structure, including the constraints and the tables that reference it:

```sql
\d orders
```
```text
                                    Table "public.orders"
   Column    |           Type           | Collation | Nullable |           Default
-------------+--------------------------+-----------+----------+------------------------------
 order_id    | integer                  |           | not null | generated always as identity
 customer_id | integer                  |           | not null |
 status      | text                     |           | not null |
 ordered_at  | timestamp with time zone |           | not null |
 shipped_at  | timestamp with time zone |           |          |
Indexes:
    "orders_pkey" PRIMARY KEY, btree (order_id)
    "orders_customer_id_idx" btree (customer_id)
Check constraints:
    "orders_check" CHECK (shipped_at IS NULL OR shipped_at >= ordered_at)
    "orders_status_check" CHECK (status = ANY (ARRAY['pending'::text, 'paid'::text, 'shipped'::text, 'delivered'::text, 'cancelled'::text]))
Foreign-key constraints:
    "orders_customer_id_fkey" FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
Referenced by:
    TABLE "order_items" CONSTRAINT "order_items_order_id_fkey" FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE
```

`\x` switches to expanded output, which is far easier to read when rows are wide:

```sql
\x
SELECT * FROM products WHERE sku = 'LAP-001';
\x
```
```text
Expanded display is on.
-[ RECORD 1 ]+-----------------------------------------------------
product_id   | 1
sku          | LAP-001
name         | UltraBook 14
category_id  | 3
price        | 1299.00
stock        | 12
attributes   | {"brand": "Nimbus", "color": "silver", "ram_gb": 16}
discontinued | f

Expanded display is off.
```

`\timing` prints the elapsed time after each statement (the numbers will differ on your machine):

```sql
\timing on
SELECT count(*) FROM order_items;
\timing off
```
```text
Timing is on.
 count
-------
    31
(1 row)

Time: 1.483 ms
Timing is off.
```

`\gset` captures values into variables, which you can then interpolate with `:name` (as a literal with `:'name'`):

```sql
SELECT max(price) AS top_price FROM products \gset
\echo :top_price
SELECT name FROM products WHERE price = :top_price;
```
```text
2199.00
    name
------------
 ProBook 16
(1 row)
```

`\e` cannot be shown as output: it opens the editor named by `PSQL_EDITOR`, `EDITOR` or `VISUAL` with the current query buffer, and executes the buffer when you save and exit. It is the most comfortable way to write multi-line queries in an interactive session.

A useful `~/.psqlrc` (the `-X` flag skips it, which is what scripts should do):

```text
\set QUIET 1
\pset null '(null)'
\x auto
\set HISTSIZE 10000
\set HISTCONTROL ignoredups
\set COMP_KEYWORD_CASE upper
\timing on
\set QUIET 0
```

### 4.4 The mysql and mariadb clients

MySQL and MariaDB use ordinary SQL statements (`SHOW ...`, `DESCRIBE`) where psql uses backslash commands. The client has a few commands of its own (`help`, `source`, `pager`, `\G`, `\c` to cancel the current input, `\s` for status), and since MariaDB 11 the client binary is called `mariadb` (`mysql` remains as a symlink in most packages).

| Task | MySQL / MariaDB |
|---|---|
| List databases | `SHOW DATABASES;` |
| Switch database | `USE shop;` (or `\u shop`) |
| Current database | `SELECT DATABASE();` |
| List tables | `SHOW TABLES;` / `SHOW FULL TABLES;` (shows views too) |
| Describe a table | `DESCRIBE products;` (= `SHOW COLUMNS FROM products;`) |
| Full DDL of a table | `SHOW CREATE TABLE products\G` |
| Indexes | `SHOW INDEX FROM products;` |
| Server variables | `SHOW VARIABLES LIKE 'sql_mode';` |
| Warnings of the last statement | `SHOW WARNINGS;` |
| Vertical output for one query | end it with `\G` instead of `;` |
| Run a file | `source file.sql` (or `\. file.sql`) |
| Page long results | `pager less -SFX` / `nopager` |
| Status (version, charset, uptime) | `status` (or `\s`) |
| Edit the query in `$EDITOR` | `edit` (or `\e`, Unix only) |

MySQL 8.4:

```sql
SHOW TABLES;
DESCRIBE customers;
```
```text
+---------------+
| Tables_in_g01 |
+---------------+
| categories    |
| customers     |
| employees     |
| order_items   |
| orders        |
| products      |
+---------------+
+-------------+--------------+------+-----+-------------------+-------------------+
| Field       | Type         | Null | Key | Default           | Extra             |
+-------------+--------------+------+-----+-------------------+-------------------+
| customer_id | int          | NO   | PRI | NULL              | auto_increment    |
| name        | varchar(100) | NO   |     | NULL              |                   |
| email       | varchar(255) | NO   | UNI | NULL              |                   |
| country     | char(2)      | NO   |     | NULL              |                   |
| city        | varchar(100) | YES  |     | NULL              |                   |
| created_at  | datetime     | NO   |     | CURRENT_TIMESTAMP | DEFAULT_GENERATED |
+-------------+--------------+------+-----+-------------------+-------------------+
```

`\G` prints each row vertically, like psql's `\x`:

```sql
SELECT * FROM products WHERE sku = 'LAP-001'\G
```
```text
*************************** 1. row ***************************
  product_id: 1
         sku: LAP-001
        name: UltraBook 14
 category_id: 3
       price: 1299.00
       stock: 12
  attributes: {"brand": "Nimbus", "color": "silver", "ram_gb": 16}
discontinued: 0
```

MariaDB 11.4 gives the same `DESCRIBE` but a different default collation for new databases, which will matter when we sort strings ([section 11.4](#114-collation-and-the-order-of-strings)):

```sql
SELECT @@version, @@collation_database;
```
```text
+-------------------------+-----------------------+
| @@version               | @@collation_database  |
+-------------------------+-----------------------+
| 11.4.14-MariaDB-ubu2404 | utf8mb4_uca1400_ai_ci |
+-------------------------+-----------------------+
```

### 4.5 The sqlite3 shell

SQLite has no server. The `sqlite3` program opens a database file (creating it if it does not exist) and accepts SQL plus *dot-commands*, which start with a period at the beginning of a line and take no semicolon.

| Command | What it does |
|---|---|
| `.help` | List dot-commands |
| `.open file.db` | Open (or create) a database file |
| `.databases` | Show attached databases |
| `.tables` | List tables and views |
| `.schema [table]` | Show the `CREATE` statements |
| `.indexes table` | List indexes |
| `.mode box` / `column` / `table` / `markdown` / `csv` / `json` / `line` | Output format |
| `.headers on` | Show column headers (for `list`/`csv` modes) |
| `.nullvalue NULL` | Display NULL as a marker |
| `.timer on` | Time each statement |
| `.read file.sql` | Execute a file |
| `.import file.csv table` | Load CSV (with `--csv`) |
| `.output file` | Send output to a file |
| `.dump` | Dump the database as SQL |
| `.quit` | Quit |

```sql
.tables
.schema categories
```
```text
categories     customers     employees     order_items     orders     products
CREATE TABLE categories (
    category_id  INTEGER PRIMARY KEY,
    name         TEXT NOT NULL UNIQUE,
    parent_id    INTEGER REFERENCES categories (category_id)
) STRICT;
```

```sql
.mode line
SELECT sku, name, price FROM products WHERE sku = 'LAP-001';
```
```text
  sku: LAP-001
 name: UltraBook 14
price: 1299.0
```

```sql
.mode markdown
SELECT category_id, name, parent_id FROM categories WHERE parent_id IS NULL;
```
```text
| category_id |    name     | parent_id |
|-------------|-------------|-----------|
|           1 | Electronics |           |
|           6 | Home        |           |
|           8 | Books       |           |
```

SQLite displays NULL as an empty string by default (the empty `parent_id` cells above), so NULL and `''` look identical; `.nullvalue (null)` makes it visible, and every other SQLite output in this guide uses it. A `~/.sqliterc` file runs at startup, and `.mode box` plus `.nullvalue (null)` there make the shell far more readable.

### 4.6 Where am I? Identifying engine and version

The same question, four spellings. Always check the version before relying on a feature:

```sql
SELECT version(), current_database(), current_user;
SHOW server_version;
```
```text
                                         version                                         | current_database | current_user
-----------------------------------------------------------------------------------------+------------------+--------------
 PostgreSQL 19.0 on x86_64-pc-linux-musl, compiled by gcc (Alpine 15.2.0) 15.2.0, 64-bit | g01              | postgres
(1 row)

 server_version
----------------
 19.0
(1 row)
```

MySQL 8.4:

```sql
SELECT VERSION(), DATABASE(), CURRENT_USER();
```
```text
+-----------+------------+----------------+
| VERSION() | DATABASE() | CURRENT_USER() |
+-----------+------------+----------------+
| 8.4.13    | g01        | root@localhost |
+-----------+------------+----------------+
```

MariaDB 11.4:

```sql
SELECT VERSION(), DATABASE(), CURRENT_USER();
```
```text
+-------------------------+------------+----------------+
| VERSION()               | DATABASE() | CURRENT_USER() |
+-------------------------+------------+----------------+
| 11.4.14-MariaDB-ubu2404 | g01        | root@localhost |
+-------------------------+------------+----------------+
```

SQLite 3.55:

```sql
SELECT sqlite_version();
```
```text
╭──────────────────╮
│ sqlite_version() │
╞══════════════════╡
│ 3.55.0           │
╰──────────────────╯
```

## 5. Lexical structure

A SQL script is a sequence of *statements* separated by semicolons. Each statement is a sequence of *tokens*: keywords, identifiers, literals (constants), operators and special characters (parentheses, commas, the `.` of qualified names). Whitespace and comments separate tokens and are otherwise ignored, so the layout of a query is entirely up to you.

### 5.1 Keywords

Keywords such as `SELECT`, `FROM` and `WHERE` are case-insensitive. Writing them in upper case is a convention, not a rule:

```sql
select NAME from CUSTOMERS where COUNTRY = 'IT' Order By Name;
```
```text
      name
----------------
 Bruno Rossi
 Chiara Bianchi
(2 rows)
```

Some keywords are *reserved* (they can never be used as an unquoted identifier: `SELECT`, `FROM`, `ORDER`, `GROUP`, `TABLE`, `USER` in most engines), others are *non-reserved* (they are keywords only in a specific context, such as `NAME`, `STATUS`, `TEXT`, `DATA`). The shop schema deliberately uses non-reserved words like `name` and `status` as column names, which all four engines accept. Lists differ per engine and per version; the authoritative lists are linked in [Official references](#official-references). Whether a reserved word is accepted as an unquoted name depends on the engine and on the position:

```sql
SELECT 1 AS order;
```
```text
 order
-------
     1
(1 row)
```

PostgreSQL happens to accept it after `AS`, because there is no ambiguity in that position. MySQL does not:

MySQL 8.4:

```sql
SELECT 1 AS order;
```
```text
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'order' at line 1
```

Quoting the name always works (next section), but the better fix is to avoid reserved words as names.

### 5.2 Identifiers and quoting

An *identifier* names a database object: a schema, table, column, alias, function. Unquoted identifiers start with a letter or underscore and contain letters, digits, underscores (and `$` in PostgreSQL and MySQL). *Quoted* (delimited) identifiers can contain anything, including spaces, reserved words and upper-case letters.

| | Standard / PostgreSQL / SQLite / Oracle | MySQL / MariaDB | SQL Server |
|---|---|---|---|
| Quote identifiers with | `"double quotes"` | `` `backticks` `` (or `"..."` with `sql_mode=ANSI_QUOTES`) | `[brackets]` or `"double quotes"` |
| Embed the quote char | `"say ""hi"""` | ``` `a``b` ``` | `[a]]b]` |
| `"text"` means | an identifier | a **string literal** (by default) | an identifier (`QUOTED_IDENTIFIER ON`) |
| Maximum length | 63 bytes (PostgreSQL, longer names are truncated with a notice); 128 (Oracle 12.2+) | 64 characters | 128 characters |

All four engines accept a quoted reserved word:

```sql
SELECT 1 AS "order", 2 AS "Order", 3 AS "unit price";
```
```text
 order | Order | unit price
-------+-------+------------
     1 |     2 |          3
(1 row)
```

MySQL 8.4, using backticks:

```sql
SELECT 1 AS `order`, 2 AS `Order`, 3 AS `unit price`;
```
```text
+-------+-------+------------+
| order | Order | unit price |
+-------+-------+------------+
|     1 |     2 |          3 |
+-------+-------+------------+
```

The double-quote difference is the most common portability trap of all. In PostgreSQL, `"name"` is the column `name`. In MySQL and MariaDB, it is the *string* `'name'`, so the query silently returns the same constant on every row:

```sql
SELECT "name" FROM categories WHERE category_id <= 2;
```
```text
    name
-------------
 Electronics
 Computers
(2 rows)
```

MySQL 8.4:

```sql
SELECT "name" FROM categories WHERE category_id <= 2;
```
```text
+------+
| name |
+------+
| name |
| name |
+------+
```

SQLite follows the standard but, for compatibility with old MySQL-style code, used to fall back to treating `"xyz"` as a string when no column `xyz` exists. Recent versions of the `sqlite3` shell disable that fallback, and the error message even explains what happened:

```sql
SELECT "nosuch" FROM categories WHERE category_id = 1;
```
```text
Parse error: no such column: "nosuch" - should this be a string literal in single-quotes?
  SELECT "nosuch" FROM categories WHERE category_id = 1;
         ^--- error here
```

Applications that link the SQLite library directly may still have the fallback enabled (the `SQLITE_DQS` compile-time option); do not rely on it either way.

**Rule:** use single quotes for strings and only for strings; use double quotes (or backticks in MySQL) for identifiers, and only when you have to.

### 5.3 Case folding of identifiers

Keywords are case-insensitive. Identifiers are a different story, and every engine has its own rules:

| Engine | Unquoted identifiers | Quoted identifiers |
|---|---|---|
| SQL standard, Oracle | folded to **upper** case | case preserved, case-sensitive |
| PostgreSQL | folded to **lower** case | case preserved, case-sensitive |
| MySQL / MariaDB | columns and aliases case-insensitive; **table and database names follow the file system** (`lower_case_table_names`: 0 on Linux = case-sensitive, 1 on Windows, 2 on macOS) | same rules (backticks do not change case sensitivity) |
| SQLite | case-insensitive (ASCII letters only), case preserved in the schema | case-insensitive too |
| SQL Server | depends on the database collation (case-insensitive by default) | same |

In PostgreSQL, `CUSTOMERS`, `Customers` and `customers` are all the same name, because the parser lower-cases them before looking them up. A quoted `"Customers"` is *not* folded and does not exist:

```sql
SELECT count(*) FROM Customers;
SELECT count(*) FROM "Customers";
```
```text
 count
-------
    10
(1 row)

ERROR:  relation "Customers" does not exist
LINE 1: SELECT count(*) FROM "Customers";
                             ^
```

The reverse trap is a table created with a quoted mixed-case name, which some GUI tools and ORMs do. From then on, every query must quote it exactly:

```sql
DROP TABLE IF EXISTS "UserNotes";
CREATE TABLE "UserNotes" ("NoteId" int, "Body" text);
INSERT INTO "UserNotes" VALUES (1, 'hello');
SELECT NoteId FROM "UserNotes";
SELECT "NoteId", "Body" FROM "UserNotes";
DROP TABLE "UserNotes";
```
```text
NOTICE:  table "UserNotes" does not exist, skipping
DROP TABLE
CREATE TABLE
INSERT 0 1
ERROR:  column "noteid" does not exist
LINE 1: SELECT NoteId FROM "UserNotes";
               ^
HINT:  Perhaps you meant to reference the column "UserNotes.NoteId".
 NoteId | Body
--------+-------
      1 | hello
(1 row)

DROP TABLE
```

In MySQL on Linux, column names are case-insensitive but table names are not, because each table maps to a file whose name is case-sensitive on the default Linux file systems:

MySQL 8.4:

```sql
SELECT @@lower_case_table_names;
SELECT NAME FROM categories WHERE CATEGORY_ID = 1;
SELECT name FROM Categories WHERE category_id = 1;
```
```text
+--------------------------+
| @@lower_case_table_names |
+--------------------------+
|                        0 |
+--------------------------+
+-------------+
| NAME        |
+-------------+
| Electronics |
+-------------+
ERROR 1146 (42S02): Table 'g01.Categories' doesn't exist
```

`lower_case_table_names` can only be set when the server's data directory is initialized, so a schema written on Windows (where it is 1) can break when moved to Linux. Writing all names in lower case with underscores (`snake_case`) avoids every one of these problems on every engine.

### 5.4 Comments

| Syntax | Standard | PostgreSQL | MySQL / MariaDB | SQLite |
|---|---|---|---|---|
| `-- to end of line` | yes | yes | yes, but **only if followed by a space or control character** | yes |
| `/* block */` | yes | yes, and **nestable** | yes, not nestable | yes, not nestable |
| `# to end of line` | no | no (`#` is the bitwise XOR operator) | yes | no |
| `/*! executable */` | no | no | MySQL-specific: the content is executed; `/*!80000 ... */` only on version >= 8.0.0 | no |
| `/*M! ... */` | no | no | executed by MariaDB only | no |

Comments are a classic source of subtle bugs. Because MySQL requires a space after `--`, the same text means different things:

```sql
SELECT 10--1
;
```
```text
 ?column?
----------
       10
(1 row)
```

MySQL 8.4:

```sql
SELECT 10--1
;
```
```text
+-------+
| 10--1 |
+-------+
|    11 |
+-------+
```

PostgreSQL read `--1` as a comment and returned 10; MySQL read `10 - (-1)` and returned 11. Put spaces around operators and after `--` and the problem disappears.

Nested block comments are standard and supported by PostgreSQL, which makes it easy to comment out a region that already contains a comment:

```sql
SELECT 1 /* outer /* inner */ still a comment */ AS n;
```
```text
 n
---
 1
(1 row)
```

The same statement is a syntax error in MySQL, MariaDB and SQLite, because the first `*/` closes the comment.

MySQL's executable comments are used heavily in `mysqldump` output to write SQL that other engines ignore while MySQL runs it:

MySQL 8.4:

```sql
SELECT 1 /*! + 1 */ AS mysql_sees_two, 1 /*!99999 + 1 */ AS future_version;
```
```text
+----------------+----------------+
| mysql_sees_two | future_version |
+----------------+----------------+
|              2 |              1 |
+----------------+----------------+
```

### 5.5 String literals and escapes

A standard string literal is enclosed in single quotes. A single quote inside the string is written by doubling it. This is the only escape mechanism in standard SQL, and it works everywhere:

```sql
SELECT 'It''s' AS doubled, '' AS empty_string, length('') AS len;
```
```text
 doubled | empty_string | len
---------+--------------+-----
 It's    |              |   0
(1 row)
```

Beyond that, engines differ on backslashes:

| Engine | `'a\nb'` is | How to get escape sequences |
|---|---|---|
| Standard SQL, PostgreSQL (`standard_conforming_strings = on`, the default since 9.1), SQLite, SQL Server, Oracle | four characters: `a`, `\`, `n`, `b` | PostgreSQL: `E'a\nb'`; SQLite: `char(10)` or `unistr()`; others: functions like `CHAR(10)` / `CHR(10)` |
| MySQL, MariaDB | three characters: `a`, newline, `b` (backslash is an escape character) | always on, unless `sql_mode` contains `NO_BACKSLASH_ESCAPES` |

```sql
SELECT 'C:\temp\new' AS plain, length('C:\temp\new') AS len_plain,
       E'tab:\there' AS escaped, length(E'\n') AS len_newline;
```
```text
    plain    | len_plain |   escaped    | len_newline
-------------+-----------+--------------+-------------
 C:\temp\new |        11 | tab:    here |           1
(1 row)
```

MySQL 8.4:

```sql
SELECT length('C:\temp\new') AS len_plain, hex('\t') AS tab_as_hex,
       'It\'s' AS escaped_quote, 'C:\\temp' AS doubled_backslash;
```
```text
+-----------+------------+---------------+-------------------+
| len_plain | tab_as_hex | escaped_quote | doubled_backslash |
+-----------+------------+---------------+-------------------+
|         9 | 09         | It's          | C:\temp           |
+-----------+------------+---------------+-------------------+
```

MySQL turned `\t` and `\n` into a tab and a newline, so the same 11-character literal is only 9 characters long, and a literal backslash must be doubled (`\\`). This difference matters for Windows paths, regular expressions and `LIKE` patterns, and it is one reason to always pass values through bound parameters instead of building SQL strings in application code.

Other kinds of string literal:

| Form | Meaning | Engines |
|---|---|---|
| `E'...'` | C-style escapes: `\n`, `\t`, `\\`, `\'`, `\xHH`, `\uXXXX` | PostgreSQL |
| `U&'caf\00E9'` | Unicode escapes (standard) | PostgreSQL |
| `N'...'` | National character string | all (PostgreSQL and MySQL treat it as an ordinary string) |
| `X'4142'` | Binary / hex string | standard, all four (PostgreSQL: bit string; MySQL: binary string) |
| `B'1010'` | Bit string | PostgreSQL, MySQL |
| `$$...$$`, `$tag$...$tag$` | Dollar quoting: no escapes at all inside | PostgreSQL |
| `q'[...]'` | Alternative quoting | Oracle |
| `'a' 'b'` on separate lines | Concatenated into `'ab'` (standard) | PostgreSQL, MySQL (same line too) |

```sql
SELECT U&'caf\00E9' AS unicode_escape,
       'Hello, '
       'world' AS continued,
       X'41' AS hex_bits;
```
```text
 unicode_escape |  continued   | hex_bits
----------------+--------------+----------
 café           | Hello, world | 01000001
(1 row)
```

### 5.6 Dollar quoting (PostgreSQL)

Function bodies, `DO` blocks and any string full of quotes are much easier to write with dollar quoting. Everything between `$$` and `$$` (or between `$tag$` and `$tag$`) is taken literally; no character, not even a backslash or a single quote, is special:

```sql
SELECT $$It's a 'quoted' \n string$$ AS dollar,
       $q$contains $$ inside$q$  AS tagged;
```
```text
          dollar           |       tagged
---------------------------+--------------------
 It's a 'quoted' \n string | contains $$ inside
(1 row)
```

The tag lets you nest one dollar-quoted string inside another, which is exactly what happens when a function body contains dynamic SQL. Dollar quoting is used throughout [Views, functions, procedures and triggers](12-views-functions-procedures-and-triggers.md).

### 5.7 Numeric, boolean and typed literals

```sql
SELECT 42           AS int_lit,
       3.14         AS numeric_lit,
       6.02e23      AS float_lit,
       .5           AS leading_dot,
       1_000_000    AS underscores,
       0x1F         AS hex,
       0b1010       AS bin,
       0o17         AS oct,
       TRUE         AS bool_lit;
```
```text
 int_lit | numeric_lit |        float_lit         | leading_dot | underscores | hex | bin | oct | bool_lit
---------+-------------+--------------------------+-------------+-------------+-----+-----+-----+----------
      42 |        3.14 | 602000000000000000000000 |         0.5 |     1000000 |  31 |  10 |  15 | t
(1 row)
```

In PostgreSQL every literal with a decimal point or an exponent is an exact `numeric`, not a floating-point number (note how `6.02e23` is printed in full); you get `double precision` only by casting, as in `6.02e23::float8`. MySQL treats `3.14` as `DECIMAL` but `6.02e23` as `DOUBLE`. Underscores and `0x`/`0b`/`0o` integer literals are SQL:2023 features supported by PostgreSQL 16 and later; SQLite 3.46 and later accept the underscores and `0x` but not `0b`/`0o`. In MySQL and MariaDB `0x1F` is a *binary string* (it becomes a number only in numeric context), `1_000_000` is parsed as an identifier, and `TRUE` is just the integer `1`:

MySQL 8.4:

```sql
SELECT 0x41 AS hex_is_a_string, 0x41 + 0 AS in_numeric_context, TRUE AS true_is_1, TRUE + TRUE AS two;
```
```text
+-----------------+--------------------+-----------+-----+
| hex_is_a_string | in_numeric_context | true_is_1 | two |
+-----------------+--------------------+-----------+-----+
| A               |                 65 |         1 |   2 |
+-----------------+--------------------+-----------+-----+
```

*Typed literals* attach a type to a string constant. The standard form is `type 'string'`; PostgreSQL also accepts the `'string'::type` cast notation, and every engine accepts `CAST('string' AS type)`:

```sql
SELECT DATE '2026-03-01'               AS d,
       TIMESTAMP '2026-03-01 12:30'    AS ts,
       INTERVAL '2 days 3 hours'       AS iv,
       '2026-03-01'::date + 30         AS plus_30_days,
       CAST('12.50' AS numeric(6,2))   AS casted;
```
```text
     d      |         ts          |       iv        | plus_30_days | casted
------------+---------------------+-----------------+--------------+--------
 2026-03-01 | 2026-03-01 12:30:00 | 2 days 03:00:00 | 2026-03-31   |  12.50
(1 row)
```

Without a type, `'2026-03-01'` is a string of *unknown* type in PostgreSQL, and is coerced to whatever the context needs (a date when compared with a date column). Data types and conversions are the subject of [Data types, tables and constraints](02-data-types-tables-and-constraints.md) and [Expressions and built-in functions](05-expressions-and-built-in-functions.md).

### 5.8 Statements, terminators and whitespace

- Statements end with `;`. Interactive clients wait until they see one, which is why a forgotten semicolon leaves psql showing the `shop-#` continuation prompt.
- psql meta-commands, MySQL client commands and SQLite dot-commands are *not* SQL: they end at the end of the line and are not sent to the server.
- When a statement itself contains semicolons (a stored procedure body), the MySQL client needs `DELIMITER //` to change its terminator; PostgreSQL uses dollar quoting instead (see [guide 12](12-views-functions-procedures-and-triggers.md)).
- Line breaks and indentation are insignificant, except inside string literals and after `--` comments.

A readable layout puts each clause on its own line, with the select list and conditions indented. All queries in this series follow that style.

## 6. The logical order of evaluation of SELECT

The clauses of a `SELECT` are written in one order and *logically* evaluated in another. Understanding the logical order explains most of the error messages a beginner meets ("column does not exist" for an alias you just defined, "aggregate functions are not allowed in WHERE").

### 6.1 Written order versus logical order

```sql
SELECT DISTINCT ...      -- 5, 6
FROM ...                 -- 1
WHERE ...                -- 2
GROUP BY ...             -- 3
HAVING ...               -- 4
ORDER BY ...             -- 7
LIMIT / OFFSET / FETCH   -- 8
```

| Step | Clause | Input | Output | Can see |
|---|---|---|---|---|
| 1 | `FROM` (with `JOIN`s) | tables, views, subqueries | one wide virtual table | table columns |
| 2 | `WHERE` | rows from step 1 | rows for which the condition is TRUE | table columns, not aliases, not aggregates |
| 3 | `GROUP BY` | filtered rows | one row per group | table columns |
| 4 | `HAVING` | groups | groups for which the condition is TRUE | grouping columns and aggregates |
| 5 | `SELECT` | rows or groups | the select-list expressions, window functions computed here | everything above; defines aliases |
| 6 | `DISTINCT` | the projected rows | duplicates removed | the select list only |
| 7 | `ORDER BY` | the result | sorted result | aliases, output positions, and (without `DISTINCT`) input columns |
| 8 | `OFFSET` / `LIMIT` / `FETCH` | the sorted result | a slice of it | constants and parameters |

Set operators (`UNION` etc.) sit between steps 6 and 7: each branch is evaluated through step 6, the branches are combined, and the final `ORDER BY` and `LIMIT` apply to the combined result. A `WITH` clause (CTE) is logically evaluated before the `FROM` that uses it.

This is a *logical* model, describing what the result must be. The optimizer is free to execute the query in any physical order that produces the same result: it may push a `WHERE` condition into an index scan, evaluate a `LIMIT` early by stopping a sorted index scan after N rows, or skip computing a select-list expression for rows that will be discarded. Never rely on evaluation order for side effects or for guarding against errors (see [6.5](#65-no-guaranteed-short-circuit-evaluation)).

### 6.2 Aliases are not visible in WHERE

Because `WHERE` (step 2) runs before `SELECT` (step 5), an alias defined in the select list does not exist yet:

```sql
SELECT name, price * stock AS stock_value
FROM products
WHERE stock_value > 10000;
```
```text
ERROR:  column "stock_value" does not exist
LINE 3: WHERE stock_value > 10000;
              ^
```

Repeat the expression, or compute it in a subquery or CTE so that it becomes a real column for the outer query:

```sql
SELECT name, price * stock AS stock_value
FROM products
WHERE price * stock > 10000;

SELECT *
FROM (SELECT name, price * stock AS stock_value FROM products) AS p
WHERE stock_value > 10000;
```
```text
     name     | stock_value
--------------+-------------
 UltraBook 14 |    15588.00
 ProBook 16   |    10995.00
(2 rows)

     name     | stock_value
--------------+-------------
 UltraBook 14 |    15588.00
 ProBook 16   |    10995.00
(2 rows)
```

MySQL and MariaDB give the same error. SQLite is the exception: it resolves select-list aliases in `WHERE` as a convenience extension. Do not rely on it if you want portable SQL.

SQLite 3.55:

```sql
SELECT name, price * stock AS stock_value
FROM products
WHERE stock_value > 10000;
```
```text
╭──────────────┬─────────────╮
│     name     │ stock_value │
╞══════════════╪═════════════╡
│ UltraBook 14 │     15588.0 │
│ ProBook 16   │     10995.0 │
╰──────────────┴─────────────╯
```

### 6.3 Aliases in GROUP BY, HAVING and ORDER BY

`ORDER BY` runs after `SELECT`, so every engine allows aliases there, as the standard requires. `GROUP BY` and `HAVING` run before `SELECT`, so the standard does not allow aliases there, but engines differ:

| Alias used in | Standard | PostgreSQL | MySQL / MariaDB | SQLite | SQL Server / Oracle |
|---|---|---|---|---|---|
| `WHERE` | no | no | no | **yes** | no |
| `GROUP BY` | no | **yes** (an output column name) | **yes** | **yes** | no / yes (Oracle 23ai) |
| `HAVING` | no | no | **yes** | **yes** | no / yes (Oracle 23ai) |
| `ORDER BY` (bare alias) | yes | yes | yes | yes | yes |
| `ORDER BY` (alias inside an expression) | no | **no** | yes | yes | no |

PostgreSQL accepts an alias in `GROUP BY` but not in `HAVING`:

```sql
SELECT status AS s, count(*) AS n
FROM orders
GROUP BY s
HAVING n > 3;
```
```text
ERROR:  column "n" does not exist
LINE 4: HAVING n > 3;
               ^
```

```sql
SELECT status AS s, count(*) AS n
FROM orders
GROUP BY s
HAVING count(*) > 3
ORDER BY n DESC;
```
```text
     s     | n
-----------+----
 delivered | 10
(1 row)
```

MySQL 8.4 accepts the alias in `HAVING` too:

```sql
SELECT status AS s, count(*) AS n
FROM orders
GROUP BY s
HAVING n > 3
ORDER BY n DESC;
```
```text
+-----------+----+
| s         | n  |
+-----------+----+
| delivered | 10 |
+-----------+----+
```

A subtle PostgreSQL rule: in `ORDER BY`, a *bare* name is first matched against output column names (aliases), but a name inside an *expression* is only matched against input columns. So `ORDER BY stock_value` works and `ORDER BY stock_value * -1` does not:

```sql
SELECT name, price * stock AS stock_value FROM products ORDER BY stock_value DESC LIMIT 3;
SELECT name, price * stock AS stock_value FROM products ORDER BY -stock_value LIMIT 3;
```
```text
            name             | stock_value
-----------------------------+-------------
 UltraBook 14                |    15588.00
 ProBook 16                  |    10995.00
 Noise-Cancelling Headphones |     6225.00
(3 rows)

ERROR:  column "stock_value" does not exist
LINE 1: ...ce * stock AS stock_value FROM products ORDER BY -stock_valu...
                                                             ^
```

### 6.4 Aggregates are not allowed in WHERE

`WHERE` filters individual rows before any grouping, so it cannot use an aggregate. Conditions on aggregates go in `HAVING`, which runs after `GROUP BY`:

```sql
SELECT customer_id, count(*) FROM orders WHERE count(*) > 2 GROUP BY customer_id;
```
```text
ERROR:  aggregate functions are not allowed in WHERE
LINE 1: SELECT customer_id, count(*) FROM orders WHERE count(*) > 2 ...
                                                       ^
```

```sql
SELECT customer_id, count(*) AS orders
FROM orders
WHERE status <> 'cancelled'      -- row filter, before grouping
GROUP BY customer_id
HAVING count(*) > 2               -- group filter, after grouping
ORDER BY customer_id;
```
```text
 customer_id | orders
-------------+--------
           1 |      4
           2 |      3
(2 rows)
```

Grouping is the subject of [Aggregation and grouping](04-aggregation-and-grouping.md). Window functions are computed in step 5, so they cannot appear in `WHERE` or `HAVING` either; to filter on a window function, wrap the query in a subquery (see [Window functions and CTEs](06-window-functions-and-ctes.md); SQL:2023-style `QUALIFY` exists in some other engines but not in these four).

### 6.5 No guaranteed short-circuit evaluation

Programmers expect `a AND b` to skip `b` when `a` is false. SQL makes no such promise: the planner can reorder the operands of `AND` and `OR`, and can evaluate select-list expressions before or after filtering. A condition intended as a guard is therefore not a reliable guard:

```sql
-- Fragile: nothing guarantees that stock > 0 is checked before the division
SELECT name FROM products WHERE stock > 0 AND price / stock > 50;
```

PostgreSQL may reorder `WHERE` conditions by estimated cost, and the query usually works by luck, but it can fail as soon as the plan changes (for example when the division ends up being evaluated in an index condition or before a join). The reliable guard is `CASE`, whose branches are evaluated only when selected (with the documented exception of constant subexpressions folded at plan time), or `NULLIF` to turn the zero into a NULL:

```sql
SELECT name, price, stock
FROM products
WHERE price / NULLIF(stock, 0) > 50
ORDER BY name;
```
```text
     name     |  price  | stock
--------------+---------+-------
 ProBook 16   | 2199.00 |     5
 UltraBook 14 | 1299.00 |    12
(2 rows)
```

`price / NULLIF(stock, 0)` is NULL for the out-of-stock laptop, and a NULL condition rejects the row ([section 10](#10-null-and-three-valued-logic)).

### 6.6 DISTINCT and ORDER BY

`DISTINCT` (step 6) produces rows made only of select-list values. After it, there is no longer a single value of a column that is not in the select list for each output row, so `ORDER BY` on such a column is rejected:

```sql
SELECT DISTINCT country FROM customers ORDER BY created_at;
```
```text
ERROR:  for SELECT DISTINCT, ORDER BY expressions must appear in select list
LINE 1: SELECT DISTINCT country FROM customers ORDER BY created_at;
                                                        ^
```

MySQL 8.4:

```sql
SELECT DISTINCT country FROM customers ORDER BY created_at;
```
```text
ERROR 3065 (HY000): Expression #1 of ORDER BY clause is not in SELECT list, references column 'g01.customers.created_at' which is not in SELECT list; this is incompatible with DISTINCT
```

Without `DISTINCT`, sorting on a column you do not select is perfectly fine, because sorting logically happens while the input columns are still available:

```sql
SELECT name FROM customers ORDER BY created_at DESC LIMIT 3;
```
```text
    name
-------------
 Jonas Berg
 Ines García
 Hugo Silva
(3 rows)
```

## 7. The select list: columns, expressions and aliases

### 7.1 Choosing columns

`SELECT *` returns all columns in table-definition order. `table.*` (or `alias.*`) does the same for one table of a join:

```sql
SELECT * FROM categories WHERE parent_id = 2;
```
```text
 category_id |    name     | parent_id
-------------+-------------+-----------
           3 | Laptops     |         2
           4 | Accessories |         2
(2 rows)
```

`*` is convenient interactively, but in application code and views list the columns explicitly:

- the query keeps working (and returns the same shape) when someone adds, drops or reorders columns;
- you do not transfer large columns (`attributes`, blobs) you never read;
- a covering index can satisfy the query only if it contains every requested column (see [guide 10](10-indexes-query-planning-and-performance.md));
- a view defined with `*` is expanded once at creation time in PostgreSQL and MySQL; new columns do not appear in it later.

PostgreSQL and MySQL (8.0.19+) also accept the standard shorthand `TABLE name`, equivalent to `SELECT * FROM name`:

```sql
TABLE categories ORDER BY category_id LIMIT 3;
```
```text
 category_id |    name     | parent_id
-------------+-------------+-----------
           1 | Electronics |    (null)
           2 | Computers   |         1
           3 | Laptops     |         2
(3 rows)
```

Columns can be qualified with the table name, which is required only when two tables in `FROM` have a column of the same name, but makes every query easier to read once joins appear:

```sql
SELECT products.name, products.price FROM products WHERE products.product_id = 5;
SELECT p.name, p.price FROM products AS p WHERE p.product_id = 5;
```
```text
        name         | price
---------------------+-------
 Mechanical Keyboard | 89.00
(1 row)

        name         | price
---------------------+-------
 Mechanical Keyboard | 89.00
(1 row)
```

### 7.2 Column aliases

An alias renames an output column. `AS` is optional but makes queries easier to read and avoids accidents: a missing comma silently turns the next column into an alias.

```sql
SELECT name product, price AS "Unit price (EUR)", stock AS in_stock
FROM products
WHERE category_id = 4;
```
```text
       product       | Unit price (EUR) | in_stock
---------------------+------------------+----------
 Wireless Mouse      |            29.90 |      150
 Mechanical Keyboard |            89.00 |       60
 USB-C Hub           |            45.50 |       80
(3 rows)
```

```sql
-- A missing comma: "price" becomes the alias of the name column
SELECT sku, name price FROM products WHERE category_id = 4;
```
```text
   sku   |        price
---------+---------------------
 ACC-001 | Wireless Mouse
 ACC-002 | Mechanical Keyboard
 ACC-003 | USB-C Hub
(3 rows)
```

The query ran without error and returned a column called `price` that contains product names. Always write `AS`.

Unquoted aliases follow the identifier rules of [5.3](#53-case-folding-of-identifiers): in PostgreSQL `AS UnitPrice` becomes `unitprice`. Without an alias, each engine invents a column name for an expression:

```sql
SELECT price * 2, upper(name), price FROM products WHERE product_id = 1;
```
```text
 ?column? |    upper     |  price
----------+--------------+---------
  2598.00 | ULTRABOOK 14 | 1299.00
(1 row)
```

MySQL 8.4:

```sql
SELECT price * 2, upper(name), price FROM products WHERE product_id = 1;
```
```text
+-----------+--------------+---------+
| price * 2 | upper(name)  | price   |
+-----------+--------------+---------+
|   2598.00 | ULTRABOOK 14 | 1299.00 |
+-----------+--------------+---------+
```

PostgreSQL names a function call after the function and any other expression `?column?`; MySQL, MariaDB and SQLite use the text of the expression. Application code that reads columns by name needs an explicit alias.

### 7.3 Expressions

Anything that produces a value can appear in the select list: constants, columns, arithmetic, function calls, `CASE`, casts, scalar subqueries.

```sql
SELECT sku,
       name,
       price,
       stock,
       price * stock                       AS stock_value,
       round(price * 1.22, 2)              AS price_with_vat,
       upper(left(sku, 3))                 AS family,
       CASE WHEN stock = 0 THEN 'out'
            WHEN stock < 10 THEN 'low'
            ELSE 'ok' END                  AS stock_level,
       'EUR'                               AS currency
FROM products
WHERE category_id IN (3, 7)
ORDER BY sku;
```
```text
   sku   |       name       |  price  | stock | stock_value | price_with_vat | family | stock_level | currency
---------+------------------+---------+-------+-------------+----------------+--------+-------------+----------
 KIT-001 | Espresso Machine |  399.00 |     8 |     3192.00 |         486.78 | KIT    | low         | EUR
 KIT-002 | Chef Knife       |   59.00 |    30 |     1770.00 |          71.98 | KIT    | ok          | EUR
 KIT-003 | Cast Iron Pan    |   45.00 |    22 |      990.00 |          54.90 | KIT    | ok          | EUR
 LAP-001 | UltraBook 14     | 1299.00 |    12 |    15588.00 |        1584.78 | LAP    | ok          | EUR
 LAP-002 | ProBook 16       | 2199.00 |     5 |    10995.00 |        2682.78 | LAP    | low         | EUR
 LAP-003 | StudentBook 13   |  649.00 |     0 |        0.00 |         791.78 | LAP    | out         | EUR
(6 rows)
```

Arithmetic follows the types of the operands, and integer division is a classic surprise:

```sql
SELECT 7 / 2 AS int_div, 7 % 2 AS modulo, 7.0 / 2 AS num_div, 7 / 2.0 AS also_num, 7::float / 2 AS float_div;
```
```text
 int_div | modulo |      num_div       |      also_num      | float_div
---------+--------+--------------------+--------------------+-----------
       3 |      1 | 3.5000000000000000 | 3.5000000000000000 |       3.5
(1 row)
```

MySQL 8.4 (`/` always returns a decimal; `DIV` is integer division):

```sql
SELECT 7 / 2 AS slash, 7 DIV 2 AS int_div, 7 % 2 AS modulo;
```
```text
+--------+---------+--------+
| slash  | int_div | modulo |
+--------+---------+--------+
| 3.5000 |       3 |      1 |
+--------+---------+--------+
```

SQLite 3.55 behaves like PostgreSQL:

```sql
SELECT 7 / 2 AS int_div, 7.0 / 2 AS real_div;
```
```text
╭─────────┬──────────╮
│ int_div │ real_div │
╞═════════╪══════════╡
│       3 │      3.5 │
╰─────────┴──────────╯
```

So `count_a / count_b` between integers in PostgreSQL or SQLite yields 0 for any ratio below 1. Multiply by `1.0` or cast one operand first.

### 7.4 String concatenation

The standard concatenation operator is `||`. MySQL and MariaDB give `||` its C meaning of logical OR by default (unless `sql_mode` contains `PIPES_AS_CONCAT`, or `ANSI`, or MariaDB's `ORACLE`), so the same query returns something entirely different:

```sql
SELECT name || ' (' || sku || ')' AS label FROM products WHERE category_id = 4 ORDER BY sku;
```
```text
             label
-------------------------------
 Wireless Mouse (ACC-001)
 Mechanical Keyboard (ACC-002)
 USB-C Hub (ACC-003)
(3 rows)
```

MySQL 8.4:

```sql
SELECT name || ' (' || sku || ')' AS label FROM products WHERE category_id = 4 ORDER BY sku;
SHOW WARNINGS;
```
```text
+-------+
| label |
+-------+
|     0 |
|     0 |
|     0 |
+-------+
+---------+------+-------------------------------------------------------------------------------------------------------+
| Level   | Code | Message                                                                                               |
+---------+------+-------------------------------------------------------------------------------------------------------+
| Warning | 1287 | '|| as a synonym for OR' is deprecated and will be removed in a future release. Please use OR instead |
| Warning | 1287 | '|| as a synonym for OR' is deprecated and will be removed in a future release. Please use OR instead |
| Warning | 1287 | '|| as a synonym for OR' is deprecated and will be removed in a future release. Please use OR instead |
| Warning | 1292 | Truncated incorrect DOUBLE value: 'Wireless Mouse'                                                    |
| Warning | 1292 | Truncated incorrect DOUBLE value: ' ('                                                                |
| Warning | 1292 | Truncated incorrect DOUBLE value: 'ACC-001'                                                           |
| Warning | 1292 | Truncated incorrect DOUBLE value: ')'                                                                 |
| Warning | 1292 | Truncated incorrect DOUBLE value: 'Mechanical Keyboard'                                               |
| Warning | 1292 | Truncated incorrect DOUBLE value: 'ACC-002'                                                           |
| Warning | 1292 | Truncated incorrect DOUBLE value: 'USB-C Hub'                                                         |
| Warning | 1292 | Truncated incorrect DOUBLE value: 'ACC-003'                                                           |
+---------+------+-------------------------------------------------------------------------------------------------------+
```

The portable choice is `CONCAT()`, available in all four engines (SQLite since 3.44). Note that `CONCAT` and `||` also differ in their handling of NULL ([10.6](#106-null-in-expressions-and-functions)).

MySQL 8.4:

```sql
SELECT CONCAT(name, ' (', sku, ')') AS label FROM products WHERE category_id = 4 ORDER BY sku;
```
```text
+-------------------------------+
| label                         |
+-------------------------------+
| Wireless Mouse (ACC-001)      |
| Mechanical Keyboard (ACC-002) |
| USB-C Hub (ACC-003)           |
+-------------------------------+
```

### 7.5 Constants, functions and casts in the select list

```sql
SELECT order_id,
       status,
       ordered_at::date                       AS order_date,
       extract(month FROM ordered_at)         AS month,
       CAST(order_id AS text) || '/2026'      AS order_ref,
       shipped_at - ordered_at                AS time_to_ship
FROM orders
WHERE order_id <= 5
ORDER BY order_id;
```
```text
 order_id |  status   | order_date | month | order_ref |  time_to_ship
----------+-----------+------------+-------+-----------+----------------
        1 | delivered | 2026-01-05 |     1 | 1/2026    | 22:48:00
        2 | delivered | 2026-01-17 |     1 | 2/2026    | 1 day 13:50:00
        3 | delivered | 2026-02-02 |     2 | 3/2026    | 1 day 01:55:00
        4 | cancelled | 2026-02-14 |     2 | 4/2026    | (null)
        5 | delivered | 2026-03-01 |     3 | 5/2026    | 1 day 02:30:00
(5 rows)
```

Function names and behaviour are where the engines differ most; [Expressions and built-in functions](05-expressions-and-built-in-functions.md) is the reference.

## 8. DISTINCT and DISTINCT ON

### 8.1 DISTINCT removes duplicate rows

`SELECT DISTINCT` removes duplicate *rows* from the result, comparing all selected columns together. `SELECT ALL` is the default and keeps duplicates; nobody writes it, but it exists.

```sql
SELECT DISTINCT status FROM orders ORDER BY status;
```
```text
  status
-----------
 cancelled
 delivered
 paid
 pending
 shipped
(5 rows)
```

With several columns, a row is a duplicate only if every column matches:

```sql
SELECT DISTINCT customer_id, status
FROM orders
WHERE customer_id IN (1, 2)
ORDER BY customer_id, status;
```
```text
 customer_id |  status
-------------+-----------
           1 | delivered
           1 | pending
           2 | delivered
           2 | paid
(4 rows)
```

A frequent misconception is that `DISTINCT` applies to the first column, or that `DISTINCT(col)` is a function. It is neither: the parentheses below are just an expression in parentheses, and the result is still distinct over *both* columns:

```sql
SELECT DISTINCT(customer_id), status FROM orders WHERE customer_id = 1 ORDER BY 1, 2;
```
```text
 customer_id |  status
-------------+-----------
           1 | delivered
           1 | pending
(2 rows)
```

For "one row per X", use `DISTINCT ON` (next section), `GROUP BY` ([guide 04](04-aggregation-and-grouping.md)) or a window function ([guide 06](06-window-functions-and-ctes.md)).

### 8.2 DISTINCT treats NULLs as equal

For comparison, `NULL = NULL` is not true ([section 10](#10-null-and-three-valued-logic)). For duplicate elimination, SQL treats NULLs as *not distinct* from each other, so all NULLs collapse into one row. Three categories have no parent, and they produce a single NULL:

```sql
SELECT DISTINCT parent_id FROM categories ORDER BY parent_id;
```
```text
 parent_id
-----------
         1
         2
         6
    (null)
(4 rows)
```

The same rule applies to `GROUP BY`, `UNION`, `INTERSECT` and `EXCEPT`. (`UNIQUE` constraints are the exception: by default they treat NULLs as distinct, so a unique column can hold many NULLs; see [guide 02](02-data-types-tables-and-constraints.md).)

### 8.3 DISTINCT versus GROUP BY

`SELECT DISTINCT a, b FROM t` and `SELECT a, b FROM t GROUP BY a, b` return the same rows, and PostgreSQL usually plans them the same way (a hash aggregate or a sort followed by unique). Use `DISTINCT` to say "remove duplicates" and `GROUP BY` when you compute aggregates per group. Removing duplicates is not free: it requires sorting or hashing the entire result before the first row can be returned. When duplicates appear after a join, `DISTINCT` is often a sign that the join is wrong; `EXISTS` is the usual fix ([guide 03](03-joins-set-operations-and-subqueries.md)).

### 8.4 DISTINCT ON (PostgreSQL)

`DISTINCT ON (expr, ...)` is a PostgreSQL extension that keeps *the first row* of each group of rows having equal values of the expressions. "First" is defined by `ORDER BY`, whose leading expressions must match the `DISTINCT ON` expressions. It is the most concise way to answer "the latest/cheapest/largest X per Y".

The most recent order of each customer:

```sql
SELECT DISTINCT ON (customer_id)
       customer_id, order_id, status, ordered_at
FROM orders
ORDER BY customer_id, ordered_at DESC;
```
```text
 customer_id | order_id |  status   |       ordered_at
-------------+----------+-----------+------------------------
           1 |       18 | pending   | 2026-11-20 21:30:00+00
           2 |       15 | paid      | 2026-09-09 08:20:00+00
           3 |       12 | delivered | 2026-07-07 17:30:00+00
           4 |       11 | shipped   | 2026-06-18 13:25:00+00
           5 |       16 | delivered | 2026-10-12 14:00:00+00
           6 |       14 | delivered | 2026-08-21 19:05:00+00
           7 |       17 | cancelled | 2026-10-30 09:45:00+00
           9 |       13 | pending   | 2026-08-03 10:00:00+00
(8 rows)
```

The cheapest product of each category, with the product name as a tie-breaker so the result is deterministic:

```sql
SELECT DISTINCT ON (category_id)
       category_id, name, price
FROM products
WHERE NOT discontinued
ORDER BY category_id, price, name;
```
```text
 category_id |        name        |  price
-------------+--------------------+---------
           3 | UltraBook 14       | 1299.00
           4 | Wireless Mouse     |   29.90
           5 | Bluetooth Speaker  |   79.00
           6 | Desk Lamp          |   35.00
           7 | Cast Iron Pan      |   45.00
           8 | Il Nome della Rosa |   14.50
(6 rows)
```

Rules and pitfalls:

- The `ORDER BY` must start with the `DISTINCT ON` expressions (in any order among themselves), otherwise PostgreSQL refuses the query:

```sql
SELECT DISTINCT ON (customer_id) customer_id, order_id
FROM orders
ORDER BY ordered_at DESC;
```
```text
ERROR:  SELECT DISTINCT ON expressions must match initial ORDER BY expressions
LINE 1: SELECT DISTINCT ON (customer_id) customer_id, order_id
                            ^
```

- Without further `ORDER BY` keys after the `DISTINCT ON` expressions, *which* row of each group you get is unpredictable.
- The final result is sorted by the `DISTINCT ON` keys. To sort it differently (for example, newest order first across all customers), wrap it in a subquery and sort outside.
- `DISTINCT ON` is not in the standard and is not supported by MySQL, MariaDB or SQLite. The portable equivalent uses `ROW_NUMBER()`:

MySQL 8.4:

```sql
SELECT customer_id, order_id, status, ordered_at
FROM (
    SELECT o.*,
           ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY ordered_at DESC) AS rn
    FROM orders AS o
) AS ranked
WHERE rn = 1
ORDER BY customer_id;
```
```text
+-------------+----------+-----------+---------------------+
| customer_id | order_id | status    | ordered_at          |
+-------------+----------+-----------+---------------------+
|           1 |       18 | pending   | 2026-11-20 21:30:00 |
|           2 |       15 | paid      | 2026-09-09 08:20:00 |
|           3 |       12 | delivered | 2026-07-07 17:30:00 |
|           4 |       11 | shipped   | 2026-06-18 13:25:00 |
|           5 |       16 | delivered | 2026-10-12 14:00:00 |
|           6 |       14 | delivered | 2026-08-21 19:05:00 |
|           7 |       17 | cancelled | 2026-10-30 09:45:00 |
|           9 |       13 | pending   | 2026-08-03 10:00:00 |
+-------------+----------+-----------+---------------------+
```

Window functions are covered in [Window functions and CTEs](06-window-functions-and-ctes.md), and the performance of "top N per group" queries in [guide 10](10-indexes-query-planning-and-performance.md).

## 9. Filtering rows with WHERE

`WHERE` takes a boolean condition and keeps the rows for which it evaluates to TRUE. Rows for which it is FALSE *or NULL* are discarded; that second half matters enormously and is the subject of [section 10](#10-null-and-three-valued-logic).

### 9.1 Comparison operators

| Operator | Meaning | Notes |
|---|---|---|
| `=` | equal | a single `=`; `==` works only in SQLite |
| `<>` | not equal | standard |
| `!=` | not equal | accepted by all four engines as a synonym of `<>` |
| `<`, `>`, `<=`, `>=` | ordering | numbers numerically, strings by collation, dates chronologically |
| `IS [NOT] NULL` | null test | the only correct way to test for NULL |
| `IS [NOT] DISTINCT FROM` | NULL-safe (in)equality | [10.7](#107-null-safe-comparison-is-distinct-from) |

```sql
SELECT name, price FROM products WHERE price >= 249 ORDER BY price;
```
```text
            name             |  price
-----------------------------+---------
 Noise-Cancelling Headphones |  249.00
 Espresso Machine            |  399.00
 StudentBook 13              |  649.00
 UltraBook 14                | 1299.00
 ProBook 16                  | 2199.00
(5 rows)
```

```sql
SELECT order_id, status FROM orders WHERE status <> 'delivered' ORDER BY order_id;
```
```text
 order_id |  status
----------+-----------
        4 | cancelled
        6 | shipped
        9 | paid
       11 | shipped
       13 | pending
       15 | paid
       17 | cancelled
       18 | pending
(8 rows)
```

Strings compare according to the column's collation; dates and timestamps compare chronologically, and a string literal is converted to the column's type:

```sql
SELECT order_id, ordered_at FROM orders WHERE ordered_at >= '2026-10-01' ORDER BY ordered_at;
```
```text
 order_id |       ordered_at
----------+------------------------
       16 | 2026-10-12 14:00:00+00
       17 | 2026-10-30 09:45:00+00
       18 | 2026-11-20 21:30:00+00
(3 rows)
```

### 9.2 AND, OR, NOT and their precedence

`NOT` binds tighter than `AND`, which binds tighter than `OR`. Mixing `AND` and `OR` without parentheses is the most common logic bug in `WHERE` clauses. "Orders of customer 1 that are paid or pending" written naively:

```sql
SELECT order_id, customer_id, status
FROM orders
WHERE status = 'paid' OR status = 'pending' AND customer_id = 1
ORDER BY order_id;
```
```text
 order_id | customer_id | status
----------+-------------+---------
        9 |           7 | paid
       15 |           2 | paid
       18 |           1 | pending
(3 rows)
```

That returned paid orders of *every* customer, because it was parsed as `status = 'paid' OR (status = 'pending' AND customer_id = 1)`. With parentheses:

```sql
SELECT order_id, customer_id, status
FROM orders
WHERE (status = 'paid' OR status = 'pending') AND customer_id = 1
ORDER BY order_id;
```
```text
 order_id | customer_id | status
----------+-------------+---------
       18 |           1 | pending
(1 row)
```

`IN` expresses the same thing more clearly and cannot be mis-parenthesized:

```sql
SELECT order_id, customer_id, status
FROM orders
WHERE status IN ('paid', 'pending') AND customer_id = 1
ORDER BY order_id;
```
```text
 order_id | customer_id | status
----------+-------------+---------
       18 |           1 | pending
(1 row)
```

`NOT` negates a condition. With boolean columns you can use the column directly as a condition:

```sql
SELECT name, stock FROM products WHERE NOT discontinued AND stock < 10 ORDER BY name;
```
```text
       name       | stock
------------------+-------
 Espresso Machine |     8
 ProBook 16       |     5
(2 rows)
```

De Morgan's laws are useful when rewriting negations: `NOT (a OR b)` is `NOT a AND NOT b`, and `NOT (a AND b)` is `NOT a OR NOT b`. They hold in three-valued logic too.

MySQL and MariaDB also accept `&&`, `||` and `!` as `AND`, `OR` and `NOT` (all deprecated in MySQL 8), and `XOR`. Avoid them: `||` means concatenation everywhere else ([7.4](#74-string-concatenation)).

### 9.3 BETWEEN

`x BETWEEN a AND b` means `x >= a AND x <= b`: both bounds are **inclusive**.

```sql
SELECT name, price FROM products WHERE price BETWEEN 45 AND 59 ORDER BY price, name;
```
```text
        name        | price
--------------------+-------
 Cast Iron Pan      | 45.00
 USB-C Hub          | 45.50
 Database Internals | 54.99
 Chef Knife         | 59.00
(4 rows)
```

Both 45.00 and 59.00 are included. The bounds must be in ascending order: `BETWEEN 59 AND 45` is `x >= 59 AND x <= 45`, which is never true. PostgreSQL offers `BETWEEN SYMMETRIC`, which swaps the bounds if needed:

```sql
SELECT count(*) AS asymmetric FROM products WHERE price BETWEEN 59 AND 45;
SELECT count(*) AS symmetric  FROM products WHERE price BETWEEN SYMMETRIC 59 AND 45;
```
```text
 asymmetric
------------
          0
(1 row)

 symmetric
-----------
         4
(1 row)
```

**BETWEEN and timestamps.** Inclusive upper bounds are a trap with timestamps. "Orders placed from 1 to 22 March" written with `BETWEEN` and dates:

```sql
SELECT order_id, ordered_at
FROM orders
WHERE ordered_at BETWEEN '2026-03-01' AND '2026-03-22'
ORDER BY ordered_at;
```
```text
 order_id |       ordered_at
----------+------------------------
        5 | 2026-03-01 12:30:00+00
(1 row)
```

Order 6 was placed on 22 March at 09:15, but `'2026-03-22'` means midnight at the *start* of 22 March, so it is excluded. Use a half-open interval (`>=` start, `<` the day after the end), which works for every precision and needs no `23:59:59.999` hacks:

```sql
SELECT order_id, ordered_at
FROM orders
WHERE ordered_at >= '2026-03-01' AND ordered_at < '2026-03-23'
ORDER BY ordered_at;
```
```text
 order_id |       ordered_at
----------+------------------------
        5 | 2026-03-01 12:30:00+00
        6 | 2026-03-22 09:15:00+00
(2 rows)
```

`NOT BETWEEN a AND b` means `x < a OR x > b`.

### 9.4 IN and NOT IN

`x IN (v1, v2, ...)` is shorthand for `x = v1 OR x = v2 OR ...`:

```sql
SELECT name, country FROM customers WHERE country IN ('IT', 'FR', 'ES') ORDER BY country, name;
```
```text
      name      | country
----------------+---------
 Ines García    | ES
 Alice Martin   | FR
 Bruno Rossi    | IT
 Chiara Bianchi | IT
(4 rows)
```

`NOT IN` is the negation. It works as expected as long as neither side contains NULL; with NULLs it is one of SQL's nastiest traps ([10.4](#104-null-in-in-and-not-in)).

```sql
SELECT order_id, status FROM orders WHERE status NOT IN ('delivered', 'cancelled') ORDER BY order_id;
```
```text
 order_id | status
----------+---------
        6 | shipped
        9 | paid
       11 | shipped
       13 | pending
       15 | paid
       18 | pending
(6 rows)
```

`IN` also accepts a subquery, and row values for multi-column membership:

```sql
SELECT name FROM customers
WHERE customer_id IN (SELECT customer_id FROM orders WHERE status = 'paid')
ORDER BY name;

SELECT order_id, product_id, quantity
FROM order_items
WHERE (order_id, product_id) IN ((1, 4), (7, 4), (99, 1));
```
```text
    name
-------------
 Bruno Rossi
 Grace Lee
(2 rows)

 order_id | product_id | quantity
----------+------------+----------
        1 |          4 |        1
        7 |          4 |        2
(2 rows)
```

Subqueries (including `EXISTS`, `ANY` and `ALL`) are covered in [Joins, set operations and subqueries](03-joins-set-operations-and-subqueries.md). Very long `IN` lists built by applications (thousands of values) are better passed as an array (`= ANY($1)` in PostgreSQL) or joined from a temporary table.

### 9.5 LIKE, ILIKE and pattern escaping

`LIKE` matches a string against a pattern in which `%` matches any sequence of characters (including none) and `_` matches exactly one character. The pattern must match the *whole* string.

```sql
SELECT sku, name FROM products WHERE name LIKE '%Book%' ORDER BY sku;
SELECT sku, name FROM products WHERE sku LIKE 'ACC-00_' ORDER BY sku;
```
```text
   sku   |      name
---------+----------------
 LAP-001 | UltraBook 14
 LAP-002 | ProBook 16
 LAP-003 | StudentBook 13
(3 rows)

   sku   |        name
---------+---------------------
 ACC-001 | Wireless Mouse
 ACC-002 | Mechanical Keyboard
 ACC-003 | USB-C Hub
(3 rows)
```

**Case sensitivity** depends on the engine and the collation:

| Engine | `LIKE` is | Case-insensitive alternative |
|---|---|---|
| PostgreSQL | case-sensitive (deterministic collations) | `ILIKE` (extension), `lower(x) LIKE lower(p)`, or the `citext` type |
| MySQL / MariaDB | follows the column collation: the default `utf8mb4_0900_ai_ci` / `utf8mb4_uca1400_ai_ci` is case- **and accent**-insensitive | `COLLATE utf8mb4_bin` (or `_0900_as_cs`) for a sensitive match |
| SQLite | case-insensitive for ASCII letters only (`'a' LIKE 'A'` is true, `'é' LIKE 'É'` is false) | `GLOB` is case-sensitive and uses `*`, `?`, `[...]`; `PRAGMA case_sensitive_like` |
| SQL Server | follows the collation (usually case-insensitive) | `COLLATE ..._CS_AS` |

```sql
SELECT name FROM products WHERE name LIKE '%book%';
SELECT name FROM products WHERE name ILIKE '%book%' ORDER BY name;
```
```text
 name
------
(0 rows)

      name
----------------
 ProBook 16
 StudentBook 13
 UltraBook 14
(3 rows)
```

MySQL 8.4: the same `LIKE` is case-insensitive, and with the accent-insensitive default collation `u` even matches `ü`:

```sql
SELECT name FROM products WHERE name LIKE '%book%' ORDER BY name;
SELECT name FROM customers WHERE name LIKE '%muller%';
SELECT name FROM products WHERE name LIKE '%book%' COLLATE utf8mb4_bin;
```
```text
+----------------+
| name           |
+----------------+
| ProBook 16     |
| StudentBook 13 |
| UltraBook 14   |
+----------------+
+---------------+
| name          |
+---------------+
| Frank Müller  |
+---------------+
```

The third query, with a binary (case-sensitive) collation, returned an empty set, which the `mysql` client prints as nothing at all in batch mode.

SQLite 3.55:

```sql
SELECT name FROM products WHERE name LIKE '%book%' ORDER BY name;
SELECT name FROM products WHERE name GLOB '*Book*' ORDER BY name;
```
```text
╭────────────────╮
│      name      │
╞════════════════╡
│ ProBook 16     │
│ StudentBook 13 │
│ UltraBook 14   │
╰────────────────╯
╭────────────────╮
│      name      │
╞════════════════╡
│ ProBook 16     │
│ StudentBook 13 │
│ UltraBook 14   │
╰────────────────╯
```

**Escaping `%` and `_`.** To match a literal `%` or `_`, precede it with an escape character declared with `ESCAPE`. The standard has *no* default escape character, but PostgreSQL and MySQL use backslash by default, and SQLite has none. Declaring `ESCAPE` explicitly is the portable way:

```sql
SELECT code
FROM (VALUES ('SALE_10'), ('SALE-10'), ('SALEX10'), ('100%'), ('100 pct')) AS t(code)
WHERE code LIKE 'SALE_10';
```
```text
  code
---------
 SALE_10
 SALE-10
 SALEX10
(3 rows)
```

`_` matched any character, so all three `SALE` codes came back. Escaped:

```sql
SELECT code
FROM (VALUES ('SALE_10'), ('SALE-10'), ('SALEX10'), ('100%'), ('100 pct')) AS t(code)
WHERE code LIKE 'SALE!_10' ESCAPE '!'
   OR code LIKE '%!%'      ESCAPE '!';
```
```text
  code
---------
 SALE_10
 100%
(2 rows)
```

When the pattern comes from user input (a search box), escape the escape character first, then `%` and `_`, then wrap with `%`, and pass the result as a parameter; otherwise a user who types `%` matches everything, and a user who types `_` gets surprising results.

**LIKE and indexes.** A pattern with a fixed prefix (`'LAP-%'`) can use a B-tree index (in PostgreSQL, only with the `C` collation or a `text_pattern_ops` index); a leading wildcard (`'%Book%'`) cannot, and needs a trigram index or full-text search. See [guide 10](10-indexes-query-planning-and-performance.md) and [guide 08](08-json-arrays-full-text-and-special-types.md).

**Beyond LIKE.** `SIMILAR TO` (standard, regex-like, rarely used), POSIX regular expressions (`~`, `~*` in PostgreSQL; `REGEXP`/`RLIKE` in MySQL; `REGEXP` in SQLite only with an extension) and `regexp_like` are covered in [Expressions and built-in functions](05-expressions-and-built-in-functions.md).

### 9.6 Filtering on expressions

The condition can be any boolean expression, but note that wrapping a column in a function usually prevents the use of a plain index on that column:

```sql
SELECT name, email FROM customers WHERE lower(email) LIKE 'a%' OR length(name) > 13 ORDER BY name;
SELECT order_id, ordered_at FROM orders WHERE extract(dow FROM ordered_at) IN (0, 6) ORDER BY order_id;
```
```text
      name      |       email
----------------+--------------------
 Alice Martin   | alice@example.com
 Chiara Bianchi | chiara@example.com
(2 rows)

 order_id |       ordered_at
----------+------------------------
        2 | 2026-01-17 18:40:00+00
        4 | 2026-02-14 20:00:00+00
        5 | 2026-03-01 12:30:00+00
        6 | 2026-03-22 09:15:00+00
(4 rows)
```

The second query lists orders placed on a weekend (`dow` is 0 for Sunday and 6 for Saturday, in the session time zone, which is UTC here).

## 10. NULL and three-valued logic

### 10.1 What NULL is

`NULL` is a marker for "no value": unknown (we do not know Hugo's city), not applicable (a cancelled order has no shipping date), or not yet known (a pending order). SQL does not distinguish these meanings. NULL is not zero, not an empty string, not `false`; it is the absence of a value, and it has a few properties that follow from that:

- Any comparison with NULL (`=`, `<>`, `<`, ...) returns NULL (unknown), not TRUE or FALSE.
- Almost any operator or function with a NULL argument returns NULL.
- A condition that evaluates to NULL behaves like FALSE in `WHERE`, `HAVING`, `ON` and `CASE WHEN`, but **like TRUE in `CHECK` constraints** (a check only rejects a row if it evaluates to FALSE).
- NULL has a type in context (a NULL `integer`, a NULL `text`); a bare `NULL` literal has an unknown type until the context decides.

```sql
SELECT NULL = NULL     AS eq,
       NULL <> NULL    AS ne,
       1 = NULL        AS one_eq,
       NULL IS NULL    AS is_null,
       NULL + 1        AS plus,
       'a' || NULL     AS concat;
```
```text
   eq   |   ne   | one_eq | is_null |  plus  | concat
--------+--------+--------+---------+--------+--------
 (null) | (null) | (null) | t       | (null) | (null)
(1 row)
```

Every result is NULL except `IS NULL`. The `(null)` you see is psql's display of NULL; MySQL shows `NULL`, and SQLite (by default) an empty cell.

### 10.2 The truth tables

SQL's logic has three truth values: TRUE, FALSE and UNKNOWN (UNKNOWN is the NULL boolean). The rules are what you get if you read UNKNOWN as "could be either":

- `TRUE AND UNKNOWN` could be TRUE or FALSE, so it is UNKNOWN; `FALSE AND UNKNOWN` is FALSE whatever the unknown is.
- `TRUE OR UNKNOWN` is TRUE whatever the unknown is; `FALSE OR UNKNOWN` is UNKNOWN.
- `NOT UNKNOWN` is UNKNOWN.

Rather than memorizing, let the database compute the tables. This query combines every pair of truth values (the `CROSS JOIN` of a three-row list with itself; joins are explained in [guide 03](03-joins-set-operations-and-subqueries.md)):

```sql
SELECT a, b, a AND b AS "a AND b", a OR b AS "a OR b"
FROM (VALUES (true), (false), (NULL::boolean)) AS x(a)
CROSS JOIN (VALUES (true), (false), (NULL::boolean)) AS y(b);
```
```text
   a    |   b    | a AND b | a OR b
--------+--------+---------+--------
 t      | t      | t       | t
 t      | f      | f       | t
 t      | (null) | (null)  | t
 f      | t      | f       | t
 f      | f      | f       | f
 f      | (null) | f       | (null)
 (null) | t      | (null)  | t
 (null) | f      | f       | (null)
 (null) | (null) | (null)  | (null)
(9 rows)
```

```sql
SELECT a, NOT a AS "NOT a",
       a IS TRUE AS "IS TRUE", a IS NOT TRUE AS "IS NOT TRUE",
       a IS FALSE AS "IS FALSE", a IS UNKNOWN AS "IS UNKNOWN"
FROM (VALUES (true), (false), (NULL::boolean)) AS x(a);
```
```text
   a    | NOT a  | IS TRUE | IS NOT TRUE | IS FALSE | IS UNKNOWN
--------+--------+---------+-------------+----------+------------
 t      | f      | t       | f           | f        | f
 f      | t      | f       | t           | t        | f
 (null) | (null) | f       | t           | f        | t
(3 rows)
```

The `IS [NOT] TRUE`, `IS [NOT] FALSE` and `IS [NOT] UNKNOWN` predicates never return NULL, which makes them useful for collapsing three values into two. `IS UNKNOWN` is supported by PostgreSQL, MySQL and MariaDB; SQLite has `IS TRUE`/`IS FALSE` but not `IS UNKNOWN` (use `IS NULL`).

Summarized:

| AND | TRUE | FALSE | UNKNOWN |
|---|---|---|---|
| **TRUE** | TRUE | FALSE | UNKNOWN |
| **FALSE** | FALSE | FALSE | FALSE |
| **UNKNOWN** | UNKNOWN | FALSE | UNKNOWN |

| OR | TRUE | FALSE | UNKNOWN |
|---|---|---|---|
| **TRUE** | TRUE | TRUE | TRUE |
| **FALSE** | TRUE | FALSE | UNKNOWN |
| **UNKNOWN** | TRUE | UNKNOWN | UNKNOWN |

| x | NOT x |
|---|---|
| TRUE | FALSE |
| FALSE | TRUE |
| UNKNOWN | UNKNOWN |

### 10.3 NULL in WHERE: the missing rows

Because `WHERE` keeps only rows where the condition is TRUE, rows with NULL silently disappear from *both* a condition and its negation. Hugo Silva has no city:

```sql
SELECT count(*) AS total FROM customers;
SELECT count(*) AS in_paris FROM customers WHERE city = 'Paris';
SELECT count(*) AS not_in_paris FROM customers WHERE city <> 'Paris';
```
```text
 total
-------
    10
(1 row)

 in_paris
----------
        1
(1 row)

 not_in_paris
--------------
            8
(1 row)
```

1 + 8 is not 10: Hugo is neither in Paris nor not in Paris, as far as SQL is concerned. To include him in the negation, say so explicitly:

```sql
SELECT name, city FROM customers WHERE city <> 'Paris' OR city IS NULL ORDER BY name;
```
```text
      name      |   city
----------------+-----------
 Bruno Rossi    | Milan
 Chiara Bianchi | Rome
 David Smith    | London
 Eva Novak      | Prague
 Frank Müller   | Berlin
 Grace Lee      | Seattle
 Hugo Silva     | (null)
 Ines García    | Madrid
 Jonas Berg     | Stockholm
(9 rows)
```

`= NULL` never matches anything, even rows that are NULL. The only correct test is `IS NULL`:

```sql
SELECT name FROM customers WHERE city = NULL;
SELECT name FROM customers WHERE city IS NULL;
SELECT order_id, status FROM orders WHERE shipped_at IS NULL ORDER BY order_id;
```
```text
 name
------
(0 rows)

    name
------------
 Hugo Silva
(1 row)

 order_id |  status
----------+-----------
        4 | cancelled
        9 | paid
       13 | pending
       15 | paid
       17 | cancelled
       18 | pending
(6 rows)
```

(Old SQL Server code sometimes relies on `SET ANSI_NULLS OFF`, which made `= NULL` work; it is deprecated. MySQL's `sql_auto_is_null` affects only `WHERE auto_increment_col IS NULL` right after an insert, and is off by default.)

### 10.4 NULL in IN and NOT IN

`x IN (a, b, NULL)` expands to `x = a OR x = b OR x = NULL`. If `x` matches `a` or `b`, the result is TRUE. Otherwise it is `FALSE OR FALSE OR UNKNOWN`, which is UNKNOWN, not FALSE. For `IN` this rarely matters (UNKNOWN and FALSE both reject the row). For `NOT IN` it is a disaster: `NOT UNKNOWN` is UNKNOWN, so **`NOT IN` against a list that contains a NULL is never TRUE**, and returns no rows at all.

```sql
SELECT 3 IN (1, 2, NULL)      AS in_no_match,
       1 IN (1, 2, NULL)      AS in_match,
       3 NOT IN (1, 2, NULL)  AS not_in_no_match,
       1 NOT IN (1, 2, NULL)  AS not_in_match;
```
```text
 in_no_match | in_match | not_in_no_match | not_in_match
-------------+----------+-----------------+--------------
 (null)      | t        | (null)          | f
(1 row)
```

In practice the NULL comes from a subquery. "Leaf categories" are those that are nobody's parent. The query looks obviously right:

```sql
SELECT category_id, name
FROM categories
WHERE category_id NOT IN (SELECT parent_id FROM categories);
```
```text
 category_id | name
-------------+------
(0 rows)
```

No rows, because the top-level categories have `parent_id` NULL, so the subquery's list contains NULL. Two correct versions: exclude the NULLs from the subquery, or use `NOT EXISTS`, which is not affected by NULLs and is the idiom you should reach for by default:

```sql
SELECT category_id, name
FROM categories
WHERE category_id NOT IN (SELECT parent_id FROM categories WHERE parent_id IS NOT NULL)
ORDER BY category_id;

SELECT c.category_id, c.name
FROM categories AS c
WHERE NOT EXISTS (SELECT 1 FROM categories AS child WHERE child.parent_id = c.category_id)
ORDER BY c.category_id;
```
```text
 category_id |    name
-------------+-------------
           3 | Laptops
           4 | Accessories
           5 | Audio
           7 | Kitchen
           8 | Books
(5 rows)

 category_id |    name
-------------+-------------
           3 | Laptops
           4 | Accessories
           5 | Audio
           7 | Kitchen
           8 | Books
(5 rows)
```

The same trap fires if the *left* side is NULL: `NULL NOT IN (1, 2)` is UNKNOWN. And it fires the same way in all four engines, because it is standard behaviour, not a bug. `NOT EXISTS` and anti-joins are covered in [guide 03](03-joins-set-operations-and-subqueries.md).

### 10.5 COALESCE and NULLIF (preview)

Two standard functions convert between NULL and values:

- `COALESCE(a, b, c, ...)` returns the first non-NULL argument (or NULL if all are NULL). Use it to supply a default.
- `NULLIF(a, b)` returns NULL if `a = b`, otherwise `a`. Use it to turn a sentinel value (0, `''`) into NULL, typically to avoid division by zero.

```sql
SELECT name,
       city,
       COALESCE(city, '(unknown)')         AS city_or_default,
       COALESCE(city, country, '??')       AS first_known
FROM customers
WHERE customer_id IN (1, 8);
```
```text
     name     |  city  | city_or_default | first_known
--------------+--------+-----------------+-------------
 Alice Martin | Paris  | Paris           | Paris
 Hugo Silva   | (null) | (unknown)       | PT
(2 rows)
```

```sql
SELECT name, price, stock,
       NULLIF(stock, 0)                    AS stock_or_null,
       round(price / NULLIF(stock, 0), 2)  AS price_per_unit_in_stock
FROM products
WHERE category_id = 3
ORDER BY name;
```
```text
      name      |  price  | stock | stock_or_null | price_per_unit_in_stock
----------------+---------+-------+---------------+-------------------------
 ProBook 16     | 2199.00 |     5 |             5 |                  439.80
 StudentBook 13 |  649.00 |     0 |        (null) |                  (null)
 UltraBook 14   | 1299.00 |    12 |            12 |                  108.25
(3 rows)
```

Engine-specific equivalents exist (`IFNULL(a, b)` in MySQL, MariaDB and SQLite, `ISNULL(a, b)` in SQL Server, `NVL(a, b)` in Oracle and MariaDB), but `COALESCE` is standard, takes any number of arguments, and works everywhere. `CASE`, `COALESCE`, `NULLIF`, `GREATEST` and `LEAST` are covered in detail in [Expressions and built-in functions](05-expressions-and-built-in-functions.md).

### 10.6 NULL in expressions and functions

Arithmetic, comparison and most functions propagate NULL. A few constructs deliberately do not, and they differ between engines:

```sql
SELECT 'Hugo lives in ' || city                AS pipes,
       concat('Hugo lives in ', city)          AS concat_fn,
       concat_ws(', ', name, city, country)    AS concat_ws_fn,
       length(city)                            AS len,
       city IS NULL                            AS is_null
FROM customers WHERE customer_id = 8;
```
```text
 pipes  |   concat_fn    |  concat_ws_fn  |  len   | is_null
--------+----------------+----------------+--------+---------
 (null) | Hugo lives in  | Hugo Silva, PT | (null) | t
(1 row)
```

MySQL 8.4: here `CONCAT` propagates NULL, while `CONCAT_WS` skips NULL arguments:

```sql
SELECT CONCAT('Hugo lives in ', city)        AS concat_fn,
       CONCAT_WS(', ', name, city, country)  AS concat_ws_fn
FROM customers WHERE customer_id = 8;
```
```text
+-----------+----------------+
| concat_fn | concat_ws_fn   |
+-----------+----------------+
| NULL      | Hugo Silva, PT |
+-----------+----------------+
```

| Expression | PostgreSQL | MySQL / MariaDB | SQLite | Standard |
|---|---|---|---|---|
| `'a' \|\| NULL` | NULL | (`\|\|` is OR) | NULL | NULL |
| `concat('a', NULL)` | `'a'` | NULL | `'a'` | (not standard) |
| `concat_ws(',', 'a', NULL)` | `'a'` | `'a'` | `'a'` | (not standard) |
| `NULL + 1` | NULL | NULL | NULL | NULL |
| `count(col)` | counts non-NULL | same | same | same |
| `sum(col)` over only NULLs | NULL | NULL | NULL | NULL |

Aggregate functions ignore NULLs (`count(city)` is 9 while `count(*)` is 10); see [Aggregation and grouping](04-aggregation-and-grouping.md).

```sql
SELECT count(*) AS all_customers, count(city) AS with_city FROM customers;
SELECT count(*) AS all_orders, count(shipped_at) AS shipped FROM orders;
```
```text
 all_customers | with_city
---------------+-----------
            10 |         9
(1 row)

 all_orders | shipped
------------+---------
         18 |      12
(1 row)
```

**Oracle note.** Oracle Database treats the empty string `''` as NULL, so `'' IS NULL` is true and `length('')` is NULL there. No other engine in this series does that, which makes code that relies on `''` versus NULL non-portable to Oracle:

```sql
-- Oracle Database 23ai (not run)
SELECT CASE WHEN '' IS NULL THEN 'empty string is NULL' END AS oracle FROM dual;
```

### 10.7 NULL-safe comparison: IS DISTINCT FROM

Sometimes you want NULL to compare equal to NULL, for example when checking whether a value changed (`old.city` versus `new.city`), or when joining on nullable columns. The standard operator is `IS [NOT] DISTINCT FROM`, which treats NULL as an ordinary, comparable value and always returns TRUE or FALSE:

```sql
SELECT a, b,
       a = b                        AS "=",
       a IS NOT DISTINCT FROM b     AS "IS NOT DISTINCT FROM",
       a <> b                       AS "<>",
       a IS DISTINCT FROM b         AS "IS DISTINCT FROM"
FROM (VALUES (1, 1), (1, 2), (1, NULL), (NULL, NULL)) AS t(a, b);
```
```text
   a    |   b    |   =    | IS NOT DISTINCT FROM |   <>   | IS DISTINCT FROM
--------+--------+--------+----------------------+--------+------------------
      1 |      1 | t      | t                    | f      | f
      1 |      2 | f      | f                    | t      | t
      1 | (null) | (null) | f                    | (null) | t
 (null) | (null) | (null) | t                    | (null) | f
(4 rows)
```

"Customers who are not in Paris, counting unknown cities as not Paris" becomes a single predicate:

```sql
SELECT count(*) FROM customers WHERE city IS DISTINCT FROM 'Paris';
```
```text
 count
-------
     9
(1 row)
```

| Engine | NULL-safe equality | NULL-safe inequality |
|---|---|---|
| Standard, PostgreSQL, SQLite (3.39+), SQL Server 2022+, Oracle 23ai | `a IS NOT DISTINCT FROM b` | `a IS DISTINCT FROM b` |
| MySQL, MariaDB | `a <=> b` | `NOT (a <=> b)` |
| SQLite (all versions) | `a IS b` | `a IS NOT b` |

MySQL 8.4 does not understand `IS DISTINCT FROM`; it has the "spaceship" operator instead:

```sql
SELECT 1 <=> 1 AS a, 1 <=> NULL AS b, NULL <=> NULL AS c;
SELECT count(*) FROM customers WHERE NOT (city <=> 'Paris');
```
```text
+---+---+---+
| a | b | c |
+---+---+---+
| 1 | 0 | 1 |
+---+---+---+
+----------+
| count(*) |
+----------+
|        9 |
+----------+
```

SQLite 3.55 supports both its own `IS` and the standard spelling:

```sql
SELECT NULL IS NULL AS a, 1 IS NOT NULL AS b, 1 IS DISTINCT FROM NULL AS c;
```
```text
╭───┬───┬───╮
│ a │ b │ c │
╞═══╪═══╪═══╡
│ 1 │ 1 │ 1 │
╰───┴───┴───╯
```

Note that in PostgreSQL `IS DISTINCT FROM` usually cannot use an index the way `=` can; on large tables, prefer `col = $1 OR (col IS NULL AND $1 IS NULL)` style rewrites only when the plan shows it matters.

### 10.8 Practical rules for NULL

1. Declare columns `NOT NULL` unless there is a real reason for "no value" ([guide 02](02-data-types-tables-and-constraints.md)). Every nullable column is a three-valued-logic question in every query that touches it.
2. Test with `IS NULL` / `IS NOT NULL`, never `= NULL`.
3. When negating a condition on a nullable column, ask "and what about NULL?" and add `OR col IS NULL` or use `IS DISTINCT FROM`.
4. Prefer `NOT EXISTS` to `NOT IN (subquery)`.
5. Remember that NULLs are equal for `DISTINCT`, `GROUP BY` and set operators, unequal for `=`, and (by default) distinct for `UNIQUE`.
6. Use `COALESCE` for display defaults, `NULLIF` to neutralize sentinels.
7. Remember that sort position of NULLs differs between engines ([11.3](#113-where-do-nulls-go-nulls-first-and-nulls-last)).

## 11. Sorting with ORDER BY

A query result has no defined order unless the outermost query has an `ORDER BY`. Whatever order you observe without one (often insertion order or primary-key order on a small table) is an accident of the current physical plan. It can change when the table grows, after an `UPDATE`, when a parallel plan is chosen, or after an upgrade.

### 11.1 Sort keys and direction

`ASC` (ascending, the default) and `DESC` apply to each key separately. Later keys break ties left by earlier ones:

```sql
SELECT department, name, salary
FROM employees
ORDER BY department, salary DESC, name;
```
```text
 department  |      name      |  salary
-------------+----------------+-----------
 Engineering | Marco Greco    | 120000.00
 Engineering | Giulia Costa   |  95000.00
 Engineering | Paolo Ricci    |  95000.00
 Engineering | Nicola Fontana |  78000.00
 Engineering | Luca Romano    |  72000.00
 Management  | Sofia Conti    | 150000.00
 Sales       | Laura Ferri    | 105000.00
 Sales       | Anna Marino    |  68000.00
 Sales       | Matteo Galli   |  61000.00
 Support     | Elena Bruno    |  70000.00
 Support     | Davide Moretti |  52000.00
 Support     | Sara Lombardi  |  52000.00
(12 rows)
```

Departments are ascending; within a department, salaries descending; within equal salaries (Paolo and Giulia, Davide and Sara), names ascending. A common mistake is writing `ORDER BY department, salary DESC` and believing `DESC` applies to both keys.

### 11.2 Ordering by expressions, aliases, positions and hidden columns

The sort key can be a column that is not selected (unless `DISTINCT` is used, [6.6](#66-distinct-and-order-by)), an alias, an expression, or the 1-based position of an output column:

```sql
SELECT name, price, stock, price * stock AS stock_value
FROM products
WHERE category_id IN (4, 5)
ORDER BY stock_value DESC;
```
```text
            name             | price  | stock | stock_value
-----------------------------+--------+-------+-------------
 Noise-Cancelling Headphones | 249.00 |    25 |     6225.00
 Mechanical Keyboard         |  89.00 |    60 |     5340.00
 Wireless Mouse              |  29.90 |   150 |     4485.00
 USB-C Hub                   |  45.50 |    80 |     3640.00
 Bluetooth Speaker           |  79.00 |    40 |     3160.00
(5 rows)
```

```sql
SELECT name, length(name)
FROM categories
ORDER BY 2 DESC, 1;
```
```text
    name     | length
-------------+--------
 Accessories |     11
 Electronics |     11
 Computers   |      9
 Kitchen     |      7
 Laptops     |      7
 Audio       |      5
 Books       |      5
 Home        |      4
(8 rows)
```

Positional references are handy interactively but fragile in saved code: adding a column to the select list silently changes the sort. They were deprecated in SQL-92 and removed from the SQL:1999 standard, though every engine still supports them.

Expressions let you define a custom order. Orders in workflow order, with a `CASE` that maps each status to a rank:

```sql
SELECT order_id, status
FROM orders
WHERE customer_id IN (1, 7)
ORDER BY CASE status
           WHEN 'pending'   THEN 1
           WHEN 'paid'      THEN 2
           WHEN 'shipped'   THEN 3
           WHEN 'delivered' THEN 4
           ELSE 5
         END,
         order_id;
```
```text
 order_id |  status
----------+-----------
       18 | pending
        9 | paid
        1 | delivered
        3 | delivered
       10 | delivered
       17 | cancelled
(6 rows)
```

(PostgreSQL also has `array_position(ARRAY['pending','paid',...], status)`, and MySQL has `FIELD(status, 'pending', 'paid', ...)`. An enum type or a lookup table with a `sort_order` column is the cleaner design.)

Boolean expressions sort `false` before `true`, which is a compact way to push some rows to the end:

```sql
SELECT name, stock, discontinued
FROM products
WHERE category_id = 3
ORDER BY discontinued, stock DESC;
```
```text
      name      | stock | discontinued
----------------+-------+--------------
 UltraBook 14   |    12 | f
 ProBook 16     |     5 | f
 StudentBook 13 |     0 | t
(3 rows)
```

### 11.3 Where do NULLs go: NULLS FIRST and NULLS LAST

Engines disagree on where NULLs sort by default:

| Engine | NULL is treated as | `ASC` | `DESC` | `NULLS FIRST` / `NULLS LAST` |
|---|---|---|---|---|
| PostgreSQL, Oracle | larger than any value | NULLs last | NULLs first | supported |
| MySQL, MariaDB | smaller than any value | NULLs first | NULLs last | **not supported** |
| SQLite | smaller than any value | NULLs first | NULLs last | supported (3.30+) |
| SQL Server | smaller than any value | NULLs first | NULLs last | not supported |

The standard leaves the default implementation-defined and provides `NULLS FIRST` / `NULLS LAST` to make it explicit:

```sql
SELECT order_id, shipped_at FROM orders WHERE order_id <= 9 ORDER BY shipped_at DESC;
SELECT order_id, shipped_at FROM orders WHERE order_id <= 9 ORDER BY shipped_at DESC NULLS LAST;
```
```text
 order_id |       shipped_at
----------+------------------------
        9 | (null)
        4 | (null)
        8 | 2026-04-30 08:00:00+00
        7 | 2026-04-11 09:10:00+00
        6 | 2026-03-24 11:20:00+00
        5 | 2026-03-02 15:00:00+00
        3 | 2026-02-03 10:00:00+00
        2 | 2026-01-19 08:30:00+00
        1 | 2026-01-06 09:00:00+00
(9 rows)

 order_id |       shipped_at
----------+------------------------
        8 | 2026-04-30 08:00:00+00
        7 | 2026-04-11 09:10:00+00
        6 | 2026-03-24 11:20:00+00
        5 | 2026-03-02 15:00:00+00
        3 | 2026-02-03 10:00:00+00
        2 | 2026-01-19 08:30:00+00
        1 | 2026-01-06 09:00:00+00
        4 | (null)
        9 | (null)
(9 rows)
```

MySQL 8.4 puts NULLs first in ascending order:

```sql
SELECT order_id, shipped_at FROM orders WHERE order_id <= 9 ORDER BY shipped_at;
```
```text
+----------+---------------------+
| order_id | shipped_at          |
+----------+---------------------+
|        4 | NULL                |
|        9 | NULL                |
|        1 | 2026-01-06 09:00:00 |
|        2 | 2026-01-19 08:30:00 |
|        3 | 2026-02-03 10:00:00 |
|        5 | 2026-03-02 15:00:00 |
|        6 | 2026-03-24 11:20:00 |
|        7 | 2026-04-11 09:10:00 |
|        8 | 2026-04-30 08:00:00 |
+----------+---------------------+
```

Without `NULLS LAST`, sort on a boolean "is null" expression first. `shipped_at IS NULL` is 0 for shipped orders and 1 for the others, so they go last:

```sql
SELECT order_id, shipped_at FROM orders WHERE order_id <= 9 ORDER BY shipped_at IS NULL, shipped_at;
```
```text
+----------+---------------------+
| order_id | shipped_at          |
+----------+---------------------+
|        1 | 2026-01-06 09:00:00 |
|        2 | 2026-01-19 08:30:00 |
|        3 | 2026-02-03 10:00:00 |
|        5 | 2026-03-02 15:00:00 |
|        6 | 2026-03-24 11:20:00 |
|        7 | 2026-04-11 09:10:00 |
|        8 | 2026-04-30 08:00:00 |
|        4 | NULL                |
|        9 | NULL                |
+----------+---------------------+
```

This idiom works in every engine. In PostgreSQL, if a query sorts with an explicit `NULLS` option that differs from an index's ordering, the index cannot provide the order; create the index with the same option (`CREATE INDEX ... (shipped_at DESC NULLS LAST)`), see [guide 10](10-indexes-query-planning-and-performance.md).

### 11.4 Collation and the order of strings

Strings are sorted according to a *collation*: a set of rules for comparing characters, which decides whether upper case comes before lower case, where accented letters go, and whether punctuation is ignored. The same data sorts differently with different collations:

```sql
SELECT w AS default_collation
FROM (VALUES ('apple'), ('Banana'), ('banana'), ('Éclair'), ('eclair'), ('Zebra'), ('_under'), ('10'), ('9')) AS t(w)
ORDER BY w;
```
```text
 default_collation
-------------------
 10
 9
 Banana
 Zebra
 _under
 apple
 banana
 eclair
 Éclair
(9 rows)
```

```sql
SELECT w AS icu_collation
FROM (VALUES ('apple'), ('Banana'), ('banana'), ('Éclair'), ('eclair'), ('Zebra'), ('_under'), ('10'), ('9')) AS t(w)
ORDER BY w COLLATE "und-x-icu";
```
```text
 icu_collation
---------------
 _under
 10
 9
 apple
 banana
 Banana
 eclair
 Éclair
 Zebra
(9 rows)
```

```sql
SELECT datcollate, datlocprovider FROM pg_database WHERE datname = current_database();
```
```text
 datcollate | datlocprovider
------------+----------------
 en_US.utf8 | c
(1 row)
```

The first result is a byte-order sort: all upper-case ASCII letters before all lower-case ones, `_` between them, and `É` (a two-byte UTF-8 sequence starting with `0xC3`) after `z`. That is surprising, because the database default is `en_US.utf8`, a locale that on most Linux systems sorts in dictionary order. The reason is the server image used here: it is built on Alpine Linux, whose C library (musl) does not implement locale-aware collation, so every `libc` locale sorts like `C`. (`datlocprovider = c` means the `libc` provider.) The same database on Debian or Red Hat, whose glibc implements the locale, would sort in dictionary order instead, comparing letters while ignoring case and accents first. The ICU collation in the second query gives linguistic order on every platform: case and accents are secondary differences, `_` (punctuation) and digits come first. In both results `'10'` sorts before `'9'`: these are strings, compared character by character. Store numbers in numeric columns.

The lesson: the sort order of text depends on the collation *and* on the library that implements it. Choose a collation explicitly when it matters (PostgreSQL's ICU and `builtin` providers behave the same on every operating system), and never assume that two servers sort text identically.

Collation facts per engine:

| Engine | Default | Notes |
|---|---|---|
| PostgreSQL | chosen at `initdb`/`CREATE DATABASE` (`libc`, `icu` or `builtin` provider) | `COLLATE "C"` is fastest; ICU collations (`"und-x-icu"`, `"en-x-icu"`) are portable across OSes; glibc upgrades can change libc collation order and corrupt indexes on text (reindex after OS upgrades) |
| MySQL 8.4 | `utf8mb4_0900_ai_ci` | accent- and case-insensitive: `'banana' = 'Banana'` is true, so they tie when sorting |
| MariaDB 11.4 | `utf8mb4_uca1400_ai_ci` | same idea, newer Unicode version |
| SQLite | `BINARY` (byte order) | built-ins: `BINARY`, `NOCASE` (ASCII only), `RTRIM`; others via extensions |

MySQL 8.4, with the default accent- and case-insensitive collation and with a binary one. Note that in the first result, `Banana`/`banana` and `eclair`/`Éclair` are *equal* as far as the sort is concerned, so their relative order is not guaranteed:

```sql
SELECT w AS ai_ci
FROM (VALUES ROW('apple'), ROW('Banana'), ROW('banana'), ROW('Éclair'), ROW('eclair'), ROW('Zebra'), ROW('_under')) AS t(w)
ORDER BY w;
SELECT w AS bin
FROM (VALUES ROW('apple'), ROW('Banana'), ROW('banana'), ROW('Éclair'), ROW('eclair'), ROW('Zebra'), ROW('_under')) AS t(w)
ORDER BY w COLLATE utf8mb4_bin;
```
```text
+---------+
| ai_ci   |
+---------+
| _under  |
| apple   |
| Banana  |
| banana  |
| Éclair  |
| eclair  |
| Zebra   |
+---------+
+---------+
| bin     |
+---------+
| Banana  |
| Zebra   |
| _under  |
| apple   |
| banana  |
| eclair  |
| Éclair  |
+---------+
```

SQLite 3.55, `BINARY` by default, `NOCASE` on request:

```sql
WITH t(w) AS (VALUES ('apple'), ('Banana'), ('banana'), ('Éclair'), ('eclair'), ('Zebra'), ('_under'))
SELECT w AS binary_order, (SELECT group_concat(w, ' ') FROM (SELECT w FROM t ORDER BY w COLLATE NOCASE)) AS nocase_order
FROM t
ORDER BY w;
```
```text
╭──────────────┬────────────────────────────────────────────────╮
│ binary_order │                  nocase_order                  │
╞══════════════╪════════════════════════════════════════════════╡
│ Banana       │ _under apple Banana banana eclair Zebra Éclair │
│ Zebra        │ _under apple Banana banana eclair Zebra Éclair │
│ _under       │ _under apple Banana banana eclair Zebra Éclair │
│ apple        │ _under apple Banana banana eclair Zebra Éclair │
│ banana       │ _under apple Banana banana eclair Zebra Éclair │
│ eclair       │ _under apple Banana banana eclair Zebra Éclair │
│ Éclair       │ _under apple Banana banana eclair Zebra Éclair │
╰──────────────┴────────────────────────────────────────────────╯
```

Collations affect not only `ORDER BY` but also `=`, `LIKE`, `DISTINCT`, `GROUP BY`, unique constraints and index usage. Details are in [Data types, tables and constraints](02-data-types-tables-and-constraints.md) and [Dialects compared and portability](14-dialects-compared-and-portability.md).

### 11.5 Deterministic order and tie-breakers

If the sort keys do not identify rows uniquely, rows with equal keys come back in an unspecified order, and that order can differ between executions. This matters most with `LIMIT` and pagination, where it causes rows to appear twice or never. Two pairs of employees share a salary:

```sql
SELECT employee_id, name, salary FROM employees ORDER BY salary LIMIT 3;
```
```text
 employee_id |      name      |  salary
-------------+----------------+----------
          11 | Sara Lombardi  | 52000.00
          10 | Davide Moretti | 52000.00
           8 | Matteo Galli   | 61000.00
(3 rows)
```

Which of Davide and Sara comes first is not defined by this query. Adding a unique column as the last key makes the order total, and the result reproducible:

```sql
SELECT employee_id, name, salary FROM employees ORDER BY salary, employee_id LIMIT 3;
```
```text
 employee_id |      name      |  salary
-------------+----------------+----------
          10 | Davide Moretti | 52000.00
          11 | Sara Lombardi  | 52000.00
           8 | Matteo Galli   | 61000.00
(3 rows)
```

**Rule:** whenever you sort for display or paging, end the `ORDER BY` with a key (usually the primary key).

### 11.6 ORDER BY in subqueries and views

An `ORDER BY` in a subquery, CTE or view does not guarantee the order of the outer query. The outer query (a join, a `GROUP BY`, a `DISTINCT`) may reorder rows freely. Put the `ORDER BY` in the outermost query. The one meaningful use of an inner `ORDER BY` is together with `LIMIT` (to choose *which* rows), or inside an aggregate whose result depends on order (`string_agg(x, ',' ORDER BY x)`, [guide 04](04-aggregation-and-grouping.md)). SQL Server even rejects `ORDER BY` in a view or subquery without `TOP`/`OFFSET`.

### 11.7 Sorting cost

Sorting needs the whole input before the first row can be returned (except when a top-N heap is used with `LIMIT`, or when an index already delivers rows in order). PostgreSQL sorts in memory up to `work_mem` and spills to disk beyond that. An index on the sort key can eliminate the sort entirely, which is the basis of fast pagination ([12.5](#125-keyset-pagination-preview)). See [guide 10](10-indexes-query-planning-and-performance.md).

## 12. LIMIT, OFFSET, FETCH FIRST and pagination

### 12.1 The syntaxes

Limiting the number of rows was implemented by every vendor before it was standardized, so there are several spellings:

| Syntax | Standard | PostgreSQL | MySQL 8.4 | MariaDB 11.4 | SQLite | SQL Server | Oracle |
|---|---|---|---|---|---|---|---|
| `LIMIT n` | no | yes | yes | yes | yes | no | no |
| `LIMIT n OFFSET m` | no | yes | yes | yes | yes | no | no |
| `LIMIT m, n` | no | no | yes | yes | yes | no | no |
| `OFFSET m ROWS FETCH FIRST n ROWS ONLY` | SQL:2008 | yes | no | yes | no | yes (requires `ORDER BY`) | 12c+ |
| `FETCH FIRST n ROWS WITH TIES` | SQL:2008 | yes (13+) | no | yes (10.6+) | no | no (`TOP n WITH TIES`) | 12c+ |
| `FETCH FIRST n PERCENT ROWS ONLY` | SQL:2008 | no | no | no | no | `TOP n PERCENT` | 12c+ |
| `TOP n` | no | no | no | no | no | yes | no |

`FIRST` and `NEXT` are synonyms, as are `ROW` and `ROWS`; the forms exist so the clause reads naturally (`OFFSET 10 ROWS FETCH NEXT 10 ROWS ONLY`).

The five most expensive products, both ways:

```sql
SELECT name, price FROM products ORDER BY price DESC LIMIT 5;
```
```text
            name             |  price
-----------------------------+---------
 ProBook 16                  | 2199.00
 UltraBook 14                | 1299.00
 StudentBook 13              |  649.00
 Espresso Machine            |  399.00
 Noise-Cancelling Headphones |  249.00
(5 rows)
```

```sql
SELECT name, price FROM products ORDER BY price DESC FETCH FIRST 5 ROWS ONLY;
```
```text
            name             |  price
-----------------------------+---------
 ProBook 16                  | 2199.00
 UltraBook 14                | 1299.00
 StudentBook 13              |  649.00
 Espresso Machine            |  399.00
 Noise-Cancelling Headphones |  249.00
(5 rows)
```

The next five (rows 6 to 10):

```sql
SELECT name, price FROM products ORDER BY price DESC, product_id LIMIT 5 OFFSET 5;
SELECT name, price FROM products ORDER BY price DESC, product_id OFFSET 5 ROWS FETCH NEXT 5 ROWS ONLY;
```
```text
        name         | price
---------------------+-------
 Mechanical Keyboard | 89.00
 Bluetooth Speaker   | 79.00
 Chef Knife          | 59.00
 Database Internals  | 54.99
 USB-C Hub           | 45.50
(5 rows)

        name         | price
---------------------+-------
 Mechanical Keyboard | 89.00
 Bluetooth Speaker   | 79.00
 Chef Knife          | 59.00
 Database Internals  | 54.99
 USB-C Hub           | 45.50
(5 rows)
```

MySQL's `LIMIT offset, count` puts the offset *first*, which is easy to get backwards:

MySQL 8.4:

```sql
SELECT name, price FROM products ORDER BY price DESC, product_id LIMIT 5, 2;
```
```text
+---------------------+-------+
| name                | price |
+---------------------+-------+
| Mechanical Keyboard | 89.00 |
| Bluetooth Speaker   | 79.00 |
+---------------------+-------+
```

For comparison, SQL Server and Oracle (not run here):

```sql
-- SQL Server 2025 (not run)
SELECT TOP (5) name, price FROM products ORDER BY price DESC;
SELECT name, price FROM products ORDER BY price DESC OFFSET 5 ROWS FETCH NEXT 5 ROWS ONLY;

-- Oracle Database 23ai (not run)
SELECT name, price FROM products ORDER BY price DESC FETCH FIRST 5 ROWS ONLY;
SELECT name, price FROM products ORDER BY price DESC FETCH FIRST 20 PERCENT ROWS ONLY;
```

In PostgreSQL, `LIMIT ALL` and `LIMIT NULL` mean "no limit", which is convenient when the limit comes from a parameter that may be absent.

### 12.2 LIMIT without ORDER BY

`LIMIT` picks *the first n rows of the result*. Without `ORDER BY`, "first" has no meaning, and you get whichever n rows the plan produces first. That is acceptable for a quick look at a table (`SELECT * FROM t LIMIT 5`), never for application logic. The same applies when the `ORDER BY` has ties at the cut-off point ([11.5](#115-deterministic-order-and-tie-breakers)).

### 12.3 FETCH FIRST ... WITH TIES

`WITH TIES` returns the first n rows *plus* any further rows that tie with the last one on the `ORDER BY` keys. It answers questions like "the four highest-paid employees, including anyone who earns the same as the fourth":

```sql
SELECT name, salary FROM employees ORDER BY salary DESC FETCH FIRST 4 ROWS ONLY;
SELECT name, salary FROM employees ORDER BY salary DESC FETCH FIRST 4 ROWS WITH TIES;
```
```text
    name     |  salary
-------------+-----------
 Sofia Conti | 150000.00
 Marco Greco | 120000.00
 Laura Ferri | 105000.00
 Paolo Ricci |  95000.00
(4 rows)

     name     |  salary
--------------+-----------
 Sofia Conti  | 150000.00
 Marco Greco  | 120000.00
 Laura Ferri  | 105000.00
 Paolo Ricci  |  95000.00
 Giulia Costa |  95000.00
(5 rows)
```

With `ONLY`, which of Paolo and Giulia is returned is arbitrary; with `WITH TIES`, both are. `WITH TIES` requires an `ORDER BY` (it defines what a tie is), and should *not* include a unique tie-breaker, which would eliminate all ties:

```sql
SELECT name, salary FROM employees ORDER BY salary DESC FETCH FIRST 4 ROWS WITH TIES;
SELECT name, salary FROM employees FETCH FIRST 4 ROWS WITH TIES;
```
```text
     name     |  salary
--------------+-----------
 Sofia Conti  | 150000.00
 Marco Greco  | 120000.00
 Laura Ferri  | 105000.00
 Paolo Ricci  |  95000.00
 Giulia Costa |  95000.00
(5 rows)

ERROR:  WITH TIES cannot be specified without ORDER BY clause
LINE 1: ...CT name, salary FROM employees FETCH FIRST 4 ROWS WITH TIES;
                                                             ^
```

MariaDB 11.4 supports the same clause:

```sql
SELECT name, salary FROM employees ORDER BY salary DESC FETCH FIRST 4 ROWS WITH TIES;
```
```text
+--------------+-----------+
| name         | salary    |
+--------------+-----------+
| Sofia Conti  | 150000.00 |
| Marco Greco  | 120000.00 |
| Laura Ferri  | 105000.00 |
| Paolo Ricci  |  95000.00 |
| Giulia Costa |  95000.00 |
+--------------+-----------+
```

In MySQL and SQLite, use `RANK()` in a subquery: `WHERE rnk <= 4` over `RANK() OVER (ORDER BY salary DESC)` ([guide 06](06-window-functions-and-ctes.md)).

### 12.4 The cost and instability of OFFSET

`OFFSET 10000 LIMIT 20` does not jump to row 10,000: the engine must produce and discard 10,000 rows first, so each page is slower than the previous one. Worse, if rows are inserted or deleted between two page requests, rows shift across page boundaries and the user sees duplicates or misses rows. `OFFSET` pagination is fine for small result sets and for "jump to page N" interfaces over static data; for feeds, infinite scrolling, APIs and batch processing, use keyset pagination.

### 12.5 Keyset pagination (preview)

Keyset pagination (also called the "seek method") remembers the sort key of the last row of the current page and asks for rows *after* it. With an index on the sort keys, every page costs the same, however deep, and concurrent inserts do not shift pages.

Orders, newest first, three per page. Page 1:

```sql
SELECT order_id, ordered_at, status
FROM orders
ORDER BY ordered_at DESC, order_id DESC
LIMIT 3;
```
```text
 order_id |       ordered_at       |  status
----------+------------------------+-----------
       18 | 2026-11-20 21:30:00+00 | pending
       17 | 2026-10-30 09:45:00+00 | cancelled
       16 | 2026-10-12 14:00:00+00 | delivered
(3 rows)
```

The last row of page 1 is `(2026-09-09 08:20:00+00, 15)`. Page 2 asks for the rows that come after it in the sort order, using a *row value comparison*:

```sql
SELECT order_id, ordered_at, status
FROM orders
WHERE (ordered_at, order_id) < ('2026-09-09 08:20:00+00', 15)
ORDER BY ordered_at DESC, order_id DESC
LIMIT 3;
```
```text
 order_id |       ordered_at       |  status
----------+------------------------+-----------
       14 | 2026-08-21 19:05:00+00 | delivered
       13 | 2026-08-03 10:00:00+00 | pending
       12 | 2026-07-07 17:30:00+00 | delivered
(3 rows)
```

`(a, b) < (x, y)` means `a < x OR (a = x AND b < y)`, exactly the lexicographic order of the `ORDER BY`. The tie-breaker (`order_id`) is essential: without it, rows sharing the last timestamp would be skipped. Row value comparisons work in PostgreSQL, MySQL, MariaDB and SQLite (3.15+); for engines that lack them, expand to the `OR` form. In an application, the values come from the previous page and are passed as parameters. Indexing for keyset pagination, mixed sort directions, and "previous page" queries are covered in [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md).

The same page 2 in SQLite 3.55 (timestamps are stored as text there):

```sql
SELECT order_id, ordered_at, status
FROM orders
WHERE (ordered_at, order_id) < ('2026-09-09 08:20:00', 15)
ORDER BY ordered_at DESC, order_id DESC
LIMIT 3;
```
```text
╭──────────┬─────────────────────┬───────────╮
│ order_id │     ordered_at      │  status   │
╞══════════╪═════════════════════╪═══════════╡
│       14 │ 2026-08-21 19:05:00 │ delivered │
│       13 │ 2026-08-03 10:00:00 │ pending   │
│       12 │ 2026-07-07 17:30:00 │ delivered │
╰──────────┴─────────────────────┴───────────╯
```

## 13. VALUES lists and SELECT without FROM

### 13.1 SELECT without FROM

A `SELECT` with only a select list evaluates expressions once and returns one row. It is the quickest way to test an expression or a function:

```sql
SELECT 2 + 3 * 4 AS arithmetic, upper('shop') AS fn, current_date >= DATE '2026-01-01' AS this_year;
```
```text
 arithmetic |  fn  | this_year
------------+------+-----------
         14 | SHOP | t
(1 row)
```

`FROM` is optional in PostgreSQL, MySQL, MariaDB, SQLite and SQL Server. Oracle required `FROM dual` (a one-row dummy table) until 23ai, which made `FROM` optional; MySQL and MariaDB accept `FROM DUAL` for compatibility:

MySQL 8.4:

```sql
SELECT 2 + 3 * 4 AS arithmetic FROM DUAL;
```
```text
+------------+
| arithmetic |
+------------+
|         14 |
+------------+
```

A `WHERE` clause without `FROM` is allowed too; it decides whether the single row is returned, which is occasionally useful in `INSERT ... SELECT ... WHERE NOT EXISTS (...)` patterns ([guide 07](07-modifying-data.md)):

```sql
SELECT 'yes' AS answer WHERE EXISTS (SELECT 1 FROM orders WHERE status = 'pending');
SELECT 'yes' AS answer WHERE 1 = 0;
```
```text
 answer
--------
 yes
(1 row)

 answer
--------
(0 rows)
```

### 13.2 VALUES as a standalone query

`VALUES` builds a table from literal rows. In the standard and in PostgreSQL it is a complete query by itself, and it accepts `ORDER BY`, `LIMIT` and `OFFSET`:

```sql
VALUES (1, 'pending'), (2, 'paid'), (3, 'shipped')
ORDER BY 1 DESC
LIMIT 2;
```
```text
 column1 | column2
---------+---------
       3 | shipped
       2 | paid
(2 rows)
```

The columns are named `column1`, `column2`, ... in PostgreSQL and SQLite. All rows must have the same number of columns, and the values of each column must have a common type:

```sql
VALUES (1, 'a'), (2, 3.5);
```
```text
ERROR:  invalid input syntax for type numeric: "a"
LINE 1: VALUES (1, 'a'), (2, 3.5);
                   ^
```

PostgreSQL resolved the second column's type as `numeric` (from `3.5`) and then failed to convert `'a'`.

Engine differences for a standalone `VALUES`:

| | PostgreSQL | MySQL 8.4 | MariaDB 11.4 | SQLite |
|---|---|---|---|---|
| Syntax | `VALUES (1, 'a'), (2, 'b')` | `VALUES ROW(1, 'a'), ROW(2, 'b')` (8.0.19+) | `VALUES (1, 'a'), (2, 'b')` (10.3+) | `VALUES (1, 'a'), (2, 'b')` |
| Column names | `column1`, `column2` | `column_0`, `column_1` | the values of the first row | `column1`, `column2` |
| Column alias list in `FROM` | `AS t(a, b)` | `AS t(a, b)` | no (use a CTE with column names) | no (use a CTE `WITH t(a, b) AS (VALUES ...)`) |

MySQL 8.4:

```sql
VALUES ROW(1, 'pending'), ROW(2, 'paid');
```
```text
+----------+----------+
| column_0 | column_1 |
+----------+----------+
|        1 | pending  |
|        2 | paid     |
+----------+----------+
```

MariaDB 11.4:

```sql
VALUES (1, 'pending'), (2, 'paid');
```
```text
+---+---------+
| 1 | pending |
+---+---------+
| 1 | pending |
| 2 | paid    |
+---+---------+
```

### 13.3 VALUES in FROM: inline tables

Wrapped in parentheses with an alias, `VALUES` behaves like a table. This is the cleanest way to bring a small list of constants into a query without creating a table: test data, lookup values, parameters for a batch, labels.

Status labels and a sort order, joined to the orders ([guide 03](03-joins-set-operations-and-subqueries.md) covers joins):

```sql
SELECT o.order_id, o.status, s.label
FROM orders AS o
JOIN (VALUES ('pending',   1, 'Awaiting payment'),
             ('paid',      2, 'Being prepared'),
             ('shipped',   3, 'On the way'),
             ('delivered', 4, 'Delivered'),
             ('cancelled', 5, 'Cancelled')) AS s(status, sort_order, label)
  ON s.status = o.status
WHERE o.customer_id = 1
ORDER BY s.sort_order, o.order_id;
```
```text
 order_id |  status   |      label
----------+-----------+------------------
       18 | pending   | Awaiting payment
        1 | delivered | Delivered
        3 | delivered | Delivered
       10 | delivered | Delivered
(4 rows)
```

The portable way to name the columns, which works in all four engines, is a CTE with a column list:

SQLite 3.55:

```sql
WITH price_bands(band, low, high) AS (
    VALUES ('budget', 0, 50), ('mid', 50, 300), ('premium', 300, 100000)
)
SELECT b.band, p.name, p.price
FROM products AS p
JOIN price_bands AS b ON p.price >= b.low AND p.price < b.high
WHERE p.category_id IN (5, 7)
ORDER BY b.low, p.price;
```
```text
╭─────────┬─────────────────────────────┬───────╮
│  band   │            name             │ price │
╞═════════╪═════════════════════════════╪═══════╡
│ budget  │ Cast Iron Pan               │  45.0 │
│ mid     │ Chef Knife                  │  59.0 │
│ mid     │ Bluetooth Speaker           │  79.0 │
│ mid     │ Noise-Cancelling Headphones │ 249.0 │
│ premium │ Espresso Machine            │ 399.0 │
╰─────────┴─────────────────────────────┴───────╯
```

`VALUES` is also the row source of `INSERT INTO ... VALUES (...), (...)`, covered in [Modifying data](07-modifying-data.md).

## 14. Reading a query step by step

When a query returns something unexpected, or when you read someone else's query, walk through it in logical order ([section 6](#6-the-logical-order-of-evaluation-of-select)) and look at the intermediate result after each clause. The technique is mechanical: run the `FROM` alone, add the `WHERE`, then the grouping, and so on, checking the row count and contents at every step.

The query to understand: "among customers with at least two non-cancelled orders in 2026, the three most active, with their last order date".

```sql
SELECT customer_id,
       count(*)                AS n_orders,
       max(ordered_at)::date   AS last_order
FROM orders
WHERE status <> 'cancelled'
  AND ordered_at >= DATE '2026-01-01'
GROUP BY customer_id
HAVING count(*) >= 2
ORDER BY n_orders DESC, customer_id
LIMIT 3;
```
```text
 customer_id | n_orders | last_order
-------------+----------+------------
           1 |        4 | 2026-11-20
           2 |        3 | 2026-09-09
           4 |        2 | 2026-06-18
(3 rows)
```

**Step 1: FROM.** The input is the whole `orders` table, 18 rows:

```sql
SELECT order_id, customer_id, status, ordered_at::date FROM orders ORDER BY order_id;
```
```text
 order_id | customer_id |  status   | ordered_at
----------+-------------+-----------+------------
        1 |           1 | delivered | 2026-01-05
        2 |           2 | delivered | 2026-01-17
        3 |           1 | delivered | 2026-02-02
        4 |           3 | cancelled | 2026-02-14
        5 |           4 | delivered | 2026-03-01
        6 |           5 | shipped   | 2026-03-22
        7 |           2 | delivered | 2026-04-10
        8 |           6 | delivered | 2026-04-28
        9 |           7 | paid      | 2026-05-15
       10 |           1 | delivered | 2026-06-01
       11 |           4 | shipped   | 2026-06-18
       12 |           3 | delivered | 2026-07-07
       13 |           9 | pending   | 2026-08-03
       14 |           6 | delivered | 2026-08-21
       15 |           2 | paid      | 2026-09-09
       16 |           5 | delivered | 2026-10-12
       17 |           7 | cancelled | 2026-10-30
       18 |           1 | pending   | 2026-11-20
(18 rows)
```

**Step 2: WHERE.** The two conditions are applied to each row independently. The cancelled orders 4 and 17 are removed; every order is from 2026, so the date condition removes nothing. 16 rows remain:

```sql
SELECT order_id, customer_id, status
FROM orders
WHERE status <> 'cancelled'
  AND ordered_at >= DATE '2026-01-01'
ORDER BY customer_id, order_id;
```
```text
 order_id | customer_id |  status
----------+-------------+-----------
        1 |           1 | delivered
        3 |           1 | delivered
       10 |           1 | delivered
       18 |           1 | pending
        2 |           2 | delivered
        7 |           2 | delivered
       15 |           2 | paid
       12 |           3 | delivered
        5 |           4 | delivered
       11 |           4 | shipped
        6 |           5 | shipped
       16 |           5 | delivered
        8 |           6 | delivered
       14 |           6 | delivered
        9 |           7 | paid
       13 |           9 | pending
(16 rows)
```

**Step 3: GROUP BY.** The 16 rows are collapsed into one row per `customer_id`. An aggregate such as `array_agg` makes the groups visible (a debugging trick that only exists in PostgreSQL; `group_concat` / `string_agg` elsewhere):

```sql
SELECT customer_id, array_agg(order_id ORDER BY order_id) AS orders_in_group
FROM orders
WHERE status <> 'cancelled'
  AND ordered_at >= DATE '2026-01-01'
GROUP BY customer_id
ORDER BY customer_id;
```
```text
 customer_id | orders_in_group
-------------+-----------------
           1 | {1,3,10,18}
           2 | {2,7,15}
           3 | {12}
           4 | {5,11}
           5 | {6,16}
           6 | {8,14}
           7 | {9}
           9 | {13}
(8 rows)
```

**Step 4: HAVING.** Groups with fewer than two orders are discarded: customers 3 and 7 (whose other order was cancelled) and 9 disappear, leaving five groups.

**Step 5: SELECT.** The select list is computed for each remaining group; `n_orders` and `last_order` now exist:

```sql
SELECT customer_id,
       count(*)                AS n_orders,
       max(ordered_at)::date   AS last_order
FROM orders
WHERE status <> 'cancelled'
  AND ordered_at >= DATE '2026-01-01'
GROUP BY customer_id
HAVING count(*) >= 2;
```
```text
 customer_id | n_orders | last_order
-------------+----------+------------
           5 |        2 | 2026-10-12
           4 |        2 | 2026-06-18
           6 |        2 | 2026-08-21
           2 |        3 | 2026-09-09
           1 |        4 | 2026-11-20
(5 rows)
```

The order of these rows is whatever the hash aggregate produced; it is not guaranteed.

**Step 6: DISTINCT.** Not present. (It would have no effect anyway: `customer_id` is unique after grouping.)

**Step 7: ORDER BY.** Sorted by `n_orders` descending; the alias is visible because `ORDER BY` runs after `SELECT`. Customers 2, 4, 5 and 6 tie with two orders each, and `customer_id` breaks the tie deterministically.

**Step 8: LIMIT.** The first three rows of the sorted result are returned, which is exactly the result of the full query above. Note how the `customer_id` tie-breaker decided that customer 4 is in and customers 5 and 6 are out; without it, the choice would be arbitrary, and `FETCH FIRST 3 ROWS WITH TIES` would be the honest alternative:

```sql
SELECT customer_id, count(*) AS n_orders
FROM orders
WHERE status <> 'cancelled'
GROUP BY customer_id
HAVING count(*) >= 2
ORDER BY n_orders DESC
FETCH FIRST 3 ROWS WITH TIES;
```
```text
 customer_id | n_orders
-------------+----------
           1 |        4
           2 |        3
           5 |        2
           4 |        2
           6 |        2
(5 rows)
```

Habits that make queries easy to read and debug:

- One clause per line, conditions indented, `AND` at the start of the line (so a condition can be commented out with `--`).
- Explicit `AS` for every alias, and a table alias for every table once there is more than one.
- Build the query clause by clause, checking the row count after each step; an unexpected count is usually the first sign of a missing join condition or a NULL problem.
- Ask "what about NULL?" for every condition on a nullable column, and "what about ties?" for every `ORDER BY ... LIMIT`.
- Use `EXPLAIN` to see what the engine actually does ([guide 10](10-indexes-query-planning-and-performance.md)); the logical order explains the *result*, the plan explains the *speed*.

## Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Relying on row order without `ORDER BY` | Order changes after updates, upgrades or plan changes | Always `ORDER BY` in the outermost query |
| `ORDER BY` keys not unique with `LIMIT`/paging | Rows repeated or missing across pages, flaky tests | End `ORDER BY` with a unique key (primary key) |
| `= NULL` / `<> NULL` | Returns no rows | `IS NULL` / `IS NOT NULL` / `IS DISTINCT FROM` |
| `col <> 'x'` on a nullable column | NULL rows missing from the "everything else" result | `col <> 'x' OR col IS NULL`, or `col IS DISTINCT FROM 'x'` |
| `NOT IN (subquery)` where the subquery can return NULL | Empty result | `NOT EXISTS`, or filter NULLs in the subquery |
| `a OR b AND c` without parentheses | Too many rows | Parenthesize, or use `IN` |
| `BETWEEN '2026-03-01' AND '2026-03-31'` on timestamps | Last day missing (only midnight included) | `>= '2026-03-01' AND < '2026-04-01'` |
| Select-list alias in `WHERE` | `column "x" does not exist` | Repeat the expression, or use a subquery/CTE |
| Aggregate in `WHERE` | `aggregate functions are not allowed in WHERE` | Move the condition to `HAVING` |
| `"text"` used for strings | PostgreSQL: column does not exist; MySQL: works, then breaks elsewhere | Single quotes for strings, always |
| `"name"` used as identifier in MySQL | Returns the constant `'name'` on every row | Backticks in MySQL, or `sql_mode=ANSI_QUOTES` |
| Mixed-case quoted identifiers created by a tool | Every query must quote names exactly | Use lower-case `snake_case` names |
| Table name case on MySQL/Linux | `Table 'x.Orders' doesn't exist` | Consistent lower-case names |
| `\|\|` for concatenation in MySQL | Result is `0` or `1` with warnings | `CONCAT()`, or `PIPES_AS_CONCAT` |
| `CONCAT` with a NULL argument in MySQL | Whole result NULL | `CONCAT_WS` or `COALESCE` the arguments |
| Integer division (`7 / 2`) | `3` instead of `3.5` in PostgreSQL and SQLite | Cast one operand, or multiply by `1.0` |
| Missing comma in select list | A column silently renamed to the next column's name | Always write `AS` |
| `LIKE` with user input | `%`/`_` in input act as wildcards | Escape them and declare `ESCAPE` |
| Expecting `LIKE` to behave the same everywhere | Case(in)sensitive matches differ per engine and collation | `ILIKE`/`lower()` in PostgreSQL, explicit `COLLATE` in MySQL |
| `SELECT DISTINCT ... ORDER BY` a column not selected | Error in PostgreSQL and MySQL | Add the column to the select list, or use `GROUP BY` with an aggregate |
| `DISTINCT ON` without a full `ORDER BY` | Arbitrary row chosen per group | Add tie-breaking keys after the `DISTINCT ON` keys |
| Default NULL sort position assumed | NULLs at the top in MySQL, at the bottom in PostgreSQL | `NULLS FIRST`/`LAST`, or `ORDER BY col IS NULL, col` |
| Deep `OFFSET` pagination | Pages get slower, rows shift between pages | Keyset pagination |
| `LIMIT m, n` in MySQL read as "m rows" | Wrong page | It is `LIMIT offset, count`; prefer `LIMIT n OFFSET m` |
| Guard conditions relying on short-circuit | Occasional division-by-zero or cast errors | `CASE` or `NULLIF` |
| `SELECT *` in application code and views | Breaks or changes shape when the table changes | List the columns |
| Backslashes in MySQL strings | `'C:\new'` contains a newline | Double backslashes or enable `NO_BACKSLASH_ESCAPES`; use parameters |
| `mysql -p 3306` | Prompts for a password, then uses database `3306` | `-P 3306` (port), `-p` (password) |

## Cheat sheet

```sql
-- Full single-table SELECT, in written order (logical order in the comments)
SELECT [DISTINCT | DISTINCT ON (expr, ...)]          -- 5, 6
       expr [AS alias], ...
FROM   table [AS t]                                    -- 1
WHERE  condition                                       -- 2
GROUP BY expr, ...                                     -- 3
HAVING condition                                       -- 4
ORDER BY expr [ASC | DESC] [NULLS FIRST | NULLS LAST], ...   -- 7
LIMIT n OFFSET m;                                      -- 8
-- standard paging: OFFSET m ROWS FETCH FIRST n ROWS { ONLY | WITH TIES }
-- MySQL: LIMIT m, n   (offset first)

-- Literals
'it''s'   E'tab\t' (PG)   $$raw 'text'$$ (PG)   U&'caf\00E9' (PG)
DATE '2026-03-01'   TIMESTAMP '2026-03-01 12:00'   INTERVAL '1 day'
42  3.14  6.02e23  1_000_000  0x1F  TRUE  NULL
'2026-03-01'::date  CAST(x AS numeric(10,2))

-- Identifiers
name   "Mixed Case"   `mysql_name`   [sqlserver_name]
-- PG folds unquoted names to lower case; MySQL table names case-sensitive on Linux

-- Comments
-- line (MySQL: needs a space after --)     /* block */ (PG: nestable)     # line (MySQL)

-- Predicates
=  <>  !=  <  <=  >  >=
a BETWEEN x AND y            -- inclusive; PG: BETWEEN SYMMETRIC
a IN (1, 2, 3)   a NOT IN (...)   (a, b) IN ((1, 2), (3, 4))
s LIKE 'ab%_'   s LIKE '50!%' ESCAPE '!'   s ILIKE 'x%' (PG)   s GLOB 'A*' (SQLite)
x IS NULL   x IS NOT NULL
x IS [NOT] DISTINCT FROM y   -- MySQL: x <=> y ; SQLite also: x IS y
b IS TRUE | IS NOT TRUE | IS FALSE | IS UNKNOWN
NOT > AND > OR               -- precedence: parenthesize mixed AND/OR

-- NULL helpers
COALESCE(a, b, 'default')    NULLIF(x, 0)    CONCAT_WS(', ', a, b)

-- Ordering
ORDER BY col DESC, id                       -- always end with a unique key
ORDER BY col NULLS LAST                     -- PG, SQLite, Oracle
ORDER BY col IS NULL, col                   -- portable "NULLs last"
ORDER BY CASE status WHEN 'pending' THEN 1 WHEN 'paid' THEN 2 ELSE 3 END
ORDER BY name COLLATE "C"                   -- PG; MySQL: COLLATE utf8mb4_bin; SQLite: COLLATE NOCASE

-- Keyset pagination
WHERE (sort_col, id) < (:last_sort, :last_id)
ORDER BY sort_col DESC, id DESC
LIMIT 20

-- VALUES and SELECT without FROM
SELECT 1 + 1;                                         -- FROM DUAL in Oracle < 23ai
VALUES (1, 'a'), (2, 'b');                            -- MySQL: VALUES ROW(1, 'a'), ROW(2, 'b')
SELECT * FROM (VALUES (1, 'a'), (2, 'b')) AS t(id, label);
WITH t(id, label) AS (VALUES (1, 'a'), (2, 'b')) SELECT * FROM t;   -- portable
```

| Client task | psql | mysql / mariadb | sqlite3 |
|---|---|---|---|
| List tables | `\dt` | `SHOW TABLES;` | `.tables` |
| Describe table | `\d t` | `DESCRIBE t;` / `SHOW CREATE TABLE t\G` | `.schema t` |
| List databases | `\l` | `SHOW DATABASES;` | `.databases` |
| Switch database | `\c db` | `USE db;` | `.open file.db` |
| Vertical output | `\x` / `\gx` | `\G` | `.mode line` |
| Timing | `\timing` | (shown by default) | `.timer on` |
| Edit query in editor | `\e` | `edit` / `\e` | (none) |
| Run a file | `\i f.sql` | `source f.sql` | `.read f.sql` |
| Show NULL visibly | `\pset null '(null)'` | (shows `NULL`) | `.nullvalue (null)` |
| Help | `\?`, `\h SELECT` | `help`, `help SELECT` | `.help` |
| Quit | `\q` | `quit` / `exit` | `.quit` |

## Official references

- PostgreSQL 19: [SQL Syntax: Lexical Structure](https://www.postgresql.org/docs/19/sql-syntax-lexical.html), [Queries](https://www.postgresql.org/docs/19/queries.html), [SELECT](https://www.postgresql.org/docs/19/sql-select.html), [VALUES](https://www.postgresql.org/docs/19/sql-values.html), [Comparison Functions and Operators](https://www.postgresql.org/docs/19/functions-comparison.html), [Logical Operators](https://www.postgresql.org/docs/19/functions-logical.html), [Pattern Matching](https://www.postgresql.org/docs/19/functions-matching.html), [Sorting Rows](https://www.postgresql.org/docs/19/queries-order.html), [LIMIT and OFFSET](https://www.postgresql.org/docs/19/queries-limit.html), [Collation Support](https://www.postgresql.org/docs/19/collation.html), [psql](https://www.postgresql.org/docs/19/app-psql.html), [SQL Key Words](https://www.postgresql.org/docs/19/sql-keywords-appendix.html), [SQL Conformance](https://www.postgresql.org/docs/19/features.html)
- MySQL 8.4: [Language Structure](https://dev.mysql.com/doc/refman/8.4/en/language-structure.html), [String Literals](https://dev.mysql.com/doc/refman/8.4/en/string-literals.html), [Identifier Case Sensitivity](https://dev.mysql.com/doc/refman/8.4/en/identifier-case-sensitivity.html), [Comments](https://dev.mysql.com/doc/refman/8.4/en/comments.html), [Keywords and Reserved Words](https://dev.mysql.com/doc/refman/8.4/en/keywords.html), [SELECT Statement](https://dev.mysql.com/doc/refman/8.4/en/select.html), [VALUES Statement](https://dev.mysql.com/doc/refman/8.4/en/values.html), [Comparison Functions and Operators](https://dev.mysql.com/doc/refman/8.4/en/comparison-operators.html), [Working with NULL Values](https://dev.mysql.com/doc/refman/8.4/en/working-with-null.html), [Server SQL Modes](https://dev.mysql.com/doc/refman/8.4/en/sql-mode.html), [mysql Client Commands](https://dev.mysql.com/doc/refman/8.4/en/mysql-commands.html)
- MariaDB: [SELECT](https://mariadb.com/kb/en/select/), [LIMIT](https://mariadb.com/kb/en/limit/), [SELECT ... OFFSET ... FETCH](https://mariadb.com/kb/en/select-offset-fetch/), [Table Value Constructors](https://mariadb.com/kb/en/table-value-constructors/), [Identifier Names](https://mariadb.com/kb/en/identifier-names/), [Reserved Words](https://mariadb.com/kb/en/reserved-words/), [mariadb Command-Line Client](https://mariadb.com/kb/en/mariadb-command-line-client/)
- SQLite: [SELECT](https://sqlite.org/lang_select.html), [Expressions](https://sqlite.org/lang_expr.html), [Keywords](https://sqlite.org/lang_keywords.html), [NULL Handling in SQLite](https://sqlite.org/nulls.html), [Datatypes and collating sequences](https://sqlite.org/datatype3.html), [Row Values](https://sqlite.org/rowvalue.html), [Quirks of SQLite (double-quoted strings)](https://sqlite.org/quirks.html), [Command Line Shell](https://sqlite.org/cli.html)
- ISO/IEC 9075-2:2023, *Information technology, Database languages SQL, Part 2: Foundation (SQL/Foundation)*; E. F. Codd, "A Relational Model of Data for Large Shared Data Banks", *Communications of the ACM* 13(6), 1970.
