# Expressions and Built-in Functions

This guide covers everything that happens *inside* a column expression: operators and their precedence, conditional
expressions (`CASE`, `COALESCE`, `NULLIF`, `GREATEST`/`LEAST`), NULL-safe comparison, type casting and the implicit
conversions that surprise people, and the built-in numeric, string, pattern-matching and date/time functions. It goes
deep on date and time, because that is where most production bugs live: transaction timestamps versus wall clocks,
`timestamptz` semantics, daylight-saving gaps, month arithmetic, and calendars with no missing days. It ends with a dialect
comparison table for the functions you reach for most often.

Neighbouring topics live in sibling guides: the `SELECT` skeleton and basic `WHERE` logic in
[Fundamentals and SELECT](01-fundamentals-and-select.md); what each data type stores in
[Data types, tables and constraints](02-data-types-tables-and-constraints.md); aggregate functions such as `sum`, `avg`
and `string_agg` in [Aggregation and grouping](04-aggregation-and-grouping.md); window functions in
[Window functions and CTEs](06-window-functions-and-ctes.md); JSON, arrays and full-text search in
[JSON, arrays, full-text and special types](08-json-arrays-full-text-and-special-types.md); and why an expression
on an indexed column can disable the index in [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md).
All examples use the shop database described in [the sample database](00-sample-database.md).

> **Every example was run.** PostgreSQL 19.0 is the primary dialect; MySQL 8.4.13, MariaDB 11.4.14 and SQLite 3.55.0
> are shown where they differ. Outputs are copied from real runs: psql's aligned format (NULL displayed as `(null)`),
> `mysql --table` / `mariadb --table`, and `sqlite3 -box` with `.nullvalue NULL`. The PostgreSQL session time zone is
> `UTC` unless a section changes it. Outputs of `now()`, `random()` and similar will differ on your machine.
> SQL Server 2025 and Oracle 23ai snippets are labelled "(not run)".

## Table of Contents

