# Spring Core and Spring Boot

Spring Framework is a dependency injection container plus a large set of integration modules (web, data, messaging, security). Spring Boot sits on top of it: it picks sensible defaults, configures beans automatically based on what is on the classpath, and packages the result as a self-contained, runnable application.
This guide covers the core container (beans, injection, scopes, configuration classes, conditions, profiles, properties, AOP, events, lifecycle), then Spring Boot (starters, how auto-configuration works and how to write your own, Actuator, DevTools, logging, testing slices) and finally packaging and running in production (executable and layered jars, container images, GraalVM native image, CDS and the JDK AOT cache, JVM flags). The examples use the **orders service** (`com.example.orders`) that runs through guides 05 to 10.

Versions are a snapshot as of December 2026: Java 25 LTS, Spring Boot 4.x, Spring Framework 7.x. Spring Boot 4 split its auto-configuration into many smaller modules and moved to Jackson 3; where that changes a package name or artifact, it is called out. The build itself (Maven/Gradle plugins, BOMs) is covered in [Build tools](03-build-tools-maven-gradle.md); test libraries in [Testing, logging and libraries](04-testing-logging-libraries.md); web and security in [Spring Web and Security](06-spring-web-and-security.md); persistence and messaging in [Spring Data and messaging](07-spring-data-and-messaging.md).

## Table of Contents

