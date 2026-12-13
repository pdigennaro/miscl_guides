# SQL Reference

A reference series for SQL, from the first `SELECT` to running a database in production. PostgreSQL 19 is the main dialect, and every guide shows where MySQL 8.4, MariaDB 11.4 and SQLite 3.55 behave differently, with the real output of each engine side by side. SQL Server and Oracle syntax appears where it matters for portability.

The series covers the relational model and the language itself, data types and constraints, joins, subqueries and set operations, aggregation, the built-in functions, window functions and recursive queries, changing data (upserts, `MERGE`, bulk loading), JSON, arrays and full-text search, schema design and normalization, indexes and query plans, transactions and locking, views, functions, procedures and triggers, security and operations (roles, row-level security, backups, replication, upgrades), the differences between dialects, and a final set of exercises and recipes.

## Reading order

| # | Guide | Read it when you… |
|---|---|---|
| 00 | [The sample database](00-sample-database.md) | start: the `shop` database every example uses (customers, a category tree, products with a JSON column, orders and order lines, an org chart), its diagram, the creation scripts for PostgreSQL, MySQL/MariaDB and SQLite, and how to start the servers with Docker |
| 01 | [Fundamentals and SELECT](01-fundamentals-and-select.md) | learn the basics: what relational databases and SQL are, a short history up to SQL:2023, the sub-languages (DDL, DML, DCL, TCL), the `psql`, `mysql` and `sqlite3` clients, lexical structure and quoting, the logical evaluation order of `SELECT`, `DISTINCT` and `DISTINCT ON`, `WHERE`, `LIKE`, `IN`, `BETWEEN`, `NULL` and three-valued logic, `ORDER BY`, `LIMIT`/`FETCH FIRST ... WITH TIES`, `VALUES` |
| 02 | [Data types, tables and constraints](02-data-types-tables-and-constraints.md) | create tables: integers, exact decimals vs floating point, strings, character sets and collations, booleans, dates, times, time zones and intervals, UUIDs, binary data, enums, domains, composite types, SQLite type affinity and `STRICT` tables, `CREATE TABLE`, schemas and `search_path`, temporary and unlogged tables, identity vs serial vs `AUTO_INCREMENT`, sequences, defaults and generated columns, every kind of constraint (including deferrable and exclusion constraints), `ALTER TABLE` and what it locks, `DROP`, `TRUNCATE`, the system catalog |
| 03 | [Joins, set operations and subqueries](03-joins-set-operations-and-subqueries.md) | combine tables: cross, inner and outer joins, `ON` vs `USING` vs `NATURAL`, where a filter goes in an outer join, self joins, range joins, semi-joins and anti-joins (and the `NOT IN` trap), fan-out and double counting, `LATERAL` and `CROSS APPLY`, joins to `VALUES` and generated series, nested loop, hash and merge joins, `UNION`/`INTERSECT`/`EXCEPT`, scalar, row, table and correlated subqueries, `EXISTS`, `ANY`, `ALL` |
| 04 | [Aggregation and grouping](04-aggregation-and-grouping.md) | summarize data: aggregate functions and `NULL`, `GROUP BY` rules in each dialect, `WHERE` vs `HAVING`, grouping by time periods and buckets, `FILTER` and conditional aggregation, pivoting, `string_agg`/`GROUP_CONCAT`, array and JSON aggregates, statistical aggregates, percentiles, median and mode, `GROUPING SETS`, `ROLLUP`, `CUBE`, avoiding double counting after joins, how aggregation is executed |
| 05 | [Expressions and built-in functions](05-expressions-and-built-in-functions.md) | compute values: operators and precedence, `CASE`, `COALESCE`, `NULLIF`, `GREATEST`/`LEAST`, `NULL`-safe comparison, casting and implicit conversions, numeric and string functions, `LIKE`, `SIMILAR TO` and regular expressions, dates and times in depth (truncation, binning, arithmetic, formatting), time zones and DST, calendars, MySQL and SQLite date functions, collations and accents, a cross-dialect function table |
| 06 | [Window functions and CTEs](06-window-functions-and-ctes.md) | analyze sequences of rows: `OVER`, `PARTITION BY`, frames (`ROWS`, `RANGE`, `GROUPS`, `EXCLUDE`), ranking, `lag`/`lead`, `first_value`, `IGNORE NULLS`, running totals and moving averages, top-N per group, deduplication, gaps and islands, sessionization, period-over-period change; common table expressions, materialization, recursive CTEs for trees, org charts, graphs and bills of materials, `SEARCH` and `CYCLE`, recursion limits |
| 07 | [Modifying data](07-modifying-data.md) | write data: `INSERT`, `RETURNING` (with `OLD`/`NEW`), `UPDATE` and `DELETE` with joins, `TRUNCATE`, upserts (`ON CONFLICT`, `ON DUPLICATE KEY UPDATE`, SQLite upsert), `MERGE`, data-modifying CTEs, bulk loading with `COPY`, `LOAD DATA` and `.import`, batch updates, soft deletes, audit columns, idempotent writes, affected-row counts, safe-update habits |
| 08 | [JSON, arrays, full-text search and special types](08-json-arrays-full-text-and-special-types.md) | go beyond flat columns: `json` vs `jsonb`, operators, building, modifying and expanding JSON, the SQL/JSON standard functions and `JSON_TABLE`, jsonpath, indexing JSON, JSON in MySQL, MariaDB and SQLite, PostgreSQL arrays, full-text search (`tsvector`, ranking, highlighting), fuzzy search with `pg_trgm`, MySQL `FULLTEXT` and SQLite FTS5, range and multirange types, `hstore`, network types, geometric types, UUIDs, enums vs lookup tables |
| 09 | [Database design and modeling](09-database-design-and-modeling.md) | design a schema: requirements to ER diagrams, cardinality, natural vs surrogate keys and UUID v4 vs v7, functional dependencies and anomalies, normal forms 1NF to 5NF with worked decompositions, deliberate denormalization, hierarchies (adjacency list, `ltree`, nested sets, closure table), polymorphic associations, EAV vs JSON, tagging, temporal data and `WITHOUT OVERLAPS`, audit trails, soft delete, multi-tenancy, money and addresses, state machines, star schemas, naming, migrations, and a critique of the sample schema |
| 10 | [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md) | make queries fast: how rows are stored, B-tree internals and which predicates can use an index, the PostgreSQL index types (hash, GIN, GiST, SP-GiST, BRIN), partial, expression and covering indexes, index-only scans, bitmap scans and skip scan, `CREATE INDEX CONCURRENTLY` and bloat, `EXPLAIN` and `EXPLAIN ANALYZE` in depth, every plan node, statistics and `CREATE STATISTICS`, sargable predicates, keyset pagination, N+1 queries, `pg_stat_statements` and `auto_explain`, partitioning, MySQL and SQLite plans |
| 11 | [Transactions, concurrency and locking](11-transactions-concurrency-and-locking.md) | work safely with many users: ACID, autocommit, savepoints, errors inside transactions, transactional DDL, isolation levels with every anomaly demonstrated in two live sessions, InnoDB differences and gap locks, MVCC and `VACUUM`, serialization failures and retry loops, row and table locks, lock queues and timeouts, deadlocks, inspecting blocked sessions, advisory locks, optimistic vs pessimistic concurrency, job queues with `SKIP LOCKED`, idempotency keys, two-phase commit, SQLite locking and WAL |
| 12 | [Views, functions, procedures and triggers](12-views-functions-procedures-and-triggers.md) | put logic in the database: views, updatable views and `WITH CHECK OPTION`, `security_barrier` and `security_invoker`, materialized views, SQL functions and inlining, PL/pgSQL in depth (control flow, set-returning functions, exceptions, dynamic SQL, cursors), volatility, `SECURITY DEFINER`, procedures with transaction control, triggers for every common use case, transition tables, event triggers, custom aggregates and operators, MySQL/MariaDB stored programs, SQLite triggers, testing database code |
| 13 | [Security, administration and operations](13-security-administration-and-operations.md) | run a database: roles, privileges and default privileges, a least-privilege role layout, row-level security for multi-tenant apps, MySQL accounts, authentication and TLS, SQL injection and parameterized queries, encryption, auditing, configuration, connection pooling, `VACUUM` and autovacuum, monitoring and killing queries, logical backups and restores, physical backups, WAL archiving and point-in-time recovery, streaming and logical replication, high availability, major version upgrades, extensions, SQLite operations |
| 14 | [Dialects compared and portability](14-dialects-compared-and-portability.md) | move between engines: the SQL standard from SQL-86 to SQL:2023, the philosophy of PostgreSQL, MySQL, MariaDB, SQLite, SQL Server and Oracle, a feature matrix, side-by-side differences (quoting, `NULL` and empty strings, identity, limits, upserts, functions, arithmetic, strictness, collations, transactions, procedural languages, error codes) with real output from four engines, what is new in PostgreSQL 17, 18 and 19, writing portable SQL, translating SQL with sqlglot |
| 15 | [Exercises and cookbook](15-exercises-and-cookbook.md) | practise and look things up: 64 exercises from basic to advanced (including the classic interview problems), each with a hint and a worked solution, and 42 recipes for everyday problems (calendars, deduplication, comparing tables, analytics, strings and JSON, hierarchies, batches, sequences, administration) |

