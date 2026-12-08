# Testing, Logging and Everyday Libraries

Almost every Java project, whatever framework it uses, ends up with the same supporting cast: **JUnit** to run tests, **AssertJ** to write readable assertions, **Mockito** to replace collaborators, **Testcontainers** to test against real databases and brokers, **SLF4J** with **Logback** or **Log4j2** for logging, **Jackson** for JSON, and often **Lombok** and **MapStruct** to cut boilerplate.
This guide covers each of them in enough depth to use them well: how they fit together, how to wire them into Maven and Gradle, idiomatic usage, and the traps that cost hours. Examples use the small orders service from the rest of the series (`com.example.orders`: `Order`, `OrderItem`, `OrderStatus`, `OrderService`, `OrderRepository`).

Versions are a snapshot as of December 2026: Java 25, JUnit 6 (the Jupiter API is the same one introduced in JUnit 5), AssertJ 3.27, Mockito 5, Testcontainers 2.0, SLF4J 2.0, Logback 1.6, Log4j 2.26, Jackson 2.23 and 3.3, Lombok 1.18, MapStruct 1.6. Version numbers in snippets were the latest stable releases on Maven Central in December 2026; look up the current release before copying them. Build-tool mechanics (BOMs, scopes, annotation processors) are in [Build tools](03-build-tools-maven-gradle.md); Spring's test slices, `@MockitoBean` and Boot logging configuration are in [Spring Core and Boot](05-spring-core-and-boot.md); web-layer tests are in [Spring Web and Security](06-spring-web-and-security.md); database tests with Testcontainers are in [Spring Data and Messaging](07-spring-data-and-messaging.md).

## Table of Contents

