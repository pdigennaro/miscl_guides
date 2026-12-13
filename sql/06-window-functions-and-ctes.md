# Window Functions and Common Table Expressions

This guide covers the two features that turn SQL from a "filter and group" language into an analytical one. **Window functions** compute a value for every row from a set of related rows (its *window*) without collapsing those rows the way `GROUP BY` does: rankings, running totals, moving averages, the previous and next row, percent of total. **Common table expressions** (CTEs, the `WITH` clause) name intermediate results so that a long query reads top to bottom, and their **recursive** form walks trees and graphs, generates series and explodes bills of materials.

Plain aggregation (`GROUP BY`, `HAVING`, `FILTER`, `ROLLUP`, ordered-set aggregates such as `percentile_cont`) is covered in [Aggregation and grouping](04-aggregation-and-grouping.md); subqueries, `LATERAL` and set operations in [Joins, set operations and subqueries](03-joins-set-operations-and-subqueries.md); data-modifying CTEs (`WITH ... DELETE ... RETURNING`) in [Modifying data](07-modifying-data.md); and how the planner executes sorts and window aggregates in [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md). Every example uses the shared sample database described in [The sample database](00-sample-database.md), plus a few small tables created here for graphs, islands and sessions.

> **Every example was run.** PostgreSQL 19.0 is the primary dialect; MySQL 8.4.13, MariaDB 11.4.14 and SQLite 3.55.0 were run wherever they differ, and each such output is labelled. All outputs are copied from real runs: psql's aligned format (NULL shown as `(null)`), `mysql --table` / `mariadb --table`, and `sqlite3 -box` (with `.nullvalue NULL`). SQL Server 2025 and Oracle Database 23ai snippets were **not** run and are labelled as such. Run the examples in order against a fresh copy of `shop`: a few later examples depend on helper tables created earlier.

## Table of Contents