Suggested paths:

- **New to SQL**: 00 → 01 → 02 → 03 → 04 → 05, then 07 and the first half of 15.
- **Application developer**: 01 → 03 → 04 → 07 → 09 → 10 → 11, then 13 sections 7 and 14 (injection and backups).
- **Data analyst**: 00 → 01 → 03 → 04 → 05 → 06 → 08, then 15.
- **Database administrator**: 02 → 10 → 11 → 13 → 14.
- **Coming from another database**: 14 first, then the sections it links to.
- **Preparing for an interview**: 15, following the links back to the theory when a solution surprises you.

## Conventions used in every guide

- **Baseline (snapshot, December 2026)**: PostgreSQL **19.0**, MySQL **8.4.13** (LTS), MariaDB **11.4.14** (LTS) and SQLite **3.55.0**, on x86-64 Linux. The servers ran in the Docker containers described in [the sample database](00-sample-database.md).
- **Every example was run.** Each SQL block was executed, and the `text` block after it is the engine's real output, pasted by a script, not typed. PostgreSQL output comes from `psql` with `NULL` shown as `(null)`. MySQL and MariaDB output comes from `mysql --table`, and SQLite output from `sqlite3 -box`. When an output is not from PostgreSQL, the line before it says which engine produced it. Errors shown in the guides are real and deliberate.
- **Output that varies between runs** (timestamps from `now()`, generated UUIDs, process IDs, costs and timings in `EXPLAIN ANALYZE`, sizes) is shown as it came out once, and the text says it will differ for you.
- **Not run** means not available here: snippets for SQL Server 2025 and Oracle Database 23ai, and a few things that need a server restart or software that is not installed (for example `pg_cron`, pgTAP, pgaudit, PgBouncer). They are labelled `(not run)` on their first line or in the text.
- **Each guide works on its own copy** of `shop` (`CREATE DATABASE g06 TEMPLATE shop` and so on), so examples that add tables or change data never affect another guide. Examples that change the shared data run inside a transaction that is rolled back, or say so.
- **Structure**: each guide has a table of contents, numbered sections, *Common pitfalls* (pitfall / symptom / fix), a *Cheat sheet* and *Official references*. Guides link to each other by file name for neighbouring topics.

## Quick start

```console
$ docker run -d --name sqlguide-pg -e POSTGRES_PASSWORD=guide -p 55432:5432 postgres:19.0-alpine
$ docker exec sqlguide-pg psql -U postgres -c 'CREATE DATABASE shop'
$ docker exec -i sqlguide-pg psql -U postgres -d shop -q < shop-postgres.sql
$ docker exec -it sqlguide-pg psql -U postgres -d shop
```

The three best customers, ignoring cancelled orders:

```sql
SELECT c.name,
       count(DISTINCT o.order_id) AS orders,
       sum(oi.quantity * oi.unit_price) AS spent
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.status <> 'cancelled'
GROUP BY c.customer_id, c.name
ORDER BY spent DESC
LIMIT 3;
```

```text
     name     | orders |  spent  
--------------+--------+---------
 Alice Martin |      4 | 2936.89
 David Smith  |      2 | 2580.50
 Bruno Rossi  |      3 | 1728.27
(3 rows)
```

`shop-postgres.sql` is the script in [section 4 of the sample database guide](00-sample-database.md#4-postgresql-script). The `count(DISTINCT ...)` matters: joining orders to their lines repeats each order once per line, and [guide 03](03-joins-set-operations-and-subqueries.md) explains this fan-out.
