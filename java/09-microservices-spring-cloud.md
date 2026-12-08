# Microservices with Spring Boot and Spring Cloud

A microservice architecture splits one application into several independently deployable services that talk over the network. Spring Boot gives you the individual service; **Spring Cloud** is the family of projects that deals with what happens *between* services: finding each other, routing, shared configuration, failure handling, messaging and tracing a request across process boundaries.
This guide covers the architectural trade-offs first, then service discovery, declarative HTTP clients, Spring Cloud Gateway, Spring Cloud Config, resilience with Resilience4j, observability with Micrometer and OpenTelemetry, Spring Cloud Stream, distributed data patterns (saga, outbox, idempotency) and running the result on Kubernetes.

It builds on the orders service used throughout the series. It assumes Spring Boot basics from [Spring core and Boot](05-spring-core-and-boot.md), REST and `RestClient` from [Spring web and security](06-spring-web-and-security.md), and transactions, Kafka and the outbox table from [Spring data and messaging](07-spring-data-and-messaging.md). Versions are a **snapshot as of December 2026**: Java 25 LTS, Spring Boot 4.x, Spring Framework 7.x, Spring Cloud 2025.1 "Oakwood" (the train for Boot 4.0 and 4.1; 2026.0 "Paddington", released November 2026, is the train for Boot 4.2), Resilience4j 2.4+, Micrometer 1.16+/Micrometer Tracing 1.6+. Check the release notes before copying coordinates.

## Table of Contents

