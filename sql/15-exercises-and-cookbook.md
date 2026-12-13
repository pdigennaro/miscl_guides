# SQL Exercises and Cookbook

This is the practice guide of the series. Part 1 is a graded set of exercises on the shared `shop` database
([the sample database](00-sample-database.md)): basic filtering, joins, aggregation, subqueries, window functions,
CTEs and recursion, data modification, design, performance reasoning and transactions. It includes the classic
interview problems (second highest salary, Nth highest per group, employees earning more than their manager,
duplicate emails, customers who never ordered, consecutive streaks, running totals, median, year-over-year growth,
cohort retention, funnels, pivots, gaps and islands, top-N per group, relational division, hierarchy paths).
Part 2 is a cookbook of short recipes for everyday tasks, each with the PostgreSQL solution, its real output and
the MySQL/MariaDB/SQLite variant when it differs.

The exercises do not re-teach the theory. When a solution leans on a concept, it links to the guide that explains
it: [01-fundamentals-and-select.md](01-fundamentals-and-select.md),
[03-joins-set-operations-and-subqueries.md](03-joins-set-operations-and-subqueries.md),
[04-aggregation-and-grouping.md](04-aggregation-and-grouping.md),
[06-window-functions-and-ctes.md](06-window-functions-and-ctes.md), [07-modifying-data.md](07-modifying-data.md),
[09-database-design-and-modeling.md](09-database-design-and-modeling.md),
[10-indexes-query-planning-and-performance.md](10-indexes-query-planning-and-performance.md),
[11-transactions-concurrency-and-locking.md](11-transactions-concurrency-and-locking.md) and
[14-dialects-compared-and-portability.md](14-dialects-compared-and-portability.md).

> **Every example was run.** All SQL in this guide was executed against PostgreSQL 19.0, MySQL 8.4.13,
> MariaDB 11.4.14 and SQLite 3.55.0 (the engine is named above each non-PostgreSQL output), and every output block
> is copied from the actual run. psql shows NULL as `(null)`. Outputs that depend on the clock, on OIDs or on
> timing (EXPLAIN ANALYZE, `now()`, table sizes) will differ on your machine. SQL Server 2025 and Oracle 23ai
> snippets are labelled "(not run)".

## Table of Contents

**Part 1: Exercises**

