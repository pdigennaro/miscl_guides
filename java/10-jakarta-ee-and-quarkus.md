# Jakarta EE and Quarkus

**Jakarta EE** is the vendor-neutral, specification-based platform for enterprise Java (formerly Java EE). It defines APIs (CDI, REST, Persistence, Transactions, Validation and more) that several runtimes implement: WildFly, Payara, Open Liberty, GlassFish. **Quarkus** is a Java framework built for containers and fast startup that implements a large subset of those same APIs (plus MicroProfile) and moves as much work as possible from runtime to build time, including optional GraalVM native images.
This guide covers the Jakarta EE history and namespace change, the platform and its profiles, the core specifications with code (CDI, Jakarta REST, JSON-B/JSON-P, Bean Validation, Persistence, Transactions, Jakarta Data), application servers and MicroProfile, and then Quarkus in depth: dev mode, extensions, ArC, Quarkus REST, Panache, configuration, Dev Services, testing and native builds. It ends with a Spring Boot vs Quarkus vs plain Jakarta EE comparison.

The examples reuse the series' **orders service** (`com.example.orders`), so you can compare them directly with the Spring versions in [Spring core and Boot](05-spring-core-and-boot.md), [Spring web and security](06-spring-web-and-security.md) and [Spring data and messaging](07-spring-data-and-messaging.md). Microservice concerns (resilience, tracing, Kubernetes probes) are covered conceptually in [Microservices with Spring Cloud](09-microservices-spring-cloud.md); this guide shows the MicroProfile/Quarkus equivalents. Versions are a **snapshot as of December 2026**: Java 25 LTS, Jakarta EE 11, MicroProfile 7.x, Hibernate ORM 7, Quarkus 3.40 LTS (Quarkus 4.0 was released in November 2026; see section 13). Check release notes before copying coordinates.

## Table of Contents