1. [Microservices: trade-offs and when not to](#1-microservices-trade-offs-and-when-not-to)
2. [The running example and the Spring Cloud release train](#2-the-running-example-and-the-spring-cloud-release-train)
3. [Service discovery and client-side load balancing](#3-service-discovery-and-client-side-load-balancing)
4. [Declarative HTTP clients](#4-declarative-http-clients)
5. [Spring Cloud Gateway](#5-spring-cloud-gateway)
6. [Centralized configuration with Spring Cloud Config](#6-centralized-configuration-with-spring-cloud-config)
7. [Resilience with Resilience4j](#7-resilience-with-resilience4j)
8. [Observability: metrics, tracing and correlated logs](#8-observability-metrics-tracing-and-correlated-logs)
9. [Event-driven communication with Spring Cloud Stream](#9-event-driven-communication-with-spring-cloud-stream)
10. [Distributed data patterns: saga, outbox, idempotency](#10-distributed-data-patterns-saga-outbox-idempotency)
11. [Running on Kubernetes](#11-running-on-kubernetes)
12. [Testing microservices](#12-testing-microservices)
13. [Legacy you will still see](#13-legacy-you-will-still-see)
14. [Best practices](#14-best-practices)
15. [Common pitfalls](#15-common-pitfalls)
16. [Cheat sheet](#16-cheat-sheet)
17. [Official references](#17-official-references)

---

## 1. Microservices: trade-offs and when not to

A microservice is a service that owns one business capability end to end: its API, its logic and **its own data**. "Independently deployable" is the defining property; small size is a consequence, not the goal.

### What you gain and what you pay

| You gain | You pay |
|---|---|
| Independent deployment: one team ships without coordinating a release train | Every call that used to be a method call is now a network call that can be slow, fail or be retried |
| Independent scaling: scale `orders` to 10 replicas and `customers` to 2 | Distributed data: no cross-service transactions, eventual consistency, sagas |
| Fault isolation: a crash in `recommendations` does not kill checkout (if you designed for it) | Cascading failures if you did not: timeouts, circuit breakers and bulkheads become mandatory |
| Technology freedom per service (language, database) | Operational load: N pipelines, N dashboards, N on-call runbooks, versioned APIs |
| Clear ownership boundaries that map to teams (Conway's law) | Debugging needs distributed tracing and correlated logs; local reasoning stops working |
| Smaller codebases that are easier to understand individually | Integration testing is harder; contract tests and test environments cost real effort |

### Monolith, modular monolith, microservices

| Option | Choose when | Watch out for |
|---|---|---|
| **Monolith** | One team, early product, domain boundaries still moving | Turning into a "big ball of mud" without internal boundaries |
| **Modular monolith** (one deployable, strict modules, e.g. Spring Modulith) | Several teams, boundaries understood, no need to scale parts separately | Needs discipline: enforce module boundaries with tests (ArchUnit, Spring Modulith `verify()`) |
| **Microservices** | Many teams that must deploy independently; parts with very different scaling, availability or compliance needs | Network, consistency and operational costs listed above |

The usual advice holds: start with a well-modularized monolith and extract services when a boundary is proven and there is a concrete reason (team autonomy, scaling, isolation). A **distributed monolith** (services that must be deployed together, share a database, or call each other synchronously in long chains) has all the costs of microservices and none of the benefits.

### Finding service boundaries

- Split by **business capability / bounded context** (orders, payments, inventory, shipping), never by technical layer (a "database service", a "validation service").
- A service owns its data. Other services see it only through the owner's API or events. **No shared database schema.**
- Prefer boundaries where most interactions are asynchronous facts ("order placed") rather than chatty synchronous queries.
- If two services always change together, they are one service.

### Synchronous vs asynchronous communication

| Style | Examples | Use for | Cost |
|---|---|---|---|
| Synchronous request/response | REST over HTTP, gRPC | Queries that need an answer now (price lookup, authorization) | Temporal coupling: caller fails when callee is down; latency adds up along the chain |
| Asynchronous messaging | Kafka, RabbitMQ via Spring Cloud Stream | Facts and commands that can be processed later (OrderPlaced, ReserveStock) | Eventual consistency, duplicate delivery, ordering, harder debugging |

Rule of thumb: use synchronous calls for **reads that the user is waiting for**, and events for **propagating state changes**. Keep synchronous call chains short (one or two hops).

### The cross-cutting problems this guide solves

| Problem | Spring answer | Section |
|---|---|---|
| Where is service X? | Spring Cloud LoadBalancer + Eureka, or Kubernetes DNS | 3 |
| Calling X without boilerplate | HTTP interfaces (`@HttpExchange`), OpenFeign (legacy-ish) | 4 |
| One entry point, routing, auth at the edge | Spring Cloud Gateway | 5 |
| Configuration for N services and environments | Spring Cloud Config, Kubernetes ConfigMaps/Secrets | 6, 11 |
| X is slow or down | Resilience4j: timeouts, retry, circuit breaker, bulkhead, rate limiter | 7 |
| What happened to request 4711? | Micrometer metrics, Micrometer Tracing + OpenTelemetry, correlated logs | 8 |
| Events between services | Spring Cloud Stream (Kafka, RabbitMQ binders) | 9 |
| Consistency without distributed transactions | Saga, transactional outbox, idempotent consumers | 10 |
| Deploy, probe, scale, shut down cleanly | Actuator probes, graceful shutdown, Kubernetes | 11 |

---

## 2. The running example and the Spring Cloud release train

### The services

```
                        +-------------------+
   client  ---------->  |  gateway (:8080)  |  Spring Cloud Gateway: routing, auth, rate limiting
                        +---------+---------+
                                  |
              +-------------------+-------------------+
              |                                       |
     +--------v---------+                    +--------v---------+
     | orders-service   |  -- HTTP (sync) -> | customers-service|
     | (:8081)          |                    | (:8083)          |
     +--------+---------+                    +------------------+
              |  OrderPlaced (Kafka, via outbox)
              v
     +------------------+   PaymentCompleted /  +------------------+
     | payments-service |   PaymentFailed  ---> | orders-service   |
     | (:8082)          |                       | (updates status) |
     +------------------+                       +------------------+
              |
              v
     +------------------+
     | inventory-service|  StockReserved / StockRejected
     +------------------+

   Supporting: config-server (:8888), eureka-server (:8761, only outside Kubernetes),
               Kafka, an OpenTelemetry Collector, Prometheus, Grafana, a tracing backend
```

- **orders-service** (package `com.example.orders`): owns `Order`, `OrderItem`, `OrderStatus` (NEW, PAID, SHIPPED, CANCELLED). Exposes `OrderController`, publishes `OrderPlaced` via the outbox.
- **customers-service**: owns customer data; orders-service calls it synchronously to validate the customer.
- **payments-service**: consumes `OrderPlaced`, charges, publishes `PaymentCompleted` or `PaymentFailed`.
- **inventory-service**: reserves stock.
- **gateway**: the only service reachable from outside the cluster.

Shared domain types used in examples (each service keeps its *own* copy of event records; do not share a "common model" jar across services, it couples their release cycles):

```java
package com.example.orders.events;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.UUID;

// Event published by orders-service. Versioned by adding fields, never by changing meaning.
public record OrderPlaced(
        UUID eventId,          // unique per event, used for idempotency by consumers
        UUID orderId,
        UUID customerId,
        BigDecimal total,
        Instant occurredAt) {
}
```

### The release train

Spring Cloud is a set of projects (Gateway, Config, Netflix, OpenFeign, Stream, Function, Kubernetes, Circuit Breaker, LoadBalancer, Contract, Commons...) released together as a **release train** with a calendar version (`2025.0.x`, `2025.1.x`). Each train is compatible with a specific Spring Boot generation.

| Spring Cloud train | Codename | Spring Boot |
|---|---|---|
| 2023.0.x | Leyton | 3.2, 3.3 |
| 2024.0.x | Moorgate | 3.4 |
| 2025.0.x | Northfields | 3.5 |
| 2025.1.x | Oakwood | 4.0, 4.1 (4.1 from 2025.1.2) |
| 2026.0.x | Paddington | 4.2 |

Always import the BOM and never hard-code individual Spring Cloud artifact versions:

```xml
<properties>
    <java.version>25</java.version>
    <spring-cloud.version>2025.1.5</spring-cloud.version>
</properties>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

Gradle Kotlin DSL equivalent (see [Build tools](03-build-tools-maven-gradle.md) for BOMs and version catalogs):

```kotlin
dependencies {
    implementation(platform("org.springframework.cloud:spring-cloud-dependencies:2025.1.5"))
    implementation("org.springframework.cloud:spring-cloud-starter-gateway-server-webflux")
}
```

If you put the train in a version catalog, keep one entry (`spring-cloud = "2025.1.5"`) and let the BOM pick every module version. On Boot 4.2, use the 2026.0.x train instead.

> Spring Boot 4 split its auto-configuration into many smaller modules and renamed several starters (for example `spring-boot-starter-web` became `spring-boot-starter-webmvc`, with the old name kept as a deprecated alias for a while). This guide uses the Boot 4 names; the Boot 4 migration guide lists every renamed starter. Starter details are in [Spring core and Boot](05-spring-core-and-boot.md).

### What you probably do not need

Spring Cloud has grown many projects over the years. On Kubernetes, the platform already provides discovery (Services + DNS), configuration (ConfigMaps, Secrets), load balancing (kube-proxy / service mesh) and health checks. Use Spring Cloud for what the platform does not give you (resilience in code, the gateway, Stream, tracing) and do not stack two solutions for the same problem.

| Concern | Plain VMs / Docker Compose | Kubernetes |
|---|---|---|
| Discovery | Eureka + Spring Cloud LoadBalancer | Kubernetes Service DNS (`http://customers-service`) |
| Configuration | Spring Cloud Config Server | ConfigMaps/Secrets via `spring.config.import` (or Config Server if you want Git-backed config) |
| Edge routing | Spring Cloud Gateway | Ingress / Gateway API controller, or Spring Cloud Gateway behind it |
| Load balancing | Spring Cloud LoadBalancer | Kubernetes Service (L4) or service mesh (L7) |
| mTLS between services | Manual | Service mesh (Istio, Linkerd) |

---

## 3. Service discovery and client-side load balancing

**Why:** in a dynamic environment instances come and go (autoscaling, rolling deploys, crashes). Hard-coding `http://10.0.3.17:8083` breaks immediately. Discovery answers "which instances of `customers-service` are alive right now?"; load balancing picks one.

### Two models

| Model | How it works | Examples |
|---|---|---|
| **Client-side discovery** | Services register with a registry; clients fetch the instance list and choose one | Eureka + Spring Cloud LoadBalancer, Consul |
| **Server-side / platform discovery** | Client calls a stable name; the platform routes to a healthy instance | Kubernetes Services, AWS ALB, service mesh |

On Kubernetes use the platform model (section 11). The Eureka setup below is for VMs, bare Docker or mixed environments.

### Eureka server

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

```java
package com.example.discovery;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

@SpringBootApplication
@EnableEurekaServer
public class DiscoveryServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(DiscoveryServerApplication.class, args);
    }
}
```

```yaml
# discovery-server application.yaml (standalone, single node)
server:
  port: 8761
eureka:
  client:
    register-with-eureka: false   # the server does not register with itself
    fetch-registry: false
  server:
    enable-self-preservation: true  # default; keeps stale entries during network partitions
```

For production, run at least two Eureka nodes that peer with each other (each lists the others in `eureka.client.service-url.defaultZone`).

### Eureka clients

Adding the client starter is enough; registration is automatic when the starter is on the classpath (no `@EnableDiscoveryClient` needed).

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

```yaml
# orders-service application.yaml
spring:
  application:
    name: orders-service        # this is the service ID others use
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
  instance:
    prefer-ip-address: true     # register IP instead of hostname (useful in containers)
```

Registration flow and timings (defaults, worth knowing when debugging "why is the dead instance still getting traffic"):

| Step | Default | Property |
|---|---|---|
| Client heartbeat (renewal) | 30 s | `eureka.instance.lease-renewal-interval-in-seconds` |
| Server evicts instance after no heartbeat | 90 s | `eureka.instance.lease-expiration-duration-in-seconds` |
| Client refreshes its registry cache | 30 s | `eureka.client.registry-fetch-interval-seconds` |
| LoadBalancer instance cache | 35 s | `spring.cloud.loadbalancer.cache.ttl` |

So a crashed instance can receive traffic for a minute or more. That is why retries (to another instance) and circuit breakers matter even with discovery.

### Spring Cloud LoadBalancer

Spring Cloud LoadBalancer is the client-side balancer (it replaced Netflix Ribbon). It is pulled in by the Eureka client starter and plugs into `RestClient`, `WebClient` and HTTP interfaces through the `@LoadBalanced` qualifier. With it, the **host part of the URL is a service ID**, not a DNS name.

```java
package com.example.orders.config;

import org.springframework.cloud.client.loadbalancer.LoadBalanced;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestClient;

@Configuration
class LoadBalancedClientConfig {

    // A builder qualified with @LoadBalanced gets an interceptor that resolves
    // "http://customers-service" to a live instance on every request.
    // RestClientBuilderConfigurer applies Boot's customizers (message converters,
    // observation/tracing instrumentation), which a bare RestClient.builder() would miss.
    @Bean
    @LoadBalanced
    RestClient.Builder loadBalancedRestClientBuilder(
            org.springframework.boot.restclient.autoconfigure.RestClientBuilderConfigurer configurer) {
        return configurer.configure(RestClient.builder());
    }
}
```

```java
package com.example.orders.customers;

import java.util.UUID;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;

@Component
class CustomerLookup {

    private final RestClient restClient;

    CustomerLookup(@org.springframework.cloud.client.loadbalancer.LoadBalanced RestClient.Builder builder) {
        this.restClient = builder.baseUrl("http://customers-service").build();
    }

    CustomerDto find(UUID customerId) {
        return restClient.get()
                .uri("/api/customers/{id}", customerId)
                .retrieve()
                .body(CustomerDto.class);
    }
}

record CustomerDto(UUID id, String name, boolean active) {}
```

Notes:

- Do not inject the `@LoadBalanced` builder into code that calls *external* URLs (`https://api.stripe.com`): the interceptor would try to resolve `api.stripe.com` as a service ID. Keep a second, plain `RestClient.Builder` for that (Boot auto-configures one).
- The default algorithm is round robin. Switch to random, or zone/health-aware choices, with `@LoadBalancerClient(name = "customers-service", configuration = ...)` and a `ServiceInstanceListSupplier` builder (`.withDiscoveryClient().withHealthChecks()...`).
- Without Eureka you can still use LoadBalancer with a static list: `spring.cloud.discovery.client.simple.instances.customers-service[0].uri=http://localhost:8083`. Handy in tests and local runs.

### `DiscoveryClient` directly

Rarely needed, but useful for diagnostics:

```java
@RestController
class DiscoveryDebugController {

    private final DiscoveryClient discoveryClient;

    DiscoveryDebugController(DiscoveryClient discoveryClient) {
        this.discoveryClient = discoveryClient;
    }

    @GetMapping("/debug/instances/{serviceId}")
    List<String> instances(@PathVariable String serviceId) {
        return discoveryClient.getInstances(serviceId).stream()
                .map(i -> i.getUri().toString())
                .toList();
    }
}
```

### Which discovery to use

| Situation | Use |
|---|---|
| Kubernetes | Kubernetes Services + DNS; no Eureka, no client-side LB (optionally Spring Cloud Kubernetes discovery if you need instance metadata) |
| VMs / Docker Compose / mixed fleet | Eureka (or Consul via `spring-cloud-starter-consul-discovery`) + LoadBalancer |
| Already running Consul / HashiCorp stack | Spring Cloud Consul (discovery + config) |
| Local development, few services | Static URLs in `application-local.yaml`, or `simple` discovery instances |

---

## 4. Declarative HTTP clients

**Why:** hand-written `RestClient` calls repeat the same URL building, error mapping and deserialization in every caller. A declarative client is an annotated Java interface; a proxy implements it. The interface also documents the dependency in one place.

### Options

| Option | Status | Underlying client | Notes |
|---|---|---|---|
| **HTTP interfaces** (`@HttpExchange`, Spring Framework) | Recommended | `RestClient` (blocking) or `WebClient` (reactive) | Part of core Spring since 6.0; Framework 7 adds HTTP service groups and Boot auto-configuration |
| **Spring Cloud OpenFeign** (`@FeignClient`) | Feature-complete / maintenance mode | Feign | Still widely used; the Spring Cloud team recommends HTTP interfaces for new code |
| Hand-written `RestClient` calls | Fine for one or two calls | `RestClient` | See [Spring web and security](06-spring-web-and-security.md) |

### Defining an HTTP interface

```java
package com.example.orders.customers;

import java.util.UUID;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.service.annotation.GetExchange;
import org.springframework.web.service.annotation.HttpExchange;

// The interface describes the remote API. Base URL comes from configuration.
@HttpExchange("/api/customers")
public interface CustomersClient {

    @GetExchange("/{id}")
    CustomerDto getCustomer(@PathVariable UUID id);

    // Return ResponseEntity when you need status or headers
    @GetExchange("/{id}/credit-limit")
    org.springframework.http.ResponseEntity<CreditLimitDto> creditLimit(@PathVariable UUID id);
}

record CreditLimitDto(UUID customerId, java.math.BigDecimal limit) {}
```

Supported method annotations: `@GetExchange`, `@PostExchange`, `@PutExchange`, `@PatchExchange`, `@DeleteExchange`, and the generic `@HttpExchange(method = "...")`. Parameters use the familiar `@PathVariable`, `@RequestParam`, `@RequestHeader`, `@RequestBody`, `@CookieValue`, plus `URI` (overrides the base URL for one call).

### Creating the proxy explicitly (works on every Spring 6+/7 version)

```java
package com.example.orders.config;

import java.net.http.HttpClient;
import java.time.Duration;
import com.example.orders.customers.CustomersClient;
import org.springframework.cloud.client.loadbalancer.LoadBalanced;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.client.JdkClientHttpRequestFactory;
import org.springframework.web.client.RestClient;
import org.springframework.web.client.support.RestClientAdapter;
import org.springframework.web.service.invoker.HttpServiceProxyFactory;

@Configuration
class HttpClientsConfig {

    @Bean
    CustomersClient customersClient(@LoadBalanced RestClient.Builder builder) {
        // Always set timeouts: the JDK client has no read timeout by default.
        HttpClient jdk = HttpClient.newBuilder()
                .connectTimeout(Duration.ofSeconds(2))
                .build();
        JdkClientHttpRequestFactory requestFactory = new JdkClientHttpRequestFactory(jdk);
        requestFactory.setReadTimeout(Duration.ofSeconds(3));

        RestClient restClient = builder
                .baseUrl("http://customers-service")   // service ID (LoadBalancer) or K8s DNS name
                .requestFactory(requestFactory)
                .defaultStatusHandler(
                        status -> status.value() == 404,
                        (request, response) -> { throw new CustomerNotFoundException(); })
                .build();

        return HttpServiceProxyFactory
                .builderFor(RestClientAdapter.create(restClient))
                .build()
                .createClient(CustomersClient.class);
    }
}
```

### HTTP service groups (Spring Framework 7 / Boot 4)

Framework 7 added `@ImportHttpServices`, which registers proxies for a set of interfaces as beans and groups them so each group shares one configured client. Boot 4 binds per-group properties (base URL, timeouts) from configuration.

```java
@Configuration
@ImportHttpServices(group = "customers", types = CustomersClient.class)
@ImportHttpServices(group = "payments", basePackages = "com.example.orders.payments.client")
class HttpServicesConfig {

    // Customize the RestClient used by a group, e.g. add an auth header interceptor
    @Bean
    RestClientHttpServiceGroupConfigurer groupConfigurer() {
        return groups -> groups.filterByName("customers")
                .forEachClient((group, builder) -> builder.defaultHeader("X-Caller", "orders-service"));
    }
}
```

```yaml
# Per-group properties: spring.http.serviceclient.<group>.* (Boot 4)
spring:
  http:
    serviceclient:
      customers:
        base-url: http://customers-service
        connect-timeout: 1s
        read-timeout: 3s
      payments:
        base-url: http://payments-service
```

> The group configuration API and the `spring.http.serviceclient.<group>` prefix are new in Framework 7 / Boot 4 (some pre-release articles show an older `spring.http.client.service.group.*` form, which does not apply to the GA releases). Defaults for all HTTP clients go under `spring.http.clients.*` (the Boot 3.4/3.5 `spring.http.client.*` prefix is deprecated). The explicit `HttpServiceProxyFactory` bean shown earlier still works when you need full control.

### Error handling

By default a 4xx/5xx response throws `HttpClientErrorException` / `HttpServerErrorException` (subtypes of `RestClientResponseException`). Map them at the boundary to domain exceptions so callers do not depend on HTTP details:

| Remote result | Typical mapping in orders-service |
|---|---|
| 404 | `CustomerNotFoundException` -> your API returns 422 or 404 as appropriate |
| 400 / 422 | Bug in the caller or contract drift: log, do not retry |
| 409 | Business conflict: surface to the user |
| 429, 503 | Transient: retry with backoff, respect `Retry-After` |
| 500, connection reset, timeout | Possibly transient: retry only idempotent calls, then circuit breaker fallback |

### OpenFeign (for recognition and existing code)

```java
@FeignClient(name = "customers-service", path = "/api/customers")
interface CustomersFeignClient {
    @GetMapping("/{id}")
    CustomerDto getCustomer(@PathVariable("id") UUID id);
}

@SpringBootApplication
@EnableFeignClients
class OrdersApplication { }
```

Feign integrates with LoadBalancer and Spring Cloud Circuit Breaker (`spring.cloud.openfeign.circuitbreaker.enabled=true`). It is maintained but no longer gets new features; migrate when convenient: the annotations map almost one-to-one (`@GetMapping` -> `@GetExchange`, `@FeignClient(name)` -> base URL / group).

### Propagating context to downstream calls

Two headers matter on internal calls:

- **Trace context** (`traceparent`): added automatically when the `RestClient.Builder` comes from Spring Boot (it is instrumented by Micrometer Observation). A builder you create with `RestClient.builder()` yourself is **not** instrumented, and traces break at that hop. Inject the Boot-provided builder, or build your own through `RestClientBuilderConfigurer` as in section 3 (see the pitfall in section 15).

> `RestClientBuilderConfigurer` lives in `org.springframework.boot.autoconfigure.web.client` in Boot 3.x. Boot 4 moved HTTP client auto-configuration into separate modules; the class is now `org.springframework.boot.restclient.autoconfigure.RestClientBuilderConfigurer` (module `spring-boot-restclient`).
- **Authentication**: forward the user's token (token relay) or use client credentials for service-to-service calls. See [Spring web and security](06-spring-web-and-security.md) for OAuth2 client configuration.

---

## 5. Spring Cloud Gateway

**Why:** clients should not know the topology behind them. A gateway gives one entry point that routes requests to services and centralizes edge concerns: TLS termination, authentication (validating JWTs), rate limiting, CORS, request/response header rewriting, and retries.

### Two flavours

Since the 2025.0 train, the artifacts are named after the server stack they run on:

| Flavour | Starter | Runs on | Choose when |
|---|---|---|---|
| **Gateway Server WebFlux** | `spring-cloud-starter-gateway-server-webflux` | Reactor Netty | Highest concurrency, streaming, existing reactive gateway, most built-in filters |
| **Gateway Server Web MVC** | `spring-cloud-starter-gateway-server-webmvc` | Servlet (Tomcat), works well with virtual threads | Team prefers blocking code, wants to reuse servlet filters and Spring MVC knowledge |

Older names (`spring-cloud-starter-gateway`, `spring-cloud-starter-gateway-mvc`) and the old property prefix `spring.cloud.gateway.routes` were deprecated in 2025.0. Use `spring.cloud.gateway.server.webflux.*` or `spring.cloud.gateway.server.webmvc.*`.

> A gateway is a separate application. Do not add the gateway starter to a business service.

### Core concepts

| Concept | Meaning |
|---|---|
| **Route** | ID + destination URI + predicates + filters |
| **Predicate** | Condition that must match the request (path, method, host, header, query, time...) |
| **Filter** | Modifies the request before forwarding or the response after (add header, strip prefix, rewrite path, retry, circuit breaker, rate limit) |
| **URI** | `http://host:port`, `lb://service-id` (LoadBalancer) or a Kubernetes service URL |

### Routes in YAML (WebFlux)

```yaml
spring:
  application:
    name: gateway
  cloud:
    gateway:
      server:
        webflux:
          default-filters:
            - AddResponseHeader=X-Served-By, gateway
          routes:
            - id: orders
              uri: lb://orders-service          # "lb://" uses Spring Cloud LoadBalancer
              predicates:
                - Path=/api/orders/**
              filters:
                - name: CircuitBreaker
                  args:
                    name: orders
                    fallbackUri: forward:/fallback/orders
                - name: Retry
                  args:
                    retries: 2
                    methods: GET               # only retry idempotent methods
                    statuses: BAD_GATEWAY, SERVICE_UNAVAILABLE
                    backoff:
                      firstBackoff: 100ms
                      maxBackoff: 1s
                      factor: 2

            - id: customers
              uri: lb://customers-service
              predicates:
                - Path=/api/customers/**
                - Method=GET

            - id: legacy-orders
              uri: lb://orders-service
              predicates:
                - Path=/v1/orders/**
              filters:
                - RewritePath=/v1/orders/(?<rest>.*), /api/orders/${rest}
```

On Kubernetes, replace `lb://orders-service` with `http://orders-service` (the Kubernetes Service) and drop the discovery client.

### Routes in Java (WebFlux)

```java
package com.example.gateway;

import org.springframework.cloud.gateway.route.RouteLocator;
import org.springframework.cloud.gateway.route.builder.RouteLocatorBuilder;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
class RoutesConfig {

    @Bean
    RouteLocator routes(RouteLocatorBuilder builder) {
        return builder.routes()
                .route("orders", r -> r.path("/api/orders/**")
                        .filters(f -> f
                                .circuitBreaker(c -> c.setName("orders").setFallbackUri("forward:/fallback/orders"))
                                .addRequestHeader("X-Gateway", "true"))
                        .uri("lb://orders-service"))
                .route("customers", r -> r.path("/api/customers/**").and().method("GET")
                        .uri("lb://customers-service"))
                .build();
    }
}
```

A fallback endpoint lives in the gateway itself:

```java
@RestController
class FallbackController {

    @RequestMapping("/fallback/orders")
    org.springframework.http.ProblemDetail ordersUnavailable() {
        var problem = org.springframework.http.ProblemDetail.forStatus(503);
        problem.setTitle("Orders service temporarily unavailable");
        return problem;
    }
}
```

### Routes with Gateway Server Web MVC

Server MVC uses Spring's functional endpoints (`RouterFunction`) plus gateway-specific handler and filter functions. YAML configuration mirrors the WebFlux shape under `spring.cloud.gateway.server.webmvc.routes`.

```java
import static org.springframework.cloud.gateway.server.mvc.filter.BeforeFilterFunctions.uri;
import static org.springframework.cloud.gateway.server.mvc.filter.LoadBalancerFilterFunctions.lb;
import static org.springframework.cloud.gateway.server.mvc.handler.HandlerFunctions.http;
import static org.springframework.web.servlet.function.RequestPredicates.path;

import org.springframework.cloud.gateway.server.mvc.handler.GatewayRouterFunctions;
import org.springframework.web.servlet.function.RouterFunction;
import org.springframework.web.servlet.function.ServerResponse;

@Configuration
class MvcRoutesConfig {

    @Bean
    RouterFunction<ServerResponse> ordersRoute() {
        return GatewayRouterFunctions.route("orders")
                .route(path("/api/orders/**"), http())
                .filter(lb("orders-service"))   // or .before(uri("http://orders-service")) on Kubernetes
                .build();
    }
}
```

> The Server MVC Java DSL changed between minor versions: `http(String)` and `http(URI)` are deprecated since Gateway 4.1.7. Use the no-argument `http()` handler with either the `lb(...)` filter or a `before(uri(...))` filter, as above.

### Custom global filter (WebFlux)

```java
package com.example.gateway;

import java.util.UUID;
import org.springframework.cloud.gateway.filter.GatewayFilterChain;
import org.springframework.cloud.gateway.filter.GlobalFilter;
import org.springframework.core.Ordered;
import org.springframework.stereotype.Component;
import org.springframework.web.server.ServerWebExchange;
import reactor.core.publisher.Mono;

// Adds a request ID if the client did not send one. Tracing gives you trace IDs already;
// a request ID is still useful when clients want to quote something in support tickets.
@Component
class RequestIdFilter implements GlobalFilter, Ordered {

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String requestId = exchange.getRequest().getHeaders().getFirst("X-Request-Id");
        if (requestId != null) {
            return chain.filter(exchange);
        }
        ServerWebExchange mutated = exchange.mutate()
                .request(r -> r.header("X-Request-Id", UUID.randomUUID().toString()))
                .build();
        return chain.filter(mutated);
    }

    @Override
    public int getOrder() {
        return Ordered.HIGHEST_PRECEDENCE;
    }
}
```

Never block (JDBC, `RestClient`, `Thread.sleep`) inside a WebFlux gateway filter: it runs on a small number of event-loop threads.

### Security at the edge

The gateway is a natural OAuth2 resource server (validate JWTs once at the edge) or an OAuth2 client (the "backend for frontend" pattern with `TokenRelay`). Still validate tokens in each service as well (zero trust: the internal network is not a security boundary).

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com/realms/shop
```

```java
@Configuration
@EnableWebFluxSecurity
class GatewaySecurityConfig {

    @Bean
    SecurityWebFilterChain springSecurityFilterChain(ServerHttpSecurity http) {
        return http
                .authorizeExchange(ex -> ex
                        .pathMatchers("/actuator/health/**").permitAll()
                        .pathMatchers("/api/**").authenticated()
                        .anyExchange().denyAll())
                .oauth2ResourceServer(o -> o.jwt(org.springframework.security.config.Customizer.withDefaults()))
                .build();
    }
}
```

Details of JWT validation and the filter chain are in [Spring web and security](06-spring-web-and-security.md).

### Rate limiting

The WebFlux gateway ships a Redis-backed `RequestRateLimiter` filter (token bucket, requires `spring-boot-starter-data-redis-reactive`):

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: orders
              uri: lb://orders-service
              predicates:
                - Path=/api/orders/**
              filters:
                - name: RequestRateLimiter
                  args:
                    redis-rate-limiter.replenishRate: 20    # tokens per second
                    redis-rate-limiter.burstCapacity: 40
                    key-resolver: "#{@userKeyResolver}"     # rate limit per user, not globally
```

```java
@Bean
KeyResolver userKeyResolver() {
    // Principal name if authenticated, otherwise client IP
    return exchange -> exchange.getPrincipal()
            .map(java.security.Principal::getName)
            .switchIfEmpty(Mono.justOrEmpty(exchange.getRequest().getRemoteAddress())
                    .map(a -> a.getAddress().getHostAddress()));
}
```

Gateway rate limiting protects the system from clients. Resilience4j's rate limiter (section 7) protects a *downstream dependency* from your service.

### Gateway or Kubernetes ingress?

| Need | Ingress / Gateway API controller (NGINX, Envoy, cloud LB) | Spring Cloud Gateway |
|---|---|---|
| TLS termination, host/path routing | Yes | Yes |
| Custom logic in Java (enrich headers, call an auth service, aggregate) | Limited (annotations, Lua, WASM) | Yes |
| Per-user rate limiting with app knowledge | Limited | Yes |
| Team already operates a mesh/ingress | Prefer it | Add only if you need Java-level logic |

A common layout is: cloud load balancer -> ingress controller (TLS) -> Spring Cloud Gateway (auth, routing, BFF) -> services.

---

## 6. Centralized configuration with Spring Cloud Config

**Why:** with ten services in four environments, configuration scattered across forty `application.yaml` files drifts. Spring Cloud Config Server serves configuration from a central, versioned source (usually a Git repository) and clients import it at startup.

### Server

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-config-server</artifactId>
</dependency>
```

```java
@SpringBootApplication
@EnableConfigServer
public class ConfigServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(ConfigServerApplication.class, args);
    }
}
```

```yaml
server:
  port: 8888
spring:
  cloud:
    config:
      server:
        git:
          uri: https://git.example.com/platform/config-repo.git
          default-label: main          # branch
          search-paths: '{application}' # one folder per service
          clone-on-start: true         # fail fast if the repo is unreachable
```

Config repo layout and resolution order (later wins):

```
config-repo/
  application.yaml                 # shared by all services, all profiles
  application-prod.yaml            # shared, prod profile
  orders-service/
    orders-service.yaml            # orders-service, all profiles
    orders-service-prod.yaml       # orders-service, prod profile
```

You can inspect what a client will get: `GET http://localhost:8888/orders-service/prod` (JSON) or `GET /orders-service-prod.yaml`.

Other backends: native filesystem/classpath (`spring.profiles.active=native`), Vault, JDBC, AWS S3, AWS Parameter Store/Secrets Manager, and composite combinations.

### Client

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-config</artifactId>
</dependency>
```

```yaml
# orders-service application.yaml (packaged in the jar)
spring:
  application:
    name: orders-service           # selects the config files to fetch
  config:
    import: "optional:configserver:http://config-server:8888"
  cloud:
    config:
      fail-fast: true              # with spring-retry on the classpath, retries startup fetch
```

- `spring.config.import` is the Boot 2.4+ mechanism. The old `bootstrap.yml` is legacy (section 13).
- `optional:` lets the service start without the server (good for local development, risky in production: decide deliberately).
- Values from Config Server **override** local `application.yaml`, but environment variables and command-line arguments still override Config Server.

### Secrets

Do not keep plaintext secrets in the config repo.

| Approach | Notes |
|---|---|
| Vault backend (`spring-cloud-config-server` + Vault, or `spring-cloud-vault-config` in clients) | Best fit if you already run Vault |
| Config Server `{cipher}` encrypted values (symmetric `encrypt.key` or keystore) | Encrypted in Git, decrypted by the server; the key is now the secret to protect |
| Kubernetes Secrets / external secrets operator | Natural on Kubernetes (section 11) |
| Cloud secret managers (AWS, GCP, Azure) via Spring Cloud AWS/GCP/Azure | Natural on that cloud |

### Refreshing configuration at runtime

`@ConfigurationProperties` beans and beans annotated `@RefreshScope` can be rebound without restarting:

```java
package com.example.orders.config;

import java.math.BigDecimal;
import org.springframework.boot.context.properties.ConfigurationProperties;

// Rebound on refresh; no @RefreshScope needed for @ConfigurationProperties
@ConfigurationProperties("orders")
public record OrdersProperties(BigDecimal maxOrderTotal, int maxItemsPerOrder) {}
```

> Records are immutable, so constructor-bound `@ConfigurationProperties` records are **not** rebound in place on refresh; consumers see new values only if the bean is recreated. Use a mutable JavaBean-style properties class, or `@RefreshScope` on the consumer, for values you really need to change live.

Trigger a refresh:

| Mechanism | How |
|---|---|
| Single instance | `POST /actuator/refresh` (expose the `refresh` endpoint) |
| All instances | Spring Cloud Bus (`spring-cloud-starter-bus-kafka` or `-amqp`) + `POST /actuator/busrefresh` on any instance |
| Git webhook | `spring-cloud-config-monitor` on the server receives the webhook and publishes a bus refresh |
| Kubernetes | Restart pods on ConfigMap change (e.g. checksum annotation, Reloader), or Spring Cloud Kubernetes reload |

Be conservative with live refresh. Restarting pods through a rolling deploy is simpler, auditable and exercises the same path as a normal release. Reserve live refresh for things like feature flags and limits, or use a proper feature-flag tool.

### Config Server or not?

| Situation | Recommendation |
|---|---|
| Kubernetes, GitOps already deploys manifests with ConfigMaps | Skip Config Server; ConfigMaps + Secrets (section 11) |
| VMs/Compose with many services and environments | Config Server with a Git backend |
| Need audit history, PR review of config changes | Git backend (Config Server or GitOps) |
| Heavy secret usage | Vault / cloud secret manager, regardless of the above |

---

## 7. Resilience with Resilience4j

**Why:** in a distributed system something is always partially broken. Without protection, one slow dependency ties up all request threads in the caller, which then becomes slow for *its* callers: a **cascading failure**. Resilience patterns limit how long you wait, how often you retry, and when you stop calling a dependency altogether.

### The patterns

| Pattern | Problem it solves | Resilience4j module |
|---|---|---|
| **Timeout** | Waiting forever on a hung dependency | HTTP client timeouts; `TimeLimiter` for async calls |
| **Retry** | Transient failures (connection reset, 503) | `Retry` |
| **Circuit breaker** | Repeatedly calling a dependency that is down, wasting threads and making recovery harder | `CircuitBreaker` |
| **Bulkhead** | One dependency exhausting all threads/connections | `Bulkhead` (semaphore) / `ThreadPoolBulkhead` |
| **Rate limiter** | Calling a dependency faster than its quota allows | `RateLimiter` |
| **Fallback** | Giving the user *something* when the call fails | `fallbackMethod` on the annotations |
| **Cache** | Repeated identical reads | Spring Cache (not Resilience4j) |

Timeouts are the foundation: every other pattern assumes calls eventually end. Set connect and read timeouts on every HTTP client (section 4) before adding anything else.

### Options in Spring

| Option | Use when |
|---|---|
| **Resilience4j Spring Boot integration** (`resilience4j-spring-boot4` on Boot 4, annotations + YAML) | The default for most services: full feature set, per-instance config, metrics |
| **Spring Cloud Circuit Breaker** (`spring-cloud-starter-circuitbreaker-resilience4j`, `CircuitBreakerFactory`) | You want a vendor-neutral programmatic API, or the gateway's `CircuitBreaker` filter |
| **Spring Framework 7 core resilience** (`@Retryable`, `@ConcurrencyLimit`, `RetryTemplate` in `spring-core`) | Simple retry or concurrency limits without an extra library |
| Spring Retry (`spring-retry`) | Legacy; superseded by Framework 7's built-in retry |

> Artifact naming for Boot 4: Resilience4j publishes Boot integration modules per Boot generation (`resilience4j-spring-boot2`, `resilience4j-spring-boot3`, and `resilience4j-spring-boot4`, added in Resilience4j 2.4.0 in March 2026). On Boot 4 use `io.github.resilience4j:resilience4j-spring-boot4`; the annotations and YAML shown below are the same across modules. The annotations need AspectJ support (`spring-boot-starter-aop` in Boot 3, renamed `spring-boot-starter-aspectj` in Boot 4).

### Annotations on a service method

```java
package com.example.orders.customers;

import java.util.UUID;
import io.github.resilience4j.bulkhead.annotation.Bulkhead;
import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import io.github.resilience4j.retry.annotation.Retry;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

@Service
public class CustomerVerificationService {

    private static final Logger log = LoggerFactory.getLogger(CustomerVerificationService.class);

    private final CustomersClient customersClient;

    public CustomerVerificationService(CustomersClient customersClient) {
        this.customersClient = customersClient;
    }

    // Instance name "customers" links to the YAML configuration below.
    @CircuitBreaker(name = "customers", fallbackMethod = "assumeActive")
    @Retry(name = "customers")
    @Bulkhead(name = "customers")
    public boolean isActive(UUID customerId) {
        return customersClient.getCustomer(customerId).active();
    }

    // Fallback: same parameters plus a Throwable as the last parameter, same return type.
    // Here the business decided: accept the order and verify later (order stays NEW).
    private boolean assumeActive(UUID customerId, Throwable cause) {
        log.warn("Customer check unavailable for {}, accepting provisionally: {}", customerId, cause.toString());
        return true;
    }

    // A more specific fallback is chosen when the exception type matches.
    private boolean assumeActive(UUID customerId, CustomerNotFoundException notFound) {
        return false;
    }
}
```

Fallback rules:

- Same class, same return type, same parameters plus one exception parameter.
- The most specific matching exception type wins.
- A fallback is also invoked when the circuit is **open** (`CallNotPermittedException`), which is often the case you care about most.
- A fallback that silently returns "success" can hide outages. Prefer explicit degraded behaviour (cached value, "pending" status, a clear 503) and always log/metric it.

### Configuration

```yaml
resilience4j:
  circuitbreaker:
    configs:
      default:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 20                 # last 20 calls
        minimum-number-of-calls: 10             # do not judge on fewer calls
        failure-rate-threshold: 50              # % failures that opens the circuit
        slow-call-duration-threshold: 2s
        slow-call-rate-threshold: 80            # % slow calls that opens it
        wait-duration-in-open-state: 10s
        permitted-number-of-calls-in-half-open-state: 3
        automatic-transition-from-open-to-half-open-enabled: true
        register-health-indicator: true
        ignore-exceptions:
          - com.example.orders.customers.CustomerNotFoundException   # a 404 is not a failure of the dependency
    instances:
      customers:
        base-config: default
      payments:
        base-config: default
        wait-duration-in-open-state: 30s

  retry:
    configs:
      default:
        max-attempts: 3                         # total attempts, including the first
        wait-duration: 200ms
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
        retry-exceptions:
          - org.springframework.web.client.ResourceAccessException      # I/O errors, timeouts
          - org.springframework.web.client.HttpServerErrorException
        ignore-exceptions:
          - org.springframework.web.client.HttpClientErrorException     # 4xx: retrying will not help
    instances:
      customers:
        base-config: default

  bulkhead:
    instances:
      customers:
        max-concurrent-calls: 25
        max-wait-duration: 0                    # fail immediately when full

  ratelimiter:
    instances:
      payment-provider:
        limit-for-period: 50
        limit-refresh-period: 1s
        timeout-duration: 100ms                 # how long a caller may wait for a permit

  timelimiter:
    instances:
      inventory:
        timeout-duration: 2s
        cancel-running-future: true
```

### Circuit breaker states

```
             failure rate >= threshold
   CLOSED  ---------------------------->  OPEN  (calls rejected immediately
     ^                                     |      with CallNotPermittedException)
     |                                     |  wait-duration-in-open-state
     |   trial calls succeed               v
     +------------------------------  HALF_OPEN  (a few trial calls allowed)
                                           |
                                           |  trial calls fail
                                           +----------------> OPEN
```

### Order of decorators

When several annotations are on one method, Resilience4j applies them in a fixed order (outermost first):

```
Retry ( CircuitBreaker ( RateLimiter ( TimeLimiter ( Bulkhead ( your method ) ) ) ) )
```

Consequences:

- Each retry attempt goes through the circuit breaker, so failures from retries count toward opening it.
- When the circuit opens, the retry sees `CallNotPermittedException`. Add it to `ignore-exceptions` for the retry so you do not retry against an open circuit.
- The order can be changed with `resilience4j.retry.retry-aspect-order` and friends, but think twice before doing so.

### Retry safely

| Rule | Why |
|---|---|
| Retry only idempotent operations (GET, PUT with full replacement, or POST with an idempotency key) | A retried POST that timed out after the server processed it creates a duplicate order or charge |
| Use exponential backoff with jitter | Synchronized retries from many clients amplify an outage ("retry storm") |
| Retry at **one** layer | Gateway retries x client retries x library retries multiply: 3 x 3 x 3 = 27 calls per user request |
| Keep total retry time below the caller's timeout | Otherwise the caller gives up while you are still retrying |
| Do not retry 4xx (except 408, 429) | The request is wrong; it will fail again |

### Programmatic use (Spring Cloud Circuit Breaker)

```java
@Service
class InventoryAvailability {

    private final InventoryClient inventoryClient;
    private final CircuitBreakerFactory<?, ?> circuitBreakerFactory;

    InventoryAvailability(InventoryClient inventoryClient, CircuitBreakerFactory<?, ?> circuitBreakerFactory) {
        this.inventoryClient = inventoryClient;
        this.circuitBreakerFactory = circuitBreakerFactory;
    }

    StockLevel stockFor(String sku) {
        return circuitBreakerFactory.create("inventory")
                .run(() -> inventoryClient.stock(sku),
                     throwable -> StockLevel.unknown(sku));   // fallback
    }
}
```

### Framework 7 built-in retry and concurrency limits

Spring Framework 7 moved a basic retry facility into the core, which covers many simple cases without Resilience4j:

```java
@Configuration
@EnableResilientMethods          // activates @Retryable and @ConcurrencyLimit processing
class ResilienceConfig { }

@Service
class ShippingLabelService {

    // org.springframework.resilience.annotation.Retryable; maxRetries counts retries after the first call.
    @Retryable(includes = ResourceAccessException.class, maxRetries = 3, delay = 200, multiplier = 2)
    Label createLabel(OrderId orderId) { /* remote call */ }

    // At most 10 concurrent executions: a simple bulkhead, useful with virtual threads
    // where thread pools no longer limit concurrency for you.
    @ConcurrencyLimit(10)
    Report generateReport() { /* expensive call */ }
}
```

> These annotations are new in Framework 7 (package `org.springframework.resilience.annotation`). Without explicit attributes, `@Retryable` retries any exception up to 3 times with a 1-second delay; `jitter` and `maxDelay` are also available. They do not include a circuit breaker; use Resilience4j for that.

### Virtual threads and resilience

With virtual threads ([Concurrency and JVM](02-concurrency-and-jvm.md)), the platform thread pool no longer caps concurrency. That removes an accidental bulkhead: 10,000 concurrent requests can now all call `customers-service` at once. Add explicit limits (semaphore bulkhead, `@ConcurrencyLimit`, connection pool sizes) for every downstream dependency.

### Observing resilience

With Actuator and Micrometer on the classpath, Resilience4j publishes metrics such as `resilience4j_circuitbreaker_state`, `resilience4j_circuitbreaker_calls_seconds`, `resilience4j_retry_calls`, and health indicators (`/actuator/health` shows circuit breaker states if `register-health-indicator: true`). Also expose `/actuator/circuitbreakers` and `/actuator/circuitbreakerevents` for debugging.

Do **not** let an open circuit breaker make the service's liveness probe fail: Kubernetes would restart healthy pods because a *dependency* is down (section 11).

---

## 8. Observability: metrics, tracing and correlated logs

**Why:** in a monolith a stack trace tells you what happened. In a microservice system one user request touches five processes, and you need three signals to understand it:

| Signal | Answers | Spring tooling | Typical backend |
|---|---|---|---|
| **Metrics** | Is something wrong? How much, how often, how slow? | Micrometer (+ Actuator) | Prometheus + Grafana, OTLP-compatible backends |
| **Traces** | Where in the call graph did the time go / the error happen? | Micrometer Tracing with the OpenTelemetry bridge | Tempo, Jaeger, Zipkin, vendor APMs |
| **Logs** | What exactly happened in this process? | SLF4J + Logback with trace IDs in MDC, structured JSON | Loki, Elasticsearch/OpenSearch |

The **Micrometer Observation API** ties them together: you instrument once (`Observation`), and handlers produce a timer metric, a span and log correlation from the same instrumentation. Spring MVC, `RestClient`, `WebClient`, `JdbcClient`, Kafka templates/listeners, Spring Cloud Gateway and Spring Cloud Stream are already instrumented.

### Dependencies

```xml
<!-- Actuator: endpoints + Micrometer core -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<!-- Metrics: Prometheus scrape endpoint -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>

<!-- Tracing: Micrometer Tracing bridged to the OpenTelemetry SDK, exported via OTLP -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-opentelemetry</artifactId>
</dependency>
```

> In Boot 4, `spring-boot-starter-opentelemetry` is the documented way to get tracing with OpenTelemetry and OTLP export: it brings `micrometer-tracing-bridge-otel`, `micrometer-registry-otlp` and Boot's OpenTelemetry SDK auto-configuration (in Boot 3.x you added `micrometer-tracing-bridge-otel` and `opentelemetry-exporter-otlp` yourself). Versions are managed by the Boot BOM, so do not specify them.

### Configuration

```yaml
spring:
  application:
    name: orders-service             # becomes service.name in traces and a metric tag

management:
  endpoints:
    web:
      exposure:
        include: health, info, prometheus, metrics
  metrics:
    tags:
      environment: ${ENVIRONMENT:local}   # common tag on every metric
    distribution:
      percentiles-histogram:
        http.server.requests: true        # enables histogram buckets for latency SLOs
  tracing:
    sampling:
      probability: 0.1                    # 10% of traces; default is 0.1. Use 1.0 locally.
  opentelemetry:
    tracing:
      export:
        otlp:
          endpoint: http://otel-collector:4318/v1/traces
```

> **Property names:** `management.otlp.tracing.endpoint` is the Boot 3.x name. Boot 4 moved it to `management.opentelemetry.tracing.export.otlp.endpoint` (logs use `management.opentelemetry.logging.export.otlp.endpoint`, metrics `management.otlp.metrics.export.url`; Boot 4.2 adds a shared `management.opentelemetry.otlp.endpoint` for all signals, and the standard `OTEL_EXPORTER_OTLP_*` environment variables are mapped too). `management.tracing.sampling.probability` is unchanged.

Common production setup: services export OTLP to an **OpenTelemetry Collector** sidecar or daemonset; the collector batches, samples (tail sampling), enriches with Kubernetes metadata and forwards to the backends. Services then do not need to know about the vendor.

### Alternative: the OpenTelemetry Java agent

| Approach | Pros | Cons |
|---|---|---|
| Micrometer Tracing + OTel bridge (in-app) | Spring-native, uses Observation instrumentation, no JVM agent, works with native images | Only instruments what Spring/Micrometer instruments |
| OpenTelemetry Java agent (`-javaagent:opentelemetry-javaagent.jar`) | Zero code, very broad library coverage | Bytecode manipulation at startup, can double-instrument alongside Micrometer, not for native images |
| OpenTelemetry Spring Boot starter (from the OTel project) | OTel-native API in a Spring app | Two instrumentation models to reason about if you also use Micrometer |

Pick one model per service and stick with it.

### Context propagation

Trace context travels in the W3C `traceparent` header (default with the OTel bridge). It is propagated automatically for:

- Incoming HTTP requests (Spring MVC / WebFlux) and outgoing calls made through Boot-provided `RestClient.Builder`, `WebClient.Builder` and `RestTemplateBuilder`.
- Kafka and RabbitMQ when observation is enabled on templates and listeners (`spring.kafka.template.observation-enabled=true`, `spring.kafka.listener.observation-enabled=true`) and in Spring Cloud Stream.
- `@Async` and executors only if they are wrapped with context propagation (`ContextPropagatingTaskDecorator`, or Boot's auto-configured `ThreadPoolTaskExecutor` with the decorator bean present).

Traces break silently when you create clients with `new` or `RestClient.builder()` instead of injecting the Boot-configured builder.

### Custom metrics and observations

```java
package com.example.orders.service;

import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.observation.Observation;
import io.micrometer.observation.ObservationRegistry;
import org.springframework.stereotype.Service;

@Service
public class OrderService {

    private final OrderRepository orders;
    private final ObservationRegistry observations;
    private final Counter ordersPlaced;

    public OrderService(OrderRepository orders, ObservationRegistry observations, MeterRegistry meters) {
        this.orders = orders;
        this.observations = observations;
        // Low-cardinality counter: no customer IDs or order IDs as tags!
        this.ordersPlaced = Counter.builder("orders.placed")
                .description("Orders successfully placed")
                .register(meters);
    }

    public OrderResponse placeOrder(CreateOrderRequest request) {
        // One Observation = a timer metric "orders.place" + a span "orders.place" + log correlation
        return Observation.createNotStarted("orders.place", observations)
                .lowCardinalityKeyValue("channel", request.channel())     // tag on metric and span
                .highCardinalityKeyValue("customer.id", request.customerId().toString()) // span only
                .observe(() -> {
                    Order order = orders.save(Order.from(request));
                    ordersPlaced.increment();
                    return OrderResponse.from(order);
                });
    }
}
```

Or declaratively with `@Observed` (requires AOP support and `management.observations.annotations.enabled=true`):

```java
@Observed(name = "orders.place", contextualName = "place-order")
public OrderResponse placeOrder(CreateOrderRequest request) { ... }
```

**Cardinality rule:** metric tags must have a small, bounded set of values (status, method, outcome). User IDs, order IDs and raw URLs as tags create a new time series per value and can take down your metrics backend. Put such values on spans (high-cardinality key values) or in logs.

### What to measure: RED and USE

| Method | For | Metrics | Built-in examples |
|---|---|---|---|
| **RED** | Request-driven services | Rate, Errors, Duration | `http.server.requests` (count, status, latency histogram), `http.client.requests` |
| **USE** | Resources | Utilization, Saturation, Errors | `jvm.memory.used`, `jvm.threads.live`, `hikaricp.connections.pending`, `executor.queued` |
| Business | The domain | Orders placed, payments failed | Custom counters as above |

Define alerts on symptoms users feel (error rate, p99 latency against an SLO) rather than on causes (CPU at 80%).

### Correlated logs

Since Boot 3.2, when tracing is on the classpath, the default console log pattern includes the application name, trace ID and span ID through the MDC (controlled by `logging.pattern.correlation`), for example:

```
2026-12-08T10:15:30.123Z  INFO 1 --- [orders-service] [nio-8081-exec-1] [6f1d0c3e9b2a4c11a3f4b2e1d0c9b8a7-3a2b1c0d9e8f7a6b] c.e.orders.service.OrderService : Order placed
```

For log aggregation, prefer **structured JSON** logs (Boot 3.4+ built-in support; trace and span IDs become fields):

```yaml
logging:
  structured:
    format:
      console: ecs        # or "logstash", "gelf"
```

Now in Grafana/Kibana you can jump from a slow trace to every log line with that `traceId`, across all services. Logging setup in depth (MDC, Logback, JSON encoders) is in [Testing, logging, libraries](04-testing-logging-libraries.md).

### A minimal local observability stack

```yaml
# compose.yaml (excerpt). Boot's Docker Compose support can start this with the app in dev.
services:
  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest
    ports: ["4317:4317", "4318:4318"]
  prometheus:
    image: prom/prometheus:latest
    ports: ["9090:9090"]
  grafana:
    image: grafana/grafana:latest
    ports: ["3000:3000"]
  tempo:
    image: grafana/tempo:latest
```

Pin image tags in real projects; `latest` is used here only to avoid stale versions in a reference guide.

---

## 9. Event-driven communication with Spring Cloud Stream

**Why:** asynchronous events decouple services in time: orders-service publishes `OrderPlaced` and does not care whether payments-service is up right now. Spring Cloud Stream lets you write message handlers as plain `java.util.function` beans and binds them to a broker through a **binder** (Kafka, RabbitMQ, and others), keeping broker details in configuration.

### Spring Cloud Stream or Spring for Apache Kafka directly?

| Use | When |
|---|---|
| **Spring for Apache Kafka** (`KafkaTemplate`, `@KafkaListener`) | You use Kafka only and want full access to its features (transactions, headers, seek, batch, Kafka Streams). Covered in [Spring data and messaging](07-spring-data-and-messaging.md) |
| **Spring Cloud Stream** | You want broker-agnostic functional handlers, consistent conventions across many services (consumer groups, DLQ, partitioning), or you might run on RabbitMQ in one place and Kafka in another |
| **Apache Camel** | Integration-heavy routing between many protocols and formats. See [Apache Camel](08-apache-camel.md) |

Both are fine choices; do not mix them for the same topic within one service.

### Setup

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-stream-binder-kafka</artifactId>
    <!-- or spring-cloud-stream-binder-rabbit -->
</dependency>
```

### Functional bindings

A `Supplier` produces messages, a `Function` transforms input to output, a `Consumer` handles input. Each bean gets bindings named `<beanName>-in-<index>` and `<beanName>-out-<index>`, which you map to broker destinations.

```java
package com.example.orders.messaging;

import java.util.function.Consumer;
import com.example.orders.service.OrderService;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
class PaymentEventsHandler {

    // Binding name: paymentEvents-in-0
    @Bean
    Consumer<PaymentCompleted> paymentEvents(OrderService orderService) {
        return event -> orderService.markPaid(event.orderId(), event.eventId());
    }
}

record PaymentCompleted(java.util.UUID eventId, java.util.UUID orderId, java.math.BigDecimal amount) {}
```

In payments-service, a `Function` consumes one topic and produces another:

```java
@Bean
Function<OrderPlaced, PaymentResult> chargeOrder(PaymentService payments) {
    // Return value is published to chargeOrder-out-0
    return payments::charge;
}
```

```yaml
# orders-service
spring:
  cloud:
    function:
      definition: paymentEvents        # which functional beans to bind (semicolon-separated)
    stream:
      bindings:
        paymentEvents-in-0:
          destination: payments.events # Kafka topic / Rabbit exchange
          group: orders-service        # consumer group: one instance per group gets each message
          consumer:
            max-attempts: 3            # in-binder retries before giving up
            back-off-initial-interval: 500
        orderPlaced-out-0:
          destination: orders.events
      kafka:
        binder:
          brokers: kafka:9092
        bindings:
          paymentEvents-in-0:
            consumer:
              enable-dlq: true
              dlq-name: payments.events.orders-service.dlq
```

**Always set `group`** for consumers. Without it, each instance gets an anonymous group and *every* replica processes every message.

### Publishing on demand with `StreamBridge`

When the trigger is a REST call rather than another message, use `StreamBridge`:

```java
@Component
class OrderEventsPublisher {

    private final StreamBridge streamBridge;

    OrderEventsPublisher(StreamBridge streamBridge) {
        this.streamBridge = streamBridge;
    }

    void publish(OrderPlaced event) {
        Message<OrderPlaced> message = MessageBuilder.withPayload(event)
                // Kafka message key: all events of one order go to the same partition, in order
                .setHeader(KafkaHeaders.KEY, event.orderId().toString())
                .build();
        boolean sent = streamBridge.send("orderPlaced-out-0", message);
        if (!sent) {
            throw new IllegalStateException("Could not publish " + event.eventId());
        }
    }
}
```

Publishing directly from a request handler has the **dual-write problem** (database commit and message send are not atomic). Publish from an outbox relay instead (section 10).

### Semantics you must design for

| Property | What Spring Cloud Stream gives you | What you must do |
|---|---|---|
| Delivery | At-least-once (consumer offsets committed after the handler returns) | Make consumers **idempotent** |
| Ordering | Per partition (Kafka) | Key messages by aggregate ID (order ID) |
| Failures | Retries in the binder, then DLQ if enabled | Monitor DLQs, have a replay procedure |
| Schema evolution | Content type conversion (JSON by default) | Only add optional fields; version event types when meaning changes; consider a schema registry (Avro/Protobuf) |
| Poison messages | Deserialization failures go to error handling / DLQ | Never let one bad message block a partition forever |

### Testing with the test binder

```java
@SpringBootTest
@Import(TestChannelBinderConfiguration.class)   // in-memory binder, no broker needed
class PaymentEventsHandlerTest {

    @Autowired InputDestination input;
    @Autowired OrderRepository orders;

    @Test
    void marksOrderPaid() {
        UUID orderId = givenNewOrder();
        input.send(MessageBuilder.withPayload(new PaymentCompleted(UUID.randomUUID(), orderId, new BigDecimal("42.00"))).build(),
                "payments.events");

        assertThat(orders.findById(orderId)).get()
                .extracting(Order::getStatus).isEqualTo(OrderStatus.PAID);
    }
}
```

`TestChannelBinderConfiguration` comes from the `org.springframework.cloud:spring-cloud-stream-test-binder` artifact (test scope). For broker-level behaviour (partitioning, DLQ), test against real Kafka with Testcontainers.

---

## 10. Distributed data patterns: saga, outbox, idempotency

**Why:** each service owns its database, so "place order, charge payment, reserve stock" can no longer be one ACID transaction. Two-phase commit (XA) across services is not an option in practice (brokers and HTTP APIs do not participate, availability suffers, locks are held across the network). Instead you combine local transactions, reliable messaging and compensation.

### The dual-write problem

```java
@Transactional
public Order placeOrder(CreateOrderRequest request) {
    Order order = orders.save(Order.from(request));   // 1. DB write (committed at method end)
    publisher.publish(OrderPlaced.from(order));       // 2. Broker write (immediate, not in the DB tx)
    return order;
}
```

Failure cases:

| What happens | Result |
|---|---|
| Publish succeeds, DB commit then fails | Event for an order that does not exist |
| DB commits, process crashes before publish | Order exists, nobody is told; payment never happens |
| Publish times out but actually succeeded, you retry | Duplicate event |

The **transactional outbox** removes the first two; **idempotent consumers** handle the third.

### Transactional outbox

Write the event into an `outbox` table **in the same local transaction** as the business change. A separate relay reads the table and publishes to the broker, marking rows as sent. The table schema and a JPA mapping are in [Spring data and messaging](07-spring-data-and-messaging.md); here is the shape from the microservice perspective.

```java
@Service
public class OrderService {

    private final OrderRepository orders;
    private final OutboxRepository outbox;
    private final JsonMapper json;   // Jackson 3 (tools.jackson) in Boot 4; ObjectMapper in Boot 3

    @Transactional
    public OrderResponse placeOrder(CreateOrderRequest request) {
        Order order = orders.save(Order.from(request));
        OrderPlaced event = new OrderPlaced(UUID.randomUUID(), order.getId(), order.getCustomerId(),
                order.getTotal(), Instant.now());
        // Same transaction: either both rows commit or neither does.
        outbox.save(OutboxMessage.of("Order", order.getId().toString(), "OrderPlaced",
                json.writeValueAsString(event)));
        return OrderResponse.from(order);
    }
}
```

Relay options:

| Relay | How | Trade-offs |
|---|---|---|
| **Polling publisher** | `@Scheduled` job selects unsent rows (`FOR UPDATE SKIP LOCKED`), publishes, marks sent | Simple, no extra infrastructure; adds latency (poll interval) and DB load |
| **Change data capture** (Debezium + Kafka Connect, outbox event router) | Reads the DB transaction log and publishes outbox inserts | Low latency, no polling; needs Kafka Connect / Debezium operations |
| **Spring Modulith event publication registry** | Persists application events and republishes incomplete ones, with externalization to Kafka/AMQP | Spring-native; good for modular monoliths and simple services |

```java
@Component
class OutboxRelay {

    private final OutboxRepository outbox;
    private final StreamBridge streamBridge;

    OutboxRelay(OutboxRepository outbox, StreamBridge streamBridge) {
        this.outbox = outbox;
        this.streamBridge = streamBridge;
    }

    // Runs on every replica; SKIP LOCKED lets replicas share the work without double-sending
    // the same row concurrently. A crash between send and markSent still causes a duplicate:
    // that is why consumers must be idempotent.
    @Scheduled(fixedDelay = 500)
    @Transactional
    void relay() {
        for (OutboxMessage msg : outbox.lockNextBatch(100)) {   // SELECT ... FOR UPDATE SKIP LOCKED
            Message<String> message = MessageBuilder.withPayload(msg.payload())
                    .setHeader(KafkaHeaders.KEY, msg.aggregateId())
                    .setHeader("eventType", msg.type())
                    .build();
            if (!streamBridge.send("orderPlaced-out-0", message)) {
                throw new IllegalStateException("Publish failed, will retry " + msg.id());
            }
            msg.markSent();
        }
    }
}
```

Outbox guarantees **at-least-once**, in-order per aggregate if you publish in insertion order with the aggregate ID as key. It does not give exactly-once.

### Idempotent consumers

Every consumer must tolerate the same event arriving twice. Strategies, from strongest to weakest:

| Strategy | How | Notes |
|---|---|---|
| **Processed-events table** | Insert `eventId` into `processed_event` (unique key) in the same transaction as the side effect; duplicate key -> skip | General purpose, works with any side effect inside your DB |
| **Natural idempotency** | Make the operation idempotent by design: "set status to PAID" rather than "add 10 to balance" | Cheapest when possible |
| **Version / state check** | Only apply if current state allows it (`NEW -> PAID`); ignore if already `PAID` | Combine with the table for non-trivial cases |
| Broker exactly-once (Kafka transactions) | Read-process-write within Kafka only | Does not cover side effects in your database or external APIs |

```java
@Service
public class PaymentEventProcessor {

    private final ProcessedEventRepository processed;
    private final OrderRepository orders;

    @Transactional
    public void onPaymentCompleted(PaymentCompleted event) {
        // Primary key on event_id; insert-if-absent returns false on duplicates.
        if (!processed.tryInsert(event.eventId(), "PaymentCompleted")) {
            return;   // already handled: acknowledge and move on
        }
        Order order = orders.findById(event.orderId()).orElseThrow();
        order.markPaid();   // also checks the state transition NEW -> PAID
    }
}
```

### Idempotency keys for HTTP

Clients (or the gateway) retry POSTs after timeouts. Let them send an `Idempotency-Key` header; store the key with the response; on a repeated key return the stored response instead of creating a second order.

```java
@PostMapping("/api/orders")
ResponseEntity<OrderResponse> create(@RequestHeader("Idempotency-Key") String key,
                                     @Valid @RequestBody CreateOrderRequest request) {
    return idempotencyStore.find(key)
            .map(stored -> ResponseEntity.status(stored.status()).body(stored.body()))
            .orElseGet(() -> {
                OrderResponse created = orderService.placeOrder(request);
                idempotencyStore.save(key, 201, created);   // ideally in the same tx as the order
                return ResponseEntity.status(201).body(created);
            });
}
```

Keep keys for a bounded time (24 hours is common) and scope them per client.

### Sagas

A **saga** is a sequence of local transactions, one per service; each publishes an event or command that triggers the next. If a step fails, previously completed steps are undone by **compensating transactions** (refund, release stock, cancel order). Compensation is a business action, not a rollback: the order existed and is now `CANCELLED`.

| Style | How | Good for | Watch out for |
|---|---|---|---|
| **Choreography** | Each service reacts to events and publishes its own; no central coordinator | 2-4 steps, few participants | Flow is implicit and spread across services; cyclic dependencies; hard to see "where is order 42 stuck?" |
| **Orchestration** | A coordinator (often in the owning service) sends commands and tracks saga state | Many steps, branching, timeouts | Orchestrator can become a "god service"; must persist its state |

Choreography for the orders flow:

```
orders-service:     placeOrder -> status NEW, outbox OrderPlaced
payments-service:   on OrderPlaced    -> charge -> PaymentCompleted | PaymentFailed
inventory-service:  on PaymentCompleted -> reserve -> StockReserved | StockRejected
orders-service:     on StockReserved  -> status PAID (ready to ship)
                    on PaymentFailed  -> status CANCELLED
                    on StockRejected  -> status CANCELLED, publish OrderCancelled
payments-service:   on OrderCancelled (after payment) -> refund   (compensation)
```

Orchestration sketch (state persisted with the order, transitions driven by replies):

```java
@Service
class PlaceOrderSaga {

    private final OrderRepository orders;
    private final CommandPublisher commands;   // writes commands to the outbox

    @Transactional
    void start(Order order) {
        order.setSagaStep(SagaStep.AWAITING_PAYMENT);
        commands.send(new ChargePayment(UUID.randomUUID(), order.getId(), order.getTotal()));
    }

    @Transactional
    void on(PaymentCompleted reply) {
        Order order = orders.findById(reply.orderId()).orElseThrow();
        if (order.getSagaStep() != SagaStep.AWAITING_PAYMENT) return;   // duplicate or late reply
        order.setSagaStep(SagaStep.AWAITING_STOCK);
        commands.send(new ReserveStock(UUID.randomUUID(), order.getId(), order.itemSkus()));
    }

    @Transactional
    void on(StockRejected reply) {
        Order order = orders.findById(reply.orderId()).orElseThrow();
        order.cancel("Out of stock");
        commands.send(new RefundPayment(UUID.randomUUID(), order.getId()));   // compensation
    }
}
```

Saga design checklist:

- Every step and every compensation is **idempotent** and **retriable**.
- Decide what is the **pivot** step (the point of no return) and order steps so that hard-to-compensate actions (sending an email, shipping) come last.
- Handle **timeouts** as events ("no payment reply in 15 minutes -> cancel").
- Expose saga state in the API (`status: PAYMENT_PENDING`) instead of pretending the operation is synchronous.
- For long-running, complex workflows consider a workflow engine (Temporal, Camunda) instead of hand-rolled state machines. Camel's saga EIP is another option; see [Apache Camel](08-apache-camel.md).

### Querying across services

Without joins across databases:

| Need | Pattern |
|---|---|
| Show an order with the customer name | API composition: orders-service (or a BFF) calls customers-service; cache the result |
| Fast queries over data from several services | CQRS read model: a service consumes events and maintains a denormalized view |
| Reference data rarely changes | Replicate via events into the consumer's DB (store only what you need) |

---

## 11. Running on Kubernetes

Building the container image (Buildpacks, Jib, layered jars, native images) is covered in [Spring core and Boot](05-spring-core-and-boot.md). This section covers what the *application* needs to do to behave well on Kubernetes.

### Health probes

Spring Boot exposes liveness and readiness health groups; they are enabled automatically when Boot detects Kubernetes, and you can enable them anywhere:

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true            # /actuator/health/liveness and /actuator/health/readiness
      show-details: never        # do not leak internals on a public port
  health:
    livenessstate:
      enabled: true
    readinessstate:
      enabled: true
  server:
    port: 9090                   # optional: actuator on a separate, non-public port
```

| Probe | Question | Should depend on | Failure action |
|---|---|---|---|
| **Startup** | Has the app finished starting? | Application startup only | Keep waiting, then restart |
| **Liveness** | Is the process broken beyond repair (deadlock, corrupted state)? | Internal state only. **Never** on the DB or other services | Restart the container |
| **Readiness** | Can it serve traffic right now? | Things this instance needs to serve requests (optionally its own DB) | Remove from Service endpoints, no restart |

Add an indicator to readiness explicitly only if losing it means the instance truly cannot serve:

```yaml
management:
  endpoint:
    health:
      group:
        readiness:
          include: readinessState, db
```

Do not include downstream *services* in readiness either: if customers-service is down, all orders-service pods become unready at once, and the outage spreads. Handle that with circuit breakers instead.

### Graceful shutdown

When a pod is deleted, Kubernetes sends `SIGTERM`, removes the pod from Service endpoints (asynchronously), and kills it after `terminationGracePeriodSeconds`. Boot's graceful shutdown (enabled by default since Boot 3.4) stops accepting new requests and waits for in-flight ones.

```yaml
server:
  shutdown: graceful                       # default in recent Boot versions; explicit for clarity
spring:
  lifecycle:
    timeout-per-shutdown-phase: 20s        # must be below terminationGracePeriodSeconds
```

Because endpoint removal is asynchronous, add a short `preStop` sleep so the pod keeps serving while load balancers catch up.

### Deployment manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-service
  labels:
    app: orders-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: orders-service
  strategy:
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    metadata:
      labels:
        app: orders-service
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: orders-service
          image: registry.example.com/orders-service:1.4.2
          ports:
            - name: http
              containerPort: 8081
            - name: management
              containerPort: 9090
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: prod
            - name: JAVA_TOOL_OPTIONS
              value: "-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError"
            - name: SPRING_DATASOURCE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: orders-db
                  key: password
          envFrom:
            - configMapRef:
                name: orders-service-config
          resources:
            requests:
              cpu: "500m"
              memory: "768Mi"
            limits:
              memory: "768Mi"          # memory limit = request; CPU limit often omitted to avoid throttling
          startupProbe:
            httpGet: { path: /actuator/health/liveness, port: management }
            periodSeconds: 5
            failureThreshold: 30       # up to 150 s to start
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: management }
            periodSeconds: 10
            failureThreshold: 3
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: management }
            periodSeconds: 5
            failureThreshold: 3
          lifecycle:
            preStop:
              sleep:
                seconds: 5             # Kubernetes 1.30+; older clusters: exec ["sh","-c","sleep 5"]
---
apiVersion: v1
kind: Service
metadata:
  name: orders-service
spec:
  selector:
    app: orders-service
  ports:
    - name: http
      port: 80
      targetPort: http
```

JVM memory and container sizing flags are discussed in [Concurrency and JVM](02-concurrency-and-jvm.md).

### Configuration on Kubernetes

| Source | How Spring sees it |
|---|---|
| ConfigMap as env vars (`envFrom`) | Relaxed binding: `ORDERS_MAXITEMSPERORDER` -> `orders.max-items-per-order` |
| ConfigMap mounted as a file (`application.yaml`) | `spring.config.import=optional:file:/config/application.yaml` or put it in `./config/` |
| Secrets mounted as files (one file per key) | `spring.config.import=optional:configtree:/run/secrets/` -> file name becomes property name |
| Spring Cloud Kubernetes Config | Reads ConfigMaps/Secrets via the API, optional reload; needs RBAC permissions |

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: orders-service-config
data:
  ORDERS_MAXITEMSPERORDER: "50"
  SPRING_CLOUD_STREAM_KAFKA_BINDER_BROKERS: "kafka.messaging:9092"
  MANAGEMENT_OPENTELEMETRY_TRACING_EXPORT_OTLP_ENDPOINT: "http://otel-collector.observability:4318/v1/traces"
```

### Service-to-service calls on Kubernetes

Call the Service DNS name; no Eureka, no `@LoadBalanced`:

```yaml
spring:
  http:
    serviceclient:
      customers:
        base-url: http://customers-service.customers.svc.cluster.local   # or just http://customers-service in the same namespace
```

Note that a Kubernetes Service balances per **connection** (L4). With HTTP keep-alive or HTTP/2, one client may stick to one pod. That is usually fine for many replicas of callers; for skewed traffic use a service mesh or client-side balancing via Spring Cloud Kubernetes discovery.

### Scaling

- Horizontal Pod Autoscaler on CPU works for CPU-bound services; for queue consumers, scale on consumer lag (KEDA).
- JVM warm-up makes fresh pods slower; give the startup probe room, consider CDS/AOT cache or native images ([Spring core and Boot](05-spring-core-and-boot.md)).
- Kafka consumers: more replicas than partitions means idle replicas.
- Use `PodDisruptionBudget` so node maintenance does not take all replicas down at once.

---

## 12. Testing microservices

| Level | What | Tools |
|---|---|---|
| Unit | Domain logic, mappers, saga transitions | JUnit, AssertJ, Mockito ([Testing, logging, libraries](04-testing-logging-libraries.md)) |
| Slice / component | One service with real infrastructure | `@SpringBootTest` + Testcontainers (Postgres, Kafka) |
| HTTP dependency stubs | Calls to other services | WireMock, `MockRestServiceServer` |
| **Contract** | Provider and consumer agree on the API/events | Spring Cloud Contract, Pact |
| End-to-end | A few critical journeys across services | Deployed test environment; keep this suite small |

### Stubbing a downstream service with WireMock

```java
@SpringBootTest
@Testcontainers
class PlaceOrderIT {

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17");

    @RegisterExtension
    static WireMockExtension customers = WireMockExtension.newInstance()
            .options(wireMockConfig().dynamicPort()).build();

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry registry) {
        // Point the HTTP interface group at the stub instead of the real service
        registry.add("spring.http.serviceclient.customers.base-url", customers::baseUrl);
    }

    @Autowired OrderService orderService;

    @Test
    void acceptsOrderWhenCustomersServiceIsDown() {
        customers.stubFor(get(urlPathMatching("/api/customers/.*"))
                .willReturn(aResponse().withStatus(503)));

        OrderResponse response = orderService.placeOrder(sampleRequest());

        assertThat(response.status()).isEqualTo(OrderStatus.NEW);   // fallback path
    }
}
```

Test failure modes explicitly: timeouts (`withFixedDelay`), 503s, malformed bodies, and that the circuit opens after N failures.

### Contract testing

End-to-end tests across all services are slow and flaky. Contract tests catch the most common integration bug (provider changed the API) quickly:

- **Spring Cloud Contract**: the provider owns contracts (Groovy/YAML/Kotlin DSL); the build generates provider tests and publishes **stubs** that consumers run with Stub Runner (`@AutoConfigureStubRunner`). Supports HTTP and messaging.
- **Pact**: consumer-driven; the consumer test produces a pact file, the provider verifies it, often via a Pact Broker.

```yaml
# Spring Cloud Contract, provider side: src/test/resources/contracts/customers/getCustomer.yml
request:
  method: GET
  url: /api/customers/6f1d0c3e-9b2a-4c11-a3f4-b2e1d0c9b8a7
response:
  status: 200
  headers:
    Content-Type: application/json
  body:
    id: 6f1d0c3e-9b2a-4c11-a3f4-b2e1d0c9b8a7
    name: Ada Lovelace
    active: true
```

### Local environment

- Boot's Docker Compose support (`spring-boot-docker-compose`) starts dependencies from `compose.yaml` when the app starts in development.
- Testcontainers at development time (`SpringApplication.from(Main::main).with(TestcontainersConfig.class)`) gives the same containers as your tests.
- Run only the service you are working on plus its direct dependencies (stubs for the rest), not the whole system.

---

## 13. Legacy you will still see

Spring Cloud started as a wrapper around Netflix OSS. Most of those components are gone, but you will meet them in older codebases and blog posts.

| Legacy | What it was | Replacement |
|---|---|---|
| **Netflix Hystrix** (`@HystrixCommand`, Hystrix dashboard, Turbine) | Circuit breaker and bulkhead | Resilience4j (section 7) |
| **Netflix Ribbon** (`ribbon.*` properties) | Client-side load balancer | Spring Cloud LoadBalancer |
| **Netflix Zuul 1** (`@EnableZuulProxy`) | Servlet-based edge proxy | Spring Cloud Gateway |
| **Spring Cloud Sleuth** (`spring.sleuth.*`, `X-B3-TraceId` headers) | Distributed tracing for Boot 2 | Micrometer Tracing (Boot 3+) with W3C `traceparent` |
| `bootstrap.yml` / `spring-cloud-starter-bootstrap` | Bootstrap context loaded config server settings before the app context | `spring.config.import=configserver:...` |
| `@EnableDiscoveryClient`, `@EnableEurekaClient` | Explicit opt-in to discovery | Not needed: the starter on the classpath is enough |
| `RestTemplate` + `@LoadBalanced` | Load-balanced blocking client | `RestClient.Builder` + `@LoadBalanced`, or HTTP interfaces |
| `@EnableBinding`, `@StreamListener`, `@Input`/`@Output`, `Source`/`Sink`/`Processor` | Annotation-based Spring Cloud Stream | Functional beans (`Supplier`/`Function`/`Consumer`) + `StreamBridge` |
| `spring-cloud-starter-gateway`, `spring.cloud.gateway.routes` | Gateway starter and properties before 2025.0 | `spring-cloud-starter-gateway-server-webflux`, `spring.cloud.gateway.server.webflux.routes` |
| `spring-cloud-starter-gateway-mvc` | Original Gateway MVC starter name | `spring-cloud-starter-gateway-server-webmvc` |
| Spring Retry (`@EnableRetry`, `@Retryable` from `org.springframework.retry`) | Retry library | Framework 7 `@Retryable` (`org.springframework.resilience.annotation`) or Resilience4j |
| Spring Cloud Data Flow, Skipper | Orchestrating Stream/Task apps | Moved out of open-source support; use Kubernetes-native tooling |
| `management.metrics.export.prometheus.*` | Boot 2 metric export properties | `management.prometheus.metrics.export.*` (Boot 3+) |

Recognizing a Boot 2 / Spring Cloud Hoxton-era service at a glance: `bootstrap.yml`, `@EnableHystrix`, `@EnableZuulProxy`, `spring.sleuth.*`, `javax.*` imports. Migrating such a service is a two-step job: Boot 2 -> 3 (Jakarta namespace, Micrometer Tracing) and then Boot 3 -> 4.

---

## 14. Best practices

1. **Start from a modular monolith**; extract a service only when a boundary is stable and there is a concrete reason.
2. **One database per service.** Other services read your data through your API or your events.
3. **Set timeouts on every remote call** (connect and read), then add retries and circuit breakers on top.
4. **Retry only idempotent operations, at one layer, with backoff and jitter.**
5. **Never publish events and write to the DB as two independent steps**; use the transactional outbox.
6. **Make every consumer idempotent** and key events by aggregate ID for ordering.
7. **Prefer events for state propagation, synchronous calls for user-facing reads**; keep call chains short.
8. **Version APIs and events additively**: add optional fields, never change meaning; run contract tests in CI.
9. **Inject Boot-configured client builders** so tracing, metrics and converters apply.
10. **Low-cardinality metric tags**; IDs go on spans and in logs.
11. **Liveness checks only the process; readiness never includes downstream services.**
12. **Graceful shutdown + preStop sleep + `maxUnavailable: 0`** for zero-downtime deploys.
13. **Use the platform** (Kubernetes DNS, ConfigMaps, Secrets) and add Spring Cloud only where the platform has a gap.
14. **Import the Spring Cloud BOM** that matches your Boot version; never mix trains.
15. **Make degraded modes visible**: every fallback logs, counts and is a deliberate business decision.

---

## 15. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Spring Cloud train does not match Boot version | Startup fails with `ClassNotFoundException` / `NoSuchMethodError`, or a compatibility verifier error | Use the train listed for your Boot version (section 2); import the BOM |
| No timeouts on HTTP clients | Threads pile up on a hung dependency; whole service stalls | Connect + read timeouts on every client; circuit breaker on top |
| Retries at gateway, client and library levels | One user request becomes dozens of calls; outages get worse | Retry at one layer; backoff with jitter; retry budget |
| Retrying non-idempotent POSTs | Duplicate orders or payments | Idempotency keys; retry only GET/PUT or keyed POSTs |
| `@LoadBalanced` builder used for external URLs | `No instances available for api.example.com` | Separate plain builder for external calls |
| Client builder created with `RestClient.builder()` / `new RestTemplate()` | Traces break at that hop; no `http.client.requests` metrics | Inject Boot's builder or use `RestClientBuilderConfigurer` |
| Fallback method signature mismatch | `NoSuchMethodException: fallback method not found` at call time | Same params + exception param, same return type, same class |
| Resilience4j annotations on a method called from the same class | Annotation silently ignored (no proxy involved) | Call through another bean; annotations need public methods on proxied beans |
| Circuit breaker counts 404/validation errors as failures | Circuit opens although the dependency is healthy | `ignore-exceptions` for business errors |
| Database or downstream service in liveness probe | Kubernetes restarts all pods during a DB blip; restart storms | Liveness = internal state only; dependencies via circuit breakers |
| Downstream services in readiness probe | One dependency outage takes the whole fleet out of rotation | Readiness only for what this instance itself needs |
| Missing graceful shutdown / preStop | 502/503 errors during every deploy | `server.shutdown=graceful`, preStop sleep, `maxUnavailable: 0` |
| Consumer binding without `group` | Every replica processes every message | Always set `spring.cloud.stream.bindings.<name>.group` |
| Publishing to the broker inside `@Transactional` without outbox | Lost or phantom events after crashes/rollbacks | Transactional outbox + relay |
| Non-idempotent consumers | Duplicate side effects after redelivery or rebalance | Processed-events table, natural idempotency |
| Event payloads shared via a common library jar | Every service must upgrade in lockstep | Each service owns its event classes; contract tests guard compatibility |
| User or order IDs as metric tags | Metrics backend memory explodes, slow dashboards | Move them to span attributes or logs |
| Sampling probability left at 1.0 in production | High tracing cost and collector overload | 0.05-0.1 head sampling or tail sampling in the collector |
| Old `spring.cloud.gateway.routes` prefix after upgrading | Routes silently missing, 404 at the gateway | Move to `spring.cloud.gateway.server.webflux.routes` (or `.webmvc.`) |
| Blocking calls in a WebFlux gateway filter | Gateway latency spikes under load | Reactive APIs only, or use Gateway Server MVC |
| `@RefreshScope` on everything | Strange proxy behaviour, inconsistent state after refresh | Refresh only what must change live; prefer rolling restarts |
| Virtual threads remove implicit concurrency limits | Downstream overwhelmed, connection pool exhausted | Bulkheads / `@ConcurrencyLimit` per dependency |
| Synchronous call chains across many services | Latency adds up; availability multiplies down (0.99^5 = 0.95) | Events, caching, API composition at the edge, fewer hops |

---

## 16. Cheat sheet

```java
// --- BOM (Maven): spring-cloud-dependencies ${spring-cloud.version} type=pom scope=import

// --- Load-balanced HTTP interface client
@HttpExchange("/api/customers")
interface CustomersClient {
    @GetExchange("/{id}") CustomerDto getCustomer(@PathVariable UUID id);
}

@Bean @LoadBalanced
RestClient.Builder lbBuilder(RestClientBuilderConfigurer c) { return c.configure(RestClient.builder()); }

@Bean
CustomersClient customersClient(@LoadBalanced RestClient.Builder b) {
    RestClient rc = b.baseUrl("http://customers-service").build();   // K8s: http://customers-service
    return HttpServiceProxyFactory.builderFor(RestClientAdapter.create(rc)).build()
            .createClient(CustomersClient.class);
}

// --- Resilience4j
@CircuitBreaker(name = "customers", fallbackMethod = "fallback")
@Retry(name = "customers")
@Bulkhead(name = "customers")
public boolean isActive(UUID id) { return customersClient.getCustomer(id).active(); }
private boolean fallback(UUID id, Throwable t) { return true; }

// --- Gateway (WebFlux) route in Java
@Bean RouteLocator routes(RouteLocatorBuilder b) {
    return b.routes().route("orders", r -> r.path("/api/orders/**")
            .filters(f -> f.circuitBreaker(c -> c.setName("orders").setFallbackUri("forward:/fallback/orders")))
            .uri("lb://orders-service")).build();
}

// --- Spring Cloud Stream
@Bean Consumer<PaymentCompleted> paymentEvents(OrderService s) { return e -> s.markPaid(e.orderId(), e.eventId()); }
streamBridge.send("orderPlaced-out-0", MessageBuilder.withPayload(evt).setHeader(KafkaHeaders.KEY, key).build());

// --- Observation (metric + span + log correlation)
Observation.createNotStarted("orders.place", registry)
        .lowCardinalityKeyValue("channel", "web")
        .observe(() -> doWork());

// --- Outbox + idempotent consumer
@Transactional void place(...) { orders.save(order); outbox.save(OutboxMessage.of(...)); }
@Transactional void on(PaymentCompleted e) { if (!processed.tryInsert(e.eventId(), "PaymentCompleted")) return; ... }
```

```yaml
spring:
  application.name: orders-service
  config.import: "optional:configserver:http://config-server:8888"
  cloud:
    function.definition: paymentEvents
    stream.bindings.paymentEvents-in-0: { destination: payments.events, group: orders-service }
server.shutdown: graceful
management:
  endpoints.web.exposure.include: health,info,prometheus
  endpoint.health.probes.enabled: true
  tracing.sampling.probability: 0.1
resilience4j.circuitbreaker.instances.customers:
  sliding-window-size: 20
  failure-rate-threshold: 50
  wait-duration-in-open-state: 10s
```

| Task | Tool |
|---|---|
| Find instances outside Kubernetes | Eureka server + `spring-cloud-starter-netflix-eureka-client` |
| Find instances on Kubernetes | Service DNS name (`http://customers-service`) |
| Client-side load balancing | `@LoadBalanced RestClient.Builder`, `lb://` URIs in the gateway |
| Declarative HTTP client | `@HttpExchange` interface + `HttpServiceProxyFactory` / `@ImportHttpServices` |
| Edge routing, auth, rate limiting | Spring Cloud Gateway (Server WebFlux or Server MVC) |
| Central config (non-K8s) | Config Server (`@EnableConfigServer`) + `spring.config.import=configserver:` |
| Config on Kubernetes | ConfigMap env vars, `configtree:` for Secrets |
| Stop calling a broken dependency | `@CircuitBreaker` + `fallbackMethod` |
| Transient failure | `@Retry` (Resilience4j) or `@Retryable` (Framework 7) |
| Limit concurrency to a dependency | `@Bulkhead` / `@ConcurrencyLimit` |
| Respect a downstream quota | `@RateLimiter` |
| Metrics | Micrometer + `micrometer-registry-prometheus`, `/actuator/prometheus` |
| Distributed tracing | `spring-boot-starter-opentelemetry` (Micrometer Tracing OTel bridge + OTLP export) |
| Logs with trace IDs | Default correlation pattern or `logging.structured.format.console=ecs` |
| Events between services | Spring Cloud Stream functional beans + `StreamBridge` |
| Reliable event publishing | Transactional outbox + relay (polling or Debezium) |
| Duplicate-safe processing | Processed-events table / idempotency keys |
| Multi-service business transaction | Saga (choreography or orchestration) with compensations |
| Kubernetes probes | `/actuator/health/liveness`, `/actuator/health/readiness` |
| Zero-downtime deploy | Graceful shutdown + preStop + rolling update `maxUnavailable: 0` |
| API compatibility between teams | Spring Cloud Contract or Pact |

---

## 17. Official references

- [Spring Cloud project page](https://spring.io/projects/spring-cloud)
- [Spring Cloud Commons (LoadBalancer, `@LoadBalanced`)](https://docs.spring.io/spring-cloud-commons/reference/)
- [Spring Cloud Netflix (Eureka)](https://docs.spring.io/spring-cloud-netflix/reference/)
- [Spring Cloud Gateway reference](https://docs.spring.io/spring-cloud-gateway/reference/)
- [Spring Cloud Config reference](https://docs.spring.io/spring-cloud-config/reference/)
- [Spring Cloud Circuit Breaker reference](https://docs.spring.io/spring-cloud-circuitbreaker/reference/)
- [Spring Cloud OpenFeign reference](https://docs.spring.io/spring-cloud-openfeign/reference/)
- [Spring Cloud Stream reference](https://docs.spring.io/spring-cloud-stream/reference/)
- [Spring Cloud Kubernetes reference](https://docs.spring.io/spring-cloud-kubernetes/reference/)
- [Spring Cloud Contract reference](https://docs.spring.io/spring-cloud-contract/reference/)
- [Spring Framework: HTTP interface clients](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)
- [Spring Boot reference: Actuator and observability](https://docs.spring.io/spring-boot/reference/actuator/index.html)
- [Spring Boot how-to: Deploying to the Cloud (Kubernetes)](https://docs.spring.io/spring-boot/how-to/deployment/cloud.html)
- [Resilience4j documentation](https://resilience4j.readme.io/docs)
- [Micrometer documentation](https://docs.micrometer.io/micrometer/reference/)
- [Micrometer Tracing documentation](https://docs.micrometer.io/tracing/reference/)
- [OpenTelemetry Java documentation](https://opentelemetry.io/docs/languages/java/)
- [Kubernetes: configure liveness, readiness and startup probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
