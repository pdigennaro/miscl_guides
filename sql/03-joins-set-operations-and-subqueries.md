# Joins, Set Operations and Subqueries

This guide covers every way SQL has to combine rows from more than one source. It starts with joins: the
cartesian product that sits underneath all of them, inner and outer joins, the difference between `ON`,
`USING` and `NATURAL`, where a filter belongs in an outer join, self joins, multi-table joins, joins on
inequalities and ranges, semi-joins and anti-joins (and the `NOT IN` NULL trap), row fan-out, `LATERAL`,
and joins against `VALUES` lists and generated series. It then covers the set operators (`UNION`,
`INTERSECT`, `EXCEPT` and their `ALL` forms) and finishes with subqueries: scalar, row and table
subqueries, correlated and uncorrelated ones, the `IN` / `EXISTS` / `ANY` / `ALL` predicates, and how to
rewrite a correlated subquery as a join.

Neighbouring topics live in sibling guides: the shared schema is described in
[the sample database](00-sample-database.md); `SELECT`, `WHERE`, `ORDER BY` and three-valued logic basics in
[Fundamentals and SELECT](01-fundamentals-and-select.md); `GROUP BY` and aggregate functions in
[Aggregation and grouping](04-aggregation-and-grouping.md); common table expressions, recursive queries and
window functions in [Window functions and CTEs](06-window-functions-and-ctes.md); and reading execution plans
and indexing for joins in [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md).

> **Every example was run.** PostgreSQL 19.0 is the primary dialect; MySQL 8.4 (8.4.13), MariaDB 11.4
> (11.4.14) and SQLite 3.55.0 were used where they differ. Outputs are real, copied from the runs: psql's
> aligned format (NULL shown as `(null)`), `mysql --table` / `mariadb --table` output (NULL shown as `NULL`),
> and `sqlite3 -box` output (with `.nullvalue NULL`). An output that is not from PostgreSQL is labelled
> with its engine. SQL Server 2025 and Oracle 23ai snippets are marked `(not run)`.

## Table of Contents

