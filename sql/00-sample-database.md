# The sample database: `shop`

Every guide in this series runs its examples against the same small database, called `shop`. It is an online store with customers, a category tree, products, orders with order lines, and a separate staff table. The data is small enough to read in full, so you can check any query result by hand, and varied enough to show the interesting cases: a customer without a city (`NULL`), customers who never ordered, a discontinued product with no stock, cancelled and pending orders, a three-level category hierarchy, an org chart, and salary ties.

This page has the diagram, the full creation scripts for PostgreSQL, MySQL/MariaDB and SQLite, how to load them, and a quick look at the data.

> **Every example was run.** The scripts below were loaded into PostgreSQL 19.0, MySQL 8.4.13, MariaDB 11.4.14 and SQLite 3.55.0, and all four give the same totals (31 order lines, revenue 11840.63). The outputs on this page come from PostgreSQL, with `NULL` shown as `(null)`.

## Table of Contents

1. [The schema at a glance](#1-the-schema-at-a-glance)
2. [Starting the servers with Docker](#2-starting-the-servers-with-docker)
3. [Loading the database](#3-loading-the-database)
4. [PostgreSQL script](#4-postgresql-script)
5. [MySQL and MariaDB script](#5-mysql-and-mariadb-script)
6. [SQLite script](#6-sqlite-script)
7. [A look at the data](#7-a-look-at-the-data)

---

## 1. The schema at a glance

```mermaid
erDiagram
    customers ||--o{ orders : places
    orders ||--|{ order_items : contains
    products ||--o{ order_items : "is sold in"
    categories ||--o{ products : classifies
    categories |o--o{ categories : "parent of"
    employees |o--o{ employees : manages

    customers {
        int customer_id PK
        text name
        text email UK
        char country
        text city "nullable"
        timestamptz created_at
    }
    categories {
        int category_id PK
        text name UK
        int parent_id FK "nullable"
    }
    products {
        int product_id PK
        text sku UK
        text name
        int category_id FK
        numeric price
        int stock
        jsonb attributes
        boolean discontinued
    }
    orders {
        int order_id PK
        int customer_id FK
        text status
        timestamptz ordered_at
        timestamptz shipped_at "nullable"
    }
    order_items {
        int order_id PK,FK
        int product_id PK,FK
        int quantity
        numeric unit_price
    }
    employees {
        int employee_id PK
        text name
        text department
        int manager_id FK "nullable"
        numeric salary
        date hired_on
    }
```

| Table | Rows | What it shows off |
|---|---|---|
| `customers` | 10 | `UNIQUE` email, a `NULL` city (Hugo), two customers with no orders (Hugo, Jonas) |
| `categories` | 8 | Self-referencing tree: Electronics → Computers → Laptops / Accessories, Electronics → Audio, Home → Kitchen, Books |
| `products` | 15 | `numeric` prices, `CHECK` constraints, a `jsonb` attributes column, one discontinued product with zero stock |
| `orders` | 18 | Five statuses, `shipped_at` that is `NULL` until shipping, a table-level `CHECK` comparing two columns |
| `order_items` | 31 | Composite primary key; `unit_price` is the price *at the time of the order*, sometimes below today's list price (order 7) |
| `employees` | 12 | Org chart through `manager_id`, four departments, salary ties (95000, 52000) for ranking examples |

`order_items.unit_price` is copied from the product when the order is placed. That is deliberate: prices change, and an order must keep the price the customer paid. Revenue is therefore always `sum(quantity * unit_price)`, never a join to `products.price`.

## 2. Starting the servers with Docker

The guides use these containers. Any recent installation works too; only the connection commands change.

```console
$ docker run -d --name sqlguide-pg    -e POSTGRES_PASSWORD=guide    -p 55432:5432 postgres:19.0-alpine \
      -c shared_preload_libraries=pg_stat_statements
$ docker run -d --name sqlguide-mysql -e MYSQL_ROOT_PASSWORD=guide  -p 53306:3306 mysql:8.4
$ docker run -d --name sqlguide-maria -e MARIADB_ROOT_PASSWORD=guide -p 53307:3306 mariadb:11.4
$ sqlite3 --version
3.55.0 ...
```

`shared_preload_libraries=pg_stat_statements` is only needed for the performance and operations guides ([10](10-indexes-query-planning-and-performance.md), [13](13-security-administration-and-operations.md)).

Opening an interactive client:

```console
$ docker exec -it sqlguide-pg psql -U postgres -d shop
$ docker exec -it -e MYSQL_PWD=guide sqlguide-mysql mysql -uroot shop
$ docker exec -it sqlguide-maria mariadb -uroot -pguide shop
$ sqlite3 shop.db
```

From the host you can also connect through the published ports, for example `psql -h localhost -p 55432 -U postgres shop` or `mysql -h 127.0.0.1 -P 53306 -uroot -p shop`.

## 3. Loading the database

Save the scripts from the next sections as `shop-postgres.sql`, `shop-mysql.sql` and `shop-sqlite.sql`, then:

```console
$ docker exec sqlguide-pg psql -U postgres -c 'CREATE DATABASE shop'
$ docker exec -i sqlguide-pg psql -U postgres -d shop -v ON_ERROR_STOP=1 -q < shop-postgres.sql

$ docker exec -i -e MYSQL_PWD=guide sqlguide-mysql mysql -uroot -e 'CREATE DATABASE shop'
$ docker exec -i -e MYSQL_PWD=guide sqlguide-mysql mysql -uroot shop < shop-mysql.sql

$ docker exec -i sqlguide-maria mariadb -uroot -pguide -e 'CREATE DATABASE shop'
$ docker exec -i sqlguide-maria mariadb -uroot -pguide shop < shop-mysql.sql

$ sqlite3 shop.db < shop-sqlite.sql
```

The scripts start with `DROP TABLE IF EXISTS`, so you can run them again at any time to reset the data after experimenting. Several guides work on a copy instead: in PostgreSQL, `CREATE DATABASE scratch TEMPLATE shop` clones the whole database in one statement (no one may be connected to `shop` while it runs).

A quick check that the load worked; you should get the same numbers on every engine:

```sql
SELECT count(*) AS lines, sum(quantity * unit_price) AS revenue FROM order_items;
```

```text
 lines | revenue  
-------+----------
    31 | 11840.63
(1 row)
```

### How the three scripts differ

| Concept | PostgreSQL | MySQL / MariaDB | SQLite |
|---|---|---|---|
| Auto-generated key | `integer GENERATED ALWAYS AS IDENTITY` | `INT AUTO_INCREMENT` | `INTEGER PRIMARY KEY` (alias of the rowid) |
| Text | `text` | `VARCHAR(n)` (a length is required for indexed columns) | `TEXT` |
| Money | `numeric(10,2)` | `DECIMAL(10,2)` | `REAL` (SQLite has no exact decimal type; see [guide 02](02-data-types-tables-and-constraints.md)) |
| Timestamps | `timestamptz` (stored as UTC) | `DATETIME` (no time zone) | `TEXT` in ISO 8601 |
| JSON | `jsonb` (binary, indexable) | `JSON` (MariaDB: alias of `LONGTEXT` with a `JSON_VALID` check) | `TEXT` with `CHECK (json_valid(...))` |
| Boolean | `boolean` | `BOOLEAN` = `TINYINT(1)` | `INTEGER` 0/1 |
| Type checking | always strict | strict with the default `sql_mode` | only in `STRICT` tables (used here) |
| Foreign keys | always enforced | enforced (InnoDB) | only with `PRAGMA foreign_keys = ON`, per connection |

## 4. PostgreSQL script

```sql
-- file: shop-postgres.sql
-- The "shop" sample database used by every guide in this series (PostgreSQL 19).
DROP TABLE IF EXISTS order_items, orders, products, categories, customers, employees CASCADE;

CREATE TABLE customers (
    customer_id  integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name         text        NOT NULL,
    email        text        NOT NULL UNIQUE,
    country      char(2)     NOT NULL,
    city         text,
    created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE categories (
    category_id  integer PRIMARY KEY,
    name         text    NOT NULL UNIQUE,
    parent_id    integer REFERENCES categories (category_id)
);

CREATE TABLE products (
    product_id   integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku          text          NOT NULL UNIQUE,
    name         text          NOT NULL,
    category_id  integer       NOT NULL REFERENCES categories (category_id),
    price        numeric(10,2) NOT NULL CHECK (price >= 0),
    stock        integer       NOT NULL DEFAULT 0 CHECK (stock >= 0),
    attributes   jsonb         NOT NULL DEFAULT '{}',
    discontinued boolean       NOT NULL DEFAULT false
);

CREATE TABLE orders (
    order_id     integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id  integer     NOT NULL REFERENCES customers (customer_id),
    status       text        NOT NULL CHECK (status IN ('pending','paid','shipped','delivered','cancelled')),
    ordered_at   timestamptz NOT NULL,
    shipped_at   timestamptz,
    CHECK (shipped_at IS NULL OR shipped_at >= ordered_at)
);

CREATE TABLE order_items (
    order_id     integer       NOT NULL REFERENCES orders (order_id) ON DELETE CASCADE,
    product_id   integer       NOT NULL REFERENCES products (product_id),
    quantity     integer       NOT NULL CHECK (quantity > 0),
    unit_price   numeric(10,2) NOT NULL CHECK (unit_price >= 0),
    PRIMARY KEY (order_id, product_id)
);

CREATE TABLE employees (
    employee_id  integer PRIMARY KEY,
    name         text          NOT NULL,
    department   text          NOT NULL,
    manager_id   integer       REFERENCES employees (employee_id),
    salary       numeric(10,2) NOT NULL,
    hired_on     date          NOT NULL
);

CREATE INDEX ON orders (customer_id);
CREATE INDEX ON order_items (product_id);
CREATE INDEX ON products (category_id);

INSERT INTO customers (name, email, country, city, created_at) VALUES
 ('Alice Martin',   'alice@example.com',  'FR', 'Paris',     '2025-01-15 10:00:00+00'),
 ('Bruno Rossi',    'bruno@example.com',  'IT', 'Milan',     '2025-02-03 09:30:00+00'),
 ('Chiara Bianchi', 'chiara@example.com', 'IT', 'Rome',      '2025-03-21 14:10:00+00'),
 ('David Smith',    'david@example.com',  'GB', 'London',    '2025-04-02 08:45:00+00'),
 ('Eva Novak',      'eva@example.com',    'CZ', 'Prague',    '2025-05-11 16:20:00+00'),
 ('Frank Müller',   'frank@example.com',  'DE', 'Berlin',    '2025-06-30 11:05:00+00'),
 ('Grace Lee',      'grace@example.com',  'US', 'Seattle',   '2025-08-19 19:40:00+00'),
 ('Hugo Silva',     'hugo@example.com',   'PT', NULL,        '2025-10-07 07:15:00+00'),
 ('Ines García',    'ines@example.com',   'ES', 'Madrid',    '2026-01-09 13:00:00+00'),
 ('Jonas Berg',     'jonas@example.com',  'SE', 'Stockholm', '2026-03-14 10:30:00+00');

INSERT INTO categories (category_id, name, parent_id) VALUES
 (1, 'Electronics', NULL),
 (2, 'Computers',   1),
 (3, 'Laptops',     2),
 (4, 'Accessories', 2),
 (5, 'Audio',       1),
 (6, 'Home',        NULL),
 (7, 'Kitchen',     6),
 (8, 'Books',       NULL);

INSERT INTO products (sku, name, category_id, price, stock, attributes, discontinued) VALUES
 ('LAP-001', 'UltraBook 14',          3, 1299.00,  12, '{"brand":"Nimbus","ram_gb":16,"color":"silver"}', false),
 ('LAP-002', 'ProBook 16',            3, 2199.00,   5, '{"brand":"Nimbus","ram_gb":32,"color":"grey"}',   false),
 ('LAP-003', 'StudentBook 13',        3,  649.00,   0, '{"brand":"Orbit","ram_gb":8}',                     true),
 ('ACC-001', 'Wireless Mouse',        4,   29.90, 150, '{"brand":"Orbit","wireless":true}',                false),
 ('ACC-002', 'Mechanical Keyboard',   4,   89.00,  60, '{"brand":"Keyz","layout":"ISO"}',                  false),
 ('ACC-003', 'USB-C Hub',             4,   45.50,  80, '{"brand":"Orbit","ports":7}',                      false),
 ('AUD-001', 'Noise-Cancelling Headphones', 5, 249.00, 25, '{"brand":"Sonora","wireless":true}',           false),
 ('AUD-002', 'Bluetooth Speaker',     5,   79.00,  40, '{"brand":"Sonora","wireless":true,"color":"red"}', false),
 ('KIT-001', 'Espresso Machine',      7,  399.00,   8, '{"brand":"Caffè","bar":15}',                       false),
 ('KIT-002', 'Chef Knife',            7,   59.00,  30, '{"brand":"Edge"}',                                 false),
 ('KIT-003', 'Cast Iron Pan',         7,   45.00,  22, '{"brand":"Edge","diameter_cm":28}',                false),
 ('HOM-001', 'Desk Lamp',             6,   35.00,  50, '{"brand":"Lumo","color":"black"}',                 false),
 ('BOK-001', 'Learning SQL',          8,   39.99, 100, '{"pages":380,"language":"en"}',                    false),
 ('BOK-002', 'Database Internals',    8,   54.99,  45, '{"pages":370,"language":"en"}',                    false),
 ('BOK-003', 'Il Nome della Rosa',    8,   14.50,  20, '{"pages":512,"language":"it"}',                    false);

INSERT INTO orders (customer_id, status, ordered_at, shipped_at) VALUES
 (1, 'delivered', '2026-01-05 10:12:00+00', '2026-01-06 09:00:00+00'),
 (2, 'delivered', '2026-01-17 18:40:00+00', '2026-01-19 08:30:00+00'),
 (1, 'delivered', '2026-02-02 08:05:00+00', '2026-02-03 10:00:00+00'),
 (3, 'cancelled', '2026-02-14 20:00:00+00', NULL),
 (4, 'delivered', '2026-03-01 12:30:00+00', '2026-03-02 15:00:00+00'),
 (5, 'shipped',   '2026-03-22 09:15:00+00', '2026-03-24 11:20:00+00'),
 (2, 'delivered', '2026-04-10 15:45:00+00', '2026-04-11 09:10:00+00'),
 (6, 'delivered', '2026-04-28 11:00:00+00', '2026-04-30 08:00:00+00'),
 (7, 'paid',      '2026-05-15 22:10:00+00', NULL),
 (1, 'delivered', '2026-06-01 07:55:00+00', '2026-06-02 12:00:00+00'),
 (4, 'shipped',   '2026-06-18 13:25:00+00', '2026-06-20 09:00:00+00'),
 (3, 'delivered', '2026-07-07 17:30:00+00', '2026-07-08 10:45:00+00'),
 (9, 'pending',   '2026-08-03 10:00:00+00', NULL),
 (6, 'delivered', '2026-08-21 19:05:00+00', '2026-08-23 08:30:00+00'),
 (2, 'paid',      '2026-09-09 08:20:00+00', NULL),
 (5, 'delivered', '2026-10-12 14:00:00+00', '2026-10-13 16:00:00+00'),
 (7, 'cancelled', '2026-10-30 09:45:00+00', NULL),
 (1, 'pending',   '2026-11-20 21:30:00+00', NULL);

INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES
 (1, 1, 1, 1299.00), (1, 4, 1, 29.90),
 (2, 13, 2, 39.99), (2, 14, 1, 54.99),
 (3, 5, 1, 89.00), (3, 6, 2, 45.50),
 (4, 2, 1, 2199.00),
 (5, 7, 1, 249.00), (5, 15, 3, 14.50),
 (6, 9, 1, 399.00), (6, 10, 2, 59.00),
 (7, 1, 1, 1249.00), (7, 7, 1, 239.00), (7, 4, 2, 29.90),
 (8, 11, 1, 45.00), (8, 12, 2, 35.00),
 (9, 8, 1, 79.00),
 (10, 13, 1, 39.99),
 (11, 2, 1, 2199.00), (11, 5, 1, 89.00),
 (12, 3, 1, 649.00),
 (13, 9, 1, 399.00), (13, 11, 1, 45.00),
 (14, 14, 2, 54.99), (14, 13, 1, 39.99),
 (15, 6, 1, 45.50),
 (16, 7, 1, 249.00), (16, 8, 2, 79.00),
 (17, 12, 1, 35.00),
 (18, 1, 1, 1299.00), (18, 5, 1, 89.00);

INSERT INTO employees (employee_id, name, department, manager_id, salary, hired_on) VALUES
 (1,  'Sofia Conti',    'Management',  NULL, 150000, '2018-03-01'),
 (2,  'Marco Greco',    'Engineering', 1,    120000, '2019-06-15'),
 (3,  'Laura Ferri',    'Sales',       1,    105000, '2019-09-01'),
 (4,  'Paolo Ricci',    'Engineering', 2,     95000, '2020-01-20'),
 (5,  'Giulia Costa',   'Engineering', 2,     95000, '2021-04-12'),
 (6,  'Luca Romano',    'Engineering', 4,     72000, '2023-02-01'),
 (7,  'Anna Marino',    'Sales',       3,     68000, '2022-07-18'),
 (8,  'Matteo Galli',   'Sales',       3,     61000, '2024-03-04'),
 (9,  'Elena Bruno',    'Support',     1,     70000, '2020-11-30'),
 (10, 'Davide Moretti', 'Support',     9,     52000, '2025-01-13'),
 (11, 'Sara Lombardi',  'Support',     9,     52000, '2025-05-26'),
 (12, 'Nicola Fontana', 'Engineering', 4,     78000, '2022-09-05');
```

## 5. MySQL and MariaDB script

The `CREATE TABLE` statements differ; the `INSERT` statements are the same as in the PostgreSQL script, with the `+00` time-zone suffix removed because `DATETIME` has no time zone.

```sql
-- file: shop-mysql.sql
-- The "shop" sample database for MySQL 8.4 and MariaDB 11.4.
SET NAMES utf8mb4;
DROP TABLE IF EXISTS order_items, orders, products, categories, customers, employees;

CREATE TABLE customers (
    customer_id  INT AUTO_INCREMENT PRIMARY KEY,
    name         VARCHAR(100) NOT NULL,
    email        VARCHAR(255) NOT NULL UNIQUE,
    country      CHAR(2)      NOT NULL,
    city         VARCHAR(100),
    created_at   DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE categories (
    category_id  INT PRIMARY KEY,
    name         VARCHAR(100) NOT NULL UNIQUE,
    parent_id    INT,
    FOREIGN KEY (parent_id) REFERENCES categories (category_id)
);

CREATE TABLE products (
    product_id   INT AUTO_INCREMENT PRIMARY KEY,
    sku          VARCHAR(20)   NOT NULL UNIQUE,
    name         VARCHAR(200)  NOT NULL,
    category_id  INT           NOT NULL,
    price        DECIMAL(10,2) NOT NULL CHECK (price >= 0),
    stock        INT           NOT NULL DEFAULT 0 CHECK (stock >= 0),
    attributes   JSON          NOT NULL,
    discontinued BOOLEAN       NOT NULL DEFAULT FALSE,
    FOREIGN KEY (category_id) REFERENCES categories (category_id)
);

CREATE TABLE orders (
    order_id     INT AUTO_INCREMENT PRIMARY KEY,
    customer_id  INT         NOT NULL,
    status       VARCHAR(20) NOT NULL CHECK (status IN ('pending','paid','shipped','delivered','cancelled')),
    ordered_at   DATETIME    NOT NULL,
    shipped_at   DATETIME,
    CHECK (shipped_at IS NULL OR shipped_at >= ordered_at),
    FOREIGN KEY (customer_id) REFERENCES customers (customer_id)
);

CREATE TABLE order_items (
    order_id     INT           NOT NULL,
    product_id   INT           NOT NULL,
    quantity     INT           NOT NULL CHECK (quantity > 0),
    unit_price   DECIMAL(10,2) NOT NULL CHECK (unit_price >= 0),
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id)   REFERENCES orders (order_id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products (product_id)
);

CREATE TABLE employees (
    employee_id  INT PRIMARY KEY,
    name         VARCHAR(100)  NOT NULL,
    department   VARCHAR(50)   NOT NULL,
    manager_id   INT,
    salary       DECIMAL(10,2) NOT NULL,
    hired_on     DATE          NOT NULL,
    FOREIGN KEY (manager_id) REFERENCES employees (employee_id)
);

INSERT INTO customers (name, email, country, city, created_at) VALUES
 ('Alice Martin',   'alice@example.com',  'FR', 'Paris',     '2025-01-15 10:00:00'),
 ('Bruno Rossi',    'bruno@example.com',  'IT', 'Milan',     '2025-02-03 09:30:00'),
 ('Chiara Bianchi', 'chiara@example.com', 'IT', 'Rome',      '2025-03-21 14:10:00'),
 ('David Smith',    'david@example.com',  'GB', 'London',    '2025-04-02 08:45:00'),
 ('Eva Novak',      'eva@example.com',    'CZ', 'Prague',    '2025-05-11 16:20:00'),
 ('Frank Müller',   'frank@example.com',  'DE', 'Berlin',    '2025-06-30 11:05:00'),
 ('Grace Lee',      'grace@example.com',  'US', 'Seattle',   '2025-08-19 19:40:00'),
 ('Hugo Silva',     'hugo@example.com',   'PT', NULL,        '2025-10-07 07:15:00'),
 ('Ines García',    'ines@example.com',   'ES', 'Madrid',    '2026-01-09 13:00:00'),
 ('Jonas Berg',     'jonas@example.com',  'SE', 'Stockholm', '2026-03-14 10:30:00');

INSERT INTO categories (category_id, name, parent_id) VALUES
 (1, 'Electronics', NULL),
 (2, 'Computers',   1),
 (3, 'Laptops',     2),
 (4, 'Accessories', 2),
 (5, 'Audio',       1),
 (6, 'Home',        NULL),
 (7, 'Kitchen',     6),
 (8, 'Books',       NULL);

INSERT INTO products (sku, name, category_id, price, stock, attributes, discontinued) VALUES
 ('LAP-001', 'UltraBook 14',          3, 1299.00,  12, '{"brand":"Nimbus","ram_gb":16,"color":"silver"}', false),
 ('LAP-002', 'ProBook 16',            3, 2199.00,   5, '{"brand":"Nimbus","ram_gb":32,"color":"grey"}',   false),
 ('LAP-003', 'StudentBook 13',        3,  649.00,   0, '{"brand":"Orbit","ram_gb":8}',                     true),
 ('ACC-001', 'Wireless Mouse',        4,   29.90, 150, '{"brand":"Orbit","wireless":true}',                false),
 ('ACC-002', 'Mechanical Keyboard',   4,   89.00,  60, '{"brand":"Keyz","layout":"ISO"}',                  false),
 ('ACC-003', 'USB-C Hub',             4,   45.50,  80, '{"brand":"Orbit","ports":7}',                      false),
 ('AUD-001', 'Noise-Cancelling Headphones', 5, 249.00, 25, '{"brand":"Sonora","wireless":true}',           false),
 ('AUD-002', 'Bluetooth Speaker',     5,   79.00,  40, '{"brand":"Sonora","wireless":true,"color":"red"}', false),
 ('KIT-001', 'Espresso Machine',      7,  399.00,   8, '{"brand":"Caffè","bar":15}',                       false),
 ('KIT-002', 'Chef Knife',            7,   59.00,  30, '{"brand":"Edge"}',                                 false),
 ('KIT-003', 'Cast Iron Pan',         7,   45.00,  22, '{"brand":"Edge","diameter_cm":28}',                false),
 ('HOM-001', 'Desk Lamp',             6,   35.00,  50, '{"brand":"Lumo","color":"black"}',                 false),
 ('BOK-001', 'Learning SQL',          8,   39.99, 100, '{"pages":380,"language":"en"}',                    false),
 ('BOK-002', 'Database Internals',    8,   54.99,  45, '{"pages":370,"language":"en"}',                    false),
 ('BOK-003', 'Il Nome della Rosa',    8,   14.50,  20, '{"pages":512,"language":"it"}',                    false);

INSERT INTO orders (customer_id, status, ordered_at, shipped_at) VALUES
 (1, 'delivered', '2026-01-05 10:12:00', '2026-01-06 09:00:00'),
 (2, 'delivered', '2026-01-17 18:40:00', '2026-01-19 08:30:00'),
 (1, 'delivered', '2026-02-02 08:05:00', '2026-02-03 10:00:00'),
 (3, 'cancelled', '2026-02-14 20:00:00', NULL),
 (4, 'delivered', '2026-03-01 12:30:00', '2026-03-02 15:00:00'),
 (5, 'shipped',   '2026-03-22 09:15:00', '2026-03-24 11:20:00'),
 (2, 'delivered', '2026-04-10 15:45:00', '2026-04-11 09:10:00'),
 (6, 'delivered', '2026-04-28 11:00:00', '2026-04-30 08:00:00'),
 (7, 'paid',      '2026-05-15 22:10:00', NULL),
 (1, 'delivered', '2026-06-01 07:55:00', '2026-06-02 12:00:00'),
 (4, 'shipped',   '2026-06-18 13:25:00', '2026-06-20 09:00:00'),
 (3, 'delivered', '2026-07-07 17:30:00', '2026-07-08 10:45:00'),
 (9, 'pending',   '2026-08-03 10:00:00', NULL),
 (6, 'delivered', '2026-08-21 19:05:00', '2026-08-23 08:30:00'),
 (2, 'paid',      '2026-09-09 08:20:00', NULL),
 (5, 'delivered', '2026-10-12 14:00:00', '2026-10-13 16:00:00'),
 (7, 'cancelled', '2026-10-30 09:45:00', NULL),
 (1, 'pending',   '2026-11-20 21:30:00', NULL);

INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES
 (1, 1, 1, 1299.00), (1, 4, 1, 29.90),
 (2, 13, 2, 39.99), (2, 14, 1, 54.99),
 (3, 5, 1, 89.00), (3, 6, 2, 45.50),
 (4, 2, 1, 2199.00),
 (5, 7, 1, 249.00), (5, 15, 3, 14.50),
 (6, 9, 1, 399.00), (6, 10, 2, 59.00),
 (7, 1, 1, 1249.00), (7, 7, 1, 239.00), (7, 4, 2, 29.90),
 (8, 11, 1, 45.00), (8, 12, 2, 35.00),
 (9, 8, 1, 79.00),
 (10, 13, 1, 39.99),
 (11, 2, 1, 2199.00), (11, 5, 1, 89.00),
 (12, 3, 1, 649.00),
 (13, 9, 1, 399.00), (13, 11, 1, 45.00),
 (14, 14, 2, 54.99), (14, 13, 1, 39.99),
 (15, 6, 1, 45.50),
 (16, 7, 1, 249.00), (16, 8, 2, 79.00),
 (17, 12, 1, 35.00),
 (18, 1, 1, 1299.00), (18, 5, 1, 89.00);

INSERT INTO employees (employee_id, name, department, manager_id, salary, hired_on) VALUES
 (1,  'Sofia Conti',    'Management',  NULL, 150000, '2018-03-01'),
 (2,  'Marco Greco',    'Engineering', 1,    120000, '2019-06-15'),
 (3,  'Laura Ferri',    'Sales',       1,    105000, '2019-09-01'),
 (4,  'Paolo Ricci',    'Engineering', 2,     95000, '2020-01-20'),
 (5,  'Giulia Costa',   'Engineering', 2,     95000, '2021-04-12'),
 (6,  'Luca Romano',    'Engineering', 4,     72000, '2023-02-01'),
 (7,  'Anna Marino',    'Sales',       3,     68000, '2022-07-18'),
 (8,  'Matteo Galli',   'Sales',       3,     61000, '2024-03-04'),
 (9,  'Elena Bruno',    'Support',     1,     70000, '2020-11-30'),
 (10, 'Davide Moretti', 'Support',     9,     52000, '2025-01-13'),
 (11, 'Sara Lombardi',  'Support',     9,     52000, '2025-05-26'),
 (12, 'Nicola Fontana', 'Engineering', 4,     78000, '2022-09-05');
```

## 6. SQLite script

```sql
-- file: shop-sqlite.sql
-- The "shop" sample database for SQLite 3.55 (STRICT tables, foreign keys on).
PRAGMA foreign_keys = ON;
DROP TABLE IF EXISTS order_items; DROP TABLE IF EXISTS orders; DROP TABLE IF EXISTS products;
DROP TABLE IF EXISTS categories;  DROP TABLE IF EXISTS customers; DROP TABLE IF EXISTS employees;

CREATE TABLE customers (
    customer_id  INTEGER PRIMARY KEY,
    name         TEXT NOT NULL,
    email        TEXT NOT NULL UNIQUE,
    country      TEXT NOT NULL CHECK (length(country) = 2),
    city         TEXT,
    created_at   TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
) STRICT;

CREATE TABLE categories (
    category_id  INTEGER PRIMARY KEY,
    name         TEXT NOT NULL UNIQUE,
    parent_id    INTEGER REFERENCES categories (category_id)
) STRICT;

CREATE TABLE products (
    product_id   INTEGER PRIMARY KEY,
    sku          TEXT    NOT NULL UNIQUE,
    name         TEXT    NOT NULL,
    category_id  INTEGER NOT NULL REFERENCES categories (category_id),
    price        REAL    NOT NULL CHECK (price >= 0),
    stock        INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0),
    attributes   TEXT    NOT NULL DEFAULT '{}' CHECK (json_valid(attributes)),
    discontinued INTEGER NOT NULL DEFAULT 0 CHECK (discontinued IN (0, 1))
) STRICT;

CREATE TABLE orders (
    order_id     INTEGER PRIMARY KEY,
    customer_id  INTEGER NOT NULL REFERENCES customers (customer_id),
    status       TEXT    NOT NULL CHECK (status IN ('pending','paid','shipped','delivered','cancelled')),
    ordered_at   TEXT    NOT NULL,
    shipped_at   TEXT,
    CHECK (shipped_at IS NULL OR shipped_at >= ordered_at)
) STRICT;

CREATE TABLE order_items (
    order_id     INTEGER NOT NULL REFERENCES orders (order_id) ON DELETE CASCADE,
    product_id   INTEGER NOT NULL REFERENCES products (product_id),
    quantity     INTEGER NOT NULL CHECK (quantity > 0),
    unit_price   REAL    NOT NULL CHECK (unit_price >= 0),
    PRIMARY KEY (order_id, product_id)
) STRICT;

CREATE TABLE employees (
    employee_id  INTEGER PRIMARY KEY,
    name         TEXT    NOT NULL,
    department   TEXT    NOT NULL,
    manager_id   INTEGER REFERENCES employees (employee_id),
    salary       REAL    NOT NULL,
    hired_on     TEXT    NOT NULL
) STRICT;

CREATE INDEX orders_customer_id_idx ON orders (customer_id);
CREATE INDEX order_items_product_id_idx ON order_items (product_id);
CREATE INDEX products_category_id_idx ON products (category_id);

INSERT INTO customers (name, email, country, city, created_at) VALUES
 ('Alice Martin',   'alice@example.com',  'FR', 'Paris',     '2025-01-15 10:00:00'),
 ('Bruno Rossi',    'bruno@example.com',  'IT', 'Milan',     '2025-02-03 09:30:00'),
 ('Chiara Bianchi', 'chiara@example.com', 'IT', 'Rome',      '2025-03-21 14:10:00'),
 ('David Smith',    'david@example.com',  'GB', 'London',    '2025-04-02 08:45:00'),
 ('Eva Novak',      'eva@example.com',    'CZ', 'Prague',    '2025-05-11 16:20:00'),
 ('Frank Müller',   'frank@example.com',  'DE', 'Berlin',    '2025-06-30 11:05:00'),
 ('Grace Lee',      'grace@example.com',  'US', 'Seattle',   '2025-08-19 19:40:00'),
 ('Hugo Silva',     'hugo@example.com',   'PT', NULL,        '2025-10-07 07:15:00'),
 ('Ines García',    'ines@example.com',   'ES', 'Madrid',    '2026-01-09 13:00:00'),
 ('Jonas Berg',     'jonas@example.com',  'SE', 'Stockholm', '2026-03-14 10:30:00');

INSERT INTO categories (category_id, name, parent_id) VALUES
 (1, 'Electronics', NULL),
 (2, 'Computers',   1),
 (3, 'Laptops',     2),
 (4, 'Accessories', 2),
 (5, 'Audio',       1),
 (6, 'Home',        NULL),
 (7, 'Kitchen',     6),
 (8, 'Books',       NULL);

INSERT INTO products (sku, name, category_id, price, stock, attributes, discontinued) VALUES
 ('LAP-001', 'UltraBook 14',          3, 1299.00,  12, '{"brand":"Nimbus","ram_gb":16,"color":"silver"}', 0),
 ('LAP-002', 'ProBook 16',            3, 2199.00,   5, '{"brand":"Nimbus","ram_gb":32,"color":"grey"}',   false),
 ('LAP-003', 'StudentBook 13',        3,  649.00,   0, '{"brand":"Orbit","ram_gb":8}',                     true),
 ('ACC-001', 'Wireless Mouse',        4,   29.90, 150, '{"brand":"Orbit","wireless":true}',                false),
 ('ACC-002', 'Mechanical Keyboard',   4,   89.00,  60, '{"brand":"Keyz","layout":"ISO"}',                  false),
 ('ACC-003', 'USB-C Hub',             4,   45.50,  80, '{"brand":"Orbit","ports":7}',                      false),
 ('AUD-001', 'Noise-Cancelling Headphones', 5, 249.00, 25, '{"brand":"Sonora","wireless":true}',           false),
 ('AUD-002', 'Bluetooth Speaker',     5,   79.00,  40, '{"brand":"Sonora","wireless":true,"color":"red"}', 0),
 ('KIT-001', 'Espresso Machine',      7,  399.00,   8, '{"brand":"Caffè","bar":15}',                       false),
 ('KIT-002', 'Chef Knife',            7,   59.00,  30, '{"brand":"Edge"}',                                 false),
 ('KIT-003', 'Cast Iron Pan',         7,   45.00,  22, '{"brand":"Edge","diameter_cm":28}',                false),
 ('HOM-001', 'Desk Lamp',             6,   35.00,  50, '{"brand":"Lumo","color":"black"}',                 false),
 ('BOK-001', 'Learning SQL',          8,   39.99, 100, '{"pages":380,"language":"en"}',                    false),
 ('BOK-002', 'Database Internals',    8,   54.99,  45, '{"pages":370,"language":"en"}',                    false),
 ('BOK-003', 'Il Nome della Rosa',    8,   14.50,  20, '{"pages":512,"language":"it"}',                    false);

INSERT INTO orders (customer_id, status, ordered_at, shipped_at) VALUES
 (1, 'delivered', '2026-01-05 10:12:00', '2026-01-06 09:00:00'),
 (2, 'delivered', '2026-01-17 18:40:00', '2026-01-19 08:30:00'),
 (1, 'delivered', '2026-02-02 08:05:00', '2026-02-03 10:00:00'),
 (3, 'cancelled', '2026-02-14 20:00:00', NULL),
 (4, 'delivered', '2026-03-01 12:30:00', '2026-03-02 15:00:00'),
 (5, 'shipped',   '2026-03-22 09:15:00', '2026-03-24 11:20:00'),
 (2, 'delivered', '2026-04-10 15:45:00', '2026-04-11 09:10:00'),
 (6, 'delivered', '2026-04-28 11:00:00', '2026-04-30 08:00:00'),
 (7, 'paid',      '2026-05-15 22:10:00', NULL),
 (1, 'delivered', '2026-06-01 07:55:00', '2026-06-02 12:00:00'),
 (4, 'shipped',   '2026-06-18 13:25:00', '2026-06-20 09:00:00'),
 (3, 'delivered', '2026-07-07 17:30:00', '2026-07-08 10:45:00'),
 (9, 'pending',   '2026-08-03 10:00:00', NULL),
 (6, 'delivered', '2026-08-21 19:05:00', '2026-08-23 08:30:00'),
 (2, 'paid',      '2026-09-09 08:20:00', NULL),
 (5, 'delivered', '2026-10-12 14:00:00', '2026-10-13 16:00:00'),
 (7, 'cancelled', '2026-10-30 09:45:00', NULL),
 (1, 'pending',   '2026-11-20 21:30:00', NULL);

INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES
 (1, 1, 1, 1299.00), (1, 4, 1, 29.90),
 (2, 13, 2, 39.99), (2, 14, 1, 54.99),
 (3, 5, 1, 89.00), (3, 6, 2, 45.50),
 (4, 2, 1, 2199.00),
 (5, 7, 1, 249.00), (5, 15, 3, 14.50),
 (6, 9, 1, 399.00), (6, 10, 2, 59.00),
 (7, 1, 1, 1249.00), (7, 7, 1, 239.00), (7, 4, 2, 29.90),
 (8, 11, 1, 45.00), (8, 12, 2, 35.00),
 (9, 8, 1, 79.00),
 (10, 13, 1, 39.99),
 (11, 2, 1, 2199.00), (11, 5, 1, 89.00),
 (12, 3, 1, 649.00),
 (13, 9, 1, 399.00), (13, 11, 1, 45.00),
 (14, 14, 2, 54.99), (14, 13, 1, 39.99),
 (15, 6, 1, 45.50),
 (16, 7, 1, 249.00), (16, 8, 2, 79.00),
 (17, 12, 1, 35.00),
 (18, 1, 1, 1299.00), (18, 5, 1, 89.00);

INSERT INTO employees (employee_id, name, department, manager_id, salary, hired_on) VALUES
 (1,  'Sofia Conti',    'Management',  NULL, 150000, '2018-03-01'),
 (2,  'Marco Greco',    'Engineering', 1,    120000, '2019-06-15'),
 (3,  'Laura Ferri',    'Sales',       1,    105000, '2019-09-01'),
 (4,  'Paolo Ricci',    'Engineering', 2,     95000, '2020-01-20'),
 (5,  'Giulia Costa',   'Engineering', 2,     95000, '2021-04-12'),
 (6,  'Luca Romano',    'Engineering', 4,     72000, '2023-02-01'),
 (7,  'Anna Marino',    'Sales',       3,     68000, '2022-07-18'),
 (8,  'Matteo Galli',   'Sales',       3,     61000, '2024-03-04'),
 (9,  'Elena Bruno',    'Support',     1,     70000, '2020-11-30'),
 (10, 'Davide Moretti', 'Support',     9,     52000, '2025-01-13'),
 (11, 'Sara Lombardi',  'Support',     9,     52000, '2025-05-26'),
 (12, 'Nicola Fontana', 'Engineering', 4,     78000, '2022-09-05');
```

Remember that `PRAGMA foreign_keys = ON` applies only to the connection that runs it. Run it again in every new `sqlite3` session in which you want foreign keys enforced.

## 7. A look at the data

The category tree:

```sql
SELECT category_id, name, parent_id FROM categories ORDER BY category_id;
```

```text
 category_id |    name     | parent_id 
-------------+-------------+-----------
           1 | Electronics |    (null)
           2 | Computers   |         1
           3 | Laptops     |         2
           4 | Accessories |         2
           5 | Audio       |         1
           6 | Home        |    (null)
           7 | Kitchen     |         6
           8 | Books       |    (null)
(8 rows)
```

Products:

```sql
SELECT product_id, sku, name, price, stock FROM products ORDER BY product_id;
```

```text
 product_id |   sku   |            name             |  price  | stock 
------------+---------+-----------------------------+---------+-------
          1 | LAP-001 | UltraBook 14                | 1299.00 |    12
          2 | LAP-002 | ProBook 16                  | 2199.00 |     5
          3 | LAP-003 | StudentBook 13              |  649.00 |     0
          4 | ACC-001 | Wireless Mouse              |   29.90 |   150
          5 | ACC-002 | Mechanical Keyboard         |   89.00 |    60
          6 | ACC-003 | USB-C Hub                   |   45.50 |    80
          7 | AUD-001 | Noise-Cancelling Headphones |  249.00 |    25
          8 | AUD-002 | Bluetooth Speaker           |   79.00 |    40
          9 | KIT-001 | Espresso Machine            |  399.00 |     8
         10 | KIT-002 | Chef Knife                  |   59.00 |    30
         11 | KIT-003 | Cast Iron Pan               |   45.00 |    22
         12 | HOM-001 | Desk Lamp                   |   35.00 |    50
         13 | BOK-001 | Learning SQL                |   39.99 |   100
         14 | BOK-002 | Database Internals          |   54.99 |    45
         15 | BOK-003 | Il Nome della Rosa          |   14.50 |    20
(15 rows)
```

Orders per status:

```sql
SELECT status, count(*) FROM orders GROUP BY status ORDER BY 2 DESC, 1;
```

```text
  status   | count 
-----------+-------
 delivered |    10
 cancelled |     2
 paid      |     2
 pending   |     2
 shipped   |     2
(5 rows)
```

Orders per customer, including the customers who never ordered:

```sql
SELECT c.name, count(o.*) AS orders
FROM customers c LEFT JOIN orders o USING (customer_id)
GROUP BY c.customer_id
ORDER BY c.customer_id;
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
 Hugo Silva     |      0
 Ines García    |      1
 Jonas Berg     |      0
(10 rows)
```

The staff:

```sql
SELECT employee_id, name, department, manager_id, salary FROM employees ORDER BY employee_id;
```

```text
 employee_id |      name      | department  | manager_id |  salary   
-------------+----------------+-------------+------------+-----------
           1 | Sofia Conti    | Management  |     (null) | 150000.00
           2 | Marco Greco    | Engineering |          1 | 120000.00
           3 | Laura Ferri    | Sales       |          1 | 105000.00
           4 | Paolo Ricci    | Engineering |          2 |  95000.00
           5 | Giulia Costa   | Engineering |          2 |  95000.00
           6 | Luca Romano    | Engineering |          4 |  72000.00
           7 | Anna Marino    | Sales       |          3 |  68000.00
           8 | Matteo Galli   | Sales       |          3 |  61000.00
           9 | Elena Bruno    | Support     |          1 |  70000.00
          10 | Davide Moretti | Support     |          9 |  52000.00
          11 | Sara Lombardi  | Support     |          9 |  52000.00
          12 | Nicola Fontana | Engineering |          4 |  78000.00
(12 rows)
```

Next: [Fundamentals and SELECT](01-fundamentals-and-select.md).