1. [Why Spring, and what Boot adds](#1-why-spring-and-what-boot-adds)
2. [The IoC container and beans](#2-the-ioc-container-and-beans)
3. [Dependency injection styles](#3-dependency-injection-styles)
4. [Choosing between candidates: qualifiers, primary, collections](#4-choosing-between-candidates-qualifiers-primary-collections)
5. [Bean scopes](#5-bean-scopes)
6. [Bean lifecycle](#6-bean-lifecycle)
7. [Java configuration: @Configuration and @Bean](#7-java-configuration-configuration-and-bean)
8. [Conditional beans](#8-conditional-beans)
9. [Profiles](#9-profiles)
10. [Externalized configuration and @ConfigurationProperties](#10-externalized-configuration-and-configurationproperties)
11. [Application events](#11-application-events)
12. [AOP: aspects and proxies](#12-aop-aspects-and-proxies)
13. [Other core features worth knowing](#13-other-core-features-worth-knowing)
14. [Spring Boot: the application class and starters](#14-spring-boot-the-application-class-and-starters)
15. [How auto-configuration works](#15-how-auto-configuration-works)
16. [Writing your own auto-configuration and starter](#16-writing-your-own-auto-configuration-and-starter)
17. [Logging configuration](#17-logging-configuration)
18. [Actuator](#18-actuator)
19. [The developer loop: DevTools, Docker Compose, Testcontainers](#19-the-developer-loop-devtools-docker-compose-testcontainers)
20. [Testing overview and slices](#20-testing-overview-and-slices)
21. [Packaging: executable and layered jars](#21-packaging-executable-and-layered-jars)
22. [Container images: buildpacks, Jib, Dockerfile](#22-container-images-buildpacks-jib-dockerfile)
23. [GraalVM native image and Spring AOT](#23-graalvm-native-image-and-spring-aot)
24. [Faster startup on the JVM: CDS and the AOT cache](#24-faster-startup-on-the-jvm-cds-and-the-aot-cache)
25. [Production JVM flags and runtime settings](#25-production-jvm-flags-and-runtime-settings)
26. [Legacy you will still see](#26-legacy-you-will-still-see)
27. [Common pitfalls](#27-common-pitfalls)
28. [Cheat sheet](#28-cheat-sheet)
29. [Official references](#29-official-references)

---

## 1. Why Spring, and what Boot adds

Any non-trivial application has objects that depend on other objects: a controller needs a service, the service needs a repository and a clock, the repository needs a `DataSource`. You can wire these by hand in `main`, and for small programs that is fine. Spring takes that job over:

- **Inversion of Control (IoC)**: you describe the objects (beans) and their dependencies; the container creates them in the right order, injects dependencies and manages their lifecycle.
- **Cross-cutting behaviour through proxies**: transactions, caching, security checks, retries and metrics are applied by wrapping beans, not by editing every method.
- **Integration modules**: one consistent programming model for HTTP, JDBC/JPA, messaging, scheduling, validation and so on.

Spring Framework alone still asks you to choose and configure everything: which server, which JSON library, how the `DataSource` is pooled, how logging is set up. **Spring Boot** removes that work:

| Concern | Spring Framework alone | With Spring Boot |
|---|---|---|
| Dependency versions | You pick and align every version | One BOM (`spring-boot-dependencies`) aligns hundreds of libraries |
| Infrastructure beans | Declared by hand (`DataSource`, `ObjectMapper`/`JsonMapper`, server) | Auto-configured from the classpath and properties, back off when you define your own |
| Configuration | Ad hoc property files | Ordered property sources, profiles, type-safe `@ConfigurationProperties` |
| Server | Deploy a WAR to an external Tomcat | Embedded Tomcat or Jetty inside an executable jar |
| Operations | Build it yourself | Actuator: health, metrics, info, probes |
| Packaging | WAR/EAR | Executable jar, layered jar, OCI image, native executable |

Boot is not a different framework: everything it does is plain Spring configuration that you could write yourself. Knowing the core container (sections 2 to 13) is what lets you understand, override and debug what Boot does (sections 14 to 25).

### What changed in Spring Boot 4 / Framework 7 (short version)

| Area | Change |
|---|---|
| Baseline | Java 17 minimum, Java 25 supported; Jakarta EE 11 (Servlet 6.1); Kotlin 2.x |
| Modularization | The single `spring-boot-autoconfigure` jar was split into many focused modules (`spring-boot-jdbc`, `spring-boot-webmvc`, ...), each with its own starter and test starter. Auto-configuration and test-slice annotations moved to new packages |
| Starters | Technology-named starters, e.g. `spring-boot-starter-webmvc` (the old `spring-boot-starter-web` name is deprecated but still works), plus matching `-test` starters |
| JSON | Jackson 3 is the default (`tools.jackson.*` packages; annotations stay in `com.fasterxml.jackson.annotation`). Jackson 2 support is deprecated |
| Null safety | Spring's APIs are annotated with JSpecify (`@Nullable`, `@NullMarked`) |
| Core | `BeanRegistrar` for programmatic registration; `@Retryable` / `@ConcurrencyLimit` resilience annotations in `spring-context`; API versioning in Spring MVC/WebFlux; HTTP interface client groups |
| Removed | Undertow support, `@MockBean`/`@SpyBean` (use `@MockitoBean`/`@MockitoSpyBean`), many deprecated APIs |

If you are upgrading, read the official Spring Boot 4.0 migration guide; the package moves mostly show up as broken imports that your IDE can fix.

---

## 2. The IoC container and beans

The container is an `ApplicationContext`. It reads **bean definitions** (from annotated classes, `@Bean` methods, or programmatic registration), instantiates the beans, resolves their dependencies, runs lifecycle callbacks and applies post-processors (which is how proxies for `@Transactional` and friends are created).

### What is a bean

A bean is just an object whose creation and lifecycle the container manages. It has:

| Property | Meaning |
|---|---|
| Name | Unique id in the context (default: class name in lower camel case, or the `@Bean` method name) |
| Type | The class or the declared return type of the `@Bean` method |
| Scope | How many instances exist (singleton by default, section 5) |
| Dependencies | Other beans it needs, injected by the container |
| Lifecycle callbacks | Init/destroy methods (section 6) |

### Declaring beans

There are three common ways:

```java
package com.example.orders;

// 1. Component scanning: annotate the class, Spring finds it under the scanned packages.
@Service
public class OrderService {
    private final OrderRepository repository;
    private final Clock clock;

    public OrderService(OrderRepository repository, Clock clock) {
        this.repository = repository;
        this.clock = clock;
    }
}
```

```java
// 2. @Bean methods in a @Configuration class: for classes you don't own
//    (library types) or that need non-trivial construction.
@Configuration(proxyBeanMethods = false)
public class TimeConfig {

    @Bean
    Clock clock() {
        return Clock.systemUTC();
    }
}
```

```java
// 3. Programmatic registration (Spring Framework 7): a BeanRegistrar registers
//    beans with code, useful when the set of beans depends on logic.
public class OrdersBeanRegistrar implements BeanRegistrar {

    @Override
    public void register(BeanRegistry registry, Environment env) {
        registry.registerBean("orderNumberGenerator", OrderNumberGenerator.class,
                spec -> spec.supplier(ctx -> new OrderNumberGenerator("ORD-")));
        if (env.matchesProfiles("dev")) {
            registry.registerBean(SampleDataLoader.class);
        }
    }
}

@Configuration
@Import(OrdersBeanRegistrar.class)
class RegistrarConfig { }
```

`BeanRegistrar` is new in Framework 7 and is the AOT/native-friendly replacement for most uses of `BeanDefinitionRegistryPostProcessor`. If your codebase is not on Framework 7 yet, stick to the first two styles.

### Stereotype annotations

All of these are `@Component` with a different name; some add behaviour.

| Annotation | Used for | Extra behaviour |
|---|---|---|
| `@Component` | Generic bean | None |
| `@Service` | Business logic | None (documentation only) |
| `@Repository` | Data access | Translates persistence exceptions into Spring's `DataAccessException` hierarchy |
| `@Controller` / `@RestController` | Web layer | Request mapping; `@RestController` adds `@ResponseBody` (see [Spring Web](06-spring-web-and-security.md)) |
| `@Configuration` | Holds `@Bean` methods | Optional CGLIB proxy for inter-bean calls (section 7) |

### Component scanning

`@SpringBootApplication` includes `@ComponentScan` for the package of the annotated class and all sub-packages. That is why the application class belongs in the root package:

```text
com.example.orders
├── OrdersApplication.java        <- @SpringBootApplication here
├── web/OrderController.java
├── service/OrderService.java
├── persistence/OrderRepository.java
└── config/TimeConfig.java
```

A class in `com.example.shared` would **not** be found. Either move it, add `@ComponentScan("com.example")` (rarely a good idea; it widens scanning), or import it explicitly with `@Import(SharedConfig.class)`.

### The context types you meet

| Type | Where |
|---|---|
| `AnnotationConfigApplicationContext` | Plain Spring, no web, created by hand |
| Boot's servlet web server context | `SpringApplication` with Spring MVC on the classpath |
| Boot's reactive web server context | `SpringApplication` with WebFlux and no Servlet stack |
| Test contexts | Created and cached by the Spring TestContext framework |

You rarely touch the context directly. Injecting `ApplicationContext` into a bean to look things up (`getBean`) is the service-locator anti-pattern; inject what you need instead.

Plain Spring without Boot, for reference:

```java
public static void main(String[] args) {
    try (var ctx = new AnnotationConfigApplicationContext(TimeConfig.class, OrderService.class)) {
        OrderService service = ctx.getBean(OrderService.class);
        // ...
    }
}
```

---

## 3. Dependency injection styles

Spring can inject through constructors, setters or fields. Use constructors.

| Style | How | Use it for |
|---|---|---|
| Constructor | Parameters of the (single) constructor | All mandatory dependencies. Default choice |
| Setter / method | `@Autowired` on a setter or any method | Optional dependencies, rare framework callbacks |
| Field | `@Autowired` on a field | Test classes only (`@Autowired MockMvc mvc;`) |

Why constructor injection wins:

- Fields can be `final`; the object is fully initialised once constructed.
- Dependencies are visible in one place; a constructor with eight parameters is a design smell you cannot hide.
- Unit tests construct the class with `new` and fakes, no Spring needed.
- Circular dependencies fail fast at startup instead of being silently patched with half-initialised objects.

With a single constructor, `@Autowired` is not needed. Records work too, which is handy for small beans:

```java
@Service
public class OrderService {

    private final OrderRepository repository;
    private final ApplicationEventPublisher events;
    private final Clock clock;

    // Single constructor: Spring uses it automatically.
    public OrderService(OrderRepository repository, ApplicationEventPublisher events, Clock clock) {
        this.repository = repository;
        this.events = events;
        this.clock = clock;
    }

    public Order place(CreateOrderRequest request) {
        var order = Order.create(request.customerId(), request.items(), clock.instant());
        var saved = repository.save(order);
        events.publishEvent(new OrderPlaced(saved.id(), saved.customerId(), saved.total()));
        return saved;
    }
}
```

If a class has several constructors, mark the one Spring should use with `@Autowired`.

Lombok's `@RequiredArgsConstructor` generates the same constructor; see [Lombok](04-testing-logging-libraries.md) for when it is still worth using.

### Optional and lazy dependencies

```java
@Service
public class InvoiceService {

    private final ObjectProvider<PdfRenderer> pdfRenderer;   // resolved on demand
    private final Optional<AuditSink> auditSink;              // may be absent

    public InvoiceService(ObjectProvider<PdfRenderer> pdfRenderer, Optional<AuditSink> auditSink) {
        this.pdfRenderer = pdfRenderer;
        this.auditSink = auditSink;
    }

    public byte[] render(Order order) {
        // getIfAvailable() returns null if no bean; getObject() throws.
        PdfRenderer renderer = pdfRenderer.getIfAvailable(PlainTextRenderer::new);
        auditSink.ifPresent(sink -> sink.record("invoice", order.id()));
        return renderer.render(order);
    }
}
```

| Need | Inject |
|---|---|
| Dependency may not exist | `Optional<T>` or `ObjectProvider<T>.getIfAvailable()` |
| Create lazily / per call (e.g. a prototype) | `ObjectProvider<T>` |
| Break an unavoidable cycle | `@Lazy` on the parameter (a lazy proxy). Better: redesign |
| All implementations | `List<T>` / `Map<String, T>` (section 4) |

### Circular dependencies

Spring Boot forbids circular references by default (`spring.main.allow-circular-references=false`). If A needs B and B needs A, startup fails with a message listing the cycle. Fixes, best first:

1. Extract the shared logic into a third bean both depend on.
2. Replace the direct call with an event (section 11).
3. Inject `ObjectProvider<B>` or `@Lazy B` in one of them.

Do not turn `allow-circular-references` on to make the error go away.

---

## 4. Choosing between candidates: qualifiers, primary, collections

When more than one bean matches the type being injected, Spring needs help.

```java
public interface PaymentGateway {
    PaymentResult charge(Order order);
}

@Component("stripe")
class StripeGateway implements PaymentGateway { /* ... */ }

@Component("invoice")
class InvoiceGateway implements PaymentGateway { /* ... */ }
```

Injecting `PaymentGateway` now fails with `NoUniqueBeanDefinitionException`. Options:

| Technique | Effect |
|---|---|
| `@Primary` on one bean | It wins whenever a single bean is required |
| `@Fallback` on one bean (Framework 6.2+) | It is used only if no other candidate exists |
| `@Qualifier("stripe")` at the injection point | Pick by name/qualifier |
| Custom qualifier annotation | Type-safe version of `@Qualifier` |
| Parameter name matches bean name | Works as a last resort; fragile (needs `-parameters`, breaks on rename) |
| Inject `List<PaymentGateway>` / `Map<String, PaymentGateway>` | Get all of them |

```java
@Service
class CheckoutService {

    private final PaymentGateway defaultGateway;
    private final Map<String, PaymentGateway> gatewaysByName;

    CheckoutService(@Qualifier("stripe") PaymentGateway defaultGateway,
                    Map<String, PaymentGateway> gatewaysByName) {
        this.defaultGateway = defaultGateway;
        this.gatewaysByName = gatewaysByName;   // {"stripe" -> ..., "invoice" -> ...}
    }

    PaymentResult pay(Order order, String method) {
        return gatewaysByName.getOrDefault(method, defaultGateway).charge(order);
    }
}
```

A custom qualifier reads better than strings scattered around:

```java
@Target({ElementType.FIELD, ElementType.PARAMETER, ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Qualifier
public @interface Card { }

@Component @Card
class StripeGateway implements PaymentGateway { /* ... */ }

// Injection point
CheckoutService(@Card PaymentGateway gateway) { /* ... */ }
```

### Ordering collections

Injected `List`s follow `@Order` / `Ordered` (lower value first). Use this for chains of validators, enrichers or filters:

```java
@Component @Order(10)
class StockCheck implements OrderValidator { /* ... */ }

@Component @Order(20)
class CreditCheck implements OrderValidator { /* ... */ }

@Service
class OrderValidation {
    private final List<OrderValidator> validators;  // [StockCheck, CreditCheck]
    OrderValidation(List<OrderValidator> validators) { this.validators = validators; }
}
```

---

## 5. Bean scopes

| Scope | Instances | Typical use |
|---|---|---|
| `singleton` (default) | One per container | Services, repositories, clients. Must be thread-safe (stateless or immutable state) |
| `prototype` | New instance each time it is requested | Stateful helpers, builders |
| `request` | One per HTTP request | Request-scoped context (prefer method parameters) |
| `session` | One per HTTP session | Session data in server-rendered apps |
| `application` | One per `ServletContext` | Rare |
| `websocket` | One per WebSocket session | Rare |
| `refresh` (Spring Cloud) | Recreated on config refresh | See [Microservices](09-microservices-spring-cloud.md) |

Singletons are shared by all threads. Keep them stateless; put per-request state in method parameters, not fields.

### Injecting a shorter-lived bean into a singleton

A singleton is created once, so a prototype or request-scoped bean injected into its constructor is also created once, which is usually not what you want. Fixes:

```java
// Option 1: ObjectProvider, ask for a fresh instance each time.
@Service
class ReportService {
    private final ObjectProvider<ReportBuilder> builders;   // ReportBuilder is @Scope("prototype")
    ReportService(ObjectProvider<ReportBuilder> builders) { this.builders = builders; }

    Report build(List<Order> orders) {
        ReportBuilder builder = builders.getObject();   // new instance every call
        orders.forEach(builder::add);
        return builder.build();
    }
}
```

```java
// Option 2: a scoped proxy. The singleton holds a proxy that delegates
// to the bean bound to the current request.
@Component
@RequestScope   // = @Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)
class RequestContext {
    private String tenantId;
    // getters/setters
}
```

Prefer explicit parameters over request-scoped beans in new code; they are easier to test and work the same with virtual threads and async code.

---

## 6. Bean lifecycle

For a singleton, the container does this in order:

1. Instantiate (constructor injection happens here).
2. Inject setter/field dependencies.
3. Call `*Aware` callbacks (`BeanNameAware`, `ApplicationContextAware`, ...).
4. `BeanPostProcessor.postProcessBeforeInitialization`.
5. Init callbacks: `@PostConstruct`, then `InitializingBean.afterPropertiesSet()`, then `@Bean(initMethod = ...)`.
6. `BeanPostProcessor.postProcessAfterInitialization` (proxies for AOP, `@Transactional`, `@Async` are created here).
7. Bean is in use.
8. On shutdown: `@PreDestroy`, then `DisposableBean.destroy()`, then `@Bean(destroyMethod = ...)`.

Step 6 matters: the object injected elsewhere may be a **proxy** around your instance, not the instance itself.

```java
@Component
class ExchangeRateCache {

    private final ExchangeRateClient client;
    private volatile Map<String, BigDecimal> rates = Map.of();

    ExchangeRateCache(ExchangeRateClient client) {
        this.client = client;
    }

    @PostConstruct   // jakarta.annotation.PostConstruct
    void warmUp() {
        rates = client.fetchAll();
    }

    @PreDestroy
    void close() {
        // release resources; not called for prototype beans
    }
}
```

`@Bean` methods infer a destroy method: a public `close()` or `shutdown()` method on the returned object is called automatically. Disable that with `@Bean(destroyMethod = "")` if the object is shared and must not be closed.

### Doing work at startup

| Need | Use |
|---|---|
| Initialise one bean's own state | Constructor or `@PostConstruct` |
| Run a task after the whole context is ready, before traffic | `ApplicationRunner` / `CommandLineRunner` bean |
| React when the app is ready to serve | `@EventListener(ApplicationReadyEvent.class)` |
| Start/stop something with the context (consumers, schedulers) | `SmartLifecycle` |

```java
@Component
class SampleDataLoader implements ApplicationRunner {

    private final OrderRepository repository;

    SampleDataLoader(OrderRepository repository) { this.repository = repository; }

    @Override
    public void run(ApplicationArguments args) {
        if (repository.count() == 0) {
            repository.save(Order.sample());
        }
    }
}
```

Avoid long or remote work in `@PostConstruct`: it blocks startup, runs before proxies exist (so `@Transactional` on the same bean does not apply) and a failure kills the context with a confusing stack trace.

### Graceful shutdown

Boot enables graceful shutdown of the web server by default: on `SIGTERM` it stops accepting new requests and waits for in-flight ones, up to a timeout.

```properties
server.shutdown=graceful
spring.lifecycle.timeout-per-shutdown-phase=30s
```

`SmartLifecycle` beans are stopped in reverse phase order, so message consumers can drain before the connection pool closes.

---

## 7. Java configuration: @Configuration and @Bean

Use `@Bean` methods for objects you cannot annotate (library classes) or that need construction logic.

```java
@Configuration(proxyBeanMethods = false)
public class OrdersConfig {

    @Bean
    Clock clock() {
        return Clock.systemUTC();
    }

    @Bean
    OrderNumberGenerator orderNumberGenerator(OrdersProperties props) {   // dependencies as parameters
        return new OrderNumberGenerator(props.numberPrefix());
    }

    @Bean
    ExecutorService reportExecutor() {
        return Executors.newVirtualThreadPerTaskExecutor();   // closed on shutdown via close()
    }
}
```

### `proxyBeanMethods`: full vs lite mode

By default (`proxyBeanMethods = true`) Spring subclasses the configuration class with CGLIB so that calling one `@Bean` method from another returns the singleton instead of creating a new object:

```java
@Configuration   // proxyBeanMethods = true
class FullModeConfig {
    @Bean Clock clock() { return Clock.systemUTC(); }
    @Bean OrderService orderService(OrderRepository repo) {
        return new OrderService(repo, clock());   // returns the singleton thanks to the proxy
    }
}
```

| Mode | Inter-bean method calls | Cost |
|---|---|---|
| `proxyBeanMethods = true` (default) | Return the container's singleton | CGLIB subclass; class cannot be `final` |
| `proxyBeanMethods = false` ("lite") | Plain Java calls: you get a **new** object | Faster startup, native-friendly |

Recommendation: use `proxyBeanMethods = false` and pass dependencies as `@Bean` method parameters instead of calling other `@Bean` methods. That is what Boot's own auto-configurations do.

### Composing configuration

```java
@Configuration(proxyBeanMethods = false)
@Import({TimeConfig.class, PaymentConfig.class})   // pull in other config classes explicitly
class OrdersModuleConfig { }
```

`@Import` also accepts `ImportSelector`, `ImportBeanDefinitionRegistrar` and (Framework 7) `BeanRegistrar` implementations. `@Enable...` annotations (`@EnableScheduling`, `@EnableCaching`, `@EnableAsync`) are just `@Import` in disguise.

### `@Bean` method details

| Attribute / pattern | Purpose |
|---|---|
| `@Bean("name")` | Explicit bean name (or aliases) |
| `@Bean(initMethod = "start", destroyMethod = "stop")` | Lifecycle methods on third-party objects |
| `@Bean(defaultCandidate = false)` (6.2+) | Bean only injected where explicitly qualified |
| `@Bean(autowireCandidate = false)` | Never injected by type |
| `static @Bean` | Required for `BeanFactoryPostProcessor` / `PropertySourcesPlaceholderConfigurer` so they are created early |
| `@Primary`, `@Fallback`, `@Qualifier`, `@Order`, `@Lazy`, `@Scope`, `@Profile`, `@Conditional...` | All work on `@Bean` methods too |

Declare the most specific return type you can (`HikariDataSource` rather than `Object`); type matching and conditions use the declared type before the bean is created.

---

## 8. Conditional beans

Conditions decide at startup whether a bean definition is registered. They are the mechanism behind Boot's auto-configuration (section 15), and you can use them in your own configuration.

### Core: `@Conditional`

```java
public class OnLinuxCondition implements Condition {
    @Override
    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
        return context.getEnvironment().getProperty("os.name", "").toLowerCase().contains("linux");
    }
}

@Bean
@Conditional(OnLinuxCondition.class)
FileWatcher nativeFileWatcher() { return new InotifyFileWatcher(); }
```

Writing raw `Condition` classes is rarely needed. Boot ships ready-made condition annotations:

| Annotation | Bean registered when |
|---|---|
| `@ConditionalOnProperty(name = "orders.audit.enabled", havingValue = "true")` | Property has that value (`matchIfMissing` controls the default) |
| `@ConditionalOnBooleanProperty("orders.audit.enabled")` (Boot 3.5+) | Shorter form for boolean flags |
| `@ConditionalOnClass(KafkaTemplate.class)` | Class is on the classpath |
| `@ConditionalOnMissingClass("...")` | Class is not on the classpath |
| `@ConditionalOnBean(DataSource.class)` | A bean of that type is already defined |
| `@ConditionalOnMissingBean` | No bean of the return type is defined yet (the "back off" rule) |
| `@ConditionalOnSingleCandidate(DataSource.class)` | Exactly one candidate (or one primary) |
| `@ConditionalOnWebApplication(type = SERVLET)` / `@ConditionalOnNotWebApplication` | Web application type |
| `@ConditionalOnResource("classpath:rules.yaml")` | Resource exists |
| `@ConditionalOnExpression("${a:false} and ${b:false}")` | SpEL is true (last resort) |
| `@ConditionalOnJava(JavaVersion.TWENTY_ONE)` | Running on at least that Java version |
| `@ConditionalOnThreading(Threading.VIRTUAL)` | Virtual threads are enabled (`spring.threads.virtual.enabled=true`) |
| `@ConditionalOnCloudPlatform(KUBERNETES)` | Running on that platform |

```java
@Configuration(proxyBeanMethods = false)
class AuditConfig {

    @Bean
    @ConditionalOnProperty(name = "orders.audit.sink", havingValue = "kafka")
    AuditSink kafkaAuditSink(KafkaTemplate<String, String> template) {
        return new KafkaAuditSink(template);
    }

    @Bean
    @ConditionalOnMissingBean(AuditSink.class)   // fallback when nothing else was defined
    AuditSink logAuditSink() {
        return new LogAuditSink();
    }
}
```

`@ConditionalOnBean` / `@ConditionalOnMissingBean` depend on registration order. They are reliable in auto-configuration classes (which are processed after user configuration) and unreliable in ordinary `@Configuration` classes. In your own code, prefer property or class conditions, or `@Fallback`.

To see which conditions matched and why, start with `--debug` (or `debug=true`) to print the **condition evaluation report**, or call the Actuator `conditions` endpoint.

---

## 9. Profiles

A profile is a named set of beans and properties that is active or not. Typical profiles: `dev`, `test`, `prod`, or capabilities like `kafka`, `local-auth`.

```java
@Configuration(proxyBeanMethods = false)
@Profile("dev")
class DevConfig {
    @Bean
    SampleDataLoader sampleDataLoader(OrderRepository repo) { return new SampleDataLoader(repo); }
}

@Bean
@Profile("!prod")   // expressions: !, &, |
PaymentGateway fakeGateway() { return new FakeGateway(); }
```

Activate profiles:

```bash
java -jar orders.jar --spring.profiles.active=prod
SPRING_PROFILES_ACTIVE=prod java -jar orders.jar
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
./gradlew bootRun --args='--spring.profiles.active=dev'
```

Profile-specific property files are loaded on top of the default ones: `application.yaml`, then `application-prod.yaml` overrides it.

```yaml
# application.yaml: profile groups expand one name into several
spring:
  profiles:
    group:
      prod: "prod-db,prod-kafka"
```

A single YAML file can hold several documents with `spring.config.activate.on-profile`:

```yaml
orders:
  max-items: 50
---
spring:
  config:
    activate:
      on-profile: prod
orders:
  max-items: 200
```

### Use profiles sparingly

| Good use | Bad use |
|---|---|
| Swap an in-memory fake for a real adapter in local dev | `if (env.acceptsProfiles("prod"))` scattered through business code |
| Load environment-specific property files | One profile per customer / tenant |
| Enable dev-only beans (sample data) | Different bean graphs per environment that are never tested together |

Prefer **properties** for values that differ per environment (URLs, sizes, flags) and keep the bean graph the same everywhere. The default profile (no profile active) should be a sensible local setup.

---

## 10. Externalized configuration and @ConfigurationProperties

Boot reads configuration from many sources into one `Environment`. Later sources override earlier ones. Simplified order, lowest to highest precedence:

1. Defaults set with `SpringApplication.setDefaultProperties`.
2. `@PropertySource` on `@Configuration` classes.
3. `application.properties` / `application.yaml` inside the jar.
4. Profile-specific `application-{profile}.yaml` inside the jar.
5. `application.yaml` outside the jar (`./config/`, current directory, `spring.config.additional-location`).
6. Profile-specific files outside the jar.
7. OS environment variables.
8. Java system properties (`-Dorders.max-items=10`).
9. `SPRING_APPLICATION_JSON`.
10. Command-line arguments (`--orders.max-items=10`).
11. Test properties (`@SpringBootTest(properties = ...)`, `@TestPropertySource`, `@DynamicPropertySource`).

The practical rule: defaults in `application.yaml` in the jar, environment-specific values from environment variables or mounted files at deploy time.

### Relaxed binding

The same property can be written several ways:

| Source | Form |
|---|---|
| Properties / YAML | `orders.max-items` (kebab case, recommended) |
| Environment variable | `ORDERS_MAXITEMS` or `ORDERS_MAX_ITEMS` (upper case, `_` for `.`, dashes dropped) |
| List index in env var | `ORDERS_ALLOWEDCOUNTRIES_0=IT` |
| System property | `-Dorders.max-items=50` |

### `@Value` vs `@ConfigurationProperties`

```java
// @Value: fine for one or two values, no validation, string-based
@Component
class Greeting {
    Greeting(@Value("${orders.greeting:Hello}") String greeting) { /* ... */ }
}
```

For anything more, bind a typed, validated record:

```java
package com.example.orders.config;

@ConfigurationProperties("orders")
@Validated
public record OrdersProperties(
        @NotBlank String numberPrefix,
        @Min(1) @Max(500) int maxItems,
        @DefaultValue("30s") Duration paymentTimeout,
        @DefaultValue("EUR") Currency currency,
        List<String> allowedCountries,
        @DefaultValue Notification notification) {

    public record Notification(
            @DefaultValue("false") boolean enabled,
            URI webhookUrl) { }
}
```

```yaml
orders:
  number-prefix: ORD-
  max-items: 100
  payment-timeout: 45s          # Duration: 45s, 500ms, PT1M, or plain number (ms)
  allowed-countries: [IT, DE, FR]
  notification:
    enabled: true
    webhook-url: https://hooks.example.com/orders
```

Register it, either by scanning or explicitly:

```java
@SpringBootApplication
@ConfigurationPropertiesScan   // finds all @ConfigurationProperties in the package tree
public class OrdersApplication { /* ... */ }

// or, per class:
@EnableConfigurationProperties(OrdersProperties.class)
```

Then inject it like any bean: `OrderService(OrdersProperties props)`.

| Feature | `@Value` | `@ConfigurationProperties` |
|---|---|---|
| Type-safe grouping | No | Yes |
| Relaxed binding | Limited | Full |
| Validation (`@Validated`) | No | Yes, fails at startup |
| IDE completion and docs | No | Yes, with `spring-boot-configuration-processor` |
| SpEL | Yes | No |
| Immutable (records) | n/a | Yes |

Add the configuration processor so IDEs offer completion for your own properties (it generates `META-INF/spring-configuration-metadata.json`):

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-configuration-processor</artifactId>
    <optional>true</optional>
</dependency>
```

On Gradle: `annotationProcessor("org.springframework.boot:spring-boot-configuration-processor")`. On recent Maven compiler plugin versions you may also need to list it under `annotationProcessorPaths`; see [Build tools](03-build-tools-maven-gradle.md).

### Importing extra configuration

```yaml
spring:
  config:
    import:
      - optional:file:./secrets.yaml           # optional: do not fail if missing
      - optional:configtree:/etc/config/        # Kubernetes-style mounted files: one file per property
```

`configtree:` reads a directory where each file name is a property name and the content is the value. This is how mounted Kubernetes Secrets are consumed without environment variables. Spring Cloud Config adds `configserver:` imports; see [Microservices](09-microservices-spring-cloud.md).

### Secrets

Never commit secrets to `application.yaml`. Use environment variables, mounted files (`configtree:`), or a secret store (Vault, cloud secret managers via Spring Cloud). Actuator's `env` and `configprops` endpoints sanitize values by default; keep it that way (`management.endpoint.env.show-values=never`).

---

## 11. Application events

Events decouple the code that does something from the code that reacts to it. In the orders service, placing an order publishes `OrderPlaced`; sending an email and updating statistics are listeners that `OrderService` does not know about.

```java
package com.example.orders;

// Any object can be an event; a record is ideal.
public record OrderPlaced(UUID orderId, UUID customerId, BigDecimal total) { }
```

```java
@Service
public class OrderService {
    private final ApplicationEventPublisher events;
    // ...
    @Transactional
    public Order place(CreateOrderRequest request) {
        var saved = repository.save(Order.create(/* ... */));
        events.publishEvent(new OrderPlaced(saved.id(), saved.customerId(), saved.total()));
        return saved;
    }
}
```

```java
@Component
class OrderNotifications {

    // Runs synchronously, in the publisher's thread and transaction.
    @EventListener
    void on(OrderPlaced event) {
        log.info("Order {} placed", event.orderId());
    }

    // Runs only after the publisher's transaction commits. If it rolls back, never runs.
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    void sendConfirmation(OrderPlaced event) {
        mailer.sendOrderConfirmation(event.orderId());
    }

    // Conditional listener with SpEL
    @EventListener(condition = "#event.total().compareTo(T(java.math.BigDecimal).valueOf(1000)) > 0")
    void bigOrder(OrderPlaced event) { /* alert sales */ }
}
```

| Listener | When it runs | Use for |
|---|---|---|
| `@EventListener` | Immediately, same thread, inside the caller's transaction | In-process reactions that must succeed or fail together with the caller |
| `@TransactionalEventListener` (default `AFTER_COMMIT`) | After commit | Side effects that must not happen if the transaction rolls back (emails, cache eviction) |
| `@EventListener` + `@Async` | On another thread | Slow side effects. Needs `@EnableAsync`; exceptions do not reach the publisher |

Things to know:

- A listener method can return an event (or a collection) to publish follow-up events.
- `@TransactionalEventListener` does nothing if there is no active transaction, unless `fallbackExecution = true`.
- Writing to the database from an `AFTER_COMMIT` listener needs a new transaction (`@Transactional(propagation = REQUIRES_NEW)`); see [Spring Data](07-spring-data-and-messaging.md).
- In-process events are lost if the JVM dies after commit. When another service must reliably receive `OrderPlaced`, use the transactional outbox pattern ([Spring Data and messaging](07-spring-data-and-messaging.md)). Spring Modulith provides a persistent event publication registry that does this for in-process listeners.

### Built-in lifecycle events

| Event | Published |
|---|---|
| `ApplicationStartingEvent` | Very early, before the context exists (register via `spring.factories`, not as a bean) |
| `ApplicationEnvironmentPreparedEvent` | Environment ready, context not created |
| `ContextRefreshedEvent` | Context refreshed (all singletons created) |
| `ApplicationStartedEvent` | Context refreshed, before runners |
| `ApplicationReadyEvent` | After runners; app is ready for traffic |
| `AvailabilityChangeEvent` | Liveness/readiness state changed (section 18) |
| `ContextClosedEvent` | Shutdown begins |

---

## 12. AOP: aspects and proxies

Aspect-oriented programming lets you apply behaviour (an **advice**) to many methods selected by a **pointcut**, without editing them. You use Spring AOP all the time, often without writing an aspect: `@Transactional`, `@Cacheable`, `@Async`, `@PreAuthorize`, `@Retryable`, `@Observed` are all implemented as proxies.

### How Spring AOP works

Spring creates a **proxy** around the bean during post-processing (section 6). Callers get the proxy; the proxy runs the advice and then calls your object.

| Proxy type | When | Limitation |
|---|---|---|
| CGLIB subclass | Default in Boot (`spring.aop.proxy-target-class=true`) | Cannot advise `final` classes or `final`/`private` methods |
| JDK dynamic proxy | When explicitly configured and the bean implements interfaces | Only interface methods are advised; injecting the concrete class fails |

The consequence that bites everyone: **self-invocation bypasses the proxy**.

```java
@Service
public class OrderService {

    public void placeAll(List<CreateOrderRequest> requests) {
        requests.forEach(this::place);   // calls 'this', not the proxy: NO transaction per order
    }

    @Transactional
    public Order place(CreateOrderRequest request) { /* ... */ }
}
```

Fixes: move `place` to another bean, put `@Transactional` on the outer method, or use `TransactionTemplate` explicitly. Proxying also does not apply to `private` methods, to objects you create with `new`, or to calls inside the constructor/`@PostConstruct`.

### Writing an aspect

Add `spring-boot-starter-aspectj` (Boot 4 name; in Boot 3 it is `spring-boot-starter-aop`). Spring uses AspectJ's annotation syntax but its own proxy-based runtime.

```java
package com.example.orders.support;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Timed {
    String value();
}
```

```java
@Aspect
@Component
class TimingAspect {

    private static final Logger log = LoggerFactory.getLogger(TimingAspect.class);

    // Around advice: wraps the call, can change arguments, result and exceptions.
    @Around("@annotation(timed)")
    Object time(ProceedingJoinPoint pjp, Timed timed) throws Throwable {
        long start = System.nanoTime();
        try {
            return pjp.proceed();
        } finally {
            log.info("{} took {} ms", timed.value(), (System.nanoTime() - start) / 1_000_000);
        }
    }

    // Pointcut reused by several advices: every public method in the service package.
    @Pointcut("execution(public * com.example.orders.service..*(..))")
    void serviceMethods() { }

    @AfterThrowing(pointcut = "serviceMethods()", throwing = "ex")
    void logFailure(JoinPoint jp, Exception ex) {
        log.warn("{} failed: {}", jp.getSignature().toShortString(), ex.toString());
    }
}
```

| Advice | Runs |
|---|---|
| `@Before` | Before the method |
| `@AfterReturning` | After normal return (can read the result) |
| `@AfterThrowing` | After an exception |
| `@After` | Always (like `finally`) |
| `@Around` | Wraps the call; most powerful, use when you need timing or control |

| Pointcut designator | Matches |
|---|---|
| `execution(* com.example..*Service.*(..))` | Method signatures |
| `within(com.example.orders.service..*)` | All methods of types in a package |
| `@annotation(com.example.Timed)` | Methods carrying an annotation |
| `@within(org.springframework.stereotype.Service)` | Methods of types carrying an annotation |
| `bean(orderService)` | A bean by name (Spring-specific) |
| `args(java.util.UUID, ..)` | Argument types |

### Order of proxies

When several aspects apply (e.g. `@Transactional` and your own), their order matters: a retry aspect should be outside the transaction so each attempt gets a fresh one. Control order with `@Order` on the aspect; the transaction advisor's order is set via `@EnableTransactionManagement(order = ...)`.

### When to write an aspect

Before writing one, check whether a built-in mechanism already covers it: Micrometer `@Observed`/`@Timed` for metrics, servlet filters or `HandlerInterceptor` for HTTP concerns, `@Retryable` for retries, events for decoupling. Aspects are invisible at the call site, so use them for genuinely cross-cutting technical concerns, not business rules.

Full AspectJ (compile-time or load-time weaving) removes the proxy limitations but adds build complexity; it is rarely needed in Boot applications.

---

## 13. Other core features worth knowing

### Scheduling

```java
@Configuration
@EnableScheduling
class SchedulingConfig { }

@Component
class StaleOrderJob {
    @Scheduled(fixedDelayString = "${orders.stale-check-interval:5m}")
    void cancelStaleOrders() { /* ... */ }

    @Scheduled(cron = "0 0 2 * * *", zone = "Europe/Rome")   // sec min hour day month weekday
    void nightlyReport() { /* ... */ }
}
```

Scheduled tasks run on one thread by default (`spring.task.scheduling.pool.size` to change it; with virtual threads enabled Boot uses a virtual-thread scheduler). With several instances of the service, every instance runs the job: use a lock (ShedLock) or a dedicated scheduler if it must run once.

### Async methods

```java
@Configuration
@EnableAsync
class AsyncConfig { }

@Service
class ReportService {
    @Async
    public CompletableFuture<Report> build(UUID customerId) {
        return CompletableFuture.completedFuture(doBuild(customerId));
    }
}
```

Boot configures the executor (`spring.task.execution.*`); with `spring.threads.virtual.enabled=true` it is backed by virtual threads. `@Async` has the same self-invocation limitation as all proxies. Concurrency fundamentals are in [Concurrency and the JVM](02-concurrency-and-jvm.md).

### Caching

```java
@Configuration
@EnableCaching
class CacheConfig { }

@Service
class CatalogService {
    @Cacheable(cacheNames = "products", key = "#sku")
    public Product find(String sku) { /* slow lookup */ }

    @CacheEvict(cacheNames = "products", key = "#product.sku()")
    public void update(Product product) { /* ... */ }
}
```

Boot auto-configures a cache provider from the classpath (Caffeine, Redis, JCache, or a simple `ConcurrentHashMap`). Configure with `spring.cache.type` and provider-specific properties.

### Resilience annotations (Framework 7)

Spring Framework 7 added basic resilience features to `spring-context`, so simple retry no longer needs the separate Spring Retry project:

```java
@Configuration
@EnableResilientMethods
class ResilienceConfig { }

@Component
class PaymentClient {
    // Up to 3 retries after the first attempt, exponential backoff 200ms, 400ms, 800ms
    @Retryable(maxRetries = 3, delay = 200, multiplier = 2, includes = IOException.class)
    public PaymentResult charge(Order order) { /* remote call */ }

    @ConcurrencyLimit(10)   // at most 10 concurrent invocations
    public Receipt receipt(UUID orderId) { /* ... */ }
}
```

These are in `org.springframework.resilience.annotation`. `maxRetries` counts retries after the initial attempt (default 3, with a 1 second delay, retrying on any exception); the other attributes are `includes`, `excludes`, `predicate`, `delay`, `jitter`, `multiplier` and `maxDelay`. `@Retryable(SomeException.class)` is shorthand for `includes`. Instead of `@EnableResilientMethods` you can register `RetryAnnotationBeanPostProcessor` or `ConcurrencyLimitBeanPostProcessor` individually. For circuit breakers, rate limiters and bulkheads use Resilience4j ([Microservices](09-microservices-spring-cloud.md)).

### SpEL

The Spring Expression Language appears in `@Value("#{...}")`, `@Cacheable(key = ...)`, `@EventListener(condition = ...)`, `@PreAuthorize(...)`. Keep expressions short; anything complex belongs in a bean method you call from the expression (`@PreAuthorize("@orderAccess.canRead(#id)")`).

### Resources and type conversion

- `ResourceLoader` / `@Value("classpath:templates/invoice.html") Resource template` load files from classpath, file system or URLs uniformly.
- `ConversionService` converts strings from properties and request parameters into types (`Duration`, `DataSize`, enums, `UUID`). Register custom `Converter<S, T>` beans to extend it.

### Null safety

Spring 7 annotates its APIs with JSpecify. If you add `@NullMarked` to your own packages (in `package-info.java`) and use a checker such as NullAway, you get compile-time null checks across your code and Spring's. Kotlin also picks the annotations up.

```java
@NullMarked
package com.example.orders;

import org.jspecify.annotations.NullMarked;
```

---

## 14. Spring Boot: the application class and starters

### The application class

```java
package com.example.orders;

@SpringBootApplication
@ConfigurationPropertiesScan
public class OrdersApplication {

    public static void main(String[] args) {
        SpringApplication.run(OrdersApplication.class, args);
    }
}
```

`@SpringBootApplication` combines three annotations:

| Annotation | Does |
|---|---|
| `@SpringBootConfiguration` | Marks the class as configuration (a specialised `@Configuration`); tests use it to find the root |
| `@EnableAutoConfiguration` | Imports auto-configuration candidates (section 15) |
| `@ComponentScan` | Scans this package and sub-packages |

`SpringApplication.run` decides the application type (servlet, reactive, none) from the classpath, prepares the `Environment`, creates the context, refreshes it, starts the embedded server and calls runners. You can customise it:

```java
public static void main(String[] args) {
    var app = new SpringApplication(OrdersApplication.class);
    app.setBannerMode(Banner.Mode.OFF);
    app.setDefaultProperties(Map.of("server.port", "8081"));
    app.run(args);
}
```

### Starters

A starter is a dependency-only artifact that pulls in a coherent set of libraries for one capability. Versions come from the Boot BOM, so you never write them.

| Starter (Boot 4 name) | Brings | Older name |
|---|---|---|
| `spring-boot-starter` | Core, logging (Logback), YAML | same |
| `spring-boot-starter-webmvc` | Spring MVC, embedded Tomcat, Jackson | `spring-boot-starter-web` |
| `spring-boot-starter-webflux` | WebFlux, Reactor Netty | same |
| `spring-boot-starter-jetty` | Jetty instead of Tomcat (exclude the Tomcat starter) | same |
| `spring-boot-starter-validation` | Hibernate Validator (Jakarta Bean Validation) | same |
| `spring-boot-starter-data-jpa` | Spring Data JPA, Hibernate, HikariCP | same |
| `spring-boot-starter-jdbc` | `JdbcClient`, HikariCP | same |
| `spring-boot-starter-security` | Spring Security | same |
| `spring-boot-starter-actuator` | Actuator, Micrometer | same |
| `spring-boot-starter-kafka` | Spring for Apache Kafka | none (`spring-kafka` added directly) |
| `spring-boot-starter-flyway` | Flyway with auto-configuration | none (`flyway-core` added directly) |
| `spring-boot-starter-test` | JUnit Jupiter, AssertJ, Mockito, Spring Test | same |
| `spring-boot-starter-webmvc-test` etc. | Test slices for one technology | part of `spring-boot-starter-test` |

Boot 4 introduced a starter for nearly every supported technology (including ones such as Flyway and Kafka that previously had none) and matching `-test` starters. Adding a library without its starter in Boot 4 may mean the auto-configuration module is missing, so prefer the starter. Test starters follow the pattern `spring-boot-starter-<technology>-test` (for example `spring-boot-starter-webmvc-test`, `spring-boot-starter-kafka-test`) and bring `spring-boot-starter-test` in transitively. The old starter names (`spring-boot-starter-web`, `spring-boot-starter-oauth2-client`, `spring-boot-starter-oauth2-resource-server`, ...) still resolve but are deprecated and will be removed in a future release; the full list is in the Boot reference ("Build Systems > Starters").

A minimal Maven setup (the parent provides plugin configuration and the BOM; see [Build tools](03-build-tools-maven-gradle.md) for BOM import without a parent):

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.2.0</version>   <!-- latest 4.x release as of December 2026 -->
</parent>

<properties>
    <java.version>25</java.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

Gradle (Kotlin DSL):

```kotlin
plugins {
    java
    id("org.springframework.boot") version "4.2.0"
    id("io.spring.dependency-management") version "1.1.7"   // or use platform(SpringBootPlugin.BOM_COORDINATES)
}

java { toolchain { languageVersion = JavaLanguageVersion.of(25) } }

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-webmvc")
    implementation("org.springframework.boot:spring-boot-starter-actuator")
    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}
```

Start new projects from [start.spring.io](https://start.spring.io) (or the IDE wizard); it always has the current starter names and plugin versions.

### Virtual threads

On Java 21+ one property switches Tomcat/Jetty request handling, `@Async`, scheduling and several clients to virtual threads:

```properties
spring.threads.virtual.enabled=true
```

This is the simplest way to get high concurrency for blocking code. Watch for pinning on old JDBC drivers and `synchronized` blocks in libraries (much reduced since Java 24, JEP 491), and for exhausting downstream pools (database connections) faster than before. Details in [Concurrency and the JVM](02-concurrency-and-jvm.md); when to prefer it over WebFlux is in [Spring Web](06-spring-web-and-security.md).

---

## 15. How auto-configuration works

Auto-configuration is ordinary `@Configuration` classes, shipped in Boot's jars, guarded by conditions. When the conditions match, their beans are registered; when you define your own bean of the same type, they back off.

The mechanism, step by step:

1. `@EnableAutoConfiguration` imports `AutoConfigurationImportSelector`.
2. The selector reads every `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` file on the classpath. Each line is the fully qualified name of an auto-configuration class.
3. Exclusions (`exclude`, `spring.autoconfigure.exclude`) are removed.
4. Candidates are sorted (`@AutoConfiguration(before = ..., after = ...)`, `@AutoConfigureOrder`).
5. They are processed **after** all user configuration, so `@ConditionalOnMissingBean` sees your beans.
6. Class-level conditions (`@ConditionalOnClass`) are evaluated cheaply from bytecode without loading the class; method-level conditions decide each bean.

A simplified view of what Boot does for the `DataSource`:

```java
@AutoConfiguration(before = SqlInitializationAutoConfiguration.class)
@ConditionalOnClass({ DataSource.class, EmbeddedDatabaseType.class })
@EnableConfigurationProperties(DataSourceProperties.class)
public class DataSourceAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean(DataSource.class)       // your own DataSource wins
    @ConditionalOnClass(HikariDataSource.class)
    HikariDataSource dataSource(DataSourceProperties properties) {
        return properties.initializeDataSourceBuilder().type(HikariDataSource.class).build();
    }
}
```

### Three ways to change what Boot configures

| Want | Do | Example |
|---|---|---|
| Different settings | Set properties | `spring.datasource.hikari.maximum-pool-size=20` |
| Tweak the auto-configured bean | Define a `*Customizer` bean | `JsonMapperBuilderCustomizer`, `RestClientCustomizer`, `WebServerFactoryCustomizer` |
| Replace it completely | Define your own bean of that type | Your own `DataSource` bean; Boot's backs off |
| Remove it | Exclude the auto-configuration | `spring.autoconfigure.exclude=...` or `@SpringBootApplication(exclude = ...)` |

Prefer properties, then customizers. Replacing a bean also drops everything Boot was configuring on it (metrics, properties binding), which is easy to forget.

```java
// Customizer: keep Boot's JSON mapper, add one setting (Jackson 3 in Boot 4).
@Bean
JsonMapperBuilderCustomizer ordersJson() {
    return builder -> builder.enable(SerializationFeature.INDENT_OUTPUT);
}
```

In Boot 3 / Jackson 2 the equivalent is `Jackson2ObjectMapperBuilderCustomizer`. For most Jackson settings the `spring.jackson.*` properties are enough. Jackson itself is covered in [Testing, logging and libraries](04-testing-logging-libraries.md).

### Seeing what happened

| Tool | Shows |
|---|---|
| `--debug` / `debug=true` | Condition evaluation report at startup: positive matches, negative matches, exclusions |
| Actuator `/actuator/conditions` | Same report at runtime |
| Actuator `/actuator/beans` | Every bean, its type, scope and dependencies |
| Actuator `/actuator/configprops` | Bound `@ConfigurationProperties` and their values (sanitized) |
| Actuator `/actuator/env` | All property sources in precedence order |
| `ApplicationContextRunner` (tests) | Run an auto-configuration in isolation (section 16) |

When "my bean is not being used", the condition report almost always explains it: either your bean prevented an auto-configured one, or a class/property condition did not match.

---

## 16. Writing your own auto-configuration and starter

Write one when several services share infrastructure set-up: a company-wide audit client, a standard `RestClient` with tracing and auth headers, common error handling. Do not write one for code that only one application uses; a normal `@Configuration` is simpler.

Conventional layout (one module is fine for internal use; split into `-autoconfigure` + `-starter` when publishing widely):

```text
orders-audit-spring-boot-starter/
├── src/main/java/com/example/audit/
│   ├── AuditClient.java
│   ├── AuditProperties.java
│   └── autoconfigure/AuditAutoConfiguration.java
└── src/main/resources/META-INF/spring/
    └── org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

Name it `<yourname>-spring-boot-starter`; the `spring-boot-*` prefix is reserved for Spring's own artifacts.

```java
package com.example.audit;

@ConfigurationProperties("example.audit")
public record AuditProperties(
        @DefaultValue("true") boolean enabled,
        URI endpoint,
        @DefaultValue("2s") Duration timeout) { }
```

```java
package com.example.audit.autoconfigure;

@AutoConfiguration
@ConditionalOnClass(AuditClient.class)
@ConditionalOnBooleanProperty(name = "example.audit.enabled", matchIfMissing = true)
@EnableConfigurationProperties(AuditProperties.class)
public class AuditAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean   // let applications provide their own AuditClient
    AuditClient auditClient(AuditProperties props, RestClient.Builder builder) {
        RestClient client = builder.baseUrl(props.endpoint().toString()).build();
        return new AuditClient(client, props.timeout());
    }
}
```

```text
# META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
com.example.audit.autoconfigure.AuditAutoConfiguration
```

Rules that keep auto-configurations well behaved:

- Use `@AutoConfiguration`, not `@Configuration`, and never let component scanning pick it up (keep it out of applications' scanned packages).
- Always guard beans with `@ConditionalOnMissingBean` so applications can override them.
- Put class-level `@ConditionalOnClass` on optional integrations; split integrations with other libraries into nested or separate classes so a missing class does not break loading.
- Use `proxyBeanMethods = false` semantics (the `@AutoConfiguration` default) and pass dependencies as method parameters.
- Order relative to Boot's own classes with `@AutoConfiguration(after = ...)` when you depend on their beans.
- Include `spring-boot-configuration-processor` so users get property completion. Add `spring-boot-autoconfigure-processor` too: it writes metadata that lets Boot skip non-matching candidates faster.

### Testing it

`ApplicationContextRunner` starts a tiny context with only the configurations you name; it is fast and ideal for condition logic:

```java
class AuditAutoConfigurationTest {

    private final ApplicationContextRunner runner = new ApplicationContextRunner()
            .withConfiguration(AutoConfigurations.of(AuditAutoConfiguration.class, RestClientAutoConfiguration.class))
            .withPropertyValues("example.audit.endpoint=http://localhost:9999");

    @Test
    void createsClientByDefault() {
        runner.run(ctx -> assertThat(ctx).hasSingleBean(AuditClient.class));
    }

    @Test
    void backsOffWhenDisabled() {
        runner.withPropertyValues("example.audit.enabled=false")
              .run(ctx -> assertThat(ctx).doesNotHaveBean(AuditClient.class));
    }

    @Test
    void usesUserDefinedClient() {
        runner.withBean(AuditClient.class, () -> mock(AuditClient.class))
              .run(ctx -> assertThat(ctx).hasSingleBean(AuditClient.class));
    }
}
```

`WebApplicationContextRunner` and `ReactiveWebApplicationContextRunner` do the same for web conditions. The package of `RestClientAutoConfiguration` differs between Boot 3 and 4 because of modularization; let the IDE resolve the import.

---

## 17. Logging configuration

Boot uses Commons Logging internally and routes everything through SLF4J to **Logback** by default (Log4j2 via `spring-boot-starter-log4j2`). The logging libraries themselves (SLF4J API, MDC, Logback vs Log4j2) are covered in [Testing, logging and libraries](04-testing-logging-libraries.md); this section is about what Boot configures.

### Levels and groups

```yaml
logging:
  level:
    root: info
    com.example.orders: debug
    org.springframework.web: info
    org.hibernate.SQL: debug          # log SQL statements
  group:
    persistence: "org.hibernate,org.springframework.jdbc,com.zaxxer.hikari"
  # level for the whole group
  # logging.level.persistence=warn
```

Built-in groups: `web` and `sql`. Levels can be changed at runtime through the Actuator `loggers` endpoint (section 18), which is invaluable in production.

### Files and rotation

```properties
logging.file.name=/var/log/orders/orders.log
logging.logback.rollingpolicy.max-file-size=50MB
logging.logback.rollingpolicy.max-history=7
```

In containers, log to the console only and let the platform collect stdout.

### Structured (JSON) logging

Since Boot 3.4, JSON logs need only a property, no encoder library:

```properties
logging.structured.format.console=ecs        # ecs | logstash | gelf
logging.structured.ecs.service.name=orders
```

MDC values (trace ids, your own keys) are included automatically. This is the recommended format when logs go to Elasticsearch, Loki or a cloud log service. Correlation with traces is covered in [Microservices](09-microservices-spring-cloud.md).

### Custom Logback configuration

If properties are not enough, add `logback-spring.xml` (not `logback.xml`, so Boot can process it and the `<springProfile>` / `<springProperty>` extensions work):

```xml
<configuration>
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>
    <include resource="org/springframework/boot/logging/logback/console-appender.xml"/>

    <springProfile name="!prod">
        <root level="INFO"><appender-ref ref="CONSOLE"/></root>
    </springProfile>

    <springProfile name="prod">
        <root level="WARN"><appender-ref ref="CONSOLE"/></root>
        <logger name="com.example.orders" level="INFO"/>
    </springProfile>
</configuration>
```

---

## 18. Actuator

Actuator adds operational endpoints: health, metrics, info, environment, loggers and more. Add `spring-boot-starter-actuator`.

### Exposure

All endpoints except `shutdown` are enabled, but over HTTP only `health` is exposed by default. Expose deliberately:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,metrics,loggers
  endpoint:
    health:
      show-details: when-authorized    # never | when-authorized | always
      probes:
        enabled: true                  # /actuator/health/liveness and /readiness (on by default on Kubernetes)
  server:
    port: 8081                         # separate port: not exposed through the public ingress
  info:
    env:
      enabled: true
```

| Endpoint | Shows / does | Expose in production? |
|---|---|---|
| `health` | Up/down, per-component details | Yes (details restricted) |
| `info` | Build, git, Java, OS, custom info | Yes |
| `prometheus` | Metrics in Prometheus format (needs `micrometer-registry-prometheus`) | Yes, to the scraper |
| `metrics` | Browse metrics by name | Internal only |
| `loggers` | View/change log levels at runtime | Internal, secured |
| `env`, `configprops` | Properties (values sanitized) | Internal, secured |
| `beans`, `conditions`, `mappings` | Context introspection | Dev / internal |
| `threaddump`, `heapdump` | JVM diagnostics | Internal, secured (heap dumps contain data) |
| `startup` | Startup steps timing (needs `BufferingApplicationStartup`) | Dev |
| `sbom` | Software bill of materials | Internal |
| `shutdown` | Graceful shutdown via HTTP | Almost never |

Secure Actuator with Spring Security: allow `health` and `info` publicly, require a role for the rest, or rely on a management port that is only reachable inside the cluster. See [Spring Web and Security](06-spring-web-and-security.md).

### Health

Boot contributes health indicators automatically (database, disk space, Kafka, Redis, ...). Add your own:

```java
@Component
class PaymentProviderHealth implements HealthIndicator {

    private final PaymentClient client;

    PaymentProviderHealth(PaymentClient client) { this.client = client; }

    @Override
    public Health health() {
        return client.ping()
                ? Health.up().withDetail("provider", "stripe").build()
                : Health.down().withDetail("provider", "stripe").build();
    }
}
```

The bean name minus `HealthIndicator`/`Health` suffix becomes the component name (`paymentProvider`). In Boot 4 `HealthIndicator` and `Health` moved to the `spring-boot-health` module (`org.springframework.boot.health.contributor`); in Boot 3 they are in `org.springframework.boot.actuate.health`.

Group indicators for Kubernetes probes. Liveness should almost never include external dependencies (a database outage should not restart every pod); readiness may:

```yaml
management:
  endpoint:
    health:
      group:
        readiness:
          include: readinessState,db
```

### Availability state

Boot tracks `LivenessState` and `ReadinessState`. Your code can change readiness, for example while warming a cache:

```java
@Component
class CacheWarmer {
    private final ApplicationEventPublisher events;

    CacheWarmer(ApplicationEventPublisher events) { this.events = events; }

    void warm() {
        AvailabilityChangeEvent.publish(events, this, ReadinessState.REFUSING_TRAFFIC);
        // ... load cache ...
        AvailabilityChangeEvent.publish(events, this, ReadinessState.ACCEPTING_TRAFFIC);
    }
}
```

### Info

```yaml
management:
  info:
    git:
      mode: full        # needs git.properties from the git-commit-id plugin
    java:
      enabled: true
info:
  app:
    team: orders-team
```

Generate `META-INF/build-info.properties` with the Boot Maven plugin's `build-info` goal or `springBoot { buildInfo() }` in Gradle to show version and build time.

### Metrics

Actuator auto-configures Micrometer with JVM, HTTP server/client, data source, cache and executor metrics. Add a registry (`micrometer-registry-prometheus`, `micrometer-registry-otlp`) to export them. Custom metrics:

```java
@Service
class OrderMetrics {
    private final Counter placed;

    OrderMetrics(MeterRegistry registry) {
        this.placed = Counter.builder("orders.placed").description("Orders placed").register(registry);
    }

    @EventListener
    void on(OrderPlaced event) { placed.increment(); }
}
```

Observability as a whole (metrics, traces, logs, the Observation API) is covered in [Microservices](09-microservices-spring-cloud.md).

### Custom endpoints

```java
@Component
@Endpoint(id = "orderstats")
class OrderStatsEndpoint {
    @ReadOperation
    Map<String, Long> stats() { return Map.of("open", 12L, "shipped", 340L); }
}
```

Exposed at `/actuator/orderstats` once included in `management.endpoints.web.exposure.include`.

---

## 19. The developer loop: DevTools, Docker Compose, Testcontainers

### DevTools

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <scope>runtime</scope>
    <optional>true</optional>
</dependency>
```

Gradle: `developmentOnly("org.springframework.boot:spring-boot-devtools")`.

| Feature | What it does |
|---|---|
| Automatic restart | When classes change on the classpath (after an IDE build), the app restarts in a second classloader, much faster than a cold start |
| LiveReload | Refreshes the browser on static resource changes (needs a browser extension) |
| Dev property defaults | Disables template caching, enables more web logging |
| Remote support | Restart a remote app (rarely used; never in production) |

DevTools is disabled automatically when running from a packaged jar (`java -jar`). Restarts reset in-memory state; for persistent local data use a real database container.

### Docker Compose support

Add `spring-boot-docker-compose` (development only) and a `compose.yaml` in the project root. On `bootRun` / `spring-boot:run` / IDE start, Boot runs `docker compose up`, waits for the containers, and creates connection details for recognised images (PostgreSQL, Kafka, Redis, RabbitMQ, ...), so you need no `spring.datasource.url`.

```yaml
# compose.yaml
services:
  postgres:
    image: postgres:17
    environment:
      POSTGRES_DB: orders
      POSTGRES_USER: orders
      POSTGRES_PASSWORD: secret
    ports:
      - "5432"
```

```properties
spring.docker.compose.lifecycle-management=start-only   # keep containers running between restarts
```

### Testcontainers at development time

Alternatively, reuse your test containers to run the app locally. Put a test-side `main` in `src/test/java`:

```java
@TestConfiguration(proxyBeanMethods = false)
class ContainersConfig {
    @Bean
    @ServiceConnection   // Boot derives the datasource URL, user and password from the container
    PostgreSQLContainer postgres() {
        return new PostgreSQLContainer("postgres:17");
    }
}

public class TestOrdersApplication {
    public static void main(String[] args) {
        SpringApplication.from(OrdersApplication::main).with(ContainersConfig.class).run(args);
    }
}
```

Run it with `./mvnw spring-boot:test-run` or `./gradlew bootTestRun`. The same `ContainersConfig` serves your integration tests. In Testcontainers 2.x the container class is `org.testcontainers.postgresql.PostgreSQLContainer` and is no longer generic; in 1.x it is `org.testcontainers.containers.PostgreSQLContainer<?>`. Testcontainers itself is covered in [Testing](04-testing-logging-libraries.md).

| Option | Pros | Cons |
|---|---|---|
| Docker Compose support | Plain `compose.yaml` that non-Java tools can use too | Separate from test setup |
| Testcontainers at dev time | One definition for tests and local runs | Containers defined in Java only |
| Locally installed services | No Docker | Version drift between developers |

---

## 20. Testing overview and slices

Test libraries (JUnit, AssertJ, Mockito, Testcontainers) are covered in [Testing, logging and libraries](04-testing-logging-libraries.md). Here is how Spring Boot tests are layered.

| Level | Tool | Starts | Speed |
|---|---|---|---|
| Unit | Plain JUnit, `new OrderService(fakeRepo, ...)` | Nothing | Milliseconds |
| Slice | `@WebMvcTest`, `@DataJpaTest`, `@JsonTest`, ... | Only the beans for one layer | About a second |
| Auto-config | `ApplicationContextRunner` | Named configurations only | Fast |
| Integration | `@SpringBootTest` (+ Testcontainers) | Full context, optionally a real server | Seconds |

Most logic should be tested with plain unit tests; constructor injection makes that trivial. Use slices for framework wiring (mappings, JSON, queries) and a few `@SpringBootTest`s for end-to-end flows.

### Common slices

| Annotation | Loads | Typical companions |
|---|---|---|
| `@WebMvcTest(OrderController.class)` | MVC infrastructure, the controller, advice, filters, Jackson, Security | `MockMvcTester` / `MockMvc`, `@MockitoBean` for services |
| `@WebFluxTest` | WebFlux equivalents | `WebTestClient` |
| `@DataJpaTest` | JPA, repositories, `DataSource`, Flyway; transactional, rolled back | `TestEntityManager`, Testcontainers |
| `@JdbcTest` / `@DataJdbcTest` | JDBC only | |
| `@JsonTest` | Jackson and `JacksonTester` | |
| `@RestClientTest` | `RestClient`/`RestTemplate` builders, `MockRestServiceServer` | |
| `@DataMongoTest`, `@DataRedisTest`, ... | Other stores | |

In Boot 4 each slice lives in its technology's test module (for example `@WebMvcTest` in `spring-boot-webmvc-test`, package `org.springframework.boot.webmvc.test.autoconfigure`). Use the matching `-test` starter, or the all-in-one `spring-boot-starter-test`, and let the IDE fix imports when upgrading.

Web-layer tests are shown in depth in [Spring Web and Security](06-spring-web-and-security.md#14-testing-the-web-layer); repository tests in [Spring Data](07-spring-data-and-messaging.md).

### `@SpringBootTest`

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Import(ContainersConfig.class)         // real PostgreSQL through @ServiceConnection
class PlaceOrderIT {

    @Autowired OrderService orderService;

    @MockitoBean                         // replace one bean with a Mockito mock
    PaymentGateway paymentGateway;

    @Test
    void placesOrder() {
        given(paymentGateway.charge(any())).willReturn(PaymentResult.ok());
        var order = orderService.place(new CreateOrderRequest(CUSTOMER_ID, List.of(ITEM)));
        assertThat(order.status()).isEqualTo(OrderStatus.NEW);
    }
}
```

| `webEnvironment` | Meaning |
|---|---|
| `MOCK` (default) | Web context without a real server; use `MockMvc` |
| `RANDOM_PORT` | Real server on a random port; inject `@LocalServerPort`, use `RestTestClient`/`WebTestClient` |
| `DEFINED_PORT` | Real server on `server.port` |
| `NONE` | No web context |

### Context caching

Spring caches test contexts and reuses them between test classes with the **same configuration**. Every distinct combination of `@MockitoBean`s, properties, profiles and `@Import`s creates a new context, which is the main cause of slow test suites. Keep a few shared base configurations, avoid `@DirtiesContext`, and prefer `@MockitoBean` declared in a shared base class over per-class variations.

### Test properties

```java
@SpringBootTest(properties = "orders.max-items=5")
@ActiveProfiles("test")
class LimitsIT {

    @DynamicPropertySource   // values known only at runtime (e.g. a container port without @ServiceConnection)
    static void props(DynamicPropertyRegistry registry) {
        registry.add("payment.base-url", () -> "http://localhost:" + wireMock.port());
    }
}
```

---

## 21. Packaging: executable and layered jars

### The executable ("fat") jar

The Boot Maven/Gradle plugin repackages your jar so it contains your classes, all dependency jars (nested, unmodified) and a small launcher:

```text
orders.jar
├── META-INF/MANIFEST.MF            Main-Class: org.springframework.boot.loader.launch.JarLauncher
│                                   Start-Class: com.example.orders.OrdersApplication
├── org/springframework/boot/loader/...   (the launcher)
└── BOOT-INF/
    ├── classes/                    your code and resources
    ├── lib/                        dependency jars
    ├── classpath.idx
    └── layers.idx
```

```bash
./mvnw clean package            # target/orders-1.0.0.jar (plus the plain jar as *.jar.original)
./gradlew bootJar               # build/libs/orders-1.0.0.jar
java -jar target/orders-1.0.0.jar --spring.profiles.active=prod
```

Gradle also builds a plain jar (`-plain.jar`) by default; disable it with `tasks.jar { enabled = false }` if it confuses your pipeline.

### WAR deployment

If you must deploy to an external servlet container, package as `war`, mark the server starter as `provided`, and extend `SpringBootServletInitializer`. The container must support Servlet 6.1 / Jakarta EE 11 for Boot 4 (for example Tomcat 11). New services should use the executable jar.

### Layered jars

Container images are built from layers; a layer is reused if it did not change. A fat jar is one blob, so changing one class invalidates 80 MB of dependencies. Boot's `layers.idx` splits the jar into layers ordered from least to most frequently changing:

| Layer | Contains |
|---|---|
| `dependencies` | Release dependency jars |
| `spring-boot-loader` | The launcher classes |
| `snapshot-dependencies` | `-SNAPSHOT` dependencies |
| `application` | Your classes and resources |

Extract with the `tools` jar mode (Boot 3.3+):

```bash
java -Djarmode=tools -jar orders.jar extract --layers --destination extracted
ls extracted
# application  dependencies  snapshot-dependencies  spring-boot-loader
```

Without `--layers`, `extract` produces a plain `application.jar` plus `lib/`, which is also the format CDS and the AOT cache need (section 24). Older docs use `-Djarmode=layertools ... extract`, which is the pre-3.3 form.

You can define custom layers (for example a separate layer for your company's shared libraries) in the plugin configuration; see the Boot Maven/Gradle plugin reference.

---

## 22. Container images: buildpacks, Jib, Dockerfile

| Approach | How | Pros | Cons |
|---|---|---|---|
| Cloud Native Buildpacks | `spring-boot:build-image` / `bootBuildImage` | No Dockerfile; good defaults (JRE, memory calculator, non-root user, CDS option, SBOM); easy rebasing for OS patches | Needs Docker daemon; less control; first build is slow |
| Jib | Maven/Gradle plugin | No Docker daemon needed; very fast, reproducible; pushes straight to a registry | Separate plugin; less control over the OS layer |
| Dockerfile | Multi-stage build with extracted layers | Full control; uses standard tooling | You maintain base images, user, JVM flags |

### Buildpacks

```bash
./mvnw spring-boot:build-image -Dspring-boot.build-image.imageName=registry.example.com/orders:1.0.0
./gradlew bootBuildImage --imageName=registry.example.com/orders:1.0.0
```

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <configuration>
        <image>
            <name>registry.example.com/orders:${project.version}</name>
            <env>
                <BP_JVM_VERSION>25</BP_JVM_VERSION>
                <BP_JVM_CDS_ENABLED>true</BP_JVM_CDS_ENABLED>   <!-- train a CDS archive at build time -->
            </env>
        </image>
    </configuration>
</plugin>
```

```kotlin
tasks.bootBuildImage {
    imageName = "registry.example.com/orders:${project.version}"
    environment = mapOf("BP_JVM_VERSION" to "25")
}
```

The Paketo Java buildpack sets heap size with a memory calculator based on the container limit; override with `JAVA_TOOL_OPTIONS` or `BPL_JVM_*` variables at runtime.

### Jib

```xml
<plugin>
    <groupId>com.google.cloud.tools</groupId>
    <artifactId>jib-maven-plugin</artifactId>
    <version>3.5.3</version>
    <configuration>
        <from><image>eclipse-temurin:25-jre</image></from>
        <to><image>registry.example.com/orders:${project.version}</image></to>
        <container>
            <jvmFlags><jvmFlag>-XX:MaxRAMPercentage=75</jvmFlag></jvmFlags>
            <user>1000</user>
        </container>
    </configuration>
</plugin>
```

```bash
./mvnw compile jib:build          # push to the registry, no Docker daemon
./mvnw compile jib:dockerBuild    # load into the local Docker daemon
```

Jib builds its own layers from the Maven/Gradle classpath (it does not use the fat jar) and runs the main class directly.

### Dockerfile with extracted layers

```dockerfile
# Stage 1: extract layers from the Boot jar
FROM eclipse-temurin:25-jre AS builder
WORKDIR /builder
COPY target/*.jar application.jar
RUN java -Djarmode=tools -jar application.jar extract --layers --destination extracted

# Stage 2: runtime image, copy layers from least to most frequently changing
FROM eclipse-temurin:25-jre
RUN useradd --system --uid 1000 app
USER app
WORKDIR /application
COPY --from=builder /builder/extracted/dependencies/ ./
COPY --from=builder /builder/extracted/spring-boot-loader/ ./
COPY --from=builder /builder/extracted/snapshot-dependencies/ ./
COPY --from=builder /builder/extracted/application/ ./
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError"
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "application.jar"]
```

Use a JRE (not JDK) base image, run as a non-root user, and pass configuration through environment variables. Kubernetes specifics (probes, config maps, resources) are in [Microservices](09-microservices-spring-cloud.md).

---

## 23. GraalVM native image and Spring AOT

A native image is your application compiled ahead of time into a standalone executable. GraalVM performs a closed-world analysis: only code reachable at build time is included.

| | JVM (JIT) | Native image |
|---|---|---|
| Startup | Seconds (less with CDS/AOT cache) | Tens of milliseconds |
| Memory (RSS) | Higher | Much lower |
| Peak throughput | Best (JIT optimises with runtime profiles) | Lower, unless using PGO (Oracle GraalVM) |
| Build time | Seconds | Minutes, several GB of RAM |
| Dynamic features (reflection, proxies, resources) | Free | Need hints known at build time |
| Profiles / `@ConditionalOnProperty` at runtime | Evaluated at startup | **Fixed at build time** |
| Diagnostics | Full JVM tooling (JFR, jcmd, agents) | Reduced (JFR partially supported) |
| Good fit | Long-running services, high throughput | Scale-to-zero, serverless, CLIs, many small instances |

### How Spring makes it work: AOT processing

At build time, Spring's **AOT engine** starts the application context far enough to evaluate configuration, then generates:

- Java source that registers bean definitions directly (no classpath scanning or condition evaluation at runtime).
- **Runtime hints** (`reflect-config`, `resource-config`, `proxy-config` and so on) for GraalVM.

Consequence: the bean graph is frozen. `@Profile` and `@ConditionalOn...` are evaluated at build time; property **values** can still change at runtime, but properties that switch beans on or off cannot.

### Building

Maven (with `spring-boot-starter-parent`, which defines a `native` profile) and the GraalVM Native Build Tools plugin:

```xml
<plugin>
    <groupId>org.graalvm.buildtools</groupId>
    <artifactId>native-maven-plugin</artifactId>
</plugin>
```

```bash
./mvnw -Pnative native:compile          # needs a local GraalVM (or Liberica NIK) for Java 25
./mvnw -Pnative spring-boot:build-image # builds the native image inside a buildpack, no local GraalVM
./mvnw -PnativeTest test                # run tests as a native image
```

Gradle:

```kotlin
plugins {
    id("org.springframework.boot") version "4.2.0"
    id("org.graalvm.buildtools.native") version "1.1.18"   // the Native Build Tools version Boot 4.2.0 manages
}
```

```bash
./gradlew nativeCompile      # build/native/nativeCompile/orders
./gradlew bootBuildImage     # native image when the GraalVM plugin is applied
./gradlew nativeTest
```

### Hints for your own code

Most Spring and well-known libraries ship hints (Spring's own, plus the GraalVM reachability metadata repository). Your code needs hints when it uses reflection, resources or proxies that the analysis cannot see:

```java
// Register classes serialised by reflection (e.g. JSON payloads not used as controller types)
@Configuration(proxyBeanMethods = false)
@RegisterReflectionForBinding({OrderPlaced.class, LegacyOrderPayload.class})
@ImportRuntimeHints(OrdersHints.class)
class NativeConfig { }

class OrdersHints implements RuntimeHintsRegistrar {
    @Override
    public void registerHints(RuntimeHints hints, ClassLoader classLoader) {
        hints.resources().registerPattern("templates/*.html");
        hints.reflection().registerType(Order.class, MemberCategory.values());
    }
}
```

The GraalVM tracing agent (`-agentlib:native-image-agent`) can record what your tests use and generate configuration as a starting point.

### Running AOT code on the JVM

The AOT-generated code also works on the JVM and shaves some startup time:

```bash
./mvnw -Pnative package                       # runs process-aot and packages the generated code
java -Dspring.aot.enabled=true -jar target/orders.jar
```

---

## 24. Faster startup on the JVM: CDS and the AOT cache

If native image is too restrictive, the JVM itself can start much faster by reusing work from a training run.

| Technique | Java version | What is cached |
|---|---|---|
| CDS (Class Data Sharing), AppCDS | 10+ (default CDS for JDK classes since 12) | Parsed and verified classes |
| AOT cache (Project Leyden, JEP 483) | 24+ | Classes loaded and linked |
| AOT command-line ergonomics (JEP 514) | 25 | One-step training: `-XX:AOTCacheOutput` |
| AOT method profiling (JEP 515) | 25 | Method profiles, so the JIT warms up faster |

Both techniques require the **extracted** layout (a plain `application.jar` with `lib/` next to it), not the nested fat jar, and the same JVM and classpath at training and at runtime.

Spring Boot helps with a training run that starts the context and exits immediately:

```bash
# Extract (no --layers): application.jar + lib/
java -Djarmode=tools -jar orders.jar extract --destination app
cd app

# CDS (any modern JDK)
java -XX:ArchiveClassesAtExit=app.jsa -Dspring.context.exit=onRefresh -jar application.jar
java -XX:SharedArchiveFile=app.jsa -jar application.jar

# AOT cache (Java 25, one-step training)
java -XX:AOTCacheOutput=app.aot -Dspring.context.exit=onRefresh -jar application.jar
java -XX:AOTCache=app.aot -jar application.jar
```

`-Dspring.context.exit=onRefresh` stops after the context refresh, so the training run does not need databases or brokers to be reachable (beans are created, but lifecycle components such as consumers are not started). A training run that exercises real traffic produces a better cache but is harder to automate.

Typical results: CDS cuts startup by roughly a third, the AOT cache more. Combining the AOT cache with Spring AOT on the JVM (`spring.aot.enabled=true`) gives the best JVM startup. Measure with your own application; numbers vary widely. The JVM side of these options is described in [Concurrency and the JVM](02-concurrency-and-jvm.md).

In a Dockerfile, do the training run in the image build stage after extracting, so the archive matches the runtime JVM exactly. Buildpacks can do it for you with `BP_JVM_CDS_ENABLED=true`.

---

## 25. Production JVM flags and runtime settings

Modern JVMs are container-aware: they read the cgroup memory and CPU limits. The defaults are tuned for a desktop, though (heap = 25% of RAM), which wastes most of a container's memory.

| Flag | Why |
|---|---|
| `-XX:MaxRAMPercentage=75` | Heap as a share of the container limit; leave room for metaspace, thread stacks, direct buffers, code cache |
| `-XX:InitialRAMPercentage=50` (optional) | Avoid heap growth pauses at startup |
| `-XX:+ExitOnOutOfMemoryError` | Crash fast on OOM so the orchestrator restarts the pod, instead of limping on |
| `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps` | Capture evidence (mount a volume; dumps can be large and contain data) |
| `-XX:+UseG1GC` | Default for most server configurations; good balance |
| `-XX:+UseZGC` | Very low pause times with large heaps (generational by default since Java 23) |
| `-XX:+UseSerialGC` | Small containers (< 2 CPUs, < 1-2 GB); the JVM may choose it automatically there |
| `-XX:ActiveProcessorCount=N` | Override the CPU count when the CPU limit is fractional or absent |
| `-XX:+UseCompactObjectHeaders` | Java 25 (JEP 519, product feature, off by default): smaller object headers, less heap |
| `-Xlog:gc*:file=/logs/gc.log:time,uptime:filecount=5,filesize=10m` | GC logs for troubleshooting |
| `-XX:StartFlightRecording=...` | Continuous JFR recording with low overhead |

Pass flags through `JAVA_TOOL_OPTIONS` (read by every JVM, including buildpack images) or directly in the `ENTRYPOINT`. GC selection and tuning in depth: [Concurrency and the JVM](02-concurrency-and-jvm.md).

Application-level settings worth reviewing before production:

```yaml
server:
  shutdown: graceful
  tomcat:
    threads:
      max: 200                  # irrelevant for request handling when virtual threads are on
    connection-timeout: 5s
spring:
  threads:
    virtual:
      enabled: true
  lifecycle:
    timeout-per-shutdown-phase: 30s
  datasource:
    hikari:
      maximum-pool-size: 20     # with virtual threads, this pool becomes the real concurrency limit
  jpa:
    open-in-view: false         # see Spring Data guide
management:
  server:
    port: 8081
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
logging:
  structured:
    format:
      console: ecs
```

Checklist:

- Health probes wired to Kubernetes liveness/readiness (section 18).
- Graceful shutdown on, with a `preStop` delay so the load balancer stops sending traffic first.
- Actuator on a separate port or secured.
- JSON logs to stdout; metrics exported; traces sampled.
- Heap sized as a percentage, OOM exits the process.
- No secrets in images or in `application.yaml`.

---

## 26. Legacy you will still see

| You see | It is | Today |
|---|---|---|
| `applicationContext.xml`, `<bean id="..." class="...">`, `<context:component-scan>` | XML configuration | `@Configuration` / component scanning. XML still works via `@ImportResource` |
| `@Autowired` on fields everywhere | Field injection | Constructor injection |
| `javax.annotation.PostConstruct`, `javax.servlet.*`, `javax.persistence.*` | Java EE namespaces (Boot 2 and earlier) | `jakarta.*` since Boot 3 |
| `META-INF/spring.factories` with `EnableAutoConfiguration=...` | Pre-2.7 auto-configuration registration | `AutoConfiguration.imports` file; the `spring.factories` key for auto-config is ignored since Boot 3 |
| `@Configuration` on auto-configuration classes | Pre-2.7 style | `@AutoConfiguration` |
| `@ConstructorBinding` on a properties class | Boot 2.x constructor binding | Not needed for records/single-constructor classes |
| `spring.profiles: prod` inside a YAML document | Boot 2.3 and earlier | `spring.config.activate.on-profile` |
| `bootstrap.yml` | Spring Cloud bootstrap context | `spring.config.import` |
| `@MockBean`, `@SpyBean` | Boot test mocks | `@MockitoBean`, `@MockitoSpyBean` (removed in Boot 4) |
| `@RunWith(SpringRunner.class)` | JUnit 4 | JUnit Jupiter: `@SpringBootTest` already includes `@ExtendWith(SpringExtension.class)` |
| `spring-boot-starter-web` | Boot 3 starter name | `spring-boot-starter-webmvc` (old name deprecated in Boot 4) |
| `Jackson2ObjectMapperBuilderCustomizer`, `com.fasterxml.jackson.databind.ObjectMapper` beans | Jackson 2 | Jackson 3 `JsonMapper` and `JsonMapperBuilderCustomizer` in Boot 4 |
| `-Djarmode=layertools` | Layer extraction before Boot 3.3 | `-Djarmode=tools extract --layers` |
| `org.springframework.boot.loader.JarLauncher` in manifests | Pre-3.2 loader package | `org.springframework.boot.loader.launch.JarLauncher` |
| "Fully executable" jar with embedded launch script (`<executable>true</executable>`) | Run jar as an init.d/systemd service | Run `java -jar` from a systemd unit or a container; dropped in Boot 4 |
| Undertow (`spring-boot-starter-undertow`) | Alternative servlet container | Not supported in Boot 4; use Tomcat or Jetty |
| Spring Retry (`@EnableRetry`, `org.springframework.retry`) | Separate retry project | Framework 7's built-in `@Retryable`; Boot 4 no longer manages the Spring Retry version, so existing users must declare it explicitly |
| `@EnableGlobalMethodSecurity`, `WebSecurityConfigurerAdapter` | Old security config | See [Spring Web and Security](06-spring-web-and-security.md#23-legacy-you-will-still-see) |

---

## 27. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Application class not in the root package | Controllers/services "not found", `NoSuchBeanDefinitionException` | Put `@SpringBootApplication` in the top package |
| Two beans of the same type | `NoUniqueBeanDefinitionException` at startup | `@Primary`, `@Qualifier`, or inject `List<T>` |
| Calling a `@Transactional`/`@Async`/`@Cacheable` method from the same class | Annotation silently ignored | Call through another bean; restructure |
| Annotations on `private` or `final` methods, or `final` classes | Proxy cannot intercept; no effect | Make methods public and non-final |
| Mutable fields in singletons | Race conditions under load | Keep singletons stateless; use method parameters |
| Prototype/request bean injected into a singleton constructor | Same instance reused forever | `ObjectProvider<T>` or scoped proxy |
| Circular dependency | `BeanCurrentlyInCreationException` / "relying upon circular references is discouraged" | Extract a third bean or use events; do not enable `allow-circular-references` |
| `@ConditionalOnMissingBean` in regular `@Configuration` | Works or not depending on scan order | Use it only in auto-configurations; use `@Fallback` or property conditions |
| Defining your own bean to change one setting | Boot's auto-configured extras (metrics, properties) disappear | Use properties or a `*Customizer` bean |
| `@Value` typos | `IllegalArgumentException: Could not resolve placeholder` or silent default | `@ConfigurationProperties` + `@Validated` |
| Env var not applied | Property keeps the file value | Use the canonical form: `ORDERS_MAXITEMS`, upper case, no dashes |
| Profile-specific behaviour in business code | Untested code paths in production | Use properties and adapters; keep the bean graph the same |
| Long work in `@PostConstruct` | Slow or failing startup, no transaction | `ApplicationRunner` or `ApplicationReadyEvent` listener |
| `@TransactionalEventListener` without a transaction | Listener never runs | Publish inside a transaction or set `fallbackExecution = true` |
| Exposing all Actuator endpoints publicly | Leaks env, heap dumps, allows log-level changes | Expose a minimal set; management port or security |
| Liveness probe includes the database | DB blip restarts every pod | Liveness = app state only; DB in readiness |
| Many distinct test configurations | Test suite slow, many contexts started | Share configurations; avoid per-class `@MockitoBean` variations and `@DirtiesContext` |
| Default JVM heap in containers | Heap uses 25% of limit, or OOMKilled when set too high | `-XX:MaxRAMPercentage=75` |
| Native image: bean depends on a runtime property or profile | Bean missing or present unexpectedly at runtime | Decide at build time; use AOT profiles; test with `nativeTest` |
| Native image: reflection/resource missing | `ClassNotFoundException`, missing resources only in native | Add `RuntimeHints` / `@RegisterReflectionForBinding`; run the tracing agent |
| CDS/AOT cache trained on a different classpath or JVM | Archive silently ignored (warning in logs) | Train in the same image with the extracted layout |
| Upgrading to Boot 4 and imports break | Compilation errors in tests and auto-configs | Use the matching module/test starters; follow the 4.0 migration guide; `spring-boot-properties-migrator` for renamed properties |

---

## 28. Cheat sheet

```java
// Application
@SpringBootApplication @ConfigurationPropertiesScan
public class OrdersApplication {
    public static void main(String[] args) { SpringApplication.run(OrdersApplication.class, args); }
}

// Bean via scanning, constructor injection
@Service
public class OrderService {
    private final OrderRepository repo; private final ApplicationEventPublisher events; private final Clock clock;
    public OrderService(OrderRepository repo, ApplicationEventPublisher events, Clock clock) {
        this.repo = repo; this.events = events; this.clock = clock;
    }
}

// Bean via @Bean
@Configuration(proxyBeanMethods = false)
class OrdersConfig {
    @Bean Clock clock() { return Clock.systemUTC(); }
    @Bean @ConditionalOnMissingBean(AuditSink.class) AuditSink logAudit() { return new LogAuditSink(); }
    @Bean @Profile("dev") SampleDataLoader loader(OrderRepository r) { return new SampleDataLoader(r); }
}

// Typed properties
@ConfigurationProperties("orders") @Validated
public record OrdersProperties(@NotBlank String numberPrefix, @Min(1) int maxItems,
                               @DefaultValue("30s") Duration paymentTimeout) { }

// Events
events.publishEvent(new OrderPlaced(id, customerId, total));
@TransactionalEventListener void on(OrderPlaced e) { /* after commit */ }

// Aspect
@Aspect @Component class TimingAspect {
    @Around("@annotation(timed)") Object time(ProceedingJoinPoint pjp, Timed timed) throws Throwable { return pjp.proceed(); }
}

// Auto-configuration (+ META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports)
@AutoConfiguration @ConditionalOnClass(AuditClient.class) @EnableConfigurationProperties(AuditProperties.class)
public class AuditAutoConfiguration {
    @Bean @ConditionalOnMissingBean AuditClient auditClient(AuditProperties p) { return new AuditClient(p); }
}

// Health indicator
@Component class PaymentProviderHealth implements HealthIndicator {
    public Health health() { return Health.up().build(); }
}

// Tests
@SpringBootTest @Import(ContainersConfig.class) class PlaceOrderIT { @MockitoBean PaymentGateway gateway; }
new ApplicationContextRunner().withConfiguration(AutoConfigurations.of(AuditAutoConfiguration.class))
    .run(ctx -> assertThat(ctx).hasSingleBean(AuditClient.class));
```

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev     # ./gradlew bootRun
./mvnw spring-boot:test-run                               # ./gradlew bootTestRun (Testcontainers at dev time)
./mvnw package && java -jar target/orders.jar --debug     # condition report
./mvnw spring-boot:build-image                            # ./gradlew bootBuildImage
./mvnw -Pnative native:compile                            # ./gradlew nativeCompile
java -Djarmode=tools -jar orders.jar extract --layers --destination extracted
java -XX:AOTCacheOutput=app.aot -Dspring.context.exit=onRefresh -jar application.jar   # Java 25 training
java -XX:AOTCache=app.aot -XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError -jar application.jar
```

| Task | Tool |
|---|---|
| Register my class as a bean | `@Component` / `@Service` / `@Repository` |
| Register a library object | `@Bean` method in `@Configuration(proxyBeanMethods = false)` |
| Register beans with logic (Framework 7) | `BeanRegistrar` + `@Import` |
| Inject a dependency | Constructor parameter |
| Optional or lazy dependency | `ObjectProvider<T>` / `Optional<T>` |
| Pick one of several implementations | `@Primary`, `@Qualifier`, `@Fallback`, `Map<String, T>` |
| Bean only if property / class / missing bean | `@ConditionalOnProperty` / `@ConditionalOnClass` / `@ConditionalOnMissingBean` |
| Environment-specific beans | `@Profile` (sparingly) |
| Typed configuration | `@ConfigurationProperties` record + `@Validated` |
| Mounted secrets | `spring.config.import=configtree:/path/` |
| Run code at startup | `ApplicationRunner` / `ApplicationReadyEvent` |
| Decouple side effects | `ApplicationEventPublisher` + `@TransactionalEventListener` |
| Cross-cutting concern | Existing annotation (`@Transactional`, `@Cacheable`, `@Retryable`) or an `@Aspect` |
| Periodic job | `@EnableScheduling` + `@Scheduled` |
| Tweak an auto-configured bean | Properties, then `*Customizer` bean |
| Disable an auto-configuration | `spring.autoconfigure.exclude` |
| Find why a bean is (not) there | `--debug` condition report, `/actuator/conditions` |
| Share config across services | Custom auto-configuration + starter |
| JSON logs | `logging.structured.format.console=ecs` |
| Health, metrics, probes | Actuator + `management.*` properties |
| Local services | `spring-boot-docker-compose` or Testcontainers `@ServiceConnection` |
| Test a controller / repository | `@WebMvcTest` / `@DataJpaTest` |
| Container image | `build-image` (buildpacks), Jib, or layered Dockerfile |
| Fast startup, low memory | GraalVM native image |
| Faster JVM startup | CDS or Java 25 AOT cache |

---

## 29. Official references

- [Spring Framework reference: Core Technologies](https://docs.spring.io/spring-framework/reference/core.html)
- [Spring Framework reference: The IoC Container](https://docs.spring.io/spring-framework/reference/core/beans.html)
- [Spring Framework reference: Aspect Oriented Programming](https://docs.spring.io/spring-framework/reference/core/aop.html)
- [Spring Framework reference: Programmatic Bean Registration (BeanRegistrar)](https://docs.spring.io/spring-framework/reference/core/beans/java/programmatic-bean-registration.html)
- [Spring Framework reference: Resilience features](https://docs.spring.io/spring-framework/reference/core/resilience.html)
- [Spring Boot reference documentation](https://docs.spring.io/spring-boot/index.html)
- [Spring Boot: Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- [Spring Boot: Creating Your Own Auto-configuration](https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html)
- [Spring Boot: Logging](https://docs.spring.io/spring-boot/reference/features/logging.html)
- [Spring Boot: Actuator (Production-ready Features)](https://docs.spring.io/spring-boot/reference/actuator/index.html)
- [Spring Boot: Testing](https://docs.spring.io/spring-boot/reference/testing/index.html)
- [Spring Boot: Development-time services (Docker Compose, Testcontainers)](https://docs.spring.io/spring-boot/reference/features/dev-services.html)
- [Spring Boot: Packaging Spring Boot Applications (efficient deployments, CDS, AOT cache)](https://docs.spring.io/spring-boot/reference/packaging/index.html)
- [Spring Boot: GraalVM Native Image Support](https://docs.spring.io/spring-boot/reference/packaging/native-image/index.html)
- [Spring Boot: Container Images](https://docs.spring.io/spring-boot/reference/packaging/container-images/index.html)
- [Spring Boot Maven Plugin](https://docs.spring.io/spring-boot/maven-plugin/index.html)
- [Spring Boot Gradle Plugin](https://docs.spring.io/spring-boot/gradle-plugin/index.html)
- [Spring Boot 4.0 Migration Guide (Spring Boot wiki)](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)
- [JEP 483: Ahead-of-Time Class Loading and Linking](https://openjdk.org/jeps/483)
- [JEP 514: Ahead-of-Time Command-Line Ergonomics](https://openjdk.org/jeps/514)
- [JEP 515: Ahead-of-Time Method Profiling](https://openjdk.org/jeps/515)
- [JEP 519: Compact Object Headers](https://openjdk.org/jeps/519)
- [GraalVM Native Image](https://www.graalvm.org/latest/reference-manual/native-image/)