1. [The mental model: a join is a filtered cartesian product](#1-the-mental-model-a-join-is-a-filtered-cartesian-product)
2. [CROSS JOIN](#2-cross-join)
3. [INNER JOIN: ON, USING and NATURAL](#3-inner-join-on-using-and-natural)
4. [Outer joins: LEFT, RIGHT, FULL](#4-outer-joins-left-right-full)
5. [Where a filter goes: ON vs WHERE in outer joins](#5-where-a-filter-goes-on-vs-where-in-outer-joins)
6. [Self joins](#6-self-joins)
7. [Multi-table joins](#7-multi-table-joins)
8. [Joins on inequalities and ranges](#8-joins-on-inequalities-and-ranges)
9. [Semi-joins and anti-joins](#9-semi-joins-and-anti-joins)
10. [Fan-out: duplicate row explosion](#10-fan-out-duplicate-row-explosion)
11. [LATERAL joins and CROSS APPLY](#11-lateral-joins-and-cross-apply)
12. [Joining to VALUES and generated series](#12-joining-to-values-and-generated-series)
13. [How the planner executes joins](#13-how-the-planner-executes-joins)
14. [Set operations: UNION, INTERSECT, EXCEPT](#14-set-operations-union-intersect-except)
15. [Subqueries: scalar, row and table](#15-subqueries-scalar-row-and-table)
16. [IN, EXISTS, ANY, SOME and ALL](#16-in-exists-any-some-and-all)
17. [Correlated subqueries and rewriting them as joins](#17-correlated-subqueries-and-rewriting-them-as-joins)
18. [A preview of CTEs](#18-a-preview-of-ctes)
19. [Common pitfalls](#common-pitfalls)
20. [Cheat sheet](#cheat-sheet)
21. [Official references](#official-references)

### Setup for this guide

Most examples use the shop tables unchanged. A few concepts need tiny tables of their own; create them once
(in PostgreSQL) so that every later example runs exactly as shown:

```sql
-- file: g03-setup.sql   (PostgreSQL; run against a copy of the shop database)
CREATE TABLE sizes  (size  text);
CREATE TABLE colors (color text);
INSERT INTO sizes  VALUES ('S'), ('M'), ('L');
INSERT INTO colors VALUES ('red'), ('black');

-- two tiny tables for join diagrams
CREATE TABLE a (id int, a_val text);
CREATE TABLE b (id int, b_val text);
INSERT INTO a VALUES (1, 'a1'), (2, 'a2'), (3, 'a3');
INSERT INTO b VALUES (2, 'b2'), (3, 'b3'), (3, 'b3bis'), (4, 'b4');

-- range lookup tables
CREATE TABLE price_bands (band text, min_price numeric, max_price numeric);
INSERT INTO price_bands VALUES
  ('budget', 0, 50), ('mid', 50, 300), ('premium', 300, 1000), ('luxury', 1000, NULL);
CREATE TABLE promotions (promo text, starts date, ends date);
INSERT INTO promotions VALUES
  ('Winter sale', '2026-01-01', '2026-01-31'),
  ('Spring',      '2026-03-15', '2026-04-15'),
  ('Summer',      '2026-06-01', '2026-08-31');

-- a second child table of customers, and an order-level fee, for the fan-out section
CREATE TABLE support_tickets (ticket_id int PRIMARY KEY,
                              customer_id int REFERENCES customers, subject text);
INSERT INTO support_tickets VALUES
  (1, 1, 'Late delivery'), (2, 1, 'Wrong colour'), (3, 2, 'Invoice copy'), (4, 5, 'Broken handle');
CREATE TABLE shipping (order_id int PRIMARY KEY, fee numeric(6,2));
INSERT INTO shipping SELECT order_id, 9.90 FROM orders;

-- two multisets for the set-operation section
CREATE TABLE bag1 (x int);
CREATE TABLE bag2 (x int);
INSERT INTO bag1 VALUES (1), (1), (1), (2), (3), (NULL), (NULL);
INSERT INTO bag2 VALUES (1), (1), (3), (4), (NULL);
```

Facts about the shop data worth remembering, because many results below hinge on them: there are 10
customers and 18 orders; customers 8 (Hugo Silva) and 10 (Jonas Berg) have never ordered; categories 1
(Electronics) and 2 (Computers) are parent categories with no products of their own; `employees.manager_id`
is NULL for the CEO, Sofia Conti.

---

## 1. The mental model: a join is a filtered cartesian product

Logically, every join in SQL is defined the same way:

1. Build the **cartesian product** of the two inputs: every row of the left side paired with every row of
   the right side.
2. Keep only the pairs for which the join condition is **true** (not false, not unknown).
3. For outer joins, add back the rows of the preserved side(s) that found no partner, padding the other
   side's columns with NULL.

The engine almost never executes it this way (section 13 shows what it really does), but the result must
be identical to what this recipe produces. Whenever a join result surprises you, run the recipe in your
head on a few rows.

Here is the recipe on the two tiny tables `a` (3 rows) and `b` (4 rows, `id` 3 appears twice):

```
   a                b
 id | a_val       id | b_val
----+------      ----+-------
  1 | a1           2 | b2
  2 | a2           3 | b3
  3 | a3           3 | b3bis
                   4 | b4
```

Step 1, the cartesian product: 3 x 4 = 12 rows.

```sql
SELECT * FROM a CROSS JOIN b ORDER BY a.id, b.id, b_val;
```

```text
 id | a_val | id | b_val 
----+-------+----+-------
  1 | a1    |  2 | b2
  1 | a1    |  3 | b3
  1 | a1    |  3 | b3bis
  1 | a1    |  4 | b4
  2 | a2    |  2 | b2
  2 | a2    |  3 | b3
  2 | a2    |  3 | b3bis
  2 | a2    |  4 | b4
  3 | a3    |  2 | b2
  3 | a3    |  3 | b3
  3 | a3    |  3 | b3bis
  3 | a3    |  4 | b4
(12 rows)
```

Step 2, keep the pairs where `a.id = b.id`. That is exactly the inner join:

```sql
SELECT * FROM a JOIN b ON a.id = b.id ORDER BY a.id, b_val;
```

```text
 id | a_val | id | b_val 
----+-------+----+-------
  2 | a2    |  2 | b2
  3 | a3    |  3 | b3
  3 | a3    |  3 | b3bis
(3 rows)
```

Two things already follow from the recipe:

- **A row can appear more than once.** `a3` matched two rows of `b`, so it appears twice. A join never
  "looks up one value"; it produces one output row per matching pair. Section 10 is about the trouble this
  causes.
- **A row can disappear.** `a1` has no partner, so an inner join drops it. Outer joins (section 4) exist to
  keep such rows.

In diagram form (matching pairs connected):

```
  a.id                 b.id
   1    (no match)
   2  ---------------  2  b2
   3  ---------------  3  b3
      \--------------  3  b3bis
        (no match)     4  b4
```

---

## 2. CROSS JOIN

`CROSS JOIN` is step 1 alone: every combination, no condition. The row count is the product of the input
counts.

```sql
SELECT count(*) FROM customers;
SELECT count(*) FROM orders;
SELECT count(*) FROM customers CROSS JOIN orders;
```

```text
 count 
-------
    10
(1 row)

 count 
-------
    18
(1 row)

 count 
-------
   180
(1 row)
```

It is useful when you genuinely want all combinations, such as generating product variants:

```sql
SELECT s.size, c.color FROM sizes AS s CROSS JOIN colors AS c ORDER BY c.color, s.size;
```

```text
 size | color 
------+-------
 L    | black
 M    | black
 S    | black
 L    | red
 M    | red
 S    | red
(6 rows)
```

The comma in the `FROM` clause is the old (SQL-89) spelling of a cross join and gives the same result:

```sql
SELECT s.size, c.color FROM sizes s, colors c ORDER BY c.color, s.size;
```

```text
 size | color 
------+-------
 L    | black
 M    | black
 S    | black
 L    | red
 M    | red
 S    | red
(6 rows)
```

Three facts about cross joins that matter in practice:

- **An empty side empties the result.** `n x 0 = 0`. A cross join against a subquery that happens to return
  no rows silently returns nothing, which is a classic source of "the report is blank":

  ```sql
  SELECT count(*) FROM sizes s CROSS JOIN (SELECT * FROM colors WHERE false) c;
  ```

  ```text
   count 
  -------
       0
  (1 row)
  ```

- **Accidental cross joins are the most common join bug.** With comma syntax it is easy to list a table in
  `FROM` and forget its condition in `WHERE`; the query still runs and returns `n x m` rows. Prefer the
  explicit `JOIN ... ON` syntax, where a missing condition is a syntax error in PostgreSQL:

  ```sql
  SELECT count(*) FROM customers c JOIN orders o;
  ```

  ```text
  ERROR:  syntax error at or near ";"
  LINE 1: SELECT count(*) FROM customers c JOIN orders o;
                                                        ^
  ```

- **MySQL, MariaDB and SQLite accept `JOIN` without `ON`** and treat it as a cross join, so the safety net
  is not there (SQLite 3.55 even accepts `FULL JOIN` without `ON` and returns all 180 rows):

  MySQL 8.4 (MariaDB 11.4 gives the same result):

  ```sql
  -- MySQL 8.4
  SELECT count(*) FROM customers c JOIN orders o;
  ```

  ```text
  +----------+
  | count(*) |
  +----------+
  |      180 |
  +----------+
  ```

  In MySQL, `JOIN`, `INNER JOIN` and `CROSS JOIN` are synonyms; the presence of `ON` decides what you get.

A cross join with a one-row table is harmless and often handy: it attaches constants or a computed value to
every row (`CROSS JOIN (SELECT avg(price) AS avg_price FROM products) s`). Section 15 shows this pattern.

---

## 3. INNER JOIN: ON, USING and NATURAL

`INNER JOIN` (the `INNER` keyword is optional) keeps the pairs that satisfy the condition. There are three
ways to state the condition.

### 3.1 ON: an arbitrary boolean expression

```sql
SELECT o.order_id, o.status, c.name
FROM orders AS o
INNER JOIN customers AS c ON c.customer_id = o.customer_id
WHERE o.order_id <= 5
ORDER BY o.order_id;
```

```text
 order_id |  status   |      name      
----------+-----------+----------------
        1 | delivered | Alice Martin
        2 | delivered | Bruno Rossi
        3 | delivered | Alice Martin
        4 | cancelled | Chiara Bianchi
        5 | delivered | David Smith
(5 rows)
```

`ON` accepts any expression: equalities, inequalities, function calls, `AND`/`OR`. For an inner join,
putting a condition in `ON` or in `WHERE` gives the same result, so the comma-plus-`WHERE` form is
equivalent:

```sql
SELECT o.order_id, c.name
FROM orders o, customers c
WHERE c.customer_id = o.customer_id AND o.order_id <= 3
ORDER BY o.order_id;
```

```text
 order_id |     name     
----------+--------------
        1 | Alice Martin
        2 | Bruno Rossi
        3 | Alice Martin
(3 rows)
```

The convention worth following: **join conditions in `ON`, row filters in `WHERE`**. It reads better, and it
becomes mandatory as soon as the join is an outer join (section 5).

Table aliases (`orders AS o`, or just `orders o`) are optional for distinct tables but required for self
joins, and they keep column references short and unambiguous. Once you alias a table, the original name is
no longer visible in that query:

```sql
SELECT orders.order_id FROM orders o LIMIT 1;
```

```text
ERROR:  invalid reference to FROM-clause entry for table "orders"
LINE 1: SELECT orders.order_id FROM orders o LIMIT 1;
               ^
HINT:  Perhaps you meant to reference the table alias "o".
```

### 3.2 USING: equality on same-named columns

When the join columns have the same name on both sides, `USING (col, ...)` is shorthand for
`ON left.col = right.col AND ...`:

```sql
SELECT order_id, customer_id, c.name
FROM orders JOIN customers c USING (customer_id)
WHERE order_id <= 3 ORDER BY order_id;
```

```text
 order_id | customer_id |     name     
----------+-------------+--------------
        1 |           1 | Alice Martin
        2 |           2 | Bruno Rossi
        3 |           1 | Alice Martin
(3 rows)
```

`USING` does more than save typing:

- The join column appears **once** in `SELECT *` output, and you can refer to it unqualified
  (`customer_id`, not `o.customer_id`), because the standard defines it as a single merged column. With
  `ON`, `SELECT *` returns both copies. Compare the column lists of these two (output abbreviated to the
  header row):

  ```sql
  SELECT * FROM orders JOIN customers USING (customer_id) WHERE order_id = 1;
  SELECT * FROM orders o JOIN customers c ON c.customer_id = o.customer_id WHERE order_id = 1;
  ```

  ```text
   customer_id | order_id |  status   |       ordered_at       |       shipped_at       |     name     |       email       | country | city  |       created_at       
   order_id | customer_id |  status   |       ordered_at       |       shipped_at       | customer_id |     name     |       email       | country | city  |       created_at       
  ```

  The merged column comes first in the `USING` version; the `ON` version has `customer_id` twice.

- In a `FULL JOIN`, the merged `USING` column is `COALESCE(left.col, right.col)`, so it is never NULL
  just because one side is missing (section 4 shows it).
- PostgreSQL (since 14) lets you name the merged join: `JOIN customers USING (customer_id) AS j` and then
  refer to `j.customer_id`.

`USING` requires the columns to be named identically. In the shop schema that holds for foreign keys
(`orders.customer_id` / `customers.customer_id`), which is one argument for naming key columns
`<entity>_id` everywhere rather than `id`.

### 3.3 NATURAL: equality on all same-named columns (and why it is dangerous)

`NATURAL JOIN` is `USING` with the column list filled in automatically: every column name the two tables
share. That sounds convenient and is a trap. `products` and `categories` share `category_id`, which is the
intended key, but they also both have a column called `name`:

```sql
SELECT p.name AS product, c.name AS category
FROM products p NATURAL JOIN categories c;
```

```text
 product | category 
---------+----------
(0 rows)
```

The join silently became `USING (category_id, name)`, which requires a product to have the same name as its
category. No error, no warning, no rows. With `USING` the intent is explicit:

```sql
SELECT p.name AS product, c.name AS category
FROM products p JOIN categories c USING (category_id)
WHERE p.product_id <= 4 ORDER BY p.product_id;
```

```text
    product     |  category   
----------------+-------------
 UltraBook 14   | Laptops
 ProBook 16     | Laptops
 StudentBook 13 | Laptops
 Wireless Mouse | Accessories
(4 rows)
```

The deeper problem is that a `NATURAL JOIN` changes meaning when someone adds a column. A query that works
today breaks the day a `created_at`, `updated_at`, `status` or `name` column is added to both tables. The
same zero-row result comes back on MySQL 8.4 and MariaDB 11.4 (`Empty set`). Avoid `NATURAL` in code that
lives longer than an ad-hoc session.

| Form | Condition | Join column in `SELECT *` | Robust to schema changes |
|---|---|---|---|
| `ON a.x = b.x` | any expression | both copies | yes |
| `USING (x)` | equality on listed same-named columns | once, merged | yes |
| `NATURAL JOIN` | equality on **all** same-named columns | once, merged | **no** |

---

## 4. Outer joins: LEFT, RIGHT, FULL

An outer join is an inner join plus the rows from one or both sides that found no match, padded with NULL.

| Join | Keeps unmatched rows from | Typical question |
|---|---|---|
| `LEFT [OUTER] JOIN` | the left table | "every customer, with orders if any" |
| `RIGHT [OUTER] JOIN` | the right table | same as LEFT with the tables swapped |
| `FULL [OUTER] JOIN` | both tables | "reconcile two lists: what is in A only, B only, both" |

### 4.1 The three outer joins on the tiny tables

```sql
SELECT * FROM a LEFT JOIN b ON a.id = b.id ORDER BY a.id, b_val;
```

```text
 id | a_val |   id   | b_val  
----+-------+--------+--------
  1 | a1    | (null) | (null)
  2 | a2    |      2 | b2
  3 | a3    |      3 | b3
  3 | a3    |      3 | b3bis
(4 rows)
```

```sql
SELECT * FROM a RIGHT JOIN b ON a.id = b.id ORDER BY b.id, b_val;
```

```text
   id   | a_val  | id | b_val 
--------+--------+----+-------
      2 | a2     |  2 | b2
      3 | a3     |  3 | b3
      3 | a3     |  3 | b3bis
 (null) | (null) |  4 | b4
(4 rows)
```

```sql
SELECT * FROM a FULL JOIN b ON a.id = b.id ORDER BY coalesce(a.id, b.id), b_val;
```

```text
   id   | a_val  |   id   | b_val  
--------+--------+--------+--------
      1 | a1     | (null) | (null)
      2 | a2     |      2 | b2
      3 | a3     |      3 | b3
      3 | a3     |      3 | b3bis
 (null) | (null) |      4 | b4
(5 rows)
```

As a picture (`=` matched, `<` left only, `>` right only):

```
             a.id  b.id
LEFT JOIN     1     -      <
              2     2      =
              3     3      =   (b3)
              3     3      =   (b3bis)

RIGHT JOIN    2     2      =
              3     3      =
              3     3      =
              -     4      >

FULL JOIN     1     -      <
              2     2      =
              3     3      =
              3     3      =
              -     4      >
```

With `USING`, the merged column of a full join is filled from whichever side is present:

```sql
SELECT * FROM a FULL JOIN b USING (id) ORDER BY id, b_val;
```

```text
 id | a_val  | b_val  
----+--------+--------
  1 | a1     | (null)
  2 | a2     | b2
  3 | a3     | b3
  3 | a3     | b3bis
  4 | (null) | b4
(5 rows)
```

`RIGHT JOIN` adds no expressive power: `a RIGHT JOIN b` is `b LEFT JOIN a` with the columns in a different
order. Most teams standardise on `LEFT JOIN` so that the "driving" table is always written first.

### 4.2 LEFT JOIN on the shop data

Every customer with their orders; customers without orders get one row of NULLs:

```sql
SELECT c.customer_id, c.name, o.order_id, o.status
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE c.customer_id IN (1, 8, 9, 10)
ORDER BY c.customer_id, o.order_id;
```

```text
 customer_id |     name     | order_id |  status   
-------------+--------------+----------+-----------
           1 | Alice Martin |        1 | delivered
           1 | Alice Martin |        3 | delivered
           1 | Alice Martin |       10 | delivered
           1 | Alice Martin |       18 | pending
           8 | Hugo Silva   |   (null) | (null)
           9 | Ines García  |       13 | pending
          10 | Jonas Berg   |   (null) | (null)
(7 rows)
```

Counting after a left join has a well-known subtlety: `count(*)` counts rows, and the NULL-padded row for
a customer with no orders is still a row. Count a column from the optional side instead; `count(col)` skips
NULLs:

```sql
SELECT c.name, count(o.order_id) AS orders, count(*) AS wrong_count
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.customer_id, c.name
ORDER BY orders, c.name;
```

```text
      name      | orders | wrong_count 
----------------+--------+-------------
 Hugo Silva     |      0 |           1
 Jonas Berg     |      0 |           1
 Ines García    |      1 |           1
 Chiara Bianchi |      2 |           2
 David Smith    |      2 |           2
 Eva Novak      |      2 |           2
 Frank Müller   |      2 |           2
 Grace Lee      |      2 |           2
 Bruno Rossi    |      3 |           3
 Alice Martin   |      4 |           4
(10 rows)
```

How `count` and other aggregates handle NULL is covered in
[Aggregation and grouping](04-aggregation-and-grouping.md).

### 4.3 FULL JOIN support and emulation

| Engine | LEFT | RIGHT | FULL |
|---|---|---|---|
| PostgreSQL 19 | yes | yes | yes |
| MySQL 8.4 | yes | yes | **no** |
| MariaDB 11.4 | yes | yes | **no** |
| SQLite 3.55 | yes | yes (since 3.39) | yes (since 3.39) |
| SQL Server 2025, Oracle 23ai | yes | yes | yes |

MySQL and MariaDB do not merely reject `FULL JOIN`; they parse `FULL` as a **table alias**. `a FULL JOIN b`
means `a AS full JOIN b`, an inner join, and the error you get is about the column, not the syntax:

MySQL 8.4:

```sql
-- MySQL 8.4
SELECT * FROM a FULL JOIN b ON a.id = b.id;
SELECT * FROM a FULL OUTER JOIN b ON a.id = b.id;
```

```text
ERROR 1054 (42S22) at line 2: Unknown column 'a.id' in 'on clause'
ERROR 1064 (42000) at line 3: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'OUTER JOIN b ON a.id = b.id' at line 1
```

And if you happen to write the condition with the alias, it runs as an inner join without complaint:

```sql
-- MySQL 8.4
SELECT FULL.id, b.b_val FROM a FULL JOIN b ON FULL.id = b.id ORDER BY b.b_val;
```

```text
+------+-------+
| id   | b_val |
+------+-------+
|    2 | b2    |
|    3 | b3    |
|    3 | b3bis |
+------+-------+
```

The standard emulation is a `LEFT JOIN` plus the right-only rows, combined with `UNION ALL`. Use
`UNION ALL`, not `UNION`: `UNION` would also collapse legitimate duplicate rows of the real result.

```sql
-- MySQL 8.4 and MariaDB 11.4 (same output on both)
SELECT a.id AS a_id, a.a_val, b.id AS b_id, b.b_val FROM a LEFT JOIN b ON a.id = b.id
UNION ALL
SELECT a.id, a.a_val, b.id, b.b_val FROM a RIGHT JOIN b ON a.id = b.id WHERE a.id IS NULL
ORDER BY coalesce(a_id, b_id), b_val;
```

```text
+------+-------+------+-------+
| a_id | a_val | b_id | b_val |
+------+-------+------+-------+
|    1 | a1    | NULL | NULL  |
|    2 | a2    |    2 | b2    |
|    3 | a3    |    3 | b3    |
|    3 | a3    |    3 | b3bis |
| NULL | NULL  |    4 | b4    |
+------+-------+------+-------+
```

The `WHERE a.id IS NULL` in the second branch keeps only the right-only rows; test a column that cannot be
NULL in a real match (a primary key or the join column), otherwise a genuine match with a NULL value would be
counted twice.

SQLite 3.55 runs `FULL JOIN` natively:

```sql
-- SQLite 3.55
SELECT * FROM a FULL JOIN b ON a.id = b.id ORDER BY coalesce(a.id, b.id), b_val;
```

```text
╭──────┬───────┬──────┬───────╮
│  id  │ a_val │  id  │ b_val │
╞══════╪═══════╪══════╪═══════╡
│    1 │ a1    │ NULL │ NULL  │
│    2 │ a2    │    2 │ b2    │
│    3 │ a3    │    3 │ b3    │
│    3 │ a3    │    3 │ b3bis │
│ NULL │ NULL  │    4 │ b4    │
╰──────┴───────┴──────┴───────╯
```

---

## 5. Where a filter goes: ON vs WHERE in outer joins

For an inner join, a condition in `ON` and the same condition in `WHERE` are equivalent. For an outer join
they mean different things, and mixing them up is one of the most frequent SQL bugs:

- A condition in **`ON`** decides **which rows match**. Rows of the preserved side that match nothing are
  still kept, NULL-padded.
- A condition in **`WHERE`** is applied **after** the join, to the joined rows, NULL-padded ones included.

Logically the order is: `FROM`/`JOIN ... ON` (build the joined rows), then `WHERE` (filter them).

### 5.1 The bug: a WHERE filter on the optional side

Goal: every customer, with their delivered orders if any. Filtering `o.status` in `WHERE`:

```sql
SELECT c.name, o.order_id, o.status
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.status = 'delivered' AND c.customer_id IN (1,3,8)
ORDER BY c.name, o.order_id;
```

```text
      name      | order_id |  status   
----------------+----------+-----------
 Alice Martin   |        1 | delivered
 Alice Martin   |        3 | delivered
 Alice Martin   |       10 | delivered
 Chiara Bianchi |       12 | delivered
(4 rows)
```

Hugo Silva (customer 8, no orders) is gone. The left join did produce his NULL-padded row, but then
`WHERE o.status = 'delivered'` evaluated `NULL = 'delivered'`, which is unknown, and `WHERE` keeps only
true rows. **A `WHERE` condition that rejects NULL on the optional side turns a `LEFT JOIN` into an inner
join.** PostgreSQL's planner notices this and plans it as a plain inner join (no "Left" in the plan):

```sql
EXPLAIN (COSTS OFF)
SELECT c.name, o.order_id
FROM customers c LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.status = 'delivered';
```

```text
                     QUERY PLAN                     
----------------------------------------------------
 Hash Join
   Hash Cond: (c.customer_id = o.customer_id)
   ->  Seq Scan on customers c
   ->  Hash
         ->  Seq Scan on orders o
               Filter: (status = 'delivered'::text)
(6 rows)
```

### 5.2 The fix: move the condition into ON

```sql
SELECT c.name, o.order_id, o.status
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id AND o.status = 'delivered'
WHERE c.customer_id IN (1,3,8)
ORDER BY c.name, o.order_id;
```

```text
      name      | order_id |  status   
----------------+----------+-----------
 Alice Martin   |        1 | delivered
 Alice Martin   |        3 | delivered
 Alice Martin   |       10 | delivered
 Chiara Bianchi |       12 | delivered
 Hugo Silva     |   (null) | (null)
(5 rows)
```

Now the status condition restricts which orders count as a match, and Hugo is kept. Note that
`c.customer_id IN (1,3,8)` correctly stays in `WHERE`: it filters the preserved side, which is what we want.

### 5.3 A condition on the preserved side, put in ON, does not filter it

The mirror-image mistake: putting a condition on the **left** table into `ON` of a left join. It does not
remove left rows; it only prevents them from matching.

```sql
SELECT c.name, o.order_id, o.status
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id AND c.country = 'IT'
WHERE c.customer_id IN (1,2,8)
ORDER BY c.name, o.order_id;
```

```text
     name     | order_id |  status   
--------------+----------+-----------
 Alice Martin |   (null) | (null)
 Bruno Rossi  |        2 | delivered
 Bruno Rossi  |        7 | delivered
 Bruno Rossi  |       15 | paid
 Hugo Silva   |   (null) | (null)
(5 rows)
```

Alice (FR) is still listed, just without orders. If you wanted Italian customers only, the condition
belongs in `WHERE`.

### 5.4 The "OR IS NULL" patch is not equivalent

A tempting repair for 5.1 is `WHERE o.status = 'cancelled' OR o.order_id IS NULL`. It is wrong: it keeps
customers with no orders at all, but drops customers who have orders, none of which is cancelled (their
rows exist, are not NULL-padded, and fail the status test):

```sql
SELECT c.name, o.order_id
FROM customers c LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.status = 'cancelled' OR o.order_id IS NULL
ORDER BY c.name;
```

```text
      name      | order_id 
----------------+----------
 Chiara Bianchi |        4
 Grace Lee      |       17
 Hugo Silva     |   (null)
 Jonas Berg     |   (null)
(4 rows)
```

Eight of the ten customers have orders but only two have cancelled ones; the other six vanished. Put the
condition in `ON`.

### 5.5 Two correct ways to count a subset of the optional side

Conditional counting in `ON`:

```sql
SELECT c.name, count(o.order_id) AS cancelled
FROM customers c LEFT JOIN orders o ON o.customer_id = c.customer_id AND o.status = 'cancelled'
GROUP BY c.customer_id ORDER BY c.customer_id;
```

or a full left join and a filtered aggregate (`FILTER` is standard SQL, supported by PostgreSQL and
SQLite; in MySQL/MariaDB use `sum(o.status = 'cancelled')` or `count(CASE WHEN ... THEN 1 END)`):

```sql
SELECT c.name, count(o.order_id) FILTER (WHERE o.status = 'cancelled') AS cancelled
FROM customers c LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.customer_id ORDER BY c.customer_id;
```

Both return:

```text
      name      | cancelled 
----------------+-----------
 Alice Martin   |         0
 Bruno Rossi    |         0
 Chiara Bianchi |         1
 David Smith    |         0
 Eva Novak      |         0
 Frank Müller   |         0
 Grace Lee      |         1
 Hugo Silva     |         0
 Ines García    |         0
 Jonas Berg     |         0
(10 rows)
```

Rule of thumb for `A LEFT JOIN B`:

| Condition is about | Put it in | Effect |
|---|---|---|
| how A and B match (keys) | `ON` | defines matches |
| restricting which B rows may match | `ON` | non-matching B rows simply do not match; A rows stay |
| restricting which A rows appear | `WHERE` | removes A rows |
| B rows, in `WHERE` | `WHERE` | removes NULL-padded rows: the join becomes inner (usually a bug) |
| "A rows with no B" | `WHERE b.pk IS NULL` | anti-join (section 9) |

---

## 6. Self joins

A self join joins a table to itself. Nothing special happens in the engine; the table simply appears twice
in `FROM` under two different aliases, and each alias plays a different role. Self joins are the natural
tool for hierarchies stored as a parent pointer (`employees.manager_id`, `categories.parent_id`) and for
comparing rows of the same table with each other.

### 6.1 Employees and their managers

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
JOIN employees m ON m.employee_id = e.manager_id
ORDER BY e.employee_id;
```

```text
    employee    |   manager   
----------------+-------------
 Marco Greco    | Sofia Conti
 Laura Ferri    | Sofia Conti
 Paolo Ricci    | Marco Greco
 Giulia Costa   | Marco Greco
 Luca Romano    | Paolo Ricci
 Anna Marino    | Laura Ferri
 Matteo Galli   | Laura Ferri
 Elena Bruno    | Sofia Conti
 Davide Moretti | Elena Bruno
 Sara Lombardi  | Elena Bruno
 Nicola Fontana | Paolo Ricci
(11 rows)
```

Eleven rows for twelve employees: Sofia Conti has `manager_id` NULL, so the inner join drops her. Use a
left join to keep the top of the hierarchy:

```sql
SELECT e.name AS employee, coalesce(m.name, '-- none --') AS manager
FROM employees e
LEFT JOIN employees m ON m.employee_id = e.manager_id
ORDER BY e.employee_id
LIMIT 4;
```

```text
  employee   |   manager   
-------------+-------------
 Sofia Conti | -- none --
 Marco Greco | Sofia Conti
 Laura Ferri | Sofia Conti
 Paolo Ricci | Marco Greco
(4 rows)
```

Because both aliases expose all columns, you can compare an employee with their manager directly. Who
earns at least 80% of their manager's salary?

```sql
SELECT e.name, e.salary, m.name AS manager, m.salary AS manager_salary
FROM employees e JOIN employees m ON m.employee_id = e.manager_id
WHERE e.salary >= m.salary * 0.8
ORDER BY e.employee_id;
```

```text
      name      |  salary   |   manager   | manager_salary 
----------------+-----------+-------------+----------------
 Marco Greco    | 120000.00 | Sofia Conti |      150000.00
 Nicola Fontana |  78000.00 | Paolo Ricci |       95000.00
(2 rows)
```

Group by the manager side to count direct reports:

```sql
SELECT m.name AS manager, count(*) AS direct_reports
FROM employees e JOIN employees m ON m.employee_id = e.manager_id
GROUP BY m.employee_id, m.name
ORDER BY direct_reports DESC, manager;
```

```text
   manager   | direct_reports 
-------------+----------------
 Sofia Conti |              3
 Elena Bruno |              2
 Laura Ferri |              2
 Marco Greco |              2
 Paolo Ricci |              2
(5 rows)
```

### 6.2 Several levels: one join per level

Each extra level of the hierarchy is one more self join. Use left joins, because the chain ends at
different depths for different rows:

```sql
SELECT e.name AS employee, m.name AS manager, gm.name AS grand_manager
FROM employees e
LEFT JOIN employees m  ON m.employee_id  = e.manager_id
LEFT JOIN employees gm ON gm.employee_id = m.manager_id
WHERE e.department = 'Engineering'
ORDER BY e.employee_id;
```

```text
    employee    |   manager   | grand_manager 
----------------+-------------+---------------
 Marco Greco    | Sofia Conti | (null)
 Paolo Ricci    | Marco Greco | Sofia Conti
 Giulia Costa   | Marco Greco | Sofia Conti
 Luca Romano    | Paolo Ricci | Marco Greco
 Nicola Fontana | Paolo Ricci | Marco Greco
(5 rows)
```

The same pattern resolves the category tree into a path:

```sql
SELECT child.name AS category, parent.name AS parent, grandparent.name AS grandparent
FROM categories child
LEFT JOIN categories parent      ON parent.category_id = child.parent_id
LEFT JOIN categories grandparent ON grandparent.category_id = parent.parent_id
ORDER BY child.category_id;
```

```text
  category   |   parent    | grandparent 
-------------+-------------+-------------
 Electronics | (null)      | (null)
 Computers   | Electronics | (null)
 Laptops     | Computers   | Electronics
 Accessories | Computers   | Electronics
 Audio       | Electronics | (null)
 Home        | (null)      | (null)
 Kitchen     | Home        | (null)
 Books       | (null)      | (null)
(8 rows)
```

This only works when you know the maximum depth in advance. For hierarchies of arbitrary depth use a
recursive CTE (`WITH RECURSIVE`), covered in [Window functions and CTEs](06-window-functions-and-ctes.md).

### 6.3 Pairs of rows: avoid mirror duplicates

Self joins also find pairs of rows that share something. Which employees have exactly the same salary?

```sql
SELECT a.name AS emp1, b.name AS emp2, a.salary
FROM employees a
JOIN employees b ON a.salary = b.salary AND a.employee_id < b.employee_id
ORDER BY a.salary;
```

```text
      emp1      |     emp2      |  salary  
----------------+---------------+----------
 Davide Moretti | Sara Lombardi | 52000.00
 Paolo Ricci    | Giulia Costa  | 95000.00
(2 rows)
```

The `a.employee_id < b.employee_id` condition does two jobs: it removes each row paired with itself
(everyone has the same salary as themselves) and it removes the mirror pair (`Sara, Davide` after
`Davide, Sara`). With `<>` instead of `<` you would get every pair twice.

---

## 7. Multi-table joins

Joins compose: the result of one join is a table that can be joined again. A query with `n` tables needs
(at least) `n - 1` join conditions; a missing one is a cross join hiding in the middle of the query.

### 7.1 Walking the foreign keys

From an order to its customer, items, products and categories:

```sql
SELECT o.order_id, c.name AS customer, p.name AS product, oi.quantity, oi.unit_price,
       cat.name AS category
FROM orders o
JOIN customers   c   ON c.customer_id  = o.customer_id
JOIN order_items oi  ON oi.order_id    = o.order_id
JOIN products    p   ON p.product_id   = oi.product_id
JOIN categories  cat ON cat.category_id = p.category_id
WHERE o.order_id IN (1, 7)
ORDER BY o.order_id, p.name;
```

```text
 order_id |   customer   |           product           | quantity | unit_price |  category   
----------+--------------+-----------------------------+----------+------------+-------------
        1 | Alice Martin | UltraBook 14                |        1 |    1299.00 | Laptops
        1 | Alice Martin | Wireless Mouse              |        1 |      29.90 | Accessories
        7 | Bruno Rossi  | Noise-Cancelling Headphones |        1 |     239.00 | Audio
        7 | Bruno Rossi  | UltraBook 14                |        1 |    1249.00 | Laptops
        7 | Bruno Rossi  | Wireless Mouse              |        2 |      29.90 | Accessories
(5 rows)
```

The grain of the result is "one row per order item": `orders` and `customers` columns repeat once per item.
Knowing the grain of each join step is the key to aggregating correctly (section 10).

Revenue per leaf category for orders that were not cancelled or still pending:

```sql
SELECT cat.name AS category, sum(oi.quantity * oi.unit_price) AS revenue
FROM categories cat
JOIN products p     ON p.category_id = cat.category_id
JOIN order_items oi ON oi.product_id = p.product_id
JOIN orders o       ON o.order_id = oi.order_id
WHERE o.status IN ('paid','shipped','delivered')
GROUP BY cat.name
ORDER BY revenue DESC;
```

```text
  category   | revenue 
-------------+---------
 Laptops     | 5396.00
 Audio       |  974.00
 Kitchen     |  562.00
 Accessories |  404.20
 Books       |  368.43
 Home        |   70.00
(6 rows)
```

The order in which you write inner joins does not change the result; the planner reorders them freely
(section 13). It does matter for outer joins.

### 7.2 The chained outer join trap

Goal: every customer, with their order items if any. The first attempt left-joins `orders`, then
inner-joins `order_items`:

```sql
SELECT c.name, o.order_id, oi.product_id
FROM customers c
LEFT JOIN orders o       ON o.customer_id = c.customer_id
JOIN order_items oi      ON oi.order_id = o.order_id
WHERE c.customer_id IN (8, 9, 10)
ORDER BY c.name, oi.product_id;
```

```text
    name     | order_id | product_id 
-------------+----------+------------
 Ines García |       13 |          9
 Ines García |       13 |         11
(2 rows)
```

Hugo and Jonas are gone again. Joins are evaluated left to right: the left join produced their NULL-padded
rows, and then the **inner** join to `order_items` required `oi.order_id = NULL`, which is never true. An
inner join after an outer join, conditioned on the outer join's optional side, cancels the outer join. Two
fixes:

Make every following join on that branch a left join:

```sql
SELECT c.name, o.order_id, oi.product_id
FROM customers c
LEFT JOIN orders o       ON o.customer_id = c.customer_id
LEFT JOIN order_items oi ON oi.order_id = o.order_id
WHERE c.customer_id IN (8, 9, 10)
ORDER BY c.name, oi.product_id;
```

```text
    name     | order_id | product_id 
-------------+----------+------------
 Hugo Silva  |   (null) |     (null)
 Ines García |       13 |          9
 Ines García |       13 |         11
 Jonas Berg  |   (null) |     (null)
(4 rows)
```

Or group the inner join in parentheses and left-join the group. This says precisely "orders together with
their items, if any", which matters when an order without items should not count as a match:

```sql
SELECT c.name, o.order_id, oi.product_id
FROM customers c
LEFT JOIN (orders o JOIN order_items oi ON oi.order_id = o.order_id)
       ON o.customer_id = c.customer_id
WHERE c.customer_id IN (8, 9, 10)
ORDER BY c.name, oi.product_id;
```

```text
    name     | order_id | product_id 
-------------+----------+------------
 Hugo Silva  |   (null) |     (null)
 Ines García |       13 |          9
 Ines García |       13 |         11
 Jonas Berg  |   (null) |     (null)
(4 rows)
```

Parenthesised joins are standard SQL and work in all four engines. The same effect can be obtained by
moving the `ON` clauses (`LEFT JOIN orders o JOIN order_items oi ON ... ON ...`), but that form is hard to
read; prefer the parentheses or a derived table.

### 7.3 Mixing join styles

Do not mix comma joins and explicit joins in one `FROM` clause. In the standard, `JOIN` binds tighter than
the comma, so in `FROM c, o JOIN oi ON ...` the `ON` clause can only see `o` and `oi`, not `c`:

```sql
SELECT count(*) FROM customers c, orders o JOIN order_items oi ON oi.order_id = o.order_id AND c.customer_id = o.customer_id;
```

```text
ERROR:  invalid reference to FROM-clause entry for table "c"
LINE 1: ...IN order_items oi ON oi.order_id = o.order_id AND c.customer...
                                                             ^
DETAIL:  There is an entry for table "c", but it cannot be referenced from this part of the query.
```

MySQL 8.4 reports `ERROR 1054 (42S22): Unknown column 'c.customer_id' in 'on clause'` and MariaDB 11.4 the
same error with `in 'ON'`. SQLite 3.55 is lenient and runs the query (returning 31, the number of order
items). Write every join explicitly and the question never arises.

---

## 8. Joins on inequalities and ranges

Nothing requires a join condition to be an equality. Any boolean expression works: `<`, `BETWEEN`, range
overlap, `LIKE`, function calls. Such joins are called **non-equi joins** (or theta joins).

### 8.1 Range lookup: price bands

`price_bands` holds half-open ranges `[min_price, max_price)`; `max_price` NULL means "no upper bound":

```sql
SELECT p.name, p.price, b.band
FROM products p
JOIN price_bands b
  ON p.price >= b.min_price
 AND (p.price < b.max_price OR b.max_price IS NULL)
ORDER BY p.price DESC;
```

```text
            name             |  price  |  band   
-----------------------------+---------+---------
 ProBook 16                  | 2199.00 | luxury
 UltraBook 14                | 1299.00 | luxury
 StudentBook 13              |  649.00 | premium
 Espresso Machine            |  399.00 | premium
 Noise-Cancelling Headphones |  249.00 | mid
 Mechanical Keyboard         |   89.00 | mid
 Bluetooth Speaker           |   79.00 | mid
 Chef Knife                  |   59.00 | mid
 Database Internals          |   54.99 | mid
 USB-C Hub                   |   45.50 | budget
 Cast Iron Pan               |   45.00 | budget
 Learning SQL                |   39.99 | budget
 Desk Lamp                   |   35.00 | budget
 Wireless Mouse              |   29.90 | budget
 Il Nome della Rosa          |   14.50 | budget
(15 rows)
```

Use half-open ranges (`>= low AND < high`), not `BETWEEN`, for continuous values. `BETWEEN` includes both
ends, so a price of exactly 50.00 would fall into both `budget` (0..50) and `mid` (50..300), and the
product would appear twice. Reverse the join with a left join to count products per band, including empty
bands:

```sql
SELECT b.band, count(p.product_id) AS products
FROM price_bands b
LEFT JOIN products p ON p.price >= b.min_price AND (p.price < b.max_price OR b.max_price IS NULL)
GROUP BY b.band, b.min_price ORDER BY b.min_price;
```

```text
  band   | products 
---------+----------
 budget  |        6
 mid     |        5
 premium |        2
 luxury  |        2
(4 rows)
```

Overlapping ranges are not an error; they just multiply rows. Here the two inline bands overlap between 30
and 40, and every product in the overlap appears twice:

```sql
SELECT p.name, p.price, b.band
FROM products p
JOIN (VALUES ('cheap', 0, 40), ('cheapish', 30, 60)) AS b(band, lo, hi)
  ON p.price BETWEEN b.lo AND b.hi
WHERE p.price < 60
ORDER BY p.price, b.band;
```

```text
        name        | price |   band   
--------------------+-------+----------
 Il Nome della Rosa | 14.50 | cheap
 Wireless Mouse     | 29.90 | cheap
 Desk Lamp          | 35.00 | cheap
 Desk Lamp          | 35.00 | cheapish
 Learning SQL       | 39.99 | cheap
 Learning SQL       | 39.99 | cheapish
 Cast Iron Pan      | 45.00 | cheapish
 USB-C Hub          | 45.50 | cheapish
 Database Internals | 54.99 | cheapish
 Chef Knife         | 59.00 | cheapish
(10 rows)
```

If a lookup table of ranges must not overlap, enforce it in the schema: PostgreSQL can do it with an
exclusion constraint on a range type (see
[Data types, tables and constraints](02-data-types-tables-and-constraints.md)).

### 8.2 Date ranges: which orders fell in a promotion

```sql
SELECT o.order_id, o.ordered_at::date, pr.promo
FROM orders o
JOIN promotions pr ON o.ordered_at::date BETWEEN pr.starts AND pr.ends
ORDER BY o.order_id;
```

```text
 order_id | ordered_at |    promo    
----------+------------+-------------
        1 | 2026-01-05 | Winter sale
        2 | 2026-01-17 | Winter sale
        6 | 2026-03-22 | Spring
        7 | 2026-04-10 | Spring
       10 | 2026-06-01 | Summer
       11 | 2026-06-18 | Summer
       12 | 2026-07-07 | Summer
       13 | 2026-08-03 | Summer
       14 | 2026-08-21 | Summer
(9 rows)
```

Here `BETWEEN` is right, because the promotion dates are inclusive whole days and the timestamp is first
cast to a date. (The cast of a `timestamptz` to `date` uses the session time zone, UTC in these runs.) Two
intervals `[s1, e1]` and `[s2, e2]` overlap when `s1 <= e2 AND s2 <= e1`; that is the condition to use when
both sides are intervals. PostgreSQL also has range types with an overlap operator `&&` that can be indexed.

### 8.3 Inequality self join: the previous row

Each order joined with all earlier orders of the same customer; `max()` picks the latest of those:

```sql
SELECT o.order_id, o.customer_id, o.ordered_at::date AS this_order,
       max(prev.ordered_at)::date AS previous_order
FROM orders o
LEFT JOIN orders prev
  ON prev.customer_id = o.customer_id AND prev.ordered_at < o.ordered_at
WHERE o.customer_id IN (1, 2)
GROUP BY o.order_id
ORDER BY o.customer_id, o.ordered_at;
```

```text
 order_id | customer_id | this_order | previous_order 
----------+-------------+------------+----------------
        1 |           1 | 2026-01-05 | (null)
        3 |           1 | 2026-02-02 | 2026-01-05
       10 |           1 | 2026-06-01 | 2026-02-02
       18 |           1 | 2026-11-20 | 2026-06-01
        2 |           2 | 2026-01-17 | (null)
        7 |           2 | 2026-04-10 | 2026-01-17
       15 |           2 | 2026-09-09 | 2026-04-10
(7 rows)
```

This works and runs everywhere, but it is a **triangular join**: the n-th row is paired with n - 1 earlier
rows, so the intermediate result grows quadratically. You can see the growth directly:

```sql
SELECT o.order_id, count(*) AS rows_joined
FROM orders o JOIN orders earlier ON earlier.order_id <= o.order_id
GROUP BY o.order_id ORDER BY o.order_id DESC LIMIT 3;
```

```text
 order_id | rows_joined 
----------+-------------
       18 |          18
       17 |          17
       16 |          16
(3 rows)
```

18 orders produce 171 pairs; a million rows would produce about 500 billion. "Previous row", running totals
and similar questions are what window functions (`lag()`, `sum() OVER (ORDER BY ...)`) are for; see
[Window functions and CTEs](06-window-functions-and-ctes.md).

### 8.4 Performance of non-equi joins

PostgreSQL's hash joins and merge joins need at least one equality condition between the two sides. A join on inequalities alone usually runs as a
nested loop, comparing every pair, with an index on the inner side as the only acceleration. Keep at least
one equality in the condition when the data allows it (`prev.customer_id = o.customer_id` above), so the
engine can hash or index on it and apply the inequality as a filter. Section 13 shows the plans.

---

## 9. Semi-joins and anti-joins

Two very common questions are not really joins in the "combine columns" sense:

- **Semi-join**: rows of A that have **at least one** match in B. ("Customers who have ordered.")
- **Anti-join**: rows of A that have **no** match in B. ("Customers who have never ordered.")

Neither wants columns from B, and neither should ever duplicate a row of A. SQL has no `SEMI JOIN` keyword;
you express them with `EXISTS`, `IN`, or a join, and the planner turns them into dedicated semi/anti join
operators.

### 9.1 Semi-join: EXISTS, IN, or JOIN + DISTINCT

```sql
SELECT c.name FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id)
ORDER BY c.name;
```

```text
      name      
----------------
 Alice Martin
 Bruno Rossi
 Chiara Bianchi
 David Smith
 Eva Novak
 Frank Müller
 Grace Lee
 Ines García
(8 rows)
```

`IN` with a subquery returns the same 8 rows:

```sql
SELECT c.name FROM customers c
WHERE c.customer_id IN (SELECT o.customer_id FROM orders o)
ORDER BY c.name;
```

A plain join does **not**: it returns one row per order, 18 rows, with Alice four times:

```sql
SELECT c.name FROM customers c JOIN orders o ON o.customer_id = c.customer_id ORDER BY c.name;
```

```text
      name      
----------------
 Alice Martin
 Alice Martin
 Alice Martin
 Alice Martin
 Bruno Rossi
 Bruno Rossi
 Bruno Rossi
 Chiara Bianchi
 Chiara Bianchi
 David Smith
 David Smith
 Eva Novak
 Eva Novak
 Frank Müller
 Frank Müller
 Grace Lee
 Grace Lee
 Ines García
(18 rows)
```

Adding `DISTINCT` hides the duplicates (8 rows again) but does more work (build all pairs, then sort or hash
to remove duplicates) and also removes duplicates that were legitimately in A, such as two different
customers with the same name. **When you want "A where a match exists", write `EXISTS` or `IN`**; it states
the intent and cannot fan out.

`EXISTS` only checks whether the subquery returns a row; its select list is never evaluated. `SELECT 1`,
`SELECT *` and even `SELECT 1/0` are all equivalent:

```sql
SELECT count(*) FROM customers c WHERE EXISTS (SELECT 1/0 FROM orders o WHERE o.customer_id = c.customer_id);
```

```text
 count 
-------
     8
(1 row)
```

A semi-join can test several conditions at once. Customers who bought both a laptop (category 3) and a
book (category 8) need two independent `EXISTS` tests, because one row of `order_items` cannot be both:

```sql
SELECT c.name FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o JOIN order_items oi USING (order_id) JOIN products p USING (product_id)
              WHERE o.customer_id = c.customer_id AND p.category_id = 3)
  AND EXISTS (SELECT 1 FROM orders o JOIN order_items oi USING (order_id) JOIN products p USING (product_id)
              WHERE o.customer_id = c.customer_id AND p.category_id = 8);
```

```text
     name     
--------------
 Alice Martin
 Bruno Rossi
 David Smith
(3 rows)
```

### 9.2 Anti-join: three spellings that agree (here)

```sql
SELECT c.name FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id)
ORDER BY c.name;
```

```text
    name    
------------
 Hugo Silva
 Jonas Berg
(2 rows)
```

```sql
SELECT c.name FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL
ORDER BY c.name;
```

```text
    name    
------------
 Hugo Silva
 Jonas Berg
(2 rows)
```

```sql
SELECT c.name FROM customers c
WHERE c.customer_id NOT IN (SELECT o.customer_id FROM orders o)
ORDER BY c.name;
```

```text
    name    
------------
 Hugo Silva
 Jonas Berg
(2 rows)
```

And, if you only need the keys, a set difference (section 14):

```sql
SELECT customer_id FROM customers
EXCEPT
SELECT customer_id FROM orders
ORDER BY customer_id;
```

```text
 customer_id 
-------------
           8
          10
(2 rows)
```

In the `LEFT JOIN ... IS NULL` form, test a column of B that **cannot be NULL in a real match**: the primary
key or the join column. Testing a nullable column such as `o.shipped_at IS NULL` would also return customers
whose orders simply have not shipped.

### 9.3 The NOT IN NULL trap

The three forms agreed above only because `orders.customer_id` is `NOT NULL`. Try the same idea on a
nullable column. Which employees manage nobody (no one has them as `manager_id`)?

```sql
SELECT e.name FROM employees e
WHERE e.employee_id NOT IN (SELECT manager_id FROM employees);
```

```text
 name 
------
(0 rows)
```

Zero rows, which is obviously wrong. `NOT EXISTS` gives the right answer:

```sql
SELECT e.name FROM employees e
WHERE NOT EXISTS (SELECT 1 FROM employees r WHERE r.manager_id = e.employee_id)
ORDER BY e.employee_id;
```

```text
      name      
----------------
 Giulia Costa
 Luca Romano
 Anna Marino
 Matteo Galli
 Davide Moretti
 Sara Lombardi
 Nicola Fontana
(7 rows)
```

The cause is three-valued logic. `x NOT IN (a, b, c)` means `x <> a AND x <> b AND x <> c`. The subquery
returns Sofia Conti's `manager_id`, which is NULL, so every test contains `x <> NULL`, which is unknown. An
`AND` of true values and one unknown is unknown, never true, so no row passes:

```sql
SELECT 3 NOT IN (1, 2, NULL) AS result, 3 IN (1, 2, NULL) AS in_result, 1 NOT IN (1, NULL) AS r3;
```

```text
 result | in_result | r3 
--------+-----------+----
 (null) | (null)    | f
(1 row)
```

`NOT IN` can return false (when it finds a match) or unknown (when the list contains NULL), but never true
once a single NULL is in the list. MySQL, MariaDB and SQLite behave the same way (all return NULL for
`3 NOT IN (1, 2, NULL)`), because this is what the standard requires. The fixes:

- Prefer `NOT EXISTS`. It compares row by row with `=`, a NULL simply fails to match, and the result is
  what you meant.
- If you keep `NOT IN`, exclude NULLs inside the subquery:

```sql
SELECT e.name FROM employees e
WHERE e.employee_id NOT IN (SELECT manager_id FROM employees WHERE manager_id IS NOT NULL)
ORDER BY e.employee_id;
```

```text
      name      
----------------
 Giulia Costa
 Luca Romano
 Anna Marino
 Matteo Galli
 Davide Moretti
 Sara Lombardi
 Nicola Fontana
(7 rows)
```

The trap is nasty because the query is correct today if the column happens to contain no NULL, and breaks
silently the day one appears. Positive `IN` is not affected in practice: `3 IN (1, 2, NULL)` is unknown
rather than false, but `WHERE` treats both as "reject", so the result set is the same.

### 9.4 How the planner sees them

PostgreSQL turns `NOT EXISTS` and `LEFT JOIN ... IS NULL` into the same anti-join plan:

```sql
EXPLAIN (COSTS OFF) SELECT c.name FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);
```

```text
                  QUERY PLAN                  
----------------------------------------------
 Hash Right Anti Join
   Hash Cond: (o.customer_id = c.customer_id)
   ->  Seq Scan on orders o
   ->  Hash
         ->  Seq Scan on customers c
(5 rows)
```

PostgreSQL 19 also converts `NOT IN` into an anti-join, but only when it can prove neither side can be NULL
(here both columns are `NOT NULL`), because only then are the semantics identical:

```sql
EXPLAIN (COSTS OFF) SELECT c.name FROM customers c
WHERE c.customer_id NOT IN (SELECT o.customer_id FROM orders o);
```

```text
                  QUERY PLAN                  
----------------------------------------------
 Hash Right Anti Join
   Hash Cond: (o.customer_id = c.customer_id)
   ->  Seq Scan on orders o
   ->  Hash
         ->  Seq Scan on customers c
(5 rows)
```

On a nullable column it cannot, and falls back to a hashed subplan checked once per outer row:

```sql
EXPLAIN (COSTS OFF) SELECT e.name FROM employees e
WHERE e.employee_id NOT IN (SELECT manager_id FROM employees);
```

```text
                            QUERY PLAN                             
-------------------------------------------------------------------
 Seq Scan on employees e
   Filter: (NOT (ANY (employee_id = (hashed SubPlan any_1).col1)))
   SubPlan any_1
     ->  Seq Scan on employees
(4 rows)
```

If the subquery result is too big to hash within `work_mem`, the planner uses a plain (unhashed) SubPlan
instead, which scans the subquery result once per outer row: quadratic work. Another reason to default to
`NOT EXISTS`.

A positive `IN` becomes a regular join after de-duplicating the inner side (the `HashAggregate` below), which
is how the planner guarantees semi-join semantics:

```sql
EXPLAIN (COSTS OFF) SELECT c.name FROM customers c
WHERE c.customer_id IN (SELECT o.customer_id FROM orders o);
```

```text
                  QUERY PLAN                  
----------------------------------------------
 Hash Join
   Hash Cond: (c.customer_id = o.customer_id)
   ->  Seq Scan on customers c
   ->  Hash
         ->  HashAggregate
               Group Key: o.customer_id
               ->  Seq Scan on orders o
(7 rows)
```

MySQL 8.4 also rewrites `NOT EXISTS` into an antijoin (`EXPLAIN FORMAT=TREE` output, costs will differ):

```sql
-- MySQL 8.4
EXPLAIN FORMAT=TREE
SELECT c.name FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);
```

```text
-> Nested loop antijoin  (cost=6 rows=22.5)
    -> Table scan on c  (cost=1.25 rows=10)
    -> Covering index lookup on o using customer_id (customer_id=c.customer_id)  (cost=0.614 rows=2.25)
```

| Form | Semantics with NULLs in B | Duplicates A rows? | Notes |
|---|---|---|---|
| `NOT EXISTS (correlated)` | correct | no | the default choice; any condition, multiple columns |
| `LEFT JOIN ... WHERE b.pk IS NULL` | correct | no (if you only test IS NULL) | test a NOT NULL column of B |
| `NOT IN (subquery)` | **returns nothing if B has a NULL** | no | only on NOT NULL columns, or filter NULLs |
| `EXCEPT` | NULLs compare as equal | no, and removes duplicates in A | only key columns; cannot return other columns of A directly |

---

## 10. Fan-out: duplicate row explosion

Fan-out is what happens when a join multiplies rows and an aggregate then counts or sums the multiplied
rows. The query runs, the numbers look plausible, and they are wrong. It is the single most expensive kind
of SQL bug in reporting, because nothing errors.

### 10.1 The grain changes at every one-to-many join

Joining orders to their items changes the grain from "one row per order" to "one row per item":

```sql
SELECT o.order_id, count(*) AS rows_after_join, sum(oi.quantity) AS items
FROM orders o JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.customer_id = 1
GROUP BY o.order_id ORDER BY o.order_id;
```

```text
 order_id | rows_after_join | items 
----------+-----------------+-------
        1 |               2 |     2
        3 |               2 |     3
       10 |               1 |     1
       18 |               2 |     2
(4 rows)
```

Any order-level fact read after that join is repeated once per item. Counting orders now counts items:

```sql
SELECT c.name, count(o.order_id) AS orders_wrong, count(DISTINCT o.order_id) AS orders_right,
       sum(oi.quantity) AS items
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
WHERE c.customer_id IN (1, 2)
GROUP BY c.customer_id ORDER BY c.customer_id;
```

```text
     name     | orders_wrong | orders_right | items 
--------------+--------------+--------------+-------
 Alice Martin |            7 |            4 |     8
 Bruno Rossi  |            6 |            3 |     8
(2 rows)
```

`count(DISTINCT ...)` rescues counts, but there is no such rescue for sums. Every order has a 9.90 shipping
fee (table `shipping`, one row per order). Alice has 4 orders, so her shipping total is 39.60; summing after
the item join adds the fee once per item:

```sql
SELECT sum(s.fee) AS shipping_wrong
FROM orders o JOIN shipping s USING (order_id) JOIN order_items oi USING (order_id)
WHERE o.customer_id = 1;
```

```text
 shipping_wrong 
----------------
          69.30
(1 row)
```

```sql
SELECT sum(s.fee) AS shipping_right
FROM orders o JOIN shipping s USING (order_id)
WHERE o.customer_id = 1;
```

```text
 shipping_right 
----------------
          39.60
(1 row)
```

`sum(DISTINCT s.fee)` would return 9.90, also wrong: `DISTINCT` works on values, not on rows.

### 10.2 Two independent children: the cartesian explosion

The worst case is joining one parent to **two** unrelated child tables. Each customer's orders are paired
with each of their tickets, so both counts become `orders x tickets`:

```sql
SELECT c.name,
       count(o.order_id)  AS orders,
       count(t.ticket_id) AS tickets
FROM customers c
LEFT JOIN orders o          ON o.customer_id = c.customer_id
LEFT JOIN support_tickets t ON t.customer_id = c.customer_id
WHERE c.customer_id IN (1, 2, 5, 8)
GROUP BY c.customer_id ORDER BY c.customer_id;
```

```text
     name     | orders | tickets 
--------------+--------+---------
 Alice Martin |      8 |       8
 Bruno Rossi  |      3 |       3
 Eva Novak    |      2 |       2
 Hugo Silva   |      0 |       0
(4 rows)
```

Alice has 4 orders and 2 tickets, and both columns say 8. The un-aggregated rows show why:

```sql
SELECT c.name, o.order_id, t.ticket_id
FROM customers c
LEFT JOIN orders o          ON o.customer_id = c.customer_id
LEFT JOIN support_tickets t ON t.customer_id = c.customer_id
WHERE c.customer_id = 1
ORDER BY o.order_id, t.ticket_id;
```

```text
     name     | order_id | ticket_id 
--------------+----------+-----------
 Alice Martin |        1 |         1
 Alice Martin |        1 |         2
 Alice Martin |        3 |         1
 Alice Martin |        3 |         2
 Alice Martin |       10 |         1
 Alice Martin |       10 |         2
 Alice Martin |       18 |         1
 Alice Martin |       18 |         2
(8 rows)
```

```
customer 1 ──┬── order 1  ──┬── ticket 1
             │              └── ticket 2
             ├── order 3  ──┬── ticket 1        4 orders x 2 tickets
             │              └── ticket 2        = 8 rows
             ├── order 10 ──┬── ticket 1
             │              └── ticket 2
             └── order 18 ──┬── ticket 1
                            └── ticket 2
```

Bruno looks right only by accident: 3 orders x 1 ticket = 3.

### 10.3 Fixes

**Aggregate each child before joining.** Pre-aggregate to the parent's grain in derived tables, then join
one-to-one:

```sql
SELECT c.name,
       coalesce(o.orders, 0)  AS orders,
       coalesce(t.tickets, 0) AS tickets
FROM customers c
LEFT JOIN (SELECT customer_id, count(*) AS orders  FROM orders          GROUP BY customer_id) o
       ON o.customer_id = c.customer_id
LEFT JOIN (SELECT customer_id, count(*) AS tickets FROM support_tickets GROUP BY customer_id) t
       ON t.customer_id = c.customer_id
WHERE c.customer_id IN (1, 2, 5, 8)
ORDER BY c.customer_id;
```

```text
     name     | orders | tickets 
--------------+--------+---------
 Alice Martin |      4 |       2
 Bruno Rossi  |      3 |       1
 Eva Novak    |      2 |       1
 Hugo Silva   |      0 |       0
(4 rows)
```

**Use correlated scalar subqueries** (one per child), which cannot fan out because each returns one value:

```sql
SELECT c.name,
       (SELECT count(*) FROM orders o          WHERE o.customer_id = c.customer_id) AS orders,
       (SELECT count(*) FROM support_tickets t WHERE t.customer_id = c.customer_id) AS tickets
FROM customers c
WHERE c.customer_id IN (1, 2, 5, 8)
ORDER BY c.customer_id;
```

```text
     name     | orders | tickets 
--------------+--------+---------
 Alice Martin |      4 |       2
 Bruno Rossi  |      3 |       1
 Eva Novak    |      2 |       1
 Hugo Silva   |      0 |       0
(4 rows)
```

Other tools: `EXISTS` instead of a join when you only need to filter (section 9), `LATERAL` subqueries that
aggregate per row (section 11), and CTEs that name each pre-aggregated piece (section 18).

### 10.4 Habits that prevent fan-out

- Before writing an aggregate, state the grain of the `FROM` clause in words: "one row per order item".
  Every measure you sum must live at that grain or be pre-aggregated to it.
- Know the cardinality of every join: many-to-one (to a lookup or parent by its primary key) never
  multiplies rows; one-to-many always can.
- A quick check: compare `count(*)` of the driving table with `count(*)` after the joins. If it grew and you
  did not expect it, you have fan-out.
- `count(DISTINCT pk)` is a symptom fix for counts only; for sums, restructure the query.
- Lookup tables that are supposed to be unique on the join key (codes, ranges) should have a unique or
  exclusion constraint; otherwise a duplicate entry fans out every query that uses them.

---

## 11. LATERAL joins and CROSS APPLY

A normal derived table (a subquery in `FROM`) is evaluated on its own: it cannot refer to other tables of the
same `FROM` clause. `LATERAL` (SQL:1999) lifts that restriction. A lateral subquery may reference columns of
the items to its left, and is logically evaluated **once per row** of those items, like a function call
that returns a table.

Without `LATERAL`, the reference is rejected, and PostgreSQL tells you exactly what to do:

```sql
SELECT c.name, o.order_id
FROM customers c
JOIN (SELECT * FROM orders o WHERE o.customer_id = c.customer_id ORDER BY ordered_at DESC LIMIT 1) o ON true;
```

```text
ERROR:  invalid reference to FROM-clause entry for table "c"
LINE 3: ...OIN (SELECT * FROM orders o WHERE o.customer_id = c.customer...
                                                             ^
DETAIL:  There is an entry for table "c", but it cannot be referenced from this part of the query.
HINT:  To reference that table, you must mark this subquery with LATERAL.
```

### 11.1 Top-N per group

The killer use case. "The latest order of each customer" is awkward with plain joins (you need the max date
and then a join back, which also breaks on ties). With `LATERAL` it is a subquery with `ORDER BY` and
`LIMIT`, run per customer:

```sql
SELECT c.name, last_o.order_id, last_o.ordered_at::date, last_o.status
FROM customers c
CROSS JOIN LATERAL (
    SELECT o.order_id, o.ordered_at, o.status
    FROM orders o
    WHERE o.customer_id = c.customer_id
    ORDER BY o.ordered_at DESC
    LIMIT 1
) AS last_o
ORDER BY c.customer_id;
```

```text
      name      | order_id | ordered_at |  status   
----------------+----------+------------+-----------
 Alice Martin   |       18 | 2026-11-20 | pending
 Bruno Rossi    |       15 | 2026-09-09 | paid
 Chiara Bianchi |       12 | 2026-07-07 | delivered
 David Smith    |       11 | 2026-06-18 | shipped
 Eva Novak      |       16 | 2026-10-12 | delivered
 Frank Müller   |       14 | 2026-08-21 | delivered
 Grace Lee      |       17 | 2026-10-30 | cancelled
 Ines García    |       13 | 2026-08-03 | pending
(8 rows)
```

`CROSS JOIN LATERAL` behaves like an inner join: customers for whom the subquery returns no row disappear.
To keep them, use `LEFT JOIN LATERAL ... ON true` (the `ON` clause is mandatory syntax for a left join; the
real condition is already inside the subquery):

```sql
SELECT c.name, last_o.order_id, last_o.ordered_at::date
FROM customers c
LEFT JOIN LATERAL (
    SELECT o.order_id, o.ordered_at
    FROM orders o
    WHERE o.customer_id = c.customer_id
    ORDER BY o.ordered_at DESC
    LIMIT 1
) AS last_o ON true
WHERE c.customer_id >= 7
ORDER BY c.customer_id;
```

```text
    name     | order_id | ordered_at 
-------------+----------+------------
 Grace Lee   |       17 | 2026-10-30
 Hugo Silva  |   (null) | (null)
 Ines García |       13 | 2026-08-03
 Jonas Berg  |   (null) | (null)
(4 rows)
```

`LIMIT 2` gives the top two per group. The two most expensive products of each category:

```sql
SELECT cat.name AS category, top.name AS product, top.price
FROM categories cat
CROSS JOIN LATERAL (
    SELECT p.name, p.price
    FROM products p
    WHERE p.category_id = cat.category_id
    ORDER BY p.price DESC
    LIMIT 2
) AS top
ORDER BY cat.name, top.price DESC;
```

```text
  category   |           product           |  price  
-------------+-----------------------------+---------
 Accessories | Mechanical Keyboard         |   89.00
 Accessories | USB-C Hub                   |   45.50
 Audio       | Noise-Cancelling Headphones |  249.00
 Audio       | Bluetooth Speaker           |   79.00
 Books       | Database Internals          |   54.99
 Books       | Learning SQL                |   39.99
 Home        | Desk Lamp                   |   35.00
 Kitchen     | Espresso Machine            |  399.00
 Kitchen     | Chef Knife                  |   59.00
 Laptops     | ProBook 16                  | 2199.00
 Laptops     | UltraBook 14                | 1299.00
(11 rows)
```

Electronics and Computers have no products of their own, so the cross lateral join drops them; Home has only
one product. The alternative is a window function (`row_number() OVER (PARTITION BY ...)` filtered to
`<= 2`), covered in [Window functions and CTEs](06-window-functions-and-ctes.md). Rule of thumb: `LATERAL`
with `LIMIT` wins when the outer side is small and there is an index on `(group key, sort key)`, because it
reads only N rows per group; the window function wins when you need most rows of most groups anyway.

### 11.2 Per-row aggregates without fan-out

A lateral subquery that aggregates returns exactly one row per outer row, so it cannot fan out:

```sql
SELECT o.order_id, t.items, t.total
FROM orders o
CROSS JOIN LATERAL (
    SELECT sum(oi.quantity) AS items, sum(oi.quantity * oi.unit_price) AS total
    FROM order_items oi WHERE oi.order_id = o.order_id
) AS t
WHERE o.customer_id = 1
ORDER BY o.order_id;
```

```text
 order_id | items |  total  
----------+-------+---------
        1 |     2 | 1328.90
        3 |     3 |  180.00
       10 |     1 |   39.99
       18 |     2 | 1388.00
(4 rows)
```

Unlike a scalar subquery in the select list (section 15), one lateral subquery can return several columns.

### 11.3 Naming a computed expression once

A lateral subquery with no `FROM` is a neat way to compute an expression once and reuse it by name in the
select list, `WHERE` and `ORDER BY`, where a column alias is not visible:

```sql
SELECT p.name, x.price_with_vat, x.price_with_vat - p.price AS vat
FROM products p
CROSS JOIN LATERAL (SELECT round(p.price * 1.22, 2) AS price_with_vat) AS x
WHERE p.category_id = 4
ORDER BY p.product_id;
```

```text
        name         | price_with_vat |  vat  
---------------------+----------------+-------
 Wireless Mouse      |          36.48 |  6.58
 Mechanical Keyboard |         108.58 | 19.58
 USB-C Hub           |          55.51 | 10.01
(3 rows)
```

### 11.4 Set-returning functions are implicitly lateral

In PostgreSQL, a function call in `FROM` may reference earlier `FROM` items without the `LATERAL` keyword.
Expanding each product's JSON attributes into rows:

```sql
SELECT p.sku, a.key, a.value
FROM products p, jsonb_each_text(p.attributes) AS a
WHERE p.sku IN ('ACC-001', 'KIT-003')
ORDER BY p.sku, a.key;
```

```text
   sku   |     key     | value 
---------+-------------+-------
 ACC-001 | brand       | Orbit
 ACC-001 | wireless    | true
 KIT-003 | brand       | Edge
 KIT-003 | diameter_cm | 28
(4 rows)
```

The same applies to `unnest()`, `generate_series()`, `json_table()` and friends. JSON functions are covered
in [JSON, arrays, full-text and special types](08-json-arrays-full-text-and-special-types.md).

### 11.5 Execution and support

A lateral join always runs as a nested loop: the planner cannot hash a subquery whose content depends on the
outer row. Each execution should therefore be cheap, typically an index lookup:

```sql
EXPLAIN (COSTS OFF)
SELECT c.name, last_o.order_id
FROM customers c
CROSS JOIN LATERAL (
    SELECT o.order_id FROM orders o
    WHERE o.customer_id = c.customer_id
    ORDER BY o.ordered_at DESC LIMIT 1) AS last_o;
```

```text
                             QUERY PLAN                              
---------------------------------------------------------------------
 Nested Loop
   ->  Seq Scan on customers c
   ->  Limit
         ->  Sort
               Sort Key: o.ordered_at DESC
               ->  Bitmap Heap Scan on orders o
                     Recheck Cond: (customer_id = c.customer_id)
                     ->  Bitmap Index Scan on orders_customer_id_idx
                           Index Cond: (customer_id = c.customer_id)
(9 rows)
```

An index on `orders (customer_id, ordered_at DESC)` would remove the sort and stop after the first index
entry; see [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md).

| Engine | Syntax |
|---|---|
| PostgreSQL 19 | `CROSS JOIN LATERAL (...)`, `LEFT JOIN LATERAL (...) ON true`, implicit for functions |
| MySQL 8.4 | `LATERAL` derived tables (since 8.0.14) |
| MariaDB 11.4 | not supported (syntax error); use a correlated subquery, a window function or a join to a grouped derived table |
| SQLite 3.55 | not supported; table-valued functions (`json_each`, `generate_series`) are implicitly correlated |
| SQL Server 2025 | `CROSS APPLY` / `OUTER APPLY` |
| Oracle 23ai | `LATERAL`, and also `CROSS APPLY` / `OUTER APPLY` |

MySQL 8.4 runs the left lateral example unchanged (its `DATETIME` column has no time zone, so no cast):

```sql
-- MySQL 8.4
SELECT c.name, last_o.order_id, last_o.ordered_at
FROM customers c
LEFT JOIN LATERAL (
    SELECT o.order_id, o.ordered_at
    FROM orders o
    WHERE o.customer_id = c.customer_id
    ORDER BY o.ordered_at DESC
    LIMIT 1
) AS last_o ON true
WHERE c.customer_id >= 7
ORDER BY c.customer_id;
```

```text
+--------------+----------+---------------------+
| name         | order_id | ordered_at          |
+--------------+----------+---------------------+
| Grace Lee    |       17 | 2026-10-30 09:45:00 |
| Hugo Silva   |     NULL | NULL                |
| Ines García  |       13 | 2026-08-03 10:00:00 |
| Jonas Berg   |     NULL | NULL                |
+--------------+----------+---------------------+
```

MariaDB 11.4 rejects the same statement:

```text
ERROR 1064 (42000) at line 1: You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near '(
    SELECT o.order_id, o.ordered_at
    FROM orders o
    WHERE o.customer_...' at line 3
```

SQLite 3.55 fails with `Parse error: near "SELECT": syntax error`, pointing just after the opening
parenthesis: it parsed `LATERAL` as the name of a table.

The SQL Server equivalent uses `APPLY`; `OUTER APPLY` is the `LEFT JOIN LATERAL ... ON true` form:

```sql
-- SQL Server 2025 (not run)
SELECT c.name, last_o.order_id, last_o.ordered_at
FROM customers AS c
OUTER APPLY (
    SELECT TOP (1) o.order_id, o.ordered_at
    FROM orders AS o
    WHERE o.customer_id = c.customer_id
    ORDER BY o.ordered_at DESC
) AS last_o;
```

---

## 12. Joining to VALUES and generated series

A join partner does not have to be a stored table. Two inline sources are especially useful: a `VALUES`
list (a literal table) and a generated series (a table of consecutive numbers or dates).

### 12.1 VALUES as an inline lookup table

`VALUES` in `FROM` needs an alias, and the column names go in the alias:

```sql
SELECT v.status, v.label, count(o.order_id) AS orders
FROM (VALUES ('pending', 'Awaiting payment'),
             ('paid', 'Paid, not shipped'),
             ('shipped', 'In transit'),
             ('delivered', 'Delivered'),
             ('cancelled', 'Cancelled')) AS v(status, label)
LEFT JOIN orders o ON o.status = v.status
GROUP BY v.status, v.label
ORDER BY orders DESC, v.status;
```

```text
  status   |       label       | orders 
-----------+-------------------+--------
 delivered | Delivered         |     10
 cancelled | Cancelled         |      2
 paid      | Paid, not shipped |      2
 pending   | Awaiting payment  |      2
 shipped   | In transit        |      2
(5 rows)
```

Driving a left join from the `VALUES` list guarantees every listed status appears, even with zero orders.
Another everyday use is checking a list of keys someone sent you against the database, and seeing which
ones do not exist:

```sql
SELECT v.sku, p.name, p.stock
FROM (VALUES ('LAP-001'), ('ACC-003'), ('XXX-999')) AS v(sku)
LEFT JOIN products p ON p.sku = v.sku;
```

```text
   sku   |     name     | stock  
---------+--------------+--------
 LAP-001 | UltraBook 14 |     12
 ACC-003 | USB-C Hub    |     80
 XXX-999 | (null)       | (null)
(3 rows)
```

Compare with `WHERE sku IN ('LAP-001', 'ACC-003', 'XXX-999')`, which can only show the keys that exist.

`VALUES` syntax differs between engines:

| Engine | Inline table with column names |
|---|---|
| PostgreSQL 19 | `(VALUES (1,'a'), (2,'b')) AS v(id, name)` |
| MySQL 8.4 | `(VALUES ROW(1,'a'), ROW(2,'b')) AS v(id, name)`; default names are `column_0`, `column_1`, ... |
| MariaDB 11.4 | `VALUES (1,'a'), (2,'b')` works, but the derived table cannot take a column list; use `WITH v(id, name) AS (VALUES ...)` |
| SQLite 3.55 | `(VALUES (1,'a'), (2,'b')) AS v`, columns are named `column1`, `column2`, ...; rename in a CTE: `WITH v(id, name) AS (VALUES ...)` |

MySQL 8.4 (note `ROW(...)`):

```sql
-- MySQL 8.4
SELECT v.sku, p.name, p.stock
FROM (VALUES ROW('LAP-001'), ROW('ACC-003'), ROW('XXX-999')) AS v(sku)
LEFT JOIN products p ON p.sku = v.sku;
```

```text
+---------+--------------+-------+
| sku     | name         | stock |
+---------+--------------+-------+
| LAP-001 | UltraBook 14 |    12 |
| ACC-003 | USB-C Hub    |    80 |
| XXX-999 | NULL         |  NULL |
+---------+--------------+-------+
```

MariaDB 11.4 rejects the column list after the alias (`... near '(sku)'`), but accepts the CTE form:

```sql
-- MariaDB 11.4
WITH v (sku) AS (VALUES ('LAP-001'), ('ACC-003'), ('XXX-999'))
SELECT v.sku, p.name, p.stock
FROM v LEFT JOIN products p ON p.sku = v.sku;
```

```text
+---------+--------------+-------+
| sku     | name         | stock |
+---------+--------------+-------+
| LAP-001 | UltraBook 14 |    12 |
| ACC-003 | USB-C Hub    |    80 |
| XXX-999 | NULL         |  NULL |
+---------+--------------+-------+
```

SQLite 3.55 (default column name `column1`):

```sql
-- SQLite 3.55
SELECT v.column1 AS sku, p.name, p.stock
FROM (VALUES ('LAP-001'), ('ACC-003'), ('XXX-999')) AS v
LEFT JOIN products p ON p.sku = v.column1;
```

```text
╭─────────┬──────────────┬───────╮
│   sku   │     name     │ stock │
╞═════════╪══════════════╪═══════╡
│ LAP-001 │ UltraBook 14 │    12 │
│ ACC-003 │ USB-C Hub    │    80 │
│ XXX-999 │ NULL         │ NULL  │
╰─────────┴──────────────┴───────╯
```

A `VALUES` list is also the cleanest way to build combinations with a cross join, mixed here with
`unnest()` of an array:

```sql
SELECT s.size, c.color, s.size || '-' || c.color AS variant
FROM (VALUES ('S'), ('M'), ('L')) AS s(size)
CROSS JOIN unnest(ARRAY['red', 'black']) AS c(color)
ORDER BY c.color, s.size;
```

```text
 size | color | variant 
------+-------+---------
 L    | black | L-black
 M    | black | M-black
 S    | black | S-black
 L    | red   | L-red
 M    | red   | M-red
 S    | red   | S-red
(6 rows)
```

### 12.2 Generated series: filling the gaps

Reports by day or month have a classic problem: a period with no data produces no row, so the chart skips
it. The fix is to generate every period and left-join the facts to it. PostgreSQL's `generate_series()`
works with integers, numerics and timestamps:

```sql
SELECT m.month::date AS month,
       count(o.order_id) AS orders
FROM generate_series(timestamptz '2026-01-01', '2026-12-01', interval '1 month') AS m(month)
LEFT JOIN orders o
       ON o.ordered_at >= m.month AND o.ordered_at < m.month + interval '1 month'
GROUP BY m.month
ORDER BY m.month;
```

```text
   month    | orders 
------------+--------
 2026-01-01 |      2
 2026-02-01 |      2
 2026-03-01 |      2
 2026-04-01 |      2
 2026-05-01 |      1
 2026-06-01 |      2
 2026-07-01 |      1
 2026-08-01 |      2
 2026-09-01 |      1
 2026-10-01 |      2
 2026-11-01 |      1
 2026-12-01 |      0
(12 rows)
```

December appears with 0. Note the join condition is a half-open range on the raw timestamp
(`>= start AND < start + 1 month`) rather than `date_trunc('month', o.ordered_at) = m.month`: the range form
lets an index on `ordered_at` be used. Day by day works the same way:

```sql
SELECT d.day::date, count(o.order_id) AS orders
FROM generate_series(date '2026-10-26', date '2026-11-01', interval '1 day') AS d(day)
LEFT JOIN orders o ON o.ordered_at::date = d.day::date
GROUP BY d.day ORDER BY d.day;
```

```text
    day     | orders 
------------+--------
 2026-10-26 |      0
 2026-10-27 |      0
 2026-10-28 |      0
 2026-10-29 |      0
 2026-10-30 |      1
 2026-10-31 |      0
 2026-11-01 |      0
(7 rows)
```

A series of integers finds gaps in a key sequence. The shop has none, so this example deletes two orders
inside a transaction and rolls back (`order_items` rows go with them through `ON DELETE CASCADE`, and come
back with the rollback):

```sql
BEGIN;
DELETE FROM orders WHERE order_id IN (5, 11);
SELECT g.id AS missing_order_id
FROM generate_series(1, (SELECT max(order_id) FROM orders)) AS g(id)
LEFT JOIN orders o ON o.order_id = g.id
WHERE o.order_id IS NULL
ORDER BY g.id;
ROLLBACK;
```

```text
 missing_order_id 
------------------
                5
               11
(2 rows)
```

Other engines generate series differently:

| Engine | Series source |
|---|---|
| PostgreSQL 19 | `generate_series(start, stop [, step])` for int, numeric, timestamp, timestamptz |
| MySQL 8.4 | recursive CTE (`WITH RECURSIVE`); no built-in series function |
| MariaDB 11.4 | Sequence engine tables `seq_1_to_10`, `seq_0_to_100_step_5`; or a recursive CTE |
| SQLite 3.55 | `generate_series(start, stop [, step])` table-valued function, column `value` (built into the CLI; an extension in other builds) |
| SQL Server 2025 | `GENERATE_SERIES(start, stop [, step])` (numbers only) |

MySQL 8.4, months via a recursive CTE (recursive CTEs are explained in
[Window functions and CTEs](06-window-functions-and-ctes.md)):

```sql
-- MySQL 8.4 (MariaDB 11.4 runs it too)
WITH RECURSIVE months (month_start) AS (
    SELECT DATE '2026-01-01'
    UNION ALL
    SELECT month_start + INTERVAL 1 MONTH FROM months WHERE month_start < '2026-12-01'
)
SELECT m.month_start, count(o.order_id) AS orders
FROM months m
LEFT JOIN orders o
       ON o.ordered_at >= m.month_start AND o.ordered_at < m.month_start + INTERVAL 1 MONTH
GROUP BY m.month_start
ORDER BY m.month_start;
```

```text
+-------------+--------+
| month_start | orders |
+-------------+--------+
| 2026-01-01  |      2 |
| 2026-02-01  |      2 |
| 2026-03-01  |      2 |
| 2026-04-01  |      2 |
| 2026-05-01  |      1 |
| 2026-06-01  |      2 |
| 2026-07-01  |      1 |
| 2026-08-01  |      2 |
| 2026-09-01  |      1 |
| 2026-10-01  |      2 |
| 2026-11-01  |      1 |
| 2026-12-01  |      0 |
+-------------+--------+
```

MariaDB 11.4's Sequence engine:

```sql
-- MariaDB 11.4
SELECT DATE '2026-01-01' + INTERVAL s.seq MONTH AS month_start FROM seq_0_to_11 s LIMIT 3;
```

```text
+-------------+
| month_start |
+-------------+
| 2026-01-01  |
| 2026-02-01  |
| 2026-03-01  |
+-------------+
```

SQLite 3.55 (dates are stored as ISO text in the SQLite version of the shop, so text comparison works):

```sql
-- SQLite 3.55
SELECT date('2026-01-01', '+' || s.value || ' months') AS month_start,
       count(o.order_id) AS orders
FROM generate_series(0, 11) AS s
LEFT JOIN orders o
       ON o.ordered_at >= date('2026-01-01', '+' || s.value || ' months')
      AND o.ordered_at <  date('2026-01-01', '+' || (s.value + 1) || ' months')
GROUP BY s.value
ORDER BY s.value;
```

```text
╭─────────────┬────────╮
│ month_start │ orders │
╞═════════════╪════════╡
│ 2026-01-01  │      2 │
│ 2026-02-01  │      2 │
│ 2026-03-01  │      2 │
│ 2026-04-01  │      2 │
│ 2026-05-01  │      1 │
│ 2026-06-01  │      2 │
│ 2026-07-01  │      1 │
│ 2026-08-01  │      2 │
│ 2026-09-01  │      1 │
│ 2026-10-01  │      2 │
│ 2026-11-01  │      1 │
│ 2026-12-01  │      0 │
╰─────────────┴────────╯
```

---

## 13. How the planner executes joins

SQL says what the result is, not how to compute it. For each join the planner picks one of three physical
algorithms (and, for multi-table queries, the order in which to join). This section is a short orientation;
reading plans in depth, statistics and indexing are in
[Indexes, query planning and performance](10-indexes-query-planning-and-performance.md).

| Algorithm | How it works | Good when | Needs |
|---|---|---|---|
| Nested loop | for each outer row, look up matching inner rows (ideally with an index) | outer side small, inner side indexed; also the only option for arbitrary non-equi conditions and LATERAL | nothing |
| Hash join | build a hash table on the smaller input, probe it with each row of the other | large unsorted inputs, equality conditions | at least one `=` condition; memory (`work_mem` in PostgreSQL) |
| Merge join | sort both inputs on the join key (or read them in order from an index), walk them in step | inputs already sorted, very large inputs | sortable equality condition |

The same query, with the planner's favourite algorithm switched off step by step (the `enable_*` settings
exist for exactly this kind of experiment, not for production):

```sql
EXPLAIN (COSTS OFF)
SELECT c.name, o.order_id FROM customers c JOIN orders o ON o.customer_id = c.customer_id;
```

```text
                  QUERY PLAN                  
----------------------------------------------
 Hash Join
   Hash Cond: (o.customer_id = c.customer_id)
   ->  Seq Scan on orders o
   ->  Hash
         ->  Seq Scan on customers c
(5 rows)
```

```sql
SET enable_hashjoin = off;
EXPLAIN (COSTS OFF)
SELECT c.name, o.order_id FROM customers c JOIN orders o ON o.customer_id = c.customer_id;
```

```text
                        QUERY PLAN                         
-----------------------------------------------------------
 Merge Join
   Merge Cond: (o.customer_id = c.customer_id)
   ->  Index Scan using orders_customer_id_idx on orders o
   ->  Sort
         Sort Key: c.customer_id
         ->  Seq Scan on customers c
(6 rows)
```

```sql
SET enable_mergejoin = off;
EXPLAIN (COSTS OFF)
SELECT c.name, o.order_id FROM customers c JOIN orders o ON o.customer_id = c.customer_id;
RESET enable_hashjoin;
RESET enable_mergejoin;
```

```text
                        QUERY PLAN                         
-----------------------------------------------------------
 Nested Loop
   ->  Seq Scan on customers c
   ->  Index Scan using orders_customer_id_idx on orders o
         Index Cond: (customer_id = c.customer_id)
(4 rows)
```

When one side is a single row (a lookup by primary key), a nested loop with index lookups is the natural
plan:

```sql
EXPLAIN (COSTS OFF)
SELECT o.order_id, c.name FROM orders o JOIN customers c ON c.customer_id = o.customer_id WHERE o.order_id = 7;
```

```text
                      QUERY PLAN                      
------------------------------------------------------
 Nested Loop
   ->  Index Scan using orders_pkey on orders o
         Index Cond: (order_id = 7)
   ->  Index Scan using customers_pkey on customers c
         Index Cond: (customer_id = o.customer_id)
(5 rows)
```

And a join on inequalities only (the price bands of section 8) can only be a nested loop that tests every
pair:

```sql
EXPLAIN (COSTS OFF)
SELECT p.name, b.band FROM products p
JOIN price_bands b ON p.price >= b.min_price AND (p.price < b.max_price OR b.max_price IS NULL);
```

```text
                                            QUERY PLAN                                            
--------------------------------------------------------------------------------------------------
 Nested Loop
   Join Filter: ((p.price >= b.min_price) AND ((p.price < b.max_price) OR (b.max_price IS NULL)))
   ->  Seq Scan on price_bands b
   ->  Materialize
         ->  Seq Scan on products p
(5 rows)
```

Engine notes:

- **MySQL 8.4** has nested loop joins (with index lookups, "batched key access" variants) and, since 8.0.18,
  hash joins; it has no merge join. `EXPLAIN FORMAT=TREE` shows which (cost figures vary between runs):

  ```sql
  -- MySQL 8.4
  EXPLAIN FORMAT=TREE
  SELECT p.name, oi.quantity FROM products p JOIN order_items oi ON oi.unit_price = p.price;
  ```

  ```text
  -> Inner hash join (oi.unit_price = p.price)  (cost=48.5 rows=46.5)
      -> Table scan on oi  (cost=0.0381 rows=31)
      -> Hash
          -> Table scan on p  (cost=1.75 rows=15)
  ```

- **MariaDB 11.4** uses nested loops with join buffers ("block nested loop", "hashed join buffer" with
  `join_cache_level`); there is no `FORMAT=TREE` (use `EXPLAIN FORMAT=JSON` or `ANALYZE`).
- **SQLite 3.55** uses nested loops only, and builds automatic temporary indexes when that helps; its
  `EXPLAIN QUERY PLAN` shows the loop order.

What this means for writing joins:

- Index the foreign-key columns you join on (`orders.customer_id`, `order_items.product_id`). PostgreSQL
  does not create those indexes automatically; the shop schema creates them explicitly.
- Join on columns of the same type. A join of `integer` to `text` (or `varchar` to a differently-collated
  `varchar` in MySQL) forces a conversion on every row and usually prevents index use.
- Wrapping the join column in a function (`ON lower(a.email) = lower(b.email)`) also prevents a plain index
  from being used, unless an expression index exists.
- The textual order of inner joins does not matter; PostgreSQL searches join orders exhaustively up to
  `join_collapse_limit` (8) tables and with a genetic algorithm beyond `geqo_threshold` (12).

---

## 14. Set operations: UNION, INTERSECT, EXCEPT

Joins combine rows side by side (more columns). Set operations stack two query results on top of each other
(same columns, more or fewer rows):

```
   JOIN                         UNION
  +---+---+   +---+---+        +---+---+
  | A | B | + | C | D |        | A | B |   query 1
  +---+---+   +---+---+        +---+---+
      = +---+---+---+---+      | A | B |   query 2
        | A | B | C | D |      +---+---+
        +---+---+---+---+
```

| Operator | Result | Duplicates |
|---|---|---|
| `UNION` | rows in either input | removed |
| `UNION ALL` | all rows of both inputs | kept |
| `INTERSECT` | rows in both inputs | removed |
| `INTERSECT ALL` | rows in both, `min(m, n)` copies of a row appearing m and n times | kept by count |
| `EXCEPT` | rows of the first input not in the second | removed |
| `EXCEPT ALL` | `max(m - n, 0)` copies | kept by count |

(Oracle spells `EXCEPT` as `MINUS`; Oracle 23ai accepts both.)

### 14.1 UNION vs UNION ALL

```sql
SELECT country FROM customers WHERE customer_id <= 4
UNION
SELECT country FROM customers WHERE customer_id BETWEEN 2 AND 5
ORDER BY country;
```

```text
 country 
---------
 CZ
 FR
 GB
 IT
(4 rows)
```

```sql
SELECT country FROM customers WHERE customer_id <= 4
UNION ALL
SELECT country FROM customers WHERE customer_id BETWEEN 2 AND 5
ORDER BY country;
```

```text
 country 
---------
 CZ
 FR
 GB
 GB
 IT
 IT
 IT
 IT
(8 rows)
```

`UNION` removes duplicates **across and within** both inputs: it is `UNION ALL` followed by `DISTINCT`, and
that de-duplication costs a sort or a hash over the whole result. Use `UNION ALL` whenever duplicates are
impossible (the branches select disjoint rows) or wanted. Writing `UNION` by habit is a common, silent
performance cost.

### 14.2 INTERSECT and EXCEPT

Products ordered both before and after 1 June 2026:

```sql
SELECT oi.product_id FROM order_items oi JOIN orders o USING (order_id)
WHERE o.ordered_at < '2026-06-01'
INTERSECT
SELECT oi.product_id FROM order_items oi JOIN orders o USING (order_id)
WHERE o.ordered_at >= '2026-06-01'
ORDER BY product_id;
```

```text
 product_id 
------------
          1
          2
          5
          6
          7
          8
          9
         11
         12
         13
         14
(11 rows)
```

Products ordered before June but never after:

```sql
SELECT oi.product_id FROM order_items oi JOIN orders o USING (order_id)
WHERE o.ordered_at < '2026-06-01'
EXCEPT
SELECT oi.product_id FROM order_items oi JOIN orders o USING (order_id)
WHERE o.ordered_at >= '2026-06-01'
ORDER BY product_id;
```

```text
 product_id 
------------
          4
         10
         15
(3 rows)
```

`INTERSECT` is a semi-join and `EXCEPT` an anti-join, restricted to whole rows of the selected columns. They
are concise when you compare key lists, and they have one semantic difference from `=`-based joins: **set
operations treat NULLs as equal** (they use "is not distinct from" comparison, like `DISTINCT` and
`GROUP BY`).

### 14.3 The ALL variants, with NULLs

`bag1` holds `1, 1, 1, 2, 3, NULL, NULL` and `bag2` holds `1, 1, 3, 4, NULL`.

```sql
SELECT x FROM bag1 UNION     SELECT x FROM bag2 ORDER BY x;
```

```text
   x    
--------
      1
      2
      3
      4
 (null)
(5 rows)
```

```sql
SELECT x FROM bag1 INTERSECT SELECT x FROM bag2 ORDER BY x;
```

```text
   x    
--------
      1
      3
 (null)
(3 rows)
```

NULL is in the intersection: the set operators matched the NULL of `bag1` with the NULL of `bag2`, which a
join with `ON bag1.x = bag2.x` would never do.

```sql
SELECT x FROM bag1 INTERSECT ALL SELECT x FROM bag2 ORDER BY x;
```

```text
   x    
--------
      1
      1
      3
 (null)
(4 rows)
```

`1` appears three times in `bag1` and twice in `bag2`, so `min(3, 2) = 2` copies; NULL `min(2, 1) = 1`.

```sql
SELECT x FROM bag1 EXCEPT    SELECT x FROM bag2 ORDER BY x;
```

```text
 x 
---
 2
(1 row)
```

```sql
SELECT x FROM bag1 EXCEPT ALL SELECT x FROM bag2 ORDER BY x;
```

```text
   x    
--------
      1
      2
 (null)
(3 rows)
```

`EXCEPT ALL` subtracts counts: `1` survives once (3 - 2), `2` once (1 - 0), `3` zero times (1 - 1), NULL
once (2 - 1).

```
 value   bag1  bag2   UNION  UNION ALL  INTERSECT  INTERSECT ALL  EXCEPT  EXCEPT ALL
   1       3     2      1        5          1            2           0         1
   2       1     0      1        1          0            0           1         1
   3       1     1      1        2          1            1           0         0
   4       0     1      1        1          0            0           0         0
  NULL     2     1      1        3          1            1           0         1
```

### 14.4 Column matching rules

Set operations match columns **by position, not by name**. The inputs must have the same number of columns,
and each column pair must have compatible types:

```sql
SELECT customer_id FROM customers UNION SELECT employee_id, name FROM employees;
```

```text
ERROR:  each UNION query must have the same number of columns
LINE 1: SELECT customer_id FROM customers UNION SELECT employee_id, ...
                                                       ^
```

```sql
SELECT customer_id, name FROM customers UNION SELECT name, employee_id FROM employees;
```

```text
ERROR:  UNION types integer and text cannot be matched
LINE 1: ...ECT customer_id, name FROM customers UNION SELECT name, empl...
                                                             ^
```

MySQL, MariaDB and SQLite do not reject the swapped columns; they silently convert. MySQL 8.4 turns the
first column into a string, so it then sorts as text:

```sql
-- MySQL 8.4
SELECT customer_id, name FROM customers UNION SELECT name, employee_id FROM employees ORDER BY customer_id LIMIT 3;
```

```text
+-------------+--------------+
| customer_id | name         |
+-------------+--------------+
| 1           | Alice Martin |
| 10          | Jonas Berg   |
| 2           | Bruno Rossi  |
+-------------+--------------+
```

Positional matching also means **compatible types are not enough to catch a mistake**: swapping two text
columns (`name, city` vs `city, name`) is accepted everywhere. List the columns explicitly in every branch,
never `SELECT *`.

The result's column names come from the **first** branch, and the result type is the common type of each
column pair (PostgreSQL resolves it with the same rules as `CASE`; an untyped NULL takes the type of the
other branches):

```sql
SELECT 1 AS n, 'x' AS label UNION ALL SELECT 2.5, 'y';
```

```text
  n  | label 
-----+-------
   1 | x
 2.5 | y
(2 rows)
```

A constant column is a common way to tag where each row came from:

```sql
SELECT name AS who, 'customer' AS kind FROM customers WHERE customer_id <= 2
UNION ALL
SELECT name, 'employee' FROM employees WHERE employee_id <= 2
ORDER BY kind, who;
```

```text
     who      |   kind   
--------------+----------
 Alice Martin | customer
 Bruno Rossi  | customer
 Marco Greco  | employee
 Sofia Conti  | employee
(4 rows)
```

### 14.5 ORDER BY, LIMIT and precedence

A trailing `ORDER BY` / `LIMIT` applies to the **whole** set operation, and in PostgreSQL may only reference
output column names (or positions), which come from the first branch:

```sql
SELECT name AS who FROM customers UNION ALL SELECT name FROM employees ORDER BY name;
```

```text
ERROR:  column "name" does not exist
LINE 1: ...ustomers UNION ALL SELECT name FROM employees ORDER BY name;
                                                                  ^
DETAIL:  There is a column named "name" in table "unnamed_subquery", but it cannot be referenced from this part of the query.
```

```sql
SELECT name AS who FROM customers UNION ALL SELECT name FROM employees ORDER BY upper(who);
```

```text
ERROR:  invalid UNION/INTERSECT/EXCEPT ORDER BY clause
LINE 1: ...ers UNION ALL SELECT name FROM employees ORDER BY upper(who)...
                                                             ^
DETAIL:  Only result column names can be used, not expressions or functions.
HINT:  Add the expression/function to every SELECT, or move the UNION into a FROM clause.
```

`ORDER BY who` works. To sort by an expression, wrap the set operation in a derived table:
`SELECT * FROM (... UNION ALL ...) u ORDER BY upper(who)`. MySQL and MariaDB also reject `ORDER BY name`
here (`Unknown column 'name' in 'order clause'`); SQLite accepts it.

To sort or limit **one branch**, put that branch in parentheses:

```sql
(SELECT name, price FROM products WHERE category_id = 3 ORDER BY price DESC LIMIT 1)
UNION ALL
(SELECT name, price FROM products WHERE category_id = 8 ORDER BY price DESC LIMIT 1)
ORDER BY price;
```

```text
        name        |  price  
--------------------+---------
 Database Internals |   54.99
 ProBook 16         | 2199.00
(2 rows)
```

Without the parentheses it is a syntax error (`syntax error at or near "UNION"`). MySQL 8.4 and MariaDB
11.4 accept the parenthesised form with the same result. SQLite does not accept parenthesised branches;
wrap each branch in a subquery instead:
`SELECT * FROM (SELECT ... ORDER BY price DESC LIMIT 1) UNION ALL SELECT * FROM (SELECT ... LIMIT 1)`.

**Precedence.** In the standard, `INTERSECT` binds more tightly than `UNION` and `EXCEPT`, which are
evaluated left to right. PostgreSQL, MySQL 8.4 and MariaDB 11.4 follow this; **SQLite evaluates all set
operators strictly left to right**:

```sql
SELECT 1 UNION SELECT 2 INTERSECT SELECT 3;
```

```text
 ?column? 
----------
        1
(1 row)
```

That is `1 UNION (2 INTERSECT 3)` = `1 UNION (empty)` = `{1}`. MySQL 8.4 and MariaDB 11.4 also return `1`.
SQLite 3.55 computes `(1 UNION 2) INTERSECT 3` and returns an empty result:

```sql
-- SQLite 3.55
SELECT 1 UNION SELECT 2 INTERSECT SELECT 3;
```

```text
╭───╮
│ 1 │
╘═══╛
```

(The header line with no rows below it.) PostgreSQL gives the same empty answer when you write the
parentheses yourself:

```sql
(SELECT 1 UNION SELECT 2) INTERSECT SELECT 3;
```

```text
 ?column? 
----------
(0 rows)
```

`UNION` and `EXCEPT` have equal precedence and associate left to right, so `A EXCEPT B UNION C` is
`(A EXCEPT B) UNION C`:

```sql
SELECT x FROM bag1 EXCEPT SELECT x FROM bag2 UNION SELECT 9 ORDER BY 1;
```

```text
 x 
---
 2
 9
(2 rows)
```

Whenever you mix operators, write the parentheses; it costs nothing and makes the query portable.

### 14.6 Dialect support

| Feature | PostgreSQL 19 | MySQL 8.4 | MariaDB 11.4 | SQLite 3.55 |
|---|---|---|---|---|
| `UNION [ALL]` | yes | yes | yes | yes |
| `INTERSECT`, `EXCEPT` | yes | yes (since 8.0.31) | yes (since 10.3) | yes |
| `INTERSECT ALL`, `EXCEPT ALL` | yes | yes (since 8.0.31) | yes (since 10.5) | **no** (syntax error) |
| `INTERSECT` binds tighter than `UNION` | yes | yes | yes | **no**, left to right |
| parenthesised branches with own `ORDER BY`/`LIMIT` | yes | yes | yes | no (use subqueries) |
| mismatched column types | error | silent conversion | silent conversion | allowed (dynamic typing) |
| `MINUS` synonym | no | no | yes (Oracle mode) | no |

SQLite's error for the `ALL` variants:

```text
Parse error near line 4: near "ALL": syntax error
  SELECT x FROM bag1 INTERSECT ALL SELECT x FROM bag2 ORDER BY x;
                 error here ---^
```

MySQL 8.4 and MariaDB 11.4 return the same rows as PostgreSQL for the `ALL` variants, but sort NULL first
(PostgreSQL sorts NULL last in ascending order):

```sql
-- MySQL 8.4 (MariaDB 11.4 identical)
SELECT x FROM bag1 EXCEPT ALL SELECT x FROM bag2 ORDER BY x;
```

```text
+------+
| x    |
+------+
| NULL |
|    1 |
|    2 |
+------+
```

---

## 15. Subqueries: scalar, row and table

A subquery is a `SELECT` nested inside another statement. Subqueries are classified by **shape** (what they
return) and by **dependency** (whether they refer to the outer query):

| Shape | Returns | Where it can appear | Example |
|---|---|---|---|
| Scalar | one column, at most one row | anywhere an expression can: `SELECT`, `WHERE`, `HAVING`, `ORDER BY`, `SET` | `(SELECT avg(price) FROM products)` |
| Row | one row, several columns | compared with a row constructor | `(a, b) = (SELECT x, y ...)` |
| Table | any number of rows and columns | `FROM` (derived table), `IN`, `EXISTS`, `ANY`/`ALL` | `FROM (SELECT ...) AS t` |

| Dependency | Meaning | Logical evaluation |
|---|---|---|
| Uncorrelated | self-contained, no reference to outer columns | once |
| Correlated | references columns of the outer query | once per outer row (the planner may rewrite it) |

### 15.1 Scalar subqueries

An uncorrelated scalar subquery is computed once and used like a constant. Products more expensive than the
average, with the average shown:

```sql
SELECT name, price, (SELECT round(avg(price), 2) FROM products) AS avg_price
FROM products WHERE price > (SELECT avg(price) FROM products) ORDER BY price DESC;
```

```text
       name       |  price  | avg_price 
------------------+---------+-----------
 ProBook 16       | 2199.00 |    352.46
 UltraBook 14     | 1299.00 |    352.46
 StudentBook 13   |  649.00 |    352.46
 Espresso Machine |  399.00 |    352.46
(4 rows)
```

PostgreSQL shows a computed-once subquery as an `InitPlan` in the plan:

```sql
EXPLAIN (COSTS OFF)
SELECT name FROM products WHERE price > (SELECT avg(price) FROM products);
```

```text
                  QUERY PLAN                   
-----------------------------------------------
 Seq Scan on products
   Filter: (price > (InitPlan expr_1).col1)
   InitPlan expr_1
     ->  Aggregate
           ->  Seq Scan on products products_1
(5 rows)
```

The rules for scalar subqueries:

- **No row: the value is NULL**, not an error:

  ```sql
  SELECT (SELECT name FROM customers WHERE customer_id = 99) AS nobody;
  ```

  ```text
   nobody 
  --------
   (null)
  (1 row)
  ```

- **More than one row: a run-time error** in PostgreSQL, MySQL and MariaDB. It only fails when the data
  actually produces two rows, so a query can work for months and then break:

  ```sql
  SELECT (SELECT name FROM customers WHERE country = 'IT') AS two_rows;
  ```

  ```text
  ERROR:  more than one row returned by a subquery used as an expression
  ```

  MySQL 8.4 and MariaDB 11.4: `ERROR 1242 (21000): Subquery returns more than 1 row`. **SQLite silently
  takes the first row**, which hides the bug:

  ```sql
  -- SQLite 3.55
  SELECT (SELECT name FROM customers WHERE country = 'IT') AS two_rows;
  ```

  ```text
  ╭─────────────╮
  │  two_rows   │
  ╞═════════════╡
  │ Bruno Rossi │
  ╰─────────────╯
  ```

  Guarantee a single row by construction: an aggregate without `GROUP BY` (always exactly one row), a
  lookup on a unique key, or an explicit `ORDER BY ... LIMIT 1` when "any one of them" is really what you
  mean.

- **More than one column: an error** (use a row subquery, a `LATERAL` join, or a join):

  ```sql
  SELECT (SELECT name, city FROM customers WHERE customer_id = 1);
  ```

  ```text
  ERROR:  subquery must return only one column
  LINE 1: SELECT (SELECT name, city FROM customers WHERE customer_id =...
                 ^
  ```

### 15.2 Row subqueries and row constructors

A row subquery returns one row of several columns and is compared with a row constructor `(a, b)`. The
latest order of customer 2, by matching the pair `(customer_id, ordered_at)`:

```sql
SELECT order_id, customer_id, ordered_at
FROM orders
WHERE (customer_id, ordered_at) = (SELECT customer_id, max(ordered_at) FROM orders WHERE customer_id = 2 GROUP BY customer_id);
```

```text
 order_id | customer_id |       ordered_at       
----------+-------------+------------------------
       15 |           2 | 2026-09-09 08:20:00+00
(1 row)
```

Row constructors also work with `IN` and a multi-row subquery. Cancelled orders of Italian or American
customers:

```sql
SELECT order_id, customer_id, status
FROM orders
WHERE (customer_id, status) IN (SELECT customer_id, 'cancelled' FROM customers WHERE country IN ('IT','US'))
ORDER BY order_id;
```

```text
 order_id | customer_id |  status   
----------+-------------+-----------
        4 |           3 | cancelled
       17 |           7 | cancelled
(2 rows)
```

Row comparison is supported by PostgreSQL, MySQL, MariaDB and SQLite (3.15+). SQL Server does not support
row constructors in comparisons; use `EXISTS` with the columns compared one by one.

### 15.3 Table subqueries in FROM (derived tables)

A subquery in `FROM` is a **derived table**: a temporary, unnamed result that the outer query treats like any
table. It is how you filter on the result of an aggregate without `HAVING`, or stack one aggregation on top
of another:

```sql
SELECT t.status, t.n
FROM (SELECT status, count(*) AS n FROM orders GROUP BY status) AS t
WHERE t.n >= 3
ORDER BY t.n DESC;
```

```text
  status   | n  
-----------+----
 delivered | 10
(1 row)
```

Aliasing the derived table was mandatory in PostgreSQL before version 16 and is still mandatory in MySQL and
MariaDB. PostgreSQL 16+ and SQLite accept a derived table without an alias:

```sql
SELECT count(*) FROM (SELECT DISTINCT country FROM customers);
```

```text
 count 
-------
     9
(1 row)
```

MySQL 8.4: `ERROR 1248 (42000): Every derived table must have its own alias`; MariaDB 11.4 reports a plain
syntax error. Always alias derived tables; it costs nothing and is portable.

The planner usually does not compute a simple derived table separately: it **inlines** (flattens) it into
the outer query, so a derived table is mainly a readability tool, not a performance barrier. A derived table
that contains `GROUP BY`, aggregates, `DISTINCT` or `LIMIT` cannot be flattened and is evaluated as its own
plan step, although PostgreSQL can still push simple outer conditions down into it.

### 15.4 Where subqueries can appear

Every clause can host a subquery. A summary with one example each:

| Clause | Form | Example in this guide |
|---|---|---|
| `SELECT` list | correlated or uncorrelated scalar | last order date per customer (15.5) |
| `FROM` | derived table, `LATERAL` subquery | section 11, 15.3 |
| `JOIN ... ON` | scalar or `EXISTS` in the condition | rarely needed; prefer joining a derived table |
| `WHERE` | scalar comparison, `IN`, `EXISTS`, `ANY`/`ALL` | sections 9 and 16 |
| `HAVING` | scalar comparison against an aggregate | below |
| `ORDER BY` | scalar | `ORDER BY (SELECT count(*) FROM orders o WHERE o.customer_id = c.customer_id) DESC` |
| `INSERT ... SELECT`, `UPDATE ... SET`, `DELETE ... WHERE` | all of the above | see [Modifying data](07-modifying-data.md) |

A subquery in `HAVING`: customers whose total spending (excluding cancelled orders) exceeds the average order
value. The inner subquery itself contains a derived table that first computes each order's total:

```sql
SELECT o.customer_id, sum(oi.quantity * oi.unit_price) AS spent
FROM orders o JOIN order_items oi USING (order_id)
WHERE o.status <> 'cancelled'
GROUP BY o.customer_id
HAVING sum(oi.quantity * oi.unit_price) > (
    SELECT avg(t.total) FROM (
        SELECT sum(quantity * unit_price) AS total FROM order_items GROUP BY order_id) AS t)
ORDER BY spent DESC;
```

```text
 customer_id |  spent  
-------------+---------
           1 | 2936.89
           4 | 2580.50
           2 | 1728.27
           5 |  924.00
(4 rows)
```

### 15.5 Correlated subqueries

A correlated subquery references a column of the outer query (`c.customer_id` below), so its value differs
per outer row:

```sql
SELECT c.name,
       (SELECT max(o.ordered_at)::date FROM orders o WHERE o.customer_id = c.customer_id) AS last_order
FROM customers c
ORDER BY c.customer_id;
```

```text
      name      | last_order 
----------------+------------
 Alice Martin   | 2026-11-20
 Bruno Rossi    | 2026-09-09
 Chiara Bianchi | 2026-07-07
 David Smith    | 2026-06-18
 Eva Novak      | 2026-10-12
 Frank Müller   | 2026-08-21
 Grace Lee      | 2026-10-30
 Hugo Silva     | (null)
 Ines García    | 2026-08-03
 Jonas Berg     | (null)
(10 rows)
```

A correlated subquery in the select list behaves like a `LEFT JOIN` to an aggregate: every outer row is
kept, and customers without orders get NULL (from `max` over zero rows). With `count(*)` instead of `max`
they would get 0, because `count` over zero rows is 0, not NULL.

In `WHERE`, correlation answers "compared with its own group" questions. Products priced above the average
of their own category:

```sql
SELECT p.name, p.category_id, p.price
FROM products p
WHERE p.price > (SELECT avg(p2.price) FROM products p2 WHERE p2.category_id = p.category_id)
ORDER BY p.category_id, p.price;
```

```text
            name             | category_id |  price  
-----------------------------+-------------+---------
 ProBook 16                  |           3 | 2199.00
 Mechanical Keyboard         |           4 |   89.00
 Noise-Cancelling Headphones |           5 |  249.00
 Espresso Machine            |           7 |  399.00
 Learning SQL                |           8 |   39.99
 Database Internals          |           8 |   54.99
(6 rows)
```

The aliases `p` and `p2` are essential here: the subquery reads the same table, and an unqualified
`category_id` inside it would refer to the inner table (the nearest scope), turning the condition into
`p2.category_id = p2.category_id`, always true.

### 15.6 Name resolution: the outer-reference trap

Inside a subquery, an unqualified column name is looked up in the subquery's own tables first, then in the
outer query. If the inner table has no such column, the name silently binds to the outer one. `employees`
has no `customer_id` column, yet this runs:

```sql
SELECT count(*) FROM customers
WHERE customer_id IN (SELECT customer_id FROM employees);
```

```text
 count 
-------
    10
(1 row)
```

The subquery became `SELECT customers.customer_id FROM employees`: for each customer, a list of 12 copies of
their own id, so `IN` is always true and every customer is returned. Compare with the intended table:

```sql
SELECT count(*) FROM customers
WHERE customer_id IN (SELECT customer_id FROM support_tickets);
```

```text
 count 
-------
     3
(1 row)
```

This is standard behaviour in every engine, and it is dangerous inside `DELETE ... WHERE id IN (SELECT id
FROM wrong_table)`. Qualifying the inner column turns the mistake into an error:

```sql
SELECT count(*) FROM customers
WHERE customer_id IN (SELECT e.customer_id FROM employees e);
```

```text
ERROR:  column e.customer_id does not exist
LINE 2: WHERE customer_id IN (SELECT e.customer_id FROM employees e)...
                                     ^
```

**Always qualify column names inside subqueries.**

---

## 16. IN, EXISTS, ANY, SOME and ALL

These predicates compare a value with the rows of a table subquery.

| Predicate | True when | Empty subquery | NULLs in subquery |
|---|---|---|---|
| `x IN (subq)` | x equals at least one row | false | unknown if no match found |
| `x NOT IN (subq)` | x equals no row | true | **unknown (never true) if any NULL** |
| `EXISTS (subq)` | the subquery returns at least one row | false | irrelevant (rows, not values) |
| `NOT EXISTS (subq)` | the subquery returns no row | true | irrelevant |
| `x op ANY (subq)` / `SOME` | `x op v` is true for at least one v | false | unknown if no true comparison |
| `x op ALL (subq)` | `x op v` is true for every v | **true** | unknown if no false comparison |

`IN` is shorthand for `= ANY`, and `NOT IN` for `<> ALL`. `SOME` is a synonym for `ANY`.

### 16.1 ANY / SOME

Products (outside the Kitchen category) more expensive than at least one Kitchen product, that is, more
expensive than the cheapest one:

```sql
SELECT name, price FROM products
WHERE price > ANY (SELECT price FROM products WHERE category_id = 7) AND category_id <> 7
ORDER BY price;
```

```text
            name             |  price  
-----------------------------+---------
 USB-C Hub                   |   45.50
 Database Internals          |   54.99
 Bluetooth Speaker           |   79.00
 Mechanical Keyboard         |   89.00
 Noise-Cancelling Headphones |  249.00
 StudentBook 13              |  649.00
 UltraBook 14                | 1299.00
 ProBook 16                  | 2199.00
(8 rows)
```

The cheapest Kitchen product is the Cast Iron Pan at 45.00, so `> ANY` is `> 45.00`. With `SOME`:

```sql
SELECT name, price FROM products
WHERE price < SOME (SELECT price FROM products WHERE category_id = 8)
ORDER BY price;
```

```text
        name        | price 
--------------------+-------
 Il Nome della Rosa | 14.50
 Wireless Mouse     | 29.90
 Desk Lamp          | 35.00
 Learning SQL       | 39.99
 Cast Iron Pan      | 45.00
 USB-C Hub          | 45.50
(6 rows)
```

In PostgreSQL, `ANY` and `ALL` also accept an **array** instead of a subquery, which is the idiomatic way to
pass a list as a single parameter from application code (`WHERE category_id = ANY($1)`):

```sql
SELECT name FROM products WHERE category_id = ANY (ARRAY[3, 4]) ORDER BY product_id;
```

```text
        name         
---------------------
 UltraBook 14
 ProBook 16
 StudentBook 13
 Wireless Mouse
 Mechanical Keyboard
 USB-C Hub
(6 rows)
```

### 16.2 ALL

Products more expensive than every Kitchen product (more than the maximum, 399.00):

```sql
SELECT name, price FROM products
WHERE price > ALL (SELECT price FROM products WHERE category_id = 7)
ORDER BY price;
```

```text
      name      |  price  
----------------+---------
 StudentBook 13 |  649.00
 UltraBook 14   | 1299.00
 ProBook 16     | 2199.00
(3 rows)
```

Two edge cases make `ALL` differ from "greater than the max":

**`ALL` over an empty set is true** (every element of the empty set satisfies the condition), while
`ANY` over an empty set is false. `price > (SELECT max(price) ...)` over an empty set compares with NULL and
returns nothing, so the two formulations diverge exactly when the subquery is empty:

```sql
SELECT count(*) AS all_true_on_empty FROM products
WHERE price > ALL (SELECT price FROM products WHERE category_id = 999);
```

```text
 all_true_on_empty 
-------------------
                15
(1 row)
```

```sql
SELECT count(*) AS any_false_on_empty FROM products
WHERE price > ANY (SELECT price FROM products WHERE category_id = 999);
```

```text
 any_false_on_empty 
--------------------
                  0
(1 row)
```

**NULLs poison `ALL`** the same way they poison `NOT IN`, while `ANY` only becomes unknown when no
comparison is true:

```sql
SELECT 5 > ALL (VALUES (1), (NULL)) AS all_with_null,
       5 > ANY (VALUES (1), (NULL)) AS any_with_null,
       0 > ANY (VALUES (1), (NULL)) AS any_unknown;
```

```text
 all_with_null | any_with_null | any_unknown 
---------------+---------------+-------------
 (null)        | t             | (null)
(1 row)
```

Support: PostgreSQL, MySQL and MariaDB support `ANY`/`SOME`/`ALL` with subqueries. **SQLite does not
support `ANY`, `SOME` or `ALL`** at all; rewrite `x > ALL (subq)` as `NOT EXISTS (... WHERE v >= x)` or as
a comparison with `max()` (handling the empty case explicitly).

### 16.3 IN vs EXISTS vs JOIN

All three can express "rows of A related to B". They differ in semantics, not just in speed:

| Aspect | `IN (subquery)` | `EXISTS (correlated)` | `JOIN` |
|---|---|---|---|
| Duplicates rows of A when B has several matches | no | no | **yes** |
| Can return columns of B | no | no | yes |
| Multi-column / non-equality conditions | row constructors, equality only | any condition | any condition |
| Negated form safe with NULLs | **no** (`NOT IN`) | yes (`NOT EXISTS`) | yes (`LEFT JOIN ... IS NULL`) |
| Readability | best for "value in list" | best for "has related rows" | best when you need B's columns |

Performance: modern planners (PostgreSQL, MySQL 8, MariaDB, SQL Server, Oracle) transform `IN` and `EXISTS`
into the same semi-join, so pick the form that states the intent. The old advice "EXISTS is faster than IN"
comes from engines (MySQL 5.5 and earlier) that executed `IN (subquery)` as a correlated subquery for every
outer row; it no longer applies to the engines in this series. `NOT IN` is the exception: its NULL semantics
often prevent the anti-join transformation (section 9.4).

A MySQL/MariaDB restriction: a subquery used with `IN`, `ALL`, `ANY` or `SOME` cannot contain `LIMIT`:

```sql
-- MySQL 8.4
SELECT name FROM products WHERE product_id IN (SELECT product_id FROM order_items ORDER BY quantity DESC LIMIT 3);
```

```text
ERROR 1235 (42000) at line 2: This version of MySQL doesn't yet support 'LIMIT & IN/ALL/ANY/SOME subquery'
```

The workaround is an extra derived table, which is allowed to have a `LIMIT`:

```sql
-- MySQL 8.4 (MariaDB 11.4 identical)
SELECT name FROM products
WHERE product_id IN (SELECT t.product_id FROM (SELECT product_id FROM order_items ORDER BY quantity DESC, product_id LIMIT 3) AS t);
```

```text
+--------------------+
| name               |
+--------------------+
| Il Nome della Rosa |
| Wireless Mouse     |
| USB-C Hub          |
+--------------------+
```

---

## 17. Correlated subqueries and rewriting them as joins

A correlated subquery is logically re-evaluated for every outer row. Whether that is actually slow depends
on what the planner can do with it:

- `EXISTS`, `NOT EXISTS` and `IN` are usually **decorrelated** into semi/anti joins (section 9.4), and then
  run as efficiently as a hand-written join.
- A correlated **scalar** subquery in the select list is, in PostgreSQL, executed as a `SubPlan` once per
  outer row. With an index on the correlation column each execution is a cheap index lookup, which is fine
  for a few hundred rows and painful for millions.

The plan for the "last order per customer" subquery of section 15.5 shows the per-row SubPlan:

```sql
EXPLAIN (COSTS OFF)
SELECT c.name,
       (SELECT max(o.ordered_at) FROM orders o WHERE o.customer_id = c.customer_id) AS last_order
FROM customers c;
```

```text
                           QUERY PLAN                            
-----------------------------------------------------------------
 Seq Scan on customers c
   SubPlan expr_1
     ->  Aggregate
           ->  Bitmap Heap Scan on orders o
                 Recheck Cond: (customer_id = c.customer_id)
                 ->  Bitmap Index Scan on orders_customer_id_idx
                       Index Cond: (customer_id = c.customer_id)
(7 rows)
```

### 17.1 Rewrite pattern: aggregate once, then join

Compute the aggregate for all groups in one pass, then join the result. A `LEFT JOIN` preserves the
"every outer row, NULL if nothing" semantics of the scalar subquery:

```sql
EXPLAIN (COSTS OFF)
SELECT c.name, lo.last_order
FROM customers c
LEFT JOIN (SELECT customer_id, max(ordered_at) AS last_order FROM orders GROUP BY customer_id) lo
       ON lo.customer_id = c.customer_id;
```

```text
                    QUERY PLAN                     
---------------------------------------------------
 Hash Left Join
   Hash Cond: (c.customer_id = lo.customer_id)
   ->  Seq Scan on customers c
   ->  Hash
         ->  Subquery Scan on lo
               ->  HashAggregate
                     Group Key: orders.customer_id
                     ->  Seq Scan on orders
(8 rows)
```

One scan of `orders` and one hash join, instead of one index probe per customer. Which is cheaper depends on
the sizes: the join wins when most groups are needed; the per-row subquery (or a `LATERAL` with an index)
wins when the outer side is small, for example after a selective `WHERE` or with a `LIMIT`.

The correlated `WHERE` example of section 15.5 rewrites the same way:

```sql
SELECT p.name, p.category_id, p.price, round(ca.avg_price, 2) AS cat_avg
FROM products p
JOIN (SELECT category_id, avg(price) AS avg_price FROM products GROUP BY category_id) ca
  ON ca.category_id = p.category_id
WHERE p.price > ca.avg_price
ORDER BY p.category_id, p.price;
```

```text
            name             | category_id |  price  | cat_avg 
-----------------------------+-------------+---------+---------
 ProBook 16                  |           3 | 2199.00 | 1382.33
 Mechanical Keyboard         |           4 |   89.00 |   54.80
 Noise-Cancelling Headphones |           5 |  249.00 |  164.00
 Espresso Machine            |           7 |  399.00 |  167.67
 Learning SQL                |           8 |   39.99 |   36.49
 Database Internals          |           8 |   54.99 |   36.49
(6 rows)
```

Same six rows, and as a bonus the category average is now available as a column. (A window function,
`avg(price) OVER (PARTITION BY category_id)`, does the same in one pass without the self join; see
[Window functions and CTEs](06-window-functions-and-ctes.md).)

### 17.2 Rewrite checklist

When turning a correlated subquery into a join, check each of these, or the rewrite changes the result:

| Subquery form | Join rewrite | Watch out for |
|---|---|---|
| scalar in `SELECT` with an aggregate | `LEFT JOIN (SELECT key, agg(...) ... GROUP BY key)` | use LEFT, not inner; `count` must become `coalesce(cnt, 0)` |
| scalar in `SELECT` without aggregate (a lookup) | `LEFT JOIN` on a unique key | if the key is not unique, the join fans out where the subquery would have errored |
| `EXISTS` | `JOIN` + `DISTINCT`, or keep `EXISTS` | fan-out; usually keep `EXISTS` |
| `NOT EXISTS` | `LEFT JOIN ... WHERE b.pk IS NULL` | test a NOT NULL column |
| `x IN (SELECT ...)` | semi-join, same as `EXISTS` | duplicates in the subquery do not duplicate rows; a join would |
| `x > (SELECT agg ... correlated)` | join to grouped derived table, condition in `WHERE` | groups with no rows: subquery gives NULL (row dropped), inner join also drops it; consistent |
| top-N per row (`ORDER BY ... LIMIT`) | `LATERAL` (or window function) | a plain join cannot express it |

### 17.3 Performance considerations, in brief

- Let the planner decorrelate. `EXISTS` / `IN` / `NOT EXISTS` are rewritten into joins automatically; there
  is rarely a reason to hand-rewrite them.
- Index the correlation columns (`orders.customer_id`) so that per-row subqueries, lateral joins and nested
  loops are index lookups, not scans.
- Avoid `NOT IN` on nullable columns, both for correctness and because it blocks the anti-join plan.
- Prefer one pass over many: a scalar subquery per output column, each scanning the same child table, does
  the work several times. Pre-aggregate once (derived table or CTE) when you need several aggregates of the
  same child.
- A scalar subquery in the select list of a query that returns millions of rows runs millions of times.
  Check the plan with `EXPLAIN ANALYZE` (loops count) before shipping it; see
  [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md).
- MySQL and MariaDB have their own subquery strategies (semi-join with materialization, first-match,
  loose scan, duplicate weedout; MySQL 8 also turns some correlated scalar subqueries into derived tables).
  `EXPLAIN` shows which was chosen.

---

## 18. A preview of CTEs

A common table expression (`WITH name AS (SELECT ...)`) is a named subquery written before the main query.
It does nothing a derived table cannot do, but it reads top to bottom and can be referenced several times.
The `HAVING` example of section 15.4 computed per-order totals inside a nested derived table; with a CTE the
same totals are named once and used twice:

```sql
WITH order_totals AS (
    SELECT order_id, sum(quantity * unit_price) AS total
    FROM order_items
    GROUP BY order_id
)
SELECT o.customer_id, count(*) AS orders, sum(t.total) AS spent
FROM orders o JOIN order_totals t USING (order_id)
WHERE o.status <> 'cancelled'
GROUP BY o.customer_id
HAVING sum(t.total) > (SELECT avg(total) FROM order_totals)
ORDER BY spent DESC;
```

```text
 customer_id | orders |  spent  
-------------+--------+---------
           1 |      4 | 2936.89
           4 |      2 | 2580.50
           2 |      3 | 1728.27
           5 |      2 |  924.00
(4 rows)
```

Note how the CTE also avoids fan-out: totals are aggregated to the order grain first, so joining them to
`orders` is one-to-one and `count(*)` counts orders. CTEs, materialisation (`MATERIALIZED` /
`NOT MATERIALIZED`), recursive CTEs for hierarchies and series, and data-modifying CTEs are covered in
[Window functions and CTEs](06-window-functions-and-ctes.md).

---

## Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Missing join condition (comma join, or `JOIN` without `ON` in MySQL/MariaDB/SQLite) | row count is the product of the tables; huge, slow result | explicit `JOIN ... ON`; count rows before and after |
| `NATURAL JOIN` | zero or wrong rows when tables share an extra column like `name` | use `USING (key)` or `ON` |
| Filter on the optional side of a `LEFT JOIN` in `WHERE` | unmatched rows disappear; left join behaves as inner | move the condition into `ON` |
| `WHERE b.col = x OR b.pk IS NULL` as a "fix" | rows with only non-matching B rows vanish | put `b.col = x` in `ON` |
| Inner join chained after a left join on the optional side | outer rows disappear again | make the chain `LEFT JOIN` or parenthesise `(b JOIN c)` |
| `count(*)` after a left join | 1 instead of 0 for rows without a match | `count(b.pk)` |
| `NOT IN (subquery)` with a NULL in the subquery | empty result | `NOT EXISTS`, or `WHERE col IS NOT NULL` inside |
| `LEFT JOIN ... IS NULL` on a nullable column | false positives in the anti-join | test B's primary key or join column |
| Join used as a semi-join | duplicated outer rows; inflated counts | `EXISTS` / `IN` |
| Fan-out: summing parent-level values after a one-to-many join | totals too high | aggregate children first, then join; or scalar/lateral subqueries |
| Joining two independent child tables at once | both counts equal `n x m` | pre-aggregate each child in its own derived table |
| Overlapping or `BETWEEN`-based ranges in a range join | rows duplicated at boundaries | half-open ranges `>= lo AND < hi`; exclusion constraint |
| Triangular self join for running totals / previous row | quadratic time | window functions (guide 06) |
| `FULL JOIN` in MySQL/MariaDB | "Unknown column" error, or a silent inner join with `FULL` as an alias | `LEFT JOIN ... UNION ALL ... RIGHT JOIN ... WHERE left.pk IS NULL` |
| `UNION` where `UNION ALL` is meant | slow; legitimate duplicate rows lost | `UNION ALL` |
| Set-operation branches with columns in different order | error (PostgreSQL) or silently mixed data (others) | list columns explicitly in the same order |
| Mixing `UNION` and `INTERSECT` without parentheses | different results in SQLite vs others | always parenthesise |
| Scalar subquery returning two rows | run-time error (or the first row silently in SQLite) | aggregate, unique key, or `LIMIT 1` with `ORDER BY` |
| Unqualified column in a subquery that binds to the outer query | `IN` always true; `DELETE` removes everything | qualify every column with its alias |
| `x > ALL (empty subquery)` | every row passes | handle empty case or use `> (SELECT max ...)` deliberately |
| Correlated scalar subquery over millions of rows | slow, `loops=` in the millions in `EXPLAIN ANALYZE` | join to a pre-aggregated derived table or CTE |
| `LIMIT` inside `IN (subquery)` on MySQL/MariaDB | `ERROR 1235` | wrap in an extra derived table |
| `LATERAL` on MariaDB or SQLite | syntax error | correlated subquery, window function, or grouped derived table |

---

## Cheat sheet

```sql
-- Cross / inner
SELECT ... FROM a CROSS JOIN b;                       -- every pair (n x m)
SELECT ... FROM a JOIN b ON b.a_id = a.id;            -- INNER is optional
SELECT ... FROM a JOIN b USING (a_id);                -- same-named columns, merged in SELECT *
SELECT ... FROM a NATURAL JOIN b;                     -- all same-named columns: avoid

-- Outer
SELECT ... FROM a LEFT  JOIN b ON b.a_id = a.id;      -- all of a
SELECT ... FROM a RIGHT JOIN b ON b.a_id = a.id;      -- all of b
SELECT ... FROM a FULL  JOIN b ON b.a_id = a.id;      -- all of both (not MySQL/MariaDB)
SELECT ... FROM a LEFT JOIN b ON b.a_id = a.id AND b.status = 'x';  -- restrict matches: in ON
SELECT ... FROM a LEFT JOIN (b JOIN c ON c.b_id = b.id) ON b.a_id = a.id;  -- grouped join

-- FULL JOIN emulation (MySQL/MariaDB)
SELECT ... FROM a LEFT JOIN b ON ...
UNION ALL
SELECT ... FROM a RIGHT JOIN b ON ... WHERE a.id IS NULL;

-- Self join
SELECT e.name, m.name FROM employees e LEFT JOIN employees m ON m.employee_id = e.manager_id;
SELECT ... FROM t x JOIN t y ON x.k = y.k AND x.id < y.id;   -- unordered pairs

-- Range join
SELECT ... FROM p JOIN bands b ON p.v >= b.lo AND (p.v < b.hi OR b.hi IS NULL);

-- Semi / anti
WHERE EXISTS     (SELECT 1 FROM b WHERE b.a_id = a.id)
WHERE NOT EXISTS (SELECT 1 FROM b WHERE b.a_id = a.id)
WHERE a.id IN    (SELECT b.a_id FROM b)
WHERE a.id NOT IN (SELECT b.a_id FROM b WHERE b.a_id IS NOT NULL)   -- only with the NULL filter
FROM a LEFT JOIN b ON b.a_id = a.id WHERE b.id IS NULL              -- b.id: NOT NULL column

-- Avoid fan-out
FROM a LEFT JOIN (SELECT a_id, count(*) n FROM b GROUP BY a_id) bs ON bs.a_id = a.id
SELECT a.*, (SELECT count(*) FROM b WHERE b.a_id = a.id) FROM a

-- LATERAL / APPLY
FROM a CROSS JOIN LATERAL (SELECT ... FROM b WHERE b.a_id = a.id ORDER BY ... LIMIT n) x
FROM a LEFT  JOIN LATERAL (SELECT ... ) x ON true
-- SQL Server: CROSS APPLY (...) / OUTER APPLY (...)

-- Inline tables
FROM (VALUES (1,'a'), (2,'b')) AS v(id, name)                  -- PostgreSQL, SQLite (no col list)
FROM (VALUES ROW(1,'a'), ROW(2,'b')) AS v(id, name)            -- MySQL 8.4
WITH v(id, name) AS (VALUES (1,'a'), (2,'b'))                  -- MariaDB, SQLite, PostgreSQL
FROM generate_series(timestamptz '2026-01-01', '2026-12-01', interval '1 month') AS m(month)

-- Set operations (columns by position; names from first branch)
q1 UNION q2          q1 UNION ALL q2
q1 INTERSECT q2      q1 INTERSECT ALL q2        -- ALL: not SQLite
q1 EXCEPT q2         q1 EXCEPT ALL q2           -- Oracle: MINUS
(q1 ORDER BY x LIMIT 1) UNION ALL (q2 ORDER BY x LIMIT 1) ORDER BY x;
-- precedence: INTERSECT before UNION/EXCEPT (SQLite: left to right) -> use parentheses

-- Subqueries
(SELECT agg(...) FROM t)                         -- scalar: 0 rows -> NULL, 2+ rows -> error
(a, b) = (SELECT x, y FROM t WHERE ...)          -- row
FROM (SELECT ...) AS d                           -- derived table: always alias
x op ANY (subq)  x op SOME (subq)  x op ALL (subq)   -- ALL on empty = true; not SQLite
x = ANY (ARRAY[...])                             -- PostgreSQL array form

-- CTE preview (guide 06)
WITH t AS (SELECT ...) SELECT ... FROM t JOIN ...;
```

---

## Official references

- PostgreSQL 19: [Table expressions: joined tables, LATERAL, subqueries in FROM](https://www.postgresql.org/docs/19/queries-table-expressions.html)
- PostgreSQL 19: [Combining queries (UNION, INTERSECT, EXCEPT)](https://www.postgresql.org/docs/19/queries-union.html)
- PostgreSQL 19: [VALUES lists](https://www.postgresql.org/docs/19/queries-values.html)
- PostgreSQL 19: [Subquery expressions (EXISTS, IN, NOT IN, ANY/SOME, ALL)](https://www.postgresql.org/docs/19/functions-subquery.html)
- PostgreSQL 19: [Row and array comparisons](https://www.postgresql.org/docs/19/functions-comparisons.html)
- PostgreSQL 19: [Scalar subqueries and row constructors](https://www.postgresql.org/docs/19/sql-expressions.html)
- PostgreSQL 19: [SELECT reference](https://www.postgresql.org/docs/19/sql-select.html)
- PostgreSQL 19: [Set-returning functions (generate_series)](https://www.postgresql.org/docs/19/functions-srf.html)
- PostgreSQL 19: [Controlling the planner with explicit JOIN clauses](https://www.postgresql.org/docs/19/explicit-joins.html)
- PostgreSQL 19: [Using EXPLAIN](https://www.postgresql.org/docs/19/using-explain.html)
- MySQL 8.4: [JOIN clause](https://dev.mysql.com/doc/refman/8.4/en/join.html)
- MySQL 8.4: [Set operations (UNION, INTERSECT, EXCEPT)](https://dev.mysql.com/doc/refman/8.4/en/set-operations.html)
- MySQL 8.4: [Subqueries](https://dev.mysql.com/doc/refman/8.4/en/subqueries.html)
- MySQL 8.4: [Lateral derived tables](https://dev.mysql.com/doc/refman/8.4/en/lateral-derived-tables.html)
- MySQL 8.4: [VALUES statement](https://dev.mysql.com/doc/refman/8.4/en/values.html)
- MySQL 8.4: [Hash join optimization](https://dev.mysql.com/doc/refman/8.4/en/hash-joins.html)
- MySQL 8.4: [Optimizing subqueries with semijoin and antijoin transformations](https://dev.mysql.com/doc/refman/8.4/en/semijoins-antijoins.html)
- MariaDB: [JOIN syntax](https://mariadb.com/kb/en/join-syntax/)
- MariaDB: [UNION](https://mariadb.com/kb/en/union/), [INTERSECT](https://mariadb.com/kb/en/intersect/), [EXCEPT](https://mariadb.com/kb/en/except/)
- MariaDB: [Subqueries](https://mariadb.com/kb/en/subqueries/)
- MariaDB: [Table value constructors (VALUES)](https://mariadb.com/kb/en/table-value-constructors/)
- MariaDB: [Sequence storage engine](https://mariadb.com/kb/en/sequence-storage-engine/)
- SQLite: [SELECT (joins, compound selects, VALUES)](https://www.sqlite.org/lang_select.html)
- SQLite: [Expressions: subqueries, IN, EXISTS](https://www.sqlite.org/lang_expr.html)
- SQLite: [The generate_series table-valued function](https://www.sqlite.org/series.html)
- SQLite: [Query planner](https://www.sqlite.org/optoverview.html)
- SQL Server: [FROM clause with APPLY](https://learn.microsoft.com/en-us/sql/t-sql/queries/from-transact-sql)
