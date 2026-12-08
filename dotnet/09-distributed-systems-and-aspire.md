# Distributed Systems and Aspire: Services, Messaging, Resilience and Observability

A distributed system is a set of programs that cooperate over a network: an orders API, an inventory service, a shipping worker, a database, a cache and a message broker. Splitting a system this way buys independent deployment and scaling, but it adds failure modes that a single process never sees: the network drops requests, services start in the wrong order, messages arrive twice, caches go stale and a slow dependency can drag everything down. This guide covers the .NET tools for those problems:

- **Aspire** to describe, run and observe the whole system on a developer machine, and to generate deployment artifacts.
- **Service discovery, HTTP and gRPC** for calls between services.
- **Polly v8 and Microsoft.Extensions.Http.Resilience** for retries, timeouts, circuit breakers and hedging.
- **Redis, `IDistributedCache` and `HybridCache`** for caching.
- **RabbitMQ, Kafka and Azure Service Bus**, plus the messaging frameworks built on them, for asynchronous communication.
- **The transactional outbox and idempotent consumers**, the two patterns that make messaging reliable.
- **OpenTelemetry** for traces, metrics and logs across services, **health checks** for orchestrators, **YARP** as a gateway, **Hangfire and Quartz.NET** for background jobs, and **containers and Kubernetes** for deployment.

Versions are a snapshot as of December 2026: **.NET 11**, **Aspire 17.0**, **Polly 8.9**, **Microsoft.Extensions.Http.Resilience 11.0**, **RabbitMQ.Client 7.3**, **Confluent.Kafka 2.16**, **OpenTelemetry .NET 1.21**, **YARP 2.3**. Where production teams on **.NET 10 LTS** see a difference, the text says so. Related topics live in other guides: the Generic Host, DI, configuration, `BackgroundService` and OpenTelemetry basics in [guide 06](06-hosting-di-config-logging.md); `HttpClient`, gRPC services, output caching and rate limiting in [guide 07](07-aspnet-core.md); EF Core, transactions and concurrency in [guide 08](08-data-access-and-ef-core.md); integration tests with Testcontainers in [guide 05](05-testing.md); container images in [guide 04](04-tooling-build-and-deploy.md); DDD, CQRS and modular monoliths in [guide 12](12-architecture-and-design.md).

> **Every example in this guide was run**, except where the text says otherwise (Azure Service Bus, Kubernetes, Dapr and commercial messaging frameworks). Each runnable file starts with a `// file:` comment, and the `console` block after it shows the real command and its real output, produced with the .NET 11.0.100 SDK on Linux with Docker 29. Containers (PostgreSQL, Redis, RabbitMQ, Kafka, Jaeger) are started by Aspire or Testcontainers on random host ports and removed afterwards.

## Table of Contents

