# JSON, Arrays, Full-Text Search and Special Types

Relational databases have long since stopped being "tables of scalars only". PostgreSQL in particular ships a
document type (`jsonb`) with its own query language, real arrays, a full-text search engine, trigram fuzzy matching,
range types with exclusion constraints, network address types and more. MySQL, MariaDB and SQLite cover a useful
subset of the same ground with different syntax. This guide covers those "non-scalar" and special-purpose types in
depth: how to store them, query them, modify them, index them, and when you should not use them at all.

The basic type system (numeric, text, date/time, boolean, constraints) is covered in
[Data types, tables and constraints](02-data-types-tables-and-constraints.md); index internals and `EXPLAIN` are in
[Indexes, query planning and performance](10-indexes-query-planning-and-performance.md); the normalization trade-offs
behind "should this be JSON or columns?" are discussed at length in
[Database design and modeling](09-database-design-and-modeling.md). The examples use the shared shop schema from
[the sample database](00-sample-database.md), especially the `products.attributes` JSONB column, plus a few tables
created here for documents, articles and bookings.

> **Every example was run.** PostgreSQL 19.0 is the primary dialect; MySQL 8.4.13, MariaDB 11.4.14 and SQLite 3.55.0
> are shown where they differ. Outputs are real, copied from the runs (psql aligned output, `mysql --table`,
> `sqlite3 -box`). psql shows NULL as `(null)`. Snippets for SQL Server 2025 and Oracle 23ai are marked "not run".

## Table of Contents

