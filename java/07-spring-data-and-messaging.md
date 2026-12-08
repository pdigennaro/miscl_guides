# Spring Data and Messaging: JDBC, JPA, Transactions, Kafka and RabbitMQ

This guide covers the persistence and messaging side of a Spring Boot service: plain SQL with `JdbcClient`, JPA/Hibernate entities and their fetching behaviour, Spring Data JPA repositories, projections and paging, transaction semantics, schema migrations with Flyway, and database tests with Testcontainers. The second half covers asynchronous messaging: Kafka with Spring for Apache Kafka (producers, consumers, retries, dead-letter topics), JMS and RabbitMQ with Spring AMQP, and the transactional outbox pattern that ties the database and the broker together.
It uses the **orders service** (`com.example.orders`) from the rest of the series and assumes the Spring container and Boot basics from [Spring core and Boot](05-spring-core-and-boot.md) and the REST layer from [Spring web and security](06-spring-web-and-security.md). Integration routing with Camel is in [Apache Camel](08-apache-camel.md); saga and cross-service data patterns are in [Microservices and Spring Cloud](09-microservices-spring-cloud.md).

> **Versions are a snapshot (December 2026):** Java 25 LTS, Spring Boot 4.x (4.2.0 latest), Spring Framework 7.x (7.1.0), Jackson 3, Spring Data 2025.x (Spring Data JPA 4.x), Hibernate ORM 7.x (Jakarta Persistence 3.2), Spring for Apache Kafka 4.x (4.2.0), Spring AMQP 4.x, Flyway 11.x, Testcontainers 2.x. Check the release notes of each project before copying version-specific details.

## Table of Contents