1. [The landscape](#1-the-landscape)
2. [Aspire in a nutshell](#2-aspire-in-a-nutshell)
3. [Aspire: orchestrating the orders system locally](#3-aspire-orchestrating-the-orders-system-locally)
4. [Service-to-service calls: HTTP and gRPC with service discovery](#4-service-to-service-calls-http-and-grpc-with-service-discovery)
5. [Resilience with Polly and Microsoft.Extensions.Http.Resilience](#5-resilience-with-polly-and-microsoftextensionshttpresilience)
6. [Caching: IDistributedCache, Redis and HybridCache](#6-caching-idistributedcache-redis-and-hybridcache)
7. [Messaging: RabbitMQ, Kafka and Azure Service Bus](#7-messaging-rabbitmq-kafka-and-azure-service-bus)
8. [The transactional outbox and idempotent consumers](#8-the-transactional-outbox-and-idempotent-consumers)
9. [Sagas and process managers](#9-sagas-and-process-managers)
10. [Observability with OpenTelemetry](#10-observability-with-opentelemetry)
11. [Health checks, liveness and readiness](#11-health-checks-liveness-and-readiness)
12. [API gateway and reverse proxy with YARP](#12-api-gateway-and-reverse-proxy-with-yarp)
13. [Background jobs: Hangfire and Quartz.NET](#13-background-jobs-hangfire-and-quartznet)
14. [Containers and Kubernetes](#14-containers-and-kubernetes)
15. [Dapr and Orleans in brief](#15-dapr-and-orleans-in-brief)
16. [Coming from Java: Spring Cloud and friends](#16-coming-from-java-spring-cloud-and-friends)
17. [Legacy you will still see](#17-legacy-you-will-still-see)
18. [Best practices](#18-best-practices)
19. [Common pitfalls](#19-common-pitfalls)
20. [Cheat sheet](#20-cheat-sheet)
21. [Official references](#21-official-references)

---

## 1. The landscape

### Before you distribute

Every arrow between two boxes in an architecture diagram is a network call that can be slow, fail, or succeed without you knowing it. Before splitting a system, check that a **modular monolith** ([guide 12](12-architecture-and-design.md)) would not give you the same team autonomy with one deployment and in-process calls. When you do split, the rules of thumb are:

- **Prefer asynchronous messages** between services for anything that does not need an immediate answer; synchronous call chains multiply latency and failure probability.
- **Assume every remote call can fail or time out**, and decide per call what to do: retry, fall back, or fail fast.
- **Assume every message can be delivered more than once**, and make handlers idempotent.
- **Own your data**: one service writes a table; others get the data through APIs or events.
- **Make the system observable from day one**: distributed traces are the only practical way to debug a request that crossed five processes.

### Packages used in this guide

| Package | Version | Purpose |
|---|---|---|
| `Aspire.Hosting.AppHost`, `Aspire.Hosting.Dotnet` | 17.0.1 | The AppHost (orchestrator) |
| `Aspire.Hosting.PostgreSQL` / `.Redis` / `.RabbitMQ` / `.Kafka` / `.Yarp` | 17.0.1 | Hosting integrations: containers as resources |
| `Aspire.Npgsql.EntityFrameworkCore.PostgreSQL`, `Aspire.StackExchange.Redis.DistributedCaching`, `Aspire.RabbitMQ.Client` | 17.0.1 | Client integrations: configured clients with health checks and telemetry |
| `Aspire.Cli` | 17.0.1 | The `aspire` command (installed as a local tool here) |
| `Microsoft.Extensions.ServiceDiscovery` | 11.0.1 | Logical service names in `HttpClient` |
| `Polly.Core` | 8.9.1 | Resilience pipelines |
| `Microsoft.Extensions.Http.Resilience` | 11.0.1 | Polly for `HttpClient` (standard handler, hedging) |
| `Grpc.AspNetCore`, `Grpc.Net.ClientFactory`, `Grpc.Tools` | 2.85.0 / 2.85.0 / 2.86.0 | gRPC server, client factory, code generation |
| `Microsoft.Extensions.Caching.Hybrid` | 11.0.1 | `HybridCache` |
| `Microsoft.Extensions.Caching.StackExchangeRedis` | 11.0.0 | `IDistributedCache` on Redis |
| `RabbitMQ.Client` | 7.3.0 | RabbitMQ client (async API) |
| `Confluent.Kafka` | 2.16.0 | Kafka client |
| `OpenTelemetry.Extensions.Hosting`, `.Exporter.OpenTelemetryProtocol`, `.Instrumentation.AspNetCore`, `.Instrumentation.Http` | 1.21.0 | Traces, metrics, logs |
| `Yarp.ReverseProxy` | 2.3.0 | Reverse proxy / API gateway |
| `Quartz.Extensions.Hosting` | 4.9.2 | Scheduled jobs |
| `Hangfire.Core`, `Hangfire.AspNetCore`, `Hangfire.InMemory` | 1.8.25 / 1.8.25 / 1.0.0 | Background jobs with a dashboard |
| `Testcontainers.*` | 4.17.0 | Throw-away infrastructure for the standalone demos |

---

## 2. Aspire in a nutshell

### What Aspire is

**Aspire** (called *.NET Aspire* until version 9.5; renamed with version 13.0 in November 2025) is a set of tools for building and running distributed applications:

1. **The AppHost**: a small program, usually written in C# (Aspire 17 also accepts AppHosts in TypeScript and Go), that *describes* your system as a graph of **resources**: projects, containers, executables, databases, caches, brokers, cloud services, and the references between them. Running the AppHost starts all of them in dependency order, wires their configuration together, and shows them in a dashboard.
2. **Integrations**: NuGet packages in two flavors. **Hosting integrations** (`Aspire.Hosting.PostgreSQL` ...) teach the AppHost how to run or provision a resource. **Client integrations** (`Aspire.Npgsql.EntityFrameworkCore.PostgreSQL` ...) are used by your services to register a client (DbContext, `IConnectionMultiplexer`, RabbitMQ `IConnection`) from a connection name, with health checks, retries, logging, tracing and metrics already configured.
3. **Service defaults**: a shared project, created from a template and owned by you, that every service calls (`builder.AddServiceDefaults()`) to get OpenTelemetry, health checks, service discovery and HTTP resilience in one line.
4. **The dashboard**: a web UI that shows resources, console logs, structured logs, traces and metrics from every resource, received over OTLP. It also runs standalone as a container for non-Aspire apps.
5. **The `aspire` CLI**: create (`aspire new`, `aspire init`), run (`aspire run`, `aspire start`/`stop`), inspect (`aspire describe`, `aspire logs`, `aspire otel`, `aspire wait`), add integrations (`aspire add`), and deploy (`aspire publish`, `aspire deploy`).
6. **Deployment**: the same resource graph can be *published* to deployment artifacts (Docker Compose files, Kubernetes manifests/Helm charts, Azure Bicep/Container Apps) through publisher integrations.

Aspire is a **development-time orchestrator and a deployment model generator**, not a production runtime: in production your services run on Kubernetes, Azure Container Apps, VMs or wherever you deploy them, and the AppHost does not run there.

### Versions

| Version | Released | Notes |
|---|---|---|
| .NET Aspire 8.0 | May 2024 | First GA; AppHost via workload |
| .NET Aspire 9.x | Nov 2024 to 2025 | `Aspire.AppHost.Sdk`, no workload needed, `WaitFor`, first versions of the `aspire` CLI |
| Aspire 13.0 | Nov 2025 | Renamed to *Aspire*; requires the .NET 10 SDK; single-file AppHosts; polyglot apps; `aspire init`, `aspire update --self` |
| **Aspire 17.0** | **Nov 2026** | Minimum .NET 10; `Aspire.AppHost.Sdk` is **obsolete** (warning ASPIRE012): AppHosts use `Microsoft.NET.Sdk` plus `Aspire.Hosting.AppHost` and `Aspire.Hosting.Dotnet` packages, and projects are added with `AddDotnetProject(name, path)` instead of `ProjectReference` + `AddProject<Projects.X>()` (`AddCSharpApp` is obsolete too) |

Aspire releases are independent of .NET releases. The Aspire 17 templates still target `net10.0` by default; the examples here use `net11.0`.

**Older AppHosts you will see** (Aspire 9 and 13) look like this, and they still build on 17 with a warning:

```xml
<Project Sdk="Aspire.AppHost.Sdk/13.0.0">
  <ItemGroup>
    <ProjectReference Include="..\Orders.Api\Orders.Api.csproj" />
  </ItemGroup>
</Project>
```

```csharp
var api = builder.AddProject<Projects.Orders_Api>("orders-api");   // generated type per ProjectReference
```

### Core AppHost API

| Call | Effect |
|---|---|
| `DistributedApplication.CreateBuilder(args)` | Start describing the app |
| `builder.AddDotnetProject("name", "../X/X.csproj")` | A .NET project resource (17+) |
| `builder.AddContainer("name", "image", "tag")` | Any container image |
| `builder.AddExecutable(...)`, `AddViteApp(...)`, `AddPythonApp(...)` ... | Non-.NET processes (`Aspire.Hosting.JavaScript`, `Aspire.Hosting.Python`; the older `Aspire.Hosting.NodeJs` stopped at 9.5) |
| `builder.AddPostgres("pg").AddDatabase("db")`, `AddRedis`, `AddRabbitMQ`, `AddKafka`, `AddSqlServer`, `AddMongoDB` ... | Infrastructure from hosting integrations |
| `.WithReference(resource)` | Inject the connection string (`ConnectionStrings__db`) or service discovery entries (`services__inventory__http__0`) into the consumer |
| `.WaitFor(resource)` | Do not start until the resource is healthy |
| `.WithHttpEndpoint(port: 8080)`, `.WithExternalHttpEndpoints()` | Endpoints; external ones are exposed publicly when deployed |
| `.WithEnvironment("KEY", value)`, `builder.AddParameter("secret", secret: true)` | Configuration and secrets |
| `.WithHttpHealthCheck("/health")` | The AppHost polls this endpoint; `WaitFor` and the dashboard use it |
| `.WithReplicas(3)` | Several instances of a project |
| `.WithDataVolume()`, `.WithLifetime(ContainerLifetime.Persistent)` | Keep data / keep the container running between runs |
| `.PublishAsDockerFile()`, `.PublishAsAzureContainerApp(...)` ... | Influence deployment artifacts |

### How the pieces meet at run time

When `orders-api` references `ordersdb`, `cache`, `messaging` and `inventory`, the AppHost starts it with environment variables such as `ConnectionStrings__ordersdb` (a full Npgsql connection string), `services__inventory__http__0=http://localhost:45347` (one entry per endpoint of the referenced project), `OTEL_EXPORTER_OTLP_ENDPOINT` (the dashboard) and `OTEL_SERVICE_NAME=orders-api`. Since Aspire 13 it also injects the parts of each connection separately (`ORDERSDB_HOST`, `ORDERSDB_PORT`, `ORDERSDB_USERNAME`, `ORDERSDB_PASSWORD`, `ORDERSDB_URI`, even `ORDERSDB_JDBCCONNECTIONSTRING`), so services written in other languages can use them. [Section 3](#3-aspire-orchestrating-the-orders-system-locally) lists the real variables of a running service.

The service reads them through normal .NET configuration ([guide 06](06-hosting-di-config-logging.md)): `builder.AddNpgsqlDbContext<OrdersDb>("ordersdb")` looks up `ConnectionStrings:ordersdb`; service discovery resolves `http://inventory` from `services:inventory:http:0`. Nothing in the service depends on Aspire at run time: deploy it anywhere and set the same configuration keys.

---

## 3. Aspire: orchestrating the orders system locally

### The example system

The rest of this section builds and runs this system:

```
                 +---------------------- Orders.AppHost (orchestrator) ----------------------+
                 |                                                                             |
 curl :50910 --> orders-api --HTTP + service discovery--> inventory                            |
                 |    |  \                                                                     |
                 |    |   \--AMQP publish OrderPlaced--> messaging (RabbitMQ) --> shipping (worker)
                 |    |                                                                        |
                 |    +--> ordersdb (PostgreSQL)     +--> cache (Redis, behind HybridCache)    |
                 +------------------------- telemetry --> Aspire dashboard --------------------+
```

The solution has five projects:

| Project | Kind | What it does |
|---|---|---|
| `Orders.AppHost` | Aspire AppHost | Declares the resources and starts everything |
| `Orders.ServiceDefaults` | Class library | Shared OpenTelemetry, health checks, service discovery and resilience setup |
| `Orders.Api` | ASP.NET Core | Accepts orders, stores them with EF Core, caches reads, calls inventory, publishes events |
| `Inventory.Api` | ASP.NET Core | Answers stock queries |
| `Shipping.Worker` | Worker service | Consumes `OrderPlaced` events from RabbitMQ |

### The AppHost

```xml
<!-- file: aspire/Orders.AppHost/Orders.AppHost.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <UserSecretsId>orders-apphost-guide-09</UserSecretsId>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Aspire.Hosting.AppHost" Version="17.0.1" />
    <PackageReference Include="Aspire.Hosting.Dotnet" Version="17.0.1" />
    <PackageReference Include="Aspire.Hosting.PostgreSQL" Version="17.0.1" />
    <PackageReference Include="Aspire.Hosting.Redis" Version="17.0.1" />
    <PackageReference Include="Aspire.Hosting.RabbitMQ" Version="17.0.1" />
  </ItemGroup>
</Project>
```

```csharp
// file: aspire/Orders.AppHost/AppHost.cs
var builder = DistributedApplication.CreateBuilder(args);

// Infrastructure: containers that Aspire pulls and starts for you
var postgres = builder.AddPostgres("postgres");
var ordersDb = postgres.AddDatabase("ordersdb");
var cache = builder.AddRedis("cache");
var messaging = builder.AddRabbitMQ("messaging");

// Services: .NET projects, started with `dotnet run` semantics
var inventory = builder.AddDotnetProject("inventory", "../Inventory.Api/Inventory.Api.csproj")
    .WithHttpEndpoint()                                   // random port; callers use service discovery
    .WithHttpHealthCheck("/health");

builder.AddDotnetProject("orders-api", "../Orders.Api/Orders.Api.csproj")
    .WithHttpEndpoint(port: 50910)                        // fixed port so we can curl it
    .WithHttpHealthCheck("/health")
    .WithReference(ordersDb).WaitFor(ordersDb)            // connection string + start order
    .WithReference(cache).WaitFor(cache)
    .WithReference(messaging).WaitFor(messaging)
    .WithReference(inventory).WaitFor(inventory);         // service discovery entry for "inventory"

builder.AddDotnetProject("shipping", "../Shipping.Worker/Shipping.Worker.csproj")
    .WithReference(messaging).WaitFor(messaging);

builder.Build().Run();
```

```json
// file: aspire/Orders.AppHost/Properties/launchSettings.json
{
  "profiles": {
    "http": {
      "commandName": "Project",
      "applicationUrl": "http://localhost:50901",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development",
        "DOTNET_ENVIRONMENT": "Development",
        "ASPIRE_DASHBOARD_OTLP_ENDPOINT_URL": "http://localhost:50902",
        "ASPIRE_RESOURCE_SERVICE_ENDPOINT_URL": "http://localhost:50903",
        "ASPIRE_ALLOW_UNSECURED_TRANSPORT": "true"
      }
    }
  }
}
```

### Service defaults

```xml
<!-- file: aspire/Orders.ServiceDefaults/Orders.ServiceDefaults.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <IsAspireSharedProject>true</IsAspireSharedProject>
  </PropertyGroup>
  <ItemGroup>
    <FrameworkReference Include="Microsoft.AspNetCore.App" />
    <PackageReference Include="Microsoft.Extensions.Http.Resilience" Version="11.0.1" />
    <PackageReference Include="Microsoft.Extensions.ServiceDiscovery" Version="11.0.1" />
    <PackageReference Include="OpenTelemetry.Exporter.OpenTelemetryProtocol" Version="1.21.0" />
    <PackageReference Include="OpenTelemetry.Extensions.Hosting" Version="1.21.0" />
    <PackageReference Include="OpenTelemetry.Instrumentation.AspNetCore" Version="1.21.0" />
    <PackageReference Include="OpenTelemetry.Instrumentation.Http" Version="1.21.0" />
    <PackageReference Include="OpenTelemetry.Instrumentation.Runtime" Version="1.21.0" />
  </ItemGroup>
</Project>
```

```csharp
// file: aspire/Orders.ServiceDefaults/Extensions.cs
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Diagnostics.HealthChecks;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Diagnostics.HealthChecks;
using Microsoft.Extensions.Logging;
using OpenTelemetry;
using OpenTelemetry.Metrics;
using OpenTelemetry.Trace;

namespace Microsoft.Extensions.Hosting;

// Based on the `aspire-servicedefaults` template. Every service calls builder.AddServiceDefaults().
public static class Extensions
{
    public static TBuilder AddServiceDefaults<TBuilder>(this TBuilder builder) where TBuilder : IHostApplicationBuilder
    {
        builder.ConfigureOpenTelemetry();
        builder.Services.AddHealthChecks().AddCheck("self", () => HealthCheckResult.Healthy(), ["live"]);
        builder.Services.AddServiceDiscovery();
        builder.Services.ConfigureHttpClientDefaults(http =>
        {
            http.AddStandardResilienceHandler();   // retries, timeouts, circuit breaker (section 5)
            http.AddServiceDiscovery();            // resolves http://inventory to a real address
        });
        return builder;
    }

    public static TBuilder ConfigureOpenTelemetry<TBuilder>(this TBuilder builder) where TBuilder : IHostApplicationBuilder
    {
        builder.Logging.AddOpenTelemetry(l => { l.IncludeFormattedMessage = true; l.IncludeScopes = true; });
        builder.Services.AddOpenTelemetry()
            .WithMetrics(m => m.AddAspNetCoreInstrumentation().AddHttpClientInstrumentation().AddRuntimeInstrumentation()
                               .AddMeter("Orders"))
            .WithTracing(t => t.AddSource(builder.Environment.ApplicationName)
                               .AddSource("Orders")
                               .AddAspNetCoreInstrumentation(o => o.Filter = ctx => !ctx.Request.Path.StartsWithSegments("/health")
                                                                                 && !ctx.Request.Path.StartsWithSegments("/alive"))
                               .AddHttpClientInstrumentation());
        // The AppHost sets OTEL_EXPORTER_OTLP_ENDPOINT to the dashboard; outside Aspire, set it yourself.
        if (!string.IsNullOrWhiteSpace(builder.Configuration["OTEL_EXPORTER_OTLP_ENDPOINT"]))
            builder.Services.AddOpenTelemetry().UseOtlpExporter();
        return builder;
    }

    public static WebApplication MapDefaultEndpoints(this WebApplication app)
    {
        // The template maps these only in Development. Real deployments need them for probes (sections 11 and 14),
        // so expose them on an internal port or protect them instead of removing them.
        app.MapHealthChecks("/health");
        app.MapHealthChecks("/alive", new HealthCheckOptions { Predicate = r => r.Tags.Contains("live") });
        return app;
    }
}
```

### The services

```xml
<!-- file: aspire/Inventory.Api/Inventory.Api.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="../Orders.ServiceDefaults/Orders.ServiceDefaults.csproj" />
  </ItemGroup>
</Project>
```

```csharp
// file: aspire/Inventory.Api/Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.AddServiceDefaults();
var app = builder.Build();

var stock = new Dictionary<string, int> { ["PEN"] = 100, ["INK"] = 3 };
app.MapGet("/stock/{sku}", (string sku, ILogger<Program> log) =>
{
    log.LogInformation("Stock check for {Sku}", sku);
    return stock.TryGetValue(sku, out var qty) ? Results.Ok(new StockLevel(sku, qty)) : Results.NotFound();
});
app.MapDefaultEndpoints();
app.Run();

record StockLevel(string Sku, int Available);
```

```xml
<!-- file: aspire/Orders.Api/Orders.Api.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="../Orders.ServiceDefaults/Orders.ServiceDefaults.csproj" />
    <PackageReference Include="Aspire.Npgsql.EntityFrameworkCore.PostgreSQL" Version="17.0.1" />
    <PackageReference Include="Aspire.StackExchange.Redis.DistributedCaching" Version="17.0.1" />
    <PackageReference Include="Aspire.RabbitMQ.Client" Version="17.0.1" />
    <PackageReference Include="Microsoft.Extensions.Caching.Hybrid" Version="11.0.1" />
  </ItemGroup>
</Project>
```

```csharp
// file: aspire/Orders.Api/Program.cs
using System.Diagnostics;
using System.Text.Json;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Caching.Hybrid;
using RabbitMQ.Client;

var builder = WebApplication.CreateBuilder(args);
builder.AddServiceDefaults();

// Aspire client integrations: each reads its connection string ("ConnectionStrings:<name>")
// injected by the AppHost, and adds health checks, logging, tracing and metrics.
builder.AddNpgsqlDbContext<OrdersDb>("ordersdb");
builder.AddRedisDistributedCache("cache");          // IDistributedCache backed by Redis
builder.AddRabbitMQClient("messaging");             // singleton RabbitMQ.Client.IConnection
builder.Services.AddHybridCache();                  // L1 memory + L2 = the IDistributedCache above

// "inventory" is a logical name. Service discovery maps it to the real address that the AppHost assigned.
builder.Services.AddHttpClient<InventoryClient>(c => c.BaseAddress = new Uri("https+http://inventory"));

var app = builder.Build();

await using (var scope = app.Services.CreateAsyncScope())
    await scope.ServiceProvider.GetRequiredService<OrdersDb>().Database.EnsureCreatedAsync();   // demo: use migrations in real apps

app.MapPost("/orders", async (CreateOrderRequest request, OrdersDb db, InventoryClient inventory, IConnection rabbit, CancellationToken ct) =>
{
    foreach (var item in request.Items)
    {
        var available = await inventory.GetAvailableAsync(item.Sku, ct);
        if (available < item.Quantity)
            return Results.Problem(statusCode: 409, title: $"Only {available} x {item.Sku} in stock");
    }

    var order = new Order
    {
        Id = Guid.CreateVersion7(),
        CustomerId = request.CustomerId,
        Total = request.Items.Sum(i => i.Quantity * i.UnitPrice),
        CreatedAt = DateTimeOffset.UtcNow,
    };
    db.Orders.Add(order);
    await db.SaveChangesAsync(ct);

    // Publish an event. (Saving and publishing are two separate operations here;
    // section 8 shows why that is unsafe and how the outbox fixes it.)
    await using var channel = await rabbit.CreateChannelAsync(cancellationToken: ct);
    await channel.QueueDeclareAsync("orders.placed", durable: true, exclusive: false, autoDelete: false, cancellationToken: ct);
    var body = JsonSerializer.SerializeToUtf8Bytes(new OrderPlaced(order.Id, order.CustomerId, order.Total));
    await channel.BasicPublishAsync("", "orders.placed", mandatory: false,
        new BasicProperties { Persistent = true, MessageId = order.Id.ToString() }, body, ct);

    return Results.Created($"/orders/{order.Id}", order.ToResponse());
});

app.MapGet("/orders/{id:guid}", async (Guid id, OrdersDb db, HybridCache cache, CancellationToken ct) =>
{
    var response = await cache.GetOrCreateAsync($"order:{id}", async token =>
        {
            Activity.Current?.AddEvent(new("cache miss"));
            var order = await db.Orders.AsNoTracking().SingleOrDefaultAsync(o => o.Id == id, token);
            return order?.ToResponse();
        },
        cancellationToken: ct);
    return response is null ? Results.NotFound() : Results.Ok(response);
});

app.MapDefaultEndpoints();
app.Run();

public record CreateOrderRequest(Guid CustomerId, List<OrderItemRequest> Items);
public record OrderItemRequest(string Sku, int Quantity, decimal UnitPrice);
public record OrderResponse(Guid Id, Guid CustomerId, string Status, decimal Total);
public record OrderPlaced(Guid OrderId, Guid CustomerId, decimal Total);

public class Order
{
    public Guid Id { get; set; }
    public Guid CustomerId { get; set; }
    public string Status { get; set; } = "New";
    public decimal Total { get; set; }
    public DateTimeOffset CreatedAt { get; set; }
    public OrderResponse ToResponse() => new(Id, CustomerId, Status, Total);
}

public class OrdersDb(DbContextOptions<OrdersDb> options) : DbContext(options)
{
    public DbSet<Order> Orders => Set<Order>();
}

public class InventoryClient(HttpClient http)
{
    public async Task<int> GetAvailableAsync(string sku, CancellationToken ct)
    {
        var response = await http.GetAsync($"/stock/{sku}", ct);
        if (response.StatusCode == System.Net.HttpStatusCode.NotFound) return 0;
        response.EnsureSuccessStatusCode();
        return (await response.Content.ReadFromJsonAsync<StockLevel>(ct))!.Available;
    }
    record StockLevel(string Sku, int Available);
}
```

```xml
<!-- file: aspire/Shipping.Worker/Shipping.Worker.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Worker">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="../Orders.ServiceDefaults/Orders.ServiceDefaults.csproj" />
    <PackageReference Include="Aspire.RabbitMQ.Client" Version="17.0.1" />
  </ItemGroup>
</Project>
```

```csharp
// file: aspire/Shipping.Worker/Program.cs
using System.Text.Json;
using RabbitMQ.Client;
using RabbitMQ.Client.Events;

var builder = Host.CreateApplicationBuilder(args);
builder.AddServiceDefaults();
builder.AddRabbitMQClient("messaging");
builder.Services.AddHostedService<ShippingConsumer>();
builder.Build().Run();

public record OrderPlaced(Guid OrderId, Guid CustomerId, decimal Total);

public class ShippingConsumer(IConnection connection, ILogger<ShippingConsumer> log) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        var channel = await connection.CreateChannelAsync(cancellationToken: stoppingToken);
        await channel.QueueDeclareAsync("orders.placed", durable: true, exclusive: false, autoDelete: false, cancellationToken: stoppingToken);
        await channel.BasicQosAsync(0, prefetchCount: 10, global: false, stoppingToken);

        var consumer = new AsyncEventingBasicConsumer(channel);
        consumer.ReceivedAsync += async (_, delivery) =>
        {
            var evt = JsonSerializer.Deserialize<OrderPlaced>(delivery.Body.Span)!;
            log.LogInformation("Shipping order {OrderId} for {Total}", evt.OrderId, evt.Total);
            await channel.BasicAckAsync(delivery.DeliveryTag, multiple: false);
        };
        await channel.BasicConsumeAsync("orders.placed", autoAck: false, consumer, stoppingToken);
        await Task.Delay(Timeout.Infinite, stoppingToken).ContinueWith(_ => { });
    }
}
```

### Running it

Install the Aspire CLI as a local tool (like `dotnet-ef` in [guide 08](08-data-access-and-ef-core.md)), start the AppHost in the background with `aspire start`, and wait for the resources:

```console
$ cd aspire
$ dotnet new tool-manifest > /dev/null
$ dotnet tool install Aspire.Cli --version 17.0.1 > /dev/null && echo installed
installed
$ dotnet aspire start --apphost Orders.AppHost --non-interactive --nologo
Finding AppHosts...
Orders.AppHost/Orders.AppHost.csproj

Starting Aspire AppHost in the background...

     AppHost:  Orders.AppHost/Orders.AppHost.csproj

   Dashboard:  http://localhost:50901/login?t=<any>

        Logs:  <any>

         PID:  <any>

✅ AppHost started successfully.
$ dotnet aspire wait orders-api --apphost Orders.AppHost --non-interactive --nologo
Finding AppHosts...
Orders.AppHost/Orders.AppHost.csproj

Waiting for resource 'orders-api' to be healthy...

✅ Resource 'orders-api' is healthy. (<any>s)
$ dotnet aspire describe --apphost Orders.AppHost --non-interactive --nologo --format Json 2>/dev/null | sed -n '/^[[{]/,$p' | jq -r '.resources[] | [.displayName, .resourceTypeDisplayName, .state, .healthStatus] | @tsv'
cache	Redis	Running	Healthy
inventory	Project	Running	Healthy
messaging	RabbitMQ	Running	Healthy
orders-api	Project	Running	Healthy
ordersdb	PostgreSQL Database	Running	Healthy
postgres	PostgreSQL Server	Running	Healthy
shipping	Project	Running	Healthy
```

What happened:

- `aspire start` built the AppHost, launched it in the background and printed the dashboard URL with a one-time login token. `aspire run` does the same in the foreground (Ctrl+C stops everything); plain `dotnet run --project Orders.AppHost` also works. Inside an IDE you press F5 on the AppHost.
- The AppHost pulled and started three containers (`postgres`, `redis`, `rabbitmq`) on random host ports, created the `ordersdb` database, then started the three projects. `WaitFor` held `orders-api` back until its dependencies reported healthy.
- `aspire wait` blocks until a resource is healthy, which makes scripts and CI jobs reliable. `aspire describe` lists resources (here as JSON, trimmed with `jq`).
- The second `describe` lists the configuration the AppHost injected into `orders-api`: one connection string per referenced resource, the parts of each connection, the address of `inventory` for service discovery, and the OTLP endpoint of the dashboard.

Now call the API. The first order succeeds; the second fails the stock check that `orders-api` makes against `inventory` through service discovery:

```console
$ curl -s -X POST http://localhost:50910/orders -H 'Content-Type: application/json' -d '{"customerId":"11111111-1111-1111-1111-111111111111","items":[{"sku":"PEN","quantity":2,"unitPrice":1.5}]}' | tee aspire/order.json | jq -c '{status, total}'
{"status":"New","total":3.0}
$ curl -s http://localhost:50910/orders/$(jq -r .id aspire/order.json) | jq -c '{status, total}'
{"status":"New","total":3.0}
$ curl -s -w '\n' -X POST http://localhost:50910/orders -H 'Content-Type: application/json' -d '{"customerId":"11111111-1111-1111-1111-111111111111","items":[{"sku":"INK","quantity":5,"unitPrice":7}]}'
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.10","title":"Only 3 x INK in stock","status":409}
$ curl -s -w '\n' http://localhost:50910/health
Healthy
```

The `GET` was served by `HybridCache` ([section 6](#6-caching-idistributedcache-redis-and-hybridcache)): the first read went to PostgreSQL and stored the response in memory and in Redis. `/health` aggregates the health checks that the client integrations registered (PostgreSQL, Redis, RabbitMQ) plus the `self` check from the service defaults.

Finally, look at the telemetry. The shipping worker logged the event, and the dashboard's telemetry API (which `aspire otel` reads) holds **one trace** that spans three processes: the HTTP request into `orders-api`, its HTTP call to `inventory`, the SQL `INSERT`, the RabbitMQ publish, and the delivery in `shipping`. Nobody wrote propagation code: ASP.NET Core, `HttpClient`, Npgsql and RabbitMQ.Client 7 all create OpenTelemetry-compatible `Activity` spans and pass the W3C `traceparent` in HTTP headers and AMQP message headers ([section 10](#10-observability-with-opentelemetry)).

```console
$ cd aspire
$ sleep 5; dotnet aspire logs shipping --apphost Orders.AppHost --non-interactive --nologo | grep -c "Shipping order $(jq -r .id order.json)"
1
$ dotnet aspire otel traces orders-api --apphost Orders.AppHost --non-interactive --nologo --format Json --search "POST /orders" 2>/dev/null | sed -n '/^[[{]/,$p' | jq -r 'map(select(any(.spans[]; .kind == "Producer")))[0].spans | (map({key: .spanId, value: .name}) | from_entries) as $names | .[] | "\(.source): \(.kind) \"\(.name)\" (parent: \($names[.parentSpanId // ""] // "none"))"' | sort
inventory: Server "GET /stock/{sku}" (parent: GET)
orders-api: Client "GET" (parent: POST /orders)
orders-api: Client "postgresql" (parent: POST /orders)
orders-api: Producer "publish orders.placed" (parent: POST /orders)
orders-api: Server "POST /orders" (parent: none)
shipping: Consumer "deliver orders.placed" (parent: publish orders.placed)
$ dotnet aspire stop --apphost Orders.AppHost --non-interactive --nologo | tail -1
✅ Orders.AppHost/Orders.AppHost.csproj stopped successfully.
```

### The dashboard

The dashboard (here at `http://localhost:50901`, opened with the login link that `aspire start` printed) is where you spend most of your time while developing:

- **Resources**: every project, container and executable with its state, health, endpoints, environment variables and actions (stop, start, restart). Aspire 17's home page adds a graph view of the dependencies and request rate, error rate and p95 latency per resource.
- **Console logs**: the raw stdout/stderr of each resource, including the containers.
- **Structured logs**: `ILogger` entries received over OTLP, searchable by property (`OrderId = ...`) and linked to their trace.
- **Traces**: every distributed trace as a waterfall across services; click a span to see its attributes (SQL text, HTTP route, message ID).
- **Metrics**: instruments from ASP.NET Core, `HttpClient`, the runtime and your own `Meter`s, as charts.

Everything the dashboard shows is also available from the command line: `aspire logs <resource>`, `aspire otel logs|spans|traces`, `aspire describe`, and `aspire export` (a zip of telemetry and resource data for a bug report). The dashboard is also published as a standalone container image (`mcr.microsoft.com/dotnet/aspire-dashboard`), so non-Aspire apps can send OTLP to it during development.

### A single-file AppHost

For small systems and experiments, the AppHost can be a file-based app (`aspire new aspire-apphost-singlefile`, or by hand):

```csharp
#:package Aspire.Hosting.AppHost@17.0.1
#:package Aspire.Hosting.Dotnet@17.0.1
#:package Aspire.Hosting.Redis@17.0.1

var builder = DistributedApplication.CreateBuilder(args);
var cache = builder.AddRedis("cache");
builder.AddDotnetProject("api", "../Api/Api.csproj").WithReference(cache).WaitFor(cache);
builder.Build().Run();
```

The template puts it in `apphost.cs` next to an `apphost.run.json` (the launch settings) and an `aspire.config.json` that tells the CLI where the AppHost is.

### Testing with the AppHost

`Aspire.Hosting.Testing` (17.0.1) starts the whole AppHost inside a test, so an integration test can call `orders-api` with real PostgreSQL, Redis and RabbitMQ containers:

```csharp
var appHost = await DistributedApplicationTestingBuilder.CreateAsync<Projects.Orders_AppHost>();   // test project references the AppHost
await using var app = await appHost.BuildAsync();
await app.StartAsync();
await app.ResourceNotifications.WaitForResourceHealthyAsync("orders-api");
using var http = app.CreateHttpClient("orders-api");
var response = await http.GetAsync("/health");
```

[Guide 05](05-testing.md) covers this together with Testcontainers and `WebApplicationFactory`.

---

## 4. Service-to-service calls: HTTP and gRPC with service discovery

### Service discovery without Aspire

`Microsoft.Extensions.ServiceDiscovery` is an ordinary library. It lets an `HttpClient` use a **logical name** (`http://catalog`) that is resolved to real addresses at request time. The default provider reads configuration (`Services:<name>:<endpoint>:<index>`), which is exactly what Aspire injects as environment variables; other providers resolve DNS SRV records (Kubernetes headless services) or are pluggable. When a name has several addresses, requests are spread across them.

```csharp
// file: discovery.cs
#:sdk Microsoft.NET.Sdk.Web
#:package Microsoft.Extensions.ServiceDiscovery@11.0.1
#:property PublishAot=false

// Two instances of a "catalog" service on fixed ports
var instances = new[] { 50920, 50921 }.Select(port =>
{
    var b = WebApplication.CreateSlimBuilder();
    b.WebHost.UseUrls($"http://127.0.0.1:{port}");
    b.Logging.ClearProviders();
    var a = b.Build();
    a.MapGet("/price/{sku}", (string sku) => $"{sku} costs 1.50 (answered by instance on port {port})");
    return a;
}).ToList();
foreach (var a in instances) await a.StartAsync();

// The client: no addresses in code, only the logical name "catalog"
var builder = Host.CreateApplicationBuilder();
builder.Logging.ClearProviders();
builder.Configuration.AddInMemoryCollection(new Dictionary<string, string?>
{
    ["Services:catalog:http:0"] = "http://127.0.0.1:50920",   // what Aspire would inject as services__catalog__http__0
    ["Services:catalog:http:1"] = "http://127.0.0.1:50921",
});
builder.Services.AddServiceDiscovery();
builder.Services.AddHttpClient("catalog", c => c.BaseAddress = new Uri("http://catalog"))
    .AddServiceDiscovery();

using var host = builder.Build();
var http = host.Services.GetRequiredService<IHttpClientFactory>().CreateClient("catalog");
var answers = new List<string>();
for (int i = 0; i < 4; i++)
    answers.Add(await http.GetStringAsync("/price/PEN"));
foreach (var g in answers.GroupBy(a => a).OrderBy(g => g.Key))
    Console.WriteLine($"{g.Count()} x {g.Key}");

foreach (var a in instances) await a.StopAsync();
```

```console
$ dotnet run discovery.cs
2 x PEN costs 1.50 (answered by instance on port 50920)
2 x PEN costs 1.50 (answered by instance on port 50921)
```

The scheme in the logical URI selects endpoints: `http://catalog` uses the endpoint named `http`; `https+http://catalog` prefers `https` and falls back to `http`; `http://_grpc.catalog` selects an endpoint named `grpc`. In Kubernetes you usually do not need client-side discovery at all: a `Service` gives a stable DNS name (`http://catalog.shop.svc.cluster.local`), and the same configuration keys can simply point there.

### gRPC between services

gRPC is a good fit for internal, chatty, strongly typed calls: contracts are `.proto` files, payloads are compact Protobuf, and HTTP/2 multiplexes calls on one connection. [Guide 07](07-aspnet-core.md) covers gRPC services in ASP.NET Core; here is the service-to-service angle: a typed client from `Grpc.Net.ClientFactory`, resolved by service discovery, with deadlines and the standard resilience handler.

```xml
<!-- file: grpc-demo/GrpcDemo.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
  <ItemGroup>
    <Protobuf Include="inventory.proto" GrpcServices="Both" />
    <PackageReference Include="Grpc.AspNetCore" Version="2.85.0" />
    <PackageReference Include="Grpc.Net.ClientFactory" Version="2.85.0" />
    <PackageReference Include="Grpc.Tools" Version="2.86.0" PrivateAssets="all" />
    <PackageReference Include="Microsoft.Extensions.ServiceDiscovery" Version="11.0.1" />
    <PackageReference Include="Microsoft.Extensions.Http.Resilience" Version="11.0.1" />
  </ItemGroup>
</Project>
```

```proto
// file: grpc-demo/inventory.proto
syntax = "proto3";
option csharp_namespace = "Inventory.Grpc";

service Inventory {
  rpc Reserve (ReserveRequest) returns (ReserveReply);
  rpc WatchStock (WatchRequest) returns (stream StockChanged);   // server streaming
}

message ReserveRequest { string order_id = 1; string sku = 2; int32 quantity = 3; }
message ReserveReply   { bool reserved = 1; int32 remaining = 2; }
message WatchRequest   { string sku = 1; }
message StockChanged   { string sku = 1; int32 available = 2; }
```

```csharp
// file: grpc-demo/Program.cs
using Grpc.Core;
using Inventory.Grpc;
using Microsoft.AspNetCore.Server.Kestrel.Core;

// ---- Server: the inventory service --------------------------------------------------------
var server = WebApplication.CreateBuilder(args);
server.Logging.ClearProviders();
server.WebHost.ConfigureKestrel(k =>
    k.ListenLocalhost(50925, o => o.Protocols = HttpProtocols.Http2));   // gRPC without TLS needs HTTP/2-only endpoints
server.Services.AddGrpc();
server.Services.AddSingleton<StockStore>();
var serverApp = server.Build();
serverApp.MapGrpcService<InventoryService>();
await serverApp.StartAsync();

// ---- Client: the orders service ---------------------------------------------------------------
var client = Host.CreateApplicationBuilder();
client.Logging.ClearProviders();
client.Configuration["Services:inventory:grpc:0"] = "http://localhost:50925";
client.Services.AddServiceDiscovery();
client.Services
    .AddGrpcClient<Inventory.Grpc.Inventory.InventoryClient>(o => o.Address = new Uri("http://_grpc.inventory"))
    .AddServiceDiscovery()
    .AddStandardResilienceHandler();
using var clientHost = client.Build();
var inventory = clientHost.Services.GetRequiredService<Inventory.Grpc.Inventory.InventoryClient>();

// Unary calls with a deadline: the server sees it as ServerCallContext.Deadline and can give up early
foreach (var qty in new[] { 2, 2, 5 })
{
    var reply = await inventory.ReserveAsync(new ReserveRequest { OrderId = $"o{qty}", Sku = "PEN", Quantity = qty },
        deadline: DateTime.UtcNow.AddSeconds(2));
    Console.WriteLine($"reserve {qty}: reserved={reply.Reserved}, remaining={reply.Remaining}");
}

// Server streaming
using var call = inventory.WatchStock(new WatchRequest { Sku = "PEN" });
await foreach (var change in call.ResponseStream.ReadAllAsync())
    Console.WriteLine($"stock event: {change.Sku} -> {change.Available}");

// Errors travel as gRPC status codes, not HTTP status codes
try
{
    await inventory.ReserveAsync(new ReserveRequest { OrderId = "x", Sku = "NOPE", Quantity = 1 });
}
catch (RpcException ex)
{
    Console.WriteLine($"{ex.StatusCode}: {ex.Status.Detail}");
}

await serverApp.StopAsync();

class StockStore { public int Pens = 5; }

class InventoryService(StockStore store) : Inventory.Grpc.Inventory.InventoryBase
{
    public override Task<ReserveReply> Reserve(ReserveRequest request, ServerCallContext context)
    {
        if (request.Sku != "PEN") throw new RpcException(new Status(StatusCode.NotFound, $"unknown sku {request.Sku}"));
        lock (store)
        {
            if (store.Pens < request.Quantity) return Task.FromResult(new ReserveReply { Reserved = false, Remaining = store.Pens });
            store.Pens -= request.Quantity;
            return Task.FromResult(new ReserveReply { Reserved = true, Remaining = store.Pens });
        }
    }

    public override async Task WatchStock(WatchRequest request, IServerStreamWriter<StockChanged> stream, ServerCallContext context)
    {
        for (int i = 3; i >= 1; i--)
            await stream.WriteAsync(new StockChanged { Sku = request.Sku, Available = i }, context.CancellationToken);
    }
}
```

```console
$ cd grpc-demo
$ dotnet run
reserve 2: reserved=True, remaining=3
reserve 2: reserved=True, remaining=1
reserve 5: reserved=False, remaining=1
stock event: PEN -> 3
stock event: PEN -> 2
stock event: PEN -> 1
NotFound: unknown sku NOPE
```

Points to remember for gRPC between services:

- **Always set a deadline** (or configure one per client with an interceptor). Without one, a call can wait forever; with one, the deadline propagates to the server (`context.CancellationToken` fires) and can be forwarded to downstream calls with `context.Deadline`.
- **Retries**: the standard resilience handler retries on transient HTTP failures. gRPC also has its own retry policy in the channel's service config (`RetryPolicy` with `RetryableStatusCodes = { StatusCode.Unavailable }`); use one mechanism, not both.
- **Load balancing**: HTTP/2 keeps one long-lived connection, so a Kubernetes `Service` (L4) sends all calls from one client to one pod. Use client-side load balancing (`GrpcChannelOptions` with a `dns:///` address and `LoadBalancingConfig`), a service mesh, or an L7 proxy.
- **Without TLS**, Kestrel only speaks HTTP/2 on endpoints configured as `Http2` only (as above); with TLS, ALPN negotiates HTTP/2 automatically.

---

## 5. Resilience with Polly and Microsoft.Extensions.Http.Resilience

### Strategies

**Polly** is the standard .NET resilience library (BSD-3-Clause license). Version 8 (`Polly.Core`) replaced the old `Policy` API with **resilience pipelines** built from **strategies**:

| Strategy | Kind | What it does | Typical setting |
|---|---|---|---|
| **Retry** | reactive | Re-executes after a handled failure, with constant, linear or exponential backoff and optional jitter | 3 retries, exponential, jitter |
| **Circuit breaker** | reactive | After too many failures, fails fast for a while instead of calling a sick dependency; then lets one trial call through | Open at 10% failures over 30 s, break 5 s |
| **Timeout** | proactive | Cancels an attempt that takes too long (cooperatively, through the `CancellationToken`) | Per attempt and in total |
| **Hedging** | reactive/proactive | If the first attempt is slow (or fails), starts a parallel attempt and takes the first good result | For idempotent reads with tail latency |
| **Fallback** | reactive | Returns a substitute value when everything else failed | Cached or default data |
| **Rate limiter** | proactive | Limits concurrent or per-period executions (`Polly.RateLimiting`, built on `System.Threading.RateLimiting`) | Protect a dependency or yourself |

A pipeline runs strategies from the **outermost** (added first) to the **innermost** (added last). The order matters: a timeout added *before* a retry limits the total time including all retries; a timeout added *after* the retry limits each attempt.

### Polly pipelines in plain code

```csharp
// file: polly-basics.cs
#:package Polly.Core@8.9.1
using Polly;
using Polly.CircuitBreaker;
using Polly.Retry;
using Polly.Timeout;

// ---- 1. Retry with exponential backoff -------------------------------------------------
var retry = new ResiliencePipelineBuilder()
    .AddRetry(new RetryStrategyOptions
    {
        ShouldHandle = new PredicateBuilder().Handle<HttpRequestException>(),   // what counts as transient
        MaxRetryAttempts = 3,
        BackoffType = DelayBackoffType.Exponential,
        Delay = TimeSpan.FromMilliseconds(50),       // 50, 100, 200 ms
        UseJitter = false,                           // true in production: spreads retries of many clients
        OnRetry = args =>
        {
            Console.WriteLine($"  retry #{args.AttemptNumber + 1} after {args.RetryDelay.TotalMilliseconds} ms ({args.Outcome.Exception!.Message})");
            return default;
        },
    })
    .Build();

int calls = 0;
var result = await retry.ExecuteAsync(async ct =>
{
    calls++;
    await Task.Yield();
    if (calls < 3) throw new HttpRequestException($"connection reset (call {calls})");
    return "stock = 42";
});
Console.WriteLine($"1. retry: {result} after {calls} calls");

// ---- 2. Timeout: cancels the attempt through its CancellationToken -----------------------
var timeout = new ResiliencePipelineBuilder().AddTimeout(TimeSpan.FromMilliseconds(100)).Build();
try
{
    await timeout.ExecuteAsync(async ct => await Task.Delay(TimeSpan.FromSeconds(5), ct));   // honors ct
}
catch (TimeoutRejectedException ex)
{
    Console.WriteLine($"2. timeout: {ex.GetType().Name} ({ex.Timeout.TotalMilliseconds} ms)");
}

// ---- 3. Circuit breaker -----------------------------------------------------------------
var breaker = new ResiliencePipelineBuilder()
    .AddCircuitBreaker(new CircuitBreakerStrategyOptions
    {
        ShouldHandle = new PredicateBuilder().Handle<HttpRequestException>(),
        FailureRatio = 0.5,                              // open when >= 50% of calls fail...
        MinimumThroughput = 4,                           // ...among at least 4 calls...
        SamplingDuration = TimeSpan.FromSeconds(10),     // ...in a 10 s window
        BreakDuration = TimeSpan.FromMilliseconds(500),  // stay open for 500 ms (the minimum Polly accepts)
        OnOpened = _ => { Console.WriteLine("   -> circuit OPEN"); return default; },
        OnHalfOpened = _ => { Console.WriteLine("   -> circuit HALF-OPEN (one trial call allowed)"); return default; },
        OnClosed = _ => { Console.WriteLine("   -> circuit CLOSED"); return default; },
    })
    .Build();

bool dependencyHealthy = false;
Console.WriteLine("3. circuit breaker:");
for (int i = 1; i <= 6; i++) await Call(i);
await Task.Delay(600);                                   // break duration elapses
dependencyHealthy = true;
await Call(7);
await Call(8);

async Task Call(int i)
{
    try
    {
        await breaker.ExecuteAsync(async ct =>
        {
            await Task.Yield();
            if (!dependencyHealthy) throw new HttpRequestException("503");
        });
        Console.WriteLine($"   call {i}: ok");
    }
    catch (BrokenCircuitException) { Console.WriteLine($"   call {i}: rejected immediately (circuit open)"); }
    catch (HttpRequestException) { Console.WriteLine($"   call {i}: failed"); }
}

// ---- 4. Fallback + retry + timeout, composed (generic pipeline with a result type) --------
var composed = new ResiliencePipelineBuilder<string>()
    .AddFallback(new()
    {
        ShouldHandle = new PredicateBuilder<string>().Handle<Exception>(),
        FallbackAction = _ => Outcome.FromResultAsValueTask("price from cache: 1.40"),
    })
    .AddRetry(new() { MaxRetryAttempts = 2, Delay = TimeSpan.FromMilliseconds(10), ShouldHandle = new PredicateBuilder<string>().Handle<TimeoutRejectedException>() })
    .AddTimeout(TimeSpan.FromMilliseconds(50))           // innermost: per attempt
    .Build();
int attempts = 0;
var price = await composed.ExecuteAsync(async ct => { attempts++; await Task.Delay(1000, ct); return "price: 1.50"; });
Console.WriteLine($"4. composed: '{price}' after {attempts} attempts");
```

```console
$ dotnet run polly-basics.cs
  retry #1 after 50 ms (connection reset (call 1))
  retry #2 after 100 ms (connection reset (call 2))
1. retry: stock = 42 after 3 calls
2. timeout: TimeoutRejectedException (100 ms)
3. circuit breaker:
   call 1: failed
   call 2: failed
   call 3: failed
   -> circuit OPEN
   call 4: failed
   call 5: rejected immediately (circuit open)
   call 6: rejected immediately (circuit open)
   -> circuit HALF-OPEN (one trial call allowed)
   -> circuit CLOSED
   call 7: ok
   call 8: ok
4. composed: 'price from cache: 1.40' after 3 attempts
```

Polly validates options when the pipeline is built: a first version of this example used a 300 ms break duration and failed at startup with *"The field BreakDuration must be between 00:00:00.5000000 and 1.00:00:00"*.

Reading the circuit breaker output: the first four calls failed, and after the fourth the breaker had seen 4 calls (the minimum throughput) with a 100% failure ratio, so it opened. Calls 5 and 6 were **rejected without touching the dependency**, which is the whole point: a failing service gets time to recover, and callers fail in microseconds instead of waiting for timeouts. After the break duration, the next call was let through as a trial; it succeeded and the circuit closed.

The composed pipeline shows the layering: each attempt is cut at 50 ms by the inner timeout, the retry treats `TimeoutRejectedException` as transient and tries twice more, and when all three attempts have failed the outer fallback returns the cached value.

### Hedging

Retries help when a call **fails**. **Hedging** helps when a call is **slow**: after a delay it starts a second attempt in parallel (to the same or another endpoint) and uses whichever finishes first, cancelling the others. It trades extra load for lower tail latency, so use it only for idempotent operations.

```csharp
// file: hedging.cs
#:package Polly.Core@8.9.1
using Polly;
using Polly.Hedging;

var pipeline = new ResiliencePipelineBuilder<string>()
    .AddHedging(new HedgingStrategyOptions<string>
    {
        MaxHedgedAttempts = 2,
        Delay = TimeSpan.FromMilliseconds(100),          // start a hedge if no answer within 100 ms
        OnHedging = args => { Console.WriteLine($"hedging: starting attempt {args.AttemptNumber + 1}"); return default; },
    })
    .Build();

int attempt = 0;
var answer = await pipeline.ExecuteAsync(async ct =>
{
    int me = attempt++;
    try
    {
        // The first replica is stuck in a GC pause; the second one answers quickly.
        await Task.Delay(me == 0 ? 2000 : 20, ct);
        return $"answer from attempt {me}";
    }
    catch (OperationCanceledException)
    {
        Console.WriteLine($"attempt {me} cancelled (a faster attempt won)");
        throw;
    }
});
Console.WriteLine(answer);
```

```console
$ dotnet run hedging.cs
hedging: starting attempt 1
attempt 0 cancelled (a faster attempt won)
answer from attempt 1
```

### Resilience for `HttpClient`: the standard handler

`Microsoft.Extensions.Http.Resilience` plugs Polly into `IHttpClientFactory`. One line, `AddStandardResilienceHandler()`, adds this pipeline (outermost first):

| # | Strategy | Default |
|---|---|---|
| 1 | Rate limiter | 1,000 concurrent requests, no queue |
| 2 | Total request timeout | 30 s (including all retries) |
| 3 | Retry | 3 retries, exponential backoff with jitter, base delay 2 s |
| 4 | Circuit breaker | Opens at 10% failures, minimum 100 requests in a 30 s window; breaks for 5 s |
| 5 | Attempt timeout | 10 s per attempt |

Retry and circuit breaker handle HTTP 5xx, 408, 429, `HttpRequestException` and `TimeoutRejectedException`. That is exactly what Aspire's service defaults apply to **every** `HttpClient` through `ConfigureHttpClientDefaults` ([section 3](#3-aspire-orchestrating-the-orders-system-locally)).

The demo below runs a deliberately flaky server and calls it through a client with the standard handler (with shorter delays so the demo is fast). A small `DelegatingHandler` registered *after* the resilience handler sits inside the pipeline and sees every individual attempt:

```csharp
// file: http-resilience.cs
#:sdk Microsoft.NET.Sdk.Web
#:package Microsoft.Extensions.Http.Resilience@11.0.1
#:property PublishAot=false
using Microsoft.Extensions.Http.Resilience;

// ---- A flaky dependency: GET /stock fails twice out of three; POST /orders always fails -----
int requestNo = 0;
var server = WebApplication.CreateSlimBuilder();
server.WebHost.UseUrls("http://127.0.0.1:50930");
server.Logging.ClearProviders();
var serverApp = server.Build();
serverApp.MapGet("/stock", () => ++requestNo % 3 == 0 ? Results.Ok("42") : Results.StatusCode(503));
serverApp.MapPost("/orders", () => Results.StatusCode(503));
serverApp.MapGet("/slow", async () => { await Task.Delay(2000); return "late"; });
await serverApp.StartAsync();

// ---- The client --------------------------------------------------------------------------------
var builder = Host.CreateApplicationBuilder();
builder.Logging.ClearProviders();
builder.Services.AddTransient<AttemptLogger>();
var inventory = builder.Services.AddHttpClient("inventory", c => c.BaseAddress = new Uri("http://127.0.0.1:50930"));
inventory.AddStandardResilienceHandler(o =>
    {
        o.Retry.Delay = TimeSpan.FromMilliseconds(50);   // default 2 s
        o.Retry.UseJitter = false;
        o.Retry.DisableForUnsafeHttpMethods();           // never retry POST/PUT/PATCH/DELETE automatically
        o.AttemptTimeout.Timeout = TimeSpan.FromMilliseconds(500);
        o.CircuitBreaker.SamplingDuration = TimeSpan.FromSeconds(5);   // must be >= 2 x attempt timeout
        o.CircuitBreaker.MinimumThroughput = 5;
        o.CircuitBreaker.FailureRatio = 0.5;
    });
inventory.AddHttpMessageHandler<AttemptLogger>();       // added after: inside the pipeline, sees each attempt
using var host = builder.Build();
var http = host.Services.GetRequiredService<IHttpClientFactory>().CreateClient("inventory");

Console.WriteLine("GET /stock (retried until it succeeds):");
Console.WriteLine($"  result: {await http.GetStringAsync("/stock")}");

Console.WriteLine("POST /orders (not retried: unsafe method):");
var post = await http.PostAsync("/orders", null);
Console.WriteLine($"  result: {(int)post.StatusCode}");

Console.WriteLine("GET /slow (attempt timeout 500 ms):");
try { await http.GetStringAsync("/slow"); }
catch (Exception ex) { Console.WriteLine($"  result: {ex.GetType().Name}"); }

Console.WriteLine("GET /stock again, three times:");
for (int i = 0; i < 3; i++)
{
    try { Console.WriteLine($"  result: {await http.GetStringAsync("/stock")}"); }
    catch (Exception ex) { Console.WriteLine($"  result: {ex.GetType().Name}"); }
}

await serverApp.StopAsync();

class AttemptLogger : DelegatingHandler
{
    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken ct)
    {
        try
        {
            var response = await base.SendAsync(request, ct);
            Console.WriteLine($"    attempt {request.Method} {request.RequestUri!.AbsolutePath} -> {(int)response.StatusCode}");
            return response;
        }
        catch (OperationCanceledException)
        {
            Console.WriteLine($"    attempt {request.Method} {request.RequestUri!.AbsolutePath} -> cancelled by attempt timeout");
            throw;
        }
    }
}
```

```console
$ dotnet run http-resilience.cs
GET /stock (retried until it succeeds):
    attempt GET /stock -> 503
    attempt GET /stock -> 503
    attempt GET /stock -> 200
  result: "42"
POST /orders (not retried: unsafe method):
    attempt POST /orders -> 503
  result: 503
GET /slow (attempt timeout 500 ms):
    attempt GET /slow -> cancelled by attempt timeout
  result: BrokenCircuitException
GET /stock again, three times:
  result: BrokenCircuitException
  result: BrokenCircuitException
  result: BrokenCircuitException
```

Step by step:

1. `GET /stock` failed twice with 503 and succeeded on the third attempt; the caller saw only the success.
2. `POST /orders` was tried **once**: `DisableForUnsafeHttpMethods()` stops the handler from retrying requests that are not idempotent. Without it, a POST that timed out *after* the server committed would create a duplicate order.
3. `GET /slow` hit the 500 ms attempt timeout. The retry would have tried again, but the circuit breaker had now seen 5 requests (its minimum throughput) with 4 failures (three 503s and one timeout), above the 50% failure ratio, so it **opened**, and the retry got a `BrokenCircuitException`.
4. The breaker is part of the client's pipeline, so it is shared by **all endpoints** of the `inventory` client: the next `GET /stock` calls are rejected without reaching the server, for the 5 s break duration. That is usually right (the whole dependency is sick), but if one endpoint is much flakier than the others, give it its own named client, or use the hedging handler, which keeps one breaker per authority.

Customizing beyond the standard handler:

```csharp
// A fully custom pipeline for one client
services.AddHttpClient<PaymentsClient>()
    .AddResilienceHandler("payments", (pipeline, context) =>
    {
        pipeline.AddTimeout(TimeSpan.FromSeconds(10));                       // total
        pipeline.AddRetry(new HttpRetryStrategyOptions { MaxRetryAttempts = 2, ShouldRetryAfterHeader = true });
        pipeline.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions { FailureRatio = 0.2, MinimumThroughput = 20 });
        pipeline.AddTimeout(TimeSpan.FromSeconds(2));                        // per attempt
    });

// Replace the defaults applied by Aspire's ConfigureHttpClientDefaults for one client
services.AddHttpClient("search").RemoveAllResilienceHandlers().AddStandardHedgingHandler();

// Bind options from configuration ("Resilience:Inventory" section) so they can change without a rebuild
services.AddHttpClient("inventory").AddStandardResilienceHandler(builder.Configuration.GetSection("Resilience:Inventory"));
```

Rules of thumb:

- **Add one resilience handler per client**; do not stack them (the docs warn about this). Use `AddResilienceHandler` for custom combinations.
- **Retry only idempotent operations**, or make the operation idempotent with an idempotency key header that the server de-duplicates.
- **Budget the timeouts**: attempt timeout × attempts + delays must fit in the total timeout, and the total must fit in *your* caller's timeout.
- **Use jitter** in production so that a thousand clients do not retry in lockstep.
- **Polly pipelines outside `HttpClient`** (database calls, SDK clients) can be registered by name with `services.AddResiliencePipeline("db", b => ...)` and resolved with `ResiliencePipelineProvider<string>`; they get telemetry (metrics and logs for every retry and breaker state change) automatically.

---

## 6. Caching: IDistributedCache, Redis and HybridCache

.NET has three caching abstractions, and they build on each other:

| Abstraction | Where data lives | Shared between instances | Package |
|---|---|---|---|
| `IMemoryCache` | Process memory, as objects | No | built in (`Microsoft.Extensions.Caching.Memory`) |
| `IDistributedCache` | External store (Redis, SQL Server, Postgres ...), as `byte[]` | Yes | `Microsoft.Extensions.Caching.StackExchangeRedis` and others |
| **`HybridCache`** | L1 in memory + optional L2 `IDistributedCache`, typed values | L2 is shared | `Microsoft.Extensions.Caching.Hybrid` (GA since .NET 9) |

**Output caching** (whole HTTP responses, with tag-based eviction, optionally stored in Redis) is an ASP.NET Core middleware covered in [guide 07](07-aspnet-core.md). This section is about caching *data* inside services.

`HybridCache` is the one to use in new code. It fixes the three classic problems of hand-written cache-aside code:

- **Stampede protection**: when 100 concurrent requests miss the same key, only **one** runs the factory (the database query); the others wait for its result.
- **Two levels**: hot entries are served from local memory without a network round trip; the distributed L2 makes the value available to other instances and survives restarts of one instance.
- **Serialization and types**: you get and set typed values (`System.Text.Json` by default, pluggable), not `byte[]`.

```csharp
// file: caching.cs
#:package Microsoft.Extensions.Caching.Hybrid@11.0.1
#:package Microsoft.Extensions.Caching.StackExchangeRedis@11.0.0
#:package Testcontainers.Redis@4.17.0
#:package Microsoft.Extensions.DependencyInjection@11.0.0
#:property PublishAot=false
using Microsoft.Extensions.Caching.Distributed;
using Microsoft.Extensions.Caching.Hybrid;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging.Abstractions;
using Testcontainers.Redis;

await using var redis = new RedisBuilder("redis:8.2-alpine").WithLogger(NullLogger.Instance).Build();
await redis.StartAsync();

// Two "instances" of the orders service: separate DI containers, same Redis.
var instanceA = BuildInstance();
var instanceB = BuildInstance();

// ---- IDistributedCache: bytes/strings with expirations ---------------------------------------
var distributed = instanceA.GetRequiredService<IDistributedCache>();
await distributed.SetStringAsync("greeting", "hello", new DistributedCacheEntryOptions
{
    AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10),   // hard limit
    SlidingExpiration = TimeSpan.FromMinutes(2),                  // extended on every read
});
Console.WriteLine($"IDistributedCache: {await distributed.GetStringAsync("greeting")}, missing: {await distributed.GetStringAsync("nope") ?? "null"}");

// ---- HybridCache: stampede protection ----------------------------------------------------------
var cacheA = instanceA.GetRequiredService<HybridCache>();
int dbQueries = 0;
async ValueTask<OrderDto> LoadOrder(Guid id, CancellationToken ct)
{
    Interlocked.Increment(ref dbQueries);
    await Task.Delay(200, ct);                             // a slow database query
    return new OrderDto(id, "Paid", 42.50m);
}

var id = Guid.Parse("0193a5f0-0000-7000-8000-000000000001");
var concurrent = await Task.WhenAll(Enumerable.Range(0, 50).Select(_ =>
    cacheA.GetOrCreateAsync($"order:{id}", ct => LoadOrder(id, ct), tags: ["orders"]).AsTask()));
Console.WriteLine($"50 concurrent reads -> {concurrent.Distinct().Count()} distinct value, {dbQueries} database query");

// ---- L2: instance B finds the value in Redis without querying the database ----------------------
var cacheB = instanceB.GetRequiredService<HybridCache>();
var fromB = await cacheB.GetOrCreateAsync($"order:{id}", ct => LoadOrder(id, ct));
Console.WriteLine($"instance B got {fromB.Status} -> database queries still {dbQueries}");

// ---- Invalidation: by key and by tag ---------------------------------------------------------------
await cacheA.RemoveAsync($"order:{id}");
await cacheA.GetOrCreateAsync($"order:{id}", ct => LoadOrder(id, ct), tags: ["orders", $"customer:ann"]);
Console.WriteLine($"after RemoveAsync and a new read: database queries = {dbQueries}");
await cacheA.RemoveByTagAsync("customer:ann");
await cacheA.GetOrCreateAsync($"order:{id}", ct => LoadOrder(id, ct));
Console.WriteLine($"after RemoveByTagAsync and a new read on A: database queries = {dbQueries}");
await cacheB.GetOrCreateAsync($"order:{id}", ct => LoadOrder(id, ct));
Console.WriteLine($"read on B: database queries = {dbQueries} (B answered from its own memory)");

// ---- Per-entry options ------------------------------------------------------------------------------
var shortLived = new HybridCacheEntryOptions
{
    Expiration = TimeSpan.FromSeconds(30),                 // L2 (and default L1) lifetime
    LocalCacheExpiration = TimeSpan.FromSeconds(5),        // keep L1 shorter to limit staleness across instances
};
await cacheA.SetAsync("stock:PEN", 100, shortLived);
Console.WriteLine($"stock:PEN = {await cacheB.GetOrCreateAsync("stock:PEN", _ => ValueTask.FromResult(-1))}");

IServiceProvider BuildInstance()
{
    var services = new ServiceCollection();
    services.AddStackExchangeRedisCache(o => { o.Configuration = redis.GetConnectionString(); o.InstanceName = "orders:"; });
    services.AddHybridCache(o =>
    {
        o.DefaultEntryOptions = new HybridCacheEntryOptions { Expiration = TimeSpan.FromMinutes(5), LocalCacheExpiration = TimeSpan.FromMinutes(1) };
        o.MaximumPayloadBytes = 1024 * 1024;
    });
    return services.BuildServiceProvider();
}

public record OrderDto(Guid Id, string Status, decimal Total);
```

```console
$ dotnet run caching.cs
IDistributedCache: hello, missing: null
50 concurrent reads -> 1 distinct value, 1 database query
instance B got Paid -> database queries still 1
after RemoveAsync and a new read: database queries = 2
after RemoveByTagAsync and a new read on A: database queries = 3
read on B: database queries = 3 (B answered from its own memory)
stock:PEN = 100
```

Reading the output:

- **Stampede protection**: 50 concurrent `GetOrCreateAsync` calls for the same key ran the factory once. With the classic "get; if null, load and set" pattern you would have sent 50 identical queries to the database at the worst possible moment (right after a deploy or a cache flush).
- **L2 sharing**: instance B had an empty memory cache but found the entry in Redis, so it did not query the database.
- **Tags**: `RemoveByTagAsync("customer:ann")` invalidated every entry tagged with that customer, so the next read on A ran the factory again.
- **But instance B still answered from its own L1 memory** without querying: invalidation on one instance does not reach the in-memory copies of other instances. B's copy will expire after its `LocalCacheExpiration` (1 minute here).
- `SetAsync` writes without a factory (for example right after an update); `GetOrCreateAsync` on instance B returned the stored value and did not call its factory.

What `HybridCache` does **not** do for you:

- **Cross-instance L1 invalidation.** `RemoveAsync` on instance A clears A's memory and Redis, but instance B's in-memory copy lives until its `LocalCacheExpiration`. Keep L1 lifetimes short for data that changes, or skip L1 for such entries (`Flags = HybridCacheEntryFlags.DisableLocalCache`).
- **Consistency with the database.** Cache-aside is eventually consistent. Invalidate (or update) after a successful write, and accept a short window of stale reads, or do not cache that data.
- **Unbounded keys.** Use keys you can rebuild and invalidate (`order:{id}`), never keys built from arbitrary user input.

In Aspire, the Redis client integration plus `AddHybridCache()` is all the setup ([section 3](#3-aspire-orchestrating-the-orders-system-locally)): `builder.AddRedisDistributedCache("cache")` registers the `IDistributedCache` that `HybridCache` picks up as L2. Redis itself is also more than a cache: `IConnectionMultiplexer` (from `StackExchange.Redis`, or `builder.AddRedisClient("cache")` in Aspire) gives you pub/sub, distributed locks, rate-limit counters, streams and sorted sets.

---

## 7. Messaging: RabbitMQ, Kafka and Azure Service Bus

### Why messages

With messaging, the orders service does not *call* shipping; it *publishes* `OrderPlaced` and moves on. The broker stores the message until shipping (and anyone else interested) processes it. That gives:

- **Temporal decoupling**: shipping can be down for maintenance; messages wait.
- **Load leveling**: a burst of orders becomes a queue that consumers drain at their own pace.
- **Fan-out**: billing, analytics and email can subscribe later without changing the publisher.

The price: eventual consistency, at-least-once delivery (duplicates), ordering only within limits, and a broker to operate.

| Broker | Model | Strengths | .NET client |
|---|---|---|---|
| **RabbitMQ** | Exchanges route messages to queues; consumers take messages off queues | Flexible routing, per-message acks, dead-lettering, easy to run | `RabbitMQ.Client` 7.x |
| **Apache Kafka** | Append-only partitioned **log**; consumers track their own offsets | Very high throughput, replay, long retention, ordering per partition, stream processing | `Confluent.Kafka` |
| **Azure Service Bus** | Managed queues and topics/subscriptions | Sessions (ordered groups), scheduled messages, dead-letter queues, transactions, no ops | `Azure.Messaging.ServiceBus` |
| Amazon SQS/SNS, Google Pub/Sub, NATS, Redis Streams | various | | official SDKs |

Message vocabulary used below: a **command** asks one receiver to do something (`ShipOrder`); an **event** states that something happened (`OrderPlaced`) and can have many subscribers.

### RabbitMQ with the async client (v7)

`RabbitMQ.Client` 7 (Apache-2.0 / MPL-2.0) rewrote the API to be fully asynchronous: `CreateConnectionAsync`, `CreateChannelAsync` (channels were called `IModel` in v6), `BasicPublishAsync`, and `AsyncEventingBasicConsumer` with a `ReceivedAsync` event. Publisher confirms are now an option of the channel, and v7 has built-in OpenTelemetry tracing (that is what produced the `publish`/`deliver` spans in [section 3](#3-aspire-orchestrating-the-orders-system-locally)).

The demo sets up a topic exchange with two queues and a dead-letter exchange, publishes with confirms, and consumes with manual acknowledgements, rejecting a poison message:

```csharp
// file: rabbitmq.cs
#:package RabbitMQ.Client@7.3.0
#:package Testcontainers.RabbitMq@4.17.0
#:property PublishAot=false
using System.Text;
using System.Text.Json;
using Microsoft.Extensions.Logging.Abstractions;
using RabbitMQ.Client;
using RabbitMQ.Client.Events;
using RabbitMQ.Client.Exceptions;
using Testcontainers.RabbitMq;

await using var broker = new RabbitMqBuilder("rabbitmq:4.2-management-alpine").WithLogger(NullLogger.Instance).Build();
await broker.StartAsync();

var factory = new ConnectionFactory { Uri = new Uri(broker.GetConnectionString()), ClientProvidedName = "orders-demo" };
await using var connection = await factory.CreateConnectionAsync();

// ---- Topology: declare idempotently at startup (publisher and consumers may both do it) ---------
await using (var setup = await connection.CreateChannelAsync())
{
    await setup.ExchangeDeclareAsync("orders", ExchangeType.Topic, durable: true);
    await setup.ExchangeDeclareAsync("orders.dlx", ExchangeType.Fanout, durable: true);
    await setup.QueueDeclareAsync("orders.dead-letters", durable: true, exclusive: false, autoDelete: false);
    await setup.QueueBindAsync("orders.dead-letters", "orders.dlx", routingKey: "");

    await setup.QueueDeclareAsync("shipping", durable: true, exclusive: false, autoDelete: false,
        arguments: new Dictionary<string, object?>
        {
            ["x-queue-type"] = "quorum",                 // replicated queue type, recommended for durability
            ["x-dead-letter-exchange"] = "orders.dlx",   // rejected messages go here
        });
    await setup.QueueBindAsync("shipping", "orders", routingKey: "order.placed.*");   // placed orders, any region

    await setup.QueueDeclareAsync("analytics", durable: true, exclusive: false, autoDelete: false);
    await setup.QueueBindAsync("analytics", "orders", routingKey: "order.#");          // everything about orders
}

// ---- Publisher with confirms: each BasicPublishAsync waits until the broker has the message --------
var publisherOptions = new CreateChannelOptions(publisherConfirmationsEnabled: true, publisherConfirmationTrackingEnabled: true);
await using (var publisher = await connection.CreateChannelAsync(publisherOptions))
{
    async Task Publish(string routingKey, object message, string messageId)
    {
        var props = new BasicProperties
        {
            MessageId = messageId,                       // lets consumers de-duplicate (section 8)
            ContentType = "application/json",
            DeliveryMode = DeliveryModes.Persistent,
            Type = message.GetType().Name,
        };
        await publisher.BasicPublishAsync("orders", routingKey, mandatory: true, props, JsonSerializer.SerializeToUtf8Bytes(message));
        Console.WriteLine($"published {routingKey} ({messageId}), confirmed");
    }

    await Publish("order.placed.eu", new OrderPlaced(1, 30m), "m-1");
    await Publish("order.placed.us", new OrderPlaced(2, -5m), "m-2");     // invalid total: a poison message
    await Publish("order.cancelled", new OrderCancelled(1), "m-3");
    try
    {
        await Publish("invoice.paid", new OrderCancelled(9), "m-4");     // no queue matches this key
    }
    catch (PublishException ex)
    {
        Console.WriteLine($"unroutable message returned by the broker (IsReturn={ex.IsReturn})");
    }
}

// ---- Consumer: manual acks, prefetch, reject poison messages to the DLX -------------------------
await using var channel = await connection.CreateChannelAsync();
await channel.BasicQosAsync(prefetchSize: 0, prefetchCount: 10, global: false);   // at most 10 unacked messages in flight
var done = new TaskCompletionSource();
int handled = 0;
var consumer = new AsyncEventingBasicConsumer(channel);
consumer.ReceivedAsync += async (_, delivery) =>
{
    var evt = JsonSerializer.Deserialize<OrderPlaced>(delivery.Body.Span)!;
    if (evt.Total < 0)
    {
        Console.WriteLine($"shipping: rejecting {delivery.BasicProperties.MessageId} (invalid total), redelivered={delivery.Redelivered}");
        await channel.BasicRejectAsync(delivery.DeliveryTag, requeue: false);   // -> dead-letter exchange
    }
    else
    {
        Console.WriteLine($"shipping: shipping order {evt.OrderId} ({delivery.RoutingKey})");
        await channel.BasicAckAsync(delivery.DeliveryTag, multiple: false);
    }
    if (++handled == 2) done.SetResult();
};
string tag = await channel.BasicConsumeAsync("shipping", autoAck: false, consumer);
await done.Task;
await channel.BasicCancelAsync(tag);

// Pull the other queues to show where messages ended up
foreach (var queue in new[] { "analytics", "orders.dead-letters" })
{
    var keys = new List<string>();
    while (await channel.BasicGetAsync(queue, autoAck: true) is { } msg) keys.Add($"{msg.RoutingKey}:{msg.BasicProperties.MessageId}");
    Console.WriteLine($"{queue}: {string.Join(", ", keys)}");
}

record OrderPlaced(int OrderId, decimal Total);
record OrderCancelled(int OrderId);
```

```console
$ dotnet run rabbitmq.cs
published order.placed.eu (m-1), confirmed
published order.placed.us (m-2), confirmed
published order.cancelled (m-3), confirmed
unroutable message returned by the broker (IsReturn=True)
shipping: shipping order 1 (order.placed.eu)
shipping: rejecting m-2 (invalid total), redelivered=False
analytics: order.placed.eu:m-1, order.placed.us:m-2, order.cancelled:m-3
orders.dead-letters: order.placed.us:m-2
```

Notes:

- **Publisher confirms** make "published" mean "the broker has stored it". Without them a publish can be lost silently if the connection drops. With `publisherConfirmationTrackingEnabled: true`, `BasicPublishAsync` completes only after the confirm, and throws `PublishException` for nacks and for **mandatory** messages that no queue accepted (as with `invoice.paid`).
- **Manual acks** (`autoAck: false`) mean a message is removed only after the consumer finished. If the consumer crashes first, RabbitMQ redelivers it (with `Redelivered = true`): this is **at-least-once** delivery, the reason consumers must be idempotent.
- **Prefetch** (`BasicQos`) bounds how many unacknowledged messages a consumer holds; without it, one consumer can grab the whole queue.
- **Dead-lettering**: `BasicRejectAsync(requeue: false)` sent the poison message to `orders.dlx`. Requeueing a message that can never succeed creates an infinite loop; quorum queues also support `x-delivery-limit` to dead-letter after N redeliveries automatically.
- One **connection** per process (long-lived, thread-safe); one **channel** per thread/consumer (channels are not meant to be shared for concurrent publishing).

### Kafka with Confluent.Kafka

Kafka is a different animal: a topic is a set of **partitions**, each an ordered, durable log. Producers append; messages with the same **key** go to the same partition, so they keep their order. Consumers in a **consumer group** split the partitions among themselves and **commit offsets** to remember their position; another group can read the same data independently, or replay it from the beginning.

```csharp
// file: kafka.cs
#:package Confluent.Kafka@2.16.0
#:package Testcontainers.Kafka@4.17.0
using Confluent.Kafka;
using Confluent.Kafka.Admin;
using Microsoft.Extensions.Logging.Abstractions;
using Testcontainers.Kafka;

await using var kafka = new KafkaBuilder("confluentinc/cp-kafka:7.9.0").WithLogger(NullLogger.Instance).Build();
await kafka.StartAsync();
string bootstrap = kafka.GetBootstrapAddress();

using (var admin = new AdminClientBuilder(new AdminClientConfig { BootstrapServers = bootstrap }).Build())
    await admin.CreateTopicsAsync([new TopicSpecification { Name = "order-events", NumPartitions = 3, ReplicationFactor = 1 }]);

// ---- Producer: idempotent, waits for all in-sync replicas -------------------------------------
var producerConfig = new ProducerConfig
{
    BootstrapServers = bootstrap,
    Acks = Acks.All,
    EnableIdempotence = true,        // no duplicates or reordering caused by producer retries
};
using (var producer = new ProducerBuilder<string, string>(producerConfig)
    .SetLogHandler((_, log) => { })            // librdkafka logs to stderr by default; route to ILogger in real code
    .Build())
{
    var events = new (string Key, string Value)[]
    {
        ("order-1", "placed"), ("order-2", "placed"), ("order-1", "paid"),
        ("order-3", "placed"), ("order-1", "shipped"), ("order-2", "cancelled"),
    };
    foreach (var (key, value) in events)
    {
        var result = await producer.ProduceAsync("order-events", new Message<string, string> { Key = key, Value = value });
        Console.WriteLine($"produced {key}:{value,-9} -> partition {result.Partition.Value}, offset {result.Offset.Value}");
    }
}

// ---- Consumer group: reads all partitions (it is the only member), commits offsets ----------------
var consumerConfig = new ConsumerConfig
{
    BootstrapServers = bootstrap,
    GroupId = "shipping",
    AutoOffsetReset = AutoOffsetReset.Earliest,      // new group: start from the beginning
    EnableAutoCommit = false,                        // commit only after processing
};
using var consumer = new ConsumerBuilder<string, string>(consumerConfig).SetLogHandler((_, log) => { }).Build();
consumer.Subscribe("order-events");
var perKey = new SortedDictionary<string, List<string>>();
for (int received = 0; received < 6;)
{
    var cr = consumer.Consume(TimeSpan.FromSeconds(10));
    if (cr is null) continue;
    (perKey.TryGetValue(cr.Message.Key, out var list) ? list : perKey[cr.Message.Key] = []).Add(cr.Message.Value);
    consumer.Commit(cr);                             // at-least-once: commit after handling
    received++;
}
foreach (var (key, values) in perKey) Console.WriteLine($"{key}: {string.Join(" -> ", values)}");
consumer.Close();
```

```console
$ dotnet run kafka.cs
produced order-1:placed    -> partition 1, offset 0
produced order-2:placed    -> partition 0, offset 0
produced order-1:paid      -> partition 1, offset 1
produced order-3:placed    -> partition 2, offset 0
produced order-1:shipped   -> partition 1, offset 2
produced order-2:cancelled -> partition 0, offset 1
order-1: placed -> paid -> shipped
order-2: placed -> cancelled
order-3: placed
```

The native client (librdkafka) writes its own log lines to stderr, such as *"Failed to acquire idempotence PID from broker ... Coordinator load in progress: retrying"* right after the broker starts; the example silences them with `SetLogHandler`, and real code forwards them to `ILogger`.

All events of `order-1` landed in the same partition and were consumed in the order they were produced; ordering across different keys is not guaranteed, and does not need to be. Kafka points to keep in mind:

- **Commit after processing** for at-least-once; commit before processing gives at-most-once. Exactly-once processing needs Kafka transactions plus idempotent sinks, or (more commonly) idempotent consumers.
- **Partitions cap parallelism**: a group can have at most one active consumer per partition.
- `Consume` is a blocking call; run consumers in a `BackgroundService` on a dedicated thread (`Task.Run` / `LongRunning`), not on the thread pool's async path.
- Aspire has `AddKafka("kafka")` (hosting, with a Kafka UI option) and `builder.AddKafkaProducer<string, string>("kafka")` / `AddKafkaConsumer` (client integrations).

### Azure Service Bus (not run)

Azure Service Bus is a managed broker, so this example was **not run** here (it needs an Azure namespace; there is also an emulator container, and Aspire can start it with `AddAzureServiceBus("sb").RunAsEmulator()`). The shape of the code:

```csharp
// Azure.Messaging.ServiceBus 7.21.0
await using var client = new ServiceBusClient("<namespace>.servicebus.windows.net", new DefaultAzureCredential());

// Send to a topic
await using var sender = client.CreateSender("order-events");
await sender.SendMessageAsync(new ServiceBusMessage(BinaryData.FromObjectAsJson(new OrderPlaced(1, 30m)))
{
    MessageId = "m-1",                 // duplicate detection (if enabled on the entity)
    SessionId = "order-1",             // FIFO per session
    Subject = nameof(OrderPlaced),
});

// Receive from a subscription with a processor (handles concurrency, lock renewal, settlement)
await using var processor = client.CreateProcessor("order-events", "shipping", new ServiceBusProcessorOptions
{
    AutoCompleteMessages = false,
    MaxConcurrentCalls = 8,
});
processor.ProcessMessageAsync += async args =>
{
    var evt = args.Message.Body.ToObjectFromJson<OrderPlaced>();
    await ShipAsync(evt, args.CancellationToken);
    await args.CompleteMessageAsync(args.Message);              // or AbandonMessageAsync / DeadLetterMessageAsync
};
processor.ProcessErrorAsync += args => { Console.WriteLine(args.Exception); return Task.CompletedTask; };
await processor.StartProcessingAsync();
```

### Messaging frameworks: MassTransit, Wolverine, NServiceBus

Raw clients make you write topology, serialization, retries, dead-lettering, outbox, sagas and telemetry yourself. Frameworks give you all of that behind a "message handler" programming model, and let you switch brokers. **Check the license first**; this space changed in 2025:

| Framework | License (December 2026) | Notes |
|---|---|---|
| **MassTransit** | **v9 (current, 9.3) is commercial**: the NuGet package states "MassTransit is a commercial product that must be licensed" (Massient, Inc.). **v8 remains open source (Apache 2.0)** and still gets fixes for now | Very popular; RabbitMQ, Azure Service Bus, Amazon SQS, Kafka riders, in-memory; sagas (state machines), outbox, scheduling |
| **Wolverine** (`WolverineFx`, 6.x) | **MIT** (JasperFx; commercial support and add-ons available) | Mediator + messaging in one; durable inbox/outbox with EF Core or Marten; code-generated handlers; RabbitMQ, Azure Service Bus, SQS, Kafka |
| **NServiceBus** (10.x) | **Commercial** (Particular Software): free for development, a free Community tier (3 endpoints, 10,000 messages/day), small-business program, otherwise priced per endpoint | The most mature; sagas, outbox, recoverability, ServicePulse/ServiceInsight tooling |
| **Brighter**, **Rebus**, **DotNetCore.CAP** | Open source (MIT / MIT / MIT) | Lighter alternatives; CAP focuses on outbox + event bus |

A MassTransit consumer, to show the programming model (**not run**, because v9 requires a license key):

```csharp
builder.Services.AddMassTransit(x =>
{
    x.AddConsumer<OrderPlacedConsumer>();
    x.AddEntityFrameworkOutbox<OrdersDb>(o => o.UsePostgres().UseBusOutbox());   // transactional outbox
    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host(builder.Configuration.GetConnectionString("messaging"));
        cfg.UseMessageRetry(r => r.Exponential(5, TimeSpan.FromSeconds(1), TimeSpan.FromMinutes(1), TimeSpan.FromSeconds(5)));
        cfg.ConfigureEndpoints(context);                                          // queues and bindings by convention
    });
});

public class OrderPlacedConsumer(ILogger<OrderPlacedConsumer> log) : IConsumer<OrderPlaced>
{
    public async Task Consume(ConsumeContext<OrderPlaced> context)
    {
        log.LogInformation("Shipping {OrderId}", context.Message.OrderId);
        await context.Publish(new ShipmentCreated(context.Message.OrderId));
    }
}
```

The decision is mostly about cost and features versus control: a raw client plus the two patterns of the next section is enough for a handful of message types; a framework pays off with many handlers, sagas, multiple brokers or strict operational requirements.

---

## 8. The transactional outbox and idempotent consumers

### The dual-write problem

The Aspire example in [section 3](#3-aspire-orchestrating-the-orders-system-locally) saves the order and *then* publishes `OrderPlaced`. Those are two writes to two systems, and no transaction spans both:

| Failure | Result |
|---|---|
| Database commit succeeds, process crashes before publishing | Order exists, nobody ships it (lost event) |
| Publish first, then the database commit fails | Shipping ships an order that does not exist (phantom event) |
| Publish succeeds but the confirm is lost, publisher retries | The event is published twice (duplicate) |

Distributed transactions (two-phase commit) between a database and a broker are not available in practice. The standard solution has two halves:

- **Transactional outbox** (producer side): write the event into an `OutboxMessages` table **in the same database transaction** as the business change. A separate **dispatcher** reads unpublished rows, publishes them, and marks them as sent. The event is published *at least once* if and only if the order was committed.
- **Idempotent consumer** (consumer side): because the dispatcher can publish a message twice (crash after publish, before marking), the consumer records the IDs of processed messages (an **inbox**) in the same transaction as its own changes, and skips duplicates.

Together they give **effectively-once** processing on top of at-least-once delivery.

### A complete implementation with EF Core, PostgreSQL and RabbitMQ

```csharp
// file: outbox.cs
#:package Npgsql.EntityFrameworkCore.PostgreSQL@11.0.0
#:package RabbitMQ.Client@7.3.0
#:package Testcontainers.PostgreSql@4.17.0
#:package Testcontainers.RabbitMq@4.17.0
#:package Microsoft.Extensions.Hosting@11.0.0
#:property PublishAot=false
using System.Text.Json;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging.Abstractions;
using Npgsql;
using RabbitMQ.Client;
using Testcontainers.PostgreSql;
using Testcontainers.RabbitMq;

await using var pg = new PostgreSqlBuilder("postgres:18-alpine").WithLogger(NullLogger.Instance).Build();
await using var rabbit = new RabbitMqBuilder("rabbitmq:4.2-management-alpine").WithLogger(NullLogger.Instance).Build();
await Task.WhenAll(pg.StartAsync(), rabbit.StartAsync());

var dbOptions = new DbContextOptionsBuilder<AppDb>().UseNpgsql(pg.GetConnectionString()).Options;
await using (var db = new AppDb(dbOptions)) await db.Database.EnsureCreatedAsync();

var factory = new ConnectionFactory { Uri = new Uri(rabbit.GetConnectionString()) };
await using var connection = await factory.CreateConnectionAsync();
await using (var setup = await connection.CreateChannelAsync())
    await setup.QueueDeclareAsync("shipping", durable: true, exclusive: false, autoDelete: false);

// ---- 1. Place two orders: order + outbox message in ONE SaveChanges (one transaction) -------------
var orders = new OrderService(dbOptions);
var o1 = await orders.PlaceAsync("ann", 30m);
var o2 = await orders.PlaceAsync("bob", 12m);
Console.WriteLine($"placed 2 orders; unpublished outbox rows: {await Pending()}");

// ---- 2. Dispatcher crashes after publishing but before marking the rows as sent -------------------
var dispatcher = new OutboxDispatcher(dbOptions, connection);
try { await dispatcher.DispatchBatchAsync(simulateCrashAfterPublish: true); }
catch (InvalidOperationException ex) { Console.WriteLine($"dispatcher: {ex.Message}"); }
Console.WriteLine($"unpublished outbox rows after the crash: {await Pending()}");

// ---- 3. Dispatcher restarts and publishes the same rows again ----------------------------------------
int sent = await dispatcher.DispatchBatchAsync();
Console.WriteLine($"dispatcher: published {sent} messages; unpublished rows now: {await Pending()}");

// ---- 4. The consumer receives every message twice and must ship each order once -----------------------
var consumer = new ShippingConsumer(dbOptions);
await using (var channel = await connection.CreateChannelAsync())
{
    while (await channel.BasicGetAsync("shipping", autoAck: false) is { } delivery)
    {
        var result = await consumer.HandleAsync(Guid.Parse(delivery.BasicProperties.MessageId!), delivery.Body.ToArray());
        Console.WriteLine($"consumer: message {delivery.BasicProperties.MessageId![..8]}... {result}");
        await channel.BasicAckAsync(delivery.DeliveryTag, multiple: false);   // ack only after our transaction committed
    }
}
await using (var db = new AppDb(dbOptions))
    Console.WriteLine($"shipments: {string.Join(", ", db.Shipments.OrderBy(s => s.Customer).Select(s => s.Customer))}");

async Task<int> Pending() { await using var db = new AppDb(dbOptions); return await db.Outbox.CountAsync(m => m.ProcessedAt == null); }

// =================================== Producer side ===================================

public record OrderPlaced(Guid OrderId, string Customer, decimal Total);

public class Order { public Guid Id { get; set; } public string Customer { get; set; } = ""; public decimal Total { get; set; } }

public class OutboxMessage
{
    public Guid Id { get; set; }                   // also the message ID consumers de-duplicate on
    public string Type { get; set; } = "";
    public string Payload { get; set; } = "";      // jsonb
    public DateTimeOffset OccurredAt { get; set; }
    public DateTimeOffset? ProcessedAt { get; set; }
    public int Attempts { get; set; }
}

public class OrderService(DbContextOptions<AppDb> options)
{
    public async Task<Guid> PlaceAsync(string customer, decimal total)
    {
        await using var db = new AppDb(options);
        var order = new Order { Id = Guid.CreateVersion7(), Customer = customer, Total = total };
        db.Orders.Add(order);
        db.Outbox.Add(new OutboxMessage
        {
            Id = Guid.CreateVersion7(),
            Type = nameof(OrderPlaced),
            Payload = JsonSerializer.Serialize(new OrderPlaced(order.Id, customer, total)),
            OccurredAt = DateTimeOffset.UtcNow,
        });
        await db.SaveChangesAsync();               // both rows or neither
        return order.Id;
    }
}

public class OutboxDispatcher(DbContextOptions<AppDb> options, IConnection connection)
{
    public async Task<int> DispatchBatchAsync(bool simulateCrashAfterPublish = false, CancellationToken ct = default)
    {
        await using var db = new AppDb(options);
        await using var tx = await db.Database.BeginTransactionAsync(ct);

        // Lock a batch; SKIP LOCKED lets several dispatcher instances work in parallel without blocking.
        var batch = await db.Outbox
            .FromSql($"""
                SELECT * FROM "Outbox" WHERE "ProcessedAt" IS NULL
                ORDER BY "OccurredAt" LIMIT 50 FOR UPDATE SKIP LOCKED
                """)
            .ToListAsync(ct);

        var channelOptions = new CreateChannelOptions(publisherConfirmationsEnabled: true, publisherConfirmationTrackingEnabled: true);
        await using var channel = await connection.CreateChannelAsync(channelOptions, ct);
        foreach (var message in batch)
        {
            var props = new BasicProperties { MessageId = message.Id.ToString(), Type = message.Type, Persistent = true };
            await channel.BasicPublishAsync("", "shipping", mandatory: true, props, System.Text.Encoding.UTF8.GetBytes(message.Payload), ct);
            message.Attempts++;
            message.ProcessedAt = DateTimeOffset.UtcNow;
        }

        if (simulateCrashAfterPublish)
            throw new InvalidOperationException($"crashed after publishing {batch.Count} messages, before commit");

        await db.SaveChangesAsync(ct);
        await tx.CommitAsync(ct);
        return batch.Count;
    }
}

// In a real service the dispatcher runs in the background (guide 06 covers BackgroundService).
public class OutboxPublisherService(OutboxDispatcher dispatcher) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromSeconds(1));
        while (await timer.WaitForNextTickAsync(stoppingToken))
        {
            try { while (await dispatcher.DispatchBatchAsync(ct: stoppingToken) > 0) { } }   // drain, then wait
            catch (Exception) when (!stoppingToken.IsCancellationRequested) { /* log; retry on next tick */ }
        }
    }
}

// =================================== Consumer side ===================================

public class ProcessedMessage { public Guid MessageId { get; set; } public string Consumer { get; set; } = ""; public DateTimeOffset ProcessedAt { get; set; } }
public class Shipment { public Guid Id { get; set; } public Guid OrderId { get; set; } public string Customer { get; set; } = ""; }

public class ShippingConsumer(DbContextOptions<AppDb> options)
{
    public async Task<string> HandleAsync(Guid messageId, byte[] body)
    {
        await using var db = new AppDb(options);
        await using var tx = await db.Database.BeginTransactionAsync();
        var evt = JsonSerializer.Deserialize<OrderPlaced>(body)!;

        // The inbox row and the business change commit together; the primary key rejects duplicates.
        db.Processed.Add(new ProcessedMessage { MessageId = messageId, Consumer = "shipping", ProcessedAt = DateTimeOffset.UtcNow });
        db.Shipments.Add(new Shipment { Id = Guid.CreateVersion7(), OrderId = evt.OrderId, Customer = evt.Customer });
        try
        {
            await db.SaveChangesAsync();
            await tx.CommitAsync();
            return $"shipped order for {evt.Customer}";
        }
        catch (DbUpdateException ex) when (ex.InnerException is PostgresException { SqlState: PostgresErrorCodes.UniqueViolation })
        {
            return "duplicate, ignored";
        }
    }
}

public class AppDb(DbContextOptions<AppDb> options) : DbContext(options)
{
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<OutboxMessage> Outbox => Set<OutboxMessage>();
    public DbSet<ProcessedMessage> Processed => Set<ProcessedMessage>();
    public DbSet<Shipment> Shipments => Set<Shipment>();

    protected override void OnModelCreating(ModelBuilder b)
    {
        b.Entity<OutboxMessage>().ToTable("Outbox").Property(m => m.Payload).HasColumnType("jsonb");
        b.Entity<OutboxMessage>().HasIndex(m => m.OccurredAt).HasFilter("\"ProcessedAt\" IS NULL");   // small, hot index
        b.Entity<ProcessedMessage>().HasKey(m => new { m.MessageId, m.Consumer });
    }
}
```

```console
$ dotnet run outbox.cs
placed 2 orders; unpublished outbox rows: 2
dispatcher: crashed after publishing 2 messages, before commit
unpublished outbox rows after the crash: 2
dispatcher: published 2 messages; unpublished rows now: 0
consumer: message <any>... shipped order for ann
consumer: message <any>... shipped order for bob
consumer: message <any>... duplicate, ignored
consumer: message <any>... duplicate, ignored
shipments: ann, bob
```

What the run proves:

1. Each order and its outbox row were committed together.
2. The dispatcher published two messages and "crashed" before its transaction committed, so the rows were still unpublished (the row locks were released by the rollback).
3. After the restart, the same two rows were published **again**: four messages are now in the queue, two of them duplicates. This is not a bug in the outbox; it is the at-least-once guarantee, and it is unavoidable without a distributed transaction.
4. The consumer shipped each order exactly once: the second copy of each message hit the primary key of the `ProcessedMessages` inbox and was acknowledged without side effects.

Design details that matter in production:

- **Message ID = outbox row ID**, set once when the business transaction commits; never generate a new ID when re-publishing.
- **Clean up** processed outbox rows and old inbox rows with a scheduled job ([section 13](#13-background-jobs-hangfire-and-quartznet)); keep the inbox at least as long as the longest possible redelivery window.
- **Ordering**: the dispatcher publishes in `OccurredAt` order, but parallel dispatchers and retries can reorder messages. Consumers that care about order should check versions or sequence numbers in the payload.
- **Polling vs. push**: polling every second is simple and robust. Lower latency options are PostgreSQL `LISTEN/NOTIFY` to wake the dispatcher, or change data capture (Debezium reading the write-ahead log into Kafka).
- **Side effects that cannot join the transaction** (sending an email, calling a payment API) need their own idempotency: pass the message ID as an idempotency key to the external API.
- Frameworks implement both halves for you: MassTransit's EF Core outbox and inbox, Wolverine's durable inbox/outbox, NServiceBus's outbox, CAP. They also handle cleanup, retries and dead-lettering.

---

## 9. Sagas and process managers

A business process that spans several services, such as *place order → reserve stock → take payment → ship*, cannot use one ACID transaction. A **saga** models it as a sequence of local transactions, each publishing an event that triggers the next step, with **compensating actions** that semantically undo earlier steps when a later one fails (release the stock reservation, refund the payment).

There are two styles:

| Style | How it works | Pros | Cons |
|---|---|---|---|
| **Choreography** | Each service reacts to events and emits new ones; nobody is in charge | No central component; loose coupling | The process is implicit, spread across services; hard to see and change; cyclic dependencies creep in |
| **Orchestration** (process manager) | A stateful coordinator receives events, keeps the process state, and sends commands | The process is explicit and in one place; timeouts and compensation are easier | A central component that knows several services |

A process manager is a **state machine persisted per process instance** (keyed by a correlation ID, typically the order ID). For the order flow:

```
        OrderPlaced                StockReserved             PaymentSucceeded
 [New] ------------> [AwaitingStock] ------------> [AwaitingPayment] ------------> [Completed]
                          |                              |        \
              StockUnavailable                   PaymentFailed     timeout (15 min)
                          v                              v           v
                     [Rejected]         send ReleaseStock (compensation) -> [Cancelled]
```

Each transition is handled like any other message: load the saga state, check that the message is valid in the current state (duplicates and out-of-order messages are normal), update the state, write outgoing commands to the outbox, commit. Optimistic concurrency on the saga row ([guide 08](08-data-access-and-ef-core.md)) prevents two concurrent messages from corrupting it. Timeouts are scheduled messages ("if no `PaymentSucceeded` within 15 minutes, send `PaymentTimedOut` to myself").

Writing this by hand is possible (it is a table, a handler per message and the outbox from section 8), but it is the strongest reason to adopt a framework: MassTransit state machines (`MassTransitStateMachine<TState>`), NServiceBus sagas (`Saga<TData>`), Wolverine sagas (`Saga` classes with handler methods), or a durable workflow engine (Temporal, Azure Durable Functions, Dapr Workflow, Elsa) when processes run for days and need versioning and visual monitoring.

---

## 10. Observability with OpenTelemetry

**OpenTelemetry** (OTel) is the vendor-neutral standard for telemetry: **traces** (a request's path through services as a tree of spans), **metrics** (aggregated numbers: rates, latencies, gauges) and **logs**, sent with the **OTLP** protocol to any backend (the Aspire dashboard, Jaeger, Grafana Tempo/Prometheus/Loki, Azure Monitor, Datadog, Honeycomb ...). [Guide 06](06-hosting-di-config-logging.md) introduces the APIs; this section is about the distributed part: propagating context across services and seeing one request end to end.

In .NET, OTel builds on types in the runtime itself:

| OTel concept | .NET API | Created by |
|---|---|---|
| Tracer / span | `ActivitySource` / `Activity` | ASP.NET Core, `HttpClient`, gRPC, EF Core/Npgsql, RabbitMQ.Client, Azure SDKs, your code |
| Meter / instrument | `Meter` / `Counter<T>`, `Histogram<T>`, `ObservableGauge<T>`, `UpDownCounter<T>` | Same, plus the runtime (`System.Runtime`) |
| Log record | `ILogger` | Everything that logs; records carry the current trace and span IDs |
| Context propagation | W3C `traceparent`/`tracestate` headers, `Baggage` | `HttpClient` sends them, ASP.NET Core reads them |

The OpenTelemetry .NET SDK (`OpenTelemetry.Extensions.Hosting`) collects these and exports them.

### Trace propagation across two services, exported to Jaeger

Two small services: `frontend` calls `inventory`. Both export over OTLP to a Jaeger container. The services also return the trace IDs they see, so we can check propagation directly before looking at Jaeger.

```csharp
// file: otel-inventory.cs
#:sdk Microsoft.NET.Sdk.Web
#:package OpenTelemetry.Extensions.Hosting@1.21.0
#:package OpenTelemetry.Exporter.OpenTelemetryProtocol@1.21.0
#:package OpenTelemetry.Instrumentation.AspNetCore@1.21.0
#:property PublishAot=false
using System.Diagnostics;
using System.Diagnostics.Metrics;
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

var builder = WebApplication.CreateBuilder(args);
builder.WebHost.UseUrls("http://127.0.0.1:50941");
builder.Logging.ClearProviders();
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService("inventory"))
    .WithTracing(t => t.AddAspNetCoreInstrumentation().AddSource(Telemetry.Source.Name).AddOtlpExporter())
    .WithMetrics(m => m.AddAspNetCoreInstrumentation().AddMeter(Telemetry.Meter.Name).AddOtlpExporter());
var app = builder.Build();

app.MapGet("/stock/{sku}", async (string sku, HttpRequest request) =>
{
    // A custom child span for work that no library instruments for us
    using (var activity = Telemetry.Source.StartActivity("compute availability"))
    {
        activity?.SetTag("inventory.sku", sku);
        await Task.Delay(30);
        activity?.AddEvent(new ActivityEvent("warehouse checked"));
    }
    Telemetry.StockChecks.Add(1, new KeyValuePair<string, object?>("sku", sku));
    return new
    {
        available = 42,
        receivedTraceparent = request.Headers.TraceParent.ToString(),
        traceId = Activity.Current!.TraceId.ToString(),
    };
});
app.Run();

static class Telemetry
{
    public static readonly ActivitySource Source = new("Inventory");
    public static readonly Meter Meter = new("Inventory");
    public static readonly Counter<long> StockChecks = Meter.CreateCounter<long>("inventory.stock_checks", description: "Number of stock checks");
}
```

```csharp
// file: otel-frontend.cs
#:sdk Microsoft.NET.Sdk.Web
#:package OpenTelemetry.Extensions.Hosting@1.21.0
#:package OpenTelemetry.Exporter.OpenTelemetryProtocol@1.21.0
#:package OpenTelemetry.Instrumentation.AspNetCore@1.21.0
#:package OpenTelemetry.Instrumentation.Http@1.21.0
#:property PublishAot=false
using System.Diagnostics;
using System.Text.Json;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

var builder = WebApplication.CreateBuilder(args);
builder.WebHost.UseUrls("http://127.0.0.1:50940");
builder.Logging.ClearProviders();
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService("frontend"))
    .WithTracing(t => t.AddAspNetCoreInstrumentation().AddHttpClientInstrumentation().AddOtlpExporter());
builder.Services.AddHttpClient("inventory", c => c.BaseAddress = new Uri("http://127.0.0.1:50941"));
var app = builder.Build();

app.MapGet("/order-check/{sku}", async (string sku, IHttpClientFactory factory) =>
{
    var http = factory.CreateClient("inventory");
    var stock = await http.GetFromJsonAsync<JsonElement>($"/stock/{sku}");
    var frontendTrace = Activity.Current!.TraceId.ToString();
    return new
    {
        sameTrace = frontendTrace == stock.GetProperty("traceId").GetString(),
        traceparentFormat = System.Text.RegularExpressions.Regex.Replace(stock.GetProperty("receivedTraceparent").GetString()!, "[0-9a-f]", "x"),
        traceId = frontendTrace,
    };
});
app.Run();
```

The session starts Jaeger (its OTLP receiver listens on 4317 for gRPC; its UI and query API on 16686), runs both services with `OTEL_EXPORTER_OTLP_ENDPOINT` pointing at it, makes one request, and asks Jaeger's API for the trace:

```console
$ docker run -d --rm -P --name otel-guide-09-jaeger jaegertracing/jaeger:2.23.0 > /dev/null 2>&1 && echo started
started
$ export OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:$(docker port otel-guide-09-jaeger 4317/tcp | head -1 | cut -d: -f2) OTEL_BSP_SCHEDULE_DELAY=500; dotnet run otel-inventory.cs &
$ export OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:$(docker port otel-guide-09-jaeger 4317/tcp | head -1 | cut -d: -f2) OTEL_BSP_SCHEDULE_DELAY=500; dotnet run otel-frontend.cs &
$ curl -s http://127.0.0.1:50941/stock/warmup -o /dev/null -w '%{http_code}\n'
200
$ curl -s http://127.0.0.1:50940/order-check/PEN | tee trace.json | jq -c '{sameTrace, traceparentFormat}'
{"sameTrace":true,"traceparentFormat":"xx-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx-xxxxxxxxxxxxxxxx-xx"}
$ sleep 3; curl -s "http://127.0.0.1:$(docker port otel-guide-09-jaeger 16686/tcp | head -1 | cut -d: -f2)/api/traces/$(jq -r .traceId trace.json)" | jq -r '.data[0] as $t | $t.spans | (map({key: .spanID, value: .operationName}) | from_entries) as $n | .[] | "\($t.processes[.processID].serviceName): \(.operationName) <- \($n[(.references[0].spanID // "")] // "root")"' | sort
frontend: GET /order-check/{sku} <- root
frontend: GET <- GET /order-check/{sku}
inventory: GET /stock/{sku} <- GET
inventory: compute availability <- GET /stock/{sku}
$ docker rm -f otel-guide-09-jaeger > /dev/null && echo removed
removed
```

The request produced **one trace with four spans in two processes**: the server span in `frontend`, its outgoing HTTP client span, the server span in `inventory` (whose parent is the client span in the other process), and the custom `compute availability` span. The link between processes is the `traceparent` header (`00-<trace id>-<parent span id>-<flags>`), added by `HttpClient` instrumentation and read by ASP.NET Core. The same happens over gRPC, and over RabbitMQ and Azure Service Bus message headers, as the Aspire trace in [section 3](#3-aspire-orchestrating-the-orders-system-locally) showed.

### Custom metrics

Metrics are cheap aggregates (no per-request storage), so they are what you alert on. Create instruments once (static or singleton), tag them with low-cardinality dimensions, and register the `Meter` name with OpenTelemetry (`.AddMeter("Orders")`). This standalone example uses `MeterListener` (the runtime API that the OTel SDK also uses) to show what the instruments emit:

```csharp
// file: metrics.cs
using System.Diagnostics.Metrics;

var meter = new Meter("Orders", "1.0");
var placed = meter.CreateCounter<long>("orders.placed", unit: "{order}", description: "Orders placed");
var amount = meter.CreateHistogram<double>("orders.amount", unit: "EUR");
int queueDepth = 7;
meter.CreateObservableGauge("orders.outbox.pending", () => queueDepth, unit: "{message}");   // read on demand

using var listener = new MeterListener();
listener.InstrumentPublished = (instrument, l) => { if (instrument.Meter.Name == "Orders") l.EnableMeasurementEvents(instrument); };
listener.SetMeasurementEventCallback<long>((i, value, tags, _) => Print(i, value, tags));
listener.SetMeasurementEventCallback<double>((i, value, tags, _) => Print(i, value, tags));
listener.SetMeasurementEventCallback<int>((i, value, tags, _) => Print(i, value, tags));
listener.Start();

placed.Add(1, new KeyValuePair<string, object?>("region", "eu"), new KeyValuePair<string, object?>("channel", "web"));
placed.Add(1, new KeyValuePair<string, object?>("region", "us"), new KeyValuePair<string, object?>("channel", "app"));
amount.Record(42.5, new KeyValuePair<string, object?>("region", "eu"));
listener.RecordObservableInstruments();   // the exporter does this on every collection interval

static void Print<T>(Instrument i, T value, ReadOnlySpan<KeyValuePair<string, object?>> tags)
{
    var t = new List<string>();
    foreach (var tag in tags) t.Add($"{tag.Key}={tag.Value}");
    Console.WriteLine($"{i.GetType().Name.Split('`')[0],-16} {i.Name,-22} {value,6} {i.Unit,-10} [{string.Join(", ", t)}]");
}
```

```console
$ dotnet run metrics.cs
Counter          orders.placed               1 {order}    [region=eu, channel=web]
Counter          orders.placed               1 {order}    [region=us, channel=app]
Histogram        orders.amount            42.5 EUR        [region=eu]
ObservableGauge  orders.outbox.pending       7 {message}  []
```

Never put unbounded values (order IDs, user IDs, URLs with IDs) into metric tags: each distinct combination becomes a separate time series. Those belong on spans and logs.

### Practical setup

- **Resource attributes**: set `service.name` (Aspire sets `OTEL_SERVICE_NAME`), `service.version`, `deployment.environment`. Everything else is filtered by them.
- **Exporters**: `UseOtlpExporter()` (one call for traces, metrics and logs; used by the Aspire service defaults) or per-signal `AddOtlpExporter()`. Configure with the standard environment variables `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_PROTOCOL` (`grpc` or `http/protobuf`), `OTEL_EXPORTER_OTLP_HEADERS`.
- **Collector**: in production, services usually send to an **OpenTelemetry Collector** (sidecar or gateway) that batches, samples, redacts and fans out to backends, so you can change vendors without redeploying services.
- **Sampling**: tracing every request is fine in development (`OTEL_TRACES_SAMPLER=always_on`, which Aspire sets); in production use parent-based ratio sampling in the SDK, or tail-based sampling in the collector (keep all errors and slow traces).
- **Logs**: `builder.Logging.AddOpenTelemetry(...)` exports `ILogger` records with the trace ID, so a log line links to its trace. Use structured logging (`LogInformation("Order {OrderId} placed", id)`), never string interpolation.
- **Health checks** are excluded from traces in the service defaults, otherwise probes every few seconds drown real requests.
- **Libraries with built-in instrumentation** just need their source registered: Npgsql (`AddNpgsql()` from `Npgsql.OpenTelemetry`), RabbitMQ.Client 7 (`AddSource("RabbitMQ.Client.*")`), Azure SDK, gRPC client. Aspire client integrations register them for you.

---

## 11. Health checks, liveness and readiness

Orchestrators (Kubernetes, Azure Container Apps, the Aspire AppHost, load balancers) decide what to do with an instance by probing it. Three questions, three probes:

| Probe | Question | Should check | On failure |
|---|---|---|---|
| **Liveness** | Is the process stuck? | Only the process itself (can it answer at all) | Restart the container |
| **Readiness** | Can it serve traffic right now? | Dependencies it cannot work without (database, broker), warm-up done | Stop sending traffic; do **not** restart |
| **Startup** | Has it finished starting? | Migrations/caches loaded | Delay liveness checks until it passes |

The classic mistake is to put dependency checks into **liveness**: when the database blips, every instance gets restarted at once, which turns a short outage into a long one. The Aspire service defaults follow the right pattern: `/alive` runs only checks tagged `live` (the `self` check), `/health` runs everything.

```csharp
// file: health.cs
#:sdk Microsoft.NET.Sdk.Web
#:package Npgsql@11.0.0
#:package AspNetCore.HealthChecks.NpgSql@9.0.0
#:package Testcontainers.PostgreSql@4.17.0
#:property PublishAot=false
using System.Text.Json;
using Microsoft.AspNetCore.Diagnostics.HealthChecks;
using Microsoft.Extensions.Diagnostics.HealthChecks;
using Microsoft.Extensions.Logging.Abstractions;
using Testcontainers.PostgreSql;

await using var pg = new PostgreSqlBuilder("postgres:18-alpine").WithLogger(NullLogger.Instance).Build();
await pg.StartAsync();

var builder = WebApplication.CreateBuilder(args);
builder.WebHost.UseUrls("http://127.0.0.1:50950");
builder.Logging.ClearProviders();
builder.Services.AddSingleton<StartupGate>();
builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy(), tags: ["live"])
    .AddCheck<StartupGate>("warmup", tags: ["ready", "startup"])
    .AddNpgSql(pg.GetConnectionString(), name: "postgres", tags: ["ready"], timeout: TimeSpan.FromSeconds(2))
    .AddCheck("disk", () => HealthCheckResult.Degraded("disk 91% full"), tags: ["ready"]);   // degraded != unhealthy

var app = builder.Build();
app.MapHealthChecks("/health/live", new() { Predicate = c => c.Tags.Contains("live") });
app.MapHealthChecks("/health/startup", new() { Predicate = c => c.Tags.Contains("startup") });
app.MapHealthChecks("/health/ready", new()
{
    Predicate = c => c.Tags.Contains("ready"),
    ResponseWriter = WriteJson,                       // default writer prints only "Healthy"/"Unhealthy"
});
app.MapPost("/admin/warmup-done", (StartupGate gate) => gate.Done = true);
app.MapPost("/admin/stop-db", async () => { await pg.StopAsync(); return "database stopped"; });
app.Run();

static Task WriteJson(HttpContext ctx, HealthReport report)
{
    ctx.Response.ContentType = "application/json";
    return ctx.Response.WriteAsync(JsonSerializer.Serialize(new
    {
        status = report.Status.ToString(),
        checks = report.Entries.ToDictionary(e => e.Key, e => e.Value.Status.ToString()),
    }));
}

class StartupGate : IHealthCheck
{
    public volatile bool Done;
    public Task<HealthCheckResult> CheckHealthAsync(HealthCheckContext context, CancellationToken ct = default)
        => Task.FromResult(Done ? HealthCheckResult.Healthy() : HealthCheckResult.Unhealthy("still warming up"));
}
```

```console
$ dotnet run health.cs &
$ curl -s -o /dev/null -w 'live %{http_code}\n' http://127.0.0.1:50950/health/live
live 200
$ curl -s -w ' %{http_code}\n' http://127.0.0.1:50950/health/startup
Unhealthy 503
$ curl -s -X POST http://127.0.0.1:50950/admin/warmup-done -o /dev/null; curl -s -w ' %{http_code}\n' http://127.0.0.1:50950/health/ready
{"status":"Degraded","checks":{"warmup":"Healthy","postgres":"Healthy","disk":"Degraded"}} 200
$ curl -s -X POST -w '\n' http://127.0.0.1:50950/admin/stop-db
database stopped
$ curl -s -w ' %{http_code}\n' http://127.0.0.1:50950/health/ready; curl -s -w ' %{http_code}\n' http://127.0.0.1:50950/health/live
{"status":"Unhealthy","checks":{"warmup":"Healthy","postgres":"Unhealthy","disk":"Degraded"}} 503
Healthy 200
```

The overall status is the worst of the selected checks; `Degraded` still returns **HTTP 200** (the instance can serve traffic, but someone should look), `Unhealthy` returns **503**. After the database went away, readiness failed while liveness stayed healthy, so an orchestrator would take the instance out of the load balancer without restarting it.

More health check tools:

- **Ready-made checks**: the `AspNetCore.HealthChecks.*` packages (Xabaril, version 9.0.0) cover PostgreSQL, SQL Server, Redis, RabbitMQ, Kafka, Azure services, URIs and more; `Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore` adds `AddDbContextCheck<OrdersDb>()`. Aspire client integrations register the right checks automatically.
- **Publishers**: `IHealthCheckPublisher` runs checks periodically and pushes results (to logs, metrics or a monitoring system), independent of probes.
- **Security**: health endpoints can leak information (dependency names, versions). Expose detailed output only on an internal port (`RequireHost("*:8081")`) or behind authorization, and keep the public probe output minimal.
- **Cost**: probes run every few seconds on every instance. Keep checks fast, give them timeouts, and cache expensive results.

---

## 12. API gateway and reverse proxy with YARP

**YARP** ("Yet Another Reverse Proxy", `Yarp.ReverseProxy`, MIT) is Microsoft's reverse proxy library. It is not a product you configure from the outside; it is an ASP.NET Core app you write, so you can use every ASP.NET Core feature (authentication, rate limiting, output caching, OpenTelemetry) in front of your services. Typical uses: a single public entry point (API gateway / backend-for-frontend), path-based routing to services, load balancing, TLS termination, gradual migrations ("strangler fig": route some paths to the new service, everything else to the old system).

Core concepts:

| Concept | Meaning |
|---|---|
| **Route** | Matches incoming requests (path, host, headers, methods) and names a cluster; can carry transforms and policies |
| **Cluster** | A group of **destinations** (backend addresses) with a load-balancing policy, health checks and HTTP client settings |
| **Transforms** | Rewrite the path, headers or query on the way in and out |
| **Config provider** | Where routes and clusters come from: `appsettings.json` (reloads on change), code (`LoadFromMemory`), or your own `IProxyConfigProvider` (database, service discovery) |

```csharp
// file: gateway.cs
#:sdk Microsoft.NET.Sdk.Web
#:package Yarp.ReverseProxy@2.3.0
#:property PublishAot=false
using System.Threading.RateLimiting;
using Microsoft.AspNetCore.RateLimiting;
using Yarp.ReverseProxy.Configuration;

// ---- Two instances of the orders service; instance 2 starts unhealthy --------------------------
var healthy = new Dictionary<int, bool> { [50961] = true, [50962] = false };
foreach (var port in healthy.Keys)
{
    var b = WebApplication.CreateSlimBuilder();
    b.WebHost.UseUrls($"http://127.0.0.1:{port}");
    b.Logging.ClearProviders();
    var svc = b.Build();
    svc.MapGet("/orders/{id}", (string id, HttpRequest req) =>
        $"order {id} from :{port} (path seen by backend: {req.Path}, X-Route: {req.Headers["X-Route"]}, X-Forwarded-Host: {req.Headers["X-Forwarded-Host"]})");
    svc.MapGet("/health", () => healthy[port] ? Results.Ok() : Results.StatusCode(503));
    await svc.StartAsync();
}

// ---- The gateway -------------------------------------------------------------------------------
var builder = WebApplication.CreateBuilder(args);
builder.WebHost.UseUrls("http://127.0.0.1:50960");
builder.Logging.ClearProviders();
builder.Services.AddRateLimiter(o =>
{
    o.RejectionStatusCode = 429;
    o.AddFixedWindowLimiter("per-client", w => { w.PermitLimit = 3; w.Window = TimeSpan.FromSeconds(10); w.QueueLimit = 0; });
});
builder.Services.AddReverseProxy()
    .LoadFromMemory(
        routes:
        [
            new RouteConfig
            {
                RouteId = "orders",
                ClusterId = "orders-cluster",
                RateLimiterPolicy = "per-client",
                Match = new RouteMatch { Path = "/api/orders/{**rest}" },
                Transforms =
                [
                    new Dictionary<string, string> { ["PathPattern"] = "/orders/{**rest}" },   // /api/orders/7 -> /orders/7
                    new Dictionary<string, string> { ["RequestHeader"] = "X-Route", ["Set"] = "orders" },
                    new Dictionary<string, string> { ["ResponseHeader"] = "X-Gateway", ["Append"] = "yarp", ["When"] = "Always" },
                ],
            },
        ],
        clusters:
        [
            new ClusterConfig
            {
                ClusterId = "orders-cluster",
                LoadBalancingPolicy = "RoundRobin",
                HealthCheck = new HealthCheckConfig
                {
                    Active = new ActiveHealthCheckConfig { Enabled = true, Interval = TimeSpan.FromSeconds(1), Path = "/health", Policy = "ConsecutiveFailures" },
                },
                Destinations = new Dictionary<string, DestinationConfig>
                {
                    ["orders-1"] = new() { Address = "http://127.0.0.1:50961" },
                    ["orders-2"] = new() { Address = "http://127.0.0.1:50962" },
                },
            },
        ]);

var app = builder.Build();
app.UseRateLimiter();
app.MapReverseProxy();
app.MapPost("/admin/heal/{port:int}", (int port) => healthy[port] = true);   // demo switches, not proxied
app.MapGet("/admin/ping", () => "pong");
app.Run();
```

```console
$ dotnet run gateway.cs &
$ curl -s -w '\n' http://127.0.0.1:50960/admin/ping
pong
$ sleep 3; for i in 1 2; do curl -s -w '\n' http://127.0.0.1:50960/api/orders/$i; done
order 1 from :50961 (path seen by backend: /orders/1, X-Route: orders, X-Forwarded-Host: 127.0.0.1:50960)
order 2 from :50961 (path seen by backend: /orders/2, X-Route: orders, X-Forwarded-Host: 127.0.0.1:50960)
$ curl -s -X POST http://127.0.0.1:50960/admin/heal/50962 -o /dev/null; sleep 3; curl -s -i http://127.0.0.1:50960/api/orders/3 | grep -E '^(HTTP|X-Gateway|order)' | tr -d '\r'
HTTP/1.1 200 OK
X-Gateway: yarp
order 3 from :50961 (path seen by backend: /orders/3, X-Route: orders, X-Forwarded-Host: 127.0.0.1:50960)
$ sleep 10; for i in 4 5 6; do curl -s http://127.0.0.1:50960/api/orders/$i | grep -o 'from :[0-9]*'; done | sort -u
from :50961
from :50962
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:50960/api/orders/7
429
```

What happened:

1. Instance `:50962` started with a failing `/health`, so YARP's **active health check** (a probe every second) marked it unhealthy, and both requests went to `:50961`. Passive health checks (watching real responses for failures) are also available.
2. The **transforms** rewrote `/api/orders/1` to `/orders/1`, set a custom request header, and added `X-Gateway` to the response. YARP also adds the standard `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host` headers by default; the backend should honor them with `app.UseForwardedHeaders()` ([guide 07](07-aspnet-core.md)).
3. After `:50962` became healthy (and the next probe noticed), round robin spread requests over **both** instances.
4. The route's **rate limiter policy** allowed 3 requests per 10-second window; the fourth got **429**. Any ASP.NET Core middleware (authentication, authorization policies, CORS, output caching) works the same way on proxied routes.

The same configuration in `appsettings.json` (the usual choice, because YARP reloads it without a restart):

```json
{
  "ReverseProxy": {
    "Routes": {
      "orders": {
        "ClusterId": "orders-cluster",
        "RateLimiterPolicy": "per-client",
        "Match": { "Path": "/api/orders/{**rest}" },
        "Transforms": [ { "PathPattern": "/orders/{**rest}" } ]
      }
    },
    "Clusters": {
      "orders-cluster": {
        "LoadBalancingPolicy": "RoundRobin",
        "HealthCheck": { "Active": { "Enabled": true, "Interval": "00:00:10", "Path": "/health" } },
        "Destinations": {
          "orders-1": { "Address": "http://orders-1:8080" },
          "orders-2": { "Address": "http://orders-2:8080" }
        }
      }
    }
  }
}
```

```csharp
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"))
    .AddServiceDiscoveryDestinationResolver();   // Microsoft.Extensions.ServiceDiscovery.Yarp: "http://orders" as an address
```

With Aspire, `Aspire.Hosting.Yarp` adds the gateway as a resource (`builder.AddYarp("gateway").WithConfiguration(yarp => yarp.AddRoute("/api/orders/{**rest}", ordersApi))`) and runs it as a container, with destinations resolved through service discovery.

What YARP is not: a full API management product (developer portal, subscription keys, monetization). For that, look at Azure API Management, Kong or similar; YARP often sits behind them, or replaces them when the needs are simple.

---

## 13. Background jobs: Hangfire and Quartz.NET

A `BackgroundService` ([guide 06](06-hosting-di-config-logging.md)) is enough for a loop that runs while the process runs, like the outbox dispatcher in [section 8](#8-the-transactional-outbox-and-idempotent-consumers). Job libraries add what a loop lacks: **persistence** (jobs survive restarts), **scheduling** (cron), **retries**, **coordination** across instances (a recurring job runs once, not once per instance) and **visibility** (a dashboard).

| | **Quartz.NET** 4.9 | **Hangfire** 1.8 |
|---|---|---|
| License | Apache 2.0 | Hangfire Core: LGPL 3.0, free for commercial use; Pro/Ace extensions (batches, Redis storage, throttling) are paid |
| Model | Jobs (`IJob` classes) + triggers (simple, cron, calendar) | Any public method call, serialized as a job (`BackgroundJob.Enqueue(() => ...)`) |
| Storage | In memory, or ADO.NET job store (SQL Server, PostgreSQL, MySQL ...) with clustering | SQL Server, PostgreSQL (community), Redis (Pro), in-memory (`Hangfire.InMemory`) |
| Dashboard | None built in | Built in (`app.UseHangfireDashboard()`) |
| Strengths | Rich scheduling (cron with seconds, calendars, misfire handling) | Fire-and-forget, delayed and continuation jobs with automatic retries; very easy to start |

Other options: plain `PeriodicTimer` in a `BackgroundService` (in-process only), Kubernetes `CronJob`s (a container per run), cloud schedulers (Azure Functions timer triggers), and TickerQ (newer, source-generated).

### Quartz.NET

```csharp
// file: quartz-jobs.cs
#:package Quartz.Extensions.Hosting@4.9.2
#:package Microsoft.Extensions.Hosting@11.0.0
#:property PublishAot=false
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using Quartz;

var builder = Host.CreateApplicationBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddSingleton<Done>();
builder.Services.AddQuartz(q =>
{
    var cleanup = new JobKey("outbox-cleanup");
    q.AddJob<OutboxCleanupJob>(j => j.WithIdentity(cleanup).UsingJobData("olderThanDays", 7));
    q.AddTrigger(t => t
        .ForJob(cleanup)
        .WithIdentity("every-200ms-3-times")
        .StartNow()
        .WithSimpleSchedule(s => s.WithInterval(TimeSpan.FromMilliseconds(200)).WithRepeatCount(2)));   // 1 + 2 repeats

    // Production-style schedule (not reached in this short demo): every night at 03:15
    q.AddTrigger(t => t.ForJob(cleanup).WithIdentity("nightly").WithCronSchedule("0 15 3 * * ?"));
});
builder.Services.AddQuartzHostedService(o => o.WaitForJobsToComplete = true);

using var host = builder.Build();
await host.StartAsync();
await host.Services.GetRequiredService<Done>().Wait(3);
await host.StopAsync();

[DisallowConcurrentExecution]                     // never two runs of this job at the same time
class OutboxCleanupJob(Done done) : IJob
{
    public ValueTask Execute(IJobExecutionContext context, CancellationToken cancellationToken)
    {
        int days = context.MergedJobDataMap.GetInt("olderThanDays");
        Console.WriteLine($"run {done.Next()}: deleting outbox rows older than {days} days (trigger {context.Trigger.Key.Name})");
        return ValueTask.CompletedTask;
    }
}

class Done
{
    int runs; readonly TaskCompletionSource tcs = new();
    public int Next() { int n = Interlocked.Increment(ref runs); if (n == 3) tcs.TrySetResult(); return n; }
    public Task Wait(int _) => tcs.Task;
}
```

```console
$ dotnet run quartz-jobs.cs
run 1: deleting outbox rows older than 7 days (trigger every-200ms-3-times)
run 2: deleting outbox rows older than 7 days (trigger every-200ms-3-times)
run 3: deleting outbox rows older than 7 days (trigger every-200ms-3-times)
```

The file is called `quartz-jobs.cs`, not `quartz.cs`, for a reason: a file-based app's project name comes from the file name, and a project called `quartz` that references the package `Quartz` fails to restore with *"error NU1108: Cycle detected. quartz -> Quartz.Extensions.Hosting 4.9.2 -> Quartz (>= 4.9.2)"* (package IDs are case-insensitive).

Quartz 4 changed `IJob.Execute` to `ValueTask Execute(IJobExecutionContext context, CancellationToken cancellationToken)`; code written for Quartz 3 (`Task Execute(IJobExecutionContext)`) fails to compile with error CS0535. Jobs are created through DI for each run, so they can take scoped services (a `DbContext`). For several instances, configure a persistent store with clustering (`q.UsePersistentStore(s => { s.UsePostgres(cs); s.UseClustering(); s.UseSystemTextJsonSerializer(); })`) so that each trigger fires on exactly one node.

### Hangfire

```csharp
// file: hangfire.cs
#:package Hangfire.Core@1.8.25
#:package Hangfire.InMemory@1.0.0
#:package Hangfire.NetCore@1.8.25
#:package Microsoft.Extensions.Hosting@11.0.0
#:package Newtonsoft.Json@13.0.4
#:property PublishAot=false
using Hangfire;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

var builder = Host.CreateApplicationBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddSingleton<Journal>();
builder.Services.AddTransient<EmailSender>();
builder.Services.AddHangfire(c => c.UseInMemoryStorage());          // production: SQL Server/PostgreSQL/Redis storage
builder.Services.AddHangfireServer(o =>
{
    o.WorkerCount = 1;                                                // one worker: deterministic demo output
    o.SchedulePollingInterval = TimeSpan.FromMilliseconds(200);        // default 15 s
});
using var host = builder.Build();
await host.StartAsync();

var jobs = host.Services.GetRequiredService<IBackgroundJobClient>();
var recurring = host.Services.GetRequiredService<IRecurringJobManager>();
var journal = host.Services.GetRequiredService<Journal>();

// Fire-and-forget: the method call (type, method, arguments) is serialized into storage and run by a worker
var welcome = jobs.Enqueue<EmailSender>(s => s.SendAsync("ann@example.com", "Welcome"));
// Continuation: runs after the parent job succeeded
jobs.ContinueJobWith<EmailSender>(welcome, s => s.SendAsync("ann@example.com", "Your first order ships free"));
// Delayed
jobs.Schedule<EmailSender>(s => s.SendAsync("bob@example.com", "Your cart is waiting"), TimeSpan.FromSeconds(1));
// Recurring (cron), triggered once now for the demo
recurring.AddOrUpdate<EmailSender>("daily-digest", s => s.SendAsync("ops@example.com", "Daily digest"), Cron.Daily());
recurring.Trigger("daily-digest");
// A failing job is retried automatically (10 attempts by default, with growing delays)
jobs.Enqueue<EmailSender>(s => s.SendAsync("broken@", "Will fail"));

await journal.WaitFor(4);
await host.StopAsync();
foreach (var line in journal.Lines.Order()) Console.WriteLine(line);   // workers run jobs in any order: sort for a stable listing

class EmailSender(Journal journal)
{
    public Task SendAsync(string to, string subject)
    {
        if (!to.Contains('.')) throw new InvalidOperationException($"invalid address {to}");
        journal.Write($"email to {to}: {subject}");
        return Task.CompletedTask;
    }
}

class Journal
{
    readonly List<string> lines = []; readonly TaskCompletionSource done = new(TaskCreationOptions.RunContinuationsAsynchronously); int expected = int.MaxValue;
    public IReadOnlyList<string> Lines => lines;
    public void Write(string line) { lock (lines) { lines.Add(line); if (lines.Count >= expected) done.TrySetResult(); } }
    public Task WaitFor(int n) { lock (lines) { expected = n; if (lines.Count >= n) done.TrySetResult(); } return done.Task; }
}
```

```console
$ dotnet run hangfire.cs
email to ann@example.com: Welcome
email to ann@example.com: Your first order ships free
email to bob@example.com: Your cart is waiting
email to ops@example.com: Daily digest
```

Two package details: Hangfire's generic-host integration (`Hangfire.NetCore`) needs `Microsoft.Extensions.Hosting` for `Host`, and `Hangfire.Core` depends on `Newtonsoft.Json` 11.0.1 or later, which restores the old 11.0.1 by default and triggers *"warning NU1903: Package 'Newtonsoft.Json' 11.0.1 has a known high severity vulnerability"*. Referencing a current `Newtonsoft.Json` directly, as the example does, lifts the transitive version.

Hangfire stores the *method call*, not a closure: arguments are serialized to JSON, and the job is resolved through DI when it runs. So pass IDs, not entities, and keep job method signatures stable (renaming a method breaks jobs already queued). The failing job is not printed: it went into Hangfire's automatic retry schedule, visible in the dashboard, which you add to a web app with `app.UseHangfireDashboard("/jobs")` (protect it with an authorization filter).

---

## 14. Containers and Kubernetes

### Container images

[Guide 04](04-tooling-build-and-deploy.md) covers images in depth. The short version: the .NET SDK builds OCI images without a Dockerfile (`dotnet publish -t:PublishContainer`), on top of Microsoft's base images (`mcr.microsoft.com/dotnet/aspnet:11.0`, `runtime-deps` for self-contained and Native AOT, `-noble-chiseled` distroless variants). Images run as a non-root user (`app`, UID 1654) and listen on port **8080** by default (`ASPNETCORE_HTTP_PORTS=8080`).

Here the inventory service from [section 3](#3-aspire-orchestrating-the-orders-system-locally) becomes an image and runs as a container:

```console
$ cd aspire
$ dotnet publish Inventory.Api -t:PublishContainer -p:ContainerRepository=guide09/inventory -p:ContainerImageTag=1.0 2>&1 | grep -oE "(Building|Pushed) image .*"
Building image 'guide09/inventory' with tags '1.0' on top of base image 'mcr.microsoft.com/dotnet/aspnet:11.0'.
Pushed image 'guide09/inventory:1.0' to local registry via 'Docker'.
$ docker run -d --rm -P --name inventory-guide-09 guide09/inventory:1.0 > /dev/null && echo started
started
$ curl -s -w '\n' http://127.0.0.1:$(docker port inventory-guide-09 8080/tcp | head -1 | cut -d: -f2)/stock/PEN
{"sku":"PEN","available":100}
$ docker inspect --format '{{.Config.User}} {{json .Config.ExposedPorts}}' guide09/inventory:1.0
1654 {"8080/tcp":{}}
$ docker rm -f inventory-guide-09 > /dev/null && docker rmi guide09/inventory:1.0 > /dev/null && echo cleaned up
cleaned up
```

### Kubernetes manifests (not run)

No local Kubernetes cluster (kind, minikube, k3d) was available on the test machine, so the manifests below were **not applied**; they are a reference for what a .NET service needs. You can generate a starting point from the Aspire model with `aspire publish` and the Kubernetes publisher integration (`Aspire.Hosting.Kubernetes`, which emits Helm charts), or write them yourself:

```yaml
# file: k8s/orders-api.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: orders-api-config
data:
  ASPNETCORE_ENVIRONMENT: Production
  services__inventory__http__0: http://inventory:8080        # service discovery via configuration
  OTEL_EXPORTER_OTLP_ENDPOINT: http://otel-collector:4317
  OTEL_SERVICE_NAME: orders-api
---
apiVersion: v1
kind: Secret
metadata:
  name: orders-api-secrets
type: Opaque
stringData:
  ConnectionStrings__ordersdb: "Host=postgres;Database=orders;Username=orders;Password=change-me"
  ConnectionStrings__messaging: "amqp://orders:change-me@rabbitmq:5672"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
spec:
  replicas: 3
  selector:
    matchLabels: { app: orders-api }
  strategy:
    rollingUpdate: { maxUnavailable: 0, maxSurge: 1 }     # never go below 3 ready pods during a rollout
  template:
    metadata:
      labels: { app: orders-api }
    spec:
      terminationGracePeriodSeconds: 40                 # > HostOptions.ShutdownTimeout (30 s default) + preStop
      containers:
        - name: orders-api
          image: registry.example.com/orders-api:1.4.2   # immutable tag, never :latest
          ports:
            - containerPort: 8080
          envFrom:
            - configMapRef: { name: orders-api-config }
            - secretRef: { name: orders-api-secrets }
          resources:
            requests: { cpu: 250m, memory: 256Mi }
            limits: { memory: 512Mi }                     # the GC adapts its heap limit to the container limit
          startupProbe:
            httpGet: { path: /alive, port: 8080 }
            failureThreshold: 30
            periodSeconds: 2
          livenessProbe:
            httpGet: { path: /alive, port: 8080 }       # process only
            periodSeconds: 10
          readinessProbe:
            httpGet: { path: /health, port: 8080 }      # includes dependencies
            periodSeconds: 5
            failureThreshold: 2
          lifecycle:
            preStop:
              sleep: { seconds: 5 }                       # let the load balancer drop the pod before shutdown starts
          securityContext:
            runAsNonRoot: true
            readOnlyRootFilesystem: true
            allowPrivilegeEscalation: false
---
apiVersion: v1
kind: Service
metadata:
  name: orders-api
spec:
  selector: { app: orders-api }
  ports:
    - port: 8080
      targetPort: 8080
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: orders-api
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: orders-api }
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
```

What the .NET side must do to behave well in Kubernetes:

- **Configuration from the environment**: `ConnectionStrings__ordersdb` maps to `ConnectionStrings:ordersdb` ([guide 06](06-hosting-di-config-logging.md)). Prefer mounted secrets or a secret store (Azure Key Vault, External Secrets) over plain `Secret`s in Git.
- **Graceful shutdown**: on `SIGTERM` the host stops accepting new requests, waits for in-flight requests and `BackgroundService`s up to `HostOptions.ShutdownTimeout`, then exits. Message consumers should stop fetching, finish or nack the current message, and close channels. Make `terminationGracePeriodSeconds` longer than that.
- **Probes** as in [section 11](#11-health-checks-liveness-and-readiness): liveness without dependencies, readiness with them, a startup probe for slow starts (migrations, cache warm-up).
- **Memory**: the .NET GC reads the cgroup limit and sizes its heap accordingly; set a memory **limit**, and consider `DOTNET_GCHeapHardLimitPercent` or Server GC vs. Workstation GC for small pods ([guide 10](10-performance-and-low-level.md)).
- **Migrations** run as a Kubernetes `Job` or init container with the EF Core migration bundle ([guide 08](08-data-access-and-ef-core.md)), not from every replica at startup.
- **One process per container**, logs to stdout (the OTel exporter or the console logger), no local state that must survive the pod.

### Deploying from the Aspire model

`aspire publish` turns the AppHost graph into deployment artifacts through **publisher integrations** that you add to the AppHost: Docker Compose (`Aspire.Hosting.Docker`, `builder.AddDockerComposeEnvironment("compose")`), Kubernetes (`Aspire.Hosting.Kubernetes`), and Azure (`Aspire.Hosting.Azure.AppContainers` for Azure Container Apps, with Bicep). `aspire deploy` goes one step further and provisions and deploys (to Azure, for example). These were not run here. The artifacts are a starting point that you review and own; the infrastructure you pick (managed PostgreSQL instead of a container, for example) is expressed in the AppHost with `PublishAs...`/`RunAsContainer` methods.

---

## 15. Dapr and Orleans in brief

### Dapr

**Dapr** (Distributed Application Runtime, CNCF graduated project, Apache 2.0) runs as a **sidecar** process next to each service and offers building blocks over HTTP/gRPC: service invocation, pub/sub, state stores, bindings, actors, workflows, secrets, configuration and distributed locks. The application talks to `localhost:3500`; the sidecar talks to RabbitMQ, Kafka, Redis, Azure Service Bus or a cloud store, chosen by YAML **components**, so the code does not change when the infrastructure does.

```csharp
// Dapr.AspNetCore 1.19.1 (not run: requires the Dapr CLI and sidecars)
builder.Services.AddControllers().AddDapr();
var app = builder.Build();
app.UseCloudEvents();
app.MapSubscribeHandler();

// Publish through the sidecar to whatever broker the "pubsub" component points to
app.MapPost("/orders", async (Order order, DaprClient dapr) =>
{
    await dapr.PublishEventAsync("pubsub", "order-placed", new OrderPlaced(order.Id, order.Total));
    return Results.Accepted();
});

// Subscribe: Dapr calls this endpoint for each message
app.MapPost("/on-order-placed", (OrderPlaced evt) => Results.Ok()).WithTopic("pubsub", "order-placed");
```

Choose Dapr when you run a polyglot platform and want one portable set of building blocks with operational features handled by the platform team. The costs are an extra process per pod, an extra hop per call, and the lowest common denominator of the brokers behind each building block. Aspire can run Dapr sidecars locally with the Community Toolkit package `CommunityToolkit.Aspire.Hosting.Dapr` (a preview package at the time of writing).

### Orleans

**Orleans** (`Microsoft.Orleans.*` 10.x, MIT) implements the **virtual actor** model: you write **grains**, small objects identified by a key (`IOrderGrain` for order `42`), and call them like local objects. The runtime activates a grain on some server in the cluster on first use, guarantees single-threaded execution per grain, persists its state, and deactivates it when idle. It is used for high-scale stateful services (games, IoT, presence, session state) where caching every entity in memory, close to its logic, beats a database round trip per request.

```csharp
// file: orleans.cs
#:package Microsoft.Orleans.Server@10.4.2
#:package Microsoft.Orleans.Sdk@10.4.2
#:property PublishAot=false
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using Orleans;

var builder = Host.CreateApplicationBuilder(args);
builder.Logging.ClearProviders();
builder.UseOrleans(silo => silo
    .UseLocalhostClustering()                   // a one-node cluster; production uses Azure Tables, ADO.NET, Redis, Kubernetes ...
    .AddMemoryGrainStorage("orders"));          // grain state storage provider
using var host = builder.Build();
await host.StartAsync();

var grains = host.Services.GetRequiredService<IGrainFactory>();
var order = grains.GetGrain<IOrderGrain>("order-42");      // no 'new': the grain exists virtually
await order.AddItem("PEN", 2);
await order.AddItem("INK", 1);
await order.AddItem("PEN", 1);
Console.WriteLine(await order.Describe());

// Calls to one grain are processed one at a time, so this concurrent burst needs no locks
await Task.WhenAll(Enumerable.Range(0, 100).Select(_ => order.AddItem("PAD", 1)));
Console.WriteLine(await order.Describe());
await host.StopAsync();

public interface IOrderGrain : IGrainWithStringKey
{
    Task AddItem(string sku, int quantity);
    Task<string> Describe();
}

[GenerateSerializer]
public class OrderState
{
    [Id(0)] public Dictionary<string, int> Items { get; set; } = [];
}

public class OrderGrain([PersistentState("order", "orders")] IPersistentState<OrderState> state) : Grain, IOrderGrain
{
    public async Task AddItem(string sku, int quantity)
    {
        state.State.Items[sku] = state.State.Items.GetValueOrDefault(sku) + quantity;
        await state.WriteStateAsync();
    }

    public Task<string> Describe() =>
        Task.FromResult($"{this.GetPrimaryKeyString()}: {string.Join(", ", state.State.Items.OrderBy(i => i.Key).Select(i => $"{i.Value}x{i.Key}"))}");
}
```

```console
$ dotnet run orleans.cs
order-42: 1xINK, 3xPEN
order-42: 1xINK, 100xPAD, 3xPEN
```

Orleans also has streams, reminders (durable timers), transactions across grains, and integrates with Aspire (`builder.AddOrleans("cluster")`). Akka.NET (Apache 2.0) is the other actor framework for .NET, closer to the classic Erlang/Akka model with explicit actor lifecycles and supervision.

---

## 16. Coming from Java: Spring Cloud and friends

| Need | Java / Spring | .NET |
|---|---|---|
| Local orchestration of services and infrastructure | Docker Compose, Spring Boot Docker Compose support, Testcontainers dev services | **Aspire** AppHost (code-first, with dashboard and deployment model) |
| Service discovery | Spring Cloud Netflix Eureka, Consul, Kubernetes discovery | `Microsoft.Extensions.ServiceDiscovery` (configuration, DNS SRV), Kubernetes DNS |
| Client-side load balancing | Spring Cloud LoadBalancer | Service discovery's endpoint selection, gRPC client-side LB, YARP |
| Declarative HTTP clients | OpenFeign, Spring `@HttpExchange` | Typed `HttpClient`s; Refit (attribute-based interfaces) |
| Resilience | Resilience4j (`@Retry`, `@CircuitBreaker`, `@Bulkhead`, `@TimeLimiter`) | **Polly v8**, `Microsoft.Extensions.Http.Resilience` |
| API gateway | Spring Cloud Gateway | **YARP** |
| Centralized configuration | Spring Cloud Config Server | Azure App Configuration, Kubernetes ConfigMaps, any `IConfigurationProvider` |
| Messaging abstraction | Spring Cloud Stream, Spring AMQP, Spring Kafka | Raw clients, or MassTransit / Wolverine / NServiceBus / Brighter / Rebus |
| Transactional outbox | Spring Modulith event publication registry, Debezium, Eventuate | Hand-written (section 8), framework outboxes, CAP, Debezium |
| Sagas / workflows | Axon, Eventuate Tram, Temporal, Camunda | MassTransit / NServiceBus / Wolverine sagas, Temporal .NET SDK, Dapr Workflow, Durable Functions |
| Caching | Spring Cache abstraction (`@Cacheable`) + Caffeine/Redis | `HybridCache` (memory + Redis), output caching |
| Distributed tracing and metrics | Micrometer Tracing + Micrometer, OpenTelemetry Java agent | OpenTelemetry .NET SDK (built on `Activity` and `Meter`) |
| Health and readiness | Spring Boot Actuator (`/actuator/health/liveness`, `/readiness`) | ASP.NET Core health checks with tags (`/alive`, `/health`) |
| Dev dashboard | Spring Boot Admin, Zipkin/Jaeger UI | Aspire dashboard (resources, logs, traces, metrics) |
| Scheduled and background jobs | `@Scheduled`, Quartz, JobRunr, Spring Batch | `BackgroundService`, Quartz.NET, Hangfire |
| Actors | Akka (now BSL licensed), Akka Typed | Orleans, Akka.NET |
| Container images without Dockerfile | Jib, Spring Boot buildpacks (`bootBuildImage`) | `dotnet publish -t:PublishContainer` |

The main conceptual difference: Spring Cloud grew a library for each infrastructure concern (often with its own server: Eureka, Config Server), while the .NET ecosystem leans on platform features (Kubernetes DNS, managed configuration services, OpenTelemetry collectors) plus a few focused libraries, with Aspire tying the local development experience together. Resilience4j's annotations map to Polly pipelines configured in code; there is no aspect-oriented `@Retry`, which makes the behavior visible at registration time instead of hidden in annotations.

---

## 17. Legacy you will still see

- **Polly v7 `Policy` API** (`Policy.Handle<HttpRequestException>().WaitAndRetryAsync(...)`, `PolicyWrap`, `Microsoft.Extensions.Http.Polly` with `AddTransientHttpErrorPolicy`/`AddPolicyHandler`): still works (the `Polly` package 8.x contains a compatibility layer, and `Microsoft.Extensions.Http.Polly` is still published), but new code uses `Polly.Core` pipelines and `Microsoft.Extensions.Http.Resilience`.
- **RabbitMQ.Client 6** (`IModel`, `EventingBasicConsumer`, synchronous `BasicPublish`, `CreateModel()`): the v7 API is async-only and renamed channels; Aspire 17 removed the `Aspire.RabbitMQ.Client.v6` package.
- **.NET Aspire 8/9 AppHosts**: the Aspire workload (8.x), `Sdk="Aspire.AppHost.Sdk"` with `ProjectReference`s and `AddProject<Projects.X>()` (9.x to 13.x). They build on Aspire 17 with warnings; migrate as described in [section 2](#2-aspire-in-a-nutshell).
- **Hand-written cache-aside with `IDistributedCache`** and `JsonSerializer` calls around it: replace with `HybridCache`, which keeps the same Redis store as L2.
- **Ocelot** (API gateway library, still maintained) and **Steeltoe** (Spring Cloud-style Eureka/Config Server clients for .NET): common in older microservice templates; YARP and platform-native discovery/configuration are the mainstream choice today.
- **`Microsoft.ApplicationInsights` SDK-specific telemetry** (`TelemetryClient.TrackEvent`): Azure Monitor now ingests OpenTelemetry (`Azure.Monitor.OpenTelemetry.AspNetCore`), so instrument with OTel APIs.
- **Service Fabric reliable services/actors** and **WCF** between services: replaced by containers on Kubernetes/Container Apps, Orleans, and gRPC.
- **MSMQ and `System.Messaging`**: .NET Framework only.

---

## 18. Best practices

1. **Start with a modular monolith**; split a module out when it needs independent scaling, deployment or a different team.
2. **Use Aspire for local development** even if you deploy without it: one command starts the system, and you get traces from the first day.
3. **Put service defaults everywhere**: OpenTelemetry, health checks, service discovery and resilience in one shared project.
4. **Set timeouts on every remote call**, and budget them along the call chain; propagate `CancellationToken`s and gRPC deadlines.
5. **Retry only idempotent operations**, with exponential backoff and jitter; use idempotency keys for the rest.
6. **Prefer events over synchronous chains** between services; never publish directly after a database write without an outbox.
7. **Make every consumer idempotent** with an inbox table or natural idempotency (upserts, version checks).
8. **Use `HybridCache`** for data caching; keep L1 lifetimes short for data that changes; invalidate by key or tag after writes.
9. **Keep metric tags low-cardinality**; put IDs on spans and logs instead.
10. **Separate liveness from readiness**; never restart pods because a dependency is down.
11. **Version message contracts** additively (new optional fields), and keep consumers tolerant of unknown fields.
12. **Check licenses** before adopting messaging and job frameworks; several changed to commercial models recently.

---

## 19. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Saving to the database and publishing in two steps | Lost or phantom events after crashes | Transactional outbox (section 8) |
| Consumers that are not idempotent | Double shipments, double emails after redeliveries | Inbox table keyed by message ID, or natural idempotency |
| `autoAck: true` in RabbitMQ consumers | Messages lost when the consumer crashes mid-processing | Manual acks after the work is committed |
| Publishing without confirms | "Published" messages that the broker never stored | `publisherConfirmationsEnabled` + tracking (RabbitMQ.Client 7) |
| Requeueing a poison message forever | One message blocks a queue and burns CPU | Reject without requeue to a dead-letter exchange; quorum queue delivery limits |
| Retrying non-idempotent HTTP calls (POST) | Duplicate orders after timeouts | `Retry.DisableForUnsafeHttpMethods()`, idempotency keys |
| Stacking several resilience handlers on one client | Retries multiplied (3 × 3 × 3), confusing timeouts | One handler per client; `RemoveAllResilienceHandlers()` before customizing |
| Timeouts not budgeted along a call chain | Callers time out while callees keep retrying | Total timeout < caller's timeout; propagate cancellation and deadlines |
| Polly options out of range | `ValidationException` at startup (e.g. `BreakDuration` < 0.5 s, sampling < 2 × attempt timeout) | Read the validation message; respect the documented minimums |
| One circuit breaker shared by unrelated endpoints | A flaky endpoint opens the circuit for all calls of the client | Separate named clients, or per-authority breakers (hedging handler) |
| Hand-written cache-aside under load | Cache stampede: N identical database queries after an expiry | `HybridCache.GetOrCreateAsync` |
| Expecting `HybridCache` invalidation to reach other instances' memory | Stale reads on other instances until L1 expires | Short `LocalCacheExpiration`, or disable L1 for volatile data |
| High-cardinality metric tags (order IDs, URLs) | Exploding time series, expensive or dropped metrics | IDs on spans/logs; tags only for bounded sets |
| Dependency checks in the liveness probe | All pods restarted when the database blips | Liveness = process only; dependencies in readiness |
| Health endpoints mapped only in Development (template default) | Probes return 404 in production | Map them always, on an internal port or protected |
| gRPC over plaintext on an `Http1AndHttp2` endpoint | `HTTP_1_1_REQUIRED` / protocol errors | Http2-only endpoint without TLS, or use TLS |
| gRPC behind a Kubernetes `Service` | All calls from one client land on one pod | Client-side load balancing or an L7 proxy/mesh |
| JSON/Dapper/EF Core in file-based apps with default `PublishAot=true` | "Reflection-based serialization has been disabled" and similar | `#:property PublishAot=false` or source-generated serializers |
| Assuming Aspire runs in production | No orchestrator after deploy, missing configuration | Aspire generates artifacts; production config comes from the platform |
| Migrating Aspire 13 AppHosts to 17 without changes | Warning ASPIRE012, `AddProject<Projects.X>` / `AddCSharpApp` obsolete | `Microsoft.NET.Sdk` + `Aspire.Hosting.AppHost`/`Aspire.Hosting.Dotnet`, `AddDotnetProject(name, path)` |
| Adopting MassTransit v9 / NServiceBus without a license | Legal exposure, license-key errors | Budget for licenses, stay on MassTransit v8, or use MIT alternatives (Wolverine, Rebus, Brighter) |
| Hangfire jobs capturing entities or renamed methods | Jobs fail after deploy | Pass IDs; keep job method signatures stable |

---

## 20. Cheat sheet

```csharp
// ---- AppHost (Aspire 17) ----------------------------------------------------------------------
var builder = DistributedApplication.CreateBuilder(args);
var db    = builder.AddPostgres("postgres").WithDataVolume().AddDatabase("ordersdb");
var cache = builder.AddRedis("cache");
var mq    = builder.AddRabbitMQ("messaging").WithManagementPlugin();
var inv   = builder.AddDotnetProject("inventory", "../Inventory.Api/Inventory.Api.csproj").WithHttpEndpoint();
builder.AddDotnetProject("orders-api", "../Orders.Api/Orders.Api.csproj")
    .WithExternalHttpEndpoints().WithHttpHealthCheck("/health")
    .WithReference(db).WaitFor(db).WithReference(cache).WithReference(mq).WithReference(inv);
builder.Build().Run();

// ---- Service (client integrations + defaults) ----------------------------------------------------
builder.AddServiceDefaults();                                   // OTel, health, discovery, resilience
builder.AddNpgsqlDbContext<OrdersDb>("ordersdb");
builder.AddRedisDistributedCache("cache"); builder.Services.AddHybridCache();
builder.AddRabbitMQClient("messaging");                         // IConnection
builder.Services.AddHttpClient<InventoryClient>(c => c.BaseAddress = new("https+http://inventory"));
app.MapDefaultEndpoints();                                      // /health, /alive

// ---- Resilience ----------------------------------------------------------------------------------
http.AddStandardResilienceHandler(o => o.Retry.DisableForUnsafeHttpMethods());
http.AddStandardHedgingHandler();
var pipeline = new ResiliencePipelineBuilder()
    .AddRetry(new() { MaxRetryAttempts = 3, BackoffType = DelayBackoffType.Exponential, UseJitter = true })
    .AddCircuitBreaker(new() { FailureRatio = 0.5, MinimumThroughput = 10, BreakDuration = TimeSpan.FromSeconds(30) })
    .AddTimeout(TimeSpan.FromSeconds(2))
    .Build();
await pipeline.ExecuteAsync(async ct => await CallAsync(ct), cancellationToken);

// ---- HybridCache ---------------------------------------------------------------------------------
var dto = await cache.GetOrCreateAsync($"order:{id}", ct => LoadAsync(id, ct), tags: ["orders"], cancellationToken: ct);
await cache.RemoveAsync($"order:{id}");  await cache.RemoveByTagAsync("orders");

// ---- RabbitMQ.Client 7 -------------------------------------------------------------------------------
await using var conn = await new ConnectionFactory { Uri = new(cs) }.CreateConnectionAsync();
await using var ch = await conn.CreateChannelAsync(new CreateChannelOptions(publisherConfirmationsEnabled: true, publisherConfirmationTrackingEnabled: true));
await ch.BasicPublishAsync("orders", "order.placed.eu", mandatory: true, new BasicProperties { MessageId = id, Persistent = true }, body);
var consumer = new AsyncEventingBasicConsumer(ch);
consumer.ReceivedAsync += async (_, ea) => { /* handle */ await ch.BasicAckAsync(ea.DeliveryTag, false); };
await ch.BasicQosAsync(0, 10, false); await ch.BasicConsumeAsync("shipping", autoAck: false, consumer);

// ---- Kafka -----------------------------------------------------------------------------------------
using var p = new ProducerBuilder<string, string>(new ProducerConfig { BootstrapServers = bs, Acks = Acks.All, EnableIdempotence = true }).Build();
await p.ProduceAsync("order-events", new Message<string, string> { Key = orderId, Value = json });

// ---- OpenTelemetry -----------------------------------------------------------------------------------
builder.Services.AddOpenTelemetry().ConfigureResource(r => r.AddService("orders-api"))
    .WithTracing(t => t.AddAspNetCoreInstrumentation().AddHttpClientInstrumentation().AddSource("Orders"))
    .WithMetrics(m => m.AddAspNetCoreInstrumentation().AddMeter("Orders"))
    .UseOtlpExporter();
static readonly ActivitySource Source = new("Orders");
using var activity = Source.StartActivity("reserve stock"); activity?.SetTag("order.id", id);

// ---- Health -------------------------------------------------------------------------------------------
builder.Services.AddHealthChecks().AddCheck("self", () => HealthCheckResult.Healthy(), ["live"]).AddNpgSql(cs, tags: ["ready"]);
app.MapHealthChecks("/alive", new() { Predicate = c => c.Tags.Contains("live") });
app.MapHealthChecks("/health/ready", new() { Predicate = c => c.Tags.Contains("ready") });

// ---- YARP ------------------------------------------------------------------------------------------------
builder.Services.AddReverseProxy().LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));
app.MapReverseProxy();
```

```sh
# Aspire CLI (local tool: dotnet new tool-manifest && dotnet tool install Aspire.Cli)
dotnet aspire new aspire-starter          # templates; aspire init in an existing solution
dotnet aspire run                         # foreground; Ctrl+C stops everything
dotnet aspire start / stop                # background
dotnet aspire wait orders-api             # until healthy
dotnet aspire describe [resource] --format Json
dotnet aspire logs shipping
dotnet aspire otel traces orders-api      # also: otel spans, otel logs; --dashboard-url for a standalone dashboard
dotnet aspire add redis                   # add a hosting integration
dotnet aspire publish / deploy            # deployment artifacts / deploy
dotnet aspire update                      # update Aspire packages

# Containers
dotnet publish -t:PublishContainer -p:ContainerRepository=orders-api -p:ContainerImageTag=1.0
```

| Problem | Tool |
|---|---|
| Run the whole system locally | Aspire AppHost + `aspire run` |
| Call another service by name | Service discovery (`http://inventory`) |
| Transient HTTP failures | `AddStandardResilienceHandler()` |
| Tail latency on reads | Hedging |
| Fail fast when a dependency is down | Circuit breaker |
| Cache data across instances | `HybridCache` + Redis |
| Fire-and-forget between services | RabbitMQ / Service Bus / Kafka |
| Reliable publish after a DB write | Transactional outbox |
| Duplicates | Idempotent consumer (inbox) |
| Multi-step business process | Saga / process manager |
| One request across services | OpenTelemetry traces |
| Orchestrator decisions | Liveness / readiness / startup probes |
| Single entry point | YARP |
| Cron and persistent jobs | Quartz.NET / Hangfire |
| Stateful high-scale entities | Orleans |
| Portable building blocks across languages | Dapr |

---

## 21. Official references

- [Aspire documentation (aspire.dev)](https://aspire.dev/) and [What's new in Aspire 17](https://aspire.dev/whats-new/aspire-17/) / [Aspire 13](https://aspire.dev/whats-new/aspire-13/)
- [Aspire on GitHub](https://github.com/dotnet/aspire)
- [Service discovery in .NET](https://learn.microsoft.com/dotnet/core/extensions/service-discovery)
- [Resilience in .NET: introduction](https://learn.microsoft.com/dotnet/core/resilience/) and [HTTP resilience](https://learn.microsoft.com/dotnet/core/resilience/http-resilience)
- [Polly documentation](https://www.pollydocs.org/)
- [gRPC on .NET](https://learn.microsoft.com/aspnet/core/grpc/) and [gRPC client factory](https://learn.microsoft.com/aspnet/core/grpc/clientfactory)
- [HybridCache library](https://learn.microsoft.com/aspnet/core/performance/caching/hybrid) and [distributed caching](https://learn.microsoft.com/aspnet/core/performance/caching/distributed)
- [RabbitMQ .NET client guide](https://www.rabbitmq.com/client-libraries/dotnet-api-guide) and [publisher confirms](https://www.rabbitmq.com/docs/confirms)
- [Confluent.Kafka .NET client](https://docs.confluent.io/kafka-clients/dotnet/current/overview.html)
- [Azure Service Bus .NET SDK](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-dotnet-get-started-with-queues)
- [MassTransit](https://masstransit.io/), [Wolverine](https://wolverinefx.net/), [NServiceBus](https://docs.particular.net/nservicebus/)
- [Transactional outbox pattern (microservices.io)](https://microservices.io/patterns/data/transactional-outbox.html) and [Saga pattern (Azure Architecture Center)](https://learn.microsoft.com/azure/architecture/reference-architectures/saga/saga)
- [OpenTelemetry .NET](https://opentelemetry.io/docs/languages/dotnet/) and [.NET observability with OpenTelemetry](https://learn.microsoft.com/dotnet/core/diagnostics/observability-with-otel)
- [Health checks in ASP.NET Core](https://learn.microsoft.com/aspnet/core/host-and-deploy/health-checks) and [AspNetCore.Diagnostics.HealthChecks](https://github.com/Xabaril/AspNetCore.Diagnostics.HealthChecks)
- [YARP documentation](https://learn.microsoft.com/aspnet/core/fundamentals/servers/yarp/yarp-overview)
- [Quartz.NET](https://www.quartz-scheduler.net/) and [Hangfire](https://docs.hangfire.io/)
- [Containerize a .NET app with dotnet publish](https://learn.microsoft.com/dotnet/core/containers/sdk-publish)
- [Kubernetes probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- [Dapr .NET SDK](https://docs.dapr.io/developing-applications/sdks/dotnet/)
- [Orleans documentation](https://learn.microsoft.com/dotnet/orleans/)
- [.NET microservices architecture guide](https://learn.microsoft.com/dotnet/architecture/microservices/)
