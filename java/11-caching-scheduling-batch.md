# Caching, Scheduling and Batch Processing in Spring

This guide covers three kinds of work that sit next to the request/response path of a service: **caching** (avoid recomputing or refetching data), **scheduling** (run something at a time or interval, not because a request arrived) and **batch processing** (work through large volumes of records reliably, with restart after failure).
It covers the Spring cache abstraction with Caffeine and Redis, cache consistency patterns and HTTP caching in brief; `@Scheduled`, the `TaskScheduler`, ShedLock, Quartz and Kubernetes CronJobs; and Spring Batch (jobs, steps, chunk processing, restartability, skip/retry, scaling and testing). It ends with a table for choosing between the scheduling and batch options.

It uses the **orders service** (`com.example.orders`) from the rest of the series and assumes the container basics from [Spring core and Boot](05-spring-core-and-boot.md), whose [section 13](05-spring-core-and-boot.md#13-other-core-features-worth-knowing) has a one-screen introduction to `@Scheduled` and `@Cacheable` that this guide expands. Transactions are covered in [Spring data and messaging](07-spring-data-and-messaging.md#8-transactions); retries around remote calls (`@Retryable`, Resilience4j) in [Microservices](09-microservices-spring-cloud.md#7-resilience-with-resilience4j).

> **Versions are a snapshot (December 2026):** Java 25 LTS, Spring Boot 4.x (4.2 at the time of writing), Spring Framework 7.x (7.1), Spring Data Redis 4.x, Spring Batch 6.x, Caffeine 3.x, ShedLock 7.x, Quartz 2.5.x, Testcontainers 2.x, Jackson 3. Check the release notes of each project before copying version-specific details.

## Table of Contents

1. [Why cache, schedule or batch](#1-why-cache-schedule-or-batch)
2. [Setup: dependencies](#2-setup-dependencies)
3. [The Spring cache abstraction](#3-the-spring-cache-abstraction)
4. [Keys, conditions, sync and custom resolvers](#4-keys-conditions-sync-and-custom-resolvers)
5. [Caffeine: local in-memory caching](#5-caffeine-local-in-memory-caching)
6. [Redis: distributed caching with Spring Data Redis](#6-redis-distributed-caching-with-spring-data-redis)
7. [Cache patterns: stampedes, consistency and invalidation](#7-cache-patterns-stampedes-consistency-and-invalidation)
8. [HTTP caching in brief](#8-http-caching-in-brief)
9. [Testing and observing caches](#9-testing-and-observing-caches)
10. [Scheduling with @Scheduled](#10-scheduling-with-scheduled)
11. [Configuring the TaskScheduler](#11-configuring-the-taskscheduler)
12. [Running a task once per cluster: ShedLock](#12-running-a-task-once-per-cluster-shedlock)
13. [Quartz](#13-quartz)
14. [Kubernetes CronJobs](#14-kubernetes-cronjobs)
15. [Spring Batch: concepts and setup](#15-spring-batch-concepts-and-setup)
16. [Chunk-oriented steps: readers, processors and writers](#16-chunk-oriented-steps-readers-processors-and-writers)
17. [Launching jobs, job parameters and restartability](#17-launching-jobs-job-parameters-and-restartability)
18. [Fault tolerance: skip, retry and listeners](#18-fault-tolerance-skip-retry-and-listeners)
19. [Scaling: multi-threaded steps, partitioning and remote chunking](#19-scaling-multi-threaded-steps-partitioning-and-remote-chunking)
20. [Testing batch jobs](#20-testing-batch-jobs)
21. [Which scheduler or batch tool](#21-which-scheduler-or-batch-tool)
22. [Legacy you will still see](#22-legacy-you-will-still-see)
23. [Best practices](#23-best-practices)
24. [Common pitfalls](#24-common-pitfalls)
25. [Cheat sheet](#25-cheat-sheet)
26. [Official references](#26-official-references)

---

## 1. Why cache, schedule or batch

All three move work away from the moment a user asks for something:

| Technique | Problem it solves | Price you pay |
|---|---|---|
| **Caching** | The same expensive read (database query, remote call, computation) is repeated with the same inputs | Stale data, memory, invalidation logic, one more thing that can be inconsistent |
| **Scheduling** | Work must happen at a time or interval: cleanup, reminders, polling, reports | Duplicate runs across instances, missed runs during downtime, silent failures |
| **Batch processing** | Millions of records must be processed with progress tracking, restart, skip of bad records | Extra infrastructure (metadata tables), a different programming model |

In the orders service:

| Need | Technique | Section |
|---|---|---|
| `GET /api/orders/{id}` is read far more often than orders change | `@Cacheable` on the query service, Caffeine or Redis | 3-7 |
| The product catalog (prices, names) is read on every order placement | Local Caffeine cache with a short TTL | 5 |
| Orders still `NEW` after 30 minutes must be cancelled | `@Scheduled` + ShedLock | 10-12 |
| A customer-defined reminder ("remind me on 2026-12-24 at 09:00") | Quartz with a JDBC job store | 13 |
| The payment provider drops a CSV of settled payments every night; orders must be marked `PAID` | Spring Batch job, started by a Kubernetes CronJob | 14-18 |

### The decision in one paragraph each

**Cache** only after measuring: a cache hides a slow query instead of fixing it, and the first production incident caused by a stale cache usually costs more than the latency it saved. Good candidates are read-mostly, tolerant of slightly stale data, and expensive to compute.

**Schedule** in-process (`@Scheduled`) for short, idempotent housekeeping that may run on every instance or behind a lock. Reach for Quartz when schedules are data (created at runtime, per customer) or must survive restarts with misfire handling. Reach for the platform scheduler (Kubernetes CronJob) when the job is heavy and should not compete with request traffic.

**Batch** when "loop over a query and update rows" stops being enough: you need to know how far a failed run got, restart from there, skip and report bad records, and process in transactions of a bounded size.

---

## 2. Setup: dependencies

Spring Boot 4 split auto-configuration into per-technology modules with matching starters. The caching abstraction itself lives in `spring-context`; the starter adds Boot's cache auto-configuration.

```kotlin
// build.gradle.kts
dependencies {
    // Caching
    implementation("org.springframework.boot:spring-boot-starter-cache")        // cache auto-configuration
    implementation("com.github.ben-manes.caffeine:caffeine")                     // local cache provider (version managed by Boot)
    implementation("org.springframework.boot:spring-boot-starter-data-redis")   // Redis (Lettuce client) + RedisCacheManager

    // Scheduling: nothing extra for @Scheduled (spring-context); ShedLock for clusters
    implementation("net.javacrumbs.shedlock:shedlock-spring:7.12.0")
    implementation("net.javacrumbs.shedlock:shedlock-provider-jdbc-template:7.12.0")

    // Quartz (only if you need it)
    implementation("org.springframework.boot:spring-boot-starter-quartz")

    // Spring Batch with metadata in a database
    implementation("org.springframework.boot:spring-boot-starter-batch-jdbc")

    implementation("org.springframework.boot:spring-boot-starter-jdbc")
    runtimeOnly("org.postgresql:postgresql")

    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testImplementation("org.springframework.batch:spring-batch-test")
    testImplementation("org.springframework.boot:spring-boot-testcontainers")
    testImplementation("org.testcontainers:testcontainers-junit-jupiter")
    testImplementation("org.testcontainers:testcontainers-postgresql")
}
```

```xml
<!-- Maven equivalents (versions managed by the Spring Boot parent/BOM, except ShedLock) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
<dependency>
    <groupId>com.github.ben-manes.caffeine</groupId>
    <artifactId>caffeine</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
<dependency>
    <groupId>net.javacrumbs.shedlock</groupId>
    <artifactId>shedlock-spring</artifactId>
    <version>7.12.0</version>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-batch-jdbc</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.batch</groupId>
    <artifactId>spring-batch-test</artifactId>
    <scope>test</scope>
</dependency>
```

ShedLock is not managed by the Spring Boot BOM; it publishes its own BOM (`net.javacrumbs.shedlock:shedlock-bom`) if you use several modules. Dependency management and BOMs are explained in [Build tools](03-build-tools-maven-gradle.md#8-maven-dependencymanagement-and-boms).

> **Version note.** In Spring Boot 4, `spring-boot-starter-batch` runs Spring Batch **without a database** (a "resourceless" job repository that stores no metadata). To keep job metadata in a database, which you need for restartability, use `spring-boot-starter-batch-jdbc`. Upgrading a Boot 3 application with the plain batch starter silently stops writing to the `BATCH_*` tables. Boot 4 also has per-technology test starters (`spring-boot-starter-cache-test`, `spring-boot-starter-quartz-test`); the umbrella `spring-boot-starter-test` remains a safe choice. ShedLock 7.x is the line tested with Spring 7 / Boot 4; check its README for the current release.

---

## 3. The Spring cache abstraction

Spring's cache abstraction is an AOP layer: you annotate methods, and a proxy checks a `Cache` before invoking the method. It is provider-neutral: the same annotations work with a `ConcurrentHashMap`, Caffeine, Redis, JCache (Ehcache 3, Hazelcast, Infinispan) and others. Under the hood:

| Type | Role |
|---|---|
| `CacheManager` | Looks up `Cache` instances by name (`"orders"`, `"products"`) |
| `Cache` | A named key/value store with `get`, `put`, `evict`, `clear` |
| `KeyGenerator` | Builds the key from method arguments when you do not give a `key` expression |
| `CacheResolver` | Decides which caches an invocation uses (rarely customized) |
| `CacheErrorHandler` | Decides what happens when the cache itself fails (for example Redis is down) |

### Enabling caching

```java
@Configuration
@EnableCaching
class CacheConfig { }
```

Boot auto-configures a `CacheManager` once caching is enabled. It picks a provider by looking at the classpath in a fixed order (generic `Cache` beans, JCache, Hazelcast, Couchbase, Infinispan, Redis, Caffeine, Cache2k, then a simple `ConcurrentHashMap` fallback). Do not rely on detection in a real service: say what you want.

```yaml
spring:
  cache:
    type: caffeine              # caffeine | redis | jcache | simple | none ...
    cache-names: orders,products
```

`spring.cache.type=none` disables caching entirely (the annotations become no-ops), which is useful in some tests.

### The annotations

| Annotation | Behaviour | Typical use |
|---|---|---|
| `@Cacheable` | Return the cached value if present; otherwise call the method and cache the result | Reads |
| `@CachePut` | Always call the method and put the result in the cache | Updates that return the new state |
| `@CacheEvict` | Remove an entry (or all entries) | Updates or deletes that do not return the new state |
| `@Caching` | Group several of the above on one method | Update one cache, evict another |
| `@CacheConfig` | Class-level defaults (cache names, key generator) | Avoid repeating `cacheNames` |

### The orders service: a cached query service

Cache the **response DTO**, not the JPA entity. Entities are mutable, attached to a persistence context and often have lazy associations; a record is immutable, serializable and safe to share between threads.

```java
package com.example.orders;

@Service
@CacheConfig(cacheNames = "orders")
public class OrderQueryService {

    private final OrderRepository orders;

    public OrderQueryService(OrderRepository orders) {
        this.orders = orders;
    }

    // Key defaults to the single argument: the order id
    @Cacheable
    @Transactional(readOnly = true)
    public OrderResponse findById(UUID id) {
        return orders.findById(id)
                .map(OrderResponse::from)
                .orElseThrow(() -> new OrderNotFoundException(id));
    }
}
```

```java
@Service
public class OrderService {

    private final OrderRepository orders;

    public OrderService(OrderRepository orders) {
        this.orders = orders;
    }

    // Replace the cached entry with the new state
    @CachePut(cacheNames = "orders", key = "#result.id()")
    @Transactional
    public OrderResponse markPaid(UUID id) {
        Order order = orders.findById(id).orElseThrow(() -> new OrderNotFoundException(id));
        order.markPaid();
        return OrderResponse.from(order);
    }

    // Remove the entry; the next read reloads it
    @CacheEvict(cacheNames = "orders", key = "#id")
    @Transactional
    public void cancel(UUID id) {
        orders.findById(id).orElseThrow(() -> new OrderNotFoundException(id)).cancel();
    }
}
```

Things to notice:

- An exception is never cached. `OrderNotFoundException` propagates and the next call tries again. If "not found" is frequent and expensive, return `Optional` and cache that (see section 4 on `null` handling).
- `@CachePut` and `@CacheEvict` run **after** the method by default, but the transaction commits when the outermost transactional proxy returns. If the cache proxy runs inside the transaction proxy, the cache is updated before the commit; a rollback leaves a cache entry that never existed in the database. Section 7 covers how to make eviction transaction-aware.
- Like `@Transactional`, cache annotations work through a proxy: **a call from another method of the same class bypasses the cache**. See [AOP and proxies](05-spring-core-and-boot.md#12-aop-aspects-and-proxies).

### Evicting everything

```java
@CacheEvict(cacheNames = "products", allEntries = true)
public void reloadCatalog() { /* ... */ }

// Evict before the method runs, so the cache is cleared even if the method throws
@CacheEvict(cacheNames = "products", allEntries = true, beforeInvocation = true)
public void importCatalog(Path file) { /* ... */ }
```

### Combining operations

```java
@Caching(
    put = @CachePut(cacheNames = "orders", key = "#result.id()"),
    evict = @CacheEvict(cacheNames = "customer-order-summaries", key = "#result.customerId()")
)
@Transactional
public OrderResponse ship(UUID id) { /* ... */ }
```

### Programmatic access

The annotations cover most cases; for anything else inject the `CacheManager`:

```java
@Component
class CatalogWarmer {

    private final CacheManager caches;
    private final ProductRepository products;

    CatalogWarmer(CacheManager caches, ProductRepository products) {
        this.caches = caches;
        this.products = products;
    }

    @EventListener(ApplicationReadyEvent.class)
    void warmUp() {
        Cache cache = Objects.requireNonNull(caches.getCache("products"));
        products.findTop100ByOrderBySalesDesc()
                .forEach(p -> cache.put(p.sku(), p));
    }
}
```

`Cache.get(key, Callable)` loads and stores atomically for providers that support it, which is the programmatic equivalent of `@Cacheable(sync = true)`.

---

## 4. Keys, conditions, sync and custom resolvers

### How keys are built

Without a `key` attribute Spring uses the `SimpleKeyGenerator`:

| Arguments | Key |
|---|---|
| None | `SimpleKey.EMPTY` |
| One | The argument itself |
| Several | `SimpleKey` wrapping all arguments (uses their `equals`/`hashCode`) |

Consequences:

- Every argument must have a correct `equals`/`hashCode`. Records do; mutable classes and arrays are a common source of "the cache never hits".
- Two methods that share a cache name and take the same arguments **share entries**. `findById(UUID)` and `findSummaryById(UUID)` in the same `"orders"` cache would overwrite each other with different types. Use separate cache names per return type.
- Adding a parameter to a method silently changes the key. Prefer explicit keys on public cached methods.

### SpEL key expressions

The `key`, `condition` and `unless` attributes are SpEL expressions with these variables:

| Expression | Meaning |
|---|---|
| `#id`, `#request` | Method parameter by name (needs `-parameters`, which Boot's build plugins enable) |
| `#p0`, `#a0` | Parameter by index |
| `#root.methodName`, `#root.args`, `#root.target` | Invocation metadata |
| `#result` | Return value (only in `unless`, `@CachePut` keys and `@CacheEvict` after invocation) |

```java
// Composite key from two parameters
@Cacheable(cacheNames = "customer-orders", key = "#customerId + ':' + #status")
public List<OrderResponse> findByCustomer(UUID customerId, OrderStatus status) { /* ... */ }

// Key from a field of a record argument
@Cacheable(cacheNames = "quotes", key = "#request.customerId()")
public Quote quote(CreateOrderRequest request) { /* ... */ }
```

### Conditions

```java
// Only cache lookups for real customers, and never cache empty pages
@Cacheable(
    cacheNames = "customer-orders",
    key = "#customerId",
    condition = "#customerId != null",       // evaluated before the call: skip the cache entirely
    unless = "#result.isEmpty()"             // evaluated after the call: do not store this result
)
public List<OrderResponse> recentOrders(UUID customerId) { /* ... */ }
```

| Attribute | Evaluated | If true |
|---|---|---|
| `condition` | Before invocation | The cache is used (read and write) |
| `unless` | After invocation | The result is **not** stored |

### `null` and `Optional`

By default a `null` result is cached (as a special null value) by the providers Boot configures. For Caffeine and Redis, Boot's cache managers allow null values unless you turn it off (`RedisCacheConfiguration.disableCachingNullValues()`, `CaffeineCacheManager.setAllowNullValues(false)`). Caching "not found" protects the database from repeated lookups of missing keys, but also means a newly created item stays invisible until the entry expires or is evicted.

`Optional` return types are supported: Spring caches the content (or `null` for empty) and wraps it again on the way out, so `#result` in `unless` refers to the unwrapped value.

```java
@Cacheable(cacheNames = "products", unless = "#result == null")   // do not cache misses
public Optional<Product> findBySku(String sku) { /* ... */ }
```

### `sync = true`: one loader per key

When an entry expires under load, many threads miss at once and all call the database: a **cache stampede**. `sync = true` asks the provider to let only one thread compute the value for a key while the others wait for it.

```java
@Cacheable(cacheNames = "products", key = "#sku", sync = true)
public Product findProduct(String sku) { /* slow catalog lookup */ }
```

Restrictions: with `sync = true` you can have only one cache operation on the method, and `unless` is not supported. The lock is **local to the JVM** for Caffeine and Redis: with ten instances, up to ten loaders still run. Section 7 covers cross-instance protection.

### Async and reactive return types

Since Spring Framework 6.1, `@Cacheable` works with `CompletableFuture`, `Mono` and `Flux` return types when the provider supports asynchronous retrieval (Caffeine in async mode, Redis). The cached value is the completed result, not the future.

```java
@Bean
CacheManagerCustomizer<CaffeineCacheManager> asyncCaffeine() {
    return manager -> manager.setAsyncCacheMode(true);   // required for CompletableFuture/Mono/Flux methods
}

@Cacheable("exchange-rates")
public CompletableFuture<BigDecimal> rate(String currency) { /* async remote call */ }
```

With virtual threads (section 11 and [Concurrency and the JVM](02-concurrency-and-jvm.md#10-virtual-threads)) blocking methods are usually simpler; keep async caching for code that is already asynchronous.

### Custom key generator

A custom `KeyGenerator` helps when many methods need the same non-trivial key, for example including the tenant:

```java
@Component("tenantKeyGenerator")
class TenantKeyGenerator implements KeyGenerator {

    @Override
    public Object generate(Object target, Method method, Object... params) {
        // Tenant comes from a request-scoped holder or a ScopedValue
        return new TenantKey(TenantContext.current(), method.getName(), List.of(params));
    }

    record TenantKey(String tenant, String method, List<Object> params) { }
}

@Cacheable(cacheNames = "reports", keyGenerator = "tenantKeyGenerator")
public Report monthlyReport(YearMonth month) { /* ... */ }
```

`key` and `keyGenerator` are mutually exclusive.

### Handling cache failures

By default an exception from the cache (Redis timeout, serialization failure) propagates and fails the call. For a cache that is purely an optimization, log and fall through to the method instead:

```java
@Configuration
@EnableCaching
class CacheErrorConfig implements CachingConfigurer {

    private static final Logger log = LoggerFactory.getLogger(CacheErrorConfig.class);

    @Override
    public CacheErrorHandler errorHandler() {
        return new SimpleCacheErrorHandler() {
            @Override
            public void handleCacheGetError(RuntimeException e, Cache cache, Object key) {
                log.warn("Cache get failed for {}::{}, loading from source", cache.getName(), key, e);
                // swallow: the method is invoked as if it were a miss
            }

            @Override
            public void handleCachePutError(RuntimeException e, Cache cache, Object key, Object value) {
                log.warn("Cache put failed for {}::{}", cache.getName(), key, e);
            }
        };
    }
}
```

Do not swallow **evict** errors blindly: a failed eviction means readers will see stale data. Log at error level and alert, or shorten TTLs so the damage is bounded.

---

## 5. Caffeine: local in-memory caching

[Caffeine](https://github.com/ben-manes/caffeine) is the standard local cache on the JVM: a concurrent map with size or weight bounds, expiry, refresh and statistics, using a near-optimal eviction policy (Window TinyLFU). Use it when:

- the data fits comfortably in each instance's heap;
- slightly different values on different instances for a short time are acceptable;
- you want sub-microsecond hits with no network hop.

### Configuration through properties

The simplest setup is one spec for all caches:

```yaml
spring:
  cache:
    type: caffeine
    cache-names: orders,products
    caffeine:
      spec: maximumSize=10000,expireAfterWrite=10m,recordStats
```

Spec keys include `initialCapacity`, `maximumSize`, `maximumWeight`, `expireAfterAccess`, `expireAfterWrite`, `refreshAfterWrite`, `weakKeys`, `weakValues`, `softValues` and `recordStats`. Listing `cache-names` creates the caches eagerly and stops Caffeine from creating new caches on the fly for names you mistype.

### Different settings per cache

Real services need different policies: product data changes rarely, order status changes often. A single spec cannot express that, so register caches explicitly:

```java
@Configuration
@EnableCaching
class CaffeineCacheConfig {

    @Bean
    CacheManagerCustomizer<CaffeineCacheManager> perCacheSettings() {
        return manager -> {
            manager.registerCustomCache("orders", Caffeine.newBuilder()
                    .maximumSize(50_000)
                    .expireAfterWrite(Duration.ofMinutes(2))      // order status changes; keep it short
                    .recordStats()
                    .build());
            manager.registerCustomCache("products", Caffeine.newBuilder()
                    .maximumSize(5_000)
                    .expireAfterWrite(Duration.ofHours(1))
                    .recordStats()
                    .build());
        };
    }
}
```

`registerCustomCache` keeps Boot's auto-configured `CaffeineCacheManager` (and its metrics binding) while giving named caches their own builders. Caches not registered this way still use `spring.cache.caffeine.spec`.

### Expiry and refresh

| Setting | Effect | Use for |
|---|---|---|
| `expireAfterWrite` | Entry removed a fixed time after it was written | Bounded staleness: "never older than 5 minutes" |
| `expireAfterAccess` | Entry removed after a period without reads | Session-like data; rarely right for shared caches |
| `refreshAfterWrite` | After the period, the next read returns the old value **and** triggers an async reload | Hot keys that must never block on a miss (needs a `CacheLoader`) |
| `expireAfter(Expiry)` | Per-entry expiry computed from key and value | Different TTL per entry (for example from a response header) |
| `maximumSize` / `maximumWeight` | Evicts by count or by weight (`weigher`) | Always set one: an unbounded cache is a memory leak |

`refreshAfterWrite` only works with a `LoadingCache` (a cache built with a `CacheLoader`). With Spring's cache abstraction, set a `CacheLoader` on the manager:

```java
@Bean
CacheManagerCustomizer<CaffeineCacheManager> refreshingProducts(ProductRepository products) {
    return manager -> {
        manager.setCacheLoader(key -> products.findBySku((String) key).orElse(null));
        manager.setCaffeine(Caffeine.newBuilder()
                .maximumSize(5_000)
                .refreshAfterWrite(Duration.ofMinutes(5))     // serve stale, reload in the background
                .expireAfterWrite(Duration.ofMinutes(30)));   // hard upper bound if reloads keep failing
    };
}
```

Combining `refreshAfterWrite` with a longer `expireAfterWrite` is the standard way to get "fast reads, bounded staleness, no stampede on hot keys".

### Using Caffeine directly

For a cache that is internal to one component and has no reason to be visible to Spring, use Caffeine's API directly. It is more explicit and avoids proxy pitfalls:

```java
@Component
class ExchangeRates {

    private final LoadingCache<String, BigDecimal> rates;

    ExchangeRates(RatesClient client) {
        this.rates = Caffeine.newBuilder()
                .maximumSize(200)
                .refreshAfterWrite(Duration.ofMinutes(1))
                .expireAfterWrite(Duration.ofMinutes(10))
                .build(client::fetchRate);       // CacheLoader: called on miss and on refresh
    }

    BigDecimal rate(String currency) {
        return rates.get(currency);              // loads at most once per key concurrently
    }
}
```

`LoadingCache.get` already guarantees one loader per key, so there is no need for `sync`.

### Caffeine and multiple instances

Each instance has its own copy. After `OrderService.markPaid` on instance A, instance B still serves `NEW` until its entry expires. Options, in increasing complexity:

1. Accept staleness bounded by a short `expireAfterWrite` (often enough).
2. Broadcast invalidations: publish an `OrderChanged` event (Kafka, Redis pub/sub) and evict on every instance.
3. Use a distributed cache (Redis) or a two-level cache (local Caffeine in front of Redis).

---

## 6. Redis: distributed caching with Spring Data Redis

A shared cache in Redis means every instance sees the same entries, invalidation happens once, and the cache survives restarts of the application. The price is a network round trip per access (sub-millisecond on a good network, but not free), serialization, and another piece of infrastructure to run.

### Connection

```yaml
spring:
  data:
    redis:
      host: redis.internal
      port: 6379
      password: ${REDIS_PASSWORD}
      ssl:
        enabled: true
      timeout: 500ms            # command timeout: a cache must fail fast
      connect-timeout: 1s
  cache:
    type: redis
    cache-names: orders,products
    redis:
      time-to-live: 10m          # default TTL for all Redis caches
      key-prefix: "orders-svc:"  # namespace keys per service
      use-key-prefix: true
      cache-null-values: false
```

Boot uses the Lettuce client by default. The command `timeout` matters: without it, a slow Redis makes every cached call slow, which is worse than having no cache.

### Serialization with Jackson 3

`RedisCacheManager` serializes values with JDK serialization by default. That works only for `Serializable` classes, produces opaque binary blobs, and breaks when classes change. Use JSON.

Spring Data Redis 4 (with Spring Boot 4) uses **Jackson 3** (`tools.jackson.*`). The serializers were renamed:

| Purpose | Jackson 3 (Spring Data Redis 4) | Jackson 2 (deprecated) |
|---|---|---|
| Any type, type info embedded in the JSON | `GenericJacksonJsonRedisSerializer` | `GenericJackson2JsonRedisSerializer` |
| One known type | `JacksonJsonRedisSerializer<T>` | `Jackson2JsonRedisSerializer<T>` |
| Objects as Redis hashes | `JacksonHashMapper` | `Jackson2HashMapper` |

The safest configuration for a cache is **one typed serializer per cache**: the value type is known, no class names are written into Redis, and there is no polymorphic deserialization to secure.

```java
@Configuration
@EnableCaching
class RedisCacheConfig {

    @Bean
    RedisCacheManagerBuilderCustomizer redisCaches() {
        return builder -> builder
                .withCacheConfiguration("orders", jsonCache(OrderResponse.class, Duration.ofMinutes(5)))
                .withCacheConfiguration("products", jsonCache(Product.class, Duration.ofHours(1)));
    }

    private static <T> RedisCacheConfiguration jsonCache(Class<T> type, Duration ttl) {
        return RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(ttl)
                .disableCachingNullValues()
                .prefixCacheNameWith("orders-svc:")       // keys: orders-svc:orders::<id>
                .serializeValuesWith(RedisSerializationContext.SerializationPair
                        .fromSerializer(new JacksonJsonRedisSerializer<>(type)));
    }
}
```

If a cache holds values of several types (a single cache for many methods), use the generic serializer with default typing restricted to your packages:

```java
RedisSerializer<Object> serializer = GenericJacksonJsonRedisSerializer.builder()
        .enableDefaultTyping(BasicPolymorphicTypeValidator.builder()
                .allowIfSubType("com.example.orders.")    // never allow arbitrary classes
                .allowIfSubType("java.util.")
                .allowIfSubType("java.math.")
                .allowIfSubType("java.time.")
                .build())
        .build();
```

> **Version note.** In Spring Data Redis 3.x, `GenericJackson2JsonRedisSerializer` enabled default typing automatically; the Jackson 3 `GenericJacksonJsonRedisSerializer` does **not** enable it by default, so values come back as `Map`s unless you configure typing as above or use typed serializers. The JSON written by the Jackson 3 serializer can differ from Jackson 2's, so during an upgrade either flush the cache or keep reading with the Jackson 2 serializer until old entries expire. The builder shown is the Spring Data Redis 4 API: `builder()`, `enableDefaultTyping(PolymorphicTypeValidator)` (class names in an `@class` property for non-final types; your records are typed too, only final `java.*` types are not), and `enableUnsafeDefaultTyping()`, which allows any class and should not be used. `RedisCacheConfiguration.prefixKeysWith` from 3.x is replaced by `prefixCacheNameWith`. Jackson 3 itself is covered in [Testing, logging and libraries](04-testing-logging-libraries.md#17-jackson).

Records serialize cleanly with Jackson 3 without annotations. `Instant`, `BigDecimal` and `UUID` (all in `OrderResponse`) are supported out of the box in Jackson 3, which includes the Java time support that needed a separate module in Jackson 2.

### Key design

Spring's Redis cache keys look like `<prefix><cacheName>::<key>`. Rules that save pain later:

- **Prefix per service** (`orders-svc:`) so services sharing a Redis do not collide.
- **Version the namespace** when the cached type changes incompatibly (`orders-svc:v2:`). Deploying a new version then reads from a fresh namespace while old entries expire on their own.
- **Keep keys short and deterministic**: `toString()` of the key object is used, so prefer `UUID`, `String` and records with stable `toString()`.
- **Never use `KEYS *`** in production code; `allEntries = true` eviction in `RedisCacheWriter` uses `SCAN` or `KEYS` depending on the configured `BatchStrategy`. Prefer `BatchStrategies.scan(1000)` for large caches:

```java
@Bean
RedisCacheManagerBuilderCustomizer scanningWriter(RedisConnectionFactory connectionFactory) {
    return builder -> builder.cacheWriter(
            RedisCacheWriter.nonLockingRedisCacheWriter(connectionFactory, BatchStrategies.scan(1000)));
}
```

### TTLs

Always set a TTL on a Redis cache. Without one, entries live until evicted by Redis's `maxmemory-policy`, which may be `noeviction` (writes fail when memory is full). Choose TTLs per cache from how stale the data may be, and add a little **jitter** if many entries are written at the same moment (for example after a warm-up), so they do not all expire together:

```java
RedisCacheConfiguration.defaultCacheConfig()
        .entryTtl((key, value) -> Duration.ofMinutes(10)
                .plusSeconds(ThreadLocalRandom.current().nextInt(0, 60)));   // TtlFunction: 10-11 minutes
```

Redis-side settings that matter for a cache: `maxmemory` and `maxmemory-policy allkeys-lru` (or `allkeys-lfu`) for a dedicated cache instance; `volatile-*` policies if the same Redis also holds data that must not be evicted (better: use separate instances).

### Using Redis directly

The cache abstraction covers read-through caching. For counters, rate limits, leaderboards, short-lived tokens or distributed locks, use `StringRedisTemplate` or `RedisTemplate`:

```java
@Component
class IdempotencyKeys {

    private final StringRedisTemplate redis;

    IdempotencyKeys(StringRedisTemplate redis) {
        this.redis = redis;
    }

    /** Returns true the first time a key is seen within 24 hours. */
    boolean firstTime(String idempotencyKey) {
        Boolean stored = redis.opsForValue()
                .setIfAbsent("orders-svc:idem:" + idempotencyKey, "1", Duration.ofHours(24));   // SET NX EX
        return Boolean.TRUE.equals(stored);
    }
}
```

Idempotency as a pattern is covered in [Microservices](09-microservices-spring-cloud.md#10-distributed-data-patterns-saga-outbox-idempotency).

### Two-level caching

A local Caffeine cache in front of Redis gives local-speed hits for hot keys and shared state for the rest. Spring has no built-in two-level `CacheManager`; you either write a small composite `Cache` (read local, then Redis, populate local on a Redis hit; evict both, then broadcast to other instances), or use a library that does this. Only build it when measurements show Redis latency matters: the invalidation logic is where the bugs live.

### Redis for HTTP sessions and other uses

Spring Session with Redis (`spring-session-data-redis`) stores HTTP sessions in Redis; in Boot 4 its properties moved from `spring.session.redis.*` to `spring.session.data.redis.*`. Stateless JWT authentication ([Spring Web and Security](06-spring-web-and-security.md#18-jwt-and-the-oauth2-resource-server)) usually removes the need for shared sessions.

---

## 7. Cache patterns: stampedes, consistency and invalidation

### Caching strategies

| Pattern | How it works | Spring support | Notes |
|---|---|---|---|
| **Cache-aside** (lazy loading) | Read: cache, on miss load and store. Write: update the database, then evict | `@Cacheable` + `@CacheEvict` | The default; simple and robust |
| **Read-through** | The cache itself loads on miss | Caffeine `LoadingCache`, `@Cacheable(sync = true)` | Same as cache-aside but the loader lives in the cache |
| **Write-through** | Write to the cache and the database together | `@CachePut` | Keeps the cache warm; still not atomic with the database |
| **Write-behind** | Write to the cache, flush to the database later | Not in Spring; dedicated data grids | Risk of data loss; rarely appropriate for orders |
| **Refresh-ahead** | Reload entries before they expire | Caffeine `refreshAfterWrite` | Removes miss latency on hot keys |

### Why evict beats update

On writes, **evict** rather than put whenever you can. With two concurrent writers, updates to the database and the cache can interleave so that the cache ends up with the older value:

```text
T1: UPDATE order SET status=PAID      T2: UPDATE order SET status=CANCELLED
T2: cache.put(order, CANCELLED)
T1: cache.put(order, PAID)            -> database says CANCELLED, cache says PAID until TTL
```

With eviction, the worst case is an extra miss. A read racing with a write can still repopulate the cache with an old value (read old row, write commits and evicts, reader stores old row), which is why **every cache entry still needs a TTL**: it bounds the damage of every race you did not think of.

### Evict after commit

`@CacheEvict` on a `@Transactional` method usually runs before the commit (the cache interceptor is inside the transaction). A concurrent reader can then miss, read the **old** committed row, and cache it again. Two fixes:

1. **Transaction-aware caches.** Wrap the cache manager so puts and evicts are deferred until after a successful commit:

```java
@Bean
RedisCacheManagerBuilderCustomizer transactionAware() {
    return builder -> builder.transactionAware();   // puts/evicts wait for the surrounding transaction to commit
}
// Other managers (Caffeine, ConcurrentMap): wrap them in new TransactionAwareCacheManagerProxy(target)
// or wrap individual caches in TransactionAwareCacheDecorator
```

2. **Evict from an after-commit event listener.** This keeps cache concerns out of the write service and works for every instance if the event is broadcast:

```java
@Component
class OrderCacheInvalidator {

    private final CacheManager caches;

    OrderCacheInvalidator(CacheManager caches) {
        this.caches = caches;
    }

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    void on(OrderStatusChanged event) {
        Objects.requireNonNull(caches.getCache("orders")).evict(event.orderId());
    }
}
```

`@TransactionalEventListener` is explained in [Spring data and messaging](07-spring-data-and-messaging.md#8-transactions).

### Cache stampede (dogpile)

A hot key expires, and hundreds of concurrent requests miss and hit the database at once. Defences, cheapest first:

| Defence | Where | Effect |
|---|---|---|
| `@Cacheable(sync = true)` / `LoadingCache` | Per JVM | One loader per key per instance |
| `refreshAfterWrite` | Caffeine | Hot keys never expire under load; stale value served during reload |
| TTL jitter | Any | Entries written together do not expire together |
| Distributed lock around the loader | Redis (`SET NX PX`) | One loader per key across the cluster; others wait or serve stale |
| Probabilistic early expiration | Custom | Each reader may refresh early with rising probability near expiry |
| Pre-warming | Startup / scheduled job | Avoids cold-start stampedes after deploys |

For most services, `sync = true` plus jitter is enough. A cross-instance lock adds latency and failure modes (what if the lock holder dies?) and is only worth it for very expensive loads.

### Penetration and avalanche

- **Cache penetration**: requests for keys that do not exist (often malicious) always miss. Cache the miss with a short TTL, or reject invalid IDs early (UUID format, a Bloom filter of existing IDs).
- **Cache avalanche**: many keys expire together, or the cache cluster goes down, and the whole load hits the database. Use jitter, keep the database protected with connection pool limits and timeouts, and treat the cache as optional (section 4, `CacheErrorHandler`).

### Invalidation across services

When another service owns the data (for example customer names cached in the orders service), you cannot evict on write because the write happens elsewhere. Options:

| Approach | Staleness | Complexity |
|---|---|---|
| Short TTL only | Up to the TTL | Lowest |
| Subscribe to the owner's change events (Kafka) and evict | Event latency (seconds) | Medium; needs reliable events (outbox, see [Spring data and messaging](07-spring-data-and-messaging.md#15-the-transactional-outbox-pattern)) |
| Keep a local read model (projection) fed by events instead of a cache | Event latency | Higher; but no misses and no remote calls |
| HTTP conditional requests (`ETag`) to the owner | None, but a round trip per read | Medium |

### What not to cache

- Data that must be exactly current: balances, stock counts used for reservation, order status inside the payment flow.
- Per-user data with low reuse (cache hit ratio near zero, memory wasted).
- Large object graphs (serialization cost dominates).
- Results that depend on security context, unless the user or tenant is part of the key. A cache shared across users that forgets the user in the key is a data leak.

---

## 8. HTTP caching in brief

HTTP caching moves the cache to the client, a CDN or a reverse proxy: no request reaches the service at all, or the service answers `304 Not Modified` without a body. The controller-side mechanics (`ResponseEntity.eTag`, `WebRequest.checkNotModified`) are shown in [Spring Web and Security](06-spring-web-and-security.md#3-request-and-response-mapping-in-detail); this section is about choosing headers.

| Header | Meaning |
|---|---|
| `Cache-Control: max-age=60` | Any cache may reuse the response for 60 seconds without asking |
| `Cache-Control: private, max-age=60` | Only the browser may cache it (not CDNs or shared proxies); use for per-user data |
| `Cache-Control: no-cache` | May be stored, but must be revalidated (conditional request) before every use |
| `Cache-Control: no-store` | Must not be stored anywhere; use for sensitive data |
| `Cache-Control: s-maxage=300` | Overrides `max-age` for shared caches (CDN) |
| `stale-while-revalidate=30` | A cache may serve a stale copy for 30 s while it revalidates in the background |
| `ETag: "v7"` + `If-None-Match` | Validator: the server answers `304` if the tag still matches |
| `Last-Modified` + `If-Modified-Since` | Date-based validator (second precision) |
| `Vary: Accept-Language` | The response differs by this request header; caches must key on it |

For the orders API:

```java
@GetMapping("/api/products/{sku}")
public ResponseEntity<Product> product(@PathVariable String sku) {
    Product product = catalog.findProduct(sku);
    return ResponseEntity.ok()
            .cacheControl(CacheControl.maxAge(Duration.ofMinutes(5)).cachePublic())   // catalog: shareable
            .eTag(product.version())
            .body(product);
}

@GetMapping("/api/orders/{id}")
public ResponseEntity<OrderResponse> order(@PathVariable UUID id, WebRequest request) {
    OrderResponse order = queries.findById(id);
    String etag = Integer.toHexString(order.hashCode());   // or a @Version column
    if (request.checkNotModified(etag)) {
        return null;                                        // Spring sends 304 with no body
    }
    return ResponseEntity.ok()
            .cacheControl(CacheControl.noCache().cachePrivate())   // per-user: revalidate every time
            .eTag(etag)
            .body(order);
}
```

Notes:

- Spring Security sets `Cache-Control: no-cache, no-store, max-age=0, must-revalidate` on secured responses by default. Setting `Cache-Control` explicitly in the controller overrides it for that response ([security headers](06-spring-web-and-security.md#21-csrf-cors-sessions-and-security-headers)).
- `ShallowEtagHeaderFilter` computes an ETag from the response body. It saves bandwidth, not server work: the controller still runs in full.
- Static resources: `spring.web.resources.cache.cachecontrol.max-age=365d` plus content-hashed file names (`spring.web.resources.chain.strategy.content.enabled=true`) give long-lived immutable assets.

---

## 9. Testing and observing caches

### Testing cache behaviour

Test that caching is wired (annotations are on the proxied method, keys hit), not that Caffeine works. Mock the repository and count calls:

```java
@SpringBootTest(classes = {OrderQueryService.class, CacheTestConfig.class})
class OrderQueryServiceCacheTest {

    @TestConfiguration
    @EnableCaching
    static class CacheTestConfig {
        @Bean
        CacheManager cacheManager() {
            return new ConcurrentMapCacheManager("orders");   // simple in-memory provider for the test
        }
    }

    @MockitoBean
    OrderRepository orders;

    @Autowired
    OrderQueryService service;

    @Autowired
    CacheManager caches;

    @BeforeEach
    void clear() {
        caches.getCache("orders").clear();      // caches outlive tests in a shared context
    }

    @Test
    void secondLookupIsServedFromCache() {
        UUID id = UUID.randomUUID();
        when(orders.findById(id)).thenReturn(Optional.of(TestOrders.newOrder(id)));

        service.findById(id);
        service.findById(id);

        verify(orders, times(1)).findById(id);
        assertThat(caches.getCache("orders").get(id)).isNotNull();
    }
}
```

`@MockitoBean` replaced `@MockBean` in Spring Framework 6.2 / Boot 3.4; see [Spring core and Boot](05-spring-core-and-boot.md#20-testing-overview-and-slices).

For other tests, disable caching so state does not leak between tests: `spring.cache.type=none` in a test profile, or clear caches in `@BeforeEach`.

### Integration test against real Redis

Serialization bugs (a missing no-arg constructor, a type that comes back as `LinkedHashMap`) only show up against a real Redis:

```java
@SpringBootTest
@Testcontainers
class RedisCacheIT {

    @Container
    @ServiceConnection(name = "redis")       // name tells Boot what a GenericContainer is
    static GenericContainer<?> redis = new GenericContainer<>("redis:8-alpine").withExposedPorts(6379);

    @Container
    @ServiceConnection
    static PostgreSQLContainer postgres = new PostgreSQLContainer("postgres:17-alpine");

    @Autowired OrderService orders;
    @Autowired OrderQueryService queries;
    @Autowired CacheManager caches;

    @Test
    void cachedOrderRoundTripsThroughJson() {
        UUID id = orders.place(TestOrders.request()).id();

        OrderResponse first = queries.findById(id);
        OrderResponse cached = caches.getCache("orders").get(id, OrderResponse.class);

        assertThat(cached).isEqualTo(first);   // records: field-by-field equality
    }
}
```

Testcontainers setup is covered in [Testing, logging and libraries](04-testing-logging-libraries.md#9-testcontainers).

### Metrics

With Actuator, Boot binds cache metrics to Micrometer for caches that exist at startup (and for Caffeine only if `recordStats` is enabled):

| Metric | Meaning |
|---|---|
| `cache.gets{result=hit}` / `{result=miss}` | Hit ratio = hit / (hit + miss) |
| `cache.puts` | Writes |
| `cache.evictions` | Size- or policy-based removals (not explicit evicts) |
| `cache.size` | Entries (Caffeine; Redis does not report size cheaply) |

The `/actuator/caches` endpoint lists caches and can clear them (`DELETE /actuator/caches/{name}`), which is handy for operations and dangerous to expose publicly. Actuator configuration is in [Spring core and Boot](05-spring-core-and-boot.md#18-actuator).

Watch the **hit ratio**: a cache below about 50 % hits is often costing more (memory, serialization, staleness risk) than it saves. Also watch database load before and after: that is the number the cache was supposed to change.

---

## 10. Scheduling with @Scheduled

`@Scheduled` runs a bean method on a trigger. It is part of `spring-context`; no extra dependency is needed. Enable it once:

```java
@Configuration
@EnableScheduling
class SchedulingConfig { }
```

### Trigger types

| Attribute | Semantics | Example |
|---|---|---|
| `fixedDelay` | Wait N after the **end** of the previous run | Polling, cleanup: never overlaps with itself |
| `fixedRate` | Start every N, measured from the **start** of the previous run | Metrics sampling, heartbeats |
| `initialDelay` | Delay before the first run (with `fixedDelay`/`fixedRate`) | Let the application warm up |
| `cron` | Calendar expression, with optional `zone` | "02:00 every night", "every weekday at 9:00" |
| `timeUnit` | Unit of the numeric attributes (default milliseconds) | `timeUnit = TimeUnit.SECONDS` |
| `*String` variants | Same, from a property placeholder | `fixedDelayString = "${orders.cleanup.interval}"` |

```java
package com.example.orders;

@Component
class OrderMaintenanceJobs {

    private static final Logger log = LoggerFactory.getLogger(OrderMaintenanceJobs.class);

    private final OrderRepository orders;
    private final Clock clock;

    OrderMaintenanceJobs(OrderRepository orders, Clock clock) {
        this.orders = orders;
        this.clock = clock;
    }

    // Cancel orders that stayed NEW for more than 30 minutes; next run starts 1 minute after this one ends
    @Scheduled(fixedDelayString = "${orders.stale-check.interval:1m}", initialDelayString = "30s")
    @Transactional
    public void cancelStaleOrders() {
        Instant cutoff = clock.instant().minus(Duration.ofMinutes(30));
        int cancelled = orders.cancelNewOrdersCreatedBefore(cutoff);   // one bulk UPDATE
        if (cancelled > 0) {
            log.info("Cancelled {} stale orders created before {}", cancelled, cutoff);
        }
    }

    // 02:30 every day, Rome time (handles daylight saving changes)
    @Scheduled(cron = "${orders.report.cron:0 30 2 * * *}", zone = "Europe/Rome")
    public void nightlyReport() { /* ... */ }
}
```

Duration strings such as `30s`, `1m`, `2h` or ISO-8601 (`PT1M`) are accepted by the `*String` attributes. Inject a `Clock` instead of calling `Instant.now()` so tests can control time.

### Cron expressions

Spring cron expressions have **six** fields (seconds first), unlike Unix cron's five:

```text
┌───────────── second (0-59)
│ ┌───────────── minute (0-59)
│ │ ┌───────────── hour (0-23)
│ │ │ ┌───────────── day of month (1-31)
│ │ │ │ ┌───────────── month (1-12 or JAN-DEC)
│ │ │ │ │ ┌───────────── day of week (0-7 or MON-SUN; 0 and 7 are Sunday)
│ │ │ │ │ │
0 30 2 * * *
```

| Expression | Meaning |
|---|---|
| `0 0 * * * *` | Top of every hour |
| `0 */15 * * * *` | Every 15 minutes |
| `0 0 9 * * MON-FRI` | 09:00 on weekdays |
| `0 0 0 1 * *` | Midnight on the first of each month |
| `0 0 18 L * *` | 18:00 on the last day of the month |
| `0 0 12 * * FRI#2` | Noon on the second Friday of the month |
| `0 0 9 1W * *` | 09:00 on the weekday nearest the 1st |
| `@daily`, `@hourly`, `@weekly`, `@monthly`, `@yearly` | Macros |
| `-` | Disabled (`Scheduled.CRON_DISABLED`); handy as a property value per environment |

Kubernetes CronJobs and Unix crontab use **five** fields (no seconds). Copying an expression between them is a classic mistake.

Always set `zone` on cron schedules that mean a wall-clock time. Without it the JVM default zone is used, which in a container is usually UTC. With a zone that observes daylight saving time, a job at 02:30 is skipped on the night the clocks jump forward and runs once (not twice) when they fall back; pick a time outside 02:00-03:00 if that matters.

### Rules for scheduled methods

- The method takes no arguments. The return value is ignored (Framework 6.1+ also supports reactive return types and Kotlin `suspend` functions, which it subscribes to).
- It must be on a Spring bean. It can be on any visibility, but `@Transactional` on the same method only applies through the proxy, which works because the scheduler calls the proxied bean.
- **Exceptions do not stop the schedule.** For repeating tasks the default error handler logs the exception and the next run happens as planned. That also means failures are easy to miss: emit a metric or alert (section 11).
- A scheduled task that is still running when the next trigger fires is **not** started again in parallel on a platform-thread scheduler; it is delayed. Long runs therefore shift the schedule (see the virtual-thread caveat below).
- Every instance of the service runs every `@Scheduled` method. In a cluster, add ShedLock (section 12) or move the job out of the service.

### Dynamic schedules

`@Scheduled` reads its configuration once at startup. To change the interval at runtime, or to register tasks programmatically, implement `SchedulingConfigurer`:

```java
@Configuration
@EnableScheduling
class DynamicSchedulingConfig implements SchedulingConfigurer {

    private final ReminderSettings settings;     // e.g. backed by a database row

    DynamicSchedulingConfig(ReminderSettings settings) {
        this.settings = settings;
    }

    @Override
    public void configureTasks(ScheduledTaskRegistrar registrar) {
        registrar.addTriggerTask(
                this::sendReminders,
                context -> {
                    // Called after every run to compute the next execution time
                    Instant last = Optional.ofNullable(context.lastCompletion()).orElseGet(Instant::now);
                    return last.plus(settings.reminderInterval());
                });
    }

    private void sendReminders() { /* ... */ }
}
```

For schedules that are really per-customer data (thousands of different times, created and cancelled at runtime, surviving restarts), use Quartz (section 13) or a database table polled by one `@Scheduled` method.

### A note on `@Async`

`@Scheduled` decides **when**; `@Async` decides **on which thread**. Annotating a scheduled method with `@Async` hands each run to the task executor, so runs can overlap. That is rarely what you want for jobs; prefer a dedicated executor inside the method if the job fans out work. `@Async` itself is covered in [Spring core and Boot](05-spring-core-and-boot.md#13-other-core-features-worth-knowing).

---

## 11. Configuring the TaskScheduler

All `@Scheduled` methods share one `TaskScheduler`. Spring Boot auto-configures it.

### Platform threads (default)

By default Boot creates a `ThreadPoolTaskScheduler` with **one thread**. One slow job delays every other job.

```yaml
spring:
  task:
    scheduling:
      pool:
        size: 4                            # enough threads for jobs that may run at the same time
      thread-name-prefix: "sched-"
      shutdown:
        await-termination: true            # let running jobs finish on shutdown...
        await-termination-period: 30s      # ...for at most this long
```

### Virtual threads

With virtual threads enabled, Boot switches to a `SimpleAsyncTaskScheduler`: a single scheduler thread computes triggers and each execution runs on a new virtual thread.

```yaml
spring:
  threads:
    virtual:
      enabled: true
  task:
    scheduling:
      simple:
        concurrency-limit: 10              # optional cap on concurrent executions
```

This removes the "one slow job blocks the others" problem without sizing a pool. Two consequences:

- Blocking I/O in jobs is cheap (the carrier thread is released), which suits jobs that call databases and HTTP services.
- Because runs are dispatched to new threads, a `fixedRate` or `cron` task whose run takes longer than its period **can overlap with itself**. Use `fixedDelay`, a lock (`ReentrantLock.tryLock()` per job, or ShedLock), or guard state explicitly. Fixed-delay tasks are executed on the scheduler thread itself, so they never overlap.

> **Note.** This is how `SimpleAsyncTaskScheduler` works in Spring Framework 6.1 through 7.1: fixed-delay tasks block the scheduler thread ("traditional fixed-delay semantics"), while fixed-rate and cron executions are only handed off to a new thread, and the next trigger does not wait for the previous run to finish. Its concurrency limit (`setConcurrencyLimit`) is unlimited by default, so nothing else prevents overlap. Virtual threads themselves are explained in [Concurrency and the JVM](02-concurrency-and-jvm.md#10-virtual-threads).

### Customizing the scheduler

To change something properties do not cover, customize the auto-configured builder rather than declaring your own `TaskScheduler` bean (which makes Boot back off entirely):

```java
@Configuration
class SchedulerCustomization {

    private static final Logger log = LoggerFactory.getLogger(SchedulerCustomization.class);

    @Bean
    ThreadPoolTaskSchedulerCustomizer schedulerErrors(MeterRegistry meters) {
        return scheduler -> scheduler.setErrorHandler(e -> {
            log.error("Scheduled task failed", e);
            meters.counter("orders.scheduled.failures").increment();   // something to alert on
        });
    }
}
```

There is a matching `SimpleAsyncTaskSchedulerCustomizer` for the virtual-thread variant. If you do declare your own `TaskScheduler` or `ScheduledExecutorService` bean, `@Scheduled` uses it; with several candidates, name one `taskScheduler` or set it through `SchedulingConfigurer.configureTasks(registrar -> registrar.setScheduler(...))`.

### Observability

- Spring Framework 6.1+ records an observation for every `@Scheduled` execution; with Actuator and Micrometer you get the `tasks.scheduled.execution` timer tagged with the class (`code.namespace`), method (`code.function`), `outcome` (`SUCCESS`/`ERROR`) and `exception`. Alert on error outcomes and on a missing recent success.
- `/actuator/scheduledtasks` lists the registered tasks with their triggers and, in recent versions, the last execution time and status.
- Log the start, the end, the number of items processed and the duration. A job that silently does nothing for weeks is the most common scheduling failure.

Metrics and tracing in general: [Microservices](09-microservices-spring-cloud.md#8-observability-metrics-tracing-and-correlated-logs).

### Testing scheduled jobs

Test the job's logic by calling the method directly, not by waiting for the scheduler:

```java
@Test
void cancelsOrdersOlderThanThirtyMinutes() {
    Clock fixed = Clock.fixed(Instant.parse("2026-12-08T10:00:00Z"), ZoneOffset.UTC);
    var jobs = new OrderMaintenanceJobs(orders, fixed);

    jobs.cancelStaleOrders();

    verify(orders).cancelNewOrdersCreatedBefore(Instant.parse("2026-12-08T09:30:00Z"));
}
```

To verify that the schedule is wired, check the cron expression with `CronExpression.parse(expr).next(dateTime)`, or use Awaitility in a `@SpringBootTest` with a short interval from a test property. Turn scheduling off in most integration tests so jobs do not interfere: put `@EnableScheduling` on a configuration class guarded by a property (`@ConditionalOnProperty(name = "orders.scheduling.enabled", matchIfMissing = true)`) and set it to `false` in tests.

---

## 12. Running a task once per cluster: ShedLock

With three instances of the orders service, `cancelStaleOrders` runs three times per minute. That is harmless for an idempotent bulk update, wasteful for a report, and wrong for "send the nightly settlement email". [ShedLock](https://github.com/lukas-krecan/ShedLock) makes sure a scheduled method runs on **at most one node at a time** by taking a named lock in a shared store (the database you already have, Redis, MongoDB, ZooKeeper and others) before running it.

ShedLock is not a scheduler and not a distributed queue: every node still triggers the method; the nodes that fail to get the lock skip that run.

### Setup with the JDBC provider

```sql
-- Flyway: V12__shedlock.sql (PostgreSQL)
CREATE TABLE shedlock (
    name       VARCHAR(64)  NOT NULL,
    lock_until TIMESTAMP    NOT NULL,
    locked_at  TIMESTAMP    NOT NULL,
    locked_by  VARCHAR(255) NOT NULL,
    PRIMARY KEY (name)
);
```

```java
import net.javacrumbs.shedlock.core.LockProvider;
import net.javacrumbs.shedlock.provider.jdbctemplate.JdbcTemplateLockProvider;
import net.javacrumbs.shedlock.spring.annotation.EnableSchedulerLock;

@Configuration
@EnableScheduling
@EnableSchedulerLock(defaultLockAtMostFor = "10m")
class SchedulingConfig {

    @Bean
    LockProvider lockProvider(DataSource dataSource) {
        return new JdbcTemplateLockProvider(
                JdbcTemplateLockProvider.Configuration.builder()
                        .withJdbcTemplate(new JdbcTemplate(dataSource))
                        .usingDbTime()            // use the database clock, not each node's clock
                        .build());
    }
}
```

### Annotating jobs

```java
@Scheduled(cron = "0 0 3 * * *", zone = "Europe/Rome")
@SchedulerLock(name = "orders.settlement-email", lockAtMostFor = "15m", lockAtLeastFor = "1m")
public void sendSettlementEmail() {
    LockAssert.assertLocked();      // fails fast if the lock is not actually applied (misconfiguration)
    // ...
}
```

| Attribute | Meaning | How to choose |
|---|---|---|
| `name` | Lock name; one row in `shedlock` | Unique per job; stable across releases |
| `lockAtMostFor` | Lock expires after this even if the node never releases it (crash) | Well above the longest normal run; if a run exceeds it, a second node may start |
| `lockAtLeastFor` | Lock is held at least this long, even if the run finishes earlier | Longer than the clock skew between nodes; prevents another node from re-running a 50 ms job in the same second |

### How it behaves

- If the job runs longer than `lockAtMostFor`, the lock expires and another node can start the same job. Either set a generous value, or use `KeepAliveLockProvider` (wraps a provider and extends the lock while the job is running; minimum `lockAtMostFor` of 30 s).
- If the node holding the lock is killed, the job does not run again until `lockAtMostFor` has passed.
- ShedLock does not queue skipped executions. If node A holds the lock when node B's trigger fires, B's run is simply skipped.
- `@SchedulerLock` works on any Spring bean method, not only `@Scheduled` ones, because it is applied through a method proxy (`interceptMode = PROXY_METHOD`, the default). The same self-invocation limits apply.

### Providers

| Provider | Artifact | Notes |
|---|---|---|
| JDBC (`JdbcTemplateLockProvider`) | `shedlock-provider-jdbc-template` | Default choice if you have a relational database; use `usingDbTime()` |
| Redis (`RedisLockProvider`) | `shedlock-provider-redis-spring` | Fine for scheduling; SET NX-style lock can be lost on Redis failover |
| MongoDB, DynamoDB, ZooKeeper, Hazelcast, etcd, Consul, Kubernetes and others | `shedlock-provider-*` | Use what you already run |

> **Version note.** ShedLock 7.x targets JDK 17+ and is tested with Spring 7 / Spring Boot 4 (6.x covers Spring 6.2 / Boot 3.x). Package names (`net.javacrumbs.shedlock...`) have been stable across major versions.

### Alternatives to ShedLock

| Alternative | When |
|---|---|
| Make the job idempotent and let every node run it | Bulk `UPDATE ... WHERE status='NEW' AND created_at < :cutoff` is already safe to run concurrently |
| `SELECT ... FOR UPDATE SKIP LOCKED` work queue | Many items, many nodes: each node claims a batch of rows; scales out instead of electing one runner (see the outbox relay in [Spring data and messaging](07-spring-data-and-messaging.md#15-the-transactional-outbox-pattern)) |
| Leader election (Spring Integration `LockRegistryLeaderInitiator`, Kubernetes leases) | A node must stay the single active runner for a long time |
| Quartz clustering | You already need Quartz for other reasons |
| Kubernetes CronJob | The job should not run inside the service at all |

---

## 13. Quartz

[Quartz](https://www.quartz-scheduler.org/) is a full job scheduler: jobs and triggers are separate objects, schedules can be stored in a database, survive restarts, are handled consistently when they are missed, and run once across a cluster of nodes. Spring Boot auto-configures it.

### When Quartz is worth it

| Need | `@Scheduled` (+ ShedLock) | Quartz |
|---|---|---|
| A few fixed schedules defined in code | Yes | Overkill |
| Schedules created, changed and deleted at runtime (per customer, per order) | Awkward | Yes |
| Persisted schedules that survive restarts | No | Yes (JDBC job store) |
| Policy for runs missed while the application was down (misfires) | No (simply skipped) | Yes |
| One execution per trigger in a cluster, with load spread across nodes | One node per run via lock | Yes, built in |
| Calendars (skip holidays), job chaining, job data | No | Yes |

### Concepts

| Quartz type | Role |
|---|---|
| `Job` | The code to run (`execute(JobExecutionContext)`) |
| `JobDetail` | A named, stored definition of a job: job class + `JobDataMap` |
| `Trigger` | When to fire a `JobDetail`: `SimpleTrigger` (interval, repeat count) or `CronTrigger` |
| `Scheduler` | Stores jobs and triggers, fires them on its thread pool |
| `JobStore` | `RAMJobStore` (in memory) or JDBC (`JobStoreTX`, used by Boot as `LocalDataSourceJobStore`) |

One `JobDetail` can have many triggers; each trigger fires exactly one job.

### Configuration with Spring Boot

```yaml
spring:
  quartz:
    job-store-type: jdbc                 # memory (default) | jdbc
    jdbc:
      initialize-schema: never           # create the QRTZ_ tables with Flyway instead
    wait-for-jobs-to-complete-on-shutdown: true
    overwrite-existing-jobs: true        # update stored JobDetails defined as beans on startup
    properties:
      org.quartz.scheduler.instanceName: orders-scheduler
      org.quartz.scheduler.instanceId: AUTO
      org.quartz.jobStore.isClustered: true
      org.quartz.jobStore.clusterCheckinInterval: 10000
      org.quartz.jobStore.driverDelegateClass: org.quartz.impl.jdbcjobstore.PostgreSQLDelegate
      org.quartz.jobStore.useProperties: true    # JobDataMap holds strings only: no Java serialization in the DB
      org.quartz.threadPool.threadCount: 5
```

The DDL for each database ships inside the Quartz jar (`org/quartz/impl/jdbcjobstore/tables_postgres.sql`); copy it into a Flyway migration so the schema is versioned with the rest. Schema migrations: [Spring data and messaging](07-spring-data-and-messaging.md#9-schema-migrations-with-flyway-and-liquibase).

### A static job defined as beans

```java
@DisallowConcurrentExecution         // never run two instances of this JobDetail at once (cluster-wide)
class SettlementReportJob extends QuartzJobBean {

    private final SettlementService settlements;

    SettlementReportJob(SettlementService settlements) {   // Boot's job factory injects Spring beans
        this.settlements = settlements;
    }

    @Override
    protected void executeInternal(JobExecutionContext context) {
        settlements.sendDailyReport(LocalDate.now(ZoneId.of("Europe/Rome")).minusDays(1));
    }
}

@Configuration
class QuartzJobsConfig {

    @Bean
    JobDetail settlementReportJob() {
        return JobBuilder.newJob(SettlementReportJob.class)
                .withIdentity("settlement-report", "orders")
                .storeDurably()                 // keep the JobDetail even without triggers
                .build();
    }

    @Bean
    Trigger settlementReportTrigger(JobDetail settlementReportJob) {
        return TriggerBuilder.newTrigger()
                .forJob(settlementReportJob)
                .withIdentity("settlement-report-nightly", "orders")
                .withSchedule(CronScheduleBuilder.cronSchedule("0 0 4 * * ?")   // Quartz cron: note the '?'
                        .inTimeZone(TimeZone.getTimeZone("Europe/Rome"))
                        .withMisfireHandlingInstructionFireAndProceed())         // run once if missed
                .build();
    }
}
```

Boot registers every `JobDetail` and `Trigger` bean with the scheduler.

Quartz cron syntax differs from Spring's: it has an optional seventh field (year), and you must put `?` in either day-of-month or day-of-week. `0 0 4 * * ?` is valid Quartz; `0 0 4 * * *` is rejected.

### Dynamic jobs: customer reminders

The real strength of Quartz: schedules as data.

```java
@Service
class ReminderScheduler {

    private final Scheduler scheduler;

    ReminderScheduler(Scheduler scheduler) {
        this.scheduler = scheduler;
    }

    void schedule(UUID orderId, Instant remindAt) throws SchedulerException {
        JobDetail job = JobBuilder.newJob(OrderReminderJob.class)
                .withIdentity("reminder-" + orderId, "reminders")
                .usingJobData("orderId", orderId.toString())       // strings only (useProperties=true)
                .build();

        Trigger trigger = TriggerBuilder.newTrigger()
                .withIdentity("reminder-" + orderId, "reminders")
                .startAt(Date.from(remindAt))
                .withSchedule(SimpleScheduleBuilder.simpleSchedule()
                        .withMisfireHandlingInstructionFireNow())  // if the app was down, fire on startup
                .build();

        scheduler.scheduleJob(job, trigger);    // stored in QRTZ_ tables; survives restarts
    }

    void cancel(UUID orderId) throws SchedulerException {
        scheduler.deleteJob(JobKey.jobKey("reminder-" + orderId, "reminders"));
    }
}

class OrderReminderJob extends QuartzJobBean {

    private final ReminderService reminders;
    private String orderId;                  // populated from the JobDataMap by Spring's job factory

    OrderReminderJob(ReminderService reminders) {
        this.reminders = reminders;
    }

    public void setOrderId(String orderId) {
        this.orderId = orderId;
    }

    @Override
    protected void executeInternal(JobExecutionContext context) {
        reminders.send(UUID.fromString(orderId));
    }
}
```

### Misfires

A misfire is a trigger that should have fired but could not (application down, all threads busy). Quartz detects it when the delay exceeds `org.quartz.jobStore.misfireThreshold` (default 60 s) and applies the trigger's instruction:

| Instruction | Trigger type | Effect |
|---|---|---|
| `withMisfireHandlingInstructionFireNow` | Simple | Fire once immediately |
| `withMisfireHandlingInstructionNextWithRemainingCount` | Simple | Skip missed, continue with the next scheduled time |
| `withMisfireHandlingInstructionFireAndProceed` | Cron | Fire once now, then continue the normal schedule |
| `withMisfireHandlingInstructionDoNothing` | Cron | Skip missed runs entirely |
| `withMisfireHandlingInstructionIgnoreMisfires` | Both | Fire every missed run as soon as possible (can be many) |

Choose deliberately: a nightly report should probably fire once on recovery; a "check every minute" job should skip.

### Clustering

With `isClustered: true` and a shared JDBC job store, all nodes compete for triggers using row locks in `QRTZ_LOCKS`. Each trigger fires on exactly one node, and if a node dies mid-job, another node can recover jobs marked `requestRecovery`. Requirements: synchronized clocks across nodes (NTP), the same configuration everywhere, and unique `instanceId`s (`AUTO`).

Quartz on its own threads does not join Spring-managed transactions by default; put `@Transactional` on the service method the job calls, not on the job.

> **Version note.** Quartz 2.5.2 (`org.quartz-scheduler:quartz`) is the latest release on Maven Central in December 2026, and it is the version Spring Boot 4.2 manages (`quartz.version`), so do not declare a version yourself. Quartz releases are infrequent; the API shown has been stable since 2.x.

---

## 14. Kubernetes CronJobs

If the service runs on Kubernetes, the platform can schedule the work instead: a `CronJob` starts a **separate pod** on a schedule, runs it to completion and records success or failure. This is a good fit for heavy jobs (a Spring Batch import, a monthly reconciliation) that should not share CPU, memory and database connections with request handling.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: payment-reconciliation
spec:
  schedule: "15 1 * * *"              # five fields: minute hour day month weekday
  timeZone: "Europe/Rome"             # stable in Kubernetes 1.27+
  concurrencyPolicy: Forbid           # do not start a new run while the previous one is running
  startingDeadlineSeconds: 3600       # if missed (controller down), still start within an hour
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 5
  jobTemplate:
    spec:
      backoffLimit: 2                 # retry a failed pod twice
      activeDeadlineSeconds: 7200     # kill runs that take longer than 2 hours
      ttlSecondsAfterFinished: 86400
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: reconciliation
              image: registry.example.com/orders-batch:1.8.0
              args: ["--spring.batch.job.name=paymentReconciliationJob", "runDate=2026-12-08"]
              env:
                - name: SPRING_PROFILES_ACTIVE
                  value: batch
              resources:
                requests: { cpu: "500m", memory: "768Mi" }
                limits: { memory: "768Mi" }
```

In practice the `runDate` argument is computed by the job itself (yesterday) or passed by a wrapper script; a static value is shown to make the job parameters visible.

### The application side

A one-shot Spring Boot application must start without a web server, run the work and **exit with a meaningful status code** so Kubernetes can tell success from failure:

```yaml
# application-batch.yaml
spring:
  main:
    web-application-type: none        # no Tomcat in the batch pod
  batch:
    job:
      enabled: true                   # run the job on startup (section 17)
```

```java
@SpringBootApplication
public class OrdersBatchApplication {

    public static void main(String[] args) {
        // SpringApplication.exit returns the code from ExitCodeGenerator beans;
        // Spring Batch's runner contributes a non-zero code when the job fails
        System.exit(SpringApplication.exit(SpringApplication.run(OrdersBatchApplication.class, args)));
    }
}
```

### CronJob caveats

- Kubernetes guarantees "at least once, usually once": in rare cases two jobs can be created for one schedule, or none. Make the job idempotent; Spring Batch's job-instance check (same parameters cannot complete twice) is a natural guard.
- `concurrencyPolicy: Forbid` prevents overlap within one CronJob, not across two CronJobs.
- Logs disappear with the pod; ship them to central logging and alert on failed Jobs (`kube_job_status_failed` in kube-state-metrics).
- Pod startup time (JVM, Spring context) adds to every run; CDS/AOT cache or a native image help if jobs are frequent ([Spring core and Boot](05-spring-core-and-boot.md#24-faster-startup-on-the-jvm-cds-and-the-aot-cache)).

Probes, configuration and other Kubernetes basics are in [Microservices](09-microservices-spring-cloud.md#11-running-on-kubernetes).

---

## 15. Spring Batch: concepts and setup

[Spring Batch](https://spring.io/projects/spring-batch) is a framework for processing large data sets in **transactions of a bounded size** with **persisted progress**: if a run fails at record 1,250,000, a restart continues from the last committed chunk instead of from the beginning, and bad records can be skipped and reported instead of failing everything.

### When plain code is enough, and when it is not

| Situation | Use |
|---|---|
| A few thousand rows, a single SQL statement can do the work | `@Scheduled` + `JdbcClient` bulk `UPDATE` |
| A loop over a query with `TransactionTemplate` per page, no restart needed | Plain code ([Spring data and messaging](07-spring-data-and-messaging.md#8-transactions)) |
| Files or tables with 100k+ records, must restart where it failed | **Spring Batch** |
| Need counts of read/written/skipped records per run, history of runs | **Spring Batch** |
| Bad records must be skipped, logged and reported, not abort the run | **Spring Batch** |
| Continuous stream of events | Not batch: Kafka consumers ([Spring data and messaging](07-spring-data-and-messaging.md#12-kafka-with-spring-producers-and-consumers)) |
| Moving files between systems with routing | Apache Camel ([Apache Camel](08-apache-camel.md)) |

### The domain model

```text
Job "paymentReconciliationJob"
 └── JobInstance  (job + identifying parameters, e.g. runDate=2026-12-07)
      ├── JobExecution #1  FAILED   (one attempt to run the instance)
      │    ├── StepExecution "importPayments"   FAILED   read=120000 write=119500 skip=3
      │    └── ExecutionContext {reader position = 119500}
      └── JobExecution #2  COMPLETED  (restart: continues from 119500)
           ├── StepExecution "importPayments"   COMPLETED
           └── StepExecution "archiveInputFile" COMPLETED
```

| Concept | Meaning |
|---|---|
| `Job` | A sequence (or flow) of steps; a bean |
| `JobParameters` | Inputs of a run; **identifying** parameters define the `JobInstance` |
| `JobInstance` | A logical run: "the reconciliation for 2026-12-07". Can complete only once |
| `JobExecution` | One attempt at a `JobInstance`, with status, start/end time, exit status |
| `Step` | An independent phase: chunk-oriented (read/process/write) or a tasklet (one action) |
| `StepExecution` | One attempt at a step, with read/write/skip/commit counts |
| `ExecutionContext` | Key/value state saved at each commit (job- and step-level); how restart knows where to resume |
| `JobRepository` | Stores all of the above (`BATCH_*` tables) |
| `JobOperator` | Starts, stops, restarts, recovers and abandons executions |

### Spring Batch 6 and Spring Boot 4 changes

Spring Batch 6 (with Spring Boot 4) reorganized a lot. If you know Spring Batch 4 or 5, these are the changes that will surprise you:

| Change | Spring Batch 5 | Spring Batch 6 |
|---|---|---|
| Infrastructure package | `org.springframework.batch.item.*` | `org.springframework.batch.infrastructure.item.*` |
| Core domain packages | `org.springframework.batch.core.Job`, `.Step`, `.JobParameters` | `...core.job.Job`, `...core.step.Step`, `...core.job.parameters.JobParameters` |
| Listener interfaces | `org.springframework.batch.core.*Listener` | `org.springframework.batch.core.listener.*` |
| Default job repository | JDBC (needs a `DataSource`) | **Resourceless** (stores nothing) unless you choose JDBC or MongoDB |
| Store configuration | `@EnableBatchProcessing(dataSourceRef = ...)` | `@EnableBatchProcessing` + `@EnableJdbcJobRepository(dataSourceRef = ...)` |
| Launching | `JobLauncher.run(job, params)` | `JobOperator.start(job, params)` (`JobOperator` extends `JobLauncher`; `JobLauncher` deprecated) |
| Operating executions | `JobOperator` methods taking execution IDs | Methods taking a `JobExecution`: `restart`, `stop`, `abandon`, new `recover` |
| Exploring history | Separate `JobExplorer` bean | `JobRepository` extends `JobExplorer` |
| Chunk step | `chunk(size, transactionManager)` | `chunk(size)` + `.transactionManager(tm)`, new `ChunkOrientedStep` |
| Retry | Spring Retry library | Spring Framework 7 core retry (`org.springframework.core.retry`) |
| JSON | Jackson 2 | Jackson 3 (`JsonItemReader`, execution context serializer) |
| Command line | `CommandLineJobRunner` | `CommandLineJobOperator` |
| Boot starter | `spring-boot-starter-batch` (JDBC) | `spring-boot-starter-batch` (no persistence) or `spring-boot-starter-batch-jdbc` |
| Test utilities | `JobLauncherTestUtils` | `JobOperatorTestUtils` |

> **Version note.** Restarting a job instance that **failed under Spring Batch 5** is not supported after upgrading to 6, because job-parameter serialization changed; finish or abandon failed instances before upgrading. The `BATCH_JOB_SEQ` sequence was renamed to `BATCH_JOB_INSTANCE_SEQ`, and Spring Batch ships migration scripts. Spring Batch 6 also requires an `ObservationRegistry` bean for metrics (the Micrometer global registry is no longer used); Boot provides one with Actuator. Class and package names in this guide follow the Spring Batch 6.0 migration guide and Javadoc.

### Setup with Spring Boot 4

With `spring-boot-starter-batch-jdbc` and a `DataSource`, Boot auto-configures a JDBC `JobRepository`, a `JobOperator`, and a runner that launches jobs at startup. Do **not** add `@EnableBatchProcessing` when you want Boot's auto-configuration: it makes Boot back off completely (including schema initialization and the startup runner).

```yaml
spring:
  batch:
    jdbc:
      initialize-schema: never           # always | embedded | never; prefer Flyway for production
      table-prefix: BATCH_
      database-type: postgresql          # avoids a DB connection at startup (AOT / CDS training runs)
    job:
      enabled: false                     # do not run jobs at startup in the web service (see section 17)
      name: paymentReconciliationJob     # which job to run at startup when several exist
```

The metadata DDL ships inside `spring-batch-core` (`org/springframework/batch/core/schema-postgresql.sql`, one file per database). Copy it into a Flyway migration so it is versioned like your own tables.

> **Note.** `spring.batch.jdbc.initialize-schema` is still a supported property in Boot 4 (it lives in `spring-boot-batch-jdbc`, type `DatabaseInitializationMode`, default `embedded`): `always` runs the bundled `schema-*.sql` for your database at startup, `embedded` only for in-memory databases. It is fine for local development and tests; in production, owning the schema with Flyway (and `never` here) keeps the `BATCH_*` tables versioned and migrated like the rest of the database. The old `spring.batch.initialize-schema` name no longer works.

### Manual configuration

To take full control (several data sources, a non-default transaction manager, an asynchronous launcher), declare the infrastructure yourself:

```java
@Configuration
@EnableBatchProcessing(taskExecutorRef = "batchTaskExecutor")   // executor used by JobOperator.start
@EnableJdbcJobRepository(dataSourceRef = "batchDataSource", transactionManagerRef = "batchTransactionManager")
class BatchInfrastructureConfig {

    @Bean
    TaskExecutor batchTaskExecutor() {
        return new SimpleAsyncTaskExecutor("batch-");   // start() returns immediately; the job runs here
    }
}
```

Alternatively extend `JdbcDefaultBatchConfiguration` and override its methods. Either way, Boot's batch auto-configuration backs off.

### Where batch jobs run

| Option | Fit |
|---|---|
| Same application as the web service, launched by `@Scheduled` or a REST call | Small jobs; shares resources with request traffic |
| Separate application (same codebase, `batch` profile or module), launched by a Kubernetes CronJob | Recommended for heavy jobs: isolated resources, clear exit codes, independent scaling |
| Separate application launched by Quartz or an external workflow scheduler | Complex dependencies between jobs |

---

## 16. Chunk-oriented steps: readers, processors and writers

A chunk-oriented step repeats: **read** items one by one until the chunk is full, **process** each item, **write** the whole chunk, then **commit** the transaction and the step's `ExecutionContext` together. With a chunk size of 500, a failure loses at most the current 500 items of work, and a restart continues after the last commit.

```text
┌──────────────────────────── one transaction ────────────────────────────┐
│ read x500  ->  process x500  ->  write(Chunk of 500)  ->  save ExecutionContext │  commit
└─────────────────────────────────────────────────────────────────────────┘
repeat until read() returns null
```

### The orders example: payment reconciliation

Every night the payment provider drops `payments-<date>.csv`:

```text
payment_id,order_id,amount,currency,settled_at
pay_8812,6f1c3c0e-7d7e-4b8c-9a8e-1e2f0b7d5a10,129.90,EUR,2026-12-07T21:04:11Z
pay_8813,0b2a9c41-9d0f-4f2a-8f55-77c2a1e9c3b2,15.00,EUR,2026-12-07T21:05:02Z
```

The job reads the file, checks each payment against the order total, marks matching `NEW` orders as `PAID`, and records mismatches for a human to review.

```java
package com.example.orders.batch;

// Input and output types: records
public record PaymentRecord(String paymentId, UUID orderId, BigDecimal amount, String currency, Instant settledAt) { }

public record PaidOrder(UUID orderId, String paymentId, Instant paidAt) { }
```

### Reader

```java
import org.springframework.batch.core.configuration.annotation.StepScope;
import org.springframework.batch.infrastructure.item.file.FlatFileItemReader;
import org.springframework.batch.infrastructure.item.file.builder.FlatFileItemReaderBuilder;

@Configuration
class PaymentReconciliationReaders {

    @Bean
    @StepScope      // created per step execution, so job parameters can be injected
    FlatFileItemReader<PaymentRecord> paymentFileReader(
            @Value("#{jobParameters['inputFile']}") Resource inputFile) {
        return new FlatFileItemReaderBuilder<PaymentRecord>()
                .name("paymentFileReader")          // prefix for keys in the ExecutionContext (restart state)
                .resource(inputFile)
                .linesToSkip(1)                     // header
                .delimited()
                .names("paymentId", "orderId", "amount", "currency", "settledAt")
                .fieldSetMapper(fs -> new PaymentRecord(
                        fs.readString("paymentId"),
                        UUID.fromString(fs.readString("orderId")),
                        fs.readBigDecimal("amount"),
                        fs.readString("currency"),
                        Instant.parse(fs.readString("settledAt"))))
                .build();
    }
}
```

`@StepScope` delays bean creation until the step runs, so SpEL can read `jobParameters`, `jobExecutionContext` or `stepExecutionContext`. Step-scoped beans are proxies: declare the **concrete** return type (`FlatFileItemReader`, not `ItemReader`) so Spring Batch can detect that it is an `ItemStream` and save its position.

### Processor

```java
import org.springframework.batch.infrastructure.item.ItemProcessor;

@Component
class PaymentMatcher implements ItemProcessor<PaymentRecord, PaidOrder> {

    private final JdbcClient jdbc;

    PaymentMatcher(JdbcClient jdbc) {
        this.jdbc = jdbc;
    }

    @Override
    public PaidOrder process(PaymentRecord payment) {
        BigDecimal total = jdbc.sql("SELECT total FROM orders WHERE id = :id AND status = 'NEW'")
                .param("id", payment.orderId())
                .query(BigDecimal.class)
                .optional()
                .orElse(null);

        if (total == null) {
            return null;                          // null = filter: already paid, cancelled or unknown; not an error
        }
        if (total.compareTo(payment.amount()) != 0) {
            throw new AmountMismatchException(payment, total);   // skippable (section 18)
        }
        return new PaidOrder(payment.orderId(), payment.paymentId(), payment.settledAt());
    }
}
```

Returning `null` **filters** the item (counted as `filterCount`, not written). Throwing an exception fails the chunk unless the exception is configured as skippable or retryable.

The processor issues one query per item. For large volumes, look up the chunk's orders in one query (in the writer, or with an `ItemWriteListener`), or read from a join with a database reader instead of a file plus lookups.

### Writer

```java
import org.springframework.batch.infrastructure.item.database.JdbcBatchItemWriter;
import org.springframework.batch.infrastructure.item.database.builder.JdbcBatchItemWriterBuilder;

@Bean
JdbcBatchItemWriter<PaidOrder> paidOrderWriter(DataSource dataSource) {
    return new JdbcBatchItemWriterBuilder<PaidOrder>()
            .dataSource(dataSource)
            .sql("""
                 UPDATE orders
                    SET status = 'PAID', payment_id = :paymentId, paid_at = :paidAt
                  WHERE id = :orderId AND status = 'NEW'
                 """)
            .itemSqlParameterSourceProvider(item -> new MapSqlParameterSource()
                    .addValue("orderId", item.orderId())
                    .addValue("paymentId", item.paymentId())
                    .addValue("paidAt", Timestamp.from(item.paidAt())))
            .assertUpdates(false)     // 0 rows updated is fine: idempotent if re-run
            .build();
}
```

`JdbcBatchItemWriter` sends the whole chunk as one JDBC batch. The `AND status = 'NEW'` makes the write idempotent, which matters because a chunk can be processed again after a failure.

### The step and the job

```java
import org.springframework.batch.core.job.Job;
import org.springframework.batch.core.job.builder.JobBuilder;
import org.springframework.batch.core.repository.JobRepository;
import org.springframework.batch.core.step.Step;
import org.springframework.batch.core.step.builder.StepBuilder;

@Configuration
class PaymentReconciliationJobConfig {

    @Bean
    Step importPayments(JobRepository jobRepository,
                        PlatformTransactionManager transactionManager,
                        FlatFileItemReader<PaymentRecord> paymentFileReader,
                        PaymentMatcher paymentMatcher,
                        JdbcBatchItemWriter<PaidOrder> paidOrderWriter) {
        return new StepBuilder("importPayments", jobRepository)
                .<PaymentRecord, PaidOrder>chunk(500)
                .transactionManager(transactionManager)   // defaults to a resourceless one if omitted: set it!
                .reader(paymentFileReader)
                .processor(paymentMatcher)
                .writer(paidOrderWriter)
                .build();
    }

    @Bean
    Step archiveInputFile(JobRepository jobRepository, PlatformTransactionManager transactionManager) {
        return new StepBuilder("archiveInputFile", jobRepository)
                .tasklet((contribution, chunkContext) -> {
                    Object file = chunkContext.getStepContext().getJobParameters().get("inputFile");
                    // move the file to an archive location ...
                    return RepeatStatus.FINISHED;              // a tasklet runs until it returns FINISHED
                }, transactionManager)
                .build();
    }

    @Bean
    Job paymentReconciliationJob(JobRepository jobRepository, Step importPayments, Step archiveInputFile) {
        return new JobBuilder("paymentReconciliationJob", jobRepository)
                .start(importPayments)
                .next(archiveInputFile)
                .build();
    }
}
```

Without an explicit transaction manager, the new chunk-oriented step (`ChunkOrientedStepBuilder` in Spring Batch 6) uses a `ResourcelessTransactionManager`: each JDBC statement then auto-commits on its own and a failed chunk is **not** rolled back. Spring Boot does not fill this in for you: its batch auto-configuration uses the application's `PlatformTransactionManager` (or a `@BatchTransactionManager` bean) only for the `JobRepository`, not for the steps you build. Inject the auto-configured transaction manager into the step bean method, as above, and pass it for every step that writes to a database.

**Choosing the chunk size**: large enough to amortize commits and JDBC batches (100-1,000 is typical), small enough that a rollback is cheap and memory is bounded. Measure; the best value depends on item size and the writer.

### Flows: conditional steps

```java
return new JobBuilder("paymentReconciliationJob", jobRepository)
        .start(importPayments)
            .on("COMPLETED WITH SKIPS").to(reportMismatches)    // custom exit status set by a listener
        .from(importPayments)
            .on("*").to(archiveInputFile)
        .from(reportMismatches)
            .on("*").to(archiveInputFile)
        .end()
        .build();
```

Exit statuses are strings; a `StepExecutionListener.afterStep` can return a custom `ExitStatus` (for example when `skipCount > 0`). Keep flows simple: complex orchestration is easier to follow as separate jobs.

### Common readers and writers

All in `org.springframework.batch.infrastructure.item.*` (Spring Batch 6), each with a builder:

| Source / target | Reader | Writer | Notes |
|---|---|---|---|
| CSV / fixed-width files | `FlatFileItemReader` | `FlatFileItemWriter` | Restartable (tracks the line count) |
| JSON files | `JsonItemReader` | `JsonFileItemWriter` | Jackson 3 by default in Batch 6 |
| XML files | `StaxEventItemReader` | `StaxEventItemWriter` | Needs an OXM marshaller |
| SQL, paging | `JdbcPagingItemReader` | `JdbcBatchItemWriter` | Needs a unique sort key; each page is a new query |
| SQL, cursor | `JdbcCursorItemReader` | | One open cursor for the whole step; fast, but holds a connection |
| JPA | `JpaPagingItemReader`, `JpaCursorItemReader` | `JpaItemWriter` | Persistence context cleared per chunk |
| Spring Data repository | `RepositoryItemReader` | `RepositoryItemWriter` | Convenient; check the generated SQL |
| Kafka / AMQP / JMS | `KafkaItemReader`, `AmqpItemReader`, `JmsItemReader` | `KafkaItemWriter`, `AmqpItemWriter`, `JmsItemWriter` | Batch over a topic or queue |
| Several writers | | `CompositeItemWriter`, `ClassifierCompositeItemWriter` | Write each item to several targets, or route by type |
| Custom | Implement `ItemReader<T>` (+ `ItemStream` for restart) | Implement `ItemWriter<T>` (`write(Chunk<? extends T>)`) | |

Paging over a table you are **updating in the same step** (for example reading `status = 'NEW'` and setting `PAID`) shifts pages: rows drop out of the result set and the next page skips some. Use a cursor reader, page by a stable key (`id > :lastId`), or read the IDs into a staging table first.

---

## 17. Launching jobs, job parameters and restartability

### Job parameters and job instances

```java
JobParameters params = new JobParametersBuilder()
        .addLocalDate("runDate", LocalDate.of(2026, 12, 7))                         // identifying (default)
        .addString("inputFile", "file:/data/in/payments-2026-12-07.csv")
        .addString("requestedBy", "ops@example.com", false)                         // non-identifying
        .toJobParameters();
```

The job name plus the **identifying** parameters define the `JobInstance`. Starting `paymentReconciliationJob` with `runDate=2026-12-07` again after it completed fails with `JobInstanceAlreadyCompleteException`. That is a feature: it prevents processing the same day's payments twice. Non-identifying parameters (who triggered it) do not affect identity.

If a job must be runnable repeatedly, give it a `JobParametersIncrementer`:

```java
new JobBuilder("cacheWarmupJob", jobRepository)
        .incrementer(new RunIdIncrementer())     // adds run.id=1,2,3...; every start is a new instance
        .start(warmup)
        .build();
```

> **Version note.** In Spring Batch 6, when a job has an incrementer, `JobOperator.start(job, params)` **ignores** the parameters you pass (with a warning) and uses the incrementer's. Choose per job: business-identifying parameters (restartable, run-once semantics) or an incrementer (always a fresh instance), not both. `RunIdIncrementer` moved to `org.springframework.batch.core.job.parameters`.

### Starting a job at application startup

If `spring.batch.job.enabled` is `true` (the default), Boot's runner starts the single `Job` bean, or the one named by `spring.batch.job.name`, using non-option command-line arguments as job parameters:

```bash
java -jar orders-batch.jar --spring.batch.job.name=paymentReconciliationJob \
     runDate=2026-12-07,java.time.LocalDate \
     inputFile=file:/data/in/payments-2026-12-07.csv
```

Parameters use the format `name=value[,type[,identifying]]`; the type defaults to `String`. The process exit code reflects the job status (non-zero on failure), which is what a Kubernetes CronJob (section 14) needs. For a running service, set `spring.batch.job.enabled=false` so that a restart of a web pod does not start batch jobs.

### Starting a job programmatically

```java
import org.springframework.batch.core.launch.JobOperator;

@Component
class ReconciliationTrigger {

    private static final Logger log = LoggerFactory.getLogger(ReconciliationTrigger.class);

    private final JobOperator jobOperator;
    private final Job paymentReconciliationJob;
    private final Clock clock;

    ReconciliationTrigger(JobOperator jobOperator, Job paymentReconciliationJob, Clock clock) {
        this.jobOperator = jobOperator;
        this.paymentReconciliationJob = paymentReconciliationJob;
        this.clock = clock;
    }

    @Scheduled(cron = "0 15 1 * * *", zone = "Europe/Rome")
    @SchedulerLock(name = "orders.payment-reconciliation", lockAtMostFor = "2h")
    public void runForYesterday() throws Exception {
        LocalDate runDate = LocalDate.now(clock.withZone(ZoneId.of("Europe/Rome"))).minusDays(1);
        JobParameters params = new JobParametersBuilder()
                .addLocalDate("runDate", runDate)
                .addString("inputFile", "file:/data/in/payments-" + runDate + ".csv")
                .toJobParameters();

        JobExecution execution = jobOperator.start(paymentReconciliationJob, params);
        // Synchronous by default: returns when the job has finished
        log.info("Reconciliation for {} finished with {}", runDate, execution.getStatus());
    }
}
```

`start` runs synchronously unless the `JobOperator` was given an asynchronous `TaskExecutor` (section 15, manual configuration). From an HTTP endpoint, launch asynchronously and return `202 Accepted` with the execution ID; never hold an HTTP request open for a batch job. Spring Batch 6 also has `CommandLineJobOperator` to start, stop and restart jobs from a shell outside Boot's runner.

### Restart

When a run fails, the `JobExecution` is `FAILED` and the step's `ExecutionContext` holds the last committed position. Starting the same job with the **same identifying parameters**, or calling `restart`, creates a new `JobExecution` of the same `JobInstance` that:

- skips steps that already `COMPLETED` (unless `allowStartIfComplete(true)`);
- re-runs the failed step, and restartable readers (`ItemStream`s with `saveState = true`, the default) resume after the last committed item.

```java
JobExecution failed = jobRepository.getLastJobExecution("paymentReconciliationJob", params);
JobExecution restarted = jobOperator.restart(failed);
```

| Setting | Effect |
|---|---|
| `JobBuilder.preventRestart()` | Job cannot be restarted; failed instances must be run again with new parameters |
| `startLimit(3)` on a step | A step may be started at most three times per job instance |
| `allowStartIfComplete(true)` on a step | Re-run this step even if it completed in a previous execution (for example a cleanup step) |
| Reader `.saveState(false)` | Do not store position; for readers that are not restartable or are shared by several threads |

### Stopping, abandoning and recovering

| Situation | Action |
|---|---|
| Stop a running job gracefully | `jobOperator.stop(execution)`: the step stops at the next chunk boundary, status `STOPPED`, restartable |
| Process killed (OOM, node lost): the execution stays `STARTED` forever and blocks restarts | `jobOperator.recover(execution)` (new in Spring Batch 6) marks it `FAILED` so it can be restarted |
| Never restart this execution | `jobOperator.abandon(execution)`: status `ABANDONED` |

Before Spring Batch 6, recovering a stuck `STARTED` execution meant updating `BATCH_JOB_EXECUTION` and `BATCH_STEP_EXECUTION` by hand; you will still find runbooks with that SQL.

### Making jobs restart-safe

- Writers should be **idempotent** (conditional updates, upserts, or a natural key with `ON CONFLICT DO NOTHING`), because the last uncommitted chunk is processed again.
- Readers must read the **same items in the same order** on restart: sort by a unique key; do not depend on directory listing order.
- Do not keep state in fields of singleton beans; put it in the `ExecutionContext`, and keep it small (it is serialized at every commit).
- Side effects that cannot be rolled back (emails, HTTP calls) belong in a separate step after the data step, or behind an outbox ([Spring data and messaging](07-spring-data-and-messaging.md#15-the-transactional-outbox-pattern)).

### Querying history

`JobRepository` (which now includes the former `JobExplorer` methods) answers "what ran, when, with what result":

```java
List<JobInstance> recent = jobRepository.getJobInstances("paymentReconciliationJob", 0, 10);
JobExecution last = jobRepository.getLastJobExecution("paymentReconciliationJob", params);
last.getStepExecutions().forEach(s ->
        log.info("{}: read={} written={} skipped={} filtered={}",
                s.getStepName(), s.getReadCount(), s.getWriteCount(), s.getSkipCount(), s.getFilterCount()));
```

The `BATCH_*` tables grow forever. Purge old executions periodically with a small scheduled job that deletes rows older than N days (children first: step execution context, step executions, job execution context, params, job executions, instances).

---

## 18. Fault tolerance: skip, retry and listeners

By default any exception fails the step. A fault-tolerant step can **retry** transient errors and **skip** bad items, up to configured limits.

```java
@Bean
Step importPayments(JobRepository jobRepository, PlatformTransactionManager transactionManager,
                    FlatFileItemReader<PaymentRecord> reader, PaymentMatcher processor,
                    JdbcBatchItemWriter<PaidOrder> writer, MismatchRecorder mismatchRecorder) {
    return new StepBuilder("importPayments", jobRepository)
            .<PaymentRecord, PaidOrder>chunk(500)
            .transactionManager(transactionManager)
            .reader(reader)
            .processor(processor)
            .writer(writer)
            .faultTolerant()
            .retry(TransientDataAccessException.class)   // deadlocks, lock timeouts, connection blips
            .retryLimit(2)                                 // retries after the first attempt (Batch 6 semantics)
            .skip(FlatFileParseException.class)            // malformed line
            .skip(AmountMismatchException.class)           // business validation failure
            .skipLimit(50)                                 // more than 50 bad records: fail the step
            .skipListener(mismatchRecorder)                // record what was skipped
            .build();
}
```

The same can be expressed with policies, which is more flexible (custom decisions, different handling per exception):

```java
RetryPolicy retryPolicy = RetryPolicy.builder()                 // org.springframework.core.retry.RetryPolicy
        .maxRetries(2)
        .includes(TransientDataAccessException.class)
        .build();

SkipPolicy skipPolicy = new LimitCheckingExceptionHierarchySkipPolicy(
        Set.of(FlatFileParseException.class, AmountMismatchException.class), 50);

new StepBuilder("importPayments", jobRepository)
        .<PaymentRecord, PaidOrder>chunk(500)
        // ... transaction manager, reader, processor, writer
        .faultTolerant()
        .retryPolicy(retryPolicy)
        .skipPolicy(skipPolicy)
        .build();
```

> **Version note.** Spring Batch 6's chunk-oriented step bases retry on Spring Framework 7's core retry support instead of the Spring Retry library, and `retryLimit(n)` now counts retries **after** the first attempt (in Batch 5 it counted total attempts, so subtract one when migrating). Retries run in place inside the chunk transaction. The deprecated `chunk(size, transactionManager)` form keeps the old implementation and is scheduled for removal. `LimitCheckingExceptionHierarchySkipPolicy` (new in 6.0) takes the set of skippable exception types (subclasses included) and the skip limit, which must be greater than zero.

### How skip works

- **Read errors** (`FlatFileParseException`): the item is skipped and reading continues.
- **Process errors**: the item is skipped; the rest of the chunk continues.
- **Write errors**: the writer received a whole chunk, so Spring Batch cannot know which item failed. It **scans** the chunk: writes items one at a time to find the bad one, skips it, and commits the rest. A writer that fails often turns 500-item batches into 500 single writes, so validate in the processor and keep write failures rare.

Skip only **item-specific** problems (bad data). Do not skip infrastructure errors (database down): every item would be skipped until the limit, or worse, the run "succeeds" with nothing done.

### Retry vs skip vs fail

| Error | Example | Configure as |
|---|---|---|
| Transient, likely to succeed on retry | Deadlock, lock timeout, HTTP 503 from a dependency | Retry (small limit) |
| Bad input item | Malformed line, validation failure, unknown order | Skip (with a limit) and record |
| Systemic | Wrong file, database unreachable, bug | Fail the step; fix the cause and restart |

For calls to remote services inside a processor, retry at the client with Framework 7's `@Retryable` or Resilience4j ([Microservices](09-microservices-spring-cloud.md#7-resilience-with-resilience4j)); keep batch-level retry for errors that require re-running the chunk transaction.

### Listeners

Listeners hook into the lifecycle for logging, metrics, reporting and cleanup. In Spring Batch 6 the interfaces live in `org.springframework.batch.core.listener`.

| Listener | Callbacks | Typical use |
|---|---|---|
| `JobExecutionListener` | `beforeJob`, `afterJob` | Notify on failure, timing, cleanup |
| `StepExecutionListener` | `beforeStep`, `afterStep` (can change the `ExitStatus`) | Custom exit status for flows |
| `ChunkListener` | `beforeChunk`, `afterChunk`, `onChunkError` | Progress logging |
| `ItemReadListener` / `ItemProcessListener` / `ItemWriteListener` | Around each item operation | Detailed diagnostics |
| `SkipListener` | `onSkipInRead`, `onSkipInProcess`, `onSkipInWrite` | Write skipped items to an error table or file |

```java
@Component
class MismatchRecorder implements SkipListener<PaymentRecord, PaidOrder> {

    private static final Logger log = LoggerFactory.getLogger(MismatchRecorder.class);

    private final JdbcClient jdbc;

    MismatchRecorder(JdbcClient jdbc) {
        this.jdbc = jdbc;
    }

    @Override
    public void onSkipInProcess(PaymentRecord payment, Throwable t) {
        jdbc.sql("""
                 INSERT INTO payment_mismatches (payment_id, order_id, amount, reason)
                 VALUES (:pid, :oid, :amount, :reason)
                 ON CONFLICT (payment_id) DO NOTHING
                 """)
            .param("pid", payment.paymentId())
            .param("oid", payment.orderId())
            .param("amount", payment.amount())
            .param("reason", t.getMessage())
            .update();                                   // idempotent: a chunk may be processed again
    }

    @Override
    public void onSkipInRead(Throwable t) {
        if (t instanceof FlatFileParseException e) {     // carries the line number and raw input
            log.warn("Unparseable line {}: {}", e.getLineNumber(), e.getInput());
        }
    }
}

@Component
class JobFailureNotifier implements JobExecutionListener {

    @Override
    public void afterJob(JobExecution execution) {
        if (execution.getStatus() == BatchStatus.FAILED) {
            // send an alert with execution.getAllFailureExceptions() ...
        }
    }
}
```

Register job listeners with `JobBuilder.listener(...)` and step listeners with `.listener(...)` / `.skipListener(...)` on the step builder; readers, processors and writers that implement listener interfaces are registered automatically. Annotation-based listeners (`@BeforeStep`, `@AfterStep`, `@OnSkipInProcess` and so on) work as well.

> **Version note.** In Spring Batch 6, `ChunkListener` callbacks run inside the chunk transaction (`afterChunkError` became `onChunkError`), and an exception thrown by any listener fails the step with `FatalStepExecutionException` instead of being subject to skip/retry. Keep listeners simple and defensive.

### Observability

Spring Batch records Micrometer observations for jobs and steps (job and step timers tagged with status) when an `ObservationRegistry` bean is present; Boot provides it with Actuator. Spring Batch 6 also emits JFR events for job and step executions, item reads and writes, and transactions ([JFR](02-concurrency-and-jvm.md#18-java-flight-recorder-and-mission-control)). Alert on failed executions and on jobs that did not run when expected: a missing success is as important as a failure.

---

## 19. Scaling: multi-threaded steps, partitioning and remote chunking

Make a single-threaded job fast first: the right chunk size, JDBC batching, no per-item queries, indexes on lookup columns. Then scale:

| Technique | How | Restartable | Ordering | Complexity |
|---|---|---|---|---|
| **Concurrent chunk processing** | One step, several threads process chunks | Limited | Lost | Low |
| **Parallel steps** | Independent steps in a `split` flow | Yes | Per step | Low |
| **Local partitioning** | Split the input into ranges; each partition is its own step execution on a thread pool | Yes, per partition | Per partition | Medium |
| **Remote partitioning** | Partitions run as worker steps on other JVMs (via messaging) | Yes, per partition | Per partition | High |
| **Remote chunking** | Manager reads; workers process and write items received over messaging | Partly | Lost | High |

### Concurrent chunk processing

```java
new StepBuilder("importPayments", jobRepository)
        .<PaymentRecord, PaidOrder>chunk(500)
        .transactionManager(transactionManager)
        .reader(reader)
        .processor(processor)
        .writer(writer)
        .taskExecutor(new SimpleAsyncTaskExecutor("import-"))   // enables concurrent processing
        .build();
```

In Spring Batch 6 the concurrent chunk-oriented step uses a producer/consumer model: the reader runs on one thread and fills a bounded queue; worker threads process and write. Processors and writers must be thread-safe, and the order of writes is not preserved. Restart cannot reconstruct which items were processed out of order, so for restartable jobs prefer partitioning. Virtual-thread executors suit I/O-bound processors; size the connection pool to the concurrency you allow.

### Parallel steps

```java
Flow exportFlow = new FlowBuilder<SimpleFlow>("export").start(exportPaidOrders).build();
Flow statsFlow = new FlowBuilder<SimpleFlow>("stats").start(computeDailyStats).build();

return new JobBuilder("nightlyJob", jobRepository)
        .start(importPayments)                                  // must finish first
        .split(new SimpleAsyncTaskExecutor("nightly-"))
        .add(exportFlow, statsFlow)                             // these two run in parallel
        .end()
        .build();
```

### Local partitioning

Split the input into independent ranges; each range becomes a worker `StepExecution` with its own `ExecutionContext`, so each partition restarts independently.

```java
import org.springframework.batch.core.partition.Partitioner;

@Component
class OrderSeqRangePartitioner implements Partitioner {

    private final JdbcClient jdbc;

    OrderSeqRangePartitioner(JdbcClient jdbc) {
        this.jdbc = jdbc;
    }

    @Override
    public Map<String, ExecutionContext> partition(int gridSize) {
        // Partition by a numeric, indexed column; random UUIDs do not split into useful ranges
        long min = jdbc.sql("SELECT coalesce(min(seq), 0) FROM orders WHERE status = 'PAID'").query(Long.class).single();
        long max = jdbc.sql("SELECT coalesce(max(seq), 0) FROM orders WHERE status = 'PAID'").query(Long.class).single();
        long size = (max - min) / gridSize + 1;

        Map<String, ExecutionContext> partitions = new HashMap<>();
        for (int i = 0; i < gridSize; i++) {
            ExecutionContext ctx = new ExecutionContext();
            ctx.putLong("minSeq", min + i * size);
            ctx.putLong("maxSeq", Math.min(max, min + (i + 1) * size - 1));
            partitions.put("partition" + i, ctx);
        }
        return partitions;
    }
}

@Bean
Step exportPaidOrdersManager(JobRepository jobRepository, Step exportPaidOrdersWorker,
                             OrderSeqRangePartitioner partitioner) {
    return new StepBuilder("exportPaidOrders.manager", jobRepository)
            .partitioner("exportPaidOrders.worker", partitioner)
            .step(exportPaidOrdersWorker)
            .gridSize(4)
            .taskExecutor(new SimpleAsyncTaskExecutor("export-"))
            .build();
}

@Bean
@StepScope
JdbcPagingItemReader<OrderRow> partitionReader(DataSource dataSource,
        @Value("#{stepExecutionContext['minSeq']}") Long minSeq,
        @Value("#{stepExecutionContext['maxSeq']}") Long maxSeq) {
    return new JdbcPagingItemReaderBuilder<OrderRow>()
            .name("partitionReader")
            .dataSource(dataSource)
            .selectClause("SELECT id, customer_id, total, seq")
            .fromClause("FROM orders")
            .whereClause("WHERE status = 'PAID' AND seq BETWEEN :minSeq AND :maxSeq")
            .parameterValues(Map.of("minSeq", minSeq, "maxSeq", maxSeq))
            .sortKeys(Map.of("seq", Order.ASCENDING))     // Spring Batch's Order enum, not the domain Order
            .pageSize(500)
            .rowMapper(new DataClassRowMapper<>(OrderRow.class))
            .build();
}
```

`gridSize` is a hint to the partitioner; the executor's concurrency decides how many partitions run at once. Each partition gets its own reader instance through `@StepScope`. Note the name clash: Spring Batch's sort-order enum is also called `Order`, so qualify one of them when the domain `Order` is in scope.

### Remote partitioning and remote chunking

Both live in `spring-batch-integration` and use Spring Integration channels over a broker (Kafka, RabbitMQ, JMS):

- **Remote partitioning**: the manager sends partition descriptors (an `ExecutionContext` each); workers on other JVMs run a full worker step against the shared `JobRepository`. Only metadata travels over the broker. Configured with `@EnableBatchIntegration` and the `RemotePartitioningManagerStepBuilderFactory` / `RemotePartitioningWorkerStepBuilderFactory` builders.
- **Remote chunking**: the manager reads items and sends **the items themselves** in chunks to workers, which process and write them and reply. Worth it only when processing is far more expensive than reading. Builders: `RemoteChunkingManagerBuilder` (instantiated directly: `new RemoteChunkingManagerBuilder("managerStep", jobRepository).outputChannel(requests).inputChannel(replies).<I, O>chunk(100)...`) on the manager, and the injected `RemoteChunkingWorkerBuilder` on the workers.

Prefer remote partitioning: less data over the wire and better restart semantics. Before either, consider simply running several CronJob pods, each with a different range as a job parameter.

> **Version note.** The remote partitioning builders (`RemotePartitioningManagerStepBuilderFactory`, `RemotePartitioningWorkerStepBuilderFactory`, provided as beans by `@EnableBatchIntegration`) keep their Spring Batch 5 names in 6.x. For remote chunking, Spring Batch 6.1 (the version Boot 4.2 manages) deprecates `RemoteChunkingManagerStepBuilderFactory` and `RemoteChunkingManagerStepBuilder` for removal in 7.0, in favour of `RemoteChunkingManagerBuilder`, which builds the new chunk-oriented step (so its transaction manager also defaults to a resourceless one). On Spring Batch 6.0, `RemoteChunkingManagerBuilder` does not exist yet; use the factory there.

---

## 20. Testing batch jobs

`spring-batch-test` provides `@SpringBatchTest`, which registers `JobOperatorTestUtils` (start jobs and single steps) and `JobRepositoryTestUtils` (create and remove metadata), and enables step-scope testing.

### End-to-end job test

```java
@SpringBootTest(properties = "spring.batch.job.enabled=false")   // do not auto-run jobs on context start
@SpringBatchTest
@Testcontainers
class PaymentReconciliationJobIT {

    @Container
    @ServiceConnection
    static PostgreSQLContainer postgres = new PostgreSQLContainer("postgres:17-alpine");

    @Autowired JobOperatorTestUtils jobOperatorTestUtils;
    @Autowired JobRepositoryTestUtils jobRepositoryTestUtils;
    @Autowired JdbcClient jdbc;

    static final JobParameters PARAMS = new JobParametersBuilder()
            .addLocalDate("runDate", LocalDate.of(2026, 12, 7))
            .addString("inputFile", "classpath:batch/payments-sample.csv")
            .toJobParameters();

    @BeforeEach
    void setUp(@Autowired Job paymentReconciliationJob) {
        jobOperatorTestUtils.setJob(paymentReconciliationJob);   // needed when there are several Job beans
        jobRepositoryTestUtils.removeJobExecutions();
        TestOrders.insertNewOrder(jdbc, UUID.fromString("6f1c3c0e-7d7e-4b8c-9a8e-1e2f0b7d5a10"), "129.90");
        TestOrders.insertNewOrder(jdbc, UUID.fromString("0b2a9c41-9d0f-4f2a-8f55-77c2a1e9c3b2"), "20.00");
    }

    @Test
    void marksMatchingOrdersPaidAndSkipsMismatches() throws Exception {
        JobExecution execution = jobOperatorTestUtils.startJob(PARAMS);

        assertThat(execution.getStatus()).isEqualTo(BatchStatus.COMPLETED);
        StepExecution step = execution.getStepExecutions().stream()
                .filter(s -> s.getStepName().equals("importPayments"))
                .findFirst().orElseThrow();
        assertThat(step.getWriteCount()).isEqualTo(1);
        assertThat(step.getSkipCount()).isEqualTo(1);          // 15.00 paid vs 20.00 total
        assertThat(jdbc.sql("SELECT count(*) FROM payment_mismatches").query(Long.class).single()).isEqualTo(1L);
    }

    @Test
    void sameRunDateCannotCompleteTwice() throws Exception {
        jobOperatorTestUtils.startJob(PARAMS);

        assertThatThrownBy(() -> jobOperatorTestUtils.startJob(PARAMS))
                .isInstanceOf(JobInstanceAlreadyCompleteException.class);
    }
}
```

The metadata schema must exist in the test database: include the Spring Batch DDL in your Flyway migrations (section 15) so tests and production use the same schema. Database testing with Testcontainers in general: [Spring data and messaging](07-spring-data-and-messaging.md#10-testing-the-data-layer).

### Testing a single step

```java
JobExecution execution = jobOperatorTestUtils.startStep("importPayments", PARAMS, new ExecutionContext());
assertThat(execution.getStatus()).isEqualTo(BatchStatus.COMPLETED);
```

### Testing step-scoped components

With `@SpringBatchTest`, step-scoped beans can be tested when the test class provides a `StepExecution` factory method; `StepScopeTestExecutionListener` picks it up automatically:

```java
@SpringBootTest(properties = "spring.batch.job.enabled=false")
@SpringBatchTest
class PaymentFileReaderTest {

    @Autowired FlatFileItemReader<PaymentRecord> paymentFileReader;

    public StepExecution getStepExecution() {
        return MetaDataInstanceFactory.createStepExecution(new JobParametersBuilder()
                .addString("inputFile", "classpath:batch/payments-sample.csv")
                .toJobParameters());
    }

    @Test
    void readsAndMapsLines() throws Exception {
        paymentFileReader.open(new ExecutionContext());
        try {
            PaymentRecord first = paymentFileReader.read();
            assertThat(first.paymentId()).isEqualTo("pay_8812");
            assertThat(first.amount()).isEqualByComparingTo("129.90");
        } finally {
            paymentFileReader.close();
        }
    }
}
```

### Unit tests

Processors and listeners are plain classes: test them without Spring. If a processor needs data, put the lookup behind a small interface so the test does not have to stub a fluent API. Here the `PaymentMatcher` from section 16 is refactored to take an `OrderTotals` (implemented with `JdbcClient` in production) instead of `JdbcClient` directly:

```java
interface OrderTotals {
    Optional<BigDecimal> totalOfNewOrder(UUID orderId);
}

@Test
void mismatchingAmountIsRejected() {
    OrderTotals totals = id -> Optional.of(new BigDecimal("20.00"));
    var matcher = new PaymentMatcher(totals);
    var payment = new PaymentRecord("pay_1", UUID.randomUUID(), new BigDecimal("15.00"), "EUR", Instant.now());

    assertThatThrownBy(() -> matcher.process(payment)).isInstanceOf(AmountMismatchException.class);
}
```

### Testing restart

Test restartability explicitly for important jobs: make the writer fail on a chosen item the first time (a test double or a database constraint), run the job, assert `FAILED`, remove the cause, restart with the same parameters, and assert that the job completes and that items committed in the first run were not processed twice.

> **Version note.** `JobOperatorTestUtils` replaces `JobLauncherTestUtils` in Spring Batch 6 (`startJob` / `startStep` instead of `launchJob` / `launchStep`). `MetaDataInstanceFactory.createStepExecution(JobParameters)` (used above) and `createStepExecution(JobParameters, ExecutionContext)` remain available in Spring Batch 6.

---

## 21. Which scheduler or batch tool

### Scheduling

| Need | Choose | Why |
|---|---|---|
| Short housekeeping, fine to run on every instance (idempotent) | `@Scheduled` | Zero setup |
| Fixed schedule in code, must run on one instance at a time | `@Scheduled` + **ShedLock** | One table, one annotation |
| Many items, spread the work across instances | `@Scheduled` + `SELECT ... FOR UPDATE SKIP LOCKED` | Scales out instead of electing one runner |
| Schedules created at runtime, persisted, with misfire policies | **Quartz** (JDBC store, clustered) | Schedules as data |
| Heavy job that should not share resources with the service | **Kubernetes CronJob** (or a cloud scheduler) running a one-shot app | Isolation, exit codes, platform retries |
| Multi-step workflows with dependencies, SLAs, a UI, backfills | A workflow orchestrator (Airflow, Argo Workflows, Temporal, Control-M ...) | Beyond what an application scheduler should do |
| One-off delayed action per entity ("cancel if unpaid in 30 min") | Quartz, a delayed message, or a `due_at` column polled by `@Scheduled` | The polled column is the simplest robust option |

### Processing

| Need | Choose |
|---|---|
| One SQL statement can do it | `JdbcClient` / `@Modifying` bulk update |
| Loop over pages, no restart requirement, moderate volume | Plain code with `TransactionTemplate` per page |
| Large files or tables, restart from failure point, skip and report bad records, run history | **Spring Batch** |
| Continuous, event-by-event processing | Kafka consumer / Spring Cloud Stream ([Microservices](09-microservices-spring-cloud.md#9-event-driven-communication-with-spring-cloud-stream)) |
| File transfer, protocol bridging, routing between systems | Apache Camel ([Apache Camel](08-apache-camel.md)) |
| Analytics over very large data sets (TB), joins across sources | Spark, Flink or the data warehouse, not an application framework |

### Caching

| Need | Choose |
|---|---|
| Read-mostly data, single instance or staleness of a few minutes is fine | Caffeine via `@Cacheable` |
| Several instances must see the same entries; invalidate once | Redis via `@Cacheable` (`RedisCacheManager`) |
| Very hot keys and Redis latency matters | Caffeine in front of Redis (two-level), with broadcast invalidation |
| Hibernate entities by ID, read-mostly reference data | Hibernate second-level cache ([Spring data and messaging](07-spring-data-and-messaging.md#5-relationships-and-fetching)) |
| Responses to clients and CDNs | HTTP caching headers (section 8) |

---

## 22. Legacy you will still see

| Legacy | What it was | Modern replacement |
|---|---|---|
| `GenericJackson2JsonRedisSerializer`, `Jackson2JsonRedisSerializer` | Jackson 2 Redis serializers (Spring Data Redis 3.x) | `GenericJacksonJsonRedisSerializer`, `JacksonJsonRedisSerializer` (Jackson 3) |
| `RedisCacheConfiguration.prefixKeysWith(...)` | Key prefix | `prefixCacheNameWith(...)` |
| JDK-serialized cache values (`JdkSerializationRedisSerializer`, the Redis default) | Opaque binary, breaks on class changes | JSON serializers |
| Guava `CacheBuilder` | Local caching | Caffeine (same author lineage, faster, more features) |
| Ehcache 2 (`net.sf.ehcache`) | Local/clustered cache with XML config | Caffeine, or Ehcache 3 via JCache |
| `ConcurrentMapCacheManager` in production | Unbounded map | Caffeine with `maximumSize` |
| `@Scheduled` with a hand-rolled "lock" row and `UPDATE ... WHERE locked = false` | DIY cluster locking | ShedLock |
| `<task:scheduled-tasks>`, `<task:annotation-driven>` | XML scheduling config | `@EnableScheduling`, `@Scheduled` |
| `TimerTask` / `java.util.Timer` | JDK single-thread timer | `ScheduledExecutorService` or Spring `TaskScheduler` |
| `JobDetailFactoryBean`, `CronTriggerFactoryBean` in XML | Quartz via Spring XML | `JobBuilder`/`TriggerBuilder` beans with Boot's Quartz starter |
| `JobBuilderFactory`, `StepBuilderFactory` | Spring Batch 4 builders | `new JobBuilder(name, jobRepository)`, `new StepBuilder(name, jobRepository)` (Batch 5+) |
| `JobLauncher.run(job, params)`, `JobLauncherTestUtils` | Launching in Batch 4/5 | `JobOperator.start(job, params)`, `JobOperatorTestUtils` (Batch 6) |
| `JobExplorer` bean | Read-only metadata access | `JobRepository` (extends `JobExplorer` in Batch 6) |
| `chunk(size, transactionManager)` | Batch 5 chunk step | `chunk(size).transactionManager(tm)` (Batch 6) |
| `org.springframework.batch.item.*` imports | Batch 5 infrastructure package | `org.springframework.batch.infrastructure.item.*` |
| `CommandLineJobRunner` | Launch from a shell | `CommandLineJobOperator` or Boot's runner |
| `@EnableBatchProcessing` in every Boot app | Required before Boot 3 | Omit it with Boot (it disables auto-configuration) |
| `MapJobRepositoryFactoryBean` | In-memory repository (Batch 4) | Resourceless repository (Batch 6 default) or an embedded database |
| Spring Retry (`@EnableRetry`, `RetryTemplate` from `org.springframework.retry`) inside batch steps | Retry library used by Batch up to 5 | Framework 7 core retry (`org.springframework.core.retry`), used by Batch 6 |

---

## 23. Best practices

1. **Measure before caching**, and after: watch the hit ratio and the load on the system the cache protects.
2. **Cache immutable DTOs (records)**, never JPA entities; one cache name per value type.
3. **Every cache has a size bound and a TTL.** TTLs bound the damage of every invalidation race.
4. **Evict on write, after commit** (transaction-aware cache manager or `@TransactionalEventListener(AFTER_COMMIT)`).
5. **Use typed JSON serializers for Redis** and a per-service, versioned key prefix.
6. **Treat the cache as optional**: short Redis timeouts and a `CacheErrorHandler` that falls back to the source.
7. **Put the tenant or user in the key** for any security-dependent result.
8. **Inject a `Clock`** into scheduled and batch code; never call `Instant.now()` directly.
9. **Set `zone` on cron schedules**, and remember Spring cron has six fields, Kubernetes five.
10. **Size the scheduler** (or enable virtual threads) so one slow job does not starve the others.
11. **Every scheduled job in a multi-instance service is either idempotent or locked** (ShedLock); prefer both.
12. **Make scheduled and batch failures visible**: metrics, alerts on failures and on missing successes.
13. **Use Quartz only when schedules are data**; otherwise `@Scheduled` + ShedLock is simpler.
14. **Run heavy batch jobs outside the web service** (separate app, CronJob), with `spring.batch.job.enabled=false` in the service.
15. **Use `spring-boot-starter-batch-jdbc`** (Boot 4) whenever you need restart; own the `BATCH_*` schema in Flyway.
16. **Set the transaction manager on chunk steps** explicitly, and make writers idempotent.
17. **Identify job instances by business parameters** (`runDate`) so the same data cannot be processed twice.
18. **Skip only bad data, never infrastructure errors**, and record every skipped item somewhere a human will see it.
19. **Purge old batch metadata** and old ShedLock/Quartz history on a schedule.

---

## 24. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Calling a `@Cacheable` method from the same class | Cache never hit, no errors | Call through another bean; split the class |
| Caching JPA entities | `LazyInitializationException` on cache hits, shared mutable state, serialization errors in Redis | Cache records/DTOs |
| Two methods with the same cache name and argument types | `ClassCastException` on hits | One cache name per value type |
| Mutable or array arguments as keys | Low hit ratio, entries never found | Records or explicit `key` expressions |
| No size bound on a local cache | Heap grows until `OutOfMemoryError` | `maximumSize`/`maximumWeight` |
| No TTL on Redis caches | Stale data forever; Redis full, writes rejected | `entryTtl` per cache; `allkeys-lru` on a dedicated cache instance |
| `@CacheEvict` inside the transaction | Old value re-cached by a concurrent reader right before commit | Transaction-aware cache manager or after-commit eviction |
| `@CachePut` from concurrent writers | Cache holds a value older than the database | Evict instead of put; TTL as a safety net |
| Jackson 3 generic serializer without typing | Cached values come back as `LinkedHashMap`, `ClassCastException` | `JacksonJsonRedisSerializer<T>` per cache, or enable typing with a validator |
| Unrestricted polymorphic typing in Redis JSON | Deserialization gadget vulnerabilities | Typed serializers; restrict allowed subtypes |
| Upgrading to Spring Data Redis 4 with Jackson 2-written entries | Deserialization errors after deploy | Versioned key prefix or flush; or read with the Jackson 2 serializer until entries expire |
| Redis down, no timeout or error handler | Every cached endpoint fails or hangs | Command timeout + `CacheErrorHandler` |
| User-specific data cached without the user in the key | One user sees another user's data | Include user/tenant in the key, or do not cache |
| Default single-thread scheduler | Jobs run late; one slow job blocks all others | `spring.task.scheduling.pool.size` or virtual threads |
| `fixedRate`/cron job longer than its period on the virtual-thread scheduler | Overlapping runs, duplicate work | `fixedDelay`, a lock, or ShedLock |
| Cron without `zone` | Job runs at the wrong local time in UTC containers | `zone = "Europe/Rome"` |
| Five-field cron in Spring, or six-field in Kubernetes | Startup error, or unexpected schedule | Spring: 6 fields (seconds first); Kubernetes/Unix: 5 |
| Exceptions in `@Scheduled` methods | Logged once, nobody notices for weeks | Error handler with metrics; alert on failures |
| Scheduled job runs on every instance | Duplicate emails, reports, payments | ShedLock or an idempotent design |
| `lockAtMostFor` shorter than the job | Second node starts the same job mid-run | Generous `lockAtMostFor` or `KeepAliveLockProvider` |
| ShedLock without `usingDbTime()` and skewed clocks | Locks expire early or late | `usingDbTime()`, NTP |
| Quartz JDBC store with Java objects in `JobDataMap` | `ClassNotFoundException`/`InvalidClassException` after refactoring | `useProperties=true`, store only strings/IDs |
| Spring cron syntax in a Quartz trigger | "Support for specifying both a day-of-week AND a day-of-month parameter is not implemented" | Use `?` in one of the day fields |
| Quartz clustered nodes with unsynchronized clocks | Missed or duplicate fires | NTP on all nodes |
| Boot 4 with plain `spring-boot-starter-batch` | No rows in `BATCH_*`, restart does nothing | `spring-boot-starter-batch-jdbc` |
| `@EnableBatchProcessing` added to a Boot app | Jobs no longer start on startup, schema not created, properties ignored | Remove it, or configure everything manually |
| Chunk step without a transaction manager (Batch 6) | Failed chunks partially committed | `.transactionManager(tm)` |
| Batch jobs auto-run when the web service starts | A deploy or pod restart triggers a nightly job at noon | `spring.batch.job.enabled=false` in the service |
| Re-running a completed job with the same parameters | `JobInstanceAlreadyCompleteException` | Intended; use new identifying parameters or an incrementer |
| Incrementer plus business parameters (Batch 6) | Passed parameters ignored, warning in the log | Use one or the other |
| Execution stuck in `STARTED` after a crash | "A job execution for this job is already running" on restart | `jobOperator.recover(execution)` (Batch 6) |
| Step-scoped reader declared as `ItemReader` | Restart starts from the beginning | Return the concrete type (`FlatFileItemReader`) so it is registered as a stream |
| Paging reader over rows the step updates | Some rows never processed | Cursor reader, keyset paging, or staging IDs |
| Non-idempotent writer | Duplicate rows after restart | Conditional updates, upserts, unique constraints |
| Skipping infrastructure exceptions | Job "completes" having processed nothing | Skip only data errors; fail on systemic ones |
| Multi-threaded step with a non-thread-safe reader/writer, expecting restart | Corrupted state, wrong restart position | Partitioning, or `saveState(false)` and accept no restart |

---

## 25. Cheat sheet

```java
// ---- Caching
@EnableCaching @Configuration class CacheConfig { }
@Cacheable(cacheNames = "orders", key = "#id", sync = true) OrderResponse findById(UUID id)
@Cacheable(cacheNames = "products", unless = "#result == null") Optional<Product> findBySku(String sku)
@CachePut(cacheNames = "orders", key = "#result.id()") OrderResponse markPaid(UUID id)
@CacheEvict(cacheNames = "orders", key = "#id") void cancel(UUID id)
@CacheEvict(cacheNames = "products", allEntries = true) void reloadCatalog()
@TransactionalEventListener(phase = AFTER_COMMIT) void on(OrderStatusChanged e) { caches.getCache("orders").evict(e.orderId()); }

// Caffeine per cache
@Bean CacheManagerCustomizer<CaffeineCacheManager> c() {
    return m -> m.registerCustomCache("orders",
            Caffeine.newBuilder().maximumSize(50_000).expireAfterWrite(Duration.ofMinutes(2)).recordStats().build());
}
// Redis per cache, typed Jackson 3 JSON
@Bean RedisCacheManagerBuilderCustomizer r() {
    return b -> b.transactionAware().withCacheConfiguration("orders", RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(5)).disableCachingNullValues().prefixCacheNameWith("orders-svc:")
            .serializeValuesWith(SerializationPair.fromSerializer(new JacksonJsonRedisSerializer<>(OrderResponse.class))));
}

// ---- Scheduling
@EnableScheduling @EnableSchedulerLock(defaultLockAtMostFor = "10m") @Configuration class SchedulingConfig {
    @Bean LockProvider lockProvider(DataSource ds) {
        return new JdbcTemplateLockProvider(JdbcTemplateLockProvider.Configuration.builder()
                .withJdbcTemplate(new JdbcTemplate(ds)).usingDbTime().build());
    }
}
@Scheduled(fixedDelayString = "1m", initialDelayString = "30s") void cleanup()
@Scheduled(cron = "0 30 2 * * *", zone = "Europe/Rome")            // sec min hour dom month dow
@SchedulerLock(name = "orders.nightly-report", lockAtMostFor = "15m", lockAtLeastFor = "1m") void report()

// ---- Quartz
JobBuilder.newJob(OrderReminderJob.class).withIdentity("reminder-" + id, "reminders").usingJobData("orderId", id.toString()).build();
TriggerBuilder.newTrigger().startAt(Date.from(at)).withSchedule(SimpleScheduleBuilder.simpleSchedule()
        .withMisfireHandlingInstructionFireNow()).build();
scheduler.scheduleJob(job, trigger);   scheduler.deleteJob(JobKey.jobKey("reminder-" + id, "reminders"));

// ---- Spring Batch 6
@Bean Step importPayments(JobRepository repo, PlatformTransactionManager tx, ...) {
    return new StepBuilder("importPayments", repo).<PaymentRecord, PaidOrder>chunk(500).transactionManager(tx)
            .reader(reader).processor(processor).writer(writer)
            .faultTolerant().retry(TransientDataAccessException.class).retryLimit(2)
            .skip(FlatFileParseException.class).skipLimit(50).build();
}
@Bean Job paymentReconciliationJob(JobRepository repo, Step importPayments, Step archive) {
    return new JobBuilder("paymentReconciliationJob", repo).start(importPayments).next(archive).build();
}
@Bean @StepScope FlatFileItemReader<PaymentRecord> reader(@Value("#{jobParameters['inputFile']}") Resource in) { ... }
JobExecution ex = jobOperator.start(job, new JobParametersBuilder().addLocalDate("runDate", date).toJobParameters());
jobOperator.restart(failedExecution);  jobOperator.stop(running);  jobOperator.recover(stuck);

// ---- Tests
@SpringBatchTest @SpringBootTest(properties = "spring.batch.job.enabled=false")
jobOperatorTestUtils.startJob(params);  jobOperatorTestUtils.startStep("importPayments", params, new ExecutionContext());
```

```yaml
spring:
  cache:
    type: redis                                  # or caffeine
    cache-names: orders,products
    caffeine.spec: maximumSize=10000,expireAfterWrite=10m,recordStats
    redis: { time-to-live: 10m, key-prefix: "orders-svc:", cache-null-values: false }
  data.redis: { host: redis, port: 6379, timeout: 500ms }
  threads.virtual.enabled: true
  task.scheduling:
    pool.size: 4                                 # platform-thread scheduler only
    shutdown: { await-termination: true, await-termination-period: 30s }
  quartz:
    job-store-type: jdbc
    properties:
      org.quartz.jobStore.isClustered: true
      org.quartz.scheduler.instanceId: AUTO
      org.quartz.jobStore.useProperties: true
  batch:
    jdbc: { initialize-schema: never, database-type: postgresql }
    job: { enabled: false, name: paymentReconciliationJob }
```

| Task | Tool |
|---|---|
| Cache a read method | `@Cacheable` + Caffeine (local) or Redis (shared) |
| Update cache on write | `@CacheEvict` (after commit); `@CachePut` only when safe |
| Different TTL per cache | `registerCustomCache` (Caffeine), `RedisCacheManagerBuilderCustomizer` (Redis) |
| Prevent stampede on a hot key | `sync = true`, `refreshAfterWrite`, TTL jitter |
| Serialize Redis cache values | `JacksonJsonRedisSerializer<T>` (Jackson 3) |
| Client/CDN caching | `Cache-Control`, `ETag`, `304 Not Modified` |
| Periodic task in the service | `@Scheduled(fixedDelay/cron)` |
| Run once per cluster | ShedLock `@SchedulerLock` |
| Runtime-defined, persistent schedules | Quartz with JDBC job store |
| Heavy nightly job | Kubernetes CronJob + one-shot Boot app |
| Large file/table processing with restart | Spring Batch chunk step |
| Skip and report bad records | `faultTolerant().skip(...).skipLimit(...)` + `SkipListener` |
| Speed up a batch step | Tune chunk size, then partitioning |
| Restart a failed run | Same identifying parameters, or `jobOperator.restart(execution)` |
| Unstick a crashed run | `jobOperator.recover(execution)` |
| Test a batch job | `@SpringBatchTest` + `JobOperatorTestUtils` + Testcontainers |

---

## 26. Official references

- [Spring Framework: Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html)
- [Spring Framework: Task Execution and Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [Spring Framework: HTTP Caching](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-caching.html)
- [Spring Boot: Caching](https://docs.spring.io/spring-boot/reference/io/caching.html)
- [Spring Boot: Task Execution and Scheduling](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html)
- [Spring Boot: Quartz Scheduler](https://docs.spring.io/spring-boot/reference/io/quartz.html)
- [Spring Boot: Spring Batch](https://docs.spring.io/spring-boot/reference/io/spring-batch.html)
- [Spring Data Redis reference](https://docs.spring.io/spring-data/redis/reference/)
- [Spring Data Redis: migration guides (Jackson 3 serializers)](https://docs.spring.io/spring-data/redis/reference/upgrading.html)
- [Spring Batch reference](https://docs.spring.io/spring-batch/reference/)
- [Spring Batch: What's new in 6.0](https://docs.spring.io/spring-batch/reference/6.0/whatsnew.html)
- [Spring Batch 6.0 migration guide](https://github.com/spring-projects/spring-batch/wiki/Spring-Batch-6.0-Migration-Guide)
- [Caffeine wiki](https://github.com/ben-manes/caffeine/wiki)
- [ShedLock README](https://github.com/lukas-krecan/ShedLock)
- [Quartz Scheduler documentation](https://www.quartz-scheduler.org/documentation/)
- [Redis documentation: eviction policies](https://redis.io/docs/latest/develop/reference/eviction/)
- [Kubernetes: CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
- [MDN: HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching)
