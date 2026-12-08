# ASP.NET Core

ASP.NET Core is the web framework of .NET: one cross-platform stack for HTTP APIs, real-time services, gRPC and server-rendered web apps, running on its own high-performance server, Kestrel. This guide is about building **HTTP services** with it: the request pipeline and middleware, minimal APIs in depth (routing, binding, results, filters, validation), errors as Problem Details, controllers, OpenAPI, files and streaming, authentication and authorization, CORS, rate limiting, caching, compression, `HttpClient` with resilience, API versioning, SignalR, gRPC, WebSockets, Server-Sent Events, static files, observability, Kestrel and deployment behind proxies. It ends with the orders service API built as a complete project.

ASP.NET Core apps are Generic Host apps, so dependency injection, configuration, options, logging, hosted services, health checks and OpenTelemetry basics are in [Hosting, DI, configuration and logging](06-hosting-di-config-logging.md). Testing APIs with `WebApplicationFactory` is in [Testing](05-testing.md); databases in [Data access and EF Core](08-data-access-and-ef-core.md); Redis, messaging, YARP and Aspire in [Distributed systems and Aspire](09-distributed-systems-and-aspire.md); Blazor in [UI](11-ui-blazor-maui-desktop.md).

> **Every example was run.** Each file starts with a `// file:` comment (or `<!-- file: -->` for XML and HTML). The `console` blocks show the real commands and their real output, produced with the .NET SDK 11.0.100 on Linux. Servers are started in the background (`dotnet run app.cs &`), the following `curl` commands are retried until the server answers, and the server is stopped at the end of the block. A line `...` in an output stands for lines that were left out, and `<any>` marks a part that changes from run to run (dates, ids, timings). Most examples are single-file apps with `#:sdk Microsoft.NET.Sdk.Web`; [section 1](#1-aspnet-core-in-one-page) explains why they all set `#:property PublishAot=false`.

Versions (December 2026): ASP.NET Core 11 on .NET 11; notes say where .NET 10 (LTS) differs. Packages: Microsoft.AspNetCore.OpenApi 11.0.0, Scalar.AspNetCore 3.4.4, Swashbuckle.AspNetCore.SwaggerUI 11.0.1, Microsoft.Extensions.Http.Resilience 11.0.1, Asp.Versioning.Http 10.2.3, Grpc.AspNetCore 2.85.0, OpenTelemetry 1.21.0.

## Table of Contents

1. [ASP.NET Core in one page](#1-aspnet-core-in-one-page)
2. [The request pipeline and middleware](#2-the-request-pipeline-and-middleware)
3. [Routing](#3-routing)
4. [Parameter binding](#4-parameter-binding)
5. [Responses: TypedResults, JSON and content negotiation](#5-responses-typedresults-json-and-content-negotiation)
6. [Endpoint filters and validation](#6-endpoint-filters-and-validation)
7. [Errors: ProblemDetails, exception handlers and status code pages](#7-errors-problemdetails-exception-handlers-and-status-code-pages)
8. [Controllers](#8-controllers)
9. [OpenAPI](#9-openapi)
10. [File uploads, downloads and streaming](#10-file-uploads-downloads-and-streaming)
11. [Authentication](#11-authentication)
12. [Authorization](#12-authorization)
13. [CORS](#13-cors)
14. [Rate limiting](#14-rate-limiting)
15. [Output caching, response caching and HybridCache](#15-output-caching-response-caching-and-hybridcache)
16. [Response compression](#16-response-compression)
17. [HttpClient and resilience](#17-httpclient-and-resilience)
18. [API versioning](#18-api-versioning)
19. [SignalR](#19-signalr)
20. [gRPC](#20-grpc)
21. [WebSockets](#21-websockets)
22. [Server-Sent Events](#22-server-sent-events)
23. [Static files](#23-static-files)
24. [HTTP logging, OpenTelemetry and health endpoints](#24-http-logging-opentelemetry-and-health-endpoints)
25. [Request timeouts, the request context and background work](#25-request-timeouts-the-request-context-and-background-work)
26. [Kestrel, HTTPS and HTTP/2 and HTTP/3](#26-kestrel-https-and-http2-and-http3)
27. [Deployment: reverse proxies and forwarded headers](#27-deployment-reverse-proxies-and-forwarded-headers)
28. [Complete example: the orders service API](#28-complete-example-the-orders-service-api)
29. [Java comparison: Spring MVC ↔ ASP.NET Core](#29-java-comparison-spring-mvc--aspnet-core)
30. [Legacy you will still see](#30-legacy-you-will-still-see)
31. [Common pitfalls](#31-common-pitfalls)
32. [Cheat sheet](#32-cheat-sheet)
33. [Official references](#33-official-references)

---

## 1. ASP.NET Core in one page

ASP.NET Core is .NET's framework for HTTP services: REST APIs, web apps, gRPC, real-time (SignalR, WebSockets, Server-Sent Events). An ASP.NET Core app is a Generic Host ([guide 06](06-hosting-di-config-logging.md)) plus:

- **Kestrel**, a cross-platform, high-performance web server running inside your process;
- a **middleware pipeline**: a chain of components that each see the request and the response;
- **endpoint routing**, which maps a URL and HTTP method to an **endpoint**: a minimal API handler, a controller action, a SignalR hub, a gRPC method, a health check.

```csharp
// file: hello/app.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false

var builder = WebApplication.CreateBuilder(args);   // host + Kestrel + configuration + logging + DI
var app = builder.Build();                          // WebApplication: the host and the pipeline builder

app.MapGet("/", () => "Hello, orders!");                                  // text/plain
app.MapGet("/orders/{id:int}", (int id) => new { Id = id, Status = "New" }); // JSON

app.Run("http://127.0.0.1:50701");                  // start Kestrel on this URL and block until shutdown
```

```console
$ cd hello
$ dotnet run app.cs &
$ curl -s http://127.0.0.1:50701/
Hello, orders!
$ curl -s -i http://127.0.0.1:50701/orders/42
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Date: <any>
Server: Kestrel
Transfer-Encoding: chunked

{"id":42,"status":"New"}
$ curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:50701/orders/abc
404
```

`#:sdk Microsoft.NET.Sdk.Web` makes the file-based app a web app: it references the ASP.NET Core shared framework and adds implicit `using`s for `Microsoft.AspNetCore.*`, `Microsoft.Extensions.*` and `System.Net.Http.Json`. No NuGet package is needed. `/orders/abc` gives 404 because the route constraint `{id:int}` does not match, so no endpoint is found.

### Why every example has `#:property PublishAot=false`

File-based apps default to `PublishAot=true`. That setting does more than prepare for a Native AOT publish: it also sets the feature switch that **disables reflection-based `System.Text.Json`** at run time, and it turns on the minimal API *Request Delegate Generator*. A handler that returns an anonymous type, like `new { Id = id, Status = "New" }` above, then fails. Here is the same app without the property line:

```csharp
// file: hello/noaot.cs
#:sdk Microsoft.NET.Sdk.Web

var app = WebApplication.Create(args);
app.MapGet("/orders/{id:int}", (int id) => new { Id = id, Status = "New" });
app.Run("http://127.0.0.1:50703");
```

```console
$ cd hello
$ dotnet run noaot.cs > noaot.log 2>&1 &
$ curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:50703/orders/42
500
$ sleep 1; grep -m1 -o "System.NotSupportedException: JsonTypeInfo metadata for type [^ ]*" noaot.log
System.NotSupportedException: JsonTypeInfo metadata for type '<>f__AnonymousType0`2[System.Int32,System.String]'
```

The log explains it: no `JsonTypeInfo` metadata for the anonymous type, because the resolver chain is empty (`'[]'`) when reflection is disabled. There are two fixes:

1. turn `PublishAot` off, as the examples in this guide do (projects created with `dotnet new webapi` do not set it either);
2. keep AOT and give the serializer compile-time metadata with a `JsonSerializerContext`:

```csharp
// file: hello/aot.cs
#:sdk Microsoft.NET.Sdk.Web
using System.Text.Json.Serialization;

var builder = WebApplication.CreateSlimBuilder(args);          // smaller defaults, AOT-friendly
builder.Services.ConfigureHttpJsonOptions(o =>
    o.SerializerOptions.TypeInfoResolverChain.Insert(0, AppJsonContext.Default));
var app = builder.Build();
app.MapGet("/orders/{id:int}", (int id) => new OrderDto(id, "New"));
app.Run("http://127.0.0.1:50702");

public record OrderDto(int Id, string Status);

[JsonSerializable(typeof(OrderDto))]
internal partial class AppJsonContext : JsonSerializerContext;
```

```console
$ cd hello
$ dotnet run aot.cs &
$ curl -s http://127.0.0.1:50702/orders/7
{"id":7,"status":"New"}
```

The `webapiaot` template uses this second style. Guides [04](04-tooling-build-and-deploy.md) and [10](10-performance-and-low-level.md) explain Native AOT and trimming. Everything else in this guide uses reflection-based JSON for brevity.

### `WebApplication` at a glance

| Member | Purpose |
|---|---|
| `WebApplication.CreateBuilder(args)` | builder with the full defaults: Kestrel, IIS integration, configuration, logging, DI validation in Development, the developer exception page in Development, HTTPS redirection support, static web assets |
| `WebApplication.CreateSlimBuilder(args)` | minimal defaults for AOT: no IIS, no HTTPS configuration from `appsettings`, no regex route constraints |
| `WebApplication.CreateEmptyBuilder(options)` | nothing at all; you add Kestrel and routing yourself |
| `builder.Services`, `.Configuration`, `.Logging`, `.Environment` | as in [guide 06](06-hosting-di-config-logging.md) |
| `builder.WebHost.ConfigureKestrel(...)` | server options ([section 26](#26-kestrel-https-and-http2-and-http3)) |
| `app.Use...()` | add middleware ([section 2](#2-the-request-pipeline-and-middleware)) |
| `app.Map{Get,Post,Put,Delete,Patch,Methods}(...)` | add minimal API endpoints |
| `app.MapControllers()`, `app.MapHub<T>()`, `app.MapGrpcService<T>()`, `app.MapHealthChecks()` | other endpoint types |
| `app.Run(url)` / `await app.RunAsync()` | start and block until shutdown |
| `app.Urls`, `app.Lifetime`, `app.Services`, `app.Logger` | runtime information |

The URL can also come from configuration: `--urls http://0.0.0.0:8080`, the `ASPNETCORE_URLS` variable, `ASPNETCORE_HTTP_PORTS=8080` (the default in the official container images), or the `Kestrel:Endpoints` section. Without any of them, Kestrel listens on `http://localhost:5000`.

## 2. The request pipeline and middleware

A **middleware** is a component that receives the `HttpContext`, may do work before and after the rest of the pipeline, and decides whether to call the **next** middleware. The pipeline is the ordered list of middleware; the endpoint (your handler) runs at the end of it:

```text
request  ─► ExceptionHandler ─► HttpsRedirection ─► Routing ─► Authentication ─► Authorization ─► Endpoint
response ◄─        ◄──                ◄──              ◄──             ◄──                ◄──          ◄──
```

Each middleware sees the request on the way in and the response on the way out, in reverse order. **Order matters**: authentication must run before authorization, the exception handler must be first to catch everything, CORS must run before the endpoint writes a response.

### Inline middleware and the order of execution

```csharp
// file: pipeline/order.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false

var app = WebApplication.Create(args);

app.Use(async (context, next) =>
{
    Console.WriteLine("mw A: before");
    await next(context);                       // call the rest of the pipeline
    Console.WriteLine($"mw A: after, status {context.Response.StatusCode}");
});

app.Use(async (context, next) =>
{
    Console.WriteLine("mw B: before");
    await next(context);
    Console.WriteLine("mw B: after");
});

// Terminal middleware for one path: does not call next, so it short-circuits.
app.Use(async (context, next) =>
{
    if (context.Request.Path == "/maintenance")
    {
        Console.WriteLine("mw C: short-circuit");
        context.Response.StatusCode = StatusCodes.Status503ServiceUnavailable;
        await context.Response.WriteAsync("Down for maintenance");
        return;                                // next is NOT called
    }
    await next(context);
});

app.MapGet("/orders", () =>
{
    Console.WriteLine("endpoint: /orders");
    return "orders";
});

app.Run("http://127.0.0.1:50710");
```

```console
$ cd pipeline
$ dotnet run order.cs > order.log 2>&1 &
$ curl -s -w "\n" http://127.0.0.1:50710/orders
orders
$ curl -s -w " %{http_code}\n" http://127.0.0.1:50710/maintenance
Down for maintenance 503
$ sleep 1; grep -E "^(mw|endpoint)" order.log
mw A: before
mw B: before
endpoint: /orders
mw B: after
mw A: after, status 200
mw A: before
mw B: before
mw C: short-circuit
mw B: after
mw A: after, status 503
```

The output is the "onion": A and B wrap the endpoint; for `/maintenance` middleware C answered and nothing after it ran (but A and B still saw the response on the way out).

Rules:

- **Do not write to the response after calling `next`** if the endpoint may already have started the response: headers are sent with the first byte of the body, so `context.Response.Headers[...] = ...` then throws *Headers are read-only, response has already started*. Use `context.Response.OnStarting(...)` to change headers just before they are sent.
- `app.Run(handler)` (with a `RequestDelegate`) adds terminal middleware; `app.Map("/path", branch => ...)` and `app.MapWhen(predicate, ...)` create a separate branch of the pipeline; `app.UseWhen(...)` runs extra middleware conditionally and rejoins the main pipeline.

### Middleware classes

For anything non-trivial, write a class. A **convention-based** middleware has a constructor that takes `RequestDelegate next` (plus singleton dependencies) and an `InvokeAsync(HttpContext, ...)` method whose extra parameters are resolved **per request** (so scoped services go there):

```csharp
// file: pipeline/classes.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddScoped<RequestContext>();
builder.Services.AddTransient<TenantMiddleware>();       // IMiddleware must be registered

var app = builder.Build();
app.UseMiddleware<CorrelationIdMiddleware>();             // convention-based
app.UseMiddleware<TenantMiddleware>();                   // factory-based (IMiddleware)

app.MapGet("/whoami", (RequestContext ctx) => $"tenant={ctx.Tenant} correlation={ctx.CorrelationId}");
app.Run("http://127.0.0.1:50711");

class RequestContext
{
    public string CorrelationId { get; set; } = "";
    public string Tenant { get; set; } = "";
}

// Convention-based: created ONCE (singleton-like). Scoped services go into InvokeAsync parameters.
class CorrelationIdMiddleware(RequestDelegate next)
{
    const string Header = "X-Correlation-Id";

    public async Task InvokeAsync(HttpContext context, RequestContext requestContext)
    {
        var id = context.Request.Headers[Header].FirstOrDefault() ?? "generated-123";
        requestContext.CorrelationId = id;
        context.Response.OnStarting(() =>                // set the header just before it is sent
        {
            context.Response.Headers[Header] = id;
            return Task.CompletedTask;
        });
        await next(context);
    }
}

// Factory-based: resolved from DI for every request, so it can have scoped constructor dependencies.
class TenantMiddleware(RequestContext requestContext) : IMiddleware
{
    public async Task InvokeAsync(HttpContext context, RequestDelegate next)
    {
        if (!context.Request.Headers.TryGetValue("X-Tenant", out var tenant))
        {
            context.Response.StatusCode = 400;
            await context.Response.WriteAsync("X-Tenant header required");
            return;
        }
        requestContext.Tenant = tenant!;
        await next(context);
    }
}
```

```console
$ cd pipeline
$ dotnet run classes.cs &
$ curl -s -i -H "X-Tenant: acme" -H "X-Correlation-Id: c-42" http://127.0.0.1:50711/whoami
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Date: <any>
Server: Kestrel
Transfer-Encoding: chunked
X-Correlation-Id: c-42

tenant=acme correlation=c-42
$ curl -s -w " %{http_code}\n" http://127.0.0.1:50711/whoami
X-Tenant header required 400
```

| Kind | Created | Constructor dependencies | Per-request dependencies |
|---|---|---|---|
| Inline `app.Use(...)` | once | captured variables | `context.RequestServices.GetRequiredService<T>()` |
| Convention-based class | **once**, at startup | singletons only | parameters of `InvokeAsync` |
| `IMiddleware` | per request, by DI | any lifetime (register the class) | constructor |

Injecting a scoped service into the constructor of a convention-based middleware is a captive dependency ([guide 06](06-hosting-di-config-logging.md)): the first request's instance would be reused forever.

### The recommended order of built-in middleware

`WebApplication` adds routing and endpoint execution for you; you only add the middleware you need, in this order:

```csharp
app.UseExceptionHandler();        // 1. first: catches exceptions from everything after it
app.UseHsts();                    // 2. production only: Strict-Transport-Security header
app.UseHttpsRedirection();        // 3. redirect http -> https
app.UseStaticFiles();             //    or app.MapStaticAssets() (endpoint-based, .NET 9+)
app.UseRouting();                 // 4. optional: WebApplication adds it implicitly at this point if you don't
app.UseCors();                    // 5. after routing, before auth
app.UseAuthentication();          // 6. who are you?
app.UseAuthorization();           // 7. may you? (needs the endpoint chosen by routing)
app.UseRateLimiter();             // 8. after auth if limits are per user
app.UseResponseCompression();     //    before middleware that writes bodies you want compressed
app.UseOutputCache();             //    after CORS and auth
app.MapGet(...);                  // endpoints
```

Most mistakes in ASP.NET Core configuration are ordering mistakes: `UseAuthorization()` before `UseAuthentication()` makes every user anonymous; `UseCors()` after an endpoint has written a response has no effect.

### Short-circuiting routing: `[ShortCircuit]`

Some endpoints (health probes, `robots.txt`) need no authentication, CORS or logging middleware. `.ShortCircuit()` (since .NET 8) runs such an endpoint immediately after routing and skips the rest of the pipeline. .NET 11 adds the equivalent `[ShortCircuit]` attribute, which also works on controller actions:

```csharp
// file: pipeline/shortcircuit.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using Microsoft.AspNetCore.Routing;

var app = WebApplication.Create(args);
app.UseRouting();
app.Use(async (context, next) =>        // stands in for authentication, logging, ...
{
    context.Response.Headers["X-Passed-Middleware"] = "yes";
    await next(context);
});

app.MapGet("/health", [ShortCircuit] () => "Healthy");     // .NET 11 attribute
app.MapGet("/robots.txt", () => "User-agent: *").ShortCircuit();  // .NET 8+ convention
app.MapGet("/orders", () => "orders");
app.Run("http://127.0.0.1:50712");
```

```console
$ cd pipeline
$ dotnet run shortcircuit.cs &
$ curl -s -D - -o /dev/null http://127.0.0.1:50712/orders | grep -i x-passed
X-Passed-Middleware: yes
$ curl -s -D - -o /dev/null http://127.0.0.1:50712/health | grep -i -c x-passed || true
0
$ curl -s -D - -o /dev/null http://127.0.0.1:50712/robots.txt | grep -i -c x-passed || true
0
```

The middleware's header is present for `/orders` and absent (count 0) for the short-circuited endpoints. Short-circuiting needs an explicit `app.UseRouting()` before the middleware you want to skip, because routing must choose the endpoint first.

## 3. Routing

**Routing** matches the request's path and method against **route templates** and picks one endpoint. Templates contain literal segments and **route parameters** in braces.

| Template | Matches | Notes |
|---|---|---|
| `/orders/{id}` | `/orders/42`, `/orders/abc` | any non-empty segment |
| `/orders/{id:int}` | `/orders/42` | **constraint**: only integers |
| `/orders/{id:guid}` | `/orders/0193...` | |
| `/files/{name}.{ext}` | `/files/report.pdf` | several parameters in one segment |
| `/orders/{page:int=1}` | `/orders`, `/orders/3` | default value |
| `/search/{term?}` | `/search`, `/search/books` | optional |
| `/docs/{**path}` | `/docs/a/b/c.md` | catch-all, keeps `/` unencoded |
| `/codes/{code:regex(^[A-Z]{{3}}$)}` | `/codes/EUR` | regex constraint (braces doubled) |

Built-in constraints: `int`, `long`, `bool`, `datetime`, `decimal`, `double`, `float`, `guid`, `min(n)`, `max(n)`, `range(a,b)`, `minlength(n)`, `maxlength(n)`, `length(n)`, `length(a,b)`, `alpha`, `regex(...)`, `required`, `file`, `nonfile`. **Constraints are for disambiguating routes, not for validation**: a request that fails a constraint gets 404 (no route matched), not 400. Validate input in the handler or with validation ([section 6](#6-endpoint-filters-and-validation)).

```csharp
// file: routing/routes.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false

var app = WebApplication.Create(args);

app.MapGet("/orders/{id:int}", (int id) => $"order by number {id}");
app.MapGet("/orders/{id:guid}", (Guid id) => $"order by id {id}");
app.MapGet("/orders/{code:regex(^ORD-[0-9]{{4}}$)}", (string code) => $"order by code {code}");
app.MapGet("/orders/recent/{count:int:range(1,50)=10}", (int count) => $"{count} recent orders");
app.MapGet("/docs/{**path}", (string path) => $"doc path: {path}");
app.MapGet("/search/{term?}", (string? term) => term is null ? "no term" : $"search: {term}");

// Literal segments beat parameters: /orders/export is not treated as an {id}.
app.MapGet("/orders/export", () => "export");

// Several methods on one endpoint, and named routes for link generation.
app.MapMethods("/orders/{id:int}/cancel", ["POST", "PUT"], (int id) => $"cancelled {id}");
app.MapGet("/customers/{customerId:int}/orders", (int customerId) => $"orders of {customerId}")
   .WithName("CustomerOrders");

app.MapGet("/links", (LinkGenerator links, HttpContext http) => new
{
    path = links.GetPathByName("CustomerOrders", new { customerId = 7 }),
    uri = links.GetUriByName(http, "CustomerOrders", new { customerId = 7, page = 2 }),  // extra values -> query
});

app.Run("http://127.0.0.1:50715");
```

```console
$ cd routing
$ dotnet run routes.cs &
$ curl -s -w "\n" http://127.0.0.1:50715/orders/42
order by number 42
$ for p in orders/0193a5c2-7d1e-7b2a-9c4f-123456789abc orders/ORD-1234 orders/ORD-12 orders/recent orders/recent/5 orders/recent/99 orders/export docs/guides/06/intro.md search search/books; do printf "%-48s -> " "/$p"; curl -s -w " (%{http_code})\n" http://127.0.0.1:50715/$p; done
/orders/0193a5c2-7d1e-7b2a-9c4f-123456789abc     -> order by id 0193a5c2-7d1e-7b2a-9c4f-123456789abc (200)
/orders/ORD-1234                                 -> order by code ORD-1234 (200)
/orders/ORD-12                                   ->  (404)
/orders/recent                                   -> 10 recent orders (200)
/orders/recent/5                                 -> 5 recent orders (200)
/orders/recent/99                                ->  (404)
/orders/export                                   -> export (200)
/docs/guides/06/intro.md                         -> doc path: guides/06/intro.md (200)
/search                                          -> no term (200)
/search/books                                    -> search: books (200)
$ curl -s -X PUT -w "\n" http://127.0.0.1:50715/orders/42/cancel
cancelled 42
$ curl -s -w "\n" http://127.0.0.1:50715/links
{"path":"/customers/7/orders","uri":"http://127.0.0.1:50715/customers/7/orders?page=2"}
```

Generate URLs with `LinkGenerator` (or `Results.CreatedAtRoute`, [section 5](#5-responses-typedresults-json-and-content-negotiation)) instead of building strings: the link stays correct when the template changes.

### Route groups

`MapGroup` creates a prefix shared by many endpoints, and lets you apply **conventions** (authorization, filters, OpenAPI tags, rate limiting, CORS) once for the whole group. Groups nest.

```csharp
// file: routing/groups.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false

var app = WebApplication.Create(args);

RouteGroupBuilder api = app.MapGroup("/api/v1")
    .AddEndpointFilter(async (ctx, next) =>              // applies to every endpoint below
    {
        ctx.HttpContext.Response.Headers["X-Api-Version"] = "1";
        return await next(ctx);
    });

RouteGroupBuilder orders = api.MapGroup("/orders").WithTags("Orders");
orders.MapGet("/", () => "all orders");
orders.MapGet("/{id:int}", (int id) => $"order {id}");
orders.MapPost("/", () => Results.Created("/api/v1/orders/1", null));

api.MapGroup("/customers").MapGet("/{id:int}", (int id) => $"customer {id}");

app.Run("http://127.0.0.1:50716");
```

```console
$ cd routing
$ dotnet run groups.cs &
$ curl -s -i http://127.0.0.1:50716/api/v1/orders/5
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Date: <any>
Server: Kestrel
Transfer-Encoding: chunked
X-Api-Version: 1

order 5
$ curl -s -w "\n" http://127.0.0.1:50716/api/v1/customers/9
customer 9
```

In real code, put each group in its own static class with an extension method (`app.MapOrders()`), so `Program.cs` stays short. The complete example in [section 28](#28-complete-example-the-orders-service-api) does that.

### HTTP QUERY

.NET 11 recognizes the new HTTP `QUERY` method (a safe, idempotent request that carries a body, for complex searches): map it with `app.MapMethods("/search", ["QUERY"], ...)`, and the OpenAPI generator describes it. Clients and proxies must support the method too, so treat it as an option for internal APIs for now.

## 4. Parameter binding

A minimal API handler is any delegate. ASP.NET Core inspects its parameters and decides where each value comes from. This is **parameter binding**. The rules, in order:

1. Parameters with an explicit attribute: `[FromRoute]`, `[FromQuery]`, `[FromHeader]`, `[FromBody]`, `[FromForm]`, `[FromServices]`, `[FromKeyedServices]`, `[AsParameters]`.
2. **Special types**: `HttpContext`, `HttpRequest`, `HttpResponse`, `CancellationToken` (`RequestAborted`), `ClaimsPrincipal` (`User`), `Stream`/`PipeReader` (the raw body), `IFormFile`, `IFormFileCollection`, `IFormCollection`.
3. Types with a static `BindAsync(HttpContext, ...)` method: custom binding from the whole request.
4. A name that matches a **route parameter** → from the route.
5. Simple types (`string`, numbers, `Guid`, `DateOnly`, enums, anything with a static `TryParse`) and arrays of them → from the **query string**.
6. A type registered in **DI** → from services.
7. Anything else (a complex type) → from the **JSON body**. Only one parameter can come from the body.

```csharp
// file: binding/bind.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using System.Globalization;
using System.Reflection;
using Microsoft.AspNetCore.Mvc;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddSingleton(TimeProvider.System);
builder.Services.AddKeyedSingleton<IPricing, StandardPricing>("standard");
var app = builder.Build();

// Route + query (simple types, arrays, optional with default) + header.
app.MapGet("/orders/{id:int}", (
    int id,                                         // route
    string? currency,                               // query, optional (nullable)
    int page = 1,                                   // query, optional (default value)
    [FromQuery(Name = "tag")] string[]? tags = null, // query array: ?tag=a&tag=b
    [FromHeader(Name = "X-Tenant")] string tenant = "none") =>
    $"id={id} currency={currency ?? "-"} page={page} tags=[{string.Join(",", tags ?? [])}] tenant={tenant}");

// A required query parameter (non-nullable, no default): missing -> 400.
app.MapGet("/search", (string q) => $"searching {q}");

// JSON body + service + keyed service + CancellationToken.
app.MapPost("/orders", (CreateOrderRequest request, TimeProvider clock,
                        [FromKeyedServices("standard")] IPricing pricing, CancellationToken ct) =>
    $"{request.Items.Count} items for {request.CustomerId}, total {pricing.Total(request)}");

// [AsParameters]: group many parameters into one type (each property follows the same rules).
app.MapGet("/customers/{customerId:int}/orders", ([AsParameters] OrderQuery query) =>
    $"customer={query.CustomerId} status={query.Status} from={query.From:yyyy-MM-dd} size={query.PageSize}");

// Custom types: TryParse (from a single string) and BindAsync (from the whole request).
app.MapGet("/area/{box}", (BoundingBox box) => $"box {box}");
app.MapGet("/paging", (Paging paging) => $"page {paging.Page} of size {paging.Size}");

// Form values (antiforgery is disabled here because a curl client has no token; see section 10).
app.MapPost("/feedback", ([FromForm] string name, [FromForm] int rating) => $"{name} rated {rating}")
   .DisableAntiforgery();

app.Run("http://127.0.0.1:50720");

public record OrderItemRequest(string Sku, int Quantity, decimal UnitPrice);
public record CreateOrderRequest(Guid CustomerId, List<OrderItemRequest> Items);
public enum OrderStatus { New, Paid, Shipped, Cancelled }

public record OrderQuery(int CustomerId, OrderStatus? Status, DateOnly? From, int PageSize = 20);

public interface IPricing { decimal Total(CreateOrderRequest r); }
class StandardPricing : IPricing { public decimal Total(CreateOrderRequest r) => r.Items.Sum(i => i.Quantity * i.UnitPrice); }

// "1,2,3,4" -> BoundingBox via TryParse
public record BoundingBox(double X1, double Y1, double X2, double Y2)
{
    public static bool TryParse(string? value, IFormatProvider? provider, out BoundingBox? result)
    {
        result = null;
        var p = value?.Split(',');
        if (p is not { Length: 4 }) return false;
        var d = p.Select(x => double.Parse(x, CultureInfo.InvariantCulture)).ToArray();
        result = new BoundingBox(d[0], d[1], d[2], d[3]);
        return true;
    }
}

// Paging from two query values with defaults, via BindAsync
public record Paging(int Page, int Size)
{
    public static ValueTask<Paging?> BindAsync(HttpContext http, ParameterInfo parameter)
    {
        int.TryParse(http.Request.Query["page"], out var page);
        int.TryParse(http.Request.Query["size"], out var size);
        return ValueTask.FromResult<Paging?>(new Paging(Math.Max(page, 1), size is > 0 and <= 100 ? size : 25));
    }
}
```

```console
$ cd binding
$ dotnet run bind.cs &
$ curl -s -w "\n" "http://127.0.0.1:50720/orders/42"
id=42 currency=- page=1 tags=[] tenant=none
$ curl -s -w "\n" -H "X-Tenant: acme" "http://127.0.0.1:50720/orders/42?currency=EUR&page=3&tag=urgent&tag=gift"
id=42 currency=EUR page=3 tags=[urgent,gift] tenant=acme
$ curl -s -o /dev/null -w "%{http_code}\n" "http://127.0.0.1:50720/orders/42?page=three"
400
$ curl -s -o /dev/null -w "%{http_code}\n" "http://127.0.0.1:50720/search"
400
$ curl -s -w "\n" -X POST http://127.0.0.1:50720/orders -H "Content-Type: application/json" -d '{"customerId":"7d3f1c2e-0000-0000-0000-000000000001","items":[{"sku":"BOOK-1","quantity":2,"unitPrice":15.0}]}'
1 items for 7d3f1c2e-0000-0000-0000-000000000001, total 30.0
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST http://127.0.0.1:50720/orders -H "Content-Type: application/json" -d '{"customerId": 42'
400
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST http://127.0.0.1:50720/orders -d 'customerId=1'
415
$ curl -s -w "\n" "http://127.0.0.1:50720/customers/7/orders?status=Paid&from=2026-12-01"
customer=7 status=Paid from=2026-12-01 size=20
$ curl -s -w "\n" "http://127.0.0.1:50720/area/1,2,3.5,4"
box BoundingBox { X1 = 1, Y1 = 2, X2 = 3.5, Y2 = 4 }
$ curl -s -w "\n" "http://127.0.0.1:50720/paging?page=2&size=500"
page 2 of size 25
$ curl -s -w "\n" -X POST http://127.0.0.1:50720/feedback -d "name=Ada&rating=5"
Ada rated 5
```

What the failures mean:

- A value that cannot be converted (`page=three`), a missing required parameter (`/search` without `q`), and malformed JSON all produce **400 Bad Request** with an empty body by default. In the `Development` environment, the exception that explains why is thrown and shown on the developer exception page instead (`RouteHandlerOptions.ThrowOnBadRequest`). [Section 7](#7-errors-problemdetails-exception-handlers-and-status-code-pages) turns these into `ProblemDetails` responses.
- A body with the wrong content type (`application/x-www-form-urlencoded` for a JSON parameter) gives **415 Unsupported Media Type**.
- Nullability decides "required": `string? currency` and `int page = 1` are optional, `string q` is required. This is why nullable reference types matter in ASP.NET Core.
- JSON property names are matched case-insensitively (`customerId` → `CustomerId`), and enums are bound from their names in the query string.

> **Java comparison.** `[FromRoute]`, `[FromQuery]`, `[FromHeader]`, `[FromBody]` are Spring's `@PathVariable`, `@RequestParam`, `@RequestHeader`, `@RequestBody`. The difference is that minimal APIs infer the source for you in most cases, so attributes are the exception rather than the rule.

## 5. Responses: TypedResults, JSON and content negotiation

A handler's return value becomes the response:

| Return type | Response |
|---|---|
| `string` | `200`, `text/plain; charset=utf-8` |
| any other object (`T`, `Task<T>`, `ValueTask<T>`) | `200`, JSON |
| `IAsyncEnumerable<T>` | `200`, a JSON array **streamed** element by element |
| `IResult` (`Results.*`, `TypedResults.*`) | whatever the result writes: status code, headers, body |
| `void` / `Task` | `200` with an empty body |

### `Results` vs `TypedResults`

Both static classes create `IResult` objects (`Ok`, `Created`, `NotFound`, `BadRequest`, `NoContent`, `Problem`, `ValidationProblem`, `File`, `Stream`, `Redirect`, `StatusCode`, ...). The difference is the return type:

- `Results.Ok(order)` returns `IResult`: OpenAPI cannot see what the body is.
- `TypedResults.Ok(order)` returns `Ok<OrderResponse>`: the concrete type carries the status code and body type, so OpenAPI metadata is inferred, and unit tests can assert on the type.

When a handler can return different results, declare them with the union-like **`Results<T1, T2, ...>`** type (up to six cases). The compiler checks that you only return one of the declared types, and OpenAPI documents all of them.

```csharp
// file: responses/typed.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using System.Text.Json.Serialization;
using Microsoft.AspNetCore.Http.HttpResults;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();

// JSON options for minimal APIs (controllers have their own, see section 8).
builder.Services.ConfigureHttpJsonOptions(o =>
{
    o.SerializerOptions.Converters.Add(new JsonStringEnumConverter());             // "Paid" instead of 1
    o.SerializerOptions.DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull;
});
builder.Services.AddSingleton<OrderStore>();
var app = builder.Build();

app.MapGet("/orders/{id:int}", Results<Ok<OrderResponse>, NotFound> (int id, OrderStore store) =>
    store.Find(id) is { } order ? TypedResults.Ok(order) : TypedResults.NotFound())
   .WithName("GetOrder");

app.MapPost("/orders", Results<CreatedAtRoute<OrderResponse>, BadRequest<string>> (CreateOrder req, OrderStore store) =>
{
    if (req.Quantity <= 0) return TypedResults.BadRequest("Quantity must be positive");
    var order = store.Add(req);
    return TypedResults.CreatedAtRoute(order, "GetOrder", new { id = order.Number });   // 201 + Location header
});

app.MapDelete("/orders/{id:int}", Results<NoContent, NotFound> (int id, OrderStore store) =>
    store.Remove(id) ? TypedResults.NoContent() : TypedResults.NotFound());

// IAsyncEnumerable<T>: streamed JSON array.
app.MapGet("/orders", (OrderStore store) => store.StreamAll());

// A custom IResult: CSV export.
app.MapGet("/orders.csv", (OrderStore store) => new CsvResult(store.All()));

app.Run("http://127.0.0.1:50725");

public enum OrderStatus { New, Paid, Shipped, Cancelled }
public record CreateOrder(string Sku, int Quantity, string? Note);
public record OrderResponse(int Number, string Sku, int Quantity, OrderStatus Status, string? Note);

public class OrderStore
{
    readonly List<OrderResponse> orders = [new(1, "BOOK-1", 2, OrderStatus.Paid, null)];
    public OrderResponse? Find(int n) => orders.FirstOrDefault(o => o.Number == n);
    public OrderResponse Add(CreateOrder r)
    {
        var o = new OrderResponse(orders.Count + 1, r.Sku, r.Quantity, OrderStatus.New, r.Note);
        orders.Add(o);
        return o;
    }
    public bool Remove(int n) => orders.RemoveAll(o => o.Number == n) > 0;
    public IReadOnlyList<OrderResponse> All() => orders;
    public async IAsyncEnumerable<OrderResponse> StreamAll()
    {
        foreach (var o in orders) { await Task.Yield(); yield return o; }
    }
}

class CsvResult(IEnumerable<OrderResponse> rows) : IResult
{
    public async Task ExecuteAsync(HttpContext http)
    {
        http.Response.ContentType = "text/csv";
        http.Response.Headers.ContentDisposition = "attachment; filename=orders.csv";
        await http.Response.WriteAsync("number,sku,quantity,status\n");
        foreach (var r in rows)
            await http.Response.WriteAsync($"{r.Number},{r.Sku},{r.Quantity},{r.Status}\n");
    }
}
```

```console
$ cd responses
$ dotnet run typed.cs &
$ curl -s -w "\n" http://127.0.0.1:50725/orders/1
{"number":1,"sku":"BOOK-1","quantity":2,"status":"Paid"}
$ curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:50725/orders/99
404
$ curl -s -i -X POST http://127.0.0.1:50725/orders -H "Content-Type: application/json" -d '{"sku":"PEN-3","quantity":5,"note":"gift"}'
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8
Date: <any>
Server: Kestrel
Location: http://127.0.0.1:50725/orders/2
Transfer-Encoding: chunked

{"number":2,"sku":"PEN-3","quantity":5,"status":"New","note":"gift"}
$ curl -s -w " %{http_code}\n" -X POST http://127.0.0.1:50725/orders -H "Content-Type: application/json" -d '{"sku":"PEN-3","quantity":0}'
"Quantity must be positive" 400
$ curl -s -w "\n" http://127.0.0.1:50725/orders
[{"number":1,"sku":"BOOK-1","quantity":2,"status":"Paid"},{"number":2,"sku":"PEN-3","quantity":5,"status":"New","note":"gift"}]
$ curl -s http://127.0.0.1:50725/orders.csv
number,sku,quantity,status
1,BOOK-1,2,Paid
2,PEN-3,5,New
$ curl -s -o /dev/null -w "%{http_code}\n" -X DELETE http://127.0.0.1:50725/orders/2
204
```

Notes on the output:

- JSON uses **camelCase** property names by default (`JsonSerializerDefaults.Web`); enums became strings because of `JsonStringEnumConverter`; `note` is missing from order 1 because nulls are skipped.
- `CreatedAtRoute` produced `201 Created` with a `Location` header built from the named route.
- `BadRequest<string>` writes the string as a JSON string (`"Quantity must be positive"`). For error bodies, prefer `ProblemDetails` ([section 7](#7-errors-problemdetails-exception-handlers-and-status-code-pages)).

### Content negotiation

**Content negotiation** means choosing the response format from the request's `Accept` header. **Minimal APIs do not negotiate**: objects are always written as JSON, whatever the client asks for. If you need XML, CSV or another format chosen by `Accept`, either write the result yourself (as `CsvResult` above, switching on `http.Request.Headers.Accept`) or use controllers, which have pluggable *output formatters* ([section 8](#8-controllers)).

```console
$ cd responses
$ dotnet run typed.cs &
$ curl -s -H "Accept: application/xml" -w " %{content_type}\n" http://127.0.0.1:50725/orders/1
{"number":1,"sku":"BOOK-1","quantity":2,"status":"Paid"} application/json; charset=utf-8
```

The client asked for XML and got JSON with status 200. Controllers with `options.ReturnHttpNotAcceptable = true` would answer `406 Not Acceptable` instead.

### Union types in request and response bodies (.NET 11)

C# 15 adds **union types** (`union Name(A, B, ...)`: a value that is one of several types). `System.Text.Json` in .NET 11 serializes a union as its current case, without a wrapper, and ASP.NET Core 11 supports unions in request and response bodies (not in route, query, header or form binding):

```csharp
// file: responses/unions.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false

var app = WebApplication.Create(args);
app.MapGet("/quantity/{raw}", (string raw) =>
    int.TryParse(raw, out var n) ? new QuantityOrText(n) : new QuantityOrText(raw));
app.Run("http://127.0.0.1:50726");

public union QuantityOrText(int, string);
```

```console
$ cd responses
$ dotnet run unions.cs &
$ curl -s -w "\n" http://127.0.0.1:50726/quantity/42
42
$ curl -s -w "\n" http://127.0.0.1:50726/quantity/many
"many"
```

`42` was written as a JSON number and `many` as a JSON string: the active case, with no `{"value": ...}` wrapper. [Guide 01](01-csharp-language.md) covers union types and [guide 02](02-base-class-library.md) their JSON options (`[JsonUnion]`, type classifiers for reading).

## 6. Endpoint filters and validation

### Endpoint filters

An **endpoint filter** wraps the execution of a minimal API handler, like middleware, but runs **after** binding: it sees the bound arguments and the endpoint's metadata, and it can change the result. Use filters for cross-cutting concerns that need the handler's arguments (validation, auditing, idempotency keys); use middleware for concerns about the raw HTTP request.

```csharp
// file: filters/filters.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
var app = builder.Build();

app.MapPost("/orders/{id:int}/notes", (int id, Note note) => $"note added to order {id}: {note.Text}")
    // 1. inline filter: runs first (outermost)
    .AddEndpointFilter(async (ctx, next) =>
    {
        Console.WriteLine($"filter 1 before; arguments: {string.Join(", ", ctx.Arguments)}");
        var result = await next(ctx);
        Console.WriteLine($"filter 1 after; result: {result}");
        return result;
    })
    // 2. a filter class
    .AddEndpointFilter<ForbidSwearingFilter>();

app.Run("http://127.0.0.1:50730");

public record Note(string Text);

class ForbidSwearingFilter : IEndpointFilter
{
    public async ValueTask<object?> InvokeAsync(EndpointFilterInvocationContext ctx, EndpointFilterDelegate next)
    {
        var note = ctx.GetArgument<Note>(1);                     // by position in the handler's parameter list
        if (note.Text.Contains("darn", StringComparison.OrdinalIgnoreCase))
        {
            Console.WriteLine("filter 2 short-circuits");
            return TypedResults.BadRequest(new { error = "Please be polite" });   // handler not called
        }
        return await next(ctx);
    }
}
```

```console
$ cd filters
$ dotnet run filters.cs > filters.log &
$ curl -s -w "\n" -X POST http://127.0.0.1:50730/orders/7/notes -H "Content-Type: application/json" -d '{"text":"leave at the door"}'
note added to order 7: leave at the door
$ curl -s -w " %{http_code}\n" -X POST http://127.0.0.1:50730/orders/7/notes -H "Content-Type: application/json" -d '{"text":"darn late again"}'
{"error":"Please be polite"} 400
$ sleep 1; cat filters.log
filter 1 before; arguments: 7, Note { Text = leave at the door }
filter 1 after; result: note added to order 7: leave at the door
filter 1 before; arguments: 7, Note { Text = darn late again }
filter 2 short-circuits
filter 1 after; result: Microsoft.AspNetCore.Http.HttpResults.BadRequest`1[<>f__AnonymousType0`1[System.String]]
```

Filters run in the order they are added, each wrapping the next, and they can be added to a route group to apply to many endpoints. `AddEndpointFilterFactory` lets a filter inspect the handler's signature once at startup (for example, "only add the filter if a parameter of type `Note` exists") and skip the cost on other endpoints. In .NET 11, filters also run when **parameter binding fails**, so a filter can observe and reshape those 400 responses (this is a behavior change: an existing filter that assumed valid arguments may now see a failed binding).

### Built-in validation for minimal APIs

Since .NET 10, minimal APIs validate parameters with the `System.ComponentModel.DataAnnotations` attributes, using a **source generator** (no reflection at run time, AOT-friendly). You turn it on with one line. Invalid requests get a **400** with a `ValidationProblemDetails` body before your handler runs.

```csharp
// file: validation/validate.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using System.ComponentModel.DataAnnotations;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddValidation();                 // enables validation for all minimal API endpoints
var app = builder.Build();

app.MapPost("/orders", (CreateOrderRequest request) => TypedResults.Ok($"accepted {request.Items.Count} items"));

// Parameters from route/query are validated too.
app.MapGet("/orders", ([Range(1, 100)] int pageSize = 20) => $"page size {pageSize}");

// Opt out per endpoint.
app.MapPost("/drafts", (CreateOrderRequest request) => "draft saved, not validated").DisableValidation();

app.Run("http://127.0.0.1:50731");

public record CreateOrderRequest(
    [Required] Guid? CustomerId,
    [MinLength(1), MaxLength(10)] List<OrderItemRequest> Items,
    [EmailAddress] string? NotifyEmail) : IValidatableObject
{
    // Cross-field rules: IValidatableObject runs after the attributes succeed.
    public IEnumerable<ValidationResult> Validate(ValidationContext context)
    {
        if (Items.Sum(i => i.Quantity * i.UnitPrice) > 10_000)
            yield return new ValidationResult("Orders above 10000 need a sales contract.", [nameof(Items)]);
    }
}

public record OrderItemRequest(
    [Required, RegularExpression("^[A-Z]+-[0-9]+$")] string Sku,
    [Range(1, 999)] int Quantity,
    [Range(typeof(decimal), "0.01", "100000")] decimal UnitPrice);
```

```console
$ cd validation
$ dotnet run validate.cs &
$ curl -s -w "\n" -X POST http://127.0.0.1:50731/orders -H "Content-Type: application/json" -d '{"customerId":"7d3f1c2e-0000-0000-0000-000000000001","items":[{"sku":"BOOK-1","quantity":2,"unitPrice":15}]}'
"accepted 1 items"
$ curl -s -X POST http://127.0.0.1:50731/orders -H "Content-Type: application/json" -d '{"items":[{"sku":"book","quantity":0,"unitPrice":15}],"notifyEmail":"not-an-email"}' | python3 -m json.tool
{
    "title": "One or more validation errors occurred.",
    "status": 400,
    "errors": {
        "CustomerId": [
            "The CustomerId field is required."
        ],
        "Items[0].Sku": [
            "The field Sku must match the regular expression '^[A-Z]+-[0-9]+$'."
        ],
        "Items[0].Quantity": [
            "The field Quantity must be between 1 and 999."
        ],
        "NotifyEmail": [
            "The NotifyEmail field is not a valid e-mail address."
        ]
    }
}
$ curl -s -w " %{http_code}\n" -X POST http://127.0.0.1:50731/orders -H "Content-Type: application/json" -d '{"customerId":"7d3f1c2e-0000-0000-0000-000000000001","items":[{"sku":"CAR-1","quantity":1,"unitPrice":25000}]}'
{"title":"One or more validation errors occurred.","status":400,"errors":{"Items":["Orders above 10000 need a sales contract."]}} 400
$ curl -s -w " %{http_code}\n" "http://127.0.0.1:50731/orders?pageSize=500"
{"title":"One or more validation errors occurred.","status":400,"errors":{"pageSize":["The field pageSize must be between 1 and 100."]}} 400
$ curl -s -w "\n" -X POST http://127.0.0.1:50731/drafts -H "Content-Type: application/json" -d '{"items":[]}'
draft saved, not validated
```

What to notice:

- `TypedResults.Ok("...")` with a string writes a JSON string (with quotes); returning the plain `string` would give `text/plain`.
- The error body is a `ValidationProblemDetails` (`title`, `status`, `errors`). It has no `type` and no `traceId` because this app did not call `AddProblemDetails()`; [section 7](#7-errors-problemdetails-exception-handlers-and-status-code-pages) adds them.
- The error keys are **paths** into the object (`Items[0].Sku`), so a client can show the message next to the right field. Nested objects and collections are validated recursively.
- `IValidatableObject.Validate` ran only for the third request, where all attribute checks passed.
- Query parameter attributes (`[Range]` on `pageSize`) work too.
- The source generator finds the types to validate from the handler parameters. A type used only indirectly (for example through `object` or polymorphism) can be marked with `[ValidatableType]`, and a property can be excluded with `[SkipValidation]`; in .NET 11 both attributes are no longer experimental.
- **.NET 11** adds asynchronous validation (derive from `AsyncValidationAttribute`, or implement `IAsyncValidatableObject`, for checks that need I/O such as "does this SKU exist?") and localized messages (`AddLocalization()` before `AddValidation()`).

On .NET 10 and 11 the same validation package (`Microsoft.Extensions.Validation`) is also used by Blazor forms. Controllers keep their own model validation ([section 8](#8-controllers)). Before .NET 10, minimal APIs had no built-in validation; people used endpoint filters with FluentValidation or the `MiniValidation` package, which you will still see in older code.

## 7. Errors: ProblemDetails, exception handlers and status code pages

HTTP APIs should report errors in a consistent, machine-readable format. **Problem Details** (RFC 9457, which replaced RFC 7807) is the standard JSON shape:

```json
{ "type": "https://...", "title": "Order not found", "status": 404, "detail": "Order 99 does not exist.", "instance": "/orders/99" }
```

with media type `application/problem+json` and any extra members you like (`traceId`, `errors`, ...). ASP.NET Core produces it in several places:

| Situation | Mechanism |
|---|---|
| You return an error from a handler | `TypedResults.Problem(...)`, `TypedResults.ValidationProblem(errors)` |
| An unhandled exception | `UseExceptionHandler()` + `IExceptionHandler` implementations |
| A bare status code with no body (404 from routing, 400 from binding, 401/403 from auth) | `UseStatusCodePages()` |
| All of the above, consistently | `AddProblemDetails()` registers `IProblemDetailsService`, which they all use |

```csharp
// file: errors/app.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Mvc;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();

builder.Services.AddProblemDetails(o =>
    o.CustomizeProblemDetails = ctx =>
    {
        ctx.ProblemDetails.Instance = $"{ctx.HttpContext.Request.Method} {ctx.HttpContext.Request.Path}";
        ctx.ProblemDetails.Extensions["service"] = "orders";
    });
builder.Services.AddExceptionHandler<DomainExceptionHandler>();   // tried in registration order
var app = builder.Build();

app.UseExceptionHandler();      // uses the IExceptionHandlers, then IProblemDetailsService as fallback
app.UseStatusCodePages();       // gives empty error responses (404, 405, ...) a ProblemDetails body

app.MapGet("/orders/{id:int}", (int id) => id == 1
    ? Results.Ok(new { id, status = "New" })
    : throw new OrderNotFoundException(id));

app.MapPost("/orders/{id:int}/ship", (int id) =>
    TypedResults.Problem(statusCode: 409, title: "Order cannot be shipped",
                         detail: $"Order {id} is not paid yet.", type: "https://errors.example.com/order-state"));

app.MapGet("/crash", string () => throw new InvalidOperationException("database password is hunter2"));

app.Run("http://127.0.0.1:50735");

public class OrderNotFoundException(int id) : Exception($"Order {id} does not exist.");

// Maps domain exceptions to specific status codes. Returning false passes the exception on.
public class DomainExceptionHandler(IProblemDetailsService problems) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext http, Exception exception, CancellationToken ct)
    {
        if (exception is not OrderNotFoundException) return false;

        http.Response.StatusCode = StatusCodes.Status404NotFound;
        return await problems.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = http,
            Exception = exception,
            ProblemDetails = new ProblemDetails { Title = "Order not found", Detail = exception.Message },
        });
    }
}
```

```console
$ cd errors
$ dotnet run app.cs &
$ curl -s -w "\n" http://127.0.0.1:50735/orders/1
{"id":1,"status":"New"}
$ curl -s -i http://127.0.0.1:50735/orders/99
HTTP/1.1 404 Not Found
Content-Type: application/problem+json
Date: <any>
Server: Kestrel
Cache-Control: no-cache,no-store
Expires: -1
Pragma: no-cache
Transfer-Encoding: chunked

{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.5","title":"Order not found","status":404,"detail":"Order 99 does not exist.","instance":"GET /orders/99","traceId":"<any>","service":"orders"}
$ curl -s -w "\n" -X POST http://127.0.0.1:50735/orders/5/ship
{"type":"https://errors.example.com/order-state","title":"Order cannot be shipped","status":409,"detail":"Order 5 is not paid yet.","instance":"POST /orders/5/ship","traceId":"<any>","service":"orders"}
$ curl -s -w " %{http_code}\n" http://127.0.0.1:50735/crash
{"type":"https://tools.ietf.org/html/rfc9110#section-15.6.1","title":"Internal Server Error","status":500,"instance":"GET /crash","traceId":"<any>","service":"orders"} 500
$ curl -s -w " %{http_code}\n" http://127.0.0.1:50735/no/such/route
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.5","title":"Not Found","status":404,"instance":"GET /no/such/route","traceId":"<any>","service":"orders"} 404
$ curl -s -w " %{http_code}\n" -X DELETE http://127.0.0.1:50735/orders/1
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.6","title":"Method Not Allowed","status":405,"instance":"DELETE /orders/1","traceId":"<any>","service":"orders"} 405
```

Observations:

- The unexpected exception (`/crash`) became a generic 500 **without the exception message**. That is deliberate: exception messages can contain secrets (here, a password). The exception is logged on the server instead (logging is cleared in this example).
- `UseStatusCodePages()` turned the empty 404 (no route) and 405 (wrong method) into Problem Details.
- `traceId` is added automatically. When the request has an `Activity` (ASP.NET Core creates one when logging or tracing is enabled, [section 24](#24-http-logging-opentelemetry-and-health-endpoints)) it is the W3C id of that activity; here logging was cleared, so it is `HttpContext.TraceIdentifier` (connection id and request number). Either way a client can report it and you can find the matching logs.
- `IExceptionHandler`s are tried in registration order; return `true` when you have written a response. They replace the older pattern of a custom try/catch middleware.

### The developer exception page

In the `Development` environment, `WebApplication` shows the **developer exception page** for unhandled exceptions (full stack trace, request details), unless you call `UseExceptionHandler()` yourself, which takes precedence. It is never active in other environments:

```csharp
// file: errors/dev.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
var app = builder.Build();
if (!app.Environment.IsDevelopment())
    app.UseExceptionHandler("/error");          // production: generic error, details only in the logs
app.MapGet("/error", () => Results.Problem());
app.MapGet("/crash", string () => throw new InvalidOperationException("database password is hunter2"));
app.Run("http://127.0.0.1:50736");
```

```console
$ cd errors
$ ASPNETCORE_ENVIRONMENT=Development dotnet run dev.cs &
$ curl -s -o dev.txt -w "%{http_code} %{content_type}\n" http://127.0.0.1:50736/crash
500 text/plain; charset=utf-8
$ head -1 dev.txt
System.InvalidOperationException: database password is hunter2
```

For clients that do not accept HTML (like `curl`), the page is plain text; a browser gets an HTML page. Note that it shows the exception message, password included: this is exactly why the page must never be enabled outside development. `UseExceptionHandler("/error")` is the older form that re-executes the request on an error path; `UseExceptionHandler()` without arguments plus `AddProblemDetails()` is the modern one.

### Exceptions for control flow?

Throwing `OrderNotFoundException` and mapping it centrally keeps handlers short, but exceptions are slow and invisible in the handler's signature. The alternative is returning results (`Results<Ok<OrderResponse>, NotFound>` or a `Result<T>` type, see [guide 12](12-architecture-and-design.md)). A common compromise: return results for expected outcomes (not found, conflict, validation), and let exceptions handle the unexpected.

## 8. Controllers

**Controllers** are the older, class-based programming model (ASP.NET Core MVC without views). An action is a public method of a class deriving from `ControllerBase`; attributes declare routes and binding sources. Controllers and minimal APIs run on the same routing, DI, authentication and OpenAPI infrastructure, and can live in the same app.

```csharp
// file: controllers/app.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddControllers(o =>
    {
        o.ReturnHttpNotAcceptable = true;               // 406 when Accept cannot be satisfied
        o.Filters.Add<TimingFilter>();                   // global filter
    })
    .AddXmlSerializerFormatters();                      // content negotiation: JSON and XML
builder.Services.AddSingleton<OrderStore>();
var app = builder.Build();
app.MapControllers();                                   // finds controllers in this assembly
app.Run("http://127.0.0.1:50740");

[ApiController]                                         // automatic 400s, binding inference, ProblemDetails
[Route("api/[controller]")]                             // [controller] = "Orders"
public class OrdersController(OrderStore store) : ControllerBase
{
    [HttpGet("{id:int}")]
    [ProducesResponseType<OrderDto>(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public ActionResult<OrderDto> Get(int id) =>
        store.Find(id) is { } order ? order : NotFound();      // implicit conversion to ActionResult<T>

    [HttpGet]
    public IEnumerable<OrderDto> List([FromQuery] string? status) =>
        store.All().Where(o => status is null || o.Status == status);

    [HttpPost]
    public ActionResult<OrderDto> Create(CreateOrderDto dto)   // [FromBody] inferred by [ApiController]
    {
        var order = store.Add(dto);
        return CreatedAtAction(nameof(Get), new { id = order.Id }, order);
    }

    [HttpPost("{id:int}/cancel")]
    [ServiceFilter<AuditFilter>]                         // a filter resolved from DI for this action
    public IActionResult Cancel(int id) => store.Find(id) is null ? NotFound() : NoContent();
}

public class OrderDto
{
    public int Id { get; set; }
    public string Sku { get; set; } = "";
    public int Quantity { get; set; }
    public string Status { get; set; } = "New";
}

public record CreateOrderDto([Required] string Sku, [Range(1, 999)] int Quantity);

public class OrderStore
{
    readonly List<OrderDto> orders = [new() { Id = 1, Sku = "BOOK-1", Quantity = 2, Status = "Paid" }];
    public OrderDto? Find(int id) => orders.FirstOrDefault(o => o.Id == id);
    public IEnumerable<OrderDto> All() => orders;
    public OrderDto Add(CreateOrderDto d)
    {
        var o = new OrderDto { Id = orders.Count + 1, Sku = d.Sku, Quantity = d.Quantity };
        orders.Add(o);
        return o;
    }
}

// An action filter: runs around every action (registered globally above).
public class TimingFilter : IActionFilter
{
    public void OnActionExecuting(ActionExecutingContext context) =>
        context.HttpContext.Response.Headers["X-Action"] = context.ActionDescriptor.DisplayName?.Split(' ')[0];
    public void OnActionExecuted(ActionExecutedContext context) { }
}

public class AuditFilter(ILogger<AuditFilter> log) : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(ActionExecutingContext context, ActionExecutionDelegate next)
    {
        log.LogInformation("Audit: {Action}", context.ActionDescriptor.DisplayName);
        await next();
    }
}
```

`AuditFilter` is used with `[ServiceFilter<AuditFilter>]`, so it must be registered; this version forgot, which is a good test of what happens:

```console
$ cd controllers
$ dotnet run app.cs &
$ curl -s -i http://127.0.0.1:50740/api/orders/1
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Date: <any>
Server: Kestrel
Transfer-Encoding: chunked
X-Action: OrdersController.Get

{"id":1,"sku":"BOOK-1","quantity":2,"status":"Paid"}
$ curl -s -H "Accept: application/xml" -w "\n" http://127.0.0.1:50740/api/orders/1
<OrderDto xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema"><Id>1</Id><Sku>BOOK-1</Sku><Quantity>2</Quantity><Status>Paid</Status></OrderDto>
$ curl -s -o /dev/null -w "%{http_code}\n" -H "Accept: text/csv" http://127.0.0.1:50740/api/orders/1
406
$ curl -s -w " %{http_code}\n" -X POST http://127.0.0.1:50740/api/orders -H "Content-Type: application/json" -d '{"sku":"","quantity":0}'
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.1","title":"One or more validation errors occurred.","status":400,"errors":{"Sku":["The Sku field is required."],"Quantity":["The field Quantity must be between 1 and 999."]},"traceId":"<any>"} 400
$ curl -s -D - -o /dev/null -X POST http://127.0.0.1:50740/api/orders -H "Content-Type: application/json" -d '{"sku":"PEN-3","quantity":5}' | grep -i -E "^(HTTP|Location)"
HTTP/1.1 201 Created
Location: http://127.0.0.1:50740/api/Orders/2
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST http://127.0.0.1:50740/api/orders/1/cancel
500
```

Reading the results:

- The JSON response carries the `X-Action` header written by the global `TimingFilter`.
- With `AddXmlSerializerFormatters()`, the same action returned **XML** when the client asked for it, and **406** for a format no formatter supports (because of `ReturnHttpNotAcceptable`). This is the content negotiation that minimal APIs do not have.
- Invalid input never reached `Create`: `[ApiController]` answered 400 with `ValidationProblemDetails`.
- `CreatedAtAction` built the `Location` from the `Get` action's route. The path segment is `Orders` with a capital O, taken from the class name by the `[controller]` token; `builder.Services.Configure<RouteOptions>(o => o.LowercaseUrls = true)` makes generated URLs lower-case.
- `cancel` failed with **500**: resolving `AuditFilter` threw *No service for type 'AuditFilter' has been registered*. The fix is `builder.Services.AddScoped<AuditFilter>();`. (`[TypeFilter<AuditFilter>]` would create it without registration, filling constructor parameters from DI.)

### What `[ApiController]` changes

- **Automatic 400 responses**: if model validation fails, the action does not run and the client gets `ValidationProblemDetails` (as above). Turn off with `ConfigureApiBehaviorOptions(o => o.SuppressModelStateInvalidFilter = true)` and check `ModelState.IsValid` yourself.
- **Binding source inference**: complex types from the body, route values from the route, the rest from the query, as in minimal APIs.
- **Attribute routing is required**: conventional routes (`{controller}/{action}/{id?}`) do not apply.
- **ProblemDetails for error status codes**: `NotFound()` produces a Problem Details body.

### Filters

Controllers have a richer filter pipeline than minimal APIs, in this order: **authorization** filters → **resource** filters (before model binding; caching, short-circuiting) → model binding → **action** filters (around the action, see the arguments) → **exception** filters → **result** filters (around writing the result). Register them globally (`options.Filters.Add`), per controller or per action (attributes), and use `[ServiceFilter<T>]` or `[TypeFilter<T>]` when a filter needs DI.

### Minimal APIs or controllers?

| Choose minimal APIs when | Choose controllers when |
|---|---|
| starting a new API (the default in templates and docs since .NET 6/7) | you maintain a large existing MVC codebase |
| you want less ceremony, faster startup, Native AOT | you need content negotiation with formatters (XML, custom) |
| you organize endpoints by feature (vertical slices) | you rely on MVC features: model binders, the full filter pipeline, `[ApiController]` conventions, application parts |
| you use built-in validation and `TypedResults` | your team prefers class-per-resource organization |

Both are fully supported. Performance differences matter only for the most demanding services. The rest of this guide uses minimal APIs.

> **Java comparison.** A controller with `[ApiController]` and `[Route]` is the counterpart of a Spring `@RestController` with `@RequestMapping`; `[HttpGet("{id}")]` is `@GetMapping("/{id}")`; `ActionResult<T>` is `ResponseEntity<T>`; action filters are like `HandlerInterceptor`s or aspects around controller methods; `[ApiController]`'s automatic 400 is Spring's `@Valid` + `MethodArgumentNotValidException` handling.

## 9. OpenAPI

An **OpenAPI document** is a machine-readable description of an HTTP API (paths, parameters, request and response schemas, security). Tools use it to generate clients, run contract tests, and render interactive documentation. Since .NET 9, ASP.NET Core generates the document itself with the `Microsoft.AspNetCore.OpenApi` package; before that, almost everyone used Swashbuckle's generator.

- **.NET 10** generates **OpenAPI 3.1** by default (it was 3.0 in .NET 9).
- **.NET 11** generates **OpenAPI 3.2** by default and upgraded to `Microsoft.OpenApi` 3.x, which has breaking API changes for transformer code. Set `options.OpenApiVersion = OpenApiSpecVersion.OpenApi3_1` if a tool you use cannot read 3.2 yet.
- The package generates the document only. It ships **no UI**. The Microsoft docs show both **Swagger UI** (`Swashbuckle.AspNetCore.SwaggerUI`) and **Scalar** (`Scalar.AspNetCore`) as options and recommend enabling any UI only in development.

```csharp
// file: openapi/app.cs
#:sdk Microsoft.NET.Sdk.Web
#:package Microsoft.AspNetCore.OpenApi@11.0.0
#:package Scalar.AspNetCore@3.4.4
#:package Swashbuckle.AspNetCore.SwaggerUI@11.0.1
#:property PublishAot=false
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Http.HttpResults;
using Microsoft.OpenApi;
using Scalar.AspNetCore;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddOpenApi(options =>                       // document name "v1" by default
{
    // Document transformer: edit the whole document.
    options.AddDocumentTransformer((document, context, ct) =>
    {
        document.Info = new OpenApiInfo
        {
            Title = "Orders API",
            Version = "v1",
            Description = "Places and tracks orders.",
        };
        return Task.CompletedTask;
    });
    // Operation transformer: edit every operation (here: a header every operation accepts).
    options.AddOperationTransformer((operation, context, ct) =>
    {
        operation.Parameters ??= [];
        operation.Parameters.Add(new OpenApiParameter
        {
            Name = "X-Correlation-Id",
            In = ParameterLocation.Header,
            Required = false,
            Schema = new OpenApiSchema { Type = JsonSchemaType.String },
        });
        return Task.CompletedTask;
    });
});

var app = builder.Build();
app.MapOpenApi();                                    // GET /openapi/v1.json (add "/openapi/{documentName}.yaml" for YAML)
if (app.Environment.IsDevelopment() || args.Contains("--ui"))
{
    app.MapScalarApiReference();                     // GET /scalar
    app.UseSwaggerUI(o => o.SwaggerEndpoint("/openapi/v1.json", "Orders API v1"));   // GET /swagger
}

var orders = app.MapGroup("/orders").WithTags("Orders");

orders.MapGet("/{id:int}", Results<Ok<OrderResponse>, NotFound> (int id) =>
        id == 1 ? TypedResults.Ok(new OrderResponse(1, "BOOK-1", 2, OrderStatus.Paid)) : TypedResults.NotFound())
    .WithName("GetOrder")
    .WithSummary("Get one order")
    .WithDescription("Returns the order with the given number.");

orders.MapPost("/", Created<OrderResponse> (CreateOrderRequest request) =>
        TypedResults.Created("/orders/2", new OrderResponse(2, request.Sku, request.Quantity, OrderStatus.New)))
    .WithSummary("Place an order");

app.MapGet("/internal/ping", () => "pong").ExcludeFromDescription();   // not in the document

app.Run("http://127.0.0.1:50745");

public enum OrderStatus { New, Paid, Shipped, Cancelled }

/// <summary>An order as returned by the API.</summary>
public record OrderResponse(int Number, string Sku, int Quantity, OrderStatus Status);

public record CreateOrderRequest(
    [property: Description("Stock keeping unit, e.g. BOOK-1")] [Required] string Sku,
    [Range(1, 999)] int Quantity,
    [property: Range(1, 999)] int? GiftWrapCount = null);
```

```console
$ cd openapi
$ dotnet run app.cs -- --ui &
$ curl -s http://127.0.0.1:50745/openapi/v1.json -o v1.json
$ python3 -c "import json; d=json.load(open('v1.json')); print(d['openapi'], '|', d['info']['title']); print(sorted(d['paths'])); print(list(d['components']['schemas']))"
3.2.0 | Orders API
['/orders', '/orders/{id}']
['CreateOrderRequest', 'OrderResponse', 'OrderStatus']
$ python3 -c "import json; d=json.load(open('v1.json')); op=d['paths']['/orders/{id}']['get']; print(op['summary'], '|', op['tags'], '|', sorted(op['responses'])); print([p['name'] for p in op['parameters']])"
Get one order | ['Orders'] | ['200', '404']
['id', 'X-Correlation-Id']
$ python3 -c "import json; d=json.load(open('v1.json')); print(json.dumps(d['components']['schemas']['CreateOrderRequest'], indent=1))"
{
 "required": [
  "sku",
  "quantity"
 ],
 "type": "object",
 "properties": {
  "sku": {
   "type": "string",
   "description": "Stock keeping unit, e.g. BOOK-1"
  },
  "quantity": {
   "pattern": "^-?(?:0|[1-9]\\d*)$",
   "type": [
    "integer",
    "string"
   ],
   "format": "int32"
  },
  "giftWrapCount": {
   "maximum": 999,
   "minimum": 1,
   "pattern": "^-?(?:0|[1-9]\\d*)$",
   "type": [
    "null",
    "integer",
    "string"
   ],
   "format": "int32"
  }
 }
}
$ curl -s -o /dev/null -w "%{http_code} %{content_type}\n" http://127.0.0.1:50745/scalar
302
$ curl -s -L -o /dev/null -w "%{http_code} %{content_type} %{url_effective}\n" http://127.0.0.1:50745/scalar
200 text/html http://127.0.0.1:50745/scalar/
$ curl -s -o /dev/null -w "%{http_code} %{content_type}\n" http://127.0.0.1:50745/swagger/index.html
200 text/html;charset=utf-8
```

What the document shows, and three surprises:

- `openapi` is `3.2.0`, the .NET 11 default. Paths, tags, summaries and the 200/404 responses came from `TypedResults`, `WithTags` and `WithSummary`; `/internal/ping` is absent. The operation transformer added the `X-Correlation-Id` header to every operation.
- **`quantity` has type `["integer", "string"]`** with a numeric pattern. The web JSON defaults (`JsonSerializerDefaults.Web`) set `NumberHandling = AllowReadingFromString`, so the API really does accept `"5"` for a number, and the generator documents that honestly. If you want strict numbers in both the API and the document, set `o.SerializerOptions.NumberHandling = JsonNumberHandling.Strict` in `ConfigureHttpJsonOptions`.
- **`[Range(1, 999)]` on `Quantity` is missing** from the schema, while `[property: Range(1, 999)]` on `GiftWrapCount` produced `minimum`/`maximum`. On a positional record, an attribute without a target applies to the constructor *parameter*; minimal API validation reads it there, but the schema generator reads *properties*. Use `[property: ...]` when you want the constraint in the OpenAPI document too (or both).
- `/scalar` redirects (302) to `/scalar/`, which serves the Scalar UI; Swagger UI is at `/swagger/index.html`. Both read `/openapi/v1.json`.

More things you can do:

- **Several documents**: `AddOpenApi("v2")` plus `.WithGroupName("v2")` on endpoints (used with API versioning, [section 18](#18-api-versioning)).
- **Schema transformers** (`AddSchemaTransformer`) edit the schema of each type; **XML doc comments** (`/// <summary>`) are picked up by a source generator when `<GenerateDocumentationFile>true</GenerateDocumentationFile>` is set in the project.
- **Security schemes**: add a `Bearer` scheme in a document transformer so Swagger UI or Scalar show an *Authorize* button (the Microsoft docs have the snippet).
- **Build-time generation**: add the `Microsoft.Extensions.ApiDescription.Server` package and set `<OpenApiGenerateDocumentsOnBuild>true</OpenApiGenerateDocumentsOnBuild>`; `dotnet build` then writes the JSON file, which you can lint (Spectral), diff in pull requests, or feed to a client generator. .NET 11 adds `<OpenApiGenerationEnvironment>` to choose the environment used at build time.
- **Client generation**: Kiota (`kiota generate -l csharp -d openapi.json`) or NSwag generate typed C# clients; [section 17](#17-httpclient-and-resilience) shows typed `HttpClient`s written by hand.
- `[Obsolete]` on an endpoint, type or property marks it `deprecated: true` (.NET 11).

**Swashbuckle** (`AddSwaggerGen`, `UseSwagger`) is still maintained and widely used in existing apps; new apps should use `Microsoft.AspNetCore.OpenApi` for the document and Swashbuckle only for its UI, if at all.

## 10. File uploads, downloads and streaming

### Uploads

Minimal APIs bind `IFormFile` (one file), `IFormFileCollection` (several) and `IFormCollection` from `multipart/form-data` requests. Since .NET 8, **endpoints that bind form data require an antiforgery token** by default, to protect browser forms against cross-site request forgery (CSRF). APIs called by non-browser clients (or with bearer tokens, which browsers do not send automatically) can opt out with `.DisableAntiforgery()`.

```csharp
// file: files/app.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using System.Security.Cryptography;
using Microsoft.AspNetCore.DataProtection;
using Microsoft.AspNetCore.Http.Features;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddAntiforgery();
builder.Services.AddDataProtection().PersistKeysToFileSystem(new DirectoryInfo("dp-keys"));   // antiforgery tokens use Data Protection
builder.Services.Configure<FormOptions>(o => o.MultipartBodyLengthLimit = 1_000_000);   // 1 MB per form
var app = builder.Build();
app.UseAntiforgery();

var storage = Directory.CreateDirectory(Path.Combine(app.Environment.ContentRootPath, "uploads")).FullName;

// 1. Form upload WITH antiforgery validation (what a Razor/Blazor form would post).
app.MapPost("/invoices/protected", (IFormFile file) => $"stored {file.FileName}");

// 2. API upload: no antiforgery, one or more files plus a form field.
app.MapPost("/invoices", async (IFormFileCollection files, [Microsoft.AspNetCore.Mvc.FromForm] string orderId) =>
{
    var saved = new List<string>();
    foreach (var file in files)
    {
        // Never trust file.FileName for the path: generate your own name.
        var safeName = $"{orderId}-{Guid.CreateVersion7():N}{Path.GetExtension(file.FileName)}";
        await using var target = File.Create(Path.Combine(storage, safeName));
        await file.CopyToAsync(target);
        saved.Add($"{file.FileName} ({file.Length} bytes, {file.ContentType})");
    }
    return TypedResults.Ok(saved);
}).DisableAntiforgery();

// 3. Raw streaming upload: the body is read as a stream, never buffered in memory or on disk.
app.MapPut("/exports/{name}", async (string name, Stream body) =>
{
    using var sha = SHA256.Create();
    var path = Path.Combine(storage, Path.GetFileName(name));
    await using (var file = File.Create(path))
    await using (var hashing = new CryptoStream(file, sha, CryptoStreamMode.Write))
        await body.CopyToAsync(hashing);
    return $"{new FileInfo(path).Length} bytes, sha256 {Convert.ToHexStringLower(sha.Hash!)[..16]}...";
});

// 4. Downloads: a file from disk with range support (resumable downloads, video seeking).
app.MapGet("/exports/{name}", (string name) =>
{
    var path = Path.Combine(storage, Path.GetFileName(name));
    return File.Exists(path)
        ? TypedResults.PhysicalFile(path, "text/plain", fileDownloadName: name, enableRangeProcessing: true)
        : Results.NotFound();
});

// 5. Generated content streamed to the client while it is produced.
app.MapGet("/reports/numbers.csv", () => TypedResults.Stream(async stream =>
{
    await using var writer = new StreamWriter(stream);
    await writer.WriteLineAsync("n,square");
    for (var n = 1; n <= 5; n++)
        await writer.WriteLineAsync($"{n},{n * n}");
}, contentType: "text/csv", fileDownloadName: "numbers.csv"));

app.Run("http://127.0.0.1:50750");
```

```console
$ cd files
$ printf 'invoice 1\n' > a.txt; printf 'second invoice\n' > b.txt; seq 1 20000 > big.txt
$ dotnet run app.cs &
$ curl -s -o /dev/null -w "%{http_code}\n" -F "file=@a.txt" http://127.0.0.1:50750/invoices/protected
400
$ curl -s -w "\n" -F "files=@a.txt;type=text/plain" -F "files=@b.txt;type=text/plain" -F "orderId=42" http://127.0.0.1:50750/invoices
["a.txt (10 bytes, text/plain)","b.txt (15 bytes, text/plain)"]
$ curl -s -w "\n" -T big.txt http://127.0.0.1:50750/exports/big.txt
108894 bytes, sha256 f6351f5ead9a700e...
$ sha256sum big.txt | cut -c1-16
f6351f5ead9a700e
$ curl -s -D - -o part.txt -H "Range: bytes=0-9" http://127.0.0.1:50750/exports/big.txt | grep -i -E "^(HTTP|Content-Range|Content-Length|Accept-Ranges)"
HTTP/1.1 206 Partial Content
Content-Length: 10
Accept-Ranges: bytes
Content-Range: bytes 0-9/108894
$ cat part.txt
1
2
3
4
5
$ curl -s -D - http://127.0.0.1:50750/reports/numbers.csv | grep -v -i -E "^(Date|Server)"
HTTP/1.1 200 OK
Content-Type: text/csv
Transfer-Encoding: chunked
Content-Disposition: attachment; filename=numbers.csv; filename*=UTF-8''numbers.csv

n,square
1,1
2,4
3,9
4,16
5,25
$ dd if=/dev/zero bs=1000 count=1500 2>/dev/null > huge.bin; curl -s -o /dev/null -w "%{http_code}\n" -F "files=@huge.bin" -F "orderId=1" http://127.0.0.1:50750/invoices
400
```

What happened:

1. The protected endpoint rejected the upload with **400**: no antiforgery token. A server-rendered form (Razor Pages, MVC, Blazor) includes the token automatically; an API client cannot, which is why API endpoints use `.DisableAntiforgery()` and rely on authentication headers instead ([section 11](#11-authentication)).
2. Two files and a form field were bound in one request. The files were saved under generated names: a client-supplied file name can contain `../` or a name that overwrites another file.
3. The raw `Stream` upload hashed 108 894 bytes while copying them to disk; the hash matches `sha256sum`. Nothing was buffered in memory, so the same endpoint handles gigabytes.
4. The download honored the `Range` header: **206 Partial Content** with `Content-Range`, the first 10 bytes only. This is what lets browsers resume downloads and video players seek.
5. `TypedResults.Stream` wrote the CSV with chunked transfer encoding while generating it; `fileDownloadName` produced the `Content-Disposition` header.
6. The 1.5 MB upload exceeded `MultipartBodyLengthLimit` (1 MB) and was rejected with 400.

Size limits come in layers: Kestrel's `MaxRequestBodySize` (30 MB by default; 413 when exceeded), `FormOptions` for multipart bodies, and per-endpoint overrides with `.WithMetadata(new RequestSizeLimitAttribute(100_000_000))` or `[RequestSizeLimit]`/`[DisableRequestSizeLimit]` on controllers. For large files, stream them (as in example 3) or upload directly to object storage with a pre-signed URL, so the bytes never pass through your app.

Other file APIs: `TypedResults.File(byte[] or Stream, ...)` for in-memory content, `TypedResults.PhysicalFile` and `VirtualFile` for files on disk or in the web root, all with optional `lastModified` and `entityTag` for conditional requests (`If-None-Match` → 304). Static files are served by middleware instead ([section 23](#23-static-files)).

## 11. Authentication

**Authentication** answers "who is calling?". An **authentication handler** (scheme) reads credentials from the request (a bearer token, a cookie, a client certificate), validates them, and produces a `ClaimsPrincipal` (`HttpContext.User`) made of **claims** (`sub`, `name`, `role`, `scope`, ...). **Authorization** ([section 12](#12-authorization)) then decides what that principal may do.

| Scheme | Typical use | Package |
|---|---|---|
| JWT bearer | APIs called by SPAs, mobile apps, other services | `Microsoft.AspNetCore.Authentication.JwtBearer` |
| Cookies | server-rendered web apps, BFF (backend for frontend) | built in |
| OpenID Connect | sign-in through an identity provider (Entra ID, Auth0, Keycloak, Google) | `Microsoft.AspNetCore.Authentication.OpenIdConnect` |
| Identity API endpoints | your own user database with register/login endpoints | `Microsoft.AspNetCore.Identity.EntityFrameworkCore` |
| Certificate, Negotiate (Kerberos/NTLM) | mTLS between services, Windows intranets | `...Certificate`, `...Negotiate` |

### JWT bearer tokens

A **JSON Web Token (JWT)** is a signed JSON document: header, payload (claims) and signature, base64url-encoded and joined by dots. In production, tokens are issued by an identity provider, and the API only validates them (signature, issuer, audience, lifetime). To run offline, this example issues its own tokens with a symmetric key from configuration: the validation side is exactly what a real API does.

```csharp
// file: auth/jwt.cs
#:sdk Microsoft.NET.Sdk.Web
#:package Microsoft.AspNetCore.Authentication.JwtBearer@11.0.0
#:property PublishAot=false
using System.Security.Claims;
using System.Text;
using Microsoft.IdentityModel.JsonWebTokens;
using Microsoft.IdentityModel.Tokens;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();

// Demo only: in production the key belongs in a secret store, or you validate an
// identity provider's tokens with o.Authority = "https://login.example.com/" (keys fetched automatically).
var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes("demo-signing-key-at-least-32-bytes-long!!"));
const string Issuer = "https://auth.orders.local", Audience = "orders-api";

builder.Services.AddAuthentication().AddJwtBearer(o =>     // the first scheme added becomes the default
{
    o.MapInboundClaims = false;                             // keep "sub", "role" as is (no SOAP-era URIs)
    o.TokenValidationParameters = new TokenValidationParameters
    {
        ValidIssuer = Issuer,
        ValidAudience = Audience,
        IssuerSigningKey = key,
        RoleClaimType = "role",
        NameClaimType = "name",
        ClockSkew = TimeSpan.FromSeconds(5),                // default is 5 minutes
    };
});
builder.Services.AddAuthorization();
var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();

// A toy token endpoint. Real systems use an identity provider (OAuth 2.0 / OpenID Connect).
app.MapPost("/token", (string user, string? role, int? lifetimeSeconds) =>
{
    var claims = new Dictionary<string, object> { ["sub"] = user, ["name"] = user, ["scope"] = "orders.read" };
    if (role is not null) claims["role"] = role;
    var handler = new JsonWebTokenHandler();
    var now = DateTime.UtcNow;
    return handler.CreateToken(new SecurityTokenDescriptor
    {
        Issuer = Issuer,
        Audience = Audience,
        Claims = claims,
        NotBefore = now.AddSeconds(-30),
        Expires = now.AddSeconds(lifetimeSeconds ?? 600),
        SigningCredentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256),
    });
});

app.MapGet("/me", (ClaimsPrincipal user) =>
        $"{user.Identity!.Name} (role: {user.FindFirstValue("role") ?? "none"}, scope: {user.FindFirstValue("scope")})")
   .RequireAuthorization();

app.MapGet("/public", () => "anyone can see this");
app.Run("http://127.0.0.1:50755");
```

```console
$ cd auth
$ dotnet run jwt.cs &
$ curl -s -w "\n" http://127.0.0.1:50755/public
anyone can see this
$ curl -s -i http://127.0.0.1:50755/me
HTTP/1.1 401 Unauthorized
Content-Length: 0
Date: <any>
Server: Kestrel
WWW-Authenticate: Bearer
$ curl -s -X POST "http://127.0.0.1:50755/token?user=ada&role=admin" | python3 -c "import sys,json,base64; p=sys.stdin.read().split('.')[1]; d=json.loads(base64.urlsafe_b64decode(p+'='*(-len(p)%4))); print({k: d[k] for k in ('sub','role','scope','iss','aud')})"
{'sub': 'ada', 'role': 'admin', 'scope': 'orders.read', 'iss': 'https://auth.orders.local', 'aud': 'orders-api'}
$ TOKEN=$(curl -s -X POST "http://127.0.0.1:50755/token?user=ada&role=admin"); curl -s -w "\n" -H "Authorization: Bearer $TOKEN" http://127.0.0.1:50755/me
ada (role: admin, scope: orders.read)
$ TOKEN=$(curl -s -X POST "http://127.0.0.1:50755/token?user=bob"); curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer ${TOKEN}x" http://127.0.0.1:50755/me
401
$ TOKEN=$(curl -s -X POST "http://127.0.0.1:50755/token?user=bob&lifetimeSeconds=1"); sleep 7; curl -s -D - -o /dev/null -H "Authorization: Bearer $TOKEN" http://127.0.0.1:50755/me | grep -i -E "^(HTTP|WWW-Authenticate)"
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="invalid_token", error_description="The token expired at '<any>'"
```

Step by step:

- Without a token, `/me` answered **401** with `WWW-Authenticate: Bearer`: the *challenge* of the JWT scheme.
- The token's payload is plain base64url JSON: anyone can read it. A JWT is **signed, not encrypted**; never put secrets in claims.
- With a valid token, `HttpContext.User` (injected as `ClaimsPrincipal`) carries the claims. `MapInboundClaims = false` keeps the short names; without it, `role` would be renamed to `http://schemas.microsoft.com/ws/2008/06/identity/claims/role`, a historical default that confuses everyone.
- A token with one extra character fails signature validation: 401.
- An expired token is rejected with `error="invalid_token"` and the reason in `WWW-Authenticate`. The test waited 7 seconds because `ClockSkew` (5 s here, 5 **minutes** by default) tolerates clocks that are slightly out of sync.

Authentication only *identifies* the caller; the endpoint is protected by `.RequireAuthorization()`. Without it, an anonymous request would reach the handler with an empty `User`. Since .NET 7, `AddAuthentication()` with a single scheme makes it the default, and `WebApplication` adds the authentication and authorization middleware automatically when the services are registered; calling `UseAuthentication()`/`UseAuthorization()` explicitly, as here, makes the order visible and is required when other middleware must run between them.

### Cookies

Cookie authentication stores the principal in an encrypted cookie (protected by ASP.NET Core **Data Protection**). The browser sends it automatically, which is convenient for server-rendered apps and dangerous for APIs (CSRF), hence antiforgery tokens and `SameSite` cookies.

```csharp
// file: auth/cookies.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using System.Security.Claims;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.DataProtection;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
// Cookies are encrypted with Data Protection keys; keep them next to the app (default: ~/.aspnet/DataProtection-Keys).
builder.Services.AddDataProtection().PersistKeysToFileSystem(new DirectoryInfo("dp-keys"));
builder.Services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(o =>
    {
        o.Cookie.Name = "orders.auth";
        o.Cookie.HttpOnly = true;                       // not readable from JavaScript
        o.Cookie.SameSite = SameSiteMode.Lax;
        o.ExpireTimeSpan = TimeSpan.FromHours(8);
        o.SlidingExpiration = true;
        // For API calls, answer 401/403 instead of redirecting to a login page.
        o.Events.OnRedirectToLogin = ctx => { ctx.Response.StatusCode = 401; return Task.CompletedTask; };
    });
builder.Services.AddAuthorization();
var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();

app.MapPost("/login", async (HttpContext http, string user) =>
{
    // A real app checks the password here (or uses ASP.NET Core Identity).
    var identity = new ClaimsIdentity([new Claim(ClaimTypes.Name, user)], CookieAuthenticationDefaults.AuthenticationScheme);
    await http.SignInAsync(new ClaimsPrincipal(identity));
    return "signed in";
});
app.MapPost("/logout", async (HttpContext http) => { await http.SignOutAsync(); return "signed out"; });
app.MapGet("/me", (ClaimsPrincipal user) => $"hello {user.Identity!.Name}").RequireAuthorization();
app.Run("http://127.0.0.1:50756");
```

```console
$ cd auth
$ dotnet run cookies.cs &
$ curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:50756/me
401
$ curl -s -c jar.txt -w "\n" -X POST "http://127.0.0.1:50756/login?user=ada"
signed in
$ grep -c "orders.auth" jar.txt
1
$ curl -s -b jar.txt -w "\n" http://127.0.0.1:50756/me
hello ada
$ curl -s -b jar.txt -c jar.txt -w "\n" -X POST http://127.0.0.1:50756/logout; curl -s -b jar.txt -o /dev/null -w "%{http_code}\n" http://127.0.0.1:50756/me
signed out
401
```

The keys that encrypt the cookie belong to **Data Protection**. By default they are stored in the user profile (`~/.aspnet/DataProtection-Keys` on Linux, with a warning that they are not encrypted at rest); the example keeps them in a local `dp-keys` folder instead. When several instances serve the same app, they must share the key ring (`builder.Services.AddDataProtection().PersistKeysToFileSystem(...)` or to Redis/Azure Blob), otherwise a cookie issued by one instance cannot be read by another.

### ASP.NET Core Identity API endpoints

**ASP.NET Core Identity** manages users, password hashes, lockout, two-factor authentication and passkeys in your own database. Since .NET 8, `MapIdentityApi<TUser>()` exposes JSON endpoints (`/register`, `/login`, `/refresh`, `/manage/info`, ...) for SPAs and mobile apps. The tokens it issues are **opaque** bearer tokens (protected by Data Protection, not JWTs):

```csharp
// file: auth/identity.cs
#:sdk Microsoft.NET.Sdk.Web
#:package Microsoft.AspNetCore.Identity.EntityFrameworkCore@11.0.0
#:package Microsoft.EntityFrameworkCore.InMemory@11.0.0
#:property PublishAot=false
using System.Security.Claims;
using Microsoft.AspNetCore.DataProtection;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddDbContext<UsersDb>(o => o.UseInMemoryDatabase("users"));   // guide 08: use a real database
builder.Services.AddDataProtection().PersistKeysToFileSystem(new DirectoryInfo("dp-keys"));
builder.Services.AddAuthorization();
builder.Services.AddIdentityApiEndpoints<IdentityUser>().AddEntityFrameworkStores<UsersDb>();
var app = builder.Build();

app.MapGroup("/account").MapIdentityApi<IdentityUser>();
app.MapGet("/me", (ClaimsPrincipal user) => $"hello {user.Identity!.Name}").RequireAuthorization();
app.Run("http://127.0.0.1:50757");

class UsersDb(DbContextOptions<UsersDb> options) : IdentityDbContext<IdentityUser>(options);
```

```console
$ cd auth
$ dotnet run identity.cs &
$ curl -s -w "%{http_code}\n" -X POST http://127.0.0.1:50757/account/register -H "Content-Type: application/json" -d '{"email":"ada@example.com","password":"short"}' | python3 -c "import sys; t=sys.stdin.read(); import json; print(sorted(json.loads(t[:-4])['errors']), t[-4:])"
['PasswordRequiresDigit', 'PasswordRequiresNonAlphanumeric', 'PasswordRequiresUpper', 'PasswordTooShort'] 400
$ curl -s -w "%{http_code}\n" -X POST http://127.0.0.1:50757/account/register -H "Content-Type: application/json" -d '{"email":"ada@example.com","password":"Str0ng!Passw0rd"}'
200
$ curl -s -X POST http://127.0.0.1:50757/account/login -H "Content-Type: application/json" -d '{"email":"ada@example.com","password":"Str0ng!Passw0rd"}' > login.json; python3 -c "import json; d=json.load(open('login.json')); print(d['tokenType'], d['expiresIn'], sorted(d))"
Bearer 3600 ['accessToken', 'expiresIn', 'refreshToken', 'tokenType']
$ curl -s -w "\n" -H "Authorization: Bearer $(python3 -c "import json; print(json.load(open('login.json'))['accessToken'])")" http://127.0.0.1:50757/me
hello ada@example.com
```

Identity API endpoints are convenient for first-party apps. For several apps, third-party sign-in, or standards-based tokens for other services, use an OpenID Connect provider instead.

### OpenID Connect (overview, not run)

With **OpenID Connect (OIDC)** the user signs in at an identity provider; the app receives an ID token and (optionally) an access token. A server-rendered app or a BFF typically combines the cookie handler (to keep the session) with the OIDC handler (to sign in):

```csharp
builder.Services.AddAuthentication(o =>
    {
        o.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
        o.DefaultChallengeScheme = OpenIdConnectDefaults.AuthenticationScheme;
    })
    .AddCookie()
    .AddOpenIdConnect(o =>
    {
        o.Authority = "https://login.example.com/realms/orders";   // Keycloak, Entra ID, Auth0, ...
        o.ClientId = "orders-web";
        o.ClientSecret = builder.Configuration["Oidc:ClientSecret"];
        o.ResponseType = "code";                                    // authorization code flow + PKCE
        o.SaveTokens = true;                                        // keep the access token for API calls
        o.Scope.Add("orders.read");
        o.MapInboundClaims = false;
    });
```

An API that receives the provider's access tokens needs only `AddJwtBearer(o => { o.Authority = "..."; o.Audience = "orders-api"; })`: signing keys are downloaded from the provider's discovery document. This was not run, because it needs an identity provider; [guide 09](09-distributed-systems-and-aspire.md) runs Keycloak in a container with Aspire.

For development tokens without a provider, `dotnet user-jwts create` issues JWTs that the JwtBearer handler accepts in Development (in .NET 11 it also works with `--file app.cs` for file-based apps).

## 12. Authorization

**Authorization** decides whether the authenticated user may perform an action. ASP.NET Core's model is **policy-based**: a **policy** is a named list of **requirements**; each requirement is checked by one or more **handlers**. Roles and claims checks are just built-in requirements.

```csharp
// file: authz/app.cs
#:sdk Microsoft.NET.Sdk.Web
#:package Microsoft.AspNetCore.Authentication.JwtBearer@11.0.0
#:property PublishAot=false
using System.Security.Claims;
using System.Text;
using Microsoft.AspNetCore.Authorization;
using Microsoft.IdentityModel.JsonWebTokens;
using Microsoft.IdentityModel.Tokens;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes("demo-signing-key-at-least-32-bytes-long!!"));
builder.Services.AddAuthentication().AddJwtBearer(o =>
{
    o.MapInboundClaims = false;
    o.TokenValidationParameters = new()
    {
        ValidateIssuer = false, ValidateAudience = false, IssuerSigningKey = key,
        RoleClaimType = "role", NameClaimType = "sub",
    };
});

builder.Services.AddSingleton<IAuthorizationHandler, MinimumAccountAgeHandler>();
builder.Services.AddSingleton<IAuthorizationHandler, OrderOwnerHandler>();
builder.Services.AddSingleton(TimeProvider.System);
builder.Services.AddAuthorizationBuilder()
    // Every endpoint requires an authenticated user unless it says otherwise.
    .SetFallbackPolicy(new AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build())
    .AddPolicy("Admin", p => p.RequireRole("admin"))
    .AddPolicy("CanWriteOrders", p => p.RequireClaim("scope", "orders.write"))
    .AddPolicy("Veteran", p => p.AddRequirements(new MinimumAccountAgeRequirement(TimeSpan.FromDays(365))))
    .AddPolicy("OrderOwner", p => p.AddRequirements(new OrderOwnerRequirement()));

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();

// Toy token issuer (see section 11), anonymous on purpose.
app.MapPost("/token", (string user, string? role, string? scope, int? accountAgeDays) =>
{
    var claims = new Dictionary<string, object> { ["sub"] = user };
    if (role is not null) claims["role"] = role;
    if (scope is not null) claims["scope"] = scope;
    claims["created"] = DateTimeOffset.UtcNow.AddDays(-(accountAgeDays ?? 0)).ToUnixTimeSeconds();
    return new JsonWebTokenHandler().CreateToken(new SecurityTokenDescriptor
    {
        Claims = claims, Expires = DateTime.UtcNow.AddMinutes(10),
        SigningCredentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256),
    });
}).AllowAnonymous();

app.MapGet("/orders", () => "orders of everyone").RequireAuthorization("Admin");
app.MapPost("/orders", () => "order created").RequireAuthorization("CanWriteOrders");
app.MapGet("/discounts", () => "loyalty discount: 10%").RequireAuthorization("Veteran");
app.MapGet("/profile", (ClaimsPrincipal user) => $"profile of {user.Identity!.Name}");   // fallback policy applies

// Resource-based authorization: the decision depends on the order, loaded inside the handler.
app.MapGet("/orders/{id:int}", async (int id, ClaimsPrincipal user, IAuthorizationService authz) =>
{
    var order = new Order(id, Owner: id == 1 ? "ada" : "bob");      // stands in for a database lookup
    var result = await authz.AuthorizeAsync(user, order, "OrderOwner");
    return result.Succeeded ? Results.Ok(order) : Results.Forbid();
});

app.Run("http://127.0.0.1:50760");

record Order(int Id, string Owner);

// A custom requirement and its handler.
record MinimumAccountAgeRequirement(TimeSpan MinimumAge) : IAuthorizationRequirement;

class MinimumAccountAgeHandler(TimeProvider clock) : AuthorizationHandler<MinimumAccountAgeRequirement>
{
    protected override Task HandleRequirementAsync(AuthorizationHandlerContext context, MinimumAccountAgeRequirement requirement)
    {
        if (long.TryParse(context.User.FindFirstValue("created"), out var created) &&
            clock.GetUtcNow() - DateTimeOffset.FromUnixTimeSeconds(created) >= requirement.MinimumAge)
            context.Succeed(requirement);
        return Task.CompletedTask;          // not calling Succeed = this handler does not grant access
    }
}

// A resource-based handler: gets the Order as context.Resource.
record OrderOwnerRequirement : IAuthorizationRequirement;

class OrderOwnerHandler : AuthorizationHandler<OrderOwnerRequirement, Order>
{
    protected override Task HandleRequirementAsync(AuthorizationHandlerContext context, OrderOwnerRequirement requirement, Order order)
    {
        if (order.Owner == context.User.FindFirstValue("sub") || context.User.IsInRole("admin"))
            context.Succeed(requirement);
        return Task.CompletedTask;
    }
}
```

```console
$ cd authz
$ dotnet run app.cs &
$ curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:50760/profile
401
$ T=$(curl -s -X POST "http://127.0.0.1:50760/token?user=ada"); for p in profile orders discounts orders/1 orders/2; do printf "ada   GET /%-10s -> " $p; curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer $T" http://127.0.0.1:50760/$p; done
ada   GET /profile    -> 200
ada   GET /orders     -> 403
ada   GET /discounts  -> 403
ada   GET /orders/1   -> 200
ada   GET /orders/2   -> 403
$ T=$(curl -s -X POST "http://127.0.0.1:50760/token?user=admin1&role=admin&accountAgeDays=400"); for p in orders discounts orders/2; do printf "admin GET /%-10s -> " $p; curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer $T" http://127.0.0.1:50760/$p; done
admin GET /orders     -> 200
admin GET /discounts  -> 200
admin GET /orders/2   -> 200
$ T=$(curl -s -X POST "http://127.0.0.1:50760/token?user=ada&scope=orders.write"); curl -s -w "\n" -X POST -H "Authorization: Bearer $T" http://127.0.0.1:50760/orders
order created
```

The status codes tell the story: **401** means "not authenticated" (no or invalid credentials), **403** means "authenticated, but not allowed". Ada can see her own order 1 but gets 403 for Bob's order 2; the admin can see both. The `/profile` endpoint has no policy of its own, so the **fallback policy** applied and rejected the anonymous call; the token endpoint is reachable only because of `AllowAnonymous()`.

How the pieces fit:

- `RequireAuthorization("Admin")` (or `[Authorize(Policy = "Admin")]`, `[Authorize(Roles = "admin")]` on controllers) attaches policies to endpoints; groups can require a policy for all their endpoints.
- A requirement succeeds if **any** of its handlers calls `context.Succeed(requirement)`, unless a handler calls `context.Fail()`. A policy succeeds if **all** its requirements succeed.
- Handlers are services: register them with DI (singleton if stateless; scoped if they need a `DbContext`).
- **Resource-based authorization** cannot be expressed with attributes because the resource is only known inside the handler: inject `IAuthorizationService` and call `AuthorizeAsync(user, resource, policy)`.
- **.NET 11**: attributes that implement `IAuthorizationRequirementData` (an attribute that is its own requirement, such as a custom `[MinimumAge(18)]`) now also work on controllers, SignalR hubs and Blazor, not only on minimal APIs. That is a behavior change: such attributes that used to be ignored on controllers are now enforced.

> **Java comparison.** Policies correspond to Spring Security's `@PreAuthorize("hasRole('ADMIN')")` expressions and `AuthorizationManager`s; resource-based checks correspond to `@PreAuthorize("@orderSecurity.isOwner(#id, authentication)")` or `PermissionEvaluator`. The fallback policy is like `anyRequest().authenticated()`.

## 13. CORS

Browsers block JavaScript from reading responses from another **origin** (scheme + host + port) unless the server allows it with **CORS** (Cross-Origin Resource Sharing) headers. For "non-simple" requests (JSON bodies, custom headers, `PUT`/`DELETE`), the browser first sends a **preflight** `OPTIONS` request and only sends the real request if the answer allows it.

CORS is a browser mechanism: it does not protect your API from `curl` or other servers, and it is not authentication.

```csharp
// file: cors/app.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddCors(o =>
{
    o.AddPolicy("Frontend", p => p
        .WithOrigins("https://shop.example.com")              // exact origins; never "*" with credentials
        .WithMethods("GET", "POST", "PUT")
        .WithHeaders("Content-Type", "Authorization")
        .WithExposedHeaders("X-Total-Count")                  // response headers JS may read
        .AllowCredentials()                                    // cookies / auth headers
        .SetPreflightMaxAge(TimeSpan.FromMinutes(10)));        // browsers cache the preflight
});
var app = builder.Build();
app.UseCors();                                                 // after routing, before auth and endpoints

app.MapGet("/orders", (HttpResponse r) => { r.Headers["X-Total-Count"] = "2"; return "[...]"; })
   .RequireCors("Frontend");
app.MapPut("/orders/{id:int}", (int id) => $"updated {id}").RequireCors("Frontend");
app.MapGet("/internal", () => "no CORS policy here");
app.Run("http://127.0.0.1:50765");
```

```console
$ cd cors
$ dotnet run app.cs &
$ curl -s -D - -o /dev/null -H "Origin: https://shop.example.com" http://127.0.0.1:50765/orders | grep -i "^access-control"
Access-Control-Allow-Credentials: true
Access-Control-Allow-Origin: https://shop.example.com
Access-Control-Expose-Headers: X-Total-Count
$ curl -s -D - -o /dev/null -X OPTIONS -H "Origin: https://shop.example.com" -H "Access-Control-Request-Method: PUT" -H "Access-Control-Request-Headers: content-type" http://127.0.0.1:50765/orders/1 | grep -i -E "^(HTTP|access-control)"
HTTP/1.1 204 No Content
Access-Control-Allow-Credentials: true
Access-Control-Allow-Headers: Content-Type,Authorization
Access-Control-Allow-Methods: GET,POST,PUT
Access-Control-Allow-Origin: https://shop.example.com
Access-Control-Max-Age: 600
$ curl -s -D - -o /dev/null -H "Origin: https://evil.example.net" http://127.0.0.1:50765/orders | grep -i -c "^access-control" || true
0
$ curl -s -w "\n" -H "Origin: https://evil.example.net" http://127.0.0.1:50765/orders
[...]
```

The allowed origin got `Access-Control-Allow-*` headers; the preflight for `PUT` answered **204** with the allowed method and headers. The unknown origin got **no** CORS headers (count 0), but notice the last line: the server still executed the request and returned the body. It is the **browser** that refuses to hand the response to the page's script. So CORS never replaces authorization, and state-changing `GET` endpoints remain dangerous.

Options: a default policy (`o.AddDefaultPolicy(...)` + `app.UseCors()` applies it everywhere), named policies per endpoint or group (`RequireCors`), `[EnableCors("Frontend")]`/`[DisableCors]` on controllers, and `SetIsOriginAllowed(origin => ...)` for patterns such as `*.example.com` (be careful with suffix checks). Avoid `AllowAnyOrigin()` on APIs that use cookies: browsers reject `*` with credentials anyway.

## 14. Rate limiting

The rate limiting middleware (`Microsoft.AspNetCore.RateLimiting`, built in since .NET 7) rejects requests above a limit with **429 Too Many Requests**. It protects against abuse and keeps one noisy client from starving the others. Four algorithms come with `System.Threading.RateLimiting`:

| Limiter | Rule | Good for |
|---|---|---|
| Fixed window | N requests per window (e.g. 100 per minute) | simple quotas |
| Sliding window | N per window, window split into segments | smoother quotas |
| Token bucket | bucket of N tokens, refilled at a rate; each request takes one | allowing bursts with an average rate |
| Concurrency | at most N requests in progress | protecting a scarce resource (a slow dependency) |

Limits are usually **partitioned**: one counter per user, API key or IP address.

```csharp
// file: ratelimit/app.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using System.Threading.RateLimiting;
using Microsoft.AspNetCore.RateLimiting;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddRateLimiter(o =>
{
    o.RejectionStatusCode = StatusCodes.Status429TooManyRequests;   // the default is 503!

    // A named policy: 3 requests per 10-second window, no queue.
    o.AddFixedWindowLimiter("search", w =>
    {
        w.PermitLimit = 3;
        w.Window = TimeSpan.FromSeconds(10);
        w.QueueLimit = 0;
    });

    // A partitioned policy: a token bucket per API key (anonymous callers share one bucket).
    o.AddPolicy("per-key", http =>
        RateLimitPartition.GetTokenBucketLimiter(
            partitionKey: http.Request.Headers["X-Api-Key"].FirstOrDefault() ?? "anonymous",
            factory: _ => new TokenBucketRateLimiterOptions
            {
                TokenLimit = 2, TokensPerPeriod = 1, ReplenishmentPeriod = TimeSpan.FromSeconds(30),
                QueueLimit = 0, AutoReplenishment = true,
            }));

    o.OnRejected = (ctx, ct) =>
    {
        if (ctx.Lease.TryGetMetadata(MetadataName.RetryAfter, out var retryAfter))
            ctx.HttpContext.Response.Headers.RetryAfter = ((int)retryAfter.TotalSeconds).ToString();
        return ValueTask.CompletedTask;
    };
});
var app = builder.Build();
app.UseRateLimiter();

app.MapGet("/search", () => "results").RequireRateLimiting("search");
app.MapGet("/orders", () => "orders").RequireRateLimiting("per-key");
app.MapGet("/health", () => "ok").DisableRateLimiting();
app.Run("http://127.0.0.1:50766");
```

```console
$ cd ratelimit
$ dotnet run app.cs &
$ curl -s -o /dev/null http://127.0.0.1:50766/health
$ for i in 1 2 3 4 5; do curl -s -o /dev/null -w "%{http_code} " http://127.0.0.1:50766/search; done; echo
200 200 200 429 429
$ curl -s -D - -o /dev/null http://127.0.0.1:50766/search | grep -i -E "^(HTTP|Retry-After)"
HTTP/1.1 429 Too Many Requests
Retry-After: <any>
$ for k in alice alice alice bob; do printf "%s:" $k; curl -s -o /dev/null -w "%{http_code} " -H "X-Api-Key: $k" http://127.0.0.1:50766/orders; done; echo
alice:200 alice:200 alice:429 bob:200
```

The fourth and fifth `/search` calls in the window were rejected with 429, with a `Retry-After` header (seconds until the window resets; the exact number depends on timing). Alice used up her two tokens; Bob has his own bucket.

Things to know:

- The default rejection status is **503**, not 429; set `RejectionStatusCode` as above.
- Limits are **per process**. With several instances behind a load balancer each has its own counters; for a global limit use the API gateway (YARP, [guide 09](09-distributed-systems-and-aspire.md)) or a distributed store.
- Partition by **authenticated user** for logged-in traffic (`http.User.Identity?.Name`), and by IP address only as a last resort (many users can share one IP behind NAT; behind a proxy, read the forwarded address, [section 27](#27-deployment-reverse-proxies-and-forwarded-headers)).
- `GlobalLimiter` applies a limiter to every request in addition to endpoint policies; `[EnableRateLimiting("x")]` and `[DisableRateLimiting]` are the attribute forms for controllers.

## 15. Output caching, response caching and HybridCache

Three different things are called "caching" in ASP.NET Core:

| Feature | Where the data lives | What is cached | Controlled by |
|---|---|---|---|
| **Output caching** (`AddOutputCache`, .NET 7+) | the server (memory, or Redis with `Microsoft.AspNetCore.OutputCaching.StackExchangeRedis`) | whole HTTP responses | the server: policies, tags, eviction |
| **Response caching** (`AddResponseCaching`, older) | the server, but following HTTP caching headers | whole responses, only when `Cache-Control` allows it | the client's request headers can bypass it |
| `Cache-Control` headers alone | browsers, CDNs, proxies | responses | HTTP semantics |
| **HybridCache** (`Microsoft.Extensions.Caching.Hybrid`, .NET 9+) | in-process memory + optional distributed cache (Redis) | **data** (objects) you choose, inside your code | your code: `GetOrCreateAsync`, tags |

Use output caching for read-mostly endpoints whose whole response can be reused; use HybridCache to cache data inside a handler or service (it also prevents a "stampede": concurrent misses for one key run the factory once). Response caching middleware is mostly legacy: a client sending `Cache-Control: no-cache` bypasses it, which makes it useless as server-side protection.

```csharp
// file: caching/app.cs
#:sdk Microsoft.NET.Sdk.Web
#:package Microsoft.Extensions.Caching.Hybrid@11.0.1
#:property PublishAot=false
using Microsoft.AspNetCore.OutputCaching;
using Microsoft.Extensions.Caching.Hybrid;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddOutputCache(o =>
{
    o.AddBasePolicy(b => b.Expire(TimeSpan.FromSeconds(30)));             // default for cached endpoints
    o.AddPolicy("Catalog", b => b.Expire(TimeSpan.FromMinutes(5)).SetVaryByQuery("category").Tag("catalog"));
});
builder.Services.AddHybridCache();
var app = builder.Build();
app.UseOutputCache();

var renders = 0;
app.MapGet("/catalog", (string? category) => $"render #{++renders} for {category ?? "all"}").CacheOutput("Catalog");

// Evict all responses tagged "catalog", e.g. after a product changes.
app.MapPost("/catalog/changed", async (IOutputCacheStore store, CancellationToken ct) =>
{
    await store.EvictByTagAsync("catalog", ct);
    return "evicted";
});

// HybridCache: cache data, not responses.
var loads = 0;
app.MapGet("/prices/{sku}", async (string sku, HybridCache cache, CancellationToken ct) =>
{
    var price = await cache.GetOrCreateAsync($"price:{sku}", async token =>
    {
        Interlocked.Increment(ref loads);
        await Task.Delay(100, token);                                       // a slow database or service
        return 19.90m;
    }, cancellationToken: ct);
    return $"{sku}: {price} (loaded {loads} time(s))";
});

app.Run("http://127.0.0.1:50767");
```

```console
$ cd caching
$ dotnet run app.cs &
$ curl -s -w "\n" "http://127.0.0.1:50767/catalog?category=books"
render #1 for books
$ curl -s -w "\n" "http://127.0.0.1:50767/catalog?category=books"; curl -s -w "\n" "http://127.0.0.1:50767/catalog?category=games"
render #1 for books
render #2 for games
$ curl -s -w "\n" -H "Cache-Control: no-cache" "http://127.0.0.1:50767/catalog?category=books"
render #1 for books
$ curl -s -w "\n" -X POST http://127.0.0.1:50767/catalog/changed; curl -s -w "\n" "http://127.0.0.1:50767/catalog?category=books"
evicted
render #3 for books
$ for i in 1 2 3; do (curl -s http://127.0.0.1:50767/prices/BOOK-1; echo) > price$i.txt & done; wait; cat price*.txt | sort | uniq -c
      3 BOOK-1: 19.90 (loaded 1 time(s))
```

Output caching served the second `books` request from the cache (still `render #1`), cached `games` separately (vary by query), ignored the client's `Cache-Control: no-cache` (the server decides), and rendered again after the tag was evicted. By default only `GET`/`HEAD` requests that return 200 and are not authenticated are cached, and responses that set cookies are not cached.

For HybridCache, three concurrent requests for the same key ran the factory **once** (three identical answers saying "loaded 1 time(s)", counted by `uniq -c`). Distributed caching with Redis, serialization, tags and invalidation across instances are covered in [guide 09](09-distributed-systems-and-aspire.md).

## 16. Response compression

Compressing responses saves bandwidth for text formats (JSON, HTML, CSV). Often a reverse proxy or CDN does it; when the app is exposed directly, use the middleware:

```csharp
// file: compression/app.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddResponseCompression(o => o.EnableForHttps = true);   // default providers: see below
var app = builder.Build();
app.UseResponseCompression();                                            // early, before endpoints write

app.MapGet("/orders", () => Enumerable.Range(1, 200).Select(i => new { id = i, sku = $"SKU-{i}", status = "Paid" }));
app.Run("http://127.0.0.1:50768");
```

```console
$ cd compression
$ dotnet run app.cs &
$ curl -s -o plain.json -w "identity: %{size_download} bytes\n" http://127.0.0.1:50768/orders
identity: 8385 bytes
$ for enc in gzip br zstd; do curl -s -D - -o /dev/null -H "Accept-Encoding: $enc" http://127.0.0.1:50768/orders | grep -i "content-encoding" | tr -d '\r'; curl -s -o /dev/null -w "  $enc: %{size_download} bytes\n" -H "Accept-Encoding: $enc" http://127.0.0.1:50768/orders; done
Content-Encoding: gzip
  gzip: 1571 bytes
Content-Encoding: br
  br: 791 bytes
Content-Encoding: zstd
  zstd: 502 bytes
```

The same 8 KB JSON shrank to about 1.6 KB with gzip, 0.8 KB with Brotli and 0.5 KB with Zstandard. **New in .NET 11**: the Zstandard (`zstd`) provider is included and enabled by default next to Brotli and gzip, and request *de*compression (`AddRequestDecompression`) accepts zstd too. Configure the quality with `builder.Services.Configure<ZstandardCompressionProviderOptions>(...)`; on .NET 10 only Brotli and gzip are built in.

`EnableForHttps` is off by default because compressing secret data together with attacker-controlled data over TLS enables the BREACH and CRIME attacks. Turn it on only for responses that do not mix secrets (such as CSRF tokens) with reflected user input, or leave compression to a proxy that knows the content. Compression costs CPU: measure before enabling it for small responses.

## 17. HttpClient and resilience

### Why `IHttpClientFactory`

`HttpClient` is the .NET HTTP client. Two classic mistakes:

- `new HttpClient()` per request: each instance opens new connections, and sockets stay in `TIME_WAIT` after disposal. Under load the machine runs out of ports (**socket exhaustion**).
- one static `HttpClient` forever: connections are reused, but **DNS changes are never seen** (the connection pool keeps talking to the old IP address).

`IHttpClientFactory` (`Microsoft.Extensions.Http`, part of ASP.NET Core and available to any host) solves both: it pools and recycles the underlying `HttpMessageHandler`s (every 2 minutes by default), applies configuration per client, and lets you add **delegating handlers** (logging, auth headers, resilience) as a pipeline.

| Style | Registration | Use |
|---|---|---|
| Basic | `services.AddHttpClient()` | `factory.CreateClient()` |
| Named | `services.AddHttpClient("inventory", c => c.BaseAddress = ...)` | `factory.CreateClient("inventory")` |
| **Typed** | `services.AddHttpClient<InventoryClient>(c => ...)` | inject `InventoryClient`, which receives a configured `HttpClient` |

Typed clients are the recommended style: the HTTP details live in one class with a meaningful API.

### Resilience with `Microsoft.Extensions.Http.Resilience`

Remote calls fail: timeouts, 503s during a deployment, dropped connections. The `Microsoft.Extensions.Http.Resilience` package (built on Polly v8) adds a **resilience pipeline** to a client. `AddStandardResilienceHandler()` configures a sensible default stack, from outside to inside:

1. **rate limiter** (concurrency limit, 1000 by default);
2. **total request timeout** (30 s): the limit for the whole operation, retries included;
3. **retry** (3 retries, exponential backoff with jitter, starting at 2 s; retries on 5xx, 408, 429 and network errors, honoring `Retry-After`);
4. **circuit breaker** (opens when 10% of requests fail within 30 s, with at least 100 requests);
5. **attempt timeout** (10 s per attempt).

To see it work, a small "inventory service" fails two out of every three requests:

```csharp
// file: http/inventory.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
var app = builder.Build();
var calls = 0;

app.MapGet("/stock/{sku}", (string sku) =>
{
    var n = Interlocked.Increment(ref calls);
    Console.WriteLine($"inventory: call {n} for {sku}");
    return n % 3 == 0
        ? Results.Ok(new StockLevel(sku, 17))
        : Results.StatusCode(StatusCodes.Status503ServiceUnavailable);   // transient failure
});
app.MapGet("/stock/missing/{sku}", (string sku) => Results.NotFound());
app.Run("http://127.0.0.1:50770");

record StockLevel(string Sku, int Available);
```

The client is a worker-style console app with a typed client:

```csharp
// file: http/client.cs
#:package Microsoft.Extensions.Hosting@11.0.0
#:package Microsoft.Extensions.Http.Resilience@11.0.1
#:property PublishAot=false
using System.Net;
using System.Net.Http.Json;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Http.Resilience;
using Microsoft.Extensions.Logging;

var builder = Host.CreateApplicationBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddTransient<AttemptLogger>();

builder.Services.AddHttpClient<InventoryClient>(c =>
    {
        c.BaseAddress = new Uri("http://127.0.0.1:50770/");
        c.DefaultRequestHeaders.Add("User-Agent", "orders-service");
    })
    .AddStandardResilienceHandler(o =>
    {
        o.Retry.Delay = TimeSpan.FromMilliseconds(100);    // demo: short backoff (default 2 s)
        o.Retry.MaxRetryAttempts = 3;
        o.AttemptTimeout.Timeout = TimeSpan.FromSeconds(2);
    });
// Handlers added AFTER the resilience handler sit inside it, so they see every attempt.
builder.Services.AddHttpClient<InventoryClient>().AddHttpMessageHandler<AttemptLogger>();

using var host = builder.Build();
var inventory = host.Services.GetRequiredService<InventoryClient>();

var stock = await inventory.GetStockAsync("BOOK-1");
Console.WriteLine($"result: {stock}");
Console.WriteLine($"missing: {await inventory.GetStockAsync("missing/NOPE") as object ?? "(not found)"}");

class InventoryClient(HttpClient http)
{
    public async Task<StockLevel?> GetStockAsync(string sku, CancellationToken ct = default)
    {
        using var response = await http.GetAsync($"stock/{sku}", ct);
        if (response.StatusCode == HttpStatusCode.NotFound) return null;     // an expected answer, not an error
        response.EnsureSuccessStatusCode();                                  // throws HttpRequestException otherwise
        return await response.Content.ReadFromJsonAsync<StockLevel>(ct);
    }
}

record StockLevel(string Sku, int Available);

class AttemptLogger : DelegatingHandler
{
    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken ct)
    {
        var response = await base.SendAsync(request, ct);
        Console.WriteLine($"client: {request.Method} {request.RequestUri!.PathAndQuery} -> {(int)response.StatusCode}");
        return response;
    }
}
```

```console
$ cd http
$ dotnet run inventory.cs > inventory.log &
$ curl -s -o /dev/null http://127.0.0.1:50770/stock/missing/warmup
$ dotnet run client.cs
client: GET /stock/BOOK-1 -> 503
client: GET /stock/BOOK-1 -> 503
client: GET /stock/BOOK-1 -> 200
result: StockLevel { Sku = BOOK-1, Available = 17 }
client: GET /stock/missing/NOPE -> 404
missing: (not found)
$ sleep 1; cat inventory.log
inventory: call 1 for BOOK-1
inventory: call 2 for BOOK-1
inventory: call 3 for BOOK-1
```

The typed client asked once; the resilience handler made **three attempts** (two 503s, then 200), with short exponential delays in between, and the caller only saw the successful result. The inventory log confirms three calls. The `404` was not retried: it is not a transient error, and the typed client turned it into `null`, which is how an expected "not found" should be handled.

If all attempts fail, the caller gets the last response (here `EnsureSuccessStatusCode` would throw `HttpRequestException`), or a `TimeoutRejectedException` / `BrokenCircuitException` from the pipeline.

### Custom pipelines

`AddResilienceHandler("name", pipeline => ...)` builds your own pipeline from Polly strategies:

```csharp
builder.Services.AddHttpClient<PaymentClient>(c => c.BaseAddress = new Uri("https://payments.example.com"))
    .AddResilienceHandler("payments", pipeline =>
    {
        pipeline.AddTimeout(TimeSpan.FromSeconds(10));                   // total
        pipeline.AddRetry(new HttpRetryStrategyOptions
        {
            MaxRetryAttempts = 2,
            BackoffType = DelayBackoffType.Exponential,
            UseJitter = true,
            // Payments are not idempotent: retry only when the request certainly did not reach the server.
            ShouldHandle = args => ValueTask.FromResult(args.Outcome.Exception is HttpRequestException),
        });
        pipeline.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions
        {
            FailureRatio = 0.5, MinimumThroughput = 10, BreakDuration = TimeSpan.FromSeconds(15),
        });
        pipeline.AddTimeout(TimeSpan.FromSeconds(3));                    // per attempt
    });
```

Rules for retries:

- Retry only **idempotent** operations (GET, PUT, DELETE) or operations protected by an **idempotency key**. A retried `POST /payments` can charge a customer twice. The standard handler retries all methods by default; `o.Retry.DisableForUnsafeHttpMethods()` turns retries off for POST, PATCH and CONNECT.
- Keep the total timeout below the caller's own timeout, and propagate the `CancellationToken`.
- Retrying at every layer multiplies attempts (3 retries × 3 retries × 3 retries = 64 calls). Retry close to the failing dependency, once.
- `AddStandardHedgingHandler()` sends parallel requests to several endpoints instead of waiting for one (for latency-critical reads).

More on resilience patterns (outbox, idempotency, service discovery with `https+http://inventory`) in [guide 09](09-distributed-systems-and-aspire.md). Testing `HttpClient` code with fake handlers is in [guide 05](05-testing.md).

## 18. API versioning

When an API changes incompatibly (a renamed field, a different status code), existing clients must keep working. **API versioning** serves several versions side by side. ASP.NET Core has no built-in versioning; the standard library is **Asp.Versioning** (formerly `Microsoft.AspNetCore.Mvc.Versioning`, now maintained by the .NET Foundation): `Asp.Versioning.Http` for minimal APIs, `Asp.Versioning.Mvc` for controllers, `Asp.Versioning.Mvc.ApiExplorer`/`Asp.Versioning.OpenApi` for OpenAPI documents per version.

Ways to carry the version: in the **URL** (`/api/v2/orders`, most visible and cache-friendly), in a **query string** (`?api-version=2.0`), in a **header** (`X-Api-Version: 2`) or in the **media type** (`Accept: application/json;v=2`).

```csharp
// file: versioning/app.cs
#:sdk Microsoft.NET.Sdk.Web
#:package Asp.Versioning.Http@10.2.3
#:property PublishAot=false
using Asp.Versioning;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddApiVersioning(o =>
{
    o.DefaultApiVersion = new ApiVersion(1);
    o.AssumeDefaultVersionWhenUnspecified = true;      // requests without a version get 1.0
    o.ReportApiVersions = true;                        // api-supported-versions / api-deprecated-versions headers
    o.ApiVersionReader = ApiVersionReader.Combine(
        new UrlSegmentApiVersionReader(),
        new HeaderApiVersionReader("X-Api-Version"),
        new QueryStringApiVersionReader("api-version"));
});
var app = builder.Build();

var orders = app.NewVersionedApi("Orders");

// Version 1 (deprecated): total as a number.
var v1 = orders.MapGroup("/api/v{version:apiVersion}/orders").HasDeprecatedApiVersion(1.0);
v1.MapGet("/{id:int}", (int id) => new { id, total = 36.00m });

// Version 2: total with currency.
var v2 = orders.MapGroup("/api/v{version:apiVersion}/orders").HasApiVersion(2.0);
v2.MapGet("/{id:int}", (int id) => new { id, total = new { amount = 36.00m, currency = "EUR" } });

// The same endpoints without a version in the path, for header and query string versioning.
var unversioned = orders.MapGroup("/orders").HasDeprecatedApiVersion(1.0).HasApiVersion(2.0);
unversioned.MapGet("/{id:int}", (int id, ApiVersion version) => $"order {id}, served as v{version}");

app.Run("http://127.0.0.1:50775");
```

```console
$ cd versioning
$ dotnet run app.cs &
$ curl -s -w "\n" http://127.0.0.1:50775/api/v1/orders/7
{"id":7,"total":36.00}
$ curl -s -D - http://127.0.0.1:50775/api/v2/orders/7 | grep -v -i -E "^(Date|Server|Transfer-Encoding|Content-Type)"
HTTP/1.1 200 OK
api-supported-versions: 2.0
api-deprecated-versions: 1.0

{"id":7,"total":{"amount":36.00,"currency":"EUR"}}
$ curl -s -w " %{http_code}\n" http://127.0.0.1:50775/api/v3/orders/7
 404
$ curl -s -w "\n" http://127.0.0.1:50775/orders/7
order 7, served as v1
$ curl -s -w "\n" -H "X-Api-Version: 2.0" http://127.0.0.1:50775/orders/7
order 7, served as v2.0
$ curl -s -w "\n" "http://127.0.0.1:50775/orders/7?api-version=2"
order 7, served as v2
$ curl -s -w " %{http_code}\n" "http://127.0.0.1:50775/orders/7?api-version=3"
 400
```

Observations:

- `ReportApiVersions` added `api-supported-versions` and `api-deprecated-versions` headers, so clients (and their monitoring) can notice that v1 is going away. For a formal deprecation date use the `Deprecation` and `Sunset` headers, which Asp.Versioning can emit through *sunset policies* (`o.Policies.Sunset(1.0).Effective(...)`).
- An unknown version in the URL (`v3`) gave 404 with no body: no endpoint matches that version. With query string or header versioning, an unsupported version (`api-version=3`) gives **400 Bad Request** instead, here with an empty body.
- `ApiVersion` can be injected into a handler; it prints the version as the client wrote it (`2.0` from the header, `2` from the query string). Compare versions as `ApiVersion` objects, not strings.
- The library ships analyzers. Building this file reports warning **AV0016**: `AssumeDefaultVersionWhenUnspecified` is meant only for APIs that existed before versioning was added, because it hides the version from clients. A new API should require an explicit version.

Guidelines: version only for breaking changes (adding a field is not breaking for tolerant clients); prefer the URL segment for public APIs; keep at most two or three versions alive; generate one OpenAPI document per version (`Asp.Versioning.OpenApi` integrates with `AddOpenApi`).

## 19. SignalR

**SignalR** is a real-time messaging framework: clients and server call methods on each other over a persistent connection. It picks the best **transport** (WebSockets, then Server-Sent Events, then long polling), reconnects, groups connections, and has clients for .NET, JavaScript/TypeScript, Java and Swift. Typical uses: live order status, dashboards, chat, notifications.

A **hub** is the server-side class clients connect to. Clients call hub methods; the server calls client methods through `Clients.All`, `Clients.Group(...)`, `Clients.User(...)`, `Clients.Caller`. A **strongly typed hub** (`Hub<IOrderClient>`) replaces magic strings for client methods with an interface.

```csharp
// file: signalr/server.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using System.Runtime.CompilerServices;
using Microsoft.AspNetCore.SignalR;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddSignalR();
var app = builder.Build();

app.MapHub<OrdersHub>("/hubs/orders");

// Server-initiated push from ordinary code (an endpoint, a background service): IHubContext.
app.MapPost("/orders/{id:int}/ship", async (int id, IHubContext<OrdersHub, IOrderClient> hub) =>
{
    await hub.Clients.Group($"order-{id}").OrderStatusChanged(id, "Shipped");
    return "notified";
});
app.Run("http://127.0.0.1:50780");

public interface IOrderClient
{
    Task OrderStatusChanged(int orderId, string status);
    Task Notice(string text);
}

public class OrdersHub : Hub<IOrderClient>
{
    public override async Task OnConnectedAsync() =>
        await Clients.Caller.Notice("welcome");

    // Client -> server: subscribe to one order's updates.
    public async Task Follow(int orderId)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, $"order-{orderId}");
        await Clients.Caller.Notice($"following order {orderId}");
    }

    // Client -> server with a return value.
    public int CountItems(int[] quantities) => quantities.Sum();

    // Server -> client streaming.
    public async IAsyncEnumerable<string> TrackShipment(int orderId, [EnumeratorCancellation] CancellationToken ct)
    {
        foreach (var step in new[] { "picked", "packed", "handed to carrier" })
        {
            await Task.Delay(50, ct);
            yield return $"order {orderId}: {step}";
        }
    }
}
```

```csharp
// file: signalr/client.cs
#:package Microsoft.AspNetCore.SignalR.Client@11.0.0
#:property PublishAot=false
using Microsoft.AspNetCore.SignalR.Client;

var connection = new HubConnectionBuilder()
    .WithUrl("http://127.0.0.1:50780/hubs/orders")
    .WithAutomaticReconnect()                         // 0, 2, 10, 30 s delays by default
    .Build();

var shipped = new TaskCompletionSource();
connection.On<string>("Notice", text => Console.WriteLine($"notice: {text}"));
connection.On<int, string>("OrderStatusChanged", (id, status) =>
{
    Console.WriteLine($"push: order {id} is now {status}");
    shipped.TrySetResult();
});

await connection.StartAsync();

await connection.InvokeAsync("Follow", 42);
Console.WriteLine($"CountItems returned {await connection.InvokeAsync<int>("CountItems", new[] { 2, 3, 5 })}");

await foreach (var update in connection.StreamAsync<string>("TrackShipment", 42))
    Console.WriteLine($"stream: {update}");

// Someone ships the order through the HTTP API; the server pushes to the group.
using var http = new HttpClient();
await http.PostAsync("http://127.0.0.1:50780/orders/42/ship", null);
await shipped.Task.WaitAsync(TimeSpan.FromSeconds(10));

await connection.StopAsync();
```

```console
$ cd signalr
$ dotnet run server.cs &
$ curl -s -o /dev/null -X POST http://127.0.0.1:50780/hubs/orders/negotiate?negotiateVersion=1
$ dotnet run client.cs
notice: welcome
notice: following order 42
CountItems returned 10
stream: order 42: picked
stream: order 42: packed
stream: order 42: handed to carrier
push: order 42 is now Shipped
```

The curl line only waits until the server is up (`negotiate` is the first HTTP request every SignalR client makes, to agree on the transport). Then the client:

1. received `welcome`, sent from `OnConnectedAsync`;
2. joined the group `order-42` and got the confirmation through `Clients.Caller`;
3. called a method with a return value (`InvokeAsync<int>`);
4. consumed a server-to-client stream (`StreamAsync<T>` / `IAsyncEnumerable<T>` on the hub);
5. received a push triggered by an ordinary HTTP endpoint through `IHubContext<OrdersHub, IOrderClient>`.

Things to know:

- **Hubs are transient**: a new instance per invocation. Do not store state in fields; use groups, a cache or a database.
- **Scale-out**: connections live in one server process. With several instances, add a **backplane** so a message sent on one instance reaches clients on the others: Redis (`AddStackExchangeRedis()`) or Azure SignalR Service. Load balancers need sticky sessions unless every client uses WebSockets only (skip negotiation).
- **Authentication**: hubs use the normal authentication (`[Authorize]` on the hub or methods). Browsers cannot set headers on WebSockets, so JWTs are sent in the `access_token` query string; read it in `JwtBearerEvents.OnMessageReceived` for the hub path. .NET 11 adds **authentication refresh** (`options.EnableAuthenticationRefresh` on `MapHub`, `WithAuthenticationRefresh` on the .NET client) so long-lived connections survive token expiry, and lets a client cancel a running hub invocation by passing a `CancellationToken` to `InvokeAsync`.
- **Protocol**: JSON by default; MessagePack (`AddMessagePackProtocol`) is smaller and faster. C# union types (.NET 11) need the JSON protocol.

## 20. gRPC

**gRPC** is a high-performance RPC framework: services and messages are defined in a **`.proto`** file (Protocol Buffers), code is generated for server and client, and calls travel as compact binary messages over **HTTP/2**. Compared with JSON over HTTP it is faster and strictly typed, supports streaming in both directions, and has deadlines and cancellation built in. It is a good fit for service-to-service calls; browsers need gRPC-Web or JSON transcoding.

ASP.NET Core hosts gRPC services (`Grpc.AspNetCore`), and `Grpc.Net.Client` is the .NET client. Code generation is done at build time by `Grpc.Tools`, which works with normal projects, so this example uses two projects that share one `.proto` file.

```protobuf
// file: grpc/protos/orders.proto
syntax = "proto3";

option csharp_namespace = "Orders.Grpc";

package orders.v1;

import "google/protobuf/timestamp.proto";

service OrderService {
  // Unary: one request, one response.
  rpc GetOrder (GetOrderRequest) returns (OrderReply);
  // Server streaming: one request, a stream of responses.
  rpc WatchOrder (GetOrderRequest) returns (stream OrderEvent);
}

message GetOrderRequest {
  int32 number = 1;
}

message OrderReply {
  int32 number = 1;
  string status = 2;
  double total = 3;
  repeated string skus = 4;
}

message OrderEvent {
  int32 number = 1;
  string status = 2;
  google.protobuf.Timestamp at = 3;
}
```

Field numbers (`= 1`, `= 2`) identify fields on the wire: never change or reuse them; add new fields with new numbers and old clients keep working.

### The server

```xml
<!-- file: grpc/Server/Server.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Grpc.AspNetCore" Version="2.85.0" />
    <Protobuf Include="../protos/orders.proto" GrpcServices="Server" Link="Protos/orders.proto" />
  </ItemGroup>
</Project>
```

```csharp
// file: grpc/Server/Program.cs
using Google.Protobuf.WellKnownTypes;
using Grpc.Core;
using Microsoft.AspNetCore.Server.Kestrel.Core;
using Orders.Grpc;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddGrpc(o => o.EnableDetailedErrors = false);
builder.WebHost.ConfigureKestrel(k =>
    // gRPC needs HTTP/2. Without TLS, the endpoint must be HTTP/2-only ("h2c", prior knowledge).
    k.ListenLocalhost(50785, listen => listen.Protocols = HttpProtocols.Http2));

var app = builder.Build();
app.MapGrpcService<OrderGrpcService>();
app.MapGet("/", () => "gRPC endpoint; use a gRPC client");
app.Run();

// The generated base class OrderService.OrderServiceBase comes from orders.proto.
class OrderGrpcService(ILogger<OrderGrpcService> log) : OrderService.OrderServiceBase
{
    public override Task<OrderReply> GetOrder(GetOrderRequest request, ServerCallContext context)
    {
        if (request.Number != 42)
            throw new RpcException(new Status(StatusCode.NotFound, $"Order {request.Number} not found"));

        var reply = new OrderReply { Number = 42, Status = "Paid", Total = 36.0 };
        reply.Skus.Add(["BOOK-1", "PEN-3"]);                // repeated fields are read-only collections
        return Task.FromResult(reply);
    }

    public override async Task WatchOrder(GetOrderRequest request, IServerStreamWriter<OrderEvent> stream,
                                          ServerCallContext context)
    {
        foreach (var status in new[] { "Paid", "Packed", "Shipped" })
        {
            await Task.Delay(100, context.CancellationToken);   // cancelled if the client goes away or the deadline passes
            await stream.WriteAsync(new OrderEvent
            {
                Number = request.Number,
                Status = status,
                At = Timestamp.FromDateTime(DateTime.UtcNow),
            });
        }
    }
}
```

### The client

```xml
<!-- file: grpc/Client/Client.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Grpc.Net.Client" Version="2.85.0" />
    <PackageReference Include="Google.Protobuf" Version="3.36.2" />
    <PackageReference Include="Grpc.Tools" Version="2.86.0" PrivateAssets="All" />
    <Protobuf Include="../protos/orders.proto" GrpcServices="Client" Link="Protos/orders.proto" />
  </ItemGroup>
</Project>
```

```csharp
// file: grpc/Client/Program.cs
using Grpc.Core;
using Grpc.Net.Client;
using Orders.Grpc;

using var channel = GrpcChannel.ForAddress("http://localhost:50785");   // reuse channels: they are expensive
var client = new OrderService.OrderServiceClient(channel);

// Unary call.
OrderReply order = await client.GetOrderAsync(new GetOrderRequest { Number = 42 });
Console.WriteLine($"order {order.Number}: {order.Status}, total {order.Total}, skus [{string.Join(", ", order.Skus)}]");

// Errors travel as a status code + message.
try
{
    await client.GetOrderAsync(new GetOrderRequest { Number = 7 });
}
catch (RpcException ex)
{
    Console.WriteLine($"error: {ex.StatusCode} - {ex.Status.Detail}");
}

// Server streaming with a deadline.
using var call = client.WatchOrder(new GetOrderRequest { Number = 42 }, deadline: DateTime.UtcNow.AddSeconds(5));
await foreach (var e in call.ResponseStream.ReadAllAsync())
    Console.WriteLine($"event: order {e.Number} -> {e.Status} (timestamp set: {e.At is not null})");

// A deadline shorter than the time to the first event.
try
{
    using var slow = client.WatchOrder(new GetOrderRequest { Number = 42 }, deadline: DateTime.UtcNow.AddMilliseconds(50));
    await foreach (var e in slow.ResponseStream.ReadAllAsync()) Console.WriteLine($"event: {e.Status}");
}
catch (RpcException ex)
{
    Console.WriteLine($"error: {ex.StatusCode}");
}
```

```console
$ cd grpc/Server
$ dotnet build 2>&1 | grep -E "Warn|Error" | head -2
    1 Warning(s)
    0 Error(s)
$ dotnet run --no-build &
$ cd ../Client
$ dotnet build 2>&1 | grep -E "Warn|Error" | head -2
    0 Warning(s)
    0 Error(s)
$ curl -s --http2-prior-knowledge -o /dev/null -w "%{http_code}\n" http://localhost:50785/
200
$ dotnet run --no-build
order 42: Paid, total 36, skus [BOOK-1, PEN-3]
error: NotFound - Order 7 not found
event: order 42 -> Paid (timestamp set: True)
event: order 42 -> Packed (timestamp set: True)
event: order 42 -> Shipped (timestamp set: True)
error: DeadlineExceeded
```

What to notice:

- The client and server share only the `.proto` file. `GrpcServices="Server"` generates the abstract `OrderService.OrderServiceBase`; `GrpcServices="Client"` generates `OrderService.OrderServiceClient`. The web SDK project gets `Grpc.Tools` through `Grpc.AspNetCore`; the console client references it explicitly.
- Kestrel listens with `HttpProtocols.Http2` only, because plain-text HTTP/2 cannot be negotiated (no TLS, so no ALPN). With HTTPS, the default `Http1AndHttp2` works. The curl check uses `--http2-prior-knowledge` for the same reason.
- Errors are `RpcException`s with a **status code** (`NotFound`, `InvalidArgument`, `Unavailable`, `DeadlineExceeded`, ...) instead of HTTP status codes.
- The **deadline** is sent to the server, where it cancels `context.CancellationToken`; the client got `DeadlineExceeded` without waiting for the server. Always set deadlines on gRPC calls; there is no default.

In ASP.NET Core apps, register clients with the factory (`Grpc.Net.ClientFactory`): `builder.Services.AddGrpcClient<OrderService.OrderServiceClient>(o => o.Address = new Uri("https://orders"))`, which also supports the resilience handlers of [section 17](#17-httpclient-and-resilience). Other features: client streaming and bidirectional streaming (`stream` on the request), interceptors (the gRPC equivalent of middleware), `Grpc.AspNetCore.Server.Reflection` for tools like `grpcurl`, and health checks (`Grpc.AspNetCore.HealthChecks`).

### JSON transcoding (brief, not run)

**gRPC JSON transcoding** (`Microsoft.AspNetCore.Grpc.JsonTranscoding`, .NET 7+) exposes the same gRPC service as a REST/JSON API, using `google.api.http` annotations in the `.proto` file. Browsers and tools that cannot speak gRPC can then call it:

```protobuf
import "google/api/annotations.proto";

service OrderService {
  rpc GetOrder (GetOrderRequest) returns (OrderReply) {
    option (google.api.http) = { get: "/v1/orders/{number}" };
  }
}
```

```csharp
builder.Services.AddGrpc().AddJsonTranscoding();
// GET /v1/orders/42  ->  {"number":42,"status":"Paid","total":36,"skus":["BOOK-1","PEN-3"]}
```

The `google/api/annotations.proto` and `http.proto` files must be available to the protobuf compiler (copy them from the googleapis repository into the project). This was not run here. Note that the `Microsoft.AspNetCore.Grpc.Swagger` package, which produced OpenAPI documents for transcoded services, is **deprecated in .NET 11**.

## 21. WebSockets

A **WebSocket** is a full-duplex connection that starts as an HTTP request with an `Upgrade` header and then carries text or binary **messages** in both directions. Use raw WebSockets when you need your own protocol or interoperate with a non-.NET system; for application messaging, SignalR ([section 19](#19-signalr)) adds reconnection, groups, serialization and scale-out on top.

```csharp
// file: websockets/server.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using System.Net.WebSockets;
using System.Text;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
var app = builder.Build();
app.UseWebSockets(new WebSocketOptions { KeepAliveInterval = TimeSpan.FromSeconds(30) });

app.Map("/ws/orders", async (HttpContext http, CancellationToken ct) =>
{
    if (!http.WebSockets.IsWebSocketRequest)
        return Results.BadRequest("WebSocket requests only");

    using WebSocket socket = await http.WebSockets.AcceptWebSocketAsync();
    var buffer = new byte[4096];
    while (true)
    {
        var received = await socket.ReceiveAsync(buffer, ct);
        if (received.MessageType == WebSocketMessageType.Close)
        {
            await socket.CloseAsync(WebSocketCloseStatus.NormalClosure, "bye", ct);
            break;
        }
        var text = Encoding.UTF8.GetString(buffer, 0, received.Count);   // assumes small, single-frame messages
        var reply = Encoding.UTF8.GetBytes($"ack: {text.ToUpperInvariant()}");
        await socket.SendAsync(reply, WebSocketMessageType.Text, endOfMessage: true, ct);
    }
    return Results.Empty;
});

app.Run("http://127.0.0.1:50788");
```

```csharp
// file: websockets/client.cs
using System.Net.WebSockets;
using System.Text;

using var socket = new ClientWebSocket();
await socket.ConnectAsync(new Uri("ws://127.0.0.1:50788/ws/orders"), CancellationToken.None);
Console.WriteLine($"state: {socket.State}");

var buffer = new byte[4096];
foreach (var message in new[] { "follow 42", "follow 43" })
{
    await socket.SendAsync(Encoding.UTF8.GetBytes(message), WebSocketMessageType.Text, true, CancellationToken.None);
    var result = await socket.ReceiveAsync(buffer, CancellationToken.None);
    Console.WriteLine(Encoding.UTF8.GetString(buffer, 0, result.Count));
}

await socket.CloseAsync(WebSocketCloseStatus.NormalClosure, "done", CancellationToken.None);
Console.WriteLine($"state: {socket.State}, server said: {socket.CloseStatusDescription}");
```

```console
$ cd websockets
$ dotnet run server.cs &
$ curl -s -w " %{http_code}\n" http://127.0.0.1:50788/ws/orders
"WebSocket requests only" 400
$ dotnet run client.cs
state: Open
ack: FOLLOW 42
ack: FOLLOW 43
state: Closed, server said: bye
```

A real implementation must handle messages larger than the buffer (loop until `EndOfMessage`), limit message sizes, authenticate the upgrade request, and process sends one at a time (a `WebSocket` allows only one outstanding `SendAsync` and one `ReceiveAsync`). WebSockets over HTTP/2 (RFC 8441) are supported by Kestrel since .NET 7; `ClientWebSocket` uses HTTP/1.1 unless you set `HttpVersion`.

## 22. Server-Sent Events

**Server-Sent Events (SSE)** is a one-way stream from server to client over a normal HTTP response with `Content-Type: text/event-stream`. Each event is a few `field: value` lines (`event:`, `data:`, `id:`, `retry:`) followed by an empty line. Browsers consume it with `EventSource` and reconnect automatically (sending `Last-Event-ID`). It works through most proxies and is simpler than WebSockets when only the server talks: order status updates, progress bars, streamed AI responses.

Since .NET 10, minimal APIs return SSE with **`TypedResults.ServerSentEvents`**, which takes an `IAsyncEnumerable<T>` (data only) or `IAsyncEnumerable<SseItem<T>>` (with event type, id and retry per item). Returning the `IAsyncEnumerable<SseItem<T>>` directly does **not** produce SSE: it would be serialized as a JSON array.

```csharp
// file: sse/server.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using System.Net.ServerSentEvents;
using System.Runtime.CompilerServices;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
var app = builder.Build();

// Data-only events: each item is serialized as JSON in a "data:" line.
app.MapGet("/orders/{id:int}/status", (int id, CancellationToken ct) =>
    TypedResults.ServerSentEvents(StatusUpdates(id, ct), eventType: "status"));

// Full control per event: type, id (for Last-Event-ID resumption), retry interval.
app.MapGet("/orders/{id:int}/events", (int id, HttpRequest request, CancellationToken ct) =>
{
    var lastId = int.TryParse(request.Headers["Last-Event-ID"], out var l) ? l : 0;
    return TypedResults.ServerSentEvents(Events(id, lastId, ct));
});

app.Run("http://127.0.0.1:50789");

static async IAsyncEnumerable<OrderStatus> StatusUpdates(int id, [EnumeratorCancellation] CancellationToken ct)
{
    foreach (var s in new[] { "Paid", "Packed", "Shipped" })
    {
        await Task.Delay(50, ct);
        yield return new OrderStatus(id, s);
    }
}

static async IAsyncEnumerable<SseItem<string>> Events(int id, int afterId, [EnumeratorCancellation] CancellationToken ct)
{
    var steps = new[] { "picked", "packed", "shipped" };
    for (var n = afterId + 1; n <= steps.Length; n++)
    {
        await Task.Delay(50, ct);
        yield return new SseItem<string>($"order {id} {steps[n - 1]}", eventType: "progress")
        {
            EventId = n.ToString(),
            ReconnectionInterval = TimeSpan.FromSeconds(5),
        };
    }
}

record OrderStatus(int OrderId, string Status);
```

```console
$ cd sse
$ dotnet run server.cs &
$ curl -s -N -D - http://127.0.0.1:50789/orders/42/status | grep -v -i -E "^(Date|Server)"
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache,no-store
Content-Encoding: identity
Pragma: no-cache
Transfer-Encoding: chunked

event: status
data: {"orderId":42,"status":"Paid"}

event: status
data: {"orderId":42,"status":"Packed"}

event: status
data: {"orderId":42,"status":"Shipped"}
$ curl -s -N -H "Last-Event-ID: 1" http://127.0.0.1:50789/orders/42/events
event: progress
data: order 42 packed
id: 2
retry: 5000

event: progress
data: order 42 shipped
id: 3
retry: 5000
```

The second request resumed after event 1, as a reconnecting `EventSource` would. On the client side, .NET reads SSE streams with `SseParser` (`System.Net.ServerSentEvents`, the same namespace as `SseItem<T>`):

```csharp
// file: sse/client.cs
using System.Net.ServerSentEvents;

using var http = new HttpClient();
await using var stream = await http.GetStreamAsync("http://127.0.0.1:50789/orders/7/events");
await foreach (SseItem<string> item in SseParser.Create(stream).EnumerateAsync())
    Console.WriteLine($"{item.EventType} #{item.EventId}: {item.Data}");
```

```console
$ cd sse
$ dotnet run server.cs &
$ curl -s -o /dev/null http://127.0.0.1:50789/orders/1/events
$ dotnet run client.cs
progress #1: order 7 picked
progress #2: order 7 packed
progress #3: order 7 shipped
```

Behind a reverse proxy, make sure response buffering is off for SSE paths (for nginx, `proxy_buffering off;` or the `X-Accel-Buffering: no` header), or events arrive in bursts. With OpenAPI 3.2 (.NET 11), `text/event-stream` responses are documented with an `itemSchema` describing each event.

## 23. Static files

The static files middleware serves files from the **web root** (`wwwroot` by default) without going through endpoints.

```csharp
// file: static/app.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using Microsoft.Net.Http.Headers;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
var app = builder.Build();

app.UseDefaultFiles();                       // "/" -> "/index.html" (must come before UseStaticFiles)
app.UseStaticFiles(new StaticFileOptions
{
    OnPrepareResponse = ctx =>               // cache headers for static assets
        ctx.Context.Response.Headers[HeaderNames.CacheControl] = "public,max-age=3600",
});
app.MapGet("/api/ping", () => "pong");
app.MapFallbackToFile("index.html");         // single-page app: unknown routes get index.html

app.Run("http://127.0.0.1:50790");
```

```html
<!-- file: static/wwwroot/index.html -->
<!doctype html>
<html><head><title>Orders</title></head>
<body><h1>Orders</h1><script src="/js/app.js"></script></body></html>
```

```javascript
// file: static/wwwroot/js/app.js
document.querySelector("h1").textContent += " (loaded)";
```

```console
$ cd static
$ dotnet run app.cs &
$ curl -s -w "\n" http://127.0.0.1:50790/api/ping
pong
$ curl -s -D - -o /dev/null http://127.0.0.1:50790/js/app.js | grep -i -E "^(HTTP|Content-Type|Cache-Control|ETag|Last-Modified)" | sed -E 's/(ETag|Last-Modified): .*/\1: .../'
HTTP/1.1 200 OK
Content-Type: text/javascript
Cache-Control: public,max-age=3600
ETag: ...
Last-Modified: ...
$ curl -s http://127.0.0.1:50790/ | grep -o "<title>.*</title>"
<title>Orders</title>
$ curl -s http://127.0.0.1:50790/orders/42/details | grep -o "<title>.*</title>"
<title>Orders</title>
$ curl -s --path-as-is -o /dev/null -w "%{http_code}\n" http://127.0.0.1:50790/../app.cs
404
$ curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:50790/missing.png
404
```

Static files get `ETag` and `Last-Modified` headers automatically, so browsers can revalidate with `If-None-Match` and receive 304. The deep link `/orders/42/details` returned `index.html` thanks to the fallback, which is what client-side routers need. Path traversal (`/../app.cs`, sent literally with `--path-as-is`) gets 404: only files under the web root are served. `/missing.png` is also a 404 rather than `index.html`, because `MapFallbackToFile` only matches paths without a file extension.

**`MapStaticAssets()`** (.NET 9+) is the newer, endpoint-based alternative used by the project templates: at build time it fingerprints and compresses (gzip, Brotli) the files in `wwwroot` and serves them with strong `ETag`s and immutable caching for fingerprinted URLs. It relies on a build-time manifest produced by the web SDK for projects; use `UseStaticFiles` for files that are not known at build time (user uploads) or, as here, in a file-based app. Large public assets are better served by a CDN.

## 24. HTTP logging, OpenTelemetry and health endpoints

### HTTP logging

The **HTTP logging middleware** logs requests and responses (method, path, status, duration, selected headers, optionally bodies). It is the quickest way to see what reaches the app.

```csharp
// file: observe/httplog.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using Microsoft.AspNetCore.HttpLogging;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Logging.AddConsole();
builder.Logging.AddFilter("Microsoft", LogLevel.Warning);                          // hide other framework logs
builder.Logging.AddFilter("Microsoft.AspNetCore.HttpLogging", LogLevel.Information);
builder.Services.AddHttpLogging(o =>
{
    o.LoggingFields = HttpLoggingFields.RequestMethod | HttpLoggingFields.RequestPath | HttpLoggingFields.RequestQuery
                    | HttpLoggingFields.ResponseStatusCode | HttpLoggingFields.RequestHeaders | HttpLoggingFields.Duration;
    o.RequestHeaders.Add("X-Tenant");             // only listed headers are logged in clear text
    o.CombineLogs = true;                         // one log entry per request instead of several
});
var app = builder.Build();
app.UseHttpLogging();

app.MapGet("/orders/{id:int}", (int id) => new { id });
app.Run("http://127.0.0.1:50791");
```

```console
$ cd observe
$ dotnet run httplog.cs > httplog.log &
$ curl -s -o /dev/null -H "X-Tenant: acme" -H "Authorization: Bearer secret-token" "http://127.0.0.1:50791/orders/42?expand=items"
$ sleep 1; sed -E -e 's/Duration: [0-9.]+/Duration: <ms>/' -e 's#curl/[0-9.]+#curl/<version>#' httplog.log
info: Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware[9]
      Request and Response:
      Method: GET
      PathBase:
      Path: /orders/42
      QueryString: ?expand=items
      Accept: */*
      Host: 127.0.0.1:50791
      User-Agent: curl/<version>
      Authorization: [Redacted]
      X-Tenant: acme
      StatusCode: 200
      Duration: <ms>
```

The `Authorization` header was logged as `[Redacted]`: only headers you list in `RequestHeaders`/`ResponseHeaders` are logged in clear text (a small set like `Accept` and `User-Agent` is listed by default). Request and response **bodies** can be logged too (`RequestBody`, `ResponseBody`, `RequestBodyLogLimit`), but they may contain personal data: enable them only temporarily. Use `.WithHttpLogging(...)` or `.DisableHttpLogging()` per endpoint, and `IHttpLoggingInterceptor` to redact or enrich per request. For an access log in W3C format (like IIS), use `AddW3CLogging`.

### OpenTelemetry for ASP.NET Core

ASP.NET Core creates an `Activity` for every request (source `Microsoft.AspNetCore`) and publishes metrics (`http.server.request.duration`, active requests, Kestrel connections, ...). **In .NET 11 the request activity carries the standard OpenTelemetry attributes natively** (`http.request.method`, `http.route`, `http.response.status_code`, `url.path`, ...); before, the `OpenTelemetry.Instrumentation.AspNetCore` package had to add them. The instrumentation package is still useful for filtering and enrichment.

```csharp
// file: observe/otel.cs
#:sdk Microsoft.NET.Sdk.Web
#:package OpenTelemetry.Extensions.Hosting@1.21.0
#:package OpenTelemetry.Exporter.Console@1.21.0
#:property PublishAot=false
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService("orders-api"))
    .WithTracing(t => t
        .AddSource("Microsoft.AspNetCore")          // the built-in request activities
        .AddConsoleExporter());
var app = builder.Build();

app.MapGet("/orders/{id:int}", (int id) => new { id });
app.Run("http://127.0.0.1:50792");
```

```console
$ cd observe
$ dotnet run otel.cs > otel.log &
$ curl -s -w "\n" -H "traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01" http://127.0.0.1:50792/orders/42
{"id":42}
$ sleep 1; grep -E "Activity\.(TraceId|ParentSpanId|DisplayName|Kind)|    (http\.request\.method|http\.route|http\.response\.status_code|url\.path):" otel.log
Activity.TraceId:            4bf92f3577b34da6a3ce929d0e0e4736
Activity.ParentSpanId:       00f067aa0ba902b7
Activity.DisplayName:        GET /orders/{id:int}
Activity.Kind:               Server
    http.request.method: GET
    url.path: /orders/42
    http.response.status_code: 200
    http.route: /orders/{id:int}
```

The request carried a W3C `traceparent` header, as an upstream service or browser instrumentation would send; ASP.NET Core continued that trace (same `TraceId`, the caller's span as `ParentSpanId`). The span name is the **route template** (`GET /orders/{id:int}`), not the concrete URL, which keeps the number of distinct span names small. In production, export with OTLP (`.UseOtlpExporter()`); [guide 06](06-hosting-di-config-logging.md) shows the setup for all three signals and [guide 09](09-distributed-systems-and-aspire.md) the backends.

### Health endpoints

Health checks are defined with `AddHealthChecks()` and mapped with `MapHealthChecks("/health/ready", ...)`; [guide 06](06-hosting-di-config-logging.md) covers liveness versus readiness, custom checks, response writers and Kubernetes probes. Two web-specific tips: put health endpoints on a separate management port with `.RequireHost("*:8081")` so they are not exposed publicly, and exclude them from authentication, rate limiting and HTTP logging (`.AllowAnonymous()`, `.DisableRateLimiting()`, `.DisableHttpLogging()` or `[ShortCircuit]`).

## 25. Request timeouts, the request context and background work

### Request timeouts

The **request timeouts middleware** (.NET 8+) cancels `HttpContext.RequestAborted` when a request takes too long, and answers 504 if nothing was written yet. Handlers must pass the token along for it to have an effect.

```csharp
// file: timeouts/app.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using Microsoft.AspNetCore.Http.Timeouts;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddRequestTimeouts(o =>
{
    o.DefaultPolicy = new RequestTimeoutPolicy { Timeout = TimeSpan.FromSeconds(5) };
    o.AddPolicy("fast", TimeSpan.FromMilliseconds(200));
});
var app = builder.Build();
app.UseRequestTimeouts();

app.MapGet("/report", async (CancellationToken ct) =>        // ct = HttpContext.RequestAborted
{
    await Task.Delay(1000, ct);                               // a slow query
    return "report";
}).WithRequestTimeout("fast");

app.MapGet("/quick", () => "quick");
app.Run("http://127.0.0.1:50793");
```

```console
$ cd timeouts
$ dotnet run app.cs &
$ curl -s -w "\n" http://127.0.0.1:50793/quick
quick
$ curl -s -o /dev/null -w "%{http_code} after %{time_total}s\n" http://127.0.0.1:50793/report | sed -E 's/after 0\.[2-4][0-9]*s/after ~0.2s/'
504 after ~0.2s
```

The slow endpoint was cut off after about 200 ms with **504 Gateway Timeout**. Request timeouts are **not applied when a debugger is attached**, so they do not fire while you step through code.

### `HttpContext` and `IHttpContextAccessor`

`HttpContext` is valid **only during the request** and is not thread-safe. Rules:

- Inject what you need into the handler (`HttpRequest`, `ClaimsPrincipal`, `CancellationToken`) or pass values to services as parameters.
- `IHttpContextAccessor` (`builder.Services.AddHttpContextAccessor()`) gives services access to the current context through an `AsyncLocal`. It is convenient for cross-cutting concerns (the current tenant or user id) but hides a dependency on the web layer; prefer a small scoped `RequestContext` service filled by middleware, as in [section 2](#2-the-request-pipeline-and-middleware).
- Never store an `HttpContext` in a field or use it after the response has completed (for example in a fire-and-forget task): it is recycled and you would read another request's data.

### Background work from a request

A handler that starts work with `_ = Task.Run(...)` and returns immediately loses that work on shutdown, cannot use scoped services safely (the scope is disposed when the request ends), and hides exceptions. Instead, write the work item to a queue (`Channel<T>`) and process it in a `BackgroundService` with its own scope per item, exactly like the payment worker in [guide 06](06-hosting-di-config-logging.md); for durable work use a message broker or a job scheduler ([guide 09](09-distributed-systems-and-aspire.md)). Return `202 Accepted` with a URL where the client can check the status.

## 26. Kestrel, HTTPS and HTTP/2 and HTTP/3

**Kestrel** is the web server inside every ASP.NET Core app. It handles connections, TLS, HTTP/1.1, HTTP/2 and HTTP/3, and passes requests to the pipeline. It is fast and hardened enough to face the internet directly, but most deployments still put a reverse proxy or load balancer in front ([section 27](#27-deployment-reverse-proxies-and-forwarded-headers)).

### Endpoints and HTTPS

Endpoints can be configured in code (`ConfigureKestrel`) or in configuration (`Kestrel:Endpoints`). For HTTPS, Kestrel needs a certificate: in development the **ASP.NET Core development certificate** (`dotnet dev-certs https --trust`), in production a real certificate from a file, a store, or terminated at the proxy. This example creates a self-signed certificate in memory so that it runs anywhere without touching the machine's certificate stores:

```csharp
// file: kestrel/app.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using System.Net.Quic;
using System.Security.Cryptography;
using System.Security.Cryptography.X509Certificates;
using Microsoft.AspNetCore.Server.Kestrel.Core;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();

using var cert = CreateSelfSignedCertificate("localhost");
builder.WebHost.ConfigureKestrel(k =>
{
    k.AddServerHeader = false;                                   // do not advertise "Server: Kestrel"
    k.Limits.MaxRequestBodySize = 10 * 1024 * 1024;              // 10 MB (default 30 MB)
    k.Limits.MaxConcurrentConnections = 1000;
    k.Limits.KeepAliveTimeout = TimeSpan.FromMinutes(2);
    k.Limits.RequestHeadersTimeout = TimeSpan.FromSeconds(30);   // slowloris protection

    k.ListenLocalhost(50794);                                    // HTTP/1.1 (and h2c is not offered)
    k.ListenLocalhost(50795, listen =>
    {
        listen.Protocols = HttpProtocols.Http1AndHttp2AndHttp3;  // HTTP/2 via ALPN; HTTP/3 if QUIC is available
        listen.UseHttps(cert);
    });
});
var app = builder.Build();

app.MapGet("/", (HttpContext http) => $"{http.Request.Protocol} over {(http.Request.IsHttps ? "TLS" : "plain TCP")}");
app.MapGet("/quic", () => $"QUIC (HTTP/3) supported on this machine: {QuicListener.IsSupported}");
app.Run();

static X509Certificate2 CreateSelfSignedCertificate(string host)
{
    using var key = ECDsa.Create(ECCurve.NamedCurves.nistP256);
    var request = new CertificateRequest($"CN={host}", key, HashAlgorithmName.SHA256);
    var san = new SubjectAlternativeNameBuilder();
    san.AddDnsName(host);
    request.CertificateExtensions.Add(san.Build());
    using var cert = request.CreateSelfSigned(DateTimeOffset.UtcNow.AddMinutes(-5), DateTimeOffset.UtcNow.AddDays(1));
    // Round-trip through PKCS#12 so the private key is usable by the TLS stack on every platform.
    return X509CertificateLoader.LoadPkcs12(cert.Export(X509ContentType.Pfx), null);
}
```

```console
$ cd kestrel
$ dotnet run app.cs &
$ curl -s -w "\n" http://localhost:50794/
HTTP/1.1 over plain TCP
$ curl -s -k -w "\n" https://localhost:50795/
HTTP/2 over TLS
$ curl -s -k --http1.1 -w "\n" https://localhost:50795/
HTTP/1.1 over TLS
$ curl -s -k -D - -o /dev/null https://localhost:50795/ | grep -i -E "^(HTTP|server|alt-svc)"
HTTP/2 200
$ curl -s -k -w "\n" https://localhost:50795/quic
QUIC (HTTP/3) supported on this machine: False
```

What the requests show:

- On the HTTPS endpoint, curl and Kestrel agreed on **HTTP/2** through ALPN (the TLS extension that negotiates the protocol); `--http1.1` forced HTTP/1.1 on the same port. On the plain-text endpoint only HTTP/1.1 is offered: browsers never use HTTP/2 without TLS.
- `AddServerHeader = false` removed the `Server: Kestrel` header.
- **HTTP/3** runs over QUIC (UDP) and needs the native **libmsquic** library (included in Windows 11/Server 2022 and later; on Linux, install the `libmsquic` package). It is not installed on the test machine, so `QuicListener.IsSupported` is `False`; Kestrel then silently serves HTTP/1.1 and HTTP/2 only, and sends no `Alt-Svc` header. Where QUIC is available, Kestrel advertises HTTP/3 with `Alt-Svc: h3=":50795"`, and clients switch on the next request. .NET 11 made HTTP/3 request processing start without waiting for the control stream.
- `curl -k` skips certificate validation because the certificate is self-signed. Never disable validation in application code (`HttpClientHandler.ServerCertificateCustomValidationCallback = ... => true`) outside tests.

### Configuration instead of code

The same endpoints from `appsettings.json` (a certificate from a PFX file whose password comes from a secret):

```json
{
  "Kestrel": {
    "Endpoints": {
      "Http":  { "Url": "http://0.0.0.0:8080" },
      "Https": {
        "Url": "https://0.0.0.0:8443",
        "Protocols": "Http1AndHttp2AndHttp3",
        "Certificate": { "Path": "/certs/orders.pfx", "Password": "<from a secret store>" }
      }
    },
    "Limits": { "MaxRequestBodySize": 10485760 }
  }
}
```

Other settings worth knowing: `UseHsts()` (sends `Strict-Transport-Security` in production), `UseHttpsRedirection()` (redirects http to https; pointless behind a proxy that terminates TLS unless forwarded headers are configured), `ServerCertificateSelector` for SNI with several certificates, client certificates (`ClientCertificateMode`), and listening on Unix sockets (`ListenUnixSocket`) for a local proxy.

## 27. Deployment: reverse proxies and forwarded headers

Common deployment shapes:

- **Container** behind a load balancer or ingress (Kubernetes, Azure Container Apps, AWS ECS). The official images listen on port **8080** (`ASPNETCORE_HTTP_PORTS=8080`) and run as a non-root user; build the image with `dotnet publish /t:PublishContainer` ([guide 04](04-tooling-build-and-deploy.md)).
- **Linux VM** with nginx or Apache in front, the app as a systemd service ([guide 06](06-hosting-di-config-logging.md)).
- **Windows** with IIS (the ASP.NET Core Module hosts the app in-process) or as a Windows service.
- **YARP** (Yet Another Reverse Proxy, a .NET library) as your own gateway ([guide 09](09-distributed-systems-and-aspire.md)).

Behind a proxy, the TCP connection comes from the proxy, so `HttpContext.Connection.RemoteIpAddress` is the proxy's address and `Request.Scheme` is `http` even if the client used HTTPS. The proxy reports the original values in **forwarded headers** (`X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host`), and the **forwarded headers middleware** applies them, but only for proxies you trust: otherwise any client could fake its IP address.

```csharp
// file: proxy/app.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using System.Net;
using Microsoft.AspNetCore.HttpOverrides;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.Configure<ForwardedHeadersOptions>(o =>
{
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto | ForwardedHeaders.XForwardedHost;
    o.KnownProxies.Clear();
    o.KnownIPNetworks.Clear();
    o.KnownProxies.Add(IPAddress.Parse("127.0.0.1"));     // trust only our proxy (here: the loopback address)
    o.AllowedHosts = ["shop.example.com"];
});
var app = builder.Build();
app.UseForwardedHeaders();                                 // first, before anything that reads scheme/IP/host

app.MapGet("/whoami", (HttpContext http) =>
    $"client={http.Connection.RemoteIpAddress} scheme={http.Request.Scheme} host={http.Request.Host} " +
    $"url={http.Request.Scheme}://{http.Request.Host}{http.Request.Path}");
app.Run("http://127.0.0.1:50796");
```

```console
$ cd proxy
$ dotnet run app.cs &
$ curl -s -w "\n" http://127.0.0.1:50796/whoami
client=127.0.0.1 scheme=http host=127.0.0.1:50796 url=http://127.0.0.1:50796/whoami
$ curl -s -w "\n" -H "X-Forwarded-For: 203.0.113.7" -H "X-Forwarded-Proto: https" -H "X-Forwarded-Host: shop.example.com" http://127.0.0.1:50796/whoami
client=203.0.113.7 scheme=https host=shop.example.com url=https://shop.example.com/whoami
$ curl -s -w "\n" -H "X-Forwarded-For: 203.0.113.7" -H "X-Forwarded-Proto: https" -H "X-Forwarded-Host: evil.example.net" http://127.0.0.1:50796/whoami
client=203.0.113.7 scheme=https host=127.0.0.1:50796 url=https://127.0.0.1:50796/whoami
```

With the headers from a trusted proxy, the app sees the real client address, `https`, and the public host, so generated links (`Location` headers, OAuth redirect URIs) are correct. In the last request the forwarded host was not in `AllowedHosts`, so it was **not applied** (the app kept `127.0.0.1:50796`), while the client address and scheme from the same trusted proxy still were. This protects generated links against host header injection.

Checklist for production behind a proxy:

- Configure `KnownProxies`/`KnownIPNetworks` (the older `KnownNetworks` property is now obsolete, warning ASPDEPR005) with your proxy or ingress addresses. In containers the proxy address is often unknown; then restrict the network instead of clearing the lists blindly.
- Set the `ASPNETCORE_FORWARDEDHEADERS_ENABLED=true` environment variable as a shortcut when the proxy is the only way in (it trusts any proxy).
- Let the proxy terminate TLS, or forward HTTPS end to end; decide where HSTS is sent.
- Raise the proxy's body size and timeout limits to match Kestrel's, and disable buffering for SSE and streaming endpoints.
- Use `PathBase` (`app.UsePathBase("/orders")`) when the proxy maps the app under a sub-path.

## 28. Complete example: the orders service API

This project exposes the orders service of the series over HTTP. It combines the pieces of this guide: a route group in its own file, `TypedResults` with `Results<...>`, built-in validation, Problem Details for every error, JWT authentication with policies, rate limiting, OpenAPI, and health checks. Persistence is in memory; [guide 08](08-data-access-and-ef-core.md) replaces it with EF Core, and [guide 05](05-testing.md) tests this API with `WebApplicationFactory`.

```xml
<!-- file: OrdersApi/OrdersApi.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <RootNamespace>Orders</RootNamespace>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.OpenApi" Version="11.0.0" />
    <PackageReference Include="Microsoft.AspNetCore.Authentication.JwtBearer" Version="11.0.0" />
  </ItemGroup>

</Project>
```

```json
// file: OrdersApi/appsettings.json
{
  "Logging": { "LogLevel": { "Default": "Information", "Microsoft.AspNetCore": "Warning" } },
  "Auth": {
    "Issuer": "https://auth.orders.local",
    "Audience": "orders-api",
    "SigningKey": "demo-signing-key-at-least-32-bytes-long!!",
    "EnableDevTokens": false
  },
  "Orders": { "MaxItemsPerOrder": 10 }
}
```

The domain and the contracts (request and response records):

```csharp
// file: OrdersApi/Domain.cs
using System.ComponentModel.DataAnnotations;

namespace Orders;

public enum OrderStatus { New, Paid, Shipped, Cancelled }

public record OrderItemRequest(
    [Required, RegularExpression("^[A-Z]+-[0-9]+$")] string Sku,
    [Range(1, 999)] int Quantity,
    [Range(typeof(decimal), "0.01", "100000")] decimal UnitPrice);

public record CreateOrderRequest([Required] Guid? CustomerId, [MinLength(1)] List<OrderItemRequest> Items);

public record OrderItemResponse(string Sku, int Quantity, decimal UnitPrice);
public record OrderResponse(Guid Id, Guid CustomerId, OrderStatus Status, decimal Total,
                            DateTimeOffset CreatedAt, IReadOnlyList<OrderItemResponse> Items);
public record PagedResponse<T>(IReadOnlyList<T> Items, int Page, int PageSize, int TotalCount);

public class Order
{
    public Guid Id { get; } = Guid.CreateVersion7();
    public required Guid CustomerId { get; init; }
    public required DateTimeOffset CreatedAt { get; init; }
    public OrderStatus Status { get; private set; } = OrderStatus.New;
    public List<OrderItemResponse> Items { get; } = [];
    public decimal Total => Items.Sum(i => i.Quantity * i.UnitPrice);

    // State transitions return an error message instead of throwing: expected outcomes are not exceptions.
    public string? Pay() => Transition(OrderStatus.New, OrderStatus.Paid);
    public string? Ship() => Transition(OrderStatus.Paid, OrderStatus.Shipped);

    string? Transition(OrderStatus from, OrderStatus to)
    {
        if (Status != from) return $"Order is {Status}; only {from} orders can become {to}.";
        Status = to;
        return null;
    }

    public OrderResponse ToResponse() => new(Id, CustomerId, Status, Total, CreatedAt, Items);
}
```

The application service with its repository and options:

```csharp
// file: OrdersApi/OrderService.cs
using System.Collections.Concurrent;
using Microsoft.Extensions.Options;

namespace Orders;

public class OrdersOptions
{
    public int MaxItemsPerOrder { get; set; } = 10;
}

public interface IOrderRepository
{
    void Add(Order order);
    Order? Find(Guid id);
    IReadOnlyList<Order> List(Guid? customerId);
}

public sealed class InMemoryOrderRepository : IOrderRepository
{
    readonly ConcurrentDictionary<Guid, Order> orders = new();
    public void Add(Order order) => orders[order.Id] = order;
    public Order? Find(Guid id) => orders.GetValueOrDefault(id);
    public IReadOnlyList<Order> List(Guid? customerId) =>
        orders.Values.Where(o => customerId is null || o.CustomerId == customerId).OrderBy(o => o.CreatedAt).ToList();
}

public sealed class OrderService(IOrderRepository repository, TimeProvider clock,
                                 IOptions<OrdersOptions> options, ILogger<OrderService> log)
{
    public OrderResponse? Place(CreateOrderRequest request, out string? error)
    {
        error = request.Items.Count > options.Value.MaxItemsPerOrder
            ? $"At most {options.Value.MaxItemsPerOrder} items per order."
            : null;
        if (error is not null) return null;

        var order = new Order { CustomerId = request.CustomerId!.Value, CreatedAt = clock.GetUtcNow() };
        order.Items.AddRange(request.Items.Select(i => new OrderItemResponse(i.Sku, i.Quantity, i.UnitPrice)));
        repository.Add(order);
        log.LogInformation("Order {OrderId} placed, total {Total}", order.Id, order.Total);
        return order.ToResponse();
    }

    public OrderResponse? Get(Guid id) => repository.Find(id)?.ToResponse();

    public PagedResponse<OrderResponse> List(Guid? customerId, int page, int pageSize)
    {
        var all = repository.List(customerId);
        var items = all.Skip((page - 1) * pageSize).Take(pageSize).Select(o => o.ToResponse()).ToList();
        return new PagedResponse<OrderResponse>(items, page, pageSize, all.Count);
    }

    // null order = not found; non-null error = state conflict
    public (OrderResponse? Order, string? Error) Apply(Guid id, Func<Order, string?> transition)
    {
        var order = repository.Find(id);
        if (order is null) return (null, null);
        var error = transition(order);
        return (order.ToResponse(), error);
    }
}
```

The endpoints, grouped in one static class:

```csharp
// file: OrdersApi/OrdersEndpoints.cs
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Http.HttpResults;

namespace Orders;

public static class OrdersEndpoints
{
    public static RouteGroupBuilder MapOrders(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/orders")
            .WithTags("Orders")
            .RequireAuthorization()                      // every endpoint: authenticated user
            .RequireRateLimiting("api");

        group.MapGet("/", List).WithName("ListOrders").WithSummary("List orders, newest last");
        group.MapGet("/{id:guid}", Get).WithName("GetOrder").WithSummary("Get one order");
        group.MapPost("/", Create).WithSummary("Place an order").RequireAuthorization("orders.write");
        group.MapPost("/{id:guid}/pay", (Guid id, OrderService s) => Transition(s, id, o => o.Pay()))
             .WithSummary("Mark an order as paid").RequireAuthorization("orders.write");
        group.MapPost("/{id:guid}/ship", (Guid id, OrderService s) => Transition(s, id, o => o.Ship()))
             .WithSummary("Ship a paid order").RequireAuthorization("orders.write");
        return group;
    }

    static Ok<PagedResponse<OrderResponse>> List(OrderService service, Guid? customerId,
                                                 [Range(1, 1000)] int page = 1, [Range(1, 100)] int pageSize = 20) =>
        TypedResults.Ok(service.List(customerId, page, pageSize));

    static Results<Ok<OrderResponse>, NotFound> Get(Guid id, OrderService service) =>
        service.Get(id) is { } order ? TypedResults.Ok(order) : TypedResults.NotFound();

    static Results<CreatedAtRoute<OrderResponse>, ProblemHttpResult> Create(CreateOrderRequest request, OrderService service)
    {
        var order = service.Place(request, out var error);
        return order is null
            ? TypedResults.Problem(statusCode: 422, title: "Order rejected", detail: error)
            : TypedResults.CreatedAtRoute(order, "GetOrder", new { id = order.Id });
    }

    static Results<Ok<OrderResponse>, NotFound, ProblemHttpResult> Transition(
        OrderService service, Guid id, Func<Order, string?> transition)
    {
        var (order, error) = service.Apply(id, transition);
        if (order is null) return TypedResults.NotFound();
        if (error is not null) return TypedResults.Problem(statusCode: 409, title: "Invalid order state", detail: error);
        return TypedResults.Ok(order);
    }
}
```

Authentication setup, kept apart from `Program.cs`:

```csharp
// file: OrdersApi/AuthSetup.cs
using System.Security.Claims;
using System.Text;
using Microsoft.IdentityModel.JsonWebTokens;
using Microsoft.IdentityModel.Tokens;

namespace Orders;

public static class AuthSetup
{
    public static void AddOrdersAuth(this WebApplicationBuilder builder)
    {
        var auth = builder.Configuration.GetSection("Auth");
        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(auth["SigningKey"]!));
        builder.Services.AddSingleton(key);
        builder.Services.AddAuthentication().AddJwtBearer(o =>
        {
            o.MapInboundClaims = false;
            o.TokenValidationParameters = new TokenValidationParameters
            {
                ValidIssuer = auth["Issuer"], ValidAudience = auth["Audience"], IssuerSigningKey = key,
                NameClaimType = "sub", RoleClaimType = "role",
            };
        });
        builder.Services.AddAuthorizationBuilder()
            .AddPolicy("orders.write", p => p.RequireClaim("scope", "orders.write"));
    }

    // Development helper: issues tokens locally. Never enable it in production.
    public static void MapDevTokens(this WebApplication app)
    {
        if (!app.Configuration.GetValue<bool>("Auth:EnableDevTokens")) return;
        app.MapPost("/dev/token", (string user, string? scope, SymmetricSecurityKey key, IConfiguration config) =>
            new JsonWebTokenHandler().CreateToken(new SecurityTokenDescriptor
            {
                Issuer = config["Auth:Issuer"], Audience = config["Auth:Audience"],
                Claims = new Dictionary<string, object> { ["sub"] = user, ["scope"] = scope ?? "orders.read" },
                Expires = DateTime.UtcNow.AddHours(1),
                SigningCredentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256),
            })).AllowAnonymous().ExcludeFromDescription();
    }
}
```

And `Program.cs`, which now reads like a table of contents:

```csharp
// file: OrdersApi/Program.cs
using System.Text.Json.Serialization;
using System.Threading.RateLimiting;
using Orders;

var builder = WebApplication.CreateBuilder(args);

// Services
builder.Services.AddProblemDetails();
builder.Services.AddValidation();
builder.Services.AddOpenApi();
builder.Services.AddHealthChecks();
builder.Services.ConfigureHttpJsonOptions(o => o.SerializerOptions.Converters.Add(new JsonStringEnumConverter()));
builder.Services.AddRateLimiter(o =>
{
    o.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    o.AddPolicy("api", http => RateLimitPartition.GetFixedWindowLimiter(
        http.User.Identity?.Name ?? "anonymous",
        _ => new FixedWindowRateLimiterOptions { PermitLimit = 100, Window = TimeSpan.FromMinutes(1) }));
});
builder.AddOrdersAuth();
builder.Services.Configure<OrdersOptions>(builder.Configuration.GetSection("Orders"));
builder.Services.AddSingleton(TimeProvider.System);
builder.Services.AddSingleton<IOrderRepository, InMemoryOrderRepository>();
builder.Services.AddScoped<OrderService>();

var app = builder.Build();

// Pipeline
app.UseExceptionHandler();
app.UseStatusCodePages();
app.UseAuthentication();
app.UseAuthorization();
app.UseRateLimiter();

// Endpoints
app.MapOpenApi();
app.MapHealthChecks("/health/ready").AllowAnonymous();
app.MapDevTokens();
app.MapOrders();

app.Run();

public partial class Program;   // lets WebApplicationFactory<Program> find the entry point in tests (guide 05)
```

```console
$ cd OrdersApi
$ dotnet build 2>&1 | grep -E "Warn|Error" | head -2
    0 Warning(s)
    0 Error(s)
$ dotnet run --no-build -- --urls http://127.0.0.1:50797 --Auth:EnableDevTokens=true > api.log &
$ curl -s -w "\n" http://127.0.0.1:50797/health/ready
Healthy
$ curl -s -w " %{http_code}\n" http://127.0.0.1:50797/api/orders
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.2","title":"Unauthorized","status":401,"traceId":"<any>"} 401
$ curl -s -X POST "http://127.0.0.1:50797/dev/token?user=ada&scope=orders.write" > write.jwt; curl -s -X POST "http://127.0.0.1:50797/dev/token?user=bob" > read.jwt; wc -c < write.jwt | sed 's/[0-9]\+/token received/'
token received
$ curl -s -o created.json -D - -X POST http://127.0.0.1:50797/api/orders -H "Authorization: Bearer $(cat write.jwt)" -H "Content-Type: application/json" -d '{"customerId":"7d3f1c2e-0000-0000-0000-000000000001","items":[{"sku":"BOOK-1","quantity":2,"unitPrice":15.00},{"sku":"PEN-3","quantity":5,"unitPrice":1.20}]}' | grep -E "^(HTTP|Location)" | sed -E 's#/api/orders/[0-9a-f-]+#/api/orders/<id>#'
HTTP/1.1 201 Created
Location: http://127.0.0.1:50797/api/orders/<id>
$ python3 -c "import json; d=json.load(open('created.json')); print(d['status'], d['total'], len(d['items']))"
New 36.0 2
$ ID=$(python3 -c "import json; print(json.load(open('created.json'))['id'])"); curl -s -w " %{http_code}\n" -X POST http://127.0.0.1:50797/api/orders/$ID/pay -H "Authorization: Bearer $(cat read.jwt)"
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.4","title":"Forbidden","status":403,"traceId":"<any>"} 403
$ ID=$(python3 -c "import json; print(json.load(open('created.json'))['id'])"); curl -s -X POST http://127.0.0.1:50797/api/orders/$ID/ship -H "Authorization: Bearer $(cat write.jwt)" | python3 -c "import json,sys; d=json.load(sys.stdin); print(d['status'], d['title'], '-', d['detail'])"
409 Invalid order state - Order is New; only Paid orders can become Shipped.
$ ID=$(python3 -c "import json; print(json.load(open('created.json'))['id'])"); for step in pay ship; do curl -s -X POST http://127.0.0.1:50797/api/orders/$ID/$step -H "Authorization: Bearer $(cat write.jwt)" | python3 -c "import json,sys; print(json.load(sys.stdin)['status'])"; done
Paid
Shipped
$ curl -s -X POST http://127.0.0.1:50797/api/orders -H "Authorization: Bearer $(cat write.jwt)" -H "Content-Type: application/json" -d '{"items":[{"sku":"pen","quantity":0,"unitPrice":1}]}' | python3 -c "import json,sys; d=json.load(sys.stdin); print(d['status'], sorted(d['errors']))"
400 ['CustomerId', 'Items[0].Quantity', 'Items[0].Sku']
$ curl -s "http://127.0.0.1:50797/api/orders?pageSize=10" -H "Authorization: Bearer $(cat read.jwt)" | python3 -c "import json,sys; d=json.load(sys.stdin); print(d['totalCount'], d['page'], [o['status'] for o in d['items']])"
1 1 ['Shipped']
$ curl -s -w " %{http_code}\n" "http://127.0.0.1:50797/api/orders/00000000-0000-0000-0000-000000000000" -H "Authorization: Bearer $(cat read.jwt)" | sed -E 's/"traceId":"[^"]*"/"traceId":"..."/'
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.5","title":"Not Found","status":404,"traceId":"..."} 404
$ curl -s http://127.0.0.1:50797/openapi/v1.json | python3 -c "import json,sys; d=json.load(sys.stdin); print(d['openapi'], sorted(d['paths']))"
3.2.0 ['/api/orders', '/api/orders/{id}', '/api/orders/{id}/pay', '/api/orders/{id}/ship']
```

The session walks through the whole contract:

- Health is anonymous; the orders API answers **401** with a Problem Details body without a token (`UseStatusCodePages` gives the empty 401 a body).
- A token with the `orders.write` scope created an order: **201** with a `Location` header pointing at `GetOrder`.
- Bob's read-only token was **authenticated but not authorized** to pay: 403.
- Shipping an unpaid order is a business rule violation, returned as **409** with a clear `detail`, without throwing an exception; after paying, shipping worked.
- Invalid input never reached the service: **400** with field paths, from `AddValidation()`.
- Unknown ids give **404**, and `/openapi/v1.json` documents the four paths (the development token endpoint is excluded).

The `traceId` in this app's error bodies is a W3C trace id (`00-<trace>-<span>-<flags>`) rather than the connection id seen in [section 7](#7-errors-problemdetails-exception-handlers-and-status-code-pages): when logging is enabled, ASP.NET Core creates an `Activity` per request for log correlation, and Problem Details uses its id.

Next steps for this service: persistence with EF Core and migrations ([guide 08](08-data-access-and-ef-core.md)), integration tests with `WebApplicationFactory<Program>` and Testcontainers ([guide 05](05-testing.md)), publishing `OrderPlaced` events through an outbox and running everything with Aspire ([guide 09](09-distributed-systems-and-aspire.md)), and a refactoring into a cleaner architecture ([guide 12](12-architecture-and-design.md)).

## 29. Java comparison: Spring MVC ↔ ASP.NET Core

For readers of the [Spring web and security guide](../java/06-spring-web-and-security.md):

| Spring (Boot) | ASP.NET Core | Notes |
|---|---|---|
| embedded Tomcat/Jetty/Undertow | Kestrel | in-process server |
| servlet `Filter`, `OncePerRequestFilter` | middleware (`app.Use`, `IMiddleware`) | ordered pipeline |
| `HandlerInterceptor` | endpoint filters, MVC action filters | |
| `@RestController` + `@RequestMapping` | `[ApiController]` + `[Route]`, or minimal APIs `MapGet/MapPost` | |
| `@GetMapping("/{id}")`, `@PathVariable` | `[HttpGet("{id}")]` / `MapGet("/{id}", (int id) => ...)` | |
| `@RequestParam`, `@RequestHeader`, `@RequestBody` | `[FromQuery]`, `[FromHeader]`, `[FromBody]` (usually inferred) | |
| `ResponseEntity<T>` | `ActionResult<T>`, `Results<Ok<T>, NotFound>` | |
| `@Valid` + Bean Validation | `AddValidation()` (minimal APIs), `[ApiController]` (controllers) | DataAnnotations |
| `@ControllerAdvice` / `@ExceptionHandler` | `IExceptionHandler`, `UseExceptionHandler` | |
| `ProblemDetail` (Spring 6) | `ProblemDetails`, `AddProblemDetails()` | both RFC 9457 |
| HttpMessageConverters, content negotiation | System.Text.Json; controllers have output formatters | minimal APIs are JSON only |
| springdoc-openapi | `Microsoft.AspNetCore.OpenApi` + Scalar/Swagger UI | |
| Spring Security filter chain | authentication + authorization middleware | |
| `SecurityFilterChain`, `authorizeHttpRequests` | policies, `RequireAuthorization`, fallback policy | |
| `@PreAuthorize` | `[Authorize(Policy = ...)]`, `IAuthorizationService` for resources | |
| `oauth2ResourceServer().jwt()` | `AddJwtBearer` | |
| `oauth2Login()` | `AddOpenIdConnect` + `AddCookie` | |
| `CorsConfigurationSource` | `AddCors` + `UseCors` | |
| Bucket4j / Resilience4j RateLimiter | `AddRateLimiter` (built in) | |
| `@Cacheable`, Spring Cache | HybridCache (data), output caching (responses) | |
| `RestClient` / `WebClient` / `@HttpExchange` | `HttpClient` via `IHttpClientFactory`, typed clients | |
| Resilience4j | `Microsoft.Extensions.Http.Resilience` (Polly) | |
| Spring WebSocket / STOMP | SignalR, raw WebSockets | |
| `SseEmitter` / `Flux<ServerSentEvent>` | `TypedResults.ServerSentEvents` | |
| grpc-spring-boot-starter | `Grpc.AspNetCore` (first-party) | |
| `server.forward-headers-strategy` | `UseForwardedHeaders` | |
| Actuator health | health checks + `MapHealthChecks` | [guide 06](06-hosting-di-config-logging.md) |
| Spring WebFlux (reactive) | not needed: ASP.NET Core is asynchronous end to end with `async`/`await` | |

Two differences shape everyday work. First, ASP.NET Core has **one** programming model for synchronous-looking asynchronous code (`async`/`await`), so there is no MVC-versus-WebFlux split. Second, configuration is in code (`Program.cs`) rather than auto-configuration and annotations, so the request pipeline is visible and ordered explicitly.

## 30. Legacy you will still see

- **`Startup.cs` with `ConfigureServices` and `Configure`** (ASP.NET Core 2.x-5). `ConfigureServices` became `builder.Services...`; `Configure(IApplicationBuilder app, IWebHostEnvironment env)` became the code after `builder.Build()`. `Host.CreateDefaultBuilder(args).ConfigureWebHostDefaults(web => web.UseStartup<Startup>())` still works.
- **`app.UseRouting()` + `app.UseEndpoints(e => e.MapControllers())`** (3.x-5). `WebApplication` adds routing and endpoints implicitly; `app.MapControllers()` is enough.
- **`IWebHostBuilder`, `WebHost.CreateDefaultBuilder`** (1.x-2.x). Replaced by the Generic Host and `WebApplication`.
- **Swashbuckle `AddSwaggerGen()` / `UseSwagger()`** as the document generator. Still maintained, but new projects use `Microsoft.AspNetCore.OpenApi`; the `webapi` template no longer includes Swagger UI since .NET 9.
- **`Microsoft.AspNetCore.Mvc.Versioning`**: the old name of Asp.Versioning.
- **Newtonsoft.Json** (`AddNewtonsoftJson()`). The default since ASP.NET Core 3.0 is System.Text.Json; Newtonsoft remains for compatibility (custom converters, `JObject` in contracts).
- **Response caching middleware** (`UseResponseCaching`) for server-side caching: replaced by output caching.
- **Custom exception middleware with try/catch** returning anonymous error objects: replaced by `IExceptionHandler` + Problem Details.
- **FluentValidation auto-validation, `MiniValidation`, manual `Validator.TryValidateObject` in filters** for minimal APIs: replaced by `AddValidation()` since .NET 10 (FluentValidation is still a good choice for complex rule sets, called explicitly).
- **`HttpClient` created with `new` in `using` blocks, or `WebClient`/`HttpWebRequest`**: replaced by `IHttpClientFactory`.
- **Polly v7 policies with `AddPolicyHandler`** (`Microsoft.Extensions.Http.Polly`): replaced by `Microsoft.Extensions.Http.Resilience` (Polly v8 strategies).
- **`System.IdentityModel.Tokens.Jwt` / `JwtSecurityTokenHandler`**: the older JWT library; `Microsoft.IdentityModel.JsonWebTokens` / `JsonWebTokenHandler` is faster and is what the JwtBearer handler uses today.
- **ASP.NET (System.Web) on .NET Framework**: `Global.asax`, `HttpModule`/`HttpHandler` (now middleware), Web API 2 `ApiController` (now `ControllerBase`), `web.config` settings (now `appsettings.json`). The `System.Web` adapters (`Microsoft.AspNetCore.SystemWebAdapters`) help incremental migrations.

## 31. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Minimal API returning anonymous types in a file-based app (or with `PublishAot=true`) | HTTP 500, *JsonTypeInfo metadata ... was not provided* | `#:property PublishAot=false`, or a `JsonSerializerContext` |
| Middleware in the wrong order | Everyone anonymous, CORS headers missing, exceptions not caught | Exception handler first; CORS → authentication → authorization → endpoints |
| Writing headers after `next()` | *Headers are read-only, response has already started* | `Response.OnStarting(...)` or set headers before calling `next` |
| Scoped service in a convention-based middleware constructor | Data from the first request reused forever | Take it as an `InvokeAsync` parameter or use `IMiddleware` |
| Route constraints used as validation | 404 instead of 400 for bad input | Validate in the handler or with `AddValidation()` |
| Non-nullable query parameter meant to be optional | 400 when the parameter is missing | `string?` or a default value |
| Two complex parameters in one handler | 500 on the first request: *Failure to infer one or more parameters* | One body type per handler; mark the others `[FromServices]`, `[AsParameters]` or `[FromQuery]` |
| Form/file endpoint called from an API client | 400 because of missing antiforgery token | `.DisableAntiforgery()` for token-authenticated APIs |
| Trusting `IFormFile.FileName` | Path traversal, overwritten files | Generate your own file names |
| `[Range]` on a positional record parameter | Validation works, OpenAPI shows no min/max | `[property: Range(...)]` |
| Expecting `Results.Ok(x)` to document the response | OpenAPI shows no schema | `TypedResults` and `Results<T1, T2>` |
| JWT claims renamed to long URIs | `FindFirst("role")` returns null, roles fail | `MapInboundClaims = false` and set `RoleClaimType`/`NameClaimType` |
| Expired token still accepted for minutes | Confusing tests | `ClockSkew` (default 5 minutes) |
| 401 vs 403 confused | Clients retry login when they lack permission | 401 = not authenticated, 403 = authenticated but forbidden |
| CORS seen as security | Data exposed to non-browser clients | CORS only instructs browsers; always authorize |
| Rate limiter default status | Clients see 503 and back off as for an outage | `RejectionStatusCode = 429` |
| In-memory rate limits with several instances | Effective limit multiplied by instance count | Limit at the gateway or use a shared store |
| `new HttpClient()` per request | Socket exhaustion under load | `IHttpClientFactory`, typed clients |
| Retrying non-idempotent requests | Duplicate payments/orders | Idempotency keys; `DisableForUnsafeHttpMethods()` |
| gRPC over plain HTTP with `Http1AndHttp2` | Client errors: HTTP/2 not negotiated | `HttpProtocols.Http2` for h2c, or use TLS |
| gRPC call without deadline | Calls hang forever when a server is stuck | Always pass a deadline |
| SignalR state in hub fields | State lost between calls | Hubs are transient; use groups or storage |
| SSE behind a buffering proxy | Events arrive late, in bursts | Disable proxy buffering for the path |
| Missing forwarded headers behind a proxy | Wrong client IPs, `http` links, broken OAuth redirects | `UseForwardedHeaders` with `KnownProxies`/`KnownIPNetworks` |
| `UseHttpsRedirection` behind a TLS-terminating proxy | Redirect loops | Forwarded headers first, or drop the redirection |
| Exposing the developer exception page or OpenAPI UIs in production | Secrets and internals leaked | Only in Development |
| Fire-and-forget work using `HttpContext` or scoped services | `ObjectDisposedException`, data from another request | Queue the work for a `BackgroundService` |

## 32. Cheat sheet

```csharp
// ---------- App ----------
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
app.Run();                                   // URLs: --urls, ASPNETCORE_URLS, ASPNETCORE_HTTP_PORTS, Kestrel:Endpoints

// ---------- Middleware order ----------
app.UseExceptionHandler(); app.UseStatusCodePages(); app.UseHsts(); app.UseHttpsRedirection();
app.UseStaticFiles(); app.UseRouting(); app.UseCors(); app.UseAuthentication(); app.UseAuthorization();
app.UseRateLimiter(); app.UseOutputCache(); /* endpoints */
app.Use(async (ctx, next) => { /* before */ await next(ctx); /* after */ });

// ---------- Endpoints ----------
var api = app.MapGroup("/api/orders").WithTags("Orders").RequireAuthorization();
api.MapGet("/{id:int}", Results<Ok<OrderResponse>, NotFound> (int id, OrderService s) => ...).WithName("GetOrder");
api.MapPost("/", (CreateOrderRequest r) => TypedResults.CreatedAtRoute(dto, "GetOrder", new { id = dto.Id }));
// binding: route, query (simple types/arrays), [FromHeader], body (one complex type), [FromForm], services,
//          [FromKeyedServices("k")], [AsParameters], HttpContext, CancellationToken, ClaimsPrincipal, Stream
.AddEndpointFilter<MyFilter>()  .DisableAntiforgery()  .ShortCircuit()  .CacheOutput()  .RequireRateLimiting("p")

// ---------- Validation and errors ----------
builder.Services.AddValidation();                           // DataAnnotations for minimal APIs (.NET 10+)
builder.Services.AddProblemDetails();  builder.Services.AddExceptionHandler<MyHandler>();
TypedResults.Problem(statusCode: 409, title: "...", detail: "...");  TypedResults.ValidationProblem(errors);

// ---------- JSON ----------
builder.Services.ConfigureHttpJsonOptions(o => o.SerializerOptions.Converters.Add(new JsonStringEnumConverter()));

// ---------- OpenAPI ----------
builder.Services.AddOpenApi(o => o.AddDocumentTransformer(...));  app.MapOpenApi();   // /openapi/v1.json
app.MapScalarApiReference();  /* or */  app.UseSwaggerUI(o => o.SwaggerEndpoint("/openapi/v1.json", "v1"));

// ---------- Security ----------
builder.Services.AddAuthentication().AddJwtBearer(o => { o.Authority = "..."; o.Audience = "orders-api"; o.MapInboundClaims = false; });
builder.Services.AddAuthorizationBuilder().AddPolicy("orders.write", p => p.RequireClaim("scope", "orders.write"))
    .SetFallbackPolicy(new AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build());
await authorizationService.AuthorizeAsync(user, resource, "OrderOwner");
builder.Services.AddCors(o => o.AddPolicy("web", p => p.WithOrigins("https://shop.example.com").AllowAnyHeader()));

// ---------- Throughput ----------
builder.Services.AddRateLimiter(o => { o.RejectionStatusCode = 429; o.AddFixedWindowLimiter("p", w => { ... }); });
builder.Services.AddOutputCache(o => o.AddPolicy("p", b => b.Expire(TimeSpan.FromMinutes(5)).Tag("t")));
builder.Services.AddHybridCache();  builder.Services.AddResponseCompression();  builder.Services.AddRequestTimeouts();

// ---------- HttpClient ----------
builder.Services.AddHttpClient<InventoryClient>(c => c.BaseAddress = new("https://inventory")).AddStandardResilienceHandler();

// ---------- Real time and RPC ----------
builder.Services.AddSignalR();  app.MapHub<OrdersHub>("/hubs/orders");
builder.Services.AddGrpc();     app.MapGrpcService<OrderGrpcService>();
app.UseWebSockets();            app.MapGet("/sse", ct => TypedResults.ServerSentEvents(Stream(ct), eventType: "status"));

// ---------- Hosting ----------
builder.WebHost.ConfigureKestrel(k => k.Limits.MaxRequestBodySize = 10_000_000);
builder.Services.Configure<ForwardedHeadersOptions>(...);  app.UseForwardedHeaders();
app.MapHealthChecks("/health/ready");
```

## 33. Official references

- ASP.NET Core fundamentals: https://learn.microsoft.com/aspnet/core/fundamentals/
- What's new in ASP.NET Core 11: https://learn.microsoft.com/aspnet/core/release-notes/aspnetcore-11 (and 10: https://learn.microsoft.com/aspnet/core/release-notes/aspnetcore-10.0)
- Middleware: https://learn.microsoft.com/aspnet/core/fundamentals/middleware/
- Minimal APIs: https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis ; parameter binding: https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis/parameter-binding ; responses: https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis/responses ; filters: https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis/min-api-filters
- Routing: https://learn.microsoft.com/aspnet/core/fundamentals/routing
- Validation in minimal APIs: https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis#validation
- Error handling and Problem Details: https://learn.microsoft.com/aspnet/core/fundamentals/error-handling-api
- Controllers (web API): https://learn.microsoft.com/aspnet/core/web-api/
- OpenAPI: https://learn.microsoft.com/aspnet/core/fundamentals/openapi/overview and https://learn.microsoft.com/aspnet/core/fundamentals/openapi/using-openapi-documents
- File uploads: https://learn.microsoft.com/aspnet/core/mvc/models/file-uploads
- Authentication: https://learn.microsoft.com/aspnet/core/security/authentication/ ; JWT bearer: https://learn.microsoft.com/aspnet/core/security/authentication/configure-jwt-bearer-authentication ; Identity API endpoints: https://learn.microsoft.com/aspnet/core/security/authentication/identity-api-authorization
- Authorization: https://learn.microsoft.com/aspnet/core/security/authorization/policies and resource-based: https://learn.microsoft.com/aspnet/core/security/authorization/resourcebased
- CORS: https://learn.microsoft.com/aspnet/core/security/cors
- Rate limiting: https://learn.microsoft.com/aspnet/core/performance/rate-limit
- Output caching: https://learn.microsoft.com/aspnet/core/performance/caching/output ; HybridCache: https://learn.microsoft.com/aspnet/core/performance/caching/hybrid
- Response compression: https://learn.microsoft.com/aspnet/core/performance/response-compression
- HttpClient factory: https://learn.microsoft.com/dotnet/core/extensions/httpclient-factory ; resilience: https://learn.microsoft.com/dotnet/core/resilience/http-resilience
- API versioning: https://github.com/dotnet/aspnet-api-versioning/wiki
- SignalR: https://learn.microsoft.com/aspnet/core/signalr/introduction
- gRPC: https://learn.microsoft.com/aspnet/core/grpc/ ; JSON transcoding: https://learn.microsoft.com/aspnet/core/grpc/json-transcoding
- WebSockets: https://learn.microsoft.com/aspnet/core/fundamentals/websockets
- Server-Sent Events: https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis/responses#server-sent-events-sse
- Static files: https://learn.microsoft.com/aspnet/core/fundamentals/static-files
- HTTP logging: https://learn.microsoft.com/aspnet/core/fundamentals/http-logging/
- Request timeouts: https://learn.microsoft.com/aspnet/core/performance/timeouts
- Kestrel: https://learn.microsoft.com/aspnet/core/fundamentals/servers/kestrel ; HTTP/3: https://learn.microsoft.com/aspnet/core/fundamentals/servers/kestrel/http3
- Proxies and load balancers: https://learn.microsoft.com/aspnet/core/host-and-deploy/proxy-load-balancer
- Problem Details RFC 9457: https://www.rfc-editor.org/rfc/rfc9457
