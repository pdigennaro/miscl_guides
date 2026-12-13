# Indexes, Query Planning and Performance

This guide explains why a query is fast or slow and what you can do about it. It starts at the bottom, with how rows are laid out on disk in PostgreSQL, MySQL/InnoDB and SQLite, then covers what an index physically is, which predicates a B-tree can and cannot serve, the specialised PostgreSQL index types (hash, GIN, GiST, SP-GiST, BRIN), and the special forms of index (unique, partial, expression, covering). The second half is about the planner: reading `EXPLAIN` and `EXPLAIN ANALYZE` output node by node, how statistics drive row estimates, why plans go wrong, how to write predicates the planner can use, pagination, N+1 queries, fast counting, a tuning workflow built on `pg_stat_statements` and `auto_explain`, and table partitioning. MySQL 8.4, MariaDB 11.4 and SQLite get their own sections for their `EXPLAIN` dialects and index features.

Neighbouring topics live elsewhere: table design and normalisation are in [Database design and modeling](09-database-design-and-modeling.md); how indexes interact with locking, MVCC and `VACUUM` from a concurrency point of view is in [Transactions, concurrency and locking](11-transactions-concurrency-and-locking.md); `jsonb`, arrays and full-text search operators (the things GIN indexes accelerate) are in [JSON, arrays, full text and special types](08-json-arrays-full-text-and-special-types.md); server configuration, monitoring and backups are in [Security, administration and operations](13-security-administration-and-operations.md). The sample `shop` schema is described in [the sample database](00-sample-database.md).

> **Every example was run.** PostgreSQL 19.0, MySQL 8.4.13, MariaDB 11.4.14 and SQLite 3.55.0 were used, and every output below was copied from a real run; psql shows NULL as `(null)`. Plans, costs and row estimates depend on data, statistics samples and settings; timings (`actual time`, `Execution Time`, `Time:`) depend on the machine and on what is cached, so your numbers will differ. Plan shapes should match if you build the same tables. SQL Server 2025 and Oracle 23ai snippets are marked "(not run)".

## Table of Contents