1. [JSON in PostgreSQL: json vs jsonb](#1-json-in-postgresql-json-vs-jsonb)
2. [Reading JSON: the arrow operators and subscripts](#2-reading-json-the-arrow-operators-and-subscripts)
3. [Containment and key existence](#3-containment-and-key-existence)
4. [Building JSON from relational data](#4-building-json-from-relational-data)
5. [Modifying jsonb values](#5-modifying-jsonb-values)
6. [Expanding JSON into rows](#6-expanding-json-into-rows)
7. [SQL/JSON standard functions](#7-sqljson-standard-functions)
8. [jsonpath](#8-jsonpath)
9. [Indexing JSON](#9-indexing-json)
10. [JSON or columns?](#10-json-or-columns)
11. [JSON in MySQL and MariaDB](#11-json-in-mysql-and-mariadb)
12. [JSON in SQLite](#12-json-in-sqlite)
13. [PostgreSQL arrays](#13-postgresql-arrays)
14. [Arrays in other dialects](#14-arrays-in-other-dialects)
15. [Full-text search in PostgreSQL](#15-full-text-search-in-postgresql)
16. [Fuzzy search with pg_trgm](#16-fuzzy-search-with-pg_trgm)
17. [Full-text search in MySQL, MariaDB and SQLite](#17-full-text-search-in-mysql-mariadb-and-sqlite)
18. [Range and multirange types](#18-range-and-multirange-types)
19. [Other special types: hstore, network, geometric, uuid, enums](#19-other-special-types-hstore-network-geometric-uuid-enums)
20. [Common pitfalls](#common-pitfalls)
21. [Cheat sheet](#cheat-sheet)
22. [Official references](#official-references)

## 1. JSON in PostgreSQL: json vs jsonb

PostgreSQL has two JSON types. Both validate their input, but they store it very differently:

| | `json` | `jsonb` |
|---|---|---|
| Storage | the input text, verbatim | a decomposed binary tree |
| Whitespace, key order | preserved | discarded; keys stored sorted (shorter keys first, then bytewise) |
| Duplicate keys | preserved (all of them) | last one wins |
| Parse cost | on every access | once, at input |
| Equality operator `=` | none | yes (so `DISTINCT`, `GROUP BY`, `UNIQUE`, B-tree work) |
| Containment `@>`, existence `?` | no | yes |
| GIN indexing | no | yes |
| Numbers | kept as text | stored as `numeric` (so `1.0` and `1.00` compare equal) |

Rule of thumb: use `jsonb`. Use `json` only when you must reproduce the exact input text (for example, an audit log of
payloads you received, where key order or duplicate keys are evidence).

```sql
SELECT '{"b": 1, "a": 2, "a": 3}'::json  AS as_json,
       '{"b": 1, "a": 2, "a": 3}'::jsonb AS as_jsonb;
```

```text
         as_json          |     as_jsonb     
--------------------------+------------------
 {"b": 1, "a": 2, "a": 3} | {"a": 3, "b": 1}
(1 row)
```

The `json` value kept everything including the duplicate `"a"`; the `jsonb` value kept only the last `"a"` and
reordered the keys. Numbers in `jsonb` are `numeric`, which matters for equality:

```sql
SELECT '{"x": 1.0}'::jsonb = '{"x": 1.00}'::jsonb AS numerically_equal,
       '{"x": 1.0}'::jsonb                         AS shown;
```

```text
 numerically_equal |   shown    
-------------------+------------
 t                 | {"x": 1.0}
(1 row)
```

Equal, yet each value remembers its own scale for display. `json` has no `=` operator at all:

```sql
SELECT '{"x":1}'::json = '{"x":1}'::json;
```

```text
ERROR:  operator does not exist: json = json
LINE 1: SELECT '{"x":1}'::json = '{"x":1}'::json;
                               ^
DETAIL:  No operator of that name accepts the given argument types.
HINT:  You might need to add explicit type casts.
```

Invalid input is rejected at insert time, with the position of the problem:

```sql
SELECT '{"brand": "Nimbus",}'::jsonb;
```

```text
ERROR:  invalid input syntax for type json
LINE 1: SELECT '{"brand": "Nimbus",}'::jsonb;
               ^
DETAIL:  Expected string, but found "}".
CONTEXT:  JSON data, line 1: {"brand": "Nimbus",}
```

A JSON `null` is not an SQL `NULL`. `'null'::jsonb` is a perfectly valid, non-NULL jsonb value whose JSON type is
`null`. This distinction shows up everywhere below:

```sql
SELECT 'null'::jsonb IS NULL           AS json_null_is_sql_null,
       jsonb_typeof('null'::jsonb)     AS json_type,
       jsonb_typeof(NULL::jsonb)       AS sql_null_type;
```

```text
 json_null_is_sql_null | json_type | sql_null_type 
-----------------------+-----------+---------------
 f                     | null      | (null)
(1 row)
```

`jsonb_typeof` (and `json_typeof`) reports one of `object`, `array`, `string`, `number`, `boolean`, `null`.
Here is what the shop data looks like:

```sql
SELECT product_id, sku, attributes, jsonb_typeof(attributes) AS type
FROM products
ORDER BY product_id;
```

```text
 product_id |   sku   |                      attributes                       |  type  
------------+---------+-------------------------------------------------------+--------
          1 | LAP-001 | {"brand": "Nimbus", "color": "silver", "ram_gb": 16}  | object
          2 | LAP-002 | {"brand": "Nimbus", "color": "grey", "ram_gb": 32}    | object
          3 | LAP-003 | {"brand": "Orbit", "ram_gb": 8}                       | object
          4 | ACC-001 | {"brand": "Orbit", "wireless": true}                  | object
          5 | ACC-002 | {"brand": "Keyz", "layout": "ISO"}                    | object
          6 | ACC-003 | {"brand": "Orbit", "ports": 7}                        | object
          7 | AUD-001 | {"brand": "Sonora", "wireless": true}                 | object
          8 | AUD-002 | {"brand": "Sonora", "color": "red", "wireless": true} | object
          9 | KIT-001 | {"bar": 15, "brand": "Caffè"}                         | object
         10 | KIT-002 | {"brand": "Edge"}                                     | object
         11 | KIT-003 | {"brand": "Edge", "diameter_cm": 28}                  | object
         12 | HOM-001 | {"brand": "Lumo", "color": "black"}                   | object
         13 | BOK-001 | {"pages": 380, "language": "en"}                      | object
         14 | BOK-002 | {"pages": 370, "language": "en"}                      | object
         15 | BOK-003 | {"pages": 512, "language": "it"}                      | object
(15 rows)
```

The keys come back in jsonb's storage order, not the order they were inserted in: shorter keys first, then
bytewise. That is why `"bar"` precedes `"brand"` in KIT-001 and `"pages"` precedes `"language"` in the books. Never
rely on key order in `jsonb`.

## 2. Reading JSON: the arrow operators and subscripts

| Operator | Right operand | Returns | Meaning |
|---|---|---|---|
| `->` | text key or int index | `jsonb` | field / element as JSON |
| `->>` | text key or int index | `text` | field / element as text |
| `#>` | `text[]` path | `jsonb` | value at path, as JSON |
| `#>>` | `text[]` path | `text` | value at path, as text |
| `[...]` subscript | key or index | `jsonb` | same as `->`, but also assignable in `UPDATE` |

The single most important difference is the return type. `->` keeps a JSON value (a string still has its quotes),
`->>` unwraps it into SQL `text`:

```sql
SELECT sku,
       attributes -> 'brand'  AS brand_json,
       attributes ->> 'brand' AS brand_text,
       pg_typeof(attributes -> 'brand')  AS t1,
       pg_typeof(attributes ->> 'brand') AS t2
FROM products
WHERE product_id <= 3;
```

```text
   sku   | brand_json | brand_text |  t1   |  t2  
---------+------------+------------+-------+------
 LAP-001 | "Nimbus"   | Nimbus     | jsonb | text
 LAP-002 | "Nimbus"   | Nimbus     | jsonb | text
 LAP-003 | "Orbit"    | Orbit      | jsonb | text
(3 rows)
```

A missing key yields SQL `NULL`, not an error. That makes `->>` safe on heterogeneous documents, but it also means a
typo in a key name silently returns nothing:

```sql
SELECT sku, attributes ->> 'color' AS color, attributes ->> 'colour' AS typo
FROM products
WHERE category_id = 3;
```

```text
   sku   | color  |  typo  
---------+--------+--------
 LAP-001 | silver | (null)
 LAP-002 | grey   | (null)
 LAP-003 | (null) | (null)
(3 rows)
```

### Comparing and casting extracted values

`->>` gives `text`, so you must cast before doing numeric comparisons. Comparing text to a number literal is an
error in PostgreSQL (good), but comparing text to a quoted string compares lexically (bad):

```sql
SELECT sku, attributes ->> 'ram_gb' AS ram
FROM products
WHERE attributes ->> 'ram_gb' > '16'     -- text comparison: '8' > '16' is true!
ORDER BY sku;
```

```text
   sku   | ram 
---------+-----
 LAP-002 | 32
 LAP-003 | 8
(2 rows)
```

```sql
SELECT sku, (attributes ->> 'ram_gb')::int AS ram
FROM products
WHERE (attributes ->> 'ram_gb')::int > 16
ORDER BY sku;
```

```text
   sku   | ram 
---------+-----
 LAP-002 |  32
(1 row)
```

Since PostgreSQL 14 you can also cast a `jsonb` scalar directly to `numeric`, `int`, `boolean` and so on, without going
through text. The cast fails loudly if the JSON type does not match, which is often what you want:

```sql
SELECT sku, (attributes -> 'ram_gb')::int AS ram,
       (attributes -> 'wireless')::boolean AS wireless
FROM products
WHERE attributes ? 'ram_gb' OR attributes ? 'wireless'
ORDER BY sku;
```

```text
   sku   |  ram   | wireless 
---------+--------+----------
 ACC-001 | (null) | t
 AUD-001 | (null) | t
 AUD-002 | (null) | t
 LAP-001 |     16 | (null)
 LAP-002 |     32 | (null)
 LAP-003 |      8 | (null)
(6 rows)
```

```sql
SELECT (attributes -> 'brand')::int FROM products WHERE product_id = 1;
```

```text
ERROR:  cannot cast jsonb string to type integer
```

### Arrays and nested paths

The shop attributes are flat, so let us build a small documents table with nesting. We will reuse it in later sections.

```sql
-- file: documents.sql
CREATE TABLE documents (
    doc_id  integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    body    jsonb NOT NULL
);

INSERT INTO documents (body) VALUES
 ('{"type":"invoice","number":"INV-1001","customer":{"name":"Alice Martin","country":"FR"},
   "lines":[{"sku":"LAP-001","qty":1,"price":1299.00},{"sku":"ACC-001","qty":1,"price":29.90}],
   "tags":["priority","eu"],"paid":true}'),
 ('{"type":"invoice","number":"INV-1002","customer":{"name":"Bruno Rossi","country":"IT"},
   "lines":[{"sku":"BOK-001","qty":2,"price":39.99},{"sku":"BOK-002","qty":1,"price":54.99}],
   "tags":["eu"],"paid":false}'),
 ('{"type":"ticket","number":"TCK-7","customer":{"name":"Grace Lee","country":"US"},
   "priority":"high","tags":[],"notes":null}'),
 ('{"type":"invoice","number":"INV-1003","customer":{"name":"David Smith","country":"GB"},
   "lines":[{"sku":"AUD-001","qty":1,"price":249.00}],"paid":true,"discount":{"code":"SPRING","pct":10}}');
```

```text
CREATE TABLE
INSERT 0 4
```

Chain `->` to walk into objects, use integer indexes (zero-based; negative counts from the end) for arrays, or use the
path operators `#>` / `#>>` with a `text[]` path:

```sql
SELECT doc_id,
       body -> 'customer' ->> 'name'        AS customer,
       body -> 'lines' -> 0 ->> 'sku'       AS first_sku,
       body -> 'lines' -> -1 ->> 'sku'      AS last_sku,
       body #>> '{customer,country}'        AS country,
       body #>> '{lines,0,price}'           AS first_price
FROM documents
ORDER BY doc_id;
```

```text
 doc_id |   customer   | first_sku | last_sku | country | first_price 
--------+--------------+-----------+----------+---------+-------------
      1 | Alice Martin | LAP-001   | ACC-001  | FR      | 1299.00
      2 | Bruno Rossi  | BOK-001   | BOK-002  | IT      | 39.99
      3 | Grace Lee    | (null)    | (null)   | US      | (null)
      4 | David Smith  | AUD-001   | AUD-001  | GB      | 249.00
(4 rows)
```

### Subscripting (PostgreSQL 14+)

`jsonb` supports array-style subscripts. `body['customer']['name']` is equivalent to `body -> 'customer' -> 'name'`:
the result is still `jsonb`, so a string keeps its quotes. Subscripts become really useful in `UPDATE` (section 5).

```sql
SELECT body['customer']['name'] AS name_jsonb,
       body['lines'][0]['qty']  AS qty
FROM documents
WHERE doc_id = 1;
```

```text
   name_jsonb   | qty 
----------------+-----
 "Alice Martin" | 1
(1 row)
```

To compare a subscripted string, compare against a jsonb literal, e.g. `body['type'] = '"invoice"'`, or use `->>`.

### JSON null versus missing key

`->>` returns SQL NULL both for a missing key and for a key whose value is JSON `null`. `->` distinguishes them:

```sql
SELECT doc_id,
       body -> 'notes'         AS arrow,
       body ->> 'notes'        AS arrow_text,
       body ? 'notes'          AS has_key
FROM documents
ORDER BY doc_id;
```

```text
 doc_id | arrow  | arrow_text | has_key 
--------+--------+------------+---------
      1 | (null) | (null)     | f
      2 | (null) | (null)     | f
      3 | null   | (null)     | t
      4 | (null) | (null)     | f
(4 rows)
```

Document 3 has `"notes": null` (the key exists, `->` returns the jsonb value `null`); the others have no such key
(`->` returns SQL NULL). If the difference matters, test with `?` (next section) or `jsonb_typeof`.

## 3. Containment and key existence

These operators are where `jsonb` beats plain text storage: they are expressive and GIN-indexable (section 9).

| Operator | Meaning | Example |
|---|---|---|
| `a @> b` | `a` contains `b` | `attributes @> '{"brand":"Orbit"}'` |
| `a <@ b` | `a` is contained in `b` | `'{"ports":7}' <@ attributes` |
| `a ? 'k'` | top-level key or array string element `k` exists | `attributes ? 'color'` |
| `a ?\| array[...]` | any of the keys exist | `attributes ?\| array['color','layout']` |
| `a ?& array[...]` | all of the keys exist | `attributes ?& array['brand','wireless']` |

### `@>` containment

Containment is structural: every key/value in the right operand must appear in the left one, recursively; for arrays,
every element on the right must appear somewhere in the left array (order and duplicates do not matter).

```sql
SELECT sku, name, attributes
FROM products
WHERE attributes @> '{"brand": "Orbit"}'
ORDER BY sku;
```

```text
   sku   |      name      |              attributes              
---------+----------------+--------------------------------------
 ACC-001 | Wireless Mouse | {"brand": "Orbit", "wireless": true}
 ACC-003 | USB-C Hub      | {"brand": "Orbit", "ports": 7}
 LAP-003 | StudentBook 13 | {"brand": "Orbit", "ram_gb": 8}
(3 rows)
```

```sql
SELECT sku, attributes
FROM products
WHERE attributes @> '{"wireless": true, "brand": "Sonora"}'
ORDER BY sku;
```

```text
   sku   |                      attributes                       
---------+-------------------------------------------------------
 AUD-001 | {"brand": "Sonora", "wireless": true}
 AUD-002 | {"brand": "Sonora", "color": "red", "wireless": true}
(2 rows)
```

Containment compares JSON values with JSON types: `{"ram_gb": "16"}` (a string) does not match `16` (a number).

```sql
SELECT count(*) FILTER (WHERE attributes @> '{"ram_gb": 16}')   AS number_match,
       count(*) FILTER (WHERE attributes @> '{"ram_gb": "16"}') AS string_match
FROM products;
```

```text
 number_match | string_match 
--------------+--------------
            1 |            0
(1 row)
```

Containment on nested documents and arrays:

```sql
SELECT doc_id, body ->> 'number' AS number
FROM documents
WHERE body @> '{"customer": {"country": "IT"}}'
   OR body @> '{"lines": [{"sku": "AUD-001"}]}'
ORDER BY doc_id;
```

```text
 doc_id |  number  
--------+----------
      2 | INV-1002
      4 | INV-1003
(2 rows)
```

```sql
SELECT '[1, 2, 3]'::jsonb @> '[3, 1]'   AS order_ignored,
       '[1, 2, 3]'::jsonb @> '[1, 1]'   AS duplicates_ignored,
       '[1, [2, 3]]'::jsonb @> '[[3]]'  AS nested_array,
       '{"a": [1,2]}'::jsonb @> '{"a": 1}' AS scalar_vs_array;
```

```text
 order_ignored | duplicates_ignored | nested_array | scalar_vs_array 
---------------+--------------------+--------------+-----------------
 t             | t                  | t            | f
(1 row)
```

The last one is false: `{"a": 1}` asks for a scalar `1` under `a`, not an array that contains 1. A special exception:
an array contains a primitive value directly, so `'["a","b"]'::jsonb @> '"a"'` is true.

### `?`, `?|`, `?&` existence

These test top-level keys of an object (or string elements of an array). They do not look into nested objects.

```sql
SELECT sku,
       attributes ? 'color'                        AS has_color,
       attributes ?| array['layout', 'ports']      AS has_layout_or_ports,
       attributes ?& array['brand', 'wireless']    AS has_brand_and_wireless
FROM products
WHERE category_id = 4
ORDER BY sku;
```

```text
   sku   | has_color | has_layout_or_ports | has_brand_and_wireless 
---------+-----------+---------------------+------------------------
 ACC-001 | f         | f                   | t
 ACC-002 | f         | t                   | f
 ACC-003 | f         | t                   | f
(3 rows)
```

```sql
SELECT doc_id, body -> 'tags' AS tags
FROM documents
WHERE body -> 'tags' ? 'eu'        -- array element test
ORDER BY doc_id;
```

```text
 doc_id |        tags        
--------+--------------------
      1 | ["priority", "eu"]
      2 | ["eu"]
(2 rows)
```

```sql
SELECT body ? 'country' AS top_level, body -> 'customer' ? 'country' AS nested
FROM documents WHERE doc_id = 1;
```

```text
 top_level | nested 
-----------+--------
 f         | t
(1 row)
```

Database drivers that use `?` as a parameter placeholder (JDBC, PHP PDO) can clash with these operators. Escape them
(`??` in JDBC and PDO) or use the equivalent functions `jsonb_exists(a, 'k')`, `jsonb_exists_any`, `jsonb_exists_all`,
though note the functions are not index-assisted the way the operators are. A jsonpath expression (section 8) is the
index-friendly alternative.

## 4. Building JSON from relational data

Producing JSON in the database is often faster and simpler than assembling it in application code, because one
query can return a whole nested document.

| Function | Produces |
|---|---|
| `to_jsonb(x)` / `to_json(x)` | any SQL value as JSON (rows become objects) |
| `row_to_json(record)` | a row as a `json` object |
| `jsonb_build_object(k1, v1, ...)` | an object from alternating keys and values |
| `jsonb_build_array(v1, ...)` | an array |
| `jsonb_agg(x)` | aggregate: array of all `x` |
| `jsonb_object_agg(k, v)` | aggregate: object from key/value pairs |
| `jsonb_strip_nulls(j)` | removes object fields whose value is null |
| `JSON_OBJECT`, `JSON_ARRAY`, `JSON_OBJECTAGG`, `JSON_ARRAYAGG` | SQL-standard constructors (section 7) |

### Whole rows

`to_jsonb` of a table alias turns the whole row into an object, with column names as keys:

```sql
SELECT to_jsonb(c) AS customer
FROM customers AS c
WHERE customer_id = 1;
```

```text
                                                                       customer                                                                        
-------------------------------------------------------------------------------------------------------------------------------------------------------
 {"city": "Paris", "name": "Alice Martin", "email": "alice@example.com", "country": "FR", "created_at": "2025-01-15T10:00:00+00:00", "customer_id": 1}
(1 row)
```

Timestamps become ISO 8601 strings; `numeric` stays a number; SQL NULL becomes JSON `null`. `row_to_json` does the same
but returns `json` and can pretty-print. To choose columns, select from a subquery or use `jsonb_build_object`:

```sql
SELECT row_to_json(t) AS j
FROM (SELECT sku, name, price FROM products WHERE product_id IN (1, 4)) AS t;
```

```text
                            j                            
---------------------------------------------------------
 {"sku":"LAP-001","name":"UltraBook 14","price":1299.00}
 {"sku":"ACC-001","name":"Wireless Mouse","price":29.90}
(2 rows)
```

```sql
SELECT jsonb_build_object(
         'sku', sku,
         'name', name,
         'price', price,
         'in_stock', stock > 0,
         'brand', attributes -> 'brand'
       ) AS product
FROM products
WHERE category_id = 3
ORDER BY product_id;
```

```text
                                              product                                               
----------------------------------------------------------------------------------------------------
 {"sku": "LAP-001", "name": "UltraBook 14", "brand": "Nimbus", "price": 1299.00, "in_stock": true}
 {"sku": "LAP-002", "name": "ProBook 16", "brand": "Nimbus", "price": 2199.00, "in_stock": true}
 {"sku": "LAP-003", "name": "StudentBook 13", "brand": "Orbit", "price": 649.00, "in_stock": false}
(3 rows)
```

### Aggregating into arrays and objects

`jsonb_agg` collects values into an array, and accepts `ORDER BY` inside the call (always specify it: otherwise the
element order is whatever the plan produces). Nesting one aggregate inside a correlated subquery builds a document
tree:

```sql
SELECT jsonb_build_object(
         'order_id', o.order_id,
         'status',   o.status,
         'customer', c.name,
         'items',    (SELECT jsonb_agg(jsonb_build_object('sku', p.sku, 'qty', oi.quantity, 'price', oi.unit_price)
                                       ORDER BY p.sku)
                      FROM order_items oi JOIN products p USING (product_id)
                      WHERE oi.order_id = o.order_id)
       ) AS order_doc
FROM orders o JOIN customers c USING (customer_id)
WHERE o.order_id IN (1, 7)
ORDER BY o.order_id;
```

```text
                                                                                                         order_doc                                                                                                         
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 {"items": [{"qty": 1, "sku": "ACC-001", "price": 29.90}, {"qty": 1, "sku": "LAP-001", "price": 1299.00}], "status": "delivered", "customer": "Alice Martin", "order_id": 1}
 {"items": [{"qty": 2, "sku": "ACC-001", "price": 29.90}, {"qty": 1, "sku": "AUD-001", "price": 239.00}, {"qty": 1, "sku": "LAP-001", "price": 1249.00}], "status": "delivered", "customer": "Bruno Rossi", "order_id": 7}
(2 rows)
```

`jsonb_pretty` makes the result readable for humans (never store the pretty form; whitespace is irrelevant in jsonb):

```sql
SELECT jsonb_pretty(jsonb_build_object(
         'category', cat.name,
         'products', jsonb_agg(jsonb_build_object('sku', p.sku, 'price', p.price) ORDER BY p.price))) AS doc
FROM categories cat JOIN products p USING (category_id)
WHERE cat.name = 'Accessories'
GROUP BY cat.name;
```

```text
              doc               
--------------------------------
 {                             +
     "category": "Accessories",+
     "products": [             +
         {                     +
             "sku": "ACC-001", +
             "price": 29.90    +
         },                    +
         {                     +
             "sku": "ACC-003", +
             "price": 45.50    +
         },                    +
         {                     +
             "sku": "ACC-002", +
             "price": 89.00    +
         }                     +
     ]                         +
 }
(1 row)
```

`jsonb_object_agg` builds an object keyed by a column, a handy pivot:

```sql
SELECT jsonb_object_agg(status, n ORDER BY status) AS orders_by_status
FROM (SELECT status, count(*) AS n FROM orders GROUP BY status) AS s;
```

```text
                             orders_by_status                             
--------------------------------------------------------------------------
 {"paid": 2, "pending": 2, "shipped": 2, "cancelled": 2, "delivered": 10}
(1 row)
```

`jsonb_agg` over zero rows returns SQL NULL, not `[]`. Wrap it with `COALESCE(..., '[]')` when an empty array is
expected (customer 8, Hugo, has no orders):

```sql
SELECT c.name,
       (SELECT jsonb_agg(o.order_id) FROM orders o WHERE o.customer_id = c.customer_id) AS raw,
       COALESCE((SELECT jsonb_agg(o.order_id ORDER BY o.order_id)
                 FROM orders o WHERE o.customer_id = c.customer_id), '[]') AS fixed
FROM customers c
WHERE c.customer_id IN (1, 8)
ORDER BY c.customer_id;
```

```text
     name     |      raw       |     fixed      
--------------+----------------+----------------
 Alice Martin | [1, 3, 10, 18] | [1, 3, 10, 18]
 Hugo Silva   | (null)         | []
(2 rows)
```

`jsonb_strip_nulls` removes null-valued fields, useful when building sparse API output (Hugo has no city):

```sql
SELECT jsonb_build_object('name', name, 'city', city)                    AS with_nulls,
       jsonb_strip_nulls(jsonb_build_object('name', name, 'city', city)) AS stripped
FROM customers WHERE customer_id = 8;
```

```text
              with_nulls              |        stripped        
--------------------------------------+------------------------
 {"city": null, "name": "Hugo Silva"} | {"name": "Hugo Silva"}
(1 row)
```

## 5. Modifying jsonb values

`jsonb` values are immutable: every "modification" computes a new value which you then write back with `UPDATE`. The
whole value is rewritten (and, if it is large and TOASTed, re-compressed), so very large documents that change often
are a performance smell.

| Operation | Syntax |
|---|---|
| Merge / add keys (shallow) | `a \|\| b` |
| Remove a key | `a - 'key'` |
| Remove several keys | `a - array['k1','k2']` |
| Remove array element by index | `a - 2` |
| Remove at path | `a #- '{path,to,key}'` |
| Set value at path | `jsonb_set(a, '{path}', new_value [, create_if_missing])` |
| Set, with NULL handling | `jsonb_set_lax(a, '{path}', new_value, create, 'use_json_null' / 'delete_key' / 'raise_exception' / 'return_target')` |
| Insert into array / new key | `jsonb_insert(a, '{path}', new_value [, insert_after])` |
| Subscript assignment | `UPDATE t SET a['key'] = '...'` |

All examples in this section run inside a transaction that is rolled back, so the shop data stays as documented.

### `||` concatenation (shallow merge)

```sql
SELECT attributes,
       attributes || '{"color": "black", "warranty_years": 2}' AS merged
FROM products WHERE sku = 'LAP-001';
```

```text
                      attributes                      |                                  merged                                  
------------------------------------------------------+--------------------------------------------------------------------------
 {"brand": "Nimbus", "color": "silver", "ram_gb": 16} | {"brand": "Nimbus", "color": "black", "ram_gb": 16, "warranty_years": 2}
(1 row)
```

Keys on the right overwrite keys on the left. The merge is shallow: a nested object on the right replaces the
whole nested object on the left; it does not merge into it.

```sql
SELECT '{"a": {"x": 1, "y": 2}}'::jsonb || '{"a": {"z": 3}}' AS shallow;
```

```text
     shallow     
-----------------
 {"a": {"z": 3}}
(1 row)
```

`||` with arrays appends; with a scalar it wraps the scalar into an array first:

```sql
SELECT '["eu"]'::jsonb || '["priority"]' AS arrays,
       '["eu"]'::jsonb || '"vip"'        AS array_plus_scalar;
```

```text
       arrays       | array_plus_scalar 
--------------------+-------------------
 ["eu", "priority"] | ["eu", "vip"]
(1 row)
```

### Removing keys and elements

```sql
SELECT attributes - 'color'                    AS minus_key,
       attributes - array['color', 'ram_gb']   AS minus_keys,
       '["a","b","c"]'::jsonb - 1              AS minus_index,
       '["a","b","a"]'::jsonb - 'a'            AS minus_string_elems
FROM products WHERE sku = 'LAP-001';
```

```text
             minus_key             |     minus_keys      | minus_index | minus_string_elems 
-----------------------------------+---------------------+-------------+--------------------
 {"brand": "Nimbus", "ram_gb": 16} | {"brand": "Nimbus"} | ["a", "c"]  | ["b"]
(1 row)
```

`#-` removes at a path, useful for nested data:

```sql
SELECT body #- '{customer,country}' -> 'customer' AS customer,
       jsonb_array_length(body #- '{lines,0}' -> 'lines') AS lines_left
FROM documents WHERE doc_id = 1;
```

```text
         customer         | lines_left 
--------------------------+------------
 {"name": "Alice Martin"} |          1
(1 row)
```

### `jsonb_set`

`jsonb_set(target, path, new_value, create_if_missing default true)`. The new value must itself be `jsonb`, so wrap
SQL values with `to_jsonb`:

```sql
SELECT jsonb_set(attributes, '{ram_gb}', '64')                      AS replace_existing,
       jsonb_set(attributes, '{warranty}', to_jsonb(2))             AS add_new_key,
       jsonb_set(attributes, '{warranty}', '2', false)              AS create_false
FROM products WHERE sku = 'LAP-002';
```

```text
                  replace_existing                  |                            add_new_key                            |                    create_false                    
----------------------------------------------------+-------------------------------------------------------------------+----------------------------------------------------
 {"brand": "Nimbus", "color": "grey", "ram_gb": 64} | {"brand": "Nimbus", "color": "grey", "ram_gb": 32, "warranty": 2} | {"brand": "Nimbus", "color": "grey", "ram_gb": 32}
(1 row)
```

`jsonb_set` creates only the last path step. If an intermediate object is missing, nothing happens:

```sql
SELECT jsonb_set('{}'::jsonb, '{dimensions,width_cm}', '32') AS missing_parent,
       jsonb_set('{"dimensions":{}}'::jsonb, '{dimensions,width_cm}', '32') AS parent_present;
```

```text
 missing_parent |          parent_present          
----------------+----------------------------------
 {}             | {"dimensions": {"width_cm": 32}}
(1 row)
```

The classic trap: if `new_value` is SQL NULL, `jsonb_set` returns SQL NULL, and an `UPDATE` would wipe the column (or
fail on `NOT NULL`, as here, which is one more reason to declare JSON columns `NOT NULL`):

```sql
SELECT jsonb_set(attributes, '{color}', to_jsonb(NULL::text)) AS oops
FROM products WHERE sku = 'LAP-001';
```

```text
  oops  
--------
 (null)
(1 row)
```

`jsonb_set_lax` lets you choose: `'use_json_null'` (the default) stores JSON `null`, `'delete_key'` removes the key,
`'raise_exception'` errors, `'return_target'` leaves the value unchanged.

```sql
SELECT jsonb_set_lax(attributes, '{color}', NULL)                 AS json_null,
       jsonb_set_lax(attributes, '{color}', NULL, true, 'delete_key') AS deleted
FROM products WHERE sku = 'LAP-001';
```

```text
                    json_null                     |              deleted              
--------------------------------------------------+-----------------------------------
 {"brand": "Nimbus", "color": null, "ram_gb": 16} | {"brand": "Nimbus", "ram_gb": 16}
(1 row)
```

### `jsonb_insert`

`jsonb_insert` inserts into arrays (before the given index, or after it with `insert_after => true`), and adds new
object keys but refuses to overwrite an existing one:

```sql
SELECT jsonb_insert(body -> 'tags', '{0}', '"urgent"')        AS before_first,
       jsonb_insert(body -> 'tags', '{-1}', '"late"', true)   AS after_last
FROM documents WHERE doc_id = 1;
```

```text
         before_first         |         after_last         
------------------------------+----------------------------
 ["urgent", "priority", "eu"] | ["priority", "eu", "late"]
(1 row)
```

```sql
SELECT jsonb_insert(attributes, '{brand}', '"Other"') FROM products WHERE sku = 'LAP-001';
```

```text
ERROR:  cannot replace existing key
HINT:  Try using the function jsonb_set to replace key value.
```

### Writing it back with UPDATE

```sql
BEGIN;

-- add or overwrite a key with ||
UPDATE products SET attributes = attributes || '{"warranty_years": 2}'
WHERE category_id = 3;

-- set a nested value with jsonb_set, computing it from another column
UPDATE products
SET attributes = jsonb_set(attributes, '{pricing}', jsonb_build_object('list', price, 'currency', 'EUR'))
WHERE sku = 'LAP-001';

-- subscript assignment (PostgreSQL 14+): creates missing keys, even nested ones, and pads arrays with nulls
UPDATE products SET attributes['dimensions']['width_cm'] = '32' WHERE sku = 'LAP-002';

-- remove a key
UPDATE products SET attributes = attributes - 'color' WHERE sku = 'AUD-002';

SELECT sku, attributes FROM products WHERE sku IN ('LAP-001', 'LAP-002', 'LAP-003', 'AUD-002') ORDER BY sku;
ROLLBACK;
```

```text
BEGIN
UPDATE 3
UPDATE 1
UPDATE 1
UPDATE 1
   sku   |                                                         attributes                                                         
---------+----------------------------------------------------------------------------------------------------------------------------
 AUD-002 | {"brand": "Sonora", "wireless": true}
 LAP-001 | {"brand": "Nimbus", "color": "silver", "ram_gb": 16, "pricing": {"list": 1299.00, "currency": "EUR"}, "warranty_years": 2}
 LAP-002 | {"brand": "Nimbus", "color": "grey", "ram_gb": 32, "dimensions": {"width_cm": 32}, "warranty_years": 2}
 LAP-003 | {"brand": "Orbit", "ram_gb": 8, "warranty_years": 2}
(4 rows)

ROLLBACK
```

Subscript assignment is more forgiving than `jsonb_set`: it fills in missing intermediate objects (`dimensions` did not
exist). Its right side must be jsonb (here the literal `'32'` is cast). If the column itself is SQL NULL, subscript
assignment treats it as an empty object, whereas `jsonb_set(NULL, ...)` returns NULL.

To increment a counter inside JSON, extract, compute and write back:

```sql
BEGIN;
UPDATE products
SET attributes = jsonb_set(attributes, '{ports}', to_jsonb((attributes ->> 'ports')::int + 1))
WHERE sku = 'ACC-003'
RETURNING sku, attributes;
ROLLBACK;
```

```text
BEGIN
   sku   |           attributes           
---------+--------------------------------
 ACC-003 | {"brand": "Orbit", "ports": 8}
(1 row)

UPDATE 1
ROLLBACK
```

Concurrency note: such a read-modify-write on one row is safe inside a single `UPDATE` (the row is locked), but two
transactions that each `SELECT` the document, change different keys in the application and write the whole document
back will lose one update. Use in-database operators like the above, or locking, see
[Transactions, concurrency and locking](11-transactions-concurrency-and-locking.md).

## 6. Expanding JSON into rows

| Function | Input | Output rows |
|---|---|---|
| `jsonb_each(obj)` | object | `(key text, value jsonb)` |
| `jsonb_each_text(obj)` | object | `(key text, value text)` |
| `jsonb_object_keys(obj)` | object | `key text` |
| `jsonb_array_elements(arr)` | array | `value jsonb` |
| `jsonb_array_elements_text(arr)` | array | `value text` |
| `jsonb_to_record(obj)` | object | one row, columns from a definition list |
| `jsonb_to_recordset(arr)` | array of objects | one row per element |
| `jsonb_populate_record(base, obj)` | object | a row of an existing composite/table type |
| `jsonb_populate_recordset(base, arr)` | array of objects | rows of that type |

These are set-returning functions; put them in `FROM` with a lateral reference (an implicit `LATERAL` in PostgreSQL
when a function in `FROM` refers to an earlier table). See
[Joins, set operations and subqueries](03-joins-set-operations-and-subqueries.md) for `LATERAL`.

### Keys and values

Which attribute keys are used, and how often? This "schema discovery" query is a good first step on any JSON column:

```sql
SELECT k AS key, count(*) AS products
FROM products, jsonb_object_keys(attributes) AS k
GROUP BY k
ORDER BY products DESC, key;
```

```text
     key     | products 
-------------+----------
 brand       |       12
 color       |        4
 language    |        3
 pages       |        3
 ram_gb      |        3
 wireless    |        3
 bar         |        1
 diameter_cm |        1
 layout      |        1
 ports       |        1
(10 rows)
```

`jsonb_each` gives key and value; `jsonb_typeof` on the value reveals type drift (the same key with different types
in different rows):

```sql
SELECT e.key, jsonb_typeof(e.value) AS type, count(*) AS n
FROM products p, jsonb_each(p.attributes) AS e
GROUP BY e.key, jsonb_typeof(e.value)
ORDER BY e.key;
```

```text
     key     |  type   | n  
-------------+---------+----
 bar         | number  |  1
 brand       | string  | 12
 color       | string  |  4
 diameter_cm | number  |  1
 language    | string  |  3
 layout      | string  |  1
 pages       | number  |  3
 ports       | number  |  1
 ram_gb      | number  |  3
 wireless    | boolean |  3
(10 rows)
```

`jsonb_each_text` turns a product's attributes into a key/value listing:

```sql
SELECT p.sku, e.key, e.value
FROM products p CROSS JOIN LATERAL jsonb_each_text(p.attributes) AS e
WHERE p.category_id = 3
ORDER BY p.sku, e.key;
```

```text
   sku   |  key   | value  
---------+--------+--------
 LAP-001 | brand  | Nimbus
 LAP-001 | color  | silver
 LAP-001 | ram_gb | 16
 LAP-002 | brand  | Nimbus
 LAP-002 | color  | grey
 LAP-002 | ram_gb | 32
 LAP-003 | brand  | Orbit
 LAP-003 | ram_gb | 8
(8 rows)
```

### Arrays

`jsonb_array_elements` produces one row per array element. Combined with `WITH ORDINALITY` you also get the position
(1-based):

```sql
SELECT d.body ->> 'number' AS doc, l.n AS line_no,
       l.line ->> 'sku' AS sku,
       (l.line ->> 'qty')::int * (l.line ->> 'price')::numeric AS amount
FROM documents d
CROSS JOIN LATERAL jsonb_array_elements(d.body -> 'lines') WITH ORDINALITY AS l(line, n)
ORDER BY d.doc_id, l.n;
```

```text
   doc    | line_no |   sku   | amount  
----------+---------+---------+---------
 INV-1001 |       1 | LAP-001 | 1299.00
 INV-1001 |       2 | ACC-001 |   29.90
 INV-1002 |       1 | BOK-001 |   79.98
 INV-1002 |       2 | BOK-002 |   54.99
 INV-1003 |       1 | AUD-001 |  249.00
(5 rows)
```

Document 3 (the ticket) has no `lines` key, so `jsonb_array_elements(NULL)` returns no rows and the cross join drops
the document. Use `LEFT JOIN LATERAL ... ON true` to keep it. Calling it on a non-array is an error:

```sql
SELECT * FROM jsonb_array_elements('{"a":1}');
```

```text
ERROR:  cannot extract elements from an object
```

Tags as text, then aggregated:

```sql
SELECT t.tag, count(*) AS docs
FROM documents d, jsonb_array_elements_text(d.body -> 'tags') AS t(tag)
GROUP BY t.tag
ORDER BY t.tag;
```

```text
   tag    | docs 
----------+------
 eu       |    2
 priority |    1
(2 rows)
```

### Typed records: `jsonb_to_recordset`

`jsonb_to_recordset` maps an array of objects to typed columns in one step; you supply a column definition list.
Keys not listed are ignored; listed keys that are missing become NULL; values that do not fit the type raise an error.

```sql
SELECT d.body ->> 'number' AS doc, l.*
FROM documents d,
     jsonb_to_recordset(d.body -> 'lines') AS l(sku text, qty int, price numeric(10,2), discount numeric)
ORDER BY d.doc_id, l.sku;
```

```text
   doc    |   sku   | qty |  price  | discount 
----------+---------+-----+---------+----------
 INV-1001 | ACC-001 |   1 |   29.90 |   (null)
 INV-1001 | LAP-001 |   1 | 1299.00 |   (null)
 INV-1002 | BOK-001 |   2 |   39.99 |   (null)
 INV-1002 | BOK-002 |   1 |   54.99 |   (null)
 INV-1003 | AUD-001 |   1 |  249.00 |   (null)
(5 rows)
```

This is the standard way to ingest a JSON payload into real tables:

```sql
BEGIN;
CREATE TEMP TABLE import_lines AS
SELECT d.body ->> 'number' AS doc, l.*
FROM documents d,
     jsonb_to_recordset(d.body -> 'lines') AS l(sku text, qty int, price numeric(10,2));

SELECT i.doc, i.sku, p.name, i.qty * i.price AS amount
FROM import_lines i JOIN products p USING (sku)
ORDER BY i.doc, i.sku;
ROLLBACK;
```

```text
BEGIN
SELECT 5
   doc    |   sku   |            name             | amount  
----------+---------+-----------------------------+---------
 INV-1001 | ACC-001 | Wireless Mouse              |   29.90
 INV-1001 | LAP-001 | UltraBook 14                | 1299.00
 INV-1002 | BOK-001 | Learning SQL                |   79.98
 INV-1002 | BOK-002 | Database Internals          |   54.99
 INV-1003 | AUD-001 | Noise-Cancelling Headphones |  249.00
(5 rows)

ROLLBACK
```

`jsonb_populate_record` uses an existing row type instead of a definition list, so the table's column types drive
the conversion:

```sql
SELECT *
FROM jsonb_populate_record(NULL::customers,
       '{"customer_id": 99, "name": "Zoe Park", "email": "zoe@example.com", "country": "KR", "extra": 1}');
```

```text
 customer_id |   name   |      email      | country |  city  | created_at 
-------------+----------+-----------------+---------+--------+------------
          99 | Zoe Park | zoe@example.com | KR      | (null) | (null)
(1 row)
```

`jsonb_to_record` (singular) does the same for one object with a definition list, and can read nested objects
into a `jsonb` column:

```sql
SELECT r.*
FROM documents d,
     jsonb_to_record(d.body) AS r(number text, paid boolean, customer jsonb, discount jsonb)
ORDER BY d.doc_id;
```

```text
  number  |  paid  |                 customer                  |           discount            
----------+--------+-------------------------------------------+-------------------------------
 INV-1001 | t      | {"name": "Alice Martin", "country": "FR"} | (null)
 INV-1002 | f      | {"name": "Bruno Rossi", "country": "IT"}  | (null)
 TCK-7    | (null) | {"name": "Grace Lee", "country": "US"}    | (null)
 INV-1003 | t      | {"name": "David Smith", "country": "GB"}  | {"pct": 10, "code": "SPRING"}
(4 rows)
```

## 7. SQL/JSON standard functions

SQL:2016 standardized JSON support in SQL ("SQL/JSON"), and SQL:2023 added a native `JSON` type and simplified
accessors. PostgreSQL implements the predicate `IS JSON` (since 16), the constructors (16), and the query functions
`JSON_EXISTS`, `JSON_VALUE`, `JSON_QUERY` and `JSON_TABLE` (17). They take a jsonpath expression (section 8) as a
string, and have precise rules for empty results and errors. They are the portable choice: Oracle, SQL Server 2025,
MySQL and MariaDB implement subsets of the same syntax.

### `IS JSON`

Validates text without casting (so it does not error). Useful in `CHECK` constraints for `text` columns and for
cleaning raw input:

```sql
SELECT v,
       v IS JSON                      AS is_json,
       v IS JSON OBJECT               AS is_object,
       v IS JSON ARRAY                AS is_array,
       v IS JSON SCALAR               AS is_scalar,
       v IS JSON WITH UNIQUE KEYS     AS unique_keys
FROM (VALUES ('{"a":1}'), ('{"a":1,"a":2}'), ('[1,2]'), ('42'), ('"txt"'), ('{bad}')) AS t(v);
```

```text
       v       | is_json | is_object | is_array | is_scalar | unique_keys 
---------------+---------+-----------+----------+-----------+-------------
 {"a":1}       | t       | t         | f        | f         | t
 {"a":1,"a":2} | t       | t         | f        | f         | f
 [1,2]         | t       | f         | t        | f         | t
 42            | t       | f         | f        | t         | t
 "txt"         | t       | f         | f        | t         | t
 {bad}         | f       | f         | f        | f         | f
(6 rows)
```

### `JSON_EXISTS`

```sql
SELECT sku
FROM products
WHERE JSON_EXISTS(attributes, '$.wireless ? (@ == true)')
ORDER BY sku;
```

```text
   sku   
---------
 ACC-001
 AUD-001
 AUD-002
(3 rows)
```

`PASSING` binds SQL values to jsonpath variables, which avoids building path strings by concatenation:

```sql
SELECT sku, attributes ->> 'ram_gb' AS ram
FROM products
WHERE JSON_EXISTS(attributes, '$.ram_gb ? (@ >= $min)' PASSING 16 AS min)
ORDER BY sku;
```

```text
   sku   | ram 
---------+-----
 LAP-001 | 16
 LAP-002 | 32
(2 rows)
```

### `JSON_VALUE`: a scalar, typed

`JSON_VALUE` extracts one scalar and converts it with `RETURNING`. `ON EMPTY` handles a path that finds nothing,
`ON ERROR` handles a conversion error or a non-scalar result. The default for both is `NULL`.

```sql
SELECT sku,
       JSON_VALUE(attributes, '$.brand')                                AS brand,
       JSON_VALUE(attributes, '$.ram_gb' RETURNING int)                 AS ram,
       JSON_VALUE(attributes, '$.ram_gb' RETURNING int DEFAULT 0 ON EMPTY) AS ram_or_0
FROM products
WHERE category_id IN (3, 4)
ORDER BY sku;
```

```text
   sku   | brand  |  ram   | ram_or_0 
---------+--------+--------+----------
 ACC-001 | Orbit  | (null) |        0
 ACC-002 | Keyz   | (null) |        0
 ACC-003 | Orbit  | (null) |        0
 LAP-001 | Nimbus |     16 |       16
 LAP-002 | Nimbus |     32 |       32
 LAP-003 | Orbit  |      8 |        8
(6 rows)
```

```sql
SELECT JSON_VALUE(attributes, '$.brand' RETURNING int)                   AS silent_null,
       JSON_VALUE(attributes, '$.brand' RETURNING int DEFAULT -1 ON ERROR) AS default_on_error
FROM products WHERE sku = 'LAP-001';
```

```text
 silent_null | default_on_error 
-------------+------------------
      (null) |               -1
(1 row)
```

```sql
SELECT JSON_VALUE(attributes, '$.brand' RETURNING int ERROR ON ERROR) FROM products WHERE sku = 'LAP-001';
```

```text
ERROR:  invalid input syntax for type integer: "Nimbus"
```

`JSON_VALUE` on an object or array is an error (by default silently NULL); use `JSON_QUERY` for those:

```sql
SELECT JSON_VALUE(body, '$.customer') AS value_of_object,
       JSON_QUERY(body, '$.customer') AS query_of_object
FROM documents WHERE doc_id = 1;
```

```text
 value_of_object |              query_of_object              
-----------------+-------------------------------------------
 (null)          | {"name": "Alice Martin", "country": "FR"}
(1 row)
```

### `JSON_QUERY`: JSON fragments

`JSON_QUERY` returns JSON (`jsonb` by default). When the path yields several items you must ask for an array wrapper,
otherwise it is an error (NULL by default):

```sql
SELECT JSON_QUERY(body, '$.lines[*].sku')                         AS no_wrapper,
       JSON_QUERY(body, '$.lines[*].sku' WITH WRAPPER)            AS with_wrapper,
       JSON_QUERY(body, '$.lines[0].sku')                         AS one_string,
       JSON_QUERY(body, '$.lines[0].sku' RETURNING text OMIT QUOTES) AS unquoted
FROM documents WHERE doc_id = 1;
```

```text
 no_wrapper |      with_wrapper      | one_string | unquoted 
------------+------------------------+------------+----------
 (null)     | ["LAP-001", "ACC-001"] | "LAP-001"  | LAP-001
(1 row)
```

`WITH CONDITIONAL WRAPPER` wraps only when there is more than one item, and `EMPTY ARRAY ON EMPTY` returns `[]`
instead of NULL:

```sql
SELECT doc_id,
       JSON_QUERY(body, '$.lines[*].sku' WITH CONDITIONAL WRAPPER)            AS skus,
       JSON_QUERY(body, '$.lines[*].sku' WITH WRAPPER EMPTY ARRAY ON EMPTY)   AS skus_always_array
FROM documents ORDER BY doc_id;
```

```text
 doc_id |          skus          |   skus_always_array    
--------+------------------------+------------------------
      1 | ["LAP-001", "ACC-001"] | ["LAP-001", "ACC-001"]
      2 | ["BOK-001", "BOK-002"] | ["BOK-001", "BOK-002"]
      3 | (null)                 | []
      4 | "AUD-001"              | ["AUD-001"]
(4 rows)
```

### `JSON_TABLE`

`JSON_TABLE` is the standard way to turn JSON into a relational table. A row path selects the items that become rows;
each column has its own path relative to that item. `NESTED PATH` flattens child arrays (it behaves like a left
outer join to the parent), `FOR ORDINALITY` numbers rows, and `EXISTS PATH` returns a boolean.

```sql
SELECT d.doc_id, jt.*
FROM documents d,
     JSON_TABLE(d.body, '$'
       COLUMNS (
         number    text    PATH '$.number',
         kind      text    PATH '$.type',
         customer  text    PATH '$.customer.name',
         paid      boolean PATH '$.paid',
         has_disc  boolean EXISTS PATH '$.discount',
         NESTED PATH '$.lines[*]' COLUMNS (
           line_no  FOR ORDINALITY,
           sku      text          PATH '$.sku',
           qty      int           PATH '$.qty',
           price    numeric(10,2) PATH '$.price'
         )
       )) AS jt
ORDER BY d.doc_id, jt.line_no;
```

```text
 doc_id |  number  |  kind   |   customer   |  paid  | has_disc | line_no |   sku   |  qty   |  price  
--------+----------+---------+--------------+--------+----------+---------+---------+--------+---------
      1 | INV-1001 | invoice | Alice Martin | t      | f        |       1 | LAP-001 |      1 | 1299.00
      1 | INV-1001 | invoice | Alice Martin | t      | f        |       2 | ACC-001 |      1 |   29.90
      2 | INV-1002 | invoice | Bruno Rossi  | f      | f        |       1 | BOK-001 |      2 |   39.99
      2 | INV-1002 | invoice | Bruno Rossi  | f      | f        |       2 | BOK-002 |      1 |   54.99
      3 | TCK-7    | ticket  | Grace Lee    | (null) | f        |  (null) | (null)  | (null) |  (null)
      4 | INV-1003 | invoice | David Smith  | t      | t        |       1 | AUD-001 |      1 |  249.00
(6 rows)
```

The ticket (document 3) has no `lines`, yet still appears once with NULL line columns: nested paths are outer joins.
A row path can also filter, and columns can have their own `DEFAULT ... ON EMPTY`:

```sql
SELECT jt.*
FROM documents d,
     JSON_TABLE(d.body, '$.lines[*] ? (@.price > 50)'
       COLUMNS (sku text PATH '$.sku',
                price numeric PATH '$.price',
                discount_pct int PATH '$.discount.pct' DEFAULT 0 ON EMPTY)) AS jt
ORDER BY jt.sku;
```

```text
   sku   |  price  | discount_pct 
---------+---------+--------------
 AUD-001 |  249.00 |            0
 BOK-002 |   54.99 |            0
 LAP-001 | 1299.00 |            0
(3 rows)
```

`JSON_TABLE` on the shop attributes produces a typed view over the semi-structured part of `products`:

```sql
SELECT p.sku, a.*
FROM products p,
     JSON_TABLE(p.attributes, '$' COLUMNS (
         brand    text    PATH '$.brand',
         color    text    PATH '$.color',
         ram_gb   int     PATH '$.ram_gb',
         wireless boolean PATH '$.wireless' DEFAULT false ON EMPTY)) AS a
WHERE p.category_id IN (3, 4, 5)
ORDER BY p.sku;
```

```text
   sku   | brand  | color  | ram_gb | wireless 
---------+--------+--------+--------+----------
 ACC-001 | Orbit  | (null) | (null) | t
 ACC-002 | Keyz   | (null) | (null) | f
 ACC-003 | Orbit  | (null) | (null) | f
 AUD-001 | Sonora | (null) | (null) | t
 AUD-002 | Sonora | red    | (null) | t
 LAP-001 | Nimbus | silver |     16 | f
 LAP-002 | Nimbus | grey   |     32 | f
 LAP-003 | Orbit  | (null) |      8 | f
(8 rows)
```

### Constructors

The standard constructors mirror the `jsonb_build_*` functions, with standard clauses for NULL handling and key
uniqueness:

```sql
SELECT JSON_OBJECT('sku': sku, 'city': NULL ABSENT ON NULL)       AS absent_on_null,
       JSON_OBJECT('sku' VALUE sku, 'city' VALUE NULL)             AS null_on_null,
       JSON_ARRAY(sku, price, stock)                               AS arr,
       JSON_ARRAY(1, NULL, 2)                                      AS arr_absent_default
FROM products WHERE sku = 'ACC-001';
```

```text
   absent_on_null    |            null_on_null            |           arr           | arr_absent_default 
---------------------+------------------------------------+-------------------------+--------------------
 {"sku" : "ACC-001"} | {"sku" : "ACC-001", "city" : null} | ["ACC-001", 29.90, 150] | [1, 2]
(1 row)
```

Note the defaults differ: `JSON_OBJECT` defaults to `NULL ON NULL` (keep), `JSON_ARRAY` defaults to `ABSENT ON NULL`
(drop). The aggregate versions:

```sql
SELECT JSON_ARRAYAGG(sku ORDER BY sku RETURNING jsonb)          AS skus,
       JSON_OBJECTAGG(sku : stock RETURNING jsonb)              AS stock_by_sku
FROM products WHERE category_id = 5;
```

```text
          skus          |          stock_by_sku          
------------------------+--------------------------------
 ["AUD-001", "AUD-002"] | {"AUD-001": 25, "AUD-002": 40}
(1 row)
```

`JSON(text)` parses (and with `WITH UNIQUE KEYS` rejects duplicates), `JSON_SCALAR(x)` converts an SQL scalar to a
JSON scalar, and `JSON_SERIALIZE(j RETURNING text)` turns JSON back into text:

```sql
SELECT JSON('{"a":1}')                          AS parsed,
       JSON_SCALAR(now()::date)                 AS scalar_date,
       JSON_SCALAR(12.5)                        AS scalar_num,
       JSON_SERIALIZE(JSON('{"a": 1}'))         AS serialized,
       JSON_SERIALIZE('{"a": 1}'::jsonb)        AS serialized_jsonb;
```

```text
 parsed  | scalar_date  | scalar_num | serialized | serialized_jsonb 
---------+--------------+------------+------------+------------------
 {"a":1} | "2026-12-13" | 12.5       | {"a": 1}   | \x01
(1 row)
```

Pass `JSON_SERIALIZE` a `json` value. With a `jsonb` argument our PostgreSQL 19.0 build returned the meaningless
`\x01` shown above instead of the document text; for `jsonb`, a plain `::text` cast does the job.

```sql
SELECT JSON('{"a":1,"a":2}' WITH UNIQUE KEYS);
```

```text
ERROR:  duplicate JSON object key value
```

(`now()` makes `scalar_date` vary with the day you run it.)

Equivalent SQL Server 2025 and Oracle syntax, for comparison:

```sql
-- SQL Server 2025 (not run): native json type, JSON_VALUE/JSON_QUERY/OPENJSON, and JSON_OBJECTAGG/JSON_ARRAYAGG
SELECT JSON_VALUE(attributes, '$.brand') AS brand
FROM products
WHERE JSON_VALUE(attributes, '$.ram_gb' RETURNING int) >= 16;   -- RETURNING is new in 2025

-- Oracle Database 23ai (not run): native JSON type, dot notation and JSON_TABLE
SELECT p.attributes.brand.string() AS brand FROM products p;
```

## 8. jsonpath

jsonpath is the SQL/JSON path language: a small XPath-like language for navigating and filtering JSON. PostgreSQL
uses it in the SQL/JSON functions above and in its own operators and functions:

| Syntax | Returns | Meaning |
|---|---|---|
| `j @? 'path'` | boolean | does the path return any item? |
| `j @@ 'predicate'` | boolean | result of a jsonpath predicate (true/false/unknown) |
| `jsonb_path_exists(j, path [, vars, silent])` | boolean | function form of `@?` |
| `jsonb_path_match(j, path [, vars, silent])` | boolean | function form of `@@` |
| `jsonb_path_query(j, path [, vars, silent])` | setof jsonb | all items |
| `jsonb_path_query_array(...)` | jsonb | all items wrapped in an array |
| `jsonb_path_query_first(...)` | jsonb | first item |

### Syntax summary

| Element | Meaning |
|---|---|
| `$` | the context item (the whole document) |
| `.key`, `."key with space"` | object member |
| `.*` | all members of an object |
| `[0]`, `[last]`, `[1 to 3]`, `[*]` | array elements (zero-based) |
| `.**`, `.**{2 to 3}` | all levels (recursive descent, PostgreSQL extension) |
| `? (predicate)` | filter; `@` is the current item |
| `$var` | variable passed in via `vars` or `PASSING` |
| `==`, `!=`, `<>`, `<`, `<=`, `>`, `>=`, `&&`, `\|\|`, `!` | comparisons and logic |
| `exists (path)`, `like_regex "re" flag "i"`, `starts with "s"`, `is unknown` | predicates |
| `.type()`, `.size()`, `.double()`, `.integer()`, `.number()`, `.string()`, `.boolean()`, `.ceiling()`, `.floor()`, `.abs()` | item methods |
| `.keyvalue()`, `.datetime()`, `.datetime("template")` | item methods |
| `lax` / `strict` prefix | error-handling mode (default `lax`) |

### Querying

```sql
SELECT doc_id, jsonb_path_query(body, '$.lines[*].sku') AS sku
FROM documents
ORDER BY doc_id, sku;
```

```text
 doc_id |    sku    
--------+-----------
      1 | "ACC-001"
      1 | "LAP-001"
      2 | "BOK-001"
      2 | "BOK-002"
      4 | "AUD-001"
(5 rows)
```

Filters and arithmetic: lines over 50 EUR, computed amount per line:

```sql
SELECT doc_id,
       jsonb_path_query_array(body, '$.lines[*] ? (@.price > 50).sku')       AS expensive,
       jsonb_path_query_first(body, '$.lines[0].price * $.lines[0].qty')    AS first_amount,
       jsonb_path_query_first(body, '$.lines.size()')                        AS n_lines
FROM documents
WHERE body @? '$.lines'
ORDER BY doc_id;
```

```text
 doc_id |  expensive  | first_amount | n_lines 
--------+-------------+--------------+---------
      1 | ["LAP-001"] | 1299.00      | 2
      2 | ["BOK-002"] | 79.98        | 2
      4 | ["AUD-001"] | 249.00       | 1
(3 rows)
```

`$.lines.size()` works in lax mode even though `.size()` is applied to an array as a whole: in lax mode an array
is not automatically unwrapped for methods that operate on arrays.

`@?` and `@@` as `WHERE` conditions. `@?` asks "does this path return something?", `@@` evaluates a predicate:

```sql
SELECT sku FROM products WHERE attributes @? '$.ram_gb ? (@ >= 16)' ORDER BY sku;
```

```text
   sku   
---------
 LAP-001
 LAP-002
(2 rows)
```

```sql
SELECT sku FROM products WHERE attributes @@ '$.ram_gb >= 16' ORDER BY sku;
```

```text
   sku   
---------
 LAP-001
 LAP-002
(2 rows)
```

Both give the same result here; `@?` with a filter is the usual style. String predicates:

```sql
SELECT sku, attributes ->> 'brand' AS brand
FROM products
WHERE attributes @? '$.brand ? (@ like_regex "^s" flag "i" || @ starts with "Ed")'
ORDER BY sku;
```

```text
   sku   | brand  
---------+--------
 AUD-001 | Sonora
 AUD-002 | Sonora
 KIT-002 | Edge
 KIT-003 | Edge
(4 rows)
```

`exists` inside a filter, applied to the documents:

```sql
SELECT body ->> 'number' AS number
FROM documents
WHERE body @? '$ ? (exists (@.discount) || @.customer.country == "US")'
ORDER BY 1;
```

```text
  number  
----------
 INV-1003
 TCK-7
(2 rows)
```

### Variables

Pass values via the `vars` argument (a jsonb object) rather than concatenating them into the path string. This is
the jsonpath equivalent of bind parameters:

```sql
SELECT sku
FROM products
WHERE jsonb_path_exists(attributes, '$ ? (@.brand == $b && @.wireless == true)', jsonb_build_object('b', 'Sonora'))
ORDER BY sku;
```

```text
   sku   
---------
 AUD-001
 AUD-002
(2 rows)
```

### `keyvalue()`, `type()` and recursive descent

```sql
SELECT jsonb_path_query(attributes, '$.keyvalue()') AS kv
FROM products WHERE sku = 'KIT-001';
```

```text
                     kv                      
---------------------------------------------
 {"id": 0, "key": "bar", "value": 15}
 {"id": 0, "key": "brand", "value": "Caffè"}
(2 rows)
```

```sql
SELECT jsonb_path_query(body, 'strict $.**.pct') AS any_depth_pct,
       jsonb_path_query(body, '$.discount.code.type()') AS t
FROM documents WHERE doc_id = 4;
```

```text
 any_depth_pct |    t     
---------------+----------
 10            | "string"
(1 row)
```

### lax versus strict

The default mode is `lax`. In lax mode, structural mismatches are tolerated: a missing key simply yields nothing, and
arrays are unwrapped automatically when a member accessor is applied to them. In `strict` mode the same mismatch is
an error (which the functions report unless `silent` is true; the `@?` and `@@` operators always suppress such errors).

```sql
SELECT jsonb_path_query_array('{"a": [{"b": 1}, {"b": 2}]}', 'lax $.a.b')    AS lax_unwraps,
       jsonb_path_query_array('{"a": [{"b": 1}, {"b": 2}]}', 'lax $.missing') AS lax_missing;
```

```text
 lax_unwraps | lax_missing 
-------------+-------------
 [1, 2]      | []
(1 row)
```

```sql
SELECT jsonb_path_query_array('{"a": [{"b": 1}, {"b": 2}]}', 'strict $.a.b');
```

```text
ERROR:  jsonpath member accessor can only be applied to an object
```

```sql
SELECT jsonb_path_query_array('{"a": 1}', 'strict $.missing');
```

```text
ERROR:  JSON object does not contain key "missing"
```

```sql
SELECT jsonb_path_query_array('{"a": 1}', 'strict $.missing', silent => true) AS silenced;
```

```text
 silenced 
----------
 []
(1 row)
```

Lax unwrapping has a subtle consequence with `.**`: the recursive accessor can visit array elements twice (once as
the array is unwrapped and once as elements), so with `.**` prefer `strict`:

```sql
SELECT jsonb_path_query_array('{"a": [{"b": 1}]}', 'lax $.**.b')    AS lax_dupes,
       jsonb_path_query_array('{"a": [{"b": 1}]}', 'strict $.**.b') AS strict_once;
```

```text
 lax_dupes | strict_once 
-----------+-------------
 [1, 1]    | [1]
(1 row)
```

### Dates in jsonpath

`.datetime()` parses ISO 8601 strings (or a given template), enabling date comparisons inside the document.
Comparisons involving time zones are not "immutable", so the `_tz` variants of the functions are needed:

```sql
SELECT jsonb_path_query_array(
         '{"events":[{"at":"2026-01-05"},{"at":"2026-07-01"},{"at":"2026-11-20"}]}',
         '$.events[*] ? (@.at.datetime() >= "2026-06-01".datetime()).at') AS since_june;
```

```text
          since_june          
------------------------------
 ["2026-07-01", "2026-11-20"]
(1 row)
```

## 9. Indexing JSON

Without an index, every JSON predicate is a sequential scan that parses or walks every document. There are three
indexing strategies in PostgreSQL:

| Index | Supports | Size | Good for |
|---|---|---|---|
| GIN `jsonb_ops` (default) | `@>`, `?`, `?\|`, `?&`, `@?`, `@@` | larger | ad-hoc queries on any key |
| GIN `jsonb_path_ops` | `@>`, `@?`, `@@` (not `?` operators) | smaller, faster for `@>` | containment-heavy workloads |
| B-tree on an expression | `=`, `<`, `>`, `ORDER BY`, on one extracted key | small | one hot key, range queries, sorting |

`jsonb_ops` indexes every key and every value separately. `jsonb_path_ops` indexes a hash of each full path-to-value,
so it cannot answer "does key `k` exist", but it is more selective for containment (a lookup for
`{"brand":"Orbit"}` finds exactly the entries for that path and value, rather than intersecting entries for the key
"brand" and the value "Orbit").

To see real plans we need more than 15 rows. This builds a 200,000-row synthetic copy:

```sql
-- file: big-products.sql
CREATE TABLE big_products AS
SELECT g AS id,
       jsonb_build_object(
         'brand',  (ARRAY['Nimbus','Orbit','Keyz','Sonora','Edge','Lumo'])[1 + g % 6],
         'ram_gb', (ARRAY[8,16,32,64])[1 + g % 4],
         'color',  (ARRAY['silver','grey','black','red','blue'])[1 + g % 5],
         'tags',   jsonb_build_array('t' || (g % 50), 't' || (g % 7))
       ) || CASE WHEN g % 10 = 0 THEN '{"wireless": true}'::jsonb ELSE '{}' END AS attributes
FROM generate_series(1, 200000) AS g;
ANALYZE big_products;
```

```text
SELECT 200000
ANALYZE
```

Without an index:

```sql
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_products WHERE attributes @> '{"brand":"Orbit","ram_gb":64}';
```

```text
                                      QUERY PLAN                                       
---------------------------------------------------------------------------------------
 Finalize Aggregate
   ->  Gather
         Workers Planned: 2
         ->  Partial Aggregate
               ->  Parallel Seq Scan on big_products
                     Filter: (attributes @> '{"brand": "Orbit", "ram_gb": 64}'::jsonb)
(6 rows)
```

With the two GIN flavours:

```sql
CREATE INDEX big_attr_gin      ON big_products USING gin (attributes);
CREATE INDEX big_attr_gin_path ON big_products USING gin (attributes jsonb_path_ops);
SELECT indexrelname, pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes WHERE relname = 'big_products' ORDER BY 1;
```

```text
CREATE INDEX
CREATE INDEX
   indexrelname    |  size   
-------------------+---------
 big_attr_gin      | 2480 kB
 big_attr_gin_path | 1552 kB
(2 rows)
```

```sql
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_products WHERE attributes @> '{"brand":"Orbit","ram_gb":64}';
```

```text
                                     QUERY PLAN                                      
-------------------------------------------------------------------------------------
 Aggregate
   ->  Bitmap Heap Scan on big_products
         Recheck Cond: (attributes @> '{"brand": "Orbit", "ram_gb": 64}'::jsonb)
         ->  Bitmap Index Scan on big_attr_gin_path
               Index Cond: (attributes @> '{"brand": "Orbit", "ram_gb": 64}'::jsonb)
(5 rows)
```

```sql
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_products WHERE attributes ? 'wireless';
```

```text
                        QUERY PLAN                         
-----------------------------------------------------------
 Aggregate
   ->  Bitmap Heap Scan on big_products
         Recheck Cond: (attributes ? 'wireless'::text)
         ->  Bitmap Index Scan on big_attr_gin
               Index Cond: (attributes ? 'wireless'::text)
(5 rows)
```

The key-existence query could only use `jsonb_ops`. jsonpath predicates are indexable too, but GIN can only turn
equality comparisons (`@.ram_gb == 64`) into precise key/value lookups. A range comparison still shows up as a
"Bitmap Index Scan" in a plain `EXPLAIN`, which is misleading; `EXPLAIN ANALYZE` reveals the difference (row counts
are exact, they do not vary between runs):

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF, BUFFERS OFF)
SELECT count(*) FROM big_products WHERE attributes @? '$ ? (@.ram_gb == 64)';
```

```text
                                    QUERY PLAN                                     
-----------------------------------------------------------------------------------
 Aggregate (actual rows=1.00 loops=1)
   ->  Bitmap Heap Scan on big_products (actual rows=50000.00 loops=1)
         Recheck Cond: (attributes @? '$?(@."ram_gb" == 64)'::jsonpath)
         Heap Blocks: exact=3279
         ->  Bitmap Index Scan on big_attr_gin_path (actual rows=50000.00 loops=1)
               Index Cond: (attributes @? '$?(@."ram_gb" == 64)'::jsonpath)
               Index Searches: 1
(7 rows)
```

```sql
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY OFF, BUFFERS OFF)
SELECT count(*) FROM big_products WHERE attributes @? '$ ? (@.ram_gb > 32)';
```

```text
                                     QUERY PLAN                                     
------------------------------------------------------------------------------------
 Aggregate (actual rows=1.00 loops=1)
   ->  Bitmap Heap Scan on big_products (actual rows=50000.00 loops=1)
         Recheck Cond: (attributes @? '$?(@."ram_gb" > 32)'::jsonpath)
         Rows Removed by Index Recheck: 150000
         Heap Blocks: exact=3279
         ->  Bitmap Index Scan on big_attr_gin_path (actual rows=200000.00 loops=1)
               Index Cond: (attributes @? '$?(@."ram_gb" > 32)'::jsonpath)
               Index Searches: 1
(8 rows)
```

For the equality the index returned exactly the 50,000 matching rows. For `> 32` the index could only say "this
document has *something* at `ram_gb`", so the bitmap index scan returned every row and the recheck removed
150,000 of them: effectively a full scan with extra steps. For range queries and sorting on a single key, build an
expression B-tree index. The expression in the query must match the index expression exactly (same operator, same
cast):

```sql
CREATE INDEX big_ram ON big_products (((attributes ->> 'ram_gb')::int));
ANALYZE big_products;
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_products WHERE (attributes ->> 'ram_gb')::int > 32;
```

```text
CREATE INDEX
ANALYZE
                                 QUERY PLAN                                  
-----------------------------------------------------------------------------
 Aggregate
   ->  Bitmap Heap Scan on big_products
         Recheck Cond: (((attributes ->> 'ram_gb'::text))::integer > 32)
         ->  Bitmap Index Scan on big_ram
               Index Cond: (((attributes ->> 'ram_gb'::text))::integer > 32)
(5 rows)
```

```sql
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_products WHERE (attributes -> 'ram_gb')::int > 32;
```

```text
                                  QUERY PLAN                                  
------------------------------------------------------------------------------
 Finalize Aggregate
   ->  Gather
         Workers Planned: 2
         ->  Partial Aggregate
               ->  Parallel Seq Scan on big_products
                     Filter: (((attributes -> 'ram_gb'::text))::integer > 32)
(6 rows)
```

The second query wrote `->` instead of `->>`, so the expression differs and the index is not used. The same applies
to the `jsonb` subscript form. A good way to avoid this mismatch is a generated column, which gives the extracted
value a name (and statistics) and is indexed like any column:

```sql
ALTER TABLE big_products
  ADD COLUMN brand text GENERATED ALWAYS AS (attributes ->> 'brand') STORED;
CREATE INDEX big_brand ON big_products (brand);
ANALYZE big_products;
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_products WHERE brand = 'Keyz';
```

```text
ALTER TABLE
CREATE INDEX
ANALYZE
                    QUERY PLAN                    
--------------------------------------------------
 Aggregate
   ->  Bitmap Heap Scan on big_products
         Recheck Cond: (brand = 'Keyz'::text)
         ->  Bitmap Index Scan on big_brand
               Index Cond: (brand = 'Keyz'::text)
(5 rows)
```

PostgreSQL 18 added virtual generated columns (the default kind since then), but an index on a virtual generated
column is not supported, so use `STORED` when you want to index it. A GIN index can also be restricted to one key,
to index an array inside the document:

```sql
CREATE INDEX big_tags ON big_products USING gin ((attributes -> 'tags'));
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_products WHERE attributes -> 'tags' ? 't42';
```

```text
CREATE INDEX
                               QUERY PLAN                               
------------------------------------------------------------------------
 Aggregate
   ->  Bitmap Heap Scan on big_products
         Recheck Cond: ((attributes -> 'tags'::text) ? 't42'::text)
         ->  Bitmap Index Scan on big_tags
               Index Cond: ((attributes -> 'tags'::text) ? 't42'::text)
(5 rows)
```

A few rules for JSON indexing:

- Only operators are indexable, not their function equivalents (`jsonb_exists`, `jsonb_path_exists`).
- GIN indexes speed up reads but slow down writes; `fastupdate` (on by default) buffers new entries in a pending list.
- The planner has no per-key statistics inside a jsonb column; it estimates `@>` selectivity with a fixed guess.
  Extracted expressions with an index, or generated columns, do get statistics. Index details are in
  [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md).

```sql
DROP TABLE big_products;
```

## 10. JSON or columns?

JSON columns are a tool for genuinely variable data, not a replacement for schema design. A decision table:

| Use real columns when | Use JSON when |
|---|---|
| every row has the attribute | the set of attributes differs per row or per category (product specs) |
| you filter, join, sort or aggregate on it often | it is mostly read and written as a unit |
| it needs `NOT NULL`, `CHECK`, `FOREIGN KEY`, `UNIQUE` | the structure is owned by an external system (webhook payloads, API responses) |
| the type matters (money, dates) | you store it to replay or audit, not to query |
| you want accurate planner statistics | the schema is still changing quickly (prototype, then promote keys to columns) |

The shop schema follows this rule: `price` and `stock` are columns (validated, aggregated, used in joins), while
category-specific specs live in `attributes`. A common hybrid is to keep the document and promote hot keys to
generated columns (section 9).

You can still constrain JSON. `CHECK` constraints with jsonpath or operators enforce shape where it matters:

```sql
BEGIN;
ALTER TABLE products
  ADD CONSTRAINT attributes_is_object CHECK (jsonb_typeof(attributes) = 'object'),
  ADD CONSTRAINT ram_is_positive_int
      CHECK (NOT attributes ? 'ram_gb' OR attributes @@ '$.ram_gb.type() == "number" && $.ram_gb > 0');

UPDATE products SET attributes = attributes || '{"ram_gb": "lots"}' WHERE sku = 'LAP-001';
ROLLBACK;
```

```text
BEGIN
ALTER TABLE
ERROR:  new row for relation "products" violates check constraint "ram_is_positive_int"
DETAIL:  Failing row contains (1, LAP-001, UltraBook 14, 3, 1299.00, 12, {"brand": "Nimbus", "color": "silver", "ram_gb": "lots"}, f).
ROLLBACK
```

Anti-patterns to avoid:

- **Entity-attribute-value in JSON for core fields**: `{"price": ...}` instead of a `price` column loses typing,
  constraints and statistics.
- **Foreign keys in JSON**: `{"customer_id": 7}` cannot be enforced by `REFERENCES`. Use a column.
- **Large documents updated frequently**: each update rewrites the whole value (and the row).
- **Arrays that grow without bound** (an event log inside one document): use a child table.

The modeling side of this decision is covered in [Database design and modeling](09-database-design-and-modeling.md).

## 11. JSON in MySQL and MariaDB

### MySQL 8.4

MySQL has a native binary `JSON` type (validated on input, keys sorted and deduplicated much like `jsonb`). The
main pieces:

| Need | MySQL 8.4 |
|---|---|
| extract as JSON | `JSON_EXTRACT(j, '$.k')` or `j -> '$.k'` |
| extract as text | `JSON_UNQUOTE(JSON_EXTRACT(...))` or `j ->> '$.k'` |
| standard scalar | `JSON_VALUE(j, '$.k' RETURNING type)` |
| containment | `JSON_CONTAINS(target, candidate [, path])` |
| path exists | `JSON_CONTAINS_PATH(j, 'one'/'all', path, ...)` |
| element of array | `value MEMBER OF (json_array)` |
| any common element | `JSON_OVERLAPS(a, b)` |
| modify | `JSON_SET`, `JSON_INSERT`, `JSON_REPLACE`, `JSON_REMOVE`, `JSON_ARRAY_APPEND`, `JSON_MERGE_PATCH`, `JSON_MERGE_PRESERVE` |
| build | `JSON_OBJECT`, `JSON_ARRAY`, `JSON_OBJECTAGG`, `JSON_ARRAYAGG` |
| expand | `JSON_TABLE`, `JSON_KEYS` |
| validate | `JSON_VALID`, `JSON_SCHEMA_VALID`, `JSON_TYPE` |

Note that MySQL's `->` takes a path string (`'$.brand'`), unlike PostgreSQL's key name. Paths always start with `$`.

MySQL 8.4:

```sql
SELECT sku,
       attributes -> '$.brand'                        AS brand_json,
       attributes ->> '$.brand'                       AS brand_text,
       JSON_VALUE(attributes, '$.ram_gb' RETURNING UNSIGNED) AS ram
FROM products
WHERE category_id = 3;
```

```text
+---------+------------+------------+------+
| sku     | brand_json | brand_text | ram  |
+---------+------------+------------+------+
| LAP-001 | "Nimbus"   | Nimbus     |   16 |
| LAP-002 | "Nimbus"   | Nimbus     |   32 |
| LAP-003 | "Orbit"    | Orbit      |    8 |
+---------+------------+------------+------+
```

MySQL 8.4:

```sql
SELECT sku, attributes
FROM products
WHERE JSON_CONTAINS(attributes, '{"brand": "Orbit"}')
   OR JSON_CONTAINS_PATH(attributes, 'one', '$.layout', '$.ports')
ORDER BY sku;
```

```text
+---------+--------------------------------------+
| sku     | attributes                           |
+---------+--------------------------------------+
| ACC-001 | {"brand": "Orbit", "wireless": true} |
| ACC-002 | {"brand": "Keyz", "layout": "ISO"}   |
| ACC-003 | {"brand": "Orbit", "ports": 7}       |
| LAP-003 | {"brand": "Orbit", "ram_gb": 8}      |
+---------+--------------------------------------+
```

`JSON_SET` (insert or replace), `JSON_INSERT` (only if absent), `JSON_REPLACE` (only if present), `JSON_REMOVE`.
Unlike PostgreSQL, a SQL `NULL` value is stored as JSON `null` rather than nulling the whole document:

MySQL 8.4:

```sql
SELECT JSON_SET(attributes, '$.ram_gb', 64, '$.warranty', 2) AS set_both,
       JSON_INSERT(attributes, '$.ram_gb', 64)                AS insert_existing_noop,
       JSON_REPLACE(attributes, '$.warranty', 2)              AS replace_missing_noop,
       JSON_REMOVE(attributes, '$.color')                     AS removed,
       JSON_SET(attributes, '$.color', NULL)                  AS set_null
FROM products WHERE sku = 'LAP-002'\G
```

```text
*************************** 1. row ***************************
            set_both: {"brand": "Nimbus", "color": "grey", "ram_gb": 64, "warranty": 2}
insert_existing_noop: {"brand": "Nimbus", "color": "grey", "ram_gb": 32}
replace_missing_noop: {"brand": "Nimbus", "color": "grey", "ram_gb": 32}
             removed: {"brand": "Nimbus", "ram_gb": 32}
            set_null: {"brand": "Nimbus", "color": null, "ram_gb": 32}
```

`JSON_TABLE` in MySQL requires explicit column types and supports `NESTED PATH`, `FOR ORDINALITY`, `EXISTS PATH`,
`DEFAULT ... ON EMPTY`:

MySQL 8.4:

```sql
SELECT p.sku, jt.*
FROM products p,
     JSON_TABLE(p.attributes, '$' COLUMNS (
         brand    VARCHAR(20) PATH '$.brand',
         ram_gb   INT         PATH '$.ram_gb' DEFAULT '0' ON EMPTY,
         wireless BOOLEAN     EXISTS PATH '$.wireless')) AS jt
WHERE p.category_id IN (3, 4)
ORDER BY p.sku;
```

```text
+---------+--------+--------+----------+
| sku     | brand  | ram_gb | wireless |
+---------+--------+--------+----------+
| ACC-001 | Orbit  |      0 |        1 |
| ACC-002 | Keyz   |      0 |        0 |
| ACC-003 | Orbit  |      0 |        0 |
| LAP-001 | Nimbus |     16 |        0 |
| LAP-002 | Nimbus |     32 |        0 |
| LAP-003 | Orbit  |      8 |        0 |
+---------+--------+--------+----------+
```

Aggregation into JSON:

MySQL 8.4:

```sql
SELECT c.name AS category, JSON_ARRAYAGG(p.sku) AS skus, JSON_OBJECTAGG(p.sku, p.price) AS prices
FROM categories c JOIN products p USING (category_id)
WHERE c.category_id IN (4, 5)
GROUP BY c.name;
```

```text
+-------------+-----------------------------------+--------------------------------------------------------+
| category    | skus                              | prices                                                 |
+-------------+-----------------------------------+--------------------------------------------------------+
| Accessories | ["ACC-001", "ACC-002", "ACC-003"] | {"ACC-001": 29.90, "ACC-002": 89.00, "ACC-003": 45.50} |
| Audio       | ["AUD-001", "AUD-002"]            | {"AUD-001": 249.00, "AUD-002": 79.00}                  |
+-------------+-----------------------------------+--------------------------------------------------------+
```

`JSON_ARRAYAGG` in MySQL does not accept `ORDER BY`; element order is not guaranteed.

#### Indexing JSON in MySQL

MySQL cannot index a JSON column directly. There are two mechanisms:

1. **A generated column, then a normal index** (or a functional index, which MySQL implements as a hidden generated
   column). Functional indexes on JSON need a `CAST` or `JSON_VALUE ... RETURNING`, because `->>` returns `LONGTEXT`
   with the `utf8mb4_bin` collation, which cannot be indexed without a length.
2. **Multi-valued indexes** (8.0.17+) on a JSON array, with `CAST(... AS type ARRAY)`, used by `MEMBER OF`,
   `JSON_CONTAINS` and `JSON_OVERLAPS`.

MySQL 8.4:

```sql
ALTER TABLE products
  ADD COLUMN brand VARCHAR(40) GENERATED ALWAYS AS (attributes ->> '$.brand') VIRTUAL,
  ADD INDEX idx_brand (brand);
EXPLAIN SELECT sku FROM products WHERE brand = 'Orbit';
EXPLAIN SELECT sku FROM products WHERE attributes ->> '$.brand' = 'Orbit';
```

```text
+----+-------------+----------+------------+------+---------------+-----------+---------+-------+------+----------+-------+
| id | select_type | table    | partitions | type | possible_keys | key       | key_len | ref   | rows | filtered | Extra |
+----+-------------+----------+------------+------+---------------+-----------+---------+-------+------+----------+-------+
|  1 | SIMPLE      | products | NULL       | ref  | idx_brand     | idx_brand | 163     | const |    3 |   100.00 | NULL  |
+----+-------------+----------+------------+------+---------------+-----------+---------+-------+------+----------+-------+
+----+-------------+----------+------------+------+---------------+-----------+---------+-------+------+----------+-------+
| id | select_type | table    | partitions | type | possible_keys | key       | key_len | ref   | rows | filtered | Extra |
+----+-------------+----------+------------+------+---------------+-----------+---------+-------+------+----------+-------+
|  1 | SIMPLE      | products | NULL       | ref  | idx_brand     | idx_brand | 163     | const |    3 |   100.00 | NULL  |
+----+-------------+----------+------------+------+---------------+-----------+---------+-------+------+----------+-------+
```

The second `EXPLAIN` shows that MySQL's optimizer recognizes the expression `attributes ->> '$.brand'` as matching
the generated column and uses its index. A functional index without a named column:

MySQL 8.4:

```sql
CREATE INDEX idx_ram ON products ((CAST(attributes ->> '$.ram_gb' AS UNSIGNED)));
EXPLAIN SELECT sku FROM products WHERE CAST(attributes ->> '$.ram_gb' AS UNSIGNED) >= 16;
```

```text
+----+-------------+----------+------------+-------+---------------+---------+---------+------+------+----------+-------------+
| id | select_type | table    | partitions | type  | possible_keys | key     | key_len | ref  | rows | filtered | Extra       |
+----+-------------+----------+------------+-------+---------------+---------+---------+------+------+----------+-------------+
|  1 | SIMPLE      | products | NULL       | range | idx_ram       | idx_ram | 9       | NULL |    2 |   100.00 | Using where |
+----+-------------+----------+------------+-------+---------------+---------+---------+------+------+----------+-------------+
```

A multi-valued index on a tags array:

MySQL 8.4:

```sql
CREATE TABLE articles_json (
  id   INT PRIMARY KEY,
  doc  JSON NOT NULL,
  INDEX idx_tags ((CAST(doc -> '$.tags' AS CHAR(30) ARRAY)))
);
INSERT INTO articles_json VALUES
 (1, '{"title":"Choosing a laptop","tags":["laptops","buying-guide"]}'),
 (2, '{"title":"Espresso basics","tags":["kitchen","coffee"]}'),
 (3, '{"title":"Wireless audio","tags":["audio","wireless","buying-guide"]}');
SELECT id, doc ->> '$.title' AS title FROM articles_json WHERE 'buying-guide' MEMBER OF (doc -> '$.tags');
EXPLAIN SELECT id FROM articles_json WHERE 'buying-guide' MEMBER OF (doc -> '$.tags');
SELECT id FROM articles_json WHERE JSON_OVERLAPS(doc -> '$.tags', '["coffee","audio"]');
```

```text
+----+-------------------+
| id | title             |
+----+-------------------+
|  1 | Choosing a laptop |
|  3 | Wireless audio    |
+----+-------------------+
+----+-------------+---------------+------------+------+---------------+----------+---------+-------+------+----------+-------------+
| id | select_type | table         | partitions | type | possible_keys | key      | key_len | ref   | rows | filtered | Extra       |
+----+-------------+---------------+------------+------+---------------+----------+---------+-------+------+----------+-------------+
|  1 | SIMPLE      | articles_json | NULL       | ref  | idx_tags      | idx_tags | 123     | const |    2 |   100.00 | Using where |
+----+-------------+---------------+------------+------+---------------+----------+---------+-------+------+----------+-------------+
+----+
| id |
+----+
|  2 |
|  3 |
+----+
```

MySQL also performs **partial in-place updates** of JSON columns when an `UPDATE` uses `JSON_SET`, `JSON_REPLACE` or
`JSON_REMOVE` on the same column and the new value is not larger than the old one; this reduces binary log volume
with `binlog_row_value_options=PARTIAL_JSON`. PostgreSQL always rewrites the whole value.

### MariaDB 11.4

In MariaDB, `JSON` is an alias for `LONGTEXT` with an automatic `CHECK (JSON_VALID(col))` constraint. The value is
stored as text, exactly as inserted: no normalization, no binary format. Most of the function names match MySQL's,
but there are differences:

MariaDB 11.4:

```sql
SHOW CREATE TABLE products\G
```

```text
*************************** 1. row ***************************
       Table: products
Create Table: CREATE TABLE `products` (
  `product_id` int(11) NOT NULL AUTO_INCREMENT,
  `sku` varchar(20) NOT NULL,
  `name` varchar(200) NOT NULL,
  `category_id` int(11) NOT NULL,
  `price` decimal(10,2) NOT NULL CHECK (`price` >= 0),
  `stock` int(11) NOT NULL DEFAULT 0 CHECK (`stock` >= 0),
  `attributes` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_bin NOT NULL CHECK (json_valid(`attributes`)),
  `discontinued` tinyint(1) NOT NULL DEFAULT 0,
  PRIMARY KEY (`product_id`),
  UNIQUE KEY `sku` (`sku`),
  KEY `category_id` (`category_id`),
  CONSTRAINT `products_ibfk_1` FOREIGN KEY (`category_id`) REFERENCES `categories` (`category_id`)
) ENGINE=InnoDB AUTO_INCREMENT=16 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_uca1400_ai_ci
```

MariaDB 11.4 (no `->`/`->>` operators; use the functions; `JSON_EXTRACT` returns quoted JSON):

```sql
SELECT sku,
       JSON_EXTRACT(attributes, '$.brand')  AS extract_json,
       JSON_VALUE(attributes, '$.brand')    AS value_text,
       JSON_QUERY(attributes, '$')          AS query_obj
FROM products
WHERE category_id = 3;
```

```text
+---------+--------------+------------+-------------------------------------------------+
| sku     | extract_json | value_text | query_obj                                       |
+---------+--------------+------------+-------------------------------------------------+
| LAP-001 | "Nimbus"     | Nimbus     | {"brand":"Nimbus","ram_gb":16,"color":"silver"} |
| LAP-002 | "Nimbus"     | Nimbus     | {"brand":"Nimbus","ram_gb":32,"color":"grey"}   |
| LAP-003 | "Orbit"      | Orbit      | {"brand":"Orbit","ram_gb":8}                    |
+---------+--------------+------------+-------------------------------------------------+
```

```sql
SELECT attributes -> '$.brand' FROM products;
```

```text
--------------
SELECT attributes -> '$.brand' FROM products
--------------

ERROR 1064 (42000) at line 1: You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near '> '$.brand' FROM products' at line 1
```

Text storage shows up when you compare JSON values. MySQL compares JSON documents semantically; MariaDB compares
strings unless you normalize first (`JSON_NORMALIZE`, 10.7+, or `JSON_EQUALS`):

MariaDB 11.4:

```sql
SELECT '{"a":1,"b":2}' = '{"b":2, "a":1}'                     AS string_compare,
       JSON_EQUALS('{"a":1,"b":2}', '{"b":2, "a":1}')         AS json_equals,
       JSON_NORMALIZE('{"b":2, "a":1.0}')                     AS normalized;
```

```text
+----------------+-------------+-----------------------+
| string_compare | json_equals | normalized            |
+----------------+-------------+-----------------------+
|              0 |           1 | {"a":1.0E0,"b":2.0E0} |
+----------------+-------------+-----------------------+
```

`JSON_NORMALIZE` sorts keys, removes whitespace and rewrites numbers in a canonical double form (`1.0E0`), so it is
meant for comparing and for unique indexes on JSON, not for display.

MySQL 8.4 (JSON-typed values compare as JSON):

```sql
SELECT CAST('{"a":1,"b":2}' AS JSON) = CAST('{"b":2, "a":1}' AS JSON) AS json_compare;
```

```text
+--------------+
| json_compare |
+--------------+
|            1 |
+--------------+
```

`JSON_TABLE` exists in MariaDB since 10.6 with the same syntax as MySQL:

MariaDB 11.4:

```sql
SELECT p.sku, jt.brand, jt.ram_gb
FROM products p,
     JSON_TABLE(p.attributes, '$' COLUMNS (brand VARCHAR(20) PATH '$.brand',
                                           ram_gb INT PATH '$.ram_gb')) AS jt
WHERE p.category_id = 3;
```

```text
+---------+--------+--------+
| sku     | brand  | ram_gb |
+---------+--------+--------+
| LAP-001 | Nimbus |     16 |
| LAP-002 | Nimbus |     32 |
| LAP-003 | Orbit  |      8 |
+---------+--------+--------+
```

MariaDB has no multi-valued indexes; to index a JSON key, add a virtual or persistent generated column and index it:

MariaDB 11.4:

```sql
ALTER TABLE products
  ADD COLUMN brand VARCHAR(40) AS (JSON_VALUE(attributes, '$.brand')) VIRTUAL,
  ADD INDEX idx_brand (brand);
EXPLAIN SELECT sku FROM products WHERE brand = 'Orbit';
```

```text
+------+-------------+----------+------+---------------+-----------+---------+-------+------+-------------+
| id   | select_type | table    | type | possible_keys | key       | key_len | ref   | rows | Extra       |
+------+-------------+----------+------+---------------+-----------+---------+-------+------+-------------+
|    1 | SIMPLE      | products | ref  | idx_brand     | idx_brand | 163     | const | 3    | Using where |
+------+-------------+----------+------+---------------+-----------+---------+-------+------+-------------+
```

MariaDB 11.4, unlike MySQL, does not substitute the generated column when you write the expression itself, so
queries must reference the column `brand`:

MariaDB 11.4:

```sql
EXPLAIN SELECT sku FROM products WHERE JSON_VALUE(attributes, '$.brand') = 'Orbit';
```

```text
+------+-------------+----------+------+---------------+------+---------+------+------+-------------+
| id   | select_type | table    | type | possible_keys | key  | key_len | ref  | rows | Extra       |
+------+-------------+----------+------+---------------+------+---------+------+------+-------------+
|    1 | SIMPLE      | products | ALL  | NULL          | NULL | NULL    | NULL | 15   | Using where |
+------+-------------+----------+------+---------------+------+---------+------+------+-------------+
```

## 12. JSON in SQLite

SQLite has no JSON column type; JSON is stored as `TEXT` (validated, if you want, by a `CHECK (json_valid(...))`,
as in the shop schema) or, since 3.45, as a binary `JSONB` blob. The JSON functions are built in.

| Need | SQLite |
|---|---|
| extract as JSON | `j -> '$.k'` or `j -> 'k'` |
| extract as SQL value | `j ->> '$.k'`, `json_extract(j, '$.k')` |
| type | `json_type(j, path)` |
| modify | `json_set`, `json_insert`, `json_replace`, `json_remove`, `json_patch` (RFC 7396 merge) |
| build | `json_object`, `json_array`, `json_group_array`, `json_group_object` |
| expand | `json_each`, `json_tree` (table-valued functions) |
| binary | `jsonb(...)`, `jsonb_extract`, `jsonb_set`, ... |

SQLite's `->` accepts a full path or a bare key; `->>` returns an SQL value of the matching type (INTEGER, REAL,
TEXT), not always text:

SQLite 3.55:

```sql
SELECT sku,
       attributes -> 'brand'        AS brand_json,
       attributes ->> 'brand'       AS brand_text,
       attributes ->> '$.ram_gb'    AS ram,
       typeof(attributes ->> 'ram_gb') AS ram_type
FROM products WHERE category_id = 3;
```

```text
╭─────────┬────────────┬────────────┬─────┬──────────╮
│   sku   │ brand_json │ brand_text │ ram │ ram_type │
╞═════════╪════════════╪════════════╪═════╪══════════╡
│ LAP-001 │ "Nimbus"   │ Nimbus     │  16 │ integer  │
│ LAP-002 │ "Nimbus"   │ Nimbus     │  32 │ integer  │
│ LAP-003 │ "Orbit"    │ Orbit      │   8 │ integer  │
╰─────────┴────────────┴────────────┴─────┴──────────╯
```

`json_each` expands an object or array (the columns include `key`, `value`, `type`, `fullkey`, `path`):

SQLite 3.55:

```sql
SELECT j.key, j.type, count(*) AS n
FROM products p, json_each(p.attributes) AS j
GROUP BY j.key, j.type
ORDER BY n DESC, j.key
LIMIT 5;
```

```text
╭──────────┬─────────┬────╮
│   key    │  type   │ n  │
╞══════════╪═════════╪════╡
│ brand    │ text    │ 12 │
│ color    │ text    │  4 │
│ language │ text    │  3 │
│ pages    │ integer │  3 │
│ ram_gb   │ integer │  3 │
╰──────────┴─────────┴────╯
```

`json_tree` walks recursively, which is SQLite's answer to `.**`:

SQLite 3.55:

```sql
SELECT fullkey, type, atom
FROM json_tree('{"customer":{"name":"Alice","country":"FR"},"lines":[{"sku":"LAP-001"}]}')
WHERE atom IS NOT NULL;
```

```text
╭────────────────────┬──────┬─────────╮
│      fullkey       │ type │  atom   │
╞════════════════════╪══════╪═════════╡
│ $.customer.name    │ text │ Alice   │
│ $.customer.country │ text │ FR      │
│ $.lines[0].sku     │ text │ LAP-001 │
╰────────────────────┴──────┴─────────╯
```

Modification functions return a new text value:

SQLite 3.55:

```sql
SELECT json_set(attributes, '$.ram_gb', 64, '$.warranty', 2) AS set_both,
       json_remove(attributes, '$.color')                    AS removed,
       json_patch(attributes, '{"color":null,"ports":2}')    AS patched
FROM products WHERE sku = 'LAP-002';
```

```text
╭────────────────────────────────────────────────────────────┬────────────────────────────────┬──────────────────────────────────────────╮
│                          set_both                          │            removed             │                 patched                  │
╞════════════════════════════════════════════════════════════╪════════════════════════════════╪══════════════════════════════════════════╡
│ {"brand":"Nimbus","ram_gb":64,"color":"grey","warranty":2} │ {"brand":"Nimbus","ram_gb":32} │ {"brand":"Nimbus","ram_gb":32,"ports":2} │
╰────────────────────────────────────────────────────────────┴────────────────────────────────┴──────────────────────────────────────────╯
```

`json_patch` implements JSON Merge Patch (RFC 7396): a `null` in the patch deletes the key. Aggregation:

SQLite 3.55:

```sql
SELECT category_id, json_group_array(sku) AS skus,
       json_group_object(sku, price) AS prices
FROM (SELECT * FROM products WHERE category_id IN (4, 5) ORDER BY sku)
GROUP BY category_id;
```

```text
╭─────────────┬─────────────────────────────────┬────────────────────────────────────────────────╮
│ category_id │              skus               │                     prices                     │
╞═════════════╪═════════════════════════════════╪════════════════════════════════════════════════╡
│           4 │ ["ACC-001","ACC-002","ACC-003"] │ {"ACC-001":29.9,"ACC-002":89.0,"ACC-003":45.5} │
│           5 │ ["AUD-001","AUD-002"]           │ {"AUD-001":249.0,"AUD-002":79.0}               │
╰─────────────┴─────────────────────────────────┴────────────────────────────────────────────────╯
```

The binary JSONB format (3.45+) avoids reparsing on every access. `jsonb()` converts text to the blob, and every
`json_*` function has a `jsonb_*` twin that returns the blob. The text functions accept both formats:

SQLite 3.55:

```sql
SELECT length(attributes) AS text_bytes, length(jsonb(attributes)) AS jsonb_bytes,
       typeof(jsonb(attributes)) AS stored_as,
       jsonb(attributes) ->> 'brand' AS brand,
       json(jsonb(attributes)) AS back_to_text
FROM products WHERE sku = 'AUD-002';
```

```text
╭────────────┬─────────────┬───────────┬────────┬──────────────────────────────────────────────────╮
│ text_bytes │ jsonb_bytes │ stored_as │ brand  │                   back_to_text                   │
╞════════════╪═════════════╪═══════════╪════════╪══════════════════════════════════════════════════╡
│         48 │          35 │ blob      │ Sonora │ {"brand":"Sonora","wireless":true,"color":"red"} │
╰────────────┴─────────────┴───────────┴────────┴──────────────────────────────────────────────────╯
```

Indexing in SQLite: an index on an expression, used when the query repeats the expression exactly:

SQLite 3.55:

```sql
CREATE INDEX products_brand ON products (attributes ->> 'brand');
EXPLAIN QUERY PLAN SELECT sku FROM products WHERE attributes ->> 'brand' = 'Orbit';
EXPLAIN QUERY PLAN SELECT sku FROM products WHERE json_extract(attributes, '$.brand') = 'Orbit';
```

```text
QUERY PLAN
`--SEARCH products USING INDEX products_brand (<expr>=?)
QUERY PLAN
`--SCAN products
```

`->> 'brand'` and `json_extract(..., '$.brand')` return the same values but are different expressions, so only the
first query uses the index. Pick one spelling (or a generated column) and stick to it.

## 13. PostgreSQL arrays

Every PostgreSQL type has an array type (`int[]`, `text[]`, `jsonb[]`, even arrays of composite types). Arrays are
a good fit for small, bounded, ordered lists of scalars that are read together with their row: tags, a fixed set of
labels, a short history of values. They are a bad fit for anything you need to reference with a foreign key, update
one element at a time under concurrency, or let grow without bound; that calls for a child table.

```sql
-- file: product-tags.sql
CREATE TABLE product_tags (
    product_id integer PRIMARY KEY REFERENCES products,
    tags       text[]  NOT NULL DEFAULT '{}',
    ratings    int[]                       -- star ratings received, in order
);

INSERT INTO product_tags VALUES
 (1,  '{laptop,ultralight,bestseller}', '{5,4,5,5}'),
 (2,  ARRAY['laptop','workstation'],     ARRAY[5,5,4]),
 (3,  '{laptop,student,clearance}',      '{3,4}'),
 (4,  '{accessory,wireless,bestseller}', '{4,4,5,3,5}'),
 (7,  '{audio,wireless,"noise cancelling"}', '{5}'),
 (8,  '{audio,wireless}',                NULL),
 (9,  '{kitchen,coffee}',                '{}'),
 (13, '{book,sql}',                      '{5,5,4}');
```

```text
CREATE TABLE
INSERT 0 8
```

### Literals and construction

Two syntaxes: the string literal `'{a,b,c}'` (elements containing spaces, commas, braces or quotes must be
double-quoted inside it) and the `ARRAY[...]` constructor, which takes expressions and infers the type.
`ARRAY(subquery)` builds an array from a query's rows:

```sql
SELECT '{1,2,3}'::int[]                         AS literal,
       ARRAY[1, 2, 3]                           AS constructor,
       '{"noise cancelling", "a,b"}'::text[]   AS quoted,
       ARRAY(SELECT sku FROM products WHERE category_id = 5 ORDER BY sku) AS from_query,
       '{}'::text[]                             AS empty;
```

```text
 literal | constructor |           quoted           |    from_query     | empty 
---------+-------------+----------------------------+-------------------+-------
 {1,2,3} | {1,2,3}     | {"noise cancelling","a,b"} | {AUD-001,AUD-002} | {}
(1 row)
```

### Subscripts and slices

Arrays are **1-based** by default. An out-of-range subscript returns NULL, not an error. Slices `[lo:hi]` return an
array; either bound may be omitted.

```sql
SELECT product_id, tags,
       tags[1]     AS first,
       tags[array_length(tags, 1)] AS last,
       tags[10]    AS out_of_range,
       tags[2:3]   AS slice,
       tags[:2]    AS first_two,
       cardinality(tags) AS n
FROM product_tags
WHERE product_id IN (1, 2, 9)
ORDER BY product_id;
```

```text
 product_id |              tags              |  first  |    last     | out_of_range |          slice          |      first_two       | n 
------------+--------------------------------+---------+-------------+--------------+-------------------------+----------------------+---
          1 | {laptop,ultralight,bestseller} | laptop  | bestseller  | (null)       | {ultralight,bestseller} | {laptop,ultralight}  | 3
          2 | {laptop,workstation}           | laptop  | workstation | (null)       | {workstation}           | {laptop,workstation} | 2
          9 | {kitchen,coffee}               | kitchen | coffee      | (null)       | {coffee}                | {kitchen,coffee}     | 2
(3 rows)
```

`array_length(a, 1)` returns NULL for an empty array (it has no dimension 1); `cardinality(a)` returns 0. That
difference bites in `WHERE array_length(tags, 1) = 0`, which never matches:

```sql
SELECT product_id, ratings,
       array_length(ratings, 1) AS array_length,
       cardinality(ratings)     AS cardinality
FROM product_tags WHERE product_id IN (8, 9, 13) ORDER BY product_id;
```

```text
 product_id | ratings | array_length | cardinality 
------------+---------+--------------+-------------
          8 | (null)  |       (null) |      (null)
          9 | {}      |       (null) |           0
         13 | {5,5,4} |            3 |           3
(3 rows)
```

Multidimensional arrays must be rectangular, and a subscript with fewer indexes than dimensions does not return a
sub-array (use a slice):

```sql
SELECT m, m[2][1] AS element, m[2:2] AS row_two, array_dims(m) AS dims
FROM (SELECT ARRAY[[1, 2], [3, 4], [5, 6]] AS m) AS t;
```

```text
          m          | element | row_two |    dims    
---------------------+---------+---------+------------
 {{1,2},{3,4},{5,6}} |       3 | {{3,4}} | [1:3][1:2]
(1 row)
```

### Searching: `ANY`, `ALL`, containment, overlap

`value = ANY(array)` is true if any element equals the value; `value op ALL(array)` requires all. The containment
operators `@>` (contains), `<@` (is contained by) and `&&` (overlaps, i.e. has a common element) are indexable with GIN.

```sql
SELECT p.sku, t.tags
FROM product_tags t JOIN products p USING (product_id)
WHERE 'wireless' = ANY (t.tags)
ORDER BY p.sku;
```

```text
   sku   |                tags                 
---------+-------------------------------------
 ACC-001 | {accessory,wireless,bestseller}
 AUD-001 | {audio,wireless,"noise cancelling"}
 AUD-002 | {audio,wireless}
(3 rows)
```

```sql
SELECT p.sku,
       t.tags @> '{laptop,bestseller}' AS has_both,
       t.tags && '{clearance,student}' AS has_either,
       t.tags <@ '{laptop,workstation,ultralight,student,clearance,bestseller}' AS only_laptop_tags
FROM product_tags t JOIN products p USING (product_id)
WHERE 'laptop' = ANY (t.tags)
ORDER BY p.sku;
```

```text
   sku   | has_both | has_either | only_laptop_tags 
---------+----------+------------+------------------
 LAP-001 | t        | f          | t
 LAP-002 | f        | f          | t
 LAP-003 | f        | t          | t
(3 rows)
```

`ALL` with ratings: products where every rating is at least 4. Mind the empty-array case: `ALL` over an empty array
is true (vacuously), and over NULL it is NULL:

```sql
SELECT product_id, ratings, 4 <= ALL (ratings) AS all_at_least_4
FROM product_tags ORDER BY product_id;
```

```text
 product_id |   ratings   | all_at_least_4 
------------+-------------+----------------
          1 | {5,4,5,5}   | t
          2 | {5,5,4}     | t
          3 | {3,4}       | f
          4 | {4,4,5,3,5} | f
          7 | {5}         | t
          8 | (null)      | (null)
          9 | {}          | t
         13 | {5,5,4}     | t
(8 rows)
```

`= ANY` with an array parameter is the idiomatic replacement for building an `IN (...)` list in application code, since
the whole list is one bind parameter (`WHERE sku = ANY($1)` with `$1 = '{LAP-001,ACC-001}'`):

```sql
SELECT product_id, sku FROM products WHERE sku = ANY ('{LAP-001,ACC-001,NOPE-9}'::text[]) ORDER BY 1;
```

```text
 product_id |   sku   
------------+---------
          1 | LAP-001
          4 | ACC-001
(2 rows)
```

NULL semantics follow `IN`: if no element matches and the array contains a NULL, the result is NULL, not false. So
`NOT (x = ANY(arr))` can unexpectedly filter out rows:

```sql
SELECT 3 = ANY (ARRAY[1, 2, NULL]) AS any_result,
       3 <> ALL (ARRAY[1, 2, NULL]) AS all_result,
       ARRAY[1, NULL] @> ARRAY[1]   AS contains_ignores_nulls;
```

```text
 any_result | all_result | contains_ignores_nulls 
------------+------------+------------------------
 (null)     | (null)     | t
(1 row)
```

### `unnest` and `WITH ORDINALITY`

`unnest` turns an array into rows. `WITH ORDINALITY` adds the position, which is the reliable way to keep the
order. With several arrays, `unnest(a, b)` zips them (padding the shorter with NULLs):

```sql
SELECT p.sku, u.tag, u.pos
FROM product_tags t
JOIN products p USING (product_id)
CROSS JOIN LATERAL unnest(t.tags) WITH ORDINALITY AS u(tag, pos)
WHERE t.product_id IN (1, 7)
ORDER BY p.sku, u.pos;
```

```text
   sku   |       tag        | pos 
---------+------------------+-----
 AUD-001 | audio            |   1
 AUD-001 | wireless         |   2
 AUD-001 | noise cancelling |   3
 LAP-001 | laptop           |   1
 LAP-001 | ultralight       |   2
 LAP-001 | bestseller       |   3
(6 rows)
```

```sql
SELECT * FROM unnest(ARRAY['a', 'b', 'c'], ARRAY[10, 20]) AS z(letter, num);
```

```text
 letter |  num   
--------+--------
 a      |     10
 b      |     20
 c      | (null)
(3 rows)
```

Tag frequencies, a typical use:

```sql
SELECT tag, count(*) AS products
FROM product_tags, unnest(tags) AS tag
GROUP BY tag
HAVING count(*) > 1
ORDER BY products DESC, tag;
```

```text
    tag     | products 
------------+----------
 laptop     |        3
 wireless   |        3
 audio      |        2
 bestseller |        2
(4 rows)
```

Average rating per product: unnest, aggregate, keep products without ratings with a `LEFT JOIN`:

```sql
SELECT t.product_id, round(avg(r), 2) AS avg_rating, count(r) AS n_ratings
FROM product_tags t
LEFT JOIN LATERAL unnest(t.ratings) AS r ON true
GROUP BY t.product_id
ORDER BY t.product_id;
```

```text
 product_id | avg_rating | n_ratings 
------------+------------+-----------
          1 |       4.75 |         4
          2 |       4.67 |         3
          3 |       3.50 |         2
          4 |       4.20 |         5
          7 |       5.00 |         1
          8 |     (null) |         0
          9 |     (null) |         0
         13 |       4.67 |         3
(8 rows)
```

### `array_agg` and array functions

`array_agg` is the inverse of `unnest`. Give it an `ORDER BY`; `FILTER` removes NULLs or unwanted rows:

```sql
SELECT c.name,
       array_agg(o.order_id ORDER BY o.ordered_at)                          AS orders,
       array_agg(o.order_id ORDER BY o.ordered_at) FILTER (WHERE o.status = 'delivered') AS delivered
FROM customers c JOIN orders o USING (customer_id)
GROUP BY c.name
HAVING count(*) >= 3
ORDER BY c.name;
```

```text
     name     |   orders    | delivered 
--------------+-------------+-----------
 Alice Martin | {1,3,10,18} | {1,3,10}
 Bruno Rossi  | {2,7,15}    | {2,7}
(2 rows)
```

| Function | Example | Result |
|---|---|---|
| `array_append(a, x)` / `a \|\| x` | `ARRAY[1,2] \|\| 3` | `{1,2,3}` |
| `array_prepend(x, a)` / `x \|\| a` | `0 \|\| ARRAY[1,2]` | `{0,1,2}` |
| `array_cat(a, b)` / `a \|\| b` | `ARRAY[1] \|\| ARRAY[2,3]` | `{1,2,3}` |
| `array_remove(a, x)` | removes all occurrences | |
| `array_replace(a, x, y)` | replaces all occurrences | |
| `array_position(a, x)` / `array_positions` | first / all positions | |
| `array_to_string(a, sep [, null_str])` | `'a,b'` | |
| `string_to_array(s, sep)` | `'{a,b}'` | |
| `array_sort(a)`, `array_reverse(a)` | PostgreSQL 18+ | |
| `trim_array(a, n)` | removes the last n elements | |

```sql
SELECT array_remove(tags, 'bestseller')               AS removed,
       array_replace(tags, 'laptop', 'notebook')      AS replaced,
       array_position(tags, 'ultralight')             AS pos,
       array_to_string(tags, ' | ')                   AS joined,
       array_sort(tags)                               AS sorted,
       array_reverse(tags)                            AS reversed
FROM product_tags WHERE product_id = 1;
```

```text
       removed       |             replaced             | pos |              joined              |             sorted             |            reversed            
---------------------+----------------------------------+-----+----------------------------------+--------------------------------+--------------------------------
 {laptop,ultralight} | {notebook,ultralight,bestseller} |   2 | laptop | ultralight | bestseller | {bestseller,laptop,ultralight} | {bestseller,ultralight,laptop}
(1 row)
```

```sql
SELECT string_to_array('red,green,,blue', ',')        AS with_empty,
       string_to_array('red,green,,blue', ',', '')    AS empty_as_null,
       array_to_string(ARRAY['a', NULL, 'c'], ',', '?') AS nulls_shown;
```

```text
     with_empty      |     empty_as_null     | nulls_shown 
---------------------+-----------------------+-------------
 {red,green,"",blue} | {red,green,NULL,blue} | a,?,c
(1 row)
```

Deduplicating an array has no built-in function; the idiom is a subquery:

```sql
SELECT ARRAY(SELECT DISTINCT unnest(tags || '{laptop,new}') ORDER BY 1) AS merged_unique
FROM product_tags WHERE product_id = 1;
```

```text
           merged_unique            
------------------------------------
 {bestseller,laptop,new,ultralight}
(1 row)
```

### Updating arrays

```sql
BEGIN;
UPDATE product_tags SET tags = array_append(tags, 'sale')    WHERE product_id = 3;
UPDATE product_tags SET tags = array_remove(tags, 'clearance') WHERE product_id = 3;
UPDATE product_tags SET tags[1] = 'notebook'                  WHERE product_id = 3;
UPDATE product_tags SET ratings = ratings || 5                WHERE product_id = 8;   -- NULL || 5
SELECT * FROM product_tags WHERE product_id IN (3, 8) ORDER BY product_id;
ROLLBACK;
```

```text
BEGIN
UPDATE 1
UPDATE 1
UPDATE 1
UPDATE 1
 product_id |          tags           | ratings 
------------+-------------------------+---------
          3 | {notebook,student,sale} | {3,4}
          8 | {audio,wireless}        | {5}
(2 rows)

ROLLBACK
```

`NULL || 5` gives `{5}`: the concatenation operator treats a NULL array as empty (unlike most operators). But
`array_length(NULL, 1)` and `NULL = ANY(...)` stay NULL.

### Indexing arrays

A GIN index (default operator class `array_ops`) supports `@>`, `<@`, `&&` and `=`. It does **not** support
`x = ANY(col)`; rewrite those as `col @> ARRAY[x]`:

```sql
CREATE TABLE big_tags AS
SELECT g AS id, ARRAY['t' || (g % 100), 't' || (g % 7), 't' || (g % 13)] AS tags
FROM generate_series(1, 100000) AS g;
CREATE INDEX big_tags_gin ON big_tags USING gin (tags);
ANALYZE big_tags;
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_tags WHERE tags @> '{t42}';
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_tags WHERE 't42' = ANY (tags);
```

```text
SELECT 100000
CREATE INDEX
ANALYZE
                     QUERY PLAN                      
-----------------------------------------------------
 Aggregate
   ->  Bitmap Heap Scan on big_tags
         Recheck Cond: (tags @> '{t42}'::text[])
         ->  Bitmap Index Scan on big_tags_gin
               Index Cond: (tags @> '{t42}'::text[])
(5 rows)

                 QUERY PLAN                 
--------------------------------------------
 Aggregate
   ->  Seq Scan on big_tags
         Filter: ('t42'::text = ANY (tags))
(3 rows)
```

```sql
DROP TABLE big_tags;
```

## 14. Arrays in other dialects

ISO SQL has had an `ARRAY` type since SQL:1999 (and `MULTISET` since SQL:2003), but among the engines here only
PostgreSQL implements it. Elsewhere, the usual substitutes are a child table (always the relational answer), a JSON
array, or a delimited string (avoid: no typing, no indexing, no integrity).

| Need | PostgreSQL | MySQL 8.4 | MariaDB 11.4 | SQLite |
|---|---|---|---|---|
| store a list | `text[]` | `JSON` array | `JSON` (text) array | JSON text |
| membership | `x = ANY(a)`, `a @> ARRAY[x]` | `x MEMBER OF (j)`, `JSON_CONTAINS` | `JSON_CONTAINS` | `EXISTS (SELECT 1 FROM json_each(j) WHERE value = x)` |
| overlap | `a && b` | `JSON_OVERLAPS(a, b)` | `JSON_OVERLAPS` (10.9+) | `json_each` join |
| explode | `unnest` | `JSON_TABLE` | `JSON_TABLE` | `json_each` |
| aggregate | `array_agg` | `JSON_ARRAYAGG` | `JSON_ARRAYAGG` | `json_group_array` |
| index elements | GIN | multi-valued index | none (child table) | none (child table) |
| fixed set of flags | `text[]` or enum array | `SET('a','b',...)` | `SET` | |

MySQL 8.4 (JSON arrays as lists; `JSON_TABLE` to explode with ordinality):

```sql
CREATE TABLE product_tags (product_id INT PRIMARY KEY, tags JSON NOT NULL);
INSERT INTO product_tags VALUES (1, '["laptop","ultralight","bestseller"]'), (4, '["accessory","wireless","bestseller"]'),
                                (7, '["audio","wireless"]');
SELECT product_id FROM product_tags WHERE 'wireless' MEMBER OF (tags);
SELECT t.product_id, jt.pos, jt.tag
FROM product_tags t, JSON_TABLE(t.tags, '$[*]' COLUMNS (pos FOR ORDINALITY, tag VARCHAR(30) PATH '$')) AS jt
WHERE t.product_id = 1;
```

```text
+------------+
| product_id |
+------------+
|          4 |
|          7 |
+------------+
+------------+------+------------+
| product_id | pos  | tag        |
+------------+------+------------+
|          1 |    1 | laptop     |
|          1 |    2 | ultralight |
|          1 |    3 | bestseller |
+------------+------+------------+
```

MySQL's `SET` type stores up to 64 predefined flags as a bitmask; `FIND_IN_SET` searches it. It is compact but the
allowed values are part of the column definition, so adding one is an `ALTER TABLE`. Note in the output that the
values come back in definition order, not insertion order, and that for a `SET` column `FIND_IN_SET` returned the
member's position in the definition (3 for `bestseller`), not in the displayed string; treat it as zero/non-zero:

MySQL 8.4:

```sql
CREATE TABLE product_flags (product_id INT PRIMARY KEY, flags SET('new','sale','bestseller','clearance'));
INSERT INTO product_flags VALUES (1, 'bestseller,new'), (3, 'clearance'), (4, 'sale,bestseller');
SELECT product_id, flags, FIND_IN_SET('bestseller', flags) AS found, flags + 0 AS bitmask
FROM product_flags ORDER BY product_id;
```

```text
+------------+-----------------+-------+---------+
| product_id | flags           | found | bitmask |
+------------+-----------------+-------+---------+
|          1 | new,bestseller  |     3 |       5 |
|          3 | clearance       |     0 |       8 |
|          4 | sale,bestseller |     3 |       6 |
+------------+-----------------+-------+---------+
```

SQLite 3.55 (JSON text plus `json_each`):

```sql
CREATE TABLE product_tags (product_id INTEGER PRIMARY KEY, tags TEXT NOT NULL CHECK (json_valid(tags)));
INSERT INTO product_tags VALUES (1, '["laptop","ultralight","bestseller"]'), (4, '["accessory","wireless","bestseller"]'),
                                (7, '["audio","wireless"]');
SELECT t.product_id, j.key AS idx, j.value AS tag
FROM product_tags t, json_each(t.tags) AS j
WHERE EXISTS (SELECT 1 FROM json_each(t.tags) WHERE value = 'wireless')
ORDER BY t.product_id, j.key;
```

```text
╭────────────┬─────┬────────────╮
│ product_id │ idx │    tag     │
╞════════════╪═════╪════════════╡
│          4 │   0 │ accessory  │
│          4 │   1 │ wireless   │
│          4 │   2 │ bestseller │
│          7 │   0 │ audio      │
│          7 │   1 │ wireless   │
╰────────────┴─────┴────────────╯
```

```sql
-- SQL Server 2025 (not run): no array type; split strings or use JSON arrays
SELECT value, ordinal FROM STRING_SPLIT('laptop,ultralight,bestseller', ',', 1);
SELECT [key], value FROM OPENJSON('["laptop","ultralight"]');

-- Oracle Database 23ai (not run): VARRAY / nested table types, or JSON arrays
CREATE TYPE tag_list AS VARRAY(20) OF VARCHAR2(30);
```

## 15. Full-text search in PostgreSQL

`LIKE '%word%'` is not search: it cannot match "laptops" when you type "laptop", it does not rank, and it cannot use a
B-tree index. Full-text search (FTS) normalizes text into **lexemes** (stemmed, lowercased, stop words removed),
matches queries against them with boolean logic, ranks the results, and is indexable with GIN.

The two types:

- `tsvector`: a sorted list of distinct lexemes with positions (and optional weights `A`-`D`).
- `tsquery`: lexemes combined with `&` (and), `|` (or), `!` (not), `<->` (followed by), `<N>` (at distance N).

The articles table for this section:

```sql
-- file: articles.sql
CREATE TABLE articles (
    article_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title      text NOT NULL,
    body       text NOT NULL,
    lang       regconfig NOT NULL DEFAULT 'english'
);

INSERT INTO articles (title, body) VALUES
 ('Choosing a laptop for programming',
  'A good laptop for programmers needs plenty of RAM. We compared the UltraBook 14 and the ProBook 16: the ProBook has 32 GB of memory and a larger screen, while the UltraBook is lighter and cheaper.'),
 ('Wireless headphones buying guide',
  'Noise-cancelling headphones block ambient sound. Wireless models from Sonora offer long battery life; we tested them on trains and in open offices.'),
 ('How to brew better espresso',
  'Espresso needs finely ground coffee and about 9 bars of pressure. Our espresso machine of choice delivers 15 bars, which is more than enough. Clean the machine weekly.'),
 ('Caring for a cast iron pan',
  'Season the pan with oil, avoid soaking it, and dry it immediately. A well seasoned cast iron pan lasts for generations.'),
 ('Learning SQL: where to start',
  'Start with SELECT, then joins and aggregation. Database Internals is a great second book once you understand how queries are planned and executed.'),
 ('Keyboards for programmers',
  'Mechanical keyboards are popular with programmers. Switch type matters more than layout; the ISO layout is common in Europe.'),
 ('Laptops versus desktops',
  'Desktops give more performance per euro, but laptops win on portability. For students, a cheap laptop is usually the better choice.');
```

```text
CREATE TABLE
INSERT 0 7
```

### Parsing: `to_tsvector`, configurations, stemming

`to_tsvector(config, text)` parses with a text search configuration. The configuration decides the parser, the
dictionaries and the stop words, and so the result:

```sql
SELECT to_tsvector('english', 'The programmers were programming laptops') AS english,
       to_tsvector('simple',  'The programmers were programming laptops') AS simple;
```

```text
               english               |                            simple                            
-------------------------------------+--------------------------------------------------------------
 'laptop':5 'program':4 'programm':2 | 'laptops':5 'programmers':2 'programming':4 'the':1 'were':3
(1 row)
```

`english` stemmed "programmers"/"programming" to `programm`, "laptops" to `laptop`, and dropped the stop words "the"
and "were"; `simple` only lowercases. The numbers are positions. Always pass the configuration explicitly: the
one-argument form uses the `default_text_search_config` setting, which can differ between servers, and is not
immutable (so it cannot be used in a generated column or an index expression).

```sql
SELECT cfgname FROM pg_ts_config WHERE cfgname IN ('english','italian','german','simple','french') ORDER BY 1;
```

```text
 cfgname 
---------
 english
 french
 german
 italian
 simple
(5 rows)
```

`ts_debug` shows each token, which dictionary handled it and what came out, invaluable when a match fails. Note how
the default parser split `ProBook-16` into the word `ProBook` and the signed integer `-16`, and how the stop words
produced an empty lexeme list:

```sql
SELECT alias, token, dictionaries, lexemes
FROM ts_debug('english', 'The ProBook-16 has 32 GB')
WHERE alias <> 'blank';
```

```text
   alias   |  token  |  dictionaries  |  lexemes  
-----------+---------+----------------+-----------
 asciiword | The     | {english_stem} | {}
 asciiword | ProBook | {english_stem} | {probook}
 int       | -16     | {simple}       | {-16}
 asciiword | has     | {english_stem} | {}
 uint      | 32      | {simple}       | {32}
 asciiword | GB      | {english_stem} | {gb}
(6 rows)
```

### Building queries

| Function | Input style | Example input | Result |
|---|---|---|---|
| `to_tsquery` | tsquery syntax; errors on bad syntax | `'laptop & !cheap'` | `'laptop' & !'cheap'` |
| `plainto_tsquery` | plain text, all words ANDed | `'cheap laptops'` | `'cheap' & 'laptop'` |
| `phraseto_tsquery` | plain text as a phrase | `'cast iron pan'` | `'cast' <-> 'iron' <-> 'pan'` |
| `websearch_to_tsquery` | web-search syntax; never errors | `'"cast iron" -oil or espresso'` | see below |

`websearch_to_tsquery` is the right choice for user input: quotes for phrases, `-` for NOT, `or` for OR, and
it never raises a syntax error on odd input.

```sql
SELECT to_tsquery('english', 'laptops & !cheap')                     AS to_tsq,
       plainto_tsquery('english', 'cheap laptops')                  AS plain,
       phraseto_tsquery('english', 'cast iron pan')                 AS phrase,
       websearch_to_tsquery('english', '"cast iron" -oil or espresso') AS websearch;
```

```text
       to_tsq        |       plain        |           phrase            |                websearch                
---------------------+--------------------+-----------------------------+-----------------------------------------
 'laptop' & !'cheap' | 'cheap' & 'laptop' | 'cast' <-> 'iron' <-> 'pan' | 'cast' <-> 'iron' & !'oil' | 'espresso'
(1 row)
```

```sql
SELECT to_tsquery('english', 'cheap laptops');
```

```text
ERROR:  syntax error in tsquery: "cheap laptops"
```

```sql
SELECT websearch_to_tsquery('english', 'cheap laptops (( & ! ') AS never_fails;
```

```text
    never_fails     
--------------------
 'cheap' & 'laptop'
(1 row)
```

### Matching with `@@`

```sql
SELECT article_id, title
FROM articles
WHERE to_tsvector('english', title || ' ' || body) @@ websearch_to_tsquery('english', 'laptop programmer')
ORDER BY article_id;
```

```text
 article_id |               title               
------------+-----------------------------------
          1 | Choosing a laptop for programming
(1 row)
```

Stemming found "laptop" in "laptops" and "programmer" in "programmers". Prefix matching uses `:*` in `to_tsquery`:

```sql
SELECT article_id, title
FROM articles
WHERE to_tsvector('english', title || ' ' || body) @@ to_tsquery('english', 'keyb:* | espress:*')
ORDER BY article_id;
```

```text
 article_id |            title            
------------+-----------------------------
          3 | How to brew better espresso
          6 | Keyboards for programmers
(2 rows)
```

Phrase and proximity: `<->` means "immediately followed by", `<N>` means exactly N positions apart:

```sql
SELECT article_id, title,
       to_tsvector('english', body) @@ to_tsquery('english', 'cast <-> iron')   AS adjacent,
       to_tsvector('english', body) @@ to_tsquery('english', 'season <2> pan') AS two_apart
FROM articles WHERE article_id IN (3, 4) ORDER BY article_id;
```

```text
 article_id |            title            | adjacent | two_apart 
------------+-----------------------------+----------+-----------
          3 | How to brew better espresso | f        | f
          4 | Caring for a cast iron pan  | t        | t
(2 rows)
```

("Season the pan": "the" is a stop word but still occupies a position, so "pan" is two positions after "season".)

### Weights and ranking

`setweight` labels lexemes with a weight `A` (highest) to `D` (lowest, the default). Combine title and body with
different weights so a match in the title counts more. `ts_rank` scores by frequency of matching lexemes;
`ts_rank_cd` (cover density) also rewards matching terms that occur close together. Default weights are
`{0.1, 0.2, 0.4, 1.0}` for `{D, C, B, A}`.

```sql
SELECT setweight(to_tsvector('english', 'Laptops versus desktops'), 'A') ||
       setweight(to_tsvector('english', 'laptops win on portability'), 'D') AS weighted;
```

```text
                          weighted                          
------------------------------------------------------------
 'desktop':3A 'laptop':1A,4 'portabl':7 'versus':2A 'win':5
(1 row)
```

```sql
WITH q AS (SELECT websearch_to_tsquery('english', 'laptop or programmer') AS query)
SELECT a.article_id, a.title,
       round(ts_rank(v.doc, q.query)::numeric, 4)    AS rank,
       round(ts_rank_cd(v.doc, q.query)::numeric, 4) AS rank_cd
FROM articles a
CROSS JOIN q
CROSS JOIN LATERAL (SELECT setweight(to_tsvector('english', a.title), 'A') ||
                           setweight(to_tsvector('english', a.body),  'D') AS doc) AS v
WHERE v.doc @@ q.query
ORDER BY rank DESC, a.article_id;
```

```text
 article_id |               title               |  rank  | rank_cd 
------------+-----------------------------------+--------+---------
          1 | Choosing a laptop for programming | 0.3420 |  1.2000
          7 | Laptops versus desktops           | 0.3149 |  1.2000
          6 | Keyboards for programmers         | 0.3116 |  1.1000
(3 rows)
```

Article 1 matches both terms; articles 7 and 6 each match one term, in the title (weight A). Article 1's title
match is only "laptop": its "programming" stems to `program`, while "programmers" stems to `programm` (see the first
`to_tsvector` example), so only the body's "programmers" (weight D) counts. Stemmers are heuristic; check surprising
results with `ts_debug`. Ranking functions accept a normalization bitmask (for example `32` maps the rank into 0..1, `1` divides by
the document length) to stop long documents from winning just by being long:

```sql
SELECT article_id,
       round(ts_rank(to_tsvector('english', body), q)::numeric, 4)     AS raw,
       round(ts_rank(to_tsvector('english', body), q, 1)::numeric, 4)  AS by_length,
       round(ts_rank(to_tsvector('english', body), q, 32)::numeric, 4) AS scaled
FROM articles, websearch_to_tsquery('english', 'laptop or machine or pan') AS q
WHERE to_tsvector('english', body) @@ q
ORDER BY raw DESC;
```

```text
 article_id |  raw   | by_length | scaled 
------------+--------+-----------+--------
          3 | 0.0253 |    0.0060 | 0.0247
          4 | 0.0253 |    0.0065 | 0.0247
          7 | 0.0253 |    0.0065 | 0.0247
          1 | 0.0203 |    0.0046 | 0.0199
(4 rows)
```

Flag `1` divides the rank by 1 + the logarithm of the document length, so the longest body (article 1) is pushed
further down; flag `32` computes rank/(rank+1). Ranking must compute a score for every matching row, which the index cannot do; on large result sets limit the
candidate set first (by the `@@` filter, which the index handles) and accept that ranking is the expensive step.

### Highlighting with `ts_headline`

`ts_headline` returns an excerpt with matches marked. It works on the original text (not the tsvector), so it is
slow; apply it only to the rows you display, after `LIMIT`:

```sql
SELECT title,
       ts_headline('english', body, websearch_to_tsquery('english', 'espresso bars'),
                   'StartSel=<b>, StopSel=</b>, MaxWords=12, MinWords=5') AS snippet
FROM articles
WHERE article_id = 3;
```

```text
            title            |                              snippet                               
-----------------------------+--------------------------------------------------------------------
 How to brew better espresso | <b>Espresso</b> needs finely ground coffee and about 9 <b>bars</b>
(1 row)
```

```sql
SELECT ts_headline('english', body, websearch_to_tsquery('english', 'laptop'),
                   'StartSel=[, StopSel=], MaxFragments=2, FragmentDelimiter=" ... ", MaxWords=8, MinWords=3') AS fragments
FROM articles WHERE article_id = 7;
```

```text
                                              fragments                                               
------------------------------------------------------------------------------------------------------
 euro, but [laptops] win on portability. For students ... cheap [laptop] is usually the better choice
(1 row)
```

### A stored tsvector column and a GIN index

Computing `to_tsvector` at query time on every row is slow. Store it in a generated column (it stays in sync
automatically) and index it with GIN:

```sql
ALTER TABLE articles
  ADD COLUMN search tsvector GENERATED ALWAYS AS (
      setweight(to_tsvector('english', coalesce(title, '')), 'A') ||
      setweight(to_tsvector('english', coalesce(body,  '')), 'D')
  ) STORED;
CREATE INDEX articles_search_gin ON articles USING gin (search);

SELECT article_id, title, round(ts_rank(search, q)::numeric, 3) AS rank
FROM articles, websearch_to_tsquery('english', 'programmers or espresso') AS q
WHERE search @@ q
ORDER BY rank DESC;
```

```text
ALTER TABLE
CREATE INDEX
 article_id |               title               | rank  
------------+-----------------------------------+-------
          3 | How to brew better espresso       | 0.315
          6 | Keyboards for programmers         | 0.312
          1 | Choosing a laptop for programming | 0.030
(3 rows)
```

Article 1 ranks last for the same stemming reason as before: only its body (weight D) matches "programmers".
The generated expression uses the two-argument `to_tsvector` (immutable) and `coalesce` (a NULL title would make the
whole concatenation NULL). With a per-row language column, you can use `to_tsvector(lang, ...)`, but queries must
then build the tsquery with the same configuration. Alternatives to a stored column: an expression index
`USING gin (to_tsvector('english', title || ' ' || body))`, which saves space but forces every query to repeat the exact
expression; or a trigger (the pre-PostgreSQL-12 approach).

Confirming index usage needs more rows (on seven rows a sequential scan is cheaper); with `enable_seqscan` off to
force the demonstration:

```sql
SET enable_seqscan = off;
EXPLAIN (COSTS OFF) SELECT article_id FROM articles WHERE search @@ websearch_to_tsquery('english', 'espresso');
```

```text
SET
                       QUERY PLAN                        
---------------------------------------------------------
 Bitmap Heap Scan on articles
   Recheck Cond: (search @@ '''espresso'''::tsquery)
   ->  Bitmap Index Scan on articles_search_gin
         Index Cond: (search @@ '''espresso'''::tsquery)
(4 rows)
```

GIN also offers `gin_trgm_ops` (next section) and RUM (an external extension) stores positions in the index to rank
without visiting the heap. For document-search workloads beyond this (faceting, typo tolerance, relevance tuning),
a dedicated engine (Elasticsearch/OpenSearch, Meilisearch) is often the better tool.

### Statistics: `ts_stat`

`ts_stat` returns lexeme frequencies over a tsvector query, useful for building a stop-word list or a tag cloud:

```sql
SELECT word, ndoc, nentry
FROM ts_stat('SELECT search FROM articles')
ORDER BY nentry DESC, word
LIMIT 6;
```

```text
   word   | ndoc | nentry 
----------+------+--------
 laptop   |    2 |      5
 espresso |    1 |      3
 pan      |    1 |      3
 programm |    2 |      3
 bar      |    1 |      2
 better   |    2 |      2
(6 rows)
```

### Dictionaries and `unaccent`

A configuration maps token types to a chain of dictionaries (simple, snowball stemmers, synonym, thesaurus, ispell).
The most common customization is accent-insensitive search with the `unaccent` extension. Create a configuration
that runs `unaccent` before the stemmer:

```sql
CREATE EXTENSION IF NOT EXISTS unaccent;
CREATE TEXT SEARCH CONFIGURATION shop_en (COPY = english);
ALTER TEXT SEARCH CONFIGURATION shop_en
  ALTER MAPPING FOR hword, hword_part, word WITH unaccent, english_stem;

SELECT to_tsvector('english', 'Caffè crème brûlée') AS english,
       to_tsvector('shop_en', 'Caffè crème brûlée') AS shop_en,
       to_tsvector('shop_en', 'Caffè crème brûlée') @@ to_tsquery('shop_en', 'caffe & creme') AS matches;
```

```text
CREATE EXTENSION
CREATE TEXT SEARCH CONFIGURATION
ALTER TEXT SEARCH CONFIGURATION
            english             |           shop_en            | matches 
--------------------------------+------------------------------+---------
 'brûlée':3 'caffè':1 'crème':2 | 'brule':3 'caff':1 'creme':2 | t
(1 row)
```

`unaccent()` is also callable as a function (`unaccent('Müller')` gives `Muller`), but it is only `STABLE`, so to use
it in an index expression you need an immutable wrapper function that schema-qualifies the dictionary.

## 16. Fuzzy search with pg_trgm

Full-text search matches *words*. It does not help with typos ("expresso"), partial strings inside words
("book" in "UltraBook"), or names and codes that are not language. The `pg_trgm` extension handles those by
comparing **trigrams**: every sequence of three consecutive characters in a string (after lowercasing, with words
padded by spaces).

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
SELECT show_trgm('Pan') AS trigrams_of_pan;
```

```text
CREATE EXTENSION
     trigrams_of_pan     
-------------------------
 {"  p"," pa","an ",pan}
(1 row)
```

| Function / operator | Meaning |
|---|---|
| `similarity(a, b)` | 0..1, shared trigrams / total distinct trigrams |
| `a % b` | `similarity(a, b) > pg_trgm.similarity_threshold` (default 0.3) |
| `a <-> b` | distance = 1 - similarity (for `ORDER BY ... LIMIT`, KNN) |
| `word_similarity(a, b)` | best match of `a` against any part of `b` |
| `a <% b` | `word_similarity(a, b) > pg_trgm.word_similarity_threshold` (default 0.6) |
| `strict_word_similarity`, `<<%` | like word_similarity but matches whole words |

```sql
SELECT name,
       round(similarity(name, 'expresso machne')::numeric, 3)      AS sim,
       round(word_similarity('expresso', name)::numeric, 3)        AS word_sim
FROM products
ORDER BY sim DESC
LIMIT 4;
```

```text
        name         |  sim  | word_sim 
---------------------+-------+----------
 Espresso Machine    | 0.500 |    0.556
 Wireless Mouse      | 0.069 |    0.111
 Mechanical Keyboard | 0.029 |    0.000
 StudentBook 13      | 0.000 |    0.000
(4 rows)
```

"Did you mean" over customer names with a typo; `%` filters by the threshold, `<->` orders by distance:

```sql
SELECT name, round(similarity(name, 'Chiarra Bianki')::numeric, 3) AS sim
FROM customers
WHERE name % 'Chiarra Bianki'
ORDER BY name <-> 'Chiarra Bianki';
```

```text
      name      |  sim  
----------------+-------
 Chiara Bianchi | 0.526
(1 row)
```

`word_similarity` is better for searching a short term inside longer text, because a long string dilutes plain
similarity:

```sql
SELECT name,
       round(similarity('headphone', name)::numeric, 3)      AS sim,
       round(word_similarity('headphone', name)::numeric, 3) AS word_sim
FROM products
WHERE 'headphone' <% name;
```

```text
            name             |  sim  | word_sim 
-----------------------------+-------+----------
 Noise-Cancelling Headphones | 0.310 |    0.900
(1 row)
```

### Trigram indexes: also for LIKE and regular expressions

A GIN or GiST index with the `gin_trgm_ops` / `gist_trgm_ops` operator class accelerates `%`, `<%`, and, notably,
`LIKE`, `ILIKE` and `~` / `~*` with **leading wildcards**, which a B-tree cannot do. GiST additionally supports
`ORDER BY col <-> 'x' LIMIT n` (nearest-neighbour). The pattern needs at least one 3-character run of literal
characters to be useful.

```sql
CREATE TABLE big_names AS
SELECT g AS id, 'Product ' || md5(g::text) AS name FROM generate_series(1, 100000) AS g;
CREATE INDEX big_names_trgm ON big_names USING gin (name gin_trgm_ops);
ANALYZE big_names;
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_names WHERE name ILIKE '%c4ca42%';
EXPLAIN (COSTS OFF) SELECT count(*) FROM big_names WHERE name ~ 'c4ca4[0-9]';
```

```text
SELECT 100000
CREATE INDEX
ANALYZE
                      QUERY PLAN                       
-------------------------------------------------------
 Aggregate
   ->  Bitmap Heap Scan on big_names
         Recheck Cond: (name ~~* '%c4ca42%'::text)
         ->  Bitmap Index Scan on big_names_trgm
               Index Cond: (name ~~* '%c4ca42%'::text)
(5 rows)

                      QUERY PLAN                       
-------------------------------------------------------
 Aggregate
   ->  Bitmap Heap Scan on big_names
         Recheck Cond: (name ~ 'c4ca4[0-9]'::text)
         ->  Bitmap Index Scan on big_names_trgm
               Index Cond: (name ~ 'c4ca4[0-9]'::text)
(5 rows)
```

```sql
CREATE INDEX big_names_trgm_gist ON big_names USING gist (name gist_trgm_ops);
EXPLAIN (COSTS OFF) SELECT id, name FROM big_names ORDER BY name <-> 'Product c4ca4238' LIMIT 3;
SELECT id, name FROM big_names ORDER BY name <-> 'Product c4ca4238' LIMIT 3;
```

```text
CREATE INDEX
                       QUERY PLAN                        
---------------------------------------------------------
 Limit
   ->  Index Scan using big_names_trgm_gist on big_names
         Order By: (name <-> 'Product c4ca4238'::text)
(3 rows)

  id   |                   name                   
-------+------------------------------------------
     1 | Product c4ca4238a0b923820dcc509a6f75849b
  4721 | Product c47e93742387750baba2e238558fa12d
 65639 | Product 84a34c9c4a2f1bb0d4967a42fc4ca486
(3 rows)
```

```sql
DROP TABLE big_names;
```

Combining approaches: use full-text search for content (words, stemming, ranking) and trigrams for names, SKUs,
addresses and typo tolerance. `fuzzystrmatch` adds `levenshtein`, `soundex`, `metaphone` and `daitch_mokotoff` for
phonetic matching, but those functions are not indexable on their own; use them to re-rank candidates found with a
trigram index.

```sql
CREATE EXTENSION IF NOT EXISTS fuzzystrmatch;
SELECT name, levenshtein(lower(name), 'grace li') AS edits, soundex(name) = soundex('Grase Lee') AS sounds_alike
FROM customers ORDER BY edits LIMIT 3;
```

```text
CREATE EXTENSION
     name     | edits | sounds_alike 
--------------+-------+--------------
 Grace Lee    |     2 | t
 Alice Martin |     8 | f
 Bruno Rossi  |     8 | f
(3 rows)
```

## 17. Full-text search in MySQL, MariaDB and SQLite

### MySQL 8.4 and MariaDB 11.4: FULLTEXT indexes

InnoDB supports `FULLTEXT` indexes on `CHAR`, `VARCHAR` and `TEXT` columns, queried with
`MATCH (cols) AGAINST (expr [mode])`. The column list in `MATCH` must exactly match the column list of one
FULLTEXT index. There is no stemming; words shorter than `innodb_ft_min_token_size` (default 3) and words in the
stop-word list are not indexed.

MySQL 8.4:

```sql
CREATE TABLE articles (
  article_id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(200) NOT NULL,
  body  TEXT NOT NULL,
  FULLTEXT INDEX ft_articles (title, body)
);
INSERT INTO articles (title, body) VALUES
 ('Choosing a laptop for programming', 'A good laptop for programmers needs plenty of RAM. We compared the UltraBook 14 and the ProBook 16: the ProBook has 32 GB of memory and a larger screen, while the UltraBook is lighter and cheaper.'),
 ('Wireless headphones buying guide', 'Noise-cancelling headphones block ambient sound. Wireless models from Sonora offer long battery life; we tested them on trains and in open offices.'),
 ('How to brew better espresso', 'Espresso needs finely ground coffee and about 9 bars of pressure. Our espresso machine of choice delivers 15 bars, which is more than enough. Clean the machine weekly.'),
 ('Caring for a cast iron pan', 'Season the pan with oil, avoid soaking it, and dry it immediately. A well seasoned cast iron pan lasts for generations.'),
 ('Learning SQL: where to start', 'Start with SELECT, then joins and aggregation. Database Internals is a great second book once you understand how queries are planned and executed.'),
 ('Keyboards for programmers', 'Mechanical keyboards are popular with programmers. Switch type matters more than layout; the ISO layout is common in Europe.'),
 ('Laptops versus desktops', 'Desktops give more performance per euro, but laptops win on portability. For students, a cheap laptop is usually the better choice.');
```

Natural language mode (the default) returns rows ordered by relevance when `MATCH` is in `WHERE`; the same `MATCH`
in the select list returns the score:

MySQL 8.4:

```sql
SELECT article_id, title, ROUND(MATCH (title, body) AGAINST ('laptop programmers'), 4) AS score
FROM articles
WHERE MATCH (title, body) AGAINST ('laptop programmers');
```

```text
+------------+-----------------------------------+-------+
| article_id | title                             | score |
+------------+-----------------------------------+-------+
|          1 | Choosing a laptop for programming | 0.888 |
|          6 | Keyboards for programmers         | 0.592 |
|          7 | Laptops versus desktops           | 0.296 |
+------------+-----------------------------------+-------+
```

No stemming: "laptop" did not match "Laptops" in article 7 as a word (it matched only because article 7 also contains
"laptop"); "programmers" did not match "programming". Boolean mode adds operators: `+` required, `-` excluded, `*`
prefix wildcard, `"..."` phrase, `>`/`<` to raise or lower a word's contribution, `()` grouping:

MySQL 8.4:

```sql
SELECT article_id, title FROM articles
WHERE MATCH (title, body) AGAINST ('+laptop* -cheap' IN BOOLEAN MODE);
SELECT article_id, title FROM articles
WHERE MATCH (title, body) AGAINST ('"cast iron"' IN BOOLEAN MODE);
SELECT article_id, title FROM articles
WHERE MATCH (title, body) AGAINST ('+programmers -mechanical' IN BOOLEAN MODE);
```

```text
+------------+-----------------------------------+
| article_id | title                             |
+------------+-----------------------------------+
|          1 | Choosing a laptop for programming |
+------------+-----------------------------------+
+------------+----------------------------+
| article_id | title                      |
+------------+----------------------------+
|          4 | Caring for a cast iron pan |
+------------+----------------------------+
+------------+-----------------------------------+
| article_id | title                             |
+------------+-----------------------------------+
|          1 | Choosing a laptop for programming |
+------------+-----------------------------------+
```

`WITH QUERY EXPANSION` runs the search twice, adding words from the top results to the second search ("blind
relevance feedback"). It helps short queries but often returns surprising rows. The stop-word list and minimum
token length are server settings (changing them requires rebuilding the index); `SELECT * FROM
INFORMATION_SCHEMA.INNODB_FT_DEFAULT_STOPWORD` lists the defaults.

MariaDB 11.4 uses the same syntax for InnoDB FULLTEXT indexes:

```sql
CREATE TABLE articles (
  article_id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(200) NOT NULL,
  body  TEXT NOT NULL,
  FULLTEXT INDEX ft_articles (title, body)
);
INSERT INTO articles (title, body) VALUES
 ('How to brew better espresso', 'Espresso needs finely ground coffee and about 9 bars of pressure. Our espresso machine of choice delivers 15 bars.'),
 ('Caring for a cast iron pan', 'Season the pan with oil, avoid soaking it, and dry it immediately. A well seasoned cast iron pan lasts for generations.'),
 ('Keyboards for programmers', 'Mechanical keyboards are popular with programmers.');
SELECT title, ROUND(MATCH (title, body) AGAINST ('espresso pan'), 4) AS score
FROM articles WHERE MATCH (title, body) AGAINST ('espresso pan');
```

```text
+-----------------------------+--------+
| title                       | score  |
+-----------------------------+--------+
| How to brew better espresso | 0.6829 |
| Caring for a cast iron pan  | 0.6829 |
+-----------------------------+--------+
```

Neither MySQL nor MariaDB has highlighting or snippet functions; that is left to the application. For CJK text,
MySQL ships an `ngram` parser (`WITH PARSER ngram`) and MariaDB offers Mroonga.

### SQLite: FTS5

SQLite's FTS5 extension (compiled into the standard `sqlite3` builds) provides full-text search through a virtual
table. The `porter` tokenizer adds English stemming on top of `unicode61` (which lowercases and removes diacritics):

SQLite 3.55:

```sql
CREATE VIRTUAL TABLE articles_fts USING fts5(title, body, tokenize = 'porter unicode61');
INSERT INTO articles_fts (title, body) VALUES
 ('Choosing a laptop for programming', 'A good laptop for programmers needs plenty of RAM. We compared the UltraBook 14 and the ProBook 16: the ProBook has 32 GB of memory and a larger screen, while the UltraBook is lighter and cheaper.'),
 ('Wireless headphones buying guide', 'Noise-cancelling headphones block ambient sound. Wireless models from Sonora offer long battery life; we tested them on trains and in open offices.'),
 ('How to brew better espresso', 'Espresso needs finely ground coffee and about 9 bars of pressure. Our espresso machine of choice delivers 15 bars, which is more than enough. Clean the machine weekly.'),
 ('Caring for a cast iron pan', 'Season the pan with oil, avoid soaking it, and dry it immediately. A well seasoned cast iron pan lasts for generations.'),
 ('Learning SQL: where to start', 'Start with SELECT, then joins and aggregation. Database Internals is a great second book once you understand how queries are planned and executed.'),
 ('Keyboards for programmers', 'Mechanical keyboards are popular with programmers. Switch type matters more than layout; the ISO layout is common in Europe.'),
 ('Laptops versus desktops', 'Desktops give more performance per euro, but laptops win on portability. For students, a cheap laptop is usually the better choice.');
```

`MATCH` takes an FTS5 query: implicit AND between terms, `OR`, `NOT`, `"phrases"`, `prefix*`, `NEAR(a b, n)`, and
`column:` filters. `bm25()` returns a relevance score where **lower is better** (it is negated), so sort ascending; the
built-in `rank` column is `bm25()` with default weights. Per-column weights are passed as arguments:

SQLite 3.55:

```sql
SELECT rowid, title, round(bm25(articles_fts), 3) AS bm25,
       round(bm25(articles_fts, 10.0, 1.0), 3) AS title_weighted
FROM articles_fts
WHERE articles_fts MATCH 'laptop OR programmer'
ORDER BY title_weighted;
```

```text
╭───────┬───────────────────────────────────┬────────┬────────────────╮
│ rowid │               title               │  bm25  │ title_weighted │
╞═══════╪═══════════════════════════════════╪════════╪════════════════╡
│     1 │ Choosing a laptop for programming │ -1.642 │          -2.19 │
│     7 │ Laptops versus desktops           │ -1.285 │         -1.595 │
│     6 │ Keyboards for programmers         │ -1.162 │         -1.592 │
╰───────┴───────────────────────────────────┴────────┴────────────────╯
```

SQLite 3.55:

```sql
SELECT rowid, title FROM articles_fts WHERE articles_fts MATCH 'laptop NOT cheap';
SELECT rowid, title FROM articles_fts WHERE articles_fts MATCH '"cast iron" OR espresso';
SELECT rowid, title FROM articles_fts WHERE articles_fts MATCH 'title:keyboard*';
SELECT rowid, title FROM articles_fts WHERE articles_fts MATCH 'NEAR(espresso machine, 3)';
```

```text
╭───────┬───────────────────────────────────╮
│ rowid │               title               │
╞═══════╪═══════════════════════════════════╡
│     1 │ Choosing a laptop for programming │
╰───────┴───────────────────────────────────╯
╭───────┬─────────────────────────────╮
│ rowid │            title            │
╞═══════╪═════════════════════════════╡
│     3 │ How to brew better espresso │
│     4 │ Caring for a cast iron pan  │
╰───────┴─────────────────────────────╯
╭───────┬───────────────────────────╮
│ rowid │           title           │
╞═══════╪═══════════════════════════╡
│     6 │ Keyboards for programmers │
╰───────┴───────────────────────────╯
╭───────┬─────────────────────────────╮
│ rowid │            title            │
╞═══════╪═════════════════════════════╡
│     3 │ How to brew better espresso │
╰───────┴─────────────────────────────╯
```

`highlight(table, column_index, open, close)` marks matches in a whole column; `snippet(table, column_index, open,
close, ellipsis, max_tokens)` returns an excerpt:

SQLite 3.55:

```sql
SELECT highlight(articles_fts, 0, '[', ']') AS title,
       snippet(articles_fts, 1, '[', ']', '...', 8) AS excerpt
FROM articles_fts
WHERE articles_fts MATCH 'laptops'
ORDER BY rank;
```

```text
╭─────────────────────────────────────┬───────────────────────────────────────────────────────────╮
│                title                │                          excerpt                          │
╞═════════════════════════════════════╪═══════════════════════════════════════════════════════════╡
│ [Laptops] versus desktops           │ Desktops give more performance per euro, but [laptops]... │
│ Choosing a [laptop] for programming │ A good [laptop] for programmers needs plenty of...        │
╰─────────────────────────────────────┴───────────────────────────────────────────────────────────╯
```

With `content='articles'` (an external content table) FTS5 stores only the index and reads column values from your
own table, which avoids storing the text twice; you then keep the index in sync with triggers. The `trigram`
tokenizer (`tokenize='trigram'`) makes FTS5 usable for substring and `LIKE`/`GLOB` searches, similar to `pg_trgm`.

| Feature | PostgreSQL | MySQL / MariaDB | SQLite FTS5 |
|---|---|---|---|
| Index | GIN on `tsvector` | `FULLTEXT` | FTS5 virtual table |
| Stemming | yes (per configuration) | no | `porter` tokenizer (English) |
| Boolean syntax | tsquery / `websearch_to_tsquery` | `IN BOOLEAN MODE` | FTS5 query language |
| Phrase / proximity | `<->`, `<N>` | `"..."` | `"..."`, `NEAR()` |
| Ranking | `ts_rank`, `ts_rank_cd` | `MATCH` score | `bm25()`, `rank` |
| Highlighting | `ts_headline` | none | `highlight()`, `snippet()` |
| Fuzzy / substring | `pg_trgm` | `ngram` parser | `trigram` tokenizer |

```sql
-- SQL Server 2025 (not run): full-text catalogs and indexes, CONTAINS / FREETEXT, CONTAINSTABLE for ranking
SELECT title FROM articles WHERE CONTAINS((title, body), '"cast iron" OR espresso');
-- Oracle Database 23ai (not run): Oracle Text, CREATE INDEX ... INDEXTYPE IS CTXSYS.CONTEXT; WHERE CONTAINS(body, 'laptop') > 0
```

## 18. Range and multirange types

A range value is an interval of some ordered type, with inclusive (`[`, `]`) or exclusive (`(`, `)`) bounds, or
unbounded (missing bound). Built-in range types: `int4range`, `int8range`, `numrange`, `tsrange`, `tstzrange`,
`daterange`; each has a multirange counterpart (`int4multirange`, ..., `datemultirange`, PostgreSQL 14+). Ranges turn
"start and end column" logic, with its classic off-by-one and overlap bugs, into single values with operators and
indexable constraints.

```sql
SELECT '[2026-01-01, 2026-01-31]'::daterange           AS closed_input,
       daterange('2026-01-01', '2026-02-01')            AS default_bounds,
       '[10, 20)'::numrange @> 20::numeric              AS contains_20,
       '(,100]'::int4range                              AS unbounded_lower,
       'empty'::int4range                               AS empty;
```

```text
      closed_input       |     default_bounds      | contains_20 | unbounded_lower | empty 
-------------------------+-------------------------+-------------+-----------------+-------
 [2026-01-01,2026-02-01) | [2026-01-01,2026-02-01) | f           | (,101)          | empty
(1 row)
```

Discrete ranges (`int4range`, `int8range`, `daterange`) are canonicalized to the `[)` form, so
`[2026-01-01,2026-01-31]` becomes `[2026-01-01,2026-02-01)`. Half-open `[)` ranges are the right default for time:
adjacent periods share a boundary value without overlapping.

| Operator | Meaning | Example |
|---|---|---|
| `@>` | contains range or element | `during @> now()` |
| `<@` | is contained by | |
| `&&` | overlaps | `a && b` |
| `<<`, `>>` | strictly left of / right of | |
| `-\|-` | adjacent | `'[1,5)' -\|- '[5,9)'` |
| `+`, `*`, `-` | union, intersection, difference | |
| `lower()`, `upper()`, `isempty()`, `lower_inc()`, `upper_inf()` | accessors | |
| `range_merge(a, b)` | smallest range containing both | |
| `range_agg(r)` | aggregate: union as a multirange | |

### Bookings with an exclusion constraint

The textbook use: no two bookings of the same room may overlap. A `UNIQUE` constraint cannot express "no overlap";
an **exclusion constraint** can: "no two rows where `room` is equal AND `during` overlaps". It needs a GiST index;
the `btree_gist` extension provides GiST support for the scalar `=` on `room`.

```sql
-- file: bookings.sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE rooms (room_id int PRIMARY KEY, name text NOT NULL);
INSERT INTO rooms VALUES (1, 'Showroom'), (2, 'Meeting room');

CREATE TABLE bookings (
    booking_id  integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    room_id     int       NOT NULL REFERENCES rooms,
    booked_by   text      NOT NULL,
    during      tstzrange NOT NULL CHECK (NOT isempty(during)),
    EXCLUDE USING gist (room_id WITH =, during WITH &&)
);

INSERT INTO bookings (room_id, booked_by, during) VALUES
 (1, 'Laura Ferri',  '[2026-12-14 09:00+00, 2026-12-14 10:30+00)'),
 (1, 'Anna Marino',  '[2026-12-14 10:30+00, 2026-12-14 12:00+00)'),   -- adjacent: allowed
 (2, 'Marco Greco',  '[2026-12-14 09:00+00, 2026-12-14 11:00+00)'),   -- other room: allowed
 (1, 'Elena Bruno',  '[2026-12-14 14:00+00, 2026-12-14 15:00+00)');
```

```text
CREATE EXTENSION
CREATE TABLE
INSERT 0 2
CREATE TABLE
INSERT 0 4
```

```sql
INSERT INTO bookings (room_id, booked_by, during)
VALUES (1, 'Matteo Galli', '[2026-12-14 11:30+00, 2026-12-14 13:00+00)');
```

```text
ERROR:  conflicting key value violates exclusion constraint "bookings_room_id_during_excl"
DETAIL:  Key (room_id, during)=(1, ["2026-12-14 11:30:00+00","2026-12-14 13:00:00+00")) conflicts with existing key (room_id, during)=(1, ["2026-12-14 10:30:00+00","2026-12-14 12:00:00+00")).
```

The constraint is enforced atomically, also under concurrency (two sessions inserting overlapping bookings at the same
time: the second waits and then fails), which application-side "check then insert" logic cannot guarantee without
locking. The error is SQLSTATE `23P01` (`exclusion_violation`).

Querying: who has room 1 at 11:00, and which bookings overlap a time window?

```sql
SELECT booked_by, during
FROM bookings
WHERE room_id = 1 AND during @> '2026-12-14 11:00+00'::timestamptz;
```

```text
  booked_by  |                       during                        
-------------+-----------------------------------------------------
 Anna Marino | ["2026-12-14 10:30:00+00","2026-12-14 12:00:00+00")
(1 row)
```

```sql
SELECT r.name, b.booked_by, lower(b.during) AS starts, upper(b.during) AS ends,
       upper(b.during) - lower(b.during) AS duration
FROM bookings b JOIN rooms r USING (room_id)
WHERE b.during && tstzrange('2026-12-14 10:00+00', '2026-12-14 11:00+00')
ORDER BY r.name, starts;
```

```text
     name     |  booked_by  |         starts         |          ends          | duration 
--------------+-------------+------------------------+------------------------+----------
 Meeting room | Marco Greco | 2026-12-14 09:00:00+00 | 2026-12-14 11:00:00+00 | 02:00:00
 Showroom     | Laura Ferri | 2026-12-14 09:00:00+00 | 2026-12-14 10:30:00+00 | 01:30:00
 Showroom     | Anna Marino | 2026-12-14 10:30:00+00 | 2026-12-14 12:00:00+00 | 01:30:00
(3 rows)
```

### Temporal keys: `WITHOUT OVERLAPS` (PostgreSQL 18+)

SQL:2011 temporal primary keys are available since PostgreSQL 18: a `PRIMARY KEY` or `UNIQUE` constraint whose last
column is declared `WITHOUT OVERLAPS` is implemented as an exclusion constraint, and foreign keys can reference it
with `PERIOD`. Here, a price list where each product has at most one price at any moment:

```sql
CREATE TABLE price_history (
    product_id int NOT NULL REFERENCES products,
    valid      daterange NOT NULL,
    price      numeric(10,2) NOT NULL,
    PRIMARY KEY (product_id, valid WITHOUT OVERLAPS)
);
INSERT INTO price_history VALUES
 (1, '[2026-01-01, 2026-04-01)', 1299.00),
 (1, '[2026-04-01, 2026-05-01)', 1249.00),
 (1, '[2026-05-01,)',            1299.00);
INSERT INTO price_history VALUES (1, '[2026-04-15, 2026-04-20)', 999.00);
```

```text
CREATE TABLE
INSERT 0 3
ERROR:  conflicting key value violates exclusion constraint "price_history_pkey"
DETAIL:  Key (product_id, valid)=(1, [2026-04-15,2026-04-20)) conflicts with existing key (product_id, valid)=(1, [2026-04-01,2026-05-01)).
```

Joining an order to the price valid on its date (order 7 bought product 1 at the April discount):

```sql
SELECT o.order_id, o.ordered_at::date AS ordered, oi.unit_price, ph.price AS list_price, ph.valid
FROM orders o
JOIN order_items oi USING (order_id)
JOIN price_history ph ON ph.product_id = oi.product_id AND ph.valid @> o.ordered_at::date
WHERE oi.product_id = 1
ORDER BY o.order_id;
```

```text
 order_id |  ordered   | unit_price | list_price |          valid          
----------+------------+------------+------------+-------------------------
        1 | 2026-01-05 |    1299.00 |    1299.00 | [2026-01-01,2026-04-01)
        7 | 2026-04-10 |    1249.00 |    1249.00 | [2026-04-01,2026-05-01)
       18 | 2026-11-20 |    1299.00 |    1299.00 | [2026-05-01,)
(3 rows)
```

### Multiranges

A multirange is a set of non-overlapping ranges. `range_agg` merges overlapping or adjacent ranges into one
multirange, and the `-` operator on multiranges computes gaps, which makes "free slots" queries short:

```sql
SELECT room_id, range_agg(during) AS busy
FROM bookings GROUP BY room_id ORDER BY room_id;
```

```text
 room_id |                                                   busy                                                    
---------+-----------------------------------------------------------------------------------------------------------
       1 | {["2026-12-14 09:00:00+00","2026-12-14 12:00:00+00"),["2026-12-14 14:00:00+00","2026-12-14 15:00:00+00")}
       2 | {["2026-12-14 09:00:00+00","2026-12-14 11:00:00+00")}
(2 rows)
```

```sql
SELECT r.room_id,
       tstzmultirange(tstzrange('2026-12-14 08:00+00', '2026-12-14 18:00+00'))
         - coalesce(range_agg(b.during), '{}') AS free
FROM rooms r LEFT JOIN bookings b USING (room_id)
GROUP BY r.room_id ORDER BY r.room_id;
```

```text
 room_id |                                                                             free                                                                              
---------+---------------------------------------------------------------------------------------------------------------------------------------------------------------
       1 | {["2026-12-14 08:00:00+00","2026-12-14 09:00:00+00"),["2026-12-14 12:00:00+00","2026-12-14 14:00:00+00"),["2026-12-14 15:00:00+00","2026-12-14 18:00:00+00")}
       2 | {["2026-12-14 08:00:00+00","2026-12-14 09:00:00+00"),["2026-12-14 11:00:00+00","2026-12-14 18:00:00+00")}
(2 rows)
```

`unnest` turns a multirange into its ranges; here, the free slots of room 1 that last at least two hours:

```sql
SELECT slot, upper(slot) - lower(slot) AS length
FROM (SELECT tstzmultirange(tstzrange('2026-12-14 08:00+00', '2026-12-14 18:00+00'))
               - range_agg(during) AS free
      FROM bookings WHERE room_id = 1) AS f,
     unnest(f.free) AS slot
WHERE upper(slot) - lower(slot) >= interval '2 hours';
```

```text
                        slot                         |  length  
-----------------------------------------------------+----------
 ["2026-12-14 12:00:00+00","2026-12-14 14:00:00+00") | 02:00:00
 ["2026-12-14 15:00:00+00","2026-12-14 18:00:00+00") | 03:00:00
(2 rows)
```

Ranges over other types, for example price bands with `numrange`:

```sql
SELECT p.sku, p.price, band.label
FROM products p
JOIN (VALUES (numrange(0, 50), 'budget'), (numrange(50, 500), 'mid'), (numrange(500, NULL), 'premium'))
     AS band(r, label) ON band.r @> p.price
WHERE p.category_id IN (3, 4)
ORDER BY p.price;
```

```text
   sku   |  price  |  label  
---------+---------+---------
 ACC-001 |   29.90 | budget
 ACC-003 |   45.50 | budget
 ACC-002 |   89.00 | mid
 LAP-003 |  649.00 | premium
 LAP-001 | 1299.00 | premium
 LAP-002 | 2199.00 | premium
(6 rows)
```

Ranges are PostgreSQL-specific. In MySQL, MariaDB and SQLite, use two columns and write overlap tests by hand: two
half-open intervals `[s1, e1)` and `[s2, e2)` overlap exactly when `s1 < e2 AND s2 < e1`. There is no declarative
non-overlap constraint (MariaDB's application-time periods add `WITHOUT OVERLAPS` for unique keys, since 10.5):

MariaDB 11.4:

```sql
CREATE TABLE bookings (
  room_id INT NOT NULL,
  booked_by VARCHAR(50) NOT NULL,
  starts DATETIME NOT NULL,
  ends   DATETIME NOT NULL,
  PERIOD FOR during (starts, ends),
  UNIQUE (room_id, during WITHOUT OVERLAPS)
);
INSERT INTO bookings VALUES (1, 'Laura Ferri', '2026-12-14 09:00', '2026-12-14 10:30'),
                            (1, 'Anna Marino', '2026-12-14 10:30', '2026-12-14 12:00');
INSERT INTO bookings VALUES (1, 'Matteo Galli', '2026-12-14 11:30', '2026-12-14 13:00');
SELECT * FROM bookings WHERE starts < '2026-12-14 11:00' AND '2026-12-14 10:00' < ends;
```

```text
--------------
INSERT INTO bookings VALUES (1, 'Matteo Galli', '2026-12-14 11:30', '2026-12-14 13:00')
--------------

ERROR 1062 (23000) at line 11: Duplicate entry '1-2026-12-14 13:00:00-2026-12-14 11:30:00' for key 'room_id'
+---------+-------------+---------------------+---------------------+
| room_id | booked_by   | starts              | ends                |
+---------+-------------+---------------------+---------------------+
|       1 | Laura Ferri | 2026-12-14 09:00:00 | 2026-12-14 10:30:00 |
|       1 | Anna Marino | 2026-12-14 10:30:00 | 2026-12-14 12:00:00 |
+---------+-------------+---------------------+---------------------+
```

## 19. Other special types: hstore, network, geometric, uuid, enums

### hstore

`hstore` (an extension) is a flat map of text keys to text values. It predates `jsonb`, which does everything it does
and supports nesting and typed values. You will meet it in older schemas; new designs should use `jsonb`.

```sql
CREATE EXTENSION IF NOT EXISTS hstore;
SELECT h -> 'color' AS color, h ? 'ram_gb' AS has_ram, akeys(h) AS keys, hstore_to_jsonb(h) AS as_jsonb
FROM (SELECT 'brand => Nimbus, color => silver, ram_gb => 16'::hstore AS h) AS t;
```

```text
CREATE EXTENSION
 color  | has_ram |         keys         |                        as_jsonb                        
--------+---------+----------------------+--------------------------------------------------------
 silver | t       | {brand,color,ram_gb} | {"brand": "Nimbus", "color": "silver", "ram_gb": "16"}
(1 row)
```

### Network types: inet, cidr, macaddr

`inet` holds an IPv4 or IPv6 host address with an optional netmask; `cidr` holds a network (host bits must be zero);
`macaddr`/`macaddr8` hold MAC addresses. Compared with storing addresses as text, they validate input, sort
numerically, take 7 or 19 bytes, and have containment operators that GiST can index (`inet_ops`).

```sql
CREATE TABLE access_log (
    id      integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    client  inet NOT NULL,
    path    text NOT NULL
);
INSERT INTO access_log (client, path) VALUES
 ('192.168.1.10', '/products'), ('192.168.1.200', '/cart'), ('10.0.5.7', '/admin'),
 ('203.0.113.42', '/products'), ('2001:db8::1', '/products'), ('10.0.0.9', '/admin'),
 ('198.51.100.23', '/admin');
CREATE INDEX ON access_log USING gist (client inet_ops);

SELECT client, path,
       client << '10.0.0.0/8'::cidr       AS internal_10,
       family(client)                      AS ip_version,
       host(client)                        AS host_text,
       network(set_masklen(client, 24))    AS subnet_24
FROM access_log ORDER BY client;
```

```text
CREATE TABLE
INSERT 0 7
CREATE INDEX
    client     |   path    | internal_10 | ip_version |   host_text   |    subnet_24    
---------------+-----------+-------------+------------+---------------+-----------------
 10.0.0.9      | /admin    | t           |          4 | 10.0.0.9      | 10.0.0.0/24
 10.0.5.7      | /admin    | t           |          4 | 10.0.5.7      | 10.0.5.0/24
 192.168.1.10  | /products | f           |          4 | 192.168.1.10  | 192.168.1.0/24
 192.168.1.200 | /cart     | f           |          4 | 192.168.1.200 | 192.168.1.0/24
 198.51.100.23 | /admin    | f           |          4 | 198.51.100.23 | 198.51.100.0/24
 203.0.113.42  | /products | f           |          4 | 203.0.113.42  | 203.0.113.0/24
 2001:db8::1   | /products | f           |          6 | 2001:db8::1   | 2001:d00::/24
(7 rows)
```

Note the numeric ordering (`10.0.0.9` before `10.0.5.7`, `198.51...` before `203.0...`, IPv4 before IPv6), which
text ordering would get wrong, and that a `/24` mask means something very different for an IPv6 address. Masks are
per address family, so filter on `family()` when mixing both. Typical queries: requests to `/admin` from outside private networks, and counts per /24 subnet:

```sql
SELECT client, path FROM access_log
WHERE path = '/admin'
  AND NOT client <<= ANY (ARRAY['10.0.0.0/8', '172.16.0.0/12', '192.168.0.0/16']::cidr[]);
```

```text
    client     |  path  
---------------+--------
 198.51.100.23 | /admin
(1 row)
```

```sql
SELECT network(set_masklen(client, 24)) AS subnet, count(*)
FROM access_log WHERE family(client) = 4
GROUP BY 1 ORDER BY 1;
```

```text
     subnet      | count 
-----------------+-------
 10.0.0.0/24     |     1
 10.0.5.0/24     |     1
 192.168.1.0/24  |     2
 198.51.100.0/24 |     1
 203.0.113.0/24  |     1
(5 rows)
```

`cidr` is strict about its definition: a network value with host bits set is rejected (use `inet`, or
`network()` to derive the network):

```sql
SELECT '192.168.1.10/24'::cidr;
```

```text
ERROR:  invalid cidr value: "192.168.1.10/24"
LINE 1: SELECT '192.168.1.10/24'::cidr;
               ^
DETAIL:  Value has bits set to right of mask.
```

MySQL and MariaDB store IPs as `VARBINARY(16)` with `INET6_ATON`/`INET6_NTOA` (MariaDB also has native `INET4` and
`INET6` column types); SQLite stores text or blobs.

### Geometric types and PostGIS

PostgreSQL has built-in 2D geometric types: `point`, `line`, `lseg`, `box`, `path`, `polygon`, `circle`, with operators
such as `<->` (distance), `@>` (contains), `&&` (overlaps), and GiST indexes for nearest-neighbour search. They are
planar (no coordinate systems, no geodesic distance), so they suit floor plans and simple geometry:

```sql
SELECT point(0, 0) <-> point(3, 4)                         AS distance,
       box(point(0, 0), point(10, 10)) @> point(5, 5)      AS box_contains,
       circle(point(0, 0), 5) && circle(point(8, 0), 4)    AS circles_overlap,
       area(box(point(0, 0), point(10, 5)))                AS box_area;
```

```text
 distance | box_contains | circles_overlap | box_area 
----------+--------------+-----------------+----------
        5 | t            | t               |       50
(1 row)
```

For real geographic data (latitude/longitude, projections, distances in metres, polygons of countries, routing), use
the **PostGIS** extension (`geometry`/`geography` types, `ST_*` functions, spatial indexes). It is the de facto
standard and far beyond the built-in types; MySQL and MariaDB have their own spatial types (`POINT`, `POLYGON`,
`ST_Distance_Sphere`, SPATIAL indexes) and SQLite has the SpatiaLite extension.

### uuid

`uuid` is a 16-byte type (versus 36 bytes as text). `gen_random_uuid()` generates version 4 (random) UUIDs;
PostgreSQL 18 added `uuidv7()`, whose leading bits are a millisecond timestamp, so new values are roughly increasing.
That matters for B-tree primary keys: random v4 keys scatter inserts across the whole index (more page splits,
worse cache locality), while v7 keys append at the right edge like a sequence.

```sql
SELECT gen_random_uuid()                         AS v4,
       uuidv7()                                  AS v7,
       uuid_extract_version(uuidv7())            AS version,
       uuid_extract_timestamp(uuidv7()) IS NOT NULL AS has_timestamp,
       pg_column_size(gen_random_uuid())         AS bytes,
       pg_column_size(gen_random_uuid()::text)   AS text_bytes;
```

```text
                  v4                  |                  v7                  | version | has_timestamp | bytes | text_bytes 
--------------------------------------+--------------------------------------+---------+---------------+-------+------------
 4ea80727-9e76-4964-82d6-f30166ffe0a4 | 01a27167-30bc-7166-a8cd-5e1d718a51de |       7 | t             |    16 |         40
(1 row)
```

(UUID values differ on every run.) MySQL stores UUIDs as `BINARY(16)` via `UUID_TO_BIN(UUID(), 1)` (the `1` swaps
the time fields so MySQL's v1 UUIDs sort by time); MariaDB 10.7+ has a native `UUID` type and 11.7+ adds `UUID_v7()`;
SQLite has no UUID type (store a 16-byte blob or text).

MySQL 8.4:

```sql
SELECT LENGTH(UUID()) AS text_len, LENGTH(UUID_TO_BIN(UUID(), 1)) AS bin_len,
       IS_UUID('7f1c0e9a-2b6d-4c1e-9a8b-3d2f1e0c4b5a') AS valid;
```

```text
+----------+---------+-------+
| text_len | bin_len | valid |
+----------+---------+-------+
|       36 |      16 |     1 |
+----------+---------+-------+
```

### Enums versus lookup tables versus CHECK

`orders.status` in the shop schema is `text` with a `CHECK (status IN (...))`. The alternatives are an enum type and
a lookup table with a foreign key.

```sql
CREATE TYPE order_status AS ENUM ('pending', 'paid', 'shipped', 'delivered', 'cancelled');

SELECT 'paid'::order_status < 'shipped'::order_status AS ordered_by_declaration,
       enum_range(NULL::order_status)                 AS all_values;
```

```text
CREATE TYPE
 ordered_by_declaration |                 all_values                 
------------------------+--------------------------------------------
 t                      | {pending,paid,shipped,delivered,cancelled}
(1 row)
```

```sql
SELECT 'refunded'::order_status;
```

```text
ERROR:  invalid input value for enum order_status: "refunded"
LINE 1: SELECT 'refunded'::order_status;
               ^
```

```sql
ALTER TYPE order_status ADD VALUE 'refunded' AFTER 'delivered';
SELECT enum_range(NULL::order_status);
```

```text
ALTER TYPE
                     enum_range                      
-----------------------------------------------------
 {pending,paid,shipped,delivered,refunded,cancelled}
(1 row)
```

Enum values sort in declaration order (not alphabetically), take 4 bytes, and can be added (`ADD VALUE`) or renamed
(`RENAME VALUE`), but **not removed or reordered** without recreating the type and rewriting every column that uses
it. A lookup table can carry extra data (a label, a sort position, "is final"), can be changed with plain DML, and is
portable, at the cost of a join or a foreign key:

```sql
CREATE TABLE order_statuses (
    status    text PRIMARY KEY,
    label     text NOT NULL,
    sort_pos  int  NOT NULL UNIQUE,
    is_final  boolean NOT NULL
);
INSERT INTO order_statuses VALUES
 ('pending', 'Awaiting payment', 1, false), ('paid', 'Paid', 2, false), ('shipped', 'Shipped', 3, false),
 ('delivered', 'Delivered', 4, true), ('cancelled', 'Cancelled', 5, true);

SELECT s.label, count(o.order_id) AS orders, s.is_final
FROM order_statuses s LEFT JOIN orders o USING (status)
GROUP BY s.status, s.label, s.is_final, s.sort_pos
ORDER BY s.sort_pos;
```

```text
CREATE TABLE
INSERT 0 5
      label       | orders | is_final 
------------------+--------+----------
 Awaiting payment |      2 | f
 Paid             |      2 | f
 Shipped          |      2 | f
 Delivered        |     10 | t
 Cancelled        |      2 | t
(5 rows)
```

| | `CHECK (col IN ...)` | `ENUM` type | Lookup table + FK |
|---|---|---|---|
| Add a value | alter the constraint | `ALTER TYPE ... ADD VALUE` | `INSERT` |
| Remove a value | alter the constraint | recreate the type | `DELETE` (if unused) |
| Extra attributes per value | no | no | yes |
| Custom sort order | no | declaration order | a column |
| Storage | the text | 4 bytes | the key (text or int) |
| Portability | everywhere | PostgreSQL, MySQL/MariaDB (`ENUM` column) | everywhere |

MySQL and MariaDB define enums per column (`status ENUM('pending', ...)`), stored as 1-2 byte indexes. Sorting uses
the index (declaration order), and in non-strict SQL mode an invalid value silently becomes the empty string `''`;
in the default strict mode it is an error:

MySQL 8.4:

```sql
CREATE TABLE enum_demo (status ENUM('pending','paid','shipped') NOT NULL);
INSERT INTO enum_demo VALUES ('shipped'), ('pending'), ('paid');
SELECT status, status + 0 AS idx FROM enum_demo ORDER BY status;
INSERT INTO enum_demo VALUES ('refunded');
```

```text
+---------+-----+
| status  | idx |
+---------+-----+
| pending |   1 |
| paid    |   2 |
| shipped |   3 |
+---------+-----+
ERROR 1265 (01000) at line 4: Data truncated for column 'status' at row 1
```

More on modeling choices of this kind in [Database design and modeling](09-database-design-and-modeling.md).

## Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Comparing `->>` text with a number in quotes | `'8' > '16'` is true; wrong rows returned | Cast: `(j ->> 'k')::int > 16`, or `(j -> 'k')::int` |
| Using `->` where text was expected | Values print with quotes; `= 'Orbit'` errors or never matches | Use `->>` (or `#>>`) for text |
| Typo in a key name | Silent NULLs, no error | Check keys with `jsonb_object_keys`; constrain with `CHECK` |
| JSON `null` vs SQL `NULL` confusion | `IS NULL` misses `"k": null`, or matches a missing key | `j ? 'k'`, `jsonb_typeof(j -> 'k') = 'null'` |
| `jsonb_set` with a NULL new value | Whole column becomes NULL (or `NOT NULL` violation) | `to_jsonb(...)` with `coalesce`, or `jsonb_set_lax` |
| `jsonb_set` with a missing parent | Nothing happens, no error | Build the parent first, or use subscript assignment |
| `\|\|` expected to deep-merge | Nested object replaced wholesale | Merge nested level explicitly with `jsonb_set(j, '{a}', (j->'a') \|\| ...)` |
| `jsonb_agg` over no rows | NULL instead of `[]` | `COALESCE(jsonb_agg(...), '[]')` |
| No `ORDER BY` inside `jsonb_agg` / `array_agg` | Element order changes between runs or plans | `jsonb_agg(x ORDER BY ...)` |
| Expecting GIN `jsonb_path_ops` to support `?` | Sequential scan on key-existence queries | Use default `jsonb_ops`, or `@>` / `@?` |
| Expecting GIN to speed up `@? '$.k ? (@ > n)'` | Index "used" but every row rechecked | Expression B-tree on `((j ->> 'k')::numeric)` |
| Index expression differs from the query expression | Index ignored (`->` vs `->>`, cast missing) | Copy the expression exactly, or use a generated column |
| Using `json` instead of `jsonb` | No `=`, no GIN, slow repeated parsing | `jsonb` unless exact text must be kept |
| MySQL `->>` in an index | Error about `LONGTEXT` / BLOB key length | Index `CAST(j ->> '$.k' AS ...)` or a generated column |
| MariaDB JSON compared as text | `'{"a":1,"b":2}' <> '{"b":2,"a":1}'` | `JSON_EQUALS`, `JSON_NORMALIZE` |
| SQLite `->>` vs `json_extract` in an index | Index not used | One spelling everywhere, or a generated column |
| Arrays assumed 0-based | Off-by-one; `a[0]` is NULL | PostgreSQL arrays start at 1 (JSON arrays at 0) |
| `array_length(a, 1)` on an empty array | NULL, so `= 0` never matches | `cardinality(a) = 0` |
| `x = ANY(col)` expected to use GIN | Sequential scan | `col @> ARRAY[x]` |
| `NOT (x = ANY(arr))` with NULL elements | Rows disappear (NULL, not true) | Remove NULLs, or use `x <> ALL (array_remove(arr, NULL))` |
| One-argument `to_tsvector(text)` | Results depend on server setting; cannot index or generate | Always pass the configuration |
| `to_tsquery` on user input | Syntax errors on ordinary text | `websearch_to_tsquery` |
| Ranking without weights or normalization | Long documents or body matches outrank titles | `setweight`, normalization flags |
| `ts_headline` on many rows | Slow queries | Apply after `LIMIT` |
| Expecting stemming in MySQL FULLTEXT | "laptop" does not find "laptops" | Prefix `laptop*` in boolean mode, or search engine |
| Sorting SQLite `bm25()` descending | Worst matches first | `ORDER BY bm25(...)` ascending, or `ORDER BY rank` |
| Inclusive end bounds for time ranges | Adjacent bookings conflict, gaps of one unit | Half-open `[start, end)` |
| Overlap test written by hand | Misses edge cases, no concurrency safety | Ranges + `EXCLUDE USING gist` or `WITHOUT OVERLAPS` |
| Expecting to remove an enum value | Not possible with `ALTER TYPE` | Lookup table, or recreate the type |
| Storing IPs or UUIDs as text | Wrong sort order, bigger indexes, no validation | `inet`/`cidr`, `uuid` types |
| Random UUIDv4 primary keys on large tables | Index bloat, poor insert locality | `uuidv7()` (PostgreSQL 18+), or bigint identity |

## Cheat sheet

```sql
-- PostgreSQL jsonb: read
j -> 'k'            j ->> 'k'           j -> 0          j -> -1           -- key / index; ->> gives text
j #> '{a,b,0}'      j #>> '{a,b,0}'     j['a']['b']                       -- path; subscript (jsonb)
(j ->> 'k')::int    (j -> 'k')::numeric jsonb_typeof(j -> 'k')
-- test
j @> '{"k":"v"}'    '{"k":1}' <@ j      j ? 'k'   j ?| array['a','b']   j ?& array['a','b']
j @? '$.k ? (@ > 1)'                    j @@ '$.k > 1'
-- build
to_jsonb(row)  row_to_json(row)  jsonb_build_object('k', v, ...)  jsonb_build_array(...)
jsonb_agg(x ORDER BY y)  jsonb_object_agg(k, v)  jsonb_strip_nulls(j)  jsonb_pretty(j)
JSON_OBJECT('k': v ABSENT ON NULL)  JSON_ARRAY(a, b)  JSON_ARRAYAGG(x ORDER BY x)  JSON_OBJECTAGG(k : v)
-- modify (returns new value)
j || '{"k":1}'   j - 'k'   j - array['a','b']   j - 0   j #- '{a,b}'
jsonb_set(j, '{a,b}', '1' [, create])   jsonb_set_lax(j, '{k}', NULL, true, 'delete_key')
jsonb_insert(j, '{arr,0}', '"x"' [, after])          UPDATE t SET j['a']['b'] = '1';
-- expand
jsonb_each(j)  jsonb_each_text(j)  jsonb_object_keys(j)  jsonb_array_elements(j) WITH ORDINALITY
jsonb_to_recordset(j) AS t(a int, b text)    jsonb_populate_record(NULL::tbl, j)
-- SQL/JSON
x IS JSON [OBJECT|ARRAY|SCALAR] [WITH UNIQUE KEYS]
JSON_EXISTS(j, '$.k ? (@ > $v)' PASSING 1 AS v)
JSON_VALUE(j, '$.k' RETURNING int DEFAULT 0 ON EMPTY NULL ON ERROR)
JSON_QUERY(j, '$.a[*]' WITH [CONDITIONAL] WRAPPER  [EMPTY ARRAY ON EMPTY])
JSON_TABLE(j, '$.lines[*]' COLUMNS (n FOR ORDINALITY, sku text PATH '$.sku',
           has_x boolean EXISTS PATH '$.x', NESTED PATH '$.sub[*]' COLUMNS (...)))
-- jsonpath
$.a.b  $.a[0]  $.a[last]  $.a[1 to 3]  $.a[*]  $.*  strict $.**.k
? (@.price > 50 && @.sku starts with "L")   like_regex "^a" flag "i"   exists (@.k)
.size() .type() .keyvalue() .datetime() .double() .integer()   lax (default) | strict
jsonb_path_query(j, p [, vars])  jsonb_path_query_array  jsonb_path_query_first  jsonb_path_exists
-- jsonb indexes
CREATE INDEX ON t USING gin (j);                  -- @> ? ?| ?& @? @@
CREATE INDEX ON t USING gin (j jsonb_path_ops);   -- @> @? @@ (smaller)
CREATE INDEX ON t (((j ->> 'k')::int));           -- = < > ORDER BY on one key
ALTER TABLE t ADD c text GENERATED ALWAYS AS (j ->> 'k') STORED;

-- MySQL 8.4
j -> '$.k'  j ->> '$.k'  JSON_EXTRACT  JSON_UNQUOTE  JSON_VALUE(j, '$.k' RETURNING SIGNED)
JSON_CONTAINS(j, '{"k":1}')  JSON_CONTAINS_PATH(j, 'one', '$.a', '$.b')  x MEMBER OF (j->'$.arr')  JSON_OVERLAPS
JSON_SET / JSON_INSERT / JSON_REPLACE / JSON_REMOVE / JSON_MERGE_PATCH     JSON_TABLE(... COLUMNS (...))
INDEX ((CAST(j ->> '$.k' AS UNSIGNED)))     INDEX ((CAST(j -> '$.tags' AS CHAR(30) ARRAY)))
-- MariaDB 11.4: JSON = LONGTEXT + CHECK(JSON_VALID); no -> operators; JSON_VALUE, JSON_QUERY, JSON_EQUALS, JSON_NORMALIZE
-- SQLite: j -> 'k'  j ->> '$.k'  json_extract  json_each  json_tree  json_set  json_patch  json_group_array  jsonb()

-- PostgreSQL arrays
'{a,b}'::text[]  ARRAY[1,2]  ARRAY(SELECT ...)  a[1]  a[2:3]  a[:2]  cardinality(a)  array_length(a,1)
x = ANY(a)  x <> ALL(a)  a @> b  a <@ b  a && b  a || b  array_append  array_remove  array_position
unnest(a) WITH ORDINALITY AS u(x, n)   unnest(a, b)   array_agg(x ORDER BY y)   string_to_array / array_to_string
CREATE INDEX ON t USING gin (a);     -- @> <@ && =   (not = ANY)

-- Full-text (PostgreSQL)
to_tsvector('english', txt)  setweight(v, 'A')  v1 || v2
to_tsquery('a & !b | c:*')  plainto_tsquery  phraseto_tsquery  websearch_to_tsquery('"a b" -c or d')
v @@ q   ts_rank(v, q [, norm])  ts_rank_cd  ts_headline('english', txt, q, 'StartSel=<b>, StopSel=</b>')
search tsvector GENERATED ALWAYS AS (setweight(to_tsvector('english', coalesce(title,'')),'A') || ...) STORED
CREATE INDEX ON t USING gin (search);
-- pg_trgm
similarity(a,b)  a % b  a <-> b  word_similarity(a,b)  a <% b
CREATE INDEX ON t USING gin (c gin_trgm_ops);   -- %, LIKE/ILIKE '%x%', ~
CREATE INDEX ON t USING gist (c gist_trgm_ops); -- + ORDER BY c <-> 'x' LIMIT n
-- MySQL/MariaDB: FULLTEXT (a, b); MATCH (a, b) AGAINST ('x y'); AGAINST ('+a -b c* "p q"' IN BOOLEAN MODE)
-- SQLite FTS5: CREATE VIRTUAL TABLE f USING fts5(a, b, tokenize='porter unicode61');
--   WHERE f MATCH 'a OR b NOT c' ORDER BY rank; bm25(f, 10.0, 1.0); highlight(f,0,'[',']'); snippet(f,1,'[',']','...',8)

-- Ranges
'[a,b)'::tstzrange  daterange(a, b, '[]')  r @> x  r && r2  r -|- r2  r * r2  lower(r) upper(r) isempty(r)
range_agg(r)  multirange - multirange  unnest(multirange)
EXCLUDE USING gist (room_id WITH =, during WITH &&)       -- needs btree_gist
PRIMARY KEY (id, valid WITHOUT OVERLAPS)                  -- PostgreSQL 18+
-- Other
inet / cidr: c << '10.0.0.0/8'  c <<= ANY(...)  host(c)  network(c)  masklen(c)  family(c)
uuid: gen_random_uuid()  uuidv7()  uuid_extract_timestamp(u)
CREATE TYPE s AS ENUM ('a','b');  ALTER TYPE s ADD VALUE 'c' AFTER 'b';  enum_range(NULL::s)
hstore: h -> 'k'  h ? 'k'  akeys(h)  hstore_to_jsonb(h)
```

## Official references

PostgreSQL 19:

- JSON types: https://www.postgresql.org/docs/19/datatype-json.html
- JSON functions and operators (including SQL/JSON and jsonpath): https://www.postgresql.org/docs/19/functions-json.html
- Arrays: https://www.postgresql.org/docs/19/arrays.html and https://www.postgresql.org/docs/19/functions-array.html
- Full-text search: https://www.postgresql.org/docs/19/textsearch.html
- Text search functions and operators: https://www.postgresql.org/docs/19/functions-textsearch.html
- pg_trgm: https://www.postgresql.org/docs/19/pgtrgm.html
- unaccent: https://www.postgresql.org/docs/19/unaccent.html
- fuzzystrmatch: https://www.postgresql.org/docs/19/fuzzystrmatch.html
- Range and multirange types: https://www.postgresql.org/docs/19/rangetypes.html and https://www.postgresql.org/docs/19/functions-range.html
- Exclusion constraints: https://www.postgresql.org/docs/19/ddl-constraints.html#DDL-CONSTRAINTS-EXCLUSION
- btree_gist: https://www.postgresql.org/docs/19/btree-gist.html
- GIN indexes and operator classes: https://www.postgresql.org/docs/19/gin.html
- hstore: https://www.postgresql.org/docs/19/hstore.html
- Network address types: https://www.postgresql.org/docs/19/datatype-net-types.html and https://www.postgresql.org/docs/19/functions-net.html
- Geometric types: https://www.postgresql.org/docs/19/datatype-geometric.html
- UUID type and functions: https://www.postgresql.org/docs/19/datatype-uuid.html and https://www.postgresql.org/docs/19/functions-uuid.html
- Enumerated types: https://www.postgresql.org/docs/19/datatype-enum.html
- PostGIS: https://postgis.net/documentation/

MySQL 8.4:

- The JSON data type: https://dev.mysql.com/doc/refman/8.4/en/json.html
- JSON functions: https://dev.mysql.com/doc/refman/8.4/en/json-functions.html
- JSON_TABLE: https://dev.mysql.com/doc/refman/8.4/en/json-table-functions.html
- Multi-valued indexes: https://dev.mysql.com/doc/refman/8.4/en/create-index.html#create-index-multi-valued
- Indexing a generated column for JSON: https://dev.mysql.com/doc/refman/8.4/en/create-table-secondary-indexes.html
- Full-text search functions: https://dev.mysql.com/doc/refman/8.4/en/fulltext-search.html
- ENUM and SET types: https://dev.mysql.com/doc/refman/8.4/en/enum.html and https://dev.mysql.com/doc/refman/8.4/en/set.html

MariaDB 11.4:

- JSON data type: https://mariadb.com/kb/en/json-data-type/
- JSON functions: https://mariadb.com/kb/en/json-functions/
- JSON_TABLE: https://mariadb.com/kb/en/json_table/
- Full-text indexes: https://mariadb.com/kb/en/full-text-indexes/
- Application-time periods (WITHOUT OVERLAPS): https://mariadb.com/kb/en/application-time-periods/

SQLite:

- JSON functions and JSONB: https://sqlite.org/json1.html
- FTS5: https://sqlite.org/fts5.html
- Indexes on expressions: https://sqlite.org/expridx.html
