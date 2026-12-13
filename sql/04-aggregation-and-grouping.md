# Aggregation and Grouping

This guide covers everything that collapses many rows into fewer rows: the aggregate functions (`count`, `sum`, `avg`, `min`, `max` and their NULL rules), `GROUP BY` and the rules about which columns you may select, `HAVING`, the `FILTER` clause and conditional aggregation, pivoting rows into columns, aggregates that build strings, arrays and JSON documents, boolean and statistical aggregates, ordered-set aggregates (percentiles, median, mode) and hypothetical-set aggregates, multi-level totals with `GROUPING SETS`, `ROLLUP` and `CUBE`, and the classic bug of double counting after a join. It closes with how the engines execute an aggregation (hash versus sort) and what that means for performance.

The examples use the shared `shop` database described in [the sample database](00-sample-database.md). Joins and subqueries are covered in [Joins, set operations and subqueries](03-joins-set-operations-and-subqueries.md); scalar functions used inside aggregates (date arithmetic, string functions, `CASE`) in [Expressions and built-in functions](05-expressions-and-built-in-functions.md); running totals, rankings and "aggregate without collapsing" in [Window functions and CTEs](06-window-functions-and-ctes.md); JSON and array types in depth in [JSON, arrays, full-text and special types](08-json-arrays-full-text-and-special-types.md); writing your own aggregate functions in [Views, functions, procedures and triggers](12-views-functions-procedures-and-triggers.md); and index design and plan reading in [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md).

> **Every example was run.** PostgreSQL 19.0 is the primary dialect; MySQL 8.4.13, MariaDB 11.4.14 and SQLite 3.55.0 are shown wherever they differ. All outputs were copied from real runs against the `shop` sample data: psql's aligned format (NULL shown as `(null)`), `mysql --table` / `mariadb --table` (NULL shown as `NULL`), and `sqlite3 -box` with `.nullvalue NULL`. The PostgreSQL session time zone is UTC. SQL Server 2025 and Oracle 23ai snippets are labelled "(not run)".

## Table of Contents

