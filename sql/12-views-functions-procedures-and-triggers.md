# Views, Functions, Procedures and Triggers

This guide covers the objects that let you put logic *inside* the database: views and materialized views,
SQL and PL/pgSQL functions, procedures, triggers (including event triggers), custom aggregates and operators,
and their counterparts in MySQL, MariaDB and SQLite. It explains not only the syntax but the semantics that
decide whether this logic is safe and fast: how views are rewritten into queries, when a view is updatable,
what volatility labels promise to the planner, why `SECURITY DEFINER` needs a pinned `search_path`, in what
order triggers fire, and what each trigger can see. It ends with the trade-offs of logic in the database and
how to test it.

Neighbouring topics live in sibling guides: the sample schema is described in
[The sample database](00-sample-database.md); CTEs and window functions used inside some views are in
[Window functions and CTEs](06-window-functions-and-ctes.md); `INSERT ... ON CONFLICT`, `MERGE` and `RETURNING`
are in [Modifying data](07-modifying-data.md); JSON functions used in the audit trigger are in
[JSON, arrays, full-text and special types](08-json-arrays-full-text-and-special-types.md); expression indexes and
`EXPLAIN` are in [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md);
transactions and locks (relevant to procedures and `REFRESH ... CONCURRENTLY`) are in
[Transactions, concurrency and locking](11-transactions-concurrency-and-locking.md); roles, `GRANT` and row-level
security (relevant to security views and `SECURITY DEFINER`) are in
[Security, administration and operations](13-security-administration-and-operations.md).

> **Every example was run.** PostgreSQL 19.0 is the primary engine; MySQL 8.4.13, MariaDB 11.4.14 and SQLite 3.55.0
> were used where their behaviour differs. Every output block was copied from a real run against the shared `shop`
> database (see [The sample database](00-sample-database.md)); psql shows NULL as `(null)`. Outputs that depend on the
> clock or on the server (timestamps from `now()`, OIDs, timings) will differ on your machine. Snippets for SQL Server
> 2025 and Oracle Database 23ai were not run and are labelled as such. Examples that change shop data either roll back
> or work on tables created in this guide, so later examples still match the documented data.

## Table of Contents

