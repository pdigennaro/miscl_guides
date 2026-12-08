# .NET Reference

A reference series for modern .NET: the C# language and the base class library, async code, the build and deployment toolchain, testing, the hosting model, ASP.NET Core, data access with EF Core, distributed systems with Aspire, performance and low-level programming, UI frameworks, and architecture.
Every guide stands on its own, but they share a baseline, a format and a running example, and they link to each other instead of repeating topics.

## Reading order

| # | Guide | Read it when you… |
|---|---|---|
| 01 | [C# language](01-csharp-language.md) | need the language itself: types, classes, structs, records, interfaces, generics, pattern matching, nullable reference types, delegates and lambdas, exceptions, extension members, and what changed from C# 7 to C# 15 |
| 02 | [Base class library](02-base-class-library.md) | work with collections, LINQ, strings and text, dates and `TimeProvider`, numbers, JSON (`System.Text.Json`), files and streams, regular expressions, `Span<T>` basics, reflection and attributes |
| 03 | [Async and concurrency](03-async-and-concurrency.md) | write asynchronous or parallel code: `Task`, `async`/`await`, cancellation, `IAsyncEnumerable`, channels, `Parallel`, PLINQ, locks and `Interlocked`, concurrent collections, timers |
| 04 | [Tooling, build and deployment](04-tooling-build-and-deploy.md) | set up or fix a build: the `dotnet` CLI, file-based apps, SDK-style projects, MSBuild, NuGet and Central Package Management, analyzers, publishing (self-contained, single-file, trimming, Native AOT), container images, diagnostics tools |
| 05 | [Testing](05-testing.md) | write tests: xUnit v3, MSTest, NUnit, Microsoft.Testing.Platform, assertions, mocking, fakes for time and HTTP, Testcontainers, `WebApplicationFactory`, snapshot tests, coverage, BenchmarkDotNet |
| 06 | [Hosting, DI, configuration and logging](06-hosting-di-config-logging.md) | build any app on the Generic Host: dependency injection (lifetimes, keyed services), configuration and the options pattern, logging, `BackgroundService`, health checks, OpenTelemetry basics |
| 07 | [ASP.NET Core](07-aspnet-core.md) | build HTTP services: minimal APIs and controllers, routing and binding, validation, `ProblemDetails`, OpenAPI, middleware, authentication and authorization, CORS, rate limiting, caching, SignalR, gRPC, `HttpClient` |
| 08 | [Data access and EF Core](08-data-access-and-ef-core.md) | talk to a database: ADO.NET, Dapper, EF Core modeling, relationships, migrations, querying, change tracking, transactions, concurrency, bulk updates, performance |
| 09 | [Distributed systems and Aspire](09-distributed-systems-and-aspire.md) | split a system into services: Aspire (formerly .NET Aspire), messaging (RabbitMQ, the transactional outbox), Redis and `HybridCache`, resilience, observability, YARP, background jobs, containers and Kubernetes |
| 10 | [Performance and low-level .NET](10-performance-and-low-level.md) | make code fast or talk to native code: `Span<T>` and memory, pooling, the GC, SIMD, source generators, Native AOT and trimming, P/Invoke, `unsafe` code, expression trees, BenchmarkDotNet |
| 11 | [UI: Blazor, MAUI and desktop](11-ui-blazor-maui-desktop.md) | build a user interface: Blazor (render modes, components, forms, state, bUnit tests), .NET MAUI with MVVM, Blazor Hybrid, WPF and WinForms, Avalonia and Uno, and how to choose |
| 12 | [Architecture and design](12-architecture-and-design.md) | structure the code: design patterns in modern C#, clean and hexagonal architecture, DDD, CQRS, modular monoliths, result types, architecture tests; ends with a refactoring walkthrough of the orders service |

Suggested paths:

- **New to .NET**: 01 → 02 → 03 → 04, then 06 and 07.
- **Know C#, new to web back ends**: 04 → 06 → 07 → 08 → 05.
- **Building a distributed system**: 06 → 07 → 09 → 12.
- **Making something faster**: 03 → 10 (BenchmarkDotNet is covered in depth in 10).
- **Coming from Java**: 01 (each chapter notes the Java equivalent), then 06 and 07; the [Java series](../java/README.md) uses the same orders service, so the examples can be compared side by side.

## Conventions used in every guide

- **Baseline (snapshot, December 2026)**: .NET 11 (released November 2026, Standard Term Support) with C# 15, ASP.NET Core 11 and EF Core 11. Where it matters for production, the guides also say what applies to **.NET 10**, the current Long Term Support release. Version-specific claims were checked against the official documentation in December 2026.
- **Every example was run.** Unlike the Java series, every code sample that has a `// file:` header was built and run with the .NET 11.0.100 SDK on Linux, and the `console` blocks show the real output. Examples that need something not available on the test machine (Windows-only UI frameworks, cloud services, mobile devices) are labeled as not run.
- **File-based apps first**: small examples are single `.cs` files run with `dotnet run app.cs` (no project file needed, since .NET 10). Larger examples use normal projects, shown file by file.
- **Modern first**: older approaches (.NET Framework, `Startup.cs`, `WebHost`, Newtonsoft.Json defaults, `HttpWebRequest`, `BinaryFormatter`, `packages.config`) appear only in short *Legacy you will still see* sections, so you can recognize them in existing code.
- **Structure**: each guide has a table of contents, numbered sections, then *Common pitfalls* (pitfall / symptom / fix), a *Cheat sheet* and *Official references*.
- **Running example**: from 05 onwards, examples use a small **orders service** in the `Orders` namespace: `Order`, `OrderItem`, `OrderStatus` (`New`, `Paid`, `Shipped`, `Cancelled`), `OrderService`, `IOrderRepository`, request/response records (`CreateOrderRequest`, `OrderResponse`) and an `OrderPlaced` event that the messaging and Aspire guides route between services.

## Quick start: the shape of a .NET service

```csharp
// Domain and DTOs (01, 08)
public enum OrderStatus { New, Paid, Shipped, Cancelled }
public record CreateOrderRequest(Guid CustomerId, List<OrderItemRequest> Items);
public record OrderItemRequest(string Sku, int Quantity, decimal UnitPrice);
public record OrderResponse(Guid Id, Guid CustomerId, OrderStatus Status, decimal Total, DateTimeOffset CreatedAt);

// Persistence (08)
public class OrdersDb(DbContextOptions<OrdersDb> options) : DbContext(options)
{
    public DbSet<Order> Orders => Set<Order>();
}

// Service: business logic, injected dependencies (06)
public class OrderService(OrdersDb db, TimeProvider clock, ILogger<OrderService> log)
{
    public async Task<OrderResponse> PlaceAsync(CreateOrderRequest request, CancellationToken ct)
    {
        var order = Order.Create(request.CustomerId, request.Items, clock.GetUtcNow());
        db.Orders.Add(order);
        await db.SaveChangesAsync(ct);
        log.LogInformation("Order {OrderId} placed, total {Total}", order.Id, order.Total);
        return order.ToResponse();
    }
}

// HTTP endpoint (07)
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDbContext<OrdersDb>(o => o.UseNpgsql(builder.Configuration.GetConnectionString("orders")));
builder.Services.AddScoped<OrderService>();
builder.Services.AddSingleton(TimeProvider.System);
var app = builder.Build();

app.MapPost("/orders", async (CreateOrderRequest request, OrderService orders, CancellationToken ct) =>
{
    var created = await orders.PlaceAsync(request, ct);
    return Results.Created($"/orders/{created.Id}", created);
});
app.Run();
```

## Setting up

```sh
# Install the SDK (Linux/macOS; on Windows use winget install Microsoft.DotNet.SDK.11)
curl -sSL https://dot.net/v1/dotnet-install.sh | bash -s -- --channel 11.0
dotnet --list-sdks
dotnet run hello.cs        # run a single C# file
dotnet new webapi -o Orders.Api
```

Guide 04 covers installation, SDK selection with `global.json`, and editors (Visual Studio, VS Code with C# Dev Kit, Rider) in detail.
