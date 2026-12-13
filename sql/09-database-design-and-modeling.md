# Database Design and Modeling

This guide is about the decisions you make before (and while) you write `CREATE TABLE`: turning requirements into entities and relationships, choosing keys, normalizing until the schema stops lying to you, denormalizing deliberately when it pays, and applying the modeling patterns that keep coming back in real systems: lookup tables, hierarchies, tagging, temporal data, audit trails, soft delete, multi-tenancy, money, addresses, state machines, star schemas, naming and migrations. It ends with a critique of the series' own `shop` sample schema and a design review checklist.

The mechanics of individual data types and constraints are in [Data types, tables and constraints](02-data-types-tables-and-constraints.md); JSON, arrays and range types in depth are in [JSON, arrays, full-text and special types](08-json-arrays-full-text-and-special-types.md); recursive CTEs (used here to walk trees) are in [Window functions and CTEs](06-window-functions-and-ctes.md); triggers (used here for audit and history) are in [Views, functions, procedures and triggers](12-views-functions-procedures-and-triggers.md); indexing the designs shown here is in [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md); row-level security for multi-tenancy is in [Security, administration and operations](13-security-administration-and-operations.md). The sample schema itself is described in [The sample database](00-sample-database.md).

> **Every example was run.** PostgreSQL 19.0 is the primary engine; MySQL 8.4.13, MariaDB 11.4.14 and SQLite 3.55.0 are shown where they differ. Every output below was copied from a real run (psql shows NULL as `(null)`). Snippets for SQL Server 2025 and Oracle Database 23ai are labelled "not run". Examples that change data either use their own tables or say so explicitly; the `shop` tables keep their documented contents unless a section states otherwise.

## Table of Contents