1. [Where Jakarta EE and Quarkus fit](#1-where-jakarta-ee-and-quarkus-fit)
2. [From javax to jakarta: a short history](#2-from-javax-to-jakarta-a-short-history)
3. [The platform: specifications and profiles](#3-the-platform-specifications-and-profiles)
4. [Project setup and application servers](#4-project-setup-and-application-servers)
5. [CDI: contexts and dependency injection](#5-cdi-contexts-and-dependency-injection)
6. [Jakarta REST (JAX-RS)](#6-jakarta-rest-jax-rs)
7. [JSON-B and JSON-P](#7-json-b-and-json-p)
8. [Jakarta Bean Validation](#8-jakarta-bean-validation)
9. [Jakarta Persistence and Transactions](#9-jakarta-persistence-and-transactions)
10. [Jakarta Data](#10-jakarta-data)
11. [Other specifications at a glance](#11-other-specifications-at-a-glance)
12. [MicroProfile](#12-microprofile)
13. [Testing Jakarta EE applications](#13-testing-jakarta-ee-applications)
14. [Quarkus: the build-time approach](#14-quarkus-the-build-time-approach)
15. [Quarkus: project setup, dev mode and extensions](#15-quarkus-project-setup-dev-mode-and-extensions)
16. [Quarkus: CDI with ArC](#16-quarkus-cdi-with-arc)
17. [Quarkus: REST and REST Client](#17-quarkus-rest-and-rest-client)
18. [Quarkus: Hibernate ORM with Panache](#18-quarkus-hibernate-orm-with-panache)
19. [Quarkus: configuration and profiles](#19-quarkus-configuration-and-profiles)
20. [Quarkus: Dev Services and testing](#20-quarkus-dev-services-and-testing)
21. [Quarkus: packaging, containers and native builds](#21-quarkus-packaging-containers-and-native-builds)
22. [Spring Boot vs Quarkus vs plain Jakarta EE](#22-spring-boot-vs-quarkus-vs-plain-jakarta-ee)
23. [Legacy you will still see](#23-legacy-you-will-still-see)
24. [Common pitfalls](#24-common-pitfalls)
25. [Cheat sheet](#25-cheat-sheet)
26. [Official references](#26-official-references)

---

## 1. Where Jakarta EE and Quarkus fit

Three ways to build the same orders service in Java:

| Approach | Programming model | Runtime | Who defines the APIs |
|---|---|---|---|
| **Spring Boot** | Spring (DI, MVC, Data, Security) + some Jakarta APIs (Persistence, Validation, Servlet) | Embedded server in a jar | The Spring team |
| **Jakarta EE on an application server** | Jakarta APIs (CDI, REST, Persistence, ...) | WildFly, Payara, Open Liberty, GlassFish; the app is a WAR deployed into the server, or the server is packaged with the app | Jakarta EE specifications (Eclipse Foundation working group) |
| **Quarkus** | Mostly Jakarta + MicroProfile APIs (CDI, REST, Persistence) plus Quarkus-specific extensions (Panache, Dev Services) | Its own runtime in a jar or native executable | Specs for the standard parts; the Quarkus project for the rest |

The important insight: **the APIs overlap heavily**. `@Entity`, `@Transactional`, `@NotNull`, `jakarta.inject.Inject`, `@Path` and `@GET` mean the same in all three worlds (Spring supports some of them, not all). Knowing Jakarta EE APIs pays off whichever runtime you use.

### Why choose a specification platform

- **Multiple implementations**: you can move from Payara to Open Liberty with limited effort, and the TCKs (compatibility test suites) keep vendors honest.
- **Long-term stability**: APIs evolve slowly and conservatively; code written for Java EE 7 still looks familiar.
- **Commercial support** from several vendors (Red Hat JBoss EAP, IBM WebSphere Liberty, Payara Enterprise, Oracle).

### Why people choose Quarkus

- Fast startup and low memory (JVM mode), very fast startup and tiny memory in native mode: good for containers, serverless, scale-to-zero.
- Excellent developer experience: live reload in dev mode, Dev Services that start databases and brokers automatically, continuous testing.
- Uses standard APIs you already know, plus pragmatic simplifications (Panache).

---

## 2. From javax to jakarta: a short history

| Year | Release | Notes |
|---|---|---|
| 1999 | J2EE 1.2 | Servlets, EJB, JSP. Heavy XML deployment descriptors |
| 2006 | Java EE 5 | Annotations, JPA 1.0, EJB 3 simplified; the start of "lightweight" Java EE |
| 2009 | Java EE 6 | CDI 1.0, JAX-RS 1.1, Bean Validation, **Web Profile** |
| 2013 | Java EE 7 | JSON-P, Batch, Concurrency Utilities, WebSocket, JMS 2.0 |
| 2017 | Java EE 8 | JSON-B, Security API, CDI 2.0, Servlet 4 (HTTP/2). Last release under Oracle |
| 2017-2019 | Transfer to the Eclipse Foundation | Oracle donated the code and TCKs but kept the "Java" trademark; the platform became **Jakarta EE** |
| 2019 | Jakarta EE 8 | Same APIs as Java EE 8, still in `javax.*`, now under open governance |
| 2020 | **Jakarta EE 9** | **The big bang namespace change: `javax.*` -> `jakarta.*`**. No new features |
| 2021 | Jakarta EE 9.1 | Java 11 support |
| 2022 | Jakarta EE 10 | First real feature release: **Core Profile**, CDI Lite, REST 3.1, Persistence 3.1, Security 3.0 (OpenID Connect) |
| 2025 (June) | **Jakarta EE 11** | Java 17 minimum (Java 21 supported, virtual threads in Concurrency 3.1), records support, new **Jakarta Data 1.0**, Persistence 3.2, Managed Beans and Security Manager dependencies removed |
| in progress | Jakarta EE 12 | Under development at the time of writing; raises the Java baseline to 21. Its release slipped from the original mid-2026 target; check jakarta.ee for status |

### The namespace change in practice

Because Oracle kept the `javax` trademark, every Jakarta EE API package was renamed in EE 9. This is the single biggest source of migration pain in Java ecosystems, and it is why Spring Boot 3 (2022) required Jakarta EE 9+.

| Java EE / Jakarta EE 8 | Jakarta EE 9+ |
|---|---|
| `javax.persistence.Entity` | `jakarta.persistence.Entity` |
| `javax.inject.Inject` | `jakarta.inject.Inject` |
| `javax.ws.rs.GET` | `jakarta.ws.rs.GET` |
| `javax.validation.constraints.NotNull` | `jakarta.validation.constraints.NotNull` |
| `javax.servlet.http.HttpServletRequest` | `jakarta.servlet.http.HttpServletRequest` |
| `javax.transaction.Transactional` | `jakarta.transaction.Transactional` |
| `javax.annotation.PostConstruct` | `jakarta.annotation.PostConstruct` |

**Not renamed** (they belong to Java SE, not to EE): `javax.sql.DataSource`, `javax.crypto.*`, `javax.net.ssl.*`, `javax.naming.*` (JNDI), `javax.xml.parsers.*`, `javax.management.*`, `javax.security.auth.*`. Blind search-and-replace of `javax.` breaks these.

Migration tools:

| Tool | What it does |
|---|---|
| **OpenRewrite** recipes (`org.openrewrite.java.migrate.jakarta.JavaxMigrationToJakarta`) | Rewrites source code, POMs and Gradle files; the usual first choice |
| Eclipse Transformer | Rewrites compiled binaries (jars/wars) for libraries you cannot recompile |
| IntelliJ IDEA "Migrate packages and classes" | IDE refactoring for javax -> jakarta |
| Red Hat Migration Toolkit for Applications (MTA, Windup heritage) | Analysis reports for large application portfolios |

Libraries must be on a Jakarta-compatible version as well (Hibernate 6+, Jersey 3+, RESTEasy 6+, Weld 4+, Tomcat 10+, Jetty 11+). A `javax`-based library on the classpath of a `jakarta` application fails at runtime with `ClassNotFoundException: javax.servlet...` or annotations that are silently ignored.

---

## 3. The platform: specifications and profiles

Jakarta EE is a set of individual specifications (each with an API, a spec document and a TCK) grouped into **profiles**. A runtime is "Jakarta EE 11 compatible" for a profile when it passes that profile's TCK.

### Profiles

| Profile | Purpose | Contents (summary) |
|---|---|---|
| **Core Profile** | Microservices and cloud-native runtimes, ahead-of-time friendly | CDI Lite, Jakarta REST, JSON-B, JSON-P, Annotations, Interceptors, Dependency Injection |
| **Web Profile** | Typical web/back-end applications | Core Profile + full CDI, Servlet, Persistence, Transactions, Validation, Security, Faces, Pages, Expression Language, WebSocket, Concurrency, Enterprise Beans Lite, Data, Authentication |
| **Platform** (full) | Everything | Web Profile + Messaging (JMS), Batch, Connectors, Mail, full Enterprise Beans, Authorization, and others |

Quarkus, Helidon MP and Open Liberty's Core Profile features target the **Core Profile** (and MicroProfile). Application servers ship Web Profile and/or Platform distributions.

### Jakarta EE 11 specification versions

Only the specifications you are most likely to use are listed; see the Jakarta EE 11 release page for the complete set.

| Specification | Package | EE 11 version | In profile | Covered in |
|---|---|---|---|---|
| Contexts and Dependency Injection (CDI) | `jakarta.enterprise.*`, `jakarta.inject` | 4.1 | Core (Lite) / Web (Full) | Section 5 |
| Jakarta RESTful Web Services | `jakarta.ws.rs` | 4.0 | Core | Section 6 |
| JSON Binding | `jakarta.json.bind` | 3.0 | Core | Section 7 |
| JSON Processing | `jakarta.json` | 2.1 | Core | Section 7 |
| Bean Validation | `jakarta.validation` | 3.1 | Web | Section 8 |
| Persistence | `jakarta.persistence` | 3.2 | Web | Section 9 |
| Transactions | `jakarta.transaction` | 2.0 | Web | Section 9 |
| Data | `jakarta.data` | 1.0 (new) | Web | Section 10 |
| Concurrency | `jakarta.enterprise.concurrent` | 3.1 | Web | Section 11 |
| Security | `jakarta.security.enterprise` | 4.0 | Web | Section 11 |
| Servlet | `jakarta.servlet` | 6.1 | Web | Section 11 |
| Faces | `jakarta.faces` | 4.1 | Web | Section 11 |
| Messaging | `jakarta.jms` | 3.1 | Platform | Section 11 |
| Batch | `jakarta.batch` | 2.1 | Platform | Section 11 |

> Spec version numbers above are those of the Jakarta EE 11 release as published by the Eclipse Foundation. If you target EE 10, versions are one step lower for most specs (CDI 4.0, Persistence 3.1, Validation 3.0, no Data).

### Java SE baseline

| Jakarta EE | Minimum Java SE | Also supported |
|---|---|---|
| 9.1 | 11 | 8 (compiled to) |
| 10 | 11 | 17 |
| 11 | 17 | 21 (and newer LTS versions as servers certify them) |

EE 11 servers are certified on Java 17 and 21. Most also run on Java 25 (WildFly 42, for example, recommends it), but check each server's supported JDK list before upgrading production.

---

## 4. Project setup and application servers

### One dependency for the whole API

You compile against the API jar and the **server provides the implementation** at runtime, hence `provided` scope:

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>orders-service</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>war</packaging>

    <properties>
        <maven.compiler.release>25</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <failOnMissingWebXml>false</failOnMissingWebXml>
    </properties>

    <dependencies>
        <!-- Full platform API. Use jakarta.jakartaee-web-api or jakarta.jakartaee-core-api for smaller profiles -->
        <dependency>
            <groupId>jakarta.platform</groupId>
            <artifactId>jakarta.jakartaee-api</artifactId>
            <version>11.0.0</version>
            <scope>provided</scope>
        </dependency>
        <!-- MicroProfile APIs, if your server supports them (section 12) -->
        <dependency>
            <groupId>org.eclipse.microprofile</groupId>
            <artifactId>microprofile</artifactId>
            <version>7.1</version>
            <type>pom</type>
            <scope>provided</scope>
        </dependency>
    </dependencies>

    <build>
        <finalName>orders-service</finalName>
    </build>
</project>
```

The resulting WAR is small (your classes and non-provided libraries only). Do **not** bundle implementations (Hibernate, Jersey, Weld) into a WAR deployed to a full server: you get duplicate classes and class-loading conflicts.

Gradle equivalent ([Build tools](03-build-tools-maven-gradle.md) explains `compileOnly`):

```kotlin
plugins {
    war
}

java {
    toolchain { languageVersion = JavaLanguageVersion.of(25) }
}

dependencies {
    compileOnly("jakarta.platform:jakarta.jakartaee-api:11.0.0")
    compileOnly("org.eclipse.microprofile:microprofile:7.1")
}
```

### Project layout

```
orders-service/
  pom.xml
  src/main/java/com/example/orders/
    OrdersApplication.java          // @ApplicationPath("/api")
    order/Order.java                // @Entity
    order/OrderResource.java        // @Path("/orders")
    order/OrderService.java         // @ApplicationScoped, @Transactional
    order/OrderRepository.java      // Jakarta Data repository or EntityManager-based
  src/main/resources/META-INF/
    persistence.xml                 // persistence unit (section 9)
  src/main/webapp/WEB-INF/
    beans.xml                       // optional since CDI 4.0 (annotated discovery is the default)
```

### Application servers

| Server | Vendor / community | Notes | Dev loop |
|---|---|---|---|
| **WildFly** | Red Hat (community); commercial: JBoss EAP | Modular (JBoss Modules), Galleon/Glow provisioning to trim the server to what you use, bootable jar packaging | `wildfly-maven-plugin` (`wildfly:dev`, `wildfly:deploy`) |
| **Payara Server / Micro** | Payara (GlassFish fork) | Payara Micro runs a WAR from the command line; strong MicroProfile support | `payara-micro-maven-plugin` |
| **Open Liberty** | IBM (open source); commercial: WebSphere Liberty | Fine-grained "features" enabled in `server.xml`; very fast dev mode with hot reload | `liberty-maven-plugin` (`liberty:dev`) |
| **GlassFish** | Eclipse Foundation | Typically the first compatible implementation of a new EE release; less common in production | `cargo` or asadmin |
| **Apache TomEE** | Apache | Tomcat + EE Web Profile pieces; tends to lag new EE releases | `tomee-maven-plugin` |

Jakarta EE 11 compatible versions at the time of writing: GlassFish 8 (final release early 2026), Payara 7 (Azul Payara 7.0.0 and Payara Community 7.2026.5), WildFly 40+ (standard WildFly has the full EE 11 Platform since 40, May 2026; earlier releases only had EE 11 in WildFly Preview) and Open Liberty / WebSphere Liberty 26.0.0.5+ (May 2026). The official compatible-products list on jakarta.ee has the current certifications per profile. TomEE has no EE 11 release yet.

### Open Liberty example

```xml
<!-- src/main/liberty/config/server.xml -->
<server description="orders-service">
    <featureManager>
        <!-- Enable only what you use, or the umbrella feature -->
        <feature>jakartaee-11.0</feature>
        <feature>microProfile-7.1</feature>
    </featureManager>

    <httpEndpoint id="defaultHttpEndpoint" httpPort="9080" httpsPort="9443"/>

    <dataSource id="ordersDS" jndiName="jdbc/orders">
        <jdbcDriver libraryRef="postgresLib"/>
        <properties.postgresql serverName="localhost" portNumber="5432"
                               databaseName="orders" user="orders" password="${env.DB_PASSWORD}"/>
    </dataSource>
    <library id="postgresLib">
        <fileset dir="${shared.resource.dir}/jdbc" includes="postgresql-*.jar"/>
    </library>

    <webApplication location="orders-service.war" contextRoot="/"/>
</server>
```

```bash
mvn liberty:dev      # starts the server, redeploys on every save, runs tests on demand
```

> Feature names follow the pattern `jakartaee-11.0`, `webProfile-11.0`, `microProfile-7.1`. The EE 11 features are fully supported from Liberty 26.0.0.5, which also made the `microProfile-7.0` and `microProfile-7.1` features work with EE 11.

### WildFly example

```bash
# Provision a trimmed WildFly that contains only the subsystems your WAR needs (Glow scans the WAR)
mvn wildfly:package       # with <discover-provisioning-info> enabled in the plugin config
mvn wildfly:dev           # dev mode: redeploys on change
```

Datasources on WildFly are configured with the CLI (`jboss-cli.sh`) or via plugin `<packaging-scripts>`; on Kubernetes, the WildFly datasources feature pack reads env vars such as `POSTGRESQL_DATABASE`.

### Deployment styles

| Style | What you ship | Pros | Cons |
|---|---|---|---|
| Classic | WAR deployed to a long-running shared server | Small artifacts, central admin | Shared server = shared failures; "works on my server" drift |
| **Server in the image** | Container image = server + one WAR | Immutable, one app per server, fits Kubernetes | Larger images (mitigated with trimmed provisioning) |
| Runnable jar | Bootable jar (WildFly), Payara Micro, Liberty runnable jar | Spring Boot-like ergonomics | Vendor-specific packaging |

The modern default is **one application per server, in a container image**.

---

## 5. CDI: contexts and dependency injection

**CDI** is the Jakarta EE component model: dependency injection, lifecycle contexts (scopes), events, interceptors and producers. Everything else in modern Jakarta EE (REST resources, transactions, validation, security) builds on it. If you know Spring's IoC container ([Spring core and Boot](05-spring-core-and-boot.md)), most concepts map directly; the differences are in defaults and in type-safe resolution.

### Beans and bean discovery

A **bean** is a class the container manages. With the default **annotated** discovery mode, a class is a bean only if it has a **bean-defining annotation**: a scope (`@ApplicationScoped`, `@RequestScoped`, `@Dependent`, ...), a stereotype, or `@Interceptor`/`@Decorator`.

```xml
<!-- src/main/webapp/WEB-INF/beans.xml (or META-INF/beans.xml in a jar). Optional since CDI 4.0. -->
<beans xmlns="https://jakarta.ee/xml/ns/jakartaee"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee https://jakarta.ee/xml/ns/jakartaee/beans_4_0.xsd"
       version="4.0"
       bean-discovery-mode="annotated">
</beans>
```

| `bean-discovery-mode` | Meaning |
|---|---|
| `annotated` (default since CDI 4.0, also for an empty `beans.xml`) | Only classes with bean-defining annotations |
| `all` | Every class is a candidate (legacy behaviour; slower, surprising) |
| `none` | Archive is not scanned |

> CDI 4.0 changed the meaning of an **empty** `beans.xml` from `all` to `annotated`. Old applications that relied on un-annotated classes being injectable break after upgrading; add a scope annotation to those classes.

### Scopes

| Scope | Lifetime | Proxy? | Spring analogue |
|---|---|---|---|
| `@ApplicationScoped` | One instance per application | Yes (client proxy, instance created lazily) | singleton |
| `@RequestScoped` | One per HTTP request (or per async task/message, depending on the runtime) | Yes | request |
| `@SessionScoped` | One per HTTP session (must be `Serializable`) | Yes | session |
| `@ConversationScoped` | Spans several requests, demarcated programmatically (Faces) | Yes | none |
| `@Dependent` (default pseudo-scope) | New instance per injection point; lives as long as the bean it is injected into | No | prototype (roughly) |
| `@jakarta.inject.Singleton` (pseudo-scope) | One instance, no proxy | No | singleton without proxy |

Use `@ApplicationScoped` for stateless services. The client proxy is what lets you inject a request-scoped bean into an application-scoped one, and it requires the class to be proxyable (not final, no final public methods, a non-private no-arg constructor).

### Injection

```java
package com.example.orders.order;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class OrderService {

    private final OrderRepository orders;
    private final PriceCalculator prices;

    // Constructor injection: preferred, makes dependencies explicit and testable.
    @Inject
    public OrderService(OrderRepository orders, PriceCalculator prices) {
        this.orders = orders;
        this.prices = prices;
    }

    // CDI needs a no-arg constructor to create the client proxy for normal-scoped beans.
    // A protected one is enough; it is not used to build the real instance.
    protected OrderService() {
        this(null, null);
    }
}
```

The no-arg constructor requirement surprises Spring developers. Some implementations can relax it with non-portable options, and Quarkus (ArC) generates it for you (section 16). Field injection (`@Inject OrderRepository orders;`) avoids it but is harder to test.

### Qualifiers

When several beans implement one type, CDI resolution is **type-safe**: you disambiguate with qualifier annotations, not bean names.

```java
@Qualifier
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.FIELD, ElementType.PARAMETER, ElementType.METHOD})
public @interface Express { }

public interface ShippingCalculator {
    BigDecimal cost(Order order);
}

@ApplicationScoped
class StandardShipping implements ShippingCalculator { ... }   // implicitly @Default

@ApplicationScoped @Express
class ExpressShipping implements ShippingCalculator { ... }

@ApplicationScoped
class CheckoutService {
    @Inject ShippingCalculator standard;            // @Default
    @Inject @Express ShippingCalculator express;    // qualified
}
```

`@Named("x")` exists, mainly for Expression Language (`#{x}` in Faces). Avoid it for injection: string names lose type safety.

Resolution errors are reported at deployment time, which is a big advantage: `Unsatisfied dependencies` (no bean) and `Ambiguous dependencies` (more than one) fail the deployment instead of the first request.

### Producers and disposers

Producers create beans from code you do not own (third-party objects, configured clients):

```java
@ApplicationScoped
class Infrastructure {

    @Produces
    @ApplicationScoped
    java.time.Clock clock() {
        return java.time.Clock.systemUTC();
    }

    @Produces
    @ApplicationScoped
    jakarta.ws.rs.client.Client restClient() {
        return jakarta.ws.rs.client.ClientBuilder.newClient();
    }

    void close(@Disposes jakarta.ws.rs.client.Client client) {
        client.close();     // called when the application context ends
    }
}
```

### Alternatives and programmatic lookup

```java
// Selected globally (thanks to @Priority) instead of the default implementation, e.g. in tests
@Alternative
@Priority(100)
@ApplicationScoped
class FakePaymentGateway implements PaymentGateway { ... }

@ApplicationScoped
class Notifier {
    // Instance<T> = lazy / optional / multiple lookup
    @Inject Instance<NotificationChannel> channels;

    void broadcast(String msg) {
        channels.forEach(c -> c.send(msg));     // iterate over all beans of the type
    }
}
```

### Events

CDI events decouple producers from observers within one application (the counterpart of Spring's `ApplicationEventPublisher`):

```java
public record OrderPlaced(UUID orderId, UUID customerId, BigDecimal total, Instant occurredAt) {}

@ApplicationScoped
public class OrderService {

    @Inject Event<OrderPlaced> orderPlaced;

    @Transactional
    public Order place(CreateOrderRequest request) {
        Order order = ...;
        orderPlaced.fire(new OrderPlaced(order.getId(), order.getCustomerId(), order.getTotal(), Instant.now()));
        return order;
    }
}

@ApplicationScoped
class OrderNotifications {

    // Transactional observer: runs only after the surrounding transaction commits
    void onPlaced(@Observes(during = TransactionPhase.AFTER_SUCCESS) OrderPlaced event) {
        // safe place to send emails
    }

    // Asynchronous observer: notified by orderPlaced.fireAsync(event)
    void audit(@ObservesAsync OrderPlaced event) { ... }
}
```

Transactional observers are the CDI equivalent of Spring's `@TransactionalEventListener`. They do not make cross-system writes atomic: for that use the outbox pattern ([Microservices with Spring Cloud](09-microservices-spring-cloud.md#10-distributed-data-patterns-saga-outbox-idempotency)).

### Interceptors

Interceptors implement cross-cutting concerns (logging, metrics, auditing). `@Transactional` and many security annotations are themselves interceptor bindings.

```java
@InterceptorBinding
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.METHOD})
public @interface Timed { }

@Timed
@Interceptor
@Priority(Interceptor.Priority.APPLICATION)   // enables it globally and orders it
class TimingInterceptor {

    private static final System.Logger LOG = System.getLogger(TimingInterceptor.class.getName());

    @AroundInvoke
    Object time(InvocationContext ctx) throws Exception {
        long start = System.nanoTime();
        try {
            return ctx.proceed();
        } finally {
            LOG.log(System.Logger.Level.DEBUG, "{0} took {1} us",
                    ctx.getMethod().getName(), (System.nanoTime() - start) / 1_000);
        }
    }
}

@ApplicationScoped
@Timed
public class PaymentService { ... }
```

Like Spring AOP proxies, interceptors apply only to calls that go **through the container** (not to `this.method()` self-invocation) and not to private methods.

### Lifecycle callbacks and startup

```java
@ApplicationScoped
class CacheWarmer {

    @PostConstruct
    void init() { /* after injection */ }

    @PreDestroy
    void shutdown() { /* before destruction */ }

    // Eager initialization at startup (CDI 4.0+): observe the Startup event
    void onStart(@Observes jakarta.enterprise.event.Startup event) {
        // load caches, validate configuration
    }
}
```

### CDI Lite vs CDI Full

CDI 4.0 split the spec so that build-time implementations (Quarkus ArC, Helidon, Core Profile runtimes) can be compliant:

| Feature | CDI Lite (Core Profile) | CDI Full (Web Profile, Platform) |
|---|---|---|
| Injection, application/request/dependent scopes, qualifiers, producers, events, interceptor bindings | Yes | Yes |
| Build Compatible Extensions (`BuildCompatibleExtension`) | Yes | Yes |
| Portable Extensions (`jakarta.enterprise.inject.spi.Extension`, runtime reflection) | No | Yes |
| Decorators, specialization, `@SessionScoped`, `@ConversationScoped`, `beans.xml` `all` mode | No | Yes |

### CDI vs Spring at a glance

| Spring | CDI |
|---|---|
| `@Component`, `@Service`, `@Repository` | `@ApplicationScoped` (or another scope) |
| `@Autowired` / constructor injection | `@Inject` / constructor injection |
| `@Bean` in `@Configuration` | `@Produces` method |
| `@Qualifier("name")`, `@Primary` | Custom qualifier annotation, `@Default`, `@Alternative @Priority` |
| `@Scope("prototype")` | `@Dependent` |
| `ApplicationEventPublisher` + `@EventListener` | `Event<T>.fire()` + `@Observes` |
| `@TransactionalEventListener` | `@Observes(during = TransactionPhase.AFTER_SUCCESS)` |
| AOP `@Aspect` | Interceptor + `@InterceptorBinding` |
| `@Profile`, `@ConditionalOn...` | `@Alternative`, MicroProfile Config, Quarkus `@IfBuildProfile` / `@LookupIfProperty` |
| `ObjectProvider<T>` | `Instance<T>` |
| `ApplicationRunner` / `@EventListener(ApplicationReadyEvent.class)` | `@Observes Startup` (Quarkus: `@Observes StartupEvent`, `@Startup`) |

---

## 6. Jakarta REST (JAX-RS)

Jakarta RESTful Web Services (still widely called **JAX-RS**) is the standard annotation-based API for HTTP endpoints and clients. Implementations: Jersey (GlassFish, Payara), RESTEasy (WildFly, and the basis of Quarkus REST), Apache CXF / Open Liberty's implementation.

### Activating it

```java
package com.example.orders;

import jakarta.ws.rs.ApplicationPath;
import jakarta.ws.rs.core.Application;

// All resources found by scanning are served under /api
@ApplicationPath("/api")
public class OrdersApplication extends Application {
}
```

### A resource

```java
package com.example.orders.order;

import java.net.URI;
import java.util.List;
import java.util.UUID;
import jakarta.enterprise.context.RequestScoped;
import jakarta.inject.Inject;
import jakarta.validation.Valid;
import jakarta.ws.rs.*;
import jakarta.ws.rs.core.Context;
import jakarta.ws.rs.core.MediaType;
import jakarta.ws.rs.core.Response;
import jakarta.ws.rs.core.UriInfo;

@Path("/orders")
@RequestScoped
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
public class OrderResource {

    @Inject OrderService orderService;

    @GET
    public List<OrderResponse> list(@QueryParam("status") OrderStatus status,
                                    @QueryParam("page") @DefaultValue("0") int page,
                                    @QueryParam("size") @DefaultValue("20") int size) {
        return orderService.find(status, page, size);
    }

    @GET
    @Path("/{id}")
    public OrderResponse get(@PathParam("id") UUID id) {
        return orderService.get(id);   // throws OrderNotFoundException, mapped below
    }

    @POST
    public Response create(@Valid CreateOrderRequest request, @Context UriInfo uriInfo) {
        OrderResponse created = orderService.place(request);
        URI location = uriInfo.getAbsolutePathBuilder().path(created.id().toString()).build();
        return Response.created(location).entity(created).build();   // 201 + Location header
    }

    @POST
    @Path("/{id}/cancel")
    public OrderResponse cancel(@PathParam("id") UUID id) {
        return orderService.cancel(id);
    }

    @DELETE
    @Path("/{id}")
    public Response delete(@PathParam("id") UUID id) {
        orderService.delete(id);
        return Response.noContent().build();
    }
}
```

DTOs are records:

```java
public record CreateOrderRequest(
        @NotNull UUID customerId,
        @NotEmpty List<@Valid OrderItemRequest> items) {}

public record OrderItemRequest(@NotBlank String sku, @Positive int quantity) {}

public record OrderResponse(UUID id, UUID customerId, OrderStatus status,
                            BigDecimal total, Instant createdAt, List<OrderItemResponse> items) {}
```

`@QueryParam` works with enums, `UUID`, primitives and any type with a `valueOf(String)`/`fromString(String)` static method or a String constructor; for others register a `ParamConverterProvider`.

### Annotations map

| Purpose | Jakarta REST | Spring MVC |
|---|---|---|
| Resource class / base path | `@Path("/orders")` | `@RestController` + `@RequestMapping("/orders")` |
| HTTP method | `@GET`, `@POST`, `@PUT`, `@PATCH`, `@DELETE`, `@HEAD`, `@OPTIONS` | `@GetMapping`, ... |
| Path variable | `@PathParam("id")` | `@PathVariable` |
| Query parameter | `@QueryParam("status")` + `@DefaultValue` | `@RequestParam(defaultValue = ...)` |
| Header / cookie | `@HeaderParam`, `@CookieParam` | `@RequestHeader`, `@CookieValue` |
| Form field | `@FormParam` | `@RequestParam` / `@ModelAttribute` |
| Group of params | `@BeanParam` | parameter object binding |
| Request body | Un-annotated parameter | `@RequestBody` |
| Media types | `@Produces`, `@Consumes` | `produces`, `consumes` attributes |
| Full control of response | `Response` | `ResponseEntity` |
| Request metadata | `@Context UriInfo`, `HttpHeaders`, `SecurityContext` | `HttpServletRequest`, `UriComponentsBuilder` |
| Exception to response | `ExceptionMapper<E>` | `@ExceptionHandler` / `@RestControllerAdvice` |

### Exception mapping

```java
package com.example.orders.web;

import jakarta.ws.rs.core.Response;
import jakarta.ws.rs.ext.ExceptionMapper;
import jakarta.ws.rs.ext.Provider;

@Provider
public class OrderNotFoundMapper implements ExceptionMapper<OrderNotFoundException> {

    @Override
    public Response toResponse(OrderNotFoundException e) {
        // RFC 9457 problem details, built by hand (Jakarta REST has no ProblemDetail type)
        var problem = new Problem("about:blank", "Order not found", 404, e.getMessage());
        return Response.status(404)
                .type("application/problem+json")
                .entity(problem)
                .build();
    }
}

record Problem(String type, String title, int status, String detail) {}
```

Built-in exceptions map to statuses automatically: `NotFoundException` (404), `BadRequestException` (400), `ForbiddenException` (403), `NotAuthorizedException` (401), `WebApplicationException(status)`. A `ConstraintViolationException` from `@Valid` on a resource parameter becomes a 400 response (body format is implementation-specific; write a mapper for a consistent body).

### Filters

```java
@Provider
@PreMatching   // runs before resource matching
public class RequestIdFilter implements ContainerRequestFilter, ContainerResponseFilter {

    @Override
    public void filter(ContainerRequestContext request) {
        if (request.getHeaderString("X-Request-Id") == null) {
            request.getHeaders().putSingle("X-Request-Id", UUID.randomUUID().toString());
        }
    }

    @Override
    public void filter(ContainerRequestContext request, ContainerResponseContext response) {
        response.getHeaders().putSingle("X-Request-Id", request.getHeaderString("X-Request-Id"));
    }
}
```

Use **name binding** (a `@NameBinding` annotation applied to both the filter and specific resources) when a filter should apply only to some endpoints. `ReaderInterceptor`/`WriterInterceptor` wrap entity (de)serialization, e.g. for compression.

### Asynchronous endpoints

Return a `CompletionStage<T>` to free the request thread while waiting; the runtime writes the response when it completes:

```java
@GET
@Path("/{id}/summary")
public CompletionStage<OrderSummary> summary(@PathParam("id") UUID id) {
    return orderService.summaryAsync(id);
}
```

Server-Sent Events are supported with `@Produces(MediaType.SERVER_SENT_EVENTS)` and an injected `SseEventSink`.

### The client API

```java
try (Client client = ClientBuilder.newBuilder()
        .connectTimeout(2, TimeUnit.SECONDS)
        .readTimeout(3, TimeUnit.SECONDS)
        .build()) {

    CustomerDto customer = client.target("http://customers-service/api/customers")
            .path("{id}")
            .resolveTemplate("id", customerId)
            .request(MediaType.APPLICATION_JSON)
            .get(CustomerDto.class);
}
```

`Client` is heavyweight and thread-safe: create it once (producer, section 5) rather than per call. For declarative clients, prefer MicroProfile Rest Client (section 12) or the Quarkus REST Client (section 17).

### OpenAPI

Jakarta EE has no OpenAPI specification of its own; use **MicroProfile OpenAPI** (section 12), available on all major servers and in Quarkus (`quarkus-smallrye-openapi`). The document is generated from the Jakarta REST annotations and served at `/openapi`.

---

## 7. JSON-B and JSON-P

| API | What it does | Analogy |
|---|---|---|
| **JSON-B** (`jakarta.json.bind`) | Binds Java objects to and from JSON | Jackson `ObjectMapper` data binding |
| **JSON-P** (`jakarta.json`) | Builds, parses, streams and patches JSON trees | Jackson `JsonNode` / streaming API |

Implementations: Eclipse Yasson (JSON-B) and Eclipse Parsson (JSON-P). Jakarta REST on application servers uses JSON-B for `application/json` by default. Quarkus REST recommends Jackson (`quarkus-rest-jackson`) but offers JSON-B (`quarkus-rest-jsonb`). Jackson is covered in [Testing, logging, libraries](04-testing-logging-libraries.md).

### JSON-B

```java
Jsonb jsonb = JsonbBuilder.create(new JsonbConfig()
        .withPropertyNamingStrategy(PropertyNamingStrategy.LOWER_CASE_WITH_UNDERSCORES)
        .withNullValues(false)
        .withFormatting(true));

String json = jsonb.toJson(orderResponse);
OrderResponse back = jsonb.fromJson(json, OrderResponse.class);

// Generic collections need the runtime type
Type listType = new ArrayList<OrderResponse>() {}.getClass().getGenericSuperclass();
List<OrderResponse> list = jsonb.fromJson(jsonArray, listType);
```

`Jsonb` instances are thread-safe and expensive to create; keep one. Records are supported since JSON-B 3.0. Common annotations:

| Annotation | Purpose |
|---|---|
| `@JsonbProperty("customer_id")` | Rename a property |
| `@JsonbTransient` | Exclude a property |
| `@JsonbDateFormat("yyyy-MM-dd")` | Date format |
| `@JsonbNumberFormat("#0.00")` | Number format |
| `@JsonbPropertyOrder({...})` | Property order |
| `@JsonbCreator` | Constructor/factory for deserialization (implicit for records) |
| `@JsonbTypeAdapter`, `@JsonbTypeSerializer`, `@JsonbTypeDeserializer` | Custom conversion |
| `@JsonbTypeInfo` + `@JsonbSubtype` (3.0) | Polymorphic types |

Customize JSON-B for Jakarta REST with a `ContextResolver<Jsonb>` provider:

```java
@Provider
public class JsonbConfigProvider implements ContextResolver<Jsonb> {

    private final Jsonb jsonb = JsonbBuilder.create(new JsonbConfig().withNullValues(false));

    @Override
    public Jsonb getContext(Class<?> type) {
        return jsonb;
    }
}
```

### JSON-P

Useful for dynamic JSON, partial updates and streaming large documents:

```java
JsonObject event = Json.createObjectBuilder()
        .add("type", "OrderPlaced")
        .add("orderId", orderId.toString())
        .add("total", order.getTotal())
        .add("items", Json.createArrayBuilder()
                .add(Json.createObjectBuilder().add("sku", "ABC-1").add("quantity", 2)))
        .build();

// JSON Patch (RFC 6902)
JsonPatch patch = Json.createPatchBuilder()
        .replace("/status", "SHIPPED")
        .build();
JsonObject patched = patch.apply(event);

// Streaming parser for very large inputs: constant memory
try (JsonParser parser = Json.createParser(inputStream)) {
    while (parser.hasNext()) {
        if (parser.next() == JsonParser.Event.KEY_NAME && parser.getString().equals("orderId")) {
            parser.next();
            handle(parser.getString());
        }
    }
}
```

A PATCH endpoint accepting `application/json-patch+json`:

```java
@PATCH
@Path("/{id}")
@Consumes(MediaType.APPLICATION_JSON_PATCH_JSON)
public OrderResponse patch(@PathParam("id") UUID id, JsonArray operations) {
    return orderService.applyPatch(id, Json.createPatch(operations));
}
```

---

## 8. Jakarta Bean Validation

Bean Validation (Hibernate Validator is the most common implementation, used by Spring too) declares constraints on fields, parameters, return values and container elements. The constraint annotations are the same ones described for Spring in [Spring web and security](06-spring-web-and-security.md); only the integration points differ.

### Where validation runs automatically

| Place | Trigger |
|---|---|
| Jakarta REST resource parameters | `@Valid` on the parameter, or constraints directly on `@QueryParam`/`@PathParam` |
| CDI beans | Method constraints (`@Valid`, `@NotNull` on parameters or return values) are validated by an interceptor when called through the container |
| JPA entities | On persist/update (pre-persist/pre-update), unless `validation-mode` is `NONE` |
| Faces | On form submission |

### Constraints on records

```java
public record CreateOrderRequest(
        @NotNull UUID customerId,
        @NotEmpty @Size(max = 50) List<@Valid OrderItemRequest> items,
        @Email String notificationEmail) {}

public record OrderItemRequest(
        @NotBlank @Pattern(regexp = "[A-Z0-9-]+") String sku,
        @Positive @Max(1000) int quantity) {}
```

Bean Validation 3.1 (EE 11) formally covers records: constraints on record components propagate to the fields, accessors and canonical constructor parameters.

### Method validation in a service

```java
@ApplicationScoped
public class OrderService {

    // Validated by the CDI validation interceptor when called through the container
    public @NotNull OrderResponse get(@NotNull UUID id) { ... }

    public OrderResponse place(@Valid CreateOrderRequest request) { ... }
}
```

A violation throws `ConstraintViolationException`. On a REST resource parameter it yields 400; a violation on a return value is a server bug and yields 500.

### Custom constraint

```java
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = WithinOrderLimitValidator.class)
public @interface WithinOrderLimit {
    String message() default "order exceeds the allowed number of items";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// Validators are CDI-injectable on EE servers and in Quarkus
public class WithinOrderLimitValidator implements ConstraintValidator<WithinOrderLimit, CreateOrderRequest> {

    @Inject OrderLimits limits;

    @Override
    public boolean isValid(CreateOrderRequest request, ConstraintValidatorContext ctx) {
        return request == null || request.items().size() <= limits.maxItems();
    }
}
```

### Programmatic validation and groups

```java
@Inject Validator validator;

Set<ConstraintViolation<CreateOrderRequest>> violations = validator.validate(request);

// Groups: different rules in different situations
public interface OnShip {}

public class Shipment {
    @NotNull(groups = OnShip.class)
    private String trackingNumber;
}

validator.validate(shipment, OnShip.class);
```

---

## 9. Jakarta Persistence and Transactions

Jakarta Persistence (JPA) is the same API you use under Spring Data JPA; Hibernate ORM is the most common implementation (EclipseLink is the other major one, used by GlassFish and Payara). Entity mapping, relationships, fetching, the N+1 problem and lazy loading are covered in depth in [Spring data and messaging](07-spring-data-and-messaging.md). This section focuses on what differs in Jakarta EE: the persistence unit, obtaining an `EntityManager`, and transactions.

### Entity

```java
package com.example.orders.order;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.ArrayList;
import java.util.List;
import java.util.UUID;
import jakarta.persistence.*;

@Entity
@Table(name = "orders")   // "order" is a reserved word in SQL
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(name = "customer_id", nullable = false)
    private UUID customerId;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private OrderStatus status = OrderStatus.NEW;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();

    @Column(nullable = false, precision = 12, scale = 2)
    private BigDecimal total = BigDecimal.ZERO;

    @Column(name = "created_at", nullable = false)
    private Instant createdAt;

    @Version
    private long version;

    protected Order() { }   // required by JPA

    public Order(UUID customerId, Instant createdAt) {
        this.customerId = customerId;
        this.createdAt = createdAt;
    }

    public void addItem(String sku, int quantity, BigDecimal unitPrice) {
        items.add(new OrderItem(this, sku, quantity, unitPrice));
        total = total.add(unitPrice.multiply(BigDecimal.valueOf(quantity)));
    }

    public void markPaid() {
        if (status != OrderStatus.NEW) {
            throw new IllegalStateException("Cannot pay order in status " + status);
        }
        status = OrderStatus.PAID;
    }

    // getters omitted
}
```

### `persistence.xml`

On an application server, the server manages the `DataSource` (configured in the server, looked up via JNDI) and the persistence unit references it:

```xml
<!-- src/main/resources/META-INF/persistence.xml -->
<persistence xmlns="https://jakarta.ee/xml/ns/persistence"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="https://jakarta.ee/xml/ns/persistence https://jakarta.ee/xml/ns/persistence/persistence_3_2.xsd"
             version="3.2">
    <persistence-unit name="orders" transaction-type="JTA">
        <jta-data-source>jdbc/orders</jta-data-source>
        <properties>
            <!-- Never let the ORM manage the schema in production: use Flyway or Liquibase -->
            <property name="jakarta.persistence.schema-generation.database.action" value="none"/>
        </properties>
    </persistence-unit>
</persistence>
```

You can also define a datasource inside the application with `@DataSourceDefinition` (handy for demos and tests; real deployments usually configure it in the server so credentials stay out of the WAR).

### Getting an `EntityManager`

```java
@ApplicationScoped
public class JpaOrderRepository {

    // Container-managed, transaction-scoped EntityManager: a proxy bound to the current JTA transaction
    @PersistenceContext(unitName = "orders")
    EntityManager em;

    public Optional<Order> findById(UUID id) {
        return Optional.ofNullable(em.find(Order.class, id));
    }

    public List<Order> findByStatus(OrderStatus status, int page, int size) {
        return em.createQuery("""
                        select o from Order o
                        where o.status = :status
                        order by o.createdAt desc
                        """, Order.class)
                .setParameter("status", status)
                .setFirstResult(page * size)
                .setMaxResults(size)
                .getResultList();
    }

    public Order save(Order order) {
        em.persist(order);
        return order;
    }
}
```

A container-managed `EntityManager` needs an active transaction for writes; outside one, `persist` throws `TransactionRequiredException`.

### Transactions: `@Transactional` (JTA)

`jakarta.transaction.Transactional` is a CDI interceptor binding. It works on any CDI bean.

```java
@ApplicationScoped
public class OrderService {

    @Inject JpaOrderRepository orders;
    @Inject Event<OrderPlaced> orderPlaced;

    @Transactional   // TxType.REQUIRED by default
    public OrderResponse place(CreateOrderRequest request) {
        Order order = new Order(request.customerId(), Instant.now());
        request.items().forEach(i -> order.addItem(i.sku(), i.quantity(), priceOf(i.sku())));
        orders.save(order);
        orderPlaced.fire(OrderPlaced.from(order));
        return OrderResponse.from(order);
    }

    // Roll back on a checked exception too
    @Transactional(rollbackOn = PaymentDeclinedException.class)
    public void pay(UUID orderId) throws PaymentDeclinedException { ... }
}

@ApplicationScoped
class AuditLog {
    // Must survive even if the caller's transaction rolls back. Separate bean: self-invocation
    // would bypass the interceptor.
    @Transactional(Transactional.TxType.REQUIRES_NEW)
    public void record(String message) { ... }
}
```

| `TxType` | Behaviour | Spring `Propagation` |
|---|---|---|
| `REQUIRED` (default) | Join existing or start new | `REQUIRED` |
| `REQUIRES_NEW` | Suspend existing, start new | `REQUIRES_NEW` |
| `MANDATORY` | Must have one, else `TransactionalException` | `MANDATORY` |
| `SUPPORTS` | Join if present, else none | `SUPPORTS` |
| `NOT_SUPPORTED` | Suspend existing, run without | `NOT_SUPPORTED` |
| `NEVER` | Fail if one exists | `NEVER` |

Rollback rules match Spring: unchecked exceptions roll back, checked exceptions commit unless listed in `rollbackOn`; `dontRollbackOn` does the reverse. There is no `NESTED`, no `readOnly` and no `timeout` attribute (timeouts are configured on the transaction manager or via `UserTransaction.setTransactionTimeout`; Quarkus adds `@TransactionConfiguration(timeout = ...)`). Self-invocation pitfalls are the same as in Spring (see [Spring data and messaging](07-spring-data-and-messaging.md)).

JTA can coordinate several resources (two databases, a database and a JMS broker) in one **XA** transaction on full application servers. It works, but it is slow and operationally fragile; most modern designs avoid XA and use the outbox pattern instead.

### EJB transactions (still common)

Before CDI `@Transactional` (Java EE 7), transactions came from EJBs. `@Stateless` beans are transactional by default:

```java
@Stateless
public class LegacyOrderService {

    @PersistenceContext EntityManager em;

    @TransactionAttribute(TransactionAttributeType.REQUIRES_NEW)
    public void audit(String msg) { ... }
}
```

For new code prefer `@ApplicationScoped` + `@Transactional`. EJBs remain in use for a few things CDI alone does not cover on full servers: persistent/clustered `@Schedule` timers and message-driven beans (MDBs) for JMS.

### Persistence 3.2 highlights (Jakarta EE 11)

- Records allowed as **embeddables** (`@Embeddable public record Money(BigDecimal amount, String currency) {}`) and as query result types.
- `java.time.Instant` and `Year` supported as basic types; legacy `java.util.Date`/`Calendar` temporal mappings deprecated.
- `EntityManagerFactory.runInTransaction(em -> ...)` and `callInTransaction(em -> ...)` for application-managed (Java SE) usage.
- Programmatic configuration with `PersistenceConfiguration` instead of `persistence.xml`.
- JPQL additions: `union`/`intersect`/`except`, `||` string concatenation, `left`/`right`/`replace`, `cast`, `id(entity)` and `version(entity)`.

Hibernate ORM 7 implements Persistence 3.2 and adds its own features, including Hibernate Data Repositories (an implementation of Jakarta Data, next section).

---

## 10. Jakarta Data

**Jakarta Data 1.0** (new in Jakarta EE 11) standardizes the repository pattern that Spring Data made popular: you declare an interface and the provider implements it. Unlike Spring Data, it is designed for **build-time** implementation: Hibernate's implementation generates the repository classes with an annotation processor, so query errors become compile errors.

### Repository interface

```java
package com.example.orders.order;

import java.util.List;
import java.util.Optional;
import java.util.UUID;
import jakarta.data.page.Page;
import jakarta.data.page.PageRequest;
import jakarta.data.repository.By;
import jakarta.data.repository.CrudRepository;
import jakarta.data.repository.Find;
import jakarta.data.repository.OrderBy;
import jakarta.data.repository.Query;
import jakarta.data.repository.Repository;

@Repository
public interface Orders extends CrudRepository<Order, UUID> {
    // Inherited: insert, insertAll, update, updateAll, save, saveAll, delete, deleteById,
    // findById, findAll(PageRequest, ...), ...

    // Parameter-based query: parameters are matched to entity attributes
    @Find
    @OrderBy(value = "createdAt", descending = true)
    Page<Order> byStatus(@By("status") OrderStatus status, PageRequest pageRequest);

    @Find
    Optional<Order> byIdAndCustomer(@By("id") UUID id, @By("customerId") UUID customerId);

    // JDQL (Jakarta Data Query Language), a subset of JPQL; "from Order" is implied by the return type
    @Query("where customerId = :customerId and status in :statuses order by createdAt desc")
    List<Order> forCustomer(UUID customerId, List<OrderStatus> statuses);

    @Query("select count(this) where status = :status")
    long countByStatus(OrderStatus status);
}
```

Usage:

```java
@ApplicationScoped
public class OrderQueries {

    @Inject Orders orders;

    public List<OrderResponse> page(OrderStatus status, int page, int size) {
        // Page numbers are 1-based in Jakarta Data
        Page<Order> result = orders.byStatus(status, PageRequest.ofPage(page + 1).size(size));
        return result.content().stream().map(OrderResponse::from).toList();
    }
}
```

Notes:

- Parameter names in `@Query` (`:customerId`) are taken from the method parameter names: compile with `-parameters` (Maven: `<maven.compiler.parameters>true</maven.compiler.parameters>`) or annotate parameters with `@Param`.
- **Lifecycle methods** (`@Insert`, `@Update`, `@Delete`, `@Save`) can be declared on any repository, not only via `CrudRepository`, so you can expose exactly the operations you want.
- Static metamodel: the processor generates `_Order` (attribute name constants) for type-safe sorting: `Sort.desc(_Order.CREATEDAT)`.
- Hibernate's implementation is based on `StatelessSession`: there is **no persistence context**, no automatic dirty checking and no lazy loading. You must call `update(order)` after changing an entity. This is a real difference from Spring Data JPA.
- Jakarta Data also supports NoSQL providers (Jakarta NoSQL / Eclipse JNoSQL), with the same repository annotations.

Setup with Hibernate (on a server that includes Jakarta Data, the API is provided; the processor is needed at compile time):

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <parameters>true</parameters>
        <annotationProcessorPaths>
            <path>
                <groupId>org.hibernate.orm</groupId>
                <artifactId>hibernate-processor</artifactId>
                <version>${hibernate.version}</version>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

| Spring Data JPA | Jakarta Data |
|---|---|
| `JpaRepository<T, ID>` | `CrudRepository<T, K>` / `BasicRepository<T, K>` |
| Derived query `findByStatusOrderByCreatedAtDesc` | `@Find` + `@By` + `@OrderBy` (method-name queries also exist, but annotations are clearer) |
| `@Query` with JPQL | `@Query` with JDQL (JPQL subset; Hibernate accepts full HQL) |
| `Pageable` (0-based), `Page<T>` | `PageRequest` (1-based), `Page<T>`, also cursor-based `CursoredPage<T>` |
| Runtime proxy generation | Compile-time generation (Hibernate) |
| Persistence context, dirty checking | Stateless by default (Hibernate): explicit `update` |

---

## 11. Other specifications at a glance

| Spec | Use it for | Key API |
|---|---|---|
| **Security 4.0** | Authentication mechanisms and identity stores in a portable way | `@BasicAuthenticationMechanismDefinition`, `@FormAuthenticationMechanismDefinition`, `@OpenIdAuthenticationMechanismDefinition`, `IdentityStore`, `SecurityContext`, `@RolesAllowed` (from `jakarta.annotation.security`) |
| **Concurrency 3.1** | Container-managed threads, async methods, scheduling, virtual threads | `ManagedExecutorService`, `@Asynchronous` (`jakarta.enterprise.concurrent`), `@ManagedExecutorDefinition(virtual = true)`, `ContextService` |
| **Servlet 6.1** | Low-level HTTP, filters, listeners | `HttpServlet`, `@WebServlet`, `@WebFilter` |
| **Messaging 3.1** (JMS) | Queues and topics on traditional brokers (ActiveMQ Artemis, IBM MQ) | `JMSContext`, `@JMSConnectionFactory`, message-driven beans |
| **Batch 2.1** | Chunk-oriented batch jobs with restart | Job XML, `ItemReader`/`ItemProcessor`/`ItemWriter` |
| **WebSocket 2.2** | Bidirectional connections | `@ServerEndpoint`, `@OnMessage` |
| **Faces 4.1** | Server-side component UI framework | Facelets, `@Named` backing beans |
| **Mail 2.1** | Sending email | `jakarta.mail.Session`, `Transport` |

### Security example

```java
@ApplicationScoped
@BasicAuthenticationMechanismDefinition(realmName = "orders")
@DatabaseIdentityStoreDefinition(
        dataSourceLookup = "jdbc/orders",
        callerQuery = "select password_hash from app_user where username = ?",
        groupsQuery = "select role from app_user_role where username = ?")
public class SecurityConfig { }

@Path("/orders")
@RequestScoped
public class OrderResource {

    @Inject jakarta.security.enterprise.SecurityContext security;

    @DELETE
    @Path("/{id}")
    @RolesAllowed("admin")
    public Response delete(@PathParam("id") UUID id) {
        String who = security.getCallerPrincipal().getName();
        ...
    }
}
```

For JWT bearer tokens in microservices, most runtimes use **MicroProfile JWT** (section 12) rather than Jakarta Security.

### Concurrency 3.1 with virtual threads

```java
@ManagedExecutorDefinition(name = "java:app/concurrent/virtual", virtual = true, maxAsync = 200)
@ApplicationScoped
public class ReportService {

    // Runs on the managed executor; the container propagates context (security, naming) to it
    @Asynchronous(executor = "java:app/concurrent/virtual")
    public CompletableFuture<Report> generate(UUID customerId) {
        Report report = buildReport(customerId);    // blocking I/O is fine on a virtual thread
        return Asynchronous.Result.complete(report);
    }

    // Periodic execution without EJB timers
    @Asynchronous(runAt = @Schedule(cron = "0 0 2 * * *"))
    public void nightlyCleanup() { ... }
}
```

> `virtual = true` is a hint: the server may fall back to platform threads (for example on older JDKs). Do not use unmanaged `Executors.newVirtualThreadPerTaskExecutor()` inside a server if you need security or transaction context on the new threads.

---

## 12. MicroProfile

**MicroProfile** is a sister set of specifications (also at the Eclipse Foundation) for cloud-native microservices, built on top of the Jakarta EE Core Profile. It fills the gaps that Spring Boot/Spring Cloud cover in the Spring world.

| MicroProfile spec | Purpose | Spring equivalent |
|---|---|---|
| **Config** | Typed configuration from properties, env vars, system properties, custom sources | `@Value`, `@ConfigurationProperties`, `Environment` |
| **Fault Tolerance** | `@Timeout`, `@Retry`, `@CircuitBreaker`, `@Bulkhead`, `@Fallback`, `@Asynchronous` | Resilience4j ([Microservices](09-microservices-spring-cloud.md#7-resilience-with-resilience4j)) |
| **Health** | `@Liveness`, `@Readiness`, `@Startup` checks at `/health/*` | Actuator health groups |
| **Rest Client** | Declarative type-safe HTTP clients | HTTP interfaces / OpenFeign |
| **OpenAPI** | Generated OpenAPI document + annotations | springdoc-openapi |
| **JWT RBAC** | Validating JWT bearer tokens, mapping groups to roles | Spring Security resource server |
| **Telemetry** | OpenTelemetry tracing (and metrics/logs in 2.x) | Micrometer Tracing + OTel |
| Metrics (standalone since MP 7.0) | Metrics registry (being replaced by Telemetry/Micrometer) | Micrometer |
| Reactive Messaging (standalone) | `@Incoming`/`@Outgoing` channels for Kafka, AMQP | Spring Cloud Stream |

MicroProfile 7.0 (2024) aligned with Jakarta EE 10 Core Profile and moved Metrics out of the umbrella in favour of Telemetry; 7.1 (June 2025) updated OpenAPI and Telemetry; 7.2 (November 2026) updated Telemetry (2.2), OpenAPI (4.2) and JWT Authentication (2.2.1). 7.2 still builds on the Jakarta EE 10 Core Profile; runtimes such as Open Liberty run MicroProfile 7.x on Jakarta EE 11. Runtimes adopt new MicroProfile releases with some delay (Open Liberty's newest feature is `microProfile-7.1` at the time of writing).

### Config

```java
@ApplicationScoped
public class OrderLimits {

    @Inject
    @ConfigProperty(name = "orders.max-items", defaultValue = "50")
    int maxItems;

    @Inject
    @ConfigProperty(name = "orders.max-total")
    Optional<BigDecimal> maxTotal;   // optional: no exception if missing

    public int maxItems() { return maxItems; }
}
```

Sources and default ordinals (higher wins): system properties (400), environment variables (300), `META-INF/microprofile-config.properties` (100). Env vars map from property names by replacing non-alphanumerics with `_` and uppercasing: `orders.max-items` -> `ORDERS_MAX_ITEMS`.

Group related properties with `@ConfigProperties(prefix = "orders")` on a class (MP Config 2.0+); Quarkus prefers `@ConfigMapping` interfaces (section 19).

### Fault Tolerance

```java
@ApplicationScoped
public class CustomerVerification {

    @Inject @RestClient CustomersClient customers;

    @Timeout(value = 2, unit = ChronoUnit.SECONDS)
    @Retry(maxRetries = 2, delay = 200, jitter = 100, retryOn = ProcessingException.class)
    @CircuitBreaker(requestVolumeThreshold = 20, failureRatio = 0.5, delay = 10_000, successThreshold = 3)
    @Bulkhead(25)
    @Fallback(fallbackMethod = "assumeActive")
    public boolean isActive(UUID customerId) {
        return customers.getCustomer(customerId).active();
    }

    boolean assumeActive(UUID customerId) {
        return true;   // business decision: accept provisionally, verify later
    }
}
```

Every annotation value can be overridden from configuration without recompiling, e.g. `com.example.orders.CustomerVerification/isActive/Retry/maxRetries=5`, or globally `Retry/maxRetries=3`. The concepts (retry only idempotent calls, circuit breaker states, bulkheads with virtual threads) are explained in [Microservices with Spring Cloud](09-microservices-spring-cloud.md#7-resilience-with-resilience4j).

### Health

```java
@Readiness
@ApplicationScoped
public class DatabaseHealthCheck implements HealthCheck {

    @Inject DataSource dataSource;

    @Override
    public HealthCheckResponse call() {
        try (Connection c = dataSource.getConnection()) {
            return HealthCheckResponse.up("database");
        } catch (SQLException e) {
            return HealthCheckResponse.named("database").down().withData("error", e.getMessage()).build();
        }
    }
}
```

Endpoints: `/health/live`, `/health/ready`, `/health/started`, `/health` (all). Quarkus serves them under `/q/health/...`. The same probe rules apply as in [Microservices with Spring Cloud](09-microservices-spring-cloud.md#11-running-on-kubernetes): liveness must not depend on external systems.

### Rest Client

```java
@RegisterRestClient(configKey = "customers")
@Path("/api/customers")
@Produces(MediaType.APPLICATION_JSON)
public interface CustomersClient {

    @GET
    @Path("/{id}")
    CustomerDto getCustomer(@PathParam("id") UUID id);
}
```

```properties
# microprofile-config.properties (Quarkus: application.properties with quarkus.rest-client.customers.url)
customers/mp-rest/url=http://customers-service
customers/mp-rest/connectTimeout=2000
customers/mp-rest/readTimeout=3000
```

Inject with `@Inject @RestClient CustomersClient customers;`.

### JWT

```properties
mp.jwt.verify.publickey.location=https://auth.example.com/realms/shop/protocol/openid-connect/certs
mp.jwt.verify.issuer=https://auth.example.com/realms/shop
```

```java
@Path("/orders")
@RequestScoped
public class SecuredOrderResource {

    @Inject JsonWebToken jwt;

    @GET
    @RolesAllowed("customer")   // roles come from the "groups" claim
    public List<OrderResponse> mine() {
        return orderService.forCustomer(UUID.fromString(jwt.getSubject()));
    }
}
```

The application class needs `@LoginConfig(authMethod = "MP-JWT")` on application servers; Quarkus configures this through the `quarkus-smallrye-jwt` or `quarkus-oidc` extension instead.

---

## 13. Testing Jakarta EE applications

Code that uses CDI, REST and JPA needs a container to test end to end. Options, from lightest to heaviest:

| Approach | What runs | Good for |
|---|---|---|
| Plain unit tests | Your classes with constructor-injected fakes/mocks | Domain logic, services (this is why constructor injection pays off) |
| **Weld JUnit** (`weld-junit5`, `@EnableWeld`) | A real CDI container, no server | Interceptors, events, qualifiers |
| **Arquillian** | Your code deployed into a real (managed, remote or embedded) server | Full integration, including JTA and server config |
| **Testcontainers + server image** | The real container image of your app, tested over HTTP with RestAssured | Black-box tests close to production |
| Server dev modes (`liberty:dev`, `wildfly:dev`) | Hot reload with tests on demand | The inner development loop |

### Arquillian example

```java
@ExtendWith(ArquillianExtension.class)
class OrderResourceIT {

    @Deployment(testable = false)   // run as a client, over HTTP
    static WebArchive deployment() {
        return ShrinkWrap.create(WebArchive.class, "orders-service.war")
                .addPackages(true, "com.example.orders")
                .addAsResource("META-INF/persistence.xml")
                .addAsWebInfResource(EmptyAsset.INSTANCE, "beans.xml");
    }

    @ArquillianResource
    URL baseUrl;

    @Test
    void createsOrder() {
        given().contentType("application/json")
                .body("""
                      {"customerId":"6f1d0c3e-9b2a-4c11-a3f4-b2e1d0c9b8a7",
                       "items":[{"sku":"ABC-1","quantity":2}]}
                      """)
                .when().post(baseUrl + "api/orders")
                .then().statusCode(201)
                .header("Location", containsString("/api/orders/"));
    }
}
```

Arquillian needs a container adapter per server (e.g. `arquillian-wildfly-managed`, `arquillian-liberty-managed`), configured in `arquillian.xml`. It is powerful but has more moving parts than Spring's or Quarkus' test support.

### Testcontainers black-box test

```java
@Testcontainers
class OrdersContainerIT {

    static Network network = Network.newNetwork();

    @Container
    static PostgreSQLContainer<?> db = new PostgreSQLContainer<>("postgres:17")
            .withNetwork(network).withNetworkAliases("db");

    @Container
    static GenericContainer<?> app = new GenericContainer<>("orders-service:test")   // built by the CI pipeline
            .withNetwork(network)
            .withEnv("DB_HOST", "db")
            .withExposedPorts(9080)
            .waitingFor(Wait.forHttp("/health/ready").forStatusCode(200))
            .dependsOn(db);

    @Test
    void healthIsUp() {
        given().baseUri("http://" + app.getHost() + ":" + app.getMappedPort(9080))
                .when().get("/health")
                .then().statusCode(200);
    }
}
```

Testcontainers and RestAssured basics are in [Testing, logging, libraries](04-testing-logging-libraries.md).

---

## 14. Quarkus: the build-time approach

Traditional Java frameworks (Spring, application servers) do most of their work **at startup**: scan the classpath, read annotations through reflection, parse configuration, build proxies, wire beans. That costs startup time and memory on every launch.

Quarkus moves that work to **build time**. Each extension has a build-time part ("deployment" module) that analyses your application while Maven/Gradle builds it and generates bytecode for the result: wiring, proxies, a recorded startup sequence. At runtime only the generated, already-resolved code runs.

| Consequence | Effect |
|---|---|
| Fast startup, low RSS in JVM mode | Typically a fraction of a second to start a REST + JPA service |
| **Native images** are practical | Little runtime reflection means GraalVM can compile the app to a native executable with tens of milliseconds startup |
| Many errors appear at build time | Unsatisfied injection points, invalid config mappings, unused beans |
| Some things must be known at build time | Build-time configuration properties are frozen into the artifact; dynamic classpath scanning and runtime-generated proxies are limited |
| Libraries need extensions to be first-class | Plain libraries work in JVM mode; for native mode or build-time optimizations you use the Quarkus extension for that library |

### What Quarkus implements

- **Standards**: CDI Lite (+ many Full features), Jakarta REST (Quarkus REST), Jakarta Persistence (Hibernate ORM), Transactions (Narayana), Bean Validation (Hibernate Validator), JSON-B/JSON-P, and most MicroProfile specs via SmallRye implementations. Quarkus is **not** a certified full Jakarta EE platform; it targets the Core Profile plus selected Web Profile APIs.
- **Quarkus-specific**: Panache, Dev Services, Dev UI, continuous testing, extension ecosystem (Kafka via SmallRye Reactive Messaging, gRPC, GraphQL, OIDC, Kubernetes manifest generation, scheduler, cache, LangChain4j and more).
- **Reactive core**: built on Vert.x and Netty. You can write blocking code (runs on worker threads or virtual threads) or reactive code with Mutiny (`Uni`, `Multi`).

### Versions

Quarkus releases a minor version roughly monthly and designates one about every six months as **LTS** (supported for about a year). At the time of writing the current LTS is **3.40** (3.40.2, supported until September 2027; 3.33 LTS is supported until March 2027). **Quarkus 4.0** was released on 25 November 2026: it requires Java 21, moves to Hibernate ORM 8, Jackson 3 and CDI 5.0, and is not an LTS release. This guide uses the 3.40 LTS; most code shown works unchanged on 4.0 (see the Quarkus 4.0 migration guide). Use the latest LTS for production unless you need a newer feature. Quarkus 3.x requires Java 17+; Java 21 or 25 is recommended for virtual threads and current GraalVM/Mandrel releases. The Quarkus platform BOM manages all extension versions.

---

## 15. Quarkus: project setup, dev mode and extensions

### Creating a project

```bash
# With the Quarkus CLI (install via SDKMAN, Homebrew, Chocolatey, or JBang)
quarkus create app com.example:orders-service \
    --extension='rest-jackson,hibernate-orm-panache,jdbc-postgresql,hibernate-validator,smallrye-health,smallrye-openapi' \
    --java=25

# Without the CLI, using the Maven plugin
mvn io.quarkus.platform:quarkus-maven-plugin:create \
    -DprojectGroupId=com.example -DprojectArtifactId=orders-service \
    -Dextensions='rest-jackson,hibernate-orm-panache,jdbc-postgresql'

# Gradle (Kotlin DSL) project
quarkus create app com.example:orders-service --gradle-kotlin-dsl
```

Or generate one at code.quarkus.io.

### The POM

```xml
<properties>
    <maven.compiler.release>25</maven.compiler.release>
    <quarkus.platform.group-id>io.quarkus.platform</quarkus.platform.group-id>
    <quarkus.platform.artifact-id>quarkus-bom</quarkus.platform.artifact-id>
    <quarkus.platform.version>3.40.2</quarkus.platform.version>   <!-- current LTS (December 2026) -->
</properties>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>${quarkus.platform.group-id}</groupId>
            <artifactId>${quarkus.platform.artifact-id}</artifactId>
            <version>${quarkus.platform.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>io.quarkus</groupId>
        <artifactId>quarkus-rest-jackson</artifactId>
    </dependency>
    <dependency>
        <groupId>io.quarkus</groupId>
        <artifactId>quarkus-hibernate-orm-panache</artifactId>
    </dependency>
    <dependency>
        <groupId>io.quarkus</groupId>
        <artifactId>quarkus-jdbc-postgresql</artifactId>
    </dependency>
    <dependency>
        <groupId>io.quarkus</groupId>
        <artifactId>quarkus-hibernate-validator</artifactId>
    </dependency>
    <dependency>
        <groupId>io.quarkus</groupId>
        <artifactId>quarkus-junit</artifactId>   <!-- quarkus-junit5 before 3.31 -->
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>io.rest-assured</groupId>
        <artifactId>rest-assured</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>${quarkus.platform.group-id}</groupId>
            <artifactId>quarkus-maven-plugin</artifactId>
            <version>${quarkus.platform.version}</version>
            <extensions>true</extensions>
            <executions>
                <execution>
                    <goals>
                        <goal>build</goal>
                        <goal>generate-code</goal>
                        <goal>generate-code-tests</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

Note there is no `main` class and no `@SpringBootApplication` equivalent: Quarkus generates the entry point. You can add one with `@QuarkusMain` if you need custom startup logic.

### Dev mode

```bash
quarkus dev          # or: ./mvnw quarkus:dev   |   ./gradlew quarkusDev
```

What you get:

| Feature | How it works |
|---|---|
| **Live reload** | Edit Java, resources or config; the next HTTP request triggers a fast in-process restart. No IDE plugin needed |
| **Dev UI** | `http://localhost:8080/q/dev-ui`: extensions, config editor, CDI beans, REST endpoints, Dev Services, Hibernate entities, continuous testing |
| **Continuous testing** | Press `r` in the terminal; affected tests rerun on every change |
| **Dev Services** | Databases, Kafka, Keycloak, Redis... started automatically in containers (section 20) |
| Debugging | Debug port 5005 is open by default in dev mode |
| Remote dev mode | Live reload against an app running in a container or cluster (for special cases) |

Terminal shortcuts in dev mode: `r` (rerun tests), `o` (toggle test output), `w` (open browser), `d` (Dev UI), `s` (force restart), `h` (help), `q` (quit).

### Extensions

An extension is a runtime jar plus a deployment (build-time) jar. Always add Quarkus extensions instead of raw libraries when one exists, especially if you plan native builds.

```bash
quarkus ext list --concise --installable
quarkus ext add smallrye-fault-tolerance opentelemetry micrometer-registry-prometheus
quarkus ext remove smallrye-openapi
# Maven plugin equivalent:
./mvnw quarkus:add-extension -Dextensions="smallrye-fault-tolerance"
```

Commonly used extensions for a microservice like orders-service:

| Need | Extension |
|---|---|
| REST endpoints with Jackson | `quarkus-rest-jackson` |
| REST client | `quarkus-rest-client-jackson` |
| JPA with Panache | `quarkus-hibernate-orm-panache` + JDBC driver (`quarkus-jdbc-postgresql`) |
| Reactive Hibernate | `quarkus-hibernate-reactive-panache` + `quarkus-reactive-pg-client` |
| Migrations | `quarkus-flyway` or `quarkus-liquibase` |
| Validation | `quarkus-hibernate-validator` |
| Health probes | `quarkus-smallrye-health` |
| OpenAPI + Swagger UI | `quarkus-smallrye-openapi` |
| Fault tolerance | `quarkus-smallrye-fault-tolerance` |
| Metrics | `quarkus-micrometer-registry-prometheus` |
| Tracing | `quarkus-opentelemetry` |
| Kafka | `quarkus-messaging-kafka` (SmallRye Reactive Messaging) |
| OIDC / JWT | `quarkus-oidc`, `quarkus-smallrye-jwt` |
| Scheduled jobs | `quarkus-scheduler` |
| Container image | `quarkus-container-image-jib` / `-docker` / `-podman` |
| Kubernetes manifests | `quarkus-kubernetes` |
| Spring API compatibility | `quarkus-spring-di`, `quarkus-spring-web`, `quarkus-spring-data-jpa` (a subset of Spring annotations, useful for migration) |

> Extension names were cleaned up during Quarkus 3.x: in 3.9, `quarkus-resteasy-reactive-*` became `quarkus-rest-*` and `quarkus-smallrye-reactive-messaging-kafka` became `quarkus-messaging-kafka`; in 3.31 (JUnit 6), `quarkus-junit5*` became `quarkus-junit*`. Old names were kept as relocations for a while (the REST relocations were dropped in 3.16); use the new ones.

---

## 16. Quarkus: CDI with ArC

Quarkus' CDI implementation, **ArC**, resolves the bean graph at build time. You use the standard `jakarta.inject` / `jakarta.enterprise` annotations; the differences are mostly simplifications.

### What ArC adds or relaxes

| Behaviour | Standard CDI | ArC |
|---|---|---|
| `@Inject` on the single constructor | Required | Optional (like Spring) |
| No-arg constructor for normal-scoped beans | Required | Generated automatically |
| Private field injection | Allowed (reflection) | Allowed, but package-private is recommended (avoids reflection, better for native) |
| `@Produces` on a method of a bean that also has a scope | Needed | Producer methods can omit `@Produces` if they have a scope annotation |
| Unused beans | Kept | **Removed at build time** unless injected, observed, named, or annotated `@Unremovable` |
| `@Singleton` vs `@ApplicationScoped` | Both available | Both available; `@Singleton` has no proxy (slightly faster), `@ApplicationScoped` is lazily created and mockable |
| Discovery | `beans.xml` / bean archives | Your module always; dependencies need a Jandex index or `quarkus.index-dependency.*` |

Not supported: portable extensions (write a Quarkus extension or a `BuildCompatibleExtension`), `@ConversationScoped`, specialization, and `beans.xml` `all` discovery.

### Typical service

```java
package com.example.orders.order;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.transaction.Transactional;

@ApplicationScoped
public class OrderService {

    private final OrderRepository orders;
    private final PriceCatalog prices;

    // No @Inject needed for a single constructor in Quarkus
    OrderService(OrderRepository orders, PriceCatalog prices) {
        this.orders = orders;
        this.prices = prices;
    }

    @Transactional
    public OrderResponse place(CreateOrderRequest request) {
        Order order = new Order();
        order.customerId = request.customerId();
        request.items().forEach(i -> order.addItem(i.sku(), i.quantity(), prices.priceOf(i.sku())));
        orders.persist(order);
        return OrderResponse.from(order);
    }
}
```

### Startup, shutdown and conditional beans

```java
@ApplicationScoped
class Lifecycle {

    void onStart(@Observes StartupEvent event) { /* runs when the app starts */ }

    void onStop(@Observes ShutdownEvent event) { /* graceful cleanup */ }
}

@Startup              // io.quarkus.runtime.Startup: instantiate eagerly at startup
@ApplicationScoped
class CacheWarmer { ... }

// Bean exists only in a given build profile (decided at build time)
@IfBuildProfile("dev")
@ApplicationScoped
class SeedData { ... }

// Bean selected at runtime based on a config property
@LookupIfProperty(name = "payments.provider", stringValue = "fake")
@ApplicationScoped
class FakePaymentGateway implements PaymentGateway { ... }
```

Other conditional annotations: `@IfBuildProperty`, `@UnlessBuildProfile`, `@UnlessBuildProperty`, `@DefaultBean` (a bean that steps aside when the user defines another bean of the same type, the equivalent of Spring's `@ConditionalOnMissingBean`).

---

## 17. Quarkus: REST and REST Client

**Quarkus REST** (formerly RESTEasy Reactive) implements Jakarta REST on top of Vert.x. Resources look exactly like section 6, with a few extras.

### Resource

```java
package com.example.orders.order;

import java.net.URI;
import java.util.List;
import java.util.UUID;
import jakarta.validation.Valid;
import jakarta.ws.rs.*;
import jakarta.ws.rs.core.Response;
import org.jboss.resteasy.reactive.RestPath;
import org.jboss.resteasy.reactive.RestQuery;

@Path("/api/orders")   // no @ApplicationPath needed; set quarkus.rest.path if you want a global prefix
public class OrderResource {

    private final OrderService orderService;

    OrderResource(OrderService orderService) {
        this.orderService = orderService;
    }

    @GET
    public List<OrderResponse> list(@RestQuery OrderStatus status,
                                    @RestQuery @DefaultValue("0") int page) {
        return orderService.find(status, page, 20);
    }

    @GET
    @Path("/{id}")
    public OrderResponse get(@RestPath UUID id) {      // @RestPath: name inferred from the parameter
        return orderService.get(id);
    }

    @POST
    public Response create(@Valid CreateOrderRequest request) {
        OrderResponse created = orderService.place(request);
        return Response.created(URI.create("/api/orders/" + created.id())).entity(created).build();
    }
}
```

Quarkus-specific conveniences:

- `@Produces`/`@Consumes` default to JSON when a JSON extension is present.
- Resources are `@Singleton` by default (not request scoped); keep them stateless.
- `@RestPath`, `@RestQuery`, `@RestHeader`, `@RestForm` infer names from parameters.
- `RestResponse<T>` is a typed alternative to `Response`.

### Exception mapping

```java
class OrderExceptionMappers {

    // Simpler than ExceptionMapper: a method in any bean, matched by exception type
    @ServerExceptionMapper
    RestResponse<Problem> notFound(OrderNotFoundException e) {
        return RestResponse.status(Response.Status.NOT_FOUND,
                new Problem("about:blank", "Order not found", 404, e.getMessage()));
    }
}
```

### Threading model

This is the most important thing to understand in Quarkus REST:

| Method signature | Runs on | Rule |
|---|---|---|
| Returns a plain type (`OrderResponse`, `List<...>`, `Response`) | A **worker thread** (blocking allowed) | Default; JDBC/Hibernate ORM is fine |
| Returns `Uni<T>` / `Multi<T>` / `CompletionStage<T>` | The **event loop** (I/O thread) | **Never block**; use reactive clients (Hibernate Reactive, reactive SQL clients) |
| Annotated `@Blocking` / `@NonBlocking` | Forces the choice | Override the default |
| Annotated `@RunOnVirtualThread` | A **virtual thread** | Blocking allowed, cheap concurrency; watch for pinning and add concurrency limits for downstream systems |

Blocking the event loop produces "Thread blocked" warnings and stalls every request on that loop.

```java
@GET
@Path("/{id}/summary")
@RunOnVirtualThread           // blocking JDBC + REST client calls, scaled with virtual threads
public OrderSummary summary(@RestPath UUID id) {
    Order order = orderService.load(id);
    CustomerDto customer = customers.getCustomer(order.customerId);
    return OrderSummary.of(order, customer);
}
```

### REST Client

```java
@RegisterRestClient(configKey = "customers")
@Path("/api/customers")
public interface CustomersClient {

    @GET
    @Path("/{id}")
    CustomerDto getCustomer(@RestPath UUID id);
}
```

```properties
quarkus.rest-client.customers.url=http://customers-service
quarkus.rest-client.customers.connect-timeout=2000
quarkus.rest-client.customers.read-timeout=3000
```

```java
@ApplicationScoped
class CustomerVerification {

    @RestClient CustomersClient customers;   // @Inject is optional for @RestClient fields in Quarkus

    @Retry(maxRetries = 2)
    @CircuitBreaker(requestVolumeThreshold = 20)
    @Fallback(fallbackMethod = "assumeActive")
    @Timeout(2000)
    boolean isActive(UUID id) {
        return customers.getCustomer(id).active();
    }

    boolean assumeActive(UUID id) { return true; }
}
```

Fault tolerance annotations come from MicroProfile Fault Tolerance (`quarkus-smallrye-fault-tolerance`, section 12).

---

## 18. Quarkus: Hibernate ORM with Panache

**Panache** is a thin layer over Hibernate ORM that removes boilerplate for the common 80% of persistence code. It offers two styles; both use the same Hibernate session and JPA mappings underneath.

| Style | How | Choose when |
|---|---|---|
| **Active record** | Entity extends `PanacheEntity` / `PanacheEntityBase` and has static query methods | Small services, quick development, you like Rails-style models |
| **Repository** | `@ApplicationScoped` class implements `PanacheRepository<T>` / `PanacheRepositoryBase<T, ID>` | You prefer entities as plain classes, easier mocking, closer to Spring Data |

### Active record

```java
package com.example.orders.order;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.ArrayList;
import java.util.List;
import java.util.UUID;
import io.quarkus.hibernate.orm.panache.PanacheEntityBase;
import io.quarkus.panache.common.Sort;
import jakarta.persistence.*;

@Entity
@Table(name = "orders")
public class Order extends PanacheEntityBase {   // PanacheEntity would give a Long id

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    public UUID id;

    // Public fields: Panache generates getters/setters at build time and rewrites field access to use them
    @Column(name = "customer_id", nullable = false)
    public UUID customerId;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    public OrderStatus status = OrderStatus.NEW;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    public List<OrderItem> items = new ArrayList<>();

    @Column(nullable = false, precision = 12, scale = 2)
    public BigDecimal total = BigDecimal.ZERO;

    @Column(name = "created_at", nullable = false)
    public Instant createdAt = Instant.now();

    // Queries live with the entity
    public static List<Order> findByStatus(OrderStatus status) {
        return list("status", Sort.descending("createdAt"), status);
    }

    public static List<Order> findOpenForCustomer(UUID customerId) {
        return list("customerId = ?1 and status in ?2", customerId, List.of(OrderStatus.NEW, OrderStatus.PAID));
    }

    public static long countByStatus(OrderStatus status) {
        return count("status", status);
    }

    public void addItem(String sku, int quantity, BigDecimal unitPrice) {
        items.add(new OrderItem(this, sku, quantity, unitPrice));
        total = total.add(unitPrice.multiply(BigDecimal.valueOf(quantity)));
    }
}
```

```java
@Transactional
public OrderResponse place(CreateOrderRequest request) {
    Order order = new Order();
    order.customerId = request.customerId();
    request.items().forEach(i -> order.addItem(i.sku(), i.quantity(), prices.priceOf(i.sku())));
    order.persist();
    return OrderResponse.from(order);
}

@Transactional
public void markPaid(UUID id) {
    Order order = Order.<Order>findByIdOptional(id).orElseThrow(() -> new OrderNotFoundException(id));
    order.status = OrderStatus.PAID;   // managed entity: flushed at commit, no save() call
}
```

### Repository style

```java
@ApplicationScoped
public class OrderRepository implements PanacheRepositoryBase<Order, UUID> {

    public List<Order> findByStatus(OrderStatus status) {
        return list("status", Sort.descending("createdAt"), status);
    }

    public Optional<Order> findForCustomer(UUID id, UUID customerId) {
        return find("id = ?1 and customerId = ?2", id, customerId).firstResultOptional();
    }
}
```

With the repository style, the entity can be a plain JPA entity (no Panache superclass) and the repository can be mocked with `@InjectMock` in tests.

### Query shorthand

Panache accepts simplified HQL:

| You write | Panache expands to |
|---|---|
| `find("status", s)` | `from Order where status = ?1` |
| `find("status = ?1 and customerId = ?2", s, c)` | `from Order where status = ?1 and customerId = ?2` |
| `find("status = :status", Parameters.with("status", s))` | Named parameters |
| `find("order by createdAt")` | `from Order order by createdAt` |
| `find("from Order o join fetch o.items where o.id = ?1", id)` | Full HQL is passed through as is |

Common operations:

```java
Order.findById(id);                            // or findByIdOptional(id)
Order.listAll(Sort.by("createdAt"));
Order.find("status", OrderStatus.NEW).page(Page.of(0, 20)).list();
Order.find("status", OrderStatus.NEW).project(OrderSummaryView.class).list();   // DTO projection
Order.stream("status", OrderStatus.NEW);       // must be consumed inside a transaction; close the stream
Order.update("status = ?1 where createdAt < ?2", OrderStatus.CANCELLED, cutoff);  // bulk update
Order.delete("status", OrderStatus.CANCELLED);
Order.count();
order.persist(); order.delete(); order.isPersistent();
```

### Datasource and schema configuration

```properties
quarkus.datasource.db-kind=postgresql
# In dev and test, leave the URL unset and Dev Services starts PostgreSQL for you (section 20)
%prod.quarkus.datasource.jdbc.url=jdbc:postgresql://db:5432/orders
%prod.quarkus.datasource.username=orders
%prod.quarkus.datasource.password=${DB_PASSWORD}

# Schema management: Flyway in all profiles; never let Hibernate generate the prod schema
quarkus.flyway.migrate-at-start=true
quarkus.hibernate-orm.schema-management.strategy=none
quarkus.hibernate-orm.log.sql=false
%dev.quarkus.hibernate-orm.log.sql=true
```

> Quarkus versions before 3.22 use `quarkus.hibernate-orm.database.generation`. It was deprecated in 3.22 in favour of `quarkus.hibernate-orm.schema-management.strategy`, and Quarkus 4.0 completes the move.

### Panache vs Jakarta Data vs plain JPA

| Option | Strength |
|---|---|
| Panache | Least code, idiomatic Quarkus, integrates with Dev UI and REST Data with Panache (generated CRUD endpoints) |
| Jakarta Data (Hibernate processor, supported in Quarkus) | Standard API, compile-time checked queries, portable to application servers |
| Plain `EntityManager` | Full control, portable everywhere, verbose |

All three can coexist in one Quarkus application. Quarkus 4.0 adds **Quarkus Data**, the next generation of data access that combines Panache's simplicity with Jakarta Data repositories (artifact `quarkus-data-hibernate`, formerly the experimental `quarkus-hibernate-panache-next`). Classic Panache remains available.

---

## 19. Quarkus: configuration and profiles

Quarkus uses **SmallRye Config** (a MicroProfile Config implementation) with `src/main/resources/application.properties` (or `application.yaml` with `quarkus-config-yaml`).

### Typed configuration with `@ConfigMapping`

```java
package com.example.orders.config;

import java.math.BigDecimal;
import java.time.Duration;
import java.util.Optional;
import io.smallrye.config.ConfigMapping;
import io.smallrye.config.WithDefault;
import io.smallrye.config.WithName;

@ConfigMapping(prefix = "orders")
public interface OrdersConfig {

    @WithDefault("50")
    int maxItems();                     // orders.max-items (kebab-case by default)

    Optional<BigDecimal> maxTotal();    // orders.max-total, optional

    Payment payment();                  // nested group: orders.payment.*

    interface Payment {
        @WithName("provider-url")
        String url();                   // orders.payment.provider-url

        @WithDefault("5s")
        Duration timeout();
    }
}
```

```properties
orders.max-items=50
orders.payment.provider-url=https://payments.example.com
orders.payment.timeout=3s
```

Inject the interface like any bean (`OrdersConfig config`). Missing required values fail **at startup** with a clear list of problems, which is better than `@ConfigProperty` field injection failing one by one. `@ConfigProperty(name = "...")` still works for single values.

### Profiles

| Profile | Active when |
|---|---|
| `dev` | `quarkus dev` |
| `test` | Running tests |
| `prod` | Default for packaged applications |
| custom | `-Dquarkus.profile=staging` or `QUARKUS_PROFILE=staging` |

Prefix any property with `%profile.`:

```properties
greeting.message=Hello
%dev.greeting.message=Hello from dev
%staging.quarkus.datasource.jdbc.url=jdbc:postgresql://staging-db:5432/orders
```

Profile-specific files (`application-staging.properties`) are also supported.

### Sources and precedence

Highest wins: system properties (400) > environment variables (300) > `.env` file in the working directory (295) > `config/application.properties` in the working directory (260) > `application.properties` in the classpath (250) > `META-INF/microprofile-config.properties` (100). Env var naming: `quarkus.datasource.password` -> `QUARKUS_DATASOURCE_PASSWORD`; profile-prefixed: `_DEV_QUARKUS_...`.

### Build-time vs runtime properties

Some properties are **fixed at build time** (marked with a lock icon in the Quarkus configuration reference): for example, which database kind is used, whether an extension feature is enabled, the HTTP root path. Changing them at runtime has no effect (Quarkus logs a warning). Set them when building, or rebuild the image per environment. Runtime properties (URLs, credentials, timeouts) can be changed with env vars as usual.

Kubernetes ConfigMaps and Secrets can be read directly with the `quarkus-kubernetes-config` extension, or mounted as env vars/files as in [Microservices with Spring Cloud](09-microservices-spring-cloud.md#11-running-on-kubernetes).

---

## 20. Quarkus: Dev Services and testing

### Dev Services

When an extension needs an external service and you have **not configured its URL**, Quarkus starts it in a container (Docker or Podman) for dev mode and tests, and wires the configuration automatically.

| Extension | Dev Service |
|---|---|
| JDBC / reactive SQL clients | PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, DB2 |
| `quarkus-messaging-kafka` | Kafka-compatible broker (Redpanda or Kafka) |
| `quarkus-oidc` | Keycloak with a realm |
| Redis, MongoDB, RabbitMQ, Elasticsearch, Infinispan, Apicurio Registry, ... | The corresponding container |

```properties
# Customize or disable
quarkus.datasource.devservices.image-name=postgres:17
quarkus.datasource.devservices.init-script-path=seed.sql
%test.quarkus.devservices.enabled=true
quarkus.kafka.devservices.enabled=false
```

Dev Services containers are shared between dev mode and tests where possible and stop when the application stops. In CI, they need a container runtime on the build agent (same requirement as Testcontainers, which Dev Services use internally).

### `@QuarkusTest`

```java
package com.example.orders.order;

import static io.restassured.RestAssured.given;
import static org.hamcrest.Matchers.*;

import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.common.http.TestHTTPEndpoint;
import org.junit.jupiter.api.Test;

@QuarkusTest                                    // starts the app once for all @QuarkusTest classes (same profile)
@TestHTTPEndpoint(OrderResource.class)          // RestAssured base path = the resource's @Path
class OrderResourceTest {

    @Test
    void createsAndFetchesOrder() {
        String location = given()
                .contentType("application/json")
                .body("""
                      {"customerId":"6f1d0c3e-9b2a-4c11-a3f4-b2e1d0c9b8a7",
                       "items":[{"sku":"ABC-1","quantity":2}]}
                      """)
                .when().post()
                .then().statusCode(201)
                .extract().header("Location");

        given().when().get(location)
                .then().statusCode(200)
                .body("status", is("NEW"))
                .body("items", hasSize(1));
    }

    @Test
    void rejectsEmptyOrder() {
        given().contentType("application/json")
                .body("""
                      {"customerId":"6f1d0c3e-9b2a-4c11-a3f4-b2e1d0c9b8a7","items":[]}
                      """)
                .when().post()
                .then().statusCode(400);
    }
}
```

The database comes from Dev Services; Flyway migrates it at startup.

### Mocking beans

```java
@QuarkusTest
class OrderServiceTest {

    @InjectMock                      // from quarkus-junit-mockito; replaces the bean for this test class
    @RestClient
    CustomersClient customers;

    @Inject OrderService orderService;

    @Test
    void cancelsOrderForInactiveCustomer() {
        Mockito.when(customers.getCustomer(any())).thenReturn(new CustomerDto(UUID.randomUUID(), "Ada", false));
        assertThatThrownBy(() -> orderService.place(sampleRequest()))
                .isInstanceOf(InactiveCustomerException.class);
    }
}
```

`@InjectMock` works for normal-scoped beans (`@ApplicationScoped`, `@RequestScoped`), not for `@Singleton` beans (no client proxy to swap). This is one reason to prefer `@ApplicationScoped`.

### Test profiles and resources

```java
public class FakePaymentsProfile implements QuarkusTestProfile {

    @Override
    public Map<String, String> getConfigOverrides() {
        return Map.of("payments.provider", "fake");
    }
}

@QuarkusTest
@TestProfile(FakePaymentsProfile.class)   // restarts Quarkus with this profile; group such tests to limit restarts
class PaymentFlowTest { ... }
```

To start custom infrastructure (e.g. WireMock for customers-service), implement `QuarkusTestResourceLifecycleManager` and register it with `@WithTestResource` (groups test classes by the resources they need; scope `MATCHING_RESOURCES` by default) or the older `@QuarkusTestResource` (still supported; applies globally unless `restrictToAnnotatedClass = true`).

### Test types

| Annotation | Runs | Use for |
|---|---|---|
| `@QuarkusTest` | App in the same JVM as the test; can inject beans | Most tests |
| `@QuarkusIntegrationTest` | Against the **built artifact** (jar, native executable or container image) over HTTP; no injection | Verifying the packaged app, especially native builds |
| `@QuarkusComponentTest` | Only the component under test and its dependencies, with automatic mocks; no full app start | Fast CDI component tests |
| Plain JUnit | No Quarkus | Pure logic |

Continuous testing in dev mode (`r`) runs the affected `@QuarkusTest` classes after each change.

---

## 21. Quarkus: packaging, containers and native builds

### JVM packaging

```bash
./mvnw package
java -jar target/quarkus-app/quarkus-run.jar
```

The default **fast-jar** layout (`target/quarkus-app/` with `lib/`, `app/`, `quarkus/` directories) starts faster than a single fat jar and layers well in container images: copy the whole directory, not just `quarkus-run.jar`. For a single file: `quarkus.package.jar.type=uber-jar`.

### Container images

```bash
# Generated Dockerfiles live in src/main/docker/ (Dockerfile.jvm, Dockerfile.native, Dockerfile.native-micro)
docker build -f src/main/docker/Dockerfile.jvm -t orders-service:jvm .

# Or let Quarkus build the image (Jib, no Docker daemon needed with Jib)
quarkus ext add container-image-jib
./mvnw package -Dquarkus.container-image.build=true \
               -Dquarkus.container-image.group=example \
               -Dquarkus.container-image.tag=1.4.2
```

With `quarkus-kubernetes` the build also generates `target/kubernetes/kubernetes.yml` with Deployment, Service and probes pointing to `/q/health/live` and `/q/health/ready`.

### Native executables

```bash
# Requires GraalVM or Mandrel locally...
./mvnw package -Dnative
# ...or build inside a container that has Mandrel (produces a Linux executable)
./mvnw package -Dnative -Dquarkus.native.container-build=true

./target/orders-service-1.0.0-SNAPSHOT-runner        # starts in tens of milliseconds
```

| | JVM mode | Native mode |
|---|---|---|
| Startup | Hundreds of ms to ~1-2 s | Tens of ms |
| Memory (RSS) | Higher | Much lower |
| Peak throughput | Higher (JIT optimizes hot code) | Lower or similar (AOT, no JIT; PGO helps in Oracle GraalVM) |
| Build time | Seconds | Minutes, several GB RAM |
| Debugging/profiling | Full JVM tooling (JFR, JMC, async-profiler) | Limited (native debug info, perf) |
| Reflection, dynamic proxies, resources | Just work | Must be registered (`@RegisterForReflection`, config) unless an extension does it |
| Best for | Long-running services, high throughput | Serverless, scale-to-zero, CLI tools, dense deployments |

```java
// A class only accessed reflectively (e.g. serialized by a library without a Quarkus extension)
@RegisterForReflection
public record LegacyPayload(String id, String status) {}
```

Always run `@QuarkusIntegrationTest` tests against the native executable (`./mvnw verify -Dnative`): some problems (missing reflection registration, resources not included) only appear there.

Spring Boot's native image support (AOT + GraalVM) and JVM CDS/AOT cache options are covered in [Spring core and Boot](05-spring-core-and-boot.md); Java's own Leyden AOT cache (JEP 483 and successors) narrows the startup gap for JVM mode in all frameworks.

---

## 22. Spring Boot vs Quarkus vs plain Jakarta EE

### The same endpoint in three runtimes

```java
// Spring Boot (Spring MVC + Spring Data JPA)
@RestController
@RequestMapping("/api/orders")
class OrderController {
    private final OrderRepository orders;            // extends JpaRepository<Order, UUID>
    OrderController(OrderRepository orders) { this.orders = orders; }

    @GetMapping("/{id}")
    OrderResponse get(@PathVariable UUID id) {
        return orders.findById(id).map(OrderResponse::from)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
    }
}

// Jakarta EE (Jakarta REST + CDI + Jakarta Data)
@Path("/orders")
@RequestScoped
public class OrderResource {
    @Inject Orders orders;                            // @Repository extends CrudRepository<Order, UUID>

    @GET @Path("/{id}") @Produces(MediaType.APPLICATION_JSON)
    public OrderResponse get(@PathParam("id") UUID id) {
        return orders.findById(id).map(OrderResponse::from).orElseThrow(NotFoundException::new);
    }
}

// Quarkus (Quarkus REST + Panache active record)
@Path("/api/orders")
public class OrderResource {
    @GET @Path("/{id}")
    public OrderResponse get(@RestPath UUID id) {
        return Order.<Order>findByIdOptional(id).map(OrderResponse::from).orElseThrow(NotFoundException::new);
    }
}
```

### Comparison table

| Aspect | Spring Boot | Quarkus | Plain Jakarta EE (app server) |
|---|---|---|---|
| Programming model | Spring APIs (+ some Jakarta APIs) | Jakarta + MicroProfile APIs, plus Quarkus extras (Panache) | Jakarta EE (+ MicroProfile on most servers) |
| Governance | VMware/Broadcom-led open source | Red Hat/IBM-led open source (Commonhaus Foundation) | Eclipse Foundation specs, multiple vendors |
| Portability | One framework, runs anywhere a JVM runs | One framework | Code portable across certified servers |
| DI | Spring IoC (runtime reflection + optional AOT) | CDI via ArC (build time) | CDI (Weld, OpenWebBeans; runtime) |
| Startup (JVM, typical REST + JPA service) | ~1-3 s (CDS/AOT cache helps) | Sub-second | Seconds (server) + deploy time; trimmed servers are faster |
| Native image | Supported (Spring AOT + GraalVM), more restrictions | First-class, most extensions native-ready | Rare (vendor-specific, e.g. none for full servers) |
| Dev loop | DevTools restart, Docker Compose / Testcontainers support | Dev mode live reload, Dev UI, Dev Services, continuous testing | Server dev modes (`liberty:dev`, `wildfly:dev`) |
| Data access | Spring Data (JPA, JDBC, Mongo, ...), `JdbcClient` | Panache, Jakarta Data, Hibernate Reactive | Jakarta Persistence, Jakarta Data |
| REST | Spring MVC / WebFlux | Quarkus REST (Jakarta REST) | Jakarta REST |
| Security | Spring Security (very rich) | Quarkus Security, OIDC, MP JWT | Jakarta Security, MP JWT, server config |
| Microservice features | Spring Cloud (Gateway, Config, Stream, ...) | MicroProfile + extensions (Fault Tolerance, Health, OTel, Kubernetes, Reactive Messaging) | MicroProfile |
| Reactive | WebFlux + Reactor | Vert.x + Mutiny, reactive and blocking mix freely | Limited (async REST, Concurrency) |
| Virtual threads | `spring.threads.virtual.enabled=true` | `@RunOnVirtualThread` per endpoint/consumer | Concurrency 3.1 executors; server-dependent |
| Ecosystem size | Largest: integrations for almost everything | Large and growing, 800+ extensions in the ecosystem | Standard APIs, vendor add-ons |
| Hiring / community knowledge | Most common in job market | Growing | Common in large enterprises and public sector |
| Commercial support | Broadcom (Tanzu Spring) | Red Hat build of Quarkus, IBM | Red Hat (EAP), IBM (WebSphere Liberty), Payara, Oracle |

### Which to choose

| Situation | Recommendation |
|---|---|
| Team knows Spring, needs broad integrations, long-running services | **Spring Boot** |
| Containers with tight memory, scale-to-zero, serverless, fast startup matters, or you want the best dev loop | **Quarkus** |
| Organization standardized on Jakarta EE, multiple vendors required, existing EE estate | **Jakarta EE** server (Open Liberty, WildFly, Payara), one app per server in containers |
| Existing Java EE application to modernize | Migrate to Jakarta EE 10/11 on a modern server first (namespace change), then decide; Quarkus is a natural next step because APIs overlap |
| Spring application that needs native/fast startup | Try Spring AOT + native or the JVM AOT cache first; switch frameworks only for a strong reason |

All three run well on Kubernetes, support OpenTelemetry, and use the same JPA/Hibernate and Bean Validation knowledge. The choice is more about team skills, ecosystem and operational constraints than about raw capability.

---

## 23. Legacy you will still see

| Legacy | What it is | Modern replacement |
|---|---|---|
| `javax.*` imports (`javax.persistence`, `javax.ws.rs`, `javax.inject`, `javax.ejb`) | Java EE / Jakarta EE 8 | `jakarta.*` (section 2); OpenRewrite migration |
| "J2EE" in names and docs | Pre-2006 branding | Jakarta EE |
| EJB 2.x (home/remote interfaces, `ejb-jar.xml` with CMP entity beans) | Original heavyweight component model | CDI beans + JPA entities |
| `@Stateless` / `@Stateful` / `@Singleton` (EJB) everywhere | Java EE 5-7 style services | `@ApplicationScoped` + `@Transactional` (keep EJB only for MDBs/persistent timers) |
| `@EJB` injection | EJB references | `@Inject` |
| `@ManagedBean` (Faces or `jakarta.annotation.ManagedBean`) | Old managed bean models | CDI `@Named` + scope; Managed Beans spec removed in EE 11 |
| JNDI lookups in code (`new InitialContext().lookup(...)`) | Service locator | Injection (`@Resource`, `@Inject`) |
| `web.xml`-only configuration, `faces-config.xml` managed beans | XML-heavy setup | Annotations; `web.xml` only for overrides |
| JAX-RPC, JAXR, EJB entity beans, Java EE Management/Deployment APIs | Pruned in Java EE 7/8 | REST, JPA |
| SOAP with JAX-WS (`@WebService`) | Still in some EE platforms and many enterprises | Keep for existing integrations (Apache CXF, Metro); REST/gRPC for new APIs |
| `beans.xml` with `bean-discovery-mode="all"` | Pre-CDI 4.0 implicit behaviour | Annotated discovery + explicit scopes |
| Java EE 8 MicroProfile Metrics endpoint `/metrics` | MP Metrics | Micrometer (Quarkus) or MP Telemetry |
| Thorntail, KumuluzEE, early Payara Micro patterns | Early "microservice" EE runtimes | Quarkus, Open Liberty, WildFly bootable jar, Helidon |
| Quarkus `quarkus-resteasy` (classic) and `quarkus-resteasy-reactive-*` | Previous Quarkus REST stacks | `quarkus-rest-*` |
| Quarkus `@QuarkusTestResource` | Earlier test resource API (still supported) | `@WithTestResource` |
| Quarkus `quarkus-junit5`, `quarkus-junit5-mockito` | Test artifacts before Quarkus 3.31 (JUnit 5) | `quarkus-junit`, `quarkus-junit-mockito` (JUnit 6) |
| `quarkus.hibernate-orm.database.generation` | Property name before Quarkus 3.22 | `quarkus.hibernate-orm.schema-management.strategy` |

---

## 24. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Mixing `javax.*` and `jakarta.*` APIs or libraries | `ClassNotFoundException: javax...`, annotations silently ignored (e.g. `@javax.inject.Inject` field stays null) | Migrate everything to `jakarta.*`; upgrade libraries to Jakarta-compatible versions |
| Search-and-replace of all `javax.` | `jakarta.sql.DataSource` does not exist | Leave Java SE packages (`javax.sql`, `javax.crypto`, `javax.naming`, ...) alone; use OpenRewrite |
| Bundling Hibernate/Jersey/Weld inside a WAR for a full server | `LinkageError`, `ClassCastException` between identical class names, deployment failures | Use the `provided` API dependency only |
| Class without a bean-defining annotation | `Unsatisfied dependencies for type X` at deployment | Add `@ApplicationScoped` (or `@Dependent`); empty `beans.xml` no longer means `all` |
| Final class or final public method on a normal-scoped bean | `Unproxyable resolution` deployment error (or interceptors not applied) | Make the class/method non-final (Quarkus can transform final classes automatically, but avoid relying on it) |
| Self-invocation of `@Transactional`/interceptor methods | No transaction, no interceptor | Call through another bean |
| Expecting rollback on a checked exception | Data committed despite exception | `@Transactional(rollbackOn = MyException.class)` |
| `persist` outside a transaction with container-managed `EntityManager` | `TransactionRequiredException` | Add `@Transactional` at the service boundary |
| Jakarta Data with Hibernate: modifying an entity without calling `update` | Changes silently not saved | Stateless repositories: call `update`/`save` explicitly |
| `@Query` parameters by name without `-parameters` | "Parameter not found" at build or runtime | Compile with `-parameters` or use `@Param` |
| Blocking call (JDBC, `Thread.sleep`, blocking REST client) in a Quarkus method returning `Uni` | "Thread blocked" warnings, the whole app stalls under load | Return plain types (worker thread), `@Blocking`, or `@RunOnVirtualThread` |
| Changing a build-time property at runtime in Quarkus | Value ignored, warning in logs | Set it at build time or rebuild per environment |
| Bean removed by ArC as "unused" (looked up dynamically via `CDI.current()` or `Instance`) | `UnsatisfiedResolutionException` at runtime | `@Unremovable` or `quarkus.arc.unremovable-types` |
| Beans in a dependency jar not discovered by Quarkus | Unsatisfied dependency for a class that clearly exists | Add a Jandex index to the library or `quarkus.index-dependency.<name>.group-id/artifact-id` |
| `@InjectMock` on a `@Singleton` bean | Error: cannot mock non-normal-scoped bean | Use `@ApplicationScoped` |
| Many different `@TestProfile`s | Test suite slow due to repeated Quarkus restarts | Group tests by profile; prefer `@InjectMock` and config defaults |
| Reflection-only classes in native mode | Works in JVM mode, fails or returns empty JSON in native | `@RegisterForReflection`, use the library's Quarkus extension, run `@QuarkusIntegrationTest` natively |
| Dev Services not starting | "Could not find a valid Docker environment" | Install/start Docker or Podman, or configure an explicit URL |
| `@ConfigProperty` on a value missing in prod | Startup failure only in production | `@ConfigMapping` with defaults, validate config in CI, use profile-specific values |
| Liveness check that pings the database | Pod restarts during DB maintenance | Database belongs in readiness (or nowhere), never in liveness |
| Open Liberty / WildFly feature or subsystem not enabled | `@Inject` or `@Path` silently ignored, 404s | Enable the feature in `server.xml` / provision the Galleon layer |

---

## 25. Cheat sheet

```java
// ===== Jakarta EE =====
// pom: jakarta.platform:jakarta.jakartaee-api:11.0.0 (provided), packaging war

@ApplicationPath("/api") public class OrdersApplication extends Application {}

@ApplicationScoped
public class OrderService {
    @Inject Orders orders;                    // Jakarta Data repository
    @Inject Event<OrderPlaced> placed;

    @Transactional
    public OrderResponse place(@Valid CreateOrderRequest r) { ...; placed.fire(evt); return dto; }
}

@Path("/orders") @RequestScoped @Produces(MediaType.APPLICATION_JSON) @Consumes(MediaType.APPLICATION_JSON)
public class OrderResource {
    @Inject OrderService service;
    @GET @Path("/{id}") public OrderResponse get(@PathParam("id") UUID id) { ... }
    @POST public Response create(@Valid CreateOrderRequest r, @Context UriInfo uri) {
        var dto = service.place(r);
        return Response.created(uri.getAbsolutePathBuilder().path(dto.id().toString()).build()).entity(dto).build();
    }
}

@Provider class NotFoundMapper implements ExceptionMapper<OrderNotFoundException> {
    public Response toResponse(OrderNotFoundException e) { return Response.status(404).build(); }
}

@Repository interface Orders extends CrudRepository<Order, UUID> {
    @Find Page<Order> byStatus(@By("status") OrderStatus s, PageRequest p);
    @Query("where customerId = :customerId") List<Order> forCustomer(UUID customerId);
}

void after(@Observes(during = TransactionPhase.AFTER_SUCCESS) OrderPlaced e) { ... }

// MicroProfile
@Inject @ConfigProperty(name = "orders.max-items", defaultValue = "50") int maxItems;
@Timeout(2000) @Retry(maxRetries = 2) @CircuitBreaker @Fallback(fallbackMethod = "fb") boolean check(UUID id) { ... }
@Readiness @ApplicationScoped class DbCheck implements HealthCheck { public HealthCheckResponse call() { ... } }
@RegisterRestClient(configKey = "customers") @Path("/api/customers") interface CustomersClient { ... }

// ===== Quarkus =====
// quarkus create app com.example:orders-service --extension='rest-jackson,hibernate-orm-panache,jdbc-postgresql'
// quarkus dev   |   ./mvnw package -Dnative   |   ./mvnw verify -Dnative

@Entity public class Order extends PanacheEntityBase {
    @Id @GeneratedValue(strategy = GenerationType.UUID) public UUID id;
    public OrderStatus status;
    public static List<Order> byStatus(OrderStatus s) { return list("status", s); }
}

@Path("/api/orders") public class OrderResource {
    @GET @Path("/{id}") public OrderResponse get(@RestPath UUID id) { ... }        // worker thread
    @GET @Path("/{id}/summary") @RunOnVirtualThread public Summary s(@RestPath UUID id) { ... }
    @ServerExceptionMapper RestResponse<Problem> map(OrderNotFoundException e) { ... }
}

@ConfigMapping(prefix = "orders") interface OrdersConfig { @WithDefault("50") int maxItems(); }

@QuarkusTest @TestHTTPEndpoint(OrderResource.class)
class OrderResourceTest {
    @InjectMock @RestClient CustomersClient customers;
    @Test void get() { given().when().get("/{id}", id).then().statusCode(200); }
}
```

```properties
# Quarkus application.properties
quarkus.datasource.db-kind=postgresql
%prod.quarkus.datasource.jdbc.url=jdbc:postgresql://db:5432/orders
%prod.quarkus.datasource.password=${DB_PASSWORD}
quarkus.flyway.migrate-at-start=true
quarkus.rest-client.customers.url=http://customers-service
orders.max-items=50
%dev.quarkus.log.category."com.example".level=DEBUG
```

| Task | Jakarta EE | Quarkus |
|---|---|---|
| Inject a dependency | `@Inject` (constructor) | Constructor, `@Inject` optional |
| Application-wide service | `@ApplicationScoped` | `@ApplicationScoped` |
| Factory for third-party object | `@Produces` method | `@Produces` (or scoped method) |
| Run at startup | `@Observes Startup` | `@Observes StartupEvent` / `@Startup` |
| REST endpoint | `@Path` + `@GET` | Same, plus `@RestPath`/`@RestQuery` |
| Map exception to response | `ExceptionMapper` | `@ServerExceptionMapper` |
| JSON | JSON-B (default on servers) | Jackson (`quarkus-rest-jackson`) |
| Validation | `@Valid`, constraint annotations | Same (`quarkus-hibernate-validator`) |
| Repository | Jakarta Data `@Repository` | Panache (`PanacheRepositoryBase`) or Jakarta Data |
| Transaction | `@Transactional` | `@Transactional`, `QuarkusTransaction.requiringNew().run(...)` |
| Configuration | MP Config `@ConfigProperty` | `@ConfigMapping`, `%profile.` prefixes |
| Resilience | MP Fault Tolerance | `quarkus-smallrye-fault-tolerance` |
| Health probes | MP Health `/health/live`, `/health/ready` | `/q/health/live`, `/q/health/ready` |
| Declarative HTTP client | MP Rest Client | `quarkus-rest-client-jackson` |
| Tracing | MP Telemetry | `quarkus-opentelemetry` |
| Local DB/Kafka for dev | Docker Compose / Testcontainers | Dev Services (automatic) |
| Integration test | Arquillian, Testcontainers | `@QuarkusTest`, `@QuarkusIntegrationTest` |
| Fast startup / small memory | Trimmed server, CDS | Native image (`-Dnative`) |
| javax -> jakarta | OpenRewrite `JavaxMigrationToJakarta` | Same; Quarkus 3 is Jakarta-only |

---

## 26. Official references

- [Jakarta EE home](https://jakarta.ee/)
- [Jakarta EE specifications](https://jakarta.ee/specifications/)
- [Jakarta EE 11 platform specification](https://jakarta.ee/specifications/platform/11/)
- [Jakarta EE compatible products](https://jakarta.ee/compatibility/)
- [Jakarta EE Tutorial](https://jakarta.ee/learn/docs/jakartaee-tutorial/current/)
- [Jakarta Contexts and Dependency Injection](https://jakarta.ee/specifications/cdi/)
- [Jakarta RESTful Web Services](https://jakarta.ee/specifications/restful-ws/)
- [Jakarta Persistence](https://jakarta.ee/specifications/persistence/)
- [Jakarta Data](https://jakarta.ee/specifications/data/)
- [Jakarta Bean Validation](https://jakarta.ee/specifications/bean-validation/)
- [MicroProfile](https://microprofile.io/)
- [WildFly documentation](https://docs.wildfly.org/)
- [Open Liberty documentation](https://openliberty.io/docs/latest/overview.html)
- [Payara documentation](https://docs.payara.fish/)
- [GlassFish](https://glassfish.org/)
- [Hibernate ORM documentation](https://hibernate.org/orm/documentation/)
- [Quarkus guides](https://quarkus.io/guides/)
- [Quarkus: getting started](https://quarkus.io/guides/getting-started)
- [Quarkus: CDI reference (ArC)](https://quarkus.io/guides/cdi-reference)
- [Quarkus: REST](https://quarkus.io/guides/rest)
- [Quarkus: Hibernate ORM with Panache](https://quarkus.io/guides/hibernate-orm-panache)
- [Quarkus: configuration reference](https://quarkus.io/guides/config-reference)
- [Quarkus: Dev Services](https://quarkus.io/guides/dev-services)
- [Quarkus: testing your application](https://quarkus.io/guides/getting-started-testing)
- [Quarkus: building a native executable](https://quarkus.io/guides/building-native-image)
- [Quarkus: all configuration options](https://quarkus.io/guides/all-config)
- [OpenRewrite: migrate to Jakarta EE](https://docs.openrewrite.org/recipes/java/migrate/jakarta/javaxmigrationtojakarta)
