# Hosting, Dependency Injection, Configuration and Logging

Every modern .NET application, whether it is a console tool, a background worker, a web API, a gRPC service or an Aspire app, is built on the same foundation: the **Generic Host** and the `Microsoft.Extensions.*` libraries. The host gives you a dependency injection container, layered configuration, the options pattern, logging, a managed application lifetime with graceful shutdown, and the hooks for health checks, metrics and tracing. Learn them once and they work the same way in every kind of app.

This guide covers the host and its lifetime, hosted and background services, dependency injection in depth (lifetimes, scope validation, factories, open generics, keyed services, disposal, decorators), configuration sources and binding, options and validation, environments, logging (structured logging, the `[LoggerMessage]` source generator, formatters, Serilog, redaction), health checks, metrics, tracing with `Activity`, OpenTelemetry basics, and running workers under systemd or as Windows services. It ends with a complete orders worker built as a project.

The HTTP side of the host (middleware, minimal APIs, authentication, `HttpClient`) is in [ASP.NET Core](07-aspnet-core.md). Exporting telemetry to real backends, Redis, messaging and Aspire are in [Distributed systems and Aspire](09-distributed-systems-and-aspire.md). Testing with `FakeLogger`, `FakeTimeProvider` and `WebApplicationFactory` is in [Testing](05-testing.md).

> **Every example was run.** Each file starts with a `// file:` comment (or `<!-- file: -->` for XML). The `console` blocks show the real commands and their real output, produced with the .NET SDK 11.0.100 on Linux. Each console block starts in the folder that holds the examples; `cd` lines move into a subfolder. A line `...` in an output stands for lines that were left out (usually a stack trace), and `<any>` marks a part that changes from run to run (paths, ids). Most examples are file-based apps run with `dotnet run app.cs` ([guide 04](04-tooling-build-and-deploy.md) explains them); packages are pinned with `#:package`.

Versions (December 2026): .NET 11 with `Microsoft.Extensions.*` 11.0.x; notes say where .NET 10 (LTS) differs. Third-party packages: Scrutor 7.0.0, Autofac.Extensions.DependencyInjection 11.0.3, Serilog.Extensions.Hosting 11.0.1, OpenTelemetry 1.21.0.

## Table of Contents

