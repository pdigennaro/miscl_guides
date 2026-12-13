# SQL Dialects Compared and Portability

"SQL" is one ISO standard and a dozen products that each implement a different, overlapping subset of it, plus
their own extensions. This guide is about the gaps between them. It covers the history and structure of the
standard (SQL-86 to SQL:2023, including SQL/PGQ property graph queries), what each major engine is and what it is
good at, side-by-side comparison tables, and, above all, runnable examples that show the same statement producing
different results, or different errors, on PostgreSQL, MySQL, MariaDB and SQLite. It ends with what is new in
PostgreSQL 17, 18 and 19, a checklist for writing portable SQL, advice on when to stop trying, and tools such as
sqlglot that translate between dialects.

This guide deliberately touches many topics that other guides in the series cover in depth. When you need the
details of a feature rather than its portability, follow the pointers: data types in
[Data types, tables and constraints](02-data-types-tables-and-constraints.md), functions in
[Expressions and built-in functions](05-expressions-and-built-in-functions.md), CTEs and windows in
[Window functions and CTEs](06-window-functions-and-ctes.md), upsert and MERGE in
[Modifying data](07-modifying-data.md), JSON in [JSON, arrays, full-text and special types](08-json-arrays-full-text-and-special-types.md),
isolation in [Transactions, concurrency and locking](11-transactions-concurrency-and-locking.md) and procedural code in
[Views, functions, procedures and triggers](12-views-functions-procedures-and-triggers.md). The sample data is described in
[the sample database](00-sample-database.md).

> **Every example was run.** PostgreSQL 19.0, MySQL 8.4.13, MariaDB 11.4.14 and SQLite 3.55.0, each with the
> "shop" sample database loaded. Outputs are copied from the runs: psql's aligned format (NULL shown as `(null)`),
> `mysql --table` / `mariadb --table`, and `sqlite3 -box` (with `.nullvalue NULL`, so SQLite shows NULL as `NULL`).
> The MySQL and MariaDB clients were started with `--default-character-set=utf8mb4`, which matters for collation
> results (section 11). SQL Server 2025 and Oracle Database 23ai were not available: their snippets are labelled
> `(not run)` and are syntax illustrations only. When MariaDB prints an error, its batch client also echoes the failing
> statement; the echo is omitted here and only the `ERROR` line is shown.

## Table of Contents