1. [The toolbox at a glance](#1-the-toolbox-at-a-glance)
2. [Setup: test dependencies in Maven and Gradle](#2-setup-test-dependencies-in-maven-and-gradle)
3. [JUnit Jupiter fundamentals](#3-junit-jupiter-fundamentals)
4. [Parameterized tests](#4-parameterized-tests)
5. [JUnit extensions and advanced features](#5-junit-extensions-and-advanced-features)
6. [AssertJ](#6-assertj)
7. [Mockito](#7-mockito)
8. [Test doubles: mock, fake or real?](#8-test-doubles-mock-fake-or-real)
9. [Testcontainers](#9-testcontainers)
10. [Structuring a test suite](#10-structuring-a-test-suite)
11. [Logging in Java: the landscape](#11-logging-in-java-the-landscape)
12. [SLF4J: the logging facade](#12-slf4j-the-logging-facade)
13. [Logback](#13-logback)
14. [Log4j2](#14-log4j2)
15. [MDC and contextual logging](#15-mdc-and-contextual-logging)
16. [Structured (JSON) logging](#16-structured-json-logging)
17. [Jackson](#17-jackson)
18. [Lombok](#18-lombok)
19. [MapStruct](#19-mapstruct)
20. [Legacy you will still see](#20-legacy-you-will-still-see)
21. [Best practices](#21-best-practices)
22. [Common pitfalls](#22-common-pitfalls)
23. [Cheat sheet](#23-cheat-sheet)
24. [Official references](#24-official-references)

---

## 1. The toolbox at a glance

| Concern | Default choice | Alternatives | Notes |
|---|---|---|---|
| Test runner / framework | **JUnit Jupiter** (JUnit 5/6) | TestNG, Spock (Groovy) | Jupiter is what Spring, Quarkus and Camel test support targets |
| Assertions | **AssertJ** | JUnit `Assertions`, Hamcrest, Truth | AssertJ is fluent and discoverable through IDE completion |
| Mocking | **Mockito** | EasyMock, MockK (Kotlin) | Mockito 5 can mock final classes and statics out of the box |
| Real dependencies in tests | **Testcontainers** | Embedded databases (H2), in-memory fakes | Test against the same database engine you run in production |
| HTTP stubbing | WireMock | MockWebServer (OkHttp), Spring `MockRestServiceServer` | For outbound HTTP calls |
| Async waiting | Awaitility | Hand-written polling | `await().atMost(...).until(...)`; never `Thread.sleep` |
| Architecture rules | ArchUnit | Modules / JPMS | Enforce layering in a unit test |
| Coverage | JaCoCo | IntelliJ coverage | Use as a signal, not a target |
| Logging API | **SLF4J** | `System.Logger`, Log4j API | Code against a facade, choose the backend at deploy time |
| Logging backend | **Logback** | Log4j2 | Logback is Spring Boot's default |
| JSON | **Jackson** | Gson, JSON-B (Yasson), Moshi | Jackson is the default in Spring Boot, Quarkus REST (optionally), Camel |
| Boilerplate reduction | Records (built in) | **Lombok** | Prefer records for immutable data; Lombok for the rest if your team accepts it |
| Object mapping | **MapStruct** | Hand-written mappers, ModelMapper | MapStruct generates plain Java at compile time; no reflection |

---

## 2. Setup: test dependencies in Maven and Gradle

Use BOMs so families of artifacts stay aligned (see [Build tools](03-build-tools-maven-gradle.md#8-maven-dependencymanagement-and-boms)). If you use Spring Boot, its BOM already manages JUnit, AssertJ, Mockito, Testcontainers, Jackson, Logback, Log4j2, SLF4J and Lombok versions; `spring-boot-starter-test` brings JUnit, AssertJ, Mockito, Hamcrest, JSONassert, JsonPath and Awaitility in one dependency. The setup below is for a plain Java project.

### Maven

```xml
<properties>
    <maven.compiler.release>25</maven.compiler.release>
    <junit.version>6.1.3</junit.version>
    <mockito.version>5.25.0</mockito.version>
    <assertj.version>3.27.7</assertj.version>
    <testcontainers.version>2.0.5</testcontainers.version>
    <!-- Default so that @{argLine} works even when nothing else sets it -->
    <argLine/>
</properties>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.junit</groupId>
            <artifactId>junit-bom</artifactId>
            <version>${junit.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        <dependency>
            <groupId>org.mockito</groupId>
            <artifactId>mockito-bom</artifactId>
            <version>${mockito.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        <dependency>
            <groupId>org.testcontainers</groupId>
            <artifactId>testcontainers-bom</artifactId>
            <version>${testcontainers.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <!-- Aggregator: API + params + engine -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.assertj</groupId>
        <artifactId>assertj-core</artifactId>
        <version>${assertj.version}</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-core</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-junit-jupiter</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>testcontainers-junit-jupiter</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>testcontainers-postgresql</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <!-- Exposes ${org.mockito:mockito-core:jar} (path of the jar) as a property -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-dependency-plugin</artifactId>
            <executions>
                <execution>
                    <goals><goal>properties</goal></goals>
                </execution>
            </executions>
        </plugin>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <configuration>
                <!-- Load Mockito as a Java agent instead of attaching it dynamically (JDK 21+) -->
                <argLine>@{argLine} -javaagent:${org.mockito:mockito-core:jar}</argLine>
            </configuration>
        </plugin>
    </plugins>
</build>
```

### Gradle (Kotlin DSL)

```toml
# gradle/libs.versions.toml (excerpt)
[versions]
junit = "6.1.3"
mockito = "5.25.0"
assertj = "3.27.7"
testcontainers = "2.0.5"

[libraries]
junit-bom = { module = "org.junit:junit-bom", version.ref = "junit" }
junit-jupiter = { module = "org.junit.jupiter:junit-jupiter" }
junit-platform-launcher = { module = "org.junit.platform:junit-platform-launcher" }
assertj-core = { module = "org.assertj:assertj-core", version.ref = "assertj" }
mockito-core = { module = "org.mockito:mockito-core", version.ref = "mockito" }
mockito-junit-jupiter = { module = "org.mockito:mockito-junit-jupiter", version.ref = "mockito" }
testcontainers-bom = { module = "org.testcontainers:testcontainers-bom", version.ref = "testcontainers" }
testcontainers-junit-jupiter = { module = "org.testcontainers:testcontainers-junit-jupiter" }
testcontainers-postgresql = { module = "org.testcontainers:testcontainers-postgresql" }
```

```kotlin
// build.gradle.kts
val mockitoAgent = configurations.create("mockitoAgent")

dependencies {
    testImplementation(platform(libs.junit.bom))
    testImplementation(libs.junit.jupiter)
    testRuntimeOnly(libs.junit.platform.launcher)     // required on Gradle 9

    testImplementation(libs.assertj.core)
    testImplementation(libs.mockito.core)
    testImplementation(libs.mockito.junit.jupiter)
    mockitoAgent(libs.mockito.core) { isTransitive = false }

    testImplementation(platform(libs.testcontainers.bom))
    testImplementation(libs.testcontainers.junit.jupiter)
    testImplementation(libs.testcontainers.postgresql)
}

tasks.test {
    useJUnitPlatform()
    jvmArgs("-javaagent:${mockitoAgent.asPath}")
}
```

### Why the Mockito agent setting

Mockito 5 uses the **inline mock maker** by default, which instruments classes through a Java agent (Byte Buddy). Historically it attached that agent dynamically at runtime. Since **JDK 21** (JEP 451) the JVM prints a warning when an agent is loaded dynamically, and a future JDK will disallow it by default. Declaring Mockito as a `-javaagent` at JVM startup, as above, removes the warning and is the setup Mockito's own documentation recommends. If you only see the warning and want a quick stopgap, `-XX:+EnableDynamicAgentLoading` silences it, but the agent approach is the durable fix.

### JUnit 5 vs JUnit 6

JUnit 6.0 (released in late 2025) keeps the **Jupiter programming model unchanged**: same `org.junit.jupiter.api` package, same annotations. The main differences you will notice:

| Topic | JUnit 5.x | JUnit 6.x |
|---|---|---|
| Version numbers | Platform 1.x, Jupiter 5.x, Vintage 5.x | One version for everything (6.x.y) |
| Java baseline | Java 8 | Java 17 |
| JUnit 4 support (Vintage engine) | Supported | Deprecated |
| Nullability | Undocumented | Annotated with JSpecify |

Coordinates (`org.junit.jupiter:junit-jupiter`, `org.junit:junit-bom`) are the same; you change only the BOM version. If you are on 5.x, everything in this guide applies except where marked. JUnit 6.0.0 was released on September 30, 2025; it also removed `junit-platform-runner` (the JUnit 4 `JUnitPlatform` runner), long-deprecated APIs and support for Surefire/Failsafe older than 3.0.0 (see the 6.0.0 release notes for the full list).

---

## 3. JUnit Jupiter fundamentals

### The domain under test

The examples test a small service from the orders domain:

```java
package com.example.orders;

public enum OrderStatus { NEW, PAID, SHIPPED, CANCELLED }

public record OrderItem(String sku, int quantity, BigDecimal unitPrice) {
    public OrderItem {
        if (quantity <= 0) throw new IllegalArgumentException("quantity must be positive");
    }
    public BigDecimal lineTotal() {
        return unitPrice.multiply(BigDecimal.valueOf(quantity));
    }
}

public record Order(UUID id, String customerId, OrderStatus status,
                    List<OrderItem> items, BigDecimal total, Instant createdAt) {

    public Order {
        items = List.copyOf(items);
    }

    public static Order create(String customerId, List<OrderItem> items, Clock clock) {
        var total = items.stream().map(OrderItem::lineTotal).reduce(BigDecimal.ZERO, BigDecimal::add);
        return new Order(UUID.randomUUID(), customerId, OrderStatus.NEW, items, total, clock.instant());
    }

    public Order cancel() {
        if (status == OrderStatus.SHIPPED) {
            throw new IllegalStateException("Cannot cancel shipped order " + id);
        }
        return new Order(id, customerId, OrderStatus.CANCELLED, items, total, createdAt);
    }
}

public interface OrderRepository {
    Optional<Order> findById(UUID id);
    Order save(Order order);
}

public record OrderPlaced(UUID orderId, String customerId, BigDecimal total) {}

public interface OrderEvents {
    void publish(OrderPlaced event);
}

public class OrderService {
    private final OrderRepository repository;
    private final OrderEvents events;
    private final Clock clock;

    public OrderService(OrderRepository repository, OrderEvents events, Clock clock) {
        this.repository = repository;
        this.events = events;
        this.clock = clock;
    }

    public Order place(String customerId, List<OrderItem> items) {
        if (items.isEmpty()) throw new IllegalArgumentException("Order must have items");
        var saved = repository.save(Order.create(customerId, items, clock));
        events.publish(new OrderPlaced(saved.id(), saved.customerId(), saved.total()));
        return saved;
    }

    public Order cancel(UUID id) {
        var order = repository.findById(id)
                .orElseThrow(() -> new OrderNotFoundException(id));
        return repository.save(order.cancel());
    }
}
```

Injecting a `Clock` (instead of calling `Instant.now()`) is what makes time testable.

### A first test class

```java
package com.example.orders;

import org.junit.jupiter.api.*;

import static org.assertj.core.api.Assertions.*;

class OrderTest {

    private static final Clock CLOCK =
            Clock.fixed(Instant.parse("2026-12-01T10:00:00Z"), ZoneOffset.UTC);

    @Test
    void create_computesTotalFromItems() {
        var order = Order.create("c-1", List.of(
                new OrderItem("SKU-1", 2, new BigDecimal("10.00")),
                new OrderItem("SKU-2", 1, new BigDecimal("5.50"))), CLOCK);

        assertThat(order.total()).isEqualByComparingTo("25.50");
        assertThat(order.status()).isEqualTo(OrderStatus.NEW);
        assertThat(order.createdAt()).isEqualTo(Instant.parse("2026-12-01T10:00:00Z"));
    }

    @Test
    void cancel_shippedOrder_isRejected() {
        var shipped = new Order(UUID.randomUUID(), "c-1", OrderStatus.SHIPPED,
                List.of(), BigDecimal.ZERO, CLOCK.instant());

        assertThatThrownBy(shipped::cancel)
                .isInstanceOf(IllegalStateException.class)
                .hasMessageContaining("Cannot cancel shipped order");
    }
}
```

Conventions:

- Test classes and methods can be **package-private** (no `public` needed in Jupiter).
- One behaviour per test; name it after the behaviour (`cancel_shippedOrder_isRejected`, or `@DisplayName`).
- Structure each test as **Arrange / Act / Assert** (or Given / When / Then), separated by blank lines.

### Lifecycle

| Annotation | Runs | Method must be |
|---|---|---|
| `@BeforeAll` | Once before all tests in the class | `static` (unless `@TestInstance(PER_CLASS)`) |
| `@BeforeEach` | Before every test | instance method |
| `@AfterEach` | After every test, even on failure | instance method |
| `@AfterAll` | Once after all tests | `static` (unless `PER_CLASS`) |

By default JUnit creates a **new instance of the test class for every test method** (`PER_METHOD`), so instance fields are fresh for each test. That isolation is deliberate; do not fight it with static mutable state.

```java
@TestInstance(TestInstance.Lifecycle.PER_CLASS)   // one instance for all tests: non-static @BeforeAll allowed
class ExpensiveSetupTest {
    private HeavyResource resource;

    @BeforeAll
    void startOnce() { resource = HeavyResource.start(); }

    @AfterAll
    void stopOnce() { resource.close(); }
}
```

`@AutoClose` (since JUnit 5.11) on a field closes it automatically after the test (or after all tests for static fields):

```java
@AutoClose
private final HttpClient client = HttpClient.newHttpClient();
```

### Display names and nested tests

```java
@DisplayName("OrderService")
class OrderServiceTest {

    @Nested
    @DisplayName("when placing an order")
    class Place {
        @Test
        @DisplayName("rejects an empty item list")
        void rejectsEmpty() { /* ... */ }

        @Test
        @DisplayName("publishes OrderPlaced")
        void publishesEvent() { /* ... */ }
    }

    @Nested
    @DisplayName("when cancelling")
    class Cancel {
        @BeforeEach
        void existingOrder() { /* arrange shared state for this group */ }

        @Test
        void unknownId_throws() { /* ... */ }
    }
}
```

`@Nested` classes must be non-static inner classes; they see the outer class's fields and `@BeforeEach` methods (outer runs first). Use them to group tests by scenario, not to build deep hierarchies.

`@DisplayNameGeneration(DisplayNameGenerator.ReplaceUnderscores.class)` turns `rejects_empty_item_list` into "rejects empty item list" without writing `@DisplayName` everywhere.

### Built-in assertions (and why you will mostly use AssertJ)

`org.junit.jupiter.api.Assertions` covers the basics:

```java
assertEquals(OrderStatus.NEW, order.status());
assertTrue(order.items().isEmpty(), "items should be empty");
assertNotNull(order.id());
var ex = assertThrows(IllegalStateException.class, shipped::cancel);
assertEquals("...", ex.getMessage());
assertAll("order",                                 // report all failures, not just the first
        () -> assertEquals("c-1", order.customerId()),
        () -> assertEquals(OrderStatus.NEW, order.status()));
assertTimeout(Duration.ofMillis(200), () -> service.place("c-1", items));
assertDoesNotThrow(() -> service.place("c-1", items));
```

Note the argument order: **expected first, actual second**. Getting it backwards produces confusing failure messages, which is one reason to prefer AssertJ's `assertThat(actual).isEqualTo(expected)` (section 6). Do not mix assertion libraries within a project without a reason.

### Assumptions, disabling and conditions

```java
@Test
void onlyOnCi() {
    assumeTrue(System.getenv("CI") != null, "only runs on CI");   // aborted (skipped), not failed
    // ...
}

@Test @Disabled("Flaky until ORD-123 is fixed")
void flaky() { }

@Test @EnabledOnOs(OS.LINUX)
void linuxOnly() { }

@Test @EnabledForJreRange(min = JRE.JAVA_25)
void needsJava25() { }

@Test @EnabledIfEnvironmentVariable(named = "DOCKER_HOST", matches = ".+")
void needsDocker() { }

@Test @EnabledIfSystemProperty(named = "it", matches = "true")
void integration() { }
```

Always give `@Disabled` a reason and a ticket.

### Tags

```java
@Tag("slow")
class ReportGenerationTest { }
```

Run or exclude by tag: Maven Surefire `<groups>` / `<excludedGroups>` (or `-Dgroups=slow`), Gradle `useJUnitPlatform { includeTags("slow") }`. You can define a **composed annotation** to avoid string typos:

```java
@Target({ElementType.TYPE, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Tag("integration")
@Test
public @interface IntegrationTest { }
```

### Timeouts

```java
@Test
@Timeout(value = 2, unit = TimeUnit.SECONDS)     // fails if slower; also on classes
void completesQuickly() { }
```

A global default can be set with `junit.jupiter.execution.timeout.default = 10 s` in `junit-platform.properties`.

### Temporary directories

```java
@Test
void writesReport(@TempDir Path dir) throws IOException {
    var file = dir.resolve("report.csv");
    new ReportWriter().write(file, orders);
    assertThat(file).exists().content().contains("c-1");
}
```

JUnit creates the directory before the test and deletes it afterwards.

### Test method parameters

Jupiter injects parameters into test and lifecycle methods through **parameter resolvers**. Built in: `TestInfo`, `TestReporter`, `RepetitionInfo`, `@TempDir Path`. Extensions add more (Mockito's `@Mock` parameters, Spring's beans).

```java
@RepeatedTest(5)
void idsAreUnique(RepetitionInfo info, TestInfo testInfo) {
    // info.getCurrentRepetition(), testInfo.getDisplayName()
}
```

---

## 4. Parameterized tests

Parameterized tests run the same test logic with different inputs. They live in `junit-jupiter-params`, included in the `junit-jupiter` aggregator.

### Sources

```java
class OrderItemTest {

    @ParameterizedTest
    @ValueSource(ints = {0, -1, -100})
    void rejectsNonPositiveQuantity(int quantity) {
        assertThatIllegalArgumentException()
                .isThrownBy(() -> new OrderItem("SKU-1", quantity, BigDecimal.ONE));
    }

    @ParameterizedTest(name = "{0} x {1} = {2}")          // readable test names
    @CsvSource({
            "1, 10.00, 10.00",
            "3, 2.50,  7.50",
            "10, 0.99, 9.90"
    })
    void lineTotal(int quantity, BigDecimal unitPrice, BigDecimal expected) {
        assertThat(new OrderItem("SKU", quantity, unitPrice).lineTotal())
                .isEqualByComparingTo(expected);
    }

    @ParameterizedTest
    @EnumSource(value = OrderStatus.class, names = {"NEW", "PAID"})
    void cancellableStatuses(OrderStatus status) {
        var order = anOrder().withStatus(status).build();
        assertThat(order.cancel().status()).isEqualTo(OrderStatus.CANCELLED);
    }

    @ParameterizedTest
    @NullAndEmptySource
    @ValueSource(strings = {" ", "\t"})
    void blankCustomerIdIsInvalid(String customerId) {
        assertThat(CustomerIds.isValid(customerId)).isFalse();
    }
}
```

| Source | Provides |
|---|---|
| `@ValueSource` | Literal values of one primitive type, `String` or `Class` |
| `@NullSource`, `@EmptySource`, `@NullAndEmptySource` | `null` and/or empty strings, collections, arrays |
| `@EnumSource` | Enum constants (filter with `names` and `mode`) |
| `@CsvSource` | Inline CSV rows; implicit type conversion to the parameter types |
| `@CsvFileSource(resources = "/cases.csv", numLinesToSkip = 1)` | CSV file on the classpath |
| `@MethodSource("name")` | A static factory method returning `Stream<Arguments>` (or a collection) |
| `@FieldSource("name")` | A static field holding the arguments (since 5.11) |
| `@ArgumentsSource(MyProvider.class)` | A custom `ArgumentsProvider` |

### MethodSource for complex arguments

```java
@ParameterizedTest
@MethodSource("invalidOrders")
void rejectsInvalidOrders(String customerId, List<OrderItem> items, String expectedMessage) {
    assertThatThrownBy(() -> service.place(customerId, items))
            .hasMessageContaining(expectedMessage);
}

static Stream<Arguments> invalidOrders() {
    return Stream.of(
            arguments("c-1", List.of(), "must have items"),
            arguments("",    List.of(item()), "customer"));
}
```

When the factory method has the same name as the test method, `@MethodSource` needs no argument.

### Argument conversion and aggregation

Jupiter converts strings to many types automatically: primitives, enums, `java.time` types, `BigDecimal`, `UUID`, `Path`, `URI`, `Locale`, any type with a static `valueOf(String)` / `of(String)` factory or a single-`String` constructor. For multiple columns into one object, use an `ArgumentsAccessor` or a custom `ArgumentsAggregator`:

```java
@ParameterizedTest
@CsvSource({"SKU-1, 2, 10.00", "SKU-2, 1, 5.50"})
void items(@AggregateWith(OrderItemAggregator.class) OrderItem item) {
    assertThat(item.lineTotal()).isPositive();
}

static class OrderItemAggregator implements ArgumentsAggregator {
    @Override
    public OrderItem aggregateArguments(ArgumentsAccessor a, ParameterContext ctx) {
        return new OrderItem(a.getString(0), a.getInteger(1), a.get(2, BigDecimal.class));
    }
}
```

### When not to parameterize

If each case needs different arrange code or different assertions, write separate tests. Parameterized tests shine for **tables of inputs and outputs** for the same behaviour.

---

## 5. JUnit extensions and advanced features

### The extension model

Jupiter replaced JUnit 4's runners and rules with **extensions**: classes implementing callback interfaces such as `BeforeEachCallback`, `AfterEachCallback`, `ParameterResolver`, `TestExecutionExceptionHandler`, `ExecutionCondition`, `TestInstancePostProcessor`, `InvocationInterceptor`. Several extensions can be combined, which runners could not do.

| Registration | How | Use when |
|---|---|---|
| Declarative | `@ExtendWith(MockitoExtension.class)` on class, method, field or parameter | The extension needs no configuration |
| Programmatic | `@RegisterExtension static WireMockExtension wm = WireMockExtension.newInstance()...build();` | You need to configure the instance or access it from tests |
| Automatic | `META-INF/services/org.junit.jupiter.api.extension.Extension` + `junit.jupiter.extensions.autodetection.enabled=true` | Global behaviour (rarely needed) |

Common extensions: `MockitoExtension`, `SpringExtension` (via `@SpringBootTest` and slices), Testcontainers' `@Testcontainers`, `WireMockExtension`, `OutputCaptureExtension` (Spring Boot).

### Writing an extension

A small extension that injects a fixed `Clock` and reports slow tests:

```java
public class FixedClockExtension implements ParameterResolver, BeforeEachCallback, AfterEachCallback {

    private static final ExtensionContext.Namespace NS =
            ExtensionContext.Namespace.create(FixedClockExtension.class);

    @Override
    public boolean supportsParameter(ParameterContext p, ExtensionContext c) {
        return p.getParameter().getType() == Clock.class;
    }

    @Override
    public Object resolveParameter(ParameterContext p, ExtensionContext c) {
        return Clock.fixed(Instant.parse("2026-12-01T10:00:00Z"), ZoneOffset.UTC);
    }

    @Override
    public void beforeEach(ExtensionContext context) {
        // The Store keeps state per test, scoped and cleaned up by JUnit
        context.getStore(NS).put("start", System.nanoTime());
    }

    @Override
    public void afterEach(ExtensionContext context) {
        long start = context.getStore(NS).remove("start", long.class);
        long millis = (System.nanoTime() - start) / 1_000_000;
        if (millis > 500) {
            context.publishReportEntry("slow-test", millis + " ms");
        }
    }
}

@ExtendWith(FixedClockExtension.class)
class OrderServiceClockTest {
    @Test
    void usesInjectedClock(Clock clock) {
        assertThat(clock.instant()).isEqualTo(Instant.parse("2026-12-01T10:00:00Z"));
    }
}
```

Keep state in the `ExtensionContext.Store`, never in extension fields: extension instances can be shared across tests and threads.

### Dynamic tests

`@TestFactory` methods return a stream of `DynamicTest`s generated at runtime, for example from files:

```java
@TestFactory
Stream<DynamicTest> sampleOrdersAreValid() throws IOException {
    try (var files = Files.list(Path.of("src/test/resources/orders"))) {
        return files.toList().stream()
                .map(file -> dynamicTest(file.getFileName().toString(),
                        () -> assertThat(OrderParser.parse(file)).isNotNull()));
    }
}
```

Dynamic tests do not get `@BeforeEach` / `@AfterEach` per dynamic test (only per factory method).

### Ordering

Tests should not depend on execution order. When order genuinely matters (a scenario test, or rare integration flows), be explicit:

```java
@TestMethodOrder(MethodOrderer.OrderAnnotation.class)
class CheckoutFlowTest {
    @Test @Order(1) void addToCart() { }
    @Test @Order(2) void pay() { }
}
```

`MethodOrderer.Random` with a fixed seed is useful for flushing out hidden order dependencies.

### Parallel execution

Off by default. Enable in `src/test/resources/junit-platform.properties`:

```properties
junit.jupiter.execution.parallel.enabled = true
junit.jupiter.execution.parallel.mode.default = concurrent
junit.jupiter.execution.parallel.mode.classes.default = concurrent
junit.jupiter.execution.parallel.config.strategy = dynamic
```

Then guard shared resources:

```java
@Execution(ExecutionMode.SAME_THREAD)          // opt a class out
class StaticStateTest { }

@ResourceLock("system-properties")             // serialize tests touching the same resource
@Test void changesSystemProperty() { }
```

Parallel execution pays off for CPU-bound unit tests; it often hurts integration tests that share a database. Gradle's `maxParallelForks` and Surefire's `forkCount` parallelize at the JVM level instead, which isolates static state.

### junit-platform.properties: useful keys

| Key | Example | Effect |
|---|---|---|
| `junit.jupiter.displayname.generator.default` | `org.junit.jupiter.api.DisplayNameGenerator$ReplaceUnderscores` | Global display name generator |
| `junit.jupiter.testinstance.lifecycle.default` | `per_class` | Default lifecycle (use with care) |
| `junit.jupiter.execution.timeout.default` | `10 s` | Global timeout |
| `junit.jupiter.extensions.autodetection.enabled` | `true` | Load extensions via ServiceLoader |
| `junit.jupiter.execution.parallel.enabled` | `true` | Parallel execution |

### The JUnit Platform

JUnit is split into the **Platform** (launcher and engine API used by IDEs and build tools), **Jupiter** (the programming model and its engine) and **Vintage** (an engine running JUnit 3/4 tests). Other engines (Spock, Cucumber, ArchUnit, jqwik) run on the same Platform, so one `mvn test` or `./gradlew test` runs them all. The `@Suite` annotation from `junit-platform-suite` composes suites:

```java
@Suite
@SelectPackages("com.example.orders")
@IncludeTags("integration")
class IntegrationSuite { }
```

---

## 6. AssertJ

AssertJ provides one entry point, `assertThat(actual)`, that returns a type-specific assertion object. Your IDE's completion then shows only the assertions that make sense for that type, and failure messages describe the actual value in detail.

```java
import static org.assertj.core.api.Assertions.*;
```

### Basics

```java
assertThat(order.customerId()).isEqualTo("c-1");
assertThat(order.status()).isIn(OrderStatus.NEW, OrderStatus.PAID);
assertThat(order.id()).isNotNull();
assertThat(order.total()).isEqualByComparingTo("25.50");     // BigDecimal: ignores scale (25.5 == 25.50)
assertThat(order.total()).isPositive();
assertThat(order.createdAt()).isBefore(Instant.now()).isAfter(Instant.parse("2026-01-01T00:00:00Z"));
assertThat(ratio).isCloseTo(0.33, within(0.01));
assertThat("ORD-2026-0042").startsWith("ORD-").matches("ORD-\\d{4}-\\d{4}");
```

`isEqualTo` on `BigDecimal` uses `equals`, which compares scale: `new BigDecimal("25.5").equals(new BigDecimal("25.50"))` is `false`. Use `isEqualByComparingTo` for money.

### Describing failures

```java
assertThat(order.status())
        .as("status of order %s after payment", order.id())
        .isEqualTo(OrderStatus.PAID);
```

`as(...)` must come **before** the assertion.

### Collections

```java
assertThat(order.items())
        .hasSize(2)
        .extracting(OrderItem::sku)
        .containsExactly("SKU-1", "SKU-2");             // order matters

assertThat(orders)
        .extracting(Order::customerId, Order::status)
        .containsExactlyInAnyOrder(
                tuple("c-1", OrderStatus.NEW),
                tuple("c-2", OrderStatus.PAID));

assertThat(orders)
        .filteredOn(o -> o.status() == OrderStatus.CANCELLED)
        .isEmpty();

assertThat(orders).allSatisfy(o -> assertThat(o.total()).isNotNegative());
assertThat(orders).anySatisfy(o -> assertThat(o.customerId()).isEqualTo("c-1"));
assertThat(orders).noneMatch(o -> o.items().isEmpty());
assertThat(statuses).containsOnly(OrderStatus.NEW, OrderStatus.PAID);
assertThat(List.of(3, 2, 1)).isSortedAccordingTo(Comparator.reverseOrder());

assertThat(countsByStatus)                               // Map assertions
        .containsEntry(OrderStatus.NEW, 3L)
        .doesNotContainKey(OrderStatus.SHIPPED);
```

| Assertion | Passes when |
|---|---|
| `contains(a, b)` | Both present, any order, others allowed |
| `containsOnly(a, b)` | Only these values (duplicates allowed), any order |
| `containsExactly(a, b)` | Exactly these, in this order |
| `containsExactlyInAnyOrder(a, b)` | Exactly these, any order |
| `containsSequence(a, b)` | Consecutive in this order |
| `containsSubsequence(a, b)` | In this order, gaps allowed |

### Exceptions

```java
assertThatThrownBy(() -> service.cancel(unknownId))
        .isInstanceOf(OrderNotFoundException.class)
        .hasMessage("Order %s not found", unknownId)
        .hasNoCause();

assertThatExceptionOfType(IllegalStateException.class)
        .isThrownBy(shipped::cancel)
        .withMessageContaining("shipped");

assertThatIllegalArgumentException().isThrownBy(() -> new OrderItem("x", 0, BigDecimal.ONE));

assertThatNoException().isThrownBy(() -> service.place("c-1", items));

// Capture and inspect
var thrown = catchThrowableOfType(OrderNotFoundException.class, () -> service.cancel(unknownId));
assertThat(thrown.orderId()).isEqualTo(unknownId);
```

### Objects and records: recursive comparison

Comparing whole objects field by field without relying on `equals`:

```java
assertThat(actualOrder)
        .usingRecursiveComparison()
        .ignoringFields("id", "createdAt")
        .withComparatorForType(BigDecimal::compareTo, BigDecimal.class)
        .isEqualTo(expectedOrder);
```

This is the right tool for DTOs and entities whose `equals` is identity-based or missing. For records, plain `isEqualTo` works because records have value-based `equals` (but beware `BigDecimal` scale inside them).

### Optional, strings, files, time

```java
assertThat(repository.findById(id)).isPresent().get().extracting(Order::status).isEqualTo(OrderStatus.NEW);
assertThat(repository.findById(other)).isEmpty();
assertThat(json).contains("\"status\":\"NEW\"");
assertThat(Path.of("out/report.csv")).exists().hasExtension("csv");
assertThat(LocalDate.parse("2026-12-01")).isInSameMonthAs(LocalDate.parse("2026-12-24"));
```

### Navigating into a value with `asInstanceOf` / `extracting`

```java
assertThat(event)
        .isInstanceOf(OrderPlaced.class)
        .asInstanceOf(InstanceOfAssertFactories.type(OrderPlaced.class))
        .extracting(OrderPlaced::total)
        .isEqualTo(new BigDecimal("25.50"));

assertThat(order)
        .extracting(Order::items, InstanceOfAssertFactories.list(OrderItem.class))
        .hasSize(2);
```

### Soft assertions

Normally the first failing assertion stops the test. Soft assertions collect all failures and report them together:

```java
@Test
void orderSnapshot() {
    SoftAssertions.assertSoftly(softly -> {
        softly.assertThat(order.customerId()).isEqualTo("c-1");
        softly.assertThat(order.status()).isEqualTo(OrderStatus.NEW);
        softly.assertThat(order.items()).hasSize(2);
    });
}
```

Or use the `SoftAssertionsExtension` with an injected `SoftAssertions` parameter.

### Custom assertions

For a domain type used in many tests, a small custom assertion class reads well:

```java
public class OrderAssert extends AbstractAssert<OrderAssert, Order> {

    private OrderAssert(Order actual) { super(actual, OrderAssert.class); }

    public static OrderAssert assertThat(Order actual) { return new OrderAssert(actual); }

    public OrderAssert hasStatus(OrderStatus expected) {
        isNotNull();
        if (actual.status() != expected) {
            failWithMessage("Expected order %s to have status %s but was %s",
                    actual.id(), expected, actual.status());
        }
        return this;
    }
}

// usage
OrderAssert.assertThat(order).hasStatus(OrderStatus.CANCELLED);
```

---

## 7. Mockito

Mockito creates **test doubles**: objects that implement a type, return what you tell them to, and record how they were called. Use them to isolate the unit under test from collaborators that are slow, non-deterministic or not yet written, and to verify **interactions** (an event was published, an email was sent).

### With the JUnit extension (preferred)

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock OrderRepository repository;
    @Mock OrderEvents events;

    private final Clock clock = Clock.fixed(Instant.parse("2026-12-01T10:00:00Z"), ZoneOffset.UTC);
    private OrderService service;

    @BeforeEach
    void setUp() {
        service = new OrderService(repository, events, clock);   // plain constructor injection
    }

    @Test
    void place_savesOrderAndPublishesEvent() {
        // Arrange: make save() return its argument
        when(repository.save(any(Order.class))).thenAnswer(inv -> inv.getArgument(0));
        var items = List.of(new OrderItem("SKU-1", 2, new BigDecimal("10.00")));

        // Act
        var order = service.place("c-1", items);

        // Assert: state and interactions
        assertThat(order.status()).isEqualTo(OrderStatus.NEW);
        verify(events).publish(new OrderPlaced(order.id(), "c-1", new BigDecimal("20.00")));
        verifyNoMoreInteractions(events);
    }

    @Test
    void cancel_unknownOrder_throws() {
        var id = UUID.randomUUID();
        when(repository.findById(id)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> service.cancel(id)).isInstanceOf(OrderNotFoundException.class);
        verify(repository, never()).save(any());
    }
}
```

`MockitoExtension` creates the `@Mock` fields before each test, validates usage after each test, and uses **strict stubs**: a stubbing that is never used fails the test with `UnnecessaryStubbingException`. That catches tests whose setup no longer matches the code. Use `lenient().when(...)` only for genuinely shared, sometimes-unused stubs.

Static imports: `import static org.mockito.Mockito.*;` and `import static org.mockito.ArgumentMatchers.*;`.

`@InjectMocks` can create the class under test and inject mocks, but it silently falls back between constructor, setter and field injection and does not fail if it cannot inject something. Constructing the object yourself, as above, is explicit and catches constructor changes at compile time.

### Stubbing

```java
when(repository.findById(id)).thenReturn(Optional.of(order));
when(repository.findById(any())).thenReturn(Optional.empty());           // any argument
when(pricing.priceFor(eq("SKU-1"), anyInt())).thenReturn(new BigDecimal("9.99"));
when(gateway.charge(any())).thenThrow(new PaymentDeclinedException("card"));
when(idGenerator.next()).thenReturn("A", "B", "C");                     // consecutive calls
when(repository.save(any())).thenAnswer(inv -> inv.getArgument(0));     // computed answer

// void methods
doThrow(new IllegalStateException("broker down")).when(events).publish(any());
doNothing().when(events).publish(any());                                // default anyway
```

Unstubbed methods return "empty" values: `null` for objects, `0`/`false` for primitives, empty collections, `Optional.empty()`, empty streams.

### Argument matchers

| Matcher | Matches |
|---|---|
| `any()`, `any(Order.class)` | Anything (the class version also checks type, and does not match `null`) |
| `anyString()`, `anyInt()`, `anyList()` | Any non-null of that type |
| `eq(value)` | Equal value (required when mixing literals and matchers) |
| `isNull()`, `notNull()` | Null / not null |
| `argThat(o -> o.total().signum() > 0)` | Custom predicate |
| `startsWith("ORD-")`, `contains("x")`, `matches(regex)` | Strings |

Rule: if any argument uses a matcher, **all** arguments must. `when(f(eq("a"), anyInt()))`, not `when(f("a", anyInt()))`.

### Verification

```java
verify(events).publish(any(OrderPlaced.class));                     // exactly once
verify(events, times(2)).publish(any());
verify(events, never()).publish(any());
verify(events, atLeastOnce()).publish(any());
verify(events, timeout(1000)).publish(any());                       // async: waits up to 1s
verifyNoInteractions(events);
verifyNoMoreInteractions(repository);

InOrder inOrder = inOrder(repository, events);                      // order of calls
inOrder.verify(repository).save(any());
inOrder.verify(events).publish(any());
```

Verify interactions that are part of the **contract** (an event must be published, a payment must be charged once). Do not verify every call a method makes; that couples tests to implementation details.

### Capturing arguments

```java
@Captor ArgumentCaptor<OrderPlaced> eventCaptor;

@Test
void publishedEventCarriesTotal() {
    when(repository.save(any())).thenAnswer(inv -> inv.getArgument(0));

    service.place("c-1", List.of(new OrderItem("SKU-1", 3, new BigDecimal("2.50"))));

    verify(events).publish(eventCaptor.capture());
    assertThat(eventCaptor.getValue().total()).isEqualByComparingTo("7.50");
}
```

Prefer matching the expected argument directly (`verify(events).publish(expectedEvent)`) when it has a sensible `equals`; use captors when you need to inspect a part of it.

### Spies

A **spy** wraps a real object: real methods run unless stubbed.

```java
var realList = new ArrayList<String>();
var spy = spy(realList);
doReturn(100).when(spy).size();      // use doReturn with spies: when(spy.size()) would call the real method
```

Spies on your own classes usually indicate a class doing too much. Legitimate uses: legacy code, or checking a call on a real collaborator you do not want to replace.

### Final classes, static methods and constructors

Mockito 5's default inline mock maker mocks `final` classes and methods (including records and enums' methods) without configuration. Static methods and constructors can be mocked in a scope:

```java
// Legacy helper with a static method: public final class OrderIds { static String next() {...} }
try (MockedStatic<OrderIds> ids = mockStatic(OrderIds.class)) {
    ids.when(OrderIds::next).thenReturn("ORD-42");
    // ... code calling OrderIds.next() sees "ORD-42", on this thread only, until the block ends
}

try (MockedConstruction<SmtpClient> mocked = mockConstruction(SmtpClient.class)) {
    new Notifier().notify("x");
    verify(mocked.constructed().get(0)).send(any());
}
```

Treat these as tools for legacy code. In code you own, inject the dependency instead (a `Clock`, an `IdGenerator`, a `SmtpClient` constructor parameter).

### BDD style

`BDDMockito` offers aliases that read as Given / When / Then:

```java
given(repository.findById(id)).willReturn(Optional.of(order));
// when
service.cancel(id);
// then
then(repository).should().save(argThat(o -> o.status() == OrderStatus.CANCELLED));
```

### What not to mock

- **Value objects and records** (`Order`, `Money`, `LocalDate`): construct real ones.
- **Types you do not own** (a JDBC `Connection`, `HttpClient`, the Kafka producer): wrap them behind your own interface and mock that, or test the adapter against the real thing (Testcontainers, WireMock).
- **The class under test** (partial mocking of the subject).
- **Everything**: tests that mock every collaborator verify wiring rather than behaviour. See section 8.

### Mockito in Spring tests

In Spring tests, `@MockitoBean` (Spring Framework 6.2+) replaces a bean in the application context with a Mockito mock, superseding Spring Boot's deprecated `@MockBean`. See [Spring Core and Boot](05-spring-core-and-boot.md).

---

## 8. Test doubles: mock, fake or real?

| Kind | What it is | Example | Good for |
|---|---|---|---|
| Dummy | Passed but never used | `null` or `mock(Logger.class)` for an unused parameter | Filling parameter lists |
| Stub | Returns canned answers | `when(repo.findById(id)).thenReturn(...)` | Driving the code down a path |
| Mock | Stub that also verifies interactions | `verify(events).publish(...)` | Checking outgoing commands |
| Spy | Real object with recording | `spy(realService)` | Legacy code |
| Fake | Working lightweight implementation | `InMemoryOrderRepository` backed by a `HashMap` | Fast tests of real behaviour across many tests |

### A fake repository

```java
public class InMemoryOrderRepository implements OrderRepository {
    private final Map<UUID, Order> store = new ConcurrentHashMap<>();

    @Override public Optional<Order> findById(UUID id) { return Optional.ofNullable(store.get(id)); }

    @Override public Order save(Order order) {
        store.put(order.id(), order);
        return order;
    }

    public int count() { return store.size(); }
}

public class RecordingOrderEvents implements OrderEvents {
    private final List<OrderPlaced> published = new CopyOnWriteArrayList<>();
    @Override public void publish(OrderPlaced event) { published.add(event); }
    public List<OrderPlaced> published() { return List.copyOf(published); }
}
```

```java
class OrderServiceWithFakesTest {
    private final InMemoryOrderRepository repository = new InMemoryOrderRepository();
    private final RecordingOrderEvents events = new RecordingOrderEvents();
    private final OrderService service = new OrderService(repository, events, Clock.systemUTC());

    @Test
    void placeThenCancel() {
        var order = service.place("c-1", List.of(new OrderItem("SKU-1", 1, BigDecimal.TEN)));
        var cancelled = service.cancel(order.id());

        assertThat(cancelled.status()).isEqualTo(OrderStatus.CANCELLED);
        assertThat(repository.findById(order.id())).get().extracting(Order::status)
                .isEqualTo(OrderStatus.CANCELLED);
        assertThat(events.published()).hasSize(1);
    }
}
```

Fakes make tests read like real usage, survive refactoring better than mocks, and can be reused across many test classes (put them in a test-fixtures module, see [Build tools](03-build-tools-maven-gradle.md#9-maven-multi-module-projects)). The risk is the fake diverging from the real implementation; mitigate with a shared **contract test** that runs against both the fake and the real adapter.

### Choosing

| Collaborator | Prefer |
|---|---|
| Pure domain logic, value objects | Real objects |
| Repository / persistence port | Fake for service tests; real database (Testcontainers) for repository tests |
| Outbound HTTP client | WireMock against the real client code; mock your own port interface in service tests |
| Message publisher | Recording fake, or mock with `verify` |
| Clock, randomness, IDs | Injected fixed `Clock`, seeded `Random`, stub `IdGenerator` |
| Framework classes (`HttpServletRequest`, `EntityManager`) | Framework test support (MockMvc, `@DataJpaTest`), not hand-made mocks |

---

## 9. Testcontainers

Testcontainers starts real services (PostgreSQL, Kafka, Redis, RabbitMQ, LocalStack, any Docker image) in Docker containers for the duration of a test, and gives you their host and port. You test against the same engine and version you run in production instead of an approximation like H2.

Requirements: a Docker-compatible runtime reachable by the test JVM (Docker Desktop, Docker Engine, Podman with Docker API compatibility, Colima, Rancher Desktop, or Testcontainers Cloud).

### JUnit 5 integration

```java
import org.testcontainers.postgresql.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

@Testcontainers
class JdbcOrderRepositoryIT {

    // static: one container for all tests in this class; instance field: one per test
    @Container
    static PostgreSQLContainer postgres = new PostgreSQLContainer("postgres:17-alpine");

    private JdbcOrderRepository repository;

    @BeforeEach
    void setUp() {
        var dataSource = new PGSimpleDataSource();
        dataSource.setUrl(postgres.getJdbcUrl());
        dataSource.setUser(postgres.getUsername());
        dataSource.setPassword(postgres.getPassword());
        Flyway.configure().dataSource(dataSource).load().migrate();   // real schema
        repository = new JdbcOrderRepository(dataSource);
    }

    @Test
    void savesAndLoadsOrder() {
        var order = Order.create("c-1", List.of(new OrderItem("SKU-1", 1, BigDecimal.TEN)), Clock.systemUTC());

        repository.save(order);

        assertThat(repository.findById(order.id()))
                .get()
                .usingRecursiveComparison()
                .withComparatorForType(BigDecimal::compareTo, BigDecimal.class)
                .ignoringFields("createdAt")
                .isEqualTo(order);
    }
}
```

Always pin the **image tag** (`postgres:17-alpine`, not `postgres:latest`) so tests do not change behaviour when a new image is published.

### Generic containers and wait strategies

```java
@Container
static GenericContainer<?> redis = new GenericContainer<>(DockerImageName.parse("redis:8-alpine"))
        .withExposedPorts(6379)
        .waitingFor(Wait.forLogMessage(".*Ready to accept connections.*\\n", 1));

String host = redis.getHost();
int port = redis.getMappedPort(6379);      // random free host port, never hard-code 6379
```

Wait strategies: `Wait.forListeningPort()` (default), `Wait.forHttp("/health").forStatusCode(200)`, `Wait.forLogMessage(regex, times)`, `Wait.forHealthcheck()`.

### Sharing containers across test classes

Starting a database per test class is slow. The **singleton container** pattern starts it once per JVM:

```java
public abstract class PostgresTestBase {
    static final PostgreSQLContainer POSTGRES = new PostgreSQLContainer("postgres:17-alpine");

    static {
        POSTGRES.start();          // stopped by Testcontainers' Ryuk sidecar when the JVM exits
    }
}

class JdbcOrderRepositoryIT extends PostgresTestBase { /* use POSTGRES.getJdbcUrl() */ }
```

Do not combine this with `@Container` on the same field (the extension would stop it after the first class). Because the database is shared, each test must clean up or use unique data (random IDs, truncate tables in `@BeforeEach`).

### Reusable containers for local development

Setting `testcontainers.reuse.enable=true` in `~/.testcontainers.properties` and calling `.withReuse(true)` keeps a container running between test runs on your machine, cutting startup time. It is ignored unless enabled per machine, so it is safe to leave in code; never rely on it in CI.

### With Spring Boot

Spring Boot integrates Testcontainers through `@ServiceConnection`, which wires the container's connection details into the auto-configured `DataSource`, Kafka, Redis and others without manual properties, and can also run containers at development time. See [Spring Data and Messaging](07-spring-data-and-messaging.md) for database and Kafka examples.

### Testcontainers 1.x vs 2.x

This guide uses Testcontainers 2.x (2.0 was released in October 2025). If you read older code or docs, you will see the 1.x form:

| Topic | 1.x | 2.x |
|---|---|---|
| Module artifacts | `org.testcontainers:postgresql`, `org.testcontainers:junit-jupiter` | `org.testcontainers:testcontainers-postgresql`, `org.testcontainers:testcontainers-junit-jupiter` (every module gets a `testcontainers-` prefix) |
| Container class | `org.testcontainers.containers.PostgreSQLContainer<?>` (generic) | `org.testcontainers.postgresql.PostgreSQLContainer` (module package, not generic) |
| JUnit 4 | Pulled in transitively | Dependency removed |

The concepts and the JUnit 5 annotations (`@Testcontainers`, `@Container`) are unchanged. Some modules' class packages moved too; follow the module pages on java.testcontainers.org when you upgrade.

### Speed tips

| Technique | Effect |
|---|---|
| Singleton containers | One startup per JVM instead of per class |
| Alpine / slim images | Faster pull and start |
| Run ITs in Failsafe / a separate Gradle suite | Unit tests stay fast |
| Avoid `@DirtiesContext` with Spring | Context (and connections) reused |
| Transaction rollback or table truncation instead of new containers | Cheap isolation |
| Image pre-pull in CI | No download inside the test timeout |

---

## 10. Structuring a test suite

### Kinds of tests

| Kind | Scope | Speed | Runs in | Typical tools |
|---|---|---|---|---|
| Unit | One class or a small cluster, no I/O | Milliseconds | `test` (Surefire / Gradle `test`) | JUnit, AssertJ, Mockito, fakes |
| Integration | Your code plus a real dependency (database, broker, HTTP) | Seconds | Failsafe `*IT` / Gradle `integrationTest` suite | Testcontainers, WireMock, Spring test slices |
| Component / service | The whole service in-process, external systems stubbed or containerised | Seconds | Integration suite | `@SpringBootTest`, Quarkus `@QuarkusTest` |
| End-to-end | Several deployed services | Minutes | Separate pipeline stage | REST clients, browser tools |
| Architecture | Package dependencies and conventions | Fast | Unit | ArchUnit |

Aim for many fast unit tests on domain logic, a focused set of integration tests on adapters (repositories, clients, message listeners), and a few broad tests per service. The goal is confidence per second of build time, not a particular pyramid shape.

### Naming and placement

- Mirror the production package: `src/test/java/com/example/orders/OrderServiceTest.java` tests `OrderService`. Same package gives access to package-private members.
- Suffix `Test` for unit tests, `IT` for integration tests, matching Surefire/Failsafe defaults (see [Build tools](03-build-tools-maven-gradle.md#7-maven-essential-plugins)).
- Name test methods after behaviour: `cancel_shippedOrder_isRejected`, or `@DisplayName("rejects cancelling a shipped order")`.

### Test data builders

Constructing domain objects with many fields in every test is noisy and brittle. A builder with sensible defaults lets each test state only what matters:

```java
public final class OrderBuilder {
    private UUID id = UUID.randomUUID();
    private String customerId = "c-1";
    private OrderStatus status = OrderStatus.NEW;
    private List<OrderItem> items = List.of(new OrderItem("SKU-1", 1, new BigDecimal("10.00")));
    private Instant createdAt = Instant.parse("2026-12-01T10:00:00Z");

    public static OrderBuilder anOrder() { return new OrderBuilder(); }

    public OrderBuilder withStatus(OrderStatus status) { this.status = status; return this; }
    public OrderBuilder withCustomer(String customerId) { this.customerId = customerId; return this; }
    public OrderBuilder withItems(OrderItem... items) { this.items = List.of(items); return this; }

    public Order build() {
        var total = items.stream().map(OrderItem::lineTotal).reduce(BigDecimal.ZERO, BigDecimal::add);
        return new Order(id, customerId, status, items, total, createdAt);
    }
}

// usage
var shipped = anOrder().withStatus(OrderStatus.SHIPPED).build();
```

Put builders and fakes in a shared test-support location (test fixtures) when several modules need them.

### Testing time, randomness and concurrency

- **Time**: inject `java.time.Clock`; use `Clock.fixed(...)` in tests. For moving time, write a small mutable test clock.
- **Randomness / IDs**: inject a supplier or generator; tests use deterministic values.
- **Asynchronous code**: wait for a condition with Awaitility, never `Thread.sleep`:

```java
await().atMost(Duration.ofSeconds(5))
       .untilAsserted(() -> assertThat(events.published()).hasSize(1));
```

### Architecture tests with ArchUnit

```java
@AnalyzeClasses(packages = "com.example.orders")
class ArchitectureTest {
    @ArchTest
    static final ArchRule domainIsFrameworkFree =
            noClasses().that().resideInAPackage("..domain..")
                    .should().dependOnClassesThat().resideInAnyPackage("org.springframework..", "jakarta.persistence..");
}
```

### Code coverage with JaCoCo

JaCoCo instruments bytecode with a Java agent and reports line and branch coverage.

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.16</version>
    <executions>
        <execution><id>prepare</id><goals><goal>prepare-agent</goal></goals></execution>
        <execution><id>report</id><phase>verify</phase><goals><goal>report</goal></goals></execution>
    </executions>
</plugin>
```

```kotlin
plugins { jacoco }
tasks.jacocoTestReport { dependsOn(tasks.test) }
```

`prepare-agent` sets the `argLine` property, which is why Surefire configuration must use `@{argLine}` rather than overwrite it. Each JaCoCo release supports class files up to a specific Java version; use 0.8.14 or newer, the first release that officially supports Java 25 (0.8.16 supports up to Java 27). Treat coverage as a way to find untested code, not as a quality score; 100% line coverage with no meaningful assertions proves nothing.

### Running subsets

```bash
./mvnw test -Dtest=OrderServiceTest                      # one class
./mvnw test -Dtest='OrderServiceTest#cancel*'            # methods by pattern
./mvnw verify -Dit.test=JdbcOrderRepositoryIT            # one Failsafe test
./mvnw test -Dgroups=fast -DexcludedGroups=slow          # by tag
./gradlew test --tests 'com.example.orders.OrderServiceTest'
./gradlew test --tests '*OrderServiceTest.cancel*'
./gradlew test --rerun                                   # force re-run even if up to date
```

---

## 11. Logging in Java: the landscape

Java has too many logging libraries for historical reasons. The modern arrangement separates two roles:

- A **facade (API)**: what your code calls. It does not write anything itself.
- A **backend (implementation)**: formats and writes log events to the console, files, or a log shipper, configured per deployment.

Libraries should log only through a facade, so the application decides the backend and all log output ends up in one place with one configuration.

| Library | Role | Status |
|---|---|---|
| **SLF4J** 2.x | Facade | The de-facto standard API; used by Spring, Hibernate, Camel, Kafka clients and most libraries |
| **Logback** 1.5 | Backend (native SLF4J implementation) | Spring Boot's default |
| **Log4j2** (2.26) | Backend, and also an API (`log4j-api`) | Strong async performance, rich plugins; Quarkus and some Apache projects use it or its API |
| `java.util.logging` (JUL) | JDK built-in backend + API | Used by some JDK internals and older libraries; bridge it to SLF4J |
| `System.Logger` (Java 9+) | JDK facade | JDK's own facade; can route to SLF4J via `slf4j-jdk-platform-logging` |
| Apache Commons Logging (JCL) | Old facade | Legacy; Spring 5+ ships its own JCL bridge (`spring-jcl`) |
| Log4j 1.x | Old backend | End-of-life since 2015, has unpatched vulnerabilities; must be replaced |
| JBoss Logging | Facade | Used by Hibernate, Quarkus, WildFly; delegates to whatever backend is present |

### The routing picture

```text
Your code  -- SLF4J API --------------------------------+
Library A  -- SLF4J API --------------------------------+
Library B  -- commons-logging --> jcl-over-slf4j -------+   (or spring-jcl)
Library C  -- java.util.logging --> jul-to-slf4j -------+---> SLF4J ---> ONE backend (Logback)
Library D  -- Log4j 2 API --> log4j-to-slf4j -----------+
Library E  -- Log4j 1 API --> log4j-over-slf4j ---------+
```

Exactly **one** backend should be on the runtime classpath. Bridges must never form a loop: for example `log4j-to-slf4j` (Log4j API -> SLF4J) together with `log4j-slf4j2-impl` (SLF4J -> Log4j) creates infinite recursion, and both projects detect and refuse it.

### Choosing a backend

| Situation | Choose |
|---|---|
| Spring Boot application, no special needs | Logback (default; nothing to do) |
| Extremely high log volume, need garbage-free async logging | Log4j2 with async loggers |
| Quarkus | JBoss Log Manager (Quarkus default); configure via `quarkus.log.*` |
| A library you publish | No backend at all; depend on `slf4j-api` only |
| Small CLI tool | `slf4j-simple` or Logback |

---

## 12. SLF4J: the logging facade

### Dependencies

```xml
<!-- Library or application code -->
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-api</artifactId>
    <version>2.0.20</version>
</dependency>
<!-- Application only: one backend, at runtime -->
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>1.6.8</version>
    <scope>runtime</scope>
</dependency>
```

```kotlin
dependencies {
    implementation("org.slf4j:slf4j-api:2.0.20")
    runtimeOnly("ch.qos.logback:logback-classic:1.6.8")
}
```

### Usage

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class OrderService {
    // One static final logger per class, named after the class
    private static final Logger log = LoggerFactory.getLogger(OrderService.class);

    public Order place(String customerId, List<OrderItem> items) {
        log.debug("Placing order for customer {} with {} items", customerId, items.size());
        try {
            var order = repository.save(Order.create(customerId, items, clock));
            log.info("Order {} placed, total {}", order.id(), order.total());
            return order;
        } catch (DataAccessException e) {
            // Exception as the LAST argument, without a placeholder: the stack trace is logged
            log.error("Failed to place order for customer {}", customerId, e);
            throw e;
        }
    }
}
```

### Parameterized messages, not concatenation

```java
log.debug("Order " + order + " placed");          // bad: builds the string (and calls toString) even when DEBUG is off
log.debug("Order {} placed", order);              // good: formatting happens only if DEBUG is enabled
```

The `{}` placeholder defers formatting. For **expensive arguments**, guard or use a supplier:

```java
if (log.isDebugEnabled()) {
    log.debug("Order details: {}", expensiveDump(order));
}
// SLF4J 2 fluent API with a lazy supplier
log.atDebug().setMessage("Order details: {}").addArgument(() -> expensiveDump(order)).log();
```

### The SLF4J 2 fluent API and key-value pairs

SLF4J 2.0 added a fluent API that can attach **key-value pairs** to an event. Backends that support structured output (Logback's `JsonEncoder`, logstash-logback-encoder, Spring Boot structured logging) emit them as separate JSON fields.

```java
log.atInfo()
   .setMessage("Order placed")
   .addKeyValue("orderId", order.id())
   .addKeyValue("customerId", order.customerId())
   .addKeyValue("total", order.total())
   .log();

log.atWarn().setCause(e).log("Payment retry {} of {}", attempt, max);
```

### Levels

| Level | Use for | Production default |
|---|---|---|
| `ERROR` | Something failed and needs attention (a request failed, a message went to the DLT) | On |
| `WARN` | Unexpected but handled (retrying, fallback used, deprecated config) | On |
| `INFO` | Significant business or lifecycle events (started, order placed, job finished) | On |
| `DEBUG` | Diagnostic detail for developers | Off (enable per logger when investigating) |
| `TRACE` | Very fine-grained (every loop iteration, raw payloads) | Off |

Log an exception **once**, where it is handled, not at every layer it passes through. Rethrowing and logging at each level produces the same stack trace five times.

### Markers

A `Marker` tags an event so the backend can filter or route it (for example, send `SECURITY` events to a separate appender):

```java
private static final Marker SECURITY = MarkerFactory.getMarker("SECURITY");
log.warn(SECURITY, "Failed login for user {}", username);
```

### Providers and the "no providers" warning

SLF4J 2.x finds its backend through `ServiceLoader` (**providers**). SLF4J 1.7 used `StaticLoggerBinder` (**bindings**). Consequences:

| Message at startup | Cause | Fix |
|---|---|---|
| `No SLF4J providers were found. Defaulting to no-operation (NOP) logger` | No backend on the classpath | Add `logback-classic` (or another provider) at runtime |
| `Class path contains SLF4J bindings targeting slf4j-api versions 1.7.x or earlier` | An old 1.7-era binding (e.g. Logback 1.2) with SLF4J 2 API | Upgrade the backend (Logback 1.3+, `log4j-slf4j2-impl`) |
| `Class path contains multiple SLF4J providers` | Two backends | Exclude one (common: `slf4j-simple` or `slf4j-reload4j` pulled in transitively) |

### Bridges

| Artifact | Routes | Extra step |
|---|---|---|
| `org.slf4j:jcl-over-slf4j` | Commons Logging -> SLF4J | Exclude `commons-logging` (not needed with Spring, which uses `spring-jcl`) |
| `org.slf4j:jul-to-slf4j` | `java.util.logging` -> SLF4J | Call `SLF4JBridgeHandler.removeHandlersForRootLogger(); SLF4JBridgeHandler.install();` at startup (Spring Boot does this) |
| `org.slf4j:log4j-over-slf4j` | Log4j 1.x API -> SLF4J | Exclude `log4j:log4j` |
| `org.apache.logging.log4j:log4j-to-slf4j` | Log4j 2 API -> SLF4J | Do not combine with `log4j-slf4j2-impl` |
| `org.slf4j:slf4j-jdk-platform-logging` | `System.Logger` -> SLF4J | None |

Exclusions are covered in [Build tools](03-build-tools-maven-gradle.md#4-shared-concepts-transitive-dependencies-and-conflicts).

### Lombok shortcut

`@Slf4j` on a class generates `private static final org.slf4j.Logger log = LoggerFactory.getLogger(ThisClass.class);` (section 18).

---

## 13. Logback

Logback is configured with `logback.xml` on the classpath (or `logback-test.xml`, which takes precedence in tests). Without any configuration it logs `DEBUG` and above to the console.

### Configuration file anatomy

```xml
<!-- src/main/resources/logback.xml -->
<configuration scan="true" scanPeriod="30 seconds">   <!-- reload on change; useful outside containers -->

    <!-- Properties: from here, system properties or environment variables -->
    <property name="LOG_DIR" value="${LOG_DIR:-logs}"/>

    <!-- Console appender with a pattern -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{yyyy-MM-dd'T'HH:mm:ss.SSSXXX} %-5level [%thread] %logger{36} [%X{orderId:-}] - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- Rolling file: one file per day, max 100MB each, keep 14 days and 2GB total -->
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_DIR}/orders.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>${LOG_DIR}/orders.%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
            <maxFileSize>100MB</maxFileSize>
            <maxHistory>14</maxHistory>
            <totalSizeCap>2GB</totalSizeCap>
        </rollingPolicy>
        <encoder>
            <pattern>%d %-5level [%thread] %logger - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- Async wrapper: the calling thread only enqueues the event -->
    <appender name="ASYNC_FILE" class="ch.qos.logback.classic.AsyncAppender">
        <appender-ref ref="FILE"/>
        <queueSize>8192</queueSize>
        <discardingThreshold>0</discardingThreshold>   <!-- 0 = never drop INFO and below when queue fills -->
        <neverBlock>false</neverBlock>
    </appender>

    <!-- Per-logger levels -->
    <logger name="com.example.orders" level="DEBUG"/>
    <logger name="org.hibernate.SQL" level="DEBUG"/>
    <logger name="org.apache.kafka" level="WARN"/>

    <!-- A logger with its own appender and no propagation to root -->
    <logger name="audit" level="INFO" additivity="false">
        <appender-ref ref="ASYNC_FILE"/>
    </logger>

    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
    </root>
</configuration>
```

### Concepts

| Concept | Meaning |
|---|---|
| Logger | Named by class (hierarchy by dots: `com.example` is the parent of `com.example.orders`) |
| Level inheritance | A logger without a level inherits the nearest ancestor's level; root is the final ancestor |
| Appender | Destination: console, file, rolling file, socket, syslog, async wrapper |
| Additivity | An event also goes to all ancestors' appenders (default `true`); set `additivity="false"` to stop duplicates |
| Encoder / layout | Turns an event into bytes: pattern or JSON |
| Filter | Accept/deny events per appender (`ThresholdFilter`, `LevelFilter`, `EvaluatorFilter`) |

### Pattern conversion words

| Word | Output |
|---|---|
| `%d{pattern}` | Timestamp (`%d{ISO8601}`) |
| `%level` / `%-5level` | Level, padded |
| `%thread` | Thread name (virtual threads often have empty names; consider `%X` keys instead) |
| `%logger{36}` | Logger name abbreviated to ~36 characters |
| `%msg` | Formatted message |
| `%X{key}` / `%X{key:-default}` | MDC value (section 15) |
| `%kvp` | SLF4J 2 key-value pairs |
| `%ex`, `%rEx` | Stack trace (root cause first with `%rEx`) |
| `%n` | Line separator |
| `%highlight()`, `%cyan()` | ANSI colours (console only) |

### In containers

In Kubernetes and Docker, log to **stdout** only and let the platform collect it; do not write rolling files inside a container. Prefer JSON output (section 16) so the log platform can index fields.

### In Spring Boot

Spring Boot configures Logback itself and lets you set levels and patterns with properties (`logging.level.com.example.orders=DEBUG`). If you need a custom file, name it `logback-spring.xml` so you can use `<springProfile>` and `<springProperty>`. See [Spring Core and Boot](05-spring-core-and-boot.md).

### Changing levels at runtime

- `scan="true"` reloads the file when it changes.
- JMX: `<jmxConfigurator/>` exposes logger levels.
- Spring Boot Actuator's `loggers` endpoint (`POST /actuator/loggers/com.example.orders`) changes levels without restarting.

---

## 14. Log4j2

Log4j 2 is a complete rewrite of Log4j 1 with its own API (`log4j-api`) and implementation (`log4j-core`). Most applications still use it **behind SLF4J**.

### Dependencies

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.apache.logging.log4j</groupId>
            <artifactId>log4j-bom</artifactId>
            <version>2.26.1</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.apache.logging.log4j</groupId>
        <artifactId>log4j-core</artifactId>
        <scope>runtime</scope>
    </dependency>
    <!-- SLF4J 2.x API -> Log4j2 (the SLF4J 1.7 variant is log4j-slf4j-impl) -->
    <dependency>
        <groupId>org.apache.logging.log4j</groupId>
        <artifactId>log4j-slf4j2-impl</artifactId>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

In Spring Boot, exclude `spring-boot-starter-logging` and add `spring-boot-starter-log4j2`.

### log4j2.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="WARN" monitorInterval="30">
    <Properties>
        <Property name="LOG_DIR">${env:LOG_DIR:-logs}</Property>
    </Properties>

    <Appenders>
        <Console name="Console" target="SYSTEM_OUT">
            <PatternLayout pattern="%d{ISO8601} %-5level [%t] %c{1.} [%X{orderId}] - %msg%n%throwable"/>
        </Console>

        <RollingFile name="File" fileName="${LOG_DIR}/orders.log"
                     filePattern="${LOG_DIR}/orders-%d{yyyy-MM-dd}-%i.log.gz">
            <PatternLayout pattern="%d %-5level [%t] %c - %msg%n"/>
            <Policies>
                <TimeBasedTriggeringPolicy/>
                <SizeBasedTriggeringPolicy size="100 MB"/>
            </Policies>
            <DefaultRolloverStrategy max="14"/>
        </RollingFile>
    </Appenders>

    <Loggers>
        <Logger name="com.example.orders" level="debug"/>
        <Logger name="org.apache.kafka" level="warn"/>
        <Root level="info">
            <AppenderRef ref="Console"/>
        </Root>
    </Loggers>
</Configuration>
```

The `status` attribute controls Log4j's **own** internal logging (useful to debug configuration problems), not your application's.

### Async loggers

Log4j2's async loggers use the LMAX Disruptor (a lock-free ring buffer) and are among the fastest logging options on the JVM.

```properties
# src/main/resources/log4j2.component.properties: make ALL loggers async
log4j2.contextSelector=org.apache.logging.log4j.core.async.AsyncLoggerContextSelector
```

This requires the `com.lmax:disruptor` dependency at runtime in Log4j 2.x. Alternatively, mix sync and async per logger with `<AsyncLogger>` / `<AsyncRoot>` elements. Async logging trades a small risk of losing the last events on a crash for much lower latency; with async logging, location information (`%L`, `%M`, `%C`) is expensive and off by default.

### Log4Shell, briefly

CVE-2021-44228 ("Log4Shell", December 2021) allowed remote code execution through JNDI lookups in logged strings in `log4j-core` 2.0-2.14.1. Fixed versions (2.17.1+ and everything current) disable these lookups. Lessons that remain relevant:

- Know which logging backend and version are actually on your classpath (`dependency:tree`, SBOMs).
- Only `log4j-core` was affected; `log4j-api` alone and `log4j-to-slf4j` were not.
- Log4j 1.x is unmaintained and has its own unpatched CVEs; migrate it rather than ignore it.

### Log4j 3

Log4j 3.0 has been in pre-release (betas) with a Java 17 baseline and modularised plugins. For production in December 2026 use the 2.x line unless the project announces 3.x as GA and your stack supports it.

---

## 15. MDC and contextual logging

The **Mapped Diagnostic Context (MDC)** is a per-thread map of key-value pairs that the backend adds to every log event from that thread. Put the request ID, order ID or tenant in the MDC once, and every log line the request produces carries it, including lines from libraries.

```java
import org.slf4j.MDC;

public Order cancel(UUID id) {
    // putCloseable removes the key at the end of the try block, even on exceptions
    try (var ignored = MDC.putCloseable("orderId", id.toString())) {
        log.info("Cancelling order");                         // ... [orderId=3f2a...] Cancelling order
        var order = repository.findById(id).orElseThrow(() -> new OrderNotFoundException(id));
        return repository.save(order.cancel());
    }
}
```

Print MDC values in a pattern with `%X{orderId}` (Logback, Log4j2), or all of them with `%X`. JSON encoders include them as fields automatically.

### Request-scoped MDC in a web application

A servlet filter (or Spring `OncePerRequestFilter`) sets MDC values at the start of each request and **always** clears them at the end, because servlet threads are pooled and reused:

```java
public class CorrelationIdFilter implements Filter {
    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
            throws IOException, ServletException {
        var http = (HttpServletRequest) req;
        var correlationId = Optional.ofNullable(http.getHeader("X-Correlation-Id"))
                .orElseGet(() -> UUID.randomUUID().toString());
        MDC.put("correlationId", correlationId);
        try {
            chain.doFilter(req, res);
        } finally {
            MDC.remove("correlationId");      // or MDC.clear() if this filter owns the whole MDC
        }
    }
}
```

With Micrometer Tracing (Spring Boot), `traceId` and `spanId` are put into the MDC for you, which usually replaces a hand-made correlation ID; see [Microservices and Spring Cloud](09-microservices-spring-cloud.md).

### MDC across threads

The MDC is thread-local, so it does **not** follow work handed to another thread (executors, `CompletableFuture`, `@Async`, reactive pipelines). Copy it explicitly:

```java
public static Runnable withMdc(Runnable task) {
    Map<String, String> context = MDC.getCopyOfContextMap();     // captured on the submitting thread
    return () -> {
        Map<String, String> previous = MDC.getCopyOfContextMap();
        if (context != null) MDC.setContextMap(context); else MDC.clear();
        try {
            task.run();
        } finally {
            if (previous != null) MDC.setContextMap(previous); else MDC.clear();
        }
    };
}

executor.submit(withMdc(() -> log.info("runs with the caller's MDC")));
```

Framework options: Spring's `TaskDecorator` on `ThreadPoolTaskExecutor`; Micrometer's **Context Propagation** library (used by Spring for Reactor and `@Async`) which propagates `ThreadLocal`s, including the MDC, across thread boundaries.

**Virtual threads** each have their own thread-locals, so the MDC works within one virtual thread exactly as with platform threads; it still does not propagate to the new threads you start. Structured concurrency subtasks and `ScopedValue`s (see [Concurrency and the JVM](02-concurrency-and-jvm.md)) do not populate the MDC automatically either. (Structured concurrency is still a preview API in Java 25; scoped values are final in Java 25.)

### Testing log output

Sometimes a log line is a requirement (an audit entry, a warning). Logback's `ListAppender` captures events in memory:

```java
@Test
void logsWarningOnRetry() {
    var logger = (ch.qos.logback.classic.Logger) LoggerFactory.getLogger(PaymentClient.class);
    var appender = new ListAppender<ILoggingEvent>();
    appender.start();
    logger.addAppender(appender);
    try {
        client.chargeWithRetry(payment);

        assertThat(appender.list)
                .extracting(ILoggingEvent::getLevel, ILoggingEvent::getFormattedMessage)
                .contains(tuple(Level.WARN, "Payment retry 1 of 3"));
    } finally {
        logger.detachAppender(appender);
    }
}
```

In Spring Boot tests, `OutputCaptureExtension` captures stdout/stderr including log output. Keep such tests few: asserting log text couples tests to wording.

---

## 16. Structured (JSON) logging

Plain-text logs are for humans; log platforms (Elasticsearch/OpenSearch, Loki, Splunk, Datadog, Cloud Logging) work much better with **one JSON object per line**: fields are indexed without fragile regex parsing, multi-line stack traces stay in one event, and MDC and key-value pairs become searchable fields.

```json
{"@timestamp":"2026-12-01T10:00:00.123Z","level":"INFO","logger":"com.example.orders.OrderService","thread":"http-nio-8080-exec-1","message":"Order placed","orderId":"3f2a...","customerId":"c-1","traceId":"8f1e..."}
```

### Options

| Option | Backend | Notes |
|---|---|---|
| Spring Boot structured logging | Logback or Log4j2 | Since Boot 3.4: `logging.structured.format.console=ecs` (or `logstash`, `gelf`); no extra dependency. See [Spring Core and Boot](05-spring-core-and-boot.md) |
| Logback `JsonEncoder` | Logback 1.3.8+/1.4.8+ | Built in; fixed, fairly verbose schema |
| logstash-logback-encoder | Logback | Mature, highly configurable, `StructuredArguments`; Logstash-style field names |
| Log4j2 `JsonTemplateLayout` | Log4j2 | Templates for ECS, GELF, GCP and custom schemas |
| ECS logging Java (Elastic) | Logback, Log4j2, JUL | Elastic Common Schema layouts |

### logstash-logback-encoder

```xml
<dependency>
    <groupId>net.logstash.logback</groupId>
    <artifactId>logstash-logback-encoder</artifactId>
    <version>9.0</version>
    <!-- compile scope (the default): the code below imports StructuredArguments.
         Use <scope>runtime</scope> if you only reference the encoder from logback.xml. -->
</dependency>
```

```xml
<configuration>
    <appender name="JSON" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="net.logstash.logback.encoder.LogstashEncoder">
            <includeMdcKeyName>orderId</includeMdcKeyName>     <!-- default: all MDC keys -->
            <customFields>{"service":"orders"}</customFields>
        </encoder>
    </appender>
    <root level="INFO">
        <appender-ref ref="JSON"/>
    </root>
</configuration>
```

```java
import static net.logstash.logback.argument.StructuredArguments.kv;

log.info("Order placed {}", kv("orderId", order.id()));   // message "Order placed orderId=..." plus a JSON field
```

With SLF4J 2's `addKeyValue` (section 12) you can attach fields through the standard API instead of an encoder-specific one; `LogstashEncoder` writes SLF4J key-value pairs as JSON fields by default (`<includeKeyValuePairs>false</includeKeyValuePairs>` turns this off). Version 9.0 (the current release, Java 17+) was built against Logback 1.5; its compatibility with Logback 1.6 is not stated in its documentation, so test the pair before upgrading.

### Log4j2 JSON Template Layout

```xml
<!-- dependency: org.apache.logging.log4j:log4j-layout-template-json -->
<Console name="Console" target="SYSTEM_OUT">
    <JsonTemplateLayout eventTemplateUri="classpath:EcsLayout.json"/>
</Console>
```

### What to log as fields

- **Identifiers**: `orderId`, `customerId`, `traceId`, `tenant` (via MDC or key-values).
- **Outcome and durations**: `status`, `durationMs`.
- **Never**: passwords, tokens, full card numbers, personal data beyond what your policy allows. Mask at the source; do not rely on log-platform scrubbing.

Choose a single schema (ECS, Logstash, or your platform's) across services so dashboards and alerts work everywhere.

---

## 17. Jackson

Jackson is the standard JSON library on the JVM: Spring MVC and WebFlux, Spring Kafka's JSON serializer, Camel's `jackson` data format and many clients use it. It also handles YAML, XML, CSV, CBOR and others through data format modules.

### Jackson 2 vs Jackson 3

Jackson 3.0 was released in late 2025, and Spring Boot 4 / Spring Framework 7 use Jackson 3 by default (with Jackson 2 support kept for migration). Most concepts and annotations are identical; the main differences:

| Topic | Jackson 2.x | Jackson 3.x |
|---|---|---|
| Maven group (core, databind) | `com.fasterxml.jackson.core` | `tools.jackson.core` |
| Java packages | `com.fasterxml.jackson.databind` etc. | `tools.jackson.databind` etc. |
| Annotations | `com.fasterxml.jackson.annotation` | **Unchanged**: still `com.fasterxml.jackson.annotation` (shared artifact) |
| Mapper configuration | Mutable `ObjectMapper` (configure, then share) | Immutable mappers built with `JsonMapper.builder()...build()`; `rebuild()` to derive |
| Exceptions | Checked `JsonProcessingException` / `IOException` | Unchecked `JacksonException` |
| `java.time` support | Needs `jackson-datatype-jsr310` module | Built into databind |
| Java baseline | Java 8 | Java 17 |
| Defaults | Dates as timestamps unless disabled | Several defaults changed: `WRITE_DATES_AS_TIMESTAMPS` is off, so dates are ISO-8601 strings (the feature moved to `DateTimeFeature`) |

The examples below use the **Jackson 2** API because it is what most existing code and documentation shows; with Jackson 3, the annotations stay the same, you build the mapper with `JsonMapper.builder()`, change the `com.fasterxml.jackson.databind` imports to `tools.jackson.databind`, and drop `throws` clauses. The official [Migrating to Jackson 3](https://github.com/FasterXML/jackson/blob/main/jackson3/MIGRATING_TO_JACKSON_3.md) guide lists every renamed class and feature and every changed default.

### Basic usage

```java
// Create ONCE and share: mappers are thread-safe after configuration and expensive to build
private static final ObjectMapper MAPPER = JsonMapper.builder()
        .addModule(new JavaTimeModule())                                   // java.time support (Jackson 2)
        .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)           // ISO-8601 strings
        .disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)        // tolerant reader
        .build();

String json = MAPPER.writeValueAsString(order);                    // object -> JSON
Order back = MAPPER.readValue(json, Order.class);                  // JSON -> object
List<Order> orders = MAPPER.readValue(arrayJson, new TypeReference<List<Order>>() {});  // generic types
byte[] bytes = MAPPER.writeValueAsBytes(order);
MAPPER.writerWithDefaultPrettyPrinter().writeValue(Path.of("order.json").toFile(), order);
```

In Spring Boot, never create your own mapper for web code: inject the auto-configured one, which already has the right modules and honours `spring.jackson.*` properties.

### Records

Jackson 2.12+ serializes and deserializes records using their canonical constructor and component names, without annotations:

```java
public record CreateOrderRequest(String customerId, List<Item> items) {
    public record Item(String sku, int quantity) {}
}

public record OrderResponse(UUID id, String customerId, OrderStatus status,
                            BigDecimal total, Instant createdAt) {
    public static OrderResponse from(Order o) {
        return new OrderResponse(o.id(), o.customerId(), o.status(), o.total(), o.createdAt());
    }
}
```

Records are the natural shape for DTOs: immutable, concise, and Jackson-friendly. Validation in the compact constructor runs during deserialization too.

### Common annotations

```java
@JsonInclude(JsonInclude.Include.NON_NULL)                 // omit null fields
@JsonIgnoreProperties(ignoreUnknown = true)                 // per-class tolerant reading
public record OrderView(
        @JsonProperty("order_id") UUID id,                  // rename in JSON
        String customerId,
        @JsonFormat(shape = JsonFormat.Shape.STRING) BigDecimal total,   // "25.50" instead of 25.50
        @JsonFormat(pattern = "yyyy-MM-dd") LocalDate deliveryDate,
        @JsonIgnore String internalNote) {                  // never serialized
}
```

| Annotation | Purpose |
|---|---|
| `@JsonProperty("name")` | JSON name of a field/component; also marks it as included |
| `@JsonIgnore`, `@JsonIgnoreProperties` | Exclude properties; ignore unknown input |
| `@JsonInclude(NON_NULL / NON_EMPTY / NON_ABSENT)` | Omit nulls, empty collections, empty Optionals |
| `@JsonFormat` | Date/number/enum shape and pattern |
| `@JsonCreator` + `@JsonProperty` | Constructor or factory for deserialization (needed for non-record classes without `-parameters`) |
| `@JsonValue` / `@JsonCreator` on an enum or value type | Serialize as a single value (e.g. `OrderId` as a plain string) |
| `@JsonAlias("old_name")` | Accept alternative names on input |
| `@JsonNaming(SnakeCaseStrategy.class)` | Naming strategy for one class (globally: `PropertyNamingStrategies.SNAKE_CASE` on the mapper) |
| `@JsonUnwrapped` | Flatten a nested object's properties |
| `@JsonTypeInfo` + `@JsonSubTypes` | Polymorphism (below) |
| `@JsonView` | Different subsets of properties per view |

### Value objects

```java
public record OrderId(UUID value) {
    @JsonCreator public static OrderId of(UUID value) { return new OrderId(value); }
    @JsonValue public UUID value() { return value; }
}
// {"id":"3f2a..."} instead of {"id":{"value":"3f2a..."}}
```

### Polymorphism with sealed types

```java
@JsonTypeInfo(use = JsonTypeInfo.Id.NAME, property = "type")
@JsonSubTypes({
        @JsonSubTypes.Type(value = OrderPlaced.class, name = "order-placed"),
        @JsonSubTypes.Type(value = OrderCancelled.class, name = "order-cancelled")
})
public sealed interface OrderEvent permits OrderPlaced, OrderCancelled {}

public record OrderPlaced(UUID orderId, String customerId, BigDecimal total) implements OrderEvent {}
public record OrderCancelled(UUID orderId, String reason) implements OrderEvent {}

// {"type":"order-placed","orderId":"...","customerId":"c-1","total":25.50}
OrderEvent e = MAPPER.readValue(json, OrderEvent.class);
switch (e) {
    case OrderPlaced p -> handlePlaced(p);
    case OrderCancelled c -> handleCancelled(c);
}
```

Use logical names (`Id.NAME`), never `Id.CLASS` with untrusted input: class-name based polymorphic typing (and `activateDefaultTyping`) has been the source of many deserialization vulnerabilities.

### Tree model and streaming

```java
JsonNode root = MAPPER.readTree(json);
String status = root.path("status").asText();                 // path(): no NPE on missing fields
for (JsonNode item : root.path("items")) {
    int qty = item.path("quantity").asInt();
}
ObjectNode patch = MAPPER.createObjectNode().put("status", "PAID");
```

Use the tree model for partially known or dynamic JSON; use `JsonParser` / `JsonGenerator` (streaming) for very large documents that must not be loaded into memory at once.

### Custom serializers

```java
public class MoneySerializer extends StdSerializer<BigDecimal> {
    public MoneySerializer() { super(BigDecimal.class); }
    @Override
    public void serialize(BigDecimal value, JsonGenerator gen, SerializerProvider provider) throws IOException {
        gen.writeString(value.setScale(2, RoundingMode.HALF_EVEN).toPlainString());
    }
}

// Register via a module
var module = new SimpleModule().addSerializer(BigDecimal.class, new MoneySerializer());
var mapper = JsonMapper.builder().addModule(module).build();
```

(In Jackson 3, `SerializerProvider` is renamed `SerializationContext`, and `JsonSerializer` becomes `ValueSerializer`.)

### Testing JSON mapping

```java
@Test
void orderResponseJson() throws Exception {
    var response = new OrderResponse(UUID.fromString("00000000-0000-0000-0000-000000000001"),
            "c-1", OrderStatus.NEW, new BigDecimal("25.50"), Instant.parse("2026-12-01T10:00:00Z"));

    var json = MAPPER.writeValueAsString(response);

    assertThat(MAPPER.readTree(json)).isEqualTo(MAPPER.readTree("""
            {"id":"00000000-0000-0000-0000-000000000001","customerId":"c-1",
             "status":"NEW","total":25.50,"createdAt":"2026-12-01T10:00:00Z"}
            """));
}
```

Comparing `JsonNode` trees ignores formatting and field order. Spring Boot's `@JsonTest` slice and `JacksonTester` cover the same need with the application's configured mapper.

---

## 18. Lombok

Lombok is an annotation processor that **modifies the compiled class** (it hooks into `javac` internals) to generate getters, constructors, builders, `equals`/`hashCode`, loggers and more. It removes boilerplate, at the cost of a non-standard compiler plugin that must keep up with each new JDK.

### Setup

```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>${lombok.version}</version>
    <scope>provided</scope>
</dependency>

<!-- maven-compiler-plugin: explicit processor path (required on JDK 23+) -->
<annotationProcessorPaths>
    <path>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>${lombok.version}</version>
    </path>
</annotationProcessorPaths>
```

```kotlin
dependencies {
    compileOnly(libs.lombok)
    annotationProcessor(libs.lombok)
    testCompileOnly(libs.lombok)
    testAnnotationProcessor(libs.lombok)
}
```

Use a Lombok release that explicitly supports your JDK (each new Java version needs a Lombok update; Java 25 support arrived in 1.18.40, and 1.18.42 and 1.18.44 fixed further JDK 25 issues). The IDE also needs the Lombok plugin (bundled in IntelliJ IDEA).

### The annotations you will meet

| Annotation | Generates |
|---|---|
| `@Getter` / `@Setter` | Accessors (on class or field) |
| `@ToString` | `toString()` (`exclude`, `@ToString.Exclude`) |
| `@EqualsAndHashCode` | `equals`/`hashCode` over all non-static, non-transient fields |
| `@NoArgsConstructor`, `@AllArgsConstructor` | Constructors |
| `@RequiredArgsConstructor` | Constructor for `final` and `@NonNull` fields: ideal for constructor injection |
| `@Data` | `@Getter` + `@Setter` + `@ToString` + `@EqualsAndHashCode` + `@RequiredArgsConstructor` |
| `@Value` | Immutable class: all fields `private final`, getters, `equals`/`hashCode`, `toString`, all-args constructor, class `final` |
| `@Builder` | Fluent builder (`Order.builder().customerId("c-1").build()`); `toBuilder = true` for copies |
| `@With` | `withStatus(...)` copy methods for immutable classes |
| `@Slf4j` (also `@Log4j2`, `@CommonsLog`) | `private static final Logger log` |
| `@NonNull` | Null check at the start of methods/constructors |
| `@SneakyThrows` | Throws checked exceptions without declaring them |
| `@Cleanup` | Calls `close()` at end of scope |
| `@Jacksonized` (with `@Builder`) | Lets Jackson deserialize through the builder |

### Typical service class

```java
@Slf4j
@Service
@RequiredArgsConstructor               // constructor injection without writing the constructor
public class OrderService {
    private final OrderRepository repository;
    private final OrderEvents events;
    private final Clock clock;

    public Order place(String customerId, List<OrderItem> items) {
        log.info("Placing order for {}", customerId);
        // ...
    }
}
```

### Records vs Lombok

Records (Java 16+) cover what `@Value` was most used for, natively:

| Need | Record | Lombok |
|---|---|---|
| Immutable data carrier with `equals`/`hashCode`/`toString` | `record Money(BigDecimal amount, Currency currency)` | `@Value` |
| Validation in constructor | Compact constructor | Hand-written constructor or `@NonNull` |
| Builder for many optional fields | Hand-written, or Lombok `@Builder` on the record | `@Builder` |
| Copy with one field changed | Hand-written `withX` (or Lombok `@With` on the record) | `@With` |
| Mutable class with getters/setters (JPA entities, some frameworks) | Not possible | `@Getter @Setter` |
| Logger field | Not applicable | `@Slf4j` |
| Constructor injection | Not applicable | `@RequiredArgsConstructor` |
| Inheritance | Records are final, cannot extend classes | Supported (`@SuperBuilder`) |

Guideline: **use records for DTOs, events, value objects and configuration properties**; consider Lombok for JPA entities and Spring components if your team accepts the dependency. Lombok annotations (`@Builder`, `@With`) also work **on records**, which combines the two neatly.

### Lombok pitfalls

- `@Data` / `@EqualsAndHashCode` on **JPA entities**: `equals`/`hashCode` over mutable fields and lazy associations breaks `HashSet` membership and triggers lazy loading; `@ToString` over bidirectional relationships recurses infinitely. Use `@Getter`/`@Setter` and write `equals`/`hashCode` on the identifier (see [Spring Data and Messaging](07-spring-data-and-messaging.md)).
- `@Builder` on a class removes the no-args constructor some frameworks need; add `@NoArgsConstructor` + `@AllArgsConstructor` explicitly.
- `@SneakyThrows` hides checked exceptions from callers and from the compiler.
- `@EqualsAndHashCode` on subclasses ignores superclass fields unless `callSuper = true`.

### lombok.config

```properties
# lombok.config at the project root
config.stopBubbling = true
lombok.addLombokGeneratedAnnotation = true     # JaCoCo excludes generated code from coverage
lombok.anyConstructor.addConstructorProperties = false
lombok.log.fieldName = log
```

### Removing Lombok

`delombok` (Maven plugin or the `lombok.jar delombok` command) writes the generated code out as plain Java. IntelliJ also has a "Delombok" refactoring.

---

## 19. MapStruct

MapStruct generates **mapping code at compile time** from an interface: plain method calls, no reflection, compile errors when a target property has no source. It is the standard way to map between entities, domain objects and DTOs when hand-written mappers become repetitive.

### Setup

```xml
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct</artifactId>
    <version>${mapstruct.version}</version>      <!-- e.g. 1.6.3 -->
</dependency>

<!-- maven-compiler-plugin -->
<annotationProcessorPaths>
    <!-- Order matters when combined with Lombok: Lombok first, then the binding -->
    <path>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>${lombok.version}</version>
    </path>
    <path>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok-mapstruct-binding</artifactId>
        <version>0.2.0</version>
    </path>
    <path>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct-processor</artifactId>
        <version>${mapstruct.version}</version>
    </path>
</annotationProcessorPaths>
<compilerArgs>
    <arg>-Amapstruct.defaultComponentModel=spring</arg>
    <arg>-Amapstruct.unmappedTargetPolicy=ERROR</arg>
</compilerArgs>
```

```kotlin
dependencies {
    implementation(libs.mapstruct)
    annotationProcessor(libs.mapstruct.processor)
    // with Lombok: annotationProcessor(libs.lombok) and annotationProcessor(libs.lombok.mapstruct.binding)
}
tasks.withType<JavaCompile>().configureEach {
    options.compilerArgs.addAll(listOf(
        "-Amapstruct.defaultComponentModel=spring",
        "-Amapstruct.unmappedTargetPolicy=ERROR"))
}
```

`lombok-mapstruct-binding` makes MapStruct wait for Lombok's generated getters/builders. Without Lombok you do not need it.

### A mapper

```java
@Mapper(componentModel = MappingConstants.ComponentModel.SPRING,
        unmappedTargetPolicy = ReportingPolicy.ERROR)
public interface OrderMapper {

    // Same-named properties are mapped automatically; records work as source and target
    OrderResponse toResponse(Order order);

    List<OrderResponse> toResponses(List<Order> orders);

    @Mapping(target = "id", ignore = true)
    @Mapping(target = "status", constant = "NEW")
    @Mapping(target = "total", ignore = true)
    @Mapping(target = "createdAt", expression = "java(java.time.Instant.now())")
    OrderEntity toEntity(CreateOrderRequest request);

    @Mapping(target = "customerRef", source = "customerId")          // different names
    @Mapping(target = "itemCount", expression = "java(order.items().size())")
    OrderSummary toSummary(Order order);

    // Update an existing mutable object in place (e.g. a JPA entity)
    @BeanMapping(nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE)
    @Mapping(target = "id", ignore = true)
    void update(@MappingTarget OrderEntity entity, UpdateOrderRequest request);

    // Custom conversion used automatically wherever String -> OrderStatus is needed
    default OrderStatus toStatus(String value) {
        return value == null ? null : OrderStatus.valueOf(value.toUpperCase(Locale.ROOT));
    }
}
```

With `componentModel = SPRING` the generated `OrderMapperImpl` is a `@Component` you inject; without it, use `Mappers.getMapper(OrderMapper.class)`.

### Useful features

| Feature | How |
|---|---|
| Nested source property | `@Mapping(target = "city", source = "address.city")` |
| Reuse other mappers | `@Mapper(uses = {MoneyMapper.class, ItemMapper.class})` |
| Enum-to-enum with different constants | `@ValueMapping(source = "SHIPPED", target = "DISPATCHED")` |
| Date formatting | `@Mapping(target = "date", source = "createdAt", dateFormat = "yyyy-MM-dd")` |
| Shared config | `@MapperConfig` interface + `@Mapper(config = ...)` |
| After-mapping hook | `@AfterMapping void fill(@MappingTarget OrderResponse.Builder b, Order o)` |
| Inverse mapping | `@InheritInverseConfiguration` |

### When to use MapStruct vs hand-written mapping

| Situation | Choice |
|---|---|
| A few small DTOs | A static `from(...)` factory on the record (as `OrderResponse.from` in section 17) |
| Many DTOs, many fields, layered architecture | MapStruct |
| Complex logic, lookups, conditional business rules | Hand-written code in a service, not in a mapper |
| Runtime reflection mappers (ModelMapper, Dozer) | Avoid: slow, errors at runtime instead of compile time |

Read the generated code (`target/generated-sources/annotations`, `build/generated/sources/annotationProcessor`) when a mapping surprises you; it is plain Java.

---

## 20. Legacy you will still see

| Legacy | Recognise it by | Modern replacement |
|---|---|---|
| JUnit 4 | `org.junit.Test`, `@Before`, `@After`, `@BeforeClass`, `@RunWith`, `@Rule`, `@Test(expected = ...)`, `Assert.assertEquals` | Jupiter: `@BeforeEach`, `@AfterEach`, `@BeforeAll`, `@ExtendWith`, `assertThrows` / AssertJ |
| JUnit Vintage engine | `junit-vintage-engine` dependency running JUnit 4 tests on the Platform | Migrate tests (OpenRewrite has JUnit 4 -> 5 recipes); Vintage is deprecated in JUnit 6 |
| `@RunWith(MockitoJUnitRunner.class)` | JUnit 4 + Mockito | `@ExtendWith(MockitoExtension.class)` |
| `@RunWith(SpringRunner.class)` | JUnit 4 + Spring | Not needed: `@SpringBootTest` already includes `SpringExtension` |
| `@Rule TemporaryFolder`, `ExpectedException` | JUnit 4 rules | `@TempDir`, `assertThrows` / `assertThatThrownBy` |
| Hamcrest `assertThat(x, is(equalTo(y)))` | `org.hamcrest.Matchers` | AssertJ (Hamcrest still used by MockMvc `jsonPath` matchers) |
| PowerMock | `@PrepareForTest`, `PowerMockito.mockStatic` | Mockito `mockStatic` / `mockConstruction`, or better, inject dependencies; PowerMock is unmaintained |
| EasyMock / JMock | `expect(...).andReturn(...)`, `replay(...)` | Mockito |
| `MockitoAnnotations.initMocks(this)` | Manual mock initialisation | `MockitoExtension` (or `openMocks` with closing) |
| H2 "in PostgreSQL mode" for integration tests | `jdbc:h2:mem:` URLs in test config | Testcontainers with the real database |
| Log4j 1.x | `log4j.properties`, `org.apache.log4j.Logger` | SLF4J + Logback / Log4j2; `log4j-over-slf4j` as a bridge during migration |
| Commons Logging | `org.apache.commons.logging.LogFactory` | SLF4J |
| `java.util.logging` in application code | `Logger.getLogger(...)`, `logging.properties` | SLF4J; bridge JUL with `jul-to-slf4j` |
| `System.out.println` / `e.printStackTrace()` | Debugging output in production code | A logger |
| SLF4J 1.7 bindings | `slf4j-log4j12`, `logback-classic` 1.2, `StaticLoggerBinder` | SLF4J 2 providers (Logback 1.3+, `log4j-slf4j2-impl`) |
| Logback Groovy config | `logback.groovy` | `logback.xml` (Groovy config was removed in Logback 1.5) |
| Gson / org.json in Spring apps | `new Gson()`, `JSONObject` | Jackson (one JSON library per application) |
| Jackson `ObjectMapper` mutated after creation | `mapper.configure(...)` scattered around | Build once with `JsonMapper.builder()`; required style in Jackson 3 |
| `jackson-datatype-jsr310` registration everywhere | `registerModule(new JavaTimeModule())` | Still needed in Jackson 2 (Spring Boot does it for you); built in with Jackson 3 |
| Lombok `@Value` DTOs | `@Value class OrderDto` | Records |
| ModelMapper / Dozer | Reflection-based mapping config | MapStruct or hand-written mappers |
| `javax.annotation.*` / `javax.validation.*` in tests | Old imports | `jakarta.*` (see [Jakarta EE and Quarkus](10-jakarta-ee-and-quarkus.md)) |

### Reading a JUnit 4 test

```java
// JUnit 4
@RunWith(MockitoJUnitRunner.class)
public class OrderServiceTest {
    @Mock OrderRepository repository;
    @Before public void setUp() { /* ... */ }
    @Test(expected = OrderNotFoundException.class)
    public void cancelUnknown() { service.cancel(UUID.randomUUID()); }
}

// Jupiter equivalent
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {
    @Mock OrderRepository repository;
    @BeforeEach void setUp() { /* ... */ }
    @Test void cancelUnknown() {
        assertThatThrownBy(() -> service.cancel(UUID.randomUUID()))
                .isInstanceOf(OrderNotFoundException.class);
    }
}
```

---

## 21. Best practices

### Testing

1. **Test behaviour, not implementation**: assert on outputs and observable effects; verify only interactions that are part of the contract.
2. **One reason to fail per test**; name tests after the behaviour.
3. **Arrange / Act / Assert** with blank lines between; keep arrange short with builders and fakes.
4. **Use AssertJ consistently**; `isEqualByComparingTo` for `BigDecimal`, recursive comparison for objects without good `equals`.
5. **Construct the subject yourself** instead of `@InjectMocks`; inject `Clock` and ID generators.
6. **Do not mock value objects or types you do not own**; prefer fakes and real infrastructure (Testcontainers, WireMock).
7. **Pin container image tags** and share containers across classes (singleton pattern or Spring's context caching).
8. **Never `Thread.sleep` in tests**; use Awaitility or `verify(..., timeout(...))`.
9. **Keep unit tests fast** (milliseconds) and separate from integration tests (Failsafe / test suites).
10. **Load Mockito as a `-javaagent`** on JDK 21+.

### Logging

1. **Code against SLF4J**; exactly one backend in applications; none in libraries.
2. **Use placeholders** (`{}`), never string concatenation; exception as the last argument.
3. **Log once** where an error is handled; include identifiers, not whole objects.
4. **Put correlation data in the MDC** (or let tracing do it) and always clean it up.
5. **JSON to stdout in containers**, human-readable patterns locally.
6. **Never log secrets or personal data**.
7. **Change levels at runtime** (Actuator, JMX) instead of redeploying with DEBUG enabled.

### Libraries

1. **One shared, preconfigured Jackson mapper**; in Spring, inject the auto-configured one.
2. **Records for DTOs and events**; Jackson handles them natively.
3. **Avoid class-name polymorphic typing** in Jackson; use logical type names.
4. **Lombok only where records do not fit**; never `@Data` on entities.
5. **MapStruct with `unmappedTargetPolicy = ERROR`** so new fields cannot be forgotten silently.
6. **Declare annotation processors explicitly** (Lombok, MapStruct) in the build.

---

## 22. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Missing `junit-platform-launcher` / engine on Gradle 9 | Tests do not start or "No tests found" | `testRuntimeOnly("org.junit.platform:junit-platform-launcher")` and `useJUnitPlatform()` |
| JUnit 4 `@Test` imported in a Jupiter class | Test silently not run | Import `org.junit.jupiter.api.Test`; ban `junit:junit` with the Enforcer |
| Surefire too old or Vintage-only config | 0 tests run under Maven but they run in the IDE | Surefire 3.x; remove forced JUnit 4 providers |
| `assertEquals(actual, expected)` order swapped | Misleading failure messages | Expected first, or AssertJ `assertThat(actual)` |
| `BigDecimal` compared with `isEqualTo` | `expected 25.50 but was 25.5` | `isEqualByComparingTo` or a comparator in recursive comparison |
| Unused stubbing with `MockitoExtension` | `UnnecessaryStubbingException` | Remove the stub, or `lenient()` if genuinely shared |
| Mixing raw values and matchers | `InvalidUseOfMatchersException` | Wrap literals in `eq(...)` |
| `when(spy.method())` on a spy | Real method called during stubbing | `doReturn(x).when(spy).method()` |
| `@InjectMocks` silently not injecting | `NullPointerException` inside the subject | Construct the subject in `@BeforeEach` |
| Mockito self-attaching on JDK 21+ | "A Java agent has been loaded dynamically" warning; future failure | `-javaagent:` Mockito jar in Surefire / Gradle test JVM args |
| `@Container` on a field that is also started manually | Container stopped after first test class | Use one pattern: extension-managed or singleton |
| Hard-coded container port | Connection refused / port clash in CI | `getMappedPort(...)`, `getJdbcUrl()` |
| `postgres:latest` image | Tests break when a new major is published | Pin the tag |
| Tests depending on execution order or shared static state | Pass alone, fail together (or vice versa) | Fresh state per test; `MethodOrderer.Random` to detect |
| Two SLF4J providers on the classpath | "multiple SLF4J providers" warning; wrong backend | Exclude one (`dependency:tree`) |
| No SLF4J provider | "Defaulting to no-operation (NOP) logger"; no logs | Add `logback-classic` at runtime |
| Bridge loop (`log4j-to-slf4j` + `log4j-slf4j2-impl`) | Startup error or `StackOverflowError` | Keep only the bridge towards your chosen backend |
| String concatenation in log calls | CPU and garbage with DEBUG off | `{}` placeholders, suppliers |
| Exception passed as `{}` argument | Stack trace lost, only `toString` printed | Exception as the extra last argument without placeholder |
| MDC not cleared on pooled threads | Wrong `orderId` on unrelated requests | `try/finally` or `MDC.putCloseable` |
| MDC lost in async code | Missing correlation IDs in logs from executors | Copy context (`TaskDecorator`, context propagation) |
| Logging the same exception at every layer | Duplicate stack traces, noisy alerts | Log once where handled |
| Rolling log files inside containers | Lost logs, filled disks | stdout + JSON; platform collects |
| New `ObjectMapper` per call | High CPU, inconsistent config | One shared mapper (or Spring's) |
| Jackson missing `java.time` support (Jackson 2) | `InvalidDefinitionException: Java 8 date/time type not supported` | Register `JavaTimeModule` (Spring Boot does) |
| Dates serialized as numbers | `"createdAt":1764583200.000000000` | Disable `WRITE_DATES_AS_TIMESTAMPS` (Jackson 2) |
| Unknown JSON fields fail deserialization | `UnrecognizedPropertyException` after a producer adds a field | `FAIL_ON_UNKNOWN_PROPERTIES` off or `@JsonIgnoreProperties(ignoreUnknown = true)` |
| Mixing Jackson 2 and 3 imports | Annotations ignored or two mappers with different config | One major version per application; annotations package is shared, databind is not |
| Lombok not running (JDK 23+) | "cannot find symbol: method getX()" | Explicit `annotationProcessorPaths` / `annotationProcessor` |
| Lombok version too old for the JDK | Compiler crash inside `lombok.javac` | Upgrade Lombok |
| `@Data` on JPA entities | Infinite `toString` recursion, lazy loading, broken sets | `@Getter`/`@Setter`, id-based `equals`/`hashCode` |
| MapStruct with Lombok, wrong processor order | Mapper sees no properties: "Unmapped target properties" | Lombok, then `lombok-mapstruct-binding`, then `mapstruct-processor` |
| MapStruct silently skipping new fields | Fields missing in responses | `unmappedTargetPolicy = ReportingPolicy.ERROR` |

---

## 23. Cheat sheet

```java
// ---- JUnit + AssertJ + Mockito ----
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {
    @Mock OrderRepository repository;
    @Mock OrderEvents events;
    @Captor ArgumentCaptor<OrderPlaced> event;
    OrderService service;

    @BeforeEach void setUp() {
        service = new OrderService(repository, events,
                Clock.fixed(Instant.parse("2026-12-01T10:00:00Z"), ZoneOffset.UTC));
    }

    @Test void places() {
        when(repository.save(any())).thenAnswer(inv -> inv.getArgument(0));
        var order = service.place("c-1", List.of(new OrderItem("SKU-1", 2, new BigDecimal("10.00"))));
        assertThat(order.total()).isEqualByComparingTo("20.00");
        verify(events).publish(event.capture());
        assertThat(event.getValue().customerId()).isEqualTo("c-1");
    }

    @ParameterizedTest
    @CsvSource({"1, 10.00, 10.00", "3, 2.50, 7.50"})
    void lineTotal(int qty, BigDecimal price, BigDecimal expected) {
        assertThat(new OrderItem("S", qty, price).lineTotal()).isEqualByComparingTo(expected);
    }

    @Test void rejects() {
        assertThatThrownBy(() -> service.place("c-1", List.of()))
                .isInstanceOf(IllegalArgumentException.class).hasMessageContaining("items");
    }
}

// ---- Testcontainers ----
@Testcontainers class RepoIT {
    @Container static PostgreSQLContainer pg = new PostgreSQLContainer("postgres:17-alpine");
}

// ---- SLF4J ----
private static final Logger log = LoggerFactory.getLogger(OrderService.class);
log.info("Order {} placed, total {}", order.id(), order.total());
log.error("Failed for customer {}", customerId, e);
log.atInfo().setMessage("Order placed").addKeyValue("orderId", order.id()).log();
try (var c = MDC.putCloseable("orderId", id.toString())) { /* ... */ }

// ---- Jackson (2.x API) ----
static final ObjectMapper MAPPER = JsonMapper.builder()
        .addModule(new JavaTimeModule())
        .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)
        .disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES).build();
String json = MAPPER.writeValueAsString(response);
OrderResponse r = MAPPER.readValue(json, OrderResponse.class);
List<Order> list = MAPPER.readValue(json, new TypeReference<>() {});

// ---- Lombok / MapStruct ----
@Slf4j @Service @RequiredArgsConstructor class Svc { private final OrderRepository repo; }
@Mapper(componentModel = "spring", unmappedTargetPolicy = ReportingPolicy.ERROR)
interface OrderMapper { OrderResponse toResponse(Order order); }
```

| Task | Tool |
|---|---|
| Unit test | `@Test` + AssertJ `assertThat` |
| Same test, many inputs | `@ParameterizedTest` + `@CsvSource` / `@MethodSource` |
| Group scenarios | `@Nested` + `@DisplayName` |
| Temporary files | `@TempDir Path` |
| Replace a collaborator | Fake implementation, or `@Mock` + `when(...)` |
| Check an outgoing call | `verify(mock).method(args)` / `ArgumentCaptor` |
| Exception expected | `assertThatThrownBy(...)` |
| Compare objects field by field | `usingRecursiveComparison()` |
| Several assertions reported together | `SoftAssertions.assertSoftly` |
| Real database / broker | Testcontainers (`@Testcontainers` + `@Container`, or singleton) |
| Outbound HTTP | WireMock |
| Async result | Awaitility `await().untilAsserted(...)` |
| Architecture rules | ArchUnit |
| Logging API | SLF4J `LoggerFactory.getLogger` |
| Backend | Logback (`logback.xml`) or Log4j2 (`log4j2.xml`) |
| Per-request context in logs | MDC (`putCloseable`, filter) |
| JSON logs | Spring Boot structured logging, logstash-logback-encoder, Log4j2 `JsonTemplateLayout` |
| Capture logs in a test | Logback `ListAppender`, Boot `OutputCaptureExtension` |
| JSON (de)serialization | Jackson `JsonMapper` + records |
| Polymorphic JSON | `@JsonTypeInfo(use = NAME)` + `@JsonSubTypes` on a sealed interface |
| Immutable data | Records |
| Constructor injection / logger boilerplate | Lombok `@RequiredArgsConstructor`, `@Slf4j` |
| DTO <-> entity mapping | MapStruct `@Mapper` |

---

## 24. Official references

- [JUnit User Guide](https://docs.junit.org/current/overview.html)
- [JUnit website and release notes](https://junit.org/)
- [AssertJ documentation](https://assertj.github.io/doc/)
- [Mockito documentation (Javadoc of the Mockito class)](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html)
- [Mockito website](https://site.mockito.org/)
- [Testcontainers for Java](https://java.testcontainers.org/)
- [Testcontainers JUnit 5 integration](https://java.testcontainers.org/test_framework_integration/junit_5/)
- [SLF4J user manual](https://www.slf4j.org/manual.html)
- [SLF4J FAQ](https://www.slf4j.org/faq.html)
- [SLF4J legacy APIs and bridging](https://www.slf4j.org/legacy.html)
- [Logback manual](https://logback.qos.ch/manual/index.html)
- [Logback configuration](https://logback.qos.ch/manual/configuration.html)
- [Log4j 2 manual](https://logging.apache.org/log4j/2.x/manual/index.html)
- [Log4j 2 JSON Template Layout](https://logging.apache.org/log4j/2.x/manual/json-template-layout.html)
- [Spring Boot: Logging (including structured logging)](https://docs.spring.io/spring-boot/reference/features/logging.html)
- [Jackson project home (GitHub)](https://github.com/FasterXML/jackson)
- [Jackson databind documentation](https://github.com/FasterXML/jackson-databind)
- [Project Lombok features](https://projectlombok.org/features/)
- [Project Lombok changelog](https://projectlombok.org/changelog)
- [MapStruct reference guide](https://mapstruct.org/documentation/stable/reference/html/)
- [JaCoCo documentation](https://www.jacoco.org/jacoco/trunk/doc/)
- [Awaitility](http://www.awaitility.org/)
- [ArchUnit user guide](https://www.archunit.org/userguide/html/000_Index.html)
