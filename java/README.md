# Java Reference

A reference series for modern Java on the server: the language and the JVM, the build and test toolchain, Spring (core, Boot, web, security, data, messaging, Cloud), Apache Camel, Jakarta EE and Quarkus.
Every guide stands on its own, but they share a baseline, a format and a running example, and they link to each other instead of repeating topics.

## Reading order

| # | Guide | Read it when you… |
|---|---|---|
| 01 | [Java language](01-java-language.md) | need the language itself: types, OOP, records, sealed types, pattern matching, generics, collections, lambdas, streams, exceptions, I/O, `java.time`, and what changed from Java 8 to 25 |
| 02 | [Concurrency and the JVM](02-concurrency-and-jvm.md) | run work in parallel (executors, `CompletableFuture`, virtual threads, structured concurrency) or need to understand, monitor and tune the JVM (GC, JIT, JFR, heap dumps, containers) |
| 03 | [Build tools: Maven and Gradle](03-build-tools-maven-gradle.md) | set up or fix a build: dependencies, BOMs, plugins, multi-module projects, version catalogs, publishing; includes a Maven-to-Gradle mapping |
| 04 | [Testing, logging and essential libraries](04-testing-logging-libraries.md) | write tests (JUnit, AssertJ, Mockito, Testcontainers), configure logging (SLF4J, Logback, Log4j2, MDC, JSON logs), or use Jackson, Lombok and MapStruct |
| 05 | [Spring core and Spring Boot](05-spring-core-and-boot.md) | start with Spring: IoC and DI, configuration, profiles, AOP, auto-configuration, Actuator, then package and ship (layered jars, container images, native images, CDS/AOT) |
| 06 | [Spring Web and Security](06-spring-web-and-security.md) | build or call HTTP APIs (MVC, validation, ProblemDetail, `RestClient`, HTTP interfaces, OpenAPI, WebFlux in brief) and secure them (filter chain, JWT, OAuth2, method security) |
| 07 | [Spring data and messaging](07-spring-data-and-messaging.md) | talk to a database (`JdbcClient`, JPA/Hibernate, Spring Data, transactions, Flyway) or a broker (Kafka, JMS, RabbitMQ, transactional outbox) |
| 08 | [Apache Camel](08-apache-camel.md) | integrate systems with routes and Enterprise Integration Patterns: components, error handling, Camel on Spring Boot, testing, Camel JBang |
| 09 | [Microservices with Spring Cloud](09-microservices-spring-cloud.md) | split a system into services: discovery, Gateway, Config, Resilience4j, observability, Spring Cloud Stream, sagas, Kubernetes |
| 10 | [Jakarta EE and Quarkus](10-jakarta-ee-and-quarkus.md) | work outside Spring: Jakarta EE specs (CDI, REST, Persistence, Data), MicroProfile, app servers, Quarkus; ends with a Spring Boot vs Quarkus vs Jakarta EE comparison |

Suggested paths:

- **New to Java**: 01 → 02 → 03 → 04, then 05 onwards.
- **Know Java, new to Spring**: 03 → 04 → 05 → 06 → 07, then 09.
- **Integration work**: 05 → 07 → 08.
- **Choosing a framework**: 05, then 10 §22 (comparison table).

## Conventions used in every guide

- **Baseline (snapshot, December 2026)**: Java 25 LTS, Spring Boot 4 / Spring Framework 7 / Spring Security 7, Spring Cloud 2025.1, Hibernate 7, Jackson 3 (with Spring Boot 4), Jakarta EE 11, Quarkus 3, Camel 4, JUnit (Jupiter API), Mockito 5, Testcontainers 2, Maven 3.9 (Maven 4 was still at release candidates at the time of writing) and Gradle 9 with the Kotlin DSL. Version numbers in snippets are a snapshot: check for newer releases before copying them.
- **Modern first**: older approaches (`javax.*`, XML configuration, `RestTemplate`, `WebSecurityConfigurerAdapter`, JUnit 4, Jackson 2 setups, Testcontainers 1.x) appear only in a short *Legacy you will still see* section, so you can recognize them in existing code.
- **Version notes**: where an API is new (Spring Boot 4 modules and starters, Framework 7 resilience and API versioning, preview Java features such as structured concurrency), the guide says so in a *Version note* and tells you what to check. These guides were written from knowledge, not compiled against each release: treat flagged details as pointers to the reference docs.
- **Structure**: each guide has a table of contents, numbered sections, then *Common pitfalls* (pitfall / symptom / fix), a *Cheat sheet* and *Official references*.
- **Running example**: from 04 onwards, examples use a small **orders service** in `com.example.orders`: `Order`, `OrderItem`, `OrderStatus` (`NEW`, `PAID`, `SHIPPED`, `CANCELLED`), `OrderController`, `OrderService`, `OrderRepository`, request/response records (`CreateOrderRequest`, `OrderResponse`) and an `OrderPlaced` event that the messaging, Camel and Spring Cloud guides route between services.

## Quick start: the shape of a Spring Boot service

```java
// Domain and DTOs (01, 07)
public record CreateOrderRequest(@NotNull UUID customerId, @NotEmpty List<@Valid OrderItemRequest> items) {}
public record OrderResponse(UUID id, UUID customerId, OrderStatus status, BigDecimal total, Instant createdAt) {}

// Persistence (07)
public interface OrderRepository extends JpaRepository<Order, UUID> {
    List<Order> findByCustomerIdOrderByCreatedAtDesc(UUID customerId);
}

// Service: transactions and events (05, 07)
@Service
public class OrderService {
    private final OrderRepository orders;
    private final ApplicationEventPublisher events;

    public OrderService(OrderRepository orders, ApplicationEventPublisher events) {   // constructor injection
        this.orders = orders;
        this.events = events;
    }

    @Transactional
    public OrderResponse place(CreateOrderRequest request) {
        Order order = orders.save(Order.from(request));
        events.publishEvent(new OrderPlaced(order.getId(), order.getCustomerId(), order.getTotal(), Instant.now()));
        return OrderResponse.from(order);
    }
}

// Web layer: validation and errors as ProblemDetail (06)
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    private final OrderService service;

    public OrderController(OrderService service) { this.service = service; }

    @PostMapping
    public ResponseEntity<OrderResponse> create(@Valid @RequestBody CreateOrderRequest request) {
        OrderResponse created = service.place(request);
        return ResponseEntity.created(URI.create("/api/orders/" + created.id())).body(created);
    }
}

// Test: real database in a container (04, 07)
@SpringBootTest
@Testcontainers
class OrderServiceIT {
    @Container @ServiceConnection
    static PostgreSQLContainer postgres = new PostgreSQLContainer("postgres:17-alpine");

    @Autowired OrderService service;

    @Test
    void placesOrder() {
        var response = service.place(new CreateOrderRequest(UUID.randomUUID(), List.of(new OrderItemRequest("SKU-1", 2))));
        assertThat(response.status()).isEqualTo(OrderStatus.NEW);
    }
}
```

From there: secure it (06), publish `OrderPlaced` to Kafka through an outbox (07), route it with Camel (08), put it behind a gateway with tracing (09), and package it as a container or native image (05).