1. [From requirements to schema](#1-from-requirements-to-schema)
2. [Entities, attributes, relationships and ER diagrams](#2-entities-attributes-relationships-and-er-diagrams)
3. [Cardinality and optionality](#3-cardinality-and-optionality)
4. [Keys: natural, surrogate, composite, identity and UUID](#4-keys-natural-surrogate-composite-identity-and-uuid)
5. [Functional dependencies and anomalies](#5-functional-dependencies-and-anomalies)
6. [Normal forms, 1NF to 5NF, with decompositions](#6-normal-forms-1nf-to-5nf-with-decompositions)
7. [Deliberate denormalization](#7-deliberate-denormalization)
8. [Lookup tables vs enums vs CHECK constraints](#8-lookup-tables-vs-enums-vs-check-constraints)
9. [Hierarchies: four ways to store a tree](#9-hierarchies-four-ways-to-store-a-tree)
10. [Polymorphic associations and better alternatives](#10-polymorphic-associations-and-better-alternatives)
11. [Entity-attribute-value vs JSON](#11-entity-attribute-value-vs-json)
12. [Tagging and many-to-many relationships with attributes](#12-tagging-and-many-to-many-relationships-with-attributes)
13. [Temporal data](#13-temporal-data)
14. [Audit trails](#14-audit-trails)
15. [Soft delete designs](#15-soft-delete-designs)
16. [Multi-tenancy designs](#16-multi-tenancy-designs)
17. [Money, currencies and addresses](#17-money-currencies-and-addresses)
18. [Status columns and state machines](#18-status-columns-and-state-machines)
19. [OLTP normalization vs star schemas](#19-oltp-normalization-vs-star-schemas)
20. [Naming conventions](#20-naming-conventions)
21. [Schema migrations and evolution](#21-schema-migrations-and-evolution)
22. [Critique of the shop schema](#22-critique-of-the-shop-schema)
23. [Design review checklist](#23-design-review-checklist)
24. [Common pitfalls](#common-pitfalls)
25. [Cheat sheet](#cheat-sheet)
26. [Official references](#official-references)

---

## 1. From requirements to schema

A schema is a set of **claims about the world** that the database will enforce for you. Every column says "this fact exists", every `NOT NULL` says "this fact is always known", every foreign key says "this thing cannot exist without that thing", every unique constraint says "no two of these can share this". Designing a schema means deciding which claims are true for the business, and then writing them down in a form the engine can check. Whatever you do not declare, every application that touches the data has to re-implement, and at least one of them will get it wrong.

Design traditionally moves through three levels:

| Level | Question it answers | Artefact | Engine-specific? |
|---|---|---|---|
| Conceptual | What things and relationships exist in the business? | ER diagram with entities and relationships, no types | No |
| Logical | What tables, columns, keys and constraints represent them? | Normalized relational model, keys, dependencies | Mostly no |
| Physical | How is it stored and made fast? | DDL with types, indexes, partitioning, tablespaces | Yes |

In practice you iterate: the physical model teaches you something (a query is impossible to index, a constraint cannot be declared) and you go back to the logical model.

### 1.1 A worked requirements pass

Suppose the shop owner writes:

> "We buy products from **suppliers**. A product can be bought from several suppliers, each at its own **cost price** and **lead time**. Customers can write **reviews** of products they bought, with a 1-5 **rating**; one review per customer per product. We want to run **promotions**: a promotion has a code, a percentage, and a validity period, and applies to some categories. Each order can use at most one promotion."

A practical technique is to read the text and classify words:

| Word in the requirement | Becomes | Why |
|---|---|---|
| supplier, review, promotion | entity (table) | Things with their own identity and lifecycle |
| cost price, lead time | attribute of the *relationship* product-supplier | They depend on both the product **and** the supplier |
| rating, code, percentage | attribute | Single facts about one entity |
| validity period | attribute (a range) | One fact with two ends; see section 13 |
| "several suppliers" | M:N relationship, needs a junction table | A product has many suppliers, a supplier many products |
| "one review per customer per product" | unique constraint on (customer_id, product_id) | A business rule that is also a key |
| "products they bought" | a rule that crosses tables | Needs a trigger or application check; cannot be a plain FK |
| "applies to some categories" | M:N promotion-category | Junction table |
| "at most one promotion per order" | nullable FK on orders | 0..1 side of a 1:N |

Notice that the hard part is not the nouns: it is **the rules**, and in particular which of them can be declared (keys, FKs, CHECK, exclusion constraints) and which need procedural code. Write the rules down as a numbered list next to the diagram and tick each one off as "declared", "trigger", or "application".

Questions to ask the domain expert, every time:

- **Identity**: how do *you* tell two of these apart? (This finds natural keys, and finds out when there are none.)
- **History**: if this value changes, do you need the old value? (Prices, addresses and statuses almost always: yes.)
- **Optionality**: can this exist without that? Can this value be unknown?
- **Cardinality**: can there ever be two? Ever zero? "Never" usually means "rarely".
- **Lifecycle**: can it be deleted? What happens to things that refer to it?
- **Volume and access**: how many, how fast do they grow, who reads them and how?

### 1.2 The model we will build from it

Section 3 builds the supplier part of this model (`suppliers`, `product_suppliers`). Here is the conceptual diagram, drawn as a Mermaid `erDiagram` (it renders as a diagram on GitHub, GitLab and most Markdown viewers):

```mermaid
erDiagram
    SUPPLIER ||--o{ PRODUCT_SUPPLIER : "supplies"
    PRODUCT  ||--o{ PRODUCT_SUPPLIER : "is supplied by"
    CUSTOMER ||--o{ REVIEW : "writes"
    PRODUCT  ||--o{ REVIEW : "is reviewed in"
    PROMOTION ||--o{ PROMOTION_CATEGORY : "applies to"
    CATEGORY ||--o{ PROMOTION_CATEGORY : "is targeted by"
    PROMOTION |o--o{ ORDERS : "is used by"
```

---

## 2. Entities, attributes, relationships and ER diagrams

- An **entity** is a kind of thing the business keeps facts about and can tell apart from others of its kind: a customer, a product, an order. Each becomes a table; each instance a row.
- An **attribute** is a single fact about an entity: a name, a price. Each becomes a column. Attributes are **atomic for the purposes of the business**: a `country` code is atomic; a "full address" string is atomic only if nobody ever needs the postcode on its own.
- A **relationship** connects entities: a customer *places* orders. 1:N relationships become a foreign key on the "many" side; M:N relationships become a table of their own.
- A **weak entity** cannot be identified without its owner: an order line is "line 2 of order 17". Its key includes the owner's key (`order_items` has `(order_id, product_id)`).
- A **derived attribute** can be computed from others (order total). Normally you do not store it; see section 7 for when you do.
- A **multivalued attribute** (a product's tags, a customer's phone numbers) becomes either a child table or, deliberately, an array/JSON column (section 11 and 12).

### 2.1 Mermaid erDiagram syntax

Mermaid uses crow's-foot notation. Each relationship is `LEFT <left-end>--<right-end> RIGHT : label`, where each end has two characters: the outer one is the **maximum** and the inner one is the **minimum**.

| Marker (left side) | Marker (right side) | Meaning |
|---|---|---|
| `\|o` | `o\|` | zero or one |
| `\|\|` | `\|\|` | exactly one |
| `}o` | `o{` | zero or more |
| `}\|` | `\|{` | one or more |

`--` is an *identifying* relationship (solid line: the child's key contains the parent's key), `..` is non-identifying (dashed). Attribute blocks list `type name [PK|FK|UK] ["comment"]`; the type must be a single word, so write `numeric` rather than `numeric(10,2)`.

### 2.2 The shop schema as an ER diagram

This is the sample database from [00-sample-database.md](00-sample-database.md), reverse-engineered into a diagram:

```mermaid
erDiagram
    CUSTOMERS ||..o{ ORDERS : places
    ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCTS ||..o{ ORDER_ITEMS : "is sold in"
    CATEGORIES ||..o{ PRODUCTS : classifies
    CATEGORIES |o..o{ CATEGORIES : "is parent of"
    EMPLOYEES |o..o{ EMPLOYEES : manages

    CUSTOMERS {
        integer customer_id PK
        text name
        text email UK
        char country
        text city "nullable"
        timestamptz created_at
    }
    ORDERS {
        integer order_id PK
        integer customer_id FK
        text status "CHECK in 5 values"
        timestamptz ordered_at
        timestamptz shipped_at "nullable"
    }
    ORDER_ITEMS {
        integer order_id PK, FK
        integer product_id PK, FK
        integer quantity "> 0"
        numeric unit_price "price at time of sale"
    }
    PRODUCTS {
        integer product_id PK
        text sku UK
        text name
        integer category_id FK
        numeric price
        integer stock
        jsonb attributes
        boolean discontinued
    }
    CATEGORIES {
        integer category_id PK
        text name UK
        integer parent_id FK "nullable"
    }
    EMPLOYEES {
        integer employee_id PK
        text name
        text department
        integer manager_id FK "nullable"
        numeric salary
        date hired_on
    }
```

Note `ORDERS ||--|{ ORDER_ITEMS`: an order "contains one or more" items. That minimum of one is a business rule the DDL does **not** enforce (nothing stops an order with zero lines); section 3.5 shows how to enforce it if you need to. Diagrams that claim more than the DDL enforces are common; keep them honest or annotate them.

You can generate the list of relationships straight from the catalog, which is the first thing to do when you inherit a database:

```sql
SELECT conrelid::regclass  AS child,
       confrelid::regclass AS parent,
       pg_get_constraintdef(oid) AS definition
FROM pg_constraint
WHERE contype = 'f' AND connamespace = 'public'::regnamespace
  AND conrelid::regclass::text IN ('customers','orders','order_items','products','categories','employees')
ORDER BY 1, 2;
```
```text
    child    |   parent   |                              definition                              
-------------+------------+----------------------------------------------------------------------
 categories  | categories | FOREIGN KEY (parent_id) REFERENCES categories(category_id)
 products    | categories | FOREIGN KEY (category_id) REFERENCES categories(category_id)
 orders      | customers  | FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
 order_items | products   | FOREIGN KEY (product_id) REFERENCES products(product_id)
 order_items | orders     | FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE
 employees   | employees  | FOREIGN KEY (manager_id) REFERENCES employees(employee_id)
(6 rows)
```

The portable equivalent is `information_schema.referential_constraints` joined to `key_column_usage`, which works on PostgreSQL, MySQL and MariaDB:

```sql
SELECT kcu.table_name, kcu.column_name,
       kcu.referenced_table_name, kcu.referenced_column_name, rc.delete_rule
FROM information_schema.key_column_usage kcu
JOIN information_schema.referential_constraints rc
  ON rc.constraint_schema = kcu.constraint_schema
 AND rc.constraint_name   = kcu.constraint_name
WHERE kcu.table_schema = 'g09'
ORDER BY kcu.table_name, kcu.column_name;
```
```text
+-------------+-------------+-----------------------+------------------------+-------------+
| TABLE_NAME  | COLUMN_NAME | REFERENCED_TABLE_NAME | REFERENCED_COLUMN_NAME | DELETE_RULE |
+-------------+-------------+-----------------------+------------------------+-------------+
| categories  | parent_id   | categories            | category_id            | NO ACTION   |
| employees   | manager_id  | employees             | employee_id            | NO ACTION   |
| order_items | order_id    | orders                | order_id               | CASCADE     |
| order_items | product_id  | products              | product_id             | NO ACTION   |
| orders      | customer_id | customers             | customer_id            | NO ACTION   |
| products    | category_id | categories            | category_id            | NO ACTION   |
+-------------+-------------+-----------------------+------------------------+-------------+
```

(`referenced_table_name` is a MySQL/MariaDB extension of `key_column_usage`; in PostgreSQL you join `constraint_column_usage` instead.) In SQLite use `PRAGMA foreign_key_list(table)`:

```sql
SELECT 'order_items' AS tbl, * FROM pragma_foreign_key_list('order_items');
```
```text
╭─────────────┬────┬─────┬──────────┬────────────┬────────────┬───────────┬───────────┬───────╮
│     tbl     │ id │ seq │  table   │    from    │     to     │ on_update │ on_delete │ match │
╞═════════════╪════╪═════╪══════════╪════════════╪════════════╪═══════════╪═══════════╪═══════╡
│ order_items │  0 │   0 │ products │ product_id │ product_id │ NO ACTION │ NO ACTION │ NONE  │
│ order_items │  1 │   0 │ orders   │ order_id   │ order_id   │ NO ACTION │ CASCADE   │ NONE  │
╰─────────────┴────┴─────┴──────────┴────────────┴────────────┴───────────┴───────────┴───────╯
```

---

## 3. Cardinality and optionality

**Cardinality** is the maximum number of rows on each side of a relationship (1 or many); **optionality** (or participation) is the minimum (0 or 1). Each combination maps to a specific physical shape:

| Relationship | Physical design | Enforced by |
|---|---|---|
| 1:N, child must have a parent | FK column `NOT NULL` on the child | FK + NOT NULL |
| 1:N, parent optional | FK column nullable | FK |
| 1:1, child optional ("extension" table) | child's PK **is** the FK to the parent | PK + FK |
| 1:1, both sides optional | FK column with a UNIQUE constraint | UNIQUE + FK |
| M:N | junction (associative) table with two FKs and a composite PK | PK + 2 FKs |
| "at least one child" | not declarable with FKs | deferred constraint trigger, or application |
| exactly N children / at most N | not declarable with FKs | trigger, or a slot column with CHECK + UNIQUE |

### 3.1 One-to-many

The default relationship. The FK lives on the "many" side; an index on the FK column is not created automatically in PostgreSQL (MySQL/MariaDB InnoDB do create one), and you almost always want one, both for joins and so that deleting a parent does not scan the child table. The shop has `CREATE INDEX ON orders (customer_id)` for exactly this reason.

```sql
SELECT c.name, count(o.order_id) AS orders
FROM customers c
LEFT JOIN orders o USING (customer_id)
GROUP BY c.customer_id, c.name
ORDER BY orders DESC, c.name;
```
```text
      name      | orders 
----------------+--------
 Alice Martin   |      4
 Bruno Rossi    |      3
 Chiara Bianchi |      2
 David Smith    |      2
 Eva Novak      |      2
 Frank Müller   |      2
 Grace Lee      |      2
 Ines García    |      1
 Hugo Silva     |      0
 Jonas Berg     |      0
(10 rows)
```

The `LEFT JOIN` makes the optionality visible: Hugo and Jonas have zero orders, which the `0..N` end of the relationship allows.

### 3.2 One-to-one

True 1:1 relationships are rarer than they look. Good reasons to split one entity into two tables: the extra columns are optional and sparse, they are large and rarely read (a biography, an avatar), they have different security (salary data), or a different lifecycle. The cleanest form makes the child's primary key also the foreign key, so there can be at most one child per parent by construction:

```sql
-- file: one_to_one.sql
CREATE TABLE customer_profiles (
    customer_id  integer PRIMARY KEY REFERENCES customers (customer_id) ON DELETE CASCADE,
    birth_date   date,
    newsletter   boolean NOT NULL DEFAULT false,
    bio          text
);
INSERT INTO customer_profiles (customer_id, newsletter) VALUES (1, true), (2, false);
INSERT INTO customer_profiles (customer_id, newsletter) VALUES (1, false);
```
```text
ERROR:  duplicate key value violates unique constraint "customer_profiles_pkey"
DETAIL:  Key (customer_id)=(1) already exists.
```

When the 1:1 is between two independent entities (an employee may be assigned at most one company car, a car to at most one employee), use a nullable FK with a UNIQUE constraint. Multiple NULLs are allowed in a unique column in every engine discussed here (unless you ask for `NULLS NOT DISTINCT` in PostgreSQL 15+), so "no car" is fine for many employees:

```sql
CREATE TABLE company_cars (
    car_id       integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    plate        text NOT NULL UNIQUE,
    employee_id  integer UNIQUE REFERENCES employees (employee_id)
);
INSERT INTO company_cars (plate, employee_id) VALUES ('AB123CD', 2), ('EF456GH', NULL), ('IJ789KL', NULL);
INSERT INTO company_cars (plate, employee_id) VALUES ('MN012OP', 2);
```
```text
ERROR:  duplicate key value violates unique constraint "company_cars_employee_id_key"
DETAIL:  Key (employee_id)=(2) already exists.
```

### 3.3 Many-to-many with a junction table

A product can be bought from several suppliers and a supplier sells several products. The relationship becomes a table whose primary key is the pair of foreign keys, and which is also the natural home for attributes of the *relationship*:

```sql
-- file: product_suppliers.sql
INSERT INTO suppliers (name, country) VALUES
  ('Nimbus Distribution', 'DE'), ('Orbit Wholesale', 'NL'), ('Kitchen Pro', 'IT');

CREATE TABLE product_suppliers (
    product_id     integer NOT NULL REFERENCES products (product_id),
    supplier_id    integer NOT NULL REFERENCES suppliers (supplier_id),
    cost_price     numeric(10,2) NOT NULL CHECK (cost_price >= 0),
    lead_time_days integer NOT NULL CHECK (lead_time_days > 0),
    preferred      boolean NOT NULL DEFAULT false,
    PRIMARY KEY (product_id, supplier_id)
);
-- the PK index serves lookups by product_id; add the reverse direction
CREATE INDEX ON product_suppliers (supplier_id);
-- at most one preferred supplier per product: a partial unique index
CREATE UNIQUE INDEX product_one_preferred ON product_suppliers (product_id) WHERE preferred;

INSERT INTO product_suppliers VALUES
  (1, 1, 900.00, 10, true), (1, 2, 950.00, 4, false),
  (2, 1, 1600.00, 10, true),
  (4, 2, 12.00, 3, true), (6, 2, 20.00, 3, true),
  (9, 3, 250.00, 14, true), (10, 3, 25.00, 7, true);

SELECT p.name AS product, s.name AS supplier, ps.cost_price, p.price,
       round(100 * (p.price - ps.cost_price) / p.price, 1) AS margin_pct, ps.preferred
FROM product_suppliers ps
JOIN products  p USING (product_id)
JOIN suppliers s USING (supplier_id)
ORDER BY p.product_id, ps.preferred DESC;
```
```text
     product      |      supplier       | cost_price |  price  | margin_pct | preferred 
------------------+---------------------+------------+---------+------------+-----------
 UltraBook 14     | Nimbus Distribution |     900.00 | 1299.00 |       30.7 | t
 UltraBook 14     | Orbit Wholesale     |     950.00 | 1299.00 |       26.9 | f
 ProBook 16       | Nimbus Distribution |    1600.00 | 2199.00 |       27.2 | t
 Wireless Mouse   | Orbit Wholesale     |      12.00 |   29.90 |       59.9 | t
 USB-C Hub        | Orbit Wholesale     |      20.00 |   45.50 |       56.0 | t
 Espresso Machine | Kitchen Pro         |     250.00 |  399.00 |       37.3 | t
 Chef Knife       | Kitchen Pro         |      25.00 |   59.00 |       57.6 | t
(7 rows)
```

Two details worth copying:

- The composite PK `(product_id, supplier_id)` gives one index that answers "suppliers of product X"; the second index `(supplier_id)` answers "products of supplier Y". Without it, deleting a supplier or listing its products scans the junction table.
- The partial unique index expresses "at most one preferred supplier per product", a rule that would otherwise need a trigger. MySQL and MariaDB have no partial indexes; there you emulate it with a generated column that is `product_id` when preferred and NULL otherwise, plus a UNIQUE index on it:

```sql
CREATE TABLE product_suppliers (
    product_id   int NOT NULL,
    supplier_id  int NOT NULL,
    preferred    boolean NOT NULL DEFAULT false,
    preferred_product int GENERATED ALWAYS AS (IF(preferred, product_id, NULL)) STORED,
    PRIMARY KEY (product_id, supplier_id),
    UNIQUE KEY one_preferred (preferred_product)
);
INSERT INTO product_suppliers (product_id, supplier_id, preferred) VALUES (1, 1, true), (1, 2, false), (1, 3, false);
INSERT INTO product_suppliers (product_id, supplier_id, preferred) VALUES (1, 4, true);
```
```text
ERROR 1062 (23000) at line 10: Duplicate entry '1' for key 'product_suppliers.one_preferred'
```

### 3.4 Self-referencing relationships

`categories.parent_id` and `employees.manager_id` reference their own table: a 1:N from the table to itself, used for trees. Section 9 covers trees in depth. One design point here: self-references make the **insert order** matter (a parent must exist before its child) and make bulk loads with cycles (two rows referencing each other) impossible unless the FK is `DEFERRABLE`.

### 3.5 Enforcing "at least one" with a deferred constraint trigger

"Every order has at least one line" cannot be expressed as a foreign key, because the FK points the other way. In PostgreSQL a **constraint trigger** declared `DEFERRABLE INITIALLY DEFERRED` runs at commit time, after both the order and its lines have been inserted:

```sql
-- file: at_least_one_line.sql
CREATE FUNCTION check_order_has_items() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  IF NOT EXISTS (SELECT 1 FROM order_items WHERE order_id = NEW.order_id) THEN
    RAISE EXCEPTION 'order % has no items', NEW.order_id;
  END IF;
  RETURN NULL;
END $$;

CREATE CONSTRAINT TRIGGER order_needs_items
  AFTER INSERT ON orders
  DEFERRABLE INITIALLY DEFERRED
  FOR EACH ROW EXECUTE FUNCTION check_order_has_items();

-- an order without lines fails at COMMIT, not at INSERT
BEGIN;
INSERT INTO orders (customer_id, status, ordered_at) VALUES (10, 'pending', '2026-12-01');
COMMIT;

-- an order with a line commits fine
BEGIN;
WITH o AS (INSERT INTO orders (customer_id, status, ordered_at)
           VALUES (10, 'pending', '2026-12-01') RETURNING order_id)
INSERT INTO order_items SELECT order_id, 13, 1, 39.99 FROM o;
COMMIT;
SELECT order_id, customer_id, status FROM orders WHERE customer_id = 10;
```
```text
ERROR:  order 19 has no items
CONTEXT:  PL/pgSQL function check_order_has_items() line 4 at RAISE
 order_id | customer_id | status  
----------+-------------+---------
       20 |          10 | pending
(1 row)
```

(The first failed insert consumed identity value 19, so the committed order is 20: identity values are not transactional, see section 4.4.) A complete solution also needs triggers on `order_items` for `DELETE` and `UPDATE OF order_id`, so the last line cannot be removed later. Whether this rule is worth enforcing in the database is a judgement call; for an e-commerce cart, "draft orders" with zero lines are often legitimate.

We remove that trigger and the extra order again so the shop data matches the documented contents.

---

## 4. Keys: natural, surrogate, composite, identity and UUID

Vocabulary:

- A **superkey** is any set of columns whose values are unique per row.
- A **candidate key** is a minimal superkey: remove any column and it stops being unique. A table can have several (`customers` has `customer_id` and `email`).
- The **primary key** is the candidate key you choose as the main identifier; the others are **alternate keys** and get `UNIQUE NOT NULL`.
- A **natural key** comes from the real world (ISBN, ISO country code, SKU, email); a **surrogate key** is invented by the database (identity, sequence, UUID) and has no meaning outside it.
- A **composite key** has more than one column.

### 4.1 Natural vs surrogate keys

| | Natural key | Surrogate key |
|---|---|---|
| Meaning | Readable, self-describing (`'FR'`, `'LAP-001'`) | Meaningless number or UUID |
| Stability | Can change (emails change, SKUs get renamed, countries split) | Never needs to change |
| Size | Often wide (text) | 4, 8 or 16 bytes |
| Joins needed to display | Fewer: the FK value is already readable | More |
| Duplicates prevented | Yes, by the key itself | **No**, unless you also declare the natural key UNIQUE |
| Exposure | Leaks business data into URLs and logs | Sequential integers leak volume and are guessable |

The best default for most entity tables is: **a surrogate primary key, plus UNIQUE constraints on every natural candidate key**. The shop does exactly this for customers (`customer_id` plus `email UNIQUE`) and products (`product_id` plus `sku UNIQUE`). The surrogate makes FKs small and stable; the UNIQUE constraint keeps the real-world identity rule. A surrogate key without the natural UNIQUE constraint is the single most common modeling bug: nothing stops the same customer from being inserted twice.

Natural keys are excellent when they are stable, short and standardized: ISO 3166 country codes, ISO 4217 currency codes, IATA airport codes, language tags. `customers.country char(2)` is a natural FK value that never needs a join to be readable (although the shop does not have a `countries` table for it to reference; see section 22).

What happens when a natural primary key does change? With `ON UPDATE CASCADE` the engine rewrites every referencing row, which works but locks and writes a lot:

```sql
-- file: natural_key_cascade.sql
CREATE TABLE currencies (code char(3) PRIMARY KEY, name text NOT NULL);
CREATE TABLE price_lists (
    price_list_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    currency      char(3) NOT NULL REFERENCES currencies (code) ON UPDATE CASCADE
);
INSERT INTO currencies VALUES ('HRK', 'Croatian kuna'), ('EUR', 'Euro');
INSERT INTO price_lists (currency) VALUES ('HRK'), ('HRK'), ('EUR');
UPDATE currencies SET code = 'HRX' WHERE code = 'HRK';
SELECT * FROM price_lists ORDER BY price_list_id;
```
```text
 price_list_id | currency 
---------------+----------
             1 | HRX
             2 | HRX
             3 | EUR
(3 rows)
```

(That rename is artificial: in reality ISO retires codes rather than renaming them, which is exactly why ISO codes make good keys.)

### 4.2 Composite keys

Composite primary keys are natural for junction tables and weak entities (`order_items (order_id, product_id)`, `product_suppliers (product_id, supplier_id)`). They have real advantages:

- No extra column, no extra index: the PK *is* the uniqueness rule.
- Rows cluster by the leading column, which is what most queries want (all lines of one order). This matters a lot in InnoDB, where the table is stored in PK order.
- They let you propagate a key downward and **enforce cross-table consistency** with composite FKs. Multi-tenant schemas use this to guarantee that an order and its customer belong to the same tenant (section 16).

Their costs: every child of a composite-keyed table needs all key columns in its FK, and ORMs are sometimes awkward with them. A common compromise for junction tables that themselves get referenced is a surrogate PK plus `UNIQUE (a, b)`.

Column order in a composite key matters for indexing: `(order_id, product_id)` supports `WHERE order_id = ?` but not `WHERE product_id = ?`, which is why the shop also has `CREATE INDEX ON order_items (product_id)`.

### 4.3 Identity columns, sequences, AUTO_INCREMENT

| Engine | Preferred syntax | Notes |
|---|---|---|
| PostgreSQL | `integer GENERATED ALWAYS AS IDENTITY` (SQL standard) | `ALWAYS` rejects manual values unless `OVERRIDING SYSTEM VALUE`; `BY DEFAULT` accepts them. `serial` is the legacy form. |
| MySQL / MariaDB | `INT AUTO_INCREMENT` | Must be (the first column of) a key. MariaDB also has `CREATE SEQUENCE`. |
| SQLite | `INTEGER PRIMARY KEY` (alias for the rowid) | Add `AUTOINCREMENT` only to forbid reuse of deleted max IDs; it costs a lookup in `sqlite_sequence`. |
| SQL Server, Oracle | `IDENTITY(1,1)` / `GENERATED AS IDENTITY` | Oracle 12c+ supports the standard syntax. |

`GENERATED ALWAYS` protects you from a classic bug: a script inserts explicit IDs, the sequence is not advanced, and the next normal insert collides.

```sql
INSERT INTO customers (customer_id, name, email, country) VALUES (99, 'X', 'x@example.com', 'FR');
```
```text
ERROR:  cannot insert a non-DEFAULT value into column "customer_id"
DETAIL:  Column "customer_id" is an identity column defined as GENERATED ALWAYS.
HINT:  Use OVERRIDING SYSTEM VALUE to override.
```

Use `bigint` for any table that could plausibly exceed two billion inserts over its lifetime (event, log, line-item tables). Converting an `integer` PK to `bigint` later rewrites the table and every FK column that references it, which on a large table is an outage-sized migration.

### 4.4 Gaps are normal

Sequences are deliberately non-transactional so that concurrent inserts never wait for each other. A rolled-back insert burns a value:

```sql
BEGIN;
INSERT INTO suppliers (name, country) VALUES ('Temp', 'FR');
ROLLBACK;
INSERT INTO suppliers (name, country) VALUES ('Lumo Lighting', 'SE');
SELECT supplier_id, name FROM suppliers ORDER BY supplier_id;
```
```text
 supplier_id |        name         
-------------+---------------------
           1 | Nimbus Distribution
           2 | Orbit Wholesale
           3 | Kitchen Pro
           5 | Lumo Lighting
(4 rows)
```

Never give a surrogate key a business meaning such as "invoice number must be gapless". Legal gapless numbering needs its own counter row updated in the same transaction (which serializes invoice creation); see [Transactions, concurrency and locking](11-transactions-concurrency-and-locking.md).

### 4.5 UUIDs: v4 vs v7

UUIDs are 128-bit identifiers that can be generated anywhere (application, mobile client, several databases) without coordination. Their versions differ in how the bits are filled:

- **UUID v4**: 122 random bits. No information leak, but values arrive in random order.
- **UUID v7** (RFC 9562, 2024): a 48-bit Unix millisecond timestamp followed by random bits. Values generated over time are roughly ascending, like an identity, while still being globally unique.

PostgreSQL 18 added `uuidv7()` and the alias `uuidv4()` (for `gen_random_uuid()`); PostgreSQL 19 has both, plus `uuid_extract_version()` and `uuid_extract_timestamp()`:

```sql
SELECT v, uuid_extract_version(v) AS ver, uuid_extract_timestamp(v) AS ts
FROM (VALUES (uuidv4()), (uuidv7()), (uuidv7())) AS t(v);
```
```text
                  v                   | ver |            ts             
--------------------------------------+-----+---------------------------
 264f31ce-ad39-480c-8807-ab473d385aea |   4 | (null)
 01a27169-3d62-74f4-b22d-68232de3309e |   7 | 2026-12-13 21:57:32.13+00
 01a27169-3d62-7509-8295-d6691e79c759 |   7 | 2026-12-13 21:57:32.13+00
(3 rows)
```

(UUIDs and timestamps differ on every run. `uuid_extract_timestamp` returns NULL for v4, which has no time component.) The timestamp of a v7 UUID is readable by anyone who sees the ID, which leaks creation time; if that matters (user IDs in public URLs), use v4 or keep a separate public identifier.

**Why ordering matters: B-tree locality.** A B-tree index on an ascending key appends to its rightmost page; random keys land on random pages, causing page splits, a working set equal to the whole index, and more WAL. A quick experiment with 200,000 rows each:

```sql
-- file: uuid_vs_identity.sql
CREATE TABLE k_bigint (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, payload int);
CREATE TABLE k_uuidv4 (id uuid DEFAULT uuidv4() PRIMARY KEY, payload int);
CREATE TABLE k_uuidv7 (id uuid DEFAULT uuidv7() PRIMARY KEY, payload int);
-- each DEFAULT is evaluated per row, in insertion order
INSERT INTO k_bigint (payload) SELECT g FROM generate_series(1, 200000) g;
INSERT INTO k_uuidv4 (payload) SELECT g FROM generate_series(1, 200000) g;
INSERT INTO k_uuidv7 (payload) SELECT g FROM generate_series(1, 200000) g;

SELECT relname AS index_name,
       pg_size_pretty(pg_relation_size(oid)) AS size,
       pg_relation_size(oid) / 8192 AS pages
FROM pg_class
WHERE relname IN ('k_bigint_pkey', 'k_uuidv4_pkey', 'k_uuidv7_pkey')
ORDER BY relname;
```
```text
  index_name   |  size   | pages 
---------------+---------+-------
 k_bigint_pkey | 4408 kB |   551
 k_uuidv4_pkey | 8528 kB |  1066
 k_uuidv7_pkey | 6184 kB |   773
(3 rows)
```

The bigint index is smallest (8-byte keys); the v7 index is about 40% larger (16-byte keys, but densely packed, because new keys always go to the right edge); the v4 index is markedly larger again because random inserts split pages and leave them partly empty. On a table far larger than memory, the v4 penalty becomes a throughput problem, not just a size one: every insert touches a random leaf page that may not be cached.

| Key type | Size | Insert locality | Generated off-database | Leaks | Typical use |
|---|---|---|---|---|---|
| `integer` identity | 4 B | Excellent | No | Row count, order | Small/medium tables, internal keys |
| `bigint` identity | 8 B | Excellent | No | Row count, order | Default for large tables |
| UUID v4 | 16 B | Poor (random) | Yes | Nothing | Public IDs, tokens, merging data sets |
| UUID v7 | 16 B | Good (time-ordered) | Yes | Creation time | Distributed IDs that are also PKs |
| Natural key | varies | varies | n/a | Business data | Stable standard codes |

Store UUIDs in a native type (`uuid` in PostgreSQL, `UUID` in MariaDB 10.7+, `UNIQUEIDENTIFIER` in SQL Server), **never as `char(36)`** text (2.25 times larger, slower comparisons, collation pitfalls). MySQL has no UUID type: use `BINARY(16)` with `UUID_TO_BIN()` / `BIN_TO_UUID()`. MySQL's `UUID()` returns version 1 (time-based, with the timestamp's low bits first); `UUID_TO_BIN(u, 1)` swaps the time fields so the stored bytes become roughly ascending:

```sql
SELECT u AS uuid_v1,
       HEX(UUID_TO_BIN(u))    AS stored_plain,
       HEX(UUID_TO_BIN(u, 1)) AS stored_swapped
FROM (SELECT UUID() AS u) t;
```
```text
+--------------------------------------+----------------------------------+----------------------------------+
| uuid_v1                              | stored_plain                     | stored_swapped                   |
+--------------------------------------+----------------------------------+----------------------------------+
| 33f1df92-f740-11f1-abf1-4a7990155542 | 33F1DF92F74011F1ABF14A7990155542 | 11F1F74033F1DF92ABF14A7990155542 |
+--------------------------------------+----------------------------------+----------------------------------+
```

MariaDB 11.4 has a native `UUID` type that stores v1 UUIDs in a time-ordered byte layout internally, but its `UUID_v4()` / `UUID_v7()` functions only arrived in 11.7, so on 11.4 generate v7 values in the application. SQLite has no UUID type; use a 16-byte BLOB (or text if you value readability over size).

A frequent hybrid: a `bigint` identity as the internal PK and FK target (small, fast joins), plus a `uuid` column with a UNIQUE constraint as the **public** identifier exposed in APIs and URLs. You never reveal row counts and you never need to change a URL when internal keys change.

---

## 5. Functional dependencies and anomalies

A **functional dependency** (FD) `X -> Y` says: any two rows that agree on columns X must agree on columns Y. "Email determines name" (`email -> name`), "SKU determines price" (`sku -> price`), "order_id determines customer" (`order_id -> customer_id`). FDs are facts about the business, not about the current data: the current data can only *refute* an FD, never prove it.

A key is just a set of columns that functionally determines all other columns. Normalization is the process of making sure that **every FD in a table is implied by a key**, so each fact is stored exactly once.

### 5.1 A flat table to break

Many schemas start as a spreadsheet export. Build one from the shop data, one row per order line, with everything repeated:

```sql
-- file: order_flat.sql
CREATE TABLE order_flat AS
SELECT o.order_id, o.ordered_at, o.status,
       c.email AS customer_email, c.name AS customer_name, c.country,
       p.sku, p.name AS product_name, cat.name AS category,
       oi.quantity, oi.unit_price
FROM orders o
JOIN customers   c   USING (customer_id)
JOIN order_items oi  USING (order_id)
JOIN products    p   USING (product_id)
JOIN categories  cat USING (category_id);
ALTER TABLE order_flat ADD PRIMARY KEY (order_id, sku);

SELECT order_id, customer_email, customer_name, sku, product_name, category, quantity
FROM order_flat WHERE customer_email = 'alice@example.com'
ORDER BY order_id, sku;
```
```text
 order_id |  customer_email   | customer_name |   sku   |    product_name     |  category   | quantity 
----------+-------------------+---------------+---------+---------------------+-------------+----------
        1 | alice@example.com | Alice Martin  | ACC-001 | Wireless Mouse      | Accessories |        1
        1 | alice@example.com | Alice Martin  | LAP-001 | UltraBook 14        | Laptops     |        1
        3 | alice@example.com | Alice Martin  | ACC-002 | Mechanical Keyboard | Accessories |        1
        3 | alice@example.com | Alice Martin  | ACC-003 | USB-C Hub           | Accessories |        2
       10 | alice@example.com | Alice Martin  | BOK-001 | Learning SQL        | Books       |        1
       18 | alice@example.com | Alice Martin  | ACC-002 | Mechanical Keyboard | Accessories |        1
       18 | alice@example.com | Alice Martin  | LAP-001 | UltraBook 14        | Laptops     |        1
(7 rows)
```

The FDs hidden in this table:

| FD | Meaning |
|---|---|
| `order_id -> ordered_at, status, customer_email` | An order happens once, for one customer |
| `customer_email -> customer_name, country` | A customer has one name and country |
| `sku -> product_name, category` | A product has one name and category |
| `order_id, sku -> quantity, unit_price` | The line's own facts: the only FD that uses the whole key |

### 5.2 Testing an FD against data

You can check whether current data violates a suspected FD `X -> Y` with `GROUP BY X HAVING count(DISTINCT Y) > 1`. An empty result means "not refuted" (yet):

```sql
-- does customer_email -> customer_name hold?
SELECT customer_email, count(DISTINCT customer_name) AS names
FROM order_flat GROUP BY customer_email HAVING count(DISTINCT customer_name) > 1;

-- does sku -> unit_price hold? (it should not: prices change over time)
SELECT sku, array_agg(DISTINCT unit_price) AS prices
FROM order_flat GROUP BY sku HAVING count(DISTINCT unit_price) > 1;
```
```text
 customer_email | names 
----------------+-------
(0 rows)

   sku   |      prices       
---------+-------------------
 AUD-001 | {239.00,249.00}
 LAP-001 | {1249.00,1299.00}
(2 rows)
```

The second query is important: `UltraBook 14` sold at 1249.00 once and 1299.00 otherwise, and the headphones at 239.00 and 249.00. So `sku -> unit_price` is **not** an FD, which is why `order_items.unit_price` legitimately lives on the order line and is not redundant with `products.price`. The line records the price *at the time of sale*; the product records the *current* price. Two different facts that happen to look alike.

### 5.3 The three anomalies

Redundancy causes three kinds of anomaly. All three are visible in `order_flat`.

**Update anomaly**: a fact stored many times must be updated everywhere, and a partial update leaves the table contradicting itself.

```sql
BEGIN;
-- Alice changes her name; the application updates "her row" (the latest order only)
UPDATE order_flat SET customer_name = 'Alice Martin-Durand'
WHERE customer_email = 'alice@example.com' AND order_id = 18;

SELECT customer_email, array_agg(DISTINCT customer_name) AS names
FROM order_flat GROUP BY customer_email HAVING count(DISTINCT customer_name) > 1;
ROLLBACK;
```
```text
  customer_email   |                 names                  
-------------------+----------------------------------------
 alice@example.com | {"Alice Martin","Alice Martin-Durand"}
(1 row)
```

**Insert anomaly**: you cannot record a fact without also recording an unrelated one. A new customer who has not ordered yet cannot be stored, because `order_id` and `sku` are part of the primary key:

```sql
INSERT INTO order_flat (customer_email, customer_name, country)
VALUES ('kim@example.com', 'Kim Park', 'KR');
```
```text
ERROR:  null value in column "order_id" of relation "order_flat" violates not-null constraint
DETAIL:  Failing row contains (null, null, null, kim@example.com, Kim Park, KR, null, null, null, null, null).
```

**Delete anomaly**: deleting one fact destroys another. Ines has one order (13); cancel-and-purge it and Ines disappears, along with the only record that the Espresso Machine belongs to "Kitchen":

```sql
BEGIN;
DELETE FROM order_flat WHERE order_id = 13;
SELECT count(*) AS rows_about_ines FROM order_flat WHERE customer_email = 'ines@example.com';
ROLLBACK;
```
```text
 rows_about_ines 
-----------------
               0
(1 row)
```

In the normalized shop schema none of these can happen: the name lives once in `customers`, a customer can exist with no orders, and deleting an order leaves the customer and product alone.

---

## 6. Normal forms, 1NF to 5NF, with decompositions

Each normal form forbids one kind of redundancy. Each section below shows a broken table built from shop-like data, demonstrates the problem, decomposes it, and proves the decomposition is **lossless** (joining the parts gives back exactly the original rows).

| Normal form | Rule (informal) | Violation removed |
|---|---|---|
| 1NF | Every column holds one atomic value; no repeating groups; rows identified by a key | Lists in a cell, `phone1/phone2/phone3` columns |
| 2NF | 1NF, and no non-key column depends on **part** of a composite key | Partial dependencies |
| 3NF | 2NF, and no non-key column depends on another non-key column | Transitive dependencies |
| BCNF | For every non-trivial FD `X -> Y`, X is a superkey | Dependencies whose left side is not a key, even into key columns |
| 4NF | BCNF, and no non-trivial multivalued dependency unless its left side is a superkey | Independent multivalued facts in one table |
| 5NF | Every join dependency is implied by the candidate keys | Tables that are the join of three or more projections |

"The key, the whole key, and nothing but the key" summarizes 1NF to 3NF (BCNF tightens "nothing but"). In practice, getting to 3NF/BCNF eliminates almost all real-world redundancy; 4NF and 5NF problems are rarer but appear in exactly the "everything in one junction table" designs that people build under time pressure.

### 6.1 First normal form

A table violates 1NF when a cell contains a list the business needs to look inside, or when a list is spread over numbered columns.

```sql
-- file: nf1_broken.sql
CREATE TABLE orders_1nf_bad (
    order_id integer PRIMARY KEY,
    customer_email text NOT NULL,
    skus text NOT NULL            -- comma-separated list
);
INSERT INTO orders_1nf_bad VALUES
  (1, 'alice@example.com', 'LAP-001,ACC-001'),
  (3, 'alice@example.com', 'ACC-002,ACC-003'),
  (7, 'bruno@example.com', 'LAP-001,AUD-001,ACC-001');

-- "which orders contain ACC-001?" needs string matching
SELECT order_id FROM orders_1nf_bad WHERE skus LIKE '%ACC-001%';
```
```text
 order_id 
----------
        1
        7
(2 rows)
```

That `LIKE` works today, but would also match `ACC-0010`; it cannot use a normal index; there is no FK to `products.sku`, so a typo is stored silently; quantities have nowhere to go; and "how many orders contain each SKU" needs string splitting. The decomposition moves the list into rows of a child table:

```sql
-- file: nf1_fixed.sql
CREATE TABLE orders_1nf (order_id integer PRIMARY KEY, customer_email text NOT NULL);
CREATE TABLE order_skus_1nf (
    order_id integer REFERENCES orders_1nf,
    sku      text    REFERENCES products (sku),
    PRIMARY KEY (order_id, sku)
);
INSERT INTO orders_1nf SELECT order_id, customer_email FROM orders_1nf_bad;
INSERT INTO order_skus_1nf
SELECT order_id, unnest(string_to_array(skus, ',')) FROM orders_1nf_bad;

SELECT sku, count(*) AS orders FROM order_skus_1nf GROUP BY sku ORDER BY orders DESC, sku;
```
```text
   sku   | orders 
---------+--------
 ACC-001 |      2
 LAP-001 |      2
 ACC-002 |      1
 ACC-003 |      1
 AUD-001 |      1
(5 rows)
```

Is a PostgreSQL array or a JSON array a 1NF violation? Formally it is a non-atomic value; practically, it is fine when the database treats it as **one value** (a list of tags shown together, a vector of measurements) and you do not need foreign keys or per-element facts. `products.attributes jsonb` in the shop is a deliberate example. If you find yourself writing `WHERE 'x' = ANY(col)` in most queries, adding per-element data, or wanting an FK per element, it should have been a child table. See [JSON, arrays, full-text and special types](08-json-arrays-full-text-and-special-types.md).

The numbered-columns variant (`phone1`, `phone2`, `phone3`) is the same mistake: it caps the list at 3, makes "find the customer with phone X" a three-way `OR`, and leaves NULL holes. Use a `customer_phones (customer_id, phone, kind)` child table.

### 6.2 Second normal form

2NF only matters for composite keys: a non-key column must depend on the **whole** key, not part of it.

```sql
-- file: nf2_broken.sql
CREATE TABLE order_lines_2nf_bad (
    order_id     integer,
    product_id   integer,
    quantity     integer NOT NULL,
    ordered_at   timestamptz NOT NULL,  -- depends on order_id only
    product_name text NOT NULL,         -- depends on product_id only
    PRIMARY KEY (order_id, product_id)
);
INSERT INTO order_lines_2nf_bad
SELECT oi.order_id, oi.product_id, oi.quantity, o.ordered_at, p.name
FROM order_items oi JOIN orders o USING (order_id) JOIN products p USING (product_id);

-- product_name is stored once per sale of the product
SELECT product_name, count(*) AS copies
FROM order_lines_2nf_bad GROUP BY product_name HAVING count(*) > 2 ORDER BY copies DESC;
```
```text
        product_name         | copies 
-----------------------------+--------
 Noise-Cancelling Headphones |      3
 Learning SQL                |      3
 Mechanical Keyboard         |      3
 UltraBook 14                |      3
(4 rows)
```

Decompose by moving each partially dependent column to a table keyed by the part of the key it depends on. Those tables are exactly `orders` and `products`; what is left is `order_items`. Proof that nothing was lost:

```sql
-- file: nf2_fixed.sql
CREATE TABLE ol_lines    AS SELECT order_id, product_id, quantity FROM order_lines_2nf_bad;
CREATE TABLE ol_orders   AS SELECT DISTINCT order_id, ordered_at   FROM order_lines_2nf_bad;
CREATE TABLE ol_products AS SELECT DISTINCT product_id, product_name FROM order_lines_2nf_bad;

-- lossless: rejoin and compare in both directions
SELECT count(*) AS missing FROM (
  SELECT * FROM order_lines_2nf_bad
  EXCEPT
  SELECT l.order_id, l.product_id, l.quantity, o.ordered_at, p.product_name
  FROM ol_lines l JOIN ol_orders o USING (order_id) JOIN ol_products p USING (product_id)) x;
SELECT count(*) AS spurious FROM (
  SELECT l.order_id, l.product_id, l.quantity, o.ordered_at, p.product_name
  FROM ol_lines l JOIN ol_orders o USING (order_id) JOIN ol_products p USING (product_id)
  EXCEPT
  SELECT * FROM order_lines_2nf_bad) x;
```
```text
 missing 
---------
       0
(1 row)

 spurious 
----------
        0
(1 row)
```

A decomposition is guaranteed lossless when the common column(s) of the two parts form a key of at least one of them (here `order_id` is the key of `ol_orders`, `product_id` the key of `ol_products`). The `EXCEPT` check in both directions is a habit worth keeping whenever you refactor a table on real data.

### 6.3 Third normal form

3NF forbids **transitive** dependencies: key -> A -> B, where A is not a key. Classic example: storing the country's name and currency on every customer:

```sql
-- file: nf3_broken.sql
CREATE TABLE customers_3nf_bad (
    customer_id  integer PRIMARY KEY,
    name         text NOT NULL,
    country      char(2) NOT NULL,
    country_name text NOT NULL,      -- country -> country_name
    currency     char(3) NOT NULL    -- country -> currency
);
INSERT INTO customers_3nf_bad VALUES
  (1, 'Alice Martin',  'FR', 'France',  'EUR'),
  (2, 'Bruno Rossi',   'IT', 'Italy',   'EUR'),
  (3, 'Chiara Bianchi','IT', 'Italia',  'EUR'),  -- inconsistent spelling
  (4, 'David Smith',   'GB', 'United Kingdom', 'GBP'),
  (5, 'Eva Novak',     'CZ', 'Czechia', 'EUR');  -- wrong: CZK

SELECT country, array_agg(DISTINCT country_name) AS names, array_agg(DISTINCT currency) AS currencies
FROM customers_3nf_bad GROUP BY country ORDER BY country;
```
```text
 country |       names        | currencies 
---------+--------------------+------------
 CZ      | {Czechia}          | {EUR}
 FR      | {France}           | {EUR}
 GB      | {"United Kingdom"} | {GBP}
 IT      | {Italia,Italy}     | {EUR}
(4 rows)
```

Each customer row is a chance to get the country wrong, and two rows already disagree on Italy's name. Moving the transitively dependent columns into a table keyed by their determinant gives one place to be right:

```sql
-- file: nf3_fixed.sql
CREATE TABLE countries (
    country_code char(2) PRIMARY KEY CHECK (country_code ~ '^[A-Z]{2}$'),
    name         text    NOT NULL UNIQUE,
    currency     char(3) NOT NULL
);
INSERT INTO countries VALUES
  ('CZ','Czechia','CZK'), ('DE','Germany','EUR'), ('ES','Spain','EUR'), ('FR','France','EUR'),
  ('GB','United Kingdom','GBP'), ('IT','Italy','EUR'), ('PT','Portugal','EUR'),
  ('SE','Sweden','SEK'), ('US','United States','USD'), ('KR','South Korea','KRW');

SELECT c.name, c.country, co.name AS country_name, co.currency
FROM customers c JOIN countries co ON co.country_code = c.country
ORDER BY c.customer_id;
```
```text
      name      | country |  country_name  | currency 
----------------+---------+----------------+----------
 Alice Martin   | FR      | France         | EUR
 Bruno Rossi    | IT      | Italy          | EUR
 Chiara Bianchi | IT      | Italy          | EUR
 David Smith    | GB      | United Kingdom | GBP
 Eva Novak      | CZ      | Czechia        | CZK
 Frank Müller   | DE      | Germany        | EUR
 Grace Lee      | US      | United States  | USD
 Hugo Silva     | PT      | Portugal       | EUR
 Ines García    | ES      | Spain          | EUR
 Jonas Berg     | SE      | Sweden         | SEK
(10 rows)
```

This `countries` table is reused later in the guide (section 17 and 22).

`employees.department` in the shop is a mild 3NF smell of a different kind: the department is a free-text value, so a department's facts (its head, cost centre, budget) would have nowhere to live except repeated on each employee row. Section 22 proposes a `departments` table.

### 6.4 Boyce-Codd normal form

3NF allows one loophole: an FD `X -> A` where X is not a key, **if A is part of some candidate key**. BCNF closes it: the left side of every non-trivial FD must be a superkey.

Requirement: "each customer has one account manager per sales region; each account manager works in exactly one region."

- FDs: `(customer_id, region) -> manager` and `manager -> region`.
- Candidate keys: `(customer_id, region)` and `(customer_id, manager)`.
- `manager -> region`: `manager` is not a superkey, but `region` is part of a key, so the table is in 3NF yet not in BCNF.

```sql
-- file: bcnf_broken.sql
CREATE TABLE account_managers_bad (
    customer_id integer,
    region      text,
    manager     text NOT NULL,
    PRIMARY KEY (customer_id, region)
);
INSERT INTO account_managers_bad VALUES
  (1, 'EMEA', 'Anna Marino'), (2, 'EMEA', 'Anna Marino'),
  (2, 'APAC', 'Matteo Galli'), (7, 'AMER', 'Laura Ferri');

-- the update anomaly: Anna moves to APAC, but only one of her rows is updated
UPDATE account_managers_bad SET region = 'APAC' WHERE customer_id = 1 AND manager = 'Anna Marino';
SELECT manager, array_agg(DISTINCT region) AS regions
FROM account_managers_bad GROUP BY manager ORDER BY manager;
```
```text
   manager    |   regions   
--------------+-------------
 Anna Marino  | {APAC,EMEA}
 Laura Ferri  | {AMER}
 Matteo Galli | {APAC}
(3 rows)
```

Anna is now in two regions, which the business says is impossible. (There is also an insert anomaly: a new manager cannot be assigned a region until they have a customer.) The BCNF decomposition is into `manager -> region` and `(customer_id, manager)`:

```sql
-- file: bcnf_fixed.sql
CREATE TABLE manager_regions (
    manager text PRIMARY KEY,
    region  text NOT NULL,
    UNIQUE (manager, region)           -- target for the composite FK below
);
CREATE TABLE customer_managers (
    customer_id integer NOT NULL REFERENCES customers,
    manager     text    NOT NULL,
    region      text    NOT NULL,      -- copied from manager_regions, kept honest by the FK
    PRIMARY KEY (customer_id, manager),
    UNIQUE (customer_id, region),      -- one manager per region per customer
    FOREIGN KEY (manager, region) REFERENCES manager_regions (manager, region) ON UPDATE CASCADE
);
INSERT INTO manager_regions VALUES ('Anna Marino','EMEA'), ('Matteo Galli','APAC'), ('Laura Ferri','AMER');
INSERT INTO customer_managers VALUES (1,'Anna Marino','EMEA'), (2,'Anna Marino','EMEA'),
                                     (2,'Matteo Galli','APAC'), (7,'Laura Ferri','AMER');
-- the move is now one UPDATE, cascaded to every customer row
UPDATE manager_regions SET region = 'APAC' WHERE manager = 'Anna Marino';
SELECT * FROM customer_managers ORDER BY customer_id, manager;
```
```text
ERROR:  duplicate key value violates unique constraint "customer_managers_customer_id_region_key"
DETAIL:  Key (customer_id, region)=(2, APAC) already exists.
CONTEXT:  SQL statement "UPDATE ONLY "public"."customer_managers" SET "manager" = $1, "region" = $2 WHERE $3 OPERATOR(pg_catalog.=) "manager" AND $4 OPERATOR(pg_catalog.=) "region""
 customer_id |   manager    | region 
-------------+--------------+--------
           1 | Anna Marino  | EMEA
           2 | Anna Marino  | EMEA
           2 | Matteo Galli | APAC
           7 | Laura Ferri  | AMER
(4 rows)
```

The cascade moved customer 2 into APAC twice (Anna and Matteo), which the `UNIQUE (customer_id, region)` constraint rejected: the rule "one manager per region per customer" is still enforced, and the move cannot be done blindly. That is the correct behaviour: the business must first reassign customer 2.

This illustrates the one known cost of BCNF: a pure BCNF decomposition (`manager_regions(manager, region)` plus `customer_managers(customer_id, manager)`) can **lose a dependency**: `(customer_id, region) -> manager` spans both tables and no single key can enforce it. The fix used above is a controlled redundancy: carry `region` into the child, pin it to the parent with a composite FK (so it can never disagree), and put the UNIQUE constraint on it. You get BCNF's single source of truth and keep the constraint.

### 6.5 Fourth normal form

A **multivalued dependency** (MVD) `X ->> Y` says that the set of Y values for a given X is independent of the other columns. Trouble starts when two independent multivalued facts share one table.

Requirement: "each product is available in a set of colours and with a set of warranty plans; any colour can be combined with any plan."

```sql
-- file: nf4_broken.sql
CREATE TABLE product_options_bad (
    product_id integer,
    color      text,
    warranty   text,
    PRIMARY KEY (product_id, color, warranty)  -- all-key table: it is in BCNF
);
INSERT INTO product_options_bad VALUES
  (1,'silver','1y'), (1,'silver','3y'), (1,'black','1y'), (1,'black','3y');

-- add a new colour; the developer inserts only one row
INSERT INTO product_options_bad VALUES (1, 'blue', '1y');

-- is blue available with the 3y warranty? the table now says no, contradicting the rule
SELECT color, array_agg(warranty ORDER BY warranty) AS warranties
FROM product_options_bad GROUP BY color ORDER BY color;
```
```text
 color  | warranties 
--------+------------
 black  | {1y,3y}
 blue   | {1y}
 silver | {1y,3y}
(3 rows)
```

The table is all-key, so it is in BCNF, yet it is redundant: each colour is stored once per warranty plan and every insert must create a whole cross product. The MVDs are `product_id ->> color` and `product_id ->> warranty`. 4NF puts each independent multivalued fact in its own table:

```sql
-- file: nf4_fixed.sql
CREATE TABLE product_colors     (product_id integer, color    text, PRIMARY KEY (product_id, color));
CREATE TABLE product_warranties (product_id integer, warranty text, PRIMARY KEY (product_id, warranty));
INSERT INTO product_colors     VALUES (1,'silver'), (1,'black'), (1,'blue');
INSERT INTO product_warranties VALUES (1,'1y'), (1,'3y');

-- the valid combinations are derived, never stored
SELECT c.product_id, c.color, w.warranty
FROM product_colors c JOIN product_warranties w USING (product_id)
ORDER BY c.color, w.warranty;
```
```text
 product_id | color  | warranty 
------------+--------+----------
          1 | black  | 1y
          1 | black  | 3y
          1 | blue   | 1y
          1 | blue   | 3y
          1 | silver | 1y
          1 | silver | 3y
(6 rows)
```

Adding a colour is now one row and automatically combines with every plan. If the business later says "but blue is not available with 3y", the facts are no longer independent, the MVD is gone, and a third table of *exceptions* or *allowed combinations* is the right model.

### 6.6 Fifth normal form

A table is in 5NF when it cannot be split into smaller tables that join back to it, except via its candidate keys. Violations come from **join dependencies** involving three or more tables, usually a "cyclic" business rule.

Requirement: "a supplier delivers a product into a region **whenever** the supplier carries the product, the supplier serves the region, and the product is sold in the region."

```sql
-- file: nf5_broken.sql
CREATE TABLE supply_bad (
    supplier text, product text, region text,
    PRIMARY KEY (supplier, product, region)
);
INSERT INTO supply_bad VALUES
  ('Nimbus', 'UltraBook', 'EU'), ('Nimbus', 'ProBook',  'EU'),
  ('Nimbus', 'UltraBook', 'US'), ('Orbit',  'UltraBook','EU'),
  ('Orbit',  'Mouse',     'EU'), ('Orbit',  'Mouse',    'UK');
-- Orbit starts serving the US; under the rule, every (Orbit, product, US) row
-- for products Orbit carries that are sold in the US must now be added by hand.
```

Because of the rule, the three-column table is exactly the join of its three two-column projections. Check it, and check that **two** projections are not enough (they produce spurious rows):

```sql
-- file: nf5_fixed.sql
CREATE TABLE supplier_products AS SELECT DISTINCT supplier, product FROM supply_bad;
CREATE TABLE supplier_regions  AS SELECT DISTINCT supplier, region  FROM supply_bad;
CREATE TABLE product_regions   AS SELECT DISTINCT product,  region  FROM supply_bad;

-- two projections: spurious rows appear
SELECT sp.supplier, sp.product, sr.region
FROM supplier_products sp JOIN supplier_regions sr USING (supplier)
EXCEPT SELECT * FROM supply_bad
ORDER BY 1, 2, 3;

-- all three projections: the join gives back exactly the original
SELECT count(*) AS rows_from_join,
       (SELECT count(*) FROM supply_bad) AS rows_original
FROM supplier_products sp
JOIN supplier_regions sr USING (supplier)
JOIN product_regions  pr USING (product, region);
SELECT sp.supplier, sp.product, sr.region
FROM supplier_products sp
JOIN supplier_regions sr USING (supplier)
JOIN product_regions  pr USING (product, region)
EXCEPT SELECT * FROM supply_bad;
```
```text
 supplier |  product  | region 
----------+-----------+--------
 Nimbus   | ProBook   | US
 Orbit    | UltraBook | UK
(2 rows)

 rows_from_join | rows_original 
----------------+---------------
              6 |             6
(1 row)

 supplier | product | region 
----------+---------+--------
(0 rows)
```

With two projections, the join invents `Nimbus / ProBook / US` and `Orbit / UltraBook / UK`, which never existed (ProBook is not sold in the US, UltraBook not in the UK: that is the fact carried by the third projection, `product_regions`); with all three, the result is exact. So the 5NF design stores the three binary facts, and "Orbit now serves the US" is a single insert into `supplier_regions`; every resulting (supplier, product, region) combination follows from the join.

Important caveat: whether 5NF applies depends entirely on the business rule. If suppliers choose arbitrarily which products to deliver to which regions, there is no join dependency, `supply_bad` is already in 5NF, and decomposing it would *invent* data. Normalization never changes what is true; it only removes repetition of what is true.

### 6.7 Beyond 5NF, and how far to go

- **6NF** splits a table so each holds a key plus at most one non-key column. It is used for temporal data warehouses (anchor modeling), where each attribute has its own history. In OLTP it is too fragmented.
- **DKNF** (domain-key normal form) asks that every constraint be a consequence of domains and keys. It is a useful ideal: the more of your rules are CHECK, UNIQUE, FK and exclusion constraints, the fewer anomalies are possible.

Rule of thumb: design to **BCNF** by default, check junction tables of three or more FKs for 4NF/5NF problems, and denormalize only deliberately and measurably (next section).

---

## 7. Deliberate denormalization

Denormalization means storing a fact more than once, or storing something derivable, **on purpose**, to make reads cheaper. It pays when all of these hold:

1. The read is frequent and measured to be too slow (or too expensive) when computed.
2. The writes to the source data are comparatively rare, or the redundancy can be maintained cheaply.
3. You have a mechanism that keeps the copy correct (constraint, trigger, generated column, materialized view refresh), or a documented tolerance for staleness.

Not everything that looks redundant is denormalization:

- `order_items.unit_price` is not a copy of `products.price`: it is the price **at the time of sale**, a different fact (section 5.2).
- A shipping address copied onto an order is the address **the order was shipped to**, which must not change when the customer moves (section 17).
- An FK column copied into a child to support a composite FK (`region` in section 6.4, `tenant_id` in section 16) is redundancy that the database itself keeps consistent.

### 7.1 Generated columns: zero-risk redundancy

A stored generated column is computed by the engine on every write, so it can never be wrong. Good for values you filter, sort or index by:

```sql
BEGIN;
ALTER TABLE order_items ADD COLUMN line_total numeric(12,2)
  GENERATED ALWAYS AS (quantity * unit_price) STORED;
SELECT order_id, product_id, quantity, unit_price, line_total
FROM order_items WHERE order_id = 7;
ROLLBACK;
```
```text
 order_id | product_id | quantity | unit_price | line_total 
----------+------------+----------+------------+------------
        7 |          1 |        1 |    1249.00 |    1249.00
        7 |          7 |        1 |     239.00 |     239.00
        7 |          4 |        2 |      29.90 |      59.80
(3 rows)
```

PostgreSQL 18+ also supports `VIRTUAL` generated columns (computed on read, no storage; the default kind since 18); MySQL/MariaDB support both `VIRTUAL` and `STORED`; SQLite supports both with `GENERATED ALWAYS AS (...) VIRTUAL|STORED`. Generated columns can only reference columns of the same row, so they cannot replace cross-table aggregates.

### 7.2 Trigger-maintained aggregate

An order total stored on `orders`, kept up to date by a trigger on `order_items`. Done here inside a transaction that is rolled back, so the shop tables are unchanged:

```sql
-- file: order_total_trigger.sql
BEGIN;
ALTER TABLE orders ADD COLUMN total_amount numeric(12,2) NOT NULL DEFAULT 0;
UPDATE orders o SET total_amount = coalesce(
  (SELECT sum(quantity * unit_price) FROM order_items i WHERE i.order_id = o.order_id), 0);

CREATE FUNCTION orders_recompute_total() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  UPDATE orders o SET total_amount = coalesce(
    (SELECT sum(quantity * unit_price) FROM order_items i WHERE i.order_id = o.order_id), 0)
  WHERE o.order_id IN (SELECT order_id FROM changed);
  RETURN NULL;
END $$;
-- statement-level triggers with transition tables: one recompute per statement
CREATE TRIGGER order_items_total_ins AFTER INSERT ON order_items
  REFERENCING NEW TABLE AS changed FOR EACH STATEMENT EXECUTE FUNCTION orders_recompute_total();
CREATE TRIGGER order_items_total_del AFTER DELETE ON order_items
  REFERENCING OLD TABLE AS changed FOR EACH STATEMENT EXECUTE FUNCTION orders_recompute_total();
CREATE TRIGGER order_items_total_upd AFTER UPDATE ON order_items
  REFERENCING NEW TABLE AS changed FOR EACH STATEMENT EXECUTE FUNCTION orders_recompute_total();

INSERT INTO order_items VALUES (18, 13, 2, 39.99);
UPDATE order_items SET quantity = 2 WHERE order_id = 18 AND product_id = 5;
SELECT order_id, total_amount FROM orders WHERE order_id = 18;

-- the consistency check you should schedule for every denormalized value
SELECT o.order_id, o.total_amount, sum(i.quantity * i.unit_price) AS actual
FROM orders o LEFT JOIN order_items i USING (order_id)
GROUP BY o.order_id HAVING o.total_amount <> coalesce(sum(i.quantity * i.unit_price), 0);
ROLLBACK;
```
```text
 order_id | total_amount 
----------+--------------
       18 |      1556.98
(1 row)

 order_id | total_amount | actual 
----------+--------------+--------
(0 rows)
```

1299.00 + 2 x 89.00 + 2 x 39.99 = 1556.98, and the drift check returns nothing. The costs you accept with this design: every write to `order_items` now also writes `orders` (more WAL, more row versions), concurrent writers to lines of the same order serialize on the order row, and bulk loads that disable triggers silently break the invariant. An `UPDATE` that moves a line to a different order would also need the `OLD TABLE`; production code uses both transition tables.

### 7.3 Materialized views: denormalize without touching the base tables

For reporting, a materialized view is usually better than columns maintained by triggers: the base schema stays normalized and the copy is rebuilt from scratch on refresh, so it cannot drift, only be stale.

```sql
-- file: product_sales_mv.sql
CREATE MATERIALIZED VIEW product_sales AS
SELECT p.product_id, p.sku, p.name,
       count(DISTINCT oi.order_id)           AS orders,
       coalesce(sum(oi.quantity), 0)         AS units,
       coalesce(sum(oi.quantity * oi.unit_price), 0) AS revenue
FROM products p
LEFT JOIN (order_items oi
           JOIN orders o ON o.order_id = oi.order_id AND o.status <> 'cancelled')
       ON oi.product_id = p.product_id
GROUP BY p.product_id;
CREATE UNIQUE INDEX ON product_sales (product_id);   -- required for CONCURRENTLY

REFRESH MATERIALIZED VIEW CONCURRENTLY product_sales;
SELECT sku, name, orders, units, revenue FROM product_sales ORDER BY revenue DESC LIMIT 5;
```
```text
   sku   |            name             | orders | units | revenue 
---------+-----------------------------+--------+-------+---------
 LAP-001 | UltraBook 14                |      3 |     3 | 3847.00
 LAP-002 | ProBook 16                  |      1 |     1 | 2199.00
 KIT-001 | Espresso Machine            |      2 |     2 |  798.00
 AUD-001 | Noise-Cancelling Headphones |      3 |     3 |  737.00
 LAP-003 | StudentBook 13              |      1 |     1 |  649.00
(5 rows)
```

The parenthesized join matters: writing `LEFT JOIN order_items ... LEFT JOIN orders o ON ... AND o.status <> 'cancelled'` would keep the lines of cancelled orders (it only drops the order row) and silently count their revenue. Materialized views hide their query behind a table name, so review them like code.

MySQL and MariaDB have no materialized views; the equivalent is a summary table refreshed by a scheduled event or by the application. SQLite has none either.

### 7.4 A denormalization decision table

| Technique | Consistency | Staleness | Write cost | Use when |
|---|---|---|---|---|
| Generated column | Always correct | None | Small, same row | Derived value from the same row, needs index/sort |
| Expression index | Always correct | None | Index maintenance | You only need to search by the derived value |
| Trigger-maintained column | Correct if triggers never bypassed | None | Extra write per change, contention | Hot read path, cross-row aggregate, low write rate |
| Materialized view | Correct at refresh time | Until next refresh | Refresh cost | Reports, dashboards, tolerant of minutes of lag |
| Application-maintained copy | Only as good as every code path | Varies | Varies | Avoid; if unavoidable, add a drift-check job |
| Copy into a fact table (ETL) | Batch-correct | Batch interval | Off the OLTP path | Analytics (section 19) |

---

## 8. Lookup tables vs enums vs CHECK constraints

Columns with a small fixed set of values (status, type, kind, priority) can be constrained in three ways. The shop uses a `CHECK` on `orders.status`.

### 8.1 CHECK constraint

```sql
INSERT INTO orders (customer_id, status, ordered_at) VALUES (1, 'refunded', '2026-12-01');
```
```text
ERROR:  new row for relation "orders" violates check constraint "orders_status_check"
DETAIL:  Failing row contains (21, 1, refunded, 2026-12-01 00:00:00+00, null).
```

Simple, portable (MySQL enforces CHECK since 8.0.16, MariaDB since 10.2, SQLite always), no join needed. Adding a value means replacing the constraint. On a big table, add the new constraint as `NOT VALID` (no scan, enforced for new rows) and `VALIDATE` it separately; validation takes only a `SHARE UPDATE EXCLUSIVE` lock, so reads and writes continue:

```sql
BEGIN;
ALTER TABLE orders DROP CONSTRAINT orders_status_check;
ALTER TABLE orders ADD CONSTRAINT orders_status_check
  CHECK (status IN ('pending','paid','shipped','delivered','cancelled','refunded')) NOT VALID;
ALTER TABLE orders VALIDATE CONSTRAINT orders_status_check;
SELECT conname, convalidated, pg_get_constraintdef(oid) FROM pg_constraint WHERE conname = 'orders_status_check';
ROLLBACK;
```
```text
       conname       | convalidated |                                                          pg_get_constraintdef                                                          
---------------------+--------------+----------------------------------------------------------------------------------------------------------------------------------------
 orders_status_check | t            | CHECK ((status = ANY (ARRAY['pending'::text, 'paid'::text, 'shipped'::text, 'delivered'::text, 'cancelled'::text, 'refunded'::text])))
(1 row)
```

Weaknesses: the list of values is invisible to the application (it cannot ask the database "what are the statuses?" without parsing the constraint), you cannot attach data to a value (a label, a sort order, "is final"), and the same list must be repeated in every table that uses it.

### 8.2 PostgreSQL ENUM types

```sql
-- file: enum_status.sql
CREATE TYPE order_status AS ENUM ('pending', 'paid', 'shipped', 'delivered', 'cancelled');
CREATE TABLE orders_enum (order_id integer PRIMARY KEY, status order_status NOT NULL);
INSERT INTO orders_enum SELECT order_id, status::order_status FROM orders;

-- enums sort and compare by declaration order, not alphabetically
SELECT status, count(*) FROM orders_enum GROUP BY status ORDER BY status;
SELECT count(*) AS at_least_shipped FROM orders_enum WHERE status BETWEEN 'shipped' AND 'delivered';
SELECT enum_range(NULL::order_status);
```
```text
  status   | count 
-----------+-------
 pending   |     2
 paid      |     2
 shipped   |     2
 delivered |    10
 cancelled |     2
(5 rows)

 at_least_shipped 
------------------
               12
(1 row)

                 enum_range                 
--------------------------------------------
 {pending,paid,shipped,delivered,cancelled}
(1 row)
```

```sql
ALTER TYPE order_status ADD VALUE 'refunded' AFTER 'delivered';
SELECT enum_range(NULL::order_status);
-- there is no DROP VALUE
ALTER TYPE order_status DROP VALUE 'refunded';
```
```text
                     enum_range                      
-----------------------------------------------------
 {pending,paid,shipped,delivered,refunded,cancelled}
(1 row)

ERROR:  dropping an enum value is not implemented
LINE 1: ALTER TYPE order_status DROP VALUE 'refunded';
                                ^
```

Enums are 4 bytes on disk, readable, type-safe, and their order is meaningful. But values cannot be removed (you must create a new type and migrate every column), `ADD VALUE` used inside a transaction cannot be used until it commits, and enum values are not portable.

### 8.3 MySQL and MariaDB ENUM

MySQL's `ENUM` is a column attribute, stored as a 1-2 byte index. Its surprises: `ORDER BY` uses the index (declaration order), not the text, and comparisons with numbers use the index:

```sql
-- file: mysql_enum.sql
CREATE TABLE t_enum (id int PRIMARY KEY, status ENUM('pending','paid','shipped','delivered','cancelled') NOT NULL);
INSERT INTO t_enum VALUES (1,'shipped'), (2,'cancelled'), (3,'paid'), (4,'pending');
SELECT id, status, status + 0 AS idx FROM t_enum ORDER BY status;
SELECT id, status FROM t_enum ORDER BY CAST(status AS CHAR);
INSERT INTO t_enum VALUES (5, 'refunded');
```
```text
+----+-----------+-----+
| id | status    | idx |
+----+-----------+-----+
|  4 | pending   |   1 |
|  3 | paid      |   2 |
|  1 | shipped   |   3 |
|  2 | cancelled |   5 |
+----+-----------+-----+
+----+-----------+
| id | status    |
+----+-----------+
|  2 | cancelled |
|  3 | paid      |
|  4 | pending   |
|  1 | shipped   |
+----+-----------+
ERROR 1265 (01000) at line 6: Data truncated for column 'status' at row 1
```

Adding a value at the **end** of the list is an instant metadata change; inserting it in the middle or removing one rebuilds the table. With `sql_mode` lacking `STRICT_TRANS_TABLES`, an invalid value is silently stored as `''` (index 0) with a warning, which is one more reason to keep strict mode on.

### 8.4 Lookup (reference) tables

A lookup table turns the value list into data, with room for attributes and an FK to enforce it:

```sql
-- file: lookup_status.sql
CREATE TABLE order_statuses (
    status      text PRIMARY KEY,          -- natural key: readable FK values, no join needed
    label       text NOT NULL,
    sort_order  smallint NOT NULL UNIQUE,
    is_final    boolean NOT NULL
);
INSERT INTO order_statuses VALUES
  ('pending','Awaiting payment',1,false), ('paid','Paid',2,false),
  ('shipped','Shipped',3,false), ('delivered','Delivered',4,true), ('cancelled','Cancelled',5,true);

CREATE TABLE orders_lookup (
    order_id integer PRIMARY KEY,
    status   text NOT NULL REFERENCES order_statuses ON UPDATE CASCADE
);
INSERT INTO orders_lookup SELECT order_id, status FROM orders;

SELECT s.label, count(o.order_id) AS orders, s.is_final
FROM order_statuses s LEFT JOIN orders_lookup o USING (status)
GROUP BY s.status ORDER BY s.sort_order;

-- adding a value is an INSERT, retiring one is possible once unused
INSERT INTO order_statuses VALUES ('refunded','Refunded',6,true);
DELETE FROM order_statuses WHERE status = 'pending';
```
```text
      label       | orders | is_final 
------------------+--------+----------
 Awaiting payment |      2 | f
 Paid             |      2 | f
 Shipped          |      2 | f
 Delivered        |     10 | t
 Cancelled        |      2 | t
(5 rows)

ERROR:  update or delete on table "order_statuses" violates foreign key constraint "orders_lookup_status_fkey" on table "orders_lookup"
DETAIL:  Key (status)=(pending) is still referenced from table "orders_lookup".
```

Using the **code as the primary key** (`'paid'`) rather than a surrogate integer keeps the referencing column readable and avoids joins for most queries; the cost is a few bytes per row. A lookup table can also drive UIs (dropdowns), translations, and the state machine of section 18.

### 8.5 Choosing

| Criterion | CHECK | PG ENUM | MySQL ENUM | Lookup table |
|---|---|---|---|---|
| Storage | the value (text) | 4 bytes | 1-2 bytes | the FK value |
| Add a value | replace constraint | `ALTER TYPE ... ADD VALUE` | `ALTER TABLE` (instant at end) | `INSERT` |
| Remove a value | replace constraint | new type + migration | table rebuild | `DELETE` (FK protects) |
| Attach attributes (label, order, flags) | no | order only | order only | yes |
| Application can list values | parse DDL | `enum_range()` | parse `information_schema` | `SELECT` |
| Reuse in many tables | repeat it | yes (a type) | repeat it | yes (FK) |
| Portable | yes | no | no | yes |

Rule of thumb: **CHECK** for small lists that are part of the code's logic and change only with a code release (`'debit'/'credit'`); **lookup table** for anything business users might extend, anything with attributes, or anything shared by several tables; **PG ENUM** when you want a type with meaningful ordering and you are sure values are only ever added.

### 8.6 SQLite: foreign keys are off by default

In SQLite, a lookup table only protects you if foreign key enforcement is enabled **per connection**:

```sql
CREATE TABLE statuses (status TEXT PRIMARY KEY);
INSERT INTO statuses VALUES ('pending'), ('paid');
CREATE TABLE o (id INTEGER PRIMARY KEY, status TEXT NOT NULL REFERENCES statuses);
INSERT INTO o VALUES (1, 'bogus');            -- accepted: FKs not enforced
PRAGMA foreign_keys = ON;
INSERT INTO o VALUES (2, 'bogus');            -- now rejected
SELECT * FROM o;
```
```text
Error near line 6: FOREIGN KEY constraint failed
╭────┬────────╮
│ id │ status │
╞════╪════════╡
│  1 │ bogus  │
╰────┴────────╯
```

Every SQLite application should run `PRAGMA foreign_keys = ON` right after opening a connection. Also consider `STRICT` tables (3.37+), which reject values of the wrong type instead of storing them anyway.

---

## 9. Hierarchies: four ways to store a tree

Trees are everywhere: categories, org charts, folders, threaded comments, bills of materials. The shop's `categories` table is a small tree:

```text
Electronics (1)
  Computers (2)
    Laptops (3)
    Accessories (4)
  Audio (5)
Home (6)
  Kitchen (7)
Books (8)
```

Four standard representations exist. They trade write simplicity against read speed and integrity:

| Model | Storage | Subtree query | Ancestors | Insert leaf | Move subtree | Referential integrity |
|---|---|---|---|---|---|---|
| Adjacency list | `parent_id` FK | Recursive CTE | Recursive CTE | 1 row | 1 row | Full (FK) |
| Path enumeration / ltree | path string per node | Prefix / `<@` (indexable) | `@>` / split path | 1 row | Rewrite all descendants' paths | None on path contents |
| Nested sets | `lft`, `rgt` integers | `BETWEEN` (indexable) | `lft < x AND rgt > x` | Shift half the table | Renumber a large range | None |
| Closure table | ancestor-descendant pairs table | Join on ancestor | Join on descendant | depth + 1 rows | Delete + insert pairs | Full (FKs) |

### 9.1 Adjacency list

What the shop has. Children are a simple query; whole subtrees need a recursive CTE (covered in depth in [Window functions and CTEs](06-window-functions-and-ctes.md)):

```sql
-- the subtree under Electronics, with depth and a readable path
WITH RECURSIVE sub AS (
  SELECT category_id, name, parent_id, 0 AS depth, name::text AS path
  FROM categories WHERE category_id = 1
  UNION ALL
  SELECT c.category_id, c.name, c.parent_id, s.depth + 1, s.path || ' > ' || c.name
  FROM categories c JOIN sub s ON c.parent_id = s.category_id
)
SELECT category_id, repeat('  ', depth) || name AS tree, path FROM sub ORDER BY path;
```
```text
 category_id |      tree       |                 path                  
-------------+-----------------+---------------------------------------
           1 | Electronics     | Electronics
           5 |   Audio         | Electronics > Audio
           2 |   Computers     | Electronics > Computers
           4 |     Accessories | Electronics > Computers > Accessories
           3 |     Laptops     | Electronics > Computers > Laptops
(5 rows)
```

```sql
-- ancestors of Accessories, bottom-up
WITH RECURSIVE up AS (
  SELECT category_id, name, parent_id, 0 AS level FROM categories WHERE category_id = 4
  UNION ALL
  SELECT c.category_id, c.name, c.parent_id, up.level + 1
  FROM categories c JOIN up ON c.category_id = up.parent_id
)
SELECT level, name FROM up ORDER BY level;
```
```text
 level |    name     
-------+-------------
     0 | Accessories
     1 | Computers
     2 | Electronics
(3 rows)
```

The same query works on MySQL 8, MariaDB 10.2+ and SQLite 3.8.3+ (all support `WITH RECURSIVE`); MySQL needs the string column cast to a wide enough type in the anchor, because the anchor fixes the column type:

```sql
WITH RECURSIVE sub AS (
  SELECT category_id, name, 0 AS depth, CAST(name AS CHAR(200)) AS path
  FROM categories WHERE category_id = 1
  UNION ALL
  SELECT c.category_id, c.name, s.depth + 1, CONCAT(s.path, ' > ', c.name)
  FROM categories c JOIN sub s ON c.parent_id = s.category_id
)
SELECT category_id, path FROM sub ORDER BY path;
```
```text
+-------------+---------------------------------------+
| category_id | path                                  |
+-------------+---------------------------------------+
|           1 | Electronics                           |
|           5 | Electronics > Audio                   |
|           2 | Electronics > Computers               |
|           4 | Electronics > Computers > Accessories |
|           3 | Electronics > Computers > Laptops     |
+-------------+---------------------------------------+
```

Integrity: the FK guarantees every parent exists, and a `CHECK (parent_id <> category_id)` (which the shop lacks) would prevent the trivial self-loop, but a longer **cycle** (A under B, B under A) is not prevented by any declarative constraint. Either check in a trigger before updates of `parent_id` (walk up from the new parent and refuse if you meet the node), or protect queries with the SQL-standard `CYCLE` clause (PostgreSQL 14+):

```sql
BEGIN;
UPDATE categories SET parent_id = 3 WHERE category_id = 2;   -- Computers under Laptops: a cycle
WITH RECURSIVE sub AS (
  SELECT category_id, name, parent_id FROM categories WHERE category_id = 2
  UNION ALL
  SELECT c.category_id, c.name, c.parent_id FROM categories c JOIN sub s ON c.parent_id = s.category_id
) CYCLE category_id SET is_cycle USING path
SELECT category_id, name, is_cycle, path FROM sub;
ROLLBACK;
```
```text
 category_id |    name     | is_cycle |     path      
-------------+-------------+----------+---------------
           2 | Computers   | f        | {(2)}
           3 | Laptops     | f        | {(2),(3)}
           4 | Accessories | f        | {(2),(4)}
           2 | Computers   | t        | {(2),(3),(2)}
(4 rows)
```

Without the `CYCLE` clause that query would loop forever (or until the recursion limit in MySQL: `cte_max_recursion_depth`, default 1000).

Adjacency lists are the right default: simplest, fully constrained, cheap writes, and recursive CTEs are fast for trees of thousands to low millions of nodes when `parent_id` is indexed.

### 9.2 Path enumeration and ltree

Store the path from the root in each row. As plain text (`'1/2/4/'`), a prefix `LIKE` finds subtrees and works with a `text_pattern_ops` B-tree index. PostgreSQL's `ltree` extension makes this a real type with operators and GiST indexing:

```sql
-- file: ltree_categories.sql
CREATE EXTENSION IF NOT EXISTS ltree;
CREATE TABLE categories_ltree (
    category_id integer PRIMARY KEY,
    name        text NOT NULL,
    path        ltree NOT NULL UNIQUE
);
-- build the paths from the adjacency list
INSERT INTO categories_ltree
WITH RECURSIVE t AS (
  SELECT category_id, name, text2ltree(category_id::text) AS path FROM categories WHERE parent_id IS NULL
  UNION ALL
  SELECT c.category_id, c.name, t.path || c.category_id::text
  FROM categories c JOIN t ON c.parent_id = t.category_id
)
SELECT * FROM t;
CREATE INDEX ON categories_ltree USING gist (path);

SELECT category_id, name, path, nlevel(path) AS depth FROM categories_ltree ORDER BY path;
```
```text
 category_id |    name     | path  | depth 
-------------+-------------+-------+-------
           1 | Electronics | 1     |     1
           2 | Computers   | 1.2   |     2
           3 | Laptops     | 1.2.3 |     3
           4 | Accessories | 1.2.4 |     3
           5 | Audio       | 1.5   |     2
           6 | Home        | 6     |     1
           7 | Kitchen     | 6.7   |     2
           8 | Books       | 8     |     1
(8 rows)
```

```sql
-- subtree of Computers (descendants including itself): <@ means "is descendant of"
SELECT name, path FROM categories_ltree WHERE path <@ '1.2' ORDER BY path;
-- ancestors of Accessories: @> means "is ancestor of"
SELECT name, path FROM categories_ltree WHERE path @> '1.2.4' ORDER BY path;
-- lquery patterns: any node exactly two levels below a root
SELECT name, path FROM categories_ltree WHERE path ~ '*{1}.*{1}.*{1}';
```
```text
    name     | path  
-------------+-------
 Computers   | 1.2
 Laptops     | 1.2.3
 Accessories | 1.2.4
(3 rows)

    name     | path  
-------------+-------
 Electronics | 1
 Computers   | 1.2
 Accessories | 1.2.4
(3 rows)

    name     | path  
-------------+-------
 Laptops     | 1.2.3
 Accessories | 1.2.4
(2 rows)
```

Moving a subtree rewrites every descendant's path in one statement:

```sql
BEGIN;
-- move Audio (1.5) under Computers (1.2)
UPDATE categories_ltree
SET path = '1.2' || subpath(path, nlevel('1.5') - 1)
WHERE path <@ '1.5';
SELECT name, path FROM categories_ltree WHERE path <@ '1.2' ORDER BY path;
ROLLBACK;
```
```text
    name     | path  
-------------+-------
 Computers   | 1.2
 Laptops     | 1.2.3
 Accessories | 1.2.4
 Audio       | 1.2.5
(4 rows)
```

Weaknesses: nothing guarantees that the IDs inside a path exist or that a node's path equals its parent's path plus itself; storing names instead of IDs in paths makes renames expensive; MySQL, MariaDB and SQLite have no ltree, so you use text paths and `LIKE 'prefix%'`.

### 9.3 Nested sets

Each node gets two numbers, `lft` and `rgt`, assigned by a depth-first walk; a node's descendants are exactly the nodes whose `lft` lies between its own `lft` and `rgt`.

```sql
-- file: nested_sets.sql
CREATE TABLE categories_ns (
    category_id integer PRIMARY KEY,
    name        text NOT NULL,
    lft         integer NOT NULL,
    rgt         integer NOT NULL,
    CHECK (lft < rgt),
    UNIQUE (lft) DEFERRABLE,      -- deferrable: inserts shift many values at once
    UNIQUE (rgt) DEFERRABLE
);
INSERT INTO categories_ns VALUES
  (1,'Electronics',1,10), (2,'Computers',2,7), (3,'Laptops',3,4), (4,'Accessories',5,6),
  (5,'Audio',8,9), (6,'Home',11,14), (7,'Kitchen',12,13), (8,'Books',15,16);

-- subtree of Electronics: a single range scan, no recursion
SELECT c.name, c.lft, c.rgt
FROM categories_ns c, categories_ns root
WHERE root.category_id = 1 AND c.lft BETWEEN root.lft AND root.rgt
ORDER BY c.lft;

-- leaves are nodes with rgt = lft + 1; descendant count is (rgt - lft - 1) / 2
SELECT name, (rgt - lft - 1) / 2 AS descendants, rgt = lft + 1 AS is_leaf
FROM categories_ns ORDER BY lft;
```
```text
    name     | lft | rgt 
-------------+-----+-----
 Electronics |   1 |  10
 Computers   |   2 |   7
 Laptops     |   3 |   4
 Accessories |   5 |   6
 Audio       |   8 |   9
(5 rows)

    name     | descendants | is_leaf 
-------------+-------------+---------
 Electronics |           4 | f
 Computers   |           2 | f
 Laptops     |           0 | t
 Accessories |           0 | t
 Audio       |           0 | t
 Home        |           1 | f
 Kitchen     |           0 | t
 Books       |           0 | t
(8 rows)
```

```sql
-- ancestors of Accessories, and depth via a self-join count
SELECT a.name FROM categories_ns a, categories_ns n
WHERE n.category_id = 4 AND a.lft < n.lft AND a.rgt > n.rgt ORDER BY a.lft;
```
```text
    name     
-------------
 Electronics
 Computers
(2 rows)
```

Inserting is the problem. Adding "Monitors" as the last child of Computers (rgt = 7) shifts every node to the right:

```sql
BEGIN;
SET CONSTRAINTS ALL DEFERRED;
UPDATE categories_ns SET rgt = rgt + 2 WHERE rgt >= 7;
UPDATE categories_ns SET lft = lft + 2 WHERE lft > 7;
INSERT INTO categories_ns VALUES (9, 'Monitors', 7, 8);
SELECT name, lft, rgt FROM categories_ns ORDER BY lft;
ROLLBACK;
```
```text
    name     | lft | rgt 
-------------+-----+-----
 Electronics |   1 |  12
 Computers   |   2 |   9
 Laptops     |   3 |   4
 Accessories |   5 |   6
 Monitors    |   7 |   8
 Audio       |  10 |  11
 Home        |  13 |  16
 Kitchen     |  14 |  15
 Books       |  17 |  18
(9 rows)
```

Two things to notice. First, the constraints had to be `DEFERRABLE` (checked at commit, after `SET CONSTRAINTS ALL DEFERRED`): with plain `UNIQUE` constraints the first `UPDATE` fails half way, because PostgreSQL checks non-deferrable uniqueness row by row and Computers' new `rgt` of 9 briefly collides with Audio's old `rgt` of 9 (`ERROR: duplicate key value violates unique constraint "categories_ns_rgt_key"`, `Key (rgt)=(9) already exists`). Second, adding one leaf rewrote 6 of the 8 existing rows: on average an insert rewrites half the tree, and every insert conflicts with every other one. Nested sets suit trees that are read constantly and edited rarely (a product taxonomy published once a day, a static document outline), ideally rebuilt in bulk from an adjacency list.

### 9.4 Closure table

Store every ancestor-descendant pair, including each node with itself at depth 0:

```sql
-- file: closure_table.sql
CREATE TABLE category_paths (
    ancestor_id   integer NOT NULL REFERENCES categories ON DELETE CASCADE,
    descendant_id integer NOT NULL REFERENCES categories ON DELETE CASCADE,
    depth         integer NOT NULL CHECK (depth >= 0),
    PRIMARY KEY (ancestor_id, descendant_id)
);
CREATE INDEX ON category_paths (descendant_id);

INSERT INTO category_paths
WITH RECURSIVE t AS (
  SELECT category_id AS ancestor_id, category_id AS descendant_id, 0 AS depth FROM categories
  UNION ALL
  SELECT t.ancestor_id, c.category_id, t.depth + 1
  FROM t JOIN categories c ON c.parent_id = t.descendant_id
)
SELECT * FROM t;
SELECT count(*) AS pairs FROM category_paths;

-- subtree of Electronics with depth: one join, no recursion
SELECT c.name, p.depth FROM category_paths p JOIN categories c ON c.category_id = p.descendant_id
WHERE p.ancestor_id = 1 ORDER BY p.depth, c.name;
```
```text
 pairs 
-------
    15
(1 row)

    name     | depth 
-------------+-------
 Electronics |     0
 Audio       |     1
 Computers   |     1
 Accessories |     2
 Laptops     |     2
(5 rows)
```

The closure table shines at **aggregating over subtrees**, which is the most common category query in a shop: "how many products and how much stock under each category, including subcategories?"

```sql
SELECT a.name AS category,
       count(p.product_id) AS products,
       coalesce(sum(p.stock), 0) AS stock
FROM categories a
JOIN category_paths cp ON cp.ancestor_id = a.category_id
LEFT JOIN products p ON p.category_id = cp.descendant_id
GROUP BY a.category_id, a.name
ORDER BY a.category_id;
```
```text
  category   | products | stock 
-------------+----------+-------
 Electronics |        8 |   372
 Computers   |        6 |   307
 Laptops     |        3 |    17
 Accessories |        3 |   290
 Audio       |        2 |    65
 Home        |        4 |   110
 Kitchen     |        3 |    60
 Books       |        3 |   165
(8 rows)
```

Inserting a leaf adds one row per ancestor plus the self row; moving a subtree deletes the pairs that link it to its old ancestors and inserts the cross product with the new ones:

```sql
-- file: closure_insert_move.sql
BEGIN;
INSERT INTO categories VALUES (9, 'Monitors', 2);
INSERT INTO category_paths (ancestor_id, descendant_id, depth)
SELECT ancestor_id, 9, depth + 1 FROM category_paths WHERE descendant_id = 2
UNION ALL SELECT 9, 9, 0;

-- move the Audio subtree (5) under Computers (2)
DELETE FROM category_paths
WHERE descendant_id IN (SELECT descendant_id FROM category_paths WHERE ancestor_id = 5)
  AND ancestor_id NOT IN (SELECT descendant_id FROM category_paths WHERE ancestor_id = 5);
INSERT INTO category_paths (ancestor_id, descendant_id, depth)
SELECT super.ancestor_id, sub.descendant_id, super.depth + sub.depth + 1
FROM category_paths super CROSS JOIN category_paths sub
WHERE super.descendant_id = 2 AND sub.ancestor_id = 5;
UPDATE categories SET parent_id = 2 WHERE category_id = 5;

SELECT c.name, p.depth FROM category_paths p JOIN categories c ON c.category_id = p.descendant_id
WHERE p.ancestor_id = 2 ORDER BY p.depth, c.name;
ROLLBACK;
```
```text
    name     | depth 
-------------+-------
 Computers   |     0
 Accessories |     1
 Audio       |     1
 Laptops     |     1
 Monitors    |     1
(5 rows)
```

The closure table is fully constrained by FKs and works the same in every engine (no recursion needed for reads). Its costs are storage (O(n x depth) rows) and the discipline of keeping it in sync with `parent_id`, ideally in the same transaction or by triggers. Keeping `parent_id` as the source of truth and the closure table as a derived index is a robust hybrid.

### 9.5 Which one?

- Default to the **adjacency list**. It is enough for most trees, especially in PostgreSQL, MySQL 8+ and SQLite where recursive CTEs are available.
- Add a **closure table** when subtree aggregation or "is X under Y?" checks are hot, or when you need it on an engine without recursion.
- Use **ltree / materialized paths** for deep, read-heavy trees where you want indexed subtree and pattern queries and moves are rare (file paths, taxonomy codes).
- Use **nested sets** only for nearly static trees rebuilt in bulk.

Employees form a tree too; [Window functions and CTEs](06-window-functions-and-ctes.md) walks the org chart with recursive CTEs.

---

## 10. Polymorphic associations and better alternatives

A **polymorphic association** is one column that refers to rows in *different* tables depending on a second "type" column. ORMs popularized it (`commentable_type`, `commentable_id`). It looks economical; it gives up referential integrity.

```sql
-- file: polymorphic_bad.sql
CREATE TABLE comments_poly (
    comment_id       integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    commentable_type text    NOT NULL CHECK (commentable_type IN ('product', 'order')),
    commentable_id   integer NOT NULL,     -- no FK possible: which table would it reference?
    body             text    NOT NULL
);
INSERT INTO comments_poly (commentable_type, commentable_id, body) VALUES
  ('product', 1, 'Great battery life'),
  ('order',   7, 'Customer asked for gift wrap'),
  ('product', 999, 'Orphan: product 999 does not exist');   -- accepted

-- every read needs a CASE or a UNION over the possible targets
SELECT c.comment_id, c.commentable_type,
       coalesce(p.name, 'order #' || o.order_id, '(missing!)') AS target, c.body
FROM comments_poly c
LEFT JOIN products p ON c.commentable_type = 'product' AND p.product_id = c.commentable_id
LEFT JOIN orders   o ON c.commentable_type = 'order'   AND o.order_id   = c.commentable_id
ORDER BY c.comment_id;
```
```text
 comment_id | commentable_type |    target    |                body                
------------+------------------+--------------+------------------------------------
          1 | product          | UltraBook 14 | Great battery life
          2 | order            | order #7     | Customer asked for gift wrap
          3 | product          | (missing!)   | Orphan: product 999 does not exist
(3 rows)
```

Problems: orphans are possible (shown), deleting a product does not cascade to its comments, the optimizer cannot use FK knowledge, and every query needs the type in the join condition. Three alternatives:

### 10.1 Exclusive arc: one nullable FK per target

```sql
-- file: exclusive_arc.sql
CREATE TABLE comments_arc (
    comment_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    product_id integer REFERENCES products ON DELETE CASCADE,
    order_id   integer REFERENCES orders   ON DELETE CASCADE,
    body       text NOT NULL,
    CHECK (num_nonnulls(product_id, order_id) = 1)      -- exactly one target
);
CREATE INDEX ON comments_arc (product_id) WHERE product_id IS NOT NULL;
CREATE INDEX ON comments_arc (order_id)   WHERE order_id   IS NOT NULL;

INSERT INTO comments_arc (product_id, body) VALUES (1, 'Great battery life');
INSERT INTO comments_arc (order_id, body)   VALUES (7, 'Customer asked for gift wrap');
INSERT INTO comments_arc (product_id, body) VALUES (999, 'Orphan attempt');
INSERT INTO comments_arc (product_id, order_id, body) VALUES (1, 7, 'Both?');
```
```text
ERROR:  insert or update on table "comments_arc" violates foreign key constraint "comments_arc_product_id_fkey"
DETAIL:  Key (product_id)=(999) is not present in table "products".
ERROR:  new row for relation "comments_arc" violates check constraint "comments_arc_check"
DETAIL:  Failing row contains (4, 1, 7, Both?).
```

`num_nonnulls()` is PostgreSQL; portably write `CHECK ((product_id IS NOT NULL)::int + (order_id IS NOT NULL)::int = 1)` or, in MySQL/MariaDB/SQLite where booleans are integers, `CHECK ((product_id IS NOT NULL) + (order_id IS NOT NULL) = 1)`. The exclusive arc is the best choice for a handful of target types. Each new target type needs a column, an index and a CHECK change.

### 10.2 Separate association tables

`product_comments(comment_id, product_id)` and `order_comments(comment_id, order_id)`, each with real FKs, sharing a `comments` table for the body. Clean and fully constrained; adding a target type is a new table and needs no change to existing ones. Reads across all types use `UNION ALL`.

### 10.3 Common supertype

Give every "commentable" thing a row in a parent table and reference the parent:

```sql
-- file: supertype.sql
CREATE TABLE commentables (
    commentable_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    kind           text NOT NULL CHECK (kind IN ('product', 'order')),
    UNIQUE (commentable_id, kind)
);
CREATE TABLE product_ext (
    product_id     integer PRIMARY KEY REFERENCES products,
    commentable_id integer NOT NULL UNIQUE,
    kind           text NOT NULL DEFAULT 'product' CHECK (kind = 'product'),
    FOREIGN KEY (commentable_id, kind) REFERENCES commentables (commentable_id, kind)
);
CREATE TABLE comments_super (
    comment_id     integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    commentable_id integer NOT NULL REFERENCES commentables,
    body           text NOT NULL
);
WITH c AS (INSERT INTO commentables (kind) VALUES ('product') RETURNING commentable_id)
INSERT INTO product_ext (product_id, commentable_id) SELECT 1, commentable_id FROM c;
INSERT INTO comments_super (commentable_id, body)
SELECT commentable_id, 'Great battery life' FROM product_ext WHERE product_id = 1;

SELECT p.name, cs.body
FROM comments_super cs JOIN product_ext pe USING (commentable_id) JOIN products p USING (product_id);
```
```text
     name     |        body        
--------------+--------------------
 UltraBook 14 | Great battery life
(1 row)
```

The `(commentable_id, kind)` composite FK plus the `CHECK (kind = 'product')` guarantees a commentable row is used by at most one kind of subtype. This is the classic **supertype/subtype** (class table inheritance) pattern; it scales to many target types and is how you would model "parties" (persons and organizations) or "accounts". It costs an extra row and join per entity.

| Approach | FK integrity | Cascades | New target type | Query shape |
|---|---|---|---|---|
| Polymorphic (`type`, `id`) | none | none | no DDL | CASE / conditional joins |
| Exclusive arc | full | yes | add column + CHECK | `COALESCE` over joins |
| Separate tables | full | yes | add table | `UNION ALL` |
| Supertype | full | yes | add subtype table | join through supertype |

---

## 11. Entity-attribute-value vs JSON

**Entity-attribute-value** (EAV) stores each attribute as a row: `(entity_id, attribute, value)`. It is used when the set of attributes varies per entity and is not known at design time (product specs, user-defined fields, lab results). The shop instead uses `products.attributes jsonb`. Here is the same data in EAV form:

```sql
-- file: eav.sql
CREATE TABLE product_eav (
    product_id integer NOT NULL REFERENCES products,
    attribute  text    NOT NULL,
    value      text    NOT NULL,
    PRIMARY KEY (product_id, attribute)
);
INSERT INTO product_eav
SELECT product_id, key, value FROM products, jsonb_each_text(attributes);
SELECT count(*) AS eav_rows FROM product_eav;

-- reconstructing one row per product needs a pivot
SELECT product_id,
       max(value) FILTER (WHERE attribute = 'brand')  AS brand,
       max(value) FILTER (WHERE attribute = 'ram_gb') AS ram_gb,
       max(value) FILTER (WHERE attribute = 'color')  AS color
FROM product_eav WHERE product_id <= 4 GROUP BY product_id ORDER BY product_id;
```
```text
 eav_rows 
----------
       32
(1 row)

 product_id | brand  | ram_gb | color  
------------+--------+--------+--------
          1 | Nimbus | 16     | silver
          2 | Nimbus | 32     | grey
          3 | Orbit  | 8      | (null)
          4 | Orbit  | (null) | (null)
(4 rows)
```

The typing problem: every value is text, so nothing stops a wrong value from being stored, and the first bad value breaks every query that needs a cast:

```sql
BEGIN;
-- EAV accepts anything: someone types the unit into the value
INSERT INTO product_eav VALUES (5, 'ram_gb', '16GB');
SELECT product_id, value::int AS ram FROM product_eav WHERE attribute = 'ram_gb' AND value::int >= 16;
ROLLBACK;
```
```text
ERROR:  invalid input syntax for type integer: "16GB"
```

Even without bad data, a cast in `WHERE` is fragile: SQL does not guarantee the order in which `attribute = 'ram_gb'` and `value::int >= 16` are evaluated, so a query that works today can fail on a non-numeric value of another attribute after a plan change. The safe form is `CASE WHEN attribute = 'ram_gb' THEN value::int END >= 16`, or a typed EAV variant with `value_int`, `value_text`, `value_date` columns, which brings its own problems.

The same questions on the `jsonb` column:

```sql
-- typed comparison, one row per product, no pivot
SELECT product_id, name, attributes->>'brand' AS brand, (attributes->>'ram_gb')::int AS ram_gb
FROM products WHERE (attributes->>'ram_gb')::int >= 16;

-- containment, which a GIN index can serve
SELECT name FROM products WHERE attributes @> '{"brand": "Orbit", "wireless": true}';

-- jsonb keeps the JSON type: numbers and booleans stay numbers and booleans
SELECT key, jsonb_typeof(value) AS type FROM products, jsonb_each(attributes) WHERE product_id = 4;
```
```text
 product_id |     name     | brand  | ram_gb 
------------+--------------+--------+--------
          1 | UltraBook 14 | Nimbus |     16
          2 | ProBook 16   | Nimbus |     32
(2 rows)

      name      
----------------
 Wireless Mouse
(1 row)

   key    |  type   
----------+---------
 brand    | string
 wireless | boolean
(2 rows)
```

And you can constrain JSON, which EAV cannot do without triggers:

```sql
BEGIN;
ALTER TABLE products ADD CONSTRAINT attributes_is_object CHECK (jsonb_typeof(attributes) = 'object');
ALTER TABLE products ADD CONSTRAINT ram_is_positive_int
  CHECK (NOT attributes ? 'ram_gb' OR (jsonb_typeof(attributes->'ram_gb') = 'number'
                                       AND (attributes->>'ram_gb')::numeric > 0));
UPDATE products SET attributes = attributes || '{"ram_gb": "lots"}' WHERE product_id = 1;
ROLLBACK;
```
```text
ERROR:  new row for relation "products" violates check constraint "ram_is_positive_int"
DETAIL:  Failing row contains (1, LAP-001, UltraBook 14, 3, 1299.00, 12, {"brand": "Nimbus", "color": "silver", "ram_gb": "lots"}, f).
```

| | EAV | JSON column (`jsonb`, MySQL `JSON`) | Real columns |
|---|---|---|---|
| Rows per entity | one per attribute | one | one |
| Value types | all text (or one column per type) | JSON types | SQL types |
| Constraints | per-row only, needs triggers | CHECK on expressions | full |
| Reassemble an entity | pivot, N joins or `GROUP BY` | read the column | read the row |
| Index a value | index on `(attribute, value)` text | expression or GIN index | normal index |
| Add an attribute | insert rows | write the key | `ALTER TABLE` |
| Statistics for the planner | poor | poor-ish (expression stats help) | good |

**Why JSON usually wins over EAV**: one row per entity, typed values, a single read, containment indexes and expression CHECKs. **When to use real columns instead**: as soon as an attribute is common to most rows, queried often, or needs an FK, promote it out of JSON into a column (the shop could promote `brand`, see section 22). A good hybrid is "known columns plus a JSON bag for the long tail". EAV remains defensible when attributes need their own metadata (units, who entered them, when, validation rules stored as data) — and then it is really a properly modeled `attribute_definitions` + typed values design, not a generic three-column table.

---

## 12. Tagging and many-to-many relationships with attributes

### 12.1 Tags as a junction table

```sql
-- file: tags.sql
CREATE TABLE tags (
    tag_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name   text NOT NULL,
    CONSTRAINT tags_name_lower CHECK (name = lower(name)),
    UNIQUE (name)
);
CREATE TABLE product_tags (
    product_id integer NOT NULL REFERENCES products ON DELETE CASCADE,
    tag_id     integer NOT NULL REFERENCES tags     ON DELETE CASCADE,
    PRIMARY KEY (product_id, tag_id)
);
CREATE INDEX ON product_tags (tag_id);

INSERT INTO tags (name) VALUES ('wireless'), ('gift'), ('bestseller'), ('portable'), ('premium');
INSERT INTO product_tags
SELECT p.product_id, t.tag_id FROM products p JOIN tags t ON
  (t.name = 'wireless'   AND p.attributes @> '{"wireless": true}') OR
  (t.name = 'gift'       AND p.sku IN ('AUD-002','KIT-002','BOK-003','HOM-001')) OR
  (t.name = 'bestseller' AND p.sku IN ('LAP-001','ACC-001','BOK-001','AUD-001')) OR
  (t.name = 'portable'   AND p.sku IN ('LAP-001','LAP-003','AUD-002','AUD-001')) OR
  (t.name = 'premium'    AND p.price >= 249);

SELECT t.name, count(*) AS products FROM tags t JOIN product_tags pt USING (tag_id)
GROUP BY t.name ORDER BY products DESC, t.name;
```
```text
    name    | products 
------------+----------
 premium    |        5
 bestseller |        4
 gift       |        4
 portable   |        4
 wireless   |        3
(5 rows)
```

The two classic tag queries are "any of" (a simple `IN`) and "all of", which is **relational division**: group by the product and require as many matches as tags asked for.

```sql
-- products tagged with ALL of: wireless, portable
SELECT p.name
FROM products p JOIN product_tags pt USING (product_id) JOIN tags t USING (tag_id)
WHERE t.name IN ('wireless', 'portable')
GROUP BY p.product_id, p.name
HAVING count(*) = 2
ORDER BY p.name;

-- products tagged with ANY of them
SELECT DISTINCT p.name
FROM products p JOIN product_tags pt USING (product_id) JOIN tags t USING (tag_id)
WHERE t.name IN ('wireless', 'portable')
ORDER BY p.name;
```
```text
            name             
-----------------------------
 Bluetooth Speaker
 Noise-Cancelling Headphones
(2 rows)

            name             
-----------------------------
 Bluetooth Speaker
 Noise-Cancelling Headphones
 StudentBook 13
 UltraBook 14
 Wireless Mouse
(5 rows)
```

`HAVING count(*) = 2` is correct only because the PK forbids duplicate (product, tag) pairs; with duplicates you would need `count(DISTINCT tag_id)`.

### 12.2 Tags as an array column

PostgreSQL's alternative is a `text[]` column with a GIN index; `@>` means "contains all", `&&` means "overlaps" (any):

```sql
-- file: tags_array.sql
CREATE TABLE products_tagged AS
SELECT p.product_id, p.name,
       coalesce(array_agg(t.name ORDER BY t.name) FILTER (WHERE t.name IS NOT NULL), '{}') AS tags
FROM products p LEFT JOIN product_tags pt USING (product_id) LEFT JOIN tags t USING (tag_id)
GROUP BY p.product_id, p.name;
CREATE INDEX ON products_tagged USING gin (tags);

SELECT name, tags FROM products_tagged WHERE tags @> ARRAY['wireless','portable'];
SELECT name, tags FROM products_tagged WHERE tags && ARRAY['gift'] ORDER BY name;
```
```text
            name             |                  tags                  
-----------------------------+----------------------------------------
 Noise-Cancelling Headphones | {bestseller,portable,premium,wireless}
 Bluetooth Speaker           | {gift,portable,wireless}
(2 rows)

        name        |           tags           
--------------------+--------------------------
 Bluetooth Speaker  | {gift,portable,wireless}
 Chef Knife         | {gift}
 Desk Lamp          | {gift}
 Il Nome della Rosa | {gift}
(4 rows)
```

| | Junction table | Array column |
|---|---|---|
| Tag vocabulary enforced | yes (FK) | no (any string; a CHECK can enforce format only) |
| Rename a tag | one row | rewrite every array containing it |
| Tag attributes (colour, owner, created_at per tagging) | yes | no |
| "All of" / "any of" queries | `GROUP BY ... HAVING` / `IN` | `@>` / `&&`, GIN-indexed |
| Read a product with its tags | join + aggregate | single row |
| Portability | everywhere | PostgreSQL (MySQL: JSON arrays with multi-valued indexes) |

Free-form, user-generated tags with no vocabulary management fit the array; curated tags used for navigation, with renames and per-tag metadata, fit the junction table.

### 12.3 When the relationship itself has identity

A junction table whose PK is the pair of FKs says "this pair can occur **once**". `order_items (order_id, product_id)` therefore forbids the same product appearing on two lines of one order:

```sql
INSERT INTO order_items VALUES (1, 1, 1, 999.00);
```
```text
ERROR:  duplicate key value violates unique constraint "order_items_pkey"
DETAIL:  Key (order_id, product_id)=(1, 1) already exists.
```

That is a real business limitation: two units of the same laptop at different prices (one discounted), or a gift-wrapped and a normal copy of the same book, cannot be recorded as separate lines. When the relationship can repeat, or has its own lifecycle (a line is shipped, returned, refunded independently), it is an entity in its own right and deserves its own key: either `(order_id, line_no)` or a surrogate `order_item_id`, with `product_id` as a plain FK. Section 22 applies this to the shop.

Other relationship attributes worth recognizing as such: enrollment date and grade (student-course), role (person-project), quantity and price (order-product), cost and lead time (product-supplier, section 3.3), valid period (employee-department, section 13).

---

## 13. Temporal data

Most business facts change over time, and most schemas store only the current value. When the business asks "what was the price on 1 March?" or "which department was Luca in when he approved this?", an overwrite-in-place schema cannot answer. There are two independent time dimensions:

| Dimension | Also called | Meaning | Who sets it | Example |
|---|---|---|---|---|
| Valid time | application time, business time | When the fact is true in the real world | The application / user | "This price applies from 1 June to 30 June" |
| Transaction time | system time | When the database believed the fact | The database, automatically | "This row was current from 10:02 to 14:30 yesterday" |

A table that has both is **bitemporal**: it can answer "what did we think on 1 May that the price would be on 1 June?". SQL:2011 standardized both (`PERIOD FOR`, `WITHOUT OVERLAPS`, `FOR PORTION OF`, `WITH SYSTEM VERSIONING`, `FOR SYSTEM_TIME AS OF`), and engines have implemented different subsets.

Always store periods as **half-open** intervals `[start, end)`: the start is included, the end excluded. Consecutive periods then meet exactly (`[Jan 1, Jun 1)` and `[Jun 1, ...)`) with no gaps, no overlaps, and no "23:59:59.999" hacks. Use NULL or `infinity` (or an unbounded range) for "until further notice".

### 13.1 Valid time with a range and an exclusion constraint

Before PostgreSQL 18, and still a perfectly good design, a price history uses a `daterange` and an **exclusion constraint** that forbids two overlapping periods for the same product. The `=` on an integer inside a GiST index needs the `btree_gist` extension:

```sql
-- file: price_history.sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
CREATE TABLE product_prices (
    product_id integer       NOT NULL REFERENCES products,
    price      numeric(10,2) NOT NULL CHECK (price >= 0),
    valid      daterange     NOT NULL CHECK (NOT isempty(valid)),
    EXCLUDE USING gist (product_id WITH =, valid WITH &&)
);
INSERT INTO product_prices VALUES
  (1, 1299.00, '[2025-09-01,2026-04-01)'),
  (1, 1249.00, '[2026-04-01,2026-04-15)'),   -- spring promotion
  (1, 1299.00, '[2026-04-15,)'),             -- open-ended: current price
  (7,  249.00, '[2025-09-01,2026-04-05)'),
  (7,  239.00, '[2026-04-05,2026-04-12)'),
  (7,  249.00, '[2026-04-12,)');

-- overlapping periods are rejected
INSERT INTO product_prices VALUES (1, 999.00, '[2026-11-27,2026-12-01)');
```
```text
ERROR:  conflicting key value violates exclusion constraint "product_prices_product_id_valid_excl"
DETAIL:  Key (product_id, valid)=(1, [2026-11-27,2026-12-01)) conflicts with existing key (product_id, valid)=(1, [2026-04-15,)).
```

Point-in-time lookup uses the containment operator `@>`, served by the GiST index:

```sql
SELECT product_id, price, valid FROM product_prices
WHERE valid @> date '2026-04-10' ORDER BY product_id;
```
```text
 product_id |  price  |          valid          
------------+---------+-------------------------
          1 | 1249.00 | [2026-04-01,2026-04-15)
          7 |  239.00 | [2026-04-05,2026-04-12)
(2 rows)
```

That explains the odd prices in the shop data: order 7 (10 April 2026) bought the UltraBook at 1249.00 and the headphones at 239.00. A temporal join verifies every order line against the price history:

```sql
SELECT oi.order_id, o.ordered_at::date AS day, oi.product_id, oi.unit_price, pp.price AS list_price,
       oi.unit_price = pp.price AS matches
FROM order_items oi
JOIN orders o USING (order_id)
JOIN product_prices pp ON pp.product_id = oi.product_id AND pp.valid @> o.ordered_at::date
ORDER BY oi.order_id, oi.product_id;
```
```text
 order_id |    day     | product_id | unit_price | list_price | matches 
----------+------------+------------+------------+------------+---------
        1 | 2026-01-05 |          1 |    1299.00 |    1299.00 | t
        5 | 2026-03-01 |          7 |     249.00 |     249.00 | t
        7 | 2026-04-10 |          1 |    1249.00 |    1249.00 | t
        7 | 2026-04-10 |          7 |     239.00 |     239.00 | t
       16 | 2026-10-12 |          7 |     249.00 |     249.00 | t
       18 | 2026-11-20 |          1 |    1299.00 |    1299.00 | t
(6 rows)
```

### 13.2 Temporal primary keys: WITHOUT OVERLAPS (PostgreSQL 18+)

PostgreSQL 18 implemented the SQL:2011 temporal primary key: the last column of a `PRIMARY KEY` or `UNIQUE` constraint may be a range marked `WITHOUT OVERLAPS`, meaning "unique for each point in time". It is backed by a GiST index, so integer key columns again need `btree_gist` (without it you get `data type integer has no default operator class for access method "gist"`). Tested on 19.0:

```sql
-- file: temporal_pk.sql
CREATE TABLE departments_t (
    department_id integer   NOT NULL,
    name          text      NOT NULL,
    budget        numeric(12,2),
    valid         daterange NOT NULL,
    PRIMARY KEY (department_id, valid WITHOUT OVERLAPS)
);
INSERT INTO departments_t VALUES
  (10, 'Engineering', 900000, '[2018-01-01,2026-01-01)'),
  (10, 'Engineering', 1200000, '[2026-01-01,)'),          -- budget raised for 2026
  (20, 'Sales',       500000, '[2018-01-01,)'),
  (30, 'Support',     300000, '[2020-06-01,2026-07-01)');  -- Support was dissolved mid-2026

INSERT INTO departments_t VALUES (20, 'Sales & Marketing', 650000, '[2026-09-01,)');
```
```text
ERROR:  conflicting key value violates exclusion constraint "departments_t_pkey"
DETAIL:  Key (department_id, valid)=(20, [2026-09-01,)) conflicts with existing key (department_id, valid)=(20, [2018-01-01,)).
```

```sql
\d departments_t
```
```text
                  Table "public.departments_t"
    Column     |     Type      | Collation | Nullable | Default 
---------------+---------------+-----------+----------+---------
 department_id | integer       |           | not null | 
 name          | text          |           | not null | 
 budget        | numeric(12,2) |           |          | 
 valid         | daterange     |           | not null | 
Indexes:
    "departments_t_pkey" PRIMARY KEY (department_id, valid WITHOUT OVERLAPS)
```

The constraint is an exclusion constraint under the hood (it appears under Indexes as `WITHOUT OVERLAPS`); the advantage over writing `EXCLUDE USING gist` yourself is that it is a real primary key, so it can be the target of a temporal foreign key.

### 13.3 Temporal foreign keys: PERIOD (PostgreSQL 18+)

A temporal FK says: for the whole period of the child row, the referenced key must exist in the parent, possibly **covered by several consecutive parent rows**. Here: an employee can only be assigned to a department for dates when that department exists.

```sql
-- file: temporal_fk.sql
CREATE TABLE employee_assignments (
    employee_id   integer   NOT NULL REFERENCES employees,
    department_id integer   NOT NULL,
    valid         daterange NOT NULL,
    PRIMARY KEY (employee_id, valid WITHOUT OVERLAPS),
    FOREIGN KEY (department_id, PERIOD valid) REFERENCES departments_t (department_id, PERIOD valid)
);
-- Marco in Engineering since 2019: spans both Engineering rows (2018-2025 and 2026-), accepted
INSERT INTO employee_assignments VALUES (2, 10, '[2019-06-15,)');
-- Elena in Support from 2020: but Support ends on 2026-07-01, so an open-ended assignment is rejected
INSERT INTO employee_assignments VALUES (9, 30, '[2020-11-30,)');
-- the corrected assignment ends when Support does, then continues in Sales
INSERT INTO employee_assignments VALUES (9, 30, '[2020-11-30,2026-07-01)'), (9, 20, '[2026-07-01,)');
-- deleting a department period that is still referenced is blocked
DELETE FROM departments_t WHERE department_id = 30;
SELECT e.name, d.name AS department, a.valid AS assignment, d.valid AS department_row
FROM employee_assignments a
JOIN employees e USING (employee_id)
JOIN departments_t d ON d.department_id = a.department_id AND d.valid && a.valid
ORDER BY e.name, lower(a.valid), lower(d.valid);
```
```text
ERROR:  insert or update on table "employee_assignments" violates foreign key constraint "employee_assignments_department_id_valid_fkey"
DETAIL:  Key (department_id, valid)=(30, [2020-11-30,)) is not present in table "departments_t".
ERROR:  update or delete on table "departments_t" violates foreign key constraint "employee_assignments_department_id_valid_fkey" on table "employee_assignments"
DETAIL:  Key (department_id, valid)=(30, [2020-06-01,2026-07-01)) is still referenced from table "employee_assignments".
    name     | department  |       assignment        |     department_row      
-------------+-------------+-------------------------+-------------------------
 Elena Bruno | Support     | [2020-11-30,2026-07-01) | [2020-06-01,2026-07-01)
 Elena Bruno | Sales       | [2026-07-01,)           | [2018-01-01,)
 Marco Greco | Engineering | [2019-06-15,)           | [2018-01-01,2026-01-01)
 Marco Greco | Engineering | [2019-06-15,)           | [2026-01-01,)
(4 rows)
```

Note how Marco's single assignment joins to two Engineering rows: the department's attributes changed in 2026, the assignment did not. That is exactly the coverage semantics: the FK checked that the union of the parent periods covers `[2019-06-15,)`.

What PostgreSQL 19 does **not** have yet is the DML half of SQL:2011 application time, `UPDATE/DELETE ... FOR PORTION OF`, which splits rows automatically:

```sql
UPDATE departments_t FOR PORTION OF valid FROM '2026-03-01' TO '2026-04-01'
SET budget = 1300000 WHERE department_id = 10;
```
```text
ERROR:  syntax error at or near "FOR"
LINE 1: UPDATE departments_t FOR PORTION OF valid FROM '2026-03-01' ...
                             ^
```

Until then you split periods yourself: shorten the existing row and insert the new piece(s) in one transaction. Temporal FKs also support only `NO ACTION`/`RESTRICT`, not `CASCADE` or `SET NULL`. And note that `WITHOUT OVERLAPS` forbids overlaps but not **gaps**; "a department must have a budget row for every day of its life" needs a check of its own.

### 13.4 MariaDB: application-time periods and system versioning

MariaDB 10.5+ implements both halves of SQL:2011 application time, including `FOR PORTION OF`, plus system-versioned tables. MariaDB 11.4:

```sql
-- file: maria_periods.sql
CREATE TABLE price_periods (
    product_id int NOT NULL,
    price      decimal(10,2) NOT NULL,
    valid_from date NOT NULL,
    valid_to   date NOT NULL,
    PERIOD FOR valid (valid_from, valid_to),
    PRIMARY KEY (product_id, valid WITHOUT OVERLAPS)
);
INSERT INTO price_periods VALUES (1, 1299.00, '2026-01-01', '9999-12-31');
INSERT INTO price_periods VALUES (1, 1199.00, '2026-06-01', '2026-07-01');
-- Black Friday: the engine splits the row into three
UPDATE price_periods FOR PORTION OF valid FROM '2026-11-27' TO '2026-12-01'
SET price = 1099.00 WHERE product_id = 1;
SELECT * FROM price_periods ORDER BY valid_from;
```
```text
ERROR 1062 (23000) at line 11: Duplicate entry '1-2026-07-01-2026-06-01' for key 'PRIMARY'
+------------+---------+------------+------------+
| product_id | price   | valid_from | valid_to   |
+------------+---------+------------+------------+
|          1 | 1299.00 | 2026-01-01 | 2026-11-27 |
|          1 | 1099.00 | 2026-11-27 | 2026-12-01 |
|          1 | 1299.00 | 2026-12-01 | 9999-12-31 |
+------------+---------+------------+------------+
```

(The duplicate-key message for an overlap is not very readable, but the overlap is rejected.) A **system-versioned** table keeps every past version of each row automatically, in hidden `row_start`/`row_end` columns:

```sql
-- file: maria_system_versioning.sql
CREATE TABLE stock_sv (product_id int PRIMARY KEY, stock int NOT NULL) WITH SYSTEM VERSIONING;
INSERT INTO stock_sv VALUES (1, 12);
UPDATE stock_sv SET stock = 11 WHERE product_id = 1;
UPDATE stock_sv SET stock = 9  WHERE product_id = 1;
SELECT product_id, stock FROM stock_sv;
SELECT product_id, stock, row_start, row_end FROM stock_sv FOR SYSTEM_TIME ALL ORDER BY row_start;
```
```text
+------------+-------+
| product_id | stock |
+------------+-------+
|          1 |     9 |
+------------+-------+
+------------+-------+----------------------------+----------------------------+
| product_id | stock | row_start                  | row_end                    |
+------------+-------+----------------------------+----------------------------+
|          1 |    12 | 2026-12-13 21:57:40.832213 | 2026-12-13 21:57:40.836696 |
|          1 |    11 | 2026-12-13 21:57:40.836696 | 2026-12-13 21:57:40.841067 |
|          1 |     9 | 2026-12-13 21:57:40.841067 | 2038-01-19 03:14:07.999999 |
+------------+-------+----------------------------+----------------------------+
```

(Timestamps differ on every run.) Queries use `FOR SYSTEM_TIME AS OF TIMESTAMP '...'`, `BETWEEN ... AND ...` or `ALL`. The current row's `row_end` is the maximum `TIMESTAMP` value, `2038-01-19 03:14:07.999999` in 11.4 (MariaDB 11.5 extended the range). History grows forever unless you partition it (`PARTITION BY SYSTEM_TIME`) or purge it with `DELETE HISTORY`.

SQL Server has had system-versioned temporal tables since 2016; the history lives in a separate table:

```sql
-- SQL Server 2025 (not run)
CREATE TABLE dbo.stock (
    product_id int PRIMARY KEY,
    stock      int NOT NULL,
    valid_from datetime2 GENERATED ALWAYS AS ROW START NOT NULL,
    valid_to   datetime2 GENERATED ALWAYS AS ROW END   NOT NULL,
    PERIOD FOR SYSTEM_TIME (valid_from, valid_to)
) WITH (SYSTEM_VERSIONING = ON (HISTORY_TABLE = dbo.stock_history));
SELECT * FROM dbo.stock FOR SYSTEM_TIME AS OF '2026-06-01T00:00:00';
```

Oracle offers Flashback Query (`AS OF TIMESTAMP`) backed by undo, and Flashback Data Archive for long retention. MySQL and SQLite have neither periods nor system versioning; use the trigger approach below.

### 13.5 History tables with triggers (transaction time in PostgreSQL)

PostgreSQL has no built-in system versioning. A history table plus a trigger gives the same result and works on any engine with triggers:

```sql
-- file: history_table.sql
ALTER TABLE products ADD COLUMN sys_period tstzrange NOT NULL DEFAULT tstzrange(now(), NULL);

CREATE TABLE products_history (LIKE products);
CREATE INDEX ON products_history USING gist (product_id, sys_period);

CREATE FUNCTION products_versioning() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  -- close the old version's period and copy it to the history table...
  OLD.sys_period := tstzrange(lower(OLD.sys_period), now());
  INSERT INTO products_history VALUES (OLD.*);
  IF TG_OP = 'UPDATE' THEN
    NEW.sys_period := tstzrange(now(), NULL);   -- ...and the new one starts now
    RETURN NEW;
  END IF;
  RETURN OLD;
END $$;

CREATE TRIGGER products_versioning BEFORE UPDATE OR DELETE ON products
  FOR EACH ROW EXECUTE FUNCTION products_versioning();
```

```sql
-- the history needs time to pass between versions to be readable; pg_sleep separates them
UPDATE products SET price = 1199.00 WHERE sku = 'LAP-001';
DO $$ BEGIN PERFORM pg_sleep(0.2); END $$;
UPDATE products SET price = 1249.00, stock = 10 WHERE sku = 'LAP-001';

SELECT 'history' AS src, price, stock, sys_period FROM products_history WHERE product_id = 1
UNION ALL
SELECT 'current', price, stock, sys_period FROM products WHERE product_id = 1
ORDER BY sys_period;
```
```text
   src   |  price  | stock |                            sys_period                             
---------+---------+-------+-------------------------------------------------------------------
 history | 1299.00 |    12 | ["2026-12-13 21:57:40.93373+00","2026-12-13 21:57:41.046835+00")
 history | 1199.00 |    12 | ["2026-12-13 21:57:41.046835+00","2026-12-13 21:57:41.256341+00")
 current | 1249.00 |    10 | ["2026-12-13 21:57:41.256341+00",)
(3 rows)
```

(Timestamps vary per run.) An "as of" query unions the current table with the history and filters with `@>`:

```sql
-- the version that was current 0.1 seconds after the first update
WITH t AS (SELECT lower(sys_period) + interval '0.1 s' AS ts FROM products_history
           WHERE product_id = 1 ORDER BY sys_period OFFSET 1 LIMIT 1)
SELECT v.price, v.stock
FROM (SELECT product_id, price, stock, sys_period FROM products
      UNION ALL
      SELECT product_id, price, stock, sys_period FROM products_history) v, t
WHERE v.product_id = 1 AND v.sys_period @> t.ts;
```
```text
  price  | stock 
---------+-------
 1199.00 |    12
(1 row)
```

Restore the shop data and remove the versioning again:

```sql
DROP TRIGGER products_versioning ON products;
UPDATE products SET price = 1299.00, stock = 12 WHERE sku = 'LAP-001';
ALTER TABLE products DROP COLUMN sys_period;
DROP TABLE products_history;
```

Details that matter in production: `now()` is the transaction start time, so two updates in one transaction produce an empty range (`tstzrange(x, x)` is empty; filter or use `clock_timestamp()`); the trigger must also run on `DELETE` (it does) so deleted rows survive in history; and schema changes must be applied to both tables. The extension `temporal_tables` and the `periods` extension package this pattern for PostgreSQL.

### 13.6 Slowly changing dimensions (SCD)

In data warehouses (section 19), the same problem is named by the Kimball **slowly changing dimension** types:

| Type | Behaviour | History kept |
|---|---|---|
| 0 | Never change the attribute (original value retained) | Original only |
| 1 | Overwrite in place | None |
| 2 | Close the current row, insert a new row with a new surrogate key | Full, one row per version |
| 3 | Keep a `previous_value` column next to the current one | One step |
| 4 | Current table plus separate history table (as in 13.5) | Full, separate table |
| 6 | 1 + 2 + 3 combined: type 2 rows that also carry the current value | Full, plus "current" on every row |

Type 1 is just an `UPDATE`. Type 2 needs a **version surrogate key**, because the fact table must point at the version that was current when the fact happened:

```sql
-- file: scd2.sql
CREATE TABLE dim_customer (
    customer_key integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,  -- one per version
    customer_id  integer NOT NULL,                                  -- the business key
    name         text    NOT NULL,
    city         text,
    country      char(2) NOT NULL,
    valid_from   date    NOT NULL,
    valid_to     date    NOT NULL DEFAULT 'infinity',
    is_current   boolean NOT NULL DEFAULT true
);
CREATE UNIQUE INDEX dim_customer_one_current ON dim_customer (customer_id) WHERE is_current;

INSERT INTO dim_customer (customer_id, name, city, country, valid_from)
SELECT customer_id, name, city, country, created_at::date FROM customers;

-- Bruno moves from Milan to Turin on 2026-06-01: close the old version, open a new one
WITH closed AS (
  UPDATE dim_customer SET valid_to = '2026-06-01', is_current = false
  WHERE customer_id = 2 AND is_current
  RETURNING customer_id, name, country
)
INSERT INTO dim_customer (customer_id, name, city, country, valid_from)
SELECT customer_id, name, 'Turin', country, '2026-06-01' FROM closed;

SELECT customer_key, customer_id, city, valid_from, valid_to, is_current
FROM dim_customer WHERE customer_id = 2 ORDER BY valid_from;
```
```text
 customer_key | customer_id | city  | valid_from |  valid_to  | is_current 
--------------+-------------+-------+------------+------------+------------
            2 |           2 | Milan | 2025-02-03 | 2026-06-01 | f
           11 |           2 | Turin | 2026-06-01 | infinity   | t
(2 rows)
```

Facts loaded after the move get `customer_key = 11`; old facts keep pointing at key 2, so "revenue by customer city" reports Milan for the January and April orders and Turin for September, which is what actually happened. With type 1 the entire history would silently move to Turin.

---

## 14. Audit trails

An audit trail answers "who changed what, when, from what to what". It differs from temporal history (section 13) in purpose: history is queried by the business ("price on 1 March"), audit by security, support and compliance ("who set this price, and from where?"). Requirements typically are: append-only, complete (no write path bypasses it), attributable (a real user, not just the connection pool role), and queryable.

### 14.1 A generic trigger-based audit log

One table for all audited tables, with the old and new row as `jsonb`:

```sql
-- file: audit.sql
CREATE TABLE audit_log (
    audit_id    bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    table_name  text        NOT NULL,
    op          char(1)     NOT NULL CHECK (op IN ('I','U','D')),
    row_pk      jsonb       NOT NULL,
    old_row     jsonb,
    new_row     jsonb,
    changed_by  text        NOT NULL,
    db_user     text        NOT NULL DEFAULT current_user,
    txid        xid8        NOT NULL DEFAULT pg_current_xact_id(),
    changed_at  timestamptz NOT NULL DEFAULT clock_timestamp()
);

CREATE FUNCTION audit_trigger() RETURNS trigger LANGUAGE plpgsql AS $$
DECLARE
  pk_cols text[] := TG_ARGV;     -- primary key column names passed in CREATE TRIGGER
  src     jsonb  := to_jsonb(coalesce(NEW, OLD));
BEGIN
  INSERT INTO audit_log (table_name, op, row_pk, old_row, new_row, changed_by)
  VALUES (TG_TABLE_NAME, left(TG_OP, 1),
          (SELECT jsonb_object_agg(k, src -> k) FROM unnest(pk_cols) k),
          CASE WHEN TG_OP <> 'INSERT' THEN to_jsonb(OLD) END,
          CASE WHEN TG_OP <> 'DELETE' THEN to_jsonb(NEW) END,
          -- the application user, set per transaction by the app; fall back to the DB role
          coalesce(current_setting('app.username', true), current_user));
  RETURN NULL;
END $$;

CREATE TRIGGER products_audit AFTER INSERT OR UPDATE OR DELETE ON products
  FOR EACH ROW EXECUTE FUNCTION audit_trigger('product_id');
CREATE TRIGGER orders_audit AFTER INSERT OR UPDATE OR DELETE ON orders
  FOR EACH ROW EXECUTE FUNCTION audit_trigger('order_id');
```

The application identifies the human user with a transaction-scoped setting, so connection pooling does not mix users up:

```sql
BEGIN;
SET LOCAL app.username = 'laura.ferri@shop';
UPDATE products SET price = 79.00, stock = 55 WHERE sku = 'ACC-002';
UPDATE orders SET status = 'shipped', shipped_at = '2026-09-10 09:00+00' WHERE order_id = 15;

-- show only the columns that changed
SELECT a.table_name, a.op, a.row_pk, a.changed_by, d.key AS column,
       a.old_row -> d.key AS old_value, d.value AS new_value
FROM audit_log a, jsonb_each(a.new_row) d
WHERE a.old_row -> d.key IS DISTINCT FROM d.value
ORDER BY a.audit_id, d.key;
ROLLBACK;
```
```text
 table_name | op |      row_pk       |    changed_by    |   column   | old_value |          new_value          
------------+----+-------------------+------------------+------------+-----------+-----------------------------
 products   | U  | {"product_id": 5} | laura.ferri@shop | price      | 89.00     | 79.00
 products   | U  | {"product_id": 5} | laura.ferri@shop | stock      | 60        | 55
 orders     | U  | {"order_id": 15}  | laura.ferri@shop | shipped_at | null      | "2026-09-10T09:00:00+00:00"
 orders     | U  | {"order_id": 15}  | laura.ferri@shop | status     | "paid"    | "shipped"
(4 rows)
```

(The whole demonstration is rolled back, so the shop data is unchanged; in real use the audit rows commit with the change they describe, and vanish with it if it rolls back, which is a feature: you never audit a change that did not happen.)

### 14.2 Making it trustworthy

- **Append-only**: grant `INSERT` (via the trigger's `SECURITY DEFINER` owner) and `SELECT` only; `REVOKE UPDATE, DELETE, TRUNCATE ON audit_log FROM PUBLIC` and from the application role.
- **Bypass**: triggers do not fire on `TRUNCATE` unless you add a statement-level `TRUNCATE` trigger, and a superuser can disable triggers or set `session_replication_role = replica`. For tamper resistance, ship the log out of the database (logical decoding / CDC into an external store) or hash-chain the rows.
- **Volume**: partition `audit_log` by month and detach old partitions to cheap storage; the `jsonb` of the whole row is convenient but large, so for wide tables store only changed columns.
- **Statement-level audit** of who ran which SQL (including `SELECT`) is a different tool: the `pgaudit` extension, MySQL Enterprise Audit, MariaDB's server_audit plugin. See [Security, administration and operations](13-security-administration-and-operations.md).
- **Event sourcing** goes further: the append-only log of events *is* the source of truth and current state is derived from it. That is an architecture decision, not just an audit design.

In MySQL and MariaDB the same pattern works with `AFTER INSERT/UPDATE/DELETE` triggers that build `JSON_OBJECT(...)` from `OLD.col`/`NEW.col` column by column (there is no `to_jsonb(row)`), and the application user is passed in a session variable such as `@app_user`.

---

## 15. Soft delete designs

"Soft delete" keeps a row but marks it deleted, usually with a `deleted_at timestamptz` column. Reasons people give: undo, audit, keeping FK targets for history (old orders must still show the product they bought). Each reason has a different best answer, and soft delete has real costs.

### 15.1 The deleted_at column and its consequences

```sql
-- file: soft_delete.sql
CREATE TABLE customers_sd (
    customer_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email       text NOT NULL,
    name        text NOT NULL,
    deleted_at  timestamptz
);
-- uniqueness only among live rows: a partial unique index
CREATE UNIQUE INDEX customers_sd_email_live ON customers_sd (lower(email)) WHERE deleted_at IS NULL;
-- the view every normal query should use
CREATE VIEW customers_live AS SELECT customer_id, email, name FROM customers_sd WHERE deleted_at IS NULL;

INSERT INTO customers_sd (email, name) VALUES ('hugo@example.com', 'Hugo Silva');
UPDATE customers_sd SET deleted_at = '2026-11-01' WHERE email = 'hugo@example.com';
-- Hugo re-registers with the same email: allowed, the old row is soft-deleted
INSERT INTO customers_sd (email, name) VALUES ('hugo@example.com', 'Hugo Silva');
-- but not twice while live
INSERT INTO customers_sd (email, name) VALUES ('HUGO@example.com', 'Hugo again');

SELECT * FROM customers_sd ORDER BY customer_id;
SELECT * FROM customers_live;
```
```text
ERROR:  duplicate key value violates unique constraint "customers_sd_email_live"
DETAIL:  Key (lower(email))=(hugo@example.com) already exists.
 customer_id |      email       |    name    |       deleted_at       
-------------+------------------+------------+------------------------
           1 | hugo@example.com | Hugo Silva | 2026-11-01 00:00:00+00
           2 | hugo@example.com | Hugo Silva | (null)
(2 rows)

 customer_id |      email       |    name    
-------------+------------------+------------
           2 | hugo@example.com | Hugo Silva
(1 row)
```

With a plain `UNIQUE (email)` the re-registration would fail, which is the first trap of soft delete. MySQL and MariaDB have no partial indexes; use a generated column that is NULL for deleted rows (NULLs do not collide in a UNIQUE index):

```sql
-- file: soft_delete_mysql.sql
CREATE TABLE customers_sd (
    customer_id int AUTO_INCREMENT PRIMARY KEY,
    email       varchar(254) NOT NULL,
    deleted_at  datetime NULL,
    email_live  varchar(254) GENERATED ALWAYS AS (IF(deleted_at IS NULL, email, NULL)) STORED,
    UNIQUE KEY uq_email_live (email_live)
);
INSERT INTO customers_sd (email) VALUES ('hugo@example.com');
UPDATE customers_sd SET deleted_at = '2026-11-01' WHERE email = 'hugo@example.com';
INSERT INTO customers_sd (email) VALUES ('hugo@example.com');
INSERT INTO customers_sd (email) VALUES ('hugo@example.com');
SELECT customer_id, email, deleted_at, email_live FROM customers_sd;
```
```text
ERROR 1062 (23000) at line 12: Duplicate entry 'hugo@example.com' for key 'customers_sd.uq_email_live'
+-------------+------------------+---------------------+------------------+
| customer_id | email            | deleted_at          | email_live       |
+-------------+------------------+---------------------+------------------+
|           1 | hugo@example.com | 2026-11-01 00:00:00 | NULL             |
|           2 | hugo@example.com | NULL                | hugo@example.com |
+-------------+------------------+---------------------+------------------+
```

(The default `utf8mb4_0900_ai_ci` collation already makes the comparison case-insensitive in MySQL.)

The other costs:

| Problem | Why | Mitigation |
|---|---|---|
| Every query must filter `deleted_at IS NULL` | Forgetting it shows deleted data | Views; RLS policy; ORM default scope |
| FKs still accept references to deleted rows | The row exists | Composite FK including a `is_deleted` column fixed to false, or a trigger |
| `ON DELETE CASCADE` no longer fires | Nothing is deleted | Cascade the soft delete in a trigger or the application |
| Indexes and tables keep dead weight | Deleted rows stay | Partial indexes `WHERE deleted_at IS NULL`; periodic purge |
| "Right to be forgotten" (GDPR) | The data is still there | Real deletion or anonymization after a retention period |

### 15.2 Alternatives

- **Archive table**: delete for real, but move the row first. One statement in PostgreSQL thanks to data-modifying CTEs; the live table stays clean and constraints keep their normal meaning:

```sql
-- file: archive_on_delete.sql
CREATE TABLE customers_archive (LIKE customers_sd, archived_at timestamptz NOT NULL DEFAULT now());
WITH gone AS (DELETE FROM customers_sd WHERE deleted_at IS NOT NULL RETURNING *)
INSERT INTO customers_archive (customer_id, email, name, deleted_at)
SELECT customer_id, email, name, deleted_at FROM gone;
SELECT customer_id, email, deleted_at FROM customers_archive;
SELECT count(*) AS live_rows FROM customers_sd;
```
```text
 customer_id |      email       |       deleted_at       
-------------+------------------+------------------------
           1 | hugo@example.com | 2026-11-01 00:00:00+00
(1 row)

 live_rows 
-----------
         1
(1 row)
```

- **Status column**: when "deleted" is really a business state (a product is *discontinued*, an account is *closed*), model it as such. The shop's `products.discontinued` is the right design: discontinued products must stay referenced by old orders, but should not be sold.
- **Temporal history** (section 13): if you need to know what the row looked like before deletion, a history table answers it without polluting the live table.

Rule of thumb: model business states explicitly, archive or history for recoverability, and use real `DELETE` for everything else.

---

## 16. Multi-tenancy designs

A multi-tenant application serves many customers (tenants: companies, shops, workspaces) from one deployment. Three database layouts exist:

| | Shared tables + `tenant_id` | Schema per tenant | Database per tenant |
|---|---|---|---|
| Isolation | Logical (every query must filter) | Namespace | Physical (separate DB / server) |
| Risk of cross-tenant leak | Highest; mitigate with RLS and composite FKs | Medium (`search_path` mistakes) | Lowest |
| Tenants supported | Millions | Hundreds to low thousands (catalog bloat) | Tens to hundreds per server |
| Migrations | Once | Once per schema | Once per database |
| Per-tenant backup/restore, move to another server | Hard (extract rows) | Medium (`pg_dump -n`) | Easy |
| Cross-tenant analytics | Easy | `UNION ALL` across schemas | Separate pipeline |
| Noisy-neighbour control | Hard | Hard | Good |
| Per-tenant customization | Hard | Possible | Easy |

The common practice: shared tables for many small tenants, a dedicated database for the few large or regulated ones (a "hybrid" or "pool and silo" model).

### 16.1 Shared tables: put tenant_id in the keys

The most important rule: **`tenant_id` goes into every primary key and every foreign key**, so the database itself guarantees that an order can only reference a customer of the same tenant.

```sql
-- file: multitenant.sql
CREATE TABLE tenants (tenant_id integer PRIMARY KEY, name text NOT NULL UNIQUE);
CREATE TABLE mt_customers (
    tenant_id   integer NOT NULL REFERENCES tenants,
    customer_id integer GENERATED ALWAYS AS IDENTITY,
    email       text    NOT NULL,
    PRIMARY KEY (tenant_id, customer_id),
    UNIQUE (tenant_id, email)            -- the same email may exist in two tenants
);
CREATE TABLE mt_orders (
    tenant_id   integer NOT NULL,
    order_id    integer GENERATED ALWAYS AS IDENTITY,
    customer_id integer NOT NULL,
    total       numeric(12,2) NOT NULL,
    PRIMARY KEY (tenant_id, order_id),
    FOREIGN KEY (tenant_id, customer_id) REFERENCES mt_customers (tenant_id, customer_id)
);
INSERT INTO tenants VALUES (1, 'Acme Outdoor'), (2, 'Bistro Supplies');
INSERT INTO mt_customers (tenant_id, email) VALUES
  (1, 'ann@acme.test'), (1, 'bob@acme.test'), (2, 'ann@acme.test');
INSERT INTO mt_orders (tenant_id, customer_id, total) VALUES (1, 1, 120.00), (1, 2, 80.00), (2, 3, 45.00);
-- tenant 2 tries to create an order for tenant 1's customer 1: rejected by the composite FK
INSERT INTO mt_orders (tenant_id, customer_id, total) VALUES (2, 1, 999.00);
```
```text
ERROR:  insert or update on table "mt_orders" violates foreign key constraint "mt_orders_tenant_id_customer_id_fkey"
DETAIL:  Key (tenant_id, customer_id)=(2, 1) is not present in table "mt_customers".
```

With a single-column FK `customer_id REFERENCES mt_customers (customer_id)` that last insert would succeed, and tenant 2's report would show a stranger's customer. Leading with `tenant_id` also makes every index tenant-local, which is what queries need, and is the prerequisite for distributing tables by tenant (Citus and similar systems shard on it).

### 16.2 Row-level security as a safety net

PostgreSQL row-level security (RLS) adds the `WHERE tenant_id = ...` to every query automatically. The application sets the tenant per transaction; policies do not apply to superusers or (by default) to the table owner, so the demonstration switches to an ordinary role. Full coverage of RLS is in [Security, administration and operations](13-security-administration-and-operations.md).

```sql
-- file: rls.sql
CREATE ROLE g09_app NOLOGIN;
GRANT SELECT, INSERT ON mt_customers, mt_orders TO g09_app;
ALTER TABLE mt_orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON mt_orders
  USING (tenant_id = current_setting('app.tenant_id')::integer)
  WITH CHECK (tenant_id = current_setting('app.tenant_id')::integer);

BEGIN;
SET LOCAL ROLE g09_app;
SET LOCAL app.tenant_id = '1';
SELECT * FROM mt_orders;                          -- no WHERE clause, yet only tenant 1
INSERT INTO mt_orders (tenant_id, customer_id, total) VALUES (2, 3, 10.00);   -- WITH CHECK blocks it
ROLLBACK;
```
```text
 tenant_id | order_id | customer_id | total  
-----------+----------+-------------+--------
         1 |        1 |           1 | 120.00
         1 |        2 |           2 |  80.00
(2 rows)

ERROR:  new row violates row-level security policy for table "mt_orders"
```

RLS and composite FKs are complementary: RLS stops reading and writing the wrong tenant's rows; composite FKs stop relationships that cross tenants. Use both. MySQL, MariaDB and SQLite have no RLS; the usual substitutes are views filtered by a session variable plus disciplined data access code.

### 16.3 Schema per tenant and database per tenant

Schema per tenant keeps unqualified table names and switches `search_path`:

```sql
-- file: schema_per_tenant.sql
CREATE SCHEMA tenant_acme;
CREATE SCHEMA tenant_bistro;
CREATE TABLE tenant_acme.orders   (order_id integer PRIMARY KEY, total numeric(12,2));
CREATE TABLE tenant_bistro.orders (order_id integer PRIMARY KEY, total numeric(12,2));
INSERT INTO tenant_acme.orders VALUES (1, 120.00), (2, 80.00);
INSERT INTO tenant_bistro.orders VALUES (1, 45.00);

SET search_path = tenant_acme, public;
SELECT count(*) AS acme_orders FROM orders;
SET search_path = tenant_bistro, public;
SELECT count(*) AS bistro_orders FROM orders;
RESET search_path;

-- cross-tenant reporting needs one branch per schema
SELECT 'acme' AS tenant, sum(total) FROM tenant_acme.orders
UNION ALL SELECT 'bistro', sum(total) FROM tenant_bistro.orders;
```
```text
 acme_orders 
-------------
           2
(1 row)

 bistro_orders 
---------------
             1
(1 row)

 tenant |  sum   
--------+--------
 acme   | 200.00
 bistro |  45.00
(2 rows)
```

Pitfalls: a pooled connection that keeps the previous tenant's `search_path` leaks data (use `SET LOCAL` inside transactions, or schema-qualify); thousands of schemas times dozens of tables means hundreds of thousands of catalog entries, slowing `pg_dump`, autovacuum scheduling and the planner's catalog caches; every migration must loop over every schema and can fail half way. In MySQL and MariaDB, "schema" and "database" are the same thing, so schema-per-tenant there is database-per-tenant.

Database per tenant gives the strongest isolation, per-tenant backup/restore and the option to place big tenants on their own servers, at the cost of connection pools per database, N-way migrations, and no cross-tenant queries without an external pipeline.

---

## 17. Money, currencies and addresses

### 17.1 Money: exact decimals, never floating point

Binary floating point cannot represent most decimal fractions exactly, so sums drift:

```sql
SELECT 0.1::float8 + 0.2::float8 = 0.3::float8 AS float_equal,
       0.1::numeric + 0.2::numeric = 0.3       AS numeric_equal,
       (SELECT sum(0.1::float8) FROM generate_series(1, 10)) AS float_sum,
       (SELECT sum(0.1::numeric) FROM generate_series(1, 10)) AS numeric_sum;
```
```text
 float_equal | numeric_equal |     float_sum      | numeric_sum 
-------------+---------------+--------------------+-------------
 f           | t             | 0.9999999999999999 |         1.0
(1 row)
```

Use `numeric(p, s)` / `DECIMAL(p, s)` (exact in every engine here except SQLite, see below) or integer **minor units** (cents) in a `bigint`. The shop uses `numeric(10,2)`, which is correct for prices up to 99,999,999.99 in a currency with two decimals. Choose the scale with care: not every currency has 2 decimals (JPY has 0, BHD and KWD have 3), and unit prices, exchange rates and tax rates often need more precision than final amounts (`numeric(12,4)` for unit costs, `numeric(18,8)` for FX rates).

Avoid PostgreSQL's `money` type: its output and input depend on the `lc_monetary` setting, it has a single implicit currency, and dumps restored under another locale change meaning:

```sql
SELECT '1234.5'::money AS money_value, current_setting('lc_monetary') AS lc_monetary;
```
```text
 money_value | lc_monetary 
-------------+-------------
   $1,234.50 | en_US.utf8
(1 row)
```

SQLite has no exact decimal type: `DECIMAL(10,2)` gets NUMERIC affinity and values with fractions are stored as 8-byte floats:

```sql
SELECT 0.1 + 0.2 AS sum, 0.1 + 0.2 = 0.3 AS equal, typeof(0.1 + 0.2) AS type;
```
```text
╭─────────────────────┬───────┬──────╮
│         sum         │ equal │ type │
╞═════════════════════╪═══════╪══════╡
│ 0.30000000000000004 │     0 │ real │
╰─────────────────────┴───────┴──────╯
```

In SQLite store integer cents, or use the `decimal` extension functions shipped with the CLI (`decimal_add('0.1','0.2')`) for exact text arithmetic.

### 17.2 Multiple currencies

An amount without its currency is half a fact. Store them as a pair and never aggregate across currencies:

```sql
-- file: currencies.sql
CREATE TABLE iso_currencies (
    code      char(3)  PRIMARY KEY CHECK (code ~ '^[A-Z]{3}$'),
    name      text     NOT NULL,
    exponent  smallint NOT NULL CHECK (exponent BETWEEN 0 AND 4)   -- minor unit digits
);
INSERT INTO iso_currencies VALUES
  ('EUR','Euro',2), ('GBP','Pound sterling',2), ('USD','US dollar',2),
  ('JPY','Yen',0), ('BHD','Bahraini dinar',3), ('CZK','Czech koruna',2), ('SEK','Swedish krona',2);

CREATE TABLE fx_rates (
    currency  char(3) NOT NULL REFERENCES iso_currencies,
    rate_date date    NOT NULL,
    per_eur   numeric(18,8) NOT NULL CHECK (per_eur > 0),   -- units of currency per 1 EUR
    PRIMARY KEY (currency, rate_date)
);
INSERT INTO fx_rates VALUES
  ('EUR','2026-03-01',1), ('GBP','2026-03-01',0.85120000), ('USD','2026-03-01',1.08350000),
  ('CZK','2026-03-01',25.21000000), ('JPY','2026-03-01',162.40000000);

CREATE TABLE payments (
    payment_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    amount     numeric(14,3) NOT NULL,
    currency   char(3)       NOT NULL REFERENCES iso_currencies,
    paid_on    date          NOT NULL
);
INSERT INTO payments (amount, currency, paid_on) VALUES
  (1299.00,'EUR','2026-03-01'), (89.00,'GBP','2026-03-01'), (249.00,'USD','2026-03-01'),
  (5990,'CZK','2026-03-01'), (19800,'JPY','2026-03-01');

-- the honest report: one total per currency
SELECT currency, sum(amount) AS total FROM payments GROUP BY currency ORDER BY currency;

-- converted with the rate of the payment day, rounded to the target's exponent
SELECT p.currency, p.amount, r.per_eur,
       round(p.amount / r.per_eur, c.exponent) AS amount_eur
FROM payments p
JOIN fx_rates r ON r.currency = p.currency AND r.rate_date = p.paid_on
JOIN iso_currencies c ON c.code = 'EUR'
ORDER BY p.payment_id;
```
```text
 currency |   total   
----------+-----------
 CZK      |  5990.000
 EUR      |  1299.000
 GBP      |    89.000
 JPY      | 19800.000
 USD      |   249.000
(5 rows)

 currency |  amount   |   per_eur    | amount_eur 
----------+-----------+--------------+------------
 EUR      |  1299.000 |   1.00000000 |    1299.00
 GBP      |    89.000 |   0.85120000 |     104.56
 USD      |   249.000 |   1.08350000 |     229.81
 CZK      |  5990.000 |  25.21000000 |     237.60
 JPY      | 19800.000 | 162.40000000 |     121.92
(5 rows)
```

Store the converted amount and the rate used **on the transaction** when it matters legally (invoices, accounting entries): rates get corrected and re-published, and a report must reproduce what was charged.

### 17.3 Rounding and allocation

`round(numeric)` in PostgreSQL rounds half away from zero; banks and some tax rules require half-even ("banker's rounding"), which you must implement explicitly. Splitting an amount into parts must make the parts add up to the whole; distribute the remainder cent by cent:

```sql
-- split 100.00 into 3 instalments without losing a cent
SELECT n AS instalment,
       trunc(100.00 / 3, 2) + CASE WHEN n <= (100.00 - 3 * trunc(100.00 / 3, 2)) * 100 THEN 0.01 ELSE 0 END AS amount
FROM generate_series(1, 3) n;
SELECT round(2.5) AS half_away, round(-2.5) AS neg_half_away, round(2.5::float8) AS float_rounding;
```
```text
 instalment | amount 
------------+--------
          1 |  33.34
          2 |  33.33
          3 |  33.33
(3 rows)

 half_away | neg_half_away | float_rounding 
-----------+---------------+----------------
         3 |            -3 |              2
(1 row)
```

Note the last column: `round()` on `float8` uses the platform's rounding (half-even here), unlike `round()` on `numeric`. One more reason to keep money in `numeric`.

### 17.4 Addresses

Address formats differ by country (house number before or after the street, no postcodes in some countries, letters in UK and Canadian postcodes, states vs prefectures vs nothing). Over-structuring addresses breaks real users. A pragmatic international design:

```sql
-- file: addresses.sql
CREATE TABLE customer_addresses (
    address_id   integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id  integer NOT NULL REFERENCES customers ON DELETE CASCADE,
    kind         text    NOT NULL CHECK (kind IN ('billing', 'shipping')),
    recipient    text    NOT NULL,
    line1        text    NOT NULL,
    line2        text,
    city         text    NOT NULL,
    region       text,               -- state / province / county, where used
    postal_code  text,               -- text: leading zeros and letters are common
    country_code char(2) NOT NULL REFERENCES countries,
    is_default   boolean NOT NULL DEFAULT false
);
-- at most one default address of each kind per customer
CREATE UNIQUE INDEX one_default_address ON customer_addresses (customer_id, kind) WHERE is_default;

INSERT INTO customer_addresses (customer_id, kind, recipient, line1, city, postal_code, country_code, is_default) VALUES
  (1, 'shipping', 'Alice Martin', '12 rue de Rivoli', 'Paris', '75001', 'FR', true),
  (4, 'shipping', 'David Smith', '10 Downing Street', 'London', 'SW1A 2AA', 'GB', true),
  (7, 'shipping', 'Grace Lee', '400 Broad St', 'Seattle', '98109', 'US', true);
INSERT INTO customer_addresses (customer_id, kind, recipient, line1, city, postal_code, country_code, is_default)
VALUES (1, 'shipping', 'Alice Martin', '3 Place Bellecour', 'Lyon', '69002', 'FR', true);

-- why postal codes are text
SELECT '01234'::integer AS as_integer, '01234'::text AS as_text;
```
```text
ERROR:  duplicate key value violates unique constraint "one_default_address"
DETAIL:  Key (customer_id, kind)=(1, shipping) already exists.
 as_integer | as_text 
------------+---------
       1234 | 01234
(1 row)
```

Then **copy the address onto the order** when it is placed (`ship_to_name`, `ship_to_line1`, ..., or a `jsonb` snapshot). This is not denormalization: the order was shipped to that address, and that fact must not change when the customer later edits their address book. The shop has no addresses on orders at all; see section 22.

Other address rules of thumb: validate with an external service rather than CHECK constraints; keep the country as an ISO 3166-1 alpha-2 FK; store geocodes in separate columns (or PostGIS) if you need them; and treat addresses as personal data for retention purposes.

---

## 18. Status columns and state machines

`orders.status` is a state machine: an order moves `pending -> paid -> shipped -> delivered`, and can be `cancelled` from `pending` or `paid`. The shop's CHECK constraint enforces the set of states but not the **transitions**: nothing stops `delivered -> pending`.

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> paid
    pending --> cancelled
    paid --> shipped
    paid --> cancelled
    shipped --> delivered
    delivered --> refunded
    delivered --> [*]
    cancelled --> [*]
    refunded --> [*]
```

### 18.1 A transition table and a trigger

Reusing the `order_statuses` lookup table from section 8.4 (which now also has `refunded`):

```sql
-- file: state_machine.sql
CREATE TABLE order_status_transitions (
    from_status text NOT NULL REFERENCES order_statuses,
    to_status   text NOT NULL REFERENCES order_statuses,
    PRIMARY KEY (from_status, to_status)
);
INSERT INTO order_status_transitions VALUES
  ('pending','paid'), ('pending','cancelled'), ('paid','shipped'), ('paid','cancelled'),
  ('shipped','delivered'), ('delivered','refunded');

CREATE TABLE order_status_history (
    order_id    integer     NOT NULL REFERENCES orders ON DELETE CASCADE,
    from_status text,
    to_status   text        NOT NULL,
    changed_at  timestamptz NOT NULL DEFAULT clock_timestamp()
);

CREATE FUNCTION enforce_order_transition() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  IF NEW.status IS DISTINCT FROM OLD.status THEN
    IF NOT EXISTS (SELECT 1 FROM order_status_transitions
                   WHERE from_status = OLD.status AND to_status = NEW.status) THEN
      RAISE EXCEPTION 'illegal status transition % -> % for order %', OLD.status, NEW.status, OLD.order_id
        USING ERRCODE = 'check_violation';
    END IF;
    INSERT INTO order_status_history (order_id, from_status, to_status)
    VALUES (OLD.order_id, OLD.status, NEW.status);
  END IF;
  RETURN NEW;
END $$;
CREATE TRIGGER orders_status_transition BEFORE UPDATE OF status ON orders
  FOR EACH ROW EXECUTE FUNCTION enforce_order_transition();
```

```sql
BEGIN;
UPDATE orders SET status = 'paid' WHERE order_id = 13;                   -- pending -> paid: legal
UPDATE orders SET status = 'pending' WHERE order_id = 1;                 -- delivered -> pending: illegal
ROLLBACK;
BEGIN;
UPDATE orders SET status = 'paid' WHERE order_id = 13;
UPDATE orders SET status = 'shipped', shipped_at = '2026-08-05 09:00+00' WHERE order_id = 13;
SELECT order_id, from_status, to_status FROM order_status_history ORDER BY changed_at;
ROLLBACK;
```
```text
ERROR:  illegal status transition delivered -> pending for order 1
CONTEXT:  PL/pgSQL function enforce_order_transition() line 6 at RAISE
 order_id | from_status | to_status 
----------+-------------+-----------
       13 | pending     | paid
       13 | paid        | shipped
(2 rows)
```

The transitions are data, so adding a state or a path is an `INSERT`, and the application can ask "which actions are possible for this order?" with `SELECT to_status FROM order_status_transitions WHERE from_status = $1`.

### 18.2 Tie timestamps to states with CHECK

Per-state timestamps (`paid_at`, `shipped_at`, `cancelled_at`) should agree with the status. The shop has `CHECK (shipped_at IS NULL OR shipped_at >= ordered_at)` but nothing ties `shipped_at` to the status. First check the data, then add the constraint:

```sql
SELECT status, count(*) FILTER (WHERE shipped_at IS NULL) AS without_ship_date,
               count(*) FILTER (WHERE shipped_at IS NOT NULL) AS with_ship_date
FROM orders GROUP BY status ORDER BY status;

BEGIN;
ALTER TABLE orders ADD CONSTRAINT orders_shipped_at_matches_status
  CHECK ((status IN ('shipped', 'delivered')) = (shipped_at IS NOT NULL));
UPDATE orders SET status = 'shipped' WHERE order_id = 15;       -- shipped without a date
ROLLBACK;
```
```text
  status   | without_ship_date | with_ship_date 
-----------+-------------------+----------------
 cancelled |                 2 |              0
 delivered |                 0 |             10
 paid      |                 2 |              0
 pending   |                 2 |              0
 shipped   |                 0 |              2
(5 rows)

ERROR:  new row for relation "orders" violates check constraint "orders_shipped_at_matches_status"
DETAIL:  Failing row contains (15, 2, shipped, 2026-09-09 08:20:00+00, null).
```

(If `refunded` follows `delivered`, include it in the list.) The equality of two booleans is a compact way to write "if and only if".

### 18.3 Status derived from events

An alternative that removes the "current status" update entirely: store an append-only `order_events (order_id, event, occurred_at)` and derive the status from the latest event (with a view, or a cached column maintained as in section 7). It doubles as the history and the audit trail for that entity, at the cost of more complex reads. Choose it when the history of transitions matters as much as the current state (payments, shipments, support tickets).

---

## 19. OLTP normalization vs star schemas

The shop is an **OLTP** schema: normalized, many narrow tables, optimized for many small concurrent transactions that each touch a few rows. Analytics wants the opposite: few joins, wide denormalized descriptive tables, scans over millions of rows. The **dimensional model** (Kimball) serves it with a **star schema**:

- A **fact table** at a declared **grain** ("one row per order line"), holding foreign keys to dimensions and numeric **measures** (quantity, revenue). Facts are large, narrow and append-mostly.
- **Dimension tables** holding descriptive attributes used to filter and group (date, product, customer), deliberately denormalized: the product dimension carries category, parent category and top category as plain columns.

```mermaid
erDiagram
    FACT_SALES }o--|| DIM_DATE : "date_key"
    FACT_SALES }o--|| DIM_PRODUCT : "product_key"
    FACT_SALES }o--|| DIM_CUSTOMER : "customer_key"
    FACT_SALES {
        integer date_key FK
        integer product_key FK
        integer customer_key FK
        integer order_id "degenerate dimension"
        integer quantity "additive"
        numeric revenue "additive"
    }
    DIM_DATE {
        integer date_key PK "yyyymmdd"
        date full_date
        integer year
        integer quarter
        integer month
        text month_name
        boolean is_weekend
    }
    DIM_PRODUCT {
        integer product_key PK
        text sku
        text name
        text brand
        text category
        text parent_category
        text top_category
    }
    DIM_CUSTOMER {
        integer customer_key PK
        text name
        text city
        text country
    }
```

### 19.1 Building a star from the shop

```sql
-- file: star_schema.sql
CREATE SCHEMA dw;
CREATE TABLE dw.dim_date AS
SELECT to_char(d, 'YYYYMMDD')::integer AS date_key, d::date AS full_date,
       extract(year FROM d)::int AS year, extract(quarter FROM d)::int AS quarter,
       extract(month FROM d)::int AS month, to_char(d, 'Mon') AS month_name,
       extract(isodow FROM d) IN (6, 7) AS is_weekend
FROM generate_series(date '2026-01-01', date '2026-12-31', interval '1 day') d;
ALTER TABLE dw.dim_date ADD PRIMARY KEY (date_key);

-- the category hierarchy is flattened into columns: no recursion at query time
CREATE TABLE dw.dim_product AS
WITH RECURSIVE anc AS (
  SELECT category_id AS leaf, category_id, name, parent_id, 0 AS up FROM categories
  UNION ALL
  SELECT anc.leaf, c.category_id, c.name, c.parent_id, anc.up + 1
  FROM anc JOIN categories c ON c.category_id = anc.parent_id
)
SELECT p.product_id AS product_key, p.sku, p.name, coalesce(p.attributes->>'brand', 'n/a') AS brand,
       (SELECT name FROM anc WHERE leaf = p.category_id AND up = 0) AS category,
       coalesce((SELECT name FROM anc WHERE leaf = p.category_id AND up = 1), '-') AS parent_category,
       (SELECT name FROM anc WHERE leaf = p.category_id AND parent_id IS NULL) AS top_category
FROM products p;
ALTER TABLE dw.dim_product ADD PRIMARY KEY (product_key);

CREATE TABLE dw.dim_customer AS
SELECT customer_id AS customer_key, name, coalesce(city, 'unknown') AS city, country FROM customers;
ALTER TABLE dw.dim_customer ADD PRIMARY KEY (customer_key);

-- grain: one row per order line of a non-cancelled order
CREATE TABLE dw.fact_sales AS
SELECT to_char(o.ordered_at, 'YYYYMMDD')::integer AS date_key,
       oi.product_id AS product_key, o.customer_id AS customer_key,
       o.order_id, oi.quantity, oi.quantity * oi.unit_price AS revenue
FROM orders o JOIN order_items oi USING (order_id)
WHERE o.status <> 'cancelled';
ALTER TABLE dw.fact_sales
  ADD FOREIGN KEY (date_key)     REFERENCES dw.dim_date,
  ADD FOREIGN KEY (product_key)  REFERENCES dw.dim_product,
  ADD FOREIGN KEY (customer_key) REFERENCES dw.dim_customer;

SELECT category, parent_category, top_category, count(*) AS products
FROM dw.dim_product GROUP BY 1, 2, 3 ORDER BY 3, 2, 1;
```
```text
  category   | parent_category | top_category | products 
-------------+-----------------+--------------+----------
 Books       | -               | Books        |        3
 Accessories | Computers       | Electronics  |        3
 Laptops     | Computers       | Electronics  |        3
 Audio       | Electronics     | Electronics  |        2
 Home        | -               | Home         |        1
 Kitchen     | Home            | Home         |        3
(6 rows)
```

Every analytical question is now the same shape: filter and group by dimension columns, sum the measures.

```sql
SELECT d.quarter, p.top_category, sum(f.quantity) AS units, sum(f.revenue) AS revenue
FROM dw.fact_sales f
JOIN dw.dim_date d USING (date_key)
JOIN dw.dim_product p USING (product_key)
GROUP BY ROLLUP (d.quarter, p.top_category)
ORDER BY d.quarter NULLS LAST, p.top_category NULLS LAST;
```
```text
 quarter | top_category | units | revenue 
---------+--------------+-------+---------
       1 | Books        |     6 |  178.47
       1 | Electronics  |     6 | 1757.90
       1 | Home         |     3 |  517.00
       1 | (null)       |    15 | 2453.37
       2 | Books        |     1 |   39.99
       2 | Electronics  |     7 | 3914.80
       2 | Home         |     3 |  115.00
       2 | (null)       |    11 | 4069.79
       3 | Books        |     3 |  149.97
       3 | Electronics  |     2 |  694.50
       3 | Home         |     2 |  444.00
       3 | (null)       |     7 | 1288.47
       4 | Electronics  |     5 | 1795.00
       4 | (null)       |     5 | 1795.00
  (null) | (null)       |    38 | 9606.63
(15 rows)
```

The same question on the OLTP schema needs the recursive walk up the category tree inside the query (or a closure table, section 9.4) plus date arithmetic. That is the trade: the star schema stores redundant data (category names on every product row, a row per calendar day) to make queries simple, fast and hard to get wrong, and it is refreshed in batch by ETL/ELT rather than updated transactionally.

| | Normalized OLTP | Star schema (OLAP) |
|---|---|---|
| Goal | Correct, concurrent small writes | Fast, simple large reads |
| Redundancy | Minimized (3NF/BCNF) | Deliberate in dimensions |
| Typical query | Fetch/update a few rows by key | Scan, filter by dimensions, aggregate facts |
| Joins per query | Many, small | One fact to a few dimensions |
| History | Usually current state only | SCD type 2 dimensions (section 13.6) |
| Keys | Business or surrogate keys | Surrogate dimension keys; business keys as attributes |
| Loading | Application transactions | Batch / streaming ETL |
| Storage engine | Row store | Often columnar (warehouse engines, PostgreSQL columnar extensions) |

A **snowflake schema** normalizes dimensions again (a `dim_category` referenced by `dim_product`). It saves little space and adds joins; prefer a star unless a dimension is huge and shared. Measures are **additive** (revenue, quantity: sum over any dimension), **semi-additive** (stock level: sums over products, not over time) or **non-additive** (unit price, ratios: never sum them; store the components and divide after aggregating).

---

## 20. Naming conventions

Consistency matters more than the particular choice. The shop follows a common, sensible convention:

| Element | Convention (as used by the shop) | Notes |
|---|---|---|
| Tables | lower `snake_case`, plural (`customers`, `order_items`) | Singular is equally valid; pick one. Plural sidesteps reserved words like `order` and `user`. |
| Primary key | `<singular>_id` (`customer_id`) | Enables `JOIN ... USING (customer_id)` and self-documenting FKs; avoid bare `id` |
| Foreign key column | same name as the referenced key (`orders.customer_id`) | Role names when there are two (`manager_id`, `billing_address_id`, `shipping_address_id`) |
| Timestamps | `*_at` (`created_at`, `ordered_at`) | `timestamptz` |
| Dates | `*_on` (`hired_on`) | `date` |
| Booleans | adjective or `is_`/`has_` (`discontinued`, `is_default`) | Avoid negatives (`not_active`) |
| Junction tables | both entity names (`product_suppliers`, `order_items`) | Or the relationship's real name (`enrollments`) |
| Constraints and indexes | explicit names: `pk_`, `fk_`, `uq_`, `ck_`, `ix_` prefixes, or the engine defaults | Names appear in error messages the application may parse |

### 20.1 Quoted identifiers and case

PostgreSQL folds unquoted identifiers to **lower case**; the standard says upper case; quoted identifiers keep their case exactly. Mixing them is the classic trap (ORMs that quote everything make it worse):

```sql
CREATE TABLE "OrderNotes" ("noteId" integer PRIMARY KEY, "Body" text);
SELECT noteId FROM OrderNotes;
SELECT "noteId", "Body" FROM "OrderNotes";
```
```text
ERROR:  relation "ordernotes" does not exist
LINE 1: SELECT noteId FROM OrderNotes;
                           ^
 noteId | Body 
--------+------
(0 rows)
```

In MySQL and MariaDB, table names map to files, so their case sensitivity depends on the operating system and `lower_case_table_names` (case-sensitive on Linux by default, insensitive on Windows and macOS), while column names are always case-insensitive. Lower-case snake_case names work identically everywhere and never need quoting.

### 20.2 Reserved words and length limits

```sql
CREATE TABLE order (order_id integer);
CREATE TABLE user_preferences_for_notifications_by_channel_and_by_language_ok (id integer);
```
```text
ERROR:  syntax error at or near "order"
LINE 1: CREATE TABLE order (order_id integer);
                     ^
NOTICE:  identifier "user_preferences_for_notifications_by_channel_and_by_language_ok" will be truncated to "user_preferences_for_notifications_by_channel_and_by_language_o"
CREATE TABLE
```

`order`, `user`, `group`, `select`, `table`, `check`, `references`, `desc` and `limit` are reserved somewhere; avoid them as names even where an engine tolerates them. PostgreSQL truncates identifiers to 63 bytes (with only a NOTICE), MySQL and MariaDB reject names over 64 characters, Oracle allows 128 bytes since 12.2. Generated constraint names are built from table and column names and get truncated too, so name long constraints explicitly.

```sql
CREATE TABLE order (order_id int);
```
```text
ERROR 1064 (42000) at line 1: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'order (order_id int)' at line 1
```

---

## 21. Schema migrations and evolution

A schema is never finished. Treat its changes like code: versioned, reviewed, tested, applied automatically and in order. Migration tools keep a table of applied versions and run the missing scripts: **Flyway** and **Liquibase** (JVM, SQL or XML/YAML changesets), **sqitch** (plain SQL with deploy/revert/verify scripts and dependencies), **Alembic** (Python/SQLAlchemy). Whatever the tool, the principles are the same:

- One migration per change, immutable once applied anywhere; fix mistakes with a new migration.
- Migrations run in CI against a production-like copy, including the data, because a migration that is instant on an empty table can lock a 500 GB table for an hour.
- Separate **schema** changes from large **data** backfills; backfill in batches.
- Make every step **compatible with the application version that is running** during the deploy (the old and new code run side by side for minutes or hours).

### 21.1 Transactional DDL

PostgreSQL and SQLite run DDL inside transactions, so a failed migration rolls back cleanly. MySQL and MariaDB commit implicitly before and after most DDL statements:

```sql
BEGIN;
CREATE TABLE migration_test (id integer);
ROLLBACK;
SELECT to_regclass('migration_test') AS still_exists;
```
```text
 still_exists 
--------------
 (null)
(1 row)
```

```sql
BEGIN;
CREATE TABLE migration_test (id int);
ROLLBACK;
SELECT COUNT(*) AS still_exists FROM information_schema.tables
WHERE table_schema = 'g09' AND table_name = 'migration_test';
```
```text
+--------------+
| still_exists |
+--------------+
|            1 |
+--------------+
```

In MySQL a multi-step migration that fails half way leaves the schema half migrated; write each step so it can be re-run (`IF NOT EXISTS`, checks against `information_schema`), and keep them small.

### 21.2 Expand and contract

Renaming a column, splitting a table or changing a type cannot be done in one step without breaking the running application. The **expand/contract** (parallel change) pattern does it in phases, each deployable on its own:

1. **Expand**: add the new structure next to the old (new column, nullable, no default rewrite).
2. **Dual write**: make writes populate both (application change, or a trigger as a bridge).
3. **Backfill**: copy existing data into the new structure in batches.
4. **Switch reads** to the new structure; verify.
5. **Stop writing** the old structure.
6. **Contract**: drop the old column/table.

Example: replace `customers.name` with `full_name` (rolled back at the end):

```sql
-- file: expand_contract.sql
BEGIN;
-- 1. expand: nullable column with no default is a metadata-only change
ALTER TABLE customers ADD COLUMN full_name text;
-- 2. bridge: keep both columns in sync while old and new code coexist
CREATE FUNCTION customers_sync_name() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  IF TG_OP = 'INSERT' THEN
    NEW.full_name := coalesce(NEW.full_name, NEW.name);
    NEW.name      := coalesce(NEW.name, NEW.full_name);
  ELSIF NEW.full_name IS DISTINCT FROM OLD.full_name THEN
    NEW.name := NEW.full_name;          -- written by new code
  ELSIF NEW.name IS DISTINCT FROM OLD.name THEN
    NEW.full_name := NEW.name;          -- written by old code
  END IF;
  RETURN NEW;
END $$;
CREATE TRIGGER customers_sync_name BEFORE INSERT OR UPDATE ON customers
  FOR EACH ROW EXECUTE FUNCTION customers_sync_name();
-- 3. backfill in batches (one batch shown; loop until 0 rows)
UPDATE customers SET full_name = name
WHERE customer_id IN (SELECT customer_id FROM customers WHERE full_name IS NULL LIMIT 1000);
-- 4. new code writes full_name; old code still reads name
UPDATE customers SET full_name = 'Alice Martin-Durand' WHERE customer_id = 1;
SELECT customer_id, name, full_name FROM customers WHERE customer_id <= 2 ORDER BY customer_id;
-- 5./6. contract, once no code uses "name": enforce NOT NULL without a long scan, then drop
ALTER TABLE customers ADD CONSTRAINT customers_full_name_nn NOT NULL full_name NOT VALID;
ALTER TABLE customers VALIDATE CONSTRAINT customers_full_name_nn;
DROP TRIGGER customers_sync_name ON customers;
ALTER TABLE customers DROP COLUMN name;
SELECT customer_id, full_name FROM customers WHERE customer_id <= 2 ORDER BY customer_id;
ROLLBACK;
```
```text
 customer_id |        name         |      full_name      
-------------+---------------------+---------------------
           1 | Alice Martin-Durand | Alice Martin-Durand
           2 | Bruno Rossi         | Bruno Rossi
(2 rows)

 customer_id |      full_name      
-------------+---------------------
           1 | Alice Martin-Durand
           2 | Bruno Rossi
(2 rows)
```

In a real deployment each numbered step is a separate migration, with application deploys in between.

### 21.3 Lock-aware DDL

Most `ALTER TABLE` forms take an `ACCESS EXCLUSIVE` lock. Even an instant change must wait for running queries on the table, and while it waits, **every new query queues behind it**. Always set a `lock_timeout` in migrations and retry:

```sql
SET lock_timeout = '2s';
SET statement_timeout = '15min';
```

| Change (PostgreSQL 19) | Cost | Safer way |
|---|---|---|
| `ADD COLUMN` nullable or with a constant default | Instant (metadata only) | Fine as is |
| `ADD COLUMN ... DEFAULT clock_timestamp()` (volatile) | Rewrites the table | Add without default, backfill, then set default |
| `ADD CONSTRAINT ... CHECK / FOREIGN KEY` | Full scan under lock | `NOT VALID`, then `VALIDATE CONSTRAINT` (weaker lock) |
| `SET NOT NULL` | Full scan under lock | `ADD CONSTRAINT ... NOT NULL ... NOT VALID` + `VALIDATE` (PostgreSQL 18+), or a validated CHECK first |
| `CREATE INDEX` | Blocks writes for the duration | `CREATE INDEX CONCURRENTLY` (not in a transaction) |
| `ALTER COLUMN TYPE` (most) | Rewrites table and indexes | New column + expand/contract |
| `RENAME COLUMN` / `RENAME TABLE` | Instant, but breaks running code | Expand/contract, or a view with the old name during transition |
| `DROP COLUMN` | Instant (column hidden, space reclaimed later) | Make sure no code reads it first |

The index side is covered in [Indexes, query planning and performance](10-indexes-query-planning-and-performance.md).

MySQL 8.0+ and MariaDB 10.3+ can add columns instantly; ask for the algorithm explicitly so that the statement fails instead of silently copying the table:

```sql
ALTER TABLE customers ADD COLUMN loyalty_tier varchar(10) NULL, ALGORITHM=INSTANT;
ALTER TABLE customers MODIFY COLUMN email varchar(320) NOT NULL, ALGORITHM=INSTANT;
ALTER TABLE customers DROP COLUMN loyalty_tier, ALGORITHM=INSTANT;
```
```text
ERROR 1845 (0A000) at line 2: ALGORITHM=INSTANT is not supported for this operation. Try ALGORITHM=COPY/INPLACE.
```

The second statement is refused rather than silently rebuilding the table: widening a `VARCHAR` is at best `INPLACE`. The other two ran instantly.

SQLite's `ALTER TABLE` historically supported only `RENAME TABLE`, `RENAME COLUMN` (3.25+), `ADD COLUMN` and `DROP COLUMN` (3.35+, with restrictions), and anything else needed the documented 12-step rebuild: create the new table, copy the data, drop the old one, rename, all in a transaction with foreign keys temporarily off. The 3.55.0 build used here also accepts `ALTER COLUMN ... SET NOT NULL` / `DROP NOT NULL` and `ADD CONSTRAINT ... CHECK`, validating existing rows (inside a transaction that is rolled back):

```sql
BEGIN;
ALTER TABLE customers ALTER COLUMN city SET NOT NULL;
UPDATE customers SET city = 'Lisbon' WHERE city IS NULL;
ALTER TABLE customers ALTER COLUMN city SET NOT NULL;
INSERT INTO customers (name, email, country) VALUES ('Kim Park', 'kim@example.com', 'KR');
ROLLBACK;
```
```text
Error near line 2: constraint failed
╭──────────────────────────────────────╮
│ sqlite_fail('constraint failed', 19) │
╘══════════════════════════════════════╛
Error near line 5: NOT NULL constraint failed: customers.city
```

(The box with `sqlite_fail(...)` is how the 3.55 CLI displays the failed internal validation query; the first `ALTER` was rejected because Hugo has no city.) If you must support older SQLite versions, keep to the 12-step procedure.

---

## 22. Critique of the shop schema

The sample schema ([00-sample-database.md](00-sample-database.md)) is deliberately small, and it is a good small schema. It is worth reviewing exactly as you would review a real one: what it gets right, what it cannot express, and what would break first in production.

### 22.1 What it gets right

- **Surrogate keys plus natural UNIQUE keys**: `customer_id` + `email UNIQUE`, `product_id` + `sku UNIQUE` (section 4.1).
- **Identity columns** in the standard `GENERATED ALWAYS AS IDENTITY` form for the main entities.
- **Exact money**: `numeric(10,2)` with `CHECK (price >= 0)`, never floating point.
- **Price at the time of sale** stored on `order_items.unit_price`, which is why orders 7's prices differ from the current catalogue (sections 5.2 and 13.1).
- **Weak entity done right**: `order_items` cascades from `orders` (`ON DELETE CASCADE`), but deleting a product or customer that has orders is refused (default `NO ACTION`), which is what you want for business records.
- **Constraints on business rules**: `quantity > 0`, `stock >= 0`, the status list, `shipped_at >= ordered_at`.
- **FK indexes** on the hot join columns (`orders.customer_id`, `order_items.product_id`, `products.category_id`).
- **`timestamptz`** for instants, `date` for calendar dates, consistent `*_at` / `*_on` naming, plural snake_case tables.
- **Deliberate semi-structured data**: `attributes jsonb` for the long tail of product properties, with `NOT NULL DEFAULT '{}'`.
- **Business state, not soft delete**: `discontinued` keeps products referenced by old orders.

### 22.2 What it cannot express, demonstrated

Each check below runs against the unchanged shop data, and changes are rolled back.

**Foreign keys without an index.** Two self-referencing FKs have no index, so finding the children of a category or the reports of a manager scans the table, and deleting a row has to scan for references:

```sql
SELECT c.conrelid::regclass AS table_name, a.attname AS fk_column, c.conname
FROM pg_constraint c
JOIN pg_attribute a ON a.attrelid = c.conrelid AND a.attnum = c.conkey[1]
WHERE c.contype = 'f' AND c.connamespace = 'public'::regnamespace
  AND c.conrelid::regclass::text IN ('customers','orders','order_items','products','categories','employees')
  AND NOT EXISTS (SELECT 1 FROM pg_index i
                  WHERE i.indrelid = c.conrelid AND i.indkey[0] = c.conkey[1])
ORDER BY 1, 2;
```
```text
 table_name | fk_column  |          conname          
------------+------------+---------------------------
 categories | parent_id  | categories_parent_id_fkey
 employees  | manager_id | employees_manager_id_fkey
(2 rows)
```

(Harmless at 8 and 12 rows; this query is worth running on every real database. It checks only the leading column, which is what matters for single-column FKs.)

**Emails are unique only case-sensitively**, so the same person can register twice; and country codes are not validated against anything:

```sql
BEGIN;
INSERT INTO customers (name, email, country) VALUES ('Alice again', 'Alice@Example.com', 'fr');
SELECT customer_id, name, email, country FROM customers WHERE lower(email) = 'alice@example.com';
ROLLBACK;
```
```text
 customer_id |     name     |       email       | country 
-------------+--------------+-------------------+---------
           1 | Alice Martin | alice@example.com | FR
          11 | Alice again  | Alice@Example.com | fr
(2 rows)
```

**Category names are globally unique**, so the tree cannot have "Accessories" under both Computers and Audio; and nothing prevents a category from being its own parent:

```sql
BEGIN;
INSERT INTO categories VALUES (9, 'Accessories', 5);
ROLLBACK;
BEGIN;
UPDATE categories SET parent_id = 8 WHERE category_id = 8;
SELECT * FROM categories WHERE category_id = 8;
ROLLBACK;
```
```text
ERROR:  duplicate key value violates unique constraint "categories_name_key"
DETAIL:  Key (name)=(Accessories) already exists.
 category_id | name  | parent_id 
-------------+-------+-----------
           8 | Books |         8
(1 row)
```

**Departments are free text**, so typos create new departments and a department has nowhere to keep its own facts:

```sql
BEGIN;
INSERT INTO employees VALUES (13, 'Test Person', 'engineering', 2, 50000, '2026-12-01');
SELECT department, count(*) FROM employees GROUP BY department ORDER BY department;
ROLLBACK;
```
```text
 department  | count 
-------------+-------
 Engineering |     5
 Management  |     1
 Sales       |     3
 Support     |     3
 engineering |     1
(5 rows)
```

**`brand` lives in JSON although almost every product has one**, so it cannot be an FK, is not typed, and a misspelt key (`"Brand"`) is invisible:

```sql
SELECT count(*) AS products,
       count(*) FILTER (WHERE attributes ? 'brand') AS with_brand,
       count(DISTINCT attributes->>'brand') AS distinct_brands
FROM products;
```
```text
 products | with_brand | distinct_brands 
----------+------------+-----------------
       15 |         12 |               7
(1 row)
```

**An order line cannot repeat a product** (section 12.3), and **orders carry no currency, no total and no shipping address**: a reprint of an invoice depends on the customer's *current* data.

### 22.3 Findings and proposals

| # | Finding | Risk | Proposal |
|---|---|---|---|
| 1 | `customers.email` unique case-sensitively | Duplicate accounts, login confusion | Unique index on `lower(email)` (or a case-insensitive collation / `citext`) |
| 2 | `customers.country` is a bare `char(2)` | Invalid or lower-case codes | `countries` table (section 6.3), FK + format CHECK |
| 3 | `customers.city` only; no address model | Cannot ship, bill, or keep history | `customer_addresses` (section 17.4) |
| 4 | Integer surrogate keys exposed directly | Enumerable IDs in URLs | `bigint` identity internally + `public_id uuid` (v7) for external use |
| 5 | `categories`: manual IDs, global `UNIQUE (name)`, no self-loop check, unindexed `parent_id` | Naming conflicts, cycles, slow subtree queries | Identity, `UNIQUE NULLS NOT DISTINCT (parent_id, name)`, `CHECK (parent_id <> category_id)`, index; closure table if subtree queries are hot (section 9) |
| 6 | `products.price` has no history and no currency | Cannot answer "price on date X"; single-currency lock-in | `product_prices` with `WITHOUT OVERLAPS` (section 13.2), currency column |
| 7 | `brand` inside `attributes` | No FK, no typing | `brands` table + `products.brand_id`; keep JSON for the long tail; add `CHECK (jsonb_typeof(attributes) = 'object')` |
| 8 | `products.stock` is a single number | No multi-warehouse, no reservations, no movement history | `inventory (product_id, warehouse_id, on_hand, reserved)` plus a stock movements ledger, when needed |
| 9 | `orders.status` CHECK only | Illegal transitions, no status history | Lookup table + transitions (section 18) |
| 10 | `shipped_at` not tied to status | Shipped orders without a date | CHECK "shipped/delivered iff shipped_at is set" (section 18.2) |
| 11 | No currency, total or address snapshot on `orders` | Invoice reprints change; multi-currency impossible | `currency_code`, `ship_to` snapshot; totals computed or materialized (section 7) |
| 12 | `order_items` PK `(order_id, product_id)` | Same product cannot appear on two lines | `PRIMARY KEY (order_id, line_no)`, `product_id` as plain FK, optional `discount` |
| 13 | `ordered_at` has no default | Every client must supply time | `DEFAULT now()` |
| 14 | `employees.department` free text, `salary` in the main table without history | Typos; salary visible to anyone who can read employees | `departments` table; `employee_salaries` with validity and restricted privileges |
| 15 | `employees.manager_id`: no self-loop check, no index | Cycles, slow org-chart queries | `CHECK (manager_id <> employee_id)`, index, cycle check trigger if edited often |
| 16 | No `updated_at` anywhere, no audit | Cannot tell when a row changed or who changed it | `updated_at` maintained by trigger; audit log for sensitive tables (section 14) |

None of these are errors for a teaching dataset; all of them are what a design review of a production schema should catch.

### 22.4 A revised schema

The following script builds `shop_v2` in its own schema, applying the proposals, and migrates the shop data into it. It is one possible design, not the only one.

```mermaid
erDiagram
    COUNTRIES ||..o{ CUSTOMERS : "home country"
    CURRENCIES ||..o{ COUNTRIES : "default currency"
    CUSTOMERS ||--o{ CUSTOMER_ADDRESSES : has
    COUNTRIES ||..o{ CUSTOMER_ADDRESSES : "located in"
    CUSTOMERS ||..o{ ORDERS : places
    CURRENCIES ||..o{ ORDERS : "priced in"
    ORDER_STATUSES ||..o{ ORDERS : "current status"
    ORDER_STATUSES ||..o{ ORDER_STATUS_TRANSITIONS : "from / to"
    ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCTS ||..o{ ORDER_ITEMS : "sold as"
    PRODUCTS ||--o{ PRODUCT_PRICES : "priced over time"
    BRANDS |o..o{ PRODUCTS : makes
    CATEGORIES ||..o{ PRODUCTS : classifies
    CATEGORIES |o..o{ CATEGORIES : "parent of"
    DEPARTMENTS ||..o{ EMPLOYEES : employs
    EMPLOYEES |o..o{ EMPLOYEES : manages
    EMPLOYEES ||--o{ EMPLOYEE_SALARIES : "paid over time"
```

```sql
-- file: shop_v2.sql
CREATE SCHEMA shop_v2;
SET search_path = shop_v2, public;     -- public holds btree_gist

CREATE TABLE currencies (
    currency_code char(3)  PRIMARY KEY CHECK (currency_code ~ '^[A-Z]{3}$'),
    name          text     NOT NULL,
    exponent      smallint NOT NULL DEFAULT 2 CHECK (exponent BETWEEN 0 AND 4)
);
CREATE TABLE countries (
    country_code  char(2) PRIMARY KEY CHECK (country_code ~ '^[A-Z]{2}$'),
    name          text    NOT NULL UNIQUE,
    currency_code char(3) NOT NULL REFERENCES currencies
);
CREATE TABLE customers (
    customer_id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    public_id     uuid        NOT NULL DEFAULT uuidv7() UNIQUE,
    name          text        NOT NULL CHECK (btrim(name) <> ''),
    email         text        NOT NULL CHECK (email LIKE '%_@_%'),
    country_code  char(2)     NOT NULL REFERENCES countries,
    created_at    timestamptz NOT NULL DEFAULT now(),
    updated_at    timestamptz NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX customers_email_ci ON customers (lower(email));
CREATE INDEX ON customers (country_code);

CREATE TABLE customer_addresses (
    address_id    bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id   bigint  NOT NULL REFERENCES customers ON DELETE CASCADE,
    kind          text    NOT NULL CHECK (kind IN ('billing', 'shipping')),
    line1         text    NOT NULL,
    line2         text,
    city          text    NOT NULL,
    region        text,
    postal_code   text,
    country_code  char(2) NOT NULL REFERENCES countries,
    is_default    boolean NOT NULL DEFAULT false
);
CREATE INDEX ON customer_addresses (customer_id);
CREATE UNIQUE INDEX ON customer_addresses (customer_id, kind) WHERE is_default;

CREATE TABLE categories (
    category_id   integer GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    parent_id     integer REFERENCES categories,
    name          text    NOT NULL,
    CHECK (parent_id <> category_id),
    UNIQUE NULLS NOT DISTINCT (parent_id, name)   -- sibling names unique, also among roots
);
CREATE INDEX ON categories (parent_id);

CREATE TABLE brands (
    brand_id      integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name          text NOT NULL UNIQUE
);
CREATE TABLE products (
    product_id    bigint GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    sku           text    NOT NULL UNIQUE CHECK (sku ~ '^[A-Z]{3}-[0-9]{3}$'),
    name          text    NOT NULL,
    category_id   integer NOT NULL REFERENCES categories,
    brand_id      integer REFERENCES brands,
    stock         integer NOT NULL DEFAULT 0 CHECK (stock >= 0),
    attributes    jsonb   NOT NULL DEFAULT '{}' CHECK (jsonb_typeof(attributes) = 'object'),
    discontinued  boolean NOT NULL DEFAULT false
);
CREATE INDEX ON products (category_id);
CREATE INDEX ON products (brand_id);

CREATE TABLE product_prices (
    product_id    bigint        NOT NULL REFERENCES products,
    currency_code char(3)       NOT NULL REFERENCES currencies,
    price         numeric(12,2) NOT NULL CHECK (price >= 0),
    valid         daterange     NOT NULL CHECK (NOT isempty(valid)),
    PRIMARY KEY (product_id, currency_code, valid WITHOUT OVERLAPS)
);

CREATE TABLE order_statuses (
    status        text     PRIMARY KEY,
    sort_order    smallint NOT NULL UNIQUE,
    is_final      boolean  NOT NULL
);
CREATE TABLE order_status_transitions (
    from_status   text NOT NULL REFERENCES order_statuses,
    to_status     text NOT NULL REFERENCES order_statuses,
    PRIMARY KEY (from_status, to_status)
);
CREATE TABLE orders (
    order_id      bigint GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    customer_id   bigint      NOT NULL REFERENCES customers,
    status        text        NOT NULL DEFAULT 'pending' REFERENCES order_statuses,
    currency_code char(3)     NOT NULL REFERENCES currencies,
    ordered_at    timestamptz NOT NULL DEFAULT now(),
    shipped_at    timestamptz,
    ship_to       jsonb,       -- address snapshot; NULL only for orders migrated from v1
    CHECK (shipped_at >= ordered_at),
    CHECK ((status IN ('shipped', 'delivered', 'refunded')) = (shipped_at IS NOT NULL))
);
CREATE INDEX ON orders (customer_id);
CREATE INDEX ON orders (ordered_at);

CREATE TABLE order_items (
    order_id      bigint        NOT NULL REFERENCES orders ON DELETE CASCADE,
    line_no       smallint      NOT NULL CHECK (line_no > 0),
    product_id    bigint        NOT NULL REFERENCES products,
    quantity      integer       NOT NULL CHECK (quantity > 0),
    unit_price    numeric(12,2) NOT NULL CHECK (unit_price >= 0),
    discount      numeric(12,2) NOT NULL DEFAULT 0 CHECK (discount >= 0),
    PRIMARY KEY (order_id, line_no),
    CHECK (discount <= quantity * unit_price)
);
CREATE INDEX ON order_items (product_id);

CREATE TABLE departments (
    department_id integer GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name          text NOT NULL UNIQUE
);
CREATE TABLE employees (
    employee_id   integer GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name          text    NOT NULL,
    department_id integer NOT NULL REFERENCES departments,
    manager_id    integer REFERENCES employees,
    hired_on      date    NOT NULL,
    CHECK (manager_id <> employee_id)
);
CREATE INDEX ON employees (department_id);
CREATE INDEX ON employees (manager_id);
CREATE TABLE employee_salaries (     -- separate table: separate privileges and history
    employee_id   integer       NOT NULL REFERENCES employees,
    salary        numeric(12,2) NOT NULL CHECK (salary > 0),
    currency_code char(3)       NOT NULL REFERENCES currencies,
    valid         daterange     NOT NULL,
    PRIMARY KEY (employee_id, valid WITHOUT OVERLAPS)
);
RESET search_path;
```

Migrating the data shows how each improvement maps the old columns:

```sql
-- file: shop_v2_migrate.sql
SET search_path = shop_v2, public;
INSERT INTO currencies VALUES ('EUR','Euro',2), ('GBP','Pound sterling',2), ('USD','US dollar',2),
                              ('CZK','Czech koruna',2), ('SEK','Swedish krona',2);
INSERT INTO countries SELECT country_code, name, currency FROM public.countries
                      WHERE currency IN (SELECT currency_code FROM currencies);
INSERT INTO customers (customer_id, name, email, country_code, created_at, updated_at)
  OVERRIDING SYSTEM VALUE
  SELECT customer_id, name, email, upper(country), created_at, created_at FROM public.customers;
INSERT INTO categories (category_id, parent_id, name)
  SELECT category_id, parent_id, name FROM public.categories ORDER BY category_id;
INSERT INTO brands (name)
  SELECT DISTINCT attributes->>'brand' FROM public.products WHERE attributes ? 'brand' ORDER BY 1;
INSERT INTO products (product_id, sku, name, category_id, brand_id, stock, attributes, discontinued)
  SELECT p.product_id, p.sku, p.name, p.category_id, b.brand_id, p.stock,
         p.attributes - 'brand', p.discontinued
  FROM public.products p LEFT JOIN brands b ON b.name = p.attributes->>'brand';
-- current prices become open-ended periods; the known history from section 13.1 is merged in
INSERT INTO product_prices (product_id, currency_code, price, valid)
  SELECT product_id, 'EUR', price, valid FROM public.product_prices
  UNION ALL
  SELECT product_id, 'EUR', price, daterange('2025-09-01', NULL) FROM public.products
  WHERE product_id NOT IN (SELECT product_id FROM public.product_prices);
INSERT INTO order_statuses VALUES ('pending',1,false), ('paid',2,false), ('shipped',3,false),
  ('delivered',4,true), ('refunded',5,true), ('cancelled',6,true);
INSERT INTO order_status_transitions VALUES ('pending','paid'), ('pending','cancelled'),
  ('paid','shipped'), ('paid','cancelled'), ('shipped','delivered'), ('delivered','refunded');
INSERT INTO orders (order_id, customer_id, status, currency_code, ordered_at, shipped_at)
  SELECT order_id, customer_id, status, 'EUR', ordered_at, shipped_at FROM public.orders;
INSERT INTO order_items (order_id, line_no, product_id, quantity, unit_price)
  SELECT order_id, row_number() OVER (PARTITION BY order_id ORDER BY product_id),
         product_id, quantity, unit_price FROM public.order_items;
INSERT INTO departments (name) SELECT DISTINCT department FROM public.employees ORDER BY 1;
INSERT INTO employees (employee_id, name, department_id, manager_id, hired_on)
  SELECT e.employee_id, e.name, d.department_id, e.manager_id, e.hired_on
  FROM public.employees e JOIN departments d ON d.name = e.department ORDER BY e.employee_id;
INSERT INTO employee_salaries
  SELECT employee_id, salary, 'EUR', daterange(hired_on, NULL) FROM public.employees;
-- identity columns loaded with explicit values must be moved past the maximum
DO $$
DECLARE r record;
BEGIN
  FOR r IN SELECT table_name, column_name FROM information_schema.columns
           WHERE table_schema = 'shop_v2' AND is_identity = 'YES' LOOP
    EXECUTE format('SELECT setval(pg_get_serial_sequence(%L, %L), coalesce(max(%I), 0) + 1, false) FROM shop_v2.%I',
                   'shop_v2.' || r.table_name, r.column_name, r.column_name, r.table_name);
  END LOOP;
END $$;

-- exact row counts of every table, using query_to_xml to run a count per table
SELECT table_name,
       (xpath('/row/n/text()', query_to_xml(format('SELECT count(*) AS n FROM shop_v2.%I', table_name),
                                            false, true, '')))[1]::text::int AS rows
FROM information_schema.tables WHERE table_schema = 'shop_v2' ORDER BY table_name;
RESET search_path;
```
```text
        table_name        | rows 
--------------------------+------
 brands                   |    7
 categories               |    8
 countries                |    9
 currencies               |    5
 customer_addresses       |    0
 customers                |   10
 departments              |    4
 employee_salaries        |   12
 employees                |   12
 order_items              |   31
 order_status_transitions |    6
 order_statuses           |    6
 orders                   |   18
 product_prices           |   19
 products                 |   15
(15 rows)
```

`order_items` keeps its 31 rows but now numbers them per order, `brands` was extracted from JSON, and `product_prices` combines the two products with known history (3 periods each) and one open-ended price for the other 13. Forgetting the `setval` step is a classic migration bug: the first normal insert would collide with migrated IDs. The improved constraints are immediately useful:

```sql
SET search_path = shop_v2, public;
-- the case-insensitive email rule
INSERT INTO customers (name, email, country_code) VALUES ('Alice again', 'Alice@Example.com', 'FR');
-- two lines of the same product are now possible
INSERT INTO order_items VALUES (1, 3, 1, 1, 1299.00, 100.00);
-- the price of a product on a date, from its history
SELECT p.sku, pp.price FROM products p JOIN product_prices pp USING (product_id)
WHERE pp.valid @> date '2026-04-10' AND p.sku IN ('LAP-001', 'AUD-001') ORDER BY p.sku;
-- brand is a real relationship now
SELECT b.name AS brand, count(*) AS order_lines, sum(oi.quantity * oi.unit_price - oi.discount) AS revenue
FROM order_items oi JOIN products p USING (product_id) JOIN brands b USING (brand_id)
GROUP BY b.name ORDER BY revenue DESC LIMIT 3;
RESET search_path;
```
```text
ERROR:  duplicate key value violates unique constraint "customers_email_ci"
DETAIL:  Key (lower(email))=(alice@example.com) already exists.
   sku   |  price  
---------+---------
 AUD-001 |  239.00
 LAP-001 | 1249.00
(2 rows)

 brand  | order_lines | revenue 
--------+-------------+---------
 Nimbus |           6 | 9444.00
 Sonora |           5 |  974.00
 Orbit  |           5 |  875.20
(3 rows)
```

(Nimbus revenue includes the discounted second UltraBook line just inserted on order 1; that row stays in `shop_v2`, which nothing else in this guide uses. Like the rest of this guide's examples, the figure counts every order line regardless of status.)

---

## 23. Design review checklist

Use this list when reviewing a new schema or a migration. Every "no" needs either a fix or a written reason.

**Requirements and model**

- [ ] Every table corresponds to one entity or one relationship, and its name says which.
- [ ] Business rules are listed, and each is marked "declared" (constraint), "trigger" or "application".
- [ ] The ER diagram (Mermaid in the repo) matches the DDL, including optionality.
- [ ] Grain is stated for every table that records events or facts ("one row per ...").

**Keys and identity**

- [ ] Every table has a primary key.
- [ ] Every natural candidate key (email, SKU, code, external ID) has a UNIQUE constraint, with the right case/whitespace semantics.
- [ ] Surrogate key type fits the growth (`bigint` for large or fast-growing tables); UUID v7 if generated outside the database; public IDs separate from internal ones where IDs are exposed.
- [ ] Junction tables: decide whether the pair may repeat; if yes, give the relationship its own key.

**Normalization**

- [ ] No lists in a column unless deliberately modeled as one value (array/JSON) without per-element facts.
- [ ] No column depends on part of a composite key or on another non-key column (each fact stored once).
- [ ] Three-way junction tables checked for independent multivalued facts (4NF) and cyclic rules (5NF).
- [ ] Every redundancy is deliberate, documented, and kept consistent by a constraint, trigger, generated column or refresh job, with a drift check.

**Constraints and types**

- [ ] `NOT NULL` everywhere a value is always known; NULL means "unknown/not applicable", never "zero" or "empty".
- [ ] Every relationship has a foreign key, with a deliberate `ON DELETE` action, and an index on the referencing columns.
- [ ] CHECK constraints for ranges, formats and cross-column rules (`end > start`, status/timestamp agreement).
- [ ] Money in `numeric`/`DECIMAL` (or integer minor units) with a currency; timestamps as `timestamptz`; dates as `date`; no numbers or dates in text columns; postal codes and phone numbers as text.
- [ ] Enumerations: CHECK vs lookup table vs enum chosen deliberately (section 8).
- [ ] Overlap rules (bookings, prices, assignments) enforced with exclusion constraints or `WITHOUT OVERLAPS`.

**History, audit, deletion**

- [ ] For every mutable attribute: is the old value ever needed? If yes, a history or validity-period design.
- [ ] Facts that must not change retroactively (prices, addresses, tax rates on orders and invoices) are copied at transaction time.
- [ ] Audit requirements identified; audit log append-only and attributable to a user.
- [ ] Deletion semantics per table: real delete, cascade, archive, business state, or soft delete with partial unique indexes and filtered views.

**Multi-tenancy and security**

- [ ] Tenant key in every tenant-owned table, leading every PK/FK; RLS or equivalent as a second line.
- [ ] Sensitive columns (salaries, personal data) in separate tables or protected by column privileges; retention and erasure plan.

**Performance and operations**

- [ ] The top queries are known, and each is supported by an index or deliberate denormalization ([10-indexes-query-planning-and-performance.md](10-indexes-query-planning-and-performance.md)).
- [ ] Large append-only tables (events, audit, facts) have a partitioning/retention plan.
- [ ] Hot rows (counters, aggregates) will not serialize concurrent writers.

**Naming and evolution**

- [ ] Names follow one convention (case, plurality, `_id`, `_at`, `_on`), avoid reserved words, need no quoting.
- [ ] Constraints have meaningful names where errors reach users or code.
- [ ] Every change is a versioned migration, tested on production-sized data, lock-aware (`lock_timeout`, `NOT VALID`, `CONCURRENTLY`), and compatible with the running application version (expand/contract).

---

## Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Surrogate PK without a UNIQUE natural key | Duplicate customers/products with different IDs | Add `UNIQUE` on the natural key (case-insensitive where needed) |
| Unique email compared case-sensitively | `Alice@x` and `alice@x` both register | Unique index on `lower(email)`, `citext`, or a case-insensitive collation |
| Comma-separated lists in a column | `LIKE '%x%'` queries, false matches, no FKs | Child table (1NF), or a typed array/JSON used as one value |
| Copying an attribute into many rows | Contradictory values after partial updates | Normalize to 3NF/BCNF; if denormalized, maintain by trigger/generated column and check for drift |
| Treating `order_items.unit_price` style columns as redundancy | "Normalizing" it away changes historic invoices | Keep values that record the state at transaction time |
| FK column without an index (PostgreSQL) | Slow joins; parent deletes scan the child | `CREATE INDEX` on every FK column set |
| Polymorphic `(type, id)` reference | Orphans, no cascades | Exclusive arc with CHECK, separate link tables, or a supertype table |
| Generic EAV table | Pivots everywhere, cast errors, no constraints | Real columns for common attributes, `jsonb` with CHECKs for the long tail |
| Soft delete with plain UNIQUE | Re-registration fails; deleted rows leak into queries | Partial unique index `WHERE deleted_at IS NULL` (generated column in MySQL), views/RLS; prefer archive tables or business states |
| Single-column FKs in a multi-tenant schema | Rows referencing another tenant's data | `tenant_id` in every PK and FK (composite FKs), plus RLS |
| Overlapping validity periods | Two prices or assignments for the same day | Exclusion constraint or `PRIMARY KEY (..., valid WITHOUT OVERLAPS)`; half-open ranges |
| Closed periods stored as `[start, end]` with `23:59:59` | Gaps or double counting at boundaries | Half-open `[start, end)` everywhere |
| Money in `float`/`double` | Sums like `0.9999999999999999` | `numeric`/`DECIMAL`, or integer minor units; never PostgreSQL `money` |
| Amount without currency | Sums across currencies | Store `(amount, currency_code)`; group by currency; store the FX rate used |
| Postal codes or phone numbers as integers | Leading zeros lost, letters rejected | `text` with format CHECKs if needed |
| Status CHECK without transition rules | `delivered -> pending` accepted | Transition table + trigger, or an event log |
| Nested sets for a frequently edited tree | Every insert rewrites half the table | Adjacency list (+ closure table) instead |
| UUID v4 as clustered/B-tree PK on a huge table | Index bloat, random I/O on insert | UUID v7 or bigint identity; v4 only as a secondary public ID |
| `integer` PK on a fast-growing table | Outage-sized migration at 2^31 | `bigint` from the start |
| Mixed-case quoted identifiers | `relation "ordernotes" does not exist` | Lower-case snake_case, never quote |
| SQLite FKs assumed to be enforced | Orphan rows | `PRAGMA foreign_keys = ON` on every connection |
| Long-running DDL without `lock_timeout` | Whole application queues behind a waiting `ALTER` | `SET lock_timeout`, retry; `NOT VALID` + `VALIDATE`; `CONCURRENTLY` |
| Rename/drop in one deploy | Running old code fails | Expand/contract over several deploys |
| Assuming MySQL DDL rolls back | Half-applied migration | Small, re-runnable steps; check `information_schema` |

---

## Cheat sheet

```sql
-- Keys
id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY      -- PG / standard
id          BIGINT AUTO_INCREMENT PRIMARY KEY                    -- MySQL / MariaDB
id          INTEGER PRIMARY KEY                                  -- SQLite (rowid alias)
public_id   uuid NOT NULL DEFAULT uuidv7() UNIQUE                -- PG 18+; uuidv4() = gen_random_uuid()
pk_bin      BINARY(16) DEFAULT (UUID_TO_BIN(UUID(), 1))          -- MySQL time-ordered v1
CREATE UNIQUE INDEX ON customers (lower(email));                 -- case-insensitive natural key
UNIQUE NULLS NOT DISTINCT (parent_id, name)                      -- PG 15+: NULLs collide
PRIMARY KEY (order_id, line_no)                                  -- weak entity / repeating relationship

-- Relationships
customer_id bigint NOT NULL REFERENCES customers                 -- 1:N mandatory (+ CREATE INDEX)
customer_id bigint PRIMARY KEY REFERENCES customers              -- 1:1 extension table
employee_id int UNIQUE REFERENCES employees                      -- optional 1:1
PRIMARY KEY (a_id, b_id) + CREATE INDEX ON t (b_id)              -- M:N junction
FOREIGN KEY (tenant_id, customer_id) REFERENCES customers (tenant_id, customer_id)   -- tenant-safe
CHECK (num_nonnulls(product_id, order_id) = 1)                   -- exclusive arc
CREATE UNIQUE INDEX ON t (product_id) WHERE preferred;           -- "at most one" per parent (PG, SQLite)
x int GENERATED ALWAYS AS (IF(flag, id, NULL)) STORED + UNIQUE   -- same in MySQL/MariaDB

-- Domains
status text NOT NULL CHECK (status IN ('a','b'))                 -- CHECK list
CREATE TYPE s AS ENUM ('a','b'); ALTER TYPE s ADD VALUE 'c';      -- PG enum (no DROP VALUE)
status text NOT NULL REFERENCES statuses                         -- lookup table, natural text key
ALTER TABLE t ADD CONSTRAINT c CHECK (...) NOT VALID; ALTER TABLE t VALIDATE CONSTRAINT c;

-- Trees
parent_id int REFERENCES t, CHECK (parent_id <> id)              -- adjacency list + WITH RECURSIVE ... CYCLE
path ltree; WHERE path <@ '1.2'; WHERE path @> '1.2.4'           -- ltree (GiST index)
WHERE c.lft BETWEEN root.lft AND root.rgt                        -- nested sets
paths(ancestor_id, descendant_id, depth) PK (ancestor_id, descendant_id)  -- closure table

-- Temporal
valid daterange NOT NULL, EXCLUDE USING gist (id WITH =, valid WITH &&)   -- needs btree_gist
PRIMARY KEY (id, valid WITHOUT OVERLAPS)                                   -- PG 18+
FOREIGN KEY (id, PERIOD valid) REFERENCES parent (id, PERIOD valid)        -- PG 18+
WHERE valid @> date '2026-04-10'                                            -- as-of lookup
PERIOD FOR valid (valid_from, valid_to), PRIMARY KEY (id, valid WITHOUT OVERLAPS)  -- MariaDB
UPDATE t FOR PORTION OF valid FROM d1 TO d2 SET ...                        -- MariaDB (not PG 19)
CREATE TABLE t (...) WITH SYSTEM VERSIONING; SELECT ... FOR SYSTEM_TIME AS OF TIMESTAMP '...'  -- MariaDB
-- SCD2: close current row (valid_to, is_current=false), insert new version with new surrogate key

-- Soft delete / archive
CREATE UNIQUE INDEX ON t (lower(email)) WHERE deleted_at IS NULL;
WITH gone AS (DELETE FROM t WHERE ... RETURNING *) INSERT INTO t_archive SELECT ... FROM gone;

-- Multi-tenancy (PG)
ALTER TABLE t ENABLE ROW LEVEL SECURITY;
CREATE POLICY p ON t USING (tenant_id = current_setting('app.tenant_id')::int);
SET LOCAL app.tenant_id = '42';

-- Money
amount numeric(14,2) NOT NULL, currency_code char(3) NOT NULL REFERENCES currencies

-- Denormalization
line_total numeric GENERATED ALWAYS AS (quantity * unit_price) STORED
CREATE MATERIALIZED VIEW mv AS ...; CREATE UNIQUE INDEX ON mv (k); REFRESH MATERIALIZED VIEW CONCURRENTLY mv;

-- FD check: does X -> Y hold in the data?
SELECT x FROM t GROUP BY x HAVING count(DISTINCT y) > 1;
-- lossless decomposition check
(SELECT * FROM original EXCEPT SELECT ... FROM part1 JOIN part2 ...)   -- and the reverse

-- Migrations (PG)
SET lock_timeout = '2s';
ALTER TABLE t ADD COLUMN c text;                                  -- instant
ALTER TABLE t ADD CONSTRAINT c_nn NOT NULL c NOT VALID;           -- PG 18+, then VALIDATE
CREATE INDEX CONCURRENTLY ix ON t (c);
ALTER TABLE t ADD COLUMN c int, ALGORITHM=INSTANT;                -- MySQL / MariaDB
PRAGMA foreign_keys = ON;                                         -- SQLite, every connection
```

---

## Official references

- PostgreSQL 19: [Data definition](https://www.postgresql.org/docs/19/ddl.html), [Constraints](https://www.postgresql.org/docs/19/ddl-constraints.html) (including temporal `WITHOUT OVERLAPS` and `PERIOD`), [CREATE TABLE](https://www.postgresql.org/docs/19/sql-createtable.html), [ALTER TABLE](https://www.postgresql.org/docs/19/sql-altertable.html), [Identity columns](https://www.postgresql.org/docs/19/ddl-identity-columns.html), [Generated columns](https://www.postgresql.org/docs/19/ddl-generated-columns.html), [UUID functions](https://www.postgresql.org/docs/19/functions-uuid.html), [Range types](https://www.postgresql.org/docs/19/rangetypes.html), [Enumerated types](https://www.postgresql.org/docs/19/datatype-enum.html), [Monetary type](https://www.postgresql.org/docs/19/datatype-money.html), [ltree](https://www.postgresql.org/docs/19/ltree.html), [btree_gist](https://www.postgresql.org/docs/19/btree-gist.html), [WITH queries (recursive, CYCLE)](https://www.postgresql.org/docs/19/queries-with.html), [Row security policies](https://www.postgresql.org/docs/19/ddl-rowsecurity.html), [Schemas](https://www.postgresql.org/docs/19/ddl-schemas.html), [Materialized views](https://www.postgresql.org/docs/19/rules-materializedviews.html), [Trigger functions and transition tables](https://www.postgresql.org/docs/19/plpgsql-trigger.html), [Lexical structure: identifiers and key words](https://www.postgresql.org/docs/19/sql-syntax-lexical.html), [SQL key words](https://www.postgresql.org/docs/19/sql-keywords-appendix.html)
- MySQL 8.4: [CREATE TABLE](https://dev.mysql.com/doc/refman/8.4/en/create-table.html), [FOREIGN KEY constraints](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html), [CHECK constraints](https://dev.mysql.com/doc/refman/8.4/en/create-table-check-constraints.html), [Generated columns](https://dev.mysql.com/doc/refman/8.4/en/create-table-generated-columns.html), [ENUM](https://dev.mysql.com/doc/refman/8.4/en/enum.html), [UUID_TO_BIN](https://dev.mysql.com/doc/refman/8.4/en/miscellaneous-functions.html#function_uuid-to-bin), [Online DDL operations](https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-operations.html), [Statements that cause an implicit commit](https://dev.mysql.com/doc/refman/8.4/en/implicit-commit.html), [Identifier case sensitivity](https://dev.mysql.com/doc/refman/8.4/en/identifier-case-sensitivity.html), [Keywords and reserved words](https://dev.mysql.com/doc/refman/8.4/en/keywords.html)
- MariaDB: [Application-time periods](https://mariadb.com/kb/en/application-time-periods/), [System-versioned tables](https://mariadb.com/kb/en/system-versioned-tables/), [Bitemporal tables](https://mariadb.com/kb/en/bitemporal-tables/), [UUID data type](https://mariadb.com/kb/en/uuid-data-type/), [CREATE SEQUENCE](https://mariadb.com/kb/en/create-sequence/), [Generated columns](https://mariadb.com/kb/en/generated-columns/), [Foreign keys](https://mariadb.com/kb/en/foreign-keys/)
- SQLite: [Foreign key support](https://www.sqlite.org/foreignkeys.html), [ALTER TABLE (and the 12-step procedure)](https://www.sqlite.org/lang_altertable.html), [STRICT tables](https://www.sqlite.org/stricttables.html), [Datatypes and affinity](https://www.sqlite.org/datatype3.html), [Generated columns](https://www.sqlite.org/gencol.html), [Partial indexes](https://www.sqlite.org/partialindex.html), [WITH clause](https://www.sqlite.org/lang_with.html)
- Standards and background: ISO/IEC 9075-2 (SQL/Foundation; SQL:2011 introduced periods and temporal constraints, SQL:2016 and SQL:2023 are the current editions); [RFC 9562: Universally Unique IDentifiers (UUIDs), including v7](https://www.rfc-editor.org/rfc/rfc9562); [ISO 4217 currency codes](https://www.iso.org/iso-4217-currency-codes.html); [ISO 3166 country codes](https://www.iso.org/iso-3166-country-codes.html)
