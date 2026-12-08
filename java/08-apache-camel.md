# Apache Camel: Integration Routes and Enterprise Integration Patterns

Apache Camel is an integration framework: it moves and transforms messages between systems (files, HTTP APIs, Kafka, JMS queues, databases, SaaS products) using **routes** built from the Enterprise Integration Patterns (EIPs) catalogue. It ships more than 300 components, so the code you write is mostly the flow ("read from here, split, enrich, route by content, send there, retry on failure"), not the client code for each system.
This guide covers Camel's core concepts, the Java DSL (and the YAML DSL briefly), the common EIPs, the components you will use most, data formats, error handling, running Camel inside Spring Boot, testing routes, and Camel JBang for prototyping. Examples route the `OrderPlaced` events of the **orders service** (`com.example.orders`) used throughout the series; producing and consuming those events with plain Spring is in [Spring data and messaging](07-spring-data-and-messaging.md).

> **Versions are a snapshot (December 2026):** Camel 4.22 LTS (4.22.3 at the time of writing; Java 17, 21 and 25), Java 25 LTS, Spring Boot 4.x via Camel Spring Boot, JUnit Jupiter 6. Camel Spring Boot releases track specific Spring Boot lines: Camel 4.19 was the first release on Spring Boot 4 (and dropped Spring Boot 3), 4.18 LTS is the last line on Spring Boot 3.5, and 4.22 builds against Spring Boot 4.1. Check the Camel Spring Boot release notes before upgrading either.

## Table of Contents