1. [The SQL standard: history, parts and conformance](#1-the-sql-standard-history-parts-and-conformance)
2. [The engines: philosophy and strengths](#2-the-engines-philosophy-and-strengths)
3. [Feature matrix at a glance](#3-feature-matrix-at-a-glance)
4. [Identifiers, literals, concatenation, NULL and booleans](#4-identifiers-literals-concatenation-null-and-booleans)
5. [Generated keys: identity, auto-increment and sequences](#5-generated-keys-identity-auto-increment-and-sequences)
6. [Limiting rows: LIMIT, TOP and FETCH FIRST](#6-limiting-rows-limit-top-and-fetch-first)
7. [Upsert, MERGE and RETURNING](#7-upsert-merge-and-returning)
8. [Built-in functions: dates, strings, regex, JSON](#8-built-in-functions-dates-strings-regex-json)
9. [Query features: CTEs, windows, joins, set operations, grouping](#9-query-features-ctes-windows-joins-set-operations-grouping)
10. [Arithmetic, conversions and strictness](#10-arithmetic-conversions-and-strictness)
11. [Collations and case-insensitive comparison](#11-collations-and-case-insensitive-comparison)
12. [Transactions, DDL and temporary tables](#12-transactions-ddl-and-temporary-tables)
13. [Procedural languages](#13-procedural-languages)
14. [Error messages and SQLSTATE](#14-error-messages-and-sqlstate)
15. [Behaviour differences that break ports](#15-behaviour-differences-that-break-ports)
16. [One query, four engines](#16-one-query-four-engines)
17. [What is new in PostgreSQL 17, 18 and 19](#17-what-is-new-in-postgresql-17-18-and-19)
18. [Writing portable SQL](#18-writing-portable-sql)
19. [Tools that translate SQL](#19-tools-that-translate-sql)
20. [Common pitfalls](#common-pitfalls)
21. [Cheat sheet](#cheat-sheet)
22. [Official references](#official-references)

---

## 1. The SQL standard: history, parts and conformance

### 1.1 Where SQL came from

SQL grew out of IBM's System R project (1974-1979), whose query language SEQUEL was renamed SQL for trademark
reasons. Relational Software Inc. (later Oracle) shipped the first commercial SQL product in 1979, IBM followed with
SQL/DS and DB2. ANSI published the first standard in 1986 and ISO adopted it in 1987. Since then the standard has
been maintained by ISO/IEC JTC 1/SC 32/WG 3, with national bodies (INCITS in the US) feeding into it.

Two facts shape everything else in this guide:

- **The standard followed the products, not the other way round.** Most features were implemented by at least one
  vendor, often with different syntax, before they were standardised. That is why `LIMIT`, `TOP` and `ROWNUM` all
  existed long before `FETCH FIRST` (SQL:2008), and why `AUTO_INCREMENT`, `IDENTITY(1,1)` and `SERIAL` predate
  `GENERATED AS IDENTITY` (SQL:2003).
- **The standard is not free.** ISO sells it, so most developers learn SQL from vendor manuals. Vendor manuals rarely
  say which parts of their syntax are standard.

### 1.2 Timeline: what each edition added

| Edition | Also called | Main additions |
|---|---|---|
| SQL-86 (ANSI X3.135-1986, ISO 9075:1987) | SQL1 | `SELECT`/`INSERT`/`UPDATE`/`DELETE`, `CREATE TABLE`/`VIEW`, `GRANT`, basic types, embedded SQL. No referential integrity. |
| SQL-89 | SQL1 with addendum | Integrity Enhancement Feature: `PRIMARY KEY`, `FOREIGN KEY`/`REFERENCES`, `CHECK`, `DEFAULT`. |
| SQL-92 | SQL2 | Explicit `JOIN ... ON`, `NATURAL`/`USING`, `LEFT`/`RIGHT`/`FULL OUTER JOIN`; `CASE`, `CAST`, `COALESCE`, `NULLIF`; `DATE`, `TIME`, `TIMESTAMP`, `INTERVAL`, `VARCHAR`; `UNION`/`EXCEPT`/`INTERSECT`; isolation levels; `INFORMATION_SCHEMA`; domains; temporary tables; `SQLSTATE`; deferred constraints. Three conformance levels: Entry, Intermediate, Full. Part 3 (CLI, 1995) and Part 4 (PSM, 1996) added later. |
| SQL:1999 | SQL3 | `WITH [RECURSIVE]` (common table expressions), `BOOLEAN`, `ROLLUP`/`CUBE`/`GROUPING SETS`, triggers, `SIMILAR TO`, LOBs, arrays, row types, user-defined types, roles, SQL/PSM folded in. Replaced levels with **Core SQL** plus optional **features**. OLAP amendment (2000) added window functions. |
| SQL:2003 | | Window functions in the main text, `MERGE`, sequence generators, identity columns, generated columns, `TABLESAMPLE`, `CREATE TABLE LIKE`, `MULTISET`, SQL/XML (Part 14). |
| SQL:2006 | | SQL/XML extended with XQuery integration. |
| SQL:2008 | | `OFFSET` and `FETCH FIRST`, `TRUNCATE TABLE`, `INSTEAD OF` triggers, `MERGE` with `DELETE`, XQuery regular expressions (`LIKE_REGEX`, `SUBSTRING_REGEX`, `TRANSLATE_REGEX`, ...). |
| SQL:2011 | | Temporal data: `PERIOD FOR`, application-time and system-versioned tables, `WITHOUT OVERLAPS`, `FOR PORTION OF`; `LAG`/`LEAD`/`FIRST_VALUE`/`LAST_VALUE`/`NTH_VALUE`; `FETCH ... WITH TIES`/`PERCENT`. |
| SQL:2016 | | SQL/JSON (`JSON_VALUE`, `JSON_QUERY`, `JSON_EXISTS`, `JSON_TABLE`, `IS JSON`, `JSON_OBJECT`, SQL/JSON path language), row pattern recognition (`MATCH_RECOGNIZE`), polymorphic table functions, `LISTAGG`, `DECFLOAT`, datetime format templates in `CAST`. |
| SQL:2019 | | Part 15, SQL/MDA (multidimensional arrays). |
| SQL:2023 | | Part 16, **SQL/PGQ** (property graph queries, `GRAPH_TABLE`); a `JSON` data type and simplified accessor (`doc.a.b`); JSON item methods; `UNIQUE NULLS [NOT] DISTINCT`; `ANY_VALUE`; `GREATEST`/`LEAST`; `LPAD`/`RPAD`, multi-character `LTRIM`/`RTRIM`/`BTRIM`; hexadecimal, octal and binary integer literals and `_` digit separators; `ORDER BY` in grouped tables. |

The companion graph language **GQL** (ISO/IEC 39075:2024) is a separate standard, not a part of 9075. SQL/PGQ is the
"graph inside SQL" half; GQL is a standalone graph query language that shares the pattern syntax.

### 1.3 The parts of ISO/IEC 9075

The standard is split into parts. Only parts 1, 2 and 11 matter to most SQL users; the rest are interfaces or
specialised extensions.

| Part | Name | What it covers | Who implements it |
|---|---|---|---|
| 1 | SQL/Framework | Concepts, conventions, conformance rules | (normative background) |
| 2 | SQL/Foundation | The language itself: types, DDL, DML, queries, transactions | Everyone, partially |
| 3 | SQL/CLI | Call-level interface, the basis of ODBC | ODBC drivers |
| 4 | SQL/PSM | Persistent stored modules: procedural SQL (`BEGIN ... END`, `DECLARE`, handlers) | MySQL/MariaDB stored programs are closest; DB2 SQL PL |
| 9 | SQL/MED | Management of external data: foreign data wrappers, datalinks | PostgreSQL FDWs |
| 10 | SQL/OLB | Object language bindings (embedded SQL in Java, SQLJ) | Rarely used |
| 11 | SQL/Schemata | `INFORMATION_SCHEMA` and `DEFINITION_SCHEMA` | PostgreSQL, MySQL, MariaDB, SQL Server (not SQLite, not Oracle) |
| 13 | SQL/JRT | Java routines and types | Oracle, DB2 |
| 14 | SQL/XML | XML type and functions (`XMLELEMENT`, `XMLTABLE`, ...) | PostgreSQL, Oracle, DB2, partly SQL Server |
| 15 | SQL/MDA | Multidimensional arrays | Almost no one |
| 16 | SQL/PGQ | Property graph queries | Oracle 23ai; not PostgreSQL 19.0 (tested below) |

Parts 5, 6, 7, 8 and 12 existed in older editions and were withdrawn or merged.

### 1.4 Conformance reality

Since SQL:1999 the standard defines **Core SQL** (a mandatory set of features with IDs like `E011` or `F031`) and
hundreds of optional features (`T611` "Elementary OLAP operations", `F312` "MERGE statement", ...). In practice:

- **No product claims full conformance**, and none conforms fully even to Core SQL. Each vendor documents its own
  feature list. There has been no independent test suite since NIST stopped certifying in 1996, so conformance claims
  are self-reported.
- **Extensions are the norm.** Every engine adds syntax that the standard lacks (`LIMIT`, `ILIKE`, `ON DUPLICATE KEY`,
  `INSERT OR REPLACE`) and sometimes conflicts with it (MySQL's default meaning of `||`, Oracle treating `''` as NULL).
- **Same keyword, different semantics** is the dangerous category: `GROUP BY` with non-aggregated columns, `/` on
  integers, `'a' = 'A'`, `CONCAT` with NULL. Section 15 is a catalogue.

PostgreSQL publishes its feature list as data. The table `information_schema.sql_features` lists every feature ID
in the standard and whether PostgreSQL supports it:

```sql
SELECT is_supported, count(*)
FROM information_schema.sql_features
WHERE sub_feature_id = ''
GROUP BY is_supported ORDER BY 1;
```

```text
 is_supported | count 
--------------+-------
 NO           |   294
 YES          |   321
(2 rows)
```

A selection of feature IDs that come up in this guide (PostgreSQL 19.0):

```sql
SELECT feature_id, feature_name, is_supported
FROM information_schema.sql_features
WHERE sub_feature_id = ''
  AND feature_id IN ('F312','F313','F314','F492','F866','F867','R010','T121','T131',
                     'T491','T611','T612','T616','T618','T626','T811','T838','T839','T881')
ORDER BY feature_id;
```

```text
 feature_id |                     feature_name                      | is_supported 
------------+-------------------------------------------------------+--------------
 F312       | MERGE statement                                       | YES
 F313       | Enhanced MERGE statement                              | YES
 F314       | MERGE statement with DELETE branch                    | YES
 F492       | Optional table constraint enforcement                 | YES
 F866       | FETCH FIRST clause: PERCENT option                    | NO
 F867       | FETCH FIRST clause: WITH TIES option                  | YES
 R010       | Row pattern recognition: FROM clause                  | NO
 T121       | WITH (excluding RECURSIVE) in query expression        | YES
 T131       | Recursive query                                       | YES
 T491       | LATERAL derived table                                 | YES
 T611       | Elementary OLAP operations                            | YES
 T612       | Advanced OLAP operations                              | YES
 T616       | Null treatment option for LEAD and LAG functions      | YES
 T618       | NTH_VALUE function                                    | NO
 T626       | ANY_VALUE                                             | YES
 T811       | Basic SQL/JSON constructor functions                  | YES
 T838       | JSON_TABLE: PLAN DEFAULT clause                       | NO
 T839       | Formatted cast of datetimes to/from character strings | NO
 T881       | JSON in ordering operations                           | NO
(19 rows)
```

Diffing the feature file shipped with PostgreSQL 17.12, 18.7 and 19.0 shows that only two rows changed since 17: `F492` (optional constraint enforcement, that is
`NOT ENFORCED`) became `YES` in 18, and `T616` (`IGNORE NULLS`/`RESPECT NULLS` for `LEAD`/`LAG`) became `YES` in 19.
`MATCH_RECOGNIZE` (`R010`) is still missing; Oracle has had it since 12c. Feature `T618` shows `NO` even though
`nth_value()` exists, because the standard's `FROM FIRST`/`FROM LAST` options are not implemented. Note how granular
the list is: "supports window functions" is not one fact but a dozen feature IDs.

MySQL and MariaDB do not publish such a table; their manuals describe standard compliance in prose (MySQL's
"MySQL Standards Compliance" chapter, MariaDB's "SQL_MODE" and "Oracle mode" pages). SQLite documents omissions in
"SQL Features That SQLite Does Not Implement".

### 1.5 SQL/PGQ: property graph queries (SQL:2023 Part 16)

SQL/PGQ lets you declare a **property graph** over existing tables (rows of some tables are vertices, rows of others
are edges) and then query it with a graph pattern inside `GRAPH_TABLE`. Nothing is copied: the graph is a view-like
catalog object. In standard syntax, a graph over the shop schema where customers buy products would look like this:

```sql
-- SQL:2023 SQL/PGQ (as accepted by Oracle 23ai) (not run)
CREATE PROPERTY GRAPH shop_graph
  VERTEX TABLES (
    customers KEY (customer_id) LABEL customer PROPERTIES (customer_id, name, country),
    products  KEY (product_id)  LABEL product  PROPERTIES (product_id, name, price)
  )
  EDGE TABLES (
    purchases KEY (customer_id, product_id)          -- a view: one row per customer/product pair
      SOURCE      KEY (customer_id) REFERENCES customers (customer_id)
      DESTINATION KEY (product_id)  REFERENCES products  (product_id)
      LABEL bought
  );

SELECT *
FROM GRAPH_TABLE (shop_graph
       MATCH (a IS customer WHERE a.name = 'Alice Martin')
             -[IS bought]-> (p IS product) <-[IS bought]- (b IS customer)
       WHERE a.customer_id <> b.customer_id
       COLUMNS (b.name AS also_bought_by, p.name AS product));
```

The `MATCH` clause is ASCII art: `(vertex)-[edge]->(vertex)`. Variable-length patterns such as `-[IS manages]->{1,5}`
replace recursive CTEs for path queries, which is the main attraction.

**Does PostgreSQL 19 support it?** Not in the 19.0 build tested here. The parser does not know the syntax, and none
of the keywords exist:

```sql
CREATE PROPERTY GRAPH shop_graph
  VERTEX TABLES (customers KEY (customer_id), products KEY (product_id))
  EDGE TABLES (
    order_items KEY (order_id, product_id)
      SOURCE KEY (order_id) REFERENCES orders (order_id)
      DESTINATION KEY (product_id) REFERENCES products (product_id)
  );
SELECT * FROM GRAPH_TABLE (shop_graph MATCH (c IS customers)-[b IS bought]->(p IS products)
                           COLUMNS (c.name AS customer, p.name AS product));
SELECT count(*) FROM pg_get_keywords() WHERE word IN ('graph_table', 'property', 'vertex', 'edge');
```

```text
ERROR:  syntax error at or near "PROPERTY"
LINE 1: CREATE PROPERTY GRAPH shop_graph
               ^
ERROR:  syntax error at or near "MATCH"
LINE 1: SELECT * FROM GRAPH_TABLE (shop_graph MATCH (c IS customers)...
                                              ^
 count 
-------
     0
(1 row)
```

A SQL/PGQ patch set has been under development for PostgreSQL for several release cycles; check the release notes of
the version you run rather than assuming. Today the engines with SQL/PGQ are Oracle Database 23ai and DuckDB through
the community `duckpgq` extension. Neither MySQL, MariaDB nor SQLite implement it.

The portable alternative is a plain join chain (or a recursive CTE for variable-length paths, see
[Window functions and CTEs](06-window-functions-and-ctes.md)). This is the same "customers who bought what Alice
bought" query, and it runs unchanged on all four engines:

```sql
SELECT DISTINCT c2.name AS also_bought_by, p.name AS product
FROM customers c1
JOIN orders o1       ON o1.customer_id = c1.customer_id
JOIN order_items i1  ON i1.order_id = o1.order_id
JOIN products p      ON p.product_id = i1.product_id
JOIN order_items i2  ON i2.product_id = p.product_id
JOIN orders o2       ON o2.order_id = i2.order_id
JOIN customers c2    ON c2.customer_id = o2.customer_id
WHERE c1.name = 'Alice Martin' AND c2.customer_id <> c1.customer_id
ORDER BY product, also_bought_by;
```

```text
 also_bought_by |       product       
----------------+---------------------
 Bruno Rossi    | Learning SQL
 Frank Müller   | Learning SQL
 David Smith    | Mechanical Keyboard
 Bruno Rossi    | USB-C Hub
 Bruno Rossi    | UltraBook 14
 Bruno Rossi    | Wireless Mouse
(6 rows)
```

SQLite 3.55:

```text
╭────────────────┬─────────────────────╮
│ also_bought_by │       product       │
╞════════════════╪═════════════════════╡
│ Bruno Rossi    │ Learning SQL        │
│ Frank Müller   │ Learning SQL        │
│ David Smith    │ Mechanical Keyboard │
│ Bruno Rossi    │ USB-C Hub           │
│ Bruno Rossi    │ UltraBook 14        │
│ Bruno Rossi    │ Wireless Mouse      │
╰────────────────┴─────────────────────╯
```

Seven joins for a two-hop pattern is exactly the verbosity SQL/PGQ removes; the result is identical.

---

## 2. The engines: philosophy and strengths

### 2.1 PostgreSQL

Started as POSTGRES at UC Berkeley (Michael Stonebraker, 1986), gained SQL in 1995 (Postgres95) and became
PostgreSQL in 1996. Community-developed under a permissive licence, with no single owning company.

- **Philosophy:** correctness first, standards where the standard exists, and extensibility everywhere (types,
  operators, index methods, procedural languages, foreign data wrappers, extensions such as PostGIS, pgvector,
  TimescaleDB).
- **Strengths:** the richest type system of the open-source engines (arrays, ranges, `jsonb`, network types,
  user-defined types), transactional DDL, strict typing with good error messages, MVCC without read locks, advanced
  SQL (`LATERAL`, `MERGE`, `FILTER`, `DISTINCT ON`, `RETURNING`, SQL/JSON, temporal primary keys).
- **Trade-offs:** process-per-connection (needs a pooler at high connection counts), `VACUUM` to clean up old row
  versions, and some syntax that is PostgreSQL-only (`::` casts, `ILIKE`, `DISTINCT ON`) which leaks into code.
- **Release model:** one major version per year (September/October), five years of support.

### 2.2 MySQL

Created by MySQL AB (Michael "Monty" Widenius, David Axmark, Allan Larsson) in 1995, bought by Sun in 2008 and
by Oracle with Sun in 2010. Dual licence (GPL and commercial).

- **Philosophy:** speed and simplicity for web workloads, pluggable storage engines (InnoDB is the default and the only
  one you should use for transactional data), and forgiving behaviour that was tightened gradually (strict mode on by
  default since 5.7, `ONLY_FULL_GROUP_BY` since 5.7, enforced `CHECK` since 8.0.16).
- **Strengths:** ubiquity and tooling, simple and robust replication (binlog, GTIDs, Group Replication/InnoDB Cluster),
  clustered primary keys in InnoDB, predictable performance for simple OLTP queries.
- **Trade-offs:** no transactional DDL, no `RETURNING`, no `FULL OUTER JOIN`, no sequences or `MERGE`; JSON is good,
  but many analytical features arrived late (CTEs and window functions only in 8.0).
- **Release model:** since 2023, "LTS" releases (8.4 LTS, 2024) supported for years, and quarterly "Innovation"
  releases (9.x) that add features. This series uses 8.4 LTS.

### 2.3 MariaDB

A fork of MySQL started by Monty Widenius in 2009 when Oracle's acquisition was pending. Developed by the MariaDB
Foundation and MariaDB plc. It began as a drop-in replacement and has diverged steadily since 10.0.

- **Philosophy:** stay compatible with MySQL clients and dump files, but add features MySQL lacks, and add
  compatibility modes for other dialects (`sql_mode=ORACLE` with a PL/SQL-like procedural language).
- **Strengths over MySQL:** sequences (`CREATE SEQUENCE`), `RETURNING` on `INSERT`/`DELETE`/`REPLACE`,
  `INTERSECT`/`EXCEPT` years earlier, system-versioned (temporal) tables, `FETCH FIRST ... WITH TIES`, Galera
  multi-primary clustering built in, more storage engines (ColumnStore, Spider, MyRocks).
- **Trade-offs:** the MySQL compatibility is no longer complete. MySQL 8 features such as the `->>` JSON operator,
  `INSERT ... AS alias ON DUPLICATE KEY`, and the `utf8mb4_0900_*` collations are missing or different, and the
  replication and JSON implementations differ internally (MariaDB's `JSON` is an alias for `LONGTEXT` with a check).
- **Release model:** yearly LTS releases (11.4 LTS in 2024) and short-term rolling releases.

### 2.4 SQLite

Written by D. Richard Hipp in 2000. Public domain. Not a server: a C library that reads and writes a single file.
Probably the most widely deployed database engine (every phone, every browser, most desktop applications).

- **Philosophy:** "small, fast, reliable, choose any three". Zero configuration, the database is a file, backward
  compatibility of the file format is guaranteed, and the SQL dialect follows PostgreSQL where it can ("What would
  PostgreSQL do?").
- **Strengths:** embedded and serverless, very fast for local reads, transactional DDL, `RETURNING`, `UPSERT`, window
  functions, CTEs, JSON functions, `STRICT` tables when you want real typing.
- **Trade-offs:** **dynamic typing** (type affinity; a column declared `INT` happily stores `'12abc'` unless the table
  is `STRICT`), a single writer at a time, few built-in functions (no `LPAD`, no `REGEXP_REPLACE`), foreign keys off by
  default, limited `ALTER TABLE`, no users or permissions, no stored procedures.

### 2.5 SQL Server

Microsoft's engine, which began in 1989 as a port of Sybase SQL Server and separated from Sybase in the mid-1990s.
The dialect is **Transact-SQL (T-SQL)**. Runs on Windows and Linux; Azure SQL Database is the managed cloud form.

- **Philosophy:** an integrated platform (engine, SSIS, SSRS, SSAS, tooling in SSMS/Visual Studio), strong optimizer,
  and a procedural dialect in which batches, variables and control flow are first-class.
- **Strengths:** mature optimizer and tooling, columnstore indexes, in-memory OLTP, temporal tables, `MERGE`,
  `OUTPUT`, rich T-SQL procedural code, excellent Windows integration.
- **Dialect traits:** `[bracket]` identifiers, `TOP (n)`, `+` for string concatenation, `IDENTITY(1,1)`, `OUTPUT`
  instead of `RETURNING`, case-insensitive default collation, locking `READ COMMITTED` by default (row versioning with
  `READ_COMMITTED_SNAPSHOT` is opt-in on-premises, on by default in Azure SQL Database). Recent versions closed several
  gaps: `GREATEST`/`LEAST`, `IS [NOT] DISTINCT FROM`, `WINDOW` clause and `GENERATE_SERIES` in 2022; native JSON type,
  `REGEXP_*` functions and the `||` concatenation operator in 2025 (check the documentation for your exact build).

### 2.6 Oracle Database

The first commercial SQL database (Relational Software Inc., 1979). The procedural language is **PL/SQL**,
modelled on Ada.

- **Philosophy:** the enterprise database: everything built in (partitioning, RAC clustering, Data Guard,
  flashback, advanced security), backward compatibility over decades.
- **Strengths:** multi-version read consistency since the 1980s, `MATCH_RECOGNIZE`, `MODEL`, flashback queries,
  very mature PL/SQL, and in 23ai SQL/PGQ, JSON relational duality views and a vector type.
- **Dialect traits:** `''` is NULL, `VARCHAR2`, `NUMBER`, `DATE` includes a time of day, `DUAL`, `ROWNUM` (and since
  12c `FETCH FIRST`), `NVL`, `DECODE`, `CONNECT BY` for hierarchies, no transactional DDL. 23ai finally added a `BOOLEAN`
  SQL type, `SELECT` without `FROM DUAL`, `IF [NOT] EXISTS` in DDL, and `GROUP BY` column aliases.

### 2.7 Others worth knowing

| Engine | What it is | SQL dialect notes |
|---|---|---|
| **DuckDB** | In-process analytical (OLAP) database, "SQLite for analytics". Columnar, vectorised, reads Parquet/CSV/JSON directly. | PostgreSQL-flavoured parser plus "friendly SQL": `GROUP BY ALL`, `SELECT * EXCLUDE (...)`, `FROM tbl` without `SELECT`, `QUALIFY`, list and struct types. Property graphs via the `duckpgq` extension. |
| **CockroachDB** | Distributed SQL database with PostgreSQL wire protocol and mostly PostgreSQL syntax. Data is range-sharded and replicated with Raft. | `SERIALIZABLE` by default, so code that never saw a serialization failure on PostgreSQL must now retry. Some PostgreSQL features (certain extensions, triggers in older versions) are missing. |
| **ClickHouse** | Columnar OLAP server for very large, append-heavy data. | Its own dialect: case-sensitive function names, `FINAL`, `ARRAY JOIN`, `LIMIT BY`, `SAMPLE`; `UPDATE`/`DELETE` are asynchronous mutations or lightweight deletes, and there are no multi-statement ACID transactions in the classic sense. Do not expect OLTP semantics. |

Many other systems speak "PostgreSQL-compatible" (Amazon Aurora PostgreSQL, AlloyDB, YugabyteDB, Neon) or
"MySQL-compatible" (Aurora MySQL, TiDB, PlanetScale/Vitess) dialects. Compatibility usually means the wire protocol and
the common syntax; edge cases differ, and the sections below are the place to look for them.

### 2.8 Summary

| | PostgreSQL 19 | MySQL 8.4 | MariaDB 11.4 | SQLite 3.55 | SQL Server 2025 | Oracle 23ai |
|---|---|---|---|---|---|---|
| Architecture | Client/server, process per connection | Client/server, thread per connection | Client/server, thread pool available | Embedded library | Client/server | Client/server |
| Licence | PostgreSQL (permissive) | GPLv2 / commercial | GPLv2 | Public domain | Commercial (free Express/Developer) | Commercial (free 23ai Free edition) |
| Typing | Strict, rich | Strict with `sql_mode` | Strict with `sql_mode` | Dynamic (affinity), `STRICT` tables opt-in | Strict | Strict |
| Procedural language | PL/pgSQL (+ PL/Python, PL/Perl, ...) | SQL/PSM-like | SQL/PSM-like, PL/SQL-like in Oracle mode | None | T-SQL | PL/SQL |
| Sweet spot | General purpose, complex queries, extensibility | Web OLTP, read scaling | Web OLTP, MySQL replacement, Galera | Embedded, local, edge, tests | Microsoft shops, BI | Large enterprise |

---

## 3. Feature matrix at a glance

Every "yes" or "no" for the four open-source engines below was checked by running the statement in this guide. SQL
Server and Oracle columns come from their documentation (not run).

| Feature | PostgreSQL 19 | MySQL 8.4 | MariaDB 11.4 | SQLite 3.55 | SQL Server 2025 | Oracle 23ai |
|---|---|---|---|---|---|---|
| Delimited identifier | `"x"` | `` `x` `` (`"x"` with `ANSI_QUOTES`) | `` `x` `` (`"x"` with `ANSI_QUOTES`) | `"x"`, `` `x` ``, `[x]` | `[x]`, `"x"` | `"x"` |
| Unquoted names folded to | lower case | as written (table names may be case-sensitive on disk) | as written | as written, matched case-insensitively | as written, collation decides | UPPER case |
| `\|\|` concatenates | yes | no (logical OR) unless `PIPES_AS_CONCAT` | no unless `PIPES_AS_CONCAT` / `ORACLE` mode | yes | yes in 2025, `+` traditionally | yes |
| `''` is NULL | no | no | no | no | no | **yes** |
| `BOOLEAN` type | yes | alias of `TINYINT(1)` | alias of `TINYINT(1)` | no (0/1 integers) | no (`BIT`) | yes (23ai) |
| Identity column | `GENERATED ... AS IDENTITY` | `AUTO_INCREMENT` | `AUTO_INCREMENT` | `INTEGER PRIMARY KEY` (rowid) | `IDENTITY(1,1)` | `GENERATED ... AS IDENTITY` |
| Sequences | yes | no | yes | no | yes | yes |
| `LIMIT n OFFSET m` | yes | yes | yes | yes | no | no |
| `FETCH FIRST n ROWS ONLY` | yes | no | yes | no | with `OFFSET` | yes |
| `TOP n` | no | no | no | no | yes | no |
| Upsert | `ON CONFLICT` | `ON DUPLICATE KEY UPDATE` | `ON DUPLICATE KEY UPDATE` | `ON CONFLICT`, `INSERT OR REPLACE` | `MERGE` | `MERGE` |
| `MERGE` | yes (15+) | no | no | no | yes | yes |
| `RETURNING` | `INSERT`/`UPDATE`/`DELETE`/`MERGE` | no | `INSERT`/`DELETE`/`REPLACE` | `INSERT`/`UPDATE`/`DELETE` | `OUTPUT` | `RETURNING ... INTO` (PL/SQL), SQL `RETURNING` in 23ai |
| Recursive CTE | yes | yes (8.0) | yes (10.2) | yes (3.8.3) | yes (no `RECURSIVE` keyword) | yes |
| Window functions | yes | yes (8.0) | yes (10.2) | yes (3.25) | yes | yes |
| `FULL OUTER JOIN` | yes | **no** | **no** | yes (3.39) | yes | yes |
| `INTERSECT` / `EXCEPT` | yes | yes (8.0.31) | yes (10.3) | yes | yes | yes (`MINUS` traditionally) |
| `CHECK` enforced | yes | yes (8.0.16; parsed and ignored before) | yes (10.2.1) | yes | yes | yes |
| Transactional DDL | yes | no | no | yes | mostly | no |
| Default isolation | Read Committed | Repeatable Read | Repeatable Read | Serializable | Read Committed (locking) | Read Committed |
| `NULLS FIRST/LAST` | yes | no | no | yes | no | yes |
| Default NULL position (ASC) | last | first | first | first | first | last |
| `IS DISTINCT FROM` | yes | no (`<=>`) | no (`<=>`) | yes (and `IS`/`IS NOT`) | yes (2022) | no (`DECODE(a, b, 0, 1) = 1` trick) |
| `FROM DUAL` | no | yes | yes | no | no | yes (optional in 23ai) |
| `SELECT` without `FROM` | yes | yes | yes | yes | yes | 23ai only |
| SQL/JSON (`JSON_VALUE`, `JSON_TABLE`) | yes (17) | `JSON_VALUE`, `JSON_TABLE` | `JSON_VALUE`, `JSON_TABLE` | own `json_*` functions | yes | yes |
| `MATCH_RECOGNIZE` | no | no | no | no | no | yes |
| SQL/PGQ `GRAPH_TABLE` | no | no | no | no | no | yes |

---

## 4. Identifiers, literals, concatenation, NULL and booleans

### 4.1 Identifier quoting and case sensitivity

The standard says unquoted identifiers are folded to **upper case** and quoted identifiers keep their case. Oracle
follows that. PostgreSQL folds to **lower** case instead (a historic deviation it keeps). MySQL and MariaDB do not
fold at all: column names are always case-insensitive, while table names map to files or dictionary entries whose
case sensitivity depends on `lower_case_table_names` and the operating system. SQLite keeps the original spelling but
matches names case-insensitively.

PostgreSQL:

```sql
CREATE TABLE "Mixed" ("Id" int, name text);
INSERT INTO "Mixed" VALUES (1, 'x');
SELECT * FROM mixed;
SELECT id FROM "Mixed";
SELECT "Id", NAME FROM "Mixed";
SELECT `Id` FROM "Mixed";
CREATE TABLE Plain (Id int);
SELECT relname FROM pg_class WHERE relname ILIKE 'plain';
```

```text
CREATE TABLE
INSERT 0 1
ERROR:  relation "mixed" does not exist
LINE 1: SELECT * FROM mixed;
                      ^
ERROR:  column "id" does not exist
LINE 1: SELECT id FROM "Mixed";
               ^
HINT:  Perhaps you meant to reference the column "Mixed.Id".
 Id | name 
----+------
  1 | x
(1 row)

ERROR:  syntax error at or near "FROM"
LINE 1: SELECT `Id` FROM "Mixed";
                    ^
CREATE TABLE
 relname 
---------
 plain
(1 row)
```

Once a name was created with quotes and capital letters, every query must quote it forever. `Plain` was folded to
`plain` at creation, so `Plain`, `PLAIN` and `plain` all work. **Rule: in PostgreSQL, create everything in lower case
without quotes.**

MySQL 8.4 (MariaDB 11.4 gives the same results and the same error):

```sql
CREATE TABLE `Mixed` (`Id` int, name text);
INSERT INTO `Mixed` VALUES (1, 'x');
SELECT * FROM mixed;
SELECT id, NAME FROM Mixed;
SELECT "Id" FROM Mixed;
SELECT @@lower_case_table_names;
SET SESSION sql_mode = CONCAT(@@sql_mode, ',ANSI_QUOTES');
SELECT "Id" FROM "Mixed";
```

```text
ERROR 1146 (42S02) at line 3: Table 'g14.mixed' doesn't exist
+------+------+
| id   | NAME |
+------+------+
|    1 | x    |
+------+------+
+----+
| Id |
+----+
| Id |
+----+
+--------------------------+
| @@lower_case_table_names |
+--------------------------+
|                        0 |
+--------------------------+
+------+
| Id   |
+------+
|    1 |
+------+
```

Three lessons. Column names are case-insensitive (`id`, `NAME` work). Table names are case-sensitive on Linux with the
default `lower_case_table_names=0` (on Windows the default is 1 and on macOS 2, so a schema developed on a laptop can
break on a Linux server). And without `ANSI_QUOTES`, `"Id"` is a **string literal**, so the query returns the text
`Id` instead of failing: a silent bug when you port PostgreSQL code.

SQLite 3.55:

```sql
CREATE TABLE "Mixed" ("Id" int, name text);
INSERT INTO "Mixed" VALUES (1, 'x');
SELECT * FROM mixed;
SELECT id, NAME FROM MIXED;
SELECT `Id`, [name] FROM Mixed;
SELECT "nosuchcol" FROM Mixed;
```

```text
╭────┬──────╮
│ Id │ name │
╞════╪══════╡
│  1 │ x    │
╰────┴──────╯
╭────┬──────╮
│ Id │ name │
╞════╪══════╡
│  1 │ x    │
╰────┴──────╯
╭────┬──────╮
│ Id │ name │
╞════╪══════╡
│  1 │ x    │
╰────┴──────╯
Parse error near line 6: no such column: "nosuchcol" - should this be a string literal in single-quotes?
  SELECT "nosuchcol" FROM Mixed;
         ^--- error here
```

SQLite accepts all three quoting styles for compatibility. Historically it also treated a double-quoted string that
matched no column as a string literal (the "double-quoted string literal" misfeature); the `sqlite3` shell disables
that, which is why the last query fails, but a library compiled with default options may still accept it.

| | Standard | PostgreSQL | MySQL/MariaDB | SQLite | SQL Server | Oracle |
|---|---|---|---|---|---|---|
| Quote character | `"` | `"` | `` ` `` (`"` with `ANSI_QUOTES`) | `"` `` ` `` `[ ]` | `[ ]` and `"` (with `QUOTED_IDENTIFIER ON`) | `"` |
| Unquoted folding | upper | lower | none | none | none | upper |
| Column name matching | exact after folding | exact after folding | case-insensitive | case-insensitive | per collation (usually CI) | exact after folding |
| Max identifier length | implementation-defined | 63 bytes (silently truncated) | 64 characters | unlimited | 128 | 128 bytes (since 12.2) |

**Portable practice:** lower-case `snake_case` names, never quoted, never reserved words, at most 30 characters.

### 4.2 String literals and escapes

Single quotes delimit strings everywhere, and a single quote inside is doubled (`'It''s'`). Double quotes are
identifiers in the standard, but string literals in MySQL and MariaDB by default:

```sql
SELECT 'It''s' AS doubled;
SELECT "double" AS dq;
```

PostgreSQL:

```text
 doubled 
---------
 It's
(1 row)

ERROR:  column "double" does not exist
LINE 1: SELECT "double" AS dq;
               ^
```

MySQL 8.4 (MariaDB identical):

```text
+---------+
| doubled |
+---------+
| It's    |
+---------+
+--------+
| dq     |
+--------+
| double |
+--------+
```

SQLite 3.55:

```text
╭─────────╮
│ doubled │
╞═════════╡
│ It's    │
╰─────────╯
Parse error near line 2: no such column: "double" - should this be a string literal in single-quotes?
  SELECT "double" AS dq;
         ^--- error here
```

Backslash escapes are the other trap. MySQL and MariaDB interpret `\'`, `\n`, `\\` inside ordinary strings (unless
`NO_BACKSLASH_ESCAPES` is set). PostgreSQL (with the default `standard_conforming_strings = on`) and SQLite treat
backslash as an ordinary character; PostgreSQL offers `E'...'` strings when you want C-style escapes.

```sql
SELECT 'It\'s' AS backslash;
```

MySQL 8.4 and MariaDB 11.4:

```text
+-----------+
| backslash |
+-----------+
| It's      |
+-----------+
```

PostgreSQL:

```text
ERROR:  unterminated quoted string at or near "' AS backslash;"
LINE 1: SELECT 'It\'s' AS backslash;
                     ^
```

SQLite 3.55:

```text
Parse error near line 1: unrecognized token: "' AS backslash;"
  SELECT 'It\'s' AS backslash;
               ^--- error here
```

In SQLite and PostgreSQL `'It\'` is a complete string, so what follows is an unterminated literal. The reverse port is
worse: a Windows path `'C:\new'` written for PostgreSQL becomes `C:` + newline + `ew` in MySQL. Use parameters for data
and the doubled quote for literals.

| Literal | Standard | PostgreSQL | MySQL/MariaDB | SQLite | SQL Server | Oracle |
|---|---|---|---|---|---|---|
| Embedded quote | `''` | `''` | `''` or `\'` | `''` | `''` | `''` |
| Backslash escapes | no | only in `E'...'` | yes by default | no | no | no |
| Dollar quoting | no | `$$...$$`, `$tag$...$tag$` | no | no | no | `q'[...]'` |
| Unicode string | `U&'\00e9'` | `U&'\00e9'` | `_utf8mb4'...'` | none needed | `N'...'` | `N'...'`, `UNISTR` |

### 4.3 Concatenation

`||` is the standard concatenation operator. In MySQL and MariaDB it is a synonym for logical `OR`, so
`'abc' || 'def'` evaluates two strings as numbers (both 0) and returns 0, without an error.

```sql
SELECT 'a' || 'b' || 'c' AS pipes, CONCAT('a', 'b', 'c') AS fn, CONCAT_WS('-', 'a', NULL, 'c') AS ws;
```

PostgreSQL:

```text
 pipes | fn  | ws  
-------+-----+-----
 abc   | abc | a-c
(1 row)
```

MySQL 8.4 and MariaDB 11.4:

```text
+-------+------+------+
| pipes | fn   | ws   |
+-------+------+------+
|     0 | abc  | a-c  |
+-------+------+------+
```

SQLite 3.55 (`CONCAT` and `CONCAT_WS` were added in 3.44):

```text
╭───────┬─────┬─────╮
│ pipes │ fn  │ ws  │
╞═══════╪═════╪═════╡
│ abc   │ abc │ a-c │
╰───────┴─────┴─────╯
```

`CONCAT()` exists in all four engines (and SQL Server and Oracle), which makes it look like the portable choice. It
is not, because of NULL handling: see 4.4 and section 15. `PIPES_AS_CONCAT` in `sql_mode` makes MySQL and MariaDB
treat `||` as concatenation:

```sql
SET SESSION sql_mode = CONCAT(@@sql_mode, ',PIPES_AS_CONCAT');
SELECT 'abc' || 'def' AS pipes, 'x' || NULL AS with_null;
```

MySQL 8.4 (MariaDB identical):

```text
+--------+-----------+
| pipes  | with_null |
+--------+-----------+
| abcdef | NULL      |
+--------+-----------+
```

### 4.4 NULL and the empty string

In every engine here, `''` is a zero-length string and is **not** NULL:

```sql
SELECT '' IS NULL AS empty_is_null, LENGTH('') AS len_empty,
       COALESCE(NULLIF('', ''), 'was empty') AS nullif_trick;
```

PostgreSQL:

```text
 empty_is_null | len_empty | nullif_trick 
---------------+-----------+--------------
 f             |         0 | was empty
(1 row)
```

MySQL 8.4 and MariaDB 11.4:

```text
+---------------+-----------+--------------+
| empty_is_null | len_empty | nullif_trick |
+---------------+-----------+--------------+
|             0 |         0 | was empty    |
+---------------+-----------+--------------+
```

SQLite 3.55:

```text
╭───────────────┬───────────┬──────────────╮
│ empty_is_null │ len_empty │ nullif_trick │
╞═══════════════╪═══════════╪══════════════╡
│             0 │         0 │ was empty    │
╰───────────────┴───────────┴──────────────╯
```

**Oracle is the exception.** In Oracle, a zero-length `VARCHAR2` *is* NULL. That has consequences everywhere:

```sql
-- Oracle Database 23ai (not run)
SELECT CASE WHEN '' IS NULL THEN 'null' ELSE 'not null' END AS r FROM dual;  -- 'null'
SELECT LENGTH('') FROM dual;                                                -- NULL, not 0
SELECT 'x' || NULL FROM dual;                                               -- 'x' (NULL treated as '')
INSERT INTO t (name) VALUES ('');            -- fails if name is NOT NULL
SELECT * FROM t WHERE name = '';             -- never matches anything
```

Code ported *to* Oracle that stores `''` to mean "known to be empty" loses that distinction; code ported *from*
Oracle that relies on `'x' || NULL = 'x'` gets NULL everywhere else. MariaDB's `sql_mode=ORACLE` imitates part of this:

```sql
SET SESSION sql_mode = 'ORACLE';
SELECT 'x' || NULL AS with_null, CONCAT('x', NULL) AS concat_null, NVL('', 'empty') AS nvl_empty;
```

MariaDB 11.4:

```text
+-----------+-------------+-----------+
| with_null | concat_null | nvl_empty |
+-----------+-------------+-----------+
| x         | x           |           |
+-----------+-------------+-----------+
```

Concatenation ignores NULL, Oracle style, but `''` is still not NULL (`NVL('', 'empty')` returns the empty string).

### 4.5 Booleans

PostgreSQL has a real `boolean` type and rejects arithmetic on it. MySQL and MariaDB accept `BOOLEAN` but store
`TINYINT(1)`, and `TRUE`/`FALSE` are just `1` and `0`. SQLite has no boolean type at all (since 3.23 it recognises the
keywords `TRUE` and `FALSE` as 1 and 0).

```sql
SELECT TRUE AS t, FALSE AS f, TRUE + TRUE AS sum_bool;
```

PostgreSQL:

```text
ERROR:  operator does not exist: boolean + boolean
LINE 1: SELECT TRUE AS t, FALSE AS f, TRUE + TRUE AS sum_bool;
                                           ^
DETAIL:  No operator of that name accepts the given argument types.
HINT:  You might need to add explicit type casts.
```

MySQL 8.4 and MariaDB 11.4:

```text
+---+---+----------+
| t | f | sum_bool |
+---+---+----------+
| 1 | 0 |        2 |
+---+---+----------+
```

SQLite 3.55:

```text
╭───┬───┬──────────╮
│ t │ f │ sum_bool │
╞═══╪═══╪══════════╡
│ 1 │ 0 │        2 │
╰───┴───┴──────────╯
```

A bare boolean column as a predicate works in all four (`WHERE discontinued` returns the one discontinued product
everywhere), but not in SQL Server, which has no boolean expressions as values: there you write
`WHERE discontinued = 1` on a `BIT` column. Oracle 23ai added the `BOOLEAN` SQL type; older Oracle versions use
`NUMBER(1)` or `CHAR(1)` with a check.

```sql
SELECT count(*) AS n FROM products WHERE discontinued;
SELECT count(*) AS n FROM products WHERE discontinued = TRUE;
```

Both return `1` on all four engines. The most portable spelling is `discontinued = 1` on an integer column or
`discontinued = TRUE` on a boolean one; neither works in all six engines, which is why some schemas use `CHAR(1)` with
`'Y'`/`'N'`.

---

## 5. Generated keys: identity, auto-increment and sequences

| | Syntax | Get the new key |
|---|---|---|
| Standard (SQL:2003) | `id INT GENERATED ALWAYS AS IDENTITY` / `GENERATED BY DEFAULT AS IDENTITY` | `RETURNING` is not standard; JDBC `getGeneratedKeys()` |
| PostgreSQL | standard identity (preferred), or legacy `serial`/`bigserial` | `RETURNING id`, `currval()`, `lastval()` |
| MySQL | `id INT AUTO_INCREMENT PRIMARY KEY` | `LAST_INSERT_ID()` |
| MariaDB | `AUTO_INCREMENT`, or a `SEQUENCE` as a default | `LAST_INSERT_ID()`, `RETURNING id` |
| SQLite | `id INTEGER PRIMARY KEY` (alias of the rowid); add `AUTOINCREMENT` to forbid reuse of deleted ids | `last_insert_rowid()`, `RETURNING id` |
| SQL Server | `id INT IDENTITY(1,1)`; sequences since 2012 | `OUTPUT inserted.id`, `SCOPE_IDENTITY()` |
| Oracle | standard identity (12c+), sequences | `RETURNING id INTO :v` |

The standard identity syntax runs only on PostgreSQL among our four engines, and `NEXT VALUE FOR`, the standard way
to read a sequence, runs only on MariaDB:

```sql
CREATE TABLE t_ident (id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY, v VARCHAR(10));
CREATE SEQUENCE s_demo START WITH 100 INCREMENT BY 10;
SELECT NEXT VALUE FOR s_demo AS nv;
SELECT nextval('s_demo') AS nv;
```

PostgreSQL:

```text
CREATE TABLE
CREATE SEQUENCE
ERROR:  syntax error at or near "s_demo"
LINE 1: SELECT NEXT VALUE FOR s_demo AS nv;
                              ^
 nv  
-----
 100
(1 row)
```

MySQL 8.4:

```text
ERROR 1064 (42000) at line 1: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'IDENTITY PRIMARY KEY, v VARCHAR(10))' at line 1
ERROR 1064 (42000) at line 2: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'SEQUENCE s_demo START WITH 100 INCREMENT BY 10' at line 1
ERROR 1064 (42000) at line 3: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 's_demo AS nv' at line 1
ERROR 1305 (42000) at line 4: FUNCTION g14.nextval does not exist
```

MariaDB 11.4:

```text
ERROR 1064 (42000) at line 1: You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near 'IDENTITY PRIMARY KEY, v VARCHAR(10))' at line 1
+------+
| nv   |
+------+
|  100 |
+------+
ERROR 1064 (42000) at line 4: You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near ''s_demo') AS nv' at line 1
```

SQLite 3.55:

```text
Parse error near line 1: near "IDENTITY": syntax error
  CREATE TABLE t_ident (id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY, v VARCH
                                     error here ---^
Parse error near line 2: near "SEQUENCE": syntax error
  CREATE SEQUENCE s_demo START WITH 100 INCREMENT BY 10;
         ^--- error here
Parse error near line 3: near "FOR": syntax error
  SELECT NEXT VALUE FOR s_demo AS nv;
                    ^--- error here
Parse error near line 4: no such function: nextval
  SELECT nextval('s_demo') AS nv;
         ^--- error here
```

MariaDB also accepts its own `nextval(s_demo)` (an identifier, not a string) and `s_demo.nextval` in Oracle mode.
PostgreSQL's `nextval('s_demo')` takes a `regclass`, written as a string. Four engines, four spellings.

Behavioural differences matter more than syntax:

- **Gaps.** Every engine leaves gaps after rollbacks and failed inserts, because a sequence/auto-increment value is
  never handed back. Never use generated keys as a gap-free invoice number.
- **Explicit values.** `GENERATED ALWAYS` rejects an explicit id unless you write `OVERRIDING SYSTEM VALUE`;
  `AUTO_INCREMENT` accepts one and moves the counter past it; PostgreSQL's legacy `serial` accepts one and does **not**
  move the sequence, which causes duplicate-key errors later.
- **Reuse.** SQLite's plain `INTEGER PRIMARY KEY` may reuse the highest id after it is deleted; `AUTOINCREMENT`
  prevents that. InnoDB persists its counter since MySQL 8.0 (before that, a restart could reuse ids).
- **Bulk loads.** Copying data between engines means explicit ids, then resetting the generator:
  `ALTER TABLE ... ALTER COLUMN id RESTART WITH n` (PostgreSQL identity), `SELECT setval(...)` (serial),
  `ALTER TABLE ... AUTO_INCREMENT = n` (MySQL/MariaDB).

Portable approach: declare the key in each dialect's own syntax (DDL is rarely portable anyway, see section 18),
and let a data-access layer fetch the generated value.

---

## 6. Limiting rows: LIMIT, TOP and FETCH FIRST

Row limiting is the classic portability failure: it was missing from the standard until SQL:2008, so every vendor
invented its own syntax first.

```sql
SELECT name, price FROM products ORDER BY price DESC LIMIT 3;
SELECT name, price FROM products ORDER BY price DESC LIMIT 2 OFFSET 2;
SELECT name, price FROM products ORDER BY price DESC OFFSET 0 ROWS FETCH FIRST 3 ROWS ONLY;
SELECT name, price FROM products ORDER BY price LIMIT 2, 2;
```

PostgreSQL:

```text
      name      |  price  
----------------+---------
 ProBook 16     | 2199.00
 UltraBook 14   | 1299.00
 StudentBook 13 |  649.00
(3 rows)

       name       | price  
------------------+--------
 StudentBook 13   | 649.00
 Espresso Machine | 399.00
(2 rows)

      name      |  price  
----------------+---------
 ProBook 16     | 2199.00
 UltraBook 14   | 1299.00
 StudentBook 13 |  649.00
(3 rows)

ERROR:  LIMIT #,# syntax is not supported
LINE 1: SELECT name, price FROM products ORDER BY price LIMIT 2, 2;
                                                        ^
HINT:  Use separate LIMIT and OFFSET clauses.
```

MySQL 8.4:

```text
+----------------+---------+
| name           | price   |
+----------------+---------+
| ProBook 16     | 2199.00 |
| UltraBook 14   | 1299.00 |
| StudentBook 13 |  649.00 |
+----------------+---------+
+------------------+--------+
| name             | price  |
+------------------+--------+
| StudentBook 13   | 649.00 |
| Espresso Machine | 399.00 |
+------------------+--------+
ERROR 1064 (42000) at line 3: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'OFFSET 0 ROWS FETCH FIRST 3 ROWS ONLY' at line 1
+--------------+-------+
| name         | price |
+--------------+-------+
| Desk Lamp    | 35.00 |
| Learning SQL | 39.99 |
+--------------+-------+
```

MariaDB 11.4 runs all four statements (the `FETCH FIRST` result is the same three laptops; `FETCH FIRST` arrived
in 10.6). SQLite 3.55 runs `LIMIT`/`OFFSET` and `LIMIT 2, 2` but not `FETCH`:

```text
Parse error near line 3: near "OFFSET": syntax error
  ECT name, price FROM products ORDER BY price DESC OFFSET 0 ROWS FETCH FIRST 3 
                                      error here ---^
```

`LIMIT 2, 2` means "skip 2, take 2" in MySQL, MariaDB and SQLite: the offset comes **first**, the reverse of the
`LIMIT 2 OFFSET 2` order. That alone has caused many paging bugs.

| Engine | Top N | Skip M, take N | Ties |
|---|---|---|---|
| Standard | `FETCH FIRST n ROWS ONLY` | `OFFSET m ROWS FETCH NEXT n ROWS ONLY` | `FETCH FIRST n ROWS WITH TIES` |
| PostgreSQL | `LIMIT n` or `FETCH FIRST` | `LIMIT n OFFSET m` or standard | `WITH TIES` (13+) |
| MySQL 8.4 | `LIMIT n` | `LIMIT n OFFSET m`, `LIMIT m, n` | no (use `RANK()`) |
| MariaDB 11.4 | `LIMIT n` or `FETCH FIRST` | both | `WITH TIES` (10.6+) |
| SQLite | `LIMIT n` | `LIMIT n OFFSET m`, `LIMIT m, n` | no |
| SQL Server | `TOP (n)`, or `OFFSET 0 ROWS FETCH NEXT n ROWS ONLY` (requires `ORDER BY`) | `OFFSET m ROWS FETCH NEXT n ROWS ONLY` | `TOP (n) WITH TIES` |
| Oracle | `FETCH FIRST n ROWS ONLY` (12c+); `WHERE ROWNUM <= n` traditionally | `OFFSET m ROWS FETCH NEXT n ROWS ONLY` | `WITH TIES` |

```sql
-- SQL Server 2025 (not run)
SELECT TOP (3) name, price FROM products ORDER BY price DESC;
SELECT name, price FROM products ORDER BY price DESC OFFSET 2 ROWS FETCH NEXT 2 ROWS ONLY;

-- Oracle 23ai (not run); the ROWNUM form must sort in a subquery first
SELECT name, price FROM products ORDER BY price DESC FETCH FIRST 3 ROWS ONLY;
SELECT * FROM (SELECT name, price FROM products ORDER BY price DESC) WHERE ROWNUM <= 3;
```

`LIMIT` without `ORDER BY` returns an arbitrary subset in every engine; different engines (and different plans in
the same engine) return different rows. For large offsets, prefer keyset pagination (`WHERE price < :last_price ORDER
BY price DESC LIMIT n`), which is both faster and portable; see
[Indexes, query planning and performance](10-indexes-query-planning-and-performance.md).

The closest thing to universally portable row limiting is: `LIMIT n OFFSET m` for PostgreSQL, MySQL, MariaDB, SQLite
(and DuckDB, CockroachDB, ClickHouse), and `OFFSET ... FETCH` for SQL Server and Oracle. Nothing covers all six.

---

## 7. Upsert, MERGE and RETURNING

Details and concurrency semantics of these statements are in [Modifying data](07-modifying-data.md); here the focus
is on what ports.

### 7.1 Upsert

"Insert, or update if the key exists" has three syntaxes among our four engines. PostgreSQL and SQLite share one:

```sql
-- PostgreSQL and SQLite (identical text)
CREATE TABLE stock_count (sku text PRIMARY KEY, qty int NOT NULL);
INSERT INTO stock_count VALUES ('ACC-001', 10);
INSERT INTO stock_count VALUES ('ACC-001', 5), ('ACC-002', 7)
ON CONFLICT (sku) DO UPDATE SET qty = stock_count.qty + EXCLUDED.qty
RETURNING sku, qty;
SELECT * FROM stock_count ORDER BY sku;
```

PostgreSQL:

```text
CREATE TABLE
INSERT 0 1
   sku   | qty 
---------+-----
 ACC-001 |  15
 ACC-002 |   7
(2 rows)

INSERT 0 2
   sku   | qty 
---------+-----
 ACC-001 |  15
 ACC-002 |   7
(2 rows)
```

SQLite 3.55 (identical results; SQLite added this syntax in 3.24 and `RETURNING` in 3.35):

```text
╭─────────┬─────╮
│   sku   │ qty │
╞═════════╪═════╡
│ ACC-001 │  15 │
│ ACC-002 │   7 │
╰─────────┴─────╯
╭─────────┬─────╮
│   sku   │ qty │
╞═════════╪═════╡
│ ACC-001 │  15 │
│ ACC-002 │   7 │
╰─────────┴─────╯
```

MySQL uses `ON DUPLICATE KEY UPDATE`, which fires on a conflict with **any** unique index, not a named one. Since 8.0.19
the new row can be given an alias; the older `VALUES(col)` function is deprecated:

```sql
-- MySQL 8.4
CREATE TABLE stock_count (sku varchar(20) PRIMARY KEY, qty int NOT NULL);
INSERT INTO stock_count VALUES ('ACC-001', 10);
INSERT INTO stock_count VALUES ('ACC-001', 5), ('ACC-002', 7) AS new
ON DUPLICATE KEY UPDATE qty = stock_count.qty + new.qty;
SELECT ROW_COUNT();
SELECT * FROM stock_count ORDER BY sku;
```

```text
+-------------+
| ROW_COUNT() |
+-------------+
|           3 |
+-------------+
+---------+-----+
| sku     | qty |
+---------+-----+
| ACC-001 |  15 |
| ACC-002 |   7 |
+---------+-----+
```

`ROW_COUNT()` is 3: MySQL counts an updated row as 2 and an inserted row as 1, a convention that surprises code
checking "affected rows".

MariaDB 11.4 never adopted the `AS new` alias; it keeps `VALUES(col)` (or its synonym `VALUE(col)`), and adds
`RETURNING`:

```sql
-- MariaDB 11.4
CREATE TABLE stock_count (sku varchar(20) PRIMARY KEY, qty int NOT NULL);
INSERT INTO stock_count VALUES ('ACC-001', 10);
INSERT INTO stock_count VALUES ('ACC-001', 5), ('ACC-002', 7) AS new
ON DUPLICATE KEY UPDATE qty = stock_count.qty + new.qty;
INSERT INTO stock_count VALUES ('ACC-001', 5), ('ACC-002', 7)
ON DUPLICATE KEY UPDATE qty = stock_count.qty + VALUE(qty)
RETURNING sku, qty;
SELECT * FROM stock_count ORDER BY sku;
```

```text
ERROR 1064 (42000) at line 3: You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near 'AS new
ON DUPLICATE KEY UPDATE qty = stock_count.qty + new.qty' at line 1
+---------+-----+
| sku     | qty |
+---------+-----+
| ACC-001 |  15 |
| ACC-002 |   7 |
+---------+-----+
+---------+-----+
| sku     | qty |
+---------+-----+
| ACC-001 |  15 |
| ACC-002 |   7 |
+---------+-----+
```

So the "modern" MySQL syntax does not run on MariaDB, and the MariaDB syntax prints deprecation warnings on MySQL.
`VALUES(qty)` is the one form both accept today.

SQLite also has `INSERT OR REPLACE` (alias `REPLACE INTO`, which MySQL and MariaDB also have). It is **not** an
upsert: it deletes the conflicting row and inserts a new one, so unspecified columns get their defaults, delete
triggers fire and `ON DELETE CASCADE` children disappear:

```sql
INSERT OR REPLACE INTO stock_count VALUES ('ACC-001', 1);
SELECT * FROM stock_count ORDER BY sku;
```

SQLite 3.55:

```text
╭─────────┬─────╮
│   sku   │ qty │
╞═════════╪═════╡
│ ACC-001 │   1 │
│ ACC-002 │   7 │
╰─────────┴─────╯
```

| | PostgreSQL | MySQL 8.4 | MariaDB 11.4 | SQLite | SQL Server / Oracle |
|---|---|---|---|---|---|
| Syntax | `ON CONFLICT (cols) DO UPDATE / DO NOTHING` (+ `DO SELECT` in 19) | `ON DUPLICATE KEY UPDATE`, `INSERT IGNORE` | same as MySQL minus row alias | `ON CONFLICT ... DO UPDATE / DO NOTHING`, `INSERT OR IGNORE/REPLACE` | `MERGE` |
| Proposed row | `EXCLUDED.col` | `new.col` (alias) or `VALUES(col)` | `VALUES(col)` | `excluded.col` | source alias |
| Conflict target | named columns or constraint | any unique key | any unique key | named columns (optional) | the `ON` condition |
| Atomic under concurrency | yes | yes | yes | yes (single writer) | not without `HOLDLOCK`/serializable (SQL Server) |

### 7.2 MERGE

`MERGE` (SQL:2003, extended in 2008) is the standard statement for "synchronise a target with a source". PostgreSQL
has it since 15 (with `RETURNING` since 17), SQL Server since 2008 and Oracle since 9i. **MySQL, MariaDB and SQLite do
not have it.**

```sql
CREATE TABLE notes (id INT PRIMARY KEY, body VARCHAR(20));
INSERT INTO notes VALUES (1, 'first'), (2, 'second') RETURNING id, body;
UPDATE notes SET body = 'changed' WHERE id = 2 RETURNING id, body;
DELETE FROM notes WHERE id = 1 RETURNING id, body;
MERGE INTO notes t USING (SELECT 3 AS id, 'third' AS body) s ON t.id = s.id
WHEN NOT MATCHED THEN INSERT (id, body) VALUES (s.id, s.body);
SELECT * FROM notes ORDER BY id;
```

PostgreSQL:

```text
CREATE TABLE
 id |  body  
----+--------
  1 | first
  2 | second
(2 rows)

INSERT 0 2
 id |  body   
----+---------
  2 | changed
(1 row)

UPDATE 1
 id | body  
----+-------
  1 | first
(1 row)

DELETE 1
MERGE 1
 id |  body   
----+---------
  2 | changed
  3 | third
(2 rows)
```

MySQL 8.4 (the table stays empty because the first `INSERT` already failed, so the final `SELECT` prints nothing):

```text
ERROR 1064 (42000) at line 2: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'RETURNING id, body' at line 1
ERROR 1064 (42000) at line 3: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'RETURNING id, body' at line 1
ERROR 1064 (42000) at line 4: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'RETURNING id, body' at line 1
ERROR 1064 (42000) at line 5: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'MERGE INTO notes t USING (SELECT 3 AS id, 'third' AS body) s ON t.id = s.id
WHEN' at line 1
```

MariaDB 11.4 (`INSERT ... RETURNING` and `DELETE ... RETURNING` work, `UPDATE ... RETURNING` does not):

```text
+----+--------+
| id | body   |
+----+--------+
|  1 | first  |
|  2 | second |
+----+--------+
ERROR 1064 (42000) at line 3: You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near 'RETURNING id, body' at line 1
+----+-------+
| id | body  |
+----+-------+
|  1 | first |
+----+-------+
ERROR 1064 (42000) at line 5: You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near 'MERGE INTO notes t USING (SELECT 3 AS id, 'third' AS body) s ON t.id = s.id
W...' at line 1
+----+--------+
| id | body   |
+----+--------+
|  2 | second |
+----+--------+
```

SQLite 3.55 (`RETURNING` everywhere, no `MERGE`):

```text
╭────┬────────╮
│ id │  body  │
╞════╪════════╡
│  1 │ first  │
│  2 │ second │
╰────┴────────╯
╭────┬─────────╮
│ id │  body   │
╞════╪═════════╡
│  2 │ changed │
╰────┴─────────╯
╭────┬───────╮
│ id │ body  │
╞════╪═══════╡
│  1 │ first │
╰────┴───────╯
Parse error near line 5: near "MERGE": syntax error
  MERGE INTO notes t USING (SELECT 3 AS id, 'third' AS body) s ON t.id = s.id WH
  ^--- error here
╭────┬─────────╮
│ id │  body   │
╞════╪═════════╡
│  2 │ changed │
╰────┴─────────╯
```

The same `MERGE` in SQL Server and Oracle:

```sql
-- SQL Server 2025 (not run); the terminating semicolon is mandatory for MERGE
MERGE INTO notes AS t
USING (SELECT 3 AS id, 'third' AS body) AS s ON t.id = s.id
WHEN MATCHED THEN UPDATE SET body = s.body
WHEN NOT MATCHED BY TARGET THEN INSERT (id, body) VALUES (s.id, s.body)
WHEN NOT MATCHED BY SOURCE THEN DELETE
OUTPUT $action, inserted.id, deleted.id;

-- Oracle 23ai (not run); no AS before table aliases, no NOT MATCHED BY SOURCE
MERGE INTO notes t
USING (SELECT 3 AS id, 'third' AS body FROM dual) s ON (t.id = s.id)
WHEN MATCHED THEN UPDATE SET t.body = s.body
WHEN NOT MATCHED THEN INSERT (id, body) VALUES (s.id, s.body);
```

PostgreSQL 17 added `WHEN NOT MATCHED BY SOURCE` and `merge_action()` (the SQL Server `$action` equivalent); see
section 17. Even where `MERGE` exists, its concurrency behaviour differs: PostgreSQL's `MERGE` can fail with a unique
violation if a concurrent transaction inserts the same key, which `INSERT ... ON CONFLICT` handles; SQL Server needs
`WITH (HOLDLOCK)` for the same safety. For single-row upserts prefer the engine's native upsert.

### 7.3 RETURNING and OUTPUT

| | `INSERT` | `UPDATE` | `DELETE` | `MERGE` | Old and new values |
|---|---|---|---|---|---|
| PostgreSQL 19 | `RETURNING` | `RETURNING` | `RETURNING` | `RETURNING` (17+) | `RETURNING old.col, new.col` (18+) |
| MySQL 8.4 | no | no | no | n/a | n/a |
| MariaDB 11.4 | `RETURNING` (10.5+) | no | `RETURNING` (10.0+) | n/a | no |
| SQLite 3.55 | `RETURNING` | `RETURNING` | `RETURNING` | n/a | no (new values only) |
| SQL Server | `OUTPUT inserted.*` | `OUTPUT deleted.*, inserted.*` | `OUTPUT deleted.*` | `OUTPUT $action, ...` | yes |
| Oracle | `RETURNING ... INTO` (PL/SQL); 23ai adds `OLD`/`NEW` | same | same | no | 23ai |

```sql
-- SQL Server 2025 (not run)
UPDATE products SET price = price * 1.10
OUTPUT deleted.price AS old_price, inserted.price AS new_price
WHERE sku = 'ACC-001';
```

The MySQL workaround is `LAST_INSERT_ID()` for a single generated key, or a `SELECT` after the write inside the same
transaction. Code that depends on `RETURNING` is the single biggest obstacle when moving PostgreSQL applications to
MySQL.

---

## 8. Built-in functions: dates, strings, regex, JSON

The function library is where dialects diverge the most, because the standard defines comparatively few functions
and every vendor filled the gaps on its own. The full catalogue for PostgreSQL is in
[Expressions and built-in functions](05-expressions-and-built-in-functions.md).

### 8.1 Dates and times

The same report (month of a date, add a month, days between two dates, first day of the month) written for each
engine:

```sql
-- PostgreSQL
SELECT CURRENT_DATE IS NOT NULL AS has_date,
       EXTRACT(YEAR FROM DATE '2026-03-15') AS y,
       DATE '2026-03-15' + INTERVAL '1 month' AS plus_month,
       DATE '2026-03-15' - DATE '2026-01-01' AS days_between,
       to_char(DATE '2026-03-15', 'YYYY-MM') AS ym,
       date_trunc('month', TIMESTAMP '2026-03-15 10:20') AS month_start;
```

```text
 has_date |  y   |     plus_month      | days_between |   ym    |     month_start     
----------+------+---------------------+--------------+---------+---------------------
 t        | 2026 | 2026-04-15 00:00:00 |           73 | 2026-03 | 2026-03-01 00:00:00
(1 row)
```

```sql
-- MySQL 8.4 and MariaDB 11.4
SELECT CURRENT_DATE IS NOT NULL AS has_date,
       EXTRACT(YEAR FROM DATE '2026-03-15') AS y,
       DATE '2026-03-15' + INTERVAL 1 MONTH AS plus_month,
       DATEDIFF(DATE '2026-03-15', DATE '2026-01-01') AS days_between,
       DATE_FORMAT(DATE '2026-03-15', '%Y-%m') AS ym,
       DATE_FORMAT(TIMESTAMP '2026-03-15 10:20', '%Y-%m-01 00:00:00') AS month_start;
```

```text
+----------+------+------------+--------------+---------+---------------------+
| has_date | y    | plus_month | days_between | ym      | month_start         |
+----------+------+------------+--------------+---------+---------------------+
|        1 | 2026 | 2026-04-15 |           73 | 2026-03 | 2026-03-01 00:00:00 |
+----------+------+------------+--------------+---------+---------------------+
```

```sql
-- SQLite 3.55: dates are TEXT (or numbers); there is no DATE type and no INTERVAL
SELECT CURRENT_DATE IS NOT NULL AS has_date,
       CAST(strftime('%Y', '2026-03-15') AS INTEGER) AS y,
       date('2026-03-15', '+1 month') AS plus_month,
       julianday('2026-03-15') - julianday('2026-01-01') AS days_between,
       strftime('%Y-%m', '2026-03-15') AS ym,
       datetime('2026-03-15 10:20', 'start of month') AS month_start;
```

```text
╭──────────┬──────┬────────────┬──────────────┬─────────┬─────────────────────╮
│ has_date │  y   │ plus_month │ days_between │   ym    │     month_start     │
╞══════════╪══════╪════════════╪══════════════╪═════════╪═════════════════════╡
│        1 │ 2026 │ 2026-04-15 │         73.0 │ 2026-03 │ 2026-03-01 00:00:00 │
╰──────────┴──────┴────────────┴──────────────┴─────────┴─────────────────────╯
```

Only `CURRENT_DATE` and `EXTRACT` are shared by three of the four (SQLite has no `EXTRACT`). Note also that PostgreSQL
returns a `timestamp` for `date + interval`, MySQL a `DATE`.

Month arithmetic at the end of a month is a real semantic difference, not just syntax:

```sql
SELECT DATE '2026-01-31' + INTERVAL '1' MONTH AS jan31_plus_month;   -- PostgreSQL, MySQL, MariaDB
SELECT date('2026-01-31', '+1 month') AS jan31_plus_month;           -- SQLite
```

PostgreSQL:

```text
  jan31_plus_month   
---------------------
 2026-02-28 00:00:00
(1 row)
```

MySQL 8.4 and MariaDB 11.4:

```text
+------------------+
| jan31_plus_month |
+------------------+
| 2026-02-28       |
+------------------+
```

SQLite 3.55:

```text
╭──────────────────╮
│ jan31_plus_month │
╞══════════════════╡
│ 2026-03-03       │
╰──────────────────╯
```

SQLite normalises "February 31" by overflowing into March; the others clamp to the last day of February. (SQLite
3.46+ has a `'ceiling'`/`'floor'` modifier to choose the behaviour explicitly.) Billing code ported from one to the
other changes its due dates silently.

| Task | Standard | PostgreSQL | MySQL/MariaDB | SQLite | SQL Server | Oracle |
|---|---|---|---|---|---|---|
| Now | `CURRENT_TIMESTAMP` | same, `now()` | same, `NOW()` | `CURRENT_TIMESTAMP` (UTC text) | `SYSDATETIME()`, `GETDATE()` | `SYSTIMESTAMP` |
| Today | `CURRENT_DATE` | same | same, `CURDATE()` | same | `CAST(GETDATE() AS date)`; `CURRENT_DATE` in 2025 | `TRUNC(SYSDATE)` |
| Part of date | `EXTRACT(YEAR FROM d)` | same, `date_part` | same, `YEAR(d)` | `strftime('%Y', d)` | `DATEPART(year, d)`, `YEAR(d)` | `EXTRACT` |
| Add | `d + INTERVAL '1' MONTH` | `d + interval '1 month'` | `d + INTERVAL 1 MONTH`, `DATE_ADD` | `date(d, '+1 month')` | `DATEADD(month, 1, d)` | `ADD_MONTHS(d, 1)` |
| Difference in days | `d1 - d2` (interval) | `d1 - d2` (integer for dates) | `DATEDIFF(d1, d2)` | `julianday(d1) - julianday(d2)` | `DATEDIFF(day, d2, d1)` | `d1 - d2` (number) |
| Truncate | none | `date_trunc('month', d)` | `DATE_FORMAT` tricks, `LAST_DAY` | `date(d, 'start of month')` | `DATETRUNC(month, d)` (2022) | `TRUNC(d, 'MM')` |
| Format | none (SQL:2016 `CAST ... FORMAT`) | `to_char(d, 'YYYY-MM')` | `DATE_FORMAT(d, '%Y-%m')` | `strftime('%Y-%m', d)` | `FORMAT(d, 'yyyy-MM')` | `TO_CHAR(d, 'YYYY-MM')` |
| Time zone type | `TIMESTAMP WITH TIME ZONE` | `timestamptz` (stored as UTC) | `TIMESTAMP` (UTC, 1970-2038), `DATETIME` (none) | none | `datetimeoffset` | `TIMESTAMP WITH TIME ZONE` |

Note the `DATEDIFF` argument order: MySQL is `DATEDIFF(later, earlier)`, SQL Server is
`DATEDIFF(unit, earlier, later)`.

### 8.2 Strings

```sql
SELECT UPPER('abc') AS up, LENGTH('Müller') AS len, CHAR_LENGTH('Müller') AS chars,
       SUBSTR('database', 1, 4) AS sub4, REPLACE('a-b-c', '-', '+') AS rep, TRIM('  x  ') AS tr;
SELECT POSITION('b' IN 'abc') AS pos, LEFT('database', 4) AS lft, LPAD('7', 3, '0') AS pad;
SELECT INSTR('abc', 'c') AS instr;
```

PostgreSQL:

```text
 up  | len | chars | sub4 |  rep  | tr 
-----+-----+-------+------+-------+----
 ABC |   6 |     6 | data | a+b+c | x
(1 row)

 pos | lft  | pad 
-----+------+-----
   2 | data | 007
(1 row)

ERROR:  function instr(unknown, unknown) does not exist
LINE 1: SELECT INSTR('abc', 'c') AS instr;
               ^
DETAIL:  There is no function of that name.
```

MySQL 8.4 and MariaDB 11.4:

```text
+------+-----+-------+------+-------+------+
| up   | len | chars | sub4 | rep   | tr   |
+------+-----+-------+------+-------+------+
| ABC  |   7 |     6 | data | a+b+c | x    |
+------+-----+-------+------+-------+------+
+-----+------+------+
| pos | lft  | pad  |
+-----+------+------+
|   2 | data | 007  |
+-----+------+------+
+-------+
| instr |
+-------+
|     3 |
+-------+
```

**`LENGTH` counts bytes in MySQL and MariaDB** (`ü` is 2 bytes in UTF-8, so 7) and characters in PostgreSQL and
SQLite (6). `CHAR_LENGTH` is the standard character count and agrees everywhere it exists. SQLite lacks several of
these functions:

```sql
-- SQLite 3.55
SELECT UPPER('abc') AS up, LENGTH('Müller') AS len, OCTET_LENGTH('Müller') AS bytes,
       SUBSTR('database', 1, 4) AS sub4, REPLACE('a-b-c', '-', '+') AS rep, TRIM('  x  ') AS tr;
SELECT LEFT('database', 4);
SELECT LPAD('7', 3, '0');
SELECT substr('000' || '7', -3) AS pad_trick, INSTR('abc', 'b') AS pos;
```

```text
╭─────┬─────┬───────┬──────┬───────┬────╮
│ up  │ len │ bytes │ sub4 │  rep  │ tr │
╞═════╪═════╪═══════╪══════╪═══════╪════╡
│ ABC │   6 │     7 │ data │ a+b+c │ x  │
╰─────┴─────┴───────┴──────┴───────┴────╯
Parse error near line 2: no such function: LEFT
  SELECT LEFT('database', 4);
         ^--- error here
Parse error near line 3: no such function: LPAD
  SELECT LPAD('7', 3, '0');
         ^--- error here
╭───────────┬─────╮
│ pad_trick │ pos │
╞═══════════╪═════╡
│ 007       │   2 │
╰───────────┴─────╯
```

| Task | Standard | PostgreSQL | MySQL/MariaDB | SQLite | SQL Server | Oracle |
|---|---|---|---|---|---|---|
| Characters | `CHAR_LENGTH(s)` | `length`, `char_length` | `CHAR_LENGTH` (`LENGTH` = bytes) | `length` | `LEN` (ignores trailing spaces) | `LENGTH` |
| Substring | `SUBSTRING(s FROM 2 FOR 3)` | both forms, `substr` | `SUBSTRING(s, 2, 3)`, `SUBSTR` | `substr`, `substring` | `SUBSTRING(s, 2, 3)` | `SUBSTR` |
| Find | `POSITION(x IN s)` | `position`, `strpos` | `POSITION`, `LOCATE`, `INSTR` | `instr` | `CHARINDEX(x, s)` | `INSTR` |
| Pad | `LPAD` (SQL:2023) | `lpad` | `LPAD` | none | none (`RIGHT(REPLICATE(...))`) | `LPAD` |
| Aggregate to string | `LISTAGG` (SQL:2016) | `string_agg` | `GROUP_CONCAT` | `group_concat`, `string_agg` (3.44) | `STRING_AGG` | `LISTAGG` |

`GROUP_CONCAT` in MySQL and MariaDB silently truncates at `group_concat_max_len` (1024 bytes by default), a classic
production surprise.

### 8.3 Regular expressions

```sql
-- MySQL, MariaDB and SQLite
SELECT name FROM products WHERE name REGEXP '^[A-C]' ORDER BY name;
SELECT REGEXP_REPLACE('ACC-001', '[0-9]+', '#') AS rr;
SELECT REGEXP_SUBSTR('ACC-001', '[0-9]+') AS rs;
SELECT 'abc' REGEXP 'B' AS ci_match;
```

```sql
-- PostgreSQL
SELECT name FROM products WHERE name ~ '^[A-C]' ORDER BY name;
SELECT regexp_replace('ACC-001', '[0-9]+', '#') AS rr, regexp_substr('ACC-001', '[0-9]+') AS rs,
       'abc' ~ 'B' AS cs, 'abc' ~* 'B' AS ci, 'abc' SIMILAR TO '(a|b)%' AS sim;
```

PostgreSQL:

```text
       name        
-------------------
 Bluetooth Speaker
 Cast Iron Pan
 Chef Knife
(3 rows)

  rr   | rs  | cs | ci | sim 
-------+-----+----+----+-----
 ACC-# | 001 | f  | t  | t
(1 row)
```

MySQL 8.4 (MariaDB 11.4 identical):

```text
+-------------------+
| name              |
+-------------------+
| Bluetooth Speaker |
| Cast Iron Pan     |
| Chef Knife        |
+-------------------+
+-------+
| rr    |
+-------+
| ACC-# |
+-------+
+------+
| rs   |
+------+
| 001  |
+------+
+----------+
| ci_match |
+----------+
|        1 |
+----------+
```

SQLite 3.55:

```text
╭───────────────────╮
│       name        │
╞═══════════════════╡
│ Bluetooth Speaker │
│ Cast Iron Pan     │
│ Chef Knife        │
╰───────────────────╯
Parse error near line 2: no such function: REGEXP_REPLACE
  SELECT REGEXP_REPLACE('ACC-001', '[0-9]+', '#') AS rr;
         ^--- error here
Parse error near line 3: no such function: REGEXP_SUBSTR
  SELECT REGEXP_SUBSTR('ACC-001', '[0-9]+') AS rs;
         ^--- error here
╭──────────╮
│ ci_match │
╞══════════╡
│        0 │
╰──────────╯
```

Three differences hide here. **Case sensitivity:** MySQL and MariaDB regex matching follows the column or literal
collation, which is case-insensitive by default, so `'abc' REGEXP 'B'` is true; PostgreSQL `~` and SQLite `REGEXP` are
case-sensitive. **Availability:** SQLite's core library has only the `REGEXP` *operator syntax* and no implementation;
the `sqlite3` shell ships one, but an application linking SQLite must register its own `regexp()` function or load an
extension. **Flavour:** PostgreSQL uses Henry Spencer's ARE engine, MySQL 8 ICU, MariaDB PCRE2, SQL Server 2025 RE2,
Oracle POSIX ERE with extensions; look-behind, `\d` and Unicode classes differ. The standard's own regex functions
(`LIKE_REGEX`, `SUBSTRING_REGEX`, XQuery syntax) are implemented by almost no one; PostgreSQL's `SIMILAR TO` is the
SQL:1999 variant.

### 8.4 JSON

Every engine stores JSON and has path functions; the operators differ. The shop `products.attributes` column is
`jsonb` in PostgreSQL, `JSON` in MySQL (binary format), `JSON` = `LONGTEXT` plus a `json_valid` check in MariaDB, and
`TEXT` with a check in SQLite.

```sql
-- PostgreSQL
SELECT sku, attributes->>'brand' AS brand, (attributes->>'ram_gb')::int AS ram
FROM products WHERE attributes @> '{"brand":"Nimbus"}' ORDER BY sku;
SELECT sku, JSON_VALUE(attributes, '$.brand') AS brand FROM products
WHERE JSON_VALUE(attributes, '$.ram_gb' RETURNING int) >= 16 ORDER BY sku;
SELECT json_build_object('sku', sku, 'price', price) AS obj FROM products WHERE sku = 'LAP-001';
SELECT json_agg(sku ORDER BY sku) AS arr FROM products WHERE category_id = 3;
```

```text
   sku   | brand  | ram 
---------+--------+-----
 LAP-001 | Nimbus |  16
 LAP-002 | Nimbus |  32
(2 rows)

   sku   | brand  
---------+--------
 LAP-001 | Nimbus
 LAP-002 | Nimbus
(2 rows)

                  obj                   
----------------------------------------
 {"sku" : "LAP-001", "price" : 1299.00}
(1 row)

                arr                
-----------------------------------
 ["LAP-001", "LAP-002", "LAP-003"]
(1 row)
```

```sql
-- MySQL 8.4
SELECT sku, attributes->>'$.brand' AS brand, CAST(attributes->'$.ram_gb' AS UNSIGNED) AS ram
FROM products WHERE JSON_CONTAINS(attributes, '{"brand":"Nimbus"}') ORDER BY sku;
SELECT sku, JSON_VALUE(attributes, '$.brand') AS brand FROM products
WHERE JSON_VALUE(attributes, '$.ram_gb' RETURNING SIGNED) >= 16 ORDER BY sku;
SELECT JSON_OBJECT('sku', sku, 'price', price) AS obj FROM products WHERE sku = 'LAP-001';
SELECT JSON_ARRAYAGG(sku) AS arr FROM products WHERE category_id = 3;
```

```text
+---------+--------+------+
| sku     | brand  | ram  |
+---------+--------+------+
| LAP-001 | Nimbus |   16 |
| LAP-002 | Nimbus |   32 |
+---------+--------+------+
+---------+--------+
| sku     | brand  |
+---------+--------+
| LAP-001 | Nimbus |
| LAP-002 | Nimbus |
+---------+--------+
+--------------------------------------+
| obj                                  |
+--------------------------------------+
| {"sku": "LAP-001", "price": 1299.00} |
+--------------------------------------+
+-----------------------------------+
| arr                               |
+-----------------------------------+
| ["LAP-001", "LAP-002", "LAP-003"] |
+-----------------------------------+
```

```sql
-- MariaDB 11.4: no ->> operator, but JSON_ARRAYAGG accepts ORDER BY
SELECT sku, JSON_UNQUOTE(JSON_EXTRACT(attributes, '$.brand')) AS brand, JSON_VALUE(attributes, '$.ram_gb') + 0 AS ram
FROM products WHERE JSON_CONTAINS(attributes, '{"brand":"Nimbus"}') ORDER BY sku;
SELECT sku, attributes->>'$.brand' AS brand FROM products WHERE sku = 'LAP-001';
SELECT JSON_ARRAYAGG(sku ORDER BY sku) AS arr FROM products WHERE category_id = 3;
```

```text
+---------+--------+------+
| sku     | brand  | ram  |
+---------+--------+------+
| LAP-001 | Nimbus |   16 |
| LAP-002 | Nimbus |   32 |
+---------+--------+------+
ERROR 1064 (42000) at line 3: You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near '>>'$.brand' AS brand FROM products WHERE sku = 'LAP-001'' at line 1
+---------------------------------+
| arr                             |
+---------------------------------+
| ["LAP-001","LAP-002","LAP-003"] |
+---------------------------------+
```

```sql
-- SQLite 3.55: ->> accepts a bare key or a JSON path
SELECT sku, attributes->>'$.brand' AS brand, attributes->>'ram_gb' AS ram
FROM products WHERE attributes->>'brand' = 'Nimbus' ORDER BY sku;
SELECT json_object('sku', sku, 'price', price) AS obj FROM products WHERE sku = 'LAP-001';
SELECT json_group_array(sku) AS arr FROM (SELECT sku FROM products WHERE category_id = 3 ORDER BY sku);
```

```text
╭─────────┬────────┬─────╮
│   sku   │ brand  │ ram │
╞═════════╪════════╪═════╡
│ LAP-001 │ Nimbus │  16 │
│ LAP-002 │ Nimbus │  32 │
╰─────────┴────────┴─────╯
╭──────────────────────────────────╮
│               obj                │
╞══════════════════════════════════╡
│ {"sku":"LAP-001","price":1299.0} │
╰──────────────────────────────────╯
╭─────────────────────────────────╮
│               arr               │
╞═════════════════════════════════╡
│ ["LAP-001","LAP-002","LAP-003"] │
╰─────────────────────────────────╯
```

Observations: `->>` means "key name" in PostgreSQL but "JSON path" in MySQL (SQLite accepts both); MariaDB does not
have it at all. The serialised text differs (`{"sku" : ...}`, `{"sku": ...}`, `{"sku":...}`), so never compare JSON
as strings across engines. The price became `1299.0` in SQLite because the column is `REAL`. The most portable
subset is SQL/JSON `JSON_VALUE(doc, '$.path')`, which PostgreSQL 17+, MySQL 8.0.21+, MariaDB, SQL Server and Oracle
all support (SQLite does not; use `json_extract`). See
[JSON, arrays, full-text and special types](08-json-arrays-full-text-and-special-types.md) for indexing.

---

## 9. Query features: CTEs, windows, joins, set operations, grouping

### 9.1 CTEs and window functions

These used to be the big portability gap; they no longer are. A recursive CTE and a window function run unchanged on
all four engines (and on SQL Server and Oracle, with the small caveat that SQL Server rejects the `RECURSIVE` keyword
and Oracle did not require it before 23ai):

```sql
WITH RECURSIVE chain AS (
  SELECT employee_id, name, manager_id, 1 AS depth FROM employees WHERE employee_id = 6
  UNION ALL
  SELECT e.employee_id, e.name, e.manager_id, c.depth + 1
  FROM employees e JOIN chain c ON e.employee_id = c.manager_id
)
SELECT depth, name FROM chain ORDER BY depth;

SELECT name, department, salary,
       RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rnk
FROM employees WHERE department IN ('Sales', 'Support')
ORDER BY department, rnk, name;
```

PostgreSQL:

```text
 depth |    name     
-------+-------------
     1 | Luca Romano
     2 | Paolo Ricci
     3 | Marco Greco
     4 | Sofia Conti
(4 rows)

      name      | department |  salary   | rnk 
----------------+------------+-----------+-----
 Laura Ferri    | Sales      | 105000.00 |   1
 Anna Marino    | Sales      |  68000.00 |   2
 Matteo Galli   | Sales      |  61000.00 |   3
 Elena Bruno    | Support    |  70000.00 |   1
 Davide Moretti | Support    |  52000.00 |   2
 Sara Lombardi  | Support    |  52000.00 |   2
(6 rows)
```

MySQL 8.4 and MariaDB 11.4 return the same rows. SQLite 3.55 too, except that `salary` is a `REAL` column there:

```text
╭────────────────┬────────────┬──────────┬─────╮
│      name      │ department │  salary  │ rnk │
╞════════════════╪════════════╪══════════╪═════╡
│ Laura Ferri    │ Sales      │ 105000.0 │   1 │
│ Anna Marino    │ Sales      │  68000.0 │   2 │
│ Matteo Galli   │ Sales      │  61000.0 │   3 │
│ Elena Bruno    │ Support    │  70000.0 │   1 │
│ Davide Moretti │ Support    │  52000.0 │   2 │
│ Sara Lombardi  │ Support    │  52000.0 │   2 │
╰────────────────┴────────────┴──────────┴─────╯
```

| | PostgreSQL | MySQL | MariaDB | SQLite | SQL Server | Oracle |
|---|---|---|---|---|---|---|
| Non-recursive CTE | 8.4 | 8.0 | 10.2 | 3.8.3 | 2005 | 9i R2 |
| Recursive CTE | 8.4 | 8.0 | 10.2 | 3.8.3 | 2005 (no `RECURSIVE` keyword) | 11g R2 (plus `CONNECT BY`) |
| Window functions | 8.4 | 8.0 | 10.2 | 3.25 | 2005 (full frames 2012) | 8i |
| `FILTER (WHERE ...)` on aggregates | 9.4 | no | no | 3.30 | no | no |
| `WINDOW w AS (...)` clause | yes | yes | yes | yes | 2022 | 21c |
| `GROUPS` frames, `EXCLUDE` | 11 | no | no | 3.28 | no | 21c |
| `IGNORE NULLS` | 19 | no | no | no | 2022 (`FIRST_VALUE`/`LAST_VALUE`) | yes |
| Data-modifying CTE (`WITH x AS (DELETE ... RETURNING)`) | yes | no | no | no | no | no |
| `MATERIALIZED` / `NOT MATERIALIZED` hint | 12 | no | no | 3.35 | no | `/*+ MATERIALIZE */` hint |

When targeting MySQL 5.7, older MariaDB or old SQLite builds (some mobile platforms ship old SQLite versions), check
these minimum versions first. Details in [Window functions and CTEs](06-window-functions-and-ctes.md).

### 9.2 FULL OUTER JOIN

MySQL and MariaDB have never implemented `FULL OUTER JOIN`. SQLite added it (with `RIGHT JOIN`) in 3.39 (2022).

```sql
SELECT c.name AS category, p.sku
FROM (SELECT * FROM categories WHERE category_id IN (3, 4, 8)) AS c
FULL OUTER JOIN (SELECT * FROM products WHERE price > 1000 OR sku = 'HOM-001') AS p
  ON p.category_id = c.category_id
ORDER BY c.name, p.sku;
```

PostgreSQL:

```text
  category   |   sku   
-------------+---------
 Accessories | (null)
 Books       | (null)
 Laptops     | LAP-001
 Laptops     | LAP-002
 (null)      | HOM-001
(5 rows)
```

MySQL 8.4 (MariaDB gives the same error):

```text
ERROR 1064 (42000) at line 1: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'FULL OUTER JOIN (SELECT * FROM products WHERE price > 1000 OR sku = 'HOM-001') A' at line 3
```

SQLite 3.55 (same rows, different NULL placement, see 9.4):

```text
╭─────────────┬─────────╮
│  category   │   sku   │
╞═════════════╪═════════╡
│ NULL        │ HOM-001 │
│ Accessories │ NULL    │
│ Books       │ NULL    │
│ Laptops     │ LAP-001 │
│ Laptops     │ LAP-002 │
╰─────────────┴─────────╯
```

The portable rewrite is a `LEFT JOIN` plus the unmatched right-side rows. Use `UNION ALL` with a `NOT EXISTS` filter
rather than `LEFT JOIN UNION RIGHT JOIN`: plain `UNION` would also collapse genuine duplicate rows.

```sql
SELECT c.name AS category, p.sku
FROM (SELECT * FROM categories WHERE category_id IN (3, 4, 8)) AS c
LEFT JOIN (SELECT * FROM products WHERE price > 1000 OR sku = 'HOM-001') AS p
  ON p.category_id = c.category_id
UNION ALL
SELECT NULL, p.sku
FROM (SELECT * FROM products WHERE price > 1000 OR sku = 'HOM-001') AS p
WHERE NOT EXISTS (SELECT 1 FROM categories c
                  WHERE c.category_id IN (3, 4, 8) AND c.category_id = p.category_id)
ORDER BY category, sku;
```

MySQL 8.4 (MariaDB 11.4 identical):

```text
+-------------+---------+
| category    | sku     |
+-------------+---------+
| NULL        | HOM-001 |
| Accessories | NULL    |
| Books       | NULL    |
| Laptops     | LAP-001 |
| Laptops     | LAP-002 |
+-------------+---------+
```

### 9.3 INTERSECT and EXCEPT

Long missing from MySQL (added in 8.0.31, October 2022); MariaDB has had them since 10.3. Oracle traditionally spells
`EXCEPT` as `MINUS` (21c accepts `EXCEPT` too).

```sql
SELECT customer_id FROM orders WHERE status = 'delivered'
INTERSECT
SELECT customer_id FROM orders WHERE status = 'pending' ORDER BY 1;

SELECT customer_id FROM customers EXCEPT SELECT customer_id FROM orders ORDER BY 1;
```

PostgreSQL (all four engines return the same rows):

```text
 customer_id 
-------------
           1
(1 row)

 customer_id 
-------------
           8
          10
(2 rows)
```

`INTERSECT ALL` and `EXCEPT ALL` (keep duplicates) exist in PostgreSQL, MySQL 8.0.31+ and MariaDB 10.5+, but not in
SQLite (`near "ALL": syntax error`) or SQL Server.

### 9.4 Where NULLs sort

The standard leaves the position of NULL in `ORDER BY` implementation-defined. PostgreSQL and Oracle treat NULL as
larger than every value (last in ascending order); MySQL, MariaDB, SQLite and SQL Server treat it as smaller (first).

```sql
SELECT name, city FROM customers WHERE customer_id IN (1, 8, 10) ORDER BY city;
SELECT name, city FROM customers WHERE customer_id IN (1, 8, 10) ORDER BY city NULLS LAST;
SELECT name, city FROM customers WHERE customer_id IN (1, 8, 10) ORDER BY city IS NULL, city;
```

PostgreSQL (all three statements give the same order, because NULL is already last):

```text
     name     |   city    
--------------+-----------
 Alice Martin | Paris
 Jonas Berg   | Stockholm
 Hugo Silva   | (null)
(3 rows)
```

MySQL 8.4 (MariaDB 11.4 identical):

```text
+--------------+-----------+
| name         | city      |
+--------------+-----------+
| Hugo Silva   | NULL      |
| Alice Martin | Paris     |
| Jonas Berg   | Stockholm |
+--------------+-----------+
ERROR 1064 (42000) at line 2: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'NULLS LAST' at line 1
+--------------+-----------+
| name         | city      |
+--------------+-----------+
| Alice Martin | Paris     |
| Jonas Berg   | Stockholm |
| Hugo Silva   | NULL      |
+--------------+-----------+
```

SQLite 3.55 (supports `NULLS LAST` since 3.30):

```text
╭──────────────┬───────────╮
│     name     │   city    │
╞══════════════╪═══════════╡
│ Hugo Silva   │ NULL      │
│ Alice Martin │ Paris     │
│ Jonas Berg   │ Stockholm │
╰──────────────┴───────────╯
╭──────────────┬───────────╮
│     name     │   city    │
╞══════════════╪═══════════╡
│ Alice Martin │ Paris     │
│ Jonas Berg   │ Stockholm │
│ Hugo Silva   │ NULL      │
╰──────────────┴───────────╯
╭──────────────┬───────────╮
│     name     │   city    │
╞══════════════╪═══════════╡
│ Alice Martin │ Paris     │
│ Jonas Berg   │ Stockholm │
│ Hugo Silva   │ NULL      │
╰──────────────┴───────────╯
```

`ORDER BY col IS NULL, col` works everywhere a boolean expression can be sorted (PostgreSQL, MySQL, MariaDB, SQLite);
for SQL Server and Oracle use `ORDER BY CASE WHEN col IS NULL THEN 1 ELSE 0 END, col`, which works in all six. That
`CASE` form is exactly what sqlglot generates (section 19). Aggregates such as `MIN`/`MAX` are not affected (they skip
NULLs everywhere), but keyset pagination and "top N" queries on nullable columns are.

### 9.5 GROUP BY strictness

The standard (SQL:1999 feature T301, "functional dependencies") allows a non-aggregated column in the select list only
if it is functionally dependent on the `GROUP BY` columns, for example `name` when grouping by the primary key. Engines
differ in how strictly they enforce it.

```sql
SELECT country, name, count(*) AS n FROM customers
WHERE country IN ('IT', 'FR') GROUP BY country ORDER BY country;

SELECT c.customer_id, c.name, count(o.order_id) AS orders
FROM customers c JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.customer_id ORDER BY orders DESC, c.customer_id LIMIT 3;
```

PostgreSQL:

```text
ERROR:  column "customers.name" must appear in the GROUP BY clause or be used in an aggregate function
LINE 1: SELECT country, name, count(*) AS n FROM customers
                        ^
 customer_id |      name      | orders 
-------------+----------------+--------
           1 | Alice Martin   |      4
           2 | Bruno Rossi    |      3
           3 | Chiara Bianchi |      2
(3 rows)
```

MySQL 8.4 (default `sql_mode` includes `ONLY_FULL_GROUP_BY`):

```text
ERROR 1055 (42000) at line 1: Expression #2 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'g14.customers.name' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
+-------------+----------------+--------+
| customer_id | name           | orders |
+-------------+----------------+--------+
|           1 | Alice Martin   |      4 |
|           2 | Bruno Rossi    |      3 |
|           3 | Chiara Bianchi |      2 |
+-------------+----------------+--------+
```

MariaDB 11.4 (its default `sql_mode` does **not** include `ONLY_FULL_GROUP_BY`):

```text
+---------+--------------+---+
| country | name         | n |
+---------+--------------+---+
| FR      | Alice Martin | 1 |
| IT      | Bruno Rossi  | 2 |
+---------+--------------+---+
+-------------+----------------+--------+
| customer_id | name           | orders |
+-------------+----------------+--------+
|           1 | Alice Martin   |      4 |
|           2 | Bruno Rossi    |      3 |
|           3 | Chiara Bianchi |      2 |
+-------------+----------------+--------+
```

SQLite 3.55 accepts both, like MariaDB. Italy has two customers, so "the" name for IT is meaningless: MariaDB and SQLite
return an arbitrary one. PostgreSQL and MySQL both know that `name` depends on the primary key `customer_id` and accept
the second query. (SQL Server and Oracle reject the second query too: they do not implement functional-dependency
detection, so every column must be listed in `GROUP BY`.)

The arbitrary choice is not even consistent between the lenient engines. SQLite documents a special rule: with a single
`min()` or `max()` aggregate, bare columns come from the row that holds the minimum or maximum. MariaDB has no such rule:

```sql
SELECT country, name, max(created_at) AS latest FROM customers
WHERE country IN ('IT', 'FR') GROUP BY country ORDER BY country;
```

SQLite 3.55:

```text
╭─────────┬────────────────┬─────────────────────╮
│ country │      name      │       latest        │
╞═════════╪════════════════╪═════════════════════╡
│ FR      │ Alice Martin   │ 2025-01-15 10:00:00 │
│ IT      │ Chiara Bianchi │ 2025-03-21 14:10:00 │
╰─────────┴────────────────┴─────────────────────╯
```

MariaDB 11.4:

```text
+---------+--------------+---------------------+
| country | name         | latest              |
+---------+--------------+---------------------+
| FR      | Alice Martin | 2025-01-15 10:00:00 |
| IT      | Bruno Rossi  | 2025-03-21 14:10:00 |
+---------+--------------+---------------------+
```

On MariaDB the row is internally inconsistent: Bruno Rossi joined on 2025-02-03, but the `latest` date belongs to
Chiara. Portable code lists every non-aggregated column in `GROUP BY`, or uses a window function or `ANY_VALUE()`
(SQL:2023; PostgreSQL 16+, MySQL 5.7+, not MariaDB or SQLite) to say "any value is fine". Turn on
`ONLY_FULL_GROUP_BY` in MariaDB to catch these at development time.

### 9.6 Aggregates over empty input and empty grouping sets

An aggregate query without `GROUP BY` always returns exactly one row, even over zero input rows; with `GROUP BY` it
returns one row per group, so zero rows when there are no groups. All engines agree on that, but only PostgreSQL
supports the standard empty grouping set `GROUP BY ()`:

```sql
SELECT count(*) AS n, max(price) AS mx FROM products WHERE price < 0;
SELECT count(*) AS n FROM products WHERE price < 0 GROUP BY category_id;
SELECT count(*) AS n FROM products WHERE price < 0 GROUP BY ();
```

PostgreSQL:

```text
 n |   mx   
---+--------
 0 | (null)
(1 row)

 n 
---
(0 rows)

 n 
---
 0
(1 row)
```

MySQL 8.4 (the empty second result prints nothing; MariaDB is identical):

```text
+---+------+
| n | mx   |
+---+------+
| 0 | NULL |
+---+------+
ERROR 1064 (42000) at line 3: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near ')' at line 1
```

SQLite 3.55:

```text
╭───┬──────╮
│ n │  mx  │
╞═══╪══════╡
│ 0 │ NULL │
╰───┴──────╯
╭───╮
│ n │
╘═══╛
Parse error near line 3: near ")": syntax error
  t(*) AS n FROM products WHERE price < 0 GROUP BY ();
                                      error here ---^
```

Note that `count(*)` is 0 but `max()` and `sum()` are NULL over empty input in every engine: wrap sums in
`COALESCE(SUM(x), 0)` when a report needs a zero.

`ROLLUP` has two spellings. The standard `GROUP BY ROLLUP (country)` runs on PostgreSQL and MySQL 8.4 (and SQL Server,
Oracle); MySQL's older `GROUP BY country WITH ROLLUP` runs on MySQL, MariaDB and SQL Server. MariaDB 11.4 only has the
`WITH ROLLUP` form and SQLite has neither:

```sql
SELECT country, count(*) AS n FROM customers WHERE country IN ('IT','FR') GROUP BY country WITH ROLLUP;
SELECT country, count(*) AS n FROM customers WHERE country IN ('IT','FR') GROUP BY ROLLUP (country);
```

PostgreSQL:

```text
ERROR:  syntax error at or near "WITH"
LINE 1: ...ers WHERE country IN ('IT','FR') GROUP BY country WITH ROLLU...
                                                             ^
 country | n 
---------+---
 (null)  | 3
 FR      | 1
 IT      | 2
(3 rows)
```

MariaDB 11.4:

```text
+---------+---+
| country | n |
+---------+---+
| FR      | 1 |
| IT      | 2 |
| NULL    | 3 |
+---------+---+
ERROR 1630 (42000) at line 2: FUNCTION g14.ROLLUP does not exist. Check the 'Function Name Parsing and Resolution' section in the Reference Manual
```

(Notice the NULL ordering difference again: the PostgreSQL output is unordered, so the grand-total row happens to come
first.)

### 9.7 DUAL and SELECT without FROM

```sql
SELECT 1 + 1 AS two FROM DUAL;
SELECT 1 + 1 AS two;
```

PostgreSQL:

```text
ERROR:  relation "dual" does not exist
LINE 1: SELECT 1 + 1 AS two FROM DUAL;
                                 ^
 two 
-----
   2
(1 row)
```

MySQL and MariaDB accept both (`DUAL` is a keyword there). SQLite:

```text
Parse error near line 1: no such table: DUAL
╭─────╮
│ two │
╞═════╡
│   2 │
╰─────╯
```

Oracle required `FROM DUAL` until 23ai; SQL Server never had `DUAL`. The portable form is `SELECT expr` without
`FROM`, which runs on everything except Oracle before 23ai. If you must support old Oracle, create a one-row table
named `dual` in the other engines.

### 9.8 IS DISTINCT FROM

The standard null-safe comparison `a IS DISTINCT FROM b` (true when one side is NULL and the other is not) has a
different spelling in almost every engine:

```sql
SELECT count(*) AS n FROM customers WHERE city IS DISTINCT FROM 'Paris';
SELECT count(*) AS n FROM customers WHERE NOT (city <=> 'Paris');
SELECT count(*) AS n FROM customers WHERE city IS NOT 'Paris';
SELECT count(*) AS n FROM customers WHERE city <> 'Paris';
```

| Statement | PostgreSQL | MySQL 8.4 | MariaDB 11.4 | SQLite 3.55 |
|---|---|---|---|---|
| `IS DISTINCT FROM` | 9 | syntax error | syntax error | 9 |
| `NOT (a <=> b)` | `operator does not exist: text <=> unknown` | 9 | 9 | syntax error |
| `IS NOT` (SQLite) | syntax error | syntax error | syntax error | 9 |
| `<>` | 8 | 8 | 8 | 8 |

Plain `<>` returns 8 because Hugo Silva's city is NULL and `NULL <> 'Paris'` is unknown. The portable null-safe form is
`(city <> 'Paris' OR city IS NULL)`, or `COALESCE(city, '') <> 'Paris'` when a sentinel value is safe (that version cannot
use an index on `city`).

---

## 10. Arithmetic, conversions and strictness

### 10.1 Division and integer arithmetic

```sql
SELECT 5/2 AS a, 5.0/2 AS b, -7/2 AS c, -7 % 2 AS d, 7 / 2.0 AS e;
SELECT 1/0 AS div_zero;
```

PostgreSQL:

```text
 a |         b          | c  | d  |         e          
---+--------------------+----+----+--------------------
 2 | 2.5000000000000000 | -3 | -1 | 3.5000000000000000
(1 row)

ERROR:  division by zero
```

MySQL 8.4 (MariaDB 11.4 identical):

```text
+--------+---------+---------+------+--------+
| a      | b       | c       | d    | e      |
+--------+---------+---------+------+--------+
| 2.5000 | 2.50000 | -3.5000 |   -1 | 3.5000 |
+--------+---------+---------+------+--------+
+----------+
| div_zero |
+----------+
|     NULL |
+----------+
```

SQLite 3.55:

```text
╭───┬─────┬────┬────┬─────╮
│ a │  b  │ c  │ d  │  e  │
╞═══╪═════╪════╪════╪═════╡
│ 2 │ 2.5 │ -3 │ -1 │ 3.5 │
╰───┴─────┴────┴────┴─────╯
╭──────────╮
│ div_zero │
╞══════════╡
│ NULL     │
╰──────────╯
```

- **`/` on two integers** truncates toward zero in PostgreSQL, SQLite and SQL Server. MySQL and MariaDB always return
  a decimal from `/` and have a separate `DIV` operator for integer division. Oracle has no SQL integer type (`NUMBER`
  everywhere), so `5/2` is 2.5 there too. An average computed as `SUM(x) / COUNT(*)` is therefore 2 in
  PostgreSQL and 2.5000 in MySQL. Portable fix: multiply by `1.0` or `CAST(... AS DECIMAL(p,s))` before dividing, and
  use `FLOOR()` when you want integer division explicitly.
- **Scale of the result** differs (PostgreSQL 16 decimals for `5.0/2`, MySQL 4 more than the dividend controlled by
  `div_precision_increment`). Round explicitly when comparing results across engines.
- **Division by zero** is an error in PostgreSQL, SQL Server and Oracle; NULL in SQLite, and NULL plus a warning in
  MySQL/MariaDB for `SELECT`. In `INSERT`/`UPDATE` under strict mode with `ERROR_FOR_DIVISION_BY_ZERO`, MySQL raises an
  error instead. Use `x / NULLIF(y, 0)` to get NULL deliberately everywhere.
- **Modulo of negatives** (`-7 % 2 = -1`) agrees: the sign follows the dividend in all four.

### 10.2 Rounding, overflow and floating point

```sql
SELECT 0.1 + 0.2 = 0.3 AS dec_eq, ROUND(2.5) AS r1, ROUND(-2.5) AS r2, ROUND(2.5e0) AS r_float;
SELECT AVG(quantity) AS avg_qty, SUM(quantity) AS sum_qty FROM order_items;
SELECT 2147483647 + 1 AS overflow32;
SELECT 9223372036854775807 + 1 AS overflow64;
```

| Expression | PostgreSQL | MySQL 8.4 | MariaDB 11.4 | SQLite 3.55 |
|---|---|---|---|---|
| `0.1 + 0.2 = 0.3` | `t` (exact numeric) | `1` | `1` | `0` (binary floating point) |
| `ROUND(2.5)`, `ROUND(-2.5)` | `3`, `-3` | `3`, `-3` | `3`, `-3` | `3.0`, `-3.0` |
| `ROUND(2.5e0)` (a float) | `3` | `2` (half to even, C library `rint()`) | `2` | `3.0` |
| `AVG(quantity)` (integers) | `1.2903225806451613` | `1.2903` | `1.2903` | `1.2903225806451613` |
| `2147483647 + 1` | `ERROR:  integer out of range` | `2147483648` | `2147483648` | `2147483648` |
| `9223372036854775807 + 1` | `ERROR:  bigint out of range` | `ERROR 1690 (22003): BIGINT value is out of range in '(9223372036854775807 + 1)'` | `ERROR 1690 (22003)` (same text without parentheses) | `9.2233720368547758e+18` (silently becomes a float) |

Literals like `0.1` are exact decimals in PostgreSQL and MySQL, but `REAL` (binary floating point) in SQLite, hence
`0 = false`. SQLite has no decimal type at all (only the optional `decimal` extension): store money as integer cents
there. Rounding of floats differs too: MySQL and MariaDB round `2.5e0` half-to-even. PostgreSQL widens integer literals
only up to `integer` and raises an error on overflow; MySQL evaluates integer arithmetic in 64 bits; SQLite switches to
floating point on 64-bit overflow without telling you.

### 10.3 Implicit type conversion

```sql
SELECT '1' + 1 AS a, '1' + '1' AS b, 'abc' + 1 AS c;
SELECT 10 = '10.0' AS numstr;
```

PostgreSQL:

```text
ERROR:  operator is not unique: unknown + unknown
LINE 1: SELECT '1' + 1 AS a, '1' + '1' AS b, 'abc' + 1 AS c;
                                 ^
DETAIL:  Could not choose a best candidate operator.
HINT:  You might need to add explicit type casts.
ERROR:  invalid input syntax for type integer: "10.0"
LINE 1: SELECT 10 = '10.0' AS numstr;
                    ^
```

MySQL 8.4 (MariaDB 11.4 identical):

```text
+---+---+---+
| a | b | c |
+---+---+---+
| 2 | 2 | 1 |
+---+---+---+
+--------+
| numstr |
+--------+
|      1 |
+--------+
```

SQLite 3.55:

```text
╭───┬───┬───╮
│ a │ b │ c │
╞═══╪═══╪═══╡
│ 2 │ 2 │ 1 │
╰───┴───┴───╯
╭────────╮
│ numstr │
╞════════╡
│      0 │
╰────────╯
```

PostgreSQL resolves a quoted literal as type `unknown` and infers its type from context, so `'1' + 1` alone *does*
work (it returns 2: the literal becomes an integer), but `'1' + '1'` is ambiguous and `'10.0'` is not a valid integer.
A real `text` value never converts implicitly (`'1'::text + 1` fails). MySQL and MariaDB convert strings to numbers by
reading the leading numeric prefix, so `'abc' + 1` is `0 + 1 = 1` with only a warning, and `10 = '10.0'` compares as
numbers. SQLite applies "type affinity": `'1' + 1` works numerically, `10 = '10.0'` compares an integer with text and is
false.

The danger is in `WHERE` clauses that compare a string column with a number. In MySQL and MariaDB, `WHERE sku = 0`
converts every `sku` to a number (non-numeric strings become 0), so it matches every row and cannot use the index:

```sql
SELECT count(*) AS n FROM products WHERE sku = 0;
SHOW WARNINGS;
```

MySQL 8.4 (first rows of the warnings shown):

```text
+----+
| n  |
+----+
| 15 |
+----+
+---------+------+---------------------------------------------+
| Level   | Code | Message                                     |
+---------+------+---------------------------------------------+
| Warning | 1292 | Truncated incorrect DOUBLE value: 'ACC-001' |
| Warning | 1292 | Truncated incorrect DOUBLE value: 'ACC-002' |
| Warning | 1292 | Truncated incorrect DOUBLE value: 'ACC-003' |
```

All 15 products "equal" zero. PostgreSQL would reject the comparison of a `text` column with an integer
(`'1'::text + 1` fails with `operator does not exist: text + integer`). Always compare values of the same type, and
bind parameters with the correct type.

Casting has its own differences:

```sql
SELECT CAST('2026-13-01' AS DATE) AS bad_date;
SELECT CAST(' 42 ' AS INTEGER) AS spaced, CAST('4.7' AS DECIMAL(5,0)) AS round_cast;
```

| | PostgreSQL | MySQL 8.4 | MariaDB 11.4 | SQLite 3.55 |
|---|---|---|---|---|
| `CAST('2026-13-01' AS DATE)` | `ERROR:  date/time field value out of range` | `NULL` (warning) | `NULL` (warning) | `2026` (numeric affinity reads the prefix) |
| `CAST(' 42 ' AS INTEGER)` | `42` | **syntax error**: MySQL only accepts `SIGNED`/`UNSIGNED` | `42` | `42` |
| `CAST('4.7' AS DECIMAL(5,0))` | `5` | (not reached) | `5` | `4.7` (no decimal type) |

`CAST(x AS INTEGER)` is standard SQL and works in every engine except MySQL, which needs `CAST(x AS SIGNED)`.

### 10.4 Strict modes: sql_mode and STRICT tables

How an engine handles bad data on `INSERT` is a configuration choice in MySQL/MariaDB and a per-table choice in SQLite.

```sql
CREATE TABLE conv (n INT, s VARCHAR(5), d DATE);
INSERT INTO conv VALUES ('12abc', 'ok', '2026-01-01');
INSERT INTO conv VALUES (1, 'toolongvalue', '2026-01-01');
INSERT INTO conv VALUES (1, 'ok', '2026-02-30');
```

PostgreSQL:

```text
CREATE TABLE
ERROR:  invalid input syntax for type integer: "12abc"
LINE 1: INSERT INTO conv VALUES ('12abc', 'ok', '2026-01-01');
                                 ^
ERROR:  value too long for type character varying(5)
ERROR:  date/time field value out of range: "2026-02-30"
LINE 1: INSERT INTO conv VALUES (1, 'ok', '2026-02-30');
                                          ^
```

MySQL 8.4 with its default (strict) `sql_mode`, then with `sql_mode = ''`:

```sql
SET SESSION sql_mode = '';
INSERT INTO conv VALUES ('12abc', 'toolongvalue', '2026-02-30');
SHOW WARNINGS;
SELECT * FROM conv;
```

```text
ERROR 1265 (01000) at line 2: Data truncated for column 'n' at row 1
ERROR 1406 (22001) at line 3: Data too long for column 's' at row 1
ERROR 1292 (22007) at line 4: Incorrect date value: '2026-02-30' for column 'd' at row 1
+---------+------+--------------------------------------------+
| Level   | Code | Message                                    |
+---------+------+--------------------------------------------+
| Warning | 1265 | Data truncated for column 'n' at row 1     |
| Warning | 1265 | Data truncated for column 's' at row 1     |
| Warning | 1264 | Out of range value for column 'd' at row 1 |
+---------+------+--------------------------------------------+
+------+-------+------------+
| n    | s     | d          |
+------+-------+------------+
|   12 | toolo | 0000-00-00 |
+------+-------+------------+
```

MariaDB 11.4 behaves the same (same errors in strict mode, the same stored row `12 | toolo | 0000-00-00` without it).
In non-strict mode three pieces of garbage became a "valid" row with only warnings, which most client libraries never
show. Both engines are strict by default today (`STRICT_TRANS_TABLES`), but many hosted servers, old `my.cnf` files and
frameworks still set a lenient mode, and `STRICT_TRANS_TABLES` only applies fully to transactional tables.

The default modes of this series' servers:

| Server | Default `sql_mode` |
|---|---|
| MySQL 8.4 | `ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION` |
| MariaDB 11.4 | `STRICT_TRANS_TABLES,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION` |

Other `sql_mode` flags that change dialect behaviour: `ANSI_QUOTES` (double quotes are identifiers), `PIPES_AS_CONCAT`,
`NO_BACKSLASH_ESCAPES`, `REAL_AS_FLOAT`, the composite `ANSI` mode, and in MariaDB `ORACLE` and `MSSQL`. Setting
`sql_mode='ANSI'` in MySQL:

```sql
SET SESSION sql_mode = 'ANSI';
SELECT @@sql_mode;
```

MySQL 8.4:

```text
+--------------------------------------------------------------------------------+
| @@sql_mode                                                                     |
+--------------------------------------------------------------------------------+
| REAL_AS_FLOAT,PIPES_AS_CONCAT,ANSI_QUOTES,IGNORE_SPACE,ONLY_FULL_GROUP_BY,ANSI |
+--------------------------------------------------------------------------------+
```

MariaDB 11.4:

```text
+-------------------------------------------------------------+
| @@sql_mode                                                  |
+-------------------------------------------------------------+
| REAL_AS_FLOAT,PIPES_AS_CONCAT,ANSI_QUOTES,IGNORE_SPACE,ANSI |
+-------------------------------------------------------------+
```

Note that `ANSI` *removes* the strict flags; combine it with `STRICT_ALL_TABLES` if you use it.

SQLite's flexible typing accepts everything unless the table is declared `STRICT` (3.37+):

```sql
-- SQLite 3.55
CREATE TABLE conv (n INT, s VARCHAR(5), d DATE);
INSERT INTO conv VALUES ('12abc', 'toolongvalue', '2026-02-30');
INSERT INTO conv VALUES ('12', 'ok', '2026-01-01');
SELECT n, typeof(n) AS n_type, s, d FROM conv;
CREATE TABLE conv_strict (n INTEGER, s TEXT) STRICT;
INSERT INTO conv_strict VALUES ('12abc', 'x');
INSERT INTO conv_strict VALUES ('12', 'x');
SELECT n, typeof(n) AS n_type FROM conv_strict;
CREATE TABLE conv_bad (d DATE) STRICT;
```

```text
╭───────┬─────────┬──────────────┬────────────╮
│   n   │ n_type  │      s       │     d      │
╞═══════╪═════════╪══════════════╪════════════╡
│ 12abc │ text    │ toolongvalue │ 2026-02-30 │
│    12 │ integer │ ok           │ 2026-01-01 │
╰───────┴─────────┴──────────────┴────────────╯
Error near line 6: cannot store TEXT value in INTEGER column conv_strict.n
╭────┬─────────╮
│ n  │ n_type  │
╞════╪═════════╡
│ 12 │ integer │
╰────┴─────────╯
Parse error near line 9: unknown datatype for conv_bad.d: "DATE"
```

In a normal table, `VARCHAR(5)` is just a hint (no length check), `DATE` has no meaning, and the `INT` column stores
the text `'12abc'` as text; `'12'` is converted because it looks like an integer. A `STRICT` table enforces the types
but only allows `INT`, `INTEGER`, `REAL`, `TEXT`, `BLOB` and `ANY`, so DDL written for other engines (`DATE`,
`VARCHAR(5)`, `DECIMAL`) cannot be used unchanged. The shop schema for SQLite uses `STRICT` tables with `TEXT` dates and
`REAL` prices.

### 10.5 CHECK constraints: a history of being ignored

| Engine | `CHECK` behaviour |
|---|---|
| PostgreSQL | Enforced since forever. `NOT VALID` skips checking existing rows; `NOT ENFORCED` (18) keeps it as documentation only. |
| MySQL | Parsed and **silently ignored** until 8.0.15. Enforced since 8.0.16 (2019). A dump from 5.7 restored into 8.0 may suddenly fail. |
| MariaDB | Enforced since 10.2.1 (2016). Column-level checks were ignored before. |
| SQLite | Enforced. Can be disabled with `PRAGMA ignore_check_constraints`. |
| SQL Server, Oracle | Enforced; can be created `NOCHECK` / `NOVALIDATE` for existing rows. |

```sql
CREATE TABLE chk (qty INT CHECK (qty > 0));
INSERT INTO chk VALUES (5);
INSERT INTO chk VALUES (-1);
SELECT * FROM chk;
```

All four reject the second row; the messages differ:

| Engine | Error |
|---|---|
| PostgreSQL | `ERROR:  new row for relation "chk" violates check constraint "chk_qty_check"` / `DETAIL:  Failing row contains (-1).` |
| MySQL 8.4 | `ERROR 3819 (HY000) at line 3: Check constraint 'chk_chk_1' is violated.` |
| MariaDB 11.4 | ``ERROR 4025 (23000) at line 3: CONSTRAINT `chk.qty` failed for `g14`.`chk` `` |
| SQLite 3.55 | `Error near line 3: CHECK constraint failed: qty > 0` |

Generated constraint names differ too (`chk_qty_check`, `chk_chk_1`, `qty`): name your constraints explicitly
(`CONSTRAINT qty_positive CHECK (qty > 0)`) if code or migrations refer to them.

A related trap: **SQLite does not enforce foreign keys unless asked**, per connection:

```sql
-- SQLite 3.55
PRAGMA foreign_keys;
INSERT INTO orders (customer_id, status, ordered_at) VALUES (999, 'pending', '2026-12-01 10:00:00');
SELECT order_id, customer_id FROM orders WHERE customer_id = 999;
DELETE FROM orders WHERE customer_id = 999;
PRAGMA foreign_keys = ON;
INSERT INTO orders (customer_id, status, ordered_at) VALUES (999, 'pending', '2026-12-01 10:00:00');
```

```text
╭──────────────╮
│ foreign_keys │
╞══════════════╡
│            0 │
╰──────────────╯
╭──────────┬─────────────╮
│ order_id │ customer_id │
╞══════════╪═════════════╡
│       19 │         999 │
╰──────────┴─────────────╯
Error near line 6: FOREIGN KEY constraint failed
```

An order for a customer that does not exist was accepted until `PRAGMA foreign_keys = ON`. Every application that
uses SQLite should run that pragma on every new connection. (The order was deleted again, so the sample data is
unchanged.)

---

## 11. Collations and case-insensitive comparison

Whether `'a' = 'A'` is true is not a property of SQL but of the **collation** in effect. Defaults differ:

| Engine | Default collation in this setup | Case-insensitive? | Accent-insensitive? | Trailing spaces |
|---|---|---|---|---|
| PostgreSQL 19 | database default `en_US.utf8` via libc (deterministic) | no | no | significant for `text`/`varchar` |
| MySQL 8.4 | `utf8mb4_0900_ai_ci` | yes | yes | significant (`NO PAD`) |
| MariaDB 11.4 | `utf8mb4_uca1400_ai_ci` | yes | yes | ignored (`PAD SPACE`) |
| SQLite 3.55 | `BINARY` | no (`NOCASE` is ASCII-only) | no | significant |
| SQL Server | usually `SQL_Latin1_General_CP1_CI_AS` | yes | no | ignored |
| Oracle | `BINARY` (`NLS_COMP`, `NLS_SORT`) | no | no | significant for `VARCHAR2` |

```sql
SELECT 'a' = 'A' AS ci, 'a ' = 'a' AS pad;
```

| | PostgreSQL | MySQL 8.4 | MariaDB 11.4 | SQLite 3.55 |
|---|---|---|---|---|
| `'a' = 'A'` | `f` | `1` | `1` | `0` |
| `'a ' = 'a'` | `f` | `0` | `1` | `0` |

The trailing-space result depends on the collation's *pad attribute*. MySQL's `utf8mb4_0900_*` collations are
`NO PAD`; the older `utf8mb4_bin` and `utf8mb4_general_ci`, and MariaDB's `uca1400` ones, are `PAD SPACE`:

```sql
SELECT @@collation_connection, @@collation_database;
SELECT 'a ' = 'a' AS pad, 'a ' = 'a' COLLATE utf8mb4_bin AS bin_pad, 'a' = 'A' AS ci;
```

MySQL 8.4:

```text
+------------------------+----------------------+
| @@collation_connection | @@collation_database |
+------------------------+----------------------+
| utf8mb4_0900_ai_ci     | utf8mb4_0900_ai_ci   |
+------------------------+----------------------+
+-----+---------+----+
| pad | bin_pad | ci |
+-----+---------+----+
|   0 |       1 |  1 |
+-----+---------+----+
```

MariaDB 11.4:

```text
+------------------------+-----------------------+
| @@collation_connection | @@collation_database  |
+------------------------+-----------------------+
| utf8mb4_uca1400_ai_ci  | utf8mb4_uca1400_ai_ci |
+------------------------+-----------------------+
+-----+---------+----+
| pad | bin_pad | ci |
+-----+---------+----+
|   1 |       1 |  1 |
+-----+---------+----+
```

A side note on clients: the literal's collation comes from the *connection* character set. When these clients ran
without `--default-character-set=utf8mb4` the MySQL connection was `latin1` and MariaDB's `utf8mb3`, and
`COLLATE utf8mb4_bin` failed with `COLLATION 'utf8mb4_bin' is not valid for CHARACTER SET 'latin1'`. Always configure
connections explicitly as `utf8mb4`.

Now the same lookups against real data:

```sql
SELECT count(*) AS eq_hits FROM customers WHERE name = 'alice martin';
SELECT count(*) AS like_hits FROM customers WHERE name LIKE 'alice%';
SELECT count(*) AS lower_hits FROM customers WHERE LOWER(name) = LOWER('ALICE MARTIN');
SELECT count(*) AS accent_hits FROM customers WHERE name = 'Ines Garcia';
```

| Query | PostgreSQL | MySQL 8.4 | MariaDB 11.4 | SQLite 3.55 |
|---|---|---|---|---|
| `name = 'alice martin'` | 0 | 1 | 1 | 0 |
| `name LIKE 'alice%'` | 0 | 1 | 1 | **1** |
| `LOWER(name) = LOWER(...)` | 1 | 1 | 1 | 1 |
| `name = 'Ines Garcia'` (stored as `García`) | 0 | **1** | **1** | 0 |

SQLite's `LIKE` is case-insensitive for ASCII letters even though `=` is case-sensitive. MySQL and MariaDB match
`Garcia` to `García` because `_ai_` means accent-insensitive, which is right for a search box and wrong for a unique
username. Only `LOWER(a) = LOWER(b)` behaves the same everywhere, and it defeats ordinary indexes (use an expression
index, see [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md)).

Engine-specific tools for case-insensitive matching:

```sql
-- PostgreSQL
SELECT count(*) AS ilike_hits FROM customers WHERE name ILIKE 'alice%';
CREATE COLLATION ci (provider = icu, locale = 'und-u-ks-level2', deterministic = false);
SELECT count(*) AS ci_hits FROM customers WHERE name = 'alice martin' COLLATE ci;
CREATE COLLATION ci_ai (provider = icu, locale = 'und-u-ks-level1', deterministic = false);
SELECT count(*) AS ai_hits FROM customers WHERE name = 'ines garcia' COLLATE ci_ai;
SELECT datcollate, datlocprovider FROM pg_database WHERE datname = current_database();
DROP COLLATION ci; DROP COLLATION ci_ai;
```

```text
 ilike_hits 
------------
          1
(1 row)

CREATE COLLATION
 ci_hits 
---------
       1
(1 row)

CREATE COLLATION
 ai_hits 
---------
       1
(1 row)

 datcollate | datlocprovider 
------------+----------------
 en_US.utf8 | c
(1 row)

DROP COLLATION
DROP COLLATION
```

A nondeterministic ICU collation gives PostgreSQL MySQL-like comparisons (`ks-level2`: ignore case; `ks-level1`:
ignore case and accents). It can be used for a column (`name text COLLATE ci`) and in unique indexes. The `citext`
extension is the older alternative.

```sql
-- SQLite 3.55
SELECT count(*) AS nocase_hits FROM customers WHERE name = 'alice martin' COLLATE NOCASE;
SELECT lower('MÜLLER') AS lw;
PRAGMA case_sensitive_like = ON;
SELECT count(*) AS like_hits_cs FROM customers WHERE name LIKE 'alice%';
```

```text
╭─────────────╮
│ nocase_hits │
╞═════════════╡
│           1 │
╰─────────────╯
╭────────╮
│   lw   │
╞════════╡
│ mÜller │
╰────────╯
╭──────────────╮
│ like_hits_cs │
╞══════════════╡
│            0 │
╰──────────────╯
```

SQLite's `NOCASE` and `lower()` only know ASCII: `lower('MÜLLER')` leaves the `Ü` alone. Use the ICU extension or
normalise in the application for international text.

```sql
-- MySQL 8.4: case- or accent-sensitive comparison on demand
SELECT count(*) AS bin_hits FROM customers WHERE name = 'alice martin' COLLATE utf8mb4_bin;
SELECT count(*) AS as_ci FROM customers WHERE name = 'ines garcia' COLLATE utf8mb4_0900_as_ci;
```

```text
+----------+
| bin_hits |
+----------+
|        0 |
+----------+
+-------+
| as_ci |
+-------+
|     0 |
+-------+
```

Sort order depends on the collation too:

```sql
SELECT 'Z' < 'a' AS upper_first, 'b' < 'B' AS lower_first;
```

| | PostgreSQL (this build) | MySQL 8.4 | MariaDB 11.4 | SQLite 3.55 |
|---|---|---|---|---|
| `'Z' < 'a'` | `t` | `0` | `0` | `1` |
| `'b' < 'B'` | `f` | `0` | `0` | `0` |

PostgreSQL here behaves like a byte-order (`C`) collation even though the database says `en_US.utf8`: the container is
Alpine Linux, and the musl C library does not implement locale-aware collation. On a glibc-based PostgreSQL with
`en_US.utf8`, or with an ICU collation, `'Z' < 'a'` is false. **The same PostgreSQL version can sort differently
depending on the operating system's C library**, which is why PostgreSQL 17 added the built-in `C.UTF-8` provider
(`pg_c_utf8`) and why ICU collations are recommended for predictable results. For portable ordering of user-visible
text, sort in the application or with an explicit collation.

---

## 12. Transactions, DDL and temporary tables

### 12.1 Transactional DDL

Can you roll back a `CREATE TABLE`?

```sql
BEGIN;                            -- START TRANSACTION in MySQL/MariaDB
CREATE TABLE ddl_demo (id int);
INSERT INTO ddl_demo VALUES (1);
ROLLBACK;
SELECT count(*) FROM ddl_demo;
```

PostgreSQL:

```text
BEGIN
CREATE TABLE
INSERT 0 1
ROLLBACK
ERROR:  relation "ddl_demo" does not exist
LINE 1: SELECT count(*) FROM ddl_demo;
                             ^
```

MySQL 8.4 (MariaDB 11.4 identical):

```text
+----------+
| count(*) |
+----------+
|        1 |
+----------+
```

SQLite 3.55:

```text
Parse error near line 5: no such table: ddl_demo
```

In MySQL and MariaDB, `CREATE TABLE` causes an **implicit commit** of the open transaction before it runs, and the
table survives the `ROLLBACK`; so does the inserted row, because after the implicit commit the session was back in
autocommit mode. The same happens with `ALTER`, `DROP`, `TRUNCATE`, `RENAME`, `CREATE INDEX` and many administrative
statements (temporary tables are an exception). MySQL 8.0's "atomic DDL" only means that a single DDL statement either
completes or does not; it does not make DDL part of a transaction. Oracle behaves like MySQL here. SQL Server supports
most DDL inside transactions.

Consequence for migrations: in PostgreSQL and SQLite a failed migration script can roll back cleanly; in MySQL,
MariaDB and Oracle a script that fails halfway leaves the schema half-migrated, so migration tools for those engines
run one DDL statement per step and record progress. Some PostgreSQL commands cannot run in a transaction block either:
`CREATE DATABASE`, `CREATE INDEX CONCURRENTLY`, `VACUUM`, `ALTER SYSTEM`, `REPACK CONCURRENTLY`.

### 12.2 Default isolation levels

| Engine | Default | How to check |
|---|---|---|
| PostgreSQL | Read Committed | `SHOW transaction_isolation;` → `read committed` |
| MySQL 8.4 (InnoDB) | Repeatable Read | `SELECT @@transaction_isolation;` → `REPEATABLE-READ` |
| MariaDB 11.4 (InnoDB) | Repeatable Read | `SELECT @@transaction_isolation;` → `REPEATABLE-READ` |
| SQLite | Serializable (one writer at a time; readers see a snapshot in WAL mode) | `PRAGMA read_uncommitted;` → `0` |
| SQL Server | Read Committed, implemented with locks unless `READ_COMMITTED_SNAPSHOT` is on | `DBCC USEROPTIONS` |
| Oracle | Read Committed (statement-level read consistency) | |
| CockroachDB | Serializable | `SHOW transaction_isolation` |

The level names are standard, but the implementations are not. The difference shows up as soon as a transaction reads
the same data twice. Session A opens a transaction and counts rows; Session B inserts a row and commits (autocommit);
Session A counts again (driven by a small Python script with two client processes):

```sql
-- setup
CREATE TABLE iso_demo (id INT PRIMARY KEY); INSERT INTO iso_demo VALUES (1);
-- Session A
BEGIN;                                         -- START TRANSACTION in MySQL/MariaDB
SELECT count(*) AS seen_by_a FROM iso_demo;
-- Session B, while A is still open
INSERT INTO iso_demo VALUES (2);
SELECT count(*) AS seen_by_b FROM iso_demo;
-- Session A again
SELECT count(*) AS seen_by_a FROM iso_demo;
COMMIT;
```

PostgreSQL, Session A:

```text
BEGIN
 seen_by_a 
-----------
         1
(1 row)

 seen_by_a 
-----------
         2
(1 row)

COMMIT
```

MySQL 8.4, Session A (MariaDB 11.4 identical):

```text
+-----------+
| seen_by_a |
+-----------+
|         1 |
+-----------+
+-----------+
| seen_by_a |
+-----------+
|         1 |
+-----------+
```

Session B saw 2 rows in both engines. In PostgreSQL's Read Committed each statement takes a fresh snapshot, so A
sees B's row; in InnoDB's Repeatable Read the snapshot is taken at the first read and kept, so A does not. Code that
reads, computes and writes based on two reads behaves differently after a port. Conversely, InnoDB's locking reads
(`SELECT ... FOR UPDATE`, and `UPDATE` itself) read the *latest* committed data even in Repeatable Read, which differs
from PostgreSQL's Repeatable Read (which raises a serialization error instead). See
[Transactions, concurrency and locking](11-transactions-concurrency-and-locking.md) for the full picture. Portable
advice: set the isolation level explicitly at the start of each transaction that depends on it, and be ready to retry
on serialization failures (SQLSTATE `40001`) and deadlocks (`40P01` in PostgreSQL, `40001` with error 1213 in MySQL).

### 12.3 Temporary tables

```sql
CREATE TEMPORARY TABLE tmp_ids (id INT);
INSERT INTO tmp_ids VALUES (1), (2);
SELECT a.id, b.id FROM tmp_ids a JOIN tmp_ids b ON b.id = a.id + 1;
DROP TABLE tmp_ids;
```

PostgreSQL, MariaDB and SQLite return one row (`1 | 2`). MySQL 8.4:

```text
ERROR 1137 (HY000) at line 3: Can't reopen table: 'a'
```

MySQL cannot refer to the same temporary table twice in one query (MariaDB lifted this restriction). Other
differences:

| | PostgreSQL | MySQL/MariaDB | SQLite | SQL Server | Oracle |
|---|---|---|---|---|---|
| Syntax | `CREATE TEMP TABLE` | `CREATE TEMPORARY TABLE` | `CREATE TEMP TABLE` | `CREATE TABLE #name` | `CREATE GLOBAL TEMPORARY TABLE` (18c+: also `PRIVATE`) |
| Definition visible to | session | session | connection | session (`##name`: all) | everyone (GTT); data private |
| Lifetime of data | session, or `ON COMMIT DELETE ROWS` / `DROP` | session | connection | session / scope | transaction or session |
| Shadows a permanent table of the same name | yes (temp schema first in path) | yes | yes (`temp.` schema) | n/a | n/a |
| Cost | catalog entries, not WAL-logged | in memory or disk | separate temp database | tempdb | permanent definition |

Oracle's model is the odd one: a global temporary table is created once, like a permanent table, and only its data is
per-session. Code that creates temp tables on the fly works in the other engines but fills Oracle's data dictionary.

### 12.4 Sequences, DUAL and other small objects

Sequences were covered in section 5: PostgreSQL, MariaDB, SQL Server and Oracle have them; MySQL and SQLite do not.
`DUAL` was in 9.7. Synonyms (`CREATE SYNONYM`) exist in Oracle, SQL Server and MariaDB's Oracle mode only; schemas in the
standard sense exist in PostgreSQL, SQL Server and Oracle (where schema = user), while in MySQL and MariaDB `SCHEMA` is
a synonym for `DATABASE` and in SQLite a "schema" is an attached database file.

---

## 13. Procedural languages

Stored procedures are the least portable part of SQL. The standard (SQL/PSM, Part 4) is closest to what MySQL,
MariaDB and DB2 implement; PostgreSQL, SQL Server and Oracle each have their own language.

| Engine | Language | Functions | Procedures (`CALL`) | Triggers | Notes |
|---|---|---|---|---|---|
| PostgreSQL | PL/pgSQL (default), SQL, PL/Python, PL/Perl, PL/Tcl, extensions (PL/v8, PL/Rust, ...) | yes, overloadable | yes (11+), can `COMMIT` | yes, row/statement, `INSTEAD OF`, event triggers | function bodies are strings (`$$ ... $$`) |
| MySQL | SQL/PSM-like | yes | yes | row-level only | `DELIMITER` needed in the client; no overloading |
| MariaDB | SQL/PSM-like; PL/SQL subset with `sql_mode=ORACLE` (packages, `%TYPE`, `NVL`) | yes | yes | row-level only | |
| SQLite | none in SQL | application-defined functions in the host language | no | yes (`BEGIN ... END` of SQL statements) | |
| SQL Server | T-SQL; CLR (.NET) | scalar and table-valued | yes | `AFTER`/`INSTEAD OF`, statement-level with `inserted`/`deleted` tables | |
| Oracle | PL/SQL; Java; JavaScript (23ai MLE) | yes | yes | row/statement, compound | packages |

The same function, "total of an order", in each dialect:

```sql
-- PostgreSQL
CREATE FUNCTION order_total(p_order_id int) RETURNS numeric
LANGUAGE plpgsql STABLE AS $$
DECLARE v_total numeric;
BEGIN
  SELECT sum(quantity * unit_price) INTO v_total FROM order_items WHERE order_id = p_order_id;
  RETURN coalesce(v_total, 0);
END;
$$;
SELECT order_id, order_total(order_id) AS total FROM orders WHERE order_id <= 3 ORDER BY order_id;
```

```text
CREATE FUNCTION
 order_id |  total  
----------+---------
        1 | 1328.90
        2 |  134.97
        3 |  180.00
(3 rows)
```

```sql
-- MySQL 8.4 and MariaDB 11.4 (DELIMITER is a client command, not SQL)
DELIMITER //
CREATE FUNCTION order_total(p_order_id INT) RETURNS DECIMAL(12,2)
READS SQL DATA
BEGIN
  DECLARE v_total DECIMAL(12,2);
  SELECT SUM(quantity * unit_price) INTO v_total FROM order_items WHERE order_id = p_order_id;
  RETURN COALESCE(v_total, 0);
END//
DELIMITER ;
SELECT order_id, order_total(order_id) AS total FROM orders WHERE order_id <= 3 ORDER BY order_id;
```

```text
+----------+---------+
| order_id | total   |
+----------+---------+
|        1 | 1328.90 |
|        2 |  134.97 |
|        3 |  180.00 |
+----------+---------+
```

```sql
-- MariaDB 11.4 in Oracle mode: PL/SQL syntax
SET sql_mode = 'ORACLE';
DELIMITER //
CREATE OR REPLACE FUNCTION order_total_ora(p_order_id INT) RETURN NUMBER AS
  v_total NUMBER;
BEGIN
  SELECT SUM(quantity * unit_price) INTO v_total FROM order_items WHERE order_id = p_order_id;
  RETURN NVL(v_total, 0);
END;
//
DELIMITER ;
SELECT order_id, order_total_ora(order_id) AS total FROM orders WHERE order_id <= 3 ORDER BY order_id;
SELECT 'a' || 'b' AS concat_in_oracle_mode FROM DUAL;
```

```text
+----------+--------+
| order_id | total  |
+----------+--------+
|        1 | 1328.9 |
|        2 | 134.97 |
|        3 |    180 |
+----------+--------+
+-----------------------+
| concat_in_oracle_mode |
+-----------------------+
| ab                    |
+-----------------------+
```

(`NUMBER` without precision maps to a `DOUBLE` in MariaDB's Oracle mode, hence `1328.9`.)

```sql
-- SQL Server 2025 (not run)
CREATE FUNCTION dbo.order_total (@order_id int) RETURNS decimal(12,2) AS
BEGIN
  RETURN (SELECT COALESCE(SUM(quantity * unit_price), 0) FROM order_items WHERE order_id = @order_id);
END;
GO
SELECT order_id, dbo.order_total(order_id) AS total FROM orders WHERE order_id <= 3;

-- Oracle 23ai (not run)
CREATE OR REPLACE FUNCTION order_total (p_order_id IN NUMBER) RETURN NUMBER IS
  v_total NUMBER;
BEGIN
  SELECT NVL(SUM(quantity * unit_price), 0) INTO v_total FROM order_items WHERE order_id = p_order_id;
  RETURN v_total;
END;
/
```

Even the batch separator differs: `;` inside `$$` in PostgreSQL, `DELIMITER` in the MySQL client, `GO` in SQL Server
tools, `/` in SQL*Plus. If portability matters, keep business logic in the application and use the database for
constraints, which are far more portable than procedural code. Writing and testing procedures in depth is covered in
[Views, functions, procedures and triggers](12-views-functions-procedures-and-triggers.md).

---

## 14. Error messages and SQLSTATE

Error *messages* are free text and differ completely. The standard **SQLSTATE** code (5 characters: a 2-character
class and a 3-character subclass) is the portable part, and it is only partly portable. The same four violations on
each engine:

```sql
INSERT INTO customers (name, email, country) VALUES ('Dup', 'alice@example.com', 'FR');                -- unique
INSERT INTO orders (customer_id, status, ordered_at) VALUES (999, 'pending', '2026-12-01 10:00:00');   -- foreign key
INSERT INTO orders (customer_id, status, ordered_at) VALUES (1, 'lost', '2026-12-01 10:00:00');        -- check
INSERT INTO customers (name, email) VALUES ('NoCountry', 'nc@example.com');                           -- not null
```

PostgreSQL with `\set VERBOSITY verbose` (shows the SQLSTATE and the constraint name as separate fields):

```text
ERROR:  23505: duplicate key value violates unique constraint "customers_email_key"
DETAIL:  Key (email)=(alice@example.com) already exists.
SCHEMA NAME:  public
TABLE NAME:  customers
CONSTRAINT NAME:  customers_email_key
LOCATION:  _bt_check_unique, nbtinsert.c:669
ERROR:  23503: insert or update on table "orders" violates foreign key constraint "orders_customer_id_fkey"
DETAIL:  Key (customer_id)=(999) is not present in table "customers".
SCHEMA NAME:  public
TABLE NAME:  orders
CONSTRAINT NAME:  orders_customer_id_fkey
LOCATION:  ri_ReportViolation, ri_triggers.c:3578
ERROR:  23514: new row for relation "orders" violates check constraint "orders_status_check"
DETAIL:  Failing row contains (20, 1, lost, 2026-12-01 10:00:00+00, null).
SCHEMA NAME:  public
TABLE NAME:  orders
CONSTRAINT NAME:  orders_status_check
LOCATION:  ExecConstraints, execMain.c:2103
ERROR:  23502: null value in column "country" of relation "customers" violates not-null constraint
DETAIL:  Failing row contains (12, NoCountry, nc@example.com, null, null, 2026-12-13 21:43:33.84609+00).
SCHEMA NAME:  public
TABLE NAME:  customers
COLUMN NAME:  country
LOCATION:  ReportNotNullViolationError, execMain.c:2240
```

(The ids 20 and 12 in the failing rows are identity values consumed by earlier failed attempts, and the timestamp is
`now()`; both will differ for you.)

MySQL 8.4:

```text
ERROR 1062 (23000) at line 1: Duplicate entry 'alice@example.com' for key 'customers.email'
ERROR 1452 (23000) at line 2: Cannot add or update a child row: a foreign key constraint fails (`g14`.`orders`, CONSTRAINT `orders_ibfk_1` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`customer_id`))
ERROR 3819 (HY000) at line 3: Check constraint 'orders_chk_1' is violated.
ERROR 1364 (HY000) at line 4: Field 'country' doesn't have a default value
```

MariaDB 11.4:

```text
ERROR 1062 (23000) at line 1: Duplicate entry 'alice@example.com' for key 'email'
ERROR 1452 (23000) at line 2: Cannot add or update a child row: a foreign key constraint fails (`g14`.`orders`, CONSTRAINT `orders_ibfk_1` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`customer_id`))
ERROR 4025 (23000) at line 3: CONSTRAINT `orders.status` failed for `g14`.`orders`
ERROR 1364 (HY000) at line 4: Field 'country' doesn't have a default value
```

SQLite 3.55 (foreign keys off, as by default, so the second insert *succeeded*; the row was deleted afterwards):

```text
Error near line 1: UNIQUE constraint failed: customers.email
Error near line 3: CHECK constraint failed: status IN ('pending','paid','shipped','delivered','cancelled')
Error near line 4: NOT NULL constraint failed: customers.country
```

| Violation | Standard SQLSTATE | PostgreSQL | MySQL 8.4 | MariaDB 11.4 | SQLite (extended result code) |
|---|---|---|---|---|---|
| Unique | `23505` (PostgreSQL's choice; the standard only defines class `23`) | `23505` | `23000` / 1062 | `23000` / 1062 | `SQLITE_CONSTRAINT_UNIQUE` (2067) |
| Foreign key | `23503` | `23503` | `23000` / 1452 | `23000` / 1452 | `SQLITE_CONSTRAINT_FOREIGNKEY` (787) |
| Check | `23514` | `23514` | **`HY000`** / 3819 | `23000` / 4025 | `SQLITE_CONSTRAINT_CHECK` (275) |
| Not null | `23502` | `23502` | **`HY000`** / 1364 (`23000` / 1048 when NULL is given explicitly) | `HY000` / 1364 | `SQLITE_CONSTRAINT_NOTNULL` (1299) |
| Serialization failure | `40001` | `40001` | `40001` / 1213 (deadlock) | `40001` / 1213 | `SQLITE_BUSY` (5) |

Lessons: MySQL and MariaDB put all integrity violations in the generic `23000`, and some (check, missing value) not
even in class `23`; the vendor error number is what you must match on. SQLite has no SQLSTATE at all: drivers map its
result codes. The constraint name, which is the most useful field for mapping errors to user messages, is a separate
field in PostgreSQL, part of the message text in MySQL/MariaDB, and absent from SQLite's unique message (it names the
columns instead). Portable error handling therefore needs a small per-engine translation table; most ORMs ship one.

---

## 15. Behaviour differences that break ports

The dangerous differences are not syntax errors (those are found on the first test run) but statements that run on
both engines and return different results. One statement, seven expressions, four engines:

```sql
SELECT 5/2 AS int_div, 'a' = 'A' AS ci, 'a ' = 'a' AS pad, 'abc' || 'def' AS pipes,
       NULL || 'x' AS null_pipe, CONCAT('a', NULL, 'b') AS concat_null, LENGTH('Müller') AS len;
```

PostgreSQL 19:

```text
 int_div | ci | pad | pipes  | null_pipe | concat_null | len 
---------+----+-----+--------+-----------+-------------+-----
       2 | f  | f   | abcdef | (null)    | ab          |   6
(1 row)
```

MySQL 8.4:

```text
+---------+----+-----+-------+-----------+-------------+-----+
| int_div | ci | pad | pipes | null_pipe | concat_null | len |
+---------+----+-----+-------+-----------+-------------+-----+
|  2.5000 |  1 |   0 |     0 |      NULL | NULL        |   7 |
+---------+----+-----+-------+-----------+-------------+-----+
```

MariaDB 11.4:

```text
+---------+----+-----+-------+-----------+-------------+-----+
| int_div | ci | pad | pipes | null_pipe | concat_null | len |
+---------+----+-----+-------+-----------+-------------+-----+
|  2.5000 |  1 |   1 |     0 |      NULL | NULL        |   7 |
+---------+----+-----+-------+-----------+-------------+-----+
```

SQLite 3.55:

```text
╭─────────┬────┬─────┬────────┬───────────┬─────────────┬─────╮
│ int_div │ ci │ pad │ pipes  │ null_pipe │ concat_null │ len │
╞═════════╪════╪═════╪════════╪═══════════╪═════════════╪═════╡
│       2 │  0 │   0 │ abcdef │ NULL      │ ab          │   6 │
╰─────────┴────┴─────┴────────┴───────────┴─────────────┴─────╯
```

No error anywhere, and no two engines agree on all seven columns. Note `CONCAT('a', NULL, 'b')`: PostgreSQL and SQLite
**skip** NULL arguments (`'ab'`), MySQL and MariaDB return NULL, while `||` with a NULL operand is NULL in all four (and
`'x'` in Oracle). So the function that looks portable is the one that is not.

The full catalogue, collected from the runs in this guide (section references in the last column):

| Expression or situation | PostgreSQL 19 | MySQL 8.4 | MariaDB 11.4 | SQLite 3.55 | § |
|---|---|---|---|---|---|
| `'1' + 1` | `2` (literal typed by context) | `2` | `2` | `2` | 10.3 |
| `'1' + '1'` | error: operator is not unique | `2` | `2` | `2` | 10.3 |
| `'abc' + 1` | error | `1` (warning) | `1` (warning) | `1` | 10.3 |
| `10 = '10.0'` | error: invalid input syntax for integer | `1` | `1` | `0` | 10.3 |
| `5/2` | `2` | `2.5000` | `2.5000` | `2` | 10.1 |
| `1/0` | error: division by zero | `NULL` | `NULL` | `NULL` | 10.1 |
| `0.1 + 0.2 = 0.3` | `t` | `1` | `1` | `0` | 10.2 |
| `ROUND(2.5e0)` | `3` | `2` | `2` | `3.0` | 10.2 |
| `2147483647 + 1` | error: integer out of range | `2147483648` | `2147483648` | `2147483648` | 10.2 |
| `9223372036854775807 + 1` | error | error | error | `9.2233720368547758e+18` | 10.2 |
| `CAST('2026-13-01' AS DATE)` | error | `NULL` | `NULL` | `2026` | 10.3 |
| `'a' = 'A'` | `f` | `1` | `1` | `0` | 11 |
| `'a ' = 'a'` | `f` | `0` | `1` | `0` | 11 |
| `name LIKE 'alice%'` (stored `Alice`) | no match | match | match | match | 11 |
| `'Garcia' = 'García'` | `f` | `1` | `1` | `0` | 11 |
| `'abc' \|\| 'def'` | `abcdef` | `0` | `0` | `abcdef` | 4.3 |
| `NULL \|\| 'x'` | `NULL` | `NULL` | `NULL` | `NULL` | 4.3 |
| `CONCAT('a', NULL, 'b')` | `ab` | `NULL` | `NULL` | `ab` | 15 |
| `LENGTH('Müller')` | `6` | `7` (bytes) | `7` (bytes) | `6` | 8.2 |
| `"text"` in a query | identifier | string literal | string literal | identifier (error if no such column) | 4.2 |
| `'It\'s'` | error | `It's` | `It's` | error | 4.2 |
| `TRUE + TRUE` | error | `2` | `2` | `2` | 4.5 |
| `DATE '2026-01-31' + 1 month` | `2026-02-28` | `2026-02-28` | `2026-02-28` | `2026-03-03` | 8.1 |
| `ORDER BY city` with a NULL | NULL last | NULL first | NULL first | NULL first | 9.4 |
| non-aggregated column with `GROUP BY` | error | error (`ONLY_FULL_GROUP_BY`) | arbitrary value | arbitrary value (or from the min/max row) | 9.5 |
| `'abc' REGEXP 'B'` / `'abc' ~ 'B'` | `f` | `1` | `1` | `0` | 8.3 |
| `INSERT '12abc'` into an integer column | error | error (strict) / `12` | error (strict) / `12` | stores `'12abc'` as text (non-`STRICT` table) | 10.4 |
| `INSERT` of `'2026-02-30'` | error | error (strict) / `0000-00-00` | error (strict) / `0000-00-00` | stored as is | 10.4 |
| `VARCHAR(5)` with 12 characters | error | error (strict) / truncated | error (strict) / truncated | stored in full | 10.4 |
| `CREATE TABLE` inside a transaction, then `ROLLBACK` | table gone | table stays (implicit commit) | table stays | table gone | 12.1 |
| Re-read inside a transaction after another session committed | sees the new row | does not | does not | n/a (single writer) | 12.2 |
| Foreign key to a missing parent | error | error | error | **accepted** unless `PRAGMA foreign_keys=ON` | 10.5 |
| `LIMIT 2, 2` | error | skip 2 take 2 | skip 2 take 2 | skip 2 take 2 | 6 |
| `SUM()` over no rows | `NULL` | `NULL` | `NULL` | `NULL` | 9.6 |

Oracle adds its own column to this table, mostly through `'' IS NULL` being true; SQL Server mainly through `+` for
concatenation (`'a' + NULL` is NULL, `'1' + 1` is 2 because the string converts to int), case-insensitive collation and
`TOP`.

---

## 16. One query, four engines

Portable SQL is possible for ordinary queries if you stick to the common core. This report (revenue per category for
shipped and delivered orders, rank, and share of the total) uses a CTE, joins, `IN`, aggregation, two window functions
and `CAST`, and runs unchanged on all four engines:

```sql
-- file: portable-report.sql
WITH revenue AS (
  SELECT c.name AS category,
         SUM(oi.quantity * oi.unit_price) AS total
  FROM order_items oi
  JOIN orders o     ON o.order_id = oi.order_id
  JOIN products p   ON p.product_id = oi.product_id
  JOIN categories c ON c.category_id = p.category_id
  WHERE o.status IN ('shipped', 'delivered')
  GROUP BY c.name
)
SELECT category,
       CAST(total AS DECIMAL(12,2)) AS total,
       RANK() OVER (ORDER BY total DESC) AS rnk,
       CAST(ROUND(100.0 * total / SUM(total) OVER (), 1) AS DECIMAL(5,1)) AS pct
FROM revenue
ORDER BY rnk, category;
```

PostgreSQL 19:

```text
  category   |  total  | rnk | pct  
-------------+---------+-----+------
 Laptops     | 5396.00 |   1 | 70.5
 Audio       |  895.00 |   2 | 11.7
 Kitchen     |  562.00 |   3 |  7.3
 Books       |  368.43 |   4 |  4.8
 Accessories |  358.70 |   5 |  4.7
 Home        |   70.00 |   6 |  0.9
(6 rows)
```

MySQL 8.4:

```text
+-------------+---------+-----+------+
| category    | total   | rnk | pct  |
+-------------+---------+-----+------+
| Laptops     | 5396.00 |   1 | 70.5 |
| Audio       |  895.00 |   2 | 11.7 |
| Kitchen     |  562.00 |   3 |  7.3 |
| Books       |  368.43 |   4 |  4.8 |
| Accessories |  358.70 |   5 |  4.7 |
| Home        |   70.00 |   6 |  0.9 |
+-------------+---------+-----+------+
```

MariaDB 11.4:

```text
+-------------+---------+-----+------+
| category    | total   | rnk | pct  |
+-------------+---------+-----+------+
| Laptops     | 5396.00 |   1 | 70.5 |
| Audio       |  895.00 |   2 | 11.7 |
| Kitchen     |  562.00 |   3 |  7.3 |
| Books       |  368.43 |   4 |  4.8 |
| Accessories |  358.70 |   5 |  4.7 |
| Home        |   70.00 |   6 |  0.9 |
+-------------+---------+-----+------+
```

SQLite 3.55:

```text
╭─────────────┬────────┬─────┬──────╮
│  category   │ total  │ rnk │ pct  │
╞═════════════╪════════╪═════╪══════╡
│ Laptops     │ 5396.0 │   1 │ 70.5 │
│ Audio       │  895.0 │   2 │ 11.7 │
│ Kitchen     │  562.0 │   3 │  7.3 │
│ Books       │ 368.43 │   4 │  4.8 │
│ Accessories │  358.7 │   5 │  4.7 │
│ Home        │   70.0 │   6 │  0.9 │
╰─────────────┴────────┴─────┴──────╯
```

The values agree; the formatting does not. SQLite has no decimal type, so `CAST(... AS DECIMAL(12,2))` gives a
`REAL` and the trailing zeros disappear (`5396.0`, `358.7`). Details that made this query portable:

- `100.0 * total / ...` instead of `total / ... * 100`, so integer division cannot happen anywhere (10.1).
- `ORDER BY rnk, category`: a deterministic tie-breaker, since engines order ties differently.
- No `||`, no `LIMIT`, no `::` casts, no `FILTER`, no boolean literals, no date functions, no `NULLS LAST`.
- Aliases without quotes, all lower case.
- The `CAST` to `DECIMAL` is for display; in an application, format numbers in the application layer instead.

---

## 17. What is new in PostgreSQL 17, 18 and 19

Selected changes that matter for SQL writers, each tested on PostgreSQL 19.0 unless marked otherwise. The lists of
new functions, keywords and settings were compared between the `postgres:17`, `postgres:18` and `postgres:19` images
(for example `pg_get_keywords()` gained `ignore`, `lsn`, `repack`, `respect` and `wait` in 19, and `enforced`,
`objects`, `period` and `virtual` in 18). Consult the release notes for the complete lists, including performance and
replication work not shown here.

### 17.1 PostgreSQL 19 (2026)

**`IGNORE NULLS` / `RESPECT NULLS`** for `lag`, `lead`, `first_value`, `last_value` and `nth_value`, the standard
feature T616. It replaces the classic "carry the last non-null value forward" workaround with a nested window:

```sql
SELECT order_id, shipped_at::date AS shipped,
       last_value(shipped_at::date) IGNORE NULLS OVER (ORDER BY order_id) AS last_shipped,
       lag(shipped_at::date) IGNORE NULLS OVER (ORDER BY order_id) AS prev_shipped
FROM orders WHERE order_id BETWEEN 8 AND 13 ORDER BY order_id;
```

```text
 order_id |  shipped   | last_shipped | prev_shipped 
----------+------------+--------------+--------------
        8 | 2026-04-30 | 2026-04-30   | (null)
        9 | (null)     | 2026-04-30   | 2026-04-30
       10 | 2026-06-02 | 2026-06-02   | 2026-04-30
       11 | 2026-06-20 | 2026-06-20   | 2026-06-02
       12 | 2026-07-08 | 2026-07-08   | 2026-06-20
       13 | (null)     | 2026-07-08   | 2026-07-08
(6 rows)
```

Oracle and SQL Server 2022 already had it; MySQL, MariaDB and SQLite do not.

**`ON CONFLICT DO SELECT`**: return the existing row when an insert conflicts, the long-requested
"get or create" in one statement. `DO NOTHING ... RETURNING` returns nothing for the conflicting row:

```sql
CREATE TABLE tags (tag_id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text UNIQUE NOT NULL);
INSERT INTO tags (name) VALUES ('sale') RETURNING tag_id, name;
INSERT INTO tags (name) VALUES ('sale') ON CONFLICT (name) DO NOTHING RETURNING tag_id, name;
INSERT INTO tags (name) VALUES ('sale') ON CONFLICT (name) DO SELECT RETURNING tag_id, name;
```

```text
CREATE TABLE
 tag_id | name 
--------+------
      1 | sale
(1 row)

INSERT 0 1
 tag_id | name 
--------+------
(0 rows)

INSERT 0 0
 tag_id | name 
--------+------
      1 | sale
(1 row)

INSERT 0 1
```

`DO SELECT` also accepts `FOR UPDATE`/`FOR SHARE` to lock the existing row, and a `WHERE` condition.

**`REPACK`**: a new command to rewrite a table and reclaim space, subsuming `VACUUM FULL` and `CLUSTER`
(`REPACK ... USING INDEX`), with a `CONCURRENTLY` option that does not block writes for the duration. Progress
appears in the new `pg_stat_progress_repack` view.

**Other additions observed in 19.0**, each tried:

```sql
REPACK (VERBOSE) tags;
SELECT * FROM range_minus_multi(int4range(1, 10), int4range(4, 6));
SELECT error_on_null(42) AS ok;
SELECT error_on_null(NULL::int);
SELECT tid_block('(42,7)'::tid) AS blk, tid_offset('(42,7)'::tid) AS off;
SELECT name, setting FROM pg_settings
WHERE name IN ('enable_eager_aggregate', 'io_method', 'io_min_workers', 'io_max_workers') ORDER BY name;
```

```text
INFO:  repacking "public.tags" in physical order
INFO:  "public.tags": found 0 removable, 1 nonremovable row versions in 1 pages
DETAIL:  0 dead row versions cannot be removed yet.
CPU: user: 0.00 s, system: 0.00 s, elapsed: 0.00 s.
REPACK
 range_minus_multi 
-------------------
 [1,4)
 [6,10)
(2 rows)

 ok 
----
 42
(1 row)

ERROR:  null value not allowed
 blk | off 
-----+-----
  42 |   7
(1 row)

          name          | setting 
------------------------+---------
 enable_eager_aggregate | on
 io_max_workers         | 8
 io_method              | worker
 io_min_workers         | 2
(4 rows)
```

- `range_minus_multi()` returns both pieces of a range difference as rows (plain `range - range` still raises
  "result of range difference would not be contiguous").
- `error_on_null()` raises an error for a NULL argument, a compact assertion in SQL.
- `tid_block()`/`tid_offset()` decompose a `ctid`.
- **Eager aggregation** (`enable_eager_aggregate`, on by default): the planner can push partial aggregation below
  joins.
- AIO worker pool scaling (`io_min_workers`, `io_max_workers`) on top of PostgreSQL 18's asynchronous I/O.
- `WAIT FOR LSN '...'` lets a session on a standby wait until it has replayed a given WAL position (read-your-writes
  across replicas).
- New monitoring views `pg_stat_lock`, `pg_stat_recovery`, `pg_stat_autovacuum_scores`; autovacuum can use parallel
  workers; a 64-bit `oid8` type; `password_expiration_warning_threshold`.

**Not in 19.0** (tested): SQL/PGQ (`CREATE PROPERTY GRAPH`, `GRAPH_TABLE`, see 1.5), `GROUP BY ALL` (a syntax error),
and `UPDATE ... FOR PORTION OF` (absent from `\h UPDATE`).

### 17.2 PostgreSQL 18 (2025)

```sql
BEGIN;
UPDATE products SET price = price * 1.10 WHERE sku = 'ACC-001'
RETURNING old.price AS old_price, new.price AS new_price;
ROLLBACK;
SELECT uuidv7() < uuidv7() AS time_ordered,
       casefold('Straße' COLLATE pg_unicode_fast) AS folded,
       array_sort(ARRAY[3, 1, 2]) AS sorted, array_reverse(ARRAY[1, 2, 3]) AS reversed;
CREATE TABLE line (qty int, price numeric, total numeric GENERATED ALWAYS AS (qty * price));
INSERT INTO line VALUES (2, 9.5);
SELECT *, (SELECT attgenerated FROM pg_attribute
           WHERE attrelid = 'line'::regclass AND attname = 'total') AS kind FROM line;
CREATE EXTENSION IF NOT EXISTS btree_gist;
CREATE TABLE price_history (
  sku   text,
  valid tstzrange,
  price numeric,
  PRIMARY KEY (sku, valid WITHOUT OVERLAPS)
);
INSERT INTO price_history VALUES ('ACC-001', '[2026-01-01,2026-06-01)', 29.90);
INSERT INTO price_history VALUES ('ACC-001', '[2026-05-01,2027-01-01)', 27.90);
ALTER TABLE products ADD CONSTRAINT price_cap CHECK (price < 2000) NOT ENFORCED;
SELECT conname, conenforced FROM pg_constraint WHERE conname = 'price_cap';
ALTER TABLE products DROP CONSTRAINT price_cap;
```

```text
BEGIN
 old_price | new_price 
-----------+-----------
     29.90 |     32.89
(1 row)

UPDATE 1
ROLLBACK
 time_ordered | folded  | sorted  | reversed 
--------------+---------+---------+----------
 t            | strasse | {1,2,3} | {3,2,1}
(1 row)

CREATE TABLE
INSERT 0 1
 qty | price | total | kind 
-----+-------+-------+------
   2 |   9.5 |  19.0 | v
(1 row)

CREATE EXTENSION
CREATE TABLE
INSERT 0 1
ERROR:  conflicting key value violates exclusion constraint "price_history_pkey"
DETAIL:  Key (sku, valid)=(ACC-001, ["2026-05-01 00:00:00+00","2027-01-01 00:00:00+00")) conflicts with existing key (sku, valid)=(ACC-001, ["2026-01-01 00:00:00+00","2026-06-01 00:00:00+00")).
ALTER TABLE
  conname  | conenforced 
-----------+-------------
 price_cap | f
(1 row)

ALTER TABLE
```

- **`OLD` and `NEW` in `RETURNING`** for `INSERT`, `UPDATE`, `DELETE` and `MERGE` (SQL Server's `deleted`/`inserted`).
- **Virtual generated columns**, now the default kind (`attgenerated = 'v'`): computed on read, no storage. Add
  `STORED` for the old behaviour.
- **Temporal keys**: `PRIMARY KEY`/`UNIQUE ... WITHOUT OVERLAPS` and foreign keys with `PERIOD`, the SQL:2011
  application-time features.
- **`NOT ENFORCED`** check and foreign-key constraints (standard feature F492), and `NOT NULL` constraints that can be
  named and added `NOT VALID`.
- `uuidv7()` (time-ordered UUIDs, good for B-tree locality), `casefold()` with the new `pg_unicode_fast` collation,
  `array_sort()`, `array_reverse()`, `crc32()`/`crc32c()`.
- Asynchronous I/O (`io_method`), B-tree **skip scan** on multicolumn indexes, `EXPLAIN ANALYZE` includes buffer
  counts by default, `pg_upgrade` keeps planner statistics, OAuth authentication, MD5 passwords deprecated, data
  checksums on by default in `initdb`.

### 17.3 PostgreSQL 17 (2024)

```sql
SELECT p.sku, jt.*
FROM products p,
     JSON_TABLE(p.attributes, '$' COLUMNS (brand text PATH '$.brand', ram int PATH '$.ram_gb')) AS jt
WHERE p.category_id = 3;
CREATE TABLE staging_stock (sku text, qty int);
COPY staging_stock FROM STDIN (FORMAT csv, ON_ERROR ignore, LOG_VERBOSITY verbose);
ACC-001,10
ACC-002,abc
ACC-003,5
\.
SELECT * FROM staging_stock;
BEGIN;
CREATE TABLE stock_snapshot (sku text PRIMARY KEY, qty int);
INSERT INTO stock_snapshot VALUES ('ACC-001', 1), ('OLD-999', 3);
MERGE INTO stock_snapshot t USING staging_stock s ON t.sku = s.sku
WHEN MATCHED THEN UPDATE SET qty = s.qty
WHEN NOT MATCHED BY TARGET THEN INSERT VALUES (s.sku, s.qty)
WHEN NOT MATCHED BY SOURCE THEN DELETE
RETURNING merge_action(), t.sku, t.qty, s.sku AS src;
ROLLBACK;
```

```text
   sku   | brand  | ram 
---------+--------+-----
 LAP-001 | Nimbus |  16
 LAP-002 | Nimbus |  32
 LAP-003 | Orbit  |   8
(3 rows)

CREATE TABLE
NOTICE:  skipping row due to data type incompatibility at line 2 for column "qty": "abc"
NOTICE:  1 row was skipped due to data type incompatibility
COPY 2
   sku   | qty 
---------+-----
 ACC-001 |  10
 ACC-003 |   5
(2 rows)

BEGIN
CREATE TABLE
INSERT 0 2
 merge_action |   sku   | qty |   src   
--------------+---------+-----+---------
 UPDATE       | ACC-001 |  10 | ACC-001
 INSERT       | ACC-003 |   5 | ACC-003
 DELETE       | OLD-999 |   3 | (null)
(3 rows)

MERGE 3
ROLLBACK
```

- **SQL/JSON**: `JSON_TABLE`, `JSON_EXISTS`, `JSON_QUERY`, `JSON_VALUE`, and constructors `JSON()`, `JSON_SCALAR()`,
  `JSON_SERIALIZE()` (standard SQL:2016/2023 syntax, shared with Oracle, MySQL, MariaDB and SQL Server).
- **`MERGE`**: `RETURNING` with `merge_action()`, `WHEN NOT MATCHED BY SOURCE` (the SQL Server extension, letting
  one `MERGE` synchronise a table completely), and `MERGE` into updatable views.
- **`COPY ... ON_ERROR ignore`** skips malformed rows instead of aborting the load.
- `random(min, max)`, the built-in `C.UTF-8` collation provider, `transaction_timeout`, incremental backups
  (`pg_basebackup --incremental`, `pg_combinebackup`), `pg_createsubscriber`, failover of logical replication slots,
  `EXPLAIN (SERIALIZE, MEMORY)`, a `MAINTAIN` privilege and `pg_maintain` role, and much lower `VACUUM` memory use.

Most of these features are PostgreSQL's catch-up with the standard (SQL/JSON, T616, F492, temporal keys) or with
other engines (`RETURNING OLD/NEW` from SQL Server, `NOT MATCHED BY SOURCE`, `IGNORE NULLS` from Oracle). That trend
helps portability: new code can increasingly use standard syntax.

---

## 18. Writing portable SQL

### 18.1 Decide what "portable" means for you

There are three realistic goals, in increasing order of cost:

1. **Portable skills**: you know the differences and can port when needed. Free; this guide.
2. **Portable queries**: application DML (`SELECT`/`INSERT`/`UPDATE`/`DELETE`) runs on two or more named engines,
   typically because a product supports "PostgreSQL or MySQL" or uses SQLite in tests and PostgreSQL in production.
   DDL, migrations and administrative scripts are maintained per engine.
3. **Fully portable schema and code**: one set of DDL and DML for all engines. Expensive, and usually a mistake
   (18.3).

### 18.2 Checklist

Names and literals

- Lower-case, unquoted `snake_case` identifiers, no reserved words (`user`, `order`, `group`, `key`, `value`, `date`),
  at most 30 characters.
- Single quotes for strings; double a quote inside; no backslash escapes; no double-quoted strings.
- Bind parameters for every value. The placeholder syntax itself (`$1`, `?`, `:name`, `@p1`) is a driver matter.

Types

- Use `INTEGER`, `BIGINT`, `DECIMAL(p,s)`, `VARCHAR(n)`, `DATE`, `TIMESTAMP`, `CHAR(n)` sparingly. Avoid `TEXT`
  (not in Oracle/SQL Server in the same sense), `BOOLEAN` (not in SQL Server, old Oracle), `SERIAL`, `ENUM`,
  `UNSIGNED`, arrays.
- Money in `DECIMAL`, never floating point; in SQLite, integer cents.
- Store timestamps in UTC; convert in the application.
- Do not rely on `VARCHAR` length enforcement (SQLite ignores it) or on silent truncation (lenient MySQL).

Expressions

- `COALESCE`, not `IFNULL`/`NVL`/`ISNULL`. `CASE`, not `IF()`/`IIF()`/`DECODE`.
- `CAST(x AS type)`, not `::` or `CONVERT`; `CAST(x AS INTEGER)` fails in MySQL (use a type that works on your
  targets, such as `DECIMAL`).
- Never `/` on two integers when you want a fraction: multiply by `1.0` first.
- `x / NULLIF(y, 0)` to make division by zero NULL everywhere.
- `CHAR_LENGTH`, not `LENGTH`, when you mean characters.
- Concatenation: there is no portable operator across all six engines. `||` works in PostgreSQL, SQLite, Oracle,
  SQL Server 2025, and MySQL/MariaDB only with `PIPES_AS_CONCAT`. Pick per target set, or build strings in the
  application.
- `(a <> b OR a IS NULL)` instead of `IS DISTINCT FROM`.
- Comparisons between values of the same type only; no `string_col = 0`.

Queries

- Every non-aggregated select column appears in `GROUP BY`.
- Explicit `ORDER BY` with a unique tie-breaker whenever order matters, and `CASE WHEN col IS NULL THEN 1 ELSE 0 END`
  when NULL position matters.
- `LEFT JOIN` + `UNION ALL` + `NOT EXISTS` instead of `FULL OUTER JOIN` if MySQL/MariaDB are targets.
- CTEs and window functions are safe on current versions of all six engines; `FILTER`, `QUALIFY`, `DISTINCT ON`,
  `LATERAL` are not.
- `SELECT` without `FROM` (not `FROM DUAL`) unless pre-23ai Oracle is a target.
- Row limiting: `LIMIT n OFFSET m` for PostgreSQL/MySQL/MariaDB/SQLite; `OFFSET ... FETCH` for SQL Server/Oracle.
  Isolate it in one place in your query builder.
- Case-insensitive search: `LOWER(col) = LOWER(:value)` with an expression index, or a per-engine collation.

Writes and transactions

- No `RETURNING`/`OUTPUT` if MySQL is a target; fetch generated keys through the driver.
- Upsert is per engine; wrap it in one function of your data-access layer.
- Set the isolation level explicitly where it matters; retry on SQLSTATE `40001` and deadlocks.
- Do not mix DDL into data transactions (MySQL, MariaDB, Oracle commit implicitly).
- Name every constraint and index explicitly; generated names differ.

Configuration

- MySQL/MariaDB: `sql_mode` including `STRICT_ALL_TABLES` (or `STRICT_TRANS_TABLES`) and `ONLY_FULL_GROUP_BY`;
  connection character set `utf8mb4`; consider `ANSI_QUOTES` and `PIPES_AS_CONCAT` if you want standard behaviour.
- SQLite: `PRAGMA foreign_keys = ON` on every connection; `STRICT` tables; WAL mode for concurrency.
- PostgreSQL: decide on deterministic vs ICU collations up front; avoid depending on the OS C library's sort order.

Testing

- **Run the test suite against every target engine**, in CI, using the real versions (containers make this cheap).
  SQLite-in-tests-and-PostgreSQL-in-production misses most of section 15.
- Compare results, not just "no error": the dangerous differences return plausible rows.

### 18.3 When to give up on portability

Portability has a cost: you give up the best features of every engine and test on all of them. It is worth paying when
you ship a product that customers install on *their* database. It is usually not worth paying when you own the
deployment. Give up, deliberately, when:

- **You need a feature only one engine has**: `jsonb` with GIN indexes, `RETURNING`, transactional DDL, `DISTINCT ON`,
  exclusion constraints, PostGIS, `MATCH_RECOGNIZE`, columnstore indexes. Emulating these portably is slower, more
  complex and buggier.
- **The schema is the product**: DDL (types, defaults, identity, indexes, partitioning, collations) is far less
  portable than DML. Maintain DDL per engine and generate it with a migration tool.
- **Performance tuning starts**: indexes, hints, plan shapes and statistics are engine-specific by nature.
- **Stored procedures and triggers are involved**: translating PL/pgSQL to T-SQL or PL/SQL is a rewrite.
- **"Database independence" is hypothetical**: most applications never switch engines. Code written for a
  hypothetical port is paid for now; the port, if it ever happens, will need work anyway.

A middle path that works well: write standard SQL by default (it costs nothing and helps readers), isolate the
engine-specific statements behind a small data-access layer, and use engine features freely inside that layer.

---

## 19. Tools that translate SQL

### 19.1 sqlglot

[sqlglot](https://github.com/tobymao/sqlglot) is a Python library (no dependencies) that parses SQL from about 30
dialects into an abstract syntax tree and generates SQL for another dialect. It is also a formatter, linter,
optimizer and lineage tool, and is used inside many data tools. Version 30.40.0 was installed in a virtual environment
for this guide:

```python
# file: translate.py
import sqlglot

cases = [
    ("SELECT name FROM products ORDER BY price DESC LIMIT 3", "postgres", ["tsql", "oracle", "mysql"]),
    ("SELECT name || ' (' || sku || ')' AS label FROM products WHERE name ILIKE '%book%'",
     "postgres", ["mysql", "sqlite", "tsql"]),
    ("SELECT DATE_FORMAT(ordered_at, '%Y-%m') AS m, IFNULL(shipped_at, NOW()) FROM orders",
     "mysql", ["postgres", "sqlite"]),
    ("SELECT attributes->>'brand' FROM products", "postgres", ["mysql", "sqlite"]),
    ("SELECT `order_id` FROM `orders` LIMIT 5, 10", "mysql", ["postgres", "tsql"]),
]
for sql, src, targets in cases:
    print(f"-- {src}: {sql}")
    for t in targets:
        print(f"{t:>9}: {sqlglot.transpile(sql, read=src, write=t)[0]}")
    print()
```

```text
-- postgres: SELECT name FROM products ORDER BY price DESC LIMIT 3
     tsql: SELECT TOP 3 name FROM products ORDER BY CASE WHEN price IS NULL THEN 1 ELSE 0 END DESC, price DESC
   oracle: SELECT name FROM products ORDER BY price DESC FETCH FIRST 3 ROWS ONLY
    mysql: SELECT name FROM products ORDER BY CASE WHEN price IS NULL THEN 1 ELSE 0 END DESC, price DESC LIMIT 3

-- postgres: SELECT name || ' (' || sku || ')' AS label FROM products WHERE name ILIKE '%book%'
    mysql: SELECT CONCAT(name, ' (', sku, ')') AS label FROM products WHERE LOWER(name) LIKE LOWER('%book%')
   sqlite: SELECT name || ' (' || sku || ')' AS label FROM products WHERE LOWER(name) LIKE LOWER('%book%')
     tsql: SELECT name + ' (' + sku + ')' AS label FROM products WHERE name ILIKE '%book%'

-- mysql: SELECT DATE_FORMAT(ordered_at, '%Y-%m') AS m, IFNULL(shipped_at, NOW()) FROM orders
 postgres: SELECT TO_CHAR(CAST(ordered_at AS TIMESTAMP), 'YYYY-MM') AS m, COALESCE(shipped_at, NOW()) FROM orders
   sqlite: SELECT STRFTIME('%Y-%m', ordered_at) AS m, COALESCE(shipped_at, NOW()) FROM orders

-- postgres: SELECT attributes->>'brand' FROM products
    mysql: SELECT attributes ->> '$.brand' FROM products
   sqlite: SELECT attributes ->> '$.brand' FROM products

-- mysql: SELECT `order_id` FROM `orders` LIMIT 5, 10
 postgres: SELECT "order_id" FROM "orders" LIMIT 10 OFFSET 5
     tsql: SELECT [order_id] FROM [orders] ORDER BY (SELECT NULL) OFFSET 5 ROWS FETCH FIRST 10 ROWS ONLY
```

What it got right, and it is a lot: `LIMIT` to `TOP`/`FETCH FIRST`, `LIMIT m, n` to `LIMIT n OFFSET m`, `||` to
`CONCAT` for MySQL and to `+` for T-SQL, `ILIKE` to `LOWER() LIKE LOWER()`, `IFNULL` to `COALESCE`, MySQL date format
strings to `TO_CHAR` and `STRFTIME` patterns, PostgreSQL's key-based `->>` to a JSON path. It even preserved NULL
ordering: PostgreSQL sorts NULLs first in `DESC` order, MySQL and SQL Server last, so sqlglot added the
`CASE WHEN price IS NULL` term (section 9.4).

What it got wrong: `ILIKE` was left untranslated for T-SQL, which has no `ILIKE`; `NOW()` was passed through to SQLite,
which has no `NOW()`. Checked against the engines:

```sql
-- generated for MySQL, run on MySQL 8.4
SELECT CONCAT(name, ' (', sku, ')') AS label FROM products WHERE LOWER(name) LIKE LOWER('%book%');
```

```text
+--------------------------+
| label                    |
+--------------------------+
| UltraBook 14 (LAP-001)   |
| ProBook 16 (LAP-002)     |
| StudentBook 13 (LAP-003) |
+--------------------------+
```

```sql
-- generated for SQLite, run on SQLite 3.55
SELECT STRFTIME('%Y-%m', ordered_at) AS m, COALESCE(shipped_at, NOW()) FROM orders LIMIT 1;
```

```text
Parse error near line 1: no such function: NOW
  E('%Y-%m', ordered_at) AS m, COALESCE(shipped_at, NOW()) FROM orders LIMIT 1;
                                      error here ---^
```

The MySQL version with the NULL-ordering `CASE` also ran correctly on MariaDB 11.4 (ProBook 16, UltraBook 14,
StudentBook 13). sqlglot translates **syntax**, plus some well-known semantic differences; it cannot know your
collation, your `sql_mode`, whether `5/2` should be 2 or 2.5 in your report, or that `CONCAT` with NULL behaves
differently. Treat its output as a first draft that must pass your tests on the target engine. It is excellent for
migrating hundreds of reporting queries, for linting (`sqlglot.parse_one(sql, read="postgres")` raises on syntax errors),
and for building dialect-neutral query generators.

### 19.2 Other tools

| Tool | What it does |
|---|---|
| **sqlglot** | Python transpiler between ~30 dialects; also optimizer, formatter, lineage. |
| **SQLines** (SQL and Data) | Converts schemas, data and procedural code between Oracle, SQL Server, DB2, MySQL, PostgreSQL and others. |
| **AWS Schema Conversion Tool / DMS Schema Conversion** | Converts schemas and stored code for migrations into AWS databases (Aurora, RDS); flags what it cannot convert. |
| **Ora2Pg** | Perl tool migrating Oracle (and MySQL) schemas, data and PL/SQL to PostgreSQL; produces a migration cost report. |
| **pgloader** | Loads data from MySQL, SQLite, SQL Server and files into PostgreSQL with type casting rules, including schema creation. |
| **Babelfish for PostgreSQL** | A PostgreSQL extension that speaks the SQL Server wire protocol and T-SQL. |
| **jOOQ** (Java), **SQLAlchemy Core** (Python), **Knex/Kysely** (JS) | Query builders that render one query AST into each dialect's syntax. |
| **ORMs** (Hibernate, Entity Framework, Django ORM, ActiveRecord) | Generate dialect-specific SQL and map error codes; portability stops at raw SQL and migrations. |
| **sqlfluff** | Dialect-aware SQL linter and formatter (not a translator). |

None of them removes the need to test on the target engine.

---

## Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| `\|\|` used for concatenation on MySQL/MariaDB | Result is `0` (logical OR of two strings), no error | `CONCAT()` there, or `sql_mode` with `PIPES_AS_CONCAT` |
| `CONCAT()` assumed to behave the same everywhere | NULL result in MySQL/MariaDB, NULL skipped in PostgreSQL/SQLite | `COALESCE` each nullable argument |
| Double quotes for strings ported from MySQL | PostgreSQL/SQLite: "column does not exist" | Single quotes for strings; `ANSI_QUOTES` in MySQL |
| Double-quoted identifiers ported to MySQL | Query returns the literal text instead of the column | Backticks, or `ANSI_QUOTES` |
| Mixed-case quoted names in PostgreSQL | Every query needs `"Name"` forever | Lower-case unquoted names |
| MySQL table names differ in case between OSes | Works on Windows/macOS, "table doesn't exist" on Linux | Lower-case names; set `lower_case_table_names` consistently |
| Integer division | Average is `2` in PostgreSQL/SQLite, `2.5000` in MySQL | Multiply by `1.0` or cast before dividing |
| Division by zero | Error in PostgreSQL, silent NULL elsewhere | `x / NULLIF(y, 0)` |
| Case-insensitive defaults in MySQL/MariaDB | Duplicate-looking usernames rejected, `Garcia` matches `García` | Choose collations deliberately (`_bin`, `_as_cs`) |
| Case-sensitive defaults in PostgreSQL/SQLite | Searches miss rows | `LOWER()` with expression index, `ILIKE`, ICU nondeterministic collation, `NOCASE` |
| NULL sort position | Rows with NULL jump from end to start after a port | `CASE WHEN col IS NULL THEN 1 ELSE 0 END` in `ORDER BY` |
| Lenient `GROUP BY` in MariaDB/SQLite | Arbitrary or mismatched values in reports | List every column in `GROUP BY`; enable `ONLY_FULL_GROUP_BY` |
| Non-strict `sql_mode` | `'12abc'` stored as 12, dates as `0000-00-00`, strings truncated | Strict mode; check warnings |
| SQLite type affinity | Text in integer columns, `VARCHAR(n)` not enforced | `STRICT` tables, `CHECK` constraints |
| SQLite foreign keys off | Orphan rows accepted | `PRAGMA foreign_keys = ON` per connection |
| `CHECK` constraints on MySQL < 8.0.16 | Constraint silently ignored; fails after upgrade | Clean data before upgrading; verify with an `INSERT` test |
| DDL inside transactions on MySQL/MariaDB/Oracle | Partial migrations, "rolled back" rows still present | One DDL per migration step; no DDL in data transactions |
| Different default isolation | Code that re-reads sees different data after a port | Set isolation explicitly; test concurrency |
| `LIMIT m, n` argument order | Wrong page of results | `LIMIT n OFFSET m` |
| `RETURNING` on MySQL / `UPDATE ... RETURNING` on MariaDB | Syntax error | Driver-generated keys; separate `SELECT` |
| `INSERT OR REPLACE` / `REPLACE INTO` used as upsert | Other columns reset, cascades and delete triggers fire | Real upsert (`ON CONFLICT`, `ON DUPLICATE KEY`) |
| MySQL `AS new` upsert alias on MariaDB | Syntax error | `VALUES(col)` (works on both, deprecated in MySQL) |
| `LENGTH` for characters in MySQL | Byte count for non-ASCII text | `CHAR_LENGTH` |
| Month arithmetic on the 31st | SQLite overflows into the next month | SQLite `'floor'` modifier, or clamp in code |
| `GROUP_CONCAT` truncation | Long lists silently cut at 1024 bytes | Raise `group_concat_max_len` |
| Error handling by SQLSTATE across engines | MySQL uses `23000`/`HY000` for everything | Match vendor error numbers per engine |
| Trusting a SQL translator | Output parses but fails (`NOW()` in SQLite) or changes meaning | Run translated SQL in tests on the target engine |
| Expecting `GRAPH_TABLE` in PostgreSQL 19.0 | Syntax error at `PROPERTY` / `MATCH` | Joins or recursive CTEs; Oracle 23ai or DuckDB with `duckpgq` for SQL/PGQ |

---

## Cheat sheet

```sql
-- Identifiers            PG "x" (folds lower) | MySQL/MariaDB `x` | SQLite "x" `x` [x] | MSSQL [x] | Oracle "x" (folds UPPER)
-- Strings                'it''s' everywhere; MySQL also 'it\'s'; PG E'it\'s'; PG $$it's$$
-- Concatenation          PG/SQLite/Oracle a || b | MySQL/MariaDB CONCAT(a, b) | MSSQL a + b (2025: ||)
--                        CONCAT(a, NULL): PG/SQLite skip NULL, MySQL/MariaDB NULL
-- Empty string           '' IS NULL is true only in Oracle
-- Booleans               PG boolean | MySQL/MariaDB TINYINT(1) | SQLite 0/1 | MSSQL BIT | Oracle 23ai BOOLEAN

-- Identity
id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY      -- PG, Oracle 12c+
id INT AUTO_INCREMENT PRIMARY KEY                    -- MySQL, MariaDB
id INTEGER PRIMARY KEY                               -- SQLite (rowid)
id INT IDENTITY(1,1) PRIMARY KEY                     -- SQL Server
-- Sequences: PG nextval('s') | MariaDB NEXT VALUE FOR s / nextval(s) | MSSQL/Oracle NEXT VALUE FOR s / s.NEXTVAL

-- Row limiting
... ORDER BY x LIMIT 10 OFFSET 20                    -- PG, MySQL, MariaDB, SQLite
... ORDER BY x OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY  -- PG, MariaDB, MSSQL, Oracle
SELECT TOP (10) ... ORDER BY x                       -- MSSQL

-- Upsert
INSERT ... ON CONFLICT (k) DO UPDATE SET c = EXCLUDED.c         -- PG, SQLite
INSERT ... ON CONFLICT (k) DO SELECT RETURNING *                -- PG 19
INSERT ... AS new ON DUPLICATE KEY UPDATE c = new.c             -- MySQL 8.0.19+
INSERT ... ON DUPLICATE KEY UPDATE c = VALUES(c)                -- MariaDB (and MySQL, deprecated)
MERGE INTO t USING s ON (...) WHEN MATCHED ... WHEN NOT MATCHED ...  -- PG 15+, MSSQL, Oracle

-- Returning changed rows
RETURNING *              -- PG (all DML, OLD/NEW in 18), SQLite (all DML), MariaDB (INSERT/DELETE)
OUTPUT inserted.*, deleted.*   -- SQL Server
-- MySQL: none -> LAST_INSERT_ID()

-- Null-safe equality     PG/SQLite/MSSQL 2022 a IS NOT DISTINCT FROM b | MySQL/MariaDB a <=> b | SQLite a IS b
-- NULL ordering          PG/Oracle NULL last ASC | MySQL/MariaDB/SQLite/MSSQL NULL first ASC
--                        portable: ORDER BY CASE WHEN c IS NULL THEN 1 ELSE 0 END, c
-- FULL OUTER JOIN        not MySQL/MariaDB: LEFT JOIN ... UNION ALL ... WHERE NOT EXISTS
-- EXCEPT                 Oracle: MINUS (EXCEPT 21c+); MySQL 8.0.31+
-- Integer division       PG/SQLite/MSSQL 5/2 = 2 | MySQL/MariaDB/Oracle 5/2 = 2.5 | MySQL 5 DIV 2 = 2
-- Divide by zero         PG/MSSQL/Oracle error | MySQL/MariaDB/SQLite NULL -> use x / NULLIF(y, 0)
-- CAST to integer        CAST(x AS INTEGER) except MySQL: CAST(x AS SIGNED)
-- Length                 CHAR_LENGTH(s) = characters; MySQL LENGTH(s) = bytes; MSSQL LEN(s)
-- No-FROM select         SELECT 1   (Oracle < 23ai: SELECT 1 FROM DUAL)

-- Dates: add one month
d + INTERVAL '1 month'          -- PG
d + INTERVAL 1 MONTH            -- MySQL, MariaDB
date(d, '+1 month')             -- SQLite (Jan 31 -> Mar 3!)
DATEADD(month, 1, d)            -- SQL Server
ADD_MONTHS(d, 1)                -- Oracle

-- Strictness switches
SET SESSION sql_mode = 'STRICT_ALL_TABLES,ONLY_FULL_GROUP_BY,ANSI_QUOTES,PIPES_AS_CONCAT';  -- MySQL/MariaDB
PRAGMA foreign_keys = ON;  CREATE TABLE t (...) STRICT;                                    -- SQLite

-- Defaults
-- isolation: PG READ COMMITTED | MySQL/MariaDB REPEATABLE READ | SQLite SERIALIZABLE | MSSQL READ COMMITTED (locking)
-- transactional DDL: PG, SQLite yes | MySQL, MariaDB, Oracle no (implicit commit)
-- collation: PG/SQLite case-sensitive | MySQL/MariaDB/MSSQL case-insensitive

-- Conformance list (PostgreSQL)
SELECT feature_id, feature_name, is_supported FROM information_schema.sql_features WHERE sub_feature_id = '';

-- Translate (Python)
-- import sqlglot; sqlglot.transpile(sql, read="postgres", write="mysql")[0]
```

---

## Official references

PostgreSQL 19:

- SQL conformance (Appendix D): https://www.postgresql.org/docs/19/features.html
- Supported and unsupported features list: https://www.postgresql.org/docs/19/features-sql-standard.html
- SQL key words: https://www.postgresql.org/docs/19/sql-keywords-appendix.html
- Lexical structure (identifiers, constants): https://www.postgresql.org/docs/19/sql-syntax-lexical.html
- `INSERT ... ON CONFLICT`: https://www.postgresql.org/docs/19/sql-insert.html
- `MERGE`: https://www.postgresql.org/docs/19/sql-merge.html
- `REPACK`: https://www.postgresql.org/docs/19/sql-repack.html
- `WAIT FOR`: https://www.postgresql.org/docs/19/sql-wait.html
- Window functions (`IGNORE NULLS`): https://www.postgresql.org/docs/19/functions-window.html
- Collation support: https://www.postgresql.org/docs/19/collation.html
- Error codes (SQLSTATE): https://www.postgresql.org/docs/19/errcodes-appendix.html
- Release notes: https://www.postgresql.org/docs/19/release.html (and https://www.postgresql.org/docs/release/ for 17 and 18)

MySQL 8.4:

- MySQL standards compliance: https://dev.mysql.com/doc/refman/8.4/en/compatibility.html
- Server SQL modes: https://dev.mysql.com/doc/refman/8.4/en/sql-mode.html
- Identifier case sensitivity: https://dev.mysql.com/doc/refman/8.4/en/identifier-case-sensitivity.html
- `INSERT ... ON DUPLICATE KEY UPDATE`: https://dev.mysql.com/doc/refman/8.4/en/insert-on-duplicate.html
- Statements that cause an implicit commit: https://dev.mysql.com/doc/refman/8.4/en/implicit-commit.html
- Type conversion in expression evaluation: https://dev.mysql.com/doc/refman/8.4/en/type-conversion.html
- Handling of GROUP BY: https://dev.mysql.com/doc/refman/8.4/en/group-by-handling.html
- Character sets and collations: https://dev.mysql.com/doc/refman/8.4/en/charset.html
- Error message reference: https://dev.mysql.com/doc/mysql-errors/8.4/en/

MariaDB 11.4:

- Incompatibilities and differences between MariaDB and MySQL: https://mariadb.com/kb/en/mariadb-vs-mysql-compatibility/
- SQL_MODE: https://mariadb.com/kb/en/sql-mode/
- SQL_MODE=ORACLE: https://mariadb.com/kb/en/sql_modeoracle/
- Sequences: https://mariadb.com/kb/en/sequences/
- `INSERT ... RETURNING`: https://mariadb.com/kb/en/insertreturning/
- Character sets and collations: https://mariadb.com/kb/en/character-sets/

SQLite:

- SQL as understood by SQLite: https://www.sqlite.org/lang.html
- Datatypes and type affinity: https://www.sqlite.org/datatype3.html
- STRICT tables: https://www.sqlite.org/stricttables.html
- Quirks, caveats and gotchas: https://www.sqlite.org/quirks.html
- SQL features SQLite does not implement: https://www.sqlite.org/omitted.html
- NULL handling in SQLite versus other engines: https://www.sqlite.org/nulls.html
- Foreign key support: https://www.sqlite.org/foreignkeys.html
- UPSERT: https://www.sqlite.org/lang_upsert.html
- Date and time functions: https://www.sqlite.org/lang_datefunc.html
- Result and error codes: https://www.sqlite.org/rescode.html

Others:

- ISO/IEC 9075 (catalogue entries for each part): https://www.iso.org/standard/76583.html (Part 2, SQL/Foundation, 2023)
- SQL Server 2025 T-SQL reference: https://learn.microsoft.com/en-us/sql/t-sql/language-reference
- Oracle Database 23ai SQL Language Reference: https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/
- sqlglot: https://github.com/tobymao/sqlglot and https://sqlglot.com/
