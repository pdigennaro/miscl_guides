# Spring Web and Spring Security

Spring MVC is Spring's servlet-based web framework: you write annotated controller classes, and it handles routing, argument binding, validation, JSON conversion and error responses. Spring Security is the filter-based framework that authenticates requests and decides what each caller may do.
This guide builds the HTTP API of the **orders service** (`com.example.orders`): REST controllers, validation, RFC 9457 `ProblemDetail` errors, content negotiation, API versioning, CORS, filters, calling other services with `RestClient` and HTTP interfaces, OpenAPI documentation and web-layer tests. A short section covers WebFlux and when virtual threads make it unnecessary. The second half secures the API: the security filter chain, `SecurityFilterChain` configuration, users and password encoding, JWT with an OAuth2 resource server, OAuth2 login, method security, CSRF and testing.

Versions are a snapshot as of December 2026: Java 25, Spring Boot 4.x, Spring Framework 7.x, Spring Security 7.x. The container, Boot auto-configuration and testing basics are in [Spring Core and Boot](05-spring-core-and-boot.md); persistence behind the controllers is in [Spring Data and messaging](07-spring-data-and-messaging.md); gateways, resilience and service-to-service concerns are in [Microservices with Spring Cloud](09-microservices-spring-cloud.md).

## Table of Contents