1. [What a window function is](#1-what-a-window-function-is)
2. [PARTITION BY, ORDER BY and the default frame](#2-partition-by-order-by-and-the-default-frame)
3. [Frames: ROWS, RANGE, GROUPS, EXCLUDE and named windows](#3-frames-rows-range-groups-exclude-and-named-windows)
4. [Ranking and distribution functions](#4-ranking-and-distribution-functions)
5. [Offset and value functions](#5-offset-and-value-functions)
6. [Aggregate functions as window functions](#6-aggregate-functions-as-window-functions)
7. [Where window functions may appear, filtering on them, and performance](#7-where-window-functions-may-appear-filtering-on-them-and-performance)
8. [Classic window patterns](#8-classic-window-patterns)
9. [Common table expressions](#9-common-table-expressions)
10. [CTE materialization](#10-cte-materialization)
11. [Data-modifying CTEs](#11-data-modifying-ctes)
12. [Recursive CTEs: mechanics, series and hierarchies](#12-recursive-ctes-mechanics-series-and-hierarchies)
13. [Graphs, cycles and bills of materials](#13-graphs-cycles-and-bills-of-materials)
14. [Recursion limits and termination](#14-recursion-limits-and-termination)
15. [Dialect support summary](#15-dialect-support-summary)
16. [Common pitfalls](#common-pitfalls)
17. [Cheat sheet](#cheat-sheet)
18. [Official references](#official-references)

## 1. What a window function is

### 1.1 Aggregation collapses rows, windows do not

A `GROUP BY` query returns one row per group: the detail rows are gone. Suppose you want each employee *and* their department's average salary. With grouping you need a join back to the detail:

```sql
SELECT e.name, e.department, e.salary, d.avg_salary
FROM employees e
JOIN (SELECT department, round(avg(salary), 2) AS avg_salary
      FROM employees GROUP BY department) d USING (department)
ORDER BY e.department, e.salary DESC;
```

```text
      name      | department  |  salary   | avg_salary 
----------------+-------------+-----------+------------
 Marco Greco    | Engineering | 120000.00 |   92000.00
 Paolo Ricci    | Engineering |  95000.00 |   92000.00
 Giulia Costa   | Engineering |  95000.00 |   92000.00
 Nicola Fontana | Engineering |  78000.00 |   92000.00
 Luca Romano    | Engineering |  72000.00 |   92000.00
 Sofia Conti    | Management  | 150000.00 |  150000.00
 Laura Ferri    | Sales       | 105000.00 |   78000.00
 Anna Marino    | Sales       |  68000.00 |   78000.00
 Matteo Galli   | Sales       |  61000.00 |   78000.00
 Elena Bruno    | Support     |  70000.00 |   58000.00
 Davide Moretti | Support     |  52000.00 |   58000.00
 Sara Lombardi  | Support     |  52000.00 |   58000.00
(12 rows)
```

A window function does the same in one pass. `avg(salary) OVER (PARTITION BY department)` means "the average of `salary` over all rows that share this row's department", and every input row stays in the result:

```sql
SELECT name, department, salary,
       round(avg(salary) OVER (PARTITION BY department), 2) AS dept_avg,
       salary - avg(salary) OVER (PARTITION BY department)  AS diff_from_avg,
       count(*) OVER (PARTITION BY department)              AS dept_size
FROM employees
ORDER BY department, salary DESC;
```

```text
      name      | department  |  salary   | dept_avg  |    diff_from_avg    | dept_size 
----------------+-------------+-----------+-----------+---------------------+-----------
 Marco Greco    | Engineering | 120000.00 |  92000.00 |  28000.000000000000 |         5
 Paolo Ricci    | Engineering |  95000.00 |  92000.00 |   3000.000000000000 |         5
 Giulia Costa   | Engineering |  95000.00 |  92000.00 |   3000.000000000000 |         5
 Nicola Fontana | Engineering |  78000.00 |  92000.00 | -14000.000000000000 |         5
 Luca Romano    | Engineering |  72000.00 |  92000.00 | -20000.000000000000 |         5
 Sofia Conti    | Management  | 150000.00 | 150000.00 |      0.000000000000 |         1
 Laura Ferri    | Sales       | 105000.00 |  78000.00 |  27000.000000000000 |         3
 Anna Marino    | Sales       |  68000.00 |  78000.00 | -10000.000000000000 |         3
 Matteo Galli   | Sales       |  61000.00 |  78000.00 | -17000.000000000000 |         3
 Elena Bruno    | Support     |  70000.00 |  58000.00 |  12000.000000000000 |         3
 Davide Moretti | Support     |  52000.00 |  58000.00 |  -6000.000000000000 |         3
 Sara Lombardi  | Support     |  52000.00 |  58000.00 |  -6000.000000000000 |         3
(12 rows)
```

The `OVER (...)` clause is what makes a function call a window function. Inside it you describe the window:

| Part | Meaning | If omitted |
|---|---|---|
| `PARTITION BY expr, ...` | Split rows into independent groups; the window never crosses a partition boundary | One partition: the whole result |
| `ORDER BY expr, ...` | Order rows inside each partition; required by ranking and offset functions, and it changes the default frame | Rows are unordered; every row sees the whole partition |
| frame clause (`ROWS`/`RANGE`/`GROUPS ...`) | Which rows of the ordered partition, relative to the current row, the function sees | A default frame that depends on whether `ORDER BY` is present (section 2.3) |

### 1.2 OVER () is the whole result set

An empty `OVER ()` is a window covering every row the query produces. It is the usual way to compute a grand total or a percent of total next to the details:

```sql
SELECT name, salary,
       sum(salary) OVER ()                                   AS payroll,
       round(100.0 * salary / sum(salary) OVER (), 1)       AS pct_of_payroll
FROM employees
WHERE department = 'Engineering'
ORDER BY salary DESC;
```

```text
      name      |  salary   |  payroll  | pct_of_payroll 
----------------+-----------+-----------+----------------
 Marco Greco    | 120000.00 | 460000.00 |           26.1
 Paolo Ricci    |  95000.00 | 460000.00 |           20.7
 Giulia Costa   |  95000.00 | 460000.00 |           20.7
 Nicola Fontana |  78000.00 | 460000.00 |           17.0
 Luca Romano    |  72000.00 | 460000.00 |           15.7
(5 rows)
```

Note that the window saw only the five Engineering rows: `WHERE` ran first. That follows from the evaluation order below.

### 1.3 Where windows sit in the logical evaluation order

A `SELECT` is logically evaluated in this order:

1. `FROM` and joins
2. `WHERE`
3. `GROUP BY` and aggregates
4. `HAVING`
5. **window functions**
6. `SELECT` list projection (aliases come into existence), then `DISTINCT`
7. `ORDER BY`
8. `LIMIT` / `OFFSET` / `FETCH`

Three consequences follow, and most window-function confusion comes from one of them:

* A window only sees rows that survived `WHERE`, `GROUP BY` and `HAVING`. Filtering first and then ranking gives different numbers than ranking first and then filtering.
* You cannot use a window function in `WHERE`, `GROUP BY` or `HAVING`, because those run earlier. To filter on a window result, wrap the query (section 7).
* After `GROUP BY`, the rows a window sees are the *groups*. Window functions may therefore wrap aggregates: `sum(sum(x)) OVER ()` is "the total of the per-group sums".

Revenue per category with the category's share of the total, computed in a single grouped query:

```sql
SELECT c.name AS category,
       sum(oi.quantity * oi.unit_price)                                    AS revenue,
       round(100 * sum(oi.quantity * oi.unit_price)
                 / sum(sum(oi.quantity * oi.unit_price)) OVER (), 1)       AS pct,
       rank() OVER (ORDER BY sum(oi.quantity * oi.unit_price) DESC)        AS rnk
FROM order_items oi
JOIN orders o     USING (order_id)
JOIN products p   USING (product_id)
JOIN categories c ON c.category_id = p.category_id
WHERE o.status <> 'cancelled'
GROUP BY c.name
ORDER BY revenue DESC;
```

```text
  category   | revenue | pct  | rnk 
-------------+---------+------+-----
 Laptops     | 6695.00 | 69.7 |   1
 Kitchen     | 1006.00 | 10.5 |   2
 Audio       |  974.00 | 10.1 |   3
 Accessories |  493.20 |  5.1 |   4
 Books       |  368.43 |  3.8 |   5
 Home        |   70.00 |  0.7 |   6
(6 rows)
```

The inner `sum(...)` is the ordinary aggregate (step 3); the outer `sum(...) OVER ()` runs on the six group rows (step 5). The reverse, an aggregate of a window function such as `sum(rank() OVER (...))`, is not allowed: windows are computed after aggregation, so you need a subquery.

### 1.4 The window function families

| Family | Functions | Need `ORDER BY` in `OVER`? | Use the frame? |
|---|---|---|---|
| Ranking | `row_number`, `rank`, `dense_rank`, `percent_rank`, `cume_dist`, `ntile` | Yes (meaningless without) | No, they always look at the whole partition |
| Offset | `lag`, `lead` | Yes | No, they count rows in the partition |
| Value | `first_value`, `last_value`, `nth_value` | Usually | **Yes** |
| Aggregate | `sum`, `avg`, `count`, `min`, `max`, `string_agg`, `json_agg`, `bool_and`, ... | Optional | **Yes** |

Every ordinary aggregate (built-in or user-defined) becomes a window function by adding `OVER`. Ordered-set aggregates (`percentile_cont ... WITHIN GROUP`) cannot be used as window functions in PostgreSQL; MariaDB is an exception (section 8.8).

## 2. PARTITION BY, ORDER BY and the default frame

### 2.1 PARTITION BY

`PARTITION BY` takes any expressions, not only columns. Each distinct combination is an independent window. Here two counts over different partitions sit side by side in one `SELECT`: orders per customer, and orders per customer split by whether the order is still open (`paid`/`pending`) or not:

```sql
SELECT order_id, customer_id, status,
       count(*) OVER (PARTITION BY customer_id)                              AS orders_of_customer,
       count(*) OVER (PARTITION BY customer_id, status IN ('paid','pending')) AS same_openness
FROM orders
WHERE customer_id IN (1, 2)
ORDER BY customer_id, order_id;
```

```text
 order_id | customer_id |  status   | orders_of_customer | same_openness 
----------+-------------+-----------+--------------------+---------------
        1 |           1 | delivered |                  4 |             3
        3 |           1 | delivered |                  4 |             3
       10 |           1 | delivered |                  4 |             3
       18 |           1 | pending   |                  4 |             1
        2 |           2 | delivered |                  3 |             2
        7 |           2 | delivered |                  3 |             2
       15 |           2 | paid      |                  3 |             1
(7 rows)
```

NULLs in partition expressions form one partition together, exactly as `GROUP BY` treats them.

### 2.2 ORDER BY inside OVER

`ORDER BY` inside `OVER` orders rows *for the window computation only*; it says nothing about the order of the output. The final `ORDER BY` of the query is separate, and without one the output order is unspecified even if it often happens to follow the last window's sort.

```sql
SELECT order_id, ordered_at::date AS day,
       row_number() OVER (ORDER BY ordered_at)      AS seq_oldest_first,
       row_number() OVER (ORDER BY ordered_at DESC) AS seq_newest_first
FROM orders
WHERE customer_id = 1
ORDER BY order_id;
```

```text
 order_id |    day     | seq_oldest_first | seq_newest_first 
----------+------------+------------------+------------------
        1 | 2026-01-05 |                1 |                4
        3 | 2026-02-02 |                2 |                3
       10 | 2026-06-01 |                3 |                2
       18 | 2026-11-20 |                4 |                1
(4 rows)
```

Window `ORDER BY` accepts everything the query-level `ORDER BY` accepts: `ASC`/`DESC`, `NULLS FIRST`/`NULLS LAST` (PostgreSQL, SQLite; not MySQL/MariaDB), expressions, `COLLATE`. It does not accept output column aliases or positional numbers: `OVER (ORDER BY 2)` orders by the constant 2.

### 2.3 The default frame, and why it surprises people

As soon as a window has `ORDER BY`, aggregate and value functions stop seeing the whole partition. The standard default frame becomes:

```
RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
```

"From the start of the partition to the current row **and all its peers**". Peers are rows with equal `ORDER BY` values. Without `ORDER BY` every row is a peer of every other row, which is why `OVER (PARTITION BY d)` sees the whole partition. Two surprises fall out of this definition.

**Surprise 1: running totals jump on ties.** The `employees` table has two salaries of 95000 and two of 52000:

```sql
SELECT name, salary,
       sum(salary) OVER (ORDER BY salary)                    AS default_frame,
       sum(salary) OVER (ORDER BY salary
                         ROWS BETWEEN UNBOUNDED PRECEDING
                                  AND CURRENT ROW)           AS rows_frame,
       sum(salary) OVER (ORDER BY salary, employee_id)       AS unique_order
FROM employees
ORDER BY salary, employee_id;
```

```text
      name      |  salary   | default_frame | rows_frame | unique_order 
----------------+-----------+---------------+------------+--------------
 Davide Moretti |  52000.00 |     104000.00 |   52000.00 |     52000.00
 Sara Lombardi  |  52000.00 |     104000.00 |  104000.00 |    104000.00
 Matteo Galli   |  61000.00 |     165000.00 |  165000.00 |    165000.00
 Anna Marino    |  68000.00 |     233000.00 |  233000.00 |    233000.00
 Elena Bruno    |  70000.00 |     303000.00 |  303000.00 |    303000.00
 Luca Romano    |  72000.00 |     375000.00 |  375000.00 |    375000.00
 Nicola Fontana |  78000.00 |     453000.00 |  453000.00 |    453000.00
 Paolo Ricci    |  95000.00 |     643000.00 |  548000.00 |    548000.00
 Giulia Costa   |  95000.00 |     643000.00 |  643000.00 |    643000.00
 Laura Ferri    | 105000.00 |     748000.00 |  748000.00 |    748000.00
 Marco Greco    | 120000.00 |     868000.00 |  868000.00 |    868000.00
 Sofia Conti    | 150000.00 |    1018000.00 | 1018000.00 |   1018000.00
(12 rows)
```

Davide and Sara are peers, so with the default `RANGE` frame both rows already include both salaries (104000). `ROWS` counts physical rows, so it produces a strictly row-by-row running total; but which of the two tied rows comes first is then arbitrary, and could change between executions. The robust fix is the third column: make the `ORDER BY` unique with a tie-breaker. Then `RANGE` and `ROWS` agree, and the result is deterministic.

**Surprise 2: `last_value` returns the current row.** People expect `last_value(x) OVER (ORDER BY ...)` to return the last value of the partition. With the default frame the frame *ends at the current row* (plus peers), so `last_value` returns the current row's value or that of its last peer:

```sql
SELECT name, department, salary,
       first_value(name) OVER w_default AS lowest_paid,
       last_value(name)  OVER w_default AS last_default,
       last_value(name)  OVER (PARTITION BY department ORDER BY salary
                               ROWS BETWEEN UNBOUNDED PRECEDING
                                        AND UNBOUNDED FOLLOWING) AS highest_paid
FROM employees
WHERE department IN ('Engineering', 'Support')
WINDOW w_default AS (PARTITION BY department ORDER BY salary)
ORDER BY department, salary;
```

```text
      name      | department  |  salary   |  lowest_paid   |  last_default  | highest_paid 
----------------+-------------+-----------+----------------+----------------+--------------
 Luca Romano    | Engineering |  72000.00 | Luca Romano    | Luca Romano    | Marco Greco
 Nicola Fontana | Engineering |  78000.00 | Luca Romano    | Nicola Fontana | Marco Greco
 Paolo Ricci    | Engineering |  95000.00 | Luca Romano    | Giulia Costa   | Marco Greco
 Giulia Costa   | Engineering |  95000.00 | Luca Romano    | Giulia Costa   | Marco Greco
 Marco Greco    | Engineering | 120000.00 | Luca Romano    | Marco Greco    | Marco Greco
 Davide Moretti | Support     |  52000.00 | Davide Moretti | Sara Lombardi  | Elena Bruno
 Sara Lombardi  | Support     |  52000.00 | Davide Moretti | Sara Lombardi  | Elena Bruno
 Elena Bruno    | Support     |  70000.00 | Davide Moretti | Elena Bruno    | Elena Bruno
(8 rows)
```

Look at Paolo and Giulia (both 95000): `last_default` is `Giulia Costa` for both, because they are peers and the frame extends to the last peer. To get the true last value, use a frame that runs to `UNBOUNDED FOLLOWING`, or (simpler and cheaper) use `first_value` with the order reversed.

The defaults in one table:

| `OVER (...)` contains | Default frame | Aggregate / `first_value` / `last_value` sees |
|---|---|---|
| nothing, or only `PARTITION BY` | `RANGE BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` (all rows are peers) | the whole partition |
| `ORDER BY` | `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` | partition start up to the current row and its peers |
| `ORDER BY` + explicit frame | the explicit frame | exactly that frame |

All four engines in this guide follow this standard default. Ranking functions, `lag` and `lead` ignore the frame entirely.

## 3. Frames: ROWS, RANGE, GROUPS, EXCLUDE and named windows

### 3.1 Frame syntax

```
{ ROWS | RANGE | GROUPS } frame_start [ frame_exclusion ]
{ ROWS | RANGE | GROUPS } BETWEEN frame_start AND frame_end [ frame_exclusion ]

frame_start / frame_end:
    UNBOUNDED PRECEDING | offset PRECEDING | CURRENT ROW | offset FOLLOWING | UNBOUNDED FOLLOWING

frame_exclusion:
    EXCLUDE CURRENT ROW | EXCLUDE GROUP | EXCLUDE TIES | EXCLUDE NO OTHERS
```

The short form `ROWS 2 PRECEDING` means `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW`. The start may not come after the end (`BETWEEN CURRENT ROW AND 1 PRECEDING` is an error), `UNBOUNDED FOLLOWING` cannot be a start and `UNBOUNDED PRECEDING` cannot be an end.

The three frame units differ in what "offset" counts:

| Unit | Offset counts | `CURRENT ROW` means | Needs |
|---|---|---|---|
| `ROWS` | physical rows | exactly the current row | nothing |
| `RANGE` | distance in the value of the single `ORDER BY` key | the current row and all its peers | for a non-zero offset: exactly one `ORDER BY` column of a numeric, date/time or interval type |
| `GROUPS` | peer groups (sets of rows with equal `ORDER BY` values) | the current row's peer group | `ORDER BY` |

### 3.2 ROWS, RANGE and GROUPS side by side

The same "one step back, current, one step forward" frame with the three units, on the salaries (ties at 52000 and 95000):

```sql
SELECT name, salary,
       sum(salary) OVER (ORDER BY salary ROWS   BETWEEN 1 PRECEDING AND 1 FOLLOWING)    AS rows_1,
       sum(salary) OVER (ORDER BY salary GROUPS BETWEEN 1 PRECEDING AND 1 FOLLOWING)    AS groups_1,
       sum(salary) OVER (ORDER BY salary RANGE  BETWEEN 10000 PRECEDING AND 10000 FOLLOWING) AS range_10k
FROM employees
ORDER BY salary, employee_id;
```

```text
      name      |  salary   |  rows_1   | groups_1  | range_10k 
----------------+-----------+-----------+-----------+-----------
 Davide Moretti |  52000.00 | 165000.00 | 165000.00 | 165000.00
 Sara Lombardi  |  52000.00 | 104000.00 | 165000.00 | 165000.00
 Matteo Galli   |  61000.00 | 181000.00 | 233000.00 | 303000.00
 Anna Marino    |  68000.00 | 199000.00 | 199000.00 | 349000.00
 Elena Bruno    |  70000.00 | 210000.00 | 210000.00 | 349000.00
 Luca Romano    |  72000.00 | 220000.00 | 220000.00 | 288000.00
 Nicola Fontana |  78000.00 | 245000.00 | 340000.00 | 288000.00
 Paolo Ricci    |  95000.00 | 295000.00 | 373000.00 | 295000.00
 Giulia Costa   |  95000.00 | 268000.00 | 373000.00 | 295000.00
 Laura Ferri    | 105000.00 | 320000.00 | 415000.00 | 295000.00
 Marco Greco    | 120000.00 | 375000.00 | 375000.00 | 120000.00
 Sofia Conti    | 150000.00 | 270000.00 | 270000.00 | 150000.00
(12 rows)
```

How to read the row for Matteo Galli (61000):

* `rows_1`: the physical neighbours, one of the two 52000 rows and Anna (68000): 52000 + 61000 + 68000 = 181000. Which 52000 row is "the previous one" is arbitrary here, but since both have the same salary the sum is the same.
* `groups_1`: the previous peer group (both 52000 rows), his own group, the next group (68000): 104000 + 61000 + 68000 = 233000.
* `range_10k`: every salary within 51000..71000: 52000 + 52000 + 61000 + 68000 + 70000 = 303000.

Now look at the two tied rows at the top. Davide's `rows_1` is 165000 (Sara + Davide + Matteo) and Sara's is 104000 (only Sara + Davide): inside the window sort, Sara happened to come *before* Davide, the opposite of the output order. That is the arbitrary tie order of `ROWS` made visible. `GROUPS` and `RANGE` give tied rows identical values by construction.

### 3.3 RANGE with date and interval offsets

`RANGE` shines with time: "the orders of the last 30 days" is a value distance, not a row count, and it stays correct when days have zero or many orders. In PostgreSQL the offset of a `timestamptz` key is an `interval`:

```sql
SELECT order_id, ordered_at::date AS day,
       count(*) OVER last_30d    AS orders_last_30d,
       array_agg(order_id) OVER last_30d AS which
FROM orders
WINDOW last_30d AS (ORDER BY ordered_at
                    RANGE BETWEEN INTERVAL '30 days' PRECEDING AND CURRENT ROW)
ORDER BY ordered_at
LIMIT 8;
```

```text
 order_id |    day     | orders_last_30d |  which  
----------+------------+-----------------+---------
        1 | 2026-01-05 |               1 | {1}
        2 | 2026-01-17 |               2 | {1,2}
        3 | 2026-02-02 |               3 | {1,2,3}
        4 | 2026-02-14 |               3 | {2,3,4}
        5 | 2026-03-01 |               3 | {3,4,5}
        6 | 2026-03-22 |               2 | {5,6}
        7 | 2026-04-10 |               2 | {6,7}
        8 | 2026-04-28 |               2 | {7,8}
(8 rows)
```

MySQL 8.4 accepts `INTERVAL n unit` offsets on date/time keys:

```sql
SELECT order_id, DATE(ordered_at) AS day,
       COUNT(*) OVER (ORDER BY ordered_at
                      RANGE BETWEEN INTERVAL 30 DAY PRECEDING AND CURRENT ROW) AS orders_last_30d
FROM orders
ORDER BY ordered_at
LIMIT 4;
```

```text
+----------+------------+-----------------+
| order_id | day        | orders_last_30d |
+----------+------------+-----------------+
|        1 | 2026-01-05 |               1 |
|        2 | 2026-01-17 |               2 |
|        3 | 2026-02-02 |               3 |
|        4 | 2026-02-14 |               3 |
+----------+------------+-----------------+
```

MariaDB 11.4 allows `RANGE` offsets only on numeric keys, and SQLite only numeric as well. Convert the time to a number first: days since an epoch with `TO_DAYS()` in MariaDB, `julianday()` in SQLite:

```sql
SELECT order_id, DATE(ordered_at) AS day,
       COUNT(*) OVER (ORDER BY TO_DAYS(ordered_at)
                      RANGE BETWEEN 30 PRECEDING AND CURRENT ROW) AS orders_last_30d
FROM orders
ORDER BY ordered_at
LIMIT 4;
```

```text
+----------+------------+-----------------+
| order_id | day        | orders_last_30d |
+----------+------------+-----------------+
|        1 | 2026-01-05 |               1 |
|        2 | 2026-01-17 |               2 |
|        3 | 2026-02-02 |               3 |
|        4 | 2026-02-14 |               3 |
+----------+------------+-----------------+
```

```sql
SELECT order_id, date(ordered_at) AS day,
       count(*) OVER (ORDER BY julianday(ordered_at)
                      RANGE BETWEEN 30 PRECEDING AND CURRENT ROW) AS orders_last_30d
FROM orders
ORDER BY ordered_at
LIMIT 4;
```

```text
╭──────────┬────────────┬─────────────────╮
│ order_id │    day     │ orders_last_30d │
╞══════════╪════════════╪═════════════════╡
│        1 │ 2026-01-05 │               1 │
│        2 │ 2026-01-17 │               2 │
│        3 │ 2026-02-02 │               3 │
│        4 │ 2026-02-14 │               3 │
╰──────────┴────────────┴─────────────────╯
```

The results agree here, but the definitions are not identical: the MariaDB version compares whole calendar days (`TO_DAYS` drops the time), while PostgreSQL, MySQL and the `julianday()` version measure exact elapsed time, so an order at 23:00 thirty days earlier is in one window and not in the other. Choose deliberately.

### 3.4 GROUPS

`GROUPS` (SQL:2011) counts peer groups. It is the right unit for "this value and the previous distinct value", whatever the number of rows per value. Average salary of the current salary level and the one below it:

```sql
SELECT DISTINCT salary,
       avg(salary) OVER (ORDER BY salary GROUPS 1 PRECEDING)::int AS avg_this_and_prev_level,
       count(*)    OVER (ORDER BY salary GROUPS 1 PRECEDING)      AS rows_in_frame
FROM employees
ORDER BY salary;
```

```text
  salary   | avg_this_and_prev_level | rows_in_frame 
-----------+-------------------------+---------------
  52000.00 |                   52000 |             2
  61000.00 |                   55000 |             3
  68000.00 |                   64500 |             2
  70000.00 |                   69000 |             2
  72000.00 |                   71000 |             2
  78000.00 |                   75000 |             2
  95000.00 |                   89333 |             3
 105000.00 |                   98333 |             3
 120000.00 |                  112500 |             2
 150000.00 |                  135000 |             2
(10 rows)
```

Support: PostgreSQL 11+ and SQLite 3.28+. MySQL 8.4 and MariaDB 11.4 reject `GROUPS`.

### 3.5 EXCLUDE

A frame exclusion removes rows from the frame after it has been determined:

| Clause | Removes |
|---|---|
| `EXCLUDE NO OTHERS` | nothing (default) |
| `EXCLUDE CURRENT ROW` | the current row |
| `EXCLUDE GROUP` | the current row and all its peers |
| `EXCLUDE TIES` | the peers of the current row, but not the row itself |

The typical use is comparing each row with "everyone else". Average salary of the *other* members of the department, and of colleagues paid differently:

```sql
SELECT name, department, salary,
       round(avg(salary) OVER (PARTITION BY department ORDER BY salary
                               ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
                               EXCLUDE CURRENT ROW)) AS avg_of_others,
       count(*) OVER (PARTITION BY department ORDER BY salary
                      RANGE BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
                      EXCLUDE GROUP)                 AS paid_differently
FROM employees
WHERE department IN ('Engineering', 'Support')
ORDER BY department, salary;
```

```text
      name      | department  |  salary   | avg_of_others | paid_differently 
----------------+-------------+-----------+---------------+------------------
 Luca Romano    | Engineering |  72000.00 |         97000 |                4
 Nicola Fontana | Engineering |  78000.00 |         95500 |                4
 Paolo Ricci    | Engineering |  95000.00 |         91250 |                3
 Giulia Costa   | Engineering |  95000.00 |         91250 |                3
 Marco Greco    | Engineering | 120000.00 |         85000 |                4
 Davide Moretti | Support     |  52000.00 |         61000 |                1
 Sara Lombardi  | Support     |  52000.00 |         61000 |                1
 Elena Bruno    | Support     |  70000.00 |         52000 |                2
(8 rows)
```

Elena (Support) has `paid_differently` = 2 because the two 52000 colleagues are not her peers; Davide gets 1 because his peer Sara is excluded together with himself. Sofia, alone in Management, would get NULL for `avg_of_others` (an empty frame) if she were included.

Support: PostgreSQL 11+ and SQLite 3.28+. MySQL 8.4 answers `This version of MySQL doesn't yet support 'EXCLUDE'`, MariaDB 11.4 `Frame exclusion is not supported yet`. Without `EXCLUDE`, subtract the current row yourself: `(sum(x) OVER w - x) / (count(*) OVER w - 1)`, guarding the division with `NULLIF`.

### 3.6 Named windows: the WINDOW clause

When several functions share a window definition, name it once in a `WINDOW` clause, placed after `HAVING` and before `ORDER BY`:

```sql
SELECT name, department, salary,
       row_number() OVER w      AS rn,
       rank()       OVER (d ORDER BY salary DESC) AS rnk,
       sum(salary)  OVER (w ROWS UNBOUNDED PRECEDING) AS running,
       max(salary)  OVER d      AS dept_max
FROM employees
WHERE department = 'Engineering'
WINDOW d AS (PARTITION BY department),
       w AS (d ORDER BY salary DESC, employee_id)
ORDER BY salary DESC, employee_id;
```

```text
      name      | department  |  salary   | rn | rnk |  running  | dept_max  
----------------+-------------+-----------+----+-----+-----------+-----------
 Marco Greco    | Engineering | 120000.00 |  1 |   1 | 120000.00 | 120000.00
 Paolo Ricci    | Engineering |  95000.00 |  2 |   2 | 215000.00 | 120000.00
 Giulia Costa   | Engineering |  95000.00 |  3 |   2 | 310000.00 | 120000.00
 Nicola Fontana | Engineering |  78000.00 |  4 |   4 | 388000.00 | 120000.00
 Luca Romano    | Engineering |  72000.00 |  5 |   5 | 460000.00 | 120000.00
(5 rows)
```

Rules for building on an existing window, the same in every engine that supports it:

* A new window may copy a named window and **add** to it: `ORDER BY` if the base has none, a frame clause.
* It may not **override** `PARTITION BY` (only the base can have it) or `ORDER BY` (if the base already has one).
* A window that has a frame clause cannot be copied with `(name ...)`; it can only be referenced bare, `OVER name`.

`OVER w` and `OVER (w)` differ slightly: `OVER (w)` copies `w` and so fails if `w` has a frame clause, whereas `OVER w` uses it as is. Functions that use windows with identical definitions are computed in a single pass, named or not, so naming is about readability, not speed.

Breaking the copy rules gives a clear error:

```sql
SELECT sum(salary) OVER (w PARTITION BY manager_id)
FROM employees
WINDOW w AS (PARTITION BY department);
```

```text
ERROR:  cannot override PARTITION BY clause of window "w"
LINE 1: SELECT sum(salary) OVER (w PARTITION BY manager_id)
                                ^
```

All four engines support the `WINDOW` clause (MySQL 8.0+, MariaDB 10.2+, SQLite 3.28+).

## 4. Ranking and distribution functions

### 4.1 row_number, rank, dense_rank

The three ranking functions differ only in how they treat peers (rows with equal `ORDER BY` values):

```sql
SELECT name, salary,
       row_number() OVER (ORDER BY salary DESC) AS row_number,
       rank()       OVER (ORDER BY salary DESC) AS rank,
       dense_rank() OVER (ORDER BY salary DESC) AS dense_rank
FROM employees
ORDER BY salary DESC, name;
```

```text
      name      |  salary   | row_number | rank | dense_rank 
----------------+-----------+------------+------+------------
 Sofia Conti    | 150000.00 |          1 |    1 |          1
 Marco Greco    | 120000.00 |          2 |    2 |          2
 Laura Ferri    | 105000.00 |          3 |    3 |          3
 Giulia Costa   |  95000.00 |          5 |    4 |          4
 Paolo Ricci    |  95000.00 |          4 |    4 |          4
 Nicola Fontana |  78000.00 |          6 |    6 |          5
 Luca Romano    |  72000.00 |          7 |    7 |          6
 Elena Bruno    |  70000.00 |          8 |    8 |          7
 Anna Marino    |  68000.00 |          9 |    9 |          8
 Matteo Galli   |  61000.00 |         10 |   10 |          9
 Davide Moretti |  52000.00 |         11 |   11 |         10
 Sara Lombardi  |  52000.00 |         12 |   11 |         10
(12 rows)
```

| Function | Peers get | After a tie of k rows the next value | Typical use |
|---|---|---|---|
| `row_number()` | different, arbitrary numbers | continues by 1 | pick exactly one row; pagination; deduplication |
| `rank()` | the same number | jumps by k ("Olympic" ranking: 1, 2, 2, 4) | competition ranking, "top 3 including ties" |
| `dense_rank()` | the same number | continues by 1 (1, 2, 2, 3) | "the 3 highest distinct values" |

`row_number()` over a non-unique ordering is **non-deterministic**. In this run Paolo got 4 and Giulia 5 (the output is sorted by name, so Giulia is printed first), but they could swap numbers between two runs, after an `ANALYZE`, or with a different plan. Whenever you use `row_number()` to choose rows, add a unique tie-breaker (`ORDER BY salary DESC, employee_id`).

All three take no arguments and ignore the frame. Without `ORDER BY` in the window, every row is a peer of every other, so `rank()` and `dense_rank()` return 1 everywhere and `row_number()` numbers rows in arbitrary order.

### 4.2 Ranking within partitions

Salary rank inside each department, plus the gap to the department's top earner:

```sql
SELECT department, name, salary,
       dense_rank() OVER w                       AS rank_in_dept,
       first_value(salary) OVER w - salary       AS gap_to_top
FROM employees
WINDOW w AS (PARTITION BY department ORDER BY salary DESC)
ORDER BY department, rank_in_dept, name;
```

```text
 department  |      name      |  salary   | rank_in_dept | gap_to_top 
-------------+----------------+-----------+--------------+------------
 Engineering | Marco Greco    | 120000.00 |            1 |       0.00
 Engineering | Giulia Costa   |  95000.00 |            2 |   25000.00
 Engineering | Paolo Ricci    |  95000.00 |            2 |   25000.00
 Engineering | Nicola Fontana |  78000.00 |            3 |   42000.00
 Engineering | Luca Romano    |  72000.00 |            4 |   48000.00
 Management  | Sofia Conti    | 150000.00 |            1 |       0.00
 Sales       | Laura Ferri    | 105000.00 |            1 |       0.00
 Sales       | Anna Marino    |  68000.00 |            2 |   37000.00
 Sales       | Matteo Galli   |  61000.00 |            3 |   44000.00
 Support     | Elena Bruno    |  70000.00 |            1 |       0.00
 Support     | Davide Moretti |  52000.00 |            2 |   18000.00
 Support     | Sara Lombardi  |  52000.00 |            2 |   18000.00
(12 rows)
```

`first_value` is safe with the default frame because the first row of the frame is always the first row of the partition.

### 4.3 percent_rank, cume_dist

The two relative-rank functions answer "where does this row stand, from 0 to 1":

* `percent_rank()` = (rank - 1) / (rows in partition - 1). The first row is always 0, the last (if unique) is 1. A one-row partition gives 0.
* `cume_dist()` = (rows ordered before or peer with the current row) / (rows in partition). Always greater than 0, the last row is 1. It is the empirical cumulative distribution function: "the fraction of employees earning this much or less".

```sql
SELECT name, salary,
       rank()                                  OVER w AS rnk,
       round(percent_rank() OVER w::numeric, 3)       AS pct_rank,
       round(cume_dist()    OVER w::numeric, 3)       AS cume_dist
FROM employees
WINDOW w AS (ORDER BY salary)
ORDER BY salary, name;
```

```text
      name      |  salary   | rnk | pct_rank | cume_dist 
----------------+-----------+-----+----------+-----------
 Davide Moretti |  52000.00 |   1 |    0.000 |     0.167
 Sara Lombardi  |  52000.00 |   1 |    0.000 |     0.167
 Matteo Galli   |  61000.00 |   3 |    0.182 |     0.250
 Anna Marino    |  68000.00 |   4 |    0.273 |     0.333
 Elena Bruno    |  70000.00 |   5 |    0.364 |     0.417
 Luca Romano    |  72000.00 |   6 |    0.455 |     0.500
 Nicola Fontana |  78000.00 |   7 |    0.545 |     0.583
 Giulia Costa   |  95000.00 |   8 |    0.636 |     0.750
 Paolo Ricci    |  95000.00 |   8 |    0.636 |     0.750
 Laura Ferri    | 105000.00 |  10 |    0.818 |     0.833
 Marco Greco    | 120000.00 |  11 |    0.909 |     0.917
 Sofia Conti    | 150000.00 |  12 |    1.000 |     1.000
(12 rows)
```

Both return `double precision`; the cast to `numeric` is only so that `round(x, 3)` applies (PostgreSQL has no two-argument `round` for floating point). `percent_rank() OVER w::numeric` parses as `(percent_rank() OVER w)::numeric`.

Peers matter: Davide and Sara both have `cume_dist` 0.167 (2 of 12 earn 52000 or less), not 0.083 and 0.167.

### 4.4 ntile

`ntile(n)` splits the ordered partition into `n` buckets numbered 1..n, as equal in size as possible. When the row count is not divisible by `n`, the **first** buckets get one extra row. Twelve employees into five salary bands gives sizes 3, 3, 2, 2, 2:

```sql
SELECT name, salary,
       ntile(5) OVER (ORDER BY salary DESC, employee_id) AS band,
       ntile(4) OVER (ORDER BY salary DESC, employee_id) AS quartile
FROM employees
ORDER BY salary DESC, employee_id;
```

```text
      name      |  salary   | band | quartile 
----------------+-----------+------+----------
 Sofia Conti    | 150000.00 |    1 |        1
 Marco Greco    | 120000.00 |    1 |        1
 Laura Ferri    | 105000.00 |    1 |        1
 Paolo Ricci    |  95000.00 |    2 |        2
 Giulia Costa   |  95000.00 |    2 |        2
 Nicola Fontana |  78000.00 |    2 |        2
 Luca Romano    |  72000.00 |    3 |        3
 Elena Bruno    |  70000.00 |    3 |        3
 Anna Marino    |  68000.00 |    4 |        3
 Matteo Galli   |  61000.00 |    4 |        4
 Davide Moretti |  52000.00 |    5 |        4
 Sara Lombardi  |  52000.00 |    5 |        4
(12 rows)
```

`ntile` only counts rows; it ignores ties. Here the tied pairs happened to land in the same bucket, but nothing guarantees it: with `ntile(4)` a bucket boundary falls between Anna and Matteo, and had it fallen between Paolo and Giulia they would have been split. If equal values must share a bucket, compute buckets from `percent_rank()` or `cume_dist()` instead (for example `ceil(cume_dist() OVER w * 4)` gives quartiles that respect ties), or use `width_bucket()` for value-based (not count-based) bands.

### 4.5 Hypothetical ranks

"What rank would a salary of 90000 have?" is not a window function but a *hypothetical-set aggregate*, the `WITHIN GROUP` form of the same functions. It is covered with the other ordered-set aggregates in [Aggregation and grouping](04-aggregation-and-grouping.md); for completeness:

```sql
SELECT rank(90000)         WITHIN GROUP (ORDER BY salary DESC) AS would_rank,
       percent_rank(90000) WITHIN GROUP (ORDER BY salary)      AS pct_rank
FROM employees;
```

```text
 would_rank |      pct_rank      
------------+--------------------
          6 | 0.5833333333333334
(1 row)
```

PostgreSQL and Oracle support these; MySQL, MariaDB and SQLite do not.

## 5. Offset and value functions

### 5.1 lag and lead

`lag(expr [, offset [, default]])` returns `expr` evaluated on the row `offset` rows *before* the current row in the partition (default offset 1); `lead` looks *after*. When that row does not exist, the result is `default` (NULL if omitted). Both ignore the frame: they always count rows within the partition.

Customer order sequences: for each order, the customer's previous order date, the days elapsed since then, and the next order:

```sql
SELECT customer_id, order_id, ordered_at::date AS day,
       lag(ordered_at::date)  OVER w                               AS prev_day,
       ordered_at::date - lag(ordered_at::date) OVER w             AS days_since_prev,
       lead(order_id, 1, 0)   OVER w                               AS next_order_or_0,
       row_number()           OVER w                               AS nth_order
FROM orders
WHERE customer_id IN (1, 2, 6)
WINDOW w AS (PARTITION BY customer_id ORDER BY ordered_at)
ORDER BY customer_id, ordered_at;
```

```text
 customer_id | order_id |    day     |  prev_day  | days_since_prev | next_order_or_0 | nth_order 
-------------+----------+------------+------------+-----------------+-----------------+-----------
           1 |        1 | 2026-01-05 | (null)     |          (null) |               3 |         1
           1 |        3 | 2026-02-02 | 2026-01-05 |              28 |              10 |         2
           1 |       10 | 2026-06-01 | 2026-02-02 |             119 |              18 |         3
           1 |       18 | 2026-11-20 | 2026-06-01 |             172 |               0 |         4
           2 |        2 | 2026-01-17 | (null)     |          (null) |               7 |         1
           2 |        7 | 2026-04-10 | 2026-01-17 |              83 |              15 |         2
           2 |       15 | 2026-09-09 | 2026-04-10 |             152 |               0 |         3
           6 |        8 | 2026-04-28 | (null)     |          (null) |              14 |         1
           6 |       14 | 2026-08-21 | 2026-04-28 |             115 |               0 |         2
(9 rows)
```

The default must be type-compatible with `expr` (`lead(order_id, 1, 'none')` fails because `'none'` is not an integer). The offset may be any expression evaluated per row, but it must not be negative.

Comparing a row with the one two steps back, and a one-line "was the last value higher or lower":

```sql
SELECT order_id, ordered_at::date AS day, total,
       lag(total, 2) OVER (ORDER BY ordered_at) AS two_orders_ago,
       CASE sign(total - lag(total) OVER (ORDER BY ordered_at))
            WHEN 1 THEN 'up' WHEN -1 THEN 'down' WHEN 0 THEN 'same' END AS trend
FROM (SELECT o.order_id, o.ordered_at, sum(oi.quantity * oi.unit_price) AS total
      FROM orders o JOIN order_items oi USING (order_id)
      GROUP BY o.order_id) t
ORDER BY ordered_at
LIMIT 6;
```

```text
 order_id |    day     |  total  | two_orders_ago | trend  
----------+------------+---------+----------------+--------
        1 | 2026-01-05 | 1328.90 |         (null) | (null)
        2 | 2026-01-17 |  134.97 |         (null) | down
        3 | 2026-02-02 |  180.00 |        1328.90 | up
        4 | 2026-02-14 | 2199.00 |         134.97 | up
        5 | 2026-03-01 |  292.50 |         180.00 | down
        6 | 2026-03-22 |  517.00 |        2199.00 | up
(6 rows)
```

`lag`/`lead` with a NULL value in the source row return NULL: they return *the value of that row*, not "the previous non-NULL value". For the latter you need `IGNORE NULLS` (5.4).

### 5.2 first_value, last_value, nth_value

These return `expr` evaluated at the first, last, or n-th row **of the frame**, so the frame matters (section 2.3). With an unbounded frame they are partition-wide:

```sql
SELECT department, name, salary,
       first_value(name)    OVER w AS top_earner,
       nth_value(name, 2)   OVER w AS second,
       last_value(name)     OVER w AS lowest_earner
FROM employees
WHERE department IN ('Engineering', 'Sales')
WINDOW w AS (PARTITION BY department ORDER BY salary DESC, employee_id
             ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
ORDER BY department, salary DESC, employee_id;
```

```text
 department  |      name      |  salary   | top_earner  |   second    | lowest_earner 
-------------+----------------+-----------+-------------+-------------+---------------
 Engineering | Marco Greco    | 120000.00 | Marco Greco | Paolo Ricci | Luca Romano
 Engineering | Paolo Ricci    |  95000.00 | Marco Greco | Paolo Ricci | Luca Romano
 Engineering | Giulia Costa   |  95000.00 | Marco Greco | Paolo Ricci | Luca Romano
 Engineering | Nicola Fontana |  78000.00 | Marco Greco | Paolo Ricci | Luca Romano
 Engineering | Luca Romano    |  72000.00 | Marco Greco | Paolo Ricci | Luca Romano
 Sales       | Laura Ferri    | 105000.00 | Laura Ferri | Anna Marino | Matteo Galli
 Sales       | Anna Marino    |  68000.00 | Laura Ferri | Anna Marino | Matteo Galli
 Sales       | Matteo Galli   |  61000.00 | Laura Ferri | Anna Marino | Matteo Galli
(8 rows)
```

With the default frame, `nth_value(x, 2)` is NULL on the first row because the frame has only one row there:

```sql
SELECT name, salary,
       nth_value(name, 2) OVER (ORDER BY salary DESC, employee_id) AS second_so_far
FROM employees
ORDER BY salary DESC, employee_id
LIMIT 3;
```

```text
    name     |  salary   | second_so_far 
-------------+-----------+---------------
 Sofia Conti | 150000.00 | (null)
 Marco Greco | 120000.00 | Marco Greco
 Laura Ferri | 105000.00 | Marco Greco
(3 rows)
```

The standard also defines `nth_value(x, n) FROM LAST` (count from the end of the frame). Oracle supports it; PostgreSQL 19, MySQL, MariaDB and SQLite do not. Reverse the `ORDER BY` instead.

### 5.3 Which value from the first row: first_value or a join?

A frequent need is "the first order of each customer, next to every order". `first_value` keeps it in one scan:

```sql
SELECT customer_id, order_id, ordered_at::date AS day,
       first_value(ordered_at::date) OVER (PARTITION BY customer_id ORDER BY ordered_at) AS first_order_day,
       ordered_at::date
         - first_value(ordered_at::date) OVER (PARTITION BY customer_id ORDER BY ordered_at) AS customer_age_days
FROM orders
WHERE customer_id IN (1, 2)
ORDER BY customer_id, ordered_at;
```

```text
 customer_id | order_id |    day     | first_order_day | customer_age_days 
-------------+----------+------------+-----------------+-------------------
           1 |        1 | 2026-01-05 | 2026-01-05      |                 0
           1 |        3 | 2026-02-02 | 2026-01-05      |                28
           1 |       10 | 2026-06-01 | 2026-01-05      |               147
           1 |       18 | 2026-11-20 | 2026-01-05      |               319
           2 |        2 | 2026-01-17 | 2026-01-17      |                 0
           2 |        7 | 2026-04-10 | 2026-01-17      |                83
           2 |       15 | 2026-09-09 | 2026-01-17      |               235
(7 rows)
```

`min(ordered_at) OVER (PARTITION BY customer_id)` would give the same date; `first_value` is the general tool because it returns *any* column of the first row (here it could be the first order's id or status), not only the extreme value of the sorted column.

### 5.4 IGNORE NULLS

SQL:2011 defines a null treatment clause for `lag`, `lead`, `first_value`, `last_value` and `nth_value`: `RESPECT NULLS` (the default) or `IGNORE NULLS`, which skips rows where `expr` is NULL. **PostgreSQL 19 supports it** (new in 19); Oracle and SQL Server 2022+ do too; MySQL 8.4, MariaDB 11.4 and SQLite do not.

The classic use is filling gaps ("last observation carried forward"). A small sensor table with missing readings:

```sql
CREATE TABLE readings (sensor text, ts int, temp numeric);
INSERT INTO readings VALUES
 ('a', 1, 20.5), ('a', 2, NULL), ('a', 3, NULL), ('a', 4, 21.0), ('a', 5, NULL),
 ('b', 1, NULL), ('b', 2, 18.0), ('b', 3, NULL);

SELECT sensor, ts, temp,
       lag(temp)  IGNORE NULLS OVER w                         AS prev_known,
       lead(temp) IGNORE NULLS OVER w                         AS next_known,
       coalesce(temp, last_value(temp) IGNORE NULLS OVER w)   AS filled_forward,
       first_value(temp) IGNORE NULLS OVER (PARTITION BY sensor ORDER BY ts
           ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS first_known
FROM readings
WINDOW w AS (PARTITION BY sensor ORDER BY ts)
ORDER BY sensor, ts;
```

```text
CREATE TABLE
INSERT 0 8
 sensor | ts |  temp  | prev_known | next_known | filled_forward | first_known 
--------+----+--------+------------+------------+----------------+-------------
 a      |  1 |   20.5 |     (null) |       21.0 |           20.5 |        20.5
 a      |  2 | (null) |       20.5 |       21.0 |           20.5 |        20.5
 a      |  3 | (null) |       20.5 |       21.0 |           20.5 |        20.5
 a      |  4 |   21.0 |       20.5 |     (null) |           21.0 |        20.5
 a      |  5 | (null) |       21.0 |     (null) |           21.0 |        20.5
 b      |  1 | (null) |     (null) |       18.0 |         (null) |        18.0
 b      |  2 |   18.0 |     (null) |     (null) |           18.0 |        18.0
 b      |  3 | (null) |       18.0 |     (null) |           18.0 |        18.0
(8 rows)
```

`last_value(temp) IGNORE NULLS` with the default frame (start to current row) is exactly "the most recent non-NULL value so far". Note the `coalesce` is redundant here (when `temp` is not NULL it is itself the last non-NULL value), but it documents intent. `IGNORE NULLS` is only accepted on these five functions; `sum(x) IGNORE NULLS OVER ...` gives `aggregate functions do not accept RESPECT/IGNORE NULLS` (aggregates skip NULLs anyway).

**Portable fill-forward without IGNORE NULLS.** `count(temp)` counts only non-NULL values, so a running `count(temp)` stays constant across a run of NULLs and identifies "the group started by the last known value". The first row of each group holds that value:

```sql
SELECT sensor, ts, temp,
       max(temp) OVER (PARTITION BY sensor, grp) AS filled_forward
FROM (SELECT *, count(temp) OVER (PARTITION BY sensor ORDER BY ts) AS grp
      FROM readings) t
ORDER BY sensor, ts;
```

```text
 sensor | ts |  temp  | filled_forward 
--------+----+--------+----------------
 a      |  1 |   20.5 |           20.5
 a      |  2 | (null) |           20.5
 a      |  3 | (null) |           20.5
 a      |  4 |   21.0 |           21.0
 a      |  5 | (null) |           21.0
 b      |  1 | (null) |         (null)
 b      |  2 |   18.0 |           18.0
 b      |  3 | (null) |           18.0
(8 rows)
```

The same query runs unchanged on MySQL, MariaDB and SQLite once the table exists. On SQLite:

```text
╭────────┬────┬──────┬────────────────╮
│ sensor │ ts │ temp │ filled_forward │
╞════════╪════╪══════╪════════════════╡
│ a      │  1 │ 20.5 │           20.5 │
│ a      │  2 │ NULL │           20.5 │
│ a      │  3 │ NULL │           20.5 │
│ a      │  4 │   21 │             21 │
│ a      │  5 │ NULL │             21 │
│ b      │  1 │ NULL │ NULL           │
│ b      │  2 │   18 │             18 │
│ b      │  3 │ NULL │             18 │
╰────────┴────┴──────┴────────────────╯
```

The equivalent syntax in the engines that were not run here:

```sql
-- SQL Server 2025 (not run)
SELECT sensor, ts, temp,
       LAST_VALUE(temp) IGNORE NULLS OVER (PARTITION BY sensor ORDER BY ts
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS filled_forward
FROM readings;

-- Oracle Database 23ai (not run): IGNORE NULLS may also go inside the parentheses
SELECT sensor, ts, temp,
       LAST_VALUE(temp IGNORE NULLS) OVER (PARTITION BY sensor ORDER BY ts) AS filled_forward
FROM readings;
```

## 6. Aggregate functions as window functions

### 6.1 Running totals

A running total is `sum(x) OVER (ORDER BY ...)`. First build monthly revenue (non-cancelled orders), then accumulate it. Because the window runs after `GROUP BY`, one query does both:

```sql
SELECT to_char(o.ordered_at, 'YYYY-MM')                    AS month,
       sum(oi.quantity * oi.unit_price)                    AS revenue,
       sum(sum(oi.quantity * oi.unit_price))
           OVER (ORDER BY to_char(o.ordered_at, 'YYYY-MM')) AS running_total,
       count(DISTINCT o.order_id)                          AS orders
FROM orders o
JOIN order_items oi USING (order_id)
WHERE o.status <> 'cancelled'
GROUP BY month
ORDER BY month;
```

```text
  month  | revenue | running_total | orders 
---------+---------+---------------+--------
 2026-01 | 1463.87 |       1463.87 |      2
 2026-02 |  180.00 |       1643.87 |      1
 2026-03 |  809.50 |       2453.37 |      2
 2026-04 | 1662.80 |       4116.17 |      2
 2026-05 |   79.00 |       4195.17 |      1
 2026-06 | 2327.99 |       6523.16 |      2
 2026-07 |  649.00 |       7172.16 |      1
 2026-08 |  593.97 |       7766.13 |      2
 2026-09 |   45.50 |       7811.63 |      1
 2026-10 |  407.00 |       8218.63 |      1
 2026-11 | 1388.00 |       9606.63 |      1
(11 rows)
```

Each month appears once after grouping, so the `ORDER BY` key is unique and the default `RANGE` frame is fine. PostgreSQL lets `GROUP BY` use the output alias `month`; the window must repeat the expression (or you move the grouping into a CTE, which is usually cleaner; see 9.1).

On MySQL 8.4 only the month formatting changes (`DATE_FORMAT`); MySQL also accepts the alias in `GROUP BY`. `COUNT(DISTINCT ...)` as a plain aggregate works everywhere; only its *windowed* form is unsupported (6.5):

```sql
SELECT DATE_FORMAT(o.ordered_at, '%Y-%m')                    AS month,
       SUM(oi.quantity * oi.unit_price)                      AS revenue,
       SUM(SUM(oi.quantity * oi.unit_price))
           OVER (ORDER BY DATE_FORMAT(o.ordered_at, '%Y-%m')) AS running_total
FROM orders o
JOIN order_items oi USING (order_id)
WHERE o.status <> 'cancelled'
GROUP BY month
ORDER BY month
LIMIT 4;
```

```text
+---------+---------+---------------+
| month   | revenue | running_total |
+---------+---------+---------------+
| 2026-01 | 1463.87 |       1463.87 |
| 2026-02 |  180.00 |       1643.87 |
| 2026-03 |  809.50 |       2453.37 |
| 2026-04 | 1662.80 |       4116.17 |
+---------+---------+---------------+
```

Running totals per partition restart at each boundary: cumulative spend per customer, order by order:

```sql
SELECT o.customer_id, o.order_id, o.ordered_at::date AS day,
       sum(oi.quantity * oi.unit_price) AS order_total,
       sum(sum(oi.quantity * oi.unit_price)) OVER (PARTITION BY o.customer_id
                                                   ORDER BY o.ordered_at) AS lifetime_spend
FROM orders o JOIN order_items oi USING (order_id)
WHERE o.status <> 'cancelled' AND o.customer_id IN (1, 2, 4)
GROUP BY o.order_id
ORDER BY o.customer_id, o.ordered_at;
```

```text
 customer_id | order_id |    day     | order_total | lifetime_spend 
-------------+----------+------------+-------------+----------------
           1 |        1 | 2026-01-05 |     1328.90 |        1328.90
           1 |        3 | 2026-02-02 |      180.00 |        1508.90
           1 |       10 | 2026-06-01 |       39.99 |        1548.89
           1 |       18 | 2026-11-20 |     1388.00 |        2936.89
           2 |        2 | 2026-01-17 |      134.97 |         134.97
           2 |        7 | 2026-04-10 |     1547.80 |        1682.77
           2 |       15 | 2026-09-09 |       45.50 |        1728.27
           4 |        5 | 2026-03-01 |      292.50 |         292.50
           4 |       11 | 2026-06-18 |     2288.00 |        2580.50
(9 rows)
```

(`GROUP BY o.order_id` is enough in PostgreSQL because `order_id` is the primary key of `orders`, so the other `orders` columns are functionally dependent on it.)

### 6.2 Moving averages and moving windows

A 3-month moving average uses a `ROWS` frame of the current and two previous rows. `count(*)` over the same frame shows how many months actually contributed, which you should check, because the first rows of a moving window are averages over fewer points:

```sql
WITH monthly AS (
    SELECT date_trunc('month', o.ordered_at)::date AS month,
           sum(oi.quantity * oi.unit_price)       AS revenue
    FROM orders o JOIN order_items oi USING (order_id)
    WHERE o.status <> 'cancelled'
    GROUP BY 1
)
SELECT month, revenue,
       round(avg(revenue) OVER w3, 2)  AS moving_avg_3m,
       count(*)           OVER w3      AS months_in_window,
       CASE WHEN count(*) OVER w3 = 3 THEN round(avg(revenue) OVER w3, 2) END AS strict_ma_3m,
       min(revenue) OVER w3 AS min_3m,
       max(revenue) OVER w3 AS max_3m
FROM monthly
WINDOW w3 AS (ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)
ORDER BY month;
```

```text
   month    | revenue | moving_avg_3m | months_in_window | strict_ma_3m | min_3m  | max_3m  
------------+---------+---------------+------------------+--------------+---------+---------
 2026-01-01 | 1463.87 |       1463.87 |                1 |       (null) | 1463.87 | 1463.87
 2026-02-01 |  180.00 |        821.94 |                2 |       (null) |  180.00 | 1463.87
 2026-03-01 |  809.50 |        817.79 |                3 |       817.79 |  180.00 | 1463.87
 2026-04-01 | 1662.80 |        884.10 |                3 |       884.10 |  180.00 | 1662.80
 2026-05-01 |   79.00 |        850.43 |                3 |       850.43 |   79.00 | 1662.80
 2026-06-01 | 2327.99 |       1356.60 |                3 |      1356.60 |   79.00 | 2327.99
 2026-07-01 |  649.00 |       1018.66 |                3 |      1018.66 |   79.00 | 2327.99
 2026-08-01 |  593.97 |       1190.32 |                3 |      1190.32 |  593.97 | 2327.99
 2026-09-01 |   45.50 |        429.49 |                3 |       429.49 |   45.50 |  649.00
 2026-10-01 |  407.00 |        348.82 |                3 |       348.82 |   45.50 |  593.97
 2026-11-01 | 1388.00 |        613.50 |                3 |       613.50 |   45.50 | 1388.00
(11 rows)
```

`ROWS 2 PRECEDING` means "the two previous *rows*", which equals "the two previous months" only if no month is missing. If a month can have no data, either left-join a calendar of months first (12.2) or use a `RANGE` frame on a date: `RANGE BETWEEN INTERVAL '2 months' PRECEDING AND CURRENT ROW` is correct even with gaps.

Centered windows look both ways. A 3-point centered moving average of order totals:

```sql
SELECT order_id, total,
       round(avg(total) OVER (ORDER BY order_id ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING), 2) AS centered_avg
FROM (SELECT order_id, sum(quantity * unit_price) AS total
      FROM order_items GROUP BY order_id) t
ORDER BY order_id
LIMIT 5;
```

```text
 order_id |  total  | centered_avg 
----------+---------+--------------
        1 | 1328.90 |       731.94
        2 |  134.97 |       547.96
        3 |  180.00 |       837.99
        4 | 2199.00 |       890.50
        5 |  292.50 |      1002.83
(5 rows)
```

### 6.3 Percent of total and ratios within a group

Share of each product in its category's revenue, and of the category in the grand total, in one query:

```sql
SELECT c.name AS category, p.name AS product,
       sum(oi.quantity * oi.unit_price) AS revenue,
       round(100 * sum(oi.quantity * oi.unit_price)
                 / sum(sum(oi.quantity * oi.unit_price)) OVER (PARTITION BY c.name), 1) AS pct_of_category,
       round(100 * sum(oi.quantity * oi.unit_price)
                 / sum(sum(oi.quantity * oi.unit_price)) OVER (), 1)                    AS pct_of_total
FROM order_items oi
JOIN orders o     USING (order_id)
JOIN products p   USING (product_id)
JOIN categories c ON c.category_id = p.category_id
WHERE o.status <> 'cancelled' AND c.name IN ('Accessories', 'Books', 'Audio')
GROUP BY c.name, p.name
ORDER BY category, revenue DESC;
```

```text
  category   |           product           | revenue | pct_of_category | pct_of_total 
-------------+-----------------------------+---------+-----------------+--------------
 Accessories | Mechanical Keyboard         |  267.00 |            54.1 |         14.5
 Accessories | USB-C Hub                   |  136.50 |            27.7 |          7.4
 Accessories | Wireless Mouse              |   89.70 |            18.2 |          4.9
 Audio       | Noise-Cancelling Headphones |  737.00 |            75.7 |         40.1
 Audio       | Bluetooth Speaker           |  237.00 |            24.3 |         12.9
 Books       | Database Internals          |  164.97 |            44.8 |          9.0
 Books       | Learning SQL                |  159.96 |            43.4 |          8.7
 Books       | Il Nome della Rosa          |   43.50 |            11.8 |          2.4
(8 rows)
```

Remember that `pct_of_total` is relative to the rows the window sees: the `WHERE` on three categories also shrank the denominator. If you need the share of the overall total while showing only some rows, compute the window in a subquery or CTE *before* filtering (section 7).

Two pitfalls specific to ratios:

* **Integer division.** `100 * count(*) / sum(count(*)) OVER ()` is fine in PostgreSQL (the windowed `sum` of a `bigint` is `numeric`), but `count(*) / count(*) OVER ()` divides two integers and truncates to 0. Multiply by `100.0` or cast. In SQLite every `integer / integer` truncates.
* **Division by zero.** A zero denominator raises an error in PostgreSQL; wrap it in `NULLIF(..., 0)`.

### 6.4 FILTER and conditional aggregates inside windows

`FILTER (WHERE ...)` works on windowed aggregates in PostgreSQL and SQLite. Running count of delivered orders next to the running count of all orders:

```sql
SELECT order_id, status,
       count(*)                                          OVER w AS orders_so_far,
       count(*) FILTER (WHERE status = 'delivered')      OVER w AS delivered_so_far,
       round(100.0 * count(*) FILTER (WHERE status = 'delivered') OVER w
                   / count(*) OVER w, 1)                        AS delivered_pct
FROM orders
WINDOW w AS (ORDER BY order_id)
ORDER BY order_id
LIMIT 6;
```

```text
 order_id |  status   | orders_so_far | delivered_so_far | delivered_pct 
----------+-----------+---------------+------------------+---------------
        1 | delivered |             1 |                1 |         100.0
        2 | delivered |             2 |                2 |         100.0
        3 | delivered |             3 |                3 |         100.0
        4 | cancelled |             4 |                3 |          75.0
        5 | delivered |             5 |                4 |          80.0
        6 | shipped   |             6 |                4 |          66.7
(6 rows)
```

MySQL and MariaDB have no `FILTER`; use `sum(CASE WHEN status = 'delivered' THEN 1 ELSE 0 END) OVER w`, which works everywhere.

### 6.5 Other aggregates over windows

Any aggregate works, including `string_agg`, `array_agg`, `json_agg`, `bool_and`/`bool_or`, statistical aggregates and user-defined ones. A running status history per customer, and whether every order so far was delivered:

```sql
SELECT customer_id, order_id, status,
       string_agg(status, ' > ')     OVER w AS status_history,
       bool_and(status = 'delivered') OVER w AS all_delivered_so_far
FROM orders
WHERE customer_id IN (1, 2)
WINDOW w AS (PARTITION BY customer_id ORDER BY order_id)
ORDER BY customer_id, order_id;
```

```text
 customer_id | order_id |  status   |               status_history                | all_delivered_so_far 
-------------+----------+-----------+---------------------------------------------+----------------------
           1 |        1 | delivered | delivered                                   | t
           1 |        3 | delivered | delivered > delivered                       | t
           1 |       10 | delivered | delivered > delivered > delivered           | t
           1 |       18 | pending   | delivered > delivered > delivered > pending | f
           2 |        2 | delivered | delivered                                   | t
           2 |        7 | delivered | delivered > delivered                       | t
           2 |       15 | paid      | delivered > delivered > paid                | f
(7 rows)
```

What does **not** work:

* `DISTINCT` inside a windowed aggregate: `count(DISTINCT x) OVER (...)` is rejected by PostgreSQL, MySQL (`doesn't yet support '<window function>(DISTINCT ..)'`), MariaDB and SQLite (`DISTINCT is not supported for window functions`). Section 8.9 shows the workaround.
* `ORDER BY` inside the aggregate call (`string_agg(x, ',' ORDER BY y) OVER (...)`) is rejected in PostgreSQL; the window's `ORDER BY` determines the aggregation order.
* Ordered-set aggregates (`percentile_cont`, `mode`) as windows: not in PostgreSQL, see 8.8.

PostgreSQL error for the first case:

```sql
SELECT count(DISTINCT department) OVER () FROM employees;
```

```text
ERROR:  DISTINCT is not implemented for window functions
LINE 1: SELECT count(DISTINCT department) OVER () FROM employees;
               ^
```

## 7. Where window functions may appear, filtering on them, and performance

### 7.1 Only in the SELECT list and ORDER BY

Because windows are computed after `WHERE`, `GROUP BY` and `HAVING` (1.3), a window function may appear only in the `SELECT` list and in the query's `ORDER BY`. Anywhere else is an error:

```sql
SELECT name, salary
FROM employees
WHERE rank() OVER (ORDER BY salary DESC) <= 3;
```

```text
ERROR:  window functions are not allowed in WHERE
LINE 3: WHERE rank() OVER (ORDER BY salary DESC) <= 3;
              ^
```

Nor can a window be nested inside another window function's arguments, or inside an aggregate's arguments. Using a window in `ORDER BY` is legal and occasionally handy:

```sql
SELECT name, department, salary
FROM employees
ORDER BY avg(salary) OVER (PARTITION BY department) DESC, salary DESC
LIMIT 5;
```

```text
      name      | department  |  salary   
----------------+-------------+-----------
 Sofia Conti    | Management  | 150000.00
 Marco Greco    | Engineering | 120000.00
 Paolo Ricci    | Engineering |  95000.00
 Giulia Costa   | Engineering |  95000.00
 Nicola Fontana | Engineering |  78000.00
(5 rows)
```

(Departments sorted by their average salary, highest first: Management 150000, then Engineering 92000.)

### 7.2 Filtering: wrap the query in a subquery or CTE

To filter on a window result, compute it in a derived table or CTE and filter in the outer query. The three best-paid employees, ties included:

```sql
SELECT name, salary, rnk
FROM (SELECT name, salary, rank() OVER (ORDER BY salary DESC) AS rnk
      FROM employees) ranked
WHERE rnk <= 3
ORDER BY rnk;
```

```text
    name     |  salary   | rnk 
-------------+-----------+-----
 Sofia Conti | 150000.00 |   1
 Marco Greco | 120000.00 |   2
 Laura Ferri | 105000.00 |   3
(3 rows)
```

The CTE form reads the same and is often preferred when there are several steps. Employees who earn more than their department's average:

```sql
WITH e AS (
    SELECT name, department, salary,
           avg(salary) OVER (PARTITION BY department) AS dept_avg
    FROM employees
)
SELECT name, department, salary, round(dept_avg) AS dept_avg
FROM e
WHERE salary > dept_avg
ORDER BY department, salary DESC;
```

```text
     name     | department  |  salary   | dept_avg 
--------------+-------------+-----------+----------
 Marco Greco  | Engineering | 120000.00 |    92000
 Paolo Ricci  | Engineering |  95000.00 |    92000
 Giulia Costa | Engineering |  95000.00 |    92000
 Laura Ferri  | Sales       | 105000.00 |    78000
 Elena Bruno  | Support     |  70000.00 |    58000
(5 rows)
```

Both forms work unchanged in MySQL 8.4, MariaDB 11.4 and SQLite. MySQL and MariaDB require an alias for every derived table (`) ranked`); PostgreSQL 16+ and SQLite do not, but always writing one keeps the query portable.

### 7.3 Filter before or after the window: different questions

Where the filter goes changes the answer, because the window only sees rows that reach it:

```sql
-- Rank among Sales employees only
SELECT name, salary, rank() OVER (ORDER BY salary DESC) AS rank_in_sales
FROM employees
WHERE department = 'Sales';

-- Company-wide rank, then show only Sales employees
SELECT * FROM (
    SELECT name, department, salary, rank() OVER (ORDER BY salary DESC) AS company_rank
    FROM employees) t
WHERE department = 'Sales';
```

```text
     name     |  salary   | rank_in_sales 
--------------+-----------+---------------
 Laura Ferri  | 105000.00 |             1
 Anna Marino  |  68000.00 |             2
 Matteo Galli |  61000.00 |             3
(3 rows)

     name     | department |  salary   | company_rank 
--------------+------------+-----------+--------------
 Laura Ferri  | Sales      | 105000.00 |            3
 Anna Marino  | Sales      |  68000.00 |            9
 Matteo Galli | Sales      |  61000.00 |           10
(3 rows)
```

### 7.4 QUALIFY

Several analytical engines (Teradata, Snowflake, BigQuery, Databricks, DuckDB, ClickHouse) accept a `QUALIFY` clause, which is to window functions what `HAVING` is to aggregates: a filter evaluated after the windows. It is not in the ISO standard and none of the four engines of this guide supports it in a usable form:

```sql
-- DuckDB / Snowflake / BigQuery (not run): highest-paid employee per department
SELECT name, department, salary
FROM employees
QUALIFY row_number() OVER (PARTITION BY department ORDER BY salary DESC, employee_id) = 1;
```

PostgreSQL 19, MariaDB 11.4 and SQLite give a syntax error. MySQL 8.4 actually parses `QUALIFY`, but only executes it with the hypergraph optimizer, which release builds do not allow:

MySQL 8.4:

```sql
SET optimizer_switch = 'hypergraph_optimizer=on';
SELECT name, department, salary
FROM employees
QUALIFY row_number() OVER (PARTITION BY department ORDER BY salary DESC, employee_id) = 1;
```

```text
ERROR 3999 (42000) at line 1: The hypergraph optimizer does not yet support 'use in non-debug builds'
ERROR 6037 (HY000) at line 2: 'QUALIFY clause' can be used only if the hypergraph optimizer is enabled.
```

So in practice: subquery or CTE.

### 7.5 Performance notes

How a window query executes, in PostgreSQL and broadly in the other engines:

1. The input rows are **sorted** by `PARTITION BY` columns then `ORDER BY` columns of the window (unless an index or an earlier step already delivers them in that order).
2. A **WindowAgg** node streams through the sorted rows, maintaining the frame incrementally where it can (a running `sum` adds one row at a time; a sliding `ROWS` frame adds and removes rows if the aggregate has an inverse transition function, as `sum`, `count` and `avg` do in PostgreSQL; `min`/`max` over a sliding frame must rescan the frame).
3. Windows with **identical** `PARTITION BY` / `ORDER BY` share one sort and one pass. Each *different* ordering costs another sort.

`EXPLAIN` shows this. A top-2-per-department query:

```sql
EXPLAIN (COSTS OFF)
SELECT *
FROM (SELECT employee_id, department, salary,
             row_number() OVER (PARTITION BY department ORDER BY salary DESC) AS rn
      FROM employees) t
WHERE rn <= 2;
```

```text
                                               QUERY PLAN                                               
--------------------------------------------------------------------------------------------------------
 WindowAgg
   Window: w1 AS (PARTITION BY employees.department ORDER BY employees.salary ROWS UNBOUNDED PRECEDING)
   Run Condition: (row_number() OVER w1 <= 2)
   ->  Sort
         Sort Key: employees.department, employees.salary DESC
         ->  Seq Scan on employees
(6 rows)
```

Note the `Run Condition`: since PostgreSQL 15 the planner pushes a filter like `rn <= 2` on a monotonically increasing function (`row_number`, `rank`, `dense_rank`, `count(*)` with the default frame) into the WindowAgg, which then stops computing the partition once the condition can no longer be true. Also note that the frame is shown as `ROWS UNBOUNDED PRECEDING`: PostgreSQL 16+ silently switches ranking functions to the cheaper `ROWS` mode because they do not depend on the frame.

Two windows with different orderings need two sorts, one on top of the other:

```sql
EXPLAIN (COSTS OFF)
SELECT employee_id,
       row_number() OVER (ORDER BY salary DESC) AS by_salary,
       sum(salary)  OVER (ORDER BY hired_on)    AS payroll_growth
FROM employees;
```

```text
                         QUERY PLAN                         
------------------------------------------------------------
 WindowAgg
   Window: w2 AS (ORDER BY salary ROWS UNBOUNDED PRECEDING)
   ->  Sort
         Sort Key: salary DESC
         ->  WindowAgg
               Window: w1 AS (ORDER BY hired_on)
               ->  Sort
                     Sort Key: hired_on
                     ->  Seq Scan on employees
(9 rows)
```

Practical consequences:

* An index on `(partition_cols, order_cols)` can remove the sort, which matters most when combined with a `Run Condition` or a `LIMIT`. See [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md).
* Group windows with the same definition (a named `WINDOW` makes that easy); order the outer `ORDER BY` the same way as the last window so no extra sort is needed.
* Window functions never reduce rows, so the sort spills to disk for large inputs (`work_mem` in PostgreSQL). Filter and aggregate *before* windowing when the question allows it.
* `RANGE` frames with offsets and `GROUPS` frames need peer detection; `ROWS` is the cheapest frame type.

## 8. Classic window patterns

### 8.1 Top-N per group

"The two best-selling products of each category" is the most common window query. Rank inside each partition, then filter:

```sql
WITH product_revenue AS (
    SELECT p.category_id, p.name, sum(oi.quantity * oi.unit_price) AS revenue
    FROM order_items oi
    JOIN orders o   USING (order_id)
    JOIN products p USING (product_id)
    WHERE o.status <> 'cancelled'
    GROUP BY p.category_id, p.name
), ranked AS (
    SELECT c.name AS category, pr.name AS product, pr.revenue,
           row_number() OVER (PARTITION BY pr.category_id ORDER BY pr.revenue DESC, pr.name) AS rn
    FROM product_revenue pr JOIN categories c USING (category_id)
)
SELECT category, product, revenue, rn
FROM ranked
WHERE rn <= 2
ORDER BY category, rn;
```

```text
  category   |           product           | revenue | rn 
-------------+-----------------------------+---------+----
 Accessories | Mechanical Keyboard         |  267.00 |  1
 Accessories | USB-C Hub                   |  136.50 |  2
 Audio       | Noise-Cancelling Headphones |  737.00 |  1
 Audio       | Bluetooth Speaker           |  237.00 |  2
 Books       | Database Internals          |  164.97 |  1
 Books       | Learning SQL                |  159.96 |  2
 Home        | Desk Lamp                   |   70.00 |  1
 Kitchen     | Espresso Machine            |  798.00 |  1
 Kitchen     | Chef Knife                  |  118.00 |  2
 Laptops     | UltraBook 14                | 3847.00 |  1
 Laptops     | ProBook 16                  | 2199.00 |  2
(11 rows)
```

Choose the ranking function by what should happen on ties:

| Function | `WHERE r <= 2` returns per group | When |
|---|---|---|
| `row_number()` | exactly 2 rows (ties broken by the tie-breaker) | "give me two", pagination |
| `rank()` | 2 or more rows: all rows tied with the 2nd, but may skip (1, 1, 3 gives 2 rows) | "top 2 including ties" |
| `dense_rank()` | all rows with the 2 highest *distinct* values | "the two highest values and everyone who has them" |

With salaries (Engineering has a tie at 95000):

```sql
SELECT department, name, salary, rn, rnk, drnk
FROM (SELECT department, name, salary,
             row_number() OVER w AS rn,
             rank()       OVER w AS rnk,
             dense_rank() OVER w AS drnk
      FROM employees
      WINDOW w AS (PARTITION BY department ORDER BY salary DESC)) t
WHERE department = 'Engineering'
ORDER BY salary DESC, name;
```

```text
 department  |      name      |  salary   | rn | rnk | drnk 
-------------+----------------+-----------+----+-----+------
 Engineering | Marco Greco    | 120000.00 |  1 |   1 |    1
 Engineering | Giulia Costa   |  95000.00 |  3 |   2 |    2
 Engineering | Paolo Ricci    |  95000.00 |  2 |   2 |    2
 Engineering | Nicola Fontana |  78000.00 |  4 |   4 |    3
 Engineering | Luca Romano    |  72000.00 |  5 |   5 |    4
(5 rows)
```

`WHERE rn <= 2` keeps Marco and one of Paolo/Giulia (unpredictably; add `employee_id` to the order), `rnk <= 2` keeps all three, `drnk <= 3` would also add Nicola.

Alternatives worth knowing:

* **Top 1 per group in PostgreSQL:** `SELECT DISTINCT ON (department) ... ORDER BY department, salary DESC, employee_id`. Short and fast, PostgreSQL only.
* **`LATERAL` with `LIMIT`:** for each row of the group table, a correlated `LIMIT n` subquery. It wins when there are few groups and an index on `(group, sort key)`, because each group reads only n index entries instead of sorting everything. See [Joins, set operations and subqueries](03-joins-set-operations-and-subqueries.md).
* `FETCH FIRST n ROWS WITH TIES` gives "top n including ties" for the whole result, not per group.

### 8.2 Deduplication: keep the latest row per key

Imported data often has several versions of the same entity. Number the rows per key, newest first, and keep number 1:

```sql
CREATE TABLE customer_import (
    email     text,
    name      text,
    city      text,
    loaded_at timestamp
);
INSERT INTO customer_import VALUES
 ('alice@example.com', 'Alice Martin',  'Paris', '2026-11-01 08:00'),
 ('alice@example.com', 'Alice Martin',  'Lyon',  '2026-11-20 08:00'),
 ('bruno@example.com', 'Bruno Rossi',   'Milan', '2026-11-01 08:00'),
 ('carla@example.com', 'Carla Neri',    'Turin', '2026-11-05 09:30'),
 ('carla@example.com', 'Carla Neri',    'Turin', '2026-11-05 09:30'),
 ('carla@example.com', 'Carla Neri',    NULL,    '2026-10-01 12:00');

SELECT email, name, city, loaded_at
FROM (SELECT *,
             row_number() OVER (PARTITION BY email ORDER BY loaded_at DESC) AS rn
      FROM customer_import) t
WHERE rn = 1
ORDER BY email;
```

```text
CREATE TABLE
INSERT 0 6
       email       |     name     | city  |      loaded_at      
-------------------+--------------+-------+---------------------
 alice@example.com | Alice Martin | Lyon  | 2026-11-20 08:00:00
 bruno@example.com | Bruno Rossi  | Milan | 2026-11-01 08:00:00
 carla@example.com | Carla Neri   | Turin | 2026-11-05 09:30:00
(3 rows)
```

Carla has two identical newest rows; `row_number()` picks one, and since they are identical it does not matter. If they could differ, add a deterministic tie-breaker (an id, or every column).

To actually delete the duplicates you need something that identifies a physical row. In PostgreSQL that is the system column `ctid`; here inside a transaction that is rolled back, so the table stays as it is for later readers. Data modification itself is covered in [Modifying data](07-modifying-data.md).

```sql
BEGIN;
DELETE FROM customer_import
WHERE ctid IN (SELECT ctid
               FROM (SELECT ctid,
                            row_number() OVER (PARTITION BY email ORDER BY loaded_at DESC) AS rn
                     FROM customer_import) t
               WHERE rn > 1);
SELECT email, city, loaded_at FROM customer_import ORDER BY email;
ROLLBACK;
```

```text
BEGIN
DELETE 3
       email       | city  |      loaded_at      
-------------------+-------+---------------------
 alice@example.com | Lyon  | 2026-11-20 08:00:00
 bruno@example.com | Milan | 2026-11-01 08:00:00
 carla@example.com | Turin | 2026-11-05 09:30:00
(3 rows)

ROLLBACK
```

In MySQL/MariaDB use the primary key (`DELETE t FROM t JOIN (...) d ON d.id = t.id WHERE d.rn > 1`), in SQLite the `rowid`. A table without any unique column is a design smell; see [Database design and modeling](09-database-design-and-modeling.md).

### 8.3 Gaps and islands

An *island* is a maximal run of consecutive values (days, numbers, equal states); a *gap* is the space between islands. Two techniques solve almost every variant.

**Technique 1: value minus row_number.** For consecutive integers or days, `value - row_number()` is constant within an island and jumps between islands. Login streaks:

```sql
CREATE TABLE logins (user_id int, day date, PRIMARY KEY (user_id, day));
INSERT INTO logins VALUES
 (1, '2026-11-01'), (1, '2026-11-02'), (1, '2026-11-03'), (1, '2026-11-05'),
 (1, '2026-11-06'), (1, '2026-11-09'),
 (2, '2026-11-02'), (2, '2026-11-03'), (2, '2026-11-04'), (2, '2026-11-05');

SELECT user_id, day,
       row_number() OVER (PARTITION BY user_id ORDER BY day)       AS rn,
       day - row_number() OVER (PARTITION BY user_id ORDER BY day)::int AS island_key
FROM logins
ORDER BY user_id, day;
```

```text
CREATE TABLE
INSERT 0 10
 user_id |    day     | rn | island_key 
---------+------------+----+------------
       1 | 2026-11-01 |  1 | 2026-10-31
       1 | 2026-11-02 |  2 | 2026-10-31
       1 | 2026-11-03 |  3 | 2026-10-31
       1 | 2026-11-05 |  4 | 2026-11-01
       1 | 2026-11-06 |  5 | 2026-11-01
       1 | 2026-11-09 |  6 | 2026-11-03
       2 | 2026-11-02 |  1 | 2026-11-01
       2 | 2026-11-03 |  2 | 2026-11-01
       2 | 2026-11-04 |  3 | 2026-11-01
       2 | 2026-11-05 |  4 | 2026-11-01
(10 rows)
```

Group by the key to get one row per island:

```sql
SELECT user_id, min(day) AS streak_start, max(day) AS streak_end, count(*) AS days
FROM (SELECT user_id, day,
             day - row_number() OVER (PARTITION BY user_id ORDER BY day)::int AS island_key
      FROM logins) t
GROUP BY user_id, island_key
ORDER BY user_id, streak_start;
```

```text
 user_id | streak_start | streak_end | days 
---------+--------------+------------+------
       1 | 2026-11-01   | 2026-11-03 |    3
       1 | 2026-11-05   | 2026-11-06 |    2
       1 | 2026-11-09   | 2026-11-09 |    1
       2 | 2026-11-02   | 2026-11-05 |    4
(4 rows)
```

If the same day could occur twice (no primary key), use `dense_rank()` instead of `row_number()`, or deduplicate first.

**Gaps** are found by comparing each row with the next one:

```sql
SELECT user_id, day + 1 AS gap_start, next_day - 1 AS gap_end, next_day - day - 1 AS missing_days
FROM (SELECT user_id, day, lead(day) OVER (PARTITION BY user_id ORDER BY day) AS next_day
      FROM logins) t
WHERE next_day - day > 1
ORDER BY user_id, gap_start;
```

```text
 user_id | gap_start  |  gap_end   | missing_days 
---------+------------+------------+--------------
       1 | 2026-11-04 | 2026-11-04 |            1
       1 | 2026-11-07 | 2026-11-08 |            2
(2 rows)
```

The same `lead` trick finds gaps in an id sequence (`WHERE next_id - id > 1`).

**Technique 2: change flag plus running sum.** When islands are runs of an *equal state* rather than consecutive values, mark each row where the state differs from the previous row, then a running sum of those marks numbers the islands. A machine's state log:

```sql
CREATE TABLE machine_log (ts int PRIMARY KEY, state text);
INSERT INTO machine_log VALUES
 (1,'run'), (2,'run'), (3,'idle'), (4,'idle'), (5,'idle'), (6,'run'),
 (7,'down'), (8,'down'), (9,'run'), (10,'run');

WITH flagged AS (
    SELECT ts, state,
           CASE WHEN state = lag(state) OVER (ORDER BY ts) THEN 0 ELSE 1 END AS is_new
    FROM machine_log
), numbered AS (
    SELECT ts, state, sum(is_new) OVER (ORDER BY ts) AS island
    FROM flagged
)
SELECT island, state, min(ts) AS from_ts, max(ts) AS to_ts, count(*) AS length
FROM numbered
GROUP BY island, state
ORDER BY island;
```

```text
CREATE TABLE
INSERT 0 10
 island | state | from_ts | to_ts | length 
--------+-------+---------+-------+--------
      1 | run   |       1 |     2 |      2
      2 | idle  |       3 |     5 |      3
      3 | run   |       6 |     6 |      1
      4 | down  |       7 |     8 |      2
      5 | run   |       9 |    10 |      2
(5 rows)
```

On the first row `lag` is NULL, the comparison is NULL, and `CASE` falls to `ELSE 1`, which correctly starts island 1. If `state` itself can be NULL, compare with `IS DISTINCT FROM` instead of `=`.

An equivalent formulation of technique 2 is the difference of two row numbers, `row_number() OVER (ORDER BY ts) - row_number() OVER (PARTITION BY state ORDER BY ts)`, which is constant within each run of the same state (group by it together with `state`).

### 8.4 Sessionization

Sessionization is gaps-and-islands on timestamps with a tolerance: a new session starts when the user has been inactive for more than, say, 30 minutes.

```sql
CREATE TABLE clicks (user_id int, ts timestamp, page text);
INSERT INTO clicks VALUES
 (1, '2026-12-01 09:00', '/'),          (1, '2026-12-01 09:05', '/laptops'),
 (1, '2026-12-01 09:20', '/cart'),      (1, '2026-12-01 11:00', '/'),
 (1, '2026-12-01 11:10', '/checkout'),  (2, '2026-12-01 09:30', '/books'),
 (2, '2026-12-01 10:15', '/books/sql'), (2, '2026-12-01 10:40', '/cart');

WITH marked AS (
    SELECT *,
           CASE WHEN ts - lag(ts) OVER (PARTITION BY user_id ORDER BY ts)
                     <= INTERVAL '30 minutes' THEN 0 ELSE 1 END AS new_session
    FROM clicks
)
SELECT user_id, ts, page,
       sum(new_session) OVER (PARTITION BY user_id ORDER BY ts) AS session_no
FROM marked
ORDER BY user_id, ts;
```

```text
CREATE TABLE
INSERT 0 8
 user_id |         ts          |    page    | session_no 
---------+---------------------+------------+------------
       1 | 2026-12-01 09:00:00 | /          |          1
       1 | 2026-12-01 09:05:00 | /laptops   |          1
       1 | 2026-12-01 09:20:00 | /cart      |          1
       1 | 2026-12-01 11:00:00 | /          |          2
       1 | 2026-12-01 11:10:00 | /checkout  |          2
       2 | 2026-12-01 09:30:00 | /books     |          1
       2 | 2026-12-01 10:15:00 | /books/sql |          2
       2 | 2026-12-01 10:40:00 | /cart      |          2
(8 rows)
```

Then aggregate per session for durations and page counts:

```sql
WITH marked AS (
    SELECT *,
           CASE WHEN ts - lag(ts) OVER (PARTITION BY user_id ORDER BY ts)
                     <= INTERVAL '30 minutes' THEN 0 ELSE 1 END AS new_session
    FROM clicks
), sessions AS (
    SELECT *, sum(new_session) OVER (PARTITION BY user_id ORDER BY ts) AS session_no
    FROM marked
)
SELECT user_id, session_no, min(ts) AS started, max(ts) - min(ts) AS duration,
       count(*) AS pages, string_agg(page, ' > ' ORDER BY ts) AS path
FROM sessions
GROUP BY user_id, session_no
ORDER BY user_id, session_no;
```

```text
 user_id | session_no |       started       | duration | pages |         path         
---------+------------+---------------------+----------+-------+----------------------
       1 |          1 | 2026-12-01 09:00:00 | 00:20:00 |     3 | / > /laptops > /cart
       1 |          2 | 2026-12-01 11:00:00 | 00:10:00 |     2 | / > /checkout
       2 |          1 | 2026-12-01 09:30:00 | 00:00:00 |     1 | /books
       2 |          2 | 2026-12-01 10:15:00 | 00:25:00 |     2 | /books/sql > /cart
(4 rows)
```

The same in SQLite, where timestamps are text and the gap is measured in days with `julianday()` (30 minutes = 30/1440 days):

```sql
CREATE TABLE clicks (user_id int, ts text, page text);
INSERT INTO clicks VALUES
 (1, '2026-12-01 09:00', '/'),          (1, '2026-12-01 09:05', '/laptops'),
 (1, '2026-12-01 09:20', '/cart'),      (1, '2026-12-01 11:00', '/'),
 (1, '2026-12-01 11:10', '/checkout'),  (2, '2026-12-01 09:30', '/books'),
 (2, '2026-12-01 10:15', '/books/sql'), (2, '2026-12-01 10:40', '/cart');

SELECT user_id, ts,
       sum(new_session) OVER (PARTITION BY user_id ORDER BY ts) AS session_no
FROM (SELECT *,
             CASE WHEN julianday(ts) - julianday(lag(ts) OVER (PARTITION BY user_id ORDER BY ts))
                       <= 30.0 / 1440 THEN 0 ELSE 1 END AS new_session
      FROM clicks)
ORDER BY user_id, ts;
```

```text
╭─────────┬──────────────────┬────────────╮
│ user_id │        ts        │ session_no │
╞═════════╪══════════════════╪════════════╡
│       1 │ 2026-12-01 09:00 │          1 │
│       1 │ 2026-12-01 09:05 │          1 │
│       1 │ 2026-12-01 09:20 │          1 │
│       1 │ 2026-12-01 11:00 │          2 │
│       1 │ 2026-12-01 11:10 │          2 │
│       2 │ 2026-12-01 09:30 │          1 │
│       2 │ 2026-12-01 10:15 │          2 │
│       2 │ 2026-12-01 10:40 │          2 │
╰─────────┴──────────────────┴────────────╯
```

(MySQL/MariaDB: `TIMESTAMPDIFF(MINUTE, lag(ts) OVER w, ts) <= 30`.)

### 8.5 Running balance

A ledger of deposits (positive) and withdrawals (negative); the balance after each transaction is a running sum per account. The tie-breaker `tx_id` matters: two transactions at the same timestamp must not be peers, or both rows would show the balance after both.

```sql
CREATE TABLE account_tx (
    tx_id      int PRIMARY KEY,
    account_id int,
    tx_at      timestamp,
    amount     numeric(10,2)
);
INSERT INTO account_tx VALUES
 (1, 100, '2026-11-01 09:00',  500.00),
 (2, 100, '2026-11-03 14:00', -120.00),
 (3, 100, '2026-11-03 14:00', -400.00),
 (4, 100, '2026-11-10 10:00',  250.00),
 (5, 200, '2026-11-02 08:00', 1000.00),
 (6, 200, '2026-11-15 17:30', -300.00);

SELECT account_id, tx_id, tx_at, amount,
       sum(amount) OVER (PARTITION BY account_id ORDER BY tx_at, tx_id) AS balance,
       sum(amount) OVER (PARTITION BY account_id ORDER BY tx_at)        AS balance_wrong_on_ties
FROM account_tx
ORDER BY account_id, tx_at, tx_id;
```

```text
CREATE TABLE
INSERT 0 6
 account_id | tx_id |        tx_at        | amount  | balance | balance_wrong_on_ties 
------------+-------+---------------------+---------+---------+-----------------------
        100 |     1 | 2026-11-01 09:00:00 |  500.00 |  500.00 |                500.00
        100 |     2 | 2026-11-03 14:00:00 | -120.00 |  380.00 |                -20.00
        100 |     3 | 2026-11-03 14:00:00 | -400.00 |  -20.00 |                -20.00
        100 |     4 | 2026-11-10 10:00:00 |  250.00 |  230.00 |                230.00
        200 |     5 | 2026-11-02 08:00:00 | 1000.00 | 1000.00 |               1000.00
        200 |     6 | 2026-11-15 17:30:00 | -300.00 |  700.00 |                700.00
(6 rows)
```

The `balance_wrong_on_ties` column shows -20.00 for both transactions 2 and 3: the default `RANGE` frame makes them peers. The correct column reveals the account went to 380.00 and then to -20.00.

The first moment each account was overdrawn is "filter on the running balance, then take the first row", which combines 7.2 and 8.1:

```sql
SELECT DISTINCT ON (account_id) account_id, tx_id, tx_at, balance
FROM (SELECT *, sum(amount) OVER (PARTITION BY account_id ORDER BY tx_at, tx_id) AS balance
      FROM account_tx) t
WHERE balance < 0
ORDER BY account_id, tx_at, tx_id;
```

```text
 account_id | tx_id |        tx_at        | balance 
------------+-------+---------------------+---------
        100 |     3 | 2026-11-03 14:00:00 |  -20.00
(1 row)
```

A running total that is *clamped* (for example "balance cannot go below zero, excess withdrawals are rejected") is not a plain sum: each step depends on the previous clamped result. Window functions cannot express that; a recursive CTE can (12.6).

### 8.6 Month-over-month change

`lag` gives the previous month's value; the change and the percent change follow:

```sql
WITH monthly AS (
    SELECT date_trunc('month', o.ordered_at)::date AS month,
           sum(oi.quantity * oi.unit_price)       AS revenue
    FROM orders o JOIN order_items oi USING (order_id)
    WHERE o.status <> 'cancelled'
    GROUP BY 1
)
SELECT month, revenue,
       lag(revenue) OVER (ORDER BY month)                       AS prev_month,
       revenue - lag(revenue) OVER (ORDER BY month)             AS change,
       round(100 * (revenue - lag(revenue) OVER (ORDER BY month))
                 / NULLIF(lag(revenue) OVER (ORDER BY month), 0), 1) AS pct_change
FROM monthly
ORDER BY month;
```

```text
   month    | revenue | prev_month |  change  | pct_change 
------------+---------+------------+----------+------------
 2026-01-01 | 1463.87 |     (null) |   (null) |     (null)
 2026-02-01 |  180.00 |    1463.87 | -1283.87 |      -87.7
 2026-03-01 |  809.50 |     180.00 |   629.50 |      349.7
 2026-04-01 | 1662.80 |     809.50 |   853.30 |      105.4
 2026-05-01 |   79.00 |    1662.80 | -1583.80 |      -95.2
 2026-06-01 | 2327.99 |      79.00 |  2248.99 |     2846.8
 2026-07-01 |  649.00 |    2327.99 | -1678.99 |      -72.1
 2026-08-01 |  593.97 |     649.00 |   -55.03 |       -8.5
 2026-09-01 |   45.50 |     593.97 |  -548.47 |      -92.3
 2026-10-01 |  407.00 |      45.50 |   361.50 |      794.5
 2026-11-01 | 1388.00 |     407.00 |   981.00 |      241.0
(11 rows)
```

**`lag` is only right if no month is missing.** `lag` returns the previous *row*. If a month had no orders it has no row, and `lag` silently compares with two months ago. Here every month from January to November has orders, but restrict the data to delivered orders and gaps appear (no delivered orders in May, September or November). Two fixes, shown together:

```sql
WITH monthly AS (
    SELECT date_trunc('month', o.ordered_at)::date AS month,
           sum(oi.quantity * oi.unit_price)       AS revenue
    FROM orders o JOIN order_items oi USING (order_id)
    WHERE o.status = 'delivered'
    GROUP BY 1
), calendar AS (
    SELECT generate_series(date '2026-01-01', date '2026-11-01', interval '1 month')::date AS month
)
SELECT c.month,
       m.revenue,
       lag(m.revenue) OVER (ORDER BY c.month)                AS prev_via_calendar,
       sum(m.revenue) OVER (ORDER BY c.month RANGE BETWEEN INTERVAL '1 month' PRECEDING
                                                       AND INTERVAL '1 month' PRECEDING) AS prev_via_range
FROM calendar c
LEFT JOIN monthly m USING (month)
ORDER BY c.month;
```

```text
   month    | revenue | prev_via_calendar | prev_via_range 
------------+---------+-------------------+----------------
 2026-01-01 | 1463.87 |            (null) |         (null)
 2026-02-01 |  180.00 |           1463.87 |        1463.87
 2026-03-01 |  292.50 |            180.00 |         180.00
 2026-04-01 | 1662.80 |            292.50 |         292.50
 2026-05-01 |  (null) |           1662.80 |        1662.80
 2026-06-01 |   39.99 |            (null) |         (null)
 2026-07-01 |  649.00 |             39.99 |          39.99
 2026-08-01 |  149.97 |            649.00 |         649.00
 2026-09-01 |  (null) |            149.97 |         149.97
 2026-10-01 |  407.00 |            (null) |         (null)
 2026-11-01 |  (null) |            407.00 |         407.00
(11 rows)
```

* **Calendar join:** generate every month (here with `generate_series`; portable recursive version in 12.2), left-join the data, and `lag` now compares true neighbours. A missing month shows NULL revenue (`coalesce(m.revenue, 0)` if a missing month means zero).
* **RANGE frame:** a frame of exactly "one month before" (`RANGE BETWEEN INTERVAL '1 month' PRECEDING AND INTERVAL '1 month' PRECEDING`) contains the row of the previous calendar month or nothing. It does not need the calendar at all (it works on `monthly` directly); the calendar is only there so that the empty months are visible in the output.

### 8.7 Year-over-year change

The shop data covers only 2026, so for year-over-year comparisons create a two-year monthly KPI table (deterministic made-up figures):

```sql
CREATE TABLE monthly_kpi AS
SELECT month::date AS month,
       (1000 + 50 * extract(month FROM month) + 200 * (extract(year FROM month) - 2025))::numeric AS revenue
FROM generate_series(date '2025-01-01', date '2026-12-01', interval '1 month') AS month;

SELECT month, revenue,
       lag(revenue, 12) OVER (ORDER BY month)                         AS same_month_last_year,
       round(100 * (revenue / lag(revenue, 12) OVER (ORDER BY month) - 1), 1) AS yoy_pct,
       sum(revenue) OVER (PARTITION BY date_trunc('year', month) ORDER BY month) AS ytd,
       sum(revenue) OVER (ORDER BY month ROWS 11 PRECEDING)          AS rolling_12m
FROM monthly_kpi
WHERE month >= date '2025-10-01'
ORDER BY month;
```

```text
SELECT 24
   month    | revenue | same_month_last_year | yoy_pct |  ytd  | rolling_12m 
------------+---------+----------------------+---------+-------+-------------
 2025-10-01 |    1500 |               (null) |  (null) |  1500 |        1500
 2025-11-01 |    1550 |               (null) |  (null) |  3050 |        3050
 2025-12-01 |    1600 |               (null) |  (null) |  4650 |        4650
 2026-01-01 |    1250 |               (null) |  (null) |  1250 |        5900
 2026-02-01 |    1300 |               (null) |  (null) |  2550 |        7200
 2026-03-01 |    1350 |               (null) |  (null) |  3900 |        8550
 2026-04-01 |    1400 |               (null) |  (null) |  5300 |        9950
 2026-05-01 |    1450 |               (null) |  (null) |  6750 |       11400
 2026-06-01 |    1500 |               (null) |  (null) |  8250 |       12900
 2026-07-01 |    1550 |               (null) |  (null) |  9800 |       14450
 2026-08-01 |    1600 |               (null) |  (null) | 11400 |       16050
 2026-09-01 |    1650 |               (null) |  (null) | 13050 |       17700
 2026-10-01 |    1700 |                 1500 |    13.3 | 14750 |       17900
 2026-11-01 |    1750 |                 1550 |    12.9 | 16500 |       18100
 2026-12-01 |    1800 |                 1600 |    12.5 | 18300 |       18300
(15 rows)
```

The output is wrong in an instructive way: `same_month_last_year` and `yoy_pct` are NULL and `rolling_12m` only sums a few months, because the `WHERE` removed the earlier rows *before* the windows ran (1.3). Compute first, filter afterwards:

```sql
SELECT * FROM (
    SELECT month, revenue,
           lag(revenue, 12) OVER (ORDER BY month)                         AS same_month_last_year,
           round(100 * (revenue / lag(revenue, 12) OVER (ORDER BY month) - 1), 1) AS yoy_pct,
           sum(revenue) OVER (PARTITION BY date_trunc('year', month) ORDER BY month) AS ytd,
           sum(revenue) OVER (ORDER BY month ROWS 11 PRECEDING)          AS rolling_12m
    FROM monthly_kpi) t
WHERE month >= date '2025-10-01'
ORDER BY month;
```

```text
   month    | revenue | same_month_last_year | yoy_pct |  ytd  | rolling_12m 
------------+---------+----------------------+---------+-------+-------------
 2025-10-01 |    1500 |               (null) |  (null) | 12750 |       12750
 2025-11-01 |    1550 |               (null) |  (null) | 14300 |       14300
 2025-12-01 |    1600 |               (null) |  (null) | 15900 |       15900
 2026-01-01 |    1250 |                 1050 |    19.0 |  1250 |       16100
 2026-02-01 |    1300 |                 1100 |    18.2 |  2550 |       16300
 2026-03-01 |    1350 |                 1150 |    17.4 |  3900 |       16500
 2026-04-01 |    1400 |                 1200 |    16.7 |  5300 |       16700
 2026-05-01 |    1450 |                 1250 |    16.0 |  6750 |       16900
 2026-06-01 |    1500 |                 1300 |    15.4 |  8250 |       17100
 2026-07-01 |    1550 |                 1350 |    14.8 |  9800 |       17300
 2026-08-01 |    1600 |                 1400 |    14.3 | 11400 |       17500
 2026-09-01 |    1650 |                 1450 |    13.8 | 13050 |       17700
 2026-10-01 |    1700 |                 1500 |    13.3 | 14750 |       17900
 2026-11-01 |    1750 |                 1550 |    12.9 | 16500 |       18100
 2026-12-01 |    1800 |                 1600 |    12.5 | 18300 |       18300
(15 rows)
```

`lag(revenue, 12)` assumes exactly one row per month with no gaps; the gap-safe form is `RANGE BETWEEN INTERVAL '1 year' PRECEDING AND INTERVAL '1 year' PRECEDING`, or a self-join on `month - interval '1 year'`.

### 8.8 Median and percentiles with windows

In PostgreSQL, the median of a group is the ordered-set aggregate `percentile_cont(0.5) WITHIN GROUP (ORDER BY x)` (see [Aggregation and grouping](04-aggregation-and-grouping.md)), but it cannot be used with `OVER`. To put each department's median next to every employee, or in engines without `percentile_cont` (MySQL, SQLite), compute it with window functions: number the rows, count them, and average the one or two middle rows.

```sql
WITH numbered AS (
    SELECT department, salary,
           row_number() OVER (PARTITION BY department ORDER BY salary) AS rn,
           count(*)     OVER (PARTITION BY department)                  AS cnt
    FROM employees
)
SELECT department, avg(salary) AS median_salary, max(cnt) AS employees
FROM numbered
WHERE rn IN ((cnt + 1) / 2, (cnt + 2) / 2)
GROUP BY department
ORDER BY department;
```

```text
 department  |    median_salary    | employees 
-------------+---------------------+-----------
 Engineering |  95000.000000000000 |         5
 Management  | 150000.000000000000 |         1
 Sales       |  68000.000000000000 |         3
 Support     |  52000.000000000000 |         3
(4 rows)
```

With integer division, for an odd count both expressions give the middle position (5 rows: 3 and 3), for an even count the two middle positions (4 rows: 2 and 3). `avg` of the selected rows is then the median in both cases. Every department here happens to have an odd head count; the whole company (12 employees) exercises the even case, averaging rows 6 and 7 (72000 and 78000):

```sql
SELECT avg(salary) AS median_salary, min(rn) AS from_row, max(rn) AS to_row
FROM (SELECT salary,
             row_number() OVER (ORDER BY salary) AS rn,
             count(*)     OVER ()                AS cnt
      FROM employees) t
WHERE rn IN ((cnt + 1) / 2, (cnt + 2) / 2);
```

```text
   median_salary    | from_row | to_row 
--------------------+----------+--------
 75000.000000000000 |        6 |      7
(1 row)
```

Checked against the built-in aggregate:

```sql
SELECT department, percentile_cont(0.5) WITHIN GROUP (ORDER BY salary) AS median_salary
FROM employees
GROUP BY department
ORDER BY department;
```

```text
 department  | median_salary 
-------------+---------------
 Engineering |         95000
 Management  |        150000
 Sales       |         68000
 Support     |         52000
(4 rows)
```

The window version runs unchanged in MySQL 8.4 and SQLite. MySQL 8.4:

```sql
WITH numbered AS (
    SELECT department, salary,
           row_number() OVER (PARTITION BY department ORDER BY salary) AS rn,
           count(*)     OVER (PARTITION BY department)                  AS cnt
    FROM employees
)
SELECT department, avg(salary) AS median_salary, max(cnt) AS employees
FROM numbered
WHERE rn IN (floor((cnt + 1) / 2), floor((cnt + 2) / 2))
GROUP BY department
ORDER BY department;
```

```text
+-------------+---------------+-----------+
| department  | median_salary | employees |
+-------------+---------------+-----------+
| Engineering |  95000.000000 |         5 |
| Management  | 150000.000000 |         1 |
| Sales       |  68000.000000 |         3 |
| Support     |  52000.000000 |         3 |
+-------------+---------------+-----------+
```

Careful: in MySQL and MariaDB `/` is *decimal* division (`5 / 2` is `2.5000`), so the version above wraps the positions in `floor()` (or use the `DIV` operator). In PostgreSQL and SQLite `bigint / int` truncates.

**MariaDB is the exception:** it implements `percentile_cont`, `percentile_disc` and `median()` as *window* functions (and only as window functions; an `OVER` clause with `PARTITION BY` only is required):

MariaDB 11.4:

```sql
SELECT DISTINCT department,
       median(salary)                                   OVER (PARTITION BY department) AS median_salary,
       percentile_cont(0.9) WITHIN GROUP (ORDER BY salary) OVER (PARTITION BY department) AS p90,
       percentile_disc(0.5) WITHIN GROUP (ORDER BY salary) OVER (PARTITION BY department) AS median_disc
FROM employees
ORDER BY department;
```

```text
+-------------+-------------------+-------------------+-------------+
| department  | median_salary     | p90               | median_disc |
+-------------+-------------------+-------------------+-------------+
| Engineering |  95000.0000000000 | 110000.0000000000 |    95000.00 |
| Management  | 150000.0000000000 | 150000.0000000000 |   150000.00 |
| Sales       |  68000.0000000000 |  97600.0000000000 |    68000.00 |
| Support     |  52000.0000000000 |  66400.0000000000 |    52000.00 |
+-------------+-------------------+-------------------+-------------+
```

Oracle and SQL Server also accept `PERCENTILE_CONT(...) WITHIN GROUP (...) OVER (PARTITION BY ...)`.

### 8.9 Cumulative distinct counts

"How many distinct customers have ordered so far, month by month?" needs `count(DISTINCT customer_id) OVER (ORDER BY month)`, which no engine here supports (6.5). The workaround: mark the **first** occurrence of each customer, then run a plain cumulative sum of the marks.

```sql
WITH firsts AS (
    SELECT date_trunc('month', ordered_at)::date AS month,
           customer_id,
           CASE WHEN row_number() OVER (PARTITION BY customer_id ORDER BY ordered_at) = 1
                THEN 1 ELSE 0 END AS is_first_order
    FROM orders
    WHERE status <> 'cancelled'
)
SELECT month,
       count(DISTINCT customer_id)                    AS active_customers,
       sum(is_first_order)                            AS new_customers,
       count(DISTINCT customer_id) - sum(is_first_order) AS returning_customers,
       sum(sum(is_first_order)) OVER (ORDER BY month) AS cumulative_customers
FROM firsts
GROUP BY month
ORDER BY month;
```

```text
   month    | active_customers | new_customers | returning_customers | cumulative_customers 
------------+------------------+---------------+---------------------+----------------------
 2026-01-01 |                2 |             2 |                   0 |                    2
 2026-02-01 |                1 |             0 |                   1 |                    2
 2026-03-01 |                2 |             2 |                   0 |                    4
 2026-04-01 |                2 |             1 |                   1 |                    5
 2026-05-01 |                1 |             1 |                   0 |                    6
 2026-06-01 |                2 |             0 |                   2 |                    6
 2026-07-01 |                1 |             1 |                   0 |                    7
 2026-08-01 |                2 |             1 |                   1 |                    8
 2026-09-01 |                1 |             0 |                   1 |                    8
 2026-10-01 |                1 |             0 |                   1 |                    8
 2026-11-01 |                1 |             0 |                   1 |                    8
(11 rows)
```

Other options: a correlated subquery `(SELECT count(DISTINCT customer_id) FROM orders o2 WHERE o2.ordered_at <= o.ordered_at)` (quadratic, fine for small data), or in PostgreSQL an `array_agg`-and-count over a frame. For a *sliding* distinct count (distinct customers in the last 90 days), the first-occurrence trick does not apply; use the correlated subquery or a self-join with a range condition.

## 9. Common table expressions

### 9.1 WITH: naming a subquery

A common table expression is a named subquery defined in front of the statement that uses it:

```
WITH name [ (column, ...) ] AS ( query ) [, name2 AS ( query2 ) ...]
SELECT ... FROM name ...
```

The CTE exists only for that one statement. Compared with nesting derived tables, CTEs let a query read top to bottom, one step per name. Monthly revenue, then statistics on the months:

```sql
WITH monthly AS (
    SELECT date_trunc('month', o.ordered_at)::date AS month,
           sum(oi.quantity * oi.unit_price)       AS revenue
    FROM orders o
    JOIN order_items oi USING (order_id)
    WHERE o.status <> 'cancelled'
    GROUP BY 1
)
SELECT count(*)                AS months,
       round(avg(revenue), 2)  AS avg_month,
       max(revenue)            AS best_month_revenue,
       (SELECT month FROM monthly ORDER BY revenue DESC LIMIT 1) AS best_month
FROM monthly;
```

```text
 months | avg_month | best_month_revenue | best_month 
--------+-----------+--------------------+------------
     11 |    873.33 |            2327.99 | 2026-06-01
(1 row)
```

The CTE is referenced twice (once in `FROM`, once in a scalar subquery); it is visible everywhere in the statement, including subqueries.

### 9.2 Multiple CTEs, each building on the previous

Separate CTEs with commas; each may reference the ones defined **before** it (not after, unless `RECURSIVE` is used). A small customer-value report in three steps: order totals, per-customer stats, then segments by comparison with the average customer:

```sql
WITH order_totals AS (
    SELECT o.order_id, o.customer_id, sum(oi.quantity * oi.unit_price) AS total
    FROM orders o JOIN order_items oi USING (order_id)
    WHERE o.status <> 'cancelled'
    GROUP BY o.order_id
),
customer_stats AS (
    SELECT customer_id, count(*) AS orders, sum(total) AS spent
    FROM order_totals
    GROUP BY customer_id
),
overall AS (
    SELECT avg(spent) AS avg_spent FROM customer_stats
)
SELECT c.name, cs.orders, cs.spent,
       round(cs.spent / overall.avg_spent, 2) AS vs_average,
       CASE WHEN cs.spent >= 2 * overall.avg_spent THEN 'top'
            WHEN cs.spent >= overall.avg_spent     THEN 'above average'
            ELSE 'below average' END            AS segment
FROM customer_stats cs
JOIN customers c USING (customer_id)
CROSS JOIN overall
ORDER BY cs.spent DESC;
```

```text
      name      | orders |  spent  | vs_average |    segment    
----------------+--------+---------+------------+---------------
 Alice Martin   |      4 | 2936.89 |       2.45 | top
 David Smith    |      2 | 2580.50 |       2.15 | top
 Bruno Rossi    |      3 | 1728.27 |       1.44 | above average
 Eva Novak      |      2 |  924.00 |       0.77 | below average
 Chiara Bianchi |      1 |  649.00 |       0.54 | below average
 Ines García    |      1 |  444.00 |       0.37 | below average
 Frank Müller   |      2 |  264.97 |       0.22 | below average
 Grace Lee      |      1 |   79.00 |       0.07 | below average
(8 rows)
```

Tips that keep multi-CTE queries maintainable:

* Each CTE should do one thing and have a name that says what one row is (`order_totals`: one row per order).
* While developing, replace the final `SELECT` with `SELECT * FROM some_cte` to inspect any intermediate step.
* A one-row CTE like `overall` is joined with `CROSS JOIN`, which makes the "one row" assumption explicit.

### 9.3 Column lists

A column list after the name renames the CTE's columns, which is convenient when the inner query has unnamed expressions or a `VALUES` list:

```sql
WITH targets (department, target_salary) AS (
    VALUES ('Engineering', 100000), ('Sales', 80000), ('Support', 60000)
)
SELECT e.department, round(avg(e.salary)) AS avg_salary, t.target_salary,
       round(avg(e.salary)) - t.target_salary AS delta
FROM employees e
JOIN targets t USING (department)
GROUP BY e.department, t.target_salary
ORDER BY e.department;
```

```text
 department  | avg_salary | target_salary | delta 
-------------+------------+---------------+-------
 Engineering |      92000 |        100000 | -8000
 Sales       |      78000 |         80000 | -2000
 Support     |      58000 |         60000 | -2000
(3 rows)
```

### 9.4 Scope and name resolution

* A CTE name shadows a table of the same name for the duration of the statement. `WITH orders AS (SELECT ...) SELECT * FROM orders` reads the CTE, not the table; legal, but confusing, so avoid it.
* CTEs can be attached to subqueries too (`SELECT ... FROM (WITH x AS (...) SELECT ...) t`); the name is then visible only inside that subquery.
* The `WITH` of a statement is visible inside its subqueries, but a subquery's `WITH` is not visible outside.
* In PostgreSQL, a `WITH` can precede `SELECT`, `INSERT`, `UPDATE`, `DELETE` and `MERGE`. MySQL 8.4 and SQLite allow `WITH` before `UPDATE` and `DELETE` too (the CTEs themselves must be `SELECT`s). MariaDB 11.4 rejects `WITH ... UPDATE` and `WITH ... DELETE` with a syntax error; there, put the `WITH` inside a subquery (`INSERT INTO t WITH x AS (...) SELECT ...` and `WHERE id IN (WITH x AS (...) SELECT ...)` work).

### 9.5 CTE, derived table, view or temporary table?

| Construct | Lifetime | Reusable within the statement | Can be indexed | Typical use |
|---|---|---|---|---|
| Derived table `FROM (SELECT ...) t` | one statement | no (repeat it) | no | a single inline step |
| CTE `WITH t AS (...)` | one statement | yes, by name, any number of times | no | multi-step queries, recursion |
| View | permanent (schema object) | across statements and sessions | no (materialized views can) | shared, reused logic: see [Views, functions, procedures and triggers](12-views-functions-procedures-and-triggers.md) |
| Temporary table | session or transaction | across statements in the session | yes, and has statistics | large intermediate results reused by several statements |

## 10. CTE materialization

### 10.1 The optimization fence, and how PostgreSQL 12 removed it

A CTE can be executed in two ways:

* **Materialized:** run the CTE once, store its result in a temporary work area, and let the main query read that. Conditions from the main query are *not* pushed into the CTE, and the CTE's rows have no indexes.
* **Inlined (merged):** substitute the CTE's query into the main query like a view or derived table, so the planner optimizes the whole thing together and can push filters down, use indexes, reorder joins.

Until PostgreSQL 11, every CTE was materialized. This was documented behaviour that people used deliberately as an **optimization fence**, a way to stop the planner from rewriting part of a query. Since PostgreSQL 12 the default is:

* a non-recursive, side-effect-free CTE (a plain `SELECT` without volatile functions) that is **referenced exactly once** is inlined;
* a CTE referenced two or more times, a recursive CTE, a data-modifying CTE, or one calling volatile functions is materialized.

You can override the choice with `AS MATERIALIZED` and `AS NOT MATERIALIZED`. With the default, a filter on a once-referenced CTE reaches the table:

```sql
EXPLAIN (COSTS OFF)
WITH o AS (SELECT * FROM orders)
SELECT * FROM o WHERE customer_id = 3;
```

```text
                    QUERY PLAN                     
---------------------------------------------------
 Bitmap Heap Scan on orders
   Recheck Cond: (customer_id = 3)
   ->  Bitmap Index Scan on orders_customer_id_idx
         Index Cond: (customer_id = 3)
(4 rows)
```

The CTE vanished from the plan: the condition was pushed down to `orders` and answered with the `customer_id` index. Forcing materialization brings back the fence:

```sql
EXPLAIN (COSTS OFF)
WITH o AS MATERIALIZED (SELECT * FROM orders)
SELECT * FROM o WHERE customer_id = 3;
```

```text
         QUERY PLAN          
-----------------------------
 CTE Scan on o
   Filter: (customer_id = 3)
   CTE o
     ->  Seq Scan on orders
(4 rows)
```

Now the entire `orders` table is scanned into the CTE (`CTE o`), and the filter is applied only while reading the CTE back (`CTE Scan on o`). On a large table that is the difference between reading a few rows through an index and reading everything.

A CTE referenced twice is materialized by default; `NOT MATERIALIZED` makes PostgreSQL inline it into both places, which pays off when each reference is filtered selectively:

```sql
EXPLAIN (COSTS OFF)
WITH o AS NOT MATERIALIZED (SELECT * FROM orders)
SELECT a.order_id, b.order_id
FROM o a JOIN o b ON a.customer_id = b.customer_id AND a.order_id < b.order_id
WHERE a.customer_id = 1;
```

```text
                          QUERY PLAN                           
---------------------------------------------------------------
 Nested Loop
   Join Filter: (orders.order_id < orders_1.order_id)
   ->  Bitmap Heap Scan on orders
         Recheck Cond: (customer_id = 1)
         ->  Bitmap Index Scan on orders_customer_id_idx
               Index Cond: (customer_id = 1)
   ->  Materialize
         ->  Bitmap Heap Scan on orders orders_1
               Recheck Cond: (customer_id = 1)
               ->  Bitmap Index Scan on orders_customer_id_idx
                     Index Cond: (customer_id = 1)
(11 rows)
```

Both references became plain scans of `orders`, and the planner even derived `customer_id = 1` for the second reference from the join condition, so both use the index. With the default (materialized) plan, the CTE would have read all of `orders` once and both references would scan that copy.

### 10.2 When to choose which

| Situation | Choose | Why |
|---|---|---|
| CTE used once, main query filters it | default (inlined) | filters and indexes reach the base tables |
| Expensive CTE (aggregation, big join) used several times | default (materialized) or `MATERIALIZED` | compute once, read many times |
| CTE used several times, each use filtered on an indexed column | `NOT MATERIALIZED` | each reference can use the index instead of scanning a materialized copy |
| The planner makes a bad choice when it sees the whole query (misestimated join) | `MATERIALIZED` | the old fence, used deliberately; document why |
| CTE calls a volatile function (`random()`, `nextval()`, `clock_timestamp()`) and must evaluate it once per row, consistently for all references | `MATERIALIZED` (automatic for volatile functions) | inlining twice would evaluate it twice |
| Recursive CTE | (always materialized) | `NOT MATERIALIZED` is ignored |

`NOT MATERIALIZED` is a request, not a command: PostgreSQL still materializes CTEs that are recursive or have side effects.

### 10.3 MySQL, MariaDB and SQLite

**MySQL 8.4** treats a CTE like a derived table: by default it is *merged* into the outer query when possible, and otherwise materialized **once** no matter how many times it is referenced. Even when it is materialized, MySQL 8.0.22+ pushes simple outer conditions *into* the materialized CTE (derived condition pushdown). The optimizer hints `MERGE(cte)` / `NO_MERGE(cte)` override the decision:

MySQL 8.4:

```sql
EXPLAIN FORMAT=TREE
WITH o AS (SELECT * FROM orders)
SELECT * FROM o WHERE customer_id = 3;

EXPLAIN FORMAT=TREE
WITH o AS (SELECT * FROM orders)
SELECT /*+ NO_MERGE(o) */ * FROM o WHERE customer_id = 3;
```

```text
+---------------------------------------------------------------------------------+
| EXPLAIN                                                                         |
+---------------------------------------------------------------------------------+
| -> Index lookup on orders using customer_id (customer_id=3)  (cost=0.7 rows=2)
 |
+---------------------------------------------------------------------------------+
+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| EXPLAIN                                                                                                                                                                               |
+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| -> Table scan on o  (cost=2.16..3.42 rows=2)
    -> Materialize CTE o  (cost=0.9..0.9 rows=2)
        -> Index lookup on orders using customer_id (customer_id=3)  (cost=0.7 rows=2)
 |
+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
```

In the second plan the CTE is materialized, yet the `customer_id = 3` lookup moved inside the materialization step. A CTE that cannot be merged (one with `GROUP BY`, aggregates, `DISTINCT`, `LIMIT`, window functions, or referenced more than once) is always materialized. Costs in the output will differ on your machine.

**MariaDB 11.4** behaves similarly: mergeable CTEs are merged; others are materialized, with condition pushdown into materialized derived tables and CTEs (`optimizer_switch` flags `derived_merge` and `condition_pushdown_for_derived`). It has no per-CTE `MATERIALIZED` keyword.

**SQLite 3.35+** accepts the PostgreSQL syntax `AS MATERIALIZED` / `AS NOT MATERIALIZED` as hints. By default a CTE used once is treated like a subquery that can be flattened, and one used more than once is materialized:

SQLite 3.55:

```sql
EXPLAIN QUERY PLAN
WITH o AS (SELECT * FROM orders)
SELECT * FROM o WHERE customer_id = 3;

EXPLAIN QUERY PLAN
WITH o AS MATERIALIZED (SELECT * FROM orders)
SELECT * FROM o WHERE customer_id = 3;
```

```text
QUERY PLAN
`--SEARCH orders USING INDEX orders_customer_id_idx (customer_id=?)
QUERY PLAN
|--MATERIALIZE o
|  `--SCAN orders
`--SCAN o
```

## 11. Data-modifying CTEs

In PostgreSQL a CTE may contain `INSERT`, `UPDATE`, `DELETE` or `MERGE` with `RETURNING`, and the main statement can consume the returned rows. This moves or transforms data in a single atomic statement. A short example (archiving duplicate import rows, inside a rolled-back transaction); the full treatment, including the snapshot rules, is in [Modifying data](07-modifying-data.md):

```sql
BEGIN;
CREATE TABLE customer_import_archive (LIKE customer_import);

WITH ranked AS (
    SELECT ctid AS row_id,
           row_number() OVER (PARTITION BY email ORDER BY loaded_at DESC) AS rn
    FROM customer_import
), removed AS (
    DELETE FROM customer_import ci
    USING ranked r
    WHERE ci.ctid = r.row_id AND r.rn > 1
    RETURNING ci.*
)
INSERT INTO customer_import_archive
SELECT * FROM removed;

SELECT 'kept' AS what, count(*) FROM customer_import
UNION ALL
SELECT 'archived', count(*) FROM customer_import_archive;
ROLLBACK;
```

```text
BEGIN
CREATE TABLE
INSERT 0 3
   what   | count 
----------+-------
 kept     |     3
 archived |     3
(2 rows)

ROLLBACK
```

Key rules, briefly:

* Data-modifying CTEs are executed exactly once and to completion, whether or not the main query reads their output, and they are always materialized.
* All parts of the statement see the **same snapshot**: the main query does not see the CTE's changes in the tables, only through `RETURNING`. Two CTEs must not modify the same row.
* MySQL and SQLite allow `WITH` in front of `UPDATE`/`DELETE`, but the CTE bodies must be `SELECT`s; MariaDB 11.4 allows `WITH` only in `SELECT`s, including the `SELECT` of an `INSERT ... SELECT`.

## 12. Recursive CTEs: mechanics, series and hierarchies

### 12.1 Anatomy and evaluation

A recursive CTE refers to itself. It has two parts joined by `UNION ALL` (or `UNION`):

```
WITH RECURSIVE name (columns) AS (
    anchor_query            -- non-recursive term: the starting rows
    UNION ALL
    recursive_query         -- references name: produces new rows from the previous step's rows
)
SELECT ... FROM name;
```

Despite the name, it is evaluated **iteratively**, not by recursion:

1. Run the anchor. Its rows go to the result and to a *working table*.
2. Run the recursive term, with `name` standing for **only the working table** (the rows produced by the previous step, not all rows so far).
3. Its output rows go to the result and become the new working table. With `UNION` (not `ALL`), rows that duplicate a row already in the result are discarded first.
4. Repeat from 2 until a step produces no rows.

The simplest example counts to 5. The `WHERE n < 5` is what eventually makes a step return no rows:

```sql
WITH RECURSIVE counter (n) AS (
    SELECT 1                              -- anchor
    UNION ALL
    SELECT n + 1 FROM counter WHERE n < 5 -- recursive term
)
SELECT n FROM counter;
```

```text
 n 
---
 1
 2
 3
 4
 5
(5 rows)
```

The keyword `RECURSIVE` is required in PostgreSQL, MySQL, MariaDB and SQLite (SQLite tolerates its absence, but write it); SQL Server and Oracle omit it. It applies to the whole `WITH` list: one `WITH RECURSIVE` can mix recursive and ordinary CTEs, and the ordinary ones may be written in any order.

Rules that all engines enforce in some form (PostgreSQL wording):

* The recursive term may reference the CTE **once**, and not inside a subquery, an aggregate, or on the nullable side of an outer join.
* No aggregates, window functions over the recursive reference, `ORDER BY`, `LIMIT` or `OFFSET` in the recursive term (MySQL 8.0.19+ is an exception: it accepts `LIMIT` there, to cap the result; see 14).
* Column types are fixed by the **anchor**. If the recursive term produces a wider type, you get an error (PostgreSQL) or truncation/an error (MySQL).

The type rule bites in practice. In PostgreSQL:

```sql
WITH RECURSIVE t (n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 0.5 FROM t WHERE n < 3
)
SELECT * FROM t;
```

```text
ERROR:  recursive query "t" column 1 has type integer in non-recursive term but type numeric overall
LINE 2:     SELECT 1
                   ^
HINT:  Cast the output of the non-recursive term to the correct type.
```

Fix by casting the anchor: `SELECT 1::numeric`. MySQL's version of the same trap is string length: the anchor `'x'` is a `CHAR(1)`, so the concatenation does not fit:

MySQL 8.4 (MariaDB 11.4 gives the same error):

```sql
WITH RECURSIVE t (n, s) AS (
    SELECT 1, 'x'
    UNION ALL
    SELECT n + 1, CONCAT(s, 'x') FROM t WHERE n < 3
)
SELECT * FROM t;
```

```text
ERROR 1406 (22001) at line 1: Data too long for column 's' at row 1
```

The fix is `CAST('x' AS CHAR(1000))` in the anchor. Every path-building query in MySQL and MariaDB needs such a cast; PostgreSQL (`text`) and SQLite (dynamic typing) do not.

### 12.2 Generating series

PostgreSQL has `generate_series()`, which is simpler and faster for plain sequences. Recursive CTEs are the portable way, and they handle sequences that `generate_series` cannot (each value computed from the previous one).

A calendar of month starts, used to fill gaps before a `lag` (8.6). PostgreSQL:

```sql
WITH RECURSIVE months (month) AS (
    SELECT date '2026-01-01'
    UNION ALL
    SELECT (month + interval '1 month')::date FROM months WHERE month < date '2026-06-01'
)
SELECT month FROM months;
```

```text
   month    
------------
 2026-01-01
 2026-02-01
 2026-03-01
 2026-04-01
 2026-05-01
 2026-06-01
(6 rows)
```

The cast back to `date` matters: `date + interval` is a `timestamp`, which would not match the anchor's type. The same calendar in MySQL 8.4, left-joined to monthly revenue of delivered orders so the empty month appears:

```sql
WITH RECURSIVE months (month) AS (
    SELECT DATE '2026-01-01'
    UNION ALL
    SELECT month + INTERVAL 1 MONTH FROM months WHERE month < DATE '2026-06-01'
),
monthly AS (
    SELECT DATE_FORMAT(o.ordered_at, '%Y-%m-01') AS month, SUM(oi.quantity * oi.unit_price) AS revenue
    FROM orders o JOIN order_items oi USING (order_id)
    WHERE o.status = 'delivered'
    GROUP BY 1
)
SELECT m.month, COALESCE(r.revenue, 0) AS revenue
FROM months m
LEFT JOIN monthly r ON r.month = m.month
ORDER BY m.month;
```

```text
+------------+---------+
| month      | revenue |
+------------+---------+
| 2026-01-01 | 1463.87 |
| 2026-02-01 |  180.00 |
| 2026-03-01 |  292.50 |
| 2026-04-01 | 1662.80 |
| 2026-05-01 |    0.00 |
| 2026-06-01 |   39.99 |
+------------+---------+
```

And in SQLite, where dates are text and `date(x, '+1 month')` does the arithmetic:

```sql
WITH RECURSIVE months (month) AS (
    SELECT '2026-01-01'
    UNION ALL
    SELECT date(month, '+1 month') FROM months WHERE month < '2026-06-01'
)
SELECT month FROM months;
```

```text
╭────────────╮
│   month    │
╞════════════╡
│ 2026-01-01 │
│ 2026-02-01 │
│ 2026-03-01 │
│ 2026-04-01 │
│ 2026-05-01 │
│ 2026-06-01 │
╰────────────╯
```

A sequence where each row depends on the previous one: Fibonacci, carrying two columns of state.

```sql
WITH RECURSIVE fib (i, a, b) AS (
    SELECT 1, 0::numeric, 1::numeric
    UNION ALL
    SELECT i + 1, b, a + b FROM fib WHERE i < 12
)
SELECT i, a AS fibonacci FROM fib;
```

```text
 i  | fibonacci 
----+-----------
  1 |         0
  2 |         1
  3 |         1
  4 |         2
  5 |         3
  6 |         5
  7 |         8
  8 |        13
  9 |        21
 10 |        34
 11 |        55
 12 |        89
(12 rows)
```

### 12.3 Hierarchies: the category tree

`categories` is an adjacency list: each row points to its parent through `parent_id`. The anchor selects the roots (`parent_id IS NULL`); the recursive term joins children to the rows found in the previous step. Along the way it carries the depth, a readable path, and a sort key:

```sql
WITH RECURSIVE tree AS (
    SELECT category_id, name, parent_id,
           0                AS depth,
           name             AS path,
           ARRAY[category_id] AS sort_path
    FROM categories
    WHERE parent_id IS NULL
    UNION ALL
    SELECT c.category_id, c.name, c.parent_id,
           t.depth + 1,
           t.path || ' > ' || c.name,
           t.sort_path || c.category_id
    FROM categories c
    JOIN tree t ON c.parent_id = t.category_id
)
SELECT category_id, repeat('    ', depth) || name AS indented, depth, path
FROM tree
ORDER BY sort_path;
```

```text
 category_id |      indented       | depth |                 path                  
-------------+---------------------+-------+---------------------------------------
           1 | Electronics         |     0 | Electronics
           2 |     Computers       |     1 | Electronics > Computers
           3 |         Laptops     |     2 | Electronics > Computers > Laptops
           4 |         Accessories |     2 | Electronics > Computers > Accessories
           5 |     Audio           |     1 | Electronics > Audio
           6 | Home                |     0 | Home
           7 |     Kitchen         |     1 | Home > Kitchen
           8 | Books               |     0 | Books
(8 rows)
```

Ordering by the integer array `sort_path` yields depth-first, parent-before-children order. Ordering by the text `path` would almost work too, but `'Home > Kitchen'` vs `'Home Office'` comparisons involve the separator characters; an array of ids or names compares element by element and is safe. (PostgreSQL 14+ can build this sort key for you: `SEARCH DEPTH FIRST BY`, section 13.4.)

The same tree in MySQL 8.4. Note the `CAST` on the anchor path, and a zero-padded string sort key instead of an array:

```sql
WITH RECURSIVE tree AS (
    SELECT category_id, name, 0 AS depth,
           CAST(name AS CHAR(1000))                       AS path,
           CAST(LPAD(category_id, 5, '0') AS CHAR(1000))  AS sort_path
    FROM categories
    WHERE parent_id IS NULL
    UNION ALL
    SELECT c.category_id, c.name, t.depth + 1,
           CONCAT(t.path, ' > ', c.name),
           CONCAT(t.sort_path, '/', LPAD(c.category_id, 5, '0'))
    FROM categories c
    JOIN tree t ON c.parent_id = t.category_id
)
SELECT category_id, CONCAT(REPEAT('    ', depth), name) AS indented, path
FROM tree
ORDER BY sort_path;
```

```text
+-------------+---------------------+---------------------------------------+
| category_id | indented            | path                                  |
+-------------+---------------------+---------------------------------------+
|           1 | Electronics         | Electronics                           |
|           2 |     Computers       | Electronics > Computers               |
|           3 |         Laptops     | Electronics > Computers > Laptops     |
|           4 |         Accessories | Electronics > Computers > Accessories |
|           5 |     Audio           | Electronics > Audio                   |
|           6 | Home                | Home                                  |
|           7 |     Kitchen         | Home > Kitchen                        |
|           8 | Books               | Books                                 |
+-------------+---------------------+---------------------------------------+
```

**A subtree:** start the anchor at the subtree's root instead of at the roots. All categories under Computers, and the products in them, with revenue rolled up:

```sql
WITH RECURSIVE sub AS (
    SELECT category_id FROM categories WHERE name = 'Computers'
    UNION ALL
    SELECT c.category_id FROM categories c JOIN sub ON c.parent_id = sub.category_id
)
SELECT p.name AS product, cat.name AS category, p.price
FROM products p
JOIN sub USING (category_id)
JOIN categories cat USING (category_id)
ORDER BY cat.name, p.price DESC;
```

```text
       product       |  category   |  price  
---------------------+-------------+---------
 Mechanical Keyboard | Accessories |   89.00
 USB-C Hub           | Accessories |   45.50
 Wireless Mouse      | Accessories |   29.90
 ProBook 16          | Laptops     | 2199.00
 UltraBook 14        | Laptops     | 1299.00
 StudentBook 13      | Laptops     |  649.00
(6 rows)
```

**Ancestors (bottom-up):** start from a node and follow `parent_id` upwards. The breadcrumb of Accessories:

```sql
WITH RECURSIVE up AS (
    SELECT category_id, name, parent_id, 0 AS steps_up
    FROM categories WHERE name = 'Accessories'
    UNION ALL
    SELECT c.category_id, c.name, c.parent_id, up.steps_up + 1
    FROM categories c JOIN up ON c.category_id = up.parent_id
)
SELECT string_agg(name, ' > ' ORDER BY steps_up DESC) AS breadcrumb
FROM up;
```

```text
              breadcrumb               
---------------------------------------
 Electronics > Computers > Accessories
(1 row)
```

**Roll-ups over a tree:** revenue per category *including all its descendants*. First expand the tree into (ancestor, descendant) pairs, where every category is also its own descendant, then join the facts to the descendant and group by the ancestor:

```sql
WITH RECURSIVE closure (ancestor_id, descendant_id) AS (
    SELECT category_id, category_id FROM categories
    UNION ALL
    SELECT cl.ancestor_id, c.category_id
    FROM closure cl
    JOIN categories c ON c.parent_id = cl.descendant_id
),
cat_revenue AS (
    SELECT p.category_id, sum(oi.quantity * oi.unit_price) AS revenue
    FROM order_items oi
    JOIN orders o   USING (order_id)
    JOIN products p USING (product_id)
    WHERE o.status <> 'cancelled'
    GROUP BY p.category_id
)
SELECT a.name AS category,
       count(*)                       AS categories_in_subtree,
       coalesce(sum(r.revenue), 0)    AS subtree_revenue
FROM closure cl
JOIN categories a ON a.category_id = cl.ancestor_id
LEFT JOIN cat_revenue r ON r.category_id = cl.descendant_id
GROUP BY a.category_id, a.name
ORDER BY a.category_id;
```

```text
  category   | categories_in_subtree | subtree_revenue 
-------------+-----------------------+-----------------
 Electronics |                     5 |         8162.20
 Computers   |                     3 |         7188.20
 Laptops     |                     1 |         6695.00
 Accessories |                     1 |          493.20
 Audio       |                     1 |          974.00
 Home        |                     2 |         1076.00
 Kitchen     |                     1 |         1006.00
 Books       |                     1 |          368.43
(8 rows)
```

The `closure` CTE computes on the fly what a *closure table* stores permanently; see [Database design and modeling](09-database-design-and-modeling.md) for the trade-offs between adjacency lists, closure tables, nested sets and materialized paths (and PostgreSQL's `ltree`).

### 12.4 Hierarchies: the org chart

`employees.manager_id` is the same pattern. Levels, the chain of command, and an indented chart:

```sql
WITH RECURSIVE chart AS (
    SELECT employee_id, name, department, manager_id, salary,
           1 AS level, name AS chain, ARRAY[employee_id] AS sort_path
    FROM employees
    WHERE manager_id IS NULL
    UNION ALL
    SELECT e.employee_id, e.name, e.department, e.manager_id, e.salary,
           c.level + 1, c.chain || ' > ' || e.name, c.sort_path || e.employee_id
    FROM employees e
    JOIN chart c ON e.manager_id = c.employee_id
)
SELECT level, repeat('  ', level - 1) || name AS org_chart, department, chain
FROM chart
ORDER BY sort_path;
```

```text
 level |      org_chart       | department  |                          chain                           
-------+----------------------+-------------+----------------------------------------------------------
     1 | Sofia Conti          | Management  | Sofia Conti
     2 |   Marco Greco        | Engineering | Sofia Conti > Marco Greco
     3 |     Paolo Ricci      | Engineering | Sofia Conti > Marco Greco > Paolo Ricci
     4 |       Luca Romano    | Engineering | Sofia Conti > Marco Greco > Paolo Ricci > Luca Romano
     4 |       Nicola Fontana | Engineering | Sofia Conti > Marco Greco > Paolo Ricci > Nicola Fontana
     3 |     Giulia Costa     | Engineering | Sofia Conti > Marco Greco > Giulia Costa
     2 |   Laura Ferri        | Sales       | Sofia Conti > Laura Ferri
     3 |     Anna Marino      | Sales       | Sofia Conti > Laura Ferri > Anna Marino
     3 |     Matteo Galli     | Sales       | Sofia Conti > Laura Ferri > Matteo Galli
     2 |   Elena Bruno        | Support     | Sofia Conti > Elena Bruno
     3 |     Davide Moretti   | Support     | Sofia Conti > Elena Bruno > Davide Moretti
     3 |     Sara Lombardi    | Support     | Sofia Conti > Elena Bruno > Sara Lombardi
(12 rows)
```

Headcount and payroll *under* each manager (all levels, excluding the manager), with the same ancestor/descendant expansion as before:

```sql
WITH RECURSIVE reports (manager_id, employee_id, salary) AS (
    SELECT manager_id, employee_id, salary
    FROM employees
    WHERE manager_id IS NOT NULL
    UNION ALL
    SELECT r.manager_id, e.employee_id, e.salary
    FROM reports r
    JOIN employees e ON e.manager_id = r.employee_id
)
SELECT m.name AS manager,
       count(*) FILTER (WHERE e.manager_id = m.employee_id) AS direct_reports,
       count(*)                                             AS total_reports,
       sum(r.salary)                                        AS payroll_below
FROM reports r
JOIN employees m ON m.employee_id = r.manager_id
JOIN employees e ON e.employee_id = r.employee_id
GROUP BY m.employee_id, m.name
ORDER BY total_reports DESC, manager;
```

```text
   manager   | direct_reports | total_reports | payroll_below 
-------------+----------------+---------------+---------------
 Sofia Conti |              3 |            11 |     868000.00
 Marco Greco |              2 |             4 |     340000.00
 Elena Bruno |              2 |             2 |     104000.00
 Laura Ferri |              2 |             2 |     129000.00
 Paolo Ricci |              2 |             2 |     150000.00
(5 rows)
```

Each anchor row is a direct (manager, report) pair; each recursive step re-attaches the reports of a report to the original manager. Combining recursion with windows: each employee's salary rank among everyone at the same level of the org chart, and the level's average salary:

```sql
WITH RECURSIVE chart AS (
    SELECT employee_id, name, manager_id, salary, 1 AS level
    FROM employees WHERE manager_id IS NULL
    UNION ALL
    SELECT e.employee_id, e.name, e.manager_id, e.salary, c.level + 1
    FROM employees e JOIN chart c ON e.manager_id = c.employee_id
)
SELECT level, name, salary,
       rank() OVER (PARTITION BY level ORDER BY salary DESC)      AS rank_in_level,
       round(avg(salary) OVER (PARTITION BY level))               AS level_avg
FROM chart
ORDER BY level, rank_in_level, name;
```

```text
 level |      name      |  salary   | rank_in_level | level_avg 
-------+----------------+-----------+---------------+-----------
     1 | Sofia Conti    | 150000.00 |             1 |    150000
     2 | Marco Greco    | 120000.00 |             1 |     98333
     2 | Laura Ferri    | 105000.00 |             2 |     98333
     2 | Elena Bruno    |  70000.00 |             3 |     98333
     3 | Giulia Costa   |  95000.00 |             1 |     70500
     3 | Paolo Ricci    |  95000.00 |             1 |     70500
     3 | Anna Marino    |  68000.00 |             3 |     70500
     3 | Matteo Galli   |  61000.00 |             4 |     70500
     3 | Davide Moretti |  52000.00 |             5 |     70500
     3 | Sara Lombardi  |  52000.00 |             5 |     70500
     4 | Nicola Fontana |  78000.00 |             1 |     75000
     4 | Luca Romano    |  72000.00 |             2 |     75000
(12 rows)
```

Windows are fine in the **main** query over a recursive CTE; they are not allowed inside the recursive term.

### 12.5 Ancestor queries and the depth of a node

A per-row depth can also be computed "upwards" for every node at once, by starting from every node and walking to the root, then keeping the longest walk:

```sql
WITH RECURSIVE up (employee_id, ancestor_id, steps) AS (
    SELECT employee_id, manager_id, 1 FROM employees WHERE manager_id IS NOT NULL
    UNION ALL
    SELECT up.employee_id, e.manager_id, up.steps + 1
    FROM up JOIN employees e ON e.employee_id = up.ancestor_id
    WHERE e.manager_id IS NOT NULL
)
SELECT e.name, coalesce(max(up.steps), 0) AS levels_below_ceo
FROM employees e LEFT JOIN up USING (employee_id)
GROUP BY e.employee_id, e.name
ORDER BY levels_below_ceo, e.name;
```

```text
      name      | levels_below_ceo 
----------------+------------------
 Sofia Conti    |                0
 Elena Bruno    |                1
 Laura Ferri    |                1
 Marco Greco    |                1
 Anna Marino    |                2
 Davide Moretti |                2
 Giulia Costa   |                2
 Matteo Galli   |                2
 Paolo Ricci    |                2
 Sara Lombardi  |                2
 Luca Romano    |                3
 Nicola Fontana |                3
(12 rows)
```

Top-down from the root (12.4) is usually cheaper because each row is visited once; bottom-up from every node visits each path once per node, which is quadratic for deep trees.

### 12.6 Sequential computations a window cannot do

Section 8.5 noted that a clamped running balance cannot be expressed with `sum() OVER`: each step depends on the *clamped* previous result. A recursive CTE walks the rows in order and carries the state. Rule: a withdrawal that would make the balance negative is rejected (balance unchanged):

```sql
WITH RECURSIVE ordered AS (
    SELECT row_number() OVER (ORDER BY tx_at, tx_id) AS seq, tx_id, amount
    FROM account_tx
    WHERE account_id = 100
),
ledger (seq, tx_id, amount, balance, accepted) AS (
    SELECT seq, tx_id, amount, greatest(amount, 0), amount >= 0
    FROM ordered WHERE seq = 1
    UNION ALL
    SELECT o.seq, o.tx_id, o.amount,
           CASE WHEN l.balance + o.amount >= 0 THEN l.balance + o.amount ELSE l.balance END,
           l.balance + o.amount >= 0
    FROM ledger l
    JOIN ordered o ON o.seq = l.seq + 1
)
SELECT tx_id, amount, balance, accepted
FROM ledger
ORDER BY seq;
```

```text
 tx_id | amount  | balance | accepted 
-------+---------+---------+----------
     1 |  500.00 |  500.00 | t
     2 | -120.00 |  380.00 | t
     3 | -400.00 |  380.00 | f
     4 |  250.00 |  630.00 | t
(4 rows)
```

Transaction 3 (-400.00) is rejected, so the final balance is 630.00 instead of the 230.00 a plain running sum gives. This "iterate over ordered rows with state" technique is the SQL equivalent of a loop; it runs one step per row, so on large inputs it is slow compared with set-based windows, and a procedural function may be preferable ([Views, functions, procedures and triggers](12-views-functions-procedures-and-triggers.md)).

## 13. Graphs, cycles and bills of materials

### 13.1 A graph with a cycle

Trees have no cycles, so walking them always ends. General graphs do. Create a small directed graph of flights between airports, with a cycle MXP > CDG > LHR > MXP:

```sql
CREATE TABLE flights (src text, dst text, km int, PRIMARY KEY (src, dst));
INSERT INTO flights VALUES
 ('MXP', 'CDG',  640), ('MXP', 'FCO',  480), ('FCO', 'MAD', 1360),
 ('CDG', 'LHR',  350), ('CDG', 'MAD', 1050), ('LHR', 'MXP',  960),
 ('MAD', 'LHR', 1260), ('LHR', 'BER',  930);
```

```text
CREATE TABLE
INSERT 0 8
```

A naive traversal from MXP never terminates, because the cycle produces new rows forever (`hops` keeps growing, so every row is new). Here it is stopped by a `LIMIT` in the outer query, which PostgreSQL honours by not asking the recursive CTE for more rows than needed (this only works for `UNION ALL` and when nothing in the outer query needs all rows, such as a sort):

```sql
WITH RECURSIVE walk (airport, hops) AS (
    SELECT 'MXP', 0
    UNION ALL
    SELECT f.dst, w.hops + 1 FROM walk w JOIN flights f ON f.src = w.airport
)
SELECT * FROM walk LIMIT 12;
```

```text
 airport | hops 
---------+------
 MXP     |    0
 CDG     |    1
 FCO     |    1
 MAD     |    2
 LHR     |    2
 MAD     |    2
 MXP     |    3
 LHR     |    3
 LHR     |    3
 BER     |    3
 CDG     |    4
 FCO     |    4
(12 rows)
```

### 13.2 Reachability with UNION

If you only need *which nodes are reachable* and you carry no growing state, `UNION` (without `ALL`) is enough to terminate: a row already in the result is discarded, so once every reachable airport has been produced the next step yields nothing new:

```sql
WITH RECURSIVE reachable (airport) AS (
    SELECT 'FCO'
    UNION
    SELECT f.dst FROM reachable r JOIN flights f ON f.src = r.airport
)
SELECT airport FROM reachable ORDER BY airport;
```

```text
 airport 
---------
 BER
 CDG
 FCO
 LHR
 MAD
 MXP
(6 rows)
```

The moment a column like `hops` or a path is added, rows become distinct again and `UNION` no longer stops the cycle.

### 13.3 All paths with a manual path array

To enumerate *routes*, carry the visited path and refuse to revisit a node. PostgreSQL arrays make this natural:

```sql
WITH RECURSIVE routes (dst, path, total_km) AS (
    SELECT f.dst, ARRAY[f.src, f.dst], f.km
    FROM flights f WHERE f.src = 'MXP'
    UNION ALL
    SELECT f.dst, r.path || f.dst, r.total_km + f.km
    FROM routes r
    JOIN flights f ON f.src = r.dst
    WHERE f.dst <> ALL (r.path)          -- do not revisit an airport
)
SELECT array_to_string(path, ' > ') AS route, total_km
FROM routes
WHERE dst = 'BER'
ORDER BY total_km;
```

```text
            route            | total_km 
-----------------------------+----------
 MXP > CDG > LHR > BER       |     1920
 MXP > CDG > MAD > LHR > BER |     3880
 MXP > FCO > MAD > LHR > BER |     4030
(3 rows)
```

The shortest route is the first one; to compute shortest paths from a source to every destination, keep the minimum per destination:

```sql
WITH RECURSIVE routes (dst, path, total_km) AS (
    SELECT f.dst, ARRAY[f.src, f.dst], f.km FROM flights f WHERE f.src = 'MXP'
    UNION ALL
    SELECT f.dst, r.path || f.dst, r.total_km + f.km
    FROM routes r JOIN flights f ON f.src = r.dst
    WHERE f.dst <> ALL (r.path)
)
SELECT DISTINCT ON (dst) dst, total_km, array_to_string(path, ' > ') AS route
FROM routes
WHERE dst <> 'MXP'
ORDER BY dst, total_km;
```

```text
 dst | total_km |         route         
-----+----------+-----------------------
 BER |     1920 | MXP > CDG > LHR > BER
 CDG |      640 | MXP > CDG
 FCO |      480 | MXP > FCO
 LHR |      990 | MXP > CDG > LHR
 MAD |     1690 | MXP > CDG > MAD
(5 rows)
```

Enumerating every simple path is exponential in the worst case. This is fine for small graphs and bounded depth (add `WHERE cardinality(r.path) < 6`); for real shortest-path work on large graphs use a graph extension (pgRouting, Apache AGE) or SQL/PGQ graph queries (SQL:2023 Part 16, available in Oracle 23ai) rather than path enumeration.

### 13.4 SEARCH DEPTH FIRST / BREADTH FIRST (SQL standard, PostgreSQL 14+)

The SQL standard's `SEARCH` clause generates a sort column so that ordering by it yields depth-first or breadth-first order, without building the array yourself:

```sql
WITH RECURSIVE tree (category_id, name, parent_id) AS (
    SELECT category_id, name, parent_id FROM categories WHERE parent_id IS NULL
    UNION ALL
    SELECT c.category_id, c.name, c.parent_id
    FROM categories c JOIN tree t ON c.parent_id = t.category_id
) SEARCH DEPTH FIRST BY category_id SET dfs_order
SELECT category_id, name, dfs_order
FROM tree
ORDER BY dfs_order;
```

```text
 category_id |    name     |   dfs_order   
-------------+-------------+---------------
           1 | Electronics | {(1)}
           2 | Computers   | {(1),(2)}
           3 | Laptops     | {(1),(2),(3)}
           4 | Accessories | {(1),(2),(4)}
           5 | Audio       | {(1),(5)}
           6 | Home        | {(6)}
           7 | Kitchen     | {(6),(7)}
           8 | Books       | {(8)}
(8 rows)
```

`dfs_order` is an array of `category_id` values from the root down (PostgreSQL implements it as an array of records), the same thing as `sort_path` in 12.3. Breadth-first order lists every level before the next one:

```sql
WITH RECURSIVE tree (category_id, name, parent_id) AS (
    SELECT category_id, name, parent_id FROM categories WHERE parent_id IS NULL
    UNION ALL
    SELECT c.category_id, c.name, c.parent_id
    FROM categories c JOIN tree t ON c.parent_id = t.category_id
) SEARCH BREADTH FIRST BY category_id SET bfs_order
SELECT category_id, name, bfs_order
FROM tree
ORDER BY bfs_order;
```

```text
 category_id |    name     | bfs_order 
-------------+-------------+-----------
           1 | Electronics | (0,1)
           6 | Home        | (0,6)
           8 | Books       | (0,8)
           2 | Computers   | (1,2)
           5 | Audio       | (1,5)
           7 | Kitchen     | (1,7)
           3 | Laptops     | (2,3)
           4 | Accessories | (2,4)
(8 rows)
```

The breadth-first sort column is a record `(depth, category_id)`, so it doubles as a depth counter (starting at 0). Note that the actual *execution* of a recursive CTE is always breadth-first (one level per iteration); `SEARCH` only controls the order you can sort by.

### 13.5 The CYCLE clause (SQL standard, PostgreSQL 14+)

`CYCLE col SET is_cycle USING path` makes PostgreSQL track the visited values of `col` in an array column `path`, and mark a row `is_cycle = true` when it revisits one; rows marked as cycles are emitted once but not expanded further:

```sql
WITH RECURSIVE walk (src, dst, hops) AS (
    SELECT src, dst, 1 FROM flights WHERE src = 'MXP'
    UNION ALL
    SELECT f.src, f.dst, w.hops + 1
    FROM walk w JOIN flights f ON f.src = w.dst
) CYCLE dst SET is_cycle USING path
SELECT src, dst, hops, is_cycle, path
FROM walk
ORDER BY hops, src, dst;
```

```text
 src | dst | hops | is_cycle |                 path                  
-----+-----+------+----------+---------------------------------------
 MXP | CDG |    1 | f        | {(CDG)}
 MXP | FCO |    1 | f        | {(FCO)}
 CDG | LHR |    2 | f        | {(CDG),(LHR)}
 CDG | MAD |    2 | f        | {(CDG),(MAD)}
 FCO | MAD |    2 | f        | {(FCO),(MAD)}
 LHR | BER |    3 | f        | {(CDG),(LHR),(BER)}
 LHR | MXP |    3 | f        | {(CDG),(LHR),(MXP)}
 MAD | LHR |    3 | f        | {(FCO),(MAD),(LHR)}
 MAD | LHR |    3 | f        | {(CDG),(MAD),(LHR)}
 LHR | BER |    4 | f        | {(CDG),(MAD),(LHR),(BER)}
 LHR | BER |    4 | f        | {(FCO),(MAD),(LHR),(BER)}
 LHR | MXP |    4 | f        | {(CDG),(MAD),(LHR),(MXP)}
 LHR | MXP |    4 | f        | {(FCO),(MAD),(LHR),(MXP)}
 MXP | CDG |    4 | t        | {(CDG),(LHR),(MXP),(CDG)}
 MXP | FCO |    4 | f        | {(CDG),(LHR),(MXP),(FCO)}
 FCO | MAD |    5 | f        | {(CDG),(LHR),(MXP),(FCO),(MAD)}
 MXP | CDG |    5 | t        | {(CDG),(MAD),(LHR),(MXP),(CDG)}
 MXP | CDG |    5 | f        | {(FCO),(MAD),(LHR),(MXP),(CDG)}
 MXP | FCO |    5 | t        | {(FCO),(MAD),(LHR),(MXP),(FCO)}
 MXP | FCO |    5 | f        | {(CDG),(MAD),(LHR),(MXP),(FCO)}
 CDG | LHR |    6 | t        | {(FCO),(MAD),(LHR),(MXP),(CDG),(LHR)}
 CDG | MAD |    6 | t        | {(FCO),(MAD),(LHR),(MXP),(CDG),(MAD)}
 FCO | MAD |    6 | t        | {(CDG),(MAD),(LHR),(MXP),(FCO),(MAD)}
 MAD | LHR |    6 | t        | {(CDG),(LHR),(MXP),(FCO),(MAD),(LHR)}
(24 rows)
```

Read the rows with `is_cycle = t`: their `dst` is already on their path (the first one, MXP > CDG at hop 4, returns to CDG after CDG > LHR > MXP). Such rows are emitted but not expanded, which is what ends the recursion. Filter them out with `WHERE NOT is_cycle` for the cycle-free walk. The full syntax is `CYCLE col [, ...] SET mark_col [TO value DEFAULT value] USING path_col`; the default mark values are `true`/`false`. `SEARCH` and `CYCLE` can be combined (`SEARCH` first).

Notice that the cycle check is on `dst` only: it stops when an airport repeats. The anchor's `src` (MXP) is not in `path`, which is why the walk reached MXP once (`is_cycle = f` at hop 3) before the next repetition was detected. Seed the anchor with a row for the start node itself if the start must count as visited.

### 13.6 Cycle handling in MariaDB, MySQL and SQLite

**MariaDB 10.5.2+** implements a restricted form of the standard clause: `CYCLE col_list RESTRICT`. There is no mark or path column; rows that would repeat the `col_list` values are simply not produced:

MariaDB 11.4:

```sql
CREATE TABLE flights (src varchar(3), dst varchar(3), km int, PRIMARY KEY (src, dst));
INSERT INTO flights VALUES
 ('MXP', 'CDG',  640), ('MXP', 'FCO',  480), ('FCO', 'MAD', 1360),
 ('CDG', 'LHR',  350), ('CDG', 'MAD', 1050), ('LHR', 'MXP',  960),
 ('MAD', 'LHR', 1260), ('LHR', 'BER',  930);

WITH RECURSIVE walk (airport, hops) AS (
    SELECT 'MXP', 0
    UNION ALL
    SELECT f.dst, w.hops + 1 FROM walk w JOIN flights f ON f.src = w.airport
) CYCLE airport RESTRICT
SELECT airport, hops FROM walk ORDER BY hops, airport;
```

```text
+---------+------+
| airport | hops |
+---------+------+
| MXP     |    0 |
| CDG     |    1 |
| FCO     |    1 |
| LHR     |    2 |
| MAD     |    2 |
| BER     |    3 |
+---------+------+
```

Each airport appears exactly once, at its smallest hop count: in practice MariaDB discards any new row whose `CYCLE` columns match a row already produced, so it behaves like reachability with `UNION` (13.2) on those columns rather than per-path tracking. To enumerate routes in MariaDB, use the manual path technique below.

**MySQL 8.4 and SQLite** have no `CYCLE` clause. Carry the path as a delimited string and test membership. MySQL with `FIND_IN_SET` (comma-separated list):

MySQL 8.4:

```sql
CREATE TABLE flights (src varchar(3), dst varchar(3), km int, PRIMARY KEY (src, dst));
INSERT INTO flights VALUES
 ('MXP', 'CDG',  640), ('MXP', 'FCO',  480), ('FCO', 'MAD', 1360),
 ('CDG', 'LHR',  350), ('CDG', 'MAD', 1050), ('LHR', 'MXP',  960),
 ('MAD', 'LHR', 1260), ('LHR', 'BER',  930);

WITH RECURSIVE routes (dst, path, total_km) AS (
    SELECT dst, CAST(CONCAT(src, ',', dst) AS CHAR(1000)), km
    FROM flights WHERE src = 'MXP'
    UNION ALL
    SELECT f.dst, CONCAT(r.path, ',', f.dst), r.total_km + f.km
    FROM routes r JOIN flights f ON f.src = r.dst
    WHERE FIND_IN_SET(f.dst, r.path) = 0
)
SELECT REPLACE(path, ',', ' > ') AS route, total_km
FROM routes WHERE dst = 'BER' ORDER BY total_km;
```

```text
+-----------------------------+----------+
| route                       | total_km |
+-----------------------------+----------+
| MXP > CDG > LHR > BER       |     1920 |
| MXP > CDG > MAD > LHR > BER |     3880 |
| MXP > FCO > MAD > LHR > BER |     4030 |
+-----------------------------+----------+
```

SQLite, with `instr()` on a path delimited at both ends (so that `'MXP'` cannot match inside a longer code):

```sql
CREATE TABLE flights (src text, dst text, km int, PRIMARY KEY (src, dst));
INSERT INTO flights VALUES
 ('MXP', 'CDG',  640), ('MXP', 'FCO',  480), ('FCO', 'MAD', 1360),
 ('CDG', 'LHR',  350), ('CDG', 'MAD', 1050), ('LHR', 'MXP',  960),
 ('MAD', 'LHR', 1260), ('LHR', 'BER',  930);

WITH RECURSIVE routes (dst, path, total_km) AS (
    SELECT dst, '/' || src || '/' || dst || '/', km FROM flights WHERE src = 'MXP'
    UNION ALL
    SELECT f.dst, r.path || f.dst || '/', r.total_km + f.km
    FROM routes r JOIN flights f ON f.src = r.dst
    WHERE instr(r.path, '/' || f.dst || '/') = 0
)
SELECT path, total_km FROM routes WHERE dst = 'BER' ORDER BY total_km;
```

```text
╭───────────────────────┬──────────╮
│         path          │ total_km │
╞═══════════════════════╪══════════╡
│ /MXP/CDG/LHR/BER/     │     1920 │
│ /MXP/CDG/MAD/LHR/BER/ │     3880 │
│ /MXP/FCO/MAD/LHR/BER/ │     4030 │
╰───────────────────────┴──────────╯
```

The delimiter trick matters: a membership test of `'AB'` in the path `'XAB,C'` with plain `LIKE '%AB%'` gives a false positive.

### 13.7 Bill of materials

A bill of materials (BOM) is a hierarchy where each edge carries a **quantity**: a bike needs 2 wheels, each wheel needs 32 spokes. "How many spokes for 10 bikes" multiplies quantities along each path and sums over all paths that reach the same part. Parts can appear in several assemblies (a bolt in the frame and in the wheel), so this is a directed acyclic graph, not a tree.

```sql
CREATE TABLE parts (part text PRIMARY KEY, unit_cost numeric(8,2));  -- cost only for purchased parts
CREATE TABLE bom (assembly text REFERENCES parts, component text REFERENCES parts,
                  qty int NOT NULL, PRIMARY KEY (assembly, component));
INSERT INTO parts VALUES
 ('bike', NULL), ('frame', NULL), ('wheel', NULL), ('handlebar', 18.00),
 ('tube', 4.50), ('spoke', 0.30), ('rim', 22.00), ('hub', 15.00), ('bolt', 0.10);
INSERT INTO bom VALUES
 ('bike', 'frame', 1), ('bike', 'wheel', 2), ('bike', 'handlebar', 1), ('bike', 'bolt', 4),
 ('frame', 'tube', 3), ('frame', 'bolt', 6),
 ('wheel', 'rim', 1), ('wheel', 'hub', 1), ('wheel', 'spoke', 32), ('wheel', 'bolt', 2);

WITH RECURSIVE explode (component, qty, level, path) AS (
    SELECT component, qty, 1, 'bike > ' || component
    FROM bom WHERE assembly = 'bike'
    UNION ALL
    SELECT b.component, e.qty * b.qty, e.level + 1, e.path || ' > ' || b.component
    FROM explode e JOIN bom b ON b.assembly = e.component
)
SELECT level, path, qty AS qty_per_bike
FROM explode
ORDER BY path;
```

```text
CREATE TABLE
CREATE TABLE
INSERT 0 9
INSERT 0 10
 level |         path         | qty_per_bike 
-------+----------------------+--------------
     1 | bike > bolt          |            4
     1 | bike > frame         |            1
     2 | bike > frame > bolt  |            6
     2 | bike > frame > tube  |            3
     1 | bike > handlebar     |            1
     1 | bike > wheel         |            2
     2 | bike > wheel > bolt  |            4
     2 | bike > wheel > hub   |            2
     2 | bike > wheel > rim   |            2
     2 | bike > wheel > spoke |           64
(10 rows)
```

The `bolt` appears on three paths. Aggregate over paths for the shopping list of purchased (leaf) parts for 10 bikes, and the material cost:

```sql
WITH RECURSIVE explode (component, qty) AS (
    SELECT component, qty FROM bom WHERE assembly = 'bike'
    UNION ALL
    SELECT b.component, e.qty * b.qty
    FROM explode e JOIN bom b ON b.assembly = e.component
)
SELECT e.component,
       sum(e.qty)                    AS per_bike,
       10 * sum(e.qty)               AS for_10_bikes,
       p.unit_cost,
       sum(e.qty) * p.unit_cost      AS cost_per_bike
FROM explode e
JOIN parts p ON p.part = e.component
WHERE NOT EXISTS (SELECT 1 FROM bom b WHERE b.assembly = e.component)   -- leaves only
GROUP BY e.component, p.unit_cost
ORDER BY cost_per_bike DESC;
```

```text
 component | per_bike | for_10_bikes | unit_cost | cost_per_bike 
-----------+----------+--------------+-----------+---------------
 rim       |        2 |           20 |     22.00 |         44.00
 hub       |        2 |           20 |     15.00 |         30.00
 spoke     |       64 |          640 |      0.30 |         19.20
 handlebar |        1 |           10 |     18.00 |         18.00
 tube      |        3 |           30 |      4.50 |         13.50
 bolt      |       14 |          140 |      0.10 |          1.40
(6 rows)
```

The total material cost per bike is then one more `sum` (or `sum(...) OVER ()` next to each line):

```sql
WITH RECURSIVE explode (component, qty) AS (
    SELECT component, qty FROM bom WHERE assembly = 'bike'
    UNION ALL
    SELECT b.component, e.qty * b.qty FROM explode e JOIN bom b ON b.assembly = e.component
)
SELECT sum(e.qty * p.unit_cost) AS material_cost_per_bike
FROM explode e JOIN parts p ON p.part = e.component
WHERE p.unit_cost IS NOT NULL;
```

```text
 material_cost_per_bike 
------------------------
                 126.10
(1 row)
```

"Where used" is the same query upside down: start from a component and follow `bom` from component to assembly to find every product that contains it.

## 14. Recursion limits and termination

A recursive CTE ends when a step produces no rows. Bugs (a missing condition, a cycle) make it run until something stops it, and that something differs by engine:

| Engine | Built-in limit | What happens at the limit | How to change |
|---|---|---|---|
| PostgreSQL 19 | none | runs until memory/disk or `statement_timeout` | `SET statement_timeout = '5s'`; a `LIMIT` in the outer query (`UNION ALL` only) |
| MySQL 8.4 | `cte_max_recursion_depth` = 1000 iterations | **error** 3636 | `SET SESSION cte_max_recursion_depth = 100000;` or `/*+ SET_VAR(cte_max_recursion_depth = 100000) */`; `LIMIT` inside the CTE (8.0.19+); `max_execution_time` |
| MariaDB 11.4 | `max_recursive_iterations` = 1000 | **stops silently** with a warning; the result is truncated | `SET SESSION max_recursive_iterations = 100000;` |
| SQLite 3.55 | none | runs forever | `LIMIT` in the recursive CTE (SQLite honours it as a row cap) |
| SQL Server 2025 | 100 levels | error 530 | `OPTION (MAXRECURSION n)`, 0 = unlimited |
| Oracle 23ai | none (cycle detection with `CYCLE` clause) | error ORA-32044 on cycles without `CYCLE` | `CYCLE` clause |

MySQL's error, counting to 2000 with the default limit:

MySQL 8.4:

```sql
WITH RECURSIVE t (n) AS (
    SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 2000
)
SELECT count(*) FROM t;
```

```text
ERROR 3636 (HY000) at line 1: Recursive query aborted after 1001 iterations. Try increasing @@cte_max_recursion_depth to a larger value.
```

Raising the limit for the session, or for one statement with an optimizer hint, fixes it:

```sql
SET SESSION cte_max_recursion_depth = 5000;
WITH RECURSIVE t (n) AS (
    SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 2000
)
SELECT count(*) FROM t;

SET SESSION cte_max_recursion_depth = DEFAULT;
WITH RECURSIVE t (n) AS (
    SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 2000
)
SELECT /*+ SET_VAR(cte_max_recursion_depth = 5000) */ count(*) FROM t;
```

```text
+----------+
| count(*) |
+----------+
|     2000 |
+----------+
+----------+
| count(*) |
+----------+
|     2000 |
+----------+
```

MySQL 8.0.19+ also accepts `LIMIT` inside the recursive CTE, which caps the number of rows and so ends an otherwise endless recursion:

```sql
WITH RECURSIVE t (n) AS (
    SELECT 1 UNION ALL SELECT n + 1 FROM t LIMIT 5
)
SELECT * FROM t;
```

```text
+------+
| n    |
+------+
|    1 |
|    2 |
|    3 |
|    4 |
|    5 |
+------+
```

MariaDB is the dangerous one: the same 2000-row count returns **1001** and only a warning says the result is incomplete. Always check warnings, or raise the variable, when a recursive query might be deep:

MariaDB 11.4:

```sql
WITH RECURSIVE t (n) AS (
    SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 2000
)
SELECT count(*) FROM t;
SHOW WARNINGS;
```

```text
+----------+
| count(*) |
+----------+
|     1001 |
+----------+
+---------+------+-------------------------------------------------------------------------------------------------------------------------+
| Level   | Code | Message                                                                                                                 |
+---------+------+-------------------------------------------------------------------------------------------------------------------------+
| Warning | 1931 | Query execution was interrupted. The query exceeded max_recursive_iterations = 1000. The query result may be incomplete |
+---------+------+-------------------------------------------------------------------------------------------------------------------------+
```

SQLite has no limit at all; a `LIMIT` on the recursive `SELECT` (SQLite allows `ORDER BY` and `LIMIT` there) bounds it:

```sql
WITH RECURSIVE t (n) AS (
    SELECT 1 UNION ALL SELECT n + 1 FROM t LIMIT 5
)
SELECT group_concat(n) AS numbers FROM t;
```

```text
╭───────────╮
│  numbers  │
╞═══════════╡
│ 1,2,3,4,5 │
╰───────────╯
```

In PostgreSQL, guard exploratory queries on data that might contain cycles with a depth column and a hard cap in the recursive term (`WHERE depth < 50`), plus `statement_timeout`:

```sql
SET statement_timeout = '200ms';
WITH RECURSIVE forever (n) AS (
    SELECT 1 UNION ALL SELECT n + 1 FROM forever
)
SELECT count(*) FROM forever;
RESET statement_timeout;
```

```text
SET
ERROR:  canceling statement due to statement timeout
RESET
```

The `count(*)` needs every row, so the outer query cannot stop early and the timeout is what ends it. A depth cap is still the better habit: it states the intended maximum in the query itself.

SQL Server's syntax, for reference:

```sql
-- SQL Server 2025 (not run): no RECURSIVE keyword, default limit 100 levels
WITH t (n) AS (
    SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 2000
)
SELECT COUNT(*) FROM t
OPTION (MAXRECURSION 5000);
```

## 15. Dialect support summary

All four engines implement the core of SQL:2003 window functions and SQL:1999 CTEs; the differences are in the newer and optional parts. Everything in this table was checked on the versions named at the top of the guide.

### 15.1 Window functions

| Feature | PostgreSQL 19 | MySQL 8.4 | MariaDB 11.4 | SQLite 3.55 |
|---|---|---|---|---|
| Window functions (first version) | yes (8.4) | yes (8.0) | yes (10.2) | yes (3.25) |
| `WINDOW` clause, window inheritance | yes | yes | yes | yes |
| `ROWS` / `RANGE` frames | yes | yes | yes | yes |
| `RANGE` with numeric offset | yes | yes | yes | yes |
| `RANGE` with `INTERVAL` offset on dates | yes (`INTERVAL '30 days'`) | yes (`INTERVAL 30 DAY`) | no (use `TO_DAYS()`) | no (use `julianday()`) |
| `GROUPS` frames | yes | no | no | yes |
| `EXCLUDE CURRENT ROW / GROUP / TIES` | yes | no | no | yes |
| `NULLS FIRST / LAST` in window `ORDER BY` | yes | no | no | yes |
| `FILTER (WHERE ...)` on windowed aggregates | yes | no | no | yes |
| `IGNORE NULLS` / `RESPECT NULLS` | yes (new in 19) | no | no | no |
| `nth_value ... FROM LAST` | no | no | no | no |
| `count(DISTINCT x) OVER (...)` | no | no | no | no |
| String aggregation as window | `string_agg` yes | `GROUP_CONCAT` no; `JSON_ARRAYAGG` yes | `GROUP_CONCAT` no; `JSON_ARRAYAGG` no | `group_concat` yes |
| `percentile_cont` / `median` as window | no (aggregate only) | no | yes | no |
| Hypothetical-set `rank(x) WITHIN GROUP` | yes | no | no | no |
| `QUALIFY` | no | parsed, needs hypergraph optimizer (unavailable in release builds) | no | no |
| Early stop for `rn <= N` (run condition) | yes (15+) | no | no | no |

### 15.2 Common table expressions

| Feature | PostgreSQL 19 | MySQL 8.4 | MariaDB 11.4 | SQLite 3.55 |
|---|---|---|---|---|
| `WITH` (first version) | yes (8.4) | yes (8.0) | yes (10.2) | yes (3.8.3) |
| `WITH RECURSIVE` | yes | yes | yes | yes |
| Column list `name (a, b)` | yes | yes | yes | yes |
| `MATERIALIZED` / `NOT MATERIALIZED` | yes (12+) | no (hints `MERGE` / `NO_MERGE`) | no (`optimizer_switch`) | yes (3.35+) |
| Default for a CTE referenced once | inlined | merged if possible | merged if possible | flattened if possible |
| Data-modifying CTEs (`DELETE ... RETURNING` inside `WITH`) | yes | no | no | no |
| `WITH` before `UPDATE` / `DELETE` | yes | yes | no (only inside subqueries) | yes |
| `SEARCH DEPTH / BREADTH FIRST` | yes (14+) | no | no | no |
| `CYCLE` clause | full standard form (14+) | no | `CYCLE cols RESTRICT` only (10.5.2+) | no |
| `LIMIT` / `ORDER BY` inside recursive term | no | `LIMIT` yes (8.0.19+) | no | yes (both) |
| Default recursion limit | none | 1000 iterations, error | 1000 iterations, **silent truncation** + warning | none |
| Type of recursive columns | fixed by anchor; mismatch is an error | fixed by anchor; overflow is an error in strict mode | same as MySQL | dynamic |

### 15.3 SQL Server and Oracle in brief (not run)

| Topic | SQL Server 2025 | Oracle Database 23ai |
|---|---|---|
| `RECURSIVE` keyword | not used (`WITH name AS` is recursive if it references itself) | not used |
| `GROUPS` frames, `EXCLUDE` | no | `GROUPS` and `EXCLUDE` yes (21c+) |
| `IGNORE NULLS` | `first_value`, `last_value`, `lag`, `lead` (2022+) | yes, all value functions |
| `QUALIFY` | no | no |
| Cycle handling | no `CYCLE`; manual path string; `MAXRECURSION` | `SEARCH` and `CYCLE` clauses; `CONNECT BY` legacy syntax with `NOCYCLE` |
| `percentile_cont ... OVER (PARTITION BY ...)` | yes | yes |
| `WINDOW` clause | yes (2022+) | yes (21c+) |

```sql
-- Oracle Database 23ai (not run): legacy hierarchical query, still widely used
SELECT LEVEL, LPAD(' ', 2 * (LEVEL - 1)) || name AS org_chart,
       SYS_CONNECT_BY_PATH(name, ' > ')       AS chain
FROM employees
START WITH manager_id IS NULL
CONNECT BY NOCYCLE PRIOR employee_id = manager_id
ORDER SIBLINGS BY name;
```

Portability advice for both features is collected in [Dialects compared and portability](14-dialects-compared-and-portability.md). The short version: stick to `ROWS`/`RANGE` with numeric offsets, `PARTITION BY`/`ORDER BY`, the standard ranking/offset/value functions, plain `WITH` / `WITH RECURSIVE` with `UNION ALL`, anchor casts on every column whose width can grow, and manual path strings for cycle detection.

## Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Running total with the default frame over a non-unique `ORDER BY` | Tied rows show the same total; the total "jumps" | Add a unique tie-breaker to `ORDER BY`, or use `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` |
| `last_value(x) OVER (ORDER BY ...)` | Returns the current row's value | Frame `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`, or `first_value` with reversed order |
| `nth_value(x, 2)` with the default frame | NULL on the first row(s) | Use a full-partition frame |
| `row_number()` over a non-unique ordering | Different rows chosen between runs; flaky dedup and top-N | Add a unique column as last `ORDER BY` key |
| Window function in `WHERE` / `HAVING` / `GROUP BY` | `window functions are not allowed in WHERE` | Compute in a subquery or CTE, filter outside |
| Filtering in the same query level as the window | Ranks, `lag(…, 12)`, rolling sums computed over the filtered subset only | Compute windows in an inner query, filter in the outer one |
| `lag` over data with missing periods | Compares with the wrong month silently | Left-join a calendar first, or use a `RANGE` frame with an interval offset |
| `ROWS n PRECEDING` used as "the last n days" | Wrong when days are missing or repeated | `RANGE BETWEEN INTERVAL 'n days' PRECEDING AND CURRENT ROW` |
| `ntile` for value bands | Equal values split across buckets | `width_bucket()` for value ranges, or buckets from `cume_dist()` |
| `count(DISTINCT x) OVER (...)` | Error in every engine here | First-occurrence flag plus running sum (8.9) |
| Integer division in ratios | Percent of total is 0 | Multiply by `100.0` or cast; `NULLIF` the denominator |
| MySQL/MariaDB median with `/` | Positions like 2.5 never match `row_number()` | `floor()` or `DIV` for the positions |
| Recursive CTE without termination on cyclic data | Query never ends (PostgreSQL, SQLite), error (MySQL), silently truncated result (MariaDB) | Path array or `CYCLE` clause; depth cap; `statement_timeout` |
| `UNION` expected to stop cycles while carrying depth or path | Endless recursion | `UNION` only deduplicates whole rows; carry a path and test membership |
| Anchor column type too narrow (MySQL/MariaDB) | `Data too long for column 'path'` | `CAST(... AS CHAR(1000))` in the anchor |
| Anchor type differs from recursive term (PostgreSQL) | `column 1 has type integer in non-recursive term but type numeric overall` | Cast the anchor column (`1::numeric`, `date + interval` back to `::date`) |
| MariaDB `max_recursive_iterations` reached | Result silently incomplete; only a warning | Raise the variable; check `SHOW WARNINGS` |
| Relying on a CTE as an optimization fence (PostgreSQL 12+) | Old queries that depended on the fence get different plans | `AS MATERIALIZED` explicitly |
| Expecting a once-referenced CTE to be computed once | Volatile or expensive expression evaluated in a different place than expected | `AS MATERIALIZED` (PostgreSQL, SQLite) / `NO_MERGE` hint (MySQL) |
| Path string membership with plain `LIKE '%x%'` | False positives (`AB` found inside `XAB`) | Delimit both ends (`'/' || x || '/'`) or use `FIND_IN_SET` / arrays |

## Cheat sheet

```sql
-- Window anatomy
func(args) [FILTER (WHERE cond)] [IGNORE NULLS] OVER (
    [existing_window_name]
    [PARTITION BY expr, ...]
    [ORDER BY expr [ASC|DESC] [NULLS FIRST|LAST], ...]
    [{ROWS|RANGE|GROUPS} BETWEEN start AND end [EXCLUDE {CURRENT ROW|GROUP|TIES|NO OTHERS}]]
)
-- start/end: UNBOUNDED PRECEDING | n PRECEDING | CURRENT ROW | n FOLLOWING | UNBOUNDED FOLLOWING
-- default with ORDER BY:    RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW (peers included)
-- default without ORDER BY: whole partition

SELECT ..., sum(x) OVER w FROM t WINDOW w AS (PARTITION BY g ORDER BY d);   -- named window
OVER (w ROWS 2 PRECEDING)                                                    -- extend a named window

-- Ranking (ignore frame)
row_number() | rank() | dense_rank() | percent_rank() | cume_dist() | ntile(n)
-- Offset (ignore frame)
lag(x [, n [, default]])   lead(x [, n [, default]])
-- Value (use frame)
first_value(x)   last_value(x)   nth_value(x, n)

-- Recipes
sum(x)  OVER (ORDER BY d, id)                                   -- running total
sum(x)  OVER (PARTITION BY g ORDER BY d, id)                    -- running total per group
avg(x)  OVER (ORDER BY d ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)            -- 3-row moving avg
avg(x)  OVER (ORDER BY ts RANGE BETWEEN INTERVAL '7 days' PRECEDING AND CURRENT ROW)  -- 7-day window
100.0 * x / sum(x) OVER ()                                      -- percent of total
100.0 * x / sum(x) OVER (PARTITION BY g)                        -- percent of group
sum(sum(x)) OVER ()                                             -- window over aggregates
x - lag(x) OVER (ORDER BY month)                                -- month-over-month
lag(x, 12) OVER (ORDER BY month)                                -- same month last year
last_value(x) IGNORE NULLS OVER (ORDER BY ts)                   -- fill forward (PG 19)
max(x) OVER (PARTITION BY grp) with grp = count(x) OVER (ORDER BY ts)  -- portable fill forward
d - row_number() OVER (PARTITION BY u ORDER BY d)::int          -- island key (consecutive days)
CASE WHEN ts - lag(ts) OVER w <= gap THEN 0 ELSE 1 END AS new_s  -- step 1: session start flag (NULL -> 1)
sum(new_s) OVER w                                               -- step 2 (outer query): session number

-- Top-N per group / dedup
SELECT * FROM (SELECT t.*, row_number() OVER (PARTITION BY g ORDER BY score DESC, id) rn FROM t) s
WHERE rn <= 3;

-- CTEs
WITH a AS (...), b AS (SELECT ... FROM a) SELECT ... FROM b;
WITH a (col1, col2) AS (VALUES (1, 'x'), (2, 'y')) SELECT ...;
WITH a AS MATERIALIZED (...)      -- PG 12+, SQLite 3.35+: compute once, no pushdown
WITH a AS NOT MATERIALIZED (...)  -- inline even if referenced several times

-- Recursive CTE
WITH RECURSIVE r (id, depth, path) AS (
    SELECT id, 0, ARRAY[id] FROM t WHERE parent_id IS NULL        -- anchor
    UNION ALL
    SELECT t.id, r.depth + 1, r.path || t.id                       -- recursive term
    FROM t JOIN r ON t.parent_id = r.id
    WHERE t.id <> ALL (r.path) AND r.depth < 50                    -- cycle guard + depth cap
)
[SEARCH DEPTH FIRST BY id SET ord]           -- PG 14+
[CYCLE id SET is_cycle USING cyc_path]       -- PG 14+
SELECT * FROM r ORDER BY path;

-- MySQL/MariaDB path strings need: CAST(x AS CHAR(1000)) in the anchor
-- MySQL: SET SESSION cte_max_recursion_depth = N;   /*+ SET_VAR(cte_max_recursion_depth = N) */
-- MariaDB: SET SESSION max_recursive_iterations = N; CYCLE col RESTRICT
-- SQLite: LIMIT inside the recursive CTE caps it
-- SQL Server (not run): OPTION (MAXRECURSION N)
```

## Official references

* PostgreSQL 19: [Window Functions tutorial](https://www.postgresql.org/docs/19/tutorial-window.html), [Window Function Calls (syntax and frames)](https://www.postgresql.org/docs/19/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS), [Window Functions reference](https://www.postgresql.org/docs/19/functions-window.html), [SELECT: WINDOW clause](https://www.postgresql.org/docs/19/sql-select.html#SQL-WINDOW), [WITH Queries (Common Table Expressions)](https://www.postgresql.org/docs/19/queries-with.html), [Aggregate Functions](https://www.postgresql.org/docs/19/functions-aggregate.html)
* MySQL 8.4: [Window Functions](https://dev.mysql.com/doc/refman/8.4/en/window-functions.html), [Window Function Frame Specification](https://dev.mysql.com/doc/refman/8.4/en/window-functions-frames.html), [Named Windows](https://dev.mysql.com/doc/refman/8.4/en/window-functions-named-windows.html), [Window Function Restrictions](https://dev.mysql.com/doc/refman/8.4/en/window-function-restrictions.html), [WITH (Common Table Expressions)](https://dev.mysql.com/doc/refman/8.4/en/with.html), [Optimizing Derived Tables, View References and CTEs](https://dev.mysql.com/doc/refman/8.4/en/derived-table-optimization.html)
* MariaDB: [Window Functions Overview](https://mariadb.com/kb/en/window-functions-overview/), [Window Frames](https://mariadb.com/kb/en/window-frames/), [MEDIAN](https://mariadb.com/kb/en/median/), [PERCENTILE_CONT](https://mariadb.com/kb/en/percentile_cont/), [Recursive Common Table Expressions Overview](https://mariadb.com/kb/en/recursive-common-table-expressions-overview/), [max_recursive_iterations](https://mariadb.com/kb/en/server-system-variables/#max_recursive_iterations)
* SQLite: [Window Functions](https://www.sqlite.org/windowfunctions.html), [The WITH Clause](https://www.sqlite.org/lang_with.html), [Query Planner: subquery flattening and CTE materialization](https://www.sqlite.org/optoverview.html)
* SQL Server (not run): [OVER clause](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-over-clause-transact-sql), [WITH common_table_expression](https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql)
* Oracle (not run): [Analytic Functions](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/Analytic-Functions.html), [Recursive subquery factoring (SELECT)](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/SELECT.html)
