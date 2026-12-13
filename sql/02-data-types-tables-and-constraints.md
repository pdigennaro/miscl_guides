# Data Types, Tables and Constraints

This guide is about the *shape* of data: which column types exist, how they behave at their edges (overflow, rounding, padding, time zones, collations), how to create, alter, inspect and drop tables, and how constraints let the database itself reject bad data. It compares PostgreSQL with MySQL, MariaDB and SQLite throughout, because this is the area where the dialects differ the most and where the differences cause real bugs: a value that PostgreSQL rejects may be silently truncated by MySQL in a permissive mode, and stored unchanged as text by SQLite in a non-STRICT table.

It assumes you know basic `SELECT` from [Fundamentals and SELECT](01-fundamentals-and-select.md). Neighbouring topics live elsewhere: `INSERT`/`UPDATE`/`DELETE`/`MERGE` and upserts in [Modifying data](07-modifying-data.md); JSON, arrays, ranges, full text and other special types in [JSON, arrays, full text and special types](08-json-arrays-full-text-and-special-types.md); normalisation and key design in [Database design and modeling](09-database-design-and-modeling.md); indexes and partitioning in [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md); locks taken by DDL in more detail in [Transactions, concurrency and locking](11-transactions-concurrency-and-locking.md); views, triggers and functions in [Views, functions, procedures and triggers](12-views-functions-procedures-and-triggers.md). The sample schema is described in [The sample database](00-sample-database.md).

> **Every example was run.** PostgreSQL 19.0, MySQL 8.4.13, MariaDB 11.4.14 and SQLite 3.55.0 were used; every output below was copied from a real run against the `shop` sample database (plus tables created in this guide). psql shows NULL as `(null)`; SQLite's box output shows NULL as an empty cell. MySQL and MariaDB run with their default `sql_mode` (strict mode on) unless a section says otherwise. The SQLite examples run with `PRAGMA foreign_keys = ON`. Snippets labelled SQL Server 2025 or Oracle 23ai were not run. Outputs that depend on the clock (`now()`, generated UUIDs) will differ on your machine.

## Table of Contents

