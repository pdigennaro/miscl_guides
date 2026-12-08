# Architecture and Design: Principles, Patterns, DDD, Modular Monoliths and JMH

This guide is about how to shape Java code so that it stays easy to change: design principles applied with modern language features, the Gang of Four patterns that still earn their keep (rewritten with records, sealed types and lambdas), architectural styles (layered, hexagonal, clean) and how to package code by feature, Domain-Driven Design at the tactical and strategic level, and the modular monolith with Spring Modulith.
It then covers how to *enforce* an architecture (ArchUnit, Spring Modulith verification, JPMS), conventions for errors and APIs, how to measure performance with JMH instead of guessing, and ends with a step-by-step refactoring of the **orders service** (`com.example.orders`) from an anemic layered design to ports and adapters.

It assumes the language features from [Java language](01-java-language.md) (records, sealed types, pattern matching), Spring basics from [Spring core and Boot](05-spring-core-and-boot.md), and persistence and messaging from [Spring data and messaging](07-spring-data-and-messaging.md). Splitting a system into services is in [Microservices with Spring Cloud](09-microservices-spring-cloud.md); this guide stays inside one deployable.

> **Versions are a snapshot (December 2026):** Java 25 LTS, Spring Boot 4.x / Spring Framework 7.x, Spring Modulith 2.x (2.0 was the first line on Boot 4; later 2.x minors added features), ArchUnit 1.5.x, JMH 1.37, JUnit 6 (Jupiter API), Jackson 3, Testcontainers 2.x. At the time of writing the latest releases were Spring Boot 4.2 and Framework 7.1. Check each project's release notes before copying version-specific details.

## Table of Contents