1. [The web stack: Spring MVC, WebFlux and virtual threads](#1-the-web-stack-spring-mvc-webflux-and-virtual-threads)
2. [REST controllers](#2-rest-controllers)
3. [Request and response mapping in detail](#3-request-and-response-mapping-in-detail)
4. [Validation](#4-validation)
5. [Error handling with ProblemDetail](#5-error-handling-with-problemdetail)
6. [JSON and content negotiation](#6-json-and-content-negotiation)
7. [API versioning](#7-api-versioning)
8. [CORS](#8-cors)
9. [Filters, interceptors and other MVC hooks](#9-filters-interceptors-and-other-mvc-hooks)
10. [Calling other services: RestClient](#10-calling-other-services-restclient)
11. [HTTP interfaces: declarative clients](#11-http-interfaces-declarative-clients)
12. [OpenAPI documentation with springdoc](#12-openapi-documentation-with-springdoc)
13. [WebFlux and Reactor in brief](#13-webflux-and-reactor-in-brief)
14. [Testing the web layer](#14-testing-the-web-layer)
15. [Spring Security architecture: the filter chain](#15-spring-security-architecture-the-filter-chain)
16. [Configuring SecurityFilterChain](#16-configuring-securityfilterchain)
17. [Authentication with users and passwords](#17-authentication-with-users-and-passwords)
18. [JWT and the OAuth2 resource server](#18-jwt-and-the-oauth2-resource-server)
19. [OAuth2 login and OAuth2 client](#19-oauth2-login-and-oauth2-client)
20. [Method security](#20-method-security)
21. [CSRF, CORS, sessions and security headers](#21-csrf-cors-sessions-and-security-headers)
22. [Testing security](#22-testing-security)
23. [Legacy you will still see](#23-legacy-you-will-still-see)
24. [Common pitfalls](#24-common-pitfalls)
25. [Cheat sheet](#25-cheat-sheet)
26. [Official references](#26-official-references)

---

## 1. The web stack: Spring MVC, WebFlux and virtual threads

Spring offers two web stacks with nearly the same annotation model:

| | Spring MVC | Spring WebFlux |
|---|---|---|
| Foundation | Servlet API (Tomcat, Jetty) | Reactive Streams (Reactor Netty by default) |
| Programming model | Blocking, one thread per request | Non-blocking, `Mono` / `Flux` return types |
| Concurrency | Thread pool, or **virtual threads** with `spring.threads.virtual.enabled=true` | Small event-loop thread pool |
| Data access | JDBC, JPA, any blocking client | Needs reactive drivers (R2DBC, reactive Mongo/Redis) end to end |
| Debugging and stack traces | Straightforward | Harder: async stack traces, operator chains |
| Streaming (SSE, WebSocket, backpressure) | Supported (SSE, `StreamingResponseBody`, WebSocket) | First-class, with backpressure |
| Starter (Boot 4) | `spring-boot-starter-webmvc` | `spring-boot-starter-webflux` |

### Which to choose

| Situation | Choose |
|---|---|
| Typical CRUD/business API with a relational database | **Spring MVC + virtual threads** |
| Team unfamiliar with reactive programming | Spring MVC |
| Gateway or proxy fanning out to many slow upstreams, streaming with backpressure | WebFlux (Spring Cloud Gateway is built on it) |
| Already reactive end to end (R2DBC, reactive Kafka) | WebFlux |
| Need to call many services in parallel from MVC | MVC + virtual threads + `StructuredTaskScope` (preview in Java 25) or `CompletableFuture`, see [Concurrency](02-concurrency-and-jvm.md) |

Before Java 21, WebFlux was the main way to serve tens of thousands of concurrent, mostly-waiting requests without thousands of platform threads. Virtual threads give blocking code the same scalability for I/O-bound work, so for new services MVC is the default and WebFlux is the specialised choice. Section 13 covers WebFlux briefly.

The rest of this guide uses Spring MVC.

```properties
# application.properties
spring.threads.virtual.enabled=true
```

With virtual threads on, the limit on concurrent work moves to downstream resources (database pool, rate limits of other services). Size those deliberately.

---

## 2. REST controllers

### The DTOs

Keep the web contract separate from the domain and persistence model. Records are ideal DTOs: immutable, concise, and Jackson binds them through their canonical constructor.

```java
package com.example.orders.web;

public record CreateOrderRequest(
        @NotNull UUID customerId,
        @NotEmpty @Size(max = 100) List<@Valid Item> items) {

    public record Item(
            @NotBlank String sku,
            @Positive int quantity,
            @NotNull @PositiveOrZero BigDecimal unitPrice) { }
}
```

```java
package com.example.orders.web;

public record OrderResponse(
        UUID id,
        UUID customerId,
        OrderStatus status,
        List<OrderItemResponse> items,
        BigDecimal total,
        Instant createdAt) {

    public record OrderItemResponse(String sku, int quantity, BigDecimal unitPrice) { }

    public static OrderResponse from(Order order) {
        return new OrderResponse(
                order.id(), order.customerId(), order.status(),
                order.items().stream()
                        .map(i -> new OrderItemResponse(i.sku(), i.quantity(), i.unitPrice()))
                        .toList(),
                order.total(), order.createdAt());
    }
}
```

For larger mappings, MapStruct generates this code; see [Testing, logging and libraries](04-testing-logging-libraries.md).

### The controller

```java
package com.example.orders.web;

@RestController                       // @Controller + @ResponseBody on every method
@RequestMapping("/api/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @GetMapping("/{id}")
    public OrderResponse get(@PathVariable UUID id) {
        return OrderResponse.from(orderService.get(id));   // throws OrderNotFoundException -> 404 (section 5)
    }

    @GetMapping
    public Page<OrderResponse> list(
            @RequestParam(required = false) OrderStatus status,
            @PageableDefault(size = 20, sort = "createdAt", direction = Sort.Direction.DESC) Pageable pageable) {
        return orderService.find(status, pageable).map(OrderResponse::from);
    }

    @PostMapping
    public ResponseEntity<OrderResponse> create(@Valid @RequestBody CreateOrderRequest request,
                                                UriComponentsBuilder uriBuilder) {
        Order order = orderService.place(request);
        URI location = uriBuilder.path("/api/orders/{id}").buildAndExpand(order.id()).toUri();
        return ResponseEntity.created(location).body(OrderResponse.from(order));   // 201 + Location
    }

    @PostMapping("/{id}/cancel")
    public OrderResponse cancel(@PathVariable UUID id) {
        return OrderResponse.from(orderService.cancel(id));
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable UUID id) {
        orderService.delete(id);
    }
}
```

What happens on `POST /api/orders`:

1. `DispatcherServlet` receives the request (after the servlet filters, including Spring Security's).
2. Handler mapping finds `create` from `@PostMapping` + the class-level `@RequestMapping`.
3. Argument resolvers build the parameters: `@RequestBody` is read by an `HttpMessageConverter` (Jackson) into `CreateOrderRequest`; `@Valid` triggers validation.
4. The method runs.
5. The return value is written by a message converter chosen through content negotiation (section 6).
6. Exceptions anywhere in steps 2 to 5 go to the exception resolvers (`@ExceptionHandler`, `@RestControllerAdvice`, section 5).

### Returning `Page` directly

Serialising Spring Data's `PageImpl` directly produces a JSON shape that is not guaranteed stable, and Spring Data logs a warning. Either map to your own page DTO or enable the stable `PagedModel` representation:

```java
@SpringBootApplication
@EnableSpringDataWebSupport(pageSerializationMode = EnableSpringDataWebSupport.PageSerializationMode.VIA_DTO)
public class OrdersApplication { /* ... */ }
```

Or define your own:

```java
public record PageResponse<T>(List<T> content, int page, int size, long totalElements, int totalPages) {
    public static <T> PageResponse<T> of(Page<T> page) {
        return new PageResponse<>(page.getContent(), page.getNumber(), page.getSize(),
                page.getTotalElements(), page.getTotalPages());
    }
}
```

Paging and repositories are covered in [Spring Data](07-spring-data-and-messaging.md).

### Keep controllers thin

A controller translates HTTP into a service call and back: bind and validate input, call one service method, map the result, choose the status. No transactions, no business rules, no repository calls. That keeps business logic testable without HTTP and keeps `@Transactional` boundaries in the service layer.

---

## 3. Request and response mapping in detail

### Mapping annotations

| Annotation | Maps |
|---|---|
| `@RequestMapping(path, method, params, headers, consumes, produces)` | Generic; use on the class for the base path |
| `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping` | Shortcuts for one HTTP method |
| `consumes = MediaType.APPLICATION_JSON_VALUE` | Only requests with that `Content-Type` (else 415) |
| `produces = MediaType.APPLICATION_JSON_VALUE` | Only if the client accepts that type (else 406) |
| `version = "1.1"` (Framework 7) | API version (section 7) |

Path patterns use `PathPatternParser`: `/orders/{id}`, `/files/{*path}` (captures the rest), `/orders/{id:[0-9a-f-]+}` (regex). Trailing slash matching is off since Framework 6: `/api/orders/` does not match `/api/orders`.

### Method arguments

| Argument | Binds |
|---|---|
| `@PathVariable UUID id` | URI template variable, converted to the type |
| `@RequestParam int page`, `@RequestParam(defaultValue = "20") int size` | Query/form parameter |
| `@RequestParam Optional<String> q` / `required = false` | Optional parameter |
| `@RequestParam Map<String, String> all` | All parameters |
| `@RequestHeader("X-Request-Id") String requestId` | Header |
| `@CookieValue("session") String session` | Cookie |
| `@RequestBody CreateOrderRequest body` | Body through a message converter |
| `@ModelAttribute OrderFilter filter` (or no annotation on a non-simple type) | Query parameters bound into an object (records work) |
| `@AuthenticationPrincipal Jwt jwt` | Current principal (Spring Security) |
| `Pageable`, `Sort` | Spring Data paging parameters (`?page=0&size=20&sort=createdAt,desc`) |
| `HttpServletRequest`, `HttpServletResponse`, `Locale`, `Principal` | Servlet/request infrastructure |
| `UriComponentsBuilder` | Builder pre-filled with the current request's base URL |
| `@RequestPart MultipartFile file` | Multipart upload |

Binding several query parameters into a record keeps signatures short:

```java
public record OrderFilter(OrderStatus status, UUID customerId, LocalDate from, LocalDate to) { }

@GetMapping("/search")
public List<OrderResponse> search(OrderFilter filter) {   // ?status=PAID&from=2026-01-01
    return orderService.search(filter).stream().map(OrderResponse::from).toList();
}
```

### Return values

| Return type | Result |
|---|---|
| A DTO / `List` / record | Body, status 200 (or `@ResponseStatus`) |
| `ResponseEntity<T>` | Full control: status, headers, body |
| `void` + `@ResponseStatus(NO_CONTENT)` | Empty response |
| `ProblemDetail` | RFC 9457 error body (section 5) |
| `ResponseEntity<Resource>` / `StreamingResponseBody` | File download / streamed body |
| `SseEmitter` | Server-sent events |
| `CompletableFuture<T>` / `DeferredResult<T>` | Async: frees the servlet thread (less relevant with virtual threads) |

```java
@GetMapping("/{id}/invoice")
public ResponseEntity<byte[]> invoice(@PathVariable UUID id) {
    byte[] pdf = invoiceService.render(id);
    return ResponseEntity.ok()
            .contentType(MediaType.APPLICATION_PDF)
            .header(HttpHeaders.CONTENT_DISPOSITION,
                    ContentDisposition.attachment().filename("invoice-" + id + ".pdf").build().toString())
            .body(pdf);
}
```

### Conditional requests and caching

```java
@GetMapping("/{id}")
public ResponseEntity<OrderResponse> get(@PathVariable UUID id, WebRequest request) {
    Order order = orderService.get(id);
    String etag = "\"" + order.version() + "\"";
    if (request.checkNotModified(etag)) {
        return null;   // Spring has already set 304 Not Modified
    }
    return ResponseEntity.ok().eTag(etag).cacheControl(CacheControl.noCache()).body(OrderResponse.from(order));
}
```

For optimistic concurrency on updates, require `If-Match` and compare with the entity version; return 412 when it does not match.

### Choosing status codes

| Situation | Status |
|---|---|
| Read OK | 200 |
| Created | 201 + `Location` |
| Accepted for async processing | 202 |
| Success, no body | 204 |
| Malformed JSON, validation error | 400 |
| Not authenticated | 401 (Spring Security) |
| Authenticated but not allowed | 403 (Spring Security) |
| Resource does not exist | 404 |
| Wrong HTTP method | 405 (automatic) |
| Unsupported `Accept` / `Content-Type` | 406 / 415 (automatic) |
| State conflict (cancelling a shipped order), duplicate | 409 |
| Precondition failed (`If-Match`) | 412 |
| Business rule violation on valid input | 422 |
| Rate limited | 429 |
| Unexpected server error | 500 |
| Downstream unavailable | 503 / 502 / 504 |

---

## 4. Validation

Jakarta Bean Validation (Hibernate Validator) checks constraints declared on DTOs and method parameters. Add `spring-boot-starter-validation`; the web starter does not include it.

### Body validation

`@Valid` on a `@RequestBody` validates the object, including nested objects marked `@Valid` and container elements (`List<@Valid Item>`):

```java
@PostMapping
public ResponseEntity<OrderResponse> create(@Valid @RequestBody CreateOrderRequest request, UriComponentsBuilder b) { /* ... */ }
```

Failure throws `MethodArgumentNotValidException`, which Spring turns into a 400 response.

### Parameter validation

Since Framework 6.1, MVC applies **built-in method validation** when constraints appear directly on controller method parameters; no `@Validated` on the class is needed:

```java
@GetMapping("/{id}/items")
public List<OrderItemResponse> items(@PathVariable UUID id,
                                     @RequestParam @Min(1) @Max(100) int limit) { /* ... */ }
```

Failure throws `HandlerMethodValidationException` (400).

### Common constraints

| Constraint | Checks |
|---|---|
| `@NotNull`, `@NotEmpty`, `@NotBlank` | Not null; not null and not empty (collections, strings); not blank (strings) |
| `@Size(min, max)` | String length, collection size |
| `@Min`, `@Max`, `@Positive`, `@PositiveOrZero`, `@DecimalMin` | Numbers |
| `@Digits(integer = 10, fraction = 2)` | Decimal precision |
| `@Email`, `@Pattern(regexp = ...)` | Formats |
| `@Past`, `@Future`, `@PastOrPresent` | `java.time` values |
| `@Valid` | Cascade into nested object / elements |

### Custom constraints

```java
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = MaxOrderTotalValidator.class)
public @interface MaxOrderTotal {
    String message() default "order total must not exceed {value}";
    long value();
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class MaxOrderTotalValidator implements ConstraintValidator<MaxOrderTotal, CreateOrderRequest> {
    private BigDecimal max;

    @Override
    public void initialize(MaxOrderTotal annotation) { this.max = BigDecimal.valueOf(annotation.value()); }

    @Override
    public boolean isValid(CreateOrderRequest request, ConstraintValidatorContext ctx) {
        if (request == null || request.items() == null) return true;   // leave nulls to @NotNull
        BigDecimal total = request.items().stream()
                .map(i -> i.unitPrice().multiply(BigDecimal.valueOf(i.quantity())))
                .reduce(BigDecimal.ZERO, BigDecimal::add);
        return total.compareTo(max) <= 0;
    }
}

@MaxOrderTotal(50_000)
public record CreateOrderRequest(/* ... */) { }
```

Validators are Spring beans, so they can have injected dependencies. Keep them to input checks; rules that need the database or the current state (stock available, customer not blocked) belong in the service and should return 409/422 through a domain exception.

### Validation in the service layer

`@Validated` on a Spring bean enables method validation through a proxy for any bean, not only controllers:

```java
@Service
@Validated
public class OrderService {
    public Order place(@Valid CreateOrderRequest request) { /* ... */ }
}
```

Failure throws `ConstraintViolationException`; map it in your exception handler (section 5) if the service is called from places other than the controller.

### Validation groups

Groups let one DTO have different rules for create and update. They add complexity quickly; separate request records (`CreateOrderRequest`, `UpdateOrderRequest`) are usually clearer.

---

## 5. Error handling with ProblemDetail

RFC 9457 (which obsoletes RFC 7807) defines a standard JSON error format, `application/problem+json`:

```json
{
  "type": "https://api.example.com/problems/order-not-found",
  "title": "Order not found",
  "status": 404,
  "detail": "Order 6f1c... does not exist",
  "instance": "/api/orders/6f1c...",
  "orderId": "6f1c..."
}
```

Spring represents it with `ProblemDetail`. Use it for every error your API returns so clients handle one shape.

### Turn it on for Spring's own exceptions

```properties
spring.mvc.problemdetails.enabled=true
```

With this, Boot registers a `ResponseEntityExceptionHandler` that renders all standard Spring MVC exceptions (400 for unreadable JSON and validation errors, 404 for no handler, 405, 406, 415...) as `ProblemDetail`. If you declare your own `@RestControllerAdvice` that extends `ResponseEntityExceptionHandler` (below), you do not need the property.

### Domain exceptions

Option 1: let the exception carry its own response. `ErrorResponseException` (or any exception implementing `ErrorResponse`) is rendered as a `ProblemDetail` automatically:

```java
public class OrderNotFoundException extends ErrorResponseException {
    public OrderNotFoundException(UUID id) {
        super(HttpStatus.NOT_FOUND, asProblem(id), null);
    }

    private static ProblemDetail asProblem(UUID id) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, "Order " + id + " does not exist");
        pd.setTitle("Order not found");
        pd.setType(URI.create("https://api.example.com/problems/order-not-found"));
        pd.setProperty("orderId", id);
        return pd;
    }
}
```

This couples the domain to Spring Web, which some teams avoid. Option 2 keeps exceptions plain and maps them centrally.

### A global `@RestControllerAdvice`

```java
package com.example.orders.web;

@RestControllerAdvice
public class ApiExceptionHandler extends ResponseEntityExceptionHandler {

    private static final URI BASE = URI.create("https://api.example.com/problems/");

    // Plain domain exceptions mapped to problems
    @ExceptionHandler(OrderNotFoundException.class)
    ProblemDetail notFound(OrderNotFoundException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        pd.setTitle("Order not found");
        pd.setType(BASE.resolve("order-not-found"));
        return pd;
    }

    @ExceptionHandler(IllegalOrderStateException.class)
    ProblemDetail conflict(IllegalOrderStateException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, ex.getMessage());
        pd.setTitle("Invalid order state");
        pd.setType(BASE.resolve("invalid-order-state"));
        pd.setProperty("currentStatus", ex.currentStatus());
        return pd;
    }

    // Customise how Spring's validation errors look: add a field -> messages map
    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException ex, HttpHeaders headers, HttpStatusCode status, WebRequest request) {

        ProblemDetail pd = ex.getBody();   // already a ProblemDetail with status 400
        pd.setTitle("Validation failed");
        pd.setType(BASE.resolve("validation"));
        Map<String, List<String>> errors = ex.getBindingResult().getFieldErrors().stream()
                .collect(Collectors.groupingBy(FieldError::getField,
                        Collectors.mapping(FieldError::getDefaultMessage, Collectors.toList())));
        pd.setProperty("errors", errors);
        return handleExceptionInternal(ex, pd, headers, status, request);
    }

    // Constraint violations from @Validated services
    @ExceptionHandler(ConstraintViolationException.class)
    ProblemDetail constraintViolation(ConstraintViolationException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Validation failed");
        pd.setProperty("errors", ex.getConstraintViolations().stream()
                .map(v -> v.getPropertyPath() + ": " + v.getMessage()).toList());
        return pd;
    }

    // Last resort: log it, never leak internals to the client
    @ExceptionHandler(Exception.class)
    ProblemDetail unexpected(Exception ex) {
        log.error("Unhandled error", ex);
        return ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR, "Unexpected error");
    }

    private static final Logger log = LoggerFactory.getLogger(ApiExceptionHandler.class);
}
```

`instance` is filled with the request path automatically when you return a `ProblemDetail` from a handler. You can override `handleHandlerMethodValidation` the same way for parameter validation errors.

Be careful with the catch-all `Exception` handler: it would also catch Spring Security's `AccessDeniedException` if thrown from a method-security proxy inside the controller call, turning a 403 into a 500. Either add a specific handler that rethrows `AccessDeniedException`/`AuthenticationException`, or leave the catch-all out and rely on Boot's default error handling for unknown errors.

### Error messages and i18n

`ProblemDetail` titles and details for Spring's exceptions can be customised through a `MessageSource` using codes like `problemDetail.title.org.springframework.web.bind.MethodArgumentNotValidException`. Validation messages come from `ValidationMessages.properties` or the constraint's `message`.

### What Boot does for everything else

Errors outside MVC handlers (in filters, 404 for unmapped static paths) go to Boot's `/error` endpoint (`BasicErrorController`). Control what it exposes:

```properties
server.error.include-message=never
server.error.include-stacktrace=never
server.error.include-binding-errors=never
```

---

## 6. JSON and content negotiation

### Message converters

`HttpMessageConverter`s read request bodies and write responses. Boot registers them from the classpath; the important one is the Jackson JSON converter. In Boot 4 it uses **Jackson 3** (`tools.jackson.databind.json.JsonMapper`); Jackson annotations such as `@JsonProperty` and `@JsonIgnore` keep their `com.fasterxml.jackson.annotation` package. Jackson itself is covered in [Testing, logging and libraries](04-testing-logging-libraries.md).

Common settings through properties:

```yaml
spring:
  jackson:
    default-property-inclusion: non_null       # omit null fields
    serialization:
      indent-output: false
    deserialization:
      fail-on-unknown-properties: false        # tolerant reader: ignore unknown fields
```

Jackson 3 changed several defaults compared with Jackson 2: properties without `@JsonPropertyOrder` are sorted alphabetically, enums are written and read with `toString()`, a missing value for a primitive creator parameter fails, trailing tokens fail, and dates are written as ISO-8601 strings rather than timestamps (Boot already did that with Jackson 2). `java.time`, `Optional` and parameter-name support are built in. If you upgrade from Boot 3 and clients depend on the exact JSON shape, compare responses before and after, or set `spring.jackson.use-jackson2-defaults=true` to keep the defaults Boot used with Jackson 2. For anything properties cannot express, use a `JsonMapperBuilderCustomizer` bean (see [Spring Core and Boot](05-spring-core-and-boot.md#15-how-auto-configuration-works)).

Money: serialise `BigDecimal` as a string or keep it a JSON number, but never use `double` for amounts. Times: use `Instant` (UTC) on the wire, `OffsetDateTime` when the offset matters.

### Content negotiation

The response format is chosen from the request's `Accept` header and what the handler `produces`:

```java
@GetMapping(value = "/{id}", produces = {MediaType.APPLICATION_JSON_VALUE, MediaType.APPLICATION_XML_VALUE})
public OrderResponse get(@PathVariable UUID id) { /* ... */ }
```

- `Accept: application/json` -> JSON; `Accept: application/xml` -> XML, if `jackson-dataformat-xml` is on the classpath.
- No acceptable type -> 406 Not Acceptable.
- Request `Content-Type` not readable by any converter -> 415 Unsupported Media Type.

Spring no longer negotiates on path extensions (`/orders/1.json`). A query parameter strategy can be enabled, though headers are the standard:

```properties
spring.mvc.contentnegotiation.favor-parameter=true     # ?format=json
```

### CSV or other custom formats

Write a converter for your media type and register it as a bean; Boot adds `HttpMessageConverter` beans to the MVC converter list.

```java
@Component
class OrdersCsvConverter extends AbstractHttpMessageConverter<List<OrderResponse>> {

    OrdersCsvConverter() { super(new MediaType("text", "csv")); }

    @Override
    protected boolean supports(Class<?> clazz) { return List.class.isAssignableFrom(clazz); }

    @Override
    protected List<OrderResponse> readInternal(Class<? extends List<OrderResponse>> clazz, HttpInputMessage in) {
        throw new HttpMessageNotReadableException("CSV input not supported", in);
    }

    @Override
    protected void writeInternal(List<OrderResponse> orders, HttpOutputMessage out) throws IOException {
        try (var writer = new OutputStreamWriter(out.getBody(), StandardCharsets.UTF_8)) {
            writer.write("id,status,total\n");
            for (OrderResponse o : orders) {
                writer.write(o.id() + "," + o.status() + "," + o.total() + "\n");
            }
        }
    }
}
```

Because of generic type erasure, `supports(List.class)` matches every list; narrow it with `produces = "text/csv"` on the handler, or extend `AbstractGenericHttpMessageConverter` to inspect the full generic type.

### Jackson views vs dedicated DTOs

Jackson `@JsonView` and conditional serialisation can tailor one class for several responses, but separate response records are easier to read, test and document. Use views only when the duplication would be large.

---

## 7. API versioning

Spring Framework 7 added first-class API versioning to Spring MVC and WebFlux. You pick **where** the version comes from (header, query parameter, media type parameter or path segment), and mappings declare which version they handle.

```java
@RestController
@RequestMapping("/api/orders")
class OrderController {

    @GetMapping(path = "/{id}", version = "1.0")
    OrderResponseV1 getV1(@PathVariable UUID id) { /* old shape */ }

    @GetMapping(path = "/{id}", version = "1.1+")   // 1.1 and later, until a newer mapping overrides it
    OrderResponse get(@PathVariable UUID id) { /* current shape */ }
}
```

Configure the strategy, either with Boot properties or with `WebMvcConfigurer`:

```properties
# One of: use.header, use.query-parameter, use.media-type-parameter, use.path-segment
spring.mvc.apiversion.use.header=API-Version
spring.mvc.apiversion.default=1.0
# Also available: spring.mvc.apiversion.supported, .required, .detect-supported
```

```java
@Configuration
class ApiVersionConfig implements WebMvcConfigurer {
    @Override
    public void configureApiVersioning(ApiVersionConfigurer configurer) {
        configurer.useRequestHeader("API-Version")
                  .addSupportedVersions("1.0", "1.1")
                  .setDefaultVersion("1.0");
    }
}
```

Requests with an unsupported version get a 400 (`InvalidApiVersionException`), and so do requests without a version unless you set a default or make it optional (`setVersionRequired(false)`). By default, supported versions are detected from the mappings (`detectSupportedVersions(false)` turns that off). Deprecated versions can be advertised with `Deprecation`/`Sunset`/`Link` headers through `StandardApiVersionDeprecationHandler` (`setDeprecationHandler(...)`). Other strategies on the configurer are `useQueryParam(...)`, `useMediaTypeParameter(...)` and `usePathSegment(index)`. `RestClient` and the test clients can send a version too (`apiVersionInserter(...)` / `defaultApiVersion(...)` on the builder, `.apiVersion("1.1")` on the request).

| Strategy | Example | Notes |
|---|---|---|
| Path segment | `/api/v1/orders` | Most visible, cache-friendly; URLs change per version |
| Header | `API-Version: 1.1` | Clean URLs; easy for clients that set headers |
| Media type parameter | `Accept: application/json;version=1.1` | Most "RESTful"; awkward for browsers and tools |
| Query parameter | `?version=1.1` | Easy to try; pollutes cache keys |

Without Framework 7, the traditional approach is a path prefix (`/api/v1/...`) with separate controllers or mappings per version. Whatever you choose, prefer **additive, backward-compatible changes** (new optional fields, new endpoints) and version only for breaking changes.

---

## 8. CORS

Browsers block JavaScript from one origin (`https://shop.example.com`) calling another (`https://api.example.com`) unless the server allows it with CORS headers. CORS is a browser mechanism: it does not protect your API from non-browser clients, and server-to-server calls ignore it.

Per controller:

```java
@CrossOrigin(origins = "https://shop.example.com", maxAge = 3600)
@RestController
@RequestMapping("/api/orders")
class OrderController { /* ... */ }
```

Globally, which is usually better:

```java
@Configuration
class WebConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("https://shop.example.com")
                .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE")
                .allowedHeaders("Authorization", "Content-Type", "API-Version")
                .exposedHeaders("Location")
                .allowCredentials(true)
                .maxAge(3600);
    }
}
```

With Spring Security, CORS must be handled **before** authentication, because the browser's preflight `OPTIONS` request carries no credentials. Enable `http.cors(...)` and provide a `CorsConfigurationSource`; see section 21. If Security is on the classpath, configure CORS there rather than only in MVC.

Rules: never combine `allowedOrigins("*")` with `allowCredentials(true)` (Spring rejects it); use `allowedOriginPatterns("https://*.example.com")` for wildcards; keep origin lists in configuration properties, not code.

---

## 9. Filters, interceptors and other MVC hooks

Places to put request-wide logic:

| Hook | Runs | Sees | Use for |
|---|---|---|---|
| Servlet `Filter` (`OncePerRequestFilter`) | Before `DispatcherServlet`, for every request | Raw request/response | Correlation ids, logging, compression, security (Spring Security is a filter) |
| `HandlerInterceptor` | Inside MVC, around the chosen handler | The handler method | Per-handler checks, timing, auditing |
| `@ControllerAdvice` (`@ExceptionHandler`, `@InitBinder`, `@ModelAttribute`) | Around controller methods | Exceptions, binders | Error mapping, binding rules |
| `RequestBodyAdvice` / `ResponseBodyAdvice` | Around body conversion | Body objects | Envelopes, signing (rarely needed) |

### A correlation id filter

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
class RequestIdFilter extends OncePerRequestFilter {

    private static final String HEADER = "X-Request-Id";

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        String requestId = Optional.ofNullable(request.getHeader(HEADER))
                .orElseGet(() -> UUID.randomUUID().toString());
        MDC.put("requestId", requestId);           // appears in every log line, see the logging guide
        response.setHeader(HEADER, requestId);
        try {
            chain.doFilter(request, response);
        } finally {
            MDC.remove("requestId");
        }
    }
}
```

A `Filter` declared as a `@Component` is registered for all URLs automatically. To restrict URLs or set the order explicitly, register it with a `FilterRegistrationBean` instead (and do not annotate it with `@Component`, or it is registered twice). With distributed tracing on, Micrometer Tracing already puts `traceId`/`spanId` in the MDC; see [Microservices](09-microservices-spring-cloud.md).

### An interceptor

```java
class SlowRequestInterceptor implements HandlerInterceptor {
    private static final Logger log = LoggerFactory.getLogger(SlowRequestInterceptor.class);

    @Override
    public boolean preHandle(HttpServletRequest req, HttpServletResponse res, Object handler) {
        req.setAttribute("start", System.nanoTime());
        return true;   // false would stop processing
    }

    @Override
    public void afterCompletion(HttpServletRequest req, HttpServletResponse res, Object handler, Exception ex) {
        long ms = (System.nanoTime() - (long) req.getAttribute("start")) / 1_000_000;
        if (ms > 500 && handler instanceof HandlerMethod hm) {
            log.warn("Slow handler {} took {} ms", hm.getMethod().getName(), ms);
        }
    }
}

@Configuration
class InterceptorConfig implements WebMvcConfigurer {
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new SlowRequestInterceptor()).addPathPatterns("/api/**");
    }
}
```

For timing and metrics specifically, Actuator already records `http.server.requests`; you rarely need to write this.

### `WebMvcConfigurer` vs `@EnableWebMvc`

Implement `WebMvcConfigurer` to add to Boot's MVC configuration (interceptors, CORS, formatters, converters, versioning). Do **not** add `@EnableWebMvc` in a Boot app: it switches off Boot's MVC auto-configuration entirely (Jackson setup, static resources, error handling defaults).

---

## 10. Calling other services: RestClient

`RestClient` (Framework 6.1+) is the synchronous HTTP client with a fluent API. It replaces `RestTemplate` for new code and pairs naturally with virtual threads. Boot auto-configures a `RestClient.Builder` prototype bean with message converters, observability (metrics, tracing) and SSL bundle support; build from it rather than `RestClient.create()` so you get those.

```java
package com.example.orders.payment;

@Configuration(proxyBeanMethods = false)
class PaymentClientConfig {

    @Bean
    RestClient paymentRestClient(RestClient.Builder builder, PaymentProperties props) {
        var httpClient = HttpClient.newBuilder()           // java.net.http.HttpClient
                .connectTimeout(Duration.ofSeconds(2))
                .build();
        var requestFactory = new JdkClientHttpRequestFactory(httpClient);
        requestFactory.setReadTimeout(props.readTimeout());   // always set timeouts

        return builder
                .baseUrl(props.baseUrl())
                .requestFactory(requestFactory)
                .defaultHeader(HttpHeaders.ACCEPT, MediaType.APPLICATION_JSON_VALUE)
                .requestInterceptor((request, body, execution) -> {
                    request.getHeaders().set("X-Client", "orders-service");
                    return execution.execute(request, body);
                })
                .build();
    }
}
```

Boot can also set client timeouts and choose the underlying library (JDK `HttpClient`, Apache HttpClient 5, Jetty, Reactor Netty) through properties: `spring.http.clients.*` in Boot 4 (for example `spring.http.clients.connect-timeout`, `spring.http.clients.read-timeout`, `spring.http.clients.imperative.factory=jdk|http-components|jetty|reactor`); Boot 3.4/3.5 used `spring.http.client.*` (`spring.http.client.factory`), which Boot 4 deprecates.

### Making calls

```java
@Component
public class PaymentClient {

    private final RestClient rest;

    PaymentClient(RestClient paymentRestClient) {
        this.rest = paymentRestClient;
    }

    public PaymentResponse charge(UUID orderId, BigDecimal amount) {
        return rest.post()
                .uri("/payments")
                .contentType(MediaType.APPLICATION_JSON)
                .body(new PaymentRequest(orderId, amount))
                .retrieve()
                .onStatus(status -> status.value() == 402, (req, res) -> {
                    throw new PaymentDeclinedException(orderId);
                })
                .body(PaymentResponse.class);
    }

    public Optional<PaymentResponse> find(UUID paymentId) {
        ResponseEntity<PaymentResponse> response = rest.get()
                .uri("/payments/{id}", paymentId)
                .retrieve()
                .onStatus(status -> status.value() == 404, (req, res) -> { })   // do not throw on 404
                .toEntity(PaymentResponse.class);
        return response.getStatusCode().is2xxSuccessful()
                ? Optional.ofNullable(response.getBody())
                : Optional.empty();
    }

    public List<PaymentResponse> forOrder(UUID orderId) {
        return rest.get()
                .uri(uri -> uri.path("/payments").queryParam("orderId", orderId).build())
                .retrieve()
                .body(new ParameterizedTypeReference<>() { });   // generic types
    }
}
```

| Method | Returns |
|---|---|
| `.retrieve().body(T.class)` | Body; throws `RestClientResponseException` subclasses on 4xx/5xx by default |
| `.retrieve().toEntity(T.class)` | `ResponseEntity<T>` with status and headers |
| `.retrieve().toBodilessEntity()` | Status and headers only |
| `.retrieve().onStatus(predicate, handler)` | Custom error mapping |
| `.exchange((req, res) -> ...)` | Full control over the raw response; no default error handling |

Default exceptions: `HttpClientErrorException` (4xx, with subclasses such as `NotFound` and `BadRequest`) and `HttpServerErrorException` (5xx); I/O problems and timeouts throw `ResourceAccessException`. If the other service returns `application/problem+json`, `ex.getResponseBodyAs(ProblemDetail.class)` reads it.

### Resilience

Set connect and read timeouts on every client. Retries, circuit breakers and bulkheads belong in Resilience4j or Framework 7's `@Retryable` (see [Spring Core and Boot](05-spring-core-and-boot.md#13-other-core-features-worth-knowing) and [Microservices](09-microservices-spring-cloud.md)). Only retry idempotent operations, or make the operation idempotent with an idempotency key header.

### Calling services in parallel

With virtual threads, plain blocking calls on separate threads are cheap:

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<Customer> customer = executor.submit(() -> customerClient.get(order.customerId()));
    Future<List<PaymentResponse>> payments = executor.submit(() -> paymentClient.forOrder(order.id()));
    return new OrderDetails(order, customer.get(), payments.get());
}
```

`StructuredTaskScope` expresses the same thing with proper cancellation, but it is still a **preview** API in Java 25; see [Concurrency and the JVM](02-concurrency-and-jvm.md). Note that security and MDC context held in `ThreadLocal`s does not flow into new threads automatically.

---

## 11. HTTP interfaces: declarative clients

An HTTP interface is a Java interface whose annotated methods describe HTTP calls; Spring generates the implementation on top of `RestClient` (or `WebClient`). It is the Spring-native alternative to OpenFeign.

```java
package com.example.orders.payment;

@HttpExchange(url = "/payments", accept = MediaType.APPLICATION_JSON_VALUE)
public interface PaymentApi {

    @PostExchange
    PaymentResponse charge(@RequestBody PaymentRequest request);

    @GetExchange("/{id}")
    PaymentResponse get(@PathVariable UUID id);

    @GetExchange
    List<PaymentResponse> forOrder(@RequestParam UUID orderId);

    @PostExchange("/{id}/refund")
    ResponseEntity<Void> refund(@PathVariable UUID id, @RequestHeader("Idempotency-Key") String key);
}
```

### Creating the proxy manually (works since Framework 6)

```java
@Configuration(proxyBeanMethods = false)
class PaymentApiConfig {

    @Bean
    PaymentApi paymentApi(RestClient paymentRestClient) {
        var factory = HttpServiceProxyFactory
                .builderFor(RestClientAdapter.create(paymentRestClient))
                .build();
        return factory.createClient(PaymentApi.class);
    }
}
```

### HTTP service groups (Framework 7 / Boot 4)

Framework 7 adds `@ImportHttpServices`, which registers proxies as beans in named groups, and Boot 4 configures each group from properties:

```java
@Configuration(proxyBeanMethods = false)
@ImportHttpServices(group = "payments", types = PaymentApi.class)
class HttpClientsConfig { }
```

```yaml
spring:
  http:
    clients:
      connect-timeout: 1s          # defaults for every auto-configured client
    serviceclient:
      payments:                    # spring.http.serviceclient.<group>.*
        base-url: https://payments.internal.example.com
        connect-timeout: 2s
        read-timeout: 3s
```

`@ImportHttpServices` is repeatable and can scan packages instead (`basePackages = "com.example.orders.clients"`); interfaces without a `group` go into a group named `default`. Per-group properties also cover default headers, API versioning, redirects, cookie handling and SSL bundles. Customise a group's `RestClient.Builder` (interceptors, auth) with a `RestClientHttpServiceGroupConfigurer` bean (`WebClientHttpServiceGroupConfigurer` for `WebClient`-backed groups):

```java
@Bean
RestClientHttpServiceGroupConfigurer groupHeaders() {
    return groups -> groups.forEachClient((group, builder) ->
            builder.defaultHeader("X-Client", "orders-service"));
}
```

| | `RestClient` | HTTP interface |
|---|---|---|
| Style | Imperative, fluent | Declarative interface |
| Best for | One-off calls, custom error handling, streaming | A remote API with many endpoints |
| Testing | `MockRestServiceServer`, WireMock | Mock the interface in unit tests; WireMock for integration |
| Error handling | Per call (`onStatus`) | Configured on the underlying `RestClient` (`defaultStatusHandler`) |

Service discovery and load-balanced clients (`@LoadBalanced RestClient.Builder`) are covered in [Microservices](09-microservices-spring-cloud.md).

---

## 12. OpenAPI documentation with springdoc

springdoc-openapi generates an OpenAPI 3 description from your controllers at runtime and serves Swagger UI. It is a community project, not part of Spring, but it is the standard choice for Boot applications. Use the springdoc 3.x line for Boot 4 (2.x is for Boot 3).

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>3.2.1</version>   <!-- latest as of December 2026, built against Boot 4.2 -->
</dependency>
```

| URL | Content |
|---|---|
| `/v3/api-docs` | OpenAPI JSON |
| `/v3/api-docs.yaml` | OpenAPI YAML |
| `/swagger-ui.html` | Swagger UI (redirects to `/swagger-ui/index.html`) |

Without any annotations you already get paths, parameters, and request/response schemas (from records and Bean Validation constraints). Add annotations where the generated description is not enough:

```java
@Tag(name = "Orders", description = "Create and track orders")
@RestController
@RequestMapping("/api/orders")
class OrderController {

    @Operation(summary = "Get an order by id")
    @ApiResponse(responseCode = "200", description = "The order")
    @ApiResponse(responseCode = "404", description = "No such order",
            content = @Content(mediaType = "application/problem+json",
                               schema = @Schema(implementation = ProblemDetail.class)))
    @GetMapping("/{id}")
    OrderResponse get(@Parameter(description = "Order id") @PathVariable UUID id) { /* ... */ }
}

public record CreateOrderRequest(
        @Schema(description = "Customer placing the order", example = "3fa85f64-5717-4562-b3fc-2c963f66afa6")
        @NotNull UUID customerId,
        @NotEmpty List<@Valid Item> items) { /* ... */ }
```

Global metadata and a bearer-token security scheme:

```java
@Bean
OpenAPI ordersOpenApi() {
    return new OpenAPI()
            .info(new Info().title("Orders API").version("1.1"))
            .components(new Components().addSecuritySchemes("bearer",
                    new SecurityScheme().type(SecurityScheme.Type.HTTP).scheme("bearer").bearerFormat("JWT")))
            .addSecurityItem(new SecurityRequirement().addList("bearer"));
}
```

```yaml
springdoc:
  swagger-ui:
    enabled: false        # often disabled in production; keep api-docs for tooling
  paths-to-match: /api/**
```

Remember to permit `/v3/api-docs/**` and `/swagger-ui/**` in your security configuration when they are enabled.

### Code-first vs contract-first

| | Code-first (springdoc) | Contract-first (OpenAPI Generator) |
|---|---|---|
| Source of truth | Java controllers | `openapi.yaml` |
| Workflow | Write code, publish generated spec | Write spec, generate interfaces/DTOs, implement |
| Good for | Internal APIs, fast iteration | Public APIs, many consumers, API review before code |
| Risk | Spec quality drifts (missing descriptions, examples) | Generated code style; build complexity |

For contract-first, the OpenAPI Generator Maven/Gradle plugin with the `spring` generator (`interfaceOnly=true`) generates interfaces your controllers implement. For Boot 4 set `useSpringBoot4=true` (and `useJackson3=true` for Jackson 3) in `configOptions`; these options exist since OpenAPI Generator 7.16.0.

---

## 13. WebFlux and Reactor in brief

WebFlux handles requests on a few event-loop threads. Nothing may block those threads, so everything in the request path returns a `Mono<T>` (0 or 1 element) or `Flux<T>` (0 to N elements) from Project Reactor, and the framework subscribes.

```java
@RestController
@RequestMapping("/api/orders")
class ReactiveOrderController {

    private final ReactiveOrderRepository repository;   // e.g. Spring Data R2DBC
    private final WebClient paymentClient;

    ReactiveOrderController(ReactiveOrderRepository repository, WebClient.Builder builder) {
        this.repository = repository;
        this.paymentClient = builder.baseUrl("https://payments.internal").build();
    }

    @GetMapping("/{id}")
    Mono<OrderResponse> get(@PathVariable UUID id) {
        return repository.findById(id)
                .map(OrderResponse::from)
                .switchIfEmpty(Mono.error(new OrderNotFoundException(id)));
    }

    @GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    Flux<OrderResponse> stream() {
        return repository.findByStatus(OrderStatus.NEW).map(OrderResponse::from);   // server-sent events
    }

    @GetMapping("/{id}/details")
    Mono<OrderDetails> details(@PathVariable UUID id) {
        Mono<Order> order = repository.findById(id);
        Mono<PaymentResponse> payment = paymentClient.get().uri("/payments?orderId={id}", id)
                .retrieve().bodyToMono(PaymentResponse.class)
                .timeout(Duration.ofSeconds(2));
        return Mono.zip(order, payment, OrderDetails::new);   // both calls run concurrently
    }
}
```

Core operators to recognise:

| Operator | Does |
|---|---|
| `map` | Transform each element synchronously |
| `flatMap` | Transform into another `Mono`/`Flux` (async), concurrently |
| `concatMap` | Like `flatMap`, preserving order, one at a time |
| `filter`, `take`, `skip` | Select elements |
| `zip`, `zipWith` | Combine results of several publishers |
| `switchIfEmpty`, `defaultIfEmpty` | Handle empty results |
| `onErrorResume`, `onErrorMap`, `retryWhen` | Error handling |
| `timeout` | Fail if no signal in time |
| `subscribeOn`, `publishOn` | Move work to another scheduler (e.g. `Schedulers.boundedElastic()` for unavoidable blocking calls) |

Rules if you do use WebFlux:

- Never call blocking code (JDBC, `RestClient`, `Thread.sleep`, `.block()`) on an event-loop thread. BlockHound detects this in tests.
- Nothing happens until something subscribes; building a `Mono` and not returning it does nothing.
- `ThreadLocal`-based context (MDC, security context) does not follow the request automatically; Reactor's `Context` and Micrometer context propagation handle it.

`WebClient` is the reactive HTTP client and can also be used from MVC applications, but with virtual threads `RestClient` is simpler there. Testing uses `WebTestClient`. Spring Security has a reactive variant (`SecurityWebFilterChain`, `ServerHttpSecurity`, `@EnableWebFluxSecurity`) with the same concepts as sections 15 to 22.

---

## 14. Testing the web layer

Test library basics (JUnit, AssertJ, Mockito) are in [Testing, logging and libraries](04-testing-logging-libraries.md); test slices and context caching in [Spring Core and Boot](05-spring-core-and-boot.md#20-testing-overview-and-slices).

| Test | What runs | Client | Use for |
|---|---|---|---|
| `@WebMvcTest` | MVC + your controller + advice + filters + security, services mocked | `MockMvcTester` / `MockMvc` | Mappings, binding, validation, JSON, error format, security rules |
| `@SpringBootTest` (MOCK) + `@AutoConfigureMockMvc` | Full context, no real server | `MockMvcTester` | Full flow without network |
| `@SpringBootTest(RANDOM_PORT)` | Full context and a real server | `RestTestClient` (Framework 7), `WebTestClient`, or a `RestClient` | Real HTTP end to end |
| `@RestClientTest` | `RestClient.Builder` + `MockRestServiceServer` | | Your outbound clients |
| WireMock | Fake remote service over HTTP | | Outbound clients in integration tests |

### `@WebMvcTest` with `MockMvcTester`

`MockMvcTester` (Framework 6.2+) is the AssertJ-based API for MockMvc; Boot auto-configures it when AssertJ is on the classpath.

```java
@WebMvcTest(OrderController.class)
@Import(SecurityConfig.class)                   // your SecurityFilterChain, so the real rules apply
class OrderControllerTest {

    @Autowired MockMvcTester mvc;

    @MockitoBean OrderService orderService;

    @Test
    @WithMockUser                                // see section 22 for JWT-based alternatives
    void getsOrder() {
        given(orderService.get(ORDER_ID)).willReturn(sampleOrder());

        assertThat(mvc.get().uri("/api/orders/{id}", ORDER_ID))
                .hasStatusOk()
                .hasContentType(MediaType.APPLICATION_JSON)
                .bodyJson()
                .extractingPath("$.status").isEqualTo("NEW");
    }

    @Test
    @WithMockUser
    void returnsProblemWhenNotFound() {
        given(orderService.get(ORDER_ID)).willThrow(new OrderNotFoundException(ORDER_ID));

        assertThat(mvc.get().uri("/api/orders/{id}", ORDER_ID))
                .hasStatus(HttpStatus.NOT_FOUND)
                .hasContentType(MediaType.APPLICATION_PROBLEM_JSON)
                .bodyJson()
                .extractingPath("$.title").isEqualTo("Order not found");
    }

    @Test
    @WithMockUser
    void rejectsInvalidBody() {
        assertThat(mvc.post().uri("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                        { "customerId": null, "items": [] }
                        """))
                .hasStatus(HttpStatus.BAD_REQUEST)
                .bodyJson()
                .extractingPath("$.errors.items").isNotNull();
    }

    @Test
    @WithMockUser
    void createsOrder() {
        given(orderService.place(any())).willReturn(sampleOrder());

        assertThat(mvc.post().uri("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                        { "customerId": "%s",
                          "items": [ { "sku": "BOOK-1", "quantity": 2, "unitPrice": 12.50 } ] }
                        """.formatted(CUSTOMER_ID)))
                .hasStatus(HttpStatus.CREATED)
                .hasHeader(HttpHeaders.LOCATION, "http://localhost/api/orders/" + ORDER_ID);
    }
}
```

`@WebMvcTest` includes `@ControllerAdvice` classes, filters and `WebMvcConfigurer`s automatically, but not arbitrary `@Configuration` classes; import your security configuration explicitly, otherwise Boot's default security (everything authenticated, form/basic login, CSRF on) applies. With CSRF enabled, state-changing requests also need `.with(csrf())` (section 22).

The classic `MockMvc` API (`mvc.perform(get(...)).andExpect(status().isOk()).andExpect(jsonPath("$.status").value("NEW"))`) is still fully supported and you will see it in most existing code.

### JSON contract tests

`@JsonTest` with `JacksonTester` checks serialisation in isolation, useful for DTOs with custom formats:

```java
@JsonTest
class OrderResponseJsonTest {
    @Autowired JacksonTester<OrderResponse> json;

    @Test
    void writesInstantAsIso() throws Exception {
        assertThat(json.write(sampleResponse()))
                .extractingJsonPathStringValue("$.createdAt").isEqualTo("2026-12-01T10:15:30Z");
    }
}
```

### Full-stack test with a real server

Framework 7 adds `RestTestClient`, a `RestClient`-based test client with the same fluent assertion style as `WebTestClient`, usable against MockMvc or a live server:

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureRestTestClient
@Import(ContainersConfig.class)
class OrderApiIT {

    @Autowired RestTestClient client;

    @Test
    void createAndFetch() {
        OrderResponse created = client.post().uri("/api/orders")
                .headers(h -> h.setBearerAuth(TestTokens.writer()))
                .body(new CreateOrderRequest(CUSTOMER_ID, List.of(ITEM)))
                .exchange()
                .expectStatus().isCreated()
                .expectBody(OrderResponse.class)
                .returnResult().getResponseBody();

        client.get().uri("/api/orders/{id}", created.id())
                .headers(h -> h.setBearerAuth(TestTokens.reader()))
                .exchange()
                .expectStatus().isOk()
                .expectBody().jsonPath("$.status").isEqualTo("NEW");
    }
}
```

`RestTestClient` lives in `spring-test` (`org.springframework.test.web.servlet.client`); Boot's `@AutoConfigureRestTestClient` (package `org.springframework.boot.resttestclient.autoconfigure`, module `spring-boot-resttestclient`, included in `spring-boot-starter-webmvc-test`) binds it to the running server. In Boot 4, `TestRestTemplate` likewise needs `@AutoConfigureTestRestTemplate`. On Boot 3, use `WebTestClient` (add `spring-webflux` as a test dependency; it works against MVC servers too) or `TestRestTemplate`.

### Testing outbound clients

```java
@RestClientTest(PaymentClient.class)
class PaymentClientTest {

    @Autowired PaymentClient client;
    @Autowired MockRestServiceServer server;

    @Test
    void mapsDeclinedPayment() {
        server.expect(requestTo(endsWith("/payments")))
              .andExpect(method(HttpMethod.POST))
              .andRespond(withStatus(HttpStatus.PAYMENT_REQUIRED));

        assertThatThrownBy(() -> client.charge(ORDER_ID, BigDecimal.TEN))
                .isInstanceOf(PaymentDeclinedException.class);
    }
}
```

`@RestClientTest` binds `MockRestServiceServer` to the auto-configured `RestClient.Builder`; this works when your client is built from that builder without replacing the request factory. If you configure a custom request factory (as in section 10), test against WireMock instead.

---

## 15. Spring Security architecture: the filter chain

Spring Security plugs into the servlet filter chain. Every request passes through its filters before reaching `DispatcherServlet`, so security decisions happen before any controller code runs.

```text
HTTP request
  -> servlet container filters
  -> DelegatingFilterProxy ("springSecurityFilterChain")
       -> FilterChainProxy
            -> picks the first SecurityFilterChain whose matcher matches the request
                 -> its filters, in order (CORS, CSRF, authentication, ..., authorization)
  -> DispatcherServlet -> your controller
```

### What happens with zero configuration

Adding `spring-boot-starter-security` alone:

- Every endpoint requires authentication.
- Form login and HTTP Basic are enabled; one user `user` with a random password printed in the log at startup.
- CSRF protection is on for state-changing requests.
- Security headers (HSTS on HTTPS, `X-Content-Type-Options`, `X-Frame-Options`, cache control) are added.

That default is fine for a first run and always wrong for a real API; you replace it with your own `SecurityFilterChain` bean (section 16).

### Core concepts

| Type | Role |
|---|---|
| `SecurityFilterChain` | Ordered list of filters for requests matching a pattern |
| `Authentication` | Who the caller is: principal, credentials, authorities, authenticated flag |
| `SecurityContextHolder` | Holds the current `Authentication` (per thread by default) |
| `GrantedAuthority` | A permission string: `ROLE_ADMIN`, `SCOPE_orders.write`, `orders:read` |
| `AuthenticationManager` / `ProviderManager` | Tries `AuthenticationProvider`s until one authenticates the request |
| `AuthenticationProvider` | Validates one kind of credential (username/password, JWT, ...) |
| `UserDetailsService` | Loads a user by username for password authentication |
| `PasswordEncoder` | Hashes and verifies passwords |
| `AuthorizationManager` | Decides access for a request or method invocation |
| `AuthenticationEntryPoint` | What to send when authentication is missing (401, redirect to login) |
| `AccessDeniedHandler` | What to send when authenticated but not allowed (403) |

### The important filters, in order

| Filter | Does |
|---|---|
| `SecurityContextHolderFilter` | Loads the `SecurityContext` (from the session, if any) |
| `HeaderWriterFilter` | Adds security headers |
| `CorsFilter` | Answers CORS preflight requests, adds CORS headers |
| `CsrfFilter` | Checks the CSRF token on state-changing requests |
| `LogoutFilter` | Handles `/logout` |
| `OAuth2AuthorizationRequestRedirectFilter`, `OAuth2LoginAuthenticationFilter` | OAuth2 login redirect and callback |
| `UsernamePasswordAuthenticationFilter` | Form login |
| `BearerTokenAuthenticationFilter` | `Authorization: Bearer ...` for resource servers |
| `BasicAuthenticationFilter` | HTTP Basic |
| `AnonymousAuthenticationFilter` | Sets an anonymous `Authentication` if none was set |
| `ExceptionTranslationFilter` | Turns `AuthenticationException` into 401/redirect, `AccessDeniedException` into 403 |
| `AuthorizationFilter` | Applies `authorizeHttpRequests` rules |

Only the filters you enable in your configuration are present. To see exactly which filters ran and why a request was rejected:

```properties
logging.level.org.springframework.security=TRACE
```

The startup log also prints the filter list for each chain at `DEBUG`.

### Authentication vs authorization errors

| Situation | Exception | Default response |
|---|---|---|
| No credentials, invalid token, wrong password | `AuthenticationException` | 401 (with `WWW-Authenticate`) or redirect to login page |
| Valid caller lacking permission | `AccessDeniedException` | 403 |

Both are handled by `ExceptionTranslationFilter`, outside MVC, so your `@RestControllerAdvice` does not see them unless they are thrown from inside a controller call (method security, section 20).

---

## 16. Configuring SecurityFilterChain

Since Spring Security 5.7 you configure security by declaring `SecurityFilterChain` beans that use the `HttpSecurity` lambda DSL. Spring Security 7 removed the older `and()` chaining style, so the lambda DSL is the only one.

The orders API: a stateless JSON API secured by JWT bearer tokens, plus public health and docs.

```java
package com.example.orders.config;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity                // enables @PreAuthorize etc. (section 20)
public class SecurityConfig {

    @Bean
    SecurityFilterChain apiSecurity(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health/**", "/actuator/info").permitAll()
                .requestMatchers("/v3/api-docs/**", "/swagger-ui/**", "/swagger-ui.html").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/orders/**").hasAuthority("SCOPE_orders.read")
                .requestMatchers(HttpMethod.POST, "/api/orders/**").hasAuthority("SCOPE_orders.write")
                .requestMatchers(HttpMethod.DELETE, "/api/orders/**").hasRole("ADMIN")
                .requestMatchers("/actuator/**").hasRole("OPS")
                .anyRequest().denyAll())                         // explicit default: deny what is not listed
            .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .csrf(csrf -> csrf.disable())                        // stateless bearer-token API: see section 21
            .cors(Customizer.withDefaults());                    // uses the CorsConfigurationSource bean
        return http.build();
    }
}
```

### Authorization rules

Rules are evaluated **top to bottom; the first match wins**. Put specific rules before general ones and end with `anyRequest()`.

| Rule | Grants access when |
|---|---|
| `permitAll()` | Always (authentication filters still run if credentials are present) |
| `denyAll()` | Never |
| `authenticated()` | Any authenticated caller |
| `hasRole("ADMIN")` | Authority `ROLE_ADMIN` (prefix added for you) |
| `hasAnyRole("ADMIN", "OPS")` | Any of the roles |
| `hasAuthority("SCOPE_orders.write")` | Exact authority string |
| `access(AuthorizationManager)` | Custom logic, e.g. `AuthorizationManagers.allOf(...)` or a lambda |

Request matchers in Security 7 are path-pattern based (`PathPatternRequestMatcher`), matching the way Spring MVC matches paths; `/api/orders/**` matches `/api/orders` and everything below it. You can pass an HTTP method as the first argument.

Path rules are coarse. Ownership rules ("a customer may only read their own orders") need the resource and belong in method security (section 20) or the service.

### Several filter chains

Different parts of the application can have completely different security. Each chain declares which requests it handles with `securityMatcher`; order them with `@Order` (lowest first). A chain without `securityMatcher` matches everything, so it must be last.

```java
@Bean
@Order(1)
SecurityFilterChain actuatorSecurity(HttpSecurity http) throws Exception {
    http.securityMatcher("/actuator/**")
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/actuator/health/**").permitAll()
            .anyRequest().hasRole("OPS"))
        .httpBasic(Customizer.withDefaults())                // ops tooling uses basic auth
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .csrf(csrf -> csrf.disable());
    return http.build();
}

@Bean
@Order(2)
SecurityFilterChain apiSecurity(HttpSecurity http) throws Exception {
    http.securityMatcher("/api/**")
        // ... JWT config as above
        ;
    return http.build();
}
```

### Custom 401/403 responses as ProblemDetail

Make security errors use the same `application/problem+json` format as the rest of the API:

```java
@Component
class ProblemAuthenticationEntryPoint implements AuthenticationEntryPoint {

    private final JsonMapper jsonMapper;   // Jackson 3 in Boot 4 (ObjectMapper in Boot 3)

    ProblemAuthenticationEntryPoint(JsonMapper jsonMapper) { this.jsonMapper = jsonMapper; }

    @Override
    public void commence(HttpServletRequest request, HttpServletResponse response,
                         AuthenticationException ex) throws IOException {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.UNAUTHORIZED, "Authentication required");
        pd.setInstance(URI.create(request.getRequestURI()));
        response.setStatus(HttpStatus.UNAUTHORIZED.value());
        response.setHeader(HttpHeaders.WWW_AUTHENTICATE, "Bearer");
        response.setContentType(MediaType.APPLICATION_PROBLEM_JSON_VALUE);
        jsonMapper.writeValue(response.getOutputStream(), pd);
    }
}
```

```java
http.oauth2ResourceServer(oauth2 -> oauth2
        .jwt(Customizer.withDefaults())
        .authenticationEntryPoint(problemEntryPoint))
    .exceptionHandling(ex -> ex.accessDeniedHandler(problemAccessDeniedHandler));
```

The resource server's default entry point already returns a correct `WWW-Authenticate: Bearer error="invalid_token", ...` header; keep that information if clients rely on it.

### Accessing the current user

```java
@GetMapping("/mine")
List<OrderResponse> mine(@AuthenticationPrincipal Jwt jwt) {          // resource server
    return orderService.forCustomer(UUID.fromString(jwt.getSubject())).stream()
            .map(OrderResponse::from).toList();
}

// Anywhere (same thread)
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
```

The `SecurityContextHolder` uses a `ThreadLocal`. Work handed to other threads (`@Async`, executors, virtual threads you start yourself) does not see it unless you wrap the executor with `DelegatingSecurityContextExecutor` or propagate the context explicitly.

---

## 17. Authentication with users and passwords

Many APIs delegate authentication entirely to an identity provider (section 18). When the application itself checks usernames and passwords (internal tools, admin consoles, basic auth for ops endpoints), you need a `UserDetailsService` and a `PasswordEncoder`.

### Password encoding

Never store plain or reversibly encrypted passwords. Store a slow, salted, adaptive hash.

```java
@Bean
PasswordEncoder passwordEncoder() {
    // Encodes with the current default (bcrypt) and stores the algorithm id as a prefix:
    // {bcrypt}$2a$10$...   It can still verify older hashes ({noop}, {pbkdf2}, {argon2}, ...)
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}
```

| Encoder | Notes |
|---|---|
| `DelegatingPasswordEncoder` (factory above) | Recommended: prefix-based, allows changing algorithms over time |
| `BCryptPasswordEncoder` | Default target of the delegating encoder; strength 10 to 12 |
| `Argon2PasswordEncoder` | Memory-hard; needs Bouncy Castle |
| `SCryptPasswordEncoder` | Memory-hard; needs Bouncy Castle |
| `Pbkdf2PasswordEncoder` | When FIPS compliance is required |
| `NoOpPasswordEncoder` | Tests and demos only; deprecated |

Tune the work factor so a hash takes roughly a second or less on your hardware; hashing is deliberately slow, so login endpoints need rate limiting.

### In-memory users (tests, demos)

```java
@Bean
UserDetailsService users(PasswordEncoder encoder) {
    UserDetails ops = User.withUsername("ops")
            .password(encoder.encode("change-me"))
            .roles("OPS")
            .build();
    return new InMemoryUserDetailsManager(ops);
}
```

### Users from the database

```java
@Service
class DatabaseUserDetailsService implements UserDetailsService {

    private final AppUserRepository users;

    DatabaseUserDetailsService(AppUserRepository users) { this.users = users; }

    @Override
    public UserDetails loadUserByUsername(String username) {
        AppUser user = users.findByUsername(username)
                .orElseThrow(() -> new UsernameNotFoundException(username));
        return User.withUsername(user.username())
                .password(user.passwordHash())         // already encoded, with {bcrypt} prefix
                .authorities(user.roles().stream().map(r -> "ROLE_" + r).toArray(String[]::new))
                .disabled(!user.active())
                .build();
    }
}
```

With a single `UserDetailsService` bean and a `PasswordEncoder` bean, Boot wires a `DaoAuthenticationProvider` automatically; enable `httpBasic()` or `formLogin()` in the filter chain. `JdbcUserDetailsManager` provides a ready-made schema if you do not need your own user table.

Implement `UserDetailsPasswordService` as well to upgrade old hashes transparently on successful login.

### Login options compared

| Mechanism | Suited for | Notes |
|---|---|---|
| HTTP Basic | Machine clients, ops endpoints over TLS | Credentials on every request; no logout |
| Form login + session cookie | Server-rendered web apps | Needs CSRF protection |
| OAuth2 login (OIDC) | Web apps with a central identity provider | Section 19 |
| Bearer JWT (resource server) | APIs called by SPAs, mobile apps, other services | Section 18 |
| One-time token / passkeys (WebAuthn) | Passwordless login | Supported by recent Spring Security versions; see the reference |

---

## 18. JWT and the OAuth2 resource server

In the OAuth2 model, an **authorization server** (Keycloak, Okta, Auth0, Microsoft Entra ID, Spring Authorization Server) authenticates users and issues access tokens. Your API is a **resource server**: it only validates tokens and reads their claims. It never sees passwords.

```text
Client (SPA, mobile app, other service)
   |  1. obtains access token from the authorization server
   v
Orders API  -- 2. Authorization: Bearer eyJ... -->  validates signature (JWKS), issuer, expiry, audience
                                                    maps scopes/roles to authorities
```

### Setup

Starter: `spring-boot-starter-security-oauth2-resource-server` in Boot 4 (`spring-boot-starter-oauth2-resource-server` in Boot 3; the old name still works in Boot 4 but is deprecated).

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://idp.example.com/realms/shop   # discovers the JWKS URL, validates "iss"
          audiences: orders-api                              # validates "aud"
```

With `issuer-uri`, Spring fetches the provider's metadata (OpenID discovery) at first use, downloads the public keys (JWKS), caches them and refreshes on key rotation. Use `jwk-set-uri` instead if the provider has no discovery endpoint or you want to avoid the startup dependency.

Then enable it in the filter chain:

```java
http.oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()));
```

### What is validated

| Check | Configured by |
|---|---|
| Signature against the provider's public keys | Automatic (JWKS) |
| `exp` / `nbf` with 60 s clock skew | Automatic |
| `iss` | `issuer-uri` |
| `aud` | `audiences` property (do set it: otherwise any token from that issuer for any API is accepted) |
| Custom claims | Additional `OAuth2TokenValidator<Jwt>` on a custom `JwtDecoder` |

### Mapping claims to authorities

By default, the `scope` (or `scp`) claim becomes authorities with a `SCOPE_` prefix: `"scope": "orders.read orders.write"` gives `SCOPE_orders.read` and `SCOPE_orders.write`. Roles live in provider-specific claims; map them yourself.

Simple case, roles in a top-level claim, via properties:

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          authorities-claim-name: roles
          authority-prefix: ROLE_
```

Or in code, which also handles nested claims such as Keycloak's `realm_access.roles`:

```java
@Bean
JwtAuthenticationConverter jwtAuthenticationConverter() {
    var scopes = new JwtGrantedAuthoritiesConverter();          // keeps SCOPE_ authorities

    var converter = new JwtAuthenticationConverter();
    converter.setJwtGrantedAuthoritiesConverter(jwt -> {
        Collection<GrantedAuthority> authorities = new ArrayList<>(scopes.convert(jwt));
        Map<String, Object> realmAccess = jwt.getClaimAsMap("realm_access");
        if (realmAccess != null && realmAccess.get("roles") instanceof List<?> roles) {
            roles.forEach(r -> authorities.add(new SimpleGrantedAuthority("ROLE_" + r)));
        }
        return authorities;
    });
    converter.setPrincipalClaimName("sub");
    return converter;
}
```

Boot picks up a `JwtAuthenticationConverter` bean automatically. In a controller, `@AuthenticationPrincipal Jwt jwt` gives access to all claims.

### Opaque tokens

If the provider issues opaque (non-JWT) tokens, configure `opaquetoken` with the introspection endpoint instead; every request then makes a call to the authorization server (cache it).

### Issuing tokens yourself

A resource server does not issue tokens. For your own authorization server use **Spring Authorization Server** (part of Spring Security since 7.0; Boot 4 starter `spring-boot-starter-security-oauth2-authorization-server`) or an off-the-shelf provider. Hand-rolling a login endpoint that signs JWTs with a shared secret is a common source of vulnerabilities (no revocation, no key rotation, long-lived tokens); avoid it unless the scope is very small, and then use `NimbusJwtEncoder` with an asymmetric key.

### JWT rules of thumb

- Short-lived access tokens (minutes), refresh handled by the client and authorization server.
- Validate audience; do not accept tokens minted for other APIs.
- Do not put sensitive data in tokens; they are encoded, not encrypted.
- Never log full tokens.

---

## 19. OAuth2 login and OAuth2 client

Spring Security has two client-side OAuth2 features:

| Feature | Your app is | Used for |
|---|---|---|
| OAuth2 login (`oauth2Login`) | A web application that signs users in through an OpenID Connect provider | Server-rendered apps, backend-for-frontend (BFF) for SPAs |
| OAuth2 client (`OAuth2AuthorizedClientManager`) | A client obtaining tokens to call another API | Service-to-service calls (client credentials), calling APIs on behalf of the logged-in user |

Starter: `spring-boot-starter-security-oauth2-client` in Boot 4 (`spring-boot-starter-oauth2-client` in Boot 3; the old name is deprecated in Boot 4).

### OAuth2 login

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          shop-idp:
            client-id: orders-web
            client-secret: ${ORDERS_WEB_CLIENT_SECRET}
            scope: openid,profile,email
            authorization-grant-type: authorization_code
        provider:
          shop-idp:
            issuer-uri: https://idp.example.com/realms/shop
```

```java
@Bean
SecurityFilterChain webSecurity(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/", "/public/**").permitAll()
            .anyRequest().authenticated())
        .oauth2Login(Customizer.withDefaults())       // redirects to the provider, handles the callback
        .logout(logout -> logout.logoutSuccessUrl("/"));
    return http.build();
}
```

Spring Boot recognises common providers (Google, GitHub, Facebook, Okta) by registration id and fills in the provider details. The logged-in user is available as `@AuthenticationPrincipal OidcUser user`. For RP-initiated logout at the provider, use `OidcClientInitiatedLogoutSuccessHandler`.

For single-page applications, the current recommendation is a **backend for frontend**: the BFF does OAuth2 login, keeps tokens server-side, and gives the browser only a session cookie (with CSRF protection). Spring Cloud Gateway can play that role; see [Microservices](09-microservices-spring-cloud.md).

### Service-to-service: client credentials with RestClient

The orders service calls the payments API with its own identity:

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          payments:
            provider: shop-idp
            client-id: orders-service
            client-secret: ${PAYMENTS_CLIENT_SECRET}
            authorization-grant-type: client_credentials
            scope: payments.write
        provider:
          shop-idp:
            issuer-uri: https://idp.example.com/realms/shop
```

```java
@Bean
RestClient paymentRestClient(RestClient.Builder builder, OAuth2AuthorizedClientManager clientManager,
                             PaymentProperties props) {
    var oauth2 = new OAuth2ClientHttpRequestInterceptor(clientManager);
    oauth2.setClientRegistrationIdResolver(request -> "payments");   // which registration to use
    return builder
            .baseUrl(props.baseUrl())
            .requestInterceptor(oauth2)       // obtains, caches and refreshes the token, adds the Bearer header
            .build();
}
```

`OAuth2ClientHttpRequestInterceptor` was added in Spring Security 6.4; without a custom resolver it reads the registration id from the request attributes. With HTTP service groups, Spring Security 7 lets you annotate HTTP interface methods, or the whole interface, with `@ClientRegistrationId("payments")` (`org.springframework.security.oauth2.client.annotation`) and register one configurer that adds the interceptor to every group:

```java
@Bean
OAuth2RestClientHttpServiceGroupConfigurer oauth2Groups(OAuth2AuthorizedClientManager manager) {
    return OAuth2RestClientHttpServiceGroupConfigurer.from(manager);
}
```

On versions before 6.4, obtain the token with `OAuth2AuthorizedClientManager.authorize(...)` in your own interceptor.

---

## 20. Method security

URL rules cannot express "only the customer who owns this order may read it". Method security applies authorization to service or controller methods, with access to the arguments and the return value.

```java
@Configuration
@EnableMethodSecurity      // prePostEnabled is true by default; securedEnabled / jsr250Enabled opt in
class MethodSecurityConfig { }
```

```java
@Service
public class OrderService {

    @PreAuthorize("hasAuthority('SCOPE_orders.read') and @orderAccess.canRead(#id, authentication)")
    public Order get(UUID id) { /* ... */ }

    @PreAuthorize("hasRole('ADMIN')")
    public void delete(UUID id) { /* ... */ }

    // Checked after the method runs, against the returned object
    @PostAuthorize("returnObject.customerId().toString() == authentication.name")
    public Order getForCurrentCustomer(UUID id) { /* ... */ }

    // Removes elements the caller may not see (keep collections small: filtering happens in memory)
    @PostFilter("filterObject.customerId().toString() == authentication.name")
    public List<Order> recent() { /* ... */ }
}
```

```java
@Component("orderAccess")
class OrderAccess {

    private final OrderRepository orders;

    OrderAccess(OrderRepository orders) { this.orders = orders; }

    public boolean canRead(UUID orderId, Authentication auth) {
        if (auth.getAuthorities().stream().anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN"))) {
            return true;
        }
        return orders.findCustomerId(orderId)
                .map(customerId -> customerId.toString().equals(auth.getName()))
                .orElse(true);   // let the service return 404 for missing orders
    }
}
```

| Annotation | Checks | Notes |
|---|---|---|
| `@PreAuthorize("...")` | Before the call, SpEL with `#args`, `authentication`, `@beans` | The workhorse |
| `@PostAuthorize("...")` | After the call, with `returnObject` | The method has already run (side effects!) |
| `@PreFilter` / `@PostFilter` | Filter collection arguments / results | In memory; prefer filtering in the query |
| `@Secured("ROLE_ADMIN")` | Roles only | Needs `securedEnabled = true` |
| `@RolesAllowed` (Jakarta) | Roles only | Needs `jsr250Enabled = true` |
| `@AuthorizeReturnObject` | Proxies the returned object so its own annotated methods are checked | Security 6.3+ |

Annotations can be meta-annotated to avoid repeating SpEL:

```java
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@PreAuthorize("hasRole('ADMIN')")
public @interface AdminOnly { }
```

Method security is implemented with proxies, so the limitations from [Spring Core](05-spring-core-and-boot.md#12-aop-aspects-and-proxies) apply: calls within the same class are not checked, and private methods cannot be secured. A denied call throws `AccessDeniedException`, which becomes 403 (make sure a catch-all `@ExceptionHandler(Exception.class)` does not swallow it, see section 5).

Where to put checks: coarse rules (scope, role per endpoint) in the filter chain; resource-level rules (ownership, tenant) in method security on the service; complex domain permissions in the domain itself.

---

## 21. CSRF, CORS, sessions and security headers

### CSRF

Cross-site request forgery tricks a logged-in user's browser into sending a request the user did not intend. It only works when the browser **automatically** attaches credentials: session cookies, HTTP Basic, client certificates.

| Application type | CSRF protection |
|---|---|
| Stateless API, credentials in `Authorization: Bearer` header only | Not needed: disable (`csrf.disable()`) |
| Server-rendered app with session cookie (Thymeleaf forms) | Keep it on; Thymeleaf adds the hidden token automatically |
| SPA using a session cookie (BFF pattern) | Keep it on; token in a cookie the JavaScript reads and echoes in a header |
| API that accepts both cookies and bearer tokens | Keep it on (cookies make it vulnerable) |

SPA configuration: the SPA reads the `XSRF-TOKEN` cookie and sends it back as the `X-XSRF-TOKEN` header (Angular and Axios do this by default). Spring Security 7 has a one-line setup:

```java
http.csrf(csrf -> csrf.spa());
```

On Spring Security 6.x, which has no `spa()`, the reference documentation shows the equivalent configuration with `CookieCsrfTokenRepository.withHttpOnlyFalse()` and a custom `CsrfTokenRequestHandler`; copy it from the "CSRF > Single-Page Applications" section for your version.

Disabling CSRF on a cookie-authenticated application is a real vulnerability, not a convenience.

### CORS with Spring Security

```java
@Bean
CorsConfigurationSource corsConfigurationSource(CorsProperties props) {
    var config = new CorsConfiguration();
    config.setAllowedOrigins(props.allowedOrigins());               // e.g. [https://shop.example.com]
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE"));
    config.setAllowedHeaders(List.of("Authorization", "Content-Type", "API-Version", "X-XSRF-TOKEN"));
    config.setExposedHeaders(List.of("Location"));
    config.setAllowCredentials(true);
    config.setMaxAge(Duration.ofHours(1));

    var source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", config);
    return source;
}

// in the filter chain
http.cors(Customizer.withDefaults());   // picks up the CorsConfigurationSource bean
```

The `CorsFilter` runs before authentication, so preflight `OPTIONS` requests (which carry no token) succeed. Configuring CORS only in MVC (`addCorsMappings`) with Security enabled typically results in preflights rejected with 401.

### Session management

| Policy | Meaning | Use for |
|---|---|---|
| `STATELESS` | Never create or use an HTTP session for security | Bearer-token APIs |
| `IF_REQUIRED` (default) | Create a session when needed (login) | Web apps with login |
| `NEVER` | Use a session if one exists, never create one | Rare |

For session-based apps across several instances, store sessions centrally with Spring Session (Redis or JDBC). Spring Security changes the session id on login (session fixation protection) by default.

### Security headers

Spring Security adds sensible headers by default: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Strict-Transport-Security` on HTTPS, `Cache-Control: no-store` for secured responses, `X-XSS-Protection: 0`. A Content Security Policy is opt-in because it depends on your front end:

```java
http.headers(headers -> headers
        .contentSecurityPolicy(csp -> csp.policyDirectives("default-src 'self'; frame-ancestors 'none'"))
        .referrerPolicy(ref -> ref.policy(ReferrerPolicyHeaderWriter.ReferrerPolicy.SAME_ORIGIN)));
```

Behind a TLS-terminating proxy or load balancer, set `server.forward-headers-strategy=framework` (or `native`) so redirects, HSTS and `isSecure()` use the original scheme and host.

---

## 22. Testing security

Add `spring-security-test` (included in Boot's test starter set). Security is applied in `@WebMvcTest` and `@SpringBootTest` with MockMvc, so test both the happy path and the rejections.

### Request post-processors and annotations

| Tool | Simulates |
|---|---|
| `@WithMockUser(username = "alice", roles = "ADMIN")` | A username/password user with roles |
| `@WithUserDetails("alice")` | A user loaded from your `UserDetailsService` |
| `@WithAnonymousUser` | Anonymous caller |
| `.with(jwt())` | A JWT-authenticated request (resource server), no real token or IdP needed |
| `.with(jwt().authorities(new SimpleGrantedAuthority("SCOPE_orders.write")))` | JWT with specific authorities |
| `.with(jwt().jwt(j -> j.subject(customerId).claim("scope", "orders.read")))` | JWT with specific claims |
| `.with(oauth2Login())` / `.with(oidcLogin())` | OAuth2/OIDC logged-in user |
| `.with(user("alice").roles("OPS"))` | Like `@WithMockUser`, per request |
| `.with(csrf())` | Valid CSRF token |
| `.with(httpBasic("ops", "secret"))` | Basic credentials through the real authentication path |

Static imports come from `SecurityMockMvcRequestPostProcessors`.

```java
@WebMvcTest(OrderController.class)
@Import(SecurityConfig.class)
class OrderControllerSecurityTest {

    @Autowired MockMvcTester mvc;
    @MockitoBean OrderService orderService;
    @MockitoBean JwtDecoder jwtDecoder;      // avoid contacting the issuer at context startup

    @Test
    void rejectsAnonymous() {
        assertThat(mvc.get().uri("/api/orders/{id}", ORDER_ID))
                .hasStatus(HttpStatus.UNAUTHORIZED);
    }

    @Test
    void rejectsMissingScope() {
        assertThat(mvc.post().uri("/api/orders")
                .with(jwt().authorities(new SimpleGrantedAuthority("SCOPE_orders.read")))
                .contentType(MediaType.APPLICATION_JSON)
                .content(VALID_ORDER_JSON))
                .hasStatus(HttpStatus.FORBIDDEN);
    }

    @Test
    void allowsWriterScope() {
        given(orderService.place(any())).willReturn(sampleOrder());

        assertThat(mvc.post().uri("/api/orders")
                .with(jwt().authorities(new SimpleGrantedAuthority("SCOPE_orders.write")))
                .contentType(MediaType.APPLICATION_JSON)
                .content(VALID_ORDER_JSON))
                .hasStatus(HttpStatus.CREATED);
    }
}
```

Actuator endpoints are not part of a `@WebMvcTest` slice; test their access rules in a `@SpringBootTest`.

When you pass `authorities(...)` to `jwt()`, they are used as-is and your `JwtAuthenticationConverter` is bypassed. To test the converter's claim mapping, pass claims and the converter: `jwt().jwt(j -> j.claim("realm_access", Map.of("roles", List.of("ADMIN")))).authorities(converter)`.

### Testing method security

Method security lives on service beans, so test it with the real proxy:

```java
@SpringBootTest(classes = {OrderService.class, OrderAccess.class, MethodSecurityConfig.class})
class OrderServiceSecurityTest {

    @Autowired OrderService orderService;
    @MockitoBean OrderRepository orderRepository;

    @Test
    @WithMockUser(username = "6f1c0e8e-0000-0000-0000-000000000001", authorities = "SCOPE_orders.read")
    void customerCannotReadSomeoneElsesOrder() {
        given(orderRepository.findCustomerId(ORDER_ID)).willReturn(Optional.of(OTHER_CUSTOMER_ID));

        assertThatThrownBy(() -> orderService.get(ORDER_ID)).isInstanceOf(AccessDeniedException.class);
    }
}
```

### End to end with real tokens

For a few full-stack tests, run the identity provider in a container (for example Keycloak through Testcontainers) and obtain real tokens, or sign test tokens with a test key pair and point `jwk-set-uri` at a stub. This exercises discovery, signature validation and claim mapping together. Testcontainers setup is in [Testing](04-testing-logging-libraries.md).

---

## 23. Legacy you will still see

### Web

| You see | It is | Today |
|---|---|---|
| `RestTemplate` (`getForObject`, `exchange`, `postForEntity`) | Classic synchronous client | `RestClient`; `RestClient.create(restTemplate)` reuses an existing template's configuration during migration. `RestTemplate` is in maintenance mode |
| `AsyncRestTemplate` | Old async client | Removed; `WebClient` or `RestClient` + virtual threads |
| `WebClient` + `.block()` in an MVC app | Using the reactive client synchronously | `RestClient` |
| OpenFeign (`@FeignClient`) | Netflix-era declarative client | Still maintained in Spring Cloud (feature-complete); HTTP interfaces for new code |
| Custom error classes (`ErrorResponse { code, message }`) and `@ControllerAdvice` returning them | Pre-6.0 error handling | `ProblemDetail` |
| `@RequestMapping(value = "/x", method = RequestMethod.GET)` | Pre-4.3 mapping | `@GetMapping("/x")` |
| `WebMvcConfigurerAdapter`, `HandlerInterceptorAdapter` | Abstract adapter classes | Implement `WebMvcConfigurer` / `HandlerInterceptor` directly (default methods) |
| `/orders/1.json`, `/orders/` matching `/orders` | Suffix pattern and trailing slash matching | Removed/disabled since Framework 6; use `Accept` headers and exact paths |
| `AntPathMatcher` configuration | Old path matching | `PathPatternParser` (default) |
| `javax.servlet.*`, `javax.validation.*` | Java EE namespaces | `jakarta.*` since Boot 3 |
| Springfox (`@EnableSwagger2`, `Docket`) | Old OpenAPI/Swagger 2 integration | springdoc-openapi; Springfox does not work with Boot 3+ |
| `TestRestTemplate` | Full-stack test client | `RestTestClient` (Framework 7) or `WebTestClient` |
| `MockMvc` + Hamcrest `jsonPath(...).value(...)` | Classic MockMvc assertions | Still fine; `MockMvcTester` for AssertJ style |

### Security

| You see | It is | Today |
|---|---|---|
| `class SecurityConfig extends WebSecurityConfigurerAdapter` with `configure(HttpSecurity)` | Pre-5.7 configuration | `SecurityFilterChain` bean; the adapter was removed in Security 6 |
| `.authorizeRequests()`, `.antMatchers()`, `.mvcMatchers()`, `.regexMatchers()` | Old authorization DSL | `.authorizeHttpRequests()` and `.requestMatchers()` |
| `.and()` chaining: `http.csrf().disable().and().httpBasic()` | Non-lambda DSL | Lambda DSL only in Security 7: `http.csrf(c -> c.disable()).httpBasic(Customizer.withDefaults())` |
| `@EnableGlobalMethodSecurity(prePostEnabled = true)` | Old method security | `@EnableMethodSecurity` |
| `configure(AuthenticationManagerBuilder auth)` with `auth.inMemoryAuthentication()` | Old user configuration | `UserDetailsService` bean (`InMemoryUserDetailsManager`) |
| `NoOpPasswordEncoder`, `StandardPasswordEncoder`, MD5/SHA-1 hashes | Insecure password storage | `DelegatingPasswordEncoder` (bcrypt/argon2); migrate on login |
| Spring Security OAuth (`@EnableResourceServer`, `@EnableAuthorizationServer`, `@EnableOAuth2Sso`) | End-of-life OAuth project | `oauth2ResourceServer()`, `oauth2Login()`, Spring Authorization Server |
| Keycloak Spring adapters (`KeycloakWebSecurityConfigurerAdapter`) | Deprecated vendor adapter | Standard Spring Security OAuth2 resource server / client |
| `@WithMockUser` everywhere for JWT APIs | Works, but ignores token mapping | `jwt()` post-processor |
| Hand-written JWT filter parsing tokens with jjwt | Common in tutorials | `oauth2ResourceServer().jwt()` (validation, key rotation, errors handled for you) |

Spring Security's migration guides list every removal between major versions; read them when upgrading from 5.x or 6.x.

---

## 24. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Missing `spring-boot-starter-validation` | `@Valid` silently does nothing | Add the starter |
| `@Valid` missing on nested object or list elements | Nested fields not validated | `@Valid` on the field / `List<@Valid Item>` |
| Entities returned from controllers | Lazy-loading exceptions, infinite recursion, leaked fields, API tied to schema | Return DTO records |
| Business logic and `@Transactional` in controllers | Hard to test, inconsistent transactions | Thin controllers; logic in services |
| `@EnableWebMvc` in a Boot app | Jackson settings, static resources and error handling stop working | Remove it; implement `WebMvcConfigurer` |
| Inconsistent error formats | Clients parse several error shapes | `ProblemDetail` everywhere, including security errors |
| Catch-all `@ExceptionHandler(Exception.class)` | 403s from method security become 500s | Handle/rethrow `AccessDeniedException` and `AuthenticationException` |
| Serialising `PageImpl` | Warning in logs, unstable JSON | `PageSerializationMode.VIA_DTO` or your own page record |
| `RestClient` without timeouts | Threads hang on slow downstreams | Connect and read timeouts on every client |
| Building `RestClient.create()` instead of from the injected builder | No metrics, tracing or Boot customisations | Inject `RestClient.Builder` |
| Retrying non-idempotent POSTs | Duplicate orders or payments | Idempotency keys; retry only safe operations |
| Blocking calls in WebFlux handlers | Event loop stalls, throughput collapses | Stay on MVC with virtual threads, or `boundedElastic` for unavoidable blocking |
| CORS configured only in MVC with Security on | Preflight requests get 401 | `http.cors(...)` + `CorsConfigurationSource` |
| `allowedOrigins("*")` with credentials | Startup error or rejected requests | Explicit origins or `allowedOriginPatterns` |
| Default security left in place | Form login page or basic auth prompt on a JSON API; random password | Define your own `SecurityFilterChain` |
| Rule order wrong in `authorizeHttpRequests` | `anyRequest().authenticated()` before specific rules: startup error; broad rule first: too permissive | Specific rules first, `anyRequest()` last |
| `hasRole("ROLE_ADMIN")` | In `authorizeHttpRequests` it fails at startup (`IllegalArgumentException`: `ROLE_` is prepended automatically); in `@PreAuthorize` SpEL the prefix is silently stripped, so it works but is inconsistent | `hasRole("ADMIN")` or `hasAuthority("ROLE_ADMIN")` |
| Expecting roles from JWT without mapping | 403 although the token has roles | Map the claim with `JwtAuthenticationConverter` or `authorities-claim-name` |
| No audience validation | Tokens for other APIs accepted | `spring.security.oauth2.resourceserver.jwt.audiences` |
| CSRF disabled on a cookie-session app | CSRF vulnerability | Keep CSRF on whenever browsers send credentials automatically |
| CSRF enabled on a stateless API | POSTs fail with 403 | Disable CSRF when only bearer tokens are accepted |
| Method security on self-invoked or private methods | No check performed | Call through the proxy; public methods |
| Security context missing in async code | `NullPointerException` or anonymous user in `@Async`/executor tasks | `DelegatingSecurityContextExecutor` / pass the user explicitly |
| `@WebMvcTest` without importing the security config | Tests pass against default security, not yours | `@Import(SecurityConfig.class)` |
| Resource server test context contacts the IdP | Tests fail offline or slow | `@MockitoBean JwtDecoder`, or use `jwk-set-uri` |
| Behind a proxy without forwarded headers | Redirects to `http://`, wrong `Location` URLs | `server.forward-headers-strategy=framework` |
| Exposing stack traces in errors | Information leak | `server.error.include-stacktrace=never` (default), generic 500 detail |

---

## 25. Cheat sheet

```java
// DTOs
public record CreateOrderRequest(@NotNull UUID customerId, @NotEmpty List<@Valid Item> items) {
    public record Item(@NotBlank String sku, @Positive int quantity, @NotNull @PositiveOrZero BigDecimal unitPrice) { }
}

// Controller
@RestController @RequestMapping("/api/orders")
class OrderController {
    @GetMapping("/{id}") OrderResponse get(@PathVariable UUID id) { return OrderResponse.from(service.get(id)); }
    @PostMapping ResponseEntity<OrderResponse> create(@Valid @RequestBody CreateOrderRequest r, UriComponentsBuilder b) {
        Order o = service.place(r);
        return ResponseEntity.created(b.path("/api/orders/{id}").buildAndExpand(o.id()).toUri()).body(OrderResponse.from(o));
    }
    @DeleteMapping("/{id}") @ResponseStatus(HttpStatus.NO_CONTENT) void delete(@PathVariable UUID id) { service.delete(id); }
}

// Errors
@RestControllerAdvice
class ApiExceptionHandler extends ResponseEntityExceptionHandler {
    @ExceptionHandler(OrderNotFoundException.class)
    ProblemDetail notFound(OrderNotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }
}

// RestClient
RestClient rest = builder.baseUrl("https://payments.internal").requestFactory(factoryWithTimeouts).build();
PaymentResponse p = rest.post().uri("/payments").body(req).retrieve().body(PaymentResponse.class);

// HTTP interface
@HttpExchange("/payments") interface PaymentApi { @GetExchange("/{id}") PaymentResponse get(@PathVariable UUID id); }
PaymentApi api = HttpServiceProxyFactory.builderFor(RestClientAdapter.create(rest)).build().createClient(PaymentApi.class);

// Security
@Bean SecurityFilterChain api(HttpSecurity http) throws Exception {
    return http
        .authorizeHttpRequests(a -> a
            .requestMatchers("/actuator/health/**").permitAll()
            .requestMatchers(HttpMethod.POST, "/api/orders/**").hasAuthority("SCOPE_orders.write")
            .anyRequest().authenticated())
        .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .csrf(c -> c.disable())
        .cors(Customizer.withDefaults())
        .build();
}
@Bean PasswordEncoder passwordEncoder() { return PasswordEncoderFactories.createDelegatingPasswordEncoder(); }
@PreAuthorize("@orderAccess.canRead(#id, authentication)") public Order get(UUID id) { /* ... */ }

// Tests
@WebMvcTest(OrderController.class) @Import(SecurityConfig.class)
class OrderControllerTest {
    @Autowired MockMvcTester mvc; @MockitoBean OrderService service; @MockitoBean JwtDecoder jwtDecoder;
    @Test void get() {
        assertThat(mvc.get().uri("/api/orders/{id}", ID).with(jwt().authorities(new SimpleGrantedAuthority("SCOPE_orders.read"))))
            .hasStatusOk().bodyJson().extractingPath("$.status").isEqualTo("NEW");
    }
}
```

```yaml
spring:
  threads.virtual.enabled: true
  mvc.problemdetails.enabled: true
  security.oauth2.resourceserver.jwt:
    issuer-uri: https://idp.example.com/realms/shop
    audiences: orders-api
server.forward-headers-strategy: framework
```

| Task | Tool |
|---|---|
| JSON endpoint | `@RestController` + `@GetMapping`/`@PostMapping` |
| 201 with Location | `ResponseEntity.created(uri).body(dto)` |
| Validate body / params | `@Valid @RequestBody`; constraints on parameters |
| Error responses | `ProblemDetail` + `@RestControllerAdvice extends ResponseEntityExceptionHandler` |
| Domain exception with built-in status | `extends ErrorResponseException` |
| Paging | `Pageable` parameter + `VIA_DTO` serialisation |
| API versions | `version = "1.1"` on mappings (Framework 7) or `/v1` path prefix |
| CORS | `CorsConfigurationSource` + `http.cors(...)` |
| Per-request logic | `OncePerRequestFilter` / `HandlerInterceptor` |
| Synchronous HTTP call | `RestClient` from the injected builder, with timeouts |
| Declarative client | `@HttpExchange` interface |
| Parallel downstream calls | Virtual threads executor (or `StructuredTaskScope`, preview) |
| API docs | springdoc-openapi |
| Streaming with backpressure | WebFlux `Flux` |
| Controller test | `@WebMvcTest` + `MockMvcTester` + `@MockitoBean` |
| Full HTTP test | `@SpringBootTest(RANDOM_PORT)` + `RestTestClient`/`WebTestClient` |
| Outbound client test | `@RestClientTest` + `MockRestServiceServer`, or WireMock |
| Secure a JWT API | `oauth2ResourceServer().jwt()` + `issuer-uri` + `audiences` |
| Map JWT roles | `JwtAuthenticationConverter` bean or `authorities-claim-name` |
| Web login via IdP | `oauth2Login()` |
| Token for service-to-service | `client_credentials` registration + `OAuth2ClientHttpRequestInterceptor` |
| Password storage | `DelegatingPasswordEncoder` |
| Ownership checks | `@PreAuthorize` with a bean method |
| Security tests | `jwt()`, `@WithMockUser`, `csrf()` |
| Debug a 401/403 | `logging.level.org.springframework.security=TRACE` |

---

## 26. Official references

- [Spring Framework: Spring Web MVC](https://docs.spring.io/spring-framework/reference/web/webmvc.html)
- [Spring Framework: Error Responses (ProblemDetail)](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html)
- [Spring Framework: CORS](https://docs.spring.io/spring-framework/reference/web/webmvc-cors.html)
- [Spring Framework: API Versioning](https://docs.spring.io/spring-framework/reference/web/webmvc-versioning.html)
- [Spring Framework: REST Clients (RestClient, WebClient, HTTP interfaces)](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)
- [Spring Framework: Spring WebFlux](https://docs.spring.io/spring-framework/reference/web/webflux.html)
- [Spring Framework: MockMvc](https://docs.spring.io/spring-framework/reference/testing/mockmvc.html)
- [Spring Framework: WebTestClient](https://docs.spring.io/spring-framework/reference/testing/webtestclient.html)
- [Spring Boot: Servlet Web Applications](https://docs.spring.io/spring-boot/reference/web/servlet.html)
- [Spring Boot: Calling REST Services](https://docs.spring.io/spring-boot/reference/io/rest-client.html)
- [Spring Boot: Spring Security](https://docs.spring.io/spring-boot/reference/web/spring-security.html)
- [Spring Security reference](https://docs.spring.io/spring-security/reference/index.html)
- [Spring Security: Servlet Architecture](https://docs.spring.io/spring-security/reference/servlet/architecture.html)
- [Spring Security: Authorize HttpServletRequests](https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html)
- [Spring Security: Method Security](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html)
- [Spring Security: OAuth2 Resource Server JWT](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html)
- [Spring Security: OAuth2 Login](https://docs.spring.io/spring-security/reference/servlet/oauth2/login/index.html)
- [Spring Security: OAuth2 Client](https://docs.spring.io/spring-security/reference/servlet/oauth2/client/index.html)
- [Spring Security: HTTP Service Clients Integration (@ClientRegistrationId)](https://docs.spring.io/spring-security/reference/features/integrations/rest/http-service-client.html)
- [Spring Security: Password Storage](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html)
- [Spring Security: CSRF](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html)
- [Spring Security: Testing](https://docs.spring.io/spring-security/reference/servlet/test/index.html)
- [springdoc-openapi](https://springdoc.org/)
- [Project Reactor reference](https://projectreactor.io/docs/core/release/reference/)
- [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