1. [What Camel is and when to use it](#1-what-camel-is-and-when-to-use-it)
2. [Core concepts](#2-core-concepts)
3. [Setup: Camel Main and Spring Boot](#3-setup-camel-main-and-spring-boot)
4. [The Java DSL](#4-the-java-dsl)
5. [Expressions and the Simple language](#5-expressions-and-the-simple-language)
6. [The YAML DSL](#6-the-yaml-dsl)
7. [Enterprise Integration Patterns](#7-enterprise-integration-patterns)
8. [Key components](#8-key-components)
9. [REST DSL](#9-rest-dsl)
10. [Data formats and type conversion](#10-data-formats-and-type-conversion)
11. [Error handling](#11-error-handling)
12. [Camel with Spring Boot](#12-camel-with-spring-boot)
13. [Putting it together: the orders integration](#13-putting-it-together-the-orders-integration)
14. [Testing routes](#14-testing-routes)
15. [Camel JBang](#15-camel-jbang)
16. [Legacy you will still see](#16-legacy-you-will-still-see)
17. [Best practices](#17-best-practices)
18. [Common pitfalls](#18-common-pitfalls)
19. [Cheat sheet](#19-cheat-sheet)
20. [Official references](#20-official-references)

---

## 1. What Camel is and when to use it

### The problem

Integration code tends to look the same everywhere: poll a directory or consume a queue, parse the payload, look something up in another system, decide where it goes, transform it, send it, and handle every failure along the way with retries, dead letters and idempotency. Written by hand, each integration repeats client setup, threading, error handling and logging. Camel gives these recurring problems names (the EIPs from Hohpe and Woolf's *Enterprise Integration Patterns*) and implementations, and gives every external system the same `from`/`to` endpoint abstraction.

```java
// Read CSV files, split into lines, convert each to JSON, publish to Kafka; failures go to an error folder
from("file:data/orders-in?move=.done&moveFailed=.error")
    .routeId("csv-orders-to-kafka")
    .unmarshal().csv()
    .split(body())
        .process(new CsvLineToOrderPlaced())
        .marshal().json()
        .to("kafka:orders.placed")
    .end();
```

### When Camel fits and when it does not

| Situation | Camel? | Why |
|---|---|---|
| Connecting many heterogeneous systems (FTP, SFTP, SOAP, JMS, Kafka, SaaS APIs, mail) | **Yes** | The component catalogue saves the most code here |
| Message flows with routing, splitting, aggregation, enrichment | **Yes** | EIPs are first-class |
| File-based or batch-ish B2B integrations | **Yes** | Polling consumers, read locks, idempotency built in |
| Migrating off an ESB (Mule, Fuse, ServiceMix) | **Yes** | Same concepts; Camel was the core of several ESBs |
| A normal REST microservice with a database | Usually no | Spring MVC + Spring Data are simpler ([Spring web](06-spring-web-and-security.md)) |
| One Kafka topic in, business logic, one topic out | Usually no | `@KafkaListener` + `KafkaTemplate` ([Spring data and messaging](07-spring-data-and-messaging.md)) or Spring Cloud Stream ([Microservices](09-microservices-spring-cloud.md)) |
| Heavy stream processing (windows, joins, state stores) | No | Kafka Streams or Flink |
| Business workflows with human tasks, long-running state | No | A workflow/BPM engine |

A practical rule: if the core of the service is *moving and reshaping data between systems*, Camel pays off; if the core is *business logic over your own database*, keep Camel out or confine it to an edge module.

### Runtimes

Camel is a library; the same routes run on several runtimes:

| Runtime | What it is | Covered |
|---|---|---|
| Camel Main (`camel-main`) | Plain Java `main`, no framework | Section 3 |
| Camel Spring Boot | Auto-configuration and starters for Spring Boot | Section 12 |
| Camel Quarkus | Quarkus extensions; fast startup and native images | [Jakarta EE and Quarkus](10-jakarta-ee-and-quarkus.md) |
| Camel K / Kubernetes | Operator-based deployment of routes (Camel K); or simply containerised Spring Boot/Quarkus apps | Out of scope |
| Camel JBang | CLI to run and export routes without a project | Section 15 |

---

## 2. Core concepts

```
                    CamelContext
 +-------------------------------------------------------------------+
 |  Route "order-intake"                                             |
 |                                                                   |
 |  [Consumer]--Exchange-->[Processor]-->[EIP: choice]-->[Producer]  |
 |  kafka:orders.placed      enrich        |    \        jms:queue:..|
 |                                         |     \-->[Producer]      |
 |                                                   http://...      |
 |  Components (kafka, jms, http, file...)  create Endpoints         |
 |  Type converters, data formats, registry, error handlers         |
 +-------------------------------------------------------------------+
```

| Concept | What it is |
|---|---|
| `CamelContext` | The runtime container: holds routes, components, endpoints, type converters, the bean registry. One per application normally. |
| Route | A flow from one consumer endpoint through a chain of processors. Has an ID, can be started/stopped individually. |
| Component | A factory for endpoints of one technology (`kafka`, `file`, `http`, `jms`, `sql`). Identified by the URI scheme. |
| Endpoint | An addressable channel created from a URI: `kafka:orders.placed?groupId=camel`. Can create consumers (for `from`) and producers (for `to`). |
| Consumer | Receives messages from an endpoint and starts an exchange through the route. Event-driven (Kafka, JMS, HTTP) or polling (file, FTP, SQL). |
| Producer | Sends an exchange's message to an endpoint. |
| Exchange | The container that travels through a route: the message, exchange properties, exception, and the message exchange pattern. |
| Message | Body (any Java object) plus headers (`Map<String, Object>`). |
| Exchange properties | Key/values scoped to the exchange for the whole route; not sent to endpoints. |
| Processor | Any step that reads or modifies the exchange. Your own logic implements `Processor`; EIPs are processors too. |
| Exchange pattern | `InOnly` (fire-and-forget, event) or `InOut` (request-reply: the route's final message is returned to the caller). |
| Type converter | Automatic conversion between body types (`byte[]` to `String`, `String` to `InputStream`, `File` to `String`...). |
| Registry | Where Camel looks up beans by name or type (`#myBean` in URIs); in Spring Boot this is the Spring context. |

### Headers vs properties

Headers travel with the message and are usually mapped to the transport (Kafka record headers, JMS properties, HTTP headers). Exchange properties never leave the route. Put routing metadata that must not leak to downstream systems in properties.

```java
from("kafka:orders.placed")
    .setProperty("receivedAt", simple("${date:now}"))      // internal, not sent anywhere
    .setHeader("orderId", jsonpath("$.orderId"))           // copied to JMS properties by the jms producer
    .to("jms:queue:orders.audit");
```

### The exchange through a pipeline

By default, steps in a route form a **pipeline**: the output message of one step is the input of the next. Most EIPs (`to`, `process`, `bean`, `setBody`) replace or modify the body in place. In Camel 3+ there is a single `Message` per exchange (`exchange.getMessage()`); the separate "in" and "out" messages of Camel 2 are legacy (section 16).

### URIs

```
scheme : context-path ? option=value & option=value
kafka  : orders.placed ? brokers=localhost:9092 & groupId=billing
file   : data/inbox    ? move=.done & include=.*\.csv
```

Options are validated at startup; a misspelt option fails the route with `ResolveEndpointFailedException ... There are 1 parameters that couldn't be set on the endpoint`. Values starting with `#` reference registry beans (`dataSource=#ordersDs`); `{{key}}` placeholders resolve configuration properties; `RAW(...)` wraps values that must not be URL-decoded (passwords).

---

## 3. Setup: Camel Main and Spring Boot

### Versions with a BOM

Camel modules are versioned together; import a BOM rather than versioning each artifact ([Build tools](03-build-tools-maven-gradle.md) covers BOMs in depth).

```xml
<!-- Spring Boot: the Camel Spring Boot BOM manages Camel starters -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.apache.camel.springboot</groupId>
            <artifactId>camel-spring-boot-bom</artifactId>
            <version>${camel.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.apache.camel.springboot</groupId>
        <artifactId>camel-spring-boot-starter</artifactId>
    </dependency>
    <!-- One starter per component: brings the component plus its auto-configuration -->
    <dependency>
        <groupId>org.apache.camel.springboot</groupId>
        <artifactId>camel-kafka-starter</artifactId>
    </dependency>
    <dependency>
        <groupId>org.apache.camel.springboot</groupId>
        <artifactId>camel-jackson-starter</artifactId>
    </dependency>
    <dependency>
        <groupId>org.apache.camel.springboot</groupId>
        <artifactId>camel-http-starter</artifactId>
    </dependency>
    <dependency>
        <groupId>org.apache.camel.springboot</groupId>
        <artifactId>camel-platform-http-starter</artifactId>
    </dependency>
    <dependency>
        <groupId>org.apache.camel</groupId>              <!-- core group id, managed by the Camel Spring Boot BOM -->
        <artifactId>camel-test-spring-junit6</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

```kotlin
// build.gradle.kts
dependencies {
    implementation(platform("org.apache.camel.springboot:camel-spring-boot-bom:${property("camelVersion")}"))
    implementation("org.apache.camel.springboot:camel-spring-boot-starter")
    implementation("org.apache.camel.springboot:camel-kafka-starter")
    implementation("org.apache.camel.springboot:camel-jackson-starter")
    implementation("org.apache.camel.springboot:camel-http-starter")
    implementation("org.apache.camel.springboot:camel-platform-http-starter")
    testImplementation("org.apache.camel:camel-test-spring-junit6")
}
```

For plain Java (no Spring) use the `org.apache.camel:camel-bom` BOM and plain component artifacts (`camel-main`, `camel-kafka`, `camel-jackson`, `camel-test-junit6`).

Camel's test modules come in JUnit 5 and JUnit 6 flavours: `camel-test-junit5`/`-junit6` (plain Camel), `camel-test-main-junit5`/`-junit6` (Camel Main) and `camel-test-spring-junit5`/`-junit6` (Spring and Spring Boot). The JUnit 6 modules appeared in Camel 4.17 and are the ones to use with Spring Boot 4 (the Camel Spring Boot BOM manages `camel-test-spring-junit6`); the JUnit 5 modules are still published and pinned to JUnit 5. The only code difference is the package (`org.apache.camel.test.junit6`, `org.apache.camel.test.spring.junit6` instead of `...junit5`).

### Standalone with Camel Main

```java
package com.example.orders.integration;

import org.apache.camel.builder.RouteBuilder;
import org.apache.camel.main.Main;

public class IntegrationApp {

    public static void main(String[] args) throws Exception {
        Main main = new Main(IntegrationApp.class);    // scans this package for RouteBuilder classes
        main.run(args);                                // blocks until shutdown (Ctrl+C / SIGTERM)
    }
}

class HeartbeatRoute extends RouteBuilder {
    @Override
    public void configure() {
        from("timer:heartbeat?period=10000")
            .routeId("heartbeat")
            .log("Integration alive at ${date:now:yyyy-MM-dd'T'HH:mm:ss}");
    }
}
```

Camel Main reads `application.properties` from the classpath (`camel.main.*`, `camel.component.*` keys), the same keys used by Spring Boot and Quarkus, which makes routes portable between runtimes.

### Spring Boot

```java
@SpringBootApplication
public class OrdersIntegrationApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrdersIntegrationApplication.class, args);
    }
}

@Component                                   // every RouteBuilder bean is added to the CamelContext
class HeartbeatRoute extends RouteBuilder {
    @Override
    public void configure() {
        from("timer:heartbeat?period=10000").routeId("heartbeat").log("alive");
    }
}
```

Section 12 covers configuration, `ProducerTemplate` in services, Actuator and observability.

---

## 4. The Java DSL

Camel has several DSLs (Java, YAML, XML). The **Java DSL** is the most complete, refactorable and testable, and is the default choice in Java projects. Routes are defined in `RouteBuilder.configure()`.

### Anatomy of a route

```java
package com.example.orders.integration;

import org.apache.camel.LoggingLevel;
import org.apache.camel.builder.RouteBuilder;
import org.apache.camel.model.dataformat.JsonLibrary;
import org.springframework.stereotype.Component;

import com.example.orders.events.OrderPlaced;

@Component
public class OrderIntakeRoute extends RouteBuilder {

    @Override
    public void configure() {
        from("kafka:orders.placed?groupId=camel-order-intake")     // consumer endpoint
            .routeId("order-intake")                                // stable ID for logs, metrics, tests
            .log(LoggingLevel.DEBUG, "Received ${body}")
            .unmarshal().json(JsonLibrary.Jackson, OrderPlaced.class)   // byte[]/String -> OrderPlaced
            .setHeader("orderId", simple("${body.orderId}"))
            .process(exchange -> {                                  // inline Processor
                OrderPlaced event = exchange.getMessage().getBody(OrderPlaced.class);
                exchange.setProperty("highValue", event.total().compareTo(new java.math.BigDecimal("1000")) > 0);
            })
            .to("direct:route-by-value");                           // hand off to another route
    }
}
```

### Building blocks

| DSL method | Purpose |
|---|---|
| `from(uri)` | Start a route from a consumer endpoint |
| `routeId(id)` | Name the route (always do this) |
| `to(uri)` | Send to an endpoint (static URI) |
| `toD(uri)` | Send to a dynamic URI built with Simple: `toD("http://inventory/stock/${header.sku}")` |
| `process(Processor)` | Custom Java logic on the exchange |
| `bean(Class or object, "method")` | Call a bean method; Camel binds body/headers to parameters |
| `setBody(expr)`, `transform(expr)` | Replace the body |
| `setHeader(name, expr)`, `removeHeader(s)` | Manage headers |
| `setProperty(name, expr)` | Exchange-scoped variable |
| `convertBodyTo(Class)` | Explicit type conversion |
| `marshal()` / `unmarshal()` | Data formats (section 10) |
| `log(message)` | Log with Simple expressions; for full exchange dumps use `to("log:category?showAll=true")` |
| `end()` | Close a block (`choice`, `split`, `multicast`, `doTry`...) |
| `stop()` | Stop routing this exchange (successfully) |

### Processors vs beans

A `Processor` sees the whole `Exchange`; a bean method sees ordinary Java types. Prefer beans for business logic: they are plain, testable classes with no Camel imports.

```java
@Component("orderEnricher")
public class OrderEnricher {

    private final CustomerClient customers;

    public OrderEnricher(CustomerClient customers) { this.customers = customers; }

    // Camel binds the body to the first parameter and @Header values by name
    public EnrichedOrder enrich(OrderPlaced event, @org.apache.camel.Header("orderId") String orderId) {
        Customer customer = customers.get(event.customerId());
        return new EnrichedOrder(event, customer.tier(), customer.email());
    }
}

// In the route
.bean("orderEnricher", "enrich")             // by bean name (Spring bean)
.bean(OrderEnricher.class, "enrich")         // by type: looked up in the registry, or instantiated
```

Bean parameter binding annotations: `@Body`, `@Header("name")`, `@Headers` (Map), `@ExchangeProperty("name")`, plus `Exchange` and `Message` parameters. A method returning a value replaces the body; a `void` method leaves it unchanged.

### `direct` and `seda`: composing routes

Split long flows into small routes connected by internal endpoints:

| Endpoint | Semantics | Use for |
|---|---|---|
| `direct:name` | Synchronous, same thread, same transaction; caller waits | Reusable sub-routes, calling a route from Java (`ProducerTemplate`) |
| `seda:name` | In-memory queue, asynchronous, separate thread pool | Decoupling within one JVM; **messages lost on crash** |
| Broker endpoint (`jms:`, `kafka:`) | Durable, cross-process | Anything that must survive restarts |

```java
from("direct:route-by-value").routeId("route-by-value")
    .choice()
        .when(exchangeProperty("highValue").isEqualTo(true)).to("direct:manual-review")
        .otherwise().to("direct:auto-approve")
    .end();

from("seda:audit?concurrentConsumers=4").routeId("audit")
    .to("sql:insert into audit_log(order_id, payload) values (:#${header.orderId}, :#${body})");
```

### Route configuration options

```java
from("kafka:orders.placed")
    .routeId("order-intake")
    .routeDescription("Consumes OrderPlaced and dispatches by value")
    .autoStartup("{{orders.intake.enabled:true}}")   // property-controlled start
    .startupOrder(10)                                // order when routes depend on each other
    .to("direct:route-by-value");
```

### Route templates and Kamelets

A **route template** is a parameterised route; each instance supplies parameters:

```java
routeTemplate("kafka-to-log")
    .templateParameter("topic")
    .templateParameter("level", "INFO")
    .from("kafka:{{topic}}")
        .to("log:{{topic}}?level={{level}}");      // placeholders are resolved inside URIs and strings

// Instantiate (for example in a CamelContextConfiguration or test)
TemplatedRouteBuilder.builder(context, "kafka-to-log")
    .routeId("log-orders")
    .parameter("topic", "orders.placed")
    .add();
```

**Kamelets** are reusable route snippets published as YAML (the Kamelet catalog: `kafka-source`, `aws-s3-sink`, `http-sink`, ...). They are used as `kamelet:name?param=value` endpoints and are mostly seen with Camel K, Camel JBang and the YAML DSL.

---

## 5. Expressions and the Simple language

Many EIPs take an `Expression` (produces a value) or a `Predicate` (produces a boolean). Camel supports several expression languages; **Simple** is built in and covers most needs.

### Simple syntax

| Expression | Value |
|---|---|
| `${body}` | Message body |
| `${bodyAs(String)}` | Body converted to a type |
| `${body.customerId}` | Property access on the body (getter or record accessor) |
| `${header.orderId}` / `${headers.orderId}` | A header |
| `${exchangeProperty.highValue}` | An exchange property |
| `${exchangeId}`, `${routeId}` | IDs |
| `${date:now:yyyy-MM-dd}` | Formatted current date |
| `${exception.message}` | Message of the caught exception |
| `${env:HOME}`, `${sys:user.name}` | Environment variable, system property |
| `{{orders.topic}}` | Property placeholder (resolved once, at route creation) |
| `${bean:orderEnricher.tierOf}` | Call a bean method |
| `${random(1,10)}`, `${uuid}` | Random number, generated UUID |

Operators in predicates: `==`, `!=`, `>`, `>=`, `<`, `<=`, `contains`, `!contains`, `regex`, `in`, `range`, `is`, `&&`, `||`.

```java
.filter(simple("${header.country} == 'IT' && ${body.total} > 100"))
.setHeader("CamelFileName", simple("order-${header.orderId}-${date:now:yyyyMMddHHmmss}.json"))
.log("Order ${header.orderId} total=${body.total} at ${date:now:HH:mm:ss}")
```

### Builder expressions

The Java DSL also offers type-safe builders, often clearer than strings:

```java
.choice()
    .when(header("priority").isEqualTo("HIGH")).to("direct:fast")
    .when(body().isInstanceOf(CancelOrder.class)).to("direct:cancel")
    .when(exchangeProperty("retries").isGreaterThan(3)).to("direct:giveUp")
.end()

.setHeader("total", method(PriceCalculator.class, "total"))   // bean method as expression
.setBody(constant("ping"))                                      // constant value
```

Java lambdas also work wherever a `Predicate`/`Expression` is expected:

```java
.filter(exchange -> exchange.getMessage().getBody(OrderPlaced.class).total().signum() > 0)
```

### Other languages

| Language | Dependency | Typical use |
|---|---|---|
| `jsonpath` | `camel-jsonpath` | `jsonpath("$.items[*].sku")`, split or filter on raw JSON |
| `xpath` | `camel-xpath` | XML payloads |
| `groovy`, `jq`, `datasonnet`, `jsonata` | Respective modules | Complex transformations in DSLs without Java |
| `header`, `exchangeProperty`, `constant` | Built in | Simple accessors |

---

## 6. The YAML DSL

The YAML DSL describes the same routes declaratively. It is the native format of Camel JBang, Kamelets and Camel K, and of visual designers such as Kaoto. Steps mirror the Java DSL names.

```yaml
# order-intake.camel.yaml
- route:
    id: order-intake
    from:
      uri: kafka:orders.placed
      parameters:
        groupId: camel-order-intake
      steps:
        - unmarshal:
            json:
              library: Jackson
              unmarshalType: com.example.orders.events.OrderPlaced
        - setHeader:
            name: orderId
            simple: "${body.orderId}"
        - choice:
            when:
              - simple: "${body.total} > 1000"
                steps:
                  - to: direct:manual-review
            otherwise:
              steps:
                - to: direct:auto-approve
```

```yaml
# A timer route, the YAML "hello world"
- route:
    id: tick
    from:
      uri: timer:tick
      parameters:
        period: 5000
      steps:
        - setBody:
            simple: "Tick at ${date:now:HH:mm:ss}"
        - log: "${body}"
```

| | Java DSL | YAML DSL |
|---|---|---|
| Tooling | Full IDE support, refactoring, compile checks | Schema-based validation, visual editors (Kaoto), JBang |
| Custom logic | Inline lambdas and processors | References to beans or scripting languages |
| Hot reload | Through Spring Boot DevTools / Quarkus dev mode | Built into `camel run --dev` |
| Best for | Applications maintained by Java developers | Low-code integrations, Kamelets, prototyping, Camel K |

Spring Boot and Camel Main load YAML routes from `camel.main.routes-include-pattern` (for example `classpath:camel/*.yaml`) when `camel-yaml-dsl` (or its starter) is on the classpath. Mixing Java and YAML routes in one context is fine.

---

## 7. Enterprise Integration Patterns

The EIP catalogue names about 65 patterns; Camel implements nearly all of them. These are the ones you will use weekly.

| Pattern | Problem it solves | Camel DSL |
|---|---|---|
| Content-based router | Send to different destinations depending on content | `choice().when(...).otherwise()` |
| Message filter | Drop messages you do not want | `filter(predicate)` |
| Splitter | One message contains many items | `split(expression)` |
| Aggregator | Combine related messages into one | `aggregate(correlationExpr, strategy)` |
| Content enricher | Add data from another system | `enrich(uri, strategy)`, `pollEnrich(uri)` |
| Multicast | Send the same message to several destinations | `multicast().to(a, b)` |
| Recipient list | Destinations computed at runtime | `recipientList(expression)` |
| Wire tap | Send a copy elsewhere without affecting the main flow | `wireTap(uri)` |
| Idempotent consumer | Ignore duplicates | `idempotentConsumer(expr, repository)` |
| Dead letter channel | Park messages that cannot be processed | `errorHandler(deadLetterChannel(uri))` (section 11) |
| Throttler | Limit throughput | `throttle(...)` |
| Circuit breaker | Stop calling a failing dependency | `circuitBreaker()` |
| Claim check | Store a large payload, pass a reference | `claimCheck(...)` |
| Resequencer | Restore order | `resequence(expr)` |

### Content-based router

```java
from("direct:route-by-value").routeId("route-by-value")
    .choice()
        .when(simple("${body.total} >= 1000"))
            .setHeader("reviewReason", constant("HIGH_VALUE"))
            .to("jms:queue:orders.manual-review")
        .when(simple("${body.customerTier} == 'BLOCKED'"))
            .to("direct:reject")
        .otherwise()
            .to("kafka:orders.approved")
    .end()                                  // closes choice; steps below run for every branch
    .log("Routed order ${header.orderId}");
```

`.end()` closes the `choice`. When a `when` branch contains another EIP (`split`, nested `choice`), use `.endChoice()` to return to the choice level, or move the branch body into its own `direct:` route; the latter is easier to read and test.

### Message filter

```java
from("kafka:orders.placed").routeId("eu-orders")
    .unmarshal().json(JsonLibrary.Jackson, OrderPlaced.class)
    .filter(method(RegionResolver.class, "isEu"))     // predicate from a bean method returning boolean
        .to("kafka:orders.placed.eu")
    .end();
```

Filtered-out exchanges complete successfully (the Kafka offset is committed); they are not errors.

### Splitter

```java
// Split an order into its items; each item becomes its own exchange
from("direct:split-items").routeId("split-items")
    .split(simple("${body.items}"))                  // any Iterable, array, or Iterator
        .setHeader("sku", simple("${body.sku}"))
        .to("direct:reserve-stock")
    .end();

// Split a large file line by line without loading it into memory
from("file:data/inventory?include=.*\\.csv&move=.done").routeId("inventory-import")
    .split(body().tokenize("\n")).streaming()
        .filter(simple("${body} != ''"))
        .unmarshal().csv()
        .to("direct:upsert-stock")
    .end();
```

| Option | Effect |
|---|---|
| `.streaming()` | Iterate lazily; required for large inputs |
| `.parallelProcessing()` | Process parts concurrently (ordering lost) |
| `.stopOnException()` | Stop at the first failing part (default: continue and report the failure at the end) |
| `.aggregationStrategy(s)` | Combine the parts' results into the splitter's output (default: the original message) |
| `.shareUnitOfWork()` | Parts share the parent's unit of work (error handling and onCompletion as one) |

Each split part carries properties `CamelSplitIndex`, `CamelSplitSize` (when known) and `CamelSplitComplete`.

### Aggregator

The aggregator collects exchanges with the same **correlation key** and releases a combined exchange when a **completion condition** is met.

```java
// Batch paid orders per customer into a single invoice request
from("kafka:orders.paid").routeId("invoice-batching")
    .unmarshal().json(JsonLibrary.Jackson, OrderPaid.class)
    .aggregate(simple("${body.customerId}"), AggregationStrategies.groupedBody())   // List<OrderPaid>
        .completionSize(50)                    // release after 50 orders...
        .completionTimeout(60_000)             // ...or 60 s after the last arrival for that key
        .completionOnStop()                    // flush pending groups on graceful shutdown
        .to("direct:create-invoice")
    .end();
```

A custom strategy is a function from (accumulated, new) to accumulated:

```java
AggregationStrategy sumTotals = (oldEx, newEx) -> {
    BigDecimal amount = newEx.getMessage().getBody(OrderPaid.class).total();
    if (oldEx == null) {                     // first message of the group
        newEx.getMessage().setBody(amount);
        return newEx;
    }
    BigDecimal sum = oldEx.getMessage().getBody(BigDecimal.class).add(amount);
    oldEx.getMessage().setBody(sum);
    return oldEx;
};
```

| Completion | Releases when |
|---|---|
| `completionSize(n)` | n messages collected |
| `completionTimeout(ms)` | No new message for the key within ms (inactivity) |
| `completionInterval(ms)` | Every ms, all groups |
| `completionPredicate(p)` | Predicate on the aggregated exchange is true |
| `completionFromBatchConsumer()` | The batch consumer (file, SQL) signals end of batch |
| `completionOnStop()` | Context shuts down |

**Durability:** the default `MemoryAggregationRepository` loses pending groups on a crash, and the source (Kafka offsets, JMS acks) has already been acknowledged. For anything that matters, use a persistent repository (`JdbcAggregationRepository` from `camel-sql`, or the Infinispan/Hazelcast/Redis ones) with recovery enabled.

### Content enricher

```java
// enrich: call a producer endpoint (request-reply) and merge its reply into the current message
from("direct:enrich-customer").routeId("enrich-customer")
    .setProperty("originalOrder", body())
    .enrich()
        .simple("http://customers:8080/api/customers/${body.customerId}")   // dynamic URI
        .aggregationStrategy((original, reply) -> {
            Customer customer = reply.getMessage().getBody(Customer.class);
            OrderPlaced order = original.getMessage().getBody(OrderPlaced.class);
            original.getMessage().setBody(new EnrichedOrder(order, customer.tier(), customer.email()));
            return original;
        })
    .end();

// pollEnrich: consume from a polling endpoint (file, FTP) to enrich, with a timeout
from("direct:attach-contract").routeId("attach-contract")
    .pollEnrich()
        .simple("file:data/contracts?fileName=${header.customerId}.pdf&noop=true")
        .timeout(5_000);
```

The HTTP reply above arrives as a stream or `String`; add `unmarshal` in a sub-route or let the type converter (with `camel-jackson`'s converter enabled) do it. A cleaner alternative is often a bean call: `.bean(OrderEnricher.class)` with a Spring `RestClient` inside it ([Spring web](06-spring-web-and-security.md)).

### Multicast, recipient list and wire tap

```java
// Same message to several fixed destinations; each gets its own copy
from("direct:order-approved").routeId("fan-out")
    .multicast().parallelProcessing().stopOnException()
        .to("direct:notify-customer", "direct:reserve-stock", "kafka:orders.approved")
    .end();

// Destinations computed per message (comma-separated URIs in a header)
from("direct:dynamic-fan-out").routeId("dynamic-fan-out")
    .recipientList(header("destinations")).delimiter(",").ignoreInvalidEndpoints();

// Wire tap: fire-and-forget copy to an audit route; the main flow does not wait
from("kafka:orders.placed").routeId("order-intake-tapped")
    .wireTap("seda:audit")
    .to("direct:route-by-value");
```

| | Multicast | Recipient list | Wire tap |
|---|---|---|---|
| Destinations | Fixed at design time | Computed per message | One, fixed or dynamic |
| Main flow waits | Yes (unless all async) | Yes | No |
| Result | Aggregated (default: last reply) | Aggregated | Original message continues unchanged |

### Idempotent consumer

```java
from("file:data/orders-in?noop=true").routeId("file-intake")
    .unmarshal().json(JsonLibrary.Jackson, OrderPlaced.class)
    .idempotentConsumer(simple("${body.orderId}"),
            new JdbcMessageIdRepository(dataSource, "file-intake"))    // camel-sql; survives restarts
        .skipDuplicate(true)                    // default: silently skip duplicates
        .to("direct:route-by-value")
    .end();
```

| Repository | Module | Durable | Shared across instances |
|---|---|---|---|
| `MemoryIdempotentRepository` | core | No | No |
| `FileIdempotentRepository` | core | Yes | No |
| `JdbcMessageIdRepository` | `camel-sql` | Yes | Yes |
| `KafkaIdempotentRepository` | `camel-kafka` | Yes | Yes |
| Redis/Infinispan/Hazelcast repositories | Respective modules | Yes | Yes |

The key is added to the repository when the exchange *starts* (`eager`, the default) and removed again if processing fails, so a failed message can be retried. If your downstream side effect is not transactional with the repository, you can still see a duplicate after a crash; idempotent receivers downstream remain the robust answer ([Spring data and messaging](07-spring-data-and-messaging.md#12-kafka-with-spring-producers-and-consumers)).

### Throttling and circuit breaking

```java
// Limit calls to a rate-limited partner API
from("seda:partner-calls").routeId("partner-calls")
    .throttle(10).totalRequestsMode().timePeriodMillis(1_000)   // at most 10 per second
    .to("https://partner.example.com/api/orders");

// Circuit breaker with Resilience4j (camel-resilience4j) and a fallback
from("direct:stock-check").routeId("stock-check")
    .circuitBreaker()
        .resilience4jConfiguration()
            .failureRateThreshold(50)
            .waitDurationInOpenState(10)          // seconds
            .timeoutEnabled(true).timeoutDuration(2_000)
        .end()
        .toD("http://inventory:8080/api/stock/${header.sku}")
    .onFallback()
        .setBody(constant("{\"available\":\"unknown\"}"))
    .end();
```

The Throttle EIP has two modes. `totalRequestsMode()` (the default) allows at most N exchanges per time period (`timePeriodMillis`, default 1 second); `concurrentRequestsMode()` instead limits how many exchanges are in flight at the same time. Camel 4.3 briefly switched the throttler to concurrent requests only; since 4.4 both modes exist and total-requests is the default again. Spelling the mode out, as above, keeps the intent clear.

---

## 8. Key components

Every component has a reference page on camel.apache.org listing all URI options, headers and Spring Boot properties; Camel JBang can print it offline (`camel doc kafka`). Component-level defaults go in configuration as `camel.component.<name>.<option>`, so URIs only carry what differs per endpoint.

| Component | URI | Consumer | Producer | Module |
|---|---|---|---|---|
| Timer | `timer:name?period=5000` | Fires periodically | n/a | core |
| Scheduler / Cron | `scheduler:name?delay=5000`, `cron:name?schedule=0 0/5 * * * ?` | Scheduled polling / cron triggers | n/a | core / `camel-cron` (+ Quartz or Spring) |
| Direct / SEDA | `direct:name`, `seda:name` | In-JVM | In-JVM | core |
| Log | `log:category?level=INFO&showAll=true` | n/a | Logs the exchange | core |
| File | `file:dir?options` | Polls a directory | Writes files | core |
| FTP/SFTP | `sftp:host/dir?username=...` | Polls remote dir | Uploads | `camel-ftp` |
| HTTP | `http://host/path`, `https://...` | n/a | HTTP client | `camel-http` |
| Platform HTTP | `platform-http:/path` | HTTP server via the runtime (Spring MVC, Vert.x in Quarkus) | n/a | `camel-platform-http` |
| Kafka | `kafka:topic?brokers=...` | Consumer group | Producer | `camel-kafka` |
| JMS | `jms:queue:name`, `jms:topic:name` | Listener | Sender | `camel-jms` |
| SQL | `sql:select ...?dataSource=#ds` | Polls a query | Runs a statement | `camel-sql` |
| Bean | `bean:name?method=x` | n/a | Calls a bean | core |
| Mock | `mock:name` | n/a | Test assertions | `camel-mock` (core test) |

### Timer

```java
from("timer:stale-orders?period=60000&delay=10000")   // first run after 10 s, then every 60 s
    .routeId("stale-order-sweeper")
    .to("sql:select id from orders where status = 'NEW' and created_at < now() - interval '1 day'")
    .split(body())
        .log("Stale order ${body[id]}")
    .end();
```

`timer` fires regardless of how long the previous run took (in its own thread); use `scheduler` for polling semantics, and `cron` (or `quartz`) for calendar schedules. In a cluster every instance fires; use `camel-master` (leader election via Kubernetes leases, ZooKeeper, a database, etc.) if only one should: `from("master:sweeper:timer:stale-orders?period=60000")`.

### File

```java
from("file:data/orders-in"
        + "?include=.*\\.json"           // regex on file name
        + "&readLock=changed"            // wait until the file stops growing (writer finished)
        + "&move=.done/${date:now:yyyyMMdd}/${file:name}"   // archive on success
        + "&moveFailed=.error"           // park on failure
        + "&delay=5000")                 // poll interval
    .routeId("file-intake")
    .convertBodyTo(String.class)
    .log("Processing ${header.CamelFileName}")
    .to("direct:parse-order");

// Producing a file: name from a header, append if it exists
from("direct:export").routeId("export")
    .setHeader(Exchange.FILE_NAME, simple("orders-${date:now:yyyyMMdd}.csv"))
    .to("file:data/exports?fileExist=Append");
```

| Option | Meaning |
|---|---|
| `noop=true` | Leave the file in place (implies idempotent tracking) |
| `delete=true` | Delete after success |
| `move` / `moveFailed` | Directory (relative to the input) for done/failed files |
| `readLock` | `markerFile` (default), `changed`, `rename`, `idempotent`, `none` |
| `include` / `exclude` / `antInclude` | File name filters |
| `recursive=true` | Walk subdirectories |
| `doneFileName` | Only consume when a marker file exists (writer signals completion) |
| `maxMessagesPerPoll` | Cap batch size per poll |

### HTTP (producer)

```java
from("direct:reserve-stock").routeId("reserve-stock")
    .marshal().json()
    .setHeader(Exchange.HTTP_METHOD, constant("POST"))
    .setHeader(Exchange.CONTENT_TYPE, constant("application/json"))
    .removeHeaders("CamelHttp*")                       // do not leak inbound HTTP headers upstream
    .to("http://inventory:8080/api/reservations?throwExceptionOnFailure=true")
    .unmarshal().json(JsonLibrary.Jackson, Reservation.class);
```

- Non-2xx responses throw `HttpOperationFailedException` (with `getStatusCode()`, `getResponseBody()`) unless `throwExceptionOnFailure=false`.
- **Header leakage** is the classic HTTP bug: when a route is triggered by an HTTP request (`platform-http`) and then calls another HTTP endpoint, inbound headers like `CamelHttpUri`/`CamelHttpPath` can redirect the outbound call. Remove `CamelHttp*` headers or use `bridgeEndpoint=true` for proxying.
- Use `toD` for URIs with per-message parts; with `to`, the URI is resolved once.

### Kafka

```properties
# application.properties: component-level defaults
camel.component.kafka.brokers=localhost:9092
camel.component.kafka.group-id=camel-orders
camel.component.kafka.auto-offset-reset=earliest
```

```java
// Consume
from("kafka:orders.placed"
        + "?consumersCount=3"                // consumer threads (<= partitions)
        + "&maxPollRecords=100"
        + "&breakOnFirstError=true")         // on failure, seek back and retry the record instead of skipping
    .routeId("order-intake")
    .log("key=${header.kafka.KEY} partition=${header.kafka.PARTITION} offset=${header.kafka.OFFSET}")
    .to("direct:route-by-value");

// Produce with a key (ordering per order)
from("direct:publish-approved").routeId("publish-approved")
    .setHeader(KafkaConstants.KEY, simple("${body.orderId}"))
    .marshal().json()
    .to("kafka:orders.approved");
```

By default the Camel Kafka consumer commits offsets automatically. If a route fails and the error handler does not handle the exception, `breakOnFirstError=true` makes the consumer stop the batch and re-poll from the failed offset; without it, the consumer moves on and the record is effectively lost unless a dead letter channel captured it. For precise control, set `autoCommitEnable=false&allowManualCommit=true` and commit with the `KafkaManualCommit` header object at the end of the route. Kafka semantics (partitions, groups, idempotent consumers) are explained in [Spring data and messaging](07-spring-data-and-messaging.md#11-messaging-concepts-and-choosing-a-broker).

### JMS

```java
// The ConnectionFactory bean (e.g. from spring-boot-starter-artemis) is autowired into the jms component
from("jms:queue:orders.manual-review?concurrentConsumers=2&maxConcurrentConsumers=5")
    .routeId("manual-review")
    .to("direct:create-review-task");

// Request-reply over JMS: InOut uses a temporary reply queue and waits for the answer
from("direct:credit-check").routeId("credit-check")
    .to(ExchangePattern.InOut, "jms:queue:credit.requests?requestTimeout=5000");
```

`transacted=true` (with a JMS transaction manager) makes the receive and any JMS sends in the route atomic; a failure rolls back and the broker redelivers according to its redelivery policy. For ActiveMQ-specific features, `camel-activemq` provides an `activemq:` component.

### SQL

```java
// Producer: named parameters resolved from the body (Map/bean), headers (:#${header.x}) or expressions
from("direct:save-review").routeId("save-review")
    .to("sql:insert into reviews(order_id, reason) values (:#${header.orderId}, :#${header.reviewReason})");

// Consumer: poll rows, process each, then mark it (a minimal outbox relay)
from("sql:select id, aggregate_id, payload from outbox_events where published_at is null order by created_at"
        + "?onConsume=update outbox_events set published_at = now() where id = :#id"
        + "&delay=1000&maxMessagesPerPoll=100")
    .routeId("outbox-relay")
    .setHeader(KafkaConstants.KEY, simple("${body[aggregate_id]}"))
    .setBody(simple("${body[payload]}"))
    .to("kafka:orders.events");
```

The SQL consumer delivers each row as a `Map<String, Object>`; `onConsume` runs after the row is successfully routed. With several instances, add row locking or leader election; the outbox pattern itself is explained in [Spring data and messaging](07-spring-data-and-messaging.md#15-the-transactional-outbox-pattern).

---

## 9. REST DSL

The REST DSL declares HTTP endpoints whose handlers are Camel routes. It sits on an HTTP server component: `platform-http` (recommended; uses the runtime's server, i.e. Spring MVC on Spring Boot, Vert.x on Quarkus), `servlet`, `netty-http`, or `undertow`.

```java
@Component
public class OrderRestRoutes extends RouteBuilder {

    @Override
    public void configure() {
        restConfiguration()
            .component("platform-http")
            .bindingMode(RestBindingMode.json)            // JSON <-> POJO/record automatically
            .dataFormatProperty("prettyPrint", "false")
            .contextPath("/integration")
            .apiContextPath("/api-doc")                   // OpenAPI document (needs camel-openapi-java)
            .apiProperty("api.title", "Orders integration API");

        rest("/orders")
            .post()
                .type(CreateOrderRequest.class)           // request body type for binding
                .outType(OrderResponse.class)
                .to("direct:create-order")
            .get("/{id}")
                .outType(OrderResponse.class)
                .to("direct:get-order");

        from("direct:create-order").routeId("rest-create-order")
            .bean("orderService", "place")                // CreateOrderRequest in, OrderResponse out
            .setHeader(Exchange.HTTP_RESPONSE_CODE, constant(201));

        from("direct:get-order").routeId("rest-get-order")
            .bean("orderService", "get(${header.id})");   // path params arrive as headers
    }
}
```

Contract-first is also supported: `rest().openApi().specification("orders-api.yaml")` generates the REST endpoints from an OpenAPI document and routes each `operationId` to `direct:<operationId>`.

Use the REST DSL when HTTP is one more entry point into integration routes. For a service whose main job is a REST API, Spring MVC controllers ([Spring web](06-spring-web-and-security.md)) give better validation, error handling and security integration; Camel routes can still be invoked from a controller with a `ProducerTemplate` (section 12).

---

## 10. Data formats and type conversion

### Data formats

A data format converts between a wire representation (bytes, text) and Java objects: `marshal()` = object to wire, `unmarshal()` = wire to object.

| Format | Module | DSL |
|---|---|---|
| JSON (Jackson) | `camel-jackson` | `.marshal().json()`, `.unmarshal().json(JsonLibrary.Jackson, Order.class)` |
| XML (JAXB) | `camel-jaxb` | `.marshal().jaxb()`, `.unmarshal().jaxb("com.example.orders.xml")` |
| JSON/XML (Jackson XML) | `camel-jacksonxml` | `.unmarshal().jacksonXml(Order.class)` |
| CSV (Commons CSV) | `camel-csv` | `.unmarshal().csv()` -> `List<List<String>>` |
| CSV / fixed-length to POJOs | `camel-bindy` | `.unmarshal().bindy(BindyType.Csv, OrderLine.class)` |
| Avro, Protobuf | `camel-avro`, `camel-protobuf` | `.marshal().avro()`, `.unmarshal().protobuf(...)` |
| Base64, GZip, Zip | `camel-base64`, core, `camel-zipfile` | `.marshal().base64()`, `.marshal().gzipDeflater()` |

```java
// Reusable, configured data format
JacksonDataFormat orderJson = new JacksonDataFormat(OrderPlaced.class);
orderJson.disableFeature(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);   // tolerate new fields

from("kafka:orders.placed").routeId("typed-intake")
    .unmarshal(orderJson)
    .to("direct:route-by-value");
```

On Spring Boot, `camel-jackson` can reuse the application's `ObjectMapper` (so Java time and naming settings match) via `camel.dataformat.jackson.auto-discover-object-mapper=true`. `camel-jackson` uses Jackson 2, while Spring Boot 4 defaults to Jackson 3, so the two mappers differ. Since Camel 4.19 there is a Jackson 3 data format, `camel-jackson3` (Spring Boot starter `camel-jackson3-starter`, plus `camel-jackson3xml`, `camel-jackson3-avro`, `camel-jackson3-protobuf`). It keeps the same DSL (`.marshal().jackson()`, `.json(JsonLibrary.Jackson, ...)`) but its `JacksonDataFormat` lives in `org.apache.camel.component.jackson3`, and Jackson types such as `DeserializationFeature` come from the Jackson 3 `tools.jackson.*` packages (the parse exception to catch is `tools.jackson.core.JacksonException` rather than `com.fasterxml.jackson.core.JsonProcessingException`). Pick `camel-jackson3` to share configuration with a Boot 4 application; the examples here use `camel-jackson` (Jackson 2).

### Bindy: CSV to records

```java
@CsvRecord(separator = ",", skipFirstLine = true)
public class OrderLine {
    @DataField(pos = 1) private String orderId;
    @DataField(pos = 2) private String sku;
    @DataField(pos = 3) private int quantity;
    @DataField(pos = 4, precision = 2) private BigDecimal unitPrice;
    // getters/setters: Bindy needs a mutable class, not a record
}

from("file:data/order-lines?include=.*\\.csv").routeId("order-lines")
    .unmarshal().bindy(BindyType.Csv, OrderLine.class)    // List<OrderLine>
    .split(body())
        .to("direct:import-line")
    .end();
```

### Type converters

Camel converts bodies on demand: `getBody(String.class)`, `convertBodyTo(...)`, and implicitly when a component or bean needs a specific type. Hundreds of converters are built in (`byte[]`, `String`, `InputStream`, `File`, `Document`, collections...). Add your own:

```java
@Converter(generateLoader = true)          // generates a fast loader at build time (needs camel-package-maven-plugin or similar)
public final class OrderConverters {

    private OrderConverters() {}

    @Converter
    public static OrderSummary toSummary(OrderPlaced event) {
        return new OrderSummary(event.orderId(), event.total());
    }
}
```

On Spring Boot, a simpler route is a `TypeConverters` bean or registering converters programmatically: `context.getTypeConverterRegistry().addTypeConverters(new OrderConverters())`.

### Streams are read once

Bodies from HTTP, files and some components are streams. Logging or reading them consumes them, and the next step sees an empty body. Either convert to `String`/`byte[]` early (`convertBodyTo(String.class)`) or enable stream caching (on by default in Camel 3+, controlled with `camel.main.stream-caching-enabled`), which buffers streams so they can be re-read.

---

## 11. Error handling

### How Camel handles a failure

When a step throws (or sets `exchange.setException`), the route's **error handler** takes over:

1. It decides whether to **redeliver**, and redelivers *the failing step* (not the whole route) according to the redelivery policy.
2. When redeliveries are exhausted, it applies the matching `onException` clause, if any, or the error handler's default action.
3. If the exception is **handled**, the exchange completes successfully from the consumer's point of view (file moved to `.done`, Kafka offset committed, JMS acknowledged). If **not handled**, the exception propagates back to the consumer, which reacts in its own way (file moved to `moveFailed`, JMS rollback and broker redelivery, Kafka behaviour per `breakOnFirstError`, HTTP 500).

| Error handler | Behaviour |
|---|---|
| `DefaultErrorHandler` (default) | No redelivery by default, logs the exception, propagates it to the consumer |
| `DeadLetterChannel` | Redelivers per policy, then sends the exchange to a dead letter endpoint and marks it handled |
| `NoErrorHandler` | Nothing; exception goes straight to the consumer |
| `TransactionErrorHandler` | Used automatically for `transacted()` routes; rolls back the transaction |

### Dead letter channel with redelivery

```java
@Component
public class OrderIntakeRoute extends RouteBuilder {

    @Override
    public void configure() {
        errorHandler(deadLetterChannel("kafka:orders.placed.dlq")
            .maximumRedeliveries(5)
            .redeliveryDelay(500)
            .useExponentialBackOff()
            .backOffMultiplier(2.0)
            .maximumRedeliveryDelay(30_000)
            .retryAttemptedLogLevel(LoggingLevel.WARN)   // log each retry
            .logExhausted(true)
            .useOriginalMessage());                      // send the message as it was received, not half-transformed

        from("kafka:orders.placed").routeId("order-intake")
            .unmarshal().json(JsonLibrary.Jackson, OrderPlaced.class)
            .to("direct:enrich-customer")
            .to("direct:route-by-value");
    }
}
```

The dead-lettered exchange carries the exception in the `CamelExceptionCaught` property; Camel also sets headers such as `CamelFailureEndpoint` and `CamelFailureRouteId`. Copy what the DLQ readers need into headers before the DLQ send (for example with `onPrepareFailure(processor)`):

```java
deadLetterChannel("kafka:orders.placed.dlq")
    .onPrepareFailure(exchange -> {
        Exception cause = exchange.getProperty(Exchange.EXCEPTION_CAUGHT, Exception.class);
        exchange.getMessage().setHeader("x-error-class", cause.getClass().getName());
        exchange.getMessage().setHeader("x-error-message", cause.getMessage());
        exchange.getMessage().setHeader("x-failed-route", exchange.getFromRouteId());
    });
```

### `onException`: per-exception policies

```java
@Override
public void configure() {
    // Bad input: no retry, reply/park immediately, mark handled
    onException(JsonProcessingException.class, ValidationException.class)
        .handled(true)
        .maximumRedeliveries(0)
        .log(LoggingLevel.WARN, "Rejected order ${header.orderId}: ${exception.message}")
        .to("kafka:orders.rejected");

    // Transient downstream errors: retry with back-off, then let the error handler's DLC take it
    onException(HttpOperationFailedException.class)
        .onWhen(simple("${exception.statusCode} >= 500"))
        .maximumRedeliveries(5)
        .redeliveryDelay(1_000)
        .useExponentialBackOff();

    onException(java.net.ConnectException.class, java.net.SocketTimeoutException.class)
        .maximumRedeliveries(10)
        .redeliveryDelay(2_000);

    from("kafka:orders.placed").routeId("order-intake")
        /* ... */;
}
```

| Setting | Meaning |
|---|---|
| `handled(true)` | Stop propagation; the exchange completes (the response/body is whatever the clause produced) |
| `continued(true)` | Ignore the exception and continue the route at the next step |
| Neither | After the clause's steps, the exception still propagates (the consumer sees a failure) |
| `onWhen(predicate)` | Clause applies only if the predicate matches |
| `useOriginalMessage()` | Steps in the clause see the original input |
| `onRedelivery(processor)` | Run before each redelivery attempt (refresh a token, log) |

Matching picks the clause whose exception type is closest in the hierarchy to the thrown exception (also checking causes), not the first declared.

### Scope: builder-level, route-level and route configurations

`errorHandler(...)` and `onException(...)` declared at the top of `configure()` apply to **all routes in that `RouteBuilder` only**. Routes in other builders do not see them, a frequent surprise. Options:

```java
// 1. Route-scoped clause (inside one route)
from("direct:reserve-stock").routeId("reserve-stock")
    .onException(HttpOperationFailedException.class).maximumRedeliveries(3).end()
    .to("http://inventory:8080/api/reservations");

// 2. Shared route configuration (Camel 3.12+), applied by ID or to all routes
@Component
class SharedErrorHandling extends RouteConfigurationBuilder {
    @Override
    public void configuration() {
        routeConfiguration("kafka-defaults")
            .onException(Exception.class)
                .maximumRedeliveries(3).redeliveryDelay(1_000)
                .handled(true)
                .to("log:errors?level=ERROR&showAll=true");
    }
}

from("kafka:orders.paid").routeId("paid-intake")
    .routeConfigurationId("kafka-defaults")
    .to("direct:invoice");
```

### `doTry` / `doCatch` / `doFinally`

Java-style local handling inside a route, without redelivery:

```java
from("direct:parse-order").routeId("parse-order")
    .doTry()
        .unmarshal().json(JsonLibrary.Jackson, OrderPlaced.class)
        .to("direct:route-by-value")
    .doCatch(JsonProcessingException.class)
        .setHeader("reason", simple("${exception.message}"))
        .to("file:data/orders-in/.invalid")
    .doFinally()
        .to("log:parse-order?level=DEBUG")
    .end();
```

### Completion callbacks

```java
from("file:data/orders-in").routeId("file-intake")
    .onCompletion().onFailureOnly()
        .to("direct:notify-ops")                    // runs after the exchange fails, in a separate thread
    .end()
    .to("direct:parse-order");
```

### Transactions

```java
from("jms:queue:orders.manual-review?transacted=true")   // JMS receive in a transaction
    .routeId("manual-review-tx")
    .transacted()                                        // uses the PlatformTransactionManager bean
    .to("sql:insert into reviews(order_id) values (:#${header.orderId})")
    .to("jms:queue:reviews.created");
```

With a single resource (one database or one JMS broker) this is a normal local transaction. Spanning JMS *and* a database atomically requires XA (JTA transaction manager such as Narayana) or a best-effort pattern; most teams prefer idempotent consumers plus at-least-once delivery. Kafka endpoints do not participate in Spring transactions.

### Choosing a strategy

| Failure | Handling |
|---|---|
| Invalid payload, validation error | `onException(...).handled(true)` to a reject topic/queue; no retries |
| Downstream 5xx, timeouts | Redelivery with exponential back-off, then dead letter |
| Downstream 4xx | Usually a bug or bad data; dead letter immediately |
| Consumer-level semantics matter (JMS redelivery counts, Kafka ordering) | Leave unhandled and let the broker/consumer retry, with `breakOnFirstError` for Kafka |
| Downstream outage for minutes | Circuit breaker + dead letter, and an operational way to replay |

---

## 12. Camel with Spring Boot

### What the starter does

`camel-spring-boot-starter` creates a `CamelContext` bound to the Spring lifecycle, registers every `RouteBuilder` (and `RouteConfigurationBuilder`) bean, uses the Spring `ApplicationContext` as Camel's registry (so `#beanName` and `.bean("beanName")` resolve Spring beans), exposes `ProducerTemplate`, `FluentProducerTemplate` and `ConsumerTemplate` beans, and binds `camel.*` properties. Each component starter adds `camel.component.<name>.*` properties with IDE completion. Components autowire single beans of the types they need (a `DataSource` for `sql`, a `ConnectionFactory` for `jms`), so most wiring is implicit.

### Configuration

```yaml
# application.yml
camel:
  main:
    name: orders-integration
    routes-include-pattern: classpath:camel/*.yaml     # also load YAML routes (needs camel-yaml-dsl-starter)
    shutdown-timeout: 30                               # seconds to drain in-flight exchanges
    stream-caching-enabled: true
    use-breadcrumb: true                               # propagate a breadcrumb id header for log correlation
  component:
    kafka:
      brokers: ${KAFKA_BOOTSTRAP:localhost:9092}
      group-id: camel-orders
    http:
      connect-timeout: 2000
      response-timeout: 5000
  dataformat:
    jackson:
      auto-discover-object-mapper: true

orders:
  review-threshold: 1000
  intake:
    enabled: true
```

Context-level options use the `camel.main.*` prefix, the same keys as Camel Main and Camel Quarkus. Older Camel Spring Boot releases used `camel.springboot.*` (for example `camel.springboot.name`); that prefix was deprecated during 4.x and removed in Camel 4.13, so rename such keys to `camel.main.*` when upgrading (the Camel Upgrade Recipes can rewrite them automatically).

Spring properties are available in routes as `{{...}}` placeholders:

```java
from("direct:route-by-value").routeId("route-by-value")
    .autoStartup("{{orders.intake.enabled}}")
    .choice()
        .when(simple("${body.total} >= {{orders.review-threshold}}")).to("direct:manual-review")
        .otherwise().to("direct:auto-approve")
    .end();
```

### Keeping the JVM alive

A Spring Boot app with a web server stays up on its own. A non-web integration app whose only work is Camel routes needs Camel to keep the main thread alive: set `camel.main.run-controller=true` (the older `camel.main.main-run-controller` spelling is deprecated, and `camel.springboot.main-run-controller` was removed in 4.13), or include a web server (`spring-boot-starter-webmvc` in Boot 4, `spring-boot-starter-web` in Boot 3).

### Calling routes from Spring code

```java
@Service
public class ReviewService {

    private final ProducerTemplate camel;

    public ReviewService(ProducerTemplate camel) { this.camel = camel; }

    public void requestReview(OrderPlaced event) {
        camel.sendBodyAndHeader("direct:manual-review", event, "orderId", event.orderId());   // InOnly
    }

    public CreditDecision checkCredit(UUID customerId) {
        return camel.requestBody("direct:credit-check", customerId, CreditDecision.class);     // InOut
    }
}
```

`ProducerTemplate` is thread-safe and should be injected, not created per call (each creation allocates a producer cache). `FluentProducerTemplate` offers `fluentTemplate.to("direct:x").withHeader("k", v).withBody(b).request(Type.class)`.

### Spring beans in routes

```java
@Component
public class ApprovalRoutes extends RouteBuilder {

    private final ApprovalPolicy policy;          // constructor injection works in RouteBuilder beans

    public ApprovalRoutes(ApprovalPolicy policy) { this.policy = policy; }

    @Override
    public void configure() {
        from("direct:auto-approve").routeId("auto-approve")
            .filter(method(policy, "canAutoApprove"))
                .bean(policy, "approve")
                .to("kafka:orders.approved")
            .end();
    }
}
```

### Actuator, health and observability

| Concern | How |
|---|---|
| Health | Camel contributes health checks (context, routes, consumers such as Kafka) to `/actuator/health` when Actuator is present; configure with `camel.health.*` |
| Route management | Camel's actuator endpoint (`camelroutes`) lists routes and their state; expose it with `management.endpoints.web.exposure.include` |
| Metrics | `camel-micrometer-starter` publishes route and exchange metrics to Micrometer (and on to Prometheus) |
| Tracing | `camel-observation-starter` (Micrometer Observation) or `camel-opentelemetry-starter` create spans per route/endpoint and propagate context through Kafka/JMS/HTTP headers |
| Logging correlation | The `camel-mdc` component (`camel.mdc.enabled=true`) adds `camel.exchangeId`, `camel.routeId` and similar keys to log lines; the older `camel.main.use-mdc-logging=true` still works but is deprecated since Camel 4.19 |
| Developer console | `camel-console-starter` adds a dev console with route statistics (also used by Camel JBang) |

Metrics, tracing and correlated logs across services are covered in [Microservices](09-microservices-spring-cloud.md).

### Threading and virtual threads

Consumers own their threads (Kafka `consumersCount`, JMS `concurrentConsumers`, file polling thread), and EIPs with `parallelProcessing()` use thread pools from Camel's `ExecutorServiceManager` (configure with `threadPoolProfile`s). Camel 4 can use virtual threads for its thread pools on Java 21+ when the JVM system property `camel.threads.virtual.enabled` is `true` (`-Dcamel.threads.virtual.enabled=true`; Camel Main also accepts `camel.main.virtual-threads-enabled=true`). See [Concurrency and JVM](02-concurrency-and-jvm.md) for virtual threads themselves.

### Graceful shutdown

On shutdown Camel stops consumers first, then waits up to `shutdown-timeout` for in-flight exchanges to complete before forcing the rest. Align it with Kubernetes `terminationGracePeriodSeconds` and Spring Boot's `server.shutdown=graceful` ([Spring core and Boot](05-spring-core-and-boot.md)).

---

## 13. Putting it together: the orders integration

A dedicated `orders-integration` Spring Boot application consumes `OrderPlaced` events published by the orders service (via its outbox), enriches them with customer data, routes high-value orders to manual review, approves the rest, fans out notifications, and writes a daily CSV export for finance.

```
 kafka:orders.placed
        |
   [order-intake] -- invalid JSON --> kafka:orders.rejected
        |  idempotent on orderId
        v
 [enrich-customer] -- HTTP GET customers service (retry, circuit breaker)
        |
 [route-by-value] -- total >= threshold --> jms:queue:orders.manual-review
        |
        +-- otherwise --> [auto-approve] --> kafka:orders.approved
                                   |
                                   +--wireTap--> seda:audit --> sql insert
 timer (cron 02:00) --> [finance-export] --> sql select --> csv --> file:exports
```

```java
package com.example.orders.integration;

import java.math.BigDecimal;

import javax.sql.DataSource;      // JDBC's DataSource is still javax.sql; it is part of the JDK, not Jakarta EE

import org.apache.camel.Exchange;
import org.apache.camel.LoggingLevel;
import org.apache.camel.builder.RouteBuilder;
import org.apache.camel.component.kafka.KafkaConstants;
import org.apache.camel.model.dataformat.JsonLibrary;
import org.apache.camel.processor.idempotent.jdbc.JdbcMessageIdRepository;
import org.springframework.stereotype.Component;

import com.example.orders.events.OrderPlaced;

@Component
public class OrderIntegrationRoutes extends RouteBuilder {

    private final DataSource dataSource;

    public OrderIntegrationRoutes(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    @Override
    public void configure() {
        // ---------- Error handling for all routes in this builder
        errorHandler(deadLetterChannel("kafka:orders.placed.dlq")
            .useOriginalMessage()
            .maximumRedeliveries(3)
            .redeliveryDelay(1_000)
            .useExponentialBackOff()
            .retryAttemptedLogLevel(LoggingLevel.WARN));

        onException(com.fasterxml.jackson.core.JsonProcessingException.class)
            .handled(true)
            .maximumRedeliveries(0)
            .useOriginalMessage()
            .log(LoggingLevel.WARN, "Invalid OrderPlaced payload: ${exception.message}")
            .to("kafka:orders.rejected");

        // ---------- Intake
        from("kafka:orders.placed?groupId=orders-integration&breakOnFirstError=true")
            .routeId("order-intake")
            .unmarshal().json(JsonLibrary.Jackson, OrderPlaced.class)
            .setHeader("orderId", simple("${body.orderId}"))
            .idempotentConsumer(header("orderId"), new JdbcMessageIdRepository(dataSource, "order-intake"))
                .to("direct:enrich-customer")
                .to("direct:route-by-value")
            .end();

        // ---------- Enrichment with resilience
        from("direct:enrich-customer").routeId("enrich-customer")
            .circuitBreaker()
                .resilience4jConfiguration().timeoutEnabled(true).timeoutDuration(2_000).end()
                .bean("orderEnricher", "enrich")          // RestClient call inside; returns EnrichedOrder
            .onFallback()
                .bean("orderEnricher", "withUnknownCustomer")
            .end();

        // ---------- Routing
        from("direct:route-by-value").routeId("route-by-value")
            .choice()
                .when(simple("${body.order.total} >= {{orders.review-threshold:1000}}"))
                    .setHeader("reviewReason", constant("HIGH_VALUE"))
                    .marshal().json()
                    .to("jms:queue:orders.manual-review")
                .otherwise()
                    .to("direct:auto-approve")
            .end();

        from("direct:auto-approve").routeId("auto-approve")
            .wireTap("seda:audit")
            .setHeader(KafkaConstants.KEY, header("orderId"))
            .marshal().json()
            .to("kafka:orders.approved");

        from("seda:audit?concurrentConsumers=2").routeId("audit")
            .marshal().json()
            .convertBodyTo(String.class)
            .to("sql:insert into integration_audit(order_id, payload, created_at) "
                + "values (:#${header.orderId}, :#${body}, now())");

        // ---------- Nightly export (every instance would fire: run with a single replica or camel-master)
        from("cron:finance-export?schedule=0 0 2 * * ?").routeId("finance-export")
            .to("sql:select id, customer_id, total, status from orders "
                + "where created_at >= current_date - 1 and created_at < current_date")
            .marshal().csv()
            .setHeader(Exchange.FILE_NAME, simple("orders-${date:now-24h:yyyyMMdd}.csv"))
            .to("file:{{orders.export-dir:data/exports}}");
    }
}
```

Design notes:

- Each step is its own `direct:` route with a stable `routeId`: readable, and each can be tested in isolation with AdviceWith.
- `useOriginalMessage()` sends the raw Kafka payload to the DLQ, so it can be replayed onto `orders.placed` unchanged.
- The idempotent repository is in the same database as the audit table; it guards against Kafka redelivery after rebalances.
- The export reads the orders database directly only because it is a read-only reporting concern in this example; in a stricter service-ownership model it would call an orders API or consume events instead.

---

## 14. Testing routes

General test tooling (JUnit Jupiter, AssertJ, Testcontainers) is covered in [Testing, logging and libraries](04-testing-logging-libraries.md). Camel adds mock endpoints, route advice, and notification helpers.

### Mock endpoints

A `MockEndpoint` records what it receives and checks expectations:

```java
MockEndpoint approved = getMockEndpoint("mock:approved");
approved.expectedMessageCount(1);
approved.expectedHeaderReceived("orderId", orderId.toString());
approved.message(0).body().isInstanceOf(String.class);
approved.expectedBodiesReceived(expectedJson);               // exact bodies, in order
// ... send messages ...
approved.assertIsSatisfied();                                // waits up to the default timeout (10 s)
MockEndpoint.assertIsSatisfied(context);                     // all mocks in the context
```

### Plain JUnit with `CamelTestSupport`

`camel-test-junit6` (or `camel-test-junit5`) provides `CamelTestSupport`, which starts a fresh `CamelContext` per test class with the routes you return:

```java
class RouteByValueTest extends CamelTestSupport {

    @Override
    protected RoutesBuilder createRouteBuilder() {
        return new RouteBuilder() {
            @Override
            public void configure() {
                from("direct:route-by-value").routeId("route-by-value")
                    .choice()
                        .when(simple("${body.total} >= 1000")).to("mock:review")
                        .otherwise().to("mock:approve")
                    .end();
            }
        };
    }

    @Test
    void highValueOrdersGoToReview() throws Exception {
        getMockEndpoint("mock:review").expectedMessageCount(1);
        getMockEndpoint("mock:approve").expectedMessageCount(0);

        template.sendBody("direct:route-by-value", order(new BigDecimal("2500.00")));

        MockEndpoint.assertIsSatisfied(context);
    }

    private static OrderPlaced order(BigDecimal total) {
        return new OrderPlaced(UUID.randomUUID(), UUID.randomUUID(), total, Instant.now());
    }
}
```

`template` (a `ProducerTemplate`) and `context` are provided by the base class. Hard-coding `mock:` endpoints in production routes is a smell; for real routes use AdviceWith to swap endpoints instead (below).

`context()` and `template()` accessors are also available. Since Camel 4.7 the old flag overrides on `CamelTestSupport` (`isUseAdviceWith()`, `isMockEndpoints()`, `useJmx()` and similar) are deprecated; since 4.9 test behaviour is configured by overriding `configureTest(TestExecutionConfiguration)` and context behaviour by overriding `configureContext(CamelContextConfiguration)`, as in the next example. The deprecated overrides still work in 4.22.

### AdviceWith: changing a real route for a test

AdviceWith rewrites a route before it starts: replace the consumer, mock or intercept producers, and weave in or remove steps.

```java
class OrderIntakeAdviceTest extends CamelTestSupport {

    @Override
    public void configureTest(TestExecutionConfiguration testExecutionConfiguration) {
        super.configureTest(testExecutionConfiguration);
        testExecutionConfiguration.withUseAdviceWith(true);   // context is not started automatically
    }

    @Override
    protected RoutesBuilder createRouteBuilder() {
        return new OrderIntakeRoute();                 // the production route class from section 4
    }

    @Test
    void validOrderIsForwarded() throws Exception {
        AdviceWith.adviceWith(context, "order-intake", a -> {
            a.replaceFromWith("direct:intake");                      // no Kafka consumer in the test
            a.mockEndpointsAndSkip("direct:route-by-value", "kafka:*");  // capture, do not call real endpoints
            a.weaveAddFirst().to("log:test-input?level=DEBUG");          // weave in an extra step
        });
        context.start();

        MockEndpoint next = getMockEndpoint("mock:direct:route-by-value");
        next.expectedMessageCount(1);
        next.expectedHeaderReceived("orderId", "7f9c4b1e-0000-0000-0000-000000000001");

        template.sendBody("direct:intake", """
            {"orderId":"7f9c4b1e-0000-0000-0000-000000000001",
             "customerId":"0b7e2a10-0000-0000-0000-000000000002",
             "total":120.00,"occurredAt":"2026-12-01T10:00:00Z"}
            """);

        next.assertIsSatisfied();
    }
}
```

| AdviceWith operation | Effect |
|---|---|
| `replaceFromWith(uri)` | Swap the route's consumer (Kafka, file, timer) for `direct:` |
| `mockEndpoints(patterns...)` | Send to `mock:<uri>` *and* the real endpoint |
| `mockEndpointsAndSkip(patterns...)` | Send to `mock:<uri>` *instead of* the real endpoint |
| `interceptSendToEndpoint(uri).skipSendToOriginalEndpoint().to(...)` | Fine-grained interception |
| `weaveById(id)` / `weaveByToUri(uri)` / `weaveByType(Type.class)` | Select steps; then `.replace()`, `.remove()`, `.before()`, `.after()` |
| `weaveAddFirst()` / `weaveAddLast()` | Add steps at the start/end of the route |

Give important steps IDs (`.to("http://...").id("call-inventory")`) so tests can weave them reliably.

### Spring Boot tests

`camel-test-spring-junit6` integrates with `@SpringBootTest`:

```java
@CamelSpringBootTest
@SpringBootTest(properties = {
    "camel.component.kafka.brokers=localhost:0",          // never reached: Kafka endpoints are mocked
    "orders.review-threshold=1000"
})
@UseAdviceWith                                          // do not start CamelContext until advised
@MockEndpointsAndSkip("(kafka|jms):.*")                 // regex: every Kafka/JMS producer becomes mock:...
class OrderIntegrationRoutesTest {

    @Autowired CamelContext context;
    @Autowired ProducerTemplate producer;

    @EndpointInject("mock:jms:queue:orders.manual-review")
    MockEndpoint manualReview;

    @EndpointInject("mock:kafka:orders.approved")
    MockEndpoint approved;

    @MockitoBean OrderEnricher orderEnricher;           // Spring Framework 6.2+/7 replacement for @MockBean

    @Test
    void highValueOrderGoesToManualReview() throws Exception {
        AdviceWith.adviceWith(context, "order-intake", a -> a.replaceFromWith("direct:intake"));
        context.start();

        OrderPlaced event = new OrderPlaced(UUID.randomUUID(), UUID.randomUUID(),
            new BigDecimal("5000.00"), Instant.now());
        when(orderEnricher.enrich(any(), any())).thenReturn(new EnrichedOrder(event, "GOLD", "a@example.com"));

        manualReview.expectedMessageCount(1);
        approved.expectedMessageCount(0);

        producer.sendBody("direct:intake", toJson(event));

        MockEndpoint.assertIsSatisfied(context);
    }
}
```

Production routes that use a `DataSource` (the idempotent repository above) still need one in tests: run PostgreSQL with Testcontainers and `@ServiceConnection` as shown in [Spring data and messaging](07-spring-data-and-messaging.md#10-testing-the-data-layer).

### Waiting for asynchronous routes: `NotifyBuilder`

When a test triggers a route indirectly (drop a file, publish to a real Kafka container), wait for the route to finish rather than sleeping:

```java
NotifyBuilder done = new NotifyBuilder(context)
    .fromRoute("file-intake")
    .whenDone(1)
    .create();

Files.writeString(inbox.resolve("order-1.json"), json);

assertThat(done.matches(10, TimeUnit.SECONDS)).isTrue();
assertThat(inbox.resolve(".done")).isDirectoryContaining(p -> p.getFileName().toString().equals("order-1.json"));
```

`whenCompleted(n)` counts only successful exchanges, `whenFailed(n)` failures, `whenDone(n)` both.

### Integration tests with real brokers

For end-to-end confidence, run Kafka (and the database) in Testcontainers, point `camel.component.kafka.brokers` at the container with `@DynamicPropertySource`, publish a real record, and assert on the output topic or a mock endpoint. Keep these few; most route logic is best tested with AdviceWith and mocks.

### Testing checklist

| What | How |
|---|---|
| Routing decisions | `CamelTestSupport` or Spring test + mocks |
| Transformations / beans | Plain unit tests of the bean classes |
| Error handling and DLQ | AdviceWith: `weaveById(...).replace().throwException(new IOException())`, assert on `mock:` DLQ |
| Redelivery counts | Mock endpoint `whenAnyExchangeReceived(e -> { throw ... })`, then check `CamelRedeliveryCounter` header |
| File consumers | `@TempDir` + `NotifyBuilder` |
| Real broker semantics | Testcontainers, sparingly |

---

## 15. Camel JBang

Camel JBang is a command-line tool that runs Camel routes (YAML, Java, XML) without a build file, with hot reload, then exports them to a real Maven/Gradle project. It is the fastest way to try a component, prototype an integration, or debug a running route.

### Install

[JBang](https://www.jbang.dev/) runs Java scripts with dependencies resolved on the fly; Camel publishes a JBang app on top of it:

```bash
# Install JBang (one of several options), then the camel CLI
curl -Ls https://sh.jbang.dev | bash -s - app setup
jbang app install camel@apache/camel

camel --version
# Pin a Camel version for a run
camel run hello.camel.yaml --camel-version=4.22.3
```

### Create and run routes

```bash
camel init hello.camel.yaml          # scaffold a YAML route (timer -> log)
camel init OrderRoute.java           # scaffold a Java DSL RouteBuilder
camel run hello.camel.yaml           # dependencies are resolved from the components used
camel run * --dev                    # run all files in the folder; reload on save
camel run order-intake.camel.yaml application.properties   # properties next to routes are picked up
```

```java
// OrderRoute.java: runnable as-is with `camel run OrderRoute.java`
import org.apache.camel.builder.RouteBuilder;

public class OrderRoute extends RouteBuilder {
    @Override
    public void configure() {
        from("kafka:orders.placed?brokers=localhost:9092&groupId=jbang-test&autoOffsetReset=earliest")
            .log("Got ${body}");
    }
}
```

### Inspect and manage running integrations

| Command | Shows / does |
|---|---|
| `camel ps` | Running Camel integrations on this machine |
| `camel get` / `camel get route` | Overview, or per-route state, throughput and failures |
| `camel log` | Tail logs of running integrations |
| `camel trace` | Show message tracing (enable with `--trace` on `run` or `camel.main.tracing`) |
| `camel cmd stop-route --id=order-intake` | Control routes at runtime |
| `camel stop` | Stop running integrations |
| `camel doc kafka` | Print a component's documentation and options |
| `camel catalog component` | List components; `--filter` to search |
| `camel dependency list` | Dependencies the routes need |

`camel infra run <service>` starts local infrastructure for development (for example `camel infra run kafka`), using Camel's Testcontainers-based test-infra; `camel infra list` shows the available services, and `camel infra ps`, `camel infra stop <service>` and `camel infra log <service>` manage them. See "Dev Services" in the Camel JBang docs.

### Export to a project

When the prototype works, export it to a Spring Boot, Quarkus or Camel Main project:

```bash
camel export --runtime=spring-boot --gav=com.example:orders-integration:1.0.0 --directory=../orders-integration
camel export --runtime=quarkus     --gav=com.example:orders-integration:1.0.0 --directory=../orders-integration-q
```

The export generates the build file with the right starters/extensions and copies routes and properties. Review it: rename packages, add tests, and move secrets out of properties before committing.

---

## 16. Legacy you will still see

### Camel 2.x / 3.x APIs

| Legacy | Current (Camel 4) |
|---|---|
| `exchange.getIn()` / `exchange.getOut()` with separate in/out messages | `exchange.getMessage()`; `getOut()` was deprecated in 3.x and removed in 4 |
| `camel-http4`, `camel-jetty9`, `camel-kafka` 2.x options | `camel-http`, `camel-jetty`; Kafka options renamed in 3.x |
| `fromF("file:%s", dir)` / `toF(...)` | Still available; prefer `{{placeholders}}` or `toD` |
| `rest().post().route()...endRest()` | `rest().post().to("direct:x")` with a separate route (inline route definitions removed in 3.x/4) |
| `RouteDefinition.adviceWith(context, new AdviceWithRouteBuilder() {...})` | `AdviceWith.adviceWith(context, "routeId", a -> {...})` |
| `javax.*` (JMS, servlet, JAXB) | `jakarta.*` since Camel 4 |
| `CamelSpringBootRunner` / `@RunWith(CamelSpringRunner.class)` with JUnit 4 (`camel-test`, `camel-test-spring`) | `@CamelSpringBootTest` with JUnit Jupiter (`camel-test-junit5`/`-junit6`, `camel-test-spring-junit5`/`-junit6`) |
| `camel-hystrix` circuit breaker | `camel-resilience4j` (or `camel-microprofile-fault-tolerance`) |
| `.throttle(n)` as n concurrent requests (Camel 4.3 only) | Since 4.4: `.throttle(n)` is n per period again (total-requests mode, the default); `concurrentRequestsMode()` for in-flight limiting |

### Spring XML and Blueprint DSLs

```xml
<!-- Spring XML DSL: routes inside a Spring XML application context -->
<camelContext xmlns="http://camel.apache.org/schema/spring">
    <route id="order-intake">
        <from uri="jms:queue:orders"/>
        <choice>
            <when>
                <simple>${body.total} &gt; 1000</simple>
                <to uri="jms:queue:review"/>
            </when>
            <otherwise>
                <to uri="jms:queue:approved"/>
            </otherwise>
        </choice>
    </route>
</camelContext>
```

Common in Fuse/ServiceMix-era code; OSGi Blueprint (`<blueprint>` files in Karaf) was removed from Camel 4's core distribution. The XML elements map one-to-one to Java DSL methods, so migration is mechanical: an XML `<route>` becomes a `from(...)` chain. Camel 4 still supports an XML DSL (`camel-xml-io-dsl`) for route files without Spring.

### Red Hat Fuse and ESB containers

Integrations deployed as OSGi bundles into Apache Karaf / ServiceMix, or into JBoss Fuse, typically on Camel 2.x. Modern equivalents are Spring Boot or Quarkus applications in containers, and Camel K on Kubernetes.

---

## 17. Best practices

1. **Give every route a `routeId`** and important steps an `id`; logs, metrics and tests depend on them.
2. **Keep routes small** and compose them with `direct:`; one route per concern.
3. **Put business logic in beans**, not in long inline lambdas; routes describe the flow.
4. **Configure components once** (`camel.component.*`) and keep URIs short; use `{{placeholders}}` for environment-specific values.
5. **Decide error handling explicitly** per route: what is retried, what is dead-lettered, what is rejected, and whether the consumer should see the failure.
6. **Use `useOriginalMessage()`** for dead letters you may want to replay.
7. **Use durable repositories** for idempotent consumers and aggregators that must survive restarts.
8. **Prefer brokers over `seda`** for anything that must not be lost.
9. **Stream large inputs** (`split().streaming()`, file read locks) instead of loading them into memory.
10. **Remove inbound transport headers** (`removeHeaders("CamelHttp*")`) before calling another endpoint of the same type.
11. **Test routes with AdviceWith and mocks**, and keep a few end-to-end tests with Testcontainers.
12. **Expose health and metrics** via Actuator and Micrometer; trace with Micrometer Observation or OpenTelemetry.
13. **Pin Camel and Spring Boot versions together** using the Camel Spring Boot BOM, and upgrade along LTS lines.
14. **Prototype with Camel JBang**, then export and add tests.

---

## 18. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Missing `.end()` after `choice`/`split`/`multicast` | Steps intended to run after the block run inside the last branch or for each split part | Close blocks with `.end()` (`.endChoice()` inside `when` branches) |
| `onException` declared in one `RouteBuilder`, expected to apply to routes in another | Exceptions not handled as configured | Route-level `onException`, or a shared `RouteConfigurationBuilder` + `routeConfigurationId` |
| `handled(true)` forgotten | Error still propagates after the clause; file moved to error folder, HTTP 500 | Add `handled(true)` (or `continued(true)`) deliberately |
| Expecting redelivery to restart the route | Retries only repeat the failing step | Move the retried unit into its own route, or retry at the consumer |
| Using `to` with a Simple expression in the URI | Literal `${header.x}` in the URI, or "endpoint not found" | `toD(...)` for dynamic URIs |
| `toD` with high-cardinality URIs | Memory growth; thousands of cached endpoints | Keep variable parts in headers (`Exchange.HTTP_PATH`, `CamelFileName`); set `cacheSize` |
| Inbound HTTP headers leak into an outbound HTTP call | Request sent to the wrong path or host | `removeHeaders("CamelHttp*")` or `bridgeEndpoint=true` |
| Stream body read twice (logging then processing) | Empty body in later steps | Stream caching, or `convertBodyTo(String.class)` early |
| In-memory aggregation/idempotent repository | Lost groups or duplicates after a restart | `JdbcAggregationRepository`, `JdbcMessageIdRepository` or another durable store |
| `seda` for important messages | Messages lost on crash or shutdown | Use a broker; or `waitForTaskToComplete`/graceful shutdown for non-critical work |
| Kafka consumer without `breakOnFirstError` and without a DLC | Failed records silently skipped | `breakOnFirstError=true`, or a dead letter channel |
| Splitting a large file without `.streaming()` | `OutOfMemoryError` | `split(...).streaming()` with a tokenizer |
| Timer/cron route on every replica | Job runs N times | Single replica, `camel-master` leader election, or an external scheduler |
| Misspelt URI option | Startup failure: `ResolveEndpointFailedException ... parameters that couldn't be set` | Check the component docs (`camel doc <component>`) |
| Camel and Spring Boot versions not aligned | Startup failures, `NoSuchMethodError`, missing auto-configuration | Use the Camel Spring Boot BOM matching your Boot line |
| Non-web Spring Boot Camel app exits immediately | Context starts and the JVM ends | Enable the main run controller, or include the web starter |
| Production routes hard-code `mock:` endpoints | Test concerns in production code | AdviceWith / `@MockEndpointsAndSkip` |
| `Thread.sleep` in route tests | Flaky tests | `MockEndpoint.assertIsSatisfied`, `NotifyBuilder` |

---

## 19. Cheat sheet

```java
// ---- Route skeleton
@Component
class MyRoutes extends RouteBuilder {
    @Override public void configure() {
        errorHandler(deadLetterChannel("kafka:orders.dlq").useOriginalMessage()
            .maximumRedeliveries(3).redeliveryDelay(1000).useExponentialBackOff());
        onException(ValidationException.class).handled(true).maximumRedeliveries(0).to("kafka:orders.rejected");

        from("kafka:orders.placed?groupId=g&breakOnFirstError=true").routeId("intake")
            .unmarshal().json(JsonLibrary.Jackson, OrderPlaced.class)
            .setHeader("orderId", simple("${body.orderId}"))
            .idempotentConsumer(header("orderId"), new JdbcMessageIdRepository(ds, "intake"))
                .bean("orderEnricher", "enrich")
                .choice()
                    .when(simple("${body.total} >= {{threshold}}")).to("jms:queue:review")
                    .otherwise().to("direct:approve")
                .end()
            .end();
    }
}

// ---- EIPs
.filter(simple("${header.country} == 'IT'")).to("x").end()
.split(body().tokenize("\n")).streaming().to("x").end()
.aggregate(header("customerId"), AggregationStrategies.groupedBody()).completionSize(50).completionTimeout(60000).to("x")
.enrich().simple("http://svc/api/${header.id}").aggregationStrategy(strategy).end()
.multicast().parallelProcessing().to("a", "b").end()
.recipientList(header("destinations")).delimiter(",")
.wireTap("seda:audit")
.toD("http://inventory/api/stock/${header.sku}")
.circuitBreaker().to("http://x").onFallback().setBody(constant("fallback")).end()

// ---- Calling routes from Spring
producerTemplate.sendBody("direct:x", body);                       // InOnly
Result r = producerTemplate.requestBody("direct:y", body, Result.class);  // InOut

// ---- Test
AdviceWith.adviceWith(context, "intake", a -> {
    a.replaceFromWith("direct:in");
    a.mockEndpointsAndSkip("kafka:*", "jms:*");
    a.weaveById("call-inventory").replace().setBody(constant("{}"));
});
context.start();
getMockEndpoint("mock:jms:queue:review").expectedMessageCount(1);
template.sendBody("direct:in", json);
MockEndpoint.assertIsSatisfied(context);
```

```bash
camel init route.camel.yaml && camel run route.camel.yaml --dev
camel ps; camel get route; camel log
camel export --runtime=spring-boot --gav=com.example:orders-integration:1.0.0 --directory=out
```

| Task | Tool |
|---|---|
| Periodic job | `timer:` / `scheduler:` / `cron:` (+ `master:` for single-run in a cluster) |
| Poll a directory | `file:dir?readLock=changed&move=.done&moveFailed=.error` |
| Consume/produce Kafka | `kafka:topic` + `camel.component.kafka.brokers` |
| JMS queue | `jms:queue:name` (ConnectionFactory autowired) |
| Run SQL | `sql:...` with `:#${header.x}` parameters |
| Call HTTP | `to("http://...")` / `toD(...)` |
| Expose HTTP | REST DSL on `platform-http` |
| JSON/CSV/XML | `marshal()`/`unmarshal()` with `json()`, `csv()`, `bindy()`, `jaxb()` |
| Route by content | `choice()` |
| Drop messages | `filter()` |
| One-to-many | `split()` (`.streaming()` for big inputs) |
| Many-to-one | `aggregate()` with a durable repository |
| Add external data | `enrich()` / `pollEnrich()` / bean call |
| Copy for auditing | `wireTap()` |
| Deduplicate | `idempotentConsumer()` with JDBC/Kafka repository |
| Retry + park | `deadLetterChannel(...)` + redelivery policy |
| Per-exception policy | `onException(...)` |
| Local try/catch | `doTry().doCatch().doFinally()` |
| Shared error config | `RouteConfigurationBuilder` + `routeConfigurationId` |
| Test a route | `CamelTestSupport` / `@CamelSpringBootTest` + AdviceWith + `MockEndpoint` |
| Wait for async completion in tests | `NotifyBuilder` |
| Prototype | Camel JBang `camel run --dev` |

---

## 20. Official references

- [Apache Camel documentation home](https://camel.apache.org/docs/)
- [Camel user manual](https://camel.apache.org/manual/)
- [Camel components reference](https://camel.apache.org/components/latest/)
- [Enterprise Integration Patterns in Camel](https://camel.apache.org/components/latest/eips/enterprise-integration-patterns.html)
- [Java DSL](https://camel.apache.org/manual/java-dsl.html)
- [YAML DSL](https://camel.apache.org/components/latest/others/yaml-dsl.html)
- [Simple language](https://camel.apache.org/components/latest/languages/simple-language.html)
- [Error handler](https://camel.apache.org/manual/error-handler.html)
- [Exception clause (onException)](https://camel.apache.org/manual/exception-clause.html)
- [REST DSL](https://camel.apache.org/manual/rest-dsl.html)
- [Route configuration](https://camel.apache.org/manual/route-configuration.html)
- [Testing](https://camel.apache.org/manual/testing.html)
- [AdviceWith](https://camel.apache.org/manual/advice-with.html)
- [Camel Spring Boot](https://camel.apache.org/camel-spring-boot/latest/)
- [Camel JBang](https://camel.apache.org/manual/camel-jbang.html)
- [Camel 3.x to 4.0 migration guide](https://camel.apache.org/manual/camel-4-migration-guide.html)
- [Camel 4.x upgrade guide](https://camel.apache.org/manual/camel-4x-upgrade-guide.html)
- [Camel releases and LTS schedule](https://camel.apache.org/download/)