1. [Operators and precedence](#1-operators-and-precedence)
2. [Conditional expressions](#2-conditional-expressions)
3. [NULL-safe and conditional comparisons](#3-null-safe-and-conditional-comparisons)
4. [Type casting and implicit conversion](#4-type-casting-and-implicit-conversion)
5. [Numeric functions](#5-numeric-functions)
6. [String functions](#6-string-functions)
7. [Pattern matching: LIKE, SIMILAR TO and regular expressions](#7-pattern-matching-like-similar-to-and-regular-expressions)
8. [Date and time: current time, fields and truncation](#8-date-and-time-current-time-fields-and-truncation)
9. [Date arithmetic, construction, formatting and parsing](#9-date-arithmetic-construction-formatting-and-parsing)
10. [Time zones](#10-time-zones)
11. [Generating series and calendars](#11-generating-series-and-calendars)
12. [Dates in MySQL, MariaDB and SQLite](#12-dates-in-mysql-mariadb-and-sqlite)
13. [Collation-aware comparison and accents](#13-collation-aware-comparison-and-accents)
14. [Dialect comparison table](#14-dialect-comparison-table)
15. [Common pitfalls](#common-pitfalls)
16. [Cheat sheet](#cheat-sheet)
17. [Official references](#official-references)

---

## 1. Operators and precedence

### 1.1 Arithmetic, bitwise and concatenation operators

An *expression* is anything that produces a value: a literal, a column, an operator applied to expressions, a function
call, a `CASE`, a subquery in parentheses. Operators are the smallest building blocks.

```sql
SELECT 2 + 3 * 4   AS a,
       (2 + 3) * 4 AS b,
       -2 ^ 2      AS c,
       2 ^ 3 ^ 2   AS d,
       7 / 2       AS e,
       7 % 3       AS f,
       -7 % 3      AS g;
```

```text
 a  | b  | c | d  | e | f | g  
----+----+---+----+---+---+----
 14 | 20 | 4 | 64 | 3 | 1 | -1
(1 row)
```

Four things deserve attention:

- `-2 ^ 2` is `4`, not `-4`. In PostgreSQL unary minus binds *tighter* than `^`, so this is `(-2) ^ 2`. In mathematics
  (and in Python) it is `-(2 ** 2)`. Write the parentheses.
- `2 ^ 3 ^ 2` is `64`: PostgreSQL's `^` is **left**-associative, `(2 ^ 3) ^ 2`. Mathematical convention is right
  associative (`2 ^ 9 = 512`).
- `7 / 2` is `3`. Dividing two integers is integer division in PostgreSQL, SQLite and SQL Server; in MySQL and MariaDB
  `/` always produces a decimal. See [5.2](#52-integer-division-and-numeric-precision).
- `-7 % 3` is `-1`: the sign of the result follows the dividend in every engine covered here (truncated division), not
  the mathematical modulo that is always non-negative.

PostgreSQL has a rich operator set beyond the standard ones:

```sql
SELECT 5 & 3 AS band, 5 | 3 AS bor, 5 # 3 AS bxor, ~5 AS bnot, 1 << 4 AS shl;
SELECT |/ 16 AS sqrt, ||/ 27 AS cbrt, @ -5 AS abs;
```

```text
 band | bor | bxor | bnot | shl 
------+-----+------+------+-----
    1 |   7 |    6 |   -6 |  16
(1 row)

 sqrt | cbrt | abs 
------+------+-----
    4 |    3 |   5
(1 row)
```

Note `#` for XOR: in MySQL `^` is XOR and `#` starts a comment. The prefix operators `|/`, `||/` and `@` exist but
the function forms `sqrt()`, `cbrt()` and `abs()` are clearer and portable.

The same arithmetic in MySQL (MariaDB prints identical results):

```sql
SELECT 2 + 3 * 4 AS a, 7 / 2 AS e, 7 DIV 2 AS div_, 7 % 3 AS f, -7 % 3 AS g, POW(2,3) AS p, 5 ^ 3 AS xor_;
```

MySQL 8.4:

```text
+----+--------+------+------+------+------+------+
| a  | e      | div_ | f    | g    | p    | xor_ |
+----+--------+------+------+------+------+------+
| 14 | 3.5000 |    3 |    1 |   -1 |    8 |    6 |
+----+--------+------+------+------+------+------+
```

`5 ^ 3` is `6` in MySQL because `^` is bitwise XOR there. Code that ports `^` from PostgreSQL silently computes
something else; use `POWER()` everywhere.

### 1.2 `||` is not concatenation everywhere

The ISO standard concatenation operator is `||`. PostgreSQL, SQLite and Oracle follow it. MySQL and MariaDB, by default,
treat `||` as logical `OR`:

```sql
SELECT 'a' || 'b' AS pipes, 1 || 0 AS pipes2, CONCAT('a', NULL) AS c;
```

MySQL 8.4 (MariaDB identical):

```text
+-------+--------+------+
| pipes | pipes2 | c    |
+-------+--------+------+
|     0 |      1 | NULL |
+-------+--------+------+
```

`'a' || 'b'` converts both strings to numbers (0 and 0) and ORs them, giving `0`. Enable `PIPES_AS_CONCAT` (part of
`ANSI` mode) to get standard behaviour:

```sql
SET sql_mode = CONCAT(@@sql_mode, ',PIPES_AS_CONCAT');
SELECT 'a' || 'b' AS pipes_now_concat, 'a' || NULL AS with_null;
```

MySQL 8.4:

```text
+------------------+-----------+
| pipes_now_concat | with_null |
+------------------+-----------+
| ab               | NULL      |
+------------------+-----------+
```

Also note that `+` never concatenates in MySQL (it is SQL Server's concatenation operator): `'Price: ' + 12.5` is the number
`12.5`, with a "Truncated incorrect DOUBLE value" warning. Use `CONCAT()` in MySQL-targeted code.

### 1.3 Precedence

PostgreSQL's operator precedence, from tightest to loosest (from the PostgreSQL 19 documentation, section 4.1.6):

| Operator | Associativity | Meaning |
|---|---|---|
| `.` | left | table/column name separator |
| `::` | left | PostgreSQL-style cast |
| `[ ]` | left | array element selection |
| `+ -` (unary) | right | unary plus and minus |
| `COLLATE` | left | collation selection |
| `AT` | left | `AT TIME ZONE`, `AT LOCAL` |
| `^` | left | exponentiation |
| `* / %` | left | multiplication, division, modulo |
| `+ -` (binary) | left | addition, subtraction |
| (any other operator) | left | `||`, `~`, `->`, `@>`, `&`, ... |
| `BETWEEN IN LIKE ILIKE SIMILAR` | | range, set membership, pattern match |
| `< > = <= >= <>` | | comparison |
| `IS ISNULL NOTNULL` | | `IS TRUE`, `IS NULL`, `IS DISTINCT FROM`, ... |
| `NOT` | right | logical negation |
| `AND` | left | logical conjunction |
| `OR` | left | logical disjunction |

Consequences you can verify:

```sql
SELECT 'a' || 1 + 2 AS concat_vs_plus,
       5 BETWEEN 10 AND 1 AS plain,
       5 BETWEEN SYMMETRIC 10 AND 1 AS symmetric_;
SELECT true OR false AND false AS r1, NOT true = false AS r2;
```

```text
 concat_vs_plus | plain | symmetric_ 
----------------+-------+------------
 a3             | f     | t
(1 row)

 r1 | r2 
----+----
 t  | t
(1 row)
```

- `'a' || 1 + 2` is `'a' || 3` because `+` binds tighter than the "any other operator" class that contains `||`.
- `true OR false AND false` is `true OR (false AND false)`: `AND` binds tighter than `OR`. Mixing them without
  parentheses in a `WHERE` clause is the classic bug: `WHERE status = 'paid' OR status = 'shipped' AND country = 'IT'`
  does not restrict paid orders to Italy.
- `NOT true = false` is `NOT (true = false)`, i.e. `true`. `NOT` is looser than comparison.
- `BETWEEN a AND b` requires `a <= b`; `BETWEEN SYMMETRIC` (PostgreSQL, standard) sorts the bounds for you.

MySQL has an extra trap: `!` is a high-precedence logical NOT, while `NOT` is low precedence:

```sql
SELECT NOT 1 = 2 AS not_prec, ! 1 = 2 AS bang_prec;
```

MySQL 8.4:

```text
+----------+-----------+
| not_prec | bang_prec |
+----------+-----------+
|        1 |         0 |
+----------+-----------+
```

`! 1 = 2` is `(!1) = 2`, i.e. `0 = 2`, i.e. `0`.

The `::` cast binds tighter than unary minus, so `-12.5::integer` is `-(12.5::integer)`. That happens to give the same
answer here, but `-1::text` fails ("operator does not exist: - text") while `(-1)::text` works.

---

## 2. Conditional expressions

### 2.1 Simple `CASE`

A simple `CASE` compares one expression against a list of values with `=`:

```sql
SELECT order_id, status,
       CASE status
           WHEN 'pending'   THEN 'awaiting payment'
           WHEN 'paid'      THEN 'to ship'
           WHEN 'cancelled' THEN 'closed'
           ELSE 'in fulfilment'
       END AS stage
FROM orders
WHERE order_id IN (4, 6, 9, 12, 13);
```

```text
 order_id |  status   |      stage       
----------+-----------+------------------
        4 | cancelled | closed
        6 | shipped   | in fulfilment
        9 | paid      | to ship
       12 | delivered | in fulfilment
       13 | pending   | awaiting payment
(5 rows)
```

Because the comparison is `=`, `CASE x WHEN NULL` never matches (NULL = NULL is unknown). Use a searched `CASE` with
`IS NULL`:

```sql
SELECT name, city,
       CASE city WHEN NULL THEN 'unknown' ELSE city END AS wrong,
       CASE WHEN city IS NULL THEN 'unknown' ELSE city END AS right_
FROM customers WHERE customer_id IN (7, 8);
```

```text
    name    |  city   |  wrong  | right_  
------------+---------+---------+---------
 Grace Lee  | Seattle | Seattle | Seattle
 Hugo Silva | (null)  | (null)  | unknown
(2 rows)
```

### 2.2 Searched `CASE`

A searched `CASE` evaluates independent boolean conditions top to bottom and returns the first match. Order the
branches from most to least specific:

```sql
SELECT name, price,
       CASE
           WHEN price >= 1000 THEN 'premium'
           WHEN price >= 100  THEN 'mid'
           WHEN price >= 30   THEN 'budget'
           ELSE 'cheap'
       END AS band
FROM products
ORDER BY price DESC
LIMIT 8;
```

```text
            name             |  price  |  band   
-----------------------------+---------+---------
 ProBook 16                  | 2199.00 | premium
 UltraBook 14                | 1299.00 | premium
 StudentBook 13              |  649.00 | mid
 Espresso Machine            |  399.00 | mid
 Noise-Cancelling Headphones |  249.00 | mid
 Mechanical Keyboard         |   89.00 | budget
 Bluetooth Speaker           |   79.00 | budget
 Chef Knife                  |   59.00 | budget
(8 rows)
```

Without `ELSE`, a `CASE` that matches nothing returns NULL:

```sql
SELECT name, stock, CASE WHEN stock = 0 THEN 'out' END AS flag
FROM products WHERE product_id IN (2, 3);
```

```text
      name      | stock |  flag  
----------------+-------+--------
 ProBook 16     |     5 | (null)
 StudentBook 13 |     0 | out
(2 rows)
```

### 2.3 `CASE` inside aggregates (pivoting and conditional counts)

`CASE` inside an aggregate is the portable way to count or sum a subset. PostgreSQL and SQLite also support the
standard `FILTER` clause, which is clearer (covered in [Aggregation and grouping](04-aggregation-and-grouping.md)):

```sql
SELECT count(*) FILTER (WHERE status = 'delivered')         AS delivered,
       sum(CASE WHEN status = 'delivered' THEN 1 ELSE 0 END) AS delivered_case,
       count(CASE WHEN status = 'cancelled' THEN 1 END)      AS cancelled
FROM orders;
```

```text
 delivered | delivered_case | cancelled 
-----------+----------------+-----------
        10 |             10 |         2
(1 row)
```

`count(CASE WHEN ... THEN 1 END)` works because `count(expr)` ignores NULLs and the missing `ELSE` yields NULL.

### 2.4 The result type of `CASE`

All branches must resolve to one type. PostgreSQL applies its `UNION`/`CASE` type-resolution rules and refuses
incompatible branches; MySQL picks a common type and converts silently:

```sql
SELECT CASE WHEN true THEN 1 ELSE 'one' END;
SELECT CASE WHEN true THEN 1 ELSE '2' END AS x,
       pg_typeof(CASE WHEN true THEN 1 ELSE 2.5 END);
```

```text
ERROR:  invalid input syntax for type integer: "one"
LINE 1: SELECT CASE WHEN true THEN 1 ELSE 'one' END;
                                          ^
 x | pg_typeof 
---+-----------
 1 | numeric
(1 row)
```

The untyped literal `'2'` is coerced to integer (it is a valid integer), `'one'` is not. Mixing `integer` and `numeric`
gives `numeric`. In MySQL, `CASE WHEN true THEN 1 ELSE 'one' END` returns `1` (typed as a string) with no complaint.

### 2.5 Evaluation order and short-circuiting

`CASE` evaluates only the branch it needs at run time, which is how you guard a division:

```sql
SELECT name, stock,
       CASE WHEN stock = 0 THEN NULL ELSE round(price / stock, 2) END AS price_per_unit_in_stock
FROM products WHERE product_id IN (2, 3);
```

```text
      name      | stock | price_per_unit_in_stock 
----------------+-------+-------------------------
 ProBook 16     |     5 |                  439.80
 StudentBook 13 |     0 |                  (null)
(2 rows)
```

But there are two documented exceptions in PostgreSQL. First, **constant subexpressions are folded at plan time**, before
any row is seen, so a constant that fails raises an error even in a branch that would never run:

```sql
SELECT CASE WHEN stock > 0 THEN 1 ELSE 1/0 END FROM products LIMIT 1;
SELECT CASE WHEN stock >= 0 THEN 'ok' ELSE (1 / (stock - stock))::text END AS r FROM products LIMIT 1;
```

```text
ERROR:  division by zero
 r  
----
 ok
(1 row)
```

Second, **aggregates are computed before the `CASE` that wraps them**, so a guarding `CASE` around an aggregate does not
protect the aggregate's argument:

```sql
SELECT CASE WHEN count(*) > 0 THEN 'ok' ELSE max(1 / (stock - stock))::text END AS r FROM products;
```

```text
ERROR:  division by zero
```

Put the guard inside the aggregate (`max(CASE WHEN ... END)`) or use `NULLIF` in the divisor.

### 2.6 `COALESCE`

`COALESCE(a, b, c, ...)` returns the first non-NULL argument, or NULL if all are NULL. It is standard and available
everywhere.

```sql
SELECT name, coalesce(city, 'unknown') AS city FROM customers WHERE customer_id IN (7, 8);
SELECT order_id, status, coalesce(shipped_at::text, 'not shipped') AS shipped
FROM orders WHERE order_id IN (8, 9, 17);
```

```text
    name    |  city   
------------+---------
 Grace Lee  | Seattle
 Hugo Silva | unknown
(2 rows)

 order_id |  status   |        shipped         
----------+-----------+------------------------
        8 | delivered | 2026-04-30 08:00:00+00
        9 | paid      | not shipped
       17 | cancelled | not shipped
(3 rows)
```

All arguments must share a type: `coalesce(shipped_at, 'not shipped')` fails in PostgreSQL because `'not shipped'`
is not a valid timestamp, hence the explicit cast to `text`. `COALESCE` is lazy: arguments after the first non-NULL one
are not evaluated, which even survives constant folding:

```sql
SELECT coalesce(NULL, NULL, 3, 1/0) AS lazy;
```

```text
 lazy 
------
    3
(1 row)
```

### 2.7 `NULLIF`

`NULLIF(a, b)` returns NULL if `a = b`, otherwise `a`. Its two everyday uses are guarding a division and normalising
sentinel values (empty strings, zeros, `'N/A'`) to NULL:

```sql
SELECT name, stock, price, round(price / NULLIF(stock, 0), 2) AS ratio
FROM products WHERE product_id IN (2, 3);
SELECT NULLIF('', '') IS NULL AS empty_to_null, NULLIF(1, 2) AS keeps;
```

```text
      name      | stock |  price  | ratio  
----------------+-------+---------+--------
 ProBook 16     |     5 | 2199.00 | 439.80
 StudentBook 13 |     0 |  649.00 | (null)
(2 rows)

 empty_to_null | keeps 
---------------+-------
 t             |     1
(1 row)
```

`NULLIF(a, b)` is shorthand for `CASE WHEN a = b THEN NULL ELSE a END`; `a` may be evaluated twice in some engines,
so avoid volatile expressions (such as `random()`) as the first argument.

### 2.8 `GREATEST` and `LEAST`, and their NULL behaviour

`GREATEST` and `LEAST` return the largest and smallest of their arguments. They were long a vendor extension and
were standardised in SQL:2023. The engines disagree on NULL:

```sql
SELECT greatest(3, 7, 5) AS g, least(3, 7, 5) AS l,
       greatest(3, NULL, 5) AS g_null, least(NULL, NULL) AS l_allnull;
```

PostgreSQL:

```text
 g | l | g_null | l_allnull 
---+---+--------+-----------
 7 | 3 |      5 | (null)
(1 row)
```

```sql
SELECT greatest(3, NULL, 5) AS g_null, least(3, NULL, 5) AS l_null;
```

MySQL 8.4 (MariaDB identical):

```text
+--------+--------+
| g_null | l_null |
+--------+--------+
|   NULL |   NULL |
+--------+--------+
```

SQLite has no `greatest`; the multi-argument forms of `max()` and `min()` play the role, and like MySQL they return
NULL if any argument is NULL:

```sql
SELECT max(3, NULL, 5) AS max_null, min(3, 7, 5) AS min_;
```

SQLite 3.55:

```text
╭──────────┬──────╮
│ max_null │ min_ │
╞══════════╪══════╡
│ NULL     │    3 │
╰──────────┴──────╯
```

| Engine | `GREATEST(3, NULL, 5)` | Rule |
|---|---|---|
| PostgreSQL | 5 | ignores NULLs; NULL only if all are NULL |
| SQL Server 2022+ | 5 | ignores NULLs |
| MySQL, MariaDB | NULL | any NULL makes the result NULL |
| Oracle | NULL | any NULL makes the result NULL |
| SQLite `max(a, b, ...)` | NULL | any NULL makes the result NULL |

A practical use: the latest event of an order, where `shipped_at` may be NULL. In PostgreSQL
`greatest(ordered_at, shipped_at)` just works:

```sql
SELECT order_id, ordered_at, shipped_at, greatest(ordered_at, shipped_at) AS last_event
FROM orders WHERE order_id IN (8, 9);
```

```text
 order_id |       ordered_at       |       shipped_at       |       last_event       
----------+------------------------+------------------------+------------------------
        8 | 2026-04-28 11:00:00+00 | 2026-04-30 08:00:00+00 | 2026-04-30 08:00:00+00
        9 | 2026-05-15 22:10:00+00 | (null)                 | 2026-05-15 22:10:00+00
(2 rows)
```

In MySQL, MariaDB, SQLite and Oracle you must write `GREATEST(ordered_at, COALESCE(shipped_at, ordered_at))` to get the
same result.

MySQL also compares mixed string and number arguments as strings, while MariaDB compares them as numbers:

```sql
SELECT greatest('10', 9) AS mixed, greatest(10, 9) AS nums, greatest('10', '9') AS strs;
```

MySQL 8.4:

```text
+-------+------+------+
| mixed | nums | strs |
+-------+------+------+
| 9     |   10 | 9    |
+-------+------+------+
```

MariaDB 11.4 returns `10` for `greatest('10', 9)`. Never mix types in `GREATEST`.

### 2.9 `IF`, `IIF`, `IFNULL`, `NVL` and friends

Every engine has shorthand functions. They are all expressible with `CASE` and `COALESCE`, which are portable.

```sql
SELECT IFNULL(NULL, 'x') AS ifn, IF(2 > 1, 'yes', 'no') AS if_, NULLIF(0, 0) AS nf;
SELECT order_id, IF(shipped_at IS NULL, 'open', 'shipped') AS state, IFNULL(shipped_at, 'n/a') AS shipped
FROM orders WHERE order_id IN (8, 9);
```

MySQL 8.4 (MariaDB identical):

```text
+-----+-----+------+
| ifn | if_ | nf   |
+-----+-----+------+
| x   | yes | NULL |
+-----+-----+------+
+----------+---------+---------------------+
| order_id | state   | shipped             |
+----------+---------+---------------------+
|        8 | shipped | 2026-04-30 08:00:00 |
|        9 | open    | n/a                 |
+----------+---------+---------------------+
```

MariaDB also accepts Oracle's `NVL` and `NVL2` in its default mode:

```sql
SELECT NVL(NULL, 'nvl') AS a, NVL2(NULL, 'not null', 'is null') AS b;
```

MariaDB 11.4:

```text
+-----+---------+
| a   | b       |
+-----+---------+
| nvl | is null |
+-----+---------+
```

SQLite has `ifnull`, `iif` and (since 3.48) `if` as an alias of `iif`; both accept two arguments, returning NULL when the
condition is false:

```sql
SELECT ifnull(NULL, 'x') AS ifn, iif(2 > 1, 'yes', 'no') AS iif_, if(1 > 2, 'a', 'b') AS if_alias,
       iif(1, 'a') AS two_arg, nullif(0, 0) AS nf, coalesce(NULL, 2) AS c;
```

SQLite 3.55:

```text
╭─────┬──────┬──────────┬─────────┬──────┬───╮
│ ifn │ iif_ │ if_alias │ two_arg │  nf  │ c │
╞═════╪══════╪══════════╪═════════╪══════╪═══╡
│ x   │ yes  │ b        │ a       │ NULL │ 2 │
╰─────┴──────┴──────────┴─────────┴──────┴───╯
```

| Purpose | Standard | PostgreSQL | MySQL / MariaDB | SQLite | SQL Server | Oracle |
|---|---|---|---|---|---|---|
| first non-NULL | `COALESCE` | `coalesce` | `COALESCE`, `IFNULL(a,b)` | `coalesce`, `ifnull` | `COALESCE`, `ISNULL(a,b)` | `COALESCE`, `NVL(a,b)` |
| NULL if equal | `NULLIF` | `nullif` | `NULLIF` | `nullif` | `NULLIF` | `NULLIF` |
| inline if | `CASE` | `CASE` | `IF(c,a,b)` | `iif(c,a,b)`, `if(...)` | `IIF(c,a,b)` | `CASE`, `DECODE` |
| non-null / null pick | `CASE` | `CASE` | `CASE` (MariaDB: `NVL2`) | `CASE` | `CASE` | `NVL2(x,a,b)` |
| largest / smallest | `GREATEST`, `LEAST` (SQL:2023) | yes | yes | `max(a,b)`, `min(a,b)` | yes (2022+) | yes |

Note the trap in SQL Server's `ISNULL(a, b)`: the result takes the type of `a`, so a longer `b` is truncated.
`COALESCE` uses normal type precedence.

```sql
-- SQL Server 2025 (not run)
DECLARE @c varchar(3) = NULL;
SELECT ISNULL(@c, 'unknown') AS isnull_truncates,   -- 'unk'
       COALESCE(@c, 'unknown') AS coalesce_ok;       -- 'unknown'
```

---

## 3. NULL-safe and conditional comparisons

### 3.1 Three-valued logic in one table

Any comparison with NULL yields NULL ("unknown"), and `WHERE` keeps only rows where the condition is true. That is why
`city <> 'Paris'` silently drops customers without a city:

```sql
SELECT count(*) FILTER (WHERE city <> 'Paris')                AS neq,
       count(*) FILTER (WHERE city IS DISTINCT FROM 'Paris')  AS distinct_
FROM customers;
```

```text
 neq | distinct_ 
-----+-----------
   8 |         9
(1 row)
```

There are 10 customers: one in Paris, one (Hugo) with NULL city. `<>` counts 8, `IS DISTINCT FROM` counts 9.

### 3.2 `IS [NOT] DISTINCT FROM`

The standard NULL-safe comparison treats NULL as a comparable value: two NULLs are "not distinct", NULL and a value are
"distinct", and the result is never NULL.

```sql
SELECT NULL = NULL AS eq,
       NULL IS DISTINCT FROM NULL AS dist,
       1 IS DISTINCT FROM NULL AS dist2,
       1 IS NOT DISTINCT FROM 1 AS ndist;
```

```text
   eq   | dist | dist2 | ndist 
--------+------+-------+-------
 (null) | f    | t     | t
(1 row)
```

The everyday use is change detection: "did this value change?" when either side may be NULL. Here we compare stored
cities with a batch of new values:

```sql
SELECT c.customer_id, c.city AS old_city, v.new_city,
       c.city <> v.new_city                AS plain_neq,
       c.city IS DISTINCT FROM v.new_city  AS changed
FROM customers c
JOIN (VALUES (7, 'Seattle'), (8, NULL), (9, 'Barcelona'), (10, NULL)) AS v(customer_id, new_city)
  USING (customer_id)
ORDER BY c.customer_id;
```

```text
 customer_id | old_city  | new_city  | plain_neq | changed 
-------------+-----------+-----------+-----------+---------
           7 | Seattle   | Seattle   | f         | f
           8 | (null)    | (null)    | (null)    | f
           9 | Madrid    | Barcelona | t         | t
          10 | Stockholm | (null)    | (null)    | t
(4 rows)
```

`<>` cannot tell you that customer 10 lost their city. `IS DISTINCT FROM` can.

### 3.3 Dialect equivalents

MySQL and MariaDB do not support `IS DISTINCT FROM`; they have the NULL-safe equality operator `<=>`:

```sql
SELECT NULL = NULL AS eq, NULL <=> NULL AS nse, 1 <=> NULL AS nse2, NOT (1 <=> NULL) AS distinct_;
```

MySQL 8.4 (MariaDB identical):

```text
+------+-----+------+-----------+
| eq   | nse | nse2 | distinct_ |
+------+-----+------+-----------+
| NULL |   1 |    0 |         1 |
+------+-----+------+-----------+
```

```sql
SELECT NULL IS NOT DISTINCT FROM NULL;
```

MySQL 8.4:

```text
ERROR 1064 (42000) at line 1: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'DISTINCT FROM NULL' at line 1
```

SQLite supports both the standard form and its own `IS` / `IS NOT`, which work on any values, not just NULL:

```sql
WITH v(customer_id, new_city) AS (VALUES (7, 'Seattle'), (8, NULL), (9, 'Barcelona'), (10, NULL))
SELECT c.customer_id, c.city AS old_city, v.new_city,
       c.city <> v.new_city     AS plain_neq,
       c.city IS NOT v.new_city AS changed
FROM customers c JOIN v USING (customer_id)
ORDER BY c.customer_id;
```

SQLite 3.55:

```text
╭─────────────┬───────────┬───────────┬───────────┬─────────╮
│ customer_id │ old_city  │ new_city  │ plain_neq │ changed │
╞═════════════╪═══════════╪═══════════╪═══════════╪═════════╡
│           7 │ Seattle   │ Seattle   │         0 │       0 │
│           8 │ NULL      │ NULL      │ NULL      │       0 │
│           9 │ Madrid    │ Barcelona │         1 │       1 │
│          10 │ Stockholm │ NULL      │ NULL      │       1 │
╰─────────────┴───────────┴───────────┴───────────┴─────────╯
```

| Engine | NULL-safe equal | NULL-safe not equal |
|---|---|---|
| Standard, PostgreSQL, SQLite 3.39+, SQL Server 2022+ | `a IS NOT DISTINCT FROM b` | `a IS DISTINCT FROM b` |
| MySQL, MariaDB | `a <=> b` | `NOT (a <=> b)` |
| SQLite | `a IS b` | `a IS NOT b` |
| Oracle 23ai | `DECODE(a, b, 1, 0) = 1` (DECODE treats NULLs as equal) | `DECODE(a, b, 1, 0) = 0` |

Performance note: PostgreSQL 19 rewrites `col IS NOT DISTINCT FROM <non-NULL constant>` to `col = constant`, so a
lookup against a literal can use an index. Between two columns, however, it cannot drive a hash join, merge join or index
lookup; the planner falls back to a nested loop with a join filter:

```sql
EXPLAIN (COSTS OFF) SELECT * FROM customers a JOIN customers b ON a.city IS NOT DISTINCT FROM b.city;
EXPLAIN (COSTS OFF) SELECT * FROM customers a JOIN customers b ON a.city = b.city;
```

```text
                      QUERY PLAN                       
-------------------------------------------------------
 Nested Loop
   Join Filter: (NOT (a.city IS DISTINCT FROM b.city))
   ->  Seq Scan on customers a
   ->  Materialize
         ->  Seq Scan on customers b
(5 rows)

             QUERY PLAN              
-------------------------------------
 Hash Join
   Hash Cond: (a.city = b.city)
   ->  Seq Scan on customers a
   ->  Hash
         ->  Seq Scan on customers b
(5 rows)
```

On large tables, rewrite a NULL-safe join as `a = b OR (a IS NULL AND b IS NULL)`, or join on `=` and handle the NULL
rows separately with `UNION ALL`. In MySQL and MariaDB, `col <=> constant` can use an index on `col`.

### 3.4 `IN`, `NOT IN` and NULL

`x IN (list)` is `x = v1 OR x = v2 OR ...`; `x NOT IN (list)` is `x <> v1 AND x <> v2 AND ...`. A NULL in the list makes
`NOT IN` unknown for every row that is not explicitly in the list:

```sql
SELECT NULL::int IN (1, NULL) AS in_null, 3 NOT IN (1, 2, NULL) AS not_in_null, 3 NOT IN (1, 2) AS not_in;
```

```text
 in_null | not_in_null | not_in 
---------+-------------+--------
 (null)  | (null)      | t
(1 row)
```

With a subquery, `WHERE id NOT IN (SELECT col FROM t)` returns **no rows at all** if `col` contains a single NULL. Use
`NOT EXISTS` instead; see [Joins, set operations and subqueries](03-joins-set-operations-and-subqueries.md).

### 3.5 Boolean tests

`IS TRUE`, `IS FALSE` and `IS UNKNOWN` (and their `NOT` forms) never return NULL, which makes them useful for
collapsing three-valued results into two:

```sql
SELECT 1 + 1 = 2 AND NOT false OR NULL AS mixed;
```

```text
 mixed 
-------
 t
(1 row)
```

`true OR NULL` is `true`; `false OR NULL` would be NULL. `(expr) IS NOT TRUE` is the clean way to say "false or
unknown", for example in a `CHECK`-like condition evaluated in a query.

---

## 4. Type casting and implicit conversion

### 4.1 Explicit casts: `CAST`, `::` and typed literals

The standard syntax is `CAST(expr AS type)`. PostgreSQL also has the postfix `expr::type` and the typed literal
`type 'string'` (standard for `DATE`, `TIME`, `TIMESTAMP`, `INTERVAL`; PostgreSQL accepts it for any type).

```sql
SELECT CAST('42' AS integer)       AS a,
       '42'::integer + 1           AS b,
       integer '42'                AS c,
       '2026-03-01'::date + 1      AS d,
       CAST(price AS integer)      AS e
FROM products WHERE product_id = 4;
```

```text
 a  | b  | c  |     d      | e  
----+----+----+------------+----
 42 | 43 | 42 | 2026-03-02 | 30
(1 row)
```

`CAST(29.90 AS integer)` gave `30`: numeric-to-integer casts **round** in PostgreSQL (half away from zero), they do
not truncate. A text that looks like a decimal is not a valid integer at all:

```sql
SELECT '12.7'::integer;
SELECT 12.7::integer AS rounds, -12.5::integer AS neg_rounds, 12.5::integer AS half, trunc(12.7)::integer AS trunc_first;
```

```text
ERROR:  invalid input syntax for type integer: "12.7"
LINE 1: SELECT '12.7'::integer;
               ^
 rounds | neg_rounds | half | trunc_first 
--------+------------+------+-------------
     13 |        -13 |   13 |          12
(1 row)
```

Booleans accept several spellings on input:

```sql
SELECT 'yes'::boolean AS y, 'off'::boolean AS off_, 1::boolean AS one;
```

```text
 y | off_ | one 
---+------+-----
 t | f    | t
(1 row)
```

### 4.2 Literal types and the `unknown` pseudo-type

A quoted literal in PostgreSQL starts life as type `unknown` and takes its type from context. Numeric literals get the
smallest fitting type: `integer`, then `bigint`, then `numeric`. A literal with a decimal point or exponent is
`numeric`, not floating point.

```sql
SELECT pg_typeof(1) AS t1, pg_typeof(1.0) AS t2, pg_typeof(1e0) AS t3, pg_typeof('a') AS t4, pg_typeof(2147483648) AS t5;
```

```text
   t1    |   t2    |   t3    |   t4    |   t5   
---------+---------+---------+---------+--------
 integer | numeric | numeric | unknown | bigint
(1 row)
```

Because an untyped literal adapts to the other operand, `'1' + 2` works but `'1' + '2'` does not:

```sql
SELECT '1' + 2 AS unknown_plus_int;
SELECT '1' + '2';
```

```text
 unknown_plus_int 
------------------
                3
(1 row)

ERROR:  operator is not unique: unknown + unknown
LINE 1: SELECT '1' + '2';
                   ^
DETAIL:  Could not choose a best candidate operator.
HINT:  You might need to add explicit type casts.
```

The same rule causes one of PostgreSQL's quieter surprises: comparing a `date` column with a literal that contains a
time. The literal is coerced to `date`, and the time part is **silently discarded**:

```sql
SELECT hired_on = '2018-03-01 15:00' AS date_vs_ts_literal FROM employees WHERE employee_id = 1;
SELECT hired_on = timestamp '2018-03-01 15:00' AS date_vs_ts FROM employees WHERE employee_id = 1;
```

```text
 date_vs_ts_literal 
--------------------
 t
(1 row)

 date_vs_ts 
------------
 f
(1 row)
```

With a typed `timestamp` literal the date is promoted to midnight and compared as timestamps, which is usually what
you meant.

### 4.3 PostgreSQL is strict about implicit casts

PostgreSQL has very few implicit casts between type categories. A typed value is not converted to text automatically
for function calls:

```sql
SELECT length(123);
SELECT 1 || 'x' AS ok;
```

```text
ERROR:  function length(integer) does not exist
LINE 1: SELECT length(123);
               ^
DETAIL:  No function of that name accepts the given argument types.
HINT:  You might need to add explicit type casts.
 ok 
----
 1x
(1 row)
```

`||` works with one non-text operand because there is a dedicated `anynonarray || text` operator. Comparing an integer
column with a malformed string literal is an error, not a silent non-match:

```sql
SELECT sku FROM products WHERE product_id = '4x';
```

```text
ERROR:  invalid input syntax for type integer: "4x"
LINE 1: SELECT sku FROM products WHERE product_id = '4x';
                                                    ^
```

Strictness costs a few casts and buys you errors at the right moment.

### 4.4 Validating input without an error

To test whether a string is a valid value of a type without raising an error (for example when cleaning imported
text), PostgreSQL 16+ has `pg_input_is_valid` and `pg_input_error_info`:

```sql
SELECT pg_input_is_valid('12x', 'integer') AS valid, pg_input_is_valid('2026-02-30', 'date') AS valid_date;
SELECT * FROM pg_input_error_info('2026-02-30', 'date');
```

```text
 valid | valid_date 
-------+------------
 f     | f
(1 row)

                     message                      | detail |  hint  | sql_error_code 
--------------------------------------------------+--------+--------+----------------
 date/time field value out of range: "2026-02-30" | (null) | (null) | 22008
(1 row)
```

A safe-cast pattern is `CASE WHEN pg_input_is_valid(s, 'integer') THEN s::integer END`. Other engines have dedicated
syntax; PostgreSQL 19 does not support the SQL-standard-style `CAST(... DEFAULT ... ON CONVERSION ERROR)`:

```sql
-- SQL Server 2025 (not run)
SELECT TRY_CAST('12x' AS int) AS t;                                   -- NULL
-- Oracle 23ai (not run)
SELECT CAST('12x' AS NUMBER DEFAULT NULL ON CONVERSION ERROR) FROM dual; -- NULL
SELECT VALIDATE_CONVERSION('12x' AS NUMBER) FROM dual;                -- 0
```

### 4.5 MySQL and MariaDB: silent conversion

MySQL converts freely between strings and numbers, takes the longest numeric prefix of a string, and reports problems
as *warnings*, which most client libraries never show.

```sql
SELECT 1 + '2abc' AS silent, '10' = 10.0 AS eq, 'abc' = 0 AS abc0;
SHOW WARNINGS;
```

MySQL 8.4:

```text
+--------+----+------+
| silent | eq | abc0 |
+--------+----+------+
|      3 |  1 |    1 |
+--------+----+------+
+---------+------+------------------------------------------+
| Level   | Code | Message                                  |
+---------+------+------------------------------------------+
| Warning | 1292 | Truncated incorrect DOUBLE value: '2abc' |
| Warning | 1292 | Truncated incorrect DOUBLE value: 'abc'  |
+---------+------+------------------------------------------+
```

`'abc' = 0` is true because `'abc'` converts to `0`. The consequence on real data is alarming: comparing a string column
with a number matches every row whose text does not start with a digit.

```sql
SELECT count(*) AS matched FROM products WHERE sku = 0;
SHOW WARNINGS LIMIT 2;
```

MySQL 8.4:

```text
+---------+
| matched |
+---------+
|      15 |
+---------+
+---------+------+---------------------------------------------+
| Level   | Code | Message                                     |
+---------+------+---------------------------------------------+
| Warning | 1292 | Truncated incorrect DOUBLE value: 'ACC-001' |
| Warning | 1292 | Truncated incorrect DOUBLE value: 'ACC-002' |
+---------+------+---------------------------------------------+
```

All 15 products match `sku = 0`. The same mismatch also disables the index: when a string column is compared to a
number, MySQL must convert every row, so the unique index on `sku` cannot be used.

```sql
EXPLAIN FORMAT=TREE SELECT * FROM products WHERE sku = 1;
EXPLAIN FORMAT=TREE SELECT * FROM products WHERE sku = 'ACC-001';
```

MySQL 8.4:

```text
+---------------------------------------------------------------------------------------------------------+
| EXPLAIN                                                                                                 |
+---------------------------------------------------------------------------------------------------------+
| -> Filter: (products.sku = 1)  (cost=1.75 rows=1.5)
    -> Table scan on products  (cost=1.75 rows=15)
 |
+---------------------------------------------------------------------------------------------------------+
+-------------------------------------------------------+
| EXPLAIN                                               |
+-------------------------------------------------------+
| -> Rows fetched before execution  (cost=0..0 rows=1)
 |
+-------------------------------------------------------+
```

The opposite direction (integer column, string literal) is safe for indexing: the constant is converted once.

`CAST` in MySQL uses its own type names (`SIGNED`, `UNSIGNED`, `DECIMAL`, `CHAR`, `DATE`, `DATETIME`, `DOUBLE`,
`JSON`) and also truncates silently:

```sql
SELECT CAST('42' AS SIGNED) AS a, CAST('12.7' AS SIGNED) AS b, CAST(12.7 AS SIGNED) AS c,
       CAST('12abc' AS UNSIGNED) AS d, CAST('2026-03-01' AS DATE) + INTERVAL 1 DAY AS e;
SHOW WARNINGS;
SELECT CAST(1 AS CHAR) AS s, CAST('3.14159' AS DECIMAL(5,2)) AS dec_, CAST(-1 AS UNSIGNED) AS wrap, CONVERT('42', SIGNED) AS conv;
```

MySQL 8.4 (MariaDB identical):

```text
+----+----+----+----+------------+
| a  | b  | c  | d  | e          |
+----+----+----+----+------------+
| 42 | 12 | 13 | 12 | 2026-03-02 |
+----+----+----+----+------------+
+---------+------+--------------------------------------------+
| Level   | Code | Message                                    |
+---------+------+--------------------------------------------+
| Warning | 1292 | Truncated incorrect INTEGER value: '12.7'  |
| Warning | 1292 | Truncated incorrect INTEGER value: '12abc' |
+---------+------+--------------------------------------------+
+------+------+----------------------+------+
| s    | dec_ | wrap                 | conv |
+------+------+----------------------+------+
| 1    | 3.14 | 18446744073709551615 |   42 |
+------+------+----------------------+------+
```

Note the inconsistency: the *string* `'12.7'` truncates to 12, the *number* `12.7` rounds to 13. And `CAST(-1 AS UNSIGNED)`
wraps around to 2^64 - 1.

On writes, strict SQL mode (`STRICT_TRANS_TABLES`, the default) turns these warnings into errors. Without it, bad data
is quietly mangled:

```sql
CREATE TEMPORARY TABLE conv (n INT, d DECIMAL(5,2), s VARCHAR(5));
SET SESSION sql_mode = '';
INSERT INTO conv VALUES ('12abc', 1234.567, 'toolongvalue');
SHOW WARNINGS;
SELECT * FROM conv;
```

MySQL 8.4:

```text
+---------+------+--------------------------------------------+
| Level   | Code | Message                                    |
+---------+------+--------------------------------------------+
| Warning | 1265 | Data truncated for column 'n' at row 1     |
| Warning | 1264 | Out of range value for column 'd' at row 1 |
| Warning | 1265 | Data truncated for column 's' at row 1     |
+---------+------+--------------------------------------------+
+------+--------+-------+
| n    | d      | s     |
+------+--------+-------+
|   12 | 999.99 | toolo |
+------+--------+-------+
```

With the default strict mode the same `INSERT` fails with `ERROR 1265 (01000): Data truncated for column 'n' at row 1`.
Never run production MySQL with an empty `sql_mode`.

### 4.6 SQLite: type affinity

SQLite stores a type per *value*, not per column. A column's declared type only gives it an *affinity*, a preference
that SQLite applies when it can convert the incoming value losslessly. The shop tables use `STRICT`, which enforces
declared types; ordinary tables do not:

```sql
CREATE TEMP TABLE affinity_demo (i INTEGER, r REAL, t TEXT, n NUMERIC, b BLOB);
INSERT INTO affinity_demo VALUES ('42', '42', 42, '42.0', '42'), ('abc', '1e3', 1.5, '3.14', 42), ('007', NULL, '007', '007', x'00');
SELECT i, typeof(i), r, typeof(r), t, typeof(t), n, typeof(n), typeof(b) AS tb FROM affinity_demo;
```

SQLite 3.55:

```text
╭─────┬───────────┬────────┬───────────┬─────┬───────────┬──────┬───────────┬─────────╮
│  i  │ typeof(i) │   r    │ typeof(r) │  t  │ typeof(t) │  n   │ typeof(n) │   tb    │
╞═════╪═══════════╪════════╪═══════════╪═════╪═══════════╪══════╪═══════════╪═════════╡
│  42 │ integer   │   42.0 │ real      │ 42  │ text      │   42 │ integer   │ text    │
│ abc │ text      │ 1000.0 │ real      │ 1.5 │ text      │ 3.14 │ real      │ integer │
│   7 │ integer   │ NULL   │ null      │ 007 │ text      │    7 │ integer   │ blob    │
╰─────┴───────────┴────────┴───────────┴─────┴───────────┴──────┴───────────┴─────────╯
```

- `'abc'` in an `INTEGER` column is stored as text: no error, no warning.
- `'007'` in an `INTEGER` or `NUMERIC` column becomes the integer `7`, losing the leading zeros (store codes as `TEXT`).
- `'42.0'` in a `NUMERIC` column becomes integer `42`.
- A `BLOB` column (no affinity) keeps whatever it receives.

Comparisons also apply affinity: a `TEXT` column compared with a number converts the number to text first, so both
`t = 42` and `t = '42'` match one row. A literal compared with a literal gets no conversion at all, and in SQLite's
type order every number is less than every text value:

```sql
SELECT '10' = 10 AS lit_eq, 0.1 + 0.2 = 0.3 AS float_eq;
```

SQLite 3.55:

```text
╭────────┬──────────╮
│ lit_eq │ float_eq │
╞════════╪══════════╡
│      0 │        0 │
╰────────┴──────────╯
```

In a `STRICT` table SQLite still converts a lossless `'42'` into an integer but rejects
anything else:

```sql
CREATE TEMP TABLE s (id INTEGER) STRICT;
INSERT INTO s VALUES ('42');
INSERT INTO s VALUES ('abc');
SELECT id, typeof(id) FROM s;
```

SQLite 3.55:

```text
Error near line 3: cannot store TEXT value in INTEGER column s.id
╭────┬────────────╮
│ id │ typeof(id) │
╞════╪════════════╡
│ 42 │ integer    │
╰────┴────────────╯
```

SQLite's `CAST` never fails; it takes the longest numeric prefix or returns 0:

```sql
SELECT CAST('12.7abc' AS INTEGER) AS c1, CAST('abc' AS INTEGER) AS c2, CAST(12.7 AS INTEGER) AS c3,
       CAST('0x1F' AS INTEGER) AS c4, '10' < '9' AS text_cmp, 10 < 9 AS int_cmp, '10' + 0 < '9' + 0 AS num_cmp;
```

SQLite 3.55:

```text
╭────┬────┬────┬────┬──────────┬─────────┬─────────╮
│ c1 │ c2 │ c3 │ c4 │ text_cmp │ int_cmp │ num_cmp │
╞════╪════╪════╪════╪══════════╪═════════╪═════════╡
│ 12 │  0 │ 12 │  0 │        1 │       0 │       0 │
╰────┴────┴────┴────┴──────────┴─────────┴─────────╯
```

Unlike PostgreSQL, SQLite's real-to-integer cast **truncates** (12.7 becomes 12). `'10' < '9'` is true because text
compares character by character: the classic bug when numbers are stored as text.

### 4.7 Casting summary

| Behaviour | PostgreSQL | MySQL / MariaDB | SQLite |
|---|---|---|---|
| Cast syntax | `CAST(x AS t)`, `x::t`, `t 'lit'` | `CAST(x AS t)`, `CONVERT(x, t)` | `CAST(x AS t)` |
| Bad text to number | error | prefix + warning (0 if none) | prefix, or 0, silently |
| Numeric to integer | rounds half away from zero | rounds (number), truncates (string) | truncates |
| String vs number comparison | error unless literal is valid | converts both to DOUBLE (index lost) | affinity rules |
| Out-of-range on write | error | error in strict mode, clamp otherwise | stored as is (non-STRICT) |
| Safe cast | `pg_input_is_valid` | none (check `REGEXP`) | `typeof()` checks |

---

## 5. Numeric functions

### 5.1 Rounding: `round`, `trunc`, `ceil`, `floor`

```sql
SELECT round(1299.456, 2) AS r2, round(1299.456) AS r0, round(1299.456, -2) AS rm2,
       trunc(1299.456, 1) AS t1, trunc(-7.9) AS tneg,
       ceil(-7.1) AS c, floor(-7.1) AS f, ceil(7.1) AS c2;
```

```text
   r2    |  r0  | rm2  |   t1   | tneg | c  | f  | c2 
---------+------+------+--------+------+----+----+----
 1299.46 | 1299 | 1300 | 1299.4 |   -7 | -7 | -8 |  8
(1 row)
```

- `round(x, n)` with negative `n` rounds to tens, hundreds, ...
- `trunc` cuts toward zero; `floor` goes toward negative infinity; `ceil` (alias `ceiling`) toward positive infinity.
  For negative numbers `trunc` and `floor` differ.

The **rounding rule depends on the type**. `numeric` rounds half away from zero; `double precision` uses the
platform's round-half-to-even ("banker's rounding"):

```sql
SELECT 12.345::numeric(5,2) AS r1, 12.355::numeric(5,2) AS r2,
       2.5::float8::int AS f25, 3.5::float8::int AS f35, 2.5::numeric::int AS n25,
       round(2.5::float8) AS rf, round(2.5) AS rn;
```

```text
  r1   |  r2   | f25 | f35 | n25 | rf | rn 
-------+-------+-----+-----+-----+----+----
 12.35 | 12.36 |   2 |   4 |   3 |  2 |  3
(1 row)
```

MySQL and MariaDB behave the same way (exact `DECIMAL` rounds half up, approximate `DOUBLE` rounds half to even), and
`TRUNCATE(x, n)` is MySQL's name for `trunc`:

```sql
SELECT ROUND(2.5) AS rd, ROUND(2.5e0) AS rf, ROUND(3.5e0) AS rf35, TRUNCATE(1299.456, 1) AS t,
       CEIL(-7.1) AS c, FLOOR(-7.1) AS f, MOD(-17, 5) AS m, -17 DIV 5 AS d, POWER(2, 10) AS p,
       LOG(2, 64) AS l2, LOG(1000) AS ln_not_log10, LOG10(1000) AS l10;
```

MySQL 8.4 (MariaDB identical):

```text
+----+----+------+--------+----+----+------+------+------+------+-------------------+------+
| rd | rf | rf35 | t      | c  | f  | m    | d    | p    | l2   | ln_not_log10      | l10  |
+----+----+------+--------+----+----+------+------+------+------+-------------------+------+
|  3 |  2 |    4 | 1299.4 | -7 | -8 |   -2 |   -3 | 1024 |    6 | 6.907755278982137 |    3 |
+----+----+------+--------+----+----+------+------+------+------+-------------------+------+
```

Watch `LOG(x)` with one argument: it is the **natural** logarithm in MySQL, MariaDB and SQL Server, but **base 10** in
PostgreSQL (and SQLite). Use `ln()` and `log10()` to be unambiguous.

SQLite returns `REAL` from `round`, `ceil`, `floor` and `trunc`, even for whole numbers:

```sql
SELECT round(2.5) AS rd, round(1299.456, 2) AS r2, ceil(-7.1) AS c, floor(-7.1) AS f, trunc(-7.9) AS t,
       -17 % 5 AS m, -17 / 5 AS d, 17 / 5.0 AS dd, power(2, 10) AS p, log(1000) AS lg, ln(10) AS ln, 1/0 AS div0;
```

SQLite 3.55:

```text
╭─────┬─────────┬──────┬──────┬──────┬────┬────┬─────┬────────┬─────┬────────────────────┬──────╮
│ rd  │   r2    │  c   │  f   │  t   │ m  │ d  │ dd  │   p    │ lg  │         ln         │ div0 │
╞═════╪═════════╪══════╪══════╪══════╪════╪════╪═════╪════════╪═════╪════════════════════╪══════╡
│ 3.0 │ 1299.46 │ -7.0 │ -8.0 │ -7.0 │ -2 │ -3 │ 3.4 │ 1024.0 │ 3.0 │ 2.3025850929940459 │ NULL │
╰─────┴─────────┴──────┴──────┴──────┴────┴────┴─────┴────────┴─────┴────────────────────┴──────╯
```

Division by zero returns NULL in SQLite (and in MySQL `SELECT`s, with a warning); PostgreSQL raises `division by zero`.

### 5.2 Integer division and numeric precision

Integer division truncates toward zero. In PostgreSQL and SQLite, as soon as one operand is non-integer the result is
fractional:

```sql
SELECT 1/3 AS int_div, 1/3.0 AS num_div, 1::numeric/3 AS n, 1.0/3 * 3 AS back, 1::float8/3 AS f;
```

```text
 int_div |        num_div         |           n            |          back          |         f          
---------+------------------------+------------------------+------------------------+--------------------
       0 | 0.33333333333333333333 | 0.33333333333333333333 | 0.99999999999999999999 | 0.3333333333333333
(1 row)
```

`numeric` division picks a result scale (here 20 digits) and rounds there, so `1.0/3 * 3` is not 1. For money, divide
last or round explicitly to the scale you store.

Where you put the cast matters, because evaluation is left to right:

```sql
SELECT 3 / 2 * 2.0 AS int_first, 3 * 2.0 / 2 AS reordered, 3::numeric / 2 * 2 AS cast_first;
```

```text
 int_first |     reordered      |     cast_first     
-----------+--------------------+--------------------
       2.0 | 3.0000000000000000 | 3.0000000000000000
(1 row)
```

`avg()` of an integer column returns `numeric` in PostgreSQL, but a hand-rolled `sum/count` is integer division:

```sql
SELECT avg(stock) AS avg_stock, sum(stock) / count(*) AS int_avg, pg_typeof(avg(stock)) AS t FROM products;
```

```text
      avg_stock      | int_avg |    t    
---------------------+---------+---------
 43.1333333333333333 |      43 | numeric
(1 row)
```

MySQL's `/` always returns a decimal (scale grows by `div_precision_increment`, default 4) and `DIV` is integer
division:

```sql
SELECT 1/3 AS div_, 1 DIV 3 AS idiv, 2.5 * 2 AS m, 0.1 + 0.2 = 0.3 AS dec_eq, 0.1e0 + 0.2e0 = 0.3e0 AS dbl_eq;
```

MySQL 8.4 (MariaDB identical):

```text
+--------+------+-----+--------+--------+
| div_   | idiv | m   | dec_eq | dbl_eq |
+--------+------+-----+--------+--------+
| 0.3333 |    0 | 5.0 |      1 |      0 |
+--------+------+-----+--------+--------+
```

The last two columns show the exact-versus-approximate distinction that matters for money. Decimal literals are exact;
binary floating point is not:

```sql
SELECT 0.1 + 0.2 = 0.3 AS numeric_eq, 0.1::float8 + 0.2::float8 = 0.3::float8 AS float_eq,
       0.1::float8 + 0.2::float8 AS f;
```

```text
 numeric_eq | float_eq |          f          
------------+----------+---------------------
 t          | f        | 0.30000000000000004
(1 row)
```

SQLite has no exact decimal type: `0.1 + 0.2 = 0.3` is false there, and the shop's prices are `REAL`. Store money as
integer cents in SQLite if exactness matters. The `sqlite3` shell also bundles the `decimal` extension
(`decimal_add('0.1', '0.2')` returns the text `0.3`), but it is not part of the core library.

Overflow behaviour differs too:

```sql
SELECT 2147483647 + 1;
SELECT x::int + 1 FROM (VALUES (2147483647)) v(x);
SELECT 9223372036854775807 + 1;
SELECT 1234.5::numeric(5,2) AS overflow;
```

```text
ERROR:  integer out of range
ERROR:  integer out of range
ERROR:  bigint out of range
ERROR:  numeric field overflow
DETAIL:  A field with precision 5, scale 2 must round to an absolute value less than 10^3.
```

`2147483647 + 1` fails because both literals are `integer` and so is the result; write `2147483647::bigint + 1`.
MySQL raises `ERROR 1690 (22003): BIGINT value is out of range in '(9223372036854775807 + 1)'`. SQLite silently switches
to floating point:

```sql
SELECT 9223372036854775807 + 1 AS overflow, 2147483647 * 2 AS no_32bit_limit;
```

SQLite 3.55:

```text
╭────────────────────────┬────────────────╮
│        overflow        │ no_32bit_limit │
╞════════════════════════╪════════════════╡
│ 9.2233720368547758e+18 │     4294967294 │
╰────────────────────────┴────────────────╯
```

### 5.3 `mod`, `%` and `div`

```sql
SELECT mod(17, 5) AS m, mod(-17, 5) AS mneg, 17 % -5 AS m2, mod(17.5, 5) AS mdec,
       div(17, 5) AS d, div(-17, 5) AS dneg, -17 / 5 AS sl, floor(-17 / 5.0) AS fl;
```

```text
 m | mneg | m2 | mdec | d | dneg | sl | fl 
---+------+----+------+---+------+----+----
 2 |   -2 |  2 |  2.5 | 3 |   -3 | -3 | -4
(1 row)
```

The remainder takes the sign of the dividend. If you need a non-negative bucket (for example sharding by
`id mod n` with possibly negative ids), use `((x % n) + n) % n`. `div(a, b)` truncates toward zero like `/` on integers;
`floor(a / b::numeric)` is the floor division of mathematics.

### 5.4 Powers, roots, logs and other functions

```sql
SELECT power(2, 10) AS p, 2 ^ 0.5 AS sq, sqrt(2) AS s, cbrt(27) AS cb, exp(1) AS e, ln(10) AS ln,
       log(1000) AS lg, log(2, 64) AS l2, abs(-4) AS a, sign(-4.2) AS sg;
SELECT pi(), degrees(pi()), sin(pi()/2), atan2(1,1);
SELECT gcd(1071, 462), lcm(4, 6), factorial(10), width_bucket(249, 0, 2500, 5) AS bucket,
       scale(12.340), min_scale(12.340), trim_scale(12.340);
```

```text
  p   |         sq         |         s          | cb |         e         |        ln         | lg |         l2         | a | sg 
------+--------------------+--------------------+----+-------------------+-------------------+----+--------------------+---+----
 1024 | 1.4142135623730950 | 1.4142135623730951 |  3 | 2.718281828459045 | 2.302585092994046 |  3 | 6.0000000000000000 | 4 | -1
(1 row)

        pi         | degrees | sin |       atan2        
-------------------+---------+-----+--------------------
 3.141592653589793 |     180 |   1 | 0.7853981633974483
(1 row)

 gcd | lcm | factorial | bucket | scale | min_scale | trim_scale 
-----+-----+-----------+--------+-------+-----------+------------
  21 |  12 |   3628800 |      1 |     3 |         2 |      12.34
(1 row)
```

`width_bucket(value, low, high, n)` assigns a value to one of `n` equal-width buckets, handy for histograms:
`249` falls in the first of five 500-wide buckets between 0 and 2500. `trim_scale` removes trailing zeros from a
`numeric`. Functions with a `numeric` argument return `numeric` (`2 ^ 0.5`), those with `double precision` arguments
return `double precision` (`sqrt(2)`), hence the different number of digits.

### 5.5 Random numbers

```sql
SELECT setseed(0.42);
SELECT round(random()::numeric, 4) AS r, random(1, 6) AS dice, random(0.00, 9.99) AS money_
FROM generate_series(1, 3);
SELECT name FROM products ORDER BY random() LIMIT 3;
```

```text
 setseed 
---------
 
(1 row)

   r    | dice | money_ 
--------+------+--------
 0.7429 |    3 |   9.59
 0.0643 |    1 |   2.18
 0.4909 |    4 |   5.89
(3 rows)

            name             
-----------------------------
 Chef Knife
 USB-C Hub
 Noise-Cancelling Headphones
(3 rows)
```

- `random()` returns a `double precision` in [0, 1). `setseed(x)` makes the sequence reproducible for the session.
- `random(min, max)` (PostgreSQL 17+) returns a uniformly distributed integer or numeric in the inclusive range, with
  the scale of the arguments. Before 17 you wrote `floor(random() * 6 + 1)::int`.
- `ORDER BY random() LIMIT n` is fine for small tables but sorts the whole table. For large tables use
  `TABLESAMPLE SYSTEM (1)` or `TABLESAMPLE BERNOULLI (1)`.
- `random()` is not cryptographically secure. Use `gen_random_uuid()` (v4) or `uuidv7()` (PostgreSQL 18+, time ordered)
  for identifiers, and `pgcrypto`'s `gen_random_bytes` for secrets.

Equivalents:

```sql
SELECT ROUND(RAND(42), 4) AS seeded, FLOOR(1 + RAND() * 6) BETWEEN 1 AND 6 AS dice_ok;
```

MySQL 8.4 (MariaDB identical):

```text
+--------+---------+
| seeded | dice_ok |
+--------+---------+
| 0.6629 |       1 |
+--------+---------+
```

`RAND(seed)` is deterministic for a given seed. SQLite's `random()` returns a signed 64-bit integer, so a dice roll is
`abs(random()) % 6 + 1`; `randomblob(n)` returns random bytes.

### 5.6 Number series

`generate_series` is a set-returning function: it produces rows, and is the backbone of calendars and test data
(section 11).

```sql
SELECT * FROM generate_series(1, 10, 3) AS g(n);
SELECT * FROM generate_series(5, 1, -2);
SELECT * FROM generate_series(0.0, 1.0, 0.25);
```

```text
 n  
----
  1
  4
  7
 10
(4 rows)

 generate_series 
-----------------
               5
               3
               1
(3 rows)

 generate_series 
-----------------
             0.0
            0.25
            0.50
            0.75
            1.00
(5 rows)
```

MySQL has no series function: use a recursive CTE (MariaDB has the `SEQUENCE` engine's virtual tables, `seq_1_to_10_step_3`).
The `sqlite3` command-line shell includes `generate_series` as a table-valued function (it is an extension, so it may be
missing from SQLite embedded in other programs):

```sql
WITH RECURSIVE seq(n) AS (SELECT 1 UNION ALL SELECT n + 3 FROM seq WHERE n + 3 <= 10) SELECT n FROM seq;
```

MySQL 8.4:

```text
+------+
| n    |
+------+
|    1 |
|    4 |
|    7 |
|   10 |
+------+
```

```sql
SELECT seq FROM seq_1_to_10_step_3;
```

MariaDB 11.4:

```text
+-----+
| seq |
+-----+
|   1 |
|   4 |
|   7 |
|  10 |
+-----+
```

```sql
SELECT value FROM generate_series(1, 10, 3);
```

SQLite 3.55:

```text
╭───────╮
│ value │
╞═══════╡
│     1 │
│     4 │
│     7 │
│    10 │
╰───────╯
```

---

## 6. String functions

### 6.1 Length: characters, bytes and bits

```sql
SELECT name, length(name) AS len, char_length(name) AS chars, octet_length(name) AS bytes, bit_length(name) AS bits
FROM customers WHERE customer_id IN (1, 6, 9);
```

```text
     name     | len | chars | bytes | bits 
--------------+-----+-------+-------+------
 Alice Martin |  12 |    12 |    12 |   96
 Frank Müller |  12 |    12 |    13 |  104
 Ines García  |  11 |    11 |    12 |   96
(3 rows)
```

In PostgreSQL `length` and `char_length` both count characters; `octet_length` counts bytes in the database
encoding (UTF-8 here, where `ü` and `í` take two bytes). MySQL is the odd one out: **`LENGTH` counts bytes**, and
`CHAR_LENGTH` counts characters:

```sql
SELECT name, LENGTH(name) AS len_bytes, CHAR_LENGTH(name) AS chars FROM customers WHERE customer_id IN (6, 9);
```

MySQL 8.4 (MariaDB identical):

```text
+---------------+-----------+-------+
| name          | len_bytes | chars |
+---------------+-----------+-------+
| Frank Müller  |        13 |    12 |
| Ines García   |        12 |    11 |
+---------------+-----------+-------+
```

(The `mysql` client pads multibyte names one column too wide; the data is fine.) SQLite's `length` counts characters
for text and bytes for blobs; `octet_length` (3.43+) counts bytes:

```sql
SELECT name, length(name) AS chars, octet_length(name) AS bytes, length(CAST(name AS BLOB)) AS blob_len
FROM customers WHERE customer_id IN (6, 9);
```

SQLite 3.55:

```text
╭──────────────┬───────┬───────┬──────────╮
│     name     │ chars │ bytes │ blob_len │
╞══════════════╪═══════╪═══════╪══════════╡
│ Frank Müller │    12 │    13 │       13 │
│ Ines García  │    11 │    12 │       12 │
╰──────────────┴───────┴───────┴──────────╯
```

SQL Server's `LEN` counts characters but ignores trailing spaces; `DATALENGTH` counts bytes.

Fixed-width `char(n)` adds a twist: trailing spaces are padding, not data, so `length` ignores them:

```sql
SELECT 'abc  '::char(6) AS c, length('abc  '::char(6)) AS len_char, octet_length('abc  '::char(6)) AS oct_char,
       length('abc  '::varchar) AS len_varchar;
```

```text
   c    | len_char | oct_char | len_varchar 
--------+----------+----------+-------------
 abc    |        3 |        6 |           5
(1 row)
```

### 6.2 Concatenation and NULL

`||` returns NULL if any operand is NULL (standard behaviour). `concat()` skips NULLs, and `concat_ws()` ("with
separator") skips NULLs *and* their separator:

```sql
SELECT name || ', ' || city AS pipes,
       concat(name, ', ', city) AS concat_,
       concat_ws(', ', name, city, country) AS ws
FROM customers WHERE customer_id IN (7, 8);
```

```text
       pipes        |      concat_       |           ws           
--------------------+--------------------+------------------------
 Grace Lee, Seattle | Grace Lee, Seattle | Grace Lee, Seattle, US
 (null)             | Hugo Silva,        | Hugo Silva, PT
(2 rows)
```

`concat_ws` is the right tool for addresses and full names with optional parts: no dangling `, `. In MySQL and MariaDB,
however, `CONCAT()` itself returns NULL if any argument is NULL; only `CONCAT_WS` skips them:

```sql
SELECT CONCAT(name, ', ', city) AS concat_, CONCAT_WS(', ', name, city, country) AS ws
FROM customers WHERE customer_id IN (7, 8);
```

MySQL 8.4 (MariaDB identical):

```text
+--------------------+------------------------+
| concat_            | ws                     |
+--------------------+------------------------+
| Grace Lee, Seattle | Grace Lee, Seattle, US |
| NULL               | Hugo Silva, PT         |
+--------------------+------------------------+
```

SQLite's `concat` and `concat_ws` (3.44+) follow PostgreSQL's NULL-skipping behaviour, and its `||` returns NULL like
PostgreSQL's.

| Expression with NULL `city` | PostgreSQL | MySQL / MariaDB | SQLite | SQL Server | Oracle |
|---|---|---|---|---|---|
| `name \|\| city` | NULL | (OR operator) | NULL | n/a (`+` gives NULL) | `name` (NULL treated as '') |
| `CONCAT(name, city)` | `name` | NULL | `name` | `name` | `name` (2 args only) |
| `CONCAT_WS(',', name, city)` | `name` | `name` | `name` | `name` | n/a |

Oracle treats the empty string as NULL, which is why its `||` ignores NULLs.

Concatenating within a group (`string_agg`, `GROUP_CONCAT`, `listagg`) is an aggregate; see
[Aggregation and grouping](04-aggregation-and-grouping.md). One quick example:

```sql
SELECT string_agg(sku, ', ' ORDER BY sku) FROM products WHERE category_id = 4;
```

```text
        string_agg         
---------------------------
 ACC-001, ACC-002, ACC-003
(1 row)
```

### 6.3 Extracting: `substring`, `left`, `right`, `position`, `split_part`

```sql
SELECT substring('Noise-Cancelling Headphones' FROM 7 FOR 10) AS s1,
       substr('Noise-Cancelling Headphones', 7, 10) AS s2,
       substring('Noise-Cancelling Headphones', 18) AS s3,
       substr('abc', 0, 2) AS zero_start,
       substr('abc', -1, 3) AS neg;
```

```text
     s1     |     s2     |     s3     | zero_start | neg 
------------+------------+------------+------------+-----
 Cancelling | Cancelling | Headphones | a          | a
(1 row)
```

Positions are 1-based. In PostgreSQL a start of 0 or a negative start is allowed and simply consumes part of the
length: `substr('abc', 0, 2)` covers positions 0 and 1, i.e. `'a'`. In MySQL and SQLite a negative start counts from the
end of the string: SQLite's `substr('abc', -2)` is `'bc'`. PostgreSQL has `right()` for that.

Splitting an e-mail address into local part and domain:

```sql
SELECT email, position('@' IN email) AS pos, strpos(email, '@') AS strpos,
       left(email, strpos(email, '@') - 1) AS local_part, right(email, 11) AS r,
       split_part(email, '@', 2) AS domain
FROM customers WHERE customer_id IN (1, 2);
SELECT left('Database', -3) AS l_neg, right('Database', -3) AS r_neg, split_part('a.b.c', '.', -1) AS last_part;
```

```text
       email       | pos | strpos | local_part |      r      |   domain    
-------------------+-----+--------+------------+-------------+-------------
 alice@example.com |   6 |      6 | alice      | example.com | example.com
 bruno@example.com |   6 |      6 | bruno      | example.com | example.com
(2 rows)

 l_neg | r_neg | last_part 
-------+-------+-----------
 Datab | abase | c
(1 row)
```

`left(s, -n)` means "all but the last n characters", `right(s, -n)` "all but the first n", and `split_part` with a
negative field number (PostgreSQL 14+) counts from the end. `position(x IN s)` is the standard form; `strpos(s, x)` is
the same with the arguments in function order. Both return 0 when not found.

MySQL's `SUBSTRING_INDEX(s, delim, n)` returns everything before the n-th delimiter (or after it, for negative n):

```sql
SELECT SUBSTRING_INDEX(email, '@', 1) AS local_part, SUBSTRING_INDEX(email, '@', -1) AS domain,
       LOCATE('@', email) AS pos, INSTR(email, '@') AS instr_, MID(email, 1, 5) AS mid_
FROM customers WHERE customer_id = 1;
```

MySQL 8.4 (MariaDB identical):

```text
+------------+-------------+-----+--------+-------+
| local_part | domain      | pos | instr_ | mid_  |
+------------+-------------+-----+--------+-------+
| alice      | example.com |   6 |      6 | alice |
+------------+-------------+-----+--------+-------+
```

Note the argument order: `LOCATE(needle, haystack)` but `INSTR(haystack, needle)`.

SQLite has `instr` and `substr` only, so splitting is done by hand:

```sql
SELECT substr(email, 1, instr(email, '@') - 1) AS local_part, substr(email, instr(email, '@') + 1) AS domain
FROM customers WHERE customer_id = 1;
```

SQLite 3.55:

```text
╭────────────┬─────────────╮
│ local_part │   domain    │
╞════════════╪═════════════╡
│ alice      │ example.com │
╰────────────┴─────────────╯
```

### 6.4 Trimming and padding

```sql
SELECT '[' || trim('  padded  ') || ']' AS t, '[' || ltrim('  padded  ') || ']' AS lt,
       '[' || rtrim('  padded  ') || ']' AS rt, trim(BOTH '-' FROM '--SKU--') AS chars,
       trim(LEADING '0' FROM '000123') AS lead0, btrim('xxhixx', 'x') AS bt;
```

```text
    t     |     lt     |     rt     | chars | lead0 | bt 
----------+------------+------------+-------+-------+----
 [padded] | [padded  ] | [  padded] | SKU   | 123   | hi
(1 row)
```

The second argument of `ltrim`/`rtrim`/`btrim` is a *set of characters*, not a substring: `btrim('xxhixx', 'x')` removes
any run of `x`. The standard form is `trim([LEADING|TRAILING|BOTH] chars FROM s)`.

```sql
SELECT lpad(product_id::text, 5, '0') AS code, rpad(sku, 10, '.') || '|' AS dotted, lpad('toolong', 4) AS truncated
FROM products WHERE product_id IN (1, 13);
```

```text
 code  |   dotted    | truncated 
-------+-------------+-----------
 00001 | LAP-001...| | tool
 00013 | BOK-001...| | tool
(2 rows)
```

`lpad` and `rpad` **truncate** a string that is already longer than the target length, which can silently cut data
in fixed-width exports. (Here product 13 is `BOK-001` because ids were assigned in insert order.) MySQL's `LPAD`
behaves the same; SQLite has no `lpad`, use `printf('%05d', product_id)` or `substr('00000' || x, -5)`.

### 6.5 Case conversion

```sql
SELECT upper(name) AS up, lower(name) AS low, initcap('il NOME della rosa') AS ic,
       initcap('o''brien mcdonald-smith') AS ic2
FROM products WHERE product_id = 15;
```

```text
         up         |        low         |         ic         |          ic2           
--------------------+--------------------+--------------------+------------------------
 IL NOME DELLA ROSA | il nome della rosa | Il Nome Della Rosa | O'Brien Mcdonald-Smith
(1 row)
```

`initcap` capitalises the first letter after any non-alphanumeric character. It is fine for display but wrong for many
names (`McDonald`, `van der Berg`) and for title-case rules; MySQL and SQLite have no `initcap`.

Case mapping of non-ASCII letters depends on the collation provider. With PostgreSQL's builtin Unicode collation
`pg_unicode_fast` you get full Unicode case mapping, including `casefold` (PostgreSQL 18+) for caseless matching:

```sql
SELECT casefold('Straße' COLLATE pg_unicode_fast) AS cf, upper('straße' COLLATE pg_unicode_fast) AS up;
```

```text
   cf    |   up    
---------+---------
 strasse | STRASSE
(1 row)
```

SQLite's built-in `upper`/`lower` only understand ASCII:

```sql
SELECT upper('müller') AS up, lower('ÄÖ') AS low;
```

SQLite 3.55:

```text
╭────────┬─────╮
│   up   │ low │
╞════════╪═════╡
│ MüLLER │ ÄÖ  │
╰────────┴─────╯
```

Load the ICU extension, or do case-insensitive work in the application, if you need Unicode case mapping in SQLite.

### 6.6 Replacing and translating

```sql
SELECT replace(sku, '-', '') AS no_dash,
       translate(sku, 'ABCDEFGHIJKLMNOPQRSTUVWXYZ', 'abcdefghijklmnopqrstuvwxyz') AS tr,
       translate('Frank Müller', 'ü', 'u') AS tr2,
       translate('a-b_c', '-_', '') AS del
FROM products WHERE product_id = 4;
```

```text
 no_dash |   tr    |     tr2      | del 
---------+---------+--------------+-----
 ACC001  | acc-001 | Frank Muller | abc
(1 row)
```

`replace` substitutes a substring; `translate` maps characters one to one, and deletes characters of the second
argument that have no counterpart in the third. MySQL has `REPLACE` but no `TRANSLATE`; SQLite has `replace` only.
`overlay` (standard) replaces a range by position; MySQL calls it `INSERT`:

```sql
SELECT overlay('LAP-001' PLACING 'XYZ' FROM 1 FOR 3) AS ov, unistr('caf\00e9') AS uni;
```

```text
   ov    | uni  
---------+------
 XYZ-001 | café
(1 row)
```

### 6.7 Splitting into arrays and rows

```sql
SELECT string_to_array('red,green,,blue', ',') AS arr,
       string_to_array('red,green,,blue', ',', '') AS arr_null,
       array_to_string(ARRAY['a', NULL, 'c'], '-', '?') AS back;
SELECT s AS part FROM string_to_table('LAP-001|ACC-002|BOK-003', '|') AS s;
```

```text
         arr         |       arr_null        | back  
---------------------+-----------------------+-------
 {red,green,"",blue} | {red,green,NULL,blue} | a-?-c
(1 row)

  part   
---------
 LAP-001
 ACC-002
 BOK-003
(3 rows)
```

The optional third argument of `string_to_array` names a field value to turn into NULL. `string_to_table`
(PostgreSQL 14+) returns rows directly. Arrays in depth are in
[JSON, arrays, full-text and special types](08-json-arrays-full-text-and-special-types.md). MySQL has no split-to-rows
function; the usual workarounds are a recursive CTE with `SUBSTRING_INDEX`, or `JSON_TABLE` over a string turned into
a JSON array. SQLite can use `json_each('["a","b"]')`.

### 6.8 `repeat`, `reverse` and other small helpers

A text bar chart of the expensive products:

```sql
SELECT repeat('*', (price / 250)::int) AS bar, name FROM products WHERE price > 200 ORDER BY price DESC;
```

```text
    bar    |            name             
-----------+-----------------------------
 ********* | ProBook 16
 *****     | UltraBook 14
 ***       | StudentBook 13
 **        | Espresso Machine
 *         | Noise-Cancelling Headphones
(5 rows)
```

```sql
SELECT reverse('stressed') AS rev, md5('abc') AS md5, ascii('A') AS asc_, chr(65) AS chr_, to_hex(255) AS hex,
       starts_with(sku, 'LAP') AS sw
FROM products WHERE product_id = 1;
```

```text
   rev    |               md5                | asc_ | chr_ | hex | sw 
----------+----------------------------------+------+------+-----+----
 desserts | 900150983cd24fb0d6963f7d28e17f72 |   65 | A    | ff  | t
(1 row)
```

`starts_with(s, prefix)` (also spelled `s ^@ prefix`) is a readable alternative to `s LIKE 'prefix%'` that needs no
escaping of `%` and `_` in the prefix.

MySQL helpers:

```sql
SELECT LPAD(product_id, 5, '0') AS code, REPEAT('*', 3) AS r, REVERSE('stressed') AS rev,
       INSERT('LAP-001', 1, 3, 'XYZ') AS ins, FORMAT(1234567.891, 2) AS fmt,
       FORMAT(1234567.891, 2, 'de_DE') AS fmt_de, QUOTE('It''s') AS q
FROM products WHERE product_id = 1;
SELECT FIELD('b', 'a', 'b', 'c') AS fld, ELT(2, 'a', 'b', 'c') AS elt_, FIND_IN_SET('b', 'a,b,c') AS fis,
       SPACE(3) = '   ' AS sp, STRCMP('a', 'b') AS cmp;
```

MySQL 8.4 (MariaDB identical):

```text
+-------+------+----------+---------+--------------+--------------+---------+
| code  | r    | rev      | ins     | fmt          | fmt_de       | q       |
+-------+------+----------+---------+--------------+--------------+---------+
| 00001 | ***  | desserts | XYZ-001 | 1,234,567.89 | 1.234.567,89 | 'It\'s' |
+-------+------+----------+---------+--------------+--------------+---------+
+-----+------+-----+------+-----+
| fld | elt_ | fis | sp   | cmp |
+-----+------+-----+------+-----+
|   2 | b    |   2 |    1 |  -1 |
+-----+------+-----+------+-----+
```

`FIELD` is handy in `ORDER BY FIELD(status, 'pending', 'paid', 'shipped')` for a custom sort order (in PostgreSQL use
`array_position(ARRAY[...], status)` or a `CASE`). `FIND_IN_SET` exists because people store comma-separated lists in
one column; don't.

### 6.9 `format` and number formatting

PostgreSQL's `format()` is `sprintf`-like with three conversions: `%s` (value as text, NULL as empty), `%I` (SQL
identifier, quoted if needed) and `%L` (SQL literal, NULL as `NULL`):

```sql
SELECT format('%s costs %s EUR (%s in stock)', name, price, stock) AS line FROM products WHERE product_id IN (1, 3);
SELECT format('|%10s|%-10s|', 'right', 'left') AS widths, format('%2$s %1$s', 'world', 'hello') AS positional,
       format('%s', NULL) AS null_s, format('%L', NULL) AS null_l;
```

```text
                     line                     
----------------------------------------------
 UltraBook 14 costs 1299.00 EUR (12 in stock)
 StudentBook 13 costs 649.00 EUR (0 in stock)
(2 rows)

         widths          | positional  | null_s | null_l 
-------------------------+-------------+--------+--------
 |     right|left      | | hello world |        | NULL
(1 row)
```

For numbers with grouping and fixed decimals use `to_char` (MySQL: `FORMAT`; SQLite: `printf`/`format` with `%,d`):

```sql
SELECT to_char(price, 'FM999G990D00') AS fmt, to_char(price, '00000.00') AS zeros,
       to_char(1234567.891, 'FM9,999,999.00') AS commas
FROM products WHERE product_id = 1;
```

```text
   fmt    |   zeros   |    commas    
----------+-----------+--------------
 1,299.00 |  01299.00 | 1,234,567.89
(1 row)
```

`G` and `D` are locale-aware group and decimal separators (from `lc_numeric`); `,` and `.` are literal. `FM` ("fill
mode") suppresses the padding that `to_char` otherwise adds for the sign and unused digits (note the leading space in
` 01299.00`).

### 6.10 Quoting identifiers and literals for dynamic SQL

When you build SQL strings inside the database (in PL/pgSQL, see
[Views, functions, procedures and triggers](12-views-functions-procedures-and-triggers.md)), never concatenate raw
values. Quote them:

```sql
SELECT format('SELECT * FROM %I WHERE name = %L', 'My Table', 'O''Brien') AS dyn;
SELECT quote_ident('products') AS qi1, quote_ident('Order Items') AS qi2, quote_ident('select') AS qi3,
       quote_literal('It''s') AS ql, quote_literal(42) AS ql_num, quote_nullable(NULL) AS qn;
```

```text
                       dyn                        
--------------------------------------------------
 SELECT * FROM "My Table" WHERE name = 'O''Brien'
(1 row)

   qi1    |      qi2      |   qi3    |   ql    | ql_num |  qn  
----------+---------------+----------+---------+--------+------
 products | "Order Items" | "select" | 'It''s' | '42'   | NULL
(1 row)
```

`quote_ident` adds double quotes only when needed (mixed case, spaces, reserved words). `quote_literal(NULL)` returns
NULL, which would make the whole concatenated statement NULL; `quote_nullable` and `%L` return the word `NULL` instead.
MySQL's `QUOTE()` produces a backslash-escaped literal (`'It\'s'`) and SQLite's `quote()` a standard one (`'It''s'`).
Better still, use bind parameters (`EXECUTE ... USING`) for values and keep quoting for identifiers.

### 6.11 Unicode normalisation

The same visible text can be stored as different code points: `ü` as one code point (NFC) or as `u` plus a combining
diaeresis (NFD). They look identical and compare unequal:

```sql
SELECT normalize('Müller', NFD) = 'Müller' AS same_after_nfd, length(normalize('Müller', NFD)) AS nfd_len,
       'Müller' IS NFC NORMALIZED AS is_nfc;
```

```text
 same_after_nfd | nfd_len | is_nfc 
----------------+---------+--------
 f              |       7 | t
(1 row)
```

Normalise input to NFC at the application boundary, or in a trigger, if text comes from mixed sources (macOS file
names are typically NFD).

---

## 7. Pattern matching: LIKE, SIMILAR TO and regular expressions

### 7.1 `LIKE` and `ILIKE`

`LIKE` matches the whole string against a pattern where `%` is any sequence (including empty) and `_` is exactly one
character. It is case-sensitive in PostgreSQL; `ILIKE` is the case-insensitive variant (PostgreSQL only).

```sql
SELECT name FROM products WHERE name LIKE '%Book%';
SELECT name FROM products WHERE name ILIKE '%book%' ORDER BY name;
SELECT sku FROM products WHERE sku LIKE 'ACC-00_';
```

```text
      name      
----------------
 UltraBook 14
 ProBook 16
 StudentBook 13
(3 rows)

      name      
----------------
 ProBook 16
 StudentBook 13
 UltraBook 14
(3 rows)

   sku   
---------
 ACC-001
 ACC-002
 ACC-003
(3 rows)
```

To match a literal `%` or `_`, escape it. PostgreSQL and MySQL use backslash by default; the standard way is an
explicit `ESCAPE` clause, which works everywhere:

```sql
SELECT 'ACC_001' LIKE 'ACC\_%' AS esc_default, '50% off' LIKE '%50!%%' ESCAPE '!' AS esc_custom, 'abc' LIKE 'ABC' AS cs;
SELECT name ~~ '%Book%' AS like_op, name ~~* '%book%' AS ilike_op FROM products WHERE product_id = 1;
```

```text
 esc_default | esc_custom | cs 
-------------+------------+----
 t           | t          | f
(1 row)

 like_op | ilike_op 
---------+----------
 t       | t
(1 row)
```

(`~~` and `~~*` are the operator names behind `LIKE` and `ILIKE`; you will see them in `EXPLAIN` output.)

Case sensitivity of `LIKE` differs by engine:

| Engine | `'abc' LIKE 'ABC'` | Why |
|---|---|---|
| PostgreSQL | false | `LIKE` is case-sensitive; use `ILIKE` or `lower()` |
| MySQL, MariaDB | true | follows the column collation (`_ci` = case-insensitive) |
| SQLite | true | ASCII-only case-insensitive by default; `'é' LIKE 'É'` is false |
| SQL Server | usually true | follows the collation (`_CI_`) |
| Oracle | false | case-sensitive |

MySQL's `LIKE BINARY` forces a byte comparison, and MySQL's `LIKE` does *not* use pad-space semantics:

```sql
SELECT 'abc' LIKE 'ABC' AS like_ci, 'abc' LIKE BINARY 'ABC' AS like_bin, 'ACC_001' LIKE 'ACC\_%' AS esc;
```

MySQL 8.4 (MariaDB identical):

```text
+---------+----------+-----+
| like_ci | like_bin | esc |
+---------+----------+-----+
|       1 |        0 |   1 |
+---------+----------+-----+
```

SQLite also has `GLOB`, which uses Unix shell wildcards (`*`, `?`, `[...]`) and is always case-sensitive:

```sql
SELECT name FROM products WHERE name LIKE '%book%' ORDER BY name;
SELECT sku FROM products WHERE sku GLOB 'ACC-00[1-2]';
SELECT 'abc' LIKE 'ABC' AS ci;
PRAGMA case_sensitive_like = ON;
SELECT 'abc' LIKE 'ABC' AS ci_after_pragma;
```

SQLite 3.55:

```text
╭────────────────╮
│      name      │
╞════════════════╡
│ ProBook 16     │
│ StudentBook 13 │
│ UltraBook 14   │
╰────────────────╯
╭─────────╮
│   sku   │
╞═════════╡
│ ACC-001 │
│ ACC-002 │
╰─────────╯
╭────╮
│ ci │
╞════╡
│  1 │
╰────╯
╭─────────────────╮
│ ci_after_pragma │
╞═════════════════╡
│               0 │
╰─────────────────╯
```

`PRAGMA case_sensitive_like` is deprecated in recent SQLite releases; prefer `GLOB` for case-sensitive matching.

**Indexing.** A `LIKE 'prefix%'` predicate can use a B-tree index (in PostgreSQL only with the `C` collation or a
`text_pattern_ops` index); `LIKE '%infix%'` cannot use a B-tree at all. PostgreSQL's `pg_trgm` extension provides GIN/GiST
indexes that accelerate `LIKE`, `ILIKE` and regex matches with arbitrary wildcards. See
[Indexes, query planning and performance](10-indexes-query-planning-and-performance.md).

### 7.2 `SIMILAR TO`

`SIMILAR TO` is the SQL standard's hybrid of `LIKE` and regular expressions: `%` and `_` keep their `LIKE` meaning, and
`|`, `*`, `+`, `?`, `{m,n}`, `(...)` and `[...]` work as in regex. Like `LIKE`, it must match the whole string.

```sql
SELECT sku, sku SIMILAR TO '(LAP|AUD)-[0-9]{3}' AS similar_ FROM products WHERE product_id IN (1, 4, 7);
SELECT substring('LAP-001' SIMILAR 'LAP-#"%#"' ESCAPE '#') AS similar_substring;
```

```text
   sku   | similar_ 
---------+----------
 LAP-001 | t
 ACC-001 | f
 AUD-001 | t
(3 rows)

 similar_substring 
-------------------
 001
(1 row)
```

The `#"...#"` markers in `substring ... SIMILAR` delimit the part to return. Only PostgreSQL implements `SIMILAR TO`
among the engines here; PostgreSQL itself translates it into a POSIX regex internally. In practice, use `LIKE` for
simple wildcards and real regular expressions for everything else.

### 7.3 POSIX regular expressions in PostgreSQL

PostgreSQL's operators: `~` (matches, case-sensitive), `~*` (case-insensitive), `!~` and `!~*` (negations). Unlike `LIKE`,
a regex matches *anywhere* unless anchored with `^` and `$`.

```sql
SELECT name FROM products WHERE name ~* 'book|speaker' ORDER BY name;
SELECT email, email ~ '^[a-z]+@example\.com$' AS valid FROM customers WHERE customer_id <= 2;
SELECT 'abc' !~ 'x' AS no_match;
```

```text
       name        
-------------------
 Bluetooth Speaker
 ProBook 16
 StudentBook 13
 UltraBook 14
(4 rows)

       email       | valid 
-------------------+-------
 alice@example.com | t
 bruno@example.com | t
(2 rows)

 no_match 
----------
 t
(1 row)
```

Products whose name is two or more capitalised words, the second starting right after one space:

```sql
SELECT name FROM products WHERE name ~ '^[A-Z][a-z]+ [A-Z]' ORDER BY name;
```

```text
        name         
---------------------
 Bluetooth Speaker
 Cast Iron Pan
 Chef Knife
 Database Internals
 Desk Lamp
 Espresso Machine
 Il Nome della Rosa
 Learning SQL
 Mechanical Keyboard
 Wireless Mouse
(10 rows)
```

### 7.4 Regex functions: match, matches, replace, split

`regexp_match` returns the capture groups of the first match as a `text[]` (or the whole match if there are no
groups); index into it with `[n]`:

```sql
SELECT name, (regexp_match(name, '(\d+)$'))[1] AS size FROM products WHERE category_id = 3;
```

```text
      name      | size 
----------------+------
 UltraBook 14   | 14
 ProBook 16     | 16
 StudentBook 13 | 13
(3 rows)
```

A PostgreSQL-specific trap: in PostgreSQL's regex engine, **the greediness of the whole expression is decided by its
first quantifier**. If the first quantifier is lazy, later greedy quantifiers become lazy too:

```sql
SELECT regexp_match('UltraBook 14', '(\w+?)Book (\d+)') AS lazy_first,
       regexp_match('UltraBook 14', '(\w+)Book (\d+)') AS greedy,
       regexp_match('UltraBook 14', '(\w+?)Book (\d+)$') AS anchored;
```

```text
 lazy_first |   greedy   |  anchored  
------------+------------+------------
 {Ultra,1}  | {Ultra,14} | {Ultra,14}
(1 row)
```

`(\d+)` captured only `1` in the first column. Perl, Python, MySQL (ICU) and MariaDB (PCRE2) would return `14`. Anchor
the pattern or avoid mixing lazy and greedy quantifiers.

`regexp_matches` (plural) with the `g` flag returns one row per match:

```sql
SELECT regexp_matches('a1b22c333', '\d+', 'g') AS m;
```

```text
   m   
-------
 {1}
 {22}
 {333}
(3 rows)
```

Because it is set-returning, `regexp_matches` in a `SELECT` list removes rows that have no match; use `regexp_match`
or `regexp_substr` when you want one result (or NULL) per input row.

`regexp_replace` replaces the first match unless you pass `g`; `\1`..`\9` refer to groups:

```sql
SELECT regexp_replace('Noise-Cancelling Headphones', '[aeiou]', '*') AS first_only,
       regexp_replace('Noise-Cancelling Headphones', '[aeiou]', '*', 'g') AS all_,
       regexp_replace('Frank Müller', '(\w+) (\w+)', '\2, \1') AS swapped;
SELECT regexp_replace('  too   many    spaces ', '\s+', ' ', 'g') AS collapsed;
```

```text
         first_only          |            all_             |    swapped    
-----------------------------+-----------------------------+---------------
 N*ise-Cancelling Headphones | N**s*-C*nc*ll*ng H**dph*n*s | Müller, Frank
(1 row)

     collapsed     
-------------------
  too many spaces 
(1 row)
```

To normalise whitespace fully, combine: `trim(regexp_replace(s, '\s+', ' ', 'g'))`.

The Oracle-compatible functions added in PostgreSQL 15 (`regexp_substr`, `regexp_count`, `regexp_instr`, `regexp_like`)
take start positions, occurrence numbers and flags as arguments:

```sql
SELECT regexp_substr('order #A-1234 ref B-99', '[A-Z]-\d+') AS first_,
       regexp_substr('order #A-1234 ref B-99', '[A-Z]-\d+', 1, 2) AS second_,
       regexp_count('a1b22c333', '\d') AS digits,
       regexp_instr('order #A-1234', '\d') AS pos,
       regexp_like('LAP-001', '^lap', 'i') AS like_i;
```

```text
 first_ | second_ | digits | pos | like_i 
--------+---------+--------+-----+--------
 A-1234 | B-99    |      6 |  10 | t
(1 row)
```

Splitting with a regex:

```sql
SELECT regexp_split_to_array('red, green;blue', '[,;]\s*') AS arr;
SELECT word FROM regexp_split_to_table('Il Nome della Rosa', '\s+') AS word;
SELECT substring('ProBook 16' FROM '\d+') AS posix_substring;
```

```text
       arr        
------------------
 {red,green,blue}
(1 row)

 word  
-------
 Il
 Nome
 della
 Rosa
(4 rows)

 posix_substring 
-----------------
 16
(1 row)
```

`substring(s FROM pattern)` with a POSIX pattern returns the first match (or the first parenthesised group, if any).

### 7.5 Regular expressions in MySQL and MariaDB

MySQL 8 uses the ICU regex library; MariaDB uses PCRE2. Both provide `REGEXP` / `RLIKE` operators and `REGEXP_INSTR`,
`REGEXP_REPLACE`, `REGEXP_SUBSTR`; MySQL also has `REGEXP_LIKE`. Matching follows the collation, so with the default
`_ci` collations **regexes are case-insensitive**:

```sql
SELECT name FROM products WHERE name REGEXP 'book|speaker' ORDER BY name;
SELECT 'LAP-001' REGEXP '^lap' AS ci_default, 'LAP-001' REGEXP '(?-i)^lap' AS cs, REGEXP_LIKE('LAP-001', '^lap', 'c') AS cs_flag;
```

MySQL 8.4:

```text
+-------------------+
| name              |
+-------------------+
| Bluetooth Speaker |
| ProBook 16        |
| StudentBook 13    |
| UltraBook 14      |
+-------------------+
+------------+----+---------+
| ci_default | cs | cs_flag |
+------------+----+---------+
|          1 |  0 |       0 |
+------------+----+---------+
```

Backreferences in the replacement differ: MySQL (ICU) uses `$1`, MariaDB (PCRE) uses `\1`. In both, a backslash inside
a string literal must itself be doubled (`'\\w'`) unless `NO_BACKSLASH_ESCAPES` is set.

```sql
SELECT REGEXP_SUBSTR('order #A-1234 ref B-99', '[A-Z]-[0-9]+') AS s, REGEXP_INSTR('order #A-1234', '[0-9]') AS pos,
       REGEXP_REPLACE('Frank Müller', '(\\w+) (\\w+)', '$2, $1') AS swapped_dollar,
       REGEXP_REPLACE('Frank Müller', '(\\w+) (\\w+)', '\\2, \\1') AS swapped_bs;
```

MySQL 8.4:

```text
+--------+-----+----------------+------------+
| s      | pos | swapped_dollar | swapped_bs |
+--------+-----+----------------+------------+
| A-1234 |  10 | Müller, Frank  | 2, 1       |
+--------+-----+----------------+------------+
```

```sql
SELECT 'LAP-001' REGEXP '^lap' AS ci_default, 'LAP-001' REGEXP '(?-i)^lap' AS cs,
       REGEXP_INSTR('order #A-1234', '[0-9]') AS pos,
       REGEXP_REPLACE('Frank Müller', '(\\w+) (\\w+)', '\\2, \\1') AS swapped_bs,
       REGEXP_REPLACE('Frank Müller', '(\\w+) (\\w+)', '$2, $1') AS swapped_dollar;
```

MariaDB 11.4:

```text
+------------+----+-----+----------------+----------------+
| ci_default | cs | pos | swapped_bs     | swapped_dollar |
+------------+----+-----+----------------+----------------+
|          1 |  0 |  10 | Müller, Frank  | $2, $1         |
+------------+----+-----+----------------+----------------+
```

MariaDB has no `REGEXP_LIKE` function (`ERROR 1305: FUNCTION g05.REGEXP_LIKE does not exist`): use the `REGEXP`
operator. MySQL's `REGEXP_SUBSTR` and `REGEXP_REPLACE` accept position and occurrence arguments; MariaDB's do not:

```sql
SELECT REGEXP_SUBSTR('order #A-1234 ref B-99', '[A-Z]-[0-9]+', 1, 2) AS second_,
       REGEXP_REPLACE('a1b22', '[0-9]', '#', 1, 2) AS second_occ;
```

MySQL 8.4:

```text
+---------+------------+
| second_ | second_occ |
+---------+------------+
| B-99    | a1b#2      |
+---------+------------+
```

MySQL's `REGEXP_REPLACE` replaces **all** matches by default (occurrence 0), unlike PostgreSQL's, which replaces the first.

### 7.6 Regular expressions in SQLite

SQLite parses `x REGEXP y` but ships no implementation in the core library: calling it fails with "no such function:
REGEXP" unless the application registers one. The `sqlite3` command-line shell includes a small regex extension
(no backreferences, no lookaround):

```sql
SELECT sku, sku REGEXP '^(LAP|AUD)-[0-9]{3}$' AS m FROM products WHERE product_id IN (1,4,7);
```

SQLite 3.55 (CLI):

```text
╭─────────┬───╮
│   sku   │ m │
╞═════════╪═══╡
│ LAP-001 │ 1 │
│ ACC-001 │ 0 │
│ AUD-001 │ 1 │
╰─────────┴───╯
```

### 7.7 Pattern-matching summary

| Need | PostgreSQL | MySQL 8.4 | MariaDB 11.4 | SQLite |
|---|---|---|---|---|
| wildcard match | `LIKE`, `ILIKE` | `LIKE` (collation) | `LIKE` (collation) | `LIKE` (ASCII ci), `GLOB` |
| regex test | `~`, `~*`, `regexp_like` | `REGEXP`, `REGEXP_LIKE` | `REGEXP` | `REGEXP` (CLI / extension) |
| first match | `regexp_substr`, `substring(s FROM re)` | `REGEXP_SUBSTR` | `REGEXP_SUBSTR` | n/a |
| capture groups | `regexp_match` | n/a (use `REGEXP_REPLACE`) | n/a | n/a |
| all matches as rows | `regexp_matches(..., 'g')` | n/a | n/a | n/a |
| replace | `regexp_replace` (first; `g` = all) | `REGEXP_REPLACE` (all) | `REGEXP_REPLACE` (all) | n/a |
| backreference syntax | `\1` | `$1` | `\1` | n/a |
| count | `regexp_count` | n/a | n/a | n/a |
| split | `regexp_split_to_array/table` | n/a | n/a | n/a |

---

## 8. Date and time: current time, fields and truncation

The date/time types themselves (`date`, `time`, `timestamp`, `timestamptz`, `interval`, MySQL's `DATETIME` versus
`TIMESTAMP`, SQLite's text/real/integer conventions) are described in
[Data types, tables and constraints](02-data-types-tables-and-constraints.md). This section is about the functions.
Remember that in the shop schema `orders.ordered_at` is `timestamptz` in PostgreSQL, `DATETIME` (UTC by convention) in
MySQL/MariaDB and ISO-8601 `TEXT` in SQLite.

### 8.1 "Now": transaction time versus clock time

```sql
SELECT current_date, current_time, current_timestamp, localtimestamp, now();
```

```text
 current_date |    current_time    |       current_timestamp       |       localtimestamp       |              now              
--------------+--------------------+-------------------------------+----------------------------+-------------------------------
 2026-12-13   | 21:42:26.600973+00 | 2026-12-13 21:42:26.600973+00 | 2026-12-13 21:42:26.600973 | 2026-12-13 21:42:26.600973+00
(1 row)
```

`now()` and `current_timestamp` return the time **the current transaction started**. They do not move during a
transaction, which is what you want for consistent "created at" values across many rows. Three other functions
exist:

| Function | Value | Changes during a transaction? | Changes within one statement? |
|---|---|---|---|
| `now()`, `current_timestamp`, `transaction_timestamp()` | transaction start | no | no |
| `statement_timestamp()` | start of the current statement | yes | no |
| `clock_timestamp()` | actual wall clock | yes | yes (per call) |
| `timeofday()` | wall clock as `text` (legacy) | yes | yes |

```sql
BEGIN;
SELECT now() AS txn_start, statement_timestamp() AS stmt, clock_timestamp() AS clock1,
       pg_sleep(0.5), clock_timestamp() AS clock2;
SELECT now() AS same_txn_start, clock_timestamp() AS later;
COMMIT;
```

```text
BEGIN
           txn_start           |             stmt             |            clock1            | pg_sleep |            clock2             
-------------------------------+------------------------------+------------------------------+----------+-------------------------------
 2026-12-13 21:42:26.601583+00 | 2026-12-13 21:42:26.60168+00 | 2026-12-13 21:42:26.60236+00 |          | 2026-12-13 21:42:27.102882+00
(1 row)

        same_txn_start         |             later             
-------------------------------+-------------------------------
 2026-12-13 21:42:26.601583+00 | 2026-12-13 21:42:27.103169+00
(1 row)

COMMIT
```

`now()` stayed at `21:42:26.601583` across both statements; `clock_timestamp()` advanced by the half-second sleep. Use
`clock_timestamp()` to time steps inside a long procedure; use `now()` everywhere else.

The types matter:

```sql
SELECT pg_typeof(now()) AS now_t, pg_typeof(current_date) AS d, pg_typeof(localtimestamp) AS lt,
       pg_typeof(current_time) AS ct;
```

```text
          now_t           |  d   |             lt              |         ct          
--------------------------+------+-----------------------------+---------------------
 timestamp with time zone | date | timestamp without time zone | time with time zone
(1 row)
```

`current_date` is the date **in the session time zone**, so it can differ from the UTC date. `current_time` returns
the rarely useful `time with time zone`; prefer `localtime` or `now()::time`.

PostgreSQL also accepts special input strings:

```sql
SELECT 'now'::timestamptz IS NOT NULL AS ok, 'today'::date AS today, 'tomorrow'::date AS tomorrow,
       'epoch'::timestamptz AS epoch, 'infinity'::date > current_date AS inf;
```

```text
 ok |   today    |  tomorrow  |         epoch          | inf 
----+------------+------------+------------------------+-----
 t  | 2026-12-13 | 2026-12-14 | 1970-01-01 00:00:00+00 | t
(1 row)
```

Do not use `'now'` as a column `DEFAULT`: the string is converted once, when the table is created, freezing that
moment forever. Use `DEFAULT now()`.

MySQL's `NOW()` is the statement start time (constant within a statement, but it does move between statements of a
transaction), while `SYSDATE()` is the clock at the moment of evaluation:

```sql
SELECT NOW() AS n1, SYSDATE() AS s1, SLEEP(1) AS z, NOW() AS n2, SYSDATE() AS s2;
```

MySQL 8.4:

```text
+---------------------+---------------------+---+---------------------+---------------------+
| n1                  | s1                  | z | n2                  | s2                  |
+---------------------+---------------------+---+---------------------+---------------------+
| 2026-12-13 21:43:23 | 2026-12-13 21:43:23 | 0 | 2026-12-13 21:43:23 | 2026-12-13 21:43:24 |
+---------------------+---------------------+---+---------------------+---------------------+
```

`SYSDATE()` is non-deterministic and is unsafe with statement-based replication. SQLite's `'now'` (in `date('now')`,
`datetime('now')`, `unixepoch('now')`) is fixed for the duration of one `sqlite3_step()` call, i.e. one statement.

### 8.2 `extract` and `date_part`

`extract(field FROM source)` is standard. Common fields: `year`, `quarter`, `month`, `week` (ISO week number), `day`,
`doy` (day of year), `dow` (0 = Sunday), `isodow` (1 = Monday ... 7 = Sunday), `isoyear`, `hour`, `minute`, `second`,
`epoch`, `timezone`.

```sql
SELECT order_id, ordered_at,
       extract(year FROM ordered_at) AS y, extract(month FROM ordered_at) AS m, extract(day FROM ordered_at) AS d,
       extract(dow FROM ordered_at) AS dow, extract(isodow FROM ordered_at) AS isodow,
       extract(week FROM ordered_at) AS wk, extract(quarter FROM ordered_at) AS q, extract(doy FROM ordered_at) AS doy
FROM orders WHERE order_id IN (1, 9, 18);
```

```text
 order_id |       ordered_at       |  y   | m  | d  | dow | isodow | wk | q | doy 
----------+------------------------+------+----+----+-----+--------+----+---+-----
        1 | 2026-01-05 10:12:00+00 | 2026 |  1 |  5 |   1 |      1 |  2 | 1 |   5
        9 | 2026-05-15 22:10:00+00 | 2026 |  5 | 15 |   5 |      5 | 20 | 2 | 135
       18 | 2026-11-20 21:30:00+00 | 2026 | 11 | 20 |   5 |      5 | 47 | 4 | 324
(3 rows)
```

Fields of a `timestamptz` are computed **in the session time zone**. Order 9 was placed at 22:10 UTC on 15 May; for
a session in `Europe/Rome` its `day` is 16. Section 10 shows how to extract fields in a chosen zone.

`epoch` gives seconds since 1970-01-01 00:00 UTC; `to_timestamp(double)` goes back:

```sql
SELECT extract(epoch FROM timestamptz '2026-01-05 10:12:00+00') AS epoch, to_timestamp(1767607920) AS back,
       pg_typeof(extract(year FROM now())) AS extract_type, pg_typeof(date_part('year', now())) AS date_part_type;
```

```text
       epoch       |          back          | extract_type |  date_part_type  
-------------------+------------------------+--------------+------------------
 1767607920.000000 | 2026-01-05 10:12:00+00 | numeric      | double precision
(1 row)
```

`extract` returns `numeric` (since PostgreSQL 14); the older `date_part('field', source)` returns
`double precision`, which can show floating-point noise in seconds.

Grouping by a field:

```sql
SELECT extract(month FROM ordered_at) AS month, count(*) AS orders
FROM orders WHERE extract(year FROM ordered_at) = 2026
GROUP BY 1 ORDER BY 1;
```

```text
 month | orders 
-------+--------
     1 |      2
     2 |      2
     3 |      2
     4 |      2
     5 |      1
     6 |      2
     7 |      1
     8 |      2
     9 |      1
    10 |      2
    11 |      1
(11 rows)
```

That `WHERE extract(year FROM ordered_at) = 2026` works but cannot use an index on `ordered_at`: the column is wrapped
in a function. The sargable form is a half-open range:

```sql
WHERE ordered_at >= '2026-01-01' AND ordered_at < '2027-01-01'
```

The half-open range (`>=` start, `<` next start) is also correct for timestamps with fractional seconds, unlike
`BETWEEN '2026-01-01' AND '2026-12-31 23:59:59'`, which misses `23:59:59.5`. See
[Indexes, query planning and performance](10-indexes-query-planning-and-performance.md).

### 8.3 `date_trunc`

`date_trunc(unit, value)` rounds down to the start of the unit and returns the same type. It is the standard way to
bucket timestamps for reports:

```sql
SELECT date_trunc('month', o.ordered_at)::date AS month,
       count(DISTINCT o.order_id) AS orders,
       sum(oi.quantity * oi.unit_price) AS revenue
FROM orders o JOIN order_items oi USING (order_id)
WHERE o.status <> 'cancelled'
GROUP BY 1 ORDER BY 1;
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

Units: `microseconds`, `milliseconds`, `second`, `minute`, `hour`, `day`, `week` (ISO, Monday), `month`, `quarter`,
`year`, `decade`, `century`, `millennium`.

```sql
SELECT ts, date_trunc('week', ts) AS week, date_trunc('quarter', ts) AS quarter, date_trunc('hour', ts) AS hour_
FROM (VALUES (timestamp '2026-05-15 22:10:37')) v(ts);
```

```text
         ts          |        week         |       quarter       |        hour_        
---------------------+---------------------+---------------------+---------------------
 2026-05-15 22:10:37 | 2026-05-11 00:00:00 | 2026-04-01 00:00:00 | 2026-05-15 22:00:00
(1 row)
```

For `timestamptz`, truncation happens in the session time zone, or in an explicit zone passed as a third argument:

```sql
SELECT date_trunc('day', timestamptz '2026-03-29 12:00+00', 'Europe/Rome') AS day_in_rome;
```

```text
      day_in_rome       
------------------------
 2026-03-28 23:00:00+00
(1 row)
```

Midnight of 29 March in Rome (still winter time, UTC+1) is 23:00 UTC the day before.

### 8.4 `date_bin`: arbitrary buckets

`date_trunc` only knows calendar units. `date_bin(stride, source, origin)` (PostgreSQL 14+) buckets into fixed-width
intervals aligned to an origin: 15-minute slots, 6-hour shifts starting at 03:00, weeks starting on any day.

```sql
SELECT ts, date_bin('15 minutes', ts, timestamp '2026-01-01') AS bin15,
       date_bin('6 hours', ts, timestamp '2026-01-01 03:00') AS bin6_offset
FROM (VALUES (timestamp '2026-05-15 22:10:37')) v(ts);
```

```text
         ts          |        bin15        |     bin6_offset     
---------------------+---------------------+---------------------
 2026-05-15 22:10:37 | 2026-05-15 22:00:00 | 2026-05-15 21:00:00
(1 row)
```

The 6-hour shifts start at 03:00, 09:00, 15:00 and 21:00, so 22:10 falls in the 21:00 shift. Weekly buckets anchored on
a Monday:

```sql
SELECT date_bin('7 days', ordered_at, timestamptz '2026-01-05') AS week_from_monday, count(*)
FROM orders WHERE ordered_at < '2026-03-01' GROUP BY 1 ORDER BY 1;
```

```text
    week_from_monday    | count 
------------------------+-------
 2026-01-05 00:00:00+00 |     1
 2026-01-12 00:00:00+00 |     1
 2026-02-02 00:00:00+00 |     1
 2026-02-09 00:00:00+00 |     1
(4 rows)
```

`date_bin` does not accept months or years (they are not fixed lengths); use `date_trunc` for those. Empty buckets
simply do not appear; section 11 shows how to fill them.

---

## 9. Date arithmetic, construction, formatting and parsing

### 9.1 Adding and subtracting

In PostgreSQL:

- `date + integer` adds days and returns `date`; `date - date` returns an `integer` number of days.
- `date + interval` returns `timestamp` (not `date`).
- `timestamp - timestamp` returns an `interval`.

```sql
SELECT date '2026-03-01' + 30 AS plus_days, date '2026-03-01' - date '2026-01-01' AS days_between,
       date '2026-03-01' + interval '1 month' AS plus_month,
       pg_typeof(date '2026-03-01' + interval '1 month') AS t;
```

```text
 plus_days  | days_between |     plus_month      |              t              
------------+--------------+---------------------+-----------------------------
 2026-03-31 |           59 | 2026-04-01 00:00:00 | timestamp without time zone
(1 row)
```

**Month arithmetic is not reversible.** Adding a month clamps to the last day of the target month, and the clamping
loses information:

```sql
SELECT date '2026-01-31' + interval '1 month' AS jan31_plus_1m,
       date '2026-01-31' + interval '1 month' - interval '1 month' AS and_back,
       date '2024-02-29' + interval '1 year' AS leap;
```

```text
    jan31_plus_1m    |      and_back       |        leap         
---------------------+---------------------+---------------------
 2026-02-28 00:00:00 | 2026-01-28 00:00:00 | 2025-02-28 00:00:00
(1 row)
```

For recurring monthly dates (billing on the 31st), compute each occurrence from the *original* anchor
(`anchor + n * interval '1 month'`) rather than adding one month to the previous occurrence, which drifts to the 28th.

Order lead times:

```sql
SELECT order_id, ordered_at, shipped_at, shipped_at - ordered_at AS lead_time,
       extract(epoch FROM shipped_at - ordered_at) / 3600 AS hours
FROM orders WHERE shipped_at IS NOT NULL ORDER BY lead_time DESC LIMIT 4;
```

```text
 order_id |       ordered_at       |       shipped_at       |    lead_time    |        hours        
----------+------------------------+------------------------+-----------------+---------------------
        6 | 2026-03-22 09:15:00+00 | 2026-03-24 11:20:00+00 | 2 days 02:05:00 | 50.0833333333333333
        8 | 2026-04-28 11:00:00+00 | 2026-04-30 08:00:00+00 | 1 day 21:00:00  | 45.0000000000000000
       11 | 2026-06-18 13:25:00+00 | 2026-06-20 09:00:00+00 | 1 day 19:35:00  | 43.5833333333333333
        2 | 2026-01-17 18:40:00+00 | 2026-01-19 08:30:00+00 | 1 day 13:50:00  | 37.8333333333333333
(4 rows)
```

`extract(epoch FROM interval)` converts an interval to seconds, the reliable way to get a plain number.

### 9.2 Intervals

An `interval` stores three separate components: months, days and microseconds. That is why `1 month` and `30 days`
behave differently when added to a date, even though they compare equal (comparison assumes 30-day months and 24-hour
days):

```sql
SELECT interval '1 day' = interval '24 hours' AS equal_, interval '1 month' = interval '30 days' AS month_eq,
       interval '1 year 2 months 3 days 04:05:06' AS iv, interval 'P1Y2M3DT4H5M6S' AS iso,
       make_interval(days => 10, hours => 3) AS mi;
```

```text
 equal_ | month_eq |              iv               |              iso              |        mi        
--------+----------+-------------------------------+-------------------------------+------------------
 t      | t        | 1 year 2 mons 3 days 04:05:06 | 1 year 2 mons 3 days 04:05:06 | 10 days 03:00:00
(1 row)
```

`1 day` and `24 hours` compare equal but give different results across a daylight-saving change (section 10.4). ISO 8601
durations (`P1Y2M3DT4H5M6S`) are accepted as input.

Aggregating and normalising intervals:

```sql
SELECT avg(shipped_at - ordered_at) AS avg_lead, max(shipped_at - ordered_at) AS max_lead,
       justify_hours(interval '50 hours') AS jh, justify_days(interval '45 days') AS jd,
       justify_interval(interval '1 month -1 hour') AS ji
FROM orders;
```

```text
 avg_lead |    max_lead     |       jh        |      jd       |        ji        
----------+-----------------+-----------------+---------------+------------------
 31:29:25 | 2 days 02:05:00 | 2 days 02:00:00 | 1 mon 15 days | 29 days 23:00:00
(1 row)
```

`avg` of intervals yields `31:29:25` (31 hours): the hours are not folded into days unless you `justify_hours`. Multiply
an interval by a number to scale it: `interval '1 day' * 7`, or build one from a column with
`make_interval(days => n)` or `n * interval '1 day'`.

Adding to timestamps:

```sql
SELECT ordered_at, ordered_at + interval '3 days' AS due FROM orders WHERE order_id = 9;
```

```text
       ordered_at       |          due           
------------------------+------------------------
 2026-05-15 22:10:00+00 | 2026-05-18 22:10:00+00
(1 row)
```

### 9.3 `age`: calendar-aware differences

`age(a, b)` returns a "symbolic" interval in years, months and days, counting whole calendar months. It is the right
tool for "how old" or "how long employed":

```sql
SELECT name, hired_on, age(date '2026-12-13', hired_on) AS tenure,
       extract(year FROM age(date '2026-12-13', hired_on)) AS full_years
FROM employees ORDER BY hired_on LIMIT 4;
```

```text
    name     |  hired_on  |         tenure          | full_years 
-------------+------------+-------------------------+------------
 Sofia Conti | 2018-03-01 | 8 years 9 mons 12 days  |          8
 Marco Greco | 2019-06-15 | 7 years 5 mons 28 days  |          7
 Laura Ferri | 2019-09-01 | 7 years 3 mons 12 days  |          7
 Paolo Ricci | 2020-01-20 | 6 years 10 mons 24 days |          6
(4 rows)
```

`age(x)` with one argument means `age(current_date, x)`; a fixed date is used here so the output is reproducible.
Do not compute ages as `(today - birthday) / 365`: leap years make that wrong around birthdays.

### 9.4 Building dates: `make_date`, `make_time`, `make_timestamp`, `make_timestamptz`

```sql
SELECT make_date(2026, 2, 28) AS d, make_time(14, 30, 0.5) AS t,
       make_timestamp(2026, 3, 29, 2, 30, 0) AS ts,
       make_timestamptz(2026, 3, 29, 2, 30, 0, 'Europe/Rome') AS tstz;
SELECT make_date(2026, 2, 30);
```

```text
     d      |     t      |         ts          |          tstz          
------------+------------+---------------------+------------------------
 2026-02-28 | 14:30:00.5 | 2026-03-29 02:30:00 | 2026-03-29 01:30:00+00
(1 row)

ERROR:  date field value out of range: 2026-02-30
```

Building dates from numbers avoids locale-dependent string parsing. Note the `tstz` column: 02:30 on 29 March 2026 does
not exist in Rome (clocks jump from 02:00 to 03:00), and PostgreSQL silently resolves it to 03:30 local time, which is
01:30 UTC. Section 10.4 has more on this.

### 9.5 Formatting with `to_char`

```sql
SELECT order_id,
       to_char(ordered_at, 'YYYY-MM-DD HH24:MI') AS iso,
       to_char(ordered_at, 'Dy DD Mon YYYY') AS short_,
       to_char(ordered_at, 'FMDay, FMDDth FMMonth YYYY') AS long_,
       to_char(ordered_at, 'IYYY-"W"IW') AS iso_week,
       to_char(ordered_at, 'HH12:MI AM') AS ampm
FROM orders WHERE order_id IN (1, 9);
```

```text
 order_id |       iso        |     short_      |          long_           | iso_week |   ampm   
----------+------------------+-----------------+--------------------------+----------+----------
        1 | 2026-01-05 10:12 | Mon 05 Jan 2026 | Monday, 5th January 2026 | 2026-W02 | 10:12 AM
        9 | 2026-05-15 22:10 | Fri 15 May 2026 | Friday, 15th May 2026    | 2026-W20 | 10:10 PM
(2 rows)
```

Key patterns:

| Pattern | Meaning | Pattern | Meaning |
|---|---|---|---|
| `YYYY` | 4-digit year | `IYYY` | ISO week-numbering year |
| `MM` | month 01-12 | `IW` | ISO week 01-53 |
| `Mon` / `Month` | Jan / January (padded to 9 chars) | `Q` | quarter |
| `DD` | day of month 01-31 | `DDD` | day of year |
| `Dy` / `Day` | Mon / Monday (padded) | `ID` | ISO day of week, 1 = Monday |
| `HH24` / `HH12` | hour | `MI` / `SS` / `MS` / `US` | minute, second, milli, micro |
| `AM` / `PM` | meridiem | `TZ` / `OF` | zone abbreviation / UTC offset |
| `FM` prefix | suppress padding | `th` suffix | ordinal suffix (5th) |
| `"text"` | literal text | `TM` prefix | translated names per `lc_time` |

Two common mistakes: `MM` is month, `MI` is minute (unlike Java's `mm`); and `YYYY` combined with `IW` gives the wrong
year for dates near New Year: always pair `IYYY` with `IW`.

### 9.6 Parsing with `to_date` and `to_timestamp`

```sql
SELECT to_date('05/01/2026', 'DD/MM/YYYY') AS eu, to_date('January 5, 2026', 'Month DD, YYYY') AS long_,
       to_timestamp('2026-01-05 10:12', 'YYYY-MM-DD HH24:MI') AS ts, to_timestamp(1767607920) AS from_epoch;
SELECT to_date('2026-02-30', 'YYYY-MM-DD');
```

```text
     eu     |   long_    |           ts           |       from_epoch       
------------+------------+------------------------+------------------------
 2026-01-05 | 2026-01-05 | 2026-01-05 10:12:00+00 | 2026-01-05 10:12:00+00
(1 row)

ERROR:  date/time field value out of range: "2026-02-30"
```

`to_timestamp(text, format)` returns `timestamptz`, interpreting the text in the session time zone. Plain casting
(`'2026-01-05'::date`) is simpler for ISO 8601 input and is what you should use for it. For other formats the cast
depends on the `DateStyle` setting, which makes it fragile:

```sql
SELECT '2026-01-05'::date AS iso_input, '05/01/2026'::date AS ambiguous_mdy;
SET datestyle = 'ISO, DMY';
SELECT '05/01/2026'::date AS dmy;
```

```text
 iso_input  | ambiguous_mdy 
------------+---------------
 2026-01-05 | 2026-05-01
(1 row)

SET
    dmy     
------------
 2026-01-05
(1 row)
```

The same string meant 1 May or 5 January depending on a session setting. Use `to_date` with an explicit format for
anything that is not ISO 8601.

---

## 10. Time zones

### 10.1 What `timestamptz` really stores

`timestamp with time zone` does **not** store a time zone. It stores an absolute instant (internally UTC microseconds).
On input, a value without an explicit offset is interpreted in the session `TimeZone`; on output it is converted to the
session `TimeZone`. The same stored row looks different to sessions in different zones:

```sql
SHOW timezone;
SELECT order_id, ordered_at FROM orders WHERE order_id = 9;
SET timezone = 'America/Los_Angeles';
SELECT order_id, ordered_at FROM orders WHERE order_id = 9;
SET timezone = 'Europe/Rome';
SELECT order_id, ordered_at FROM orders WHERE order_id = 9;
RESET timezone;
```

```text
 TimeZone 
----------
 UTC
(1 row)

 order_id |       ordered_at       
----------+------------------------
        9 | 2026-05-15 22:10:00+00
(1 row)

SET
 order_id |       ordered_at       
----------+------------------------
        9 | 2026-05-15 15:10:00-07
(1 row)

SET
 order_id |       ordered_at       
----------+------------------------
        9 | 2026-05-16 00:10:00+02
(1 row)

RESET
```

Same instant, three renderings. Note that for the Rome session the order is on **16 May**: every date-based report
(`date_trunc('day', ...)`, `::date`, `extract(day ...)`) depends on the session time zone. Set it explicitly in reporting
jobs (`SET timezone = ...`, or per role/database with `ALTER ROLE ... SET timezone`).

`timestamp without time zone` is the opposite: a wall-clock reading with no zone, never converted. Use it for things
that are genuinely local and zone-free ("the shop opens at 09:00 every day"); use `timestamptz` for events that
happened at a moment in time. Input with an explicit offset or zone name is converted to the instant:

```sql
SELECT timestamptz '2026-05-15 22:10:00+02' AS with_offset,
       timestamptz '2026-05-15 22:10:00 Europe/Rome' AS with_zone_name;
```

```text
      with_offset       |     with_zone_name     
------------------------+------------------------
 2026-05-15 20:10:00+00 | 2026-05-15 20:10:00+00
(1 row)
```

### 10.2 `AT TIME ZONE` goes both ways

`AT TIME ZONE` converts between the two types, and its direction depends on the input type:

| Input | `x AT TIME ZONE 'Z'` returns | Meaning |
|---|---|---|
| `timestamptz` | `timestamp` | the wall-clock time in zone Z at that instant |
| `timestamp` | `timestamptz` | the instant when the wall clock in zone Z showed x |

```sql
SELECT ordered_at, ordered_at AT TIME ZONE 'Europe/Rome' AS rome_wall_clock,
       pg_typeof(ordered_at AT TIME ZONE 'Europe/Rome') AS t
FROM orders WHERE order_id = 9;
SELECT timestamp '2026-05-15 22:10' AT TIME ZONE 'Europe/Rome' AS rome_local_to_instant,
       pg_typeof(timestamp '2026-05-15 22:10' AT TIME ZONE 'Europe/Rome') AS t;
```

```text
       ordered_at       |   rome_wall_clock   |              t              
------------------------+---------------------+-----------------------------
 2026-05-15 22:10:00+00 | 2026-05-16 00:10:00 | timestamp without time zone
(1 row)

 rome_local_to_instant  |            t             
------------------------+--------------------------
 2026-05-15 20:10:00+00 | timestamp with time zone
(1 row)
```

Applying it twice (`ts AT TIME ZONE 'UTC' AT TIME ZONE 'Europe/Rome'`) is the idiom for "this `timestamp` column holds UTC
wall-clock values; show it as Rome wall-clock time". `AT LOCAL` (PostgreSQL 17+) means "at the session time zone":

```sql
SELECT ordered_at AT LOCAL AS at_local FROM orders WHERE order_id = 9;
```

```text
      at_local       
---------------------
 2026-05-15 22:10:00
(1 row)
```

### 10.3 Per-row time zones: each customer's local time

Store the IANA zone name per customer (or per store) and convert at query time. Here a small `VALUES` list stands in
for a `time_zone` column:

```sql
SELECT o.order_id, c.city, o.ordered_at,
       (o.ordered_at AT TIME ZONE tz.zone)::date        AS local_date,
       to_char(o.ordered_at AT TIME ZONE tz.zone, 'HH24:MI') AS local_time
FROM orders o
JOIN customers c USING (customer_id)
JOIN (VALUES ('Seattle', 'America/Los_Angeles'),
             ('Paris',   'Europe/Paris'),
             ('Milan',   'Europe/Rome')) AS tz(city, zone) ON tz.city = c.city
WHERE o.order_id IN (1, 2, 9, 18)
ORDER BY o.order_id;
```

```text
 order_id |  city   |       ordered_at       | local_date | local_time 
----------+---------+------------------------+------------+------------
        1 | Paris   | 2026-01-05 10:12:00+00 | 2026-01-05 | 11:12
        2 | Milan   | 2026-01-17 18:40:00+00 | 2026-01-17 | 19:40
        9 | Seattle | 2026-05-15 22:10:00+00 | 2026-05-15 | 15:10
       18 | Paris   | 2026-11-20 21:30:00+00 | 2026-11-20 | 22:30
(4 rows)
```

Paris is UTC+1 in January and November, and Seattle is UTC-7 in May (daylight time): the zone database applies the
right offset for each date. That is why you store zone *names*, never fixed offsets.

### 10.4 Daylight-saving pitfalls

In 2026 Europe switches to summer time on 29 March (02:00 becomes 03:00) and back on 25 October (03:00 becomes 02:00).

**Adding a day is not adding 24 hours.** `interval '1 day'` keeps the wall-clock time; `interval '24 hours'` adds
elapsed time:

```sql
SET timezone = 'Europe/Rome';
SELECT timestamptz '2026-03-28 12:00' + interval '1 day'    AS plus_1_day,
       timestamptz '2026-03-28 12:00' + interval '24 hours' AS plus_24_hours;
SELECT timestamptz '2026-03-29 03:00' - timestamptz '2026-03-29 01:00' AS elapsed_over_gap;
```

```text
SET
       plus_1_day       |     plus_24_hours      
------------------------+------------------------
 2026-03-29 12:00:00+02 | 2026-03-29 13:00:00+02
(1 row)

 elapsed_over_gap 
------------------
 01:00:00
(1 row)
```

From 01:00 to 03:00 on the switch night is one hour of real time.

**Non-existent and ambiguous local times.** 02:30 on 29 March does not exist; 02:30 on 25 October happens twice:

```sql
SELECT timestamptz '2026-03-29 02:30' AS nonexistent, timestamptz '2026-10-25 02:30' AS ambiguous;
```

```text
      nonexistent       |       ambiguous        
------------------------+------------------------
 2026-03-29 03:30:00+02 | 2026-10-25 02:30:00+01
(1 row)
```

PostgreSQL silently moves the non-existent time forward and picks the *later* (standard time) occurrence of the
ambiguous one. Neither raises an error. If you schedule jobs in local time, decide explicitly what should happen on
those nights.

**Hourly series and day lengths.** A series in a zone with DST shows the repeated hour, and days are 23 or 25 hours
long:

```sql
SELECT g AS hour_ FROM generate_series(timestamptz '2026-10-25 00:00', timestamptz '2026-10-25 04:00', interval '1 hour') AS g;
SELECT g::date AS day, count(*)
FROM generate_series(timestamptz '2026-03-28', timestamptz '2026-03-30 23:00', interval '1 hour') AS g
GROUP BY 1 ORDER BY 1;
RESET timezone;
```

```text
         hour_          
------------------------
 2026-10-25 00:00:00+02
 2026-10-25 01:00:00+02
 2026-10-25 02:00:00+02
 2026-10-25 02:00:00+01
 2026-10-25 03:00:00+01
 2026-10-25 04:00:00+01
(6 rows)

    day     | count 
------------+-------
 2026-03-28 |    24
 2026-03-29 |    23
 2026-03-30 |    24
(3 rows)
```

A report of "hourly sales per day" will legitimately show 23 or 25 rows on those days.

**POSIX-style offsets are inverted.** A time zone written as an offset string follows POSIX, where positive means *west*
of Greenwich. Both `'UTC+2'` and `'+02:00'` mean UTC **minus** two hours:

```sql
SELECT timestamptz '2026-05-15 22:10:00+00' AT TIME ZONE 'UTC+2'          AS posix_style,
       timestamptz '2026-05-15 22:10:00+00' AT TIME ZONE '+02:00'         AS iso_offset_also_posix,
       timestamptz '2026-05-15 22:10:00+00' AT TIME ZONE INTERVAL '+02:00' AS interval_offset,
       timestamptz '2026-05-15 22:10:00+00' AT TIME ZONE 'Etc/GMT-2'      AS etc_gmt;
```

```text
     posix_style     | iso_offset_also_posix |   interval_offset   |       etc_gmt       
---------------------+-----------------------+---------------------+---------------------
 2026-05-15 20:10:00 | 2026-05-15 20:10:00   | 2026-05-16 00:10:00 | 2026-05-16 00:10:00
(1 row)
```

Use IANA names (`'Europe/Rome'`) or an `interval` offset. Even `Etc/GMT-2` means UTC+2 (the IANA `Etc` zones keep the
POSIX sign). Available zones and their current offsets are in `pg_timezone_names`:

```sql
SELECT name, abbrev, utc_offset, is_dst FROM pg_timezone_names
WHERE name IN ('Europe/Rome', 'America/Los_Angeles', 'Asia/Kolkata', 'UTC') ORDER BY utc_offset;
```

```text
        name         | abbrev | utc_offset | is_dst 
---------------------+--------+------------+--------
 America/Los_Angeles | PST    | -08:00:00  | f
 UTC                 | UTC    | 00:00:00   | f
 Europe/Rome         | CET    | 01:00:00   | f
 Asia/Kolkata        | IST    | 05:30:00   | f
(4 rows)
```

(The offsets are those in effect "now", i.e. December when this was run.)

### 10.5 Time zones in MySQL, MariaDB and SQLite

MySQL and MariaDB have two types with different semantics: `DATETIME` is a zone-less wall-clock value (like PostgreSQL's
`timestamp`), `TIMESTAMP` is converted from the session `time_zone` to UTC on write and back on read (like
`timestamptz`, but limited to 1970-2038). The shop schema uses `DATETIME` and stores UTC by convention.

```sql
CREATE TEMPORARY TABLE tzdemo (dt DATETIME, ts TIMESTAMP);
SET time_zone = '+00:00';
INSERT INTO tzdemo VALUES ('2026-05-15 22:10:00', '2026-05-15 22:10:00');
SET time_zone = '-07:00';
SELECT dt, ts FROM tzdemo;
```

MySQL 8.4 (MariaDB identical):

```text
+---------------------+---------------------+
| dt                  | ts                  |
+---------------------+---------------------+
| 2026-05-15 22:10:00 | 2026-05-15 15:10:00 |
+---------------------+---------------------+
```

`CONVERT_TZ(value, from_zone, to_zone)` converts explicitly. Named zones work only if the server's time-zone tables
are loaded (`mysql_tzinfo_to_sql`); in these containers they are, so both forms work. Unlike PostgreSQL, MySQL's
`'+02:00'` means UTC **plus** two hours:

```sql
SELECT CONVERT_TZ('2026-05-15 22:10:00', '+00:00', '+02:00') AS offset_ok,
       CONVERT_TZ('2026-05-15 22:10:00', 'UTC', 'Europe/Rome') AS named;
```

MySQL 8.4 (MariaDB identical):

```text
+---------------------+---------------------+
| offset_ok           | named               |
+---------------------+---------------------+
| 2026-05-16 00:10:00 | 2026-05-16 00:10:00 |
+---------------------+---------------------+
```

Without loaded tables, `CONVERT_TZ` with a zone name returns NULL rather than raising an error.

SQLite has no time-zone support beyond the `'localtime'` and `'utc'` modifiers, which use the **host operating system's**
zone. It understands explicit offsets in ISO-8601 input and normalises them to UTC:

```sql
SELECT datetime('2026-05-15 22:10:00', 'localtime') AS localtime_, datetime('2026-05-15T22:10:00+02:00') AS with_offset;
```

SQLite 3.55 (host zone Europe/Rome; the first column depends on your machine):

```text
╭─────────────────────┬─────────────────────╮
│     localtime_      │     with_offset     │
╞═════════════════════╪═════════════════════╡
│ 2026-05-16 00:10:00 │ 2026-05-15 20:10:00 │
╰─────────────────────┴─────────────────────╯
```

For named zones in SQLite, convert in the application. Store UTC everywhere.

---

## 11. Generating series and calendars

Reports need rows for days or months *with no data*. Aggregating the orders table alone cannot produce them; you
generate the calendar and `LEFT JOIN` the facts to it.

### 11.1 A month calendar with zero-filled counts

```sql
SELECT m::date AS month, count(o.order_id) AS orders
FROM generate_series(date '2026-01-01', date '2026-12-01', interval '1 month') AS m
LEFT JOIN orders o ON o.ordered_at >= m AND o.ordered_at < m + interval '1 month'
GROUP BY m ORDER BY m;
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

Two details: `count(o.order_id)`, not `count(*)`, so a month with no orders counts 0 rather than 1 (the calendar row
itself); and the join uses a half-open range on the raw column, so an index on `ordered_at` can be used.

With `date` arguments and an `interval` step, `generate_series` resolves to the `timestamptz` variant, so the
boundaries are midnights **in the session time zone**. For a calendar independent of the session, generate
`timestamp` values (`date '2026-01-01'::timestamp`) or use integers: `SELECT date '2026-01-01' + g FROM generate_series(0, 364) g`.

### 11.2 A day calendar with attributes

```sql
-- file: calendar.sql
SELECT d::date AS day,
       to_char(d, 'Dy') AS dow,
       extract(isodow FROM d) >= 6 AS weekend,
       (date_trunc('month', d) + interval '1 month - 1 day')::date AS month_end,
       to_char(d, 'IYYY-IW') AS iso_week
FROM generate_series(date '2026-02-26', date '2026-03-03', interval '1 day') AS d;
```

```text
    day     | dow | weekend | month_end  | iso_week 
------------+-----+---------+------------+----------
 2026-02-26 | Thu | f       | 2026-02-28 | 2026-09
 2026-02-27 | Fri | f       | 2026-02-28 | 2026-09
 2026-02-28 | Sat | t       | 2026-02-28 | 2026-09
 2026-03-01 | Sun | t       | 2026-03-31 | 2026-09
 2026-03-02 | Mon | f       | 2026-03-31 | 2026-10
 2026-03-03 | Tue | f       | 2026-03-31 | 2026-10
(6 rows)
```

In a data warehouse you would materialise this once into a `calendar` table with holidays, fiscal periods and so on,
and join to it.

Counting business days (Monday to Friday) in March 2026:

```sql
SELECT count(*) AS business_days_march
FROM generate_series(date '2026-03-01', date '2026-03-31', interval '1 day') AS d
WHERE extract(isodow FROM d) < 6;
```

```text
 business_days_march 
---------------------
                  22
(1 row)
```

### 11.3 Period boundaries

```sql
SELECT date_trunc('month', current_date)::date AS first_of_month,
       (date_trunc('month', current_date) + interval '1 month - 1 day')::date AS last_of_month,
       date_trunc('year', current_date)::date AS first_of_year,
       current_date - extract(isodow FROM current_date)::int + 1 AS this_monday;
```

```text
 first_of_month | last_of_month | first_of_year | this_monday 
----------------+---------------+---------------+-------------
 2026-12-01     | 2026-12-31    | 2026-01-01    | 2026-12-07
(1 row)
```

(Run on 13 December 2026; your output will reflect today's date.) For filters, prefer "first day of the *next* month"
as an exclusive upper bound over "last day of this month", which drops timestamps after midnight of the last day.

### 11.4 Calendars in other engines

MySQL and MariaDB use a recursive CTE (or MariaDB's `seq_...` tables); SQLite can use a recursive CTE or the CLI's
`generate_series`:

```sql
WITH RECURSIVE cal(d) AS (
    SELECT date('2026-02-26')
    UNION ALL
    SELECT date(d, '+1 day') FROM cal WHERE d < '2026-03-02'
)
SELECT d AS day FROM cal;
```

```sql
SELECT date('2026-02-26', '+' || value || ' days') AS day FROM generate_series(0, 4);
```

SQLite 3.55 (both produce the same rows):

```text
╭────────────╮
│    day     │
╞════════════╡
│ 2026-02-26 │
│ 2026-02-27 │
│ 2026-02-28 │
│ 2026-03-01 │
│ 2026-03-02 │
╰────────────╯
```

In MySQL the recursive CTE is the same shape with `d + INTERVAL 1 DAY`; set `cte_max_recursion_depth` (default 1000)
higher for long calendars. Recursive CTEs in general are covered in
[Window functions and CTEs](06-window-functions-and-ctes.md).

---

## 12. Dates in MySQL, MariaDB and SQLite

### 12.1 MySQL and MariaDB date functions

Field extraction uses one function per field, plus standard `EXTRACT`:

```sql
SELECT order_id, ordered_at, YEAR(ordered_at) AS y, MONTH(ordered_at) AS m,
       DAYOFWEEK(ordered_at) AS dow_sun1, WEEKDAY(ordered_at) AS wd_mon0,
       WEEK(ordered_at) AS wk_mode0, WEEK(ordered_at, 3) AS iso_wk, QUARTER(ordered_at) AS q,
       EXTRACT(YEAR_MONTH FROM ordered_at) AS ym
FROM orders WHERE order_id IN (1, 9);
```

MySQL 8.4 (MariaDB identical):

```text
+----------+---------------------+------+------+----------+---------+----------+--------+------+--------+
| order_id | ordered_at          | y    | m    | dow_sun1 | wd_mon0 | wk_mode0 | iso_wk | q    | ym     |
+----------+---------------------+------+------+----------+---------+----------+--------+------+--------+
|        1 | 2026-01-05 10:12:00 | 2026 |    1 |        2 |       0 |        1 |      2 |    1 | 202601 |
|        9 | 2026-05-15 22:10:00 | 2026 |    5 |        6 |       4 |       19 |     20 |    2 | 202605 |
+----------+---------------------+------+------+----------+---------+----------+--------+------+--------+
```

Day-of-week numbering is a minefield: `DAYOFWEEK` is 1 = Sunday, `WEEKDAY` is 0 = Monday, PostgreSQL's `dow` is
0 = Sunday and `isodow` 1 = Monday. `WEEK()` without a mode uses mode 0 (weeks start on Sunday, week 0 possible); mode 3
is ISO 8601.

Formatting uses `DATE_FORMAT` with `%` specifiers (parsing: `STR_TO_DATE` with the same specifiers):

```sql
SELECT order_id, DATE_FORMAT(ordered_at, '%Y-%m-%d %H:%i') AS iso, DATE_FORMAT(ordered_at, '%a %d %b %Y') AS short_,
       DATE_FORMAT(ordered_at, '%W, %D %M %Y') AS long_, DATE_FORMAT(ordered_at, '%x-W%v') AS iso_week
FROM orders WHERE order_id IN (1, 9);
```

MySQL 8.4 (MariaDB identical):

```text
+----------+------------------+-----------------+--------------------------+----------+
| order_id | iso              | short_          | long_                    | iso_week |
+----------+------------------+-----------------+--------------------------+----------+
|        1 | 2026-01-05 10:12 | Mon 05 Jan 2026 | Monday, 5th January 2026 | 2026-W02 |
|        9 | 2026-05-15 22:10 | Fri 15 May 2026 | Friday, 15th May 2026    | 2026-W20 |
+----------+------------------+-----------------+--------------------------+----------+
```

Note `%i` is minutes and `%M` is the month *name*: the opposite trap from `to_char`.

Arithmetic uses `INTERVAL` expressions:

```sql
SELECT DATE_ADD('2026-01-31', INTERVAL 1 MONTH) AS plus_month, '2026-03-01' + INTERVAL 30 DAY AS plus_days,
       DATE_SUB('2026-03-01', INTERVAL 1 DAY) AS minus, DATEDIFF('2026-03-01', '2026-01-01') AS days_between,
       LAST_DAY('2026-02-10') AS last_day, MAKEDATE(2026, 60) AS makedate,
       STR_TO_DATE('05/01/2026', '%d/%m/%Y') AS parsed;
```

MySQL 8.4 (MariaDB identical):

```text
+------------+------------+------------+--------------+------------+------------+------------+
| plus_month | plus_days  | minus      | days_between | last_day   | makedate   | parsed     |
+------------+------------+------------+--------------+------------+------------+------------+
| 2026-02-28 | 2026-03-31 | 2026-02-28 |           59 | 2026-02-28 | 2026-03-01 | 2026-01-05 |
+------------+------------+------------+--------------+------------+------------+------------+
```

`TIMESTAMPDIFF(unit, a, b)` counts **whole** units between two values (truncating), and is the MySQL way to compute
ages and durations:

```sql
SELECT order_id, TIMESTAMPDIFF(HOUR, ordered_at, shipped_at) AS hours,
       TIMESTAMPDIFF(MINUTE, ordered_at, shipped_at) AS minutes, TIMEDIFF(shipped_at, ordered_at) AS td
FROM orders WHERE order_id IN (6, 8);
SELECT name, hired_on, TIMESTAMPDIFF(YEAR, hired_on, '2026-12-13') AS full_years,
       TIMESTAMPDIFF(MONTH, hired_on, '2026-12-13') AS months
FROM employees ORDER BY hired_on LIMIT 3;
```

MySQL 8.4 (MariaDB identical):

```text
+----------+-------+---------+----------+
| order_id | hours | minutes | td       |
+----------+-------+---------+----------+
|        6 |    50 |    3005 | 50:05:00 |
|        8 |    45 |    2700 | 45:00:00 |
+----------+-------+---------+----------+
+-------------+------------+------------+--------+
| name        | hired_on   | full_years | months |
+-------------+------------+------------+--------+
| Sofia Conti | 2018-03-01 |          8 |    105 |
| Marco Greco | 2019-06-15 |          7 |     89 |
| Laura Ferri | 2019-09-01 |          7 |     87 |
+-------------+------------+------------+--------+
```

Epoch conversion and the session zone:

```sql
SELECT UNIX_TIMESTAMP('2026-01-05 10:12:00') AS epoch, FROM_UNIXTIME(1767607920) AS back,
       @@session.time_zone AS tz, @@system_time_zone AS sys_tz;
```

MySQL 8.4 (MariaDB identical):

```text
+------------+---------------------+--------+--------+
| epoch      | back                | tz     | sys_tz |
+------------+---------------------+--------+--------+
| 1767607920 | 2026-01-05 10:12:00 | SYSTEM | UTC    |
+------------+---------------------+--------+--------+
```

`UNIX_TIMESTAMP` interprets its argument in the session time zone; the result is right here only because the server
runs in UTC.

MySQL has no `date_trunc`. Monthly buckets are written with `DATE_FORMAT(x, '%Y-%m-01')` (a string) or
`LAST_DAY(x) + INTERVAL 1 DAY - INTERVAL 1 MONTH` (a date):

```sql
SELECT DATE_FORMAT(ordered_at, '%Y-%m-01') AS month, COUNT(*) AS orders FROM orders GROUP BY month ORDER BY month LIMIT 3;
```

MySQL 8.4:

```text
+------------+--------+
| month      | orders |
+------------+--------+
| 2026-01-01 |      2 |
| 2026-02-01 |      2 |
| 2026-03-01 |      2 |
+------------+--------+
```

Invalid dates produce NULL with a warning, and MariaDB is laxer than MySQL in `STR_TO_DATE`:

```sql
SELECT STR_TO_DATE('2026-02-30', '%Y-%m-%d') AS bad;
SELECT DATE('2026-02-30') AS bad2;
SHOW WARNINGS;
```

MySQL 8.4:

```text
+------+
| bad  |
+------+
| NULL |
+------+
+------+
| bad2 |
+------+
| NULL |
+------+
+---------+------+----------------------------------------+
| Level   | Code | Message                                |
+---------+------+----------------------------------------+
| Warning | 1292 | Incorrect datetime value: '2026-02-30' |
+---------+------+----------------------------------------+
```

MariaDB 11.4:

```text
+------------+
| bad        |
+------------+
| 2026-02-30 |
+------------+
+------+
| bad2 |
+------+
| NULL |
+------+
+---------+------+----------------------------------------+
| Level   | Code | Message                                |
+---------+------+----------------------------------------+
| Warning | 1292 | Incorrect datetime value: '2026-02-30' |
+---------+------+----------------------------------------+
```

MariaDB's `STR_TO_DATE` returned the impossible date `2026-02-30`. Validate parsed dates (for example by round-tripping
through `DATE_FORMAT`) before trusting them.

### 12.2 SQLite date functions

SQLite has no date types. Dates are stored as ISO-8601 text (as in the shop), Julian day numbers (`REAL`) or Unix
seconds (`INTEGER`), and six functions convert between them: `date()`, `time()`, `datetime()`, `julianday()`,
`unixepoch()` and `strftime()` (plus `timediff()` since 3.43). Each takes a time value followed by any number of
*modifiers*.

```sql
SELECT date('now') IS NOT NULL AS ok, typeof(date('now')) AS t, typeof(unixepoch()) AS t2, typeof(julianday('now')) AS t3;
```

SQLite 3.55:

```text
╭────┬──────┬─────────┬──────╮
│ ok │  t   │   t2    │  t3  │
╞════╪══════╪═════════╪══════╡
│  1 │ text │ integer │ real │
╰────┴──────┴─────────┴──────╯
```

Fields with `strftime` (all results are text):

```sql
SELECT order_id, ordered_at, date(ordered_at) AS d, strftime('%Y', ordered_at) AS y, strftime('%m', ordered_at) AS m,
       strftime('%w', ordered_at) AS dow_sun0, strftime('%u', ordered_at) AS isodow, strftime('%V', ordered_at) AS iso_wk,
       strftime('%G-W%V', ordered_at) AS iso_week, strftime('%j', ordered_at) AS doy
FROM orders WHERE order_id IN (1, 9);
```

SQLite 3.55:

```text
╭──────────┬─────────────────────┬────────────┬──────┬────┬──────────┬────────┬────────┬──────────┬─────╮
│ order_id │     ordered_at      │     d      │  y   │ m  │ dow_sun0 │ isodow │ iso_wk │ iso_week │ doy │
╞══════════╪═════════════════════╪════════════╪══════╪════╪══════════╪════════╪════════╪══════════╪═════╡
│        1 │ 2026-01-05 10:12:00 │ 2026-01-05 │ 2026 │ 01 │ 1        │ 1      │ 02     │ 2026-W02 │ 005 │
│        9 │ 2026-05-15 22:10:00 │ 2026-05-15 │ 2026 │ 05 │ 5        │ 5      │ 20     │ 2026-W20 │ 135 │
╰──────────┴─────────────────────┴────────────┴──────┴────┴──────────┴────────┴────────┴──────────┴─────╯
```

Since `strftime` returns text, compare with text (`strftime('%Y', d) = '2026'`) or cast (`CAST(strftime('%Y', d) AS INTEGER)`).

Arithmetic with modifiers:

```sql
SELECT date('2026-01-31', '+1 month') AS plus_month, date('2026-01-31', '+1 month', 'floor') AS floored,
       date('2026-03-01', '+30 days') AS plus_days,
       date('2026-02-10', 'start of month', '+1 month', '-1 day') AS last_day,
       date('2026-12-13', 'weekday 1') AS next_monday, date('2026-12-13', '-6 days', 'weekday 1') AS this_monday;
```

SQLite 3.55:

```text
╭────────────┬────────────┬────────────┬────────────┬─────────────┬─────────────╮
│ plus_month │  floored   │ plus_days  │  last_day  │ next_monday │ this_monday │
╞════════════╪════════════╪════════════╪════════════╪═════════════╪═════════════╡
│ 2026-03-03 │ 2026-02-28 │ 2026-03-31 │ 2026-02-28 │ 2026-12-14  │ 2026-12-07  │
╰────────────┴────────────┴────────────┴────────────┴─────────────┴─────────────╯
```

**SQLite's month arithmetic overflows instead of clamping**: 31 January plus one month is "31 February", normalised to
3 March. The `floor` modifier (3.46+) clamps to the end of the month like the other engines. `weekday N` moves forward to
the next day with that weekday (0 = Sunday), staying put if already there.

Differences and epochs:

```sql
SELECT julianday('2026-03-01') - julianday('2026-01-01') AS days_between, unixepoch('2026-01-05 10:12:00') AS epoch,
       datetime(1767607920, 'unixepoch') AS back, datetime('2026-05-15 22:10:00', '+2 hours') AS plus2h;
SELECT order_id, round((julianday(shipped_at) - julianday(ordered_at)) * 24, 2) AS hours,
       unixepoch(shipped_at) - unixepoch(ordered_at) AS seconds, timediff(shipped_at, ordered_at) AS td
FROM orders WHERE order_id IN (6, 8);
```

SQLite 3.55:

```text
╭──────────────┬────────────┬─────────────────────┬─────────────────────╮
│ days_between │   epoch    │        back         │       plus2h        │
╞══════════════╪════════════╪═════════════════════╪═════════════════════╡
│         59.0 │ 1767607920 │ 2026-01-05 10:12:00 │ 2026-05-16 00:10:00 │
╰──────────────┴────────────┴─────────────────────┴─────────────────────╯
╭──────────┬───────┬─────────┬──────────────────────────╮
│ order_id │ hours │ seconds │            td            │
╞══════════╪═══════╪═════════╪══════════════════════════╡
│        6 │ 50.08 │  180300 │ +0000-00-02 02:05:00.000 │
│        8 │  45.0 │  162000 │ +0000-00-01 21:00:00.000 │
╰──────────┴───────┴─────────┴──────────────────────────╯
```

Monthly grouping is `strftime('%Y-%m', ...)`:

```sql
SELECT strftime('%Y-%m', ordered_at) AS month, count(*) AS orders FROM orders GROUP BY month ORDER BY month LIMIT 3;
```

SQLite 3.55:

```text
╭─────────┬────────╮
│  month  │ orders │
╞═════════╪════════╡
│ 2026-01 │      2 │
│ 2026-02 │      2 │
│ 2026-03 │      2 │
╰─────────┴────────╯
```

Input validation is weak, and only ISO-8601 text is understood:

```sql
SELECT date('2026-02-30') AS bad, date('2026-2-3') AS no_pad, date('05/01/2026') AS us_format;
```

SQLite 3.55:

```text
╭────────────┬────────┬───────────╮
│    bad     │ no_pad │ us_format │
╞════════════╪════════╪═══════════╡
│ 2026-03-02 │ NULL   │ NULL      │
╰────────────┴────────┴───────────╯
```

`2026-02-30` is accepted and silently normalised to 2 March; non-padded or non-ISO text returns NULL. Because the
shop stores dates as text, those text values must be zero-padded ISO-8601 for comparisons and sorting to work at all.

Whole years between two dates (an `age` equivalent):

```sql
SELECT name, hired_on,
       (julianday('2026-12-13') - julianday(hired_on)) / 365.25 AS approx_years,
       CAST(strftime('%Y', '2026-12-13') AS INTEGER) - CAST(strftime('%Y', hired_on) AS INTEGER)
         - (strftime('%m-%d', '2026-12-13') < strftime('%m-%d', hired_on)) AS full_years
FROM employees ORDER BY hired_on LIMIT 3;
```

SQLite 3.55:

```text
╭─────────────┬────────────┬────────────────────┬────────────╮
│    name     │  hired_on  │    approx_years    │ full_years │
╞═════════════╪════════════╪════════════════════╪════════════╡
│ Sofia Conti │ 2018-03-01 │ 8.7857631759069133 │          8 │
│ Marco Greco │ 2019-06-15 │ 7.4962354551676933 │          7 │
│ Laura Ferri │ 2019-09-01 │ 7.2826830937713893 │          7 │
╰─────────────┴────────────┴────────────────────┴────────────╯
```

The subtraction of a boolean (0 or 1) handles "birthday not reached yet this year".

### 12.3 Date function equivalents

| Task | PostgreSQL | MySQL / MariaDB | SQLite | SQL Server | Oracle |
|---|---|---|---|---|---|
| today | `current_date` | `CURDATE()` | `date('now')` | `CAST(GETDATE() AS date)` | `TRUNC(SYSDATE)` |
| now (txn / stmt) | `now()` | `NOW()` | `datetime('now')` | `SYSDATETIME()` | `SYSTIMESTAMP` |
| year | `extract(year FROM d)` | `YEAR(d)` | `strftime('%Y', d)` | `YEAR(d)`, `DATEPART` | `EXTRACT(YEAR FROM d)` |
| month start | `date_trunc('month', d)` | `DATE_FORMAT(d, '%Y-%m-01')` | `date(d, 'start of month')` | `DATETRUNC(month, d)` | `TRUNC(d, 'MM')` |
| month end | `date_trunc('month', d) + interval '1 month - 1 day'` | `LAST_DAY(d)` | `date(d, 'start of month', '+1 month', '-1 day')` | `EOMONTH(d)` | `LAST_DAY(d)` |
| add 7 days | `d + 7` or `d + interval '7 days'` | `d + INTERVAL 7 DAY` | `date(d, '+7 days')` | `DATEADD(day, 7, d)` | `d + 7` |
| add 1 month | `d + interval '1 month'` (clamps) | `d + INTERVAL 1 MONTH` (clamps) | `date(d, '+1 month')` (overflows) | `DATEADD(month, 1, d)` (clamps) | `ADD_MONTHS(d, 1)` |
| days between | `d2 - d1` | `DATEDIFF(d2, d1)` | `julianday(d2) - julianday(d1)` | `DATEDIFF(day, d1, d2)` | `d2 - d1` |
| whole years | `extract(year FROM age(d2, d1))` | `TIMESTAMPDIFF(YEAR, d1, d2)` | manual (see above) | manual (`DATEDIFF(year)` counts boundaries) | `TRUNC(MONTHS_BETWEEN(d2, d1) / 12)` |
| format | `to_char(d, 'YYYY-MM-DD')` | `DATE_FORMAT(d, '%Y-%m-%d')` | `strftime('%Y-%m-%d', d)` | `FORMAT(d, 'yyyy-MM-dd')` | `TO_CHAR(d, 'YYYY-MM-DD')` |
| parse | `to_date(s, 'DD/MM/YYYY')` | `STR_TO_DATE(s, '%d/%m/%Y')` | ISO text only | `CONVERT(date, s, 103)` | `TO_DATE(s, 'DD/MM/YYYY')` |
| to epoch | `extract(epoch FROM t)` | `UNIX_TIMESTAMP(t)` | `unixepoch(t)` | `DATEDIFF_BIG(second, '1970-01-01', t)` | arithmetic |
| from epoch | `to_timestamp(n)` | `FROM_UNIXTIME(n)` | `datetime(n, 'unixepoch')` | `DATEADD(second, n, '1970-01-01')` | arithmetic |
| zone convert | `t AT TIME ZONE 'Europe/Rome'` | `CONVERT_TZ(t, 'UTC', 'Europe/Rome')` | n/a (`'localtime'` only) | `t AT TIME ZONE 'Central European Standard Time'` | `FROM_TZ(...) AT TIME ZONE ...` |

SQL Server's `DATEDIFF(year, '2025-12-31', '2026-01-01')` returns 1: it counts boundaries crossed, not elapsed time.

---

## 13. Collation-aware comparison and accents

A *collation* defines how strings sort and which strings compare equal. It affects `ORDER BY`, `<`/`>`, `=` (in some
engines), `LIKE`, `GROUP BY`, `DISTINCT`, unique constraints and index usage. Schema-level collation choices are in
[Data types, tables and constraints](02-data-types-tables-and-constraints.md); here is what it means for expressions.

### 13.1 PostgreSQL: deterministic collations and `COLLATE`

PostgreSQL's default collations are *deterministic*: strings that differ in any byte are unequal, so `=` is always
case- and accent-sensitive; the collation only affects ordering. You can override the collation per expression with
`COLLATE`.

> **Caveat for this environment.** The PostgreSQL container used for this series runs on Alpine Linux (musl libc). musl
> implements no locale-specific collation, so the database's libc collation `en_US.utf8` sorts exactly like `"C"`
> (byte order: all uppercase before all lowercase, accented letters last). On a glibc-based system (Debian, Ubuntu,
> RHEL) `en_US.utf8` gives dictionary order. ICU collations such as `"und-x-icu"` behave the same everywhere, which is
> why the examples below use them for dictionary order.

```sql
SELECT x FROM (VALUES ('apple'), ('Banana'), ('cherry'), ('Äpfel')) v(x) ORDER BY x;
SELECT x FROM (VALUES ('apple'), ('Banana'), ('cherry'), ('Äpfel')) v(x) ORDER BY x COLLATE "und-x-icu";
SELECT x FROM (VALUES ('apple'), ('Banana'), ('cherry'), ('Äpfel')) v(x) ORDER BY x COLLATE "sv-x-icu";
```

```text
   x    
--------
 Banana
 apple
 cherry
 Äpfel
(4 rows)

   x    
--------
 Äpfel
 apple
 Banana
 cherry
(4 rows)

   x    
--------
 apple
 Banana
 cherry
 Äpfel
(4 rows)
```

- Default (`en_US.utf8` under musl, i.e. byte order): `Banana` before `apple`, `Äpfel` last.
- `und-x-icu` (Unicode root collation): case and accents are secondary differences, so `Äpfel` sorts with the a's
  (`Äpf` < `app` because `f` < `p`).
- `sv-x-icu` (Swedish): `Ä` is a separate letter after `Z`, so `Äpfel` goes last for linguistic reasons.

Collation is also why "natural" sorting of numbered strings fails, and an ICU option fixes it:

```sql
SELECT x FROM (VALUES ('item10'), ('item9'), ('item1')) v(x) ORDER BY x COLLATE "und-x-icu";
CREATE COLLATION numeric_icu (provider = icu, locale = 'und-u-kn-true');
SELECT x FROM (VALUES ('item10'), ('item9'), ('item1')) v(x) ORDER BY x COLLATE numeric_icu;
```

```text
   x    
--------
 item1
 item10
 item9
(3 rows)

NOTICE:  using standard form "und-u-kn" for ICU locale "und-u-kn-true"
CREATE COLLATION
   x    
--------
 item1
 item9
 item10
(3 rows)
```

### 13.2 Case- and accent-insensitive equality

A *nondeterministic* ICU collation makes `=` ignore differences below a chosen strength. `ks-level1` compares only
base letters, ignoring case and accents:

```sql
CREATE COLLATION ci_ai (provider = icu, locale = 'und-u-ks-level1', deterministic = false);
SELECT 'Müller' = 'MULLER' COLLATE ci_ai AS ci_ai_eq, 'Müller' = 'muller' AS default_eq;
SELECT name FROM customers WHERE name = 'ines garcia' COLLATE ci_ai;
SELECT 'Müller' LIKE 'mu%' COLLATE ci_ai AS like_nondeterministic;
```

```text
CREATE COLLATION
 ci_ai_eq | default_eq 
----------+------------
 t        | f
(1 row)

    name     
-------------
 Ines García
(1 row)

 like_nondeterministic 
-----------------------
 t
(1 row)
```

`LIKE` with a nondeterministic collation is supported since PostgreSQL 18; regular expressions still are not. Use
`ks-level2` for case-insensitive but accent-sensitive comparison. Applying `COLLATE` in a `WHERE` clause prevents the
use of an index built with a different collation; for frequent lookups declare the column (or an expression index) with
the collation.

The traditional alternatives are `lower(a) = lower(b)` (with an expression index on `lower(col)`), `ILIKE`, and the
`citext` extension type.

### 13.3 Removing accents with `unaccent`

The `unaccent` extension strips diacritics using a rules file. It is the simplest way to make search accent-insensitive
when you cannot change collations:

```sql
CREATE EXTENSION unaccent;
SELECT unaccent('Frank Müller, Inès García, Caffè') AS plain;
SELECT name FROM customers WHERE lower(unaccent(name)) LIKE '%garcia%';
```

```text
CREATE EXTENSION
              plain               
----------------------------------
 Frank Muller, Ines Garcia, Caffe
(1 row)

    name     
-------------
 Ines García
(1 row)
```

`unaccent()` is marked `STABLE`, not `IMMUTABLE` (its result depends on a dictionary that could change), so it cannot be
used directly in an expression index. The common workaround is an `IMMUTABLE` SQL wrapper function that calls
`unaccent('unaccent'::regdictionary, x)` with an explicit dictionary; index that wrapper.

### 13.4 MySQL and MariaDB: collations decide equality

In MySQL and MariaDB, the collation affects `=` itself. The defaults are case- and accent-insensitive (`_ai_ci`), so
`'resume' = 'résumé'`. The two servers also differ on trailing spaces: MySQL 8's `utf8mb4_0900_*` collations are
`NO PAD`, MariaDB 11.4's default `utf8mb4_uca1400_ai_ci` is `PAD SPACE`:

```sql
SELECT 'abc' = 'abc   ' AS pad_eq, 'abc' = 'ABC' AS ci_eq, 'resume' = 'résumé' AS ai_eq,
       @@collation_connection, COLLATION(name) FROM customers LIMIT 1;
```

MySQL 8.4:

```text
+--------+-------+-------+------------------------+--------------------+
| pad_eq | ci_eq | ai_eq | @@collation_connection | COLLATION(name)    |
+--------+-------+-------+------------------------+--------------------+
|      0 |     1 |     1 | utf8mb4_0900_ai_ci     | utf8mb4_0900_ai_ci |
+--------+-------+-------+------------------------+--------------------+
```

MariaDB 11.4:

```text
+--------+-------+-------+------------------------+-----------------------+
| pad_eq | ci_eq | ai_eq | @@collation_connection | COLLATION(name)       |
+--------+-------+-------+------------------------+-----------------------+
|      1 |     1 |     1 | utf8mb4_uca1400_ai_ci  | utf8mb4_uca1400_ai_ci |
+--------+-------+-------+------------------------+-----------------------+
```

So a unique index on a `_ai_ci` column rejects `García` when `Garcia` exists. Override per expression with `COLLATE`:

```sql
SELECT name FROM customers WHERE name = 'ines garcia';
SELECT name FROM customers WHERE name = 'ines garcia' COLLATE utf8mb4_0900_as_cs;
SELECT x FROM (SELECT 'apple' AS x UNION ALL SELECT 'Banana' UNION ALL SELECT 'cherry' UNION ALL SELECT 'Äpfel') v ORDER BY x;
SELECT x FROM (SELECT 'apple' AS x UNION ALL SELECT 'Banana' UNION ALL SELECT 'cherry' UNION ALL SELECT 'Äpfel') v ORDER BY x COLLATE utf8mb4_bin;
```

MySQL 8.4 (the case- and accent-sensitive query returns an empty set, which the client prints as nothing):

```text
+--------------+
| name         |
+--------------+
| Ines García  |
+--------------+
+--------+
| x      |
+--------+
| Äpfel  |
| apple  |
| Banana |
| cherry |
+--------+
+--------+
| x      |
+--------+
| Banana |
| apple  |
| cherry |
| Äpfel  |
+--------+
```

MySQL's default collation sorts in dictionary order (it uses its own UCA implementation, independent of the OS); `_bin`
gives byte order.

### 13.5 SQLite

SQLite has three built-in collations: `BINARY` (default, byte order), `NOCASE` (ASCII-only case folding) and `RTRIM`
(ignores trailing spaces). Anything else (Unicode-aware) needs the ICU extension or an application-defined collation.

```sql
SELECT 'abc' = 'ABC' AS eq, 'abc' = 'ABC' COLLATE NOCASE AS nocase, 'abc' LIKE 'ABC' AS like_ci,
       'é' LIKE 'É' AS like_nonascii, unicode('A') AS u, char(65, 66) AS c, hex('A') AS h, quote('It''s') AS q;
```

SQLite 3.55:

```text
╭────┬────────┬─────────┬───────────────┬────┬────┬────┬─────────╮
│ eq │ nocase │ like_ci │ like_nonascii │ u  │ c  │ h  │    q    │
╞════╪════════╪═════════╪═══════════════╪════╪════╪════╪═════════╡
│  0 │      1 │       1 │             0 │ 65 │ AB │ 41 │ 'It''s' │
╰────┴────────┴─────────┴───────────────┴────┴────┴────┴─────────╯
```

---

## 14. Dialect comparison table

The most frequently used functions across engines. "n/a" means no built-in equivalent; the cell then suggests a
workaround where one is short.

| Purpose | PostgreSQL 19 | MySQL 8.4 | MariaDB 11.4 | SQLite 3.55 | SQL Server 2025 | Oracle 23ai |
|---|---|---|---|---|---|---|
| first non-NULL | `coalesce` | `COALESCE`, `IFNULL` | `COALESCE`, `IFNULL`, `NVL` | `coalesce`, `ifnull` | `COALESCE`, `ISNULL` | `COALESCE`, `NVL` |
| inline if | `CASE` | `IF()` | `IF()` | `iif()`, `if()` | `IIF()` | `CASE`, `DECODE` |
| max of values | `greatest` (skips NULL) | `GREATEST` (NULL wins) | `GREATEST` (NULL wins) | `max(a,b)` (NULL wins) | `GREATEST` (skips NULL) | `GREATEST` (NULL wins) |
| NULL-safe equal | `IS NOT DISTINCT FROM` | `<=>` | `<=>` | `IS`, `IS NOT DISTINCT FROM` | `IS NOT DISTINCT FROM` | `DECODE` |
| cast | `CAST`, `::` | `CAST`, `CONVERT` | `CAST`, `CONVERT` | `CAST` | `CAST`, `CONVERT`, `TRY_CAST` | `CAST`, `TO_NUMBER` |
| integer division | `7 / 2` = 3 | `7 DIV 2` | `7 DIV 2` | `7 / 2` = 3 | `7 / 2` = 3 | `TRUNC(7 / 2)` |
| modulo | `%`, `mod` | `%`, `MOD` | `%`, `MOD` | `%` | `%` | `MOD` |
| power | `power`, `^` | `POWER` (`^` is XOR) | `POWER` | `power` | `POWER` | `POWER` |
| truncate number | `trunc(x, n)` | `TRUNCATE(x, n)` | `TRUNCATE(x, n)` | `trunc(x)` | `ROUND(x, n, 1)` | `TRUNC(x, n)` |
| random | `random()`, `random(a,b)` | `RAND()` | `RAND()` | `random()` (int64) | `RAND()`, `NEWID()` | `DBMS_RANDOM.VALUE` |
| number series | `generate_series` | recursive CTE | `seq_1_to_N` | `generate_series` (CLI) | `GENERATE_SERIES` | `CONNECT BY LEVEL` |
| characters | `length`, `char_length` | `CHAR_LENGTH` | `CHAR_LENGTH` | `length` | `LEN` | `LENGTH` |
| bytes | `octet_length` | `LENGTH` | `LENGTH` | `octet_length` | `DATALENGTH` | `LENGTHB` |
| concatenate | `\|\|`, `concat` | `CONCAT` | `CONCAT` | `\|\|`, `concat` | `+`, `CONCAT` | `\|\|`, `CONCAT` |
| join with separator | `concat_ws` | `CONCAT_WS` | `CONCAT_WS` | `concat_ws` | `CONCAT_WS` | n/a |
| substring | `substring`, `substr` | `SUBSTRING`, `SUBSTR`, `MID` | same as MySQL | `substr`, `substring` | `SUBSTRING` | `SUBSTR` |
| find position | `position`, `strpos` | `LOCATE`, `INSTR` | `LOCATE`, `INSTR` | `instr` | `CHARINDEX` | `INSTR` |
| left / right | `left`, `right` | `LEFT`, `RIGHT` | `LEFT`, `RIGHT` | `substr` | `LEFT`, `RIGHT` | `SUBSTR` |
| split field | `split_part` | `SUBSTRING_INDEX` | `SUBSTRING_INDEX` | n/a | `STRING_SPLIT` (rows) | `REGEXP_SUBSTR` |
| pad | `lpad`, `rpad` | `LPAD`, `RPAD` | `LPAD`, `RPAD` | `printf`, `format` | `FORMAT`, `RIGHT(...)` | `LPAD`, `RPAD` |
| trim chars | `trim`, `btrim` | `TRIM` | `TRIM` | `trim(s, chars)` | `TRIM` | `TRIM` |
| replace | `replace` | `REPLACE` | `REPLACE` | `replace` | `REPLACE` | `REPLACE` |
| char map | `translate` | n/a | n/a | n/a | `TRANSLATE` | `TRANSLATE` |
| title case | `initcap` | n/a | n/a | n/a | n/a | `INITCAP` |
| repeat / reverse | `repeat`, `reverse` | `REPEAT`, `REVERSE` | same | n/a | `REPLICATE`, `REVERSE` | `RPAD`, `REVERSE` |
| printf-style | `format` | `FORMAT` (numbers) | `FORMAT` | `format`, `printf` | `FORMATMESSAGE` | n/a |
| case-insensitive match | `ILIKE` | `LIKE` (ci collation) | `LIKE` | `LIKE` (ASCII) | `LIKE` (ci collation) | `UPPER(x) LIKE` |
| regex test | `~`, `regexp_like` | `REGEXP`, `REGEXP_LIKE` | `REGEXP` | `REGEXP` (extension) | `REGEXP_LIKE` (2025) | `REGEXP_LIKE` |
| regex replace | `regexp_replace` | `REGEXP_REPLACE` | `REGEXP_REPLACE` | n/a | `REGEXP_REPLACE` (2025) | `REGEXP_REPLACE` |
| current date | `current_date` | `CURDATE()` | `CURDATE()` | `date('now')` | `GETDATE()` | `SYSDATE` |
| truncate date | `date_trunc` | `DATE_FORMAT` | `DATE_FORMAT` | `date(d, 'start of month')` | `DATETRUNC` | `TRUNC(d, 'MM')` |
| date field | `extract` | `EXTRACT`, `YEAR()` | same | `strftime` | `DATEPART` | `EXTRACT` |
| add interval | `+ interval '1 day'` | `+ INTERVAL 1 DAY` | same | `date(d, '+1 day')` | `DATEADD` | `+ INTERVAL '1' DAY` |
| difference | `-`, `age` | `DATEDIFF`, `TIMESTAMPDIFF` | same | `julianday` diff, `timediff` | `DATEDIFF` | `-`, `MONTHS_BETWEEN` |
| format date | `to_char` | `DATE_FORMAT` | `DATE_FORMAT` | `strftime` | `FORMAT` | `TO_CHAR` |
| parse date | `to_date`, `to_timestamp` | `STR_TO_DATE` | `STR_TO_DATE` | n/a (ISO only) | `CONVERT`, `PARSE` | `TO_DATE` |
| time zone | `AT TIME ZONE` | `CONVERT_TZ` | `CONVERT_TZ` | `'localtime'` | `AT TIME ZONE` | `AT TIME ZONE` |

SQL Server 2025 and Oracle 23ai entries were not run here; check their documentation for version-specific details
(SQL Server's regular-expression functions, for example, are new in 2025).

---

## Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| `CASE x WHEN NULL` | NULL rows never match | `CASE WHEN x IS NULL THEN ...` |
| `col <> 'value'` on a nullable column | rows with NULL silently excluded | `col IS DISTINCT FROM 'value'` (MySQL: `NOT (col <=> 'value')`) |
| `NOT IN (subquery)` containing NULL | query returns no rows | `NOT EXISTS` |
| `OR` mixed with `AND` without parentheses | filter broader than intended | always parenthesise `OR` groups |
| Integer division (`sum(a) / count(*)`, `1/3`) | result truncated to 0 or a whole number | cast one operand: `a::numeric / b`, or `avg()` |
| `^` in MySQL | XOR, not power | `POWER(x, y)` |
| `\|\|` in MySQL | logical OR, result 0 or 1 | `CONCAT()`, or `PIPES_AS_CONCAT` |
| `CONCAT` with a NULL in MySQL | whole result NULL | `CONCAT_WS` or `COALESCE` each part |
| `\|\|` with a NULL operand | whole result NULL | `concat()` / `concat_ws()` or `coalesce` |
| `GREATEST` with NULL ported from PostgreSQL | NULL in MySQL/Oracle/SQLite | `GREATEST(a, COALESCE(b, a))` |
| `LENGTH` in MySQL on UTF-8 text | counts bytes | `CHAR_LENGTH` |
| String column compared with a number in MySQL | wrong matches (`sku = 0` matches everything), full scan | compare with a quoted string; fix the parameter type |
| Empty `sql_mode` in MySQL | bad data truncated/clamped with only warnings | keep `STRICT_TRANS_TABLES` |
| Codes stored in numeric columns or SQLite affinity | leading zeros lost (`007` becomes `7`) | store codes as text; use `STRICT` tables in SQLite |
| Numbers stored as text | `'10' < '9'` sorts wrongly | store numbers in numeric columns, or cast before comparing |
| `float` for money | `0.1 + 0.2 <> 0.3`, banker's rounding | `numeric`/`DECIMAL`; integer cents in SQLite |
| `round()` assumptions | `round(2.5)` is 3 for numeric, 2 for float | know the type; cast to `numeric` before rounding money |
| `log(x)` across engines | base 10 in PostgreSQL, natural log in MySQL/SQL Server | `ln()` and `log10()` |
| Constant `1/0` in an unused `CASE` branch | `division by zero` anyway (plan-time folding) | `NULLIF` the divisor; avoid failing constants |
| Lazy first quantifier in PostgreSQL regex | later groups also lazy (`{Ultra,1}`) | anchor the pattern or avoid mixing greediness |
| `regexp_matches` in the SELECT list | rows without a match disappear | `regexp_match`, `regexp_substr` |
| MySQL regex case | `REGEXP` is case-insensitive with `_ci` collations | `REGEXP_LIKE(s, p, 'c')` or `(?-i)` |
| Backreferences | `\1` (PostgreSQL, MariaDB) vs `$1` (MySQL) | test the replacement in the target engine |
| `extract(year FROM col) = 2026` in `WHERE` | index on `col` not used | half-open range `col >= '2026-01-01' AND col < '2027-01-01'` |
| `BETWEEN '...' AND '... 23:59:59'` | fractional seconds at the end missed | half-open range with `<` next period |
| Date literal with a time compared to a `date` column | time silently dropped, unexpected match | typed literal `timestamp '...'` or compare dates to dates |
| Session time zone ignored | daily reports shift by a day between users | set `timezone` explicitly for reporting sessions |
| `interval '24 hours'` vs `'1 day'` across DST | off by one hour on switch days | `'1 day'` for calendar logic, `'24 hours'` for elapsed time |
| `'+02:00'` / `'UTC+2'` as a zone in PostgreSQL | shifts the wrong way (POSIX sign) | IANA names or `INTERVAL '+02:00'` |
| Month addition chained from previous result | billing date drifts from 31st to 28th | compute from the anchor: `anchor + n * interval '1 month'` |
| SQLite `date(d, '+1 month')` on the 31st | overflows into the next month | add `'floor'` modifier (3.46+) |
| `'05/01/2026'::date` | depends on `DateStyle` (May 1 or Jan 5) | ISO 8601 input or `to_date` with a format |
| MariaDB `STR_TO_DATE` | accepts `2026-02-30` | validate parsed dates |
| `MM` vs `MI` in `to_char`, `%M` vs `%i` in `DATE_FORMAT` | months shown as minutes or names | double-check format codes |
| `YYYY` with `IW` | wrong year on ISO weeks near New Year | `IYYY-IW` (`%x-%v` in MySQL, `%G-%V` in SQLite) |
| Default collation under musl (Alpine) | `en_US.utf8` sorts in byte order | ICU collations (`"und-x-icu"`) or builtin providers |
| Accent-insensitive search | `García` not found by `garcia` | `unaccent`, nondeterministic ICU collation, or `_ai_ci` in MySQL |

---

## Cheat sheet

```sql
-- Operators (PostgreSQL)
a + b  a - b  a * b  a / b (int/int truncates)  a % b  a ^ b (left-assoc)  -a ^ 2 = (-a)^2
a & b  a | b  a # b (xor)  ~a  a << n  a >> n        'a' || 'b'
x BETWEEN SYMMETRIC hi AND lo     x IS [NOT] DISTINCT FROM y     x IS [NOT] TRUE|FALSE|UNKNOWN
-- precedence: :: > unary - > ^ > * / % > + - > other ops (||) > LIKE/IN/BETWEEN > < = > > IS > NOT > AND > OR

-- Conditionals
CASE x WHEN v1 THEN r1 WHEN v2 THEN r2 ELSE r END
CASE WHEN cond1 THEN r1 WHEN cond2 THEN r2 END            -- no ELSE -> NULL
coalesce(a, b, c)   nullif(a, b)   greatest(a, b)   least(a, b)
a / nullif(b, 0)                                         -- safe division
count(*) FILTER (WHERE cond)   sum(CASE WHEN cond THEN x ELSE 0 END)
-- MySQL: IF(c,a,b) IFNULL(a,b) a <=> b      SQLite: iif(c,a,b) ifnull(a,b) a IS b
-- SQL Server: IIF ISNULL                    Oracle: NVL NVL2 DECODE

-- Casts
CAST(x AS integer)   x::numeric(10,2)   date '2026-03-01'   timestamptz '2026-03-01 10:00 Europe/Rome'
pg_typeof(x)   pg_input_is_valid('12x', 'integer')
-- MySQL: CAST(x AS SIGNED|UNSIGNED|DECIMAL(p,s)|CHAR|DATE|DATETIME|DOUBLE)   SQLite: typeof(x)

-- Numbers
round(x, n)  trunc(x, n)  ceil(x)  floor(x)  abs  sign  mod(a, b)  div(a, b)
power(a, b)  sqrt  cbrt  exp  ln  log10  log(b, x)  pi()  width_bucket(x, lo, hi, n)
random()  random(1, 6)  setseed(0.42)  gen_random_uuid()  uuidv7()
generate_series(1, 10, 2)    generate_series(0.0, 1.0, 0.25)

-- Strings
length / char_length / octet_length        lower upper initcap casefold
s || t   concat(a, b)   concat_ws(', ', a, b, c)       -- concat* skip NULLs
substring(s FROM 2 FOR 3)  substr(s, 2, 3)  left(s, n)  right(s, n)  left(s, -1)
position('@' IN s)  strpos(s, '@')  split_part(s, '@', 2)  split_part(s, '.', -1)
trim([LEADING|TRAILING|BOTH] 'x' FROM s)  ltrim  rtrim  btrim(s, 'xy')
lpad(s, 5, '0')  rpad  repeat(s, n)  reverse(s)  replace(s, a, b)  translate(s, 'abc', 'xyz')
overlay(s PLACING t FROM 1 FOR 3)  starts_with(s, p)  normalize(s, NFC)  unaccent(s)
string_to_array(s, ',')  string_to_table(s, ',')  array_to_string(a, ',')
format('%s %I %L', v, ident, lit)  quote_ident  quote_literal  quote_nullable
to_char(1234.5, 'FM9G999D00')
-- MySQL: CHAR_LENGTH  CONCAT (NULL -> NULL)  SUBSTRING_INDEX(s, '@', -1)  LOCATE(sub, s)  FORMAT(n, 2)

-- Patterns
s LIKE 'a%_'   s ILIKE 'a%'   s LIKE '50!%' ESCAPE '!'   s SIMILAR TO '(a|b)[0-9]{3}'
s ~ 're'  s ~* 're'  s !~ 're'
regexp_match(s, '(\d+)')   regexp_matches(s, re, 'g')   regexp_replace(s, re, '\1', 'g')
regexp_substr(s, re, 1, 2)   regexp_count(s, re)   regexp_instr(s, re)   regexp_like(s, re, 'i')
regexp_split_to_array(s, re)   regexp_split_to_table(s, re)   substring(s FROM re)
-- MySQL: REGEXP  REGEXP_LIKE(s, p, 'c')  REGEXP_REPLACE(s, p, '$1')   MariaDB: '\\1'
-- SQLite: GLOB '*x[0-9]?'   REGEXP (CLI/extension)

-- Date/time (PostgreSQL)
current_date  now()  statement_timestamp()  clock_timestamp()  localtimestamp
extract(isodow FROM t)  extract(epoch FROM t)  to_timestamp(epoch)
date_trunc('month', t)  date_trunc('day', t, 'Europe/Rome')  date_bin('15 minutes', t, origin)
d + 7   d2 - d1   t + interval '1 month'   age(d2, d1)   justify_hours(iv)   make_interval(days => n)
make_date(y, m, d)  make_timestamp(...)  make_timestamptz(..., 'Europe/Rome')
to_char(t, 'YYYY-MM-DD HH24:MI')  to_char(t, 'IYYY-"W"IW')  to_date(s, 'DD/MM/YYYY')
t AT TIME ZONE 'Europe/Rome'  (tz -> local wall clock)   ts AT TIME ZONE 'Europe/Rome' (local -> tz)
SET timezone = 'Europe/Rome';
generate_series(date '2026-01-01', date '2026-12-01', interval '1 month')
date_trunc('month', d) + interval '1 month - 1 day'      -- month end
-- filter: t >= '2026-01-01' AND t < '2027-01-01'

-- MySQL / MariaDB dates
CURDATE() NOW() SYSDATE()  YEAR() MONTH() WEEKDAY() WEEK(d, 3)  DATE_FORMAT(d, '%Y-%m-%d %H:%i')
STR_TO_DATE(s, '%d/%m/%Y')  d + INTERVAL 1 MONTH  DATE_ADD/DATE_SUB  DATEDIFF(d2, d1)
TIMESTAMPDIFF(YEAR, d1, d2)  LAST_DAY(d)  UNIX_TIMESTAMP()  FROM_UNIXTIME()  CONVERT_TZ(t, 'UTC', 'Europe/Rome')

-- SQLite dates
date('now')  datetime(t, '+1 day')  date(d, 'start of month', '+1 month', '-1 day')
date(d, '+1 month', 'floor')  date(d, 'weekday 1')  strftime('%Y-%m', t)  strftime('%G-W%V', t)
julianday(b) - julianday(a)  unixepoch(t)  datetime(n, 'unixepoch')  timediff(b, a)  datetime(t, 'localtime')

-- Collation
ORDER BY name COLLATE "und-x-icu"
CREATE COLLATION ci_ai (provider = icu, locale = 'und-u-ks-level1', deterministic = false);
WHERE name = 'ines garcia' COLLATE ci_ai
-- MySQL: COLLATE utf8mb4_0900_as_cs / utf8mb4_bin     SQLite: COLLATE NOCASE
```

---

## Official references

PostgreSQL 19:

- Operator precedence (lexical structure): https://www.postgresql.org/docs/19/sql-syntax-lexical.html#SQL-PRECEDENCE
- Value expressions and evaluation rules: https://www.postgresql.org/docs/19/sql-expressions.html
- Conditional expressions: https://www.postgresql.org/docs/19/functions-conditional.html
- Comparison operators and predicates: https://www.postgresql.org/docs/19/functions-comparison.html
- Type conversion: https://www.postgresql.org/docs/19/typeconv.html
- Mathematical functions: https://www.postgresql.org/docs/19/functions-math.html
- String functions: https://www.postgresql.org/docs/19/functions-string.html
- Pattern matching: https://www.postgresql.org/docs/19/functions-matching.html
- Data type formatting (`to_char`, `to_date`): https://www.postgresql.org/docs/19/functions-formatting.html
- Date/time functions and operators: https://www.postgresql.org/docs/19/functions-datetime.html
- Date/time types and time zones: https://www.postgresql.org/docs/19/datatype-datetime.html
- Set-returning functions (`generate_series`): https://www.postgresql.org/docs/19/functions-srf.html
- Collation support: https://www.postgresql.org/docs/19/collation.html
- `unaccent`: https://www.postgresql.org/docs/19/unaccent.html

MySQL 8.4:

- Operator precedence: https://dev.mysql.com/doc/refman/8.4/en/operator-precedence.html
- Type conversion in expression evaluation: https://dev.mysql.com/doc/refman/8.4/en/type-conversion.html
- Flow control functions: https://dev.mysql.com/doc/refman/8.4/en/flow-control-functions.html
- Numeric functions: https://dev.mysql.com/doc/refman/8.4/en/numeric-functions.html
- String functions: https://dev.mysql.com/doc/refman/8.4/en/string-functions.html
- Regular expressions: https://dev.mysql.com/doc/refman/8.4/en/regexp.html
- Date and time functions: https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html
- Time zone support: https://dev.mysql.com/doc/refman/8.4/en/time-zone-support.html
- Server SQL modes: https://dev.mysql.com/doc/refman/8.4/en/sql-mode.html

MariaDB 11.4:

- Built-in functions: https://mariadb.com/kb/en/built-in-functions/
- String functions: https://mariadb.com/kb/en/string-functions/
- Regular expressions overview: https://mariadb.com/kb/en/regular-expressions-overview/
- Date and time functions: https://mariadb.com/kb/en/date-time-functions/
- Sequence storage engine: https://mariadb.com/kb/en/sequence-storage-engine/

SQLite:

- Core functions: https://www.sqlite.org/lang_corefunc.html
- Date and time functions: https://www.sqlite.org/lang_datefunc.html
- Datatypes and type affinity: https://www.sqlite.org/datatype3.html
- STRICT tables: https://www.sqlite.org/stricttables.html
- Expressions (operators, `LIKE`, `GLOB`, `REGEXP`): https://www.sqlite.org/lang_expr.html
- Math functions: https://www.sqlite.org/lang_mathfunc.html
- `generate_series`: https://www.sqlite.org/series.html