1. [Test data for this guide](#1-test-data-for-this-guide)
2. [How rows are stored](#2-how-rows-are-stored)
3. [What an index is: B-tree internals](#3-what-an-index-is-b-tree-internals)
4. [Which predicates a B-tree can use](#4-which-predicates-a-b-tree-can-use)
5. [PostgreSQL index types](#5-postgresql-index-types)
6. [Unique, partial, expression and covering indexes](#6-unique-partial-expression-and-covering-indexes)
7. [Index-only scans and the visibility map](#7-index-only-scans-and-the-visibility-map)
8. [Combining conditions: multicolumn indexes, bitmap scans, skip scan](#8-combining-conditions-multicolumn-indexes-bitmap-scans-skip-scan)
9. [Index maintenance: CONCURRENTLY, bloat, REINDEX, unused and duplicate indexes](#9-index-maintenance-concurrently-bloat-reindex-unused-and-duplicate-indexes)
10. [EXPLAIN in depth](#10-explain-in-depth)
11. [Plan node reference](#11-plan-node-reference)
12. [Statistics and row estimates](#12-statistics-and-row-estimates)
13. [Sargable predicates and common causes of bad plans](#13-sargable-predicates-and-common-causes-of-bad-plans)
14. [Pagination, N+1 queries and counting](#14-pagination-n1-queries-and-counting)
15. [A tuning workflow: pg_stat_statements, auto_explain and key settings](#15-a-tuning-workflow-pg_stat_statements-auto_explain-and-key-settings)
16. [Partitioning](#16-partitioning)
17. [MySQL and MariaDB](#17-mysql-and-mariadb)
18. [SQLite](#18-sqlite)
19. [SQL Server and Oracle in brief](#19-sql-server-and-oracle-in-brief)
20. [Common pitfalls](#common-pitfalls)
21. [Cheat sheet](#cheat-sheet)
22. [Official references](#official-references)

---

## 1. Test data for this guide

The shop tables hold a few dozen rows. On tables that small every engine reads the whole table, because reading one or two pages is cheaper than walking an index, so they teach nothing about plans. This guide builds its own larger tables with `generate_series`: 200,000 customers and 2,000,000 orders. Everything runs in a database of its own created from the sample database (`CREATE DATABASE g10 TEMPLATE shop`), so the shop tables are available too. The script took about 40 seconds here, most of it for the foreign-key checks of the bulk insert.

```sql
-- file: g10-setup.sql
SELECT setseed(0.42);

CREATE TABLE big_customers (
    customer_id  integer PRIMARY KEY,
    email        text        NOT NULL,
    country      char(2)     NOT NULL,
    city         text,
    tier         text        NOT NULL,
    created_at   timestamptz NOT NULL
);

INSERT INTO big_customers
SELECT g,
       'user' || g || '@example.com',
       (ARRAY['IT','FR','DE','ES','GB','US','PT','SE','CZ','NL'])[1 + (g % 10)],
       'City ' || (g % 500),
       CASE WHEN g % 100 = 0 THEN 'gold' WHEN g % 10 = 0 THEN 'silver' ELSE 'basic' END,
       timestamptz '2020-01-01' + (g * interval '13 minutes')
FROM generate_series(1, 200000) AS g;

CREATE TABLE big_orders (
    order_id     bigint PRIMARY KEY,
    customer_id  integer       NOT NULL REFERENCES big_customers,
    status       text          NOT NULL,
    ordered_at   timestamptz   NOT NULL,
    amount       numeric(10,2) NOT NULL,
    note         text
);

INSERT INTO big_orders
SELECT g,
       1 + floor(random() * 200000)::int,
       CASE WHEN random() < 0.01 THEN 'pending'
            WHEN random() < 0.03 THEN 'cancelled'
            ELSE 'delivered' END,
       timestamptz '2022-01-01' + (g * interval '1 minute') + (random() * interval '30 seconds'),
       round((5 + random() * 495)::numeric, 2),
       CASE WHEN g % 50 = 0 THEN 'gift wrap please' END
FROM generate_series(1, 2000000) AS g;

VACUUM ANALYZE big_customers, big_orders;
```

Some properties are deliberate and come back later:

- `ordered_at` grows with `order_id`, so the table is physically sorted by time (good for BRIN and range scans).
- `customer_id` in `big_orders` is random, so the rows of one customer are scattered over the table.
- `status` is skewed: about 96% `delivered`, 3% `cancelled`, 1% `pending`.
- In `big_customers`, `city` determines `country` (both derive from `g`), and every `gold` customer is in `IT`. These correlations fool the planner in [section 12](#12-statistics-and-row-estimates).

The examples build on each other: an index created in one section exists in the following ones until a section drops it. Other sections add small tables of their own (`catalog`, `readings`, `stores`, `orders_part`, ...); their scripts are shown where they are used.

---

## 2. How rows are stored

You cannot reason about index cost without knowing what a "page" and a "row pointer" are, because every plan cost is ultimately a count of pages read plus rows processed.

### 2.1 PostgreSQL: heap files, pages and tuples

A PostgreSQL table is a **heap**: an unordered file of fixed-size pages (8 kB by default). Each page holds a header, an array of line pointers, and the row versions ("tuples") themselves, packed from the end of the page backwards. A row's physical address is its `ctid`: `(page number, line pointer number)`.

```sql
SELECT relname, relpages, reltuples::bigint, pg_size_pretty(pg_relation_size(oid)) AS heap,
       pg_size_pretty(pg_total_relation_size(oid)) AS total
FROM pg_class WHERE relname IN ('big_customers','big_orders') ORDER BY 1;
SELECT ctid, order_id, status FROM big_orders ORDER BY order_id LIMIT 3;
SHOW block_size;
```

```text
    relname    | relpages | reltuples |  heap  | total  
---------------+----------+-----------+--------+--------
 big_customers |     2062 |    200000 | 16 MB  | 20 MB
 big_orders    |    16807 |   2000000 | 131 MB | 174 MB
(2 rows)

 ctid  | order_id |  status   
-------+----------+-----------
 (0,1) |        1 | delivered
 (0,2) |        2 | delivered
 (0,3) |        3 | delivered
(3 rows)

 block_size 
------------
 8192
(1 row)
```

`relpages` and `reltuples` are the planner's idea of the table size; they are refreshed by `VACUUM`, `ANALYZE` and `CREATE INDEX`. The total size includes indexes and TOAST.

Because of MVCC, an `UPDATE` never overwrites a row in place: it writes a **new tuple version** and marks the old one as deleted by setting its `xmax`. The `pageinspect` extension lets you look inside a page:

```sql
CREATE TABLE heap_demo (id int PRIMARY KEY, v text);
INSERT INTO heap_demo VALUES (1,'a'),(2,'b'),(3,'c');
SELECT ctid, xmin, xmax, * FROM heap_demo;
UPDATE heap_demo SET v = 'B' WHERE id = 2;
SELECT ctid, xmin, xmax, * FROM heap_demo;
CREATE EXTENSION pageinspect;
SELECT lp, lp_off, lp_len, t_xmin, t_xmax, t_ctid, t_infomask2 & 16384 > 0 AS hot_updated
FROM heap_page_items(get_raw_page('heap_demo', 0));
```

```text
 ctid  | xmin | xmax | id | v 
-------+------+------+----+---
 (0,1) |  791 |    0 |  1 | a
 (0,2) |  791 |    0 |  2 | b
 (0,3) |  791 |    0 |  3 | c
(3 rows)

UPDATE 1
 ctid  | xmin | xmax | id | v 
-------+------+------+----+---
 (0,1) |  791 |    0 |  1 | a
 (0,3) |  791 |    0 |  3 | c
 (0,4) |  792 |    0 |  2 | B
(3 rows)

 lp | lp_off | lp_len | t_xmin | t_xmax | t_ctid | hot_updated 
----+--------+--------+--------+--------+--------+-------------
  1 |   8160 |     30 |    791 |      0 | (0,1)  | f
  2 |   8128 |     30 |    791 |    792 | (0,4)  | t
  3 |   8096 |     30 |    791 |      0 | (0,3)  | f
  4 |   8064 |     30 |    792 |      0 | (0,4)  | f
(4 rows)
```

(Transaction ids will differ on your system.) The updated row moved from `(0,2)` to `(0,4)`; the old version still occupies space until `VACUUM` reclaims it. Consequences for performance:

- **Indexes point at `ctid`s.** A new row version normally needs new entries in every index of the table. The exception is a **HOT update** (heap-only tuple): if no indexed column changed and the new version fits on the same page, the old version just chains to the new one (`hot_updated = t` above) and indexes are not touched. Leaving free space in pages (`ALTER TABLE ... SET (fillfactor = 90)`) and not indexing frequently updated columns both increase HOT updates.
- **Dead tuples cost reads** until vacuum removes them, and they are why a table that sees many updates grows ("bloat", see [section 9](#9-index-maintenance-concurrently-bloat-reindex-unused-and-duplicate-indexes)).
- **The heap has no order.** Rows land wherever there is room. `big_orders` happens to be in `ordered_at` order only because it was bulk-loaded that way. `CLUSTER table USING index` rewrites a table once in index order, but the order is not maintained afterwards.

### 2.2 TOAST: large values live out of line

A tuple must fit in a page, so values larger than about 2 kB are compressed and, if still too big, moved to a separate **TOAST table** in chunks. The main row keeps a small pointer.

```sql
CREATE TABLE toast_demo (id int PRIMARY KEY, body text);
INSERT INTO toast_demo
SELECT g, (SELECT string_agg(md5(g::text || i::text), '') FROM generate_series(1, 200) i)
FROM generate_series(1, 1000) g;
SELECT c.relname, t.relname AS toast_table,
       pg_size_pretty(pg_relation_size(c.oid)) AS main,
       pg_size_pretty(pg_relation_size(t.oid)) AS toast
FROM pg_class c JOIN pg_class t ON t.oid = c.reltoastrelid
WHERE c.relname = 'toast_demo';
SELECT length(body) AS chars, pg_column_size(body) AS stored_bytes,
       pg_column_compression(body) AS compression
FROM toast_demo WHERE id = 1;
SELECT attname, attstorage FROM pg_attribute WHERE attrelid='toast_demo'::regclass AND attnum>0;
```

```text
  relname   |  toast_table   | main  |  toast  
------------+----------------+-------+---------
 toast_demo | pg_toast_17707 | 56 kB | 8000 kB
(1 row)

 chars | stored_bytes | compression 
-------+--------------+-------------
  6400 |         6360 | lz4
(1 row)

 attname | attstorage 
---------+------------
 id      | p
 body    | x
(2 rows)
```

The heap is only 56 kB; the 6,400-character bodies (random hex, which barely compresses) live in the 8 MB TOAST table. `attstorage = 'x'` (extended) means "compress, then move out of line"; `p` (plain) is for fixed-width types. The default compression method in this build is `lz4` (`SHOW default_toast_compression`). Practical effects:

- `SELECT *` on a table with big `text`/`jsonb`/`bytea` columns reads the TOAST table too; selecting only the columns you need avoids that work. A sequential scan that never touches the big column is cheap even if the column is huge.
- `pg_column_size()` shows the stored (possibly compressed) size; `length()` shows the logical size.

### 2.3 MySQL/InnoDB: the table is the primary-key B-tree

InnoDB stores a table as a **clustered index**: a B-tree ordered by the primary key whose leaf pages contain the full rows (16 kB pages by default). There is no separate heap. If you define no primary key InnoDB uses the first `UNIQUE NOT NULL` index, or invents a hidden 6-byte row id.

**Secondary indexes store the primary-key value**, not a physical address. A lookup through a secondary index therefore goes: secondary B-tree -> primary key value -> descend the clustered B-tree -> row. You can see the appended primary key in InnoDB's index statistics. The MySQL copy of `big_orders` (500,000 rows, built with a recursive CTE; script in [section 17](#17-mysql-and-mariadb)) has an index on `customer_id` only, yet InnoDB reports a second key part:

MySQL 8.4:

```sql
SELECT index_name, stat_name, stat_value, stat_description
FROM mysql.innodb_index_stats
WHERE database_name='g10' AND table_name='big_orders';
```

```text
+--------------------+--------------+------------+-----------------------------------+
| index_name         | stat_name    | stat_value | stat_description                  |
+--------------------+--------------+------------+-----------------------------------+
| PRIMARY            | n_diff_pfx01 |     498700 | order_id                          |
| PRIMARY            | n_leaf_pages |       1707 | Number of leaf pages in the index |
| PRIMARY            | size         |       1764 | Number of pages in the index      |
| ix_orders_customer | n_diff_pfx01 |      49938 | customer_id                       |
| ix_orders_customer | n_diff_pfx02 |     499653 | customer_id,order_id              |
| ix_orders_customer | n_leaf_pages |        539 | Number of leaf pages in the index |
| ix_orders_customer | size         |        673 | Number of pages in the index      |
+--------------------+--------------+------------+-----------------------------------+
```

`customer_id,order_id`: the primary key rides along in every secondary index. Consequences:

- A query that needs only secondary-key columns plus the primary key is answered from the secondary index alone ("Using index", a covering index), with no second lookup.
- A long primary key (a UUID string, a wide composite key) makes **every** secondary index bigger.
- Primary-key lookups and range scans are very fast (rows are physically in key order); random primary keys (UUIDv4) cause page splits and scattered inserts, whereas monotonically increasing keys append at the right edge.

| | PostgreSQL heap | InnoDB clustered index | SQLite rowid table |
|---|---|---|---|
| Row location | anywhere in the heap, addressed by `ctid` | in PK order in the PK B-tree leaves | in `rowid` order in a table B-tree |
| Secondary index points to | `ctid` (physical) | primary key value | `rowid` |
| Update of non-key column | new tuple version (HOT if possible) | in place, old version to undo log | in place |
| Physical order maintained | no | yes, by PK | yes, by rowid |

### 2.4 SQLite: everything is a B-tree

An SQLite database is one file of pages (4 kB default). Each ordinary table is a B-tree keyed by the 64-bit `rowid`; an `INTEGER PRIMARY KEY` column is an alias for the rowid. Each index is a separate B-tree whose entries end with the rowid. A `WITHOUT ROWID` table is instead clustered on its declared primary key, like InnoDB. You can see the difference in the plan ([section 18](#18-sqlite) has more):

SQLite 3.55:

```sql
CREATE TABLE kv (k TEXT PRIMARY KEY, v TEXT) WITHOUT ROWID;
EXPLAIN QUERY PLAN SELECT v FROM kv WHERE k = 'x';
CREATE TABLE kv2 (k TEXT PRIMARY KEY, v TEXT);
EXPLAIN QUERY PLAN SELECT v FROM kv2 WHERE k = 'x';
```

```text
QUERY PLAN
`--SEARCH kv USING PRIMARY KEY (k=?)
QUERY PLAN
`--SEARCH kv2 USING INDEX sqlite_autoindex_kv2_1 (k=?)
```

In `kv2` the text primary key is just a unique index (`sqlite_autoindex_kv2_1`) that leads to a rowid, then a second B-tree search finds the row; in the `WITHOUT ROWID` table the key search lands directly on the row.

---

## 3. What an index is: B-tree internals

An index is a separate, redundant data structure that maps key values to row locations, kept in sync by the database on every write. It trades write cost and disk space for faster reads. The default and by far most common kind is the **B-tree** (strictly a B+-tree, in PostgreSQL the Lehman-Yao variant with right-links for concurrency):

- **Leaf pages** hold `(key, row pointer)` entries in sorted order and are linked left-to-right (and right-to-left), so a range can be read by walking the leaves.
- **Internal pages** hold separator keys and downlinks; the root is one page.
- With 8 kB pages and small keys each internal page has hundreds of downlinks, so the tree is very shallow: millions of rows need 3 levels, billions need 4 or 5. A lookup reads one page per level plus the heap page.

`pageinspect` shows the shape of the 2-million-row primary key index:

```sql
SELECT magic, version, root, level, fastroot, fastlevel FROM bt_metap('big_orders_pkey');
SELECT blkno, type, live_items, avg_item_size, free_size, btpo_prev, btpo_next, btpo_level
FROM bt_page_stats('big_orders_pkey', (SELECT root FROM bt_metap('big_orders_pkey')));
SELECT itemoffset, ctid, data FROM bt_page_items('big_orders_pkey', 1) LIMIT 4;
SELECT pg_size_pretty(pg_relation_size('big_orders_pkey'));
```

```text
 magic  | version | root | level | fastroot | fastlevel 
--------+---------+------+-------+----------+-----------
 340322 |       4 |  412 |     2 |      412 |         2
(1 row)

 blkno | type | live_items | avg_item_size | free_size | btpo_prev | btpo_next | btpo_level 
-------+------+------------+---------------+-----------+-----------+-----------+------------
   412 | r    |         19 |            15 |      7776 |         0 |         0 |          2
(1 row)

 itemoffset | ctid  |          data           
------------+-------+-------------------------
          1 | (3,1) | 6f 01 00 00 00 00 00 00
          2 | (0,1) | 01 00 00 00 00 00 00 00
          3 | (0,2) | 02 00 00 00 00 00 00 00
          4 | (0,3) | 03 00 00 00 00 00 00 00
(4 rows)
```

The root (block 412) is at level 2, so finding any of 2 million orders by id touches 3 index pages and 1 heap page. Leaf page 1 starts with its "high key" (item 1, the value 0x16f = 367, the upper bound of the page), followed by entries `key 1 -> heap (0,1)`, `key 2 -> heap (0,2)`, and so on. The index is 43 MB: about a third of the table, for one `bigint` column.

What this structure implies:

- **Equality and ranges are cheap**: descend once, then read consecutive leaf entries.
- **Sorted output is free**: walking the leaves yields keys in order (forwards or backwards), which lets `ORDER BY ... LIMIT` stop early.
- **Every index costs writes**: an insert adds an entry to every index; a non-HOT update adds entries to every index; deletes leave dead entries until vacuum.
- **The heap visit is the expensive part.** Index entries are sorted; the heap rows they point to may be scattered. Fetching 10 rows is 10 random page reads at most; fetching 10% of a table through an index can be slower than reading the whole table sequentially. This is why the planner frequently, and correctly, ignores an index.
- PostgreSQL B-trees deduplicate equal keys (since version 13), so indexes on low-cardinality columns are smaller than they used to be.

---

## 4. Which predicates a B-tree can use

### 4.1 Equality, ranges, IN, IS NULL

Create an index on the scattered `customer_id` column and an index on `email`:

```sql
CREATE INDEX big_orders_customer_id_idx ON big_orders (customer_id);
CREATE INDEX big_customers_email_idx ON big_customers (email);
EXPLAIN SELECT * FROM big_orders WHERE customer_id = 4242;
EXPLAIN SELECT * FROM big_orders WHERE customer_id BETWEEN 4242 AND 4250;
EXPLAIN SELECT * FROM big_orders WHERE customer_id IN (1, 42, 4242);
EXPLAIN SELECT * FROM big_orders WHERE customer_id > 1000;
EXPLAIN SELECT * FROM big_customers WHERE email = 'user4242@example.com';
```

```text
                                        QUERY PLAN                                        
------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_orders  (cost=4.51..47.81 rows=11 width=52)
   Recheck Cond: (customer_id = 4242)
   ->  Bitmap Index Scan on big_orders_customer_id_idx  (cost=0.00..4.51 rows=11 width=0)
         Index Cond: (customer_id = 4242)
(4 rows)

                                        QUERY PLAN                                        
------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_orders  (cost=5.34..343.25 rows=89 width=52)
   Recheck Cond: ((customer_id >= 4242) AND (customer_id <= 4250))
   ->  Bitmap Index Scan on big_orders_customer_id_idx  (cost=0.00..5.32 rows=89 width=0)
         Index Cond: ((customer_id >= 4242) AND (customer_id <= 4250))
(4 rows)

                                        QUERY PLAN                                         
-------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_orders  (cost=13.54..141.61 rows=33 width=52)
   Recheck Cond: (customer_id = ANY ('{1,42,4242}'::integer[]))
   ->  Bitmap Index Scan on big_orders_customer_id_idx  (cost=0.00..13.53 rows=33 width=0)
         Index Cond: (customer_id = ANY ('{1,42,4242}'::integer[]))
(4 rows)

                             QUERY PLAN                              
---------------------------------------------------------------------
 Seq Scan on big_orders  (cost=0.00..41807.00 rows=1990128 width=52)
   Filter: (customer_id > 1000)
(2 rows)

                                          QUERY PLAN                                          
----------------------------------------------------------------------------------------------
 Index Scan using big_customers_email_idx on big_customers  (cost=0.42..8.44 rows=1 width=51)
   Index Cond: (email = 'user4242@example.com'::text)
(2 rows)
```

Read the plans like this:

- The unique `email` lookup is a plain **Index Scan**: descend the tree, fetch the one heap row.
- The `customer_id` lookups expect around 11 rows spread over 11 different heap pages, so the planner uses a **Bitmap Index Scan** (collect matching `ctid`s into a bitmap, sorted by page) followed by a **Bitmap Heap Scan** (read those pages in physical order, each once). That avoids revisiting pages and turns random I/O into ascending I/O. See [section 8](#8-combining-conditions-multicolumn-indexes-bitmap-scans-skip-scan).
- `IN (...)` becomes `= ANY(array)`, and a single index scan handles all values.
- `customer_id > 1000` matches 99.5% of the table. Using the index would mean nearly 2 million random heap visits, so the planner reads the table sequentially. **Selectivity decides**, not the mere existence of an index.

`IS NULL` and `IS NOT NULL` are indexable in PostgreSQL (B-trees store NULLs, sorted last by default). When the column is declared `NOT NULL`, PostgreSQL 19 does not even scan:

```sql
EXPLAIN SELECT * FROM big_orders WHERE customer_id IS NULL;
```

```text
                QUERY PLAN                
------------------------------------------
 Result  (cost=0.00..0.00 rows=0 width=0)
   Replaces: Scan on big_orders
   One-Time Filter: false
(3 rows)
```

### 4.2 LIKE prefixes and collations

A pattern with a fixed prefix (`'user4242%'`) is logically a range (`>= 'user4242' AND < 'user4243'`). But whether a B-tree on `text` can be used for it depends on the column's **collation**. This database uses `en_US.utf8`, whose sort order is not plain byte order, so the ordinary index cannot answer `LIKE`:

```sql
EXPLAIN SELECT * FROM big_customers WHERE email LIKE 'user4242%';
```

```text
                            QUERY PLAN                            
------------------------------------------------------------------
 Seq Scan on big_customers  (cost=0.00..4562.00 rows=20 width=51)
   Filter: (email ~~ 'user4242%'::text)
(2 rows)
```

An index built with the `text_pattern_ops` operator class compares strictly character by character and supports prefix matching (the `C` collation does too, and so does any database created with the `C` or `C.UTF-8`/builtin locale):

```sql
CREATE INDEX big_customers_email_pattern_idx ON big_customers (email text_pattern_ops);
EXPLAIN SELECT * FROM big_customers WHERE email LIKE 'user4242%';
EXPLAIN SELECT * FROM big_customers WHERE email > 'user9';
```

```text
                                              QUERY PLAN                                               
-------------------------------------------------------------------------------------------------------
 Index Scan using big_customers_email_pattern_idx on big_customers  (cost=0.42..8.44 rows=20 width=51)
   Index Cond: ((email ~>=~ 'user4242'::text) AND (email ~<~ 'user4243'::text))
   Filter: (email ~~ 'user4242%'::text)
(3 rows)

                                         QUERY PLAN                                         
--------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_customers  (cost=282.61..2470.72 rows=10089 width=51)
   Recheck Cond: (email > 'user9'::text)
   ->  Bitmap Index Scan on big_customers_email_idx  (cost=0.00..280.09 rows=10089 width=0)
         Index Cond: (email > 'user9'::text)
(4 rows)
```

The planner rewrote the `LIKE` into a range `~>=~ / ~<~` on the pattern index, then rechecks the original pattern as a filter. The ordinary range query `> 'user9'` still uses the collation-aware index, because `text_pattern_ops` indexes cannot serve `<`, `>` comparisons in the column's collation. If you need both, keep both indexes (as here), or use the `C` collation for columns like codes and emails that never need linguistic sorting.

What a B-tree cannot do:

```sql
EXPLAIN SELECT * FROM big_customers WHERE email LIKE '%4242@example.com';
EXPLAIN SELECT * FROM big_customers WHERE email ILIKE 'user4242%';
```

```text
                            QUERY PLAN                            
------------------------------------------------------------------
 Seq Scan on big_customers  (cost=0.00..4562.00 rows=20 width=51)
   Filter: (email ~~ '%4242@example.com'::text)
(2 rows)

                            QUERY PLAN                            
------------------------------------------------------------------
 Seq Scan on big_customers  (cost=0.00..4562.00 rows=20 width=51)
   Filter: (email ~~* 'user4242%'::text)
(2 rows)
```

A leading wildcard has no prefix to descend to; `ILIKE` is case-insensitive, which the case-sensitive sort order cannot express. Use a trigram GIN index ([section 5.3](#53-gin-inverted-indexes-for-multi-valued-data)) or an expression index on `lower(email)` ([section 6.3](#63-expression-indexes)).

### 4.3 Sort order: ORDER BY and LIMIT

Because leaves are sorted, an index on the `ORDER BY` column can return rows already in order, in either direction, and a `LIMIT` stops the scan after a few rows:

```sql
CREATE INDEX big_orders_ordered_at_idx ON big_orders (ordered_at);
EXPLAIN SELECT * FROM big_orders ORDER BY ordered_at DESC LIMIT 10;
EXPLAIN SELECT * FROM big_orders ORDER BY amount DESC LIMIT 10;
```

```text
                                                      QUERY PLAN                                                      
----------------------------------------------------------------------------------------------------------------------
 Limit  (cost=0.43..0.77 rows=10 width=52)
   ->  Index Scan Backward using big_orders_ordered_at_idx on big_orders  (cost=0.43..68754.43 rows=2000000 width=52)
(2 rows)

                                          QUERY PLAN                                           
-----------------------------------------------------------------------------------------------
 Limit  (cost=44148.38..44149.55 rows=10 width=52)
   ->  Gather Merge  (cost=44148.38..277081.23 rows=1999999 width=52)
         Workers Planned: 2
         ->  Sort  (cost=43148.36..45231.69 rows=833333 width=52)
               Sort Key: amount DESC
               ->  Parallel Seq Scan on big_orders  (cost=0.00..25140.33 rows=833333 width=52)
(6 rows)
```

The total cost of the backward index scan is 68,754 (the cost of reading everything), but the `Limit` node's cost is 0.77 because only the first 10 rows are pulled. Without an index on `amount`, every row must be read and sorted (here by three processes in parallel).

Direction rules for multicolumn sorts: an index on `(a, b)` serves `ORDER BY a, b` and `ORDER BY a DESC, b DESC` (backward scan) but not `ORDER BY a, b DESC`. For mixed directions create the index with matching directions, e.g. `(a, b DESC)`. `NULLS FIRST/LAST` must match too.

### 4.4 Multicolumn indexes and the column-order rule

A multicolumn B-tree is sorted by the first column, then by the second within equal first values, and so on, like a phone book sorted by (surname, first name). The rule that follows:

> An index on `(a, b, c)` is efficient for conditions that constrain a **leading prefix** of its columns: equality on `a`; equality on `a` and a range on `b`; equality on `a` and `b` and a range on `c`. Once a column is used with a range, later columns cannot narrow the scanned portion further (they can still be checked inside the index without visiting the heap).

The most common real-world shape is "equality filter, then sort": the latest orders of one customer.

```sql
CREATE INDEX big_orders_cust_date_idx ON big_orders (customer_id, ordered_at);
EXPLAIN SELECT order_id, ordered_at, amount FROM big_orders
WHERE customer_id = 4242 ORDER BY ordered_at DESC LIMIT 5;
EXPLAIN SELECT * FROM big_orders WHERE customer_id = 4242 AND ordered_at >= '2024-01-01';
```

```text
                                                 QUERY PLAN                                                  
-------------------------------------------------------------------------------------------------------------
 Limit  (cost=0.43..22.33 rows=5 width=22)
   ->  Index Scan Backward using big_orders_cust_date_idx on big_orders  (cost=0.43..48.62 rows=11 width=22)
         Index Cond: (customer_id = 4242)
(3 rows)

                                                 QUERY PLAN                                                  
-------------------------------------------------------------------------------------------------------------
 Index Scan using big_orders_cust_date_idx on big_orders  (cost=0.43..24.53 rows=5 width=52)
   Index Cond: ((customer_id = 4242) AND (ordered_at >= '2024-01-01 00:00:00+00'::timestamp with time zone))
(2 rows)
```

Both columns are used and no sort is needed: within `customer_id = 4242` the entries are already ordered by `ordered_at`.

Now the wrong way round. With the single-column `ordered_at` index temporarily dropped (inside a transaction that is rolled back), a condition on the second column only cannot use `(customer_id, ordered_at)` efficiently, because the matching entries are spread over the whole index, one small group per customer:

```sql
BEGIN;
DROP INDEX big_orders_ordered_at_idx;
EXPLAIN SELECT * FROM big_orders WHERE ordered_at >= '2025-10-01' AND ordered_at < '2025-10-02';
ROLLBACK;
```

```text
                                                                         QUERY PLAN                                                                         
------------------------------------------------------------------------------------------------------------------------------------------------------------
 Gather  (cost=1000.00..30442.10 rows=1351 width=52)
   Workers Planned: 2
   ->  Parallel Seq Scan on big_orders  (cost=0.00..29307.00 rows=563 width=52)
         Filter: ((ordered_at >= '2025-10-01 00:00:00+00'::timestamp with time zone) AND (ordered_at < '2025-10-02 00:00:00+00'::timestamp with time zone))
(4 rows)
```

(Since PostgreSQL 18 the planner can "skip scan" a non-leading column when the leading column has **few** distinct values; with 200,000 distinct customers it is not worth it. [Section 8.3](#83-b-tree-skip-scan-postgresql-18) shows the case where it is.)

Guidelines for choosing column order:

1. Columns compared with `=` (or `IN`) first, then the column used for a range or for `ORDER BY`.
2. Among equality columns, order matters less than people think for lookups; put first the column that other queries also filter on alone, so one index serves several queries.
3. Do not put a low-cardinality column first "for selectivity" if queries rarely filter on it.
4. An index on `(a, b)` makes a separate index on `(a)` redundant (see [section 9.4](#94-finding-unused-and-duplicate-indexes)); it does not replace an index on `(b)`.

---
## 5. PostgreSQL index types

PostgreSQL has six built-in index access methods. Each supports a fixed set of operators through **operator classes**; an index is usable only when the query's operator belongs to the index's operator class.

| Type | Structure | Operators it accelerates | Typical use |
|---|---|---|---|
| `btree` (default) | balanced sorted tree | `= < <= > >=`, `BETWEEN`, `IN`, `IS NULL`, prefix `LIKE` (with pattern ops or C collation), ordering | almost everything with a sort order |
| `hash` | hash buckets | `=` only | equality on long values; rarely better than B-tree |
| `gin` | inverted index: element -> list of rows | containment and overlap (`@>`, `<@`, `&&`, `?`), full-text `@@`, trigram `LIKE`/`ILIKE`/`~` | `jsonb`, arrays, `tsvector`, substring search |
| `gist` | balanced tree of bounding predicates (lossy) | overlap `&&`, containment, nearest-neighbour `<->`, geometric operators, ranges | ranges, geometry, PostGIS, exclusion constraints, KNN |
| `spgist` | space-partitioned trees (quadtree, k-d tree, radix tree) | similar to GiST for non-overlapping partitions; `^@` prefix, `<<` inet containment, KNN on points | points, IP networks, text prefixes |
| `brin` | min/max (or bloom, multi-minmax) summary per block range | `< <= = >= >` on naturally ordered data | huge append-only tables ordered by time or id |

The list is extensible: `CREATE EXTENSION btree_gist`, `pg_trgm`, `bloom` and PostGIS add operator classes or methods.

### 5.1 B-tree

Covered in the previous two sections. Use it unless one of the others fits better.

### 5.2 Hash

```sql
CREATE INDEX big_customers_email_hash ON big_customers USING hash (email);
SELECT indexrelid::regclass AS index, pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_index WHERE indrelid = 'big_customers'::regclass ORDER BY 1;
EXPLAIN SELECT * FROM big_customers WHERE email = 'user4242@example.com';
EXPLAIN SELECT * FROM big_customers WHERE email > 'user99998';
```

```text
              index              |  size   
---------------------------------+---------
 big_customers_pkey              | 4408 kB
 big_customers_email_idx         | 7960 kB
 big_customers_email_pattern_idx | 7960 kB
 big_customers_email_hash        | 6568 kB
(4 rows)

                                          QUERY PLAN                                           
-----------------------------------------------------------------------------------------------
 Index Scan using big_customers_email_hash on big_customers  (cost=0.00..8.02 rows=1 width=51)
   Index Cond: (email = 'user4242@example.com'::text)
(2 rows)

                                        QUERY PLAN                                        
------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_customers  (cost=49.95..2140.26 rows=1746 width=51)
   Recheck Cond: (email > 'user99998'::text)
   ->  Bitmap Index Scan on big_customers_email_idx  (cost=0.00..49.52 rows=1746 width=0)
         Index Cond: (email > 'user99998'::text)
(4 rows)
```

The hash index stores a 4-byte hash code per entry, whatever the key length, so it wins on size for long keys (URLs, long strings). It answers only `=`: the range query falls back to the B-tree. It cannot be unique, cannot cover multiple columns, and cannot provide ordering. Hash indexes have been WAL-logged and crash-safe since PostgreSQL 10; before that they were best avoided. In practice a B-tree is nearly always good enough. The demo index is dropped again:

```sql
DROP INDEX big_customers_email_hash;
```

### 5.3 GIN: inverted indexes for multi-valued data

A GIN (Generalized Inverted Index) stores each **element** of a composite value (an array element, a `jsonb` key/value path, a lexeme, a trigram) once, with a compressed list of the rows containing it. That makes "which rows contain X" fast, at the price of slower updates (GIN batches them in a "pending list", controlled by the `fastupdate` storage parameter).

A catalog table with array tags and `jsonb` attributes:

```sql
-- file: g10-catalog.sql
CREATE TABLE catalog (
    item_id    integer PRIMARY KEY,
    title      text   NOT NULL,
    tags       text[] NOT NULL,
    attributes jsonb  NOT NULL
);
INSERT INTO catalog
SELECT g,
       (ARRAY['Wireless','Compact','Pro','Ultra','Classic','Eco'])[1 + g % 6] || ' ' ||
       (ARRAY['Mouse','Keyboard','Speaker','Lamp','Kettle','Monitor','Headset'])[1 + g % 7] || ' ' || g,
       ARRAY[(ARRAY['sale','new','refurbished','bestseller','eco'])[1 + g % 5]] ||
         CASE WHEN g % 13 = 0 THEN ARRAY['clearance'] ELSE '{}' END,
       jsonb_build_object('brand', (ARRAY['Nimbus','Orbit','Keyz','Sonora','Lumo'])[1 + g % 5],
                          'color', (ARRAY['black','white','red','silver'])[1 + g % 4],
                          'wireless', g % 3 = 0)
FROM generate_series(1, 300000) g;
VACUUM ANALYZE catalog;
SELECT * FROM catalog LIMIT 3;
```

```text
 item_id |       title        |     tags      |                        attributes                        
---------+--------------------+---------------+----------------------------------------------------------
       1 | Compact Keyboard 1 | {new}         | {"brand": "Orbit", "color": "white", "wireless": false}
       2 | Pro Speaker 2      | {refurbished} | {"brand": "Keyz", "color": "red", "wireless": false}
       3 | Ultra Lamp 3       | {bestseller}  | {"brand": "Sonora", "color": "silver", "wireless": true}
(3 rows)
```

```sql
CREATE INDEX catalog_tags_gin ON catalog USING gin (tags);
CREATE INDEX catalog_attr_gin ON catalog USING gin (attributes jsonb_path_ops);
EXPLAIN ANALYZE SELECT count(*) FROM catalog WHERE tags @> ARRAY['clearance'];
EXPLAIN ANALYZE SELECT count(*) FROM catalog WHERE attributes @> '{"brand":"Keyz","color":"red"}';
```

```text
                                                                 QUERY PLAN                                                                 
--------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=5937.91..5937.92 rows=1 width=8) (actual time=10.166..10.167 rows=1.00 loops=1)
   Buffers: shared hit=5424
   ->  Bitmap Heap Scan on catalog  (cost=168.86..5879.23 rows=23470 width=0) (actual time=3.644..9.388 rows=23076.00 loops=1)
         Recheck Cond: (tags @> '{clearance}'::text[])
         Heap Blocks: exact=5417
         Buffers: shared hit=5424
         ->  Bitmap Index Scan on catalog_tags_gin  (cost=0.00..162.99 rows=23470 width=0) (actual time=2.770..2.771 rows=23076.00 loops=1)
               Index Cond: (tags @> '{clearance}'::text[])
               Index Searches: 1
               Buffers: shared hit=7
 Planning:
   Buffers: shared hit=39
 Planning Time: 0.365 ms
 Execution Time: 10.253 ms
(14 rows)

                                                                 QUERY PLAN                                                                 
--------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=5828.29..5828.30 rows=1 width=8) (actual time=17.756..17.757 rows=1.00 loops=1)
   Buffers: shared hit=5449
   ->  Bitmap Heap Scan on catalog  (cost=192.59..5791.84 rows=14580 width=0) (actual time=8.366..17.227 rows=15000.00 loops=1)
         Recheck Cond: (attributes @> '{"brand": "Keyz", "color": "red"}'::jsonb)
         Heap Blocks: exact=5417
         Buffers: shared hit=5449
         ->  Bitmap Index Scan on catalog_attr_gin  (cost=0.00..188.94 rows=14580 width=0) (actual time=7.484..7.485 rows=15000.00 loops=1)
               Index Cond: (attributes @> '{"brand": "Keyz", "color": "red"}'::jsonb)
               Index Searches: 1
               Buffers: shared hit=32
 Planning:
   Buffers: shared hit=7
 Planning Time: 0.111 ms
 Execution Time: 17.843 ms
(14 rows)
```

GIN scans are always bitmap scans (GIN has no row order to return). The default `jsonb_ops` class supports `@>`, `?`, `?|`, `?&` and jsonpath `@?`/`@@`; `jsonb_path_ops` supports only `@>` and jsonpath, but is smaller and faster for containment. Note what a GIN index on the whole document does **not** accelerate:

```sql
EXPLAIN SELECT count(*) FROM catalog WHERE attributes ->> 'brand' = 'Keyz';
```

```text
                                      QUERY PLAN                                       
---------------------------------------------------------------------------------------
 Finalize Aggregate  (cost=8293.78..8293.79 rows=1 width=8)
   ->  Gather  (cost=8293.56..8293.77 rows=2 width=8)
         Workers Planned: 2
         ->  Partial Aggregate  (cost=7293.56..7293.57 rows=1 width=8)
               ->  Parallel Seq Scan on catalog  (cost=0.00..7292.00 rows=625 width=0)
                     Filter: ((attributes ->> 'brand'::text) = 'Keyz'::text)
(6 rows)
```

`->>` followed by `=` is not a GIN operator. Either rewrite as containment (`attributes @> '{"brand":"Keyz"}'`) or create a B-tree expression index on `(attributes ->> 'brand')`. The estimate is also wrong: `rows=625` per worker, about 1,500 in total, is 0.5% of the table, a hard-coded default selectivity for "expression = constant" when the expression has no statistics; the condition really matches 20% of the rows. An expression index would also give the planner statistics on the expression ([section 6.3](#63-expression-indexes)).

**Trigram indexes** (`pg_trgm`) break text into three-character sequences and index those with GIN (or GiST), which makes `LIKE '%...%'`, `ILIKE` and regular expressions indexable:

```sql
CREATE EXTENSION pg_trgm;
EXPLAIN (ANALYZE, BUFFERS OFF) SELECT count(*) FROM catalog WHERE title ILIKE '%keyboard 4242%';
CREATE INDEX catalog_title_trgm ON catalog USING gin (title gin_trgm_ops);
EXPLAIN (ANALYZE, BUFFERS OFF) SELECT count(*) FROM catalog WHERE title ILIKE '%keyboard 4242%';
SELECT show_trgm('Keyboard');
```

```text
                                                              QUERY PLAN                                                              
--------------------------------------------------------------------------------------------------------------------------------------
 Finalize Aggregate  (cost=7979.74..7979.76 rows=1 width=8) (actual time=110.123..114.936 rows=1.00 loops=1)
   ->  Gather  (cost=7979.53..7979.74 rows=2 width=8) (actual time=109.925..114.928 rows=3.00 loops=1)
         Workers Planned: 2
         Workers Launched: 2
         ->  Partial Aggregate  (cost=6979.53..6979.54 rows=1 width=8) (actual time=106.235..106.235 rows=1.00 loops=3)
               ->  Parallel Seq Scan on catalog  (cost=0.00..6979.50 rows=12 width=0) (actual time=75.477..106.230 rows=0.67 loops=3)
                     Filter: (title ~~* '%keyboard 4242%'::text)
                     Rows Removed by Filter: 99999
 Planning Time: 0.725 ms
 Execution Time: 115.075 ms
(10 rows)

                                                              QUERY PLAN                                                               
---------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=246.54..246.55 rows=1 width=8) (actual time=4.289..4.290 rows=1.00 loops=1)
   ->  Bitmap Heap Scan on catalog  (cost=132.79..246.47 rows=30 width=0) (actual time=4.283..4.285 rows=2.00 loops=1)
         Recheck Cond: (title ~~* '%keyboard 4242%'::text)
         Heap Blocks: exact=1
         ->  Bitmap Index Scan on catalog_title_trgm  (cost=0.00..132.78 rows=30 width=0) (actual time=4.262..4.263 rows=2.00 loops=1)
               Index Cond: (title ~~* '%keyboard 4242%'::text)
               Index Searches: 1
 Planning Time: 0.365 ms
 Execution Time: 4.347 ms
(9 rows)

                  show_trgm                  
---------------------------------------------
 {"  k"," ke",ard,boa,eyb,key,oar,"rd ",ybo}
(1 row)
```

115 ms down to 4 ms. Trigram indexes are large and work poorly for search strings shorter than three characters. For word-based search use full-text search (`tsvector` + GIN), covered in [guide 08](08-json-arrays-full-text-and-special-types.md).

### 5.4 GiST: ranges, geometry, exclusion constraints, nearest neighbour

GiST (Generalized Search Tree) is a framework for balanced trees whose internal entries are "predicates" that cover their children, such as bounding boxes or enclosing ranges. It suits data that overlaps and has no total order. Two signature uses are **exclusion constraints** and **nearest-neighbour** search.

A room-booking table that forbids overlapping bookings of the same room (the `btree_gist` extension lets a GiST index include the plain integer `room_id` with `=`):

```sql
CREATE EXTENSION btree_gist;
CREATE TABLE room_bookings (
    booking_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    room_id    integer   NOT NULL,
    during     tstzrange NOT NULL,
    EXCLUDE USING gist (room_id WITH =, during WITH &&)
);
INSERT INTO room_bookings (room_id, during)
SELECT r, tstzrange(timestamptz '2026-01-01' + d * interval '1 day',
                    timestamptz '2026-01-01' + d * interval '1 day' + interval '20 hours')
FROM generate_series(1, 200) r, generate_series(0, 999) d;
ANALYZE room_bookings;
INSERT INTO room_bookings (room_id, during) VALUES (7, '[2026-03-01 10:00, 2026-03-01 12:00)');
EXPLAIN ANALYZE SELECT * FROM room_bookings
WHERE room_id = 7 AND during && tstzrange('2026-03-01', '2026-03-04');
```

```text
ERROR:  conflicting key value violates exclusion constraint "room_bookings_room_id_during_excl"
DETAIL:  Key (room_id, during)=(7, ["2026-03-01 10:00:00+00","2026-03-01 12:00:00+00")) conflicts with existing key (room_id, during)=(7, ["2026-03-01 00:00:00+00","2026-03-01 20:00:00+00")).
                                                                 QUERY PLAN                                                                  
---------------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on room_bookings  (cost=4.32..19.76 rows=4 width=30) (actual time=0.046..0.048 rows=3.00 loops=1)
   Recheck Cond: ((room_id = 7) AND (during && '["2026-03-01 00:00:00+00","2026-03-04 00:00:00+00")'::tstzrange))
   Heap Blocks: exact=2
   Buffers: shared hit=5
   ->  Bitmap Index Scan on room_bookings_room_id_during_excl  (cost=0.00..4.32 rows=4 width=0) (actual time=0.039..0.040 rows=4.00 loops=1)
         Index Cond: ((room_id = 7) AND (during && '["2026-03-01 00:00:00+00","2026-03-04 00:00:00+00")'::tstzrange))
         Index Searches: 1
         Buffers: shared hit=3
 Planning:
   Buffers: shared hit=19
 Planning Time: 0.226 ms
 Execution Time: 0.069 ms
(12 rows)
```

The constraint is enforced by the GiST index, and the same index answers overlap queries. A B-tree on `(room_id, lower(during))` could not express "overlaps".

Nearest-neighbour ("KNN") search orders by a distance operator and stops after `LIMIT` rows, without computing the distance to every row. Both GiST and SP-GiST support it for points:

```sql
-- file: g10-stores.sql
SELECT setseed(0.1);
CREATE TABLE stores (store_id integer PRIMARY KEY, loc point NOT NULL, ip inet NOT NULL);
INSERT INTO stores
SELECT g, point(random() * 1000, random() * 1000),
       ('10.' || (g / 65536) % 256 || '.' || (g / 256) % 256 || '.' || g % 256)::inet
FROM generate_series(1, 500000) g;
CREATE INDEX stores_loc_gist ON stores USING gist (loc);
CREATE INDEX stores_loc_spgist ON stores USING spgist (loc);
CREATE INDEX stores_ip_spgist ON stores USING spgist (ip inet_ops);
VACUUM ANALYZE stores;
SELECT indexrelid::regclass AS index, pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_index WHERE indrelid = 'stores'::regclass ORDER BY 1;
EXPLAIN ANALYZE SELECT store_id, loc, loc <-> point '(500,500)' AS dist
FROM stores ORDER BY loc <-> point '(500,500)' LIMIT 3;
```

```text
       index       | size  
-------------------+-------
 stores_pkey       | 11 MB
 stores_loc_gist   | 32 MB
 stores_loc_spgist | 22 MB
 stores_ip_spgist  | 15 MB
(4 rows)

                                                                 QUERY PLAN                                                                  
---------------------------------------------------------------------------------------------------------------------------------------------
 Limit  (cost=0.29..0.50 rows=3 width=28) (actual time=0.037..0.040 rows=3.00 loops=1)
   Buffers: shared hit=8
   ->  Index Scan using stores_loc_spgist on stores  (cost=0.29..36168.29 rows=500000 width=28) (actual time=0.036..0.039 rows=3.00 loops=1)
         Order By: (loc <-> '(500,500)'::point)
         Index Searches: 1
         Buffers: shared hit=8
 Planning:
   Buffers: shared hit=36 read=2
 Planning Time: 0.280 ms
 Execution Time: 0.080 ms
(10 rows)
```

The three nearest of 500,000 points were found by reading 8 pages. With both indexes present the planner preferred the smaller SP-GiST one; with only the GiST index the plan has the same shape. For real geographic data use PostGIS, which builds on GiST.

### 5.5 SP-GiST: partitioned search spaces

SP-GiST (space-partitioned GiST) supports trees whose nodes split the space into non-overlapping parts: quadtrees and k-d trees for points, radix trees for text and IP addresses. It does well when data partitions cleanly and is often smaller than GiST, as the sizes above show. Network containment on the `inet` column:

```sql
EXPLAIN (COSTS OFF) SELECT count(*) FROM stores WHERE ip << inet '10.1.2.0/24';
```

```text
                       QUERY PLAN                       
--------------------------------------------------------
 Aggregate
   ->  Index Only Scan using stores_ip_spgist on stores
         Index Cond: (ip << '10.1.2.0/24'::inet)
(3 rows)
```

On `text`, SP-GiST supports the prefix operator `^@` (`starts_with`) independently of collation.

### 5.6 BRIN: tiny indexes for naturally ordered data

A BRIN (Block Range INdex) stores, for each range of table blocks (128 pages by default, `pages_per_range`), a summary such as the minimum and maximum value. A query skips every block range whose summary cannot match. It only works when the column's values are correlated with physical position: timestamps in an append-only log, increasing ids. `pg_stats.correlation` measures exactly that:

```sql
CREATE INDEX big_orders_ordered_at_brin ON big_orders USING brin (ordered_at);
SELECT indexrelid::regclass AS index, pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_index WHERE indexrelid IN ('big_orders_ordered_at_idx'::regclass, 'big_orders_ordered_at_brin'::regclass);
SELECT attname, correlation FROM pg_stats
WHERE tablename='big_orders' AND attname IN ('ordered_at','customer_id','amount');
```

```text
           index            | size  
----------------------------+-------
 big_orders_ordered_at_idx  | 43 MB
 big_orders_ordered_at_brin | 24 kB
(2 rows)

   attname   |  correlation  
-------------+---------------
 customer_id | -0.0028061124
 ordered_at  |             1
 amount      |  0.0025943844
(3 rows)
```

24 kB instead of 43 MB. One day of orders, first with only the BRIN available (the B-trees on `ordered_at` dropped inside a rolled-back transaction), then with the B-tree:

```sql
BEGIN;
DROP INDEX big_orders_ordered_at_idx, big_orders_cust_date_idx;
EXPLAIN ANALYZE SELECT count(*), sum(amount) FROM big_orders
WHERE ordered_at >= '2025-10-01' AND ordered_at < '2025-10-02';
ROLLBACK;
EXPLAIN ANALYZE SELECT count(*), sum(amount) FROM big_orders
WHERE ordered_at >= '2025-10-01' AND ordered_at < '2025-10-02';
```

```text
                                                                              QUERY PLAN                                                                              
----------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=17324.03..17324.04 rows=1 width=40) (actual time=2.158..2.158 rows=1.00 loops=1)
   Buffers: shared hit=26 read=107
   ->  Bitmap Heap Scan on big_orders  (cost=12.37..17317.27 rows=1351 width=6) (actual time=1.085..1.985 rows=1440.00 loops=1)
         Recheck Cond: ((ordered_at >= '2025-10-01 00:00:00+00'::timestamp with time zone) AND (ordered_at < '2025-10-02 00:00:00+00'::timestamp with time zone))
         Rows Removed by Index Recheck: 13792
         Heap Blocks: lossy=128
         Buffers: shared hit=26 read=107
         ->  Bitmap Index Scan on big_orders_ordered_at_brin  (cost=0.00..12.03 rows=15152 width=0) (actual time=0.065..0.065 rows=1280.00 loops=1)
               Index Cond: ((ordered_at >= '2025-10-01 00:00:00+00'::timestamp with time zone) AND (ordered_at < '2025-10-02 00:00:00+00'::timestamp with time zone))
               Index Searches: 1
               Buffers: shared hit=5
 Planning:
   Buffers: shared hit=74 read=6 dirtied=1
 Planning Time: 0.622 ms
 Execution Time: 2.196 ms
(15 rows)

                                                                           QUERY PLAN                                                                           
----------------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=65.20..65.22 rows=1 width=40) (actual time=0.409..0.409 rows=1.00 loops=1)
   Buffers: shared hit=14 read=6
   ->  Index Scan using big_orders_ordered_at_idx on big_orders  (cost=0.43..58.45 rows=1351 width=6) (actual time=0.037..0.225 rows=1440.00 loops=1)
         Index Cond: ((ordered_at >= '2025-10-01 00:00:00+00'::timestamp with time zone) AND (ordered_at < '2025-10-02 00:00:00+00'::timestamp with time zone))
         Index Searches: 1
         Buffers: shared hit=14 read=6
 Planning:
   Buffers: shared hit=47 read=5
 Planning Time: 0.459 ms
 Execution Time: 0.432 ms
(10 rows)
```

The BRIN scan is **lossy**: it returns whole block ranges (`Heap Blocks: lossy=128`, one range of 128 pages), and every row in them is rechecked (`Rows Removed by Index Recheck: 13792`). It read 133 pages to find 1,440 rows; the B-tree read 20. But it is 1,800 times smaller and almost free to maintain. BRIN is the right choice for very large, append-mostly tables queried by wide-ish ranges where a B-tree would be gigabytes. It is useless on a column such as `customer_id` (correlation near 0): every block range would contain every value. New rows are summarised by autovacuum or `brin_summarize_new_values()`; the `autosummarize` storage parameter does it as data arrives. The `minmax_multi_ops` and `bloom_ops` operator classes handle data that is only roughly ordered or equality lookups.

The BRIN index is dropped again so that it does not compete in later examples:

```sql
DROP INDEX big_orders_ordered_at_brin;
```

### 5.7 Choosing an index type

| Question you ask the data | Index |
|---|---|
| `col = v`, `col < v`, `ORDER BY col LIMIT n`, prefix `LIKE 'abc%'` | B-tree (pattern ops / C collation for `LIKE`) |
| `jsonb @> '{...}'`, `array @> ARRAY[...]`, `tsvector @@ query` | GIN |
| `text LIKE '%abc%'`, `ILIKE`, regex | GIN with `gin_trgm_ops` |
| ranges overlap / contain, no two rows may overlap | GiST (exclusion constraint) |
| nearest N points, geometry | GiST or SP-GiST (PostGIS: GiST) |
| IP address within network, text prefix | SP-GiST (or GiST `inet_ops`) |
| time range on a billion-row append-only table | BRIN |
| equality only on very long values | hash (or B-tree on `md5(col)` expression) |

---

## 6. Unique, partial, expression and covering indexes

### 6.1 Unique indexes

`PRIMARY KEY` and `UNIQUE` constraints are implemented by unique B-tree indexes; you can also create unique indexes directly (needed for unique partial or expression indexes). In standard SQL and in PostgreSQL by default, NULLs are distinct from each other, so a unique index allows several rows with NULL in a key column. PostgreSQL 15 added `NULLS NOT DISTINCT`:

```sql
CREATE TABLE u_demo (a int, b int);
CREATE UNIQUE INDEX u_demo_default ON u_demo (a, b);
INSERT INTO u_demo VALUES (1, NULL), (1, NULL);
SELECT count(*) FROM u_demo;
TRUNCATE u_demo; DROP INDEX u_demo_default;
CREATE UNIQUE INDEX u_demo_nnd ON u_demo (a, b) NULLS NOT DISTINCT;
INSERT INTO u_demo VALUES (1, NULL), (1, NULL);
```

```text
INSERT 0 2
 count 
-------
     2
(1 row)

TRUNCATE TABLE
DROP INDEX
CREATE INDEX
ERROR:  duplicate key value violates unique constraint "u_demo_nnd"
DETAIL:  Key (a, b)=(1, null) already exists.
```

A unique index also tells the planner that at most one row matches an equality on all its columns, which improves estimates and enables join optimisations (such as removing a useless `LEFT JOIN`). Constraint semantics are covered in [guide 02](02-data-types-tables-and-constraints.md).

### 6.2 Partial indexes

A partial index covers only the rows satisfying a `WHERE` clause. It is smaller, cheaper to maintain, and perfect for "hot" subsets such as unprocessed rows:

```sql
SELECT status, count(*) FROM big_orders GROUP BY status ORDER BY 2;
CREATE INDEX big_orders_pending_idx ON big_orders (ordered_at) WHERE status = 'pending';
SELECT pg_size_pretty(pg_relation_size('big_orders_pending_idx'));
EXPLAIN SELECT order_id, ordered_at FROM big_orders WHERE status = 'pending' AND ordered_at < '2022-02-01';
EXPLAIN SELECT order_id, ordered_at FROM big_orders WHERE status = 'cancelled' AND ordered_at < '2022-02-01';
```

```text
  status   |  count  
-----------+---------
 pending   |   20043
 cancelled |   59641
 delivered | 1920316
(3 rows)

 pg_size_pretty 
----------------
 456 kB
(1 row)

                                         QUERY PLAN                                          
---------------------------------------------------------------------------------------------
 Index Scan using big_orders_pending_idx on big_orders  (cost=0.29..23.23 rows=454 width=16)
   Index Cond: (ordered_at < '2022-02-01 00:00:00+00'::timestamp with time zone)
(2 rows)

                                            QUERY PLAN                                             
---------------------------------------------------------------------------------------------------
 Index Scan using big_orders_ordered_at_idx on big_orders  (cost=0.43..1811.31 rows=1336 width=16)
   Index Cond: (ordered_at < '2022-02-01 00:00:00+00'::timestamp with time zone)
   Filter: (status = 'cancelled'::text)
(3 rows)
```

456 kB instead of 43 MB for a full index on `ordered_at`. The planner uses a partial index only when it can **prove** from the query's `WHERE` clause that the index predicate holds. Here `status = 'pending'` matches the predicate literally. With a parameter (`status = $1`) in a generic prepared plan the proof fails, and so does a differently written but equivalent condition in many cases; keep the query text simple and identical to the predicate.

A **partial unique index** enforces uniqueness on a subset, e.g. "at most one active coupon per customer":

```sql
CREATE TABLE coupons (code text NOT NULL, customer_id int NOT NULL, active boolean NOT NULL);
CREATE UNIQUE INDEX one_active_coupon_per_customer ON coupons (customer_id) WHERE active;
INSERT INTO coupons VALUES ('A1', 1, false), ('A2', 1, false), ('A3', 1, true);
INSERT INTO coupons VALUES ('A4', 1, true);
```

```text
INSERT 0 3
ERROR:  duplicate key value violates unique constraint "one_active_coupon_per_customer"
DETAIL:  Key (customer_id)=(1) already exists.
```

MySQL has no partial indexes; SQLite and SQL Server ("filtered indexes") do.

### 6.3 Expression indexes

An index can be built on an expression instead of a column. The query must use the **same expression** for the index to apply:

```sql
EXPLAIN SELECT * FROM big_customers WHERE lower(email) = 'user4242@example.com';
CREATE INDEX big_customers_lower_email_idx ON big_customers (lower(email));
EXPLAIN SELECT * FROM big_customers WHERE lower(email) = 'user4242@example.com';
EXPLAIN SELECT * FROM big_customers WHERE upper(email) = 'USER4242@EXAMPLE.COM';
```

```text
                                    QUERY PLAN                                    
----------------------------------------------------------------------------------
 Gather  (cost=1000.00..4926.71 rows=1000 width=51)
   Workers Planned: 1
   ->  Parallel Seq Scan on big_customers  (cost=0.00..3826.71 rows=588 width=51)
         Filter: (lower(email) = 'user4242@example.com'::text)
(4 rows)

                                           QUERY PLAN                                           
------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_customers  (cost=28.17..1754.23 rows=1000 width=51)
   Recheck Cond: (lower(email) = 'user4242@example.com'::text)
   ->  Bitmap Index Scan on big_customers_lower_email_idx  (cost=0.00..27.92 rows=1000 width=0)
         Index Cond: (lower(email) = 'user4242@example.com'::text)
(4 rows)

                                    QUERY PLAN                                    
----------------------------------------------------------------------------------
 Gather  (cost=1000.00..4926.71 rows=1000 width=51)
   Workers Planned: 1
   ->  Parallel Seq Scan on big_customers  (cost=0.00..3826.71 rows=588 width=51)
         Filter: (upper(email) = 'USER4242@EXAMPLE.COM'::text)
(4 rows)
```

Notice `rows=1000` even after the index exists: the planner knows nothing about the distribution of `lower(email)` and uses the default 0.5% selectivity for "expression = constant". `ANALYZE` collects statistics for indexed expressions (stored in `pg_stats` under the index name), and the estimate becomes exact:

```sql
ANALYZE big_customers;
EXPLAIN SELECT * FROM big_customers WHERE lower(email) = 'user4242@example.com';
SELECT tablename, attname, n_distinct FROM pg_stats WHERE tablename = 'big_customers_lower_email_idx';
```

```text
                                             QUERY PLAN                                             
----------------------------------------------------------------------------------------------------
 Index Scan using big_customers_lower_email_idx on big_customers  (cost=0.42..8.44 rows=1 width=51)
   Index Cond: (lower(email) = 'user4242@example.com'::text)
(2 rows)

           tablename           | attname | n_distinct 
-------------------------------+---------+------------
 big_customers_lower_email_idx | lower   |         -1
(1 row)
```

(`n_distinct = -1` means "every value is distinct"; negative values are fractions of the row count.) Expression indexes therefore improve estimates even when they are not used for access; that is also the reason to run `ANALYZE` after creating one.

Expressions must be `IMMUTABLE`: the same input must always produce the same output. Casting a `timestamptz` to `date` depends on the `TimeZone` setting, so it is refused:

```sql
CREATE INDEX ON big_orders ((ordered_at::date));
CREATE INDEX ON big_orders (date_trunc('day', ordered_at));
CREATE INDEX ON big_orders ((date_trunc('day', ordered_at AT TIME ZONE 'UTC')));
EXPLAIN SELECT count(*) FROM big_orders
WHERE date_trunc('day', ordered_at AT TIME ZONE 'UTC') = '2025-10-01';
DROP INDEX big_orders_date_trunc_idx;
```

```text
ERROR:  functions in index expression must be marked IMMUTABLE
LINE 1: CREATE INDEX ON big_orders ((ordered_at::date));
                                    ^
ERROR:  functions in index expression must be marked IMMUTABLE
LINE 1: CREATE INDEX ON big_orders (date_trunc('day', ordered_at));
                                    ^
CREATE INDEX
                                                                   QUERY PLAN                                                                    
-------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=15486.04..15486.05 rows=1 width=8)
   ->  Bitmap Heap Scan on big_orders  (cost=113.93..15461.04 rows=10000 width=0)
         Recheck Cond: (date_trunc('day'::text, (ordered_at AT TIME ZONE 'UTC'::text)) = '2025-10-01 00:00:00'::timestamp without time zone)
         ->  Bitmap Index Scan on big_orders_date_trunc_idx  (cost=0.00..111.43 rows=10000 width=0)
               Index Cond: (date_trunc('day'::text, (ordered_at AT TIME ZONE 'UTC'::text)) = '2025-10-01 00:00:00'::timestamp without time zone)
(5 rows)

DROP INDEX
```

Fixing the time zone makes the expression immutable. Usually, though, the better answer is no expression index at all: write the predicate as a range on the raw column (`ordered_at >= '2025-10-01' AND ordered_at < '2025-10-02'`), which the existing B-tree serves ([section 13](#13-sargable-predicates-and-common-causes-of-bad-plans)). Do not mark your own function `IMMUTABLE` when it is not; the index will silently return wrong results when the function's output changes.

### 6.4 Covering indexes and INCLUDE

An index **covers** a query when every column the query needs is in the index, so the heap need not be visited (an index-only scan, next section). Key columns determine the sort order and can be searched; `INCLUDE` columns are stored only in the leaf entries as payload. Payload columns cannot be searched, but they can be returned, they do not affect uniqueness, and they keep the upper levels of the tree small.

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT customer_id, ordered_at FROM big_orders WHERE customer_id BETWEEN 1000 AND 1100;
EXPLAIN (ANALYZE, BUFFERS) SELECT customer_id, ordered_at, amount FROM big_orders WHERE customer_id BETWEEN 1000 AND 1100;
```

```text
                                                                     QUERY PLAN                                                                     
----------------------------------------------------------------------------------------------------------------------------------------------------
 Index Only Scan using big_orders_cust_date_idx on big_orders  (cost=0.43..36.39 rows=998 width=12) (actual time=0.027..0.137 rows=1049.00 loops=1)
   Index Cond: ((customer_id >= 1000) AND (customer_id <= 1100))
   Heap Fetches: 0
   Index Searches: 1
   Buffers: shared hit=3 read=5
 Planning:
   Buffers: shared hit=24 read=3
 Planning Time: 0.329 ms
 Execution Time: 0.178 ms
(9 rows)

                                                                 QUERY PLAN                                                                 
--------------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_orders  (cost=18.66..3214.54 rows=998 width=18) (actual time=0.536..4.797 rows=1049.00 loops=1)
   Recheck Cond: ((customer_id >= 1000) AND (customer_id <= 1100))
   Heap Blocks: exact=1016
   Buffers: shared hit=44 read=976
   ->  Bitmap Index Scan on big_orders_customer_id_idx  (cost=0.00..18.41 rows=998 width=0) (actual time=0.243..0.243 rows=1049.00 loops=1)
         Index Cond: ((customer_id >= 1000) AND (customer_id <= 1100))
         Index Searches: 1
         Buffers: shared read=4
 Planning:
   Buffers: shared hit=11
 Planning Time: 0.160 ms
 Execution Time: 4.945 ms
(12 rows)
```

Adding one column (`amount`) to the select list changed the cost from 8 buffers to 1,020: 1,049 rows of scattered customers live on 1,016 different heap pages. Including `amount` as payload restores the index-only scan:

```sql
CREATE INDEX big_orders_cust_date_incl_idx ON big_orders (customer_id, ordered_at) INCLUDE (amount);
EXPLAIN (ANALYZE, BUFFERS) SELECT customer_id, ordered_at, amount FROM big_orders WHERE customer_id BETWEEN 1000 AND 1100;
```

```text
                                                                       QUERY PLAN                                                                        
---------------------------------------------------------------------------------------------------------------------------------------------------------
 Index Only Scan using big_orders_cust_date_incl_idx on big_orders  (cost=0.43..40.39 rows=998 width=18) (actual time=0.033..0.157 rows=1049.00 loops=1)
   Index Cond: ((customer_id >= 1000) AND (customer_id <= 1100))
   Heap Fetches: 0
   Index Searches: 1
   Buffers: shared hit=3 read=6
 Planning:
   Buffers: shared hit=26 read=4
 Planning Time: 0.376 ms
 Execution Time: 0.203 ms
(9 rows)
```

Typical uses of `INCLUDE`: a `UNIQUE (email) INCLUDE (name)` index that both enforces uniqueness on `email` alone and answers "name by email" lookups; or a foreign-key index that also carries the one or two columns the hot query reads. Do not include wide columns: every included byte is duplicated in the index and written on every update. `INCLUDE` is supported by B-tree, GiST and SP-GiST in PostgreSQL, and by SQL Server; MySQL has no `INCLUDE`, but every InnoDB secondary index implicitly includes the primary key.

---

## 7. Index-only scans and the visibility map

Index entries in PostgreSQL carry no visibility information (no `xmin`/`xmax`): an index entry may point to a row version that is dead or not yet committed for your snapshot. An index-only scan can skip the heap only for pages that the **visibility map** marks as "all-visible", meaning every tuple on that page is visible to every transaction. `VACUUM` sets these bits; any modification of a page clears its bit. `Heap Fetches` in the plan counts the rows for which the heap had to be checked after all.

```sql
CREATE EXTENSION pg_visibility;
SELECT count(*) FILTER (WHERE all_visible) AS all_visible_pages, count(*) AS pages FROM pg_visibility_map('big_orders');
UPDATE big_orders SET note = 'checked' WHERE customer_id BETWEEN 1000 AND 1100;
SELECT count(*) FILTER (WHERE all_visible) AS all_visible_pages, count(*) AS pages FROM pg_visibility_map('big_orders');
EXPLAIN (ANALYZE, BUFFERS) SELECT customer_id, ordered_at, amount FROM big_orders WHERE customer_id BETWEEN 1000 AND 1100;
VACUUM big_orders;
EXPLAIN (ANALYZE, BUFFERS) SELECT customer_id, ordered_at, amount FROM big_orders WHERE customer_id BETWEEN 1000 AND 1100;
```

```text
 all_visible_pages | pages 
-------------------+-------
             16807 | 16807
(1 row)

UPDATE 1049
 all_visible_pages | pages 
-------------------+-------
             15790 | 16817
(1 row)

                                                                       QUERY PLAN                                                                        
---------------------------------------------------------------------------------------------------------------------------------------------------------
 Index Only Scan using big_orders_cust_date_incl_idx on big_orders  (cost=0.43..44.41 rows=999 width=18) (actual time=0.053..5.118 rows=1049.00 loops=1)
   Index Cond: ((customer_id >= 1000) AND (customer_id <= 1100))
   Heap Fetches: 1115
   Index Searches: 1
   Buffers: shared hit=1139
 Planning:
   Buffers: shared hit=14
 Planning Time: 0.221 ms
 Execution Time: 5.209 ms
(9 rows)

VACUUM
                                                                       QUERY PLAN                                                                        
---------------------------------------------------------------------------------------------------------------------------------------------------------
 Index Only Scan using big_orders_cust_date_incl_idx on big_orders  (cost=0.43..40.39 rows=998 width=18) (actual time=0.024..0.129 rows=1049.00 loops=1)
   Index Cond: ((customer_id >= 1000) AND (customer_id <= 1100))
   Heap Fetches: 0
   Index Searches: 1
   Buffers: shared hit=14
 Planning:
   Buffers: shared hit=33
 Planning Time: 0.345 ms
 Execution Time: 0.169 ms
(9 rows)
```

(This changed the `note` of 1,049 orders; nothing later depends on that column's contents.) Updating 1,049 rows touched about 1,000 pages, which lost their all-visible bit (and 10 new pages were added for the new row versions). The "index-only" scan then fetched 1,115 heap tuples and was no faster than a normal index scan. After `VACUUM` it is back to `Heap Fetches: 0`.

Practical consequences:

- Index-only scans pay off on tables that are mostly static, or that autovacuum keeps up with. On a table with constant churn, they degrade towards ordinary index scans.
- For insert-only tables, autovacuum is triggered by inserts too (`autovacuum_vacuum_insert_threshold`/`_scale_factor`, since PostgreSQL 13), so their visibility maps stay current.
- The planner knows the fraction of all-visible pages (`pg_class.relallvisible`) and costs index-only scans accordingly.
- MySQL/InnoDB and SQLite do not need a visibility map: InnoDB secondary index pages carry a "max transaction id" that lets most reads skip the clustered index lookup, and SQLite has no concurrent writers.

---
## 8. Combining conditions: multicolumn indexes, bitmap scans, skip scan

### 8.1 Several single-column indexes: BitmapAnd and BitmapOr

PostgreSQL can combine several indexes in one scan. Each Bitmap Index Scan produces a bitmap of matching row locations; `BitmapAnd` intersects them, `BitmapOr` unites them, and a single Bitmap Heap Scan fetches the result.

```sql
CREATE INDEX big_customers_city_idx ON big_customers (city);
CREATE INDEX big_customers_created_at_idx ON big_customers (created_at);
ANALYZE big_customers;
EXPLAIN (ANALYZE, BUFFERS OFF) SELECT * FROM big_customers
WHERE city = 'City 42' AND created_at >= '2023-01-01' AND created_at < '2023-07-01';
EXPLAIN (ANALYZE, BUFFERS OFF) SELECT * FROM big_customers
WHERE email = 'user10@example.com' OR customer_id = 77 OR city = 'City 3';
```

```text
                                                                                       QUERY PLAN                                                                                        
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_customers  (cost=432.35..576.33 rows=40 width=51) (actual time=1.172..1.203 rows=40.00 loops=1)
   Recheck Cond: ((city = 'City 42'::text) AND (created_at >= '2023-01-01 00:00:00+00'::timestamp with time zone) AND (created_at < '2023-07-01 00:00:00+00'::timestamp with time zone))
   Heap Blocks: exact=40
   ->  BitmapAnd  (cost=432.35..432.35 rows=40 width=0) (actual time=1.158..1.159 rows=0.00 loops=1)
         ->  Bitmap Index Scan on big_customers_city_idx  (cost=0.00..7.40 rows=398 width=0) (actual time=0.081..0.081 rows=400.00 loops=1)
               Index Cond: (city = 'City 42'::text)
               Index Searches: 1
         ->  Bitmap Index Scan on big_customers_created_at_idx  (cost=0.00..424.67 rows=20025 width=0) (actual time=1.039..1.039 rows=20049.00 loops=1)
               Index Cond: ((created_at >= '2023-01-01 00:00:00+00'::timestamp with time zone) AND (created_at < '2023-07-01 00:00:00+00'::timestamp with time zone))
               Index Searches: 1
 Planning Time: 0.361 ms
 Execution Time: 1.256 ms
(12 rows)

                                                                   QUERY PLAN                                                                    
-------------------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_customers  (cost=16.56..1022.86 rows=400 width=51) (actual time=0.182..0.459 rows=402.00 loops=1)
   Recheck Cond: ((email = 'user10@example.com'::text) OR (customer_id = 77) OR (city = 'City 3'::text))
   Heap Blocks: exact=400
   ->  BitmapOr  (cost=16.56..16.56 rows=400 width=0) (actual time=0.128..0.128 rows=0.00 loops=1)
         ->  Bitmap Index Scan on big_customers_email_pattern_idx  (cost=0.00..4.43 rows=1 width=0) (actual time=0.035..0.035 rows=1.00 loops=1)
               Index Cond: (email = 'user10@example.com'::text)
               Index Searches: 1
         ->  Bitmap Index Scan on big_customers_pkey  (cost=0.00..4.43 rows=1 width=0) (actual time=0.026..0.026 rows=1.00 loops=1)
               Index Cond: (customer_id = 77)
               Index Searches: 1
         ->  Bitmap Index Scan on big_customers_city_idx  (cost=0.00..7.40 rows=398 width=0) (actual time=0.065..0.066 rows=400.00 loops=1)
               Index Cond: (city = 'City 3'::text)
               Index Searches: 1
 Planning Time: 0.108 ms
 Execution Time: 0.523 ms
(15 rows)
```

(`BitmapAnd`/`BitmapOr` always report `rows=0`: they produce bitmaps, not rows, and do not count.) The bitmap path is flexible, but the AND case read 20,049 index entries to keep 40 rows. A multicolumn index matching the query reads only the 40:

```sql
CREATE INDEX big_customers_city_created_idx ON big_customers (city, created_at);
EXPLAIN (ANALYZE, BUFFERS OFF) SELECT * FROM big_customers
WHERE city = 'City 42' AND created_at >= '2023-01-01' AND created_at < '2023-07-01';
```

```text
                                                                                         QUERY PLAN                                                                                          
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_customers  (cost=4.93..148.92 rows=40 width=51) (actual time=0.062..0.092 rows=40.00 loops=1)
   Recheck Cond: ((city = 'City 42'::text) AND (created_at >= '2023-01-01 00:00:00+00'::timestamp with time zone) AND (created_at < '2023-07-01 00:00:00+00'::timestamp with time zone))
   Heap Blocks: exact=40
   ->  Bitmap Index Scan on big_customers_city_created_idx  (cost=0.00..4.92 rows=40 width=0) (actual time=0.047..0.048 rows=40.00 loops=1)
         Index Cond: ((city = 'City 42'::text) AND (created_at >= '2023-01-01 00:00:00+00'::timestamp with time zone) AND (created_at < '2023-07-01 00:00:00+00'::timestamp with time zone))
         Index Searches: 1
 Planning Time: 1.013 ms
 Execution Time: 0.163 ms
(8 rows)
```

### 8.2 Multicolumn index or several single-column indexes?

| | One multicolumn index `(a, b)` | Two indexes `(a)`, `(b)` |
|---|---|---|
| `WHERE a = ? AND b = ?` | best: one descent, exact range | BitmapAnd: reads both match lists |
| `WHERE a = ?` | good (leading column) | good |
| `WHERE b = ?` | poor, unless skip scan applies (few distinct `a`) | good |
| `WHERE a = ? ORDER BY b LIMIT n` | best: ordered, stops early | sort needed |
| `WHERE a = ? OR b = ?` | cannot help | BitmapOr |
| index-only scans on `a, b` | yes | no (a bitmap heap scan visits the heap) |
| Write and space cost | one index | two indexes |

Rule of thumb: design multicolumn indexes for your most important queries, and keep single-column indexes for columns that are filtered alone or combined unpredictably (ad-hoc reporting).

Bitmap scans in more detail:

- The bitmap holds one bit per row while it fits in `work_mem`; beyond that it degrades to one bit per page ("lossy"), and every row on such a page must be rechecked against the condition. `Heap Blocks: exact=... lossy=...` shows which happened. Raising `work_mem` avoids lossy bitmaps.
- `Recheck Cond` is always printed, but rows are only rechecked for lossy pages (or for lossy index types such as BRIN and some GiST/GIN operators).
- The heap is read in physical order and each page once, and `effective_io_concurrency` lets PostgreSQL prefetch the next pages. That is why bitmap scans win for "more than a handful, less than a big fraction" of rows.
- A bitmap scan loses the index order, so it can never satisfy `ORDER BY`.

### 8.3 B-tree skip scan (PostgreSQL 18)

Before PostgreSQL 18, an index on `(a, b)` could be used for a condition on `b` alone only by reading the entire index. PostgreSQL 18 added **skip scan**: when the leading column has few distinct values, the scan treats the query as if it had `a = ANY(<every value of a>)`, jumping from one `a` group to the next and descending directly to the matching `b` range inside each. MySQL has had a similar feature since 8.0.13, Oracle and SQLite for much longer.

A sensor table where the leading column has only five values:

```sql
-- file: g10-readings.sql
CREATE TABLE readings (
    sensor_type text        NOT NULL,   -- only 5 distinct values
    taken_at    timestamptz NOT NULL,
    value       numeric     NOT NULL
);
INSERT INTO readings
SELECT (ARRAY['temp','humidity','pressure','co2','noise'])[1 + g % 5],
       timestamptz '2026-01-01' + g * interval '10 seconds',
       round((random() * 100)::numeric, 1)
FROM generate_series(1, 1000000) g;
CREATE INDEX readings_type_time_idx ON readings (sensor_type, taken_at);
VACUUM ANALYZE readings;
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM readings
WHERE taken_at >= '2026-02-01' AND taken_at < '2026-02-01 01:00';
```

```text
                                                                         QUERY PLAN                                                                         
------------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=34.42..34.43 rows=1 width=8) (actual time=0.320..0.321 rows=1.00 loops=1)
   Buffers: shared hit=13 read=27
   ->  Index Only Scan using readings_type_time_idx on readings  (cost=0.42..33.54 rows=351 width=0) (actual time=0.093..0.304 rows=360.00 loops=1)
         Index Cond: ((taken_at >= '2026-02-01 00:00:00+00'::timestamp with time zone) AND (taken_at < '2026-02-01 01:00:00+00'::timestamp with time zone))
         Heap Fetches: 0
         Index Searches: 11
         Buffers: shared hit=13 read=27
 Planning:
   Buffers: shared hit=14 read=1
 Planning Time: 0.266 ms
 Execution Time: 0.364 ms
(11 rows)
```

The `Index Cond` mentions only `taken_at`, yet the scan read 40 pages of a 4,296-page (34 MB) index. `Index Searches: 11` (an `EXPLAIN ANALYZE` field added in PostgreSQL 18) counts the descents from the root: the scan repeatedly jumps to the next `sensor_type` value and then to the start of the `taken_at` range within it. Without skip scan, this would be a full index scan or a sequential scan. Compare the `(customer_id, ordered_at)` case in [section 4.4](#44-multicolumn-indexes-and-the-column-order-rule): with 200,000 distinct leading values, 200,000 descents are more expensive than a sequential scan, so the planner did not skip.

Skip scan makes "one composite index instead of two" a more viable design when the leading column is low-cardinality (a tenant id with a few tenants, a status, a region), but a dedicated index on the second column remains faster. `Index Searches` is also handy for `IN` lists: a scan with `= ANY('{1,42,4242}')` shows how many descents it needed.

---

## 9. Index maintenance: CONCURRENTLY, bloat, REINDEX, unused and duplicate indexes

### 9.1 CREATE INDEX CONCURRENTLY

A plain `CREATE INDEX` takes a `SHARE` lock on the table: reads continue, but every `INSERT`, `UPDATE` and `DELETE` waits until the build finishes, which on a large table may be minutes. `CREATE INDEX CONCURRENTLY` allows writes during the build at the cost of scanning the table twice and waiting for all transactions that might still use the old snapshot:

```sql
BEGIN;
CREATE INDEX CONCURRENTLY big_orders_amount_idx ON big_orders (amount);
ROLLBACK;
\timing on
CREATE INDEX CONCURRENTLY big_orders_amount_idx ON big_orders (amount);
\timing off
```

```text
BEGIN
ERROR:  CREATE INDEX CONCURRENTLY cannot run inside a transaction block
ROLLBACK
Timing is on.
CREATE INDEX
Time: 1778.738 ms (00:01.779)
Timing is off.
```

If a concurrent build fails (a deadlock, a uniqueness violation, a cancelled statement), it leaves an **invalid** index behind. The invalid index is still maintained on every write but never used for reads, so it costs without helping:

```sql
CREATE UNIQUE INDEX CONCURRENTLY big_orders_customer_uq ON big_orders (customer_id);
SELECT indexrelid::regclass, indisvalid, indisready FROM pg_index WHERE NOT indisvalid;
\d big_orders
DROP INDEX CONCURRENTLY big_orders_customer_uq;
DROP INDEX big_orders_amount_idx;
```

```text
ERROR:  could not create unique index "big_orders_customer_uq"
DETAIL:  Key (customer_id)=(1) is duplicated.
       indexrelid       | indisvalid | indisready 
------------------------+------------+------------
 big_orders_customer_uq | f          | f
(1 row)

                        Table "public.big_orders"
   Column    |           Type           | Collation | Nullable | Default 
-------------+--------------------------+-----------+----------+---------
 order_id    | bigint                   |           | not null | 
 customer_id | integer                  |           | not null | 
 status      | text                     |           | not null | 
 ordered_at  | timestamp with time zone |           | not null | 
 amount      | numeric(10,2)            |           | not null | 
 note        | text                     |           |          | 
Indexes:
    "big_orders_pkey" PRIMARY KEY, btree (order_id)
    "big_orders_amount_idx" btree (amount)
    "big_orders_cust_date_idx" btree (customer_id, ordered_at)
    "big_orders_cust_date_incl_idx" btree (customer_id, ordered_at) INCLUDE (amount)
    "big_orders_customer_id_idx" btree (customer_id)
    "big_orders_customer_uq" UNIQUE, btree (customer_id) INVALID
    "big_orders_ordered_at_idx" btree (ordered_at)
    "big_orders_pending_idx" btree (ordered_at) WHERE status = 'pending'::text
Foreign-key constraints:
    "big_orders_customer_id_fkey" FOREIGN KEY (customer_id) REFERENCES big_customers(customer_id)

DROP INDEX
DROP INDEX
```

Always check for `INVALID` after a concurrent build in a migration, and drop and retry. Progress of a running build is visible in `pg_stat_progress_create_index`. Related commands: `DROP INDEX CONCURRENTLY`, `REINDEX ... CONCURRENTLY`, and for constraints, build the unique index concurrently first and then `ALTER TABLE ... ADD CONSTRAINT ... UNIQUE USING INDEX idx_name`. On partitioned tables `CONCURRENTLY` is not supported directly; [section 16.5](#165-indexes-on-partitioned-tables) shows the workaround.

MySQL/InnoDB builds most secondary indexes online by default (`ALTER TABLE ... ADD INDEX ..., ALGORITHM=INPLACE, LOCK=NONE`); SQLite locks the whole database for the build anyway.

### 9.2 Index bloat

B-tree pages are split when they fill up but are only reclaimed when they become completely empty. After a mass `DELETE`, or many non-HOT updates, an index can be mostly empty space. `pgstatindex()` (from `pgstattuple`) reports leaf density:

```sql
CREATE EXTENSION pgstattuple;
CREATE TABLE bloat_demo AS SELECT g AS id, md5(g::text) AS token FROM generate_series(1, 1000000) g;
CREATE INDEX bloat_demo_token_idx ON bloat_demo (token);
SELECT pg_size_pretty(pg_relation_size('bloat_demo_token_idx')) AS size, avg_leaf_density, leaf_fragmentation
FROM pgstatindex('bloat_demo_token_idx');
DELETE FROM bloat_demo WHERE id % 10 <> 0;
VACUUM bloat_demo;
SELECT pg_size_pretty(pg_relation_size('bloat_demo_token_idx')) AS size, avg_leaf_density, leaf_fragmentation
FROM pgstatindex('bloat_demo_token_idx');
SELECT pg_size_pretty(pg_relation_size('bloat_demo')) AS heap, tuple_percent, dead_tuple_percent, free_percent
FROM pgstattuple('bloat_demo');
```

```text
 size  | avg_leaf_density | leaf_fragmentation 
-------+------------------+--------------------
 56 MB |            89.94 |                  0
(1 row)

DELETE 900000
VACUUM
 size  | avg_leaf_density | leaf_fragmentation 
-------+------------------+--------------------
 56 MB |             9.57 |                  0
(1 row)

 heap  | tuple_percent | dead_tuple_percent | free_percent 
-------+---------------+--------------------+--------------
 66 MB |         8.88 |                  0 |        83.97
(1 row)
```

Vacuum removed the dead entries, so the space is reusable for new rows in the same key ranges, but neither the index nor the heap shrank: the index is 56 MB with leaves 9.6% full, and the heap is 84% free space. A bloated index means more pages to read for the same scan and more memory wasted in the cache.

### 9.3 REINDEX

`REINDEX` rebuilds an index from scratch. `REINDEX ... CONCURRENTLY` (PostgreSQL 12+) builds a new copy alongside the old one and swaps them, without blocking writes:

```sql
REINDEX INDEX CONCURRENTLY bloat_demo_token_idx;
SELECT pg_size_pretty(pg_relation_size('bloat_demo_token_idx')) AS size, avg_leaf_density, leaf_fragmentation
FROM pgstatindex('bloat_demo_token_idx');
```

```text
REINDEX
  size   | avg_leaf_density | leaf_fragmentation 
---------+------------------+--------------------
 5792 kB |            89.85 |                  0
(1 row)
```

56 MB back to 5.8 MB. Other forms: `REINDEX TABLE [CONCURRENTLY] t`, `REINDEX SCHEMA`, `REINDEX DATABASE`. To shrink the heap itself you need `VACUUM FULL` (exclusive lock, rewrites table and indexes) or an online tool such as the `pg_repack` extension. Reindexing is also required after a collation library change that altered sort order (PostgreSQL warns about collation version mismatches) and to repair corruption (`amcheck`'s `bt_index_check()` detects it).

Do not reindex on a schedule "just because". Since PostgreSQL 13 (deduplication) and 14 (bottom-up deletion of version churn), B-tree bloat in normal workloads is much smaller than it used to be. Measure first.

### 9.4 Finding unused and duplicate indexes

Every index slows down writes, takes disk and cache space, and adds planning time. Two kinds are worth hunting.

**Unused indexes.** `pg_stat_user_indexes.idx_scan` counts how often each index was used for a scan since statistics were last reset; `last_idx_scan` (PostgreSQL 16+) gives the time of the last use:

```sql
SELECT s.relname AS table, s.indexrelname AS index, s.idx_scan, s.last_idx_scan IS NOT NULL AS ever_used,
       pg_size_pretty(pg_relation_size(s.indexrelid)) AS size
FROM pg_stat_user_indexes s
JOIN pg_index i ON i.indexrelid = s.indexrelid
WHERE s.relname IN ('big_orders', 'big_customers')
  AND NOT i.indisunique AND NOT i.indisprimary
ORDER BY s.idx_scan, pg_relation_size(s.indexrelid) DESC;
```

```text
     table     |              index              | idx_scan | ever_used |  size   
---------------+---------------------------------+----------+-----------+---------
 big_customers | big_customers_lower_email_idx   |        0 | f         | 7960 kB
 big_orders    | big_orders_pending_idx          |        0 | f         | 456 kB
 big_customers | big_customers_email_idx         |        1 | t         | 7960 kB
 big_customers | big_customers_email_pattern_idx |        1 | t         | 7960 kB
 big_customers | big_customers_city_created_idx  |        1 | t         | 7600 kB
 big_customers | big_customers_created_at_idx    |        1 | t         | 4408 kB
 big_customers | big_customers_city_idx          |        2 | t         | 1368 kB
 big_orders    | big_orders_customer_id_idx      |        3 | t         | 18 MB
 big_orders    | big_orders_ordered_at_idx       |        4 | t         | 43 MB
 big_orders    | big_orders_cust_date_idx        |        6 | t         | 60 MB
 big_orders    | big_orders_cust_date_incl_idx   |       11 | t         | 77 MB
(11 rows)
```

`EXPLAIN` without `ANALYZE` does not count as use, which is why the indexes shown only in plain `EXPLAIN` examples have low counts here. Before dropping an index for being unused, check that: the statistics cover a full business cycle (month-end reports!); the index is not on a standby where the read traffic runs (counters are per server); and it does not enforce a constraint (unique and primary-key indexes are excluded above for that reason).

**Redundant indexes.** An index whose key columns are a leading prefix of another index's key columns (same operator classes, no predicate or expression) is usually redundant:

```sql
-- file: redundant-indexes.sql
SELECT a.indrelid::regclass AS table,
       a.indexrelid::regclass AS redundant_index,
       b.indexrelid::regclass AS covered_by,
       pg_size_pretty(pg_relation_size(a.indexrelid)) AS wasted
FROM pg_index a
JOIN pg_index b ON a.indrelid = b.indrelid
               AND a.indexrelid <> b.indexrelid
               AND a.indnkeyatts <= b.indnkeyatts
               AND (b.indkey::int2[])[0:a.indnkeyatts - 1] = (a.indkey::int2[])[0:a.indnkeyatts - 1]
               AND (b.indclass::oid[])[0:a.indnkeyatts - 1] = (a.indclass::oid[])[0:a.indnkeyatts - 1]
WHERE NOT a.indisunique
  AND a.indnatts = a.indnkeyatts                  -- candidate has no INCLUDE columns
  AND a.indpred IS NULL AND b.indpred IS NULL     -- ignore partial indexes
  AND a.indexprs IS NULL AND b.indexprs IS NULL   -- ignore expression indexes
  AND (a.indnkeyatts < b.indnkeyatts              -- strict prefix
       OR b.indnatts > a.indnatts                 -- same keys, b also has INCLUDE
       OR a.indexrelid > b.indexrelid)            -- exact duplicate: report the newer one
ORDER BY 1, 2, 3;
```

```text
     table     |      redundant_index       |           covered_by           | wasted  
---------------+----------------------------+--------------------------------+---------
 big_customers | big_customers_city_idx     | big_customers_city_created_idx | 1368 kB
 big_orders    | big_orders_customer_id_idx | big_orders_cust_date_idx       | 18 MB
 big_orders    | big_orders_customer_id_idx | big_orders_cust_date_incl_idx  | 18 MB
 big_orders    | big_orders_cust_date_idx   | big_orders_cust_date_incl_idx  | 60 MB
(4 rows)
```

Note that `big_customers_email_idx` and `big_customers_email_pattern_idx` are not reported: same column, different operator classes, different capabilities. Unique indexes are never reported as redundant, because they enforce a constraint even if a wider index exists. A narrower index can still be faster for some queries (smaller, fewer pages), so treat this list as candidates, then verify with the workload. Here all three go:

```sql
DROP INDEX big_orders_customer_id_idx, big_orders_cust_date_idx, big_customers_city_idx;
```

Rerunning the query now returns no rows. The foreign key `big_orders.customer_id` is still supported by the leading column of `big_orders_cust_date_incl_idx`; PostgreSQL does not create indexes for foreign keys automatically, and an unindexed referencing column makes deletes on the parent table scan the child table.

MySQL ships ready-made views for both questions: `sys.schema_unused_indexes` and `sys.schema_redundant_indexes` ([section 17.7](#177-finding-redundant-indexes-and-expensive-statements)).

---
## 10. EXPLAIN in depth

### 10.1 What the planner does

For every query PostgreSQL's planner enumerates alternative plans (access path per table, join order, join method, aggregation strategy, parallelism), estimates the **cost** of each with a model based on table statistics and cost settings, and executes the cheapest. `EXPLAIN` shows the chosen plan without running it; `EXPLAIN ANALYZE` runs it and adds what actually happened. Almost every performance problem shows up as either a missing access path (no suitable index, a non-sargable predicate) or a wrong estimate that made a bad plan look cheap.

A plan is a tree. Each node pulls rows from its children; execution starts at the leaves (scans) and flows up to the root. In the text format each node is a line starting with `->` (except the root), indented under its parent.

### 10.2 Cost units and how a cost is computed

Each node shows `(cost=startup..total rows=N width=W)`:

- **startup cost**: work before the first row can be emitted (a sort must read all its input first; a seq scan can emit immediately);
- **total cost**: work to emit all rows; for a node under a `Limit` only part of it is spent;
- **rows**: estimated rows emitted per execution of the node (after its filters);
- **width**: estimated average row width in bytes.

Costs are in arbitrary units anchored on `seq_page_cost = 1` (one sequential page read). The cost of a sequential scan can be computed by hand:

```sql
SELECT relpages, reltuples, current_setting('seq_page_cost') AS seq_page_cost,
       current_setting('cpu_tuple_cost') AS cpu_tuple_cost,
       current_setting('cpu_operator_cost') AS cpu_operator_cost,
       current_setting('random_page_cost') AS random_page_cost
FROM pg_class WHERE relname = 'big_customers';
EXPLAIN SELECT * FROM big_customers;
EXPLAIN SELECT * FROM big_customers WHERE tier = 'gold';
```

```text
 relpages | reltuples | seq_page_cost | cpu_tuple_cost | cpu_operator_cost | random_page_cost 
----------+-----------+---------------+----------------+-------------------+------------------
     2062 |    200000 | 1             | 0.01           | 0.0025            | 4
(1 row)

                              QUERY PLAN                              
----------------------------------------------------------------------
 Seq Scan on big_customers  (cost=0.00..4062.00 rows=200000 width=51)
(1 row)

                             QUERY PLAN                             
--------------------------------------------------------------------
 Seq Scan on big_customers  (cost=0.00..4562.00 rows=1833 width=51)
   Filter: (tier = 'gold'::text)
(2 rows)
```

- No filter: 2062 pages x 1.0 + 200000 rows x 0.01 = **4062**.
- With a filter: add 200000 x 0.0025 for evaluating one operator per row = **4562**.
- `rows=1833`: the fraction of `gold` in the statistics sample (0.92%) times 200,000. The true number is 2,000.

Index scans add `random_page_cost` (default 4) per heap page they expect to fetch randomly, discounted by the column's physical correlation and by `effective_cache_size`. That single ratio, `random_page_cost / seq_page_cost`, is what tips the balance between index and sequential scans ([section 15.4](#154-key-settings)).

### 10.3 Anatomy of a real plan

A typical reporting query: revenue per country for one month of orders.

```sql
EXPLAIN ANALYZE
SELECT c.country, count(*) AS orders, sum(o.amount) AS revenue
FROM big_orders o
JOIN big_customers c ON c.customer_id = o.customer_id
WHERE o.ordered_at >= '2025-09-01' AND o.ordered_at < '2025-10-01'
GROUP BY c.country
ORDER BY revenue DESC;
```

```text
                                                                                             QUERY PLAN                                                                                             
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Sort  (cost=7435.27..7435.29 rows=10 width=43) (actual time=59.168..63.099 rows=10.00 loops=1)
   Sort Key: (sum(o.amount)) DESC
   Sort Method: quicksort  Memory: 25kB
   Buffers: shared hit=172 read=2547
   ->  Finalize GroupAggregate  (cost=7432.87..7435.10 rows=10 width=43) (actual time=59.107..63.057 rows=10.00 loops=1)
         Group Key: c.country
         Buffers: shared hit=169 read=2547
         ->  Gather Merge  (cost=7432.87..7434.81 rows=17 width=43) (actual time=59.096..63.029 rows=20.00 loops=1)
               Workers Planned: 1
               Workers Launched: 1
               Buffers: shared hit=169 read=2547
               ->  Sort  (cost=6432.86..6432.88 rows=10 width=43) (actual time=55.847..55.850 rows=10.00 loops=2)
                     Sort Key: c.country
                     Sort Method: quicksort  Memory: 26kB
                     Buffers: shared hit=169 read=2547
                     Worker 0:  Sort Method: quicksort  Memory: 26kB
                     ->  Partial HashAggregate  (cost=6432.57..6432.69 rows=10 width=43) (actual time=55.807..55.812 rows=10.00 loops=2)
                           Group Key: c.country
                           Batches: 1  Memory Usage: 32kB
                           Buffers: shared hit=161 read=2547
                           Worker 0:  Batches: 1  Memory Usage: 32kB
                           ->  Parallel Hash Join  (cost=4709.49..6248.91 rows=24487 width=9) (actual time=37.768..50.416 rows=21600.00 loops=2)
                                 Hash Cond: (o.customer_id = c.customer_id)
                                 Buffers: shared hit=161 read=2547
                                 ->  Parallel Index Scan using big_orders_ordered_at_idx on big_orders o  (cost=0.43..1475.58 rows=24487 width=10) (actual time=0.078..4.593 rows=21600.00 loops=2)
                                       Index Cond: ((ordered_at >= '2025-09-01 00:00:00+00'::timestamp with time zone) AND (ordered_at < '2025-10-01 00:00:00+00'::timestamp with time zone))
                                       Index Searches: 1
                                       Buffers: shared hit=161 read=485
                                 ->  Parallel Hash  (cost=3238.47..3238.47 rows=117647 width=7) (actual time=37.044..37.045 rows=100000.00 loops=2)
                                       Buckets: 262144  Batches: 1  Memory Usage: 9920kB
                                       Buffers: shared read=2062
                                       ->  Parallel Seq Scan on big_customers c  (cost=0.00..3238.47 rows=117647 width=7) (actual time=0.122..11.203 rows=100000.00 loops=2)
                                             Buffers: shared read=2062
 Planning:
   Buffers: shared hit=206 read=27
 Planning Time: 1.833 ms
 Execution Time: 63.290 ms
(37 rows)
```

Read it from the innermost nodes outwards:

1. **Parallel Seq Scan on big_customers** and **Parallel Hash**: two processes (the leader and one worker, `loops=2`) read the customers table together and build one shared hash table keyed on `customer_id` (9.9 MB, fits in one batch).
2. **Parallel Index Scan on big_orders**: the two processes share the scan of the `ordered_at` index for September 2025.
3. **Parallel Hash Join**: each process probes the hash table with its share of orders. `rows=21600.00 loops=2` means 21,600 rows **per loop on average**, so 43,200 in total. The estimate, 24,487 per process, is close.
4. **Partial HashAggregate**: each process aggregates its own rows into 10 country groups.
5. **Sort** + **Gather Merge**: each process sorts its 10 partial groups; Gather Merge combines the two sorted streams (20 rows) in the leader.
6. **Finalize GroupAggregate**: combines the partial counts and sums of the same country.
7. **Sort** by revenue: the final 10 rows.

Rules for reading `EXPLAIN ANALYZE`:

- `actual time=first..last` is in milliseconds, per loop, and **includes the children's time**. A node's own time is roughly its total minus its children's. Multiply by `loops` for nodes executed repeatedly (the inner side of a nested loop).
- `rows` is also per loop. Since PostgreSQL 18 it is printed with two decimals, so averages such as `rows=0.67 loops=3` are no longer rounded to 0 or 1.
- Compare estimated `rows` with actual `rows` node by node, from the bottom up. The **lowest node with a large mismatch** (10x or more) is usually where a bad plan begins: everything above it was planned on wrong numbers.
- `Buffers: shared hit` are pages found in PostgreSQL's buffer cache, `read` came from the OS (page cache or disk), `dirtied`/`written` are pages this query modified or had to evict. Buffers are cumulative up the tree. Buffer counts are much more stable between runs than timings, which makes them the best metric for comparing two versions of a query.
- `Planning Time` is how long the planner took; `Execution Time` excludes planning and excludes sending rows to the client.

### 10.4 EXPLAIN options

| Option | What it adds |
|---|---|
| `ANALYZE` | executes the statement, adds actual times, rows, loops |
| `BUFFERS` | shared/local/temp buffer counts; **on by default with `ANALYZE` since PostgreSQL 18**, use `BUFFERS OFF` to hide |
| `VERBOSE` | output column lists, schema-qualified names, per-worker details, query identifier |
| `SETTINGS` | planner-relevant settings that differ from the default |
| `WAL` | WAL records, full-page images and bytes generated (with `ANALYZE`) |
| `SERIALIZE` | time and bytes to convert result rows to the wire format, which plain `ANALYZE` skips (PostgreSQL 17+) |
| `MEMORY` | memory used by the planner (PostgreSQL 17+) |
| `TIMING OFF` | do not time each node (reduces overhead on very fast nodes); row counts still shown |
| `COSTS OFF` | hide costs (useful in documentation and regression tests) |
| `SUMMARY` | planning/execution time lines (default with `ANALYZE`) |
| `GENERIC_PLAN` | plan a query with `$1` placeholders without values (PostgreSQL 16+) |
| `FORMAT TEXT / JSON / YAML / XML` | machine-readable output for tools |

```sql
SET work_mem = '16MB';
EXPLAIN (VERBOSE, SETTINGS, COSTS OFF) SELECT customer_id, email FROM big_customers WHERE customer_id < 5;
RESET work_mem;
```

```text
                         QUERY PLAN                          
-------------------------------------------------------------
 Index Scan using big_customers_pkey on public.big_customers
   Output: customer_id, email
   Index Cond: (big_customers.customer_id < 5)
 Settings: work_mem = '16MB'
 Query Identifier: -6479793508403225783
(5 rows)
```

The query identifier is the same `queryid` that `pg_stat_statements` uses, which lets you join a plan to its statistics.

**`EXPLAIN ANALYZE` really executes the statement.** For `INSERT`, `UPDATE`, `DELETE` and `MERGE` wrap it in a transaction and roll back:

```sql
BEGIN;
EXPLAIN (ANALYZE, WAL, BUFFERS OFF, TIMING OFF) UPDATE big_customers SET tier = 'gold' WHERE customer_id <= 1000;
ROLLBACK;
```

```text
BEGIN
                                                           QUERY PLAN                                                           
--------------------------------------------------------------------------------------------------------------------------------
 Update on big_customers  (cost=0.42..43.57 rows=0 width=0) (actual rows=0.00 loops=1)
   WAL: records=8031 fpi=2146 bytes=16509820 fpi bytes=15911332 buffers full=1513
   ->  Index Scan using big_customers_pkey on big_customers  (cost=0.42..43.57 rows=980 width=38) (actual rows=1000.00 loops=1)
         Index Cond: (customer_id <= 1000)
         Index Searches: 1
 Planning Time: 0.151 ms
 Execution Time: 50.418 ms
(7 rows)

ROLLBACK
```

Updating 1,000 rows wrote 16 MB of WAL, almost all of it full-page images (`fpi`): the first change to each page after a checkpoint logs the whole 8 kB page. The rolled-back update still left 1,000 dead row versions and new index entries behind; vacuum cleans them up later.

`SERIALIZE` and `MEMORY`:

```sql
EXPLAIN (ANALYZE, SERIALIZE, MEMORY, BUFFERS OFF) SELECT * FROM big_customers WHERE customer_id <= 50000;
```

```text
                                                                   QUERY PLAN                                                                    
-------------------------------------------------------------------------------------------------------------------------------------------------
 Index Scan using big_customers_pkey on big_customers  (cost=0.42..1972.81 rows=50651 width=51) (actual time=0.029..9.719 rows=50000.00 loops=1)
   Index Cond: (customer_id <= 50000)
   Index Searches: 1
 Planning:
   Memory: used=22kB  allocated=24kB
 Planning Time: 0.180 ms
 Serialization: time=31.143 ms  output=4318kB  format=text
 Execution Time: 42.529 ms
(8 rows)
```

Fetching the rows took 10 ms, converting 4.3 MB of them to text took 31 ms. Without `SERIALIZE`, `EXPLAIN ANALYZE` would hide the cost of wide results and de-TOASTing large values.

`GENERIC_PLAN` shows the plan for a parameterised query, as an application with prepared statements would get it:

```sql
EXPLAIN (GENERIC_PLAN) SELECT * FROM big_orders WHERE customer_id = $1;
```

```text
                                         QUERY PLAN                                          
---------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_orders  (cost=4.51..47.81 rows=11 width=52)
   Recheck Cond: (customer_id = $1)
   ->  Bitmap Index Scan on big_orders_cust_date_incl_idx  (cost=0.00..4.51 rows=11 width=0)
         Index Cond: (customer_id = $1)
(4 rows)
```

`FORMAT JSON` is what plan visualisers consume (paste it into a tool such as explain.dalibo.com or explain.depesz.com, which accepts text too):

```sql
EXPLAIN (FORMAT JSON) SELECT * FROM big_customers WHERE customer_id = 1;
```

```text
                QUERY PLAN                 
-------------------------------------------
 [                                        +
   {                                      +
     "Plan": {                            +
       "Node Type": "Index Scan",         +
       "Parallel Aware": false,           +
       "Async Capable": false,            +
       "Scan Direction": "Forward",       +
       "Index Name": "big_customers_pkey",+
       "Relation Name": "big_customers",  +
       "Alias": "big_customers",          +
       "Startup Cost": 0.42,              +
       "Total Cost": 8.44,                +
       "Plan Rows": 1,                    +
       "Plan Width": 51,                  +
       "Disabled": false,                 +
       "Index Cond": "(customer_id = 1)"  +
     }                                    +
   }                                      +
 ]
(1 row)
```

(The `+` signs are psql's line-continuation markers; `psql -At` or `\pset format unaligned` prints clean JSON.)

### 10.5 Diagnosing with enable_* settings

The `enable_seqscan`, `enable_indexscan`, `enable_bitmapscan`, `enable_hashjoin`, `enable_mergejoin`, `enable_nestloop`, `enable_sort`, `enable_hashagg`, `enable_memoize`, ... settings let you ask "what would the plan be without X?" in your session. They do not forbid a node type outright; they make it look extremely expensive. Since PostgreSQL 18, a node chosen despite being disabled is flagged:

```sql
SET max_parallel_workers_per_gather = 0;
SET enable_seqscan = off;
EXPLAIN SELECT * FROM big_customers WHERE tier = 'gold';
```

```text
                             QUERY PLAN                             
--------------------------------------------------------------------
 Seq Scan on big_customers  (cost=0.00..4572.00 rows=2107 width=51)
   Disabled: true
   Filter: (tier = 'gold'::text)
(3 rows)
```

There is no index on `tier`, so a sequential scan is the only option. Use these switches to compare costs and actual timings of the alternatives, never as a permanent fix in production configuration: they affect every query in the session. If a plan is wrong, fix the cause (statistics, query shape, indexes, cost settings). PostgreSQL has no built-in optimizer hints; the `pg_hint_plan` extension adds them if you must.

---

## 11. Plan node reference

The examples in this section disable parallelism (`SET max_parallel_workers_per_gather = 0`) unless stated, so the plans show the basic node types.

### 11.1 Scan nodes

| Node | What it does | When chosen |
|---|---|---|
| Seq Scan | reads every page of the table in order | large fraction of rows, small tables, no usable index |
| Index Scan | descends the index, fetches each heap row in index order | few rows, or ordered output needed (`ORDER BY ... LIMIT`) |
| Index Only Scan | answers from the index, heap only for not-all-visible pages | all needed columns in the index |
| Bitmap Index Scan + Bitmap Heap Scan | collects row locations, reads heap pages in physical order | medium selectivity, combining indexes (BitmapAnd/Or) |
| Tid Scan / Tid Range Scan | fetches by `ctid` | `WHERE ctid = ...` (rare) |
| Function Scan, Values Scan, CTE Scan, Subquery Scan, WorkTable Scan | rows from a set-returning function, `VALUES`, a materialised CTE, a subquery, a recursive CTE | as written |
| Result | computes a row without a table, or a constant-false filter | `SELECT 1`, contradictions |

All of these were shown in earlier sections. Two details to look for: `Filter:` lines (conditions checked after fetching, with `Rows Removed by Filter`) versus `Index Cond:` (conditions used to navigate the index). A large `Rows Removed by Filter` under an index scan means the index matches the wrong subset; consider a multicolumn index.

### 11.2 Join nodes

**Nested Loop**: for each row of the outer (first) child, execute the inner (second) child. Cheap when the outer side is small and the inner side is an index lookup:

```sql
EXPLAIN (ANALYZE, BUFFERS OFF) SELECT c.email, o.order_id, o.amount
FROM big_customers c JOIN big_orders o ON o.customer_id = c.customer_id
WHERE c.customer_id IN (10, 20, 30);
```

```text
                                                                   QUERY PLAN                                                                   
------------------------------------------------------------------------------------------------------------------------------------------------
 Nested Loop  (cost=4.93..149.31 rows=30 width=36) (actual time=0.056..0.419 rows=27.00 loops=1)
   ->  Index Scan using big_customers_pkey on big_customers c  (cost=0.42..17.31 rows=3 width=26) (actual time=0.025..0.040 rows=3.00 loops=1)
         Index Cond: (customer_id = ANY ('{10,20,30}'::integer[]))
         Index Searches: 1
   ->  Bitmap Heap Scan on big_orders o  (cost=4.51..43.90 rows=10 width=18) (actual time=0.035..0.115 rows=9.00 loops=3)
         Recheck Cond: (c.customer_id = customer_id)
         Heap Blocks: exact=27
         ->  Bitmap Index Scan on big_orders_cust_date_incl_idx  (cost=0.00..4.50 rows=10 width=0) (actual time=0.018..0.018 rows=9.00 loops=3)
               Index Cond: (customer_id = c.customer_id)
               Index Searches: 3
 Planning Time: 1.715 ms
 Execution Time: 0.476 ms
(12 rows)
```

The inner side ran 3 times (`loops=3`), once per customer, with the outer row's `customer_id` as a parameter. A nested loop is disastrous when the planner thinks the outer side yields 3 rows and it really yields 300,000: that is the classic consequence of a bad estimate.

**Hash Join**: build a hash table from the inner (second, smaller) child, then stream the outer child and probe it. Needs an equality condition; no ordering requirement; startup cost is the build.

```sql
EXPLAIN (ANALYZE, BUFFERS OFF) SELECT c.country, sum(o.amount)
FROM big_orders o JOIN big_customers c ON c.customer_id = o.customer_id
WHERE o.ordered_at >= '2025-09-01'
GROUP BY c.country;
```

```text
                                                                                QUERY PLAN                                                                                
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 HashAggregate  (cost=11824.72..11824.85 rows=10 width=35) (actual time=96.381..96.386 rows=10.00 loops=1)
   Group Key: c.country
   Batches: 1  Memory Usage: 32kB
   ->  Hash Join  (cost=3704.37..11475.27 rows=69890 width=9) (actual time=23.850..79.709 rows=71841.00 loops=1)
         Hash Cond: (c.customer_id = o.customer_id)
         ->  Seq Scan on big_customers c  (cost=0.00..4072.00 rows=200000 width=7) (actual time=0.018..17.669 rows=200000.00 loops=1)
         ->  Hash  (cost=2830.75..2830.75 rows=69890 width=10) (actual time=23.405..23.406 rows=71841.00 loops=1)
               Buckets: 131072  Batches: 1  Memory Usage: 4111kB
               ->  Index Scan using big_orders_ordered_at_idx on big_orders o  (cost=0.43..2830.75 rows=69890 width=10) (actual time=0.024..13.709 rows=71841.00 loops=1)
                     Index Cond: (ordered_at >= '2025-09-01 00:00:00+00'::timestamp with time zone)
                     Index Searches: 1
 Planning Time: 0.432 ms
 Execution Time: 96.974 ms
(13 rows)
```

The planner hashed the 71,841 filtered orders (smaller than 200,000 customers) and streamed customers through. The hash table must fit in `work_mem x hash_mem_multiplier` (4 MB x 2 by default); otherwise it is split into `Batches` written to temporary files. `Batches: 1` is what you want to see.

**Merge Join**: walk two inputs sorted on the join key in step. Ideal when both sides come pre-sorted from indexes:

```sql
EXPLAIN (ANALYZE, BUFFERS OFF) SELECT c.customer_id, c.email, o.ordered_at
FROM big_customers c JOIN big_orders o ON o.customer_id = c.customer_id
WHERE c.customer_id < 20000 AND o.customer_id < 20000
ORDER BY c.customer_id;
```

```text
                                                                                QUERY PLAN                                                                                
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Merge Join  (cost=0.89..12850.60 rows=20141 width=34) (actual time=0.040..59.142 rows=201096.00 loops=1)
   Merge Cond: (c.customer_id = o.customer_id)
   ->  Index Scan using big_customers_pkey on big_customers c  (cost=0.42..798.49 rows=20347 width=26) (actual time=0.016..5.121 rows=19999.00 loops=1)
         Index Cond: (customer_id < 20000)
         Index Searches: 1
   ->  Index Only Scan using big_orders_cust_date_incl_idx on big_orders o  (cost=0.43..11305.06 rows=197979 width=12) (actual time=0.021..34.797 rows=201096.00 loops=1)
         Index Cond: (customer_id < 20000)
         Heap Fetches: 0
         Index Searches: 1
 Planning Time: 3.133 ms
 Execution Time: 62.541 ms
(11 rows)
```

Both inputs are read in `customer_id` order straight from indexes, so no sort is needed and the output already satisfies the `ORDER BY`. Note the join estimate: 20,141 rows estimated, 201,096 actual. The planner applied the selectivity of `customer_id < 20000` once for each side as if they were independent, although after the join they are the same condition. Redundant predicates like this help the scans but can distort join estimates.

| Join method | Needs | Good for | Bad for |
|---|---|---|---|
| Nested Loop | nothing (any join condition) | small outer side + indexed inner side; `LIMIT` | large outer side with a non-indexed inner side |
| Hash Join | equality condition | large unsorted inputs, one side fits in memory | non-equi joins; huge build sides that spill |
| Merge Join | sortable equality condition | both inputs already sorted (indexes), very large inputs | inputs that must be sorted just for the join |

### 11.3 Sort, incremental sort, top-N

```sql
EXPLAIN (ANALYZE, BUFFERS OFF) SELECT * FROM big_orders ORDER BY amount DESC LIMIT 10;
EXPLAIN (ANALYZE, BUFFERS OFF) SELECT order_id, amount FROM big_orders WHERE ordered_at >= '2025-06-01' ORDER BY amount;
SET work_mem = '64MB';
EXPLAIN (ANALYZE, BUFFERS OFF) SELECT order_id, amount FROM big_orders WHERE ordered_at >= '2025-06-01' ORDER BY amount;
RESET work_mem;
EXPLAIN (ANALYZE, BUFFERS OFF) SELECT * FROM big_orders ORDER BY ordered_at, amount LIMIT 5;
```

```text
                                                              QUERY PLAN                                                              
--------------------------------------------------------------------------------------------------------------------------------------
 Limit  (cost=80036.28..80036.31 rows=10 width=51) (actual time=430.001..430.002 rows=10.00 loops=1)
   ->  Sort  (cost=80036.28..85036.28 rows=2000000 width=51) (actual time=430.000..430.000 rows=10.00 loops=1)
         Sort Key: amount DESC
         Sort Method: top-N heapsort  Memory: 26kB
         ->  Seq Scan on big_orders  (cost=0.00..36817.00 rows=2000000 width=51) (actual time=0.102..103.644 rows=2000000.00 loops=1)
 Planning Time: 1.216 ms
 Execution Time: 430.076 ms
(7 rows)

                                                                          QUERY PLAN                                                                          
--------------------------------------------------------------------------------------------------------------------------------------------------------------
 Sort  (cost=29850.89..30365.65 rows=205901 width=14) (actual time=162.295..218.251 rows=204321.00 loops=1)
   Sort Key: amount
   Sort Method: external merge  Disk: 5008kB
   ->  Index Scan using big_orders_ordered_at_idx on big_orders  (cost=0.43..8157.49 rows=205901 width=14) (actual time=0.056..56.261 rows=204321.00 loops=1)
         Index Cond: (ordered_at >= '2025-06-01 00:00:00+00'::timestamp with time zone)
         Index Searches: 1
 Planning Time: 0.217 ms
 Execution Time: 223.101 ms
(8 rows)

SET
                                                                          QUERY PLAN                                                                          
--------------------------------------------------------------------------------------------------------------------------------------------------------------
 Sort  (cost=26329.89..26844.65 rows=205901 width=14) (actual time=147.403..152.139 rows=204321.00 loops=1)
   Sort Key: amount
   Sort Method: quicksort  Memory: 12530kB
   ->  Index Scan using big_orders_ordered_at_idx on big_orders  (cost=0.43..8157.49 rows=205901 width=14) (actual time=0.019..36.199 rows=204321.00 loops=1)
         Index Cond: (ordered_at >= '2025-06-01 00:00:00+00'::timestamp with time zone)
         Index Searches: 1
 Planning Time: 0.075 ms
 Execution Time: 168.283 ms
(8 rows)

RESET
                                                                           QUERY PLAN                                                                           
----------------------------------------------------------------------------------------------------------------------------------------------------------------
 Limit  (cost=0.47..0.88 rows=5 width=51) (actual time=0.091..0.092 rows=5.00 loops=1)
   ->  Incremental Sort  (cost=0.47..163452.17 rows=2000000 width=51) (actual time=0.090..0.091 rows=5.00 loops=1)
         Sort Key: ordered_at, amount
         Presorted Key: ordered_at
         Full-sort Groups: 1  Sort Method: quicksort  Average Memory: 25kB  Peak Memory: 25kB
         ->  Index Scan using big_orders_ordered_at_idx on big_orders  (cost=0.43..73452.17 rows=2000000 width=51) (actual time=0.036..0.037 rows=6.00 loops=1)
               Index Searches: 1
 Planning Time: 0.064 ms
 Execution Time: 0.116 ms
(9 rows)
```

- **top-N heapsort**: with `LIMIT n` a sort keeps only the best `n` rows in a heap, using 26 kB instead of sorting 2 million rows in memory. It still has to read every row.
- **external merge Disk: 5008kB**: the sort did not fit in `work_mem` (4 MB) and spilled to temporary files. With `work_mem = 64MB` it became an in-memory quicksort. Spilling is not always slow (sequential temp I/O, OS cache), but `Disk:` lines in hot queries are a reason to look at `work_mem` or at reducing the rows sorted.
- **Incremental Sort**: the input is already sorted on a prefix of the sort key (`Presorted Key: ordered_at`), so only groups of equal `ordered_at` need sorting. Combined with `LIMIT` it stops after the first groups.

### 11.4 Aggregation

`HashAggregate` builds a hash table of groups (unordered output); `GroupAggregate` needs input sorted by the group key and emits one group at a time (low memory, ordered output); `MixedAggregate` serves `GROUPING SETS`/`ROLLUP`.

```sql
EXPLAIN (ANALYZE, BUFFERS OFF) SELECT customer_id, count(*), sum(amount) FROM big_orders GROUP BY customer_id;
SET work_mem = '64MB';
EXPLAIN (ANALYZE, BUFFERS OFF) SELECT customer_id, count(*), sum(amount) FROM big_orders GROUP BY customer_id;
RESET work_mem;
EXPLAIN (ANALYZE, BUFFERS OFF) SELECT customer_id % 100000 AS bucket, count(*), sum(amount) FROM big_orders GROUP BY 1;
```

```text
                                                                                 QUERY PLAN                                                                                 
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 GroupAggregate  (cost=0.43..126601.26 rows=192067 width=44) (actual time=0.059..615.738 rows=199993.00 loops=1)
   Group Key: customer_id
   ->  Index Only Scan using big_orders_cust_date_incl_idx on big_orders  (cost=0.43..109200.43 rows=2000000 width=10) (actual time=0.045..291.903 rows=2000000.00 loops=1)
         Heap Fetches: 0
         Index Searches: 1
 Planning Time: 1.238 ms
 Execution Time: 619.427 ms
(7 rows)

SET
                                                          QUERY PLAN                                                           
-------------------------------------------------------------------------------------------------------------------------------
 HashAggregate  (cost=51817.00..54217.84 rows=192067 width=44) (actual time=1055.086..1138.794 rows=199993.00 loops=1)
   Group Key: customer_id
   Batches: 1  Memory Usage: 77841kB
   ->  Seq Scan on big_orders  (cost=0.00..36817.00 rows=2000000 width=10) (actual time=0.155..76.179 rows=2000000.00 loops=1)
 Planning Time: 0.067 ms
 Execution Time: 1145.064 ms
(6 rows)

RESET
                                                           QUERY PLAN                                                           
--------------------------------------------------------------------------------------------------------------------------------
 HashAggregate  (cost=174942.00..197354.26 rows=192067 width=44) (actual time=747.200..1283.466 rows=100000.00 loops=1)
   Group Key: (customer_id % 100000)
   Planned Partitions: 8  Batches: 9  Memory Usage: 8273kB  Disk Usage: 48456kB
   ->  Seq Scan on big_orders  (cost=0.00..41817.00 rows=2000000 width=10) (actual time=0.137..187.362 rows=2000000.00 loops=1)
 Planning Time: 1.608 ms
 Execution Time: 1289.519 ms
(6 rows)
```

1. With the default 4 MB `work_mem`, 200,000 groups would not fit in a hash table, so the planner read the covering index in `customer_id` order and aggregated group by group.
2. With 64 MB it chose a HashAggregate (78 MB used; the limit is `work_mem x hash_mem_multiplier` = 128 MB). It was estimated cheaper but was actually slower here: cost estimates are models, not measurements.
3. Grouping by an expression no index provides, with too little memory: the hash aggregate **spilled** (`Batches: 9`, `Disk Usage: 48456kB`). PostgreSQL 13+ spills gracefully instead of exceeding memory.

Parallel aggregation splits the work into `Partial` and `Finalize` steps, as in [section 10.3](#103-anatomy-of-a-real-plan) and here (parallelism enabled again):

```sql
RESET max_parallel_workers_per_gather;
EXPLAIN (ANALYZE, BUFFERS OFF) SELECT status, count(*), avg(amount) FROM big_orders GROUP BY status;
```

```text
                                                                       QUERY PLAN                                                                       
--------------------------------------------------------------------------------------------------------------------------------------------------------
 Finalize GroupAggregate  (cost=32400.42..32401.34 rows=3 width=49) (actual time=227.458..230.868 rows=3.00 loops=1)
   Group Key: status
   ->  Gather Merge  (cost=32400.42..32401.23 rows=7 width=49) (actual time=227.444..230.848 rows=9.00 loops=1)
         Workers Planned: 2
         Workers Launched: 2
         ->  Sort  (cost=31400.39..31400.40 rows=3 width=49) (actual time=220.263..220.264 rows=3.00 loops=3)
               Sort Key: status
               Sort Method: quicksort  Memory: 25kB
               Worker 0:  Sort Method: quicksort  Memory: 25kB
               Worker 1:  Sort Method: quicksort  Memory: 25kB
               ->  Partial HashAggregate  (cost=31400.33..31400.37 rows=3 width=49) (actual time=220.199..220.201 rows=3.00 loops=3)
                     Group Key: status
                     Batches: 1  Memory Usage: 32kB
                     Worker 0:  Batches: 1  Memory Usage: 32kB
                     Worker 1:  Batches: 1  Memory Usage: 32kB
                     ->  Parallel Seq Scan on big_orders  (cost=0.00..25150.33 rows=833333 width=15) (actual time=0.057..28.796 rows=666666.67 loops=3)
 Planning Time: 0.288 ms
 Execution Time: 230.978 ms
(18 rows)
```

### 11.5 Gather and parallel query

`Gather` and `Gather Merge` (which preserves sort order) collect rows from parallel workers. Below them, `Parallel Seq Scan`, `Parallel Index Scan`, `Parallel Bitmap Heap Scan`, `Parallel Hash` and `Parallel Append` divide the work. `Workers Planned` versus `Workers Launched` shows whether enough background workers were available (`max_parallel_workers`, `max_worker_processes`). Parallelism is considered only for tables above `min_parallel_table_scan_size` (8 MB), is limited per query by `max_parallel_workers_per_gather` (default 2), and is not used for statements that write data or lock rows (exceptions: `CREATE TABLE AS`, `SELECT INTO`, `REFRESH MATERIALIZED VIEW`; `CREATE INDEX` has its own parallel build). It helps big scans and aggregations; it does nothing for OLTP lookups.

### 11.6 Memoize

`Memoize` (PostgreSQL 14+) caches the results of the inner side of a nested loop by parameter value. It pays off when the outer side repeats the same join keys many times. A table of 500,000 order lines referencing only 300 distinct catalog items:

```sql
SET max_parallel_workers_per_gather = 0;
CREATE TABLE order_lines AS
SELECT g AS line_id, 1 + (g % 2000000) AS order_id, 1 + (g * 7) % 300 AS item_id, 1 + g % 3 AS qty
FROM generate_series(1, 500000) g;
ANALYZE order_lines;
EXPLAIN (ANALYZE, BUFFERS OFF)
SELECT l.line_id, c.title
FROM order_lines l JOIN catalog c ON c.item_id = l.item_id
WHERE l.line_id <= 20000;
```

```text
                                                                QUERY PLAN                                                                
------------------------------------------------------------------------------------------------------------------------------------------
 Nested Loop  (cost=0.43..10007.18 rows=19474 width=24) (actual time=0.113..38.497 rows=20000.00 loops=1)
   ->  Seq Scan on order_lines l  (cost=0.00..9002.00 rows=19474 width=8) (actual time=0.073..32.353 rows=20000.00 loops=1)
         Filter: (line_id <= 20000)
         Rows Removed by Filter: 480000
   ->  Memoize  (cost=0.43..1.73 rows=1 width=24) (actual time=0.000..0.000 rows=1.00 loops=20000)
         Cache Key: l.item_id
         Cache Mode: logical
         Estimates: capacity=300 distinct keys=300 lookups=19474 hit percent=98.46%
         Hits: 19700  Misses: 300  Evictions: 0  Overflows: 0  Memory Usage: 36kB
         ->  Index Scan using catalog_pkey on catalog c  (cost=0.42..1.72 rows=1 width=24) (actual time=0.001..0.001 rows=1.00 loops=300)
               Index Cond: (item_id = l.item_id)
               Index Searches: 300
 Planning Time: 1.016 ms
 Execution Time: 38.895 ms
(14 rows)
```

20,000 outer rows, but the index was probed only 300 times (`loops=300`); the other 19,700 lookups were cache hits. The `Estimates:` line (the planner's expectations, printed next to the actual hit counts in recent versions) shows the planner predicted the 98% hit rate from `n_distinct` of `item_id`. If `n_distinct` is badly underestimated, Memoize can be chosen for a join where it mostly misses; `enable_memoize = off` is the diagnostic switch.

### 11.7 Other nodes you will meet

| Node | Meaning |
|---|---|
| Limit | stops pulling rows after `n`; makes cheap-startup plans attractive |
| Materialize | stores the child's output so a nested loop can rescan it cheaply |
| Append / Merge Append | concatenates results (`UNION ALL`, partitions); Merge Append keeps sort order |
| Unique | removes adjacent duplicates from sorted input (`DISTINCT`, `UNION`) |
| SetOp / HashSetOp | `INTERSECT`, `EXCEPT` |
| WindowAgg | window functions (needs input sorted by `PARTITION BY`/`ORDER BY`) |
| SubPlan / InitPlan | a subquery executed per row (SubPlan, watch `loops`) or once (InitPlan) |
| Hash Semi Join / Anti Join | `EXISTS` / `NOT EXISTS` (and `IN` / `NOT IN` where provably equivalent) |
| LockRows | `SELECT ... FOR UPDATE` |
| ModifyTable (`Insert on`, `Update on`, `Delete on`, `Merge on`) | the write itself; triggers and FK checks appear as `Trigger ...: time=` lines |
| Result with `One-Time Filter: false` | the planner proved no rows can match |

---
## 12. Statistics and row estimates

### 12.1 What ANALYZE collects

`ANALYZE` (run automatically by autovacuum, or manually) reads a random sample of `300 x default_statistics_target` rows (30,000 by default) and stores per-column statistics in `pg_statistic`, readable through the `pg_stats` view:

| `pg_stats` column | Meaning | Used for |
|---|---|---|
| `null_frac` | fraction of NULLs | `IS NULL`, outer joins |
| `avg_width` | average width in bytes | memory estimates (hash, sort) |
| `n_distinct` | number of distinct values; negative = fraction of rows (-1 = all distinct) | `=` on non-MCV values, `GROUP BY`, join estimates |
| `most_common_vals` / `most_common_freqs` | MCV list and frequencies | `=` and `IN` on frequent values, skew |
| `histogram_bounds` | equal-population buckets of the non-MCV values | ranges `<`, `>`, `BETWEEN` |
| `correlation` | physical order vs logical order (-1..1) | cost of index range scans, BRIN usefulness |
| `most_common_elems`, `elem_count_histogram` | for arrays and `tsvector` | `@>`, `&&`, `@@` |
| `range_*` columns | for range types | `&&`, `@>` on ranges |

```sql
SELECT attname, null_frac, avg_width, n_distinct, most_common_vals, most_common_freqs, correlation
FROM pg_stats WHERE tablename = 'big_customers' AND attname IN ('country','tier');
SELECT attname, n_distinct, array_length(histogram_bounds,1) AS hist_buckets,
       (histogram_bounds::text::text[])[1:3] AS first_bounds
FROM pg_stats WHERE tablename = 'big_orders' AND attname IN ('customer_id','amount', 'ordered_at');
```

```text
 attname | null_frac | avg_width | n_distinct |        most_common_vals         |                                           most_common_freqs                                           | correlation 
---------+-----------+-----------+------------+---------------------------------+-------------------------------------------------------------------------------------------------------+-------------
 tier    |         0 |         6 |          3 | {basic,silver,gold}             | {0.9004,0.09043334,0.009166666}                                                                       |  0.82120156
 country |         0 |         3 |         10 | {PT,US,FR,NL,CZ,IT,SE,ES,DE,GB} | {0.1022,0.10096667,0.10086667,0.1003,0.09993333,0.0996,0.09926666,0.099133335,0.098966666,0.09876667} |  0.10578497
(2 rows)

   attname   | n_distinct | hist_buckets |                                           first_bounds                                           
-------------+------------+--------------+--------------------------------------------------------------------------------------------------
 customer_id |     184548 |          101 | {3,2026,3910}
 ordered_at  |         -1 |          101 | {"2022-01-01 00:21:07.927044+00","2022-01-14 23:40:26.028117+00","2022-01-27 19:36:16.30994+00"}
 amount      |      48715 |          101 | {5.02,10.09,14.91}
(3 rows)
```

How the planner uses these:

- `tier = 'gold'`: `gold` is in the MCV list with frequency 0.00917, so the estimate is 0.00917 x 200,000 = 1,833 (we saw this in [section 10.2](#102-cost-units-and-how-a-cost-is-computed)). The sample frequency is a little off from the true 1%: sampling error.
- `customer_id = 4242`: not an MCV (no value is common), so the estimate is roughly (1 - null_frac - sum of MCV freqs) / (n_distinct - number of MCVs) x rows = 2,000,000 / 184,548, about 11. The plans in [section 4](#4-which-predicates-a-b-tree-can-use) indeed said `rows=11`.
- `amount BETWEEN 100 AND 200`: count how many of the 100 histogram buckets the range spans (interpolating inside partial buckets).
- `n_distinct` of `customer_id` was estimated as 184,548; the true value is 199,993. Distinct-count estimation from a sample is notoriously hard; for big tables it is often off by a factor of several.

When the planner has no statistics for an expression it falls back to hard-coded defaults: 0.5% for `expr = constant`, 33% for `expr < constant`, which is why `rows=1000` (0.5% of 200,000) appeared for `lower(email) = ...` before the expression index was analysed, and `rows=10000` for `extract(year FROM ordered_at) = 2024` in [section 13](#13-sargable-predicates-and-common-causes-of-bad-plans).

### 12.2 Tuning statistics per column

More buckets and MCVs mean better estimates for skewed or large columns, at the cost of slower `ANALYZE` and slightly slower planning:

```sql
SELECT count(DISTINCT customer_id) FROM big_orders;
ALTER TABLE big_orders ALTER COLUMN customer_id SET STATISTICS 1000;
ANALYZE big_orders (customer_id);
SELECT n_distinct, array_length(histogram_bounds, 1) AS hist_bounds
FROM pg_stats WHERE tablename='big_orders' AND attname='customer_id';
```

```text
 count  
--------
 199993
(1 row)

ALTER TABLE
ANALYZE
 n_distinct | hist_bounds 
------------+-------------
     191765 |        1001
(1 row)
```

A ten times larger sample brought `n_distinct` closer (191,765). When you know the answer better than the sampler, override it. `n_distinct` accepts an absolute number or a negative fraction of the row count, which stays correct as the table grows:

```sql
ALTER TABLE big_orders ALTER COLUMN customer_id SET STATISTICS -1;   -- back to default_statistics_target
ALTER TABLE big_orders ALTER COLUMN customer_id SET (n_distinct = -0.1);
ANALYZE big_orders (customer_id);
SELECT n_distinct FROM pg_stats WHERE tablename='big_orders' AND attname='customer_id';
ALTER TABLE big_orders ALTER COLUMN customer_id RESET (n_distinct);
ANALYZE big_orders;
```

```text
ALTER TABLE
ALTER TABLE
ANALYZE
 n_distinct 
------------
       -0.1
(1 row)

ALTER TABLE
ANALYZE
```

(-0.1 = "one distinct value per 10 rows", which is right for this table; it was reset afterwards to keep later examples comparable.)

### 12.3 Stale statistics

Autovacuum re-analyses a table after `autovacuum_analyze_threshold + autovacuum_analyze_scale_factor x reltuples` rows changed (50 + 10% by default). Between runs, or right after a bulk load in the same transaction, the statistics describe the old data. A bulk change that makes `pending` 20 times more common, planned with the old statistics (rolled back afterwards):

```sql
BEGIN;
UPDATE big_orders SET status = 'pending' WHERE ordered_at >= '2025-01-01';
EXPLAIN (ANALYZE, BUFFERS OFF, TIMING OFF) SELECT count(*) FROM big_orders WHERE status = 'pending';
ROLLBACK;
```

```text
BEGIN
UPDATE 421761
                                                                QUERY PLAN                                                                
------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=779.74..779.75 rows=1 width=8) (actual rows=1.00 loops=1)
   ->  Index Only Scan using big_orders_pending_idx on big_orders  (cost=0.42..716.00 rows=25495 width=0) (actual rows=437527.00 loops=1)
         Heap Fetches: 426978
         Index Searches: 1
 Planning Time: 0.412 ms
 Execution Time: 221.841 ms
(6 rows)
```

Estimated 25,495 rows, actual 437,527: a 17x underestimate, and an "index-only" scan that fetched 427,000 heap tuples. If this count fed a join, the planner would have picked a nested loop for 437,000 outer rows. **Run `ANALYZE` explicitly after bulk loads, big deletes or large updates**, especially inside ETL jobs that query the data right afterwards (autovacuum cannot analyse uncommitted data anyway). `pg_stat_user_tables` shows when tables were last analysed and how many rows changed since:

```sql
SELECT relname, n_live_tup, n_dead_tup, n_mod_since_analyze, last_analyze IS NOT NULL AS manual, last_autoanalyze IS NOT NULL AS auto
FROM pg_stat_user_tables WHERE relname IN ('big_orders','big_customers','catalog') ORDER BY 1;
```

```text
    relname    | n_live_tup | n_dead_tup | n_mod_since_analyze | manual | auto 
---------------+------------+------------+---------------------+--------+------
 big_customers |     200000 |       1000 |                   0 | t      | f
 big_orders    |    2000000 |          0 |                   0 | t      | f
 catalog       |     300000 |          0 |                   0 | t      | f
(3 rows)
```

(The 1,000 dead tuples in `big_customers` are left over from the rolled-back `UPDATE` in [section 10.4](#104-explain-options).)

### 12.4 Correlated columns and extended statistics

The planner assumes that conditions on different columns are **independent** and multiplies their selectivities. Real data is full of correlations (city determines country, model determines brand), and the independence assumption then underestimates `AND` conditions and overestimates `GROUP BY` cardinalities. Three examples on `big_customers`, where `city` determines `country` and every `gold` customer is Italian:

```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE, BUFFERS OFF, TIMING OFF) SELECT * FROM big_customers WHERE country = 'IT' AND tier = 'gold';
EXPLAIN (ANALYZE, BUFFERS OFF, TIMING OFF) SELECT * FROM big_customers WHERE city = 'City 42' AND country = 'DE';
EXPLAIN (ANALYZE, BUFFERS OFF, TIMING OFF) SELECT city, country, count(*) FROM big_customers GROUP BY city, country;
```

```text
                                           QUERY PLAN                                            
-------------------------------------------------------------------------------------------------
 Seq Scan on big_customers  (cost=0.00..5086.55 rows=183 width=51) (actual rows=2000.00 loops=1)
   Filter: ((country = 'IT'::bpchar) AND (tier = 'gold'::text))
   Rows Removed by Filter: 198000
 Planning Time: 1.130 ms
 Execution Time: 18.506 ms
(5 rows)

                                                         QUERY PLAN                                                          
-----------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_customers  (cost=11.43..1017.85 rows=40 width=51) (actual rows=400.00 loops=1)
   Recheck Cond: (city = 'City 42'::text)
   Filter: (country = 'DE'::bpchar)
   Heap Blocks: exact=402
   ->  Bitmap Index Scan on big_customers_city_created_idx  (cost=0.00..11.42 rows=400 width=0) (actual rows=402.00 loops=1)
         Index Cond: (city = 'City 42'::text)
         Index Searches: 1
 Planning Time: 0.129 ms
 Execution Time: 0.545 ms
(9 rows)

                                                 QUERY PLAN                                                 
------------------------------------------------------------------------------------------------------------
 HashAggregate  (cost=5588.98..5638.98 rows=5000 width=19) (actual rows=500.00 loops=1)
   Group Key: city, country
   Batches: 1  Memory Usage: 185kB
   ->  Seq Scan on big_customers  (cost=0.00..4081.70 rows=200970 width=11) (actual rows=200000.00 loops=1)
 Planning Time: 0.320 ms
 Execution Time: 51.015 ms
(6 rows)
```

- `country = 'IT' AND tier = 'gold'`: 10% x 0.9% gives 183; the truth is 2,000 (11x under).
- `city = 'City 42' AND country = 'DE'`: 400 x 10% gives 40; the truth is 400 (10x under).
- `GROUP BY city, country`: 500 x 10 gives 5,000 groups; there are 500 (10x over). Overestimated group counts make hash aggregates look too big and push the planner towards sorting.

`CREATE STATISTICS` teaches the planner about such relationships. Three kinds:

- `dependencies`: functional dependencies between columns (`city -> country`), used for `=` conditions;
- `ndistinct`: distinct counts of column combinations, used for `GROUP BY` and `DISTINCT`;
- `mcv`: a multi-column most-common-values list, the most precise for combinations of specific values, also for non-equality conditions.

They can also be defined on expressions (PostgreSQL 14+). They are populated by the next `ANALYZE`:

```sql
VACUUM big_customers;
CREATE STATISTICS big_customers_geo_stats (dependencies, ndistinct) ON city, country FROM big_customers;
CREATE STATISTICS big_customers_tier_stats (mcv) ON country, tier FROM big_customers;
ANALYZE big_customers;
EXPLAIN (ANALYZE, BUFFERS OFF, TIMING OFF) SELECT * FROM big_customers WHERE country = 'IT' AND tier = 'gold';
EXPLAIN (ANALYZE, BUFFERS OFF, TIMING OFF) SELECT * FROM big_customers WHERE city = 'City 42' AND country = 'DE';
EXPLAIN (ANALYZE, BUFFERS OFF, TIMING OFF) SELECT city, country, count(*) FROM big_customers GROUP BY city, country;
SELECT statistics_name, attnames, kinds, n_distinct, dependencies
FROM pg_stats_ext WHERE statistics_name = 'big_customers_geo_stats';
```

```text
                                            QUERY PLAN                                            
--------------------------------------------------------------------------------------------------
 Seq Scan on big_customers  (cost=0.00..5072.00 rows=2107 width=51) (actual rows=2000.00 loops=1)
   Filter: ((country = 'IT'::bpchar) AND (tier = 'gold'::text))
   Rows Removed by Filter: 198000
 Planning Time: 0.548 ms
 Execution Time: 16.384 ms
(5 rows)

                                                         QUERY PLAN                                                          
-----------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_customers  (cost=11.50..1015.78 rows=398 width=51) (actual rows=400.00 loops=1)
   Recheck Cond: (city = 'City 42'::text)
   Filter: (country = 'DE'::bpchar)
   Heap Blocks: exact=402
   ->  Bitmap Index Scan on big_customers_city_created_idx  (cost=0.00..11.40 rows=398 width=0) (actual rows=402.00 loops=1)
         Index Cond: (city = 'City 42'::text)
         Index Searches: 1
 Planning Time: 0.073 ms
 Execution Time: 0.597 ms
(9 rows)

                                                 QUERY PLAN                                                 
------------------------------------------------------------------------------------------------------------
 HashAggregate  (cost=5572.00..5577.00 rows=500 width=19) (actual rows=500.00 loops=1)
   Group Key: city, country
   Batches: 1  Memory Usage: 73kB
   ->  Seq Scan on big_customers  (cost=0.00..4072.00 rows=200000 width=11) (actual rows=200000.00 loops=1)
 Planning Time: 0.272 ms
 Execution Time: 53.284 ms
(6 rows)

     statistics_name     |    attnames    | kinds |                 n_distinct                 |                        dependencies                        
-------------------------+----------------+-------+--------------------------------------------+------------------------------------------------------------
 big_customers_geo_stats | {country,city} | {d,f} | [{"attributes": [3, 4], "ndistinct": 500}] | [{"attributes": [4], "dependency": 3, "degree": 1.000000}]
(1 row)
```

All three estimates are now within a few percent. The dependency entry says "attribute 4 (`city`) determines attribute 3 (`country`) with degree 1.0", i.e. always. Extended statistics are cheap; add them whenever `EXPLAIN ANALYZE` shows a multi-column misestimate on columns you know to be related. They work within one table only: correlations across a join are not modelled.

MySQL's counterparts are index statistics (`ANALYZE TABLE`, persistent stats sampled over `innodb_stats_persistent_sample_pages` pages) and **histograms** for non-indexed columns ([section 17.5](#175-statistics-and-histograms)). SQLite uses `ANALYZE` to fill `sqlite_stat1` ([section 18](#18-sqlite)).

---

## 13. Sargable predicates and common causes of bad plans

A predicate is **sargable** ("Search ARGument ABLE") when the database can use it to navigate an index: the indexed column appears alone on one side of a comparison operator the index supports, compared with a value that is known when the scan starts. Rewriting non-sargable predicates is the cheapest optimisation there is.

### 13.1 Functions and arithmetic on the column

```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE, BUFFERS OFF, TIMING OFF) SELECT count(*) FROM big_orders WHERE extract(year FROM ordered_at) = 2024;
EXPLAIN (ANALYZE, BUFFERS OFF, TIMING OFF) SELECT count(*) FROM big_orders WHERE ordered_at >= '2024-01-01' AND ordered_at < '2025-01-01';
```

```text
                                               QUERY PLAN                                               
--------------------------------------------------------------------------------------------------------
 Aggregate  (cost=46842.00..46842.01 rows=1 width=8) (actual rows=1.00 loops=1)
   ->  Seq Scan on big_orders  (cost=0.00..46817.00 rows=10000 width=0) (actual rows=527040.00 loops=1)
         Filter: (EXTRACT(year FROM ordered_at) = '2024'::numeric)
         Rows Removed by Filter: 1472960
 Planning Time: 0.937 ms
 Execution Time: 527.504 ms
(6 rows)

                                                                           QUERY PLAN                                                                           
----------------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=18737.94..18737.95 rows=1 width=8) (actual rows=1.00 loops=1)
   ->  Index Only Scan using big_orders_ordered_at_idx on big_orders  (cost=0.43..17428.89 rows=523623 width=0) (actual rows=527040.00 loops=1)
         Index Cond: ((ordered_at >= '2024-01-01 00:00:00+00'::timestamp with time zone) AND (ordered_at < '2025-01-01 00:00:00+00'::timestamp with time zone))
         Heap Fetches: 0
         Index Searches: 1
 Planning Time: 0.123 ms
 Execution Time: 60.189 ms
(7 rows)
```

Same result, 9 times faster, and the estimate went from a default guess (10,000) to an accurate 523,623 because a range on a column can use its histogram. The function version must compute `extract()` for 2 million rows and cannot use the index on `ordered_at`. General rewrites:

| Non-sargable | Sargable |
|---|---|
| `extract(year FROM ts) = 2024` | `ts >= '2024-01-01' AND ts < '2025-01-01'` |
| `date_trunc('day', ts) = '2026-03-01'` | `ts >= '2026-03-01' AND ts < '2026-03-02'` |
| `ts::date = current_date` | `ts >= current_date AND ts < current_date + 1` |
| `amount * 1.22 > 100` | `amount > 100 / 1.22` |
| `customer_id + 0 = 42` | `customer_id = 42` |
| `lower(email) = 'x'` | keep it, and add an index on `lower(email)` (or use a `citext`/nondeterministic collation column) |
| `coalesce(col, 0) = 5` | `col = 5` (when 5 is not the substitute value) |
| `substr(code, 1, 3) = 'ABC'` | `code LIKE 'ABC%'` (with pattern ops or C collation) |
| `col || '' = 'x'`, `col::text = '42'` | compare the column with a value of its own type |

Use half-open ranges (`>= start AND < next_start`) for time periods: they work for every precision, never double-count the boundary, and need no `23:59:59.999` tricks. `BETWEEN` includes both ends, which is wrong for timestamps.

### 13.2 Implicit casts and type mismatches

Comparing a column with a value of a different type makes the database convert one side. If it converts the **column**, the index on it is useless:

```sql
EXPLAIN SELECT * FROM big_customers WHERE customer_id = 42.0;
EXPLAIN SELECT * FROM big_customers WHERE customer_id = '42';
EXPLAIN SELECT * FROM big_customers WHERE customer_id::text = '42';
```

```text
                             QUERY PLAN                             
--------------------------------------------------------------------
 Seq Scan on big_customers  (cost=0.00..5072.00 rows=1000 width=51)
   Filter: ((customer_id)::numeric = 42.0)
(2 rows)

                                       QUERY PLAN                                        
-----------------------------------------------------------------------------------------
 Index Scan using big_customers_pkey on big_customers  (cost=0.42..8.44 rows=1 width=51)
   Index Cond: (customer_id = 42)
(2 rows)

                             QUERY PLAN                             
--------------------------------------------------------------------
 Seq Scan on big_customers  (cost=0.00..5572.00 rows=1000 width=51)
   Filter: ((customer_id)::text = '42'::text)
(2 rows)
```

- `42.0` is a `numeric` literal; there is no `integer = numeric` operator in the B-tree's operator family, so the integer column is cast to numeric for every row.
- `'42'` is an untyped literal and is resolved to the column's type: fine.
- An explicit cast on the column always defeats the index.

The dangerous case in practice is application parameters bound with the wrong type, such as a driver sending a `numeric` or `text` parameter for an integer column, or a `varchar` parameter for a `char` column, or a `timestamp` (without time zone) for a `timestamptz` column (which still works, but through a time zone-dependent conversion). MySQL is even more permissive and will silently compare a string column with a number by converting every row; see [section 17.4](#174-implicit-conversions-functional-indexes-descending-indexes). Check the `Filter`/`Index Cond` line for unexpected casts.

### 13.3 OR versus UNION

Within one table, `OR` on indexed columns becomes a BitmapOr ([section 8.1](#81-several-single-column-indexes-bitmapand-and-bitmapor)), and several `OR`ed equalities on the same column are merged into one `= ANY` (PostgreSQL 18+):

```sql
EXPLAIN SELECT * FROM big_customers WHERE customer_id = 1 OR customer_id = 2 OR customer_id = 3;
```

```text
                                        QUERY PLAN                                        
------------------------------------------------------------------------------------------
 Index Scan using big_customers_pkey on big_customers  (cost=0.42..17.31 rows=3 width=51)
   Index Cond: (customer_id = ANY ('{1,2,3}'::integer[]))
(2 rows)
```

But an `OR` whose branches refer to **different tables of a join** cannot be pushed down to either table: each table might produce rows that match only through the other branch, so the join must be computed in full and filtered afterwards:

```sql
EXPLAIN (ANALYZE, BUFFERS OFF, TIMING OFF)
SELECT o.order_id, o.customer_id FROM big_orders o JOIN big_customers c USING (customer_id)
WHERE c.email = 'user42@example.com' OR o.order_id = 77;
```

```text
                                                     QUERY PLAN                                                     
--------------------------------------------------------------------------------------------------------------------
 Hash Join  (cost=7940.00..70907.00 rows=11 width=12) (actual rows=11.00 loops=1)
   Hash Cond: (o.customer_id = c.customer_id)
   Join Filter: ((c.email = 'user42@example.com'::text) OR (o.order_id = 77))
   Rows Removed by Join Filter: 1999989
   ->  Seq Scan on big_orders o  (cost=0.00..36817.00 rows=2000000 width=12) (actual rows=2000000.00 loops=1)
   ->  Hash  (cost=4072.00..4072.00 rows=200000 width=26) (actual rows=200000.00 loops=1)
         Buckets: 131072  Batches: 2  Memory Usage: 6736kB
         ->  Seq Scan on big_customers c  (cost=0.00..4072.00 rows=200000 width=26) (actual rows=200000.00 loops=1)
 Planning Time: 0.682 ms
 Execution Time: 866.128 ms
(10 rows)
```

Splitting it into a `UNION` gives each branch its own indexable condition:

```sql
EXPLAIN (ANALYZE, BUFFERS OFF, TIMING OFF)
SELECT o.order_id, o.customer_id FROM big_orders o JOIN big_customers c USING (customer_id)
WHERE c.email = 'user42@example.com'
UNION
SELECT o.order_id, o.customer_id FROM big_orders o JOIN big_customers c USING (customer_id)
WHERE o.order_id = 77;
```

```text
                                                                        QUERY PLAN                                                                        
----------------------------------------------------------------------------------------------------------------------------------------------------------
 Unique  (cost=69.56..69.65 rows=11 width=12) (actual rows=11.00 loops=1)
   ->  Sort  (cost=69.56..69.59 rows=11 width=12) (actual rows=11.00 loops=1)
         Sort Key: o.order_id, o.customer_id
         Sort Method: quicksort  Memory: 25kB
         ->  Append  (cost=4.93..69.37 rows=11 width=12) (actual rows=11.00 loops=1)
               ->  Nested Loop  (cost=4.93..52.44 rows=10 width=12) (actual rows=10.00 loops=1)
                     ->  Index Scan using big_customers_email_pattern_idx on big_customers c  (cost=0.42..8.44 rows=1 width=4) (actual rows=1.00 loops=1)
                           Index Cond: (email = 'user42@example.com'::text)
                           Index Searches: 1
                     ->  Bitmap Heap Scan on big_orders o  (cost=4.51..43.90 rows=10 width=12) (actual rows=10.00 loops=1)
                           Recheck Cond: (c.customer_id = customer_id)
                           Heap Blocks: exact=10
                           ->  Bitmap Index Scan on big_orders_cust_date_incl_idx  (cost=0.00..4.50 rows=10 width=0) (actual rows=10.00 loops=1)
                                 Index Cond: (customer_id = c.customer_id)
                                 Index Searches: 1
               ->  Nested Loop  (cost=0.85..16.88 rows=1 width=12) (actual rows=1.00 loops=1)
                     ->  Index Scan using big_orders_pkey on big_orders o_1  (cost=0.43..8.45 rows=1 width=12) (actual rows=1.00 loops=1)
                           Index Cond: (order_id = 77)
                           Index Searches: 1
                     ->  Index Only Scan using big_customers_pkey on big_customers c_1  (cost=0.42..8.44 rows=1 width=4) (actual rows=1.00 loops=1)
                           Index Cond: (customer_id = o_1.customer_id)
                           Heap Fetches: 0
                           Index Searches: 1
 Planning Time: 0.553 ms
 Execution Time: 0.562 ms
(25 rows)
```

866 ms to 0.6 ms. `UNION` (not `UNION ALL`) removes rows matched by both branches, which preserves the semantics of `OR` as long as the selected columns identify a row (include the key). The same rewrite helps when an `OR` mixes an indexed and a non-indexed column on one table, and when `OR` prevents an ordered index scan for `ORDER BY ... LIMIT`.

### 13.4 Leading wildcards, negations, and other non-sargable shapes

- `LIKE '%abc'` / `'%abc%'`: B-tree unusable; use a trigram index ([section 5.3](#53-gin-inverted-indexes-for-multi-valued-data)), full-text search, or for suffix searches an expression index on `reverse(col)` queried with `reverse(col) LIKE 'cba%'`.
- `col <> x`, `NOT IN (...)`, `NOT LIKE`: they match most of the table, so an index rarely helps anyway. If the complement is small (`status <> 'delivered'`), rewrite as `status IN ('pending', 'cancelled')` or use a partial index `WHERE status <> 'delivered'`.
- `NOT IN (subquery)` is also semantically dangerous with NULLs and plans poorly; use `NOT EXISTS` (see [guide 03](03-joins-set-operations-and-subqueries.md)).
- Comparing two columns of the same table (`WHERE shipped_at > ordered_at + interval '2 days'`): not indexable as such; an expression index on `(shipped_at - ordered_at)` plus a matching predicate, or a stored generated column with an index, can serve it.
- Optional filters written as `WHERE (col = $1 OR $1 IS NULL)`: one generic plan must serve both cases, so it usually scans. Build the SQL dynamically with only the filters actually supplied.

### 13.5 Common causes of bad plans

| Cause | How it shows in EXPLAIN ANALYZE | Fix |
|---|---|---|
| Stale statistics after bulk changes | estimate far off on a simple single-column filter | `ANALYZE`; tune autovacuum analyze thresholds for the table |
| Correlated columns | `AND` of conditions underestimated, `GROUP BY` overestimated | `CREATE STATISTICS` (dependencies, ndistinct, mcv) |
| Non-sargable predicate | `Filter:` instead of `Index Cond:`, default estimates (0.5%, 33%) | rewrite the predicate or add an expression index |
| Type mismatch | cast on the column in the `Filter` line | bind parameters with the column's type |
| Generic plan for skewed parameter | same plan for rare and common values, `$1` in the plan | see below; `plan_cache_mode` |
| Underestimated join input | nested loop with huge `loops` on the inner side | fix the estimate at the lowest mismatched node |
| `work_mem` too small | `external merge Disk:`, hash `Batches: > 1`, lossy bitmap heap blocks | raise `work_mem` for that query/role |
| Cost settings not matching hardware | index scans avoided on SSD storage | `random_page_cost` around 1.1-2 on SSD |
| Missing index on a foreign key or join column | seq scans on the inner side of a join or on child tables during deletes | add the index |
| `LIMIT` with a rare filter | `Limit` over an ordered index scan with huge `Rows Removed by Filter` | multicolumn index (filter column, then order column) |
| Function with wrong `ROWS`/`COST` | estimated 1000 rows from a set-returning function | `ALTER FUNCTION ... ROWS n`; see [guide 12](12-views-functions-procedures-and-triggers.md) |

**Generic plans and skew.** Prepared statements (which most drivers and ORMs use) are planned with the actual parameter values ("custom plans") for the first five executions; after that PostgreSQL may switch to a cached **generic plan** if it is not estimated to be worse on average. For a skewed column the generic estimate is the average:

```sql
SET max_parallel_workers_per_gather = 0;
CREATE INDEX big_orders_status_idx ON big_orders (status);
PREPARE by_status(text) AS SELECT count(*) FROM big_orders WHERE status = $1;
EXPLAIN EXECUTE by_status('pending');
EXPLAIN EXECUTE by_status('delivered');
SET plan_cache_mode = force_generic_plan;
EXPLAIN EXECUTE by_status('pending');
DROP INDEX big_orders_status_idx;
```

```text
                                               QUERY PLAN                                                
---------------------------------------------------------------------------------------------------------
 Aggregate  (cost=473.77..473.78 rows=1 width=8)
   ->  Index Only Scan using big_orders_status_idx on big_orders  (cost=0.43..423.60 rows=20067 width=0)
         Index Cond: (status = 'pending'::text)
(3 rows)

                                                 QUERY PLAN                                                  
-------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=45020.43..45020.44 rows=1 width=8)
   ->  Index Only Scan using big_orders_status_idx on big_orders  (cost=0.43..40219.93 rows=1920200 width=0)
         Index Cond: (status = 'delivered'::text)
(3 rows)

                                                 QUERY PLAN                                                 
------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=15633.77..15633.78 rows=1 width=8)
   ->  Index Only Scan using big_orders_status_idx on big_orders  (cost=0.43..13967.10 rows=666667 width=0)
         Index Cond: (status = $1)
(3 rows)
```

The custom plans know `pending` is 20,067 rows and `delivered` 1.9 million; the generic plan assumes 1/3 of the table (`1 / n_distinct`) for any value. Here the plan shape happens to be the same, but in a join the difference decides between nested loop and hash join. `plan_cache_mode = force_custom_plan` (per session, role or function) makes PostgreSQL re-plan every execution, trading planning time for plan quality.

---

## 14. Pagination, N+1 queries and counting

### 14.1 OFFSET pagination versus keyset pagination

`LIMIT 20 OFFSET 1000000` must produce and throw away a million rows before returning 20, so page N costs O(N). To make the two strategies comparable, the single-column `ordered_at` index is replaced by one on `(ordered_at, order_id)`, which gives a unique, stable sort order (ties on `ordered_at` are broken by `order_id`):

```sql
CREATE INDEX big_orders_ordered_at_id_idx ON big_orders (ordered_at, order_id);
DROP INDEX big_orders_ordered_at_idx;
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE, BUFFERS) SELECT order_id, ordered_at, amount FROM big_orders
ORDER BY ordered_at DESC, order_id DESC LIMIT 20 OFFSET 1000000;
```

```text
                                                                                  QUERY PLAN                                                                                  
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Limit  (cost=49845.85..49846.85 rows=20 width=22) (actual time=191.913..191.918 rows=20.00 loops=1)
   Buffers: shared hit=13325
   ->  Index Scan Backward using big_orders_ordered_at_id_idx on big_orders  (cost=0.43..99691.28 rows=2000000 width=22) (actual time=0.025..174.940 rows=1000020.00 loops=1)
         Index Searches: 1
         Buffers: shared hit=13325
 Planning:
   Buffers: shared hit=155
 Planning Time: 0.993 ms
 Execution Time: 191.971 ms
(9 rows)
```

The index scan produced 1,000,020 rows and touched 13,325 pages to return 20. Page 1 of the same query costs well under a millisecond; page 50,000 costs 190 ms, and with more columns, joins or colder caches it gets much worse. OFFSET pagination also shows duplicates or skips rows when data is inserted or deleted between page requests.

**Keyset pagination** (also called the seek method or cursor pagination) remembers the sort key of the last row shown and asks for rows after it. The last row of a previous page was:

```sql
SELECT order_id, ordered_at, amount FROM big_orders ORDER BY ordered_at DESC, order_id DESC LIMIT 3 OFFSET 1000000;
```

```text
 order_id |          ordered_at           | amount 
----------+-------------------------------+--------
  1000000 | 2023-11-26 10:40:14.312411+00 | 254.94
   999999 | 2023-11-26 10:39:16.04152+00  |  95.56
   999998 | 2023-11-26 10:38:03.68853+00  | 273.58
(3 rows)
```

The next page starts strictly after `(ordered_at, order_id) = ('2023-11-26 10:38:03.68853+00', 999998)` in the descending order. A **row value comparison** expresses "after this position" in one sargable condition:

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT order_id, ordered_at, amount FROM big_orders
WHERE (ordered_at, order_id) < ('2023-11-26 10:38:03.68853+00', 999998)
ORDER BY ordered_at DESC, order_id DESC LIMIT 20;
SELECT order_id, ordered_at, amount FROM big_orders
WHERE (ordered_at, order_id) < ('2023-11-26 10:38:03.68853+00', 999998)
ORDER BY ordered_at DESC, order_id DESC LIMIT 3;
```

```text
                                                                              QUERY PLAN                                                                               
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Limit  (cost=0.43..1.77 rows=20 width=22) (actual time=0.028..0.032 rows=20.00 loops=1)
   Buffers: shared hit=3 read=1
   ->  Index Scan Backward using big_orders_ordered_at_id_idx on big_orders  (cost=0.43..67186.82 rows=1002669 width=22) (actual time=0.027..0.030 rows=20.00 loops=1)
         Index Cond: (ROW(ordered_at, order_id) < ROW('2023-11-26 10:38:03.68853+00'::timestamp with time zone, 999998))
         Index Searches: 1
         Buffers: shared hit=3 read=1
 Planning:
   Buffers: shared hit=15
 Planning Time: 0.193 ms
 Execution Time: 0.097 ms
(10 rows)

 order_id |          ordered_at           | amount 
----------+-------------------------------+--------
   999997 | 2023-11-26 10:37:20.674576+00 | 443.43
   999996 | 2023-11-26 10:36:21.169559+00 | 174.34
   999995 | 2023-11-26 10:35:24.081451+00 |  64.29
(3 rows)
```

4 buffers and 0.1 ms, for any page depth. Rules for keyset pagination:

- The sort key must be **unique**; add the primary key as the last column as a tie-breaker.
- There must be an index whose column order (and directions) match the `ORDER BY`.
- Use the row-value form `(a, b) < (x, y)`. PostgreSQL, MySQL 8, MariaDB and SQLite support it; PostgreSQL turns it into a single index range condition. The expanded form `a < x OR (a = x AND b < y)` is equivalent but some engines plan it worse. Row values only work when all columns sort in the same direction; for mixed directions spell out the expanded form.
- The trade-off: you cannot jump to "page 731", only next/previous (and first/last). That is what infinite scrolling and APIs need anyway. For "previous", reverse the comparison and the sort, then reverse the result.

### 14.2 The N+1 query problem

An ORM loads a list of parents with one query, then lazily loads each parent's children with one query **per parent**: 1 + N round trips. A script simulating that for the 400 customers in `City 7` (`nplus1.sql`: one query for the list, then 400 queries like the following):

```sql
SELECT customer_id FROM big_customers WHERE city = 'City 7' ORDER BY customer_id;
SELECT count(*), sum(amount) FROM big_orders WHERE customer_id = 7;
SELECT count(*), sum(amount) FROM big_orders WHERE customer_id = 507;
-- ... 398 more
```

versus a single query with a join (`single.sql`):

```sql
SELECT c.customer_id, count(o.order_id), sum(o.amount)
FROM big_customers c
LEFT JOIN big_orders o ON o.customer_id = c.customer_id
WHERE c.city = 'City 7'
GROUP BY c.customer_id;
```

Both were run through psql over a local Unix socket with `\timing on`, adding up the client-side time of every statement:

```bash
(echo '\timing on'; cat nplus1.sql) | psql -X -q -o /dev/null g10 \
  | awk '/^Time:/{s+=$2; n++} END{printf "%d statements, %.1f ms total client-side\n", n, s}'
(echo '\timing on'; cat single.sql) | psql -X -q -o /dev/null g10 \
  | awk '/^Time:/{s+=$2; n++} END{printf "%d statements, %.1f ms total client-side\n", n, s}'
```

```text
401 statements, 63.0 ms total client-side
1 statements, 25.2 ms total client-side
```

Even with zero network latency the N+1 version is 2.5 times slower. Over a real network every round trip adds latency (0.2-1 ms within a data centre, much more across regions): with 1 ms per round trip, 401 statements cost at least 400 ms more, the single query 1 ms more. The database side looks harmless, which is why N+1 goes unnoticed: in `pg_stat_statements` ([section 15.1](#151-pg_stat_statements-find-the-queries-that-matter)) it shows up as a very cheap query with a huge number of `calls`.

Fixes, from the database side: fetch children with a join, or with one query using `WHERE customer_id = ANY($1)` (an array of all parent ids), or aggregate children into JSON with `json_agg` in one query. In ORMs: eager loading (`select_related`/`prefetch_related` in Django, `includes` in Rails, `JOIN FETCH`/entity graphs in JPA).

### 14.3 Counting fast

`count(*)` in PostgreSQL must visit every row (or every index entry of an all-visible page) because of MVCC: different transactions can see different row counts, so there is no stored total. MySQL/InnoDB is the same; only MyISAM kept an exact row count.

```sql
\timing on
SELECT count(*) FROM big_orders;
SELECT reltuples::bigint AS estimate FROM pg_class WHERE oid = 'big_orders'::regclass;
SELECT n_live_tup FROM pg_stat_user_tables WHERE relname = 'big_orders';
SELECT EXISTS (SELECT 1 FROM big_orders WHERE status = 'pending') AS has_pending;
\timing off
```

```text
Timing is on.
  count  
---------
 2000000
(1 row)

Time: 43.271 ms
 estimate 
----------
  2000000
(1 row)

Time: 2.108 ms
 n_live_tup 
------------
    2000000
(1 row)

Time: 5.005 ms
 has_pending 
-------------
 t
(1 row)

Time: 0.476 ms
```

Options, from exact to approximate:

1. **Exact `count(*)`**: a parallel sequential scan or an index-only scan of the smallest index. 43 ms here; seconds on tables of hundreds of millions of rows. `count(*)` is never slower than `count(col)` (which also has to check for NULLs) and `count(1)` is the same as `count(*)`.
2. **Do you need the number at all?** "Are there any?" is `EXISTS`, which stops at the first row (0.5 ms). "More than 1,000?" is `SELECT count(*) FROM (SELECT 1 FROM t WHERE ... LIMIT 1001) s`.
3. **Whole-table estimate**: `pg_class.reltuples` (maintained by `VACUUM`/`ANALYZE`) or `pg_stat_user_tables.n_live_tup` (maintained continuously). Good enough for "about 2 million results".
4. **Estimate for an arbitrary filter**: ask the planner. This function returns the planner's row estimate for any query:

```sql
CREATE FUNCTION count_estimate(query text) RETURNS bigint
LANGUAGE plpgsql AS $$
DECLARE plan jsonb;
BEGIN
  EXECUTE 'EXPLAIN (FORMAT JSON) ' || query INTO plan;
  RETURN (plan -> 0 -> 'Plan' ->> 'Plan Rows')::bigint;
END $$;
SELECT count_estimate($$SELECT * FROM big_orders WHERE amount > 400$$) AS estimate,
       (SELECT count(*) FROM big_orders WHERE amount > 400) AS exact;
```

```text
 estimate | exact  
----------+--------
   399491 | 404396
(1 row)
```

   Only as good as the statistics, and it executes dynamic SQL, so never pass it untrusted input.
5. **Maintained counters**: a summary table updated by triggers or by the application (beware of hot-row contention: spread the counter over several rows and sum them), or a materialised view refreshed periodically.

---
## 15. A tuning workflow: pg_stat_statements, auto_explain and key settings

Tuning without measurement is guessing. A repeatable workflow:

1. **Find** the statements that consume the most total time (not the slowest single query: a 2 ms query called a million times a day matters more than a 10 s report run once). Tool: `pg_stat_statements`.
2. **Capture** a real plan with real parameter values. Tools: `auto_explain` for queries in production, `EXPLAIN (ANALYZE, BUFFERS)` on a copy or in a rolled-back transaction.
3. **Diagnose**: find the lowest node where estimates and reality diverge, or where most time and buffers are spent.
4. **Fix** in order of preference: query shape (sargability, avoid N+1, pagination), statistics (`ANALYZE`, `CREATE STATISTICS`, per-column targets), indexes, then configuration (`work_mem` for one role or query), and only then server-wide settings or hardware.
5. **Verify** with the same measurement (buffers are more stable than times), and watch `pg_stat_statements` after deploying.

### 15.1 pg_stat_statements: find the queries that matter

The extension must be in `shared_preload_libraries` (it is, in this guide's server) and created once per database. It normalises statements, replacing constants with `$1, $2, ...`, and accumulates per-statement counters. After running the N+1 and the join versions of [section 14.2](#142-the-n1-query-problem):

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
SELECT pg_stat_statements_reset();
-- ... run the workload ...
SELECT calls, round(total_exec_time::numeric, 2) AS total_ms, round(mean_exec_time::numeric, 3) AS mean_ms,
       rows, shared_blks_hit + shared_blks_read AS blocks, left(regexp_replace(query, '\s+', ' ', 'g'), 60) AS query
FROM pg_stat_statements
WHERE dbid = (SELECT oid FROM pg_database WHERE datname = current_database())
ORDER BY total_exec_time DESC
LIMIT 5;
```

```text
 calls | total_ms | mean_ms | rows | blocks |                            query                             
-------+----------+---------+------+--------+--------------------------------------------------------------
     1 |    31.02 |  31.017 |  400 |   7240 | SELECT c.customer_id, count(o.order_id), sum(o.amount) FROM 
   400 |    14.91 |   0.037 |  400 |   1622 | SELECT count(*), sum(amount) FROM big_orders WHERE customer_
     2 |     4.01 |   2.004 |  800 |    820 | SELECT customer_id FROM big_customers WHERE city = $1 ORDER 
     1 |     0.63 |   0.633 |    1 |      0 | SELECT pg_stat_statements_reset()
(4 rows)
```

The 400 per-customer queries were collapsed into one entry with `calls = 400` and a mean of 0.037 ms each: individually invisible, collectively a pattern. (The join query was slower on the server here than all 400 lookups together, because it scanned all customers in `City 7` with a sequential scan; its round-trip savings are what made it faster end to end.)

Useful columns and queries:

| Column | Use |
|---|---|
| `calls`, `total_exec_time`, `mean_exec_time`, `stddev_exec_time`, `min/max_exec_time` | where the time goes; high stddev = parameter-dependent plans |
| `rows` | rows returned/affected in total; `rows / calls` per execution |
| `shared_blks_hit`, `shared_blks_read`, `shared_blks_dirtied`, `temp_blks_written` | I/O; temp blocks mean sorts or hashes spilling to disk |
| `total_plan_time` (with `pg_stat_statements.track_planning = on`) | planning overhead |
| `wal_bytes` | write-heavy statements |
| `queryid` | joins with `EXPLAIN (VERBOSE)` output, `pg_stat_activity.query_id` and `auto_explain` logs |

Queries worth keeping at hand: top by `total_exec_time` (where the server spends time), by `mean_exec_time` (user-facing slowness), by `calls` (chatty applications, N+1), by `temp_blks_written` (memory pressure), by `shared_blks_read` (cache misses). Reset the counters (`pg_stat_statements_reset()`) before and after a change to measure it. `pg_stat_statements.track = all` also tracks statements inside functions.

### 15.2 auto_explain: plans of slow queries, automatically

`auto_explain` logs the plan of every statement slower than a threshold, with the real parameter values, at the moment it was slow. In production it is loaded through `shared_preload_libraries` (or `session_preload_libraries`) and configured in `postgresql.conf`; for a session you can `LOAD` it. Setting `log_level = notice` sends the plan to the client instead of the server log, which is convenient for a demonstration:

```sql
LOAD 'auto_explain';
SET auto_explain.log_min_duration = '50ms';
SET auto_explain.log_analyze = on;
SET auto_explain.log_buffers = on;
SET auto_explain.log_level = notice;
SELECT count(*) FROM big_orders WHERE note IS NOT NULL;
SELECT count(*) FROM big_customers WHERE customer_id < 10;
```

```text
 count 
-------
 41026
(1 row)

NOTICE:  duration: 61.409 ms  plan:
Query Text: SELECT count(*) FROM big_orders WHERE note IS NOT NULL;
Finalize Aggregate  (cost=26192.08..26192.09 rows=1 width=8) (actual time=57.112..61.399 rows=1.00 loops=1)
  Buffers: shared hit=9411 read=7406
  ->  Gather  (cost=26191.86..26192.07 rows=2 width=8) (actual time=57.014..61.393 rows=3.00 loops=1)
        Workers Planned: 2
        Workers Launched: 2
        Buffers: shared hit=9411 read=7406
        ->  Partial Aggregate  (cost=25191.86..25191.87 rows=1 width=8) (actual time=53.174..53.175 rows=1.00 loops=3)
              Buffers: shared hit=9411 read=7406
              ->  Parallel Seq Scan on big_orders  (cost=0.00..25150.33 rows=16611 width=0) (actual time=0.011..52.557 rows=13675.33 loops=3)
                    Filter: (note IS NOT NULL)
                    Rows Removed by Filter: 652991
                    Buffers: shared hit=9411 read=7406
 count 
-------
     9
(1 row)
```

The second query was fast and was not logged. In psql the NOTICE appears after the result rows, because psql prints the result first. Production guidance: `log_analyze = on` instruments every statement (not just the slow ones), which costs CPU on fast queries; combine it with `auto_explain.log_timing = off` (row counts without per-node timing) and/or `auto_explain.sample_rate` to keep the overhead low. `auto_explain.log_nested_statements = on` includes statements inside functions; `auto_explain.log_format = json` feeds plan visualisers.

### 15.3 Other built-in sources

- `pg_stat_activity`: what is running right now, `wait_event_type`/`wait_event` (locks, I/O, client), `query_id`.
- `pg_stat_user_tables`: `seq_scan` vs `idx_scan` per table (a big table with many sequential scans is a candidate for an index), `n_dead_tup`, last (auto)vacuum and analyze.
- `pg_stat_user_indexes`: index usage ([section 9.4](#94-finding-unused-and-duplicate-indexes)).
- `pg_statio_user_tables`: cache hits vs reads per table.
- `pg_stat_io` (PostgreSQL 16+): I/O by backend type and context.
- `log_min_duration_statement`: log the text and duration of slow statements; `log_temp_files = 0`: log every temporary file (spilling sorts and hashes); `log_lock_waits = on`: log lock waits longer than `deadlock_timeout`.
- `track_io_timing = on`: adds I/O timings to `EXPLAIN (ANALYZE, BUFFERS)` and `pg_stat_statements`.

### 15.4 Key settings

The values of this guide's server (Docker defaults, apart from `jit = off`):

```sql
SELECT name, setting, unit, short_desc FROM pg_settings
WHERE name IN ('shared_buffers','effective_cache_size','work_mem','hash_mem_multiplier','maintenance_work_mem',
               'random_page_cost','seq_page_cost','effective_io_concurrency','io_method','max_parallel_workers_per_gather',
               'default_statistics_target','jit','plan_cache_mode','io_combine_limit')
ORDER BY name;
```

```text
              name               | setting |  unit  |                                       short_desc                                       
---------------------------------+---------+--------+----------------------------------------------------------------------------------------
 default_statistics_target       | 100     | (null) | Sets the default statistics target.
 effective_cache_size            | 524288  | 8kB    | Sets the planner's assumption about the total size of the data caches.
 effective_io_concurrency        | 16      | (null) | Number of simultaneous requests that can be handled efficiently by the disk subsystem.
 hash_mem_multiplier             | 2       | (null) | Multiple of "work_mem" to use for hash tables.
 io_combine_limit                | 16      | 8kB    | Limit on the size of data reads and writes.
 io_method                       | worker  | (null) | Selects the method for executing asynchronous I/O.
 jit                             | off     | (null) | Allow JIT compilation.
 maintenance_work_mem            | 65536   | kB     | Sets the maximum memory to be used for maintenance operations.
 max_parallel_workers_per_gather | 2       | (null) | Sets the maximum number of parallel processes per executor node.
 plan_cache_mode                 | auto    | (null) | Controls the planner's selection of custom or generic plan.
 random_page_cost                | 4       | (null) | Sets the planner's estimate of the cost of a nonsequentially fetched disk page.
 seq_page_cost                   | 1       | (null) | Sets the planner's estimate of the cost of a sequentially fetched disk page.
 shared_buffers                  | 16384   | 8kB    | Sets the number of shared memory buffers used by the server.
 work_mem                        | 4096    | kB     | Sets the maximum memory to be used for query workspaces.
(14 rows)
```

| Setting | Default | What it controls | Guidance |
|---|---|---|---|
| `shared_buffers` | 128 MB | PostgreSQL's own page cache | ~25% of RAM on a dedicated server; the OS cache holds the rest |
| `effective_cache_size` | 4 GB | planner's assumption of total cache (shared buffers + OS) | ~50-75% of RAM; allocates nothing, only makes index scans look cheaper |
| `work_mem` | 4 MB | memory per sort/hash **node** before spilling to disk | a query can use several multiples (per node, per parallel worker, per connection); raise per role or per query (`SET LOCAL work_mem = '256MB'`) for reports rather than globally |
| `hash_mem_multiplier` | 2 | hash tables may use `work_mem x` this | raise if hash aggregates/joins spill but sorts do not |
| `maintenance_work_mem` | 64 MB | `CREATE INDEX`, `VACUUM`, `ALTER TABLE ADD FOREIGN KEY` | 1-2 GB speeds up index builds considerably |
| `random_page_cost` | 4 | cost of a random page read relative to a sequential one | 1.1-2 on SSD/NVMe or when data is mostly cached |
| `effective_io_concurrency` | 16 | prefetch depth for bitmap heap scans and other read-ahead | higher (64-256) on SSDs and cloud storage |
| `io_method` | worker | asynchronous I/O implementation (PostgreSQL 18+): `worker`, `io_uring` (Linux), `sync` | the default is fine; `io_uring` can help I/O-heavy scans |
| `default_statistics_target` | 100 | statistics sample size and MCV/histogram length | raise per column rather than globally |
| `max_parallel_workers_per_gather` | 2 | parallel workers per Gather node | more for analytics, 0 for pure OLTP if parallel plans misbehave |
| `jit` | on (off here) | JIT compilation of expressions for expensive queries | often counterproductive for short OLTP queries; costs show up in `EXPLAIN ANALYZE` as a `JIT:` section |
| `plan_cache_mode` | auto | custom vs generic plans for prepared statements | `force_custom_plan` for skewed parameters |

`random_page_cost` is the setting that most often makes the planner avoid perfectly good indexes on modern hardware. Its effect on a range of 15% of the customers:

```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN SELECT * FROM big_orders WHERE customer_id BETWEEN 1 AND 30000;
SET random_page_cost = 1.1;
EXPLAIN SELECT * FROM big_orders WHERE customer_id BETWEEN 1 AND 30000;
```

```text
                                             QUERY PLAN                                              
-----------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on big_orders  (cost=14758.28..36015.07 rows=295986 width=51)
   Recheck Cond: ((customer_id >= 1) AND (customer_id <= 30000))
   ->  Bitmap Index Scan on big_orders_cust_date_incl_idx  (cost=0.00..14684.29 rows=295986 width=0)
         Index Cond: ((customer_id >= 1) AND (customer_id <= 30000))
(4 rows)

                                                QUERY PLAN                                                
----------------------------------------------------------------------------------------------------------
 Index Scan using big_orders_cust_date_incl_idx on big_orders  (cost=0.43..27642.94 rows=295986 width=51)
   Index Cond: ((customer_id >= 1) AND (customer_id <= 30000))
(2 rows)
```

Neither plan is "right" in the abstract; the setting should describe your storage, and then the planner picks. It can be set per tablespace (`ALTER TABLESPACE ... SET (random_page_cost = 1.1)`) when storage differs.

Settings can be applied at several levels, from broadest to narrowest: `postgresql.conf` / `ALTER SYSTEM`, `ALTER DATABASE ... SET`, `ALTER ROLE ... SET`, `ALTER FUNCTION ... SET`, `SET` (session), `SET LOCAL` (transaction). Server administration is covered in [guide 13](13-security-administration-and-operations.md).

---

## 16. Partitioning

Partitioning splits one logical table into several physical tables (partitions) by the value of a **partition key**. Queries go to the parent table; the planner routes them to the relevant partitions. Benefits:

- **Partition pruning**: queries that filter on the key skip irrelevant partitions entirely.
- **Cheap bulk deletion**: dropping or detaching a partition replaces a huge `DELETE` (and its vacuum and bloat) for data retention.
- **Smaller per-partition indexes and maintenance**: vacuum, reindex, and statistics work on one partition at a time.

Costs: planning gets slower with many partitions, every unique constraint must include the partition key, queries that do not filter on the key must visit every partition, and rows that change their key move between partitions. Partitioning is not a substitute for indexes; for most tables under a few hundred GB, good indexes matter more. Typical candidates are large time series and log tables with retention policies, and multi-tenant tables split by tenant.

### 16.1 Range partitioning

```sql
-- file: g10-orders-part.sql
CREATE TABLE orders_part (
    order_id    bigint        NOT NULL,
    customer_id integer       NOT NULL,
    status      text          NOT NULL,
    ordered_at  timestamptz   NOT NULL,
    amount      numeric(10,2) NOT NULL,
    PRIMARY KEY (order_id, ordered_at)
) PARTITION BY RANGE (ordered_at);
CREATE TABLE orders_2022 PARTITION OF orders_part FOR VALUES FROM ('2022-01-01') TO ('2023-01-01');
CREATE TABLE orders_2023 PARTITION OF orders_part FOR VALUES FROM ('2023-01-01') TO ('2024-01-01');
CREATE TABLE orders_2024 PARTITION OF orders_part FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');
CREATE TABLE orders_2025 PARTITION OF orders_part FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
CREATE TABLE orders_default PARTITION OF orders_part DEFAULT;
CREATE INDEX ON orders_part (customer_id);
INSERT INTO orders_part SELECT order_id, customer_id, status, ordered_at, amount FROM big_orders;
ANALYZE orders_part;
SELECT tableoid::regclass AS partition, count(*), min(ordered_at)::date, max(ordered_at)::date
FROM orders_part GROUP BY 1 ORDER BY 1;
```

```text
  partition  | count  |    min     |    max     
-------------+--------+------------+------------
 orders_2022 | 525599 | 2022-01-01 | 2022-12-31
 orders_2023 | 525600 | 2023-01-01 | 2023-12-31
 orders_2024 | 527040 | 2024-01-01 | 2024-12-31
 orders_2025 | 421761 | 2025-01-01 | 2025-10-20
(4 rows)
```

Range bounds are inclusive at `FROM` and exclusive at `TO`, so adjacent partitions share boundary values without overlap. The primary key had to include `ordered_at`: uniqueness is enforced per partition, so PostgreSQL can only guarantee it when the key determines the partition:

```sql
CREATE UNIQUE INDEX ON orders_part (order_id);
```

```text
ERROR:  UNIQUE constraint on partitioned table must include all partitioning columns
DETAIL:  UNIQUE constraint on table "orders_part" lacks column "ordered_at" which is part of the partition key.
```

An index created on the parent (`customer_id` above) is created on every existing partition and automatically on future ones. The `DEFAULT` partition catches rows that fit no other partition; it is a safety net, but it has a cost shown in [section 16.4](#164-attaching-and-detaching-partitions).

### 16.2 Partition pruning

```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN SELECT count(*) FROM orders_part WHERE ordered_at >= '2024-03-01' AND ordered_at < '2024-04-01';
EXPLAIN SELECT count(*) FROM orders_part WHERE customer_id = 42;
```

```text
                                                                         QUERY PLAN                                                                         
------------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=12408.56..12408.57 rows=1 width=8)
   ->  Seq Scan on orders_2024 orders_part  (cost=0.00..12297.60 rows=44386 width=0)
         Filter: ((ordered_at >= '2024-03-01 00:00:00+00'::timestamp with time zone) AND (ordered_at < '2024-04-01 00:00:00+00'::timestamp with time zone))
(3 rows)

                                              QUERY PLAN                                              
------------------------------------------------------------------------------------------------------
 Aggregate  (cost=76.77..76.78 rows=1 width=8)
   ->  Append  (cost=4.46..76.73 rows=16 width=0)
         ->  Bitmap Heap Scan on orders_2022 orders_part_1  (cost=4.46..20.14 rows=4 width=0)
               Recheck Cond: (customer_id = 42)
               ->  Bitmap Index Scan on orders_2022_customer_id_idx  (cost=0.00..4.46 rows=4 width=0)
                     Index Cond: (customer_id = 42)
         ->  Bitmap Heap Scan on orders_2023 orders_part_2  (cost=4.46..20.14 rows=4 width=0)
               Recheck Cond: (customer_id = 42)
               ->  Bitmap Index Scan on orders_2023_customer_id_idx  (cost=0.00..4.46 rows=4 width=0)
                     Index Cond: (customer_id = 42)
         ->  Bitmap Heap Scan on orders_2024 orders_part_3  (cost=4.46..20.14 rows=4 width=0)
               Recheck Cond: (customer_id = 42)
               ->  Bitmap Index Scan on orders_2024_customer_id_idx  (cost=0.00..4.46 rows=4 width=0)
                     Index Cond: (customer_id = 42)
         ->  Bitmap Heap Scan on orders_2025 orders_part_4  (cost=4.45..16.22 rows=3 width=0)
               Recheck Cond: (customer_id = 42)
               ->  Bitmap Index Scan on orders_2025_customer_id_idx  (cost=0.00..4.45 rows=3 width=0)
                     Index Cond: (customer_id = 42)
         ->  Seq Scan on orders_default orders_part_5  (cost=0.00..0.00 rows=1 width=0)
               Filter: (customer_id = 42)
(20 rows)
```

The March 2024 query touched only `orders_2024` (a sequential scan of one partition, since March is 8% of it and there is no `ordered_at` index on the partitions). The query by customer, which does not mention the partition key, had to visit every partition, one index probe each: with hundreds of partitions that becomes expensive. **Choose a partition key that most queries filter on.**

Pruning also happens **at execution time**, when the value is not known at planning time: parameters of generic plans, values from `now()`, and the outer side of nested loops. The plan then shows `Subplans Removed`:

```sql
EXPLAIN (ANALYZE, COSTS OFF, BUFFERS OFF, TIMING OFF)
SELECT count(*) FROM orders_part WHERE ordered_at >= now() - interval '1 year' * 1.5;
PREPARE recent(timestamptz) AS SELECT count(*) FROM orders_part WHERE ordered_at >= $1;
SET plan_cache_mode = force_generic_plan;
EXPLAIN (ANALYZE, COSTS OFF, BUFFERS OFF, TIMING OFF) EXECUTE recent('2025-06-01');
```

```text
                                    QUERY PLAN                                     
-----------------------------------------------------------------------------------
 Aggregate (actual rows=1.00 loops=1)
   ->  Append (actual rows=185734.00 loops=1)
         Subplans Removed: 3
         ->  Seq Scan on orders_2025 orders_part_1 (actual rows=185734.00 loops=1)
               Filter: (ordered_at >= (now() - '1 year 6 mons'::interval))
               Rows Removed by Filter: 236027
         ->  Seq Scan on orders_default orders_part_2 (actual rows=0.00 loops=1)
               Filter: (ordered_at >= (now() - '1 year 6 mons'::interval))
 Planning Time: 0.293 ms
 Execution Time: 85.115 ms
(10 rows)

                                    QUERY PLAN                                     
-----------------------------------------------------------------------------------
 Aggregate (actual rows=1.00 loops=1)
   ->  Append (actual rows=204321.00 loops=1)
         Subplans Removed: 3
         ->  Seq Scan on orders_2025 orders_part_1 (actual rows=204321.00 loops=1)
               Filter: (ordered_at >= $1)
               Rows Removed by Filter: 217440
         ->  Seq Scan on orders_default orders_part_2 (actual rows=0.00 loops=1)
               Filter: (ordered_at >= $1)
 Planning Time: 0.163 ms
 Execution Time: 35.658 ms
(10 rows)
```

(The first result depends on the current date; it was run on 2026-12-13.) The default partition can never be pruned for open-ended ranges, because it may hold any value outside the defined ranges. Pruning requires a direct comparison on the key column. A function of the key defeats it, exactly like it defeats an index:

```sql
EXPLAIN SELECT count(*) FROM orders_part WHERE extract(year FROM ordered_at) = 2024;
```

```text
                                         QUERY PLAN                                         
--------------------------------------------------------------------------------------------
 Aggregate  (cost=46742.01..46742.02 rows=1 width=8)
   ->  Append  (cost=0.00..46717.00 rows=10001 width=0)
         ->  Seq Scan on orders_2022 orders_part_1  (cost=0.00..12263.99 rows=2628 width=0)
               Filter: (EXTRACT(year FROM ordered_at) = '2024'::numeric)
         ->  Seq Scan on orders_2023 orders_part_2  (cost=0.00..12264.00 rows=2628 width=0)
               Filter: (EXTRACT(year FROM ordered_at) = '2024'::numeric)
         ->  Seq Scan on orders_2024 orders_part_3  (cost=0.00..12297.60 rows=2635 width=0)
               Filter: (EXTRACT(year FROM ordered_at) = '2024'::numeric)
         ->  Seq Scan on orders_2025 orders_part_4  (cost=0.00..9841.42 rows=2109 width=0)
               Filter: (EXTRACT(year FROM ordered_at) = '2024'::numeric)
         ->  Seq Scan on orders_default orders_part_5  (cost=0.00..0.00 rows=1 width=0)
               Filter: (EXTRACT(year FROM ordered_at) = '2024'::numeric)
(12 rows)
```

`enable_partition_pruning` (on by default) controls both kinds of pruning.

### 16.3 List and hash partitioning

**List** partitioning assigns explicit values to each partition, for example regions or tenants:

```sql
CREATE TABLE customers_by_region (
    customer_id integer NOT NULL,
    country     char(2) NOT NULL,
    email       text    NOT NULL
) PARTITION BY LIST (country);
CREATE TABLE customers_south PARTITION OF customers_by_region FOR VALUES IN ('IT', 'ES', 'PT');
CREATE TABLE customers_north PARTITION OF customers_by_region FOR VALUES IN ('SE', 'NL', 'GB', 'DE', 'CZ', 'FR');
CREATE TABLE customers_other PARTITION OF customers_by_region DEFAULT;
INSERT INTO customers_by_region SELECT customer_id, country, email FROM big_customers;
EXPLAIN (COSTS OFF) SELECT count(*) FROM customers_by_region WHERE country IN ('IT', 'PT');
```

```text
                      QUERY PLAN                       
-------------------------------------------------------
 Aggregate
   ->  Seq Scan on customers_south customers_by_region
         Filter: (country = ANY ('{IT,PT}'::bpchar[]))
(3 rows)
```

**Hash** partitioning spreads rows evenly by a hash of the key, with no natural grouping. It does not help with retention, but it splits a big table into equal pieces (smaller indexes, parallel maintenance) and enables partition-wise operations:

```sql
CREATE TABLE cust_h (customer_id integer PRIMARY KEY, email text NOT NULL) PARTITION BY HASH (customer_id);
CREATE TABLE cust_h0 PARTITION OF cust_h FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE cust_h1 PARTITION OF cust_h FOR VALUES WITH (MODULUS 4, REMAINDER 1);
CREATE TABLE cust_h2 PARTITION OF cust_h FOR VALUES WITH (MODULUS 4, REMAINDER 2);
CREATE TABLE cust_h3 PARTITION OF cust_h FOR VALUES WITH (MODULUS 4, REMAINDER 3);
CREATE TABLE ord_h (order_id bigint, customer_id integer NOT NULL, amount numeric(10,2) NOT NULL) PARTITION BY HASH (customer_id);
CREATE TABLE ord_h0 PARTITION OF ord_h FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE ord_h1 PARTITION OF ord_h FOR VALUES WITH (MODULUS 4, REMAINDER 1);
CREATE TABLE ord_h2 PARTITION OF ord_h FOR VALUES WITH (MODULUS 4, REMAINDER 2);
CREATE TABLE ord_h3 PARTITION OF ord_h FOR VALUES WITH (MODULUS 4, REMAINDER 3);
INSERT INTO cust_h SELECT customer_id, email FROM big_customers;
INSERT INTO ord_h SELECT order_id, customer_id, amount FROM big_orders;
ANALYZE customers_by_region, cust_h, ord_h;
SELECT tableoid::regclass, count(*) FROM cust_h GROUP BY 1 ORDER BY 1;
EXPLAIN (COSTS OFF) SELECT * FROM cust_h WHERE customer_id = 42;
```

```text
 tableoid | count 
----------+-------
 cust_h0  | 49821
 cust_h1  | 50283
 cust_h2  | 49795
 cust_h3  | 50101
(4 rows)

                   QUERY PLAN                    
-------------------------------------------------
 Index Scan using cust_h2_pkey on cust_h2 cust_h
   Index Cond: (customer_id = 42)
(2 rows)
```

Equality on a hash key prunes to one partition; ranges cannot be pruned. The number of hash partitions is fixed when you create them; changing it means rebuilding (or using a modulus that is a multiple of the old one and splitting partitions one at a time).

### 16.4 Attaching and detaching partitions

Partitions can be built separately (loaded, indexed, validated) and then attached, or detached for archiving. When attaching, PostgreSQL must verify that all rows satisfy the partition bound; if the table already has a `CHECK` constraint that implies the bound, that scan is skipped:

```sql
CREATE TABLE orders_2026 (LIKE orders_part INCLUDING DEFAULTS INCLUDING CONSTRAINTS);
ALTER TABLE orders_2026 ADD CONSTRAINT orders_2026_range
    CHECK (ordered_at >= '2026-01-01' AND ordered_at < '2027-01-01');
INSERT INTO orders_2026 VALUES (3000001, 42, 'pending', '2026-12-01 10:00+00', 99.00);
ALTER TABLE orders_part ATTACH PARTITION orders_2026 FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');
ALTER TABLE orders_2026 DROP CONSTRAINT orders_2026_range;
SELECT tableoid::regclass, order_id FROM orders_part WHERE order_id = 3000001;
```

```text
CREATE TABLE
ALTER TABLE
INSERT 0 1
ALTER TABLE
ALTER TABLE
  tableoid   | order_id 
-------------+----------
 orders_2026 |  3000001
(1 row)
```

`ATTACH PARTITION` takes only a `SHARE UPDATE EXCLUSIVE` lock on the parent, so reads and writes on other partitions continue. Matching indexes on the new partition are attached to the parent's indexes; missing ones are created.

With a default partition, attaching also has to check that the default partition holds no rows belonging to the new range, and fails if it does (here inside a rolled-back transaction):

```sql
BEGIN;
ALTER TABLE orders_part DETACH PARTITION orders_2026;
INSERT INTO orders_part VALUES (3000003, 1, 'pending', '2026-02-02', 10);
ALTER TABLE orders_part ATTACH PARTITION orders_2026 FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');
ROLLBACK;
```

```text
BEGIN
ALTER TABLE
INSERT 0 1
ERROR:  updated partition constraint for default partition "orders_default" would be violated by some row
ROLLBACK
```

Detaching turns a partition into a standalone table, the efficient way to archive or drop old data. `DETACH PARTITION ... CONCURRENTLY` (PostgreSQL 14+) avoids blocking queries on the parent, but is not allowed when a default partition exists:

```sql
ALTER TABLE orders_part DETACH PARTITION orders_2022 CONCURRENTLY;
ALTER TABLE orders_part DETACH PARTITION orders_2022;
SELECT count(*) FROM orders_part;
SELECT count(*) FROM orders_2022;
INSERT INTO orders_part VALUES (3000002, 1, 'pending', '2022-05-05', 10);
SELECT tableoid::regclass, order_id, ordered_at FROM orders_part WHERE order_id = 3000002;
DELETE FROM orders_part WHERE order_id = 3000002;
ALTER TABLE orders_part ATTACH PARTITION orders_2022 FOR VALUES FROM ('2022-01-01') TO ('2023-01-01');
```

```text
ERROR:  cannot detach partitions concurrently when a default partition exists
ALTER TABLE
  count  
---------
 1474402
(1 row)

 count  
--------
 525599
(1 row)

INSERT 0 1
    tableoid    | order_id |       ordered_at       
----------------+----------+------------------------
 orders_default |  3000002 | 2022-05-05 00:00:00+00
(1 row)

DELETE 1
ALTER TABLE
```

After the detach, a new 2022 row went to the default partition. It had to be removed before `orders_2022` could be attached again. Retention in practice: `DETACH` (optionally `CONCURRENTLY`), then `DROP TABLE` or dump and archive it. Automating the creation of future partitions and the removal of old ones is the job of a scheduled script or an extension such as `pg_partman`.

### 16.5 Indexes on partitioned tables

`CREATE INDEX CONCURRENTLY` does not work on a partitioned parent. The workaround creates the parent index as an empty, invalid shell with `ON ONLY`, builds each partition's index concurrently, and attaches them; the parent index becomes valid when every partition has one:

```sql
CREATE INDEX CONCURRENTLY ON orders_part (amount);
CREATE INDEX orders_part_amount_idx ON ONLY orders_part (amount);
SELECT indexrelid::regclass, indisvalid FROM pg_index WHERE indexrelid = 'orders_part_amount_idx'::regclass;
CREATE INDEX CONCURRENTLY orders_2022_amount_idx ON orders_2022 (amount);
CREATE INDEX CONCURRENTLY orders_2023_amount_idx ON orders_2023 (amount);
CREATE INDEX CONCURRENTLY orders_2024_amount_idx ON orders_2024 (amount);
CREATE INDEX CONCURRENTLY orders_2025_amount_idx ON orders_2025 (amount);
CREATE INDEX CONCURRENTLY orders_2026_amount_idx ON orders_2026 (amount);
CREATE INDEX CONCURRENTLY orders_default_amount_idx ON orders_default (amount);
ALTER INDEX orders_part_amount_idx ATTACH PARTITION orders_2022_amount_idx;
ALTER INDEX orders_part_amount_idx ATTACH PARTITION orders_2023_amount_idx;
ALTER INDEX orders_part_amount_idx ATTACH PARTITION orders_2024_amount_idx;
ALTER INDEX orders_part_amount_idx ATTACH PARTITION orders_2025_amount_idx;
ALTER INDEX orders_part_amount_idx ATTACH PARTITION orders_2026_amount_idx;
ALTER INDEX orders_part_amount_idx ATTACH PARTITION orders_default_amount_idx;
SELECT indexrelid::regclass, indisvalid FROM pg_index WHERE indexrelid = 'orders_part_amount_idx'::regclass;
```

```text
ERROR:  cannot create index on partitioned table "orders_part" concurrently
CREATE INDEX
       indexrelid       | indisvalid 
------------------------+------------
 orders_part_amount_idx | f
(1 row)

CREATE INDEX
CREATE INDEX
CREATE INDEX
CREATE INDEX
CREATE INDEX
CREATE INDEX
ALTER INDEX
ALTER INDEX
ALTER INDEX
ALTER INDEX
ALTER INDEX
ALTER INDEX
       indexrelid       | indisvalid 
------------------------+------------
 orders_part_amount_idx | t
(1 row)
```

### 16.6 Partition-wise joins and aggregates

When two tables are partitioned identically (same key, same bounds) and joined on the partition key, the join can be performed partition by partition: smaller hash tables, better cache use, and parallelism across pairs. Grouping by the partition key can likewise be done per partition. Both optimisations are **off by default** because they increase planning time:

```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN (COSTS OFF) SELECT c.customer_id, sum(o.amount) FROM cust_h c JOIN ord_h o USING (customer_id) GROUP BY c.customer_id;
SET enable_partitionwise_join = on;
SET enable_partitionwise_aggregate = on;
EXPLAIN (COSTS OFF) SELECT c.customer_id, sum(o.amount) FROM cust_h c JOIN ord_h o USING (customer_id) GROUP BY c.customer_id;
```

```text
                     QUERY PLAN                     
----------------------------------------------------
 Finalize HashAggregate
   Group Key: c.customer_id
   ->  Hash Join
         Hash Cond: (o.customer_id = c.customer_id)
         ->  Partial HashAggregate
               Group Key: o.customer_id
               ->  Append
                     ->  Seq Scan on ord_h0 o_1
                     ->  Seq Scan on ord_h1 o_2
                     ->  Seq Scan on ord_h2 o_3
                     ->  Seq Scan on ord_h3 o_4
         ->  Hash
               ->  Append
                     ->  Seq Scan on cust_h0 c_1
                     ->  Seq Scan on cust_h1 c_2
                     ->  Seq Scan on cust_h2 c_3
                     ->  Seq Scan on cust_h3 c_4
(17 rows)

                             QUERY PLAN                              
---------------------------------------------------------------------
 Append
   ->  Finalize GroupAggregate
         Group Key: c.customer_id
         ->  Merge Join
               Merge Cond: (c.customer_id = o.customer_id)
               ->  Index Only Scan using cust_h0_pkey on cust_h0 c
               ->  Sort
                     Sort Key: o.customer_id
                     ->  Partial HashAggregate
                           Group Key: o.customer_id
                           ->  Seq Scan on ord_h0 o
   ->  Finalize GroupAggregate
         Group Key: c_1.customer_id
         ->  Merge Join
               Merge Cond: (c_1.customer_id = o_1.customer_id)
               ->  Index Only Scan using cust_h1_pkey on cust_h1 c_1
               ->  Sort
                     Sort Key: o_1.customer_id
                     ->  Partial HashAggregate
                           Group Key: o_1.customer_id
                           ->  Seq Scan on ord_h1 o_1
   ->  Finalize GroupAggregate
         Group Key: c_2.customer_id
         ->  Merge Join
               Merge Cond: (c_2.customer_id = o_2.customer_id)
               ->  Index Only Scan using cust_h2_pkey on cust_h2 c_2
               ->  Sort
                     Sort Key: o_2.customer_id
                     ->  Partial HashAggregate
                           Group Key: o_2.customer_id
                           ->  Seq Scan on ord_h2 o_2
   ->  Finalize GroupAggregate
         Group Key: c_3.customer_id
         ->  Merge Join
               Merge Cond: (c_3.customer_id = o_3.customer_id)
               ->  Index Only Scan using cust_h3_pkey on cust_h3 c_3
               ->  Sort
                     Sort Key: o_3.customer_id
                     ->  Partial HashAggregate
                           Group Key: o_3.customer_id
                           ->  Seq Scan on ord_h3 o_3
(41 rows)
```

The first plan joins the full tables (after the planner pushed a partial aggregation below the join, an optimisation of recent PostgreSQL versions). The second joins `cust_h0` with `ord_h0`, `cust_h1` with `ord_h1`, and so on, then appends the per-partition results. Turn these settings on (per session, role or database) for analytic workloads on identically partitioned tables.

### 16.7 Partitioning in other engines

| | PostgreSQL 19 | MySQL 8.4 / MariaDB 11.4 | SQLite | SQL Server 2025 | Oracle 23ai |
|---|---|---|---|---|---|
| Methods | RANGE, LIST, HASH, multi-level | RANGE, LIST, HASH, KEY, `COLUMNS` variants, subpartitions; MariaDB also SYSTEM_TIME | none (use separate tables + views) | RANGE via partition function and scheme | RANGE, LIST, HASH, INTERVAL, REFERENCE, composite |
| Unique keys must include partition key | yes | yes (every unique key, including the PK) | n/a | for aligned indexes | for local indexes (global indexes avoid it) |
| Foreign keys | yes | not on partitioned InnoDB tables | n/a | yes | yes |
| Pruning in plan | removed from plan / `Subplans Removed` | `partitions` column of `EXPLAIN` | n/a | `Actual Partitions Accessed` | `Pstart`/`Pstop` |

A MySQL example is in [section 17.6](#176-partitioning-and-explain).

---
## 17. MySQL and MariaDB

### 17.1 Test table and the classic EXPLAIN

The MySQL and MariaDB copies of `big_orders` have 500,000 rows (all in 2022) generated with a recursive CTE, since there is no `generate_series`:

```sql
-- file: g10-mysql-setup.sql  (MySQL 8.4; for MariaDB replace the first line by
--                              SET SESSION max_recursive_iterations = 1000000;)
SET SESSION cte_max_recursion_depth = 1000000;
CREATE TABLE big_orders (
  order_id    bigint PRIMARY KEY,
  customer_id int NOT NULL,
  status      varchar(10) NOT NULL,
  ordered_at  datetime NOT NULL,
  amount      decimal(10,2) NOT NULL,
  note        varchar(100)
);
INSERT INTO big_orders
WITH RECURSIVE g(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM g WHERE n < 500000)
SELECT n, 1 + (n * 7919) % 50000,
       CASE WHEN n % 100 = 0 THEN 'pending' WHEN n % 33 = 0 THEN 'cancelled' ELSE 'delivered' END,
       '2022-01-01' + INTERVAL n MINUTE,
       5 + (n * 31) % 495,
       CASE WHEN n % 50 = 0 THEN 'gift wrap please' END
FROM g;
CREATE INDEX ix_orders_customer ON big_orders (customer_id);
ANALYZE TABLE big_orders;
```

The traditional tabular `EXPLAIN` prints one row per table access:

MySQL 8.4:

```sql
EXPLAIN SELECT * FROM big_orders WHERE order_id = 42;
EXPLAIN SELECT order_id, customer_id FROM big_orders WHERE customer_id = 4242;
EXPLAIN SELECT * FROM big_orders WHERE customer_id = 4242;
EXPLAIN SELECT * FROM big_orders WHERE amount = 100;
```

```text
+----+-------------+------------+------------+-------+---------------+---------+---------+-------+------+----------+-------+
| id | select_type | table      | partitions | type  | possible_keys | key     | key_len | ref   | rows | filtered | Extra |
+----+-------------+------------+------------+-------+---------------+---------+---------+-------+------+----------+-------+
|  1 | SIMPLE      | big_orders | NULL       | const | PRIMARY       | PRIMARY | 8       | const |    1 |   100.00 | NULL  |
+----+-------------+------------+------------+-------+---------------+---------+---------+-------+------+----------+-------+
+----+-------------+------------+------------+------+--------------------+--------------------+---------+-------+------+----------+-------------+
| id | select_type | table      | partitions | type | possible_keys      | key                | key_len | ref   | rows | filtered | Extra       |
+----+-------------+------------+------------+------+--------------------+--------------------+---------+-------+------+----------+-------------+
|  1 | SIMPLE      | big_orders | NULL       | ref  | ix_orders_customer | ix_orders_customer | 4       | const |   10 |   100.00 | Using index |
+----+-------------+------------+------------+------+--------------------+--------------------+---------+-------+------+----------+-------------+
+----+-------------+------------+------------+------+--------------------+--------------------+---------+-------+------+----------+-------+
| id | select_type | table      | partitions | type | possible_keys      | key                | key_len | ref   | rows | filtered | Extra |
+----+-------------+------------+------------+------+--------------------+--------------------+---------+-------+------+----------+-------+
|  1 | SIMPLE      | big_orders | NULL       | ref  | ix_orders_customer | ix_orders_customer | 4       | const |   10 |   100.00 | NULL  |
+----+-------------+------------+------------+------+--------------------+--------------------+---------+-------+------+----------+-------+
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+-------------+
| id | select_type | table      | partitions | type | possible_keys | key  | key_len | ref  | rows   | filtered | Extra       |
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+-------------+
|  1 | SIMPLE      | big_orders | NULL       | ALL  | NULL          | NULL | NULL    | NULL | 498700 |    10.00 | Using where |
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+-------------+
```

The second query selects `order_id` too, yet the index is on `customer_id` alone: it is still covering (`Using index`), because every InnoDB secondary index entry contains the primary key ([section 2.3](#23-mysqlinnodb-the-table-is-the-primary-key-b-tree)). The third query needs other columns, so each of the 10 entries leads to a primary-key lookup in the clustered index.

Key columns of the tabular output:

| Column | Meaning |
|---|---|
| `type` | access type, best to worst: `system`/`const` (at most one row via PK/unique), `eq_ref` (one row per row of the previous table, unique join), `ref` (non-unique equality), `range`, `index` (full index scan), `ALL` (full table scan) |
| `possible_keys` / `key` | candidate indexes / the one chosen |
| `key_len` | bytes of the index key used: tells how many columns of a composite index are used |
| `rows`, `filtered` | estimated rows examined, and % of them surviving the remaining conditions |
| `Extra` | `Using index` (covering), `Using where` (filter after reading), `Using index condition` (index condition pushdown: conditions on index columns checked before the row lookup), `Using filesort` (explicit sort), `Using temporary` (temporary table, often for `GROUP BY`/`DISTINCT`), `Backward index scan`, `Using index for skip scan`, `Using join buffer (hash join)` |

### 17.2 EXPLAIN FORMAT=TREE and EXPLAIN ANALYZE

`FORMAT=TREE` (8.0.16+) shows the iterator tree, much like PostgreSQL's text plan; `EXPLAIN ANALYZE` (8.0.18+) executes the query and adds actual times (ms to first row..all rows), rows and loops. `\G` prints the single text column readably:

```sql
EXPLAIN FORMAT=TREE SELECT * FROM big_orders WHERE customer_id = 4242\G
EXPLAIN ANALYZE SELECT status, count(*) FROM big_orders GROUP BY status\G
```

```text
*************************** 1. row ***************************
EXPLAIN: -> Index lookup on big_orders using ix_orders_customer (customer_id=4242)  (cost=3.5 rows=10)

*************************** 1. row ***************************
EXPLAIN: -> Table scan on <temporary>  (actual time=328..328 rows=3 loops=1)
    -> Aggregate using temporary table  (actual time=328..328 rows=3 loops=1)
        -> Table scan on big_orders  (cost=50311 rows=498700) (actual time=0.395..119 rows=500000 loops=1)
```

MySQL 8.4 also offers `EXPLAIN FORMAT=JSON` (with cost details), and the `explain_format` system variable selects the default format. In 8.4 `EXPLAIN ANALYZE` only supports the tree format (JSON was added in later Innovation releases).

### 17.3 Composite indexes, covering scans, skip scan

The single-column index is replaced by a composite one, and an index on `(status, ordered_at)` is added:

```sql
CREATE INDEX ix_orders_cust_date ON big_orders (customer_id, ordered_at);
DROP INDEX ix_orders_customer ON big_orders;
CREATE INDEX ix_orders_status_date ON big_orders (status, ordered_at);
ANALYZE TABLE big_orders;
EXPLAIN SELECT order_id, ordered_at FROM big_orders WHERE customer_id = 4242 ORDER BY ordered_at DESC LIMIT 5;
EXPLAIN SELECT * FROM big_orders WHERE customer_id BETWEEN 100 AND 120 AND amount > 300;
EXPLAIN SELECT * FROM big_orders ORDER BY amount DESC LIMIT 10;
EXPLAIN SELECT amount, count(*) FROM big_orders GROUP BY amount;
EXPLAIN SELECT count(*) FROM big_orders WHERE ordered_at >= '2022-06-01' AND ordered_at < '2022-06-02';
```

```text
+----+-------------+------------+------------+------+---------------------+---------------------+---------+-------+------+----------+----------------------------------+
| id | select_type | table      | partitions | type | possible_keys       | key                 | key_len | ref   | rows | filtered | Extra                            |
+----+-------------+------------+------------+------+---------------------+---------------------+---------+-------+------+----------+----------------------------------+
|  1 | SIMPLE      | big_orders | NULL       | ref  | ix_orders_cust_date | ix_orders_cust_date | 4       | const |   10 |   100.00 | Backward index scan; Using index |
+----+-------------+------------+------------+------+---------------------+---------------------+---------+-------+------+----------+----------------------------------+
+----+-------------+------------+------------+-------+---------------------+---------------------+---------+------+------+----------+------------------------------------+
| id | select_type | table      | partitions | type  | possible_keys       | key                 | key_len | ref  | rows | filtered | Extra                              |
+----+-------------+------------+------------+-------+---------------------+---------------------+---------+------+------+----------+------------------------------------+
|  1 | SIMPLE      | big_orders | NULL       | range | ix_orders_cust_date | ix_orders_cust_date | 4       | NULL |  210 |    33.33 | Using index condition; Using where |
+----+-------------+------------+------------+-------+---------------------+---------------------+---------+------+------+----------+------------------------------------+
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+----------------+
| id | select_type | table      | partitions | type | possible_keys | key  | key_len | ref  | rows   | filtered | Extra          |
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+----------------+
|  1 | SIMPLE      | big_orders | NULL       | ALL  | NULL          | NULL | NULL    | NULL | 498444 |   100.00 | Using filesort |
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+----------------+
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+-----------------+
| id | select_type | table      | partitions | type | possible_keys | key  | key_len | ref  | rows   | filtered | Extra           |
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+-----------------+
|  1 | SIMPLE      | big_orders | NULL       | ALL  | NULL          | NULL | NULL    | NULL | 498444 |   100.00 | Using temporary |
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+-----------------+
+----+-------------+------------+------------+-------+-------------------------------------------+-----------------------+---------+------+-------+----------+----------------------------------------+
| id | select_type | table      | partitions | type  | possible_keys                             | key                   | key_len | ref  | rows  | filtered | Extra                                  |
+----+-------------+------------+------------+-------+-------------------------------------------+-----------------------+---------+------+-------+----------+----------------------------------------+
|  1 | SIMPLE      | big_orders | NULL       | range | ix_orders_cust_date,ix_orders_status_date | ix_orders_status_date | 47      | NULL | 55371 |   100.00 | Using where; Using index for skip scan |
+----+-------------+------------+------------+-------+-------------------------------------------+-----------------------+---------+------+-------+----------+----------------------------------------+
```

1. Equality on the first column, order by the second, backwards, covering (`order_id` comes free with the PK): the ideal plan.
2. A range on `customer_id` uses the index; `amount > 300` is checked on the full row (`Using where`). `key_len 4` shows that only the `customer_id` part of the key is used.
3. and 4. No index on `amount`: full scan plus `filesort`, or a temporary table for grouping.
5. A condition on the **second** column of `(status, ordered_at)` uses **skip scan** across the three `status` values. `key_len 47` = 42 bytes for `varchar(10)` in utf8mb4 (4 bytes x 10 characters + 2 length bytes) plus 5 bytes for the `datetime`: both key parts are used.

`EXPLAIN ANALYZE` of the skip scan shows the estimate (55,371 rows) was far above the real 1,440:

```sql
EXPLAIN ANALYZE SELECT count(*) FROM big_orders WHERE ordered_at >= '2022-06-01' AND ordered_at < '2022-06-02'\G
```

```text
*************************** 1. row ***************************
EXPLAIN: -> Aggregate: count(0)  (cost=19758..19758 rows=1) (actual time=9.16..9.16 rows=1 loops=1)
    -> Filter: ((big_orders.ordered_at >= TIMESTAMP'2022-06-01 00:00:00') and (big_orders.ordered_at < TIMESTAMP'2022-06-02 00:00:00'))  (cost=0.257..14221 rows=55371) (actual time=4.79..9.08 rows=1440 loops=1)
        -> Covering index skip scan on big_orders using ix_orders_status_date over '2022-06-01 00:00:00' <= ordered_at < '2022-06-02 00:00:00'  (cost=0.257..14221 rows=55371) (actual time=2.2..6.29 rows=1440 loops=1)
```

**Secondary index lookups cost.** The same range of 2,000 customers, once answerable from the secondary index alone and once needing `amount` from the clustered index:

```sql
EXPLAIN ANALYZE SELECT customer_id, ordered_at, order_id FROM big_orders WHERE customer_id BETWEEN 1000 AND 3000\G
EXPLAIN ANALYZE SELECT customer_id, ordered_at, amount FROM big_orders WHERE customer_id BETWEEN 1000 AND 3000\G
```

```text
*************************** 1. row ***************************
EXPLAIN: -> Filter: (big_orders.customer_id between 1000 and 3000)  (cost=7654 rows=37870) (actual time=0.39..11.9 rows=20010 loops=1)
    -> Covering index range scan on big_orders using ix_orders_cust_date over (1000 <= customer_id <= 3000)  (cost=7654 rows=37870) (actual time=0.388..10.2 rows=20010 loops=1)

*************************** 1. row ***************************
EXPLAIN: -> Index range scan on big_orders using ix_orders_cust_date over (1000 <= customer_id <= 3000), with index condition: (big_orders.customer_id between 1000 and 3000)  (cost=17042 rows=37870) (actual time=5.68..52.7 rows=20010 loops=1)
```

12 ms versus 53 ms: the second query does 20,010 extra B-tree descents into the clustered index. In InnoDB "add the column to the index" is the equivalent of PostgreSQL's `INCLUDE` (MySQL has no `INCLUDE` clause; the extra column becomes a key column).

A join, in tree format, shows the nested-loop structure MySQL uses for indexed joins (MySQL uses hash joins for equi-joins without a usable index, `Using join buffer (hash join)` in the tabular format):

```sql
EXPLAIN FORMAT=TREE SELECT o.order_id, c.name FROM big_orders o JOIN customers c ON c.customer_id = o.customer_id
WHERE o.customer_id IN (1, 2, 3)\G
```

```text
*************************** 1. row ***************************
EXPLAIN: -> Nested loop inner join  (cost=7.41 rows=30)
    -> Filter: (c.customer_id in (1,2,3))  (cost=1.36 rows=3)
        -> Index range scan on c using PRIMARY over (customer_id = 1) OR (customer_id = 2) OR (customer_id = 3)  (cost=1.36 rows=3)
    -> Covering index lookup on o using ix_orders_cust_date (customer_id=c.customer_id)  (cost=1.35 rows=9.99)
```

The optimizer moved the `IN` list from `o` to `c` through the join equality (transitive predicate), drove the join from the 3 customers, and looked up orders with a covering index.

### 17.4 Implicit conversions, functional indexes, descending indexes

MySQL silently converts between strings and numbers. When a **string column** is compared with a **number**, every row's string is converted to a number (many strings map to the same number: `'4242'`, `'04242'`, `'4242abc'`), so the index on the string column cannot be used:

```sql
CREATE TABLE codes (code varchar(20) PRIMARY KEY, label varchar(50));
INSERT INTO codes SELECT LPAD(order_id, 8, '0'), note FROM big_orders WHERE order_id <= 100000;
ANALYZE TABLE codes;
EXPLAIN SELECT * FROM codes WHERE code = '00004242';
EXPLAIN SELECT * FROM codes WHERE code = 4242;
SHOW WARNINGS;
SELECT * FROM codes WHERE code = 4242;
```

```text
+----+-------------+-------+------------+-------+---------------+---------+---------+-------+------+----------+-------+
| id | select_type | table | partitions | type  | possible_keys | key     | key_len | ref   | rows | filtered | Extra |
+----+-------------+-------+------------+-------+---------------+---------+---------+-------+------+----------+-------+
|  1 | SIMPLE      | codes | NULL       | const | PRIMARY       | PRIMARY | 82      | const |    1 |   100.00 | NULL  |
+----+-------------+-------+------------+-------+---------------+---------+---------+-------+------+----------+-------+
+----+-------------+-------+------------+------+---------------+------+---------+------+--------+----------+-------------+
| id | select_type | table | partitions | type | possible_keys | key  | key_len | ref  | rows   | filtered | Extra       |
+----+-------------+-------+------------+------+---------------+------+---------+------+--------+----------+-------------+
|  1 | SIMPLE      | codes | NULL       | ALL  | PRIMARY       | NULL | NULL    | NULL | 100532 |    10.00 | Using where |
+----+-------------+-------+------------+------+---------------+------+---------+------+--------+----------+-------------+
+---------+------+----------------------------------------------------------------------------------------------------------------------------------------------+
| Level   | Code | Message                                                                                                                                      |
+---------+------+----------------------------------------------------------------------------------------------------------------------------------------------+
| Warning | 1739 | Cannot use ref access on index 'PRIMARY' due to type or collation conversion on field 'code'                                                 |
| Warning | 1739 | Cannot use range access on index 'PRIMARY' due to type or collation conversion on field 'code'                                               |
| Note    | 1003 | /* select#1 */ select `g10`.`codes`.`code` AS `code`,`g10`.`codes`.`label` AS `label` from `g10`.`codes` where (`g10`.`codes`.`code` = 4242) |
+---------+------+----------------------------------------------------------------------------------------------------------------------------------------------+
+----------+-------+
| code     | label |
+----------+-------+
| 00004242 | NULL  |
+----------+-------+
```

A full table scan instead of a primary-key lookup, and a semantically different query (it found `'00004242'` because the string converts to the number 4242). The warning 1739 after `EXPLAIN` is the giveaway. The same happens when joining columns of different types or different collations. The opposite direction (numeric column, string constant) converts the constant and is harmless.

**Functional indexes** (8.0.13+, written with an extra pair of parentheses) index an expression, like PostgreSQL expression indexes; they are implemented as hidden virtual generated columns:

```sql
EXPLAIN SELECT count(*) FROM big_orders WHERE YEAR(ordered_at) = 2023;
CREATE INDEX ix_orders_year ON big_orders ((YEAR(ordered_at)));
EXPLAIN SELECT count(*) FROM big_orders WHERE YEAR(ordered_at) = 2023;
DROP INDEX ix_orders_year ON big_orders;
```

```text
+----+-------------+------------+------------+-------+---------------+---------------------+---------+------+--------+----------+--------------------------+
| id | select_type | table      | partitions | type  | possible_keys | key                 | key_len | ref  | rows   | filtered | Extra                    |
+----+-------------+------------+------------+-------+---------------+---------------------+---------+------+--------+----------+--------------------------+
|  1 | SIMPLE      | big_orders | NULL       | index | NULL          | ix_orders_cust_date | 9       | NULL | 498444 |   100.00 | Using where; Using index |
+----+-------------+------------+------------+-------+---------------+---------------------+---------+------+--------+----------+--------------------------+
+----+-------------+------------+------------+------+----------------+----------------+---------+-------+------+----------+-------+
| id | select_type | table      | partitions | type | possible_keys  | key            | key_len | ref   | rows | filtered | Extra |
+----+-------------+------------+------------+------+----------------+----------------+---------+-------+------+----------+-------+
|  1 | SIMPLE      | big_orders | NULL       | ref  | ix_orders_year | ix_orders_year | 2       | const |    1 |   100.00 | NULL  |
+----+-------------+------------+------------+------+----------------+----------------+---------+-------+------+----------+-------+
```

Without the functional index MySQL scanned a whole secondary index (`type index`: the smallest index containing `ordered_at`) and applied `YEAR()` to every entry. As in PostgreSQL, a plain range (`ordered_at >= '2023-01-01' AND ordered_at < '2024-01-01'`) is usually the better fix. (The `rows=1` estimate is just a fresh index without statistics; all 500,000 rows are in 2022, so the answer is 0.)

**Descending indexes** are real since MySQL 8.0 (earlier versions parsed `DESC` and ignored it): `CREATE INDEX ... (customer_id, ordered_at DESC, order_id)` stores that column in descending order, which matters only for mixed-direction `ORDER BY` such as `ORDER BY ordered_at DESC, order_id ASC`.

**Invisible indexes** (MySQL 8.0+) are maintained but ignored by the optimizer: the safe way to test whether an index can be dropped, because making it visible again is instant while recreating a dropped index is not:

```sql
ALTER TABLE big_orders ALTER INDEX ix_orders_cust_date INVISIBLE;
EXPLAIN SELECT * FROM big_orders WHERE customer_id = 4242;
SELECT index_name, is_visible FROM information_schema.statistics
WHERE table_schema='g10' AND table_name='big_orders' AND seq_in_index=1;
SET SESSION optimizer_switch = 'use_invisible_indexes=on';
EXPLAIN SELECT * FROM big_orders WHERE customer_id = 4242;
SET SESSION optimizer_switch = 'use_invisible_indexes=off';
ALTER TABLE big_orders ALTER INDEX ix_orders_cust_date VISIBLE;
```

```text
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+-------------+
| id | select_type | table      | partitions | type | possible_keys | key  | key_len | ref  | rows   | filtered | Extra       |
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+-------------+
|  1 | SIMPLE      | big_orders | NULL       | ALL  | NULL          | NULL | NULL    | NULL | 498444 |     0.00 | Using where |
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+-------------+
+-----------------------+------------+
| INDEX_NAME            | IS_VISIBLE |
+-----------------------+------------+
| ix_orders_cust_date   | NO         |
| ix_orders_status_date | YES        |
| PRIMARY               | YES        |
+-----------------------+------------+
+----+-------------+------------+------------+------+---------------------+---------------------+---------+-------+------+----------+-------+
| id | select_type | table      | partitions | type | possible_keys       | key                 | key_len | ref   | rows | filtered | Extra |
+----+-------------+------------+------------+------+---------------------+---------------------+---------+-------+------+----------+-------+
|  1 | SIMPLE      | big_orders | NULL       | ref  | ix_orders_cust_date | ix_orders_cust_date | 4       | const |   10 |   100.00 | NULL  |
+----+-------------+------------+------------+------+---------------------+---------------------+---------+-------+------+----------+-------+
```

The `use_invisible_indexes` switch lets one session test with the index while everyone else runs without it. A primary key cannot be made invisible, and an invisible unique index still enforces uniqueness. MariaDB's equivalent is called **ignored indexes** ([section 17.8](#178-mariadb-analyze-and-ignored-indexes)). PostgreSQL has no invisible indexes; the closest equivalents are testing inside a transaction (`BEGIN; DROP INDEX ...; EXPLAIN ...; ROLLBACK;`, which locks the table while open) or the `hypopg` extension for hypothetical indexes.

### 17.5 Statistics and histograms

InnoDB keeps per-index statistics (`mysql.innodb_index_stats`, sampled from `innodb_stats_persistent_sample_pages` = 20 pages by default, recalculated automatically after about 10% of rows change or by `ANALYZE TABLE`). Columns **without** an index have no statistics at all unless you create a **histogram** (8.0+). Without one, MySQL guesses fixed selectivities:

```sql
EXPLAIN SELECT * FROM big_orders WHERE amount > 450 AND note IS NOT NULL;
ANALYZE TABLE big_orders UPDATE HISTOGRAM ON amount, note WITH 64 BUCKETS;
EXPLAIN SELECT * FROM big_orders WHERE amount > 450 AND note IS NOT NULL;
SELECT column_name, histogram->>'$."histogram-type"' AS type, histogram->>'$."number-of-buckets-specified"' AS buckets
FROM information_schema.column_statistics WHERE schema_name='g10' AND table_name='big_orders';
SELECT count(*) FROM big_orders WHERE amount > 450 AND note IS NOT NULL;
```

```text
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+-------------+
| id | select_type | table      | partitions | type | possible_keys | key  | key_len | ref  | rows   | filtered | Extra       |
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+-------------+
|  1 | SIMPLE      | big_orders | NULL       | ALL  | NULL          | NULL | NULL    | NULL | 498529 |    30.00 | Using where |
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+-------------+
+----------------+-----------+----------+---------------------------------------------------+
| Table          | Op        | Msg_type | Msg_text                                          |
+----------------+-----------+----------+---------------------------------------------------+
| g10.big_orders | histogram | status   | Histogram statistics created for column 'amount'. |
| g10.big_orders | histogram | status   | Histogram statistics created for column 'note'.   |
+----------------+-----------+----------+---------------------------------------------------+
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+-------------+
| id | select_type | table      | partitions | type | possible_keys | key  | key_len | ref  | rows   | filtered | Extra       |
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+-------------+
|  1 | SIMPLE      | big_orders | NULL       | ALL  | NULL          | NULL | NULL    | NULL | 498529 |     0.20 | Using where |
+----+-------------+------------+------------+------+---------------+------+---------+------+--------+----------+-------------+
+-------------+-------------+---------+
| COLUMN_NAME | type        | buckets |
+-------------+-------------+---------+
| amount      | equi-height | 64      |
| note        | singleton   | 64      |
+-------------+-------------+---------+
+----------+
| count(*) |
+----------+
|      909 |
+----------+
```

`filtered` went from a guessed 30% to 0.20% (about 1,000 rows; the truth is 909). The access path is the same full scan (there is no index), but in a join this number decides the join order. Histograms are not updated automatically (8.4 added `AUTO UPDATE` as an option of `UPDATE HISTOGRAM`); drop them with `ANALYZE TABLE ... DROP HISTOGRAM ON col`. MariaDB has its own engine-independent statistics with histograms (`ANALYZE TABLE ... PERSISTENT FOR ALL`, used by default since 10.4).

### 17.6 Partitioning and EXPLAIN

```sql
CREATE TABLE orders_part (
  order_id   bigint NOT NULL,
  ordered_at datetime NOT NULL,
  amount     decimal(10,2) NOT NULL,
  PRIMARY KEY (order_id, ordered_at)
)
PARTITION BY RANGE COLUMNS (ordered_at) (
  PARTITION q1   VALUES LESS THAN ('2022-04-01'),
  PARTITION q2   VALUES LESS THAN ('2022-07-01'),
  PARTITION q3   VALUES LESS THAN ('2022-10-01'),
  PARTITION pmax VALUES LESS THAN (MAXVALUE)
);
INSERT INTO orders_part SELECT order_id, ordered_at, amount FROM big_orders;
ANALYZE TABLE orders_part;
EXPLAIN SELECT count(*), sum(amount) FROM orders_part WHERE ordered_at >= '2022-05-01' AND ordered_at < '2022-06-01';
SELECT partition_name, table_rows FROM information_schema.partitions WHERE table_schema='g10' AND table_name='orders_part';
```

```text
+-----------------+---------+----------+----------+
| Table           | Op      | Msg_type | Msg_text |
+-----------------+---------+----------+----------+
| g10.orders_part | analyze | status   | OK       |
+-----------------+---------+----------+----------+
+----+-------------+-------------+------------+------+---------------+------+---------+------+--------+----------+-------------+
| id | select_type | table       | partitions | type | possible_keys | key  | key_len | ref  | rows   | filtered | Extra       |
+----+-------------+-------------+------------+------+---------------+------+---------+------+--------+----------+-------------+
|  1 | SIMPLE      | orders_part | q2         | ALL  | NULL          | NULL | NULL    | NULL | 131040 |    11.11 | Using where |
+----+-------------+-------------+------------+------+---------------+------+---------+------+--------+----------+-------------+
+----------------+------------+
| PARTITION_NAME | TABLE_ROWS |
+----------------+------------+
| pmax           |     106912 |
| q1             |     129792 |
| q2             |     131040 |
| q3             |     132704 |
+----------------+------------+
```

The `partitions` column shows pruning: only `q2` is read. MySQL partitioning differs from PostgreSQL's in important ways: partitions cannot be ordinary tables attached later in the same flexible way (`ALTER TABLE ... EXCHANGE PARTITION` swaps a partition with a table instead), partitioned InnoDB tables cannot have foreign keys, and every unique key must include all partitioning columns. Retention is `ALTER TABLE ... DROP PARTITION q1` or `TRUNCATE PARTITION`.

### 17.7 Finding redundant indexes and expensive statements

The `sys` schema has views over `performance_schema` for index housekeeping:

```sql
CREATE INDEX ix_dup_customer ON big_orders (customer_id);
SELECT table_name, redundant_index_name, dominant_index_name, sql_drop_index
FROM sys.schema_redundant_indexes WHERE table_schema='g10';
DROP INDEX ix_dup_customer ON big_orders;
```

```text
+------------+----------------------+---------------------+-------------------------------------------------------------+
| table_name | redundant_index_name | dominant_index_name | sql_drop_index                                              |
+------------+----------------------+---------------------+-------------------------------------------------------------+
| big_orders | ix_dup_customer      | ix_orders_cust_date | ALTER TABLE `g10`.`big_orders` DROP INDEX `ix_dup_customer` |
+------------+----------------------+---------------------+-------------------------------------------------------------+
```

`sys.schema_unused_indexes` lists indexes with no recorded use since the server started (so it is meaningless shortly after a restart). For statements, `performance_schema.events_statements_summary_by_digest` and the `sys.statement_analysis` view play the role of `pg_stat_statements`: normalised statement text (`digest_text`), `count_star`, total and average latency, `sum_rows_examined` versus `sum_rows_sent` (a large ratio means the query reads far more rows than it returns: a missing index). The slow query log (`slow_query_log`, `long_query_time`, `log_queries_not_using_indexes`) is the equivalent of `log_min_duration_statement`.

### 17.8 MariaDB: ANALYZE and ignored indexes

MariaDB does not have `EXPLAIN ANALYZE`; it has the **`ANALYZE` statement**, which executes the query and adds `r_`-prefixed actual values next to the estimates (`r_rows`, `r_filtered`, and in JSON `r_total_time_ms`, `r_loops`, engine page counts). The MariaDB copy still has the single-column `ix_orders_customer` index:

MariaDB 11.4:

```sql
ANALYZE SELECT * FROM big_orders WHERE customer_id = 4242;
ANALYZE SELECT count(*) FROM big_orders WHERE amount > 450;
```

```text
+------+-------------+------------+------+--------------------+--------------------+---------+-------+------+--------+----------+------------+-------+
| id   | select_type | table      | type | possible_keys      | key                | key_len | ref   | rows | r_rows | filtered | r_filtered | Extra |
+------+-------------+------------+------+--------------------+--------------------+---------+-------+------+--------+----------+------------+-------+
|    1 | SIMPLE      | big_orders | ref  | ix_orders_customer | ix_orders_customer | 4       | const | 10   | 10.00  |   100.00 |     100.00 |       |
+------+-------------+------------+------+--------------------+--------------------+---------+-------+------+--------+----------+------------+-------+
+------+-------------+------------+------+---------------+------+---------+------+--------+-----------+----------+------------+-------------+
| id   | select_type | table      | type | possible_keys | key  | key_len | ref  | rows   | r_rows    | filtered | r_filtered | Extra       |
+------+-------------+------------+------+---------------+------+---------+------+--------+-----------+----------+------------+-------------+
|    1 | SIMPLE      | big_orders | ALL  | NULL          | NULL | NULL    | NULL | 498529 | 500000.00 |   100.00 |       9.90 | Using where |
+------+-------------+------------+------+---------------+------+---------+------+--------+-----------+----------+------------+-------------+
```

In the second query `filtered` (the estimate, 100%) and `r_filtered` (the actual, 9.9%) disagree: the same "estimate versus actual" comparison as in PostgreSQL. `ANALYZE FORMAT=JSON` gives timings and page accesses:

```sql
ANALYZE FORMAT=JSON SELECT * FROM big_orders WHERE customer_id = 4242\G
```

```text
*************************** 1. row ***************************
ANALYZE: {
  "query_optimization": {
    "r_total_time_ms": 0.076202073
  },
  "query_block": {
    "select_id": 1,
    "cost": 0.01977232,
    "r_loops": 1,
    "r_total_time_ms": 0.053049443,
    "nested_loop": [
      {
        "table": {
          "table_name": "big_orders",
          "access_type": "ref",
          "possible_keys": ["ix_orders_customer"],
          "key": "ix_orders_customer",
          "key_length": "4",
          "used_key_parts": ["customer_id"],
          "ref": ["const"],
          "loops": 1,
          "r_loops": 1,
          "rows": 10,
          "r_rows": 10,
          "cost": 0.01977232,
          "r_table_time_ms": 0.043430031,
          "r_other_time_ms": 0.005223822,
          "r_engine_stats": {
            "pages_accessed": 34
          },
          "filtered": 100,
          "r_filtered": 100
        }
      }
    ]
  }
}
```

MariaDB's **ignored indexes** (10.6+) are the counterpart of MySQL's invisible indexes:

```sql
ALTER TABLE big_orders ALTER INDEX ix_orders_customer IGNORED;
EXPLAIN SELECT * FROM big_orders WHERE customer_id = 4242;
ALTER TABLE big_orders ALTER INDEX ix_orders_customer NOT IGNORED;
```

```text
+------+-------------+------------+------+---------------+------+---------+------+--------+-------------+
| id   | select_type | table      | type | possible_keys | key  | key_len | ref  | rows   | Extra       |
+------+-------------+------------+------+---------------+------+---------+------+--------+-------------+
|    1 | SIMPLE      | big_orders | ALL  | NULL          | NULL | NULL    | NULL | 498529 | Using where |
+------+-------------+------------+------+---------------+------+---------+------+--------+-------------+
```

Other MariaDB differences worth knowing: `EXPLAIN` has no `partitions`/`filtered` columns unless requested (`EXPLAIN PARTITIONS`, `EXPLAIN EXTENDED`); MariaDB 11 replaced the optimizer's cost model with one based on measured engine costs; and `optimizer_trace` exists in both MySQL and MariaDB to see why a plan was chosen.

---

## 18. SQLite

SQLite's planner is simpler (nested loops only, with automatic indexes and Bloom filters as accelerators) but follows the same index rules. `EXPLAIN QUERY PLAN` prints a compact tree; `EXPLAIN` (without `QUERY PLAN`) prints the bytecode program, which is rarely needed. In the `sqlite3` shell, `.eqp on` prints the plan before every query's result. A 500,000-row `big_orders` table is added to a copy of the shop database:

```sql
-- file: g10-sqlite-setup.sql
CREATE TABLE big_orders (
  order_id    INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL,
  status      TEXT NOT NULL,
  ordered_at  TEXT NOT NULL,
  amount      REAL NOT NULL
);
WITH RECURSIVE g(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM g WHERE n < 500000)
INSERT INTO big_orders
SELECT n, 1 + (n * 7919) % 50000,
       CASE WHEN n % 100 = 0 THEN 'pending' WHEN n % 33 = 0 THEN 'cancelled' ELSE 'delivered' END,
       strftime('%Y-%m-%d %H:%M:%S', '2022-01-01', '+' || n || ' minutes'),
       5 + (n * 31) % 495
FROM g;
```

### 18.1 Reading EXPLAIN QUERY PLAN

SQLite 3.55:

```sql
EXPLAIN QUERY PLAN SELECT * FROM big_orders WHERE order_id = 42;
EXPLAIN QUERY PLAN SELECT * FROM big_orders WHERE customer_id = 4242;
CREATE INDEX ix_orders_cust_date ON big_orders (customer_id, ordered_at);
EXPLAIN QUERY PLAN SELECT * FROM big_orders WHERE customer_id = 4242;
EXPLAIN QUERY PLAN SELECT order_id, ordered_at FROM big_orders WHERE customer_id = 4242 ORDER BY ordered_at DESC;
EXPLAIN QUERY PLAN SELECT * FROM big_orders WHERE customer_id = 4242 ORDER BY amount;
EXPLAIN QUERY PLAN SELECT * FROM big_orders WHERE ordered_at >= '2022-06-01' AND ordered_at < '2022-06-02';
EXPLAIN QUERY PLAN SELECT o.order_id, c.name FROM orders o JOIN customers c ON c.customer_id = o.customer_id WHERE c.country = 'IT';
EXPLAIN QUERY PLAN SELECT status, count(*) FROM big_orders GROUP BY status;
```

```text
QUERY PLAN
`--SEARCH big_orders USING INTEGER PRIMARY KEY (rowid=?)
QUERY PLAN
`--SCAN big_orders
QUERY PLAN
`--SEARCH big_orders USING INDEX ix_orders_cust_date (customer_id=?)
QUERY PLAN
`--SEARCH big_orders USING COVERING INDEX ix_orders_cust_date (customer_id=?)
QUERY PLAN
|--SEARCH big_orders USING INDEX ix_orders_cust_date (customer_id=?)
`--USE TEMP B-TREE FOR ORDER BY
QUERY PLAN
`--SCAN big_orders
QUERY PLAN
|--SCAN c
`--SEARCH o USING COVERING INDEX orders_customer_id_idx (customer_id=?)
QUERY PLAN
|--SCAN big_orders
`--USE TEMP B-TREE FOR GROUP BY
```

| Term | Meaning |
|---|---|
| `SCAN t` | full table scan |
| `SCAN t USING [COVERING] INDEX i` | full scan of an index (for order, or because it covers) |
| `SEARCH t USING INDEX i (a=? AND b>?)` | index lookup; the parenthesis shows which index columns are constrained |
| `SEARCH t USING INTEGER PRIMARY KEY (rowid=?)` | rowid lookup, the fastest access |
| `COVERING INDEX` | no table lookup needed (the rowid is in every index entry, so `order_id` above is free) |
| `USE TEMP B-TREE FOR ORDER BY / GROUP BY / DISTINCT` | an explicit sort |
| `AUTOMATIC [COVERING] INDEX` | SQLite builds a temporary index for this query only |
| `BLOOM FILTER ON t (...)` | a Bloom filter skips lookups that cannot match |
| `MULTI-INDEX OR` | each `OR` branch uses its own index |

The nesting order of a join is the order of the lines: the first table is the outer loop. `ORDER BY ordered_at DESC` after `customer_id = ?` needed no sort (the composite index delivers it), while `ORDER BY amount` did. The plain range on `ordered_at` found no index whose **leading** column is `ordered_at` and scanned.

### 18.2 ANALYZE and skip-scan

SQLite has had skip-scan for years, but only uses it when `ANALYZE` has shown that the leading column has few distinct values:

```sql
CREATE INDEX ix_orders_status_date ON big_orders (status, ordered_at);
EXPLAIN QUERY PLAN SELECT count(*) FROM big_orders WHERE ordered_at >= '2022-06-01' AND ordered_at < '2022-06-02';
ANALYZE;
SELECT * FROM sqlite_stat1 WHERE tbl = 'big_orders';
EXPLAIN QUERY PLAN SELECT count(*) FROM big_orders WHERE ordered_at >= '2022-06-01' AND ordered_at < '2022-06-02';
```

```text
QUERY PLAN
`--SCAN big_orders USING COVERING INDEX ix_orders_cust_date
╭────────────┬───────────────────────┬─────────────────╮
│    tbl     │          idx          │      stat       │
╞════════════╪═══════════════════════╪═════════════════╡
│ big_orders │ ix_orders_status_date │ 500000 166667 1 │
│ big_orders │ ix_orders_cust_date   │ 500000 10 1     │
╰────────────┴───────────────────────┴─────────────────╯
QUERY PLAN
`--SEARCH big_orders USING COVERING INDEX ix_orders_status_date (ANY(status) AND ordered_at>? AND ordered_at<?)
```

`sqlite_stat1.stat` reads "500,000 rows; on average 166,667 rows per distinct `status`; 1 row per distinct (`status`, `ordered_at`)". With that knowledge the planner switched from scanning a whole index to a skip scan, shown as `ANY(status)`. Without `ANALYZE` SQLite assumes every index is selective, which can lead to poor index choices on low-cardinality columns. `PRAGMA optimize` (run periodically, or before closing long-lived connections) runs `ANALYZE` only where it is likely to help, and is the recommended routine.

### 18.3 OR, functions, automatic indexes, LIKE

```sql
EXPLAIN QUERY PLAN SELECT * FROM big_orders WHERE customer_id = 4242 OR amount = 7;
EXPLAIN QUERY PLAN SELECT * FROM big_orders WHERE customer_id = 4242 OR order_id = 7;
EXPLAIN QUERY PLAN SELECT * FROM big_orders WHERE substr(ordered_at, 1, 4) = '2023';
```

```text
QUERY PLAN
`--SCAN big_orders
QUERY PLAN
`--MULTI-INDEX OR
   |--INDEX 1
   |  `--SEARCH big_orders USING INDEX ix_orders_cust_date (customer_id=?)
   `--INDEX 2
      `--SEARCH big_orders USING INTEGER PRIMARY KEY (rowid=?)
QUERY PLAN
`--SCAN big_orders
```

An `OR` with an unindexed branch scans; when every branch is indexed SQLite runs one search per branch (`MULTI-INDEX OR`), the counterpart of PostgreSQL's BitmapOr. Functions on columns defeat indexes as everywhere else; SQLite supports indexes on expressions (`CREATE INDEX ... ON t (substr(ordered_at, 1, 4))`) with the same "same expression" rule. With dates stored as ISO-8601 text, the sargable form is a string range, which sorts correctly:

```sql
.timer on
SELECT count(*), sum(amount) FROM big_orders WHERE substr(ordered_at, 1, 7) = '2022-06';
SELECT count(*), sum(amount) FROM big_orders WHERE ordered_at >= '2022-06' AND ordered_at < '2022-07';
.timer off
EXPLAIN QUERY PLAN SELECT count(*), sum(amount) FROM big_orders WHERE ordered_at >= '2022-06' AND ordered_at < '2022-07';
```

```text
╭──────────┬─────────────╮
│ count(*) │ sum(amount) │
╞══════════╪═════════════╡
│    43200 │  10886625.0 │
╰──────────┴─────────────╯
Run Time: real 0.060182 user 0.055907 sys 0.004280
╭──────────┬─────────────╮
│ count(*) │ sum(amount) │
╞══════════╪═════════════╡
│    43200 │  10886625.0 │
╰──────────┴─────────────╯
Run Time: real 0.009108 user 0.008079 sys 0.001021
QUERY PLAN
`--SEARCH big_orders USING INDEX ix_orders_status_date (ANY(status) AND ordered_at>? AND ordered_at<?)
```

When no index exists for a join, SQLite may build an **automatic index** for the duration of the query (and a Bloom filter to skip hopeless probes). Seeing `AUTOMATIC INDEX` regularly in a plan means a permanent index is missing:

```sql
CREATE TEMP TABLE wanted (cid INTEGER);
INSERT INTO wanted VALUES (1), (2), (3);
EXPLAIN QUERY PLAN SELECT * FROM customers c JOIN wanted w ON w.cid = c.customer_id;
EXPLAIN QUERY PLAN SELECT * FROM wanted w JOIN big_orders o ON o.amount = w.cid;
```

```text
QUERY PLAN
|--SCAN w
`--SEARCH c USING INTEGER PRIMARY KEY (rowid=?)
QUERY PLAN
|--SCAN w
|--BLOOM FILTER ON o (amount=?)
`--SEARCH o USING AUTOMATIC COVERING INDEX (amount=?)
```

`LIKE` in SQLite is case-insensitive for ASCII by default, so an ordinary (case-sensitive, `BINARY` collation) index cannot serve a prefix `LIKE`. Either make `LIKE` case-sensitive, or index the column with `COLLATE NOCASE` (the shop's `customers.email` has an automatic unique index):

```sql
EXPLAIN QUERY PLAN SELECT * FROM customers WHERE email LIKE 'ali%';
PRAGMA case_sensitive_like = ON;
EXPLAIN QUERY PLAN SELECT * FROM customers WHERE email LIKE 'ali%';
PRAGMA case_sensitive_like = OFF;
CREATE INDEX ix_cust_email_nocase ON customers (email COLLATE NOCASE);
EXPLAIN QUERY PLAN SELECT * FROM customers WHERE email LIKE 'ali%';
DROP INDEX ix_cust_email_nocase;
```

```text
QUERY PLAN
`--SCAN customers
QUERY PLAN
`--SEARCH customers USING INDEX sqlite_autoindex_customers_1 (email>? AND email<?)
QUERY PLAN
`--SEARCH customers USING INDEX ix_cust_email_nocase (email>? AND email<?)
```

(The `case_sensitive_like` pragma is deprecated and may be omitted from builds compiled with `SQLITE_OMIT_DEPRECATED`; the `NOCASE` index is the durable solution. `GLOB`, which is always case-sensitive, can use a `BINARY` index for prefixes.)

SQLite also supports partial indexes (`CREATE INDEX ... WHERE ...`), indexes on expressions, `WITHOUT ROWID` tables ([section 2.4](#24-sqlite-everything-is-a-b-tree)) and `REINDEX`. It has no hash, GIN or GiST indexes, but full-text search (FTS5) and R-trees (spatial) are built-in virtual table modules.

---

## 19. SQL Server and Oracle in brief

These engines were not available for this guide; the snippets are syntax references only.

```sql
-- SQL Server 2025 (not run)
SET STATISTICS IO, TIME ON;                    -- logical reads and CPU time per statement
SET SHOWPLAN_XML ON;                           -- estimated plan (or "Include Actual Execution Plan" in SSMS)
CREATE NONCLUSTERED INDEX ix_orders_cust_date
    ON dbo.big_orders (customer_id, ordered_at)
    INCLUDE (amount)                           -- covering, like PostgreSQL INCLUDE
    WHERE status = 'pending'                   -- filtered (partial) index
    WITH (ONLINE = ON);                        -- like CREATE INDEX CONCURRENTLY (Enterprise edition)
ALTER INDEX ix_orders_cust_date ON dbo.big_orders REBUILD WITH (ONLINE = ON);
UPDATE STATISTICS dbo.big_orders WITH FULLSCAN;
SELECT * FROM dbo.big_orders WITH (INDEX (ix_orders_cust_date)) WHERE customer_id = 42;   -- table hint
SELECT * FROM dbo.big_orders WHERE customer_id = 42 OPTION (RECOMPILE);                   -- per-execution plan
```

SQL Server tables are clustered on one index (by default the primary key), like InnoDB; tables without one are heaps. The Query Store (`sys.query_store_*`) records plans and runtime statistics over time and can force a known good plan.

```sql
-- Oracle Database 23ai (not run)
EXPLAIN PLAN FOR SELECT * FROM big_orders WHERE customer_id = 42;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);                                 -- estimated plan
SELECT /*+ GATHER_PLAN_STATISTICS */ * FROM big_orders WHERE customer_id = 42;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT => 'ALLSTATS LAST'));  -- actual rows (A-Rows) vs E-Rows
CREATE INDEX ix_orders_cust_date ON big_orders (customer_id, ordered_at) ONLINE;
ALTER INDEX ix_orders_cust_date INVISIBLE;                               -- invisible indexes, like MySQL
EXEC DBMS_STATS.GATHER_TABLE_STATS(USER, 'BIG_ORDERS');
SELECT /*+ INDEX(o ix_orders_cust_date) */ * FROM big_orders o WHERE customer_id = 42;  -- optimizer hint
```

Oracle heap tables are like PostgreSQL's, index-organized tables (`ORGANIZATION INDEX`) like InnoDB's. Oracle has function-based, bitmap (for low-cardinality analytics columns), reverse-key, and global/local partitioned indexes.

---

## Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Indexing every column "just in case" | slow writes, large database, indexes never used | index for actual queries; drop unused and redundant indexes ([9.4](#94-finding-unused-and-duplicate-indexes)) |
| Wrong column order in a composite index | index used only for the first column, or not at all | equality columns first, then range/sort column ([4.4](#44-multicolumn-indexes-and-the-column-order-rule)) |
| Function or cast on the indexed column | `Filter:` instead of `Index Cond:`, seq scan | rewrite as a range on the raw column, or create an expression index |
| Parameter bound with a different type | seq scan only from the application, fine in psql | bind parameters with the column's type; check the `Filter` line for casts |
| `LIKE 'abc%'` not using a B-tree under a non-C collation | seq scan on prefix searches | `text_pattern_ops` index or `C` collation |
| `LIKE '%abc%'` on a B-tree | seq scan | `pg_trgm` GIN index or full-text search |
| Statistics stale after bulk load | wildly wrong `rows` estimates, nested loops over huge inputs | `ANALYZE` after bulk changes |
| Correlated columns | multi-column `AND` underestimated, `GROUP BY` overestimated | `CREATE STATISTICS` |
| Treating `EXPLAIN` estimates as facts | "the plan looks cheap" but the query is slow | always confirm with `EXPLAIN (ANALYZE, BUFFERS)` |
| Running `EXPLAIN ANALYZE` on a write | data actually modified | wrap in `BEGIN ... ROLLBACK` |
| Comparing timings of cold and warm runs | inconsistent "improvements" | compare buffers, run several times, note cache state |
| Deep `OFFSET` pagination | pages get slower the further you go; duplicates/skips | keyset pagination with a unique sort key |
| N+1 queries from an ORM | thousands of tiny identical queries in `pg_stat_statements` | join, `= ANY(array)`, eager loading |
| `SELECT count(*)` for "are there any rows?" | full scan for a yes/no question | `EXISTS`, or `LIMIT` the count |
| Plain `CREATE INDEX` on a busy table | writes block for the duration of the build | `CREATE INDEX CONCURRENTLY`; check for `INVALID` afterwards |
| Leaving invalid indexes after failed concurrent builds | write overhead without read benefit | `SELECT ... FROM pg_index WHERE NOT indisvalid`, drop and rebuild |
| Expecting index-only scans on a busy table | `Heap Fetches` close to row count | make sure autovacuum keeps up (tune per table) |
| Global `work_mem` set very high | out-of-memory under concurrency | raise it per role, per transaction, or per query |
| `random_page_cost = 4` on SSDs | index scans avoided in favour of seq scans | 1.1-2 on SSD/NVMe |
| Partitioning without filtering on the key | every query scans all partitions; slower planning | choose the key that queries filter on; keep partition counts moderate |
| Unique constraint expected across partitions | `ERROR: UNIQUE constraint on partitioned table must include all partitioning columns` | include the key, or enforce uniqueness elsewhere |
| MySQL: string column compared with a number | full scan, warning 1739, surprising matches | quote the value / bind as string |
| MySQL: dropping an index to "see what happens" | slow rebuild if it was needed | make it `INVISIBLE` (MariaDB: `IGNORED`) first |
| SQLite: no `ANALYZE` | poor index choice, no skip scan | `PRAGMA optimize` periodically |

---

## Cheat sheet

```sql
-- PostgreSQL: index forms
CREATE INDEX ix ON t (a);                                  -- B-tree
CREATE INDEX ix ON t (a, b DESC NULLS LAST);               -- composite, with directions
CREATE UNIQUE INDEX ix ON t (a) NULLS NOT DISTINCT;        -- unique, one NULL allowed
CREATE INDEX ix ON t (a) WHERE status = 'pending';         -- partial
CREATE INDEX ix ON t (lower(email));                       -- expression (IMMUTABLE only)
CREATE INDEX ix ON t (a, b) INCLUDE (c);                   -- covering
CREATE INDEX ix ON t (email text_pattern_ops);             -- LIKE 'x%' under non-C collation
CREATE INDEX ix ON t USING gin (jsonb_col jsonb_path_ops); -- jsonb @>
CREATE INDEX ix ON t USING gin (arr);                      -- array @> && <@
CREATE INDEX ix ON t USING gin (txt gin_trgm_ops);         -- LIKE/ILIKE '%x%' (pg_trgm)
CREATE INDEX ix ON t USING gist (range_col);               -- && @> on ranges, KNN
CREATE INDEX ix ON t USING spgist (ip inet_ops);           -- inet <<, points, text ^@
CREATE INDEX ix ON t USING brin (ts) WITH (pages_per_range = 64);  -- huge, naturally ordered
CREATE INDEX ix ON t USING hash (long_text);               -- = only
ALTER TABLE t ADD EXCLUDE USING gist (room WITH =, during WITH &&);  -- btree_gist
CREATE INDEX CONCURRENTLY ix ON t (a);                     -- no write blocking, not in a transaction
DROP INDEX CONCURRENTLY ix;
REINDEX INDEX CONCURRENTLY ix;
SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;   -- failed concurrent builds

-- PostgreSQL: EXPLAIN
EXPLAIN SELECT ...;                                        -- estimated plan
EXPLAIN (ANALYZE) SELECT ...;                              -- run it; BUFFERS on by default (18+)
EXPLAIN (ANALYZE, BUFFERS, VERBOSE, SETTINGS, WAL, SERIALIZE, MEMORY) ...;
EXPLAIN (ANALYZE, TIMING OFF, BUFFERS OFF) ...;            -- lower overhead / quieter output
EXPLAIN (COSTS OFF) ...;   EXPLAIN (FORMAT JSON) ...;   EXPLAIN (GENERIC_PLAN) ... $1 ...;
BEGIN; EXPLAIN ANALYZE UPDATE ...; ROLLBACK;               -- safe for writes
-- read: rows est vs actual (per loop!), loops, Buffers, Filter vs Index Cond,
-- Rows Removed by Filter, Heap Fetches, Index Searches, Sort Method/Disk, Batches

-- PostgreSQL: statistics
ANALYZE t;                     ANALYZE t (col);
ALTER TABLE t ALTER COLUMN c SET STATISTICS 1000;
ALTER TABLE t ALTER COLUMN c SET (n_distinct = -0.1);
CREATE STATISTICS s (dependencies, ndistinct, mcv) ON a, b FROM t;
SELECT * FROM pg_stats WHERE tablename = 't';   SELECT * FROM pg_stats_ext;

-- PostgreSQL: monitoring
CREATE EXTENSION pg_stat_statements;  -- needs shared_preload_libraries
SELECT calls, total_exec_time, mean_exec_time, rows, query
FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 20;
LOAD 'auto_explain'; SET auto_explain.log_min_duration = '200ms'; SET auto_explain.log_analyze = on;
SELECT relname, seq_scan, idx_scan, n_dead_tup, last_autoanalyze FROM pg_stat_user_tables;
SELECT indexrelname, idx_scan, last_idx_scan FROM pg_stat_user_indexes;

-- PostgreSQL: settings
SET work_mem = '64MB';  SET LOCAL work_mem = '256MB';  SET random_page_cost = 1.1;
SET plan_cache_mode = force_custom_plan;  SET enable_seqscan = off;  -- diagnosis only
SET enable_partitionwise_join = on;  SET enable_partitionwise_aggregate = on;

-- Sargable rewrites
WHERE ts >= '2024-01-01' AND ts < '2025-01-01'              -- not extract(year FROM ts) = 2024
WHERE col = 42                                              -- not col::text = '42', not col = 42.0
SELECT ... WHERE a = 1 UNION SELECT ... WHERE b = 2         -- OR across joined tables
WHERE (ts, id) < ($last_ts, $last_id) ORDER BY ts DESC, id DESC LIMIT 20   -- keyset pagination
SELECT EXISTS (SELECT 1 FROM t WHERE ...);                  -- instead of count(*) > 0
SELECT reltuples::bigint FROM pg_class WHERE oid = 't'::regclass;   -- approximate count

-- PostgreSQL: partitioning
CREATE TABLE p (...) PARTITION BY RANGE (ts);    -- LIST (col) / HASH (col)
CREATE TABLE p_2026 PARTITION OF p FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');
CREATE TABLE p_x PARTITION OF p FOR VALUES IN ('IT', 'ES');
CREATE TABLE p_0 PARTITION OF p FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE p_def PARTITION OF p DEFAULT;
ALTER TABLE p ATTACH PARTITION t FOR VALUES FROM (...) TO (...);
ALTER TABLE p DETACH PARTITION t [CONCURRENTLY];
CREATE INDEX ix ON ONLY p (c);  CREATE INDEX CONCURRENTLY ix_0 ON p_0 (c);  ALTER INDEX ix ATTACH PARTITION ix_0;

-- MySQL 8.4 / MariaDB 11.4
EXPLAIN SELECT ...;   EXPLAIN FORMAT=TREE SELECT ...;   EXPLAIN FORMAT=JSON SELECT ...;
EXPLAIN ANALYZE SELECT ...;                         -- MySQL; MariaDB: ANALYZE [FORMAT=JSON] SELECT ...
CREATE INDEX ix ON t (a, b DESC);   CREATE INDEX ix ON t ((YEAR(ts)));   -- functional index
ALTER TABLE t ALTER INDEX ix INVISIBLE;             -- MariaDB: ALTER INDEX ix IGNORED
SET SESSION optimizer_switch = 'use_invisible_indexes=on';
ANALYZE TABLE t;   ANALYZE TABLE t UPDATE HISTOGRAM ON c WITH 64 BUCKETS;
SELECT * FROM sys.schema_redundant_indexes;  SELECT * FROM sys.schema_unused_indexes;
SELECT * FROM t FORCE INDEX (ix) WHERE ...;          -- index hint

-- SQLite 3.55
EXPLAIN QUERY PLAN SELECT ...;      .eqp on      .timer on
ANALYZE;   PRAGMA optimize;   SELECT * FROM sqlite_stat1;
CREATE INDEX ix ON t (a) WHERE b IS NOT NULL;  CREATE INDEX ix ON t (lower(a));
CREATE INDEX ix ON t (a COLLATE NOCASE);       -- for case-insensitive LIKE 'x%'
CREATE TABLE t (k TEXT PRIMARY KEY, v) WITHOUT ROWID;   -- clustered on PK
```

---

## Official references

PostgreSQL 19:

- Indexes (chapter): https://www.postgresql.org/docs/19/indexes.html
- Index types: https://www.postgresql.org/docs/19/indexes-types.html
- Multicolumn indexes: https://www.postgresql.org/docs/19/indexes-multicolumn.html
- Combining multiple indexes: https://www.postgresql.org/docs/19/indexes-bitmap-scans.html
- Index-only scans and covering indexes: https://www.postgresql.org/docs/19/indexes-index-only-scans.html
- Partial indexes: https://www.postgresql.org/docs/19/indexes-partial.html
- Indexes on expressions: https://www.postgresql.org/docs/19/indexes-expressional.html
- Operator classes: https://www.postgresql.org/docs/19/indexes-opclass.html
- B-tree implementation: https://www.postgresql.org/docs/19/btree.html
- GIN: https://www.postgresql.org/docs/19/gin.html, GiST: https://www.postgresql.org/docs/19/gist.html, SP-GiST: https://www.postgresql.org/docs/19/spgist.html, BRIN: https://www.postgresql.org/docs/19/brin.html, Hash: https://www.postgresql.org/docs/19/hash-index.html
- CREATE INDEX: https://www.postgresql.org/docs/19/sql-createindex.html
- REINDEX: https://www.postgresql.org/docs/19/sql-reindex.html
- Database physical storage (pages, TOAST, visibility map): https://www.postgresql.org/docs/19/storage.html
- Using EXPLAIN: https://www.postgresql.org/docs/19/using-explain.html
- EXPLAIN: https://www.postgresql.org/docs/19/sql-explain.html
- Statistics used by the planner: https://www.postgresql.org/docs/19/planner-stats.html
- Extended statistics / CREATE STATISTICS: https://www.postgresql.org/docs/19/sql-createstatistics.html
- Query planning configuration (costs, enable_*): https://www.postgresql.org/docs/19/runtime-config-query.html
- Resource consumption (work_mem, I/O): https://www.postgresql.org/docs/19/runtime-config-resource.html
- Table partitioning: https://www.postgresql.org/docs/19/ddl-partitioning.html
- Parallel query: https://www.postgresql.org/docs/19/parallel-query.html
- pg_stat_statements: https://www.postgresql.org/docs/19/pgstatstatements.html
- auto_explain: https://www.postgresql.org/docs/19/auto-explain.html
- pg_trgm: https://www.postgresql.org/docs/19/pgtrgm.html, btree_gist: https://www.postgresql.org/docs/19/btree-gist.html
- pageinspect: https://www.postgresql.org/docs/19/pageinspect.html, pgstattuple: https://www.postgresql.org/docs/19/pgstattuple.html, pg_visibility: https://www.postgresql.org/docs/19/pgvisibility.html
- Cumulative statistics system (pg_stat_*): https://www.postgresql.org/docs/19/monitoring-stats.html

MySQL 8.4:

- Optimization (chapter): https://dev.mysql.com/doc/refman/8.4/en/optimization.html
- How MySQL uses indexes: https://dev.mysql.com/doc/refman/8.4/en/mysql-indexes.html
- EXPLAIN output format: https://dev.mysql.com/doc/refman/8.4/en/explain-output.html
- EXPLAIN statement (FORMAT=TREE, ANALYZE): https://dev.mysql.com/doc/refman/8.4/en/explain.html
- Clustered and secondary indexes: https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html
- Invisible indexes: https://dev.mysql.com/doc/refman/8.4/en/invisible-indexes.html
- Functional key parts (CREATE INDEX): https://dev.mysql.com/doc/refman/8.4/en/create-index.html
- Skip scan range access: https://dev.mysql.com/doc/refman/8.4/en/range-optimization.html
- Optimizer statistics (histograms): https://dev.mysql.com/doc/refman/8.4/en/optimizer-statistics.html
- InnoDB persistent statistics: https://dev.mysql.com/doc/refman/8.4/en/innodb-persistent-stats.html
- Partitioning: https://dev.mysql.com/doc/refman/8.4/en/partitioning.html
- sys schema: https://dev.mysql.com/doc/refman/8.4/en/sys-schema.html

MariaDB 11.4:

- ANALYZE statement: https://mariadb.com/kb/en/analyze-statement/
- EXPLAIN: https://mariadb.com/kb/en/explain/
- Ignored indexes: https://mariadb.com/kb/en/ignored-indexes/
- Engine-independent table statistics: https://mariadb.com/kb/en/engine-independent-table-statistics/
- Optimization and indexes: https://mariadb.com/kb/en/optimization-and-indexes/

SQLite:

- EXPLAIN QUERY PLAN: https://www.sqlite.org/eqp.html
- The SQLite query optimizer overview: https://www.sqlite.org/optoverview.html
- Query planning: https://www.sqlite.org/queryplanner.html
- ANALYZE: https://www.sqlite.org/lang_analyze.html, PRAGMA optimize: https://www.sqlite.org/pragma.html#pragma_optimize
- Partial indexes: https://www.sqlite.org/partialindex.html, indexes on expressions: https://www.sqlite.org/expridx.html
- WITHOUT ROWID tables: https://www.sqlite.org/withoutrowid.html
- Database file format: https://www.sqlite.org/fileformat.html
