# Testing in .NET: xUnit v3, MSTest, NUnit, Test Doubles, Integration Tests and Beyond

This guide covers automated testing of .NET code: the three test frameworks (xUnit v3 as the main one, MSTest and NUnit side by side), the two test platforms behind `dotnet test` (VSTest and Microsoft.Testing.Platform), assertions, test doubles with NSubstitute, Moq and FakeItEasy, fakes for time, logging and HTTP, test data, integration tests of an ASP.NET Core API with `WebApplicationFactory`, database tests with Testcontainers and Respawn, snapshot tests with Verify, property-based and mutation testing, code coverage, and how to keep a test suite fast and reliable.

Versions are a snapshot as of December 2026: **.NET 11 SDK (11.0.100)**, C# 15, and current package versions from nuget.org (pinned in every project file). **Every example with a `// file:` header was built and run**, and the `console` blocks show the real output; the database examples ran against a real PostgreSQL container started by Testcontainers on Docker 29. Where output changes from run to run (durations, paths), the guide marks it.

All examples test one small **orders service** (the running example of this series): `Order`, `OrderItem`, `OrderStatus`, `OrderService`, `IOrderRepository`, request/response records and an HTTP API. Building and project files are covered in [guide 04](04-tooling-build-and-deploy.md); dependency injection and `TimeProvider` in [guide 06](06-hosting-di-config-logging.md); the API itself in [guide 07](07-aspnet-core.md); EF Core in [guide 08](08-data-access-and-ef-core.md); benchmarking in depth in [guide 10](10-performance-and-low-level.md).