1. [Aggregate functions and NULL](#1-aggregate-functions-and-null)
2. [GROUP BY: rules and dialects](#2-group-by-rules-and-dialects)
3. [WHERE versus HAVING](#3-where-versus-having)
4. [Grouping by expressions: time periods and buckets](#4-grouping-by-expressions-time-periods-and-buckets)
5. [Conditional aggregation: FILTER and CASE](#5-conditional-aggregation-filter-and-case)
6. [Pivoting rows into columns](#6-pivoting-rows-into-columns)
7. [Collecting values: strings, arrays and JSON](#7-collecting-values-strings-arrays-and-json)
8. [Boolean and bitwise aggregates](#8-boolean-and-bitwise-aggregates)
9. [Statistical aggregates](#9-statistical-aggregates)
10. [Ordered-set aggregates: percentiles, median, mode](#10-ordered-set-aggregates-percentiles-median-mode)
11. [Hypothetical-set aggregates](#11-hypothetical-set-aggregates)
12. [GROUPING SETS, ROLLUP and CUBE](#12-grouping-sets-rollup-and-cube)
13. [Counting distinct combinations](#13-counting-distinct-combinations)
14. [Joins and aggregation: avoiding double counting](#14-joins-and-aggregation-avoiding-double-counting)
15. [Report recipes on the shop data](#15-report-recipes-on-the-shop-data)
16. [Aggregates, window functions and user-defined aggregates](#16-aggregates-window-functions-and-user-defined-aggregates)
17. [Performance: how aggregation is executed](#17-performance-how-aggregation-is-executed)
18. [Common pitfalls](#common-pitfalls)
19. [Cheat sheet](#cheat-sheet)
20. [Official references](#official-references)

---

## 1. Aggregate functions and NULL

An aggregate function takes a set of input rows and returns one value. Without `GROUP BY`, the whole result of `FROM ... WHERE` is one group, so the query returns exactly one row, even when no rows matched. With `GROUP BY`, each group produces one row.

The five core aggregates are defined by the SQL standard and exist in every engine:

| Function | Returns | Ignores NULL inputs | On zero input rows |
|---|---|---|---|
| `count(*)` | number of rows | (counts rows, not values) | `0` |
| `count(expr)` | number of rows where `expr IS NOT NULL` | yes | `0` |
| `count(DISTINCT expr)` | number of distinct non-NULL values | yes | `0` |
| `sum(expr)` | total | yes | `NULL` |
| `avg(expr)` | arithmetic mean of the non-NULL values | yes | `NULL` |
| `min(expr)` / `max(expr)` | smallest / largest value under the type's ordering | yes | `NULL` |

### 1.1 count(*), count(col) and count(DISTINCT col)

`count(*)` counts rows. `count(col)` counts rows in which `col` is not NULL. `count(DISTINCT col)` counts distinct non-NULL values. They answer three different questions, and mixing them up is one of the most common reporting bugs.

```sql
SELECT count(*)                    AS orders,
       count(shipped_at)           AS shipped,
       count(DISTINCT customer_id) AS buyers,
       count(DISTINCT status)      AS statuses
FROM orders;
```

```text
 orders | shipped | buyers | statuses 
--------+---------+--------+----------
     18 |      12 |      8 |        5
(1 row)
```

Six orders have `shipped_at IS NULL` (pending, paid or cancelled), so `count(shipped_at)` is 12, not 18. Only 8 of the 10 customers have ever ordered.

The `customers.city` column contains one NULL (Hugo Silva in Portugal has no city):

```sql
SELECT count(*)                              AS customers,
       count(city)                           AS with_city,
       count(DISTINCT city)                  AS distinct_cities,
       count(DISTINCT coalesce(city, '?'))   AS distinct_incl_unknown
FROM customers;
```

```text
 customers | with_city | distinct_cities | distinct_incl_unknown 
-----------+-----------+-----------------+-----------------------
        10 |         9 |               9 |                    10
(1 row)
```

`count(DISTINCT city)` does not count NULL as a value. If "unknown" should be one more bucket, map it to a sentinel with `coalesce` first, as in the last column.

`count(1)`, `count(0)` and `count('x')` are all equivalent to `count(*)`, because the constant is never NULL. They are not faster: PostgreSQL even has a dedicated zero-argument `count(*)` implementation that skips evaluating any argument, so prefer `count(*)` for clarity.

### 1.2 sum, avg, min, max

```sql
SELECT sum(quantity * unit_price) AS revenue,
       avg(quantity * unit_price) AS avg_line,
       min(unit_price)            AS cheapest_unit,
       max(unit_price)            AS dearest_unit
FROM order_items;
```

```text
 revenue  |       avg_line       | cheapest_unit | dearest_unit 
----------+----------------------+---------------+--------------
 11840.63 | 381.9558064516129032 |         14.50 |      2199.00
(1 row)
```

`min` and `max` work on any type with an ordering: numbers, text (using the column's collation), dates and timestamps, and in PostgreSQL also arrays, ranges, `inet`, enums and more.

```sql
SELECT min(name)       AS first_name_alphabetically,
       max(name)       AS last_name_alphabetically,
       min(created_at) AS first_signup,
       max(created_at) AS last_signup
FROM customers;
```

```text
 first_name_alphabetically | last_name_alphabetically |      first_signup      |      last_signup       
---------------------------+--------------------------+------------------------+------------------------
 Alice Martin              | Jonas Berg               | 2025-01-15 10:00:00+00 | 2026-03-14 10:30:00+00
(1 row)
```

### 1.3 NULL inputs are skipped, and that changes averages

Every aggregate except `count(*)` skips NULL inputs. For `avg` that means the denominator is the number of non-NULL values, not the number of rows:

```sql
SELECT sum(x)            AS sum_x,
       count(x)          AS count_x,
       count(*)          AS count_rows,
       avg(x)            AS avg_x,
       sum(x) / count(*) AS treat_null_as_zero
FROM (VALUES (10), (NULL), (20)) AS t(x);
```

```text
 sum_x | count_x | count_rows |        avg_x        | treat_null_as_zero 
-------+---------+------------+---------------------+--------------------
    30 |       2 |          3 | 15.0000000000000000 |                 10
(1 row)
```

Neither answer is wrong; they mean different things. `avg(x)` is "the mean of the known values". If a NULL really means zero (a product with no sales, a day with no rainfall), write `avg(coalesce(x, 0))` so the row counts in the denominator. Note also that `sum(x) / count(*)` here is integer division in PostgreSQL, because both operands are integers (30 / 3 happens to be exact).

### 1.4 The empty set: count is 0, everything else is NULL

When no rows reach the aggregate, `count` returns 0 but `sum`, `avg`, `min` and `max` return NULL. This is the standard behaviour, and it surprises people who expect `sum` of nothing to be 0.

```sql
SELECT count(*)   AS n,
       sum(price) AS total,
       avg(price) AS mean,
       min(price) AS lo,
       max(price) AS hi
FROM products
WHERE price > 10000;
```

```text
 n | total  |  mean  |   lo   |   hi   
---+--------+--------+--------+--------
 0 | (null) | (null) | (null) | (null)
(1 row)
```

Wrap `sum` in `coalesce` when a missing total should read as zero:

```sql
SELECT coalesce(sum(price), 0) AS total
FROM products
WHERE price > 10000;
```

```text
 total 
-------
     0
(1 row)
```

The rule "an aggregate without GROUP BY always returns one row" flips as soon as you add `GROUP BY`: with no input rows there are no groups, so there are no output rows at all.

```sql
SELECT category_id, count(*) AS n
FROM products
WHERE price > 10000
GROUP BY category_id;
```

```text
 category_id | n 
-------------+---
(0 rows)
```

That matters when such a query is used as a scalar subquery: `(SELECT count(*) FROM ... WHERE ...)` gives 0, but `(SELECT count(*) FROM ... WHERE ... GROUP BY x)` gives NULL for "no row". It also matters for `HAVING` (section 3).

SQLite has an extra function, `total()`, that behaves like `sum()` but always returns a floating-point value and returns `0.0` instead of NULL on empty input. It also never raises an integer-overflow error:

```sql
SELECT sum(price) AS sum_, total(price) AS total_ FROM products WHERE price > 10000;
SELECT sum(x) FROM (SELECT 9223372036854775807 AS x UNION ALL SELECT 1);
SELECT total(x) FROM (SELECT 9223372036854775807 AS x UNION ALL SELECT 1);
```

```text
╭──────┬────────╮
│ sum_ │ total_ │
╞══════╪════════╡
│ NULL │    0.0 │
╰──────┴────────╯
Error near line 2: integer overflow
╭────────────────────────╮
│        total(x)        │
╞════════════════════════╡
│ 9.2233720368547758e+18 │
╰────────────────────────╯
```

### 1.5 Result types: integer averages, overflow and precision

The type an aggregate returns differs between engines and drives how many decimals you see:

```sql
SELECT pg_typeof(count(*))          AS count_type,
       pg_typeof(sum(quantity))     AS sum_int,
       pg_typeof(avg(quantity))     AS avg_int,
       pg_typeof(sum(unit_price))   AS sum_numeric,
       pg_typeof(sum(quantity::real)) AS sum_real
FROM order_items;
SELECT avg(quantity), avg(quantity)::numeric(10,2) AS rounded, round(avg(quantity), 2) AS round2
FROM order_items;
```

```text
 count_type | sum_int | avg_int | sum_numeric | sum_real 
------------+---------+---------+-------------+----------
 bigint     | bigint  | numeric | numeric     | real
(1 row)

        avg         | rounded | round2 
--------------------+---------+--------
 1.2903225806451613 |    1.29 |   1.29
(1 row)
```

In PostgreSQL `count` returns `bigint`, `sum(integer)` returns `bigint` (so it cannot overflow on a 32-bit column), `sum(bigint)` and `avg` of any integer type return `numeric`, and `sum`/`avg` of `numeric` stay `numeric` with full precision.

MySQL and MariaDB return `DECIMAL` for `sum`/`avg` of exact types. The number of decimals for `avg` of an integer is controlled by `div_precision_increment` (default 4):

```sql
SELECT avg(quantity) AS avg_qty, sum(quantity) AS sum_qty,
       avg(unit_price) AS avg_price, sum(unit_price) AS sum_price
FROM order_items;
```

```text
+---------+---------+------------+-----------+
| avg_qty | sum_qty | avg_price  | sum_price |
+---------+---------+------------+-----------+
|  1.2903 |      40 | 369.943548 |  11468.25 |
+---------+---------+------------+-----------+
```

SQLite returns an integer from `sum` over integers (and raises "integer overflow" rather than wrap, as shown above), and always returns a floating-point value from `avg`. The `price` column in the SQLite version of the shop is `REAL`, so money sums are binary floating point there:

```sql
SELECT typeof(sum(quantity)) AS sum_t, typeof(avg(quantity)) AS avg_t, avg(quantity) AS avg_qty
FROM order_items;
SELECT sum(x) AS float_sum FROM (SELECT 0.1 AS x UNION ALL SELECT 0.2);
```

```text
╭─────────┬───────┬────────────────────╮
│  sum_t  │ avg_t │      avg_qty       │
╞═════════╪═══════╪════════════════════╡
│ integer │ real  │ 1.2903225806451613 │
╰─────────┴───────┴────────────────────╯
╭─────────────────────╮
│      float_sum      │
╞═════════════════════╡
│ 0.30000000000000004 │
╰─────────────────────╯
```

For money, use exact types (`numeric`/`DECIMAL`, or integer cents in SQLite) and round only for display. Data types are covered in [Data types, tables and constraints](02-data-types-tables-and-constraints.md).

### 1.6 DISTINCT inside other aggregates

Any regular aggregate accepts `DISTINCT`, which removes duplicate inputs before aggregating. It is mostly useful with `count`; with `sum` and `avg` it is almost always a bug, because two different rows can legitimately carry the same value:

```sql
SELECT sum(unit_price)          AS sum_all_lines,
       sum(DISTINCT unit_price) AS sum_distinct_prices,
       avg(DISTINCT quantity)   AS avg_distinct_quantities
FROM order_items;
```

```text
 sum_all_lines | sum_distinct_prices | avg_distinct_quantities 
---------------+---------------------+-------------------------
      11468.25 |             6774.88 |      2.0000000000000000
(1 row)
```

`sum(DISTINCT unit_price)` dropped every repeated price (for example 39.99 appears on three lines). If you reached for `DISTINCT` to undo duplicates created by a join, see section 14 for the correct fix.

### 1.7 Where aggregates may appear

Aggregates are evaluated after `FROM`, `WHERE` and `GROUP BY`, so they may appear in the `SELECT` list, `HAVING` and `ORDER BY`, but never in `WHERE` (which filters rows before any group exists) or in `GROUP BY` itself:

```sql
SELECT name FROM products WHERE price > avg(price);
```

```text
ERROR:  aggregate functions are not allowed in WHERE
LINE 1: SELECT name FROM products WHERE price > avg(price);
                                                ^
```

Compute the aggregate in a subquery (or use a window function, see [guide 06](06-window-functions-and-ctes.md)):

```sql
SELECT name, price
FROM products
WHERE price > (SELECT avg(price) FROM products)
ORDER BY price DESC;
```

```text
       name       |  price  
------------------+---------
 ProBook 16       | 2199.00
 UltraBook 14     | 1299.00
 StudentBook 13   |  649.00
 Espresso Machine |  399.00
(4 rows)
```

Aggregates also cannot be nested directly (`max(count(*))`); aggregate in a derived table and aggregate again outside it:

```sql
SELECT max(n) AS most_orders_by_one_customer
FROM (SELECT customer_id, count(*) AS n FROM orders GROUP BY customer_id) AS per_customer;
```

```text
 most_orders_by_one_customer 
-----------------------------
                           4
(1 row)
```

---

## 2. GROUP BY: rules and dialects

### 2.1 What GROUP BY does

`GROUP BY` partitions the rows produced by `FROM ... WHERE` into groups that share the same values of the grouping expressions; every aggregate is then computed once per group. The logical order of evaluation is:

```text
FROM / JOIN  ->  WHERE  ->  GROUP BY  ->  aggregates  ->  HAVING  ->  window functions  ->  SELECT list  ->  DISTINCT  ->  ORDER BY  ->  LIMIT
```

```sql
SELECT status, count(*) AS n
FROM orders
GROUP BY status
ORDER BY n DESC, status;
```

```text
  status   | n  
-----------+----
 delivered | 10
 cancelled |  2
 paid      |  2
 pending   |  2
 shipped   |  2
(5 rows)
```

For grouping, NULLs are treated as equal to each other: all rows with a NULL grouping key form a single group (unlike `=`, where `NULL = NULL` is not true). The same is true for `DISTINCT`.

```sql
SELECT city IS NULL AS no_city, country, count(*) AS n
FROM customers
WHERE country IN ('PT', 'IT')
GROUP BY city IS NULL, country
ORDER BY country;
SELECT city, count(*) FROM (VALUES ('Rome'), (NULL), (NULL), ('Rome')) AS t(city) GROUP BY city;
```

```text
 no_city | country | n 
---------+---------+---
 f       | IT      | 2
 t       | PT      | 1
(2 rows)

  city  | count 
--------+-------
 Rome   |     2
 (null) |     2
(2 rows)
```

A `GROUP BY` without any aggregate is equivalent to `SELECT DISTINCT` on the grouping columns; use whichever reads better. Grouping never guarantees an output order: always add `ORDER BY` when order matters (older MySQL versions sorted `GROUP BY` output implicitly; 8.0 removed that, and hash aggregation in every engine returns groups in arbitrary order).

### 2.2 The single-value rule and functional dependency

Every expression in the `SELECT` list (and in `HAVING` and `ORDER BY`) must have one value per group. That is true for:

1. the grouping expressions themselves,
2. aggregates,
3. constants, and expressions built only from the above,
4. columns that are **functionally dependent** on the grouping columns, i.e. determined by them.

PostgreSQL recognises one kind of functional dependency: if the `GROUP BY` contains the full primary key of a table, every other column of that table may be selected. This is SQL:1999 feature T301.

```sql
SELECT c.country, c.name, count(*) AS n
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.country;
```

```text
ERROR:  column "c.name" must appear in the GROUP BY clause or be used in an aggregate function
LINE 1: SELECT c.country, c.name, count(*) AS n
                          ^
```

`name` is not determined by `country` (Italy has two customers), so the query is rejected. Grouping by the primary key makes every customer column legal:

```sql
SELECT c.customer_id, c.name, c.country, count(*) AS n
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.customer_id
ORDER BY n DESC, c.customer_id;
```

```text
 customer_id |      name      | country | n 
-------------+----------------+---------+---
           1 | Alice Martin   | FR      | 4
           2 | Bruno Rossi    | IT      | 3
           3 | Chiara Bianchi | IT      | 2
           4 | David Smith    | GB      | 2
           5 | Eva Novak      | CZ      | 2
           6 | Frank Müller   | DE      | 2
           7 | Grace Lee      | US      | 2
           9 | Ines García    | ES      | 1
(8 rows)
```

PostgreSQL does not use unique constraints (only the primary key), and it does not infer dependencies through join equalities. Both of these are rejected even though `email` is `UNIQUE NOT NULL` and `o.customer_id = c.customer_id`:

```sql
SELECT c.email, c.name, count(*) AS n
FROM customers c JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.email;
SELECT o.customer_id, c.name, count(*) AS n
FROM customers c JOIN orders o ON o.customer_id = c.customer_id
GROUP BY o.customer_id;
```

```text
ERROR:  column "c.name" must appear in the GROUP BY clause or be used in an aggregate function
LINE 1: SELECT c.email, c.name, count(*) AS n
                        ^
ERROR:  column "c.name" must appear in the GROUP BY clause or be used in an aggregate function
LINE 1: SELECT o.customer_id, c.name, count(*) AS n
                              ^
```

The portable fix is to list every selected column in `GROUP BY` (`GROUP BY c.customer_id, c.name, c.country`), which costs nothing in correctness, or to wrap extra columns in `min()`/`max()`/`any_value()`.

### 2.3 MySQL: ONLY_FULL_GROUP_BY and ANY_VALUE

MySQL 8.4 enables `ONLY_FULL_GROUP_BY` in the default `sql_mode`, and its dependency detection is more complete than PostgreSQL's: it uses primary keys, `UNIQUE NOT NULL` columns, and equalities in `WHERE`/`ON`.

MySQL 8.4:

```sql
SELECT c.country, c.name, count(*) AS n
FROM customers c JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.country;
SELECT c.email, c.name, count(*) AS n
FROM customers c JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.email
ORDER BY n DESC, c.email LIMIT 3;
SELECT o.customer_id, c.name, count(*) AS n
FROM customers c JOIN orders o ON o.customer_id = c.customer_id
GROUP BY o.customer_id
ORDER BY n DESC LIMIT 2;
```

```text
ERROR 1055 (42000) at line 1: Expression #2 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'g04.c.name' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
+--------------------+----------------+---+
| email              | name           | n |
+--------------------+----------------+---+
| alice@example.com  | Alice Martin   | 4 |
| bruno@example.com  | Bruno Rossi    | 3 |
| chiara@example.com | Chiara Bianchi | 2 |
+--------------------+----------------+---+
+-------------+--------------+---+
| customer_id | name         | n |
+-------------+--------------+---+
|           1 | Alice Martin | 4 |
|           2 | Bruno Rossi  | 3 |
+-------------+--------------+---+
```

When you know a column has one value per group but the engine cannot prove it, or you genuinely do not care which value you get, wrap it in `ANY_VALUE()`. It suppresses the check and returns the value from some row of the group:

```sql
SELECT c.country, ANY_VALUE(c.name) AS some_customer, count(*) AS n
FROM customers c JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.country
ORDER BY c.country;
```

```text
+---------+---------------+---+
| country | some_customer | n |
+---------+---------------+---+
| CZ      | Eva Novak     | 2 |
| DE      | Frank Müller  | 2 |
| ES      | Ines García   | 1 |
| FR      | Alice Martin  | 4 |
| GB      | David Smith   | 2 |
| IT      | Bruno Rossi   | 5 |
| US      | Grace Lee     | 2 |
+---------+---------------+---+
```

`any_value()` is standard since SQL:2023 and exists in PostgreSQL (16 and later) too:

```sql
SELECT country, any_value(name) AS some_customer, count(*) AS n
FROM customers
GROUP BY country
ORDER BY country
LIMIT 4;
```

```text
 country | some_customer | n 
---------+---------------+---
 CZ      | Eva Novak     | 1
 DE      | Frank Müller  | 1
 ES      | Ines García   | 1
 FR      | Alice Martin  | 1
(4 rows)
```

Turning `ONLY_FULL_GROUP_BY` off (`SET sql_mode = ...` without it) brings back the pre-5.7 behaviour, where a non-grouped column silently returns a value from an arbitrary row of the group. Do not do that to "fix" an old application; fix the query.

### 2.4 MariaDB: permissive by default

MariaDB 11.4 does not include `ONLY_FULL_GROUP_BY` in its default `sql_mode`, so the query rejected above runs and returns an arbitrary name per country:

MariaDB 11.4:

```sql
SELECT c.country, c.name, count(*) AS n
FROM customers c JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.country
ORDER BY c.country;
```

```text
+---------+---------------+---+
| country | name          | n |
+---------+---------------+---+
| CZ      | Eva Novak     | 2 |
| DE      | Frank Müller  | 2 |
| ES      | Ines García   | 1 |
| FR      | Alice Martin  | 4 |
| GB      | David Smith   | 2 |
| IT      | Bruno Rossi   | 5 |
| US      | Grace Lee     | 2 |
+---------+---------------+---+
```

"Bruno Rossi" for Italy is just whichever row the engine happened to keep; the 5 orders belong to two Italian customers. If you enable `ONLY_FULL_GROUP_BY` in MariaDB, be aware that it does **not** implement functional-dependency detection, so even grouping by the primary key is rejected. MariaDB 11.4 also has no `ANY_VALUE()`; use `min()` or `max()` instead:

MariaDB 11.4:

```sql
SET SESSION sql_mode = CONCAT(@@sql_mode, ',ONLY_FULL_GROUP_BY');
SELECT c.customer_id, c.name, count(*) AS n
FROM customers c JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.customer_id;
SELECT c.country, ANY_VALUE(c.name) AS some_customer FROM customers c GROUP BY c.country;
SELECT c.country, min(c.name) AS some_customer, count(*) AS n
FROM customers c JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.country
ORDER BY c.country
LIMIT 3;
```

```text
ERROR 1055 (42000) at line 2: 'g04.c.name' isn't in GROUP BY
ERROR 1305 (42000) at line 5: FUNCTION g04.ANY_VALUE does not exist
+---------+---------------+---+
| country | some_customer | n |
+---------+---------------+---+
| CZ      | Eva Novak     | 2 |
| DE      | Frank Müller  | 2 |
| ES      | Ines García   | 1 |
+---------+---------------+---+
```

### 2.5 SQLite: bare columns

SQLite never rejects a non-aggregated column; it calls it a "bare column" and takes its value from some row of the group. There is one documented, useful special case: when the query contains exactly one `min()` or `max()` aggregate, bare columns take their values from the row that holds that minimum or maximum.

SQLite 3.55:

```sql
SELECT category_id, name, max(price) AS top_price
FROM products
GROUP BY category_id;
SELECT category_id, name, min(price) AS cheapest
FROM products
GROUP BY category_id;
```

```text
╭─────────────┬─────────────────────────────┬───────────╮
│ category_id │            name             │ top_price │
╞═════════════╪═════════════════════════════╪═══════════╡
│           3 │ ProBook 16                  │    2199.0 │
│           4 │ Mechanical Keyboard         │      89.0 │
│           5 │ Noise-Cancelling Headphones │     249.0 │
│           6 │ Desk Lamp                   │      35.0 │
│           7 │ Espresso Machine            │     399.0 │
│           8 │ Database Internals          │     54.99 │
╰─────────────┴─────────────────────────────┴───────────╯
╭─────────────┬────────────────────┬──────────╮
│ category_id │        name        │ cheapest │
╞═════════════╪════════════════════╪══════════╡
│           3 │ StudentBook 13     │    649.0 │
│           4 │ Wireless Mouse     │     29.9 │
│           5 │ Bluetooth Speaker  │     79.0 │
│           6 │ Desk Lamp          │     35.0 │
│           7 │ Cast Iron Pan      │     45.0 │
│           8 │ Il Nome della Rosa │     14.5 │
╰─────────────┴────────────────────┴──────────╯
```

That is a genuine "most expensive product per category" query in SQLite. It is not portable, and it breaks as soon as there are two `min`/`max` aggregates (the bare column then comes from one of those rows, unspecified which) or ties (one of the tied rows). The portable versions use a window function or a correlated subquery, covered in [guide 06](06-window-functions-and-ctes.md) and [guide 03](03-joins-set-operations-and-subqueries.md); in PostgreSQL, `DISTINCT ON` is the idiomatic shortcut:

```sql
SELECT DISTINCT ON (category_id) category_id, name, price AS top_price
FROM products
ORDER BY category_id, price DESC, product_id;
```

```text
 category_id |            name             | top_price 
-------------+-----------------------------+-----------
           3 | ProBook 16                  |   2199.00
           4 | Mechanical Keyboard         |     89.00
           5 | Noise-Cancelling Headphones |    249.00
           6 | Desk Lamp                   |     35.00
           7 | Espresso Machine            |    399.00
           8 | Database Internals          |     54.99
(6 rows)
```

### 2.6 Grouping by aliases and positions

The standard says `GROUP BY` refers to input columns, not to output aliases. In practice:

| Form | PostgreSQL | MySQL / MariaDB | SQLite | SQL Server / Oracle |
|---|---|---|---|---|
| `GROUP BY <output alias>` | yes (input column names win on conflict) | yes | yes | no / yes (23ai) |
| `GROUP BY 1, 2` (positions) | yes | yes (MySQL documents it as deprecated) | yes | no / yes (23ai, when `group_by_position_enabled` is true) |
| `GROUP BY <expression>` | yes | yes | yes | yes |

Positional and alias references are convenient for ad-hoc work. In code that lives for years, prefer repeating the expression or grouping in a derived table: positional references silently change meaning when someone reorders the `SELECT` list.

The alias rule has one trap in PostgreSQL: if an output alias has the same name as an input column, `GROUP BY name` means the input column.

```sql
SELECT left(name, 1) AS name, count(*) AS n
FROM products
WHERE left(name, 1) IN ('C', 'D', 'U')
GROUP BY name
ORDER BY name;
SELECT left(name, 1) AS initial, count(*) AS n
FROM products
WHERE left(name, 1) IN ('C', 'D', 'U')
GROUP BY initial
ORDER BY initial;
```

```text
 name | n 
------+---
 C    | 1
 C    | 1
 D    | 1
 D    | 1
 U    | 1
 U    | 1
(6 rows)

 initial | n 
---------+---
 C       | 2
 D       | 2
 U       | 2
(3 rows)
```

The first query grouped by the full `products.name` (six groups of one, so `C`, `D` and `U` each appear twice) although the output column is named `name`; the second, with a distinct alias, grouped by the initial. MySQL and MariaDB resolve the same ambiguity the same way (input column first) but emit a warning.

---

## 3. WHERE versus HAVING

`WHERE` filters rows before grouping; `HAVING` filters groups after aggregation. A condition that does not involve an aggregate belongs in `WHERE`, because it removes rows before the expensive work and because it means something different.

```sql
SELECT customer_id, count(*) AS n
FROM orders
WHERE status <> 'cancelled'
GROUP BY customer_id
HAVING count(*) >= 2
ORDER BY n DESC, customer_id;
```

```text
 customer_id | n 
-------------+---
           1 | 4
           2 | 3
           4 | 2
           5 | 2
           6 | 2
(5 rows)
```

Read it as: "drop cancelled orders, count the rest per customer, keep customers with at least two". Moving the status test into `HAVING` is not even legal (`status` is not grouped), and moving the count into `WHERE` is not legal either (no aggregates in `WHERE`).

`HAVING` may use aggregates that are not in the `SELECT` list, and several of them:

```sql
SELECT o.customer_id,
       sum(oi.quantity * oi.unit_price) AS revenue
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.status IN ('paid', 'shipped', 'delivered')
GROUP BY o.customer_id
HAVING sum(oi.quantity * oi.unit_price) > 500
   AND count(DISTINCT o.order_id) >= 2
ORDER BY revenue DESC;
```

```text
 customer_id | revenue 
-------------+---------
           4 | 2580.50
           2 | 1728.27
           1 | 1548.89
           5 |  924.00
(4 rows)
```

### 3.1 Aliases in HAVING

Standard SQL and PostgreSQL do not allow output aliases in `HAVING` (it is evaluated before the `SELECT` list). MySQL, MariaDB and SQLite do:

```sql
SELECT customer_id, count(*) AS n FROM orders GROUP BY customer_id HAVING n >= 3;
```

```text
ERROR:  column "n" does not exist
LINE 1: ...ount(*) AS n FROM orders GROUP BY customer_id HAVING n >= 3;
                                                                ^
```

MySQL 8.4 (MariaDB and SQLite give the same rows):

```sql
SELECT customer_id, count(*) AS n FROM orders GROUP BY customer_id HAVING n >= 3;
```

```text
+-------------+---+
| customer_id | n |
+-------------+---+
|           1 | 4 |
|           2 | 3 |
+-------------+---+
```

A nasty PostgreSQL variant: if the alias happens to be the name of a table in `FROM`, PostgreSQL resolves it as a whole-row reference to that table and the error message is confusing:

```sql
SELECT customer_id, count(*) AS orders FROM orders GROUP BY customer_id HAVING orders >= 3;
```

```text
ERROR:  operator does not exist: orders >= integer
LINE 1: ... orders FROM orders GROUP BY customer_id HAVING orders >= 3;
                                                                  ^
DETAIL:  No operator of that name accepts the given argument types.
HINT:  You might need to add explicit type casts.
```

Repeat the aggregate expression in `HAVING`; the engine computes it once.

### 3.2 HAVING without GROUP BY

`HAVING` without `GROUP BY` treats the whole input as one group, so the query returns either one row or none:

```sql
SELECT count(*) AS n FROM orders HAVING count(*) > 10;
SELECT count(*) AS n FROM orders HAVING count(*) > 100;
```

```text
 n  
----
 18
(1 row)

 n 
---
(0 rows)
```

This is handy for assertions ("return a row only if the table has duplicates").

### 3.3 Non-aggregate conditions in HAVING

A `HAVING` condition on a grouping column is legal and gives the right answer, and PostgreSQL even moves it down into a scan filter automatically:

```sql
EXPLAIN (COSTS OFF)
SELECT customer_id, count(*) FROM orders GROUP BY customer_id HAVING customer_id IN (1, 2);
```

```text
                             QUERY PLAN                             
--------------------------------------------------------------------
 HashAggregate
   Group Key: customer_id
   ->  Bitmap Heap Scan on orders
         Recheck Cond: (customer_id = ANY ('{1,2}'::integer[]))
         ->  Bitmap Index Scan on orders_customer_id_idx
               Index Cond: (customer_id = ANY ('{1,2}'::integer[]))
(6 rows)
```

Not every engine does this, and the intent is clearer in `WHERE`, so put row filters in `WHERE` yourself.

---

## 4. Grouping by expressions: time periods and buckets

You can group by any expression, not only by columns. The most common cases are calendar periods and numeric bands.

### 4.1 Revenue per month

PostgreSQL's `date_trunc` truncates a timestamp to the start of a unit (`'day'`, `'week'`, `'month'`, `'quarter'`, `'year'`, ...). For `timestamptz` it truncates in the session time zone (UTC here), or in an explicit zone given as a third argument: `date_trunc('month', ordered_at, 'Europe/Rome')`.

```sql
SELECT date_trunc('month', o.ordered_at)   AS month,
       count(DISTINCT o.order_id)          AS orders,
       sum(oi.quantity * oi.unit_price)    AS revenue
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.status <> 'cancelled'
GROUP BY date_trunc('month', o.ordered_at)
ORDER BY month;
```

```text
         month          | orders | revenue 
------------------------+--------+---------
 2026-01-01 00:00:00+00 |      2 | 1463.87
 2026-02-01 00:00:00+00 |      1 |  180.00
 2026-03-01 00:00:00+00 |      2 |  809.50
 2026-04-01 00:00:00+00 |      2 | 1662.80
 2026-05-01 00:00:00+00 |      1 |   79.00
 2026-06-01 00:00:00+00 |      2 | 2327.99
 2026-07-01 00:00:00+00 |      1 |  649.00
 2026-08-01 00:00:00+00 |      2 |  593.97
 2026-09-01 00:00:00+00 |      1 |   45.50
 2026-10-01 00:00:00+00 |      1 |  407.00
 2026-11-01 00:00:00+00 |      1 | 1388.00
(11 rows)
```

`count(DISTINCT o.order_id)` is needed because the join produces one row per order line; `count(*)` would count lines. Section 14 is devoted to this.

The equivalents in the other engines format the timestamp into a string key:

MySQL 8.4 (MariaDB identical):

```sql
SELECT DATE_FORMAT(o.ordered_at, '%Y-%m')  AS month,
       count(DISTINCT o.order_id)          AS orders,
       sum(oi.quantity * oi.unit_price)    AS revenue
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.status <> 'cancelled'
GROUP BY month
ORDER BY month
LIMIT 4;
```

```text
+---------+--------+---------+
| month   | orders | revenue |
+---------+--------+---------+
| 2026-01 |      2 | 1463.87 |
| 2026-02 |      1 |  180.00 |
| 2026-03 |      2 |  809.50 |
| 2026-04 |      2 | 1662.80 |
+---------+--------+---------+
```

SQLite 3.55:

```sql
SELECT strftime('%Y-%m', o.ordered_at)     AS month,
       count(DISTINCT o.order_id)          AS orders,
       sum(oi.quantity * oi.unit_price)    AS revenue
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.status <> 'cancelled'
GROUP BY month
ORDER BY month
LIMIT 4;
```

```text
╭─────────┬────────┬─────────╮
│  month  │ orders │ revenue │
╞═════════╪════════╪═════════╡
│ 2026-01 │      2 │ 1463.87 │
│ 2026-02 │      1 │   180.0 │
│ 2026-03 │      2 │   809.5 │
│ 2026-04 │      2 │  1662.8 │
╰─────────┴────────┴─────────╯
```

```sql
-- SQL Server 2025 (not run)
SELECT DATETRUNC(month, o.ordered_at) AS month, SUM(oi.quantity * oi.unit_price) AS revenue
FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY DATETRUNC(month, o.ordered_at);
-- Oracle 23ai (not run)
SELECT TRUNC(o.ordered_at, 'MM') AS month, SUM(oi.quantity * oi.unit_price) AS revenue
FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY TRUNC(o.ordered_at, 'MM');
```

Grouping by a truncated timestamp keeps a real timestamp type (sortable, joinable to a calendar), whereas a formatted string sorts correctly only if the format is big-endian like `YYYY-MM`.

### 4.2 Quarters, weekdays and other calendar keys

```sql
SELECT to_char(date_trunc('quarter', o.ordered_at), 'YYYY-"Q"Q') AS quarter,
       sum(oi.quantity * oi.unit_price)                          AS revenue
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.status <> 'cancelled'
GROUP BY 1
ORDER BY 1;
SELECT extract(isodow FROM ordered_at) AS iso_dow,
       to_char(ordered_at, 'Dy')        AS day,
       count(*)                         AS orders
FROM orders
GROUP BY 1, 2
ORDER BY 1;
```

```text
 quarter | revenue 
---------+---------
 2026-Q1 | 2453.37
 2026-Q2 | 4069.79
 2026-Q3 | 1288.47
 2026-Q4 | 1795.00
(4 rows)

 iso_dow | day | orders 
---------+-----+--------
       1 | Mon |      5
       2 | Tue |      2
       3 | Wed |      1
       4 | Thu |      1
       5 | Fri |      5
       6 | Sat |      2
       7 | Sun |      2
(7 rows)
```

### 4.3 Months with no sales: groups only exist for data that exists

`GROUP BY` can only produce groups that occur in the data. December 2026 has no orders, so it is simply absent from a monthly report. To show empty periods, generate the calendar and left-join the facts to it:

```sql
SELECT m.month,
       count(o.order_id) AS orders
FROM generate_series(timestamptz '2026-09-01', timestamptz '2026-12-01', interval '1 month') AS m(month)
LEFT JOIN orders o
       ON o.ordered_at >= m.month
      AND o.ordered_at <  m.month + interval '1 month'
GROUP BY m.month
ORDER BY m.month;
```

```text
         month          | orders 
------------------------+--------
 2026-09-01 00:00:00+00 |      1
 2026-10-01 00:00:00+00 |      2
 2026-11-01 00:00:00+00 |      1
 2026-12-01 00:00:00+00 |      0
(4 rows)
```

Note `count(o.order_id)`, not `count(*)`: for December the outer join produces one row with all `o` columns NULL, which `count(*)` would count as 1. Recursive CTEs that build calendars in MySQL and SQLite are shown in [guide 06](06-window-functions-and-ctes.md).

### 4.4 Numeric buckets: CASE, floor and width_bucket

A `CASE` expression gives named, irregular bands. Order the bands by something meaningful (here the smallest price in each band), not alphabetically:

```sql
SELECT CASE
         WHEN price < 50   THEN 'under 50'
         WHEN price < 250  THEN '50-249'
         WHEN price < 1000 THEN '250-999'
         ELSE '1000+'
       END                AS price_band,
       count(*)           AS products,
       round(avg(price), 2) AS avg_price
FROM products
GROUP BY price_band
ORDER BY min(price);
```

```text
 price_band | products | avg_price 
------------+----------+-----------
 under 50   |        6 |     34.98
 50-249     |        5 |    106.20
 250-999    |        2 |    524.00
 1000+      |        2 |   1749.00
(4 rows)
```

Regular bands can be computed arithmetically. Use `floor`, not a cast: casting to integer rounds in PostgreSQL, so 72,000 / 25,000 = 2.88 becomes 3 and lands in the wrong band:

```sql
SELECT (salary / 25000)::int * 25000 AS wrong_band, count(*) AS n
FROM employees GROUP BY 1 ORDER BY 1;
SELECT floor(salary / 25000) * 25000 AS band_start, count(*) AS n
FROM employees GROUP BY 1 ORDER BY 1;
```

```text
 wrong_band | n 
------------+---
      50000 | 3
      75000 | 4
     100000 | 3
     125000 | 1
     150000 | 1
(5 rows)

 band_start | n 
------------+---
      50000 | 6
      75000 | 3
     100000 | 2
     150000 | 1
(4 rows)
```

PostgreSQL's `width_bucket(value, low, high, count)` splits `[low, high)` into `count` equal buckets numbered 1..count (0 below the range, count+1 at or above it). The array form takes explicit lower bounds:

```sql
SELECT width_bucket(price, 0, 1000, 4) AS bucket,
       min(price), max(price), count(*) AS n
FROM products
GROUP BY bucket
ORDER BY bucket;
SELECT width_bucket(price, ARRAY[50, 100, 500, 1000]::numeric[]) AS band,
       count(*) AS n,
       string_agg(sku, ',' ORDER BY sku) AS skus
FROM products
GROUP BY band
ORDER BY band;
```

```text
 bucket |   min   |   max   | n  
--------+---------+---------+----
      1 |   14.50 |  249.00 | 11
      2 |  399.00 |  399.00 |  1
      3 |  649.00 |  649.00 |  1
      5 | 1299.00 | 2199.00 |  2
(4 rows)

 band | n |                      skus                       
------+---+-------------------------------------------------
    0 | 6 | ACC-001,ACC-003,BOK-001,BOK-003,HOM-001,KIT-003
    1 | 4 | ACC-002,AUD-002,BOK-002,KIT-002
    2 | 2 | AUD-001,KIT-001
    3 | 1 | LAP-003
    4 | 2 | LAP-001,LAP-002
(5 rows)
```

In the first query bucket 5 means "1000 and above" (outside the range), and bucket 4 (750-999.99) is missing because no product falls in it; generate the bucket list and left-join, as in 4.3, if empty buckets must show. In the array form, band 0 is "below 50" and band 4 is "1000 and above". `width_bucket` is in the SQL standard (and Oracle has it); MySQL, MariaDB and SQLite need the `floor` or `CASE` approach.

---

## 5. Conditional aggregation: FILTER and CASE

Often you want several aggregates over different subsets of the same rows in one pass: "orders, delivered orders, cancelled orders" per customer, or "revenue this year and last year" per category. Running one query per subset and joining the results is slow and verbose. Conditional aggregation does it in a single scan.

### 5.1 The FILTER clause (standard, PostgreSQL and SQLite)

SQL:2003 added `FILTER (WHERE condition)` after any aggregate call. Only rows for which the condition is true are fed to that aggregate; the other aggregates in the query still see every row.

```sql
SELECT count(*)                                       AS all_orders,
       count(*) FILTER (WHERE status = 'delivered')   AS delivered,
       count(*) FILTER (WHERE status = 'cancelled')   AS cancelled,
       count(*) FILTER (WHERE shipped_at IS NULL)     AS not_shipped,
       round(100.0 * count(*) FILTER (WHERE status = 'cancelled') / count(*), 1) AS cancel_pct
FROM orders;
```

```text
 all_orders | delivered | cancelled | not_shipped | cancel_pct 
------------+-----------+-----------+-------------+------------
         18 |        10 |         2 |           6 |       11.1
(1 row)
```

`FILTER` works with every aggregate, including `sum`, `avg`, `array_agg`, `string_agg` and ordered-set aggregates. Booked versus lost revenue per country:

```sql
SELECT c.country,
       count(DISTINCT o.order_id)                                       AS orders,
       sum(oi.quantity * oi.unit_price)
         FILTER (WHERE o.status IN ('paid', 'shipped', 'delivered'))    AS booked,
       sum(oi.quantity * oi.unit_price)
         FILTER (WHERE o.status = 'cancelled')                          AS lost
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY c.country
ORDER BY booked DESC NULLS LAST;
```

```text
 country | orders | booked  |  lost   
---------+--------+---------+---------
 GB      |      2 | 2580.50 |  (null)
 IT      |      5 | 2377.27 | 2199.00
 FR      |      4 | 1548.89 |  (null)
 CZ      |      2 |  924.00 |  (null)
 DE      |      2 |  264.97 |  (null)
 US      |      2 |   79.00 |   35.00
 ES      |      1 |  (null) |  (null)
(7 rows)
```

Note the NULLs: `sum` over zero filtered rows is NULL, exactly as in section 1.4, while `count(*) FILTER (...)` over zero rows is 0. Wrap the sums in `coalesce(..., 0)` for a report.

SQLite has supported `FILTER` on aggregate functions since 3.30:

SQLite 3.55:

```sql
SELECT count(*)                                     AS all_orders,
       count(*) FILTER (WHERE status = 'delivered') AS delivered,
       count(*) FILTER (WHERE status = 'cancelled') AS cancelled
FROM orders;
```

```text
╭────────────┬───────────┬───────────╮
│ all_orders │ delivered │ cancelled │
╞════════════╪═══════════╪═══════════╡
│         18 │        10 │         2 │
╰────────────┴───────────┴───────────╯
```

### 5.2 The CASE equivalent (MySQL, MariaDB, SQL Server, Oracle)

MySQL, MariaDB, SQL Server and Oracle do not support `FILTER`. The universal equivalent puts a `CASE` inside the aggregate, returning the value when the condition holds and NULL otherwise. Because aggregates skip NULLs, the effect is identical:

| With FILTER | Portable CASE form |
|---|---|
| `count(*) FILTER (WHERE c)` | `count(CASE WHEN c THEN 1 END)` or `sum(CASE WHEN c THEN 1 ELSE 0 END)` |
| `count(x) FILTER (WHERE c)` | `count(CASE WHEN c THEN x END)` |
| `sum(x) FILTER (WHERE c)` | `sum(CASE WHEN c THEN x END)` |
| `avg(x) FILTER (WHERE c)` | `avg(CASE WHEN c THEN x END)` (do **not** add `ELSE 0`) |
| `max(x) FILTER (WHERE c)` | `max(CASE WHEN c THEN x END)` |

The `ELSE 0` question matters. `sum(CASE WHEN c THEN 1 ELSE 0 END)` returns 0 for a group with no matches, which is usually what you want for counts. But `avg(CASE WHEN c THEN x ELSE 0 END)` would put zeros into the denominator and give a wrong average, and `min(CASE ... ELSE 0 END)` would always return 0. Leave the `ELSE` out (NULL) for everything except counts and sums.

MySQL 8.4 (MariaDB gives the same result):

```sql
SELECT count(*)                                            AS all_orders,
       count(CASE WHEN status = 'delivered' THEN 1 END)    AS delivered,
       sum(CASE WHEN status = 'cancelled' THEN 1 ELSE 0 END) AS cancelled,
       sum(status = 'cancelled')                           AS cancelled_short,
       round(100 * avg(status = 'cancelled'), 1)           AS cancel_pct
FROM orders;
```

```text
+------------+-----------+-----------+-----------------+------------+
| all_orders | delivered | cancelled | cancelled_short | cancel_pct |
+------------+-----------+-----------+-----------------+------------+
|         18 |        10 |         2 |               2 |       11.1 |
+------------+-----------+-----------+-----------------+------------+
```

The last two columns use a MySQL/MariaDB/SQLite shortcut: a comparison evaluates to 1 or 0, so `sum(cond)` counts the true rows and `avg(cond)` gives the fraction. In PostgreSQL a comparison is `boolean`, which `sum` does not accept; cast it (`sum((status = 'cancelled')::int)`) or use `FILTER`.

```sql
SELECT sum(status = 'cancelled') FROM orders;
SELECT sum((status = 'cancelled')::int) AS cancelled,
       round(100 * avg((status = 'cancelled')::int), 1) AS cancel_pct
FROM orders;
```

```text
ERROR:  function sum(boolean) does not exist
LINE 1: SELECT sum(status = 'cancelled') FROM orders;
               ^
DETAIL:  No function of that name accepts the given argument types.
HINT:  You might need to add explicit type casts.
 cancelled | cancel_pct 
-----------+------------
         2 |       11.1
(1 row)
```

### 5.3 Ratios and percentages per group

Conditional aggregates combine naturally into ratios. Cancellation rate and share of shipped orders per customer country, with `nullif` guarding the division:

```sql
SELECT c.country,
       count(*)                                              AS orders,
       count(*) FILTER (WHERE o.status = 'cancelled')        AS cancelled,
       round(100.0 * count(*) FILTER (WHERE o.shipped_at IS NOT NULL)
             / nullif(count(*), 0), 1)                      AS shipped_pct
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.country
ORDER BY orders DESC, c.country;
```

```text
 country | orders | cancelled | shipped_pct 
---------+--------+-----------+-------------
 IT      |      5 |         1 |        60.0
 FR      |      4 |         0 |        75.0
 CZ      |      2 |         0 |       100.0
 DE      |      2 |         0 |       100.0
 GB      |      2 |         0 |       100.0
 US      |      2 |         1 |         0.0
 ES      |      1 |         0 |         0.0
(7 rows)
```

Write `100.0 * a / b`, not `100 * a / b`: with two integers PostgreSQL, SQLite and SQL Server do integer division (MySQL's `/` always returns a decimal).

### 5.4 Year-over-year style comparisons in one pass

A common shape: one row per entity, with one column per period. Revenue per category for the first and second half of 2026:

```sql
SELECT cat.name AS category,
       sum(oi.quantity * oi.unit_price) FILTER (WHERE o.ordered_at <  '2026-07-01') AS h1,
       sum(oi.quantity * oi.unit_price) FILTER (WHERE o.ordered_at >= '2026-07-01') AS h2
FROM order_items oi
JOIN orders o       ON o.order_id = oi.order_id
JOIN products p     ON p.product_id = oi.product_id
JOIN categories cat ON cat.category_id = p.category_id
WHERE o.status <> 'cancelled'
GROUP BY cat.name
ORDER BY cat.name;
```

```text
  category   |   h1    |   h2    
-------------+---------+---------
 Accessories |  358.70 |  134.50
 Audio       |  567.00 |  407.00
 Books       |  218.46 |  149.97
 Home        |   70.00 |  (null)
 Kitchen     |  562.00 |  444.00
 Laptops     | 4747.00 | 1948.00
(6 rows)
```

That is already a pivot, which is the subject of the next section.

---

## 6. Pivoting rows into columns

A pivot (cross-tabulation) turns the distinct values of one column into separate output columns. SQL requires the output columns of a query to be known when the query is parsed, so a pivot always lists its columns explicitly; a "dynamic pivot" over values you do not know in advance needs generated SQL (or a JSON/array result, see 6.4).

### 6.1 Pivot with conditional aggregation (works everywhere)

Order counts per customer country (rows) and status (columns):

```sql
SELECT c.country,
       count(*) FILTER (WHERE o.status = 'pending')   AS pending,
       count(*) FILTER (WHERE o.status = 'paid')      AS paid,
       count(*) FILTER (WHERE o.status = 'shipped')   AS shipped,
       count(*) FILTER (WHERE o.status = 'delivered') AS delivered,
       count(*) FILTER (WHERE o.status = 'cancelled') AS cancelled,
       count(*)                                       AS total
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.country
ORDER BY c.country;
```

```text
 country | pending | paid | shipped | delivered | cancelled | total 
---------+---------+------+---------+-----------+-----------+-------
 CZ      |       0 |    0 |       1 |         1 |         0 |     2
 DE      |       0 |    0 |       0 |         2 |         0 |     2
 ES      |       1 |    0 |       0 |         0 |         0 |     1
 FR      |       1 |    0 |       0 |         3 |         0 |     4
 GB      |       0 |    0 |       1 |         1 |         0 |     2
 IT      |       0 |    1 |       0 |         3 |         1 |     5
 US      |       0 |    1 |       0 |         0 |         1 |     2
(7 rows)
```

The same pivot with `CASE`, which runs unchanged on MySQL, MariaDB, SQLite, SQL Server and Oracle:

MySQL 8.4:

```sql
SELECT c.country,
       sum(CASE WHEN o.status = 'pending'   THEN 1 ELSE 0 END) AS pending,
       sum(CASE WHEN o.status = 'paid'      THEN 1 ELSE 0 END) AS paid,
       sum(CASE WHEN o.status = 'shipped'   THEN 1 ELSE 0 END) AS shipped,
       sum(CASE WHEN o.status = 'delivered' THEN 1 ELSE 0 END) AS delivered,
       sum(CASE WHEN o.status = 'cancelled' THEN 1 ELSE 0 END) AS cancelled,
       count(*)                                                AS total
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.country
ORDER BY c.country;
```

```text
+---------+---------+------+---------+-----------+-----------+-------+
| country | pending | paid | shipped | delivered | cancelled | total |
+---------+---------+------+---------+-----------+-----------+-------+
| CZ      |       0 |    0 |       1 |         1 |         0 |     2 |
| DE      |       0 |    0 |       0 |         2 |         0 |     2 |
| ES      |       1 |    0 |       0 |         0 |         0 |     1 |
| FR      |       1 |    0 |       0 |         3 |         0 |     4 |
| GB      |       0 |    0 |       1 |         1 |         0 |     2 |
| IT      |       0 |    1 |       0 |         3 |         1 |     5 |
| US      |       0 |    1 |       0 |         0 |         1 |     2 |
+---------+---------+------+---------+-----------+-----------+-------+
```

### 6.2 Pivoting money: revenue per top-level category and quarter

Categories form a tree (`Laptops` under `Computers` under `Electronics`). To report by top-level category, map each product category to its root first. With only three levels a pair of self-joins is enough (recursive CTEs for arbitrary depth are in [guide 06](06-window-functions-and-ctes.md)):

```sql
-- file: revenue-by-root-category-and-quarter.sql
WITH cat_root AS (
    SELECT c.category_id,
           coalesce(gp.name, p.name, c.name) AS root
    FROM categories c
    LEFT JOIN categories p  ON p.category_id  = c.parent_id
    LEFT JOIN categories gp ON gp.category_id = p.parent_id
)
SELECT cr.root AS category,
       coalesce(sum(oi.quantity * oi.unit_price) FILTER (WHERE extract(quarter FROM o.ordered_at) = 1), 0) AS q1,
       coalesce(sum(oi.quantity * oi.unit_price) FILTER (WHERE extract(quarter FROM o.ordered_at) = 2), 0) AS q2,
       coalesce(sum(oi.quantity * oi.unit_price) FILTER (WHERE extract(quarter FROM o.ordered_at) = 3), 0) AS q3,
       coalesce(sum(oi.quantity * oi.unit_price) FILTER (WHERE extract(quarter FROM o.ordered_at) = 4), 0) AS q4,
       sum(oi.quantity * oi.unit_price)                                                                    AS year_total
FROM order_items oi
JOIN orders o    ON o.order_id = oi.order_id
JOIN products pr ON pr.product_id = oi.product_id
JOIN cat_root cr ON cr.category_id = pr.category_id
WHERE o.status <> 'cancelled'
  AND o.ordered_at >= '2026-01-01' AND o.ordered_at < '2027-01-01'
GROUP BY cr.root
ORDER BY year_total DESC;
```

```text
  category   |   q1    |   q2    |   q3   |   q4    | year_total 
-------------+---------+---------+--------+---------+------------
 Electronics | 1757.90 | 3914.80 | 694.50 | 1795.00 |    8162.20
 Home        |  517.00 |  115.00 | 444.00 |       0 |    1076.00
 Books       |  178.47 |   39.99 | 149.97 |       0 |     368.43
(3 rows)
```

### 6.3 crosstab() from the tablefunc extension (PostgreSQL)

PostgreSQL ships an extension, `tablefunc`, whose `crosstab(source_sql, category_sql)` function pivots a three-column result (row key, category, value). You must still declare the output columns and their types in a column definition list:

```sql
CREATE EXTENSION IF NOT EXISTS tablefunc;

SELECT *
FROM crosstab(
  $$ SELECT c.country, o.status, count(*)::int
     FROM customers c JOIN orders o ON o.customer_id = c.customer_id
     GROUP BY 1, 2 ORDER BY 1, 2 $$,
  $$ VALUES ('pending'), ('paid'), ('shipped'), ('delivered'), ('cancelled') $$
) AS ct(country char(2), pending int, paid int, shipped int, delivered int, cancelled int);
```

```text
NOTICE:  extension "tablefunc" already exists, skipping
CREATE EXTENSION
 country | pending |  paid  | shipped | delivered | cancelled 
---------+---------+--------+---------+-----------+-----------
 CZ      |  (null) | (null) |       1 |         1 |    (null)
 DE      |  (null) | (null) |  (null) |         2 |    (null)
 ES      |       1 | (null) |  (null) |    (null) |    (null)
 FR      |       1 | (null) |  (null) |         3 |    (null)
 GB      |  (null) | (null) |       1 |         1 |    (null)
 IT      |  (null) |      1 |  (null) |         3 |         1
 US      |  (null) |      1 |  (null) |    (null) |         1
(7 rows)
```

Differences from the `FILTER` version: missing combinations are NULL instead of 0; the second argument (category query) is required to put values in the right columns when some rows lack some categories (the one-argument form fills columns left to right and silently misaligns them); and the SQL is passed as strings, so it is not checked until run time. In practice conditional aggregation is clearer, faster to write and portable, and `crosstab` is mostly useful when the pivot SQL is generated.

### 6.4 Other engines and dynamic pivots

```sql
-- SQL Server 2025 (not run)
SELECT country, [pending], [paid], [shipped], [delivered], [cancelled]
FROM (SELECT c.country, o.status, o.order_id
      FROM customers c JOIN orders o ON o.customer_id = c.customer_id) AS src
PIVOT (COUNT(order_id) FOR status IN ([pending], [paid], [shipped], [delivered], [cancelled])) AS pv;

-- Oracle 23ai (not run)
SELECT *
FROM (SELECT c.country, o.status FROM customers c JOIN orders o ON o.customer_id = c.customer_id)
PIVOT (COUNT(*) FOR status IN ('pending' AS pending, 'paid' AS paid, 'shipped' AS shipped,
                               'delivered' AS delivered, 'cancelled' AS cancelled));
```

MySQL, MariaDB, SQLite and PostgreSQL have no `PIVOT` keyword. When the set of columns is not known in advance, either generate the SQL in application code (or in a procedure with dynamic SQL, see [guide 12](12-views-functions-procedures-and-triggers.md)), or return a key-value document per row and pivot in the client:

```sql
SELECT c.country,
       jsonb_object_agg(o.status, o.n ORDER BY o.status) AS by_status
FROM customers c
JOIN (SELECT customer_id, status, count(*) AS n FROM orders GROUP BY customer_id, status) AS o
  ON o.customer_id = c.customer_id
WHERE c.country IN ('FR', 'IT', 'US')
GROUP BY c.country
ORDER BY c.country;
```

```text
 country |                  by_status                  
---------+---------------------------------------------
 FR      | {"pending": 1, "delivered": 3}
 IT      | {"paid": 1, "cancelled": 1, "delivered": 1}
 US      | {"paid": 1, "cancelled": 1}
(3 rows)
```

Look carefully at Italy: two Italian customers both have `delivered` orders, so the object received the key `delivered` twice and `jsonb` kept only the last value (2 + 1 should have been 3). Aggregate at the level of the key you are building (country and status here), not at a finer level:

```sql
SELECT country, jsonb_object_agg(status, n) AS by_status
FROM (SELECT c.country, o.status, count(*) AS n
      FROM customers c JOIN orders o ON o.customer_id = c.customer_id
      WHERE c.country IN ('FR', 'IT', 'US')
      GROUP BY c.country, o.status) AS s
GROUP BY country
ORDER BY country;
```

```text
 country |                  by_status                  
---------+---------------------------------------------
 FR      | {"pending": 1, "delivered": 3}
 IT      | {"paid": 1, "cancelled": 1, "delivered": 3}
 US      | {"paid": 1, "cancelled": 1}
(3 rows)
```

### 6.5 Unpivot: columns back into rows

The reverse operation does not need aggregation. In PostgreSQL a `LATERAL (VALUES ...)` join is the cleanest; `UNION ALL` works everywhere:

```sql
SELECT e.name, k.metric, k.value
FROM employees e
CROSS JOIN LATERAL (VALUES ('salary', e.salary),
                           ('hired_year', extract(year FROM e.hired_on))) AS k(metric, value)
WHERE e.employee_id <= 2
ORDER BY e.name, k.metric;
```

```text
    name     |   metric   |   value   
-------------+------------+-----------
 Marco Greco | hired_year |      2019
 Marco Greco | salary     | 120000.00
 Sofia Conti | hired_year |      2018
 Sofia Conti | salary     | 150000.00
(4 rows)
```

---

## 7. Collecting values: strings, arrays and JSON

Some aggregates do not compute a number but collect the group's values into one string, array or JSON document. Their defining property is that **input order matters**, and unless you specify it, the order is whatever the plan produced.

### 7.1 string_agg, GROUP_CONCAT, group_concat

| Engine | Function | Separator | Ordering | DISTINCT |
|---|---|---|---|---|
| PostgreSQL | `string_agg(expr, sep ORDER BY ...)` | required | `ORDER BY` inside the call | yes |
| MySQL / MariaDB | `GROUP_CONCAT([DISTINCT] expr ORDER BY ... SEPARATOR sep)` | default `,` | `ORDER BY` inside | yes; MariaDB also `LIMIT n` |
| SQLite | `group_concat(expr, sep ORDER BY ...)`, `string_agg(expr, sep)` | default `,` | `ORDER BY` inside (3.44+) | `group_concat(DISTINCT expr)` only with the default separator |
| SQL Server | `STRING_AGG(expr, sep) WITHIN GROUP (ORDER BY ...)` | required | `WITHIN GROUP` | no |
| Oracle / standard | `LISTAGG(expr, sep) WITHIN GROUP (ORDER BY ...)` | optional | `WITHIN GROUP` | `LISTAGG(DISTINCT ...)` |

Products per category, ordered by price, in PostgreSQL:

```sql
SELECT c.name AS category,
       string_agg(p.name, ', ' ORDER BY p.price DESC) AS products_by_price
FROM categories c
JOIN products p ON p.category_id = c.category_id
GROUP BY c.name
ORDER BY c.name;
```

```text
  category   |                  products_by_price                   
-------------+------------------------------------------------------
 Accessories | Mechanical Keyboard, USB-C Hub, Wireless Mouse
 Audio       | Noise-Cancelling Headphones, Bluetooth Speaker
 Books       | Database Internals, Learning SQL, Il Nome della Rosa
 Home        | Desk Lamp
 Kitchen     | Espresso Machine, Chef Knife, Cast Iron Pan
 Laptops     | ProBook 16, UltraBook 14, StudentBook 13
(6 rows)
```

The same in MySQL, using `SEPARATOR`:

MySQL 8.4:

```sql
SELECT c.name AS category,
       GROUP_CONCAT(p.name ORDER BY p.price DESC SEPARATOR ', ') AS products_by_price
FROM categories c
JOIN products p ON p.category_id = c.category_id
GROUP BY c.name
ORDER BY c.name;
```

```text
+-------------+------------------------------------------------------+
| category    | products_by_price                                    |
+-------------+------------------------------------------------------+
| Accessories | Mechanical Keyboard, USB-C Hub, Wireless Mouse       |
| Audio       | Noise-Cancelling Headphones, Bluetooth Speaker       |
| Books       | Database Internals, Learning SQL, Il Nome della Rosa |
| Home        | Desk Lamp                                            |
| Kitchen     | Espresso Machine, Chef Knife, Cast Iron Pan          |
| Laptops     | ProBook 16, UltraBook 14, StudentBook 13             |
+-------------+------------------------------------------------------+
```

SQLite accepts both its traditional `group_concat` and the standard-ish `string_agg` (3.44+), each with an `ORDER BY` inside the call:

SQLite 3.55:

```sql
SELECT c.name AS category,
       group_concat(p.sku, '|' ORDER BY p.sku DESC) AS skus_desc,
       string_agg(p.sku, '|' ORDER BY p.sku)        AS skus_asc
FROM categories c
JOIN products p ON p.category_id = c.category_id
WHERE c.name IN ('Laptops', 'Kitchen')
GROUP BY c.name;
```

```text
╭──────────┬─────────────────────────┬─────────────────────────╮
│ category │        skus_desc        │        skus_asc         │
╞══════════╪═════════════════════════╪═════════════════════════╡
│ Kitchen  │ KIT-003|KIT-002|KIT-001 │ KIT-001|KIT-002|KIT-003 │
│ Laptops  │ LAP-003|LAP-002|LAP-001 │ LAP-001|LAP-002|LAP-003 │
╰──────────┴─────────────────────────┴─────────────────────────╯
```

NULL inputs are skipped, so a group whose values are all NULL produces NULL, not an empty string:

```sql
SELECT country, string_agg(city, ', ' ORDER BY city) AS cities
FROM customers
WHERE country IN ('IT', 'PT')
GROUP BY country
ORDER BY country;
```

```text
 country |   cities    
---------+-------------
 IT      | Milan, Rome
 PT      | (null)
(2 rows)
```

`DISTINCT` and `ORDER BY` combine only if the ordering uses the aggregated expression (otherwise "which of the duplicate rows decides the position?" has no answer):

```sql
SELECT string_agg(DISTINCT country, ',' ORDER BY country) AS countries FROM customers;
SELECT string_agg(DISTINCT country, ',' ORDER BY created_at) AS countries FROM customers;
```

```text
         countries          
----------------------------
 CZ,DE,ES,FR,GB,IT,PT,SE,US
(1 row)

ERROR:  in an aggregate with DISTINCT, ORDER BY expressions must appear in argument list
LINE 1: SELECT string_agg(DISTINCT country, ',' ORDER BY created_at)...
                                                         ^
```

#### MySQL's group_concat_max_len truncation

MySQL silently truncates `GROUP_CONCAT` results to `group_concat_max_len` bytes (default 1024 in MySQL 8.4; MariaDB 11.4 defaults to 1 MB) and only raises a warning:

MySQL 8.4:

```sql
SET SESSION group_concat_max_len = 40;
SELECT GROUP_CONCAT(name ORDER BY name SEPARATOR ', ') AS names FROM customers;
SHOW WARNINGS;
```

```text
+------------------------------------------+
| names                                    |
+------------------------------------------+
| Alice Martin, Bruno Rossi, Chiara Bianch |
+------------------------------------------+
+---------+------+---------------------------------+
| Level   | Code | Message                         |
+---------+------+---------------------------------+
| Warning | 1260 | Row 3 was cut by GROUP_CONCAT() |
+---------+------+---------------------------------+
```

Raise it per session (`SET SESSION group_concat_max_len = 1000000`) before running exports that build long lists. MariaDB's `GROUP_CONCAT` also accepts `LIMIT`, handy for "top 3 per group" strings:

MariaDB 11.4:

```sql
SELECT c.name AS category,
       GROUP_CONCAT(p.name ORDER BY p.price DESC SEPARATOR ', ' LIMIT 2) AS two_dearest
FROM categories c
JOIN products p ON p.category_id = c.category_id
GROUP BY c.name
ORDER BY c.name;
```

```text
+-------------+------------------------------------------------+
| category    | two_dearest                                    |
+-------------+------------------------------------------------+
| Accessories | Mechanical Keyboard, USB-C Hub                 |
| Audio       | Noise-Cancelling Headphones, Bluetooth Speaker |
| Books       | Database Internals, Learning SQL               |
| Home        | Desk Lamp                                      |
| Kitchen     | Espresso Machine, Chef Knife                   |
| Laptops     | ProBook 16, UltraBook 14                       |
+-------------+------------------------------------------------+
```

### 7.2 array_agg (PostgreSQL)

`array_agg` collects values into an array, keeping NULLs (unlike `string_agg`). Combine with `FILTER` to drop them, with `DISTINCT` to deduplicate:

```sql
SELECT array_agg(city ORDER BY city)                         AS with_nulls,
       array_agg(city ORDER BY city) FILTER (WHERE city IS NOT NULL) AS without_nulls,
       array_agg(DISTINCT country ORDER BY country)          AS countries
FROM customers
WHERE country IN ('PT', 'IT');
```

```text
    with_nulls     | without_nulls | countries 
-------------------+---------------+-----------
 {Milan,Rome,NULL} | {Milan,Rome}  | {IT,PT}
(1 row)
```

Arrays are useful when the client wants a list per row, and as an intermediate result: "the products in each order", then "orders that contain both a laptop and a mouse":

```sql
SELECT o.order_id,
       array_agg(p.sku ORDER BY p.sku) AS skus
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
JOIN products p     ON p.product_id = oi.product_id
GROUP BY o.order_id
HAVING array_agg(p.sku) @> ARRAY['LAP-001', 'ACC-001']
ORDER BY o.order_id;
```

```text
 order_id |           skus            
----------+---------------------------
        1 | {ACC-001,LAP-001}
        7 | {ACC-001,AUD-001,LAP-001}
(2 rows)
```

The "first N per group" trick with array slicing (a window function is usually cleaner, see [guide 06](06-window-functions-and-ctes.md)):

```sql
SELECT customer_id,
       (array_agg(order_id ORDER BY ordered_at DESC))[1:2] AS two_latest_orders
FROM orders
GROUP BY customer_id
ORDER BY customer_id;
```

```text
 customer_id | two_latest_orders 
-------------+-------------------
           1 | {18,10}
           2 | {15,7}
           3 | {12,4}
           4 | {11,5}
           5 | {16,6}
           6 | {14,8}
           7 | {17,9}
           9 | {13}
(8 rows)
```

`array_agg` of arrays builds a multidimensional array (all inputs must have the same length). Array types are covered in [guide 08](08-json-arrays-full-text-and-special-types.md).

### 7.3 JSON aggregates

| Purpose | PostgreSQL | MySQL 8.4 | MariaDB 11.4 | SQLite |
|---|---|---|---|---|
| array of values | `json_agg`, `jsonb_agg`, `JSON_ARRAYAGG` (SQL/JSON, PG 16+) | `JSON_ARRAYAGG` | `JSON_ARRAYAGG` | `json_group_array`, `jsonb_group_array` |
| object from key/value pairs | `json_object_agg`, `jsonb_object_agg`, `JSON_OBJECTAGG(k VALUE v)` | `JSON_OBJECTAGG(k, v)` | `JSON_OBJECTAGG(k, v)` | `json_group_object` |
| ORDER BY inside | yes | **no** | yes (`JSON_ARRAYAGG`) | yes |
| NULL inputs | kept by `json_agg`; skipped by `JSON_ARRAYAGG` (default `ABSENT ON NULL`) | kept | kept | kept |

```sql
SELECT json_agg(city)                    AS json_agg,
       JSON_ARRAYAGG(city)               AS std_default,
       JSON_ARRAYAGG(city NULL ON NULL)  AS std_null_on_null
FROM customers
WHERE country IN ('PT', 'IT');
```

```text
        json_agg         |    std_default    |    std_null_on_null     
-------------------------+-------------------+-------------------------
 ["Milan", "Rome", null] | ["Milan", "Rome"] | ["Milan", "Rome", null]
(1 row)
```

Building nested documents is the main use: one JSON array of objects per category, sorted by price. Passing a whole row (`p`) to `json_agg` turns its columns into keys:

```sql
SELECT c.name AS category,
       json_agg(json_build_object('sku', p.sku, 'price', p.price) ORDER BY p.price DESC) AS products
FROM categories c
JOIN products p ON p.category_id = c.category_id
WHERE c.name IN ('Laptops', 'Audio')
GROUP BY c.name
ORDER BY c.name;
SELECT jsonb_agg(p ORDER BY p.sku) AS laptops
FROM (SELECT sku, price FROM products WHERE category_id = 3) AS p;
```

```text
 category |                                                        products                                                         
----------+-------------------------------------------------------------------------------------------------------------------------
 Audio    | [{"sku" : "AUD-001", "price" : 249.00}, {"sku" : "AUD-002", "price" : 79.00}]
 Laptops  | [{"sku" : "LAP-002", "price" : 2199.00}, {"sku" : "LAP-001", "price" : 1299.00}, {"sku" : "LAP-003", "price" : 649.00}]
(2 rows)

                                                      laptops                                                      
-------------------------------------------------------------------------------------------------------------------
 [{"sku": "LAP-001", "price": 1299.00}, {"sku": "LAP-002", "price": 2199.00}, {"sku": "LAP-003", "price": 649.00}]
(1 row)
```

Objects from key/value pairs. `json_object_agg` keeps duplicate keys in the text; `jsonb_object_agg` keeps the last value for a duplicate key; the SQL/JSON `JSON_OBJECTAGG` can be told `WITH UNIQUE KEYS` to raise an error instead:

```sql
SELECT jsonb_object_agg(sku, price ORDER BY sku) AS price_by_sku
FROM products
WHERE category_id = 3;
SELECT JSON_OBJECTAGG(country VALUE name WITH UNIQUE KEYS) FROM customers;
```

```text
                        price_by_sku                         
-------------------------------------------------------------
 {"LAP-001": 1299.00, "LAP-002": 2199.00, "LAP-003": 649.00}
(1 row)

ERROR:  duplicate JSON object key value: "IT"
```

MySQL's `JSON_ARRAYAGG` has no `ORDER BY`, so element order is not guaranteed; MariaDB's has one:

MySQL 8.4:

```sql
SELECT category_id, JSON_ARRAYAGG(sku ORDER BY sku DESC) AS skus FROM products GROUP BY category_id;
SELECT category_id, JSON_ARRAYAGG(sku) AS skus, JSON_OBJECTAGG(sku, price) AS prices
FROM products
WHERE category_id IN (3, 4)
GROUP BY category_id;
```

```text
ERROR 1064 (42000) at line 1: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'ORDER BY sku DESC) AS skus FROM products GROUP BY category_id' at line 1
+-------------+-----------------------------------+-------------------------------------------------------------+
| category_id | skus                              | prices                                                      |
+-------------+-----------------------------------+-------------------------------------------------------------+
|           3 | ["LAP-001", "LAP-002", "LAP-003"] | {"LAP-001": 1299.00, "LAP-002": 2199.00, "LAP-003": 649.00} |
|           4 | ["ACC-001", "ACC-002", "ACC-003"] | {"ACC-001": 29.90, "ACC-002": 89.00, "ACC-003": 45.50}      |
+-------------+-----------------------------------+-------------------------------------------------------------+
```

MariaDB 11.4:

```sql
SELECT category_id, JSON_ARRAYAGG(sku ORDER BY sku DESC) AS skus
FROM products
WHERE category_id IN (3, 4)
GROUP BY category_id;
```

```text
+-------------+---------------------------------+
| category_id | skus                            |
+-------------+---------------------------------+
|           3 | ["LAP-003","LAP-002","LAP-001"] |
|           4 | ["ACC-003","ACC-002","ACC-001"] |
+-------------+---------------------------------+
```

In MySQL, when order matters, build the list with `GROUP_CONCAT(... ORDER BY ...)` and wrap it, or aggregate in the client. SQLite:

SQLite 3.55:

```sql
SELECT json_group_array(sku ORDER BY sku)           AS skus,
       json_group_object(sku, price)                 AS price_by_sku
FROM products
WHERE category_id = 3;
```

```text
╭─────────────────────────────────┬─────────────────────────────────────────────────────╮
│              skus               │                    price_by_sku                     │
╞═════════════════════════════════╪═════════════════════════════════════════════════════╡
│ ["LAP-001","LAP-002","LAP-003"] │ {"LAP-001":1299.0,"LAP-002":2199.0,"LAP-003":649.0} │
╰─────────────────────────────────┴─────────────────────────────────────────────────────╯
```

JSON functions beyond aggregation (path queries, indexing, `jsonb` operators) are in [guide 08](08-json-arrays-full-text-and-special-types.md).

---

## 8. Boolean and bitwise aggregates

PostgreSQL has `bool_and(expr)` (true if every non-NULL input is true), `bool_or(expr)` (true if any is), and the standard spelling `every(expr)` for `bool_and`. They answer "do all / any rows in the group satisfy ...?" without counting:

```sql
SELECT c.name AS category,
       bool_and(p.stock > 0)        AS all_in_stock,
       bool_or(p.discontinued)      AS has_discontinued,
       every(p.price < 100)         AS all_under_100
FROM categories c
JOIN products p ON p.category_id = c.category_id
GROUP BY c.name
ORDER BY c.name;
```

```text
  category   | all_in_stock | has_discontinued | all_under_100 
-------------+--------------+------------------+---------------
 Accessories | t            | f                | t
 Audio       | t            | f                | f
 Books       | t            | f                | t
 Home        | t            | f                | t
 Kitchen     | t            | f                | f
 Laptops     | f            | t                | f
(6 rows)
```

Customers for whom every order was delivered (customer 9 has only a pending order, 7 only paid and cancelled ones):

```sql
SELECT o.customer_id, c.name,
       bool_and(o.status = 'delivered') AS all_delivered,
       bool_or(o.status = 'cancelled')  AS ever_cancelled
FROM orders o JOIN customers c ON c.customer_id = o.customer_id
GROUP BY o.customer_id, c.name
ORDER BY o.customer_id;
```

```text
 customer_id |      name      | all_delivered | ever_cancelled 
-------------+----------------+---------------+----------------
           1 | Alice Martin   | f             | f
           2 | Bruno Rossi    | f             | f
           3 | Chiara Bianchi | f             | t
           4 | David Smith    | f             | f
           5 | Eva Novak      | f             | f
           6 | Frank Müller   | t             | f
           7 | Grace Lee      | f             | t
           9 | Ines García    | f             | f
(8 rows)
```

Like other aggregates, they skip NULLs and return NULL on empty input. Other engines lack these names; use `min`/`max` over a 0/1 expression (MySQL, MariaDB, SQLite), or `bit_and`/`bit_or`:

MySQL 8.4:

```sql
SELECT c.name AS category,
       min(p.stock > 0)      AS all_in_stock,
       max(p.discontinued)   AS has_discontinued,
       bit_and(p.price < 100) AS all_under_100
FROM categories c
JOIN products p ON p.category_id = c.category_id
GROUP BY c.name
ORDER BY c.name;
```

```text
+-------------+--------------+------------------+---------------+
| category    | all_in_stock | has_discontinued | all_under_100 |
+-------------+--------------+------------------+---------------+
| Accessories |            1 |                0 |             1 |
| Audio       |            1 |                0 |             0 |
| Books       |            1 |                0 |             1 |
| Home        |            1 |                0 |             1 |
| Kitchen     |            1 |                0 |             0 |
| Laptops     |            0 |                1 |             0 |
+-------------+--------------+------------------+---------------+
```

`bit_and`, `bit_or` and `bit_xor` (PostgreSQL, MySQL, MariaDB) aggregate integer bit masks: a permissions mask shared by every row in a group, or the union of feature flags.

```sql
SELECT bit_or(flags)  AS any_flag,
       bit_and(flags) AS common_flags,
       bit_xor(flags) AS parity
FROM (VALUES (5), (7), (13)) AS t(flags);
```

```text
 any_flag | common_flags | parity 
----------+--------------+--------
       15 |            5 |     15
(1 row)
```

5 = 0101, 7 = 0111, 13 = 1101: the union is 1111 (15), the intersection 0101 (5), and the XOR happens to be 1111 (15) as well (0101 xor 0111 = 0010, then 0010 xor 1101 = 1111).

---

## 9. Statistical aggregates

PostgreSQL implements the full set of SQL:2003 statistical aggregates; MySQL and MariaDB have standard deviation and variance only; SQLite has none built in.

| Function | Meaning | PostgreSQL | MySQL / MariaDB | SQLite |
|---|---|---|---|---|
| `stddev_samp`, `var_samp` | sample (n-1 denominator) | yes | yes | no |
| `stddev_pop`, `var_pop` | population (n denominator) | yes | yes | no |
| `stddev`, `variance` | alias | **sample** | **population** (`STD`, `STDDEV`, `VARIANCE`) | no |
| `covar_samp`, `covar_pop`, `corr` | covariance, Pearson correlation | yes | no | no |
| `regr_slope`, `regr_intercept`, `regr_r2`, `regr_count`, `regr_avgx`, `regr_avgy`, `regr_sxx`, `regr_syy`, `regr_sxy` | least-squares linear regression of y on x | yes | no | no |

The alias row is a trap when porting: `stddev()` is the sample deviation in PostgreSQL (and Oracle) but the population deviation in MySQL and MariaDB. Always spell out `_samp` or `_pop`.

```sql
SELECT round(stddev(salary), 2)     AS stddev_alias,
       round(stddev_samp(salary), 2) AS samp,
       round(stddev_pop(salary), 2)  AS pop,
       round(variance(salary))       AS variance_alias
FROM employees;
```

```text
 stddev_alias |   samp   |   pop    | variance_alias 
--------------+----------+----------+----------------
     29442.81 | 29442.81 | 28189.34 |      866878788
(1 row)
```

MySQL 8.4:

```sql
SELECT round(stddev(salary), 2)      AS stddev_alias,
       round(stddev_samp(salary), 2) AS samp,
       round(stddev_pop(salary), 2)  AS pop,
       round(variance(salary))       AS variance_alias
FROM employees;
```

```text
+--------------+----------+----------+----------------+
| stddev_alias | samp     | pop      | variance_alias |
+--------------+----------+----------+----------------+
|     28189.34 | 29442.81 | 28189.34 |      794638889 |
+--------------+----------+----------+----------------+
```

Per group, with the summary statistics usually shown together. A single-row group has an undefined sample deviation, so it is NULL:

```sql
SELECT department,
       count(*)                     AS n,
       round(avg(salary))           AS mean,
       min(salary)                  AS lo,
       max(salary)                  AS hi,
       round(stddev_samp(salary))   AS sd
FROM employees
GROUP BY department
ORDER BY mean DESC;
```

```text
 department  | n |  mean  |    lo     |    hi     |   sd   
-------------+---+--------+-----------+-----------+--------
 Management  | 1 | 150000 | 150000.00 | 150000.00 | (null)
 Engineering | 5 |  92000 |  72000.00 | 120000.00 |  18695
 Sales       | 3 |  78000 |  61000.00 | 105000.00 |  23643
 Support     | 3 |  58000 |  52000.00 |  70000.00 |  10392
(4 rows)
```

Correlation and regression take `(Y, X)` in that order. Is stock level related to price in the catalogue?

```sql
SELECT round(corr(stock, price)::numeric, 3)           AS r,
       round(regr_r2(stock, price)::numeric, 3)        AS r_squared,
       round(regr_slope(stock, price)::numeric, 4)     AS slope,
       round(regr_intercept(stock, price)::numeric, 1) AS intercept,
       regr_count(stock, price)                         AS n
FROM products;
```

```text
   r    | r_squared |  slope  | intercept | n  
--------+-----------+---------+-----------+----
 -0.465 |     0.216 | -0.0308 |      54.0 | 15
(1 row)
```

A weak negative correlation: dearer products are stocked in smaller quantities, about 3 units fewer per 100 of price. These functions return `double precision`, hence the cast before `round(numeric, int)`. Rows where either argument is NULL are ignored by all two-argument statistical aggregates.

SQLite has no statistical aggregates, but variance is easy to derive from `avg` (fine for small, well-scaled data; the textbook formula loses precision when the mean is large relative to the spread):

SQLite 3.55:

```sql
SELECT count(*) AS n,
       avg(salary) AS mean,
       sqrt((sum(salary * salary) - sum(salary) * sum(salary) / count(*)) / (count(*) - 1)) AS stddev_samp
FROM employees;
```

```text
╭────┬────────────────────┬────────────────────╮
│ n  │        mean        │    stddev_samp     │
╞════╪════════════════════╪════════════════════╡
│ 12 │ 84833.333333333329 │ 29442.805366995657 │
╰────┴────────────────────┴────────────────────╯
```

---

## 10. Ordered-set aggregates: percentiles, median, mode

Ordered-set aggregates (SQL:2008) need their input sorted. The sort key is given in a `WITHIN GROUP (ORDER BY ...)` clause, and the argument inside the parentheses is a parameter, not a per-row value:

| Function | Returns |
|---|---|
| `percentile_cont(f) WITHIN GROUP (ORDER BY x)` | continuous percentile: interpolates between the two nearest values |
| `percentile_disc(f) WITHIN GROUP (ORDER BY x)` | discrete percentile: the first value whose cumulative position reaches `f` (always an actual input value) |
| `mode() WITHIN GROUP (ORDER BY x)` | most frequent value (the smallest under the ordering if several tie) |

### 10.1 Median and quartiles in PostgreSQL

```sql
SELECT percentile_cont(0.5) WITHIN GROUP (ORDER BY price) AS median_cont,
       percentile_disc(0.5) WITHIN GROUP (ORDER BY price) AS median_disc,
       avg(price)                                         AS mean
FROM products;
```

```text
 median_cont | median_disc |         mean         
-------------+-------------+----------------------
          59 |       59.00 | 352.4586666666666667
(1 row)
```

With 15 products the median is the 8th value, so both forms agree; the mean is pulled up by the three laptops. With an even count they differ: `percentile_cont` averages the two middle values, `percentile_disc` returns the lower one.

```sql
SELECT percentile_cont(0.5) WITHIN GROUP (ORDER BY x) AS cont,
       percentile_disc(0.5) WITHIN GROUP (ORDER BY x) AS disc
FROM (VALUES (1), (2), (3), (10)) AS t(x);
```

```text
 cont | disc 
------+------
  2.5 |    2
(1 row)
```

Pass an array to get several percentiles in one sort. Note that `percentile_cont` computes in `double precision`, even for `numeric` input, so values can carry binary noise; round them for display:

```sql
SELECT percentile_cont(ARRAY[0.25, 0.5, 0.75]) WITHIN GROUP (ORDER BY price) AS quartiles,
       percentile_disc(ARRAY[0.25, 0.5, 0.75]) WITHIN GROUP (ORDER BY price) AS quartiles_disc
FROM products;
```

```text
          quartiles          |    quartiles_disc    
-----------------------------+----------------------
 {42.495000000000005,59,324} | {39.99,59.00,399.00}
(1 row)
```

Per group, they behave like any aggregate, and `FILTER` works too:

```sql
SELECT department,
       count(*) AS n,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY salary) AS median_salary,
       round(avg(salary)) AS mean_salary
FROM employees
GROUP BY department
ORDER BY median_salary DESC;
```

```text
 department  | n | median_salary | mean_salary 
-------------+---+---------------+-------------
 Management  | 1 |        150000 |      150000
 Engineering | 5 |         95000 |       92000
 Sales       | 3 |         68000 |       78000
 Support     | 3 |         52000 |       58000
(4 rows)
```

Median order value, where an order's value must first be aggregated from its lines:

```sql
SELECT percentile_cont(0.5) WITHIN GROUP (ORDER BY order_total) AS median_order,
       round(avg(order_total), 2)                                AS mean_order
FROM (SELECT o.order_id, sum(oi.quantity * oi.unit_price) AS order_total
      FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
      WHERE o.status <> 'cancelled'
      GROUP BY o.order_id) AS t;
```

```text
 median_order | mean_order 
--------------+------------
       349.75 |     600.41
(1 row)
```

### 10.2 mode()

```sql
SELECT mode() WITHIN GROUP (ORDER BY quantity)  AS typical_quantity,
       mode() WITHIN GROUP (ORDER BY product_id) AS most_ordered_product_id
FROM order_items;
SELECT p.name, count(*) AS order_lines
FROM order_items oi JOIN products p ON p.product_id = oi.product_id
GROUP BY p.name
ORDER BY order_lines DESC, p.name
LIMIT 4;
```

```text
 typical_quantity | most_ordered_product_id 
------------------+-------------------------
                1 |                       1
(1 row)

            name             | order_lines 
-----------------------------+-------------
 Learning SQL                |           3
 Mechanical Keyboard         |           3
 Noise-Cancelling Headphones |           3
 UltraBook 14                |           3
(4 rows)
```

Four products (ids 1, 5, 7 and 13) tie with 3 order lines each; `mode()` silently returns the smallest of the tied values. If ties matter, count explicitly as in the second query.

### 10.3 Median and percentiles across dialects

| Engine | Median / percentile support |
|---|---|
| PostgreSQL | `percentile_cont`, `percentile_disc`, `mode` as ordered-set aggregates (with `GROUP BY`) |
| Oracle 23ai | `PERCENTILE_CONT`, `PERCENTILE_DISC`, `MEDIAN(x)`, `STATS_MODE` as aggregates and analytic functions |
| SQL Server 2025 | `PERCENTILE_CONT` / `PERCENTILE_DISC` only as window functions (`OVER (PARTITION BY ...)`) |
| MariaDB 11.4 | `PERCENTILE_CONT`, `PERCENTILE_DISC`, `MEDIAN(x)` only as window functions |
| MySQL 8.4 | none; emulate with window functions |
| SQLite 3.55 | `median(x)`, `percentile(x, p)` (p in 0..100), `percentile_cont(x, f)`, `percentile_disc(x, f)` as ordinary aggregates, when built with `SQLITE_ENABLE_PERCENTILE` (the `sqlite3` CLI is) |

SQLite 3.55 (note the argument style: the fraction is a second argument, not a `WITHIN GROUP` clause):

```sql
SELECT median(price)                AS median,
       percentile(price, 90)        AS p90,
       percentile_cont(price, 0.9)  AS p90_cont,
       percentile_disc(price, 0.9)  AS p90_disc
FROM products;
SELECT department, median(salary) AS median_salary
FROM employees
GROUP BY department
ORDER BY median_salary DESC;
```

```text
╭────────┬────────────────────┬────────────────────┬──────────╮
│ median │        p90         │      p90_cont      │ p90_disc │
╞════════╪════════════════════╪════════════════════╪══════════╡
│   59.0 │ 1038.9999999999998 │ 1038.9999999999998 │    649.0 │
╰────────┴────────────────────┴────────────────────┴──────────╯
╭─────────────┬───────────────╮
│ department  │ median_salary │
╞═════════════╪═══════════════╡
│ Management  │      150000.0 │
│ Engineering │       95000.0 │
│ Sales       │       68000.0 │
│ Support     │       52000.0 │
╰─────────────┴───────────────╯
```

MariaDB's window-function form returns the value on every row of the partition; collapse with `DISTINCT` (or `GROUP BY` in an outer query):

MariaDB 11.4:

```sql
SELECT DISTINCT department,
       PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary) OVER (PARTITION BY department) AS median_salary,
       MEDIAN(salary) OVER (PARTITION BY department) AS median_alias
FROM employees
ORDER BY median_salary DESC;
```

```text
+-------------+-------------------+-------------------+
| department  | median_salary     | median_alias      |
+-------------+-------------------+-------------------+
| Management  | 150000.0000000000 | 150000.0000000000 |
| Engineering |  95000.0000000000 |  95000.0000000000 |
| Sales       |  68000.0000000000 |  68000.0000000000 |
| Support     |  52000.0000000000 |  52000.0000000000 |
+-------------+-------------------+-------------------+
```

MySQL has no percentile function. The standard workaround numbers the rows in each group and averages the one or two middle rows:

MySQL 8.4:

```sql
-- file: median-mysql.sql
SELECT department, avg(salary) AS median_salary
FROM (
    SELECT department, salary,
           ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary) AS rn,
           COUNT(*)     OVER (PARTITION BY department)                 AS cnt
    FROM employees
) AS ranked
WHERE rn IN (FLOOR((cnt + 1) / 2.0), CEIL((cnt + 1) / 2.0))
GROUP BY department
ORDER BY median_salary DESC;
```

```text
+-------------+---------------+
| department  | median_salary |
+-------------+---------------+
| Management  | 150000.000000 |
| Engineering |  95000.000000 |
| Sales       |  68000.000000 |
| Support     |  52000.000000 |
+-------------+---------------+
```

For odd `cnt` both bounds are the middle row; for even `cnt` they are the two middle rows, and `avg` interpolates exactly like `percentile_cont(0.5)`. The same query runs on PostgreSQL, MariaDB and SQLite; the `2.0` matters there, because `(cnt + 1) / 2` would be integer division and pick only one middle row for even counts.

```sql
-- SQL Server 2025 (not run)
SELECT DISTINCT department,
       PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary) OVER (PARTITION BY department) AS median_salary
FROM employees;
-- Oracle 23ai (not run)
SELECT department, MEDIAN(salary) AS median_salary FROM employees GROUP BY department;
```

---

## 11. Hypothetical-set aggregates

The ranking functions `rank`, `dense_rank`, `percent_rank` and `cume_dist` also exist as aggregates with `WITHIN GROUP`. Given a hypothetical value, they answer "what would this value's rank be if it were inserted into the group?". The arguments are the hypothetical value(s); the `ORDER BY` lists the columns to compare against.

Where would a new product priced at 100 rank among existing products, overall and in each top-level category?

```sql
SELECT rank(100)         WITHIN GROUP (ORDER BY price DESC) AS rank_from_top,
       dense_rank(100)   WITHIN GROUP (ORDER BY price DESC) AS dense_rank_from_top,
       percent_rank(100) WITHIN GROUP (ORDER BY price)      AS pct_rank,
       cume_dist(100)    WITHIN GROUP (ORDER BY price)      AS cume_dist
FROM products;
```

```text
 rank_from_top | dense_rank_from_top |      pct_rank      | cume_dist 
---------------+---------------------+--------------------+-----------
             6 |                   6 | 0.6666666666666666 |    0.6875
(1 row)
```

Five products cost more than 100, so it would rank 6th from the top; `percent_rank` is (rank - 1) / (rows - 1) computed with the hypothetical row included: ten of the fifteen existing products are cheaper, giving 10 / 15 = 0.667. Per group, and for a salary offer of 90,000:

```sql
SELECT department,
       count(*)                                         AS headcount,
       rank(90000) WITHIN GROUP (ORDER BY salary DESC)  AS would_rank,
       round(percent_rank(90000) WITHIN GROUP (ORDER BY salary)::numeric, 2) AS pct_below
FROM employees
GROUP BY department
ORDER BY department;
```

```text
 department  | headcount | would_rank | pct_below 
-------------+-----------+------------+-----------
 Engineering |         5 |          4 |      0.40
 Management  |         1 |          2 |      0.00
 Sales       |         3 |          2 |      0.67
 Support     |         3 |          1 |      1.00
(4 rows)
```

Hypothetical-set aggregates are PostgreSQL and Oracle features (SQL:2008); the other engines have these functions only as window functions (see [guide 06](06-window-functions-and-ctes.md)), where the equivalent is a `count(*) FILTER (WHERE salary > 90000) + 1` style computation.

---

## 12. GROUPING SETS, ROLLUP and CUBE

Reports often need several levels of aggregation at once: revenue per country and status, plus a subtotal per country, plus a grand total. Instead of a `UNION ALL` of several `GROUP BY` queries, SQL:1999 defined grouping sets, which compute several groupings in one statement (and usually one scan).

### 12.1 GROUPING SETS

`GROUP BY GROUPING SETS ((a, b), (a), ())` is equivalent to the `UNION ALL` of three queries grouped by `(a, b)`, by `(a)`, and by nothing. Columns that are not part of the current grouping set are returned as NULL.

```sql
SELECT c.country, o.status, count(*) AS orders
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
WHERE c.country IN ('FR', 'IT', 'US')
GROUP BY GROUPING SETS ((c.country, o.status), (c.country), ())
ORDER BY c.country NULLS LAST, o.status NULLS LAST;
```

```text
 country |  status   | orders 
---------+-----------+--------
 FR      | delivered |      3
 FR      | pending   |      1
 FR      | (null)    |      4
 IT      | cancelled |      1
 IT      | delivered |      3
 IT      | paid      |      1
 IT      | (null)    |      5
 US      | cancelled |      1
 US      | paid      |      1
 US      | (null)    |      2
 (null)  | (null)    |     11
(11 rows)
```

Grouping sets need not be hierarchical. Counting orders by country and, independently, by status, in one result:

```sql
SELECT c.country, o.status, count(*) AS orders
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
GROUP BY GROUPING SETS ((c.country), (o.status))
ORDER BY c.country NULLS LAST, o.status;
```

```text
 country |  status   | orders 
---------+-----------+--------
 CZ      | (null)    |      2
 DE      | (null)    |      2
 ES      | (null)    |      1
 FR      | (null)    |      4
 GB      | (null)    |      2
 IT      | (null)    |      5
 US      | (null)    |      2
 (null)  | cancelled |      2
 (null)  | delivered |     10
 (null)  | paid      |      2
 (null)  | pending   |      2
 (null)  | shipped   |      2
(12 rows)
```

### 12.2 ROLLUP

`ROLLUP (a, b, c)` is shorthand for the hierarchical sets `(a, b, c), (a, b), (a), ()`: each level drops the rightmost column. It is the natural shape for subtotals in a drill-down (year, month, day; country, city; category, product).

Revenue per year and quarter with quarter subtotals, year totals and a grand total:

```sql
SELECT extract(year FROM o.ordered_at)    AS year,
       extract(quarter FROM o.ordered_at) AS quarter,
       count(DISTINCT o.order_id)         AS orders,
       sum(oi.quantity * oi.unit_price)   AS revenue
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.status <> 'cancelled'
GROUP BY ROLLUP (extract(year FROM o.ordered_at), extract(quarter FROM o.ordered_at))
ORDER BY year NULLS LAST, quarter NULLS LAST;
```

```text
  year  | quarter | orders | revenue 
--------+---------+--------+---------
   2026 |       1 |      5 | 2453.37
   2026 |       2 |      5 | 4069.79
   2026 |       3 |      4 | 1288.47
   2026 |       4 |      2 | 1795.00
   2026 |  (null) |     16 | 9606.63
 (null) |  (null) |     16 | 9606.63
(6 rows)
```

Only one year exists in the data, so the year subtotal and the grand total coincide.

### 12.3 CUBE

`CUBE (a, b)` produces every combination: `(a, b), (a), (b), ()`. With n columns that is 2^n grouping sets, so keep it to two or three columns.

```sql
SELECT c.country, o.status, count(*) AS orders
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
WHERE c.country IN ('FR', 'IT')
GROUP BY CUBE (c.country, o.status)
ORDER BY c.country NULLS LAST, o.status NULLS LAST;
```

```text
 country |  status   | orders 
---------+-----------+--------
 FR      | delivered |      3
 FR      | pending   |      1
 FR      | (null)    |      4
 IT      | cancelled |      1
 IT      | delivered |      3
 IT      | paid      |      1
 IT      | (null)    |      5
 (null)  | cancelled |      1
 (null)  | delivered |      6
 (null)  | paid      |      1
 (null)  | pending   |      1
 (null)  | (null)    |      9
(12 rows)
```

The rows with a NULL country and a non-NULL status are the per-status totals across the two countries.

### 12.4 The GROUPING() function and the NULL ambiguity

The NULLs that mark "this column was rolled up" look exactly like real NULLs in the data. `customers.city` is NULL for the Portuguese customer, so a rollup by country and city produces two indistinguishable `PT | (null)` rows:

```sql
SELECT country, city, count(*) AS customers
FROM customers
WHERE country IN ('IT', 'PT')
GROUP BY ROLLUP (country, city)
ORDER BY country, city;
```

```text
 country |  city  | customers 
---------+--------+-----------
 IT      | Milan  |         1
 IT      | Rome   |         1
 IT      | (null) |         2
 PT      | (null) |         1
 PT      | (null) |         1
 (null)  | (null) |         3
(6 rows)
```

`GROUPING(col)` returns 1 if `col` is aggregated away (a "super-aggregate" NULL) in the current row and 0 if it is a real grouping value. With several arguments it returns a bit mask, the first argument being the most significant bit. Use it to label subtotal rows and to sort them:

```sql
SELECT CASE WHEN GROUPING(country) = 1 THEN 'ALL COUNTRIES' ELSE country END AS country,
       CASE WHEN GROUPING(city) = 1    THEN 'all cities'
            ELSE coalesce(city, '(unknown city)') END                         AS city,
       GROUPING(country, city)                                                AS level,
       count(*)                                                               AS customers
FROM customers
WHERE country IN ('IT', 'PT')
GROUP BY ROLLUP (country, city)
ORDER BY GROUPING(country), country, GROUPING(city), city;
```

```text
    country    |      city      | level | customers 
---------------+----------------+-------+-----------
 IT            | Milan          |     0 |         1
 IT            | Rome           |     0 |         1
 IT            | all cities     |     1 |         2
 PT            | (unknown city) |     0 |         1
 PT            | all cities     |     1 |         1
 ALL COUNTRIES | all cities     |     3 |         3
(6 rows)
```

`level` 0 is a detail row, 1 a per-country subtotal (city rolled up), 3 the grand total (both rolled up, binary 11). `GROUPING` is also handy in `HAVING`, for instance `HAVING GROUPING(city) = 1` keeps only the subtotals.

### 12.5 Combining and nesting

Grouping specifications can be mixed; the result is the cross product of the individual sets. `GROUP BY a, ROLLUP (b, c)` means `(a, b, c), (a, b), (a)`, i.e. a rollup within each `a`:

```sql
SELECT c.country, o.status, extract(month FROM o.ordered_at) AS month, count(*) AS orders
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
WHERE c.country = 'IT'
GROUP BY c.country, ROLLUP (o.status, extract(month FROM o.ordered_at))
ORDER BY o.status NULLS LAST, month NULLS LAST;
```

```text
 country |  status   | month  | orders 
---------+-----------+--------+--------
 IT      | cancelled |      2 |      1
 IT      | cancelled | (null) |      1
 IT      | delivered |      1 |      1
 IT      | delivered |      4 |      1
 IT      | delivered |      7 |      1
 IT      | delivered | (null) |      3
 IT      | paid      |      9 |      1
 IT      | paid      | (null) |      1
 IT      | (null)    | (null) |      5
(9 rows)
```

The cross product can generate the same grouping set twice (for example `GROUP BY ROLLUP (a), ROLLUP (a)`). PostgreSQL's `GROUP BY DISTINCT` (SQL:2016 set quantifier, PostgreSQL 14+) removes such duplicate sets before computing:

```sql
SELECT status, count(*) AS n FROM orders GROUP BY ROLLUP (status), ROLLUP (status) ORDER BY status NULLS LAST;
SELECT status, count(*) AS n FROM orders GROUP BY DISTINCT ROLLUP (status), ROLLUP (status) ORDER BY status NULLS LAST;
```

```text
  status   | n  
-----------+----
 cancelled |  2
 cancelled |  2
 cancelled |  2
 delivered | 10
 delivered | 10
 delivered | 10
 paid      |  2
 paid      |  2
 paid      |  2
 pending   |  2
 pending   |  2
 pending   |  2
 shipped   |  2
 shipped   |  2
 shipped   |  2
 (null)    | 18
(16 rows)

  status   | n  
-----------+----
 cancelled |  2
 delivered | 10
 paid      |  2
 pending   |  2
 shipped   |  2
 (null)    | 18
(6 rows)
```

### 12.6 MySQL and MariaDB: WITH ROLLUP

MySQL and MariaDB support only `ROLLUP`, spelled as a modifier after the column list. MySQL 8.0+ has `GROUPING()`; MariaDB 11.4 does not, so there you can only distinguish subtotal NULLs from data NULLs by making sure the grouping columns cannot be NULL (for example `GROUP BY coalesce(city, '(unknown)')`).

MySQL 8.4:

```sql
SELECT IF(GROUPING(c.country), 'ALL', c.country) AS country,
       IF(GROUPING(o.status),  'all', o.status)  AS status,
       count(*)                                  AS orders
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
WHERE c.country IN ('FR', 'IT')
GROUP BY c.country, o.status WITH ROLLUP;
```

```text
+---------+-----------+--------+
| country | status    | orders |
+---------+-----------+--------+
| FR      | delivered |      3 |
| FR      | pending   |      1 |
| FR      | all       |      4 |
| IT      | cancelled |      1 |
| IT      | delivered |      3 |
| IT      | paid      |      1 |
| IT      | all       |      5 |
| ALL     | all       |      9 |
+---------+-----------+--------+
```

MariaDB 11.4:

```sql
SELECT c.country, o.status, count(*) AS orders
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
WHERE c.country IN ('FR', 'IT')
GROUP BY c.country, o.status WITH ROLLUP;
SELECT GROUPING(country) FROM customers GROUP BY country WITH ROLLUP;
```

```text
+---------+-----------+--------+
| country | status    | orders |
+---------+-----------+--------+
| FR      | delivered |      3 |
| FR      | pending   |      1 |
| FR      | NULL      |      4 |
| IT      | cancelled |      1 |
| IT      | delivered |      3 |
| IT      | paid      |      1 |
| IT      | NULL      |      5 |
| NULL    | NULL      |      9 |
+---------+-----------+--------+
ERROR 1305 (42000) at line 6: FUNCTION g04.GROUPING does not exist
```

`WITH ROLLUP` returns each subtotal right after its group, in grouping order. MySQL 8.0.12 and later also accept an `ORDER BY` alongside it; MariaDB rejects the combination, so wrap the rollup in a derived table and sort outside:

```sql
SELECT country, status, count(*) AS n
FROM customers JOIN orders USING (customer_id)
WHERE country IN ('FR', 'IT')
GROUP BY country, status WITH ROLLUP
ORDER BY n DESC LIMIT 3;
```

MySQL 8.4:

```text
+---------+--------+---+
| country | status | n |
+---------+--------+---+
| NULL    | NULL   | 9 |
| IT      | NULL   | 5 |
| FR      | NULL   | 4 |
+---------+--------+---+
```

MariaDB 11.4:

```text
ERROR 1221 (HY000) at line 1: Incorrect usage of CUBE/ROLLUP and ORDER BY
```

| Feature | PostgreSQL | MySQL 8.4 | MariaDB 11.4 | SQLite | SQL Server / Oracle |
|---|---|---|---|---|---|
| `GROUPING SETS` | yes | no | no | no | yes |
| `ROLLUP (...)` | yes | `WITH ROLLUP` | `WITH ROLLUP` | no | yes (SQL Server also `WITH ROLLUP`) |
| `CUBE (...)` | yes | no | no | no | yes |
| `GROUPING()` | yes (multi-arg bit mask) | yes (multi-arg) | no | no | yes; also `GROUPING_ID()` |

SQLite has none of these; emulate with `UNION ALL`, which is also the portable fallback everywhere:

SQLite 3.55:

```sql
SELECT * FROM (
    SELECT country, status, count(*) AS orders
    FROM customers JOIN orders USING (customer_id)
    WHERE country IN ('FR', 'IT')
    GROUP BY country, status
    UNION ALL
    SELECT country, NULL, count(*)
    FROM customers JOIN orders USING (customer_id)
    WHERE country IN ('FR', 'IT')
    GROUP BY country
    UNION ALL
    SELECT NULL, NULL, count(*)
    FROM customers JOIN orders USING (customer_id)
    WHERE country IN ('FR', 'IT')
)
ORDER BY country IS NULL, country, status IS NULL, status;
```

```text
╭─────────┬───────────┬────────╮
│ country │  status   │ orders │
╞═════════╪═══════════╪════════╡
│ FR      │ delivered │      3 │
│ FR      │ pending   │      1 │
│ FR      │ NULL      │      4 │
│ IT      │ cancelled │      1 │
│ IT      │ delivered │      3 │
│ IT      │ paid      │      1 │
│ IT      │ NULL      │      5 │
│ NULL    │ NULL      │      9 │
╰─────────┴───────────┴────────╯
```

The outer `SELECT` is needed because SQLite only accepts plain output column names (not expressions such as `country IS NULL`) in the `ORDER BY` of a compound query.

### 12.7 How grouping sets execute

PostgreSQL computes several grouping sets from one input. Hashable sets are aggregated in parallel hash tables in a single pass (`MixedAggregate`), and sets that need sorting share sorts where the order allows:

```sql
EXPLAIN (COSTS OFF)
SELECT c.country, o.status, count(*)
FROM customers c JOIN orders o ON o.customer_id = c.customer_id
GROUP BY CUBE (c.country, o.status);
```

```text
                     QUERY PLAN                     
----------------------------------------------------
 MixedAggregate
   Hash Key: c.country, o.status
   Hash Key: c.country
   Hash Key: o.status
   Group Key: ()
   ->  Hash Join
         Hash Cond: (o.customer_id = c.customer_id)
         ->  Seq Scan on orders o
         ->  Hash
               ->  Seq Scan on customers c
(10 rows)
```

That single scan is the main reason to prefer grouping sets over a `UNION ALL` of separate queries, which reads and joins the base tables once per level.

---

## 13. Counting distinct combinations

"How many distinct (customer, product) pairs were ever ordered?" needs a distinct count over more than one column. The engines differ:

| Engine | Syntax | Rows with a NULL in any column |
|---|---|---|
| PostgreSQL | `count(DISTINCT (a, b))` (a row value) | counted (a row value is never NULL as a whole) |
| MySQL / MariaDB | `count(DISTINCT a, b)` | skipped |
| SQLite | not supported; use a subquery | depends on the workaround |
| everywhere | `SELECT count(*) FROM (SELECT DISTINCT a, b FROM t) AS d` | counted, NULLs grouped together |

```sql
SELECT count(DISTINCT (o.customer_id, oi.product_id)) AS customer_product_pairs,
       count(DISTINCT o.customer_id)                  AS customers,
       count(DISTINCT oi.product_id)                  AS products
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id;
```

```text
 customer_product_pairs | customers | products 
------------------------+-----------+----------
                     29 |         8 |       15
(1 row)
```

The derived-table form is portable and equivalent:

```sql
SELECT count(*) AS customer_product_pairs
FROM (SELECT DISTINCT o.customer_id, oi.product_id
      FROM orders o JOIN order_items oi ON oi.order_id = o.order_id) AS d;
```

```text
 customer_product_pairs 
------------------------
                     29
(1 row)
```

MySQL 8.4:

```sql
SELECT count(DISTINCT o.customer_id, oi.product_id) AS customer_product_pairs
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id;
```

```text
+------------------------+
| customer_product_pairs |
+------------------------+
|                     29 |
+------------------------+
```

The NULL rules differ, which shows when the columns are nullable:

```sql
SELECT count(DISTINCT (a, b)) AS distinct_rows, count(*) AS all_rows
FROM (VALUES (1, NULL::int), (1, 2), (1, 2), (NULL, NULL)) AS t(a, b);
```

```text
 distinct_rows | all_rows 
---------------+----------
             3 |        4
(1 row)
```

MySQL 8.4:

```sql
SELECT count(DISTINCT a, b) AS distinct_rows, count(*) AS all_rows
FROM (SELECT 1 AS a, NULL AS b UNION ALL SELECT 1, 2 UNION ALL SELECT 1, 2 UNION ALL SELECT NULL, NULL) AS t;
```

```text
+---------------+----------+
| distinct_rows | all_rows |
+---------------+----------+
|             1 |        4 |
+---------------+----------+
```

PostgreSQL counted `(1, NULL)`, `(1, 2)` and `(NULL, NULL)`; MySQL skipped both rows containing a NULL.

A tempting SQLite workaround is concatenation, `count(DISTINCT a || '|' || b)`. It works only if the separator can never occur in the data, and the whole expression becomes NULL (not counted) if either column is NULL. A distinct count per group with the subquery approach:

SQLite 3.55:

```sql
SELECT customer_id, count(*) AS distinct_products
FROM (SELECT DISTINCT o.customer_id, oi.product_id
      FROM orders o JOIN order_items oi ON oi.order_id = o.order_id)
GROUP BY customer_id
ORDER BY distinct_products DESC, customer_id
LIMIT 3;
```

```text
╭─────────────┬───────────────────╮
│ customer_id │ distinct_products │
╞═════════════╪═══════════════════╡
│           2 │                 6 │
│           1 │                 5 │
│           4 │                 4 │
╰─────────────┴───────────────────╯
```

On very large tables an exact distinct count is expensive (it must remember every distinct value). Approximate algorithms such as HyperLogLog trade a small error for constant memory: `APPROX_COUNT_DISTINCT` in SQL Server and Oracle, and extensions such as `postgresql-hll` for PostgreSQL.

---

## 14. Joins and aggregation: avoiding double counting

A join multiplies rows: each order appears once per order line, each product once per sale. If you then aggregate a column that belongs to the "one" side, every value is counted as many times as it has matches on the "many" side. This "fan-out" or "chasm trap" is the most common source of silently wrong totals in SQL reports.

### 14.1 The symptom

Stock on hand and units sold per category. `stock` belongs to `products`, `quantity` to `order_items`:

```sql
SELECT c.name                 AS category,
       sum(p.stock)           AS stock_on_hand,
       sum(oi.quantity)       AS units_sold
FROM categories c
JOIN products p          ON p.category_id = c.category_id
LEFT JOIN order_items oi ON oi.product_id = p.product_id
GROUP BY c.name
ORDER BY c.name;
```

```text
  category   | stock_on_hand | units_sold 
-------------+---------------+------------
 Accessories |           640 |          9
 Audio       |           155 |          6
 Books       |           410 |         10
 Home        |           100 |          3
 Kitchen     |            90 |          6
 Laptops     |            46 |          6
(6 rows)
```

The stock is wrong. Compare with the real figures:

```sql
SELECT c.name AS category, sum(p.stock) AS stock_on_hand
FROM categories c JOIN products p ON p.category_id = c.category_id
GROUP BY c.name
ORDER BY c.name;
```

```text
  category   | stock_on_hand 
-------------+---------------
 Accessories |           290
 Audio       |            65
 Books       |           165
 Home        |            50
 Kitchen     |            60
 Laptops     |            17
(6 rows)
```

Each product's stock was added once per order line of that product (the UltraBook's 12 units three times, because it was ordered three times). `units_sold` is right, because `quantity` lives at the grain of the join result.

### 14.2 Fix 1: aggregate before joining

Bring every source to the grain of the report (one row per product here) before joining:

```sql
SELECT c.name                       AS category,
       sum(p.stock)                 AS stock_on_hand,
       coalesce(sum(s.units), 0)    AS units_sold
FROM categories c
JOIN products p ON p.category_id = c.category_id
LEFT JOIN (SELECT product_id, sum(quantity) AS units
           FROM order_items
           GROUP BY product_id) AS s
       ON s.product_id = p.product_id
GROUP BY c.name
ORDER BY c.name;
```

```text
  category   | stock_on_hand | units_sold 
-------------+---------------+------------
 Accessories |           290 |          9
 Audio       |            65 |          6
 Books       |           165 |         10
 Home        |            50 |          3
 Kitchen     |            60 |          6
 Laptops     |            17 |          6
(6 rows)
```

The derived table returns at most one row per product, so the join cannot multiply products any more. This is also usually faster: the aggregation shrinks the data before the join. A `LATERAL` subquery or a correlated scalar subquery in the `SELECT` list are equivalent ways to say the same thing (see [guide 03](03-joins-set-operations-and-subqueries.md)).

### 14.3 Two independent child tables

The trap is worse when a parent has two independent one-to-many children. Let us add a `refunds` table to `g04` (it is not part of the shared shop schema):

```sql
DROP TABLE IF EXISTS refunds;
CREATE TABLE refunds (
    refund_id  integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id   integer NOT NULL REFERENCES orders (order_id),
    amount     numeric(10,2) NOT NULL
);
INSERT INTO refunds (order_id, amount) VALUES (7, 29.90), (7, 20.00), (3, 45.50);
```

```text
DROP TABLE
CREATE TABLE
INSERT 0 3
```

Order 7 has three lines and two refunds; joining both children to the order yields 3 x 2 = 6 rows, so each line is counted twice and each refund three times:

```sql
SELECT o.order_id,
       sum(oi.quantity * oi.unit_price) AS gross,
       sum(r.amount)                    AS refunded,
       count(*)                         AS joined_rows
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
LEFT JOIN refunds r ON r.order_id = o.order_id
WHERE o.order_id IN (3, 7)
GROUP BY o.order_id
ORDER BY o.order_id;
```

```text
 order_id |  gross  | refunded | joined_rows 
----------+---------+----------+-------------
        3 |  180.00 |    91.00 |           2
        7 | 3095.60 |   149.70 |           6
(2 rows)
```

Aggregate each child separately, then join the results on the parent key:

```sql
-- file: order-gross-and-refunds.sql
SELECT o.order_id,
       li.gross,
       coalesce(rf.refunded, 0)            AS refunded,
       li.gross - coalesce(rf.refunded, 0) AS net
FROM orders o
JOIN      (SELECT order_id, sum(quantity * unit_price) AS gross
           FROM order_items GROUP BY order_id) AS li ON li.order_id = o.order_id
LEFT JOIN (SELECT order_id, sum(amount) AS refunded
           FROM refunds GROUP BY order_id)     AS rf ON rf.order_id = o.order_id
WHERE o.order_id IN (3, 7)
ORDER BY o.order_id;
```

```text
 order_id |  gross  | refunded |   net   
----------+---------+----------+---------
        3 |  180.00 |    45.50 |  134.50
        7 | 1547.80 |    49.90 | 1497.90
(2 rows)
```

Order 7's real gross is 1547.80 (1249 + 239 + 2 x 29.90) and the refunds total 49.90.

### 14.4 Fix 2 (narrow): count(DISTINCT) on the parent key

For counts, `count(DISTINCT parent_key)` is immune to fan-out, which is why the monthly revenue query in section 4 used `count(DISTINCT o.order_id)`. It does **not** fix sums: `sum(DISTINCT p.stock)` would drop two different products that happen to have the same stock (section 1.6). Use it only for counting entities.

```sql
SELECT c.name                       AS category,
       count(*)                     AS joined_rows,
       count(DISTINCT p.product_id) AS products,
       count(oi.order_id)           AS order_lines
FROM categories c
JOIN products p          ON p.category_id = c.category_id
LEFT JOIN order_items oi ON oi.product_id = p.product_id
GROUP BY c.name
ORDER BY c.name;
```

```text
  category   | joined_rows | products | order_lines 
-------------+-------------+----------+-------------
 Accessories |           7 |        3 |           7
 Audio       |           5 |        2 |           5
 Books       |           6 |        3 |           6
 Home        |           2 |        1 |           2
 Kitchen     |           5 |        3 |           5
 Laptops     |           6 |        3 |           6
(6 rows)
```

### 14.5 How to spot the problem

* Ask "what is the grain of each table, and what is the grain of the join result?" Any column summed from a table whose grain is coarser than the join's is suspect.
* Compare `count(*)` with `count(DISTINCT key)` of each joined table; if they differ, rows were multiplied.
* Check a total against a query on the source table alone (as in 14.1).
* Outer joins add a second trap: unmatched parents contribute one row of NULLs, so `count(*)` returns 1 instead of 0. Count a column from the optional side instead:

```sql
SELECT c.customer_id, c.name,
       count(*)          AS wrong_count,
       count(o.order_id) AS orders
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.customer_id
HAVING count(o.order_id) < 2
ORDER BY c.customer_id;
```

```text
 customer_id |    name     | wrong_count | orders 
-------------+-------------+-------------+--------
           8 | Hugo Silva  |           1 |      0
           9 | Ines García |           1 |      1
          10 | Jonas Berg  |           1 |      0
(3 rows)
```

---

## 15. Report recipes on the shop data

All of these exclude cancelled orders from revenue. In a real system, a view (see [guide 12](12-views-functions-procedures-and-triggers.md)) that defines "revenue line" once avoids repeating that rule.

### 15.1 Revenue per country

```sql
SELECT c.country,
       count(DISTINCT c.customer_id)     AS buying_customers,
       count(DISTINCT o.order_id)        AS orders,
       sum(oi.quantity * oi.unit_price)  AS revenue,
       round(sum(oi.quantity * oi.unit_price) / count(DISTINCT o.order_id), 2) AS avg_order_value
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.status <> 'cancelled'
GROUP BY c.country
ORDER BY revenue DESC;
```

```text
 country | buying_customers | orders | revenue | avg_order_value 
---------+------------------+--------+---------+-----------------
 FR      |                1 |      4 | 2936.89 |          734.22
 GB      |                1 |      2 | 2580.50 |         1290.25
 IT      |                2 |      4 | 2377.27 |          594.32
 CZ      |                1 |      2 |  924.00 |          462.00
 ES      |                1 |      1 |  444.00 |          444.00
 DE      |                1 |      2 |  264.97 |          132.49
 US      |                1 |      1 |   79.00 |           79.00
(7 rows)
```

### 15.2 Revenue per category, with share of total

The share needs the grand total next to each group. A scalar subquery works everywhere; the window-function version (`sum(sum(x)) OVER ()`) is in [guide 06](06-window-functions-and-ctes.md).

```sql
SELECT cat.name                                   AS category,
       sum(oi.quantity)                           AS units,
       sum(oi.quantity * oi.unit_price)           AS revenue,
       round(100 * sum(oi.quantity * oi.unit_price)
             / (SELECT sum(oi2.quantity * oi2.unit_price)
                FROM order_items oi2 JOIN orders o2 ON o2.order_id = oi2.order_id
                WHERE o2.status <> 'cancelled'), 1) AS pct_of_revenue
FROM order_items oi
JOIN orders o       ON o.order_id = oi.order_id
JOIN products p     ON p.product_id = oi.product_id
JOIN categories cat ON cat.category_id = p.category_id
WHERE o.status <> 'cancelled'
GROUP BY cat.name
ORDER BY revenue DESC;
```

```text
  category   | units | revenue | pct_of_revenue 
-------------+-------+---------+----------------
 Laptops     |     5 | 6695.00 |           69.7
 Kitchen     |     6 | 1006.00 |           10.5
 Audio       |     6 |  974.00 |           10.1
 Accessories |     9 |  493.20 |            5.1
 Books       |    10 |  368.43 |            3.8
 Home        |     2 |   70.00 |            0.7
(6 rows)
```

### 15.3 Top customers

Top three customers by revenue. `FETCH FIRST ... WITH TIES` (standard; PostgreSQL 13+, Oracle) includes any customer tied with the last one, which `LIMIT` would cut arbitrarily:

```sql
SELECT c.customer_id, c.name, c.country,
       count(DISTINCT o.order_id)       AS orders,
       sum(oi.quantity * oi.unit_price) AS revenue,
       max(o.ordered_at)::date          AS last_order
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.status <> 'cancelled'
GROUP BY c.customer_id
ORDER BY revenue DESC
FETCH FIRST 3 ROWS WITH TIES;
```

```text
 customer_id |     name     | country | orders | revenue | last_order 
-------------+--------------+---------+--------+---------+------------
           1 | Alice Martin | FR      |      4 | 2936.89 | 2026-11-20
           4 | David Smith  | GB      |      2 | 2580.50 | 2026-06-18
           2 | Bruno Rossi  | IT      |      3 | 1728.27 | 2026-09-09
(3 rows)
```

The same in MySQL (all selected customer columns are functionally dependent on the primary key, so `ONLY_FULL_GROUP_BY` accepts it):

MySQL 8.4:

```sql
SELECT c.customer_id, c.name, c.country,
       count(DISTINCT o.order_id)       AS orders,
       sum(oi.quantity * oi.unit_price) AS revenue,
       DATE(max(o.ordered_at))          AS last_order
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.status <> 'cancelled'
GROUP BY c.customer_id
ORDER BY revenue DESC
LIMIT 3;
```

```text
+-------------+--------------+---------+--------+---------+------------+
| customer_id | name         | country | orders | revenue | last_order |
+-------------+--------------+---------+--------+---------+------------+
|           1 | Alice Martin | FR      |      4 | 2936.89 | 2026-11-20 |
|           4 | David Smith  | GB      |      2 | 2580.50 | 2026-06-18 |
|           2 | Bruno Rossi  | IT      |      3 | 1728.27 | 2026-09-09 |
+-------------+--------------+---------+--------+---------+------------+
```

"Top N per group" (the best customer in each country) needs a window function or `DISTINCT ON`; see [guide 06](06-window-functions-and-ctes.md).

### 15.4 Best-selling products

```sql
SELECT p.sku, p.name,
       sum(oi.quantity)                 AS units,
       count(DISTINCT oi.order_id)      AS orders,
       sum(oi.quantity * oi.unit_price) AS revenue,
       round(avg(oi.unit_price), 2)     AS avg_selling_price,
       p.price                          AS list_price
FROM products p
JOIN order_items oi ON oi.product_id = p.product_id
JOIN orders o       ON o.order_id = oi.order_id
WHERE o.status <> 'cancelled'
GROUP BY p.product_id
ORDER BY units DESC, revenue DESC
LIMIT 5;
```

```text
   sku   |            name             | units | orders | revenue | avg_selling_price | list_price 
---------+-----------------------------+-------+--------+---------+-------------------+------------
 BOK-001 | Learning SQL                |     4 |      3 |  159.96 |             39.99 |      39.99
 LAP-001 | UltraBook 14                |     3 |      3 | 3847.00 |           1282.33 |    1299.00
 AUD-001 | Noise-Cancelling Headphones |     3 |      3 |  737.00 |            245.67 |     249.00
 ACC-002 | Mechanical Keyboard         |     3 |      3 |  267.00 |             89.00 |      89.00
 AUD-002 | Bluetooth Speaker           |     3 |      2 |  237.00 |             79.00 |      79.00
(5 rows)
```

`avg_selling_price` below `list_price` reveals discounts (the UltraBook sold once at 1249).

### 15.5 Customer lifecycle: first order, last order, repeat buyers

```sql
SELECT c.name,
       min(o.ordered_at)::date                           AS first_order,
       max(o.ordered_at)::date                           AS last_order,
       count(o.order_id)                                 AS orders,
       max(o.ordered_at)::date - min(o.ordered_at)::date AS days_active,
       count(o.order_id) > 1                             AS repeat_buyer
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id AND o.status <> 'cancelled'
GROUP BY c.customer_id
ORDER BY orders DESC, c.name;
```

```text
      name      | first_order | last_order | orders | days_active | repeat_buyer 
----------------+-------------+------------+--------+-------------+--------------
 Alice Martin   | 2026-01-05  | 2026-11-20 |      4 |         319 | t
 Bruno Rossi    | 2026-01-17  | 2026-09-09 |      3 |         235 | t
 David Smith    | 2026-03-01  | 2026-06-18 |      2 |         109 | t
 Eva Novak      | 2026-03-22  | 2026-10-12 |      2 |         204 | t
 Frank Müller   | 2026-04-28  | 2026-08-21 |      2 |         115 | t
 Chiara Bianchi | 2026-07-07  | 2026-07-07 |      1 |           0 | f
 Grace Lee      | 2026-05-15  | 2026-05-15 |      1 |           0 | f
 Ines García    | 2026-08-03  | 2026-08-03 |      1 |           0 | f
 Hugo Silva     | (null)      | (null)     |      0 |      (null) | f
 Jonas Berg     | (null)      | (null)     |      0 |      (null) | f
(10 rows)
```

Note that the status test is in the `ON` clause, not in `WHERE`: in `WHERE` it would discard the NULL-extended rows of customers without orders and turn the outer join back into an inner join.

Share of repeat buyers among customers who bought anything, using a two-level aggregation:

```sql
SELECT count(*)                                   AS buyers,
       count(*) FILTER (WHERE n > 1)              AS repeat_buyers,
       round(100.0 * count(*) FILTER (WHERE n > 1) / count(*), 1) AS repeat_pct,
       round(avg(n), 2)                           AS avg_orders_per_buyer
FROM (SELECT customer_id, count(*) AS n
      FROM orders
      WHERE status <> 'cancelled'
      GROUP BY customer_id) AS per_customer;
```

```text
 buyers | repeat_buyers | repeat_pct | avg_orders_per_buyer 
--------+---------------+------------+----------------------
      8 |             5 |       62.5 |                 2.00
(1 row)
```

### 15.6 Order size distribution (a histogram)

Group by a computed per-order value, so aggregate twice: first per order, then per bucket.

```sql
SELECT CASE WHEN total < 100  THEN '1: < 100'
            WHEN total < 500  THEN '2: 100-499'
            WHEN total < 1500 THEN '3: 500-1499'
            ELSE                   '4: 1500+' END AS order_size,
       count(*)                                    AS orders,
       sum(total)                                  AS revenue,
       repeat('#', count(*)::int)                  AS bar
FROM (SELECT order_id, sum(quantity * unit_price) AS total
      FROM order_items GROUP BY order_id) AS t
GROUP BY order_size
ORDER BY order_size;
```

```text
 order_size  | orders | revenue |   bar   
-------------+--------+---------+---------
 1: < 100    |      4 |  199.49 | ####
 2: 100-499  |      7 | 1723.44 | #######
 3: 500-1499 |      4 | 3882.90 | ####
 4: 1500+    |      3 | 6034.80 | ###
(4 rows)
```

### 15.7 Headcount and payroll per department, with a total line

```sql
SELECT coalesce(department, 'TOTAL')          AS department,
       count(*)                               AS headcount,
       sum(salary)                            AS payroll,
       round(avg(salary))                     AS avg_salary,
       min(hired_on)                          AS first_hire
FROM employees
GROUP BY ROLLUP (department)
ORDER BY GROUPING(department), payroll DESC;
```

```text
 department  | headcount |  payroll   | avg_salary | first_hire 
-------------+-----------+------------+------------+------------
 Engineering |         5 |  460000.00 |      92000 | 2019-06-15
 Sales       |         3 |  234000.00 |      78000 | 2019-09-01
 Support     |         3 |  174000.00 |      58000 | 2020-11-30
 Management  |         1 |  150000.00 |     150000 | 2018-03-01
 TOTAL       |        12 | 1018000.00 |      84833 | 2018-03-01
(5 rows)
```

`coalesce` is safe for the label here only because `department` is `NOT NULL`; otherwise use `GROUPING()` as in 12.4.

---

## 16. Aggregates, window functions and user-defined aggregates

### 16.1 The same aggregate, without collapsing rows

Every ordinary aggregate can also be used as a window function by adding `OVER (...)`. The rows are then not collapsed: each row keeps its identity and gets the aggregate of its window. Compare:

```sql
SELECT department, round(avg(salary)) AS dept_avg
FROM employees
WHERE department IN ('Sales', 'Support')
GROUP BY department
ORDER BY department;
SELECT name, department, salary,
       round(avg(salary) OVER (PARTITION BY department)) AS dept_avg,
       salary - round(avg(salary) OVER (PARTITION BY department)) AS diff
FROM employees
WHERE department IN ('Sales', 'Support')
ORDER BY department, salary DESC;
```

```text
 department | dept_avg 
------------+----------
 Sales      |    78000
 Support    |    58000
(2 rows)

      name      | department |  salary   | dept_avg |   diff    
----------------+------------+-----------+----------+-----------
 Laura Ferri    | Sales      | 105000.00 |    78000 |  27000.00
 Anna Marino    | Sales      |  68000.00 |    78000 | -10000.00
 Matteo Galli   | Sales      |  61000.00 |    78000 | -17000.00
 Elena Bruno    | Support    |  70000.00 |    58000 |  12000.00
 Davide Moretti | Support    |  52000.00 |    58000 |  -6000.00
 Sara Lombardi  | Support    |  52000.00 |    58000 |  -6000.00
(6 rows)
```

Use `GROUP BY` when you want one row per group; use a window when you want the detail rows annotated with group figures (share of total, running totals, rank within group, difference from the average). Window functions are evaluated after `GROUP BY` and `HAVING`, so a query can do both, and `sum(sum(x)) OVER ()` (a window over an aggregate) is a common idiom. All of this is covered in [Window functions and CTEs](06-window-functions-and-ctes.md).

### 16.2 User-defined aggregates (teaser)

When no built-in aggregate fits, PostgreSQL lets you define one from a state transition function, an optional final function and an initial state. A product-of-values aggregate in two lines, built on the existing `numeric_mul` function:

```sql
DROP AGGREGATE IF EXISTS product_of(numeric);
CREATE AGGREGATE product_of(numeric) (sfunc = numeric_mul, stype = numeric, initcond = '1');
SELECT product_of(x) AS product, round(exp(sum(ln(x))), 6) AS via_logs
FROM (VALUES (1.5), (2), (4)) AS t(x);
```

```text
DROP AGGREGATE
CREATE AGGREGATE
 product | via_logs  
---------+-----------
    12.0 | 12.000000
(1 row)
```

User-defined aggregates automatically work with `GROUP BY`, `FILTER`, `DISTINCT`, `ORDER BY` inside the call and `OVER`; adding a combine function makes them parallel-safe, and a moving-aggregate implementation makes sliding windows efficient. MariaDB has `CREATE AGGREGATE FUNCTION` for stored aggregates; MySQL needs a loadable function written in C++; SQLite registers aggregates through its C API (or the Python `sqlite3` module's `create_aggregate`). The details, including the parallel and moving-aggregate support functions, are in [Views, functions, procedures and triggers](12-views-functions-procedures-and-triggers.md).

The `exp(sum(ln(x)))` trick in the second column is the classic way to multiply values without a custom aggregate; it only works for positive inputs and introduces floating-point rounding.

---

## 17. Performance: how aggregation is executed

### 17.1 Hash aggregate versus sorted (group) aggregate

Engines implement `GROUP BY` in two basic ways:

| Strategy | How it works | Good when | Costs |
|---|---|---|---|
| Hash aggregate | Reads input once; keeps one hash-table entry (the running aggregate state) per group | Input unsorted, groups fit in memory | Memory proportional to the number of groups; output unordered |
| Sorted (group) aggregate | Sorts input by the grouping key (or reads it already sorted from an index), then aggregates each run of equal keys | Input already ordered (index), output needs that order anyway, or too many groups for memory | The sort, unless an index provides order; streaming, low memory after the sort |

PostgreSQL shows these as `HashAggregate` and `GroupAggregate` (plus `MixedAggregate` for grouping sets, and `Partial`/`Finalize` pairs for parallel aggregation). A test table with a million rows in `g04` (not part of the shop schema):

```sql
DROP TABLE IF EXISTS sales_big;
CREATE TABLE sales_big AS
SELECT g                                                  AS id,
       g % 1000                                           AS customer_id,
       g % 50                                             AS product_id,
       timestamptz '2026-01-01' + (g % 365) * interval '1 day' AS sold_at,
       ((g::bigint * 7919) % 10000) / 100.0               AS amount
FROM generate_series(1, 1000000) AS g;
CREATE INDEX ON sales_big (customer_id);
VACUUM ANALYZE sales_big;
```

Fifty groups, unsorted input: a hash aggregate with a tiny hash table (parallelism is disabled to keep the plans short; row counts are exact, memory figures may vary slightly between runs):

```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF, BUFFERS OFF)
SELECT product_id, sum(amount) FROM sales_big GROUP BY product_id;
```

```text
SET
                          QUERY PLAN                          
--------------------------------------------------------------
 HashAggregate (actual rows=50.00 loops=1)
   Group Key: product_id
   Batches: 1  Memory Usage: 40kB
   ->  Seq Scan on sales_big (actual rows=1000000.00 loops=1)
(4 rows)
```

When only the first few groups in key order are needed and an index provides that order, a sorted aggregate over an index-only scan can stop early; it read about 3,000 index entries instead of a million rows:

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF, BUFFERS OFF)
SELECT customer_id, count(*) FROM sales_big GROUP BY customer_id ORDER BY customer_id LIMIT 3;
```

```text
                                               QUERY PLAN                                               
--------------------------------------------------------------------------------------------------------
 Limit (actual rows=3.00 loops=1)
   ->  GroupAggregate (actual rows=3.00 loops=1)
         Group Key: customer_id
         ->  Index Only Scan using sales_big_customer_id_idx on sales_big (actual rows=3001.00 loops=1)
               Heap Fetches: 0
               Index Searches: 1
(6 rows)
```

### 17.2 Memory: work_mem and spilling

A hash aggregate's table must fit in `work_mem` (multiplied by `hash_mem_multiplier`, default 2). If the planner expects too many groups it chooses sort-based aggregation; if it underestimates, the hash aggregate spills partitions to disk (since PostgreSQL 13) and reports several `Batches`. 200,000 groups with a deliberately small `work_mem`:

```sql
SET max_parallel_workers_per_gather = 0;
SET work_mem = '256kB';
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF, BUFFERS OFF)
SELECT id % 200000 AS k, sum(amount) FROM sales_big GROUP BY 1;
SET enable_sort = off;
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF, BUFFERS OFF)
SELECT id % 200000 AS k, sum(amount) FROM sales_big GROUP BY 1;
```

```text
SET
SET
                             QUERY PLAN                             
--------------------------------------------------------------------
 GroupAggregate (actual rows=200000.00 loops=1)
   Group Key: ((id % 200000))
   ->  Sort (actual rows=1000000.00 loops=1)
         Sort Key: ((id % 200000))
         Sort Method: external merge  Disk: 20560kB
         ->  Seq Scan on sales_big (actual rows=1000000.00 loops=1)
(6 rows)

SET
                          QUERY PLAN                          
--------------------------------------------------------------
 HashAggregate (actual rows=200000.00 loops=1)
   Group Key: (id % 200000)
   Batches: 273  Memory Usage: 521kB  Disk Usage: 32016kB
   ->  Seq Scan on sales_big (actual rows=1000000.00 loops=1)
(4 rows)
```

The first plan sorted on disk ("external merge"); the second, with sorting discouraged, used a hash aggregate that spilled its partitions to disk in many batches. Both work, but both write temporary files. Raising `work_mem` for a reporting session (`SET work_mem = '256MB'`) keeps such aggregations in memory; size it carefully, because every hash or sort node of every concurrent query may use that much.

### 17.3 Parallel and partial aggregation

PostgreSQL can split an aggregation across worker processes: each worker computes a partial aggregate over its share of the table, and a `Finalize` step combines the partial states. This works for every built-in aggregate that has a combine function (`count`, `sum`, `avg`, `min`, `max`, the statistical aggregates, `string_agg`, `array_agg`), but not for `DISTINCT` or `ORDER BY` inside the aggregate call, nor for ordered-set aggregates:

```sql
EXPLAIN (COSTS OFF)
SELECT product_id, sum(amount) FROM sales_big GROUP BY product_id;
EXPLAIN (COSTS OFF)
SELECT product_id, count(DISTINCT customer_id) FROM sales_big GROUP BY product_id;
```

```text
                       QUERY PLAN                       
--------------------------------------------------------
 Finalize GroupAggregate
   Group Key: product_id
   ->  Gather Merge
         Workers Planned: 2
         ->  Sort
               Sort Key: product_id
               ->  Partial HashAggregate
                     Group Key: product_id
                     ->  Parallel Seq Scan on sales_big
(9 rows)

                QUERY PLAN                 
-------------------------------------------
 GroupAggregate
   Group Key: product_id
   ->  Sort
         Sort Key: product_id, customer_id
         ->  Seq Scan on sales_big
(5 rows)
```

### 17.4 count(DISTINCT) and other expensive aggregates

`count(DISTINCT x)` (and any aggregate with `DISTINCT` or `ORDER BY` inside the call) sorts its input per group in PostgreSQL, as the second plan above shows: no hash aggregate, no parallelism. On large data it is often faster to deduplicate first with a `GROUP BY`, which can use hashing and parallel workers, and count afterwards:

```sql
SELECT product_id, count(*) AS distinct_customers
FROM (SELECT product_id, customer_id FROM sales_big GROUP BY product_id, customer_id) AS d
GROUP BY product_id
ORDER BY product_id
LIMIT 3;
```

```text
 product_id | distinct_customers 
------------+--------------------
          0 |                 20
          1 |                 20
          2 |                 20
(3 rows)
```

Measure both forms on your data with `EXPLAIN ANALYZE`; the planner improves in this area with almost every release.

### 17.5 count(*) on a whole table

`SELECT count(*) FROM big_table` must visit every row (or every index entry) in PostgreSQL and InnoDB, because under MVCC different transactions can see different row counts; there is no stored counter to read. An index-only scan over the smallest index helps; a cheap approximation is the planner statistic:

```sql
SELECT reltuples::bigint AS estimated_rows FROM pg_class WHERE relname = 'sales_big';
SELECT count(*) AS exact_rows FROM sales_big;
```

```text
 estimated_rows 
----------------
        1000000
(1 row)

 exact_rows 
------------
    1000000
(1 row)
```

`reltuples` is updated by `VACUUM`, `ANALYZE` and `CREATE INDEX`, so it can lag behind. If an exact, fast count is a hard requirement, maintain a counter table with triggers ([guide 12](12-views-functions-procedures-and-triggers.md)) or a materialized summary.

### 17.6 MySQL and MariaDB

MySQL implements `GROUP BY` with an internal temporary table (the hash-like approach), with an ordered index scan when an index matches the grouping columns, or with a "loose index scan" that jumps from one group to the next in an index when only `MIN`/`MAX` of an indexed column is needed:

MySQL 8.4:

```sql
EXPLAIN FORMAT=TREE SELECT status, count(*) FROM orders GROUP BY status\G
EXPLAIN FORMAT=TREE SELECT customer_id, count(*) FROM orders GROUP BY customer_id\G
EXPLAIN SELECT customer_id, max(order_id) FROM orders GROUP BY customer_id;
```

```text
*************************** 1. row ***************************
EXPLAIN: -> Table scan on <temporary>
    -> Aggregate using temporary table
        -> Table scan on orders  (cost=2.05 rows=18)

*************************** 1. row ***************************
EXPLAIN: -> Group aggregate: count(0)  (cost=3.85 rows=8)
    -> Covering index scan on orders using customer_id  (cost=2.05 rows=18)

+----+-------------+--------+------------+-------+---------------+-------------+---------+------+------+----------+--------------------------+
| id | select_type | table  | partitions | type  | possible_keys | key         | key_len | ref  | rows | filtered | Extra                    |
+----+-------------+--------+------------+-------+---------------+-------------+---------+------+------+----------+--------------------------+
|  1 | SIMPLE      | orders | NULL       | range | customer_id   | customer_id | 4       | NULL |    9 |   100.00 | Using index for group-by |
+----+-------------+--------+------------+-------+---------------+-------------+---------+------+------+----------+--------------------------+
```

`status` has no index, so MySQL aggregates through a temporary table; `customer_id` has one, so it streams groups from a covering index scan; and for `max(order_id)` (the primary key is stored in every InnoDB secondary index) it uses the loose index scan, `Using index for group-by`. Index design for these cases is covered in [guide 10](10-indexes-query-planning-and-performance.md).

### 17.7 General advice

* Filter in `WHERE`, not in `HAVING`, and as early as possible; aggregate fewer rows.
* Aggregate before joining when the join would multiply rows (section 14); it is both correct and smaller.
* Group by narrow keys (an integer id) and fetch descriptive columns afterwards or via functional dependency, rather than grouping by long text columns.
* An index whose leading columns match the `GROUP BY` lets the engine stream groups in order, which matters most with `ORDER BY ... LIMIT`.
* For dashboards that aggregate the same large history repeatedly, precompute: materialized views or summary tables maintained incrementally (see [guide 12](12-views-functions-procedures-and-triggers.md) and [guide 10](10-indexes-query-planning-and-performance.md)).

---

## Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| `count(col)` used where `count(*)` was meant (or vice versa) | Counts silently exclude rows where `col` is NULL | `count(*)` counts rows; `count(col)` counts non-NULL values; pick deliberately |
| `count(*)` after a `LEFT JOIN` | Parents with no children show 1 instead of 0 | Count a column from the optional side: `count(child.id)` |
| Expecting `sum()` of no rows to be 0 | NULL totals, NULL propagating through arithmetic | `coalesce(sum(x), 0)`; SQLite `total(x)` |
| `avg()` over a column with NULLs that mean zero | Average too high (NULL rows not in the denominator) | `avg(coalesce(x, 0))` |
| `avg(CASE WHEN c THEN x ELSE 0 END)` | Conditional average too low | Leave out `ELSE` (NULL), or use `FILTER` |
| Summing a parent column after joining a child table (fan-out) | Totals multiplied by the number of child rows | Aggregate each child to the parent's grain first, then join (section 14) |
| `sum(DISTINCT x)` to "undo" join duplicates | Legitimately equal values dropped | Pre-aggregate instead; reserve `DISTINCT` for `count(DISTINCT key)` |
| Non-aggregated column not in `GROUP BY` | PostgreSQL/MySQL error; MariaDB/SQLite return a value from an arbitrary row | Group by the primary key, add the column to `GROUP BY`, or use `min`/`max`/`any_value` |
| Relying on SQLite bare columns or MariaDB permissive mode | Results change with data or plan; not portable | Use `DISTINCT ON`, window functions, or a join to the aggregated result |
| Row filter in `HAVING` instead of `WHERE` | Slower; intent unclear; impossible for ungrouped columns | Non-aggregate conditions go in `WHERE` |
| Output alias in `HAVING` on PostgreSQL | `column "n" does not exist`, or an odd operator error if the alias is a table name | Repeat the aggregate expression |
| `GROUP BY` without `ORDER BY` | Output order changes between runs and versions | Always add `ORDER BY` |
| Grouping by a formatted date string like `'%m/%Y'` | Months sort wrongly, years mixed | Group by `date_trunc` or a big-endian format (`YYYY-MM`) |
| `date_trunc` on `timestamptz` without thinking about time zones | Orders near midnight land in the wrong day/month | Set the session time zone or pass the zone: `date_trunc('month', ts, 'Europe/Rome')` |
| Missing periods in a time series | Gaps in charts, wrong moving averages | Generate the calendar (`generate_series`) and `LEFT JOIN` the facts |
| Integer cast for bucketing (`(x / 25000)::int`) | Values rounded into the next bucket | Use `floor()` or `width_bucket()` |
| Integer division in ratios (`100 * a / b`) | Percentages truncated to 0 | `100.0 * a / nullif(b, 0)` |
| `stddev()` / `variance()` ported between engines | Different numbers (sample in PostgreSQL, population in MySQL/MariaDB) | Spell out `stddev_samp` / `stddev_pop` |
| `string_agg` / `GROUP_CONCAT` / `json_agg` without `ORDER BY` | List order changes between runs | Put `ORDER BY` inside the aggregate call |
| MySQL `GROUP_CONCAT` on long lists | Silently truncated at 1024 bytes, warning 1260 | `SET SESSION group_concat_max_len = ...` |
| MySQL `JSON_ARRAYAGG` order | No `ORDER BY` support; element order unspecified | Order in the client, or use MariaDB/PostgreSQL syntax |
| `jsonb_object_agg` with duplicate keys | Earlier values silently overwritten | Aggregate at the key's grain first; or `JSON_OBJECTAGG(... WITH UNIQUE KEYS)` |
| `mode()` with ties | Returns the smallest tied value without warning | Count explicitly and inspect ties |
| `percentile_cont` on `numeric` | Binary noise such as `42.495000000000005` | It computes in `double precision`; `round(...::numeric, n)` |
| Real NULLs mixed with `ROLLUP` subtotal NULLs | Two identical-looking rows | `GROUPING(col)` to tell them apart |
| `count(DISTINCT a, b)` ported between engines | Different counts when columns contain NULL | Know the rule (MySQL skips NULL rows, PostgreSQL row values count) or use `SELECT DISTINCT` in a subquery |
| `count(DISTINCT x)` on very large tables in PostgreSQL | Slow, single-threaded sort | Deduplicate with `GROUP BY` in a subquery, then count; or approximate |
| Hash aggregate exceeding `work_mem` | Disk spills (`Batches: N`, temp files) | Raise `work_mem` for that session or reduce the number of groups |

---

## Cheat sheet

```sql
-- Core aggregates (NULLs skipped; empty input -> count 0, others NULL)
count(*)  count(col)  count(DISTINCT col)  sum(x)  avg(x)  min(x)  max(x)
coalesce(sum(x), 0)                 -- zero instead of NULL
any_value(col)                      -- PG 16+, MySQL; SQL:2023

-- Grouping and filtering
SELECT k, count(*) FROM t WHERE <row filter> GROUP BY k HAVING count(*) > 1 ORDER BY k;
GROUP BY pk                         -- other columns of that table allowed (functional dependency)
GROUP BY 1, 2  /  GROUP BY alias    -- PG, MySQL, MariaDB, SQLite

-- Conditional aggregation
count(*) FILTER (WHERE c)           -- PG, SQLite
sum(x)   FILTER (WHERE c)
count(CASE WHEN c THEN 1 END)       -- everywhere
sum(CASE WHEN c THEN x END)         -- everywhere
sum(c)  avg(c)                      -- MySQL/MariaDB/SQLite: c is 0/1
sum(c::int)                         -- PostgreSQL

-- Time and buckets
date_trunc('month', ts)                       -- PG
DATE_FORMAT(ts, '%Y-%m')                      -- MySQL/MariaDB
strftime('%Y-%m', ts)                         -- SQLite
DATETRUNC(month, ts) / TRUNC(ts, 'MM')        -- SQL Server / Oracle
width_bucket(x, lo, hi, n)  width_bucket(x, ARRAY[...])   -- PG
floor(x / w) * w

-- Lists and documents
string_agg(x, ', ' ORDER BY y)                      -- PG, SQLite 3.44+
GROUP_CONCAT(x ORDER BY y SEPARATOR ', ')           -- MySQL/MariaDB (+ LIMIT n in MariaDB)
group_concat(x, ', ' ORDER BY y)                    -- SQLite
STRING_AGG(x, ', ') WITHIN GROUP (ORDER BY y)       -- SQL Server
LISTAGG(x, ', ') WITHIN GROUP (ORDER BY y)          -- Oracle, standard
array_agg(x ORDER BY y) FILTER (WHERE x IS NOT NULL)
json_agg(x ORDER BY y)  jsonb_agg(row)  jsonb_object_agg(k, v)
JSON_ARRAYAGG(x [ORDER BY y] [NULL ON NULL])  JSON_OBJECTAGG(k VALUE v [WITH UNIQUE KEYS])   -- PG SQL/JSON
JSON_ARRAYAGG(x)  JSON_OBJECTAGG(k, v)              -- MySQL (no ORDER BY), MariaDB
json_group_array(x ORDER BY y)  json_group_object(k, v)   -- SQLite

-- Boolean / bitwise
bool_and(c)  bool_or(c)  every(c)                   -- PG
min(c)  max(c)                                      -- MySQL/MariaDB/SQLite equivalents
bit_and(x)  bit_or(x)  bit_xor(x)

-- Statistics (PG; MySQL/MariaDB only stddev/variance)
stddev_samp  stddev_pop  var_samp  var_pop          -- stddev(): sample in PG, population in MySQL
corr(y, x)  covar_samp(y, x)  regr_slope(y, x)  regr_intercept(y, x)  regr_r2(y, x)  regr_count(y, x)

-- Ordered-set and hypothetical-set (PG, Oracle)
percentile_cont(0.5) WITHIN GROUP (ORDER BY x)
percentile_disc(ARRAY[0.25, 0.5, 0.75]) WITHIN GROUP (ORDER BY x)
mode() WITHIN GROUP (ORDER BY x)
rank(v) / dense_rank(v) / percent_rank(v) / cume_dist(v) WITHIN GROUP (ORDER BY x)
median(x)  percentile(x, 90)  percentile_cont(x, 0.9)   -- SQLite (percentile build)
MEDIAN(x) OVER (PARTITION BY g)                         -- MariaDB (window only)

-- Multi-level totals
GROUP BY GROUPING SETS ((a, b), (a), ())
GROUP BY ROLLUP (a, b)            -- (a,b), (a), ()
GROUP BY CUBE (a, b)              -- (a,b), (a), (b), ()
GROUP BY a, ROLLUP (b, c)         -- cross product
GROUP BY DISTINCT ROLLUP (a), ROLLUP (a)   -- PG 14+: drop duplicate sets
GROUPING(a)  GROUPING(a, b)       -- 1 = rolled up; bit mask for several args
GROUP BY a, b WITH ROLLUP         -- MySQL/MariaDB

-- Distinct combinations
count(DISTINCT (a, b))            -- PG
count(DISTINCT a, b)              -- MySQL/MariaDB
SELECT count(*) FROM (SELECT DISTINCT a, b FROM t) d   -- everywhere

-- Fan-out-safe pattern
SELECT p.k, p.attr, c1.total, c2.total
FROM parent p
LEFT JOIN (SELECT k, sum(x) AS total FROM child1 GROUP BY k) c1 USING (k)
LEFT JOIN (SELECT k, sum(y) AS total FROM child2 GROUP BY k) c2 USING (k);

-- Plans
EXPLAIN (ANALYZE, BUFFERS OFF) ...     -- HashAggregate / GroupAggregate / MixedAggregate / Partial + Finalize
SET work_mem = '256MB';                -- per sort/hash node
```

---

## Official references

* PostgreSQL 19: [Aggregate functions](https://www.postgresql.org/docs/19/functions-aggregate.html)
* PostgreSQL 19: [Aggregate expressions (FILTER, ORDER BY, WITHIN GROUP)](https://www.postgresql.org/docs/19/sql-expressions.html#SYNTAX-AGGREGATES)
* PostgreSQL 19: [GROUP BY and HAVING](https://www.postgresql.org/docs/19/queries-table-expressions.html#QUERIES-GROUP)
* PostgreSQL 19: [GROUPING SETS, CUBE and ROLLUP](https://www.postgresql.org/docs/19/queries-table-expressions.html#QUERIES-GROUPING-SETS)
* PostgreSQL 19: [SELECT (GROUP BY clause)](https://www.postgresql.org/docs/19/sql-select.html#SQL-GROUPBY)
* PostgreSQL 19: [tablefunc (crosstab)](https://www.postgresql.org/docs/19/tablefunc.html)
* PostgreSQL 19: [CREATE AGGREGATE](https://www.postgresql.org/docs/19/sql-createaggregate.html) and [User-defined aggregates](https://www.postgresql.org/docs/19/xaggr.html)
* PostgreSQL 19: [Resource consumption: work_mem, hash_mem_multiplier](https://www.postgresql.org/docs/19/runtime-config-resource.html)
* PostgreSQL 19: [Mathematical functions (width_bucket)](https://www.postgresql.org/docs/19/functions-math.html) and [date_trunc](https://www.postgresql.org/docs/19/functions-datetime.html#FUNCTIONS-DATETIME-TRUNC)
* MySQL 8.4: [Aggregate function descriptions](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html)
* MySQL 8.4: [MySQL handling of GROUP BY (ONLY_FULL_GROUP_BY)](https://dev.mysql.com/doc/refman/8.4/en/group-by-handling.html)
* MySQL 8.4: [Detection of functional dependence](https://dev.mysql.com/doc/refman/8.4/en/group-by-functional-dependence.html)
* MySQL 8.4: [GROUP BY modifiers (WITH ROLLUP, GROUPING)](https://dev.mysql.com/doc/refman/8.4/en/group-by-modifiers.html)
* MySQL 8.4: [GROUP BY optimization (loose index scan)](https://dev.mysql.com/doc/refman/8.4/en/group-by-optimization.html)
* MySQL 8.4: [Miscellaneous functions (ANY_VALUE)](https://dev.mysql.com/doc/refman/8.4/en/miscellaneous-functions.html)
* MariaDB: [Aggregate functions](https://mariadb.com/kb/en/aggregate-functions/), [GROUP_CONCAT](https://mariadb.com/kb/en/group_concat/), [JSON_ARRAYAGG](https://mariadb.com/kb/en/json_arrayagg/), [SELECT WITH ROLLUP](https://mariadb.com/kb/en/select-with-rollup/), [PERCENTILE_CONT](https://mariadb.com/kb/en/percentile_cont/), [MEDIAN](https://mariadb.com/kb/en/median/), [CREATE AGGREGATE FUNCTION](https://mariadb.com/kb/en/create-aggregate-function/), [SQL_MODE](https://mariadb.com/kb/en/sql-mode/)
* SQLite: [Built-in aggregate functions](https://www.sqlite.org/lang_aggfunc.html), [SELECT (bare columns in aggregate queries)](https://www.sqlite.org/lang_select.html#bareagg), [Percentile extension](https://www.sqlite.org/percentile.html), [JSON functions (json_group_array)](https://www.sqlite.org/json1.html)