1. [Views](#1-views)
2. [Materialized views](#2-materialized-views)
3. [SQL functions](#3-sql-functions)
4. [PL/pgSQL in depth](#4-plpgsql-in-depth)
5. [Function attributes: volatility, STRICT, security, parallel safety, overloading](#5-function-attributes-volatility-strict-security-parallel-safety-overloading)
6. [Procedures and transaction control](#6-procedures-and-transaction-control)
7. [Triggers in PostgreSQL](#7-triggers-in-postgresql)
8. [Event triggers](#8-event-triggers)
9. [Custom aggregates and operators](#9-custom-aggregates-and-operators)
10. [MySQL and MariaDB stored programs](#10-mysql-and-mariadb-stored-programs)
11. [SQLite: triggers and application-defined functions](#11-sqlite-triggers-and-application-defined-functions)
12. [Logic in the database: trade-offs and testing](#12-logic-in-the-database-trade-offs-and-testing)
13. [Common pitfalls](#common-pitfalls)
14. [Cheat sheet](#cheat-sheet)
15. [Official references](#official-references)

## 1. Views

A view is a named, stored query. It holds no data of its own (a *materialized* view does, see section 2): every time
you select from it, PostgreSQL substitutes the view's definition into your query and plans the whole thing together.
That has three consequences worth keeping in mind for the rest of this section:

- A view is never stale: it always reflects the current table contents.
- A view costs exactly what its query costs. Wrapping a slow query in a view does not make it faster; but because the
  definition is inlined, filters you put on the view are usually pushed down into it, so a view is not slower either.
- A view is a *dependency*: the tables and columns it uses cannot be dropped or retyped while it exists.

### 1.1 Creating a view

The simplest view gives a name to a join you would otherwise repeat everywhere:

```sql
CREATE VIEW order_totals AS
SELECT o.order_id,
       o.customer_id,
       c.name                              AS customer_name,
       o.status,
       o.ordered_at,
       sum(oi.quantity * oi.unit_price)    AS total,
       count(*)                            AS line_count
FROM orders o
JOIN customers c   ON c.customer_id = o.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY o.order_id, c.name;

SELECT order_id, customer_name, status, total, line_count
FROM order_totals
WHERE status = 'delivered'
ORDER BY total DESC
LIMIT 5;
```

```text
CREATE VIEW
 order_id | customer_name  |  status   |  total  | line_count 
----------+----------------+-----------+---------+------------
        7 | Bruno Rossi    | delivered | 1547.80 |          3
        1 | Alice Martin   | delivered | 1328.90 |          2
       12 | Chiara Bianchi | delivered |  649.00 |          1
       16 | Eva Novak      | delivered |  407.00 |          2
        5 | David Smith    | delivered |  292.50 |          2
(5 rows)
```

`GROUP BY o.order_id, c.name` is legal because `order_id` is the primary key of `orders`, so every other `orders`
column is functionally dependent on it (see [Aggregation and grouping](04-aggregation-and-grouping.md)).

The view's columns take the names of the select-list expressions. You can rename them with a column list after the
view name instead of aliases inside the query. Column lists are handy when the query is a `UNION` or uses expressions
that would otherwise be named `?column?`:

```sql
CREATE VIEW customer_contacts (kind, display_name, contact) AS
SELECT 'customer', name, email FROM customers
UNION ALL
SELECT 'employee', name, department FROM employees;

SELECT kind, count(*) FROM customer_contacts GROUP BY kind ORDER BY kind;
```

```text
CREATE VIEW
   kind   | count 
----------+-------
 customer |    10
 employee |    12
(2 rows)
```

psql's `\d+` shows the stored definition. Note that PostgreSQL stores the *parsed* query, not your text: it
reprints it with fully qualified column references and its own formatting.

```sql
\d+ customer_contacts
```

```text
                        View "public.customer_contacts"
    Column    | Type | Collation | Nullable | Default | Storage  | Description 
--------------+------+-----------+----------+---------+----------+-------------
 kind         | text |           |          |         | extended | 
 display_name | text |           |          |         | extended | 
 contact      | text |           |          |         | extended | 
View definition:
 SELECT 'customer'::text AS kind,
    customers.name AS display_name,
    customers.email AS contact
   FROM customers
UNION ALL
 SELECT 'employee'::text AS kind,
    employees.name AS display_name,
    employees.department AS contact
   FROM employees;
```

### 1.2 CREATE OR REPLACE VIEW and its limits

`CREATE OR REPLACE VIEW` swaps the definition in place, keeping grants and dependent objects. It is deliberately
restrictive: the new query must produce the same columns, with the same names and types, in the same order. You may
only *append* columns at the end.

```sql
-- Appending a column at the end: allowed.
CREATE OR REPLACE VIEW customer_contacts (kind, display_name, contact, source_id) AS
SELECT 'customer', name, email, customer_id FROM customers
UNION ALL
SELECT 'employee', name, department, employee_id FROM employees;

-- Removing or renaming a column, or changing its type: rejected.
CREATE OR REPLACE VIEW customer_contacts (kind, display_name, contact) AS
SELECT 'customer', name, email FROM customers;

CREATE OR REPLACE VIEW customer_contacts (kind, display_name, contact, source_id) AS
SELECT 'customer', name, email, customer_id::bigint FROM customers;
```

```text
CREATE VIEW
ERROR:  cannot drop columns from view
ERROR:  cannot change data type of view column "source_id" from integer to bigint
```

To make an incompatible change you must `DROP VIEW` and `CREATE VIEW` again (in one transaction, re-granting
privileges and recreating anything that depended on it). Renaming a column alone is possible with
`ALTER VIEW ... RENAME COLUMN`.

MySQL and MariaDB are more permissive: `CREATE OR REPLACE VIEW` (or `ALTER VIEW`) can change the column list
arbitrarily, because nothing in those engines records column-level dependencies on a view.

### 1.3 How a view is executed

Because the view's query is inlined into the outer query, the planner sees one query. A filter on the view is pushed
down to the base tables where that is semantically valid:

```sql
CREATE VIEW active_products AS
SELECT product_id, sku, name, category_id, price, stock
FROM products
WHERE NOT discontinued;

EXPLAIN (COSTS OFF)
SELECT name, price FROM active_products WHERE product_id = 4;
```

```text
CREATE VIEW
                 QUERY PLAN                 
--------------------------------------------
 Index Scan using products_pkey on products
   Index Cond: (product_id = 4)
   Filter: (NOT discontinued)
(3 rows)
```

There is no trace of the view in the plan: the `WHERE NOT discontinued` from the view and `product_id = 4` from the
query were merged into one index scan. For the aggregating `order_totals` view, a filter on a grouping column
(`order_id`) is pushed below the aggregation, but a filter on an aggregate (`total > 1000`) can only be applied after
grouping. Here `order_id = 7` reaches the index scans on both `orders` and `order_items`. This is the same rule that applies to a subquery in `FROM`; see
[Indexes, query planning and performance](10-indexes-query-planning-and-performance.md) for reading plans.

```sql
EXPLAIN (COSTS OFF)
SELECT * FROM order_totals WHERE order_id = 7;
```

```text
                               QUERY PLAN                               
------------------------------------------------------------------------
 GroupAggregate
   Group Key: c.name
   ->  Sort
         Sort Key: c.name
         ->  Nested Loop
               ->  Nested Loop
                     ->  Index Scan using orders_pkey on orders o
                           Index Cond: (order_id = 7)
                     ->  Index Scan using customers_pkey on customers c
                           Index Cond: (customer_id = o.customer_id)
               ->  Bitmap Heap Scan on order_items oi
                     Recheck Cond: (order_id = 7)
                     ->  Bitmap Index Scan on order_items_pkey
                           Index Cond: (order_id = 7)
(14 rows)
```

### 1.4 Updatable views

A view is *automatically updatable* in PostgreSQL when it is simple enough that each row of the view maps to exactly
one row of one base table. The rules (identical in spirit to the SQL standard's) are:

| Requirement | Why |
|---|---|
| Exactly one entry in `FROM`, a table or another updatable view | A row must map to one base row |
| No `WITH` at top level, no `DISTINCT`, `GROUP BY`, `HAVING`, `LIMIT`, `OFFSET` | Those collapse or drop rows |
| No `UNION`, `INTERSECT`, `EXCEPT` at top level | A row could come from several sources |
| No aggregates, window functions or set-returning functions in the select list | Values are not stored anywhere |

Columns that are plain references to base columns are updatable; computed columns in the same view are read-only
(you get an error only if you try to write to them). `active_products` qualifies:

```sql
BEGIN;
UPDATE active_products SET price = price * 1.10 WHERE sku = 'ACC-001'
RETURNING sku, price;

INSERT INTO active_products (sku, name, category_id, price, stock)
VALUES ('ACC-004', 'Laptop Stand', 4, 39.00, 15)
RETURNING product_id, sku;

-- The row went into products; columns not in the view got their defaults.
SELECT sku, discontinued, attributes FROM products WHERE sku = 'ACC-004';
ROLLBACK;
```

```text
BEGIN
   sku   | price 
---------+-------
 ACC-001 | 32.89
(1 row)

UPDATE 1
 product_id |   sku   
------------+---------
         16 | ACC-004
(1 row)

INSERT 0 1
   sku   | discontinued | attributes 
---------+--------------+------------
 ACC-004 | f            | {}
(1 row)

ROLLBACK
```

`order_totals` uses `GROUP BY` and a join, so it is not updatable:

```sql
UPDATE order_totals SET status = 'paid' WHERE order_id = 18;
```

```text
ERROR:  cannot update view "order_totals"
DETAIL:  Views containing GROUP BY are not automatically updatable.
HINT:  To enable updating the view, provide an INSTEAD OF UPDATE trigger or an unconditional ON UPDATE DO INSTEAD rule.
```

You can ask the catalog which views are updatable and which of their columns are:

```sql
SELECT table_name, is_updatable, is_insertable_into
FROM information_schema.views
WHERE table_schema = 'public'
ORDER BY table_name;
```

```text
    table_name     | is_updatable | is_insertable_into 
-------------------+--------------+--------------------
 active_products   | YES          | YES
 customer_contacts | NO           | NO
 order_totals      | NO           | NO
(3 rows)
```

To make a non-updatable view writable you attach an `INSTEAD OF` trigger to it (section 7.10). PostgreSQL also has
an older mechanism, rewrite *rules* (`CREATE RULE`); avoid writing new ones: their semantics (they rewrite the query
rather than run per row) surprise almost everyone, and `INSTEAD OF` triggers do the same job predictably.

### 1.5 WITH CHECK OPTION

An updatable view with a `WHERE` clause has an obvious loophole: you can insert or update a row through the view so
that it no longer satisfies the view's condition, and it "disappears" from the view.

```sql
BEGIN;
CREATE VIEW cheap_products AS
SELECT product_id, sku, name, category_id, price FROM products WHERE price < 50;
UPDATE cheap_products SET price = 500 WHERE sku = 'BOK-003';
SELECT count(*) AS still_visible FROM cheap_products WHERE sku = 'BOK-003';
ROLLBACK;
```

```text
BEGIN
CREATE VIEW
UPDATE 1
 still_visible 
---------------
             0
(1 row)

ROLLBACK
```

`WITH CHECK OPTION` closes the loophole: every row written through the view must satisfy the view's `WHERE` clause,
or the statement fails.

```sql
CREATE VIEW cheap_products AS
SELECT product_id, sku, name, category_id, price
FROM products
WHERE price < 50
WITH CHECK OPTION;

UPDATE cheap_products SET price = 500 WHERE sku = 'BOK-003';

INSERT INTO cheap_products (sku, name, category_id, price)
VALUES ('BOK-099', 'Expensive Atlas', 8, 120.00);
```

```text
CREATE VIEW
ERROR:  new row violates check option for view "cheap_products"
DETAIL:  Failing row contains (15, BOK-003, Il Nome della Rosa, 8, 500.00, 20, {"pages": 512, "language": "it"}, f).
ERROR:  new row violates check option for view "cheap_products"
DETAIL:  Failing row contains (17, BOK-099, Expensive Atlas, 8, 120.00, 0, {}, f).
```

With views stacked on views, the check has two flavours:

- `WITH CASCADED CHECK OPTION` (the default when you just write `WITH CHECK OPTION`) checks the conditions of this view
  *and of every view below it*.
- `WITH LOCAL CHECK OPTION` checks this view's condition and the conditions of underlying views *only if those views
  have a check option themselves*.

```sql
CREATE VIEW cheap_books_local AS
SELECT * FROM cheap_products WHERE category_id = 8
WITH LOCAL CHECK OPTION;

BEGIN;
-- cheap_products has its own CHECK OPTION, so it is enforced even under LOCAL:
UPDATE cheap_books_local SET price = 80 WHERE sku = 'BOK-003';
ROLLBACK;
```

```text
CREATE VIEW
BEGIN
ERROR:  new row violates check option for view "cheap_products"
DETAIL:  Failing row contains (15, BOK-003, Il Nome della Rosa, 8, 80.00, 20, {"pages": 512, "language": "it"}, f).
ROLLBACK
```

The difference shows when the *lower* view has no check option of its own. `LOCAL` then ignores the lower view's
condition, `CASCADED` enforces it:

```sql
CREATE VIEW stocked_products AS
SELECT product_id, sku, name, category_id, stock FROM products WHERE stock > 0;   -- no check option

CREATE VIEW stocked_books_local AS
SELECT * FROM stocked_products WHERE category_id = 8 WITH LOCAL CHECK OPTION;

CREATE VIEW stocked_books_cascaded AS
SELECT * FROM stocked_products WHERE category_id = 8 WITH CASCADED CHECK OPTION;

BEGIN;
UPDATE stocked_books_local SET stock = 0 WHERE sku = 'BOK-003';     -- allowed: only category_id = 8 is checked
SELECT sku, stock FROM products WHERE sku = 'BOK-003';
ROLLBACK;

UPDATE stocked_books_cascaded SET stock = 0 WHERE sku = 'BOK-003';  -- rejected: stock > 0 is checked too
```

```text
CREATE VIEW
CREATE VIEW
CREATE VIEW
BEGIN
UPDATE 1
   sku   | stock 
---------+-------
 BOK-003 |     0
(1 row)

ROLLBACK
ERROR:  new row violates check option for view "stocked_products"
DETAIL:  Failing row contains (15, BOK-003, Il Nome della Rosa, 8, 14.50, 0, {"pages": 512, "language": "it"}, f).
```

MySQL and MariaDB support `WITH [CASCADED | LOCAL] CHECK OPTION` with the same meaning. SQLite views are read-only,
so the option does not exist there.

### 1.6 security_barrier views

Views are a classic way to hide rows: grant `SELECT` on a view that filters, not on the table. That only works if the
filter cannot be bypassed, and a plain view has a subtle leak. The planner is free to evaluate the conditions of the
outer query *before* the view's own condition, and if the outer condition is a function with side effects (an error
message, a `RAISE NOTICE`), it can observe rows the view was meant to hide.

The demonstration uses a function that is cheap (so the planner wants to run it first) and prints its argument:

```sql
CREATE VIEW it_customers AS
SELECT customer_id, name, email FROM customers WHERE country = 'IT';

CREATE FUNCTION peek(text) RETURNS boolean
LANGUAGE plpgsql COST 0.0000001 AS $$
BEGIN
  RAISE NOTICE 'saw: %', $1;
  RETURN true;
END $$;

SELECT name FROM it_customers WHERE peek(email);
```

```text
CREATE VIEW
CREATE FUNCTION
NOTICE:  saw: alice@example.com
NOTICE:  saw: bruno@example.com
NOTICE:  saw: chiara@example.com
NOTICE:  saw: david@example.com
NOTICE:  saw: eva@example.com
NOTICE:  saw: frank@example.com
NOTICE:  saw: grace@example.com
NOTICE:  saw: hugo@example.com
NOTICE:  saw: ines@example.com
NOTICE:  saw: jonas@example.com
      name      
----------------
 Bruno Rossi
 Chiara Bianchi
(2 rows)
```

The notices show e-mail addresses of customers who are not Italian: the function ran on rows before the view's
`country = 'IT'` filter removed them. A `security_barrier` view forbids that reordering: the view's conditions are
always applied first, and only *leakproof* functions (built-in operators marked `LEAKPROOF`, such as integer
equality) are pushed into it.

```sql
CREATE VIEW it_customers_sb WITH (security_barrier) AS
SELECT customer_id, name, email FROM customers WHERE country = 'IT';

SELECT name FROM it_customers_sb WHERE peek(email);
```

```text
CREATE VIEW
NOTICE:  saw: bruno@example.com
NOTICE:  saw: chiara@example.com
      name      
----------------
 Bruno Rossi
 Chiara Bianchi
(2 rows)
```

The price is optimization: a security barrier view acts as an optimization fence for non-leakproof conditions, so
indexes on the base table cannot be used for them. Row-level security policies behave as security barriers
automatically; see [Security, administration and operations](13-security-administration-and-operations.md).

### 1.7 security_invoker views

By default a PostgreSQL view accesses its base tables *with the privileges of the view owner*, not of the user
querying it. That is what makes "grant on the view, not the table" work, but it also means row-level security on the
base table is checked against the owner (often a superuser or the table owner, who bypasses it).

`WITH (security_invoker = true)` (PostgreSQL 15 and later) makes the view check permissions and RLS policies against
the *caller*. The demonstration needs a role without privileges on `customers`:

```sql
CREATE ROLE g12_analyst NOLOGIN;
GRANT SELECT ON it_customers TO g12_analyst;               -- default: owner's rights

CREATE VIEW it_customers_inv WITH (security_invoker = true) AS
SELECT customer_id, name, email FROM customers WHERE country = 'IT';
GRANT SELECT ON it_customers_inv TO g12_analyst;

SET ROLE g12_analyst;
SELECT name FROM it_customers;        -- works: the view owner can read customers
SELECT name FROM it_customers_inv;    -- fails: the analyst cannot
RESET ROLE;
```

```text
CREATE ROLE
GRANT
CREATE VIEW
GRANT
SET
      name      
----------------
 Bruno Rossi
 Chiara Bianchi
(2 rows)

ERROR:  permission denied for table customers
RESET
```

| View option | Base table privileges checked against | RLS evaluated as | Typical use |
|---|---|---|---|
| (default) | View owner | View owner | Expose a subset of a table to roles with no table access |
| `security_barrier` | View owner | View owner | Same, when the view filters rows for security |
| `security_invoker` | Current user | Current user | Convenience views that must respect RLS and grants |

MySQL and MariaDB express the same choice with `SQL SECURITY DEFINER` (the default) or `SQL SECURITY INVOKER` and an
explicit `DEFINER = user@host` clause. SQLite has no privileges at all.

### 1.8 Views as an API layer

Because applications query views exactly like tables, views can decouple the physical schema from what clients see.
A common pattern is a dedicated schema that contains only views (and functions), with application roles granted access
to that schema and nothing else:

```sql
CREATE SCHEMA api;

CREATE VIEW api.products AS
SELECT p.sku,
       p.name,
       c.name        AS category,
       p.price,
       p.stock > 0   AS in_stock
FROM products p
JOIN categories c USING (category_id)
WHERE NOT p.discontinued;

CREATE VIEW api.customer_orders AS
SELECT o.order_id, c.email, o.status, o.ordered_at, t.total
FROM orders o
JOIN customers c USING (customer_id)
JOIN LATERAL (SELECT sum(quantity * unit_price) AS total
              FROM order_items oi WHERE oi.order_id = o.order_id) t ON true;

SELECT * FROM api.products WHERE category = 'Accessories' ORDER BY sku;
SELECT * FROM api.customer_orders WHERE email = 'alice@example.com' ORDER BY ordered_at;
```

```text
CREATE SCHEMA
CREATE VIEW
CREATE VIEW
   sku   |        name         |  category   | price | in_stock 
---------+---------------------+-------------+-------+----------
 ACC-001 | Wireless Mouse      | Accessories | 29.90 | t
 ACC-002 | Mechanical Keyboard | Accessories | 89.00 | t
 ACC-003 | USB-C Hub           | Accessories | 45.50 | t
(3 rows)

 order_id |       email       |  status   |       ordered_at       |  total  
----------+-------------------+-----------+------------------------+---------
        1 | alice@example.com | delivered | 2026-01-05 10:12:00+00 | 1328.90
        3 | alice@example.com | delivered | 2026-02-02 08:05:00+00 |  180.00
       10 | alice@example.com | delivered | 2026-06-01 07:55:00+00 |   39.99
       18 | alice@example.com | pending   | 2026-11-20 21:30:00+00 | 1388.00
(4 rows)
```

Benefits: you can rename or split base tables and keep the view contract stable; you control exactly which columns are
exposed; versioned schemas (`api_v1`, `api_v2`) let old and new clients coexist. Tools such as PostgREST generate an
HTTP API directly from such a schema. Costs: every view is another object to migrate, and the dependency rules in the
next section make some table changes harder.

### 1.9 Dependencies: altering tables under views

PostgreSQL records which columns a view uses (`pg_depend`), and protects them:

```sql
ALTER TABLE customers DROP COLUMN email;
ALTER TABLE customers ALTER COLUMN name TYPE varchar(200);
```

```text
ERROR:  cannot drop column email of table customers because other objects depend on it
DETAIL:  view customer_contacts depends on column email of table customers
view it_customers depends on column email of table customers
view it_customers_sb depends on column email of table customers
view it_customers_inv depends on column email of table customers
view api.customer_orders depends on column email of table customers
HINT:  Use DROP ... CASCADE to drop the dependent objects too.
ERROR:  cannot alter type of a column used by a view or rule
DETAIL:  rule _RETURN on view order_totals depends on column "name".
```

Your options are to drop and recreate the dependent views around the change (in one transaction), or
`DROP ... CASCADE`, which silently removes every dependent view and is dangerous in production because you may not
know what depends on what. Before a migration, list the dependents:

```sql
SELECT DISTINCT dependent.relname AS view_name, a.attname AS column_used
FROM pg_depend d
JOIN pg_rewrite r       ON r.oid = d.objid
JOIN pg_class dependent ON dependent.oid = r.ev_class
JOIN pg_attribute a     ON a.attrelid = d.refobjid AND a.attnum = d.refobjsubid
WHERE d.refobjid = 'customers'::regclass
  AND dependent.oid <> 'customers'::regclass
ORDER BY 1, 2;
```

```text
     view_name     | column_used 
-------------------+-------------
 customer_contacts | customer_id
 customer_contacts | email
 customer_contacts | name
 customer_orders   | customer_id
 customer_orders   | email
 it_customers      | country
 it_customers      | customer_id
 it_customers      | email
 it_customers      | name
 it_customers_inv  | country
 it_customers_inv  | customer_id
 it_customers_inv  | email
 it_customers_inv  | name
 it_customers_sb   | country
 it_customers_sb   | customer_id
 it_customers_sb   | email
 it_customers_sb   | name
 order_totals      | customer_id
 order_totals      | name
(19 rows)
```

Some changes are safe: adding a column to a table, renaming a column (views follow, because they store column numbers,
not names), and renaming the table itself. Note in the output below that the view keeps its *own* column name `email`
by adding an alias:

```sql
BEGIN;
ALTER TABLE customers RENAME COLUMN email TO email_address;
SELECT pg_get_viewdef('it_customers'::regclass);
ROLLBACK;
```

```text
BEGIN
ALTER TABLE
          pg_get_viewdef           
-----------------------------------
  SELECT customer_id,             +
     name,                        +
     email_address AS email       +
    FROM customers                +
   WHERE (country = 'IT'::bpchar);
(1 row)

ROLLBACK
```

A related trap: `SELECT *` in a view is expanded *when the view is created*. Columns added to the table later do
not appear in the view until you recreate it.

```sql
CREATE TABLE note (id int PRIMARY KEY, body text);
CREATE VIEW note_all AS SELECT * FROM note;
ALTER TABLE note ADD COLUMN author text;
\d note_all
```

```text
CREATE TABLE
CREATE VIEW
ALTER TABLE
              View "public.note_all"
 Column |  Type   | Collation | Nullable | Default 
--------+---------+-----------+----------+---------
 id     | integer |           |          | 
 body   | text    |           |          | 
```

MySQL and MariaDB do not track these dependencies at all. Dropping a column used by a view succeeds, and the view
breaks at query time:

MySQL 8.4:

```sql
CREATE TABLE note (id INT PRIMARY KEY, body TEXT, author TEXT);
CREATE VIEW note_v AS SELECT id, author FROM note;
ALTER TABLE note DROP COLUMN author;
SELECT * FROM note_v;
CHECK TABLE note_v;
```

```text
ERROR 1356 (HY000) at line 4: View 'g12.note_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
+------------+-------+----------+------------------------------------------------------------------------------------------------------------------------------+
| Table      | Op    | Msg_type | Msg_text                                                                                                                     |
+------------+-------+----------+------------------------------------------------------------------------------------------------------------------------------+
| g12.note_v | check | Error    | View 'g12.note_v' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them |
| g12.note_v | check | error    | Corrupt                                                                                                                      |
+------------+-------+----------+------------------------------------------------------------------------------------------------------------------------------+
```

SQLite stores views as SQL text and resolves them when used, but its `ALTER TABLE` re-parses the whole schema
afterwards: `RENAME COLUMN` (3.25+) rewrites references inside views and triggers, and `DROP COLUMN` (3.35+) fails if
a view or trigger would break:

SQLite 3.55:

```sql
CREATE TABLE note (id INTEGER PRIMARY KEY, body TEXT, author TEXT);
CREATE VIEW note_v AS SELECT id, author FROM note;
ALTER TABLE note DROP COLUMN author;
ALTER TABLE note RENAME COLUMN author TO written_by;
SELECT sql FROM sqlite_schema WHERE name = 'note_v';
```

```text
Error near line 3: error in view note_v after drop column: no such column: author
╭───────────────────────────────────────────────────────╮
│                          sql                          │
╞═══════════════════════════════════════════════════════╡
│ CREATE VIEW note_v AS SELECT id, written_by FROM note │
╰───────────────────────────────────────────────────────╯
```

### 1.10 Views in MySQL, MariaDB and SQLite

| Feature | PostgreSQL 19 | MySQL 8.4 / MariaDB 11.4 | SQLite 3.55 |
|---|---|---|---|
| Updatable views | Single-table views automatically; anything via `INSTEAD OF` triggers | Single- and some multi-table join views (one base table per statement) | Never (only through `INSTEAD OF` triggers) |
| `WITH CHECK OPTION` | Yes, LOCAL / CASCADED | Yes, LOCAL / CASCADED | No |
| Security context | Owner by default; `security_invoker`, `security_barrier` | `SQL SECURITY DEFINER` (default) or `INVOKER`, plus `DEFINER =` | None |
| Execution strategy | Always inlined (rewritten) | `ALGORITHM = MERGE` (inline) or `TEMPTABLE` (materialize per query) or `UNDEFINED` | Inlined (flattened) when possible |
| Column dependencies tracked | Yes | No | Partly (rename/drop column) |
| Materialized views | Yes | No (use summary tables) | No (use summary tables) |
| `CREATE OR REPLACE VIEW` | Same columns, may append | Arbitrary change | No (`DROP VIEW` then `CREATE VIEW`) |
| Temporary views | `CREATE TEMP VIEW` | No | `CREATE TEMP VIEW` |

MySQL's `ALGORITHM` clause deserves a note: a view containing aggregates, `DISTINCT`, `UNION`, `LIMIT` or subqueries
in the select list cannot be merged, so MySQL materializes it into an internal temporary table *each time it is
queried*, and outer filters are not pushed into it (MySQL 8.0.22+ can push some conditions into derived tables, but not
in every case). Such a view is also not updatable.

MySQL 8.4:

```sql
CREATE ALGORITHM = MERGE SQL SECURITY INVOKER VIEW active_products AS
SELECT product_id, sku, name, price, stock FROM products WHERE NOT discontinued
WITH CHECK OPTION;

CREATE ALGORITHM = MERGE VIEW order_totals AS
SELECT order_id, SUM(quantity * unit_price) AS total FROM order_items GROUP BY order_id;

SELECT TABLE_NAME, IS_UPDATABLE, SECURITY_TYPE, CHECK_OPTION
FROM information_schema.VIEWS WHERE TABLE_SCHEMA = 'g12' ORDER BY TABLE_NAME;
```

```text
Warning (Code 1354): View merge algorithm can't be used here for now (assumed undefined algorithm)
+-----------------+--------------+---------------+--------------+
| TABLE_NAME      | IS_UPDATABLE | SECURITY_TYPE | CHECK_OPTION |
+-----------------+--------------+---------------+--------------+
| active_products | YES          | INVOKER       | CASCADED     |
| note_v          | YES          | DEFINER       | NONE         |
| order_totals    | NO           | DEFINER       | NONE         |
+-----------------+--------------+---------------+--------------+
```

The warning says MySQL ignored the requested `MERGE` and fell back to `UNDEFINED` (which for an aggregating view means
`TEMPTABLE`). In SQLite, a view can be the target of `INSERT`/`UPDATE`/`DELETE` only through an `INSTEAD OF` trigger:

SQLite 3.55:

```sql
CREATE VIEW active_products AS
SELECT product_id, sku, name, price FROM products WHERE NOT discontinued;
UPDATE active_products SET price = 1 WHERE sku = 'ACC-001';
```

```text
Parse error near line 3: cannot modify active_products because it is a view
```

## 2. Materialized views

A materialized view stores the result of its query in a real table-like relation. Reading it is as fast as reading a
table and it can have its own indexes; the price is that it is a snapshot, current only as of the last
`REFRESH MATERIALIZED VIEW`. It suits expensive aggregations that many readers need and that may be minutes or hours
old: dashboards, reports, search denormalizations.

### 2.1 Creating and refreshing

```sql
CREATE MATERIALIZED VIEW product_sales AS
SELECT p.product_id,
       p.sku,
       p.name,
       coalesce(sum(oi.quantity), 0)                  AS units_sold,
       coalesce(sum(oi.quantity * oi.unit_price), 0)  AS revenue
FROM products p
LEFT JOIN (order_items oi
           JOIN orders o ON o.order_id = oi.order_id AND o.status <> 'cancelled')
       ON oi.product_id = p.product_id
GROUP BY p.product_id;

SELECT sku, name, units_sold, revenue FROM product_sales ORDER BY revenue DESC LIMIT 5;
```

```text
SELECT 15
   sku   |            name             | units_sold | revenue 
---------+-----------------------------+------------+---------
 LAP-001 | UltraBook 14                |          3 | 3847.00
 LAP-002 | ProBook 16                  |          1 | 2199.00
 KIT-001 | Espresso Machine            |          2 |  798.00
 AUD-001 | Noise-Cancelling Headphones |          3 |  737.00
 LAP-003 | StudentBook 13              |          1 |  649.00
(5 rows)
```

The data does not follow the base tables until you refresh:

```sql
BEGIN;
INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES (9, 2, 1, 2199.00);
SELECT sku, units_sold, revenue FROM product_sales WHERE sku = 'LAP-002';
REFRESH MATERIALIZED VIEW product_sales;
SELECT sku, units_sold, revenue FROM product_sales WHERE sku = 'LAP-002';
ROLLBACK;
SELECT sku, units_sold, revenue FROM product_sales WHERE sku = 'LAP-002';
```

```text
BEGIN
INSERT 0 1
   sku   | units_sold | revenue 
---------+------------+---------
 LAP-002 |          1 | 2199.00
(1 row)

REFRESH MATERIALIZED VIEW
   sku   | units_sold | revenue 
---------+------------+---------
 LAP-002 |          2 | 4398.00
(1 row)

ROLLBACK
   sku   | units_sold | revenue 
---------+------------+---------
 LAP-002 |          1 | 2199.00
(1 row)
```

`REFRESH` runs the defining query again and replaces the contents completely; there is no built-in incremental
refresh in PostgreSQL (extensions such as `pg_ivm` add one). `REFRESH` is transactional: because it ran inside the
rolled-back transaction, the materialized view is back to its old contents too.

`WITH NO DATA` creates the materialized view empty and unscannable, useful in migrations where you want to defer the
expensive first fill:

```sql
CREATE MATERIALIZED VIEW monthly_revenue AS
SELECT date_trunc('month', o.ordered_at)::date AS month,
       sum(oi.quantity * oi.unit_price)       AS revenue
FROM orders o JOIN order_items oi USING (order_id)
WHERE o.status <> 'cancelled'
GROUP BY 1
WITH NO DATA;

SELECT * FROM monthly_revenue;
REFRESH MATERIALIZED VIEW monthly_revenue;
SELECT * FROM monthly_revenue ORDER BY month LIMIT 4;
```

```text
CREATE MATERIALIZED VIEW
ERROR:  materialized view "monthly_revenue" has not been populated
HINT:  Use the REFRESH MATERIALIZED VIEW command.
REFRESH MATERIALIZED VIEW
   month    | revenue 
------------+---------
 2026-01-01 | 1463.87
 2026-02-01 |  180.00
 2026-03-01 |  809.50
 2026-04-01 | 1662.80
(4 rows)
```

### 2.2 REFRESH ... CONCURRENTLY and the unique index

A plain `REFRESH` takes an `ACCESS EXCLUSIVE` lock on the materialized view for its whole duration: readers block
until it finishes. `REFRESH MATERIALIZED VIEW CONCURRENTLY` instead builds the new result in a temporary table, diffs
it against the current contents and applies only the changed rows with ordinary `INSERT`/`UPDATE`/`DELETE`, holding a
lock (`EXCLUSIVE`) that still allows `SELECT`. To diff rows it needs a way to identify them, so it requires at least
one **unique index on plain columns, without a `WHERE` clause**:

```sql
REFRESH MATERIALIZED VIEW CONCURRENTLY product_sales;
CREATE UNIQUE INDEX product_sales_pk ON product_sales (product_id);
REFRESH MATERIALIZED VIEW CONCURRENTLY product_sales;
```

```text
ERROR:  cannot refresh materialized view "public.product_sales" concurrently
HINT:  Create a unique index with no WHERE clause on one or more columns of the materialized view.
CREATE INDEX
REFRESH MATERIALIZED VIEW
```

Trade-offs between the two forms:

| | `REFRESH` | `REFRESH ... CONCURRENTLY` |
|---|---|---|
| Readers during refresh | Blocked | Not blocked |
| Requirement | None | A unique index on column(s), no predicate; the view must already be populated |
| Cost | Rewrites the whole relation (compact, no bloat) | Full query plus a diff; changed rows produce dead tuples (vacuum needed) |
| Best when | Most rows change, or nobody reads during the refresh | Few rows change and readers must not wait |

Two concurrent refreshes of the same view never run in parallel: the second waits for the first. The locks
involved are covered in [Transactions, concurrency and locking](11-transactions-concurrency-and-locking.md).

Indexes on a materialized view are ordinary indexes and are rebuilt or maintained by the refresh. You can index any
column the readers filter on:

```sql
CREATE INDEX ON product_sales (revenue DESC);
\d product_sales
```

```text
CREATE INDEX
       Materialized view "public.product_sales"
   Column   |  Type   | Collation | Nullable | Default 
------------+---------+-----------+----------+---------
 product_id | integer |           |          | 
 sku        | text    |           |          | 
 name       | text    |           |          | 
 units_sold | bigint  |           |          | 
 revenue    | numeric |           |          | 
Indexes:
    "product_sales_pk" UNIQUE, btree (product_id)
    "product_sales_revenue_idx" btree (revenue DESC)
```

### 2.3 Scheduling refreshes

PostgreSQL has no built-in scheduler. The usual options:

- **cron or a systemd timer** running `psql -c 'REFRESH MATERIALIZED VIEW CONCURRENTLY product_sales'`.
- **The `pg_cron` extension** (not part of core; available on most managed services), which runs jobs inside the
  database:

  ```sql
  -- PostgreSQL with the pg_cron extension (not run: pg_cron is not installed here)
  SELECT cron.schedule('refresh-product-sales', '*/15 * * * *',
                       'REFRESH MATERIALIZED VIEW CONCURRENTLY product_sales');
  ```

- **Refresh on demand** from the application after the writes that matter (for example at the end of a nightly
  import), or from a procedure (section 6).

Refreshing from a trigger on every base-table change is almost always wrong: each write would re-run the full query.
If you need always-current aggregates, maintain a summary table incrementally instead (next subsection, and
section 7.6).

To know how stale a materialized view is, record the refresh time yourself; PostgreSQL does not expose it. A tiny
wrapper function is enough:

```sql
CREATE TABLE matview_refresh_log (
    matview      regclass PRIMARY KEY,
    refreshed_at timestamptz NOT NULL
);

CREATE PROCEDURE refresh_matview(mv regclass)
LANGUAGE plpgsql AS $$
BEGIN
  EXECUTE format('REFRESH MATERIALIZED VIEW CONCURRENTLY %s', mv);
  INSERT INTO matview_refresh_log VALUES (mv, clock_timestamp())
  ON CONFLICT (matview) DO UPDATE SET refreshed_at = EXCLUDED.refreshed_at;
END $$;

CALL refresh_matview('product_sales');
SELECT matview, refreshed_at FROM matview_refresh_log;
```

```text
CREATE TABLE
CREATE PROCEDURE
CALL
    matview    |         refreshed_at          
---------------+-------------------------------
 product_sales | 2026-12-13 21:57:17.653597+00
(1 row)
```

(The timestamp will differ for you. `%s` with a `regclass` argument prints a correctly quoted, schema-qualified-if-needed
name; dynamic SQL is explained in section 4.11.)

### 2.4 Alternatives in MySQL, MariaDB and SQLite: summary tables

MySQL, MariaDB and SQLite have no materialized views. The equivalent is a **summary table** that you either rebuild
periodically (like `REFRESH`) or keep current with triggers (an incrementally maintained materialized view). The
rebuild variant in MySQL, scheduled with the built-in event scheduler:

MySQL 8.4:

```sql
CREATE TABLE product_sales (
  product_id INT PRIMARY KEY,
  units_sold INT NOT NULL,
  revenue    DECIMAL(12,2) NOT NULL
);

DELIMITER //
CREATE PROCEDURE refresh_product_sales()
BEGIN
  -- Rebuild inside one transaction so readers see either the old or the new contents.
  START TRANSACTION;
  DELETE FROM product_sales;
  INSERT INTO product_sales (product_id, units_sold, revenue)
  SELECT oi.product_id, SUM(oi.quantity), SUM(oi.quantity * oi.unit_price)
  FROM order_items oi JOIN orders o ON o.order_id = oi.order_id
  WHERE o.status <> 'cancelled'
  GROUP BY oi.product_id;
  COMMIT;
END //
DELIMITER ;

CALL refresh_product_sales();

-- Requires event_scheduler = ON (the default in MySQL 8.4; OFF by default in MariaDB).
CREATE EVENT ev_refresh_product_sales
  ON SCHEDULE EVERY 15 MINUTE
  DO CALL refresh_product_sales();

SELECT * FROM product_sales ORDER BY revenue DESC LIMIT 3;
SELECT EVENT_NAME, INTERVAL_VALUE, INTERVAL_FIELD, STATUS FROM information_schema.EVENTS;
```

```text
+------------+------------+---------+
| product_id | units_sold | revenue |
+------------+------------+---------+
|          1 |          3 | 3847.00 |
|          2 |          1 | 2199.00 |
|          9 |          2 |  798.00 |
+------------+------------+---------+
+--------------------------+----------------+----------------+---------+
| EVENT_NAME               | INTERVAL_VALUE | INTERVAL_FIELD | STATUS  |
+--------------------------+----------------+----------------+---------+
| ev_refresh_product_sales | 15             | MINUTE         | ENABLED |
+--------------------------+----------------+----------------+---------+
```

The trigger-maintained variant keeps the summary exact at every commit, at the cost of extra work (and row-lock
contention on hot summary rows) in every write transaction. Here it is in SQLite, counting units per product:

SQLite 3.55:

```sql
CREATE TABLE product_units (product_id INTEGER PRIMARY KEY, units INTEGER NOT NULL);
INSERT INTO product_units SELECT product_id, SUM(quantity) FROM order_items GROUP BY product_id;

CREATE TRIGGER oi_units_ins AFTER INSERT ON order_items
BEGIN
  INSERT INTO product_units (product_id, units) VALUES (NEW.product_id, NEW.quantity)
  ON CONFLICT (product_id) DO UPDATE SET units = units + excluded.units;
END;

CREATE TRIGGER oi_units_del AFTER DELETE ON order_items
BEGIN
  UPDATE product_units SET units = units - OLD.quantity WHERE product_id = OLD.product_id;
END;

CREATE TRIGGER oi_units_upd AFTER UPDATE OF quantity, product_id ON order_items
BEGIN
  UPDATE product_units SET units = units - OLD.quantity WHERE product_id = OLD.product_id;
  INSERT INTO product_units (product_id, units) VALUES (NEW.product_id, NEW.quantity)
  ON CONFLICT (product_id) DO UPDATE SET units = units + excluded.units;
END;

BEGIN;
INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES (9, 2, 3, 2199.00);
UPDATE order_items SET quantity = 5 WHERE order_id = 1 AND product_id = 4;
SELECT product_id, units FROM product_units WHERE product_id IN (2, 4);
SELECT product_id, SUM(quantity) AS check_units FROM order_items WHERE product_id IN (2, 4) GROUP BY product_id;
ROLLBACK;
```

```text
╭────────────┬───────╮
│ product_id │ units │
╞════════════╪═══════╡
│          2 │     5 │
│          4 │     7 │
╰────────────┴───────╯
╭────────────┬─────────────╮
│ product_id │ check_units │
╞════════════╪═════════════╡
│          2 │           5 │
│          4 │           7 │
╰────────────┴─────────────╯
```

The same pattern in PostgreSQL, with statement-level triggers and transition tables so that a 10,000-row insert
updates each counter once instead of 10,000 times, is in section 7.9.

## 3. SQL functions

A function packages a computation under a name, takes arguments, and returns a value, a row, or a set of rows.
PostgreSQL functions can be written in several *languages*: `sql`, `plpgsql`, `c` (built-in), and loadable ones such
as `plpython3u` or `plperl`. This section covers `LANGUAGE sql`, the simplest and often the fastest, because the
planner can inline it.

### 3.1 Scalar SQL functions

The body of a classic SQL function is a string (usually dollar-quoted, `$$ ... $$`, so that single quotes inside need
no escaping) containing one or more SQL statements; the result of the last one is returned.

```sql
CREATE FUNCTION order_total(p_order_id integer)
RETURNS numeric
LANGUAGE sql
STABLE
AS $$
  SELECT coalesce(sum(quantity * unit_price), 0)
  FROM order_items
  WHERE order_id = p_order_id
$$;

SELECT order_id, status, order_total(order_id) AS total
FROM orders
WHERE customer_id = 1
ORDER BY order_id;
```

```text
CREATE FUNCTION
 order_id |  status   |  total  
----------+-----------+---------
        1 | delivered | 1328.90
        3 | delivered |  180.00
       10 | delivered |   39.99
       18 | pending   | 1388.00
(4 rows)
```

Arguments can be referenced by name (`p_order_id`) or by position (`$1`). Prefixing argument names (`p_`) avoids
clashes with column names; in a SQL function a column name wins over an argument name when both are visible, so an
argument called `order_id` would silently be shadowed by the column. You can always disambiguate by qualifying with
the function name: `order_total.order_id`.

`STABLE` is a volatility label (section 5.1): it promises the function does not modify the database and returns the
same result for the same arguments within one statement.

A pure computation without table access is `IMMUTABLE`:

```sql
CREATE FUNCTION price_with_vat(price numeric, rate numeric DEFAULT 0.22)
RETURNS numeric
LANGUAGE sql
IMMUTABLE
PARALLEL SAFE
RETURN round(price * (1 + rate), 2);

SELECT sku, price, price_with_vat(price) AS gross_it, price_with_vat(price, 0.19) AS gross_de
FROM products WHERE category_id = 4 ORDER BY sku;
```

```text
CREATE FUNCTION
   sku   | price | gross_it | gross_de 
---------+-------+----------+----------
 ACC-001 | 29.90 |    36.48 |    35.58
 ACC-002 | 89.00 |   108.58 |   105.91
 ACC-003 | 45.50 |    55.51 |    54.15
(3 rows)
```

That function uses the **SQL-standard body**: `RETURN expression` without quotes. It is explained in section 3.3.

### 3.2 Functions returning rows and sets

A function can return a composite row (`RETURNS products` returns one row of the table's type), a set
(`RETURNS SETOF ...`), or a table with declared columns (`RETURNS TABLE (...)`, which is shorthand for `SETOF` a row of
OUT parameters):

```sql
CREATE FUNCTION products_in_category(p_category text)
RETURNS SETOF products
LANGUAGE sql STABLE
AS $$
  SELECT p.*
  FROM products p JOIN categories c USING (category_id)
  WHERE c.name = p_category
  ORDER BY p.price
$$;

SELECT sku, name, price FROM products_in_category('Audio');
```

```text
CREATE FUNCTION
   sku   |            name             | price  
---------+-----------------------------+--------
 AUD-002 | Bluetooth Speaker           |  79.00
 AUD-001 | Noise-Cancelling Headphones | 249.00
(2 rows)
```

```sql
CREATE FUNCTION customer_summary(p_country char(2))
RETURNS TABLE (customer_id integer, name text, orders bigint, spent numeric)
LANGUAGE sql STABLE
AS $$
  SELECT c.customer_id, c.name, count(DISTINCT o.order_id), coalesce(sum(oi.quantity * oi.unit_price), 0)
  FROM customers c
  LEFT JOIN orders o       ON o.customer_id = c.customer_id AND o.status <> 'cancelled'
  LEFT JOIN order_items oi ON oi.order_id = o.order_id
  WHERE c.country = p_country
  GROUP BY c.customer_id
$$;

SELECT * FROM customer_summary('IT') ORDER BY spent DESC;
```

```text
CREATE FUNCTION
 customer_id |      name      | orders |  spent  
-------------+----------------+--------+---------
           2 | Bruno Rossi    |      3 | 1728.27
           3 | Chiara Bianchi |      1 |  649.00
(2 rows)
```

Set-returning functions are used in `FROM` like a table. Combined with `LATERAL` (implicit for functions in `FROM`),
they can be called once per row of another table:

```sql
SELECT c.country, s.name, s.spent
FROM (SELECT DISTINCT country FROM customers WHERE country IN ('IT', 'FR', 'GB')) c,
     customer_summary(c.country) s
ORDER BY c.country, s.spent DESC;
```

```text
 country |      name      |  spent  
---------+----------------+---------
 FR      | Alice Martin   | 2936.89
 GB      | David Smith    | 2580.50
 IT      | Bruno Rossi    | 1728.27
 IT      | Chiara Bianchi |  649.00
(4 rows)
```

A function returning a single composite value can be expanded with `(f(...)).*` or, better, called in `FROM`, which
evaluates it once rather than once per output column:

```sql
CREATE FUNCTION most_expensive_product() RETURNS products
LANGUAGE sql STABLE
AS $$ SELECT * FROM products ORDER BY price DESC LIMIT 1 $$;

SELECT sku, name, price FROM most_expensive_product();
```

```text
CREATE FUNCTION
   sku   |    name    |  price  
---------+------------+---------
 LAP-002 | ProBook 16 | 2199.00
(1 row)
```

### 3.3 SQL-standard function bodies: RETURN and BEGIN ATOMIC

Since PostgreSQL 14, a `LANGUAGE sql` function can have a body written in SQL itself rather than in a string:
`RETURN expr` for a single expression, or `BEGIN ATOMIC ... END` for a list of statements. This is the syntax of the
SQL standard (SQL/PSM).

```sql
CREATE FUNCTION customer_order_count(p_customer_id integer)
RETURNS bigint
LANGUAGE sql STABLE
BEGIN ATOMIC
  SELECT count(*) FROM orders WHERE customer_id = p_customer_id;
END;

SELECT name, customer_order_count(customer_id) AS orders
FROM customers WHERE country = 'IT' ORDER BY name;
```

```text
CREATE FUNCTION
      name      | orders 
----------------+--------
 Bruno Rossi    |      3
 Chiara Bianchi |      2
(2 rows)
```

The difference from a string body is significant:

| | String body (`AS $$ ... $$`) | SQL-standard body (`RETURN` / `BEGIN ATOMIC`) |
|---|---|---|
| Parsed | When called (syntax checked at creation) | Once, at creation; stored as a parse tree |
| Dependencies on tables/columns | Not tracked; dropping a used column breaks the function at call time | Tracked in `pg_depend`, like a view |
| `search_path` at call time | Affects name resolution inside the body | Irrelevant: names were resolved at creation |
| Can reference objects created later | Yes (with `check_function_bodies = off`) | No |
| Polymorphic arguments (`anyelement`) | Yes | No |
| Portable to other languages | Only to other `LANGUAGE sql` | It is the SQL standard syntax |

Dependency tracking in action: the `customers` table cannot lose a column that a standard-body function uses, while
the string-body function is silently broken until someone calls it:

```sql
CREATE TABLE gadget (id int PRIMARY KEY, label text, weight_g int);
INSERT INTO gadget VALUES (1, 'clip', 5);

CREATE FUNCTION gadget_weight_std(p_id int) RETURNS int
LANGUAGE sql STABLE
RETURN (SELECT weight_g FROM gadget WHERE id = p_id);

CREATE FUNCTION gadget_weight_str(p_id int) RETURNS int
LANGUAGE sql STABLE
AS $$ SELECT weight_g FROM gadget WHERE id = p_id $$;

ALTER TABLE gadget DROP COLUMN weight_g;          -- blocked by the standard-body function

DROP FUNCTION gadget_weight_std(int);
ALTER TABLE gadget DROP COLUMN weight_g;          -- now succeeds
SELECT gadget_weight_str(1);                      -- the string-body function breaks only now
```

```text
CREATE TABLE
INSERT 0 1
CREATE FUNCTION
CREATE FUNCTION
ERROR:  cannot drop column weight_g of table gadget because other objects depend on it
DETAIL:  function gadget_weight_std(integer) depends on column weight_g of table gadget
HINT:  Use DROP ... CASCADE to drop the dependent objects too.
DROP FUNCTION
ALTER TABLE
ERROR:  column "weight_g" does not exist
LINE 1:  SELECT weight_g FROM gadget WHERE id = p_id 
                ^
QUERY:   SELECT weight_g FROM gadget WHERE id = p_id 
CONTEXT:  SQL function "gadget_weight_str" during inlining
```

### 3.4 Inlining of SQL functions

A simple SQL function can be *inlined*: the planner replaces the call with the function body, exactly as it does
with a view. Inlining lets indexes and filter push-down work through the function. For a scalar function, the
conditions are roughly: `LANGUAGE sql`, a single `SELECT` that returns one expression, not `SECURITY DEFINER`, no `SET`
clauses, not `STRICT` unless the body is provably strict, and a volatility no stricter than the body's. A
set-returning function used in `FROM` is inlined if it is a single `SELECT`, `STABLE` or `IMMUTABLE`, not `STRICT`,
not `SECURITY DEFINER`, and returns `SETOF`/`TABLE`.

`products_in_category` meets those conditions, so a filter on its result reaches the index on `products`:

```sql
EXPLAIN (COSTS OFF)
SELECT sku FROM products_in_category('Laptops') WHERE product_id = 2;
```

```text
                               QUERY PLAN                               
------------------------------------------------------------------------
 Subquery Scan on products_in_category
   ->  Sort
         Sort Key: p.price
         ->  Nested Loop
               Join Filter: (p.category_id = c.category_id)
               ->  Index Scan using products_pkey on products p
                     Index Cond: (product_id = 2)
               ->  Index Scan using categories_name_key on categories c
                     Index Cond: (name = 'Laptops'::text)
(9 rows)
```

The same body written in PL/pgSQL is opaque to the planner: it becomes a `Function Scan` that produces all the rows
first, and the filter is applied afterwards:

```sql
CREATE FUNCTION products_in_category_pl(p_category text)
RETURNS SETOF products
LANGUAGE plpgsql STABLE
AS $$
BEGIN
  RETURN QUERY
  SELECT p.* FROM products p JOIN categories c USING (category_id) WHERE c.name = p_category;
END $$;

EXPLAIN (COSTS OFF)
SELECT sku FROM products_in_category_pl('Laptops') WHERE product_id = 2;
```

```text
CREATE FUNCTION
                QUERY PLAN                
------------------------------------------
 Function Scan on products_in_category_pl
   Filter: (product_id = 2)
(2 rows)
```

The scalar `price_with_vat` is also inlined: in the verbose plan its body appears in place of the call.

```sql
EXPLAIN (VERBOSE, COSTS OFF)
SELECT price_with_vat(price) FROM products WHERE product_id = 1;
```

```text
                    QUERY PLAN                     
---------------------------------------------------
 Index Scan using products_pkey on public.products
   Output: round((price * 1.22), 2)
   Index Cond: (products.product_id = 1)
 Query Identifier: 1152239228411891017
(4 rows)
```

Rule of thumb: write small helper functions in `LANGUAGE sql` (preferably with a standard body) and keep them free of
`STRICT` and `SECURITY DEFINER` when you want them inlined; use PL/pgSQL when you need procedural control flow.

The `Query Identifier` line appears because this server computes query IDs for `pg_stat_statements`; its value will
differ on yours.

## 4. PL/pgSQL in depth

PL/pgSQL is PostgreSQL's procedural language: SQL plus variables, conditionals, loops and exception handling. It is
installed in every database by default. Each SQL statement inside a PL/pgSQL function is prepared on first execution
and its plan cached for the session, so repeated calls avoid re-parsing.

### 4.1 Block structure and DO

Every PL/pgSQL body is a block:

```text
[ <<label>> ]
[ DECLARE
    declarations ]
BEGIN
    statements
[ EXCEPTION
    WHEN condition THEN handler_statements ... ]
END [ label ];
```

Blocks nest; each inner block can have its own declarations and exception handler. To run PL/pgSQL once without
creating a function, use an anonymous code block, `DO`. It takes no arguments and returns nothing, so output goes
through `RAISE NOTICE`:

```sql
DO $$
DECLARE
  n_products integer;
  avg_price  numeric;
BEGIN
  SELECT count(*), avg(price) INTO n_products, avg_price FROM products WHERE NOT discontinued;
  RAISE NOTICE '% active products, average price %', n_products, round(avg_price, 2);
END
$$;
```

```text
NOTICE:  14 active products, average price 331.28
DO
```

### 4.2 Variables and types: %TYPE, %ROWTYPE, record

Variables are declared in `DECLARE` with a type and an optional default (`:=`, `=` or `DEFAULT`); `CONSTANT` makes
them read-only and `NOT NULL` requires a non-null default. Uninitialised variables are NULL.

`%TYPE` copies the type of a column or another variable, so the code follows schema changes (if `products.price`
becomes `numeric(12,2)`, the variable follows). `%ROWTYPE` (or simply the table name) declares a composite variable
with the table's columns. `record` is a placeholder whose structure is set by the row assigned to it.

```sql
DO $$
DECLARE
  v_sku     products.sku%TYPE   := 'AUD-001';
  v_price   products.price%TYPE;
  v_product products%ROWTYPE;
  v_rec     record;
  c_vat     CONSTANT numeric    := 0.22;
  v_count   integer NOT NULL    := 0;
BEGIN
  SELECT * INTO v_product FROM products WHERE sku = v_sku;
  v_price := v_product.price;
  RAISE NOTICE '% costs % (% with VAT), attributes: %',
               v_product.name, v_price, round(v_price * (1 + c_vat), 2), v_product.attributes;

  SELECT c.name AS category, count(*) AS n INTO v_rec
  FROM products p JOIN categories c USING (category_id)
  WHERE p.category_id = v_product.category_id
  GROUP BY c.name;
  RAISE NOTICE 'category %, % products', v_rec.category, v_rec.n;

  v_count := v_count + 1;
END
$$;
```

```text
NOTICE:  Noise-Cancelling Headphones costs 249.00 (303.78 with VAT), attributes: {"brand": "Sonora", "wireless": true}
NOTICE:  category Audio, 2 products
DO
```

Assigning to a `CONSTANT` or a `NOT NULL` variable with NULL is an error:

```sql
DO $$
DECLARE
  c_rate CONSTANT numeric := 0.22;
BEGIN
  c_rate := 0.10;
END $$;
```

```text
ERROR:  variable "c_rate" is declared CONSTANT
LINE 5:   c_rate := 0.10;
          ^
```

The error is raised at compile time (when the function or block is first parsed), not when the line runs.

### 4.3 SELECT INTO, STRICT and FOUND

`SELECT ... INTO var` takes the *first* row of the result and silently ignores the rest; if there is no row, the
variables are set to NULL. The special variable `FOUND` tells you whether a row came back. With `INTO STRICT`, exactly
one row is required: zero rows raise `NO_DATA_FOUND`, more than one raise `TOO_MANY_ROWS`. Use `STRICT` whenever "more
than one row" would mean a bug.

```sql
DO $$
DECLARE
  v_name text;
BEGIN
  SELECT name INTO v_name FROM customers WHERE country = 'XX';
  RAISE NOTICE 'no match: name = %, FOUND = %', v_name, FOUND;

  SELECT name INTO v_name FROM customers WHERE country = 'IT';      -- two rows: takes one silently
  RAISE NOTICE 'two matches, non-strict: name = %, FOUND = %', v_name, FOUND;

  SELECT name INTO STRICT v_name FROM customers WHERE country = 'IT';
END $$;
```

```text
NOTICE:  no match: name = <NULL>, FOUND = f
NOTICE:  two matches, non-strict: name = Bruno Rossi, FOUND = t
ERROR:  query returned more than one row
HINT:  Make sure the query returns a single row, or use LIMIT 1.
CONTEXT:  PL/pgSQL function inline_code_block line 11 at SQL statement
```

Note that without `ORDER BY`, *which* row non-strict `INTO` picks is unspecified.

After `INSERT`, `UPDATE`, `DELETE` and `MERGE`, `FOUND` is true if at least one row was affected, and
`GET DIAGNOSTICS` returns the exact count. `RETURNING ... INTO` captures values from the modified row:

```sql
BEGIN;
DO $$
DECLARE
  v_rows integer;
  v_id   integer;
BEGIN
  UPDATE products SET stock = stock + 10 WHERE category_id = 4;
  GET DIAGNOSTICS v_rows = ROW_COUNT;
  RAISE NOTICE 'restocked % accessories', v_rows;

  INSERT INTO customers (name, email, country) VALUES ('Kai Tanaka', 'kai@example.com', 'JP')
  RETURNING customer_id INTO v_id;
  RAISE NOTICE 'new customer id %', v_id;

  DELETE FROM orders WHERE order_id = 999;
  IF NOT FOUND THEN
    RAISE NOTICE 'order 999 did not exist';
  END IF;
END $$;
ROLLBACK;
```

```text
BEGIN
NOTICE:  restocked 3 accessories
NOTICE:  new customer id 11
NOTICE:  order 999 did not exist
DO
ROLLBACK
```

### 4.4 Conditionals: IF and CASE

`IF ... THEN ... ELSIF ... ELSE ... END IF` works like everywhere else, with one SQL-specific rule: a condition that
evaluates to NULL counts as false. The PL/pgSQL `CASE` *statement* (as opposed to the SQL `CASE` expression) raises
`CASE_NOT_FOUND` if no branch matches and there is no `ELSE`.

```sql
CREATE FUNCTION stock_level(p_stock integer) RETURNS text
LANGUAGE plpgsql IMMUTABLE AS $$
BEGIN
  IF p_stock IS NULL THEN
    RETURN 'unknown';
  ELSIF p_stock = 0 THEN
    RETURN 'out of stock';
  ELSIF p_stock < 10 THEN
    RETURN 'low';
  ELSE
    RETURN 'ok';
  END IF;
END $$;

CREATE FUNCTION shipping_class(p_category_id integer) RETURNS text
LANGUAGE plpgsql IMMUTABLE AS $$
BEGIN
  CASE p_category_id
    WHEN 3, 7 THEN RETURN 'bulky';
    WHEN 4, 5, 8 THEN RETURN 'parcel';
  END CASE;                      -- no ELSE: an unmatched value raises CASE_NOT_FOUND
END $$;

SELECT sku, stock, stock_level(stock), shipping_class(category_id)
FROM products WHERE sku IN ('LAP-002', 'LAP-003', 'ACC-001', 'KIT-002') ORDER BY sku;

SELECT shipping_class(6);
```

```text
CREATE FUNCTION
CREATE FUNCTION
   sku   | stock | stock_level  | shipping_class 
---------+-------+--------------+----------------
 ACC-001 |   150 | ok           | parcel
 KIT-002 |    30 | ok           | bulky
 LAP-002 |     5 | low          | bulky
 LAP-003 |     0 | out of stock | bulky
(4 rows)

ERROR:  case not found
HINT:  CASE statement is missing ELSE part.
CONTEXT:  PL/pgSQL function shipping_class(integer) line 3 at CASE
```

### 4.5 Loops

PL/pgSQL has an unconditional `LOOP` (left with `EXIT` or `RETURN`), `WHILE`, integer `FOR`, `FOR` over a query,
and `FOREACH` over an array. `EXIT [label] [WHEN cond]` leaves a loop, `CONTINUE [label] [WHEN cond]` starts the next
iteration; labels let you leave an outer loop from an inner one.

```sql
DO $$
DECLARE
  i       integer := 0;
  total   numeric := 0;
  r       record;
  skus    text[] := ARRAY['ACC-001', 'ACC-002', 'NOPE-1'];
  s       text;
BEGIN
  -- Plain LOOP with EXIT WHEN
  LOOP
    i := i + 1;
    EXIT WHEN i > 3;
  END LOOP;
  RAISE NOTICE 'LOOP ended with i = %', i;

  -- WHILE
  WHILE total < 100 LOOP
    total := total + 30;
  END LOOP;
  RAISE NOTICE 'WHILE ended with total = %', total;

  -- Integer FOR, with REVERSE and BY
  FOR i IN REVERSE 10..1 BY 4 LOOP
    RAISE NOTICE 'countdown %', i;
  END LOOP;

  -- FOR over a query: r takes each row in turn
  FOR r IN SELECT name, price FROM products WHERE category_id = 5 ORDER BY price LOOP
    RAISE NOTICE 'audio: % at %', r.name, r.price;
  END LOOP;

  -- FOREACH over an array, with CONTINUE
  FOREACH s IN ARRAY skus LOOP
    CONTINUE WHEN NOT EXISTS (SELECT 1 FROM products WHERE sku = s);
    RAISE NOTICE 'sku % exists', s;
  END LOOP;
END $$;
```

```text
NOTICE:  LOOP ended with i = 4
NOTICE:  WHILE ended with total = 120
NOTICE:  countdown 10
NOTICE:  countdown 6
NOTICE:  countdown 2
NOTICE:  audio: Bluetooth Speaker at 79.00
NOTICE:  audio: Noise-Cancelling Headphones at 249.00
NOTICE:  sku ACC-001 exists
NOTICE:  sku ACC-002 exists
DO
```

Nested loops with a label:

```sql
DO $$
DECLARE
  c record;
  p record;
BEGIN
  <<categories_loop>>
  FOR c IN SELECT category_id, name FROM categories WHERE parent_id = 2 ORDER BY category_id LOOP
    FOR p IN SELECT name, price FROM products WHERE category_id = c.category_id ORDER BY price DESC LOOP
      RAISE NOTICE '% / % (%)', c.name, p.name, p.price;
      EXIT categories_loop WHEN p.price < 50;     -- leaves both loops
    END LOOP;
  END LOOP categories_loop;
END $$;
```

```text
NOTICE:  Laptops / ProBook 16 (2199.00)
NOTICE:  Laptops / UltraBook 14 (1299.00)
NOTICE:  Laptops / StudentBook 13 (649.00)
NOTICE:  Accessories / Mechanical Keyboard (89.00)
NOTICE:  Accessories / USB-C Hub (45.50)
DO
```

A `FOR r IN query` loop fetches rows through an implicit cursor in batches, so it does not load the whole result into
memory. Still, a row-by-row loop that issues one `UPDATE` per row is typically one or two orders of magnitude slower
than a single set-based statement. Reach for a loop only when the per-row logic really cannot be expressed in SQL.

### 4.6 Returning sets: RETURN NEXT and RETURN QUERY

A PL/pgSQL function declared `RETURNS SETOF type` or `RETURNS TABLE (...)` builds its result incrementally:

- `RETURN NEXT expr` (or plain `RETURN NEXT` with OUT/TABLE columns) appends one row;
- `RETURN QUERY query` appends all rows of a query; `RETURN QUERY EXECUTE` does the same for dynamic SQL;
- a final `RETURN` (without argument) ends the function.

The rows are accumulated in a tuplestore (spilling to disk above `work_mem`) and returned when the function finishes,
so a set-returning PL/pgSQL function never streams.

In a `RETURNS TABLE` function the output columns are variables in scope. A classic pitfall: they also clash with
column names in the queries inside the body. The example below avoids that with `#variable_conflict use_column`
(alternatives: qualify every column with a table alias, or name the output columns distinctly).

```sql
CREATE FUNCTION category_report(p_root integer)
RETURNS TABLE (category_id integer, category text, depth integer, products bigint, stock_value numeric)
LANGUAGE plpgsql STABLE AS $$
#variable_conflict use_column
DECLARE
  r record;
BEGIN
  FOR r IN
    WITH RECURSIVE tree AS (
      SELECT c.category_id, c.name, 0 AS depth FROM categories c WHERE c.category_id = p_root
      UNION ALL
      SELECT c.category_id, c.name, t.depth + 1
      FROM categories c JOIN tree t ON c.parent_id = t.category_id
    )
    SELECT * FROM tree ORDER BY depth, category_id
  LOOP
    category_id := r.category_id;
    category    := repeat('  ', r.depth) || r.name;
    depth       := r.depth;
    SELECT count(*), coalesce(sum(p.price * p.stock), 0)
      INTO products, stock_value
      FROM products p WHERE p.category_id = r.category_id;
    RETURN NEXT;                       -- emits the current values of the OUT columns
  END LOOP;
END $$;

SELECT * FROM category_report(1);
```

```text
CREATE FUNCTION
 category_id |    category     | depth | products | stock_value 
-------------+-----------------+-------+----------+-------------
           1 | Electronics     |     0 |        0 |           0
           2 |   Computers     |     1 |        0 |           0
           5 |   Audio         |     1 |        2 |     9385.00
           3 |     Laptops     |     2 |        3 |    26583.00
           4 |     Accessories |     2 |        3 |    13465.00
(5 rows)
```

`RETURN QUERY` is the set-based way and should be preferred when the rows come straight from a query. It can be
called several times; the results are concatenated:

```sql
CREATE FUNCTION search_catalog(p_term text)
RETURNS TABLE (kind text, label text)
LANGUAGE plpgsql STABLE AS $$
BEGIN
  RETURN QUERY SELECT 'product'::text, p.name FROM products p WHERE p.name ILIKE '%' || p_term || '%';
  RETURN QUERY SELECT 'category'::text, c.name FROM categories c WHERE c.name ILIKE '%' || p_term || '%';
  IF NOT FOUND THEN
    RAISE NOTICE 'no category matched %', p_term;
  END IF;
END $$;

SELECT * FROM search_catalog('book');
SELECT * FROM search_catalog('lamp');
```

```text
CREATE FUNCTION
   kind   |     label      
----------+----------------
 product  | UltraBook 14
 product  | ProBook 16
 product  | StudentBook 13
 category | Books
(4 rows)

NOTICE:  no category matched lamp
  kind   |   label   
---------+-----------
 product | Desk Lamp
(1 row)
```

`FOUND` after `RETURN QUERY` reflects whether *that* query returned rows. Note the casts `'product'::text`: in
`RETURN QUERY` the column types must match the declared result types exactly (an `unknown` literal or a `varchar`
where `text` is declared is an error).

### 4.7 OUT and INOUT parameters

Instead of `RETURNS TABLE`, you can declare output parameters. A function with several OUT parameters returns one
row (a record) with those columns; with `RETURNS SETOF record` it returns many.

```sql
CREATE FUNCTION price_stats(p_category_id integer,
                            OUT min_price numeric, OUT max_price numeric, OUT avg_price numeric)
LANGUAGE plpgsql STABLE AS $$
BEGIN
  SELECT min(price), max(price), round(avg(price), 2)
    INTO min_price, max_price, avg_price
    FROM products WHERE category_id = p_category_id;
END $$;

SELECT * FROM price_stats(4);
SELECT c.name, s.* FROM categories c, price_stats(c.category_id) s WHERE c.parent_id = 2;
```

```text
CREATE FUNCTION
 min_price | max_price | avg_price 
-----------+-----------+-----------
     29.90 |     89.00 |     54.80
(1 row)

    name     | min_price | max_price | avg_price 
-------------+-----------+-----------+-----------
 Laptops     |    649.00 |   2199.00 |   1382.33
 Accessories |     29.90 |     89.00 |     54.80
(2 rows)
```

`INOUT` parameters are both input and output:

```sql
CREATE FUNCTION clamp_discount(INOUT pct numeric, max_pct numeric DEFAULT 30)
LANGUAGE plpgsql IMMUTABLE AS $$
BEGIN
  pct := least(greatest(pct, 0), max_pct);
END $$;

SELECT clamp_discount(45), clamp_discount(-5), clamp_discount(12.5);
```

```text
CREATE FUNCTION
 clamp_discount | clamp_discount | clamp_discount 
----------------+----------------+----------------
             30 |              0 |           12.5
(1 row)
```

OUT parameters are not part of a function's signature for overloading and `DROP FUNCTION` purposes: only IN and
INOUT parameters identify the function (`DROP FUNCTION price_stats(integer)`).

### 4.8 Default, named and variadic arguments

Arguments can have defaults (all arguments after the first default must have defaults too). Calls can pass arguments
by position, by name with `=>`, or mixed (positional first).

```sql
CREATE FUNCTION find_products(p_max_price numeric DEFAULT NULL,
                              p_category  integer DEFAULT NULL,
                              p_in_stock  boolean DEFAULT false)
RETURNS TABLE (sku text, price numeric, stock integer)
LANGUAGE sql STABLE
BEGIN ATOMIC
  SELECT p.sku, p.price, p.stock FROM products p
  WHERE (p_max_price IS NULL OR p.price <= p_max_price)
    AND (p_category IS NULL OR p.category_id = p_category)
    AND (NOT p_in_stock OR p.stock > 0)
  ORDER BY p.sku;
END;

SELECT * FROM find_products(50, 4);                                   -- positional
SELECT * FROM find_products(p_category => 3, p_in_stock => true);     -- named, skipping p_max_price
SELECT * FROM find_products(2000, p_in_stock => true, p_category => 3); -- mixed
```

```text
CREATE FUNCTION
   sku   | price | stock 
---------+-------+-------
 ACC-001 | 29.90 |   150
 ACC-003 | 45.50 |    80
(2 rows)

   sku   |  price  | stock 
---------+---------+-------
 LAP-001 | 1299.00 |    12
 LAP-002 | 2199.00 |     5
(2 rows)

   sku   |  price  | stock 
---------+---------+-------
 LAP-001 | 1299.00 |    12
(1 row)
```

`VARIADIC` collects any number of trailing arguments of one type into an array. To pass an existing array, prefix
it with `VARIADIC` in the call:

```sql
CREATE FUNCTION skus_total(VARIADIC p_skus text[]) RETURNS numeric
LANGUAGE sql STABLE
RETURN (SELECT sum(price) FROM products WHERE sku = ANY (p_skus));

SELECT skus_total('ACC-001', 'ACC-002');
SELECT skus_total('ACC-001', 'ACC-002', 'ACC-003', 'HOM-001');
SELECT skus_total(VARIADIC ARRAY['LAP-001', 'LAP-002']);
```

```text
CREATE FUNCTION
 skus_total 
------------
     118.90
(1 row)

 skus_total 
------------
     199.40
(1 row)

 skus_total 
------------
    3498.00
(1 row)
```

### 4.9 RAISE: messages and errors

`RAISE level 'format', args` sends a message; `%` in the format is replaced by the next argument (`%%` is a literal
percent). Levels are `DEBUG`, `LOG`, `INFO`, `NOTICE`, `WARNING` and `EXCEPTION` (the default). Everything below
`EXCEPTION` is just a message and execution continues; `EXCEPTION` aborts the statement and, unless caught, the
transaction.

Whether a message reaches the client depends on `client_min_messages` (default `NOTICE`), and whether it reaches the
server log depends on `log_min_messages` (default `WARNING`). `INFO` is always sent to the client.

```sql
DO $$
BEGIN
  RAISE DEBUG   'debug: hidden at the default client_min_messages';
  RAISE LOG     'log: goes to the server log only';
  RAISE INFO    'info: always sent to the client';
  RAISE NOTICE  'notice: % of % done (75%%)', 3, 4;
  RAISE WARNING 'warning: stock is low';
END $$;

SET client_min_messages = warning;
DO $$ BEGIN RAISE NOTICE 'this notice is now suppressed'; RAISE WARNING 'but warnings pass'; END $$;
RESET client_min_messages;
```

```text
INFO:  info: always sent to the client
NOTICE:  notice: 3 of 4 done (75%)
WARNING:  warning: stock is low
DO
SET
WARNING:  but warnings pass
DO
RESET
```

`USING` attaches the standard error fields, which clients and drivers can read separately from the message text:

```sql
DO $$
DECLARE
  v_stock integer;
BEGIN
  SELECT stock INTO v_stock FROM products WHERE sku = 'LAP-003';
  IF v_stock = 0 THEN
    RAISE EXCEPTION 'product % is out of stock', 'LAP-003'
      USING ERRCODE = 'P0001',              -- raise_exception; or a custom 5-char code, or a condition name
            DETAIL  = format('requested 1, available %s', v_stock),
            HINT    = 'Choose another product or wait for a restock.';
  END IF;
END $$;
```

```text
ERROR:  product LAP-003 is out of stock
DETAIL:  requested 1, available 0
HINT:  Choose another product or wait for a restock.
CONTEXT:  PL/pgSQL function inline_code_block line 7 at RAISE
```

Custom SQLSTATE codes let callers distinguish your errors. Pick codes outside the classes PostgreSQL uses, for
example class `U0` (`ERRCODE = 'U0001'`). A condition name also works: `RAISE unique_violation USING MESSAGE = ...`.

`ASSERT condition [, message]` is a debugging aid: it raises `ASSERT_FAILURE` when the condition is false or NULL,
and can be disabled globally with `plpgsql.check_asserts = off`. Do not use it for input validation.

```sql
DO $$
BEGIN
  ASSERT (SELECT count(*) FROM orders) = 18, 'expected 18 orders';
  ASSERT (SELECT sum(stock) FROM products) < 100, 'stock total is larger than expected';
END $$;
```

```text
ERROR:  stock total is larger than expected
CONTEXT:  PL/pgSQL function inline_code_block line 4 at ASSERT
```

### 4.10 Exceptions and GET STACKED DIAGNOSTICS

An `EXCEPTION` section catches errors raised in its block. When an error is caught, **all database changes made in
the block are rolled back** (the block runs as a subtransaction), variables keep their values, and the handler runs.
Conditions are matched by name (`unique_violation`, `division_by_zero`, `others`) or by `SQLSTATE 'xxxxx'`. Inside the
handler, `SQLSTATE` and `SQLERRM` hold the code and message; `GET STACKED DIAGNOSTICS` retrieves every field.

```sql
CREATE TABLE error_log (
    id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    logged_at  timestamptz NOT NULL DEFAULT now(),
    sqlstate   text,
    message    text,
    detail     text,
    constraint_name text,
    context    text
);

CREATE FUNCTION add_customer(p_name text, p_email text, p_country text)
RETURNS integer
LANGUAGE plpgsql AS $$
DECLARE
  v_id       integer;
  v_state    text;
  v_msg      text;
  v_detail   text;
  v_constr   text;
  v_context  text;
BEGIN
  INSERT INTO customers (name, email, country) VALUES (p_name, p_email, p_country)
  RETURNING customer_id INTO v_id;
  RETURN v_id;
EXCEPTION
  WHEN unique_violation THEN
    RAISE NOTICE 'e-mail % already registered, returning existing id', p_email;
    SELECT customer_id INTO v_id FROM customers WHERE email = p_email;
    RETURN v_id;
  WHEN OTHERS THEN
    GET STACKED DIAGNOSTICS v_state   = RETURNED_SQLSTATE,
                            v_msg     = MESSAGE_TEXT,
                            v_detail  = PG_EXCEPTION_DETAIL,
                            v_constr  = CONSTRAINT_NAME,
                            v_context = PG_EXCEPTION_CONTEXT;
    INSERT INTO error_log (sqlstate, message, detail, constraint_name, context)
    VALUES (v_state, v_msg, v_detail, v_constr, v_context);
    RETURN NULL;
END $$;

BEGIN;
SELECT add_customer('Alice Again', 'alice@example.com', 'FR') AS existing_id;
SELECT add_customer('Too Long', 'long@example.com', 'FRA')    AS failed_id;
SELECT sqlstate, message, constraint_name, context FROM error_log;
ROLLBACK;
```

```text
CREATE TABLE
CREATE FUNCTION
BEGIN
NOTICE:  e-mail alice@example.com already registered, returning existing id
 existing_id 
-------------
           1
(1 row)

 failed_id 
-----------
    (null)
(1 row)

 sqlstate |               message                | constraint_name |                                             context                                             
----------+--------------------------------------+-----------------+-------------------------------------------------------------------------------------------------
 22001    | value too long for type character(2) |                 | SQL statement "INSERT INTO customers (name, email, country) VALUES (p_name, p_email, p_country)+
          |                                      |                 |   RETURNING customer_id"                                                                       +
          |                                      |                 | PL/pgSQL function add_customer(text,text,text) line 10 at SQL statement
(1 row)

ROLLBACK
```

Note what happened in the second call: the error (value too long for `char(2)`) was caught, the failed `INSERT`
was rolled back, and the log row written by the handler survived because the handler runs *after* the
subtransaction is rolled back. If the handler itself re-raises with `RAISE;` (no arguments, only inside a handler),
the log row would be lost along with everything else; to keep error logs that survive a rollback you need a separate
connection (for example via `dblink`) or to log from the application.

Costs and rules of thumb:

- Entering a block with an `EXCEPTION` clause starts a subtransaction, which is much more expensive than a plain
  block and consumes a subtransaction ID. In a loop over many rows, an exception block per row can slow things down
  dramatically and, past 64 open subtransactions per backend, causes overflow effects on replicas and other sessions
  (see [Transactions, concurrency and locking](11-transactions-concurrency-and-locking.md)).
- Prefer avoiding the error (`INSERT ... ON CONFLICT`, `IF EXISTS`) to catching it.
- Never catch `OTHERS` and continue silently: you hide bugs. Log and re-raise, or catch only the conditions you
  expect.

Re-raising with added context:

```sql
CREATE FUNCTION ship_order(p_order_id integer) RETURNS void
LANGUAGE plpgsql AS $$
BEGIN
  UPDATE orders SET status = 'shipped', shipped_at = ordered_at - interval '1 day'
  WHERE order_id = p_order_id;
EXCEPTION
  WHEN check_violation THEN
    RAISE EXCEPTION 'cannot ship order %: %', p_order_id, SQLERRM
      USING ERRCODE = SQLSTATE, HINT = 'shipped_at must not precede ordered_at';
END $$;

SELECT ship_order(9);
```

```text
CREATE FUNCTION
ERROR:  cannot ship order 9: new row for relation "orders" violates check constraint "orders_check"
HINT:  shipped_at must not precede ordered_at
CONTEXT:  PL/pgSQL function ship_order(integer) line 7 at RAISE
```

### 4.11 Dynamic SQL: EXECUTE, format() and quoting

Static SQL in PL/pgSQL can only parameterize *values*. To vary identifiers (table or column names) or the shape of a
query, build the statement as a string and run it with `EXECUTE`. Dynamic SQL is planned at every execution and is
the main source of SQL injection in database code, so build it with two tools:

- `format()` with `%I` for identifiers (quoted with double quotes when needed) and `%L` for literals (quoted with
  single quotes, NULL becomes `NULL`). `%s` inserts the text as is: use it only for trusted fragments, or for values
  of types like `regclass` that print themselves safely.
- `EXECUTE ... USING` to pass values as real parameters (`$1`, `$2`), which is safer and faster than `%L` because the
  value never becomes part of the SQL text.

```sql
SELECT format('SELECT %I FROM %I WHERE %I = %L', 'name', 'Order Items', 'sku', 'O''Reilly') AS stmt;
SELECT format('%L, %L, %s', NULL, 42, 'now()') AS literals;
SELECT quote_ident('products'), quote_ident('Product Name'), quote_literal('it''s'), quote_nullable(NULL);
```

```text
                          stmt                          
--------------------------------------------------------
 SELECT name FROM "Order Items" WHERE sku = 'O''Reilly'
(1 row)

     literals      
-------------------
 NULL, '42', now()
(1 row)

 quote_ident |  quote_ident   | quote_literal | quote_nullable 
-------------+----------------+---------------+----------------
 products    | "Product Name" | 'it''s'       | NULL
(1 row)
```

A generic counting function that takes a table name and a column filter:

```sql
CREATE FUNCTION count_where(p_table regclass, p_column text, p_value text)
RETURNS bigint
LANGUAGE plpgsql STABLE AS $$
DECLARE
  v_count bigint;
BEGIN
  EXECUTE format('SELECT count(*) FROM %s WHERE %I::text = $1', p_table, p_column)
     INTO v_count
    USING p_value;
  RETURN v_count;
END $$;

SELECT count_where('customers', 'country', 'IT')   AS italians,
       count_where('orders', 'status', 'delivered') AS delivered,
       count_where('products', 'category_id', '4')  AS accessories;
```

```text
CREATE FUNCTION
 italians | delivered | accessories 
----------+-----------+-------------
        2 |        10 |           3
(1 row)
```

Declaring the table argument as `regclass` validates it at call time (a non-existent table is rejected before any SQL
is built) and `%s` then prints it correctly quoted. The column goes through `%I`, the value through `USING`. An
injection attempt therefore fails harmlessly:

```sql
SELECT count_where('customers', 'country', 'IT'' OR ''1''=''1');
SELECT count_where('customers', 'country = country OR true --', 'IT');
SELECT count_where('customers; DROP TABLE orders', 'country', 'IT');
```

```text
 count_where 
-------------
           0
(1 row)

ERROR:  column "country = country OR true --" does not exist
LINE 1: SELECT count(*) FROM customers WHERE "country = country OR t...
                                             ^
QUERY:  SELECT count(*) FROM customers WHERE "country = country OR true --"::text = $1
CONTEXT:  PL/pgSQL function count_where(regclass,text,text) line 5 at EXECUTE
ERROR:  invalid name syntax
LINE 1: SELECT count_where('customers; DROP TABLE orders', 'country'...
                           ^
```

The unsafe version, for contrast, concatenates the value into the SQL text:

```sql
CREATE FUNCTION count_where_unsafe(p_table text, p_column text, p_value text)
RETURNS bigint LANGUAGE plpgsql AS $$
DECLARE v_count bigint;
BEGIN
  EXECUTE 'SELECT count(*) FROM ' || p_table || ' WHERE ' || p_column || ' = ''' || p_value || ''''
    INTO v_count;
  RETURN v_count;
END $$;

SELECT count_where_unsafe('customers', 'country', 'IT') AS honest,
       count_where_unsafe('customers', 'country', 'IT'' OR ''1''=''1') AS injected;
```

```text
CREATE FUNCTION
 honest | injected 
--------+----------
      2 |       10
(1 row)
```

`EXECUTE` also supports `RETURN QUERY EXECUTE ... USING ...` and `FOR r IN EXECUTE ... LOOP`. After `EXECUTE`,
`GET DIAGNOSTICS ... ROW_COUNT` works as usual. A typical maintenance use, running a statement for each table that
matches a pattern:

```sql
DO $$
DECLARE
  t     regclass;
  n     bigint;
BEGIN
  FOR t IN SELECT c.oid::regclass FROM pg_class c
           WHERE c.relnamespace = 'public'::regnamespace AND c.relkind = 'r'
             AND c.relname IN ('customers', 'orders', 'order_items')
           ORDER BY c.relname
  LOOP
    EXECUTE format('SELECT count(*) FROM %s', t) INTO n;
    RAISE NOTICE '%: % rows', t, n;
  END LOOP;
END $$;
```

```text
NOTICE:  customers: 10 rows
NOTICE:  order_items: 31 rows
NOTICE:  orders: 18 rows
DO
```

### 4.12 Cursors

A `FOR` loop uses a cursor implicitly. Explicit cursors are useful when you need to fetch in chunks, move backwards,
update the row the cursor is on (`WHERE CURRENT OF`), or return a cursor to the caller so it can fetch the rows
itself.

```sql
DO $$
DECLARE
  cur CURSOR (p_status text) FOR
      SELECT order_id, customer_id FROM orders WHERE status = p_status ORDER BY order_id;
  v_order_id    integer;
  v_customer_id integer;
BEGIN
  OPEN cur ('shipped');
  LOOP
    FETCH cur INTO v_order_id, v_customer_id;
    EXIT WHEN NOT FOUND;
    RAISE NOTICE 'shipped order % for customer %', v_order_id, v_customer_id;
  END LOOP;
  CLOSE cur;
END $$;
```

```text
NOTICE:  shipped order 6 for customer 5
NOTICE:  shipped order 11 for customer 4
DO
```

Returning a `refcursor` lets the caller page through a large result inside its own transaction:

```sql
CREATE FUNCTION open_orders_cursor(p_customer_id integer, p_cur refcursor DEFAULT 'orders_cur')
RETURNS refcursor
LANGUAGE plpgsql AS $$
BEGIN
  OPEN p_cur FOR
    SELECT order_id, status, ordered_at::date AS ordered FROM orders
    WHERE customer_id = p_customer_id ORDER BY ordered_at;
  RETURN p_cur;
END $$;

BEGIN;
SELECT open_orders_cursor(1);
FETCH 2 FROM orders_cur;
FETCH 2 FROM orders_cur;
COMMIT;
```

```text
CREATE FUNCTION
BEGIN
 open_orders_cursor 
--------------------
 orders_cur
(1 row)

 order_id |  status   |  ordered   
----------+-----------+------------
        1 | delivered | 2026-01-05
        3 | delivered | 2026-02-02
(2 rows)

 order_id |  status   |  ordered   
----------+-----------+------------
       10 | delivered | 2026-06-01
       18 | pending   | 2026-11-20
(2 rows)

COMMIT
```

`UPDATE ... WHERE CURRENT OF` modifies the row the cursor currently points at; the cursor query must be simple
(single table, no aggregation) and should use `FOR UPDATE` to lock the rows it visits:

```sql
BEGIN;
DO $$
DECLARE
  cur CURSOR FOR SELECT product_id, stock FROM products WHERE category_id = 7 FOR UPDATE;
  r record;
BEGIN
  FOR r IN cur LOOP
    UPDATE products SET stock = r.stock + 5 WHERE CURRENT OF cur;
  END LOOP;
END $$;
SELECT sku, stock FROM products WHERE category_id = 7 ORDER BY sku;
ROLLBACK;
```

```text
BEGIN
DO
   sku   | stock 
---------+-------
 KIT-001 |    13
 KIT-002 |    35
 KIT-003 |    27
(3 rows)

ROLLBACK
```

## 5. Function attributes: volatility, STRICT, security, parallel safety, overloading

`CREATE FUNCTION` accepts a set of attributes that are promises to the planner or settings for the execution
environment. Getting them right matters for performance and, in two cases (volatility and `SECURITY DEFINER`), for
correctness and security.

### 5.1 Volatility: IMMUTABLE, STABLE, VOLATILE

| Category | Promise | Planner may | Examples |
|---|---|---|---|
| `VOLATILE` (default) | None: may return different results on every call, may have side effects | Call it for every row, every time; never pre-evaluate; never use it in index conditions | `random()`, `clock_timestamp()`, `nextval()`, anything that writes |
| `STABLE` | No database writes; same result for the same arguments *within one statement* | Evaluate once per index scan; use it as an index condition | `now()`, `current_setting()`, functions that only read tables |
| `IMMUTABLE` | Same result for the same arguments *forever*; no table access, no dependence on settings | Pre-evaluate at plan time with constant arguments; use it in index expressions, generated columns, partition keys | `lower()`, `abs()`, arithmetic |

You can look up any function's category in `pg_proc.provolatile`:

```sql
SELECT oid::regprocedure AS function, provolatile
FROM pg_proc
WHERE oid IN ('random()'::regprocedure, 'clock_timestamp()'::regprocedure, 'now()'::regprocedure,
              'lower(text)'::regprocedure, 'to_char(timestamptz, text)'::regprocedure,
              'to_char(numeric, text)'::regprocedure, 'age(timestamptz)'::regprocedure)
ORDER BY 2, 1::text;
```

```text
                function                | provolatile 
----------------------------------------+-------------
 lower(text)                            | i
 to_char(numeric,text)                  | s
 now()                                  | s
 age(timestamp with time zone)          | s
 to_char(timestamp with time zone,text) | s
 random()                               | v
 clock_timestamp()                      | v
(7 rows)
```

(`i` = immutable, `s` = stable, `v` = volatile.) `to_char(timestamptz, text)` and `age(timestamptz)` are only
stable because their results depend on the `TimeZone` setting (and `age` with one argument on the current date);
even `to_char(numeric, text)` is only stable, because the `L`, `D` and `G` patterns depend on locale settings. The same applies to anything involving `timestamptz`
to text conversions, which is why expression indexes on such conversions are rejected.

**Index usage.** A comparison with a volatile function cannot be used as an index condition, because the value might
change from row to row:

```sql
CREATE FUNCTION pick_order_vol() RETURNS integer LANGUAGE plpgsql VOLATILE AS 'BEGIN RETURN 7; END';
CREATE FUNCTION pick_order_stb() RETURNS integer LANGUAGE plpgsql STABLE   AS 'BEGIN RETURN 7; END';

EXPLAIN (COSTS OFF) SELECT * FROM orders WHERE order_id = pick_order_vol();
EXPLAIN (COSTS OFF) SELECT * FROM orders WHERE order_id = pick_order_stb();
```

```text
CREATE FUNCTION
CREATE FUNCTION
               QUERY PLAN                
-----------------------------------------
 Seq Scan on orders
   Filter: (order_id = pick_order_vol())
(2 rows)

                 QUERY PLAN                  
---------------------------------------------
 Index Scan using orders_pkey on orders
   Index Cond: (order_id = pick_order_stb())
(2 rows)
```

**Expression indexes and generated columns** require `IMMUTABLE`:

```sql
CREATE FUNCTION email_domain(p_email text) RETURNS text
LANGUAGE plpgsql STABLE AS $$ BEGIN RETURN split_part(p_email, '@', 2); END $$;

CREATE INDEX customers_email_domain_idx ON customers (email_domain(email));

CREATE OR REPLACE FUNCTION email_domain(p_email text) RETURNS text
LANGUAGE plpgsql IMMUTABLE AS $$ BEGIN RETURN split_part(p_email, '@', 2); END $$;

CREATE INDEX customers_email_domain_idx ON customers (email_domain(email));
```

```text
CREATE FUNCTION
ERROR:  functions in index expression must be marked IMMUTABLE
LINE 1: ...TE INDEX customers_email_domain_idx ON customers (email_doma...
                                                             ^
CREATE FUNCTION
CREATE INDEX
```

(The demonstrations in this section use PL/pgSQL on purpose. A `LANGUAGE sql` function would be inlined first, and
the planner would then judge the volatility of the *inlined expression*: a `STABLE` SQL function whose body is just
`split_part(...)` is accepted in an index because `split_part` is immutable.)

**Lying about volatility** is a correctness bug, not just a performance one. The planner trusts the label. Here a
function reads a table but is declared `IMMUTABLE`, and an expression index stores its results:

```sql
CREATE TABLE fx_rate (currency text PRIMARY KEY, per_eur numeric NOT NULL);
INSERT INTO fx_rate VALUES ('USD', 1.10);

CREATE FUNCTION to_usd(p_eur numeric) RETURNS numeric
LANGUAGE sql IMMUTABLE                                    -- a lie: it reads fx_rate
RETURN round(p_eur * (SELECT per_eur FROM fx_rate WHERE currency = 'USD'), 2);

CREATE INDEX products_usd_idx ON products (to_usd(price));

UPDATE fx_rate SET per_eur = 2.00;                        -- the index is not updated

SET enable_seqscan = off;
SELECT sku, price, to_usd(price) FROM products WHERE to_usd(price) > 4000;  -- via the stale index
SET enable_seqscan = on;
SET enable_indexscan = off; SET enable_bitmapscan = off;
SELECT sku, price, to_usd(price) FROM products WHERE to_usd(price) > 4000;  -- seq scan, recomputed
DROP INDEX products_usd_idx;
```

```text
CREATE TABLE
INSERT 0 1
CREATE FUNCTION
CREATE INDEX
UPDATE 1
SET
 sku | price | to_usd 
-----+-------+--------
(0 rows)

SET
SET
SET
   sku   |  price  | to_usd  
---------+---------+---------
 LAP-002 | 2199.00 | 4398.00
(1 row)

DROP INDEX
```

The same query returns different rows depending on the plan. Similar effects occur without an index, because an
immutable function with constant arguments is folded to a constant when a statement is planned, and cached plans keep
that constant.

**STABLE and snapshots.** A `STABLE` (or `IMMUTABLE`) function sees the snapshot of the calling statement, so it does
not see changes made by the statement it is called from. A `VOLATILE` function takes a fresh snapshot for each query
it runs, so it does see them. This matters for functions called from triggers or from data-modifying statements.

Rule of thumb: declare the strictest category that is *true*. `IMMUTABLE` for pure computations, `STABLE` for
read-only functions, `VOLATILE` for everything that writes or depends on time/randomness at row level. Never mark a
function `IMMUTABLE` just to get it into an index unless it truly is.

### 5.2 STRICT (RETURNS NULL ON NULL INPUT)

A `STRICT` function is not called at all when any argument is NULL; the result is NULL immediately. This saves work
and saves writing NULL checks, but it also means side effects in the body do not happen for NULL input.

```sql
CREATE FUNCTION greet_strict(p_name text) RETURNS text
LANGUAGE plpgsql STRICT AS $$
BEGIN
  RAISE NOTICE 'greet_strict body runs';
  RETURN 'Hello, ' || p_name;
END $$;

CREATE FUNCTION greet_lax(p_name text) RETURNS text
LANGUAGE plpgsql CALLED ON NULL INPUT AS $$
BEGIN
  RAISE NOTICE 'greet_lax body runs';
  RETURN 'Hello, ' || coalesce(p_name, 'stranger');
END $$;

SELECT greet_strict(NULL) AS strict_result, greet_lax(NULL) AS lax_result;
```

```text
CREATE FUNCTION
CREATE FUNCTION
NOTICE:  greet_lax body runs
 strict_result |   lax_result    
---------------+-----------------
 (null)        | Hello, stranger
(1 row)
```

Remember the interaction with inlining from section 3.4: marking a SQL function `STRICT` can prevent it from being
inlined.

### 5.3 SECURITY DEFINER and search_path safety

By default a function runs with the privileges of the *caller* (`SECURITY INVOKER`). `SECURITY DEFINER` makes it run
with the privileges of its *owner*, like a setuid program. That is the standard way to let a low-privilege role
perform one specific operation on a table it cannot otherwise touch.

```sql
CREATE ROLE g12_app NOLOGIN;              -- has no privileges on shop tables

CREATE FUNCTION register_customer(p_name text, p_email text, p_country char(2))
RETURNS integer
LANGUAGE sql
SECURITY DEFINER
SET search_path = public, pg_temp
BEGIN ATOMIC
  INSERT INTO customers (name, email, country)
  VALUES (p_name, lower(p_email), upper(p_country))
  RETURNING customer_id;
END;

REVOKE EXECUTE ON FUNCTION register_customer(text, text, char) FROM PUBLIC;
GRANT  EXECUTE ON FUNCTION register_customer(text, text, char) TO g12_app;

BEGIN;
SET ROLE g12_app;
SELECT register_customer('Kai Tanaka', 'KAI@example.com', 'jp');
INSERT INTO customers (name, email, country) VALUES ('Mallory', 'm@example.com', 'XX');
ROLLBACK;
```

```text
CREATE ROLE
CREATE FUNCTION
REVOKE
GRANT
BEGIN
SET
 register_customer 
-------------------
                13
(1 row)

ERROR:  permission denied for table customers
ROLLBACK
```

Two habits make definer functions safe:

1. **Revoke the default `EXECUTE` from `PUBLIC`.** Every new function is executable by everyone unless you revoke it
   (or change the default with `ALTER DEFAULT PRIVILEGES ... REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC`).
2. **Pin `search_path`.** Unqualified names inside the function are resolved through the *caller's* `search_path`,
   which the caller controls. And `pg_temp`, the caller's temporary schema, is searched *first* for tables and views
   unless it is listed explicitly. A caller can therefore shadow a table with a temporary one.

Here is the attack against a definer function without a pinned path:

```sql
CREATE TABLE coupons (code text PRIMARY KEY, pct numeric NOT NULL);
INSERT INTO coupons VALUES ('WELCOME10', 10);

CREATE FUNCTION coupon_discount(p_code text) RETURNS numeric
LANGUAGE plpgsql SECURITY DEFINER AS $$             -- no SET search_path
BEGIN
  RETURN (SELECT pct FROM coupons WHERE code = p_code);
END $$;
GRANT EXECUTE ON FUNCTION coupon_discount(text) TO g12_app;

SET ROLE g12_app;
SELECT coupon_discount('WELCOME10') AS before_attack;
CREATE TEMP TABLE coupons (code text, pct numeric);
INSERT INTO coupons VALUES ('WELCOME10', 100);
SELECT coupon_discount('WELCOME10') AS after_attack;
RESET ROLE;
```

```text
CREATE TABLE
INSERT 0 1
CREATE FUNCTION
GRANT
SET
 before_attack 
---------------
            10
(1 row)

CREATE TABLE
INSERT 0 1
 after_attack 
--------------
          100
(1 row)

RESET
```

The function, running with its owner's rights, read the attacker's temporary table. With a fixed `search_path` that
puts `pg_temp` last, the real table wins:

```sql
ALTER FUNCTION coupon_discount(text) SET search_path = public, pg_temp;

SET ROLE g12_app;
CREATE TEMP TABLE coupons (code text, pct numeric);
INSERT INTO coupons VALUES ('WELCOME10', 100);
SELECT coupon_discount('WELCOME10') AS after_fix;
RESET ROLE;
```

```text
ALTER FUNCTION
SET
CREATE TABLE
INSERT 0 1
 after_fix 
-----------
        10
(1 row)

RESET
```

Even better is to schema-qualify every reference inside the body (`public.coupons`, and for functions and operators
too, `pg_catalog.lower()`), or to use a SQL-standard body, whose names are resolved once at creation time. The safest
`search_path` for a definer function is often `SET search_path = ''`, which forces every name to be qualified.
A `SET` clause has a cost: it prevents inlining and adds a small overhead per call. Grants, roles and default
privileges are covered in [Security, administration and operations](13-security-administration-and-operations.md).

### 5.4 PARALLEL SAFE, RESTRICTED, UNSAFE

PostgreSQL can split a scan across parallel worker processes. A function used in such a query must be safe to run in
a worker. The labels are:

- `PARALLEL UNSAFE` (default): uses things that cannot run in a worker (writes, sequences, session state such as
  temporary tables, cursors). Its presence anywhere in the query disables parallelism for the whole query.
- `PARALLEL RESTRICTED`: may run only in the leader process (for example, it reads temporary tables).
- `PARALLEL SAFE`: can run anywhere.

The shop tables are too small to get a parallel plan naturally, so the demonstration lowers the parallel cost
settings for the session:

```sql
CREATE FUNCTION is_bulk(q integer) RETURNS boolean LANGUAGE plpgsql IMMUTABLE AS $$
BEGIN RETURN q > 1; END $$;                                  -- PARALLEL UNSAFE by default

SET parallel_setup_cost = 0; SET parallel_tuple_cost = 0;
SET min_parallel_table_scan_size = 0; SET max_parallel_workers_per_gather = 2;

EXPLAIN (COSTS OFF) SELECT count(*) FROM order_items WHERE is_bulk(quantity);
ALTER FUNCTION is_bulk(integer) PARALLEL SAFE;
EXPLAIN (COSTS OFF) SELECT count(*) FROM order_items WHERE is_bulk(quantity);
```

```text
CREATE FUNCTION
SET
SET
SET
SET
            QUERY PLAN             
-----------------------------------
 Aggregate
   ->  Seq Scan on order_items
         Filter: is_bulk(quantity)
(3 rows)

ALTER FUNCTION
                     QUERY PLAN                     
----------------------------------------------------
 Finalize Aggregate
   ->  Gather
         Workers Planned: 2
         ->  Partial Aggregate
               ->  Parallel Seq Scan on order_items
                     Filter: is_bulk(quantity)
(6 rows)
```

Mark pure computation functions `PARALLEL SAFE`; a function that is wrongly labelled safe can produce errors or
wrong results in a parallel plan.

### 5.5 COST, ROWS, LEAKPROOF, SET

- `COST n` is the estimated execution cost in units of `cpu_operator_cost` (default 1 for C/internal functions, 100
  for other languages). The planner evaluates cheap conditions first, so raising the cost of an expensive function
  moves it to the end of a `WHERE` clause.
- `ROWS n` is the estimated number of rows a set-returning function returns (default 1000). A wrong estimate leads to
  bad join choices; PostgreSQL 12+ also supports planner *support functions* (in C) for dynamic estimates.
- `LEAKPROOF` declares that the function reveals nothing about its arguments except through its return value (no
  errors that depend on the value, no notices). Only superusers can set it; it allows the function to be pushed into
  `security_barrier` views and RLS policies (section 1.6).
- `SET param = value` sets a configuration parameter for the duration of each call (`search_path`, `work_mem`,
  `statement_timeout`, ...). It prevents inlining.

### 5.6 Overloading and ambiguity

Functions are identified by name *and* input argument types, so several functions can share a name. PostgreSQL picks
the best match using the argument types, preferring exact matches, then implicit casts within a type category.

```sql
CREATE FUNCTION describe(p integer) RETURNS text LANGUAGE sql IMMUTABLE RETURN 'integer: ' || p;
CREATE FUNCTION describe(p numeric) RETURNS text LANGUAGE sql IMMUTABLE RETURN 'numeric: ' || p;
CREATE FUNCTION describe(p text)    RETURNS text LANGUAGE sql IMMUTABLE RETURN 'text: ' || p;

SELECT describe(42), describe(42.5), describe('42'), describe(42::bigint);
```

```text
CREATE FUNCTION
CREATE FUNCTION
CREATE FUNCTION
  describe   |   describe    | describe |  describe   
-------------+---------------+----------+-------------
 integer: 42 | numeric: 42.5 | text: 42 | numeric: 42
(1 row)
```

`describe(42::bigint)` resolved to the `numeric` version: there is no `bigint` variant, `bigint` to `numeric` is an
implicit cast, and `bigint` to `integer` is not. The untyped literal `'42'` resolved to `text`, the preferred type of
the string category.

Overloads combined with default arguments create ambiguities that only show up at call time:

```sql
CREATE FUNCTION fee(p_amount numeric) RETURNS numeric LANGUAGE sql IMMUTABLE RETURN p_amount * 0.03;
CREATE FUNCTION fee(p_amount numeric, p_rate numeric DEFAULT 0.05) RETURNS numeric
  LANGUAGE sql IMMUTABLE RETURN p_amount * p_rate;

SELECT fee(100, 0.01);
SELECT fee(100);
```

```text
CREATE FUNCTION
CREATE FUNCTION
 fee  
------
 1.00
(1 row)

ERROR:  function fee(integer) is not unique
LINE 1: SELECT fee(100);
               ^
DETAIL:  Could not choose a best candidate function.
HINT:  You might need to add explicit type casts.
```

Overloading is also why `DROP FUNCTION`, `ALTER FUNCTION`, `GRANT ... ON FUNCTION` and `COMMENT ON FUNCTION` need the
argument types when the name is not unique:

```sql
DROP FUNCTION describe;
DROP FUNCTION describe(numeric);
\df describe
```

```text
ERROR:  function name "describe" is not unique
HINT:  Specify the argument list to select the function unambiguously.
DROP FUNCTION
                         List of functions
 Schema |   Name   | Result data type | Argument data types | Type 
--------+----------+------------------+---------------------+------
 public | describe | text             | p integer           | func
 public | describe | text             | p text              | func
(2 rows)
```

### 5.7 Managing functions

```sql
-- Signature, result type and attributes of user functions in the public schema
SELECT p.oid::regprocedure AS signature,
       pg_get_function_result(p.oid) AS returns,
       l.lanname AS lang,
       p.provolatile AS vol, p.proisstrict AS strict, p.prosecdef AS secdef, p.proparallel AS par
FROM pg_proc p JOIN pg_language l ON l.oid = p.prolang
WHERE p.pronamespace = 'public'::regnamespace
  AND p.proname IN ('order_total', 'price_with_vat', 'register_customer', 'coupon_discount', 'is_bulk')
ORDER BY 1::text;

-- The complete CREATE statement
SELECT pg_get_functiondef('price_with_vat'::regproc);
```

```text
               signature                | returns |  lang   | vol | strict | secdef | par 
----------------------------------------+---------+---------+-----+--------+--------+-----
 coupon_discount(text)                  | numeric | plpgsql | v   | f      | t      | u
 is_bulk(integer)                       | boolean | plpgsql | i   | f      | f      | s
 order_total(integer)                   | numeric | sql     | s   | f      | f      | u
 price_with_vat(numeric,numeric)        | numeric | sql     | i   | f      | f      | s
 register_customer(text,text,character) | integer | sql     | v   | f      | t      | u
(5 rows)

                                     pg_get_functiondef                                     
--------------------------------------------------------------------------------------------
 CREATE OR REPLACE FUNCTION public.price_with_vat(price numeric, rate numeric DEFAULT 0.22)+
  RETURNS numeric                                                                          +
  LANGUAGE sql                                                                             +
  IMMUTABLE PARALLEL SAFE                                                                  +
 RETURN round((price * ((1)::numeric + rate)), 2)                                          +
 
(1 row)
```

`CREATE OR REPLACE FUNCTION` replaces the body and attributes but cannot change the return type or the names or
types of OUT parameters; for that, drop and recreate. Functions are not tracked as dependencies of other string-body
functions, so dropping a function that others call succeeds and the callers fail at run time.

## 6. Procedures and transaction control

A **procedure** (`CREATE PROCEDURE`, PostgreSQL 11+) is invoked with `CALL`, not in a query, and returns no value
(only OUT/INOUT parameters). Its distinguishing feature is that, when called outside an explicit transaction block, it
can **commit and roll back** transactions in its body. A function always runs entirely inside the caller's
transaction.

| | Function | Procedure |
|---|---|---|
| Invocation | In any expression: `SELECT f()`, `WHERE`, `FROM` | `CALL p()` as a top-level statement (or from another procedure/DO) |
| Return value | Scalar, row, set | None; OUT / INOUT parameters returned as one row |
| `COMMIT` / `ROLLBACK` inside | Never | Yes, when the `CALL` is not inside an explicit transaction block |
| Volatility, `STRICT`, `PARALLEL` | Yes | No (not applicable) |
| Typical use | Computation, queries, triggers | Batch jobs, maintenance, multi-step workflows |

### 6.1 A simple procedure

```sql
CREATE PROCEDURE cancel_stale_orders(p_older_than interval, INOUT p_cancelled integer DEFAULT NULL)
LANGUAGE plpgsql AS $$
BEGIN
  UPDATE orders SET status = 'cancelled'
  WHERE status = 'pending'
    AND ordered_at < timestamptz '2026-12-01' - p_older_than;
  GET DIAGNOSTICS p_cancelled = ROW_COUNT;
END $$;

BEGIN;
CALL cancel_stale_orders(interval '30 days');
SELECT order_id, status FROM orders WHERE order_id IN (13, 18) ORDER BY order_id;
ROLLBACK;
```

```text
CREATE PROCEDURE
BEGIN
 p_cancelled 
-------------
           1
(1 row)

 order_id |  status   
----------+-----------
       13 | cancelled
       18 | pending
(2 rows)

ROLLBACK
```

(The cut-off date is fixed rather than `now()` so the output is reproducible.) Output parameters come back as a
one-row result of `CALL`. In PostgreSQL 14 and later procedures may also have plain `OUT` parameters; you pass `NULL`
(or any value of the right type) as a placeholder in the `CALL`.

### 6.2 Transaction control: batching a large change

The canonical use of procedures is processing a large table in batches, committing after each batch so that locks
are released, the WAL and dead rows are spread out, and progress is kept if the job is interrupted.

```sql
CREATE TABLE click_log (
    id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    product_id integer NOT NULL,
    clicked_at timestamptz NOT NULL
);
INSERT INTO click_log (product_id, clicked_at)
SELECT 1 + g % 15, timestamptz '2026-01-01' + g * interval '7 minutes'
FROM generate_series(1, 50000) g;

CREATE TABLE click_log_archive (LIKE click_log);

CREATE PROCEDURE archive_clicks(p_before timestamptz, p_batch integer DEFAULT 10000)
LANGUAGE plpgsql AS $$
DECLARE
  v_moved integer;
  v_total integer := 0;
BEGIN
  LOOP
    WITH batch AS (
      DELETE FROM click_log
      WHERE id IN (SELECT id FROM click_log WHERE clicked_at < p_before ORDER BY id LIMIT p_batch)
      RETURNING *
    )
    INSERT INTO click_log_archive SELECT * FROM batch;
    GET DIAGNOSTICS v_moved = ROW_COUNT;
    EXIT WHEN v_moved = 0;
    v_total := v_total + v_moved;
    COMMIT;                                   -- ends the transaction; a new one starts automatically
    RAISE NOTICE 'committed batch of %, % so far', v_moved, v_total;
  END LOOP;
END $$;

CALL archive_clicks('2026-06-01', 10000);
SELECT (SELECT count(*) FROM click_log) AS remaining, (SELECT count(*) FROM click_log_archive) AS archived;
```

```text
CREATE TABLE
INSERT 0 50000
CREATE TABLE
CREATE PROCEDURE
NOTICE:  committed batch of 10000, 10000 so far
NOTICE:  committed batch of 10000, 20000 so far
NOTICE:  committed batch of 10000, 30000 so far
NOTICE:  committed batch of 1062, 31062 so far
CALL
 remaining | archived 
-----------+----------
     18938 |    31062
(1 row)
```

If the session were killed during the third batch, the first two would stay committed. Design batch procedures to be
restartable: each batch must leave the data consistent on its own.

The rules for transaction control:

- `COMMIT`/`ROLLBACK` are only allowed when the `CALL` is executed at top level or from a chain of `CALL`/`DO` with
  no explicit transaction block around it. Inside `BEGIN ... COMMIT` the procedure runs in the caller's transaction
  and a `COMMIT` in it is an error.
- Not allowed in a procedure that has a `SET` clause or is `SECURITY DEFINER`, and not inside a block with an
  `EXCEPTION` handler.
- After `COMMIT` a new transaction starts automatically. `COMMIT AND CHAIN` keeps the same transaction
  characteristics (isolation level). Cursor loops over a query survive a commit (the cursor is converted to a holdable
  one), but other open cursors are closed.

```sql
BEGIN;
CALL archive_clicks('2026-07-01', 1000);
ROLLBACK;
```

```text
BEGIN
ERROR:  invalid transaction termination
CONTEXT:  PL/pgSQL function archive_clicks(timestamp with time zone,integer) line 16 at COMMIT
ROLLBACK
```

```sql
CREATE PROCEDURE commit_with_set() LANGUAGE plpgsql SET work_mem = '64MB' AS $$
BEGIN
  COMMIT;
END $$;
CALL commit_with_set();
```

```text
CREATE PROCEDURE
ERROR:  invalid transaction termination
CONTEXT:  PL/pgSQL function commit_with_set() line 3 at COMMIT
```

### 6.3 Procedures in other databases

MySQL and MariaDB have had procedures for much longer than PostgreSQL, with `COMMIT` and `ROLLBACK` allowed inside
them (and `START TRANSACTION`, which implicitly commits any open transaction); see section 10. SQL Server and Oracle
treat procedures as the main unit of server-side code. SQLite has no stored procedures at all. The standard name for
this language family is SQL/PSM (Persistent Stored Modules); MySQL's syntax is close to it, PL/pgSQL is modelled on
Oracle's PL/SQL.

## 7. Triggers in PostgreSQL

A trigger runs a function automatically when a table (or view) is modified. In PostgreSQL a trigger has two parts:
a **trigger function** (`RETURNS trigger`, usually PL/pgSQL, taking no declared arguments) and a **`CREATE TRIGGER`**
statement binding it to a table, events, timing and level. One function can serve many triggers and tables.

### 7.1 Anatomy and the special variables

```text
CREATE [ OR REPLACE ] [ CONSTRAINT ] TRIGGER name
    { BEFORE | AFTER | INSTEAD OF } { INSERT | UPDATE [ OF column, ... ] | DELETE | TRUNCATE } [ OR ... ]
    ON table
    [ REFERENCING { OLD | NEW } TABLE [ AS ] transition_name [ ... ] ]
    [ FOR [ EACH ] { ROW | STATEMENT } ]          -- default: STATEMENT
    [ WHEN ( condition ) ]
    EXECUTE FUNCTION function_name ( [ string arguments ] )
```

Inside the trigger function these variables are available:

| Variable | Content |
|---|---|
| `NEW` | The new row (`INSERT`/`UPDATE`, row-level); NULL in statement-level triggers and for `DELETE` |
| `OLD` | The old row (`UPDATE`/`DELETE`, row-level); NULL for `INSERT` |
| `TG_OP` | `'INSERT'`, `'UPDATE'`, `'DELETE'` or `'TRUNCATE'` |
| `TG_WHEN` | `'BEFORE'`, `'AFTER'` or `'INSTEAD OF'` |
| `TG_LEVEL` | `'ROW'` or `'STATEMENT'` |
| `TG_NAME`, `TG_TABLE_NAME`, `TG_TABLE_SCHEMA`, `TG_RELID` | Trigger name, table name, schema, table OID |
| `TG_ARGV[]`, `TG_NARGS` | The string arguments given in `CREATE TRIGGER` (0-based array) |

### 7.2 Timing, level and the return value

What a trigger can do depends on when it fires:

| | `BEFORE` | `AFTER` | `INSTEAD OF` |
|---|---|---|---|
| Allowed on | Tables (row or statement) | Tables (row or statement), views (statement only) | Views, row-level only |
| Row-level return value | `NEW` (possibly modified) to proceed; `NULL` to skip this row silently | Ignored (return `NULL`) | `NEW` (or non-NULL) to count the row as processed; `NULL` to count it as not processed |
| Can modify the row being written | Yes, by changing `NEW` | No (it is already written) | It does the writing itself |
| Sees the effect of the statement | No | Yes (row-level AFTER sees all rows of the statement as written) | — |
| Typical use | Defaults, normalization, validation | Audit, cascading changes, counters, notifications | Making views writable |

The firing order for one statement is: `BEFORE STATEMENT`, then for each row `BEFORE ROW` and the actual write, then
(after all rows) every queued `AFTER ROW` event, and finally `AFTER STATEMENT`. A small tracing function shows it:

```sql
CREATE TABLE trg_demo (id int PRIMARY KEY, val text);

CREATE FUNCTION trace() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  RAISE NOTICE '% % % (row: %)', TG_WHEN, TG_LEVEL, TG_OP,
    CASE WHEN TG_LEVEL = 'ROW' THEN coalesce(NEW.id, OLD.id)::text ELSE '-' END;
  IF TG_WHEN = 'BEFORE' AND TG_LEVEL = 'ROW' THEN
    RETURN coalesce(NEW, OLD);
  END IF;
  RETURN NULL;
END $$;

CREATE TRIGGER t1 BEFORE INSERT OR UPDATE OR DELETE ON trg_demo FOR EACH STATEMENT EXECUTE FUNCTION trace();
CREATE TRIGGER t2 BEFORE INSERT OR UPDATE OR DELETE ON trg_demo FOR EACH ROW       EXECUTE FUNCTION trace();
CREATE TRIGGER t3 AFTER  INSERT OR UPDATE OR DELETE ON trg_demo FOR EACH ROW       EXECUTE FUNCTION trace();
CREATE TRIGGER t4 AFTER  INSERT OR UPDATE OR DELETE ON trg_demo FOR EACH STATEMENT EXECUTE FUNCTION trace();

INSERT INTO trg_demo VALUES (1, 'a'), (2, 'b');
UPDATE trg_demo SET val = 'z' WHERE id = 99;     -- no rows match
```

```text
CREATE TABLE
CREATE FUNCTION
CREATE TRIGGER
CREATE TRIGGER
CREATE TRIGGER
CREATE TRIGGER
NOTICE:  BEFORE STATEMENT INSERT (row: -)
NOTICE:  BEFORE ROW INSERT (row: 1)
NOTICE:  BEFORE ROW INSERT (row: 2)
NOTICE:  AFTER ROW INSERT (row: 1)
NOTICE:  AFTER ROW INSERT (row: 2)
NOTICE:  AFTER STATEMENT INSERT (row: -)
INSERT 0 2
NOTICE:  BEFORE STATEMENT UPDATE (row: -)
NOTICE:  AFTER STATEMENT UPDATE (row: -)
UPDATE 0
```

Note the last statement: statement-level triggers fire **even when no row is affected**, row-level triggers only for
rows actually processed.

A `BEFORE ROW` trigger returning `NULL` silently skips the row, and the command tag reports fewer rows:

```sql
CREATE FUNCTION skip_odd() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  IF NEW.id % 2 = 1 THEN
    RETURN NULL;        -- skip
  END IF;
  RETURN NEW;
END $$;

CREATE TABLE evens (id int PRIMARY KEY);
CREATE TRIGGER evens_only BEFORE INSERT ON evens FOR EACH ROW EXECUTE FUNCTION skip_odd();
INSERT INTO evens SELECT generate_series(1, 6);
SELECT * FROM evens;
```

```text
CREATE FUNCTION
CREATE TABLE
CREATE TRIGGER
INSERT 0 3
 id 
----
  2
  4
  6
(3 rows)
```

Silently dropping rows is rarely what users of the table expect; raising an error is usually better.

### 7.3 Use case: maintaining updated_at

The most common trigger. It belongs in a `BEFORE UPDATE` row trigger, which modifies `NEW` before it is written.
For this example `customers` gets an `updated_at` column (this changes the sample schema for the rest of the guide;
no later output depends on it):

```sql
ALTER TABLE customers ADD COLUMN updated_at timestamptz;

CREATE FUNCTION set_updated_at() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  NEW.updated_at := now();
  RETURN NEW;
END $$;

CREATE TRIGGER customers_set_updated_at
  BEFORE UPDATE ON customers
  FOR EACH ROW
  WHEN (OLD.* IS DISTINCT FROM NEW.*)        -- skip no-op updates
  EXECUTE FUNCTION set_updated_at();

UPDATE customers SET city = 'Turin' WHERE customer_id = 2;
UPDATE customers SET city = city    WHERE customer_id = 3;     -- no real change
SELECT customer_id, city, updated_at IS NOT NULL AS touched FROM customers WHERE customer_id IN (2, 3);
UPDATE customers SET city = 'Milan' WHERE customer_id = 2;     -- restore the sample data
```

```text
ALTER TABLE
CREATE FUNCTION
CREATE TRIGGER
UPDATE 1
UPDATE 1
 customer_id | city  | touched 
-------------+-------+---------
           2 | Turin | t
           3 | Rome  | f
(2 rows)

UPDATE 1
```

Details worth knowing:

- `now()` is the transaction start time, so every row updated in one transaction gets the same timestamp. Use
  `clock_timestamp()` if you need the actual wall-clock time of each row.
- The `WHEN (OLD.* IS DISTINCT FROM NEW.*)` condition avoids bumping the timestamp when an `UPDATE` sets columns to
  their existing values. `IS DISTINCT FROM` is needed because `=` would yield NULL when any column is NULL.
- One generic `set_updated_at()` function serves every table with an `updated_at` column.
- The contrib extension `moddatetime` provides a ready-made C trigger function for the same purpose.

### 7.4 WHEN conditions and UPDATE OF

A `WHEN` condition is evaluated before the trigger function is called; if false, the function is not called at all,
which is much cheaper than calling it and returning early. `WHEN` can reference `OLD` and `NEW` columns (not other
tables), and is not allowed on statement-level triggers. `UPDATE OF col, ...` fires only if one of the listed columns
appears in the `SET` list of the `UPDATE` (even if its value does not change), so `UPDATE OF` and `WHEN` complement
each other.

An order status history is a good example:

```sql
CREATE TABLE order_status_history (
    order_id    integer     NOT NULL REFERENCES orders ON DELETE CASCADE,
    old_status  text,
    new_status  text        NOT NULL,
    changed_at  timestamptz NOT NULL DEFAULT now(),
    changed_by  text        NOT NULL DEFAULT current_user
);

CREATE FUNCTION record_status_change() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  INSERT INTO order_status_history (order_id, old_status, new_status)
  VALUES (NEW.order_id, CASE WHEN TG_OP = 'UPDATE' THEN OLD.status END, NEW.status);
  RETURN NULL;
END $$;

CREATE TRIGGER orders_status_history_upd
  AFTER UPDATE OF status ON orders
  FOR EACH ROW
  WHEN (OLD.status IS DISTINCT FROM NEW.status)
  EXECUTE FUNCTION record_status_change();

CREATE TRIGGER orders_status_history_ins
  AFTER INSERT ON orders
  FOR EACH ROW
  EXECUTE FUNCTION record_status_change();

BEGIN;
UPDATE orders SET status = 'paid'    WHERE order_id = 13;
UPDATE orders SET status = 'shipped', shipped_at = '2026-08-05 09:00+00' WHERE order_id = 13;
UPDATE orders SET status = 'shipped' WHERE order_id = 13;            -- same value: no history row
UPDATE orders SET shipped_at = shipped_at WHERE order_id = 6;        -- status not in SET: trigger not even checked
SELECT order_id, old_status, new_status, changed_by FROM order_status_history ORDER BY changed_at, new_status;
ROLLBACK;
```

```text
CREATE TABLE
CREATE FUNCTION
CREATE TRIGGER
CREATE TRIGGER
BEGIN
UPDATE 1
UPDATE 1
UPDATE 1
UPDATE 1
 order_id | old_status | new_status | changed_by 
----------+------------+------------+------------
       13 | pending    | paid       | postgres
       13 | paid       | shipped    | postgres
(2 rows)

ROLLBACK
```

### 7.5 Use case: an audit log with a jsonb diff

A generic audit trigger records who changed what in any table. Storing the old row and only the *changed* columns
as `jsonb` keeps the log compact and schema-independent (jsonb functions are covered in
[JSON, arrays, full-text and special types](08-json-arrays-full-text-and-special-types.md)).

```sql
-- file: audit.sql
CREATE TABLE audit_log (
    id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    table_name  text        NOT NULL,
    op          text        NOT NULL,
    row_key     jsonb,
    old_row     jsonb,
    changes     jsonb,
    changed_by  text        NOT NULL DEFAULT current_user,
    changed_at  timestamptz NOT NULL DEFAULT now(),
    txid        xid8        NOT NULL DEFAULT pg_current_xact_id()
);

CREATE FUNCTION audit_row() RETURNS trigger
LANGUAGE plpgsql
SECURITY DEFINER                       -- writers need no privileges on audit_log
SET search_path = public, pg_temp
AS $$
DECLARE
  v_old  jsonb := CASE WHEN TG_OP IN ('UPDATE', 'DELETE') THEN to_jsonb(OLD) END;
  v_new  jsonb := CASE WHEN TG_OP IN ('UPDATE', 'INSERT') THEN to_jsonb(NEW) END;
  v_diff jsonb;
  v_key  jsonb;
BEGIN
  IF TG_OP = 'UPDATE' THEN
    SELECT jsonb_object_agg(n.key, n.value) INTO v_diff
    FROM jsonb_each(v_new) n
    WHERE v_old -> n.key IS DISTINCT FROM n.value;
    IF v_diff IS NULL THEN
      RETURN NULL;                      -- nothing changed: do not log
    END IF;
  ELSIF TG_OP = 'INSERT' THEN
    v_diff := v_new;
  END IF;

  -- TG_ARGV holds the primary-key column names passed in CREATE TRIGGER
  SELECT jsonb_object_agg(k, coalesce(v_new, v_old) -> k) INTO v_key
  FROM unnest(TG_ARGV) AS k;

  INSERT INTO audit_log (table_name, op, row_key, old_row, changes)
  VALUES (TG_TABLE_NAME, TG_OP, v_key, v_old, v_diff);
  RETURN NULL;
END $$;

CREATE TRIGGER products_audit
  AFTER INSERT OR UPDATE OR DELETE ON products
  FOR EACH ROW EXECUTE FUNCTION audit_row('product_id');

CREATE TRIGGER order_items_audit
  AFTER INSERT OR UPDATE OR DELETE ON order_items
  FOR EACH ROW EXECUTE FUNCTION audit_row('order_id', 'product_id');
```

```sql
BEGIN;
UPDATE products SET price = 1199.00, stock = 10 WHERE sku = 'LAP-001';
UPDATE products SET price = price WHERE sku = 'LAP-002';                -- no change, not logged
INSERT INTO order_items VALUES (9, 4, 2, 29.90);
DELETE FROM order_items WHERE order_id = 9 AND product_id = 8;

SELECT id, table_name, op, row_key, changes FROM audit_log ORDER BY id;
SELECT old_row ->> 'price' AS old_price, changes ->> 'price' AS new_price
FROM audit_log WHERE table_name = 'products' AND row_key ->> 'product_id' = '1';
ROLLBACK;
```

```text
BEGIN
UPDATE 1
UPDATE 1
INSERT 0 1
DELETE 1
 id | table_name  |   op   |             row_key              |                               changes                                
----+-------------+--------+----------------------------------+----------------------------------------------------------------------
  1 | products    | UPDATE | {"product_id": 1}                | {"price": 1199.00, "stock": 10}
  2 | order_items | INSERT | {"order_id": 9, "product_id": 4} | {"order_id": 9, "quantity": 2, "product_id": 4, "unit_price": 29.90}
  3 | order_items | DELETE | {"order_id": 9, "product_id": 8} | (null)
(3 rows)

 old_price | new_price 
-----------+-----------
 1299.00   | 1199.00
(1 row)

ROLLBACK
```

Design notes for audit triggers:

- Use `AFTER` triggers so that the logged row is the one actually written (after `BEFORE` triggers and defaults ran),
  and so that a failing statement does not leave log rows (the log rows roll back with it anyway).
- `current_user` inside a `SECURITY DEFINER` function is the function *owner*. To log the real user use
  `session_user`, or better, an application-supplied identity set with `SET LOCAL app.user_id = '...'` and read with
  `current_setting('app.user_id', true)`. The example's default `current_user` is evaluated in the `INSERT` inside the
  definer function, so it logs the owner; fix that in production.
- `txid` (`pg_current_xact_id()`) groups all changes made by one transaction.
- Audit tables grow without bound: partition them by time and drop old partitions.

### 7.6 Use case: maintaining denormalized counters

Denormalized aggregates (an order count per customer, a total per order) make reads cheap but must be kept exact on
every insert, update and delete, including updates that *move* a row from one parent to another.

```sql
CREATE TABLE customer_stats (
    customer_id   integer PRIMARY KEY REFERENCES customers ON DELETE CASCADE,
    order_count   integer NOT NULL DEFAULT 0,
    last_order_at timestamptz
);
INSERT INTO customer_stats (customer_id, order_count, last_order_at)
SELECT c.customer_id, count(o.order_id), max(o.ordered_at)
FROM customers c LEFT JOIN orders o USING (customer_id)
GROUP BY c.customer_id;

CREATE FUNCTION maintain_customer_stats() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  IF TG_OP IN ('UPDATE', 'DELETE') THEN
    UPDATE customer_stats
       SET order_count   = order_count - 1,
           last_order_at = (SELECT max(ordered_at) FROM orders WHERE customer_id = OLD.customer_id)
     WHERE customer_id = OLD.customer_id;
  END IF;
  IF TG_OP IN ('UPDATE', 'INSERT') THEN
    INSERT INTO customer_stats AS s (customer_id, order_count, last_order_at)
    VALUES (NEW.customer_id, 1, NEW.ordered_at)
    ON CONFLICT (customer_id) DO UPDATE
       SET order_count   = s.order_count + 1,
           last_order_at = greatest(s.last_order_at, EXCLUDED.last_order_at);
  END IF;
  RETURN NULL;
END $$;

CREATE TRIGGER orders_customer_stats
  AFTER INSERT OR DELETE OR UPDATE OF customer_id, ordered_at ON orders
  FOR EACH ROW EXECUTE FUNCTION maintain_customer_stats();

BEGIN;
INSERT INTO orders (customer_id, status, ordered_at) VALUES (10, 'pending', '2026-12-01 10:00+00');
UPDATE orders SET customer_id = 10 WHERE order_id = 17;            -- move an order from customer 7 to 10
DELETE FROM orders WHERE order_id = 9;                             -- customer 7 again (cascades to items)

SELECT s.customer_id, s.order_count, s.last_order_at::date,
       (SELECT count(*) FROM orders o WHERE o.customer_id = s.customer_id) AS actual
FROM customer_stats s WHERE s.customer_id IN (7, 10) ORDER BY 1;
ROLLBACK;
```

```text
CREATE TABLE
INSERT 0 10
CREATE FUNCTION
CREATE TRIGGER
BEGIN
INSERT 0 1
UPDATE 1
DELETE 1
 customer_id | order_count | last_order_at | actual 
-------------+-------------+---------------+--------
           7 |           0 | (null)        |      0
          10 |           2 | 2026-12-01    |      2
(2 rows)

ROLLBACK
```

The `actual` column confirms the counters. Two caveats make counters harder than they look:

- **Contention.** Every new order for a customer updates the same `customer_stats` row, so concurrent transactions
  inserting orders for the same customer serialize on that row lock. For very hot counters (a global total), use
  several "slot" rows and sum them, or aggregate asynchronously.
- **Deadlocks.** Two transactions that update counters for the same parents in different orders can deadlock. Bulk
  statements touch rows in an unspecified order. See
  [Transactions, concurrency and locking](11-transactions-concurrency-and-locking.md).

Always ask first whether an index and a `count(*)` at read time would be fast enough; a counter is a cache, and
caches need invalidation logic forever after.

### 7.7 Use case: validation that constraints cannot express

`CHECK` constraints see only the row being written. Rules that involve other rows or other tables need triggers (or
application code). Two examples on the shop data: items of an order can no longer change once the order has shipped,
and ordering a product reserves stock.

```sql
CREATE FUNCTION order_items_guard() RETURNS trigger LANGUAGE plpgsql AS $$
DECLARE
  v_status text;
BEGIN
  SELECT status INTO v_status FROM orders
  WHERE order_id = coalesce(NEW.order_id, OLD.order_id)
  FOR SHARE;                                                    -- keep the status from changing under us
  IF v_status IN ('shipped', 'delivered') THEN
    RAISE EXCEPTION 'order % is %, its items cannot change', coalesce(NEW.order_id, OLD.order_id), v_status
      USING ERRCODE = 'U0001';
  END IF;

  IF TG_OP = 'INSERT' THEN
    UPDATE products SET stock = stock - NEW.quantity
    WHERE product_id = NEW.product_id AND stock >= NEW.quantity;
    IF NOT FOUND THEN
      RAISE EXCEPTION 'insufficient stock for product %', NEW.product_id
        USING ERRCODE = 'U0002';
    END IF;
  END IF;
  RETURN coalesce(NEW, OLD);
END $$;

CREATE TRIGGER order_items_guard
  BEFORE INSERT OR UPDATE OR DELETE ON order_items
  FOR EACH ROW EXECUTE FUNCTION order_items_guard();

BEGIN;
INSERT INTO order_items VALUES (13, 4, 3, 29.90);                    -- pending order: ok, stock 150 -> 147
SELECT stock FROM products WHERE product_id = 4;
INSERT INTO order_items VALUES (13, 3, 1, 649.00);                   -- product 3 has stock 0
ROLLBACK;

UPDATE order_items SET quantity = 5 WHERE order_id = 1 AND product_id = 1;   -- order 1 is delivered
DROP TRIGGER order_items_guard ON order_items;     -- keep the remaining examples independent of it
```

```text
CREATE FUNCTION
CREATE TRIGGER
BEGIN
INSERT 0 1
 stock 
-------
   147
(1 row)

ERROR:  insufficient stock for product 3
CONTEXT:  PL/pgSQL function order_items_guard() line 17 at RAISE
ROLLBACK
ERROR:  order 1 is delivered, its items cannot change
CONTEXT:  PL/pgSQL function order_items_guard() line 9 at RAISE
DROP TRIGGER
```

Note the `FOR SHARE` lock: without it, another transaction could ship the order between the check and the commit.
Validation triggers that read other tables are subject to the same race conditions as application-side checks; see
[Transactions, concurrency and locking](11-transactions-concurrency-and-locking.md).

### 7.8 Use case: preventing deletes and soft delete

A `BEFORE DELETE` trigger can forbid deletion outright, or turn a delete into an update ("soft delete"). Row-level
triggers do not fire on `TRUNCATE`, so protecting a table completely needs a statement-level `BEFORE TRUNCATE`
trigger too.

```sql
CREATE FUNCTION soft_delete_product() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  UPDATE products SET discontinued = true WHERE product_id = OLD.product_id;
  RETURN NULL;                         -- skip the actual DELETE
END $$;

CREATE TRIGGER products_soft_delete
  BEFORE DELETE ON products
  FOR EACH ROW EXECUTE FUNCTION soft_delete_product();

CREATE FUNCTION forbid() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  RAISE EXCEPTION '% on table % is not allowed', TG_OP, TG_TABLE_NAME;
END $$;

CREATE TRIGGER products_no_truncate
  BEFORE TRUNCATE ON products
  FOR EACH STATEMENT EXECUTE FUNCTION forbid();

BEGIN;
DELETE FROM products WHERE sku = 'HOM-001';
SELECT sku, discontinued FROM products WHERE sku = 'HOM-001';
TRUNCATE products CASCADE;
ROLLBACK;
```

```text
CREATE FUNCTION
CREATE TRIGGER
CREATE FUNCTION
CREATE TRIGGER
BEGIN
DELETE 0
   sku   | discontinued 
---------+--------------
 HOM-001 | t
(1 row)

NOTICE:  truncate cascades to table "order_items"
ERROR:  TRUNCATE on table products is not allowed
CONTEXT:  PL/pgSQL function forbid() line 3 at RAISE
ROLLBACK
```

`DELETE 0` reports that no row was deleted, which is accurate but may confuse an ORM that checks affected-row counts.
Soft-delete schemes also need every query (or a view such as `active_products` in section 1) to filter out the
"deleted" rows.

### 7.9 Transition tables: statement-level triggers that see all changed rows

A row-level trigger runs once per row. For a 100,000-row `INSERT ... SELECT` that means 100,000 function calls and,
for a counter, 100,000 updates of the same few rows. A statement-level `AFTER` trigger with **transition tables**
(PostgreSQL 10+, from the SQL standard) runs once and sees all affected rows as tables named in
`REFERENCING OLD TABLE AS ... NEW TABLE AS ...`:

```sql
CREATE TABLE product_units AS
SELECT p.product_id, coalesce(sum(oi.quantity), 0)::bigint AS units
FROM products p LEFT JOIN order_items oi USING (product_id)
GROUP BY p.product_id;
ALTER TABLE product_units ADD PRIMARY KEY (product_id);

CREATE FUNCTION product_units_apply() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  -- one statement for the whole batch, whatever its size
  WITH delta AS (
    SELECT product_id, sum(quantity) AS d FROM new_rows GROUP BY product_id
    UNION ALL
    SELECT product_id, -sum(quantity)     FROM old_rows GROUP BY product_id
  )
  UPDATE product_units pu SET units = pu.units + x.d
  FROM (SELECT product_id, sum(d) AS d FROM delta GROUP BY product_id) x
  WHERE pu.product_id = x.product_id AND x.d <> 0;
  RAISE NOTICE 'product_units_apply: % fired once for this statement', TG_OP;
  RETURN NULL;
END $$;

-- INSERT triggers have only a NEW TABLE and DELETE triggers only an OLD TABLE, and a function may only
-- reference transition tables that its trigger defines: hence one small function per event.
CREATE FUNCTION product_units_ins() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  UPDATE product_units pu SET units = pu.units + x.d
  FROM (SELECT product_id, sum(quantity) AS d FROM new_rows GROUP BY product_id) x
  WHERE pu.product_id = x.product_id;
  RAISE NOTICE 'INSERT trigger fired once for % rows', (SELECT count(*) FROM new_rows);
  RETURN NULL;
END $$;

CREATE FUNCTION product_units_del() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  UPDATE product_units pu SET units = pu.units - x.d
  FROM (SELECT product_id, sum(quantity) AS d FROM old_rows GROUP BY product_id) x
  WHERE pu.product_id = x.product_id;
  RAISE NOTICE 'DELETE trigger fired once for % rows', (SELECT count(*) FROM old_rows);
  RETURN NULL;
END $$;

CREATE TRIGGER oi_units_ins AFTER INSERT ON order_items
  REFERENCING NEW TABLE AS new_rows
  FOR EACH STATEMENT EXECUTE FUNCTION product_units_ins();

CREATE TRIGGER oi_units_upd AFTER UPDATE ON order_items
  REFERENCING OLD TABLE AS old_rows NEW TABLE AS new_rows
  FOR EACH STATEMENT EXECUTE FUNCTION product_units_apply();

CREATE TRIGGER oi_units_del AFTER DELETE ON order_items
  REFERENCING OLD TABLE AS old_rows
  FOR EACH STATEMENT EXECUTE FUNCTION product_units_del();
```

```text
SELECT 15
ALTER TABLE
CREATE FUNCTION
CREATE FUNCTION
CREATE FUNCTION
CREATE TRIGGER
CREATE TRIGGER
CREATE TRIGGER
```

```sql
BEGIN;
-- one unit of product 13 (Learning SQL) added to each pending or paid order: 4 rows, one trigger call
INSERT INTO order_items (order_id, product_id, quantity, unit_price)
SELECT order_id, 13, 1, 39.99 FROM orders WHERE status IN ('pending', 'paid');

UPDATE order_items SET quantity = quantity * 2 WHERE product_id IN (4, 13);

DELETE FROM order_items WHERE product_id = 13 AND order_id IN (9, 15);

SELECT pu.product_id, pu.units,
       (SELECT coalesce(sum(quantity), 0) FROM order_items oi WHERE oi.product_id = pu.product_id) AS actual
FROM product_units pu WHERE pu.product_id IN (4, 13) ORDER BY 1;
ROLLBACK;
```

```text
BEGIN
NOTICE:  INSERT trigger fired once for 4 rows
INSERT 0 4
NOTICE:  product_units_apply: UPDATE fired once for this statement
UPDATE 9
NOTICE:  DELETE trigger fired once for 2 rows
DELETE 2
 product_id | units | actual 
------------+-------+--------
          4 |     6 |      6
         13 |    12 |     12
(2 rows)

ROLLBACK
```

Rules and limits of transition tables:

- Only on `AFTER` triggers; usable in both row- and statement-level triggers, but they make the most sense at
  statement level.
- Not allowed with a column list (`UPDATE OF col`), and not on views or on triggers with more than one event
  (`INSERT OR UPDATE`): that is why the example uses one trigger per event.
- The transition table names are visible only to queries inside the trigger function; they behave like read-only
  temporary tables.
- A `MERGE` or `INSERT ... ON CONFLICT DO UPDATE` statement fires the `INSERT` and `UPDATE` statement triggers each
  with its own transition table.

### 7.10 INSTEAD OF triggers: writable complex views

An `INSTEAD OF` row trigger on a view receives the row the user tried to write and performs the real writes itself.
This makes any view writable, including joins and computed columns. The `api.products` view from section 1.8 joins
`categories` and exposes the category *name*; an insert through it must translate the name to an id:

```sql
CREATE FUNCTION api.products_write() RETURNS trigger
LANGUAGE plpgsql
SET search_path = public, pg_temp
AS $$
DECLARE
  v_category_id integer;
BEGIN
  IF TG_OP IN ('INSERT', 'UPDATE') THEN
    SELECT category_id INTO STRICT v_category_id FROM categories WHERE name = NEW.category;
  END IF;

  IF TG_OP = 'INSERT' THEN
    INSERT INTO products (sku, name, category_id, price, stock)
    VALUES (NEW.sku, NEW.name, v_category_id, NEW.price, CASE WHEN NEW.in_stock THEN 1 ELSE 0 END);
    RETURN NEW;
  ELSIF TG_OP = 'UPDATE' THEN
    UPDATE products
       SET sku = NEW.sku, name = NEW.name, category_id = v_category_id, price = NEW.price
     WHERE sku = OLD.sku;
    RETURN NEW;
  ELSE
    UPDATE products SET discontinued = true WHERE sku = OLD.sku;
    RETURN OLD;
  END IF;
EXCEPTION
  WHEN no_data_found THEN
    RAISE EXCEPTION 'unknown category "%"', NEW.category USING ERRCODE = 'foreign_key_violation';
END $$;

CREATE TRIGGER products_write
  INSTEAD OF INSERT OR UPDATE OR DELETE ON api.products
  FOR EACH ROW EXECUTE FUNCTION api.products_write();

BEGIN;
INSERT INTO api.products (sku, name, category, price, in_stock)
VALUES ('BOK-004', 'Designing Data-Intensive Applications', 'Books', 49.00, true);

UPDATE api.products SET price = price - 5, category = 'Audio' WHERE sku = 'HOM-001';
DELETE FROM api.products WHERE sku = 'KIT-003';

SELECT * FROM api.products WHERE sku IN ('BOK-004', 'HOM-001', 'KIT-003') ORDER BY sku;
INSERT INTO api.products (sku, name, category, price, in_stock) VALUES ('X-1', 'Thing', 'Garden', 1, true);
ROLLBACK;
```

```text
CREATE FUNCTION
CREATE TRIGGER
BEGIN
INSERT 0 1
UPDATE 1
DELETE 1
   sku   |                 name                  | category | price | in_stock 
---------+---------------------------------------+----------+-------+----------
 BOK-004 | Designing Data-Intensive Applications | Books    | 49.00 | t
 HOM-001 | Desk Lamp                             | Audio    | 30.00 | t
(2 rows)

ERROR:  unknown category "Garden"
CONTEXT:  PL/pgSQL function api.products_write() line 24 at RAISE
ROLLBACK
```

The deleted `KIT-003` no longer appears because the view filters discontinued products; the soft-delete trigger of
section 7.8 is not involved here, because the view's trigger issued an `UPDATE`, not a `DELETE`.
`INSTEAD OF` triggers are row-level only and cannot have `WHEN` conditions. `RETURNING` on the view works with the
values of the `NEW` row the trigger returns.

### 7.11 Trigger firing order

When several triggers of the same kind (same timing, level and event) exist on a table, PostgreSQL fires them in
**alphabetical order of their names**. There is no `FOLLOWS`/`PRECEDES` clause; naming conventions (`a10_...`,
`a20_...`) are the tool. In a chain of `BEFORE ROW` triggers, each one receives the `NEW` returned by the previous
one, and if one returns `NULL` the rest are skipped.

```sql
CREATE TABLE tag (name text);

CREATE FUNCTION tag_append() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  NEW.name := NEW.name || '>' || TG_ARGV[0];
  RETURN NEW;
END $$;

CREATE TRIGGER z_last   BEFORE INSERT ON tag FOR EACH ROW EXECUTE FUNCTION tag_append('z');
CREATE TRIGGER a_first  BEFORE INSERT ON tag FOR EACH ROW EXECUTE FUNCTION tag_append('a');
CREATE TRIGGER m_middle BEFORE INSERT ON tag FOR EACH ROW EXECUTE FUNCTION tag_append('m');

INSERT INTO tag VALUES ('start') RETURNING name;
```

```text
CREATE TABLE
CREATE FUNCTION
CREATE TRIGGER
CREATE TRIGGER
CREATE TRIGGER
    name     
-------------
 start>a>m>z
(1 row)

INSERT 0 1
```

Other engines differ: MySQL and MariaDB fire triggers in creation order unless you specify `FOLLOWS other_trigger`
or `PRECEDES other_trigger` (section 10.6); SQLite fires them in reverse creation order (an implementation detail,
not documented as guaranteed); Oracle has `FOLLOWS`/`PRECEDES`; SQL Server lets you pin only the first and last
trigger with `sp_settriggerorder`.

### 7.12 Recursion, cascades and performance

**Recursion.** A trigger whose function modifies its own table fires itself again. Nothing stops the recursion
except the stack depth limit:

```sql
CREATE TABLE counter (id int PRIMARY KEY, n int);
INSERT INTO counter VALUES (1, 0);

CREATE FUNCTION bump_again() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  UPDATE counter SET n = n + 1 WHERE id = NEW.id;
  RETURN NULL;
END $$;
CREATE TRIGGER counter_bump AFTER UPDATE ON counter FOR EACH ROW EXECUTE FUNCTION bump_again();

\set VERBOSITY terse
UPDATE counter SET n = 1 WHERE id = 1;
```

```text
CREATE TABLE
INSERT 0 1
CREATE FUNCTION
CREATE TRIGGER
ERROR:  stack depth limit exceeded
```

(`\set VERBOSITY terse` hides the hundreds of `CONTEXT` lines, one per nesting level.) Fix it by guarding with
`pg_trigger_depth()`, which returns the current nesting depth of triggers, or better by a `WHEN` condition or by
restructuring so the trigger does not write to its own table (a `BEFORE` trigger modifying `NEW` never needs to):

```sql
DROP TRIGGER counter_bump ON counter;
CREATE TRIGGER counter_bump AFTER UPDATE ON counter FOR EACH ROW
  WHEN (pg_trigger_depth() < 1)                 -- only for updates not issued by a trigger
  EXECUTE FUNCTION bump_again();

UPDATE counter SET n = 1 WHERE id = 1;
SELECT * FROM counter;
```

```text
DROP TRIGGER
CREATE TRIGGER
UPDATE 1
 id | n 
----+---
  1 | 2
(1 row)
```

**Cascades.** Triggers fire for changes made by other triggers and by foreign-key actions (`ON DELETE CASCADE` runs
as internal triggers that issue ordinary deletes). Deleting an order fires the `order_items` triggers for each
cascaded item. Long chains are hard to reason about; keep each trigger's effect local.

**Performance.** A row-level PL/pgSQL trigger adds a function call per row, plus whatever SQL it executes.
`EXPLAIN ANALYZE` reports the time spent in each trigger (timings vary from run to run):

```sql
BEGIN;
EXPLAIN (ANALYZE, COSTS OFF, SUMMARY OFF)
INSERT INTO click_log (product_id, clicked_at)
SELECT 1 + g % 15, timestamptz '2026-12-01' + g * interval '1 second' FROM generate_series(1, 20000) g;

CREATE TRIGGER click_log_audit AFTER INSERT ON click_log
  FOR EACH ROW EXECUTE FUNCTION audit_row('id');

EXPLAIN (ANALYZE, COSTS OFF, SUMMARY OFF)
INSERT INTO click_log (product_id, clicked_at)
SELECT 1 + g % 15, timestamptz '2026-12-02' + g * interval '1 second' FROM generate_series(1, 20000) g;
ROLLBACK;
```

```text
BEGIN
                                         QUERY PLAN                                         
--------------------------------------------------------------------------------------------
 Insert on click_log (actual time=54.467..54.468 rows=0.00 loops=1)
   Buffers: shared hit=80352 dirtied=182 written=182
   ->  Function Scan on generate_series g (actual time=1.728..12.340 rows=20000.00 loops=1)
         Buffers: shared hit=20011
(4 rows)

CREATE TRIGGER
                                         QUERY PLAN                                         
--------------------------------------------------------------------------------------------
 Insert on click_log (actual time=57.362..57.363 rows=0.00 loops=1)
   Buffers: shared hit=80313 dirtied=182 written=182
   ->  Function Scan on generate_series g (actual time=1.576..12.529 rows=20000.00 loops=1)
         Buffers: shared hit=20000
 Trigger click_log_audit: time=774.695 calls=20000
(5 rows)

ROLLBACK
```

The audit trigger made the insert many times slower. Note also that `AFTER ROW` events are queued in memory until the
end of the statement; a single statement changing many millions of rows with an `AFTER ROW` trigger can use a lot of
memory. Statement-level triggers with transition tables are the scalable alternative.

**Switching triggers off.** For bulk loads and repairs:

- `ALTER TABLE t DISABLE TRIGGER name | USER | ALL` (and `ENABLE`) changes the table for every session and takes a
  lock; `ALL` includes the internal foreign-key triggers (superuser only) and can leave inconsistent data.
- `SET session_replication_role = replica` disables ordinary triggers (and FK checks) for the current session only;
  triggers declared `ENABLE REPLICA` or `ENABLE ALWAYS` still fire. Logical replication workers use this mode.
- `COPY` fires triggers like `INSERT` does; `TRUNCATE` fires only `TRUNCATE` triggers.

### 7.13 Constraint triggers and deferred checks

A **constraint trigger** is an `AFTER ROW` trigger that can be `DEFERRABLE`: with `INITIALLY DEFERRED` it runs at
commit time instead of at the end of the statement. That allows checks on a state reached through several statements,
such as "every order has at least one item": inserting the order first and the items afterwards would fail an
immediate check.

```sql
CREATE FUNCTION order_has_items() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  IF NOT EXISTS (SELECT 1 FROM order_items WHERE order_id = NEW.order_id) THEN
    RAISE EXCEPTION 'order % has no items', NEW.order_id;
  END IF;
  RETURN NULL;
END $$;

CREATE CONSTRAINT TRIGGER orders_need_items
  AFTER INSERT ON orders
  DEFERRABLE INITIALLY DEFERRED
  FOR EACH ROW EXECUTE FUNCTION order_has_items();

-- Order plus items in one transaction: the check runs when forced (or at COMMIT) and passes.
BEGIN;
WITH o AS (INSERT INTO orders (customer_id, status, ordered_at)
           VALUES (8, 'pending', '2026-12-02 10:00+00') RETURNING order_id)
INSERT INTO order_items SELECT order_id, 13, 1, 39.99 FROM o;
SET CONSTRAINTS orders_need_items IMMEDIATE;      -- run the pending check now
ROLLBACK;                                         -- keep the sample data unchanged

-- Order without items: fails at COMMIT, not at INSERT.
BEGIN;
INSERT INTO orders (customer_id, status, ordered_at) VALUES (8, 'pending', '2026-12-03 10:00+00');
SELECT 'insert accepted, check pending' AS note;
COMMIT;

DROP TRIGGER orders_need_items ON orders;
```

```text
CREATE FUNCTION
CREATE TRIGGER
BEGIN
NOTICE:  INSERT trigger fired once for 1 rows
INSERT 0 1
SET CONSTRAINTS
ROLLBACK
BEGIN
INSERT 0 1
              note              
--------------------------------
 insert accepted, check pending
(1 row)

ERROR:  order 21 has no items
CONTEXT:  PL/pgSQL function order_has_items() line 4 at RAISE
DROP TRIGGER
```

(The `INSERT trigger fired once` notice comes from the transition-table trigger of section 7.9, still installed on
`order_items`.) `SET CONSTRAINTS ... IMMEDIATE` runs the pending checks at once; `COMMIT` runs them in any case, and a failure
there rolls back the whole transaction (the `COMMIT` command tag is replaced by the error). Deferred constraint triggers
fire once per inserted row at commit, so they are not free either.

### 7.14 Inspecting triggers

```sql
SELECT event_object_schema || '.' || event_object_table AS tbl, trigger_name, action_timing AS timing,
       string_agg(event_manipulation, ',' ORDER BY event_manipulation) AS events, action_orientation AS level
FROM information_schema.triggers
WHERE event_object_table IN ('orders', 'order_items', 'products')
GROUP BY 1, 2, 3, 5
ORDER BY 1, 2;
```

```text
        tbl         |       trigger_name        |   timing   |        events        |   level   
--------------------+---------------------------+------------+----------------------+-----------
 api.products       | products_write            | INSTEAD OF | DELETE,INSERT,UPDATE | ROW
 public.order_items | oi_units_del              | AFTER      | DELETE               | STATEMENT
 public.order_items | oi_units_ins              | AFTER      | INSERT               | STATEMENT
 public.order_items | oi_units_upd              | AFTER      | UPDATE               | STATEMENT
 public.order_items | order_items_audit         | AFTER      | DELETE,INSERT,UPDATE | ROW
 public.orders      | orders_customer_stats     | AFTER      | DELETE,INSERT,UPDATE | ROW
 public.orders      | orders_status_history_ins | AFTER      | INSERT               | ROW
 public.orders      | orders_status_history_upd | AFTER      | UPDATE               | ROW
 public.products    | products_audit            | AFTER      | DELETE,INSERT,UPDATE | ROW
 public.products    | products_soft_delete      | BEFORE     | DELETE               | ROW
(10 rows)
```

`information_schema.triggers` omits `TRUNCATE` triggers and constraint triggers' deferrability; `pg_trigger`
(`tgenabled`, `tgdeferrable`, `tgisinternal`) and `\d tablename` in psql show everything.

## 8. Event triggers

Event triggers fire on DDL events in the whole database rather than on data changes in one table. Only superusers
can create them, and the function returns `event_trigger`. Events:

| Event | Fires |
|---|---|
| `ddl_command_start` | Before a DDL command (`CREATE`, `ALTER`, `DROP`, `GRANT`, ...) executes |
| `ddl_command_end` | After it; `pg_event_trigger_ddl_commands()` lists what was done |
| `sql_drop` | After objects are dropped; `pg_event_trigger_dropped_objects()` lists them |
| `table_rewrite` | Before a table is rewritten by `ALTER TABLE` / `ALTER TYPE` |
| `login` | When a user connects (PostgreSQL 17+) |

Logging DDL and blocking a dangerous operation:

```sql
CREATE TABLE ddl_log (
    at        timestamptz NOT NULL DEFAULT now(),
    username  text        NOT NULL DEFAULT session_user,
    tag       text,
    object    text
);

CREATE FUNCTION log_ddl() RETURNS event_trigger LANGUAGE plpgsql AS $$
DECLARE
  r record;
BEGIN
  FOR r IN SELECT * FROM pg_event_trigger_ddl_commands() LOOP
    INSERT INTO ddl_log (tag, object) VALUES (r.command_tag, r.object_identity);
  END LOOP;
END $$;

CREATE EVENT TRIGGER log_ddl ON ddl_command_end EXECUTE FUNCTION log_ddl();

CREATE FUNCTION no_rewrites() RETURNS event_trigger LANGUAGE plpgsql AS $$
BEGIN
  RAISE EXCEPTION 'table rewrite of % blocked; schedule it in a maintenance window',
                  pg_event_trigger_table_rewrite_oid()::regclass;
END $$;

CREATE EVENT TRIGGER no_rewrites ON table_rewrite
  WHEN TAG IN ('ALTER TABLE')
  EXECUTE FUNCTION no_rewrites();

CREATE TABLE scratch (id int);
ALTER TABLE scratch ADD COLUMN note text;                  -- no rewrite needed: allowed
ALTER TABLE scratch ALTER COLUMN id TYPE bigint;           -- would rewrite: blocked
DROP TABLE scratch;
SELECT tag, object FROM ddl_log;

DROP EVENT TRIGGER no_rewrites;
DROP EVENT TRIGGER log_ddl;
```

```text
CREATE TABLE
CREATE FUNCTION
CREATE EVENT TRIGGER
CREATE FUNCTION
CREATE EVENT TRIGGER
CREATE TABLE
ALTER TABLE
ERROR:  table rewrite of scratch blocked; schedule it in a maintenance window
CONTEXT:  PL/pgSQL function no_rewrites() line 3 at RAISE
DROP TABLE
       tag       |        object        
-----------------+----------------------
 CREATE FUNCTION | public.no_rewrites()
 CREATE TABLE    | public.scratch
 ALTER TABLE     | public.scratch
(3 rows)

DROP EVENT TRIGGER
DROP EVENT TRIGGER
```

`DROP TABLE scratch` is not in the log: drops are not reported by `pg_event_trigger_ddl_commands()`; a `sql_drop`
event trigger reads them from `pg_event_trigger_dropped_objects()`. Commands that failed (the blocked `ALTER`) are
not logged either, because the log insert was rolled back with them.

Event triggers are powerful and dangerous: a buggy `ddl_command_start` trigger can make every DDL statement fail,
and a buggy `login` trigger can lock everyone out. The escape hatch is to start the server or a session with
`event_triggers = off` (a superuser setting), or single-user mode. MySQL, MariaDB and SQLite have no event triggers;
SQL Server has DDL triggers (`CREATE TRIGGER ... ON DATABASE FOR DDL_DATABASE_LEVEL_EVENTS`).

## 9. Custom aggregates and operators

### 9.1 CREATE AGGREGATE

An aggregate is defined by a **state type**, a **state transition function** called once per input row
(`sfunc(state, value) -> state`), an initial state, and an optional **final function** that turns the state into the
result. Here is a product-of-values aggregate (missing from SQL), useful for compounding growth rates:

```sql
CREATE AGGREGATE product_of(numeric) (
    SFUNC    = numeric_mul,       -- built-in function behind the * operator
    STYPE    = numeric,
    INITCOND = '1'
);

SELECT product_of(x) AS compounded FROM (VALUES (1.10), (1.05), (0.98)) v(x);
SELECT category_id, round(product_of(1 + price / 1000), 4) AS factor
FROM products GROUP BY category_id ORDER BY 1 LIMIT 3;
```

```text
CREATE AGGREGATE
 compounded 
------------
   1.131900
(1 row)

 category_id | factor  
-------------+---------
           3 | 12.1276
           4 |  1.1726
           5 |  1.3477
(3 rows)
```

`numeric_mul` is strict, so NULL inputs are skipped, like for built-in aggregates. A more realistic aggregate with a
composite state and a final function, a weighted average:

```sql
CREATE FUNCTION wavg_step(state numeric[], value numeric, weight numeric)
RETURNS numeric[] LANGUAGE sql IMMUTABLE PARALLEL SAFE
RETURN CASE WHEN value IS NULL OR weight IS NULL THEN state
            ELSE ARRAY[state[1] + value * weight, state[2] + weight] END;

CREATE FUNCTION wavg_final(state numeric[])
RETURNS numeric LANGUAGE sql IMMUTABLE PARALLEL SAFE
RETURN CASE WHEN state[2] = 0 THEN NULL ELSE round(state[1] / state[2], 2) END;

CREATE FUNCTION wavg_combine(a numeric[], b numeric[])
RETURNS numeric[] LANGUAGE sql IMMUTABLE PARALLEL SAFE
RETURN ARRAY[a[1] + b[1], a[2] + b[2]];

CREATE AGGREGATE weighted_avg(numeric, numeric) (
    SFUNC       = wavg_step,
    STYPE       = numeric[],
    FINALFUNC   = wavg_final,
    COMBINEFUNC = wavg_combine,     -- lets partial aggregates be merged: enables parallel aggregation
    INITCOND    = '{0,0}',
    PARALLEL    = SAFE
);

-- Average price per category weighted by units in stock, vs the plain average price
SELECT c.name,
       weighted_avg(p.price, p.stock) AS stock_weighted,
       round(avg(p.price), 2)         AS plain
FROM products p JOIN categories c USING (category_id)
GROUP BY c.name ORDER BY c.name;
```

```text
CREATE FUNCTION
CREATE FUNCTION
CREATE FUNCTION
CREATE AGGREGATE
    name     | stock_weighted |  plain  
-------------+----------------+---------
 Accessories |          46.43 |   54.80
 Audio       |         144.38 |  164.00
 Books       |          40.99 |   36.49
 Home        |          35.00 |   35.00
 Kitchen     |          99.20 |  167.67
 Laptops     |        1563.71 | 1382.33
(6 rows)
```

Custom aggregates work everywhere built-in ones do, including `FILTER`, `ORDER BY` inside the call, and as window
functions (`OVER (...)`); a moving-window aggregate can additionally declare an inverse function (`MSFUNC`/`MINVFUNC`)
so that sliding frames are computed incrementally. `CREATE AGGREGATE` also supports ordered-set aggregates
(`WITHIN GROUP`). Window functions are covered in [Window functions and CTEs](06-window-functions-and-ctes.md).

```sql
SELECT order_id, quantity, unit_price,
       weighted_avg(unit_price, quantity) OVER (ORDER BY order_id, product_id) AS running_wavg
FROM order_items WHERE product_id = 1;
```

```text
 order_id | quantity | unit_price | running_wavg 
----------+----------+------------+--------------
        1 |        1 |    1299.00 |      1299.00
        7 |        1 |    1249.00 |      1274.00
       18 |        1 |    1299.00 |      1282.33
(3 rows)
```

MariaDB has `CREATE AGGREGATE FUNCTION` with a `FETCH GROUP NEXT ROW` loop in its SQL dialect (section 10.7);
MySQL has no SQL-level user-defined aggregates (only loadable C/C++ UDFs); SQLite allows application-defined
aggregates from the host language (section 11.4).

### 9.2 CREATE OPERATOR

An operator is syntactic sugar over a function. Names are built from the characters
`` + - * / < > = ~ ! @ # % ^ & | ` ? ``, with some restrictions. A case- and whitespace-insensitive text equality:

```sql
CREATE FUNCTION loose_eq(a text, b text) RETURNS boolean
LANGUAGE sql IMMUTABLE STRICT PARALLEL SAFE
RETURN lower(btrim(a)) = lower(btrim(b));

CREATE OPERATOR === (
    LEFTARG    = text,
    RIGHTARG   = text,
    FUNCTION   = loose_eq,
    COMMUTATOR = ===
);

SELECT name FROM customers WHERE email === '  ALICE@Example.com ';
SELECT 'Paris' === 'paris ' AS same, 'Paris' === 'Rome' AS different;
```

```text
CREATE FUNCTION
CREATE OPERATOR
     name     
--------------
 Alice Martin
(1 row)

 same | different 
------+-----------
 t    | f
(1 row)
```

Optional clauses (`NEGATOR`, `RESTRICT`, `JOIN`, `HASHES`, `MERGES`) give the planner selectivity estimates and
allow hash and merge joins. Making an operator usable in an index needs an operator class
([Indexes, query planning and performance](10-indexes-query-planning-and-performance.md)). Use custom operators
sparingly: `email === x` is shorter than `loose_eq(email, x)` but much harder to look up for the next reader. They
shine with custom types (extensions such as PostGIS, `ltree`, `pg_trgm` and `hstore` define dozens).

## 10. MySQL and MariaDB stored programs

MySQL and MariaDB implement stored procedures, stored functions, triggers and scheduled events in a language close to
the SQL/PSM standard. The concepts map onto PostgreSQL's, but the details differ in ways that bite when porting.

| Concept | PostgreSQL 19 | MySQL 8.4 / MariaDB 11.4 |
|---|---|---|
| Procedural language | PL/pgSQL (plus Python, Perl, Tcl, C...) | One SQL/PSM dialect (MariaDB also an Oracle-compatible mode) |
| Body delimiter in scripts | Dollar quoting `$$ ... $$` | `DELIMITER //` client command |
| Procedures return result sets | Only via OUT params or refcursors | Any `SELECT` in a procedure is sent to the client |
| Functions returning tables | Yes (`SETOF`, `TABLE`) | No, scalar only |
| Transaction control in procedures | Yes, when called outside a transaction block | Yes; never in functions or triggers |
| Trigger levels | Row and statement | Row only |
| `INSTEAD OF` triggers on views | Yes | No |
| Triggers fired by FK cascades | Yes | **No** |
| Several events in one trigger | `INSERT OR UPDATE OR DELETE` | No (one event per trigger) |
| Trigger ordering | Alphabetical by name | Creation order; `FOLLOWS` / `PRECEDES` |
| Error raising | `RAISE EXCEPTION ... USING ERRCODE` | `SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = ...` |
| Error catching | `EXCEPTION WHEN ...` block (subtransaction) | `DECLARE ... HANDLER` |
| Dynamic SQL | `EXECUTE format(...) USING` | `PREPARE ... FROM @sql; EXECUTE ... USING @v` (procedures only) |
| Scheduler | None built in (`pg_cron` extension) | `CREATE EVENT` |

### 10.1 DELIMITER and a first procedure

The `mysql` and `mariadb` command-line clients split input on `;`. A procedure body contains semicolons, so before
creating one you change the client's statement delimiter with `DELIMITER` (a client command, not SQL; GUI tools and
drivers that send one statement at a time do not need it). Parameters are `IN` (default), `OUT` or `INOUT`; OUT
values are retrieved through session (user) variables such as `@n`.

MySQL 8.4:

```sql
DELIMITER //
CREATE PROCEDURE customer_orders(IN p_email VARCHAR(255), OUT p_count INT, OUT p_total DECIMAL(12,2))
READS SQL DATA
BEGIN
  SELECT o.order_id, o.status, DATE(o.ordered_at) AS ordered
  FROM orders o JOIN customers c ON c.customer_id = o.customer_id
  WHERE c.email = p_email
  ORDER BY o.ordered_at;                       -- returned to the client as a result set

  SELECT COUNT(DISTINCT o.order_id), COALESCE(SUM(oi.quantity * oi.unit_price), 0)
    INTO p_count, p_total
  FROM orders o
  JOIN customers c ON c.customer_id = o.customer_id
  LEFT JOIN order_items oi ON oi.order_id = o.order_id
  WHERE c.email = p_email AND o.status <> 'cancelled';
END //
DELIMITER ;

CALL customer_orders('alice@example.com', @n, @total);
SELECT @n AS orders, @total AS total;
```

```text
+----------+-----------+------------+
| order_id | status    | ordered    |
+----------+-----------+------------+
|        1 | delivered | 2026-01-05 |
|        3 | delivered | 2026-02-02 |
|       10 | delivered | 2026-06-01 |
|       18 | pending   | 2026-11-20 |
+----------+-----------+------------+
+--------+---------+
| orders | total   |
+--------+---------+
|      4 | 2936.89 |
+--------+---------+
```

A procedure can return any number of result sets, and their shape can vary between calls; drivers expose them with
"next result" APIs. This is the idiomatic way to return rows from MySQL procedures, since functions cannot return
tables.

### 10.2 Variables, control flow and loops

Local variables are declared with `DECLARE` at the start of a `BEGIN ... END` block, in a fixed order: variables and
conditions first, then cursors, then handlers. They are distinct from session variables (`@name`), which need no
declaration, are untyped, and live until the session ends: an `@var` typo silently creates a new NULL variable.
Control flow: `IF ... ELSEIF ... END IF`, `CASE`, labelled `LOOP` with `LEAVE` (exit) and `ITERATE` (continue),
`WHILE ... DO ... END WHILE` and `REPEAT ... UNTIL ... END REPEAT`.

MySQL 8.4:

```sql
DELIMITER //
CREATE PROCEDURE price_ladder(IN p_start DECIMAL(10,2), IN p_steps INT)
BEGIN
  DECLARE i INT DEFAULT 0;
  DECLARE v_price DECIMAL(10,2) DEFAULT p_start;
  DECLARE v_out TEXT DEFAULT '';

  ladder: LOOP
    SET i = i + 1;
    IF i > p_steps THEN
      LEAVE ladder;
    END IF;
    IF i = 2 THEN
      ITERATE ladder;                 -- skip step 2
    END IF;
    SET v_price = ROUND(v_price * 1.1, 2);
    SET v_out = CONCAT(v_out, IF(v_out = '', '', ' -> '), v_price);
  END LOOP ladder;

  WHILE v_price > p_start DO
    SET v_price = v_price - 50;
  END WHILE;

  SELECT v_out AS ladder, v_price AS after_while;
END //
DELIMITER ;

CALL price_ladder(100, 5);
```

```text
+--------------------------------------+-------------+
| ladder                               | after_while |
+--------------------------------------+-------------+
| 110.00 -> 121.00 -> 133.10 -> 146.41 |       96.41 |
+--------------------------------------+-------------+
```

### 10.3 Stored functions and DETERMINISTIC

A stored function returns a scalar and is usable in any expression. It must declare its characteristics:
`DETERMINISTIC` or `NOT DETERMINISTIC` (the default), and its data access: `CONTAINS SQL` (default), `NO SQL`,
`READS SQL DATA` or `MODIFIES SQL DATA`. With binary logging on (the default in MySQL 8.4) and
`log_bin_trust_function_creators = 0`, MySQL refuses to create a function that does not declare at least one of
`DETERMINISTIC`, `NO SQL` or `READS SQL DATA`, because a non-deterministic function that modifies data could
replicate differently in statement-based replication:

MySQL 8.4:

```sql
CREATE FUNCTION vat(p DECIMAL(10,2)) RETURNS DECIMAL(10,2)
RETURN ROUND(p * 1.22, 2);

CREATE FUNCTION vat(p DECIMAL(10,2)) RETURNS DECIMAL(10,2)
DETERMINISTIC NO SQL
RETURN ROUND(p * 1.22, 2);

DELIMITER //
CREATE FUNCTION order_total(p_order_id INT) RETURNS DECIMAL(12,2)
READS SQL DATA
BEGIN
  DECLARE v_total DECIMAL(12,2);
  SELECT COALESCE(SUM(quantity * unit_price), 0) INTO v_total
  FROM order_items WHERE order_id = p_order_id;
  RETURN v_total;
END //
DELIMITER ;

SELECT order_id, status, order_total(order_id) AS total, vat(order_total(order_id)) AS with_vat
FROM orders WHERE customer_id = 1 ORDER BY order_id;
```

```text
ERROR 1418 (HY000) at line 1: This function has none of DETERMINISTIC, NO SQL, or READS SQL DATA in its declaration and binary logging is enabled (you *might* want to use the less safe log_bin_trust_function_creators variable)
+----------+-----------+---------+----------+
| order_id | status    | total   | with_vat |
+----------+-----------+---------+----------+
|        1 | delivered | 1328.90 |  1621.26 |
|        3 | delivered |  180.00 |   219.60 |
|       10 | delivered |   39.99 |    48.79 |
|       18 | pending   | 1388.00 |  1693.36 |
+----------+-----------+---------+----------+
```

Unlike PostgreSQL's volatility labels, MySQL's `DETERMINISTIC` is mainly used for replication safety and is barely
used by the optimizer: a deterministic function in a `WHERE` clause is still called per row, and it cannot back an
index directly. MySQL's equivalent of an expression index is a *functional key part* or an indexed generated column,
and both accept only built-in deterministic functions, never stored functions. Declaring a non-deterministic function
`DETERMINISTIC` is still a lie that can make statement-based replicas diverge from the source.

Other restrictions on stored functions: no result sets, no `COMMIT`/`ROLLBACK`/`START TRANSACTION`, no dynamic SQL
(`PREPARE`), and a function cannot modify a table that the calling statement reads or writes.

### 10.4 Cursors and handlers

Errors and "no more rows" conditions are handled by **handlers** declared at the start of a block:
`DECLARE {CONTINUE | EXIT} HANDLER FOR condition statement`. A `CONTINUE` handler runs its statement and resumes
after the failing statement; an `EXIT` handler runs and then leaves the enclosing block. Conditions are an SQLSTATE
(`SQLSTATE '23000'`), a MySQL error number (`1062`), a named condition (`DECLARE dup CONDITION FOR 1062`), or the
classes `SQLWARNING`, `NOT FOUND` and `SQLEXCEPTION`.

The cursor loop idiom uses a `CONTINUE HANDLER FOR NOT FOUND` to set a flag:

MySQL 8.4:

```sql
CREATE TABLE restock_log (sku VARCHAR(20), added INT, logged_at DATETIME DEFAULT CURRENT_TIMESTAMP);

DELIMITER //
CREATE PROCEDURE restock_low(IN p_threshold INT, IN p_target INT)
MODIFIES SQL DATA
BEGIN
  DECLARE v_done BOOL DEFAULT FALSE;
  DECLARE v_id INT;
  DECLARE v_sku VARCHAR(20);
  DECLARE v_stock INT;
  DECLARE cur CURSOR FOR
    SELECT product_id, sku, stock FROM products
    WHERE stock < p_threshold AND NOT discontinued
    ORDER BY sku;
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET v_done = TRUE;

  OPEN cur;
  read_loop: LOOP
    FETCH cur INTO v_id, v_sku, v_stock;
    IF v_done THEN
      LEAVE read_loop;
    END IF;
    UPDATE products SET stock = p_target WHERE product_id = v_id;
    INSERT INTO restock_log (sku, added) VALUES (v_sku, p_target - v_stock);
  END LOOP;
  CLOSE cur;

  SELECT sku, added FROM restock_log ORDER BY sku;
END //
DELIMITER ;

START TRANSACTION;
CALL restock_low(10, 20);
ROLLBACK;
```

```text
+---------+-------+
| sku     | added |
+---------+-------+
| KIT-001 |    12 |
| LAP-002 |    15 |
+---------+-------+
```

(As always, the set-based version, one `UPDATE` plus one `INSERT ... SELECT`, is faster; the loop is here to show
the mechanics.) A transactional procedure with an `EXIT` handler that rolls back, logs the diagnostics, and re-raises
with `RESIGNAL`:

MySQL 8.4:

```sql
DELIMITER //
CREATE PROCEDURE place_order(IN p_customer_id INT, IN p_product_id INT, IN p_qty INT, OUT p_order_id INT)
MODIFIES SQL DATA
BEGIN
  DECLARE v_state CHAR(5);
  DECLARE v_msg   TEXT;
  DECLARE EXIT HANDLER FOR SQLEXCEPTION
  BEGIN
    GET DIAGNOSTICS CONDITION 1 v_state = RETURNED_SQLSTATE, v_msg = MESSAGE_TEXT;
    ROLLBACK;
    SELECT CONCAT('place_order failed: ', v_state, ' ', v_msg) AS diagnostics;
    RESIGNAL;                               -- re-raise the original error to the caller
  END;

  START TRANSACTION;
  INSERT INTO orders (customer_id, status, ordered_at) VALUES (p_customer_id, 'pending', '2026-12-05 10:00:00');
  SET p_order_id = LAST_INSERT_ID();
  INSERT INTO order_items (order_id, product_id, quantity, unit_price)
  SELECT p_order_id, product_id, p_qty, price FROM products WHERE product_id = p_product_id;
  UPDATE products SET stock = stock - p_qty WHERE product_id = p_product_id;   -- CHECK (stock >= 0)
  COMMIT;
END //
DELIMITER ;

CALL place_order(3, 2, 2, @id);              -- ProBook 16 has stock 5: succeeds
SET @first_id = @id;
SELECT @id AS new_order, (SELECT stock FROM products WHERE product_id = 2) AS stock_left;

CALL place_order(3, 2, 10, @id);             -- violates CHECK (stock >= 0)
SELECT COUNT(*) AS orders_now FROM orders;

-- undo the successful call so later examples see the original data
DELETE FROM orders WHERE order_id = @first_id;
UPDATE products SET stock = 5 WHERE product_id = 2;
```

```text
+-----------+------------+
| new_order | stock_left |
+-----------+------------+
|        19 |          3 |
+-----------+------------+
+--------------------------------------------------------------------------+
| diagnostics                                                              |
+--------------------------------------------------------------------------+
| place_order failed: HY000 Check constraint 'products_chk_2' is violated. |
+--------------------------------------------------------------------------+
ERROR 3819 (HY000) at line 29: Check constraint 'products_chk_2' is violated.
+------------+
| orders_now |
+------------+
|         19 |
+------------+
```

The failed call left no trace: the handler rolled back the order header that had already been inserted. Note that
`START TRANSACTION` inside a procedure implicitly commits any transaction the caller had open, which is a frequent
source of surprises; procedures that manage their own transactions should document it.

### 10.5 SIGNAL: raising errors

`SIGNAL` raises an error (or warning) with an SQLSTATE and optional fields. SQLSTATE `'45000'` means "unhandled
user-defined exception"; codes starting with `'01'` are warnings.

MySQL 8.4:

```sql
DELIMITER //
CREATE PROCEDURE set_status(IN p_order_id INT, IN p_status VARCHAR(20))
MODIFIES SQL DATA
proc: BEGIN
  DECLARE v_current VARCHAR(20);
  SELECT status INTO v_current FROM orders WHERE order_id = p_order_id;
  IF v_current IS NULL THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'order not found', MYSQL_ERRNO = 5001;
  ELSEIF v_current IN ('delivered', 'cancelled') THEN
    SIGNAL SQLSTATE '45000'
      SET MESSAGE_TEXT = 'order is closed and cannot change status', MYSQL_ERRNO = 5002;
  ELSEIF v_current = p_status THEN
    SIGNAL SQLSTATE '01000' SET MESSAGE_TEXT = 'status unchanged';   -- a warning: execution continues
    LEAVE proc;
  END IF;
  UPDATE orders SET status = p_status WHERE order_id = p_order_id;
END proc //
DELIMITER ;

CALL set_status(999, 'paid');
CALL set_status(1, 'paid');
CALL set_status(13, 'pending');
```

```text
ERROR 5001 (45000) at line 20: order not found
ERROR 5002 (45000) at line 21: order is closed and cannot change status
Warning (Code 1642): status unchanged
```

The warning is visible only because the procedure leaves right after raising it: each later statement in the
procedure would clear the diagnostics area. `MESSAGE_TEXT` is limited to 128 characters. To include values in the message, build it in a variable first
(`SET v_msg = CONCAT(...)` then `SIGNAL ... SET MESSAGE_TEXT = v_msg`): `SIGNAL` accepts only literals and variables,
not expressions.

### 10.6 Triggers in MySQL and MariaDB

```text
CREATE [DEFINER = user] TRIGGER [IF NOT EXISTS] name
  {BEFORE | AFTER} {INSERT | UPDATE | DELETE} ON table
  FOR EACH ROW
  [{FOLLOWS | PRECEDES} other_trigger]
  statement-or-BEGIN...END
```

Triggers are always row-level. `NEW.col` and `OLD.col` refer to the row; in a `BEFORE` trigger you change the row
with `SET NEW.col = ...`. There is no `WHEN` clause (use `IF` in the body) and no `RETURN NULL` to skip a row (raise
an error with `SIGNAL` instead). For `updated_at`, MySQL has a column attribute that makes a trigger unnecessary:
`updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP`.

A validation trigger and a stock-keeping trigger, with an explicit order:

MySQL 8.4:

```sql
DELIMITER //
CREATE TRIGGER oi_validate BEFORE INSERT ON order_items
FOR EACH ROW
BEGIN
  DECLARE v_status VARCHAR(20);
  DECLARE v_msg VARCHAR(128);
  SELECT status INTO v_status FROM orders WHERE order_id = NEW.order_id;
  IF v_status IN ('shipped', 'delivered', 'cancelled') THEN
    SET v_msg = CONCAT('order ', NEW.order_id, ' is ', v_status);
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = v_msg;
  END IF;
  IF NEW.unit_price IS NULL THEN
    SET NEW.unit_price = (SELECT price FROM products WHERE product_id = NEW.product_id);
  END IF;
END //

CREATE TRIGGER oi_reserve_stock BEFORE INSERT ON order_items
FOR EACH ROW FOLLOWS oi_validate
BEGIN
  UPDATE products SET stock = stock - NEW.quantity WHERE product_id = NEW.product_id;
END //
DELIMITER ;

START TRANSACTION;
INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES (13, 4, 2, NULL);
SELECT order_id, product_id, quantity, unit_price FROM order_items WHERE order_id = 13;
SELECT stock FROM products WHERE product_id = 4;
INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES (1, 4, 1, 29.90);
ROLLBACK;

SELECT TRIGGER_NAME, ACTION_TIMING, EVENT_MANIPULATION, ACTION_ORDER
FROM information_schema.TRIGGERS WHERE TRIGGER_SCHEMA = 'g12' ORDER BY ACTION_ORDER;
```

```text
+----------+------------+----------+------------+
| order_id | product_id | quantity | unit_price |
+----------+------------+----------+------------+
|       13 |          4 |        2 |      29.90 |
|       13 |          9 |        1 |     399.00 |
|       13 |         11 |        1 |      45.00 |
+----------+------------+----------+------------+
+-------+
| stock |
+-------+
|   148 |
+-------+
ERROR 1644 (45000) at line 28: order 1 is delivered
+------------------+---------------+--------------------+--------------+
| TRIGGER_NAME     | ACTION_TIMING | EVENT_MANIPULATION | ACTION_ORDER |
+------------------+---------------+--------------------+--------------+
| oi_validate      | BEFORE        | INSERT             |            1 |
| oi_reserve_stock | BEFORE        | INSERT             |            2 |
+------------------+---------------+--------------------+--------------+
```

The first insert passed `unit_price` as NULL into a `NOT NULL` column and still succeeded: `NOT NULL` is checked
after `BEFORE` triggers run, so the trigger could fill the value in.

Two MySQL/MariaDB trigger limitations matter in practice.

**A trigger cannot modify the table it is defined on** (nor a table the triggering statement is using). The recursion
problem of section 7.12 is therefore impossible, but so is any trigger that, for example, maintains a sibling row in
the same table:

MySQL 8.4:

```sql
CREATE TRIGGER products_touch AFTER UPDATE ON products
FOR EACH ROW UPDATE products SET stock = stock WHERE product_id = NEW.product_id;

UPDATE products SET price = price WHERE product_id = 1;
DROP TRIGGER products_touch;
```

```text
ERROR 1442 (HY000) at line 4: Can't update table 'products' in stored function/trigger because it is already used by statement which invoked this stored function/trigger.
```

**Foreign-key cascades do not fire triggers.** `ON DELETE CASCADE` and `ON UPDATE CASCADE` are executed inside the
InnoDB storage engine, below the SQL layer where triggers live. An audit or counter trigger on `order_items` is
silently bypassed when an order is deleted:

MySQL 8.4:

```sql
CREATE TABLE oi_deleted (order_id INT, product_id INT);
CREATE TRIGGER oi_log_delete AFTER DELETE ON order_items
FOR EACH ROW INSERT INTO oi_deleted VALUES (OLD.order_id, OLD.product_id);

START TRANSACTION;
DELETE FROM order_items WHERE order_id = 6;        -- direct delete: 2 rows logged
DELETE FROM orders WHERE order_id = 7;             -- cascades to 3 items: nothing logged
SELECT * FROM oi_deleted;
ROLLBACK;
```

```text
+----------+------------+
| order_id | product_id |
+----------+------------+
|        6 |          9 |
|        6 |         10 |
+----------+------------+
```

MariaDB 11.4 behaves the same (verified with the same script). If you rely on
triggers for audit or counters in MySQL or MariaDB, replace cascading foreign keys with explicit deletes (perhaps in a
procedure), or put the trigger on the parent table.

Other differences: no statement-level triggers and no transition tables, no `INSTEAD OF` triggers (so views with
joins stay read-only for the columns of more than one table), no `TRUNCATE` triggers (`TRUNCATE` fires nothing), and
triggers cannot use `COMMIT`, `ROLLBACK`, `PREPARE` or return result sets. Any error raised in a `BEFORE` or `AFTER`
trigger fails the statement; with InnoDB the statement's changes are rolled back.

### 10.7 Dynamic SQL

Dynamic SQL uses server-side prepared statements, available in procedures (not in functions or triggers).
Identifiers must be quoted by hand (backticks, doubling any backtick inside); values should be passed with `USING`
and user variables:

MySQL 8.4:

```sql
DELIMITER //
CREATE PROCEDURE count_where(IN p_table VARCHAR(64), IN p_column VARCHAR(64), IN p_value VARCHAR(255))
READS SQL DATA
BEGIN
  SET @sql = CONCAT('SELECT COUNT(*) AS n FROM `', REPLACE(p_table, '`', '``'),
                    '` WHERE `', REPLACE(p_column, '`', '``'), '` = ?');
  SET @v = p_value;
  PREPARE stmt FROM @sql;
  EXECUTE stmt USING @v;
  DEALLOCATE PREPARE stmt;
END //
DELIMITER ;

CALL count_where('customers', 'country', 'IT');
CALL count_where('customers', 'country', 'IT'' OR ''1''=''1');
CALL count_where('customers` WHERE 1=1 --', 'country', 'IT');
```

```text
+---+
| n |
+---+
| 2 |
+---+
+---+
| n |
+---+
| 0 |
+---+
ERROR 1146 (42S02) at line 16: Table 'g12.customers` WHERE 1=1 --' doesn't exist
```

### 10.8 MariaDB differences

MariaDB shares MySQL's stored-program language and most behaviour above; the main differences:

| Feature | MySQL 8.4 | MariaDB 11.4 |
|---|---|---|
| `CREATE OR REPLACE PROCEDURE / FUNCTION / TRIGGER` | No (`DROP ... IF EXISTS` then `CREATE`) | Yes |
| `CREATE ... IF NOT EXISTS` for routines and triggers | Yes | Yes |
| Oracle-compatible PL/SQL syntax | No | `SET sql_mode = ORACLE`: `CREATE PACKAGE`, `%TYPE`, `%ROWTYPE`, `EXCEPTION WHEN`, `:=` |
| User-defined aggregate functions in SQL | No (C UDFs only) | `CREATE AGGREGATE FUNCTION` with `FETCH GROUP NEXT ROW` |
| `%TYPE` / `ROW TYPE OF` anchored declarations | No | Yes (`DECLARE v TYPE OF products.price`) |
| Event scheduler default | `ON` | `OFF` (`SET GLOBAL event_scheduler = ON`) |
| Binary log default (and so the 1418 error for functions) | On | Off |

MariaDB 11.4, with `CREATE OR REPLACE`, an anchored type, and a stored aggregate:

```sql
DELIMITER //
CREATE OR REPLACE FUNCTION price_band(p TYPE OF products.price) RETURNS VARCHAR(10)
DETERMINISTIC NO SQL
BEGIN
  RETURN CASE WHEN p < 50 THEN 'budget' WHEN p < 500 THEN 'mid' ELSE 'premium' END;
END //

CREATE OR REPLACE AGGREGATE FUNCTION geo_mean(x DOUBLE) RETURNS DOUBLE
BEGIN
  DECLARE v_log_sum DOUBLE DEFAULT 0;
  DECLARE v_n INT DEFAULT 0;
  DECLARE CONTINUE HANDLER FOR NOT FOUND RETURN IF(v_n = 0, NULL, EXP(v_log_sum / v_n));
  LOOP
    FETCH GROUP NEXT ROW;
    IF x IS NOT NULL THEN
      SET v_log_sum = v_log_sum + LN(x), v_n = v_n + 1;
    END IF;
  END LOOP;
END //
DELIMITER ;

SELECT price_band(price) AS band, COUNT(*) AS n, ROUND(geo_mean(price), 2) AS geo_mean, ROUND(AVG(price), 2) AS mean
FROM products GROUP BY band ORDER BY MIN(price);
```

```text
+---------+---+----------+---------+
| band    | n | geo_mean | mean    |
+---------+---+----------+---------+
| budget  | 6 |    32.79 |   34.98 |
| mid     | 6 |   114.61 |  155.00 |
| premium | 3 |  1228.46 | 1382.33 |
+---------+---+----------+---------+
```

And the Oracle mode, which accepts PL/SQL-style blocks (useful when migrating from Oracle):

MariaDB 11.4:

```sql
SET sql_mode = ORACLE;
DELIMITER //
CREATE OR REPLACE PROCEDURE stock_report(p_category IN INT) AS
  v_name  products.name%TYPE;
  v_total NUMBER := 0;
  CURSOR c IS SELECT name, stock FROM products WHERE category_id = p_category ORDER BY name;
BEGIN
  FOR r IN c LOOP
    v_total := v_total + r.stock;
    v_name := r.name;
  END LOOP;
  SELECT v_total AS total_stock, v_name AS last_name;
EXCEPTION
  WHEN OTHERS THEN
    SELECT 'error' AS result;
END;
//
DELIMITER ;
CALL stock_report(4);
```

```text
+-------------+----------------+
| total_stock | last_name      |
+-------------+----------------+
|         290 | Wireless Mouse |
+-------------+----------------+
```

## 11. SQLite: triggers and application-defined functions

SQLite is an embedded library; there is no server process to run stored procedures, and SQLite has **no stored
procedures or stored functions** in SQL. Its server-side logic is limited to views, triggers, and functions that the
host application registers in its own process.

### 11.1 Triggers

```text
CREATE [TEMP] TRIGGER [IF NOT EXISTS] name
  [BEFORE | AFTER | INSTEAD OF] {DELETE | INSERT | UPDATE [OF column, ...]} ON table
  [FOR EACH ROW]
  [WHEN expression]
BEGIN
  statement; ...
END;
```

Triggers are always row-level (`FOR EACH ROW` is optional and implied). The body is a list of `INSERT` (including
upserts), `UPDATE`, `DELETE` and `SELECT` statements referring to `NEW.col` and `OLD.col`, without `WITH` clauses or
`RETURNING`; there are no variables or control flow, so conditions go into `WHEN` clauses or `WHERE` clauses of the statements. A `BEFORE`
trigger cannot change `NEW` directly; the idiom is an `AFTER` trigger that updates the row, which works because
recursive triggers are off by default. Errors are raised with the `RAISE()` function, which is only valid inside
triggers:

| `RAISE(...)` | Effect |
|---|---|
| `RAISE(IGNORE)` | Skip the rest of this trigger and the current row's operation; the statement continues |
| `RAISE(ABORT, msg)` | Undo the current statement's changes, keep the transaction (the default conflict behaviour) |
| `RAISE(FAIL, msg)` | Stop the statement, keep changes it already made to earlier rows |
| `RAISE(ROLLBACK, msg)` | Roll back the whole transaction |

SQLite 3.55:

```sql
ALTER TABLE customers ADD COLUMN updated_at TEXT;

CREATE TRIGGER customers_updated_at AFTER UPDATE ON customers
FOR EACH ROW
WHEN NEW.updated_at IS OLD.updated_at            -- not when the trigger's own UPDATE sets it
BEGIN
  UPDATE customers SET updated_at = strftime('%Y-%m-%d %H:%M:%f', 'now') WHERE customer_id = NEW.customer_id;
END;

CREATE TRIGGER order_items_closed BEFORE INSERT ON order_items
FOR EACH ROW
WHEN (SELECT status FROM orders WHERE order_id = NEW.order_id) IN ('shipped', 'delivered', 'cancelled')
BEGIN
  SELECT RAISE(ABORT, 'order is closed');
END;

CREATE TRIGGER orders_no_delete BEFORE DELETE ON orders
FOR EACH ROW WHEN OLD.status <> 'cancelled'
BEGIN
  SELECT RAISE(ABORT, 'only cancelled orders can be deleted');
END;

BEGIN;
UPDATE customers SET city = 'Lyon' WHERE customer_id = 1;
SELECT customer_id, city, updated_at IS NOT NULL AS touched FROM customers WHERE customer_id IN (1, 2);
INSERT INTO order_items VALUES (1, 4, 1, 29.90);
DELETE FROM orders WHERE order_id = 1;
ROLLBACK;
```

```text
╭─────────────┬───────┬─────────╮
│ customer_id │ city  │ touched │
╞═════════════╪═══════╪═════════╡
│           1 │ Lyon  │       1 │
│           2 │ Milan │       0 │
╰─────────────┴───────┴─────────╯
Error near line 26: order is closed
Error near line 27: only cancelled orders can be deleted
```

(`IS` is SQLite's null-safe equality, like `IS NOT DISTINCT FROM`.) Unlike MySQL, SQLite fires triggers for
foreign-key cascade actions (when `PRAGMA foreign_keys = ON`), and the `WHEN` clause can contain subqueries.

### 11.2 INSTEAD OF triggers on views

Since SQLite views are read-only, `INSTEAD OF` triggers are the only way to write through them:

SQLite 3.55:

```sql
CREATE VIEW product_catalog AS
SELECT p.sku, p.name, c.name AS category, p.price
FROM products p JOIN categories c USING (category_id);

CREATE TRIGGER product_catalog_upd INSTEAD OF UPDATE OF price, category ON product_catalog
BEGIN
  UPDATE products
     SET price = NEW.price,
         category_id = (SELECT category_id FROM categories WHERE name = NEW.category)
   WHERE sku = OLD.sku;
END;

BEGIN;
UPDATE product_catalog SET price = 32.5, category = 'Home' WHERE sku = 'HOM-001';
SELECT * FROM product_catalog WHERE sku = 'HOM-001';
ROLLBACK;
```

```text
╭─────────┬───────────┬──────────┬───────╮
│   sku   │   name    │ category │ price │
╞═════════╪═══════════╪══════════╪═══════╡
│ HOM-001 │ Desk Lamp │ Home     │  32.5 │
╰─────────┴───────────┴──────────┴───────╯
```

### 11.3 Recursive triggers

By default a trigger's statements do not fire the *same* trigger again (other triggers do fire). With
`PRAGMA recursive_triggers = ON` they do, up to `SQLITE_MAX_TRIGGER_DEPTH` (1000 by default):

SQLite 3.55:

```sql
CREATE TABLE counter (id INTEGER PRIMARY KEY, n INTEGER);
INSERT INTO counter VALUES (1, 0);
CREATE TRIGGER counter_bump AFTER UPDATE ON counter
BEGIN
  UPDATE counter SET n = n + 1 WHERE id = NEW.id;
END;

UPDATE counter SET n = 1 WHERE id = 1;
SELECT n AS without_recursion FROM counter;

PRAGMA recursive_triggers = ON;
UPDATE counter SET n = 1 WHERE id = 1;
SELECT n AS with_recursion FROM counter;
```

```text
╭───────────────────╮
│ without_recursion │
╞═══════════════════╡
│                 2 │
╰───────────────────╯
Error near line 12: triggers nested too deep
╭────────────────╮
│ with_recursion │
╞════════════════╡
│              2 │
╰────────────────╯
```

Without recursion the trigger ran once (`n` = 1 + 1). With recursion on, the trigger kept firing until the depth
limit, and the error rolled the statement back, leaving `n` at 2.

### 11.4 Application-defined functions

Instead of stored functions, SQLite lets the host program register functions written in its own language, through
the C API `sqlite3_create_function()` and its wrappers (Python's `create_function` and `create_aggregate`, and so
on). They run in the application's process, at native speed, and can do anything the host language can. Their
limits: they exist only in connections that registered them, so any view, trigger, index, `CHECK` constraint or
generated column that uses one fails in a connection (or tool, such as the `sqlite3` shell) that did not register it.
Registering with the `deterministic` flag allows the function to be used in indexes and generated columns.

```python
# file: sqlite_udf.py
import sqlite3, re

con = sqlite3.connect("shop.db")

def slugify(text):
    return re.sub(r"[^a-z0-9]+", "-", text.lower()).strip("-") if text is not None else None

class GeoMean:
    def __init__(self):
        self.log_sum, self.n = 0.0, 0
    def step(self, x):
        if x is not None:
            import math
            self.log_sum += math.log(x); self.n += 1
    def finalize(self):
        import math
        return round(math.exp(self.log_sum / self.n), 2) if self.n else None

con.create_function("slugify", 1, slugify, deterministic=True)
con.create_aggregate("geo_mean", 1, GeoMean)

for row in con.execute("""
        SELECT c.name, slugify(c.name) AS slug, geo_mean(p.price) AS geo_mean, COUNT(*) AS n
        FROM products p JOIN categories c USING (category_id)
        GROUP BY c.name ORDER BY c.name"""):
    print(row)

con.execute("CREATE INDEX IF NOT EXISTS products_slug_idx ON products (slugify(name))")
print(con.execute("EXPLAIN QUERY PLAN SELECT sku FROM products WHERE slugify(name) = 'desk-lamp'").fetchall())
con.close()
```

```text
('Accessories', 'accessories', 49.47, 3)
('Audio', 'audio', 140.25, 2)
('Books', 'books', 31.71, 3)
('Home', 'home', 35.0, 1)
('Kitchen', 'kitchen', 101.94, 3)
('Laptops', 'laptops', 1228.46, 3)
[(3, 0, 61, 'SEARCH products USING INDEX products_slug_idx (<expr>=?)')]
```

Output (Python 3 with its bundled SQLite 3.55):

The index now exists in the database file, but the `sqlite3` shell does not know `slugify`:

SQLite 3.55:

```sql
SELECT sku FROM products WHERE price < 20;
UPDATE products SET name = 'Desk Lamp XL' WHERE sku = 'HOM-001';
DROP INDEX products_slug_idx;
```

```text
╭─────────╮
│   sku   │
╞═════════╡
│ BOK-003 │
╰─────────╯
Parse error near line 2: unknown function: slugify()
```

Reads not involving the index still work, but any write to `products` must update the index and fails. The SQLite
shell itself adds a few extension functions, and loadable extensions (`.load`, `sqlite3_load_extension()`) are the
way to make functions available everywhere.

## 12. Logic in the database: trade-offs and testing

### 12.1 What belongs in the database

Nothing in this guide is mandatory: every view, function and trigger could be replaced by application code. The
question is where each rule is cheapest to enforce *correctly*.

| In favour of logic in the database | Against |
|---|---|
| Enforced for every client: applications, scripts, ad-hoc `psql` sessions, ETL tools | Hidden: a developer reading application code does not see that an `INSERT` also updates three other tables |
| Runs next to the data: no round trips for multi-statement operations | Harder to version, review, deploy and roll back than application code (it lives in migrations) |
| Transactional with the change it reacts to (audit rows commit or roll back with the data) | Harder to test and debug: fewer tools, no step debugger by default, errors surface far from the cause |
| Set-based SQL in a function is often faster than the equivalent ORM code | Scaling: the database is the hardest tier to scale out; CPU spent there is the most expensive |
| A view or function API decouples clients from the physical schema | Vendor lock-in: PL/pgSQL, MySQL SQL/PSM and T-SQL are mutually incompatible |
| Security: `SECURITY DEFINER` and views let clients do exactly one thing | Triggers make bulk operations slow and their cost is invisible at the call site |

A pragmatic split that works for many teams:

- **Always in the database:** constraints (`NOT NULL`, `CHECK`, `UNIQUE`, foreign keys, exclusion constraints),
  defaults, generated columns. They are declarative, fast, and visible in the schema.
- **Usually in the database:** `updated_at` and audit triggers, views as read APIs, small pure SQL functions,
  security boundaries, materialized views for reporting.
- **Case by case:** denormalized counters, cross-table validation, batch procedures.
- **Usually in the application:** business workflows involving external systems (e-mail, payments, queues; a
  transaction cannot undo an HTTP call), complex domain logic that changes often, anything that needs extensive
  logging or feature flags.

Make database logic discoverable: name triggers after what they do (`orders_status_history_upd`), add
`COMMENT ON FUNCTION/TRIGGER`, keep trigger functions short and single-purpose, and keep all of it in version
control as migrations (often as repeatable `CREATE OR REPLACE` scripts).

### 12.2 Testing database code

Database code deserves tests as much as application code, and it is easy to test because every test can run inside
a transaction that is rolled back. **pgTAP** is the standard unit-testing framework for PostgreSQL: it provides TAP
assertion functions (`ok`, `is`, `results_eq`, `throws_ok`, `has_table`, `has_function`, `trigger_is`...) and the
`pg_prove` runner. A pgTAP test for the shop functions would look like this (not run: pgTAP is not installed on the
server used for this guide):

```sql
-- PostgreSQL with the pgTAP extension (not run)
BEGIN;
SELECT plan(4);

SELECT has_function('public', 'order_total', ARRAY['integer']);
SELECT is(order_total(1), 1328.90::numeric, 'order 1 total');
SELECT throws_ok($$ TRUNCATE products CASCADE $$,
                 'P0001', 'TRUNCATE on table products is not allowed', 'products cannot be truncated');
SELECT results_eq($$ SELECT sku FROM products_in_category('Audio') $$,
                  ARRAY['AUD-002', 'AUD-001'], 'audio products ordered by price');

SELECT * FROM finish();
ROLLBACK;
```

Without extensions, the same idea works with `DO` blocks and `ASSERT` in a transaction that is rolled back; a failing
assertion aborts the script with a clear message:

```sql
-- file: test_shop_logic.sql   (run with: psql -v ON_ERROR_STOP=1 -f test_shop_logic.sql)
BEGIN;

DO $$
BEGIN
  -- functions
  ASSERT order_total(1) = 1328.90, 'order_total(1)';
  ASSERT order_total(-1) = 0, 'order_total of a missing order is 0';
  ASSERT price_with_vat(100) = 122.00, 'default VAT';

  -- trigger: status history
  UPDATE orders SET status = 'paid' WHERE order_id = 13;
  ASSERT (SELECT new_status FROM order_status_history WHERE order_id = 13) = 'paid', 'status history row';

  -- trigger: counters stay consistent after a mixed workload
  INSERT INTO orders (customer_id, status, ordered_at) VALUES (10, 'pending', '2026-12-01');
  DELETE FROM orders WHERE order_id = 17;
  ASSERT NOT EXISTS (
    SELECT 1 FROM customer_stats s
    WHERE s.order_count <> (SELECT count(*) FROM orders o WHERE o.customer_id = s.customer_id)
  ), 'customer_stats matches orders';

  -- expected error: soft delete instead of delete
  DELETE FROM products WHERE sku = 'BOK-003';
  ASSERT (SELECT discontinued FROM products WHERE sku = 'BOK-003'), 'soft delete';

  RAISE NOTICE 'all tests passed';
END $$;

ROLLBACK;
```

```text
BEGIN
NOTICE:  DELETE trigger fired once for 1 rows
NOTICE:  all tests passed
DO
ROLLBACK
```

(The `DELETE trigger fired once` notice comes from the transition-table trigger of section 7.9, fired by the cascade
from `orders` to `order_items`.)

Practices that make database tests useful:

- Run them in CI against the same major version as production, on a schema built from your migrations.
- Test the edge cases where database code differs from intuition: NULL inputs (and `STRICT`), empty sets, multi-row
  statements (does a row trigger behave correctly for a 1,000-row `UPDATE`?), concurrent transactions for counters and
  validation triggers.
- Test that errors are raised with the expected SQLSTATE, since application code will branch on it.
- Use the `plpgsql_check` extension for static analysis of PL/pgSQL (it catches references to non-existent columns,
  type mismatches and unused variables before the code runs). For MySQL, tools such as `tSQLt` (SQL Server) have
  no direct equivalent; tests are usually driven from the application's test framework.

## Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| `SELECT *` in a view definition | Columns added to the table later are missing from the view | List columns explicitly; recreate the view after adding columns |
| `CREATE OR REPLACE VIEW` to remove or retype a column | `cannot drop columns from view` / `cannot change data type of view column` | `DROP VIEW` and `CREATE VIEW` in one transaction, re-grant privileges |
| Altering a column used by views (PostgreSQL) | `cannot alter type of a column used by a view or rule` | Drop and recreate dependent views around the change; find them via `pg_depend` |
| Dropping a column used by a view (MySQL/MariaDB) | Succeeds; the view fails later with error 1356 | Check `information_schema.VIEWS` / `CHECK TABLE view` after migrations |
| Updatable view without `WITH CHECK OPTION` | Rows written through the view vanish from it | Add `WITH CASCADED CHECK OPTION` |
| Filtering view used for security without `security_barrier` | A cheap user function in `WHERE` sees hidden rows | `WITH (security_barrier)`, or row-level security |
| Expecting a view to respect the caller's RLS | Users see rows their policies should hide | `WITH (security_invoker = true)` |
| `REFRESH MATERIALIZED VIEW CONCURRENTLY` without a unique index | `cannot refresh materialized view ... concurrently` | Create a unique index on plain columns, no `WHERE` |
| Plain `REFRESH` during business hours | Readers block until the refresh finishes | Use `CONCURRENTLY`, or refresh off-peak |
| Function marked `IMMUTABLE` that reads tables or settings | Stale expression-index results, plan-dependent answers | Declare the true volatility; never lie to get an index |
| Function argument named like a column | Wrong results or `column reference is ambiguous` | Prefix arguments (`p_`), qualify columns, or `#variable_conflict` |
| `SELECT INTO` without `STRICT` | Silently takes an arbitrary first row, or NULL when none | `INTO STRICT`, or check `FOUND` |
| Building dynamic SQL by concatenation | SQL injection; breaks on quotes in values | `format()` with `%I` / `%L`, `EXECUTE ... USING`; `regclass` arguments |
| `EXCEPTION` block inside a per-row loop | Slow; subtransaction overflow | Avoid the error (`ON CONFLICT`, checks) or handle errors per batch |
| Catching `OTHERS` and continuing | Bugs disappear; partial work commits | Catch specific conditions; log and re-raise |
| `SECURITY DEFINER` without `SET search_path` | Callers hijack names with temp tables or own schemas | `SET search_path = public, pg_temp` (or `''`), qualify names, `REVOKE EXECUTE ... FROM PUBLIC` |
| Overloads plus default arguments | `function ... is not unique` at call time | Avoid overloads that differ only by trailing defaulted args |
| `COMMIT` in a procedure called inside `BEGIN ... COMMIT` | `invalid transaction termination` | `CALL` at top level; no `SET` clause or `SECURITY DEFINER` on the procedure |
| Row-level trigger on bulk-loaded tables | Loads many times slower | Statement-level trigger with transition tables; disable triggers for the load |
| Trigger updating its own table | `stack depth limit exceeded` | `BEFORE` trigger modifying `NEW`; `WHEN (pg_trigger_depth() < 1)` |
| `BEFORE` trigger returning `NULL` by accident | `INSERT 0 0`, rows silently missing | Always `RETURN NEW` (or `OLD` for deletes) from `BEFORE ROW` triggers |
| Relying on trigger order in PostgreSQL | Order changes when a trigger is renamed | Name triggers with explicit ordering prefixes, or merge them |
| Counters maintained by triggers | Lock contention and deadlocks under concurrency | Compute on read, batch updates, or spread over slot rows |
| `updated_at` via `now()` | All rows in a transaction share one timestamp | Use `clock_timestamp()` if wall-clock time per row matters |
| MySQL triggers on child tables with `ON DELETE CASCADE` | Cascaded deletes bypass audit/counter triggers | Explicit deletes, or triggers on the parent |
| MySQL trigger touching its own table | Error 1442 | Use `SET NEW.col` in a `BEFORE` trigger; move logic to a procedure |
| MySQL function without characteristics, binary log on | Error 1418 | Declare `DETERMINISTIC` / `NO SQL` / `READS SQL DATA` truthfully |
| `START TRANSACTION` inside a MySQL procedure | Caller's open transaction is silently committed | Document it; let the caller own the transaction |
| SQLite application-defined function used in schema | `unknown function` errors in other connections and tools | Register the function in every connection, or use a loadable extension |

## Cheat sheet

```sql
-- Views (PostgreSQL)
CREATE [OR REPLACE] [TEMP] VIEW v [(c1, c2)] [WITH (security_barrier, security_invoker = true)]
  AS SELECT ... [WITH [CASCADED | LOCAL] CHECK OPTION];
ALTER VIEW v RENAME COLUMN a TO b;   ALTER VIEW v SET (security_invoker = true);   DROP VIEW v [CASCADE];
SELECT table_name, is_updatable FROM information_schema.views;  SELECT pg_get_viewdef('v'::regclass);

-- Materialized views
CREATE MATERIALIZED VIEW mv AS SELECT ... [WITH NO DATA];
CREATE UNIQUE INDEX ON mv (key);
REFRESH MATERIALIZED VIEW [CONCURRENTLY] mv;

-- SQL functions
CREATE FUNCTION f(a int, b int DEFAULT 0) RETURNS int LANGUAGE sql IMMUTABLE PARALLEL SAFE RETURN a + b;
CREATE FUNCTION g(p int) RETURNS TABLE (x int, y text) LANGUAGE sql STABLE BEGIN ATOMIC SELECT ...; END;
CREATE FUNCTION h(VARIADIC xs text[]) RETURNS ... ;   SELECT h(VARIADIC ARRAY['a','b']);
SELECT f(1);  SELECT f(b => 2, a => 1);  SELECT * FROM g(1);

-- PL/pgSQL skeleton
CREATE OR REPLACE FUNCTION fn(p_id integer, OUT o_total numeric)
LANGUAGE plpgsql STABLE STRICT
SET search_path = public, pg_temp AS $$
DECLARE
  v_row  products%ROWTYPE;          v_price products.price%TYPE;    r record;
BEGIN
  SELECT * INTO STRICT v_row FROM products WHERE product_id = p_id;
  IF ... THEN ... ELSIF ... ELSE ... END IF;
  CASE x WHEN 1 THEN ... ELSE ... END CASE;
  FOR r IN SELECT ... LOOP ... END LOOP;      FOREACH v IN ARRAY arr LOOP ... END LOOP;
  FOR i IN 1..10 BY 2 LOOP ... END LOOP;      WHILE cond LOOP ... END LOOP;
  LOOP EXIT WHEN cond; CONTINUE WHEN cond; END LOOP;
  RETURN NEXT;  RETURN QUERY SELECT ...;  RETURN QUERY EXECUTE format('...%I...', t) USING v;
  EXECUTE format('UPDATE %I SET %I = $1', t, c) USING v;   GET DIAGNOSTICS n = ROW_COUNT;
  RAISE NOTICE 'x = %', x;
  RAISE EXCEPTION 'msg %', v USING ERRCODE = 'U0001', DETAIL = '...', HINT = '...';
  ASSERT cond, 'message';
EXCEPTION
  WHEN unique_violation THEN ...
  WHEN SQLSTATE 'U0001' THEN ...
  WHEN OTHERS THEN GET STACKED DIAGNOSTICS m = MESSAGE_TEXT, c = PG_EXCEPTION_CONTEXT; RAISE;
END $$;
DO $$ BEGIN ... END $$;

-- Attributes
IMMUTABLE | STABLE | VOLATILE    STRICT | CALLED ON NULL INPUT    SECURITY DEFINER | INVOKER
PARALLEL SAFE | RESTRICTED | UNSAFE    COST n    ROWS n    LEAKPROOF    SET param = value
REVOKE EXECUTE ON FUNCTION f(int) FROM PUBLIC;   ALTER FUNCTION f(int) SET search_path = '';

-- Procedures
CREATE PROCEDURE p(a int, INOUT n int DEFAULT NULL) LANGUAGE plpgsql AS $$ BEGIN ... COMMIT; ... END $$;
CALL p(1);

-- Triggers (PostgreSQL)
CREATE FUNCTION trg() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN  -- NEW, OLD, TG_OP, TG_WHEN, TG_LEVEL, TG_TABLE_NAME, TG_ARGV[]
  RETURN NEW;           -- BEFORE ROW: NEW to proceed, NULL to skip; AFTER / STATEMENT: NULL
END $$;
CREATE TRIGGER t BEFORE INSERT OR UPDATE OF col ON tbl FOR EACH ROW
  WHEN (OLD.* IS DISTINCT FROM NEW.*) EXECUTE FUNCTION trg('arg');
CREATE TRIGGER t AFTER INSERT ON tbl REFERENCING NEW TABLE AS new_rows
  FOR EACH STATEMENT EXECUTE FUNCTION trg_stmt();
CREATE TRIGGER t INSTEAD OF INSERT OR UPDATE OR DELETE ON view FOR EACH ROW EXECUTE FUNCTION trg_view();
CREATE CONSTRAINT TRIGGER t AFTER INSERT ON tbl DEFERRABLE INITIALLY DEFERRED FOR EACH ROW EXECUTE FUNCTION chk();
ALTER TABLE tbl {DISABLE | ENABLE} TRIGGER {t | USER | ALL};   SET session_replication_role = replica;
SELECT pg_trigger_depth();
CREATE EVENT TRIGGER e ON ddl_command_end EXECUTE FUNCTION log_ddl();   -- RETURNS event_trigger

-- Aggregates and operators
CREATE AGGREGATE agg(numeric) (SFUNC = step, STYPE = numeric[], FINALFUNC = fin,
                               COMBINEFUNC = comb, INITCOND = '{0,0}', PARALLEL = SAFE);
CREATE OPERATOR === (LEFTARG = text, RIGHTARG = text, FUNCTION = loose_eq, COMMUTATOR = ===);
```

```sql
-- MySQL 8.4 / MariaDB 11.4
DELIMITER //
CREATE PROCEDURE p(IN a INT, OUT b INT) MODIFIES SQL DATA
proc: BEGIN
  DECLARE v INT DEFAULT 0;                                  -- variables / conditions first
  DECLARE done BOOL DEFAULT FALSE;
  DECLARE cur CURSOR FOR SELECT id FROM t;                  -- then cursors
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = TRUE;   -- then handlers
  DECLARE EXIT HANDLER FOR SQLEXCEPTION BEGIN ROLLBACK; RESIGNAL; END;
  IF a < 0 THEN SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'negative'; END IF;
  lbl: LOOP FETCH cur INTO v; IF done THEN LEAVE lbl; END IF; ITERATE lbl; END LOOP;
  WHILE v > 0 DO SET v = v - 1; END WHILE;
  SET @s = CONCAT('SELECT * FROM `', tbl, '` WHERE id = ?'); PREPARE st FROM @s; EXECUTE st USING @id;
  SET b = v;
END proc //
CREATE FUNCTION f(x DECIMAL(10,2)) RETURNS DECIMAL(10,2) DETERMINISTIC NO SQL RETURN x * 2 //
CREATE TRIGGER t BEFORE UPDATE ON tbl FOR EACH ROW [FOLLOWS other] BEGIN SET NEW.c = ...; END //
DELIMITER ;
CALL p(1, @out); SELECT @out;
CREATE EVENT e ON SCHEDULE EVERY 15 MINUTE DO CALL refresh();
-- MariaDB only: CREATE OR REPLACE PROCEDURE ...; CREATE AGGREGATE FUNCTION ... FETCH GROUP NEXT ROW;
--               DECLARE v TYPE OF tbl.col;  SET sql_mode = ORACLE;
```

```sql
-- SQLite 3.55
CREATE TRIGGER t {BEFORE | AFTER | INSTEAD OF} {INSERT | UPDATE [OF c] | DELETE} ON tbl
  [FOR EACH ROW] [WHEN expr]
BEGIN
  UPDATE ...; INSERT ...; SELECT RAISE(ABORT, 'message');   -- RAISE(IGNORE | ROLLBACK | FAIL, ...)
END;
PRAGMA recursive_triggers = ON;
-- No stored procedures; register functions from the host: con.create_function("f", 1, f, deterministic=True)
```

## Official references

- PostgreSQL 19: [CREATE VIEW](https://www.postgresql.org/docs/19/sql-createview.html),
  [Rules and views](https://www.postgresql.org/docs/19/rules-views.html),
  [Rules and privileges (security_barrier)](https://www.postgresql.org/docs/19/rules-privileges.html),
  [CREATE MATERIALIZED VIEW](https://www.postgresql.org/docs/19/sql-creatematerializedview.html),
  [REFRESH MATERIALIZED VIEW](https://www.postgresql.org/docs/19/sql-refreshmaterializedview.html)
- PostgreSQL 19: [CREATE FUNCTION](https://www.postgresql.org/docs/19/sql-createfunction.html),
  [Query language (SQL) functions](https://www.postgresql.org/docs/19/xfunc-sql.html),
  [Function volatility categories](https://www.postgresql.org/docs/19/xfunc-volatility.html),
  [Function overloading](https://www.postgresql.org/docs/19/xfunc-overload.html),
  [Parallel safety](https://www.postgresql.org/docs/19/parallel-safety.html),
  [Writing SECURITY DEFINER functions safely](https://www.postgresql.org/docs/19/sql-createfunction.html#SQL-CREATEFUNCTION-SECURITY)
- PostgreSQL 19: [PL/pgSQL](https://www.postgresql.org/docs/19/plpgsql.html),
  [Control structures](https://www.postgresql.org/docs/19/plpgsql-control-structures.html),
  [Errors and messages](https://www.postgresql.org/docs/19/plpgsql-errors-and-messages.html),
  [Dynamic commands](https://www.postgresql.org/docs/19/plpgsql-statements.html#PLPGSQL-STATEMENTS-EXECUTING-DYN),
  [Cursors](https://www.postgresql.org/docs/19/plpgsql-cursors.html),
  [Transaction management](https://www.postgresql.org/docs/19/plpgsql-transactions.html),
  [Trigger functions](https://www.postgresql.org/docs/19/plpgsql-trigger.html),
  [Error codes](https://www.postgresql.org/docs/19/errcodes-appendix.html)
- PostgreSQL 19: [CREATE PROCEDURE](https://www.postgresql.org/docs/19/sql-createprocedure.html),
  [CALL](https://www.postgresql.org/docs/19/sql-call.html),
  [CREATE TRIGGER](https://www.postgresql.org/docs/19/sql-createtrigger.html),
  [Triggers overview](https://www.postgresql.org/docs/19/trigger-definition.html),
  [Event triggers](https://www.postgresql.org/docs/19/event-triggers.html),
  [CREATE AGGREGATE](https://www.postgresql.org/docs/19/sql-createaggregate.html),
  [User-defined aggregates](https://www.postgresql.org/docs/19/xaggr.html),
  [CREATE OPERATOR](https://www.postgresql.org/docs/19/sql-createoperator.html)
- MySQL 8.4: [Stored objects](https://dev.mysql.com/doc/refman/8.4/en/stored-objects.html),
  [CREATE PROCEDURE and CREATE FUNCTION](https://dev.mysql.com/doc/refman/8.4/en/create-procedure.html),
  [Compound statements (DECLARE, handlers, cursors, flow control)](https://dev.mysql.com/doc/refman/8.4/en/sql-compound-statements.html),
  [SIGNAL](https://dev.mysql.com/doc/refman/8.4/en/signal.html),
  [Using triggers](https://dev.mysql.com/doc/refman/8.4/en/triggers.html),
  [Stored program binary logging](https://dev.mysql.com/doc/refman/8.4/en/stored-programs-logging.html),
  [Restrictions on stored programs](https://dev.mysql.com/doc/refman/8.4/en/stored-program-restrictions.html),
  [Updatable views](https://dev.mysql.com/doc/refman/8.4/en/view-updatability.html),
  [View algorithms](https://dev.mysql.com/doc/refman/8.4/en/view-algorithms.html),
  [Event scheduler](https://dev.mysql.com/doc/refman/8.4/en/event-scheduler.html)
- MariaDB: [Stored routines](https://mariadb.com/kb/en/stored-routines/),
  [CREATE PROCEDURE](https://mariadb.com/kb/en/create-procedure/),
  [Triggers](https://mariadb.com/kb/en/triggers/),
  [Stored aggregate functions](https://mariadb.com/kb/en/stored-aggregate-functions/),
  [SQL_MODE=ORACLE](https://mariadb.com/kb/en/sql_modeoracle/)
- SQLite: [CREATE TRIGGER](https://sqlite.org/lang_createtrigger.html),
  [CREATE VIEW](https://sqlite.org/lang_createview.html),
  [Application-defined SQL functions](https://sqlite.org/appfunc.html),
  [sqlite3_create_function()](https://sqlite.org/c3ref/create_function.html),
  [PRAGMA recursive_triggers](https://sqlite.org/pragma.html#pragma_recursive_triggers),
  [Python sqlite3 module](https://docs.python.org/3/library/sqlite3.html)
- Tools: [pgTAP](https://pgtap.org/), [plpgsql_check](https://github.com/okbob/plpgsql_check),
  [pg_cron](https://github.com/citusdata/pg_cron)