1. [How the four engines think about types](#1-how-the-four-engines-think-about-types)
2. [Integers](#2-integers)
3. [Exact decimals, floating point and money](#3-exact-decimals-floating-point-and-money)
4. [Character strings](#4-character-strings)
5. [Character sets and collations](#5-character-sets-and-collations)
6. [Boolean](#6-boolean)
7. [Dates, times, time zones and intervals](#7-dates-times-time-zones-and-intervals)
8. [UUIDs](#8-uuids)
9. [Binary data](#9-binary-data)
10. [Enumerated types](#10-enumerated-types)
11. [Domains and composite types](#11-domains-and-composite-types)
12. [SQLite: type affinity and STRICT tables](#12-sqlite-type-affinity-and-strict-tables)
13. [CREATE TABLE in depth](#13-create-table-in-depth)
14. [Schemas and search_path](#14-schemas-and-search_path)
15. [Temporary, unlogged and derived tables](#15-temporary-unlogged-and-derived-tables)
16. [Surrogate keys: identity, serial, sequences, AUTO_INCREMENT, rowid](#16-surrogate-keys-identity-serial-sequences-auto_increment-rowid)
17. [Defaults and generated columns](#17-defaults-and-generated-columns)
18. [Constraints in depth](#18-constraints-in-depth)
19. [ALTER TABLE and what it costs](#19-alter-table-and-what-it-costs)
20. [DROP, TRUNCATE and COMMENT ON](#20-drop-truncate-and-comment-on)
21. [Inspecting the catalog](#21-inspecting-the-catalog)
22. [Common pitfalls](#common-pitfalls)
23. [Cheat sheet](#cheat-sheet)
24. [Official references](#official-references)

## 1. How the four engines think about types

Every column has a declared type, but what the declaration *means* differs:

| Engine | Model | What happens with a value that does not fit |
|---|---|---|
| PostgreSQL | Strict, static typing. Every expression has one type, resolved at parse time. Implicit casts are few; string literals are "unknown" until context gives them a type. | Error. Nothing is ever silently truncated or clamped (one documented exception: an explicit cast to `varchar(n)` truncates). |
| MySQL 8.4 | Static types, but conversion rules depend on `sql_mode`. With `STRICT_TRANS_TABLES` (the default) bad values raise errors; without it they are clamped/truncated with a warning. | Error in strict mode; warning + adjusted value otherwise. |
| MariaDB 11.4 | Same model as MySQL; also strict by default. Has a few extra types (`UUID`, `INET4`, `INET6`). | Same as MySQL. |
| SQLite 3.55 | Dynamic typing: the *value* has a type (NULL, INTEGER, REAL, TEXT, BLOB), the column only has an *affinity* that tries to convert. `STRICT` tables (3.37+) enforce declared types. | Ordinary table: stores the value anyway. STRICT table: error. |

A quick way to see the type PostgreSQL assigns to an expression is `pg_typeof()`:

```sql
SELECT pg_typeof(1)            AS a,
       pg_typeof(10000000000)  AS b,
       pg_typeof(1.5)          AS c,
       pg_typeof(1.5e0)        AS d,
       pg_typeof('x')          AS e,
       pg_typeof(now())        AS f;
```

```text
    a    |   b    |    c    |    d    |    e    |            f             
---------+--------+---------+---------+---------+--------------------------
 integer | bigint | numeric | numeric | unknown | timestamp with time zone
(1 row)
```

Note that `1.5` and even `1.5e0` are `numeric` (exact), not floating point: in PostgreSQL every literal with a decimal point or exponent starts out as `numeric`, and you get `double precision` only by casting (`1.5::float8`) or from a float column. `'x'` is `unknown` until something forces a type on it. The SQLite equivalent is `typeof()`, which reports the storage class of a *value*:

SQLite 3.55:

```sql
SELECT typeof(1), typeof(10000000000), typeof(1.5), typeof('x'), typeof(x'00'), typeof(NULL);
```

```text
╭───────────┬─────────────────────┬─────────────┬─────────────┬───────────────┬──────────────╮
│ typeof(1) │ typeof(10000000000) │ typeof(1.5) │ typeof('x') │ typeof(x'00') │ typeof(NULL) │
╞═══════════╪═════════════════════╪═════════════╪═════════════╪═══════════════╪══════════════╡
│ integer   │ integer             │ real        │ text        │ blob          │ null         │
╰───────────┴─────────────────────┴─────────────┴─────────────┴───────────────┴──────────────╯
```

### Casting

Standard SQL casts with `CAST(expr AS type)`. PostgreSQL also has the `expr::type` shorthand and the `type 'literal'` form for literals. MySQL's `CAST` accepts only a limited set of target names (`SIGNED`, `UNSIGNED`, `DECIMAL`, `CHAR`, `DATE`, `DATETIME`, `TIME`, `BINARY`, `JSON`, `DOUBLE`, `FLOAT`, `YEAR`), not every column type.

```sql
SELECT CAST('42' AS integer) AS a, '42'::int + 1 AS b, date '2026-12-13' AS c, '3.7'::numeric::int AS d;
```

```text
 a  | b  |     c      | d 
----+----+------------+---
 42 | 43 | 2026-12-13 | 4
(1 row)
```

Casting `3.7` to integer *rounds* in PostgreSQL (to 4). MySQL also rounds; SQLite truncates toward zero:

MySQL 8.4:

```sql
SELECT CAST('42' AS SIGNED) AS a, CAST(3.7 AS SIGNED) AS b, CAST(-3.7 AS SIGNED) AS c, CAST('12abc' AS SIGNED) AS d;
SHOW WARNINGS;
```

```text
+----+---+----+----+
| a  | b | c  | d  |
+----+---+----+----+
| 42 | 4 | -4 | 12 |
+----+---+----+----+
+---------+------+--------------------------------------------+
| Level   | Code | Message                                    |
+---------+------+--------------------------------------------+
| Warning | 1292 | Truncated incorrect INTEGER value: '12abc' |
+---------+------+--------------------------------------------+
```

SQLite 3.55:

```sql
SELECT CAST('42' AS INTEGER) AS a, CAST(3.7 AS INTEGER) AS b, CAST(-3.7 AS INTEGER) AS c, CAST('12abc' AS INTEGER) AS d;
```

```text
╭────┬───┬────┬────╮
│ a  │ b │ c  │ d  │
╞════╪═══╪════╪════╡
│ 42 │ 3 │ -3 │ 12 │
╰────┴───┴────┴────╯
```

PostgreSQL refuses the garbage string outright:

```sql
SELECT CAST('12abc' AS integer);
```

```text
ERROR:  invalid input syntax for type integer: "12abc"
LINE 1: SELECT CAST('12abc' AS integer);
                    ^
```

That difference (error vs "best effort" conversion) is the theme of this whole guide.

## 2. Integers

| Type | Bytes | Range | PostgreSQL | MySQL / MariaDB | SQLite |
|---|---|---|---|---|---|
| `smallint` | 2 | -32,768 .. 32,767 | `smallint` / `int2` | `SMALLINT` | INTEGER affinity |
| `integer` | 4 | -2,147,483,648 .. 2,147,483,647 | `integer` / `int` / `int4` | `INT` / `INTEGER` | INTEGER affinity |
| `bigint` | 8 | -9.2e18 .. 9.2e18 | `bigint` / `int8` | `BIGINT` | INTEGER (all integers are stored in 1-8 bytes as needed) |
| `tinyint` | 1 | -128 .. 127 (0..255 unsigned) | none | `TINYINT` | - |
| `mediumint` | 3 | -8,388,608 .. 8,388,607 | none | `MEDIUMINT` | - |
| unsigned | - | doubles the positive range | none (use a CHECK) | `INT UNSIGNED` etc. | - |

Guidance: use `integer` by default, `bigint` for identifiers of tables that can grow large (an `integer` key overflows after 2.1 billion inserts, including rolled-back ones that consumed sequence values) and for counters of things like bytes or events, `smallint` only when you have many rows and a hard small domain. Saving two bytes per row rarely matters next to the 23-byte PostgreSQL row header and alignment padding.

### Overflow behaviour

PostgreSQL raises an error both in arithmetic and on storage:

```sql
SELECT 2147483647 + 1;                 -- both literals are integer
SELECT 2147483647::bigint + 1;         -- widen first
SELECT 32767::smallint + 1::smallint;
CREATE TABLE int_demo (s smallint, i integer, b bigint);
INSERT INTO int_demo (s) VALUES (40000);
```

```text
ERROR:  integer out of range
  ?column?  
------------
 2147483648
(1 row)

ERROR:  smallint out of range
CREATE TABLE
ERROR:  smallint out of range
```

MySQL in strict mode refuses the out-of-range value; arithmetic on `BIGINT` overflows with error 1690, but arithmetic on `INT` values is done in 64 bits, so `2147483647 + 1` is fine:

MySQL 8.4:

```sql
CREATE TABLE int_demo (s SMALLINT, i INT, b BIGINT, u INT UNSIGNED);
INSERT INTO int_demo (s) VALUES (40000);
SELECT 2147483647 + 1 AS int_plus_one;
SELECT 9223372036854775807 + 1 AS bigint_plus_one;
INSERT INTO int_demo (u) VALUES (-1);
SELECT CAST(0 AS UNSIGNED) - 1;
```

```text
ERROR 1264 (22003) at line 2: Out of range value for column 's' at row 1
+--------------+
| int_plus_one |
+--------------+
|   2147483648 |
+--------------+
ERROR 1690 (22003) at line 4: BIGINT value is out of range in '(9223372036854775807 + 1)'
ERROR 1264 (22003) at line 5: Out of range value for column 'u' at row 1
ERROR 1690 (22003) at line 6: BIGINT UNSIGNED value is out of range in '(cast(0 as unsigned) - 1)'
```

The last statement is the classic `UNSIGNED` trap: subtracting from an unsigned value that would go negative is an error unless the `NO_UNSIGNED_SUBTRACTION` SQL mode is enabled (which makes the result signed). Computing differences such as `stock - reserved` on unsigned columns fails when the result would be negative. MySQL 8.0.17+ also deprecates `UNSIGNED` on `DECIMAL`/`FLOAT`/`DOUBLE` and the display width in `INT(11)`; `INT(11)` never limited the value range anyway.

Turn strict mode off for the session and the same insert is *clamped* to the nearest limit with only a warning. This is why you should never run MySQL without strict mode:

```sql
SET SESSION sql_mode = '';
INSERT INTO int_demo (s, u) VALUES (40000, -1);
SHOW WARNINGS;
SELECT s, u FROM int_demo;
```

```text
+---------+------+--------------------------------------------+
| Level   | Code | Message                                    |
+---------+------+--------------------------------------------+
| Warning | 1264 | Out of range value for column 's' at row 1 |
| Warning | 1264 | Out of range value for column 'u' at row 1 |
+---------+------+--------------------------------------------+
+-------+------+
| s     | u    |
+-------+------+
| 32767 |    0 |
+-------+------+
```

SQLite stores any 64-bit integer in any integer column of an ordinary table (the declared size is ignored) and, on 64-bit overflow, switches to floating point:

SQLite 3.55:

```sql
CREATE TABLE int_demo (s SMALLINT);
INSERT INTO int_demo VALUES (40000), (9223372036854775807);
SELECT s, typeof(s) FROM int_demo;
SELECT 9223372036854775807 + 1 AS r, typeof(9223372036854775807 + 1) AS t;
```

```text
╭─────────────────────┬───────────╮
│          s          │ typeof(s) │
╞═════════════════════╪═══════════╡
│               40000 │ integer   │
│ 9223372036854775807 │ integer   │
╰─────────────────────┴───────────╯
╭────────────────────────┬──────╮
│           r            │  t   │
╞════════════════════════╪══════╡
│ 9.2233720368547758e+18 │ real │
╰────────────────────────┴──────╯
```

### Integer division

Dividing two integers gives an integer (truncated toward zero) in PostgreSQL, SQLite and SQL Server, but a decimal in MySQL/MariaDB, which have a separate `DIV` operator for integer division:

```sql
SELECT 7 / 2 AS int_div, -7 / 2 AS neg, 7 / 2.0 AS exact, 7 % 3 AS modulo, div(7, 2) AS div_fn;
```

```text
 int_div | neg |       exact        | modulo | div_fn 
---------+-----+--------------------+--------+--------
       3 |  -3 | 3.5000000000000000 |      1 |      3
(1 row)
```

MySQL 8.4:

```sql
SELECT 7 / 2 AS slash, 7 DIV 2 AS int_div, -7 DIV 2 AS neg, 7 % 3 AS modulo;
```

```text
+--------+---------+------+--------+
| slash  | int_div | neg  | modulo |
+--------+---------+------+--------+
| 3.5000 |       3 |   -3 |      1 |
+--------+---------+------+--------+
```

In the shop data this bites when computing an average quantity as `sum(quantity) / count(*)`: PostgreSQL truncates, MySQL does not. Cast one operand to `numeric` to be portable. More on arithmetic in [Expressions and built-in functions](05-expressions-and-built-in-functions.md).

## 3. Exact decimals, floating point and money

### numeric / decimal

`numeric(p, s)` (synonym `decimal(p, s)`) stores exact decimal numbers: `p` is the total number of significant digits (precision), `s` the number of digits after the decimal point (scale). `numeric(10,2)` holds values up to 99,999,999.99. The shop schema uses `numeric(10,2)` for `products.price` and `order_items.unit_price`.

What happens when a value has more digits than the column allows:

```sql
CREATE TABLE dec_demo (amount numeric(5,2));
INSERT INTO dec_demo VALUES (123.454), (123.455), (-123.455);   -- extra scale: rounded
INSERT INTO dec_demo VALUES (1234.5);                            -- too many integer digits
SELECT amount FROM dec_demo;
```

```text
CREATE TABLE
INSERT 0 3
ERROR:  numeric field overflow
DETAIL:  A field with precision 5, scale 2 must round to an absolute value less than 10^3.
 amount  
---------
  123.45
  123.46
 -123.46
(3 rows)
```

Extra fractional digits are rounded (half away from zero for `numeric`), but too many integer digits are an error: PostgreSQL never changes the magnitude of a value to make it fit. MySQL does the same in strict mode, but reports the rounding as a note:

MySQL 8.4:

```sql
CREATE TABLE dec_demo (amount DECIMAL(5,2));
INSERT INTO dec_demo VALUES (123.455);
SHOW WARNINGS;
INSERT INTO dec_demo VALUES (1234.5);
SELECT amount FROM dec_demo;
```

```text
+-------+------+---------------------------------------------+
| Level | Code | Message                                     |
+-------+------+---------------------------------------------+
| Note  | 1265 | Data truncated for column 'amount' at row 1 |
+-------+------+---------------------------------------------+
ERROR 1264 (22003) at line 4: Out of range value for column 'amount' at row 1
+--------+
| amount |
+--------+
| 123.46 |
+--------+
```

Details worth knowing:

- An unconstrained `numeric` (no precision) in PostgreSQL stores any value up to 131,072 digits before the point and 16,383 after, keeping the scale you give it. In MySQL, `DECIMAL` without arguments means `DECIMAL(10,0)`, which silently rounds away all decimals: always write the precision and scale in MySQL.
- MySQL's maximum is `DECIMAL(65,30)`. PostgreSQL's `numeric(p,s)` allows `p` up to 1000, and since version 15 a negative scale (`numeric(5,-3)` rounds to thousands) or a scale larger than the precision.
- PostgreSQL `numeric` also accepts `'NaN'`, `'Infinity'` and `'-Infinity'`; MySQL `DECIMAL` does not.
- Trailing zeros are kept in PostgreSQL: `1.50::numeric` displays as `1.50`. Two numerics that differ only in trailing zeros are still equal (`1.5 = 1.50`).
- `numeric` arithmetic is done in software and is slower than integer or float arithmetic, which matters only in heavy analytic workloads.

```sql
SELECT 1.50::numeric AS kept, 1.5 = 1.50 AS equal, 12345.678::numeric(5,-2) AS neg_scale,
       'NaN'::numeric AS nan, 'Infinity'::numeric + 1 AS inf;
```

```text
 kept | equal | neg_scale | nan |   inf    
------+-------+-----------+-----+----------
 1.50 | t     |     12300 | NaN | Infinity
(1 row)
```

SQLite has no decimal storage at all: a column declared `DECIMAL(10,2)` gets NUMERIC affinity and stores values as INTEGER or REAL (binary floating point). The shop SQLite schema therefore uses `REAL` for prices. If you need exact money in SQLite, store integer cents, or use the `decimal` extension functions (`decimal_add`, `decimal_sum`, ...) that ship with the sqlite3 shell, which operate on text.

### Floating point: real, double precision, float

`real` (`float4`, 4 bytes, about 6 significant decimal digits) and `double precision` (`float8`, 8 bytes, about 15 digits) are IEEE 754 binary floating point. Most decimal fractions cannot be represented exactly in binary, so arithmetic produces tiny errors:

```sql
SELECT 0.1::float8 + 0.2::float8           AS float_sum,
       0.1::float8 + 0.2::float8 = 0.3     AS float_eq,
       0.1 + 0.2 = 0.3                     AS numeric_eq,
       1.1::float4::float8                 AS float4_widened;
```

```text
      float_sum      | float_eq | numeric_eq |  float4_widened   
---------------------+----------+------------+-------------------
 0.30000000000000004 | f        | t          | 1.100000023841858
(1 row)
```

The last column shows why `real` is rarely a good idea: the 4-byte approximation of 1.1 is visible as soon as it is widened. Errors also accumulate in aggregates. Summing 0.1 one million times:

```sql
SELECT sum(0.1::float8) AS float_sum, sum(0.1::numeric) AS numeric_sum
FROM generate_series(1, 1000000);
```

```text
     float_sum      | numeric_sum 
--------------------+-------------
 100000.00000133288 |    100000.0
(1 row)
```

MySQL `FLOAT` is single precision, and comparing a `FLOAT` column to a literal is a well-known surprise, because the literal is compared as a double:

MySQL 8.4:

```sql
CREATE TABLE float_demo (f FLOAT, d DOUBLE, n DECIMAL(10,2));
INSERT INTO float_demo VALUES (0.1, 0.1, 0.1);
SELECT f = 0.1 AS f_eq, d = 0.1 AS d_eq, n = 0.1 AS n_eq, f + 0 AS f_widened FROM float_demo;
```

```text
+------+------+------+---------------------+
| f_eq | d_eq | n_eq | f_widened           |
+------+------+------+---------------------+
|    0 |    1 |    1 | 0.10000000149011612 |
+------+------+------+---------------------+
```

The row is "invisible" to `WHERE f = 0.1`. PostgreSQL behaves the same for `real` columns compared with a `double precision` value. Rules of thumb:

- Use `numeric`/`DECIMAL` for anything a human counts: money, quantities with fixed decimals, percentages you will add up.
- Use `double precision` for measurements and scientific values where relative error is acceptable and speed or range (up to about 1e308) matters.
- Never compare floats with `=`; compare with a tolerance (`abs(a - b) < 1e-9`) or round first.
- PostgreSQL floats support `'NaN'`, `'Infinity'`, `'-Infinity'`; unlike IEEE, PostgreSQL treats `NaN` as equal to itself and greater than every other value so that it can be sorted and indexed.

`float(p)` in the standard means "at least p binary digits": PostgreSQL maps `float(1)`..`float(24)` to `real` and `float(25)`..`float(53)` to `double precision`; plain `float` is `double precision`. In MySQL, plain `FLOAT` is single precision, so the same DDL gives different precision on the two engines.

### Rounding functions and the half-way case

```sql
SELECT round(2.5) AS num_2_5, round(3.5) AS num_3_5, round(-2.5) AS num_neg,
       round(2.5::float8) AS flt_2_5, round(3.5::float8) AS flt_3_5,
       round(1.005, 2) AS r2, trunc(1.999, 2) AS t2, ceil(1.01) AS c, floor(-1.01) AS f;
```

```text
 num_2_5 | num_3_5 | num_neg | flt_2_5 | flt_3_5 |  r2  |  t2  | c | f  
---------+---------+---------+---------+---------+------+------+---+----
       3 |       4 |      -3 |       2 |       4 | 1.01 | 1.99 | 2 | -2
(1 row)
```

`round()` on `numeric` rounds half away from zero; on `double precision` it uses the platform's rounding, which is round-half-to-even ("banker's rounding"), so 2.5 becomes 2. Be explicit about which type you are rounding. MySQL rounds exact values half away from zero and approximate values with the C library (half to even):

MySQL 8.4:

```sql
SELECT ROUND(2.5) AS exact_2_5, ROUND(2.5e0) AS approx_2_5, ROUND(3.5e0) AS approx_3_5, TRUNCATE(1.999, 2) AS t2;
```

```text
+-----------+------------+------------+------+
| exact_2_5 | approx_2_5 | approx_3_5 | t2   |
+-----------+------------+------------+------+
|         3 |          2 |          4 | 1.99 |
+-----------+------------+------------+------+
```

### Money: the type and the pitfalls

PostgreSQL has a `money` type: a 64-bit integer number of the smallest currency unit, formatted according to `lc_monetary`. It looks convenient but is a poor choice:

```sql
SHOW lc_monetary;
SELECT 1234.5::money AS m, '10.00'::money / 3 AS divided, ('10.00'::money / 3) * 3 AS back,
       '10.00'::money::numeric AS as_numeric;
```

```text
 lc_monetary 
-------------
 en_US.utf8
(1 row)

     m     | divided | back  | as_numeric 
-----------+---------+-------+------------
 $1,234.50 |   $3.33 | $9.99 |      10.00
(1 row)
```

Problems with it:

- Input and output formatting follow `lc_monetary`. On a glibc build with `lc_monetary = 'de_DE.UTF-8'` the same value is printed and parsed with German conventions (euro sign, comma as decimal separator), so a dump restored on a server with a different locale can misread the data. (The server used here is an Alpine/musl build, which has no monetary locale data, so every setting prints `$`.)
- The type does not know *which* currency it holds, and the number of decimals is fixed per locale (wrong for currencies with 0 or 3 minor units).
- Division truncates, as `back` shows: a cent disappeared.

MySQL, MariaDB and SQLite have no money type; SQL Server's `MONEY` has similar issues (4 fixed decimals, rounding in intermediate results).

The robust design is: an exact `numeric(p,s)` (or an integer count of minor units, such as cents) plus a separate currency column, for example `amount numeric(12,2), currency char(3) CHECK (currency ~ '^[A-Z]{3}$')`. Even with exact types, splitting an amount needs care, because rounding each share independently loses or invents cents:

```sql
-- split 100.00 into 3 shares
SELECT round(100.00 / 3, 2)     AS share,
       round(100.00 / 3, 2) * 3 AS total_of_shares;
```

```text
 share | total_of_shares 
-------+-----------------
 33.33 |           99.99
(1 row)
```

The usual fix is to compute n-1 shares by rounding and give the remainder to the last one (or distribute the leftover cents one by one):

```sql
SELECT i AS share_no,
       CASE WHEN i < 3 THEN round(100.00 / 3, 2)
            ELSE 100.00 - 2 * round(100.00 / 3, 2) END AS share
FROM generate_series(1, 3) AS i;
```

```text
 share_no | share 
----------+-------
        1 | 33.33
        2 | 33.33
        3 | 33.34
(3 rows)
```

Applied to the shop: an order total is `sum(quantity * unit_price)`, which is exact with `numeric`. Applying a 7.5% discount per line and then summing can differ by a cent from discounting the total; decide which one is the business rule, and store the result rather than recomputing it later with different rounding.

```sql
SELECT order_id,
       sum(quantity * unit_price)                       AS total,
       round(sum(quantity * unit_price) * 0.925, 2)     AS discount_on_total,
       sum(round(quantity * unit_price * 0.925, 2))     AS discount_per_line
FROM order_items
WHERE order_id IN (2, 5, 7)
GROUP BY order_id ORDER BY order_id;
```

```text
 order_id |  total  | discount_on_total | discount_per_line 
----------+---------+-------------------+-------------------
        2 |  134.97 |            124.85 |            124.85
        5 |  292.50 |            270.56 |            270.57
        7 | 1547.80 |           1431.72 |           1431.73
(3 rows)
```

## 4. Character strings

| Type | PostgreSQL | MySQL / MariaDB | SQLite |
|---|---|---|---|
| `char(n)` / `character(n)` | Fixed length, blank-padded to n characters | Fixed length; trailing spaces stripped on retrieval | TEXT affinity, length ignored |
| `varchar(n)` / `character varying(n)` | Up to n characters; error if longer | Up to n characters; max row size 65,535 bytes shared by all columns | TEXT affinity, length ignored |
| `varchar` without n | Unlimited (same as `text`) | Not allowed | TEXT |
| `text` | Unlimited (up to 1 GB), same storage and speed as `varchar` | `TINYTEXT` (255 B), `TEXT` (64 KB), `MEDIUMTEXT` (16 MB), `LONGTEXT` (4 GB), stored off-row, limits on defaults and indexing | TEXT |
| National (`nchar`, `nvarchar`) | Accepted, same as `char`/`varchar` | Accepted, means utf8mb3 | - |

In PostgreSQL `text`, `varchar` and `varchar(n)` have identical storage and performance; the only difference is the length check. The idiomatic choice is `text`, adding a `CHECK (char_length(col) <= n)` when there is a real business limit, because a CHECK can later be changed without touching the type (and is the same constraint mechanism as every other rule). In MySQL, `VARCHAR(n)` is the normal choice for anything indexed or short, and `TEXT` for long bodies.

### Length limits are in characters, storage is in bytes

`n` counts characters in all four engines (MySQL counts characters for character columns, bytes for `BINARY`/`VARBINARY`). A non-ASCII character takes several bytes in UTF-8:

```sql
SELECT name, length(name) AS chars, char_length(name) AS chars2, octet_length(name) AS bytes
FROM customers WHERE name IN ('Frank Müller', 'Ines García', 'Alice Martin');
SELECT length('😀') AS chars, octet_length('😀') AS bytes;
```

```text
     name     | chars | chars2 | bytes 
--------------+-------+--------+-------
 Alice Martin |    12 |     12 |    12
 Frank Müller |    12 |     12 |    13
 Ines García  |    11 |     11 |    12
(3 rows)

 chars | bytes 
-------+-------
     1 |     4
(1 row)
```

Exceeding the limit:

```sql
CREATE TABLE str_demo (code varchar(5), fixed char(5));
INSERT INTO str_demo (code) VALUES ('ABCDEF');
INSERT INTO str_demo (code) VALUES ('ABC     ');            -- only spaces beyond the limit
SELECT code, length(code), 'ABCDEF'::varchar(5) AS explicit_cast FROM str_demo;
```

```text
CREATE TABLE
ERROR:  value too long for type character varying(5)
INSERT 0 1
 code  | length | explicit_cast 
-------+--------+---------------
 ABC   |      5 | ABCDE
(1 row)
```

Two SQL-standard exceptions show up here: excess characters that are all spaces are silently truncated, and an *explicit* cast to `varchar(n)` truncates instead of failing. Everything else is an error.

MySQL in strict mode errors, and without strict mode truncates with a warning:

MySQL 8.4:

```sql
CREATE TABLE str_demo (code VARCHAR(5), fixed CHAR(5));
INSERT INTO str_demo (code) VALUES ('ABCDEF');
SET SESSION sql_mode = '';
INSERT INTO str_demo (code) VALUES ('ABCDEF');
SHOW WARNINGS;
SELECT code FROM str_demo;
```

```text
ERROR 1406 (22001) at line 2: Data too long for column 'code' at row 1
+---------+------+-------------------------------------------+
| Level   | Code | Message                                   |
+---------+------+-------------------------------------------+
| Warning | 1265 | Data truncated for column 'code' at row 1 |
+---------+------+-------------------------------------------+
+-------+
| code  |
+-------+
| ABCDE |
+-------+
```

SQLite does not check lengths at all, even in STRICT tables (where the declared type must be `TEXT` anyway):

SQLite 3.55:

```sql
CREATE TABLE str_demo (code VARCHAR(5));
INSERT INTO str_demo VALUES ('ABCDEFGHIJ');
SELECT code, length(code) FROM str_demo;
```

```text
╭────────────┬──────────────╮
│    code    │ length(code) │
╞════════════╪══════════════╡
│ ABCDEFGHIJ │           10 │
╰────────────┴──────────────╯
```

If you need a length limit in SQLite, write `CHECK (length(code) <= 5)`.

### char(n) semantics

`char(n)` pads with spaces, and treats trailing spaces as insignificant in comparisons. The results are rarely what people expect:

```sql
SELECT 'ab'::char(5) = 'ab   '::char(5)        AS padded_equal,
       length('ab'::char(5))                   AS len,
       octet_length('ab'::char(5))             AS bytes,
       'ab'::char(5) || '|'                    AS concatenated,
       'ab'::varchar(5) = 'ab   '::varchar(5)  AS varchar_equal;
```

```text
 padded_equal | len | bytes | concatenated | varchar_equal 
--------------+-----+-------+--------------+---------------
 t            |   2 |     5 | ab|          | f
(1 row)
```

`length()` ignores the padding and concatenation strips it, yet the padding is stored. `char(n)` is fine for genuinely fixed-width codes (the shop uses `char(2)` for ISO country codes) but gives no benefit over `text` with a CHECK even there. MySQL strips trailing spaces from `CHAR` on retrieval:

MySQL 8.4:

```sql
INSERT INTO str_demo (fixed) VALUES ('ab   ');
SELECT CONCAT('[', fixed, ']') AS fixed, CHAR_LENGTH(fixed) AS len FROM str_demo WHERE fixed IS NOT NULL;
```

```text
+-------+------+
| fixed | len  |
+-------+------+
| [ab]  |    2 |
+-------+------+
```

### Trailing spaces in comparisons: PAD SPACE vs NO PAD

Whether `'a' = 'a '` is true depends on the collation's pad attribute. PostgreSQL `text`/`varchar` never ignore trailing spaces (only `char(n)` does). In MySQL 8.x the default collation `utf8mb4_0900_ai_ci` is `NO PAD`, while older collations such as `utf8mb4_general_ci` and `utf8mb4_bin` are `PAD SPACE`; MariaDB's defaults are `PAD SPACE`:

MySQL 8.4:

```sql
SELECT 'a' = 'a ' AS default_coll,
       'a' = 'a ' COLLATE utf8mb4_general_ci AS general_ci,
       'a' = 'a ' COLLATE utf8mb4_bin AS bin;
SELECT collation_name, pad_attribute FROM information_schema.collations
WHERE collation_name IN ('utf8mb4_0900_ai_ci', 'utf8mb4_general_ci', 'utf8mb4_bin');
```

```text
+--------------+------------+------+
| default_coll | general_ci | bin  |
+--------------+------------+------+
|            0 |          1 |    1 |
+--------------+------------+------+
+--------------------+---------------+
| collation_name     | pad_attribute |
+--------------------+---------------+
| utf8mb4_0900_ai_ci | NO PAD        |
| utf8mb4_bin        | PAD SPACE     |
| utf8mb4_general_ci | PAD SPACE     |
+--------------------+---------------+
```

MariaDB 11.4:

```sql
SELECT 'a' = 'a ' AS default_coll, @@collation_connection;
```

```text
+--------------+------------------------+
| default_coll | @@collation_connection |
+--------------+------------------------+
|            1 | utf8mb4_uca1400_ai_ci  |
+--------------+------------------------+
```

```sql
SELECT 'a'::text = 'a '::text AS text_equal;
```

```text
 text_equal 
------------
 f
(1 row)
```

This matters for unique keys: in a `PAD SPACE` collation `'abc'` and `'abc '` collide in a unique index.

### MySQL row-size and index-length limits

All `VARCHAR` columns of a MySQL row share a 65,535-byte limit, computed with the *maximum* bytes per character (4 for utf8mb4). `TEXT`/`BLOB` columns count only 9-12 bytes because their content is stored separately:

MySQL 8.4:

```sql
CREATE TABLE too_wide (a VARCHAR(10000), b VARCHAR(10000)) CHARACTER SET utf8mb4;
CREATE TABLE ok_wide (a VARCHAR(10000), b TEXT) CHARACTER SET utf8mb4;
```

```text
ERROR 1118 (42000) at line 1: Row size too large. The maximum row size for the used table type, not counting BLOBs, is 65535. This includes storage overhead, check the manual. You have to change some columns to TEXT or BLOBs
```

InnoDB index keys are limited to 3072 bytes (with the default `DYNAMIC` row format), so a unique index on `VARCHAR(1000)` utf8mb4 (4000 bytes) fails, and `TEXT` columns can be indexed only by a prefix (`INDEX (body(100))`). PostgreSQL's btree limit is about 2,700 bytes per *entry* and is checked against actual values, so long `text` values fail only when such a value is inserted; use a hash index or an expression index on `md5(col)` for uniqueness of long text. See [Indexes](10-indexes-query-planning-and-performance.md).

```sql
CREATE TABLE long_key (s VARCHAR(1000) PRIMARY KEY);
```

```text
ERROR 1071 (42000) at line 1: Specified key was too long; max key length is 3072 bytes
```

## 5. Character sets and collations

A **character set** (encoding) defines how characters become bytes; a **collation** defines how strings compare and sort: whether `'a' = 'A'`, whether `'é'` sorts next to `'e'`, and where `'_'` goes. Collation affects `ORDER BY`, `=`, `<`, `LIKE`, `DISTINCT`, `GROUP BY`, unique constraints and which indexes can be used.

### PostgreSQL: encoding, providers, and the COLLATE clause

The encoding is fixed per database (use `UTF8`). Collations come from three *providers*:

| Provider | Example names | Notes |
|---|---|---|
| `libc` | `"C"`, `"POSIX"`, `"en_US.utf8"` | Operating system locales. Sort order can change when the C library is upgraded, which silently corrupts indexes. On musl-based images (Alpine) every libc locale sorts like `C`. |
| `icu` | `"und-x-icu"`, `"en-x-icu"`, `"it-x-icu"`, custom ones with BCP 47 tags | Consistent across platforms, versioned, supports nondeterministic (case/accent-insensitive) collations. |
| `builtin` (PG 17+) | `ucs_basic`, `pg_c_utf8`, `pg_unicode_fast` | Code-point order, fast, stable across OS upgrades; `pg_unicode_fast` adds full Unicode case mapping for `upper`/`lower`. |

`COLLATE` can be attached to a column definition, to an expression, or chosen as the database default (`CREATE DATABASE ... LOCALE_PROVIDER icu ICU_LOCALE 'en'`, or `LOCALE_PROVIDER builtin BUILTIN_LOCALE 'C.UTF-8'`).

```sql
SELECT string_agg(x, ' ' ORDER BY x COLLATE "C")        AS c_order,
       string_agg(x, ' ' ORDER BY x COLLATE "en-x-icu") AS icu_order
FROM (VALUES ('a'), ('B'), ('é'), ('e'), ('Z'), ('_b')) AS v(x);
```

```text
   c_order    |  icu_order   
--------------+--------------
 B Z _b a e é | _b a B e é Z
(1 row)
```

`"C"` sorts by code point (all uppercase before lowercase, `é` after `z`); ICU sorts linguistically. Caveat for this guide's server: it is an Alpine (musl) build, so its database default collation `en_US.utf8` (shown below as `datcollate`) also sorts in plain byte order, exactly like `"C"`; on a glibc-based server the same locale name sorts linguistically. That is why the examples use ICU collations (`"und-x-icu"`, `"en-x-icu"`) whenever dictionary order matters. Choose `"C"` (or `pg_c_utf8`) for identifiers, codes and anything where you want speed and byte order; choose an ICU collation for human-facing sorting.

Which collation a column uses is visible in `\d` and in `information_schema.columns.collation_name`. To find the collations of the current database:

```sql
SELECT datname, datlocprovider, datcollate, datlocale FROM pg_database WHERE datname = current_database();
SELECT collname, collprovider, colllocale, collisdeterministic
FROM pg_collation WHERE collname IN ('C', 'und-x-icu', 'en-x-icu', 'it-x-icu', 'pg_c_utf8', 'pg_unicode_fast');
```

```text
 datname | datlocprovider | datcollate | datlocale 
---------+----------------+------------+-----------
 g02     | c              | en_US.utf8 | (null)
(1 row)

    collname     | collprovider |   colllocale    | collisdeterministic 
-----------------+--------------+-----------------+---------------------
 C               | c            | (null)          | t
 pg_c_utf8       | b            | C.UTF-8         | t
 pg_unicode_fast | b            | PG_UNICODE_FAST | t
 und-x-icu       | i            | und             | t
 en-x-icu        | i            | en              | t
 it-x-icu        | i            | it              | t
(6 rows)
```

### Case- and accent-insensitive comparison in PostgreSQL

The standard collations are *deterministic*: two strings are equal only if their bytes are equal. For case-insensitive matching you have four options:

1. `lower(col) = lower($1)` with an expression index `ON t (lower(col))`. Simple, works everywhere.
2. `ILIKE` for pattern matching (cannot use a plain btree index).
3. The `citext` extension type (case-insensitive text).
4. A **nondeterministic ICU collation**, the modern, standard-conforming way.

```sql
CREATE COLLATION case_insensitive (provider = icu, locale = 'und-u-ks-level2', deterministic = false);
CREATE COLLATION ignore_accents_case (provider = icu, locale = 'und-u-ks-level1', deterministic = false);

SELECT 'Alice' = 'ALICE' COLLATE case_insensitive        AS ci,
       'García' = 'garcia' COLLATE case_insensitive      AS ci_accent,
       'García' = 'GARCIA' COLLATE ignore_accents_case   AS ai_ci,
       'Müller' LIKE 'mu%' COLLATE ignore_accents_case   AS ai_like;
```

```text
CREATE COLLATION
CREATE COLLATION
 ci | ci_accent | ai_ci | ai_like 
----+-----------+-------+---------
 t  | f         | t     | t
(1 row)
```

`ks-level2` compares base letters and accents but not case; `ks-level1` compares base letters only. A unique constraint on a column with such a collation enforces case-insensitive uniqueness, which is exactly what an email column wants:

```sql
CREATE TABLE app_user (
    user_id  integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email    text COLLATE case_insensitive NOT NULL UNIQUE
);
INSERT INTO app_user (email) VALUES ('Alice@Example.com');
INSERT INTO app_user (email) VALUES ('alice@example.COM');
SELECT * FROM app_user WHERE email = 'ALICE@EXAMPLE.COM';
```

```text
CREATE TABLE
INSERT 0 1
ERROR:  duplicate key value violates unique constraint "app_user_email_key"
DETAIL:  Key (email)=(alice@example.COM) already exists.
 user_id |       email       
---------+-------------------
       1 | Alice@Example.com
(1 row)
```

Costs and limits: comparisons are slower than with `"C"`; a btree index on a nondeterministic column cannot serve `LIKE 'prefix%'` searches; pattern matching with nondeterministic collations is supported for `LIKE` (PG 18+) but not for regular expressions. The `und-u-...` tags are BCP 47 locale extensions: `kn-true` (normalised to `kn`, as the NOTICE below shows) gives natural numeric sort ("item2" < "item10"), `kf-upper` sorts uppercase first, and so on.

```sql
CREATE COLLATION numeric_sort (provider = icu, locale = 'und-u-kn-true');
SELECT string_agg(x, ' ' ORDER BY x) AS default_order,
       string_agg(x, ' ' ORDER BY x COLLATE numeric_sort) AS natural_order
FROM (VALUES ('item10'), ('item2'), ('item1')) AS v(x);
```

```text
NOTICE:  using standard form "und-u-kn" for ICU locale "und-u-kn-true"
CREATE COLLATION
   default_order    |   natural_order    
--------------------+--------------------
 item1 item10 item2 | item1 item2 item10
(1 row)
```

**Collation versions.** If the sort rules of a collation change (glibc 2.28 changed many; ICU changes between major versions), btree indexes built with the old rules return wrong results. PostgreSQL records `collversion` and warns when it differs. After an OS or ICU upgrade, run `REINDEX` on affected indexes and then `ALTER COLLATION ... REFRESH VERSION` (or `ALTER DATABASE ... REFRESH COLLATION VERSION`). The `builtin` provider avoids the problem for code-point order.

### MySQL and MariaDB: utf8mb4, not utf8

MySQL's historical `utf8` is really `utf8mb3`: at most 3 bytes per character, which excludes emoji and other characters outside the Basic Multilingual Plane. Always use `utf8mb4` (the default since MySQL 8.0). The connection character set also matters: the client must send `SET NAMES utf8mb4` (or the equivalent driver option), otherwise characters are converted on the way in.

MySQL 8.4:

```sql
CREATE TABLE cs_demo (
    legacy  VARCHAR(20) CHARACTER SET utf8mb3,
    modern  VARCHAR(20) CHARACTER SET utf8mb4
);
INSERT INTO cs_demo (modern) VALUES ('ok 😀');
INSERT INTO cs_demo (legacy) VALUES ('fails 😀');
SHOW WARNINGS;
SELECT modern, CHAR_LENGTH(modern) AS chars, LENGTH(modern) AS bytes FROM cs_demo;
```

```text
ERROR 1366 (HY000) at line 6: Incorrect string value: '\xF0\x9F\x98\x80' for column 'legacy' at row 1
+-------+------+-------------------------------------------------------------------------+
| Level | Code | Message                                                                 |
+-------+------+-------------------------------------------------------------------------+
| Error | 1366 | Incorrect string value: '\xF0\x9F\x98\x80' for column 'legacy' at row 1 |
+-------+------+-------------------------------------------------------------------------+
+---------+-------+-------+
| modern  | chars | bytes |
+---------+-------+-------+
| ok 😀     |     4 |     7 |
+---------+-------+-------+
```

Note that MySQL's `LENGTH()` returns *bytes*; `CHAR_LENGTH()` returns characters (PostgreSQL's `length()` returns characters).

MySQL collation names encode their behaviour: `utf8mb4_0900_ai_ci` = Unicode 9.0 UCA rules, **a**ccent-**i**nsensitive, **c**ase-**i**nsensitive. `_as_cs` is accent- and case-sensitive, `_bin` compares code points. The default is case-insensitive, so `WHERE email = 'ALICE@EXAMPLE.COM'` matches `alice@example.com` and a unique key rejects case variants; that is the opposite of PostgreSQL's default.

```sql
SELECT 'Müller' = 'muller'                                  AS ai_ci_default,
       'Müller' = 'muller' COLLATE utf8mb4_0900_as_ci       AS as_ci,
       'Müller' = 'Müller' COLLATE utf8mb4_0900_as_cs       AS as_cs,
       'abc' = 'ABC' COLLATE utf8mb4_bin                    AS bin;
SELECT name FROM customers WHERE name = 'frank muller';
```

```text
+---------------+-------+-------+------+
| ai_ci_default | as_ci | as_cs | bin  |
+---------------+-------+-------+------+
|             1 |     0 |     1 |    0 |
+---------------+-------+-------+------+
+---------------+
| name          |
+---------------+
| Frank Müller  |
+---------------+
```

The last query found `Frank Müller` although case and accent differ. If that is not what you want for a column, declare it with a different collation: `email VARCHAR(255) COLLATE utf8mb4_0900_as_cs`. Mixing columns with different collations in a comparison can fail with "Illegal mix of collations"; fix it with an explicit `COLLATE` on one side.

Character set and collation can be set at server, database, table, column and expression level; each level defaults to the one above:

```sql
CREATE TABLE coll_levels (
    a VARCHAR(10),
    b VARCHAR(10) COLLATE utf8mb4_bin
) DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_as_cs;
SELECT column_name, character_set_name, collation_name
FROM information_schema.columns WHERE table_schema = 'g02' AND table_name = 'coll_levels';
```

```text
+-------------+--------------------+--------------------+
| COLUMN_NAME | CHARACTER_SET_NAME | COLLATION_NAME     |
+-------------+--------------------+--------------------+
| a           | utf8mb4            | utf8mb4_0900_as_cs |
| b           | utf8mb4            | utf8mb4_bin        |
+-------------+--------------------+--------------------+
```

MariaDB 11.4 defaults to `utf8mb4_uca1400_ai_ci` (Unicode 14 rules) and also maps the name `utf8` to `utf8mb3` (controlled by `old_mode`). Older MariaDB releases did not know MySQL's `_0900_` collations, which made MySQL 8 dumps fail to load; current 11.4 releases accept those names as compatibility aliases:

MariaDB 11.4:

```sql
SELECT @@character_set_server, @@collation_server;
SELECT 'Müller' = 'muller' AS ai_ci;
CREATE TABLE t_mysql_coll (a VARCHAR(10) COLLATE utf8mb4_0900_ai_ci);
SHOW CREATE TABLE t_mysql_coll\G
```

```text
+------------------------+-----------------------+
| @@character_set_server | @@collation_server    |
+------------------------+-----------------------+
| utf8mb4                | utf8mb4_uca1400_ai_ci |
+------------------------+-----------------------+
+-------+
| ai_ci |
+-------+
|     1 |
+-------+
*************************** 1. row ***************************
       Table: t_mysql_coll
Create Table: CREATE TABLE `t_mysql_coll` (
  `a` varchar(10) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_uca1400_ai_ci
```

The alias is implemented with MariaDB's own UCA tables, so sorting of rare characters can still differ slightly from MySQL. If you target both engines, test the collation-sensitive queries on each.

### SQLite collations

SQLite has three built-in collations: `BINARY` (default, byte comparison), `NOCASE` (folds only the 26 ASCII letters) and `RTRIM` (ignores trailing spaces). Applications can register more through the C API; the ICU extension is not compiled into the standard shell.

SQLite 3.55:

```sql
SELECT 'abc' = 'ABC' AS binary_eq,
       'abc' = 'ABC' COLLATE NOCASE AS nocase_eq,
       'é' = 'É' COLLATE NOCASE AS nocase_non_ascii,
       'abc' = 'abc  ' COLLATE RTRIM AS rtrim_eq;
CREATE TABLE users_nc (email TEXT COLLATE NOCASE UNIQUE);
INSERT INTO users_nc VALUES ('Alice@Example.com');
INSERT INTO users_nc VALUES ('alice@example.com');
```

```text
╭───────────┬───────────┬──────────────────┬──────────╮
│ binary_eq │ nocase_eq │ nocase_non_ascii │ rtrim_eq │
╞═══════════╪═══════════╪══════════════════╪══════════╡
│         0 │         1 │                0 │        1 │
╰───────────┴───────────┴──────────────────┴──────────╯
Error near line 7: UNIQUE constraint failed: users_nc.email
```

### Collation comparison

| Question | PostgreSQL | MySQL 8.4 | MariaDB 11.4 | SQLite |
|---|---|---|---|---|
| Default case sensitivity | Sensitive | Insensitive (`_ai_ci`) | Insensitive | Sensitive |
| Default accent sensitivity | Sensitive | Insensitive | Insensitive | Sensitive |
| Trailing spaces significant | Yes (except `char(n)`) | Yes (`NO PAD`) | No (`PAD SPACE`) | Yes (except `RTRIM`) |
| Case-insensitive unique key | Nondeterministic ICU collation, `citext`, or unique index on `lower(col)` | Default | Default | `COLLATE NOCASE` (ASCII only) |
| Where set | Database, column, expression | Server, database, table, column, expression | Same as MySQL | Column, expression, index |

## 6. Boolean

PostgreSQL has a real `boolean` type (standard SQL) with three states: `true`, `false` and `NULL` (unknown). Input accepts `true/false`, `'t'/'f'`, `'yes'/'no'`, `'on'/'off'`, `'1'/'0'` (as strings), case-insensitive. Integers are not implicitly booleans:

```sql
SELECT 'yes'::boolean AS a, 'off'::boolean AS b, '1'::boolean AS c;
SELECT count(*) FILTER (WHERE discontinued) AS discontinued,
       count(*) FILTER (WHERE NOT discontinued) AS active
FROM products;
SELECT 1::boolean AS int_cast;
SELECT * FROM products WHERE discontinued = 1;
```

```text
 a | b | c 
---+---+---
 t | f | t
(1 row)

 discontinued | active 
--------------+--------
            1 |     14
(1 row)

 int_cast 
----------
 t
(1 row)

ERROR:  operator does not exist: boolean = integer
LINE 1: SELECT * FROM products WHERE discontinued = 1;
                                                  ^
DETAIL:  No operator of that name accepts the given argument types.
HINT:  You might need to add explicit type casts.
```

MySQL and MariaDB have no boolean storage: `BOOLEAN` is an alias for `TINYINT(1)`, `TRUE` is `1` and `FALSE` is `0`. Any other small integer can be stored, and then `= TRUE` and "is truthy" disagree:

MySQL 8.4:

```sql
CREATE TABLE flag_demo (id INT, flag BOOLEAN);
INSERT INTO flag_demo VALUES (1, TRUE), (2, FALSE), (3, 2), (4, NULL);
SHOW CREATE TABLE flag_demo\G
SELECT id, flag, flag = TRUE AS eq_true, flag IS TRUE AS is_true FROM flag_demo;
```

```text
*************************** 1. row ***************************
       Table: flag_demo
Create Table: CREATE TABLE `flag_demo` (
  `id` int DEFAULT NULL,
  `flag` tinyint(1) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
+------+------+---------+---------+
| id   | flag | eq_true | is_true |
+------+------+---------+---------+
|    1 |    1 |       1 |       1 |
|    2 |    0 |       0 |       0 |
|    3 |    2 |       0 |       1 |
|    4 | NULL |    NULL |       0 |
+------+------+---------+---------+
```

Prefer `WHERE flag` or `WHERE flag IS TRUE` over `WHERE flag = TRUE`, and add `CHECK (flag IN (0, 1))` if the column must be a strict boolean. SQLite also stores booleans as the integers 0 and 1 (the keywords `TRUE`/`FALSE` are aliases since 3.23).

`NULL` in a boolean column is "unknown": `WHERE NOT flag` does not return the NULL rows. The predicates `IS TRUE`, `IS NOT TRUE`, `IS FALSE`, `IS NOT FALSE`, `IS UNKNOWN` never return NULL:

```sql
SELECT v, NOT v AS not_v, v IS NOT TRUE AS is_not_true, v IS UNKNOWN AS is_unknown
FROM (VALUES (true), (false), (NULL::boolean)) AS t(v);
```

```text
   v    | not_v  | is_not_true | is_unknown 
--------+--------+-------------+------------
 t      | f      | f           | f
 f      | t      | t           | f
 (null) | (null) | t           | t
(3 rows)
```

If a flag has no meaningful unknown state, declare it `NOT NULL DEFAULT false` (as the shop does for `products.discontinued`). See [Fundamentals](01-fundamentals-and-select.md) for three-valued logic in general.

## 7. Dates, times, time zones and intervals

### The types

| Concept | Standard / PostgreSQL | MySQL / MariaDB | SQLite | SQL Server |
|---|---|---|---|---|
| Calendar date | `date` | `DATE` | TEXT `'YYYY-MM-DD'` (or REAL/INTEGER) | `date` |
| Time of day | `time [(p)]` | `TIME` (also durations up to 838 h) | TEXT | `time` |
| Date + time, no zone ("wall clock") | `timestamp [(p)] [without time zone]` | `DATETIME[(fsp)]` | TEXT `'YYYY-MM-DD HH:MM:SS'` | `datetime2` |
| Absolute instant | `timestamp [(p)] with time zone` (`timestamptz`) | `TIMESTAMP[(fsp)]` (1970-2038 only) | TEXT in UTC by convention, or INTEGER unix time | `datetimeoffset` |
| Duration | `interval` | none (use `INTERVAL n unit` in expressions only) | none | none |
| Time with zone | `timetz` (exists, do not use) | none | none | none |

Fractional-second precision `p` is 0-6 (microseconds) in all servers; PostgreSQL defaults to 6, MySQL/MariaDB default to **0**, and values with more digits are *rounded*, not truncated.

### timestamp vs timestamptz in PostgreSQL

The names mislead: `timestamptz` does **not** store a time zone. It stores an absolute instant (internally microseconds since 2000-01-01 UTC). On input, a value with an offset is converted to UTC; a value without one is interpreted in the session's `TimeZone`. On output, it is shown in the session's `TimeZone`. `timestamp` (without time zone) stores the literal wall-clock reading and ignores time zones entirely.

```sql
CREATE TABLE tz_demo (label text, ts timestamp, tstz timestamptz);
SET TimeZone = 'Europe/Rome';
INSERT INTO tz_demo VALUES ('entered in Rome', '2026-07-01 12:00', '2026-07-01 12:00');
INSERT INTO tz_demo VALUES ('with offset', '2026-07-01 12:00+00', '2026-07-01 12:00+00');
SELECT label, ts, tstz FROM tz_demo;
SET TimeZone = 'America/New_York';
SELECT label, ts, tstz FROM tz_demo;
```

```text
CREATE TABLE
SET
INSERT 0 1
INSERT 0 1
      label      |         ts          |          tstz          
-----------------+---------------------+------------------------
 entered in Rome | 2026-07-01 12:00:00 | 2026-07-01 12:00:00+02
 with offset     | 2026-07-01 12:00:00 | 2026-07-01 14:00:00+02
(2 rows)

SET
      label      |         ts          |          tstz          
-----------------+---------------------+------------------------
 entered in Rome | 2026-07-01 12:00:00 | 2026-07-01 06:00:00-04
 with offset     | 2026-07-01 12:00:00 | 2026-07-01 08:00:00-04
(2 rows)
```

Look at the second row: the `timestamp` column silently *dropped* the `+00` offset, while `timestamptz` converted it. The `timestamptz` values describe the same instants in both sessions and only the display changes; the `timestamp` values are "12:00 somewhere", and nobody knows where.

Use `timestamptz` for events that happened at an instant (the shop's `orders.ordered_at`, `customers.created_at`). Use `timestamp` (or `date` + `time` + a time zone name column) only for future civil times that must stay at the same wall-clock time even if a government changes the zone rules, for example "the shop opens at 09:00 local time on 2027-05-01".

### AT TIME ZONE

`AT TIME ZONE` converts in both directions, and which direction depends on the input type:

- `timestamptz AT TIME ZONE 'zone'` gives a `timestamp`: the wall-clock time in that zone.
- `timestamp AT TIME ZONE 'zone'` gives a `timestamptz`: interprets the wall clock as being in that zone.

```sql
SET TimeZone = 'UTC';
SELECT order_id,
       ordered_at,
       ordered_at AT TIME ZONE 'Asia/Tokyo'          AS tokyo_wall_clock,
       pg_typeof(ordered_at AT TIME ZONE 'Asia/Tokyo') AS result_type
FROM orders WHERE order_id IN (1, 9);
SELECT timestamp '2026-07-01 09:00' AT TIME ZONE 'Europe/Rome' AS rome_9am_as_instant;
```

```text
SET
 order_id |       ordered_at       |  tokyo_wall_clock   |         result_type         
----------+------------------------+---------------------+-----------------------------
        1 | 2026-01-05 10:12:00+00 | 2026-01-05 19:12:00 | timestamp without time zone
        9 | 2026-05-15 22:10:00+00 | 2026-05-16 07:10:00 | timestamp without time zone
(2 rows)

  rome_9am_as_instant   
------------------------
 2026-07-01 07:00:00+00
(1 row)
```

A common report requirement is "orders per day in the customer's local time". Grouping on `ordered_at::date` uses the *session* time zone, so it changes with the client's setting; convert explicitly:

```sql
SET TimeZone = 'UTC';
SELECT order_id, ordered_at,
       ordered_at::date                                    AS utc_date,
       (ordered_at AT TIME ZONE 'America/Los_Angeles')::date AS la_date,
       (ordered_at AT TIME ZONE 'Asia/Tokyo')::date          AS tokyo_date
FROM orders WHERE order_id IN (9, 18);
```

```text
SET
 order_id |       ordered_at       |  utc_date  |  la_date   | tokyo_date 
----------+------------------------+------------+------------+------------
        9 | 2026-05-15 22:10:00+00 | 2026-05-15 | 2026-05-15 | 2026-05-16
       18 | 2026-11-20 21:30:00+00 | 2026-11-20 | 2026-11-20 | 2026-11-21
(2 rows)
```

Order 9 (customer 7, in Seattle) was placed at 22:10 UTC: still 15 May on the US west coast, already 16 May in Tokyo. The same instant belongs to different calendar days depending on where you stand. Time zone names (`'Europe/Rome'`) follow daylight saving time; fixed offsets do not, and beware that POSIX-style strings invert the sign: `'UTC+2'` means two hours *west* of Greenwich in PostgreSQL.

```sql
SELECT timestamptz '2026-07-01 12:00+00' AT TIME ZONE 'UTC+2'  AS posix_utc_plus_2,
       timestamptz '2026-07-01 12:00+00' AT TIME ZONE '+02:00' AS iso_plus_2_also_posix,
       timestamptz '2026-07-01 12:00+00' AT TIME ZONE INTERVAL '+02:00' AS interval_plus_2;
```

```text
  posix_utc_plus_2   | iso_plus_2_also_posix |   interval_plus_2   
---------------------+-----------------------+---------------------
 2026-07-01 10:00:00 | 2026-07-01 10:00:00   | 2026-07-01 14:00:00
(1 row)
```

Only the `INTERVAL` form means "two hours east" unambiguously. Prefer named zones.

### Daylight saving time and interval arithmetic

`interval` keeps months, days and microseconds separately, because a month is not a fixed number of days and a day is not always 24 hours. Across the 2026 spring-forward change in Rome (29 March, 02:00 becomes 03:00):

```sql
SET TimeZone = 'Europe/Rome';
SELECT timestamptz '2026-03-28 12:00' + interval '1 day'    AS plus_1_day,
       timestamptz '2026-03-28 12:00' + interval '24 hours' AS plus_24_hours;
SELECT timestamptz '2026-03-29 02:30' AS nonexistent_local_time;
```

```text
SET
       plus_1_day       |     plus_24_hours      
------------------------+------------------------
 2026-03-29 12:00:00+02 | 2026-03-29 13:00:00+02
(1 row)

 nonexistent_local_time 
------------------------
 2026-03-29 03:30:00+02
(1 row)
```

Adding `1 day` keeps the wall-clock time; adding `24 hours` keeps the elapsed time. The local time 02:30 on that day does not exist and PostgreSQL silently moves it forward. Month arithmetic clamps to the end of the month, which is not reversible:

```sql
SELECT date '2026-01-31' + interval '1 month'                         AS jan31_plus_month,
       date '2026-01-31' + interval '1 month' - interval '1 month'    AS and_back,
       date '2026-03-01' - date '2026-02-01'                          AS days_between,
       age(timestamp '2026-12-13', timestamp '2025-01-15')            AS age,
       timestamp '2026-12-13 10:00' - timestamp '2026-12-01 08:30'    AS diff;
```

```text
  jan31_plus_month   |      and_back       | days_between |          age           |       diff       
---------------------+---------------------+--------------+------------------------+------------------
 2026-02-28 00:00:00 | 2026-01-28 00:00:00 |           28 | 1 year 10 mons 29 days | 12 days 01:30:00
(1 row)
```

Subtracting two `date`s gives an `integer` number of days; subtracting two timestamps gives an `interval`. `age()` returns a "symbolic" result in years/months/days. Interval input is flexible and output follows `IntervalStyle`:

```sql
SELECT interval '1 year 2 months 3 days 04:05:06' AS i1,
       interval 'P1Y2M3DT4H5M6S'                  AS iso_8601_input,
       interval '90 minutes'                      AS i2,
       justify_hours(interval '50 hours')         AS justified,
       extract(epoch FROM interval '1 day')       AS seconds_in_day;
```

```text
              i1               |        iso_8601_input         |    i2    |    justified    | seconds_in_day 
-------------------------------+-------------------------------+----------+-----------------+----------------
 1 year 2 mons 3 days 04:05:06 | 1 year 2 mons 3 days 04:05:06 | 01:30:00 | 2 days 02:00:00 |   86400.000000
(1 row)
```

### Special values, precision and current time

```sql
SET TimeZone = 'UTC';
SELECT timestamptz 'infinity' > now()          AS inf_is_later,
       date '-infinity' < date '0001-01-01'   AS neg_inf,
       timestamp '2026-12-13 10:00:00.123456789'::timestamp(3) AS rounded_ms,
       date 'epoch' AS epoch, timestamp 'today' AS today_midnight;
```

```text
SET
 inf_is_later | neg_inf |       rounded_ms        |   epoch    |   today_midnight    
--------------+---------+-------------------------+------------+---------------------
 t            | t       | 2026-12-13 10:00:00.123 | 1970-01-01 | 2026-12-13 00:00:00
(1 row)
```

`infinity` is useful as an open end in validity ranges. Constants such as `'today'`, `'now'` are evaluated when the literal is parsed, so never use them as column defaults (the default would freeze at table creation time); use `now()`, `CURRENT_DATE`, `CURRENT_TIMESTAMP`, `LOCALTIMESTAMP`. `now()` and `CURRENT_TIMESTAMP` return the start time of the *transaction*, constant within it; `clock_timestamp()` advances; `statement_timestamp()` is the start of the current statement.

```sql
BEGIN;
SELECT now() = CURRENT_TIMESTAMP AS same, now() = clock_timestamp() AS clock_differs;
SELECT pg_sleep(0.1);
SELECT now() = transaction_timestamp() AS still_tx_start;
COMMIT;
```

```text
BEGIN
 same | clock_differs 
------+---------------
 t    | f
(1 row)

 pg_sleep 
----------
 
(1 row)

 still_tx_start 
----------------
 t
(1 row)

COMMIT
```

### MySQL and MariaDB: DATETIME vs TIMESTAMP

`DATETIME` is a wall-clock value like PostgreSQL's `timestamp`. MySQL `TIMESTAMP` is converted from the session `time_zone` to UTC on write and back on read, so it behaves like `timestamptz`, but is limited to 1970-01-01 .. 2038-01-19 03:14:07 UTC (a 32-bit Unix time). MariaDB 11.5+ extends the range to 2106 on 64-bit platforms; 11.4 LTS still has the 2038 limit.

MySQL 8.4:

```sql
CREATE TABLE tz_demo (dt DATETIME, ts TIMESTAMP NULL);
SET time_zone = 'Europe/Rome';
INSERT INTO tz_demo VALUES ('2026-07-01 12:00:00', '2026-07-01 12:00:00');
SET time_zone = '+00:00';
SELECT dt, ts FROM tz_demo;
INSERT INTO tz_demo (ts) VALUES ('2038-01-19 03:14:08');
INSERT INTO tz_demo (dt) VALUES ('2026-07-01 12:00:00+02:00');
SELECT dt FROM tz_demo WHERE dt LIKE '2026-07-01 10%';
```

```text
+---------------------+---------------------+
| dt                  | ts                  |
+---------------------+---------------------+
| 2026-07-01 12:00:00 | 2026-07-01 10:00:00 |
+---------------------+---------------------+
ERROR 1292 (22007) at line 6: Incorrect datetime value: '2038-01-19 03:14:08' for column 'ts' at row 1
+---------------------+
| dt                  |
+---------------------+
| 2026-07-01 10:00:00 |
+---------------------+
```

Since MySQL 8.0.19, a datetime literal can carry an offset (`+02:00`); it is converted to the session time zone before being stored in a `DATETIME`, and the offset is not kept. Fractional seconds round by default (`TIME_TRUNCATE_FRACTIONAL` mode makes them truncate), which can push a value into the next day:

```sql
CREATE TABLE frac_demo (d0 DATETIME, d3 DATETIME(3));
INSERT INTO frac_demo VALUES ('2026-12-31 23:59:59.6', '2026-12-31 23:59:59.6');
SELECT * FROM frac_demo;
```

```text
+---------------------+-------------------------+
| d0                  | d3                      |
+---------------------+-------------------------+
| 2027-01-01 00:00:00 | 2026-12-31 23:59:59.600 |
+---------------------+-------------------------+
```

Invalid dates: the default `sql_mode` includes `NO_ZERO_DATE`, `NO_ZERO_IN_DATE` and strict mode, so `'2026-02-30'` and `'0000-00-00'` are rejected. Legacy databases often run with these modes off and contain zero dates, which drivers then convert to NULL or fail on.

```sql
INSERT INTO frac_demo (d0) VALUES ('2026-02-30');
INSERT INTO frac_demo (d0) VALUES ('0000-00-00');
```

```text
ERROR 1292 (22007) at line 1: Incorrect datetime value: '2026-02-30' for column 'd0' at row 1
ERROR 1292 (22007) at line 2: Incorrect datetime value: '0000-00-00' for column 'd0' at row 1
```

PostgreSQL rejects invalid dates always:

```sql
SELECT date '2026-02-30';
```

```text
ERROR:  date/time field value out of range: "2026-02-30"
LINE 1: SELECT date '2026-02-30';
                    ^
```

### SQLite: dates are strings (or numbers)

SQLite has no date type. Store ISO-8601 text (`'2026-07-01 12:00:00'`, sorts correctly as text), Julian day numbers (REAL), or Unix time (INTEGER). The date functions understand all three. Time zones: only `'utc'` and `'localtime'` modifiers; by convention store UTC.

SQLite 3.55:

```sql
SELECT order_id, ordered_at, typeof(ordered_at) AS t,
       date(ordered_at) AS d, strftime('%Y-%m', ordered_at) AS month,
       unixepoch(ordered_at) AS unix,
       datetime(ordered_at, '+1 month', 'start of month') AS next_month
FROM orders WHERE order_id IN (1, 18);
SELECT julianday('2026-03-01') - julianday('2026-02-01') AS days_between,
       date('2026-01-31', '+1 month') AS jan31_plus_month,
       date('2026-02-30') AS invalid_date;
```

```text
╭──────────┬─────────────────────┬──────┬────────────┬─────────┬────────────┬─────────────────────╮
│ order_id │     ordered_at      │  t   │     d      │  month  │    unix    │     next_month      │
╞══════════╪═════════════════════╪══════╪════════════╪═════════╪════════════╪═════════════════════╡
│        1 │ 2026-01-05 10:12:00 │ text │ 2026-01-05 │ 2026-01 │ 1767607920 │ 2026-02-01 00:00:00 │
│       18 │ 2026-11-20 21:30:00 │ text │ 2026-11-20 │ 2026-11 │ 1795210200 │ 2026-12-01 00:00:00 │
╰──────────┴─────────────────────┴──────┴────────────┴─────────┴────────────┴─────────────────────╯
╭──────────────┬──────────────────┬──────────────╮
│ days_between │ jan31_plus_month │ invalid_date │
╞══════════════╪══════════════════╪══════════════╡
│         28.0 │ 2026-03-03       │ 2026-03-02   │
╰──────────────┴──────────────────┴──────────────╯
```

Note two differences from PostgreSQL: `date('2026-01-31', '+1 month')` *overflows* into March instead of clamping (add the `'floor'` modifier, 3.46+, to clamp), and an out-of-range day such as 30 February is silently normalised (to 2 March) instead of raising an error; only a malformed string gives NULL. Because nothing enforces the format, add a CHECK such as `CHECK (ordered_at IS datetime(ordered_at))` in tables you design: `datetime()` returns NULL for garbage and a normalised (different) string for out-of-range values, so only canonical, valid timestamps pass.

```sql
SELECT date('2026-01-31', '+1 month', 'floor') AS clamped;
CREATE TABLE ev (at TEXT CHECK (at IS datetime(at)));
INSERT INTO ev VALUES ('2026-07-01 12:00:00');
INSERT INTO ev VALUES ('01/07/2026');
INSERT INTO ev VALUES ('2026-02-30 12:00:00');
```

```text
╭────────────╮
│  clamped   │
╞════════════╡
│ 2026-02-28 │
╰────────────╯
Error near line 4: CHECK constraint failed: at IS datetime(at)
Error near line 5: CHECK constraint failed: at IS datetime(at)
```

## 8. UUIDs

A UUID is a 128-bit identifier that can be generated anywhere (application, database, offline client) without coordination. PostgreSQL stores it in the 16-byte `uuid` type; the text form is 36 characters.

| Version | How it is built | Generate in PostgreSQL 19 | Index behaviour |
|---|---|---|---|
| v4 | 122 random bits | `gen_random_uuid()` or `uuidv4()` | Random insert positions: btree pages split all over the index, poor cache locality on large tables |
| v7 | 48-bit Unix timestamp in ms + random bits | `uuidv7()` (PG 18+), optionally `uuidv7(interval)` to shift the time | Roughly increasing: inserts go to the right edge of the index like a sequence |
| v1 | timestamp + MAC address | (`uuid-ossp` extension) | Leaks the host and time; bytes in a non-sortable order |

```sql
SELECT uuidv4() AS v4, uuidv7() AS v7;
SELECT uuid_extract_version(u) AS version, uuid_extract_timestamp(u) AS embedded_time
FROM (SELECT uuidv7() AS u) AS s;
SELECT 'not-a-uuid'::uuid;
SELECT '{A0EEBC99-9C0B-4EF8-BB6D-6BB9BD380A11}'::uuid AS accepts_braces_and_upper_case;
```

```text
                  v4                  |                  v7                  
--------------------------------------+--------------------------------------
 75b60a40-2f99-454a-99c2-e9699ee2dcec | 01a2716b-7698-78f7-9921-5672411e16a5
(1 row)

 version |       embedded_time        
---------+----------------------------
       7 | 2026-12-13 21:59:57.848+00
(1 row)

ERROR:  invalid input syntax for type uuid: "not-a-uuid"
LINE 1: SELECT 'not-a-uuid'::uuid;
               ^
    accepts_braces_and_upper_case     
--------------------------------------
 a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11
(1 row)
```

A table keyed by UUIDv7, filled by one multi-row INSERT:

```sql
CREATE TABLE api_request (
    request_id uuid PRIMARY KEY DEFAULT uuidv7(),
    path       text NOT NULL,
    created_at timestamptz NOT NULL DEFAULT now()
);
INSERT INTO api_request (path) VALUES ('/orders'), ('/products'), ('/customers');
SELECT request_id, path FROM api_request ORDER BY request_id;
```

```text
CREATE TABLE
INSERT 0 3
              request_id              |    path    
--------------------------------------+------------
 01a2716b-76fa-7728-8a3a-7f2f654c8a96 | /orders
 01a2716b-76fa-7b8e-a35d-93c7c53ef4ca | /products
 01a2716b-76fa-7bc2-a373-d752a62a1c00 | /customers
(3 rows)
```

Sorting by the key returns the rows in insertion order, and all three keys share the same timestamp prefix. PostgreSQL's `uuidv7()` guarantees monotonic order for values generated by the same backend, even within the same millisecond.

UUID keys versus integers: a `uuid` is 16 bytes against 4 or 8 for `integer`/`bigint`, which makes every index containing it (including foreign key columns in child tables) larger. In return, IDs can be generated by clients, do not reveal row counts, and are unique across databases, which helps when merging data. UUIDv7 does reveal the creation time. See [Database design](09-database-design-and-modeling.md) for the key-choice discussion.

**MySQL** has no UUID type. `UUID()` generates a version-1 UUID as a 36-character string. Store UUIDs as `BINARY(16)` using `UUID_TO_BIN()`/`BIN_TO_UUID()`; the second argument `1` swaps the time fields of a v1 UUID so that the binary values sort by time (do not use the swap flag for v4/v7 values generated elsewhere: it reorders bytes and would break v7's natural order).

MySQL 8.4:

```sql
CREATE TABLE api_request (
    request_id BINARY(16) PRIMARY KEY DEFAULT (UUID_TO_BIN(UUID(), 1)),
    path       VARCHAR(100) NOT NULL
);
INSERT INTO api_request (path) VALUES ('/orders');
SELECT BIN_TO_UUID(request_id, 1) AS request_id, LENGTH(request_id) AS bytes, path FROM api_request;
SELECT IS_UUID('0193a6c4-7d2e-7cc1-8f3e-5b1d2a9e4c10') AS valid, IS_UUID('nope') AS invalid;
```

```text
+--------------------------------------+-------+---------+
| request_id                           | bytes | path    |
+--------------------------------------+-------+---------+
| 896f8ad4-f740-11f1-abf1-4a7990155542 |    16 | /orders |
+--------------------------------------+-------+---------+
+-------+---------+
| valid | invalid |
+-------+---------+
|     1 |       0 |
+-------+---------+
```

**MariaDB** 10.7+ has a native `UUID` type (16 bytes, shown as text). MariaDB 11.7+ adds `UUID_v4()` and `UUID_v7()`; in 11.4 LTS only `UUID()` (v1) is built in. MariaDB stores v1 UUIDs internally with the time fields swapped so that they index well:

MariaDB 11.4:

```sql
CREATE TABLE api_request (request_id UUID PRIMARY KEY DEFAULT UUID(), path VARCHAR(100));
INSERT INTO api_request (path) VALUES ('/orders');
SELECT request_id, path FROM api_request;
INSERT INTO api_request VALUES ('nope', '/x');
```

```text
ERROR 1292 (22007) at line 4: Incorrect uuid value: 'nope' for column `g02`.`api_request`.`request_id` at row 1
+--------------------------------------+---------+
| request_id                           | path    |
+--------------------------------------+---------+
| 8988f116-f740-11f1-9307-eef86cc3ee4f | /orders |
+--------------------------------------+---------+
```

**SQLite** has no UUID type or generator in the core. Store as 16-byte BLOB (compact) or TEXT (readable), generated by the application. A random v4-style UUID can be built from `randomblob()`:

SQLite 3.55:

```sql
SELECT lower(hex(randomblob(4)) || '-' || hex(randomblob(2)) || '-4' || substr(hex(randomblob(2)), 2) || '-' ||
       substr('89ab', 1 + (abs(random()) % 4), 1) || substr(hex(randomblob(2)), 2) || '-' || hex(randomblob(6))) AS uuid_v4;
```

```text
╭──────────────────────────────────────╮
│               uuid_v4                │
╞══════════════════════════════════════╡
│ 2d6f10d1-002a-4865-b679-c2591b833fcc │
╰──────────────────────────────────────╯
```

## 9. Binary data

| | PostgreSQL | MySQL / MariaDB | SQLite |
|---|---|---|---|
| Variable-length binary | `bytea` (up to 1 GB) | `VARBINARY(n)`, `TINYBLOB`/`BLOB`/`MEDIUMBLOB`/`LONGBLOB` (up to 4 GB) | `BLOB` |
| Fixed-length binary | none (use `bytea` + CHECK) | `BINARY(n)` (padded with `0x00`) | - |
| Literal | `'\xDEADBEEF'::bytea`, `decode('3q2+7w==', 'base64')` | `X'DEADBEEF'`, `0xDEADBEEF` | `X'DEADBEEF'` |
| Length | `octet_length()` / `length()` | `LENGTH()` | `length()` (bytes for blobs) |

```sql
SELECT '\xDEADBEEF'::bytea AS hex_literal,
       octet_length('\xDEADBEEF'::bytea) AS bytes,
       convert_to('Müller', 'UTF8') AS utf8_bytes,
       encode(convert_to('Müller', 'UTF8'), 'base64') AS base64,
       sha256('abc'::bytea) AS sha256,
       get_byte('\xDEADBEEF'::bytea, 0) AS first_byte;
```

```text
 hex_literal | bytes |    utf8_bytes    |    base64    |                               sha256                               | first_byte 
-------------+-------+------------------+--------------+--------------------------------------------------------------------+------------
 \xdeadbeef  |     4 | \x4dc3bc6c6c6572 | TcO8bGxlcg== | \xba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad |        222
(1 row)
```

Binary values compare byte by byte, ignore collations, and are the right type for hashes, encrypted values and compact identifiers. Large binary values in PostgreSQL are moved out of the main table automatically by TOAST (compressed with `lz4` or `pglz` and stored in a side table), so a `bytea` column does not slow down queries that do not read it. Storing files of many megabytes in the database is possible but makes backups larger and slower; a common alternative is storing the file in object storage and its key/hash in the database.

MySQL 8.4:

```sql
SELECT HEX(X'DEADBEEF') AS hex, LENGTH(X'DEADBEEF') AS bytes, HEX(CAST('Müller' AS BINARY)) AS utf8_bytes,
       TO_BASE64('Müller') AS base64, LENGTH(UNHEX(SHA2('abc', 256))) AS sha256_bytes;
CREATE TABLE bin_demo (b BINARY(4), vb VARBINARY(4));
INSERT INTO bin_demo VALUES (X'01', X'01');
SELECT HEX(b), HEX(vb) FROM bin_demo;
```

```text
+----------+-------+----------------+--------------+--------------+
| hex      | bytes | utf8_bytes     | base64       | sha256_bytes |
+----------+-------+----------------+--------------+--------------+
| DEADBEEF |     4 | 4DC3BC6C6C6572 | TcO8bGxlcg== |           32 |
+----------+-------+----------------+--------------+--------------+
+----------+---------+
| HEX(b)   | HEX(vb) |
+----------+---------+
| 01000000 | 01      |
+----------+---------+
```

`BINARY(4)` pads with zero bytes, so `X'01'` becomes `0x01000000`: comparisons against the unpadded value fail. Use `VARBINARY` unless every value has the same length (as with `BINARY(16)` for UUIDs).

## 10. Enumerated types

An enum restricts a column to a fixed list of labels. There are three ways to model the shop's order status, which is currently `text` with a CHECK constraint:

| Approach | Pros | Cons |
|---|---|---|
| `CHECK (status IN (...))` | Portable, readable, easy to change (drop/add constraint) | List repeated in every table that needs it; sorts alphabetically |
| Enum type | Compact (4 bytes in PG, 1-2 in MySQL), sorts in declaration order, self-documenting | Removing or renaming values is hard; not portable |
| Lookup table + foreign key | Values are data (add with an INSERT), can carry attributes (label, sort order, is_final) | Join needed for attributes; more tables |

### PostgreSQL enums

```sql
CREATE TYPE order_status AS ENUM ('pending', 'paid', 'shipped', 'delivered', 'cancelled');

CREATE TABLE order_status_demo (order_id integer, status order_status NOT NULL);
INSERT INTO order_status_demo SELECT order_id, status::order_status FROM orders;
INSERT INTO order_status_demo VALUES (99, 'lost');

SELECT status, count(*) FROM order_status_demo GROUP BY status ORDER BY status;
SELECT count(*) AS beyond_paid FROM order_status_demo WHERE status > 'paid';
```

```text
CREATE TYPE
CREATE TABLE
INSERT 0 18
ERROR:  invalid input value for enum order_status: "lost"
LINE 1: INSERT INTO order_status_demo VALUES (99, 'lost');
                                                  ^
  status   | count 
-----------+-------
 pending   |     2
 paid      |     2
 shipped   |     2
 delivered |    10
 cancelled |     2
(5 rows)

 beyond_paid 
-------------
          14
(1 row)
```

`ORDER BY status` uses the declaration order (pending, paid, shipped, ...), not alphabetical order, and `<`/`>` compare positions, which is handy for workflow states. Changing the list:

```sql
ALTER TYPE order_status ADD VALUE 'refunded' AFTER 'delivered';
ALTER TYPE order_status ADD VALUE IF NOT EXISTS 'refunded';
ALTER TYPE order_status RENAME VALUE 'cancelled' TO 'canceled';
SELECT enum_range(NULL::order_status) AS all_values;
```

```text
ALTER TYPE
NOTICE:  enum label "refunded" already exists, skipping
ALTER TYPE
ALTER TYPE
                     all_values                     
----------------------------------------------------
 {pending,paid,shipped,delivered,refunded,canceled}
(1 row)
```

There is no `DROP VALUE`: to remove a label you must create a new type, convert the columns (`ALTER COLUMN ... TYPE new_type USING status::text::new_type`), and drop the old type. A value added with `ADD VALUE` inside a transaction cannot be used until that transaction commits.

### MySQL / MariaDB ENUM

MySQL declares the list inline in the column, stores the 1-based index (1 or 2 bytes), and sorts by that index:

MySQL 8.4:

```sql
CREATE TABLE enum_demo (id INT, status ENUM('pending','paid','shipped','delivered','cancelled') NOT NULL);
INSERT INTO enum_demo VALUES (1, 'shipped'), (2, 'pending'), (3, 'paid');
INSERT INTO enum_demo VALUES (4, 'lost');
SELECT id, status, status + 0 AS idx FROM enum_demo ORDER BY status;
SELECT id FROM enum_demo WHERE status = 2;
```

```text
ERROR 1265 (01000) at line 3: Data truncated for column 'status' at row 1
+------+---------+-----+
| id   | status  | idx |
+------+---------+-----+
|    2 | pending |   1 |
|    3 | paid    |   2 |
|    1 | shipped |   3 |
+------+---------+-----+
+------+
| id   |
+------+
|    3 |
+------+
```

Pitfalls: in non-strict mode an invalid value is stored as the empty string `''` (index 0); comparing with a number compares the index; adding a value at the end of the list is an instant metadata change, but inserting it in the middle or removing one rebuilds the table. `SET('a','b')` is a related MySQL type holding any combination of labels as a bitmask.

SQLite has no enum: use `CHECK (status IN (...))`, as the shop's SQLite schema does.

### Lookup table alternative

```sql
CREATE TABLE order_status_ref (
    status     text PRIMARY KEY,
    sort_order smallint NOT NULL UNIQUE,
    is_final   boolean  NOT NULL
);
INSERT INTO order_status_ref VALUES
  ('pending', 1, false), ('paid', 2, false), ('shipped', 3, false),
  ('delivered', 4, true), ('cancelled', 5, true);
SELECT o.status, count(*) AS orders, r.is_final
FROM orders o JOIN order_status_ref r USING (status)
GROUP BY o.status, r.is_final, r.sort_order ORDER BY r.sort_order;
```

```text
CREATE TABLE
INSERT 0 5
  status   | orders | is_final 
-----------+--------+----------
 pending   |      2 | f
 paid      |      2 | f
 shipped   |      2 | f
 delivered |     10 | t
 cancelled |      2 | t
(5 rows)
```

Adding `REFERENCES order_status_ref` on `orders.status` would replace the CHECK constraint; using the natural `text` key keeps queries readable without a join.

## 11. Domains and composite types

### Domains

A domain is a named data type with constraints: define a rule once, use it in many columns. It is standard SQL, supported by PostgreSQL (not by MySQL, MariaDB or SQLite).

```sql
CREATE DOMAIN country_code AS char(2) CHECK (VALUE ~ '^[A-Z]{2}$');
CREATE DOMAIN positive_money AS numeric(12,2) NOT NULL CHECK (VALUE >= 0);
CREATE DOMAIN email_address AS text
    CONSTRAINT email_has_at CHECK (VALUE LIKE '_%@_%.__%');

CREATE TABLE supplier (
    supplier_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name        text NOT NULL,
    country     country_code NOT NULL,
    email       email_address,
    credit      positive_money DEFAULT 0
);
INSERT INTO supplier (name, country, email) VALUES ('Nimbus Ltd', 'GB', 'sales@nimbus.example');
INSERT INTO supplier (name, country, email) VALUES ('Orbit SRL', 'it', 'info@orbit.example');
INSERT INTO supplier (name, country, email) VALUES ('Keyz', 'US', 'keyz-at-example');
INSERT INTO supplier (name, country, credit) VALUES ('Sonora', 'DE', -5);
SELECT 'XX'::country_code AS cast_ok;
SELECT 'xx'::country_code AS cast_checked_too;
```

```text
CREATE DOMAIN
CREATE DOMAIN
CREATE DOMAIN
CREATE TABLE
INSERT 0 1
ERROR:  value for domain country_code violates check constraint "country_code_check"
ERROR:  value for domain email_address violates check constraint "email_has_at"
ERROR:  value for domain positive_money violates check constraint "positive_money_check"
 cast_ok 
---------
 XX
(1 row)

ERROR:  value for domain country_code violates check constraint "country_code_check"
```

The domain constraint is checked on every cast and assignment to the domain, including function results and casts in queries. Changing a domain affects every column that uses it:

```sql
ALTER DOMAIN email_address ADD CONSTRAINT email_lowercase CHECK (VALUE = lower(VALUE)) NOT VALID;
ALTER DOMAIN email_address VALIDATE CONSTRAINT email_lowercase;
\dD email_address
```

```text
ALTER DOMAIN
ALTER DOMAIN
                                                         List of domains
 Schema |     Name      | Type | Collation | Nullable | Default |                              Check                              
--------+---------------+------+-----------+----------+---------+-----------------------------------------------------------------
 public | email_address | text | (null)    | (null)   | (null)  | CHECK (VALUE ~~ '_%@_%.__%'::text) CHECK (VALUE = lower(VALUE))
(1 row)
```

`NOT VALID` skips checking existing data (useful on large tables), `VALIDATE CONSTRAINT` checks it later. Caveat: a domain `NOT NULL` constraint is not enforced in every path (an outer join can produce a NULL of the domain type, and so can a scalar subquery that returns no row, as in `INSERT INTO t (col) VALUES ((SELECT col FROM t WHERE false))`); the PostgreSQL documentation recommends putting `NOT NULL` on the column rather than on the domain.

### Composite types

`CREATE TYPE ... AS (...)` defines a record type; every table also implicitly defines a composite type with its own name. Composite columns are occasionally useful for values that always travel together, but they make constraints, indexing and querying more awkward than plain columns; most designs use them for function arguments and results instead (see [Views, functions, procedures and triggers](12-views-functions-procedures-and-triggers.md)).

```sql
CREATE TYPE money_amount AS (amount numeric(12,2), currency char(3));

CREATE TABLE price_list (
    product_id integer REFERENCES products,
    list_price money_amount NOT NULL
);
INSERT INTO price_list VALUES (1, ROW(1299.00, 'EUR')), (4, (29.90, 'USD'));
SELECT product_id, list_price, (list_price).amount, (list_price).currency FROM price_list;
SELECT (p).name, (p).price FROM products AS p WHERE product_id = 1;   -- the table row type
UPDATE price_list SET list_price.amount = 1249.00 WHERE product_id = 1;
SELECT * FROM price_list WHERE (list_price).currency = 'EUR';
```

```text
CREATE TYPE
CREATE TABLE
INSERT 0 2
 product_id |  list_price   | amount  | currency 
------------+---------------+---------+----------
          1 | (1299.00,EUR) | 1299.00 | EUR
          4 | (29.90,USD)   |   29.90 | USD
(2 rows)

     name     |  price  
--------------+---------
 UltraBook 14 | 1299.00
(1 row)

UPDATE 1
 product_id |  list_price   
------------+---------------
          1 | (1249.00,EUR)
(1 row)
```

Note the parentheses in `(list_price).amount`: without them, `list_price.amount` is parsed as "column `amount` of table `list_price`". In `UPDATE ... SET`, the field is written without parentheses.

## 12. SQLite: type affinity and STRICT tables

In an ordinary SQLite table the declared type only gives the column an **affinity**, determined by substring rules on the type name:

| Rule (applied in order) | Affinity | Examples |
|---|---|---|
| Contains `INT` | INTEGER | `INT`, `BIGINT`, `TINYINT`, also `POINT` (contains "INT") |
| Contains `CHAR`, `CLOB` or `TEXT` | TEXT | `VARCHAR(5)`, `NCHAR`, `TEXT` |
| Contains `BLOB`, or no type given | BLOB (none) | `BLOB`, empty |
| Contains `REAL`, `FLOA` or `DOUB` | REAL | `REAL`, `DOUBLE PRECISION`, `FLOAT` |
| Anything else | NUMERIC | `DECIMAL(10,2)`, `BOOLEAN`, `DATE`, `DATETIME`, `STRING` (!) |

The affinity *tries* to convert inserted values: a TEXT-affinity column turns numbers into text; INTEGER/NUMERIC/REAL columns turn text that looks like a number into a number; if conversion is not lossless, the value is stored as given.

SQLite 3.55:

```sql
CREATE TABLE affinity_demo (i INTEGER, t TEXT, n NUMERIC, r REAL, b BLOB, s STRING);
INSERT INTO affinity_demo VALUES ('42', 42, '3.0', '1', '42', '007');
INSERT INTO affinity_demo VALUES ('forty-two', 4.2, 'abc', 'x', 42, '1e3');
SELECT i, typeof(i), t, typeof(t), n, typeof(n), r, typeof(r), b, typeof(b), s, typeof(s) FROM affinity_demo;
```

```text
╭───────────┬───────────┬─────┬───────────┬─────┬───────────┬─────┬───────────┬────┬───────────┬──────┬───────────╮
│     i     │ typeof(i) │  t  │ typeof(t) │  n  │ typeof(n) │  r  │ typeof(r) │ b  │ typeof(b) │  s   │ typeof(s) │
╞═══════════╪═══════════╪═════╪═══════════╪═════╪═══════════╪═════╪═══════════╪════╪═══════════╪══════╪═══════════╡
│        42 │ integer   │ 42  │ text      │   3 │ integer   │ 1.0 │ real      │ 42 │ text      │    7 │ integer   │
│ forty-two │ text      │ 4.2 │ text      │ abc │ text      │ x   │ text      │ 42 │ integer   │ 1000 │ integer   │
╰───────────┴───────────┴─────┴───────────┴─────┴───────────┴─────┴───────────┴────┴───────────┴──────┴───────────╯
```

Read the results carefully: `'forty-two'` landed in the INTEGER column as text; `'3.0'` became the integer `3` in NUMERIC; and the column declared `STRING` (NUMERIC affinity, because it matches none of the rules) turned `'007'` into `7` and `'1e3'` into `1000`: zip codes and phone numbers stored in a `STRING` column lose their leading zeros. Always declare text as `TEXT`.

Comparisons follow the storage classes: an INTEGER is always less than any TEXT, so `WHERE i > 100` is true for the `'forty-two'` row:

```sql
SELECT i, i > 100 AS gt_100 FROM affinity_demo;
```

```text
╭───────────┬────────╮
│     i     │ gt_100 │
╞═══════════╪════════╡
│        42 │      0 │
│ forty-two │      1 │
╰───────────┴────────╯
```

### STRICT tables

Adding `STRICT` after the closing parenthesis (3.37+) makes SQLite enforce types: the declared type must be one of `INT`, `INTEGER`, `REAL`, `TEXT`, `BLOB` or `ANY`, and a value that cannot be losslessly converted is rejected. The shop's SQLite schema uses STRICT tables.

```sql
CREATE TABLE strict_demo (i INTEGER, r REAL, t TEXT, a ANY) STRICT;
INSERT INTO strict_demo VALUES ('42', 1, 42, '42');
SELECT i, typeof(i), r, typeof(r), t, typeof(t), a, typeof(a) FROM strict_demo;
INSERT INTO strict_demo (i) VALUES ('forty-two');
INSERT INTO strict_demo (i) VALUES (4.5);
CREATE TABLE strict_bad (d DATE) STRICT;
```

```text
╭────┬───────────┬─────┬───────────┬────┬───────────┬────┬───────────╮
│ i  │ typeof(i) │  r  │ typeof(r) │ t  │ typeof(t) │ a  │ typeof(a) │
╞════╪═══════════╪═════╪═══════════╪════╪═══════════╪════╪═══════════╡
│ 42 │ integer   │ 1.0 │ real      │ 42 │ text      │ 42 │ text      │
╰────┴───────────┴─────┴───────────┴────┴───────────┴────┴───────────╯
Error near line 4: cannot store TEXT value in INTEGER column strict_demo.i
Error near line 5: cannot store REAL value in INTEGER column strict_demo.i
Parse error near line 6: unknown datatype for strict_bad.d: "DATE"
```

Even STRICT tables convert `'42'` to `42` (lossless); they reject what cannot be converted. `ANY` keeps whatever is stored, without conversion. A STRICT table still ignores lengths (`VARCHAR(5)` is not even allowed) and has no date, boolean or decimal type, so CHECK constraints remain essential. STRICT tables require SQLite 3.37 or later to open: older libraries cannot read the database.

The other SQLite type quirk: a column declared exactly `INTEGER PRIMARY KEY` becomes an alias for the 64-bit `rowid` (section 16), and only then; `INT PRIMARY KEY` or `BIGINT PRIMARY KEY` do not.

## 13. CREATE TABLE in depth

### Anatomy

```text
CREATE [ TEMP | UNLOGGED ] TABLE [ IF NOT EXISTS ] [schema.]name (
    column_name data_type [ COLLATE collation ] [ column_constraint ... ],
    ...
    [ table_constraint, ... ]
    [ LIKE source_table [ INCLUDING ... ] ]
)
[ INHERITS (parent) ]                       -- PostgreSQL
[ PARTITION BY { RANGE | LIST | HASH } (...) ]
[ USING access_method ]                     -- PostgreSQL, default heap
[ WITH ( storage_parameter = value, ... ) ] -- PostgreSQL: fillfactor, autovacuum_*, ...
[ ON COMMIT { PRESERVE ROWS | DELETE ROWS | DROP } ]  -- temporary tables
[ TABLESPACE tablespace_name ];
```

Column constraints: `NOT NULL`, `NULL`, `CHECK (...)`, `DEFAULT expr`, `GENERATED ALWAYS AS (expr) [STORED | VIRTUAL]`, `GENERATED { ALWAYS | BY DEFAULT } AS IDENTITY [(sequence options)]`, `UNIQUE [NULLS [NOT] DISTINCT]`, `PRIMARY KEY`, `REFERENCES ...`, each optionally prefixed by `CONSTRAINT name`. Table constraints: `CHECK`, `UNIQUE`, `PRIMARY KEY`, `EXCLUDE`, `FOREIGN KEY`, which can span several columns. All are covered in sections 16-18.

A complete PostgreSQL example that uses most options, modelling product reviews for the shop:

```sql
-- file: product_review.sql
CREATE TABLE IF NOT EXISTS product_review (
    review_id    bigint GENERATED ALWAYS AS IDENTITY,
    product_id   integer     NOT NULL,
    customer_id  integer     NOT NULL,
    rating       smallint    NOT NULL,
    title        text        NOT NULL DEFAULT '',
    body         text,
    created_at   timestamptz NOT NULL DEFAULT now(),
    body_length  integer GENERATED ALWAYS AS (coalesce(char_length(body), 0)) STORED,
    CONSTRAINT product_review_pk PRIMARY KEY (review_id),
    CONSTRAINT product_review_product_fk FOREIGN KEY (product_id)
        REFERENCES products (product_id) ON DELETE CASCADE,
    CONSTRAINT product_review_customer_fk FOREIGN KEY (customer_id)
        REFERENCES customers (customer_id),
    CONSTRAINT product_review_rating_ck CHECK (rating BETWEEN 1 AND 5),
    CONSTRAINT product_review_one_per_customer UNIQUE (product_id, customer_id)
) WITH (fillfactor = 90);

CREATE TABLE IF NOT EXISTS product_review (x int);
INSERT INTO product_review (product_id, customer_id, rating, title, body)
VALUES (1, 1, 5, 'Great laptop', 'Fast and light.'),
       (1, 2, 4, 'Good', NULL);
SELECT review_id, product_id, customer_id, rating, title, body_length FROM product_review;
```

```text
CREATE TABLE
NOTICE:  relation "product_review" already exists, skipping
CREATE TABLE
INSERT 0 2
 review_id | product_id | customer_id | rating |    title     | body_length 
-----------+------------+-------------+--------+--------------+-------------
         1 |          1 |           1 |      5 | Great laptop |          15
         2 |          1 |           2 |      4 | Good         |           0
(2 rows)
```

`IF NOT EXISTS` only checks the *name*: the second statement did nothing and did not compare the column lists, so a stale table with a different definition survives. Migration tools should not rely on it.

The equivalent in MySQL, showing its table options:

MySQL 8.4:

```sql
CREATE TABLE IF NOT EXISTS product_review (
    review_id    BIGINT NOT NULL AUTO_INCREMENT,
    product_id   INT    NOT NULL,
    customer_id  INT    NOT NULL,
    rating       TINYINT NOT NULL,
    title        VARCHAR(200) NOT NULL DEFAULT '',
    body         TEXT,
    created_at   DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    body_length  INT AS (COALESCE(CHAR_LENGTH(body), 0)) STORED,
    CONSTRAINT product_review_pk PRIMARY KEY (review_id),
    CONSTRAINT product_review_product_fk FOREIGN KEY (product_id)
        REFERENCES products (product_id) ON DELETE CASCADE,
    CONSTRAINT product_review_customer_fk FOREIGN KEY (customer_id)
        REFERENCES customers (customer_id),
    CONSTRAINT product_review_rating_ck CHECK (rating BETWEEN 1 AND 5),
    CONSTRAINT product_review_one_per_customer UNIQUE (product_id, customer_id)
) ENGINE = InnoDB
  DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_0900_ai_ci
  ROW_FORMAT = DYNAMIC
  AUTO_INCREMENT = 1000
  COMMENT = 'Customer reviews of products';
INSERT INTO product_review (product_id, customer_id, rating, title) VALUES (1, 1, 5, 'Great laptop');
SELECT review_id, rating, title, body_length FROM product_review;
```

```text
+-----------+--------+--------------+-------------+
| review_id | rating | title        | body_length |
+-----------+--------+--------------+-------------+
|      1000 |      5 | Great laptop |           0 |
+-----------+--------+--------------+-------------+
```

MySQL-specific: `ENGINE` (InnoDB is the only sensible choice for transactional data; MyISAM ignores foreign keys and transactions), `AUTO_INCREMENT = n` sets the next value, `ROW_FORMAT`, `COMMENT`, and per-column `COMMENT 'text'`. A text/BLOB/JSON default must be an expression in parentheses (`DEFAULT ('')` for `TEXT`), and in MySQL before 8.0.16 CHECK constraints were parsed and ignored.

SQLite's table options are `STRICT` and `WITHOUT ROWID`:

SQLite 3.55:

```sql
CREATE TABLE product_review (
    review_id   INTEGER PRIMARY KEY,
    product_id  INTEGER NOT NULL REFERENCES products (product_id) ON DELETE CASCADE,
    customer_id INTEGER NOT NULL REFERENCES customers (customer_id),
    rating      INTEGER NOT NULL CHECK (rating BETWEEN 1 AND 5),
    title       TEXT    NOT NULL DEFAULT '',
    body        TEXT,
    created_at  TEXT    NOT NULL DEFAULT (strftime('%Y-%m-%d %H:%M:%f', 'now')),
    body_length INTEGER GENERATED ALWAYS AS (coalesce(length(body), 0)) STORED,
    UNIQUE (product_id, customer_id)
) STRICT;

CREATE TABLE country_name (
    code TEXT PRIMARY KEY,
    name TEXT NOT NULL
) STRICT, WITHOUT ROWID;
INSERT INTO product_review (product_id, customer_id, rating, body) VALUES (1, 1, 5, 'Fast and light.');
SELECT review_id, rating, title, body_length FROM product_review;
```

```text
╭───────────┬────────┬───────┬─────────────╮
│ review_id │ rating │ title │ body_length │
╞═══════════╪════════╪═══════╪═════════════╡
│         1 │      5 │       │          15 │
╰───────────┴────────┴───────┴─────────────╯
```

`WITHOUT ROWID` stores the table as a clustered btree on its primary key (like InnoDB). It suits tables with a non-integer primary key and small rows; it requires a primary key, and its PRIMARY KEY columns are implicitly NOT NULL (in ordinary tables they are not, for historical reasons, see section 18).

### Identifiers and quoting

Unquoted identifiers are case-insensitive: PostgreSQL folds them to lower case (the standard says upper case), MySQL keeps them as written but compares table names case-sensitively on Linux (it depends on `lower_case_table_names` and the file system) and column names case-insensitively. Quoted identifiers (`"Order"` in PostgreSQL and standard SQL, `` `Order` `` in MySQL, either in SQLite) preserve case and can be reserved words. Creating a table as `"Customers"` forces everyone to quote it forever; use lower-case snake_case names and avoid reserved words such as `order`, `user`, `group`. The maximum identifier length is 63 bytes in PostgreSQL (longer names are truncated with a NOTICE), 64 characters in MySQL.

```sql
CREATE TABLE "Mixed Case" ("Order" int);
SELECT * FROM mixed_case;
SELECT "Order" FROM "Mixed Case";
CREATE TABLE a_table_name_that_is_definitely_much_longer_than_sixty_three_bytes_x (id int);
DROP TABLE "Mixed Case", a_table_name_that_is_definitely_much_longer_than_sixty_three_by;
```

```text
CREATE TABLE
ERROR:  relation "mixed_case" does not exist
LINE 1: SELECT * FROM mixed_case;
                      ^
 Order 
-------
(0 rows)

NOTICE:  identifier "a_table_name_that_is_definitely_much_longer_than_sixty_three_bytes_x" will be truncated to "a_table_name_that_is_definitely_much_longer_than_sixty_three_by"
CREATE TABLE
DROP TABLE
```

## 14. Schemas and search_path

In PostgreSQL a **database** contains **schemas**, which contain tables, views, types, functions and sequences. Names are resolved as `database.schema.object`; a session connects to one database and cannot query another one directly (use `postgres_fdw` or `dblink` for that). Schemas are namespaces and permission boundaries, useful to separate applications, modules or tenants sharing a database.

In MySQL and MariaDB, `SCHEMA` is a synonym for `DATABASE`: there is one level, and you *can* join across databases on the same server (`SELECT ... FROM g02.orders JOIN shop.customers ...`). In SQLite, each attached database file is a schema (`main`, `temp`, and any name given to `ATTACH`). In SQL Server and Oracle schemas are as in PostgreSQL (Oracle: a schema is a user).

```sql
CREATE SCHEMA sales;
CREATE SCHEMA archive;
CREATE TABLE sales.quota (employee_id integer PRIMARY KEY REFERENCES public.employees, amount numeric(12,2));
CREATE TABLE archive.orders (LIKE public.orders INCLUDING ALL);
SHOW search_path;
SELECT current_schema(), current_schemas(true);
```

```text
CREATE SCHEMA
CREATE SCHEMA
CREATE TABLE
CREATE TABLE
   search_path   
-----------------
 "$user", public
(1 row)

 current_schema |   current_schemas   
----------------+---------------------
 public         | {pg_catalog,public}
(1 row)
```

`search_path` is the list of schemas searched for unqualified names, in order. `"$user"` means a schema named like the current user, if it exists; `pg_catalog` is always searched first implicitly (unless listed explicitly), and `pg_temp` (temporary tables) before everything. Unqualified `CREATE TABLE` creates the table in the first *existing* schema of the path.

```sql
SELECT count(*) FROM orders;                -- public.orders
SET search_path = archive, public;
SELECT count(*) FROM orders;                -- now archive.orders (empty copy)
SELECT count(*) FROM quota;                 -- not found: sales is not in the path
SET search_path = sales, public;
SELECT count(*) FROM quota;
CREATE TABLE where_am_i (x int);            -- created in sales
SELECT schemaname, tablename FROM pg_tables WHERE tablename = 'where_am_i';
```

```text
 count 
-------
    18
(1 row)

SET
 count 
-------
     0
(1 row)

ERROR:  relation "quota" does not exist
LINE 1: SELECT count(*) FROM quota;
                             ^
SET
 count 
-------
     0
(1 row)

CREATE TABLE
 schemaname | tablename  
------------+------------
 sales      | where_am_i
(1 row)
```

Recommendations:

- Schema-qualify names in scripts, migrations and especially in `SECURITY DEFINER` functions (set `search_path` in the function definition), otherwise a user who can create objects in a schema earlier in the path can shadow your tables and functions. Since PostgreSQL 15, ordinary users can no longer create objects in `public` by default; see [Security, administration and operations](13-security-administration-and-operations.md).
- Set a per-role or per-database default with `ALTER ROLE app SET search_path = app, public` or `ALTER DATABASE ... SET search_path = ...`.
- Move objects with `ALTER TABLE t SET SCHEMA s`; drop a schema with everything inside it via `DROP SCHEMA s CASCADE`.

```sql
ALTER TABLE sales.where_am_i SET SCHEMA archive;
SELECT table_schema, table_name FROM information_schema.tables
WHERE table_schema IN ('sales', 'archive') ORDER BY 1, 2;
```

```text
ALTER TABLE
 table_schema | table_name 
--------------+------------
 archive      | orders
 archive      | where_am_i
 sales        | quota
(3 rows)
```

## 15. Temporary, unlogged and derived tables

### Temporary tables

A temporary table is visible only to the session that created it and is dropped at the end of the session (or the transaction, with `ON COMMIT DROP`). In PostgreSQL it lives in a per-session `pg_temp_N` schema that is searched before all others, so it shadows a permanent table of the same name.

```sql
CREATE TEMP TABLE cart (product_id integer, quantity integer) ON COMMIT DELETE ROWS;
BEGIN;
INSERT INTO cart VALUES (1, 1), (4, 2);
SELECT count(*) AS in_tx FROM cart;
COMMIT;
SELECT count(*) AS after_commit FROM cart;

CREATE TEMP TABLE products (note text);       -- shadows public.products
SELECT * FROM products;
SELECT count(*) FROM public.products;
SELECT nspname FROM pg_namespace WHERE oid = pg_my_temp_schema();
```

```text
CREATE TABLE
BEGIN
INSERT 0 2
 in_tx 
-------
     2
(1 row)

COMMIT
 after_commit 
--------------
            0
(1 row)

CREATE TABLE
 note 
------
(0 rows)

 count 
-------
    15
(1 row)

  nspname   
------------
 pg_temp_23
(1 row)
```

`ON COMMIT` options: `PRESERVE ROWS` (default), `DELETE ROWS` (truncate at each commit), `DROP`. Things to know about PostgreSQL temp tables: autovacuum does not process them, so run `ANALYZE` after filling one that you will join on; they are not WAL-logged; creating many of them churns the system catalogs (a known performance problem for high-rate workloads); the SQL standard's "global temporary table" (shared definition, private contents) is not implemented, PostgreSQL accepts `GLOBAL` but ignores it.

MySQL: `CREATE TEMPORARY TABLE`; also per-session and shadows permanent tables. A limitation: a temporary table can be referenced only once in a query (no self-join) in MySQL (MariaDB lifted that). SQLite: `CREATE TEMP TABLE`, stored in the `temp` schema. SQL Server uses `#name` (session) and `##name` (global).

MySQL 8.4:

```sql
CREATE TEMPORARY TABLE cart (product_id INT, quantity INT);
INSERT INTO cart VALUES (1, 1), (4, 2);
SELECT a.product_id FROM cart a JOIN cart b ON a.product_id = b.product_id;
```

```text
ERROR 1137 (HY000) at line 3: Can't reopen table: 'a'
```

### Unlogged tables (PostgreSQL)

`CREATE UNLOGGED TABLE` skips the write-ahead log: writes are considerably faster, but the table is **truncated after a crash** and is not copied to streaming replicas (it exists there but is empty and cannot be read). Use it for caches, staging data that can be reloaded, and intermediate results. Switch with `ALTER TABLE ... SET LOGGED / SET UNLOGGED` (rewrites the table).

```sql
CREATE UNLOGGED TABLE import_staging (line_no integer, raw text);
SELECT relname, relpersistence FROM pg_class WHERE relname IN ('import_staging', 'orders', 'cart');
```

```text
CREATE TABLE
    relname     | relpersistence 
----------------+----------------
 orders         | p
 orders         | p
 import_staging | u
(3 rows)
```

`relpersistence` is `p` permanent, `u` unlogged, `t` temporary. `orders` appears twice (`public.orders` and the `archive.orders` copy from section 14); the temporary `cart` does not appear at all, because it belonged to the previous session and was dropped when that session ended. MySQL has no exact equivalent (the `MEMORY` engine is non-durable but has other restrictions).

### CREATE TABLE AS and SELECT INTO

`CREATE TABLE ... AS query` creates a table from a query's result: column names and types come from the query, **no constraints, defaults, indexes or identity** are copied.

```sql
CREATE TABLE order_totals AS
SELECT o.order_id, o.customer_id, o.status, sum(i.quantity * i.unit_price) AS total
FROM orders o JOIN order_items i USING (order_id)
GROUP BY o.order_id;
\d order_totals
CREATE TABLE empty_copy AS SELECT * FROM orders WITH NO DATA;
SELECT count(*) FROM empty_copy;
```

```text
SELECT 18
              Table "public.order_totals"
   Column    |  Type   | Collation | Nullable | Default 
-------------+---------+-----------+----------+---------
 order_id    | integer |           |          | 
 customer_id | integer |           |          | 
 status      | text    |           |          | 
 total       | numeric |           |          | 

CREATE TABLE AS
 count 
-------
     0
(1 row)
```

`WITH NO DATA` copies only the structure. PostgreSQL also accepts the older `SELECT ... INTO new_table FROM ...` (SQL Server's syntax), but inside PL/pgSQL `SELECT INTO` means "into a variable", so prefer `CREATE TABLE AS`. MySQL's form is `CREATE TABLE t [AS] SELECT ...`; it may also take column definitions before the query.

MySQL 8.4:

```sql
CREATE TABLE order_totals (PRIMARY KEY (order_id)) AS
SELECT o.order_id, o.customer_id, SUM(i.quantity * i.unit_price) AS total
FROM orders o JOIN order_items i USING (order_id) GROUP BY o.order_id;
SHOW CREATE TABLE order_totals\G
```

```text
*************************** 1. row ***************************
       Table: order_totals
Create Table: CREATE TABLE `order_totals` (
  `order_id` int NOT NULL DEFAULT '0',
  `customer_id` int NOT NULL,
  `total` decimal(42,2) DEFAULT NULL,
  PRIMARY KEY (`order_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
```

The column types were derived from the query (`SUM` of `DECIMAL(10,2)` products became `DECIMAL(42,2)`), and MySQL added `DEFAULT '0'` to the primary key column because it was declared NOT NULL by the key.

### CREATE TABLE ... LIKE

`LIKE` copies a table's column definitions. In PostgreSQL you choose what else to copy with `INCLUDING`/`EXCLUDING` `COMMENTS`, `COMPRESSION`, `CONSTRAINTS` (CHECK), `DEFAULTS`, `GENERATED`, `IDENTITY`, `INDEXES` (including primary/unique), `STATISTICS`, `STORAGE`, or `ALL`. NOT NULL constraints are always copied; foreign keys never are.

```sql
CREATE TABLE orders_bare (LIKE orders);
CREATE TABLE orders_full (LIKE orders INCLUDING ALL);
SELECT c.relname, con.contype, count(*)
FROM pg_constraint con JOIN pg_class c ON c.oid = con.conrelid
WHERE c.relname IN ('orders', 'orders_bare', 'orders_full')
GROUP BY 1, 2 ORDER BY 1, 2;
```

```text
CREATE TABLE
CREATE TABLE
   relname   | contype | count 
-------------+---------+-------
 orders      | c       |     4
 orders      | f       |     1
 orders      | n       |     8
 orders      | p       |     2
 orders_bare | n       |     4
 orders_full | c       |     2
 orders_full | n       |     4
 orders_full | p       |     1
(8 rows)
```

`contype`: `c` check, `f` foreign key, `n` not null, `p` primary key. The full copy has everything except the foreign key to `customers`. With `INCLUDING IDENTITY` the copy gets its *own* new sequence.

MySQL's `CREATE TABLE new LIKE old` copies columns, indexes, CHECK constraints and defaults, but not foreign keys. SQLite has no `LIKE`; read the original DDL from `sqlite_schema` instead (section 21).

## 16. Surrogate keys: identity, serial, sequences, AUTO_INCREMENT, rowid

| | PostgreSQL | MySQL / MariaDB | SQLite | SQL Server / Oracle |
|---|---|---|---|---|
| Standard identity column | `GENERATED { ALWAYS \| BY DEFAULT } AS IDENTITY` | not supported | not supported | `IDENTITY(1,1)` (SQL Server); `GENERATED ... AS IDENTITY` (Oracle 12c+) |
| Legacy shorthand | `serial`, `bigserial` | `AUTO_INCREMENT` | `INTEGER PRIMARY KEY` (rowid alias), optionally `AUTOINCREMENT` | |
| Stand-alone sequence | `CREATE SEQUENCE` | MariaDB only (`CREATE SEQUENCE`, 10.3+) | none | `CREATE SEQUENCE` |
| Value of last insert | `RETURNING id`, `currval()`, `lastval()` | `LAST_INSERT_ID()` | `RETURNING`, `last_insert_rowid()` | `OUTPUT`, `SCOPE_IDENTITY()` / `RETURNING INTO` |

### Identity columns (PostgreSQL, SQL standard)

An identity column is backed by an internal sequence owned by the column. `ALWAYS` rejects explicit values unless the statement says `OVERRIDING SYSTEM VALUE`; `BY DEFAULT` uses the sequence only when no value is given.

```sql
CREATE TABLE ident_always  (id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY, v text);
CREATE TABLE ident_default (id integer GENERATED BY DEFAULT AS IDENTITY (START WITH 100 INCREMENT BY 10) PRIMARY KEY, v text);

INSERT INTO ident_always (v) VALUES ('a');
INSERT INTO ident_always (id, v) VALUES (42, 'explicit');
INSERT INTO ident_always (id, v) OVERRIDING SYSTEM VALUE VALUES (42, 'explicit');

INSERT INTO ident_default (v) VALUES ('x'), ('y');
INSERT INTO ident_default (id, v) VALUES (120, 'manual');
INSERT INTO ident_default (v) VALUES ('z');
SELECT * FROM ident_default;
```

```text
CREATE TABLE
CREATE TABLE
INSERT 0 1
ERROR:  cannot insert a non-DEFAULT value into column "id"
DETAIL:  Column "id" is an identity column defined as GENERATED ALWAYS.
HINT:  Use OVERRIDING SYSTEM VALUE to override.
INSERT 0 1
INSERT 0 2
INSERT 0 1
ERROR:  duplicate key value violates unique constraint "ident_default_pkey"
DETAIL:  Key (id)=(120) already exists.
 id  |   v    
-----+--------
 100 | x
 110 | y
 120 | manual
(3 rows)
```

The sequence generated 100 and 110, then `120` was inserted by hand, and the next generated value is also 120. That error is the main danger of `BY DEFAULT` (and of `serial`): manually inserted values are not known to the sequence, which later generates the same value. After loading data with explicit IDs, move the sequence past the maximum:

```sql
SELECT setval(pg_get_serial_sequence('ident_default', 'id'), (SELECT max(id) FROM ident_default));
INSERT INTO ident_default (v) VALUES ('z') RETURNING id;
ALTER TABLE ident_always ALTER COLUMN id RESTART WITH 1000;
INSERT INTO ident_always (v) VALUES ('b') RETURNING id;
```

```text
 setval 
--------
    120
(1 row)

 id  
-----
 130
(1 row)

INSERT 0 1
ALTER TABLE
  id  
------
 1000
(1 row)

INSERT 0 1
```

`pg_get_serial_sequence()` finds the sequence behind an identity or serial column. `ALTER COLUMN ... RESTART`, `SET INCREMENT BY`, `SET GENERATED BY DEFAULT`, `DROP IDENTITY` change identity properties. The shop tables use `GENERATED ALWAYS AS IDENTITY`, which is why copying `orders` rows with their IDs needs `OVERRIDING SYSTEM VALUE`.

### serial: the legacy way

`serial` is not a type but a macro: it creates a sequence, sets the column default to `nextval('seq')`, adds NOT NULL and makes the sequence "owned by" the column. Compared with identity columns, it permits explicit values silently, its sequence has separate permissions (an `INSERT` grant on the table is not enough; the user also needs `USAGE` on the sequence), and `CREATE TABLE ... (LIKE ...)` copies the default so both tables share one sequence. Prefer identity columns in new schemas.

```sql
CREATE TABLE legacy_serial (id serial PRIMARY KEY, v text);
\d legacy_serial
CREATE TABLE legacy_copy (LIKE legacy_serial INCLUDING DEFAULTS);
INSERT INTO legacy_serial (v) VALUES ('a');
INSERT INTO legacy_copy (v) VALUES ('b');
INSERT INTO legacy_serial (v) VALUES ('c');
SELECT 'serial' AS t, * FROM legacy_serial UNION ALL SELECT 'copy', * FROM legacy_copy ORDER BY id;
```

```text
CREATE TABLE
                            Table "public.legacy_serial"
 Column |  Type   | Collation | Nullable |                  Default                  
--------+---------+-----------+----------+-------------------------------------------
 id     | integer |           | not null | nextval('legacy_serial_id_seq'::regclass)
 v      | text    |           |          | 
Indexes:
    "legacy_serial_pkey" PRIMARY KEY, btree (id)

CREATE TABLE
INSERT 0 1
INSERT 0 1
INSERT 0 1
   t    | id | v 
--------+----+---
 serial |  1 | a
 copy   |  2 | b
 serial |  3 | c
(3 rows)
```

### Sequences

A sequence is a standalone counter object. `nextval()` is atomic and never blocks other sessions, and for that reason it is **non-transactional**: a value taken in a transaction that later rolls back is not returned. Gaps are normal (rollbacks, failed inserts, cached values lost on a crash or restart) and you must never assume IDs are contiguous or reflect insertion order exactly across sessions.

```sql
CREATE SEQUENCE invoice_no_seq AS integer START WITH 1 INCREMENT BY 1 MINVALUE 1 MAXVALUE 999999 NO CYCLE CACHE 1;
SELECT nextval('invoice_no_seq') AS first, nextval('invoice_no_seq') AS second;
BEGIN;
SELECT nextval('invoice_no_seq') AS in_rolled_back_tx;
ROLLBACK;
SELECT nextval('invoice_no_seq') AS after_rollback, currval('invoice_no_seq') AS curr;
SELECT setval('invoice_no_seq', 500, false);       -- next nextval returns 500
SELECT nextval('invoice_no_seq');
SELECT last_value, is_called FROM invoice_no_seq;
```

```text
CREATE SEQUENCE
 first | second 
-------+--------
     1 |      2
(1 row)

BEGIN
 in_rolled_back_tx 
-------------------
                 3
(1 row)

ROLLBACK
 after_rollback | curr 
----------------+------
              4 |    4
(1 row)

 setval 
--------
    500
(1 row)

 nextval 
---------
     500
(1 row)

 last_value | is_called 
------------+-----------
        500 | t
(1 row)
```

`currval()` returns the value most recently obtained by *this session* (an error if `nextval` was never called in the session); `lastval()` does the same for whichever sequence was used last. `setval(seq, n, false)` means "the next value is n". `CACHE n` lets each session pre-allocate n values for speed, at the cost of larger gaps and non-monotonic values across sessions. If a business process needs gap-free numbering (some invoice laws require it), a sequence is the wrong tool: use a counter row updated in the same transaction (`UPDATE counter SET n = n + 1 RETURNING n`), accepting that it serialises concurrent inserts. See [Transactions](11-transactions-concurrency-and-locking.md).

A sequence can be shared by several tables as a default (`DEFAULT nextval('invoice_no_seq')`), which identity columns cannot do. Exhausting it is an error:

```sql
CREATE SEQUENCE tiny_seq MAXVALUE 2;
SELECT nextval('tiny_seq'), nextval('tiny_seq'), nextval('tiny_seq');
```

```text
CREATE SEQUENCE
ERROR:  nextval: reached maximum value of sequence "tiny_seq" (2)
```

MariaDB supports `CREATE SEQUENCE` with the same semantics (`NEXT VALUE FOR seq` or `nextval(seq)`); MySQL does not have sequences.

### MySQL AUTO_INCREMENT

`AUTO_INCREMENT` requires the column to be indexed (normally the primary key), and only one per table. Inserting `NULL` or `0` (unless `NO_AUTO_VALUE_ON_ZERO` is set) generates a value; inserting an explicit larger value moves the counter forward automatically, so the collision problem of PostgreSQL's `BY DEFAULT` does not arise. Since MySQL 8.0 the counter is persisted across restarts (before 8.0 it was recomputed as `max(id) + 1` at startup, which could reuse deleted IDs).

MySQL 8.4:

```sql
CREATE TABLE ai_demo (id INT AUTO_INCREMENT PRIMARY KEY, v VARCHAR(10));
INSERT INTO ai_demo (v) VALUES ('a');
INSERT INTO ai_demo (id, v) VALUES (10, 'explicit');
INSERT INTO ai_demo (v) VALUES ('b');
INSERT INTO ai_demo (id, v) VALUES (NULL, 'null'), (0, 'zero');
SELECT LAST_INSERT_ID();
SELECT * FROM ai_demo;
SELECT AUTO_INCREMENT FROM information_schema.tables WHERE table_schema = 'g02' AND table_name = 'ai_demo';
```

```text
+------------------+
| LAST_INSERT_ID() |
+------------------+
|               12 |
+------------------+
+----+----------+
| id | v        |
+----+----------+
|  1 | a        |
| 10 | explicit |
| 11 | b        |
| 12 | null     |
| 13 | zero     |
+----+----------+
+----------------+
| AUTO_INCREMENT |
+----------------+
|             14 |
+----------------+
```

`LAST_INSERT_ID()` returns the *first* ID generated by the most recent multi-row INSERT in this connection, not the last. `information_schema.tables.AUTO_INCREMENT` may be cached (see `information_schema_stats_expiry`). Failed inserts and `INSERT IGNORE`/`ON DUPLICATE KEY UPDATE` also consume values (with the default `innodb_autoinc_lock_mode = 2`), so gaps exist here too.

### SQLite rowid, INTEGER PRIMARY KEY and AUTOINCREMENT

Every ordinary SQLite table has a hidden 64-bit signed `rowid`, the key of the table's btree. A column declared exactly `INTEGER PRIMARY KEY` becomes an alias for it: inserting NULL generates `max(rowid) + 1`. Adding `AUTOINCREMENT` changes the algorithm to "never reuse a value, even of deleted rows", tracked in the `sqlite_sequence` table, at a small cost. Without it, deleting the row with the largest ID lets the next insert reuse that ID.

SQLite 3.55:

```sql
CREATE TABLE plain_pk (id INTEGER PRIMARY KEY, v TEXT);
CREATE TABLE auto_pk  (id INTEGER PRIMARY KEY AUTOINCREMENT, v TEXT);
INSERT INTO plain_pk (v) VALUES ('a'), ('b'), ('c');
INSERT INTO auto_pk  (v) VALUES ('a'), ('b'), ('c');
DELETE FROM plain_pk WHERE id = 3;
DELETE FROM auto_pk  WHERE id = 3;
INSERT INTO plain_pk (v) VALUES ('d');
INSERT INTO auto_pk  (v) VALUES ('d');
SELECT 'plain' AS t, id, v FROM plain_pk UNION ALL SELECT 'auto', id, v FROM auto_pk;
SELECT * FROM sqlite_sequence WHERE name = 'auto_pk';
SELECT rowid, _rowid_, oid, name FROM categories ORDER BY rowid LIMIT 2;
```

```text
╭───────┬────┬───╮
│   t   │ id │ v │
╞═══════╪════╪═══╡
│ plain │  1 │ a │
│ plain │  2 │ b │
│ plain │  3 │ d │
│ auto  │  1 │ a │
│ auto  │  2 │ b │
│ auto  │  4 │ d │
╰───────┴────┴───╯
╭─────────┬─────╮
│  name   │ seq │
╞═════════╪═════╡
│ auto_pk │   4 │
╰─────────┴─────╯
╭─────────────┬─────────────┬─────────────┬─────────────╮
│ category_id │ category_id │ category_id │    name     │
╞═════════════╪═════════════╪═════════════╪═════════════╡
│           1 │           1 │           1 │ Electronics │
│           2 │           2 │           2 │ Computers   │
╰─────────────┴─────────────┴─────────────┴─────────────╯
```

`rowid`, `_rowid_` and `oid` are three names for the same hidden column (unless a real column has that name). In `categories`, `category_id` is declared `INTEGER PRIMARY KEY`, so all three are aliases of it, which is why the shell labels them `category_id`. In a table declared `id INT PRIMARY KEY` (note `INT`, not `INTEGER`), `id` is an ordinary column with a separate unique index, and the rowid is hidden; `VACUUM` may renumber the hidden rowids of tables without an alias, so never store them as references.

## 17. Defaults and generated columns

### DEFAULT

A default is used when an `INSERT` omits the column or says `DEFAULT` explicitly. It can be a constant or an expression (functions such as `now()`, `uuidv7()`, `nextval()`, `current_user`); in PostgreSQL it cannot reference other columns or subqueries. An explicit NULL is *not* replaced by the default.

```sql
CREATE TABLE default_demo (
    id          integer GENERATED ALWAYS AS IDENTITY,
    status      text        NOT NULL DEFAULT 'pending',
    created_at  timestamptz NOT NULL DEFAULT now(),
    created_by  text        NOT NULL DEFAULT current_user,
    priority    integer     DEFAULT 3,
    tags        text[]      NOT NULL DEFAULT '{}'
);
INSERT INTO default_demo DEFAULT VALUES;
INSERT INTO default_demo (status, priority) VALUES (DEFAULT, NULL);
INSERT INTO default_demo (status) VALUES (NULL);
SELECT id, status, created_by, priority, tags FROM default_demo;
ALTER TABLE default_demo ALTER COLUMN priority SET DEFAULT 5;
SELECT column_name, column_default FROM information_schema.columns
WHERE table_name = 'default_demo' ORDER BY ordinal_position;
```

```text
CREATE TABLE
INSERT 0 1
INSERT 0 1
ERROR:  null value in column "status" of relation "default_demo" violates not-null constraint
DETAIL:  Failing row contains (3, null, 2026-12-13 22:00:01.49449+00, postgres, 3, {}).
 id | status  | created_by | priority | tags 
----+---------+------------+----------+------
  1 | pending | postgres   |        3 | {}
  2 | pending | postgres   |   (null) | {}
(2 rows)

ALTER TABLE
 column_name | column_default  
-------------+-----------------
 id          | (null)
 status      | 'pending'::text
 created_at  | now()
 created_by  | CURRENT_USER
 priority    | 5
 tags        | '{}'::text[]
(6 rows)
```

Changing a default affects only future inserts. In MySQL, defaults that are expressions must be written in parentheses (`DEFAULT (UUID())`, 8.0.13+), except `CURRENT_TIMESTAMP` for `DATETIME`/`TIMESTAMP`. MySQL also has the unique `ON UPDATE CURRENT_TIMESTAMP` column attribute, which refreshes a timestamp on every update; PostgreSQL needs a trigger for that (see [Triggers](12-views-functions-procedures-and-triggers.md)).

MySQL 8.4:

```sql
CREATE TABLE default_demo (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    status      VARCHAR(20) NOT NULL DEFAULT 'pending',
    token       CHAR(36)    NOT NULL DEFAULT (UUID()),
    created_at  DATETIME    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at  DATETIME    NULL DEFAULT NULL ON UPDATE CURRENT_TIMESTAMP,
    notes       TEXT        DEFAULT ('')
);
INSERT INTO default_demo () VALUES ();
UPDATE default_demo SET status = 'paid' WHERE id = 1;
SELECT id, status, LENGTH(token) AS token_len, updated_at IS NOT NULL AS updated_set, notes = '' AS empty_notes FROM default_demo;
INSERT INTO default_demo (status) VALUES (NULL);
```

```text
+----+--------+-----------+-------------+-------------+
| id | status | token_len | updated_set | empty_notes |
+----+--------+-----------+-------------+-------------+
|  1 | paid   |        36 |           1 |           1 |
+----+--------+-----------+-------------+-------------+
ERROR 1048 (23000) at line 12: Column 'status' cannot be null
```

### Generated (computed) columns

A generated column is computed from other columns of the same row. **Stored** generated columns are computed on write and occupy space; **virtual** ones are computed on read. PostgreSQL 18 added virtual generated columns and made `VIRTUAL` the default when neither keyword is given.

| | PostgreSQL 19 | MySQL 8.4 | MariaDB 11.4 | SQLite 3.55 |
|---|---|---|---|---|
| Syntax | `GENERATED ALWAYS AS (expr) [STORED \| VIRTUAL]` | `[GENERATED ALWAYS] AS (expr) [VIRTUAL \| STORED]` | same as MySQL (also `PERSISTENT`) | `[GENERATED ALWAYS] AS (expr) [VIRTUAL \| STORED]` |
| Default kind | VIRTUAL | VIRTUAL | VIRTUAL | VIRTUAL |
| Index on it | STORED only (index the expression instead for virtual) | both (secondary index on virtual) | both | both |
| Add with ALTER TABLE | STORED rewrites the table; VIRTUAL is instant | VIRTUAL is instant; STORED copies | similar | VIRTUAL only |

The expression must be deterministic (`IMMUTABLE` functions in PostgreSQL) and can only reference columns of the same row; it cannot reference other generated columns in PostgreSQL. You cannot write to a generated column (`DEFAULT` is the only accepted value in `INSERT`/`UPDATE`).

```sql
CREATE TABLE line_calc (
    order_id    integer,
    product_id  integer,
    quantity    integer       NOT NULL,
    unit_price  numeric(10,2) NOT NULL,
    line_total  numeric(12,2) GENERATED ALWAYS AS (quantity * unit_price) STORED,
    vat         numeric(12,2) GENERATED ALWAYS AS (round(quantity * unit_price * 0.22, 2)) VIRTUAL,
    PRIMARY KEY (order_id, product_id)
);
INSERT INTO line_calc (order_id, product_id, quantity, unit_price)
SELECT order_id, product_id, quantity, unit_price FROM order_items WHERE order_id = 7;
SELECT * FROM line_calc;
UPDATE line_calc SET quantity = 3 WHERE product_id = 4 RETURNING line_total, vat;
INSERT INTO line_calc (order_id, product_id, quantity, unit_price, line_total) VALUES (7, 99, 1, 1, 1);
CREATE TABLE bad_gen (ts timestamptz, d date GENERATED ALWAYS AS (ts::date) STORED);
\d line_calc
```

```text
CREATE TABLE
INSERT 0 3
 order_id | product_id | quantity | unit_price | line_total |  vat   
----------+------------+----------+------------+------------+--------
        7 |          1 |        1 |    1249.00 |    1249.00 | 274.78
        7 |          7 |        1 |     239.00 |     239.00 |  52.58
        7 |          4 |        2 |      29.90 |      59.80 |  13.16
(3 rows)

 line_total |  vat  
------------+-------
      89.70 | 19.73
(1 row)

UPDATE 1
ERROR:  cannot insert a non-DEFAULT value into column "line_total"
DETAIL:  Column "line_total" is a generated column.
ERROR:  generation expression is not immutable
                                                 Table "public.line_calc"
   Column   |     Type      | Collation | Nullable |                                Default                                
------------+---------------+-----------+----------+-----------------------------------------------------------------------
 order_id   | integer       |           | not null | 
 product_id | integer       |           | not null | 
 quantity   | integer       |           | not null | 
 unit_price | numeric(10,2) |           | not null | 
 line_total | numeric(12,2) |           |          | generated always as ((quantity::numeric * unit_price)) stored
 vat        | numeric(12,2) |           |          | generated always as (round(quantity::numeric * unit_price * 0.22, 2))
Indexes:
    "line_calc_pkey" PRIMARY KEY, btree (order_id, product_id)
```

The `bad_gen` error is instructive: casting `timestamptz` to `date` depends on the session time zone, so it is not immutable. Use `(ts AT TIME ZONE 'UTC')::date` instead.

Virtual or stored? Stored costs disk and write time but reads are free and can be indexed; virtual costs CPU at every read. Use stored for expensive expressions you filter on, virtual for cheap derived values. In PostgreSQL, virtual generated columns also cannot use user-defined types or functions (as of 18/19).

MySQL 8.4, generated column with an index on a virtual column:

```sql
CREATE TABLE customer_email (
    customer_id INT PRIMARY KEY,
    email       VARCHAR(255) NOT NULL,
    domain      VARCHAR(255) AS (SUBSTRING_INDEX(email, '@', -1)) VIRTUAL,
    INDEX (domain)
);
INSERT INTO customer_email (customer_id, email) SELECT customer_id, email FROM customers WHERE customer_id <= 3;
SELECT customer_id, email, domain FROM customer_email;
INSERT INTO customer_email VALUES (99, 'x@y.z', 'y.z');
```

```text
+-------------+--------------------+-------------+
| customer_id | email              | domain      |
+-------------+--------------------+-------------+
|           1 | alice@example.com  | example.com |
|           2 | bruno@example.com  | example.com |
|           3 | chiara@example.com | example.com |
+-------------+--------------------+-------------+
ERROR 3105 (HY000) at line 9: The value specified for generated column 'domain' in table 'customer_email' is not allowed.
```

## 18. Constraints in depth

Constraints are declarative rules the database enforces on every write, from every application, forever. They are the cheapest bug detection you will ever get, and the planner can use some of them (NOT NULL, unique, foreign keys) to simplify queries. This section demonstrates each kind with the real error it produces.

### Naming constraints

Every constraint has a name; if you do not give one, the engine invents it. The name appears in error messages, which applications sometimes parse to produce user-facing errors, and you need it to drop or alter the constraint, so explicit, conventional names are worth the typing.

| Engine | Generated name examples |
|---|---|
| PostgreSQL | `orders_pkey`, `customers_email_key`, `orders_customer_id_fkey`, `products_price_check`, `orders_check` (multi-column check), `orders_status_not_null` |
| MySQL | `PRIMARY`, `email` (unique index named after the column), `orders_ibfk_1`, `orders_chk_1` |
| SQLite | `sqlite_autoindex_customers_1` (for the index); CHECK/FK constraints are unnamed unless you name them |

A common convention is `table_columns_suffix` with suffixes `pk`, `key`/`uq`, `fk`, `ck`, `ex`, matching PostgreSQL's style. Names of constraints that create indexes (primary key, unique, exclusion) must be unique within the schema in PostgreSQL, because the index gets the same name.

```sql
SELECT conname, contype, pg_get_constraintdef(oid) AS definition
FROM pg_constraint WHERE conrelid = 'orders'::regclass ORDER BY contype, conname;
```

```text
           conname           | contype |                                                      definition                                                      
-----------------------------+---------+----------------------------------------------------------------------------------------------------------------------
 orders_check                | c       | CHECK (((shipped_at IS NULL) OR (shipped_at >= ordered_at)))
 orders_status_check         | c       | CHECK ((status = ANY (ARRAY['pending'::text, 'paid'::text, 'shipped'::text, 'delivered'::text, 'cancelled'::text])))
 orders_customer_id_fkey     | f       | FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
 orders_customer_id_not_null | n       | NOT NULL customer_id
 orders_order_id_not_null    | n       | NOT NULL order_id
 orders_ordered_at_not_null  | n       | NOT NULL ordered_at
 orders_status_not_null      | n       | NOT NULL status
 orders_pkey                 | p       | PRIMARY KEY (order_id)
(8 rows)
```

PostgreSQL 18+ also records NOT NULL constraints in `pg_constraint` (type `n`), with names such as `orders_status_not_null`.

### NOT NULL

```sql
INSERT INTO customers (name, email, country) VALUES ('No Email', NULL, 'IT');
```

```text
ERROR:  null value in column "email" of relation "customers" violates not-null constraint
DETAIL:  Failing row contains (11, No Email, null, IT, null, 2026-12-13 22:00:02.129686+00).
```

The error shows the failing row, which is invaluable when a bulk load fails. Design advice: make every column `NOT NULL` unless "unknown/not applicable" is a real state, because NULLs complicate every query that touches the column (three-valued logic, `NOT IN` with NULLs, aggregates skipping them; see [Fundamentals](01-fundamentals-and-select.md)).

MySQL 8.4 (strict mode):

```sql
INSERT INTO customers (name, email, country) VALUES ('No Email', NULL, 'IT');
INSERT INTO customers (name, country) VALUES ('No Email', 'IT');
```

```text
ERROR 1048 (23000) at line 1: Column 'email' cannot be null
ERROR 1364 (HY000) at line 2: Field 'email' doesn't have a default value
```

The second statement fails with a different error: omitting a NOT NULL column without a default is error 1364 in strict mode; without strict mode MySQL would insert the "implicit default" (`''` for strings, `0` for numbers) and only warn.

SQLite has a historical bug kept for compatibility: in an ordinary (non-STRICT, rowid) table, `PRIMARY KEY` columns other than `INTEGER PRIMARY KEY` **allow NULL**, and multiple NULLs at that. Declare them `NOT NULL` explicitly, or use STRICT or WITHOUT ROWID tables:

SQLite 3.55:

```sql
CREATE TABLE pk_null (code TEXT PRIMARY KEY, label TEXT);
INSERT INTO pk_null VALUES (NULL, 'first'), (NULL, 'second');
SELECT count(*) AS rows_with_null_pk FROM pk_null WHERE code IS NULL;
CREATE TABLE pk_null_strict (code TEXT PRIMARY KEY, label TEXT) STRICT;
INSERT INTO pk_null_strict VALUES (NULL, 'first');
```

```text
╭───────────────────╮
│ rows_with_null_pk │
╞═══════════════════╡
│                 2 │
╰───────────────────╯
Error near line 5: NOT NULL constraint failed: pk_null_strict.code
```

### CHECK

A CHECK constraint is a boolean expression over the columns of one row. The row is rejected only if the expression is **false**; NULL (unknown) passes. That is why `CHECK (price >= 0)` does not reject a NULL price; combine with NOT NULL when needed.

```sql
UPDATE products SET price = -1 WHERE product_id = 1;
UPDATE orders SET shipped_at = ordered_at - interval '1 day' WHERE order_id = 1;
INSERT INTO orders (customer_id, status, ordered_at) VALUES (1, 'lost', now());
CREATE TABLE check_null (qty integer CHECK (qty > 0));
INSERT INTO check_null VALUES (NULL);
SELECT * FROM check_null;
```

```text
ERROR:  new row for relation "products" violates check constraint "products_price_check"
DETAIL:  Failing row contains (1, LAP-001, UltraBook 14, 3, -1.00, 12, {"brand": "Nimbus", "color": "silver", "ram_gb": 16}, f).
ERROR:  new row for relation "orders" violates check constraint "orders_check"
DETAIL:  Failing row contains (1, 1, delivered, 2026-01-05 10:12:00+00, 2026-01-04 10:12:00+00).
ERROR:  new row for relation "orders" violates check constraint "orders_status_check"
DETAIL:  Failing row contains (19, 1, lost, 2026-12-13 22:00:02.298694+00, null).
CREATE TABLE
INSERT 0 1
  qty   
--------
 (null)
(1 row)
```

Column constraints and table constraints are equivalent; a column constraint may reference other columns in PostgreSQL, but a table constraint states the intent better. Useful patterns:

```sql
CREATE TABLE shipment (
    shipment_id   integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id      integer NOT NULL REFERENCES orders,
    carrier       text,
    tracking_no   text,
    weight_kg     numeric(8,3),
    shipped_at    timestamptz,
    delivered_at  timestamptz,
    CONSTRAINT shipment_tracking_needs_carrier_ck
        CHECK (tracking_no IS NULL OR carrier IS NOT NULL),
    CONSTRAINT shipment_dates_ck
        CHECK (delivered_at >= shipped_at),
    CONSTRAINT shipment_weight_ck
        CHECK (weight_kg > 0 AND weight_kg < 1000),
    CONSTRAINT shipment_carrier_ck
        CHECK (carrier IN ('DHL', 'UPS', 'Poste')),
    CONSTRAINT shipment_tracking_format_ck
        CHECK (tracking_no ~ '^[A-Z0-9]{8,20}$')
);
INSERT INTO shipment (order_id, carrier, tracking_no) VALUES (1, NULL, 'AB12345678');
INSERT INTO shipment (order_id, carrier, tracking_no) VALUES (1, 'DHL', 'ab-1');
INSERT INTO shipment (order_id, carrier, tracking_no, weight_kg) VALUES (1, 'DHL', 'AB12345678', 2.5);
SELECT shipment_id, carrier, tracking_no, weight_kg FROM shipment;
```

```text
CREATE TABLE
ERROR:  new row for relation "shipment" violates check constraint "shipment_tracking_needs_carrier_ck"
DETAIL:  Failing row contains (1, 1, null, AB12345678, null, null, null).
ERROR:  new row for relation "shipment" violates check constraint "shipment_tracking_format_ck"
DETAIL:  Failing row contains (2, 1, DHL, ab-1, null, null, null).
INSERT 0 1
 shipment_id | carrier | tracking_no | weight_kg 
-------------+---------+-------------+-----------
           3 | DHL     | AB12345678  |     2.500
(1 row)
```

Rules and limitations:

- A CHECK must be deterministic and can only see the current row. It cannot query other tables (PostgreSQL rejects subqueries in CHECK); for cross-row or cross-table rules use foreign keys, exclusion constraints, unique indexes, or triggers. Calling a user function that reads other tables "works" but is not re-checked when the *other* table changes, so the rule silently decays.
- PostgreSQL evaluates a CHECK constraint for each row as it is inserted or updated; CHECK constraints cannot be deferred.
- In PostgreSQL 18+, a CHECK (and a foreign key) may be declared `NOT ENFORCED`: it is recorded as documentation, never checked, and can later be switched with `ALTER TABLE ... ALTER CONSTRAINT name ENFORCED` (which validates existing rows). MySQL has had `[NOT] ENFORCED` for CHECK since 8.0.16.
- `NO INHERIT` (PostgreSQL) keeps a check from being inherited by child tables.

MySQL enforces CHECK constraints since 8.0.16 (earlier versions parsed and ignored them, a common source of surprise when reading old schemas):

MySQL 8.4:

```sql
UPDATE products SET price = -1 WHERE product_id = 1;
CREATE TABLE ck_demo (qty INT, CONSTRAINT ck_demo_qty_ck CHECK (qty > 0) NOT ENFORCED);
INSERT INTO ck_demo VALUES (-5);
ALTER TABLE ck_demo ALTER CHECK ck_demo_qty_ck ENFORCED;
CREATE TABLE ck_bad (d DATETIME CHECK (d < NOW()));
```

```text
ERROR 3819 (HY000) at line 1: Check constraint 'products_chk_1' is violated.
ERROR 3819 (HY000) at line 4: Check constraint 'ck_demo_qty_ck' is violated.
ERROR 3814 (HY000) at line 5: An expression of a check constraint 'ck_bad_chk_1' contains disallowed function: now.
```

MySQL also rejects non-deterministic functions such as `NOW()` in CHECK constraints; PostgreSQL does not stop you from writing `CHECK (d < now())`, but such a check is only evaluated when the row is written, so it means "was in the past when inserted", and dump/restore can fail when it is re-checked.

### UNIQUE, and how NULLs behave

A unique constraint guarantees no two rows have equal values in the listed columns. It is implemented by a unique index (in all four engines). The standard (and PostgreSQL, MySQL, SQLite, Oracle for multi-column keys) treats NULLs as **distinct**, so any number of rows may have NULL in a unique column. SQL Server is the exception: it allows only one NULL.

```sql
INSERT INTO customers (name, email, country) VALUES ('Alice Again', 'alice@example.com', 'FR');
CREATE TABLE coupon (
    code        text NOT NULL,
    customer_id integer REFERENCES customers,
    CONSTRAINT coupon_code_customer_key UNIQUE (code, customer_id)
);
INSERT INTO coupon VALUES ('WELCOME', 1), ('WELCOME', NULL), ('WELCOME', NULL);
INSERT INTO coupon VALUES ('WELCOME', 1);
SELECT * FROM coupon;
```

```text
ERROR:  duplicate key value violates unique constraint "customers_email_key"
DETAIL:  Key (email)=(alice@example.com) already exists.
CREATE TABLE
INSERT 0 3
ERROR:  duplicate key value violates unique constraint "coupon_code_customer_key"
DETAIL:  Key (code, customer_id)=(WELCOME, 1) already exists.
  code   | customer_id 
---------+-------------
 WELCOME |           1
 WELCOME |      (null)
 WELCOME |      (null)
(3 rows)
```

Two "generic" coupons with `customer_id` NULL were accepted, which is probably not the intent. PostgreSQL 15+ offers `NULLS NOT DISTINCT` (SQL:2023 feature F292):

```sql
CREATE TABLE coupon2 (
    code        text NOT NULL,
    customer_id integer REFERENCES customers,
    CONSTRAINT coupon2_code_customer_key UNIQUE NULLS NOT DISTINCT (code, customer_id)
);
INSERT INTO coupon2 VALUES ('WELCOME', 1), ('WELCOME', NULL);
INSERT INTO coupon2 VALUES ('WELCOME', NULL);
```

```text
CREATE TABLE
INSERT 0 2
ERROR:  duplicate key value violates unique constraint "coupon2_code_customer_key"
DETAIL:  Key (code, customer_id)=(WELCOME, null) already exists.
```

Portable alternatives: a partial unique index (PostgreSQL, SQLite), or a generated column that maps NULL to a sentinel (MySQL, which has neither partial indexes nor `NULLS NOT DISTINCT`):

```sql
CREATE UNIQUE INDEX coupon_generic_code_uq ON coupon (code) WHERE customer_id IS NULL;
DELETE FROM coupon WHERE ctid IN (SELECT ctid FROM coupon WHERE customer_id IS NULL LIMIT 1);
CREATE UNIQUE INDEX coupon_generic_code_uq ON coupon (code) WHERE customer_id IS NULL;
INSERT INTO coupon VALUES ('WELCOME', NULL);
```

```text
ERROR:  could not create unique index "coupon_generic_code_uq"
DETAIL:  Key (code)=(WELCOME) is duplicated.
DELETE 1
CREATE INDEX
ERROR:  duplicate key value violates unique constraint "coupon_generic_code_uq"
DETAIL:  Key (code)=(WELCOME) already exists.
```

The first `CREATE UNIQUE INDEX` failed because the existing data already violated it; building a unique index (or adding a unique constraint) always validates existing rows. Partial unique indexes also express rules like "at most one *active* price per product" or "one default address per customer" that no plain constraint can. A partial unique index is not a constraint, though: it cannot be the target of a foreign key, and in PostgreSQL `ON CONFLICT` must repeat its `WHERE` clause to use it.

MySQL 8.4:

```sql
CREATE TABLE coupon (
    code        VARCHAR(20) NOT NULL,
    customer_id INT NULL,
    customer_key INT AS (COALESCE(customer_id, 0)) STORED,
    UNIQUE KEY coupon_code_customer_uq (code, customer_key)
);
INSERT INTO coupon (code, customer_id) VALUES ('WELCOME', 1), ('WELCOME', NULL);
INSERT INTO coupon (code, customer_id) VALUES ('WELCOME', NULL);
```

```text
ERROR 1062 (23000) at line 8: Duplicate entry 'WELCOME-0' for key 'coupon.coupon_code_customer_uq'
```

Other UNIQUE details:

- In PostgreSQL a unique constraint and a unique index are enforced identically; prefer the constraint (`ALTER TABLE ... ADD CONSTRAINT ... UNIQUE`) for documentation and because only constraints (and non-partial unique indexes) can be referenced by foreign keys. To build the index without blocking writes, create it with `CREATE UNIQUE INDEX CONCURRENTLY` first and then `ADD CONSTRAINT ... UNIQUE USING INDEX idx`.
- Uniqueness is checked row by row by default, which makes `UPDATE t SET pos = pos + 1` fail in the middle when positions are consecutive. Declare it `DEFERRABLE` to check at the end of the statement (see below).
- Case-insensitive uniqueness: see section 5 (collations) or use a unique index on `lower(email)`.
- `INCLUDE (col, ...)` adds non-key columns to the unique index for index-only scans (PostgreSQL 11+).

### PRIMARY KEY

A primary key is `UNIQUE` + `NOT NULL`, at most one per table, and the default target of foreign keys. Every table should have one: without it, duplicate rows cannot be told apart, logical replication cannot replicate updates and deletes (PostgreSQL needs a replica identity), and InnoDB invents a hidden 6-byte row ID to cluster on.

```sql
INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES (1, 1, 1, 1299.00);
INSERT INTO categories (category_id, name) VALUES (NULL, 'Toys');
ALTER TABLE order_items ADD PRIMARY KEY (order_id);
```

```text
ERROR:  duplicate key value violates unique constraint "order_items_pkey"
DETAIL:  Key (order_id, product_id)=(1, 1) already exists.
ERROR:  null value in column "category_id" of relation "categories" violates not-null constraint
DETAIL:  Failing row contains (null, Toys, null).
ERROR:  multiple primary keys for table "order_items" are not allowed
```

In InnoDB (MySQL/MariaDB) the primary key is the *clustered index*: rows are stored in primary-key order and every secondary index stores the primary key value. Hence a long primary key (such as a `VARCHAR(255)` or a random UUID string) makes every index larger and random keys cause page splits. In PostgreSQL the table is a heap and the primary key is an ordinary unique btree index; there is no clustering (the `CLUSTER` command reorders once, but the order is not maintained).

### FOREIGN KEY

A foreign key requires every non-NULL value of the referencing column(s) to exist in a primary key or unique constraint of the referenced table.

```sql
INSERT INTO orders (customer_id, status, ordered_at) VALUES (999, 'pending', now());
DELETE FROM customers WHERE customer_id = 1;
UPDATE categories SET category_id = 30 WHERE category_id = 3;
```

```text
ERROR:  insert or update on table "orders" violates foreign key constraint "orders_customer_id_fkey"
DETAIL:  Key (customer_id)=(999) is not present in table "customers".
ERROR:  update or delete on table "customers" violates foreign key constraint "orders_customer_id_fkey" on table "orders"
DETAIL:  Key (customer_id)=(1) is still referenced from table "orders".
ERROR:  update or delete on table "categories" violates foreign key constraint "products_category_id_fkey" on table "products"
DETAIL:  Key (category_id)=(3) is still referenced from table "products".
```

The referenced columns must have a unique constraint (or be the primary key); the referencing columns need not be indexed, but should be in almost all cases (see below).

```sql
CREATE TABLE fk_bad (product_name text REFERENCES products (name));
```

```text
ERROR:  there is no unique constraint matching given keys for referenced table "products"
```

#### Referential actions

`ON DELETE` and `ON UPDATE` choose what happens to referencing rows when the referenced row is deleted or its key changes:

| Action | Effect | Notes |
|---|---|---|
| `NO ACTION` (default) | Error if referencing rows exist, checked at the end of the statement (or at commit if deferred) | |
| `RESTRICT` | Error immediately, even if the constraint is deferrable | In MySQL, same as NO ACTION |
| `CASCADE` | Delete the referencing rows / update their key | Can cascade through several levels |
| `SET NULL [ (cols) ]` | Set the referencing columns to NULL | Column list: PostgreSQL 15+, for ON DELETE only |
| `SET DEFAULT [ (cols) ]` | Set them to their defaults (which must themselves exist in the parent) | InnoDB parses but rejects `SET DEFAULT` |

The shop uses `ON DELETE CASCADE` from `order_items` to `orders`: deleting an order deletes its lines, while deleting a product that was ever ordered is blocked (default `NO ACTION`). Demonstrated inside a transaction that is rolled back, so the sample data stays intact:

```sql
BEGIN;
SELECT count(*) AS lines_of_order_4 FROM order_items WHERE order_id = 4;
DELETE FROM orders WHERE order_id = 4;
SELECT count(*) AS lines_after_delete FROM order_items WHERE order_id = 4;
ROLLBACK;
```

```text
BEGIN
 lines_of_order_4 
------------------
                1
(1 row)

DELETE 1
 lines_after_delete 
--------------------
                  0
(1 row)

ROLLBACK
```

`SET NULL` and the composite `SET NULL (column)` variant, with a self-referencing table like `employees`:

```sql
CREATE TABLE team_member (
    member_id  integer PRIMARY KEY,
    name       text NOT NULL,
    mentor_id  integer REFERENCES team_member ON DELETE SET NULL ON UPDATE CASCADE
);
INSERT INTO team_member VALUES (1, 'Sofia', NULL), (2, 'Marco', 1), (3, 'Luca', 2);
DELETE FROM team_member WHERE member_id = 2;
UPDATE team_member SET member_id = 10 WHERE member_id = 1;
SELECT * FROM team_member ORDER BY member_id;
```

```text
CREATE TABLE
INSERT 0 3
DELETE 1
UPDATE 1
 member_id | name  | mentor_id 
-----------+-------+-----------
         3 | Luca  |    (null)
        10 | Sofia |    (null)
(2 rows)
```

Which action to pick: `CASCADE` for parts that cannot exist without their whole (order lines, the photos of a product listing); `NO ACTION`/`RESTRICT` for references to independent entities (an order's customer: deleting customers with orders should be a deliberate process); `SET NULL` for optional links (a mentor, an assigned employee). `ON UPDATE CASCADE` is rarely needed with surrogate keys, which never change.

#### MATCH SIMPLE and MATCH FULL

For multi-column foreign keys, `MATCH SIMPLE` (the default) skips the check if *any* referencing column is NULL; `MATCH FULL` requires either all columns NULL or none. (`MATCH PARTIAL` is in the standard but not implemented anywhere common.)

```sql
CREATE TABLE warehouse_bin (warehouse text, bin text, PRIMARY KEY (warehouse, bin));
INSERT INTO warehouse_bin VALUES ('MIL', 'A1');
CREATE TABLE stock_simple (sku text, warehouse text, bin text,
    FOREIGN KEY (warehouse, bin) REFERENCES warehouse_bin MATCH SIMPLE);
CREATE TABLE stock_full (sku text, warehouse text, bin text,
    FOREIGN KEY (warehouse, bin) REFERENCES warehouse_bin MATCH FULL);
INSERT INTO stock_simple VALUES ('LAP-001', 'XXX', NULL);
INSERT INTO stock_full   VALUES ('LAP-001', 'XXX', NULL);
INSERT INTO stock_full   VALUES ('LAP-001', NULL, NULL);
```

```text
CREATE TABLE
INSERT 0 1
CREATE TABLE
CREATE TABLE
INSERT 0 1
ERROR:  insert or update on table "stock_full" violates foreign key constraint "stock_full_warehouse_bin_fkey"
DETAIL:  MATCH FULL does not allow mixing of null and nonnull key values.
INSERT 0 1
```

With `MATCH SIMPLE`, the row referring to the non-existent warehouse `XXX` was accepted because `bin` was NULL. Either use `MATCH FULL` or make the columns NOT NULL.

#### Index the referencing columns

PostgreSQL automatically indexes the referenced (parent) side, because it must be unique, but **not** the referencing (child) side. Without an index on `order_items.product_id`, every delete or key update on `products` scans the whole `order_items` table, and the same scan happens for each cascaded row; it also makes joins slower. The shop creates `CREATE INDEX ON order_items (product_id)` for that reason (`order_id` is covered by the primary key, whose first column it is). MySQL InnoDB creates the index automatically if none exists. A query to find unindexed foreign keys in PostgreSQL:

```sql
SELECT c.conrelid::regclass AS child_table, c.conname,
       pg_get_constraintdef(c.oid) AS definition
FROM pg_constraint c
WHERE c.contype = 'f'
  AND NOT EXISTS (
      SELECT 1 FROM pg_index i
      WHERE i.indrelid = c.conrelid
        AND (i.indkey::int2[])[0:array_length(c.conkey, 1) - 1] @> c.conkey
  )
ORDER BY 1, 2;
```

```text
  child_table   |             conname             |                                           definition                                           
----------------+---------------------------------+------------------------------------------------------------------------------------------------
 categories     | categories_parent_id_fkey       | FOREIGN KEY (parent_id) REFERENCES categories(category_id)
 employees      | employees_manager_id_fkey       | FOREIGN KEY (manager_id) REFERENCES employees(employee_id)
 price_list     | price_list_product_id_fkey      | FOREIGN KEY (product_id) REFERENCES products(product_id)
 product_review | product_review_customer_fk      | FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
 shipment       | shipment_order_id_fkey          | FOREIGN KEY (order_id) REFERENCES orders(order_id)
 coupon         | coupon_customer_id_fkey         | FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
 coupon2        | coupon2_customer_id_fkey        | FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
 team_member    | team_member_mentor_id_fkey      | FOREIGN KEY (mentor_id) REFERENCES team_member(member_id) ON UPDATE CASCADE ON DELETE SET NULL
 stock_simple   | stock_simple_warehouse_bin_fkey | FOREIGN KEY (warehouse, bin) REFERENCES warehouse_bin(warehouse, bin)
 stock_full     | stock_full_warehouse_bin_fkey   | FOREIGN KEY (warehouse, bin) REFERENCES warehouse_bin(warehouse, bin) MATCH FULL
(10 rows)
```

Besides the tables created in this guide, it finds two in the shop schema itself: the self-references `categories.parent_id` and `employees.manager_id` (harmless at this size). `product_review.product_id` is not listed because the unique constraint on `(product_id, customer_id)` provides an index that starts with it. The query uses only the leading columns of each index and ignores column order within the key; refine it for production use.

#### Foreign keys in MySQL and SQLite

MySQL 8.4:

```sql
INSERT INTO orders (customer_id, status, ordered_at) VALUES (999, 'pending', NOW());
DELETE FROM customers WHERE customer_id = 1;
SET FOREIGN_KEY_CHECKS = 0;
INSERT INTO orders (customer_id, status, ordered_at) VALUES (999, 'pending', NOW());
SET FOREIGN_KEY_CHECKS = 1;
SELECT order_id, customer_id FROM orders WHERE customer_id = 999;
DELETE FROM orders WHERE customer_id = 999;
```

```text
ERROR 1452 (23000) at line 1: Cannot add or update a child row: a foreign key constraint fails (`g02`.`orders`, CONSTRAINT `orders_ibfk_1` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`customer_id`))
ERROR 1451 (23000) at line 2: Cannot delete or update a parent row: a foreign key constraint fails (`g02`.`orders`, CONSTRAINT `orders_ibfk_1` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`customer_id`))
+----------+-------------+
| order_id | customer_id |
+----------+-------------+
|       20 |         999 |
+----------+-------------+
```

`FOREIGN_KEY_CHECKS = 0` (used by dump tools to load tables in any order) lets orphans in, and they are *not* detected when checks are switched back on. In MySQL, foreign keys are only enforced by InnoDB, cascaded changes do not fire triggers, and a foreign key may reference a non-unique index (a deprecated InnoDB extension; 8.4 rejects it by default via `restrict_fk_on_non_standard_key`).

SQLite enforces foreign keys **only if** `PRAGMA foreign_keys = ON` is executed on each connection (it is off by default for backwards compatibility). It is a per-connection setting, not stored in the database file:

SQLite 3.55:

```sql
PRAGMA foreign_keys = OFF;
INSERT INTO orders (customer_id, status, ordered_at) VALUES (999, 'pending', '2026-12-01 10:00:00');
SELECT order_id, customer_id FROM orders WHERE customer_id = 999;
PRAGMA foreign_key_check(orders);
DELETE FROM orders WHERE customer_id = 999;
PRAGMA foreign_keys = ON;
INSERT INTO orders (customer_id, status, ordered_at) VALUES (999, 'pending', '2026-12-01 10:00:00');
```

```text
╭──────────┬─────────────╮
│ order_id │ customer_id │
╞══════════╪═════════════╡
│       19 │         999 │
╰──────────┴─────────────╯
╭────────┬───────┬───────────┬──────╮
│ table  │ rowid │  parent   │ fkid │
╞════════╪═══════╪═══════════╪══════╡
│ orders │    19 │ customers │    0 │
╰────────┴───────┴───────────┴──────╯
Error near line 7: FOREIGN KEY constraint failed
```

`PRAGMA foreign_key_check` finds existing violations, which is the way to audit a SQLite database that was written without the pragma. SQLite's error message does not name the constraint or the key.

### Deferrable constraints

By default constraints are checked immediately (after each statement; for unique constraints in PostgreSQL even after each row). A constraint declared `DEFERRABLE` can have its check postponed to `COMMIT`:

- `DEFERRABLE INITIALLY IMMEDIATE`: checked per statement, but a transaction may `SET CONSTRAINTS name DEFERRED`.
- `DEFERRABLE INITIALLY DEFERRED`: checked at commit unless set to immediate.
- `NOT DEFERRABLE` (default): always immediate.

In PostgreSQL, `UNIQUE`, `PRIMARY KEY`, `EXCLUDE` and `REFERENCES` can be deferrable; `CHECK` and `NOT NULL` cannot. MySQL and MariaDB do not support deferrable constraints at all. SQLite supports `DEFERRABLE INITIALLY DEFERRED` for foreign keys only (and `PRAGMA defer_foreign_keys`). Oracle supports them like PostgreSQL.

Classic use 1: swapping or shifting unique values.

```sql
CREATE TABLE playlist (
    track    text PRIMARY KEY,
    position integer NOT NULL,
    CONSTRAINT playlist_position_key UNIQUE (position)
);
INSERT INTO playlist VALUES ('intro', 1), ('verse', 2), ('outro', 3);
UPDATE playlist SET position = position + 1;
```

```text
CREATE TABLE
INSERT 0 3
ERROR:  duplicate key value violates unique constraint "playlist_position_key"
DETAIL:  Key ("position")=(2) already exists.
```

Whether this fails depends on the physical order of rows: the non-deferrable unique check runs per row, so moving 1 to 2 collides with the existing 2. Make it deferrable and the check happens at the end of the statement:

```sql
ALTER TABLE playlist DROP CONSTRAINT playlist_position_key,
    ADD CONSTRAINT playlist_position_key UNIQUE (position) DEFERRABLE INITIALLY IMMEDIATE;
UPDATE playlist SET position = position + 1;
SELECT * FROM playlist ORDER BY position;
```

```text
ALTER TABLE
UPDATE 3
 track | position 
-------+----------
 intro |        2
 verse |        3
 outro |        4
(3 rows)
```

Now a swap of two positions, which needs an intermediate state with a duplicate. Deferring the check to commit makes it possible without a temporary placeholder value:

```sql
BEGIN;
SET CONSTRAINTS playlist_position_key DEFERRED;
UPDATE playlist SET position = 4 WHERE track = 'intro';   -- duplicates outro for a moment
UPDATE playlist SET position = 2 WHERE track = 'outro';
COMMIT;
SELECT * FROM playlist ORDER BY position;
```

```text
BEGIN
SET CONSTRAINTS
UPDATE 1
UPDATE 1
COMMIT
 track | position 
-------+----------
 outro |        2
 verse |        3
 intro |        4
(3 rows)
```

If the transaction ends with a duplicate, the error is raised by `COMMIT` and the whole transaction is rolled back:

```sql
BEGIN;
SET CONSTRAINTS playlist_position_key DEFERRED;
UPDATE playlist SET position = 3 WHERE track = 'outro';
COMMIT;
SELECT * FROM playlist ORDER BY position;
```

```text
BEGIN
SET CONSTRAINTS
UPDATE 1
ERROR:  duplicate key value violates unique constraint "playlist_position_key"
DETAIL:  Key ("position")=(3) already exists.
 track | position 
-------+----------
 outro |        2
 verse |        3
 intro |        4
(3 rows)
```

Classic use 2: circular references, for example a department that must have a manager who must belong to a department. With deferred foreign keys both rows can be inserted in one transaction in any order:

```sql
CREATE TABLE dept (
    dept_id    integer PRIMARY KEY,
    manager_id integer NOT NULL
);
CREATE TABLE staff (
    staff_id integer PRIMARY KEY,
    dept_id  integer NOT NULL REFERENCES dept DEFERRABLE INITIALLY DEFERRED
);
ALTER TABLE dept ADD CONSTRAINT dept_manager_fk
    FOREIGN KEY (manager_id) REFERENCES staff DEFERRABLE INITIALLY DEFERRED;

BEGIN;
INSERT INTO dept VALUES (1, 100);        -- staff 100 does not exist yet
INSERT INTO staff VALUES (100, 1);
COMMIT;

BEGIN;
INSERT INTO dept VALUES (2, 200);
COMMIT;                                  -- nobody inserted staff 200
```

```text
CREATE TABLE
CREATE TABLE
ALTER TABLE
BEGIN
INSERT 0 1
INSERT 0 1
COMMIT
BEGIN
INSERT 0 1
ERROR:  insert or update on table "dept" violates foreign key constraint "dept_manager_fk"
DETAIL:  Key (manager_id)=(200) is not present in table "staff".
```

The second transaction's INSERT succeeded; the violation was reported by `COMMIT`, which rolled the transaction back.

Costs: deferred unique constraints cannot be used as `ON CONFLICT` arbiters, and the planner cannot rely on a deferrable unique index to prove uniqueness (some join optimisations are lost). Make constraints deferrable only where you need it.

### Exclusion constraints

An exclusion constraint generalises UNIQUE: no two rows may satisfy a set of operators pairwise. The typical use is "no overlapping time ranges for the same resource", which a unique constraint cannot express. It is PostgreSQL-specific and backed by a GiST (or other) index; mixing scalar equality with range overlap needs the `btree_gist` extension.

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
CREATE TABLE room_booking (
    booking_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    room       text      NOT NULL,
    during     tstzrange NOT NULL,
    CONSTRAINT room_booking_no_overlap_ex
        EXCLUDE USING gist (room WITH =, during WITH &&)
);
INSERT INTO room_booking (room, during) VALUES
  ('Aula 1', '[2026-12-14 09:00+01, 2026-12-14 11:00+01)'),
  ('Aula 1', '[2026-12-14 11:00+01, 2026-12-14 12:00+01)'),   -- touches, does not overlap
  ('Aula 2', '[2026-12-14 09:00+01, 2026-12-14 11:00+01)');   -- other room
INSERT INTO room_booking (room, during) VALUES ('Aula 1', '[2026-12-14 10:30+01, 2026-12-14 10:45+01)');
```

```text
CREATE EXTENSION
CREATE TABLE
INSERT 0 3
ERROR:  conflicting key value violates exclusion constraint "room_booking_no_overlap_ex"
DETAIL:  Key (room, during)=(Aula 1, ["2026-12-14 09:30:00+00","2026-12-14 09:45:00+00")) conflicts with existing key (room, during)=(Aula 1, ["2026-12-14 08:00:00+00","2026-12-14 10:00:00+00")).
```

`[` and `)` make the ranges half-open, so back-to-back bookings do not conflict. Ranges are covered in [JSON, arrays, full text and special types](08-json-arrays-full-text-and-special-types.md). Other uses: `EXCLUDE USING gist (circle_col WITH &&)` for non-overlapping shapes, `EXCLUDE (customer_id WITH =) WHERE (status = 'open')` for "one open cart per customer" (like a partial unique index).

### Temporal primary and foreign keys: WITHOUT OVERLAPS and PERIOD

PostgreSQL 18 implemented SQL:2011 application-time keys. `PRIMARY KEY (id, valid_period WITHOUT OVERLAPS)` means "unique per id at any point in time"; it is enforced as an exclusion constraint. A foreign key with `PERIOD` requires the referenced rows to cover the referencing period completely. Example: a product price history and promotions that must fall within a priced period.

```sql
CREATE TABLE product_price (
    product_id   integer   NOT NULL REFERENCES products,
    valid_during daterange NOT NULL,
    price        numeric(10,2) NOT NULL,
    CONSTRAINT product_price_pk PRIMARY KEY (product_id, valid_during WITHOUT OVERLAPS)
);
INSERT INTO product_price VALUES
  (1, '[2026-01-01,2026-07-01)', 1299.00),
  (1, '[2026-07-01,)',           1249.00);
INSERT INTO product_price VALUES (1, '[2026-06-01,2026-08-01)', 1199.00);

CREATE TABLE promotion (
    promotion_id integer PRIMARY KEY,
    product_id   integer   NOT NULL,
    during       daterange NOT NULL,
    CONSTRAINT promotion_price_fk FOREIGN KEY (product_id, PERIOD during)
        REFERENCES product_price (product_id, PERIOD valid_during)
);
INSERT INTO promotion VALUES (1, 1, '[2026-06-15,2026-07-15)');   -- spans two price rows: OK
INSERT INTO promotion VALUES (2, 1, '[2025-12-01,2026-01-15)');   -- starts before any price
```

```text
CREATE TABLE
INSERT 0 2
ERROR:  conflicting key value violates exclusion constraint "product_price_pk"
DETAIL:  Key (product_id, valid_during)=(1, [2026-06-01,2026-08-01)) conflicts with existing key (product_id, valid_during)=(1, [2026-01-01,2026-07-01)).
CREATE TABLE
INSERT 0 1
ERROR:  insert or update on table "promotion" violates foreign key constraint "promotion_price_fk"
DETAIL:  Key (product_id, during)=(1, [2025-12-01,2026-01-15)) is not present in table "product_price".
```

Promotion 1 spans two price periods and is accepted because together they cover it. SQL Server and Oracle implement *system-versioned* tables (history kept by the database), a different SQL:2011 feature; MariaDB implements both system-versioned tables and `WITHOUT OVERLAPS` application-time keys (10.5+).

### Adding constraints to existing data: NOT VALID and VALIDATE

Adding a CHECK or foreign key to a large table normally scans the whole table while holding a lock that blocks writes. PostgreSQL can split this into two steps:

1. `ADD CONSTRAINT ... NOT VALID`: takes a brief lock, enforces the constraint for all *new* and updated rows, does not check existing ones.
2. `VALIDATE CONSTRAINT`: scans the existing rows with a weaker lock (`SHARE UPDATE EXCLUSIVE`) that allows concurrent reads and writes.

```sql
ALTER TABLE products ADD CONSTRAINT products_sku_format_ck CHECK (sku ~ '^[A-Z]{3}-[0-9]{3}$') NOT VALID;
SELECT conname, convalidated FROM pg_constraint WHERE conname = 'products_sku_format_ck';
INSERT INTO products (sku, name, category_id, price) VALUES ('bad sku', 'X', 8, 1);
ALTER TABLE products VALIDATE CONSTRAINT products_sku_format_ck;
SELECT conname, convalidated FROM pg_constraint WHERE conname = 'products_sku_format_ck';
```

```text
ALTER TABLE
        conname         | convalidated 
------------------------+--------------
 products_sku_format_ck | f
(1 row)

ERROR:  new row for relation "products" violates check constraint "products_sku_format_ck"
DETAIL:  Failing row contains (16, bad sku, X, 8, 1.00, 0, {}, f).
ALTER TABLE
        conname         | convalidated 
------------------------+--------------
 products_sku_format_ck | t
(1 row)
```

If existing rows violate the constraint, `VALIDATE` fails and tells you which rule; fix the data and validate again:

```sql
ALTER TABLE customers ADD CONSTRAINT customers_city_ck CHECK (city IS NOT NULL) NOT VALID;
ALTER TABLE customers VALIDATE CONSTRAINT customers_city_ck;
ALTER TABLE customers DROP CONSTRAINT customers_city_ck;
```

```text
ALTER TABLE
ERROR:  check constraint "customers_city_ck" of relation "customers" is violated by some row
ALTER TABLE
```

PostgreSQL 18+ also allows `NOT VALID` for NOT NULL constraints (`ALTER TABLE t ADD CONSTRAINT name NOT NULL col NOT VALID`), which helps make an existing column NOT NULL without a long lock. Unique and primary key constraints cannot be `NOT VALID`; build their index `CONCURRENTLY` first, then attach it with `USING INDEX`.

MySQL has no NOT VALID, but `SET FOREIGN_KEY_CHECKS = 0` before `ALTER TABLE ... ADD FOREIGN KEY` skips validation of existing rows (and lets the operation run in place), with the same risk of undetected orphans.

### Constraint support summary

| Feature | PostgreSQL 19 | MySQL 8.4 | MariaDB 11.4 | SQLite 3.55 |
|---|---|---|---|---|
| CHECK enforced | yes | yes (8.0.16+) | yes (10.2+) | yes |
| CHECK with subquery / other tables | no | no | no | no |
| `NOT ENFORCED` | CHECK, FK (18+) | CHECK | no | no |
| UNIQUE allows multiple NULLs | yes (or `NULLS NOT DISTINCT`) | yes | yes | yes |
| Partial unique index | yes | no | no | yes |
| FK actions | all five, `SET NULL (cols)` | no `SET DEFAULT` | no `SET DEFAULT` | all five |
| FK enforced by default | yes | yes (InnoDB) | yes (InnoDB) | **no** (`PRAGMA foreign_keys = ON`) |
| Deferrable | UNIQUE, PK, FK, EXCLUDE | no | no | FK only |
| Exclusion constraints | yes | no | no | no |
| `WITHOUT OVERLAPS` | yes (18+) | no | yes (10.5+) | no |
| `NOT VALID` / `VALIDATE` | CHECK, FK, NOT NULL | no | no | no |
| Add constraint with ALTER TABLE | yes | yes | yes | CHECK and NOT NULL only (recent versions; see section 19) |

## 19. ALTER TABLE and what it costs

`ALTER TABLE` changes a table's definition. On a table with a few rows everything is instant; on a table with hundreds of millions of rows the difference between a metadata-only change, a full scan and a full rewrite is the difference between milliseconds and hours of blocked traffic. This section shows the common operations and, for each engine, what they cost.

### The common operations (PostgreSQL)

```sql
-- work on a copy so the sample data stays as documented
CREATE TABLE cust AS SELECT * FROM customers;

ALTER TABLE cust ADD COLUMN phone text;
ALTER TABLE cust ADD COLUMN loyalty_points integer NOT NULL DEFAULT 0;
ALTER TABLE cust ADD COLUMN IF NOT EXISTS phone text;
ALTER TABLE cust RENAME COLUMN city TO town;
ALTER TABLE cust ALTER COLUMN town SET DEFAULT 'unknown';
ALTER TABLE cust ALTER COLUMN name SET NOT NULL;
ALTER TABLE cust ALTER COLUMN town SET NOT NULL;
ALTER TABLE cust DROP COLUMN phone;
ALTER TABLE cust ADD CONSTRAINT cust_pk PRIMARY KEY (customer_id);
ALTER TABLE cust ADD CONSTRAINT cust_points_ck CHECK (loyalty_points >= 0);
ALTER TABLE cust RENAME CONSTRAINT cust_points_ck TO cust_loyalty_points_ck;
ALTER TABLE cust RENAME TO customer_copy;
\d customer_copy
```

```text
SELECT 10
ALTER TABLE
ALTER TABLE
NOTICE:  column "phone" of relation "cust" already exists, skipping
ALTER TABLE
ALTER TABLE
ALTER TABLE
ALTER TABLE
ERROR:  column "town" of relation "cust" contains null values
ALTER TABLE
ALTER TABLE
ALTER TABLE
ALTER TABLE
ALTER TABLE
                            Table "public.customer_copy"
     Column     |           Type           | Collation | Nullable |     Default     
----------------+--------------------------+-----------+----------+-----------------
 customer_id    | integer                  |           | not null | 
 name           | text                     |           | not null | 
 email          | text                     |           |          | 
 country        | character(2)             |           |          | 
 town           | text                     |           |          | 'unknown'::text
 created_at     | timestamp with time zone |           |          | 
 loyalty_points | integer                  |           | not null | 0
Indexes:
    "cust_pk" PRIMARY KEY, btree (customer_id)
Check constraints:
    "cust_loyalty_points_ck" CHECK (loyalty_points >= 0)
```

`SET NOT NULL` on `town` failed because customer 8 has no city; every other change was applied.

Several actions can be combined in one statement, separated by commas; PostgreSQL then takes the lock once and rewrites the table at most once:

```sql
ALTER TABLE customer_copy
    ADD COLUMN segment text NOT NULL DEFAULT 'retail',
    ALTER COLUMN country TYPE text,
    DROP CONSTRAINT cust_loyalty_points_ck;
```

```text
ALTER TABLE
```

### Changing a column's type, with USING

When there is no implicit (assignment) cast from the old type to the new one, PostgreSQL requires a `USING` expression that computes the new value from the old row:

```sql
CREATE TABLE price_import (sku text, price text, ordered text, status text);
INSERT INTO price_import VALUES ('LAP-001', '1299.00', '2026-01-05', 'paid'), ('ACC-001', '29,90', '2026-02-01', 'shipped');

ALTER TABLE price_import ALTER COLUMN price TYPE numeric(10,2);
ALTER TABLE price_import ALTER COLUMN price TYPE numeric(10,2) USING price::numeric;
ALTER TABLE price_import ALTER COLUMN price TYPE numeric(10,2) USING replace(price, ',', '.')::numeric;
ALTER TABLE price_import ALTER COLUMN ordered TYPE date USING ordered::date;
ALTER TABLE price_import ALTER COLUMN status TYPE order_status USING status::order_status;
\d price_import
SELECT * FROM price_import;
```

```text
CREATE TABLE
INSERT 0 2
ERROR:  column "price" cannot be cast automatically to type numeric
HINT:  You might need to specify "USING price::numeric(10,2)".
ERROR:  invalid input syntax for type numeric: "29,90"
ALTER TABLE
ALTER TABLE
ALTER TABLE
               Table "public.price_import"
 Column  |     Type      | Collation | Nullable | Default 
---------+---------------+-----------+----------+---------
 sku     | text          |           |          | 
 price   | numeric(10,2) |           |          | 
 ordered | date          |           |          | 
 status  | order_status  |           |          | 

   sku   |  price  |  ordered   | status  
---------+---------+------------+---------
 LAP-001 | 1299.00 | 2026-01-05 | paid
 ACC-001 |   29.90 | 2026-02-01 | shipped
(2 rows)
```

The second attempt failed on `'29,90'`, and since DDL in PostgreSQL is transactional, the failed `ALTER` left the table unchanged. `USING` can also do real conversions, such as `USING (price * 100)::integer` to switch to cents, or `USING to_timestamp(epoch_col)`. Type changes rebuild any index on the column and fail if a view depends on the column (drop and re-create the view).

### Which operations lock and rewrite the table (PostgreSQL)

Most `ALTER TABLE` forms take an `ACCESS EXCLUSIVE` lock, which blocks even `SELECT` on the table for as long as the statement runs. The important question is how long that is: a catalog change takes milliseconds; a scan or rewrite takes time proportional to the table size. You can observe both with `pg_locks` and by checking whether the table's file (`relfilenode`) changed, which means it was rewritten:

```sql
CREATE TABLE big (id integer PRIMARY KEY, v text);
INSERT INTO big SELECT g, md5(g::text) FROM generate_series(1, 100000) AS g;

CREATE TEMP TABLE file_before AS SELECT relfilenode FROM pg_class WHERE relname = 'big';

ALTER TABLE big ADD COLUMN flag boolean NOT NULL DEFAULT false;
SELECT 'add column, constant default' AS change, (SELECT relfilenode FROM pg_class WHERE relname = 'big') <> relfilenode AS rewritten FROM file_before;
UPDATE file_before SET relfilenode = (SELECT relfilenode FROM pg_class WHERE relname = 'big');

ALTER TABLE big ADD COLUMN r float8 DEFAULT random();
SELECT 'add column, volatile default' AS change, (SELECT relfilenode FROM pg_class WHERE relname = 'big') <> relfilenode AS rewritten FROM file_before;
UPDATE file_before SET relfilenode = (SELECT relfilenode FROM pg_class WHERE relname = 'big');

ALTER TABLE big ALTER COLUMN v TYPE varchar(100);
SELECT 'text -> varchar(100)' AS change, (SELECT relfilenode FROM pg_class WHERE relname = 'big') <> relfilenode AS rewritten FROM file_before;
UPDATE file_before SET relfilenode = (SELECT relfilenode FROM pg_class WHERE relname = 'big');

ALTER TABLE big ALTER COLUMN v TYPE varchar(200);
SELECT 'varchar(100) -> varchar(200)' AS change, (SELECT relfilenode FROM pg_class WHERE relname = 'big') <> relfilenode AS rewritten FROM file_before;
UPDATE file_before SET relfilenode = (SELECT relfilenode FROM pg_class WHERE relname = 'big');

ALTER TABLE big ALTER COLUMN v TYPE text;
SELECT 'varchar(200) -> text' AS change, (SELECT relfilenode FROM pg_class WHERE relname = 'big') <> relfilenode AS rewritten FROM file_before;
UPDATE file_before SET relfilenode = (SELECT relfilenode FROM pg_class WHERE relname = 'big');

ALTER TABLE big ALTER COLUMN id TYPE bigint;
SELECT 'integer -> bigint' AS change, (SELECT relfilenode FROM pg_class WHERE relname = 'big') <> relfilenode AS rewritten FROM file_before;
UPDATE file_before SET relfilenode = (SELECT relfilenode FROM pg_class WHERE relname = 'big');

ALTER TABLE big DROP COLUMN r;
SELECT 'drop column' AS change, (SELECT relfilenode FROM pg_class WHERE relname = 'big') <> relfilenode AS rewritten FROM file_before;
UPDATE file_before SET relfilenode = (SELECT relfilenode FROM pg_class WHERE relname = 'big');
```

```text
            change            | rewritten 
------------------------------+-----------
 add column, constant default | f
(1 row)

            change            | rewritten 
------------------------------+-----------
 add column, volatile default | t
(1 row)

        change        | rewritten 
----------------------+-----------
 text -> varchar(100) | t
(1 row)

            change            | rewritten 
------------------------------+-----------
 varchar(100) -> varchar(200) | f
(1 row)

        change        | rewritten 
----------------------+-----------
 varchar(200) -> text | f
(1 row)

      change       | rewritten 
-------------------+-----------
 integer -> bigint | t
(1 row)

   change    | rewritten 
-------------+-----------
 drop column | f
(1 row)
```

A constant default is stored in the catalog and returned for old rows without touching them; a volatile default must be computed per row, so the table is rewritten. `text -> varchar(100)` rewrote the table even though the storage format is identical, because the existing values must be checked against the new limit; widening a `varchar` or changing it to `text` is metadata-only. `integer -> bigint` changes the on-disk format and always rewrites. Dropping a column only marks it as dropped in the catalog.

Seeing the lock level a statement takes:

```sql
BEGIN;
ALTER TABLE big ADD COLUMN note text;
SELECT mode, granted FROM pg_locks WHERE relation = 'big'::regclass;
ROLLBACK;
ALTER TABLE big ADD CONSTRAINT big_v_ck CHECK (v <> '') NOT VALID;
BEGIN;
ALTER TABLE big VALIDATE CONSTRAINT big_v_ck;
SELECT mode, granted FROM pg_locks WHERE relation = 'big'::regclass;
ROLLBACK;
```

```text
BEGIN
ALTER TABLE
        mode         | granted 
---------------------+---------
 AccessExclusiveLock | t
(1 row)

ROLLBACK
ALTER TABLE
BEGIN
ALTER TABLE
           mode           | granted 
--------------------------+---------
 ShareUpdateExclusiveLock | t
(1 row)

ROLLBACK
```

Adding a column needs `AccessExclusiveLock` (blocks everything, but only for a moment here); validating a constraint needs only `ShareUpdateExclusiveLock`, which lets reads and writes continue during the scan. Summary for PostgreSQL 19:

| Operation | Lock | Table rewrite / scan |
|---|---|---|
| `ADD COLUMN` (nullable, or with a constant / non-volatile default) | ACCESS EXCLUSIVE, brief | none (default stored in the catalog, PG 11+) |
| `ADD COLUMN ... DEFAULT random()` / `clock_timestamp()` / `uuidv7()` (volatile) | ACCESS EXCLUSIVE | rewrite |
| `ADD COLUMN ... GENERATED ... STORED` | ACCESS EXCLUSIVE | rewrite; `VIRTUAL` is instant |
| `DROP COLUMN` | ACCESS EXCLUSIVE, brief | none (column hidden; space reclaimed by later updates or `VACUUM FULL`) |
| `RENAME COLUMN` / `RENAME TO` / `SET DEFAULT` / `DROP DEFAULT` | ACCESS EXCLUSIVE, brief | none |
| `ALTER COLUMN TYPE` binary-compatible (varchar widen, varchar to text, numeric(p,s) to larger p with same s) | ACCESS EXCLUSIVE, brief | none (indexes may be kept) |
| `ALTER COLUMN TYPE` other (int to bigint, text to integer, shrinking) | ACCESS EXCLUSIVE | rewrite of table and indexes |
| `SET NOT NULL` | ACCESS EXCLUSIVE | full scan, skipped if a valid `CHECK (col IS NOT NULL)` exists |
| `ADD CONSTRAINT CHECK` / `FOREIGN KEY` | ACCESS EXCLUSIVE (FK: SHARE ROW EXCLUSIVE on both tables) | full scan, unless `NOT VALID` |
| `VALIDATE CONSTRAINT` | SHARE UPDATE EXCLUSIVE (reads and writes continue) | full scan |
| `ADD PRIMARY KEY` / `UNIQUE` | ACCESS EXCLUSIVE (builds index) | index build; use `CREATE UNIQUE INDEX CONCURRENTLY` + `USING INDEX` |
| `SET LOGGED` / `SET UNLOGGED`, `SET TABLESPACE`, `SET ACCESS METHOD` | ACCESS EXCLUSIVE | rewrite |
| `SET (fillfactor = ...)`, `SET STATISTICS` | SHARE UPDATE EXCLUSIVE | none |

Practical rules for production migrations:

- **Always set `lock_timeout`** (for example `SET lock_timeout = '3s'`) before DDL. An `ALTER TABLE` waiting for its ACCESS EXCLUSIVE lock behind one long-running query queues *every* later query on the table behind it, so a "brief" change can stall the whole application. With a timeout, the DDL fails fast and you retry.
- Make a column NOT NULL on a big table in steps: `ADD CONSTRAINT ... CHECK (col IS NOT NULL) NOT VALID`, `VALIDATE CONSTRAINT`, then `SET NOT NULL` (skips the scan), then drop the CHECK. In PG 18+ the same is possible with `ADD CONSTRAINT name NOT NULL col NOT VALID` and `VALIDATE CONSTRAINT name`.
- For type changes that rewrite, the usual pattern is: add a new column, backfill in batches, switch reads and writes (often with a trigger in between), drop the old column.
- DDL is transactional in PostgreSQL (and SQLite): several changes can be applied atomically and rolled back. In MySQL and MariaDB each DDL statement commits implicitly, so a failed migration halfway leaves a half-migrated schema.

More on lock modes in [Transactions, concurrency and locking](11-transactions-concurrency-and-locking.md).

### MySQL / MariaDB: ALGORITHM and LOCK

InnoDB online DDL has three algorithms: `INSTANT` (metadata only), `INPLACE` (rebuilds or changes in place while allowing concurrent DML, usually) and `COPY` (copies into a new table, blocking writes). You can *demand* an algorithm and lock level; the statement then fails instead of silently falling back to a more expensive one, which makes it a safe way to ask "how much will this cost":

MySQL 8.4:

```sql
CREATE TABLE cust AS SELECT * FROM customers;
ALTER TABLE cust ADD COLUMN phone VARCHAR(30), ALGORITHM = INSTANT;
ALTER TABLE cust ADD COLUMN points INT NOT NULL DEFAULT 0 AFTER name, ALGORITHM = INSTANT;
ALTER TABLE cust RENAME COLUMN city TO town, ALGORITHM = INSTANT;
ALTER TABLE cust MODIFY COLUMN name VARCHAR(200) NOT NULL, ALGORITHM = INSTANT;
ALTER TABLE cust MODIFY COLUMN name VARCHAR(200) NOT NULL, ALGORITHM = INPLACE, LOCK = NONE;
ALTER TABLE cust MODIFY COLUMN customer_id BIGINT NOT NULL, ALGORITHM = INPLACE;
ALTER TABLE cust DROP COLUMN phone, ALGORITHM = INSTANT;
SELECT NAME, TOTAL_ROW_VERSIONS FROM information_schema.INNODB_TABLES WHERE NAME = 'g02/cust';
```

```text
ERROR 1845 (0A000) at line 5: ALGORITHM=INSTANT is not supported for this operation. Try ALGORITHM=COPY/INPLACE.
ERROR 1846 (0A000) at line 7: ALGORITHM=INPLACE is not supported. Reason: Cannot change column type INPLACE. Try ALGORITHM=COPY.
+----------+--------------------+
| NAME     | TOTAL_ROW_VERSIONS |
+----------+--------------------+
| g02/cust |                  3 |
+----------+--------------------+
```

Notes:

- `MODIFY COLUMN` and `CHANGE COLUMN` restate the **whole** column definition. Forgetting `NOT NULL`, the default or the comment in a `MODIFY` silently removes them. PostgreSQL's `ALTER COLUMN ... TYPE/SET/DROP` changes one property at a time.
- Widening a `VARCHAR` in place is possible only while the length prefix size stays the same (up to 255 bytes uses 1 byte; beyond needs 2), which is why `VARCHAR(100)` to `VARCHAR(200)` in utf8mb4 (400 to 800 bytes) needed more than INSTANT.
- Changing a column type (`INT` to `BIGINT`) requires `COPY`: writes are blocked for the duration. Tools such as `gh-ost` and `pt-online-schema-change` exist to do this online.
- INSTANT add/drop column has a limit of 64 row versions per table (`TOTAL_ROW_VERSIONS`), after which a rebuild (`OPTIMIZE TABLE` or `ALTER TABLE ... FORCE`) is needed.
- `AFTER col` / `FIRST` position a column (PostgreSQL always appends; reordering columns requires recreating the table).

### SQLite: a restricted ALTER TABLE

SQLite supports `RENAME TO`, `RENAME COLUMN`, `ADD COLUMN` (not PRIMARY KEY or UNIQUE, NOT NULL only with a non-NULL default, defaults must be constant), `DROP COLUMN` (3.35+, not for key or indexed columns), and in recent versions `ADD CONSTRAINT ... CHECK`, `DROP CONSTRAINT` and `ALTER COLUMN ... SET/DROP NOT NULL`, as the run below with 3.55 shows. Changing a column type or adding a primary key, unique or foreign key constraint is not supported:

SQLite 3.55:

```sql
CREATE TABLE cust AS SELECT * FROM customers;
ALTER TABLE cust ADD COLUMN phone TEXT;
ALTER TABLE cust ADD COLUMN points INTEGER NOT NULL;
ALTER TABLE cust ADD COLUMN points INTEGER NOT NULL DEFAULT 0;
ALTER TABLE cust ADD COLUMN added_at TEXT DEFAULT (datetime('now'));
ALTER TABLE cust RENAME COLUMN city TO town;
ALTER TABLE cust DROP COLUMN phone;
ALTER TABLE cust ADD CONSTRAINT cust_points_ck CHECK (points >= 0);
UPDATE cust SET points = -1 WHERE customer_id = 1;
ALTER TABLE cust ALTER COLUMN town SET NOT NULL;
ALTER TABLE cust ALTER COLUMN name TYPE TEXT;
ALTER TABLE cust ADD CONSTRAINT cust_email_uq UNIQUE (email);
SELECT sql FROM sqlite_schema WHERE name = 'cust';
```

```text
Error near line 3: Cannot add a NOT NULL column with default value NULL
Error near line 5: Cannot add a column with non-constant default
╭────────────────────────────────────────────────────────────╮
│ sqlite_fail('constraint cust_points_ck already exists', 1) │
╘════════════════════════════════════════════════════════════╛
Error near line 9: CHECK constraint failed: cust_points_ck
Error near line 10: constraint failed
Parse error near line 11: near "TYPE": syntax error
  ALTER TABLE cust ALTER COLUMN name TYPE TEXT;
                       error here ---^
Parse error near line 12: near "UNIQUE": syntax error
  ALTER TABLE cust ADD CONSTRAINT cust_email_uq UNIQUE (email);
                                  error here ---^
╭─────────────────────────────────────────────────────────────────────────────────────╮
│                                         sql                                         │
╞═════════════════════════════════════════════════════════════════════════════════════╡
│ CREATE TABLE cust(                                                                  │
│   customer_id INT,                                                                  │
│   name TEXT,                                                                        │
│   email TEXT,                                                                       │
│   country TEXT,                                                                     │
│   town TEXT,                                                                        │
│   created_at TEXT                                                                   │
│ , points INTEGER NOT NULL DEFAULT 0, CONSTRAINT cust_points_ck CHECK (points >= 0)) │
╰─────────────────────────────────────────────────────────────────────────────────────╯
```

The empty result box after `ADD CONSTRAINT` is an artifact of the shell (the command is implemented internally with a query); the constraint was added, as the failing `UPDATE` and the final schema show. `SET NOT NULL` failed because customer 8 (Hugo Silva) has no city. Note also that `CREATE TABLE ... AS` produced columns with no types or constraints at all except the affinity derived from the expression (`INT`, `TEXT`, `NUM`...). For anything else, SQLite documents a "12-step" procedure: inside a transaction with foreign keys disabled, create the new table, copy the data, drop the old table, rename the new one, re-create indexes, triggers and views, and run `PRAGMA foreign_key_check`:

```sql
-- file: sqlite-rebuild.sql : change cust.customer_id into a real INTEGER PRIMARY KEY
PRAGMA foreign_keys = OFF;
BEGIN;
CREATE TABLE cust_new (
    customer_id INTEGER PRIMARY KEY,
    name        TEXT NOT NULL,
    email       TEXT NOT NULL UNIQUE,
    country     TEXT NOT NULL,
    town        TEXT,
    created_at  TEXT NOT NULL,
    points      INTEGER NOT NULL DEFAULT 0 CHECK (points >= 0)
) STRICT;
INSERT INTO cust_new (customer_id, name, email, country, town, created_at, points)
SELECT customer_id, name, email, country, town, created_at, points FROM cust;
DROP TABLE cust;
ALTER TABLE cust_new RENAME TO cust;
PRAGMA foreign_key_check;
COMMIT;
PRAGMA foreign_keys = ON;
SELECT count(*) AS rows_copied FROM cust;
```

```text
╭───────┬───────┬────────┬──────╮
│ table │ rowid │ parent │ fkid │
╘═══════╧═══════╧════════╧══════╛
╭─────────────╮
│ rows_copied │
╞═════════════╡
│          10 │
╰─────────────╯
```

The empty box is `PRAGMA foreign_key_check` reporting no violations.

## 20. DROP, TRUNCATE and COMMENT ON

### DROP TABLE and dependencies

`DROP TABLE` removes the table, its indexes, constraints, triggers and its data. PostgreSQL refuses if other objects depend on it (views, foreign keys from other tables) unless you say `CASCADE`, which drops the dependent views and the *foreign key constraints* (not the referencing tables or their rows):

```sql
CREATE TABLE parent_t (id integer PRIMARY KEY);
CREATE TABLE child_t  (id integer PRIMARY KEY, parent_id integer REFERENCES parent_t);
CREATE VIEW parent_v AS SELECT * FROM parent_t;
DROP TABLE parent_t;
DROP TABLE parent_t CASCADE;
\d child_t
DROP TABLE IF EXISTS parent_t, no_such_table;
```

```text
CREATE TABLE
CREATE TABLE
CREATE VIEW
ERROR:  cannot drop table parent_t because other objects depend on it
DETAIL:  constraint child_t_parent_id_fkey on table child_t depends on table parent_t
view parent_v depends on table parent_t
HINT:  Use DROP ... CASCADE to drop the dependent objects too.
NOTICE:  drop cascades to 2 other objects
DETAIL:  drop cascades to constraint child_t_parent_id_fkey on table child_t
drop cascades to view parent_v
DROP TABLE
                Table "public.child_t"
  Column   |  Type   | Collation | Nullable | Default 
-----------+---------+-----------+----------+---------
 id        | integer |           | not null | 
 parent_id | integer |           |          | 
Indexes:
    "child_t_pkey" PRIMARY KEY, btree (id)

NOTICE:  table "parent_t" does not exist, skipping
NOTICE:  table "no_such_table" does not exist, skipping
DROP TABLE
```

`IF EXISTS` turns the missing-table error into a notice; several tables can be dropped in one statement. MySQL accepts `CASCADE`/`RESTRICT` but ignores them; it refuses to drop a table referenced by a foreign key unless `FOREIGN_KEY_CHECKS = 0` (which leaves a dangling constraint), and does not track view dependencies at all (the view becomes invalid). Remember that in MySQL `DROP TABLE` commits the current transaction; in PostgreSQL it can be rolled back.

### TRUNCATE

`TRUNCATE` empties tables by replacing their files instead of deleting row by row: it is fast regardless of size, does not fire `ON DELETE` triggers, and immediately reclaims space. In PostgreSQL it is transactional (can be rolled back), takes an ACCESS EXCLUSIVE lock, and:

- refuses to truncate a table referenced by a foreign key unless the referencing tables are truncated in the same statement or `CASCADE` is given (which truncates them too, all of them, recursively);
- keeps identity/sequence values unless `RESTART IDENTITY` is given.

```sql
TRUNCATE orders;
BEGIN;
TRUNCATE orders, order_items, shipment RESTART IDENTITY;   -- shipment: created in section 18
INSERT INTO orders (customer_id, status, ordered_at) VALUES (1, 'pending', now()) RETURNING order_id;
ROLLBACK;
BEGIN;
TRUNCATE customers CASCADE;
SELECT (SELECT count(*) FROM customers) AS customers, (SELECT count(*) FROM orders) AS orders,
       (SELECT count(*) FROM order_items) AS items, (SELECT count(*) FROM products) AS products;
ROLLBACK;
SELECT count(*) AS orders_after_rollback FROM orders;
```

```text
ERROR:  cannot truncate a table referenced in a foreign key constraint
DETAIL:  Table "order_items" references "orders".
HINT:  Truncate table "order_items" at the same time, or use TRUNCATE ... CASCADE.
BEGIN
TRUNCATE TABLE
 order_id 
----------
        1
(1 row)

INSERT 0 1
ROLLBACK
BEGIN
NOTICE:  truncate cascades to table "orders"
NOTICE:  truncate cascades to table "product_review"
NOTICE:  truncate cascades to table "coupon"
NOTICE:  truncate cascades to table "coupon2"
NOTICE:  truncate cascades to table "order_items"
NOTICE:  truncate cascades to table "shipment"
TRUNCATE TABLE
 customers | orders | items | products 
-----------+--------+-------+----------
         0 |      0 |     0 |       15
(1 row)

ROLLBACK
 orders_after_rollback 
-----------------------
                    18
(1 row)
```

`TRUNCATE customers CASCADE` also emptied `orders` and, through it, `order_items`, plus any table created in this guide that references customers. Use it with care.

| | DELETE (no WHERE) | TRUNCATE |
|---|---|---|
| Speed on large tables | Slow (row by row, writes WAL/undo per row) | Fast (new empty file) |
| Fires row triggers | Yes | No (`ON TRUNCATE` statement triggers in PG) |
| Rolls back | Yes | PostgreSQL, SQLite (no TRUNCATE; `DELETE` is optimised): yes. MySQL/MariaDB: no, implicit commit |
| Resets identity | No | MySQL: always resets `AUTO_INCREMENT`; PG: with `RESTART IDENTITY` |
| Referenced by FK | Checks/cascades per row | PG: needs CASCADE; MySQL: refused even if child is empty |
| Space returned | After VACUUM (PG) | Immediately |

MySQL 8.4:

```sql
TRUNCATE TABLE customers;
CREATE TABLE trunc_demo (id INT AUTO_INCREMENT PRIMARY KEY);
INSERT INTO trunc_demo VALUES (), (), ();
TRUNCATE TABLE trunc_demo;
INSERT INTO trunc_demo VALUES ();
SELECT * FROM trunc_demo;
```

```text
ERROR 1701 (42000) at line 1: Cannot truncate a table referenced in a foreign key constraint (`g02`.`orders`, CONSTRAINT `orders_ibfk_1`)
+----+
| id |
+----+
|  1 |
+----+
```

SQLite has no `TRUNCATE`; `DELETE FROM t` without a `WHERE` uses a "truncate optimisation" (when there are no triggers) that drops and recreates the table's btree.

### COMMENT ON

Comments are stored in the catalog, shown in the Description column of `\d+` and by most GUI tools, and survive dumps: they are the right place for units, meanings of codes and caveats.

```sql
COMMENT ON TABLE orders IS 'One row per customer order; lines are in order_items.';
COMMENT ON COLUMN orders.status IS 'pending -> paid -> shipped -> delivered, or cancelled';
COMMENT ON COLUMN products.price IS 'Current list price in EUR, VAT included';
COMMENT ON CONSTRAINT orders_check ON orders IS 'Cannot ship before ordering';
SELECT obj_description('orders'::regclass, 'pg_class') AS table_comment,
       col_description('orders'::regclass, 3)         AS status_comment;
COMMENT ON COLUMN products.price IS NULL;    -- removes the comment
```

```text
COMMENT
COMMENT
COMMENT
COMMENT
                     table_comment                     |                    status_comment                     
-------------------------------------------------------+-------------------------------------------------------
 One row per customer order; lines are in order_items. | pending -> paid -> shipped -> delivered, or cancelled
(1 row)

COMMENT
```

MySQL and MariaDB use `COMMENT 'text'` clauses in `CREATE TABLE`/`ALTER TABLE` (for the table and for each column), visible in `SHOW CREATE TABLE` and `information_schema.columns.column_comment`. Changing a column comment in MySQL requires restating the column with `MODIFY` (instant). SQLite has no comments, but keeps the original `CREATE TABLE` text including SQL comments in `sqlite_schema.sql`.

MySQL 8.4:

```sql
ALTER TABLE orders COMMENT = 'One row per customer order';
ALTER TABLE orders MODIFY status VARCHAR(20) NOT NULL COMMENT 'pending, paid, shipped, delivered, cancelled';
SELECT column_name, column_comment FROM information_schema.columns
WHERE table_schema = 'g02' AND table_name = 'orders' AND column_comment <> '';
SELECT table_comment FROM information_schema.tables WHERE table_schema = 'g02' AND table_name = 'orders';
```

```text
+-------------+----------------------------------------------+
| COLUMN_NAME | COLUMN_COMMENT                               |
+-------------+----------------------------------------------+
| status      | pending, paid, shipped, delivered, cancelled |
+-------------+----------------------------------------------+
+----------------------------+
| TABLE_COMMENT              |
+----------------------------+
| One row per customer order |
+----------------------------+
```

## 21. Inspecting the catalog

Every engine describes its own schema in tables you can query. The standard interface is `information_schema` (PostgreSQL, MySQL, MariaDB, SQL Server; not SQLite, not Oracle), which is portable but incomplete; each engine also has a native catalog with everything (`pg_catalog`, MySQL's data dictionary behind `information_schema` plus `SHOW` commands, SQLite's `sqlite_schema` and pragmas).

### PostgreSQL: psql meta-commands

`\d name` describes a table (columns, indexes, constraints, references), `\d+` adds storage, comments and size; `\dt [pattern]` lists tables, `\dn` schemas, `\di` indexes, `\ds` sequences, `\dT` types, `\dD` domains, `\dx` extensions. They are client-side shortcuts for catalog queries (`psql -E` prints the queries they run).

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

### information_schema (portable)

```sql
SELECT column_name, data_type, character_maximum_length AS max_len,
       numeric_precision AS prec, numeric_scale AS scale, is_nullable, column_default
FROM information_schema.columns
WHERE table_schema = 'public' AND table_name = 'products'
ORDER BY ordinal_position;
```

```text
 column_name  | data_type | max_len |  prec  | scale  | is_nullable | column_default 
--------------+-----------+---------+--------+--------+-------------+----------------
 product_id   | integer   |  (null) |     32 |      0 | NO          | (null)
 sku          | text      |  (null) | (null) | (null) | NO          | (null)
 name         | text      |  (null) | (null) | (null) | NO          | (null)
 category_id  | integer   |  (null) |     32 |      0 | NO          | (null)
 price        | numeric   |  (null) |     10 |      2 | NO          | (null)
 stock        | integer   |  (null) |     32 |      0 | NO          | 0
 attributes   | jsonb     |  (null) | (null) | (null) | NO          | '{}'::jsonb
 discontinued | boolean   |  (null) | (null) | (null) | NO          | false
(8 rows)
```

Constraints and the columns they cover:

```sql
SELECT tc.constraint_name, tc.constraint_type, kcu.column_name,
       ccu.table_name AS references_table, rc.delete_rule
FROM information_schema.table_constraints tc
LEFT JOIN information_schema.key_column_usage kcu
       ON kcu.constraint_schema = tc.constraint_schema AND kcu.constraint_name = tc.constraint_name
LEFT JOIN information_schema.referential_constraints rc
       ON rc.constraint_schema = tc.constraint_schema AND rc.constraint_name = tc.constraint_name
LEFT JOIN information_schema.constraint_column_usage ccu
       ON tc.constraint_type = 'FOREIGN KEY'
      AND ccu.constraint_schema = tc.constraint_schema AND ccu.constraint_name = tc.constraint_name
WHERE tc.table_schema = 'public' AND tc.table_name = 'order_items'
ORDER BY tc.constraint_type, tc.constraint_name;
```

```text
         constraint_name         | constraint_type | column_name | references_table | delete_rule 
---------------------------------+-----------------+-------------+------------------+-------------
 order_items_order_id_not_null   | CHECK           | (null)      | (null)           | (null)
 order_items_product_id_not_null | CHECK           | (null)      | (null)           | (null)
 order_items_quantity_check      | CHECK           | (null)      | (null)           | (null)
 order_items_quantity_not_null   | CHECK           | (null)      | (null)           | (null)
 order_items_unit_price_check    | CHECK           | (null)      | (null)           | (null)
 order_items_unit_price_not_null | CHECK           | (null)      | (null)           | (null)
 order_items_order_id_fkey       | FOREIGN KEY     | order_id    | orders           | CASCADE
 order_items_product_id_fkey     | FOREIGN KEY     | product_id  | products         | NO ACTION
 order_items_pkey                | PRIMARY KEY     | order_id    | (null)           | (null)
 order_items_pkey                | PRIMARY KEY     | product_id  | (null)           | (null)
(10 rows)
```

PostgreSQL 18+ reports each NOT NULL constraint in `table_constraints` with type `CHECK` (that is how the standard describes them), so expect one such row per NOT NULL column. `information_schema` shows only objects the current user has privileges on, and it does not know PostgreSQL-specific things (exclusion constraints, partial indexes, `NULLS NOT DISTINCT`, storage parameters). Its views are also slower than the native catalog because they are complex joins.

### pg_catalog (complete)

The core catalog tables: `pg_class` (tables, indexes, sequences, views: everything with columns; `relkind` tells which), `pg_attribute` (columns), `pg_constraint`, `pg_index`, `pg_type`, `pg_namespace` (schemas), `pg_attrdef` (defaults), `pg_description` (comments), `pg_depend` (dependencies). The `regclass` cast turns a name into an OID and back, honouring `search_path`, and helper functions turn catalog entries into SQL text:

```sql
SELECT a.attnum, a.attname, format_type(a.atttypid, a.atttypmod) AS type,
       a.attnotnull AS not_null, pg_get_expr(d.adbin, d.adrelid) AS default_expr,
       a.attidentity AS identity, a.attgenerated AS generated
FROM pg_attribute a
LEFT JOIN pg_attrdef d ON d.adrelid = a.attrelid AND d.adnum = a.attnum
WHERE a.attrelid = 'line_calc'::regclass AND a.attnum > 0 AND NOT a.attisdropped
ORDER BY a.attnum;
```

```text
 attnum |  attname   |     type      | not_null |                     default_expr                      | identity | generated 
--------+------------+---------------+----------+-------------------------------------------------------+----------+-----------
      1 | order_id   | integer       | t        | (null)                                                |          | 
      2 | product_id | integer       | t        | (null)                                                |          | 
      3 | quantity   | integer       | t        | (null)                                                |          | 
      4 | unit_price | numeric(10,2) | t        | (null)                                                |          | 
      5 | line_total | numeric(12,2) | f        | ((quantity)::numeric * unit_price)                    |          | s
      6 | vat        | numeric(12,2) | f        | round((((quantity)::numeric * unit_price) * 0.22), 2) |          | v
(6 rows)
```

`attnum > 0` skips system columns (`ctid`, `xmin`, ...); `attisdropped` hides dropped columns, which stay in the catalog. `attgenerated` is `s` for stored and `v` for virtual.

Table and index definitions as SQL, and sizes:

```sql
SELECT indexrelid::regclass AS index, pg_get_indexdef(indexrelid) AS definition
FROM pg_index WHERE indrelid = 'orders'::regclass;
SELECT c.relname, c.relkind, c.reltuples::bigint AS est_rows,
       pg_size_pretty(pg_total_relation_size(c.oid)) AS total_size
FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'public' AND c.relkind IN ('r', 'p') AND c.relname IN ('orders', 'order_items', 'big')
ORDER BY pg_total_relation_size(c.oid) DESC;
```

```text
         index          |                                   definition                                   
------------------------+--------------------------------------------------------------------------------
 orders_pkey            | CREATE UNIQUE INDEX orders_pkey ON public.orders USING btree (order_id)
 orders_customer_id_idx | CREATE INDEX orders_customer_id_idx ON public.orders USING btree (customer_id)
(2 rows)

   relname   | relkind | est_rows | total_size 
-------------+---------+----------+------------
 big         | r       |   100000 | 11 MB
 orders      | r       |       -1 | 48 kB
 order_items | r       |       -1 | 40 kB
(3 rows)
```

`reltuples` is an estimate maintained by `VACUUM`/`ANALYZE` (`-1` means "never analysed"). PostgreSQL has no `SHOW CREATE TABLE`; use `pg_dump --schema-only --table=orders dbname` to get the full DDL, or build it from the functions above.

The OIDs in such output differ on every installation. Dependencies, for example "what would `DROP ... CASCADE` remove":

```sql
SELECT classid::regclass AS catalog, objid, deptype,
       pg_describe_object(classid, objid, objsubid) AS dependent_object
FROM pg_depend
WHERE refobjid = 'customers'::regclass AND deptype = 'n';
```

```text
    catalog    | objid | deptype |                       dependent_object                        
---------------+-------+---------+---------------------------------------------------------------
 pg_constraint | 16465 | n       | constraint orders_customer_id_fkey on table orders
 pg_constraint | 66709 | n       | constraint product_review_customer_fk on table product_review
 pg_constraint | 66918 | n       | constraint coupon_customer_id_fkey on table coupon
 pg_constraint | 66931 | n       | constraint coupon2_customer_id_fkey on table coupon2
(4 rows)
```

### MySQL and MariaDB

`SHOW CREATE TABLE` returns the exact DDL (normalised); `DESCRIBE` (= `SHOW COLUMNS`) a compact column list; `SHOW INDEX FROM t`, `SHOW TABLE STATUS`; and `information_schema` with MySQL extensions (`column_type` with the full type, `extra` for AUTO_INCREMENT/generated/ON UPDATE, `check_constraints`).

MySQL 8.4:

```sql
DESCRIBE order_items;
SHOW CREATE TABLE order_items\G
SELECT column_name, column_type, is_nullable, column_key, column_default, extra
FROM information_schema.columns
WHERE table_schema = 'g02' AND table_name = 'products' ORDER BY ordinal_position;
SELECT constraint_name, check_clause FROM information_schema.check_constraints WHERE constraint_schema = 'g02' AND constraint_name LIKE 'products%';
SELECT constraint_name, table_name, referenced_table_name, delete_rule
FROM information_schema.referential_constraints WHERE constraint_schema = 'g02' ORDER BY table_name;
```

```text
+------------+---------------+------+-----+---------+-------+
| Field      | Type          | Null | Key | Default | Extra |
+------------+---------------+------+-----+---------+-------+
| order_id   | int           | NO   | PRI | NULL    |       |
| product_id | int           | NO   | PRI | NULL    |       |
| quantity   | int           | NO   |     | NULL    |       |
| unit_price | decimal(10,2) | NO   |     | NULL    |       |
+------------+---------------+------+-----+---------+-------+
*************************** 1. row ***************************
       Table: order_items
Create Table: CREATE TABLE `order_items` (
  `order_id` int NOT NULL,
  `product_id` int NOT NULL,
  `quantity` int NOT NULL,
  `unit_price` decimal(10,2) NOT NULL,
  PRIMARY KEY (`order_id`,`product_id`),
  KEY `product_id` (`product_id`),
  CONSTRAINT `order_items_ibfk_1` FOREIGN KEY (`order_id`) REFERENCES `orders` (`order_id`) ON DELETE CASCADE,
  CONSTRAINT `order_items_ibfk_2` FOREIGN KEY (`product_id`) REFERENCES `products` (`product_id`),
  CONSTRAINT `order_items_chk_1` CHECK ((`quantity` > 0)),
  CONSTRAINT `order_items_chk_2` CHECK ((`unit_price` >= 0))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
+--------------+---------------+-------------+------------+----------------+----------------+
| COLUMN_NAME  | COLUMN_TYPE   | IS_NULLABLE | COLUMN_KEY | COLUMN_DEFAULT | EXTRA          |
+--------------+---------------+-------------+------------+----------------+----------------+
| product_id   | int           | NO          | PRI        | NULL           | auto_increment |
| sku          | varchar(20)   | NO          | UNI        | NULL           |                |
| name         | varchar(200)  | NO          |            | NULL           |                |
| category_id  | int           | NO          | MUL        | NULL           |                |
| price        | decimal(10,2) | NO          |            | NULL           |                |
| stock        | int           | NO          |            | 0              |                |
| attributes   | json          | NO          |            | NULL           |                |
| discontinued | tinyint(1)    | NO          |            | 0              |                |
+--------------+---------------+-------------+------------+----------------+----------------+
+-----------------+----------------+
| CONSTRAINT_NAME | CHECK_CLAUSE   |
+-----------------+----------------+
| products_chk_1  | (`price` >= 0) |
| products_chk_2  | (`stock` >= 0) |
+-----------------+----------------+
+----------------------------+----------------+-----------------------+-------------+
| CONSTRAINT_NAME            | TABLE_NAME     | REFERENCED_TABLE_NAME | DELETE_RULE |
+----------------------------+----------------+-----------------------+-------------+
| categories_ibfk_1          | categories     | categories            | NO ACTION   |
| employees_ibfk_1           | employees      | employees             | NO ACTION   |
| order_items_ibfk_1         | order_items    | orders                | CASCADE     |
| order_items_ibfk_2         | order_items    | products              | NO ACTION   |
| orders_ibfk_1              | orders         | customers             | NO ACTION   |
| product_review_customer_fk | product_review | customers             | NO ACTION   |
| product_review_product_fk  | product_review | products              | CASCADE     |
| products_ibfk_1            | products       | categories            | NO ACTION   |
+----------------------------+----------------+-----------------------+-------------+
```

Note in `SHOW CREATE TABLE` the generated names `order_items_chk_1`, `order_items_ibfk_1`, and the index `KEY product_id` that InnoDB created automatically for the foreign key. In `DESCRIBE` and `column_key`, `PRI`, `UNI` and `MUL` summarise whether a column is the first column of the primary key, of a unique index, or of a non-unique index.

### SQLite

The schema is stored as the original `CREATE` statements in the `sqlite_schema` table (older name `sqlite_master`, still accepted). The pragmas expose parsed information, and each has a table-valued function form (`pragma_table_info('t')`) that can be joined and filtered:

SQLite 3.55:

```sql
SELECT type, name, tbl_name FROM sqlite_schema WHERE tbl_name = 'order_items';
SELECT sql FROM sqlite_schema WHERE name = 'order_items';
PRAGMA table_info(order_items);
PRAGMA foreign_key_list(order_items);
PRAGMA index_list(customers);
SELECT m.name AS table_name, p.name AS column_name, p.type, p."notnull", p.pk
FROM sqlite_schema m JOIN pragma_table_info(m.name) p
WHERE m.type = 'table' AND m.name IN ('categories', 'customers')
ORDER BY m.name, p.cid;
```

```text
╭───────┬────────────────────────────────┬─────────────╮
│ type  │              name              │  tbl_name   │
╞═══════╪════════════════════════════════╪═════════════╡
│ table │ order_items                    │ order_items │
│ index │ sqlite_autoindex_order_items_1 │ order_items │
│ index │ order_items_product_id_idx     │ order_items │
╰───────┴────────────────────────────────┴─────────────╯
╭───────────────────────────────────────────────────────────────────────────────────╮
│                                        sql                                        │
╞═══════════════════════════════════════════════════════════════════════════════════╡
│ CREATE TABLE order_items (                                                        │
│     order_id     INTEGER NOT NULL REFERENCES orders (order_id) ON DELETE CASCADE, │
│     product_id   INTEGER NOT NULL REFERENCES products (product_id),               │
│     quantity     INTEGER NOT NULL CHECK (quantity > 0),                           │
│     unit_price   REAL    NOT NULL CHECK (unit_price >= 0),                        │
│     PRIMARY KEY (order_id, product_id)                                            │
│ ) STRICT                                                                          │
╰───────────────────────────────────────────────────────────────────────────────────╯
╭─────┬────────────┬─────────┬─────────┬────────────┬────╮
│ cid │    name    │  type   │ notnull │ dflt_value │ pk │
╞═════╪════════════╪═════════╪═════════╪════════════╪════╡
│   0 │ order_id   │ INTEGER │       1 │            │  1 │
│   1 │ product_id │ INTEGER │       1 │            │  2 │
│   2 │ quantity   │ INTEGER │       1 │            │  0 │
│   3 │ unit_price │ REAL    │       1 │            │  0 │
╰─────┴────────────┴─────────┴─────────┴────────────┴────╯
╭────┬─────┬──────────┬────────────┬────────────┬───────────┬───────────┬───────╮
│ id │ seq │  table   │    from    │     to     │ on_update │ on_delete │ match │
╞════╪═════╪══════════╪════════════╪════════════╪═══════════╪═══════════╪═══════╡
│  0 │   0 │ products │ product_id │ product_id │ NO ACTION │ NO ACTION │ NONE  │
│  1 │   0 │ orders   │ order_id   │ order_id   │ NO ACTION │ CASCADE   │ NONE  │
╰────┴─────┴──────────┴────────────┴────────────┴───────────┴───────────┴───────╯
╭─────┬──────────────────────────────┬────────┬────────┬─────────╮
│ seq │             name             │ unique │ origin │ partial │
╞═════╪══════════════════════════════╪════════╪════════╪═════════╡
│   0 │ sqlite_autoindex_customers_1 │      1 │ u      │       0 │
╰─────┴──────────────────────────────┴────────┴────────┴─────────╯
╭────────────┬─────────────┬─────────┬─────────┬────╮
│ table_name │ column_name │  type   │ notnull │ pk │
╞════════════╪═════════════╪═════════╪═════════╪════╡
│ categories │ category_id │ INTEGER │       0 │  1 │
│ categories │ name        │ TEXT    │       1 │  0 │
│ categories │ parent_id   │ INTEGER │       0 │  0 │
│ customers  │ customer_id │ INTEGER │       0 │  1 │
│ customers  │ name        │ TEXT    │       1 │  0 │
│ customers  │ email       │ TEXT    │       1 │  0 │
│ customers  │ country     │ TEXT    │       1 │  0 │
│ customers  │ city        │ TEXT    │       0 │  0 │
│ customers  │ created_at  │ TEXT    │       1 │  0 │
╰────────────┴─────────────┴─────────┴─────────┴────╯
```

`PRAGMA table_xinfo` also lists generated and hidden columns; `PRAGMA table_list` (3.37+) shows each table's type, column count and whether it is STRICT or WITHOUT ROWID. In the sqlite3 shell, `.schema t` prints the DDL and `.tables` lists tables.

```sql
SELECT schema, name, type, ncol, wr AS without_rowid, strict
FROM pragma_table_list WHERE name IN ('customers', 'country_name', 'affinity_demo', 'product_review');
```

```text
╭────────┬────────────────┬───────┬──────┬───────────────┬────────╮
│ schema │      name      │ type  │ ncol │ without_rowid │ strict │
╞════════╪════════════════╪═══════╪══════╪═══════════════╪════════╡
│ main   │ country_name   │ table │    2 │             1 │      1 │
│ main   │ product_review │ table │    8 │             0 │      1 │
│ main   │ affinity_demo  │ table │    6 │             0 │      0 │
│ main   │ customers      │ table │    6 │             0 │      1 │
╰────────┴────────────────┴───────┴──────┴───────────────┴────────╯
```

```sql
PRAGMA table_xinfo(product_review);
```

```text
╭─────┬─────────────┬─────────┬─────────┬──────────────────────────────────────┬────┬────────╮
│ cid │    name     │  type   │ notnull │              dflt_value              │ pk │ hidden │
╞═════╪═════════════╪═════════╪═════════╪══════════════════════════════════════╪════╪════════╡
│   0 │ review_id   │ INTEGER │       0 │                                      │  1 │      0 │
│   1 │ product_id  │ INTEGER │       1 │                                      │  0 │      0 │
│   2 │ customer_id │ INTEGER │       1 │                                      │  0 │      0 │
│   3 │ rating      │ INTEGER │       1 │                                      │  0 │      0 │
│   4 │ title       │ TEXT    │       1 │ ''                                   │  0 │      0 │
│   5 │ body        │ TEXT    │       0 │                                      │  0 │      0 │
│   6 │ created_at  │ TEXT    │       1 │ strftime('%Y-%m-%d %H:%M:%f', 'now') │  0 │      0 │
│   7 │ body_length │ INTEGER │       0 │                                      │  0 │      3 │
╰─────┴─────────────┴─────────┴─────────┴──────────────────────────────────────┴────┴────────╯
```

In `table_xinfo`, `hidden` is 2 for a virtual and 3 for a stored generated column.

### Catalog comparison

| Question | PostgreSQL | MySQL / MariaDB | SQLite |
|---|---|---|---|
| List tables | `\dt`, `pg_tables`, `information_schema.tables` | `SHOW TABLES`, `information_schema.tables` | `.tables`, `sqlite_schema WHERE type = 'table'` |
| Columns | `\d t`, `information_schema.columns`, `pg_attribute` | `DESCRIBE t`, `information_schema.columns` | `PRAGMA table_info(t)` / `table_xinfo` |
| Full DDL | `pg_dump -s -t t` | `SHOW CREATE TABLE t` | `sqlite_schema.sql`, `.schema t` |
| Constraints | `pg_constraint` + `pg_get_constraintdef()` | `information_schema.table_constraints`, `check_constraints` | parse `sqlite_schema.sql`; `PRAGMA foreign_key_list` |
| Indexes | `\di`, `pg_indexes`, `pg_get_indexdef()` | `SHOW INDEX FROM t` | `PRAGMA index_list(t)`, `index_info` |
| Comments | `obj_description()`, `col_description()` | `information_schema.*.*_comment` | none |
| Size | `pg_total_relation_size()` | `information_schema.tables.data_length` | `dbstat` virtual table |

## Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Money in `float`/`double`/`REAL` | Totals off by a cent; `0.1 + 0.2 <> 0.3` | `numeric(p,s)`/`DECIMAL(p,s)` or integer cents; SQLite: integer cents |
| MySQL `DECIMAL` without precision | All decimals rounded away (`DECIMAL(10,0)`) | Always write `DECIMAL(p,s)` |
| `round()` on a float | 2.5 rounds to 2 (half to even) | Round `numeric` values, or cast first |
| Integer division | `7 / 2 = 3` in PostgreSQL/SQLite, `3.5000` in MySQL | Cast an operand to `numeric`; use `DIV` in MySQL for integer division |
| MySQL running without strict mode | Values silently clamped/truncated, zero dates | Keep `STRICT_TRANS_TABLES` in `sql_mode`; check `SHOW WARNINGS` |
| `UNSIGNED` arithmetic in MySQL | Error 1690 when a difference would be negative | Use signed types with `CHECK (col >= 0)` |
| `utf8` in MySQL/MariaDB | Emoji rejected: "Incorrect string value" | `utf8mb4` for tables and the connection (`SET NAMES utf8mb4`) |
| Case-insensitive default collation in MySQL | `'Alice' = 'alice'`, unique key rejects case variants | Choose `_as_cs`/`_bin` collations where case matters |
| Assuming case-insensitive comparison in PostgreSQL | Duplicate emails differing in case | Nondeterministic ICU collation, `citext`, or unique index on `lower()` |
| libc collations on Alpine/musl or after a glibc upgrade | Wrong sort order or corrupted indexes | ICU or builtin provider; `REINDEX` + `REFRESH VERSION` after upgrades |
| `char(n)` | Padding, odd comparisons and lengths | `text`/`varchar` with a CHECK |
| `timestamp` (without time zone) for events | Times shift by hours between clients or after DST | `timestamptz` (PostgreSQL), `TIMESTAMP` or UTC `DATETIME` (MySQL) |
| Grouping `timestamptz` by `::date` | Daily totals change with the session `TimeZone` | `(ts AT TIME ZONE 'zone')::date` |
| `'UTC+2'` as a time zone | Off by 4 hours (POSIX sign is inverted) | Named zones (`'Europe/Rome'`) or `INTERVAL '+02:00'` |
| MySQL `TIMESTAMP` for future dates | Error after 2038-01-19 | `DATETIME` (store UTC) |
| SQLite date arithmetic | `'2026-01-31' + 1 month` = 3 March; invalid dates normalised | `'floor'` modifier; CHECK with `datetime()` |
| `BOOLEAN` in MySQL compared with `= TRUE` | Rows with value 2 not matched | `WHERE flag` / `IS TRUE`, or `CHECK (flag IN (0,1))` |
| Non-STRICT SQLite tables | Text in integer columns, `'007'` becomes 7 in a `STRING` column | `STRICT` tables; declare text as `TEXT` |
| SQLite foreign keys off | Orphan rows accepted silently | `PRAGMA foreign_keys = ON` on every connection; audit with `PRAGMA foreign_key_check` |
| SQLite `PRIMARY KEY` allows NULL | Several rows with NULL key | `NOT NULL`, STRICT or WITHOUT ROWID tables |
| CHECK and NULL | `CHECK (qty > 0)` accepts NULL | Add `NOT NULL` |
| UNIQUE with nullable columns | Duplicate "generic" rows with NULL | `NULLS NOT DISTINCT`, partial unique index, or COALESCE generated column (MySQL) |
| Multi-column FK with `MATCH SIMPLE` | References to non-existent parents accepted when one column is NULL | `MATCH FULL` or NOT NULL columns |
| No index on FK columns | Slow deletes on the parent, slow joins | Index the referencing columns (PostgreSQL does not do it for you) |
| Identity `BY DEFAULT` / `serial` + manual IDs | "duplicate key" on later inserts | Use `ALWAYS`; after bulk loads `setval(...)` to `max(id)` |
| Expecting gap-free sequences | Missing invoice numbers | Gaps are normal; use a counter row for legal numbering |
| `CREATE TABLE IF NOT EXISTS` in migrations | Old table definition silently kept | Versioned migrations; inspect the catalog |
| `CREATE TABLE AS` to copy a table | No PK, defaults, constraints, identity | `CREATE TABLE ... (LIKE ... INCLUDING ALL)` then `INSERT ... SELECT` |
| `ALTER TABLE` on a busy table without `lock_timeout` | Whole application stalls behind a lock queue | `SET lock_timeout`; retry; prefer instant operations |
| `ALTER COLUMN TYPE` rewriting a big table | Hours of ACCESS EXCLUSIVE lock | New column + batched backfill + swap |
| Adding CHECK/FK to a big table | Long blocking scan | `NOT VALID`, then `VALIDATE CONSTRAINT` |
| MySQL `MODIFY COLUMN` | NOT NULL, default or comment silently dropped | Restate the full column definition |
| DDL in MySQL transactions | Half-applied migration after a failure | Each DDL commits; make migrations idempotent and small |
| `TRUNCATE ... CASCADE` | Many more tables emptied than intended | Read the NOTICE list; truncate explicit table lists |
| `FOREIGN_KEY_CHECKS = 0` in MySQL | Orphans never detected later | Re-check with a query after loading |
| PostgreSQL `money` type | Locale-dependent I/O, truncating division | `numeric` + currency column |
| Enum value removal | No `DROP VALUE` in PostgreSQL; MySQL rebuilds the table | Lookup table or CHECK when the list changes often |

## Cheat sheet

```sql
-- Types (PostgreSQL)
smallint | integer | bigint                 numeric(p,s) | real | double precision
text | varchar(n) | char(n)                 boolean
date | time | timestamp | timestamptz | interval
uuid (uuidv4(), uuidv7())                   bytea
CREATE TYPE s AS ENUM ('a','b');            ALTER TYPE s ADD VALUE 'c' AFTER 'b';
CREATE DOMAIN d AS text CHECK (VALUE <> '');
CREATE TYPE pair AS (x int, y int);         SELECT (col).x ...
CREATE COLLATION ci (provider = icu, locale = 'und-u-ks-level2', deterministic = false);
col text COLLATE ci                         ORDER BY col COLLATE "C"

-- Casts and time zones
CAST(x AS t)   x::t   t 'literal'           pg_typeof(x)   -- SQLite: typeof(x)
ts_tz AT TIME ZONE 'Europe/Rome'  -> timestamp (wall clock)
ts    AT TIME ZONE 'Europe/Rome'  -> timestamptz (instant)
SET TimeZone = 'UTC';                       -- MySQL: SET time_zone = '+00:00';

-- CREATE TABLE
CREATE [TEMP | UNLOGGED] TABLE [IF NOT EXISTS] s.t (
  id      bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,   -- MySQL: BIGINT AUTO_INCREMENT PRIMARY KEY
  code    text NOT NULL UNIQUE,                              -- SQLite: INTEGER PRIMARY KEY
  qty     integer NOT NULL DEFAULT 0 CHECK (qty >= 0),
  total   numeric(12,2) GENERATED ALWAYS AS (qty * price) STORED,  -- or VIRTUAL
  parent  bigint REFERENCES t (id) ON DELETE CASCADE,
  CONSTRAINT t_code_ck CHECK (code ~ '^[A-Z]+$'),
  CONSTRAINT t_a_b_key UNIQUE NULLS NOT DISTINCT (a, b),
  CONSTRAINT t_fk FOREIGN KEY (a, b) REFERENCES p (a, b) MATCH FULL
      ON DELETE SET NULL (b) ON UPDATE CASCADE DEFERRABLE INITIALLY DEFERRED,
  CONSTRAINT t_ex EXCLUDE USING gist (room WITH =, during WITH &&),
  PRIMARY KEY (id, valid WITHOUT OVERLAPS)                   -- temporal key, PG 18+
) [ON COMMIT DROP] [WITH (fillfactor = 90)];
-- MySQL: ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='...';
-- SQLite: ) STRICT, WITHOUT ROWID;
CREATE TABLE t2 AS SELECT ... [WITH NO DATA];
CREATE TABLE t3 (LIKE t INCLUDING ALL);     -- MySQL: CREATE TABLE t3 LIKE t;

-- Schemas
CREATE SCHEMA s;  SET search_path = s, public;  ALTER TABLE t SET SCHEMA s;

-- Sequences / identity
CREATE SEQUENCE q START 1 INCREMENT 1 CACHE 1;  nextval('q')  currval('q')  setval('q', n, false)
SELECT setval(pg_get_serial_sequence('t','id'), max(id)) FROM t;
ALTER TABLE t ALTER COLUMN id RESTART WITH 1000;
INSERT INTO t (id, ...) OVERRIDING SYSTEM VALUE VALUES (...);
-- MySQL: LAST_INSERT_ID(); ALTER TABLE t AUTO_INCREMENT = 1000;   SQLite: last_insert_rowid()

-- Constraints after the fact
ALTER TABLE t ADD CONSTRAINT c CHECK (...) NOT VALID;  ALTER TABLE t VALIDATE CONSTRAINT c;
ALTER TABLE t ADD CONSTRAINT c FOREIGN KEY (x) REFERENCES p NOT VALID;
CREATE UNIQUE INDEX CONCURRENTLY i ON t (x);  ALTER TABLE t ADD CONSTRAINT u UNIQUE USING INDEX i;
SET CONSTRAINTS c DEFERRED;                   -- inside a transaction
ALTER TABLE t DROP CONSTRAINT [IF EXISTS] c;  ALTER TABLE t RENAME CONSTRAINT a TO b;

-- ALTER TABLE
SET lock_timeout = '3s';
ALTER TABLE t ADD COLUMN c text [NOT NULL DEFAULT 'x'], DROP COLUMN d, RENAME COLUMN a TO b;
ALTER TABLE t ALTER COLUMN c TYPE integer USING c::integer;
ALTER TABLE t ALTER COLUMN c SET DEFAULT 0 | DROP DEFAULT | SET NOT NULL | DROP NOT NULL;
ALTER TABLE t RENAME TO t_new;   ALTER TABLE t SET LOGGED | UNLOGGED;
-- MySQL: ALTER TABLE t ADD COLUMN c INT, ALGORITHM=INSTANT;  MODIFY COLUMN c BIGINT NOT NULL;
-- SQLite: ADD/DROP/RENAME COLUMN, ADD/DROP CONSTRAINT (CHECK), SET/DROP NOT NULL; else rebuild table

-- DROP / TRUNCATE / COMMENT
DROP TABLE [IF EXISTS] a, b [CASCADE];
TRUNCATE a, b [RESTART IDENTITY] [CASCADE];
COMMENT ON TABLE t IS '...';  COMMENT ON COLUMN t.c IS '...';   -- MySQL: COMMENT '...' clauses

-- Catalog
\d t   \d+ t   \dt   \dn   \dT   \dD          -- psql
SELECT * FROM information_schema.columns WHERE table_name = 't';
SELECT conname, pg_get_constraintdef(oid) FROM pg_constraint WHERE conrelid = 't'::regclass;
SHOW CREATE TABLE t;  DESCRIBE t;  SHOW INDEX FROM t;          -- MySQL / MariaDB
SELECT sql FROM sqlite_schema WHERE name = 't';  PRAGMA table_info(t);  PRAGMA foreign_key_list(t);
```

## Official references

PostgreSQL 19:

- Data types: https://www.postgresql.org/docs/19/datatype.html (numeric https://www.postgresql.org/docs/19/datatype-numeric.html, character https://www.postgresql.org/docs/19/datatype-character.html, date/time https://www.postgresql.org/docs/19/datatype-datetime.html, UUID https://www.postgresql.org/docs/19/datatype-uuid.html, enum https://www.postgresql.org/docs/19/datatype-enum.html, composite https://www.postgresql.org/docs/19/rowtypes.html, money https://www.postgresql.org/docs/19/datatype-money.html)
- Collation support: https://www.postgresql.org/docs/19/collation.html
- Table basics, defaults, generated columns, constraints: https://www.postgresql.org/docs/19/ddl.html (https://www.postgresql.org/docs/19/ddl-constraints.html, https://www.postgresql.org/docs/19/ddl-generated-columns.html, https://www.postgresql.org/docs/19/ddl-identity-columns.html)
- Schemas and search_path: https://www.postgresql.org/docs/19/ddl-schemas.html
- CREATE TABLE: https://www.postgresql.org/docs/19/sql-createtable.html; ALTER TABLE: https://www.postgresql.org/docs/19/sql-altertable.html; CREATE TABLE AS: https://www.postgresql.org/docs/19/sql-createtableas.html
- CREATE DOMAIN: https://www.postgresql.org/docs/19/sql-createdomain.html; CREATE TYPE: https://www.postgresql.org/docs/19/sql-createtype.html; CREATE SEQUENCE: https://www.postgresql.org/docs/19/sql-createsequence.html; sequence functions: https://www.postgresql.org/docs/19/functions-sequence.html
- TRUNCATE: https://www.postgresql.org/docs/19/sql-truncate.html; DROP TABLE: https://www.postgresql.org/docs/19/sql-droptable.html; COMMENT: https://www.postgresql.org/docs/19/sql-comment.html
- Explicit locking (lock modes per command): https://www.postgresql.org/docs/19/explicit-locking.html
- System catalogs: https://www.postgresql.org/docs/19/catalogs.html; information schema: https://www.postgresql.org/docs/19/information-schema.html; psql: https://www.postgresql.org/docs/19/app-psql.html

MySQL 8.4:

- Data types: https://dev.mysql.com/doc/refman/8.4/en/data-types.html
- Character sets and collations: https://dev.mysql.com/doc/refman/8.4/en/charset.html
- Strict SQL mode: https://dev.mysql.com/doc/refman/8.4/en/sql-mode.html
- CREATE TABLE: https://dev.mysql.com/doc/refman/8.4/en/create-table.html (CHECK: https://dev.mysql.com/doc/refman/8.4/en/create-table-check-constraints.html, generated columns: https://dev.mysql.com/doc/refman/8.4/en/create-table-generated-columns.html, foreign keys: https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html)
- ALTER TABLE: https://dev.mysql.com/doc/refman/8.4/en/alter-table.html; online DDL: https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-operations.html
- AUTO_INCREMENT: https://dev.mysql.com/doc/refman/8.4/en/innodb-auto-increment-handling.html
- Time zone support: https://dev.mysql.com/doc/refman/8.4/en/time-zone-support.html
- INFORMATION_SCHEMA: https://dev.mysql.com/doc/refman/8.4/en/information-schema.html

MariaDB 11.4:

- Data types: https://mariadb.com/kb/en/data-types/ (UUID: https://mariadb.com/kb/en/uuid-data-type/)
- Character sets and collations: https://mariadb.com/kb/en/character-sets/
- CREATE TABLE: https://mariadb.com/kb/en/create-table/; ALTER TABLE: https://mariadb.com/kb/en/alter-table/
- CREATE SEQUENCE: https://mariadb.com/kb/en/create-sequence/
- Application-time periods (WITHOUT OVERLAPS): https://mariadb.com/kb/en/application-time-periods/

SQLite:

- Datatypes and type affinity: https://www.sqlite.org/datatype3.html
- STRICT tables: https://www.sqlite.org/stricttables.html
- CREATE TABLE: https://www.sqlite.org/lang_createtable.html; ALTER TABLE: https://www.sqlite.org/lang_altertable.html
- rowid tables and AUTOINCREMENT: https://www.sqlite.org/rowidtable.html, https://www.sqlite.org/autoinc.html
- WITHOUT ROWID: https://www.sqlite.org/withoutrowid.html
- Foreign keys: https://www.sqlite.org/foreignkeys.html
- Generated columns: https://www.sqlite.org/gencol.html
- Date and time functions: https://www.sqlite.org/lang_datefunc.html
- PRAGMA statements: https://www.sqlite.org/pragma.html; schema table: https://www.sqlite.org/schematab.html