Coming from Java: xUnit ≈ JUnit 5 (with constructor-per-test semantics), Shouldly/AwesomeAssertions ≈ AssertJ, NSubstitute/Moq ≈ Mockito, Testcontainers is the same project, `WebApplicationFactory` ≈ `@SpringBootTest` with `MockMvc`/`WebTestClient`, Verify ≈ ApprovalTests, Stryker.NET ≈ PIT. Section [27](#27-coming-from-java-junit-assertj-mockito-and-friends) has the full mapping.

## Table of Contents

1. [The landscape: frameworks, platforms and runners](#1-the-landscape-frameworks-platforms-and-runners)
2. [The system under test: the orders service](#2-the-system-under-test-the-orders-service)
3. [Setting up an xUnit v3 test project](#3-setting-up-an-xunit-v3-test-project)
4. [Running tests: dotnet test, filters and reports](#4-running-tests-dotnet-test-filters-and-reports)
5. [xUnit v3: facts, theories and data](#5-xunit-v3-facts-theories-and-data)
6. [xUnit v3: lifecycle, fixtures and shared context](#6-xunit-v3-lifecycle-fixtures-and-shared-context)
7. [xUnit v3: output, TestContext, cancellation, skipping and parallelism](#7-xunit-v3-output-testcontext-cancellation-skipping-and-parallelism)
8. [MSTest 4 and NUnit side by side](#8-mstest-4-and-nunit-side-by-side)
9. [Microsoft.Testing.Platform vs VSTest](#9-microsofttestingplatform-vs-vstest)
10. [Assertions: built-in, Shouldly, AwesomeAssertions and FluentAssertions](#10-assertions-built-in-shouldly-awesomeassertions-and-fluentassertions)
11. [Test doubles: dummies, stubs, fakes, spies and mocks](#11-test-doubles-dummies-stubs-fakes-spies-and-mocks)
12. [Mocking with NSubstitute](#12-mocking-with-nsubstitute)
13. [Moq and FakeItEasy](#13-moq-and-fakeiteasy)
14. [Testing time with FakeTimeProvider](#14-testing-time-with-faketimeprovider)
15. [Testing logging with FakeLogger](#15-testing-logging-with-fakelogger)
16. [Testing HTTP clients with a fake HttpMessageHandler](#16-testing-http-clients-with-a-fake-httpmessagehandler)
17. [Test data: builders, AutoFixture and Bogus](#17-test-data-builders-autofixture-and-bogus)
18. [Integration tests with WebApplicationFactory](#18-integration-tests-with-webapplicationfactory)
19. [Database tests with Testcontainers and Respawn](#19-database-tests-with-testcontainers-and-respawn)
20. [Snapshot testing with Verify](#20-snapshot-testing-with-verify)
21. [Property-based testing](#21-property-based-testing)
22. [Mutation testing with Stryker.NET](#22-mutation-testing-with-strykernet)
23. [Code coverage](#23-code-coverage)
24. [Benchmarks and architecture tests](#24-benchmarks-and-architecture-tests)
25. [Flaky tests and how to avoid them](#25-flaky-tests-and-how-to-avoid-them)
26. [Organizing a test suite](#26-organizing-a-test-suite)
27. [Coming from Java: JUnit, AssertJ, Mockito and friends](#27-coming-from-java-junit-assertj-mockito-and-friends)
28. [Legacy you will still see](#28-legacy-you-will-still-see)
29. [Best practices](#29-best-practices)
30. [Common pitfalls](#30-common-pitfalls)
31. [Cheat sheet](#31-cheat-sheet)
32. [Official references](#32-official-references)

---

## 1. The landscape: frameworks, platforms and runners

Three layers are involved when you run a test, and they are often confused:

| Layer | What it does | Options |
|---|---|---|
| **Test framework** | The attributes and APIs you write tests with (`[Fact]`, `[TestMethod]`, `[Test]`, assertions, fixtures) | **xUnit v3** (`xunit.v3` package), **MSTest 4**, **NUnit 4/5**, TUnit (newer, source-generated) |
| **Test platform** | The protocol and host that discovers and runs tests, and talks to IDEs and `dotnet test` | **VSTest** (the classic, since 2016) and **Microsoft.Testing.Platform** ("MTP", since 2024) |
| **Runner / UI** | What you press or type | `dotnet test`, running the test project directly (`dotnet run`, or the `.exe`), Visual Studio Test Explorer, VS Code C# Dev Kit, Rider |

Which framework? All three are mature, free and supported by every IDE.

| | xUnit v3 | MSTest 4 | NUnit 4/5 |
|---|---|---|---|
| Philosophy | Minimal: a new class instance per test, constructor = setup, `IDisposable` = teardown, no `[SetUp]` | Microsoft's own; attributes for everything; good Visual Studio integration | The oldest (JUnit port); rich constraint model `Assert.That(x, Is.EqualTo(y))` |
| Used by | Most of the .NET open-source ecosystem, ASP.NET Core and runtime repos | Many enterprise code bases, Microsoft samples | Long-lived code bases, teams coming from JUnit 4 |
| Parallelism by default | Yes, between test classes ("collections") | No (opt in) | No (opt in) |
| Test project | An executable (`OutputType=Exe`) | An executable with MTP | Library (VSTest) or executable (MTP) |

This guide uses **xUnit v3** for most examples, and section [8](#8-mstest-4-and-nunit-side-by-side) shows the same tests in MSTest and NUnit.

> **Versions you will meet.** The xUnit v3 packages are named `xunit.v3` and, confusingly, have package versions `1.x`, `2.x`, `3.x` and now **`4.0.4`** — all of them are "xUnit v3" (the framework generation), unlike the old `xunit` 2.x package (xUnit v2). NUnit's current version is **5.0** (September 2026); NUnit 4.x (last: 4.6.1) is still widespread. MSTest is at **4.5.3**.

## 2. The system under test: the orders service

All the tests in this guide exercise the same small code base. It lives in a repository with this layout:

```text
testing/
├── global.json                    selects Microsoft.Testing.Platform for dotnet test (section 9)
├── Directory.Build.props          shared properties
├── Directory.Packages.props       all package versions (Central Package Management)
├── Orders.slnx
├── src/
│   ├── Orders/                    domain + application service (class library)
│   └── Orders.Api/                minimal API over the service
└── tests/
    ├── Orders.Tests/              xUnit v3 unit tests
    ├── Orders.MSTest/             the same style of tests in MSTest
    ├── Orders.NUnit/              ... and in NUnit
    ├── Orders.Api.Tests/          WebApplicationFactory integration tests
    └── Orders.Db.Tests/           Testcontainers + PostgreSQL
```

Shared build settings ([guide 04](04-tooling-build-and-deploy.md) explains these files):

```xml
<!-- file: testing/Directory.Build.props -->
<Project>
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <IsTestProject Condition="$(MSBuildProjectDirectory.Contains('tests'))">true</IsTestProject>
  </PropertyGroup>
  <PropertyGroup Condition="'$(IsTestProject)' == 'true'">
    <IsPackable>false</IsPackable>
    <OutputType>Exe</OutputType>
  </PropertyGroup>
</Project>
```

```xml
<!-- file: testing/Directory.Packages.props -->
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>
  <ItemGroup>
    <!-- test frameworks -->
    <PackageVersion Include="xunit.v3" Version="4.0.4" />
    <PackageVersion Include="xunit.v3.mtp-v2" Version="4.0.4" />
    <PackageVersion Include="MSTest" Version="4.5.3" />
    <PackageVersion Include="NUnit" Version="5.0.0" />
    <PackageVersion Include="NUnit3TestAdapter" Version="6.4.0" />
    <PackageVersion Include="NUnit.Analyzers" Version="4.15.0" />
    <!-- assertions, doubles, data -->
    <PackageVersion Include="Shouldly" Version="4.3.0" />
    <PackageVersion Include="AwesomeAssertions" Version="9.6.0" />
    <PackageVersion Include="NSubstitute" Version="6.2.0" />
    <PackageVersion Include="NSubstitute.Analyzers.CSharp" Version="1.0.17" />
    <PackageVersion Include="Moq" Version="4.21.0" />
    <PackageVersion Include="FakeItEasy" Version="9.0.1" />
    <PackageVersion Include="AutoFixture" Version="4.18.1" />
    <PackageVersion Include="AutoFixture.Xunit3" Version="4.19.0" />
    <PackageVersion Include="Bogus" Version="35.6.5" />
    <PackageVersion Include="Verify.XunitV3" Version="33.9.0" />
    <PackageVersion Include="FsCheck.Xunit.v3" Version="3.6.0" />
    <PackageVersion Include="CsCheck" Version="5.0.2" />
    <!-- Microsoft.Extensions test helpers and ASP.NET Core -->
    <PackageVersion Include="Microsoft.Extensions.TimeProvider.Testing" Version="11.0.1" />
    <PackageVersion Include="Microsoft.Extensions.Diagnostics.Testing" Version="11.0.1" />
    <PackageVersion Include="Microsoft.AspNetCore.Mvc.Testing" Version="11.0.0" />
    <!-- data access -->
    <PackageVersion Include="Microsoft.EntityFrameworkCore" Version="11.0.0" />
    <PackageVersion Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="11.0.0" />
    <PackageVersion Include="Testcontainers.PostgreSql" Version="4.17.0" />
    <PackageVersion Include="Respawn" Version="7.0.0" />
    <!-- platform extensions -->
    <PackageVersion Include="Microsoft.Testing.Extensions.CodeCoverage" Version="18.12.0" />
    <PackageVersion Include="Microsoft.Testing.Extensions.TrxReport" Version="2.5.3" />
  </ItemGroup>
</Project>
```

The domain library:

```xml
<!-- file: testing/src/Orders/Orders.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <InternalsVisibleTo Include="Orders.Tests" />
  </ItemGroup>
</Project>
```

The library uses `ILogger<T>` without referencing the `Microsoft.Extensions.Logging.Abstractions` package: in .NET 11 the abstractions assemblies of `Microsoft.Extensions.*` (logging, DI, options, configuration, hosting, caching) ship in the base shared framework, and a package reference produces warning **NU1510** ("will not be pruned... does not need to be referenced"), which our `TreatWarningsAsErrors` turns into an error. On .NET 10 you still need the package.

```csharp
// file: testing/src/Orders/Order.cs
namespace Orders;

public enum OrderStatus { New, Paid, Shipped, Cancelled }

public sealed record OrderItem(string Sku, int Quantity, decimal UnitPrice)
{
    public decimal Subtotal => Quantity * UnitPrice;
}

public sealed partial class Order   // partial: EF Core needs one more constructor (section 18)
{
    private readonly List<OrderItem> _items;

    private Order(Guid id, Guid customerId, IEnumerable<OrderItem> items, DateTimeOffset createdAt)
    {
        Id = id;
        CustomerId = customerId;
        _items = items.ToList();
        CreatedAt = createdAt;
    }

    public Guid Id { get; }
    public Guid CustomerId { get; }
    public IReadOnlyList<OrderItem> Items => _items;
    public OrderStatus Status { get; private set; } = OrderStatus.New;
    public DateTimeOffset CreatedAt { get; }
    public DateTimeOffset? PaidAt { get; private set; }
    public decimal Total => _items.Sum(i => i.Subtotal);

    public static Order Create(Guid customerId, IEnumerable<OrderItem> items, DateTimeOffset now)
    {
        var list = items.ToList();
        if (list.Count == 0) throw new ArgumentException("An order needs at least one item.", nameof(items));
        if (list.Any(i => i.Quantity <= 0)) throw new ArgumentOutOfRangeException(nameof(items), "Quantity must be positive.");
        if (list.Any(i => i.UnitPrice < 0)) throw new ArgumentOutOfRangeException(nameof(items), "Price cannot be negative.");
        return new Order(Guid.NewGuid(), customerId, list, now);
    }

    public void MarkPaid(DateTimeOffset when)
    {
        if (Status != OrderStatus.New)
            throw new InvalidOperationException($"Cannot pay an order in status {Status}.");
        Status = OrderStatus.Paid;
        PaidAt = when;
    }

    public void Ship()
    {
        if (Status != OrderStatus.Paid)
            throw new InvalidOperationException($"Cannot ship an order in status {Status}.");
        Status = OrderStatus.Shipped;
    }

    public void Cancel()
    {
        if (Status is OrderStatus.Shipped or OrderStatus.Cancelled)
            throw new InvalidOperationException($"Cannot cancel an order in status {Status}.");
        Status = OrderStatus.Cancelled;
    }
}
```

```csharp
// file: testing/src/Orders/Contracts.cs
namespace Orders;

public sealed record CreateOrderRequest(Guid CustomerId, List<OrderItemRequest> Items);
public sealed record OrderItemRequest(string Sku, int Quantity, decimal UnitPrice);
public sealed record OrderResponse(Guid Id, Guid CustomerId, OrderStatus Status, decimal Total, DateTimeOffset CreatedAt);
public sealed record OrderPlaced(Guid OrderId, Guid CustomerId, decimal Total);

public static class OrderMapping
{
    public static OrderResponse ToResponse(this Order o) => new(o.Id, o.CustomerId, o.Status, o.Total, o.CreatedAt);
}
```

```csharp
// file: testing/src/Orders/Ports.cs
namespace Orders;

public interface IOrderRepository
{
    Task AddAsync(Order order, CancellationToken ct);
    Task<Order?> FindAsync(Guid id, CancellationToken ct);
    Task<IReadOnlyList<Order>> FindByStatusAsync(OrderStatus status, CancellationToken ct);
    Task SaveChangesAsync(CancellationToken ct);
}

public interface IPaymentGateway
{
    Task<PaymentResult> ChargeAsync(Guid orderId, decimal amount, CancellationToken ct);
}

public sealed record PaymentResult(bool Succeeded, string? TransactionId = null, string? Error = null);

public interface IEventPublisher
{
    Task PublishAsync(OrderPlaced evt, CancellationToken ct);
}

/// <summary>A simple in-memory repository: the production default of the demo API, and a handy fake in tests.</summary>
public sealed class InMemoryOrderRepository : IOrderRepository
{
    private readonly Dictionary<Guid, Order> _orders = new();
    public int SaveCount { get; private set; }

    public Task AddAsync(Order order, CancellationToken ct) { _orders.Add(order.Id, order); return Task.CompletedTask; }
    public Task<Order?> FindAsync(Guid id, CancellationToken ct) => Task.FromResult(_orders.GetValueOrDefault(id));
    public Task<IReadOnlyList<Order>> FindByStatusAsync(OrderStatus status, CancellationToken ct) =>
        Task.FromResult<IReadOnlyList<Order>>(_orders.Values.Where(o => o.Status == status).ToList());
    public Task SaveChangesAsync(CancellationToken ct) { SaveCount++; return Task.CompletedTask; }
}
```

```csharp
// file: testing/src/Orders/OrderService.cs
using Microsoft.Extensions.Logging;

namespace Orders;

public sealed class OrderService(
    IOrderRepository repository,
    IPaymentGateway payments,
    IEventPublisher events,
    TimeProvider clock,
    ILogger<OrderService> log)
{
    /// <summary>Unpaid orders older than this are cancelled by <see cref="CancelExpiredAsync"/>.</summary>
    public static readonly TimeSpan PaymentWindow = TimeSpan.FromMinutes(30);

    public async Task<OrderResponse> PlaceAsync(CreateOrderRequest request, CancellationToken ct)
    {
        var items = request.Items.Select(i => new OrderItem(i.Sku, i.Quantity, i.UnitPrice));
        var order = Order.Create(request.CustomerId, items, clock.GetUtcNow());
        await repository.AddAsync(order, ct);
        await repository.SaveChangesAsync(ct);
        await events.PublishAsync(new OrderPlaced(order.Id, order.CustomerId, order.Total), ct);
        log.LogInformation("Order {OrderId} placed, total {Total}", order.Id, order.Total);
        return order.ToResponse();
    }

    public async Task<OrderResponse?> PayAsync(Guid orderId, CancellationToken ct)
    {
        var order = await repository.FindAsync(orderId, ct);
        if (order is null) return null;

        var result = await payments.ChargeAsync(order.Id, order.Total, ct);
        if (!result.Succeeded)
        {
            log.LogWarning("Payment for order {OrderId} failed: {Error}", order.Id, result.Error);
            throw new PaymentFailedException(order.Id, result.Error ?? "unknown error");
        }

        order.MarkPaid(clock.GetUtcNow());
        await repository.SaveChangesAsync(ct);
        log.LogInformation("Order {OrderId} paid with transaction {TransactionId}", order.Id, result.TransactionId);
        return order.ToResponse();
    }

    public async Task<int> CancelExpiredAsync(CancellationToken ct)
    {
        var now = clock.GetUtcNow();
        var expired = (await repository.FindByStatusAsync(OrderStatus.New, ct))
            .Where(o => now - o.CreatedAt > PaymentWindow)
            .ToList();
        foreach (var order in expired) order.Cancel();
        if (expired.Count > 0) await repository.SaveChangesAsync(ct);
        log.LogInformation("Cancelled {Count} expired order(s)", expired.Count);
        return expired.Count;
    }
}

public sealed class PaymentFailedException(Guid orderId, string reason)
    : Exception($"Payment for order {orderId} failed: {reason}")
{
    public Guid OrderId { get; } = orderId;
    public string Reason { get; } = reason;
}
```

A pricing function (pure logic, ideal for theories and property-based tests), and an HTTP client for a currency service (for section [16](#16-testing-http-clients-with-a-fake-httpmessagehandler)):

```csharp
// file: testing/src/Orders/Pricing.cs
namespace Orders;

public static class Pricing
{
    /// <summary>Applies a percentage discount (0–100) and rounds to cents, half away from zero.</summary>
    public static decimal ApplyDiscount(decimal amount, int percent)
    {
        ArgumentOutOfRangeException.ThrowIfNegative(amount);
        ArgumentOutOfRangeException.ThrowIfNegative(percent);
        ArgumentOutOfRangeException.ThrowIfGreaterThan(percent, 100);
        return Math.Round(amount * (100 - percent) / 100m, 2, MidpointRounding.AwayFromZero);
    }

    /// <summary>Volume discount: 5% from 10 units, 10% from 50 units, 15% from 100 units.</summary>
    public static int VolumeDiscountPercent(int totalQuantity) => totalQuantity switch
    {
        >= 100 => 15,
        >= 50 => 10,
        >= 10 => 5,
        _ => 0,
    };
}
```

```csharp
// file: testing/src/Orders/ExchangeRateClient.cs
using System.Net;
using System.Net.Http.Json;

namespace Orders;

public sealed record ExchangeRate(string From, string To, decimal Rate);

/// <summary>Typed HttpClient for an external currency service.</summary>
public sealed class ExchangeRateClient(HttpClient http)
{
    public async Task<decimal?> GetRateAsync(string from, string to, CancellationToken ct)
    {
        using var response = await http.GetAsync($"rates/{from}/{to}", ct);
        if (response.StatusCode == HttpStatusCode.NotFound) return null;
        response.EnsureSuccessStatusCode();
        var rate = await response.Content.ReadFromJsonAsync<ExchangeRate>(ct);
        return rate?.Rate;
    }
}
```


## 3. Setting up an xUnit v3 test project

An xUnit v3 test project is a small **executable**: the `xunit.v3` package brings the framework, the assertion library, the analyzers and a built-in runner, and `OutputType=Exe` (set for all test projects in our `Directory.Build.props`) makes the project runnable on its own.

```xml
<!-- file: testing/tests/Orders.Tests/Orders.Tests.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <PackageReference Include="xunit.v3" />
    <PackageReference Include="Shouldly" />
    <PackageReference Include="AwesomeAssertions" />
    <PackageReference Include="NSubstitute" />
    <PackageReference Include="NSubstitute.Analyzers.CSharp" PrivateAssets="all" />
    <PackageReference Include="Moq" />
    <PackageReference Include="FakeItEasy" />
    <PackageReference Include="AutoFixture" />
    <PackageReference Include="AutoFixture.Xunit3" />
    <PackageReference Include="Bogus" />
    <PackageReference Include="FsCheck.Xunit.v3" />
    <PackageReference Include="CsCheck" />
    <PackageReference Include="Microsoft.Extensions.TimeProvider.Testing" />
    <PackageReference Include="Microsoft.Extensions.Diagnostics.Testing" />
    <PackageReference Include="Microsoft.Testing.Extensions.CodeCoverage" />
    <PackageReference Include="Microsoft.Testing.Extensions.TrxReport" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="../../src/Orders/Orders.csproj" />
  </ItemGroup>
  <ItemGroup>
    <Using Include="Xunit" />
  </ItemGroup>
</Project>
```

A real project would reference fewer libraries; this one collects everything the guide uses. The minimum is `xunit.v3` and a reference to the code under test. Notes:

- **No `Microsoft.NET.Test.Sdk` and no `xunit.runner.visualstudio`.** Those two packages connect a test project to the old VSTest platform. With Microsoft.Testing.Platform (section [9](#9-microsofttestingplatform-vs-vstest)) they are not needed; Visual Studio, Rider and VS Code's C# Dev Kit run MTP projects natively. Add them only if a tool in your pipeline still requires VSTest.
- **`dotnet new xunit` still creates an xUnit v2 project** (package `xunit` 2.9.3) in the 11.0.100 SDK. Either install the official templates (`dotnet new install xunit.v3.templates`, then `dotnet new xunit3`; version 4.0.4 of the template creates an `Exe` project for `net10.0` that references `xunit.v3.mtp-v2`, the explicit name for xUnit v3 on Microsoft.Testing.Platform v2) or write the project file by hand as above.
- `<Using Include="Xunit" />` adds `global using Xunit;` so test files don't need it.

The first tests:

```csharp
// file: testing/tests/Orders.Tests/OrderTests.cs
namespace Orders.Tests;

public class OrderTests
{
    private static readonly DateTimeOffset Now = new(2026, 12, 8, 10, 0, 0, TimeSpan.Zero);

    private static Order NewOrder(params OrderItem[] items) =>
        Order.Create(Guid.NewGuid(), items.Length > 0 ? items : [new OrderItem("A-1", 2, 10m)], Now);

    [Fact]
    public void New_order_has_status_New_and_sums_its_items()
    {
        var order = NewOrder(new OrderItem("A-1", 2, 10m), new OrderItem("B-7", 1, 5.5m));

        Assert.Equal(OrderStatus.New, order.Status);
        Assert.Equal(25.5m, order.Total);
        Assert.Equal(Now, order.CreatedAt);
    }

    [Fact]
    public void Order_without_items_is_rejected()
    {
        var ex = Assert.Throws<ArgumentException>(() => Order.Create(Guid.NewGuid(), [], Now));
        Assert.Equal("items", ex.ParamName);
    }

    [Fact]
    public void Paying_twice_is_rejected()
    {
        var order = NewOrder();
        order.MarkPaid(Now);

        var ex = Assert.Throws<InvalidOperationException>(() => order.MarkPaid(Now));
        Assert.Contains("status Paid", ex.Message);
    }

    [Fact]
    public void A_shipped_order_cannot_be_cancelled()
    {
        var order = NewOrder();
        order.MarkPaid(Now);
        order.Ship();

        Assert.Throws<InvalidOperationException>(order.Cancel);
        Assert.Equal(OrderStatus.Shipped, order.Status);
    }
}
```

Test naming: the method name is the test's description in every report, so make it a sentence (`Paying_twice_is_rejected`) or use the `MethodUnderTest_Scenario_ExpectedResult` pattern. Underscores in names trigger analyzer rule CA1707 in some rule sets; test projects usually disable it.

## 4. Running tests: dotnet test, filters and reports

### 4.1 The first run fails — on purpose

```xml
<!-- file: testing/Orders.slnx -->
<Solution>
  <Folder Name="/src/">
    <Project Path="src/Orders/Orders.csproj" />
  </Folder>
  <Folder Name="/tests/">
    <Project Path="tests/Orders.Tests/Orders.Tests.csproj" />
  </Folder>
</Solution>
```

```console
$ cd testing
$ dotnet test 2>&1 | grep -o "error : Testing with VSTest target is no longer supported by Microsoft.Testing.Platform on .NET 10 SDK and later"
error : Testing with VSTest target is no longer supported by Microsoft.Testing.Platform on .NET 10 SDK and later
```

`dotnet test` in the 11.0 SDK still defaults to the **VSTest** platform, but xUnit v3 4.x (like MSTest with its runner, and NUnit with `EnableNUnitRunner`) is built on **Microsoft.Testing.Platform v2**, which refuses to run through the VSTest bridge on the .NET 10+ SDK. The fix is one file at the repository root that switches `dotnet test` to the new platform:

```json
// file: testing/global.json
{
  "test": {
    "runner": "Microsoft.Testing.Platform"
  }
}
```

```console
$ cd testing
$ dotnet test
Running tests from <any>/Orders.Tests.dll (net11.0|x64)
<any>/Orders.Tests.dll (net11.0|x64) passed [+4/x0/?0] (<any>)

Test run summary: Passed!
  total: 4
  failed: 0
  succeeded: 4
  skipped: 0
  duration: <any>
```

Since .NET 11 the environment variable `DOTNET_TEST_RUNNER=Microsoft.Testing.Platform` does the same without a file. Once opted in, *every* test project in the solution must use MTP. Section [9](#9-microsofttestingplatform-vs-vstest) explains both platforms.

### 4.2 Running a test project directly

Because the test project is an executable, you can also run it without `dotnet test` — useful for debugging, for containers, and to see the framework's native output:

```console
$ cd testing/tests/Orders.Tests
$ dotnet run
xUnit.net v3 In-Process Runner v4.0.4+bc682a7565 (64-bit .NET 11.0.0)
  Discovering: Orders.Tests
  Discovered:  Orders.Tests
  Starting:    Orders.Tests
  Finished:    Orders.Tests (ID = '<any>')
=== TEST EXECUTION SUMMARY ===
   Orders.Tests  Total: 4, Errors: 0, Failed: 0, Skipped: 0, Not Run: 0, Time: <any>s
```

Or run the built executable (`./bin/Debug/net11.0/Orders.Tests`). The output of the native xUnit runner differs from `dotnet test`'s, and so do some option names (`-class` vs `--filter-class`), but the tests are the same.

### 4.3 Choosing tests: filters

With MTP, `dotnet test` passes options to the test application. xUnit v3 offers simple filters and a query language:

```console
$ cd testing
$ dotnet test --filter-method "*Paying_twice*" | grep -E "^  (total|succeeded)"
  total: 1
  succeeded: 1
$ dotnet test --filter-class Orders.Tests.OrderTests --filter-not-method "*cancelled*" | grep -E "^  (total|succeeded)"
  total: 3
  succeeded: 3
$ dotnet test --filter-query "/*/Orders.Tests/OrderTests/*rejected*" | grep -E "^  (total|succeeded)"
  total: 2
  succeeded: 2
$ dotnet test --list-tests | grep -c "OrderTests"
4
```

| xUnit v3 (MTP) | Selects |
|---|---|
| `--filter-class Ns.Class` | Every test in a class (wildcards `*` at the start/end) |
| `--filter-method *Name*` | Methods by (full) name |
| `--filter-namespace Ns` | A namespace |
| `--filter-trait "Category=Slow"` | Tests with a trait (section [7.4](#74-traits-and-categories)) |
| `--filter-not-*` | The negative of each |
| `--filter-query "/assembly/namespace/class/method[trait=value]"` | The query language: path segments, `*` wildcards, `[trait=value]`, `!` negation, `(a)\|(b)` |
| `--filter "FullyQualifiedName~Pay"` | The old VSTest filter syntax (supported by xUnit 4.0+ for compatibility) |

MSTest and NUnit use `--filter` with the VSTest syntax (`--filter "TestCategory=Slow&FullyQualifiedName~Order"`) — see section [8](#8-mstest-4-and-nunit-side-by-side).

### 4.4 Useful `dotnet test` options (MTP mode)

| Option | Effect |
|---|---|
| `--project p` / `--solution s` / `--test-modules "**/*.Tests.dll"` | What to run (by default the project or solution in the current folder) |
| `--no-build`, `-c Release` | Usual build options |
| `--report-trx`, `--report-trx-filename x.trx` | TRX results file (needs `Microsoft.Testing.Extensions.TrxReport`) — for Azure DevOps and many CI result viewers |
| `--report-xunit-xml`, `--report-junit` (xUnit) | xUnit's own XML and JUnit XML reports (built into xUnit v3) |
| `--coverage` | Code coverage (needs `Microsoft.Testing.Extensions.CodeCoverage`, section [23](#23-code-coverage)) |
| `--results-directory dir` | Where reports go (default `TestResults` under each test project's output folder) |
| `--minimum-expected-tests N` | Fail if fewer tests ran (protects against a filter that silently matches nothing) |
| `--maximum-failed-tests N` | Stop after N failures (.NET 11) |
| `--timeout 10m` | Stop the whole run after a time (.NET 11) |
| `--list-tests` | Discover only |
| `--output Detailed` | Show passing tests too |
| `--max-parallel-test-modules N` | How many test projects run at once (default: number of cores) |

```console
$ cd testing
$ dotnet test --no-build --report-trx --report-trx-filename orders.trx --results-directory ../results > /dev/null; ls ../results
orders.trx
$ grep -o '<Counters [^>]*>' ../results/orders.trx | grep -oE '(total|passed|failed)="[0-9]+"'
total="4"
passed="4"
failed="0"
```

Exit codes matter in CI: `0` all passed, `2` at least one test failed, `8` no tests ran (zero tests is a failure by default in MTP — a filter typo cannot produce a green build).


## 5. xUnit v3: facts, theories and data

A **fact** (`[Fact]`) is a test without parameters: always true. A **theory** (`[Theory]`) is a test with parameters, run once per data row. xUnit v3 supports several ways of supplying rows.

```csharp
// file: testing/tests/Orders.Tests/PricingTests.cs
namespace Orders.Tests;

public class PricingTests
{
    // 1. Inline constants: simplest, compile-time values only
    [Theory]
    [InlineData(100, 0, 100)]
    [InlineData(100, 10, 90)]
    [InlineData(19.99, 15, 16.99)]      // 16.9915 rounds to 16.99
    [InlineData(0.05, 50, 0.03)]        // 0.025 rounds away from zero
    public void ApplyDiscount_rounds_to_cents(decimal amount, int percent, decimal expected) =>
        Assert.Equal(expected, Pricing.ApplyDiscount(amount, percent));

    // 2. TheoryData<...>: strongly typed rows from a property or method
    public static TheoryData<int, int> VolumeCases => new()
    {
        { 0, 0 }, { 9, 0 }, { 10, 5 }, { 49, 5 }, { 50, 10 }, { 99, 10 }, { 100, 15 }, { 1_000, 15 },
    };

    [Theory]
    [MemberData(nameof(VolumeCases))]
    public void Volume_discount_has_three_tiers(int quantity, int expectedPercent) =>
        Assert.Equal(expectedPercent, Pricing.VolumeDiscountPercent(quantity));

    // 3. Invalid input: one theory for all the rejected cases
    [Theory]
    [InlineData(-1, 10)]
    [InlineData(100, -1)]
    [InlineData(100, 101)]
    public void ApplyDiscount_rejects_invalid_arguments(decimal amount, int percent) =>
        Assert.Throws<ArgumentOutOfRangeException>(() => Pricing.ApplyDiscount(amount, percent));
}
```

Note the `decimal` parameters fed with numbers like `19.99` in `[InlineData]`: attribute arguments cannot be `decimal` in C#, so those literals are `double`s and xUnit converts them. Let's run just this class:

```console
$ cd testing
$ dotnet test --filter-method "*ApplyDiscount_rounds_to_cents" --output Detailed | grep -E "^(passed|failed) " | sed 's/ ([0-9]*ms)$//' | sort
failed Orders.Tests.PricingTests.ApplyDiscount_rounds_to_cents(amount: 0.0500000000000000027755575616, percent: 50, expected: 0.0299999999999999988897769754)
failed Orders.Tests.PricingTests.ApplyDiscount_rounds_to_cents(amount: 19.989999999999998436805981328, percent: 15, expected: 16.989999999999998436805981328)
passed Orders.Tests.PricingTests.ApplyDiscount_rounds_to_cents(amount: 100, percent: 0, expected: 100)
passed Orders.Tests.PricingTests.ApplyDiscount_rounds_to_cents(amount: 100, percent: 10, expected: 90)
```

Two rows failed, and the display names show why: the `double` literal `19.99` is not exactly 19.99, and converting it to `decimal` keeps the binary error (`19.989999999999998436805981328`). The method correctly rounds its result to `16.99`, but the *expected* value arrived as `16.989999…` too, so `Assert.Equal` compares two different decimals. **Never feed `decimal` theories from `double` literals.** Use `TheoryData<decimal, ...>` (or strings parsed in the test):

```csharp
// file: testing/tests/Orders.Tests/PricingTests.cs
namespace Orders.Tests;

public class PricingTests
{
    // 1. TheoryData<...>: strongly typed rows; decimal literals stay exact
    public static TheoryData<decimal, int, decimal> DiscountCases => new()
    {
        { 100m, 0, 100m },
        { 100m, 10, 90m },
        { 19.99m, 15, 16.99m },    // 16.9915 rounds to 16.99
        { 0.05m, 50, 0.03m },      // 0.025 rounds away from zero
    };

    [Theory]
    [MemberData(nameof(DiscountCases))]
    public void ApplyDiscount_rounds_to_cents(decimal amount, int percent, decimal expected) =>
        Assert.Equal(expected, Pricing.ApplyDiscount(amount, percent));

    public static TheoryData<int, int> VolumeCases => new()
    {
        { 0, 0 }, { 9, 0 }, { 10, 5 }, { 49, 5 }, { 50, 10 }, { 99, 10 }, { 100, 15 }, { 1_000, 15 },
    };

    [Theory]
    [MemberData(nameof(VolumeCases))]
    public void Volume_discount_has_three_tiers(int quantity, int expectedPercent) =>
        Assert.Equal(expectedPercent, Pricing.VolumeDiscountPercent(quantity));

    // 2. Inline constants are fine for ints and strings
    [Theory]
    [InlineData(-1, 10)]
    [InlineData(100, -1)]
    [InlineData(100, 101)]
    public void ApplyDiscount_rejects_invalid_arguments(int amount, int percent) =>
        Assert.Throws<ArgumentOutOfRangeException>(() => Pricing.ApplyDiscount(amount, percent));
}
```

More data sources:

```csharp
// file: testing/tests/Orders.Tests/TheoryDataTests.cs
namespace Orders.Tests;

public class TheoryDataTests
{
    private static readonly DateTimeOffset Now = new(2026, 12, 8, 10, 0, 0, TimeSpan.Zero);

    // TheoryDataRow: per-row display names, skips and traits (xUnit v3)
    public static IEnumerable<TheoryDataRow<OrderStatus, bool>> CancelCases =>
    [
        new(OrderStatus.New, true) { TestDisplayName = "New orders can be cancelled" },
        new(OrderStatus.Paid, true) { TestDisplayName = "Paid orders can be cancelled (refund)" },
        new(OrderStatus.Shipped, false) { TestDisplayName = "Shipped orders cannot be cancelled" },
        new(OrderStatus.Cancelled, false) { Skip = "Behavior for double cancellation is still being discussed" },
    ];

    [Theory]
    [MemberData(nameof(CancelCases))]
    public void Cancel_depends_on_status(OrderStatus status, bool allowed)
    {
        var order = OrderIn(status);
        var ex = Record.Exception(order.Cancel);
        Assert.Equal(allowed, ex is null);
    }

    // MatrixTheoryData: the cartesian product of several value sets
    public static MatrixTheoryData<int, string> QuantitiesAndSkus => new([1, 5, 50], ["A-1", "B-7"]);

    [Theory]
    [MemberData(nameof(QuantitiesAndSkus))]
    public void Any_positive_quantity_of_any_sku_makes_a_valid_order(int quantity, string sku)
    {
        var order = Order.Create(Guid.NewGuid(), [new OrderItem(sku, quantity, 1m)], Now);
        Assert.Equal(quantity, order.Total);
    }

    // ClassData: rows from a reusable class
    [Theory]
    [ClassData(typeof(ExpensiveBaskets))]
    public void Big_baskets_cost_more_than_100(OrderItem[] items) =>
        Assert.True(Order.Create(Guid.NewGuid(), items, Now).Total > 100m);

    private static Order OrderIn(OrderStatus status)
    {
        var order = Order.Create(Guid.NewGuid(), [new OrderItem("A-1", 1, 10m)], Now);
        if (status >= OrderStatus.Paid) order.MarkPaid(Now);
        if (status == OrderStatus.Shipped) order.Ship();
        if (status == OrderStatus.Cancelled) order.Cancel();
        return order;
    }
}

public sealed class ExpensiveBaskets : TheoryData<OrderItem[]>
{
    public ExpensiveBaskets()
    {
        Add([new OrderItem("TV-55", 1, 499m)]);
        Add([new OrderItem("A-1", 30, 4m)]);
    }
}
```

```console
$ cd testing
$ dotnet test --filter-class "*TheoryDataTests" --filter-class "*PricingTests" --output Detailed | grep -E "^(passed|skipped|failed) " | sed 's/ ([0-9]*ms)$//' | sort
passed New orders can be cancelled(status: New, allowed: True)
passed Orders.Tests.PricingTests.ApplyDiscount_rejects_invalid_arguments(amount: -1, percent: 10)
passed Orders.Tests.PricingTests.ApplyDiscount_rejects_invalid_arguments(amount: 100, percent: -1)
passed Orders.Tests.PricingTests.ApplyDiscount_rejects_invalid_arguments(amount: 100, percent: 101)
passed Orders.Tests.PricingTests.ApplyDiscount_rounds_to_cents(amount: 0.05, percent: 50, expected: 0.03)
passed Orders.Tests.PricingTests.ApplyDiscount_rounds_to_cents(amount: 100, percent: 0, expected: 100)
passed Orders.Tests.PricingTests.ApplyDiscount_rounds_to_cents(amount: 100, percent: 10, expected: 90)
passed Orders.Tests.PricingTests.ApplyDiscount_rounds_to_cents(amount: 19.99, percent: 15, expected: 16.99)
passed Orders.Tests.PricingTests.Volume_discount_has_three_tiers(quantity: 0, expectedPercent: 0)
passed Orders.Tests.PricingTests.Volume_discount_has_three_tiers(quantity: 10, expectedPercent: 5)
passed Orders.Tests.PricingTests.Volume_discount_has_three_tiers(quantity: 100, expectedPercent: 15)
passed Orders.Tests.PricingTests.Volume_discount_has_three_tiers(quantity: 1000, expectedPercent: 15)
passed Orders.Tests.PricingTests.Volume_discount_has_three_tiers(quantity: 49, expectedPercent: 5)
passed Orders.Tests.PricingTests.Volume_discount_has_three_tiers(quantity: 50, expectedPercent: 10)
passed Orders.Tests.PricingTests.Volume_discount_has_three_tiers(quantity: 9, expectedPercent: 0)
passed Orders.Tests.PricingTests.Volume_discount_has_three_tiers(quantity: 99, expectedPercent: 10)
passed Orders.Tests.TheoryDataTests.Any_positive_quantity_of_any_sku_makes_a_valid_order(quantity: 1, sku: "A-1")
passed Orders.Tests.TheoryDataTests.Any_positive_quantity_of_any_sku_makes_a_valid_order(quantity: 1, sku: "B-7")
passed Orders.Tests.TheoryDataTests.Any_positive_quantity_of_any_sku_makes_a_valid_order(quantity: 5, sku: "A-1")
passed Orders.Tests.TheoryDataTests.Any_positive_quantity_of_any_sku_makes_a_valid_order(quantity: 5, sku: "B-7")
passed Orders.Tests.TheoryDataTests.Any_positive_quantity_of_any_sku_makes_a_valid_order(quantity: 50, sku: "A-1")
passed Orders.Tests.TheoryDataTests.Any_positive_quantity_of_any_sku_makes_a_valid_order(quantity: 50, sku: "B-7")
passed Orders.Tests.TheoryDataTests.Big_baskets_cost_more_than_100(items: [OrderItem { Sku = A-1, Quantity = 30, UnitPrice = 4, Subtotal = 120 }])
passed Orders.Tests.TheoryDataTests.Big_baskets_cost_more_than_100(items: [OrderItem { Sku = TV-55, Quantity = 1, UnitPrice = 499, Subtotal = 499 }])
passed Paid orders can be cancelled (refund)(status: Paid, allowed: True)
passed Shipped orders cannot be cancelled(status: Shipped, allowed: False)
skipped Orders.Tests.TheoryDataTests.Cancel_depends_on_status(status: Cancelled, allowed: False)
```

What to notice in the output:

- Each row is a separate test with its own name, including the argument values. The custom `TestDisplayName` replaced the generated name.
- The skipped row is reported as **skipped**, not passed: a skip is visible in every report, unlike a commented-out row.
- `MatrixTheoryData` produced 3 × 2 = 6 tests.
- `Record.Exception(action)` returns the thrown exception or `null`, which keeps "arrange, act, assert" order instead of wrapping the act in `Assert.Throws`.

### 5.1 Built-in assertions

xUnit's `Assert` class is small but enough for many projects:

| Assertion | Notes |
|---|---|
| `Assert.Equal(expected, actual)` | Expected first! Collections are compared element by element; `decimal`/`double` overloads take a precision |
| `Assert.NotEqual`, `Assert.Same`, `Assert.NotSame` | Reference equality with `Same` |
| `Assert.True(cond)`, `Assert.False(cond)` | Poor failure messages ("Expected: True, Actual: False"); prefer specific assertions |
| `Assert.Null`, `Assert.NotNull` | `NotNull` returns the value with a non-null type |
| `Assert.Throws<T>(action)`, `ThrowsAsync<T>` | Exact type; `ThrowsAny<T>` accepts subclasses. Returns the exception for further checks |
| `Assert.Contains`, `DoesNotContain`, `Empty`, `NotEmpty`, `Single` | Strings and collections; `Single` returns the element |
| `Assert.All(items, item => ...)` | Every element passes the inner assertion; reports all failures |
| `Assert.Collection(items, e1 => ..., e2 => ...)` | One inspector per element, in order, exact count |
| `Assert.Equivalent(expected, actual)` | Structural comparison of objects/anonymous types (v2.5+), `strict: true` to forbid extra members |
| `Assert.InRange(actual, low, high)` | |
| `Assert.IsType<T>(obj)`, `IsAssignableFrom<T>` | `IsType` is exact; returns the cast value |
| `Assert.Raises`, `PropertyChanged` | Events |
| `Assert.Multiple(() => ..., () => ...)` | Run several assertions and report all failures together |
| `Assert.Skip("reason")`, `SkipWhen`, `SkipUnless` | Dynamic skipping (section [7.3](#73-skipping-and-explicit-tests)) |
| `Assert.Fail("reason")` | |

```csharp
// file: testing/tests/Orders.Tests/AssertShowcaseTests.cs
namespace Orders.Tests;

public class AssertShowcaseTests
{
    private static readonly DateTimeOffset Now = new(2026, 12, 8, 10, 0, 0, TimeSpan.Zero);

    [Fact]
    public void Collection_assertions()
    {
        var order = Order.Create(Guid.NewGuid(),
            [new OrderItem("A-1", 2, 10m), new OrderItem("B-7", 1, 5m)], Now);

        Assert.Collection(order.Items,
            first => Assert.Equal("A-1", first.Sku),
            second => Assert.Equal(5m, second.Subtotal));
        Assert.All(order.Items, i => Assert.True(i.Quantity > 0));
        var single = Assert.Single(order.Items, i => i.Sku == "B-7");
        Assert.Equal(1, single.Quantity);
    }

    [Fact]
    public void Equivalent_compares_structure_not_type()
    {
        var response = Order.Create(Guid.Empty, [new OrderItem("A-1", 1, 9.5m)], Now).ToResponse();
        Assert.Equivalent(new { Status = OrderStatus.New, Total = 9.5m }, response);
    }

    [Fact]
    public void Failure_messages_are_detailed()
    {
        var ex = Assert.Throws<Xunit.Sdk.EqualException>(() => Assert.Equal(new[] { 1, 2, 3 }, new[] { 1, 2, 4 }));
        Assert.Contains("Collections differ", ex.Message);
    }
}
```

Assertion failures throw exceptions from the `Xunit.Sdk` namespace; the last test catches one on purpose to show that failure messages are part of the API you can rely on. Third-party assertion libraries (section [10](#10-assertions-built-in-shouldly-awesomeassertions-and-fluentassertions)) give more readable tests and messages.

## 6. xUnit v3: lifecycle, fixtures and shared context

### 6.1 One instance per test

xUnit creates a **new instance of the test class for every test**. The constructor is the setup; `Dispose`/`DisposeAsync` is the teardown. Fields are therefore never shared between tests, which removes a whole class of order-dependent bugs (JUnit 5 does the same by default; NUnit and MSTest share one instance per class).

```csharp
// file: testing/tests/Orders.Tests/LifecycleTests.cs
namespace Orders.Tests;

public class LifecycleTests : IAsyncLifetime
{
    private static int _instances;
    private readonly InMemoryOrderRepository _repository = new();   // fresh for every test
    private readonly int _instance = Interlocked.Increment(ref _instances);

    // Runs after the constructor, before the test. ValueTask in xUnit v3.
    public async ValueTask InitializeAsync()
    {
        var order = Order.Create(Guid.NewGuid(), [new OrderItem("A-1", 1, 1m)], DateTimeOffset.UnixEpoch);
        await _repository.AddAsync(order, TestContext.Current.CancellationToken);
    }

    // Runs after the test, even if it failed.
    public ValueTask DisposeAsync() => ValueTask.CompletedTask;

    [Fact]
    public async Task First_test_sees_one_order()
    {
        var all = await _repository.FindByStatusAsync(OrderStatus.New, TestContext.Current.CancellationToken);
        Assert.Single(all);
        TestContext.Current.SendDiagnosticMessage($"instance {_instance}");
    }

    [Fact]
    public async Task Second_test_also_sees_one_order()
    {
        var all = await _repository.FindByStatusAsync(OrderStatus.New, TestContext.Current.CancellationToken);
        Assert.Single(all);   // not two: nothing leaks from the other test
    }
}
```

In xUnit v3, `IAsyncLifetime.InitializeAsync` and `DisposeAsync` return `ValueTask` (they returned `Task` in v2), and `IAsyncLifetime` extends `IAsyncDisposable`.

### 6.2 Class fixtures: share expensive setup within a class

When setup is expensive (a database, a web host, a large file), create it once per class with a **class fixture**: a class implementing `IClassFixture<TFixture>` gets one shared `TFixture` instance through its constructor.

```csharp
// file: testing/tests/Orders.Tests/Fixtures.cs
namespace Orders.Tests;

/// <summary>Pretends to be expensive: think "starts a database".</summary>
public sealed class CatalogFixture : IAsyncLifetime
{
    public static int Created;
    public IReadOnlyDictionary<string, decimal> Prices { get; private set; } = new Dictionary<string, decimal>();

    public async ValueTask InitializeAsync()
    {
        Interlocked.Increment(ref Created);
        await Task.Delay(50);   // simulated slow startup
        Prices = new Dictionary<string, decimal> { ["A-1"] = 10m, ["B-7"] = 5.5m };
    }

    public ValueTask DisposeAsync() => ValueTask.CompletedTask;
}

public class CatalogTests(CatalogFixture catalog) : IClassFixture<CatalogFixture>
{
    [Fact] public void Knows_A1() => Assert.Equal(10m, catalog.Prices["A-1"]);
    [Fact] public void Knows_B7() => Assert.Equal(5.5m, catalog.Prices["B-7"]);
    [Fact] public void Was_created_once_for_this_class() => Assert.Equal(1, CatalogFixture.Created);
}
```

### 6.3 Collection fixtures: share across classes (and serialize them)

A **collection** is a group of test classes. Tests in the same collection never run in parallel with each other, and can share a **collection fixture**. By default every class is its own collection, which is why classes run in parallel.

```csharp
// file: testing/tests/Orders.Tests/CollectionFixtureTests.cs
namespace Orders.Tests;

public sealed class SharedClockFixture
{
    public DateTimeOffset Start { get; } = new(2026, 1, 1, 0, 0, 0, TimeSpan.Zero);
    public List<string> Log { get; } = [];
}

[CollectionDefinition(nameof(SharedClockCollection))]
public sealed class SharedClockCollection : ICollectionFixture<SharedClockFixture>;

[Collection(nameof(SharedClockCollection))]
public class FirstUserOfClock(SharedClockFixture clock)
{
    [Fact] public void Starts_at_new_year() { clock.Log.Add("first"); Assert.Equal(1, clock.Start.Month); }
}

[Collection(nameof(SharedClockCollection))]
public class SecondUserOfClock(SharedClockFixture clock)
{
    [Fact] public void Same_instance_as_first_class() { clock.Log.Add("second"); Assert.Equal(2026, clock.Start.Year); }
}
```

### 6.4 Assembly fixtures: once per test project

xUnit v3 adds **assembly fixtures**: one instance for the whole test assembly, for things like a single database container shared by every test class.

```csharp
// file: testing/tests/Orders.Tests/AssemblyFixtureTests.cs
[assembly: AssemblyFixture(typeof(Orders.Tests.TestRunInfo))]

namespace Orders.Tests;

public sealed class TestRunInfo
{
    public Guid RunId { get; } = Guid.NewGuid();
}

public class AssemblyFixtureTests(TestRunInfo run)
{
    [Fact] public void Run_id_is_available_everywhere() => Assert.NotEqual(Guid.Empty, run.RunId);
}
```

| Scope | Mechanism | Lifetime |
|---|---|---|
| Per test | Constructor / `IAsyncLifetime` / `IDisposable` | Each test |
| Per class | `IClassFixture<T>` | All tests of one class |
| Per collection | `[CollectionDefinition]` + `ICollectionFixture<T>` + `[Collection]` | All classes in the collection (which also run sequentially) |
| Per assembly | `[assembly: AssemblyFixture(typeof(T))]` | The whole test run of the project |

Fixtures can implement `IAsyncLifetime` (async setup/teardown) and `IDisposable`/`IAsyncDisposable`. A fixture may take *other* fixtures in its constructor (e.g. a class fixture that uses the assembly fixture).

```console
$ cd testing
$ dotnet test --filter-class "*CatalogTests" --filter-class "*UserOfClock" --filter-class "*LifecycleTests" --filter-class "*AssemblyFixtureTests" | grep -E "^  (total|succeeded|failed)"
  total: 8
  failed: 0
  succeeded: 8
```

`Was_created_once_for_this_class` proves the class fixture was built once for three tests, although each test got its own `CatalogTests` instance.


## 7. xUnit v3: output, TestContext, cancellation, skipping and parallelism

### 7.1 Test output

`Console.WriteLine` in a test is not reliable: tests run in parallel, so whose output is it? xUnit gives each test an **`ITestOutputHelper`** (constructor-injected, namespace `Xunit` in v3) whose text is attached to that test's result. In v3 it is also available as `TestContext.Current.TestOutputHelper`.

```csharp
// file: testing/tests/Orders.Tests/OutputTests.cs
namespace Orders.Tests;

public class OutputTests(ITestOutputHelper output)
{
    [Fact]
    public void Writes_diagnostics_to_the_test_result()
    {
        var total = Pricing.ApplyDiscount(200m, Pricing.VolumeDiscountPercent(60));
        output.WriteLine($"60 units -> {Pricing.VolumeDiscountPercent(60)}% -> {total}");
        Assert.Equal(180m, total);
    }

    [Fact]
    public void Output_is_shown_when_a_test_fails()
    {
        output.WriteLine("state before the assertion: everything looked fine");
        Assert.Equal(1, 2);
    }
}
```

```console
$ cd testing
$ dotnet test --filter-class "*OutputTests" --output Detailed > output.txt 2>&1
$ grep -A3 "^passed .*Writes_diagnostics" output.txt | grep -v "from " | sed 's/ ([0-9]*ms)$//'
passed Orders.Tests.OutputTests.Writes_diagnostics_to_the_test_result
  Standard output
    60 units -> 10% -> 180
$ grep -A12 "^failed .*Output_is_shown" output.txt | grep -E "^failed|Expected|Actual|Standard output|state before" | sed 's/ ([0-9]*ms)$//'
failed Orders.Tests.OutputTests.Output_is_shown_when_a_test_fails
  Expected: 1
  Actual:   2
  Standard output
    state before the assertion: everything looked fine
```

The failing test exists only to show the output; we delete it right away so the rest of the suite stays green:

```csharp
// file: testing/tests/Orders.Tests/OutputTests.cs
namespace Orders.Tests;

public class OutputTests(ITestOutputHelper output)
{
    [Fact]
    public void Writes_diagnostics_to_the_test_result()
    {
        var total = Pricing.ApplyDiscount(200m, Pricing.VolumeDiscountPercent(60));
        output.WriteLine($"60 units -> {Pricing.VolumeDiscountPercent(60)}% -> {total}");
        Assert.Equal(180m, total);
    }
}
```

With MTP, captured `stdout`/`stderr` of a failing test are shown by default; `--show-stdout` / `--show-stderr` change that.

### 7.2 `TestContext` and cancellation

`TestContext.Current` (xUnit v3) exposes the running test: its name, traits, state, output helper, a key/value bag, attachments — and a **`CancellationToken`** that is cancelled when the run is aborted (Ctrl+C, `--maximum-failed-tests`, `--timeout`) or when the test exceeds its own `Timeout`. Pass it to every async call, so that an aborted run stops quickly instead of waiting for a hung HTTP call. The xUnit analyzer **xUnit1051** warns when you call a method that accepts a `CancellationToken` without passing one.

```csharp
// file: testing/tests/Orders.Tests/ContextTests.cs
namespace Orders.Tests;

public class ContextTests
{
    [Fact]
    public async Task Uses_the_test_cancellation_token()
    {
        var ct = TestContext.Current.CancellationToken;
        var repo = new InMemoryOrderRepository();
        await repo.SaveChangesAsync(ct);
        Assert.Equal(nameof(Uses_the_test_cancellation_token), TestContext.Current.TestMethod?.MethodName);
        Assert.False(ct.IsCancellationRequested);
    }

    [Fact(Timeout = 200)]
    public async Task Timeout_cancels_the_token()
    {
        // Cooperative: the token is cancelled after 200 ms; the test must observe it.
        var ex = await Record.ExceptionAsync(() => Task.Delay(5_000, TestContext.Current.CancellationToken));
        Assert.IsType<TaskCanceledException>(ex);
    }
}
```

```console
$ cd testing
$ dotnet test --filter-class "*ContextTests" --output Detailed | grep -E "^(passed|failed) " | sed 's/ ([0-9]*ms)$//'
failed (canceled) Orders.Tests.ContextTests.Timeout_cancels_the_token
passed Orders.Tests.ContextTests.Uses_the_test_cancellation_token
```

Interesting: the second test is reported as **failed (canceled)** even though its assertion passed. When a test exceeds `Timeout`, xUnit reports it as timed out regardless of what the test did afterwards; the cancellation token only lets the test stop promptly. `Timeout` is a safety net against hangs, not a way to test cancellation. Test your own cancellation logic with a `CancellationTokenSource` you control, and keep the timed-out example out of the suite:

```csharp
// file: testing/tests/Orders.Tests/ContextTests.cs
namespace Orders.Tests;

public class ContextTests
{
    [Fact]
    public async Task Uses_the_test_cancellation_token()
    {
        var ct = TestContext.Current.CancellationToken;
        var repo = new InMemoryOrderRepository();
        await repo.SaveChangesAsync(ct);
        Assert.Equal(nameof(Uses_the_test_cancellation_token), TestContext.Current.TestMethod?.MethodName);
        Assert.False(ct.IsCancellationRequested);
    }

    [Fact]
    public async Task Cancellation_is_tested_with_our_own_token_source()
    {
        using var cts = CancellationTokenSource.CreateLinkedTokenSource(TestContext.Current.CancellationToken);
        cts.Cancel();
        await Assert.ThrowsAnyAsync<OperationCanceledException>(() => Task.Delay(5_000, cts.Token));
    }
}
```

### 7.3 Skipping and explicit tests

```csharp
// file: testing/tests/Orders.Tests/SkipTests.cs
namespace Orders.Tests;

public class SkipTests
{
    public static bool IsLinux => OperatingSystem.IsLinux();

    [Fact(Skip = "Waiting for the payment provider sandbox (JIRA ORD-123)")]
    public void Statically_skipped() => Assert.Fail("never runs");

    [Fact(SkipUnless = nameof(IsLinux), Skip = "Linux-only file permissions test")]
    public void Runs_only_on_linux() => Assert.True(OperatingSystem.IsLinux());

    [Fact]
    public void Dynamically_skipped()
    {
        if (Environment.GetEnvironmentVariable("ORDERS_SANDBOX_URL") is null)
            Assert.Skip("ORDERS_SANDBOX_URL is not set");
        Assert.Fail("would call the sandbox");
    }

    [Fact(Explicit = true)]
    public void Only_runs_when_asked_explicitly() => Assert.Fail("an expensive, manual test");
}
```

```console
$ cd testing
$ dotnet test --filter-class "*SkipTests" --output Detailed > skip.txt; grep -E "^(passed|skipped|failed) " skip.txt | sed 's/ ([0-9]*ms)$//' | sort
passed Orders.Tests.SkipTests.Runs_only_on_linux
skipped Orders.Tests.SkipTests.Dynamically_skipped
skipped Orders.Tests.SkipTests.Only_runs_when_asked_explicitly
skipped Orders.Tests.SkipTests.Statically_skipped
$ grep -E "^  (ORDERS|Waiting|Not run)" skip.txt | sort
  Not run (due to explicit test filtering)
  ORDERS_SANDBOX_URL is not set
  Waiting for the payment provider sandbox (JIRA ORD-123)
$ dotnet test --filter-class "*SkipTests" --explicit only | grep -E "^  (total|failed)"
  total: 4
  failed: 1
```

| Mechanism | When to use |
|---|---|
| `Skip = "reason"` | Temporarily disabled test; always give a reason and a ticket |
| `SkipUnless`/`SkipWhen = nameof(staticBoolProperty)` | Environment-dependent tests, decided before running |
| `Assert.Skip(reason)`, `Assert.SkipWhen(cond, reason)`, `Assert.SkipUnless(cond, reason)` | Decided at runtime inside the test (v3) |
| `Explicit = true` | Never runs unless requested with `--explicit on` (run everything) or `--explicit only` |

### 7.4 Traits and categories

**Traits** are name/value labels used for filtering (JUnit `@Tag`, NUnit `[Category]`, MSTest `[TestCategory]`):

```csharp
// file: testing/tests/Orders.Tests/TraitTests.cs
namespace Orders.Tests;

[Trait("Category", "Fast")]
public class TraitTests
{
    [Fact] public void Unit_level() => Assert.True(true);

    [Fact, Trait("Category", "Slow"), Trait("Owner", "payments")]
    public async Task Pretends_to_be_slow() => await Task.Delay(10, TestContext.Current.CancellationToken);
}
```

```console
$ cd testing
$ dotnet test --filter-trait "Owner=payments" | grep -E "^  total"
  total: 1
$ dotnet test --filter-class "*TraitTests" --filter-not-trait "Category=Slow" | grep -E "^  total"
  total: 1
```

### 7.5 Parallelism

By default xUnit v3 runs **test collections in parallel** (one collection per class unless you group them), and the tests *inside* a collection sequentially. The degree of parallelism defaults to the number of CPU cores. Control it with assembly attributes (below) or with an `xunit.runner.json` file in the project folder:

```json
{
  "$schema": "https://xunit.net/schema/current/xunit.runner.schema.json",
  "parallelMode": "collections",
  "maxParallelThreads": "default",
  "diagnosticMessages": false,
  "methodDisplay": "classAndMethod"
}
```

Copy it to the output folder from the project file; without this item the file is silently ignored:

```xml
<ItemGroup>
  <Content Include="xunit.runner.json" CopyToOutputDirectory="PreserveNewest" />
</ItemGroup>
```

The file must be plain JSON: xUnit's parser rejects comments. (This guide's examples do not use the file: the test harness marks every file with a comment on its first line, and xUnit answered with "Couldn't parse config file ... the JSON appears to be malformed" and ignored the settings — a warning that appears only when you run the test project directly, which makes it easy to miss.) Key settings:

| Setting | Values | Meaning |
|---|---|---|
| `parallelMode` (xUnit 4.0+) | `none`, `collections` (default), `all` | `all` also runs the tests *within* a class in parallel |
| `maxParallelThreads` | number, `"default"` (= cores), `"unlimited"`, `"2x"` (2 × cores) | Concurrency limit |
| `parallelAlgorithm` | `conservative`, `aggressive` | How async tests are scheduled against the thread limit |
| `parallelizeAssembly` | `true`/`false` | Run several test assemblies in parallel (when one runner process runs many) |

The assembly-level equivalent in xUnit 4.0 is `[assembly: Xunit.v3.Parallelization(Mode = Xunit.Sdk.ParallelMode.None)]` (also `MaxThreads` and `Algorithm` properties); the older `[assembly: CollectionBehavior(DisableTestParallelization = true)]` / `MaxParallelThreads` properties are obsolete and fail the build (section [19](#19-database-tests-with-testcontainers-and-respawn)). A class that must not run alongside anything: `[CollectionDefinition(DisableParallelization = true)]` on its collection.

Parallelism finds bugs in tests that share state (static fields, files, environment variables, a single database). Fix the sharing rather than turning parallelism off; when a resource really is shared (one database), put those classes in one collection or give each test its own data (section [19](#19-database-tests-with-testcontainers-and-respawn)).


## 8. MSTest 4 and NUnit side by side

The same ideas exist in all three frameworks under different names. This section writes the same tests for `Order` and `Pricing` in MSTest and NUnit, then gives a translation table.

### 8.1 MSTest 4

An MSTest project needs the `MSTest` meta-package (framework, adapter, analyzers) and `EnableMSTestRunner` to build it as a Microsoft.Testing.Platform executable:

```xml
<!-- file: testing/tests/Orders.MSTest/Orders.MSTest.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <EnableMSTestRunner>true</EnableMSTestRunner>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="MSTest" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="../../src/Orders/Orders.csproj" />
  </ItemGroup>
</Project>
```

Microsoft also offers the **MSTest SDK** (`<Project Sdk="MSTest.Sdk/4.5.3">`), which sets all of this up, plus a default set of platform extensions (TRX, coverage). Our first attempt used it, and with Central Package Management it failed with `error NU1506: Duplicate 'PackageVersion' items found`: the SDK declares its own `PackageVersion` items for the extensions, which collide with the ones in our `Directory.Packages.props`. In a CPM repository, either use the package-based setup above or don't list those extension packages centrally.

```csharp
// file: testing/tests/Orders.MSTest/OrderTests.cs
namespace Orders.MSTest;

[TestClass]
public sealed class OrderTests
{
    private static readonly DateTimeOffset Now = new(2026, 12, 8, 10, 0, 0, TimeSpan.Zero);
    private Order _order = null!;

    public TestContext TestContext { get; set; } = null!;   // injected by MSTest

    [ClassInitialize]
    public static void BeforeAll(TestContext context) => context.WriteLine("once per class");

    [TestInitialize]                                        // before each test
    public void BeforeEach() => _order = Order.Create(Guid.NewGuid(), [new OrderItem("A-1", 2, 10m)], Now);

    [TestMethod]
    public void New_order_sums_its_items()
    {
        Assert.AreEqual(OrderStatus.New, _order.Status);
        Assert.AreEqual(20m, _order.Total);
    }

    [TestMethod]
    [TestCategory("Rules")]
    public void Paying_twice_is_rejected()
    {
        _order.MarkPaid(Now);
        var ex = Assert.ThrowsExactly<InvalidOperationException>(() => _order.MarkPaid(Now));
        Assert.Contains("status Paid", ex.Message);
    }

    [TestMethod]
    [DataRow(9, 0)]
    [DataRow(10, 5)]
    [DataRow(50, 10)]
    [DataRow(100, 15)]
    public void Volume_discount(int quantity, int expected) =>
        Assert.AreEqual(expected, Pricing.VolumeDiscountPercent(quantity));

    [TestMethod]
    [DynamicData(nameof(DiscountCases))]
    public void Discount_rounds_to_cents(decimal amount, int percent, decimal expected) =>
        Assert.AreEqual(expected, Pricing.ApplyDiscount(amount, percent));

    public static IEnumerable<(decimal, int, decimal)> DiscountCases =>
        [(100m, 10, 90m), (19.99m, 15, 16.99m), (0.05m, 50, 0.03m)];

    [TestMethod]
    public async Task Async_tests_use_the_test_context_token()
    {
        var repo = new InMemoryOrderRepository();
        await repo.AddAsync(_order, TestContext.CancellationToken);
        Assert.IsNotNull(await repo.FindAsync(_order.Id, TestContext.CancellationToken));
    }

    [TestMethod]
    public void That_reads_like_a_boolean_but_reports_the_expression() =>
        Assert.That(() => _order.Total > 0);
}
```

```console
$ cd testing/tests/Orders.MSTest
$ dotnet test --output Detailed | grep -E "^(passed|failed) |^  (total|failed)" | sed 's/ ([0-9]*ms)$//' | sort
  failed: 0
  total: 11
passed Async_tests_use_the_test_context_token
passed Discount_rounds_to_cents (0.05,50,0.03)
passed Discount_rounds_to_cents (100,10,90)
passed Discount_rounds_to_cents (19.99,15,16.99)
passed New_order_sums_its_items
passed Paying_twice_is_rejected
passed That_reads_like_a_boolean_but_reports_the_expression
passed Volume_discount (10,5)
passed Volume_discount (100,15)
passed Volume_discount (50,10)
passed Volume_discount (9,0)
$ dotnet test --filter "TestCategory=Rules" | grep -E "^  total"
  total: 1
```

MSTest 4 notes:

- `[ExpectedException]` is **gone** in MSTest 4; use `Assert.Throws<T>`/`ThrowsExactly<T>` (and the `Async` variants), which also let you inspect the exception.
- `Assert.That(() => condition)` (new in 4.0) captures the expression and prints its parts on failure.
- Display names: `[TestMethod(DisplayName = "...")]`. The old positional form `[TestMethod("name")]` still compiles but no longer sets the name (analyzer MSTEST0056 warns).
- Parallelism is **off** by default: `[assembly: Parallelize(Workers = 0, Scope = ExecutionScope.MethodLevel)]` turns it on, `[DoNotParallelize]` opts out.
- Like xUnit, MSTest creates a new class instance per test; `[TestInitialize]`/`[TestCleanup]` run around each test, `[ClassInitialize]`/`[AssemblyInitialize]` once.

### 8.2 NUnit

NUnit 5.0 (September 2026) is the current major version; NUnit 4.x is still common and almost identical for everyday tests. With Microsoft.Testing.Platform, the NUnit adapter package provides the runner:

```xml
<!-- file: testing/tests/Orders.NUnit/Orders.NUnit.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <EnableNUnitRunner>true</EnableNUnitRunner>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="NUnit" />
    <PackageReference Include="NUnit3TestAdapter" />
    <PackageReference Include="NUnit.Analyzers" PrivateAssets="all" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="../../src/Orders/Orders.csproj" />
    <Using Include="NUnit.Framework" />
  </ItemGroup>
</Project>
```

```csharp
// file: testing/tests/Orders.NUnit/OrderTests.cs
namespace Orders.NUnit;

[TestFixture]
public class OrderTests
{
    private static readonly DateTimeOffset Now = new(2026, 12, 8, 10, 0, 0, TimeSpan.Zero);
    private Order _order = null!;

    [OneTimeSetUp] public void BeforeAll() => TestContext.Progress.WriteLine("once per fixture");

    [SetUp]
    public void BeforeEach() => _order = Order.Create(Guid.NewGuid(), [new OrderItem("A-1", 2, 10m)], Now);

    [Test]
    public void New_order_sums_its_items()
    {
        Assert.That(_order.Status, Is.EqualTo(OrderStatus.New));
        Assert.That(_order.Total, Is.EqualTo(20m));
        Assert.That(_order.Items, Has.Count.EqualTo(1).And.All.Property(nameof(OrderItem.Quantity)).GreaterThan(0));
    }

    [Test, Category("Rules")]
    public void Paying_twice_is_rejected()
    {
        _order.MarkPaid(Now);
        var ex = Assert.Throws<InvalidOperationException>(() => _order.MarkPaid(Now));
        Assert.That(ex.Message, Does.Contain("status Paid"));
    }

    [TestCase(9, ExpectedResult = 0)]
    [TestCase(10, ExpectedResult = 5)]
    [TestCase(50, ExpectedResult = 10)]
    [TestCase(100, ExpectedResult = 15)]
    public int Volume_discount(int quantity) => Pricing.VolumeDiscountPercent(quantity);

    [TestCaseSource(nameof(DiscountCases))]
    public void Discount_rounds_to_cents(decimal amount, int percent, decimal expected) =>
        Assert.That(Pricing.ApplyDiscount(amount, percent), Is.EqualTo(expected));

    private static IEnumerable<TestCaseData> DiscountCases()
    {
        yield return new TestCaseData(100m, 10, 90m);
        yield return new TestCaseData(19.99m, 15, 16.99m);
        yield return new TestCaseData(0.05m, 50, 0.03m);
    }

    [Test]
    public async Task Async_assertions_must_be_awaited()
    {
        var repo = new InMemoryOrderRepository();
        await repo.AddAsync(_order, CancellationToken.None);
        // NUnit 5: Assert.ThrowsAsync returns a Task and must be awaited
        await Assert.ThrowsAsync<ArgumentException>(() => repo.AddAsync(_order, CancellationToken.None));
    }

    [Test]
    public void Multiple_assertions_report_every_failure()
    {
        Assert.Multiple(() =>
        {
            Assert.That(_order.Total, Is.Positive);
            Assert.That(_order.PaidAt, Is.Null);
        });
    }
}
```

```console
$ cd testing/tests/Orders.NUnit
$ dotnet test --output Detailed | grep -E "^(passed|failed) |^  (total|failed)" | sed 's/ ([0-9]*ms)$//' | sort
  failed: 0
  total: 11
passed Async_assertions_must_be_awaited
passed Discount_rounds_to_cents(0.05m,50,0.03m)
passed Discount_rounds_to_cents(100m,10,90m)
passed Discount_rounds_to_cents(19.99m,15,16.99m)
passed Multiple_assertions_report_every_failure
passed New_order_sums_its_items
passed Paying_twice_is_rejected
passed Volume_discount(10)
passed Volume_discount(100)
passed Volume_discount(50)
passed Volume_discount(9)
$ dotnet test --filter "TestCategory=Rules" | grep -E "^  total"
  total: 1
```

NUnit notes:

- **One instance per fixture** by default: fields are shared across the tests of a class, so reset them in `[SetUp]` (as above) — or opt into xUnit-like behavior with `[FixtureLifeCycle(LifeCycle.InstancePerTestCase)]`.
- The **constraint model** (`Assert.That(actual, Is.EqualTo(expected))`) is the main style. In NUnit 4.0 the classic `Assert.AreEqual` family moved to `ClassicAssert` (namespace `NUnit.Framework.Legacy`); NUnit 4.5+ with C# 14 makes most of them usable on `Assert` again through extension members.
- In NUnit 5, `Assert.ThrowsAsync`, `CatchAsync` and `DoesNotThrowAsync` return a `Task` that **must be awaited** (NUnit 4 blocked synchronously).
- Parallelism is opt-in: `[Parallelizable(ParallelScope.All)]`, `[assembly: LevelOfParallelism(4)]`.

### 8.3 Translation table

| Concept | xUnit v3 | MSTest 4 | NUnit 4/5 | JUnit 5 |
|---|---|---|---|---|
| Test | `[Fact]` | `[TestMethod]` | `[Test]` | `@Test` |
| Parameterized | `[Theory]` + `[InlineData]` | `[TestMethod]` + `[DataRow]` | `[TestCase]` | `@ParameterizedTest` + `@ValueSource/@CsvSource` |
| Data from a member | `[MemberData]`, `TheoryData<>` | `[DynamicData]` | `[TestCaseSource]` | `@MethodSource` |
| Per-test setup / teardown | Constructor / `Dispose`, `IAsyncLifetime` | `[TestInitialize]` / `[TestCleanup]` | `[SetUp]` / `[TearDown]` | `@BeforeEach` / `@AfterEach` |
| Per-class setup | `IClassFixture<T>` | `[ClassInitialize]` (static) | `[OneTimeSetUp]` | `@BeforeAll` |
| Per-assembly setup | `[assembly: AssemblyFixture]` | `[AssemblyInitialize]` | `[SetUpFixture]` | `@Suite` / extensions |
| Instance per test | Yes | Yes | No (per fixture, configurable) | Yes (default) |
| Categories | `[Trait("Category", "X")]` | `[TestCategory("X")]` | `[Category("X")]` | `@Tag("X")` |
| Skip | `[Fact(Skip = "...")]`, `Assert.Skip` | `[Ignore("...")]`, `Assert.Inconclusive` | `[Ignore("...")]`, `Assert.Ignore` | `@Disabled`, `Assumptions` |
| Expected exception | `Assert.Throws<T>` | `Assert.ThrowsExactly<T>` | `Assert.Throws<T>` | `assertThrows` |
| Output | `ITestOutputHelper` | `TestContext.WriteLine` | `TestContext.Out` / `Progress` | `TestReporter` |
| Timeout | `[Fact(Timeout = ms)]` | `[Timeout(ms)]` | `[CancelAfter(ms)]` / `[Timeout]` | `@Timeout` |
| Parallel by default | Yes (between classes) | No | No | No |


## 9. Microsoft.Testing.Platform vs VSTest

### 9.1 Two platforms

**VSTest** (2016) is the platform behind the classic `dotnet test` and Visual Studio's Test Explorer. A VSTest test project is a *library*; `dotnet test` starts a separate host process (`testhost`), loads an *adapter* (`xunit.runner.visualstudio`, `MSTest.TestAdapter`, `NUnit3TestAdapter`) and the `Microsoft.NET.Test.Sdk` package, and the adapter finds and runs the tests. Data collectors (coverage, blame/hang dumps) and loggers (`--logger trx`) plug into this pipeline.

**Microsoft.Testing.Platform** (MTP, 2024) turns each test project into a normal **executable** that contains the platform. It runs anywhere a .NET app runs (`dotnet run`, `./Tests`, in a container), starts faster, has no separate host, and is extended by NuGet packages (TRX reports, code coverage, crash and hang dumps, retries, OpenTelemetry). MTP v2 is the current version (2.5.3); xUnit v3 4.x, MSTest 4 and NUnit with `EnableNUnitRunner` build on it.

| | VSTest | Microsoft.Testing.Platform |
|---|---|---|
| Test project output | Library | Executable (`OutputType=Exe`) |
| Packages | `Microsoft.NET.Test.Sdk` + framework adapter | The framework package only (it includes the platform) |
| Run without `dotnet test` | `dotnet vstest Tests.dll` | `dotnet run`, `./Tests`, `dotnet Tests.dll` |
| Reports | `--logger trx`, `--logger "junit"` (extra package) | `--report-trx` (`Microsoft.Testing.Extensions.TrxReport`), framework-specific reports |
| Coverage | `--collect "XPlat Code Coverage"` (coverlet.collector) or `--collect "Code Coverage"` | `--coverage` (`Microsoft.Testing.Extensions.CodeCoverage`) or `--coverlet` (`coverlet.MTP`) |
| Hang/crash dumps | `--blame-hang-timeout 5m` | `--hangdump --hangdump-timeout 5m` (`Microsoft.Testing.Extensions.HangDump`), `--crashdump` |
| Settings file | `.runsettings` | `testconfig.json` (and `.runsettings` for MSTest compatibility) |
| `dotnet test` default in .NET 11 | **Yes** | Opt in through `global.json` |

### 9.2 How `dotnet test` picks a platform

- **.NET 10 SDK and later**: `dotnet test` uses VSTest unless `global.json` contains `"test": { "runner": "Microsoft.Testing.Platform" }` (or, from .NET 11, the variable `DOTNET_TEST_RUNNER=Microsoft.Testing.Platform` is set). In MTP mode every test project in the run must be an MTP project, and the CLI syntax changes: `--project`/`--solution` options instead of a positional path, platform options directly on the command line (no `--` needed).
- **.NET 9 SDK and earlier** had no MTP mode in `dotnet test`. Projects set `<TestingPlatformDotnetTestSupport>true</TestingPlatformDotnetTestSupport>` to run MTP *through* the VSTest bridge, and platform options had to follow `--` (`dotnet test -- --report-trx`). That bridge is not supported by MTP v2 on the .NET 10+ SDK — which is exactly the error we hit in section [4.1](#41-the-first-run-fails--on-purpose).

With everything opted in, one command runs all test projects of the solution (in parallel, one process each):

```xml
<!-- file: testing/Orders.slnx -->
<Solution>
  <Folder Name="/src/">
    <Project Path="src/Orders/Orders.csproj" />
  </Folder>
  <Folder Name="/tests/">
    <Project Path="tests/Orders.Tests/Orders.Tests.csproj" />
    <Project Path="tests/Orders.MSTest/Orders.MSTest.csproj" />
    <Project Path="tests/Orders.NUnit/Orders.NUnit.csproj" />
  </Folder>
</Solution>
```

```console
$ cd testing
$ dotnet test > run.txt; grep -oE "[A-Za-z.]+\.dll \(net11.0\|x64\) (passed|failed) \[[^]]*\]" run.txt | sort -u
Orders.MSTest.dll (net11.0|x64) passed [+11/x0/?0]
Orders.NUnit.dll (net11.0|x64) passed [+11/x0/?0]
Orders.Tests.dll (net11.0|x64) passed [+47/x0/?4]
$ grep -E "^(skipped|  total|  skipped)" run.txt | sort
  skipped: 4
  total: 73
skipped Orders.Tests.SkipTests.Dynamically_skipped
skipped Orders.Tests.SkipTests.Only_runs_when_asked_explicitly
skipped Orders.Tests.SkipTests.Statically_skipped
skipped Orders.Tests.TheoryDataTests.Cancel_depends_on_status(status: Cancelled, allowed: False)
```

The `[+47/x0/?4]` notation is MTP's per-module summary: passed / failed / skipped. Skipped tests are always listed with their reason, so a skip never goes unnoticed.

### 9.3 Configuration with `testconfig.json`

MTP reads `<TestProject>.testconfig.json` (or a `testconfig.json` in the project, copied to the output) for platform settings and framework settings that would otherwise be command-line options:

```json
{
  "platformOptions": {
    "resultDirectory": "./TestResults"
  },
  "xUnit": {
    "parallelMode": "collections",
    "longRunningTestSeconds": 30
  }
}
```

(Shown, not used in this guide's projects.) Command-line options win over the file, and the file wins over defaults.

### 9.4 If you are still on VSTest

Plenty of repositories are, and it works. A VSTest-era xUnit v3 project needs `Microsoft.NET.Test.Sdk` and `xunit.runner.visualstudio`, and must not use xUnit 4.x's MTP v2 integration through the bridge; pin the `xunit.v3` package to a 3.x version or reference `xunit.v3.mtp-off`. Typical VSTest commands, for recognition:

```console
$ # skip-test
$ dotnet test Orders.sln --filter "FullyQualifiedName~Orders&Category!=Slow"
$ dotnet test --logger "trx;LogFileName=results.trx" --results-directory ./TestResults
$ dotnet test --collect "XPlat Code Coverage"            # coverlet.collector
$ dotnet test --blame-hang-timeout 5m --blame-crash
$ dotnet test -- RunConfiguration.MaxCpuCount=1 xUnit.MaxParallelThreads=2
$ dotnet test --settings ci.runsettings
```

Not run here: the guide's repository uses MTP mode, in which these VSTest options are rejected. Migration checklist: upgrade the framework packages, add `global.json` with the MTP runner, remove `Microsoft.NET.Test.Sdk` and VSTest adapters (unless an old tool needs them), replace `--logger`/`--collect` with the MTP extension options, and replace `.runsettings` with `testconfig.json` where needed.


## 10. Assertions: built-in, Shouldly, AwesomeAssertions and FluentAssertions

Third-party assertion libraries make tests read like sentences and, more importantly, produce **failure messages that explain themselves**. The choice in 2026 is shaped by licensing:

| Library | Style | License (December 2026) |
|---|---|---|
| Built-in (`Assert.*`) | `Assert.Equal(expected, actual)` | Part of each framework |
| **Shouldly** 4.3.0 | `actual.ShouldBe(expected)` | BSD-3, free |
| **AwesomeAssertions** 9.6.0 | `actual.Should().Be(expected)` | Apache 2.0, free; a community fork of FluentAssertions 7 |
| **FluentAssertions** 8.x | `actual.Should().Be(expected)` | Since **v8 (January 2025)** under the commercial **Xceed** license: free for non-commercial use, paid per developer for commercial use. Version 7.x stays Apache 2.0 |

If you have FluentAssertions 6 or 7 in a commercial code base, do not upgrade to 8 by accident (pin `[7.0,8.0)` or switch to AwesomeAssertions, which is API-compatible with FluentAssertions 7: mostly a namespace change from `FluentAssertions` to `AwesomeAssertions`).

The same checks, three ways:

```csharp
// file: testing/tests/Orders.Tests/AssertionStyleTests.cs
using AwesomeAssertions;
using Shouldly;

namespace Orders.Tests;

public class AssertionStyleTests
{
    private static readonly DateTimeOffset Now = new(2026, 12, 8, 10, 0, 0, TimeSpan.Zero);
    private readonly Order _order = Order.Create(Guid.NewGuid(),
        [new OrderItem("A-1", 2, 10m), new OrderItem("B-7", 1, 5m)], Now);

    [Fact]
    public void Builtin()
    {
        Assert.Equal(25m, _order.Total);
        Assert.Equal(["A-1", "B-7"], _order.Items.Select(i => i.Sku));
        var ex = Assert.Throws<InvalidOperationException>(_order.Ship);
        Assert.Contains("New", ex.Message);
    }

    [Fact]
    public void Shouldly_style()
    {
        _order.Total.ShouldBe(25m);
        _order.Items.Select(i => i.Sku).ShouldBe(["A-1", "B-7"]);
        _order.Status.ShouldBe(OrderStatus.New);
        Should.Throw<InvalidOperationException>(_order.Ship).Message.ShouldContain("New");
    }

    [Fact]
    public void AwesomeAssertions_style()
    {
        _order.Total.Should().Be(25m);
        _order.Items.Should().HaveCount(2).And.OnlyContain(i => i.Quantity > 0);
        _order.ToResponse().Should().BeEquivalentTo(new { Status = OrderStatus.New, Total = 25m });
        _order.Invoking(o => o.Ship()).Should().Throw<InvalidOperationException>().WithMessage("*status New*");
        _order.CreatedAt.Should().BeCloseTo(Now, TimeSpan.FromSeconds(1));
    }
}
```

The real difference is in the failure messages. A deliberately failing copy of each style, run once:

```csharp
// file: testing/tests/Orders.Tests/FailureMessageTests.cs
using AwesomeAssertions;
using Shouldly;

namespace Orders.Tests;

public class FailureMessageTests
{
    private readonly int[] _quantities = [2, 1, 5];

    [Fact] public void Builtin() => Assert.Equal([2, 1, 4], _quantities);
    [Fact] public void Shouldly() => _quantities.ShouldBe([2, 1, 4]);
    [Fact] public void Awesome() => _quantities.Should().Equal([2, 1, 4]);
}
```

```console
$ cd testing
$ dotnet test --filter-class "*FailureMessageTests" > failures.txt
$ grep -A6 "^failed .*\.Builtin" failures.txt | grep -vE "^failed|^\s+at |from "
  Assert.Equal() Failure: Collections differ
                   ↓ (pos 2)
  Expected: [2, 1, 4]
  Actual:   [2, 1, 5]
                   ↑ (pos 2)
$ grep -A6 "^failed .*\.Shouldly" failures.txt | grep -vE "^failed|^\s+at |from "
  Shouldly.ShouldAssertException : [Fact] public void Shouldly_quantities
      should be
  [2, 1, 4]
      but was
  [2, 1, 5]
$ grep -A2 "^failed .*\.Awesome" failures.txt | grep -vE "^failed|^\s+at |from "
  Expected _quantities to be equal to {2, 1, 4}, but {2, 1, 5} differs at index 2.
```

```csharp
// file: testing/tests/Orders.Tests/FailureMessageTests.cs
// (deleted: the failing examples above were only for the output)
namespace Orders.Tests;
```

Shouldly tries to include the *source expression* in its message by reading the test's source file at runtime (through the PDB). Here it got confused — `[Fact] public void Shouldly_quantities` — because the whole test is on one line together with the attribute; in a normal multi-line test it prints `_quantities should be [2, 1, 4] but was [2, 1, 5]`. Built-in xUnit marks the differing position, and AwesomeAssertions also names the variable (`_quantities`) and reports the index that differs. AwesomeAssertions/FluentAssertions have the richest API for object graphs (`BeEquivalentTo` with options to exclude members, compare by members, ordering), collections, dates, exceptions and async code. Built-in assertions are perfectly fine for small projects and have no extra dependency.

## 11. Test doubles: dummies, stubs, fakes, spies and mocks

A **test double** replaces a real dependency in a test. Gerard Meszaros' names (used by Martin Fowler and most books) describe *what the double does*:

| Kind | What it does | Example in the orders service |
|---|---|---|
| **Dummy** | Passed only to fill a parameter, never used | `NullLogger<OrderService>.Instance` |
| **Stub** | Returns canned answers | `IPaymentGateway` that always returns `Succeeded = true` |
| **Fake** | A working, simplified implementation | `InMemoryOrderRepository`, `FakeTimeProvider`, `FakeLogger` |
| **Spy** | A stub that also records how it was called, checked afterwards | A list of published `OrderPlaced` events |
| **Mock** | Pre-programmed with *expectations*; the test verifies that calls happened | "`ChargeAsync` was called exactly once with amount 25" |

Mocking libraries (NSubstitute, Moq, FakeItEasy) create stubs, spies and mocks at runtime from interfaces. Rules of thumb:

- **Prefer fakes for things you own and that have state** (repositories, clocks, caches): tests stay readable and do not break when you refactor *how* the code calls them.
- **Use a mocking library at boundaries** (payment provider, message bus, email): there you care *that* a call happened with the right data.
- **Verify behavior, not implementation**: assert on outcomes (status, saved data, published events). Verifying every internal call makes tests brittle.
- **Don't mock types you don't own** (e.g. `HttpClient`, `DbContext`): wrap them behind your own interface, or use a fake at their extension point (`HttpMessageHandler`, section [16](#16-testing-http-clients-with-a-fake-httpmessagehandler); a real database, section [19](#19-database-tests-with-testcontainers-and-respawn)).
- Mocking libraries can only intercept **interfaces and virtual members**; that is one reason .NET code depends on interfaces at boundaries.

## 12. Mocking with NSubstitute

**NSubstitute** (6.2.0, BSD-3) has the most natural syntax: a substitute *is* the interface, and you configure it by calling it.

```csharp
// file: testing/tests/Orders.Tests/OrderServiceTests.cs
using Microsoft.Extensions.Logging.Abstractions;
using Microsoft.Extensions.Time.Testing;
using NSubstitute;
using NSubstitute.ExceptionExtensions;
using Shouldly;

namespace Orders.Tests;

public class OrderServiceTests
{
    private readonly InMemoryOrderRepository _repository = new();                    // fake
    private readonly IPaymentGateway _payments = Substitute.For<IPaymentGateway>();   // stub/mock
    private readonly IEventPublisher _events = Substitute.For<IEventPublisher>();     // mock
    private readonly FakeTimeProvider _clock = new(new DateTimeOffset(2026, 12, 8, 10, 0, 0, TimeSpan.Zero));
    private readonly OrderService _service;
    private readonly CancellationToken _ct = TestContext.Current.CancellationToken;

    public OrderServiceTests() =>
        _service = new OrderService(_repository, _payments, _events, _clock, NullLogger<OrderService>.Instance);

    private static CreateOrderRequest Request(params (string Sku, int Qty, decimal Price)[] items) =>
        new(Guid.NewGuid(), items.Select(i => new OrderItemRequest(i.Sku, i.Qty, i.Price)).ToList());

    [Fact]
    public async Task Place_saves_the_order_and_publishes_OrderPlaced()
    {
        var response = await _service.PlaceAsync(Request(("A-1", 2, 10m)), _ct);

        response.Total.ShouldBe(20m);
        (await _repository.FindAsync(response.Id, _ct)).ShouldNotBeNull();
        await _events.Received(1).PublishAsync(
            Arg.Is<OrderPlaced>(e => e.OrderId == response.Id && e.Total == 20m), Arg.Any<CancellationToken>());
    }

    [Fact]
    public async Task Pay_charges_the_total_and_marks_the_order_paid()
    {
        var placed = await _service.PlaceAsync(Request(("A-1", 2, 10m), ("B-7", 1, 5m)), _ct);
        _payments.ChargeAsync(placed.Id, 25m, Arg.Any<CancellationToken>())
                 .Returns(new PaymentResult(true, "tx-42"));

        var paid = await _service.PayAsync(placed.Id, _ct);

        paid!.Status.ShouldBe(OrderStatus.Paid);
        await _payments.Received(1).ChargeAsync(placed.Id, 25m, Arg.Any<CancellationToken>());
    }

    [Fact]
    public async Task Failed_payment_throws_and_leaves_the_order_New()
    {
        var placed = await _service.PlaceAsync(Request(("A-1", 1, 10m)), _ct);
        _payments.ChargeAsync(Arg.Any<Guid>(), Arg.Any<decimal>(), Arg.Any<CancellationToken>())
                 .Returns(new PaymentResult(false, Error: "card declined"));

        var ex = await Should.ThrowAsync<PaymentFailedException>(() => _service.PayAsync(placed.Id, _ct));

        ex.Reason.ShouldBe("card declined");
        (await _repository.FindAsync(placed.Id, _ct))!.Status.ShouldBe(OrderStatus.New);
    }

    [Fact]
    public async Task Gateway_exceptions_propagate()
    {
        var placed = await _service.PlaceAsync(Request(("A-1", 1, 10m)), _ct);
        _payments.ChargeAsync(Arg.Any<Guid>(), Arg.Any<decimal>(), Arg.Any<CancellationToken>())
                 .ThrowsAsync(new TimeoutException("gateway timeout"));

        await Should.ThrowAsync<TimeoutException>(() => _service.PayAsync(placed.Id, _ct));
    }

    [Fact]
    public async Task Paying_an_unknown_order_returns_null_and_never_charges()
    {
        var result = await _service.PayAsync(Guid.NewGuid(), _ct);

        result.ShouldBeNull();
        await _payments.DidNotReceive().ChargeAsync(Arg.Any<Guid>(), Arg.Any<decimal>(), Arg.Any<CancellationToken>());
    }

    [Fact]
    public async Task Capturing_arguments_with_a_spy()
    {
        var published = new List<OrderPlaced>();
        await _events.PublishAsync(Arg.Do<OrderPlaced>(published.Add), Arg.Any<CancellationToken>());

        await _service.PlaceAsync(Request(("A-1", 1, 1m)), _ct);
        await _service.PlaceAsync(Request(("B-7", 3, 2m)), _ct);

        published.Select(e => e.Total).ShouldBe([1m, 6m]);
    }

    [Fact]
    public async Task Successive_return_values()
    {
        var placed = await _service.PlaceAsync(Request(("A-1", 1, 10m)), _ct);
        _payments.ChargeAsync(Arg.Any<Guid>(), Arg.Any<decimal>(), Arg.Any<CancellationToken>()).Returns(
            new PaymentResult(false, Error: "try again"),
            new PaymentResult(true, "tx-2"));

        await Should.ThrowAsync<PaymentFailedException>(() => _service.PayAsync(placed.Id, _ct));
        (await _service.PayAsync(placed.Id, _ct))!.Status.ShouldBe(OrderStatus.Paid);
    }
}
```

NSubstitute cheat sheet:

| Need | Syntax |
|---|---|
| Create | `Substitute.For<IFoo>()`, `Substitute.For<IFoo, IBar>()`, `Substitute.ForPartsOf<Concrete>()` (real virtual members unless configured) |
| Return a value | `sub.Method(args).Returns(value)`; several values in sequence `.Returns(a, b, c)`; computed `.Returns(ci => ci.Arg<int>() * 2)` |
| Any argument | `Arg.Any<T>()`, `Arg.Is<T>(predicate)`, or `ReturnsForAnyArgs(...)` with `default` placeholders (but the xUnit analyzer **xUnit1051** flags a `default` `CancellationToken` even in a mock setup, so prefer `Arg.Any<CancellationToken>()`) |
| Throw | `.Throws(ex)`, `.ThrowsAsync(ex)` (`using NSubstitute.ExceptionExtensions;`) |
| Verify | `sub.Received(n).Method(args)`, `DidNotReceive()`, `ReceivedWithAnyArgs()`, `Received.InOrder(() => {...})` |
| Capture | `Arg.Do<T>(x => list.Add(x))` in the configuration call, or `sub.ReceivedCalls()` |
| Async | `Task`/`ValueTask` return values are wrapped automatically: `.Returns(value)` works for `Task<T>` |

Pitfalls the **NSubstitute.Analyzers** package catches at compile time: configuring a non-virtual member of a class (silently ignored at runtime, analyzer NS1000), using `Arg` matchers outside a configuration or verification call (NS1001), and `Received()` without a following call.

## 13. Moq and FakeItEasy

**Moq** (4.21.0) is the most downloaded .NET mocking library and appears in most existing code bases. You configure a `Mock<T>` and pass `mock.Object` to the code under test:

```csharp
// file: testing/tests/Orders.Tests/MoqTests.cs
using Microsoft.Extensions.Logging.Abstractions;
using Microsoft.Extensions.Time.Testing;
using Moq;

namespace Orders.Tests;

public class MoqTests
{
    private readonly CancellationToken _ct = TestContext.Current.CancellationToken;
    private static readonly CreateOrderRequest Request = new(Guid.NewGuid(), [new OrderItemRequest("A-1", 2, 10m)]);

    [Fact]
    public async Task Pay_with_Moq()
    {
        var payments = new Mock<IPaymentGateway>(MockBehavior.Strict);   // Strict: unconfigured calls throw
        payments.Setup(p => p.ChargeAsync(It.IsAny<Guid>(), 20m, It.IsAny<CancellationToken>()))
                .ReturnsAsync(new PaymentResult(true, "tx-1"));
        var events = new Mock<IEventPublisher>();                         // Loose (default): returns defaults

        var service = new OrderService(new InMemoryOrderRepository(), payments.Object, events.Object,
            new FakeTimeProvider(), NullLogger<OrderService>.Instance);
        var placed = await service.PlaceAsync(Request, _ct);
        await service.PayAsync(placed.Id, _ct);

        payments.Verify(p => p.ChargeAsync(placed.Id, 20m, It.IsAny<CancellationToken>()), Times.Once);
        events.Verify(e => e.PublishAsync(It.Is<OrderPlaced>(x => x.Total == 20m), It.IsAny<CancellationToken>()), Times.Once);
    }
}
```

**FakeItEasy** (9.0.1) uses one entry point, `A`, for everything:

```csharp
// file: testing/tests/Orders.Tests/FakeItEasyTests.cs
using FakeItEasy;
using Microsoft.Extensions.Logging.Abstractions;
using Microsoft.Extensions.Time.Testing;

namespace Orders.Tests;

public class FakeItEasyTests
{
    private readonly CancellationToken _ct = TestContext.Current.CancellationToken;
    private static readonly CreateOrderRequest Request = new(Guid.NewGuid(), [new OrderItemRequest("A-1", 2, 10m)]);

    [Fact]
    public async Task Pay_with_FakeItEasy()
    {
        var payments = A.Fake<IPaymentGateway>();
        A.CallTo(() => payments.ChargeAsync(A<Guid>._, 20m, A<CancellationToken>._))
         .Returns(new PaymentResult(true, "tx-1"));
        var events = A.Fake<IEventPublisher>();

        var service = new OrderService(new InMemoryOrderRepository(), payments, events,
            new FakeTimeProvider(), NullLogger<OrderService>.Instance);
        var placed = await service.PlaceAsync(Request, _ct);
        await service.PayAsync(placed.Id, _ct);

        A.CallTo(() => payments.ChargeAsync(placed.Id, 20m, A<CancellationToken>._)).MustHaveHappenedOnceExactly();
        A.CallTo(() => events.PublishAsync(A<OrderPlaced>.That.Matches(x => x.Total == 20m), A<CancellationToken>._))
         .MustHaveHappenedOnceExactly();
    }
}
```

Both libraries define a `Times` type, so keep Moq and FakeItEasy tests in separate files (or alias one), as above. In practice, a project picks one mocking library.

```console
$ cd testing
$ dotnet test --filter-class "*OrderServiceTests" --filter-class "*MoqTests" --filter-class "*FakeItEasyTests" | grep -E "^  (total|failed)"
  total: 9
  failed: 0
```


| | NSubstitute | Moq | FakeItEasy |
|---|---|---|---|
| Create | `Substitute.For<T>()` | `new Mock<T>()` → `.Object` | `A.Fake<T>()` |
| Configure | `sub.M(1).Returns(x)` | `mock.Setup(m => m.M(1)).Returns(x)` | `A.CallTo(() => f.M(1)).Returns(x)` |
| Any arg | `Arg.Any<int>()` | `It.IsAny<int>()` | `A<int>._` / `A<int>.Ignored` |
| Verify | `sub.Received(1).M(1)` | `mock.Verify(m => m.M(1), Times.Once)` | `A.CallTo(...).MustHaveHappenedOnceExactly()` |
| Strict mode | No | `MockBehavior.Strict` | `A.Fake<T>(o => o.Strict())` |
| License | BSD-3 | BSD-3 | MIT |

**The Moq SponsorLink episode.** In August 2023 Moq **4.20.0** shipped with *SponsorLink*, a build-time component that read the developer's git email address, hashed it and checked it against an online list of GitHub sponsors, printing a message to non-sponsors. Many companies saw this as collecting personal data without consent; some banned Moq. Within days, **4.20.2** removed SponsorLink (4.20.0–4.20.2 are now unlisted on nuget.org), and later versions (4.20.69+, current 4.21.0) do not contain it. Moq is safe to use today, but the episode is why many teams moved to NSubstitute or FakeItEasy, and why it is worth checking what a package's `build/` targets run on your machine.


## 14. Testing time with FakeTimeProvider

Code that calls `DateTime.UtcNow`, `Task.Delay` or creates timers directly is hard to test: you either wait for real time to pass (slow, flaky) or cannot test it at all. Since .NET 8 the base class library has an abstraction, **`TimeProvider`** ([guide 02](02-base-class-library.md)): production code receives `TimeProvider.System`, tests use **`FakeTimeProvider`** from `Microsoft.Extensions.TimeProvider.Testing` (11.0.1). It is the .NET counterpart of injecting a `java.time.Clock`.

`FakeTimeProvider` starts at a fixed instant (by default 2000-01-01 UTC, or the value you pass), and time moves **only when the test says so**: `Advance(TimeSpan)`, `SetUtcNow(DateTimeOffset)`, or automatically by `AutoAdvanceAmount` on every read. Timers and delays created through it fire when the fake time reaches their due time.

```csharp
// file: testing/tests/Orders.Tests/TimeTests.cs
using Microsoft.Extensions.Logging.Abstractions;
using Microsoft.Extensions.Time.Testing;
using NSubstitute;
using Shouldly;

namespace Orders.Tests;

public class TimeTests
{
    private readonly CancellationToken _ct = TestContext.Current.CancellationToken;
    private readonly FakeTimeProvider _clock = new(new DateTimeOffset(2026, 12, 8, 9, 0, 0, TimeSpan.Zero));
    private readonly InMemoryOrderRepository _repository = new();
    private readonly OrderService _service;

    public TimeTests() => _service = new OrderService(_repository, Substitute.For<IPaymentGateway>(),
        Substitute.For<IEventPublisher>(), _clock, NullLogger<OrderService>.Instance);

    private Task<OrderResponse> Place() =>
        _service.PlaceAsync(new(Guid.NewGuid(), [new OrderItemRequest("A-1", 1, 10m)]), _ct);

    [Fact]
    public async Task Orders_record_the_fake_time()
    {
        var order = await Place();
        order.CreatedAt.ShouldBe(new DateTimeOffset(2026, 12, 8, 9, 0, 0, TimeSpan.Zero));
    }

    [Fact]
    public async Task Unpaid_orders_expire_after_the_payment_window()
    {
        var old = await Place();
        _clock.Advance(TimeSpan.FromMinutes(20));
        var recent = await Place();

        _clock.Advance(TimeSpan.FromMinutes(11));             // old: 31 min, recent: 11 min
        var cancelled = await _service.CancelExpiredAsync(_ct);

        cancelled.ShouldBe(1);
        (await _repository.FindAsync(old.Id, _ct))!.Status.ShouldBe(OrderStatus.Cancelled);
        (await _repository.FindAsync(recent.Id, _ct))!.Status.ShouldBe(OrderStatus.New);
    }

    [Fact]
    public async Task Exactly_at_the_boundary_nothing_expires()
    {
        await Place();
        _clock.Advance(OrderService.PaymentWindow);           // exactly 30 minutes: "older than" is strict
        (await _service.CancelExpiredAsync(_ct)).ShouldBe(0);
        _clock.Advance(TimeSpan.FromTicks(1));
        (await _service.CancelExpiredAsync(_ct)).ShouldBe(1);
    }

    [Fact]
    public async Task Delays_complete_when_fake_time_advances()
    {
        var delay = Task.Delay(TimeSpan.FromHours(1), _clock, _ct);   // TimeProvider-aware overload
        delay.IsCompleted.ShouldBeFalse();

        _clock.Advance(TimeSpan.FromMinutes(59));
        delay.IsCompleted.ShouldBeFalse();

        _clock.Advance(TimeSpan.FromMinutes(1));
        await delay;                                                  // completes immediately, no real waiting
    }

    [Fact]
    public void Periodic_timers_fire_once_per_period()
    {
        var ticks = 0;
        using var timer = _clock.CreateTimer(_ => ticks++, null, TimeSpan.FromSeconds(10), TimeSpan.FromSeconds(10));

        _clock.Advance(TimeSpan.FromSeconds(35));
        ticks.ShouldBe(3);
    }
}
```

```console
$ cd testing
$ dotnet test --filter-class "*TimeTests" | grep -E "^  (total|failed)|duration"
  total: 5
  failed: 0
  duration: <any>
```

The expiry tests cover 31 minutes of business time in a few milliseconds of real time, and the boundary test checks an exact tick — something impossible with the real clock. To make code testable this way, inject `TimeProvider` (register `TimeProvider.System` as a singleton in DI) and use the `TimeProvider` overloads: `timeProvider.GetUtcNow()`, `Task.Delay(span, timeProvider)`, `timeProvider.CreateTimer(...)`, `new PeriodicTimer(period, timeProvider)`, `CancellationTokenSource(delay, timeProvider)`, `Task.WaitAsync(timeout, timeProvider)`.

## 15. Testing logging with FakeLogger

Sometimes a log line is a requirement (an audit trail, an alert that operations rely on). `Microsoft.Extensions.Diagnostics.Testing` (11.0.1) provides **`FakeLogger<T>`**, an `ILogger<T>` that records every entry, including the structured properties of the message template:

```csharp
// file: testing/tests/Orders.Tests/LoggingTests.cs
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Logging.Testing;
using Microsoft.Extensions.Time.Testing;
using NSubstitute;
using Shouldly;

namespace Orders.Tests;

public class LoggingTests
{
    private readonly CancellationToken _ct = TestContext.Current.CancellationToken;

    [Fact]
    public async Task A_failed_payment_is_logged_as_a_warning_with_the_order_id()
    {
        var logger = new FakeLogger<OrderService>();
        var payments = Substitute.For<IPaymentGateway>();
        payments.ChargeAsync(Arg.Any<Guid>(), Arg.Any<decimal>(), Arg.Any<CancellationToken>())
                .Returns(new PaymentResult(false, Error: "insufficient funds"));
        var service = new OrderService(new InMemoryOrderRepository(), payments,
            Substitute.For<IEventPublisher>(), new FakeTimeProvider(), logger);
        var order = await service.PlaceAsync(new(Guid.NewGuid(), [new OrderItemRequest("A-1", 1, 10m)]), _ct);

        await Should.ThrowAsync<PaymentFailedException>(() => service.PayAsync(order.Id, _ct));

        var warning = logger.Collector.GetSnapshot().Single(r => r.Level == LogLevel.Warning);
        warning.Message.ShouldBe($"Payment for order {order.Id} failed: insufficient funds");
        warning.GetStructuredStateValue("OrderId").ShouldBe(order.Id.ToString());
        warning.GetStructuredStateValue("Error").ShouldBe("insufficient funds");
        logger.LatestRecord.Level.ShouldBe(LogLevel.Warning);
        logger.Collector.Count.ShouldBe(2);       // "placed" (Information) + the warning
    }
}
```

```console
$ cd testing
$ dotnet test --filter-class "*LoggingTests" | grep -E "^  (total|failed)"
  total: 1
  failed: 0
```

Assert on the **structured values** (`OrderId`, `Error`) rather than only the formatted text: they are what log search tools index, and they survive wording changes. For a whole host (integration tests), register the fake with `services.AddFakeLogging()` and resolve `FakeLogCollector` from the container. For the common case where logging is irrelevant, pass `NullLogger<T>.Instance` (a dummy).

## 16. Testing HTTP clients with a fake HttpMessageHandler

`HttpClient` is a concrete class with non-virtual methods, so mocking libraries cannot intercept `GetAsync`. Its extension point is the **`HttpMessageHandler`** it sends every request through. A small fake handler gives full control over responses, without a network:

```csharp
// file: testing/tests/Orders.Tests/FakeHttpHandler.cs
using System.Net;
using System.Text;

namespace Orders.Tests;

/// <summary>Returns canned responses and records every request.</summary>
public sealed class FakeHttpHandler(Func<HttpRequestMessage, HttpResponseMessage> respond) : HttpMessageHandler
{
    public List<HttpRequestMessage> Requests { get; } = [];

    protected override Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken ct)
    {
        ct.ThrowIfCancellationRequested();
        Requests.Add(request);
        return Task.FromResult(respond(request));
    }

    public static HttpResponseMessage Json(string json, HttpStatusCode status = HttpStatusCode.OK) =>
        new(status) { Content = new StringContent(json, Encoding.UTF8, "application/json") };
}
```

```csharp
// file: testing/tests/Orders.Tests/ExchangeRateClientTests.cs
using System.Net;
using Shouldly;

namespace Orders.Tests;

public class ExchangeRateClientTests
{
    private readonly CancellationToken _ct = TestContext.Current.CancellationToken;

    private static ExchangeRateClient ClientWith(FakeHttpHandler handler) =>
        new(new HttpClient(handler) { BaseAddress = new Uri("https://rates.example.com/v1/") });

    [Fact]
    public async Task Parses_the_rate_and_calls_the_right_url()
    {
        var handler = new FakeHttpHandler(_ => FakeHttpHandler.Json("""{"from":"EUR","to":"USD","rate":1.0842}"""));

        var rate = await ClientWith(handler).GetRateAsync("EUR", "USD", _ct);

        rate.ShouldBe(1.0842m);
        var request = handler.Requests.ShouldHaveSingleItem();
        request.Method.ShouldBe(HttpMethod.Get);
        request.RequestUri!.ToString().ShouldBe("https://rates.example.com/v1/rates/EUR/USD");
    }

    [Fact]
    public async Task Unknown_currency_pair_returns_null()
    {
        var handler = new FakeHttpHandler(_ => new HttpResponseMessage(HttpStatusCode.NotFound));
        (await ClientWith(handler).GetRateAsync("EUR", "XXX", _ct)).ShouldBeNull();
    }

    [Fact]
    public async Task Server_errors_throw()
    {
        var handler = new FakeHttpHandler(_ => new HttpResponseMessage(HttpStatusCode.ServiceUnavailable));
        var ex = await Should.ThrowAsync<HttpRequestException>(() => ClientWith(handler).GetRateAsync("EUR", "USD", _ct));
        ex.StatusCode.ShouldBe(HttpStatusCode.ServiceUnavailable);
    }
}
```

```console
$ cd testing
$ dotnet test --filter-class "*ExchangeRateClientTests" | grep -E "^  (total|failed)"
  total: 3
  failed: 0
```

Alternatives: **WireMock.Net** runs a real HTTP server on localhost with request matching and recorded responses (closer to production, tests retries and timeouts over real sockets); **RichardSzalay.MockHttp** is a ready-made fluent fake handler. When the client is registered with `IHttpClientFactory` and resilience handlers ([guide 07](07-aspnet-core.md), [guide 09](09-distributed-systems-and-aspire.md)), test the policies with a handler that fails the first N calls.

## 17. Test data: builders, AutoFixture and Bogus

Tests need data. Three techniques, from explicit to generated:

### 17.1 Test data builders

A **builder** gives every test a valid object by default and lets it override only what matters for that test. The test then says *what is special* about its data:

```csharp
// file: testing/tests/Orders.Tests/OrderBuilder.cs
namespace Orders.Tests;

public sealed class OrderBuilder
{
    private Guid _customerId = Guid.Parse("11111111-1111-1111-1111-111111111111");
    private readonly List<OrderItem> _items = [];
    private DateTimeOffset _createdAt = new(2026, 12, 8, 10, 0, 0, TimeSpan.Zero);
    private OrderStatus _status = OrderStatus.New;

    public OrderBuilder ForCustomer(Guid id) { _customerId = id; return this; }
    public OrderBuilder With(string sku, int quantity = 1, decimal unitPrice = 10m) { _items.Add(new(sku, quantity, unitPrice)); return this; }
    public OrderBuilder CreatedAt(DateTimeOffset when) { _createdAt = when; return this; }
    public OrderBuilder Paid() { _status = OrderStatus.Paid; return this; }
    public OrderBuilder Shipped() { _status = OrderStatus.Shipped; return this; }

    public Order Build()
    {
        var order = Order.Create(_customerId, _items.Count > 0 ? _items : [new OrderItem("DEFAULT", 1, 10m)], _createdAt);
        if (_status >= OrderStatus.Paid) order.MarkPaid(_createdAt);
        if (_status == OrderStatus.Shipped) order.Ship();
        return order;
    }

    public static implicit operator Order(OrderBuilder b) => b.Build();
}
```

```csharp
// file: testing/tests/Orders.Tests/BuilderTests.cs
using Shouldly;

namespace Orders.Tests;

public class BuilderTests
{
    [Fact]
    public void A_shipped_order_cannot_be_cancelled()
    {
        Order order = new OrderBuilder().Shipped();                  // only the relevant detail is visible
        Should.Throw<InvalidOperationException>(order.Cancel);
    }

    [Fact]
    public void Totals_add_up()
    {
        Order order = new OrderBuilder().With("A-1", 3, 2.5m).With("B-7", 1, 0.5m);
        order.Total.ShouldBe(8m);
    }
}
```

The *Object Mother* pattern (`TestOrders.ShippedOrder()`) is the simpler cousin: a static class with named factory methods. Builders scale better when many combinations are needed.

### 17.2 AutoFixture: anonymous data

**AutoFixture** (4.18.1) creates objects with arbitrary values so that the test only specifies what matters, and the rest is "anything valid". Combined with xUnit (`AutoFixture.Xunit3`, 4.19.0) it fills theory parameters:

```csharp
// file: testing/tests/Orders.Tests/AutoFixtureTests.cs
using AutoFixture;
using AutoFixture.Xunit3;
using Shouldly;

namespace Orders.Tests;

public class AutoFixtureTests
{
    [Fact]
    public void Creates_anonymous_values()
    {
        var fixture = new Fixture();
        var request = fixture.Create<OrderItemRequest>();         // Sku = "Sku<guid>", Quantity and UnitPrice arbitrary numbers

        request.Sku.ShouldStartWith("Sku");
        request.Quantity.ShouldBeGreaterThan(0);
    }

    [Theory, AutoData]
    public void Any_order_of_positive_items_totals_their_sum(Guid customerId, string sku, byte quantity, ushort cents)
    {
        var qty = quantity + 1;                                     // AutoFixture numbers are positive, but make it explicit
        var order = Order.Create(customerId, [new OrderItem(sku, qty, cents / 100m)], DateTimeOffset.UnixEpoch);
        order.Total.ShouldBe(qty * (cents / 100m));
    }
}
```

AutoFixture shines for objects with many irrelevant constructor parameters; it can also auto-create mocks (`AutoFixture.AutoNSubstitute`). Its downside: values are random each run, so failures can be harder to reproduce, and domain rules (a quantity must be positive) are not known to it unless you add customizations.

### 17.3 Bogus: realistic fake data

**Bogus** (35.6.5) generates *realistic* data — names, addresses, emails, prices, lorem text — in many locales, ideal for seeding demo databases and for tests that print or format data. Use a **fixed seed** so the data is the same on every run:

```csharp
// file: testing/tests/Orders.Tests/BogusTests.cs
using Bogus;
using Shouldly;

namespace Orders.Tests;

public class BogusTests(ITestOutputHelper output)
{
    [Fact]
    public void Generates_repeatable_realistic_items()
    {
        var items = new Faker<OrderItemRequest>()
            .UseSeed(42)                                                      // deterministic
            .CustomInstantiator(f => new OrderItemRequest(
                Sku: f.Commerce.Ean8(),
                Quantity: f.Random.Int(1, 5),
                UnitPrice: f.Finance.Amount(1, 100)))
            .Generate(3);

        foreach (var i in items) output.WriteLine($"{i.Sku} x{i.Quantity} @ {i.UnitPrice}");
        items.ShouldAllBe(i => i.Quantity >= 1 && i.Quantity <= 5);
        items.Select(i => i.Sku).ShouldBeUnique();
    }
}
```

```console
$ cd testing
$ dotnet test --filter-class "*BuilderTests" --filter-class "*AutoFixtureTests" --filter-class "*BogusTests" --output Detailed > data.txt
$ grep -E "^(passed|failed) " data.txt | sed 's/ ([0-9]*ms)$//; s/(customerId: .*/(...)/' | sort
passed Orders.Tests.AutoFixtureTests.Any_order_of_positive_items_totals_their_sum(...)
passed Orders.Tests.AutoFixtureTests.Creates_anonymous_values
passed Orders.Tests.BogusTests.Generates_repeatable_realistic_items
passed Orders.Tests.BuilderTests.A_shipped_order_cannot_be_cancelled
passed Orders.Tests.BuilderTests.Totals_add_up
$ grep -E "^    [0-9]{8} x" data.txt
    61151277 x3 @ 18.19
    72253328 x3 @ 4.50
    85310780 x3 @ 5.37
```

The three generated items are the same on every run because of `UseSeed(42)`. Without a seed, Bogus (like AutoFixture) is random — fine for exploring, bad for reproducing a failure.


## 18. Integration tests with WebApplicationFactory

Unit tests check classes in isolation. **Integration tests** check that the pieces work together: routing, model binding, JSON serialization, dependency injection, middleware, configuration. ASP.NET Core's **`WebApplicationFactory<TEntryPoint>`** (package `Microsoft.AspNetCore.Mvc.Testing`, 11.0.0) starts your *real* `Program` in memory on a **TestServer**: no ports, no network, but the full HTTP pipeline. It is the .NET counterpart of `@SpringBootTest` with `MockMvc`/`WebTestClient`.

### 18.1 The API under test

The orders API ([guide 07](07-aspnet-core.md) builds a richer one) uses the in-memory repository unless a connection string is configured, in which case it uses EF Core with PostgreSQL (section [19](#19-database-tests-with-testcontainers-and-respawn)):

```xml
<!-- file: testing/src/Orders.Api/Orders.Api.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Web">
  <ItemGroup>
    <PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="../Orders/Orders.csproj" />
  </ItemGroup>
</Project>
```

```csharp
// file: testing/src/Orders.Api/Program.cs
using Microsoft.EntityFrameworkCore;
using Orders;
using Orders.Api;

var builder = WebApplication.CreateBuilder(args);

var connectionString = builder.Configuration.GetConnectionString("orders");
if (string.IsNullOrEmpty(connectionString))
{
    builder.Services.AddSingleton<IOrderRepository, InMemoryOrderRepository>();
}
else
{
    builder.Services.AddDbContext<OrdersDb>(o => o.UseNpgsql(connectionString));
    builder.Services.AddScoped<IOrderRepository, EfOrderRepository>();
}
builder.Services.AddSingleton(TimeProvider.System);
builder.Services.AddSingleton<IPaymentGateway, AlwaysApprovePaymentGateway>();
builder.Services.AddSingleton<IEventPublisher, LoggingEventPublisher>();
builder.Services.AddScoped<OrderService>();
builder.Services.AddProblemDetails();

var app = builder.Build();

app.MapPost("/orders", async (CreateOrderRequest request, OrderService orders, CancellationToken ct) =>
{
    try
    {
        var created = await orders.PlaceAsync(request, ct);
        return Results.Created($"/orders/{created.Id}", created);
    }
    catch (ArgumentException ex)
    {
        return Results.Problem(ex.Message, statusCode: StatusCodes.Status400BadRequest, title: "Invalid order");
    }
});

app.MapGet("/orders/{id:guid}", async (Guid id, IOrderRepository repository, CancellationToken ct) =>
    await repository.FindAsync(id, ct) is { } order ? Results.Ok(order.ToResponse()) : Results.NotFound());

app.MapPost("/orders/{id:guid}/pay", async (Guid id, OrderService orders, CancellationToken ct) =>
{
    try
    {
        return await orders.PayAsync(id, ct) is { } paid ? Results.Ok(paid) : Results.NotFound();
    }
    catch (PaymentFailedException ex)
    {
        return Results.Problem(ex.Reason, statusCode: StatusCodes.Status402PaymentRequired, title: "Payment failed");
    }
});

app.Run();
```

```csharp
// file: testing/src/Orders.Api/Infrastructure.cs
using Microsoft.EntityFrameworkCore;

namespace Orders.Api;

public sealed class AlwaysApprovePaymentGateway : IPaymentGateway
{
    public Task<PaymentResult> ChargeAsync(Guid orderId, decimal amount, CancellationToken ct) =>
        Task.FromResult(new PaymentResult(true, $"demo-{orderId:N}"));
}

public sealed class LoggingEventPublisher(ILogger<LoggingEventPublisher> log) : IEventPublisher
{
    public Task PublishAsync(OrderPlaced evt, CancellationToken ct)
    {
        log.LogInformation("Publishing OrderPlaced for {OrderId}", evt.OrderId);
        return Task.CompletedTask;
    }
}

public sealed class OrdersDb(DbContextOptions<OrdersDb> options) : DbContext(options)
{
    public DbSet<Order> Orders => Set<Order>();

    protected override void OnModelCreating(ModelBuilder model)
    {
        model.Entity<Order>(o =>
        {
            o.ToTable("orders");
            o.HasKey(x => x.Id);
            o.Property(x => x.Status).HasConversion<string>();
            o.Ignore(x => x.Total);
            o.OwnsMany(x => x.Items, i =>
            {
                i.ToJson();                       // items stored as a jsonb column
                i.Ignore(x => x.Subtotal);
            });
        });
    }
}

public sealed class EfOrderRepository(OrdersDb db) : IOrderRepository
{
    public async Task AddAsync(Order order, CancellationToken ct) => await db.Orders.AddAsync(order, ct);
    public Task<Order?> FindAsync(Guid id, CancellationToken ct) => db.Orders.FirstOrDefaultAsync(o => o.Id == id, ct);
    public async Task<IReadOnlyList<Order>> FindByStatusAsync(OrderStatus status, CancellationToken ct) =>
        await db.Orders.Where(o => o.Status == status).ToListAsync(ct);
    public Task SaveChangesAsync(CancellationToken ct) => db.SaveChangesAsync(ct);
}
```

EF Core needs a way to create `Order` objects when loading them. We give the domain class a private parameterless constructor for that purpose (EF can use private constructors), the usual compromise between a rich domain model and an ORM ([guide 08](08-data-access-and-ef-core.md) discusses alternatives):

```csharp
// file: testing/src/Orders/Order.Persistence.cs
namespace Orders;

public sealed partial class Order
{
    // Used by EF Core when materializing orders from the database.
    private Order() => _items = [];
}
```

(That is why `Order` was declared `partial` in section [2](#2-the-system-under-test-the-orders-service).)

### 18.2 The test project

```xml
<!-- file: testing/tests/Orders.Api.Tests/Orders.Api.Tests.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <PackageReference Include="xunit.v3" />
    <PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" />
    <PackageReference Include="Shouldly" />
    <PackageReference Include="NSubstitute" />
    <PackageReference Include="Microsoft.Extensions.TimeProvider.Testing" />
    <PackageReference Include="Microsoft.Extensions.Diagnostics.Testing" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="../../src/Orders.Api/Orders.Api.csproj" />
    <Using Include="Xunit" />
  </ItemGroup>
</Project>
```

`WebApplicationFactory<Program>` needs a public `Program` type. Top-level statements generate an `internal` class, so older guides tell you to add `public partial class Program;` at the end of `Program.cs`. Since .NET 10 a source generator in the web SDK makes `Program` public automatically (and an analyzer suggests removing the now-redundant declaration), so nothing is needed here.

```csharp
// file: testing/tests/Orders.Api.Tests/OrdersApiTests.cs
using System.Net;
using System.Net.Http.Json;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Testing;
using Shouldly;

namespace Orders.Api.Tests;

public class OrdersApiTests(WebApplicationFactory<Program> factory) : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client = factory.CreateClient();
    private readonly CancellationToken _ct = TestContext.Current.CancellationToken;

    private static CreateOrderRequest ValidRequest() =>
        new(Guid.NewGuid(), [new OrderItemRequest("A-1", 2, 10m), new OrderItemRequest("B-7", 1, 5m)]);

    [Fact]
    public async Task Post_creates_an_order_and_returns_201_with_location()
    {
        var response = await _client.PostAsJsonAsync("/orders", ValidRequest(), _ct);

        response.StatusCode.ShouldBe(HttpStatusCode.Created);
        var order = await response.Content.ReadFromJsonAsync<OrderResponse>(_ct);
        order!.Total.ShouldBe(25m);
        order.Status.ShouldBe(OrderStatus.New);
        response.Headers.Location!.ToString().ShouldBe($"/orders/{order.Id}");
    }

    [Fact]
    public async Task Created_order_can_be_read_back_and_paid()
    {
        var created = await (await _client.PostAsJsonAsync("/orders", ValidRequest(), _ct))
            .Content.ReadFromJsonAsync<OrderResponse>(_ct);

        var fetched = await _client.GetFromJsonAsync<OrderResponse>($"/orders/{created!.Id}", _ct);
        fetched!.Id.ShouldBe(created.Id);

        var paid = await _client.PostAsync($"/orders/{created.Id}/pay", null, _ct);
        paid.StatusCode.ShouldBe(HttpStatusCode.OK);
        (await paid.Content.ReadFromJsonAsync<OrderResponse>(_ct))!.Status.ShouldBe(OrderStatus.Paid);
    }

    [Fact]
    public async Task Empty_order_is_a_400_problem_details()
    {
        var response = await _client.PostAsJsonAsync("/orders", new CreateOrderRequest(Guid.NewGuid(), []), _ct);

        response.StatusCode.ShouldBe(HttpStatusCode.BadRequest);
        response.Content.Headers.ContentType!.MediaType.ShouldBe("application/problem+json");
        var problem = await response.Content.ReadFromJsonAsync<ProblemDetails>(_ct);
        problem!.Title.ShouldBe("Invalid order");
    }

    [Fact]
    public async Task Unknown_order_is_404()
    {
        var response = await _client.GetAsync($"/orders/{Guid.NewGuid()}", _ct);
        response.StatusCode.ShouldBe(HttpStatusCode.NotFound);
    }

    [Fact]
    public async Task Enums_are_serialized_as_numbers_by_default()
    {
        var response = await _client.PostAsJsonAsync("/orders", ValidRequest(), _ct);
        var json = await response.Content.ReadAsStringAsync(_ct);
        json.ShouldContain("\"status\":0");     // a contract detail worth pinning down in a test
    }
}
```

The last test documents a real contract decision: without a `JsonStringEnumConverter`, `OrderStatus.New` goes over the wire as `0`. Integration tests are the right place to pin such details, because unit tests never see the JSON.

### 18.3 Replacing services for a test

Most integration tests replace a few dependencies: the payment provider (external), the clock (time), sometimes the database. Subclass the factory, or call `WithWebHostBuilder` for a one-off variant, and use **`ConfigureTestServices`**, which runs *after* `Program`'s registrations, so the last registration wins:

```csharp
// file: testing/tests/Orders.Api.Tests/OrdersApiFactory.cs
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Logging.Testing;
using Microsoft.Extensions.Time.Testing;
using NSubstitute;

namespace Orders.Api.Tests;

public sealed class OrdersApiFactory : WebApplicationFactory<Program>
{
    public FakeTimeProvider Clock { get; } = new(new DateTimeOffset(2026, 12, 8, 12, 0, 0, TimeSpan.Zero));
    public IPaymentGateway Payments { get; } = Substitute.For<IPaymentGateway>();

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.UseEnvironment("Testing");
        builder.UseSetting("Logging:LogLevel:Default", "Warning");
        builder.ConfigureTestServices(services =>
        {
            services.RemoveAll<TimeProvider>();
            services.AddSingleton<TimeProvider>(Clock);
            services.RemoveAll<IPaymentGateway>();
            services.AddSingleton(Payments);
            services.AddLogging(l => l.ClearProviders().AddFakeLogging());   // capture logs instead of printing
        });
    }
}
```

```csharp
// file: testing/tests/Orders.Api.Tests/PaymentApiTests.cs
using System.Net;
using System.Net.Http.Json;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging.Testing;
using NSubstitute;
using Shouldly;

namespace Orders.Api.Tests;

public class PaymentApiTests(OrdersApiFactory factory) : IClassFixture<OrdersApiFactory>
{
    private readonly CancellationToken _ct = TestContext.Current.CancellationToken;

    [Fact]
    public async Task Declined_payment_is_a_402_problem_and_is_logged()
    {
        factory.Payments.ChargeAsync(Arg.Any<Guid>(), Arg.Any<decimal>(), Arg.Any<CancellationToken>())
               .Returns(new PaymentResult(false, Error: "card declined"));
        var client = factory.CreateClient();
        var created = await (await client.PostAsJsonAsync("/orders",
            new CreateOrderRequest(Guid.NewGuid(), [new OrderItemRequest("A-1", 1, 99m)]), _ct))
            .Content.ReadFromJsonAsync<OrderResponse>(_ct);

        var response = await client.PostAsync($"/orders/{created!.Id}/pay", null, _ct);

        response.StatusCode.ShouldBe(HttpStatusCode.PaymentRequired);
        (await response.Content.ReadFromJsonAsync<ProblemDetails>(_ct))!.Detail.ShouldBe("card declined");
        created.CreatedAt.ShouldBe(factory.Clock.GetUtcNow());          // the fake clock reached the domain

        var logs = factory.Services.GetRequiredService<FakeLogCollector>();
        logs.GetSnapshot().ShouldContain(r => r.Message.Contains("card declined"));
    }
}
```

```console
$ cd testing/tests/Orders.Api.Tests
$ dotnet test --output Detailed | grep -E "^(passed|failed) |^  (total|failed)" | sed 's/ ([0-9]*ms)$//' | sort
  failed: 0
  total: 6
passed Orders.Api.Tests.OrdersApiTests.Created_order_can_be_read_back_and_paid
passed Orders.Api.Tests.OrdersApiTests.Empty_order_is_a_400_problem_details
passed Orders.Api.Tests.OrdersApiTests.Enums_are_serialized_as_numbers_by_default
passed Orders.Api.Tests.OrdersApiTests.Post_creates_an_order_and_returns_201_with_location
passed Orders.Api.Tests.OrdersApiTests.Unknown_order_is_404
passed Orders.Api.Tests.PaymentApiTests.Declined_payment_is_a_402_problem_and_is_logged
```

Things to know about `WebApplicationFactory`:

- One factory = one in-memory server. Share it per class (`IClassFixture`) or per collection; creating one per test is slow.
- `factory.Services` is the app's root service provider: resolve singletons to inspect state; for scoped services (a `DbContext`) create a scope with `factory.Services.CreateScope()`.
- `CreateClient()` follows redirects and handles cookies; `CreateClient(new WebApplicationFactoryClientOptions { AllowAutoRedirect = false })` to test redirects. `factory.Server.CreateHandler()` gives a raw handler for other clients (SignalR, gRPC).
- Configuration: `builder.UseSetting(key, value)` or `ConfigureAppConfiguration` override `appsettings.json`; the environment defaults to `Development` unless you call `UseEnvironment`.
- **Authentication**: register a test authentication handler in `ConfigureTestServices` that signs in a fake user ([guide 07](07-aspnet-core.md)).
- Shared state leaks between tests through singletons (here: the in-memory repository and the substitute). Use unique IDs per test, as above, and never assert on "the number of orders in the system".


## 19. Database tests with Testcontainers and Respawn

The in-memory repository says nothing about whether the SQL works: the mapping, the JSON column, the query translation, constraints, transactions. For that you need the **real database engine**. EF Core's *InMemory* provider and SQLite-instead-of-PostgreSQL are tempting shortcuts, but they behave differently (no real SQL, different types and collations), and Microsoft's EF Core team itself recommends against using the InMemory provider for testing.

**Testcontainers for .NET** (`Testcontainers.PostgreSql` 4.17.0) starts a throw-away Docker container per test run (or per fixture), waits until the database accepts connections, gives you a connection string with a random free port, and removes the container at the end. **Respawn** (7.0.0) resets the database between tests by deleting data in dependency order (much faster than recreating the schema).

```xml
<!-- file: testing/tests/Orders.Db.Tests/Orders.Db.Tests.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <PackageReference Include="xunit.v3" />
    <PackageReference Include="Testcontainers.PostgreSql" />
    <PackageReference Include="Respawn" />
    <PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" />
    <PackageReference Include="Shouldly" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="../../src/Orders.Api/Orders.Api.csproj" />
    <Using Include="Xunit" />
  </ItemGroup>
</Project>
```

The fixture starts PostgreSQL once for the whole test assembly (an **assembly fixture**, section [6.4](#64-assembly-fixtures-once-per-test-project)), creates the schema, and prepares a `Respawner`:

```csharp
// file: testing/tests/Orders.Db.Tests/PostgresFixture.cs
using Microsoft.EntityFrameworkCore;
using Npgsql;
using Orders.Api;
using Respawn;
using Testcontainers.PostgreSql;

[assembly: AssemblyFixture(typeof(Orders.Db.Tests.PostgresFixture))]

namespace Orders.Db.Tests;

public sealed class PostgresFixture : IAsyncLifetime
{
    private readonly PostgreSqlContainer _container = new PostgreSqlBuilder("postgres:17-alpine")
        .WithDatabase("orders")
        .Build();

    private Respawner _respawner = null!;

    public string ConnectionString => _container.GetConnectionString();

    public async ValueTask InitializeAsync()
    {
        await _container.StartAsync();

        await using (var db = CreateDbContext())
            await db.Database.EnsureCreatedAsync();          // a real project applies its migrations here

        await using var connection = new NpgsqlConnection(ConnectionString);
        await connection.OpenAsync();
        _respawner = await Respawner.CreateAsync(connection, new RespawnerOptions
        {
            DbAdapter = DbAdapter.Postgres,
            SchemasToInclude = ["public"],
        });
    }

    public OrdersDb CreateDbContext() =>
        new(new DbContextOptionsBuilder<OrdersDb>().UseNpgsql(ConnectionString).Options);

    public async Task ResetAsync()
    {
        await using var connection = new NpgsqlConnection(ConnectionString);
        await connection.OpenAsync();
        await _respawner.ResetAsync(connection);
    }

    public async ValueTask DisposeAsync() => await _container.DisposeAsync();
}
```

Notes on the fixture:

- `new PostgreSqlBuilder("postgres:17-alpine")`: pass the image explicitly (the parameterless constructor and the default image are obsolete since Testcontainers 4.10), and pin a version so the tests do not change when the `latest` image does.
- The container gets a **random host port**; never hard-code `5432`. Tests can run in parallel with other projects and on CI agents that already run PostgreSQL.
- Testcontainers also starts a tiny helper container (**Ryuk**) that removes test containers even if the test process crashes.
- `EnsureCreatedAsync` builds the schema from the model; with migrations, call `Database.MigrateAsync()` instead, which also tests your migrations.

Every test below resets this one shared database, so two test classes running at the same time would delete each other's rows. xUnit runs classes in parallel by default; switch that off for this project. (The attribute most blog posts show, `[assembly: CollectionBehavior(DisableTestParallelization = true)]`, is an *error* in xUnit 4.0: CS0619, "obsolete... Please set ParallelizationAttribute.Mode instead". That is what happened on the first attempt of this example.)

```csharp
// file: testing/tests/Orders.Db.Tests/AssemblyInfo.cs
// All tests in this project share one database and reset it: run them one at a time.
[assembly: Xunit.v3.Parallelization(Mode = Xunit.Sdk.ParallelMode.None)]
```

Repository tests against the real database. Each test class resets the data before every test (`IAsyncLifetime` on the test class), so tests do not see each other's rows:

```csharp
// file: testing/tests/Orders.Db.Tests/EfOrderRepositoryTests.cs
using Orders.Api;
using Shouldly;

namespace Orders.Db.Tests;

public class EfOrderRepositoryTests(PostgresFixture pg) : IAsyncLifetime
{
    private readonly CancellationToken _ct = TestContext.Current.CancellationToken;
    private static readonly DateTimeOffset Now = new(2026, 12, 8, 10, 0, 0, TimeSpan.Zero);

    public async ValueTask InitializeAsync() => await pg.ResetAsync();
    public ValueTask DisposeAsync() => ValueTask.CompletedTask;

    [Fact]
    public async Task Orders_round_trip_with_their_items()
    {
        var order = Order.Create(Guid.NewGuid(), [new OrderItem("A-1", 2, 10m), new OrderItem("B-7", 1, 5.25m)], Now);
        await using (var db = pg.CreateDbContext())
        {
            var repo = new EfOrderRepository(db);
            await repo.AddAsync(order, _ct);
            await repo.SaveChangesAsync(_ct);
        }

        await using (var db = pg.CreateDbContext())           // a new context: really read from the database
        {
            var loaded = await new EfOrderRepository(db).FindAsync(order.Id, _ct);
            loaded.ShouldNotBeNull();
            loaded.Items.Select(i => (i.Sku, i.Quantity, i.UnitPrice)).ShouldBe([("A-1", 2, 10m), ("B-7", 1, 5.25m)]);
            loaded.Total.ShouldBe(25.25m);
            loaded.CreatedAt.ShouldBe(Now);
        }
    }

    [Fact]
    public async Task Status_changes_are_persisted_and_queryable()
    {
        await using var db = pg.CreateDbContext();
        var repo = new EfOrderRepository(db);
        var paid = Order.Create(Guid.NewGuid(), [new OrderItem("A-1", 1, 1m)], Now);
        var fresh = Order.Create(Guid.NewGuid(), [new OrderItem("A-1", 1, 1m)], Now);
        await repo.AddAsync(paid, _ct);
        await repo.AddAsync(fresh, _ct);
        paid.MarkPaid(Now);
        await repo.SaveChangesAsync(_ct);

        var newOnes = await repo.FindByStatusAsync(OrderStatus.New, _ct);
        newOnes.ShouldHaveSingleItem().Id.ShouldBe(fresh.Id);   // only one: the reset removed earlier tests' rows
    }
}
```

And the full stack — HTTP, DI, EF Core, PostgreSQL — by pointing `WebApplicationFactory` at the container:

```csharp
// file: testing/tests/Orders.Db.Tests/ApiWithPostgresTests.cs
using System.Net;
using System.Net.Http.Json;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.EntityFrameworkCore;
using Shouldly;

namespace Orders.Db.Tests;

public class ApiWithPostgresTests(PostgresFixture pg) : IAsyncLifetime
{
    private readonly CancellationToken _ct = TestContext.Current.CancellationToken;
    private WebApplicationFactory<Program> _factory = null!;

    public async ValueTask InitializeAsync()
    {
        await pg.ResetAsync();
        _factory = new WebApplicationFactory<Program>().WithWebHostBuilder(b =>
        {
            b.UseSetting("ConnectionStrings:orders", pg.ConnectionString);
            b.UseSetting("Logging:LogLevel:Default", "Warning");
        });
    }

    public async ValueTask DisposeAsync() => await _factory.DisposeAsync();

    [Fact]
    public async Task Posted_orders_are_stored_in_postgres()
    {
        var client = _factory.CreateClient();
        var response = await client.PostAsJsonAsync("/orders",
            new CreateOrderRequest(Guid.NewGuid(), [new OrderItemRequest("A-1", 3, 2m)]), _ct);
        response.StatusCode.ShouldBe(HttpStatusCode.Created);
        var created = await response.Content.ReadFromJsonAsync<OrderResponse>(_ct);

        await using var db = pg.CreateDbContext();
        var row = await db.Orders.AsNoTracking().SingleAsync(_ct);
        row.Id.ShouldBe(created!.Id);
        row.Total.ShouldBe(6m);

        var status = await db.Database.SqlQuery<string>($"SELECT \"Status\" AS \"Value\" FROM orders").SingleAsync(_ct);
        status.ShouldBe("New");                                  // stored as text by the value converter
    }
}
```

```console
$ cd testing/tests/Orders.Db.Tests
$ dotnet test --output Detailed > db.txt; grep -E "^(passed|failed) |^  (total|failed)" db.txt | sed 's/ ([0-9a-z .]*)$//' | sort
  failed: 1
  total: 3
failed Orders.Db.Tests.EfOrderRepositoryTests.Orders_round_trip_with_their_items
passed Orders.Db.Tests.ApiWithPostgresTests.Posted_orders_are_stored_in_postgres
passed Orders.Db.Tests.EfOrderRepositoryTests.Status_changes_are_persisted_and_queryable
$ grep -A6 "^failed" db.txt | grep -vE "^failed|from "
  Shouldly.ShouldAssertException : loaded.CreatedAt
      should be
  12/08/2026 10:00:00 +00:00
      but was
  01/01/0001 00:00:00 +00:00
```

This failure was not planned — it is what happened when this guide's example first ran, and it is the best argument for database tests. `CreatedAt` came back as `0001-01-01`: the value was never stored. `Order.CreatedAt` and `Order.CustomerId` are **get-only** auto-properties (`{ get; }`), and EF Core does not map read-only properties by convention. Every unit test and every `WebApplicationFactory` test with the in-memory repository passed, because they never went through EF Core. The fix is two lines of mapping:

```csharp
// file: testing/src/Orders.Api/Infrastructure.cs
using Microsoft.EntityFrameworkCore;

namespace Orders.Api;

public sealed class AlwaysApprovePaymentGateway : IPaymentGateway
{
    public Task<PaymentResult> ChargeAsync(Guid orderId, decimal amount, CancellationToken ct) =>
        Task.FromResult(new PaymentResult(true, $"demo-{orderId:N}"));
}

public sealed class LoggingEventPublisher(ILogger<LoggingEventPublisher> log) : IEventPublisher
{
    public Task PublishAsync(OrderPlaced evt, CancellationToken ct)
    {
        log.LogInformation("Publishing OrderPlaced for {OrderId}", evt.OrderId);
        return Task.CompletedTask;
    }
}

public sealed class OrdersDb(DbContextOptions<OrdersDb> options) : DbContext(options)
{
    public DbSet<Order> Orders => Set<Order>();

    protected override void OnModelCreating(ModelBuilder model)
    {
        model.Entity<Order>(o =>
        {
            o.ToTable("orders");
            o.HasKey(x => x.Id);
            o.Property(x => x.Status).HasConversion<string>();
            o.Ignore(x => x.Total);
            o.Property(x => x.CustomerId);           // get-only properties are NOT mapped by convention
            o.Property(x => x.CreatedAt);
            o.OwnsMany(x => x.Items, i =>
            {
                i.ToJson();                       // items stored as a jsonb column
                i.Ignore(x => x.Subtotal);
            });
        });
    }
}

public sealed class EfOrderRepository(OrdersDb db) : IOrderRepository
{
    public async Task AddAsync(Order order, CancellationToken ct) => await db.Orders.AddAsync(order, ct);
    public Task<Order?> FindAsync(Guid id, CancellationToken ct) => db.Orders.FirstOrDefaultAsync(o => o.Id == id, ct);
    public async Task<IReadOnlyList<Order>> FindByStatusAsync(OrderStatus status, CancellationToken ct) =>
        await db.Orders.Where(o => o.Status == status).ToListAsync(ct);
    public Task SaveChangesAsync(CancellationToken ct) => db.SaveChangesAsync(ct);
}
```

```console
$ cd testing/tests/Orders.Db.Tests
$ dotnet test --output Detailed > db.txt; grep -E "^(passed|failed) |^  (total|failed)" db.txt | sed 's/ ([0-9a-z .]*)$//' | sort
  failed: 0
  total: 3
passed Orders.Db.Tests.ApiWithPostgresTests.Posted_orders_are_stored_in_postgres
passed Orders.Db.Tests.EfOrderRepositoryTests.Orders_round_trip_with_their_items
passed Orders.Db.Tests.EfOrderRepositoryTests.Status_changes_are_persisted_and_queryable
```

Two test classes, one PostgreSQL container started once for the assembly (the first run also pulls the image), and the container is removed when the run ends. The tests use the database exactly as production does: real SQL, the `jsonb` column for items, the text conversion for the status.

Strategies for isolating database tests, from fastest to most isolated:

| Strategy | How | Trade-off |
|---|---|---|
| Unique data per test | Each test creates its own customer/order IDs and only asserts on them | Fastest, allows parallel tests; assertions must never count "all rows" |
| Transaction per test, rolled back | Begin a transaction in setup, roll back in teardown | Fast; does not work when the code under test commits or uses several connections |
| **Respawn** reset before each test | Delete all rows (keeps the schema) | Simple and robust; tests touching the database must not run in parallel against one database |
| Database per test class | `CREATE DATABASE` from a template per class | Parallel classes; more setup |
| Container per test class | One container each | Maximum isolation; slowest |

Other Testcontainers modules exist for SQL Server, MySQL, MongoDB, Redis, RabbitMQ, Kafka, Azurite, LocalStack and more, with the same builder pattern. Docker must be available where the tests run: on GitHub Actions Linux runners it is; on developer machines Docker Desktop, Podman or Rancher Desktop work.


## 20. Snapshot testing with Verify

A **snapshot test** (also *approval test*) serializes the result of the code under test to a file, and compares it with a previously *approved* file on the next run. Instead of writing twenty `Assert.Equal` lines for an API response, you review one file in a diff tool. **Verify** is the standard .NET library (Java has ApprovalTests and selfie; JavaScript has Jest snapshots).

### 20.1 Setup — and a licensing step

```xml
<!-- file: testing/tests/Orders.Snapshots.Tests/Orders.Snapshots.Tests.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <PackageReference Include="xunit.v3" />
    <PackageReference Include="Verify.XunitV3" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="../../src/Orders/Orders.csproj" />
    <Using Include="Xunit" />
  </ItemGroup>
</Project>
```

```csharp
// file: testing/tests/Orders.Snapshots.Tests/OrderSnapshotTests.cs
namespace Orders.Snapshots.Tests;

public class OrderSnapshotTests
{
    [Fact]
    public Task Order_response_snapshot()
    {
        var order = Order.Create(
            Guid.Parse("8a7f3c2e-0000-4000-8000-000000000001"),
            [new OrderItem("A-1", 2, 10m), new OrderItem("B-7", 1, 5.5m)],
            new DateTimeOffset(2026, 12, 8, 10, 0, 0, TimeSpan.Zero));
        order.MarkPaid(new DateTimeOffset(2026, 12, 8, 10, 5, 0, TimeSpan.Zero));

        return Verify(new { order.Status, order.Total, order.Items, order.CreatedAt, order.PaidAt, order.Id });
    }
}
```

```console
$ cd testing/tests/Orders.Snapshots.Tests
$ dotnet build 2>&1 | grep -m1 -o "error SC021: [^.]*\."
error SC021: No license specified.
```

The build fails before any test runs. Since **version 33** (packages released after 1 September 2026), Verify participates in the *Open Source Maintenance Fee*: the source stays MIT-licensed, but revenue-generating organizations (US$10,000 or more annual revenue, and government agencies) pay a small sponsorship through GitHub Sponsors to use the official binaries. A build-time check (SponsorCheck) requires you to *declare* your situation with an MSBuild property; nothing is sent over the network. The options printed by the error:

| Property | For |
|---|---|
| `Verify_GitHubSponsorAccount` | Organizations that sponsor VerifyTests on GitHub |
| `Verify_SponsorshipLicensedUntil` (`yyyy-MM`) | Organizations with a private licensing arrangement |
| `Verify_SponsorshipExemption` = `OpenSource` / `SmallRevenue` / `MaintainerConsulting`, plus `Verify_SponsorshipExemptionUntil` (`yyyy-MM`, at most 12 months ahead) | Exempt users; the build fails again after that month, so the declaration is renewed consciously |
| `Verify_SponsorshipLicenseIgnored` = `true` | Explicitly accepting a license breach (warning SC023 on every build) |

Individuals, non-revenue open-source projects and organizations under US$10,000 revenue are exempt. **This guide's examples are a non-commercial documentation project, so they declare the open-source exemption. Use the property that matches your own organization** — for a company that is usually the sponsorship. Verify versions before 33 are not covered by the fee.

```xml
<!-- file: testing/tests/Orders.Snapshots.Tests/Orders.Snapshots.Tests.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <!-- Non-revenue documentation examples: open-source exemption (see the Verify maintenance-fee docs). -->
    <Verify_SponsorshipExemption>OpenSource</Verify_SponsorshipExemption>
    <Verify_SponsorshipExemptionUntil>2027-11</Verify_SponsorshipExemptionUntil>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="xunit.v3" />
    <PackageReference Include="Verify.XunitV3" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="../../src/Orders/Orders.csproj" />
    <Using Include="Xunit" />
  </ItemGroup>
</Project>
```

### 20.2 The snapshot workflow

```console
$ cd testing/tests/Orders.Snapshots.Tests
$ DiffEngine_Disabled=true dotnet test > first.txt; grep -E "^  (total|failed)" first.txt
  total: 1
  failed: 1
$ ls
OrderSnapshotTests.Order_response_snapshot.received.txt
OrderSnapshotTests.cs
Orders.Snapshots.Tests.csproj
TestResults
bin
first.txt
obj
$ sed 's/^\xEF\xBB\xBF//' OrderSnapshotTests.Order_response_snapshot.received.txt
{
  Status: Paid,
  Total: 25.5,
  Items: [
    {
      Sku: A-1,
      Quantity: 2,
      UnitPrice: 10.0,
      Subtotal: 20.0
    },
    {
      Sku: B-7,
      Quantity: 1,
      UnitPrice: 5.5,
      Subtotal: 5.5
    }
  ],
  CreatedAt: DateTimeOffset_1,
  PaidAt: DateTimeOffset_2,
  Id: Guid_1
}
```

(Verify writes snapshot files with a UTF-8 byte-order mark; the `sed` only hides it for display.) The first run **fails** because there is no approved snapshot yet; Verify wrote what it got to a `.received.txt` file. Notice what Verify did on its own:

- **Scrubbing**: the `Guid` became `Guid_1` and the dates became `DateTimeOffset_1`/`_2`. Values that change on every run (new GUIDs, `now`) would make snapshots useless, so Verify replaces them with stable placeholders, numbered by first appearance (the same value always gets the same number, so relationships are still checked).
- Default values and empty collections are omitted, and the output is readable JSON-like text.

You review the received file (normally in a diff tool that Verify opens automatically on a developer machine; `DiffEngine_Disabled=true` stops that, and CI servers are detected automatically) and **accept** it by renaming it to `.verified.txt` — or with the `verify.tool` global tool / IDE plugins:

```console
$ cd testing/tests/Orders.Snapshots.Tests
$ mv OrderSnapshotTests.Order_response_snapshot.received.txt OrderSnapshotTests.Order_response_snapshot.verified.txt
$ DiffEngine_Disabled=true dotnet test | grep -E "^  (total|failed)"
  total: 1
  failed: 0
```

Now change the behavior — say the order total should be rounded differently or a field is renamed — and the test fails with a diff of exactly what changed. Commit `*.verified.*` files to source control and ignore `*.received.*`:

```text
# .gitignore
*.received.*
# .gitattributes
*.verified.txt text eol=lf working-tree-encoding=UTF-8
```

Settings worth knowing:

```csharp
[ModuleInitializer]
public static void Init()
{
    VerifierSettings.ScrubInlineGuids();                     // also inside strings
    VerifierSettings.DontScrubDateTimes();                   // when dates are fixed (FakeTimeProvider) and meaningful
    VerifierSettings.IgnoreMember<OrderResponse>(r => r.Id);  // drop a member everywhere
}
```

Verify has extensions for HTTP responses (`Verify.Http`), EF Core queries and SQL (`Verify.EntityFramework`), ASP.NET Core, images, PDFs and more. Snapshot tests are excellent for **wide outputs** (API contracts, generated code, reports, serialized events). They are poor for logic with a few important values (an `Assert.Equal` documents intent better), and they need discipline: reviewing a 200-line diff and clicking "accept" without reading it defeats the purpose.

## 21. Property-based testing

Example-based tests check the cases you thought of. **Property-based tests** state a rule that must hold for *all* inputs, and the library generates hundreds of random inputs trying to break it. When it finds a failing input, it **shrinks** it to the smallest counter-example. Good properties for business code: round trips (serialize → deserialize), invariants (a discount never increases a price), equivalence with a simpler model, and idempotence.

### 21.1 FsCheck with xUnit v3

**FsCheck** (3.6.0) is the classic .NET library (originally for F#, a port of Haskell's QuickCheck). `FsCheck.Xunit.v3` adds a `[Property]` attribute: parameters are generated, and a property returns `bool` or throws.

```csharp
// file: testing/tests/Orders.Tests/PricingProperties.cs
using FsCheck;
using FsCheck.Fluent;
using FsCheck.Xunit;

namespace Orders.Tests;

public class PricingProperties
{
    [Property]
    public bool Discount_never_increases_the_price(NonNegativeInt cents, byte percentByte)
    {
        var amount = cents.Get / 100m;
        var percent = percentByte % 101;                     // 0..100
        return Pricing.ApplyDiscount(amount, percent) <= amount;
    }

    [Property]
    public bool Zero_percent_is_identity(NonNegativeInt cents) =>
        Pricing.ApplyDiscount(cents.Get / 100m, 0) == cents.Get / 100m;

    [Property]
    public bool Volume_discount_never_decreases_with_quantity(NonNegativeInt a, NonNegativeInt b)
    {
        var (small, large) = a.Get <= b.Get ? (a.Get, b.Get) : (b.Get, a.Get);
        return Pricing.VolumeDiscountPercent(small) <= Pricing.VolumeDiscountPercent(large);
    }

    [Property(MaxTest = 500)]
    public Property Totals_are_the_sum_of_line_subtotals() =>
        Prop.ForAll(
            Gen.Choose(1, 20).Select(q => new OrderItem("X", q, 1.5m)).ListOf().Where(l => l.Count > 0).ToArbitrary(),
            items => Order.Create(Guid.NewGuid(), items, DateTimeOffset.UnixEpoch).Total == items.Sum(i => i.Quantity * 1.5m));
}
```

```console
$ cd testing
$ dotnet test --filter-class "*PricingProperties" | grep -E "^  (total|failed)"
  total: 4
  failed: 0
```

Each `[Property]` ran 100 generated cases by default (500 for the last one). To see shrinking, here is a property that is *false* — "the volume discount never exceeds 10 %" (it is 15 % from 100 units). Quantities are generated between 0 and 10,000:

```csharp
// file: testing/tests/Orders.Tests/BrokenProperty.cs
using FsCheck;
using FsCheck.Fluent;
using FsCheck.Xunit;

namespace Orders.Tests;

public class BrokenProperty
{
    // Quantities 0..10,000 that shrink like normal integers (towards 0).
    private static readonly Arbitrary<int> Quantities =
        Arb.From(Gen.Choose(0, 10_000), ArbMap.Default.ArbFor<int>().Shrinker);

    [Property(Replay = "(12345,67891)")]       // fixed seed: the same run every time
    public Property Volume_discount_never_exceeds_ten_percent() =>
        Prop.ForAll(Quantities, quantity => Pricing.VolumeDiscountPercent(quantity) <= 10);
}
```

```console
$ cd testing
$ dotnet test --filter-class "*BrokenProperty" > broken.txt; grep -E "Falsifiable|^  (Original|Shrunk):|^  [0-9]+$" broken.txt
  Falsifiable, after 1 test (9 shrinks) (12345,67891).
  Original:
  4923
  Shrunk:
  100
```

The first generated quantity, 4923, already broke the property; FsCheck then **shrank** it in 9 steps to **100**, the smallest failing input — exactly the tier boundary. That is the value of shrinking: you get the boundary, not a random large number. Two practical lessons came up while writing this example: FsCheck's built-in `PositiveInt` generator produces *small* numbers (bounded by the "size", 100 by default), so a property about quantities ≥ 100 **passed** with it — choose generators that cover your domain; and an `Arbitrary` built with `Gen.Choose(...).ToArbitrary()` does not shrink at all — pass a shrinker as above. The `Replay` seed makes the run reproducible (its second number must be odd); without it, FsCheck prints the seed of a failing run so you can replay it. We delete the broken property:

```csharp
// file: testing/tests/Orders.Tests/BrokenProperty.cs
namespace Orders.Tests;
```

### 21.2 CsCheck

**CsCheck** (5.0.2) is a C#-first alternative with fast generators, excellent shrinking, and extras such as model-based and concurrency testing. It works inside any test framework:

```csharp
// file: testing/tests/Orders.Tests/CsCheckTests.cs
using CsCheck;

namespace Orders.Tests;

public class CsCheckTests
{
    [Fact]
    public void Discount_result_has_at_most_two_decimals() =>
        Gen.Select(Gen.Int[0, 1_000_000], Gen.Int[0, 100])
           .Sample((cents, percent) =>
           {
               var result = Pricing.ApplyDiscount(cents / 100m, percent);
               return result == Math.Round(result, 2);
           });

    [Fact]
    public void Order_items_survive_creation_unchanged() =>
        Gen.Select(Gen.String[Gen.Char.AlphaNumeric, 1, 8], Gen.Int[1, 100], Gen.Int[0, 100_000])
           .Select((sku, qty, cents) => new OrderItem(sku, qty, cents / 100m))
           .List[1, 10]
           .Sample(items => Order.Create(Guid.NewGuid(), items, DateTimeOffset.UnixEpoch).Items.SequenceEqual(items));
}
```

```console
$ cd testing
$ dotnet test --filter-class "*CsCheckTests" | grep -E "^  (total|failed)"
  total: 2
  failed: 0
```

CsCheck runs 100 iterations by default (`iter:` to change, or the `CsCheck_Iter` environment variable), and on failure throws with the shrunk example and a seed to reproduce it (`seed:` parameter). Property-based testing complements examples; it does not replace them. Start with one or two properties for your most important pure functions (pricing, parsing, serialization).


## 22. Mutation testing with Stryker.NET

Code coverage tells you which lines your tests *executed*, not whether the tests would *notice* if those lines were wrong. **Mutation testing** answers the second question: a tool makes small changes (**mutants**) to your production code — `>=` becomes `>`, a statement is deleted, `+` becomes `-` — and runs the tests against each mutant. If a test fails, the mutant is **killed** (good); if all tests still pass, it **survived**, which points to a missing or weak assertion. The **mutation score** is killed ÷ (killed + survived).

**Stryker.NET** (`dotnet-stryker` 5.2.0, the .NET sibling of PIT for Java) is installed as a local tool. Since version 5 it supports Microsoft.Testing.Platform projects with `--test-runner mtp` (marked *preview* by Stryker).

```console
$ cd testing
$ dotnet new tool-manifest > /dev/null && dotnet tool install dotnet-stryker --version 5.2.0 > /dev/null && echo installed
installed
```

To show what it finds, run it first against only the property-based tests from section [21](#21-property-based-testing), mutating only `Pricing.cs`, and write a JSON report:

```console
$ cd testing/tests/Orders.Tests
$ dotnet stryker --test-runner mtp --mutate "**/Pricing.cs" --test-case-filter "FullyQualifiedName~PricingProperties" --reporter json --output ../../stryker-weak > stryker.log 2>&1; grep -o "The final mutation score is .*" stryker.log
The final mutation score is 40.00 %
```

A small file-based app ([guide 04](04-tooling-build-and-deploy.md)) lists the mutants from the report:

```csharp
// file: testing/stryker-summary.cs
// Prints the killed and surviving mutants of one source file from a Stryker JSON report.
using System.Text.Json;

var report = JsonDocument.Parse(File.ReadAllText(args[0]));
foreach (var file in report.RootElement.GetProperty("files").EnumerateObject())
{
    if (!file.Name.EndsWith(args[1])) continue;
    var mutants = file.Value.GetProperty("mutants").EnumerateArray()
        .Select(m => (Status: m.GetProperty("status").GetString(),
                      Mutator: m.GetProperty("mutatorName").GetString(),
                      Line: m.GetProperty("location").GetProperty("start").GetProperty("line").GetInt32(),
                      Replacement: m.TryGetProperty("replacement", out var r) ? r.GetString() : ""))
        .Where(m => m.Status is "Killed" or "Survived")
        .OrderBy(m => m.Line).ThenBy(m => m.Replacement, StringComparer.Ordinal);
    foreach (var m in mutants)
        Console.WriteLine($"{m.Status,-8} line {m.Line,2}  {m.Mutator,-20} {m.Replacement}");
}
```

```console
$ cd testing
$ dotnet run stryker-summary.cs -- stryker-weak/reports/mutation-report.json Pricing.cs
Survived line  9  Statement mutation   ;
Survived line 10  Statement mutation   ;
Survived line 11  Statement mutation   ;
Killed   line 12  Arithmetic mutation  100 + percent
Killed   line 12  Arithmetic mutation  amount * (100 - percent) * 100m
Killed   line 12  Arithmetic mutation  amount / (100 - percent)
Survived line 18  Equality mutation    > 100
Survived line 19  Equality mutation    > 50
Killed   line 20  Equality mutation    < 10
Survived line 20  Equality mutation    > 10
```

(Line numbers count the `// file:` comment on line 1 of `Pricing.cs`.) Read the survivors:

- **Lines 9–11, statement removed** (`;`): deleting the three `ArgumentOutOfRangeException.ThrowIf...` guard clauses changed nothing for the property tests, which only ever pass valid input. The guards are untested by this test set.
- **Lines 18–20, `>=` became `>`**: the properties never hit exactly 100, 50 or 10 units, so moving each boundary by one went unnoticed. Boundary values are the classic weakness that mutation testing exposes.

Now run all the tests of the project:

```console
$ cd testing/tests/Orders.Tests
$ dotnet stryker --test-runner mtp --mutate "**/Pricing.cs" --reporter json --output ../../stryker-full > stryker.log 2>&1; grep -o "The final mutation score is .*" stryker.log
The final mutation score is 100.00 %
```

100 %: the example-based theories in section [5](#5-xunit-v3-facts-theories-and-data) test each tier boundary (`{ 9, 0 }, { 10, 5 }, { 49, 5 }, { 50, 10 }...`) and the invalid arguments, so every mutant is killed. Each Stryker run here took about 15 seconds on 10 mutants; on a whole code base it takes minutes to hours, so run it nightly or with `--since:main` (only code changed since a branch) on pull requests, and use `--break-at 60` to fail a build below a score. Configuration can live in `stryker-config.json`. Without `--reporter json`, Stryker prints a table and writes an HTML report you can open in a browser.

## 23. Code coverage

**Code coverage** measures which lines and branches the tests executed. It is useful to find *untested* code; it does not measure test *quality* (the property tests above executed every line of `Pricing.cs` and still let 60 % of the mutants survive). Treat a coverage number as a smoke alarm, not a target.

With Microsoft.Testing.Platform, add **`Microsoft.Testing.Extensions.CodeCoverage`** (18.12.0, already in our test project) and pass `--coverage`. Output formats: `coverage` (binary, for Visual Studio), `xml`, `cobertura` (the common interchange format).

```console
$ cd testing
$ dotnet test --project tests/Orders.Tests --coverage --coverage-output-format cobertura --coverage-output orders.cobertura.xml | grep -E "^  (total|failed)"
  total: 83
  failed: 0
$ find . -name orders.cobertura.xml -path "*TestResults*" | sed 's|^\./||'
TestResults/orders.cobertura.xml
```

**ReportGenerator** (local tool `dotnet-reportgenerator-globaltool` 5.6.3) turns one or more coverage files into HTML, a text summary, badges, or CI-specific formats:

```console
$ cd testing
$ dotnet tool install dotnet-reportgenerator-globaltool --version 5.6.3 > /dev/null
$ dotnet reportgenerator -reports:TestResults/orders.cobertura.xml -targetdir:coverage-report -reporttypes:"TextSummary;Html" > /dev/null
$ sed -n '/Line coverage/p;/Branch coverage/p;/Method coverage/p;/^Orders /,$p' coverage-report/Summary.txt
  Line coverage: 99%
  Branch coverage: 90.4% (38 of 42)
  Method coverage: 96.9% (32 of 33)
Orders                               99%
  Orders.CreateOrderRequest         100%
  Orders.ExchangeRate               100%
  Orders.ExchangeRateClient         100%
  Orders.InMemoryOrderRepository    100%
  Orders.Order                       97%
  Orders.OrderItem                  100%
  Orders.OrderItemRequest           100%
  Orders.OrderMapping               100%
  Orders.OrderPlaced                100%
  Orders.OrderResponse              100%
  Orders.OrderService               100%
  Orders.PaymentFailedException     100%
  Orders.PaymentResult              100%
  Orders.Pricing                    100%
$ ls coverage-report | grep -c html
15
```

Open `coverage-report/index.html` to see each file with covered lines in green and uncovered in red. The one uncovered line in `Order` is the private parameterless constructor used only by EF Core; the database tests in another project cover it, which is why you merge the coverage files of all test projects (`-reports:"**/TestResults/*.cobertura.xml"`) for a complete picture.

Coverage tools at a glance:

| Tool | Platform | Use |
|---|---|---|
| `Microsoft.Testing.Extensions.CodeCoverage` | MTP | `dotnet test --coverage` (shown above); also `--coverage-settings` for include/exclude filters |
| `coverlet.MTP` (10.1.1) | MTP | `--coverlet --coverlet-output-format cobertura`; open-source alternative |
| `coverlet.collector` (10.1.1) | VSTest only | `dotnet test --collect "XPlat Code Coverage"` |
| `Microsoft.CodeCoverage` (in `Microsoft.NET.Test.Sdk`) | VSTest | `--collect "Code Coverage"` |
| ReportGenerator | Any | HTML, summaries, merged reports |

Exclude generated or trivial code with `[ExcludeFromCodeCoverage]` (on purpose and sparingly). In CI, publish the Cobertura file to your platform (GitHub Actions summary via ReportGenerator's `MarkdownSummaryGithub` report type, Azure DevOps "Publish code coverage", SonarQube, Codecov).

## 24. Benchmarks and architecture tests

**Benchmarks** are not tests, but they live next to them. **BenchmarkDotNet** (0.15.8) runs a method many times in a separate process, with warm-up, statistics and memory diagnostics, and is the only reliable way to compare the speed of two implementations. A minimal benchmark is a file-based app:

```csharp
// file: bench/discount-bench.cs
#:package BenchmarkDotNet@0.15.8
#:property PublishAot=false
#:property Optimize=true
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

BenchmarkRunner.Run<DiscountBench>(args: args);

[MemoryDiagnoser]
public class DiscountBench
{
    private readonly decimal _amount = 1234.56m;

    [Benchmark(Baseline = true)]
    public decimal DecimalMath() => Math.Round(_amount * 85 / 100m, 2, MidpointRounding.AwayFromZero);

    [Benchmark]
    public decimal ViaDouble() => (decimal)Math.Round((double)_amount * 0.85, 2, MidpointRounding.AwayFromZero);
}
```

```console
$ cd bench
$ dotnet run -c Release discount-bench.cs -- --job dry --filter "*" 2>&1 | grep -m1 "NotImplementedException"
Unhandled exception. System.NotImplementedException: GetRuntimeVersion not implemented for NotRecognized
$ dotnet run -c Release discount-bench.cs -- --job dry --inProcess --filter "*" 2>&1 | grep -E "^\| (Method|DecimalMath|ViaDouble) "
| Method      | Mean     | Error | Ratio | Allocated | Alloc Ratio |
| DecimalMath | <any> us |    NA |  1.00 |         - |          NA |
| ViaDouble   | <any> us |    NA |  <any> |         - |          NA |
```

The first attempt failed: BenchmarkDotNet 0.15.8 (the current stable release) normally builds and launches a *separate* process for each benchmark, and that code path does not recognize the .NET 11 runtime yet (`GetRuntimeVersion not implemented for NotRecognized`). Running **in process** (`--inProcess`, or `[InProcess]` on the class) avoids it, at the cost of less isolation; 0.15.8 works normally for `net10.0` projects, and the 0.16 previews (0.16.0-preview.2) add .NET 11 support. `--job dry` runs each benchmark once just to check that everything works — its timings are meaningless, which is why they are masked above; a real measurement uses the default job (or `--job short` for a quick look) and takes a minute or two. Never measure with `Stopwatch` loops inside a unit test. How to design benchmarks, read the results and avoid the classic mistakes is covered in [guide 10](10-performance-and-low-level.md).

**Architecture tests** check structural rules — "the domain project does not reference EF Core", "controllers do not use repositories directly", "every class implementing `IHandler` is sealed" — as ordinary unit tests, using libraries such as **NetArchTest.eNhancedEdition** or **ArchUnitNET** (a port of Java's ArchUnit). They belong to the architecture discussion in [guide 12](12-architecture-and-design.md), which shows them on the orders service.


## 25. Flaky tests and how to avoid them

A **flaky test** passes and fails without any code change. Flaky tests are worse than no tests: people learn to re-run CI until it is green, and then ignore real failures. Common causes in .NET and their fixes:

| Cause | Typical symptom | Fix |
|---|---|---|
| Real time: `DateTime.Now`, `Task.Delay`, timers | Fails around midnight, at month end, on slow CI agents | Inject `TimeProvider`, use `FakeTimeProvider` (section [14](#14-testing-time-with-faketimeprovider)) |
| Waiting with `Thread.Sleep`/`Task.Delay` for something to happen | Passes locally, fails on a loaded CI machine | Await the operation itself, or poll a condition with a timeout; signal with `TaskCompletionSource` |
| Shared static state (static fields, singletons, `Environment` variables, current directory, `CultureInfo.CurrentCulture`) | Fails only when run with other tests; order-dependent | Remove statics, or put the tests in one collection; set culture per test (`--culture` option of xUnit, or `CultureInfo` scope) |
| Shared database rows | "Expected 1 order but found 2" | Unique IDs per test, Respawn, transactions (section [19](#19-database-tests-with-testcontainers-and-respawn)) |
| Random data without a seed | Fails once a week | Seed `Random`, Bogus (`UseSeed`) and property tests (`Replay`); log the seed on failure |
| Unordered collections (`Dictionary`, `HashSet`, `Parallel` results, SQL without `ORDER BY`) | Order differs between runs/runtimes | Sort before asserting, or use order-insensitive assertions (`BeEquivalentTo`, `ShouldBe(..., ignoreOrder: true)`) |
| Floating-point equality | 0.1 + 0.2 ≠ 0.3 | `decimal` for money; `Assert.Equal(expected, actual, precision)` or tolerance for `double` |
| Ports and files | "Address already in use", "file is locked" | Random ports (Testcontainers, `TestServer`), temp directories per test (`Directory.CreateTempSubdirectory()`) |
| External services (real HTTP APIs, SMTP, cloud) | Fails when the service is slow or down | Fake handler or WireMock (section [16](#16-testing-http-clients-with-a-fake-httpmessagehandler)); contract tests separately |
| `async void` tests or un-awaited tasks | Exceptions lost, failures attributed to the next test | Always `async Task`; the xUnit analyzer flags `async void` test methods |
| Test timeouts too tight | Fails on CI only | Generous timeouts as a safety net; measure performance with benchmarks, not tests |

A deterministic replacement for "sleep and hope":

```csharp
// file: testing/tests/Orders.Tests/EventuallyTests.cs
using Shouldly;

namespace Orders.Tests;

public class EventuallyTests
{
    [Fact]
    public async Task Await_a_signal_instead_of_sleeping()
    {
        var published = new TaskCompletionSource<OrderPlaced>(TaskCreationOptions.RunContinuationsAsynchronously);
        var publisher = new CallbackPublisher(e => published.TrySetResult(e));

        // Something publishes on a background thread, some time later:
        _ = Task.Run(async () =>
        {
            await Task.Yield();
            await publisher.PublishAsync(new OrderPlaced(Guid.NewGuid(), Guid.NewGuid(), 42m), CancellationToken.None);
        }, TestContext.Current.CancellationToken);

        // Wait for the event itself, with a generous upper bound instead of a fixed sleep.
        var evt = await published.Task.WaitAsync(TimeSpan.FromSeconds(10), TestContext.Current.CancellationToken);
        evt.Total.ShouldBe(42m);
    }

    private sealed class CallbackPublisher(Action<OrderPlaced> onPublish) : IEventPublisher
    {
        public Task PublishAsync(OrderPlaced evt, CancellationToken ct) { onPublish(evt); return Task.CompletedTask; }
    }
}
```

The test finishes as soon as the event arrives (microseconds here) and fails clearly after 10 seconds if it never does. To *find* flaky tests: run the suite repeatedly (`for i in $(seq 20); do dotnet test --no-build || break; done`), with different parallelism settings, and watch CI history; MTP's `--show-flaky-tests` option and the `Microsoft.Testing.Extensions.Retry` extension (`--retry-failed-tests 2`) help to detect and report flakes, but retries hide problems — use them as a temporary measure with a ticket, not a cure.

## 26. Organizing a test suite

### 26.1 Projects and names

- **One test project per production project** for unit tests (`Orders` → `Orders.Tests`), plus separate projects for **integration** (`Orders.Api.Tests`) and **slow/infra** tests (`Orders.Db.Tests`), so you can run fast tests constantly and slow ones in CI.
- Mirror the production namespaces and folders: `Orders.Pricing` is tested in `Orders.Tests/PricingTests.cs`.
- Name test classes after the unit (`OrderServiceTests`) and methods after the behavior (`Failed_payment_throws_and_leaves_the_order_New`). Some teams prefer one class per *scenario* (`When_paying_an_order`) with methods per expectation.
- Structure each test as **Arrange / Act / Assert** (Given/When/Then), separated by blank lines; one *act* per test.
- Use `InternalsVisibleTo` sparingly: testing through the public API keeps tests valid when internals change.

### 26.2 The test pyramid in this repository

| Layer | Project | Count here | Speed | What it catches |
|---|---|---|---|---|
| Unit | `Orders.Tests` | ~80 | milliseconds | Logic, rules, edge cases |
| Integration (in-memory host) | `Orders.Api.Tests` | 6 | ~1 s total | Routing, binding, JSON, DI, status codes |
| Integration (real database) | `Orders.Db.Tests` | 3 | seconds (container) | Mapping, SQL, migrations, transactions |
| Snapshot | `Orders.Snapshots.Tests` | 1 | milliseconds | Accidental contract changes |

Many fast unit tests, fewer integration tests, very few end-to-end tests (browser or deployed environment). Put the expensive layers behind traits or separate projects so `dotnet test --filter-not-trait "Category=Slow"` or a solution filter can skip them during development.

### 26.3 The whole suite

The final solution file lists every project:

```xml
<!-- file: testing/Orders.slnx -->
<Solution>
  <Folder Name="/src/">
    <Project Path="src/Orders/Orders.csproj" />
    <Project Path="src/Orders.Api/Orders.Api.csproj" />
  </Folder>
  <Folder Name="/tests/">
    <Project Path="tests/Orders.Tests/Orders.Tests.csproj" />
    <Project Path="tests/Orders.MSTest/Orders.MSTest.csproj" />
    <Project Path="tests/Orders.NUnit/Orders.NUnit.csproj" />
    <Project Path="tests/Orders.Api.Tests/Orders.Api.Tests.csproj" />
    <Project Path="tests/Orders.Db.Tests/Orders.Db.Tests.csproj" />
    <Project Path="tests/Orders.Snapshots.Tests/Orders.Snapshots.Tests.csproj" />
  </Folder>
</Solution>
```

```console
$ cd testing
$ DiffEngine_Disabled=true dotnet test --report-trx --results-directory ../all-results > all.txt; grep -oE "[A-Za-z.]+\.dll \(net11.0\|x64\) (passed|failed) \[[^]]*\]" all.txt | sort -u
Orders.MSTest.dll (net11.0|x64) passed [+11/x0/?0]
Orders.Tests.dll (net11.0|x64) passed [+80/x0/?4]
$ grep -E "^Test run summary" all.txt
Test run summary: Failed!
$ grep -m1 -o "Option '--report-trx' is provided by the '[^']*' extension. Add a package reference to use it." all.txt
Option '--report-trx' is provided by the 'Microsoft.Testing.Extensions.TrxReport' extension. Add a package reference to use it.
```

Only two of six test applications ran. `--report-trx` is not built into the platform; it comes from the `Microsoft.Testing.Extensions.TrxReport` package. `Orders.Tests` references it, the `MSTest` meta-package includes it, and the other four test applications rejected the unknown option (MTP exit code 5) and ran nothing. Platform options must be supported by **every** test application in the run. Add the extension to all test projects that do not have it yet, in one place — a `Directory.Build.targets`, because it is imported *after* the project file and can therefore look at the project's own `PackageReference` items:

```xml
<!-- file: testing/Directory.Build.targets -->
<Project>
  <!-- Every test project gets the TRX extension, unless it already references it explicitly. -->
  <ItemGroup Condition="'$(IsTestProject)' == 'true' and '@(PackageReference->WithMetadataValue('Identity', 'Microsoft.Testing.Extensions.TrxReport'))' == ''">
    <PackageReference Include="Microsoft.Testing.Extensions.TrxReport" />
  </ItemGroup>
</Project>
```

```console
$ cd testing
$ rm -rf ../all-results
$ DiffEngine_Disabled=true dotnet test --report-trx --results-directory ../all-results > all.txt; grep -oE "[A-Za-z.]+\.dll \(net11.0\|x64\) (passed|failed) \[[^]]*\]" all.txt | sort -u
Orders.Api.Tests.dll (net11.0|x64) passed [+6/x0/?0]
Orders.Db.Tests.dll (net11.0|x64) passed [+3/x0/?0]
Orders.MSTest.dll (net11.0|x64) passed [+11/x0/?0]
Orders.NUnit.dll (net11.0|x64) passed [+11/x0/?0]
Orders.Snapshots.Tests.dll (net11.0|x64) passed [+1/x0/?0]
Orders.Tests.dll (net11.0|x64) passed [+80/x0/?4]
$ grep -E "^Test run summary|^  (total|failed|succeeded|skipped)" all.txt
Test run summary: Passed!
  total: 116
  failed: 0
  succeeded: 112
  skipped: 4
$ ls ../all-results
Orders.Api.Tests_net11.0_x64.trx
Orders.Db.Tests_net11.0_x64.trx
Orders.MSTest_net11.0_x64.trx
Orders.NUnit_net11.0_x64.trx
Orders.Snapshots.Tests_net11.0_x64.trx
Orders.Tests_net11.0_x64.trx
merged
```

Six test applications ran in parallel, each writing its own TRX file for the CI system (the `merged` folder holds a combined copy). The four skipped tests are the deliberate examples from section [7.3](#73-skipping-and-explicit-tests) and the skipped theory row.

## 27. Coming from Java: JUnit, AssertJ, Mockito and friends

| Java | .NET | Notes |
|---|---|---|
| JUnit 5 (Jupiter) | xUnit v3 / MSTest 4 / NUnit | xUnit is closest in spirit (instance per test, no `@Before` needed) |
| `@Test` | `[Fact]` / `[TestMethod]` / `[Test]` | |
| `@ParameterizedTest` + `@CsvSource` / `@MethodSource` | `[Theory]` + `[InlineData]` / `[MemberData]` + `TheoryData<>` | Beware `double` literals for `decimal` parameters (section [5](#5-xunit-v3-facts-theories-and-data)) |
| `@BeforeEach` / `@AfterEach` | Constructor / `Dispose` (`IAsyncLifetime`) | |
| `@BeforeAll` / `@AfterAll` | `IClassFixture<T>` | Fixture object instead of static methods |
| JUnit extensions (`@ExtendWith`) | Fixtures, xUnit extensibility, MTP extensions | |
| `@Tag` | `[Trait]` / `[TestCategory]` / `[Category]` | |
| `@Disabled`, `Assumptions.assumeTrue` | `Skip = "..."`, `Assert.Skip*` | |
| `@Timeout` | `[Fact(Timeout = ms)]` | Cooperative via `TestContext.Current.CancellationToken` |
| `assertThrows` | `Assert.Throws<T>` | |
| AssertJ (`assertThat(x).isEqualTo(y)`) | AwesomeAssertions (`x.Should().Be(y)`), Shouldly (`x.ShouldBe(y)`) | FluentAssertions 8 is commercial |
| Hamcrest matchers | NUnit constraints (`Is.EqualTo`, `Has.Count`) | |
| Mockito (`mock`, `when().thenReturn()`, `verify`) | NSubstitute (`Substitute.For`, `.Returns`, `.Received`), Moq, FakeItEasy | Only interfaces/virtual members can be mocked |
| `ArgumentCaptor` | `Arg.Do<T>(list.Add)` (NSubstitute), `Callback` (Moq) | |
| `Clock.fixed(...)` | `FakeTimeProvider` | |
| WireMock | WireMock.Net, fake `HttpMessageHandler` | |
| `@SpringBootTest` + `MockMvc`/`WebTestClient` | `WebApplicationFactory<Program>` + `HttpClient` | In memory, no port |
| `@MockBean` / `@MockitoBean` | `ConfigureTestServices` + replacement registration | |
| Testcontainers (Java) | Testcontainers for .NET | Same project family, same concepts |
| Flyway clean / `@Sql` scripts | Respawn, EF Core migrations | |
| ApprovalTests, selfie | Verify | Verify 33+ requires a sponsorship declaration |
| jqwik, junit-quickcheck | FsCheck, CsCheck | |
| PIT (pitest) | Stryker.NET | |
| JaCoCo | Microsoft Code Coverage, coverlet + ReportGenerator | |
| JMH | BenchmarkDotNet | |
| ArchUnit | ArchUnitNET, NetArchTest | |
| Surefire / Failsafe split | Separate test projects + traits/filters | |
| `mvn test -Dtest=OrderTest#pay*` | `dotnet test --filter-class *OrderTests --filter-method *Pay*` | |

The Java series covers the Java side in [Java guide 04](../java/04-testing-logging-libraries.md).

## 28. Legacy you will still see

| You see | It is | Today |
|---|---|---|
| `xunit` 2.x package, `xunit.runner.visualstudio` 2.x, `Xunit.Abstractions` | xUnit v2 | `xunit.v3`; `ITestOutputHelper` is in namespace `Xunit`; `IAsyncLifetime` returns `ValueTask` |
| Test project with `OutputType` Library + `Microsoft.NET.Test.Sdk` | VSTest-era project | MTP executable project (section [9](#9-microsofttestingplatform-vs-vstest)) |
| `[ExpectedException(typeof(...))]` | MSTest v1/v2 attribute | Removed in MSTest 4: `Assert.ThrowsExactly<T>` |
| `[TestMethod("display name")]` | MSTest ≤ 3 display names | `[TestMethod(DisplayName = "...")]` |
| `Assert.AreEqual` in NUnit 4 code failing to compile | Classic asserts moved | `ClassicAssert.AreEqual` (`NUnit.Framework.Legacy`) or `Assert.That` |
| `dotnet test -- --report-trx`, `<TestingPlatformDotnetTestSupport>` | MTP through the VSTest bridge (.NET 8/9 SDK) | `global.json` `"test": { "runner": "Microsoft.Testing.Platform" }` |
| `--collect "XPlat Code Coverage"`, `.runsettings` | VSTest coverage and settings | `--coverage` / `--coverlet`, `testconfig.json` |
| `public partial class Program { }` at the end of `Program.cs` | Exposing `Program` to `WebApplicationFactory` | Generated automatically since .NET 10 |
| `UseInMemoryDatabase` in tests | EF Core InMemory provider | Testcontainers with the real engine |
| `Mock<ISystemClock>`, `DateTime.UtcNow` wrappers | Home-grown clocks | `TimeProvider` + `FakeTimeProvider` |
| `FluentAssertions` 8 in a commercial repository | License change (Jan 2025) | Pin 7.x or move to AwesomeAssertions/Shouldly |
| Moq 4.20.0–4.20.2 | SponsorLink versions (unlisted) | Moq 4.21.0, or NSubstitute/FakeItEasy |
| `[assembly: CollectionBehavior(DisableTestParallelization = true)]` | xUnit v2/v3-before-4.0 setting | `[assembly: Xunit.v3.Parallelization(Mode = Xunit.Sdk.ParallelMode.None)]` |
| `new PostgreSqlBuilder()` without an image | Testcontainers < 4.10 | `new PostgreSqlBuilder("postgres:17-alpine")` |

## 29. Best practices

1. **Test behavior, not implementation**: assert on results and observable effects; verify mock calls only at system boundaries.
2. **Make tests deterministic**: inject `TimeProvider`, seed random data, avoid sleeps, use unique data per test, sort before comparing.
3. **Keep the fast feedback loop fast**: unit tests in milliseconds; integration tests in separate projects; filters/traits for slow suites.
4. **Use real infrastructure where it matters**: `WebApplicationFactory` for the HTTP pipeline, Testcontainers for the database — the get-only-property mapping bug in section [19](#19-database-tests-with-testcontainers-and-respawn) was invisible to every other kind of test.
5. **Prefer fakes you own over mocks** for stateful collaborators (repositories, clocks); mock what is expensive or external.
6. **Pass `TestContext.Current.CancellationToken`** to async calls (xUnit1051).
7. **Opt in to Microsoft.Testing.Platform** with `global.json`; give every test project the extensions your CI uses (TRX, coverage).
8. **Fail CI on zero tests** (the MTP default) and use `--minimum-expected-tests` when filters are involved.
9. **Measure test quality occasionally** with mutation testing, not only coverage percentages.
10. **Check licenses** of test dependencies like any other dependency (FluentAssertions 8, Verify 33+).

## 30. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| `dotnet test` with xUnit v3 4.x (or MSTest/NUnit runners) without opting in to MTP | `error : Testing with VSTest target is no longer supported by Microsoft.Testing.Platform on .NET 10 SDK and later` | Add `"test": { "runner": "Microsoft.Testing.Platform" }` to `global.json` |
| `dotnet new xunit` | Creates an xUnit **v2** project | Install `xunit.v3.templates` or write the project file by hand |
| `decimal` theory parameters from `[InlineData(19.99)]` | `Expected 16.989999999999998436805981328` style failures | `TheoryData<decimal, ...>` or strings |
| A platform option only some test projects support | Other test apps fail with "Unknown option '--report-trx'" and run nothing | Reference the extension in every test project (`Directory.Build.targets`) |
| `[assembly: CollectionBehavior(DisableTestParallelization = true)]` on xUnit 4 | CS0619 obsolete error | `[assembly: Xunit.v3.Parallelization(Mode = Xunit.Sdk.ParallelMode.None)]` |
| `Timeout` used to test cancellation | Test reported "failed (canceled)" although assertions passed | Use your own `CancellationTokenSource`; `Timeout` is a safety net |
| Mocking a non-virtual member | Configuration silently ignored, real code runs | Mock interfaces; NSubstitute.Analyzers (NS1000) |
| `Times` ambiguous between Moq and FakeItEasy | CS0104 | One mocking library per project (or alias) |
| xUnit1051 on mock setups with `default` tokens | Build error with `TreatWarningsAsErrors` | `Arg.Any<CancellationToken>()` |
| MSTest.Sdk with Central Package Management | NU1506 duplicate `PackageVersion` items | Package-based MSTest setup, or don't list the extension packages centrally |
| Verify 33+ without a sponsorship declaration | Build error SC021 | Set the `Verify_*` property that matches your organization |
| Get-only properties with EF Core | Values silently not stored (default on read) | Map them explicitly; test with a real database |
| Database tests in parallel against one shared database with resets | Random "not found"/"expected 1 but was 2" | One collection, no parallelization, or a database per class |
| EF Core InMemory provider in tests | Tests pass, production SQL fails | Testcontainers |
| `PositiveInt`/default generators in property tests | Properties pass because large values are never generated | Use generators that cover the domain, with shrinkers |
| BenchmarkDotNet 0.15.x on .NET 11 | `GetRuntimeVersion not implemented for NotRecognized` | `--inProcess` / `[InProcess]`, or a 0.16 preview |
| Snapshot tests accepted without review | Bugs enshrined in `.verified` files | Review diffs like code; keep snapshots small and scrubbed |
| Shared singletons in `WebApplicationFactory` | Tests depend on each other's data | Unique IDs per test; reset fakes; a factory per class |
| `async void` test methods | Failures not reported or attributed to other tests | `async Task` |
| Coverage as a target | High coverage, weak assertions | Mutation testing; review tests |

## 31. Cheat sheet

```console
$ # skip-test
# --- project setup (xUnit v3 + MTP) ---
# global.json:            { "test": { "runner": "Microsoft.Testing.Platform" } }
# test .csproj:           <OutputType>Exe</OutputType> + <PackageReference Include="xunit.v3" Version="4.0.4" />
dotnet new install xunit.v3.templates && dotnet new xunit3 -o tests/X.Tests

# --- run ---
dotnet test                                   # solution/project in the current folder
dotnet test --project tests/X.Tests --no-build -c Release
dotnet run --project tests/X.Tests            # run the test app directly
dotnet test --list-tests
dotnet test --output Detailed                 # show passing tests too

# --- filter (xUnit v3) ---
dotnet test --filter-class "*OrderTests" --filter-method "*Pay*" --filter-trait "Category=Fast"
dotnet test --filter-not-trait "Category=Slow"
dotnet test --filter-query "/*/Orders.Tests/OrderTests/*[Category=Fast]"
dotnet test --explicit only
# --- filter (MSTest / NUnit) ---
dotnet test --filter "TestCategory=Rules&FullyQualifiedName~Order"

# --- reports, coverage, safety nets ---
dotnet test --report-trx --results-directory TestResults
dotnet test --coverage --coverage-output-format cobertura --coverage-output cov.xml
dotnet reportgenerator -reports:**/cov.xml -targetdir:report -reporttypes:"Html;TextSummary"
dotnet test --minimum-expected-tests 50 --maximum-failed-tests 10 --timeout 20m

# --- mutation testing ---
dotnet tool install dotnet-stryker && dotnet stryker --test-runner mtp [--mutate "**/Pricing.cs"] [--since:main] [--break-at 60]
```

```csharp
// xUnit v3 essentials (fragments)
[Fact] public void Name() { }
[Theory, InlineData(1, 2)] public void Name(int a, int b) { }
[Theory, MemberData(nameof(Rows))] ...   public static TheoryData<int, string> Rows => new() { { 1, "a" } };
public class T(ITestOutputHelper output) : IClassFixture<Fixture>, IAsyncLifetime { ... }
TestContext.Current.CancellationToken;  Assert.Skip("reason");  [Fact(Skip = "...", Explicit = true, Timeout = 1000)]
[Trait("Category", "Slow")]   [Collection("db")]   [assembly: AssemblyFixture(typeof(DbFixture))]

// NSubstitute
var gw = Substitute.For<IPaymentGateway>();
gw.ChargeAsync(Arg.Any<Guid>(), 25m, Arg.Any<CancellationToken>()).Returns(new PaymentResult(true));
await gw.Received(1).ChargeAsync(id, 25m, Arg.Any<CancellationToken>());

// Time, logs, HTTP
var clock = new FakeTimeProvider(start); clock.Advance(TimeSpan.FromMinutes(31));
var log = new FakeLogger<T>(); log.Collector.GetSnapshot(); log.LatestRecord;
new HttpClient(new FakeHttpHandler(req => new HttpResponseMessage(HttpStatusCode.OK)));

// ASP.NET Core + database
public class ApiTests(WebApplicationFactory<Program> f) : IClassFixture<WebApplicationFactory<Program>>
builder.ConfigureTestServices(s => { s.RemoveAll<IPaymentGateway>(); s.AddSingleton(fake); });
var pg = new PostgreSqlBuilder("postgres:17-alpine").Build(); await pg.StartAsync(); pg.GetConnectionString();
var respawner = await Respawner.CreateAsync(conn, new() { DbAdapter = DbAdapter.Postgres }); await respawner.ResetAsync(conn);
```

## 32. Official references

- Testing in .NET (overview, `dotnet test`): https://learn.microsoft.com/dotnet/core/testing/
- `dotnet test` with Microsoft.Testing.Platform: https://learn.microsoft.com/dotnet/core/tools/dotnet-test-mtp , https://learn.microsoft.com/dotnet/core/testing/unit-testing-with-dotnet-test
- Microsoft.Testing.Platform overview and extensions: https://learn.microsoft.com/dotnet/core/testing/microsoft-testing-platform-intro , code coverage: https://learn.microsoft.com/dotnet/core/testing/microsoft-testing-platform-code-coverage
- xUnit v3: https://xunit.net/docs/getting-started/v3/whats-new , MTP: https://xunit.net/docs/getting-started/v3/microsoft-testing-platform , query filters: https://xunit.net/docs/query-filter-language , release notes: https://xunit.net/releases/v3/4.0.0
- MSTest: https://learn.microsoft.com/dotnet/core/testing/unit-testing-mstest-intro , migration v3→v4: https://learn.microsoft.com/dotnet/core/testing/unit-testing-mstest-migration-v3-v4
- NUnit: https://docs.nunit.org/ , NUnit 5 breaking changes: https://docs.nunit.org/articles/nunit/V5BreakingChanges.html
- Shouldly: https://docs.shouldly.org/ , AwesomeAssertions: https://awesomeassertions.org/ , FluentAssertions license FAQ: https://xceed.com/fluent-assertions-faq/
- NSubstitute: https://nsubstitute.github.io/ , Moq: https://github.com/devlooped/moq , FakeItEasy: https://fakeiteasy.github.io/
- FakeTimeProvider: https://learn.microsoft.com/dotnet/api/microsoft.extensions.time.testing.faketimeprovider , FakeLogger: https://learn.microsoft.com/dotnet/api/microsoft.extensions.logging.testing.fakelogger
- Integration tests in ASP.NET Core: https://learn.microsoft.com/aspnet/core/test/integration-tests
- Testcontainers for .NET: https://dotnet.testcontainers.org/ , Respawn: https://github.com/jbogard/Respawn
- EF Core testing guidance: https://learn.microsoft.com/ef/core/testing/
- Verify: https://github.com/VerifyTests/Verify , maintenance fee: https://github.com/VerifyTests/Verify/blob/main/docs/maintenance-fee.md
- FsCheck: https://fscheck.github.io/FsCheck/ , CsCheck: https://github.com/AnthonyLloyd/CsCheck
- Stryker.NET: https://stryker-mutator.io/docs/stryker-net/introduction/
- ReportGenerator: https://github.com/danielpalme/ReportGenerator
- AutoFixture: https://github.com/AutoFixture/AutoFixture , Bogus: https://github.com/bchavez/Bogus
- BenchmarkDotNet: https://benchmarkdotnet.org/