1. [How to use this guide](#1-how-to-use-this-guide)
2. [Basic SELECT and filtering (E1-E7)](#2-basic-select-and-filtering-e1-e7)
3. [Joins (E8-E15)](#3-joins-e8-e15)
4. [Aggregation (E16-E22)](#4-aggregation-e16-e22)
5. [Subqueries (E23-E28)](#5-subqueries-e23-e28)
6. [Window functions (E29-E38)](#6-window-functions-e29-e38)
7. [CTEs and recursion (E39-E46)](#7-ctes-and-recursion-e39-e46)
8. [Data modification (E47-E52)](#8-data-modification-e47-e52)
9. [Design (E53-E56)](#9-design-e53-e56)
10. [Performance reasoning (E57-E60)](#10-performance-reasoning-e57-e60)
11. [Transactions (E61-E64)](#11-transactions-e61-e64)

**Part 2: Cookbook**

12. [Dates, calendars and series (R1-R7)](#12-dates-calendars-and-series-r1-r7)
13. [Duplicates, upserts and comparing data (R8-R14)](#13-duplicates-upserts-and-comparing-data-r8-r14)
14. [Analytics recipes (R15-R23)](#14-analytics-recipes-r15-r23)
15. [Strings, JSON and full-text search (R24-R29)](#15-strings-json-and-full-text-search-r24-r29)
16. [Hierarchies, batches and sequences (R30-R35)](#16-hierarchies-batches-and-sequences-r30-r35)
17. [Administration recipes (R36-R42)](#17-administration-recipes-r36-r42)
18. [Common pitfalls](#18-common-pitfalls)
19. [Cheat sheet](#19-cheat-sheet)
20. [Official references](#20-official-references)

---

**Part 1: Exercises**

## 1. How to use this guide

Each exercise has a problem statement, a collapsed **Hint** and a collapsed **Solution**. Try the problem first;
open the hint only when stuck. Solutions show the query, the real output, and an explanation of why it works and
where the obvious alternative breaks. Where two approaches are both reasonable, both are shown and compared.

Work in a scratch copy of the sample database so that you can modify data freely:

```text
-- PostgreSQL: a private copy of the shop database
psql -U postgres -c 'CREATE DATABASE practice TEMPLATE shop'

-- MySQL / MariaDB: create a database and load the script
mysql -uroot -e 'CREATE DATABASE practice'
mysql -uroot practice < shop-mysql.sql

-- SQLite: copy the file
cp shop.db practice.db
```

Exercises that change data wrap the change in `BEGIN ... ROLLBACK`, so every later exercise still sees the
documented data. A few exercises create their own small tables (`signups`, `logins`, `monthly_sales`, ...) when the
shop data has no suitable example; the `CREATE TABLE` is part of the exercise.

A quick reminder of the data, which you will need to reason about results:

```sql
SELECT (SELECT count(*) FROM customers)   AS customers,
       (SELECT count(*) FROM products)    AS products,
       (SELECT count(*) FROM orders)      AS orders,
       (SELECT count(*) FROM order_items) AS order_items,
       (SELECT count(*) FROM employees)   AS employees,
       (SELECT min(ordered_at)::date FROM orders) AS first_order,
       (SELECT max(ordered_at)::date FROM orders) AS last_order;
```

```text
 customers | products | orders | order_items | employees | first_order | last_order
-----------+----------+--------+-------------+-----------+-------------+------------
        10 |       15 |     18 |          31 |        12 | 2026-01-05  | 2026-11-20
(1 row)
```

A note on text ordering: the PostgreSQL server used for this guide runs on Alpine Linux (musl libc), where the
database collation `en_US.utf8` sorts in plain byte order, like `C`. On a glibc-based server the same collation
sorts in dictionary order (case and accents compared at a lower priority), so `ORDER BY` on mixed-case or accented
text can come back in a different order on your machine. The shop data mostly avoids the difference; use
`COLLATE "C"` or an ICU collation such as `COLLATE "und-x-icu"` when the order must be identical everywhere (see
[01-fundamentals-and-select.md](01-fundamentals-and-select.md)).

Revenue in this guide means `sum(quantity * unit_price)` over order items, normally excluding cancelled orders.
`unit_price` is the price actually charged, which is not always the current `products.price` (see E28 and E56).

## 2. Basic SELECT and filtering (E1-E7)

Theory: [01-fundamentals-and-select.md](01-fundamentals-and-select.md),
[05-expressions-and-built-in-functions.md](05-expressions-and-built-in-functions.md).

### E1. Cheap products in stock

List the products that cost less than 50.00, have stock, and are not discontinued. Show `sku`, `name`, `price`,
`stock`, cheapest first; break price ties by name.

<details><summary>Hint</summary>

Three conditions joined with `AND`; `discontinued` is a boolean, so `NOT discontinued` reads naturally.
`ORDER BY` accepts several keys.

</details>

<details><summary>Solution</summary>

```sql
SELECT sku, name, price, stock
FROM products
WHERE price < 50
  AND stock > 0
  AND NOT discontinued
ORDER BY price, name;
```

```text
   sku   |        name        | price | stock
---------+--------------------+-------+-------
 BOK-003 | Il Nome della Rosa | 14.50 |    20
 ACC-001 | Wireless Mouse     | 29.90 |   150
 HOM-001 | Desk Lamp          | 35.00 |    50
 BOK-001 | Learning SQL       | 39.99 |   100
 KIT-003 | Cast Iron Pan      | 45.00 |    22
 ACC-003 | USB-C Hub          | 45.50 |    80
(6 rows)
```

The comparison `price < 50` compares a `numeric(10,2)` with an integer literal; the literal is promoted to
`numeric`, so there is no rounding issue. Without the second sort key, rows with equal prices could come back in
any order: SQL guarantees no order beyond what `ORDER BY` states. In MySQL and SQLite `discontinued` is stored as
`0`/`1`; `NOT discontinued` works there too, as does `discontinued = 0`.

</details>

### E2. Customers without a city

Find the customers whose `city` is unknown.

<details><summary>Hint</summary>

Try `WHERE city = NULL` first and look at the result. NULL is not a value that can be equal to anything.

</details>

<details><summary>Solution</summary>

The wrong query returns nothing, without any error:

```sql
SELECT name FROM customers WHERE city = NULL;
```

```text
 name
------
(0 rows)
```

The right one uses the `IS NULL` predicate:

```sql
SELECT customer_id, name, country, city
FROM customers
WHERE city IS NULL;
```

```text
 customer_id |    name    | country |  city
-------------+------------+---------+--------
           8 | Hugo Silva | PT      | (null)
(1 row)
```

`city = NULL` evaluates to UNKNOWN for every row (comparing anything with NULL yields NULL), and `WHERE` keeps only
rows where the condition is TRUE. The same three-valued logic explains why `WHERE city <> 'Paris'` does **not**
return Hugo: his city is NULL, `NULL <> 'Paris'` is UNKNOWN. To include him, write
`WHERE city IS DISTINCT FROM 'Paris'` (PostgreSQL, SQLite as `IS NOT`, MySQL as `NOT (city <=> 'Paris')`):

```sql
SELECT count(*) FILTER (WHERE city <> 'Paris')                AS with_ne,
       count(*) FILTER (WHERE city IS DISTINCT FROM 'Paris') AS with_is_distinct
FROM customers;
```

```text
 with_ne | with_is_distinct
---------+------------------
       8 |                9
(1 row)
```

</details>

### E3. Orders in a date range

List the orders placed in the second quarter of 2026 (April, May and June), oldest first.

<details><summary>Hint</summary>

`ordered_at` is a timestamp, not a date. A half-open range `>= start AND < next_start` covers every instant of
the last day without having to know the timestamp precision.

</details>

<details><summary>Solution</summary>

```sql
SELECT order_id, customer_id, status, ordered_at
FROM orders
WHERE ordered_at >= '2026-04-01'
  AND ordered_at <  '2026-07-01'
ORDER BY ordered_at;
```

```text
 order_id | customer_id |  status   |       ordered_at
----------+-------------+-----------+------------------------
        7 |           2 | delivered | 2026-04-10 15:45:00+00
        8 |           6 | delivered | 2026-04-28 11:00:00+00
        9 |           7 | paid      | 2026-05-15 22:10:00+00
       10 |           1 | delivered | 2026-06-01 07:55:00+00
       11 |           4 | shipped   | 2026-06-18 13:25:00+00
(5 rows)
```

The common alternative `ordered_at BETWEEN '2026-04-01' AND '2026-06-30'` is a bug waiting to happen:
`'2026-06-30'` becomes `2026-06-30 00:00:00`, so an order placed at 10:00 on June 30 would be excluded. The data has
none, which is exactly why such bugs survive testing. A second alternative is
`WHERE extract(quarter FROM ordered_at) = 2 AND extract(year FROM ordered_at) = 2026`: correct, but it applies a
function to the column, so a plain index on `ordered_at` cannot be used (see E57). Prefer the half-open range: it
is correct for every type (date, timestamp, timestamptz) and index-friendly.

</details>

### E4. Case-insensitive search

Find the products whose name contains "book" in any letter case.

<details><summary>Hint</summary>

PostgreSQL's `LIKE` is case-sensitive; it has `ILIKE`. MySQL's default collation is already case-insensitive.

</details>

<details><summary>Solution</summary>

```sql
SELECT sku, name FROM products WHERE name ILIKE '%book%' ORDER BY sku;
```

```text
   sku   |      name
---------+----------------
 LAP-001 | UltraBook 14
 LAP-002 | ProBook 16
 LAP-003 | StudentBook 13
(3 rows)
```

The portable form lowercases both sides; it works in all four engines:

```sql
SELECT sku, name FROM products WHERE lower(name) LIKE '%book%' ORDER BY sku;
```

```text
   sku   |      name
---------+----------------
 LAP-001 | UltraBook 14
 LAP-002 | ProBook 16
 LAP-003 | StudentBook 13
(3 rows)
```

MySQL 8.4 (default collation `utf8mb4_0900_ai_ci`, case- and accent-insensitive), plain `LIKE`:

```sql
SELECT sku, name FROM products WHERE name LIKE '%BOOK%' ORDER BY sku;
```

```text
+---------+----------------+
| sku     | name           |
+---------+----------------+
| LAP-001 | UltraBook 14   |
| LAP-002 | ProBook 16     |
| LAP-003 | StudentBook 13 |
+---------+----------------+
```

Note that "Il Nome della Rosa" is not a match, and "Learning SQL" is not either: the pattern is a substring, not a
word. SQLite's `LIKE` is case-insensitive for ASCII letters only. A leading `%` defeats a B-tree index in every
engine; E59 shows the trigram index that fixes it in PostgreSQL.

</details>

### E5. Top N with ties

Show the four best-paid employees. If the fourth salary is shared, include everybody who earns it.

<details><summary>Hint</summary>

`LIMIT 4` cuts arbitrarily inside a tie. The standard has `FETCH FIRST n ROWS WITH TIES`.

</details>

<details><summary>Solution</summary>

```sql
SELECT name, department, salary
FROM employees
ORDER BY salary DESC
FETCH FIRST 4 ROWS WITH TIES;
```

```text
     name     | department  |  salary
--------------+-------------+-----------
 Sofia Conti  | Management  | 150000.00
 Marco Greco  | Engineering | 120000.00
 Laura Ferri  | Sales       | 105000.00
 Paolo Ricci  | Engineering |  95000.00
 Giulia Costa | Engineering |  95000.00
(5 rows)
```

Paolo and Giulia both earn 95000, so five rows come back. `WITH TIES` requires an `ORDER BY` and keeps every row
that ties with the last one on the sort key. MariaDB (since 10.6) supports it too; MySQL and SQLite do not.
The portable alternative is a window function:

```sql
SELECT name, department, salary
FROM (SELECT e.*, rank() OVER (ORDER BY salary DESC) AS rnk FROM employees e) t
WHERE rnk <= 4
ORDER BY salary DESC, name;
```

```text
     name     | department  |  salary
--------------+-------------+-----------
 Sofia Conti  | Management  | 150000.00
 Marco Greco  | Engineering | 120000.00
 Laura Ferri  | Sales       | 105000.00
 Giulia Costa | Engineering |  95000.00
 Paolo Ricci  | Engineering |  95000.00
(5 rows)
```

MariaDB 11.4:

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

</details>

### E6. Stale open orders

As of 2026-12-01, which orders have been waiting more than 30 days without being shipped? Exclude cancelled
orders. Show how many days each has been waiting.

<details><summary>Hint</summary>

`shipped_at IS NULL` alone also matches cancelled orders. Use a fixed reference date instead of `now()` so the
answer is reproducible.

</details>

<details><summary>Solution</summary>

```sql
SELECT order_id, status, ordered_at::date AS ordered,
       date '2026-12-01' - ordered_at::date AS days_waiting
FROM orders
WHERE shipped_at IS NULL
  AND status IN ('pending', 'paid')
  AND ordered_at < timestamptz '2026-12-01' - interval '30 days'
ORDER BY ordered_at;
```

```text
 order_id | status  |  ordered   | days_waiting
----------+---------+------------+--------------
        9 | paid    | 2026-05-15 |          200
       13 | pending | 2026-08-03 |          120
       15 | paid    | 2026-09-09 |           83
(3 rows)
```

Subtracting two `date` values gives an integer number of days in PostgreSQL. The filter compares the column with
a computed constant (`'2026-12-01' - 30 days`), not `now() - ordered_at > 30 days`, so it stays index-friendly.
Order 18 (2026-11-20) is only 11 days old and is excluded. MySQL would use `DATEDIFF('2026-12-01', ordered_at)`
and `ordered_at < '2026-12-01' - INTERVAL 30 DAY`; SQLite `julianday('2026-12-01') - julianday(ordered_at)`.

</details>

### E7. Duplicate emails

A newsletter sign-up table was filled without validation. Find the email addresses that appear more than once,
treating `Alice@Example.com ` and `alice@example.com` as the same address. Then list every duplicated row.

```sql
CREATE TABLE signups (
    signup_id  integer PRIMARY KEY,
    email      text NOT NULL,
    signed_at  timestamptz NOT NULL
);
INSERT INTO signups VALUES
 (1, 'alice@example.com',   '2026-01-02 10:00+00'),
 (2, 'bob@example.com',     '2026-01-03 11:00+00'),
 (3, 'Alice@Example.com ',  '2026-02-10 09:00+00'),
 (4, 'carol@example.com',   '2026-02-11 12:00+00'),
 (5, 'bob@example.com',     '2026-03-01 08:00+00'),
 (6, 'ALICE@example.com',   '2026-03-05 18:00+00'),
 (7, 'dave@example.com',    '2026-03-09 07:30+00');
```

```text
CREATE TABLE
INSERT 0 7
```

<details><summary>Hint</summary>

Group by a normalized expression (`lower(trim(email))`) and keep groups with `count(*) > 1`. For the second part,
a window `count(*) OVER (PARTITION BY ...)` keeps the individual rows.

</details>

<details><summary>Solution</summary>

The groups:

```sql
SELECT lower(trim(email)) AS email_norm, count(*) AS copies
FROM signups
GROUP BY lower(trim(email))
HAVING count(*) > 1
ORDER BY email_norm;
```

```text
    email_norm     | copies
-------------------+--------
 alice@example.com |      3
 bob@example.com   |      2
(2 rows)
```

Every duplicated row, with its position inside the group:

```sql
SELECT signup_id, email, signed_at::date,
       row_number() OVER w AS nth, count(*) OVER w AS copies
FROM signups
WINDOW w AS (PARTITION BY lower(trim(email)) ORDER BY signed_at
             ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
ORDER BY lower(trim(email)), signed_at;
```

```text
 signup_id |       email        | signed_at  | nth | copies
-----------+--------------------+------------+-----+--------
         1 | alice@example.com  | 2026-01-02 |   1 |      3
         3 | Alice@Example.com  | 2026-02-10 |   2 |      3
         6 | ALICE@example.com  | 2026-03-05 |   3 |      3
         2 | bob@example.com    | 2026-01-03 |   1 |      2
         5 | bob@example.com    | 2026-03-01 |   2 |      2
         4 | carol@example.com  | 2026-02-11 |   1 |      1
         7 | dave@example.com   | 2026-03-09 |   1 |      1
(7 rows)
```

That second query lists all rows; wrap it in a subquery with `WHERE copies > 1` to keep only duplicates, or
`WHERE nth > 1` to get the rows a clean-up would delete (exercise E49 does the delete). The `GROUP BY` version
answers "which values" and is cheaper; the window version answers "which rows" without a self-join.
A self-join (`JOIN signups b ON lower(trim(a.email)) = lower(trim(b.email)) AND a.signup_id <> b.signup_id`) also
works but multiplies rows when a value occurs three times, so it needs `DISTINCT`. To prevent the problem, add a
unique index on the expression: `CREATE UNIQUE INDEX ON signups (lower(trim(email)))` (see
[02-data-types-tables-and-constraints.md](02-data-types-tables-and-constraints.md)).

</details>

## 3. Joins (E8-E15)

Theory: [03-joins-set-operations-and-subqueries.md](03-joins-set-operations-and-subqueries.md).

### E8. Customers who never ordered

List the customers who have never placed an order. Write it three ways and compare.

<details><summary>Hint</summary>

This is an anti-join: `NOT EXISTS`, `LEFT JOIN ... WHERE right.key IS NULL`, or `NOT IN`. One of the three has a
trap with NULLs.

</details>

<details><summary>Solution</summary>

`NOT EXISTS` states the question directly:

```sql
SELECT c.customer_id, c.name
FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id)
ORDER BY c.customer_id;
```

```text
 customer_id |    name
-------------+------------
           8 | Hugo Silva
          10 | Jonas Berg
(2 rows)
```

`LEFT JOIN` and keep the rows that found no partner:

```sql
SELECT c.customer_id, c.name
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL
ORDER BY c.customer_id;
```

```text
 customer_id |    name
-------------+------------
           8 | Hugo Silva
          10 | Jonas Berg
(2 rows)
```

`NOT IN` gives the same answer here only because `orders.customer_id` is `NOT NULL`. If the subquery ever yields a
NULL, `x NOT IN (..., NULL)` is never TRUE, and the query silently returns nothing:

```sql
SELECT count(*) AS not_in_rows
FROM customers c
WHERE c.customer_id NOT IN (SELECT customer_id FROM orders
                            UNION ALL SELECT NULL);
```

```text
 not_in_rows
-------------
           0
(1 row)
```

PostgreSQL plans `NOT EXISTS` and the `LEFT JOIN ... IS NULL` form identically (a hash anti join), so pick the one
that reads best; `NOT EXISTS` also cannot produce duplicates. Avoid `NOT IN` with subqueries.

</details>

### E9. Employees earning more than their manager

Find every employee whose salary is higher than their direct manager's salary.

<details><summary>Hint</summary>

Join `employees` to itself: one alias for the employee, one for the manager, joined on
`e.manager_id = m.employee_id`.

</details>

<details><summary>Solution</summary>

```sql
SELECT e.name AS employee, e.salary, m.name AS manager, m.salary AS manager_salary
FROM employees e
JOIN employees m ON m.employee_id = e.manager_id
WHERE e.salary > m.salary;
```

```text
 employee | salary | manager | manager_salary
----------+--------+---------+----------------
(0 rows)
```

Nobody does, in this data. An empty result is a valid answer, but you should convince yourself the query is right.
Give Luca Romano a raise inside a transaction and run it again:

```sql
BEGIN;
UPDATE employees SET salary = 99000 WHERE name = 'Luca Romano';
SELECT e.name AS employee, e.salary, m.name AS manager, m.salary AS manager_salary
FROM employees e
JOIN employees m ON m.employee_id = e.manager_id
WHERE e.salary > m.salary;
ROLLBACK;
```

```text
BEGIN
UPDATE 1
  employee   |  salary  |   manager   | manager_salary
-------------+----------+-------------+----------------
 Luca Romano | 99000.00 | Paolo Ricci |       95000.00
(1 row)

ROLLBACK
```

The inner join drops Sofia Conti (no manager), which is what we want here. A correlated version
(`WHERE salary > (SELECT salary FROM employees m WHERE m.employee_id = e.manager_id)`) gives the same rows, but
cannot show the manager's name without a second subquery.

</details>

### E10. Order totals with customer names

For every order, show the order id, the customer name, the status, the number of distinct products and the
order total. Sort by order id.

<details><summary>Hint</summary>

Join three tables and group by the order. In PostgreSQL you may group by the primary key alone and still select
other columns of that table (functional dependency).

</details>

<details><summary>Solution</summary>

```sql
SELECT o.order_id, c.name AS customer, o.status,
       count(*) AS lines,
       sum(oi.quantity * oi.unit_price) AS total
FROM orders o
JOIN customers c    ON c.customer_id = o.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY o.order_id, c.customer_id
ORDER BY o.order_id;
```

```text
 order_id |    customer    |  status   | lines |  total
----------+----------------+-----------+-------+---------
        1 | Alice Martin   | delivered |     2 | 1328.90
        2 | Bruno Rossi    | delivered |     2 |  134.97
        3 | Alice Martin   | delivered |     2 |  180.00
        4 | Chiara Bianchi | cancelled |     1 | 2199.00
        5 | David Smith    | delivered |     2 |  292.50
        6 | Eva Novak      | shipped   |     2 |  517.00
        7 | Bruno Rossi    | delivered |     3 | 1547.80
        8 | Frank Müller   | delivered |     2 |  115.00
        9 | Grace Lee      | paid      |     1 |   79.00
       10 | Alice Martin   | delivered |     1 |   39.99
       11 | David Smith    | shipped   |     2 | 2288.00
       12 | Chiara Bianchi | delivered |     1 |  649.00
       13 | Ines García    | pending   |     2 |  444.00
       14 | Frank Müller   | delivered |     2 |  149.97
       15 | Bruno Rossi    | paid      |     1 |   45.50
       16 | Eva Novak      | delivered |     2 |  407.00
       17 | Grace Lee      | cancelled |     1 |   35.00
       18 | Alice Martin   | pending   |     2 | 1388.00
(18 rows)
```

`GROUP BY o.order_id, c.customer_id` is enough because `o.status` depends on `o.order_id` and `c.name` on
`c.customer_id` (both primary keys); the SQL standard calls this functional dependency, and PostgreSQL, MySQL
(with `ONLY_FULL_GROUP_BY`) and SQLite accept it. An order without items would vanish because of the inner join;
use `LEFT JOIN order_items` and `coalesce(sum(...), 0)` if such orders can exist.

</details>

### E11. Products not sold recently

Which products have not been ordered (in a non-cancelled order) since 2026-07-01?

<details><summary>Hint</summary>

This is an anti-join again, but the condition on orders must go inside the subquery (or into the `ON` clause),
not into the outer `WHERE`.

</details>

<details><summary>Solution</summary>

```sql
SELECT p.sku, p.name
FROM products p
WHERE NOT EXISTS (
    SELECT 1
    FROM order_items oi
    JOIN orders o ON o.order_id = oi.order_id
    WHERE oi.product_id = p.product_id
      AND o.ordered_at >= '2026-07-01'
      AND o.status <> 'cancelled')
ORDER BY p.sku;
```

```text
   sku   |        name
---------+--------------------
 ACC-001 | Wireless Mouse
 BOK-003 | Il Nome della Rosa
 HOM-001 | Desk Lamp
 KIT-002 | Chef Knife
 LAP-002 | ProBook 16
(5 rows)
```

The classic mistake with the `LEFT JOIN` form is to put the date filter in `WHERE`:

```sql
SELECT count(*) AS wrong_rows
FROM products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
LEFT JOIN orders o       ON o.order_id = oi.order_id
WHERE o.ordered_at >= '2026-07-01' AND o.order_id IS NULL;
```

```text
 wrong_rows
------------
          0
(1 row)
```

`o.ordered_at >= ...` is never TRUE when `o` is NULL-extended, so it cancels the outer join and returns nothing.
The correct `LEFT JOIN` version moves the conditions into the `ON` clause of a derived table:

```sql
SELECT p.sku, p.name
FROM products p
LEFT JOIN (SELECT oi.product_id
           FROM order_items oi
           JOIN orders o ON o.order_id = oi.order_id
           WHERE o.ordered_at >= '2026-07-01' AND o.status <> 'cancelled') recent
       ON recent.product_id = p.product_id
WHERE recent.product_id IS NULL
ORDER BY p.sku;
```

```text
   sku   |        name
---------+--------------------
 ACC-001 | Wireless Mouse
 BOK-003 | Il Nome della Rosa
 HOM-001 | Desk Lamp
 KIT-002 | Chef Knife
 LAP-002 | ProBook 16
(5 rows)
```

Same result, more text: `NOT EXISTS` wins for readability.

</details>

### E12. Categories with their parent

List every category with the name of its parent category; top-level categories show `(top level)`.

<details><summary>Hint</summary>

A self-join on `categories`. An inner join would lose the categories that have no parent.

</details>

<details><summary>Solution</summary>

```sql
SELECT c.category_id, c.name, coalesce(p.name, '(top level)') AS parent
FROM categories c
LEFT JOIN categories p ON p.category_id = c.parent_id
ORDER BY c.category_id;
```

```text
 category_id |    name     |   parent
-------------+-------------+-------------
           1 | Electronics | (top level)
           2 | Computers   | Electronics
           3 | Laptops     | Computers
           4 | Accessories | Computers
           5 | Audio       | Electronics
           6 | Home        | (top level)
           7 | Kitchen     | Home
           8 | Books       | (top level)
(8 rows)
```

This only goes one level up. For the full path ("Electronics > Computers > Laptops") you need recursion: E39.

</details>

### E13. Products bought together

Which pairs of products appear together in the same order, and how often? Show each pair once.

<details><summary>Hint</summary>

Self-join `order_items` on `order_id`. `a.product_id < b.product_id` removes both the pair of a product with itself
and the mirrored duplicate (B,A).

</details>

<details><summary>Solution</summary>

```sql
SELECT pa.name AS product_a, pb.name AS product_b, count(*) AS orders_together
FROM order_items a
JOIN order_items b ON b.order_id = a.order_id AND a.product_id < b.product_id
JOIN products pa ON pa.product_id = a.product_id
JOIN products pb ON pb.product_id = b.product_id
GROUP BY pa.name, pb.name
HAVING count(*) >= 2
ORDER BY orders_together DESC, product_a;
```

```text
  product_a   |     product_b      | orders_together
--------------+--------------------+-----------------
 Learning SQL | Database Internals |               2
 UltraBook 14 | Wireless Mouse     |               2
(2 rows)
```

With `<>` instead of `<` each pair would be counted twice (A,B and B,A). This "market basket" query grows
quadratically with the number of lines per order, so on real data restrict it to a time window first.
Remove the `HAVING` to see all 12 distinct pairs.

</details>

### E14. Orders that can be fulfilled from stock

For the open orders (`pending` or `paid`), find those where **every** item is in stock in the quantity ordered.

<details><summary>Hint</summary>

"Every item satisfies X" is "no item violates X": `NOT EXISTS (an item with quantity > stock)`.

</details>

<details><summary>Solution</summary>

```sql
SELECT o.order_id, o.status
FROM orders o
WHERE o.status IN ('pending', 'paid')
  AND NOT EXISTS (
      SELECT 1
      FROM order_items oi
      JOIN products p ON p.product_id = oi.product_id
      WHERE oi.order_id = o.order_id
        AND p.stock < oi.quantity)
ORDER BY o.order_id;
```

```text
 order_id | status
----------+---------
        9 | paid
       13 | pending
       15 | paid
       18 | pending
(4 rows)
```

All four can be shipped. To test the query, empty the stock of the Espresso Machine (ordered in order 13) inside a
transaction:

```sql
BEGIN;
UPDATE products SET stock = 0 WHERE sku = 'KIT-001';
SELECT o.order_id,
       bool_and(p.stock >= oi.quantity) AS fulfillable,
       string_agg(p.name, ', ') FILTER (WHERE p.stock < oi.quantity) AS missing
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
JOIN products p     ON p.product_id = oi.product_id
WHERE o.status IN ('pending', 'paid')
GROUP BY o.order_id
ORDER BY o.order_id;
ROLLBACK;
```

```text
BEGIN
UPDATE 1
 order_id | fulfillable |     missing
----------+-------------+------------------
        9 | t           | (null)
       13 | f           | Espresso Machine
       15 | t           | (null)
       18 | t           | (null)
(4 rows)

ROLLBACK
```

The second form uses aggregation (`bool_and` is PostgreSQL's spelling of the standard `EVERY`) and can also say
which product is missing. In MySQL use `MIN(p.stock >= oi.quantity) = 1`. An order with no items at all passes the
`NOT EXISTS` test (vacuous truth) but disappears from the aggregate version; decide which one you want.

</details>

### E15. Customers who bought every Audio product (relational division)

Find the customers who have bought **all** the products in the Audio category (in any orders, cancelled excluded).

<details><summary>Hint</summary>

Two classic approaches: double negation ("there is no Audio product that the customer has not bought"), or
counting (the number of distinct Audio products the customer bought equals the number of Audio products).

</details>

<details><summary>Solution</summary>

Counting:

```sql
SELECT c.name
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id AND o.status <> 'cancelled'
JOIN order_items oi ON oi.order_id = o.order_id
JOIN products p     ON p.product_id = oi.product_id
JOIN categories k   ON k.category_id = p.category_id AND k.name = 'Audio'
GROUP BY c.customer_id, c.name
HAVING count(DISTINCT p.product_id) =
       (SELECT count(*) FROM products p2
        JOIN categories k2 ON k2.category_id = p2.category_id
        WHERE k2.name = 'Audio');
```

```text
   name
-----------
 Eva Novak
(1 row)
```

Double `NOT EXISTS`:

```sql
SELECT c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM products p
    JOIN categories k ON k.category_id = p.category_id
    WHERE k.name = 'Audio'
      AND NOT EXISTS (
          SELECT 1 FROM orders o
          JOIN order_items oi ON oi.order_id = o.order_id
          WHERE o.customer_id = c.customer_id
            AND o.status <> 'cancelled'
            AND oi.product_id = p.product_id));
```

```text
   name
-----------
 Eva Novak
(1 row)
```

Eva bought both Audio products in order 16; Bruno, David and Grace bought only one each. The counting version is
easier to read and extend ("at least 2 of the 3"); `count(DISTINCT ...)` matters because a customer can buy the same
product twice. The double negation has an edge case: if the divisor is empty (no Audio products), **every**
customer qualifies, while the counting version (with its inner joins) returns nobody. Choose deliberately.

</details>

## 4. Aggregation (E16-E22)

Theory: [04-aggregation-and-grouping.md](04-aggregation-and-grouping.md).

### E16. Monthly revenue

Show the revenue of each month of 2026, excluding cancelled orders, with the number of orders.

<details><summary>Hint</summary>

Truncate the timestamp to the month and group by it. Count orders with `count(DISTINCT o.order_id)`, because the
join with `order_items` produces one row per line, not per order.

</details>

<details><summary>Solution</summary>

```sql
SELECT date_trunc('month', o.ordered_at)::date AS month,
       count(DISTINCT o.order_id)              AS orders,
       sum(oi.quantity * oi.unit_price)        AS revenue
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.status <> 'cancelled'
  AND o.ordered_at >= '2026-01-01' AND o.ordered_at < '2027-01-01'
GROUP BY 1
ORDER BY 1;
```

```text
   month    | orders | revenue
------------+--------+---------
 2026-01-01 |      2 | 1463.87
 2026-02-01 |      1 |  180.00
 2026-03-01 |      2 |  809.50
 2026-04-01 |      2 | 1662.80
 2026-05-01 |      1 |   79.00
 2026-06-01 |      2 | 2327.99
 2026-07-01 |      1 |  649.00
 2026-08-01 |      2 |  593.97
 2026-09-01 |      1 |   45.50
 2026-10-01 |      1 |  407.00
 2026-11-01 |      1 | 1388.00
(11 rows)
```

`count(*)` would count order lines (2 in January for order 1 alone). Months with no revenue are simply missing;
E43 and recipe R2 show how to fill them with zeros. MySQL: `DATE_FORMAT(ordered_at, '%Y-%m-01')`; SQLite:
`strftime('%Y-%m', ordered_at)`. Note that `date_trunc` on a `timestamptz` truncates in the session time zone
(UTC here); in another zone, an order at 23:30 UTC on the last day of a month may land in the next month.

</details>

### E17. Repeat customers

Which customers have placed at least three orders (any status)? Show the count and the date of their last order.

<details><summary>Hint</summary>

`WHERE` filters rows before grouping; `HAVING` filters groups after.

</details>

<details><summary>Solution</summary>

```sql
SELECT c.name, count(*) AS orders, max(o.ordered_at)::date AS last_order
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.customer_id, c.name
HAVING count(*) >= 3
ORDER BY orders DESC, c.name;
```

```text
     name     | orders | last_order
--------------+--------+------------
 Alice Martin |      4 | 2026-11-20
 Bruno Rossi  |      3 | 2026-09-09
(2 rows)
```

`HAVING count(*) >= 3` cannot be written in `WHERE` because the count does not exist yet when `WHERE` runs. In
PostgreSQL you cannot reference the alias `orders` in `HAVING` (MySQL and SQLite allow it, as an extension).

</details>

### E18. Average order value per country (average of what?)

Compute the average order value per customer country, for non-cancelled orders.

<details><summary>Hint</summary>

`avg(quantity * unit_price)` after joining `order_items` averages **lines**, not orders. Compute order totals first,
then average them.

</details>

<details><summary>Solution</summary>

The tempting but wrong query:

```sql
SELECT c.country, round(avg(oi.quantity * oi.unit_price), 2) AS avg_line_value
FROM customers c
JOIN orders o       ON o.customer_id = c.customer_id AND o.status <> 'cancelled'
JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY c.country
ORDER BY c.country;
```

```text
 country | avg_line_value
---------+----------------
 CZ      |         231.00
 DE      |          66.24
 ES      |         222.00
 FR      |         419.56
 GB      |         645.13
 IT      |         339.61
 US      |          79.00
(7 rows)
```

The right one aggregates in two steps:

```sql
WITH order_totals AS (
    SELECT o.order_id, o.customer_id, sum(oi.quantity * oi.unit_price) AS total
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.order_id
    WHERE o.status <> 'cancelled'
    GROUP BY o.order_id
)
SELECT c.country, count(*) AS orders, round(avg(t.total), 2) AS avg_order_value
FROM order_totals t
JOIN customers c ON c.customer_id = t.customer_id
GROUP BY c.country
ORDER BY avg_order_value DESC;
```

```text
 country | orders | avg_order_value
---------+--------+-----------------
 GB      |      2 |         1290.25
 FR      |      4 |          734.22
 IT      |      4 |          594.32
 CZ      |      2 |          462.00
 ES      |      1 |          444.00
 DE      |      2 |          132.49
 US      |      1 |           79.00
(7 rows)
```

France has 4 orders with 7 lines: averaging lines almost halves the figure (419.56 instead of 734.22). The general rule: aggregate at the grain the
question is about. A one-step alternative is `sum(quantity * unit_price) / count(DISTINCT o.order_id)`, which is
correct for an average but does not generalize to medians or maximums of order totals.

</details>

### E19. Order status counts in one row (pivot)

Produce a single row with the number of orders in each status, one column per status, plus a total.

<details><summary>Hint</summary>

Conditional aggregation: `count(*) FILTER (WHERE status = 'paid')` (standard SQL, PostgreSQL and SQLite) or
`sum(CASE WHEN ... THEN 1 ELSE 0 END)` (everywhere).

</details>

<details><summary>Solution</summary>

```sql
SELECT count(*) FILTER (WHERE status = 'pending')   AS pending,
       count(*) FILTER (WHERE status = 'paid')      AS paid,
       count(*) FILTER (WHERE status = 'shipped')   AS shipped,
       count(*) FILTER (WHERE status = 'delivered') AS delivered,
       count(*) FILTER (WHERE status = 'cancelled') AS cancelled,
       count(*)                                     AS total
FROM orders;
```

```text
 pending | paid | shipped | delivered | cancelled | total
---------+------+---------+-----------+-----------+-------
       2 |    2 |       2 |        10 |         2 |    18
(1 row)
```

MySQL and MariaDB have no `FILTER`; a boolean is 0/1 there, so `SUM(condition)` is the shortest form:

```sql
SELECT SUM(status = 'pending')   AS pending,
       SUM(status = 'paid')      AS paid,
       SUM(status = 'shipped')   AS shipped,
       SUM(status = 'delivered') AS delivered,
       SUM(status = 'cancelled') AS cancelled,
       COUNT(*)                  AS total
FROM orders;
```

```text
+---------+------+---------+-----------+-----------+-------+
| pending | paid | shipped | delivered | cancelled | total |
+---------+------+---------+-----------+-----------+-------+
|       2 |    2 |       2 |        10 |         2 |    18 |
+---------+------+---------+-----------+-----------+-------+
```

The fully portable spelling is `SUM(CASE WHEN status = 'paid' THEN 1 ELSE 0 END)`. Columns of a pivot must be
known when the query is written; a dynamic set of columns needs dynamic SQL or a client-side pivot (or
`crosstab()` from the `tablefunc` extension, recipe R21). Pivoting per month is the same pattern with
`GROUP BY month`:

```sql
SELECT to_char(ordered_at, 'YYYY-"Q"Q') AS quarter,
       count(*) FILTER (WHERE status IN ('delivered', 'shipped')) AS fulfilled,
       count(*) FILTER (WHERE status IN ('pending', 'paid'))      AS open,
       count(*) FILTER (WHERE status = 'cancelled')               AS cancelled
FROM orders
GROUP BY 1
ORDER BY 1;
```

```text
 quarter | fulfilled | open | cancelled
---------+-----------+------+-----------
 2026-Q1 |         5 |    0 |         1
 2026-Q2 |         4 |    1 |         0
 2026-Q3 |         2 |    2 |         0
 2026-Q4 |         1 |    1 |         1
(4 rows)
```

</details>

### E20. Median order value

Compute the median total of non-cancelled orders. Then do it in MySQL, which has no median function.

<details><summary>Hint</summary>

PostgreSQL has the ordered-set aggregates `percentile_cont(0.5) WITHIN GROUP (ORDER BY x)` (interpolated) and
`percentile_disc` (an actual value). Without them, number the rows and pick the middle one or two.

</details>

<details><summary>Solution</summary>

```sql
WITH t AS (
    SELECT o.order_id, sum(oi.quantity * oi.unit_price) AS total
    FROM orders o JOIN order_items oi USING (order_id)
    WHERE o.status <> 'cancelled'
    GROUP BY o.order_id
)
SELECT count(*) AS n,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY total) AS median_cont,
       percentile_disc(0.5) WITHIN GROUP (ORDER BY total) AS median_disc,
       round(avg(total), 2) AS mean
FROM t;
```

```text
 n  | median_cont | median_disc |  mean
----+-------------+-------------+--------
 16 |      349.75 |      292.50 | 600.41
(1 row)
```

There are 16 orders, an even number: `percentile_cont` averages the 8th and 9th values (292.50 and 407.00),
`percentile_disc` returns the 8th. The mean is far higher than the median because two laptop orders skew it; this
is why medians are used for prices and incomes.

MySQL 8.4 (works in MariaDB and SQLite too): rank the rows in both directions; the median rows are those whose
position is within one of the middle.

```sql
WITH t AS (
    SELECT o.order_id, SUM(oi.quantity * oi.unit_price) AS total
    FROM orders o JOIN order_items oi USING (order_id)
    WHERE o.status <> 'cancelled'
    GROUP BY o.order_id
), r AS (
    SELECT total,
           ROW_NUMBER() OVER (ORDER BY total) AS rn,
           COUNT(*)     OVER ()               AS n
    FROM t
)
SELECT AVG(total) AS median
FROM r
WHERE rn IN (FLOOR((n + 1) / 2), CEIL((n + 1) / 2));
```

```text
+------------+
| median     |
+------------+
| 349.750000 |
+------------+
```

For odd `n` both expressions give the same row; for even `n` they give the two middle rows. MariaDB also has
`MEDIAN(x) OVER ()` and `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY x) OVER ()` as window functions.

</details>

### E21. Share of revenue per category

For each (leaf) category, show its revenue (non-cancelled orders) and its percentage of total revenue.

<details><summary>Hint</summary>

Group by category, then divide by `sum(revenue) OVER ()`: a window over the grouped result.

</details>

<details><summary>Solution</summary>

```sql
SELECT k.name AS category,
       sum(oi.quantity * oi.unit_price) AS revenue,
       round(100 * sum(oi.quantity * oi.unit_price)
                 / sum(sum(oi.quantity * oi.unit_price)) OVER (), 1) AS pct
FROM order_items oi
JOIN orders o     ON o.order_id = oi.order_id AND o.status <> 'cancelled'
JOIN products p   ON p.product_id = oi.product_id
JOIN categories k ON k.category_id = p.category_id
GROUP BY k.name
ORDER BY revenue DESC;
```

```text
  category   | revenue | pct
-------------+---------+------
 Laptops     | 6695.00 | 69.7
 Kitchen     | 1006.00 | 10.5
 Audio       |  974.00 | 10.1
 Accessories |  493.20 |  5.1
 Books       |  368.43 |  3.8
 Home        |   70.00 |  0.7
(6 rows)
```

`sum(sum(x)) OVER ()` looks odd but is legal: window functions run after `GROUP BY`, so the inner `sum` is the
group aggregate and the outer one is a window over all groups. The alternative is a scalar subquery computing the
total, which scans the data twice. Multiply by `100` before dividing when working with integers (integer division
truncates); here the values are `numeric`, so order does not matter. Laptops is a child of Computers, which is a
child of Electronics: E42 rolls revenue up the category tree.

</details>

### E22. Salary statistics per department, with a grand total

For each department show headcount, min, max and average salary, and the ratio between the highest and lowest
salary. Add a grand-total row.

<details><summary>Hint</summary>

`GROUP BY ROLLUP (department)` adds a super-aggregate row where `department` is NULL. `GROUPING(department)`
tells that row apart from a real NULL.

</details>

<details><summary>Solution</summary>

```sql
SELECT CASE WHEN grouping(department) = 1 THEN 'ALL' ELSE department END AS department,
       count(*)                        AS headcount,
       min(salary)                     AS min_salary,
       max(salary)                     AS max_salary,
       round(avg(salary), 0)           AS avg_salary,
       round(max(salary) / min(salary), 2) AS max_min_ratio
FROM employees
GROUP BY ROLLUP (department)
ORDER BY grouping(department), department;
```

```text
 department  | headcount | min_salary | max_salary | avg_salary | max_min_ratio
-------------+-----------+------------+------------+------------+---------------
 Engineering |         5 |   72000.00 |  120000.00 |      92000 |          1.67
 Management  |         1 |  150000.00 |  150000.00 |     150000 |          1.00
 Sales       |         3 |   61000.00 |  105000.00 |      78000 |          1.72
 Support     |         3 |   52000.00 |   70000.00 |      58000 |          1.35
 ALL         |        12 |   52000.00 |  150000.00 |      84833 |          2.88
(5 rows)
```

`ROLLUP (a)` is shorthand for `GROUPING SETS ((a), ())`. MySQL 8.4 writes `GROUP BY department WITH ROLLUP` (it
also accepts `GROUPING()`); SQLite has no `ROLLUP`, so append the total with `UNION ALL`.

MySQL 8.4:

```sql
SELECT IF(GROUPING(department), 'ALL', department) AS department,
       COUNT(*) AS headcount, ROUND(AVG(salary)) AS avg_salary
FROM employees
GROUP BY department WITH ROLLUP;
```

```text
+-------------+-----------+------------+
| department  | headcount | avg_salary |
+-------------+-----------+------------+
| Engineering |         5 |      92000 |
| Management  |         1 |     150000 |
| Sales       |         3 |      78000 |
| Support     |         3 |      58000 |
| ALL         |        12 |      84833 |
+-------------+-----------+------------+
```

</details>

## 5. Subqueries (E23-E28)

Theory: [03-joins-set-operations-and-subqueries.md](03-joins-set-operations-and-subqueries.md).

### E23. Second highest salary

Return the second highest **distinct** salary in the company. If there is none, return NULL (one row, not zero
rows).

<details><summary>Hint</summary>

Three classic answers: `max` of the salaries below the maximum; `DISTINCT ... ORDER BY ... OFFSET 1`; or
`dense_rank() = 2`. Wrapping a query in a scalar subquery turns "no row" into NULL.

</details>

<details><summary>Solution</summary>

Nested `max`:

```sql
SELECT max(salary) AS second_highest
FROM employees
WHERE salary < (SELECT max(salary) FROM employees);
```

```text
 second_highest
----------------
      120000.00
(1 row)
```

`OFFSET`, wrapped in a scalar subquery so that an empty result becomes NULL:

```sql
SELECT (SELECT DISTINCT salary FROM employees
        ORDER BY salary DESC
        OFFSET 1 ROWS FETCH NEXT 1 ROW ONLY) AS second_highest;
```

```text
 second_highest
----------------
      120000.00
(1 row)
```

`dense_rank`, which generalizes to the Nth highest:

```sql
SELECT (SELECT DISTINCT salary
        FROM (SELECT salary, dense_rank() OVER (ORDER BY salary DESC) AS dr FROM employees) t
        WHERE dr = 2) AS second_highest;
```

```text
 second_highest
----------------
      120000.00
(1 row)
```

Check the "no second value" case with a department that has only one employee:

```sql
SELECT (SELECT DISTINCT salary FROM employees WHERE department = 'Management'
        ORDER BY salary DESC OFFSET 1 LIMIT 1) AS second_in_management;
```

```text
 second_in_management
----------------------
               (null)
(1 row)
```

Comparison: the nested `max` returns NULL naturally (aggregate over zero rows) and only works for N = 2. The
`OFFSET` form needs `DISTINCT`, otherwise a tie at the top (two people at 150000) would return the maximum again.
`dense_rank` is the general tool: "4th highest" is `dr = 4`, and with `PARTITION BY department` it becomes E29.

</details>

### E24. Products priced above their category average

List the products whose price is above the average price of their own category.

<details><summary>Hint</summary>

A correlated subquery computes the average for the current row's category. A window function `avg(price) OVER
(PARTITION BY category_id)` does the same in one pass.

</details>

<details><summary>Solution</summary>

Correlated subquery:

```sql
SELECT p.name, p.category_id, p.price
FROM products p
WHERE p.price > (SELECT avg(p2.price) FROM products p2 WHERE p2.category_id = p.category_id)
ORDER BY p.category_id, p.price DESC;
```

```text
            name             | category_id |  price
-----------------------------+-------------+---------
 ProBook 16                  |           3 | 2199.00
 Mechanical Keyboard         |           4 |   89.00
 Noise-Cancelling Headphones |           5 |  249.00
 Espresso Machine            |           7 |  399.00
 Database Internals          |           8 |   54.99
 Learning SQL                |           8 |   39.99
(6 rows)
```

Window function, which can also show the average:

```sql
SELECT name, category_id, price, round(cat_avg, 2) AS cat_avg
FROM (SELECT p.*, avg(price) OVER (PARTITION BY category_id) AS cat_avg FROM products p) t
WHERE price > cat_avg
ORDER BY category_id, price DESC;
```

```text
            name             | category_id |  price  | cat_avg
-----------------------------+-------------+---------+---------
 ProBook 16                  |           3 | 2199.00 | 1382.33
 Mechanical Keyboard         |           4 |   89.00 |   54.80
 Noise-Cancelling Headphones |           5 |  249.00 |  164.00
 Espresso Machine            |           7 |  399.00 |  167.67
 Database Internals          |           8 |   54.99 |   36.49
 Learning SQL                |           8 |   39.99 |   36.49
(6 rows)
```

Home has a single product, which can never be above its own average, so no Home row appears. The planner may execute the correlated subquery once per row; the window version sorts once. On large
tables the window version (or a join to a grouped derived table) is usually faster, and it is the only one that
can display the average without computing it twice.

</details>

### E25. Customers whose latest order is still open or cancelled

Find the customers whose most recent order is `pending`, `paid` or `cancelled`.

<details><summary>Hint</summary>

First find each customer's latest order, then filter on its status. Filtering on status first answers a different
question ("customers who have an open order").

</details>

<details><summary>Solution</summary>

```sql
SELECT c.name, o.order_id, o.status, o.ordered_at::date
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
WHERE o.ordered_at = (SELECT max(o2.ordered_at) FROM orders o2 WHERE o2.customer_id = c.customer_id)
  AND o.status IN ('pending', 'paid', 'cancelled')
ORDER BY c.name;
```

```text
     name     | order_id |  status   | ordered_at
--------------+----------+-----------+------------
 Alice Martin |       18 | pending   | 2026-11-20
 Bruno Rossi  |       15 | paid      | 2026-09-09
 Grace Lee    |       17 | cancelled | 2026-10-30
 Ines García  |       13 | pending   | 2026-08-03
(4 rows)
```

Bruno has an open order (15, paid) and it is also his latest, so he is included. Chiara has a cancelled order
(4), but her latest (12) is delivered, so she is not. If two orders of a customer could share the same
`ordered_at`, the `max()` comparison would return both: E26 shows tie-safe "latest row" techniques.

</details>

### E26. Latest order per customer (three ways)

For every customer who has orders, return the full row of their most recent order.

<details><summary>Hint</summary>

PostgreSQL: `DISTINCT ON`. Standard: `row_number() OVER (PARTITION BY ... ORDER BY ... DESC) = 1`. Also: a
`LATERAL` subquery with `LIMIT 1` per customer.

</details>

<details><summary>Solution</summary>

`DISTINCT ON` (PostgreSQL only) keeps the first row of each group in `ORDER BY` order:

```sql
SELECT DISTINCT ON (customer_id) customer_id, order_id, status, ordered_at::date
FROM orders
ORDER BY customer_id, ordered_at DESC, order_id DESC;
```

```text
 customer_id | order_id |  status   | ordered_at
-------------+----------+-----------+------------
           1 |       18 | pending   | 2026-11-20
           2 |       15 | paid      | 2026-09-09
           3 |       12 | delivered | 2026-07-07
           4 |       11 | shipped   | 2026-06-18
           5 |       16 | delivered | 2026-10-12
           6 |       14 | delivered | 2026-08-21
           7 |       17 | cancelled | 2026-10-30
           9 |       13 | pending   | 2026-08-03
(8 rows)
```

`row_number()` (all four engines):

```sql
SELECT customer_id, order_id, status, ordered_at::date
FROM (SELECT o.*, row_number() OVER (PARTITION BY customer_id
                                     ORDER BY ordered_at DESC, order_id DESC) AS rn
      FROM orders o) t
WHERE rn = 1
ORDER BY customer_id;
```

```text
 customer_id | order_id |  status   | ordered_at
-------------+----------+-----------+------------
           1 |       18 | pending   | 2026-11-20
           2 |       15 | paid      | 2026-09-09
           3 |       12 | delivered | 2026-07-07
           4 |       11 | shipped   | 2026-06-18
           5 |       16 | delivered | 2026-10-12
           6 |       14 | delivered | 2026-08-21
           7 |       17 | cancelled | 2026-10-30
           9 |       13 | pending   | 2026-08-03
(8 rows)
```

`LATERAL` (PostgreSQL, MySQL 8.0.14+; not MariaDB or SQLite), which also includes customers without orders when
written as a `LEFT JOIN`:

```sql
SELECT c.customer_id, c.name, lo.order_id, lo.status, lo.ordered_at::date
FROM customers c
LEFT JOIN LATERAL (SELECT o.order_id, o.status, o.ordered_at
                   FROM orders o
                   WHERE o.customer_id = c.customer_id
                   ORDER BY o.ordered_at DESC, o.order_id DESC
                   LIMIT 1) lo ON true
ORDER BY c.customer_id;
```

```text
 customer_id |      name      | order_id |  status   | ordered_at
-------------+----------------+----------+-----------+------------
           1 | Alice Martin   |       18 | pending   | 2026-11-20
           2 | Bruno Rossi    |       15 | paid      | 2026-09-09
           3 | Chiara Bianchi |       12 | delivered | 2026-07-07
           4 | David Smith    |       11 | shipped   | 2026-06-18
           5 | Eva Novak      |       16 | delivered | 2026-10-12
           6 | Frank Müller   |       14 | delivered | 2026-08-21
           7 | Grace Lee      |       17 | cancelled | 2026-10-30
           8 | Hugo Silva     |   (null) | (null)    | (null)
           9 | Ines García    |       13 | pending   | 2026-08-03
          10 | Jonas Berg     |   (null) | (null)    | (null)
(10 rows)
```

Comparison: all three are deterministic because the sort ends with the unique `order_id`. `DISTINCT ON` is the
shortest and sorts the whole table once. `row_number()` is portable and is the one to use outside PostgreSQL.
`LATERAL ... LIMIT 1` performs one index probe per customer: with an index on `(customer_id, ordered_at DESC)` and
few customers with many orders each, it is the fastest; with many customers and few orders each, the single sort
of the other two wins. To keep ties (two orders at the same instant), use `rank()` instead of `row_number()`.

</details>

### E27. Orders above the average order

List the non-cancelled orders whose total is above the average non-cancelled order total, with the difference.

<details><summary>Hint</summary>

Compute order totals once in a CTE, then compare each with `(SELECT avg(total) FROM totals)` or with
`avg(total) OVER ()`.

</details>

<details><summary>Solution</summary>

```sql
WITH totals AS (
    SELECT o.order_id, sum(oi.quantity * oi.unit_price) AS total
    FROM orders o JOIN order_items oi USING (order_id)
    WHERE o.status <> 'cancelled'
    GROUP BY o.order_id
)
SELECT order_id, total,
       round(total - (SELECT avg(total) FROM totals), 2) AS above_avg_by
FROM totals
WHERE total > (SELECT avg(total) FROM totals)
ORDER BY total DESC;
```

```text
 order_id |  total  | above_avg_by
----------+---------+--------------
       11 | 2288.00 |      1687.59
        7 | 1547.80 |       947.39
       18 | 1388.00 |       787.59
        1 | 1328.90 |       728.49
       12 |  649.00 |        48.59
(5 rows)
```

The CTE is referenced three times. PostgreSQL inlines a CTE referenced once and materializes one referenced more
than once (unless you write `AS NOT MATERIALIZED`), so the totals are computed once here.

</details>

### E28. Items sold below list price

Find order lines where the price charged is lower than the product's current list price, with the discount in
percent.

<details><summary>Hint</summary>

Join `order_items` to `products` and compare `unit_price` with `price`. Watch integer versus numeric division.

</details>

<details><summary>Solution</summary>

```sql
SELECT oi.order_id, p.name, p.price AS list_price, oi.unit_price,
       round(100 * (p.price - oi.unit_price) / p.price, 1) AS discount_pct
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
WHERE oi.unit_price < p.price
ORDER BY discount_pct DESC;
```

```text
 order_id |            name             | list_price | unit_price | discount_pct
----------+-----------------------------+------------+------------+--------------
        7 | Noise-Cancelling Headphones |     249.00 |     239.00 |          4.0
        7 | UltraBook 14                |    1299.00 |    1249.00 |          3.8
(2 rows)
```

Order 7 got a discount on two items. The comparison is with the **current** price; if prices changed over time,
"discount" would need the price valid at order time (see the price-history design in E54). If `price` could be
0, protect the division with `NULLIF(p.price, 0)` (recipe R20).

</details>

## 6. Window functions (E29-E38)

Theory: [06-window-functions-and-ctes.md](06-window-functions-and-ctes.md).

### E29. Nth highest salary per department

For each department, list the employee(s) with the second highest distinct salary. Departments with fewer than
two distinct salaries produce no row.

<details><summary>Hint</summary>

`dense_rank() OVER (PARTITION BY department ORDER BY salary DESC)`, then filter in an outer query: window
functions cannot appear in `WHERE`.

</details>

<details><summary>Solution</summary>

```sql
SELECT department, name, salary
FROM (SELECT e.*, dense_rank() OVER (PARTITION BY department ORDER BY salary DESC) AS dr
      FROM employees e) t
WHERE dr = 2
ORDER BY department, name;
```

```text
 department  |      name      |  salary
-------------+----------------+----------
 Engineering | Giulia Costa   | 95000.00
 Engineering | Paolo Ricci    | 95000.00
 Sales       | Anna Marino    | 68000.00
 Support     | Davide Moretti | 52000.00
 Support     | Sara Lombardi  | 52000.00
(5 rows)
```

The three ranking functions differ only on ties. Compare them in Engineering, where Paolo and Giulia share 95000:

```sql
SELECT name, salary,
       row_number() OVER w AS row_number,
       rank()       OVER w AS rank,
       dense_rank() OVER w AS dense_rank
FROM employees
WHERE department = 'Engineering'
WINDOW w AS (ORDER BY salary DESC)
ORDER BY salary DESC, name;
```

```text
      name      |  salary   | row_number | rank | dense_rank
----------------+-----------+------------+------+------------
 Marco Greco    | 120000.00 |          1 |    1 |          1
 Giulia Costa   |  95000.00 |          3 |    2 |          2
 Paolo Ricci    |  95000.00 |          2 |    2 |          2
 Nicola Fontana |  78000.00 |          4 |    4 |          3
 Luca Romano    |  72000.00 |          5 |    5 |          4
(5 rows)
```

`row_number` breaks the tie arbitrarily (add a tiebreaker to make it deterministic), `rank` leaves a gap after
the tie (1, 2, 2, 4), `dense_rank` does not (1, 2, 2, 3). "Nth highest salary" means `dense_rank`; "Nth person on
the list" means `row_number`. With `rank() = 3`, Engineering would have no row at all.
The non-standard `QUALIFY` clause, which filters on window functions directly, is not available in PostgreSQL 19,
MariaDB or SQLite; MySQL 8.4 parses it but refuses to run it unless the hypergraph optimizer is enabled. Some
warehouses (Snowflake, BigQuery, DuckDB) have it. So the subquery is the portable form.

</details>

### E30. Running total of revenue

List non-cancelled orders by date with their total and the cumulative revenue so far; add a second running total
that restarts for each customer.

<details><summary>Hint</summary>

`sum(total) OVER (ORDER BY ordered_at)`. For the per-customer total, add `PARTITION BY customer_id`.

</details>

<details><summary>Solution</summary>

```sql
WITH t AS (
    SELECT o.order_id, o.customer_id, o.ordered_at, sum(oi.quantity * oi.unit_price) AS total
    FROM orders o JOIN order_items oi USING (order_id)
    WHERE o.status <> 'cancelled'
    GROUP BY o.order_id
)
SELECT order_id, customer_id, ordered_at::date AS day, total,
       sum(total) OVER (ORDER BY ordered_at, order_id
                        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total,
       sum(total) OVER (PARTITION BY customer_id ORDER BY ordered_at
                        ROWS UNBOUNDED PRECEDING) AS customer_running
FROM t
ORDER BY ordered_at;
```

```text
 order_id | customer_id |    day     |  total  | running_total | customer_running
----------+-------------+------------+---------+---------------+------------------
        1 |           1 | 2026-01-05 | 1328.90 |       1328.90 |          1328.90
        2 |           2 | 2026-01-17 |  134.97 |       1463.87 |           134.97
        3 |           1 | 2026-02-02 |  180.00 |       1643.87 |          1508.90
        5 |           4 | 2026-03-01 |  292.50 |       1936.37 |           292.50
        6 |           5 | 2026-03-22 |  517.00 |       2453.37 |           517.00
        7 |           2 | 2026-04-10 | 1547.80 |       4001.17 |          1682.77
        8 |           6 | 2026-04-28 |  115.00 |       4116.17 |           115.00
        9 |           7 | 2026-05-15 |   79.00 |       4195.17 |            79.00
       10 |           1 | 2026-06-01 |   39.99 |       4235.16 |          1548.89
       11 |           4 | 2026-06-18 | 2288.00 |       6523.16 |          2580.50
       12 |           3 | 2026-07-07 |  649.00 |       7172.16 |           649.00
       13 |           9 | 2026-08-03 |  444.00 |       7616.16 |           444.00
       14 |           6 | 2026-08-21 |  149.97 |       7766.13 |           264.97
       15 |           2 | 2026-09-09 |   45.50 |       7811.63 |          1728.27
       16 |           5 | 2026-10-12 |  407.00 |       8218.63 |           924.00
       18 |           1 | 2026-11-20 | 1388.00 |       9606.63 |          2936.89
(16 rows)
```

Why spell out `ROWS`? With `ORDER BY` and no frame, the default frame is
`RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, which includes all **peers** of the current row (rows with
the same sort key). If two orders had the same timestamp, both would show the same running total, the sum
including both. `ROWS` plus a unique tiebreaker (`order_id`) gives a strictly row-by-row total. The difference
is easy to see with a sort key that has ties:

```sql
SELECT name, salary,
       sum(salary) OVER (ORDER BY salary)                    AS range_default,
       sum(salary) OVER (ORDER BY salary ROWS UNBOUNDED PRECEDING) AS rows_frame
FROM employees
WHERE department = 'Support'
ORDER BY salary, name;
```

```text
      name      |  salary  | range_default | rows_frame
----------------+----------+---------------+------------
 Davide Moretti | 52000.00 |     104000.00 |   52000.00
 Sara Lombardi  | 52000.00 |     104000.00 |  104000.00
 Elena Bruno    | 70000.00 |     174000.00 |  174000.00
(3 rows)
```

</details>

### E31. Days between consecutive orders

For every customer with more than one order, show each order and the number of days since that customer's
previous order.

<details><summary>Hint</summary>

`lag(ordered_at) OVER (PARTITION BY customer_id ORDER BY ordered_at)` returns the previous row's value, NULL for
the first.

</details>

<details><summary>Solution</summary>

```sql
SELECT customer_id, order_id, ordered_at::date AS day,
       ordered_at::date - lag(ordered_at::date) OVER w AS days_since_prev
FROM orders
WHERE customer_id IN (SELECT customer_id FROM orders GROUP BY customer_id HAVING count(*) > 1)
WINDOW w AS (PARTITION BY customer_id ORDER BY ordered_at)
ORDER BY customer_id, ordered_at;
```

```text
 customer_id | order_id |    day     | days_since_prev
-------------+----------+------------+-----------------
           1 |        1 | 2026-01-05 |          (null)
           1 |        3 | 2026-02-02 |              28
           1 |       10 | 2026-06-01 |             119
           1 |       18 | 2026-11-20 |             172
           2 |        2 | 2026-01-17 |          (null)
           2 |        7 | 2026-04-10 |              83
           2 |       15 | 2026-09-09 |             152
           3 |        4 | 2026-02-14 |          (null)
           3 |       12 | 2026-07-07 |             143
           4 |        5 | 2026-03-01 |          (null)
           4 |       11 | 2026-06-18 |             109
           5 |        6 | 2026-03-22 |          (null)
           5 |       16 | 2026-10-12 |             204
           6 |        8 | 2026-04-28 |          (null)
           6 |       14 | 2026-08-21 |             115
           7 |        9 | 2026-05-15 |          (null)
           7 |       17 | 2026-10-30 |             168
(17 rows)
```

To get the average gap per customer, wrap this and `avg(days_since_prev)`: aggregates ignore the NULL of the first
order. `lag(x, 1, default)` supplies a default instead of NULL; `lead` looks forward. MySQL:
`DATEDIFF(ordered_at, LAG(ordered_at) OVER w)`; SQLite: `julianday(...) - julianday(LAG(...) OVER w)`.

</details>

### E32. Month-over-month and year-over-year growth

Using a monthly sales table that covers three years, show for every month of 2026 the revenue, the change versus
the previous month and versus the same month of the previous year, in percent.

```sql
CREATE TABLE monthly_sales AS
SELECT m::date AS month,
       (1000 + (extract(month FROM m)::int * 137) % 400
             + (extract(year FROM m)::int - 2024) * 150)::numeric AS revenue
FROM generate_series(date '2024-01-01', date '2026-12-01', interval '1 month') AS m;

SELECT count(*), min(month), max(month), sum(revenue) FROM monthly_sales;
```

```text
SELECT 36
 count |    min     |    max     |  sum
-------+------------+------------+-------
    36 | 2024-01-01 | 2026-12-01 | 47058
(1 row)
```

<details><summary>Hint</summary>

`lag(revenue, 1)` and `lag(revenue, 12)` over `ORDER BY month`. The filter on 2026 must be applied **after** the
window functions, otherwise the 2025 rows they need have already been removed.

</details>

<details><summary>Solution</summary>

```sql
SELECT month, revenue,
       round(100 * (revenue / lag(revenue, 1)  OVER w - 1), 1) AS mom_pct,
       round(100 * (revenue / lag(revenue, 12) OVER w - 1), 1) AS yoy_pct
FROM monthly_sales
WINDOW w AS (ORDER BY month)
ORDER BY month
OFFSET 24;
```

```text
   month    | revenue | mom_pct | yoy_pct
------------+---------+---------+---------
 2026-01-01 |    1437 |    20.4 |    11.7
 2026-02-01 |    1574 |     9.5 |    10.5
 2026-03-01 |    1311 |   -16.7 |    12.9
 2026-04-01 |    1448 |    10.5 |    11.6
 2026-05-01 |    1585 |     9.5 |    10.5
 2026-06-01 |    1322 |   -16.6 |    12.8
 2026-07-01 |    1459 |    10.4 |    11.5
 2026-08-01 |    1596 |     9.4 |    10.4
 2026-09-01 |    1333 |   -16.5 |    12.7
 2026-10-01 |    1470 |    10.3 |    11.4
 2026-11-01 |    1607 |     9.3 |    10.3
 2026-12-01 |    1344 |   -16.4 |    12.6
(12 rows)
```

That works but `OFFSET 24` depends on the data starting in January 2024. The robust version filters in an outer
query:

```sql
SELECT * FROM (
    SELECT month, revenue,
           round(100 * (revenue / lag(revenue, 1)  OVER w - 1), 1) AS mom_pct,
           round(100 * (revenue / lag(revenue, 12) OVER w - 1), 1) AS yoy_pct
    FROM monthly_sales
    WINDOW w AS (ORDER BY month)
) t
WHERE month >= '2026-01-01'
ORDER BY month;
```

```text
   month    | revenue | mom_pct | yoy_pct
------------+---------+---------+---------
 2026-01-01 |    1437 |    20.4 |    11.7
 2026-02-01 |    1574 |     9.5 |    10.5
 2026-03-01 |    1311 |   -16.7 |    12.9
 2026-04-01 |    1448 |    10.5 |    11.6
 2026-05-01 |    1585 |     9.5 |    10.5
 2026-06-01 |    1322 |   -16.6 |    12.8
 2026-07-01 |    1459 |    10.4 |    11.5
 2026-08-01 |    1596 |     9.4 |    10.4
 2026-09-01 |    1333 |   -16.5 |    12.7
 2026-10-01 |    1470 |    10.3 |    11.4
 2026-11-01 |    1607 |     9.3 |    10.3
 2026-12-01 |    1344 |   -16.4 |    12.6
(12 rows)
```

Putting `WHERE month >= '2026-01-01'` in the inner query would give NULL for every `yoy_pct`, and a NULL `mom_pct`
for January. A further trap: `lag(x, 12)` means "12 rows back", which equals "12 months back" only if no month is
missing. If months can be missing, either fill them first (E43) or self-join on
`prev.month = cur.month - interval '1 year'`, which matches by value instead of by position:

```sql
SELECT cur.month, cur.revenue, prev.revenue AS last_year,
       round(100 * (cur.revenue / prev.revenue - 1), 1) AS yoy_pct
FROM monthly_sales cur
LEFT JOIN monthly_sales prev ON prev.month = cur.month - interval '1 year'
WHERE cur.month BETWEEN '2026-01-01' AND '2026-04-01'
ORDER BY cur.month;
```

```text
   month    | revenue | last_year | yoy_pct
------------+---------+-----------+---------
 2026-01-01 |    1437 |      1287 |    11.7
 2026-02-01 |    1574 |      1424 |    10.5
 2026-03-01 |    1311 |      1161 |    12.9
 2026-04-01 |    1448 |      1298 |    11.6
(4 rows)
```

</details>

### E33. Consecutive days (gaps and islands)

A `logins` table records the days on which users logged in (possibly several times per day). Find every streak of
three or more consecutive days, with its start, end and length.

```sql
CREATE TABLE logins (user_id int, login_at timestamptz);
INSERT INTO logins VALUES
 (1, '2026-03-01 09:00+00'), (1, '2026-03-02 10:00+00'), (1, '2026-03-03 08:00+00'),
 (1, '2026-03-05 09:00+00'), (1, '2026-03-06 09:30+00'),
 (2, '2026-03-01 12:00+00'), (2, '2026-03-03 12:00+00'), (2, '2026-03-05 12:00+00'),
 (3, '2026-03-02 07:00+00'), (3, '2026-03-03 07:00+00'), (3, '2026-03-03 19:00+00'),
 (3, '2026-03-04 07:00+00'), (3, '2026-03-05 07:00+00'), (3, '2026-03-09 07:00+00');
```

```text
CREATE TABLE
INSERT 0 14
```

<details><summary>Hint</summary>

Deduplicate to one row per user and day. Within a run of consecutive days, `day - row_number()` is constant: that
constant identifies the island.

</details>

<details><summary>Solution</summary>

```sql
WITH days AS (
    SELECT DISTINCT user_id, login_at::date AS day FROM logins
), grp AS (
    SELECT user_id, day,
           day - row_number() OVER (PARTITION BY user_id ORDER BY day)::int AS island
    FROM days
)
SELECT user_id, min(day) AS streak_start, max(day) AS streak_end, count(*) AS days
FROM grp
GROUP BY user_id, island
HAVING count(*) >= 3
ORDER BY user_id, streak_start;
```

```text
 user_id | streak_start | streak_end | days
---------+--------------+------------+------
       1 | 2026-03-01   | 2026-03-03 |    3
       3 | 2026-03-02   | 2026-03-05 |    4
(2 rows)
```

Look at the intermediate step to see why it works: as long as days are consecutive, both `day` and
`row_number` grow by one, so their difference does not change; a gap makes `day` jump while `row_number` still
grows by one.

```sql
SELECT user_id, day, row_number() OVER (PARTITION BY user_id ORDER BY day) AS rn,
       day - row_number() OVER (PARTITION BY user_id ORDER BY day)::int AS island
FROM (SELECT DISTINCT user_id, login_at::date AS day FROM logins) d
WHERE user_id = 1
ORDER BY day;
```

```text
 user_id |    day     | rn |   island
---------+------------+----+------------
       1 | 2026-03-01 |  1 | 2026-02-28
       1 | 2026-03-02 |  2 | 2026-02-28
       1 | 2026-03-03 |  3 | 2026-02-28
       1 | 2026-03-05 |  4 | 2026-03-01
       1 | 2026-03-06 |  5 | 2026-03-01
(5 rows)
```

Without the `DISTINCT`, user 3's two logins on March 3 would give two row numbers for the same day and break the
island. An alternative is "flag and sum": mark a row as a new island when `day - lag(day) <> 1`, then a running
`sum(flag)` numbers the islands (E38 uses that technique; it generalizes to gaps other than one day).

</details>

### E34. Top product per category

For each category, find the product with the highest revenue (non-cancelled orders). Keep ties.

<details><summary>Hint</summary>

Aggregate revenue per product, then `rank() OVER (PARTITION BY category ORDER BY revenue DESC)` and keep rank 1.

</details>

<details><summary>Solution</summary>

```sql
WITH rev AS (
    SELECT p.category_id, p.name, sum(oi.quantity * oi.unit_price) AS revenue
    FROM order_items oi
    JOIN orders o   ON o.order_id = oi.order_id AND o.status <> 'cancelled'
    JOIN products p ON p.product_id = oi.product_id
    GROUP BY p.product_id
), ranked AS (
    SELECT rev.*, rank() OVER (PARTITION BY category_id ORDER BY revenue DESC) AS rnk
    FROM rev
)
SELECT k.name AS category, r.name AS top_product, r.revenue
FROM ranked r JOIN categories k USING (category_id)
WHERE rnk = 1
ORDER BY r.revenue DESC;
```

```text
  category   |         top_product         | revenue
-------------+-----------------------------+---------
 Laptops     | UltraBook 14                | 3847.00
 Kitchen     | Espresso Machine            |  798.00
 Audio       | Noise-Cancelling Headphones |  737.00
 Accessories | Mechanical Keyboard         |  267.00
 Books       | Database Internals          |  164.97
 Home        | Desk Lamp                   |   70.00
(6 rows)
```

`rank()` keeps ties; `row_number()` would pick one arbitrarily. For "top 3 per category" change the filter to
`rnk <= 3`. The `LATERAL` approach of E26 works too and is faster when there is an index matching the per-group
order and the groups are large. In PostgreSQL, `DISTINCT ON (category_id) ... ORDER BY category_id, revenue DESC`
is the shortest form, but it cannot keep ties.

</details>

### E35. Moving average of the last three orders

For non-cancelled orders in date order, show the total and the average of this order and the two before it.

<details><summary>Hint</summary>

`avg(total) OVER (ORDER BY ordered_at ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)`. The first two rows average over
fewer than three values; decide whether to hide them.

</details>

<details><summary>Solution</summary>

```sql
WITH t AS (
    SELECT o.order_id, o.ordered_at, sum(oi.quantity * oi.unit_price) AS total
    FROM orders o JOIN order_items oi USING (order_id)
    WHERE o.status <> 'cancelled'
    GROUP BY o.order_id
)
SELECT order_id, ordered_at::date AS day, total,
       round(avg(total) OVER w, 2) AS moving_avg_3,
       CASE WHEN count(*) OVER w = 3 THEN round(avg(total) OVER w, 2) END AS full_window_only
FROM t
WINDOW w AS (ORDER BY ordered_at ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)
ORDER BY ordered_at
LIMIT 8;
```

```text
 order_id |    day     |  total  | moving_avg_3 | full_window_only
----------+------------+---------+--------------+------------------
        1 | 2026-01-05 | 1328.90 |      1328.90 |           (null)
        2 | 2026-01-17 |  134.97 |       731.94 |           (null)
        3 | 2026-02-02 |  180.00 |       547.96 |           547.96
        5 | 2026-03-01 |  292.50 |       202.49 |           202.49
        6 | 2026-03-22 |  517.00 |       329.83 |           329.83
        7 | 2026-04-10 | 1547.80 |       785.77 |           785.77
        8 | 2026-04-28 |  115.00 |       726.60 |           726.60
        9 | 2026-05-15 |   79.00 |       580.60 |           580.60
(8 rows)
```

`ROWS` counts rows. A time-based window ("the last 30 days", whatever the number of orders) uses `RANGE` with an
interval offset, which recipe R18 shows.

</details>

### E36. Price quartiles

Assign each product to a price quartile and show its percentile rank.

<details><summary>Hint</summary>

`ntile(4)` splits the ordered rows into 4 buckets of (almost) equal size. `percent_rank()` and `cume_dist()` give
relative positions between 0 and 1.

</details>

<details><summary>Solution</summary>

```sql
SELECT name, price,
       ntile(4)       OVER (ORDER BY price) AS quartile,
       round(percent_rank() OVER (ORDER BY price)::numeric, 2) AS pct_rank,
       round(cume_dist()    OVER (ORDER BY price)::numeric, 2) AS cume_dist
FROM products
ORDER BY price;
```

```text
            name             |  price  | quartile | pct_rank | cume_dist
-----------------------------+---------+----------+----------+-----------
 Il Nome della Rosa          |   14.50 |        1 |     0.00 |      0.07
 Wireless Mouse              |   29.90 |        1 |     0.07 |      0.13
 Desk Lamp                   |   35.00 |        1 |     0.14 |      0.20
 Learning SQL                |   39.99 |        1 |     0.21 |      0.27
 Cast Iron Pan               |   45.00 |        2 |     0.29 |      0.33
 USB-C Hub                   |   45.50 |        2 |     0.36 |      0.40
 Database Internals          |   54.99 |        2 |     0.43 |      0.47
 Chef Knife                  |   59.00 |        2 |     0.50 |      0.53
 Bluetooth Speaker           |   79.00 |        3 |     0.57 |      0.60
 Mechanical Keyboard         |   89.00 |        3 |     0.64 |      0.67
 Noise-Cancelling Headphones |  249.00 |        3 |     0.71 |      0.73
 Espresso Machine            |  399.00 |        3 |     0.79 |      0.80
 StudentBook 13              |  649.00 |        4 |     0.86 |      0.87
 UltraBook 14                | 1299.00 |        4 |     0.93 |      0.93
 ProBook 16                  | 2199.00 |        4 |     1.00 |      1.00
(15 rows)
```

15 rows in 4 buckets: the first three buckets get 4 rows and the last gets 3. `ntile` cuts by row count, so two
products with the same price can land in different buckets, and the buckets are not value ranges. When you need
equal-width value ranges, use `width_bucket` (recipe R16). `percent_rank` is `(rank - 1) / (n - 1)`;
`cume_dist` is "fraction of rows <= this one".

</details>

### E37. Gaps in a sequence

An invoices table should have consecutive numbers. List the missing numbers as ranges.

```sql
CREATE TABLE invoices (invoice_no int PRIMARY KEY, issued_on date NOT NULL);
INSERT INTO invoices
SELECT n, date '2026-01-01' + (n - 1001)
FROM generate_series(1001, 1015) AS n
WHERE n NOT IN (1004, 1008, 1009, 1010, 1014);
```

```text
CREATE TABLE
INSERT 0 10
```

<details><summary>Hint</summary>

For each row, `lead(invoice_no)` is the next existing number. When it is more than one higher, the numbers in
between are missing.

</details>

<details><summary>Solution</summary>

Gap ranges with `lead`:

```sql
SELECT invoice_no + 1 AS gap_start, next_no - 1 AS gap_end, next_no - invoice_no - 1 AS missing
FROM (SELECT invoice_no, lead(invoice_no) OVER (ORDER BY invoice_no) AS next_no FROM invoices) t
WHERE next_no - invoice_no > 1
ORDER BY gap_start;
```

```text
 gap_start | gap_end | missing
-----------+---------+---------
      1004 |    1004 |       1
      1008 |    1010 |       3
      1014 |    1014 |       1
(3 rows)
```

Every missing number, by anti-joining against a generated series:

```sql
SELECT n AS missing_no
FROM generate_series((SELECT min(invoice_no) FROM invoices),
                     (SELECT max(invoice_no) FROM invoices)) AS n
WHERE NOT EXISTS (SELECT 1 FROM invoices i WHERE i.invoice_no = n);
```

```text
 missing_no
------------
       1004
       1008
       1009
       1010
       1014
(5 rows)
```

The complementary question, "which ranges **do** exist" (islands), uses the `n - row_number()` trick from E33:

```sql
SELECT min(invoice_no) AS range_start, max(invoice_no) AS range_end
FROM (SELECT invoice_no, invoice_no - row_number() OVER (ORDER BY invoice_no) AS grp FROM invoices) t
GROUP BY grp
ORDER BY range_start;
```

```text
 range_start | range_end
-------------+-----------
        1001 |      1003
        1005 |      1007
        1011 |      1013
        1015 |      1015
(4 rows)
```

The `lead` version scans once and handles any gap size; the series version needs the bounds and generates one
row per number, which is fine for thousands and wasteful for billions. Neither can find numbers missing before the
minimum or after the maximum. Note that identity columns and sequences are allowed to have gaps (rolled-back
inserts consume values), so do not use them where gapless numbering is a legal requirement.

</details>

### E38. Sessionization

Split a click stream into sessions: a new session starts when the user has been inactive for more than 30
minutes. Number each user's sessions and show their start, end and number of events.

```sql
CREATE TABLE clicks (user_id int, at timestamptz);
INSERT INTO clicks VALUES
 (1, '2026-05-01 09:00+00'), (1, '2026-05-01 09:10+00'), (1, '2026-05-01 09:35+00'),
 (1, '2026-05-01 10:30+00'), (1, '2026-05-01 10:31+00'),
 (2, '2026-05-01 09:00+00'), (2, '2026-05-01 12:00+00'), (2, '2026-05-01 12:20+00');
```

```text
CREATE TABLE
INSERT 0 8
```

<details><summary>Hint</summary>

Flag a row as "new session" when the gap to the previous click (`lag`) is more than 30 minutes or there is no
previous click. A running `sum` of the flags is the session number.

</details>

<details><summary>Solution</summary>

```sql
WITH flagged AS (
    SELECT user_id, at,
           CASE WHEN at - lag(at) OVER (PARTITION BY user_id ORDER BY at) <= interval '30 minutes'
                THEN 0 ELSE 1 END AS new_session
    FROM clicks
), numbered AS (
    SELECT user_id, at,
           sum(new_session) OVER (PARTITION BY user_id ORDER BY at ROWS UNBOUNDED PRECEDING) AS session_no
    FROM flagged
)
SELECT user_id, session_no, min(at) AS started, max(at) AS ended, count(*) AS clicks
FROM numbered
GROUP BY user_id, session_no
ORDER BY user_id, session_no;
```

```text
 user_id | session_no |        started         |         ended          | clicks
---------+------------+------------------------+------------------------+--------
       1 |          1 | 2026-05-01 09:00:00+00 | 2026-05-01 09:35:00+00 |      3
       1 |          2 | 2026-05-01 10:30:00+00 | 2026-05-01 10:31:00+00 |      2
       2 |          1 | 2026-05-01 09:00:00+00 | 2026-05-01 09:00:00+00 |      1
       2 |          2 | 2026-05-01 12:00:00+00 | 2026-05-01 12:20:00+00 |      2
(4 rows)
```

The `CASE` puts the first click of every user (where `lag` is NULL and the comparison is UNKNOWN) into the
`ELSE` branch, which is exactly right: it starts a session. This flag-and-sum pattern is the general form of gaps
and islands: any rule for "this row starts a new group" can go into the `CASE`.

</details>

## 7. CTEs and recursion (E39-E46)

Theory: [06-window-functions-and-ctes.md](06-window-functions-and-ctes.md).

### E39. Category breadcrumbs

Show every category with its full path from the root, e.g. `Electronics > Computers > Laptops`, and its depth.

<details><summary>Hint</summary>

A recursive CTE: the anchor selects the roots (`parent_id IS NULL`), the recursive part joins children to the rows
found so far and appends the child's name to the path.

</details>

<details><summary>Solution</summary>

```sql
WITH RECURSIVE tree AS (
    SELECT category_id, name, 1 AS depth, name AS path
    FROM categories
    WHERE parent_id IS NULL
  UNION ALL
    SELECT c.category_id, c.name, t.depth + 1, t.path || ' > ' || c.name
    FROM categories c
    JOIN tree t ON c.parent_id = t.category_id
)
SELECT category_id, depth, path FROM tree ORDER BY path;
```

```text
 category_id | depth |                 path
-------------+-------+---------------------------------------
           8 |     1 | Books
           1 |     1 | Electronics
           5 |     2 | Electronics > Audio
           2 |     2 | Electronics > Computers
           4 |     3 | Electronics > Computers > Accessories
           3 |     3 | Electronics > Computers > Laptops
           6 |     1 | Home
           7 |     2 | Home > Kitchen
(8 rows)
```

Sorting by `path` gives a natural tree order. MySQL needs the anchor's column to be wide enough: the type of a
recursive CTE column is fixed by the anchor, so `name AS path` would be `VARCHAR(100)` and longer paths would fail
(strict mode) or be truncated. Cast it:

MySQL 8.4:

```sql
WITH RECURSIVE tree AS (
    SELECT category_id, name, 1 AS depth, CAST(name AS CHAR(1000)) AS path
    FROM categories WHERE parent_id IS NULL
  UNION ALL
    SELECT c.category_id, c.name, t.depth + 1, CONCAT(t.path, ' > ', c.name)
    FROM categories c JOIN tree t ON c.parent_id = t.category_id
)
SELECT category_id, depth, path FROM tree ORDER BY path;
```

```text
+-------------+-------+---------------------------------------+
| category_id | depth | path                                  |
+-------------+-------+---------------------------------------+
|           8 |     1 | Books                                 |
|           1 |     1 | Electronics                           |
|           5 |     2 | Electronics > Audio                   |
|           2 |     2 | Electronics > Computers               |
|           4 |     3 | Electronics > Computers > Accessories |
|           3 |     3 | Electronics > Computers > Laptops     |
|           6 |     1 | Home                                  |
|           7 |     2 | Home > Kitchen                        |
+-------------+-------+---------------------------------------+
```

</details>

### E40. Reverse a hierarchy path (walk up the management chain)

For Luca Romano, list his management chain up to the CEO, one row per level, and then print it as a single string
from the top down ("Sofia Conti > ... > Luca Romano").

<details><summary>Hint</summary>

Start from Luca (anchor) and recurse to `manager_id` (bottom-up). Keep a level counter; ordering the
aggregation by the counter descending reverses the path.

</details>

<details><summary>Solution</summary>

```sql
WITH RECURSIVE chain AS (
    SELECT employee_id, name, manager_id, 0 AS level
    FROM employees WHERE name = 'Luca Romano'
  UNION ALL
    SELECT m.employee_id, m.name, m.manager_id, c.level + 1
    FROM employees m
    JOIN chain c ON m.employee_id = c.manager_id
)
SELECT level, name FROM chain ORDER BY level;
```

```text
 level |    name
-------+-------------
     0 | Luca Romano
     1 | Paolo Ricci
     2 | Marco Greco
     3 | Sofia Conti
(4 rows)
```

The same CTE, aggregated in reverse order:

```sql
WITH RECURSIVE chain AS (
    SELECT employee_id, name, manager_id, 0 AS level
    FROM employees WHERE name = 'Luca Romano'
  UNION ALL
    SELECT m.employee_id, m.name, m.manager_id, c.level + 1
    FROM employees m
    JOIN chain c ON m.employee_id = c.manager_id
)
SELECT string_agg(name, ' > ' ORDER BY level DESC) AS top_down,
       string_agg(name, ' < ' ORDER BY level)      AS bottom_up
FROM chain;
```

```text
                       top_down                        |                       bottom_up
-------------------------------------------------------+-------------------------------------------------------
 Sofia Conti > Marco Greco > Paolo Ricci > Luca Romano | Luca Romano < Paolo Ricci < Marco Greco < Sofia Conti
(1 row)
```

Walking up is cheap: one index lookup per level. The alternative, building the top-down path for everybody (as
in E39) and picking Luca's row, visits the whole tree. MySQL: `GROUP_CONCAT(name ORDER BY level DESC SEPARATOR ' > ')`;
SQLite: `group_concat(name, ' > ')` over a subquery ordered by level (SQLite 3.44+ also accepts
`string_agg(name, ' > ' ORDER BY level DESC)`).

</details>

### E41. All reports of a manager, and subtree totals

List everybody who reports to Marco Greco, directly or indirectly, with their depth below him. Then, for every
manager, compute the headcount and total salary of their whole subtree (excluding themselves).

<details><summary>Hint</summary>

Top-down recursion from Marco. For subtree totals for every manager at once, build the closure table
(ancestor, descendant) recursively and group by ancestor.

</details>

<details><summary>Solution</summary>

```sql
WITH RECURSIVE reports AS (
    SELECT employee_id, name, 1 AS depth
    FROM employees WHERE manager_id = (SELECT employee_id FROM employees WHERE name = 'Marco Greco')
  UNION ALL
    SELECT e.employee_id, e.name, r.depth + 1
    FROM employees e JOIN reports r ON e.manager_id = r.employee_id
)
SELECT depth, name FROM reports ORDER BY depth, name;
```

```text
 depth |      name
-------+----------------
     1 | Giulia Costa
     1 | Paolo Ricci
     2 | Luca Romano
     2 | Nicola Fontana
(4 rows)
```

The closure for all managers at once:

```sql
WITH RECURSIVE closure AS (
    SELECT manager_id AS ancestor, employee_id AS descendant
    FROM employees WHERE manager_id IS NOT NULL
  UNION ALL
    SELECT c.ancestor, e.employee_id
    FROM closure c JOIN employees e ON e.manager_id = c.descendant
)
SELECT m.name AS manager, count(*) AS subtree_headcount, sum(e.salary) AS subtree_salary
FROM closure c
JOIN employees m ON m.employee_id = c.ancestor
JOIN employees e ON e.employee_id = c.descendant
GROUP BY m.name
ORDER BY subtree_headcount DESC, manager;
```

```text
   manager   | subtree_headcount | subtree_salary
-------------+-------------------+----------------
 Sofia Conti |                11 |      868000.00
 Marco Greco |                 4 |      340000.00
 Elena Bruno |                 2 |      104000.00
 Laura Ferri |                 2 |      129000.00
 Paolo Ricci |                 2 |      150000.00
(5 rows)
```

Sofia's subtree is everybody else (11 people). If the hierarchy is queried this way often, consider storing the
closure table or a materialized path; [09-database-design-and-modeling.md](09-database-design-and-modeling.md)
compares adjacency list, closure table, nested sets and `ltree`.

</details>

### E42. Revenue rolled up the category tree

Show the revenue of every category **including all its descendants** (Electronics includes Computers, Laptops,
Accessories and Audio).

<details><summary>Hint</summary>

Build (ancestor, descendant) pairs for categories, including each category as its own descendant, then join the
revenue per leaf category and group by ancestor.

</details>

<details><summary>Solution</summary>

```sql
WITH RECURSIVE sub AS (
    SELECT category_id AS ancestor, category_id AS descendant FROM categories
  UNION ALL
    SELECT s.ancestor, c.category_id
    FROM sub s JOIN categories c ON c.parent_id = s.descendant
), rev AS (
    SELECT p.category_id, sum(oi.quantity * oi.unit_price) AS revenue
    FROM order_items oi
    JOIN orders o   ON o.order_id = oi.order_id AND o.status <> 'cancelled'
    JOIN products p ON p.product_id = oi.product_id
    GROUP BY p.category_id
)
SELECT k.name, coalesce(sum(rev.revenue), 0) AS revenue_incl_children
FROM categories k
JOIN sub ON sub.ancestor = k.category_id
LEFT JOIN rev ON rev.category_id = sub.descendant
GROUP BY k.category_id, k.name
ORDER BY k.category_id;
```

```text
    name     | revenue_incl_children
-------------+-----------------------
 Electronics |               8162.20
 Computers   |               7188.20
 Laptops     |               6695.00
 Accessories |                493.20
 Audio       |                974.00
 Home        |               1076.00
 Kitchen     |               1006.00
 Books       |                368.43
(8 rows)
```

Computers (2) has no products of its own; its revenue is the sum of Laptops and Accessories. The anchor that pairs
every category with itself is what makes leaf categories appear. Electronics + Home + Books equals the grand total
of E21 (9606.63), a useful sanity check.

</details>

### E43. Monthly sign-ups including empty months

Count customer sign-ups per month from January 2025 to March 2026, showing 0 for months without sign-ups.

<details><summary>Hint</summary>

Generate the calendar of months first (`generate_series`), then `LEFT JOIN` the counts onto it. `count(column)`
counts non-NULL values, so it is 0 for months with no match.

</details>

<details><summary>Solution</summary>

```sql
SELECT m::date AS month, count(c.customer_id) AS signups
FROM generate_series(date '2025-01-01', date '2026-03-01', interval '1 month') AS m
LEFT JOIN customers c
       ON c.created_at >= m AND c.created_at < m + interval '1 month'
GROUP BY m
ORDER BY m;
```

```text
   month    | signups
------------+---------
 2025-01-01 |       1
 2025-02-01 |       1
 2025-03-01 |       1
 2025-04-01 |       1
 2025-05-01 |       1
 2025-06-01 |       1
 2025-07-01 |       0
 2025-08-01 |       1
 2025-09-01 |       0
 2025-10-01 |       1
 2025-11-01 |       0
 2025-12-01 |       0
 2026-01-01 |       1
 2026-02-01 |       0
 2026-03-01 |       1
(15 rows)
```

`count(*)` would return 1 for the empty months, because the outer join produces one row with NULLs. MySQL and
SQLite have no `generate_series` (SQLite has it as a loadable extension, built into the CLI); a recursive CTE
generates the months:

MySQL 8.4:

```sql
WITH RECURSIVE months AS (
    SELECT DATE '2025-01-01' AS m
    UNION ALL
    SELECT m + INTERVAL 1 MONTH FROM months WHERE m < '2026-03-01'
)
SELECT m AS month, COUNT(c.customer_id) AS signups
FROM months
LEFT JOIN customers c ON c.created_at >= m AND c.created_at < m + INTERVAL 1 MONTH
GROUP BY m
ORDER BY m
LIMIT 8;
```

```text
+------------+---------+
| month      | signups |
+------------+---------+
| 2025-01-01 |       1 |
| 2025-02-01 |       1 |
| 2025-03-01 |       1 |
| 2025-04-01 |       1 |
| 2025-05-01 |       1 |
| 2025-06-01 |       1 |
| 2025-07-01 |       0 |
| 2025-08-01 |       1 |
+------------+---------+
```

</details>

### E44. Cohort retention table

Group customers into cohorts by the quarter of their first order. For each cohort, count how many of its
customers ordered again 1, 2 and 3 quarters later (any status counts as activity). Show it as a triangle.

<details><summary>Hint</summary>

Steps: (1) each customer's first quarter, (2) every (customer, active quarter) pair, (3) the offset in quarters
between them, (4) count distinct customers per cohort and offset, (5) pivot the offsets into columns.

</details>

<details><summary>Solution</summary>

```sql
WITH activity AS (
    SELECT DISTINCT customer_id, date_trunc('quarter', ordered_at)::date AS q
    FROM orders
), cohorts AS (
    SELECT customer_id, min(q) AS cohort FROM activity GROUP BY customer_id
), offsets AS (
    SELECT c.cohort, a.customer_id,
           ((extract(year FROM a.q) - extract(year FROM c.cohort)) * 4
           + extract(quarter FROM a.q) - extract(quarter FROM c.cohort))::int AS q_offset
    FROM activity a JOIN cohorts c USING (customer_id)
)
SELECT to_char(cohort, 'YYYY-"Q"Q') AS cohort,
       count(DISTINCT customer_id) FILTER (WHERE q_offset = 0) AS size,
       count(DISTINCT customer_id) FILTER (WHERE q_offset = 1) AS q_plus_1,
       count(DISTINCT customer_id) FILTER (WHERE q_offset = 2) AS q_plus_2,
       count(DISTINCT customer_id) FILTER (WHERE q_offset = 3) AS q_plus_3
FROM offsets
GROUP BY cohort
ORDER BY cohort;
```

```text
 cohort  | size | q_plus_1 | q_plus_2 | q_plus_3
---------+------+----------+----------+----------
 2026-Q1 |    5 |        3 |        2 |        2
 2026-Q2 |    2 |        1 |        1 |        0
 2026-Q3 |    1 |        0 |        0 |        0
(3 rows)
```

Read the first line as: 5 customers first ordered in Q1 2026; 3 of them ordered in Q2, 2 in Q3, 2 in Q4.
As percentages, divide each column by `size`. Zeros in the bottom-right triangle are structural (Q3 customers
cannot yet have a Q+2), so in a report show them as blank: put `CASE WHEN cohort + offset <= current quarter`
around them. Month cohorts are the same query with `'month'` and a month offset.

</details>

### E45. Conversion funnel

Build a funnel over all customers: registered, placed any order, had a non-cancelled order, had a delivered order,
had two or more delivered orders. Show each step's count, the percentage of all customers and of the previous step.

<details><summary>Hint</summary>

Compute one row per customer with flags, sum the flags, then unpivot into one row per step with
`VALUES`/`LATERAL` or `UNION ALL`, and use `lag` for step-to-step conversion.

</details>

<details><summary>Solution</summary>

```sql
WITH per_customer AS (
    SELECT c.customer_id,
           count(o.order_id)                                       AS any_orders,
           count(o.order_id) FILTER (WHERE o.status <> 'cancelled') AS valid_orders,
           count(o.order_id) FILTER (WHERE o.status = 'delivered')  AS delivered
    FROM customers c LEFT JOIN orders o ON o.customer_id = c.customer_id
    GROUP BY c.customer_id
), steps AS (
    SELECT s.step, s.name, s.n
    FROM (SELECT count(*)                                 AS registered,
                 count(*) FILTER (WHERE any_orders > 0)   AS ordered,
                 count(*) FILTER (WHERE valid_orders > 0) AS valid,
                 count(*) FILTER (WHERE delivered > 0)    AS delivered,
                 count(*) FILTER (WHERE delivered >= 2)   AS repeat
          FROM per_customer) f
    CROSS JOIN LATERAL (VALUES (1, 'registered', registered), (2, 'ordered', ordered),
                               (3, 'non-cancelled order', valid), (4, 'delivered', delivered),
                               (5, 'repeat delivered', repeat)) AS s(step, name, n)
)
SELECT step, name, n,
       round(100.0 * n / first_value(n) OVER (ORDER BY step), 0) AS pct_of_total,
       round(100.0 * n / lag(n) OVER (ORDER BY step), 0)         AS pct_of_prev
FROM steps
ORDER BY step;
```

```text
 step |        name         | n  | pct_of_total | pct_of_prev
------+---------------------+----+--------------+-------------
    1 | registered          | 10 |          100 |      (null)
    2 | ordered             |  8 |           80 |          80
    3 | non-cancelled order |  8 |           80 |         100
    4 | delivered           |  6 |           60 |          75
    5 | repeat delivered    |  3 |           30 |          50
(5 rows)
```

`CROSS JOIN LATERAL (VALUES ...)` is the idiomatic PostgreSQL unpivot (recipe R21). A real funnel usually also
requires the steps to happen in order and within a time limit; then compute per customer the timestamp of each
step (`min(ordered_at) FILTER (...)`) and test `step2_at >= step1_at`.

</details>

### E46. Detecting a cycle in a hierarchy

Suppose a bad update made Sofia Conti (the CEO) report to Luca Romano, creating a loop. Write a query that walks
the hierarchy without running forever and reports the cycle.

<details><summary>Hint</summary>

PostgreSQL 14+ supports the standard `CYCLE` clause: `CYCLE employee_id SET is_cycle USING path`. Elsewhere, carry
the visited ids in a string or array and stop when the next id is already in it.

</details>

<details><summary>Solution</summary>

```sql
BEGIN;
UPDATE employees SET manager_id = 6 WHERE employee_id = 1;

WITH RECURSIVE up AS (
    SELECT employee_id, name, manager_id FROM employees WHERE employee_id = 6
  UNION ALL
    SELECT e.employee_id, e.name, e.manager_id
    FROM employees e JOIN up ON e.employee_id = up.manager_id
) CYCLE employee_id SET is_cycle USING path
SELECT name, is_cycle, path FROM up;
ROLLBACK;
```

```text
BEGIN
UPDATE 1
    name     | is_cycle |         path
-------------+----------+-----------------------
 Luca Romano | f        | {(6)}
 Paolo Ricci | f        | {(6),(4)}
 Marco Greco | f        | {(6),(4),(2)}
 Sofia Conti | f        | {(6),(4),(2),(1)}
 Luca Romano | t        | {(6),(4),(2),(1),(6)}
(5 rows)

ROLLBACK
```

The query stops at the first repeated id and flags that row with `is_cycle = true`; `path` is the array of visited
keys. Without `CYCLE` (and with `UNION ALL`) the same query loops until it runs out of memory or hits
`statement_timeout`. `UNION` instead of `UNION ALL` also stops, but only because whole duplicate **rows** are
discarded; as soon as you carry a depth or a path, rows differ and `UNION` no longer protects you.

In MySQL, MariaDB and SQLite, carry a delimited path and test membership:

MySQL 8.4 (the same update, in a transaction):

```sql
START TRANSACTION;
UPDATE employees SET manager_id = 6 WHERE employee_id = 1;
WITH RECURSIVE up AS (
    SELECT employee_id, name, manager_id, CAST(CONCAT(',', employee_id, ',') AS CHAR(500)) AS path, 0 AS is_cycle
    FROM employees WHERE employee_id = 6
  UNION ALL
    SELECT e.employee_id, e.name, e.manager_id, CONCAT(up.path, e.employee_id, ','),
           LOCATE(CONCAT(',', e.employee_id, ','), up.path) > 0
    FROM employees e JOIN up ON e.employee_id = up.manager_id
    WHERE up.is_cycle = 0
)
SELECT name, is_cycle, path FROM up;
ROLLBACK;
```

```text
+-------------+----------+-------------+
| name        | is_cycle | path        |
+-------------+----------+-------------+
| Luca Romano |        0 | ,6,         |
| Paolo Ricci |        0 | ,6,4,       |
| Marco Greco |        0 | ,6,4,2,     |
| Sofia Conti |        0 | ,6,4,2,1,   |
| Luca Romano |        1 | ,6,4,2,1,6, |
+-------------+----------+-------------+
```

MySQL also stops runaway recursion by itself at `cte_max_recursion_depth` (default 1000) with error 3636.
MariaDB's `max_recursive_iterations` (default 1000) is more dangerous: it silently truncates the result and
only raises a warning.
Preventing cycles in the first place needs a trigger: no declarative constraint can express "no cycles".

</details>

## 8. Data modification (E47-E52)

Theory: [07-modifying-data.md](07-modifying-data.md). Every exercise here runs inside `BEGIN ... ROLLBACK`, so the
sample data stays as documented.

### E47. Price increase with before/after values

Raise the price of every Audio product by 10%, and return the SKU with the old and new price from the same
statement.

<details><summary>Hint</summary>

`UPDATE ... RETURNING`. Since PostgreSQL 18, `RETURNING` can reference `old` and `new` explicitly.

</details>

<details><summary>Solution</summary>

```sql
BEGIN;
UPDATE products p
SET price = round(p.price * 1.10, 2)
FROM categories k
WHERE k.category_id = p.category_id AND k.name = 'Audio'
RETURNING p.sku, old.price AS old_price, new.price AS new_price;
ROLLBACK;
```

```text
BEGIN
   sku   | old_price | new_price
---------+-----------+-----------
 AUD-001 |    249.00 |    273.90
 AUD-002 |     79.00 |     86.90
(2 rows)

UPDATE 2
ROLLBACK
```

Before PostgreSQL 18, `RETURNING` only saw the new row; the old value had to be recomputed or captured with a
self-join in a CTE. `UPDATE ... FROM` is PostgreSQL syntax (SQL Server has a similar `FROM`); the standard and
portable way is a subquery in `WHERE`: `WHERE category_id IN (SELECT category_id FROM categories WHERE name =
'Audio')`. MySQL uses a multi-table `UPDATE products p JOIN categories k ON ... SET ...` and has no `RETURNING`;
MariaDB has `RETURNING` for `INSERT` and `DELETE` only; SQLite has `RETURNING` (new values only) since 3.35.

</details>

### E48. Restock from a delivery note

A delivery arrives: 50 Wireless Mice (ACC-001), 10 StudentBooks (LAP-003) and 5 units of an unknown SKU
`XXX-999`. Add the quantities to stock in one statement, and report the SKU that does not exist.

<details><summary>Hint</summary>

Put the delivery in a `VALUES` list and use it as a table in `UPDATE ... FROM`. An `UPDATE` silently ignores
rows that match nothing, so the unknown SKU needs a separate anti-join.

</details>

<details><summary>Solution</summary>

```sql
BEGIN;
WITH delivery(sku, qty) AS (VALUES ('ACC-001', 50), ('LAP-003', 10), ('XXX-999', 5)),
upd AS (
    UPDATE products p
    SET stock = p.stock + d.qty
    FROM delivery d
    WHERE p.sku = d.sku
    RETURNING p.sku, p.stock
)
SELECT d.sku, d.qty, upd.stock AS new_stock,
       CASE WHEN upd.sku IS NULL THEN 'UNKNOWN SKU' ELSE 'ok' END AS result
FROM delivery d LEFT JOIN upd ON upd.sku = d.sku
ORDER BY d.sku;
ROLLBACK;
```

```text
BEGIN
   sku   | qty | new_stock |   result
---------+-----+-----------+-------------
 ACC-001 |  50 |       200 | ok
 LAP-003 |  10 |        10 | ok
 XXX-999 |   5 |    (null) | UNKNOWN SKU
(3 rows)

ROLLBACK
```

A data-modifying CTE lets one statement both update and report. Note that `stock = p.stock + d.qty` is computed
from the row as locked by the update, so concurrent restocks do not lose increments (compare E62). If the same SKU
appeared twice in the delivery, `UPDATE ... FROM` would apply only **one** of the two matching rows (which one is
unspecified): aggregate the source first (`SELECT sku, sum(qty) ... GROUP BY sku`).

MySQL 8.4 uses a multi-table update; the source can be a `VALUES ROW(...)` table constructor:

```sql
START TRANSACTION;
UPDATE products p
JOIN (VALUES ROW('ACC-001', 50), ROW('LAP-003', 10), ROW('XXX-999', 5)) AS d(sku, qty)
  ON p.sku = d.sku
SET p.stock = p.stock + d.qty;
SELECT ROW_COUNT() AS updated;
SELECT sku, stock FROM products WHERE sku IN ('ACC-001', 'LAP-003');
ROLLBACK;
```

```text
+---------+
| updated |
+---------+
|       2 |
+---------+
+---------+-------+
| sku     | stock |
+---------+-------+
| ACC-001 |   200 |
| LAP-003 |    10 |
+---------+-------+
```

</details>

### E49. Delete duplicates, keep the first

In the `signups` table from E7, delete the duplicated rows, keeping the earliest sign-up for each normalized email.

<details><summary>Hint</summary>

Number the rows per normalized email ordered by `signed_at`, and delete those with a number greater than 1.

</details>

<details><summary>Solution</summary>

```sql
BEGIN;
DELETE FROM signups
WHERE signup_id IN (
    SELECT signup_id
    FROM (SELECT signup_id,
                 row_number() OVER (PARTITION BY lower(trim(email))
                                    ORDER BY signed_at, signup_id) AS rn
          FROM signups) t
    WHERE rn > 1)
RETURNING signup_id, email;

SELECT signup_id, email FROM signups ORDER BY signup_id;
ROLLBACK;
```

```text
BEGIN
 signup_id |       email
-----------+--------------------
         3 | Alice@Example.com
         5 | bob@example.com
         6 | ALICE@example.com
(3 rows)

DELETE 3
 signup_id |       email
-----------+-------------------
         1 | alice@example.com
         2 | bob@example.com
         4 | carol@example.com
         7 | dave@example.com
(4 rows)

ROLLBACK
```

An alternative without window functions is a self-join with `DELETE ... USING`: delete a row if an earlier row
with the same normalized email exists.

```sql
BEGIN;
DELETE FROM signups s
USING signups k
WHERE lower(trim(k.email)) = lower(trim(s.email))
  AND (k.signed_at, k.signup_id) < (s.signed_at, s.signup_id)
RETURNING s.signup_id;
ROLLBACK;
```

```text
BEGIN
 signup_id
-----------
         6
         3
         5
(3 rows)

DELETE 3
ROLLBACK
```

The row-value comparison `(a, b) < (c, d)` is a compact tiebreaker. In MySQL, a `DELETE` cannot select from its
own table in a subquery (error 1093), but the multi-table form works:

MySQL 8.4:

```sql
CREATE TABLE signups (signup_id INT PRIMARY KEY, email VARCHAR(100), signed_at DATETIME);
INSERT INTO signups VALUES (1,'alice@example.com','2026-01-02 10:00'), (2,'bob@example.com','2026-01-03 11:00'),
 (3,'Alice@Example.com ','2026-02-10 09:00'), (4,'carol@example.com','2026-02-11 12:00'),
 (5,'bob@example.com','2026-03-01 08:00'), (6,'ALICE@example.com','2026-03-05 18:00'),
 (7,'dave@example.com','2026-03-09 07:30');

DELETE s FROM signups s
JOIN signups k ON LOWER(TRIM(k.email)) = LOWER(TRIM(s.email)) AND k.signed_at < s.signed_at;
SELECT ROW_COUNT() AS deleted;
SELECT * FROM signups ORDER BY signup_id;
```

```text
+---------+
| deleted |
+---------+
|       3 |
+---------+
+-----------+-------------------+---------------------+
| signup_id | email             | signed_at           |
+-----------+-------------------+---------------------+
|         1 | alice@example.com | 2026-01-02 10:00:00 |
|         2 | bob@example.com   | 2026-01-03 11:00:00 |
|         4 | carol@example.com | 2026-02-11 12:00:00 |
|         7 | dave@example.com  | 2026-03-09 07:30:00 |
+-----------+-------------------+---------------------+
```

After a clean-up, add the unique expression index so the duplicates cannot return.

</details>

### E50. Archive cancelled orders atomically

Move cancelled orders and their items into archive tables in a single statement, so that no other session can
ever see an order in neither or both places.

<details><summary>Hint</summary>

`DELETE ... RETURNING` inside a CTE feeds an `INSERT`. All CTEs of a statement see the same snapshot, so the items
can still be read even though the order delete cascades to them.

</details>

<details><summary>Solution</summary>

```sql
BEGIN;
CREATE TABLE orders_archive      (LIKE orders);
CREATE TABLE order_items_archive (LIKE order_items);

WITH gone AS (
    DELETE FROM orders WHERE status = 'cancelled' RETURNING *
), arch_orders AS (
    INSERT INTO orders_archive SELECT * FROM gone RETURNING order_id
), arch_items AS (
    INSERT INTO order_items_archive
    SELECT oi.* FROM order_items oi JOIN gone USING (order_id)
    RETURNING order_id
)
SELECT (SELECT count(*) FROM arch_orders) AS orders_moved,
       (SELECT count(*) FROM arch_items)  AS items_moved;

SELECT count(*) AS orders_left FROM orders;
ROLLBACK;
```

```text
BEGIN
CREATE TABLE
CREATE TABLE
 orders_moved | items_moved
--------------+-------------
            2 |           2
(1 row)

 orders_left
-------------
          16
(1 row)

ROLLBACK
```

`LIKE orders` copies columns, types and `NOT NULL`, but not the identity property, keys or foreign keys, which is
what an archive wants. Because the statement is atomic, a failure in any part (for example a constraint on the
archive table) undoes the delete too. MySQL has no data-modifying CTEs: do `INSERT ... SELECT` then `DELETE` in one
transaction, using the same `WHERE` and ideally locking the rows first (`SELECT ... FOR UPDATE`), so that an order
cancelled in between is not deleted without being archived.

</details>

### E51. Synchronize from a supplier feed with MERGE

The supplier "Orbit" sends its full catalogue: ACC-001 with a new price (27.90) and stock 140, and a new product
ACC-004 "USB-C Cable" (12.90, 300 units, category Accessories). Orbit products missing from the feed must be
marked as discontinued. Do it in one `MERGE` and report what happened to each row.

<details><summary>Hint</summary>

`MERGE INTO products USING feed ON sku` with `WHEN MATCHED`, `WHEN NOT MATCHED` (insert) and
`WHEN NOT MATCHED BY SOURCE` (PostgreSQL 17+). Restrict the last branch to Orbit products, or it would discontinue
the entire catalogue. `merge_action()` in `RETURNING` tells which branch fired.

</details>

<details><summary>Solution</summary>

```sql
BEGIN;
MERGE INTO products p
USING (VALUES ('ACC-001', 'Wireless Mouse', 27.90, 140),
              ('ACC-004', 'USB-C Cable',    12.90, 300)) AS f(sku, name, price, stock)
ON p.sku = f.sku
WHEN MATCHED AND (p.price, p.stock) IS DISTINCT FROM (f.price, f.stock) THEN
    UPDATE SET price = f.price, stock = f.stock
WHEN NOT MATCHED THEN
    INSERT (sku, name, category_id, price, stock, attributes)
    VALUES (f.sku, f.name, 4, f.price, f.stock, '{"brand":"Orbit"}')
WHEN NOT MATCHED BY SOURCE AND p.attributes->>'brand' = 'Orbit' AND NOT p.discontinued THEN
    UPDATE SET discontinued = true
RETURNING merge_action() AS action, p.sku, p.price, p.stock, p.discontinued;
ROLLBACK;
```

```text
BEGIN
 action |   sku   | price | stock | discontinued
--------+---------+-------+-------+--------------
 UPDATE | ACC-001 | 27.90 |   140 | f
 UPDATE | ACC-003 | 45.50 |    80 | t
 INSERT | ACC-004 | 12.90 |   300 | f
(3 rows)

MERGE 3
ROLLBACK
```

LAP-003 was already discontinued, so the `AND NOT p.discontinued` condition skips it and only ACC-003 is
reported. Conditions on `WHEN` branches avoid useless updates (and their dead row versions and trigger firings).
`MERGE` is SQL:2003 standard; MySQL has no `MERGE` (use `INSERT ... ON DUPLICATE KEY UPDATE` plus a separate
`UPDATE` for the "not in source" part); SQLite has no `MERGE` (use `INSERT ... ON CONFLICT DO UPDATE`). SQL Server
has `WHEN NOT MATCHED BY SOURCE` too. Recipe R10 shows simple upserts in all engines.

</details>

### E52. Cancel an order and give the stock back

Cancel order 18 (only if it is still pending or paid) and add its quantities back to the stock of its products, in
one statement. Return the new stock levels.

<details><summary>Hint</summary>

The first CTE updates the order and returns its id only if the status condition held; the main `UPDATE` adds the
quantities from `order_items` for that id.

</details>

<details><summary>Solution</summary>

```sql
BEGIN;
WITH cancelled AS (
    UPDATE orders SET status = 'cancelled'
    WHERE order_id = 18 AND status IN ('pending', 'paid')
    RETURNING order_id
)
UPDATE products p
SET stock = p.stock + oi.quantity
FROM order_items oi
JOIN cancelled c ON c.order_id = oi.order_id
WHERE p.product_id = oi.product_id
RETURNING p.sku, old.stock AS old_stock, new.stock AS new_stock;

-- running it a second time changes nothing: the order is no longer pending
WITH cancelled AS (
    UPDATE orders SET status = 'cancelled'
    WHERE order_id = 18 AND status IN ('pending', 'paid')
    RETURNING order_id
)
UPDATE products p
SET stock = p.stock + oi.quantity
FROM order_items oi
JOIN cancelled c ON c.order_id = oi.order_id
WHERE p.product_id = oi.product_id
RETURNING p.sku;
ROLLBACK;
```

```text
BEGIN
   sku   | old_stock | new_stock
---------+-----------+-----------
 LAP-001 |        12 |        13
 ACC-002 |        60 |        61
(2 rows)

UPDATE 2
 sku
-----
(0 rows)

UPDATE 0
ROLLBACK
```

Putting the status check into the `WHERE` of the `UPDATE` makes the operation idempotent and safe under
concurrency: if two requests cancel the same order at the same time, the second waits for the first's row lock,
re-evaluates the condition, finds `cancelled`, and does nothing. A "check with SELECT, then update" version would
return the stock twice. See [11-transactions-concurrency-and-locking.md](11-transactions-concurrency-and-locking.md).

</details>

## 9. Design (E53-E56)

Theory: [09-database-design-and-modeling.md](09-database-design-and-modeling.md),
[02-data-types-tables-and-constraints.md](02-data-types-tables-and-constraints.md).

### E53. A reviews table

Design a `reviews` table: a customer can review a product at most once, with a rating from 1 to 5 and an optional
text. Then prove the constraints work by inserting valid and invalid rows.

<details><summary>Hint</summary>

Composite primary key `(product_id, customer_id)`, two foreign keys, `CHECK (rating BETWEEN 1 AND 5)`. Put the
column you filter by most (`product_id`: "reviews of this product") first in the key.

</details>

<details><summary>Solution</summary>

```sql
CREATE TABLE reviews (
    product_id   integer  NOT NULL REFERENCES products (product_id),
    customer_id  integer  NOT NULL REFERENCES customers (customer_id),
    rating       smallint NOT NULL CHECK (rating BETWEEN 1 AND 5),
    body         text,
    created_at   timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (product_id, customer_id)
);
CREATE INDEX ON reviews (customer_id);

INSERT INTO reviews (product_id, customer_id, rating, body) VALUES (1, 1, 5, 'Fast and light');
INSERT INTO reviews (product_id, customer_id, rating) VALUES (1, 2, 4), (7, 2, 3);
INSERT INTO reviews (product_id, customer_id, rating) VALUES (1, 1, 2);
INSERT INTO reviews (product_id, customer_id, rating) VALUES (4, 1, 6);
INSERT INTO reviews (product_id, customer_id, rating) VALUES (4, 99, 4);

SELECT p.name, count(*) AS reviews, round(avg(r.rating), 2) AS avg_rating
FROM reviews r JOIN products p USING (product_id)
GROUP BY p.name ORDER BY p.name;
```

```text
CREATE TABLE
CREATE INDEX
INSERT 0 1
INSERT 0 2
ERROR:  duplicate key value violates unique constraint "reviews_pkey"
DETAIL:  Key (product_id, customer_id)=(1, 1) already exists.
ERROR:  new row for relation "reviews" violates check constraint "reviews_rating_check"
DETAIL:  Failing row contains (4, 1, 6, null, 2026-12-13 21:59:55.155682+00).
ERROR:  insert or update on table "reviews" violates foreign key constraint "reviews_customer_id_fkey"
DETAIL:  Key (customer_id)=(99) is not present in table "customers".
            name             | reviews | avg_rating
-----------------------------+---------+------------
 Noise-Cancelling Headphones |       1 |       3.00
 UltraBook 14                |       2 |       4.50
(2 rows)
```

The primary key gives "at most once" and an index for "reviews of product X"; the extra index on `customer_id`
serves "reviews by customer X" and the foreign-key check when a customer is deleted. A rule like "only customers
who bought the product may review it" cannot be a `CHECK` (no subqueries in checks); options are a trigger, or a
foreign key to a table of verified purchases. Ratings are `smallint` with a `CHECK`, not an enum: they are ordered
numbers you average.

</details>

### E54. Price history without overlaps

Products change price over time. Design a table that stores the price valid during each period, guarantees that
periods of the same product never overlap, and answers "what was the price of product 1 on 2026-04-10?".

<details><summary>Hint</summary>

Use a range type (`daterange`) for the validity period. PostgreSQL 18 added temporal keys:
`PRIMARY KEY (product_id, valid WITHOUT OVERLAPS)`, backed by a GiST index (the `btree_gist` extension supplies GiST
support for the integer column). On older versions, use an exclusion constraint.

</details>

<details><summary>Solution</summary>

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE product_prices (
    product_id integer       NOT NULL REFERENCES products (product_id),
    price      numeric(10,2) NOT NULL CHECK (price >= 0),
    valid      daterange     NOT NULL,
    PRIMARY KEY (product_id, valid WITHOUT OVERLAPS)
);

INSERT INTO product_prices VALUES
 (1, 1299.00, '[2025-01-01,2026-04-01)'),
 (1, 1249.00, '[2026-04-01,2026-05-01)'),
 (1, 1299.00, '[2026-05-01,)');

-- overlaps the April promotion: rejected
INSERT INTO product_prices VALUES (1, 1199.00, '[2026-04-15,2026-04-30)');

SELECT price FROM product_prices WHERE product_id = 1 AND valid @> date '2026-04-10';
```

```text
CREATE EXTENSION
CREATE TABLE
INSERT 0 3
ERROR:  conflicting key value violates exclusion constraint "product_prices_pkey"
DETAIL:  Key (product_id, valid)=(1, [2026-04-15,2026-04-30)) conflicts with existing key (product_id, valid)=(1, [2026-04-01,2026-05-01)).
  price
---------
 1249.00
(1 row)
```

Now the "discount" question of E28 can be answered against the price valid on the order date:

```sql
SELECT oi.order_id, o.ordered_at::date, oi.unit_price, pp.price AS list_price_then
FROM order_items oi
JOIN orders o          ON o.order_id = oi.order_id
JOIN product_prices pp ON pp.product_id = oi.product_id AND pp.valid @> o.ordered_at::date
WHERE oi.product_id = 1
ORDER BY oi.order_id;
```

```text
 order_id | ordered_at | unit_price | list_price_then
----------+------------+------------+-----------------
        1 | 2026-01-05 |    1299.00 |         1299.00
        7 | 2026-04-10 |    1249.00 |         1249.00
       18 | 2026-11-20 |    1299.00 |         1299.00
(3 rows)
```

Order 7 paid exactly the promotional price of the time, so it was not a discount after all. The half-open range
`[start, end)` lets one period end exactly where the next begins. Before PostgreSQL 18, write the constraint as
`EXCLUDE USING gist (product_id WITH =, valid WITH &&)`. MySQL, MariaDB and SQLite have no range types or exclusion
constraints; MariaDB has system-versioned and application-time period tables
(`PERIOD FOR valid(start_date, end_date)` with `UNIQUE (product_id, valid WITHOUT OVERLAPS)`), MySQL needs a trigger.

</details>

### E55. Product tags (many-to-many)

Add free-form tags to products, then find products that have **both** the tags `wireless` and `gift`, and
products tagged `gift` but not `wireless`.

<details><summary>Hint</summary>

A junction table `product_tags (product_id, tag)` with a composite primary key. "Both" is relational division
with a fixed divisor: filter on the two tags and require `count(DISTINCT tag) = 2`.

</details>

<details><summary>Solution</summary>

```sql
CREATE TABLE product_tags (
    product_id integer NOT NULL REFERENCES products (product_id) ON DELETE CASCADE,
    tag        text    NOT NULL CHECK (tag = lower(tag)),
    PRIMARY KEY (product_id, tag)
);
CREATE INDEX ON product_tags (tag, product_id);

INSERT INTO product_tags VALUES
 (4, 'wireless'), (4, 'gift'), (7, 'wireless'), (7, 'gift'), (8, 'wireless'),
 (9, 'gift'), (10, 'gift'), (13, 'gift'), (13, 'bestseller');

SELECT p.name
FROM product_tags t JOIN products p USING (product_id)
WHERE t.tag IN ('wireless', 'gift')
GROUP BY p.product_id, p.name
HAVING count(DISTINCT t.tag) = 2
ORDER BY p.name;

SELECT p.name
FROM product_tags t JOIN products p USING (product_id)
WHERE t.tag = 'gift'
  AND NOT EXISTS (SELECT 1 FROM product_tags x WHERE x.product_id = t.product_id AND x.tag = 'wireless')
ORDER BY p.name;
```

```text
CREATE TABLE
CREATE INDEX
INSERT 0 9
            name
-----------------------------
 Noise-Cancelling Headphones
 Wireless Mouse
(2 rows)

       name
------------------
 Chef Knife
 Espresso Machine
 Learning SQL
(3 rows)
```

The second index `(tag, product_id)` serves "products with tag X"; the primary key serves "tags of product Y".
The `CHECK (tag = lower(tag))` keeps `Gift` and `gift` from becoming two tags. An alternative is a `text[]` column
with a GIN index (`WHERE tags @> '{wireless,gift}'`): simpler to query, but you lose the foreign key to a tag
table and per-tag metadata. [08-json-arrays-full-text-and-special-types.md](08-json-arrays-full-text-and-special-types.md)
covers arrays.

</details>

### E56. Is the data really normalized? Checking dependencies in the data

Two design questions about the shop schema, answered with queries:

1. `order_items.unit_price` looks redundant with `products.price`. Is it?
2. Somebody proposes dropping `products.category_id` because "the SKU prefix already tells the category". Does the
   data support that functional dependency (prefix -> category)?

<details><summary>Hint</summary>

A column is derivable only if it is always equal to the expression that would replace it. A functional
dependency X -> Y holds in the data when no X value maps to two Y values: `GROUP BY X HAVING count(DISTINCT Y) > 1`
must return nothing.

</details>

<details><summary>Solution</summary>

```sql
SELECT count(*) AS lines,
       count(*) FILTER (WHERE oi.unit_price <> p.price) AS lines_with_other_price
FROM order_items oi JOIN products p USING (product_id);
```

```text
 lines | lines_with_other_price
-------+------------------------
    31 |                      2
(1 row)
```

`unit_price` is not redundant: it records the price **at the time of the order** (a fact about the order line),
while `products.price` is the current list price. If prices change, every historical order total computed from
`products.price` would change too. Storing it is correct normalization, not duplication.

```sql
SELECT left(sku, 3) AS prefix, count(DISTINCT category_id) AS categories,
       string_agg(DISTINCT category_id::text, ',') AS category_ids
FROM products
GROUP BY left(sku, 3)
ORDER BY prefix;

SELECT left(sku, 3) AS prefix
FROM products
GROUP BY left(sku, 3)
HAVING count(DISTINCT category_id) > 1;
```

```text
 prefix | categories | category_ids
--------+------------+--------------
 ACC    |          1 | 4
 AUD    |          1 | 5
 BOK    |          1 | 8
 HOM    |          1 | 6
 KIT    |          1 | 7
 LAP    |          1 | 3
(6 rows)

 prefix
--------
(0 rows)
```

The data does satisfy prefix -> category today, but that only shows the dependency has not been violated yet; it
does not make it a rule. Encoding meaning in an identifier makes re-categorizing a product require a new SKU, and
a category has no prefix of its own once the tree grows (HOM-001 sits in the parent category Home while KIT
products sit in its child Kitchen). Keep the foreign key: the dependency belongs to the business rules, not to
the string format.

</details>

## 10. Performance reasoning (E57-E60)

Theory: [10-indexes-query-planning-and-performance.md](10-indexes-query-planning-and-performance.md).
The shop tables are too small for the planner to bother with indexes, so these exercises use a generated
500,000-row table. The counts and plan shapes are reproducible; buffer counts can vary slightly.

```sql
CREATE TABLE orders_big AS
SELECT g AS order_id,
       (g % 5000) + 1 AS customer_id,
       timestamptz '2024-01-01 00:00+00' + g * interval '157 seconds' AS ordered_at,
       (ARRAY['pending','paid','shipped','delivered','cancelled'])[g % 5 + 1] AS status,
       round((g % 1000) + 0.99, 2) AS amount
FROM generate_series(1, 500000) AS g;
ALTER TABLE orders_big ADD PRIMARY KEY (order_id);
CREATE INDEX orders_big_ordered_at_idx ON orders_big (ordered_at);
VACUUM ANALYZE orders_big;
SELECT count(*), min(ordered_at), max(ordered_at) FROM orders_big;
```

```text
SELECT 500000
ALTER TABLE
CREATE INDEX
VACUUM
 count  |          min           |          max
--------+------------------------+------------------------
 500000 | 2024-01-01 00:02:37+00 | 2026-06-27 13:33:20+00
(1 row)
```

### E57. Why is the index on ordered_at not used?

This query counts the orders of one day, and it is slow even though `ordered_at` is indexed. Explain why and fix
it.

```sql
SELECT count(*) FROM orders_big WHERE ordered_at::date = '2025-06-01';
```

<details><summary>Hint</summary>

An index on `ordered_at` stores `ordered_at` values. The planner cannot use it to search for values of an
expression of `ordered_at`. Rewrite the predicate so that the bare column is compared with constants.

</details>

<details><summary>Solution</summary>

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT count(*) FROM orders_big WHERE ordered_at::date = '2025-06-01';
```

```text
                                   QUERY PLAN
--------------------------------------------------------------------------------
 Finalize Aggregate (actual rows=1.00 loops=1)
   Buffers: shared hit=3904
   ->  Gather (actual rows=3.00 loops=1)
         Workers Planned: 2
         Workers Launched: 2
         Buffers: shared hit=3904
         ->  Partial Aggregate (actual rows=1.00 loops=3)
               Buffers: shared hit=3904
               ->  Parallel Seq Scan on orders_big (actual rows=183.33 loops=3)
                     Filter: ((ordered_at)::date = '2025-06-01'::date)
                     Rows Removed by Filter: 166483
                     Buffers: shared hit=3904
 Planning:
   Buffers: shared hit=86
(14 rows)
```

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT count(*) FROM orders_big
WHERE ordered_at >= '2025-06-01' AND ordered_at < '2025-06-02';
```

```text
                                                                           QUERY PLAN
----------------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate (actual rows=1.00 loops=1)
   Buffers: shared hit=1 read=4
   ->  Index Only Scan using orders_big_ordered_at_idx on orders_big (actual rows=550.00 loops=1)
         Index Cond: ((ordered_at >= '2025-06-01 00:00:00+00'::timestamp with time zone) AND (ordered_at < '2025-06-02 00:00:00+00'::timestamp with time zone))
         Heap Fetches: 0
         Index Searches: 1
         Buffers: shared hit=1 read=4
 Planning:
   Buffers: shared hit=88
(9 rows)
```

Both count 550 rows. The first reads every page of the table (a parallel sequential scan filtering 500,000 rows);
the second descends the index and reads only the matching entries (an index-only scan, since `count(*)` needs no
other column). A predicate that can use an index is called **sargable** ("search argument able"): column on one
side, constant expression on the other.

You might try an expression index instead, but it fails here:

```sql
CREATE INDEX ON orders_big ((ordered_at::date));
```

```text
ERROR:  functions in index expression must be marked IMMUTABLE
LINE 1: CREATE INDEX ON orders_big ((ordered_at::date));
                                    ^
```

Casting `timestamptz` to `date` depends on the `TimeZone` setting, so it is not immutable and cannot be indexed.
`(ordered_at AT TIME ZONE 'UTC')::date` is immutable and could be indexed, but then queries must repeat that exact
expression. The range rewrite is the better fix: it needs no new index and has no time-zone ambiguity.

</details>

### E58. Choosing a composite index

The application runs this query constantly: the five latest orders of a customer since a date. Which index
serves it best, `(ordered_at, customer_id)` or `(customer_id, ordered_at)`? Measure.

```sql
SELECT order_id, ordered_at, amount FROM orders_big
WHERE customer_id = 42 AND ordered_at >= '2025-01-01'
ORDER BY ordered_at DESC LIMIT 5;
```

<details><summary>Hint</summary>

In a B-tree on `(a, b)`, rows with the same `a` are stored sorted by `b`. Equality columns first, then the range or
sort column.

</details>

<details><summary>Solution</summary>

Only the single-column index exists so far:

```sql
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT order_id, ordered_at, amount FROM orders_big
WHERE customer_id = 42 AND ordered_at >= '2025-01-01'
ORDER BY ordered_at DESC LIMIT 5;
```

```text
                                             QUERY PLAN
----------------------------------------------------------------------------------------------------
 Limit (actual rows=5.00 loops=1)
   Buffers: shared hit=195 read=71
   ->  Index Scan Backward using orders_big_ordered_at_idx on orders_big (actual rows=5.00 loops=1)
         Index Cond: (ordered_at >= '2025-01-01 00:00:00+00'::timestamp with time zone)
         Filter: (customer_id = 42)
         Rows Removed by Filter: 24955
         Index Searches: 1
         Buffers: shared hit=195 read=71
 Planning:
   Buffers: shared hit=115
(10 rows)
```

The planner walks the `ordered_at` index backwards and filters by customer: it must skip about 5,000 other
customers' rows for each hit. Now with equality first:

```sql
CREATE INDEX orders_big_cust_time_idx ON orders_big (customer_id, ordered_at);
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT order_id, ordered_at, amount FROM orders_big
WHERE customer_id = 42 AND ordered_at >= '2025-01-01'
ORDER BY ordered_at DESC LIMIT 5;
```

```text
CREATE INDEX
                                                   QUERY PLAN
-----------------------------------------------------------------------------------------------------------------
 Limit (actual rows=5.00 loops=1)
   Buffers: shared hit=5 read=3
   ->  Index Scan Backward using orders_big_cust_time_idx on orders_big (actual rows=5.00 loops=1)
         Index Cond: ((customer_id = 42) AND (ordered_at >= '2025-01-01 00:00:00+00'::timestamp with time zone))
         Index Searches: 1
         Buffers: shared hit=5 read=3
 Planning:
   Buffers: shared hit=96 read=1
(8 rows)
```

With `(customer_id, ordered_at)` the entries for customer 42 are contiguous and already sorted by time, so the
scan reads exactly 5 index entries backwards and stops: no sort, no filter, 8 buffers instead of 266. The index `(ordered_at, customer_id)` would be little better than the single-column one, because the
range on the first column spans most of the index and `customer_id` can only be used as a filter inside it.
B-trees can be read in both directions, so `DESC` in the index definition is unnecessary here; it matters only for
mixed orders such as `ORDER BY a ASC, b DESC`.

</details>

### E59. Substring search

Find customers' emails containing `user12345@` in a 200,000-row table. A B-tree index on `email` exists. Why
doesn't it help, and what does?

```sql
CREATE TABLE emails_big AS
SELECT g AS id, 'user' || g || '@' || (ARRAY['example.com','mail.org','corp.net'])[g % 3 + 1] AS email
FROM generate_series(1, 200000) AS g;
CREATE INDEX emails_big_email_idx ON emails_big (email);
VACUUM ANALYZE emails_big;
```

```text
SELECT 200000
CREATE INDEX
VACUUM
```

<details><summary>Hint</summary>

A B-tree can only search on a known prefix (and, with a non-C collation, only with the `text_pattern_ops`
operator class). For `%...%`, PostgreSQL needs a trigram index (`pg_trgm`).

</details>

<details><summary>Solution</summary>

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT * FROM emails_big WHERE email LIKE '%user12345@%';
```

```text
                    QUERY PLAN
---------------------------------------------------
 Seq Scan on emails_big (actual rows=1.00 loops=1)
   Filter: (email ~~ '%user12345@%'::text)
   Rows Removed by Filter: 199999
   Buffers: shared hit=1344
 Planning:
   Buffers: shared hit=57
(6 rows)
```

Sequential scan: a leading wildcard means "could be anywhere", and a B-tree sorted by the whole string cannot
narrow that down. Even a prefix search does not use this index, because the database collation is `en_US.utf8`.
PostgreSQL uses a plain B-tree for `LIKE 'prefix%'` only under the `C` collation, where sort order equals byte
order. (On this test server, which runs on Alpine Linux with musl libc, `en_US.utf8` actually sorts in byte order
too, but PostgreSQL does not rely on that; on glibc systems it is a genuine dictionary order.)

```sql
EXPLAIN (COSTS OFF) SELECT * FROM emails_big WHERE email LIKE 'user12345@%';
```

```text
                QUERY PLAN
------------------------------------------
 Seq Scan on emails_big
   Filter: (email ~~ 'user12345@%'::text)
(2 rows)
```

An index with the `text_pattern_ops` operator class (or `COLLATE "C"`) fixes prefix searches:

```sql
CREATE INDEX emails_big_email_pattern ON emails_big (email text_pattern_ops);
EXPLAIN (COSTS OFF) SELECT * FROM emails_big WHERE email LIKE 'user12345@%';
```

```text
CREATE INDEX
                                     QUERY PLAN
------------------------------------------------------------------------------------
 Index Scan using emails_big_email_pattern on emails_big
   Index Cond: ((email ~>=~ 'user12345@'::text) AND (email ~<~ 'user12345A'::text))
   Filter: (email ~~ 'user12345@%'::text)
(3 rows)
```

For a substring anywhere, a trigram GIN index indexes every 3-character substring:

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX emails_big_email_trgm ON emails_big USING gin (email gin_trgm_ops);
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT * FROM emails_big WHERE email LIKE '%user12345@%';
```

```text
CREATE EXTENSION
CREATE INDEX
                                 QUERY PLAN
-----------------------------------------------------------------------------
 Bitmap Heap Scan on emails_big (actual rows=1.00 loops=1)
   Recheck Cond: (email ~~ '%user12345@%'::text)
   Heap Blocks: exact=1
   Buffers: shared hit=157
   ->  Bitmap Index Scan on emails_big_email_trgm (actual rows=1.00 loops=1)
         Index Cond: (email ~~ '%user12345@%'::text)
         Index Searches: 1
         Buffers: shared hit=156
 Planning:
   Buffers: shared hit=69
(10 rows)
```

The bitmap index scan finds the candidate rows from the trigrams, and the recheck removes false positives
(rows that contain all the trigrams of the pattern, but not in the right sequence). Trigram indexes also accelerate `ILIKE`, regular expressions and similarity search,
at the cost of a large index and slower writes. For word search in prose, use full-text search instead (recipe
R28). In MySQL there is no trigram index; InnoDB `FULLTEXT` with the ngram parser is the nearest equivalent.

</details>

### E60. Covering index and index-only scans

The finance report sums `amount` per customer: `SELECT sum(amount) FROM orders_big WHERE customer_id = 42`.
Make it read only the index.

<details><summary>Hint</summary>

An index-only scan is possible when all referenced columns are in the index and the visibility map says the pages
are all-visible (after `VACUUM`). `INCLUDE` adds payload columns to a B-tree without making them part of the key.

</details>

<details><summary>Solution</summary>

With the index from E58, PostgreSQL still visits the table to fetch `amount`:

```sql
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT sum(amount) FROM orders_big WHERE customer_id = 42;
```

```text
                                       QUERY PLAN
----------------------------------------------------------------------------------------
 Aggregate (actual rows=1.00 loops=1)
   Buffers: shared hit=103 read=1
   ->  Bitmap Heap Scan on orders_big (actual rows=100.00 loops=1)
         Recheck Cond: (customer_id = 42)
         Heap Blocks: exact=100
         Buffers: shared hit=103 read=1
         ->  Bitmap Index Scan on orders_big_cust_time_idx (actual rows=100.00 loops=1)
               Index Cond: (customer_id = 42)
               Index Searches: 1
               Buffers: shared hit=3 read=1
 Planning:
   Buffers: shared hit=121
(12 rows)
```

```sql
CREATE INDEX orders_big_cust_cover_idx ON orders_big (customer_id) INCLUDE (amount);
VACUUM ANALYZE orders_big;
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF, SUMMARY OFF)
SELECT sum(amount) FROM orders_big WHERE customer_id = 42;
```

```text
CREATE INDEX
VACUUM
                                            QUERY PLAN
--------------------------------------------------------------------------------------------------
 Aggregate (actual rows=1.00 loops=1)
   Buffers: shared hit=1 read=4
   ->  Index Only Scan using orders_big_cust_cover_idx on orders_big (actual rows=100.00 loops=1)
         Index Cond: (customer_id = 42)
         Heap Fetches: 0
         Index Searches: 1
         Buffers: shared hit=1 read=4
 Planning:
   Buffers: shared hit=44
(9 rows)
```

`Heap Fetches: 0` confirms the table was not touched. The 100 rows of customer 42 are scattered over 100
different table pages (the generator spreads them every 5,000 rows), so skipping the heap saves about 100 page
reads per query. `INCLUDE` columns cannot be used for searching or ordering, but they do not bloat the upper
levels of the tree either. MySQL/InnoDB has no `INCLUDE`; put the column at the end of the key instead
(`(customer_id, amount)`), and note that every InnoDB secondary index already contains the primary key.
Each extra index slows down writes: drop the ones that do not pay for themselves (recipe R36).

</details>

## 11. Transactions (E61-E64)

Theory: [11-transactions-concurrency-and-locking.md](11-transactions-concurrency-and-locking.md).

### E61. All or nothing

Move 10 units of stock from ProBook 16 (LAP-002, which has only 5) to UltraBook 14 (LAP-001) as two `UPDATE`s in a
transaction. What happens, and what state is the transaction in after the error?

<details><summary>Hint</summary>

`stock` has `CHECK (stock >= 0)`. In PostgreSQL, after an error every further statement in the transaction is
refused until `ROLLBACK` (or `ROLLBACK TO SAVEPOINT`).

</details>

<details><summary>Solution</summary>

```sql
BEGIN;
UPDATE products SET stock = stock - 10 WHERE sku = 'LAP-002';
UPDATE products SET stock = stock + 10 WHERE sku = 'LAP-001';
COMMIT;
SELECT sku, stock FROM products WHERE sku IN ('LAP-001', 'LAP-002') ORDER BY sku;
```

```text
BEGIN
ERROR:  new row for relation "products" violates check constraint "products_stock_check"
DETAIL:  Failing row contains (2, LAP-002, ProBook 16, 3, 2199.00, -5, {"brand": "Nimbus", "color": "grey", "ram_gb": 32}, f).
ERROR:  current transaction is aborted, commands ignored until end of transaction block
ROLLBACK
   sku   | stock
---------+-------
 LAP-001 |    12
 LAP-002 |     5
(2 rows)
```

The first update violates the check, the transaction enters the aborted state, the second update is refused, and
`COMMIT` on an aborted transaction performs a `ROLLBACK` (psql prints `ROLLBACK`). Stock is unchanged: no units
disappeared. MySQL behaves differently: an error aborts only the failing **statement**, the transaction stays open,
and a careless script that ignores the error and commits will commit the second update alone. Always check for
errors and roll back explicitly. A single-statement version is atomic by itself; here it fails as a whole too,
leaving both rows untouched:

```sql
UPDATE products
SET stock = stock + CASE sku WHEN 'LAP-002' THEN -10 ELSE 10 END
WHERE sku IN ('LAP-002', 'LAP-001');
```

```text
ERROR:  new row for relation "products" violates check constraint "products_stock_check"
DETAIL:  Failing row contains (2, LAP-002, ProBook 16, 3, 2199.00, -5, {"brand": "Nimbus", "color": "grey", "ram_gb": 32}, f).
```

</details>

### E62. The lost update

Two clerks sell a Mechanical Keyboard at the same moment. The application reads the stock, subtracts one and
writes the result back. Show that one sale is lost, and fix it in two different ways.

<details><summary>Hint</summary>

At `READ COMMITTED`, a plain `SELECT` takes no lock: both sessions read 60 and both write 59. Fixes: let the
database do the arithmetic (`SET stock = stock - 1`), or lock the row when reading (`SELECT ... FOR UPDATE`).

</details>

<details><summary>Solution</summary>

The script drives two psql sessions with a small delay, on a demo table. `\gset` stores the selected value in a
psql variable, which plays the role of the application's memory.

```bash
# file: lost-update.sh  (set PSQL to your connection, e.g. PSQL="psql -X -q -d practice")
PSQL=${PSQL:-"psql -X -q"}

sale() {   # $1 = session name, $2 = delay, $3 = SQL used to read the stock
  sleep "$2"
  $PSQL -t -A <<SQL | grep -v '^$' | sed "s/^/  $1: /"
BEGIN;
$3 \gset
SELECT 'read ' || :stock || ', writing ' || (:stock - 1);
SELECT pg_sleep(1);
UPDATE stock_demo SET stock = :stock - 1 WHERE sku = 'ACC-002';
COMMIT;
SQL
}

for mode in "plain SELECT" "SELECT ... FOR UPDATE"; do
  $PSQL -c "DROP TABLE IF EXISTS stock_demo;
            CREATE TABLE stock_demo (sku text PRIMARY KEY, stock int);
            INSERT INTO stock_demo VALUES ('ACC-002', 60);"
  if [ "$mode" = "plain SELECT" ]; then lock=""; else lock="FOR UPDATE"; fi
  read_sql="SELECT stock FROM stock_demo WHERE sku = 'ACC-002' $lock"
  echo "$mode:"
  sale A 0 "$read_sql" & sale B 0.3 "$read_sql" & wait
  $PSQL -t -A -c "SELECT '  final stock: ' || stock FROM stock_demo"
done
```

```text
NOTICE:  table "stock_demo" does not exist, skipping
plain SELECT:
  A: read 60, writing 59
  B: read 60, writing 59
  final stock: 59
SELECT ... FOR UPDATE:
  A: read 60, writing 59
  B: read 59, writing 58
  final stock: 58
```

With a plain `SELECT`, both sessions read 60 and the final stock is 59 although two keyboards were sold. With
`FOR UPDATE`, session B's read blocks until A commits and then returns the committed 59, so B writes 58.

The simplest fix needs no explicit lock at all, because an `UPDATE` re-reads the latest committed row version
after waiting for a lock (the demo table holds 58 after the script):

```sql
UPDATE stock_demo SET stock = stock - 1 WHERE sku = 'ACC-002' AND stock >= 1 RETURNING stock;
```

```text
 stock
-------
    57
(1 row)

UPDATE 1
```

The `AND stock >= 1` turns "sell only if available" into one atomic step: zero rows updated means out of stock.
A third fix is `REPEATABLE READ` (or `SERIALIZABLE`), under which PostgreSQL makes the second writer fail with
`could not serialize access due to concurrent update`, and the application retries. Optimistic locking with a
version column (`UPDATE ... SET version = version + 1 WHERE id = ? AND version = ?`) is the variant for long
"user think time" transactions. MySQL behaves like PostgreSQL for the first two fixes, but its `REPEATABLE READ`
does not detect this conflict: the lost update happens there too unless you lock or update atomically.

</details>

### E63. Savepoints: keep the good part

Insert a new order for customer 10 with three lines, where one line refers to a product that does not exist.
Keep the order and the valid lines, skip the bad line.

<details><summary>Hint</summary>

`SAVEPOINT` before each risky statement; `ROLLBACK TO SAVEPOINT` undoes only that statement and clears the
aborted state.

</details>

<details><summary>Solution</summary>

```sql
BEGIN;
INSERT INTO orders (customer_id, status, ordered_at)
VALUES (10, 'pending', '2026-12-01 10:00+00') RETURNING order_id;

SAVEPOINT line1;
INSERT INTO order_items VALUES (19, 13, 1, 39.99);
SAVEPOINT line2;
INSERT INTO order_items VALUES (19, 999, 1, 10.00);
ROLLBACK TO SAVEPOINT line2;
INSERT INTO order_items VALUES (19, 15, 2, 14.50);

SELECT order_id, product_id, quantity FROM order_items WHERE order_id = 19;
ROLLBACK;  -- would be COMMIT in real life; rolled back to keep the sample data intact
```

```text
BEGIN
 order_id
----------
       19
(1 row)

INSERT 0 1
SAVEPOINT
INSERT 0 1
SAVEPOINT
ERROR:  insert or update on table "order_items" violates foreign key constraint "order_items_product_id_fkey"
DETAIL:  Key (product_id)=(999) is not present in table "products".
ROLLBACK
INSERT 0 1
 order_id | product_id | quantity
----------+------------+----------
       19 |         13 |        1
       19 |         15 |        2
(2 rows)

ROLLBACK
```

The foreign-key error aborted only the work after `SAVEPOINT line2`. Savepoints are not free: each one is a
subtransaction, and thousands of them in one transaction hurt performance in PostgreSQL. Drivers that offer
"autosave" or "rollback on error" (psql's `ON_ERROR_ROLLBACK`) create one per statement. Note that the order id
19 was taken from the identity column; after the rollback, the next order will get 20, not 19, because sequences
are not transactional.

</details>

### E64. A job queue with SKIP LOCKED

Several workers take jobs from a table. Each job must be processed by exactly one worker, and workers must not
wait for each other. Show three concurrent workers with `FOR UPDATE SKIP LOCKED`, and what happens without
`SKIP LOCKED`.

<details><summary>Hint</summary>

Select the oldest queued job `FOR UPDATE SKIP LOCKED LIMIT 1`: a row locked by another worker is skipped instead
of waited for. Mark it as taken in the same transaction.

</details>

<details><summary>Solution</summary>

```bash
# file: job-queue.sh
PSQL=${PSQL:-"psql -X -q"}

worker() {  # $1 = name, $2 = delay, $3 = locking clause
  sleep "$2"
  $PSQL -t -A <<SQL | grep -v '^$' | sed "s/^/  worker $1: /"
BEGIN;
WITH next AS (
    SELECT job_id FROM jobs WHERE status = 'queued'
    ORDER BY job_id LIMIT 1 $3
)
UPDATE jobs j SET status = 'running', worker = '$1'
FROM next WHERE j.job_id = next.job_id
RETURNING 'took job ' || j.job_id;
SELECT 'waited ' || round(extract(epoch FROM clock_timestamp() - now())::numeric, 1) || ' s';
SELECT pg_sleep(1);
COMMIT;
SQL
}

for clause in "FOR UPDATE SKIP LOCKED" "FOR UPDATE"; do
  $PSQL -c "DROP TABLE IF EXISTS jobs;
            CREATE TABLE jobs (job_id int PRIMARY KEY, status text NOT NULL, worker text);
            INSERT INTO jobs SELECT g, 'queued', NULL FROM generate_series(1, 5) g;"
  echo "$clause:"
  worker A 0 "$clause" & worker B 0.2 "$clause" & worker C 0.4 "$clause" & wait
  $PSQL -t -A -c "SELECT '  queue: ' || string_agg(job_id || '=' || coalesce(worker, '-'), ' ' ORDER BY job_id) FROM jobs"
done
```

```text
NOTICE:  table "jobs" does not exist, skipping
FOR UPDATE SKIP LOCKED:
  worker A: took job 1
  worker A: waited 0.0 s
  worker B: took job 2
  worker B: waited 0.0 s
  worker C: took job 3
  worker C: waited 0.0 s
  queue: 1=A 2=B 3=C 4=- 5=-
FOR UPDATE:
  worker A: took job 1
  worker A: waited 0.0 s
  worker B: took job 2
  worker B: waited 0.8 s
  worker C: took job 3
  worker C: waited 1.6 s
  queue: 1=A 2=B 3=C 4=- 5=-
```

With `SKIP LOCKED`, each worker immediately takes a different job. With plain `FOR UPDATE`, B blocks on A's lock
on job 1; when A commits, PostgreSQL re-checks the row, sees it is no longer `queued`, and moves on to job 2. C
waits for A and then for B in the same way. Every job is still taken once, but the workers run one after
another (B waited 0.8 s, C 1.6 s): the queue has no parallelism at all. `SKIP LOCKED` exists in PostgreSQL 9.5+, MySQL 8.0+ and MariaDB 10.6+; SQLite
has no row locks (one writer at a time). The `ORDER BY` gives approximately FIFO behaviour; strict ordering and
exactly-once processing need more (see [11-transactions-concurrency-and-locking.md](11-transactions-concurrency-and-locking.md)).

</details>

---

**Part 2: Cookbook**

Each recipe is self-contained: the problem, the PostgreSQL solution with its output, notes, and the MySQL/MariaDB
or SQLite variant when the syntax differs. Recipes that modify data use their own tables or roll back.

## 12. Dates, calendars and series (R1-R7)

### R1. Generate a date calendar

**Problem:** one row per day for a period, with useful attributes, to join facts against.

```sql
SELECT d::date AS day,
       to_char(d, 'Dy')            AS dow,
       extract(isodow FROM d)::int AS isodow,
       extract(week FROM d)::int   AS iso_week,
       extract(isodow FROM d) >= 6 AS weekend
FROM generate_series(date '2026-01-01', date '2026-01-07', interval '1 day') AS d;
```

```text
    day     | dow | isodow | iso_week | weekend
------------+-----+--------+----------+---------
 2026-01-01 | Thu |      4 |        1 | f
 2026-01-02 | Fri |      5 |        1 | f
 2026-01-03 | Sat |      6 |        1 | t
 2026-01-04 | Sun |      7 |        1 | t
 2026-01-05 | Mon |      1 |        2 | f
 2026-01-06 | Tue |      2 |        2 | f
 2026-01-07 | Wed |      3 |        2 | f
(7 rows)
```

`generate_series` with dates returns `timestamp` values; cast back to `date`. For heavy use, materialize a
calendar table once (one row per day for 50 years is only 18,000 rows) with holidays and fiscal periods.

MySQL 8.4 (recursive CTE; the default `cte_max_recursion_depth` of 1000 limits it to 1000 days unless you raise it):

```sql
WITH RECURSIVE cal AS (
    SELECT DATE '2026-01-01' AS day
    UNION ALL
    SELECT day + INTERVAL 1 DAY FROM cal WHERE day < '2026-01-07'
)
SELECT day, DATE_FORMAT(day, '%a') AS dow, WEEKDAY(day) + 1 AS isodow,
       WEEK(day, 3) AS iso_week, WEEKDAY(day) >= 5 AS weekend
FROM cal;
```

```text
+------------+------+--------+----------+---------+
| day        | dow  | isodow | iso_week | weekend |
+------------+------+--------+----------+---------+
| 2026-01-01 | Thu  |      4 |        1 |       0 |
| 2026-01-02 | Fri  |      5 |        1 |       0 |
| 2026-01-03 | Sat  |      6 |        1 |       1 |
| 2026-01-04 | Sun  |      7 |        1 |       1 |
| 2026-01-05 | Mon  |      1 |        2 |       0 |
| 2026-01-06 | Tue  |      2 |        2 |       0 |
| 2026-01-07 | Wed  |      3 |        2 |       0 |
+------------+------+--------+----------+---------+
```

SQLite 3.55 (the CLI includes `generate_series`):

```sql
SELECT date('2026-01-01', '+' || value || ' days') AS day,
       strftime('%w', '2026-01-01', '+' || value || ' days') AS dow_0_sunday
FROM generate_series(0, 6);
```

```text
╭────────────┬──────────────╮
│    day     │ dow_0_sunday │
╞════════════╪══════════════╡
│ 2026-01-01 │ 4            │
│ 2026-01-02 │ 5            │
│ 2026-01-03 │ 6            │
│ 2026-01-04 │ 0            │
│ 2026-01-05 │ 1            │
│ 2026-01-06 │ 2            │
│ 2026-01-07 │ 3            │
╰────────────┴──────────────╯
```

### R2. Fill missing dates with zeros

**Problem:** daily revenue for a period, including days without orders.

```sql
SELECT d::date AS day, coalesce(r.revenue, 0) AS revenue
FROM generate_series(date '2026-01-01', date '2026-01-10', interval '1 day') AS d
LEFT JOIN (
    SELECT o.ordered_at::date AS day, sum(oi.quantity * oi.unit_price) AS revenue
    FROM orders o JOIN order_items oi USING (order_id)
    WHERE o.status <> 'cancelled'
    GROUP BY 1
) r ON r.day = d::date
ORDER BY day;
```

```text
    day     | revenue
------------+---------
 2026-01-01 |       0
 2026-01-02 |       0
 2026-01-03 |       0
 2026-01-04 |       0
 2026-01-05 | 1328.90
 2026-01-06 |       0
 2026-01-07 |       0
 2026-01-08 |       0
 2026-01-09 |       0
 2026-01-10 |       0
(10 rows)
```

Aggregate first and join the aggregate to the calendar: joining raw order lines to the calendar and then grouping
works too, but `coalesce` must then wrap the `sum`, and `count(*)` would count the NULL row as 1.

SQLite 3.55:

```sql
WITH cal AS (SELECT date('2026-01-01', '+' || value || ' days') AS day FROM generate_series(0, 9))
SELECT cal.day, coalesce(sum(oi.quantity * oi.unit_price), 0) AS revenue
FROM cal
LEFT JOIN orders o ON date(o.ordered_at) = cal.day AND o.status <> 'cancelled'
LEFT JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY cal.day
ORDER BY cal.day;
```

```text
╭────────────┬─────────╮
│    day     │ revenue │
╞════════════╪═════════╡
│ 2026-01-01 │       0 │
│ 2026-01-02 │       0 │
│ 2026-01-03 │       0 │
│ 2026-01-04 │       0 │
│ 2026-01-05 │  1328.9 │
│ 2026-01-06 │       0 │
│ 2026-01-07 │       0 │
│ 2026-01-08 │       0 │
│ 2026-01-09 │       0 │
│ 2026-01-10 │       0 │
╰────────────┴─────────╯
```

### R3. Business days between two dates

**Problem:** how many working days (Monday to Friday, excluding holidays) did each order take to ship?

```sql
CREATE TABLE holidays (day date PRIMARY KEY, name text);
INSERT INTO holidays VALUES ('2026-01-06', 'Epiphany'), ('2026-04-06', 'Easter Monday');

SELECT o.order_id, o.ordered_at::date AS ordered, o.shipped_at::date AS shipped,
       (SELECT count(*)
        FROM generate_series(o.ordered_at::date + 1, o.shipped_at::date, interval '1 day') AS d
        WHERE extract(isodow FROM d) < 6
          AND d::date NOT IN (SELECT day FROM holidays)) AS business_days
FROM orders o
WHERE o.shipped_at IS NOT NULL
ORDER BY o.order_id
LIMIT 6;
```

```text
CREATE TABLE
INSERT 0 2
 order_id |  ordered   |  shipped   | business_days
----------+------------+------------+---------------
        1 | 2026-01-05 | 2026-01-06 |             0
        2 | 2026-01-17 | 2026-01-19 |             1
        3 | 2026-02-02 | 2026-02-03 |             1
        5 | 2026-03-01 | 2026-03-02 |             1
        6 | 2026-03-22 | 2026-03-24 |             2
        7 | 2026-04-10 | 2026-04-11 |             0
(6 rows)
```

The series starts the day after ordering, so "ordered Monday, shipped Tuesday" is 1 business day. Order 1 was
ordered on Monday January 5 and shipped on the 6th, a holiday, so it counts 0. Generating a series per row is fine
for reports; for large tables join a calendar table with a precomputed `is_business_day` flag and a running
business-day number, so the difference becomes a subtraction of two lookups.

### R4. Age in completed years

**Problem:** tenure of each employee in whole years as of 2026-12-01.

```sql
SELECT name, hired_on,
       age(date '2026-12-01', hired_on)                    AS age_interval,
       extract(year FROM age(date '2026-12-01', hired_on))::int AS years
FROM employees
ORDER BY hired_on
LIMIT 5;
```

```text
    name     |  hired_on  |      age_interval       | years
-------------+------------+-------------------------+-------
 Sofia Conti | 2018-03-01 | 8 years 9 mons          |     8
 Marco Greco | 2019-06-15 | 7 years 5 mons 16 days  |     7
 Laura Ferri | 2019-09-01 | 7 years 3 mons          |     7
 Paolo Ricci | 2020-01-20 | 6 years 10 mons 12 days |     6
 Elena Bruno | 2020-11-30 | 6 years 1 day           |     6
(5 rows)
```

Do not compute `(date2 - date1) / 365`: leap years make it wrong around anniversaries. `age()` counts calendar
years, months and days.

MySQL 8.4:

```sql
SELECT name, hired_on, TIMESTAMPDIFF(YEAR, hired_on, '2026-12-01') AS years
FROM employees ORDER BY hired_on LIMIT 5;
```

```text
+-------------+------------+-------+
| name        | hired_on   | years |
+-------------+------------+-------+
| Sofia Conti | 2018-03-01 |     8 |
| Marco Greco | 2019-06-15 |     7 |
| Laura Ferri | 2019-09-01 |     7 |
| Paolo Ricci | 2020-01-20 |     6 |
| Elena Bruno | 2020-11-30 |     6 |
+-------------+------------+-------+
```

SQLite 3.55 (compare `YYYYMMDD` numbers; integer division drops the incomplete year):

```sql
SELECT name, hired_on,
       (CAST(strftime('%Y%m%d', '2026-12-01') AS INTEGER)
        - CAST(strftime('%Y%m%d', hired_on) AS INTEGER)) / 10000 AS years
FROM employees ORDER BY hired_on LIMIT 5;
```

```text
╭─────────────┬────────────┬───────╮
│    name     │  hired_on  │ years │
╞═════════════╪════════════╪═══════╡
│ Sofia Conti │ 2018-03-01 │     8 │
│ Marco Greco │ 2019-06-15 │     7 │
│ Laura Ferri │ 2019-09-01 │     7 │
│ Paolo Ricci │ 2020-01-20 │     6 │
│ Elena Bruno │ 2020-11-30 │     6 │
╰─────────────┴────────────┴───────╯
```

### R5. Time zone conversion

**Problem:** show order times in the customer's local time, and convert a local wall-clock time to an instant.

```sql
SELECT o.order_id, o.ordered_at,
       o.ordered_at AT TIME ZONE 'Europe/Rome'         AS rome_local,
       o.ordered_at AT TIME ZONE 'America/Los_Angeles' AS la_local
FROM orders o
WHERE o.order_id IN (1, 10);

-- local wall-clock time in Rome -> instant (timestamptz)
SELECT timestamp '2026-03-29 02:30' AT TIME ZONE 'Europe/Rome' AS nonexistent_local_time,
       timestamp '2026-07-01 09:00' AT TIME ZONE 'Europe/Rome' AS summer_9am;
```

```text
 order_id |       ordered_at       |     rome_local      |      la_local
----------+------------------------+---------------------+---------------------
        1 | 2026-01-05 10:12:00+00 | 2026-01-05 11:12:00 | 2026-01-05 02:12:00
       10 | 2026-06-01 07:55:00+00 | 2026-06-01 09:55:00 | 2026-06-01 00:55:00
(2 rows)

 nonexistent_local_time |       summer_9am
------------------------+------------------------
 2026-03-29 01:30:00+00 | 2026-07-01 07:00:00+00
(1 row)
```

`timestamptz AT TIME ZONE zone` gives the local `timestamp` (no zone) in that zone; `timestamp AT TIME ZONE zone`
does the reverse. Use region names (`Europe/Rome`), not fixed offsets, so daylight-saving time is handled: order
1 (January) is UTC+1 in Rome, order 10 (June) is UTC+2. 02:30 on 2026-03-29 does not exist in Rome (clocks jump
from 02:00 to 03:00); PostgreSQL silently resolves it, so validate user input if that matters.

MySQL 8.4 (needs the time zone tables loaded, as here; otherwise named zones return NULL):

```sql
SELECT order_id, ordered_at,
       CONVERT_TZ(ordered_at, 'UTC', 'Europe/Rome')         AS rome_local,
       CONVERT_TZ(ordered_at, 'UTC', 'America/Los_Angeles') AS la_local
FROM orders WHERE order_id IN (1, 10);
```

```text
+----------+---------------------+---------------------+---------------------+
| order_id | ordered_at          | rome_local          | la_local            |
+----------+---------------------+---------------------+---------------------+
|        1 | 2026-01-05 10:12:00 | 2026-01-05 11:12:00 | 2026-01-05 02:12:00 |
|       10 | 2026-06-01 07:55:00 | 2026-06-01 09:55:00 | 2026-06-01 00:55:00 |
+----------+---------------------+---------------------+---------------------+
```

SQLite only knows UTC and the machine's local time (`datetime(x, 'localtime')`); do named-zone conversions in the
application.

### R6. Find overlapping ranges

**Problem:** find pairs of room bookings that overlap.

```sql
CREATE TABLE bookings (booking_id int PRIMARY KEY, room text, starts_at timestamptz, ends_at timestamptz);
INSERT INTO bookings VALUES
 (1, 'A', '2026-06-01 09:00+00', '2026-06-01 10:00+00'),
 (2, 'A', '2026-06-01 09:30+00', '2026-06-01 11:00+00'),
 (3, 'A', '2026-06-01 11:00+00', '2026-06-01 12:00+00'),
 (4, 'B', '2026-06-01 09:00+00', '2026-06-01 12:00+00'),
 (5, 'B', '2026-06-01 10:00+00', '2026-06-01 10:30+00');

SELECT a.room, a.booking_id AS a, b.booking_id AS b,
       greatest(a.starts_at, b.starts_at)::time AS overlap_from,
       least(a.ends_at, b.ends_at)::time        AS overlap_to
FROM bookings a
JOIN bookings b ON b.room = a.room
               AND a.booking_id < b.booking_id
               AND a.starts_at < b.ends_at
               AND b.starts_at < a.ends_at
ORDER BY a.room, a.booking_id;
```

```text
CREATE TABLE
INSERT 0 5
 room | a | b | overlap_from | overlap_to
------+---+---+--------------+------------
 A    | 1 | 2 | 09:30:00     | 10:00:00
 B    | 4 | 5 | 10:00:00     | 10:30:00
(2 rows)
```

Two half-open intervals `[s1, e1)` and `[s2, e2)` overlap exactly when `s1 < e2 AND s2 < e1`; this one condition
covers containment and partial overlap. Bookings 2 and 3 touch at 11:00 but do not overlap. In PostgreSQL the same
test is `tstzrange(a.starts_at, a.ends_at) && tstzrange(b.starts_at, b.ends_at)`, which a GiST index can serve,
and an exclusion constraint can forbid overlaps altogether (E54). The SQL standard `OVERLAPS` predicate
(`(s1, e1) OVERLAPS (s2, e2)`) also works in PostgreSQL. The comparison form is portable to every engine.

### R7. Month ends and week buckets

**Problem:** group by ISO week, compute the last day of the month, and add months without surprises.

```sql
SELECT date_trunc('week', ordered_at)::date AS week_monday, count(*) AS orders
FROM orders
WHERE ordered_at < '2026-03-01'
GROUP BY 1 ORDER BY 1;

SELECT (date_trunc('month', date '2026-02-14') + interval '1 month - 1 day')::date AS last_of_feb,
       date '2026-01-31' + interval '1 month'  AS jan31_plus_1_month,
       date '2026-01-31' + interval '2 months' AS jan31_plus_2_months,
       date '2026-01-31' + interval '1 month' + interval '1 month' AS jan31_plus_1_plus_1;
```

```text
 week_monday | orders
-------------+--------
 2026-01-05  |      1
 2026-01-12  |      1
 2026-02-02  |      1
 2026-02-09  |      1
(4 rows)

 last_of_feb | jan31_plus_1_month  | jan31_plus_2_months | jan31_plus_1_plus_1
-------------+---------------------+---------------------+---------------------
 2026-02-28  | 2026-02-28 00:00:00 | 2026-03-31 00:00:00 | 2026-03-28 00:00:00
(1 row)
```

`date_trunc('week', ...)` truncates to Monday (ISO). Adding a month to January 31 clamps to the end of February;
adding one more month to that result gives March 28, while adding two months at once gives March 31, so month
arithmetic is not associative. To step from month end to month end, start from the first of the month and subtract a day. MySQL has
`LAST_DAY(d)` and `YEARWEEK(d, 3)`; SQLite has `date(d, 'start of month', '+1 month', '-1 day')`.

## 13. Duplicates, upserts and comparing data (R8-R14)

### R8. Deduplicate, keeping the newest row

**Problem:** a staging table without a primary key contains several versions of each SKU, some rows exactly
duplicated. Keep only the newest row per SKU.

```sql
CREATE TABLE price_feed (sku text, price numeric(10,2), received_at timestamptz);
INSERT INTO price_feed VALUES
 ('ACC-001', 29.90, '2026-11-01 08:00+00'), ('ACC-001', 27.90, '2026-11-15 08:00+00'),
 ('ACC-001', 27.90, '2026-11-15 08:00+00'), ('ACC-002', 89.00, '2026-11-01 08:00+00'),
 ('ACC-002', 89.00, '2026-11-01 08:00+00'), ('ACC-003', 45.50, '2026-11-20 08:00+00');

DELETE FROM price_feed
WHERE ctid NOT IN (SELECT DISTINCT ON (sku) ctid
                   FROM price_feed
                   ORDER BY sku, received_at DESC);

SELECT * FROM price_feed ORDER BY sku;
```

```text
CREATE TABLE
INSERT 0 6
DELETE 3
   sku   | price |      received_at
---------+-------+------------------------
 ACC-001 | 27.90 | 2026-11-15 08:00:00+00
 ACC-002 | 89.00 | 2026-11-01 08:00:00+00
 ACC-003 | 45.50 | 2026-11-20 08:00:00+00
(3 rows)
```

Without a key, exact duplicates can only be told apart by their physical address, `ctid` in PostgreSQL (`rowid`
in SQLite). `ctid` changes when a row is updated, so use it only inside a single statement like this one. When the
table is large, it is often faster to build a clean copy and swap:
`CREATE TABLE clean AS SELECT DISTINCT ON (sku) * FROM price_feed ORDER BY sku, received_at DESC`.

SQLite 3.55 (same idea with `rowid` and a window function):

```sql
CREATE TABLE price_feed (sku TEXT, price REAL, received_at TEXT);
INSERT INTO price_feed VALUES
 ('ACC-001', 29.90, '2026-11-01 08:00'), ('ACC-001', 27.90, '2026-11-15 08:00'),
 ('ACC-001', 27.90, '2026-11-15 08:00'), ('ACC-002', 89.00, '2026-11-01 08:00'),
 ('ACC-002', 89.00, '2026-11-01 08:00'), ('ACC-003', 45.50, '2026-11-20 08:00');
DELETE FROM price_feed
WHERE rowid IN (SELECT rowid FROM (
    SELECT rowid, row_number() OVER (PARTITION BY sku ORDER BY received_at DESC) AS rn FROM price_feed)
  WHERE rn > 1);
SELECT * FROM price_feed ORDER BY sku;
```

```text
╭─────────┬───────┬──────────────────╮
│   sku   │ price │   received_at    │
╞═════════╪═══════╪══════════════════╡
│ ACC-001 │  27.9 │ 2026-11-15 08:00 │
│ ACC-002 │  89.0 │ 2026-11-01 08:00 │
│ ACC-003 │  45.5 │ 2026-11-20 08:00 │
╰─────────┴───────┴──────────────────╯
```

MySQL tables without a primary key have no usable row address: add an `AUTO_INCREMENT` column first, or copy the
distinct rows into a new table.

### R9. Latest row per group

**Problem:** the most recent order of each customer (full row). E26 compares the techniques; here are the
two to remember.

```sql
SELECT DISTINCT ON (customer_id) customer_id, order_id, ordered_at::date
FROM orders
ORDER BY customer_id, ordered_at DESC, order_id DESC
LIMIT 4;
```

```text
 customer_id | order_id | ordered_at
-------------+----------+------------
           1 |       18 | 2026-11-20
           2 |       15 | 2026-09-09
           3 |       12 | 2026-07-07
           4 |       11 | 2026-06-18
(4 rows)
```

MySQL 8.4 / MariaDB / SQLite (window function in a derived table):

```sql
SELECT customer_id, order_id, DATE(ordered_at) AS day
FROM (SELECT o.*, ROW_NUMBER() OVER (PARTITION BY customer_id
                                     ORDER BY ordered_at DESC, order_id DESC) AS rn
      FROM orders o) t
WHERE rn = 1
ORDER BY customer_id
LIMIT 4;
```

```text
+-------------+----------+------------+
| customer_id | order_id | day        |
+-------------+----------+------------+
|           1 |       18 | 2026-11-20 |
|           2 |       15 | 2026-09-09 |
|           3 |       12 | 2026-07-07 |
|           4 |       11 | 2026-06-18 |
+-------------+----------+------------+
```

Avoid the MySQL-5-era trick `GROUP BY customer_id` with non-aggregated columns: it returns values from arbitrary
rows and is rejected under `ONLY_FULL_GROUP_BY`.

### R10. Upsert (insert or update)

**Problem:** record a stock count; insert the SKU if new, otherwise overwrite the count and keep the history of
the update time.

```sql
CREATE TABLE stock_counts (sku text PRIMARY KEY, counted int NOT NULL, updated_at timestamptz NOT NULL);
INSERT INTO stock_counts VALUES ('ACC-001', 150, '2026-12-01 08:00+00');

INSERT INTO stock_counts AS s (sku, counted, updated_at)
VALUES ('ACC-001', 148, '2026-12-02 08:00+00'),
       ('ACC-002',  60, '2026-12-02 08:00+00')
ON CONFLICT (sku) DO UPDATE
    SET counted = EXCLUDED.counted, updated_at = EXCLUDED.updated_at
    WHERE s.counted IS DISTINCT FROM EXCLUDED.counted
RETURNING sku, counted, (xmax = 0) AS inserted;
```

```text
CREATE TABLE
INSERT 0 1
   sku   | counted | inserted
---------+---------+----------
 ACC-001 |     148 | f
 ACC-002 |      60 | t
(2 rows)

INSERT 0 2
```

`EXCLUDED` is the row that was proposed for insertion. The `WHERE` skips updates that would change nothing. The
`xmax = 0` trick tells inserted from updated rows (it relies on an implementation detail; PostgreSQL 18+ can
instead return `old.sku IS NULL`). `ON CONFLICT` needs a unique index or constraint matching the conflict target.
A batch must not contain the same key twice (`ON CONFLICT DO UPDATE command cannot affect row a second time`).

MySQL 8.4 (the row alias replaces the deprecated `VALUES()` function):

```sql
CREATE TABLE stock_counts (sku VARCHAR(20) PRIMARY KEY, counted INT NOT NULL, updated_at DATETIME NOT NULL);
INSERT INTO stock_counts VALUES ('ACC-001', 150, '2026-12-01 08:00');
INSERT INTO stock_counts (sku, counted, updated_at)
VALUES ('ACC-001', 148, '2026-12-02 08:00'), ('ACC-002', 60, '2026-12-02 08:00') AS new
ON DUPLICATE KEY UPDATE counted = new.counted, updated_at = new.updated_at;
SELECT * FROM stock_counts;
```

```text
+---------+---------+---------------------+
| sku     | counted | updated_at          |
+---------+---------+---------------------+
| ACC-001 |     148 | 2026-12-02 08:00:00 |
| ACC-002 |      60 | 2026-12-02 08:00:00 |
+---------+---------+---------------------+
```

MySQL's affected-row count is 1 per inserted row and 2 per updated row (3 here), which is how clients tell them apart. `ON DUPLICATE KEY` fires on **any** unique
key, not a chosen one, which surprises people with several unique columns. MariaDB 11.4 does not support the row
alias; it uses `VALUES(counted)`. SQLite uses the PostgreSQL syntax:

```sql
CREATE TABLE stock_counts (sku TEXT PRIMARY KEY, counted INT NOT NULL, updated_at TEXT NOT NULL);
INSERT INTO stock_counts VALUES ('ACC-001', 150, '2026-12-01 08:00');
INSERT INTO stock_counts (sku, counted, updated_at)
VALUES ('ACC-001', 148, '2026-12-02 08:00'), ('ACC-002', 60, '2026-12-02 08:00')
ON CONFLICT (sku) DO UPDATE SET counted = excluded.counted, updated_at = excluded.updated_at
RETURNING *;
```

```text
╭─────────┬─────────┬──────────────────╮
│   sku   │ counted │    updated_at    │
╞═════════╪═════════╪══════════════════╡
│ ACC-001 │     148 │ 2026-12-02 08:00 │
│ ACC-002 │      60 │ 2026-12-02 08:00 │
╰─────────┴─────────┴──────────────────╯
```

### R11. Compare two tables (EXCEPT both ways)

**Problem:** a copy of `products` was edited; find rows that differ, are missing, or are new.

```sql
CREATE TABLE products_copy AS SELECT product_id, sku, name, price, stock FROM products;
UPDATE products_copy SET price = 31.90 WHERE sku = 'ACC-001';
DELETE FROM products_copy WHERE sku = 'BOK-003';
INSERT INTO products_copy VALUES (99, 'ACC-099', 'Mouse Pad', 9.90, 10);

(SELECT 'only in products' AS side, product_id, sku, name, price, stock FROM products
 EXCEPT
 SELECT 'only in products', product_id, sku, name, price, stock FROM products_copy)
UNION ALL
(SELECT 'only in copy', product_id, sku, name, price, stock FROM products_copy
 EXCEPT
 SELECT 'only in copy', product_id, sku, name, price, stock FROM products)
ORDER BY sku, side;
```

```text
SELECT 15
UPDATE 1
DELETE 1
INSERT 0 1
       side       | product_id |   sku   |        name        | price | stock
------------------+------------+---------+--------------------+-------+-------
 only in copy     |          4 | ACC-001 | Wireless Mouse     | 31.90 |   150
 only in products |          4 | ACC-001 | Wireless Mouse     | 29.90 |   150
 only in copy     |         99 | ACC-099 | Mouse Pad          |  9.90 |    10
 only in products |         15 | BOK-003 | Il Nome della Rosa | 14.50 |    20
(4 rows)
```

A changed row shows up on both sides (ACC-001); a missing row on one side only. `EXCEPT` compares whole rows and
treats NULLs as equal, which a join on every column would not (`NULL = NULL` is not TRUE). It also removes
duplicates; use `EXCEPT ALL` to compare multisets. For a column-by-column diff, `FULL JOIN` on the key and
compare with `IS DISTINCT FROM`:

```sql
SELECT coalesce(p.sku, c.sku) AS sku,
       CASE WHEN p.product_id IS NULL THEN 'added'
            WHEN c.product_id IS NULL THEN 'deleted'
            ELSE 'changed' END AS change,
       p.price AS old_price, c.price AS new_price
FROM products p
FULL JOIN products_copy c ON c.product_id = p.product_id
WHERE (p.sku, p.name, p.price, p.stock) IS DISTINCT FROM (c.sku, c.name, c.price, c.stock)
ORDER BY sku;
```

```text
   sku   | change  | old_price | new_price
---------+---------+-----------+-----------
 ACC-001 | changed |     29.90 |     31.90
 ACC-099 | added   |    (null) |      9.90
 BOK-003 | deleted |     14.50 |    (null)
(3 rows)
```

MySQL supports `EXCEPT` since 8.0.31 and MariaDB since 10.3, but MySQL has no `FULL JOIN` (emulate with a
`LEFT JOIN ... UNION ALL` of the right anti-join) and spells `IS DISTINCT FROM` as `NOT (a <=> b)`.

### R12. Copy a table's structure (and optionally data)

**Problem:** create an empty table shaped like `orders`, with or without constraints and indexes.

```sql
CREATE TABLE orders_shape    (LIKE orders);
CREATE TABLE orders_full_def (LIKE orders INCLUDING ALL);
CREATE TABLE orders_2026q1 AS
    SELECT * FROM orders WHERE ordered_at < '2026-04-01' WITH DATA;

SELECT c.relname, count(i.indexrelid) AS indexes,
       (SELECT count(*) FROM pg_constraint k WHERE k.conrelid = c.oid) AS constraints
FROM pg_class c LEFT JOIN pg_index i ON i.indrelid = c.oid
WHERE c.relname IN ('orders', 'orders_shape', 'orders_full_def', 'orders_2026q1')
GROUP BY c.oid, c.relname ORDER BY c.relname;
```

```text
CREATE TABLE
CREATE TABLE
SELECT 6
     relname     | indexes | constraints
-----------------+---------+-------------
 orders          |       2 |           8
 orders_2026q1   |       0 |           0
 orders_full_def |       2 |           7
 orders_shape    |       0 |           4
(4 rows)
```

`LIKE` alone copies columns and `NOT NULL` (since PostgreSQL 18, `NOT NULL` constraints are rows in
`pg_constraint`, which is why `orders_shape` shows 4 constraints); `INCLUDING ALL` adds defaults, identity, checks, indexes (and therefore
primary keys), comments and storage settings, but never foreign keys. `CREATE TABLE ... AS` copies only column
names and types. MySQL: `CREATE TABLE t2 LIKE t1` copies indexes too (no foreign keys); SQLite has no `LIKE`, so
read the DDL from `sqlite_schema.sql` or use `CREATE TABLE t2 AS SELECT * FROM t1 WHERE 0` (columns only).

### R13. Conditional unique constraint

**Problem:** each customer may have many addresses but only **one default** address.

```sql
CREATE TABLE addresses (
    address_id  int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id int NOT NULL REFERENCES customers,
    line        text NOT NULL,
    is_default  boolean NOT NULL DEFAULT false
);
CREATE UNIQUE INDEX one_default_address ON addresses (customer_id) WHERE is_default;

INSERT INTO addresses (customer_id, line, is_default) VALUES
 (1, '1 Rue de Rivoli', true), (1, '5 Quai Voltaire', false), (1, '9 Rue du Bac', false);
INSERT INTO addresses (customer_id, line, is_default) VALUES (1, '12 Rue Cler', true);
```

```text
CREATE TABLE
CREATE INDEX
INSERT 0 3
ERROR:  duplicate key value violates unique constraint "one_default_address"
DETAIL:  Key (customer_id)=(1) already exists.
```

A partial unique index enforces uniqueness only among rows matching its `WHERE`. To switch the default, clear the
old one first and then set the new one, in one transaction. A single
`UPDATE ... SET is_default = (address_id = 2)` may fail, because PostgreSQL checks a unique index row by row as
rows are updated (only a `DEFERRABLE` unique constraint is checked at the end, and a partial index cannot be a
constraint). SQLite supports
partial indexes too. MySQL has none; the trick is a generated column that is NULL when not default (unique
indexes allow many NULLs):

MySQL 8.4:

```sql
CREATE TABLE addresses (
    address_id  INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT NOT NULL,
    line        VARCHAR(200) NOT NULL,
    is_default  BOOLEAN NOT NULL DEFAULT FALSE,
    default_key INT AS (IF(is_default, customer_id, NULL)) VIRTUAL,
    UNIQUE KEY one_default_address (default_key)
);
INSERT INTO addresses (customer_id, line, is_default) VALUES
 (1, '1 Rue de Rivoli', TRUE), (1, '5 Quai Voltaire', FALSE), (1, '9 Rue du Bac', FALSE);
INSERT INTO addresses (customer_id, line, is_default) VALUES (1, '12 Rue Cler', TRUE);
```

```text
ERROR 1062 (23000) at line 11: Duplicate entry '1' for key 'addresses.one_default_address'
```

### R14. Get or create, returning the id

**Problem:** return the id of a tag, inserting it if it does not exist, in one round trip and safely under
concurrency.

```sql
CREATE TABLE tags (tag_id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text UNIQUE NOT NULL);
INSERT INTO tags (name) VALUES ('gift');

WITH ins AS (
    INSERT INTO tags (name) VALUES ('gift')
    ON CONFLICT (name) DO NOTHING
    RETURNING tag_id
)
SELECT tag_id FROM ins
UNION ALL
SELECT tag_id FROM tags WHERE name = 'gift'
LIMIT 1;
```

```text
CREATE TABLE
INSERT 0 1
 tag_id
--------
      1
(1 row)
```

`ON CONFLICT DO NOTHING` returns no row when the tag exists, so the `UNION ALL` falls back to a lookup. Under
heavy concurrency the fallback `SELECT` can, in a rare race, miss a row inserted by a transaction that has not
committed yet; the bullet-proof variant is `ON CONFLICT (name) DO UPDATE SET name = EXCLUDED.name RETURNING tag_id`,
which always returns the id at the price of writing a new row version. The plain
`INSERT ... SELECT ... WHERE NOT EXISTS (...)` is **not** safe under concurrency: two sessions can both see "not
exists" and one then fails on the unique constraint. MySQL: `INSERT IGNORE` or
`ON DUPLICATE KEY UPDATE tag_id = LAST_INSERT_ID(tag_id)`, then `SELECT LAST_INSERT_ID()`.

## 14. Analytics recipes (R15-R23)

### R15. Percent of total and percent within group

```sql
SELECT department, name, salary,
       round(100 * salary / sum(salary) OVER (), 1)                          AS pct_of_payroll,
       round(100 * salary / sum(salary) OVER (PARTITION BY department), 1) AS pct_of_department
FROM employees
WHERE department IN ('Sales', 'Support')
ORDER BY department, salary DESC;
```

```text
 department |      name      |  salary   | pct_of_payroll | pct_of_department
------------+----------------+-----------+----------------+-------------------
 Sales      | Laura Ferri    | 105000.00 |           25.7 |              44.9
 Sales      | Anna Marino    |  68000.00 |           16.7 |              29.1
 Sales      | Matteo Galli   |  61000.00 |           15.0 |              26.1
 Support    | Elena Bruno    |  70000.00 |           17.2 |              40.2
 Support    | Davide Moretti |  52000.00 |           12.7 |              29.9
 Support    | Sara Lombardi  |  52000.00 |           12.7 |              29.9
(6 rows)
```

`sum(...) OVER ()` is the total over the whole result (after `WHERE`), `OVER (PARTITION BY ...)` the group total.
With integer columns write `100.0 * x / total`, or the division truncates. MySQL and SQLite support the same
window syntax.

### R16. Histogram buckets

**Problem:** distribution of order totals in equal-width buckets of 500.

```sql
WITH t AS (
    SELECT order_id, sum(quantity * unit_price) AS total FROM order_items GROUP BY order_id
)
SELECT width_bucket(total, 0, 2500, 5) AS bucket,
       (width_bucket(total, 0, 2500, 5) - 1) * 500 AS from_amount,
       width_bucket(total, 0, 2500, 5) * 500       AS to_amount,
       count(*) AS orders,
       repeat('#', count(*)::int) AS bar
FROM t
GROUP BY bucket
ORDER BY bucket;
```

```text
 bucket | from_amount | to_amount | orders |     bar
--------+-------------+-----------+--------+-------------
      1 |           0 |       500 |     11 | ###########
      2 |         500 |      1000 |      2 | ##
      3 |        1000 |      1500 |      2 | ##
      4 |        1500 |      2000 |      1 | #
      5 |        2000 |      2500 |      2 | ##
(5 rows)
```

`width_bucket(x, low, high, n)` returns 1..n for values in `[low, high)`, 0 below and n+1 above. Empty buckets
are missing; right-join a `generate_series(1, 5)` to show them. Portable form: `floor(total / 500)`.

MySQL 8.4:

```sql
WITH t AS (SELECT order_id, SUM(quantity * unit_price) AS total FROM order_items GROUP BY order_id)
SELECT FLOOR(total / 500) * 500 AS from_amount, COUNT(*) AS orders, REPEAT('#', COUNT(*)) AS bar
FROM t GROUP BY from_amount ORDER BY from_amount;
```

```text
+-------------+--------+-------------+
| from_amount | orders | bar         |
+-------------+--------+-------------+
|           0 |     11 | ########### |
|         500 |      2 | ##          |
|        1000 |      2 | ##          |
|        1500 |      1 | #           |
|        2000 |      2 | ##          |
+-------------+--------+-------------+
```

### R17. Running distinct count

**Problem:** cumulative number of distinct customers who have ordered, month by month.
`count(DISTINCT ...) OVER (ORDER BY ...)` is not supported by PostgreSQL, MySQL or SQLite.

```sql
WITH firsts AS (
    SELECT customer_id, date_trunc('month', min(ordered_at))::date AS first_month
    FROM orders GROUP BY customer_id
), months AS (
    SELECT DISTINCT date_trunc('month', ordered_at)::date AS month FROM orders
)
SELECT m.month,
       count(f.customer_id) AS new_customers,
       sum(count(f.customer_id)) OVER (ORDER BY m.month) AS cumulative_customers
FROM months m
LEFT JOIN firsts f ON f.first_month = m.month
GROUP BY m.month
ORDER BY m.month;
```

```text
   month    | new_customers | cumulative_customers
------------+---------------+----------------------
 2026-01-01 |             2 |                    2
 2026-02-01 |             1 |                    3
 2026-03-01 |             2 |                    5
 2026-04-01 |             1 |                    6
 2026-05-01 |             1 |                    7
 2026-06-01 |             0 |                    7
 2026-07-01 |             0 |                    7
 2026-08-01 |             1 |                    8
 2026-09-01 |             0 |                    8
 2026-10-01 |             0 |                    8
 2026-11-01 |             0 |                    8
(11 rows)
```

The trick: a customer enters the distinct set only once, in the month of their first order. So count first
appearances and take a running sum of those. The same idea gives "distinct products sold so far" or "cumulative
unique visitors".

### R18. Time-based moving average

**Problem:** for every order, the average order total over the preceding 60 days (including the current day),
regardless of how many orders fell in that window.

```sql
WITH t AS (
    SELECT o.order_id, o.ordered_at, sum(oi.quantity * oi.unit_price) AS total
    FROM orders o JOIN order_items oi USING (order_id)
    WHERE o.status <> 'cancelled'
    GROUP BY o.order_id
)
SELECT order_id, ordered_at::date AS day, total,
       count(*)              OVER w AS orders_in_window,
       round(avg(total) OVER w, 2) AS avg_60d
FROM t
WINDOW w AS (ORDER BY ordered_at RANGE BETWEEN interval '60 days' PRECEDING AND CURRENT ROW)
ORDER BY ordered_at
LIMIT 8;
```

```text
 order_id |    day     |  total  | orders_in_window | avg_60d
----------+------------+---------+------------------+---------
        1 | 2026-01-05 | 1328.90 |                1 | 1328.90
        2 | 2026-01-17 |  134.97 |                2 |  731.94
        3 | 2026-02-02 |  180.00 |                3 |  547.96
        5 | 2026-03-01 |  292.50 |                4 |  484.09
        6 | 2026-03-22 |  517.00 |                3 |  329.83
        7 | 2026-04-10 | 1547.80 |                3 |  785.77
        8 | 2026-04-28 |  115.00 |                4 |  618.08
        9 | 2026-05-15 |   79.00 |                4 |  564.70
(8 rows)
```

`RANGE` with an offset works on the value of the single `ORDER BY` key (numeric, date or timestamp), while `ROWS`
counts rows (E35). MySQL 8.4 supports `RANGE BETWEEN INTERVAL 60 DAY PRECEDING AND CURRENT ROW`; MariaDB 11.4 does not support
interval offsets in `RANGE` frames (order by `TO_DAYS(ordered_at)` and use `RANGE BETWEEN 60 PRECEDING`); SQLite supports
numeric `RANGE` offsets only, so order by `julianday(ordered_at)` and use `RANGE BETWEEN 60 PRECEDING AND CURRENT ROW`.

### R19. First and last value per group

**Problem:** for each customer, the first and the last product they ever bought, on every order line.

```sql
SELECT o.customer_id, o.order_id, p.name,
       first_value(p.name) OVER w AS first_product,
       last_value(p.name)  OVER w AS last_product_wrong,
       last_value(p.name)  OVER (w ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS last_product
FROM orders o
JOIN order_items oi USING (order_id)
JOIN products p USING (product_id)
WHERE o.customer_id = 2
WINDOW w AS (PARTITION BY o.customer_id ORDER BY o.ordered_at, p.name)
ORDER BY o.ordered_at, p.name;
```

```text
 customer_id | order_id |            name             |   first_product    |     last_product_wrong      | last_product
-------------+----------+-----------------------------+--------------------+-----------------------------+--------------
           2 |        2 | Database Internals          | Database Internals | Database Internals          | USB-C Hub
           2 |        2 | Learning SQL                | Database Internals | Learning SQL                | USB-C Hub
           2 |        7 | Noise-Cancelling Headphones | Database Internals | Noise-Cancelling Headphones | USB-C Hub
           2 |        7 | UltraBook 14                | Database Internals | UltraBook 14                | USB-C Hub
           2 |        7 | Wireless Mouse              | Database Internals | Wireless Mouse              | USB-C Hub
           2 |       15 | USB-C Hub                   | Database Internals | USB-C Hub                   | USB-C Hub
(6 rows)
```

`last_value` with the default frame (which ends at the current row) just returns the current row: the classic
window-function bug. Extend the frame to `UNBOUNDED FOLLOWING`, or use `first_value(...)` with the reverse sort
order. For one row per group, aggregates are simpler: in PostgreSQL
`(array_agg(name ORDER BY ordered_at DESC))[1]`, or the SQL:2016 style `min_by`/`max_by` that some engines have.

### R20. Safe division

**Problem:** compute a ratio where the denominator can be zero.

```sql
SELECT name, stock, price,
       price / NULLIF(stock, 0)                 AS price_per_unit_in_stock,
       coalesce(round(100.0 / NULLIF(stock, 0), 2), 0) AS pct_one_unit
FROM products
WHERE sku IN ('LAP-002', 'LAP-003');

SELECT 1 / 0;
```

```text
      name      | stock |  price  | price_per_unit_in_stock | pct_one_unit
----------------+-------+---------+-------------------------+--------------
 ProBook 16     |     5 | 2199.00 |    439.8000000000000000 |        20.00
 StudentBook 13 |     0 |  649.00 |                  (null) |            0
(2 rows)

ERROR:  division by zero
```

`NULLIF(x, 0)` returns NULL when `x` is 0, and anything divided by NULL is NULL, so the error turns into a
missing value; `coalesce` replaces it if a default makes sense. PostgreSQL raises an error on division by zero;
MySQL returns NULL (with a warning, or an error in strict mode for `INSERT`/`UPDATE`); SQLite returns NULL.
Also beware of integer division: in PostgreSQL and SQLite `1 / 2` is 0; write `1.0 / 2`.

### R21. Pivot and unpivot (transpose)

**Problem:** turn rows into columns (revenue per category per quarter) and columns back into rows.

Pivot with conditional aggregation:

```sql
SELECT k.name AS category,
       sum(oi.quantity * oi.unit_price) FILTER (WHERE extract(quarter FROM o.ordered_at) = 1) AS q1,
       sum(oi.quantity * oi.unit_price) FILTER (WHERE extract(quarter FROM o.ordered_at) = 2) AS q2,
       sum(oi.quantity * oi.unit_price) FILTER (WHERE extract(quarter FROM o.ordered_at) = 3) AS q3,
       sum(oi.quantity * oi.unit_price) FILTER (WHERE extract(quarter FROM o.ordered_at) = 4) AS q4
FROM order_items oi
JOIN orders o     ON o.order_id = oi.order_id AND o.status <> 'cancelled'
JOIN products p   ON p.product_id = oi.product_id
JOIN categories k ON k.category_id = p.category_id
GROUP BY k.name
ORDER BY k.name;
```

```text
  category   |   q1    |   q2    |   q3   |   q4
-------------+---------+---------+--------+---------
 Accessories |  209.90 |  148.80 |  45.50 |   89.00
 Audio       |  249.00 |  318.00 | (null) |  407.00
 Books       |  178.47 |   39.99 | 149.97 |  (null)
 Home        |  (null) |   70.00 | (null) |  (null)
 Kitchen     |  517.00 |   45.00 | 444.00 |  (null)
 Laptops     | 1299.00 | 3448.00 | 649.00 | 1299.00
(6 rows)
```

`crosstab` from the `tablefunc` extension does the same from a (row, column, value) query; the output columns
still have to be declared:

```sql
CREATE EXTENSION IF NOT EXISTS tablefunc;
SELECT * FROM crosstab(
  $$SELECT department, extract(year FROM hired_on)::int / 5 * 5, count(*)::int
    FROM employees GROUP BY 1, 2 ORDER BY 1, 2$$,
  $$VALUES (2015), (2020), (2025)$$
) AS ct(department text, "2015-19" int, "2020-24" int, "2025-29" int);
```

```text
CREATE EXTENSION
 department  | 2015-19 | 2020-24 | 2025-29
-------------+---------+---------+---------
 Engineering |       1 |       4 |  (null)
 Management  |       1 |  (null) |  (null)
 Sales       |       1 |       2 |  (null)
 Support     |  (null) |       1 |       2
(4 rows)
```

Unpivot with `LATERAL (VALUES ...)`, one output row per column:

```sql
SELECT p.sku, kv.attribute, kv.value
FROM products p
CROSS JOIN LATERAL (VALUES ('price', p.price::text), ('stock', p.stock::text),
                           ('discontinued', p.discontinued::text)) AS kv(attribute, value)
WHERE p.sku = 'LAP-003';
```

```text
   sku   |  attribute   | value
---------+--------------+--------
 LAP-003 | price        | 649.00
 LAP-003 | stock        | 0
 LAP-003 | discontinued | true
(3 rows)
```

MySQL has no `FILTER` (use `SUM(CASE ...)` or `SUM(IF(...))`) and no `crosstab`; unpivot with `UNION ALL` or a
`LATERAL` join on a `VALUES` table (8.0.19+). SQL Server and Oracle have `PIVOT`/`UNPIVOT` operators:

```sql
-- SQL Server 2025 (not run)
SELECT category, [1] AS q1, [2] AS q2, [3] AS q3, [4] AS q4
FROM (SELECT category, DATEPART(quarter, ordered_at) AS q, amount FROM sales) AS s
PIVOT (SUM(amount) FOR q IN ([1], [2], [3], [4])) AS pv;
```

### R22. Random sample

**Problem:** pick 3 random products; sample about 1% of a big table quickly; make a sample reproducible.

```sql
SELECT setseed(0.42);
SELECT sku, name FROM products ORDER BY random() LIMIT 3;

SELECT count(*) AS sampled_rows FROM orders_big TABLESAMPLE SYSTEM (1) REPEATABLE (7);
SELECT count(*) AS sampled_rows FROM orders_big TABLESAMPLE BERNOULLI (1) REPEATABLE (7);
```

```text
 setseed
---------

(1 row)

   sku   |        name
---------+---------------------
 ACC-001 | Wireless Mouse
 ACC-002 | Mechanical Keyboard
 BOK-003 | Il Nome della Rosa
(3 rows)

 sampled_rows
--------------
         5160
(1 row)

 sampled_rows
--------------
         4974
(1 row)
```

`ORDER BY random() LIMIT n` is exact and uniform but sorts the whole table. `TABLESAMPLE SYSTEM (p)` picks whole
pages (fast, clustered), `BERNOULLI (p)` picks rows (slower, more uniform); both return roughly p% of the rows,
and `REPEATABLE (seed)` makes the sample repeatable. `setseed` makes `random()` deterministic for the session
(the selected rows depend on the PostgreSQL version). MySQL: `ORDER BY RAND() LIMIT 3`; SQLite:
`ORDER BY random() LIMIT 3`. Neither has `TABLESAMPLE`.

### R23. Keyset pagination

**Problem:** page through orders newest first, 5 per page, without `OFFSET` getting slower and slower.

```sql
-- page 1
SELECT order_id, ordered_at FROM orders_big
ORDER BY ordered_at DESC, order_id DESC
LIMIT 5;
```

```text
 order_id |       ordered_at
----------+------------------------
   500000 | 2026-06-27 13:33:20+00
   499999 | 2026-06-27 13:30:43+00
   499998 | 2026-06-27 13:28:06+00
   499997 | 2026-06-27 13:25:29+00
   499996 | 2026-06-27 13:22:52+00
(5 rows)
```

The client remembers the last row of the page (`ordered_at`, `order_id`) and asks for rows "after" it:

```sql
-- page 2: rows strictly after the last row of page 1
SELECT order_id, ordered_at FROM orders_big
WHERE (ordered_at, order_id) < ('2026-06-27 13:22:52+00', 499996)
ORDER BY ordered_at DESC, order_id DESC
LIMIT 5;
```

```text
 order_id |       ordered_at
----------+------------------------
   499995 | 2026-06-27 13:20:15+00
   499994 | 2026-06-27 13:17:38+00
   499993 | 2026-06-27 13:15:01+00
   499992 | 2026-06-27 13:12:24+00
   499991 | 2026-06-27 13:09:47+00
(5 rows)
```

Compare the work done for a deep page:

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF, BUFFERS OFF)
SELECT order_id, ordered_at FROM orders_big ORDER BY ordered_at DESC, order_id DESC
OFFSET 400000 LIMIT 5;

CREATE INDEX orders_big_keyset_idx ON orders_big (ordered_at DESC, order_id DESC);
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF, BUFFERS OFF)
SELECT order_id, ordered_at FROM orders_big
WHERE (ordered_at, order_id) < ('2024-06-30 17:09:17+00', 100001)
ORDER BY ordered_at DESC, order_id DESC LIMIT 5;
```

```text
                                                  QUERY PLAN
---------------------------------------------------------------------------------------------------------------
 Limit (actual rows=5.00 loops=1)
   ->  Incremental Sort (actual rows=400005.00 loops=1)
         Sort Key: ordered_at DESC, order_id DESC
         Presorted Key: ordered_at
         Full-sort Groups: 12501  Sort Method: quicksort  Average Memory: 26kB  Peak Memory: 26kB
         ->  Index Scan Backward using orders_big_ordered_at_idx on orders_big (actual rows=400006.00 loops=1)
               Index Searches: 1
(7 rows)

CREATE INDEX
                                                    QUERY PLAN
-------------------------------------------------------------------------------------------------------------------
 Limit (actual rows=5.00 loops=1)
   ->  Index Only Scan using orders_big_keyset_idx on orders_big (actual rows=5.00 loops=1)
         Index Cond: (ROW(ordered_at, order_id) < ROW('2024-06-30 17:09:17+00'::timestamp with time zone, 100001))
         Heap Fetches: 0
         Index Searches: 1
(5 rows)
```

`OFFSET 400000` must produce and throw away 400,000 rows; the keyset query starts directly at the right place in
the index and reads 5 entries. Keyset pagination also does not skip or repeat rows when new rows are inserted
between page requests. Requirements: a unique, deterministic sort (add the primary key as the last column) and an
index matching it. The row comparison `(a, b) < (x, y)` works in PostgreSQL, MySQL and SQLite; in MySQL it may
not use the index as well as the expanded form `a < x OR (a = x AND b < y)`. Its limit: no "jump to page 57".

## 15. Strings, JSON and full-text search (R24-R29)

### R24. Split a delimited string into rows

**Problem:** a column holds `'red, green ,blue'`; produce one trimmed value per row, keeping the position.

```sql
SELECT t.ord, trim(t.val) AS color
FROM string_to_table('red, green ,blue', ',') WITH ORDINALITY AS t(val, ord);

SELECT p.sku, k.key AS attribute
FROM products p, jsonb_object_keys(p.attributes) AS k(key)
WHERE p.sku = 'LAP-001';
```

```text
 ord | color
-----+-------
   1 | red
   2 | green
   3 | blue
(3 rows)

   sku   | attribute
---------+-----------
 LAP-001 | brand
 LAP-001 | color
 LAP-001 | ram_gb
(3 rows)
```

`string_to_table` (PostgreSQL 14+) and the older `unnest(string_to_array(s, ','))` split on a fixed delimiter;
`regexp_split_to_table(s, '\s*,\s*')` splits and trims in one go. `WITH ORDINALITY` adds the position. Storing
lists in strings is a design smell (first normal form); this recipe is for cleaning up imported data.

MySQL 8.4 has no split function; turn the string into a JSON array and use `JSON_TABLE`:

```sql
SELECT jt.ord, TRIM(jt.val) AS color
FROM JSON_TABLE(CONCAT('["', REPLACE('red, green ,blue', ',', '","'), '"]'),
                '$[*]' COLUMNS (ord FOR ORDINALITY, val VARCHAR(50) PATH '$')) AS jt;
```

```text
+------+-------+
| ord  | color |
+------+-------+
|    1 | red   |
|    2 | green |
|    3 | blue  |
+------+-------+
```

That breaks if the values contain quotes; the alternative is a numbers table with `SUBSTRING_INDEX`. SQLite, the
same JSON trick with `json_each`:

```sql
SELECT key + 1 AS ord, trim(value) AS color
FROM json_each('["' || replace('red, green ,blue', ',', '","') || '"]');
```

```text
╭─────┬───────╮
│ ord │ color │
╞═════╪═══════╡
│   1 │ red   │
│   2 │ green │
│   3 │ blue  │
╰─────┴───────╯
```

### R25. Rows to a delimited string

**Problem:** one row per order with its product names in a comma-separated list.

```sql
SELECT o.order_id, string_agg(p.name, ', ' ORDER BY p.name) AS products,
       string_agg(DISTINCT k.name, '/') AS categories
FROM orders o
JOIN order_items oi USING (order_id)
JOIN products p USING (product_id)
JOIN categories k USING (category_id)
WHERE o.order_id IN (1, 7)
GROUP BY o.order_id;
```

```text
 order_id |                         products                          |        categories
----------+-----------------------------------------------------------+---------------------------
        1 | UltraBook 14, Wireless Mouse                              | Accessories/Laptops
        7 | Noise-Cancelling Headphones, UltraBook 14, Wireless Mouse | Accessories/Audio/Laptops
(2 rows)
```

`string_agg(expr, sep ORDER BY ...)` is PostgreSQL's spelling; the SQL:2016 standard name is `LISTAGG`
(Oracle, Db2; SQL Server has `STRING_AGG ... WITHIN GROUP (ORDER BY ...)`). In PostgreSQL, `DISTINCT` and
`ORDER BY` inside an aggregate must use the same expression.

MySQL 8.4:

```sql
SELECT o.order_id, GROUP_CONCAT(p.name ORDER BY p.name SEPARATOR ', ') AS products
FROM orders o JOIN order_items oi USING (order_id) JOIN products p USING (product_id)
WHERE o.order_id IN (1, 7)
GROUP BY o.order_id;
```

```text
+----------+-----------------------------------------------------------+
| order_id | products                                                  |
+----------+-----------------------------------------------------------+
|        1 | UltraBook 14, Wireless Mouse                              |
|        7 | Noise-Cancelling Headphones, UltraBook 14, Wireless Mouse |
+----------+-----------------------------------------------------------+
```

`GROUP_CONCAT` silently truncates its result at `group_concat_max_len` bytes (default 1024): raise it for long
lists. SQLite has `group_concat(x, sep)` and, since 3.44, `string_agg(x, sep)` with `ORDER BY` inside the call.

### R26. Search in JSON

**Problem:** find products by JSON attributes: a given brand, wireless ones, more than 16 GB of RAM.

```sql
SELECT sku, attributes->>'brand' AS brand
FROM products
WHERE attributes @> '{"wireless": true}'
ORDER BY sku;

SELECT sku, (attributes->>'ram_gb')::int AS ram_gb
FROM products
WHERE (attributes->>'ram_gb')::int >= 16
ORDER BY sku;

SELECT sku FROM products WHERE attributes @@ '$.ram_gb > 16';

SELECT sku FROM products WHERE attributes ? 'color' ORDER BY sku;
```

```text
   sku   | brand
---------+--------
 ACC-001 | Orbit
 AUD-001 | Sonora
 AUD-002 | Sonora
(3 rows)

   sku   | ram_gb
---------+--------
 LAP-001 |     16
 LAP-002 |     32
(2 rows)

   sku
---------
 LAP-002
(1 row)

   sku
---------
 AUD-002
 HOM-001
 LAP-001
 LAP-002
(4 rows)
```

`->` returns `jsonb`, `->>` returns `text` (cast it before comparing numbers: as text, `'8' > '16'`). `@>`
(containment), `?` (key exists) and `@@`/`@?` (SQL/JSON path) can be served by a GIN index:
`CREATE INDEX ON products USING gin (attributes jsonb_path_ops)` covers `@>` and the path operators. A frequently
searched key deserves an expression index: `CREATE INDEX ON products ((attributes->>'brand'))`.

MySQL 8.4 (`->>` unquotes; `JSON_CONTAINS` is the containment test):

```sql
SELECT sku, attributes->>'$.brand' AS brand
FROM products
WHERE JSON_CONTAINS(attributes, '{"wireless": true}')
ORDER BY sku;
```

```text
+---------+--------+
| sku     | brand  |
+---------+--------+
| ACC-001 | Orbit  |
| AUD-001 | Sonora |
| AUD-002 | Sonora |
+---------+--------+
```

SQLite 3.55 (JSON `true` comes back as the integer 1):

```sql
SELECT sku, attributes->>'$.brand' AS brand
FROM products
WHERE attributes->>'$.wireless' = 1
ORDER BY sku;
```

```text
╭─────────┬────────╮
│   sku   │ brand  │
╞═════════╪════════╡
│ ACC-001 │ Orbit  │
│ AUD-001 │ Sonora │
│ AUD-002 │ Sonora │
╰─────────┴────────╯
```

Theory and indexing details: [08-json-arrays-full-text-and-special-types.md](08-json-arrays-full-text-and-special-types.md).

### R27. Build JSON from rows, and rows from JSON

**Problem:** return an order with its lines as one JSON document; then turn a JSON document back into rows.

```sql
SELECT jsonb_pretty(jsonb_build_object(
         'order_id', o.order_id,
         'customer', c.name,
         'lines', jsonb_agg(jsonb_build_object('sku', p.sku, 'qty', oi.quantity, 'price', oi.unit_price)
                            ORDER BY p.sku))) AS doc
FROM orders o
JOIN customers c USING (customer_id)
JOIN order_items oi USING (order_id)
JOIN products p USING (product_id)
WHERE o.order_id = 7
GROUP BY o.order_id, c.name;
```

```text
              doc
--------------------------------
 {                             +
     "lines": [                +
         {                     +
             "qty": 2,         +
             "sku": "ACC-001", +
             "price": 29.90    +
         },                    +
         {                     +
             "qty": 1,         +
             "sku": "AUD-001", +
             "price": 239.00   +
         },                    +
         {                     +
             "qty": 1,         +
             "sku": "LAP-001", +
             "price": 1249.00  +
         }                     +
     ],                        +
     "customer": "Bruno Rossi",+
     "order_id": 7             +
 }
(1 row)
```

The reverse, with the SQL/JSON standard `JSON_TABLE` (PostgreSQL 17+, MySQL 8.0+; MariaDB 10.6+):

```sql
SELECT jt.*
FROM JSON_TABLE(
  '{"order_id": 7, "lines": [{"sku": "ACC-001", "qty": 2}, {"sku": "LAP-001", "qty": 1}]}'::jsonb,
  '$.lines[*]' COLUMNS (line FOR ORDINALITY, sku text PATH '$.sku', qty int PATH '$.qty')) AS jt;
```

```text
 line |   sku   | qty
------+---------+-----
    1 | ACC-001 |   2
    2 | LAP-001 |   1
(2 rows)
```

MySQL equivalents: `JSON_OBJECT`, `JSON_ARRAYAGG` (no `ORDER BY` inside; order in a derived table instead).
SQLite: `json_object`, `json_group_array`, and `json_each`/`json_tree` to go back to rows.

### R28. Full-text search

**Problem:** search product descriptions for words, with stemming and ranking.

```sql
CREATE TABLE product_docs (product_id int PRIMARY KEY, body text NOT NULL);
INSERT INTO product_docs VALUES
 (1,  'Thin and light laptop with a bright display, ideal for travelling.'),
 (2,  'Powerful laptop for developers: 32 GB of memory and a large display.'),
 (7,  'Wireless headphones that cancel noise on planes and trains.'),
 (13, 'A practical book that teaches SQL queries from the ground up.'),
 (14, 'A book about how databases store and retrieve data internally.');
ALTER TABLE product_docs
  ADD COLUMN tsv tsvector GENERATED ALWAYS AS (to_tsvector('english', body)) STORED;
CREATE INDEX ON product_docs USING gin (tsv);

SELECT product_id, ts_rank(tsv, q) AS rank, ts_headline('english', body, q) AS snippet
FROM product_docs, websearch_to_tsquery('english', 'laptop display -travel') AS q
WHERE tsv @@ q
ORDER BY rank DESC;
```

```text
CREATE TABLE
INSERT 0 5
ALTER TABLE
CREATE INDEX
 product_id |    rank    |                                      snippet
------------+------------+------------------------------------------------------------------------------------
          2 | 0.03977115 | Powerful <b>laptop</b> for developers: 32 GB of memory and a large <b>display</b>.
(1 row)
```

`to_tsvector` normalizes words to lexemes ("travelling" becomes `travel`, so `-travel` excludes product 1);
`websearch_to_tsquery` accepts search-engine syntax (quotes, `or`, `-`). The stored generated column plus GIN index
keeps searches fast. For typo tolerance combine with `pg_trgm` (E59).

MySQL 8.4 (InnoDB `FULLTEXT`; no stemming, minimum token length 3, a stopword list):

```sql
CREATE TABLE product_docs (product_id INT PRIMARY KEY, body TEXT NOT NULL, FULLTEXT KEY ft (body));
INSERT INTO product_docs VALUES
 (1,  'Thin and light laptop with a bright display, ideal for travelling.'),
 (2,  'Powerful laptop for developers: 32 GB of memory and a large display.'),
 (7,  'Wireless headphones that cancel noise on planes and trains.'),
 (13, 'A practical book that teaches SQL queries from the ground up.'),
 (14, 'A book about how databases store and retrieve data internally.');
SELECT product_id, MATCH(body) AGAINST ('+laptop +display -travelling' IN BOOLEAN MODE) AS score
FROM product_docs
WHERE MATCH(body) AGAINST ('+laptop +display -travelling' IN BOOLEAN MODE);
```

```text
+------------+---------------------+
| product_id | score               |
+------------+---------------------+
|          2 | 0.31671249866485596 |
+------------+---------------------+
```

SQLite 3.55 (FTS5 virtual table, with the Porter stemmer):

```sql
CREATE VIRTUAL TABLE product_docs USING fts5(body, tokenize = 'porter');
INSERT INTO product_docs (rowid, body) VALUES
 (1,  'Thin and light laptop with a bright display, ideal for travelling.'),
 (2,  'Powerful laptop for developers: 32 GB of memory and a large display.'),
 (13, 'A practical book that teaches SQL queries from the ground up.');
SELECT rowid, bm25(product_docs) AS score, snippet(product_docs, 0, '[', ']', '...', 6) AS snippet
FROM product_docs
WHERE product_docs MATCH 'laptop AND display NOT travel'
ORDER BY score;
```

```text
╭───────┬─────────────────────────┬────────────────────────────────────────────╮
│ rowid │          score          │                  snippet                   │
╞═══════╪═════════════════════════╪════════════════════════════════════════════╡
│     2 │ -1.9530026109660577e-06 │ Powerful [laptop] for developers: 32 GB... │
╰───────┴─────────────────────────┴────────────────────────────────────────────╯
```

### R29. Clean and compare messy strings

**Problem:** normalize names for matching: trim, collapse inner whitespace, ignore case and accents.

```sql
CREATE EXTENSION IF NOT EXISTS unaccent;
SELECT raw,
       regexp_replace(trim(raw), '\s+', ' ', 'g')                 AS collapsed,
       lower(unaccent(regexp_replace(trim(raw), '\s+', ' ', 'g'))) AS match_key
FROM (VALUES ('  Frank   Müller '), ('frank muller'), ('Inés  GARCÍA')) AS t(raw);

SELECT name FROM customers WHERE lower(unaccent(name)) = 'ines garcia';
```

```text
CREATE EXTENSION
        raw        |  collapsed   |  match_key
-------------------+--------------+--------------
   Frank   Müller  | Frank Müller | frank muller
 frank muller      | frank muller | frank muller
 Inés  GARCÍA      | Inés GARCÍA  | ines garcia
(3 rows)

    name
-------------
 Ines García
(1 row)
```

`unaccent` is a dictionary-based extension; it is `STABLE`, not `IMMUTABLE`, so to index the expression wrap it in
your own immutable function that names the dictionary explicitly. A nondeterministic ICU collation gives case-
and accent-insensitive comparisons without changing the data:

```sql
CREATE COLLATION ci_ai (provider = icu, locale = 'und-u-ks-level1', deterministic = false);
SELECT 'Ines García' = 'ines garcia' COLLATE ci_ai AS equal_ci_ai,
       'Ines García' = 'ines garcia'                AS equal_default,
       'Ines García' LIKE 'ines gar%' COLLATE ci_ai AS like_ci_ai;
```

```text
CREATE COLLATION
 equal_ci_ai | equal_default | like_ci_ai
-------------+---------------+------------
 t           | f             | t
(1 row)
```

`LIKE` with a nondeterministic collation works since PostgreSQL 18 (older versions raise an error); such
collations make comparisons slower and cannot use B-tree indexes for pattern matching.
MySQL's default `utf8mb4_0900_ai_ci` collation is
already accent- and case-insensitive:

```sql
SELECT name FROM customers WHERE name = 'ines garcia';
```

```text
+--------------+
| name         |
+--------------+
| Ines García  |
+--------------+
```

## 16. Hierarchies, batches and sequences (R30-R35)

### R30. Path from the root to a node (portable recursive CTE)

**Problem:** the breadcrumb of the Laptops category, in an engine without `string_agg ... ORDER BY` tricks.

SQLite 3.55 (the same SQL runs in PostgreSQL and MySQL 8, apart from the `||` operator in MySQL):

```sql
WITH RECURSIVE up(category_id, name, parent_id, lvl) AS (
    SELECT category_id, name, parent_id, 0 FROM categories WHERE name = 'Laptops'
    UNION ALL
    SELECT c.category_id, c.name, c.parent_id, up.lvl + 1
    FROM categories c JOIN up ON c.category_id = up.parent_id
), down(path, lvl) AS (
    SELECT name, lvl FROM up WHERE parent_id IS NULL
    UNION ALL
    SELECT down.path || ' > ' || up.name, up.lvl
    FROM down JOIN up ON up.lvl = down.lvl - 1
)
SELECT path FROM down ORDER BY lvl LIMIT 1;
```

```text
╭───────────────────────────────────╮
│               path                │
╞═══════════════════════════════════╡
│ Electronics > Computers > Laptops │
╰───────────────────────────────────╯
```

The first CTE climbs from the node to the root; the second walks back down the collected rows, appending names,
which reverses the order without relying on ordered aggregation. With ordered aggregates (PostgreSQL
`string_agg(... ORDER BY lvl DESC)`, MySQL `GROUP_CONCAT(... ORDER BY lvl DESC SEPARATOR ' > ')`) the second CTE is
unnecessary (E40). In MySQL, `||` is logical OR unless `PIPES_AS_CONCAT` is set: use `CONCAT`.

### R31. Delete (or update) in batches

**Problem:** delete about 100,000 rows from a busy table without one huge transaction that holds locks for
minutes, bloats the WAL, and blocks replication.

```sql
CREATE TABLE events_old AS SELECT * FROM orders_big;
CREATE INDEX ON events_old (status);

DO $$
DECLARE
    n int;
    total int := 0;
BEGIN
    LOOP
        DELETE FROM events_old
        WHERE ctid = ANY (ARRAY(SELECT ctid FROM events_old WHERE status = 'cancelled' LIMIT 30000));
        GET DIAGNOSTICS n = ROW_COUNT;
        EXIT WHEN n = 0;
        total := total + n;
        COMMIT;  -- end each batch's transaction (allowed in DO since PostgreSQL 11, outside a transaction block)
        RAISE NOTICE 'deleted % rows (total %)', n, total;
    END LOOP;
END $$;

SELECT count(*) FILTER (WHERE status = 'cancelled') AS cancelled_left, count(*) AS total_left FROM events_old;
```

```text
SELECT 500000
CREATE INDEX
NOTICE:  deleted 30000 rows (total 30000)
NOTICE:  deleted 30000 rows (total 60000)
NOTICE:  deleted 30000 rows (total 90000)
NOTICE:  deleted 10000 rows (total 100000)
DO
 cancelled_left | total_left
----------------+------------
              0 |     400000
(1 row)
```

PostgreSQL has no `DELETE ... LIMIT`, hence the `ctid = ANY (ARRAY(subquery))` idiom (a primary key works the
same way and is preferable when there is one). Each batch commits separately, so a failure loses only the current
batch and the rest of the system sees steady progress; between batches you can sleep to limit I/O. Keep the batch
predicate indexed, otherwise every batch scans the table again. MySQL and MariaDB support `DELETE ... LIMIT n`
directly, repeated from a script until `ROW_COUNT()` is 0:

MySQL 8.4:

```sql
CREATE TABLE events_old AS SELECT order_id, status FROM orders;
DELETE FROM events_old WHERE status = 'delivered' ORDER BY order_id LIMIT 4;
SELECT ROW_COUNT() AS deleted;
DELETE FROM events_old WHERE status = 'delivered' ORDER BY order_id LIMIT 4;
SELECT ROW_COUNT() AS deleted;
DELETE FROM events_old WHERE status = 'delivered' ORDER BY order_id LIMIT 4;
SELECT ROW_COUNT() AS deleted;
```

```text
+---------+
| deleted |
+---------+
|       4 |
+---------+
+---------+
| deleted |
+---------+
|       4 |
+---------+
+---------+
| deleted |
+---------+
|       2 |
+---------+
```

### R32. Reset a sequence or identity

**Problem:** after loading rows with explicit ids, inserts fail with duplicate keys because the identity sequence
is behind. Also: restart numbering of an emptied table.

```sql
CREATE TABLE tickets (ticket_id int GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY, title text);
INSERT INTO tickets (ticket_id, title) VALUES (1, 'imported'), (2, 'imported'), (3, 'imported');
INSERT INTO tickets (title) VALUES ('new');
```

```text
CREATE TABLE
INSERT 0 3
ERROR:  duplicate key value violates unique constraint "tickets_pkey"
DETAIL:  Key (ticket_id)=(1) already exists.
```

The sequence still starts at 1. Move it past the current maximum:

```sql
SELECT setval(pg_get_serial_sequence('tickets', 'ticket_id'), (SELECT max(ticket_id) FROM tickets));
INSERT INTO tickets (title) VALUES ('new') RETURNING ticket_id;

-- restart numbering of an emptied table
TRUNCATE tickets RESTART IDENTITY;
INSERT INTO tickets (title) VALUES ('first again') RETURNING ticket_id;
ALTER TABLE tickets ALTER COLUMN ticket_id RESTART WITH 1000;
INSERT INTO tickets (title) VALUES ('from 1000') RETURNING ticket_id;
```

```text
 setval
--------
      3
(1 row)

 ticket_id
-----------
         4
(1 row)

INSERT 0 1
TRUNCATE TABLE
 ticket_id
-----------
         1
(1 row)

INSERT 0 1
ALTER TABLE
 ticket_id
-----------
      1000
(1 row)

INSERT 0 1
```

`pg_get_serial_sequence` finds the sequence behind a `serial` or identity column. `setval(seq, n)` makes the next
value `n + 1`. With `GENERATED ALWAYS` you would need `OVERRIDING SYSTEM VALUE` to insert explicit ids at all,
which is a useful guard. MySQL: `ALTER TABLE tickets AUTO_INCREMENT = 1000` (it never goes below `max + 1`, and
`TRUNCATE` resets it). SQLite: `INTEGER PRIMARY KEY` always uses `max(rowid) + 1`; with `AUTOINCREMENT`, edit
`sqlite_sequence` (`UPDATE sqlite_sequence SET seq = 0 WHERE name = 'tickets'`).

### R33. Detect gaps in an id sequence

**Problem:** which order ids are missing (deleted rows, rolled-back inserts)?

```sql
BEGIN;
DELETE FROM orders WHERE order_id IN (4, 5, 9);
SELECT order_id + 1 AS gap_from, next_id - 1 AS gap_to
FROM (SELECT order_id, lead(order_id) OVER (ORDER BY order_id) AS next_id FROM orders) t
WHERE next_id > order_id + 1;
ROLLBACK;
```

```text
BEGIN
DELETE 3
 gap_from | gap_to
----------+--------
        4 |      5
        9 |      9
(2 rows)

ROLLBACK
```

The technique and its variants (every missing number, islands) are explained in E37. The same query works in
MySQL 8 and SQLite. Gaps in generated ids are normal and harmless; treat them as an error only for documents that
must be gapless by law (invoices), and generate those numbers from a counter row updated in the same transaction.

### R34. Generate test data

**Problem:** create 100,000 realistic-looking customers for a load test, reproducibly.

```sql
SELECT setseed(0.5);
CREATE TABLE customers_test AS
SELECT g AS customer_id,
       (ARRAY['Anna','Marco','Lea','Omar','Yuki','Ines'])[1 + floor(random() * 6)::int] || ' ' ||
       (ARRAY['Rossi','Smith','Novak','Berg','Silva'])[1 + floor(random() * 5)::int] AS name,
       'user' || g || '@test.example' AS email,
       (ARRAY['IT','FR','DE','ES','US'])[1 + floor(random() * 5)::int] AS country,
       timestamptz '2024-01-01' + random() * interval '1000 days' AS created_at
FROM generate_series(1, 100000) AS g;

SELECT country, count(*) FROM customers_test GROUP BY country ORDER BY country;
```

```text
 setseed
---------

(1 row)

SELECT 100000
 country | count
---------+-------
 DE      | 20014
 ES      | 20123
 FR      | 19856
 IT      | 19884
 US      | 20123
(5 rows)
```

`random()` is uniform; skew it (`power(random(), 3)`) to get realistic "few big, many small" distributions, which
matter for planner testing. Run `ANALYZE` afterwards. MySQL: a recursive CTE with
`SET SESSION cte_max_recursion_depth = 100000` and `RAND(seed)`; SQLite: `generate_series` and `random()`
(a 64-bit integer: `abs(random()) % 6`).

### R35. Renumber rows (update from a window function)

**Problem:** a playlist has positions with gaps (10, 20, 35, 70); renumber them 1, 2, 3, 4 per playlist.

```sql
CREATE TABLE playlist_items (playlist_id int, track text, position int, PRIMARY KEY (playlist_id, track));
INSERT INTO playlist_items VALUES (1, 'Intro', 10), (1, 'Song A', 20), (1, 'Song B', 35), (1, 'Outro', 70),
                                  (2, 'Jazz 1', 5), (2, 'Jazz 2', 50);

UPDATE playlist_items p
SET position = r.rn
FROM (SELECT playlist_id, track,
             row_number() OVER (PARTITION BY playlist_id ORDER BY position) AS rn
      FROM playlist_items) r
WHERE r.playlist_id = p.playlist_id AND r.track = p.track;

SELECT * FROM playlist_items ORDER BY playlist_id, position;
```

```text
CREATE TABLE
INSERT 0 6
UPDATE 6
 playlist_id | track  | position
-------------+--------+----------
           1 | Intro  |        1
           1 | Song A |        2
           1 | Song B |        3
           1 | Outro  |        4
           2 | Jazz 1 |        1
           2 | Jazz 2 |        2
(6 rows)
```

Window functions are not allowed directly in `SET`; compute them in a derived table and join. If `position` had a
unique constraint, renumbering could collide mid-statement; declare it `DEFERRABLE INITIALLY DEFERRED` or renumber
via negative values first. MySQL: `UPDATE playlist_items p JOIN (SELECT ..., ROW_NUMBER() OVER (...) rn ...) r
ON ... SET p.position = r.rn`. SQLite 3.33+ supports `UPDATE ... FROM` like PostgreSQL.

## 17. Administration recipes (R36-R42)

Outputs in this section depend on the server's state and history; yours will differ. See
[13-security-administration-and-operations.md](13-security-administration-and-operations.md) for the operational
background. The MySQL queries name the schema `g15`, the scratch database these examples ran in; substitute your own.

### R36. Find unused indexes

```sql
SELECT s.relname AS table_name, s.indexrelname AS index_name, s.idx_scan,
       pg_size_pretty(pg_relation_size(s.indexrelid)) AS size
FROM pg_stat_user_indexes s
JOIN pg_index i ON i.indexrelid = s.indexrelid
WHERE s.idx_scan = 0
  AND NOT i.indisunique          -- unique indexes enforce constraints even if never scanned
  AND NOT i.indisprimary
ORDER BY pg_relation_size(s.indexrelid) DESC
LIMIT 6;
```

```text
   table_name    |           index_name            | idx_scan |    size
-----------------+---------------------------------+----------+------------
 emails_big      | emails_big_email_idx            |        0 | 7960 kB
 emails_big      | emails_big_email_pattern        |        0 | 7960 kB
 reviews         | reviews_customer_id_idx         |        0 | 16 kB
 product_docs    | product_docs_tsv_idx            |        0 | 16 kB
 orders_full_def | orders_full_def_customer_id_idx |        0 | 8192 bytes
(5 rows)
```

`idx_scan` counts scans since statistics were last reset (`pg_stat_reset()`, a crash, or an upgrade):
check `stats_reset` in `pg_stat_database` before trusting "never used", and check replicas too, since
statistics are per server. Here the `orders_big_ordered_at_idx` and others were used by the earlier exercises
and do not appear. MySQL 8.4: `SELECT * FROM sys.schema_unused_indexes`.

```sql
SELECT object_schema, object_name, index_name FROM sys.schema_unused_indexes
WHERE object_schema = 'g15';
```

```text
+---------------+--------------+-------------+
| object_schema | object_name  | index_name  |
+---------------+--------------+-------------+
| g15           | employees    | manager_id  |
| g15           | order_items  | product_id  |
| g15           | orders       | customer_id |
| g15           | product_docs | ft          |
| g15           | products     | category_id |
+---------------+--------------+-------------+
```

### R37. Table and index sizes

```sql
SELECT c.relname AS table_name,
       pg_size_pretty(pg_table_size(c.oid))          AS table_size,
       pg_size_pretty(pg_indexes_size(c.oid))        AS indexes_size,
       pg_size_pretty(pg_total_relation_size(c.oid)) AS total,
       c.reltuples::bigint                           AS est_rows
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relkind = 'r' AND n.nspname = 'public'
ORDER BY pg_total_relation_size(c.oid) DESC
LIMIT 5;

SELECT pg_size_pretty(pg_database_size(current_database())) AS database_size;
```

```text
   table_name   | table_size | indexes_size |  total  | est_rows
----------------+------------+--------------+---------+----------
 orders_big     | 30 MB      | 67 MB        | 97 MB   |   500000
 events_old     | 31 MB      | 3432 kB      | 34 MB   |   500000
 emails_big     | 11 MB      | 22 MB        | 32 MB   |   200000
 customers_test | 8232 kB    | 0 bytes      | 8232 kB |       -1
 products       | 16 kB      | 48 kB        | 64 kB   |       -1
(5 rows)

 database_size
---------------
 181 MB
(1 row)
```

`pg_table_size` includes TOAST and the free-space and visibility maps; `pg_total_relation_size` adds indexes.
`reltuples` is the planner's estimate from the last `VACUUM`/`ANALYZE` (-1 if never analyzed).

MySQL 8.4 (statistics are estimates; `ANALYZE TABLE` refreshes them):

```sql
SELECT table_name, table_rows, data_length, index_length
FROM information_schema.tables
WHERE table_schema = 'g15'
ORDER BY data_length + index_length DESC
LIMIT 5;
```

```text
+--------------+------------+-------------+--------------+
| TABLE_NAME   | TABLE_ROWS | DATA_LENGTH | INDEX_LENGTH |
+--------------+------------+-------------+--------------+
| categories   |          8 |       16384 |        32768 |
| products     |         15 |       16384 |        32768 |
| product_docs |          5 |       16384 |        32768 |
| addresses    |          3 |       16384 |        16384 |
| order_items  |         31 |       16384 |        16384 |
+--------------+------------+-------------+--------------+
```

SQLite 3.55 (the `dbstat` virtual table, if compiled in, as in the CLI):

```sql
SELECT name, sum(pgsize) AS bytes FROM dbstat GROUP BY name ORDER BY bytes DESC LIMIT 5;
```

```text
╭─────────────────────────────────┬───────╮
│              name               │ bytes │
╞═════════════════════════════════╪═══════╡
│ stock_counts                    │  4096 │
│ sqlite_schema                   │  4096 │
│ sqlite_autoindex_stock_counts_1 │  4096 │
│ sqlite_autoindex_products_1     │  4096 │
│ sqlite_autoindex_order_items_1  │  4096 │
╰─────────────────────────────────┴───────╯
```

### R38. Find blocking queries

**Problem:** a query hangs. Who is blocking it, and with what?

```bash
# file: blocking.sh  -- session A holds a row lock, B waits for it, C diagnoses
PSQL=${PSQL:-"psql -X -q"}
# A: open a transaction, lock the row, keep the transaction open for 3 seconds
$PSQL <<'SQL' >/dev/null &
BEGIN;
UPDATE products SET stock = stock WHERE sku = 'LAP-001';
SELECT pg_sleep(3);
ROLLBACK;
SQL
sleep 0.5
# B: wants the same row
$PSQL -c "UPDATE products SET stock = stock + 1 WHERE sku = 'LAP-001'; UPDATE products SET stock = stock - 1 WHERE sku = 'LAP-001';" >/dev/null &
sleep 0.5
# C: diagnose
$PSQL -P pager=off <<'SQL'
SELECT blocked.pid                    AS blocked_pid,
       left(blocked.query, 40)        AS blocked_query,
       blocked.wait_event_type        AS waits_on,
       blocking.pid                   AS blocking_pid,
       left(blocking.query, 40)       AS blocking_query,
       blocking.state                 AS blocking_state
FROM pg_stat_activity blocked
JOIN LATERAL unnest(pg_blocking_pids(blocked.pid)) AS b(pid) ON true
JOIN pg_stat_activity blocking ON blocking.pid = b.pid;
SQL
wait
```

```text
 blocked_pid |              blocked_query               | waits_on | blocking_pid |   blocking_query    | blocking_state
-------------+------------------------------------------+----------+--------------+---------------------+----------------
       58691 | UPDATE products SET stock = stock + 1 WH | Lock     |        58684 | SELECT pg_sleep(3); | active
(1 row)
```

`pg_blocking_pids(pid)` returns the sessions holding the locks `pid` waits for. The blocker here is running
`pg_sleep` inside its transaction; the common real-world culprit is `idle in transaction`: an application that
began a transaction and went away to do something else. Remedies: fix the application, set
`idle_in_transaction_session_timeout`, and as a last resort `SELECT pg_terminate_backend(blocking_pid)`.
PIDs differ on every run. MySQL 8.4: `SELECT * FROM sys.innodb_lock_waits` shows waiting and blocking
transactions with ready-made `KILL` statements (`sql_kill_blocking_query`).

### R39. Exact row counts of all tables

```sql
SELECT table_name,
       (xpath('/row/c/text()',
              query_to_xml(format('SELECT count(*) AS c FROM %I.%I', table_schema, table_name),
                           false, true, '')))[1]::text::bigint AS exact_rows
FROM information_schema.tables
WHERE table_schema = 'public' AND table_type = 'BASE TABLE'
  AND table_name IN ('customers', 'orders', 'order_items', 'products', 'categories', 'employees')
ORDER BY table_name;
```

```text
 table_name  | exact_rows
-------------+------------
 categories  |          8
 customers   |         10
 employees   |         12
 order_items |         31
 orders      |         18
 products    |         15
(6 rows)
```

`query_to_xml` executes a dynamic query from plain SQL, which saves writing a PL/pgSQL function. `format('%I')`
quotes identifiers safely. Exact counts scan every table; for a quick overview `pg_stat_user_tables.n_live_tup`
or `pg_class.reltuples` (estimates) are free. MySQL's `information_schema.tables.table_rows` is also only an
estimate for InnoDB.

### R40. Export a query to CSV

**Problem:** write a query result as CSV with a header.

```sql
COPY (SELECT order_id, status, ordered_at::date AS day FROM orders WHERE order_id <= 4 ORDER BY order_id)
TO STDOUT WITH (FORMAT csv, HEADER);
```

```text
order_id,status,day
1,delivered,2026-01-05
2,delivered,2026-01-17
3,delivered,2026-02-02
4,cancelled,2026-02-14
```

`COPY ... TO 'file'` writes on the **server** and needs superuser or `pg_write_server_files`; psql's `\copy` runs
the same `COPY ... TO STDOUT` and writes the file on the **client**:
`\copy (SELECT ...) TO 'orders.csv' WITH (FORMAT csv, HEADER)`. `COPY ... FROM` imports the same way.

MySQL 8.4 writes server-side files only into `secure_file_priv` (here `/var/lib/mysql-files/`), without a header.
The server here runs in a Docker container named `sqlguide-mysql`, so the file is read back with `docker exec`:

```bash
docker exec -e MYSQL_PWD=guide sqlguide-mysql mysql -uroot g15 -e "
  SELECT order_id, status, DATE(ordered_at) FROM orders WHERE order_id <= 4 ORDER BY order_id
  INTO OUTFILE '/var/lib/mysql-files/orders.csv'
  FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '\"' LINES TERMINATED BY '\n'"
docker exec sqlguide-mysql sh -c 'cat /var/lib/mysql-files/orders.csv; rm /var/lib/mysql-files/orders.csv'
```

```text
1,"delivered","2026-01-05"
2,"delivered","2026-01-17"
3,"delivered","2026-02-02"
4,"cancelled","2026-02-14"
```

From the client side, `mysql --batch -e "SELECT ..." > file.tsv` writes tab-separated output with a header.
SQLite's CLI has a CSV mode:

```bash
sqlite3 -csv -header shop.db "SELECT order_id, status, date(ordered_at) AS day FROM orders WHERE order_id <= 4"
```

```text
order_id,status,day
1,delivered,2026-01-05
2,delivered,2026-01-17
3,delivered,2026-02-02
4,cancelled,2026-02-14
```

### R41. Foreign keys without a supporting index

**Problem:** deleting a parent row (or updating its key) scans the whole child table when the referencing columns
are not indexed, and locks can pile up. Find such foreign keys.

```sql
SELECT c.conrelid::regclass AS child_table,
       c.conname            AS fk_name,
       string_agg(a.attname, ', ' ORDER BY k.ord) AS fk_columns
FROM pg_constraint c
CROSS JOIN LATERAL unnest(c.conkey) WITH ORDINALITY AS k(attnum, ord)
JOIN pg_attribute a ON a.attrelid = c.conrelid AND a.attnum = k.attnum
WHERE c.contype = 'f'
  AND NOT EXISTS (
      SELECT 1 FROM pg_index i
      WHERE i.indrelid = c.conrelid
        AND (i.indkey::int2[])[0:cardinality(c.conkey) - 1] @> c.conkey
        AND (i.indkey::int2[])[0:cardinality(c.conkey) - 1] <@ c.conkey)
GROUP BY c.conrelid, c.conname
ORDER BY 1, 2;
```

```text
 child_table |          fk_name          | fk_columns
-------------+---------------------------+------------
 categories  | categories_parent_id_fkey | parent_id
 employees   | employees_manager_id_fkey | manager_id
(2 rows)
```

The test checks whether some index **starts with** exactly the foreign-key columns (in any order). In the shop
schema, `categories.parent_id` and `employees.manager_id` are unindexed: harmless for 8 and 12 rows, a problem
for big self-referencing tables. `order_items.order_id` is covered by the primary key `(order_id, product_id)`.
MySQL/InnoDB creates an index for every foreign key automatically; PostgreSQL and SQLite do not.

### R42. Stop runaway queries: timeouts and cancel

```sql
SET statement_timeout = '500ms';
SELECT pg_sleep(2);
RESET statement_timeout;

SET lock_timeout = '200ms';
SHOW lock_timeout;
```

```text
SET
ERROR:  canceling statement due to statement timeout
RESET
SET
 lock_timeout
--------------
 200ms
(1 row)
```

`statement_timeout` cancels any statement that runs too long; `lock_timeout` cancels one that waits too long for a
lock (useful for migrations: better to fail fast than to queue every other query behind an `ALTER TABLE`). Set
them per role (`ALTER ROLE app SET statement_timeout = '30s'`) or per transaction (`SET LOCAL`). From another
session, `SELECT pg_cancel_backend(pid)` cancels the current query and `pg_terminate_backend(pid)` closes the
connection.

MySQL 8.4 (per-query hint for `SELECT`; `KILL QUERY id` from another session):

```sql
SELECT /*+ MAX_EXECUTION_TIME(500) */ SLEEP(2) AS interrupted;
```

```text
+-------------+
| interrupted |
+-------------+
|           1 |
+-------------+
```

`SLEEP` returns 1 when interrupted. MariaDB uses `SET STATEMENT max_statement_time = 0.5 FOR SELECT ...`.
SQLite has no server; the application sets a progress handler or `sqlite3_interrupt`, and `PRAGMA busy_timeout`
for lock waits.

## 18. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| `WHERE col = NULL` | Zero rows, no error (E2) | `IS NULL`, `IS DISTINCT FROM` |
| `NOT IN (subquery)` where the subquery can return NULL | Zero rows (E8) | `NOT EXISTS` |
| Filter on the right table of a `LEFT JOIN` in `WHERE` | Outer join silently becomes inner (E11) | Move the condition into `ON` or a subquery |
| `BETWEEN '2026-04-01' AND '2026-06-30'` on timestamps | Last day missing after midnight (E3) | Half-open range `>= start AND < next_start` |
| Function on an indexed column (`col::date = ...`) | Sequential scan (E57) | Rewrite as a range on the bare column, or an expression index |
| `count(*)` after joining items | Counts lines instead of orders (E16) | `count(DISTINCT o.order_id)`, or aggregate at the right grain first |
| Averaging lines instead of orders | Averages too small (E18) | Two-step aggregation (CTE of order totals) |
| `count(*)` with `LEFT JOIN` to a calendar | Empty days show 1 (E43, R2) | `count(right_table.col)` |
| `LIMIT` inside ties | Arbitrary, unstable results (E5) | Tiebreaker in `ORDER BY`, or `WITH TIES` / `rank()` |
| `row_number()` when the question means "Nth highest value" | Ties produce wrong answers (E29) | `dense_rank()` |
| Filtering before a window function (`WHERE year = 2026` with `lag(...,12)`) | NULL comparisons (E32) | Compute windows in a subquery, filter outside |
| `lag(x, 12)` with missing months | Compares with the wrong month (E32) | Fill the calendar first or self-join on the date |
| Default frame with `last_value` | Returns the current row (R19) | `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` |
| Default `RANGE` frame with duplicate sort keys | Running totals jump in steps (E30) | `ROWS` plus a unique tiebreaker |
| Recursive CTE on cyclic data | Never ends / recursion limit error (E46) | `CYCLE` clause, or a visited-path check |
| MySQL recursive CTE column too narrow | Truncated paths or error (E39) | `CAST(... AS CHAR(1000))` in the anchor |
| Read, compute in the application, write back | Lost updates (E62) | `SET x = x - 1`, `SELECT ... FOR UPDATE`, or serializable + retry |
| Ignoring an error inside a transaction | PostgreSQL: aborted transaction; MySQL: partial commit (E61) | Check every statement; roll back on error |
| `UPDATE ... FROM` with several matching source rows | One arbitrary row applied (E48) | Aggregate the source first |
| Plain `FOR UPDATE` in a work queue | Workers serialize (E64) | `FOR UPDATE SKIP LOCKED` |
| `INSERT ... WHERE NOT EXISTS` for get-or-create | Duplicate-key errors under concurrency (R14) | `ON CONFLICT` |
| Sequence behind after loading explicit ids | Duplicate key on next insert (R32) | `setval(pg_get_serial_sequence(...), max(id))` |
| Integer division | `1 / 2 = 0` in PostgreSQL and SQLite | Multiply by `100.0` or cast to numeric |
| Division by zero | Error in PostgreSQL (R20) | `NULLIF(denominator, 0)` |
| Month arithmetic on the 31st | Clamped, non-associative results (R7) | Work from the first of the month |
| Named time zones vs fixed offsets | Wrong by an hour across DST (R5) | `AT TIME ZONE 'Europe/Rome'` |
| `GROUP_CONCAT` on long lists (MySQL) | Silently truncated at 1024 bytes (R25) | Raise `group_concat_max_len` |
| Leading-wildcard `LIKE` | Sequential scan (E59) | Trigram index (`pg_trgm`) or full-text search |
| Trusting `idx_scan = 0` right after a stats reset or on a primary only | Dropping a used index (R36) | Check `stats_reset` and all replicas |
| One huge `DELETE` | Long locks, WAL/replication lag (R31) | Batches with a commit per batch |

## 19. Cheat sheet

```sql
-- Anti-join / semi-join
SELECT ... FROM a WHERE NOT EXISTS (SELECT 1 FROM b WHERE b.a_id = a.id);
SELECT ... FROM a WHERE EXISTS     (SELECT 1 FROM b WHERE b.a_id = a.id);

-- Relational division ("bought all of X")
GROUP BY c.id HAVING count(DISTINCT p.id) = (SELECT count(*) FROM X);

-- Top-N per group / latest row per group
SELECT DISTINCT ON (g) * FROM t ORDER BY g, ts DESC, id DESC;                  -- PostgreSQL
SELECT * FROM (SELECT t.*, row_number() OVER (PARTITION BY g ORDER BY ts DESC, id DESC) rn FROM t) x
WHERE rn <= 3;                                                                 -- portable
SELECT * FROM g_table g CROSS JOIN LATERAL (SELECT * FROM t WHERE t.g = g.g ORDER BY ts DESC LIMIT 3) l;

-- Nth highest value (NULL if none)
SELECT (SELECT DISTINCT v FROM t ORDER BY v DESC OFFSET n-1 LIMIT 1);
dense_rank() OVER (PARTITION BY dept ORDER BY salary DESC) = n

-- Running total, moving average, share of total
sum(x)  OVER (ORDER BY ts, id ROWS UNBOUNDED PRECEDING)
avg(x)  OVER (ORDER BY ts ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)
avg(x)  OVER (ORDER BY ts RANGE BETWEEN interval '30 days' PRECEDING AND CURRENT ROW)
100.0 * x / sum(x) OVER ()        100.0 * x / sum(x) OVER (PARTITION BY g)
sum(sum(x)) OVER ()               -- window over grouped rows

-- Previous / next row, YoY
lag(x) OVER (PARTITION BY k ORDER BY ts)      lead(x, 1, default) OVER (...)
lag(revenue, 12) OVER (ORDER BY month)        -- only if no month is missing

-- Gaps and islands
day - row_number() OVER (PARTITION BY u ORDER BY day)::int AS island          -- consecutive days
sum(CASE WHEN ts - lag(ts) OVER w <= interval '30 min' THEN 0 ELSE 1 END) OVER (w ROWS UNBOUNDED PRECEDING)
lead(n) OVER (ORDER BY n) - n > 1                                              -- gaps

-- Median / percentiles
percentile_cont(0.5) WITHIN GROUP (ORDER BY x)    percentile_disc(0.5) WITHIN GROUP (ORDER BY x)

-- Pivot / unpivot
count(*) FILTER (WHERE status = 'paid')           SUM(CASE WHEN ... THEN 1 ELSE 0 END)   SUM(cond) -- MySQL
CROSS JOIN LATERAL (VALUES ('a', t.a), ('b', t.b)) AS kv(k, v)

-- Calendars and zero-filling
generate_series(date '2026-01-01', date '2026-12-31', interval '1 day') AS d   -- LEFT JOIN facts, count(col)
WITH RECURSIVE cal AS (SELECT DATE '2026-01-01' d UNION ALL SELECT d + INTERVAL 1 DAY FROM cal WHERE d < ...)

-- Hierarchies
WITH RECURSIVE t AS (anchor UNION ALL SELECT ... FROM src JOIN t ON src.parent_id = t.id)
  CYCLE id SET is_cycle USING path                                              -- PostgreSQL 14+
string_agg(name, ' > ' ORDER BY level DESC)                                    -- reverse a bottom-up path

-- Dedup
DELETE FROM t WHERE id IN (SELECT id FROM (SELECT id, row_number() OVER (PARTITION BY key ORDER BY ts DESC) rn FROM t) x WHERE rn > 1);
DELETE FROM t WHERE ctid NOT IN (SELECT DISTINCT ON (key) ctid FROM t ORDER BY key, ts DESC);

-- Upsert
INSERT ... ON CONFLICT (k) DO UPDATE SET c = EXCLUDED.c WHERE t.c IS DISTINCT FROM EXCLUDED.c;  -- PG, SQLite
INSERT ... VALUES (...) AS new ON DUPLICATE KEY UPDATE c = new.c;                              -- MySQL 8.0.19+
MERGE INTO t USING s ON ... WHEN MATCHED ... WHEN NOT MATCHED ... WHEN NOT MATCHED BY SOURCE ...;  -- PG 17+

-- Data-modifying CTEs (PostgreSQL)
WITH moved AS (DELETE FROM t WHERE ... RETURNING *) INSERT INTO t_archive SELECT * FROM moved;
UPDATE ... RETURNING old.col, new.col;                                         -- PostgreSQL 18+

-- Compare tables
(SELECT * FROM a EXCEPT SELECT * FROM b) UNION ALL (SELECT * FROM b EXCEPT SELECT * FROM a);

-- Keyset pagination
WHERE (ts, id) < (:last_ts, :last_id) ORDER BY ts DESC, id DESC LIMIT 20;      -- index on (ts, id)

-- Safe arithmetic
x / NULLIF(y, 0)      100.0 * a / b      coalesce(x, 0)

-- Concurrency
UPDATE stock SET n = n - 1 WHERE id = ? AND n >= 1;                             -- atomic check-and-set
SELECT ... FOR UPDATE SKIP LOCKED LIMIT 1;                                       -- job queue
SAVEPOINT s; ... ROLLBACK TO SAVEPOINT s;

-- Administration (PostgreSQL)
pg_stat_user_indexes WHERE idx_scan = 0                    -- unused indexes
pg_total_relation_size(oid), pg_table_size, pg_indexes_size
pg_blocking_pids(pid), pg_cancel_backend(pid), pg_terminate_backend(pid)
setval(pg_get_serial_sequence('t', 'id'), (SELECT max(id) FROM t));
\copy (SELECT ...) TO 'file.csv' WITH (FORMAT csv, HEADER)
SET statement_timeout = '30s';  SET lock_timeout = '2s';
```

## 20. Official references

- PostgreSQL 19: [SELECT](https://www.postgresql.org/docs/19/sql-select.html),
  [Window functions](https://www.postgresql.org/docs/19/functions-window.html),
  [Window function calls and frames](https://www.postgresql.org/docs/19/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS),
  [WITH queries (CTEs), CYCLE and SEARCH](https://www.postgresql.org/docs/19/queries-with.html),
  [Aggregate functions (ordered-set, FILTER)](https://www.postgresql.org/docs/19/functions-aggregate.html),
  [GROUPING SETS, ROLLUP, CUBE](https://www.postgresql.org/docs/19/queries-table-expressions.html#QUERIES-GROUPING-SETS),
  [Date/time functions and AT TIME ZONE](https://www.postgresql.org/docs/19/functions-datetime.html),
  [Set-returning functions (generate_series)](https://www.postgresql.org/docs/19/functions-srf.html),
  [JSON functions and operators, JSON_TABLE](https://www.postgresql.org/docs/19/functions-json.html),
  [Full-text search](https://www.postgresql.org/docs/19/textsearch.html),
  [INSERT ... ON CONFLICT](https://www.postgresql.org/docs/19/sql-insert.html),
  [MERGE](https://www.postgresql.org/docs/19/sql-merge.html),
  [UPDATE](https://www.postgresql.org/docs/19/sql-update.html),
  [Temporal and exclusion constraints](https://www.postgresql.org/docs/19/sql-createtable.html),
  [Partial indexes](https://www.postgresql.org/docs/19/indexes-partial.html),
  [Index-only scans and covering indexes](https://www.postgresql.org/docs/19/indexes-index-only-scans.html),
  [EXPLAIN](https://www.postgresql.org/docs/19/sql-explain.html),
  [pg_trgm](https://www.postgresql.org/docs/19/pgtrgm.html),
  [tablefunc (crosstab)](https://www.postgresql.org/docs/19/tablefunc.html),
  [unaccent](https://www.postgresql.org/docs/19/unaccent.html),
  [Explicit locking, SKIP LOCKED](https://www.postgresql.org/docs/19/explicit-locking.html),
  [Transaction isolation](https://www.postgresql.org/docs/19/transaction-iso.html),
  [Statistics views (pg_stat_activity, pg_stat_user_indexes)](https://www.postgresql.org/docs/19/monitoring-stats.html),
  [Database object size functions](https://www.postgresql.org/docs/19/functions-admin.html#FUNCTIONS-ADMIN-DBSIZE),
  [Sequence functions](https://www.postgresql.org/docs/19/functions-sequence.html),
  [COPY](https://www.postgresql.org/docs/19/sql-copy.html),
  [Client connection defaults (statement_timeout)](https://www.postgresql.org/docs/19/runtime-config-client.html).
- MySQL 8.4: [Window functions](https://dev.mysql.com/doc/refman/8.4/en/window-functions.html),
  [WITH (CTEs)](https://dev.mysql.com/doc/refman/8.4/en/with.html),
  [GROUP BY modifiers (WITH ROLLUP)](https://dev.mysql.com/doc/refman/8.4/en/group-by-modifiers.html),
  [INSERT ... ON DUPLICATE KEY UPDATE](https://dev.mysql.com/doc/refman/8.4/en/insert-on-duplicate.html),
  [JSON_TABLE](https://dev.mysql.com/doc/refman/8.4/en/json-table-functions.html),
  [Full-text search](https://dev.mysql.com/doc/refman/8.4/en/fulltext-search.html),
  [CONVERT_TZ and date functions](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html),
  [SELECT ... INTO OUTFILE](https://dev.mysql.com/doc/refman/8.4/en/select-into.html),
  [Locking reads (SKIP LOCKED)](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html),
  [sys schema](https://dev.mysql.com/doc/refman/8.4/en/sys-schema.html),
  [Optimizer hints (MAX_EXECUTION_TIME)](https://dev.mysql.com/doc/refman/8.4/en/optimizer-hints.html).
- MariaDB 11.4: [Window functions](https://mariadb.com/kb/en/window-functions/),
  [Recursive CTEs](https://mariadb.com/kb/en/recursive-common-table-expressions-overview/),
  [SELECT ... OFFSET ... FETCH](https://mariadb.com/kb/en/select-offset-fetch/),
  [Application-time periods](https://mariadb.com/kb/en/application-time-periods/),
  [max_statement_time](https://mariadb.com/kb/en/aborting-statements/).
- SQLite: [SELECT](https://www.sqlite.org/lang_select.html),
  [Window functions](https://www.sqlite.org/windowfunctions.html),
  [WITH clause](https://www.sqlite.org/lang_with.html),
  [UPSERT](https://www.sqlite.org/lang_upsert.html),
  [UPDATE FROM](https://www.sqlite.org/lang_update.html#update_from),
  [JSON functions](https://www.sqlite.org/json1.html),
  [FTS5](https://www.sqlite.org/fts5.html),
  [Date and time functions](https://www.sqlite.org/lang_datefunc.html),
  [generate_series](https://www.sqlite.org/series.html),
  [dbstat](https://www.sqlite.org/dbstat.html),
  [Partial indexes](https://www.sqlite.org/partialindex.html).