1. [The Generic Host](#1-the-generic-host)
2. [Hosted services and the application lifetime](#2-hosted-services-and-the-application-lifetime)
3. [Graceful shutdown](#3-graceful-shutdown)
4. [Dependency injection basics](#4-dependency-injection-basics)
5. [Service lifetimes and scope validation](#5-service-lifetimes-and-scope-validation)
6. [Advanced registration](#6-advanced-registration)
7. [Scopes, disposal, decorators and third-party containers](#7-scopes-disposal-decorators-and-third-party-containers)
8. [Configuration sources and precedence](#8-configuration-sources-and-precedence)
9. [Reading and binding configuration](#9-reading-and-binding-configuration)
10. [The options pattern](#10-the-options-pattern)
11. [Options validation](#11-options-validation)
12. [Environments](#12-environments)
13. [Logging](#13-logging)
14. [High-performance logging, formatters, Serilog and redaction](#14-high-performance-logging-formatters-serilog-and-redaction)
15. [Health checks](#15-health-checks)
16. [Metrics with System.Diagnostics.Metrics](#16-metrics-with-systemdiagnosticsmetrics)
17. [Tracing with Activity and ActivitySource](#17-tracing-with-activity-and-activitysource)
18. [OpenTelemetry basics](#18-opentelemetry-basics)
19. [Worker services, systemd and Windows services](#19-worker-services-systemd-and-windows-services)
20. [Complete example: the orders worker](#20-complete-example-the-orders-worker)
21. [Java comparison: Spring ↔ .NET](#21-java-comparison-spring--net)
22. [Legacy you will still see](#22-legacy-you-will-still-see)
23. [Common pitfalls](#23-common-pitfalls)
24. [Cheat sheet](#24-cheat-sheet)
25. [Official references](#25-official-references)

---

## 1. The Generic Host

### What a host is

A **host** is the object that owns everything an application needs while it runs:

- the **dependency injection (DI) container** (`IServiceProvider`), which creates your objects and their dependencies;
- **configuration** (`IConfiguration`), merged from JSON files, environment variables, the command line and more;
- **logging** (`ILoggerFactory`, `ILogger<T>`);
- the **application lifetime**: start, run, react to Ctrl+C or `SIGTERM`, stop gracefully;
- the **hosted services** (`IHostedService`): long-running pieces of code that the host starts and stops.

The same host type runs console tools, background workers, web servers (ASP.NET Core's `WebApplication` is a host plus an HTTP server), gRPC services, and Aspire apps. This is why the topics of this guide apply to every kind of .NET application. It is called the *Generic* Host because it is not tied to HTTP; the older ASP.NET Core 1.x/2.x `WebHost` was (see [Legacy you will still see](#22-legacy-you-will-still-see)).

All the building blocks live in `Microsoft.Extensions.*` packages. A console app adds one package, `Microsoft.Extensions.Hosting`, which pulls in DI, configuration, logging and options. A web app (`Microsoft.NET.Sdk.Web`) gets all of them from the ASP.NET Core shared framework, so it needs no package at all.

> **Java comparison.** The Generic Host plays the role of Spring Boot's `SpringApplication` plus the `ApplicationContext`: it builds the container, loads `application.yml`-style configuration, sets up logging and manages the lifecycle. There is no classpath scanning and no annotations: you register services explicitly in code.

### The smallest host

```csharp
// file: host/hello.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

// 1. Create a builder. It already has configuration, logging and DI set up.
HostApplicationBuilder builder = Host.CreateApplicationBuilder(args);

// 2. Register services (none yet) and build the host.
using IHost host = builder.Build();

// 3. Start it, do some work, stop it.
await host.StartAsync();
var log = host.Services.GetRequiredService<ILogger<Program>>();
log.LogInformation("Environment is {Env}", builder.Environment.EnvironmentName);
await host.StopAsync();
```

```console
$ cd host
$ dotnet run hello.cs
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
info: Microsoft.Hosting.Lifetime[0]
      Hosting environment: Production
info: Microsoft.Hosting.Lifetime[0]
      Content root path: <any>/host
info: Program[0]
      Environment is Production
info: Microsoft.Hosting.Lifetime[0]
      Application is shutting down...
```

Things to notice:

- The four `Microsoft.Hosting.Lifetime` messages come from the `ConsoleLifetime`, the default `IHostLifetime`. It listens for Ctrl+C and `SIGTERM` and logs status messages. The **content root** is the directory where the host looks for `appsettings.json`; by default it is the current directory.
- Each log line shows the level (`info`), the **category** (`Program`, the type argument of `ILogger<Program>`) and the **event id** in brackets (`[0]`). [Section 13](#13-logging) explains all three.
- The environment is `Production` unless you say otherwise. That is a safe default: development-only behavior must be opted in ([section 12](#12-environments)).

Most real programs call `host.RunAsync()` (or `host.Run()`), which is `StartAsync` + wait for shutdown + `StopAsync` in one call. You will see it in every example that has a hosted service.

### What `Host.CreateApplicationBuilder` sets up

`Host.CreateApplicationBuilder(args)` is the modern entry point (since .NET 7). It returns a `HostApplicationBuilder` with properties you configure directly: `Services`, `Configuration`, `Logging`, `Environment`, `Metrics`. The defaults are:

| Area | Default |
|---|---|
| Content root | `Directory.GetCurrentDirectory()` |
| Host configuration | environment variables prefixed with `DOTNET_`, then command-line arguments |
| App configuration (lowest to highest priority) | `appsettings.json`, `appsettings.{Environment}.json`, `{ApplicationName}.settings.json`, `{ApplicationName}.settings.{Environment}.json`, user secrets (Development only), all environment variables, command-line arguments |
| Logging providers | Console, Debug, EventSource (plus EventLog on Windows) |
| Logging configuration | the `Logging` section of configuration |
| DI validation | `ValidateScopes` and `ValidateOnBuild` turned on in the `Development` environment only |
| Lifetime | `ConsoleLifetime`: Ctrl+C, `SIGTERM` and `SIGQUIT` trigger a graceful shutdown |

The `{ApplicationName}.settings.json` pair is newer (added to the host defaults in .NET 10, [dotnet/runtime#116987](https://github.com/dotnet/runtime/pull/116987)). The application name is the entry assembly name, so a file-based app `orders.cs` reads `orders.settings.json`: several file-based apps in one folder can each have their own settings while sharing `appsettings.json`.

You can see the configuration sources yourself:

```csharp
// file: host/sources.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);

// ConfigurationManager implements IConfigurationRoot, which exposes the providers in order.
// Later providers override earlier ones.
foreach (IConfigurationProvider provider in ((IConfigurationRoot)builder.Configuration).Providers)
    Console.WriteLine(provider);
```

```console
$ cd host
$ dotnet run sources.cs -- --Greeting=hi
MemoryConfigurationProvider
MemoryConfigurationProvider
EnvironmentVariablesConfigurationProvider Prefix: 'DOTNET_'
CommandLineConfigurationProvider
JsonConfigurationProvider for 'appsettings.json' (Optional)
JsonConfigurationProvider for 'appsettings.Production.json' (Optional)
JsonConfigurationProvider for 'sources.settings.json' (Optional)
JsonConfigurationProvider for 'sources.settings.Production.json' (Optional)
EnvironmentVariablesConfigurationProvider
CommandLineConfigurationProvider
```

Read the list from top to bottom: the first entries hold host settings (the content root, the application name, `DOTNET_` variables), then come the JSON files, then all environment variables, and the command line last. The last provider that has a key wins, which is why `--Greeting=hi` on the command line beats the same key in any JSON file. [Section 8](#8-configuration-sources-and-precedence) demonstrates this precedence.

`HostApplicationBuilderSettings` changes the defaults before they are applied:

```csharp
var builder = Host.CreateApplicationBuilder(new HostApplicationBuilderSettings
{
    Args = args,
    EnvironmentName = Environments.Development, // instead of DOTNET_ENVIRONMENT
    ContentRootPath = AppContext.BaseDirectory,  // read appsettings.json next to the binary
    DisableDefaults = false,                      // true = no default sources, providers or validation
});
```

`Host.CreateEmptyApplicationBuilder(settings)` starts with nothing at all (no configuration sources, no logging providers). It is meant for trimmed and Native AOT apps that want to pay only for what they use.

### `IHost`, `IHostEnvironment` and `IHostApplicationLifetime`

After `Build()` you get an `IHost`. It has a `Services` property (the root `IServiceProvider`) and the `StartAsync`/`StopAsync` methods. The host itself registers a few services you can inject anywhere:

| Service | What it gives you |
|---|---|
| `IHostEnvironment` | `EnvironmentName`, `ApplicationName`, `ContentRootPath`, `ContentRootFileProvider`, plus extension methods `IsDevelopment()`, `IsProduction()`, `IsEnvironment("Staging")` |
| `IHostApplicationLifetime` | `ApplicationStarted`, `ApplicationStopping`, `ApplicationStopped` cancellation tokens, and `StopApplication()` |
| `IHostLifetime` | the object that decides when the app starts and stops (`ConsoleLifetime`, `SystemdLifetime`, `WindowsServiceLifetime`) |
| `IConfiguration` | the merged configuration |
| `ILoggerFactory`, `ILogger<T>` | logging |
| `IOptions<HostOptions>` | shutdown timeout, startup timeout, concurrency and failure behavior of hosted services |

In ASP.NET Core the same interfaces exist. `IWebHostEnvironment` extends `IHostEnvironment` with `WebRootPath` (the `wwwroot` folder).

## 2. Hosted services and the application lifetime

A **hosted service** is a class that implements `IHostedService` and is registered with `AddHostedService<T>()`. The host creates it (as a singleton) and calls its `StartAsync` when the app starts and its `StopAsync` when the app stops. Hosted services are how you run anything that is not a request handler: queue consumers, schedulers, cache warm-ups, database migrations at startup, the Kestrel web server itself.

```csharp
public interface IHostedService
{
    Task StartAsync(CancellationToken cancellationToken);
    Task StopAsync(CancellationToken cancellationToken);
}
```

### The start and stop sequence

`IHostedLifecycleService` (since .NET 8) extends `IHostedService` with four more hooks: `StartingAsync`, `StartedAsync`, `StoppingAsync`, `StoppedAsync`. This example registers two such services and prints every call, together with the `IHostApplicationLifetime` events, so you can see the exact order.

```csharp
// file: lifetime/order.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);
// Hide the "Application started" log lines so that only our own output is printed.
builder.Services.Configure<ConsoleLifetimeOptions>(o => o.SuppressStatusMessages = true);
// AddHostedService(_ => new Traced("B")) would be silently ignored here: see below.
builder.Services.AddSingleton<IHostedService>(_ => new Traced("A"));
builder.Services.AddSingleton<IHostedService>(_ => new Traced("B"));

using var host = builder.Build();
var lifetime = host.Services.GetRequiredService<IHostApplicationLifetime>();
lifetime.ApplicationStarted.Register(() => Console.WriteLine("event: ApplicationStarted"));
lifetime.ApplicationStopping.Register(() => Console.WriteLine("event: ApplicationStopping"));
lifetime.ApplicationStopped.Register(() => Console.WriteLine("event: ApplicationStopped"));

await host.StartAsync();
Console.WriteLine("--- running ---");
await host.StopAsync();

class Traced(string name) : IHostedLifecycleService
{
    public Task StartingAsync(CancellationToken ct) => Say("StartingAsync");
    public Task StartAsync(CancellationToken ct)    => Say("StartAsync");
    public Task StartedAsync(CancellationToken ct)  => Say("StartedAsync");
    public Task StoppingAsync(CancellationToken ct) => Say("StoppingAsync");
    public Task StopAsync(CancellationToken ct)     => Say("StopAsync");
    public Task StoppedAsync(CancellationToken ct)  => Say("StoppedAsync");

    Task Say(string what) { Console.WriteLine($"{name}.{what}"); return Task.CompletedTask; }
}
```

```console
$ cd lifetime
$ dotnet run order.cs
A.StartingAsync
B.StartingAsync
A.StartAsync
B.StartAsync
A.StartedAsync
B.StartedAsync
event: ApplicationStarted
--- running ---
B.StoppingAsync
A.StoppingAsync
event: ApplicationStopping
B.StopAsync
A.StopAsync
B.StoppedAsync
A.StoppedAsync
event: ApplicationStopped
```

> **A surprise found while writing this example.** The first version registered the services with `AddHostedService(_ => new Traced("A"))` and `AddHostedService(_ => new Traced("B"))`, and only `A` ever ran. `AddHostedService` uses `TryAddEnumerable` internally ([section 6](#6-advanced-registration)): it skips a registration when one with the **same implementation type** already exists, and for a factory the implementation type is the factory's return type, `Traced`, for both. Register several instances of one class with `AddSingleton<IHostedService>(...)`, as above, or give each service its own class.

The rules this output shows:

1. Each phase runs for **all** services before the next phase starts: every `StartingAsync`, then every `StartAsync`, then every `StartedAsync`.
2. Services start in **registration order** and stop in **reverse** registration order (B stops before A), like a stack. Register the services that others depend on first.
3. `ApplicationStarted` fires after all services have started; `ApplicationStopping` fires before any service is stopped; `ApplicationStopped` fires at the very end.
4. `StartAsync` blocks the startup of everything after it. A slow `StartAsync` (for example a database migration) delays the whole app, including the web server if this is ASP.NET Core. That is sometimes what you want ("do not accept traffic before the schema is ready") and sometimes a bug.

By default, services start and stop one after another. `HostOptions.ServicesStartConcurrently = true` and `ServicesStopConcurrently = true` run each phase for all services in parallel, which shortens startup and shutdown when the services are independent.

### `BackgroundService`

Most hosted services are a loop that runs until the app stops. `BackgroundService` is an abstract base class that implements `IHostedService` for that case. You override one method:

```csharp
protected abstract Task ExecuteAsync(CancellationToken stoppingToken);
```

`stoppingToken` is cancelled when the host stops. Your loop must observe it.

```csharp
// file: lifetime/ticker.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.Configure<ConsoleLifetimeOptions>(o => o.SuppressStatusMessages = true);
builder.Services.AddHostedService<Ticker>();
using var host = builder.Build();
await host.RunAsync();   // returns when something calls StopApplication(), or on Ctrl+C / SIGTERM

class Ticker(ILogger<Ticker> log, IHostApplicationLifetime lifetime) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        // PeriodicTimer does not drift and does not overlap ticks (guide 03 covers timers).
        using var timer = new PeriodicTimer(TimeSpan.FromMilliseconds(100));
        var tick = 0;
        while (await timer.WaitForNextTickAsync(stoppingToken))
        {
            tick++;
            log.LogInformation("Tick {Tick}", tick);
            if (tick == 3)
                lifetime.StopApplication(); // ask the host to shut down; the loop then ends via the token
        }
    }
}
```

```console
$ cd lifetime
$ dotnet run ticker.cs
info: Ticker[0]
      Tick 1
info: Ticker[0]
      Tick 2
info: Ticker[0]
      Tick 3
```

`WaitForNextTickAsync(stoppingToken)` throws `OperationCanceledException` when the token is cancelled. `BackgroundService` treats that as a normal stop, so you do not need to catch it in simple loops.

**`ExecuteAsync` runs in the background since .NET 10.** In .NET 9 and earlier, `BackgroundService.StartAsync` called `ExecuteAsync` directly, so the code before its first `await` ran synchronously during startup and could block every service after it. .NET 10 changed this ([breaking change notice](https://learn.microsoft.com/en-us/dotnet/core/compatibility/extensions/10.0/backgroundservice-executeasync-task)): the whole of `ExecuteAsync` now runs on a thread-pool thread. If you need work that must finish *before* the app is considered started, put it in `StartAsync` of a plain `IHostedService`, or in `StartingAsync` of an `IHostedLifecycleService`, not at the top of `ExecuteAsync`.

### When a background service throws

What happens when `ExecuteAsync` throws an exception that you do not catch? Since .NET 6 the answer is controlled by `HostOptions.BackgroundServiceExceptionBehavior`:

| Value | Behavior |
|---|---|
| `StopHost` (default) | log the exception (event 9, `Error`), log that the host is stopping (event 10, `Critical`), stop the whole host and, since .NET 11, make `RunAsync` throw |
| `Ignore` | log the exception and keep the app running without that service (the behavior before .NET 6) |

```csharp
// file: lifetime/crash.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.Configure<ConsoleLifetimeOptions>(o => o.SuppressStatusMessages = true);
if (args.Contains("--ignore"))
    builder.Services.Configure<HostOptions>(o =>
        o.BackgroundServiceExceptionBehavior = BackgroundServiceExceptionBehavior.Ignore);

builder.Services.AddHostedService<Faulty>();
builder.Services.AddHostedService<Healthy>();
using var host = builder.Build();
try
{
    await host.RunAsync();
    Console.WriteLine("RunAsync completed normally");
    return 0;
}
catch (Exception ex)
{
    Console.WriteLine($"RunAsync threw {ex.GetType().Name}: {ex.Message}");
    return 1;
}

class Faulty(ILogger<Faulty> log) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        await Task.Delay(100, ct);
        log.LogInformation("Faulty is about to fail");
        throw new InvalidOperationException("Queue connection lost");
    }
}

class Healthy(ILogger<Healthy> log, IHostApplicationLifetime lifetime) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        await Task.Delay(500, ct);              // cancelled early if the host stops
        log.LogInformation("Healthy is still running, stopping the demo");
        lifetime.StopApplication();
    }
}
```

```console
$ cd lifetime
$ dotnet run crash.cs; echo "exit status: $?"
info: Faulty[0]
      Faulty is about to fail
fail: Microsoft.Extensions.Hosting.Internal.Host[9]
      BackgroundService failed
      System.InvalidOperationException: Queue connection lost
...
crit: Microsoft.Extensions.Hosting.Internal.Host[10]
      The HostOptions.BackgroundServiceExceptionBehavior is configured to StopHost. A BackgroundService has thrown an unhandled exception, and the IHost instance is stopping. To avoid this behavior, configure this to Ignore; however the BackgroundService will not be restarted.
      System.InvalidOperationException: Queue connection lost
...
RunAsync threw InvalidOperationException: Queue connection lost
exit status: 1
$ dotnet run crash.cs -- --ignore; echo "exit status: $?"
info: Faulty[0]
      Faulty is about to fail
fail: Microsoft.Extensions.Hosting.Internal.Host[9]
      BackgroundService failed
      System.InvalidOperationException: Queue connection lost
...
info: Healthy[0]
      Healthy is still running, stopping the demo
RunAsync completed normally
exit status: 0
```

What happened:

- With the default `StopHost`, the failure of `Faulty` stopped the whole host, so `Healthy` never got to print its message (its `Task.Delay` was cancelled).
- **New in .NET 11:** `RunAsync` (and `Run`, `StopAsync`, `WaitForShutdownAsync`) now *throws* the service's exception (an `AggregateException` if several services failed). Up to .NET 10 the host stopped but `RunAsync` completed normally, so a crashed worker exited with status 0 and looked like a clean shutdown. See the [breaking change notice](https://learn.microsoft.com/en-us/dotnet/core/compatibility/extensions/11/ihost-runasync-stopasync-throw-backgroundservice-failure). If you do not catch the exception, the process ends with an "Unhandled exception" message and a non-zero exit status (134 on Linux), which is what an orchestrator needs to see. The `try`/`catch` above turns it into a clean exit status 1.
- With `Ignore`, the failure is logged and the rest of the app keeps running. The failed service is **not** restarted.

Rules of thumb:

- **Keep `StopHost`.** A worker that silently died is worse than a process that exits: the orchestrator (systemd, Kubernetes, a Windows service manager) restarts a dead process, but nobody restarts a dead loop inside a live process.
- **Catch exceptions per item, not per loop.** A consumer that fails on one message should log it, move the message to a dead-letter queue, and continue. Let only truly fatal errors escape `ExecuteAsync`.
- **Set the exit code yourself** if you need a specific one: `Environment.ExitCode = 3;` before calling `StopApplication()`.

### `IHostApplicationLifetime` in practice

Inject `IHostApplicationLifetime` when code needs to react to the lifetime or end the app:

```csharp
class Migrator(IHostApplicationLifetime lifetime, ILogger<Migrator> log) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        await RunMigrationsAsync(ct);
        log.LogInformation("Migrations done, exiting");
        lifetime.StopApplication();          // a "run once" job built on the host
    }
}

// Elsewhere: run code once the app is fully started (for example, print the URLs Kestrel bound).
lifetime.ApplicationStarted.Register(() => log.LogInformation("Ready"));
```

`StopApplication()` only *requests* a stop; it returns immediately and the shutdown happens asynchronously.

## 3. Graceful shutdown

A **graceful shutdown** means: stop taking new work, finish (or hand back) the work in progress, flush buffers, close connections, then exit. Containers and service managers ask for it with the `SIGTERM` signal and kill the process with `SIGKILL` after a grace period (10 seconds by default for `docker stop`, 30 seconds for Kubernetes `terminationGracePeriodSeconds`, 90 seconds for systemd).

The host turns `SIGTERM`, `SIGINT` (Ctrl+C) and `SIGQUIT` into a call to `StopApplication()`. Then:

1. `ApplicationStopping` fires. ASP.NET Core stops accepting new connections.
2. Hosted services are stopped in reverse order. For a `BackgroundService`, `StopAsync` cancels `stoppingToken` and waits for `ExecuteAsync` to finish.
3. The whole stop phase is limited by `HostOptions.ShutdownTimeout` (**30 seconds** by default since .NET 6; it was 5 seconds before). When the timeout expires, the `CancellationToken` passed to `StopAsync` is cancelled and the host stops waiting.
4. `ApplicationStopped` fires, `RunAsync` returns, `Main` continues, and the DI container is disposed.

The next example needs a real signal, so it builds the app to a folder and starts the binary directly. (When you run through `dotnet run`, the signal goes to the `dotnet` CLI process, not to your app.)

```csharp
// file: shutdown/graceful.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.Configure<ConsoleLifetimeOptions>(o => o.SuppressStatusMessages = true);
builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(1));
builder.Services.AddHostedService<QueueWorker>();

using var host = builder.Build();
await host.RunAsync();
Console.WriteLine("Main: host stopped, disposing services");

class QueueWorker(IConfiguration config) : BackgroundService
{
    // Cleanup time in ms; pass --CleanupMs=3000 to exceed the 1 s shutdown timeout.
    readonly int cleanupMs = config.GetValue("CleanupMs", 200);

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        Console.WriteLine("Worker: started, waiting for messages");
        try
        {
            await Task.Delay(Timeout.Infinite, stoppingToken);
        }
        catch (OperationCanceledException)
        {
            Console.WriteLine("Worker: stop requested, finishing the current message");
            await Task.Delay(cleanupMs);          // note: NOT stoppingToken, it is already cancelled
            Console.WriteLine("Worker: cleanup done");
        }
    }

    public override async Task StopAsync(CancellationToken cancellationToken)
    {
        Console.WriteLine("Worker: StopAsync called");
        await base.StopAsync(cancellationToken);   // cancels stoppingToken, waits for ExecuteAsync or the timeout
        Console.WriteLine($"Worker: StopAsync returns (timeout hit: {cancellationToken.IsCancellationRequested})");
    }

    public override void Dispose()
    {
        Console.WriteLine("Worker: Dispose");
        base.Dispose();
    }
}
```

The commands below build once, start the binary in the background, send `SIGTERM` after two seconds (what `docker stop` does), and print the exit status. The second run passes `--CleanupMs=3000`, so the cleanup takes longer than the 1-second `ShutdownTimeout`.

```console
$ cd shutdown
$ dotnet build graceful.cs -o out > /dev/null && echo built
built
$ ./out/graceful & pid=$!; sleep 2; kill -TERM $pid; wait $pid; echo "exit status: $?"
Worker: started, waiting for messages
Worker: StopAsync called
Worker: stop requested, finishing the current message
Worker: cleanup done
Worker: StopAsync returns (timeout hit: False)
Worker: Dispose
Main: host stopped, disposing services
exit status: 0
$ ./out/graceful --CleanupMs=3000 & pid=$!; sleep 2; kill -TERM $pid; wait $pid; echo "exit status: $?"
Worker: started, waiting for messages
Worker: StopAsync called
Worker: stop requested, finishing the current message
Worker: StopAsync returns (timeout hit: True)
Worker: Dispose
Main: host stopped, disposing services
exit status: 0
```

What the two runs show:

- `SIGTERM` led to `StopAsync`, which cancelled `stoppingToken`. The worker's `catch` block ran its cleanup and `ExecuteAsync` returned. The exit status is 0: a requested shutdown is a success.
- In the second run the cleanup needed 3 seconds but the host only waits 1 second. `base.StopAsync` returned with its token cancelled, the host carried on, and **"Worker: cleanup done" never printed**: the process ended while the cleanup was still running. Work that does not finish within `ShutdownTimeout` is lost.
- `Dispose` ran before `Main` continued: `RunAsync` disposes the host, and with it the DI container and every disposable singleton, before it returns.

Guidelines:

- Make `ShutdownTimeout` **shorter** than the grace period of the platform (for example 25 s for a 30 s Kubernetes grace period), so the host finishes its own shutdown before `SIGKILL` arrives.
- Inside `ExecuteAsync`, pass `stoppingToken` to everything that waits (`Task.Delay`, `ReadAsync`, `HttpClient`, EF Core queries). Code that ignores it keeps the host waiting until the timeout.
- For the cleanup itself, use a token that is *not* already cancelled, or no token, as in the example.
- In `StopAsync` overrides, respect the `cancellationToken`: it means "you are out of time".
- ASP.NET Core uses the same mechanism: on `SIGTERM` Kestrel stops accepting connections and waits for in-flight requests until `ShutdownTimeout`.

```csharp
// Program.cs: configure the timeout in code ...
builder.Services.Configure<HostOptions>(o =>
{
    o.ShutdownTimeout = TimeSpan.FromSeconds(25);
    o.ServicesStopConcurrently = true;   // stop independent services in parallel
});
```

```json
// ... or in configuration (appsettings.json); the key is read by the host at startup
{ "shutdownTimeoutSeconds": 25 }
```

There is also `HostOptions.StartupTimeout` (infinite by default): if all `StartAsync` calls together take longer, startup fails with an `OperationCanceledException`.
## 4. Dependency injection basics

**Dependency injection (DI)** means that a class does not create the objects it depends on. It declares them as constructor parameters, and a **container** creates and passes them. The benefits: you can swap an implementation (a fake clock in tests, a different database), objects get the right lifetime automatically, and the dependencies of a class are visible in its constructor.

.NET's built-in container lives in `Microsoft.Extensions.DependencyInjection`. It has two phases:

1. **Registration**: you add `ServiceDescriptor`s to an `IServiceCollection` (a list). Each descriptor says: for *service type* X, use *implementation* Y (a type, an instance or a factory), with *lifetime* Z.
2. **Resolution**: `BuildServiceProvider()` (or `builder.Build()` for a host) turns the list into an `IServiceProvider`, which creates objects on request.

After the provider is built, the registrations are frozen. There is no "register later" and no classpath scanning: if a class is not registered, it cannot be injected.

### Registering and resolving

```csharp
// file: di/basics.cs
#:package Microsoft.Extensions.DependencyInjection@11.0.0
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton<IClock, FixedClock>();          // service type -> implementation type
services.AddSingleton(new GreetingStyle("Hello"));     // a ready-made instance
services.AddTransient<Greeter>();                      // concrete class registered as itself
services.AddTransient<NeedsSomethingMissing>();        // registered, but its dependency is not

using ServiceProvider provider = services.BuildServiceProvider();

var greeter = provider.GetRequiredService<Greeter>();
Console.WriteLine(greeter.Greet("Ada"));

// GetService returns null for unknown services; GetRequiredService throws.
Console.WriteLine(provider.GetService<IDisposable>() is null ? "IDisposable: not registered" : "?");
try
{
    provider.GetRequiredService<NeedsSomethingMissing>();
}
catch (InvalidOperationException ex)
{
    Console.WriteLine(ex.Message);
}

services.AddTransient<IClock, FixedClock>();   // too late: the provider is already built
Console.WriteLine(provider.GetServices<IClock>().Count());

interface IClock { DateTimeOffset Now { get; } }
class FixedClock : IClock { public DateTimeOffset Now => new(2026, 12, 8, 9, 30, 0, TimeSpan.Zero); }
record GreetingStyle(string Word);

// A primary constructor is the usual way to declare dependencies.
class Greeter(IClock clock, GreetingStyle style)
{
    public string Greet(string name) => $"{style.Word}, {name}! It is {clock.Now:HH:mm} UTC.";
}

class NeedsSomethingMissing(IAmNotRegistered x) { public IAmNotRegistered X => x; }
interface IAmNotRegistered;
```

```console
$ cd di
$ dotnet run basics.cs
Hello, Ada! It is 09:30 UTC.
IDisposable: not registered
Unable to resolve service for type 'IAmNotRegistered' while attempting to activate 'NeedsSomethingMissing'.
1
```

The last line prints `1`: the second `IClock` registration was added to the collection after `BuildServiceProvider()`, so the provider never sees it. The message of the exception is worth memorizing: *Unable to resolve service for type X while attempting to activate Y* means "Y is registered, but one of its constructor parameters, X, is not".

The registration methods come in three lifetimes (`AddSingleton`, `AddScoped`, `AddTransient`, see [section 5](#5-service-lifetimes-and-scope-validation)) and several shapes:

| Shape | Example | Notes |
|---|---|---|
| Type to type | `AddScoped<IOrderRepository, SqlOrderRepository>()` | the usual form |
| Concrete type | `AddScoped<OrderService>()` | service type = implementation type |
| Instance | `AddSingleton(TimeProvider.System)` | singleton only; the container does **not** dispose instances you created |
| Factory | `AddScoped<IOrderRepository>(sp => new SqlOrderRepository(sp.GetRequiredService<OrdersDb>(), "orders"))` | any lifetime; use it for constructor arguments the container cannot provide |
| Non-generic | `Add(ServiceDescriptor.Scoped(typeof(IFoo), typeof(Foo)))`, `AddScoped(typeof(IRepo<>), typeof(Repo<>))` | needed for open generics and reflection-driven registration |

### Constructor selection

When a class has several public constructors, the container picks the one with the **most parameters it can satisfy**. If two constructors tie, resolution fails with an "ambiguous constructors" error. Mark the intended one with `[ActivatorUtilitiesConstructor]` only when you create the object with `ActivatorUtilities` ([section 6](#6-advanced-registration)); for normal registrations, the clean fix is a single public constructor.

```csharp
// file: di/ctors.cs
#:package Microsoft.Extensions.DependencyInjection@11.0.0
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton<A>();
services.AddTransient<Picky>();
using var provider = services.BuildServiceProvider();
provider.GetRequiredService<Picky>();

class A;
class B;   // not registered

class Picky
{
    public Picky() => Console.WriteLine("Picky()");
    public Picky(A a) => Console.WriteLine("Picky(A)");          // chosen: most parameters that can be resolved
    public Picky(A a, B b) => Console.WriteLine("Picky(A, B)");  // skipped: B is not registered
}
```

```console
$ cd di
$ dotnet run ctors.cs
Picky(A)
```

Other things the container can inject without registration:

- `IServiceProvider` itself (the current scope's provider), and `IServiceScopeFactory`;
- optional parameters with default values (`ILogger? log = null`, `int retries = 3`) when the service is not registered;
- `IEnumerable<T>` of any service (empty if none registered).

It cannot inject primitive values such as `string connectionString`: wrap them in an options class ([section 10](#10-the-options-pattern)) or use a factory.

### Service locator vs injection

Calling `provider.GetRequiredService<T>()` from inside your classes is the **service locator** anti-pattern: dependencies become invisible, and tests must build a whole container. Resolve from `IServiceProvider` only at the **composition root** (the startup code) and in infrastructure code that genuinely decides at run time what to create (a message dispatcher, a factory). Everywhere else, take dependencies in the constructor.

> **Java comparison.** `services.AddScoped<IOrderRepository, SqlOrderRepository>()` is the equivalent of a Spring `@Bean` method or a `@Repository`-annotated class found by component scanning. Constructor injection works the same way; field and setter injection (`@Autowired` on a field) do not exist in the built-in container. Spring beans are singletons by default; in .NET you always state the lifetime.

## 5. Service lifetimes and scope validation

Every registration has one of three **lifetimes**:

| Lifetime | One instance per… | Typical use |
|---|---|---|
| **Singleton** | container (the whole app) | stateless services, caches, `HttpClient` handlers, configuration objects, `TimeProvider` |
| **Scoped** | scope; ASP.NET Core creates one scope per HTTP request | EF Core `DbContext`, unit of work, per-request user context, `OrderService` |
| **Transient** | resolution: a new instance every time it is injected | lightweight, stateless helpers |

A **scope** is a child provider created with `IServiceScopeFactory.CreateScope()` (or `CreateAsyncScope()`). Scoped services resolved from it are shared inside the scope and disposed when the scope is disposed. ASP.NET Core creates a scope for every request, so a scoped `DbContext` is shared by all classes that handle the same request and is disposed when the response is sent. Outside ASP.NET Core you create scopes yourself.

### Seeing the lifetimes

Each class below takes a number from a shared counter when it is created, so you can see which instances are shared.

```csharp
// file: di/lifetimes.cs
#:package Microsoft.Extensions.DependencyInjection@11.0.0
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton<SingletonDep>();
services.AddScoped<ScopedDep>();
services.AddTransient<TransientDep>();
services.AddTransient<Consumer>();
using var root = services.BuildServiceProvider();

foreach (var scopeName in new[] { "scope 1", "scope 2" })
{
    using IServiceScope scope = root.CreateScope();
    for (var i = 1; i <= 2; i++)
    {
        var c = scope.ServiceProvider.GetRequiredService<Consumer>();
        Console.WriteLine($"{scopeName}, resolve {i}: {c}");
    }
}   // scoped and transient instances of the scope are disposed here

abstract class Numbered
{
    static int next;
    public int Id { get; } = ++next;
    public override string ToString() => $"{GetType().Name[..^3]}#{Id}";
}
class SingletonDep : Numbered;
class ScopedDep : Numbered;
class TransientDep : Numbered;

class Consumer(SingletonDep s, ScopedDep sc, TransientDep t)
{
    public override string ToString() => $"{s} {sc} {t}";
}
```

```console
$ cd di
$ dotnet run lifetimes.cs
scope 1, resolve 1: Singleton#1 Scoped#2 Transient#3
scope 1, resolve 2: Singleton#1 Scoped#2 Transient#4
scope 2, resolve 1: Singleton#1 Scoped#5 Transient#6
scope 2, resolve 2: Singleton#1 Scoped#5 Transient#7
```

The singleton (#1) is the same everywhere. The scoped instance is shared within one scope and different across scopes. The transient instance is new on every resolution.

### Captive dependencies

The rule: **a service may only depend on services that live at least as long as itself.** A singleton that takes a scoped service in its constructor keeps that one scoped instance alive for the whole life of the app. This is a **captive dependency**: the scoped `DbContext` captured by a singleton is shared by all requests at once, is never disposed, and is not thread-safe. The bug shows up as "A second operation was started on this context instance" under load, or as stale data.

The container can detect this. **Scope validation** (`ValidateScopes`) throws when:

- a scoped service is resolved from the root provider (outside any scope), or
- a singleton depends (directly or indirectly) on a scoped service.

**Build-time validation** (`ValidateOnBuild`) tries to create every registered service's constructor call graph when the provider is built, so missing registrations and captive dependencies are found at startup instead of at the first request.

```csharp
// file: di/captive.cs
#:package Microsoft.Extensions.DependencyInjection@11.0.0
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddScoped<OrdersDbContext>();
services.AddSingleton<PriceCache>();        // BUG: singleton -> scoped

// 1. No validation (the default of BuildServiceProvider()): the bug goes unnoticed.
using (var provider = services.BuildServiceProvider())
{
    var a = provider.GetRequiredService<PriceCache>();
    using var scope = provider.CreateScope();
    var b = scope.ServiceProvider.GetRequiredService<PriceCache>();
    Console.WriteLine($"Same DbContext in every 'request': {ReferenceEquals(a.Db, b.Db)}");
}

// 2. With validation: the container refuses to build.
try
{
    services.BuildServiceProvider(new ServiceProviderOptions { ValidateScopes = true, ValidateOnBuild = true });
}
catch (AggregateException ex)
{
    foreach (var inner in ex.InnerExceptions) Console.WriteLine(inner.Message);
}

// 3. Resolving a scoped service from the root provider.
var services2 = new ServiceCollection();
services2.AddScoped<OrdersDbContext>();
using var root = services2.BuildServiceProvider(validateScopes: true);
try
{
    root.GetRequiredService<OrdersDbContext>();
}
catch (InvalidOperationException ex)
{
    Console.WriteLine(ex.Message);
}

class OrdersDbContext;
class PriceCache(OrdersDbContext db) { public OrdersDbContext Db => db; }
```

```console
$ cd di
$ dotnet run captive.cs
Same DbContext in every 'request': True
Error while validating the service descriptor 'ServiceType: PriceCache Lifetime: Singleton ImplementationType: PriceCache': Cannot consume scoped service 'OrdersDbContext' from singleton 'PriceCache'.
Cannot resolve scoped service 'OrdersDbContext' from root provider.
```

**The host turns both validations on in the `Development` environment only** (`Host.CreateApplicationBuilder` and `WebApplication.CreateBuilder` both do). So the same bug crashes at startup on a developer machine and runs silently in production. Two consequences:

- Run your app (and your integration tests, see [guide 05](05-testing.md)) in `Development` at least once in CI, or turn validation on everywhere:

```csharp
builder.Services.AddScoped<OrdersDbContext>();
// HostApplicationBuilder: validate in every environment.
builder.ConfigureContainer(new DefaultServiceProviderFactory(new ServiceProviderOptions
{
    ValidateScopes = true,
    ValidateOnBuild = true,
}));
```

- `ValidateOnBuild` cannot see services resolved through factories (`sp => ...`) or through `IServiceProvider` at run time: it only walks constructor graphs.

The same host in both environments:

```csharp
// file: di/envvalidation.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddScoped<OrdersDbContext>();
builder.Services.AddSingleton<PriceCache>();
try
{
    using var host = builder.Build();
    Console.WriteLine($"{builder.Environment.EnvironmentName}: host built, captive dependency NOT detected");
}
catch (AggregateException ex)
{
    Console.WriteLine($"{builder.Environment.EnvironmentName}: {ex.InnerExceptions[0].Message}");
}

class OrdersDbContext;
class PriceCache(OrdersDbContext db) { public OrdersDbContext Db => db; }
```

```console
$ cd di
$ dotnet run envvalidation.cs
Production: host built, captive dependency NOT detected
$ DOTNET_ENVIRONMENT=Development dotnet run envvalidation.cs
Development: Error while validating the service descriptor 'ServiceType: PriceCache Lifetime: Singleton ImplementationType: PriceCache': Cannot consume scoped service 'OrdersDbContext' from singleton 'PriceCache'.
```

### Choosing a lifetime

- Start with **scoped** for application services (`OrderService`) and anything that touches a `DbContext`.
- Use **singleton** for stateless or thread-safe services, and for expensive objects. A singleton must be thread-safe: it is used by all requests at once.
- Use **transient** for cheap stateless helpers. Avoid transient `IDisposable` services resolved from the root provider (next section).
- If a singleton really needs a scoped service *sometimes* (a background worker that needs a `DbContext` per message), inject `IServiceScopeFactory` and create a scope per unit of work ([section 7](#7-scopes-disposal-decorators-and-third-party-containers)).

| From \ may depend on → | Singleton | Scoped | Transient |
|---|---|---|---|
| Singleton | yes | **no** (captive) | yes, but the transient instance then lives as long as the singleton |
| Scoped | yes | yes | yes |
| Transient | yes | yes (when resolved inside a scope) | yes |

> **Java comparison.** Spring's `singleton` and `prototype` scopes match singleton and transient. Spring's `request` scope matches scoped in ASP.NET Core. Spring solves "singleton needs request-scoped bean" with scoped proxies (`@Scope(proxyMode = TARGET_CLASS)`); .NET has no proxies, you create a scope explicitly or inject a factory.

## 6. Advanced registration

### Factories

A factory is a lambda `IServiceProvider -> T`. Use it when the constructor needs something the container cannot provide (a string, a value computed at startup), or to choose an implementation at run time.

```csharp
// file: di/factories.cs
#:package Microsoft.Extensions.DependencyInjection@11.0.0
using Microsoft.Extensions.DependencyInjection;

var useFakePayments = args.Contains("--fake");

var services = new ServiceCollection();
services.AddSingleton(TimeProvider.System);
services.AddSingleton<IPaymentGateway>(sp => useFakePayments
    ? new FakeGateway()
    : new HttpGateway("https://payments.example.com", sp.GetRequiredService<TimeProvider>()));

// ActivatorUtilities: let the container fill the parameters it knows, pass the rest yourself.
services.AddScoped(sp => ActivatorUtilities.CreateInstance<ReportJob>(sp, "monthly"));

using var provider = services.BuildServiceProvider();
Console.WriteLine(provider.GetRequiredService<IPaymentGateway>().Name);
using var scope = provider.CreateScope();
Console.WriteLine(scope.ServiceProvider.GetRequiredService<ReportJob>().Describe());

interface IPaymentGateway { string Name { get; } }
class FakeGateway : IPaymentGateway { public string Name => "fake gateway"; }
class HttpGateway(string baseUrl, TimeProvider clock) : IPaymentGateway
{
    public string Name => $"HTTP gateway at {baseUrl} (clock: {clock.GetType().Name})";
}
class ReportJob(TimeProvider clock, string kind)   // 'kind' is passed explicitly
{
    public string Describe() => $"{kind} report job using {clock.GetType().Name}";
}
```

```console
$ cd di
$ dotnet run factories.cs
HTTP gateway at https://payments.example.com (clock: SystemTimeProvider)
monthly report job using SystemTimeProvider
$ dotnet run factories.cs -- --fake
fake gateway
monthly report job using SystemTimeProvider
```

Factories run every time the lifetime requires a new instance (once for a singleton, once per scope, once per resolution). Keep them cheap and do not capture a scoped `sp` in a singleton.

### Open generics

Register a generic implementation once for all type arguments:

```csharp
// file: di/opengenerics.cs
#:package Microsoft.Extensions.DependencyInjection@11.0.0
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton(typeof(IRepository<>), typeof(InMemoryRepository<>));   // open generic
services.AddSingleton<IRepository<Customer>, CustomerRepository>();           // closed: wins for Customer

using var provider = services.BuildServiceProvider();
var orders = provider.GetRequiredService<IRepository<Order>>();
orders.Add(new Order(1));
orders.Add(new Order(2));
Console.WriteLine($"{orders.GetType().Name}: {orders.Count} orders");
Console.WriteLine(provider.GetRequiredService<IRepository<Customer>>().GetType().Name);
Console.WriteLine(ReferenceEquals(orders, provider.GetRequiredService<IRepository<Order>>()));

interface IRepository<T> { void Add(T item); int Count { get; } }
class InMemoryRepository<T> : IRepository<T>
{
    readonly List<T> items = [];
    public void Add(T item) => items.Add(item);
    public int Count => items.Count;
}
record Order(int Id);
record Customer(string Name);
class CustomerRepository : InMemoryRepository<Customer>;
```

```console
$ cd di
$ dotnet run opengenerics.cs
InMemoryRepository`1: 2 orders
CustomerRepository
True
```

`ILogger<T>` and `IOptions<T>` are registered exactly this way by the framework. A closed registration (`IRepository<Customer>`) takes precedence over the open one. Generic constraints on the implementation are respected: if `InMemoryRepository<T> where T : class` cannot be closed over a type, that registration is skipped.

### Multiple implementations and `IEnumerable<T>`

You may register the same service type several times. Then:

- injecting `T` gives you the **last** registration;
- injecting `IEnumerable<T>` gives you **all** of them, in registration order.

This is how you build plug-in lists: notification channels, validation rules, pipeline steps.

```csharp
// file: di/multiple.cs
#:package Microsoft.Extensions.DependencyInjection@11.0.0
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;   // TryAdd*, Replace, RemoveAll

var services = new ServiceCollection();
services.AddSingleton<INotifier, EmailNotifier>();
services.AddSingleton<INotifier, SmsNotifier>();
services.AddSingleton<OrderPlacedHandler>();

// TryAdd: register only if NO registration for the service type exists yet.
services.TryAddSingleton<INotifier, PushNotifier>();               // ignored

// TryAddEnumerable: register only if this exact (service, implementation) pair is new.
services.TryAddEnumerable(ServiceDescriptor.Singleton<INotifier, SmsNotifier>());  // ignored (duplicate)
services.TryAddEnumerable(ServiceDescriptor.Singleton<INotifier, PushNotifier>()); // added

using (var provider = services.BuildServiceProvider())
{
    Console.WriteLine($"INotifier -> {provider.GetRequiredService<INotifier>().GetType().Name}");
    provider.GetRequiredService<OrderPlacedHandler>().Handle(42);
}

// Replace: swap the FIRST registration of the service type; RemoveAll: drop them all.
services.Replace(ServiceDescriptor.Singleton<INotifier, ConsoleNotifier>());
Console.WriteLine(string.Join(", ", services.Where(d => d.ServiceType == typeof(INotifier))
                                            .Select(d => d.ImplementationType!.Name)));
services.RemoveAll<INotifier>();
Console.WriteLine($"after RemoveAll: {services.Count(d => d.ServiceType == typeof(INotifier))} notifiers");

interface INotifier { string Send(int orderId); }
class EmailNotifier : INotifier { public string Send(int id) => $"email for order {id}"; }
class SmsNotifier : INotifier { public string Send(int id) => $"SMS for order {id}"; }
class PushNotifier : INotifier { public string Send(int id) => $"push for order {id}"; }
class ConsoleNotifier : INotifier { public string Send(int id) => $"console for order {id}"; }

class OrderPlacedHandler(IEnumerable<INotifier> notifiers)
{
    public void Handle(int orderId)
    {
        foreach (var n in notifiers) Console.WriteLine($"  {n.Send(orderId)}");
    }
}
```

```console
$ cd di
$ dotnet run multiple.cs
INotifier -> PushNotifier
  email for order 42
  SMS for order 42
  push for order 42
SmsNotifier, PushNotifier, ConsoleNotifier
after RemoveAll: 0 notifiers
```

Look at the last two lines: `TryAddSingleton<INotifier, PushNotifier>()` was ignored because `INotifier` already had registrations, but `TryAddEnumerable` added `PushNotifier` because that *pair* was new. Single injection of `INotifier` returns the last registration, `PushNotifier`. And `Replace` did not keep the position: it **removed the first** `INotifier` registration (`EmailNotifier`) and **appended** `ConsoleNotifier` at the end, which matters if you rely on `IEnumerable<T>` order.

Where each method fits:

| Method | Use it for |
|---|---|
| `Add*` | your application's registrations |
| `TryAdd*` | **library** code that registers a default the application may override (register yours first, or after: `TryAdd` never overwrites) |
| `TryAddEnumerable` | library code adding one item to a list (`IHostedService`, `IConfigureOptions<T>`) without duplicating it when the library's `AddXyz()` is called twice |
| `Replace` / `RemoveAll` | tests and advanced overrides (for example replacing a real service in `WebApplicationFactory`, see [guide 05](05-testing.md)) |

A well-behaved library extension method looks like this:

```csharp
public static class OrdersServiceCollectionExtensions
{
    public static IServiceCollection AddOrders(this IServiceCollection services)
    {
        services.TryAddSingleton(TimeProvider.System);          // app may already have registered a fake clock
        services.TryAddScoped<IOrderRepository, InMemoryOrderRepository>();
        services.TryAddScoped<OrderService>();
        services.TryAddEnumerable(ServiceDescriptor.Singleton<IHostedService, OrderExpiryWorker>());
        return services;                                          // allows chaining
    }
}
```

### Keyed services

**Keyed services** (since .NET 8) register several implementations of one service type under different **keys**, and inject a specific one by key. Before .NET 8 you needed a factory or a dictionary for this.

```csharp
// file: di/keyed.cs
#:package Microsoft.Extensions.DependencyInjection@11.0.0
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddKeyedSingleton<IShippingCalculator, StandardShipping>("standard");
services.AddKeyedSingleton<IShippingCalculator, ExpressShipping>("express");
services.AddKeyedSingleton<IShippingCalculator, ExpressShipping>(ShippingRegion.International); // any object can be a key
services.AddKeyedTransient<ICache, NamedCache>(KeyedService.AnyKey);   // fallback for every key
services.AddSingleton<Checkout>();

using var provider = services.BuildServiceProvider();

// 1. Resolve by key from the provider.
var express = provider.GetRequiredKeyedService<IShippingCalculator>("express");
Console.WriteLine($"express: {express.Cost(2.0m)}");

// 2. Inject by key with [FromKeyedServices].
provider.GetRequiredService<Checkout>().Print();

// 3. AnyKey registration + [ServiceKey]: the implementation learns which key was asked for.
Console.WriteLine(provider.GetRequiredKeyedService<ICache>("prices").Describe());
Console.WriteLine(provider.GetRequiredKeyedService<ICache>("stock").Describe());

// 4. Keyed and non-keyed registrations are separate.
Console.WriteLine($"non-keyed IShippingCalculator: {provider.GetService<IShippingCalculator>() is null}");

enum ShippingRegion { Domestic, International }
interface IShippingCalculator { decimal Cost(decimal kg); }
class StandardShipping : IShippingCalculator { public decimal Cost(decimal kg) => 4.90m + kg * 0.5m; }
class ExpressShipping : IShippingCalculator { public decimal Cost(decimal kg) => 12.00m + kg * 1.5m; }

interface ICache { string Describe(); }
class NamedCache([ServiceKey] object key) : ICache
{
    public string Describe() => $"cache '{key}'";
}

class Checkout(
    [FromKeyedServices("standard")] IShippingCalculator standard,
    [FromKeyedServices(ShippingRegion.International)] IShippingCalculator international)
{
    public void Print() =>
        Console.WriteLine($"standard: {standard.Cost(2.0m)}, international: {international.Cost(2.0m)}");
}
```

```console
$ cd di
$ dotnet run keyed.cs
express: 15.00
standard: 5.90, international: 15.00
cache 'prices'
cache 'stock'
non-keyed IShippingCalculator: True
```

Notes:

- Keys are compared with `Equals`, so strings, enums and constants work well. Prefer constants or enums to repeated string literals.
- `[FromKeyedServices]` works in constructors, in minimal API handlers and in hub methods (see [guide 07](07-aspnet-core.md)).
- `KeyedService.AnyKey` registers a fallback that serves any key without a specific registration. `[ServiceKey]` injects the key that was requested.
- `GetKeyedServices<T>(key)` returns all registrations with that key, like `IEnumerable<T>` for non-keyed services.
- Keyed services are a good fit for "a few named variants" (two payment providers, a cache per region). For "pick the strategy by data at run time", a small factory class that receives `IServiceProvider` and calls `GetRequiredKeyedService` keeps the decision in one place.

> **Java comparison.** Keyed services are the equivalent of Spring's `@Qualifier("express")` on injection points, with `AddKeyed*` playing the role of `@Bean @Qualifier`. Injecting `IEnumerable<T>` is like injecting `List<T>` of all beans of a type.

### Asking whether a service exists

`IServiceProviderIsService` (and `IServiceProviderIsKeyedService`) answers "is this type resolvable?" without creating anything. Frameworks use it, for example minimal APIs use it to decide whether a handler parameter comes from DI or from the request body.

```csharp
var isService = provider.GetRequiredService<IServiceProviderIsService>();
bool canInject = isService.IsService(typeof(IShippingCalculator));   // false: only keyed registrations
```

## 7. Scopes, disposal, decorators and third-party containers

### Scoped services inside a background service

A hosted service is a singleton, so it cannot take a scoped service such as a `DbContext` in its constructor (that is a captive dependency, [section 5](#5-service-lifetimes-and-scope-validation)). Inject `IServiceScopeFactory` instead and create **one scope per unit of work**: per message, per batch, per timer tick. Everything resolved inside the scope is disposed when the scope ends, exactly like an HTTP request in ASP.NET Core.

```csharp
// file: di/scopedworker.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using System.Threading.Channels;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.Configure<ConsoleLifetimeOptions>(o => o.SuppressStatusMessages = true);
builder.Services.AddSingleton(Channel.CreateUnbounded<int>());   // an in-process queue of order ids
builder.Services.AddScoped<OrdersDbContext>();
builder.Services.AddScoped<OrderProcessor>();
builder.Services.AddHostedService<OrderQueueWorker>();
using var host = builder.Build();

var queue = host.Services.GetRequiredService<Channel<int>>();
foreach (var id in new[] { 101, 102 }) queue.Writer.TryWrite(id);
queue.Writer.Complete();          // no more messages: the worker loop ends after draining
await host.RunAsync();

class OrderQueueWorker(Channel<int> queue, IServiceScopeFactory scopes, IHostApplicationLifetime lifetime)
    : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await foreach (var orderId in queue.Reader.ReadAllAsync(stoppingToken))
        {
            // A new scope per message: fresh DbContext, disposed at the end of the block.
            await using AsyncServiceScope scope = scopes.CreateAsyncScope();
            var processor = scope.ServiceProvider.GetRequiredService<OrderProcessor>();
            await processor.ProcessAsync(orderId, stoppingToken);
        }
        lifetime.StopApplication();
    }
}

class OrderProcessor(OrdersDbContext db)
{
    public Task ProcessAsync(int orderId, CancellationToken ct)
    {
        Console.WriteLine($"processing order {orderId} with {db}");
        return Task.CompletedTask;
    }
}

class OrdersDbContext : IAsyncDisposable
{
    static int created;
    readonly int id = ++created;
    public override string ToString() => $"DbContext#{id}";
    public ValueTask DisposeAsync()
    {
        Console.WriteLine($"{this} disposed");
        return ValueTask.CompletedTask;
    }
}
```

```console
$ cd di
$ dotnet run scopedworker.cs
processing order 101 with DbContext#1
DbContext#1 disposed
processing order 102 with DbContext#2
DbContext#2 disposed
```

Use `CreateAsyncScope()` with `await using` (since .NET 6) whenever any scoped service may implement only `IAsyncDisposable` (EF Core's `DbContext` implements both). The plain `using var scope = CreateScope()` calls the synchronous `Dispose`, which throws for async-only services, as the next example shows.

### Disposal rules

The container disposes the objects **it created**, when their owner (scope or root provider) is disposed:

- scoped and transient services: when their scope is disposed;
- singletons and transients resolved from the root: when the root provider is disposed (at app shutdown);
- objects you passed in as instances (`AddSingleton(myObject)`): **never**, you own them;
- in reverse order of creation.

```csharp
// file: di/disposal.cs
#:package Microsoft.Extensions.DependencyInjection@11.0.0
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton<Connection>();
services.AddScoped<UnitOfWork>();
services.AddTransient<Buffer>();
services.AddSingleton(new Owned("created by me"));      // instance: not disposed by the container
services.AddScoped<AsyncOnly>();

var root = services.BuildServiceProvider();
root.GetRequiredService<Owned>();

using (var scope = root.CreateScope())
{
    scope.ServiceProvider.GetRequiredService<UnitOfWork>();
    scope.ServiceProvider.GetRequiredService<Buffer>();
    Console.WriteLine("-- leaving scope");
}

// Transient disposables resolved from the ROOT are tracked until the root is disposed.
for (var i = 0; i < 3; i++) root.GetRequiredService<Buffer>();
Console.WriteLine("-- 3 transient Buffers resolved from root, none disposed yet");

// A service that implements only IAsyncDisposable cannot be disposed synchronously.
try
{
    using var scope = root.CreateScope();
    scope.ServiceProvider.GetRequiredService<AsyncOnly>();
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"sync dispose failed: {ex.Message}");
}

Console.WriteLine("-- disposing root");
await root.DisposeAsync();

class Noisy : IDisposable
{
    public void Dispose() => Console.WriteLine($"dispose {GetType().Name}");
}
class Connection : Noisy;
class UnitOfWork(Connection c) : Noisy { public Connection C => c; }
class Buffer : Noisy;
class Owned(string note) : Noisy { public string Note => note; }
class AsyncOnly : IAsyncDisposable
{
    public ValueTask DisposeAsync() { Console.WriteLine("dispose AsyncOnly"); return default; }
}
```

```console
$ cd di
$ dotnet run disposal.cs
-- leaving scope
dispose Buffer
dispose UnitOfWork
-- 3 transient Buffers resolved from root, none disposed yet
sync dispose failed: 'AsyncOnly' type only implements IAsyncDisposable. Use DisposeAsync to dispose the container.
-- disposing root
dispose Buffer
dispose Buffer
dispose Buffer
dispose Connection
```

Reading the output:

- Leaving the scope disposed `Buffer` and `UnitOfWork`, in reverse creation order. `Connection` is a singleton, so it survived.
- The three `Buffer`s resolved from the root were only disposed with the root. In a long-running app, resolving transient disposables from the root provider in a loop is a **memory leak**: the root keeps a reference to every one of them. Resolve them inside a scope instead.
- `Owned` was never disposed: the container does not own instances you created.
- Disposing a scope synchronously threw because `AsyncOnly` implements only `IAsyncDisposable`. Use `CreateAsyncScope()`/`await using` and `DisposeAsync()` on the root. (The host already does: `RunAsync` disposes the container asynchronously.)

### Decorators

A **decorator** wraps a service with another implementation of the same interface to add behavior: caching, logging, retries, metrics. The built-in container has no `Decorate` method, but a factory does the job:

```csharp
// file: di/decorator.cs
#:package Microsoft.Extensions.DependencyInjection@11.0.0
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddScoped<SqlOrderRepository>();                  // the real one, registered as itself
services.AddScoped<IOrderRepository>(sp =>                 // the interface resolves to the decorator
    new CachingOrderRepository(sp.GetRequiredService<SqlOrderRepository>()));

using var provider = services.BuildServiceProvider();
using var scope = provider.CreateScope();
var repo = scope.ServiceProvider.GetRequiredService<IOrderRepository>();
Console.WriteLine(repo.Find(7));
Console.WriteLine(repo.Find(7));

interface IOrderRepository { string Find(int id); }

class SqlOrderRepository : IOrderRepository
{
    public string Find(int id) { Console.WriteLine($"  SQL query for order {id}"); return $"Order {id}"; }
}

class CachingOrderRepository(IOrderRepository inner) : IOrderRepository
{
    readonly Dictionary<int, string> cache = [];
    public string Find(int id)
    {
        if (cache.TryGetValue(id, out var hit)) return hit + " (cached)";
        return cache[id] = inner.Find(id);
    }
}
```

```console
$ cd di
$ dotnet run decorator.cs
  SQL query for order 7
Order 7
Order 7 (cached)
```

### Scrutor: scanning and decorating

[Scrutor](https://github.com/khellang/Scrutor) is a small, popular library that adds two features to the built-in container (it does not replace it):

- `Scan`: register classes found by convention in an assembly ("every class implementing `IOrderRule`"), the closest thing to Spring's component scanning;
- `Decorate`: wrap an existing registration, keeping its lifetime.

```csharp
// file: di/scrutordemo.cs
#:package Scrutor@7.0.0
#:package Microsoft.Extensions.DependencyInjection@11.0.0
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();

services.Scan(scan => scan
    .FromAssemblyOf<IOrderRule>()                               // this assembly
    .AddClasses(classes => classes.AssignableTo<IOrderRule>(), publicOnly: false)
    .AsImplementedInterfaces()
    .WithSingletonLifetime());

services.AddScoped<IOrderRepository, SqlOrderRepository>();
services.Decorate<IOrderRepository, LoggingOrderRepository>(); // wraps the registration above

using var provider = services.BuildServiceProvider();
foreach (var rule in provider.GetServices<IOrderRule>().OrderBy(r => r.GetType().Name))
    Console.WriteLine($"rule: {rule.GetType().Name}");

using var scope = provider.CreateScope();
Console.WriteLine(scope.ServiceProvider.GetRequiredService<IOrderRepository>().Find(3));

interface IOrderRule { bool Check(decimal total); }
class MaxTotalRule : IOrderRule { public bool Check(decimal total) => total <= 10_000; }
class PositiveTotalRule : IOrderRule { public bool Check(decimal total) => total > 0; }

interface IOrderRepository { string Find(int id); }
class SqlOrderRepository : IOrderRepository { public string Find(int id) => $"Order {id}"; }
class LoggingOrderRepository(IOrderRepository inner) : IOrderRepository
{
    public string Find(int id) { Console.WriteLine($"  Find({id}) called"); return inner.Find(id); }
}
```

```console
$ cd di
$ dotnet run scrutordemo.cs
rule: MaxTotalRule
rule: PositiveTotalRule
  Find(3) called
Order 3
```

> **Name your file differently from the packages it uses.** This file was first called `scrutor.cs`. The build failed with `error NU1108: Cycle detected. scrutor -> Scrutor (>= 7.0.0)`: a file-based app becomes a project named after the file, and NuGet treats a project named `scrutor` referencing the package `Scrutor` as a dependency cycle (package ids are case-insensitive). The same happens with `autofac.cs`, `serilog.cs`, and so on.

`publicOnly: false` is needed here because the classes in a file-based app are `internal` (C# makes top-level types internal unless you write `public`), and `AddClasses` only picks **public** classes by default. Without it, the scan silently registered nothing and no rule was printed. This is the typical failure of convention-based registration: no error, just a missing service.

Assembly scanning is reflection, so it is not compatible with trimming and Native AOT ([guide 10](10-performance-and-low-level.md)). Use scanning sparingly. Explicit registrations are easier to search, and convention-based registration can silently pick up a class you did not mean to register.

### When to use a third-party container

The built-in container deliberately supports only constructor injection, three lifetimes, keyed services, open generics and `IEnumerable<T>`. Third-party containers (Autofac, DryIoc, Lamar, Simple Injector) add:

- property injection, named/metadata registrations, lazy and owned instances (`Lazy<T>`, `Owned<T>`, `Func<T>` factories);
- modules, assembly scanning and decorators built in;
- child lifetime scopes with their own registrations (multi-tenant apps);
- interception (AOP proxies).

Plug one in through `IServiceProviderFactory<TBuilder>`; all `Microsoft.Extensions.*` registrations keep working:

```csharp
// file: di/autofacdemo.cs
#:package Microsoft.Extensions.Hosting@11.0.0
#:package Autofac.Extensions.DependencyInjection@11.0.3
using Autofac;
using Autofac.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddSingleton(TimeProvider.System);           // normal registrations still work

builder.ConfigureContainer(new AutofacServiceProviderFactory(), autofac =>
{
    autofac.RegisterType<ReportGenerator>().AsSelf();
    autofac.RegisterType<CsvFormatter>().Named<IFormatter>("csv");
});

using var host = builder.Build();
// Autofac's Func<string, T> style factories and Lazy<T> come for free:
var generator = host.Services.GetRequiredService<ReportGenerator>();
Console.WriteLine(generator.Run());

interface IFormatter { string Format(string s); }
class CsvFormatter : IFormatter { public string Format(string s) => $"\"{s}\";"; }
class ReportGenerator(ILifetimeScope scope, Lazy<TimeProvider> clock)
{
    public string Run() =>
        scope.ResolveNamed<IFormatter>("csv").Format("orders") + $" lazy clock created: {clock.IsValueCreated}";
}
```

```console
$ cd di
$ dotnet run autofacdemo.cs
"orders"; lazy clock created: False
```

Recommendation: stay with the built-in container unless you need one of those features. It is the fastest option, it is what every library and sample assumes, and it supports Native AOT. Most "I need Autofac" cases are solved by a factory, keyed services, `IEnumerable<T>` or Scrutor.

## 8. Configuration sources and precedence

**Configuration** in .NET is a flat dictionary of string keys to string values, assembled from several **providers**. Hierarchy is expressed in the key with a colon: the JSON

```json
{ "Orders": { "Payment": { "Provider": "Stripe" } } }
```

becomes the key `Orders:Payment:Provider` with the value `Stripe`. Arrays become numbered keys (`Orders:Regions:0`, `Orders:Regions:1`). Keys are **case-insensitive**.

Every provider adds keys; when two providers have the same key, the provider added **later wins**. That simple rule gives you layered configuration: defaults in `appsettings.json`, overrides per environment, secrets from user secrets or a vault, and final overrides from environment variables and the command line.

### Precedence in action

```json
// file: config/appsettings.json
{
  "Orders": {
    "MaxItems": 50,
    "Currency": "EUR",
    "Payment": { "Provider": "Stripe", "TimeoutSeconds": 10 },
    "Regions": [ "eu-west", "eu-central" ]
  },
  "ConnectionStrings": {
    "orders": "Host=localhost;Database=orders"
  }
}
```

```json
// file: config/appsettings.Development.json
{
  "Orders": {
    "Payment": { "Provider": "Fake" }
  }
}
```

JSON configuration files may contain `//` comments and trailing commas; the JSON provider allows both.

```csharp
// file: config/precedence.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);
IConfiguration config = builder.Configuration;

foreach (var key in new[] { "Orders:MaxItems", "Orders:Currency", "Orders:Payment:Provider",
                            "Orders:Payment:TimeoutSeconds", "Orders:Regions:1" })
    Console.WriteLine($"{key,-30} = {config[key]}");
Console.WriteLine($"{"connection string",-30} = {config.GetConnectionString("orders")}");
```

```console
$ cd config
$ dotnet run precedence.cs
Orders:MaxItems                = 50
Orders:Currency                = EUR
Orders:Payment:Provider        = Stripe
Orders:Payment:TimeoutSeconds  = 10
Orders:Regions:1               = eu-central
connection string              = Host=localhost;Database=orders
$ DOTNET_ENVIRONMENT=Development dotnet run precedence.cs
Orders:MaxItems                = 50
Orders:Currency                = EUR
Orders:Payment:Provider        = Fake
Orders:Payment:TimeoutSeconds  = 10
Orders:Regions:1               = eu-central
connection string              = Host=localhost;Database=orders
$ DOTNET_ENVIRONMENT=Development Orders__Payment__Provider=Adyen Orders__MaxItems=75 dotnet run precedence.cs
Orders:MaxItems                = 75
Orders:Currency                = EUR
Orders:Payment:Provider        = Adyen
Orders:Payment:TimeoutSeconds  = 10
Orders:Regions:1               = eu-central
connection string              = Host=localhost;Database=orders
$ Orders__MaxItems=75 dotnet run precedence.cs -- --Orders:MaxItems=99 --Orders:Currency USD /Orders:Regions:1=us-east
Orders:MaxItems                = 99
Orders:Currency                = USD
Orders:Payment:Provider        = Stripe
Orders:Payment:TimeoutSeconds  = 10
Orders:Regions:1               = us-east
connection string              = Host=localhost;Database=orders
```

What each run shows:

1. Only `appsettings.json` applies (the environment is `Production`, and there is no `appsettings.Production.json`).
2. `appsettings.Development.json` overrides one nested key; the rest still comes from `appsettings.json`. Environment files are **merged** key by key, not replaced as a whole.
3. Environment variables override both JSON files. A double underscore `__` in a variable name stands for `:`, because most shells do not allow `:` in variable names.
4. The command line overrides everything. It accepts `--key=value`, `--key value`, `/key=value` and `key=value`.

The usual order of sources, from lowest to highest priority, is therefore:

```text
appsettings.json
appsettings.{Environment}.json
{ApplicationName}.settings.json, {ApplicationName}.settings.{Environment}.json
user secrets                      (Development only)
environment variables
command-line arguments
```

### Environment variables in detail

- All environment variables are loaded without a prefix, so `Orders__MaxItems` maps to `Orders:MaxItems`.
- Variables prefixed with `DOTNET_` (and `ASPNETCORE_` in web apps) are loaded *also* into the **host** configuration, with the prefix removed: `DOTNET_ENVIRONMENT` becomes the host setting `environment`.
- Connection strings have special prefixes for compatibility with Azure App Service: `CUSTOMCONNSTR_orders`, `SQLCONNSTR_orders`, `MYSQLCONNSTR_orders`, `POSTGRESQLCONNSTR_orders` (and a few more) map to `ConnectionStrings:orders`.
- You can add your own prefixed source: `builder.Configuration.AddEnvironmentVariables(prefix: "ORDERS_")` maps `ORDERS_MaxItems` to `MaxItems`.
- In Kubernetes and Docker Compose, environment variables are the normal way to configure a .NET container: `Orders__Payment__Provider: Adyen` in the pod spec. Arrays work too: `Orders__Regions__0=us-east`.

### User secrets

**User secrets** keep development secrets (API keys, passwords) out of the source tree. They are stored in a JSON file in your user profile, outside the project: `~/.microsoft/usersecrets/<id>/secrets.json` on Linux and macOS, `%APPDATA%\Microsoft\UserSecrets\<id>\secrets.json` on Windows. They are **not encrypted**; they are only kept out of Git. The host loads them only in the `Development` environment.

A project needs a `UserSecretsId` property, which `dotnet user-secrets init` adds. File-based apps get a stable id automatically (a hash of the file path), and the commands take `--file`. In the example below, the `APPDATA` variable points the secrets store to a folder inside the example directory, so the demo leaves nothing in your profile; in real use you leave it unset.

```csharp
// file: config/secrets.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);
var key = builder.Configuration["Payments:ApiKey"];
Console.WriteLine($"{builder.Environment.EnvironmentName}: ApiKey is {(key is null ? "missing" : "set, " + key.Length + " chars")}");
```

```console
$ cd config
$ export APPDATA=$PWD/appdata; dotnet user-secrets set "Payments:ApiKey" "sk_test_123456" --file secrets.cs
Successfully saved Payments:ApiKey to the secret store.
$ export APPDATA=$PWD/appdata; dotnet user-secrets list --file secrets.cs
Payments:ApiKey = sk_test_123456
$ export APPDATA=$PWD/appdata; DOTNET_ENVIRONMENT=Development dotnet run secrets.cs
Development: ApiKey is set, 14 chars
$ export APPDATA=$PWD/appdata; dotnet run secrets.cs
Production: ApiKey is missing
```

In production, secrets come from environment variables injected by the platform, from mounted files (`AddKeyPerFile` reads one file per key, the Docker and Kubernetes secrets layout), or from a vault provider such as Azure Key Vault (`Azure.Extensions.AspNetCore.Configuration.Secrets`), AWS Secrets Manager or HashiCorp Vault (community packages). These are just more configuration providers, added after the JSON files.

### In-memory and other built-in providers

| Provider | Method | Package (included in `Microsoft.Extensions.Hosting`?) |
|---|---|---|
| JSON | `AddJsonFile("x.json", optional: true, reloadOnChange: true)` | `Microsoft.Extensions.Configuration.Json` (yes) |
| Environment variables | `AddEnvironmentVariables(prefix)` | `...EnvironmentVariables` (yes) |
| Command line | `AddCommandLine(args, switchMappings)` | `...CommandLine` (yes) |
| User secrets | `AddUserSecrets<Program>()` | `...UserSecrets` (yes) |
| In-memory | `AddInMemoryCollection(dictionary)` | `Microsoft.Extensions.Configuration` (yes) |
| INI | `AddIniFile` | `...Ini` (no) |
| XML | `AddXmlFile` | `...Xml` (no) |
| Key-per-file | `AddKeyPerFile(directory)` | `...KeyPerFile` (no) |
| Azure App Configuration, Key Vault | `AddAzureAppConfiguration`, `AddAzureKeyVault` | Azure packages (no) |

`AddInMemoryCollection` is handy for defaults and in tests. **Switch mappings** give the command line short aliases:

```csharp
// file: config/inmemory.cs
#:package Microsoft.Extensions.Configuration@11.0.0
#:package Microsoft.Extensions.Configuration.CommandLine@11.0.0
using Microsoft.Extensions.Configuration;

IConfiguration config = new ConfigurationBuilder()     // configuration without a host
    .AddInMemoryCollection(new Dictionary<string, string?>
    {
        ["Orders:MaxItems"] = "50",
        ["Orders:Currency"] = "EUR",
    })
    .AddCommandLine(args, new Dictionary<string, string>
    {
        ["-m"] = "Orders:MaxItems",          // short switch -> full key
        ["--currency"] = "Orders:Currency",
    })
    .Build();

Console.WriteLine($"MaxItems={config["Orders:MaxItems"]} Currency={config["Orders:Currency"]}");
```

```console
$ cd config
$ dotnet run inmemory.cs -- -m 10 --currency CHF
MaxItems=10 Currency=CHF
```

With a host, add providers to `builder.Configuration` (a `ConfigurationManager`, which is both a builder and the built configuration). A source added in `Program.cs` goes **after** the defaults, so it has the highest priority. To put a source lower, insert it into `builder.Configuration.Sources` at an index, or clear the sources and add them yourself in the order you want:

```csharp
builder.Configuration.Sources.Clear();
builder.Configuration
    .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)   // required file
    .AddJsonFile($"appsettings.{builder.Environment.EnvironmentName}.json", optional: true)
    .AddEnvironmentVariables(prefix: "ORDERS_")                               // only our variables
    .AddCommandLine(args);
```

## 9. Reading and binding configuration

### Reading single values

```csharp
string? currency = config["Orders:Currency"];                    // raw string or null
int maxItems = config.GetValue<int>("Orders:MaxItems");          // converted; default(int) if missing
int timeout = config.GetValue("Orders:Payment:TimeoutSeconds", 30); // with a default
IConfigurationSection payment = config.GetSection("Orders:Payment"); // never null; may be empty
bool configured = payment.Exists();
string? cs = config.GetConnectionString("orders");               // = config["ConnectionStrings:orders"]
foreach (IConfigurationSection child in config.GetSection("Orders").GetChildren())
    Console.WriteLine($"{child.Key} = {child.Value}");            // Value is null for sections
```

Reading strings by key all over the code is fragile: typos compile, and the type conversion is repeated. **Bind** sections to classes instead.

### Binding to objects

The **configuration binder** (`Microsoft.Extensions.Configuration.Binder`) maps a section to an object by matching property names (case-insensitive). It supports:

- primitives, `enum`s (by name), `TimeSpan` (`"00:00:30"`), `DateTime`, `Uri`, `Guid`, nullable types;
- nested objects, arrays, `List<T>`, `IEnumerable<T>`, `Dictionary<string, T>`, `ISet<T>`;
- records and classes with a constructor whose parameters match the keys;
- `[ConfigurationKeyName("other-name")]` to map a property to a differently named key.

```json
// file: binding/appsettings.json
{
  "Orders": {
    "MaxItems": 50,
    "Currency": "EUR",
    "DefaultStatus": "New",
    "PaymentTimeout": "00:00:30",
    "Regions": [ "eu-west", "eu-central" ],
    "ShippingCostByCountry": { "IT": 4.90, "DE": 5.50 },
    "Payment": { "provider-name": "Stripe", "Retries": 3 },
    "Smtp": { "Host": "mail.example.com", "Port": 587 },
    "Unknown": "typo here"
  }
}
```

```csharp
// file: binding/bind.cs
#:package Microsoft.Extensions.Hosting@11.0.0
#:property PublishAot=false
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);
IConfigurationSection section = builder.Configuration.GetSection("Orders");

// 1. Get<T>: create and fill a new object (null if the section does not exist).
OrdersSettings settings = section.Get<OrdersSettings>()!;
Console.WriteLine($"MaxItems={settings.MaxItems} Currency={settings.Currency} Status={settings.DefaultStatus}");
Console.WriteLine($"Timeout={settings.PaymentTimeout.TotalSeconds}s Regions=[{string.Join(", ", settings.Regions)}]");
Console.WriteLine($"Shipping IT={settings.ShippingCostByCountry["IT"]} DE={settings.ShippingCostByCountry["DE"]}");
Console.WriteLine($"Payment: {settings.Payment.ProviderName} x{settings.Payment.Retries}");
Console.WriteLine($"Smtp record: {settings.Smtp}");

// 2. Bind: fill an existing object (keeps values for missing keys).
var defaults = new OrdersSettings { Currency = "USD", MaxItems = 10 };
builder.Configuration.GetSection("Nothing").Bind(defaults);
Console.WriteLine($"Bind to empty section keeps defaults: {defaults.Currency} {defaults.MaxItems}");

// 3. Strict mode: fail on keys that match no property (catches typos).
try
{
    section.Get<OrdersSettings>(o => o.ErrorOnUnknownConfiguration = true);
}
catch (InvalidOperationException ex)
{
    Console.WriteLine(ex.Message);
}

// 4. A value that cannot be converted.
var bad = new ConfigurationBuilder()
    .AddInMemoryCollection(new Dictionary<string, string?> { ["MaxItems"] = "fifty" })
    .Build();
try { bad.Get<OrdersSettings>(); }
catch (InvalidOperationException ex) { Console.WriteLine(ex.Message); }

enum OrderStatus { New, Paid, Shipped, Cancelled }

class OrdersSettings
{
    public int MaxItems { get; set; }
    public string Currency { get; set; } = "";
    public OrderStatus DefaultStatus { get; set; }
    public TimeSpan PaymentTimeout { get; set; }
    public List<string> Regions { get; set; } = [];
    public Dictionary<string, decimal> ShippingCostByCountry { get; set; } = [];
    public PaymentSettings Payment { get; set; } = new();
    public SmtpSettings? Smtp { get; set; }
}

class PaymentSettings
{
    [ConfigurationKeyName("provider-name")]
    public string ProviderName { get; set; } = "";
    public int Retries { get; set; }
}

record SmtpSettings(string Host, int Port);   // bound through the constructor
```

```console
$ cd binding
$ dotnet run bind.cs
MaxItems=50 Currency=EUR Status=New
Timeout=30s Regions=[eu-west, eu-central]
Shipping IT=4.90 DE=5.50
Payment: Stripe x3
Smtp record: SmtpSettings { Host = mail.example.com, Port = 587 }
Bind to empty section keeps defaults: USD 10
'ErrorOnUnknownConfiguration' was set on the provided BinderOptions, but the following properties were not found on the instance of OrdersSettings: 'Unknown'
Failed to convert configuration value 'fifty' at 'MaxItems' to type 'System.Int32'.
```

> **Why `#:property PublishAot=false`?** File-based apps set `PublishAot=true` by default, and that switches on the configuration binding *source generator* described below. The generated code works, but with SDK 11.0.100 every incremental rebuild of such a file prints several `info SP0001: Diagnostic 'IL2026: ...' was programmatically suppressed` lines before the program output. The examples in this guide that bind configuration turn `PublishAot` off to keep the output clean and to use the ordinary reflection-based binder, which is what a normal project (`dotnet new console`, `dotnet new worker`) uses anyway. Guide 04 covers the file-based app defaults.

What to take from this:

- `Get<T>()` returns `null` when the section is missing entirely. Either handle `null` or use the options pattern ([section 10](#10-the-options-pattern)), which always gives you an instance.
- The enum came from its name (`"New"`), the `TimeSpan` from `"00:00:30"`, the dictionary from a JSON object, and the record from its constructor parameters.
- By default, keys that match no property (`Unknown`) are **silently ignored**. That hides typos like `MaxItem`. `ErrorOnUnknownConfiguration = true` turns them into errors; options validation (section 11) is the other safety net.
- A value that cannot be converted always throws, with the key path in the message.

### Collections: a trap when binding into defaults

```csharp
// file: binding/lists.cs
#:package Microsoft.Extensions.Configuration.Binder@11.0.0
#:property PublishAot=false
using Microsoft.Extensions.Configuration;

var config = new ConfigurationBuilder()
    .AddInMemoryCollection(new Dictionary<string, string?> { ["Regions:0"] = "us-east" })
    .Build();

var s = config.Get<Settings>()!;
Console.WriteLine(string.Join(", ", s.Regions));

class Settings
{
    // A default value in the initializer...
    public List<string> Regions { get; set; } = ["eu-west"];
}
```

```console
$ dotnet run binding/lists.cs
eu-west, us-east
```

The binder **appends** configured items to an existing, non-null list instead of replacing it. If a collection has defaults, initialize it empty and apply the defaults after binding when the result is empty, or use an array (`string[]`), which the binder replaces.

### New in .NET 11: `[ConfigurationIgnore]`

.NET 11 adds `[ConfigurationIgnore]` (namespace `Microsoft.Extensions.Configuration`) to exclude a property from binding, for example a computed or runtime-only value that happens to have a public setter:

```csharp
// file: binding/ignore.cs
#:package Microsoft.Extensions.Configuration.Binder@11.0.0
#:package Microsoft.Extensions.Configuration@11.0.0
#:property PublishAot=false
using Microsoft.Extensions.Configuration;

var config = new ConfigurationBuilder()
    .AddInMemoryCollection(new Dictionary<string, string?>
    {
        ["ApiUrl"] = "https://payments.example.com",
        ["ResolvedAddress"] = "1.2.3.4",              // must not end up in the object
    })
    .Build();

var s = config.Get<PaymentClientSettings>()!;
Console.WriteLine($"ApiUrl={s.ApiUrl} ResolvedAddress={s.ResolvedAddress ?? "(not bound)"}");

class PaymentClientSettings
{
    public string ApiUrl { get; set; } = "";

    [ConfigurationIgnore]
    public string? ResolvedAddress { get; set; }   // set at run time, never from configuration
}
```

```console
$ dotnet run binding/ignore.cs
ApiUrl=https://payments.example.com ResolvedAddress=(not bound)
```

### The binder source generator

The binder uses reflection by default. The **configuration binding source generator** (since .NET 8) generates the binding code at compile time instead, which is required for Native AOT and trimming. Turn it on in a project with:

```xml
<PropertyGroup>
  <EnableConfigurationBindingGenerator>true</EnableConfigurationBindingGenerator>
</PropertyGroup>
```

It is turned on **automatically** when `PublishAot` is `true` (the default for file-based apps). The generated code intercepts your calls to `Get<T>`, `Bind` and `Configure<T>`, so no code change is needed, and behavior is the same for the supported types.

### Writing a custom configuration provider

A provider is two small classes: an `IConfigurationSource` (a factory, added to the builder) and a `ConfigurationProvider` (loads the keys into its `Data` dictionary). This one reads settings from a "database", here simulated with a dictionary, and supports reloading.

```csharp
// file: binding/custom.cs
#:package Microsoft.Extensions.Configuration@11.0.0
using Microsoft.Extensions.Configuration;

var db = new FakeSettingsTable();
db.Rows["Orders:MaxItems"] = "50";
db.Rows["Features:NewCheckout"] = "false";

var config = new ConfigurationBuilder()
    .AddInMemoryCollection(new Dictionary<string, string?> { ["Orders:MaxItems"] = "10" }) // lower priority
    .Add(new DatabaseConfigurationSource(db))
    .Build();

Console.WriteLine($"MaxItems={config["Orders:MaxItems"]} NewCheckout={config["Features:NewCheckout"]}");

// Somebody flips a feature flag in the table; the provider reloads it.
config.GetReloadToken().RegisterChangeCallback(_ => Console.WriteLine("configuration changed!"), null);
db.Rows["Features:NewCheckout"] = "true";
db.RaiseChanged();
Console.WriteLine($"NewCheckout={config["Features:NewCheckout"]}");

class FakeSettingsTable
{
    public Dictionary<string, string> Rows { get; } = [];
    public event Action? Changed;
    public void RaiseChanged() => Changed?.Invoke();
}

class DatabaseConfigurationSource(FakeSettingsTable table) : IConfigurationSource
{
    public IConfigurationProvider Build(IConfigurationBuilder builder) => new DatabaseConfigurationProvider(table);
}

class DatabaseConfigurationProvider : ConfigurationProvider
{
    readonly FakeSettingsTable table;

    public DatabaseConfigurationProvider(FakeSettingsTable table)
    {
        this.table = table;
        table.Changed += () => { Load(); OnReload(); };   // OnReload fires the change token
    }

    public override void Load() =>
        Data = table.Rows.ToDictionary(r => r.Key, r => (string?)r.Value, StringComparer.OrdinalIgnoreCase);
}
```

```console
$ dotnet run binding/custom.cs
MaxItems=50 NewCheckout=false
configuration changed!
NewCheckout=true
```

In a real provider, `Load` would query the database (synchronously: providers have no async load), and change detection would come from polling or a notification (for example PostgreSQL `LISTEN/NOTIFY`). Keep the key comparer case-insensitive, as above, to match the other providers.

### Reloading when a file changes

`AddJsonFile(..., reloadOnChange: true)` watches the file and reloads it on change. The host's default JSON sources use `reloadOnChange: true`. `ChangeToken.OnChange` turns the one-shot change token into a repeating callback:

```csharp
// file: binding/reload.cs
#:package Microsoft.Extensions.Configuration.Json@11.0.0
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Primitives;

var path = Path.Combine(Directory.GetCurrentDirectory(), "live.json");
File.WriteAllText(path, """{ "Orders": { "MaxItems": 50 } }""");

IConfigurationRoot config = new ConfigurationBuilder()
    .SetBasePath(Directory.GetCurrentDirectory())
    .AddJsonFile("live.json", optional: false, reloadOnChange: true)
    .Build();
Console.WriteLine($"before: {config["Orders:MaxItems"]}");

var changed = new TaskCompletionSource();
using var _ = ChangeToken.OnChange(config.GetReloadToken, () => changed.TrySetResult());

File.WriteAllText(path, """{ "Orders": { "MaxItems": 80 } }""");
await changed.Task.WaitAsync(TimeSpan.FromSeconds(10));
Console.WriteLine($"after:  {config["Orders:MaxItems"]}");
```

```console
$ cd binding
$ dotnet run reload.cs
before: 50
after:  80
```

Things to know about file reloading:

- The file watcher may fire **more than once** for one save (editors write files in several steps). Make change handlers idempotent.
- In containers, files mounted from a ConfigMap or volume may not raise file system events. Set `DOTNET_USE_POLLING_FILE_WATCHER=true` to poll instead.
- Values read once at startup (`config["x"]` stored in a field, `IOptions<T>`) do not change. Use `IOptionsMonitor<T>` or `IOptionsSnapshot<T>` to see reloaded values ([section 10](#10-the-options-pattern)).

### Debugging configuration

When a value is not what you expect, `GetDebugView()` prints every key, its value and the provider that won:

```csharp
// file: binding/debugview.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);
string view = ((IConfigurationRoot)builder.Configuration).GetDebugView();
// Print only the "Orders" subtree; the full view also lists every environment variable.
var inOrders = false;
foreach (var line in view.Split('\n'))
{
    if (!line.StartsWith(' ')) inOrders = line.StartsWith("Orders:");
    if (inOrders) Console.WriteLine(line);
}
```

```console
$ cd binding
$ Orders__Payment__Retries=5 dotnet run debugview.cs
Orders:
  Currency=EUR (JsonConfigurationProvider for 'appsettings.json' (Optional))
  DefaultStatus=New (JsonConfigurationProvider for 'appsettings.json' (Optional))
  MaxItems=50 (JsonConfigurationProvider for 'appsettings.json' (Optional))
  Payment:
    provider-name=Stripe (JsonConfigurationProvider for 'appsettings.json' (Optional))
    Retries=5 (EnvironmentVariablesConfigurationProvider)
  PaymentTimeout=00:00:30 (JsonConfigurationProvider for 'appsettings.json' (Optional))
  Regions:
    0=eu-west (JsonConfigurationProvider for 'appsettings.json' (Optional))
    1=eu-central (JsonConfigurationProvider for 'appsettings.json' (Optional))
  ShippingCostByCountry:
    DE=5.50 (JsonConfigurationProvider for 'appsettings.json' (Optional))
    IT=4.90 (JsonConfigurationProvider for 'appsettings.json' (Optional))
  Smtp:
    Host=mail.example.com (JsonConfigurationProvider for 'appsettings.json' (Optional))
    Port=587 (JsonConfigurationProvider for 'appsettings.json' (Optional))
  Unknown=typo here (JsonConfigurationProvider for 'appsettings.json' (Optional))
```

`GetDebugView()` prints secrets in clear text: never expose it through an endpoint in production. It accepts a `processValue` callback to mask values.

## 10. The options pattern

The **options pattern** binds a configuration section to a class once, registers it in DI, and lets any service inject it as `IOptions<T>`. It adds three things over calling `Get<T>()` yourself: the object is created lazily and cached, it can be adjusted in code and validated, and it can follow configuration reloads.

```csharp
public class PaymentOptions
{
    public const string SectionName = "Payment";   // convention: keep the section name next to the class
    public string Provider { get; set; } = "Fake";
    public Uri? BaseUrl { get; set; }
    public int Retries { get; set; } = 3;
}
```

Use a class with a public parameterless constructor and settable properties (or `init`). Property initializers are the defaults when a key is missing.

### Registering and injecting

```json
// file: options/appsettings.json
{
  "Payment": { "Provider": "Stripe", "BaseUrl": "https://api.stripe.example", "Retries": 5 },
  "Notifications": {
    "Email": { "Sender": "orders@example.com", "Enabled": true },
    "Sms":   { "Sender": "+15550100", "Enabled": false }
  }
}
```

```csharp
// file: options/basics.cs
#:package Microsoft.Extensions.Hosting@11.0.0
#:property PublishAot=false
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Options;

var builder = Host.CreateApplicationBuilder(args);

// 1. Bind a section. BindConfiguration reads from the app's IConfiguration when the options are created.
builder.Services.AddOptions<PaymentOptions>().BindConfiguration(PaymentOptions.SectionName);

// 2. Code-based configuration runs after binding, in registration order; PostConfigure runs after all Configure.
builder.Services.PostConfigure<PaymentOptions>(o => o.Retries = Math.Min(o.Retries, 4));
builder.Services.Configure<PaymentOptions>(o => o.Provider = o.Provider.ToUpperInvariant());

// 3. Named options: the same type, several configurations.
builder.Services.Configure<NotificationOptions>("email", builder.Configuration.GetSection("Notifications:Email"));
builder.Services.Configure<NotificationOptions>("sms", builder.Configuration.GetSection("Notifications:Sms"));

// 4. Configuration that needs other services: implement IConfigureOptions<T> (or IConfigureNamedOptions<T>).
builder.Services.AddSingleton<IConfigureOptions<ReportOptions>, ConfigureReportOptions>();

builder.Services.AddSingleton<PaymentClient>();
builder.Services.AddSingleton<Notifier>();
using var host = builder.Build();

Console.WriteLine(host.Services.GetRequiredService<PaymentClient>());
host.Services.GetRequiredService<Notifier>().Print();
Console.WriteLine($"Report folder: {host.Services.GetRequiredService<IOptions<ReportOptions>>().Value.Folder}");

public class PaymentOptions
{
    public const string SectionName = "Payment";
    public string Provider { get; set; } = "Fake";
    public Uri? BaseUrl { get; set; }
    public int Retries { get; set; } = 3;
}
public class NotificationOptions
{
    public string Sender { get; set; } = "";
    public bool Enabled { get; set; }
}
public class ReportOptions { public string Folder { get; set; } = ""; }

class ConfigureReportOptions(IHostEnvironment env) : IConfigureOptions<ReportOptions>
{
    public void Configure(ReportOptions o) => o.Folder = $"reports/{env.EnvironmentName.ToLowerInvariant()}";
}

class PaymentClient(IOptions<PaymentOptions> options)
{
    readonly PaymentOptions o = options.Value;   // read .Value once, in the constructor
    public override string ToString() => $"PaymentClient: {o.Provider} at {o.BaseUrl}, {o.Retries} retries";
}

class Notifier(IOptionsMonitor<NotificationOptions> options)
{
    public void Print()
    {
        foreach (var name in new[] { "email", "sms" })
        {
            NotificationOptions o = options.Get(name);           // named options: Get(name)
            Console.WriteLine($"{name}: sender={o.Sender} enabled={o.Enabled}");
        }
    }
}
```

```console
$ cd options
$ dotnet run basics.cs
PaymentClient: STRIPE at https://api.stripe.example/, 4 retries
email: sender=orders@example.com enabled=True
sms: sender=+15550100 enabled=False
Report folder: reports/production
```

The order of operations when an options instance is created:

1. `new T()` (property initializers give defaults);
2. every `IConfigureOptions<T>` / `Configure` / `Bind` in **registration order**;
3. every `IPostConfigureOptions<T>` / `PostConfigure` in registration order;
4. every validator ([section 11](#11-options-validation));
5. the result is cached (per name).

That is why `Retries` is 4 (bound to 5, then capped by `PostConfigure`) and `Provider` is upper-case even though that `Configure` call was registered after `PostConfigure`.

`Configure<T>(section)` and `AddOptions<T>().Bind(section)` are equivalent. `BindConfiguration("Payment")` is slightly better: it binds from whatever `IConfiguration` is registered when the options are first used, and it tracks reloads.

### `IOptions<T>`, `IOptionsSnapshot<T>`, `IOptionsMonitor<T>`

| Interface | Lifetime | Sees reloaded configuration? | Named options | Use it in |
|---|---|---|---|---|
| `IOptions<T>` | singleton | **no**: computed once, on first `.Value` | no (default name only) | most code: settings that do not change at run time |
| `IOptionsSnapshot<T>` | scoped | yes, once per scope (per request) | `Get(name)` | request-scoped code that should see changes on the next request |
| `IOptionsMonitor<T>` | singleton | yes, immediately; `OnChange` callback | `Get(name)` | singletons and background services that must follow changes |

```csharp
// file: options/reload.cs
#:package Microsoft.Extensions.Hosting@11.0.0
#:property PublishAot=false
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Options;

File.WriteAllText("limits.json", """{ "Limits": { "MaxItems": 50 } }""");

var builder = Host.CreateApplicationBuilder(args);
builder.Configuration.AddJsonFile("limits.json", optional: false, reloadOnChange: true);
builder.Services.AddOptions<LimitOptions>().BindConfiguration("Limits");
using var host = builder.Build();

var options = host.Services.GetRequiredService<IOptions<LimitOptions>>();
var monitor = host.Services.GetRequiredService<IOptionsMonitor<LimitOptions>>();
var changed = new TaskCompletionSource();
monitor.OnChange(o => changed.TrySetResult());

Print("at startup");
File.WriteAllText("limits.json", """{ "Limits": { "MaxItems": 80 } }""");
await changed.Task.WaitAsync(TimeSpan.FromSeconds(10));
Print("after edit");

void Print(string when)
{
    using var scope = host.Services.CreateScope();   // a new scope = a new snapshot
    var snapshot = scope.ServiceProvider.GetRequiredService<IOptionsSnapshot<LimitOptions>>();
    Console.WriteLine($"{when,-11} IOptions={options.Value.MaxItems} " +
                      $"IOptionsSnapshot={snapshot.Value.MaxItems} IOptionsMonitor={monitor.CurrentValue.MaxItems}");
}

class LimitOptions { public int MaxItems { get; set; } }
```

```console
$ cd options
$ dotnet run reload.cs
at startup  IOptions=50 IOptionsSnapshot=50 IOptionsMonitor=50
after edit  IOptions=50 IOptionsSnapshot=80 IOptionsMonitor=80
```

`IOptions<T>` kept the startup value; the other two followed the file. Two cautions:

- `IOptionsSnapshot<T>` is scoped: injecting it into a singleton is a captive dependency (and fails scope validation).
- `OnChange` may be called more than once per edit (see file reloading above), and on a thread-pool thread.

### Options without configuration, and in tests

Options do not have to come from configuration: `services.Configure<RetryOptions>(o => o.MaxAttempts = 3)` is fine. In unit tests, skip DI entirely with `Options.Create`:

```csharp
var client = new PaymentClient(Options.Create(new PaymentOptions { Provider = "Fake", Retries = 0 }));
```

For `IOptionsMonitor<T>` in tests, a small fake that returns a fixed value is usually enough; [guide 05](05-testing.md) shows the patterns.

> **Java comparison.** An options class is the .NET counterpart of a Spring Boot `@ConfigurationProperties(prefix = "payment")` class, and `ValidateDataAnnotations` matches `@Validated` with Bean Validation annotations. `@Value("${payment.retries}")` corresponds to `config.GetValue<int>("Payment:Retries")`, which .NET code uses much less often. Spring's `@RefreshScope` (Spring Cloud) plays the role of `IOptionsMonitor<T>`.

## 11. Options validation

A typo in configuration should stop the app at startup with a clear message, not cause a `NullReferenceException` at 3 a.m. when the first payment is processed. Options validation does that.

### Data annotations and `ValidateOnStart`

```csharp
// file: validation/annotations.cs
#:package Microsoft.Extensions.Hosting@11.0.0
#:package Microsoft.Extensions.Options.DataAnnotations@11.0.0
#:property PublishAot=false
using System.ComponentModel.DataAnnotations;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Options;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.Configure<ConsoleLifetimeOptions>(o => o.SuppressStatusMessages = true);

var options = builder.Services.AddOptions<PaymentOptions>()
    .BindConfiguration("Payment")
    .ValidateDataAnnotations()                                       // [Required], [Range], [Url], ...
    .Validate(o => o.Provider != "Fake" || o.Retries == 0,           // any rule as a lambda
              "The Fake provider must not retry.");
if (!args.Contains("--lazy"))
    options.ValidateOnStart();                                       // validate during host startup

builder.Services.AddSingleton<PaymentClient>();
using var host = builder.Build();
try
{
    await host.StartAsync();
    Console.WriteLine("started");
    Console.WriteLine(host.Services.GetRequiredService<PaymentClient>().Describe());
    await host.StopAsync();
}
catch (OptionsValidationException ex)
{
    host.Dispose();   // flush the console logger first, so its lines don't interleave with ours
    Console.WriteLine($"{ex.GetType().Name} for {ex.OptionsType.Name}:");
    foreach (var failure in ex.Failures) Console.WriteLine($"  - {failure}");
}

class PaymentOptions
{
    [Required] public string Provider { get; set; } = "";
    [Required, Url] public string BaseUrl { get; set; } = "";
    [Range(0, 10)] public int Retries { get; set; }
}

class PaymentClient(IOptions<PaymentOptions> options)
{
    public string Describe() => $"{options.Value.Provider} at {options.Value.BaseUrl}";
}
```

```console
$ cd validation
$ dotnet run annotations.cs -- --Payment:Provider=Stripe --Payment:BaseUrl=https://api.example.com --Payment:Retries=3
started
Stripe at https://api.example.com
$ dotnet run annotations.cs -- --Payment:Provider=Fake --Payment:BaseUrl=not-a-url --Payment:Retries=42
fail: Microsoft.Extensions.Hosting.Internal.Host[11]
      Hosting failed to start
      Microsoft.Extensions.Options.OptionsValidationException: DataAnnotation validation failed for 'PaymentOptions' members: 'BaseUrl' with the error: 'The BaseUrl field is not a valid fully-qualified http, https, or ftp URL.'.; DataAnnotation validation failed for 'PaymentOptions' members: 'Retries' with the error: 'The field Retries must be between 0 and 10.'.; The Fake provider must not retry.
...
OptionsValidationException for PaymentOptions:
  - DataAnnotation validation failed for 'PaymentOptions' members: 'BaseUrl' with the error: 'The BaseUrl field is not a valid fully-qualified http, https, or ftp URL.'.
  - DataAnnotation validation failed for 'PaymentOptions' members: 'Retries' with the error: 'The field Retries must be between 0 and 10.'.
  - The Fake provider must not retry.
$ dotnet run annotations.cs -- --lazy --Payment:Retries=42
started
OptionsValidationException for PaymentOptions:
  - DataAnnotation validation failed for 'PaymentOptions' members: 'Provider' with the error: 'The Provider field is required.'.
  - DataAnnotation validation failed for 'PaymentOptions' members: 'BaseUrl' with the error: 'The BaseUrl field is required.'.
```

What the three runs show:

1. Valid configuration: the app starts.
2. Invalid configuration with `ValidateOnStart()`: `StartAsync` fails before any hosted service runs. The host logs *Hosting failed to start* (event 11), then the `OptionsValidationException` reaches our `catch`. Its `Failures` list contains **all** problems at once, not just the first. In a real app you would not catch it: the process exits with a non-zero status and the log says exactly which key is wrong.
3. With `--lazy` (no `ValidateOnStart`) the app **starts** with broken configuration. Validation runs only when something first reads `.Value`, which here is the `PaymentClient`, possibly hours later in production. This is why you should almost always add `ValidateOnStart()`.

Validation runs when an options instance is *created*: once for `IOptions<T>`, on every reload for `IOptionsMonitor<T>`, and per scope for `IOptionsSnapshot<T>`. If a reloaded file is invalid, `IOptionsMonitor<T>.CurrentValue` throws, so validated options also protect you from bad hot reloads.

### Custom validators: `IValidateOptions<T>`

For rules that involve several properties or need services, implement `IValidateOptions<T>`. Since .NET 11, `OptionsBuilder<T>.Validate<TValidator>()` registers such a validator type and lets DI create it, so the validator can take dependencies in its constructor:

```csharp
// file: validation/custom.cs
#:package Microsoft.Extensions.Hosting@11.0.0
#:property PublishAot=false
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Options;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.Configure<ConsoleLifetimeOptions>(o => o.SuppressStatusMessages = true);
builder.Services.AddOptions<ShippingOptions>()
    .BindConfiguration("Shipping")
    .Validate<ShippingOptionsValidator>()      // new in .NET 11; resolves the validator from DI
    .ValidateOnStart();

using var host = builder.Build();
try { await host.StartAsync(); Console.WriteLine("valid"); await host.StopAsync(); }
catch (OptionsValidationException ex) { host.Dispose(); Console.WriteLine(ex.Message); }

class ShippingOptions
{
    public decimal FreeShippingThreshold { get; set; }
    public decimal FlatRate { get; set; }
}

class ShippingOptionsValidator(IHostEnvironment env) : IValidateOptions<ShippingOptions>
{
    public ValidateOptionsResult Validate(string? name, ShippingOptions o)
    {
        var errors = new List<string>();
        if (o.FlatRate <= 0) errors.Add("FlatRate must be positive.");
        if (o.FreeShippingThreshold < o.FlatRate * 5)
            errors.Add($"FreeShippingThreshold ({o.FreeShippingThreshold}) should be at least 5 x FlatRate.");
        if (env.IsProduction() && o.FreeShippingThreshold == 0)
            errors.Add("Free shipping for everything is not allowed in Production.");
        return errors.Count == 0 ? ValidateOptionsResult.Success : ValidateOptionsResult.Fail(errors);
    }
}
```

```console
$ cd validation
$ dotnet run custom.cs -- --Shipping:FlatRate=5 --Shipping:FreeShippingThreshold=50
valid
$ dotnet run custom.cs -- --Shipping:FlatRate=5 --Shipping:FreeShippingThreshold=10
fail: Microsoft.Extensions.Hosting.Internal.Host[11]
      Hosting failed to start
      Microsoft.Extensions.Options.OptionsValidationException: FreeShippingThreshold (10) should be at least 5 x FlatRate.
...
FreeShippingThreshold (10) should be at least 5 x FlatRate.
```

On .NET 10 and earlier, register the validator yourself: `builder.Services.AddSingleton<IValidateOptions<ShippingOptions>, ShippingOptionsValidator>();` (it works on .NET 11 too).

### The source-generated validator

`ValidateDataAnnotations()` uses reflection. The **options validation source generator** (since .NET 8) produces the same checks at compile time, which is faster and works with Native AOT. You declare an empty `partial` class with `[OptionsValidator]`, and the generator writes its `Validate` method:

```csharp
// file: validation/generated.cs
#:package Microsoft.Extensions.Hosting@11.0.0
#:property PublishAot=false
using System.ComponentModel.DataAnnotations;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Options;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.Configure<ConsoleLifetimeOptions>(o => o.SuppressStatusMessages = true);
builder.Services.AddOptions<SmtpOptions>().BindConfiguration("Smtp").ValidateOnStart();
builder.Services.AddSingleton<IValidateOptions<SmtpOptions>, SmtpOptionsValidator>();

using var host = builder.Build();
try { await host.StartAsync(); Console.WriteLine("valid"); await host.StopAsync(); }
catch (OptionsValidationException ex) { host.Dispose(); foreach (var f in ex.Failures) Console.WriteLine(f); }

public class SmtpOptions
{
    [Required] public string Host { get; set; } = "";
    [Range(1, 65535)] public int Port { get; set; } = 25;

    [ValidateObjectMembers]                       // validate the nested object's annotations too
    public SmtpCredentials Credentials { get; set; } = new();

    [ValidateEnumeratedItems]                     // validate every item of the list
    public List<Recipient> CopyTo { get; set; } = [];
}
public class SmtpCredentials { [Required] public string User { get; set; } = ""; }
public class Recipient { [EmailAddress] public string Address { get; set; } = ""; }

[OptionsValidator]
public partial class SmtpOptionsValidator : IValidateOptions<SmtpOptions>;   // body generated at compile time
```

```console
$ cd validation
$ dotnet run generated.cs -- --Smtp:Host=mail.example.com --Smtp:Port=70000 --Smtp:CopyTo:0:Address=nope
fail: Microsoft.Extensions.Hosting.Internal.Host[11]
      Hosting failed to start
      Microsoft.Extensions.Options.OptionsValidationException: Port: The field Port must be between 1 and 65535.; User: The Credentials.User field is required.; Address: The CopyTo[0].Address field is not a valid e-mail address.
...
Port: The field Port must be between 1 and 65535.
User: The Credentials.User field is required.
Address: The CopyTo[0].Address field is not a valid e-mail address.
```

Why `host.Dispose()` comes first in each `catch`: the console logger writes on a background thread. Without the dispose, which flushes the logger's queue, the host's `fail:` entry and stack trace can land in the middle of the lines the program prints itself. The output then changes from run to run.


`[ValidateObjectMembers]` and `[ValidateEnumeratedItems]` (namespace `Microsoft.Extensions.Options`) make nested validation explicit; plain data annotations do not recurse into nested objects. They also work with `ValidateDataAnnotations()`.

### Asynchronous validation (new in .NET 11)

Some checks need I/O: "does this storage container exist?", "is this API key accepted?". .NET 11 adds `IAsyncValidateOptions<T>`, which `ValidateOnStart()` runs during startup (through the new `IAsyncStartupValidator`; the old synchronous `IStartupValidator` is now obsolete, warning `SYSLIB0066`).

```csharp
// file: validation/async.cs
#:package Microsoft.Extensions.Hosting@11.0.0
#:property PublishAot=false
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Options;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.Configure<ConsoleLifetimeOptions>(o => o.SuppressStatusMessages = true);
builder.Services.AddOptions<StorageOptions>().BindConfiguration("Storage").ValidateOnStart();
builder.Services.AddSingleton<IValidateOptions<StorageOptions>, StorageOptionsValidator>();

using var host = builder.Build();
try
{
    await host.StartAsync();
    // Options validated at startup are cached, so this synchronous read does not call Validate again.
    Console.WriteLine($"valid, container = {host.Services.GetRequiredService<IOptions<StorageOptions>>().Value.Container}");
    await host.StopAsync();
}
catch (OptionsValidationException ex) { host.Dispose(); Console.WriteLine(ex.Message); }

class StorageOptions { public string Container { get; set; } = ""; }

class StorageOptionsValidator : IAsyncValidateOptions<StorageOptions>
{
    static readonly HashSet<string> existing = ["orders", "invoices"];   // stands in for a remote call

    // IAsyncValidateOptions<T> extends IValidateOptions<T>, so a synchronous Validate is required too.
    // It runs when options are created synchronously (IOptions<T>.Value) and not yet cached.
    public ValidateOptionsResult Validate(string? name, StorageOptions o) =>
        ValidateOptionsResult.Fail("StorageOptions must be validated asynchronously (use ValidateOnStart).");

    public async Task<ValidateOptionsResult> ValidateAsync(string? name, StorageOptions o, CancellationToken ct)
    {
        await Task.Delay(50, ct);                                           // simulated I/O
        return existing.Contains(o.Container)
            ? ValidateOptionsResult.Success
            : ValidateOptionsResult.Fail($"Storage container '{o.Container}' does not exist.");
    }
}
```

```console
$ cd validation
$ dotnet run async.cs -- --Storage:Container=orders
valid, container = orders
$ dotnet run async.cs -- --Storage:Container=archive
fail: Microsoft.Extensions.Hosting.Internal.Host[11]
      Hosting failed to start
      Microsoft.Extensions.Options.OptionsValidationException: Storage container 'archive' does not exist.
...
Storage container 'archive' does not exist.
```

> **Registration matters.** Register the validator as `IValidateOptions<T>`, as above: `IAsyncValidateOptions<T>` extends `IValidateOptions<T>`, and the options factory finds validators through the base interface. While writing this example, registering it only as `IAsyncValidateOptions<StorageOptions>` compiled and ran, but the validator was **never called**, and `archive` was accepted. The synchronous `Validate` is a fallback for code paths that create the options synchronously before startup validation has cached them; failing there, as above, makes such a path visible instead of silently skipping the check.

Keep startup checks fast and give them a timeout: a slow dependency then delays every deployment. Checks that may legitimately fail at run time belong in health checks ([section 15](#15-health-checks)) instead.

## 12. Environments

The **environment** is a name that tells the app where it runs. Three names are predefined in the `Environments` class: `Development`, `Staging` and `Production`. Any other string works too (`Test`, `Local`, `eu-prod`).

The environment comes from host configuration:

| Source | Example |
|---|---|
| `DOTNET_ENVIRONMENT` variable | `DOTNET_ENVIRONMENT=Development` |
| `ASPNETCORE_ENVIRONMENT` variable (web apps) | `ASPNETCORE_ENVIRONMENT=Staging` |
| command line | `--environment Staging` |
| code | `new HostApplicationBuilderSettings { EnvironmentName = "Test" }` |
| launch profile | `Properties/launchSettings.json` or `app.run.json` (`dotnet run` only, never in production) |

If nothing is set, the environment is **`Production`**. Projects created with `dotnet new` include a launch profile that sets `Development` for `dotnet run`, so developers get development behavior and deployed apps do not. File-based apps have no launch profile unless you add `app.run.json`, so they run as `Production`, as in the examples of this guide.

When both variables are set, a web app built with `WebApplication.CreateBuilder` picked `DOTNET_ENVIRONMENT` in our test with .NET 11 (`DOTNET_ENVIRONMENT=Staging ASPNETCORE_ENVIRONMENT=Development` gave `Staging`). Set only one of them to avoid surprises.

The environment changes four things by default:

1. which `appsettings.{Environment}.json` (and `{app}.settings.{Environment}.json`) is loaded;
2. whether user secrets are loaded (`Development` only);
3. whether DI scope validation is on (`Development` only);
4. in ASP.NET Core, whether the developer exception page is shown (`Development` only).

Everything else is up to your code:

```csharp
// file: env/envs.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);
IHostEnvironment env = builder.Environment;

if (env.IsDevelopment())
    builder.Services.AddSingleton<IEmailSender, ConsoleEmailSender>();   // no real e-mails on a laptop
else
    builder.Services.AddSingleton<IEmailSender, SmtpEmailSender>();

using var host = builder.Build();
Console.WriteLine($"Environment: {env.EnvironmentName}");
Console.WriteLine($"IsDevelopment={env.IsDevelopment()} IsStaging={env.IsStaging()} " +
                  $"IsProduction={env.IsProduction()} IsEnvironment(\"Test\")={env.IsEnvironment("Test")}");
Console.WriteLine($"Banner from config: {builder.Configuration["Banner"] ?? "(none)"}");
Console.WriteLine($"E-mail sender: {host.Services.GetRequiredService<IEmailSender>().GetType().Name}");

interface IEmailSender;
class ConsoleEmailSender : IEmailSender;
class SmtpEmailSender : IEmailSender;
```

```json
// file: env/appsettings.Test.json
{ "Banner": "TEST SYSTEM - data is reset every night" }
```

```console
$ cd env
$ dotnet run envs.cs
Environment: Production
IsDevelopment=False IsStaging=False IsProduction=True IsEnvironment("Test")=False
Banner from config: (none)
E-mail sender: SmtpEmailSender
$ DOTNET_ENVIRONMENT=Development dotnet run envs.cs
Environment: Development
IsDevelopment=True IsStaging=False IsProduction=False IsEnvironment("Test")=False
Banner from config: (none)
E-mail sender: ConsoleEmailSender
$ dotnet run envs.cs -- --environment Test
Environment: Test
IsDevelopment=False IsStaging=False IsProduction=False IsEnvironment("Test")=True
Banner from config: TEST SYSTEM - data is reset every night
E-mail sender: SmtpEmailSender
$ DOTNET_ENVIRONMENT=test dotnet run envs.cs
Environment: test
IsDevelopment=False IsStaging=False IsProduction=False IsEnvironment("Test")=True
Banner from config: (none)
E-mail sender: SmtpEmailSender
```

The last run is a classic Linux surprise: `IsEnvironment("Test")` compares names case-insensitively and returns `True`, but the file name is built from the name as given, `appsettings.test.json`, and Linux file systems are case-sensitive, so `appsettings.Test.json` was **not** loaded. On Windows and macOS (case-insensitive by default) the same command would show the banner. Spell environment names exactly like the file names.

Guidelines:

- Keep environment checks in the composition root (`Program.cs`). Business code should depend on options, not on `IsDevelopment()`.
- Prefer configuration over environment checks: `"Email:Sender": "Console"` in `appsettings.Development.json` is more flexible than `if (env.IsDevelopment())`.
- Never put production secrets in `appsettings.Production.json` in source control.

> **Java comparison.** Environments correspond to Spring profiles (`spring.profiles.active=dev`), and `appsettings.Development.json` to `application-dev.yml`. Spring allows several active profiles at once; .NET has exactly one environment name.

## 13. Logging

`Microsoft.Extensions.Logging` is a logging **abstraction** with pluggable **providers**. Your code writes to `ILogger`; providers (console, debug, EventSource, EventLog, OpenTelemetry, Serilog, ...) decide where the messages go. The host sets up the console, debug and EventSource providers and reads the `Logging` section of configuration.

Key terms:

| Term | Meaning |
|---|---|
| **Category** | a string naming the source, usually the full type name: `ILogger<OrderService>` has category `Orders.OrderService`. Filters work on category prefixes. |
| **Level** | `Trace` (0) < `Debug` (1) < `Information` (2) < `Warning` (3) < `Error` (4) < `Critical` (5); `None` (6) disables. |
| **Event id** | an optional number (and name) identifying the kind of event, for searching and alerting. |
| **Message template** | `"Order {OrderId} placed"`: a format string with **named** placeholders. The values become structured properties. |
| **Scope** | ambient data (an order id, a request id) attached to every message logged inside a `using` block. |

### Writing logs

```csharp
// file: logs/basics.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using Orders;

var builder = Host.CreateApplicationBuilder(args);
builder.Logging.SetMinimumLevel(LogLevel.Debug);         // default minimum is Information
builder.Services.AddSingleton<OrderService>();
using var host = builder.Build();

host.Services.GetRequiredService<OrderService>().Place(orderId: 42, total: 99.90m);

namespace Orders
{
    public class OrderService(ILogger<OrderService> log)
    {
        static readonly EventId OrderPlaced = new(1001, "OrderPlaced");

        public void Place(int orderId, decimal total)
        {
            log.LogDebug("Validating order {OrderId}", orderId);
            log.LogTrace("Not shown: below the minimum level");
            log.LogInformation(OrderPlaced, "Order {OrderId} placed, total {Total:F2}", orderId, total);
            if (total > 50)
                log.LogWarning("Order {OrderId} needs manual review (total {Total})", orderId, total);
            try
            {
                throw new TimeoutException("payment gateway did not answer");
            }
            catch (Exception ex)
            {
                log.LogError(ex, "Payment for order {OrderId} failed", orderId);   // exception first
            }
        }
    }
}
```

```console
$ cd logs
$ dotnet run basics.cs
dbug: Orders.OrderService[0]
      Validating order 42
info: Orders.OrderService[1001]
      Order 42 placed, total 99.90
warn: Orders.OrderService[0]
      Order 42 needs manual review (total 99.90)
fail: Orders.OrderService[0]
      Payment for order 42 failed
      System.TimeoutException: payment gateway did not answer
         at Orders.OrderService.Place(Int32 orderId, Decimal total)<any>
```

The category is `Orders.OrderService`, the full name of the type in `ILogger<OrderService>`. The levels are abbreviated to four letters by the console formatter (`trce`, `dbug`, `info`, `warn`, `fail`, `crit`), and the event id `1001` appears in brackets.

The rules for message templates:

- Use **named placeholders and pass values as arguments**: `LogInformation("Order {OrderId} placed", id)`. The provider receives the template and the values separately, so a structured sink (Seq, Elasticsearch, Application Insights, OpenTelemetry) can index `OrderId` and you can query `OrderId = 42`.
- **Do not use string interpolation** (`$"Order {id} placed"`): the message becomes one opaque string, every distinct value creates a distinct "message", and the string is built even when the level is disabled. The CA2254 analyzer warns about this.
- Placeholders are matched by **position**, not by name. `"{OrderId} {Total}"` with arguments `(total, id)` swaps the values silently.
- Format specifiers work: `{Total:F2}`. Prefix a name with `@` (`{@Order}`) to ask structured sinks to serialize an object instead of calling `ToString()` (Serilog honors it; the built-in console logger ignores it).
- Pass the exception as the **first** argument to `LogError(ex, ...)`, not as a template value, so providers can record the stack trace properly.

### Filtering by category and level

The `Logging` section of configuration sets the minimum level per category prefix, globally or per provider:

```json
// file: logging/appsettings.json
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning",
      "Orders": "Debug",
      "Orders.Payments": "Error",
      "Microsoft.Hosting.Lifetime": "Information"
    },
    "Console": {
      "LogLevel": { "Orders.Shipping": "None" }
    }
  }
}
```

```csharp
// file: logging/filtering.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

var builder = Host.CreateApplicationBuilder(args);
// A code-based filter; it applies in addition to configuration.
builder.Logging.AddFilter("ThirdParty.Noisy", LogLevel.Critical);
using var host = builder.Build();

var factory = host.Services.GetRequiredService<ILoggerFactory>();
foreach (var category in new[] { "Orders.OrderService", "Orders.Payments.Gateway", "Orders.Shipping.Labels",
                                 "ThirdParty.Noisy.Client", "SomethingElse" })
{
    ILogger log = factory.CreateLogger(category);
    log.LogDebug("debug from {Category}", category);
    log.LogWarning("warning from {Category}", category);
    log.LogError("error from {Category}", category);
}
```

```console
$ cd logging
$ dotnet run filtering.cs
dbug: Orders.OrderService[0]
      debug from Orders.OrderService
warn: Orders.OrderService[0]
      warning from Orders.OrderService
fail: Orders.OrderService[0]
      error from Orders.OrderService
fail: Orders.Payments.Gateway[0]
      error from Orders.Payments.Gateway
warn: SomethingElse[0]
      warning from SomethingElse
fail: SomethingElse[0]
      error from SomethingElse
```

How a filter is chosen for a message: the most specific matching provider section first (`Console:LogLevel` beats `LogLevel`), then the **longest matching category prefix** (`Orders.Payments` beats `Orders`), then `Default`. So `Orders.OrderService` logs from `Debug`, `Orders.Payments.Gateway` only errors, `Orders.Shipping.Labels` nothing on the console, and everything else from `Warning`.

Common settings for production:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore.Database.Command": "Warning",
      "System.Net.Http.HttpClient": "Warning"
    }
  }
}
```

Log levels can be changed **without a restart**: the logging configuration follows `appsettings.json` reloads. Set `"Orders": "Debug"` in the file of a running app to turn on debug logs for a while.

### Scopes

A **scope** attaches data to every message logged inside it. ASP.NET Core opens a scope per request with the `RequestId` and `TraceId`; you add your own:

```csharp
// file: logs/scopes.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

var builder = Host.CreateApplicationBuilder(args);
builder.Logging.AddSimpleConsole(o => o.IncludeScopes = true);   // the console shows scopes only if asked
using var host = builder.Build();
var log = host.Services.GetRequiredService<ILogger<Program>>();

// A scope from a message template...
using (log.BeginScope("Processing order {OrderId}", 42))
{
    log.LogInformation("Reserving stock");
    // ...or from key/value pairs; scopes nest.
    using (log.BeginScope(new Dictionary<string, object> { ["Warehouse"] = "MXP-1", ["Attempt"] = 2 }))
    {
        log.LogInformation("Stock reserved");
    }
}
log.LogInformation("Outside any scope");
```

```console
$ cd logs
$ dotnet run scopes.cs
info: Program[0]
      => Processing order 42
      Reserving stock
info: Program[0]
      => Processing order 42 => System.Collections.Generic.Dictionary`2[System.String,System.Object]
      Stock reserved
info: Program[0]
      Outside any scope
```

Look at the second message: the simple console formatter prints a scope by calling `ToString()` on it, so the dictionary appears as ``System.Collections.Generic.Dictionary`2[...]``. The key/value pairs are not lost: structured providers (the JSON console formatter in [section 14](#14-high-performance-logging-formatters-serilog-and-redaction), OpenTelemetry, Serilog) read them as properties. For scopes that should also be readable on a plain console, use the message-template form.

Scopes are the right tool for correlation data ("which order was this?"). They flow with `async`/`await` (they are stored in an `AsyncLocal`), so every log line written while handling a message carries the message id, even in other classes.

### Configuring providers

```csharp
builder.Logging.ClearProviders();            // remove console, debug, EventSource
builder.Logging.AddConsole();                // add back only what you want
builder.Logging.AddDebug();                  // Debug output window (Visual Studio, VS Code, Rider)
builder.Logging.AddEventLog();               // Windows only (Microsoft.Extensions.Logging.EventLog)
builder.Logging.AddOpenTelemetry(...);       // section 18
```

In tests, `Microsoft.Extensions.Diagnostics.Testing` provides `FakeLogger<T>` and `FakeLogCollector` to assert on log output; see [guide 05](05-testing.md).

> **Java comparison.** `ILogger` is the counterpart of SLF4J's `Logger`, with the provider model playing the role of Logback/Log4j2 bindings. SLF4J uses `{}` positional placeholders; .NET uses named ones, which become structured properties. `BeginScope` corresponds to SLF4J's MDC (`MDC.put("orderId", ...)`), but flows across `await` automatically.

## 14. High-performance logging, formatters, Serilog and redaction

### The `[LoggerMessage]` source generator

`log.LogInformation("Order {OrderId} placed", orderId)` has hidden costs on every call: the arguments go into a `params object[]` array, value types are **boxed**, and the template is parsed (and cached) at run time. For hot paths, the **logging source generator** (since .NET 6) writes an optimized method at compile time. You declare a `partial` method with `[LoggerMessage]`:

```csharp
// file: logs/generated.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

var builder = Host.CreateApplicationBuilder(args);
using var host = builder.Build();
var log = host.Services.GetRequiredService<ILogger<OrderProcessor>>();
var processor = new OrderProcessor(log);
processor.Process(42, 99.90m);

// 1. Static extension methods in a static partial class: the common style.
static partial class Log
{
    [LoggerMessage(EventId = 2001, Level = LogLevel.Information, Message = "Order {OrderId} placed, total {Total}")]
    public static partial void OrderPlaced(this ILogger logger, int orderId, decimal total);

    [LoggerMessage(EventId = 2002, Level = LogLevel.Error, Message = "Payment for order {OrderId} failed")]
    public static partial void PaymentFailed(this ILogger logger, Exception ex, int orderId);  // exception param is special

    // The level can be a parameter instead of a constant.
    [LoggerMessage(EventId = 2003, Message = "Queue depth is {Depth}")]
    public static partial void QueueDepth(this ILogger logger, LogLevel level, int depth);

    // New in .NET 11: generic logging methods (no boxing for value-type arguments).
    [LoggerMessage(EventId = 2004, Level = LogLevel.Information, Message = "Status changed to {Status}")]
    public static partial void StatusChanged<TStatus>(this ILogger logger, TStatus status) where TStatus : struct, Enum;
}

enum OrderStatus { New, Paid, Shipped, Cancelled }

// 2. Instance methods in a partial class that has an ILogger field or primary-constructor parameter.
partial class OrderProcessor(ILogger<OrderProcessor> logger)
{
    public void Process(int orderId, decimal total)
    {
        logger.OrderPlaced(orderId, total);
        Shipped(orderId);
        logger.QueueDepth(total > 50 ? LogLevel.Warning : LogLevel.Debug, 17);
        logger.StatusChanged(OrderStatus.Paid);
        logger.PaymentFailed(new TimeoutException("gateway timeout"), orderId);
    }

    [LoggerMessage(Level = LogLevel.Information, Message = "Order {OrderId} shipped")]
    private partial void Shipped(int orderId);
}
```

```console
$ cd logs
$ dotnet run generated.cs
info: OrderProcessor[2001]
      Order 42 placed, total 99.90
info: OrderProcessor[1145124732]
      Order 42 shipped
warn: OrderProcessor[2003]
      Queue depth is 17
info: OrderProcessor[2004]
      Status changed to Paid
fail: OrderProcessor[2002]
      Payment for order 42 failed
      System.TimeoutException: gateway timeout
```

`Shipped` has no `EventId`, so the generator computed one from the method name (`1145124732`). It is stable across builds, but explicit ids are easier to document and search. The level of `QueueDepth` was chosen at the call site (`Warning` here).

What the generator gives you:

- no boxing and no array allocation; the template is parsed at compile time;
- an `IsEnabled(level)` check before any work, so disabled messages cost almost nothing;
- **compile-time checks**: a placeholder without a matching parameter, or a parameter without a placeholder, is a build error or warning (SYSLIB1013-SYSLIB1015 and friends);
- one place that lists every log event of a component, with stable event ids, which helps when you build dashboards and alerts.

Use it for any log statement that runs per request or per message. For one-off startup messages, the `LogInformation` extension methods are fine.

`LoggerMessage.Define<T1, T2>(...)` is the older, hand-written way to get the same performance; you will see it in code written before .NET 6.

### Console formatters

The console provider has three built-in **formatters**:

| Formatter | Select with | Output |
|---|---|---|
| `simple` (default) | `AddSimpleConsole(o => ...)` | `info: Category[id]` + message, optionally on one line with timestamps |
| `systemd` | `AddSystemdConsole()` | one line per message with a syslog priority prefix like `<6>`, for journald |
| `json` | `AddJsonConsole(o => ...)` | one JSON object per message, with the template, the structured properties and the scopes |

```csharp
// file: logs/formatters.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using System.Text.Json;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

var builder = Host.CreateApplicationBuilder(args);
builder.Logging.ClearProviders();
switch (args.FirstOrDefault())
{
    case "single":
        builder.Logging.AddSimpleConsole(o => { o.SingleLine = true; o.IncludeScopes = true; });
        break;
    case "systemd":
        builder.Logging.AddSystemdConsole();
        break;
    case "json":
        builder.Logging.AddJsonConsole(o =>
        {
            o.IncludeScopes = true;
            o.JsonWriterOptions = new JsonWriterOptions { Indented = true };
        });
        break;
}
using var host = builder.Build();
var log = host.Services.GetRequiredService<ILogger<Program>>();
using (log.BeginScope(new Dictionary<string, object> { ["OrderId"] = 42 }))
    log.LogWarning("Order {OrderId} total {Total} exceeds limit", 42, 99.90m);
```

```console
$ cd logs
$ dotnet run formatters.cs -- single
warn: Program[0] => System.Collections.Generic.Dictionary`2[System.String,System.Object] Order 42 total 99.90 exceeds limit
$ dotnet run formatters.cs -- systemd
<4>Program[0] Order 42 total 99.90 exceeds limit
$ dotnet run formatters.cs -- json
{
  "EventId": 0,
  "LogLevel": "Warning",
  "Category": "Program",
  "Message": "Order 42 total 99.90 exceeds limit",
  "State": {
    "OrderId": 42,
    "Total": 99.90,
    "{OriginalFormat}": "Order {OrderId} total {Total} exceeds limit"
  },
  "Scopes": [
    {
      "Message": "System.Collections.Generic.Dictionary\u00602[System.String,System.Object]",
      "OrderId": 42
    }
  ]
}
```

The JSON output keeps the template (`OriginalFormat`) and each property separately, which is what a log shipper (Fluent Bit, Vector, the Datadog or Elastic agents) needs. A common production setup is the JSON formatter without indentation (one line per message) on stdout, collected by the container platform. Add timestamps with `o.TimestampFormat = "yyyy-MM-ddTHH:mm:ss.fffZ "; o.UseUtcTimestamp = true;` (left out here so the output is reproducible).

The formatter can also be chosen in configuration, without code changes:

```json
{
  "Logging": {
    "Console": {
      "FormatterName": "json",
      "FormatterOptions": { "IncludeScopes": true, "TimestampFormat": "O", "UseUtcTimestamp": true }
    }
  }
}
```

### Serilog

[Serilog](https://serilog.net) is the most widely used third-party logging library for .NET. It brings many **sinks** (files with rolling, Seq, Elasticsearch, Splunk, Grafana Loki, ...), **enrichers** (machine name, thread id, request data) and a compact configuration syntax. With `Serilog.Extensions.Hosting` it replaces the built-in providers while your code keeps using `ILogger<T>`.

```json
// file: serilog/appsettings.json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": { "Microsoft": "Warning" }
    },
    "WriteTo": [
      {
        "Name": "Console",
        "Args": { "outputTemplate": "[{Level:u3}] {SourceContext}: {Message:lj} {Properties:j}{NewLine}{Exception}" }
      }
    ],
    "Enrich": [ "FromLogContext" ],
    "Properties": { "Application": "orders-worker" }
  }
}
```

```csharp
// file: serilog/app.cs
#:package Microsoft.Extensions.Hosting@11.0.0
#:package Serilog.Extensions.Hosting@11.0.1
#:package Serilog.Settings.Configuration@11.0.1
#:package Serilog.Sinks.Console@6.1.2
#:property PublishAot=false
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using Serilog;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.Configure<ConsoleLifetimeOptions>(o => o.SuppressStatusMessages = true);

// Replace the built-in providers with Serilog, configured from the "Serilog" section.
builder.Services.AddSerilog((services, lc) => lc
    .ReadFrom.Configuration(builder.Configuration)
    .ReadFrom.Services(services));

using var host = builder.Build();
var log = host.Services.GetRequiredService<ILogger<Program>>();   // still Microsoft's ILogger<T>
var order = new { Id = 42, Total = 99.90m, Items = 3 };
using (log.BeginScope(new Dictionary<string, object> { ["CorrelationId"] = "c-123" }))
{
    log.LogInformation("Order {OrderId} placed", order.Id);
    log.LogInformation("Order details {@Order}", order);     // @ = destructure into properties
}
await host.StopAsync();
```

```console
$ cd serilog
$ dotnet run app.cs
[INF] Program: Order 42 placed {"CorrelationId": "c-123", "Application": "orders-worker"}
[INF] Program: Order details {"Id": 42, "Total": 99.90, "Items": 3} {"CorrelationId": "c-123", "Application": "orders-worker"}
```

Notes:

- `{@Order}` made Serilog store the object's properties as a structured value instead of its `ToString()`; `{Properties:j}` in the template prints the remaining properties (scope values, enrichers) as JSON.
- `ReadFrom.Configuration` needs `Serilog.Settings.Configuration`. It uses reflection to find sinks by name, which is why the example turns off `PublishAot`; Serilog is not Native AOT-friendly in this mode.
- In ASP.NET Core, add `Serilog.AspNetCore` and `app.UseSerilogRequestLogging()` for one concise log line per request.
- To capture errors that happen while the host is being built, Serilog's documentation recommends a "bootstrap logger" (`Log.Logger = new LoggerConfiguration().WriteTo.Console().CreateBootstrapLogger()`) at the very top of `Program.cs`, and `Log.CloseAndFlush()` in a `finally`.

When to choose Serilog: you need a sink that has no OpenTelemetry or built-in equivalent (rolling files, Seq), or your organization standardizes on it. When you export logs through OpenTelemetry ([section 18](#18-opentelemetry-basics)), the built-in providers are usually enough.

### Log redaction

Logs often end up in systems with wider access than the database. **Redaction** removes or masks personal and sensitive data (e-mail addresses, names, card numbers) before a log record is written. The `Microsoft.Extensions.Compliance.*` libraries (part of the `dotnet/extensions` repository) do it in three steps:

1. **Classify** data with attributes derived from `DataClassificationAttribute`, organized in a *taxonomy*.
2. **Register redactors** per classification (`ErasingRedactor`, `HmacRedactor`, or your own).
3. **Enable redaction** in logging and use `[LoggerMessage]` methods, whose parameters carry the classification attributes.

```csharp
// file: redaction/app.cs
#:package Microsoft.Extensions.Hosting@11.0.0
#:package Microsoft.Extensions.Compliance.Redaction@11.0.1
#:package Microsoft.Extensions.Telemetry@11.0.1
using System.Text.Json;
using Microsoft.Extensions.Compliance.Classification;
using Microsoft.Extensions.Compliance.Redaction;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

var builder = Host.CreateApplicationBuilder(args);
builder.Logging.ClearProviders();
builder.Logging.AddJsonConsole(o => o.JsonWriterOptions = new JsonWriterOptions { Indented = true });
builder.Logging.EnableRedaction(o => o.ApplyDiscriminator = false);  // step 3 (see the note on the discriminator)
builder.Services.AddRedaction(r =>
{
    r.SetRedactor<ErasingRedactor>(new DataClassificationSet(OrdersTaxonomy.PersonalData));  // step 2
    r.SetRedactor<StarRedactor>(new DataClassificationSet(OrdersTaxonomy.PaymentData));
});

using var host = builder.Build();
var log = host.Services.GetRequiredService<ILogger<Program>>();
log.CustomerRegistered(customerId: 7, email: "ada@example.com", card: "4111111111111111");

// Step 1: a taxonomy and attributes for the classifications.
static class OrdersTaxonomy
{
    public const string Name = "Orders";
    public static DataClassification PersonalData => new(Name, nameof(PersonalData));
    public static DataClassification PaymentData => new(Name, nameof(PaymentData));
}
sealed class PersonalDataAttribute() : DataClassificationAttribute(OrdersTaxonomy.PersonalData);
sealed class PaymentDataAttribute() : DataClassificationAttribute(OrdersTaxonomy.PaymentData);

// A custom redactor: keep the last four characters.
sealed class StarRedactor : Redactor
{
    public override int GetRedactedLength(ReadOnlySpan<char> input) => input.Length;
    public override int Redact(ReadOnlySpan<char> source, Span<char> destination)
    {
        for (var i = 0; i < source.Length; i++)
            destination[i] = i < source.Length - 4 ? '*' : source[i];
        return source.Length;
    }
}

static partial class Log
{
    [LoggerMessage(Level = LogLevel.Information, Message = "Customer {CustomerId} registered, e-mail {Email}, card {Card}")]
    public static partial void CustomerRegistered(this ILogger logger, int customerId,
        [PersonalData] string email, [PaymentData] string card);
}
```

```console
$ cd redaction
$ dotnet run app.cs
{
  "EventId": 1501285499,
  "LogLevel": "Information",
  "Category": "Program",
  "Message": "Customer 7 registered, e-mail , card ************1111",
  "State": {
    "Message": "Microsoft.Extensions.Logging.ExtendedLogger\u002BModernTagJoiner",
    "Card": "************1111",
    "Email": "",
    "CustomerId": 7,
    "{OriginalFormat}": "Customer {CustomerId} registered, e-mail {Email}, card {Card}"
  }
}
```

The e-mail and the card number were classified, so they reached the log only in redacted form, both in the `State` properties and in the rendered `Message`. The `ErasingRedactor` replaced the e-mail with an empty string; the custom `StarRedactor` kept the last four digits.

> **The discriminator surprise.** The first version of this example called `EnableRedaction()` without options and printed `"card": "*****************card"`: the redactor had received `4111111111111111:card`. By default the redacting logger appends `:` and the property name (a *discriminator*) to every value before redacting it, so that hashing redactors such as `HmacRedactor` produce different hashes for the same value in different fields. A redactor that keeps part of the input must therefore either turn this off (`ApplyDiscriminator = false`, as above) or strip the suffix itself.

Other tools in the same packages: `HmacRedactor` replaces a value with a keyed hash instead of erasing it, so you can still correlate "the same customer" across log lines without storing the e-mail; `[LogProperties]` on a `[LoggerMessage]` parameter logs all properties of an object and applies the classifications of its members. The same classification attributes drive redaction in HTTP logging ([guide 07](07-aspnet-core.md)).
## 15. Health checks

A **health check** answers "can this instance do its job right now?". Orchestrators and load balancers call it to decide whether to restart a container (*liveness*) or send it traffic (*readiness*). `Microsoft.Extensions.Diagnostics.HealthChecks` provides the model; ASP.NET Core maps it to HTTP endpoints.

| Probe | Question | Should check | Typical endpoint |
|---|---|---|---|
| **Liveness** | is the process stuck? restart it? | almost nothing: the process answers | `/health/live` |
| **Readiness** | can it serve requests now? | dependencies: database, broker, warm caches | `/health/ready` |
| **Startup** | has it finished starting? | one-off initialization (migrations, cache warm-up) | `/health/startup` |

Do **not** put a database check in the liveness probe: when the database goes down, Kubernetes would restart every instance of your service, which does not fix the database and adds load.

### Writing and running checks

A check implements `IHealthCheck` and returns `Healthy`, `Degraded` or `Unhealthy`, with an optional description, exception and data.

```csharp
// file: health/checks.cs
#:package Microsoft.Extensions.Hosting@11.0.0
#:package Microsoft.Extensions.Diagnostics.HealthChecks@11.0.0
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Diagnostics.HealthChecks;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

var builder = Host.CreateApplicationBuilder(args);
// HealthCheckService logs every failing check itself (event 103). Silence it here to keep the output readable.
builder.Logging.AddFilter("Microsoft.Extensions.Diagnostics.HealthChecks", LogLevel.None);
builder.Services.AddSingleton<OrderQueue>();
builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy("process is running"), tags: ["live"])
    .AddCheck<QueueBacklogCheck>("order-queue", tags: ["ready"])
    .AddCheck<DatabaseCheck>("database", failureStatus: HealthStatus.Unhealthy, tags: ["ready"],
                             timeout: TimeSpan.FromSeconds(2));

using var host = builder.Build();
var health = host.Services.GetRequiredService<HealthCheckService>();
var queue = host.Services.GetRequiredService<OrderQueue>();

await Report("all checks", null);
await Report("liveness", c => c.Tags.Contains("live"));
queue.Backlog = 1500;                       // simulate a growing backlog
await Report("readiness, big backlog", c => c.Tags.Contains("ready"));

async Task Report(string title, Func<HealthCheckRegistration, bool>? predicate)
{
    HealthReport report = await health.CheckHealthAsync(predicate);
    Console.WriteLine($"{title}: {report.Status}");
    foreach (var (name, entry) in report.Entries.OrderBy(e => e.Key))
        Console.WriteLine($"  {name,-12} {entry.Status,-9} {entry.Description}" +
                          (entry.Exception is null ? "" : $" ({entry.Exception.GetType().Name})"));
}

class OrderQueue { public int Backlog { get; set; } = 12; }

class QueueBacklogCheck(OrderQueue queue) : IHealthCheck
{
    public Task<HealthCheckResult> CheckHealthAsync(HealthCheckContext context, CancellationToken ct = default)
    {
        var data = new Dictionary<string, object> { ["backlog"] = queue.Backlog };
        return Task.FromResult(queue.Backlog switch
        {
            < 1000 => HealthCheckResult.Healthy($"{queue.Backlog} messages waiting", data),
            _ => HealthCheckResult.Degraded($"{queue.Backlog} messages waiting", data: data),
        });
    }
}

class DatabaseCheck : IHealthCheck
{
    public async Task<HealthCheckResult> CheckHealthAsync(HealthCheckContext context, CancellationToken ct = default)
    {
        try
        {
            await Task.Delay(10, ct);            // stands in for "SELECT 1"
            throw new TimeoutException("connection timed out");
        }
        catch (Exception ex)
        {
            // context.Registration.FailureStatus is what the registration asked for (Unhealthy here).
            return new HealthCheckResult(context.Registration.FailureStatus, "cannot reach the orders database", ex);
        }
    }
}
```

```console
$ cd health
$ dotnet run checks.cs
all checks: Unhealthy
  database     Unhealthy cannot reach the orders database (TimeoutException)
  order-queue  Healthy   12 messages waiting
  self         Healthy   process is running
liveness: Healthy
  self         Healthy   process is running
readiness, big backlog: Unhealthy
  database     Unhealthy cannot reach the orders database (TimeoutException)
  order-queue  Degraded  1500 messages waiting
```

The overall status is the **worst** status of the checks that ran. Checks run in parallel; a check that throws is reported with the registration's `failureStatus`, and `timeout` cancels a check that takes too long.

Ready-made checks for common dependencies exist in the community `AspNetCore.HealthChecks.*` packages (SQL Server, PostgreSQL, Redis, RabbitMQ, Kafka, URIs, ...), and EF Core has `AddDbContextCheck<TContext>()` in `Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore`.

### Health endpoints in ASP.NET Core

Web apps map checks to endpoints with `MapHealthChecks`. The response is plain text (`Healthy`, `Degraded`, `Unhealthy`) with status 200 for Healthy and Degraded and 503 for Unhealthy, unless you change it.

```csharp
// file: health/web.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using System.Text.Json;
using Microsoft.AspNetCore.Diagnostics.HealthChecks;
using Microsoft.Extensions.Diagnostics.HealthChecks;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
var dbUp = true;
builder.Services.AddHealthChecks()
    .AddCheck("database", () => dbUp ? HealthCheckResult.Healthy() : HealthCheckResult.Unhealthy("db down"),
              tags: ["ready"]);

var app = builder.Build();

// Liveness: run no checks at all, just prove the process answers.
app.MapHealthChecks("/health/live", new HealthCheckOptions { Predicate = _ => false });

// Readiness: only checks tagged "ready", with a JSON body.
app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = c => c.Tags.Contains("ready"),
    ResponseWriter = async (context, report) =>
    {
        context.Response.ContentType = "application/json";
        await JsonSerializer.SerializeAsync(context.Response.Body, new
        {
            status = report.Status.ToString(),
            checks = report.Entries.Select(e => new { name = e.Key, status = e.Value.Status.ToString(), e.Value.Description }),
        });
    },
});

app.MapPost("/simulate/db-down", () => { dbUp = false; return "ok"; });
app.Run("http://127.0.0.1:50600");
```

```console
$ cd health
$ dotnet run web.cs &
$ curl -s -w " %{http_code}\n" http://127.0.0.1:50600/health/live
Healthy 200
$ curl -s -w " %{http_code}\n" http://127.0.0.1:50600/health/ready
{"status":"Healthy","checks":[{"name":"database","status":"Healthy","Description":null}]} 200
$ curl -s -X POST http://127.0.0.1:50600/simulate/db-down; echo
ok
$ curl -s -w " %{http_code}\n" http://127.0.0.1:50600/health/ready
{"status":"Unhealthy","checks":[{"name":"database","status":"Unhealthy","Description":"db down"}]} 503
```

`#:property PublishAot=false` is there because the response writer serializes an anonymous type with reflection-based `System.Text.Json`, which `PublishAot` disables ([guide 07](07-aspnet-core.md) explains this in detail).

Endpoint options worth knowing: `RequireHost("*:8081")` to serve health checks only on an internal management port, `.RequireAuthorization()` for detailed reports, `.DisableHttpMetrics()` to keep probes out of your request metrics, and `ResultStatusCodes` to change the status mapping. Kubernetes then uses:

```yaml
livenessProbe:
  httpGet: { path: /health/live, port: 8080 }
readinessProbe:
  httpGet: { path: /health/ready, port: 8080 }
  periodSeconds: 10
```

### Publishing health periodically

A worker service without HTTP can still report health: implement `IHealthCheckPublisher`, and the host runs all checks periodically and hands you the report (to push to a monitoring system, write a file for a Docker `HEALTHCHECK`, or log):

```csharp
// file: health/publisher.cs
#:package Microsoft.Extensions.Hosting@11.0.0
#:package Microsoft.Extensions.Diagnostics.HealthChecks@11.0.0
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Diagnostics.HealthChecks;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.Configure<ConsoleLifetimeOptions>(o => o.SuppressStatusMessages = true);
builder.Services.AddHealthChecks().AddCheck("self", () => HealthCheckResult.Healthy());
builder.Services.Configure<HealthCheckPublisherOptions>(o =>
{
    o.Delay = TimeSpan.FromMilliseconds(100);     // first run after startup (default 5 s)
    o.Period = TimeSpan.FromSeconds(1);           // then every second (default 30 s; minimum 1 s)
});
builder.Services.AddSingleton<IHealthCheckPublisher, FilePublisher>();

using var host = builder.Build();
await host.StartAsync();
await Task.Delay(1500);
await host.StopAsync();
Console.WriteLine($"health file says: {File.ReadAllText("health.txt")}");

class FilePublisher : IHealthCheckPublisher
{
    int runs;
    public Task PublishAsync(HealthReport report, CancellationToken ct)
    {
        if (++runs == 1) Console.WriteLine($"first publish: {report.Status}");
        return File.WriteAllTextAsync("health.txt", report.Status.ToString(), ct);
    }
}
```

```console
$ cd health
$ dotnet run publisher.cs
first publish: Healthy
health file says: Healthy
```

`HealthCheckPublisherOptions.Period` must be at least one second: a first version of this example used 300 ms and the host failed to start with *The Period must be greater than or equal to one second*. `Predicate` and `Timeout` on the same options select which checks the publisher runs.

## 16. Metrics with System.Diagnostics.Metrics

**Metrics** are numbers aggregated over time: requests per second, order totals, queue length, latency percentiles. They are cheap to collect (no per-event record is stored) and are the basis of dashboards and alerts. .NET's metrics API, `System.Diagnostics.Metrics` (since .NET 6), is the OpenTelemetry metrics API for .NET: the same instruments are read by OpenTelemetry exporters, `dotnet-counters`, and in-process listeners.

| Instrument | Records | Example |
|---|---|---|
| `Counter<T>` | a value that only goes up (you add increments) | orders placed, bytes sent |
| `UpDownCounter<T>` | a value that goes up and down | items in a queue, active connections |
| `Histogram<T>` | a distribution of values | order total, request duration |
| `Gauge<T>` (since .NET 9) | the current value, set when it changes | temperature, configured pool size |
| `ObservableCounter<T>`, `ObservableUpDownCounter<T>`, `ObservableGauge<T>` | a value read by a callback when the collector asks | CPU time, cache size |

Instruments belong to a **`Meter`** (a named group, usually one per component, like `Orders`). Measurements can carry **tags** (key/value dimensions such as `status=paid`, `region=eu`). Keep tag values low-cardinality: never use an order id or user id as a tag.

### Creating instruments with `IMeterFactory`

In an app with DI, get meters from `IMeterFactory` (registered by the host) rather than `new Meter(...)`: the factory caches meters, disposes them with the container, and keeps tests isolated from each other.

```csharp
// file: metrics/meters.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using System.Diagnostics.Metrics;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddSingleton<OrdersMetrics>();
using var host = builder.Build();

// An in-process listener, to see the measurements. In production an exporter does this.
using var listener = new MeterListener();
listener.InstrumentPublished = (instrument, l) =>
{
    if (instrument.Meter.Name == OrdersMetrics.MeterName) l.EnableMeasurementEvents(instrument);
};
listener.SetMeasurementEventCallback<long>(Print);
listener.SetMeasurementEventCallback<double>(Print);
listener.SetMeasurementEventCallback<int>(Print);
listener.Start();

var metrics = host.Services.GetRequiredService<OrdersMetrics>();
metrics.OrderPlaced("eu", 99.90);
metrics.OrderPlaced("us", 12.50);
metrics.QueueChanged(+3);
metrics.QueueChanged(-1);
listener.RecordObservableInstruments();          // polls the observable instruments now

static void Print<T>(Instrument instrument, T value, ReadOnlySpan<KeyValuePair<string, object?>> tags, object? state)
{
    var tagText = string.Join(",", tags.ToArray().Select(t => $"{t.Key}={t.Value}"));
    Console.WriteLine($"{instrument.Name} ({instrument.GetType().Name.Split('`')[0]}, {instrument.Unit}) = {value} [{tagText}]");
}

class OrdersMetrics
{
    public const string MeterName = "Orders";
    readonly Counter<long> placed;
    readonly Histogram<double> value;
    readonly UpDownCounter<int> queued;
    int cacheEntries = 128;

    public OrdersMetrics(IMeterFactory meterFactory)
    {
        Meter meter = meterFactory.Create(MeterName);
        placed = meter.CreateCounter<long>("orders.placed", unit: "{order}", description: "Orders placed");
        value = meter.CreateHistogram<double>("orders.value", unit: "EUR", description: "Order totals");
        queued = meter.CreateUpDownCounter<int>("orders.queue.length", unit: "{order}");
        meter.CreateObservableGauge("orders.cache.entries", () => cacheEntries, unit: "{entry}");
    }

    public void OrderPlaced(string region, double total)
    {
        var tag = new KeyValuePair<string, object?>("region", region);
        placed.Add(1, tag);
        value.Record(total, tag);
    }

    public void QueueChanged(int delta) => queued.Add(delta);
}
```

```console
$ cd metrics
$ dotnet run meters.cs
orders.placed (Counter, {order}) = 1 [region=eu]
orders.value (Histogram, EUR) = 99.9 [region=eu]
orders.placed (Counter, {order}) = 1 [region=us]
orders.value (Histogram, EUR) = 12.5 [region=us]
orders.queue.length (UpDownCounter, {order}) = 3 []
orders.queue.length (UpDownCounter, {order}) = -1 []
orders.cache.entries (ObservableGauge, {entry}) = 128 []
```

A `MeterListener` sees **raw measurements**: the `UpDownCounter` reports `+3` and `-1`, not the current length 2. Aggregation (sums, rates, histogram buckets) is the job of the collector, for example the OpenTelemetry SDK or `dotnet-counters`. The observable gauge reported nothing until something asked (`RecordObservableInstruments`); exporters do that on every collection interval.

Conventions (from the OpenTelemetry semantic conventions): lowercase dotted names (`orders.placed`), units in UCUM notation (`s`, `By`, `{order}`), and one meter per library or component. Recording a measurement when nobody listens costs almost nothing, so you can instrument freely.

### Observing metrics without code

The runtime, ASP.NET Core, Kestrel, `HttpClient`, EF Core and others publish built-in metrics (`System.Runtime`, `Microsoft.AspNetCore.Hosting`, `System.Net.Http`, ...). The `dotnet-counters` tool shows any meter of a running process:

```console
$ # skip-test
$ dotnet tool install --global dotnet-counters
$ dotnet-counters monitor --name orders-worker --counters Orders,System.Runtime
```

That block was not run: it installs a global tool and needs an interactive terminal. [Guide 04](04-tooling-build-and-deploy.md) covers the diagnostics tools. In production you export metrics with OpenTelemetry ([section 18](#18-opentelemetry-basics)) to Prometheus, Grafana, Azure Monitor or another backend.

### Testing metrics

`MetricCollector<T>` from `Microsoft.Extensions.Diagnostics.Testing` records the measurements of one instrument, which makes metrics easy to assert in unit tests:

```csharp
// file: metrics/collector.cs
#:package Microsoft.Extensions.Hosting@11.0.0
#:package Microsoft.Extensions.Diagnostics.Testing@11.0.1
using System.Diagnostics.Metrics;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Diagnostics.Metrics.Testing;

var services = new ServiceCollection();
services.AddMetrics();                                   // registers IMeterFactory (the host does this for you)
using var provider = services.BuildServiceProvider();
var factory = provider.GetRequiredService<IMeterFactory>();

using var collector = new MetricCollector<long>(factory, "Orders", "orders.placed");

var counter = factory.Create("Orders").CreateCounter<long>("orders.placed");
counter.Add(1, new KeyValuePair<string, object?>("region", "eu"));
counter.Add(2, new KeyValuePair<string, object?>("region", "us"));

foreach (var m in collector.GetMeasurementSnapshot())
    Console.WriteLine($"{m.Value} region={m.Tags["region"]}");
Console.WriteLine($"last value: {collector.LastMeasurement?.Value}");
```

```console
$ dotnet run metrics/collector.cs
1 region=eu
2 region=us
last value: 2
```

## 17. Tracing with Activity and ActivitySource

A **trace** follows one operation (an HTTP request, a message) through all the services and components it touches. It is a tree of **spans**; each span has a name, a start time, a duration, tags, events and a status. In .NET a span is an **`Activity`** (`System.Diagnostics`), created by an **`ActivitySource`**. These are the OpenTelemetry tracing API for .NET; there is no separate `Tracer` type to learn.

| OpenTelemetry term | .NET type |
|---|---|
| Tracer | `ActivitySource` |
| Span | `Activity` |
| Span attributes | `Activity.SetTag` / `AddTag` |
| Span events | `Activity.AddEvent` |
| Span status | `Activity.SetStatus(ActivityStatusCode.Error, ...)` |
| Span context (trace id, span id) | `Activity.Context`, `ActivityContext` |
| Context propagation (`traceparent` header) | `DistributedContextPropagator` |

### Creating activities

```csharp
// file: tracing/activities.cs
using System.Diagnostics;

var source = new ActivitySource("Orders", "1.0.0");

// 1. Without a listener, StartActivity returns null: tracing costs (almost) nothing when nobody listens.
using (Activity? unobserved = source.StartActivity("PlaceOrder"))
    Console.WriteLine($"without listener: activity is {(unobserved is null ? "null" : "created")}");

// 2. A listener decides which sources it wants and whether to record them (sampling).
using var listener = new ActivityListener
{
    ShouldListenTo = s => s.Name == "Orders",
    Sample = (ref ActivityCreationOptions<ActivityContext> _) => ActivitySamplingResult.AllDataAndRecorded,
    ActivityStopped = a => Console.WriteLine(
        $"  stopped: {a.DisplayName,-14} kind={a.Kind,-8} status={a.Status,-5} tags=[{string.Join(", ", a.TagObjects.Select(t => $"{t.Key}={t.Value}"))}]" +
        (a.Events.Any() ? $" events=[{string.Join(", ", a.Events.Select(e => e.Name))}]" : "")),
};
ActivitySource.AddActivityListener(listener);

using (Activity? root = source.StartActivity("PlaceOrder", ActivityKind.Server))
{
    root?.SetTag("order.id", 42);
    root?.SetTag("order.items", 3);

    using (Activity? child = source.StartActivity("ReserveStock"))       // parent = Activity.Current
    {
        Console.WriteLine($"child shares the trace id: {child?.TraceId == root?.TraceId}");
        Console.WriteLine($"child's parent is root:    {child?.ParentSpanId == root?.SpanId}");
        child?.AddEvent(new ActivityEvent("stock.reserved"));
    }

    using (Activity? payment = source.StartActivity("ChargeCard", ActivityKind.Client))
    {
        try
        {
            throw new TimeoutException("gateway timeout");
        }
        catch (Exception ex)
        {
            payment?.SetStatus(ActivityStatusCode.Error, ex.Message);
            payment?.AddException(ex);                                     // adds an "exception" event
        }
    }
}

// 3. The W3C trace context id, as sent in the 'traceparent' HTTP header.
using (Activity? a = source.StartActivity("Format"))
    Console.WriteLine($"id format: {a?.IdFormat}, id has 4 parts: {a?.Id?.Split('-').Length == 4}");
```

```console
$ dotnet run tracing/activities.cs
without listener: activity is null
child shares the trace id: True
child's parent is root:    True
  stopped: ReserveStock   kind=Internal status=Unset tags=[] events=[stock.reserved]
  stopped: ChargeCard     kind=Client   status=Error tags=[] events=[exception]
  stopped: PlaceOrder     kind=Server   status=Unset tags=[order.id=42, order.items=3]
id format: W3C, id has 4 parts: True
  stopped: Format         kind=Internal status=Unset tags=[]
```

Points to remember:

- **Always use `?.`** on activities: `StartActivity` returns `null` when no listener samples the source. This is by design; it makes instrumentation free when tracing is off.
- `Activity.Current` is stored in an `AsyncLocal`, so a new activity automatically becomes a child of the current one, across `await` and across classes.
- `ActivityKind` tells backends how to draw the span: `Server` (handles an incoming request), `Client` (outgoing call), `Producer`/`Consumer` (messaging), `Internal` (default).
- `AddException` (since .NET 9) records the exception as an event with the OpenTelemetry attribute names (`exception.type`, `exception.message`, `exception.stacktrace`).
- Use the OpenTelemetry semantic conventions for tag names where they exist (`http.request.method`, `db.system.name`, `messaging.destination.name`), and your own prefix (`order.`) for domain data.

### Propagating the context between services

For a trace to cross a process boundary, the caller **injects** the context into the message (HTTP headers, message properties), and the receiver **extracts** it and starts its activity with that parent. `HttpClient` and ASP.NET Core do this automatically with the W3C `traceparent` header. For your own transports (a queue, a custom protocol) use `DistributedContextPropagator`:

```csharp
// file: tracing/propagation.cs
using System.Diagnostics;

using var listener = new ActivityListener
{
    ShouldListenTo = _ => true,
    Sample = (ref ActivityCreationOptions<ActivityContext> _) => ActivitySamplingResult.AllDataAndRecorded,
};
ActivitySource.AddActivityListener(listener);
var source = new ActivitySource("Orders");
var propagator = DistributedContextPropagator.Current;          // W3C trace context by default

// Producer side: inject the current context into the message headers.
var headers = new Dictionary<string, string>();
ActivityTraceId producerTrace;
using (var send = source.StartActivity("orders publish", ActivityKind.Producer))
{
    producerTrace = send!.TraceId;
    propagator.Inject(send, headers, (carrier, key, value) => ((Dictionary<string, string>)carrier!)[key] = value);
}
Console.WriteLine($"headers: {string.Join(", ", headers.Keys)}");

// Consumer side (another process): extract the context and use it as the parent.
propagator.ExtractTraceIdAndState(headers,
    (object? carrier, string name, out string? value, out IEnumerable<string>? values) =>
    {
        values = null;
        ((Dictionary<string, string>)carrier!).TryGetValue(name, out value);
    },
    out string? traceParent, out string? traceState);

ActivityContext parent = ActivityContext.Parse(traceParent!, traceState);
using var receive = source.StartActivity("orders process", ActivityKind.Consumer, parent);
Console.WriteLine($"consumer continues the producer's trace: {receive!.TraceId == producerTrace}");
```

```console
$ dotnet run tracing/propagation.cs
headers: traceparent
consumer continues the producer's trace: True
```

**Baggage** (`Activity.AddBaggage`, or the `Baggage` API in OpenTelemetry) is propagated the same way in a `baggage` header. Use it sparingly: it is sent with every outgoing call.

### New in .NET 11: configuring listeners with `AddTracing`

Before .NET 11, a listener like the one above had to be written by hand (or provided by OpenTelemetry). .NET 11 adds `services.AddTracing(...)` in `Microsoft.Extensions.Diagnostics` (part of the host), which registers listeners and **rules** that enable or disable tracing per source and per operation name. Rules can also come from configuration (`AddConfiguration`), so you can change what is traced without a redeploy, in the same way that the `Logging` section controls log levels.

```csharp
// file: tracing/addtracing.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using System.Diagnostics;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Diagnostics.Tracing;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddTracing(tracing => tracing
    .AddListener("console", listener =>
    {
        listener.Sample = (ref ActivityCreationOptions<ActivityContext> _) => ActivitySamplingResult.AllDataAndRecorded;
        listener.ActivityStopped = a => Console.WriteLine($"  traced: {a.Source.Name}/{a.DisplayName}");
    })
    .EnableTracing(sourceName: "Orders")
    .DisableTracing(sourceName: "Orders", operationName: "HealthPing"));

using var host = builder.Build();
await host.StartAsync();             // listeners are attached when the host starts

var orders = new ActivitySource("Orders");
var other = new ActivitySource("Inventory");
foreach (var (source, op) in new[] { (orders, "PlaceOrder"), (orders, "HealthPing"), (other, "Reserve") })
{
    using var a = source.StartActivity(op);
    Console.WriteLine($"{source.Name}/{op}: {(a is null ? "not traced" : "traced")}");
}
await host.StopAsync();
```

```console
$ cd tracing
$ dotnet run addtracing.cs 2>&1 | grep -v -e "^info:" -e "^      "
Orders/PlaceOrder: traced
  traced: Orders/PlaceOrder
Orders/HealthPing: not traced
Inventory/Reserve: not traced
```

The listener needs a `Sample` delegate; without one, the first version of this example traced nothing at all. The `grep` hides the host's status messages. This API is new in .NET 11 and does not exist on .NET 10; with OpenTelemetry (next section) you get the same control through `AddSource(...)` and samplers.

## 18. OpenTelemetry basics

**OpenTelemetry** (OTel) is the vendor-neutral standard for collecting traces, metrics and logs and sending them to a backend (Jaeger, Tempo, Prometheus, Grafana, Azure Monitor, Datadog, Honeycomb, the Aspire dashboard, ...). In .NET:

- the **API** is built into the runtime: `ActivitySource` for traces, `Meter` for metrics, `ILogger` for logs (sections 13-17);
- the **SDK** (NuGet packages `OpenTelemetry.*`) collects that data, adds resource information (service name, version, host), samples, batches, and **exports** it, usually with OTLP (the OpenTelemetry protocol) to a collector.

This section shows the setup and verifies it with the console exporter. Exporting to a real backend, the OpenTelemetry Collector, sampling strategies and the Aspire dashboard are in [guide 09](09-distributed-systems-and-aspire.md).

```csharp
// file: otel/app.cs
#:package Microsoft.Extensions.Hosting@11.0.0
#:package OpenTelemetry.Extensions.Hosting@1.21.0
#:package OpenTelemetry.Exporter.Console@1.21.0
using System.Diagnostics;
using System.Diagnostics.Metrics;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using OpenTelemetry.Logs;
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

var builder = Host.CreateApplicationBuilder(args);
builder.Logging.ClearProviders();                      // only OpenTelemetry's console exporter writes logs here
builder.Services.Configure<ConsoleLifetimeOptions>(o => o.SuppressStatusMessages = true);

builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService(serviceName: "orders-worker", serviceVersion: "1.2.0"))
    .WithTracing(t => t
        .AddSource("Orders")                           // which ActivitySources to collect
        .AddConsoleExporter())
    .WithMetrics(m => m
        .AddMeter("Orders")                            // which Meters to collect
        .AddConsoleExporter())
    .WithLogging(l => l.AddConsoleExporter());         // ILogger -> OpenTelemetry log records

using var host = builder.Build();
await host.StartAsync();

var source = new ActivitySource("Orders");
var placed = host.Services.GetRequiredService<IMeterFactory>().Create("Orders").CreateCounter<long>("orders.placed");
var log = host.Services.GetRequiredService<ILogger<Program>>();

using (var activity = source.StartActivity("PlaceOrder"))
{
    activity?.SetTag("order.id", 42);
    placed.Add(1, new KeyValuePair<string, object?>("region", "eu"));
    log.LogInformation("Order {OrderId} placed", 42);   // carries the trace and span id of PlaceOrder
}

await host.StopAsync();     // flushes: the metrics exporter writes its final collection on shutdown
```

```console
$ cd otel
$ dotnet run app.cs > otel.txt; grep -c "" otel.txt
58
$ grep -E "^(LogRecord\.(TraceId|SpanId|CategoryName|Body)|Activity\.(TraceId|SpanId|DisplayName|Kind)|Metric Name|Value|service\.name|    (OrderId|order\.id))" otel.txt
LogRecord.TraceId:                 <any>
LogRecord.SpanId:                  <any>
LogRecord.CategoryName:            Program
LogRecord.Body:                    Order {OrderId} placed
    OrderId: 42
service.name: orders-worker
Activity.TraceId:            <any>
Activity.SpanId:             <any>
Activity.DisplayName:        PlaceOrder
Activity.Kind:               Internal
    order.id: 42
Metric Name: orders.placed, Metric Type: LongSum
Value: 1
$ grep -E "^(LogRecord|Activity)\.(TraceId|SpanId)" otel.txt | awk '{print $2}' | sort -u | wc -l
2
```

The full output (58 lines) also has timestamps, the complete resource and the metric's time window; the `grep` keeps the interesting lines. The last command proves that the log record and the activity share the same trace id and span id (two distinct values in total: one trace id, one span id). What this shows:

- **Logs are correlated with traces automatically**: the log written inside `PlaceOrder` carries its `TraceId` and `SpanId`. In a backend you can jump from a log line to the trace it belongs to.
- The **resource** (`service.name`, `service.version`, plus SDK attributes and a random `service.instance.id`) is attached to every signal.
- **Only the sources and meters you list are collected**: `AddSource("Orders")` and `AddMeter("Orders")`. Forgetting `AddSource` is the number one reason for "my spans do not show up".
- Metrics are aggregated (`LongSum` with value 1 for `region: eu`) and exported periodically (the interval is configurable through the metric reader options) and once more at shutdown, which is why `StopAsync` matters.

### Exporting with OTLP

In a real deployment you replace the console exporters with one OTLP exporter for all three signals. Its endpoint and headers come from the standard OpenTelemetry environment variables, so the same build runs against any backend:

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService("orders-worker"))
    .WithTracing(t => t.AddSource("Orders").AddHttpClientInstrumentation())
    .WithMetrics(m => m.AddMeter("Orders").AddRuntimeInstrumentation())
    .WithLogging()
    .UseOtlpExporter();          // package OpenTelemetry.Exporter.OpenTelemetryProtocol
```

```sh
export OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
export OTEL_SERVICE_NAME=orders-worker
export OTEL_RESOURCE_ATTRIBUTES=deployment.environment.name=production
```

ASP.NET Core 11 adds the standard OpenTelemetry attributes to its own `Microsoft.AspNetCore` activities natively. `OpenTelemetry.Instrumentation.AspNetCore` still adds options such as filtering and enrichment; see [guide 07](07-aspnet-core.md) and [guide 09](09-distributed-systems-and-aspire.md).

Package versions used here: `OpenTelemetry.Extensions.Hosting` and `OpenTelemetry.Exporter.Console` **1.21.0**, the latest stable release in December 2026 (1.22 was in release-candidate stage).

## 19. Worker services, systemd and Windows services

A **worker service** is a host with hosted services and no HTTP server: a queue consumer, a scheduler, an ETL job. The `worker` template creates one:

```console
$ dotnet new worker -o OrdersWorker --force > /dev/null && echo created
created
$ cat OrdersWorker/OrdersWorker.csproj
<Project Sdk="Microsoft.NET.Sdk.Worker">

  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <UserSecretsId>dotnet-OrdersWorker-<any></UserSecretsId>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.Extensions.Hosting" Version="11.0.0" />
  </ItemGroup>
</Project>
$ cat OrdersWorker/Program.cs
using OrdersWorker;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddHostedService<Worker>();

var host = builder.Build();
host.Run();
```

The template uses the `Microsoft.NET.Sdk.Worker` SDK, which adds the hosting-related implicit `using`s (so `Host`, `BackgroundService` and `ILogger` need no `using` lines), a `UserSecretsId`, a `Worker.cs` with a `BackgroundService`, `appsettings.json` files, and `Properties/launchSettings.json` that sets `DOTNET_ENVIRONMENT=Development` for `dotnet run`.

### Running as a systemd service (Linux)

`systemd` is the service manager of most Linux distributions. Add the `Microsoft.Extensions.Hosting.Systemd` package and call `AddSystemd()`. When the process runs under systemd, this:

- replaces `ConsoleLifetime` with `SystemdLifetime`, which sends `READY=1` and `STOPPING=1` notifications (for `Type=notify` units), so `systemctl start` waits until the app has really started;
- switches the console logger to the `systemd` formatter, whose `<6>`-style prefixes let journald store the log level;
- does nothing when the process is not under systemd, so the same binary runs fine from a terminal.

```csharp
// file: systemd/worker.cs
#:package Microsoft.Extensions.Hosting@11.0.0
#:package Microsoft.Extensions.Hosting.Systemd@11.0.0
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Hosting.Systemd;
using Microsoft.Extensions.Logging;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddSystemd();
builder.Services.AddHostedService<OneShot>();
using var host = builder.Build();
await host.RunAsync();

class OneShot(ILogger<OneShot> log, IHostLifetime lifetime, IHostApplicationLifetime app) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        await Task.Delay(200, ct);
        log.LogInformation("Under systemd: {UnderSystemd}, lifetime: {Lifetime}",
            SystemdHelpers.IsSystemdService(), lifetime.GetType().Name);
        log.LogWarning("Done, stopping");
        app.StopApplication();
    }
}
```

From a terminal it behaves like any console app. To verify the systemd integration without installing anything, the second command starts the built binary as a **transient user unit** with `systemd-run --user` (`Type=notify`, output piped back to the terminal; the unit disappears when the process exits):

```console
$ cd systemd
$ dotnet build worker.cs -o out > /dev/null && ./out/worker
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
info: Microsoft.Hosting.Lifetime[0]
      Hosting environment: Production
info: Microsoft.Hosting.Lifetime[0]
      Content root path: <any>/systemd
info: OneShot[0]
      Under systemd: False, lifetime: ConsoleLifetime
warn: OneShot[0]
      Done, stopping
info: Microsoft.Hosting.Lifetime[0]
      Application is shutting down...
$ systemd-run --user --wait --pipe --quiet -p Type=notify $PWD/out/worker
<6>Microsoft.Hosting.Lifetime[0] Application started. Hosting environment: Production; Content root path: <any>
<6>OneShot[0] Under systemd: True, lifetime: SystemdLifetime
<4>OneShot[0] Done, stopping
<6>Microsoft.Hosting.Lifetime[0] Application is shutting down...
```

Under systemd, the lifetime is `SystemdLifetime`, and each log line is a single line prefixed with its syslog priority (`<6>` informational, `<4>` warning), which journald understands. The host's status messages were also logged in that format, compressed into one line. Look at the content root in that line (masked here): it is the home directory of the user, because a systemd unit starts in `/` or the home directory, not in the folder of the binary, so `appsettings.json` would not be found. Set `WorkingDirectory=` in the unit file, as below, or set the content root in code (`ContentRootPath = AppContext.BaseDirectory`).

For a real installation, publish the app (self-contained or framework-dependent, see [guide 04](04-tooling-build-and-deploy.md)) and write a unit file. This was not run here, because it needs root:

```ini
# /etc/systemd/system/orders-worker.service
[Unit]
Description=Orders worker
After=network-online.target

[Service]
Type=notify
ExecStart=/opt/orders-worker/OrdersWorker
WorkingDirectory=/opt/orders-worker
User=orders
Environment=DOTNET_ENVIRONMENT=Production
Environment=ConnectionStrings__orders=Host=db;Database=orders
Restart=on-failure
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
```

```console
$ # skip-test
$ sudo systemctl daemon-reload
$ sudo systemctl enable --now orders-worker
$ journalctl -u orders-worker -f
```

`Restart=on-failure` together with the .NET 11 behavior of a failing `BackgroundService` (non-zero exit, [section 2](#2-hosted-services-and-the-application-lifetime)) gives you automatic restarts. Keep `TimeoutStopSec` above `HostOptions.ShutdownTimeout`.

### Running as a Windows service

Add `Microsoft.Extensions.Hosting.WindowsServices` and call `AddWindowsService()`. It installs `WindowsServiceLifetime` when the process is started by the Service Control Manager, sets the content root to the executable's folder (services start in `C:\Windows\System32`), and adds the Event Log logging provider. Like `AddSystemd()`, it does nothing elsewhere, so you can call both.

```csharp
builder.Services.AddWindowsService(options => options.ServiceName = "Orders Worker");
```

```console
$ # skip-test
$ dotnet publish -c Release -r win-x64 --self-contained -o C:\services\orders-worker
$ sc.exe create "Orders Worker" binPath= "C:\services\orders-worker\OrdersWorker.exe" start= auto
$ sc.exe failure "Orders Worker" reset= 0 actions= restart/60000
$ sc.exe start "Orders Worker"
```

Those commands were not run (no Windows on the test machine). Logs from a Windows service go to the Event Log (Warning and above by default) and to any other provider you configure; the console output is lost.

### Running in a container

In containers, none of the above is needed: the container runtime sends `SIGTERM`, which `ConsoleLifetime` already handles, and logs go to stdout. Build an image without a Dockerfile with `dotnet publish /t:PublishContainer` ([guide 04](04-tooling-build-and-deploy.md)), and run it with Kubernetes, Docker Compose or Aspire ([guide 09](09-distributed-systems-and-aspire.md)). Remember the three settings that matter for workers in containers: the stop grace period versus `ShutdownTimeout`, JSON console logs, and health reporting (a readiness endpoint, or a file written by an `IHealthCheckPublisher`).

## 20. Complete example: the orders worker

This example puts the chapter together in a normal project: a worker that receives orders, stores them, publishes an `OrderPlaced` event to an in-process queue, and processes payments in a background service. It uses:

- an extension method `AddOrders()` that registers the module (with `TryAdd` where an app may override);
- validated options with `ValidateOnStart`;
- scoped `OrderService` with `TimeProvider`, used from a background service through `IServiceScopeFactory`;
- `[LoggerMessage]` logging with single-line console output configured in `appsettings.json`;
- metrics with `IMeterFactory` and a health check;
- graceful completion: the worker stops the app when the queue is drained (a "run once" mode for the demo).

```xml
<!-- file: OrdersApp/OrdersWorker.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Worker">

  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <RootNamespace>Orders</RootNamespace>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.Extensions.Hosting" Version="11.0.0" />
    <PackageReference Include="Microsoft.Extensions.Options.DataAnnotations" Version="11.0.0" />
    <PackageReference Include="Microsoft.Extensions.Diagnostics.HealthChecks" Version="11.0.0" />
  </ItemGroup>

</Project>
```

```json
// file: OrdersApp/appsettings.json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.Hosting.Lifetime": "Warning"
    },
    "Console": {
      "FormatterName": "simple",
      "FormatterOptions": { "SingleLine": true }
    }
  },
  "Orders": {
    "MaxItemsPerOrder": 10,
    "ManualReviewThreshold": 500,
    "Currency": "EUR"
  }
}
```

The domain types follow the README's running example:

```csharp
// file: OrdersApp/Domain.cs
namespace Orders;

public enum OrderStatus { New, Paid, Shipped, Cancelled }

public record OrderItemRequest(string Sku, int Quantity, decimal UnitPrice);
public record CreateOrderRequest(Guid CustomerId, List<OrderItemRequest> Items);
public record OrderResponse(Guid Id, int Number, Guid CustomerId, OrderStatus Status, decimal Total, DateTimeOffset CreatedAt);
public record OrderPlaced(Guid OrderId, int Number, decimal Total);

public record OrderItem(string Sku, int Quantity, decimal UnitPrice)
{
    public decimal LineTotal => Quantity * UnitPrice;
}

public class Order
{
    public Guid Id { get; } = Guid.CreateVersion7();
    public int Number { get; set; }                      // assigned by the repository
    public Guid CustomerId { get; private init; }
    public OrderStatus Status { get; private set; } = OrderStatus.New;
    public DateTimeOffset CreatedAt { get; private init; }
    public List<OrderItem> Items { get; } = [];
    public decimal Total => Items.Sum(i => i.LineTotal);

    public static Order Create(CreateOrderRequest request, DateTimeOffset now)
    {
        var order = new Order { CustomerId = request.CustomerId, CreatedAt = now };
        order.Items.AddRange(request.Items.Select(i => new OrderItem(i.Sku, i.Quantity, i.UnitPrice)));
        return order;
    }

    public void MarkPaid() => Status = Status == OrderStatus.New
        ? OrderStatus.Paid
        : throw new InvalidOperationException($"Order {Number} is {Status}, cannot be paid.");

    public void Cancel() => Status = OrderStatus.Cancelled;

    public OrderResponse ToResponse() => new(Id, Number, CustomerId, Status, Total, CreatedAt);
}
```

Options, logging, metrics and the health check:

```csharp
// file: OrdersApp/Infrastructure.cs
using System.ComponentModel.DataAnnotations;
using System.Diagnostics.Metrics;
using System.Threading.Channels;
using Microsoft.Extensions.Diagnostics.HealthChecks;

namespace Orders;

public class OrdersOptions
{
    public const string SectionName = "Orders";
    [Range(1, 100)] public int MaxItemsPerOrder { get; set; } = 10;
    [Range(0, 1_000_000)] public decimal ManualReviewThreshold { get; set; } = 1000;
    [Required, StringLength(3, MinimumLength = 3)] public string Currency { get; set; } = "EUR";
}

static partial class Log
{
    [LoggerMessage(1, LogLevel.Information, "Order {Number} placed: {Items} items, total {Total} {Currency}")]
    public static partial void OrderPlaced(this ILogger logger, int number, int items, decimal total, string currency);

    [LoggerMessage(2, LogLevel.Information, "Order {Number} paid")]
    public static partial void OrderPaid(this ILogger logger, int number);

    [LoggerMessage(3, LogLevel.Warning, "Order {Number} cancelled: total {Total} needs manual review")]
    public static partial void OrderNeedsReview(this ILogger logger, int number, decimal total);

    [LoggerMessage(4, LogLevel.Warning, "Order rejected: {Reason}")]
    public static partial void OrderRejected(this ILogger logger, string reason);

    [LoggerMessage(5, LogLevel.Information, "Queue drained. Paid: {Paid}, cancelled: {Cancelled}, health: {Health}")]
    public static partial void Summary(this ILogger logger, int paid, int cancelled, HealthStatus health);
}

public sealed class OrdersMetrics
{
    public const string MeterName = "Orders";
    readonly Counter<long> placed;
    readonly Counter<long> paid;

    public OrdersMetrics(IMeterFactory factory)
    {
        var meter = factory.Create(MeterName);
        placed = meter.CreateCounter<long>("orders.placed", "{order}");
        paid = meter.CreateCounter<long>("orders.paid", "{order}");
    }

    public void Placed() => placed.Add(1);
    public void Paid() => paid.Add(1);
}

// The in-process event queue between OrderService and PaymentWorker.
public sealed class OrderEvents
{
    readonly Channel<OrderPlaced> channel = Channel.CreateBounded<OrderPlaced>(100);
    public ChannelReader<OrderPlaced> Reader => channel.Reader;
    public ValueTask PublishAsync(OrderPlaced e, CancellationToken ct) => channel.Writer.WriteAsync(e, ct);
    public void Complete() => channel.Writer.TryComplete();
    public int Backlog => channel.Reader.Count;
}

public sealed class QueueHealthCheck(OrderEvents events) : IHealthCheck
{
    public Task<HealthCheckResult> CheckHealthAsync(HealthCheckContext context, CancellationToken ct = default) =>
        Task.FromResult(events.Backlog < 80
            ? HealthCheckResult.Healthy($"{events.Backlog} events waiting")
            : HealthCheckResult.Degraded($"{events.Backlog} events waiting"));
}
```

The application service and its repository:

```csharp
// file: OrdersApp/OrderService.cs
using System.Collections.Concurrent;
using Microsoft.Extensions.Options;

namespace Orders;

public interface IOrderRepository
{
    Task AddAsync(Order order, CancellationToken ct);
    Task<Order?> FindAsync(Guid id, CancellationToken ct);
    Task<IReadOnlyList<Order>> ListAsync(CancellationToken ct);
}

// Singleton: thread-safe in-memory storage. Guide 08 replaces it with EF Core.
public sealed class InMemoryOrderRepository : IOrderRepository
{
    readonly ConcurrentDictionary<Guid, Order> orders = new();
    int lastNumber;

    public Task AddAsync(Order order, CancellationToken ct)
    {
        order.Number = Interlocked.Increment(ref lastNumber);
        orders[order.Id] = order;
        return Task.CompletedTask;
    }

    public Task<Order?> FindAsync(Guid id, CancellationToken ct) => Task.FromResult(orders.GetValueOrDefault(id));

    public Task<IReadOnlyList<Order>> ListAsync(CancellationToken ct) =>
        Task.FromResult<IReadOnlyList<Order>>(orders.Values.OrderBy(o => o.Number).ToList());
}

// Scoped: one instance per unit of work (per HTTP request in guide 07, per message here).
public sealed class OrderService(
    IOrderRepository repository,
    OrderEvents events,
    TimeProvider clock,
    IOptionsSnapshot<OrdersOptions> options,
    OrdersMetrics metrics,
    ILogger<OrderService> log)
{
    public async Task<OrderResponse?> PlaceAsync(CreateOrderRequest request, CancellationToken ct)
    {
        var o = options.Value;
        if (request.Items.Count == 0 || request.Items.Count > o.MaxItemsPerOrder)
        {
            log.OrderRejected($"{request.Items.Count} items (allowed: 1-{o.MaxItemsPerOrder})");
            return null;
        }

        var order = Order.Create(request, clock.GetUtcNow());
        await repository.AddAsync(order, ct);
        metrics.Placed();
        log.OrderPlaced(order.Number, order.Items.Count, order.Total, o.Currency);
        await events.PublishAsync(new OrderPlaced(order.Id, order.Number, order.Total), ct);
        return order.ToResponse();
    }

    public async Task<OrderStatus> ProcessPaymentAsync(Guid orderId, CancellationToken ct)
    {
        var order = await repository.FindAsync(orderId, ct)
                    ?? throw new InvalidOperationException($"Order {orderId} not found");
        if (order.Total > options.Value.ManualReviewThreshold)
        {
            order.Cancel();
            log.OrderNeedsReview(order.Number, order.Total);
        }
        else
        {
            order.MarkPaid();
            metrics.Paid();
            log.OrderPaid(order.Number);
        }
        return order.Status;
    }
}
```

The registration of the module, as a library would offer it:

```csharp
// file: OrdersApp/OrdersModule.cs
using Microsoft.Extensions.DependencyInjection.Extensions;

namespace Orders;

public static class OrdersModule
{
    public static IServiceCollection AddOrders(this IServiceCollection services)
    {
        services.AddOptions<OrdersOptions>()
            .BindConfiguration(OrdersOptions.SectionName)
            .ValidateDataAnnotations()
            .ValidateOnStart();

        services.TryAddSingleton(TimeProvider.System);                  // tests can register a fake first
        services.TryAddSingleton<IOrderRepository, InMemoryOrderRepository>();
        services.TryAddSingleton<OrderEvents>();
        services.TryAddSingleton<OrdersMetrics>();
        services.TryAddScoped<OrderService>();

        services.AddHealthChecks().AddCheck<QueueHealthCheck>("order-events");
        return services;
    }
}
```

The two hosted services: a seeder that simulates incoming orders (in guide 07 they come from HTTP), and the payment worker:

```csharp
// file: OrdersApp/Workers.cs
using Microsoft.Extensions.Diagnostics.HealthChecks;

namespace Orders;

// Simulates traffic at startup: places four orders, then signals "no more events".
public sealed class DemoTrafficSeeder(IServiceScopeFactory scopes, OrderEvents events) : IHostedService
{
    public async Task StartAsync(CancellationToken ct)
    {
        var customer = Guid.Parse("7d3f1c2e-0000-0000-0000-000000000001");
        CreateOrderRequest[] requests =
        [
            new(customer, [new("BOOK-1", 2, 15.00m), new("PEN-3", 5, 1.20m)]),
            new(customer, [new("LAPTOP-9", 1, 1299.00m)]),
            new(customer, []),
            new(customer, [new("MUG-2", 4, 7.50m)]),
        ];

        await using var scope = scopes.CreateAsyncScope();
        var service = scope.ServiceProvider.GetRequiredService<OrderService>();
        foreach (var request in requests)
            await service.PlaceAsync(request, ct);
        events.Complete();
    }

    public Task StopAsync(CancellationToken ct) => Task.CompletedTask;
}

public sealed class PaymentWorker(
    OrderEvents events,
    IServiceScopeFactory scopes,
    HealthCheckService health,
    IHostApplicationLifetime lifetime,
    ILogger<PaymentWorker> log) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        int paid = 0, cancelled = 0;
        await foreach (var e in events.Reader.ReadAllAsync(stoppingToken))
        {
            await using var scope = scopes.CreateAsyncScope();          // one scope per message
            var service = scope.ServiceProvider.GetRequiredService<OrderService>();
            var status = await service.ProcessPaymentAsync(e.OrderId, stoppingToken);
            if (status == OrderStatus.Paid) paid++; else cancelled++;
        }

        var report = await health.CheckHealthAsync(stoppingToken);
        log.Summary(paid, cancelled, report.Status);
        lifetime.StopApplication();                                     // demo: run once, then exit
    }
}
```

And the entry point:

```csharp
// file: OrdersApp/Program.cs
using Orders;

var builder = Host.CreateApplicationBuilder(args);

builder.Services.AddOrders();
builder.Services.AddHostedService<DemoTrafficSeeder>();   // registered first: starts first
builder.Services.AddHostedService<PaymentWorker>();
builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(25));

using var host = builder.Build();
await host.RunAsync();
```

```console
$ cd OrdersApp
$ dotnet build 2>&1 | grep -E "Warn|Error|error" | head -5
    0 Warning(s)
    0 Error(s)
$ dotnet run --no-build
info: Orders.OrderService[1] Order 1 placed: 2 items, total 36.00 EUR
info: Orders.OrderService[1] Order 2 placed: 1 items, total 1299.00 EUR
warn: Orders.OrderService[4] Order rejected: 0 items (allowed: 1-10)
info: Orders.OrderService[1] Order 3 placed: 1 items, total 30.00 EUR
info: Orders.OrderService[2] Order 1 paid
warn: Orders.OrderService[3] Order 2 cancelled: total 1299.00 needs manual review
info: Orders.OrderService[2] Order 3 paid
info: Orders.PaymentWorker[5] Queue drained. Paid: 2, cancelled: 1, health: Healthy
$ dotnet run --no-build -- --Orders:Currency=EURO > failed.txt 2>&1; echo "exit status: $?"
exit status: 134
$ grep -o "DataAnnotation validation failed.*'\." failed.txt | head -1
DataAnnotation validation failed for 'OrdersOptions' members: 'Currency' with the error: 'The field Currency must be a string with a minimum length of 3 and a maximum length of 3.'.
```

Reading the run:

- The seeder started first (registration order) and placed three valid orders; the empty one was rejected by the `MaxItemsPerOrder` rule.
- The `PaymentWorker` processed the events in a fresh scope each, so every message got its own `OrderService` (and, in guide 08, its own `DbContext`). The order above the review threshold was cancelled.
- When the queue was drained, the worker ran the health checks, logged a summary and stopped the app. The `Microsoft.Hosting.Lifetime` messages are hidden by the `Warning` level in `appsettings.json`.
- With an invalid currency, `ValidateOnStart` stopped the app before any order was processed; the exit status is non-zero (134: the unhandled exception aborted the process), so systemd or Kubernetes would see a failed start.

Where the pieces go next: [guide 05](05-testing.md) tests `OrderService` with a fake `TimeProvider` and `FakeLogger`; [guide 07](07-aspnet-core.md) exposes `OrderService` over HTTP; [guide 08](08-data-access-and-ef-core.md) replaces the in-memory repository with EF Core; [guide 09](09-distributed-systems-and-aspire.md) replaces the in-process channel with RabbitMQ and the transactional outbox; [guide 12](12-architecture-and-design.md) discusses how to structure the modules.

## 21. Java comparison: Spring ↔ .NET

For readers who know Spring and Spring Boot (see the sibling [Spring core and Boot guide](../java/05-spring-core-and-boot.md)):

| Spring / Java | .NET | Notes |
|---|---|---|
| `SpringApplication.run(...)` | `Host.CreateApplicationBuilder(args)` … `Build().Run()` | the host owns DI, config, logging, lifetime |
| `ApplicationContext` / `BeanFactory` | `IServiceProvider` | resolve with `GetRequiredService<T>()` |
| `@Component`, `@Service`, `@Repository` + component scanning | explicit `services.AddScoped<T>()`; Scrutor `Scan` if you really want conventions | no annotations, no scanning by default |
| `@Bean` method in a `@Configuration` class | factory registration `AddSingleton(sp => ...)`, or an `AddXyz()` extension method | |
| `@Autowired` constructor injection | constructor (primary constructor) parameters | field/setter injection not supported |
| `@Qualifier("x")` | keyed services, `[FromKeyedServices("x")]` | |
| `List<Foo>` injection of all beans | `IEnumerable<IFoo>` | |
| `@Primary` | the **last** registration wins for single injection | |
| `@ConditionalOnMissingBean` | `TryAdd*` | |
| scope `singleton` / `prototype` / `request` | `Singleton` / `Transient` / `Scoped` | |
| scoped proxy | `IServiceScopeFactory`, create a scope explicitly | |
| `@PostConstruct`, `SmartLifecycle`, `ApplicationRunner` | `IHostedService.StartAsync`, `IHostedLifecycleService`, `BackgroundService` | |
| `@PreDestroy`, `DisposableBean` | `IDisposable` / `IAsyncDisposable`, `StopAsync` | |
| `@Scheduled(fixedRate = ...)` | `BackgroundService` + `PeriodicTimer`; Quartz.NET/Hangfire for cron ([guide 09](09-distributed-systems-and-aspire.md)) | |
| `application.yml`, `application-{profile}.yml` | `appsettings.json`, `appsettings.{Environment}.json` | |
| `spring.profiles.active` | `DOTNET_ENVIRONMENT` / `ASPNETCORE_ENVIRONMENT` | one environment, not a list |
| relaxed binding `ORDERS_MAXITEMS` | `Orders__MaxItems` | `__` = `:` |
| `@Value("${orders.max-items}")` | `config.GetValue<int>("Orders:MaxItems")` | used rarely; prefer options |
| `@ConfigurationProperties(prefix = "orders")` | options class + `AddOptions<T>().BindConfiguration("Orders")` | |
| `@Validated` + Bean Validation | `ValidateDataAnnotations()` + `ValidateOnStart()` | |
| `@RefreshScope` (Spring Cloud) | `IOptionsMonitor<T>` / `IOptionsSnapshot<T>` | |
| Spring Cloud Config / Vault | configuration providers (Azure App Configuration, Key Vault, ...) | |
| SLF4J `Logger`, Logback/Log4j2 | `ILogger<T>`, providers; Serilog | |
| `logging.level.com.acme=DEBUG` | `"Logging": { "LogLevel": { "Acme": "Debug" } }` | |
| MDC | `ILogger.BeginScope` | flows across `await` |
| Actuator `/actuator/health` | health checks + `MapHealthChecks` | |
| Micrometer `MeterRegistry` | `System.Diagnostics.Metrics` (`IMeterFactory`) | |
| Micrometer Tracing / OTel Java agent | `ActivitySource` + OpenTelemetry .NET SDK | no agent needed; instrumentation is in-process |

The biggest mindset change: in .NET, **everything is explicit and in code**. There is no auto-configuration that activates because a JAR is on the classpath; a library offers an `AddXyz()` extension method and you call it. This makes startup fast and predictable, and it means `Program.cs` is the place to read to understand an app.

## 22. Legacy you will still see

**`Host.CreateDefaultBuilder` with callbacks (.NET Core 3.0 to .NET 6).** Before `HostApplicationBuilder`, the Generic Host was configured through nested callbacks. It still works and has the same defaults:

```csharp
// file: legacy/callbacks.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

using IHost host = Host.CreateDefaultBuilder(args)
    .ConfigureAppConfiguration((context, config) =>
        config.AddInMemoryCollection(new Dictionary<string, string?> { ["Greeting"] = "hello from 2019" }))
    .ConfigureLogging(logging => logging.ClearProviders())
    .ConfigureServices((context, services) =>
        services.AddSingleton(new Greeter(context.Configuration["Greeting"]!)))
    .Build();

Console.WriteLine(host.Services.GetRequiredService<Greeter>().Text);

record Greeter(string Text);
```

```console
$ dotnet run legacy/callbacks.cs
hello from 2019
```

Translate it to the modern style by moving each callback body to the matching builder property: `ConfigureServices` → `builder.Services`, `ConfigureAppConfiguration` → `builder.Configuration`, `ConfigureLogging` → `builder.Logging`, `UseServiceProviderFactory` → `builder.ConfigureContainer(...)`.

**`Startup.cs` with `ConfigureServices` and `Configure` (ASP.NET Core 2.x to 5).** Web apps had a `Startup` class used by `webBuilder.UseStartup<Startup>()`. `ConfigureServices(IServiceCollection)` is today's `builder.Services` section of `Program.cs`, and `Configure(IApplicationBuilder, IWebHostEnvironment)` is today's middleware section after `builder.Build()`. See [guide 07](07-aspnet-core.md).

**`WebHost.CreateDefaultBuilder` and `IWebHostBuilder` (ASP.NET Core 1.x/2.x).** The web-only host that predates the Generic Host. Obsolete; replaced by `WebApplication.CreateBuilder`.

**`IHostingEnvironment` and `IApplicationLifetime`.** Obsolete names of `IHostEnvironment`/`IWebHostEnvironment` and `IHostApplicationLifetime`.

**`ILoggerFactory.AddConsole(...)` in `Configure`.** Logging configured on the factory at run time, before .NET Core 2.0's `ConfigureLogging`. Use `builder.Logging`.

**`ConfigurationManager.AppSettings["key"]` and `web.config`/`app.config` (.NET Framework).** The `System.Configuration` world: XML, no layering, no environment variables, no reload into typed objects. `Microsoft.Extensions.Configuration` replaces it; the `Microsoft.Extensions.Configuration.Xml` provider can read old XML files during a migration. Note the name clash: the modern `Microsoft.Extensions.Configuration.ConfigurationManager` (the type behind `builder.Configuration`) is unrelated to the old static `System.Configuration.ConfigurationManager`.

**`IOptions<T>` everywhere with `.Value` read on every call.** Older code often stores `IOptions<T>` and reads `.Value` repeatedly; harmless but noisy. Read `.Value` once in the constructor, or use `IOptionsMonitor<T>.CurrentValue` if you need reloads.

**Service locator via a static `ServiceLocator.Current` or `IServiceProvider` passed everywhere.** A pattern from older frameworks (and from bad migrations). Replace with constructor injection.

**`LoggerMessage.Define`.** The pre-.NET 6 way to write high-performance log methods by hand. Replace with `[LoggerMessage]`.

**`BackgroundService` that does work before its first `await`, expecting it to block startup.** Worked in .NET 9 and earlier; since .NET 10 that code runs in the background ([section 2](#2-hosted-services-and-the-application-lifetime)).

**Exit code 0 after a crashed `BackgroundService`.** Up to .NET 10, `RunAsync` completed normally after a `StopHost` failure. Scripts and health monitors that relied on it see a different result on .NET 11.

## 23. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Singleton depends on a scoped service (captive dependency) | `DbContext` shared by all requests: "A second operation was started on this context", stale data; crashes only in Development | Fix the lifetimes; inject `IServiceScopeFactory`; validate scopes in all environments and in CI |
| Resolving scoped services from the root provider | "Cannot resolve scoped service ... from root provider" (Development), or a scoped object that lives forever (Production) | Create a scope: `await using var scope = factory.CreateAsyncScope()` |
| Transient `IDisposable` resolved from the root in a loop | Memory grows; objects never disposed until shutdown | Resolve inside a scope, or make the service singleton/scoped |
| Registering a second hosted service of the same class with `AddHostedService(factory)` | Only the first instance runs | `AddSingleton<IHostedService>(...)`, or one class per service |
| Blocking or slow code in `StartAsync` | App (and Kestrel) starts late; health probes time out | Move long work to `BackgroundService.ExecuteAsync`; use a startup probe |
| Code before the first `await` in `ExecuteAsync` expected to run during startup | Works on .NET 9, not on .NET 10+ (runs in the background) | Use `StartAsync`/`StartingAsync` for startup work |
| Unhandled exception in a `BackgroundService` | Host stops; since .NET 11 `RunAsync` throws and the exit status is non-zero | Catch per item; let only fatal errors escape; keep `StopHost` |
| Ignoring `stoppingToken` | Shutdown always takes the full `ShutdownTimeout`, then work is cut off | Pass the token to every await; check it in loops |
| `ShutdownTimeout` longer than the platform's grace period | Process killed by `SIGKILL` mid-cleanup | Keep `ShutdownTimeout` below `terminationGracePeriodSeconds`/`TimeoutStopSec` |
| Running a signal demo through `dotnet run` | `SIGTERM` does not reach the app's shutdown logic | Run the built executable (`dotnet build -o out`, then `./out/app`) |
| Environment variable with `:` or `.` in the name | Variable ignored | Use `__` for `:`: `Orders__MaxItems` |
| Lower-case environment name on Linux | `appsettings.Test.json` not loaded for `DOTNET_ENVIRONMENT=test` | Use the exact case of the file name |
| Typo in a configuration key | Value silently stays at its default | Options validation with `ValidateOnStart`; `ErrorOnUnknownConfiguration` |
| List property with a default value | Configured items appended to the defaults | Initialize empty, or use an array |
| `IOptions<T>` expected to reload | Old values after editing `appsettings.json` | `IOptionsMonitor<T>` (singletons) or `IOptionsSnapshot<T>` (scoped) |
| `IOptionsSnapshot<T>` injected into a singleton | Scope validation error, or a snapshot frozen forever | Use `IOptionsMonitor<T>` |
| No `ValidateOnStart()` | Invalid configuration found hours later on first use | Always add `ValidateOnStart()` |
| Async options validator registered only as `IAsyncValidateOptions<T>` | Validator never runs | Register it as `IValidateOptions<T>` |
| String interpolation in log calls | No structured properties, high allocation, CA2254 warning | Message templates with named placeholders; `[LoggerMessage]` |
| Arguments in the wrong order for the template | Values swapped silently (`{OrderId}` shows the total) | Match positions; prefer `[LoggerMessage]` (checked at compile time) |
| Exception passed as a template argument | Stack trace lost in structured sinks | `LogError(ex, "...")` |
| High-cardinality metric tags (order id, user id) | Exploding memory and cost in the metrics backend | Low-cardinality tags only; put ids in traces/logs |
| Forgetting `AddSource`/`AddMeter` in OpenTelemetry | Custom spans and metrics never exported | Register every `ActivitySource` and `Meter` name |
| Using `activity.SetTag` without `?.` | `NullReferenceException` when tracing is off | `activity?.SetTag(...)` |
| Database check in the liveness probe | Database outage restarts every instance | Dependencies only in readiness |
| File-based app named like a package (`serilog.cs`) | `NU1108: Cycle detected` | Name the file differently |
| `systemd` unit without `WorkingDirectory` | `appsettings.json` not found, defaults used | Set `WorkingDirectory=` or the content root in code |

## 24. Cheat sheet

```csharp
// ---------- Host ----------
var builder = Host.CreateApplicationBuilder(args);       // web: WebApplication.CreateBuilder(args)
builder.Services / builder.Configuration / builder.Logging / builder.Environment / builder.Metrics
using var host = builder.Build();
await host.RunAsync();                                    // Start + wait for Ctrl+C/SIGTERM + Stop + Dispose

builder.Services.Configure<HostOptions>(o =>
{
    o.ShutdownTimeout = TimeSpan.FromSeconds(25);         // default 30 s
    o.BackgroundServiceExceptionBehavior = BackgroundServiceExceptionBehavior.StopHost; // default
    o.ServicesStartConcurrently = true;
});
builder.Services.Configure<ConsoleLifetimeOptions>(o => o.SuppressStatusMessages = true);

// ---------- Hosted services ----------
builder.Services.AddHostedService<MyWorker>();            // class MyWorker : BackgroundService
protected override async Task ExecuteAsync(CancellationToken stoppingToken) { ... }
IHostApplicationLifetime.StopApplication() / ApplicationStarted / ApplicationStopping / ApplicationStopped
IHostedLifecycleService: StartingAsync, StartAsync, StartedAsync, StoppingAsync, StopAsync, StoppedAsync

// ---------- DI ----------
services.AddSingleton<IFoo, Foo>();  services.AddScoped<Bar>();  services.AddTransient<Baz>();
services.AddSingleton(instance);     services.AddScoped<IFoo>(sp => new Foo(sp.GetRequiredService<Dep>()));
services.AddSingleton(typeof(IRepo<>), typeof(Repo<>));          // open generic
services.TryAddScoped<IFoo, Foo>();  services.TryAddEnumerable(ServiceDescriptor.Singleton<IX, X1>());
services.Replace(ServiceDescriptor.Scoped<IFoo, FakeFoo>());     services.RemoveAll<IFoo>();
services.AddKeyedSingleton<ICache, RedisCache>("redis");   // inject: [FromKeyedServices("redis")] ICache c
IEnumerable<IFoo>                                          // all registrations; IFoo = the last one
await using var scope = scopeFactory.CreateAsyncScope();   // scope per unit of work
ActivatorUtilities.CreateInstance<T>(sp, extraArgs);
new ServiceProviderOptions { ValidateScopes = true, ValidateOnBuild = true }

// ---------- Configuration ----------
config["Orders:MaxItems"]; config.GetValue("Orders:MaxItems", 10); config.GetSection("Orders").Get<T>();
config.GetConnectionString("orders");                      // ConnectionStrings:orders
// precedence (low -> high): appsettings.json, appsettings.{Env}.json, {app}.settings(.{Env}).json,
//                           user secrets (Development), environment variables (A__B), command line (--A:B=v)
builder.Configuration.AddJsonFile("x.json", optional: true, reloadOnChange: true);
((IConfigurationRoot)config).GetDebugView();
dotnet user-secrets set "Key" "value" [--file app.cs]

// ---------- Options ----------
services.AddOptions<MyOptions>().BindConfiguration("My").ValidateDataAnnotations().ValidateOnStart();
services.AddOptions<MyOptions>().Validate(o => o.X > 0, "X must be positive");
services.AddOptions<MyOptions>().Validate<MyOptionsValidator>();   // .NET 11
services.Configure<MyOptions>("name", section);                    // named
services.PostConfigure<MyOptions>(o => ...);
IOptions<T>.Value (singleton, no reload) | IOptionsSnapshot<T> (scoped) | IOptionsMonitor<T>.CurrentValue / Get(name) / OnChange
[OptionsValidator] public partial class V : IValidateOptions<MyOptions>;   // source-generated
[ValidateObjectMembers] / [ValidateEnumeratedItems] for nested objects and lists

// ---------- Environments ----------
DOTNET_ENVIRONMENT / ASPNETCORE_ENVIRONMENT / --environment X; default Production
env.IsDevelopment() / IsStaging() / IsProduction() / IsEnvironment("Test")

// ---------- Logging ----------
log.LogInformation("Order {OrderId} placed", id);          // never $"..."
log.LogError(ex, "Payment for {OrderId} failed", id);
using (log.BeginScope("Order {OrderId}", id)) { ... }
[LoggerMessage(1, LogLevel.Information, "Order {OrderId} placed")]
static partial void OrderPlaced(this ILogger logger, int orderId);
"Logging": { "LogLevel": { "Default": "Information", "Microsoft.AspNetCore": "Warning" },
             "Console": { "FormatterName": "json" } }
builder.Logging.AddJsonConsole() / AddSimpleConsole(o => o.SingleLine = true) / AddSystemdConsole()

// ---------- Health, metrics, tracing, OpenTelemetry ----------
services.AddHealthChecks().AddCheck<DbCheck>("db", tags: ["ready"]);
app.MapHealthChecks("/health/ready", new() { Predicate = c => c.Tags.Contains("ready") });
var meter = meterFactory.Create("Orders"); meter.CreateCounter<long>("orders.placed").Add(1, tag);
var source = new ActivitySource("Orders"); using var a = source.StartActivity("PlaceOrder"); a?.SetTag("order.id", 42);
services.AddOpenTelemetry().ConfigureResource(r => r.AddService("orders"))
    .WithTracing(t => t.AddSource("Orders")).WithMetrics(m => m.AddMeter("Orders")).WithLogging()
    .UseOtlpExporter();

// ---------- Services ----------
services.AddSystemd();         // Microsoft.Extensions.Hosting.Systemd
services.AddWindowsService();  // Microsoft.Extensions.Hosting.WindowsServices
```

## 25. Official references

- Generic Host: https://learn.microsoft.com/dotnet/core/extensions/generic-host
- Worker services: https://learn.microsoft.com/dotnet/core/extensions/workers
- Dependency injection: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection and guidelines: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-guidelines
- Keyed services: https://learn.microsoft.com/dotnet/core/extensions/dependency-injection#keyed-services
- Configuration: https://learn.microsoft.com/dotnet/core/extensions/configuration and providers: https://learn.microsoft.com/dotnet/core/extensions/configuration-providers
- Configuration binding source generator: https://learn.microsoft.com/dotnet/core/extensions/configuration-generator
- Options pattern: https://learn.microsoft.com/dotnet/core/extensions/options
- Options validation source generator: https://learn.microsoft.com/dotnet/core/extensions/options-validation-generator
- User secrets: https://learn.microsoft.com/aspnet/core/security/app-secrets
- Logging: https://learn.microsoft.com/dotnet/core/extensions/logging, console formatters: https://learn.microsoft.com/dotnet/core/extensions/console-log-formatter
- Logging source generator: https://learn.microsoft.com/dotnet/core/extensions/logger-message-generator
- Data redaction: https://learn.microsoft.com/dotnet/core/extensions/data-redaction
- Health checks: https://learn.microsoft.com/aspnet/core/host-and-deploy/health-checks
- Metrics: https://learn.microsoft.com/dotnet/core/diagnostics/metrics-instrumentation
- Distributed tracing: https://learn.microsoft.com/dotnet/core/diagnostics/distributed-tracing-instrumentation-walkthroughs
- OpenTelemetry in .NET: https://learn.microsoft.com/dotnet/core/diagnostics/observability-with-otel and https://opentelemetry.io/docs/languages/dotnet/
- systemd and Windows services: https://learn.microsoft.com/dotnet/core/extensions/windows-service and https://learn.microsoft.com/aspnet/core/host-and-deploy/linux-nginx
- Breaking changes: .NET 10 `BackgroundService.ExecuteAsync` https://learn.microsoft.com/dotnet/core/compatibility/extensions/10.0/backgroundservice-executeasync-task; .NET 11 `RunAsync` throws https://learn.microsoft.com/dotnet/core/compatibility/extensions/11/ihost-runasync-stopasync-throw-backgroundservice-failure
- What's new in .NET 11 libraries: https://learn.microsoft.com/dotnet/core/whats-new/dotnet-11/libraries
- Serilog: https://serilog.net and https://github.com/serilog/serilog-extensions-hosting
- Scrutor: https://github.com/khellang/Scrutor; Autofac: https://autofac.readthedocs.io