1. [Choosing a data access approach](#1-choosing-a-data-access-approach)
2. [Setup: dependencies, DataSource and connection pool](#2-setup-dependencies-datasource-and-connection-pool)
3. [Plain SQL with JdbcClient](#3-plain-sql-with-jdbcclient)
4. [JPA and Hibernate fundamentals](#4-jpa-and-hibernate-fundamentals)
5. [Relationships and fetching](#5-relationships-and-fetching)
6. [Spring Data JPA repositories](#6-spring-data-jpa-repositories)
7. [Projections, paging and sorting](#7-projections-paging-and-sorting)
8. [Transactions](#8-transactions)
9. [Schema migrations with Flyway (and Liquibase)](#9-schema-migrations-with-flyway-and-liquibase)
10. [Testing the data layer](#10-testing-the-data-layer)
11. [Messaging concepts and choosing a broker](#11-messaging-concepts-and-choosing-a-broker)
12. [Kafka with Spring: producers and consumers](#12-kafka-with-spring-producers-and-consumers)
13. [Kafka error handling, retries and dead-letter topics](#13-kafka-error-handling-retries-and-dead-letter-topics)
14. [JMS and RabbitMQ](#14-jms-and-rabbitmq)
15. [The transactional outbox pattern](#15-the-transactional-outbox-pattern)
16. [Testing messaging](#16-testing-messaging)
17. [Legacy you will still see](#17-legacy-you-will-still-see)
18. [Best practices](#18-best-practices)
19. [Common pitfalls](#19-common-pitfalls)
20. [Cheat sheet](#20-cheat-sheet)
21. [Official references](#21-official-references)

---

## 1. Choosing a data access approach

Java has several layers of database access, each built on the one below:

| Layer | What it is | You write | It gives you |
|---|---|---|---|
| JDBC (`java.sql`) | The JDK's driver API | Connections, statements, result sets, `try`/`finally` | Full control, lots of boilerplate |
| Spring JDBC (`JdbcClient`, `JdbcTemplate`) | Thin wrapper over JDBC | SQL and row mappers | Resource handling, exception translation, transactions |
| Spring Data JDBC | Aggregate-oriented repositories over JDBC | Entities + repository interfaces | CRUD without an ORM session, no lazy loading |
| JPA (Hibernate) | Object-relational mapper | Annotated entities, JPQL | Change tracking, relationships, caching, lazy loading |
| Spring Data JPA | Repository abstraction over JPA | Repository interfaces | Derived queries, paging, projections, auditing |
| jOOQ (third party) | Type-safe SQL DSL generated from the schema | Java code that reads like SQL | Compile-checked SQL |

### Which to use

| Situation | Recommended |
|---|---|
| Typical CRUD service with a rich domain model and relationships | **Spring Data JPA** |
| Reporting, complex SQL, bulk operations, database-specific features | **`JdbcClient`** (alongside JPA if needed) |
| You want repositories but no persistence context, proxies or lazy loading | **Spring Data JDBC** |
| Complex dynamic SQL with compile-time safety | **jOOQ** |
| Very small service, a handful of queries | **`JdbcClient`** only |
| Reactive stack end to end (WebFlux) | Spring Data R2DBC (out of scope here; see [Spring web](06-spring-web-and-security.md)) |

Mixing is normal: many services use Spring Data JPA for the write model and `JdbcClient` for read-heavy queries. Both participate in the same Spring-managed transaction when they share a `DataSource`.

### Why JPA is both popular and risky

JPA removes most mapping code, but it hides the SQL. The majority of production problems with JPA are about *what SQL runs and when*: N+1 selects, lazy loading outside a transaction, unexpected updates from dirty checking, and huge persistence contexts in batch jobs. Sections 4, 5 and 8 focus on those mechanics. Turn on SQL logging in development (section 2) and read what Hibernate generates.

---

## 2. Setup: dependencies, DataSource and connection pool

### Dependencies

Spring Boot 4 split auto-configuration into smaller modules, and several technologies that used to be "just add the library" now have their own starter (for example Flyway and Kafka). The starters below are the ones to reach for; build-tool details are in [Build tools](03-build-tools-maven-gradle.md).

```kotlin
// build.gradle.kts
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")   // JPA + Hibernate + HikariCP + Spring JDBC
    implementation("org.springframework.boot:spring-boot-starter-flyway")     // Boot 4: Flyway has its own starter
    runtimeOnly("org.flywaydb:flyway-database-postgresql")                    // Flyway's PostgreSQL support module
    runtimeOnly("org.postgresql:postgresql")

    implementation("org.springframework.boot:spring-boot-starter-kafka")      // Boot 4; on Boot 3 add spring-kafka directly
    implementation("org.springframework.boot:spring-boot-starter-amqp")       // RabbitMQ

    testImplementation("org.springframework.boot:spring-boot-starter-data-jpa-test") // @DataJpaTest; pulls in spring-boot-starter-test
    testImplementation("org.springframework.boot:spring-boot-testcontainers")
    testImplementation("org.testcontainers:testcontainers-junit-jupiter")
    testImplementation("org.testcontainers:testcontainers-postgresql")
    testImplementation("org.testcontainers:testcontainers-kafka")
}
```

```xml
<!-- Maven equivalent (versions managed by the Spring Boot parent/BOM) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-flyway</artifactId>
</dependency>
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

> **Version note.** Testcontainers 2.x renamed its modules with a `testcontainers-` prefix (`testcontainers-postgresql`, `testcontainers-kafka`); on 1.x they are `org.testcontainers:postgresql`, `org.testcontainers:kafka`, `org.testcontainers:junit-jupiter`. Spring Boot 4 also gives each technology starter a test companion (for example `spring-boot-starter-data-jpa-test` next to `spring-boot-starter-data-jpa`, which brings the `@DataJpaTest` slice); test starters are named `spring-boot-starter-<technology>-test` and pull in `spring-boot-starter-test`. Flyway, Liquibase and Kafka have their own Boot 4 starters (`spring-boot-starter-flyway`, `spring-boot-starter-liquibase`, `spring-boot-starter-kafka`), each with a `-test` variant.

### DataSource configuration

Spring Boot creates a `DataSource` (HikariCP by default) from `spring.datasource.*`:

```yaml
# application.yml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/orders
    username: orders
    password: ${DB_PASSWORD}          # never commit secrets; inject from env/secret store
    hikari:
      maximum-pool-size: 10           # start small; more connections rarely means more throughput
      minimum-idle: 2
      connection-timeout: 3s          # how long a thread waits for a free connection
      max-lifetime: 30m               # below any DB/firewall idle cutoff
      pool-name: orders-pool
  jpa:
    open-in-view: false               # see section 5; disable explicitly
    hibernate:
      ddl-auto: validate              # Flyway owns the schema; Hibernate only checks it
    properties:
      hibernate:
        jdbc.batch_size: 50
        order_inserts: true
        order_updates: true
        default_batch_fetch_size: 32  # mitigates N+1 on lazy collections
```

### Connection pool sizing

A pool larger than the database can serve concurrently only queues work inside the database instead of the application. A common starting point is "a small multiple of the database's CPU cores", shared across *all* instances of the service: 10 instances x 10 connections = 100 connections on the server. With virtual threads (see [Concurrency and JVM](02-concurrency-and-jvm.md)) you can run thousands of concurrent requests, but the pool still caps concurrent database work; that is a feature, not a bug.

### Seeing the SQL

```yaml
logging:
  level:
    org.hibernate.SQL: debug                       # statements
    org.hibernate.orm.jdbc.bind: trace             # bound parameter values (Hibernate 6+)
    org.springframework.jdbc.core: debug           # JdbcClient / JdbcTemplate
    org.springframework.transaction: debug         # transaction begin/commit/rollback
    org.springframework.orm.jpa.JpaTransactionManager: debug
```

`spring.jpa.show-sql=true` prints to stdout without parameters or formatting; prefer the logger categories above. For production diagnostics, use Hibernate statistics (`hibernate.generate_statistics=true`) only temporarily, or a datasource proxy such as datasource-micrometer for metrics.

### `ddl-auto` values

| Value | Behaviour | Use for |
|---|---|---|
| `none` | Do nothing | Production when migrations run elsewhere |
| `validate` | Check entities against the schema, fail on mismatch | **Production with Flyway/Liquibase** |
| `update` | Try to alter the schema to match entities | Throwaway prototypes only; never production |
| `create` | Drop and create at startup | Demos |
| `create-drop` | Create at startup, drop at shutdown | Embedded-database tests (Boot's default for embedded DBs) |

---

## 3. Plain SQL with JdbcClient

`JdbcClient` (Spring Framework 6.1+) is a fluent API over `JdbcTemplate` and `NamedParameterJdbcTemplate`. Spring Boot auto-configures one whenever a `DataSource` exists. It handles connections, statements and result sets, translates `SQLException` into Spring's `DataAccessException` hierarchy, and joins the current Spring transaction.

### Basic queries

```java
package com.example.orders.query;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.List;
import java.util.Optional;
import java.util.UUID;

import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Repository;

@Repository
public class OrderQueries {

    private final JdbcClient jdbc;

    public OrderQueries(JdbcClient jdbc) {
        this.jdbc = jdbc;
    }

    // Single row: map columns to a record by constructor (column names -> component names, snake_case ok)
    public Optional<OrderSummary> findSummary(UUID id) {
        return jdbc.sql("""
                SELECT id, customer_id, status, total, created_at
                FROM orders
                WHERE id = :id
                """)
            .param("id", id)
            .query(OrderSummary.class)
            .optional();
    }

    // Many rows with an explicit RowMapper (full control over mapping)
    public List<OrderSummary> findByCustomer(UUID customerId, int limit) {
        return jdbc.sql("""
                SELECT id, customer_id, status, total, created_at
                FROM orders
                WHERE customer_id = :customerId
                ORDER BY created_at DESC
                LIMIT :limit
                """)
            .param("customerId", customerId)
            .param("limit", limit)
            .query((rs, rowNum) -> new OrderSummary(
                rs.getObject("id", UUID.class),
                rs.getObject("customer_id", UUID.class),
                rs.getString("status"),
                rs.getBigDecimal("total"),
                rs.getTimestamp("created_at").toInstant()))
            .list();
    }

    // Scalar result
    public long countByStatus(String status) {
        return jdbc.sql("SELECT count(*) FROM orders WHERE status = ?")
            .param(status)                 // positional parameter
            .query(Long.class)
            .single();
    }

    public record OrderSummary(UUID id, UUID customerId, String status,
                               BigDecimal total, Instant createdAt) {}
}
```

### Updates, generated keys and batch

```java
// Insert/update/delete return the affected row count
int updated = jdbc.sql("UPDATE orders SET status = :status WHERE id = :id AND status = 'NEW'")
    .param("status", "PAID")
    .param("id", orderId)
    .update();
if (updated == 0) {
    throw new IllegalStateException("Order " + orderId + " is not NEW");
}

// Generated keys (for identity columns)
KeyHolder keys = new GeneratedKeyHolder();
jdbc.sql("INSERT INTO customers(name, email) VALUES (:name, :email)")
    .param("name", "Ada")
    .param("email", "ada@example.com")
    .update(keys, "id");
long customerId = keys.getKeyAs(Long.class);

// Bind all properties of a record/bean as named parameters
jdbc.sql("INSERT INTO order_items(order_id, sku, quantity, unit_price) VALUES (:orderId, :sku, :quantity, :unitPrice)")
    .paramSource(new ItemRow(orderId, "SKU-1", 2, new BigDecimal("9.90")))
    .update();
```

`JdbcClient` has no batch method; for batches use `JdbcTemplate.batchUpdate` or `NamedParameterJdbcTemplate.batchUpdate` (both auto-configured):

```java
@Repository
class OrderItemBatchWriter {

    private final NamedParameterJdbcTemplate template;

    OrderItemBatchWriter(NamedParameterJdbcTemplate template) {
        this.template = template;
    }

    void insertAll(List<ItemRow> rows) {
        SqlParameterSource[] batch = SqlParameterSourceUtils.createBatch(rows.toArray());
        template.batchUpdate("""
            INSERT INTO order_items(order_id, sku, quantity, unit_price)
            VALUES (:orderId, :sku, :quantity, :unitPrice)
            """, batch);
    }
}
```

Add `reWriteBatchedInserts=true` to the PostgreSQL JDBC URL to let the driver rewrite batches into multi-row inserts.

### Exception translation

Spring maps vendor error codes to a portable hierarchy, so you can catch meaningful exceptions without parsing `SQLState`:

| Exception | Typical cause |
|---|---|
| `DuplicateKeyException` | Unique constraint violation |
| `DataIntegrityViolationException` | Constraint (FK, NOT NULL, check) violated |
| `EmptyResultDataAccessException` | `.single()` found no row |
| `IncorrectResultSizeDataAccessException` | `.single()` found more than one row |
| `CannotAcquireLockException`, `PessimisticLockingFailureException` | Lock timeout, deadlock |
| `QueryTimeoutException` | Statement timeout |
| `OptimisticLockingFailureException` | Version conflict (JPA `@Version` or Spring Data) |
| `TransientDataAccessException` (parent) | Retrying might succeed |

```java
try {
    jdbc.sql("INSERT INTO customers(email) VALUES (:email)").param("email", email).update();
} catch (DuplicateKeyException e) {
    throw new EmailAlreadyRegistered(email);
}
```

### When `JdbcClient` beats JPA

- Read models and reports with joins, aggregates, window functions or CTEs.
- Bulk `UPDATE`/`DELETE` affecting many rows (JPA would load each entity).
- Database-specific features: `INSERT ... ON CONFLICT`, `FOR UPDATE SKIP LOCKED`, JSONB operators.
- Keyset pagination with composite cursors.

If you run `JdbcClient` writes and JPA in the same transaction, call `entityManager.flush()` before the SQL so pending JPA changes are visible to it, and be aware that the persistence context does not see rows changed behind its back (`entityManager.clear()` or `refresh` if you then read through JPA).

---

## 4. JPA and Hibernate fundamentals

Jakarta Persistence (JPA) is the specification; Hibernate ORM is the implementation Spring Boot uses. Package names are `jakarta.persistence.*` (the old `javax.persistence` is covered in [Legacy](#17-legacy-you-will-still-see)). The full Jakarta EE view of JPA is in [Jakarta EE and Quarkus](10-jakarta-ee-and-quarkus.md).

### The orders entities

```java
package com.example.orders.domain;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.UUID;

import jakarta.persistence.*;

@Entity
@Table(name = "orders", indexes = @Index(name = "ix_orders_customer", columnList = "customer_id"))
public class Order {

    @Id
    private UUID id;                                   // assigned by the application (see "Identifiers")

    @Column(name = "customer_id", nullable = false)
    private UUID customerId;

    @Enumerated(EnumType.STRING)                        // never ORDINAL: reordering the enum corrupts data
    @Column(nullable = false, length = 20)
    private OrderStatus status;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    @OrderColumn(name = "line_no")
    private List<OrderItem> items = new ArrayList<>();

    @Column(nullable = false, precision = 12, scale = 2)
    private BigDecimal total = BigDecimal.ZERO;

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;

    @Version                                            // optimistic locking
    private long version;

    protected Order() {}                                // JPA needs a no-arg constructor; keep it non-public

    public static Order place(UUID customerId) {
        Order order = new Order();
        order.id = UUID.randomUUID();
        order.customerId = customerId;
        order.status = OrderStatus.NEW;
        order.createdAt = Instant.now();
        return order;
    }

    // Domain methods keep both sides of the association consistent and maintain invariants
    public void addItem(String sku, int quantity, BigDecimal unitPrice) {
        if (status != OrderStatus.NEW) {
            throw new IllegalStateException("Cannot modify a " + status + " order");
        }
        OrderItem item = new OrderItem(this, sku, quantity, unitPrice);
        items.add(item);
        total = total.add(item.lineTotal());
    }

    public void markPaid() {
        if (status != OrderStatus.NEW) {
            throw new IllegalStateException("Only NEW orders can be paid, was " + status);
        }
        status = OrderStatus.PAID;                      // no save() needed: dirty checking flushes this
    }

    public UUID getId() { return id; }
    public UUID getCustomerId() { return customerId; }
    public OrderStatus getStatus() { return status; }
    public List<OrderItem> getItems() { return Collections.unmodifiableList(items); }
    public BigDecimal getTotal() { return total; }
    public Instant getCreatedAt() { return createdAt; }

    // equals/hashCode on the identifier only, and only because it is assigned at construction
    @Override public boolean equals(Object o) { return o instanceof Order other && id.equals(other.id); }
    @Override public int hashCode() { return id.hashCode(); }
}
```

```java
@Entity
@Table(name = "order_items")
public class OrderItem {

    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "order_items_seq")
    @SequenceGenerator(name = "order_items_seq", sequenceName = "order_items_seq", allocationSize = 50)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false) // always LAZY on to-one; default is EAGER
    @JoinColumn(name = "order_id")
    private Order order;

    @Column(nullable = false, length = 64)
    private String sku;

    private int quantity;

    @Column(name = "unit_price", nullable = false, precision = 12, scale = 2)
    private BigDecimal unitPrice;

    protected OrderItem() {}

    OrderItem(Order order, String sku, int quantity, BigDecimal unitPrice) {
        this.order = order;
        this.sku = sku;
        this.quantity = quantity;
        this.unitPrice = unitPrice;
    }

    BigDecimal lineTotal() { return unitPrice.multiply(BigDecimal.valueOf(quantity)); }

    public String getSku() { return sku; }
    public int getQuantity() { return quantity; }
    public BigDecimal getUnitPrice() { return unitPrice; }
}
```

```java
public enum OrderStatus { NEW, PAID, SHIPPED, CANCELLED }
```

### Why entities are classes, not records

JPA entities must be mutable, have a no-arg constructor, and must not be `final` (Hibernate creates proxy subclasses for lazy loading). Records satisfy none of that. Use records for DTOs, projections (section 7), `@Embeddable` value objects (Hibernate 6.2+ supports records as embeddables) and query results. Lombok's `@Data` on entities is a known trap (generated `equals`/`hashCode`/`toString` touch lazy associations); see [Testing, logging and libraries](04-testing-logging-libraries.md) for Lombok guidance.

### Entity lifecycle and the persistence context

The persistence context (an `EntityManager`, which wraps a Hibernate `Session`) is a first-level cache and a unit of work. In Spring it is bound to the current transaction.

| State | Meaning | How you get there |
|---|---|---|
| Transient (new) | Plain object, unknown to JPA | `new Order()` |
| Managed | Tracked by the persistence context; changes are flushed automatically | `persist`, `find`, query results, `merge` return value |
| Detached | Was managed, the context closed or cleared | Transaction ended, `detach`, `clear`, serialization |
| Removed | Scheduled for deletion at flush | `remove` |

Consequences you must internalise:

1. **Dirty checking.** Changing a managed entity inside a transaction is enough; Hibernate compares it with its snapshot at flush and issues an `UPDATE`. Calling `save()` on a managed entity is redundant.
2. **Identity guarantee.** Within one persistence context, `find(Order.class, id)` twice returns the *same* Java object and the second call does not hit the database.
3. **Write-behind.** SQL is not executed at `persist` time. It runs at flush: before commit, before a JPQL/native query that touches affected tables (`FlushModeType.AUTO`), or on explicit `flush()`. Constraint violations therefore often surface at commit, far from the line that caused them.
4. **Memory.** Every loaded entity stays in the context until it ends. A batch job that loads 1 million rows in one transaction will run out of memory; flush and clear in chunks (section 8).

### `persist` vs `merge` and Spring Data's `save`

```java
em.persist(order);            // transient -> managed; the same instance becomes managed
Order managed = em.merge(dto); // copies state onto a managed instance and returns THAT instance
```

Spring Data's `save(entity)` calls `persist` if `isNew(entity)` is true, otherwise `merge`. `isNew` checks whether the `@Id` is `null` (or a primitive zero), or the `@Version` field is `null`. With **application-assigned IDs** (like `Order.id` above) the ID is never null, so `save` calls `merge`, which first runs a `SELECT` to check existence. Fixes:

- Use a nullable wrapper `@Version Long version` so a null version marks a new entity, or
- Implement `Persistable<UUID>` with an `isNew()` flag, or
- Use `EntityManager.persist` directly for creates.

### Identifiers

| Strategy | How | Notes |
|---|---|---|
| `GenerationType.SEQUENCE` | DB sequence, allocated in blocks (`allocationSize`) | **Best for PostgreSQL/Oracle**; allows JDBC batch inserts |
| `GenerationType.IDENTITY` | Auto-increment column | Simple; disables insert batching (ID needed immediately) |
| `GenerationType.UUID` | Hibernate generates a UUID | Standard since JPA 3.1 |
| Application-assigned UUID | `UUID.randomUUID()` in the constructor | ID known before persist; stable `equals`/`hashCode`; see `isNew` above |
| `GenerationType.AUTO` | Provider decides | Avoid; behaviour varies by dialect and version |

For time-ordered UUIDs (better index locality than random v4), Hibernate offers `@UuidGenerator(style = UuidGenerator.Style.TIME)`; Hibernate 7 also supports RFC 9562 version 7 UUIDs via `@UuidGenerator(style = UuidGenerator.Style.VERSION_7)` (and `VERSION_6`). `TIME` is a version 1 style UUID and synchronizes on a counter; for new tables prefer `VERSION_7`.

### `equals` and `hashCode`

Entities live in `Set`s and are compared across contexts, so these matter:

- **Assigned or natural ID:** base both on that ID (as above).
- **Generated ID:** the ID is null until flush. Use `getClass()`-aware equality on the ID when non-null, and a constant `hashCode()` (e.g. `getClass().hashCode()`), so the hash does not change after persist.
- Never include lazy associations or mutable business fields.

### Embeddables and value objects

```java
@Embeddable
public record Money(
    @Column(name = "amount", precision = 12, scale = 2) BigDecimal amount,
    @Column(name = "currency", length = 3) String currency) {}

@Entity
class Invoice {
    @Id UUID id;
    @Embedded Money total;     // columns amount, currency in the invoices table
}
```

### Attribute converters and JSON

```java
@Converter(autoApply = true)
public class SkuConverter implements AttributeConverter<Sku, String> {
    @Override public String convertToDatabaseColumn(Sku sku) { return sku == null ? null : sku.value(); }
    @Override public Sku convertToEntityAttribute(String s) { return s == null ? null : new Sku(s); }
}
```

Hibernate 6+ maps JSON columns natively:

```java
@JdbcTypeCode(SqlTypes.JSON)          // org.hibernate.annotations.JdbcTypeCode, org.hibernate.type.SqlTypes
@Column(columnDefinition = "jsonb")
private Map<String, String> attributes;
```

### Auditing

Spring Data fills audit fields when you enable it:

```java
@Configuration
@EnableJpaAuditing
class JpaConfig {}

@Entity
@EntityListeners(AuditingEntityListener.class)
class Customer {
    @Id UUID id;
    @CreatedDate Instant createdAt;
    @LastModifiedDate Instant updatedAt;
    @CreatedBy String createdBy;   // needs an AuditorAware<String> bean (e.g. from the SecurityContext)
}
```

### Using `EntityManager` directly

Repositories cover most needs, but inject the `EntityManager` when you need `persist`, `flush`, `clear`, `getReference`, or the Hibernate `Session`:

```java
@Repository
class OrderWriter {

    @PersistenceContext                  // injects a transaction-bound proxy; safe in singletons
    private EntityManager em;

    @Transactional
    void create(Order order) {
        em.persist(order);
    }

    @Transactional
    void attachItemToExisting(UUID orderId) {
        Order ref = em.getReference(Order.class, orderId);  // proxy, no SELECT until a non-id field is used
        // useful for setting a @ManyToOne without loading the parent
    }
}
```

Constructor injection of `EntityManager` also works in Spring (it injects the same shared proxy).

---

## 5. Relationships and fetching

### Mapping relationships

| Relationship | Owning side (has the FK) | Inverse side | Default fetch |
|---|---|---|---|
| `@ManyToOne` | Always the owner | n/a | **EAGER** (override to LAZY) |
| `@OneToMany` | Inverse, via `mappedBy` (recommended) | `@OneToMany(mappedBy = "order")` | LAZY |
| `@OneToOne` | Side with `@JoinColumn` | `mappedBy` | **EAGER** (override to LAZY) |
| `@ManyToMany` | Side with `@JoinTable` | `mappedBy` | LAZY |

Rules that save pain:

- **Prefer bidirectional `@OneToMany(mappedBy)` + `@ManyToOne`**. A unidirectional `@OneToMany` without `@JoinColumn` creates a join table and extra statements.
- **Set every `@ManyToOne` and `@OneToOne` to `FetchType.LAZY`.** EAGER cannot be undone per query and causes extra selects everywhere.
- **Only the owning side is persisted.** Adding an item to `order.items` without setting `item.order` stores nothing. Use helper methods (like `addItem`) that set both sides.
- **Cascade from aggregate root to its parts** (`Order` -> `OrderItem`), not between independent aggregates (`Order` -> `Customer`).
- **`orphanRemoval = true`** deletes children removed from the collection; use it for owned parts.
- **Avoid `@ManyToMany` for anything with attributes** (quantity, timestamps): model the join table as its own entity with two `@ManyToOne`s.
- **Use `Set` for `@ManyToMany`** collections; Hibernate deletes and reinserts all rows when modifying a `List`-typed many-to-many bag.

### Cascade types

| Cascade | Propagates |
|---|---|
| `PERSIST` | `persist` of parent persists new children |
| `MERGE` | `merge` of parent merges children |
| `REMOVE` | `remove` of parent removes children (one by one; consider `ON DELETE CASCADE` in the DB for large sets) |
| `REFRESH`, `DETACH` | Those operations |
| `ALL` | Everything above |

### Lazy loading and `LazyInitializationException`

A lazy association is a proxy (to-one) or a persistent collection wrapper (to-many). Touching it runs a query, which needs an open persistence context. Outside a transaction you get:

```
org.hibernate.LazyInitializationException: failed to lazily initialize a collection of role:
com.example.orders.domain.Order.items: could not initialize proxy - no Session
```

The wrong fixes are `FetchType.EAGER`, `hibernate.enable_lazy_load_no_trans=true`, and relying on Open Session in View. The right fix is to **load what the use case needs inside the transaction**, with a fetch join or entity graph, and map to a DTO before returning.

### Open Session in View (OSIV)

Spring Boot enables `spring.jpa.open-in-view=true` by default and logs a warning at startup. OSIV keeps the persistence context open for the whole web request, so lazy loading "works" in controllers and Jackson serialization. Costs:

- A database connection can be held for the entire request, including slow downstream HTTP calls and view rendering.
- Lazy loads in serialization produce N+1 queries that nobody sees in the service code.
- Each lazy load runs in auto-commit mode outside the service's transaction.

Set `spring.jpa.open-in-view: false` in every new service and fetch explicitly.

### The N+1 problem

```java
List<Order> orders = orderRepository.findByCustomerId(customerId);   // 1 query
for (Order o : orders) {
    o.getItems().size();                                             // +1 query per order
}
```

With 200 orders that is 201 round trips. Detection: SQL logging in development, Hibernate statistics, or a test that asserts statement counts. Fixes, in order of preference:

| Fix | How | Trade-off |
|---|---|---|
| DTO projection | Select exactly the columns the use case needs (section 7) | Best for read-only views |
| Fetch join | `JOIN FETCH` in JPQL | One query; beware row multiplication and paging |
| Entity graph | `@EntityGraph(attributePaths = "items")` on a repository method | Declarative fetch join |
| Batch fetching | `hibernate.default_batch_fetch_size` or `@BatchSize(size = 32)` | Turns N queries into N/32 `IN (...)` queries; zero code changes |
| `@Fetch(FetchMode.SUBSELECT)` | Hibernate loads all collections for the parent query in one subselect | Hibernate-specific |

### Fetch joins

```java
public interface OrderRepository extends JpaRepository<Order, UUID> {

    @Query("""
        select distinct o from Order o
        left join fetch o.items
        where o.customerId = :customerId
        """)
    List<Order> findWithItemsByCustomerId(UUID customerId);
}
```

Since Hibernate 6, duplicate parent rows from a collection fetch join are de-duplicated automatically; `distinct` is harmless and documents intent. Limits:

- **Fetch join + pagination on a collection**: Hibernate cannot apply `LIMIT` in SQL (it would cut children), so it loads everything and paginates in memory, logging `HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory`. Paginate IDs first, then fetch join by ID list (example in section 7), or use batch fetching.
- **Two collection fetch joins** in one query produce a Cartesian product (and `MultipleBagFetchException` when both are `List` bags). Fetch one collection per query, or rely on batch fetching for the second.

### Entity graphs

```java
@EntityGraph(attributePaths = {"items"})
Optional<Order> findWithItemsById(UUID id);

// Named graph declared on the entity
@NamedEntityGraph(name = "Order.items", attributeNodes = @NamedAttributeNode("items"))
@Entity class Order { /* ... */ }

@EntityGraph("Order.items")
List<Order> findByStatus(OrderStatus status);
```

### Locking

Optimistic locking with `@Version` is the default choice: no locks held, conflicts detected at flush:

```sql
UPDATE orders SET status = ?, version = 4 WHERE id = ? AND version = 3
-- 0 rows updated -> ObjectOptimisticLockingFailureException
```

Handle the conflict by retrying the whole transaction (re-read, re-apply), or by returning `409 Conflict` to the client (see ProblemDetail handling in [Spring web](06-spring-web-and-security.md)).

Pessimistic locking when contention is high and retries are expensive:

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)                    // SELECT ... FOR UPDATE
@QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "3000"))
Optional<Order> findForUpdateById(UUID id);
```

Pessimistic locks are held until the transaction ends, so keep those transactions short.

### Second-level and query caches

The first-level cache (persistence context) is per transaction. The optional second-level cache (JCache/Ehcache, Infinispan) is shared across transactions for `@Cache`-annotated entities. It helps for read-mostly reference data (countries, product catalog) and hurts for frequently updated or multi-instance-written data. Start without it; add Spring's `@Cacheable` on service methods or a dedicated cache when profiling shows a need.

---

## 6. Spring Data JPA repositories

Spring Data generates repository implementations at startup from interfaces. Spring Boot enables JPA repositories automatically for packages under the `@SpringBootApplication` class.

### Repository hierarchy

| Interface | Adds |
|---|---|
| `Repository<T, ID>` | Marker only; declare just the methods you want |
| `CrudRepository<T, ID>` / `ListCrudRepository<T, ID>` | `save`, `findById`, `findAll`, `delete`, `count`, `existsById` (`List` instead of `Iterable` in the `List` variant) |
| `PagingAndSortingRepository<T, ID>` / `ListPagingAndSortingRepository` | `findAll(Sort)`, `findAll(Pageable)` |
| `JpaRepository<T, ID>` | All of the above plus `flush`, `saveAndFlush`, `deleteAllInBatch`, `getReferenceById` |
| `JpaSpecificationExecutor<T>` | Dynamic criteria via `Specification<T>` |
| `QueryByExampleExecutor<T>` | Query by example probe objects |

Exposing all of `JpaRepository` lets any caller delete everything. For aggregate roots, consider extending `Repository<T, ID>` and declaring only the operations the domain needs.

### The orders repository

```java
package com.example.orders.domain;

import java.time.Instant;
import java.util.List;
import java.util.Optional;
import java.util.UUID;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.*;
import org.springframework.data.repository.query.Param;

public interface OrderRepository extends JpaRepository<Order, UUID>, JpaSpecificationExecutor<Order> {

    // Derived queries: parsed from the method name at startup (typos fail fast)
    List<Order> findByCustomerIdOrderByCreatedAtDesc(UUID customerId);
    Page<Order> findByStatus(OrderStatus status, Pageable pageable);
    long countByStatus(OrderStatus status);
    boolean existsByCustomerIdAndStatus(UUID customerId, OrderStatus status);
    List<Order> findTop10ByStatusAndCreatedAtBefore(OrderStatus status, Instant before);

    // JPQL with named parameters (parameter names are available because Boot compiles with -parameters)
    @Query("select o from Order o where o.status = :status and o.total >= :min")
    List<Order> findLargeOrders(OrderStatus status, java.math.BigDecimal min);

    // Fetch the aggregate with its items for a single use case
    @EntityGraph(attributePaths = "items")
    Optional<Order> findWithItemsById(UUID id);

    // Native SQL when JPQL cannot express it
    @Query(value = """
        select * from orders
        where status = 'NEW' and created_at < now() - interval '1 day'
        for update skip locked
        limit :batch
        """, nativeQuery = true)
    List<Order> lockStaleNewOrders(@Param("batch") int batch);

    // Bulk update: bypasses the persistence context
    @Modifying(clearAutomatically = true, flushAutomatically = true)
    @Query("update Order o set o.status = 'CANCELLED' where o.status = 'NEW' and o.createdAt < :cutoff")
    int cancelStale(Instant cutoff);
}
```

### Derived query keywords

| Keyword | Example | JPQL fragment |
|---|---|---|
| `And`, `Or` | `findByStatusAndCustomerId` | `status = ?1 and customerId = ?2` |
| `Between` | `findByCreatedAtBetween` | `createdAt between ?1 and ?2` |
| `LessThan`, `GreaterThanEqual` | `findByTotalGreaterThanEqual` | `total >= ?1` |
| `Before`, `After` | `findByCreatedAtAfter` | `createdAt > ?1` |
| `IsNull`, `IsNotNull` | `findByShippedAtIsNull` | `shippedAt is null` |
| `In`, `NotIn` | `findByStatusIn(Collection<OrderStatus>)` | `status in ?1` |
| `Like`, `Containing`, `StartingWith` | `findBySkuStartingWith` | `sku like ?1%` |
| `IgnoreCase` | `findByEmailIgnoreCase` | `upper(email) = upper(?1)` |
| `OrderBy...Desc` | `findByStatusOrderByCreatedAtDesc` | `order by createdAt desc` |
| `Top`/`First` | `findFirst5ByOrderByTotalDesc` | `limit 5` |
| `Distinct` | `findDistinctByCustomerId` | `select distinct` |
| Nested property | `findByItemsSku` | join on `items`, `items.sku = ?1` |

Derived names beyond two or three conditions become unreadable; switch to `@Query` or a `Specification`.

### Return types

`List<T>`, `Optional<T>` (single result, empty if none), `T` (null if none; prefer `Optional`), `Stream<T>` (must be consumed inside a transaction and closed with try-with-resources), `Page<T>`, `Slice<T>`, `Window<T>` (scrolling), projections (section 7). A method that returns a single entity but matches several rows throws `IncorrectResultSizeDataAccessException`.

### `@Modifying` queries

Bulk JPQL `update`/`delete` run directly in the database and skip:

- Entity lifecycle callbacks and cascades.
- `@Version` increments (unless you set them in the query).
- The persistence context: entities already loaded keep stale values. `clearAutomatically = true` clears the context after the update; `flushAutomatically = true` flushes pending changes before it.

They must run inside a writable transaction. Built-in CRUD methods inherit transaction settings from `SimpleJpaRepository` (read-only for reads, writable for `save`/`delete`), but query methods you declare yourself get no transaction configuration by default. Call `@Modifying` methods from a `@Transactional` service method, or annotate the repository method with `@Transactional`.

### Specifications for dynamic filters

Use a `Specification` when the filter combination is decided at runtime (search screens):

```java
public final class OrderSpecs {

    private OrderSpecs() {}

    public static Specification<Order> hasStatus(OrderStatus status) {
        return (root, query, cb) -> cb.equal(root.get("status"), status);
    }

    public static Specification<Order> forCustomer(UUID customerId) {
        return (root, query, cb) -> cb.equal(root.get("customerId"), customerId);
    }

    public static Specification<Order> totalAtLeast(BigDecimal min) {
        return (root, query, cb) -> cb.greaterThanOrEqualTo(root.get("total"), min);
    }
}

// Service: combine only the filters the caller supplied
Specification<Order> spec = Specification.unrestricted();          // Spring Data JPA 4: "match all" starting point
if (filter.status() != null)     spec = spec.and(OrderSpecs.hasStatus(filter.status()));
if (filter.customerId() != null) spec = spec.and(OrderSpecs.forCustomer(filter.customerId()));
if (filter.minTotal() != null)   spec = spec.and(OrderSpecs.totalAtLeast(filter.minTotal()));
Page<Order> page = orderRepository.findAll(spec, pageable);
```

String attribute names are not type-checked; the Hibernate JPA static metamodel generator (`org.hibernate.orm:hibernate-processor` as an annotation processor) generates `Order_.status` constants you can use instead. Spring Data JPA 4 tightened the `Specification` API: `Specification.where(...)` no longer accepts `null` (start from `Specification.unrestricted()` instead, as above), and the new `PredicateSpecification` describes a reusable predicate that does not depend on the query type (select, update or delete). For heavily dynamic, join-rich queries, Querydsl or jOOQ are alternatives.

### Custom repository fragments

When a method needs hand-written code (a `JdbcClient` query, `EntityManager` batch logic), add a fragment:

```java
public interface OrderReportRepository {
    List<CustomerRevenue> revenueByCustomer(Instant from, Instant to);
}

// Name must be <FragmentInterface>Impl to be detected
class OrderReportRepositoryImpl implements OrderReportRepository {

    private final JdbcClient jdbc;

    OrderReportRepositoryImpl(JdbcClient jdbc) { this.jdbc = jdbc; }

    @Override
    public List<CustomerRevenue> revenueByCustomer(Instant from, Instant to) {
        return jdbc.sql("""
                SELECT customer_id, sum(total) AS revenue
                FROM orders
                WHERE status IN ('PAID', 'SHIPPED') AND created_at BETWEEN :from AND :to
                GROUP BY customer_id
                ORDER BY revenue DESC
                """)
            .param("from", from)
            .param("to", to)
            .query(CustomerRevenue.class)
            .list();
    }
}

public interface OrderRepository extends JpaRepository<Order, UUID>, OrderReportRepository { }
```

### Domain events from aggregates

Spring Data publishes events registered on an aggregate when it is passed to `save`:

```java
@Entity
public class Order extends AbstractAggregateRoot<Order> {   // org.springframework.data.domain
    public void markPaid() {
        status = OrderStatus.PAID;
        registerEvent(new OrderPaid(id));                    // published after save(), via ApplicationEventPublisher
    }
}
```

Events are only published when you call a repository `save*` method, not on dirty checking alone. Combine with `@TransactionalEventListener` (section 8) or the outbox (section 15).

### Spring Data JDBC in one paragraph

`spring-boot-starter-data-jdbc` gives you the same repository style without JPA: no lazy loading, no dirty checking, no persistence context. An aggregate is loaded and saved as a whole, references to other aggregates are IDs (`AggregateReference<Customer, UUID>`), and `save` always writes. It is a good fit for services that want repositories but find JPA's implicit behaviour more trouble than it is worth.

---

## 7. Projections, paging and sorting

### Why projections

Loading entities for a read-only view costs dirty-checking snapshots, memory, and often extra queries for associations. A projection selects only the columns the screen or API needs and is never managed.

| Projection | Declared as | Notes |
|---|---|---|
| Interface (closed) | `interface OrderView { UUID getId(); OrderStatus getStatus(); }` | Spring Data selects only those columns |
| Interface (open) | Getter with `@Value("#{target.total * 1.2}")` | SpEL; loads the full entity, so no column optimization |
| Class / record (DTO) | `record OrderRow(UUID id, OrderStatus status, BigDecimal total)` | Constructor parameters must match selected attributes |
| Dynamic | `<T> List<T> findByCustomerId(UUID id, Class<T> type)` | Caller picks the projection type |

### Record projections

```java
public record OrderRow(UUID id, OrderStatus status, BigDecimal total, Instant createdAt) {}

public interface OrderRepository extends JpaRepository<Order, UUID> {

    // Derived query + record: Spring Data builds the constructor expression
    List<OrderRow> findByCustomerIdOrderByCreatedAtDesc(UUID customerId);

    // Explicit constructor expression in JPQL (fully qualified class name)
    @Query("""
        select new com.example.orders.domain.OrderRow(o.id, o.status, o.total, o.createdAt)
        from Order o where o.status = :status
        """)
    List<OrderRow> findRowsByStatus(OrderStatus status);

    // Dynamic projection
    <T> List<T> findByStatus(OrderStatus status, Class<T> type);
}
```

Recent Spring Data JPA versions can also rewrite a `@Query("select o.id, o.status ... from Order o")` into a DTO constructor call when the method returns a record; the explicit `select new` form works everywhere.

### Mapping to API responses

Keep entities out of controller signatures. The service maps to the API record:

```java
public record OrderResponse(UUID id, UUID customerId, OrderStatus status,
                            List<Item> items, BigDecimal total, Instant createdAt) {
    public record Item(String sku, int quantity, BigDecimal unitPrice) {}

    public static OrderResponse from(Order o) {
        return new OrderResponse(o.getId(), o.getCustomerId(), o.getStatus(),
            o.getItems().stream().map(i -> new Item(i.getSku(), i.getQuantity(), i.getUnitPrice())).toList(),
            o.getTotal(), o.getCreatedAt());
    }
}
```

`from` touches `items`, so it must run inside the transaction that loaded the order with a fetch plan that includes items. MapStruct can generate such mappers ([Testing, logging and libraries](04-testing-logging-libraries.md)).

### Paging and sorting

```java
Pageable pageable = PageRequest.of(0, 20, Sort.by(Sort.Direction.DESC, "createdAt").and(Sort.by("id")));
Page<Order> page = orderRepository.findByStatus(OrderStatus.NEW, pageable);

page.getContent();        // the 20 rows
page.getTotalElements();  // needs an extra count query
page.getTotalPages();
page.hasNext();
```

| Type | Count query | Use when |
|---|---|---|
| `Page<T>` | Yes | UI shows "page 3 of 57" |
| `Slice<T>` | No (fetches size + 1 to know `hasNext`) | Infinite scroll, "load more" |
| `Window<T>` with keyset `ScrollPosition` | No | Deep pagination over large tables; stable under inserts |
| `List<T>` + `Limit` | No | Top-N queries |

Always include a unique tiebreaker (`id`) in the sort, or rows with equal sort keys can appear on two pages or none.

In a controller, Spring Data's web support resolves `?page=0&size=20&sort=createdAt,desc` into a `Pageable` parameter. Return a stable DTO rather than serializing `PageImpl` directly; `@EnableSpringDataWebSupport(pageSerializationMode = VIA_DTO)` makes Spring render pages as a stable `PagedModel` JSON shape. The default is still `DIRECT` (serialize `PageImpl` as is, with a warning) for backward compatibility, so set `VIA_DTO` explicitly or return `new PagedModel<>(page)` from the controller. Limit page size with `spring.data.web.pageable.max-page-size`.

### Offset vs keyset pagination

`OFFSET 100000 LIMIT 20` makes the database read and discard 100 000 rows. Keyset (seek) pagination continues "after the last row seen":

```java
public interface OrderRepository extends JpaRepository<Order, UUID> {
    Window<OrderRow> findFirst20ByStatusOrderByCreatedAtDescIdDesc(OrderStatus status, ScrollPosition position);
}

// First page
Window<OrderRow> window = repo.findFirst20ByStatusOrderByCreatedAtDescIdDesc(OrderStatus.NEW, ScrollPosition.keyset());
// Next page: continue from the last element
while (window.hasNext()) {
    window = repo.findFirst20ByStatusOrderByCreatedAtDescIdDesc(
        OrderStatus.NEW, window.positionAt(window.size() - 1));
}
```

For an HTTP API, encode the keyset (for example `createdAt` and `id` of the last row) into an opaque cursor string.

### Paging an aggregate with a collection

Because a collection fetch join cannot be paginated in SQL (section 5), page the IDs first, then fetch:

```java
@Query("select o.id from Order o where o.status = :status")
Page<UUID> findIdsByStatus(OrderStatus status, Pageable pageable);

@Query("select distinct o from Order o left join fetch o.items where o.id in :ids")
List<Order> findWithItemsByIdIn(Collection<UUID> ids);
```

Re-sort the second result in memory to match the ID order.

---

## 8. Transactions

### What a transaction gives you, and what Spring adds

A database transaction groups statements into an atomic unit with an isolation level. Spring adds *declarative demarcation*: `@Transactional` on a method makes a proxy begin a transaction before the call and commit or roll back after it. The `PlatformTransactionManager` (Boot configures `JpaTransactionManager` when JPA is present, `DataSourceTransactionManager`/`JdbcTransactionManager` for JDBC only) binds the connection and the `EntityManager` to the current thread, so every repository, `JdbcClient` and `EntityManager` call inside the method uses the same connection.

### The orders service

```java
package com.example.orders.service;

import java.util.UUID;

import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.example.orders.api.CreateOrderRequest;
import com.example.orders.api.OrderResponse;
import com.example.orders.domain.*;

@Service
@Transactional(readOnly = true)                // default for the class: reads
public class OrderService {

    private final OrderRepository orders;
    private final ApplicationEventPublisher events;

    public OrderService(OrderRepository orders, ApplicationEventPublisher events) {
        this.orders = orders;
        this.events = events;
    }

    public OrderResponse get(UUID id) {
        return orders.findWithItemsById(id)
            .map(OrderResponse::from)                     // mapping inside the transaction
            .orElseThrow(() -> new OrderNotFoundException(id));
    }

    @Transactional                                         // overrides: read-write
    public OrderResponse place(CreateOrderRequest request) {
        Order order = Order.place(request.customerId());
        request.items().forEach(i -> order.addItem(i.sku(), i.quantity(), i.unitPrice()));
        orders.save(order);
        events.publishEvent(new OrderPlaced(order.getId(), order.getCustomerId(),
            order.getTotal(), order.getCreatedAt()));
        return OrderResponse.from(order);
    }

    @Transactional
    public void markPaid(UUID id) {
        Order order = orders.findById(id).orElseThrow(() -> new OrderNotFoundException(id));
        order.markPaid();                                  // dirty checking issues the UPDATE at commit
    }
}
```

```java
// The event used throughout the series
public record OrderPlaced(UUID orderId, UUID customerId, BigDecimal total, Instant occurredAt) {}
```

### Propagation

| Propagation | If a transaction exists | If none exists | Use for |
|---|---|---|---|
| `REQUIRED` (default) | Join it | Start one | Almost everything |
| `REQUIRES_NEW` | Suspend it, start an independent one | Start one | Audit/log rows that must survive the caller's rollback; needs a second connection |
| `SUPPORTS` | Join | Run without | Rare |
| `MANDATORY` | Join | Throw | Methods that must never be called outside a transaction |
| `NOT_SUPPORTED` | Suspend it, run without | Run without | Long non-DB work called from transactional code |
| `NEVER` | Throw | Run without | Assertions |
| `NESTED` | Savepoint inside the current one | Start one | Partial rollback (JDBC savepoints; not supported by `JpaTransactionManager` for JPA work) |

`REQUIRES_NEW` holds two connections at once (outer suspended, inner active). Under load with a small pool this deadlocks the pool: every thread holds one connection and waits for a second.

### Rollback rules

By default Spring rolls back on **unchecked exceptions** (`RuntimeException`, `Error`) and **commits on checked exceptions**. This surprises people coming from other frameworks.

```java
@Transactional(rollbackFor = Exception.class)          // roll back on checked exceptions too
public void importFile(Path file) throws IOException { /* ... */ }

@Transactional(noRollbackFor = InsufficientStockException.class)
public void reserve(UUID orderId) { /* ... */ }
```

Catching an exception inside a transactional method and not rethrowing it means no rollback, unless an inner `REQUIRED` method already marked the transaction rollback-only, in which case the commit fails with `UnexpectedRollbackException: Transaction silently rolled back because it has been marked as rollback-only`.

### Isolation, timeout, read-only

```java
@Transactional(isolation = Isolation.REPEATABLE_READ, timeout = 5)
public void transfer(...) { }
```

| Isolation | Prevents | Notes |
|---|---|---|
| `READ_COMMITTED` | Dirty reads | PostgreSQL, Oracle, SQL Server default |
| `REPEATABLE_READ` | + non-repeatable reads | MySQL InnoDB default; PostgreSQL raises serialization errors on conflicts |
| `SERIALIZABLE` | + phantoms | Expect serialization failures; retry the transaction |
| `DEFAULT` | Database default | Usually what you want |

`readOnly = true` is a hint: Hibernate skips dirty-checking snapshots and flushing (less memory, faster), and the JDBC connection is marked read-only, which some drivers or routing datasources use to send reads to a replica. It does not prevent writes made via native SQL on every database.

### The proxy pitfalls

`@Transactional` works through a proxy around the bean, so it applies only when a call **enters the bean from outside** through that proxy:

| Situation | Effect |
|---|---|
| Method calls another `@Transactional` method on `this` (self-invocation) | Inner annotation ignored; runs in the outer transaction or none |
| `private` method annotated | Ignored (proxies cannot intercept it); Spring 6+ supports `protected`/package-private on class-based proxies, but keep transactional methods `public` |
| Bean created with `new` instead of injected | No proxy, no transaction |
| Annotation on an interface method with class-based proxies | Works in modern Spring, but put it on the class for clarity |
| Checked exception thrown | Commits (see above) |
| `@Transactional` on a `@PostConstruct` method | Proxy not ready; no transaction. Use `ApplicationReadyEvent` or `TransactionTemplate` |

Fixes for self-invocation: move the inner method to another bean, or use `TransactionTemplate` explicitly.

### Programmatic transactions

`TransactionTemplate` is useful in loops, in code that must commit in chunks, or where the annotation would be awkward:

```java
@Service
class OrderArchiver {

    private final TransactionTemplate tx;
    private final OrderRepository orders;
    private final EntityManager em;

    OrderArchiver(PlatformTransactionManager tm, OrderRepository orders, EntityManager em) {
        this.tx = new TransactionTemplate(tm);
        this.tx.setTimeout(30);
        this.orders = orders;
        this.em = em;
    }

    // One transaction per chunk: bounded memory, partial progress survives failures
    void archiveShipped(List<UUID> ids) {
        for (List<UUID> chunk : chunks(ids, 500)) {
            tx.executeWithoutResult(status -> {
                orders.findAllById(chunk).forEach(Order::archive);
                em.flush();
                em.clear();          // detach everything; keeps the persistence context small
            });
        }
    }
}
```

### Keep transactions short

A transaction holds a connection and possibly row locks for its whole duration. Do not make remote HTTP calls, send emails, or publish to a broker inside it: the call may be slow, and if the transaction later rolls back the side effect has already happened. Do the external work before (validation, fetching) or after commit (events, outbox).

### Transaction-bound events

```java
@Component
class OrderNotifications {

    // Runs only after the publishing transaction commits; not at all if it rolls back
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    void onPlaced(OrderPlaced event) {
        // send email, call another service, etc.
    }
}
```

Caveats: the listener runs after commit, so if the process crashes in between the event is lost; and work it does is outside the original transaction (a database write here needs `@Transactional(propagation = REQUIRES_NEW)`). When the event must reach another system reliably, use the outbox (section 15). Spring Modulith's event publication registry persists such events and retries incomplete ones; it is an off-the-shelf alternative worth evaluating.

### Retrying optimistic lock and serialization failures

Retry the *whole* transaction, from outside it:

```java
@Service
class PaymentHandler {

    private final OrderService orders;

    PaymentHandler(OrderService orders) { this.orders = orders; }

    // Spring Framework 7 core retry support (enable with @EnableResilientMethods on a configuration class)
    @Retryable(includes = OptimisticLockingFailureException.class, maxRetries = 3, delay = 100)
    public void onPaymentConfirmed(UUID orderId) {
        orders.markPaid(orderId);   // new transaction per attempt, because the call goes through OrderService's proxy
    }
}
```

`@Retryable` here is `org.springframework.resilience.annotation.Retryable`, added in Spring Framework 7. On older versions use Spring Retry (`org.springframework.retry.annotation.Retryable` with `@EnableRetry`) or Resilience4j ([Microservices](09-microservices-spring-cloud.md)). Its attributes are `includes`/`excludes` (exception types), `maxRetries` (retries after the first call, default 3), `delay` (default 1 second), `multiplier`, `maxDelay` and `jitter`; enable processing with `@EnableResilientMethods` on a `@Configuration` class. Spring Boot 4 no longer manages a Spring Retry version, so a project that keeps Spring Retry must declare one.

---

## 9. Schema migrations with Flyway (and Liquibase)

### Why migrations

The schema is code: it must be versioned, reviewed and applied identically in every environment. `ddl-auto=update` cannot rename columns, migrate data, or be reviewed, and silently diverges between environments. Flyway applies ordered SQL scripts and records them in a history table (`flyway_schema_history`).

### Setup

With `spring-boot-starter-flyway` and a database support module (for example `flyway-database-postgresql`) on the classpath, Boot runs Flyway at startup, before JPA initialises, using the application `DataSource`.

```yaml
spring:
  flyway:
    locations: classpath:db/migration          # default
    baseline-on-migrate: false                 # true only when adopting Flyway on an existing schema
    validate-on-migrate: true
    # user/password/url: set these to migrate with a privileged account different from the app's
  jpa:
    hibernate:
      ddl-auto: validate
```

### Naming

```
src/main/resources/db/migration/
  V1__create_orders.sql
  V2__create_order_items.sql
  V3__add_orders_status_index.sql
  V4__backfill_order_totals.sql
  R__order_reporting_views.sql          # repeatable: re-applied when its checksum changes
```

| Prefix | Meaning |
|---|---|
| `V<version>__<desc>.sql` | Versioned, applied once, in order |
| `R__<desc>.sql` | Repeatable; applied after versioned ones whenever its content changes (views, functions) |
| `U<version>__...` | Undo (Flyway commercial editions only) |

### Example migrations

```sql
-- V1__create_orders.sql
CREATE TABLE orders (
    id           uuid            PRIMARY KEY,
    customer_id  uuid            NOT NULL,
    status       varchar(20)     NOT NULL,
    total        numeric(12, 2)  NOT NULL DEFAULT 0,
    created_at   timestamptz     NOT NULL,
    version      bigint          NOT NULL DEFAULT 0,
    CONSTRAINT ck_orders_status CHECK (status IN ('NEW', 'PAID', 'SHIPPED', 'CANCELLED'))
);
CREATE INDEX ix_orders_customer ON orders (customer_id);

-- V2__create_order_items.sql
CREATE SEQUENCE order_items_seq INCREMENT BY 50;     -- must match allocationSize
CREATE TABLE order_items (
    id          bigint          PRIMARY KEY,
    order_id    uuid            NOT NULL REFERENCES orders (id) ON DELETE CASCADE,
    line_no     int             NOT NULL,
    sku         varchar(64)     NOT NULL,
    quantity    int             NOT NULL CHECK (quantity > 0),
    unit_price  numeric(12, 2)  NOT NULL
);
CREATE INDEX ix_order_items_order ON order_items (order_id);
```

### Rules

1. **Never edit an applied migration.** Flyway validates checksums and refuses to start. Fix forward with a new version.
2. **Migrations must work with the previous application version running** during rolling deploys (expand/contract): add a nullable column, deploy code that writes it, backfill, then add `NOT NULL` and remove the old column in later releases.
3. **Large tables need online-safe DDL** (`CREATE INDEX CONCURRENTLY` on PostgreSQL, which cannot run inside a transaction; mark such a script non-transactional per Flyway's docs, or run it outside Flyway).
4. **Data migrations in SQL**, not through entities: entity classes reflect the latest schema, not the one at that version. For complex logic, Flyway supports Java migrations (`BaseJavaMigration` in `db.migration` package).
5. **One migration runner.** With several instances starting at once, Flyway uses a database lock so only one applies migrations; still, many teams run migrations as a separate deployment step (init container, CI job) and set `spring.flyway.enabled=false` in the app.

### Liquibase

Liquibase is the main alternative: changes are "changesets" in XML, YAML, JSON or SQL, tracked in `DATABASECHANGELOG`. Add `spring-boot-starter-liquibase` (Boot 4) and a master changelog at `classpath:db/changelog/db.changelog-master.yaml`.

```yaml
databaseChangeLog:
  - changeSet:
      id: 1
      author: orders-team
      changes:
        - createTable:
            tableName: orders
            columns:
              - column: { name: id, type: uuid, constraints: { primaryKey: true } }
              - column: { name: status, type: varchar(20), constraints: { nullable: false } }
```

| | Flyway | Liquibase |
|---|---|---|
| Format | Plain SQL (also Java) | XML/YAML/JSON/SQL changesets |
| Database portability | You write dialect SQL | Abstract change types generate dialect SQL |
| Rollback | Fix forward (undo is commercial) | Rollback blocks per changeset (some free) |
| Learning curve | Very low | Moderate |
| Typical choice | Single database type, SQL-literate team | Multiple database vendors, need generated DDL or preconditions |

---

## 10. Testing the data layer

Test strategy and the JUnit/AssertJ/Testcontainers basics are in [Testing, logging and libraries](04-testing-logging-libraries.md); this section covers the Spring data specifics.

### Why a real database

H2 in "PostgreSQL mode" differs in types (`jsonb`, `timestamptz`, arrays), SQL functions, locking (`SKIP LOCKED`), and constraint error codes. Tests pass on H2 and fail in production. Run repository tests against the same database engine and version as production, in a container.

### Slice tests with `@DataJpaTest`

`@DataJpaTest` starts only JPA-related beans (entities, repositories, `EntityManager`, Flyway, `DataSource`, `JdbcClient`) and wraps each test in a transaction that is rolled back at the end.

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE) // do not swap in an embedded DB
@Testcontainers
class OrderRepositoryTest {

    @Container
    @ServiceConnection                                 // Boot derives spring.datasource.* from the container
    static PostgreSQLContainer postgres = new PostgreSQLContainer("postgres:17-alpine");

    @Autowired OrderRepository orders;
    @Autowired TestEntityManager tem;

    @Test
    void findsOrderWithItemsInOneQuery() {
        Order order = Order.place(UUID.randomUUID());
        order.addItem("SKU-1", 2, new BigDecimal("10.00"));
        order.addItem("SKU-2", 1, new BigDecimal("5.50"));
        tem.persistAndFlush(order);
        tem.clear();                                   // force a real SELECT, not the first-level cache

        Order loaded = orders.findWithItemsById(order.getId()).orElseThrow();

        assertThat(loaded.getItems()).extracting(OrderItem::getSku).containsExactly("SKU-1", "SKU-2");
        assertThat(loaded.getTotal()).isEqualByComparingTo("25.50");
    }

    @Test
    void optimisticLockDetectsConcurrentUpdate() {
        // Concurrency tests need separate transactions; see "Transactions in tests" below
    }
}
```

> **Version note.** In Spring Boot 4 the test slice annotations moved into technology-specific modules and packages: `@DataJpaTest` is `org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest` (module `spring-boot-data-jpa-test`, via `spring-boot-starter-data-jpa-test`), and `@AutoConfigureTestDatabase`/`@JdbcTest` are in `org.springframework.boot.jdbc.test.autoconfigure`. In Boot 3 they were in `org.springframework.boot.test.autoconfigure.orm.jpa` and `...test.autoconfigure.jdbc`. The annotation names and behaviour are unchanged. In Testcontainers 2.x, `PostgreSQLContainer` is `org.testcontainers.postgresql.PostgreSQLContainer` and is no longer generic; in 1.x it is `org.testcontainers.containers.PostgreSQLContainer<?>`.

### Sharing one container across test classes

Starting a container per class is slow. Declare containers once in a `@TestConfiguration` and import it:

```java
@TestConfiguration(proxyBeanMethods = false)
public class TestcontainersConfig {

    @Bean
    @ServiceConnection
    PostgreSQLContainer postgres() {
        return new PostgreSQLContainer("postgres:17-alpine");
    }

    @Bean
    @ServiceConnection
    KafkaContainer kafka() {                           // org.testcontainers.kafka.KafkaContainer
        return new KafkaContainer("apache/kafka:4.4.0");
    }
}

@SpringBootTest
@Import(TestcontainersConfig.class)
class OrderFlowIT { /* ... */ }
```

Spring's test context cache reuses the application context, and therefore the containers, across all test classes with the same configuration. The same configuration can back local development: a `TestOrdersApplication` main in `src/test/java` that calls `SpringApplication.from(OrdersApplication::main).with(TestcontainersConfig.class).run(args)` starts the app with throwaway containers (see [Spring core and Boot](05-spring-core-and-boot.md)).

### Transactions in tests

| Test type | Transaction behaviour | Consequence |
|---|---|---|
| `@DataJpaTest`, `@JdbcTest` | Each test in a transaction, rolled back | Clean state; but nothing is ever committed, so commit-time behaviour (deferred constraints, `AFTER_COMMIT` listeners) is not exercised |
| `@SpringBootTest` with `@Transactional` on the test | Same rollback behaviour | Hides `LazyInitializationException` (test transaction keeps the context open) |
| `@SpringBootTest` without `@Transactional` | Service methods commit for real | Realistic; clean up explicitly (truncate tables in `@AfterEach`) |

Write at least one end-to-end test per use case without a test-managed transaction, so lazy loading and commit behaviour are tested as they run in production.

### Asserting query counts

Hibernate statistics can catch N+1 regressions:

```java
@Test
void listingOrdersDoesNotTriggerNPlusOne(@Autowired EntityManagerFactory emf) {
    Statistics stats = emf.unwrap(SessionFactory.class).getStatistics();
    stats.setStatisticsEnabled(true);
    stats.clear();

    orderService.listForCustomer(customerId);

    assertThat(stats.getPrepareStatementCount()).isLessThanOrEqualTo(2);
}
```

### `@JdbcTest` for `JdbcClient` code

`@JdbcTest` configures `DataSource`, `JdbcTemplate`, `JdbcClient` and Flyway without JPA. Import your query class explicitly: `@JdbcTest @Import(OrderQueries.class)`.

---

## 11. Messaging concepts and choosing a broker

### Why asynchronous messaging

When `OrderService.place` succeeds, billing, inventory, shipping and notifications all care. Calling each over HTTP inside the request couples availability (one service down means orders fail) and latency (the slowest call dominates). Publishing an `OrderPlaced` event lets each consumer process it at its own pace, retry independently, and be added without changing the producer.

The price: eventual consistency, duplicate and out-of-order delivery, harder debugging, and one more piece of infrastructure.

### Vocabulary

| Term | Meaning |
|---|---|
| Queue (point-to-point) | Each message is processed by one consumer among competing consumers |
| Topic / pub-sub | Each subscriber (group) gets its own copy |
| Command vs event | "Do X" (one intended handler) vs "X happened" (any number of listeners) |
| At-most-once / at-least-once / exactly-once | Delivery guarantees; at-least-once is the practical default, so consumers must be **idempotent** |
| Acknowledgement / commit | Consumer tells the broker a message is done |
| Dead-letter queue/topic (DLQ/DLT) | Where messages go after failing all retries |
| Partition (Kafka) | Ordered, append-only shard of a topic; ordering is guaranteed only within a partition |
| Consumer group (Kafka) | Consumers sharing a group ID split the partitions; different groups each read everything |
| Exchange / binding / routing key (RabbitMQ) | Producers publish to exchanges, which route to queues by bindings |

### Kafka vs RabbitMQ vs JMS

| | Apache Kafka | RabbitMQ (AMQP 0-9-1) | JMS broker (ActiveMQ Artemis, IBM MQ) |
|---|---|---|---|
| Model | Distributed, partitioned, replicated **log** | Smart broker with exchanges and queues | Queues and topics behind a Java API standard |
| Retention | Messages kept for a time/size; consumers track offsets; **replay** possible | Message removed when acknowledged | Removed when acknowledged |
| Ordering | Per partition (choose the key) | Per queue, single consumer | Per queue, single consumer (message groups help) |
| Throughput | Very high (hundreds of MB/s) | High | Moderate to high |
| Routing | Topic + key only; consumers filter | Rich (direct, topic, fanout, headers exchanges) | Selectors, destinations |
| Typical use | Event streaming, event sourcing feeds, analytics, CDC, high volume | Task queues, RPC-ish workflows, flexible routing, priorities, per-message TTL | Enterprise integration with existing JMS estates, XA transactions |
| Spring project | Spring for Apache Kafka | Spring AMQP | Spring JMS (in Spring Framework) |

Rules of thumb: choose **Kafka** for domain events consumed by many services and for anything you may want to replay; choose **RabbitMQ** for work queues and routing-heavy messaging; use **JMS** when the organisation already runs a JMS broker. For broker-agnostic functional bindings, Spring Cloud Stream is covered in [Microservices](09-microservices-spring-cloud.md); for multi-step integration flows with transformation and routing, see [Apache Camel](08-apache-camel.md).

### Message design

- Use **explicit, versioned schemas**. JSON with a documented record is fine to start; Avro or Protobuf with a schema registry is the robust option for Kafka at scale.
- Make events **self-contained enough** for the common consumer (IDs plus the key facts), but do not dump the whole aggregate.
- Include an **event ID** and **occurred-at** timestamp for idempotency and ordering checks; carry trace context in headers (Micrometer Tracing propagates it automatically for Spring Kafka and Spring AMQP when observation is enabled; see [Microservices](09-microservices-spring-cloud.md)).
- Evolve **additively**: add optional fields; never change the meaning or type of an existing one.

---

## 12. Kafka with Spring: producers and consumers

Spring for Apache Kafka wraps the Kafka Java client with `KafkaTemplate` for producing and `@KafkaListener` for consuming. Spring Boot auto-configures both from `spring.kafka.*`.

### Configuration

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JacksonJsonSerializer
      acks: all                               # wait for all in-sync replicas
      properties:
        enable.idempotence: true              # no duplicates from producer retries (default in modern clients)
        spring.json.add.type.headers: false   # do not couple consumers to producer class names
    consumer:
      group-id: orders-billing
      auto-offset-reset: earliest             # new group starts from the beginning
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JacksonJsonDeserializer
        spring.json.value.default.type: com.example.orders.events.OrderPlaced
        spring.json.trusted.packages: com.example.orders.events
    listener:
      ack-mode: record                        # commit after each record is processed successfully
      concurrency: 3                          # consumer threads; effective max = partition count
```

> **Version note.** Spring Boot 4 uses Jackson 3. Spring for Apache Kafka 4.0 added the Jackson 3 based `JacksonJsonSerializer`/`JacksonJsonDeserializer`/`JacksonJsonSerde` used here and deprecated (for removal) the Jackson 2 `JsonSerializer`/`JsonDeserializer`/`JsonSerde`; the property keys (`spring.json.*`) are the same. On Boot 3 / Spring Kafka 3.x use `JsonSerializer`/`JsonDeserializer`.

`ErrorHandlingDeserializer` matters: without it, a single malformed message (a "poison pill") makes the deserializer throw before your code runs, and the consumer loops on that offset forever.

### Declaring topics

```java
@Configuration
class KafkaTopics {

    @Bean
    NewTopic ordersPlaced() {
        return TopicBuilder.name("orders.placed")
            .partitions(6)            // upper bound on consumer parallelism; hard to reduce later
            .replicas(3)
            .config(TopicConfig.RETENTION_MS_CONFIG, String.valueOf(Duration.ofDays(7).toMillis()))
            .build();
    }
}
```

Boot's `KafkaAdmin` creates missing topics at startup. In many organisations topics are managed by a platform team (Terraform, Strimzi `KafkaTopic` resources) and applications must not create them; in that case omit these beans.

### Producing

```java
package com.example.orders.events;

@Component
public class OrderEventPublisher {

    private static final Logger log = LoggerFactory.getLogger(OrderEventPublisher.class);
    private final KafkaTemplate<String, OrderPlaced> kafka;

    public OrderEventPublisher(KafkaTemplate<String, OrderPlaced> kafka) {
        this.kafka = kafka;
    }

    public CompletableFuture<SendResult<String, OrderPlaced>> publish(OrderPlaced event) {
        // Key = orderId: all events for one order land on the same partition, in order
        return kafka.send("orders.placed", event.orderId().toString(), event)
            .whenComplete((result, ex) -> {
                if (ex != null) {
                    log.error("Failed to publish OrderPlaced {}", event.orderId(), ex);
                } else {
                    log.debug("Published to {}-{}@{}", result.getRecordMetadata().topic(),
                        result.getRecordMetadata().partition(), result.getRecordMetadata().offset());
                }
            });
    }
}
```

`send` is asynchronous: it returns once the record is in the producer's buffer. If the caller must know the message is durable (for example the outbox relay in section 15), wait on the future: `publish(event).get(10, TimeUnit.SECONDS)`.

Adding headers:

```java
ProducerRecord<String, OrderPlaced> record = new ProducerRecord<>("orders.placed", key, event);
record.headers().add("event-id", eventId.toString().getBytes(StandardCharsets.UTF_8));
record.headers().add("event-type", "OrderPlaced".getBytes(StandardCharsets.UTF_8));
kafka.send(record);
```

### Choosing the key

| Key | Effect |
|---|---|
| Aggregate ID (`orderId`) | Ordering per order; even spread if IDs are random |
| Customer ID | Ordering per customer; risk of hot partitions for big customers |
| `null` | Spread across partitions with no ordering guarantee |

### Consuming

```java
package com.example.billing;

@Component
class OrderPlacedListener {

    private final InvoiceService invoices;

    OrderPlacedListener(InvoiceService invoices) { this.invoices = invoices; }

    @KafkaListener(topics = "orders.placed", groupId = "billing")
    void on(OrderPlaced event,
            @Header(KafkaHeaders.RECEIVED_KEY) String key,
            @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
            @Header(KafkaHeaders.OFFSET) long offset) {
        invoices.createFor(event);   // must be idempotent: redelivery after a crash is normal
    }
}
```

Listener method parameters can also be the whole `ConsumerRecord<String, OrderPlaced>`, a `List<OrderPlaced>` for batch listeners (`@KafkaListener(batch = "true")`), or an `Acknowledgment` for manual commits.

### Offsets and acknowledgement modes

The consumer's committed offset is "the next record to read". If the application crashes after processing a record but before committing, it processes that record again: **at-least-once**. If it committed before processing and then crashed, the record is lost: at-most-once. Spring's container commits after the listener returns, giving at-least-once.

| `ack-mode` | Commits |
|---|---|
| `BATCH` (default) | After all records from one `poll()` are processed |
| `RECORD` | After each record |
| `MANUAL` / `MANUAL_IMMEDIATE` | When you call `acknowledgment.acknowledge()` |
| `TIME`, `COUNT`, `COUNT_TIME` | Periodically |

### Idempotent consumers

Because duplicates happen (rebalances, retries, producer retries without idempotence), every consumer needs a strategy:

1. **Natural idempotency**: `UPDATE orders SET status = 'PAID' WHERE id = ? AND status = 'NEW'` is safe to repeat.
2. **Processed-message table**: in the *same* database transaction as the business change, insert the event ID into a table with a unique constraint; a duplicate key means "already done".

```java
@Transactional
public void createFor(OrderPlaced event) {
    int inserted = jdbc.sql("""
            INSERT INTO processed_events(event_id, processed_at) VALUES (:id, now())
            ON CONFLICT (event_id) DO NOTHING
            """)
        .param("id", event.orderId())          // or a dedicated event ID header
        .update();
    if (inserted == 0) {
        return;                                // duplicate: already processed
    }
    invoiceRepository.save(Invoice.forOrder(event));
}
```

### Concurrency and ordering

- `concurrency: 3` creates three consumers in the group for this listener. Kafka assigns each partition to exactly one consumer in a group, so parallelism is capped at the partition count.
- Within a partition, records are processed sequentially. Do not hand records to your own thread pool if ordering matters; the container cannot then commit offsets correctly.
- A listener that takes longer than `max.poll.interval.ms` (default 5 minutes) between polls is considered dead and its partitions are rebalanced, causing duplicates. Keep processing per poll short or reduce `max.poll.records`.

### Kafka transactions and exactly-once

Setting `spring.kafka.producer.transaction-id-prefix` makes `KafkaTemplate` transactional. With a listener container using the Kafka transaction manager, the consumed offset and the produced records are committed atomically (read-process-write exactly-once *within Kafka*), and consumers with `isolation.level=read_committed` only see committed records.

Kafka transactions do **not** span your database. "Write to Postgres and publish to Kafka atomically" is not achievable with transactions on both resources; that is what the outbox pattern (section 15) solves.

---

## 13. Kafka error handling, retries and dead-letter topics

### What happens when a listener throws

The container passes the failed record to its `CommonErrorHandler`. Spring Boot uses `DefaultErrorHandler`, which by default **retries the record 9 more times with no delay** (it seeks back to the failed offset so the next poll returns it), then logs and skips it. You almost always want to replace this with explicit back-off and a dead-letter topic.

### Blocking retries with a DLT

```java
@Configuration
class KafkaErrorHandlingConfig {

    @Bean
    DefaultErrorHandler kafkaErrorHandler(KafkaTemplate<Object, Object> template) {
        // After retries are exhausted, publish to <topic>.DLT, same partition, with exception headers
        var recoverer = new DeadLetterPublishingRecoverer(template);

        var backOff = new ExponentialBackOffWithMaxRetries(4);   // org.springframework.kafka.support
        backOff.setInitialInterval(500);
        backOff.setMultiplier(2.0);
        backOff.setMaxInterval(5_000);

        var handler = new DefaultErrorHandler(recoverer, backOff);
        // Retrying these is pointless: send straight to the DLT
        handler.addNotRetryableExceptions(
            DeserializationException.class,
            MethodArgumentNotValidException.class,              // from @Valid on the payload
            IllegalArgumentException.class);
        return handler;
    }
}
```

Spring Boot wires a single `CommonErrorHandler` bean into the auto-configured listener container factory. The DLT record keeps the original key, value and headers and adds headers such as `kafka_dlt-exception-fqcn`, `kafka_dlt-exception-message`, `kafka_dlt-original-topic`, `kafka_dlt-original-offset`. The DLT must exist and have at least as many partitions as the source topic (or configure a destination resolver).

Blocking retries hold up the partition: while one record is being retried, the records behind it wait. That preserves ordering, which is right for some flows and wrong for others.

### Non-blocking retries with `@RetryableTopic`

```java
@Component
class ShippingListener {

    @RetryableTopic(
        attempts = "4",                                        // 1 original + 3 retries
        backOff = @BackOff(delay = 1_000, multiplier = 2.0),   // 1s, 2s, 4s
        exclude = { IllegalArgumentException.class },          // straight to DLT
        topicSuffixingStrategy = TopicSuffixingStrategy.SUFFIX_WITH_INDEX_VALUE)
    @KafkaListener(topics = "orders.placed", groupId = "shipping")
    void on(OrderPlaced event) {
        shipping.schedule(event);
    }

    @DltHandler
    void dead(OrderPlaced event, @Header(KafkaHeaders.EXCEPTION_MESSAGE) String error) {
        log.error("Order {} could not be scheduled: {}", event.orderId(), error);
        // alert, store for manual handling
    }
}
```

The failed record is forwarded to `orders.placed-retry-0`, `-retry-1`, ... and finally `orders.placed-dlt`; the main partition keeps flowing. Ordering across retries is lost.

> **Version note.** Spring Kafka 4.0 dropped Spring Retry in favour of Spring Framework 7's core retry. Because the framework has no back-off annotation, Spring Kafka now ships its own `org.springframework.kafka.annotation.BackOff`, and the `@RetryableTopic` attribute is `backOff` (Spring Kafka 3.x: `backoff = @Backoff(...)` from `org.springframework.retry.annotation`). The `String` attributes (`delayString = "1s"`) accept property placeholders, SpEL and `Duration` formats. In Boot properties, `spring.kafka.retry.topic.backoff.random` was replaced by `...backoff.jitter`.

| | Blocking (`DefaultErrorHandler`) | Non-blocking (`@RetryableTopic`) |
|---|---|---|
| Ordering | Preserved | Lost for retried records |
| Throughput during failures | Partition stalls | Unaffected |
| Extra topics | Only `.DLT` | `-retry-N` topics + `-dlt` |
| Good for | Strict per-key ordering; short transient failures | Independent events; long back-offs (downstream outage) |

### Classifying failures

| Failure | Example | Treatment |
|---|---|---|
| Poison pill | Unparseable JSON | No retry; DLT via `ErrorHandlingDeserializer` + `DeserializationException` non-retryable |
| Validation / business rule | Unknown SKU | No retry; DLT or a business "rejected" event |
| Transient infrastructure | DB timeout, HTTP 503 | Retry with back-off |
| Persistent downstream outage | Partner API down for an hour | Non-blocking retry with long delays, or pause the container (`KafkaListenerEndpointRegistry`) |

### Operating DLTs

A DLT nobody reads is a silent data loss. Alert on DLT growth, have a tool (a small admin endpoint, a Kafka UI, or a replay consumer) to inspect, fix and re-publish records to the source topic, and record why they failed.

---

## 14. JMS and RabbitMQ

### RabbitMQ with Spring AMQP

RabbitMQ's model: producers publish to an **exchange** with a **routing key**; **bindings** route copies to **queues**; consumers read from queues.

| Exchange type | Routes to queues whose binding key... |
|---|---|
| `direct` | Equals the routing key |
| `topic` | Matches a pattern (`order.*`, `order.#`) |
| `fanout` | All bound queues, key ignored |
| `headers` | Matches message headers |

Configuration:

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: orders
    password: ${RABBIT_PASSWORD}
    publisher-confirm-type: correlated   # broker confirms each publish
    publisher-returns: true              # unroutable messages are returned, not dropped
    listener:
      simple:
        acknowledge-mode: auto           # ack on success, reject on exception
        prefetch: 20
        default-requeue-rejected: false  # failed messages go to the DLX instead of looping
        retry:
          enabled: true                  # in-process retries before rejecting
          max-attempts: 3
          initial-interval: 1s
          multiplier: 2
```

Topology as beans (declared by `RabbitAdmin` at startup):

```java
@Configuration
class RabbitTopology {

    static final String EXCHANGE = "orders";
    static final String QUEUE = "billing.order-placed";

    @Bean TopicExchange ordersExchange() { return new TopicExchange(EXCHANGE); }

    @Bean DirectExchange deadLetterExchange() { return new DirectExchange("orders.dlx"); }

    @Bean
    Queue billingQueue() {
        return QueueBuilder.durable(QUEUE)
            .deadLetterExchange("orders.dlx")
            .deadLetterRoutingKey(QUEUE)
            .quorum()                                    // replicated queue type, recommended for durability
            .build();
    }

    @Bean Queue billingDlq() { return QueueBuilder.durable(QUEUE + ".dlq").build(); }

    @Bean
    Binding billingBinding() {
        return BindingBuilder.bind(billingQueue()).to(ordersExchange()).with("order.placed");
    }

    @Bean
    Binding billingDlqBinding() {
        return BindingBuilder.bind(billingDlq()).to(deadLetterExchange()).with(QUEUE);
    }

    // JSON payloads instead of Java serialization. Boot applies a MessageConverter bean to
    // RabbitTemplate and listener containers automatically.
    @Bean
    MessageConverter jsonMessageConverter() {
        return new JacksonJsonMessageConverter();      // Jackson 3 (org.springframework.amqp.support.converter)
    }
}
```

> **Version note.** `JacksonJsonMessageConverter` (Jackson 3) is new in Spring AMQP 4.0; the Jackson 2 `Jackson2JsonMessageConverter` is deprecated for removal since 4.0. On Boot 3 / Spring AMQP 3.x use `Jackson2JsonMessageConverter`.

Producing and consuming:

```java
@Component
class RabbitOrderPublisher {

    private final RabbitTemplate rabbit;

    RabbitOrderPublisher(RabbitTemplate rabbit) { this.rabbit = rabbit; }

    void publish(OrderPlaced event) {
        rabbit.convertAndSend("orders", "order.placed", event, message -> {
            message.getMessageProperties().setMessageId(event.orderId().toString());  // for idempotency
            return message;
        });
    }
}

@Component
class BillingListener {

    @RabbitListener(queues = "billing.order-placed", concurrency = "2-5")
    void on(OrderPlaced event) {
        // exception -> retried in-process (spring.rabbitmq.listener.simple.retry), then rejected to the DLX
    }
}
```

Throw `AmqpRejectAndDontRequeueException` to send a message to the DLX immediately (validation failures). Ordering is guaranteed only per queue with a single active consumer; with `concurrency > 1` messages are processed in parallel.

### JMS with Spring

JMS is the Jakarta Messaging API (`jakarta.jms`). Spring Boot supports ActiveMQ Artemis (`spring-boot-starter-artemis`) and ActiveMQ "Classic" (`spring-boot-starter-activemq`) out of the box; IBM MQ and others provide their own starters or a `ConnectionFactory` bean.

```yaml
spring:
  artemis:
    mode: native
    broker-url: tcp://localhost:61616
    user: orders
    password: ${ARTEMIS_PASSWORD}
  jms:
    listener:
      session:
        acknowledge-mode: auto
      max-concurrency: 5
    template:
      default-destination: orders.placed
```

```java
@Configuration
class JmsConfig {

    // JSON on the wire with a type id header so the listener can deserialize
    @Bean
    MessageConverter jmsMessageConverter() {
        var converter = new JacksonJsonMessageConverter();  // Jackson 3; Framework 6: MappingJackson2MessageConverter
        converter.setTargetType(MessageType.TEXT);
        converter.setTypeIdPropertyName("_type");
        return converter;
    }
}

@Component
class JmsOrderPublisher {

    private final JmsTemplate jms;

    JmsOrderPublisher(JmsTemplate jms) { this.jms = jms; }

    void publish(OrderPlaced event) {
        jms.convertAndSend("orders.placed", event);
    }
}

@Component
class WarehouseListener {

    @JmsListener(destination = "orders.placed", concurrency = "1-5")
    void on(OrderPlaced event) { /* ... */ }
}
```

Spring Framework 7 also adds `JmsClient`, a fluent API in the style of `JdbcClient`/`RestClient` for sending and receiving; `JmsTemplate` remains fully supported. Redelivery and dead-lettering in JMS are broker settings (for example Artemis `max-delivery-attempts` and `dead-letter-address` per address), not Spring settings.

### Comparing the Spring APIs

| Concern | Kafka | RabbitMQ | JMS |
|---|---|---|---|
| Send | `KafkaTemplate.send(topic, key, value)` | `RabbitTemplate.convertAndSend(exchange, key, obj)` | `JmsTemplate.convertAndSend(dest, obj)` |
| Receive | `@KafkaListener(topics)` | `@RabbitListener(queues)` | `@JmsListener(destination)` |
| Retry | `DefaultErrorHandler` / `@RetryableTopic` | Listener retry + DLX | Broker redelivery policy |
| Dead letters | `.DLT` / `-dlt` topic | Dead-letter exchange + queue | Broker DLQ |
| Ordering | Per partition key | Per queue, single consumer | Per queue (message groups) |
| Test support | `@EmbeddedKafka` or Testcontainers | Testcontainers `RabbitMQContainer` | Embedded Artemis or Testcontainers |

---

## 15. The transactional outbox pattern

### The dual-write problem

```java
@Transactional
public OrderResponse place(CreateOrderRequest req) {
    Order order = orders.save(...);
    kafka.send("orders.placed", ...);   // WRONG: not part of the DB transaction
    return ...;
}
```

Every ordering of "commit DB" and "publish" has a failure mode:

| Order | Failure | Result |
|---|---|---|
| Publish inside the transaction, then commit | Commit fails (constraint, crash) | Consumers act on an order that does not exist |
| Commit, then publish (`AFTER_COMMIT` listener) | Crash or broker down after commit | Order exists, event never sent |
| Both with XA/2PC | Kafka does not support XA; heavy and fragile elsewhere | Not an option in practice |

### The pattern

Write the event into an **outbox table in the same database transaction** as the business change. A separate **relay** reads the outbox and publishes to the broker, marking rows as sent. The database commit is the single source of truth; the relay gives at-least-once delivery, so consumers must be idempotent (section 12).

```sql
-- V5__create_outbox.sql
CREATE TABLE outbox_events (
    id             uuid         PRIMARY KEY,
    aggregate_type varchar(50)  NOT NULL,
    aggregate_id   varchar(64)  NOT NULL,     -- becomes the Kafka key
    event_type     varchar(100) NOT NULL,
    payload        jsonb        NOT NULL,
    created_at     timestamptz  NOT NULL DEFAULT now(),
    published_at   timestamptz
);
CREATE INDEX ix_outbox_unpublished ON outbox_events (created_at) WHERE published_at IS NULL;
```

### Writing to the outbox

```java
@Component
class Outbox {

    private final JdbcClient jdbc;
    private final JsonMapper json;            // tools.jackson.databind.json.JsonMapper: Boot 4's auto-configured Jackson 3 mapper

    Outbox(JdbcClient jdbc, JsonMapper json) {
        this.jdbc = jdbc;
        this.json = json;
    }

    @Transactional(propagation = Propagation.MANDATORY)   // must join the caller's transaction
    void add(String aggregateType, String aggregateId, Object event) {
        jdbc.sql("""
                INSERT INTO outbox_events(id, aggregate_type, aggregate_id, event_type, payload)
                VALUES (:id, :type, :aggId, :eventType, CAST(:payload AS jsonb))
                """)
            .param("id", UUID.randomUUID())
            .param("type", aggregateType)
            .param("aggId", aggregateId)
            .param("eventType", event.getClass().getSimpleName())
            .param("payload", json.writeValueAsString(event))
            .update();
    }
}

@Transactional
public OrderResponse place(CreateOrderRequest request) {
    Order order = Order.place(request.customerId());
    request.items().forEach(i -> order.addItem(i.sku(), i.quantity(), i.unitPrice()));
    orders.save(order);
    outbox.add("Order", order.getId().toString(),
        new OrderPlaced(order.getId(), order.getCustomerId(), order.getTotal(), order.getCreatedAt()));
    return OrderResponse.from(order);   // order row and outbox row commit together, or neither does
}
```

If `orders.save` uses JPA and the outbox uses `JdbcClient`, both run on the same connection within the same transaction, so atomicity holds.

### Relay option 1: polling publisher

```java
@Component
class OutboxRelay {

    private final JdbcClient jdbc;
    private final KafkaTemplate<String, String> kafka;   // payload is already JSON

    OutboxRelay(JdbcClient jdbc, KafkaTemplate<String, String> kafka) {
        this.jdbc = jdbc;
        this.kafka = kafka;
    }

    @Scheduled(fixedDelay = 500)              // requires @EnableScheduling
    @Transactional
    public void publishBatch() {
        // SKIP LOCKED lets several instances relay in parallel without double-sending the same rows
        List<OutboxRow> rows = jdbc.sql("""
                SELECT id, aggregate_id, event_type, payload::text AS payload
                FROM outbox_events
                WHERE published_at IS NULL
                ORDER BY created_at
                LIMIT 100
                FOR UPDATE SKIP LOCKED
                """)
            .query(OutboxRow.class)
            .list();

        for (OutboxRow row : rows) {
            ProducerRecord<String, String> rec = new ProducerRecord<>("orders.events", row.aggregateId(), row.payload());
            rec.headers().add("event-id", row.id().toString().getBytes(StandardCharsets.UTF_8));
            rec.headers().add("event-type", row.eventType().getBytes(StandardCharsets.UTF_8));
            kafka.send(rec).join();           // wait for the broker ack before marking as sent
        }
        if (!rows.isEmpty()) {
            jdbc.sql("UPDATE outbox_events SET published_at = now() WHERE id IN (:ids)")
                .param("ids", rows.stream().map(OutboxRow::id).toList())
                .update();
        }
    }

    record OutboxRow(UUID id, String aggregateId, String eventType, String payload) {}
}
```

If the relay crashes after publishing but before the `UPDATE` commits, those rows are published again: at-least-once. Delete or archive published rows periodically so the table stays small.

### Relay option 2: change data capture (CDC)

Debezium reads the database's transaction log (PostgreSQL logical replication, MySQL binlog) and publishes outbox rows to Kafka, typically via Kafka Connect with Debezium's outbox event router. Benefits: no polling load, lower latency, strict commit order. Costs: Kafka Connect and Debezium to operate, database replication configuration.

| | Polling relay | CDC (Debezium) |
|---|---|---|
| Infrastructure | None beyond the app | Kafka Connect + Debezium |
| Latency | Poll interval | Sub-second |
| Ordering | By `created_at` (close to commit order) | Exact commit order |
| Database load | Periodic queries | Log reading |
| Good for | Most services, moderate volume | High volume, many services, platform teams |

### Alternatives and related patterns

- **Spring Modulith event externalization**: persists application events in an event publication table in the same transaction and forwards them to Kafka/AMQP/JMS, with retry of incomplete publications. A packaged outbox for Spring applications.
- **Listen to yourself**: publish to Kafka first, and have the service's own consumer update the database. Works when the database write can be asynchronous.
- **Inbox pattern**: the consumer-side mirror of the outbox (the processed-events table in section 12).

Sagas and cross-service consistency built on these primitives are covered in [Microservices](09-microservices-spring-cloud.md).

---

## 16. Testing messaging

### Kafka with Testcontainers

```java
@SpringBootTest
@Import(TestcontainersConfig.class)            // Postgres + Kafka with @ServiceConnection (section 10)
class OrderPlacedFlowIT {

    @Autowired OrderService orderService;
    @Autowired KafkaTemplate<String, OrderPlaced> kafka;
    @Autowired InvoiceRepository invoices;

    @Test
    void placingAnOrderEventuallyCreatesAnInvoice() {
        OrderResponse order = orderService.place(new CreateOrderRequest(
            UUID.randomUUID(), List.of(new CreateOrderRequest.Item("SKU-1", 1, new BigDecimal("12.00")))));

        // Asynchronous: poll until the consumer has done its work (Awaitility)
        await().atMost(Duration.ofSeconds(10)).untilAsserted(() ->
            assertThat(invoices.findByOrderId(order.id())).isPresent());
    }

    @Test
    void malformedMessageEndsUpInDlt(@Autowired KafkaContainer kafkaContainer) {
        String bootstrap = kafkaContainer.getBootstrapServers();

        // Raw String producer: bypasses the JSON serializer so we can send a poison pill
        try (var producer = new KafkaProducer<String, String>(Map.of(
                ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrap),
                new StringSerializer(), new StringSerializer())) {
            producer.send(new ProducerRecord<>("orders.placed", "k", "{not json"));
        }

        // Raw String consumer on the dead-letter topic
        try (var consumer = new KafkaConsumer<String, String>(Map.of(
                ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrap,
                ConsumerConfig.GROUP_ID_CONFIG, "dlt-test",
                ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest"),
                new StringDeserializer(), new StringDeserializer())) {
            consumer.subscribe(List.of("orders.placed.DLT"));
            ConsumerRecord<String, String> dead =
                KafkaTestUtils.getSingleRecord(consumer, "orders.placed.DLT", Duration.ofSeconds(10));
            assertThat(dead.key()).isEqualTo("k");
        }
    }
}
```

Never use `Thread.sleep` to wait for consumers; use Awaitility with a timeout.

### `@EmbeddedKafka`

`spring-kafka-test` provides an in-JVM Kafka broker (KRaft mode in recent versions):

```java
@SpringBootTest(properties = "spring.kafka.bootstrap-servers=${spring.embedded.kafka.brokers}")
@EmbeddedKafka(partitions = 1, topics = { "orders.placed" })
class OrderPublisherTest { /* ... */ }
```

It starts faster than a container but is a different runtime from production. Testcontainers is the closer match; `@EmbeddedKafka` is fine for fast feedback on serialization and listener wiring.

### Unit-testing listeners

A listener is a plain method. Test the business logic by calling it directly with a constructed `OrderPlaced`, mocking collaborators with Mockito; leave broker behaviour (retries, DLT, serialization) to the integration tests above.

### RabbitMQ and JMS

Use `RabbitMQContainer` (Testcontainers, with `@ServiceConnection` support in Boot) and `ArtemisContainer` (Testcontainers `activemq` module). The `spring-rabbit-test` module also offers `@RabbitListenerTest` with spies and `RabbitListenerTestHarness` for verifying listener invocations.

---

## 17. Legacy you will still see

### `javax.persistence` and `javax.jms`

Code written for Spring Boot 2.x / Hibernate 5 imports `javax.persistence.*`, `javax.transaction.Transactional` and `javax.jms.*`. Spring Boot 3+ requires the `jakarta.*` equivalents; the migration is mostly a package rename (OpenRewrite recipes automate it). See [Jakarta EE and Quarkus](10-jakarta-ee-and-quarkus.md) for the history.

### Hibernate Criteria API and `Session`-centric code

```java
// Hibernate 3-5 legacy Criteria (removed in Hibernate 6)
List<Order> list = session.createCriteria(Order.class)
    .add(Restrictions.eq("status", OrderStatus.NEW))
    .list();
```

Replace with JPQL, the JPA Criteria API (`CriteriaBuilder`), Spring Data `Specification`s, or Hibernate's newer `HibernateCriteriaBuilder`. Also expect `session.save()`/`saveOrUpdate()`/`update()` (deprecated in Hibernate 6, removed in Hibernate 7: use `persist`/`merge`), `@Type(type = "...")` string-based custom types, and `hibernate-types` / `hypersistence-utils` for JSON (now native, section 4).

### `JdbcTemplate` everywhere

```java
List<Order> rows = jdbcTemplate.query(
    "SELECT * FROM orders WHERE status = ?", new Object[]{"NEW"}, orderRowMapper);
```

`JdbcTemplate` and `NamedParameterJdbcTemplate` are not deprecated and remain the right tool for batch operations; for new single-statement code `JdbcClient` is more readable. The `Object[]` argument variants shown above are deprecated in favour of varargs.

### XML transaction and DAO configuration

```xml
<tx:annotation-driven transaction-manager="transactionManager"/>
<bean id="orderDao" class="com.example.orders.HibernateOrderDao">
    <property name="sessionFactory" ref="sessionFactory"/>
</bean>
```

`HibernateTemplate`/`HibernateDaoSupport` (`org.springframework.orm.hibernate3/4/5`) are legacy Spring-specific wrappers; Spring Framework 7 removed the `orm.hibernate5` package and `HibernateTemplate` (its native Hibernate support, `LocalSessionFactoryBean` and `HibernateTransactionManager`, now lives in `org.springframework.orm.jpa.hibernate` and requires Hibernate ORM 7). Boot's auto-configuration, an injected `EntityManager` (or repositories) and `@Transactional` replace all of it.

### `getOne` and `findOne`

Spring Data's `getOne(id)` (deprecated) and `getById(id)` became `getReferenceById(id)`: it returns a lazy proxy and throws `EntityNotFoundException` only when accessed. `findOne(id)` from Spring Data 1.x is `findById(id)` returning `Optional`.

### `spring.jpa.hibernate.ddl-auto=update` in production

Many older services evolved their schema this way. Adopt Flyway with `baseline-on-migrate: true` and a `V1` script generated from the current production schema (`pg_dump --schema-only`), then switch to `validate`.

### Kafka: `ListenableFuture`, `SeekToCurrentErrorHandler`, ZooKeeper

- `KafkaTemplate.send` returned `ListenableFuture` before Spring Kafka 3.0; now `CompletableFuture`.
- `SeekToCurrentErrorHandler`, `RecoveringBatchErrorHandler` and `ErrorHandler`/`BatchErrorHandler` were replaced by `DefaultErrorHandler` and `CommonErrorHandler`.
- `@EnableKafka` is still valid but unnecessary with Boot.
- Kafka 4.0 removed ZooKeeper; clusters run in KRaft mode. Old docs mention `zookeeper.connect` and `--zookeeper` CLI flags.

### Spring Cloud Stream annotation model

`@EnableBinding`, `@StreamListener`, `@Input`/`@Output` were removed in favour of the functional model (`Consumer<T>`/`Function<T, R>` beans). See [Microservices](09-microservices-spring-cloud.md).

### JMS 1.1 boilerplate and `javax.jms` brokers

`ConnectionFactory`/`Session`/`MessageProducer` code with manual `close()` calls and `MessageListener` implementations wired in XML. `JmsTemplate` and `@JmsListener` replace it.

---

## 18. Best practices

1. **Flyway owns the schema**, Hibernate only validates it (`ddl-auto: validate`).
2. **Disable Open Session in View** (`spring.jpa.open-in-view: false`) and fetch explicitly per use case.
3. **All to-one associations `LAZY`**; fetch with join fetch, entity graphs, or projections.
4. **Set `hibernate.default_batch_fetch_size`** as a safety net against N+1.
5. **Return DTOs/records from services**, never entities from controllers.
6. **Use projections for read-only views** and `JdbcClient` for reports and bulk operations.
7. **`@Transactional` on service methods**, `readOnly = true` by default for query services; keep transactions short and free of remote calls.
8. **Use `@Version`** on aggregates that can be edited concurrently and map conflicts to `409`.
9. **Test against the production database engine** with Testcontainers and `@ServiceConnection`; at least one test per use case without a test-managed transaction.
10. **Never dual-write** to the database and a broker; use the outbox (or Modulith externalization).
11. **Every consumer is idempotent**; delivery is at-least-once.
12. **Key Kafka messages by aggregate ID** to keep per-entity ordering.
13. **Use `ErrorHandlingDeserializer`, explicit back-off, and a DLT**; alert on DLT traffic.
14. **Version event schemas** and evolve them additively.
15. **Size the connection pool deliberately** and account for all instances.

---

## 19. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Accessing a lazy association after the transaction ended | `LazyInitializationException: could not initialize proxy - no Session` | Fetch join / `@EntityGraph` / DTO projection inside the transaction |
| Relying on OSIV | Connections held for whole requests, hidden N+1 in JSON serialization | `spring.jpa.open-in-view: false`; map to DTOs in the service |
| N+1 selects | Hundreds of near-identical SELECTs per request, slow endpoints | Fetch join, entity graph, `default_batch_fetch_size`, projections |
| `@ManyToOne` left EAGER (the default) | Extra joins/selects on every query of the child | `fetch = FetchType.LAZY` |
| Collection fetch join with `Pageable` | `HHH90003004` warning, whole table loaded into memory | Page IDs first, then fetch by IDs; or batch fetching |
| Two `List` collections fetch-joined | `MultipleBagFetchException` or Cartesian explosion | One collection per query; `Set`; batch fetching |
| `@Enumerated(ORDINAL)` (the default) | Data corrupted after reordering enum constants | `EnumType.STRING` |
| `save()` with assigned IDs | Extra SELECT before every INSERT (merge) | Nullable `@Version`, `Persistable`, or `persist` |
| Self-invocation of `@Transactional` method | Annotation silently ignored | Call through another bean or use `TransactionTemplate` |
| Checked exception in `@Transactional` | Transaction commits despite the error | `rollbackFor = Exception.class` or throw unchecked |
| Swallowing an exception from an inner transactional call | `UnexpectedRollbackException` at commit | Let it propagate, or use `REQUIRES_NEW` for the inner call deliberately |
| `REQUIRES_NEW` under load | Pool exhaustion: threads wait for a second connection | Avoid nesting; size the pool; restructure |
| `@Modifying` bulk update then reading entities | Stale values from the persistence context | `clearAutomatically = true` / `flushAutomatically = true` |
| `ddl-auto=update` in production | Schema drift, missing renames, no history | Flyway + `validate` |
| Editing an applied Flyway migration | `Validate failed: Migration checksum mismatch` at startup | Revert; add a new migration |
| Repository tests on H2 | Pass in CI, fail on PostgreSQL in production | Testcontainers with the real engine |
| `@Transactional` test hides lazy-loading bugs | Tests green, production throws `LazyInitializationException` | Add non-transactional integration tests |
| Publishing to Kafka inside the DB transaction | Ghost events for rolled-back orders, or lost events | Transactional outbox |
| Non-idempotent consumer | Duplicate invoices/emails after rebalances or retries | Processed-events table or naturally idempotent updates |
| No `ErrorHandlingDeserializer` | Consumer stuck in an endless loop on one bad record | Configure it and treat `DeserializationException` as non-retryable |
| Default `DefaultErrorHandler` only | 10 immediate attempts then the record is logged and skipped (lost) | Back-off + `DeadLetterPublishingRecoverer` |
| More listener concurrency than partitions | Idle consumer threads | Partitions >= concurrency x instances |
| Slow processing per poll | Rebalance storms, duplicates (`max.poll.interval.ms` exceeded) | Fewer `max.poll.records`, faster handlers, async hand-off with care |
| JSON type headers with producer class names | Consumers fail when the producer renames a class | `spring.json.add.type.headers: false`, default type on the consumer |
| RabbitMQ listener exceptions requeued forever | Hot loop, CPU spike, same message redelivered | `default-requeue-rejected: false` + DLX |
| `Thread.sleep` in messaging tests | Flaky or slow tests | Awaitility |

---

## 20. Cheat sheet

```java
// ---- JdbcClient
jdbc.sql("SELECT * FROM orders WHERE id = :id").param("id", id).query(OrderRow.class).optional();
jdbc.sql("UPDATE orders SET status = :s WHERE id = :id").param("s", "PAID").param("id", id).update();

// ---- Entity essentials
@Entity @Table(name = "orders")
class Order {
    @Id UUID id;
    @Enumerated(EnumType.STRING) OrderStatus status;
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true) List<OrderItem> items;
    @Version Long version;
}
@ManyToOne(fetch = FetchType.LAZY) @JoinColumn(name = "order_id") Order order;

// ---- Repository
interface OrderRepository extends JpaRepository<Order, UUID> {
    List<OrderRow> findByCustomerIdOrderByCreatedAtDesc(UUID customerId);          // record projection
    Page<Order> findByStatus(OrderStatus status, Pageable pageable);
    @EntityGraph(attributePaths = "items") Optional<Order> findWithItemsById(UUID id);
    @Query("select o from Order o left join fetch o.items where o.id in :ids") List<Order> fetchAll(Collection<UUID> ids);
    @Modifying(clearAutomatically = true) @Query("update Order o set o.status = :s where o.id = :id") int setStatus(UUID id, OrderStatus s);
    Window<OrderRow> findFirst20ByStatusOrderByCreatedAtDescIdDesc(OrderStatus s, ScrollPosition p);
}

// ---- Transactions
@Service @Transactional(readOnly = true) class OrderService {
    @Transactional public void markPaid(UUID id) { orders.findById(id).orElseThrow().markPaid(); }
}
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT) void on(OrderPlaced e) { }
tx.executeWithoutResult(status -> { /* chunk */ em.flush(); em.clear(); });

// ---- Kafka
kafka.send("orders.placed", event.orderId().toString(), event);
@KafkaListener(topics = "orders.placed", groupId = "billing") void on(OrderPlaced e) { }
@Bean DefaultErrorHandler eh(KafkaTemplate<Object, Object> t) {
    return new DefaultErrorHandler(new DeadLetterPublishingRecoverer(t), new FixedBackOff(1_000L, 3));
}

// ---- RabbitMQ / JMS
rabbit.convertAndSend("orders", "order.placed", event);
@RabbitListener(queues = "billing.order-placed") void on(OrderPlaced e) { }
jms.convertAndSend("orders.placed", event);
@JmsListener(destination = "orders.placed") void on(OrderPlaced e) { }

// ---- Tests
@DataJpaTest @AutoConfigureTestDatabase(replace = Replace.NONE) @Import(TestcontainersConfig.class)
@Bean @ServiceConnection PostgreSQLContainer postgres() { return new PostgreSQLContainer("postgres:17-alpine"); }
await().atMost(Duration.ofSeconds(10)).untilAsserted(() -> assertThat(...).isPresent());
```

```yaml
spring:
  jpa: { open-in-view: false, hibernate: { ddl-auto: validate }, properties: { hibernate.default_batch_fetch_size: 32 } }
  kafka:
    producer: { acks: all }
    consumer:
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
logging.level: { org.hibernate.SQL: debug, org.hibernate.orm.jdbc.bind: trace }
```

| Task | Tool |
|---|---|
| Simple SQL query or update | `JdbcClient` |
| Batch inserts | `NamedParameterJdbcTemplate.batchUpdate` / Hibernate `jdbc.batch_size` with `SEQUENCE` IDs |
| CRUD on an aggregate | `JpaRepository` + entity domain methods |
| Read-only list or API view | Record projection / `select new` |
| Load aggregate + children | `@EntityGraph` or `join fetch` |
| Dynamic filters | `JpaSpecificationExecutor` + `Specification` |
| Deep pagination | `Window<T>` + `ScrollPosition.keyset()` |
| Bulk update/delete | `@Modifying @Query` or `JdbcClient` |
| Concurrent edits | `@Version` + retry or `409` |
| Lock a row for update | `@Lock(PESSIMISTIC_WRITE)` / `FOR UPDATE SKIP LOCKED` |
| Commit in chunks | `TransactionTemplate` + `flush`/`clear` |
| Side effect after commit | `@TransactionalEventListener(AFTER_COMMIT)` |
| Reliable event publishing | Outbox table + relay (or Debezium / Spring Modulith) |
| Schema change | Flyway `V<n>__desc.sql` |
| Repository test | `@DataJpaTest` + Testcontainers `@ServiceConnection` |
| Publish domain event to many services | Kafka topic keyed by aggregate ID |
| Work queue with routing | RabbitMQ exchange + queue + DLX |
| Retry Kafka record in order | `DefaultErrorHandler` + back-off + DLT |
| Retry Kafka record without blocking | `@RetryableTopic` + `@DltHandler` |
| Deduplicate messages | Processed-events table with unique key |
| Wait for async results in tests | Awaitility |

---

## 21. Official references

- [Spring Framework: Data Access (transactions, JDBC, `JdbcClient`, ORM)](https://docs.spring.io/spring-framework/reference/data-access.html)
- [Spring Framework: Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction.html)
- [Spring Framework: JMS](https://docs.spring.io/spring-framework/reference/integration/jms.html)
- [Spring Boot: Data (SQL databases, Flyway, Liquibase)](https://docs.spring.io/spring-boot/reference/data/index.html)
- [Spring Boot: Messaging](https://docs.spring.io/spring-boot/reference/messaging/index.html)
- [Spring Boot: Testcontainers support](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html)
- [Spring Data JPA reference](https://docs.spring.io/spring-data/jpa/reference/)
- [Spring Data JDBC reference](https://docs.spring.io/spring-data/relational/reference/)
- [Spring for Apache Kafka reference](https://docs.spring.io/spring-kafka/reference/)
- [Spring AMQP reference](https://docs.spring.io/spring-amqp/reference/)
- [Spring Modulith reference](https://docs.spring.io/spring-modulith/reference/)
- [Hibernate ORM documentation](https://hibernate.org/orm/documentation/)
- [Jakarta Persistence specification](https://jakarta.ee/specifications/persistence/)
- [Flyway documentation](https://documentation.red-gate.com/flyway)
- [Liquibase documentation](https://docs.liquibase.com/)
- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [RabbitMQ documentation](https://www.rabbitmq.com/docs)
- [Testcontainers for Java](https://java.testcontainers.org/)