1. [Why architecture, and how much of it](#1-why-architecture-and-how-much-of-it)
2. [Design principles in modern Java](#2-design-principles-in-modern-java)
3. [Creational patterns: factory, builder, singleton](#3-creational-patterns-factory-builder-singleton)
4. [Structural patterns: adapter, decorator, facade, proxy](#4-structural-patterns-adapter-decorator-facade-proxy)
5. [Behavioural patterns: strategy, command, observer, template method, state](#5-behavioural-patterns-strategy-command-observer-template-method-state)
6. [Visitor vs pattern matching](#6-visitor-vs-pattern-matching)
7. [Architectural styles: layered, hexagonal, onion, clean](#7-architectural-styles-layered-hexagonal-onion-clean)
8. [Package by layer vs package by feature](#8-package-by-layer-vs-package-by-feature)
9. [DDD tactical patterns: entities, value objects, aggregates](#9-ddd-tactical-patterns-entities-value-objects-aggregates)
10. [DDD tactical patterns: domain events, repositories, services](#10-ddd-tactical-patterns-domain-events-repositories-services)
11. [DDD strategic design: bounded contexts and context mapping](#11-ddd-strategic-design-bounded-contexts-and-context-mapping)
12. [Modular monolith with Spring Modulith: modules](#12-modular-monolith-with-spring-modulith-modules)
13. [Spring Modulith: events and the publication registry](#13-spring-modulith-events-and-the-publication-registry)
14. [Spring Modulith: testing and documentation](#14-spring-modulith-testing-and-documentation)
15. [Enforcing architecture with ArchUnit](#15-enforcing-architecture-with-archunit)
16. [Enforcing boundaries with JPMS and build modules](#16-enforcing-boundaries-with-jpms-and-build-modules)
17. [Error-handling conventions](#17-error-handling-conventions)
18. [API design conventions](#18-api-design-conventions)
19. [Measuring performance with JMH](#19-measuring-performance-with-jmh)
20. [Refactoring walkthrough: from anemic layers to hexagonal](#20-refactoring-walkthrough-from-anemic-layers-to-hexagonal)
21. [Legacy you will still see](#21-legacy-you-will-still-see)
22. [Best practices](#22-best-practices)
23. [Common pitfalls](#23-common-pitfalls)
24. [Cheat sheet](#24-cheat-sheet)
25. [Official references](#25-official-references)

---

## 1. Why architecture, and how much of it

Architecture is the set of decisions that are expensive to change later: how code is split into parts, which part may depend on which, where business rules live, and how the system talks to the outside world (HTTP, databases, brokers). Good architecture does not mean many layers or many patterns. It means that a typical change (a new rule for cancelling orders, a new payment provider, a new field in the API) touches a small, predictable set of files, and that you can test the important logic without starting a database.

The forces you are balancing:

| Force | Pushes towards | Cost if overdone |
|---|---|---|
| Changeability | Clear boundaries, small modules, dependencies pointing inwards | Indirection, more types, more files per feature |
| Testability | Pure domain code, ports you can fake | Interfaces with one implementation "just for tests" |
| Simplicity | Fewer layers, direct calls, framework conventions | Business rules leak into controllers and SQL |
| Team autonomy | Modules owned by teams, explicit APIs between them | Coordination overhead for cross-module changes |
| Performance | Fewer hops and mappings, batch-friendly data access | Leaky abstractions, domain shaped around tables |

Rules of thumb used throughout this guide:

- **Match the structure to the complexity of the domain.** A CRUD admin service with no rules is fine as controller -> repository. An order lifecycle with pricing, stock reservation, payment and cancellation rules deserves a real domain model.
- **Boundaries first, layers second.** Splitting by business capability (orders, inventory, billing) matters more than splitting by technical layer inside each capability.
- **Make the important rules executable.** Dependency rules written on a wiki decay; rules written as an ArchUnit or Spring Modulith test fail the build.
- **Measure before optimizing.** Architectural choices made "for performance" without measurements usually cost changeability and buy nothing (section 19).

The decision ladder for a growing system:

| Stage | Structure | Enforcement |
|---|---|---|
| Small service, one team | One module, package by feature, thin layers | Code review, a few ArchUnit rules |
| Larger service, several sub-domains | Modular monolith: one deployable, explicit application modules | Spring Modulith `verify()`, ArchUnit, maybe build modules |
| Several teams with independent release needs | Microservices for the parts that truly need it | Network boundaries, contracts, see [Microservices](09-microservices-spring-cloud.md#1-microservices-trade-offs-and-when-not-to) |

A modular monolith is the default worth starting from: you get most of the boundary benefits of services without distributed transactions, network failures or a platform team. Extracting a well-isolated module into a service later is far easier than merging tangled services back.

---

## 2. Design principles in modern Java

The classic principles still hold, but modern Java changes how you apply them: records make immutable values cheap, sealed types make closed hierarchies explicit, lambdas make one-method abstractions nearly free, and pattern matching makes "switch on type" safe.

### SOLID, briefly and practically

| Principle | What it means in practice | Modern Java angle |
|---|---|---|
| **S**ingle responsibility | A class has one reason to change: one actor or concern | Small records and focused services; split "god services" by use case |
| **O**pen/closed | Add behaviour by adding code, not editing a central `if` chain | Strategy as lambdas or Spring beans; sealed types for *closed* sets where exhaustive `switch` is the better trade-off |
| **L**iskov substitution | A subtype must honour the supertype's contract | Prefer composition; `final` classes and records cannot be subclassed at all |
| **I**nterface segregation | Clients depend only on what they use | Small functional interfaces (`Supplier<T>`, `Clock`, custom one-method ports) |
| **D**ependency inversion | High-level policy does not depend on low-level detail; both depend on abstractions owned by the policy | Ports defined in the domain, adapters in infrastructure (section 7) |

Open/closed has a subtle twist in modern Java. There are two ways to extend behaviour:

- **Open set of types, fixed operations** (classic OO): new payment providers keep appearing; each implements `PaymentGateway`. Adding a type is easy; adding an operation means touching every implementation.
- **Closed set of types, open operations** (data-oriented): an order is `New`, `Paid`, `Shipped` or `Cancelled` and that list rarely changes; but you keep adding operations (render, price, audit). A sealed interface plus exhaustive `switch` makes adding an operation one new method, and the compiler flags every switch when a new type does appear.

Choose per hierarchy; neither is "more correct".

### Dependency inversion without a framework

```java
package com.example.orders.domain;

// The domain owns the abstraction it needs...
public interface PaymentGateway {
    PaymentResult charge(UUID orderId, Money amount);
}

// ...and the policy depends only on it.
public final class PayOrder {
    private final Orders orders;
    private final PaymentGateway payments;

    public PayOrder(Orders orders, PaymentGateway payments) {
        this.orders = orders;
        this.payments = payments;
    }

    public void pay(OrderId id) {
        Order order = orders.get(id);
        PaymentResult result = payments.charge(id.value(), order.total());
        order.markPaid(result.reference());
        orders.save(order);
    }
}
```

The Stripe or bank adapter lives in another package and implements `PaymentGateway`. Spring wires them together, but `PayOrder` does not know Spring exists. That is the whole of dependency inversion; everything else is packaging.

### Composition over inheritance

Inheritance couples the subclass to the superclass's implementation, not only its contract (the "fragile base class" problem). Prefer holding a collaborator and delegating:

```java
// Inheritance: every change in ArrayList's internals can break this, and
// addAll() may or may not call add() depending on the JDK implementation.
class CountingList<E> extends ArrayList<E> {
    int added;
    @Override public boolean add(E e) { added++; return super.add(e); }
    @Override public boolean addAll(Collection<? extends E> c) { added += c.size(); return super.addAll(c); }
}

// Composition: depends only on the List contract.
final class CountingList<E> extends AbstractList<E> {
    private final List<E> delegate;
    private int added;

    CountingList(List<E> delegate) { this.delegate = delegate; }

    @Override public E get(int index) { return delegate.get(index); }
    @Override public int size() { return delegate.size(); }
    @Override public void add(int index, E element) { added++; delegate.add(index, element); }
    @Override public E remove(int index) { return delegate.remove(index); }
    @Override public E set(int index, E element) { return delegate.set(index, element); }
    int added() { return added; }
}
```

When inheritance is fine: abstract base classes inside one module that you control (a `JdbcRepositorySupport` with shared helpers), framework extension points designed for it, and sealed hierarchies where the permitted subtypes are known.

Make classes `final` by default (records already are). Opening a class for extension is a design decision: document what subclasses may override.

### Immutability

Immutable objects are thread-safe, can be shared and cached freely, make `equals`/`hashCode` stable, and remove a whole class of "who changed this?" bugs. In modern Java:

```java
// A value: immutable, validated, with value equality. One line plus invariants.
public record Money(BigDecimal amount, Currency currency) {
    public Money {
        Objects.requireNonNull(amount, "amount");
        Objects.requireNonNull(currency, "currency");
        if (amount.scale() > currency.getDefaultFractionDigits()) {
            throw new IllegalArgumentException("too many decimals for " + currency + ": " + amount);
        }
    }

    public static Money of(String amount, String currency) {
        return new Money(new BigDecimal(amount), Currency.getInstance(currency));
    }

    public Money plus(Money other) {
        requireSameCurrency(other);
        return new Money(amount.add(other.amount), currency);
    }

    public Money times(int quantity) {
        return new Money(amount.multiply(BigDecimal.valueOf(quantity)), currency);
    }

    private void requireSameCurrency(Money other) {
        if (!currency.equals(other.currency)) {
            throw new IllegalArgumentException("currency mismatch: " + currency + " vs " + other.currency);
        }
    }
}
```

Later snippets assume a few more helpers on `Money` in the same style (`zero`, `minus`, `percent`, `min`); they are omitted to keep examples short.

Points to remember:

- A record is only *shallowly* immutable. Copy mutable components in the compact constructor: `items = List.copyOf(items);`.
- `BigDecimal.equals` compares scale (`2.0` is not equal to `2.00`). Normalize scale in the constructor (`amount.setScale(2, RoundingMode.UNNECESSARY)`) if values arrive with different scales, or the record's equality will surprise you.
- Not everything should be immutable. Entities with a lifecycle (an `Order` going NEW -> PAID -> SHIPPED) are naturally mutable objects with controlled state transitions; make their *parts* immutable values.

### Other principles that pay off

| Principle | Meaning | Example |
|---|---|---|
| Tell, don't ask | Ask an object to do something rather than pulling its data out and deciding for it | `order.cancel(reason)` instead of `if (order.getStatus() == NEW) order.setStatus(CANCELLED)` |
| Make illegal states unrepresentable | Use types so invalid combinations cannot be constructed | A sealed `PaymentState` with `Unpaid` and `Paid(String reference, Instant at)` instead of nullable `paidAt` + `reference` fields |
| Parse, don't validate | Convert raw input into a type that carries the proof of validity | `EmailAddress.parse(String)` returning a record; downstream code takes `EmailAddress`, never `String` |
| Least knowledge (Law of Demeter) | Talk to direct collaborators, not to their internals | `order.total()` instead of `order.getItems().stream().map(...)...` in the controller |
| YAGNI | Do not build extension points for imagined requirements | One `PaymentGateway` implementation is fine; do not add a plugin system |
| Explicit dependencies | All collaborators arrive through the constructor | No static `ServiceLocator.get(...)`, no field injection; see [DI styles](05-spring-core-and-boot.md#3-dependency-injection-styles) |
| Pass time and randomness in | Inject `Clock` and ID generators so tests are deterministic | `Instant.now(clock)` instead of `Instant.now()` |

"Make illegal states unrepresentable" with sealed types and records:

```java
public sealed interface PaymentState {
    record Unpaid() implements PaymentState {}
    record Paid(String reference, Instant paidAt) implements PaymentState {}
    record Refunded(String reference, Instant refundedAt, Money amount) implements PaymentState {}
}

// No null checks: the type says which data exists.
String describe(PaymentState state) {
    return switch (state) {
        case PaymentState.Unpaid u -> "awaiting payment";
        case PaymentState.Paid(var ref, var at) -> "paid (" + ref + ") at " + at;
        case PaymentState.Refunded(var ref, var at, var amount) -> "refunded " + amount.amount() + " at " + at;
    };
}
```

The language details (exhaustiveness, record patterns, unnamed variables `_`) are in [Pattern matching](01-java-language.md#10-pattern-matching-instanceof-switch-and-record-patterns) and [Sealed types](01-java-language.md#9-sealed-types).

---

## 3. Creational patterns: factory, builder, singleton

The Gang of Four catalogue (1994) was written for C++ and Smalltalk. Some patterns are now language features (iterator, the `for-each` loop; observer, events and reactive streams), some are framework features (singleton and abstract factory, the Spring container), and some still matter as vocabulary. The table maps them to modern Java:

| Pattern | Still useful? | Modern form |
|---|---|---|
| Factory method / static factory | Yes, constantly | `static of(...)`, `from(...)`, `parse(...)` on records and value types |
| Abstract factory | Rarely by hand | DI container; a `Supplier<T>` or a factory bean |
| Builder | Yes, for many optional parameters | Static nested builder, or a record + "wither" methods |
| Singleton | As a *scope*, not a pattern | Spring singleton bean; `enum` singleton for stateless utilities |
| Prototype | Rarely | Copy constructors, record `with` methods |
| Adapter | Yes | Ports and adapters (section 7), method references |
| Decorator | Yes | Wrapping interface implementations, `Function.andThen`, Spring AOP |
| Facade | Yes | Application services and module APIs |
| Proxy | Mostly via frameworks | Spring AOP proxies, `java.lang.reflect.Proxy` |
| Composite | Sometimes | Sealed recursive types (expression trees) |
| Strategy | Yes, constantly | Lambdas, `Map<Key, Strategy>`, Spring beans collected into a map |
| Command | Yes | Records describing intent + handlers |
| Observer | Via frameworks | Application events, domain events, `Flow` (reactive streams) |
| Template method | Less often | Higher-order functions (pass the varying step as a lambda) |
| State | Yes | Sealed types + `switch`, or enum with behaviour |
| Chain of responsibility | Yes | Servlet filters, interceptors, `List<Handler>` |
| Visitor | Much less | Pattern matching over sealed types (section 6) |
| Iterator | Built in | `Iterable`, streams |

### Static factory methods

Prefer named static factories over public constructors when the name adds meaning, when you may return a cached instance or a subtype, or when parsing input:

```java
public record OrderId(UUID value) {
    public OrderId { Objects.requireNonNull(value, "value"); }

    public static OrderId newId() { return new OrderId(UUID.randomUUID()); }
    public static OrderId of(UUID value) { return new OrderId(value); }
    public static OrderId parse(String text) { return new OrderId(UUID.fromString(text)); }

    @Override public String toString() { return value.toString(); }
}
```

Common naming conventions from the JDK: `of` (from parts), `from` (conversion from another type), `parse` (from text), `valueOf`, `getInstance`/`newInstance`, `copyOf`.

A factory that picks an implementation:

```java
public sealed interface ShippingQuote permits FlatRate, WeightBased, FreeShipping {
    Money cost();

    static ShippingQuote forOrder(Money orderTotal, int grams, Money freeThreshold) {
        if (orderTotal.amount().compareTo(freeThreshold.amount()) >= 0) return new FreeShipping(orderTotal.currency());
        if (grams <= 2_000) return new FlatRate(new Money(new BigDecimal("4.90"), orderTotal.currency()));
        return new WeightBased(grams, orderTotal.currency());
    }
}
```

### Builder

A builder is worth it when a type has many optional parameters or when construction has several steps. For a record with two or three required fields, the canonical constructor is enough.

```java
public record OrderSearch(UUID customerId, Set<OrderStatus> statuses, Instant from, Instant to,
                          int pageSize, String sort) {

    public OrderSearch {
        statuses = Set.copyOf(statuses);            // defensive copy, also rejects nulls
        if (pageSize < 1 || pageSize > 200) throw new IllegalArgumentException("pageSize 1..200");
    }

    public static Builder builder() { return new Builder(); }

    public static final class Builder {
        private UUID customerId;
        private Set<OrderStatus> statuses = EnumSet.allOf(OrderStatus.class);
        private Instant from = Instant.EPOCH;
        private Instant to = Instant.MAX;
        private int pageSize = 20;
        private String sort = "createdAt,desc";

        private Builder() {}

        public Builder customer(UUID id) { this.customerId = id; return this; }
        public Builder statuses(OrderStatus... s) { this.statuses = EnumSet.copyOf(List.of(s)); return this; }
        public Builder between(Instant from, Instant to) { this.from = from; this.to = to; return this; }
        public Builder pageSize(int n) { this.pageSize = n; return this; }
        public Builder sort(String sort) { this.sort = sort; return this; }

        public OrderSearch build() { return new OrderSearch(customerId, statuses, from, to, pageSize, sort); }
    }
}

var search = OrderSearch.builder()
        .customer(customerId)
        .statuses(OrderStatus.NEW, OrderStatus.PAID)
        .pageSize(50)
        .build();
```

For small records, "wither" methods are often clearer than a builder:

```java
public record RetryPolicy(int maxAttempts, Duration initialDelay, double multiplier) {
    public static final RetryPolicy DEFAULT = new RetryPolicy(3, Duration.ofMillis(200), 2.0);

    public RetryPolicy withMaxAttempts(int n) { return new RetryPolicy(n, initialDelay, multiplier); }
    public RetryPolicy withInitialDelay(Duration d) { return new RetryPolicy(maxAttempts, d, multiplier); }
}

var policy = RetryPolicy.DEFAULT.withMaxAttempts(5);
```

> **Version note:** "derived record creation" (`policy with { maxAttempts = 5; }`) has been discussed as a JEP draft for future Java versions. It is not part of Java 25; write wither methods by hand (or generate them) until it ships.

Lombok's `@Builder` and `@With` generate the same code; see [Lombok](04-testing-logging-libraries.md#18-lombok) for when that is worth an annotation processor.

### Singleton

In a Spring application, "singleton" is a bean scope: the container creates one instance and injects it everywhere. You almost never need a hand-written singleton, and static singletons hurt testability (you cannot substitute them).

When you do need one outside a container (a stateless utility, a JVM-wide registry), an `enum` is the simplest thread-safe, serialization-safe form:

```java
public enum Slugifier {
    INSTANCE;

    private static final Pattern NON_ALNUM = Pattern.compile("[^a-z0-9]+");

    public String slugify(String text) {
        return NON_ALNUM.matcher(text.toLowerCase(Locale.ROOT)).replaceAll("-").replaceAll("(^-|-$)", "");
    }
}
```

For lazily created expensive state, the holder idiom (`private static class Holder { static final X INSTANCE = new X(); }`) relies on class initialization being lazy and thread-safe. Java 25 also has **stable values** (`StableValue`) as a preview API for lazily initialized constants; treat it as preview (JEP 502) and see [The Java Memory Model](02-concurrency-and-jvm.md#9-the-java-memory-model) before relying on it.

---

## 4. Structural patterns: adapter, decorator, facade, proxy

### Adapter

An adapter makes one interface look like another. In a hexagonal architecture, *every* piece of infrastructure is an adapter: it implements a port owned by the domain using some external API.

```java
// Port, owned by the domain
public interface PaymentGateway {
    PaymentResult charge(UUID orderId, Money amount);
}

// Adapter: translates to an external provider's client (an HTTP interface, see guide 06)
@Component
class AcmePayAdapter implements PaymentGateway {
    private final AcmePayClient client;

    AcmePayAdapter(AcmePayClient client) { this.client = client; }

    @Override
    public PaymentResult charge(UUID orderId, Money amount) {
        var response = client.createCharge(new AcmeChargeRequest(
                orderId.toString(),
                amount.amount().movePointRight(2).longValueExact(),    // Acme wants minor units
                amount.currency().getCurrencyCode()));
        return switch (response.status()) {
            case "succeeded" -> new PaymentResult.Approved(response.id());
            case "declined" -> new PaymentResult.Declined(response.declineCode());
            default -> throw new PaymentProviderException("unexpected status " + response.status());
        };
    }
}
```

The adapter is the only place that knows Acme's JSON shape, minor units and status strings. When you switch provider, you write a new adapter and the domain does not change.

For single-method interfaces, a method reference is an adapter:

```java
Clock clock = Clock.systemUTC();
Supplier<Instant> now = clock::instant;          // adapts Clock to Supplier<Instant>
```

### Decorator

A decorator wraps an object with the same interface to add behaviour: logging, metrics, caching, retries. It is composition in its purest form.

```java
final class MeteredPaymentGateway implements PaymentGateway {
    private final PaymentGateway delegate;
    private final Timer timer;

    MeteredPaymentGateway(PaymentGateway delegate, MeterRegistry registry) {
        this.delegate = delegate;
        this.timer = Timer.builder("payments.charge").register(registry);
    }

    @Override
    public PaymentResult charge(UUID orderId, Money amount) {
        return timer.record(() -> delegate.charge(orderId, amount));
    }
}

// Wire the decorated instance explicitly
@Configuration
class PaymentConfig {
    @Bean
    PaymentGateway paymentGateway(AcmePayClient client, MeterRegistry registry) {
        return new MeteredPaymentGateway(new AcmePayAdapter(client), registry);
    }
}
```

(If `AcmePayAdapter` is also a `@Component`, you would have two `PaymentGateway` beans; either drop `@Component` from it as here, or mark the decorated bean `@Primary`.)

Functional decorators compose with `andThen`/`compose`:

```java
Function<String, String> normalize = String::strip;
Function<String, String> pipeline = normalize.andThen(s -> s.toLowerCase(Locale.ROOT)).andThen(Slugifier.INSTANCE::slugify);
```

Spring AOP (`@Transactional`, `@Cacheable`, `@Retryable`, custom aspects) is decoration applied by a proxy; see [AOP](05-spring-core-and-boot.md#12-aop-aspects-and-proxies). Prefer an explicit decorator when the behaviour is specific to one interface; use an aspect when it is cross-cutting and annotation-driven.

### Facade

A facade gives a simple entry point to a subsystem. In this guide's terms, an **application service** (use case) is a facade over the domain, and a **module API** in a modular monolith is a facade over the module's internals:

```java
// The only public type the 'inventory' module exposes to other modules
@Service
public class InventoryApi {
    private final StockLedger ledger;
    private final ReservationPolicy policy;
    private final ReservationRepository reservations;

    InventoryApi(StockLedger ledger, ReservationPolicy policy, ReservationRepository reservations) {
        this.ledger = ledger;
        this.policy = policy;
        this.reservations = reservations;
    }

    @Transactional
    public ReservationResult reserve(UUID orderId, List<StockLine> lines) {
        // coordinates several internal classes; callers see one method
        ...
    }
}
```

### Proxy

A proxy controls access to an object with the same interface: lazy loading (Hibernate's entity proxies), remote calls (HTTP interface clients), security and transactions (Spring AOP). You rarely write one by hand, but you need to understand them because of their limits:

- Spring proxies intercept only calls that come *through the proxy*. A `this.method()` call inside the same bean skips `@Transactional`, `@Cacheable` and `@Async` (see [Transactions](07-spring-data-and-messaging.md#8-transactions)).
- JDK dynamic proxies (`java.lang.reflect.Proxy`) work only for interfaces; CGLIB/ByteBuddy subclass proxies cannot intercept `final` methods.
- Hibernate lazy proxies make `getClass()` and `instanceof` checks against the entity class unreliable; compare by ID and use `Hibernate.getClass(entity)` if you must.

---

## 5. Behavioural patterns: strategy, command, observer, template method, state

### Strategy

A strategy is an interchangeable algorithm behind an interface. With lambdas, a strategy is often just a `Function` or a custom functional interface:

```java
@FunctionalInterface
public interface DiscountPolicy {
    Money discountFor(Order order);

    DiscountPolicy NONE = order -> Money.zero(order.total().currency());

    static DiscountPolicy percentage(int percent) {
        return order -> order.total().percent(percent);
    }

    default DiscountPolicy cappedAt(Money max) {
        return order -> Money.min(discountFor(order), max);
    }
}

DiscountPolicy blackFriday = DiscountPolicy.percentage(20).cappedAt(Money.of("50.00", "EUR"));
```

When strategies are Spring beans selected at runtime (by country, by payment method), inject them all and index them:

```java
public interface PaymentGateway {
    PaymentMethod method();                          // each implementation says what it handles
    PaymentResult charge(UUID orderId, Money amount);
}

@Component
class PaymentGateways {
    private final Map<PaymentMethod, PaymentGateway> byMethod;

    PaymentGateways(List<PaymentGateway> gateways) {
        this.byMethod = gateways.stream()
                .collect(Collectors.toUnmodifiableMap(PaymentGateway::method, Function.identity()));
        // toUnmodifiableMap throws on duplicate keys: two gateways for one method fail at startup
    }

    PaymentGateway forMethod(PaymentMethod method) {
        var gateway = byMethod.get(method);
        if (gateway == null) throw new IllegalArgumentException("no gateway for " + method);
        return gateway;
    }
}
```

This replaces a growing `switch (method)` in a service: adding a method is a new class, nothing else changes (open/closed). If you also want the compiler to check that every enum constant has a gateway, validate it at startup: `EnumSet.complementOf(EnumSet.copyOf(byMethod.keySet()))` should be empty.

### Command

A command packages a request as an object. Records make commands one-liners, and they serve as the input type of an application service:

```java
public sealed interface OrderCommand {
    record PlaceOrder(UUID customerId, List<Item> items) implements OrderCommand {
        public record Item(String sku, int quantity) {}
    }
    record PayOrder(OrderId orderId, PaymentMethod method) implements OrderCommand {}
    record CancelOrder(OrderId orderId, String reason) implements OrderCommand {}
}
```

Benefits: commands can be validated, logged, queued, retried and serialized; handlers are easy to test; the same command can arrive from REST, a message listener or a batch job. You do not need a "command bus" framework: one application service method per command is enough for most systems.

### Observer

Observer (publish/subscribe inside the process) is built into Spring as application events, and into DDD as domain events. Publishers do not know their listeners, which decouples modules:

```java
// Publisher
events.publishEvent(new OrderPlaced(order.id().value(), order.customerId(), order.total().amount(), clock.instant()));

// Listener in another module
@Component
class LoyaltyPoints {
    @EventListener
    void on(OrderPlaced event) { /* award points */ }
}
```

The details (sync vs async, `@TransactionalEventListener`, ordering) are in [Application events](05-spring-core-and-boot.md#11-application-events); reliable delivery with a persistent registry is in section 13. Hand-rolled `List<Listener>` observers are still fine inside a single class or library, but use `CopyOnWriteArrayList` if listeners can be added concurrently, and decide explicitly what happens when one listener throws.

### Template method

The classic template method puts the algorithm skeleton in an abstract base class and lets subclasses fill in steps. A higher-order function usually does the same with less coupling:

```java
// Classic: subclass per variant
abstract class ReportExporter {
    public final void export(List<OrderRow> rows, OutputStream out) throws IOException {
        writeHeader(out);
        for (OrderRow row : rows) writeRow(row, out);
        writeFooter(out);
    }
    protected abstract void writeHeader(OutputStream out) throws IOException;
    protected abstract void writeRow(OrderRow row, OutputStream out) throws IOException;
    protected void writeFooter(OutputStream out) throws IOException {}
}

// Functional: pass the varying step
final class Exporter {
    static void export(List<OrderRow> rows, Writer out, Function<OrderRow, String> formatter, String header) throws IOException {
        out.write(header);
        for (OrderRow row : rows) {
            out.write(formatter.apply(row));
            out.write('\n');
        }
    }
}

Exporter.export(rows, writer, r -> r.id() + "," + r.status() + "," + r.total(), "id,status,total\n");
```

Spring's `JdbcTemplate`, `TransactionTemplate` and `RestClient` are "template" classes in the callback sense: the framework owns resource handling, you pass the varying piece as a lambda.

### Chain of responsibility

Each handler either handles a request or passes it on. Servlet filters, Spring Security's filter chain and Spring MVC interceptors are all chains. In your own code, an ordered `List` of handlers is enough:

```java
public interface FraudCheck {
    Optional<String> reject(Order order);           // empty = passes
}

@Component
class FraudChecks {
    private final List<FraudCheck> checks;           // Spring injects all beans, ordered by @Order

    FraudChecks(List<FraudCheck> checks) { this.checks = checks; }

    Optional<String> firstRejection(Order order) {
        return checks.stream().map(c -> c.reject(order)).flatMap(Optional::stream).findFirst();
    }
}
```

### State

When behaviour depends on a lifecycle state, there are three common shapes:

| Shape | When | Trade-off |
|---|---|---|
| Enum + guards in the entity | Few states, transitions are simple | Simple; rules live in one class |
| Enum with behaviour (constant-specific methods) | Transition table is the main logic | Compact, but enum methods cannot hold per-instance data |
| Sealed types per state | Each state carries different data | Most precise; needs mapping to a column for persistence |

The orders example uses the first shape, with an explicit transition table:

```java
public enum OrderStatus {
    NEW, PAID, SHIPPED, CANCELLED;

    private static final Map<OrderStatus, Set<OrderStatus>> ALLOWED = Map.of(
            NEW, EnumSet.of(PAID, CANCELLED),
            PAID, EnumSet.of(SHIPPED, CANCELLED),
            SHIPPED, EnumSet.noneOf(OrderStatus.class),
            CANCELLED, EnumSet.noneOf(OrderStatus.class));

    public boolean canMoveTo(OrderStatus next) {
        return ALLOWED.get(this).contains(next);
    }
}

// In the Order entity
private void moveTo(OrderStatus next) {
    if (!status.canMoveTo(next)) {
        throw new IllegalOrderTransitionException(id, status, next);
    }
    status = next;
}
```

For workflows with many states, timers and compensation, a workflow engine or a saga orchestrator is a better fit than a hand-written state machine; see [Sagas](09-microservices-spring-cloud.md#10-distributed-data-patterns-saga-outbox-idempotency).

---

## 6. Visitor vs pattern matching

The visitor pattern exists to add operations to a fixed hierarchy without editing the classes, with compile-time safety (double dispatch). It needs an `accept` method on every type and a visitor interface with one method per type, which is a lot of ceremony.

Classic visitor:

```java
interface Expr { <R> R accept(ExprVisitor<R> v); }
record Num(BigDecimal value) implements Expr { public <R> R accept(ExprVisitor<R> v) { return v.visitNum(this); } }
record Add(Expr left, Expr right) implements Expr { public <R> R accept(ExprVisitor<R> v) { return v.visitAdd(this); } }
record Mul(Expr left, Expr right) implements Expr { public <R> R accept(ExprVisitor<R> v) { return v.visitMul(this); } }

interface ExprVisitor<R> {
    R visitNum(Num n);
    R visitAdd(Add a);
    R visitMul(Mul m);
}

class Evaluator implements ExprVisitor<BigDecimal> {
    public BigDecimal visitNum(Num n) { return n.value(); }
    public BigDecimal visitAdd(Add a) { return a.left().accept(this).add(a.right().accept(this)); }
    public BigDecimal visitMul(Mul m) { return m.left().accept(this).multiply(m.right().accept(this)); }
}
```

With a sealed hierarchy and pattern matching, the same safety comes from **exhaustive switch**:

```java
sealed interface Expr permits Num, Add, Mul {}
record Num(BigDecimal value) implements Expr {}
record Add(Expr left, Expr right) implements Expr {}
record Mul(Expr left, Expr right) implements Expr {}

static BigDecimal eval(Expr e) {
    return switch (e) {
        case Num(var v) -> v;
        case Add(var l, var r) -> eval(l).add(eval(r));
        case Mul(var l, var r) -> eval(l).multiply(eval(r));
    };   // no default: adding a new Expr subtype makes this a compile error
}

static String show(Expr e) {
    return switch (e) {
        case Num(var v) -> v.toPlainString();
        case Add(var l, var r) -> "(" + show(l) + " + " + show(r) + ")";
        case Mul(var l, var r) -> show(l) + " * " + show(r);
    };
}
```

Nested patterns can express rules the visitor cannot without extra code:

```java
static Expr simplify(Expr e) {
    return switch (e) {
        case Mul(Num(var v), var r) when v.signum() == 0 -> new Num(BigDecimal.ZERO);
        case Mul(Num(var v), var r) when v.compareTo(BigDecimal.ONE) == 0 -> simplify(r);
        case Add(var l, var r) -> new Add(simplify(l), simplify(r));
        case Mul(var l, var r) -> new Mul(simplify(l), simplify(r));
        case Num n -> n;
    };
}
```

| Criterion | Visitor | Sealed types + pattern matching |
|---|---|---|
| Add an operation | New visitor class | New method with a switch |
| Add a type | Edit visitor interface and all visitors | Add to `permits`; compiler flags every switch without `default` |
| Boilerplate | `accept` per type, visitor interface | None |
| Hierarchy in a library you do not control | Works if the library offers `accept` | Works only if the library's types are sealed or you can match on known types |
| Nested/deep matching | Manual | Record patterns, guards (`when`) |

Use pattern matching for closed hierarchies you own. Keep visitor when the hierarchy is open to third-party implementations (compiler plugins, annotation processing APIs like `javax.lang.model` still use visitors) or when you need it for an existing API. Avoid `default` branches in switches over sealed types: they silently swallow new subtypes and defeat exhaustiveness checking.

---

## 7. Architectural styles: layered, hexagonal, onion, clean

All mainstream styles agree on one idea: **business rules should not depend on delivery mechanisms or storage**. They differ in how strictly they enforce it and how many rings they draw.

### Layered architecture

The traditional Spring structure: presentation -> service -> persistence, each layer calling only the one below.

```text
+--------------------------+
| web (controllers, DTOs)  |
+--------------------------+
| service (business logic) |
+--------------------------+
| repository (JPA, SQL)    |
+--------------------------+
          database
```

Strengths: familiar, matches Spring's stereotypes (`@Controller`, `@Service`, `@Repository`), low ceremony. Weaknesses: the domain depends on persistence (the "business" layer imports JPA entities and repositories), so the database schema tends to shape the domain; logic leaks into services while entities become data bags (the **anemic domain model**); and testing services usually needs a database or many mocks.

Layered is a good fit for CRUD-heavy services where most "logic" is validation and mapping.

### Hexagonal architecture (ports and adapters)

Alistair Cockburn's hexagonal architecture puts the application at the centre and everything else outside, connected through **ports** (interfaces owned by the application) and **adapters** (implementations for a specific technology).

```text
             driving side                           driven side
   (something calls the application)    (the application calls something)

  REST controller ---+                         +---> JPA / JDBC adapter ---> PostgreSQL
  Kafka listener  ---+--> [ inbound port ]     |
  Batch job       ---+    PlaceOrderUseCase    +---> Payment adapter ---> Acme Pay
                              |                |
                              v                +---> Event publisher ---> Kafka / in-process
                     +------------------+      |
                     |  domain + use    |------+     [ outbound ports ]
                     |  cases (no I/O)  |            Orders, PaymentGateway, OrderEvents
                     +------------------+
```

- **Inbound (driving) ports**: what the application offers. Often the application service itself, or an interface such as `PlaceOrderUseCase`.
- **Outbound (driven) ports**: what the application needs. `Orders` (persistence), `PaymentGateway`, `OrderEvents`.
- **Adapters**: controllers, listeners and CLI commands on the driving side; repositories, HTTP clients and publishers on the driven side.
- **The dependency rule**: adapters depend on ports; the core depends on nothing outside itself (not on Spring MVC, not on JPA, ideally not on Spring at all).

### Onion and clean architecture

Onion architecture (Jeffrey Palermo) and Clean Architecture (Robert C. Martin) are refinements with more named rings:

| Style | Rings (inside out) | Distinctive point |
|---|---|---|
| Hexagonal | Application core / adapters | Symmetry of driving and driven sides; ports as the vocabulary |
| Onion | Domain model / domain services / application services / infrastructure + UI + tests | Explicit inner rings for the domain |
| Clean | Entities / use cases / interface adapters (controllers, presenters, gateways) / frameworks and drivers | Use-case interactors with input/output boundaries; presenters |

In practice the three converge. A pragmatic Java/Spring reading:

| Concept | Where it lives | Depends on |
|---|---|---|
| Entities, value objects, domain events, domain services | `domain` package | Only the JDK (and maybe a tiny annotation library) |
| Use cases / application services, port interfaces | `application` package | `domain` |
| Controllers, listeners | `adapter.in.web`, `adapter.in.messaging` | `application` |
| Repositories, HTTP clients, publishers | `adapter.out.persistence`, `adapter.out.payment` | `application`, `domain`, frameworks |
| Spring configuration wiring it all | `config` or the application class | Everything |

### Which style to use

| Situation | Recommended |
|---|---|
| CRUD service, little logic, one team | Layered, package by feature, thin services |
| Real business rules, several integrations | Hexagonal (ports and adapters) per module |
| Large domain, several sub-domains, one deployable | Modular monolith (section 12), hexagonal *inside* the modules that need it |
| Team new to DDD | Start layered-by-feature; extract ports where integrations or tests hurt |
| Strict, regulated core with long life | Clean/onion with ArchUnit rules enforcing the rings |

Pragmatic compromises that are usually fine:

- **Spring annotations in the application layer.** `@Service` and `@Transactional` on use-case classes are a small price for not hand-writing configuration. Keep the *domain* package framework-free.
- **One port interface per adapter, not per method.** `Orders` with `get`, `save`, `findByCustomer` is enough.
- **Skip the inbound port interface** when there is one implementation and only Spring calls it. The application service *is* the port.
- **JPA annotations on domain entities** is a deliberate trade-off: less mapping code, but the domain now depends on `jakarta.persistence` and Hibernate's rules (no-arg constructor, mutable fields, proxies). Section 20 shows both options.

---

## 8. Package by layer vs package by feature

How you name packages decides what Java's access modifiers can protect.

Package by layer:

```text
com.example.orders
├── controller   (OrderController, CustomerController, InvoiceController)
├── service      (OrderService, CustomerService, InvoiceService)
├── repository   (OrderRepository, CustomerRepository, InvoiceRepository)
├── model        (Order, OrderItem, Customer, Invoice)
└── dto          (CreateOrderRequest, OrderResponse, ...)
```

Every class must be `public` because its callers are in other packages, so nothing is encapsulated. A feature change touches five packages. The structure tells you the app is a "Spring app", not what it does.

Package by feature:

```text
com.example.shop
├── orders
│   ├── OrderController          (package-private where possible)
│   ├── OrderService             (public: the feature's API)
│   ├── Order, OrderItem, OrderStatus
│   ├── OrderRepository          (package-private)
│   └── CreateOrderRequest, OrderResponse
├── customers
│   └── ...
└── invoicing
    └── ...
```

Most types can be **package-private**: only the feature's API is `public`. Deleting a feature means deleting a package. The top level reads like a list of business capabilities ("screaming architecture").

Package by feature, with hexagonal layers inside one feature that needs them:

```text
com.example.shop.orders
├── domain                   Order, OrderItem, OrderStatus, Money, OrderPlaced, Orders (port)
├── application              PlaceOrder, PayOrder, CancelOrder, PaymentGateway (port)
└── adapter
    ├── in.web               OrderController, CreateOrderRequest, OrderResponse
    ├── in.messaging         PaymentEventsListener
    ├── out.persistence      JpaOrders, OrderEntity, OrderEntityRepository
    └── out.payment          AcmePayAdapter
```

The catch: Java packages are flat. `orders.domain` and `orders.adapter` are unrelated packages to the compiler, so anything they share must be `public`, and other features could import it. That is exactly the gap that ArchUnit rules (section 15), Spring Modulith (section 12) or JPMS (section 16) close.

| Approach | Encapsulation | Navigability | Fit |
|---|---|---|---|
| Package by layer | None (all public) | Find by technical role | Tiny apps, tutorials |
| Package by feature, flat | Strong (package-private) | Find by business capability | Most services |
| Feature + inner layers | Medium; needs rules | Both | Features with real domain logic |
| Feature = Gradle/Maven module | Compiler-enforced | Both, plus build boundaries | Large codebases, several teams |

---

## 9. DDD tactical patterns: entities, value objects, aggregates

Domain-Driven Design (Eric Evans, 2003) is two things: **strategic design** (how to split a large domain into bounded contexts, section 11) and **tactical patterns** (how to model inside one context). The tactical patterns map well onto modern Java.

| Building block | What it is | Java form |
|---|---|---|
| Value object | Defined by its attributes, immutable, no identity | `record` with validation |
| Entity | Has identity that persists through changes | `final class` with an ID, controlled mutation |
| Aggregate | Cluster of entities and values with one root that guards invariants | Root entity; children reachable only through it |
| Domain event | Something that happened that domain experts care about | `record` in past tense |
| Repository | Collection-like access to aggregates | Interface in the domain, implementation in an adapter |
| Domain service | Domain logic that does not belong to one entity | Stateless class in the domain package |
| Factory | Complex creation logic | Static factory or a factory class |
| Application service | Orchestrates a use case: load, call domain, save, publish | Class in the application layer, transactional boundary |

### Value objects as records

Value objects replace primitives with types that carry meaning and rules ("primitive obsession" is the smell they fix):

```java
public record Quantity(int value) {
    public Quantity {
        if (value <= 0 || value > 999) throw new IllegalArgumentException("quantity must be 1..999, was " + value);
    }
}

public record Sku(String value) {
    private static final Pattern FORMAT = Pattern.compile("[A-Z]{2,5}-\\d{1,8}");
    public Sku {
        if (value == null || !FORMAT.matcher(value).matches()) throw new IllegalArgumentException("invalid SKU: " + value);
    }
}

public record OrderItem(Sku sku, Quantity quantity, Money unitPrice) {
    public Money subtotal() { return unitPrice.times(quantity.value()); }
}
```

Now a method signature like `addLine(Sku sku, Quantity qty, Money price)` cannot be called with arguments in the wrong order, and an invalid SKU cannot exist anywhere past the boundary.

Persisting value objects with JPA: a record can be an `@Embeddable` (Hibernate 6.2+ supports records as embeddables), or you can use an `AttributeConverter` for single-value records:

```java
@Converter(autoApply = true)
class SkuConverter implements AttributeConverter<Sku, String> {
    public String convertToDatabaseColumn(Sku sku) { return sku == null ? null : sku.value(); }
    public Sku convertToEntityAttribute(String s) { return s == null ? null : new Sku(s); }
}
```

### Entities

An entity has an identity and a lifecycle. Its public methods are **business operations** that keep it valid, not setters:

```java
public final class Order {
    private final OrderId id;
    private final UUID customerId;
    private final List<OrderItem> items = new ArrayList<>();
    private final Instant createdAt;
    private OrderStatus status;
    private String paymentReference;

    // equality by identity only
    @Override public boolean equals(Object o) { return o instanceof Order other && id.equals(other.id); }
    @Override public int hashCode() { return id.hashCode(); }
    ...
}
```

Identity options: assign a UUID in the domain (no database round-trip, ID known before saving, easy to put in events) or let the database generate it. The orders example assigns UUIDs in the domain. For time-ordered UUIDs that index well, generate UUIDv7 (Hibernate 7 has a generator for it; the JDK's `UUID.randomUUID()` is v4).

### Aggregates

An aggregate is a consistency boundary: one root entity, plus everything that must be consistent with it *within one transaction*. Outside code holds references only to the root.

Rules (Vaughn Vernon's summary):

1. **Protect invariants inside the boundary.** "Order total equals the sum of its items" and "a shipped order cannot get new items" are enforced by `Order`.
2. **Design small aggregates.** `Order` owns its `OrderItem`s; it does not own the `Customer` or the `Product`.
3. **Reference other aggregates by ID.** `Order` stores `customerId`, not a `Customer` object. This prevents loading half the database and makes later extraction into services possible.
4. **Change one aggregate per transaction.** Other aggregates react to domain events, eventually consistent.

```java
public final class Order {
    private final OrderId id;
    private final UUID customerId;                         // reference by ID, not by object
    private final List<OrderItem> items;
    private final Instant createdAt;
    private OrderStatus status;
    private String paymentReference;
    private final List<Object> pendingEvents = new ArrayList<>();

    private Order(OrderId id, UUID customerId, List<OrderItem> items, OrderStatus status, Instant createdAt) {
        this.id = id;
        this.customerId = customerId;
        this.items = new ArrayList<>(items);
        this.status = status;
        this.createdAt = createdAt;
    }

    // Factory: creation is a business operation, it records an event
    public static Order place(UUID customerId, List<OrderItem> items, Clock clock) {
        if (items.isEmpty()) throw new EmptyOrderException();
        var order = new Order(OrderId.newId(), customerId, items, OrderStatus.NEW, clock.instant());
        order.pendingEvents.add(new OrderPlaced(order.id.value(), customerId, order.total().amount(), order.createdAt));
        return order;
    }

    // Reconstitution from storage: no events, no validation of business preconditions
    public static Order rehydrate(OrderId id, UUID customerId, List<OrderItem> items, OrderStatus status,
                                  String paymentReference, Instant createdAt) {
        var order = new Order(id, customerId, items, status, createdAt);
        order.paymentReference = paymentReference;
        return order;
    }

    public void addItem(OrderItem item) {
        requireStatus(OrderStatus.NEW);
        items.add(item);
    }

    public void markPaid(String reference) {
        moveTo(OrderStatus.PAID);
        this.paymentReference = reference;
    }

    public void cancel(String reason, Clock clock) {
        moveTo(OrderStatus.CANCELLED);
        pendingEvents.add(new OrderCancelled(id.value(), reason, clock.instant()));
    }

    public Money total() {
        return items.stream().map(OrderItem::subtotal).reduce(Money::plus)
                .orElseThrow();                             // never empty: enforced by place()
    }

    public List<OrderItem> items() { return List.copyOf(items); }   // no external mutation
    public OrderId id() { return id; }
    public UUID customerId() { return customerId; }
    public OrderStatus status() { return status; }
    public Optional<String> paymentReference() { return Optional.ofNullable(paymentReference); }
    public Instant createdAt() { return createdAt; }

    public List<Object> pullEvents() {
        var events = List.copyOf(pendingEvents);
        pendingEvents.clear();
        return events;
    }

    private void requireStatus(OrderStatus expected) {
        if (status != expected) throw new IllegalOrderTransitionException(id, status, expected);
    }

    private void moveTo(OrderStatus next) {
        if (!status.canMoveTo(next)) throw new IllegalOrderTransitionException(id, status, next);
        status = next;
    }
}
```

Note that the domain stores `total` in `Money`, while the published `OrderPlaced` event keeps the series' `BigDecimal total` shape: events are a contract with other modules and services, so they use simple, stable types (section 10).

### Anemic vs rich domain model

| | Anemic model | Rich model |
|---|---|---|
| Entities | Getters and setters, no behaviour | Business methods, invariants enforced |
| Logic lives in | Services (`OrderService.cancel` checks status, sets fields) | Entities and value objects |
| Invariants | Repeated or forgotten in each service | Enforced in one place |
| Testing rules | Needs service + mocks | Plain unit tests on the entity |
| Fits | CRUD, reporting, data pipelines | Lifecycle-heavy domains |

Anemic models are not always wrong; they are wrong when there are real rules and those rules are scattered. Section 20 refactors one into the other.

---

## 10. DDD tactical patterns: domain events, repositories, services

### Domain events

A domain event records a fact in the past tense: `OrderPlaced`, `OrderPaid`, `OrderCancelled`. Inside one service they decouple modules; across services they become integration events on a broker.

```java
package com.example.orders;

public record OrderPlaced(UUID orderId, UUID customerId, BigDecimal total, Instant occurredAt) {}
public record OrderCancelled(UUID orderId, String reason, Instant occurredAt) {}
```

Design rules:

- **Past tense, business language.** `OrderPlaced`, not `OrderSaveEvent` or `OrderCreatedInDb`.
- **Immutable and self-contained.** Records with IDs and the data consumers need most; consumers should not have to call back for the common case.
- **Stable, simple types at module boundaries.** `UUID`, `BigDecimal`, `Instant`, `String` serialize the same way everywhere (Jackson 3, Avro, JSON Schema). Internal value objects can change freely; events are a contract.
- **Domain events vs integration events.** A domain event inside a module can carry rich types; the event that leaves the process should be a deliberately versioned contract. Often they are the same record, and that is fine until they need to diverge.

How the aggregate's recorded events get published:

| Mechanism | How | Notes |
|---|---|---|
| Application service publishes | Service calls `events.publishEvent(...)` after `save` | Explicit, simple |
| Aggregate collects, service drains | `order.pullEvents().forEach(events::publishEvent)` | Keeps "what happened" in the domain |
| Spring Data `@DomainEvents` | Aggregate root exposes a `@DomainEvents` method (or extends `AbstractAggregateRoot` and calls `registerEvent`) | Spring Data publishes them on `save()`; works with Spring Data repositories only |
| Spring Modulith registry | Any of the above plus persistent publication log | Survives crashes; see section 13 |

`AbstractAggregateRoot` is convenient when your aggregates are already Spring Data entities:

```java
@Entity
public class Order extends AbstractAggregateRoot<Order> {
    ...
    public void cancel(String reason, Clock clock) {
        moveTo(OrderStatus.CANCELLED);
        registerEvent(new OrderCancelled(id, reason, clock.instant()));   // published on repository.save(this)
    }
}
```

### Repositories

A DDD repository provides the illusion of an in-memory collection of aggregates. Key decisions:

- **One repository per aggregate root**, never per child entity (no `OrderItemRepository`).
- **The interface belongs to the domain** and speaks domain language: `Orders.get(OrderId)`, `Orders.save(Order)`, `Orders.findOpenFor(UUID customerId)`.
- **Read models do not need the domain repository.** Screens, reports and API listings can query projections directly (`JdbcClient`, Spring Data projections; see [Projections](07-spring-data-and-messaging.md#7-projections-paging-and-sorting)). This is the light version of CQRS: rich model for writes, flat queries for reads.

```java
package com.example.orders.domain;

public interface Orders {
    Optional<Order> findById(OrderId id);
    void save(Order order);
    List<Order> findOpenFor(UUID customerId);

    default Order get(OrderId id) {
        return findById(id).orElseThrow(() -> new OrderNotFoundException(id));
    }
}
```

Should the domain repository simply *be* a Spring Data interface? It is a valid shortcut: `interface Orders extends Repository<Order, OrderId>` declares only the methods you want (not the whole `JpaRepository` surface). The cost is that `Order` must be a JPA entity. Section 20 shows the fully separated version with an adapter.

### Domain services

When an operation involves several aggregates or an external policy and does not naturally belong to one entity, put it in a stateless **domain service**:

```java
// Pure domain logic: no I/O, easy to test
public final class PricingService {
    private final DiscountPolicy discounts;
    private final TaxPolicy taxes;

    public PricingService(DiscountPolicy discounts, TaxPolicy taxes) {
        this.discounts = discounts;
        this.taxes = taxes;
    }

    public PriceBreakdown price(Order order, CustomerTier tier) {
        Money subtotal = order.total();
        Money discount = discounts.discountFor(order);
        Money tax = taxes.taxOn(subtotal.minus(discount), tier);
        return new PriceBreakdown(subtotal, discount, tax);
    }
}
```

Do not confuse it with the **application service**, which coordinates a use case (transaction, load, call domain, save, publish) and contains no business rules itself:

```java
@Service
public class CancelOrder {
    private final Orders orders;
    private final ApplicationEventPublisher events;
    private final Clock clock;

    CancelOrder(Orders orders, ApplicationEventPublisher events, Clock clock) {
        this.orders = orders;
        this.events = events;
        this.clock = clock;
    }

    @Transactional
    public void handle(OrderCommand.CancelOrder command) {
        Order order = orders.get(command.orderId());
        order.cancel(command.reason(), clock);              // the rule lives in Order
        orders.save(order);
        order.pullEvents().forEach(events::publishEvent);
    }
}
```

---

## 11. DDD strategic design: bounded contexts and context mapping

Tactical patterns get the attention, but strategic design has the larger effect: it decides where the boundaries are.

### Ubiquitous language and bounded contexts

A **bounded context** is a boundary within which a model and its language are consistent. The same word means different things in different contexts, and trying to build one universal `Product` or `Customer` class is the root of many big balls of mud.

| Word | Ordering context | Inventory context | Billing context |
|---|---|---|---|
| Product | SKU, name, price at time of order | SKU, stock per warehouse, reorder level | Tax category |
| Customer | ID, shipping address | (not needed) | Legal name, VAT ID, payment terms |
| Order | Lines, status, total | A reservation request | Something to invoice |

Each context has its own model, its own code (a module or a service) and ideally its own data. Inside the context, the code uses the domain experts' words exactly (`Order.place`, `Reservation.release`, `Invoice.issue`). That shared vocabulary is the **ubiquitous language**.

How to find contexts:

- Different experts or departments use the same words differently.
- Parts of the system change for different reasons and at different rates.
- **Event storming** workshops: list domain events on a timeline, group them, look for where the language shifts.
- Data that must be strongly consistent belongs together; data that can be eventually consistent can be split.

### Subdomains

| Type | Meaning | Investment |
|---|---|---|
| Core domain | What makes the business different (pricing, matching, risk) | Best people, rich model, DDD |
| Supporting subdomain | Needed, specific, but not differentiating (returns handling) | Simpler model, maybe CRUD |
| Generic subdomain | Solved problem (auth, email, payments) | Buy or use a library/SaaS |

### Context mapping

A context map shows how contexts relate. The common relationship patterns:

| Pattern | Meaning | Java/Spring realization |
|---|---|---|
| Shared kernel | Two contexts share a small model and change it together | A tiny shared module (`shared` with `Money`, IDs); keep it minimal |
| Customer/supplier | Upstream team plans for downstream needs | Versioned API or events agreed between teams |
| Conformist | Downstream adopts upstream's model as is | Use the upstream DTOs directly |
| Anticorruption layer (ACL) | Downstream translates the upstream model into its own | An adapter that maps foreign DTOs to your value objects |
| Open host service | Upstream offers a well-defined protocol for many consumers | A public REST API or event schema |
| Published language | A documented shared format | OpenAPI spec, JSON Schema, Avro schemas in a registry |
| Separate ways | No integration; duplicate instead | Nothing to build |

An anticorruption layer is just a disciplined adapter:

```java
// Upstream legacy CRM returns this shape; we never let it past the adapter
record CrmCustomerDto(String cust_no, String name1, String name2, String status_cd, String country_iso) {}

@Component
class CrmCustomerAdapter implements CustomerDirectory {               // port owned by the ordering context
    private final CrmClient crm;

    CrmCustomerAdapter(CrmClient crm) { this.crm = crm; }

    @Override
    public Optional<Buyer> findBuyer(UUID customerId) {
        return crm.lookup(customerId.toString()).map(dto -> new Buyer(
                customerId,
                (dto.name1() + " " + Objects.requireNonNullElse(dto.name2(), "")).strip(),
                "A".equals(dto.status_cd()),                            // CRM's status code -> our boolean
                CountryCode.of(dto.country_iso())));
    }
}
```

Bounded contexts are the natural unit for **modules** in a modular monolith (next section) and for **services** if you later split ([Microservices](09-microservices-spring-cloud.md#1-microservices-trade-offs-and-when-not-to)). A microservice that does not align with a bounded context tends to become a distributed monolith.

---

## 12. Modular monolith with Spring Modulith: modules

A **modular monolith** is one deployable made of modules with explicit boundaries: each module has a public API and hidden internals, dependencies between modules are declared and acyclic, and modules communicate preferably through events. You keep one build, one database (with schema or table ownership per module), local transactions and simple operations, while getting most of the decoupling microservices promise.

**Spring Modulith** turns this into conventions plus tooling: it derives modules from your package structure, verifies the rules in a test, offers event-driven integration with a persistent publication log, lets you test one module in isolation, and generates documentation.

### Setup

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.modulith</groupId>
            <artifactId>spring-modulith-bom</artifactId>
            <version>2.2.0</version>        <!-- snapshot: the 2.x line that matches your Boot 4.x minor -->
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.springframework.modulith</groupId>
        <artifactId>spring-modulith-starter-core</artifactId>
    </dependency>
    <dependency>                              <!-- event publication registry on JPA; -jdbc / -mongodb also exist -->
        <groupId>org.springframework.modulith</groupId>
        <artifactId>spring-modulith-starter-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.modulith</groupId>
        <artifactId>spring-modulith-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

```kotlin
dependencies {
    implementation(platform("org.springframework.modulith:spring-modulith-bom:2.2.0"))
    implementation("org.springframework.modulith:spring-modulith-starter-core")
    implementation("org.springframework.modulith:spring-modulith-starter-jpa")
    testImplementation("org.springframework.modulith:spring-modulith-starter-test")
}
```

> **Version note:** Spring Modulith 2.0 (GA November 2025) is the first line built on Spring Boot 4 / Framework 7; 2.1 and 2.2 followed during 2026 (2.2.0 is the latest stable release). Spring Modulith is not managed by the Spring Boot BOM, so import its own BOM. Pick the Modulith line released alongside your Boot 4.x minor; the release notes on [GitHub](https://github.com/spring-projects/spring-modulith/releases) name the Boot version each one is built against.

### What counts as a module

By default, **each direct sub-package of the application's main package is an application module**:

```text
com.example.shop                         <- @SpringBootApplication here
├── ShopApplication.java
├── orders                               <- module "orders"
│   ├── OrderManagement.java             public: module API (base package)
│   ├── OrderPlaced.java                 public: event, part of the API
│   ├── domain/Order.java                internal (sub-package)
│   ├── domain/OrderItem.java            internal
│   └── persistence/JpaOrders.java       internal
├── inventory                            <- module "inventory"
│   ├── InventoryManagement.java
│   └── internal/...
├── billing                              <- module "billing"
└── shared                               <- shared kernel: Money, IDs
```

The rules Spring Modulith verifies:

1. **Public types in a module's base package are its API.** Types in sub-packages are internal, even when they are Java-`public`. Another module referencing `orders.domain.Order` is a violation.
2. **No cycles** between modules.
3. **Only allowed dependencies**, if a module declares them.

This solves the "Java packages are flat" problem from section 8: you can use sub-packages inside a module without exposing them.

### Declaring module metadata

Use `package-info.java` in the module's base package:

```java
// src/main/java/com/example/shop/billing/package-info.java
@org.springframework.modulith.ApplicationModule(
        displayName = "Billing",
        allowedDependencies = { "orders", "shared" })       // anything else is a violation
package com.example.shop.billing;
```

To expose a sub-package deliberately (an SPI, a set of event types), mark it as a **named interface**:

```java
// src/main/java/com/example/shop/orders/events/package-info.java
@org.springframework.modulith.NamedInterface("events")
package com.example.shop.orders.events;
```

Other modules can then depend on `orders::events` (`allowedDependencies = "orders::events"`) without seeing the rest of `orders`.

Other options worth knowing:

- `@ApplicationModule(type = ApplicationModule.Type.OPEN)`: an open module exposes all its types. A transitional state for legacy code, not a goal.
- `@Modulithic(sharedModules = "shared")` on the application class: modules that are always included in module tests (section 14).
- A different detection strategy (only explicitly annotated packages count as modules) can be configured; see the "Fundamentals" chapter of the reference docs.

### Verifying the structure

One test verifies all the rules and fails the build on violations:

```java
class ModularityTests {

    static final ApplicationModules modules = ApplicationModules.of(ShopApplication.class);

    @Test
    void verifiesModularStructure() {
        modules.verify();          // cycles, access to internals, allowed dependencies
    }

    @Test
    void printModules() {
        modules.forEach(System.out::println);   // human-readable summary of modules, API types, dependencies
    }
}
```

A violation looks like:

```text
org.springframework.modulith.core.Violations:
- Module 'billing' depends on non-exposed type com.example.shop.orders.domain.Order within module 'orders'!
```

`verify()` is built on ArchUnit, so you can combine it with your own ArchUnit rules (section 15).

Since 2.0, Spring Modulith can also run the structural verification at application startup and abort the start on violations: add `spring-modulith-runtime` (runtime scope) and set `spring.modulith.runtime.verification-enabled=true` (default `false`). Keep the test anyway; it fails at build time instead of at deployment.

### Module APIs: calls or events

Modules talk in two ways:

| Interaction | Use when | Coupling |
|---|---|---|
| Direct call to another module's API bean | Caller needs an answer now (check stock before accepting an order) | Caller depends on callee |
| Application event | Callee reacts to something that happened (bill an order that was placed) | Callee depends on the event type only; publisher knows nothing |

Prefer events for "after X, also do Y" flows. They invert the dependency (billing depends on orders' event, orders does not depend on billing), keep transactions small and prepare the module for extraction to a service.

```java
package com.example.shop.orders;

@Service
@Transactional
public class OrderManagement {
    private final Orders orders;
    private final InventoryManagement inventory;          // synchronous call: we need the answer
    private final ApplicationEventPublisher events;
    private final Clock clock;

    OrderManagement(Orders orders, InventoryManagement inventory, ApplicationEventPublisher events, Clock clock) {
        this.orders = orders;
        this.inventory = inventory;
        this.events = events;
        this.clock = clock;
    }

    public OrderId place(PlaceOrder command) {
        inventory.reserve(command.items());                // throws if out of stock
        Order order = Order.place(command.customerId(), command.items(), clock);
        orders.save(order);
        order.pullEvents().forEach(events::publishEvent);  // OrderPlaced: billing, loyalty, shipping react
        return order.id();
    }
}
```

---

## 13. Spring Modulith: events and the publication registry

Plain Spring application events (see [Application events](05-spring-core-and-boot.md#11-application-events)) have two problems for inter-module communication: a synchronous `@EventListener` runs in the publisher's transaction (a billing failure rolls back the order), and an `@TransactionalEventListener(AFTER_COMMIT)` is lost if the JVM dies between commit and listener execution. Spring Modulith addresses both.

### `@ApplicationModuleListener`

```java
package com.example.shop.billing;

@Component
class OrderBilling {
    private final Invoices invoices;

    OrderBilling(Invoices invoices) { this.invoices = invoices; }

    @ApplicationModuleListener
    void on(OrderPlaced event) {
        invoices.createFor(event.orderId(), event.customerId(), event.total());
    }
}
```

`@ApplicationModuleListener` is a composed annotation equivalent to:

```java
@Async
@Transactional(propagation = Propagation.REQUIRES_NEW)
@TransactionalEventListener      // default phase: AFTER_COMMIT
```

So the listener runs **after the publisher's transaction commits**, **asynchronously**, in **its own transaction**. The order is safe even if billing fails, and billing's work is atomic on its own. Remember to enable async execution (Spring Boot auto-configures a task executor; with virtual threads enabled it uses them, see [Concurrency](02-concurrency-and-jvm.md#10-virtual-threads)).

### The event publication registry

With a registry starter on the classpath (`spring-modulith-starter-jpa`, `-jdbc` or `-mongodb`), Spring Modulith writes a row to an `EVENT_PUBLICATION` table **for each event and each transactional listener**, in the same transaction as the business change. When the listener completes successfully the publication is marked completed; if it fails or the process dies, the row stays incomplete and can be resubmitted.

```text
 orders TX: INSERT orders ... ; INSERT event_publication (listener=OrderBilling.on, event=OrderPlaced{...}) ; COMMIT
 after commit (async): OrderBilling.on(event) in new TX -> success -> mark publication completed
                                                       -> failure -> publication stays incomplete/failed
```

This is the transactional outbox pattern applied to in-process listeners ([outbox in depth](07-spring-data-and-messaging.md#15-the-transactional-outbox-pattern)).

Configuration:

```yaml
spring:
  modulith:
    events:
      jdbc:
        schema-initialization:
          enabled: true                         # dev only; in production create the table with Flyway
      republish-outstanding-events-on-restart: true
      completion-mode: update                   # update (default) | delete | archive
```

Managing publications programmatically (beans provided by the registry):

```java
@Component
class PublicationMaintenance {
    private final CompletedEventPublications completed;
    private final FailedEventPublications failed;          // 2.0+

    PublicationMaintenance(CompletedEventPublications completed, FailedEventPublications failed) {
        this.completed = completed;
        this.failed = failed;
    }

    @Scheduled(cron = "0 */5 * * * *")
    void retryFailed() {
        failed.resubmit(ResubmissionOptions.defaults());    // batch size, age and filters configurable
    }

    @Scheduled(cron = "0 0 3 * * *")
    void purgeCompleted() {
        completed.deletePublicationsOlderThan(Duration.ofDays(7));
    }
}
```

`ResubmissionOptions.defaults()` resubmits in batches of 100 with no age limit or filter; refine it with `withBatchSize(…)`, `withMaxInFlight(…)`, `withMinAge(…)` and `withFilter(…)`.

> **Version note:** Spring Modulith 2.0 reworked the registry. Each publication has an `EventPublication.Status`: `PUBLISHED`, `PROCESSING`, `COMPLETED`, `FAILED`, `RESUBMITTED`, plus `ABANDONED` since 2.2 (set by an `AbandonPolicy`, e.g. `spring.modulith.events.resubmission.abandon-after-attempts`). An optional staleness monitor marks publications stuck in `PUBLISHED`, `PROCESSING` or `RESUBMITTED` as `FAILED`; it is off until you set a non-zero duration under `spring.modulith.events.staleness.*`. `FailedEventPublications` (2.0) is the resubmission API; the 1.x `IncompleteEventPublications` is deprecated for removal since 2.2. The table gained `status`, `completion_attempts` and `last_resubmission_date` columns, so a 1.x table needs a migration (add the columns with Flyway/Liquibase using the 2.x schema in the reference appendix); the JDBC registry can keep the old layout temporarily with `spring.modulith.events.jdbc.use-legacy-structure=true`.

Listener idempotency still matters: after a crash a publication may be delivered again, so make `invoices.createFor` safe to repeat (a unique constraint on `order_id`, or check-then-insert). See [Idempotent consumers](09-microservices-spring-cloud.md#10-distributed-data-patterns-saga-outbox-idempotency).

### Externalizing events to a broker

When other services need the event, Spring Modulith can forward it to Kafka, AMQP, JMS or others **from the registry**, which makes it a ready-made outbox:

```xml
<dependency>
    <groupId>org.springframework.modulith</groupId>
    <artifactId>spring-modulith-events-kafka</artifactId>
</dependency>
```

```java
package com.example.shop.orders;

// "topic::routing key" - the key is a SpEL expression evaluated against the event
@Externalized("orders.placed::#{#this.orderId()}")
public record OrderPlaced(UUID orderId, UUID customerId, BigDecimal total, Instant occurredAt) {}
```

Externalization happens after commit, tracked by the registry like any other listener, so the order row and the "send this event" record commit atomically. Configuration for the broker itself (serializers, topics) is the usual Spring for Apache Kafka setup from [Kafka with Spring](07-spring-data-and-messaging.md#12-kafka-with-spring-producers-and-consumers). The `@Externalized` annotation lives in the small `spring-modulith-events-api` artifact (jMolecules' `@Externalized` is also recognized), so the event type does not depend on Kafka.

| Need | Use |
|---|---|
| Module reacts in the same process, must not be lost | `@ApplicationModuleListener` + registry |
| Other services must get the event reliably | `@Externalized` + `spring-modulith-events-kafka` (or amqp/jms) |
| Full control over outbox format, relay, CDC | Hand-written outbox or Debezium ([outbox](07-spring-data-and-messaging.md#15-the-transactional-outbox-pattern)) |
| Synchronous side effect that must roll back with the order | Plain `@EventListener` (same transaction), or a direct call |

---

## 14. Spring Modulith: testing and documentation

### Module integration tests

`@ApplicationModuleTest` boots **only the module the test class lives in** (plus shared modules), with its Spring Data repositories, entities and configuration. Beans of other modules are absent, so missing dependencies show up as startup failures that you fix with `@MockitoBean` or by widening the bootstrap mode.

```java
package com.example.shop.orders;                         // test package = module under test

@ApplicationModuleTest                                    // default: BootstrapMode.STANDALONE
class OrderManagementIntegrationTests {

    @MockitoBean InventoryManagement inventory;           // other module's API, mocked
    @Autowired OrderManagement orders;

    @Test
    void publishesOrderPlaced(Scenario scenario) {
        var command = new PlaceOrder(UUID.randomUUID(), List.of(item("ABC-1", 2, "9.90")));

        scenario.stimulate(() -> orders.place(command))
                .andWaitForEventOfType(OrderPlaced.class)
                .matching(event -> event.customerId().equals(command.customerId()))
                .toArriveAndVerify(event -> assertThat(event.total()).isEqualByComparingTo("19.80"));
    }

    @Test
    void recordsEvents(AssertablePublishedEvents events) {
        orders.place(new PlaceOrder(UUID.randomUUID(), List.of(item("ABC-1", 1, "5.00"))));

        assertThat(events).contains(OrderPlaced.class)
                .matchingValue(OrderPlaced::total, new BigDecimal("5.00"));
    }
}
```

Bootstrap modes:

| Mode | Boots | Use |
|---|---|---|
| `STANDALONE` (default) | This module only | Fast, forces explicit mocking of dependencies |
| `DIRECT_DEPENDENCIES` | This module + modules it depends on directly | Test real interaction with one neighbour |
| `ALL_DEPENDENCIES` | The whole dependency subtree | Broader integration tests |

```java
@ApplicationModuleTest(mode = ApplicationModuleTest.BootstrapMode.DIRECT_DEPENDENCIES)
```

Testing the reacting side: publish an event and wait for a state change.

```java
package com.example.shop.billing;

@ApplicationModuleTest
class OrderBillingTests {
    @Autowired Invoices invoices;

    @Test
    void createsInvoiceForPlacedOrder(Scenario scenario) {
        var orderId = UUID.randomUUID();

        scenario.publish(new OrderPlaced(orderId, UUID.randomUUID(), new BigDecimal("42.00"), Instant.now()))
                .andWaitForStateChange(() -> invoices.findByOrderId(orderId))
                .andVerify(invoice -> assertThat(invoice).isPresent());
    }
}
```

`Scenario` handles the asynchronous, after-commit nature of `@ApplicationModuleListener` (it runs the stimulus in a transaction and polls for the outcome), so you do not need Awaitility or sleeps. Combine with Testcontainers for the database as in [Testcontainers](04-testing-logging-libraries.md#9-testcontainers).

### Generating documentation

`Documenter` writes C4-style component diagrams (PlantUML) and "module canvases" (a table per module: API types, events published and listened to, Spring beans, configuration properties):

```java
class DocumentationTests {
    @Test
    void writeDocumentation() {
        var modules = ApplicationModules.of(ShopApplication.class);
        new Documenter(modules)
                .writeModulesAsPlantUml()                    // overview diagram of all modules
                .writeIndividualModulesAsPlantUml()          // one diagram per module
                .writeModuleCanvases();                       // AsciiDoc canvases
        // or simply: new Documenter(modules).writeDocumentation();
    }
}
```

Output goes to `target/spring-modulith-docs` (Maven) or `build/spring-modulith-docs` (Gradle). Include the files in your Asciidoctor build or commit the rendered diagrams. Because the documentation is generated from the code, it does not drift.

### Runtime support

- **Actuator**: `spring-modulith-actuator` exposes a `modulith` endpoint (`/actuator/modulith`) describing the module structure.
- **Observability**: `spring-modulith-observability-core` creates tracing spans per module invocation, so traces show "orders -> inventory" rather than only class names (see [Observability](09-microservices-spring-cloud.md#8-observability-metrics-tracing-and-correlated-logs)).
- `spring-modulith-starter-insight` bundles both.

---

## 15. Enforcing architecture with ArchUnit

ArchUnit imports compiled classes and lets you write rules about packages, dependencies, annotations and naming as ordinary unit tests. Use it for rules Spring Modulith does not cover (layers *inside* a module, naming, framework-free domain) or in applications that do not use Spring Modulith. The minimal setup is in [Architecture tests](04-testing-logging-libraries.md#10-structuring-a-test-suite); this section goes deeper.

```xml
<dependency>
    <groupId>com.tngtech.archunit</groupId>
    <artifactId>archunit-junit6</artifactId>   <!-- archunit-junit5 for JUnit 5 -->
    <version>1.5.1</version>
    <scope>test</scope>
</dependency>
```

```kotlin
testImplementation("com.tngtech.archunit:archunit-junit6:1.5.1")
```

> **Version note:** ArchUnit must understand the class-file version you compile to: 1.4.1 added Java 25 support, 1.5.0 (August 2026) added Java 27 support and the `archunit-junit6` artifacts for JUnit 6, and 1.5.1 (September 2026) is the current release. Upgrade ArchUnit when you upgrade the JDK.

### Rule anatomy

```java
@AnalyzeClasses(packages = "com.example.shop", importOptions = ImportOption.DoNotIncludeTests.class)
class ArchitectureRules {

    @ArchTest
    static final ArchRule domainIsFrameworkFree =
            noClasses().that().resideInAPackage("..domain..")
                    .should().dependOnClassesThat().resideInAnyPackage(
                            "org.springframework..", "jakarta.persistence..", "tools.jackson..", "com.fasterxml.jackson..")
                    .because("the domain model must be testable and portable without frameworks");

    @ArchTest
    static final ArchRule controllersLiveInWebAdapters =
            classes().that().areAnnotatedWith(RestController.class)
                    .should().resideInAPackage("..adapter.in.web..");

    @ArchTest
    static final ArchRule noCyclesBetweenFeatures =
            slices().matching("com.example.shop.(*)..").should().beFreeOfCycles();

    @ArchTest
    static final ArchRule repositoriesOnlyUsedByApplicationLayer =
            classes().that().haveSimpleNameEndingWith("Repository")
                    .should().onlyBeAccessed().byAnyPackage("..application..", "..adapter.out..");
}
```

The fluent API reads `classes()/noClasses() .that()<selection> .should()<condition>`, with `.because(...)` for the failure message. `@AnalyzeClasses` caches the imported classes across all rules in the class, so many rules cost little extra.

### Layered architecture rules

```java
@ArchTest
static final ArchRule layers = layeredArchitecture()
        .consideringAllDependencies()
        .layer("Web").definedBy("..adapter.in.web..")
        .layer("Application").definedBy("..application..")
        .layer("Domain").definedBy("..domain..")
        .layer("Persistence").definedBy("..adapter.out.persistence..")

        .whereLayer("Web").mayNotBeAccessedByAnyLayer()
        .whereLayer("Application").mayOnlyBeAccessedByLayers("Web")
        .whereLayer("Persistence").mayNotBeAccessedByAnyLayer()       // only Spring wires it
        .whereLayer("Domain").mayOnlyBeAccessedByLayers("Application", "Web", "Persistence");
```

`consideringAllDependencies()` checks every dependency; `consideringOnlyDependenciesInLayers()` ignores dependencies on classes outside the defined layers (such as the JDK and libraries), which is usually what you want when layers are defined loosely.

### Onion (hexagonal) architecture rules

```java
@ArchTest
static final ArchRule hexagonal = onionArchitecture()
        .domainModels("..domain..")
        .domainServices("..domain.service..")
        .applicationServices("..application..")
        .adapter("web", "..adapter.in.web..")
        .adapter("messaging", "..adapter.in.messaging..")
        .adapter("persistence", "..adapter.out.persistence..")
        .adapter("payment", "..adapter.out.payment..");
```

The built-in onion rule enforces: domain models depend on nothing outward; domain services only on domain models; application services only on the domain; adapters do not depend on each other. That last rule is valuable: the web adapter must not call the JPA adapter directly.

### General coding rules

ArchUnit ships ready-made rules:

```java
@ArchTest static final ArchRule noFieldInjection = GeneralCodingRules.NO_CLASSES_SHOULD_USE_FIELD_INJECTION;
@ArchTest static final ArchRule noJul = GeneralCodingRules.NO_CLASSES_SHOULD_USE_JAVA_UTIL_LOGGING;
@ArchTest static final ArchRule noStdStreams = GeneralCodingRules.NO_CLASSES_SHOULD_ACCESS_STANDARD_STREAMS;
@ArchTest static final ArchRule noGenericExceptions = GeneralCodingRules.NO_CLASSES_SHOULD_THROW_GENERIC_EXCEPTIONS;
@ArchTest static final ArchRule noJodaTime = GeneralCodingRules.NO_CLASSES_SHOULD_USE_JODATIME;
```

### Custom conditions

When the fluent API is not enough, write an `ArchCondition`:

```java
static final ArchCondition<JavaClass> haveOnlyFinalFields =
        new ArchCondition<>("have only final fields") {
            @Override
            public void check(JavaClass clazz, ConditionEvents events) {
                clazz.getFields().stream()
                        .filter(f -> !f.getModifiers().contains(JavaModifier.FINAL))
                        .filter(f -> !f.getModifiers().contains(JavaModifier.STATIC))
                        .forEach(f -> events.add(SimpleConditionEvent.violated(f,
                                clazz.getName() + "." + f.getName() + " is not final")));
            }
        };

@ArchTest
static final ArchRule valueObjectsAreImmutable =
        classes().that().resideInAPackage("..domain..").and().areAnnotatedWith(ValueObject.class)
                .should(haveOnlyFinalFields);
```

### Adopting rules in legacy code: freezing

A new rule on an old codebase usually finds hundreds of violations. `FreezingArchRule` records the existing ones and fails only on **new** violations; as you fix old ones, they are removed from the store.

```java
@ArchTest
static final ArchRule frozenLayers = FreezingArchRule.freeze(layers);
```

```properties
# src/test/resources/archunit.properties
freeze.store.default.path=src/test/resources/archunit_store
freeze.store.default.allowStoreCreation=true
```

Commit the store directory. Set `allowStoreCreation=false` in CI so that a missing store fails rather than silently freezing everything.

### ArchUnit vs Spring Modulith vs build modules vs JPMS

| Tool | Enforces | When | Strength |
|---|---|---|---|
| ArchUnit | Any rule you can express over bytecode | Test time | Flexible, incremental adoption (freeze) |
| Spring Modulith `verify()` | Module API vs internals, cycles, allowed deps | Test time (optionally startup) | Zero-config for package-based modules, plus events/docs/tests |
| Maven/Gradle modules | Compile-time visibility of whole modules | Compile time | Impossible to violate; slower builds, more ceremony |
| JPMS (`module-info.java`) | Exported packages, reflective access | Compile and run time | Strongest encapsulation; friction with reflection-heavy frameworks |

Most Spring applications get the best value from package-based modules + Spring Modulith + a handful of ArchUnit rules.

---

## 16. Enforcing boundaries with JPMS and build modules

### Build modules

Splitting the code into Maven modules or Gradle subprojects gives compile-time boundaries: a module cannot use what it does not depend on. A common shape for a feature with ports and adapters:

```text
shop/
├── orders-domain        (no framework dependencies)
├── orders-application   (depends on orders-domain)
├── orders-adapters      (depends on orders-application, spring-boot-starter-data-jpa, ...)
└── shop-app             (Spring Boot application, depends on all adapters)
```

```kotlin
// orders-domain/build.gradle.kts
plugins { `java-library` }
dependencies {
    // nothing from Spring or Jakarta: the compiler now enforces "framework-free domain"
    testImplementation("org.junit.jupiter:junit-jupiter")
}

// orders-application/build.gradle.kts
plugins { `java-library` }
dependencies {
    api(project(":orders-domain"))                    // exposed to consumers of this module
    implementation("org.springframework:spring-context")  // not leaked to consumers
}
```

Gradle's `api` vs `implementation` controls what leaks transitively; Maven has no equivalent beyond scopes, so consumers see all compile dependencies. Details: [Maven multi-module](03-build-tools-maven-gradle.md#9-maven-multi-module-projects) and [Gradle multi-project](03-build-tools-maven-gradle.md#19-gradle-multi-project-builds-and-convention-plugins).

The cost is build complexity and slower iteration. A reasonable rule: use packages + Spring Modulith/ArchUnit first; split into build modules when compile times, team ownership or reuse justify it.

### JPMS (Java Platform Module System)

A `module-info.java` declares what a module requires and which packages it exports; non-exported packages are inaccessible at compile time *and* at run time, even via reflection (unless opened).

```java
// orders-domain/src/main/java/module-info.java
module com.example.orders.domain {
    exports com.example.orders.domain;                  // public API
    exports com.example.orders.domain.events;
    // com.example.orders.domain.internal is not exported: invisible to everyone else
}
```

```java
// orders-adapters/src/main/java/module-info.java
module com.example.orders.adapters {
    requires com.example.orders.application;
    requires spring.context;
    requires spring.data.jpa;
    requires jakarta.persistence;

    // Frameworks reflect on these packages: open them (to specific modules when possible)
    opens com.example.orders.adapter.out.persistence to org.hibernate.orm.core, spring.core, spring.beans;
    exports com.example.orders.adapter.in.web to spring.web, spring.beans;    // qualified export
}
```

Reality check for Spring Boot applications:

- Spring Boot applications are almost always run on the classpath (the executable jar's nested-jar layout does not use the module path), so `module-info.java` in an application gives limited benefit at run time.
- Every reflection-based framework (Spring, Hibernate, Jackson) needs `opens` declarations; missing ones fail at run time with `InaccessibleObjectException`.
- Several libraries still ship only an `Automatic-Module-Name`, not a real `module-info`.

Where JPMS shines: **libraries** (publish a `module-info` so consumers get strong encapsulation), `jlink` custom runtime images, and the JDK itself. For application-internal boundaries, Spring Modulith and ArchUnit are more practical. The language-level introduction is in [Packages and modules](01-java-language.md#19-packages-modules-and-source-file-programs).

---

## 17. Error-handling conventions

Error handling is an architectural concern: if every layer invents its own approach, you get swallowed exceptions, inconsistent HTTP responses and logs full of duplicated stack traces. Agree on a small set of conventions.

### Categories of failure

| Category | Example | Representation | HTTP (if exposed) |
|---|---|---|---|
| Programming error | Null where not allowed, broken invariant | `IllegalArgumentException`, `IllegalStateException`, `NullPointerException` | 500 |
| Business rule violation | Cancel a shipped order, insufficient stock | Domain exception (unchecked) or a result type | 409 / 422 |
| Not found | Unknown order ID | `OrderNotFoundException` | 404 |
| Invalid input | Bad JSON, constraint violation | Validation exception at the boundary | 400 |
| Infrastructure failure | DB down, payment provider timeout | Framework exceptions, wrapped at the adapter if needed | 503 / 502 / 504 |
| Expected alternative outcome | Payment declined | Result value (sealed type), not an exception | 200/402/422 depending on API |

### Checked vs unchecked

Modern Java and Spring practice is **unchecked exceptions for errors, values for expected outcomes**:

- Checked exceptions do not compose with lambdas and streams, leak implementation details through signatures (`throws SQLException` on a domain method), and are usually caught only to be wrapped.
- Spring translates persistence exceptions into the unchecked `DataAccessException` hierarchy for the same reason.
- Keep checked exceptions where the caller can and must react locally (I/O in a library API, `InterruptedException`).
- `@Transactional` rolls back on unchecked exceptions only, by default; another reason domain exceptions should extend `RuntimeException` (see [Transactions](07-spring-data-and-messaging.md#8-transactions)).

### A domain exception hierarchy

Small, meaningful, and mapped to HTTP in exactly one place:

```java
package com.example.orders.domain;

public abstract sealed class OrderException extends RuntimeException
        permits OrderNotFoundException, IllegalOrderTransitionException, EmptyOrderException, OutOfStockException {

    protected OrderException(String message) { super(message); }

    public abstract String code();                     // stable machine-readable code for clients and logs
}

public final class OrderNotFoundException extends OrderException {
    private final OrderId id;
    public OrderNotFoundException(OrderId id) { super("Order " + id + " not found"); this.id = id; }
    public OrderId id() { return id; }
    @Override public String code() { return "order.not-found"; }
}

public final class IllegalOrderTransitionException extends OrderException {
    public IllegalOrderTransitionException(OrderId id, OrderStatus from, OrderStatus to) {
        super("Order " + id + " cannot move from " + from + " to " + to);
    }
    @Override public String code() { return "order.illegal-transition"; }
}
```

Mapping to `ProblemDetail` happens in a single `@RestControllerAdvice` in the web adapter; the details (Boot's `spring.mvc.problemdetails.enabled`, extension members, i18n) are in [Error handling with ProblemDetail](06-spring-web-and-security.md#5-error-handling-with-problemdetail):

```java
@RestControllerAdvice
class OrderErrors {
    @ExceptionHandler(OrderException.class)
    ProblemDetail handle(OrderException e) {
        HttpStatus status = switch (e) {
            case OrderNotFoundException _ -> HttpStatus.NOT_FOUND;
            case IllegalOrderTransitionException _ -> HttpStatus.CONFLICT;
            case EmptyOrderException _ -> HttpStatus.UNPROCESSABLE_ENTITY;
            case OutOfStockException _ -> HttpStatus.CONFLICT;
        };                                              // exhaustive over the sealed hierarchy
        var problem = ProblemDetail.forStatusAndDetail(status, e.getMessage());
        problem.setProperty("code", e.code());
        return problem;
    }
}
```

### Result types for expected outcomes

When failure is a normal, expected outcome that the caller must handle (a declined payment, a validation report), return a value instead of throwing. Sealed interfaces make the caller handle every case:

```java
public sealed interface PaymentResult {
    record Approved(String reference) implements PaymentResult {}
    record Declined(String reason) implements PaymentResult {}
    record RequiresAction(URI redirect) implements PaymentResult {}
}

switch (gateway.charge(orderId, amount)) {
    case PaymentResult.Approved(var ref) -> order.markPaid(ref);
    case PaymentResult.Declined(var reason) -> order.recordDeclinedPayment(reason);
    case PaymentResult.RequiresAction(var url) -> { return PayResponse.redirect(url); }
}
```

Avoid building a general-purpose `Either`/`Result<T, E>` monad library into business code unless the whole team wants that style; a specific sealed type per use case is clearer and needs no library.

### Rules of thumb

- **Throw early, catch late.** Validate at the boundary and in constructors; catch at the edge (controller advice, listener error handler, batch skip policy).
- **Do not log and rethrow.** Either handle (and log) or propagate. Log once, where the exception is handled, with the stack trace.
- **Preserve the cause.** `throw new PaymentProviderException("charge failed for " + orderId, e);` never `new X(e.getMessage())`.
- **Never swallow.** An empty `catch` is a bug unless commented with why. For `InterruptedException`, restore the flag: `Thread.currentThread().interrupt();`.
- **Messages for humans, codes for machines.** Stable `code` strings let clients and alerting rules match errors without parsing text.
- **Do not leak internals.** No stack traces, SQL or class names in API responses. ProblemDetail's `detail` is for the client; the log is for you.
- **Translate at adapter boundaries.** The JPA adapter may turn `OptimisticLockingFailureException` into a domain `ConcurrentModificationException`; the payment adapter turns HTTP 5xx into `PaymentProviderUnavailableException`. The domain never sees `HttpClientErrorException`.
- **Do not use exceptions for control flow** in hot paths: creating stack traces is expensive. If you must, a pre-built exception or `super(message, null, false, false)` (no stack trace) is an option for very frequent, expected failures.

---

## 18. API design conventions

This section is about Java APIs: the public surface of classes and modules. REST API conventions (resource naming, status codes, versioning, pagination) are covered in [REST controllers](06-spring-web-and-security.md#2-rest-controllers) and [API versioning](06-spring-web-and-security.md#7-api-versioning).

### Method and type design

| Convention | Why | Example |
|---|---|---|
| Accept interfaces, return specific-but-safe types | Flexibility for callers, clarity for results | Accept `Collection<OrderItem>`, return `List<OrderItem>` (unmodifiable) |
| Return empty collections, never `null` | Callers can iterate without checks | `List.of()` |
| `Optional` for "maybe absent" return values only | Makes absence explicit | `Optional<Order> findById(OrderId)`; not for fields or parameters |
| Value types instead of primitives at boundaries | Type safety, validation in one place | `OrderId`, `Money`, `Quantity` |
| Few parameters (3 or fewer is a good target) | Call sites stay readable | Group into a record or command when more |
| No boolean flag parameters | `place(order, true, false)` is unreadable | Two methods, an enum, or an options record |
| Fail fast on invalid arguments | Errors appear near the cause | `Objects.requireNonNull`, compact constructor checks |
| Immutable inputs and outputs | Thread safety, no defensive copying downstream | Records, `List.copyOf` |
| Minimal visibility | Smaller API to maintain | Package-private by default, `public` deliberately |
| Document the contract, not the implementation | Callers need preconditions, results, exceptions | Javadoc `@throws` for unchecked exceptions that callers may handle |

Null conventions: decide one, write it down, and enforce it. Many projects adopt "non-null by default" with **JSpecify** annotations (`@NullMarked` on a package, `@Nullable` where null is allowed); Spring Framework 7 itself uses JSpecify annotations across its API, and tools like NullAway can check them at compile time.

```java
// package-info.java
@org.jspecify.annotations.NullMarked
package com.example.orders.domain;
```

```java
public interface Orders {
    Optional<Order> findById(OrderId id);                   // absence via Optional
    @Nullable Order findByExternalReference(String ref);   // or explicitly nullable when Optional is awkward
}
```

### Designing a module's public API

- **Expose use cases, not internals.** `OrderManagement.place(PlaceOrder)` rather than `OrderRepository` and `Order` setters.
- **Expose events as part of the API.** Other modules depend on `OrderPlaced`; keep it stable and additive.
- **Keep the API surface small.** Every public type is a promise. In Spring Modulith, only the base package (and named interfaces) is API, which makes this explicit.
- **Do not leak persistence types.** JPA entities in a module API invite other modules to navigate lazy associations and to modify state outside the owning transaction.
- **Evolve compatibly.** Add methods and record components carefully (adding a record component changes the canonical constructor, a breaking change for callers); prefer new methods or overloads, deprecate before removing, and mark internal-but-public types (`@API(status = INTERNAL)` from apiguardian, or simply a package named `internal`).

### Naming

| Kind | Convention | Examples |
|---|---|---|
| Use case / application service | Verb or "<Noun>Management" | `PlaceOrder`, `CancelOrder`, `OrderManagement` |
| Domain repository port | Plural noun or `<Aggregate>Repository` | `Orders`, `OrderRepository` |
| Outbound port for external system | Capability noun | `PaymentGateway`, `CustomerDirectory`, `StockLedger` |
| Adapter | Technology + port | `JpaOrders`, `AcmePayAdapter`, `KafkaOrderEvents` |
| Event | Past tense | `OrderPlaced`, `PaymentDeclined` |
| Command | Imperative | `PlaceOrder`, `CancelOrder` |
| Exceptions | What went wrong + `Exception` | `OrderNotFoundException` |
| DTOs at the web boundary | `<Action>Request`, `<Thing>Response` | `CreateOrderRequest`, `OrderResponse` |

Avoid vague suffixes that hide responsibilities: `Manager`, `Helper`, `Util`, `Processor`, `Handler` without a qualifier. If a name does not tell you what the class does, it probably does several things.

### DTOs and mapping

Keep three shapes apart where the domain has real logic:

| Shape | Lives in | Purpose |
|---|---|---|
| Web DTO (`CreateOrderRequest`, `OrderResponse`) | Web adapter | API contract, validation annotations, JSON shape |
| Domain model (`Order`, `OrderItem`) | Domain | Rules and invariants |
| Persistence model (`OrderEntity`) | Persistence adapter (optional) | Table mapping |

Map explicitly with small static methods (`OrderResponse.from(order)`) or MapStruct for large models ([MapStruct](04-testing-logging-libraries.md#19-mapstruct)). For CRUD services with no domain logic, one model end to end is acceptable; do not add mapping layers you cannot justify.

---

## 19. Measuring performance with JMH

Architecture discussions often include performance claims: "records are slower", "streams are slow", "the extra mapping layer costs too much", "virtual threads will fix it". Microbenchmarks answer the narrow questions; load tests and profiling (JFR, see [JFR and JMC](02-concurrency-and-jvm.md#18-java-flight-recorder-and-mission-control)) answer the system-level ones. **JMH** (Java Microbenchmark Harness, from the OpenJDK project) is the standard tool for microbenchmarks because it handles the JVM effects that make naive timing loops lie.

### Why naive benchmarks lie

| Effect | What happens | How JMH helps |
|---|---|---|
| Warm-up / JIT | First iterations run interpreted, later ones compiled and optimized | Separate warm-up iterations |
| Dead-code elimination | Result unused, JIT removes the computation entirely | Return values or use `Blackhole` |
| Constant folding | Inputs known at compile time, result precomputed | Inputs from `@State` fields, not literals |
| On-stack replacement | Long loop compiled mid-run in an unrepresentative way | JMH generates the measurement loop |
| Profile pollution | Earlier benchmarks in the same JVM skew inlining decisions | Each benchmark forks a fresh JVM (`@Fork`) |
| GC and noise | Allocation-heavy code pays GC at random points | Many iterations, statistics, `-prof gc` |

### Project setup

JMH benchmarks normally live in a separate module or source set, so they are not part of the application jar.

Maven, generated from the official archetype:

```bash
mvn archetype:generate \
  -DinteractiveMode=false \
  -DarchetypeGroupId=org.openjdk.jmh \
  -DarchetypeArtifactId=jmh-java-benchmark-archetype \
  -DarchetypeVersion=1.37 \
  -DgroupId=com.example.orders \
  -DartifactId=orders-benchmarks \
  -Dversion=1.0-SNAPSHOT

cd orders-benchmarks
mvn clean verify
java -jar target/benchmarks.jar
```

Or added to an existing Maven module by hand:

```xml
<dependencies>
    <dependency>
        <groupId>org.openjdk.jmh</groupId>
        <artifactId>jmh-core</artifactId>
        <version>1.37</version>
    </dependency>
    <dependency>
        <groupId>org.openjdk.jmh</groupId>
        <artifactId>jmh-generator-annprocess</artifactId>
        <version>1.37</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
<!-- Configure maven-compiler-plugin <annotationProcessorPaths> with jmh-generator-annprocess,
     and build an uber jar with maven-shade-plugin (Main-Class org.openjdk.jmh.Main), as the archetype does. -->
```

Gradle, with the community `me.champeau.jmh` plugin (benchmarks go in `src/jmh/java`):

```kotlin
plugins {
    java
    id("me.champeau.jmh") version "0.7.4"
}

jmh {
    jmhVersion = "1.37"
    warmupIterations = 3
    iterations = 5
    fork = 2
    // includes = listOf("MoneyBenchmark")
    // profilers = listOf("gc")
}
```

```bash
./gradlew jmh                    # results in build/results/jmh/
```

> **Version note:** JMH 1.37 (August 2023) is still the latest JMH release on Maven Central. The `me.champeau.jmh` plugin is a community project; 0.7.4 (October 2026) is the current version, is built with Gradle 9 and fixes Gradle 9 deprecations, so use it rather than 0.7.3 on Gradle 9.

### A benchmark

Question: does wrapping amounts in a `Money` record, as the domain model does, cost measurably more than raw `BigDecimal` when totalling an order?

```java
package com.example.orders.bench;

import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.infra.Blackhole;

@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 3, time = 1)
@Measurement(iterations = 5, time = 1)
@Fork(value = 2, jvmArgsAppend = {"-Xms1g", "-Xmx1g"})
@State(Scope.Benchmark)
public class OrderTotalBenchmark {

    @Param({"3", "30", "300"})                         // run each benchmark for several sizes
    int lines;

    List<BigDecimal> rawPrices;
    List<Money> moneyPrices;

    @Setup(Level.Trial)                                // once per fork, not timed
    public void setUp() {
        var random = new Random(42);                    // fixed seed: reproducible inputs
        rawPrices = IntStream.range(0, lines)
                .mapToObj(i -> BigDecimal.valueOf(random.nextInt(10_000), 2))
                .toList();
        moneyPrices = rawPrices.stream().map(p -> new Money(p, Currency.getInstance("EUR"))).toList();
    }

    @Benchmark
    public BigDecimal rawLoop() {                       // returning the result defeats dead-code elimination
        BigDecimal sum = BigDecimal.ZERO;
        for (BigDecimal p : rawPrices) sum = sum.add(p);
        return sum;
    }

    @Benchmark
    public Money moneyStream() {
        return moneyPrices.stream().reduce(Money::plus).orElseThrow();
    }

    @Benchmark
    public void moneyLoopBlackhole(Blackhole bh) {      // Blackhole when there are several results
        Money sum = moneyPrices.getFirst();
        for (int i = 1; i < moneyPrices.size(); i++) sum = sum.plus(moneyPrices.get(i));
        bh.consume(sum);
    }
}
```

Running and reading results:

```bash
java -jar target/benchmarks.jar OrderTotalBenchmark -prof gc        # add allocation rate per op
java -jar target/benchmarks.jar -l                                   # list benchmarks
java -jar target/benchmarks.jar -h                                   # all options
java -jar target/benchmarks.jar OrderTotalBenchmark -p lines=300 -f 1 -wi 2 -i 3   # override params
java -jar target/benchmarks.jar -rf json -rff results.json           # machine-readable output
```

```text
Benchmark                               (lines)  Mode  Cnt     Score    Error  Units
OrderTotalBenchmark.moneyLoopBlackhole      300  avgt   10  2650.120 ± 41.522  ns/op
OrderTotalBenchmark.moneyStream             300  avgt   10  2701.844 ± 37.090  ns/op
OrderTotalBenchmark.rawLoop                 300  avgt   10  2398.561 ± 25.317  ns/op
```

(Illustrative output: your numbers will differ.) Read **Score ± Error** together: if the error intervals overlap, you have not shown a difference. Here the wrapper costs roughly 10% on a microsecond-scale operation that runs once per request next to a database round-trip of milliseconds: not a reason to give up value objects.

### Key annotations

| Annotation | Purpose |
|---|---|
| `@Benchmark` | Method to measure |
| `@BenchmarkMode` | `Throughput` (ops/time), `AverageTime`, `SampleTime` (latency distribution), `SingleShotTime` (cold start), `All` |
| `@OutputTimeUnit` | Unit for results |
| `@State(Scope.Benchmark / Thread / Group)` | Holder of inputs; scope defines sharing between threads |
| `@Setup` / `@TearDown(Level.Trial / Iteration / Invocation)` | Prepare inputs outside the measurement; avoid `Invocation` level for fast benchmarks (it adds overhead) |
| `@Param` | Run the benchmark for each value |
| `@Warmup`, `@Measurement` | Iterations and durations |
| `@Fork` | Number of fresh JVMs; `jvmArgsAppend` for flags (GC choice, heap) |
| `@Threads` | Concurrent threads calling the benchmark |
| `@OperationsPerInvocation` | Normalize when one call performs N operations |
| `Blackhole.consume` | Sink for values that would otherwise be dead code |

### Profilers

| Option | Shows |
|---|---|
| `-prof gc` | Allocation rate per operation and GC counts: the quickest way to compare designs for allocation |
| `-prof stack` | Simple sampling of hot stacks |
| `-prof jfr` | Records a JFR file per fork for analysis in JMC |
| `-prof perfasm` / `-prof perfnorm` | Hardware counters and hot assembly (Linux `perf`, plus hsdis for disassembly) |
| `-prof async` | async-profiler integration (needs the async-profiler library installed) |

### Pitfalls and good practice

- **Benchmark the question, not the code.** Write down what decision the result will inform. "Is A faster than B for 30-line orders?" is answerable; "how fast is my service?" is a load test.
- **Return or consume every result.** Otherwise the JIT may delete the work and you measure nothing.
- **Do not use literals or `final` constants as inputs.** Read them from `@State` fields to avoid constant folding.
- **Do not loop inside the benchmark** to "amplify" the measurement; let JMH call the method. If you must, use `@OperationsPerInvocation`.
- **Use several `@Param` sizes.** Algorithmic differences often flip between small and large inputs.
- **Fork at least once (default 5 forks).** `@Fork(0)` runs in the harness JVM and gives polluted, misleading results.
- **Run on a quiet machine,** not a laptop on battery or a shared CI runner, and keep the JDK and flags identical between comparisons.
- **Pin the GC and heap** with `jvmArgsAppend` when allocation matters; results under different collectors are not comparable.
- **Check significance:** overlapping error margins mean "no detectable difference".
- **Microbenchmarks do not predict system throughput.** A 2x faster mapper in a request dominated by I/O changes nothing; confirm with a load test (Gatling, k6, JMeter) and JFR in a realistic environment.
- **Do not benchmark Spring beans with the full context** in JMH unless that is the question; startup and proxies dominate. Benchmark the plain classes.

---

## 20. Refactoring walkthrough: from anemic layers to hexagonal

This section takes a typical orders service, the kind most of this series has used for brevity, and moves it step by step to ports and adapters. Each step leaves the application working and tested; you can stop at any step that is good enough.

### Step 0: the starting point

```text
com.example.orders
├── OrderController.java
├── OrderService.java
├── OrderRepository.java          (Spring Data JPA)
├── Order.java, OrderItem.java    (JPA entities with getters/setters)
├── OrderStatus.java
└── CreateOrderRequest.java, OrderResponse.java, OrderItemRequest.java
```

```java
@Entity @Table(name = "orders")
public class Order {
    @Id private UUID id;
    private UUID customerId;
    @Enumerated(EnumType.STRING) private OrderStatus status;
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();
    private BigDecimal total;
    private Instant createdAt;
    // getters and setters for everything
}

@Service
public class OrderService {
    private final OrderRepository orders;
    private final ProductRepository products;
    private final RestClient paymentClient;
    private final ApplicationEventPublisher events;

    // constructor omitted

    @Transactional
    public OrderResponse place(CreateOrderRequest request) {
        if (request.items().isEmpty()) throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "no items");
        var order = new Order();
        order.setId(UUID.randomUUID());
        order.setCustomerId(request.customerId());
        order.setStatus(OrderStatus.NEW);
        order.setCreatedAt(Instant.now());
        BigDecimal total = BigDecimal.ZERO;
        for (var requested : request.items()) {
            var product = products.findBySku(requested.sku()).orElseThrow();
            var item = new OrderItem();
            item.setOrder(order);
            item.setSku(requested.sku());
            item.setQuantity(requested.quantity());
            item.setUnitPrice(product.getPrice());
            order.getItems().add(item);
            total = total.add(product.getPrice().multiply(BigDecimal.valueOf(requested.quantity())));
        }
        order.setTotal(total);
        orders.save(order);
        events.publishEvent(new OrderPlaced(order.getId(), order.getCustomerId(), total, Instant.now()));
        return OrderResponse.from(order);
    }

    @Transactional
    public void cancel(UUID id) {
        var order = orders.findById(id).orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
        if (order.getStatus() == OrderStatus.SHIPPED) {
            throw new ResponseStatusException(HttpStatus.CONFLICT, "already shipped");
        }
        order.setStatus(OrderStatus.CANCELLED);
    }

    @Transactional
    public void pay(UUID id) {
        var order = orders.findById(id).orElseThrow();
        var response = paymentClient.post().uri("/charges")
                .body(Map.of("orderId", id, "amountCents", order.getTotal().movePointRight(2).longValueExact()))
                .retrieve().body(Map.class);
        if ("succeeded".equals(response.get("status"))) {
            order.setStatus(OrderStatus.PAID);
        }
    }
}
```

What hurts:

| Symptom | Consequence |
|---|---|
| Rules spread over the service (`SHIPPED` check, empty check, total computation) | `pay` happily marks a `CANCELLED` order as `PAID`; a batch job that sets status directly bypasses every check |
| `total` stored and computed outside `Order` | Total can drift from items |
| Service throws `ResponseStatusException` | Business logic depends on HTTP; reuse from a Kafka listener produces HTTP status codes |
| Payment provider JSON in the service | Changing provider means editing business code; untestable without HTTP stubs |
| `Instant.now()` and `UUID.randomUUID()` inline | Non-deterministic tests |
| Every test needs Spring + database + HTTP stub | Slow suite, rules rarely tested in isolation |

### Step 1: pin the behaviour with tests

Before moving code, cover the current behaviour from the outside: a few `@SpringBootTest` + Testcontainers tests through the HTTP API or through `OrderService` (as in the [README quick start](README.md#quick-start-the-shape-of-a-spring-boot-service)). These tests must keep passing after every following step; they are the safety net, not the long-term unit tests.

```java
@SpringBootTest
@Testcontainers
class OrderLifecycleIT {
    @Container @ServiceConnection
    static PostgreSQLContainer postgres = new PostgreSQLContainer("postgres:17-alpine");

    @Autowired OrderService service;

    @Test
    void cannotCancelShippedOrder() { /* place, pay (payment provider stubbed with WireMock), ship, cancel -> 409 */ }

    @Test
    void totalIsSumOfItems() { /* place with 2 items, assert total */ }
}
```

### Step 2: move rules into the entity

Still a JPA entity, still one package, but now the entity guards its own state. This single step removes most of the anemia.

```java
@Entity @Table(name = "orders")
public class Order {
    @Id private UUID id;
    private UUID customerId;
    @Enumerated(EnumType.STRING) private OrderStatus status;
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();
    private Instant createdAt;
    private String paymentReference;

    protected Order() {}                                 // for JPA only

    public static Order place(UUID customerId, List<OrderItem> items, Clock clock) {
        if (items.isEmpty()) throw new EmptyOrderException();
        var order = new Order();
        order.id = UUID.randomUUID();
        order.customerId = customerId;
        order.status = OrderStatus.NEW;
        order.createdAt = clock.instant();
        items.forEach(order::attach);
        return order;
    }

    public BigDecimal total() {                          // derived, never stored out of sync
        return items.stream().map(OrderItem::subtotal).reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    public void markPaid(String reference) { moveTo(OrderStatus.PAID); paymentReference = reference; }
    public void ship() { moveTo(OrderStatus.SHIPPED); }
    public void cancel() { moveTo(OrderStatus.CANCELLED); }

    private void attach(OrderItem item) { item.belongTo(this); items.add(item); }

    private void moveTo(OrderStatus next) {
        if (!status.canMoveTo(next)) throw new IllegalOrderTransitionException(id, status, next);
        status = next;
    }

    // getters only, no setters
}
```

(At this step `IllegalOrderTransitionException` takes a `UUID`; it switches to `OrderId` in step 3.) The service shrinks to orchestration, and domain exceptions are mapped to HTTP in an advice (section 17) instead of `ResponseStatusException` in the service. If the stored `total` column is still read by reports, keep it and set it from `total()` in a `@PrePersist`/`@PreUpdate` callback until the reports are migrated.

Unit tests for the rules now need only `new` and a fixed `Clock`:

```java
class OrderTest {
    private final Clock clock = Clock.fixed(Instant.parse("2026-12-01T10:00:00Z"), ZoneOffset.UTC);

    @Test
    void shippedOrderCannotBeCancelled() {
        var order = Order.place(UUID.randomUUID(), List.of(item("ABC-1", 1, "10.00")), clock);
        order.markPaid("ch_1");
        order.ship();

        assertThatThrownBy(order::cancel).isInstanceOf(IllegalOrderTransitionException.class);
    }
}
```

If the domain is moderately complex and the team is happy with JPA annotations in the model, **this step plus value objects (step 3) may be all you need.**

### Step 3: introduce value objects

Replace primitives with the records from section 9: `OrderId`, `Money`, `Sku`, `Quantity`. With JPA still in the model, map them as embeddable records or with `AttributeConverter`s. Signatures become self-documenting (`OrderItem(Sku sku, Quantity quantity, Money unitPrice)`), and validation moves out of services into constructors. The `OrderPlaced` event keeps its `UUID`/`BigDecimal` shape, so listeners and other services are unaffected.

### Step 4: define ports and application services

Create the target package structure and move code into it. Ports are interfaces that the application owns:

```text
com.example.orders
├── domain
│   ├── Order, OrderItem, OrderStatus, OrderId, Money, Sku, Quantity
│   ├── OrderPlaced, OrderCancelled
│   ├── OrderException (+ subclasses)
│   └── Orders                         <- outbound port: persistence
├── application
│   ├── PlaceOrder, PayOrder, CancelOrder      <- use cases (inbound side)
│   ├── PaymentGateway, PaymentResult          <- outbound port: payments
│   └── ProductCatalog                         <- outbound port: prices
└── adapter
    ├── in/web          OrderController, CreateOrderRequest, OrderResponse, OrderErrors, OrderQueries
    ├── out/persistence JpaOrders, OrderEntity, OrderItemEntity, OrderEntityRepository
    ├── out/payment     AcmePayAdapter, AcmePayClient
    └── out/catalog     JdbcProductCatalog
```

```java
package com.example.orders.application;

public interface ProductCatalog {
    Optional<Money> priceOf(Sku sku);
}

@Service
public class PlaceOrder {
    private final Orders orders;
    private final ProductCatalog catalog;
    private final ApplicationEventPublisher events;
    private final Clock clock;

    PlaceOrder(Orders orders, ProductCatalog catalog, ApplicationEventPublisher events, Clock clock) {
        this.orders = orders;
        this.catalog = catalog;
        this.events = events;
        this.clock = clock;
    }

    public record Command(UUID customerId, List<Item> items) {
        public record Item(Sku sku, Quantity quantity) {}
    }

    @Transactional
    public OrderId handle(Command command) {
        List<OrderItem> items = command.items().stream()
                .map(i -> new OrderItem(i.sku(), i.quantity(),
                        catalog.priceOf(i.sku()).orElseThrow(() -> new UnknownProductException(i.sku()))))
                .toList();

        Order order = Order.place(command.customerId(), items, clock);
        orders.save(order);
        order.pullEvents().forEach(events::publishEvent);
        return order.id();
    }
}
```

`ApplicationEventPublisher` and `@Transactional` are Spring types in the application layer, an accepted compromise (section 7). If you want the application layer Spring-free too, introduce an `OrderEvents` port and apply transactions in an adapter or via configuration. `Clock` is a bean defined once (`@Bean Clock clock() { return Clock.systemUTC(); }`).

The payment flow uses the `PaymentGateway` port and the `PaymentResult` sealed type from sections 4 and 17:

```java
@Service
public class PayOrder {
    private final Orders orders;
    private final PaymentGateway payments;

    PayOrder(Orders orders, PaymentGateway payments) {
        this.orders = orders;
        this.payments = payments;
    }

    @Transactional
    public PaymentResult handle(OrderId id) {
        Order order = orders.get(id);
        PaymentResult result = payments.charge(id.value(), order.total());
        if (result instanceof PaymentResult.Approved(var reference)) {
            order.markPaid(reference);                  // the transition rule now protects CANCELLED orders
            orders.save(order);
        }
        return result;
    }
}
```

Calling a remote payment API inside a database transaction holds a connection for the duration of the HTTP call. For high volumes, split it: mark the order "payment pending", commit, call the provider, then record the result; see the saga discussion in [Microservices](09-microservices-spring-cloud.md#10-distributed-data-patterns-saga-outbox-idempotency).

### Step 5: move persistence behind an adapter

Now the domain `Order` (the plain class from section 9) drops its JPA annotations, and a separate persistence model maps to the same tables. The schema does not change, so no migration is needed.

```java
package com.example.orders.adapter.out.persistence;

@Entity @Table(name = "orders")
class OrderEntity {
    @Id UUID id;
    UUID customerId;
    @Enumerated(EnumType.STRING) OrderStatus status;
    String paymentReference;
    Instant createdAt;
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    List<OrderItemEntity> items = new ArrayList<>();
}

interface OrderEntityRepository extends JpaRepository<OrderEntity, UUID> {
    @EntityGraph(attributePaths = "items")
    Optional<OrderEntity> findWithItemsById(UUID id);

    @EntityGraph(attributePaths = "items")
    List<OrderEntity> findByCustomerIdAndStatusIn(UUID customerId, Collection<OrderStatus> statuses);
}

@Component
class JpaOrders implements Orders {
    private final OrderEntityRepository repository;

    JpaOrders(OrderEntityRepository repository) { this.repository = repository; }

    @Override
    public Optional<Order> findById(OrderId id) {
        return repository.findWithItemsById(id.value()).map(JpaOrders::toDomain);
    }

    @Override
    public void save(Order order) {
        OrderEntity entity = repository.findWithItemsById(order.id().value()).orElseGet(OrderEntity::new);
        copy(order, entity);
        repository.save(entity);
    }

    @Override
    public List<Order> findOpenFor(UUID customerId) {
        return repository.findByCustomerIdAndStatusIn(customerId, EnumSet.of(OrderStatus.NEW, OrderStatus.PAID))
                .stream().map(JpaOrders::toDomain).toList();
    }

    private static Order toDomain(OrderEntity e) {
        var items = e.items.stream()
                .map(i -> new OrderItem(new Sku(i.sku), new Quantity(i.quantity),
                        new Money(i.unitPrice, Currency.getInstance(i.currency))))
                .toList();
        return Order.rehydrate(OrderId.of(e.id), e.customerId, items, e.status, e.paymentReference, e.createdAt);
    }

    private static void copy(Order order, OrderEntity e) {
        e.id = order.id().value();
        e.customerId = order.customerId();
        e.status = order.status();
        e.paymentReference = order.paymentReference().orElse(null);
        e.createdAt = order.createdAt();
        e.items.clear();                                  // simple strategy: replace children
        order.items().forEach(i -> e.items.add(OrderItemEntity.of(e, i)));
    }
}
```

Trade-offs to be honest about:

| Gain | Cost |
|---|---|
| Domain is plain Java: no proxies, no no-arg constructor, no lazy-loading surprises | Mapping code to write and test |
| Schema can evolve without touching the domain, and vice versa | Optimistic locking (`@Version`) must be carried through the domain object explicitly |
| Domain tests need no JPA | Lose some JPA conveniences (dirty checking of the domain object, lazy loading) |

Replacing children on every save is fine for small aggregates; for large ones, diff the collections or keep the JPA-annotated domain from step 2. This is the step most teams should debate rather than adopt by reflex. **Spring Data JDBC** is a good middle ground: it is designed around DDD aggregates (one repository per aggregate root, children saved with the root, no lazy loading, no dirty checking), so a domain-shaped class maps with far fewer surprises; see [Choosing a data access approach](07-spring-data-and-messaging.md#1-choosing-a-data-access-approach).

### Step 6: thin web adapter

```java
package com.example.orders.adapter.in.web;

@RestController
@RequestMapping("/api/orders")
class OrderController {
    private final PlaceOrder placeOrder;
    private final CancelOrder cancelOrder;
    private final OrderQueries queries;                   // read side: projections straight from the DB

    OrderController(PlaceOrder placeOrder, CancelOrder cancelOrder, OrderQueries queries) {
        this.placeOrder = placeOrder;
        this.cancelOrder = cancelOrder;
        this.queries = queries;
    }

    @PostMapping
    ResponseEntity<OrderResponse> create(@Valid @RequestBody CreateOrderRequest request) {
        OrderId id = placeOrder.handle(toCommand(request));
        return ResponseEntity.created(URI.create("/api/orders/" + id)).body(queries.byId(id.value()));
    }

    @PostMapping("/{id}/cancel")
    ResponseEntity<Void> cancel(@PathVariable UUID id,
                                @RequestParam(defaultValue = "customer request") String reason) {
        cancelOrder.handle(new OrderCommand.CancelOrder(OrderId.of(id), reason));
        return ResponseEntity.noContent().build();
    }

    private static PlaceOrder.Command toCommand(CreateOrderRequest r) {
        return new PlaceOrder.Command(r.customerId(), r.items().stream()
                .map(i -> new PlaceOrder.Command.Item(new Sku(i.sku()), new Quantity(i.quantity())))
                .toList());
    }
}
```

`CreateOrderRequest` and `OrderResponse` keep the JSON shape used in the rest of the series, so API clients see no change. `OrderQueries` returns `OrderResponse` directly from a `JdbcClient` query or a Spring Data projection: reads do not need to go through the aggregate. An invalid SKU in the request now fails in `new Sku(...)`; map `IllegalArgumentException` from value-object constructors to 400 in the advice, or validate the DTO with Bean Validation first so clients get field-level errors.

### Step 7: lock the structure in

Add the rules that keep the new structure from eroding:

```java
@AnalyzeClasses(packages = "com.example.orders", importOptions = ImportOption.DoNotIncludeTests.class)
class OrdersArchitectureTest {

    @ArchTest
    static final ArchRule hexagonal = onionArchitecture()
            .domainModels("..orders.domain..")
            .applicationServices("..orders.application..")
            .adapter("web", "..orders.adapter.in.web..")
            .adapter("persistence", "..orders.adapter.out.persistence..")
            .adapter("payment", "..orders.adapter.out.payment..")
            .adapter("catalog", "..orders.adapter.out.catalog..");

    @ArchTest
    static final ArchRule domainIsPlainJava = noClasses().that().resideInAPackage("..orders.domain..")
            .should().dependOnClassesThat().resideInAnyPackage("org.springframework..", "jakarta..");
}
```

If the orders service is one module of a larger modular monolith, `ApplicationModules.of(ShopApplication.class).verify()` additionally keeps other modules out of `orders.domain` and `orders.adapter` (they are sub-packages, hence internal).

### Step 8: the resulting test pyramid

| Level | Example | Needs |
|---|---|---|
| Domain unit tests | `OrderTest`: transitions, totals, events recorded | Plain JUnit, fixed `Clock` |
| Application tests | `PlaceOrderTest` with an in-memory `Orders` fake and a stub `ProductCatalog` | Plain JUnit, no Spring |
| Adapter tests | `JpaOrdersIT` (round-trip mapping), `AcmePayAdapterTest` (WireMock), `OrderControllerTest` (MockMvc slice) | Spring slices, Testcontainers |
| Module/system tests | `@ApplicationModuleTest`, the step 1 lifecycle tests | Full or partial context |

An in-memory fake for the persistence port is a few lines and makes application tests fast and readable:

```java
class InMemoryOrders implements Orders {
    private final Map<OrderId, Order> store = new HashMap<>();

    @Override public Optional<Order> findById(OrderId id) { return Optional.ofNullable(store.get(id)); }
    @Override public void save(Order order) { store.put(order.id(), order); }

    @Override
    public List<Order> findOpenFor(UUID customerId) {
        return store.values().stream()
                .filter(o -> o.customerId().equals(customerId))
                .filter(o -> o.status() == OrderStatus.NEW || o.status() == OrderStatus.PAID)
                .toList();
    }
}

class PlaceOrderTest {
    private final Clock clock = Clock.fixed(Instant.parse("2026-12-01T10:00:00Z"), ZoneOffset.UTC);
    private final InMemoryOrders orders = new InMemoryOrders();
    private final List<Object> published = new ArrayList<>();
    private final ProductCatalog catalog = sku -> Optional.of(Money.of("9.90", "EUR"));
    private final PlaceOrder placeOrder = new PlaceOrder(orders, catalog, published::add, clock);

    @Test
    void placesOrderAndPublishesEvent() {
        var id = placeOrder.handle(new PlaceOrder.Command(UUID.randomUUID(),
                List.of(new PlaceOrder.Command.Item(new Sku("ABC-1"), new Quantity(2)))));

        assertThat(orders.get(id).total()).isEqualTo(Money.of("19.80", "EUR"));
        assertThat(published).singleElement().isInstanceOf(OrderPlaced.class);
    }
}
```

(`ApplicationEventPublisher` has a single abstract method, `publishEvent(Object)`, so `published::add` works as a test double. The test sits in the same package as `PlaceOrder` because its constructor is package-private.) See [Test doubles: mock, fake or real?](04-testing-logging-libraries.md#8-test-doubles-mock-fake-or-real) for when a fake beats a Mockito mock.

### Before and after

| Aspect | Step 0 | Step 8 |
|---|---|---|
| Where rules live | `OrderService` methods | `Order` and value objects |
| Business code depends on | JPA, HTTP, Spring MVC | Nothing (domain); Spring transactions and events (application) |
| Change payment provider | Edit `OrderService` | New adapter class |
| Reuse a use case from a Kafka listener | Copy logic, or call a service that throws HTTP exceptions | Call `PlaceOrder.handle` from a messaging adapter |
| Rule tests | Spring + database | Milliseconds, plain JUnit |
| Architecture drift | Unnoticed | Fails ArchUnit / Spring Modulith tests |
| Number of types | About 8 | About 25 |

The last row is the honest cost. Apply the full treatment to the parts of the system where rules and integrations justify it, and keep simple CRUD features simple.

---

## 21. Legacy you will still see

| You will see | What it is | Modern equivalent |
|---|---|---|
| `XxxServiceImpl` for every `XxxService` interface | Interface per class "for testability", from before Mockito could mock classes easily | A concrete class; introduce an interface when there is a real port or a second implementation |
| Huge `@Service` classes with entities as data bags | Anemic domain model, transaction scripts everywhere | Rich entities and value objects, use-case classes |
| Package by layer (`controller`, `service`, `dao`, `model`) | Early Spring/J2EE convention | Package by feature, application modules |
| DAO + DTO + VO + BO + PO classes for each concept | J2EE-era layering | Records for DTOs and values; fewer shapes |
| EJB session facades, Service Locator, Business Delegate | Core J2EE patterns for remote EJBs and JNDI lookups | DI container, plain application services |
| Hand-written visitors and `instanceof` chains with casts | Pre-Java-21 type dispatch | Sealed types + pattern matching `switch` |
| Mutable JavaBeans and builders for everything | Pre-record boilerplate (often via Lombok) | Records, static factories, withers |
| `getInstance()` singletons with double-checked locking | Pre-DI global access | Container-managed beans; `enum` singleton; holder idiom |
| `throws BusinessException` on every method | Checked-exception-heavy style | Unchecked domain exceptions, sealed result types |
| `java.util.Observable` / `Observer` | Deprecated since Java 9 | Application events, `java.util.concurrent.Flow`, listener interfaces |
| `javax.persistence` annotations on domain classes | Pre-Jakarta EE 9 | `jakarta.persistence` (see [From javax to jakarta](10-jakarta-ee-and-quarkus.md#2-from-javax-to-jakarta-a-short-history)) |
| `org.moduliths` packages | The experimental predecessor of Spring Modulith | `org.springframework.modulith` |
| Spring Modulith 1.x `IncompleteEventPublications`, 1.x registry schema | Spring Modulith before 2.0 | `FailedEventPublications`, the 2.x status lifecycle and schema |
| Microbenchmarks with `System.currentTimeMillis()` loops | Pre-JMH habit | JMH |
| OSGi bundles for modularity | Runtime module system, still in some app servers and Eclipse RCP | Build modules, Spring Modulith, JPMS |

---

## 22. Best practices

1. **Start with boundaries, not layers.** Package by feature; identify bounded contexts before choosing layers.
2. **Keep the domain framework-free** where it has real rules; accept Spring annotations in the application layer.
3. **Model with types**: records for values, sealed types for alternatives, enums with transition tables for lifecycles.
4. **Make entities guard their invariants.** No public setters on aggregates; business methods instead.
5. **Reference other aggregates by ID**, change one aggregate per transaction, and use events for the rest.
6. **Use events for "after X, do Y" across modules**, with `@ApplicationModuleListener` and the publication registry when loss is unacceptable.
7. **Treat events and module APIs as contracts**: simple types, additive changes, explicit versioning when they leave the process.
8. **Separate reads from writes** where it helps: rich aggregates for commands, projections for queries.
9. **Inject time and IDs** (`Clock`, ID generators) so domain behaviour is deterministic in tests.
10. **Write architecture rules as tests** (Spring Modulith `verify()`, ArchUnit) and freeze legacy violations rather than skipping the rules.
11. **Map errors in one place** at each edge, with stable error codes; unchecked exceptions for errors, sealed result types for expected outcomes.
12. **Prefer composition and small interfaces**; make classes `final` unless designed for extension.
13. **Benchmark with JMH, confirm with load tests and JFR**; never justify architecture with unmeasured performance claims.
14. **Refactor incrementally** behind outside-in tests; stop when the pain is gone.
15. **Document from code**: generate module diagrams with Spring Modulith's `Documenter` instead of drawing them by hand.

---

## 23. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Anemic domain model with real business rules | Same check duplicated in several services; invalid states in the database | Move rules into entities and value objects (section 20, step 2) |
| Hexagonal everywhere, including CRUD | Five types and two mappers per trivial field; slow feature delivery | Apply ports and adapters only where rules or integrations justify it |
| Interface for every class | `OrderServiceImpl` noise, navigation friction | Interfaces for ports and multiple implementations only |
| Large aggregates (order owns customer, products, invoices) | Lock contention, optimistic locking failures, slow loads | Small aggregates, reference by ID, events between them |
| Modifying several aggregates in one transaction | Deadlocks, long transactions, tight coupling | One aggregate per transaction; eventual consistency via events |
| JPA entities exposed in module APIs or REST responses | `LazyInitializationException`, other modules mutating state, JSON recursion | DTOs/records at boundaries; module API returns IDs or read models |
| Records with mutable components | "Immutable" value changes after construction | `List.copyOf` / defensive copies in the compact constructor |
| `BigDecimal` scale in value equality | `Money(2.0)` not equal to `Money(2.00)` | Normalize scale in the constructor or compare with `compareTo` |
| `default` branch in a switch over a sealed type | New subtype silently handled by the fallback | Omit `default`; let the compiler check exhaustiveness |
| Cyclic dependencies between features | Changes ripple everywhere; cannot extract a module | ArchUnit `slices().should().beFreeOfCycles()`, Modulith `verify()`, events to break cycles |
| Other modules using a module's sub-packages | Hidden coupling; refactorings break other teams | Spring Modulith (sub-packages are internal) or ArchUnit rules; `@NamedInterface` for deliberate exposure |
| Plain `@EventListener` across modules | A listener failure rolls back the publisher's transaction | `@ApplicationModuleListener` (after commit, new transaction, async) |
| `@TransactionalEventListener` for critical side effects | Events lost on a crash between commit and listener | Spring Modulith event publication registry or an outbox |
| Non-idempotent module listeners | Duplicate invoices after a registry resubmission | Unique constraints or processed-event checks |
| Spring Modulith 1.x registry table after upgrading to 2.x | Startup or publication errors from the schema mismatch | Add the 2.x columns (`status`, `completion_attempts`, `last_resubmission_date`) with a migration, or temporarily set `spring.modulith.events.jdbc.use-legacy-structure=true` |
| Async listeners without a configured executor in tests | Flaky module tests, assertions before the listener runs | Use `Scenario` (`andWaitForEventOfType`, `andWaitForStateChange`) instead of sleeps |
| New ArchUnit rule fails with hundreds of violations | The rule gets disabled | `FreezingArchRule.freeze(rule)` and pay the violations down |
| ArchUnit too old for the JDK | Errors about an unsupported class file major version (69 for Java 25) | ArchUnit 1.4.1+ for Java 25, 1.5.0+ for Java 27 |
| JPMS in a reflection-heavy Spring app | `InaccessibleObjectException` at run time | `opens` for framework modules, or use Modulith/ArchUnit for internal boundaries |
| Log and rethrow | Same stack trace logged three times per error | Log once, where the exception is handled |
| `ResponseStatusException` in domain or application code | Business logic coupled to HTTP; wrong behaviour for non-HTTP callers | Domain exceptions + `@RestControllerAdvice` mapping |
| Benchmark result unused | Implausibly fast results (fractions of a nanosecond) | Return the value or `Blackhole.consume` it |
| `@Fork(0)` or benchmarks run inside the IDE test runner | Results vary wildly between runs | Use forks; run the JMH jar or the Gradle `jmh` task |
| Comparing scores with overlapping error margins | "Optimizations" that change nothing | Treat overlapping ± intervals as no difference; add iterations and forks |
| Optimizing from microbenchmarks alone | No change in production latency | Profile the real system (JFR), run a load test |

---

## 24. Cheat sheet

```java
// ---- Values, entities, events
public record Money(BigDecimal amount, Currency currency) { public Money { Objects.requireNonNull(amount); Objects.requireNonNull(currency); } }
public record OrderId(UUID value) { public static OrderId newId() { return new OrderId(UUID.randomUUID()); } }
public record OrderPlaced(UUID orderId, UUID customerId, BigDecimal total, Instant occurredAt) {}
public final class Order {                                   // aggregate root: business methods, no setters
    public static Order place(UUID customerId, List<OrderItem> items, Clock clock) { ... }
    public void markPaid(String reference) { moveTo(OrderStatus.PAID); ... }
    public List<Object> pullEvents() { ... }
}

// ---- Alternatives and dispatch
sealed interface PaymentResult { record Approved(String ref) implements PaymentResult {} record Declined(String reason) implements PaymentResult {} }
String text = switch (result) { case Approved(var ref) -> "ok " + ref; case Declined(var reason) -> "declined: " + reason; };

// ---- Strategy registry and decorator
Map<PaymentMethod, PaymentGateway> byMethod = gateways.stream().collect(toUnmodifiableMap(PaymentGateway::method, identity()));
@Bean PaymentGateway paymentGateway(AcmePayClient c, MeterRegistry r) { return new MeteredPaymentGateway(new AcmePayAdapter(c), r); }

// ---- Ports and adapters
public interface Orders { Optional<Order> findById(OrderId id); void save(Order order); }   // domain (outbound port)
@Component class JpaOrders implements Orders { ... }                                       // adapter.out.persistence
@Service public class PlaceOrder { @Transactional public OrderId handle(Command c) { ... } } // application (use case)

// ---- Spring Modulith
ApplicationModules.of(ShopApplication.class).verify();
new Documenter(ApplicationModules.of(ShopApplication.class)).writeDocumentation();
@ApplicationModuleListener void on(OrderPlaced event) { ... }           // async, after commit, new transaction
@Externalized("orders.placed::#{#this.orderId()}") public record OrderPlaced(...) {}
@ApplicationModuleTest class OrdersTests {
    @Test void places(Scenario s) { s.stimulate(() -> orders.place(cmd)).andWaitForEventOfType(OrderPlaced.class).toArrive(); }
}
// package-info.java: @ApplicationModule(allowedDependencies = {"orders", "shared"})   /   @NamedInterface("events")

// ---- ArchUnit
@AnalyzeClasses(packages = "com.example.shop", importOptions = ImportOption.DoNotIncludeTests.class)
@ArchTest static final ArchRule r1 = noClasses().that().resideInAPackage("..domain..").should().dependOnClassesThat().resideInAPackage("org.springframework..");
@ArchTest static final ArchRule r2 = slices().matching("com.example.shop.(*)..").should().beFreeOfCycles();
@ArchTest static final ArchRule r3 = onionArchitecture().domainModels("..domain..").applicationServices("..application..").adapter("web", "..adapter.in.web..");
@ArchTest static final ArchRule r4 = FreezingArchRule.freeze(layeredArchitecture().consideringOnlyDependenciesInLayers()
        .layer("Web").definedBy("..web..").layer("Service").definedBy("..service..")
        .whereLayer("Web").mayNotBeAccessedByAnyLayer());

// ---- JMH
@State(Scope.Benchmark) @BenchmarkMode(Mode.AverageTime) @OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 3) @Measurement(iterations = 5) @Fork(2)
public class Bench {
    @Param({"10", "1000"}) int n;
    @Setup public void setUp() { /* build inputs from n */ }
    @Benchmark public Object run() { return work(n); }        // return the result: no dead-code elimination
}
```

```bash
mvn archetype:generate -DinteractiveMode=false -DarchetypeGroupId=org.openjdk.jmh \
    -DarchetypeArtifactId=jmh-java-benchmark-archetype -DarchetypeVersion=1.37 \
    -DgroupId=com.example -DartifactId=bench -Dversion=1.0-SNAPSHOT
java -jar target/benchmarks.jar Bench -prof gc -rf json      # run with allocation profiler, JSON results
./gradlew jmh                                                # me.champeau.jmh plugin
```

| Task | Tool / pattern |
|---|---|
| Immutable value with validation | `record` + compact constructor |
| Closed set of alternatives | `sealed interface` + records + exhaustive `switch` |
| Lifecycle rules | Enum transition table inside the aggregate |
| Interchangeable algorithms | Strategy as lambda, or `Map<Key, Bean>` |
| Extra behaviour on one interface | Decorator bean |
| Cross-cutting behaviour by annotation | Spring AOP |
| Isolate an external system's model | Adapter / anticorruption layer |
| Decouple modules | Domain events, `@ApplicationModuleListener` |
| Reliable in-process events | Spring Modulith event publication registry |
| Reliable events to other services | `@Externalized` + `spring-modulith-events-kafka`, or a hand-written outbox |
| Define module boundaries | Spring Modulith packages, `package-info.java` metadata |
| Verify module structure | `ApplicationModules.of(...).verify()` |
| Test one module | `@ApplicationModuleTest` + `Scenario` |
| Module documentation | `Documenter` |
| Layer / onion / naming rules | ArchUnit `layeredArchitecture()`, `onionArchitecture()`, `classes()...` |
| Adopt rules in legacy code | `FreezingArchRule.freeze` |
| Compile-time boundaries | Maven/Gradle modules (Gradle `api` vs `implementation`) |
| Strong encapsulation for libraries | JPMS `module-info.java` |
| Map exceptions to HTTP | `@RestControllerAdvice` + `ProblemDetail` |
| Expected failure outcomes | Sealed result type |
| Microbenchmark | JMH (`-prof gc` for allocation) |
| System-level performance | Load test + JFR |

---

## 25. Official references

- [Spring Modulith reference](https://docs.spring.io/spring-modulith/reference/)
- [Spring Modulith: Fundamentals (application modules)](https://docs.spring.io/spring-modulith/reference/fundamentals.html)
- [Spring Modulith: Verifying application module structure](https://docs.spring.io/spring-modulith/reference/verification.html)
- [Spring Modulith: Working with application events](https://docs.spring.io/spring-modulith/reference/events.html)
- [Spring Modulith: Integration testing application modules](https://docs.spring.io/spring-modulith/reference/testing.html)
- [Spring Modulith: Documenting application modules](https://docs.spring.io/spring-modulith/reference/documentation.html)
- [Spring Framework: Transaction-bound events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html)
- [Spring Data JDBC reference (aggregate-oriented persistence)](https://docs.spring.io/spring-data/relational/reference/)
- [ArchUnit user guide](https://www.archunit.org/userguide/html/000_Index.html)
- [ArchUnit home and releases](https://www.archunit.org/)
- [JMH project page (OpenJDK Code Tools)](https://openjdk.org/projects/code-tools/jmh/)
- [JMH source and samples (OpenJDK on GitHub)](https://github.com/openjdk/jmh)
- [JEP 409: Sealed Classes](https://openjdk.org/jeps/409)
- [JEP 440: Record Patterns](https://openjdk.org/jeps/440)
- [JEP 441: Pattern Matching for switch](https://openjdk.org/jeps/441)
- [JEP 261: Module System](https://openjdk.org/jeps/261)
- [JEP 502: Stable Values (Preview)](https://openjdk.org/jeps/502)
- [dev.java: Learn Java (records, sealed classes, modules)](https://dev.java/learn/)
- [JSpecify](https://jspecify.dev/)
