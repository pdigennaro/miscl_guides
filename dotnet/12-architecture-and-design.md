# Architecture and Design in .NET: Patterns, Clean Architecture, DDD and CQRS

Architecture is the set of decisions that are expensive to change later: where code lives, which part may depend on which, how errors travel, and where business rules are enforced. Design is the same question at a smaller scale: how one class or function is shaped.
This guide shows how to make those decisions in modern C# (C# 15, .NET 11). It starts with design principles and the classic Gang of Four (GoF) patterns, rewritten with delegates, records, pattern matching and dependency injection instead of deep class hierarchies. It then covers functional techniques (immutability, `Result` types, the new C# 15 union types), the main architecture styles (layered, clean, hexagonal, vertical slice), Domain-Driven Design (DDD) tactical patterns, CQRS with and without a mediator library, modular monoliths, and architecture tests that keep the rules from eroding. It ends with a step-by-step refactoring of a messy orders endpoint into a clean structure, with the tests passing after every step.

Versions are a snapshot as of December 2026: **.NET 11** and **C# 15**, with notes for **.NET 10 LTS**. Every example with a `// file:` header was built and run with the .NET 11.0.100 SDK on Linux; the `console` blocks show the real output. Library versions were checked on nuget.org in December 2026, and the licensing of MediatR and AutoMapper was checked against the publisher's own license text.

Related guides: the language features used here (records, pattern matching, interfaces) are in [guide 01](01-csharp-language.md); dependency injection lifetimes and keyed services in [guide 06](06-hosting-di-config-logging.md); minimal APIs, `ProblemDetails` and `IExceptionHandler` in [guide 07](07-aspnet-core.md); EF Core mapping in [guide 08](08-data-access-and-ef-core.md); messaging and the outbox in [guide 09](09-distributed-systems-and-aspire.md); test frameworks in [guide 05](05-testing.md).

## Table of Contents

1. [What architecture is for](#1-what-architecture-is-for)
2. [SOLID in C#](#2-solid-in-c)
3. [Composition over inheritance and other principles](#3-composition-over-inheritance-and-other-principles)
4. [Creational patterns: factory, builder, singleton](#4-creational-patterns-factory-builder-singleton)
5. [Structural patterns: adapter and decorator](#5-structural-patterns-adapter-and-decorator)
6. [Behavioral patterns: strategy, observer, command, chain, template method](#6-behavioral-patterns-strategy-observer-command-chain-template-method)
7. [The specification pattern](#7-the-specification-pattern)
8. [Functional style: immutability and pure functions](#8-functional-style-immutability-and-pure-functions)
9. [Result and Option types, unions and closed hierarchies](#9-result-and-option-types-unions-and-closed-hierarchies)
10. [Architecture styles: layered, clean, hexagonal, vertical slice](#10-architecture-styles-layered-clean-hexagonal-vertical-slice)
11. [Enforcing dependency rules with project references](#11-enforcing-dependency-rules-with-project-references)
12. [DDD tactical patterns on the orders service](#12-ddd-tactical-patterns-on-the-orders-service)
13. [Persisting aggregates and dispatching domain events](#13-persisting-aggregates-and-dispatching-domain-events)
14. [CQRS with and without a mediator](#14-cqrs-with-and-without-a-mediator)
15. [Modular monolith](#15-modular-monolith)
16. [Architecture tests with NetArchTest and ArchUnitNET](#16-architecture-tests-with-netarchtest-and-archunitnet)
17. [Error handling strategy](#17-error-handling-strategy)
18. [Validation layering](#18-validation-layering)
19. [Mapping between layers](#19-mapping-between-layers)
20. [Anti-patterns](#20-anti-patterns)
21. [Refactoring walkthrough: from one file to a clean structure](#21-refactoring-walkthrough-from-one-file-to-a-clean-structure)
22. [Coming from Java](#22-coming-from-java)
23. [Legacy you will still see](#23-legacy-you-will-still-see)
24. [Best practices](#24-best-practices)
25. [Common pitfalls](#25-common-pitfalls)
26. [Cheat sheet](#26-cheat-sheet)
27. [Official references](#27-official-references)

---

## 1. What architecture is for

Good architecture is not about having many layers or many projects. It is about three practical goals:


## 1. What architecture is for

Good architecture is not about having many layers or projects. It serves three practical goals:

| Goal | In practice | Typical .NET tools |
|---|---|---|
| **Change is cheap** | A new business rule touches one place; a new database touches one project | Dependency inversion, interfaces at boundaries, small cohesive classes |
| **Rules are enforced** | Code cannot reach an invalid state; the domain cannot call the web layer | Encapsulated aggregates, `internal`, project references, architecture tests |
| **Behavior is testable** | Business logic is tested in milliseconds, without a server or database | Pure functions, ports and adapters, `TimeProvider`, in-memory fakes |

Two terms appear everywhere: **coupling** (how much one piece of code must know about another) and **cohesion** (how much the parts of one module belong together). Aim for low coupling between modules and high cohesion inside them.

Every pattern adds indirection, and indirection has a cost. A 200-line CRUD service does not need four projects and a mediator. Use the simplest structure that keeps the three goals, and add structure when the code asks for it; [section 21](#21-refactoring-walkthrough-from-one-file-to-a-clean-structure) shows this incremental approach.

**Running example.** As in the rest of the series, examples use the **orders service** (`Order`, `OrderItem`, `OrderStatus`, `IOrderRepository`, `CreateOrderRequest`, `OrderPlaced`). Small examples are file-based apps (`dotnet run file.cs`); larger ones are solutions with xUnit v3 tests.

**Running tests.** Test projects use **xUnit v3** (4.0.4) on **Microsoft.Testing.Platform** (MTP). With the .NET 10 and 11 SDKs, `dotnet test` must be told to use MTP with a `global.json` next to the solution; without it, it fails with *"Testing with VSTest target is no longer supported by Microsoft.Testing.Platform on .NET 10 SDK and later"* ([guide 05](05-testing.md)):

```json
{ "test": { "runner": "Microsoft.Testing.Platform" } }
```

---

## 2. SOLID in C#

SOLID is five design principles collected by Robert C. Martin: guidelines for keeping classes small and replaceable, not laws.

| Letter | Principle | Meaning |
|---|---|---|
| S | Single Responsibility | A class has one reason to change |
| O | Open/Closed | Add behavior by adding code, not by editing working code |
| L | Liskov Substitution | A subtype works everywhere its base type works |
| I | Interface Segregation | Clients do not depend on methods they do not use |
| D | Dependency Inversion | Policy depends on abstractions; details implement them |

### S: Single Responsibility Principle

"One reason to change" means one *actor* or *concern* that can ask for a change. A typical violation is an `OrderProcessor.Process` method that computes the total, applies the discount policy, appends to a CSV file, sends an e-mail through `SmtpClient` and logs, all inline: four reasons to change in one method. After the split, each class has one job and the coordinator only orchestrates:

```csharp
// file: solid/srp.cs
var processor = new OrderProcessor(new PriceCalculator(), new InMemoryOrderStore(), new ConsoleNotifier());
processor.Process(new Order(1, "ana@example.com", [new OrderItem("BOOK", 2, 30m), new OrderItem("PEN", 5, 10m)]));

public record OrderItem(string Sku, int Quantity, decimal UnitPrice);
public record Order(int Id, string Email, List<OrderItem> Items);

public class PriceCalculator                                   // reason to change: pricing rules
{
    public decimal Total(Order order)
    {
        var total = order.Items.Sum(i => i.UnitPrice * i.Quantity);
        return total > 100 ? total * 0.9m : total;
    }
}

public interface IOrderStore { void Save(Order order, decimal total); }   // reason: storage technology
public class InMemoryOrderStore : IOrderStore
{
    public List<(int Id, decimal Total)> Rows { get; } = [];
    public void Save(Order order, decimal total) => Rows.Add((order.Id, total));
}

public interface INotifier { void OrderConfirmed(Order order, decimal total); }  // reason: notification channel
public class ConsoleNotifier : INotifier
{
    public void OrderConfirmed(Order order, decimal total) =>
        Console.WriteLine($"To {order.Email}: order {order.Id} confirmed, total {total:0.00}");
}

public class OrderProcessor(PriceCalculator prices, IOrderStore store, INotifier notifier)  // reason: the workflow
{
    public void Process(Order order)
    {
        var total = prices.Total(order);
        store.Save(order, total);
        notifier.OrderConfirmed(order, total);
    }
}
```

```console
$ cd solid
$ dotnet run srp.cs
To ana@example.com: order 1 confirmed, total 99.00
```

The total is 110, over 100, so the 10% discount applies. Do not go too far: one class per method, or `PriceCalculator` plus `PriceCalculatorHelper`, is not SRP. Split when there really are different reasons to change.

### O: Open/Closed Principle

The classic smell is a `switch` on a type code that grows every time the business adds a case (`"standard" => 4.99m, "express" => ..., "pickup" => 0m`). Instead, each case is a class behind an interface; adding "drone delivery" means adding a class and one registration, without touching working code:

```csharp
// file: solid/ocp.cs
var calculator = new ShippingCalculator([new StandardShipping(), new ExpressShipping(), new PickupShipping()]);
foreach (var method in new[] { "standard", "express", "pickup" })
    Console.WriteLine($"{method,-8} {calculator.Cost(method, weightKg: 4m),6:0.00}");

public interface IShippingMethod { string Name { get; } decimal Cost(decimal weightKg); }
public sealed class StandardShipping : IShippingMethod { public string Name => "standard"; public decimal Cost(decimal kg) => 4.99m; }
public sealed class ExpressShipping : IShippingMethod { public string Name => "express"; public decimal Cost(decimal kg) => 9.99m + kg * 0.5m; }
public sealed class PickupShipping : IShippingMethod { public string Name => "pickup"; public decimal Cost(decimal kg) => 0m; }

public sealed class ShippingCalculator(IEnumerable<IShippingMethod> methods)
{
    private readonly Dictionary<string, IShippingMethod> _byName = methods.ToDictionary(m => m.Name);
    public decimal Cost(string method, decimal weightKg) =>
        _byName.TryGetValue(method, out var m) ? m.Cost(weightKg) : throw new ArgumentException($"Unknown method '{method}'");
}
```

```console
$ cd solid
$ dotnet run ocp.cs
standard   4.99
express   11.99
pickup     0.00
```

In a DI container, registering several `IShippingMethod` implementations gives you all of them as `IEnumerable<IShippingMethod>`; keyed services ([section 4](#4-creational-patterns-factory-builder-singleton)) are the alternative when you resolve one by key. The `switch` is not always wrong: for a closed, stable set (the four `OrderStatus` values), a `switch` expression with compiler-checked exhaustiveness is simpler. Apply Open/Closed to the axes that actually change.

### L: Liskov Substitution Principle

Code that works with a base type must keep working with any subtype. The BCL's own example is `ReadOnlyCollection<T>`, which implements `IList<T>` but throws on `Add`. The same happens with your own types:

```csharp
// file: solid/lsp.cs
IDiscount[] discounts = [new PercentageDiscount(10), new NoDiscountForSaleItems(), new NoDiscount()];
foreach (var d in discounts)
{
    try { Console.WriteLine($"{d.GetType().Name}: {d.Apply(50m)}"); }
    catch (Exception ex) { Console.WriteLine($"{d.GetType().Name}: {ex.GetType().Name}"); }
}

public interface IDiscount { decimal Apply(decimal price); }
public sealed class PercentageDiscount(decimal percent) : IDiscount
{
    public decimal Apply(decimal price) => price - price * percent / 100;
}
public sealed class NoDiscountForSaleItems : IDiscount         // violates LSP: callers do not expect an exception
{
    public decimal Apply(decimal price) => throw new NotSupportedException();
}
public sealed class NoDiscount : IDiscount                     // the fix: a "null object" that honors the contract
{
    public decimal Apply(decimal price) => price;
}
```

```console
$ cd solid
$ dotnet run lsp.cs
PercentageDiscount: 45
NoDiscountForSaleItems: NotSupportedException
NoDiscount: 50
```

Signs of an LSP violation: `NotSupportedException` or `NotImplementedException` in an override, `if (x is SpecialSubtype)` checks in callers, and overrides that reject inputs the base type accepts. If some implementations genuinely cannot do an operation, split the interface. (Also note that `45` prints without decimals: a `decimal` keeps the *scale* produced by the calculation, so always format money explicitly.)

### I: Interface Segregation Principle

A "fat" `IOrderRepository` with `Find`, `ListByCustomer`, `Add`, `Delete` and `RebuildSearchIndex` forces every consumer to depend on everything. Small role interfaces fix it; one class can still implement all of them, and test doubles become tiny:

```csharp
public interface IOrderReader { IReadOnlyList<Order> ListByCustomer(string customer); }
public interface IOrderWriter { void Add(Order order); }
public sealed class InMemoryOrders : IOrderReader, IOrderWriter { /* both */ }
public sealed class CustomerReport(IOrderReader orders) { /* reads only: a one-method fake is enough in tests */ }
```

In a DI container, register the implementation once and forward both interfaces to it:

```csharp
services.AddScoped<InMemoryOrders>();
services.AddScoped<IOrderReader>(sp => sp.GetRequiredService<InMemoryOrders>());
services.AddScoped<IOrderWriter>(sp => sp.GetRequiredService<InMemoryOrders>());
```

`AddScoped<IOrderReader, InMemoryOrders>()` plus `AddScoped<IOrderWriter, InMemoryOrders>()` would create *two* instances per scope, a classic bug when the class holds state.

### D: Dependency Inversion Principle

High-level policy should not depend on low-level details (SMTP, SQL, a vendor SDK); both depend on an abstraction, and **the abstraction belongs to the high-level side**. That ownership is the *inversion*: the business code defines `IPaymentGateway` in its own terms, and the Stripe adapter in the infrastructure implements it. A `CheckoutService` that writes `new StripeClient("sk_live_...")` cannot be tested or replaced.

```csharp
// file: solid/dip.cs
var checkout = new CheckoutService(new FakeGateway());   // in production: a StripeGateway adapter
Console.WriteLine(checkout.Checkout(orderId: 7, amount: 42.50m));
Console.WriteLine(checkout.Checkout(orderId: 8, amount: 0m));

public interface IPaymentGateway { PaymentResult Charge(int orderId, decimal amount); }  // owned by the business side
public record PaymentResult(bool Success, string Reference);

public sealed class CheckoutService(IPaymentGateway payments)
{
    public string Checkout(int orderId, decimal amount)
    {
        if (amount <= 0) return $"order {orderId}: nothing to charge";
        var result = payments.Charge(orderId, amount);
        return result.Success ? $"order {orderId}: paid ({result.Reference})" : $"order {orderId}: payment failed";
    }
}

public sealed class FakeGateway : IPaymentGateway
{
    public PaymentResult Charge(int orderId, decimal amount) => new(true, $"FAKE-{orderId:D5}");
}
```

```console
$ cd solid
$ dotnet run dip.cs
order 7: paid (FAKE-00007)
order 8: nothing to charge
```

Dependency *inversion* (a principle) is not dependency *injection* (supplying dependencies, usually through constructors) nor an IoC *container* (a library that injects for you). This example follows DIP with no container at all.

---

## 3. Composition over inheritance and other principles

Inheritance is the strongest coupling in object-oriented code: a subclass depends on the base class's *implementation*, including the order in which virtual methods call each other (the "fragile base class" problem). The usual sign that inheritance was the wrong tool is a subclass explosion: `EmailNotifier`, `RetryingEmailNotifier`, `LoggingRetryingSmsNotifier`... Composition builds the same behavior from small objects that combine in any order (a runnable version with DI wiring is in [section 5](#5-structural-patterns-adapter-and-decorator)):

```csharp
INotifier notifier = new LoggingNotifier(new RetryingNotifier(new SmsNotifier(), attempts: 3));

public sealed class RetryingNotifier(INotifier inner, int attempts) : INotifier
{
    public void Send(string to, string message)
    {
        for (var i = 1; ; i++)
        {
            try { inner.Send(to, message); return; }
            catch (IOException) when (i < attempts) { }    // retry transient failures
        }
    }
}
```

(In real code, use `Microsoft.Extensions.Resilience`/Polly for retries, [guide 09](09-distributed-systems-and-aspire.md).) Inheritance is right when there is a true "is-a" relationship and the base class was designed for extension: `BackgroundService`, `DbContext`, `JsonConverter<T>`. In your own code, make classes **`sealed` by default** (analyzer CA1852 suggests it for internal types), use interfaces for polymorphism, and C# 15 `closed` hierarchies or unions for closed sets of variants ([section 9](#9-result-and-option-types-unions-and-closed-hierarchies)).

| Principle | Meaning | In C# |
|---|---|---|
| **DRY** | Every piece of *knowledge* has one home | Two pieces of code that look alike but change for different reasons are *not* duplication |
| **YAGNI** | Do not build for imagined needs | No 30-method `IRepository<T>` "in case" |
| **KISS** | Keep it simple | A `static` pure function often beats a class + interface + factory |
| **Law of Demeter / Tell, don't ask** | Ask an object to act instead of reading its internals | `order.Pay(amount)` instead of `if (order.Status == New) order.Status = Paid` |
| **Explicit dependencies** | Declare needs in the constructor | `class OrderService(IOrderRepository repo, TimeProvider clock)` |
| **Fail fast** | Reject invalid input at the boundary, invalid state at construction | `ArgumentException.ThrowIfNullOrEmpty(sku)`, factory methods |

`TimeProvider` (.NET 8+) is a dependency like any other: code that calls `DateTime.UtcNow` cannot be tested for "orders expire after 30 minutes"; inject it and use `FakeTimeProvider` in tests. Static *pure functions* are fine; static *state* is the problem.

---

## 4. Creational patterns: factory, builder, singleton

The GoF book (1994) described 23 patterns in C++ and Smalltalk terms. In C#, many collapse into a language feature (delegates, `IEnumerable`, events, `Lazy<T>`) or into the DI container. This and the next sections show the modern shape.

### Factory: static factory methods and keyed services

The simplest factory is a static method on the type: it can validate, normalize, and give a construction path a name, which a constructor cannot do well. When the choice of implementation depends on run-time data and the products need DI services, use **keyed services** (.NET 8+), which replace most hand-written "switch on a string" factories:

```csharp
// file: patterns/factory.cs
#:package Microsoft.Extensions.DependencyInjection@11.0.0
using Microsoft.Extensions.DependencyInjection;

// 1. Static factory with validation
Console.WriteLine($"{Money.Euros(12.5m)} | {Money.Of(7.255m, "usd")}");
try { Money.Of(1m, "euro"); } catch (ArgumentException ex) { Console.WriteLine(ex.Message); }

// 2. Keyed services behind a small factory
var services = new ServiceCollection();
services.AddKeyedSingleton<IPaymentGateway, CardGateway>("card");
services.AddKeyedSingleton<IPaymentGateway, PayPalGateway>("paypal");
services.AddSingleton<PaymentGatewayFactory>();
using var sp = services.BuildServiceProvider();
var gateways = sp.GetRequiredService<PaymentGatewayFactory>();
foreach (var method in new[] { "card", "paypal", "bitcoin" })
    Console.WriteLine(gateways.For(method)?.Charge(20m) ?? $"unsupported payment method '{method}'");

public readonly record struct Money
{
    public decimal Amount { get; }
    public string Currency { get; }
    private Money(decimal amount, string currency) => (Amount, Currency) = (amount, currency);

    public static Money Of(decimal amount, string currency)
    {
        ArgumentOutOfRangeException.ThrowIfNegative(amount);
        if (currency is not { Length: 3 }) throw new ArgumentException("Currency must be an ISO code", nameof(currency));
        return new Money(decimal.Round(amount, 2), currency.ToUpperInvariant());
    }
    public static Money Euros(decimal amount) => Of(amount, "EUR");
    public override string ToString() => $"{Amount:0.00} {Currency}";
}

public interface IPaymentGateway { string Charge(decimal amount); }
public sealed class CardGateway : IPaymentGateway { public string Charge(decimal amount) => $"card charged {amount}"; }
public sealed class PayPalGateway : IPaymentGateway { public string Charge(decimal amount) => $"paypal charged {amount}"; }

// Composition-root code may know IServiceProvider; business classes should not (section 20)
public sealed class PaymentGatewayFactory(IServiceProvider sp)
{
    public IPaymentGateway? For(string method) => sp.GetKeyedService<IPaymentGateway>(method);
}
```

```console
$ cd patterns
$ dotnet run factory.cs
12.50 EUR | 7.26 USD
Currency must be an ISO code (Parameter 'currency')
card charged 20
paypal charged 20
unsupported payment method 'bitcoin'
```

`decimal.Round` uses banker's rounding by default (`MidpointRounding.ToEven`), yet `7.255` became `7.26`, because the digit before the 5 is odd. A record struct still has a public parameterless constructor (`default(Money)` has a `null` currency); if an invalid default is dangerous, use a `sealed record` class. To create an object that needs both DI services and run-time arguments, use `ActivatorUtilities.CreateInstance<T>(sp, args)`.

### Builder

C# needs builders less than Java: object initializers, `required` properties, optional arguments and records with `with` cover most cases. Builders still shine for **test data** (every field has a sensible default) and for fluent configuration APIs (`WebApplication.CreateBuilder`, EF Core's `ModelBuilder`).

```csharp
// file: patterns/builder.cs
var order = new OrderBuilder().WithItem("BOOK", 2, 15m).WithItem("PEN", 1, 3m).Build();
Console.WriteLine(order);
var paid = new OrderBuilder().Paid().Build();
var shipped = paid with { Status = OrderStatus.Shipped };      // records: "same but different", no builder needed
Console.WriteLine($"{paid.Status} -> {shipped.Status}, {paid.Items.Count} default item(s)");

public enum OrderStatus { New, Paid, Shipped, Cancelled }
public sealed record OrderItem(string Sku, int Quantity, decimal UnitPrice);
public sealed record Order(int Id, string Customer, OrderStatus Status, IReadOnlyList<OrderItem> Items)
{
    public override string ToString() => $"Order {Id} for {Customer}: {Items.Count} items, total {Items.Sum(i => i.Quantity * i.UnitPrice):0.00}, {Status}";
}

public sealed class OrderBuilder
{
    private string _customer = "test-customer";
    private OrderStatus _status = OrderStatus.New;
    private readonly List<OrderItem> _items = [];

    public OrderBuilder For(string customer) { _customer = customer; return this; }
    public OrderBuilder WithItem(string sku, int qty, decimal price) { _items.Add(new(sku, qty, price)); return this; }
    public OrderBuilder Paid() { _status = OrderStatus.Paid; return this; }

    // Copy the list: reusing the builder must not change orders already built
    public Order Build() => new(1, _customer, _status, _items.Count > 0 ? [.. _items] : [new OrderItem("DEFAULT", 1, 10m)]);
}
```

```console
$ cd patterns
$ dotnet run builder.cs
Order 1 for test-customer: 2 items, total 33.00, New
Paid -> Shipped, 1 default item(s)
```

### Singleton: let the container own the lifetime

The classic singleton (private constructor, static `Instance` backed by a thread-safe `Lazy<T>`) is a global variable: it hides a dependency, shares state between tests and cannot be faked. Register a normal class instead; the container creates it once:

```csharp
services.AddSingleton<SkuCatalog>();      // one instance for the whole app
services.AddTransient<PriceLookup>();     // a new lookup each time, all sharing the same catalog
```

Singletons **must be thread-safe** (every request uses them at once; [guide 03](03-async-and-concurrency.md)) and **must not capture scoped services** such as a `DbContext`. That "captive dependency" is detected at startup when `ValidateScopes` is on, the default in Development ([guide 06](06-hosting-di-config-logging.md)).

---

## 5. Structural patterns: adapter and decorator

### Adapter

An **adapter** converts the interface of something you do not control (a vendor SDK, a legacy library) into the interface your code expects. It is the "adapter" of *ports and adapters* ([section 10](#10-architecture-styles-layered-clean-hexagonal-vertical-slice)). Here a legacy carrier API works with grams and numeric error codes; the application wants an `IShippingRates` port in its own terms:

```csharp
// file: patterns/adapter.cs
IShippingRates rates = new LegacyCarrierAdapter(new LegacyCarrierApi());
Console.WriteLine(rates.Quote(new Parcel(WeightKg: 1.25m, Country: "IT")));
Console.WriteLine(rates.Quote(new Parcel(WeightKg: 3m, Country: "XX")));

// --- Port: owned by the application, in its own language ---
public record Parcel(decimal WeightKg, string Country);
public abstract record ShippingQuote;
public sealed record Quoted(decimal Price, int Days) : ShippingQuote;
public sealed record NotAvailable(string Reason) : ShippingQuote;
public interface IShippingRates { ShippingQuote Quote(Parcel parcel); }

// --- Third-party code you cannot change ---
public sealed class LegacyCarrierApi
{
    // returns price in cents; errorCode 0 = ok, 17 = destination not served
    public int GetRate(int grams, string iso2, out int errorCode, out int transitDays)
    {
        if (iso2 == "XX") { errorCode = 17; transitDays = 0; return 0; }
        errorCode = 0; transitDays = iso2 == "IT" ? 2 : 5;
        return 500 + grams / 100 * 20;
    }
}

// --- Adapter: translation only, no business rules ---
public sealed class LegacyCarrierAdapter(LegacyCarrierApi api) : IShippingRates
{
    public ShippingQuote Quote(Parcel parcel)
    {
        var cents = api.GetRate((int)(parcel.WeightKg * 1000), parcel.Country, out var error, out var days);
        return error switch
        {
            0 => new Quoted(cents / 100m, days),
            17 => new NotAvailable($"carrier does not serve {parcel.Country}"),
            _ => throw new InvalidOperationException($"carrier error {error}")
        };
    }
}
```

```console
$ cd patterns
$ dotnet run adapter.cs
Quoted { Price = 7.4, Days = 2 }
NotAvailable { Reason = carrier does not serve XX }
```

Keep adapters thin (translation, not logic), make the port speak the domain's language (`NotAvailable`, not error code 17), and test adapters with integration tests against the real thing.

### Decorator

A **decorator** wraps an object that implements an interface and adds behavior (logging, caching, retries, metrics) before or after delegating to it; [section 3](#3-composition-over-inheritance-and-other-principles) built one by hand. The built-in DI container has no `Decorate` method. Either register with a factory lambda:

```csharp
services.AddSingleton<SqlOrderRepository>();
services.AddSingleton<IOrderRepository>(sp =>
    new LoggingOrderRepository(new CachingOrderRepository(sp.GetRequiredService<SqlOrderRepository>())));
```

or use **Scrutor** (MIT), whose `Decorate<TService, TDecorator>()` does it in one line and also supports open generics ([section 14](#14-cqrs-with-and-without-a-mediator)):

```csharp
// file: patterns/decorator.cs
#:package Microsoft.Extensions.DependencyInjection@11.0.0
#:package Scrutor@7.0.0
using Microsoft.Extensions.DependencyInjection;

// Decorators are applied in registration order: the LAST one is the outermost
var services = new ServiceCollection();
services.AddSingleton<IOrderRepository, SqlOrderRepository>();
services.Decorate<IOrderRepository, CachingOrderRepository>();
services.Decorate<IOrderRepository, LoggingOrderRepository>();

using var sp = services.BuildServiceProvider();
var repo = sp.GetRequiredService<IOrderRepository>();
Console.WriteLine($"resolved: {repo.GetType().Name}");
repo.Find(42);
repo.Find(42);   // served by the cache

public record Order(int Id, decimal Total);
public interface IOrderRepository { Order? Find(int id); }

public sealed class SqlOrderRepository : IOrderRepository
{
    public Order? Find(int id) { Console.WriteLine($"  SQL: SELECT ... WHERE id = {id}"); return new Order(id, 99m); }
}

public sealed class CachingOrderRepository(IOrderRepository inner) : IOrderRepository
{
    private readonly Dictionary<int, Order?> _cache = [];
    public Order? Find(int id)
    {
        if (_cache.TryGetValue(id, out var hit)) { Console.WriteLine($"  cache hit {id}"); return hit; }
        return _cache[id] = inner.Find(id);
    }
}

public sealed class LoggingOrderRepository(IOrderRepository inner) : IOrderRepository
{
    public Order? Find(int id)
    {
        Console.WriteLine($"  -> Find({id})");
        var result = inner.Find(id);
        Console.WriteLine($"  <- {result}");
        return result;
    }
}
```

```console
$ cd patterns
$ dotnet run decorator.cs
resolved: LoggingOrderRepository
  -> Find(42)
  SQL: SELECT ... WHERE id = 42
  <- Order { Id = 42, Total = 99 }
  -> Find(42)
  cache hit 42
  <- Order { Id = 42, Total = 99 }
```

Order matters: logging outside caching logs every call including cache hits; inside, only real database calls. Decorators keep **cross-cutting concerns** out of business classes. For real caching, use `HybridCache` ([guide 09](09-distributed-systems-and-aspire.md)): the dictionary above is not thread-safe and never expires.

Related structural patterns: a **proxy** has a decorator's shape but controls *access* (EF Core lazy-loading proxies, `DispatchProxy`, generated gRPC/Refit clients); a **facade** is one simple entry point to a complex subsystem (an application service, `HttpClient`); a **composite** treats a group like one object (a `CompositeNotifier` forwarding to a list).

---

## 6. Behavioral patterns: strategy, observer, command, chain, template method

### Strategy

A **strategy** is an interchangeable algorithm. Use a **delegate** (`Func<...>`) when it is one function without dependencies, and an **interface** (often resolved as a keyed service, as in [section 4](#4-creational-patterns-factory-builder-singleton)) when it has several members, needs injected services or deserves a name.

```csharp
// file: patterns/strategy.cs
Func<decimal, decimal> noDiscount = total => total;
Func<decimal, decimal> blackFriday = total => total * 0.7m;
Func<decimal, decimal> over100 = total => total > 100 ? total - 15 : total;

var cart = new Cart([20m, 45m, 60m]);
foreach (var (name, strategy) in new[] { ("none", noDiscount), ("black friday", blackFriday), ("over 100", over100) })
    Console.WriteLine($"{name,-13} {cart.Total(strategy),7:0.00}");

public sealed record Cart(IReadOnlyList<decimal> Lines)
{
    public decimal Total(Func<decimal, decimal> discount) => discount(Lines.Sum());
}
```

```console
$ cd patterns
$ dotnet run strategy.cs
none           125.00
black friday    87.50
over 100       110.00
```

LINQ is the strategy pattern everywhere (`OrderBy(o => o.Total)`), and `IComparer<T>` is a strategy interface.

For a small closed set of states such as `OrderStatus`, the GoF **state** pattern is usually replaced by a `switch` on *(state, trigger)* tuples, `(OrderStatus.New, Trigger.Pay) => OrderStatus.Paid`, with `_ => null` rejecting everything else; use class-per-state or the **Stateless** library when states carry a lot of behavior.

### Observer: events and IObservable&lt;T&gt;

The **observer** pattern lets many subscribers react to something without the publisher knowing them. C# has it built in twice:

- **Events** (`event EventHandler<T>`): synchronous, in-process, the right tool for UI and simple notifications.
- **`IObservable<T>` / `IObserver<T>`**: part of the BCL, but the useful operators (`Where`, `Buffer`, `Throttle`) live in the **System.Reactive** (Rx.NET, MIT license) package. Use it for streams of events over time.

```csharp
// file: patterns/observer.cs
#:package System.Reactive@7.0.0
using System.Reactive.Linq;
using System.Reactive.Subjects;

// 1. Classic .NET events
var orders = new OrderBook();
orders.OrderPlaced += (_, e) => Console.WriteLine($"[email]     thanks for order {e.OrderId}");
orders.OrderPlaced += (_, e) => Console.WriteLine($"[inventory] reserve stock for order {e.OrderId}");
orders.Place(1, 30m);

// 2. IObservable with Rx operators
var stream = new Subject<OrderPlacedEventArgs>();
using var bigOrders = stream.Where(e => e.Total >= 100).Subscribe(e => Console.WriteLine($"[fraud]     check order {e.OrderId}"));
using var batches = stream.Buffer(2).Subscribe(b => Console.WriteLine($"[reporting] batch of {b.Count}: {string.Join(",", b.Select(x => x.OrderId))}"));
foreach (var (id, total) in new[] { (10, 50m), (11, 150m), (12, 20m), (13, 300m) })
    stream.OnNext(new OrderPlacedEventArgs(id, total));
stream.OnCompleted();

public sealed class OrderPlacedEventArgs(int orderId, decimal total) : EventArgs
{
    public int OrderId { get; } = orderId;
    public decimal Total { get; } = total;
}

public sealed class OrderBook
{
    public event EventHandler<OrderPlacedEventArgs>? OrderPlaced;

    public void Place(int id, decimal total)
    {
        // ... store the order ...
        OrderPlaced?.Invoke(this, new OrderPlacedEventArgs(id, total));  // ?. : no subscribers is fine
    }
}
```

```console
$ cd patterns
$ dotnet run observer.cs
[email]     thanks for order 1
[inventory] reserve stock for order 1
[fraud]     check order 11
[reporting] batch of 2: 10,11
[fraud]     check order 13
[reporting] batch of 2: 12,13
```

A `Subject<T>` calls its observers one after another, in subscription order, on the thread that called `OnNext`. So for order 11 the fraud check prints first, then the buffer (which emits only when its second item arrives). This ordering is an implementation detail of `Subject<T>`: do not write subscribers that depend on running before or after another subscriber.

Event pitfalls: a throwing subscriber stops the rest; a long-lived publisher keeps subscribers alive until they `-=`; handlers run synchronously. For domain events use the explicit collection in [section 12](#12-ddd-tactical-patterns-on-the-orders-service); between services, a broker ([guide 09](09-distributed-systems-and-aspire.md)).

### Command

A **command** turns a request into an object you can queue, log, retry, send elsewhere or undo. In .NET it appears as **messages** (`PlaceOrder` records with handlers: the "C" of CQRS, [section 14](#14-cqrs-with-and-without-a-mediator)) and as **undoable UI operations** (`ICommand` in WPF, MAUI, Avalonia; [guide 11](11-ui-blazor-maui-desktop.md)).

```csharp
// file: patterns/command.cs
var cart = new Cart();
var history = new CommandHistory();
history.Execute(new AddItem(cart, "BOOK", 2));
history.Execute(new AddItem(cart, "PEN", 5));
history.Execute(new ChangeQuantity(cart, "BOOK", 1));
Console.WriteLine($"now:   {cart}");
history.Undo();
Console.WriteLine($"undo:  {cart}");


public sealed class Cart
{
    public SortedDictionary<string, int> Lines { get; } = new(StringComparer.Ordinal);
    public override string ToString() => string.Join(", ", Lines.Select(l => $"{l.Key} x{l.Value}"));
}

public interface IUndoableCommand { void Execute(); void Undo(); }

public sealed class AddItem(Cart cart, string sku, int qty) : IUndoableCommand
{
    public void Execute() => cart.Lines[sku] = cart.Lines.GetValueOrDefault(sku) + qty;
    public void Undo()
    {
        cart.Lines[sku] -= qty;
        if (cart.Lines[sku] == 0) cart.Lines.Remove(sku);
    }
}

public sealed class ChangeQuantity(Cart cart, string sku, int newQty) : IUndoableCommand
{
    private int _oldQty;
    public void Execute() { _oldQty = cart.Lines[sku]; cart.Lines[sku] = newQty; }
    public void Undo() => cart.Lines[sku] = _oldQty;
}

public sealed class CommandHistory
{
    private readonly Stack<IUndoableCommand> _done = new();
    public void Execute(IUndoableCommand c) { c.Execute(); _done.Push(c); }
    public void Undo() { if (_done.TryPop(out var c)) c.Undo(); }
}
```

```console
$ cd patterns
$ dotnet run command.cs
now:   BOOK x1, PEN x5
undo:  BOOK x2, PEN x5
```

### Chain of responsibility: the middleware pipeline

In a **chain of responsibility**, each handler handles a request or passes it on. ASP.NET Core middleware is the best-known example ([guide 07](07-aspnet-core.md)): each step gets a `next` delegate, works before and after it, or short-circuits. A pipeline is just a list of functions folded into one delegate:

```csharp
// file: patterns/chain.cs
var pipeline = new PipelineBuilder<OrderRequest>()
    .Use(async (req, next) => { Console.WriteLine($"> log: {req.Sku} x{req.Quantity}"); await next(req); Console.WriteLine("< log: done"); })
    .Use(async (req, next) =>
    {
        if (req.Quantity <= 0) { Console.WriteLine("  validation: rejected"); return; }   // short-circuit
        await next(req);
    })
    .Build(req => { Console.WriteLine($"  handler: order for {req.Quantity} {req.Sku} placed"); return Task.CompletedTask; });

await pipeline(new OrderRequest("BOOK", 2));
await pipeline(new OrderRequest("PEN", 0));

public record OrderRequest(string Sku, int Quantity);

public delegate Task Handler<T>(T request);

public sealed class PipelineBuilder<T>
{
    private readonly List<Func<T, Handler<T>, Task>> _steps = [];

    public PipelineBuilder<T> Use(Func<T, Handler<T>, Task> step) { _steps.Add(step); return this; }

    public Handler<T> Build(Handler<T> terminal)
    {
        var next = terminal;
        // Walk backwards so the first registered step is the outermost
        for (var i = _steps.Count - 1; i >= 0; i--)
        {
            var step = _steps[i];
            var downstream = next;
            next = request => step(request, downstream);
        }
        return next;
    }
}
```

```console
$ cd patterns
$ dotnet run chain.cs
> log: BOOK x2
  handler: order for 2 BOOK placed
< log: done
> log: PEN x0
  validation: rejected
< log: done
```

The copy into `downstream` matters: the lambda must capture the *current* `next`, not the variable that keeps changing. `IApplicationBuilder.Use`, `DelegatingHandler` and mediator pipeline behaviors compose the same way.

### Template method

The **template method** defines an algorithm's skeleton in a base class and lets subclasses fill in steps. Frameworks use it well (`BackgroundService.ExecuteAsync`, `DbContext.OnModelCreating`); in your own code, passing the steps as delegates gives the same skeleton without inheritance:

```csharp
public abstract class OrderExport                           // inheritance version
{
    public string Export(IEnumerable<OrderRow> rows) =>     // the fixed skeleton
        string.Join("\n", [Header(), .. rows.Select(Row)]);
    protected abstract string Header();
    protected abstract string Row(OrderRow row);
}
public sealed class CsvOrderExport : OrderExport
{
    protected override string Header() => "id;total";
    protected override string Row(OrderRow r) => $"{r.Id};{r.Total}";
}

// Composition version: the steps are parameters
static string Export(IEnumerable<OrderRow> rows, string header, Func<OrderRow, string> row) =>
    string.Join("\n", [header, .. rows.Select(row)]);
```

### Visitor: replaced by pattern matching

The GoF **visitor** exists because C++ and old Java could not switch on a type. In C#, a `switch` expression over a closed hierarchy does the same job, and C# 15 `closed` classes and unions make it exhaustive ([section 9](#9-result-and-option-types-unions-and-closed-hierarchies)). Keep double dispatch for hierarchies you cannot recompile (Roslyn's `CSharpSyntaxVisitor`).

### Which patterns are built into .NET

| GoF pattern | Built into .NET as |
|---|---|
| Iterator | `IEnumerable<T>`, `yield return`, `IAsyncEnumerable<T>` |
| Observer | `event`, `IObservable<T>`, `IProgress<T>`, `IChangeToken` |
| Strategy | `Func<>`, `IComparer<T>`, `IEqualityComparer<T>` |
| Command | `ICommand` (XAML UIs), any message record + handler |
| Chain of responsibility | ASP.NET Core middleware, `DelegatingHandler` |
| Decorator | `Stream` wrappers (`BufferedStream`, `GZipStream`, `CryptoStream`) |
| Adapter | `StreamReader` over `Stream`, `TextWriter` adapters |
| Factory | `IHttpClientFactory`, `ILoggerFactory`, `IDbContextFactory<T>` |
| Builder | `WebApplicationBuilder`, `StringBuilder`, `ModelBuilder`, `UriBuilder` |
| Singleton | `AddSingleton`, `Lazy<T>` |
| Template method | `BackgroundService`, `DbContext.OnModelCreating` |
| Prototype | Record `with` expressions |
| Flyweight | String interning, `ArrayPool<T>`, `FrozenDictionary` lookups |
| Memento | Serializing state with `System.Text.Json`; immutable snapshots with records |
| Interpreter / Visitor | Expression trees and `ExpressionVisitor` |

---

## 7. The specification pattern

A **specification** (Evans and Fowler) is a named, reusable business rule: "does this object satisfy it?". In .NET it is built on **expression trees** (`Expression<Func<T, bool>>`) so that the *same* rule can run in memory (compiled) and be translated to SQL by EF Core. A plain `Func<T, bool>` cannot: `db.Orders.Where(func)` silently loads every row and filters on the client.

```csharp
// file: patterns/specification/spec.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using System.Linq.Expressions;
using Microsoft.EntityFrameworkCore;

var bigUnpaid = new MinimumTotal(100m).And(new HasStatus(OrderStatus.New));
var shippedOrBig = new HasStatus(OrderStatus.Shipped).Or(new MinimumTotal(500m));

// 1. In memory
Order[] orders = [new(1, "ana", 50m, OrderStatus.New), new(2, "bob", 150m, OrderStatus.New),
                  new(3, "ana", 700m, OrderStatus.Paid), new(4, "zoe", 20m, OrderStatus.Shipped)];
Console.WriteLine("big unpaid:      " + string.Join(",", orders.Where(bigUnpaid.IsSatisfiedBy).Select(o => o.Id)));
Console.WriteLine("shipped or big:  " + string.Join(",", orders.Where(shippedOrBig.IsSatisfiedBy).Select(o => o.Id)));

// 2. The same specification translated to SQL by EF Core
using var db = new ShopDb();
Console.WriteLine(db.Orders.Where(bigUnpaid.ToExpression()).ToQueryString());

public enum OrderStatus { New, Paid, Shipped, Cancelled }
public record Order(int Id, string Customer, decimal Total, OrderStatus Status);

public class ShopDb : DbContext
{
    public DbSet<Order> Orders => Set<Order>();
    protected override void OnConfiguring(DbContextOptionsBuilder o) => o.UseSqlite("Data Source=:memory:");
}

public abstract class Specification<T>
{
    public abstract Expression<Func<T, bool>> ToExpression();

    private Func<T, bool>? _compiled;
    public bool IsSatisfiedBy(T candidate) => (_compiled ??= ToExpression().Compile())(candidate);

    public Specification<T> And(Specification<T> other) => new Combined<T>(this, other, Expression.AndAlso);
    public Specification<T> Or(Specification<T> other) => new Combined<T>(this, other, Expression.OrElse);
}

public sealed class MinimumTotal(decimal min) : Specification<Order>
{
    public override Expression<Func<Order, bool>> ToExpression() => o => o.Total >= min;
}

public sealed class HasStatus(OrderStatus status) : Specification<Order>
{
    public override Expression<Func<Order, bool>> ToExpression() => o => o.Status == status;
}

internal sealed class Combined<T>(Specification<T> left, Specification<T> right,
    Func<Expression, Expression, BinaryExpression> combine) : Specification<T>
{
    public override Expression<Func<T, bool>> ToExpression()
    {
        var l = left.ToExpression();
        var r = right.ToExpression();
        var p = Expression.Parameter(typeof(T), "x");
        // Both lambdas have their own parameter; replace them with one shared parameter
        var body = combine(new Rebind(l.Parameters[0], p).Visit(l.Body), new Rebind(r.Parameters[0], p).Visit(r.Body));
        return Expression.Lambda<Func<T, bool>>(body, p);
    }

    private sealed class Rebind(ParameterExpression from, ParameterExpression to) : ExpressionVisitor
    {
        protected override Expression VisitParameter(ParameterExpression node) => node == from ? to : node;
    }
}
```

```console
$ cd patterns/specification
$ dotnet run spec.cs
big unpaid:      2
shipped or big:  3,4
.param set @min '100.0'
.param set @status 0

SELECT "o"."Id", "o"."Customer", "o"."Status", "o"."Total"
FROM "Orders" AS "o"
WHERE ef_compare("o"."Total", @min) >= 0 AND "o"."Status" = @status
```

The captured `min` and `status` became **SQL parameters**. SQLite has no decimal type, so EF Core 11 compares decimals with its `ef_compare` function; SQL Server or PostgreSQL would show a plain `>=`. `#:property PublishAot=false` is needed because file-based apps default to `PublishAot=true`, which disables the reflection EF Core uses ([guide 04](04-tooling-build-and-deploy.md)).

Specifications pay off when one rule is reused in several queries and in memory, or rules are combined at run time (search screens). For one query, an `IQueryable` extension method is simpler:

```csharp
public static class OrderQueries
{
    public static IQueryable<Order> BigUnpaid(this IQueryable<Order> q, decimal min) =>
        q.Where(o => o.Total >= min && o.Status == OrderStatus.New);
}
```

**Ardalis.Specification** (MIT, 10.0.0) packages the idea with includes, ordering, paging and an EF Core evaluator, at the cost of one more abstraction over LINQ.

---

## 8. Functional style: immutability and pure functions

C# has the pieces for a functional *style*: records, `init`/`required`, `with`, pattern matching, lambdas and LINQ. The architecture idea that ties them together is **"functional core, imperative shell"**: decisions in pure functions over immutable data, I/O (database, HTTP, clock) in a thin outer layer.

### Immutability with records

A record gives value equality, `ToString`, deconstruction and `with`. But its immutability is *shallow*: a record holding a `List<T>` holds a mutable list, compared by reference.

```csharp
// file: functional/immutability.cs
using System.Collections.Immutable;

// 1. with: a modified copy, the original is untouched
var a = new Address("Via Roma 1", "Milano", "IT");
var b = a with { Street = "Via Torino 5" };
Console.WriteLine($"{a.Street} | {b.Street} | equal: {a == b}");

// 2. Shallow immutability: the List inside is still mutable
var leaky = new LeakyOrder(1, ["BOOK"]);
leaky.Skus.Add("HACKED");
Console.WriteLine($"leaky: {string.Join(",", leaky.Skus)}");

// 3. Equality surprise: two records with equal lists are NOT equal
Console.WriteLine($"lists equal? {new LeakyOrder(1, ["BOOK"]) == new LeakyOrder(1, ["BOOK"])}");

// 4. Fix: an immutable collection, and equality that compares the contents
var s1 = new SafeOrder(1, ["BOOK", "PEN"]);
var s2 = new SafeOrder(1, ["BOOK", "PEN"]);
Console.WriteLine($"safe equal? {s1 == s2}");
var s3 = s1 with { Skus = s1.Skus.Add("INK") };      // Add returns a NEW array
Console.WriteLine($"s1: {string.Join(",", s1.Skus)} | s3: {string.Join(",", s3.Skus)}");

public sealed record Address(string Street, string City, string Country);
public sealed record LeakyOrder(int Id, List<string> Skus);

public sealed record SafeOrder(int Id, ImmutableArray<string> Skus)
{
    public bool Equals(SafeOrder? other) => other is not null && Id == other.Id && Skus.SequenceEqual(other.Skus);
    public override int GetHashCode()
    {
        var h = new HashCode();
        h.Add(Id);
        foreach (var s in Skus) h.Add(s);
        return h.ToHashCode();
    }
}
```

```console
$ cd functional
$ dotnet run immutability.cs
Via Roma 1 | Via Torino 5 | equal: False
leaky: BOOK,HACKED
lists equal? False
safe equal? True
s1: BOOK,PEN | s3: BOOK,PEN,INK
```

Choices for collections: `IReadOnlyList<T>` is only a read-only *view* (callers can cast back); `list.AsReadOnly()` wraps a list its owner can still change (right for aggregates); `ImmutableArray<T>`/`ImmutableList<T>` are truly immutable; `FrozenDictionary`/`FrozenSet` are immutable lookup tables optimized for reads.

### Pure functions

A **pure function** returns the same output for the same input and has no side effects (no I/O, no clock, no mutation). It needs no mocks to test and is safe in parallel:

```csharp
// file: functional/pure.cs
// --- Functional core: pure, deterministic, no dependencies ---
static Quote Price(Cart cart, IReadOnlySet<string> vipCustomers, DateOnly today)
{
    var subtotal = cart.Lines.Sum(l => l.Quantity * l.UnitPrice);
    var discounts = new List<string>();
    var total = subtotal;
    if (vipCustomers.Contains(cart.Customer)) { total *= 0.95m; discounts.Add("VIP 5%"); }
    if (today is { Month: 11, Day: >= 24 and <= 30 }) { total *= 0.80m; discounts.Add("Black week 20%"); }
    return new Quote(subtotal, decimal.Round(total, 2), discounts);
}

// --- Imperative shell: gathers inputs (clock, database...), calls the core, does output ---
var clock = TimeProvider.System;                          // a real input in production
var vips = new HashSet<string> { "ana" };                  // would come from a database
var cart = new Cart("ana", [new Line("BOOK", 2, 30m), new Line("PEN", 4, 2.5m)]);

Console.WriteLine(Price(cart, vips, new DateOnly(2026, 11, 27)));
Console.WriteLine(Price(cart, vips, new DateOnly(2026, 12, 8)));
Console.WriteLine(Price(cart with { Customer = "bob" }, vips, new DateOnly(2026, 12, 8)));
_ = clock;   // in the real shell: DateOnly.FromDateTime(clock.GetLocalNow().DateTime)

public sealed record Line(string Sku, int Quantity, decimal UnitPrice);
public sealed record Cart(string Customer, IReadOnlyList<Line> Lines);
public sealed record Quote(decimal Subtotal, decimal Total, IReadOnlyList<string> Discounts)
{
    public override string ToString() => $"{Subtotal:0.00} -> {Total:0.00} [{string.Join(", ", Discounts)}]";
}
```

```console
$ cd functional
$ dotnet run pure.cs
70.00 -> 53.20 [VIP 5%, Black week 20%]
70.00 -> 66.50 [VIP 5%]
70.00 -> 70.00 []
```

Because the date is a *parameter*, testing "Black week" needs no fake clock at all. When you cannot pass the value in (deep call chains, framework callbacks), inject `TimeProvider` instead.

Higher-order functions (`Func<T, TResult>` parameters and return values, partial application with lambdas, LINQ pipelines) complete the toolbox; keep them readable, since C# has no `|>` operator.

---

## 9. Result and Option types, unions and closed hierarchies

### Exceptions or results?

.NET uses **exceptions** for errors and its tooling expects them. But many business failures are not exceptional ("out of stock", "already shipped"), and exceptions for them have costs: 
the signature hides the failure, throwing often is slow, and `try`/`catch` as control flow is hard to read. A **result type** makes failure part of the return type. The rule used in this guide:

| Situation | Use |
|---|---|
| Expected business outcome ("not found", "invalid", "conflict", "insufficient stock") | A result type |
| Programming error (null argument, invalid state that should be impossible) | Exception (`ArgumentException`, `InvalidOperationException`) |
| Infrastructure failure (database down, timeout) | Exception, handled by resilience policies and a global handler |
| Invariant violated inside an aggregate | Exception (it is a bug in the caller) or a result if the user can trigger it |

### A small Result&lt;T&gt; you can own

Forty lines give you a `Result<T>` with typed errors, `Map` (transform the value), `Bind` (chain another fallible step) and `Match` (handle both cases). Chaining like this is **railway-oriented programming**: the value stays on the success track until a step fails.

```csharp
// file: functional/result/Result.cs
namespace Orders;

public enum ErrorKind { Validation, NotFound, Conflict }

public sealed record Error(ErrorKind Kind, string Code, string Message)
{
    public static Error Validation(string code, string message) => new(ErrorKind.Validation, code, message);
    public static Error NotFound(string code, string message) => new(ErrorKind.NotFound, code, message);
    public static Error Conflict(string code, string message) => new(ErrorKind.Conflict, code, message);
    public override string ToString() => $"{Kind}/{Code}: {Message}";
}

public readonly struct Result<T>
{
    private readonly T? _value;
    private readonly Error? _error;

    private Result(T value) { _value = value; _error = null; IsSuccess = true; }
    private Result(Error error) { _value = default; _error = error; IsSuccess = false; }

    public bool IsSuccess { get; }
    public T Value => IsSuccess ? _value! : throw new InvalidOperationException($"No value: {_error}");
    public Error Error => !IsSuccess ? _error! : throw new InvalidOperationException("No error: result is a success");

    public static Result<T> Success(T value) => new(value);
    public static Result<T> Failure(Error error) => new(error);

    // Implicit conversions keep call sites short: "return order;" or "return Error.NotFound(...);"
    public static implicit operator Result<T>(T value) => new(value);
    public static implicit operator Result<T>(Error error) => new(error);

    public Result<TOut> Map<TOut>(Func<T, TOut> map) => IsSuccess ? map(_value!) : _error!;
    public Result<TOut> Bind<TOut>(Func<T, Result<TOut>> next) => IsSuccess ? next(_value!) : _error!;
    public TOut Match<TOut>(Func<T, TOut> success, Func<Error, TOut> failure) => IsSuccess ? success(_value!) : failure(_error!);

    public override string ToString() => IsSuccess ? $"Ok({_value})" : $"Fail({_error})";
}
```

(`default(Result<T>)` of a struct has no error and no value; a `sealed class` avoids that edge case at the cost of an allocation.) A workflow as a chain; the first failure short-circuits the rest:

```csharp
// file: functional/result/app.cs
#:include Result.cs
using Orders;

var stock = new Dictionary<string, int> { ["BOOK"] = 10, ["PEN"] = 0 };

Console.WriteLine(PlaceOrder("BOOK", "3"));
Console.WriteLine(PlaceOrder("BOOK", "three"));
Console.WriteLine(PlaceOrder("PEN", "1"));
Console.WriteLine(PlaceOrder("INK", "1"));

string PlaceOrder(string sku, string quantityText) =>
    ParseQuantity(quantityText)
        .Bind(qty => FindStock(sku).Map(available => (qty, available)))
        .Bind(x => x.qty <= x.available
            ? Result<OrderLine>.Success(new OrderLine(sku, x.qty))
            : Error.Conflict("Stock.Insufficient", $"only {x.available} {sku} left"))
        .Match(line => $"OK   {line}", error => $"FAIL {error}");

Result<int> ParseQuantity(string text) =>
    int.TryParse(text, out var q) && q > 0 ? q : Error.Validation("Quantity.Invalid", $"'{text}' is not a positive number");

Result<int> FindStock(string sku) =>
    stock.TryGetValue(sku, out var n) ? n : Error.NotFound("Sku.Unknown", $"no product {sku}");

record OrderLine(string Sku, int Quantity);
```

```console
$ cd functional/result
$ dotnet run app.cs
<any>/app.cs(2,1): warning CA2266: File-based program entry point should start with '#!' (https://learn.microsoft.com/dotnet/fundamentals/code-analysis/quality-rules/ca2266)
OK   OrderLine { Sku = BOOK, Quantity = 3 }
FAIL Validation/Quantity.Invalid: 'three' is not a positive number
FAIL Conflict/Stock.Insufficient: only 0 PEN left
FAIL NotFound/Sku.Unknown: no product INK
```

`#:include` (supported by the .NET 11 SDK) adds another `.cs` file to a file-based app. With several files, analyzer CA2266 asks the entry file to start with a `#!/usr/bin/env dotnet` shebang; this guide's files start with a `// file:` comment, hence the warning. `ErrorKind` later maps to HTTP status codes ([section 17](#17-error-handling-strategy)). Long `Bind` chains get hard to read; the "early return" style works with the same type:

```csharp
var qty = ParseQuantity(quantityText);
if (!qty.IsSuccess) return qty.Error;
var available = FindStock(sku);
if (!available.IsSuccess) return available.Error;
if (qty.Value > available.Value) return Error.Conflict("Stock.Insufficient", "...");
return new OrderLine(sku, qty.Value);
```

### Option: you probably want nullable reference types

With **nullable reference types** (on by default), `Order?` already means "maybe no order" and the compiler checks dereferences; `int?` does the same for value types. An `Option<T>` type adds little unless the team uses a functional library throughout:

```csharp
if (repository.Find(id) is { } order)
    Console.WriteLine(order.Total);
```

### C# 15 union types

C# 15 (.NET 11) adds **union types**: a value that is exactly one of a fixed list of *case types*, with implicit conversions from each case and exhaustive `switch` checking. A native alternative to `OneOf` and hand-written result types:

```csharp
// file: functional/unions/unions.cs
var results = new PlaceOrderResult[]
{
    new OrderPlaced(42, 59.90m),
    new ValidationFailed(["Quantity must be positive", "SKU is required"]),
    new OutOfStock("PEN", Available: 0),
};

foreach (var result in results)
{
    // Exhaustive: no discard arm needed, and adding a fourth case type produces a warning here
    var message = result switch
    {
        OrderPlaced p => $"placed order {p.OrderId}, total {p.Total}",
        ValidationFailed v => $"invalid: {string.Join("; ", v.Errors)}",
        OutOfStock o => $"out of stock: {o.Sku} ({o.Available} left)",
    };
    Console.WriteLine(message);
}

// Unions can be generic and can contain value types (which are boxed)
Result<int> parsed = Parse("12");
Result<int> failed = Parse("x");
Console.WriteLine($"{Describe(parsed)} | {Describe(failed)} | Value is {parsed.Value?.GetType().Name}");

static Result<int> Parse(string s) => int.TryParse(s, out var n) ? n : new Problem($"'{s}' is not a number");
static string Describe(Result<int> r) => r switch { int n => $"ok {n}", Problem p => $"error {p.Message}" };

public sealed record OrderPlaced(int OrderId, decimal Total);
public sealed record ValidationFailed(IReadOnlyList<string> Errors);
public sealed record OutOfStock(string Sku, int Available);
public union PlaceOrderResult(OrderPlaced, ValidationFailed, OutOfStock);

public sealed record Problem(string Message);
public union Result<T>(T, Problem);
```

```console
$ cd functional/unions
$ dotnet run unions.cs
placed order 42, total 59.90
invalid: Quantity must be positive; SKU is required
out of stock: PEN (0 left)
ok 12 | error 'x' is not a number | Value is Int32
```

What the compiler generates, according to the [language reference](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/union):

- A `union` becomes a **struct** with `[Union]`, implementing `IUnion`, with one constructor per case and an `object? Value`; value-type cases are **boxed**.
- **Type patterns test the contents** (`Value`); `var` and `_` match the union itself.
- A **default** union has `Value == null`, often without a warning, and makes the switch throw `SwitchExpressionException`; add a `null` arm where defaults can appear.
- A body may add methods and computed properties, not fields. **Custom unions** (any type with `[Union]`, constructors and `Value`) can avoid boxing.

A forgotten case produces warning CS8509 at every switch:

```csharp
// file: functional/unions/missing.cs
PlaceOrderResult r = new OutOfStock("PEN", 0);
Console.WriteLine(r switch { OrderPlaced => "placed", ValidationFailed => "invalid" });

public sealed record OrderPlaced(int OrderId);
public sealed record ValidationFailed(string Error);
public sealed record OutOfStock(string Sku, int Available);
public union PlaceOrderResult(OrderPlaced, ValidationFailed, OutOfStock);
```

```console
$ cd functional/unions
$ dotnet run missing.cs
<any>/missing.cs(3,21): warning CS8509: The switch expression does not handle all possible values of its input type (it is not exhaustive). For example, the pattern 'OutOfStock' is not covered.
Unhandled exception. System.Runtime.CompilerServices.SwitchExpressionException: Non-exhaustive switch expression failed to match its input.
Unmatched value was PlaceOrderResult.
...
```

The exception reports the union type, not the `OutOfStock` inside it. Make CS8509 an error (`<WarningsAsErrors>CS8509</WarningsAsErrors>`) and the compiler lists every switch to update when the business adds an outcome.

**Version note:** unions need `UnionAttribute` and `IUnion`, which exist only in the .NET 11 runtime. Targeting `net10.0`, even with `LangVersion=preview`, fails with *error CS0518: Predefined type 'System.Runtime.CompilerServices.IUnion' is not defined or imported*.

### C# 15 closed hierarchies

A **`closed`** class or record can only be derived from in its own assembly, so switches over it are exhaustive. Use it when the cases share a base; use a union when the case types are unrelated.

```csharp
// file: functional/unions/closed.cs
OrderEvent[] events = [new Placed(1, 30m), new Paid(1, "PAY-1"), new Cancelled(2, "customer request")];
foreach (var e in events)
{
    Console.WriteLine(e switch
    {
        Placed p => $"#{p.OrderId} placed ({p.Total})",
        Paid p => $"#{p.OrderId} paid with {p.PaymentRef}",
        Cancelled c => $"#{c.OrderId} cancelled: {c.Reason}",
    });
}

public closed record OrderEvent(int OrderId);     // implicitly abstract
public sealed record Placed(int OrderId, decimal Total) : OrderEvent(OrderId);
public sealed record Paid(int OrderId, string PaymentRef) : OrderEvent(OrderId);
public sealed record Cancelled(int OrderId, string Reason) : OrderEvent(OrderId);
```

```console
$ cd functional/unions
$ dotnet run closed.cs
#1 placed (30)
#1 paid with PAY-1
#2 cancelled: customer request
```

An `enum` is never exhaustive (any integer converts to it). On .NET 10, use an abstract record with a discard arm, or a library below.

### Result libraries compared

Free, open-source libraries that predate C# 15 (nuget.org, December 2026):

| Library | Version | License | Shape | Good at |
|---|---|---|---|---|
| **ErrorOr** | 2.1.1 | MIT | `ErrorOr<T>`: a value or a *list* of `Error` (code, description, `ErrorType` such as `Validation`, `NotFound`, `Conflict`) | Web APIs: error types map directly to HTTP status codes; several validation errors at once |
| **FluentResults** | 4.0.0 | MIT | `Result` / `Result<T>` with a list of `IError` / `ISuccess` reasons, metadata, error chains | Rich error information, merging results, logging |
| **OneOf** | 3.0.271 | MIT | `OneOf<T0, T1, ...>` discriminated union with `Match`/`Switch` | Arbitrary "one of these types" returns; closest to C# 15 unions |

```csharp
// file: functional/libs/libs.cs
#:package ErrorOr@2.1.1
#:package OneOf@3.0.271
using ErrorOr;
using OneOf;
using NotFound = OneOf.Types.NotFound;          // OneOf.Types.Error would clash with ErrorOr.Error
using TextError = OneOf.Types.Error<string>;

// --- ErrorOr: value or list of typed errors ---
ErrorOr<decimal> PriceOf(string sku) => sku switch
{
    "BOOK" => 15m,
    "" => Error.Validation("Sku.Empty", "SKU is required"),
    _ => Error.NotFound("Sku.Unknown", $"no product {sku}"),
};
foreach (var sku in new[] { "BOOK", "", "INK" })
    Console.WriteLine("ErrorOr:  " + PriceOf(sku).Then(p => p * 2).Match(
        value => $"2 x {sku} = {value}",
        errors => $"{errors[0].Type} {errors[0].Code}"));

// --- OneOf: one of several unrelated types ---
OneOf<decimal, NotFound, TextError> Lookup(string sku) => sku switch
{
    "BOOK" => 15m,
    "" => new TextError("empty SKU"),
    _ => new NotFound(),
};
foreach (var sku in new[] { "BOOK", "", "INK" })
    Console.WriteLine("OneOf:    " + Lookup(sku).Match(
        price => $"{sku} costs {price}",
        notFound => $"{sku} not found",
        error => $"error: {error.Value}"));
```

```console
$ cd functional/libs
$ dotnet run libs.cs
ErrorOr:  2 x BOOK = 30
ErrorOr:  Validation Sku.Empty
ErrorOr:  NotFound Sku.Unknown
OneOf:    BOOK costs 15
OneOf:    error: empty SKU
OneOf:    INK not found
```

ErrorOr and OneOf both define `Error`, so importing both namespaces fails with *CS0104: 'Error' is an ambiguous reference*; hence the aliases. How to choose: on .NET 11, try a `union` first (no dependency, exhaustive); for APIs with many validation errors per request, ErrorOr; on .NET 10 or in a domain project that must stay dependency-free, your own small type. Pick one result type per code base. (**LanguageExt** is a much larger functional library that changes the style of the whole code base.)

---

## 10. Architecture styles: layered, clean, hexagonal, vertical slice

All four styles below try to answer the same question: *which code may depend on which?* They differ in where they draw the lines. The arrows in the diagrams mean "depends on" (has a project reference to, or uses types from).

### Layered (N-tier) architecture

The traditional structure: `Shop.Web` (presentation) → `Shop.Business` (rules) → `Shop.Data` (DbContext, entities). It is simple and fine for small CRUD apps. Its weakness is the last arrow: business logic depends on data access, so EF Core entities become the business model and rules cannot be tested without the data layer.

### Clean architecture (and onion architecture)

Clean architecture (Robert C. Martin, 2012) and onion architecture (Jeffrey Palermo, 2008) fix that arrow with dependency inversion. The **domain** is at the center and depends on nothing; the **application** layer holds use cases and defines interfaces (*ports*) for what it needs; **infrastructure** implements them; the **Api** is an outer ring. The single rule: **source code dependencies point inward.** This is the solution sections 11 to 16 build:

```text
Orders.slnx
├── src/
│   ├── Orders.Domain/            Order, OrderItem, Money, domain events, IOrderRepository   (no references)
│   ├── Orders.Application/       commands, queries, handlers, ports (IEmailSender)        → Domain
│   ├── Orders.Infrastructure/    OrdersDbContext, OrderRepository, SmtpEmailSender         → Application
│   └── Orders.Api/               Program.cs, endpoints, composition root                   → Application, Infrastructure
└── tests/
    ├── Orders.Domain.Tests/
    ├── Orders.Application.Tests/
    └── Orders.ArchitectureTests/
```

The Api references Infrastructure only because it is the **composition root**, where interfaces are bound to implementations, through one `builder.Services.AddInfrastructure(...)` call; the rest of the Api uses only Application types.

### Hexagonal architecture (ports and adapters)

Hexagonal architecture (Alistair Cockburn, 2005) says the same with other words: the application has **ports** (interfaces) on its edge; **driving adapters** call it (HTTP endpoints, message consumers, tests) and **driven adapters** are called by it (repositories, e-mail senders, payment gateways).

```text
   driving side                                        driven side
 ┌────────────┐      ┌──────────────────────────┐      ┌──────────────────┐
 │ HTTP API   │─────►│ port: IPlaceOrder        │      │                  │
 ├────────────┤      │                          │      │ EF Core adapter  │
 │ RabbitMQ   │─────►│      APPLICATION         │─────►│ (IOrderRepository)│
 │ consumer   │      │      + DOMAIN            │      ├──────────────────┤
 ├────────────┤      │                          │─────►│ SMTP adapter     │
 │ xUnit test │─────►│ port: IOrderQueries      │      │ (IEmailSender)   │
 └────────────┘      └──────────────────────────┘      └──────────────────┘
```

Clean, onion and hexagonal are three views of one principle: a business core independent of delivery mechanisms and infrastructure. A layout that makes the hexagonal vocabulary explicit:

```text
src/Orders/
├── Core/
│   ├── Domain/                      Order, Money, OrderPlaced
│   ├── Ports/
│   │   ├── Driving/IPlaceOrder.cs   what the app offers
│   │   └── Driven/IOrderRepository.cs, IPaymentGateway.cs   what the app needs
│   └── UseCases/PlaceOrder.cs       implements IPlaceOrder, uses the driven ports
└── Adapters/
    ├── Http/OrderEndpoints.cs
    ├── Messaging/OrderPaidConsumer.cs
    ├── Persistence/EfOrderRepository.cs
    └── Payments/StripePaymentGateway.cs
```

### Vertical slice architecture

Layers group code by *technical* role, so one feature change touches every layer. **Vertical slice architecture** (popularized by Jimmy Bogard) groups by *feature*: request, validation, handler and endpoint of "place order" live together, slices share little, and each picks its own data access.

A slice as a file-based web app (in a project: `Features/PlaceOrder/PlaceOrder.cs`); `Program` only maps the slices:

```csharp
// file: styles/slices.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using System.Collections.Concurrent;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<OrderStore>();
var app = builder.Build();

PlaceOrder.Map(app);   // one line per feature
app.Run("http://127.0.0.1:51201");

// ---------- shared infrastructure ----------
public sealed class OrderStore
{
    private int _next;
    public ConcurrentDictionary<int, StoredOrder> Orders { get; } = new();
    public int NextId() => Interlocked.Increment(ref _next);
}
public sealed record StoredOrder(int Id, string Customer, decimal Total);

// ---------- feature: place order ----------
public static class PlaceOrder
{
    public sealed record Request(string Customer, List<Line> Lines);
    public sealed record Line(string Sku, int Quantity, decimal UnitPrice);
    public sealed record Response(int Id, decimal Total);

    public static void Map(IEndpointRouteBuilder app) => app.MapPost("/orders", Handle);

    private static IResult Handle(Request request, OrderStore store)
    {
        if (string.IsNullOrWhiteSpace(request.Customer) || request.Lines is not { Count: > 0 })
            return Results.ValidationProblem(new Dictionary<string, string[]> { ["request"] = ["customer and at least one line are required"] });
        var order = new StoredOrder(store.NextId(), request.Customer, request.Lines.Sum(l => l.Quantity * l.UnitPrice));
        store.Orders[order.Id] = order;
        return Results.Created($"/orders/{order.Id}", new Response(order.Id, order.Total));
    }
}

```

```console
$ cd styles
$ dotnet run slices.cs &
$ curl -s -X POST http://127.0.0.1:51201/orders -H 'Content-Type: application/json' -d '{"customer":"ana","lines":[{"sku":"BOOK","quantity":2,"unitPrice":15}]}'
{"id":1,"total":30}
$ curl -s -o /dev/null -w '%{http_code}\n' -X POST http://127.0.0.1:51201/orders -H 'Content-Type: application/json' -d '{"customer":"","lines":[]}'
400
```

Slices and clean architecture combine well: a clean *domain* shared by all slices, slices instead of Application/Api layers. Slices tolerate some duplication in exchange for independence; move truly shared logic into the domain.

### Choosing a style

| Style | Organizes by | Strengths | Weaknesses | Good fit |
|---|---|---|---|---|
| Layered | Technical layer | Simple, familiar | Business logic depends on data access; changes cut across layers | Small CRUD apps, internal tools |
| Clean / onion | Layer, with dependencies inward | Testable core, swappable infrastructure, clear rules | More projects and mapping; ceremony for simple features | Long-lived services with real business rules |
| Hexagonal | Ports and adapters | Same as clean, plus explicit language for integrations; many driving adapters | Same ceremony; the vocabulary is unfamiliar to some teams | Apps with several entry points (HTTP, messages, CLI) and integrations |
| Vertical slice | Feature | Changes are local; each feature picks its own tools; little abstraction | Risk of duplicated logic; needs conventions | Feature-rich APIs, teams that ship feature by feature |
| Modular monolith ([section 15](#15-modular-monolith)) | Business capability (module), then any of the above inside | Independent modules without distributed-system costs | Needs enforced boundaries | Medium and large systems, a path to microservices |

---

## 11. Enforcing dependency rules with project references

Folders and namespaces enforce nothing. **Project references** do: if `Orders.Domain.csproj` does not reference Infrastructure, domain code that uses an infrastructure type *does not compile*. This section sets up the solution that sections 12 to 16 fill in; common settings go in `Directory.Build.props` ([guide 04](04-tooling-build-and-deploy.md)):

```json
// file: clean/global.json
{ "test": { "runner": "Microsoft.Testing.Platform" } }
```

```xml
<!-- file: clean/Directory.Build.props -->
<Project>
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>
</Project>
```

```xml
<!-- file: clean/Orders.slnx -->
<Solution>
  <Folder Name="/src/">
    <Project Path="src/Orders.Domain/Orders.Domain.csproj" />
    <Project Path="src/Orders.Application/Orders.Application.csproj" />
    <Project Path="src/Orders.Infrastructure/Orders.Infrastructure.csproj" />
    <Project Path="src/Orders.Api/Orders.Api.csproj" />
  </Folder>
  <Folder Name="/tests/">
    <Project Path="tests/Orders.Domain.Tests/Orders.Domain.Tests.csproj" />
    <Project Path="tests/Orders.Application.Tests/Orders.Application.Tests.csproj" />
    <Project Path="tests/Orders.ArchitectureTests/Orders.ArchitectureTests.csproj" />
  </Folder>
</Solution>
```

(`.slnx` is the XML solution format `dotnet new sln` creates since the .NET 10 SDK.) The project files *are* the dependency diagram:

```xml
<!-- file: clean/src/Orders.Domain/Orders.Domain.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <!-- No ProjectReference and no PackageReference: the domain depends on nothing -->
</Project>
```

```xml
<!-- file: clean/src/Orders.Application/Orders.Application.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <ProjectReference Include="..\Orders.Domain\Orders.Domain.csproj" />
  </ItemGroup>
  <ItemGroup>
    <!-- Only a DI helper (section 14). ILogger<T>, IServiceCollection: shared framework in .NET 11 -->
    <PackageReference Include="Scrutor" Version="7.0.0" />
  </ItemGroup>
  <ItemGroup>
    <InternalsVisibleTo Include="Orders.Application.Tests" />   <!-- tests may see internal handlers -->
  </ItemGroup>
</Project>
```

**.NET 11 change:** the `Microsoft.Extensions.*.Abstractions` libraries (DI, logging, configuration, options, hosting, caching, diagnostics, file providers, primitives) are now part of the shared framework `Microsoft.NETCore.App`, so a class library can use `ILogger<T>` or `IServiceCollection` without packages. An explicit `PackageReference` to them now gives warning NU1510 (*"will not be pruned. This package is automatically available and does not need to be referenced explicitly"*), an error under `TreatWarningsAsErrors`. On .NET 10 you still need the packages.

```xml
<!-- file: clean/src/Orders.Infrastructure/Orders.Infrastructure.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <ProjectReference Include="..\Orders.Application\Orders.Application.csproj" />
  </ItemGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="11.0.0" />
  </ItemGroup>
</Project>
```

```xml
<!-- file: clean/src/Orders.Api/Orders.Api.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Web">
  <ItemGroup>
    <ProjectReference Include="..\Orders.Application\Orders.Application.csproj" />
    <ProjectReference Include="..\Orders.Infrastructure\Orders.Infrastructure.csproj" />
  </ItemGroup>
</Project>
```

Project *and package* references are **transitive**: the Api sees Domain types through Application, and Infrastructure's EF Core flows to the Api. Use `<DisableTransitiveProjectReferences>true</DisableTransitiveProjectReferences>` or `PrivateAssets="all"` to stop the flow, and keep heavy packages out of inner projects. Now break the rule:

```csharp
// file: clean/src/Orders.Domain/Shortcut.cs
namespace Orders.Domain;

public class Shortcut
{
    // "I just need to save the order from here..."
    public void Save(Orders.Infrastructure.Persistence.OrdersDbContext db) { }
}
```

```console
$ cd clean
$ dotnet build src/Orders.Domain 2>&1 | grep -o 'error CS[0-9]*: .*' | sort -u
error CS0234: The type or namespace name 'Infrastructure' does not exist in the namespace 'Orders' (are you missing an assembly reference?) [<any>/Orders.Domain.csproj]
$ rm src/Orders.Domain/Shortcut.cs
```

Adding the reference is not an option either: it would be circular, which MSBuild refuses. The only way forward is the intended one: an interface inside, an implementation outside. Finer rules ("handlers are `internal sealed`", "the Api never uses `DbContext`", "no `DateTime.Now`") need architecture tests ([section 16](#16-architecture-tests-with-netarchtest-and-archunitnet)) or `BannedApiAnalyzers` ([guide 04](04-tooling-build-and-deploy.md)).

### How many projects?

| Setup | Projects | When |
|---|---|---|
| One project, folders per layer or per feature | 1 (+ tests) | Small services; rely on architecture tests and `internal` for rules |
| Domain + one "everything else" project | 2 | The domain must stay pure, the rest is simple |
| Domain, Application, Infrastructure, Api | 4 | The usual clean architecture setup; rules enforced by the compiler |
| Per module: Contracts, Core, Infrastructure | 3 per module | Modular monolith ([section 15](#15-modular-monolith)) |

More projects mean slower builds and more `public` types; fewer mean the rules depend on tests and discipline. Both are valid.

---

## 12. DDD tactical patterns on the orders service

**Domain-Driven Design** (DDD, Eric Evans, 2003) has a *strategic* half (split the business into **bounded contexts** such as Ordering and Shipping, each with its own model and **ubiquitous language**, the business's words used unchanged in code) and a *tactical* half: building blocks for the model inside one context, applied here to the orders service.

| Building block | What it is | In the orders service |
|---|---|---|
| **Entity** | An object with an identity that stays the same while its data changes | `Order` (two orders with the same items are still different orders) |
| **Value object** | An object defined only by its values; immutable; no identity | `Money`, `Sku`, `Quantity`, `OrderItem`, `OrderId` |
| **Aggregate** | A cluster of objects changed together as one unit, with one entry point (the **aggregate root**) that protects the rules (**invariants**) | `Order` is the root; `OrderItem`s are only changed through it |
| **Domain event** | A record of something that happened, in past tense | `OrderPlaced`, `OrderPaid`, `OrderCancelled` |
| **Repository** | A collection-like interface to load and save whole aggregates | `IOrderRepository` |
| **Domain service** | Domain logic that does not belong to one entity | `CreditPolicy` (needs data about several orders) |
| **Factory** | Creates a valid aggregate | `Order.Create(...)` |

### Building blocks shared by the domain

`Entity<TId>` gives identity-based equality; `AggregateRoot<TId>` collects domain events. The `Result` types from [section 9](#9-result-and-option-types-unions-and-closed-hierarchies), plus a non-generic `Result`, live in the domain because it must not depend on a package.

```csharp
// file: clean/src/Orders.Domain/Common/Result.cs
namespace Orders.Domain.Common;

public enum ErrorKind { Validation, NotFound, Conflict }

public sealed record Error(ErrorKind Kind, string Code, string Message)
{
    public static Error Validation(string code, string message) => new(ErrorKind.Validation, code, message);
    public static Error NotFound(string code, string message) => new(ErrorKind.NotFound, code, message);
    public static Error Conflict(string code, string message) => new(ErrorKind.Conflict, code, message);
}

public readonly struct Result
{
    private readonly Error? _error;
    private Result(Error? error) => _error = error;
    public bool IsSuccess => _error is null;
    public Error Error => _error ?? throw new InvalidOperationException("Result is a success");
    public static Result Success() => new(null);
    public static implicit operator Result(Error error) => new(error);
}

public readonly struct Result<T>
{
    private readonly T? _value;
    private readonly Error? _error;
    private Result(T value) => _value = value;
    private Result(Error error) => _error = error;

    public bool IsSuccess => _error is null;
    public T Value => _error is null ? _value! : throw new InvalidOperationException($"No value: {_error}");
    public Error Error => _error ?? throw new InvalidOperationException("Result is a success");

    public static implicit operator Result<T>(T value) => new(value);
    public static implicit operator Result<T>(Error error) => new(error);

    public Result<TOut> Map<TOut>(Func<T, TOut> map) => _error is null ? map(_value!) : _error;
    public TOut Match<TOut>(Func<T, TOut> success, Func<Error, TOut> failure) => _error is null ? success(_value!) : failure(_error);
}
```

```csharp
// file: clean/src/Orders.Domain/Common/AggregateRoot.cs
namespace Orders.Domain.Common;

public interface IDomainEvent;

public interface IHasDomainEvents
{
    IReadOnlyList<IDomainEvent> DomainEvents { get; }
    void ClearDomainEvents();
}

public abstract class Entity<TId> where TId : notnull
{
    public TId Id { get; protected init; } = default!;

    // Entities are equal when they are the same kind of thing with the same identity
    public override bool Equals(object? obj) =>
        obj is Entity<TId> other && other.GetType() == GetType() && EqualityComparer<TId>.Default.Equals(Id, other.Id);
    public override int GetHashCode() => HashCode.Combine(GetType(), Id);
}

public abstract class AggregateRoot<TId> : Entity<TId>, IHasDomainEvents where TId : notnull
{
    private readonly List<IDomainEvent> _domainEvents = [];
    public IReadOnlyList<IDomainEvent> DomainEvents => _domainEvents;
    protected void Raise(IDomainEvent domainEvent) => _domainEvents.Add(domainEvent);
    public void ClearDomainEvents() => _domainEvents.Clear();
}
```

### Value objects

A value object replaces a primitive with a small type that **validates once** and **means something**, curing *primitive obsession* (`AddItem(string, int, decimal)` accepts `AddItem("", -3, -1m)`, and two `Guid` ids are easily swapped). Records fit perfectly: `readonly record struct` for tiny wrappers, `sealed record` when an invalid default would be dangerous.

```csharp
// file: clean/src/Orders.Domain/Orders/ValueObjects.cs
using Orders.Domain.Common;

namespace Orders.Domain.Orders;

// Strongly typed ids: an OrderId cannot be passed where a CustomerId is expected
public readonly record struct OrderId(Guid Value)
{
    public static OrderId New() => new(Guid.CreateVersion7());   // time-ordered GUIDs index well
    public override string ToString() => Value.ToString();
}

public readonly record struct CustomerId(Guid Value)
{
    public override string ToString() => Value.ToString();
}

public readonly record struct Sku
{
    public string Value { get; }
    private Sku(string value) => Value = value;

    public static Result<Sku> Create(string? value)
    {
        if (string.IsNullOrWhiteSpace(value))
            return Error.Validation("Sku.Empty", "SKU is required");
        var normalized = value.Trim().ToUpperInvariant();
        if (normalized.Length > 20 || !normalized.All(c => char.IsAsciiLetterOrDigit(c) || c == '-'))
            return Error.Validation("Sku.Invalid", $"'{value}' is not a valid SKU");
        return new Sku(normalized);
    }

    public override string ToString() => Value;
}

public readonly record struct Quantity
{
    public const int Max = 100;
    public int Value { get; }
    private Quantity(int value) => Value = value;

    public static Result<Quantity> Create(int value) => value is >= 1 and <= Max
        ? new Quantity(value)
        : Error.Validation("Quantity.OutOfRange", $"Quantity must be between 1 and {Max}, was {value}");

    public Quantity Add(Quantity other) => new(Value + other.Value);
    public override string ToString() => Value.ToString();
}

public sealed record Money(decimal Amount, string Currency)
{
    public static Money Zero(string currency = "EUR") => new(0m, currency);
    public static Money Euros(decimal amount) => new(amount, "EUR");

    public static Money operator +(Money a, Money b) =>
        a.Currency == b.Currency ? new(a.Amount + b.Amount, a.Currency)
            : throw new InvalidOperationException($"Cannot add {a.Currency} and {b.Currency}");

    public static Money operator *(Money a, int factor) => new(a.Amount * factor, a.Currency);

    public override string ToString() => $"{Amount:0.00} {Currency}";
}

// An order line is a value object too: change the quantity = replace the line
public sealed record OrderItem(Sku Sku, Quantity Quantity, Money UnitPrice)
{
    private OrderItem() : this(default, default, Money.Zero()) { }   // for EF Core
    public Money LineTotal => UnitPrice * Quantity.Value;
}
```

`Sku.Create` returns a `Result` because invalid SKUs come from users; `Money`'s `+` throws because mixing currencies is a programming error. The private constructor on `OrderItem` is a concession to EF Core (it cannot bind a constructor parameter to a nested complex property); small concessions like this are cheaper than a separate persistence model.

### The aggregate root

`Order`'s public surface is **behavior** (`AddItem`, `Pay`, `Ship`, `Cancel`), not setters, and each method checks the **invariants**: 1 to 10 lines with unique SKUs; items added only while `New`; paid once with exactly the total; only paid orders ship; shipped orders cannot be cancelled; `Total` always equals the sum of the lines.

```csharp
// file: clean/src/Orders.Domain/Orders/Order.cs
using Orders.Domain.Common;

namespace Orders.Domain.Orders;

public enum OrderStatus { New, Paid, Shipped, Cancelled }

public sealed class Order : AggregateRoot<OrderId>
{
    public const int MaxLines = 10;

    private readonly List<OrderItem> _items = [];

    public CustomerId CustomerId { get; private set; }
    public OrderStatus Status { get; private set; }
    public DateTimeOffset CreatedAt { get; private set; }
    public Money Total { get; private set; } = Money.Zero();
    public IReadOnlyList<OrderItem> Items => _items.AsReadOnly();

    private Order() { }   // for EF Core

    // Factory: the only way to create an order, and it always creates a valid one
    public static Result<Order> Create(CustomerId customerId, IReadOnlyList<(Sku Sku, Quantity Quantity, Money UnitPrice)> lines,
                                       DateTimeOffset now)
    {
        if (lines.Count == 0)
            return OrderErrors.Empty;

        var order = new Order { Id = OrderId.New(), CustomerId = customerId, Status = OrderStatus.New, CreatedAt = now };
        foreach (var (sku, quantity, price) in lines)
        {
            var added = order.AddItem(sku, quantity, price);
            if (!added.IsSuccess) return added.Error;
        }
        order.Raise(new OrderPlaced(order.Id, customerId, order.Total, now));
        return order;
    }

    public Result AddItem(Sku sku, Quantity quantity, Money unitPrice)
    {
        if (Status != OrderStatus.New)
            return OrderErrors.NotModifiable(Status);
        if (unitPrice.Amount <= 0)
            return Error.Validation("Order.InvalidPrice", $"Price for {sku} must be positive");

        var index = _items.FindIndex(i => i.Sku == sku);
        if (index >= 0)
        {
            var existing = _items[index];
            if (existing.Quantity.Value + quantity.Value > Quantity.Max)
                return Error.Validation("Order.QuantityTooHigh", $"At most {Quantity.Max} x {sku}");
            _items[index] = existing with { Quantity = existing.Quantity.Add(quantity) };
        }
        else
        {
            if (_items.Count == MaxLines)
                return OrderErrors.TooManyLines;
            _items.Add(new OrderItem(sku, quantity, unitPrice));
        }
        RecalculateTotal();
        return Result.Success();
    }

    public Result Pay(Money amount, DateTimeOffset now)
    {
        if (Status != OrderStatus.New)
            return OrderErrors.InvalidTransition(Status, OrderStatus.Paid);
        if (amount != Total)
            return Error.Validation("Order.WrongAmount", $"Expected {Total}, got {amount}");
        Status = OrderStatus.Paid;
        Raise(new OrderPaid(Id, amount, now));
        return Result.Success();
    }

    public Result Ship()
    {
        if (Status != OrderStatus.Paid)
            return OrderErrors.InvalidTransition(Status, OrderStatus.Shipped);
        Status = OrderStatus.Shipped;
        return Result.Success();
    }

    public Result Cancel(string reason, DateTimeOffset now)
    {
        if (Status is not (OrderStatus.New or OrderStatus.Paid))
            return OrderErrors.InvalidTransition(Status, OrderStatus.Cancelled);
        var wasPaid = Status == OrderStatus.Paid;
        Status = OrderStatus.Cancelled;
        Raise(new OrderCancelled(Id, reason, RefundDue: wasPaid ? Total : Money.Zero(Total.Currency), now));
        return Result.Success();
    }

    private void RecalculateTotal() =>
        Total = _items.Aggregate(Money.Zero(), (sum, item) => sum + item.LineTotal);
}

public static class OrderErrors
{
    public static readonly Error Empty = Error.Validation("Order.Empty", "An order needs at least one item");
    public static readonly Error TooManyLines = Error.Validation("Order.TooManyLines", $"An order has at most {Order.MaxLines} lines");
    public static Error NotFound(OrderId id) => Error.NotFound("Order.NotFound", $"Order {id} was not found");
    public static Error NotModifiable(OrderStatus status) => Error.Conflict("Order.NotModifiable", $"Cannot change an order that is {status}");
    public static Error InvalidTransition(OrderStatus from, OrderStatus to) =>
        Error.Conflict("Order.InvalidTransition", $"Cannot go from {from} to {to}");
}
```

```csharp
// file: clean/src/Orders.Domain/Orders/Events.cs
using Orders.Domain.Common;

namespace Orders.Domain.Orders;

public sealed record OrderPlaced(OrderId OrderId, CustomerId CustomerId, Money Total, DateTimeOffset OccurredAt) : IDomainEvent;
public sealed record OrderPaid(OrderId OrderId, Money Amount, DateTimeOffset OccurredAt) : IDomainEvent;
public sealed record OrderCancelled(OrderId OrderId, string Reason, Money RefundDue, DateTimeOffset OccurredAt) : IDomainEvent;
```

Design decisions to notice:

- **Private setters** (EF Core can still set them) and a **read-only `Items` view** over the private `_items` list: state changes only through methods that check the rules.
- **The clock is a parameter**: the domain never reads the time, so tests are deterministic.
- **Domain events are collected, not published**; infrastructure dispatches them after saving ([section 13](#13-persisting-aggregates-and-dispatching-domain-events)).
- **One aggregate per transaction**, and **other aggregates by id** (`CustomerId`, not a `Customer` object). Reserving stock after `OrderPlaced` happens in a separate transaction, triggered by the event.

### Repository and domain service

A **repository** loads and adds whole aggregates (saving goes through the unit of work). It exposes no `IQueryable` or per-column updates that would bypass the rules. The interface lives with the domain, the implementation in infrastructure.

```csharp
// file: clean/src/Orders.Domain/Orders/IOrderRepository.cs
namespace Orders.Domain.Orders;

public interface IOrderRepository
{
    Task<Order?> GetAsync(OrderId id, CancellationToken ct = default);
    Task<Money> GetOpenTotalAsync(CustomerId customerId, CancellationToken ct = default);
    void Add(Order order);
}
```

A **domain service** holds a rule that belongs to no single entity: "at most 1,000 EUR in unpaid orders per customer" needs data about several orders. It stays pure; the application layer loads the data and passes it in.

```csharp
// file: clean/src/Orders.Domain/Orders/CreditPolicy.cs
using Orders.Domain.Common;

namespace Orders.Domain.Orders;

public sealed class CreditPolicy
{
    public static readonly Money DefaultLimit = Money.Euros(1000m);

    public Result CheckCanPlace(Money openOrdersTotal, Money newOrderTotal, Money? limit = null)
    {
        var max = limit ?? DefaultLimit;
        var exposure = openOrdersTotal + newOrderTotal;
        return exposure.Amount <= max.Amount
            ? Result.Success()
            : Error.Conflict("Customer.CreditLimit", $"Open orders would reach {exposure}, limit is {max}");
    }
}
```

(A domain service has rules and no I/O; an *application* service or handler coordinates load-call-save; an *infrastructure* service talks to the outside world.)

### Testing the domain

Domain tests are the cheapest and most valuable tests: no database, no container, no mocks.

```xml
<!-- file: clean/tests/Orders.Domain.Tests/Orders.Domain.Tests.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="xunit.v3" Version="4.0.4" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="..\..\src\Orders.Domain\Orders.Domain.csproj" />
  </ItemGroup>
  <ItemGroup>
    <Using Include="Xunit" />
  </ItemGroup>
</Project>
```

```csharp
// file: clean/tests/Orders.Domain.Tests/OrderTests.cs
using Orders.Domain.Common;
using Orders.Domain.Orders;

namespace Orders.Domain.Tests;

public class OrderTests
{
    private static readonly DateTimeOffset Now = new(2026, 12, 8, 10, 0, 0, TimeSpan.Zero);
    private static Sku Sku(string s) => Orders.Sku.Create(s).Value;
    private static Quantity Qty(int q) => Quantity.Create(q).Value;
    private static Order NewOrder(params (string Sku, int Qty, decimal Price)[] lines) =>
        Order.Create(new CustomerId(Guid.Empty), [.. lines.Select(l => (Sku(l.Sku), Qty(l.Qty), Money.Euros(l.Price)))], Now).Value;

    [Fact]
    public void Create_computes_total_and_raises_OrderPlaced()
    {
        var order = NewOrder(("BOOK", 2, 15m), ("PEN", 3, 2m));
        Assert.Equal(Money.Euros(36m), order.Total);
        Assert.IsType<OrderPlaced>(Assert.Single(order.DomainEvents));
    }

    [Fact]
    public void Adding_the_same_sku_merges_the_lines()
    {
        var order = NewOrder(("BOOK", 2, 15m));
        Assert.True(order.AddItem(Sku("book"), Qty(1), Money.Euros(15m)).IsSuccess);   // normalized to BOOK
        Assert.Equal(3, Assert.Single(order.Items).Quantity.Value);
    }

    [Fact]
    public void Pay_requires_the_exact_total()
    {
        var order = NewOrder(("BOOK", 1, 15m));
        Assert.Equal(ErrorKind.Validation, order.Pay(Money.Euros(10m), Now).Error.Kind);
        Assert.True(order.Pay(Money.Euros(15m), Now).IsSuccess);
        Assert.IsType<OrderPaid>(order.DomainEvents[^1]);
    }

    [Fact]
    public void Shipped_orders_cannot_be_cancelled_or_changed()
    {
        var order = NewOrder(("BOOK", 1, 15m));
        order.Pay(order.Total, Now);
        order.Ship();
        Assert.Equal("Order.InvalidTransition", order.Cancel("changed my mind", Now).Error.Code);
        Assert.Equal("Order.NotModifiable", order.AddItem(Sku("PEN"), Qty(1), Money.Euros(1m)).Error.Code);
    }

    [Theory]
    [InlineData("book", true)]
    [InlineData("  PEN-2 ", true)]
    [InlineData("", false)]
    [InlineData("no spaces", false)]
    public void Sku_validation(string input, bool valid) => Assert.Equal(valid, Orders.Sku.Create(input).IsSuccess);

    [Fact]
    public void Adding_different_currencies_is_a_bug() =>
        Assert.Throws<InvalidOperationException>(() => Money.Euros(1m) + new Money(1m, "USD"));

    [Fact]
    public void Credit_policy_rejects_orders_over_the_limit()
    {
        var policy = new CreditPolicy();
        Assert.True(policy.CheckCanPlace(Money.Euros(900m), Money.Euros(100m)).IsSuccess);
        Assert.Equal("Customer.CreditLimit", policy.CheckCanPlace(Money.Euros(900m), Money.Euros(100.01m)).Error.Code);
    }
}
```

```console
$ cd clean
$ dotnet test --project tests/Orders.Domain.Tests
...
Test run summary: Passed!
  total: 10
  failed: 0
  succeeded: 10
  skipped: 0
  duration: <any>
```

Ten tests: each row of a `[Theory]` counts as one test.

---

## 13. Persisting aggregates and dispatching domain events

Three EF Core features persist the aggregate *without* changing its design ([guide 08](08-data-access-and-ef-core.md)): **value converters** store `OrderId` as a `Guid`; **complex types** store `Money` as two columns; **complex collections mapped to JSON** (EF Core 10+) store the `OrderItem` value objects in one JSON column, which fits DDD since lines have no identity of their own.

First the ports the infrastructure implements, all in the Application project, including the message and handler interfaces that [section 14](#14-cqrs-with-and-without-a-mediator) uses:

```csharp
// file: clean/src/Orders.Application/Abstractions/Ports.cs
using Orders.Domain.Common;

namespace Orders.Application.Abstractions;

public interface IUnitOfWork
{
    Task SaveChangesAsync(CancellationToken ct = default);
}

public interface IDomainEventHandler<in TEvent> where TEvent : IDomainEvent
{
    Task HandleAsync(TEvent domainEvent, CancellationToken ct);
}

public interface IEmailSender
{
    Task SendAsync(string to, string subject, string body, CancellationToken ct);
}

// CQRS messages and handlers (section 14)
public interface ICommand<TResult>;
public interface IQuery<TResult>;

public interface ICommandHandler<in TCommand, TResult> where TCommand : ICommand<TResult>
{
    Task<TResult> HandleAsync(TCommand command, CancellationToken ct);
}

public interface IQueryHandler<in TQuery, TResult> where TQuery : IQuery<TResult>
{
    Task<TResult> HandleAsync(TQuery query, CancellationToken ct);
}
```

```csharp
// file: clean/src/Orders.Application/Orders/EventHandlers.cs
using Orders.Application.Abstractions;
using Orders.Domain.Orders;

namespace Orders.Application.Orders;

// A side effect of placing an order, kept out of the aggregate and out of the command handler
internal sealed class SendConfirmationWhenOrderPlaced(IEmailSender email) : IDomainEventHandler<OrderPlaced>
{
    public Task HandleAsync(OrderPlaced e, CancellationToken ct) =>
        email.SendAsync($"customer-{e.CustomerId}", "Order received", $"Order {e.OrderId}: total {e.Total}", ct);
}
```

The infrastructure: a `DbContext` that maps the aggregate, implements `IUnitOfWork`, and dispatches domain events after a successful save.

```csharp
// file: clean/src/Orders.Infrastructure/Persistence/OrdersDbContext.cs
using Microsoft.EntityFrameworkCore;
using Orders.Application.Abstractions;
using Orders.Domain.Common;
using Orders.Domain.Orders;

namespace Orders.Infrastructure.Persistence;

public sealed class OrdersDbContext(DbContextOptions<OrdersDbContext> options, DomainEventDispatcher dispatcher)
    : DbContext(options), IUnitOfWork
{
    public DbSet<Order> Orders => Set<Order>();

    protected override void OnModelCreating(ModelBuilder model)
    {
        model.Entity<Order>(order =>
        {
            order.HasKey(o => o.Id);
            order.Property(o => o.Id).HasConversion(id => id.Value, value => new OrderId(value));
            order.Property(o => o.CustomerId).HasConversion(id => id.Value, value => new CustomerId(value));
            order.Property(o => o.Status).HasConversion<string>().HasMaxLength(16);
            order.ComplexProperty(o => o.Total);
            order.Ignore(o => o.DomainEvents);

            // The public Items property is a read-only view, so map the private field instead
            order.Ignore(o => o.Items);
            order.ComplexCollection<List<OrderItem>, OrderItem>("_items", items =>
            {
                items.ToJson("Items");
                items.Property(i => i.Sku).HasConversion(s => s.Value, v => SkuFromDb(v));
                items.Property(i => i.Quantity).HasConversion(q => q.Value, v => QuantityFromDb(v));
                items.ComplexProperty(i => i.UnitPrice);
            });
        });
    }

    // Values in the database were validated when they were written
    private static Sku SkuFromDb(string value) => Sku.Create(value).Value;
    private static Quantity QuantityFromDb(int value) => Quantity.Create(value).Value;

    async Task IUnitOfWork.SaveChangesAsync(CancellationToken ct)
    {
        // 1. Collect events from every tracked aggregate, and clear them so they are not sent twice
        var aggregates = ChangeTracker.Entries<IHasDomainEvents>().Select(e => e.Entity).ToList();
        var events = aggregates.SelectMany(a => a.DomainEvents).ToList();
        aggregates.ForEach(a => a.ClearDomainEvents());

        // 2. Save the state
        await SaveChangesAsync(ct);

        // 3. Publish in-process, after the commit
        await dispatcher.DispatchAsync(events, ct);
    }
}
```

The converters re-validate through `Sku.Create(...)`; values in the database were valid when written.

```csharp
// file: clean/src/Orders.Infrastructure/Persistence/OrderRepository.cs
using Microsoft.EntityFrameworkCore;
using Orders.Domain.Orders;

namespace Orders.Infrastructure.Persistence;

internal sealed class OrderRepository(OrdersDbContext db) : IOrderRepository
{
    public Task<Order?> GetAsync(OrderId id, CancellationToken ct) =>
        db.Orders.FirstOrDefaultAsync(o => o.Id == id, ct);

    public async Task<Money> GetOpenTotalAsync(CustomerId customerId, CancellationToken ct)
    {
        // Load only the amounts, then sum in memory: SQLite cannot SUM a decimal stored as TEXT
        var amounts = await db.Orders
            .Where(o => o.CustomerId == customerId && o.Status == OrderStatus.New)
            .Select(o => o.Total.Amount)
            .ToListAsync(ct);
        return Money.Euros(amounts.Sum());
    }

    public void Add(Order order) => db.Orders.Add(order);
}
```

```csharp
// file: clean/src/Orders.Infrastructure/DomainEventDispatcher.cs
using Microsoft.Extensions.DependencyInjection;
using Orders.Application.Abstractions;
using Orders.Domain.Common;

namespace Orders.Infrastructure;

public sealed class DomainEventDispatcher(IServiceProvider services)
{
    public async Task DispatchAsync(IEnumerable<IDomainEvent> events, CancellationToken ct)
    {
        foreach (var domainEvent in events)
        {
            // Find IDomainEventHandler<TheConcreteEventType> for each event
            var handlerType = typeof(IDomainEventHandler<>).MakeGenericType(domainEvent.GetType());
            foreach (var handler in services.GetServices(handlerType))
            {
                var task = (Task)handlerType.GetMethod("HandleAsync")!.Invoke(handler, [domainEvent, ct])!;
                await task;
            }
        }
    }
}
```

```csharp
// file: clean/src/Orders.Infrastructure/Email/LoggingEmailSender.cs
using Microsoft.Extensions.Logging;
using Orders.Application.Abstractions;

namespace Orders.Infrastructure.Email;

// A stand-in for a real SMTP or SendGrid adapter
internal sealed class LoggingEmailSender(ILogger<LoggingEmailSender> log) : IEmailSender
{
    public Task SendAsync(string to, string subject, string body, CancellationToken ct)
    {
        log.LogInformation("E-mail to {To}: {Subject} - {Body}", to, subject, body);
        return Task.CompletedTask;
    }
}
```

The infrastructure exposes one extension method that registers everything. The Api calls it; nobody else needs to know the concrete classes, which can stay `internal`:

```csharp
// file: clean/src/Orders.Infrastructure/DependencyInjection.cs
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Orders.Application.Abstractions;
using Orders.Domain.Orders;
using Orders.Infrastructure.Email;
using Orders.Infrastructure.Persistence;

namespace Orders.Infrastructure;

public static class DependencyInjection
{
    public static IServiceCollection AddInfrastructure(this IServiceCollection services, Action<DbContextOptionsBuilder> configureDb)
    {
        services.AddDbContext<OrdersDbContext>(configureDb);
        services.AddScoped<IUnitOfWork>(sp => sp.GetRequiredService<OrdersDbContext>());
        services.AddScoped<IOrderRepository, OrderRepository>();
        services.AddScoped<DomainEventDispatcher>();
        services.AddSingleton<IEmailSender, LoggingEmailSender>();
        services.Scan(scan => scan.FromAssemblyOf<OrdersDbContext>()      // query handlers (section 14); Scrutor
            .AddClasses(c => c.AssignableTo(typeof(IQueryHandler<,>)), publicOnly: false)
            .AsImplementedInterfaces()
            .WithScopedLifetime());
        return services;
    }

    // Demo only: recreate the schema at startup. Real apps apply migrations (guide 08).
    public static async Task ResetDatabaseAsync(this IServiceProvider services)
    {
        await using var scope = services.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<OrdersDbContext>();
        await db.Database.EnsureDeletedAsync();
        await db.Database.EnsureCreatedAsync();
    }
}
```

The Application project gets the same kind of method; for now it only registers the event handler (section 14 adds the command handlers):

```csharp
// file: clean/src/Orders.Application/DependencyInjection.cs
using Microsoft.Extensions.DependencyInjection;
using Orders.Application.Abstractions;
using Orders.Domain.Orders;

namespace Orders.Application;

public static class DependencyInjection
{
    public static IServiceCollection AddApplication(this IServiceCollection services)
    {
        // Every handler in this assembly, including internal ones (Scrutor scanning)
        services.Scan(scan => scan.FromAssemblyOf<IUnitOfWork>()
            .AddClasses(c => c.AssignableToAny(typeof(ICommandHandler<,>), typeof(IDomainEventHandler<>)), publicOnly: false)
            .AsImplementedInterfaces()
            .WithScopedLifetime());
        services.AddSingleton<CreditPolicy>();
        services.AddSingleton(TimeProvider.System);
        return services;
    }
}
```

The round trip (save, reload in a new `DbContext`, dispatch `OrderPlaced` once) is exercised end to end by the API run in [section 14](#14-cqrs-with-and-without-a-mediator). For integration tests, SQLite in-memory is fast and, unlike the EF Core InMemory provider, a real relational database (keep the connection open: the database dies with its last connection); use Testcontainers for the production engine ([guide 05](05-testing.md)).

### When should domain events be dispatched?

The context above dispatches **after** `SaveChangesAsync`. Each choice has a trade-off:

| When | Pros | Cons |
|---|---|---|
| Before saving, in the same transaction | Handlers can change other aggregates atomically | Breaks "one aggregate per transaction"; side effects (e-mails) happen even if the save then fails |
| After saving (this example) | Side effects only for committed changes | If the process crashes between the commit and the dispatch, the event is lost |
| **Transactional outbox** | Events are saved in the same transaction as the aggregate (an `OutboxMessages` table) and published by a background worker; nothing is lost | More moving parts; handlers must be idempotent because delivery is *at least once* |

Use the outbox for anything that must not be lost ([guide 09](09-distributed-systems-and-aspire.md)). Domain events stay inside a bounded context; **integration events** cross modules or services ([section 15](#15-modular-monolith)).

---

## 14. CQRS with and without a mediator

**CQRS** (Command Query Responsibility Segregation, Greg Young) separates **commands** (intentions such as `PlaceOrder` that go through the domain model and return little) from **queries** (data shaped for the caller, no changes, no domain model needed: `AsNoTracking`, Dapper, a view). CQRS does **not** require two databases, event sourcing or a bus; the useful core is "commands use the rich model, queries project straight to DTOs". The `ICommand`/`IQuery`/handler interfaces were defined with the other ports in [section 13](#13-persisting-aggregates-and-dispatching-domain-events).

### Command handlers

A command handler is an application service for one use case, always the same shape: primitives to value objects, load, call the domain, save. No business rules of its own:

```csharp
// file: clean/src/Orders.Application/Orders/PlaceOrder.cs
using Orders.Application.Abstractions;
using Orders.Domain.Common;
using Orders.Domain.Orders;

namespace Orders.Application.Orders;

public sealed record PlaceOrder(Guid CustomerId, IReadOnlyList<PlaceOrder.Line> Lines) : ICommand<Result<OrderId>>
{
    public sealed record Line(string Sku, int Quantity, decimal UnitPrice);
}

internal sealed class PlaceOrderHandler(IOrderRepository orders, IUnitOfWork unitOfWork, CreditPolicy credit, TimeProvider clock)
    : ICommandHandler<PlaceOrder, Result<OrderId>>
{
    public async Task<Result<OrderId>> HandleAsync(PlaceOrder command, CancellationToken ct)
    {
        // 1. Primitives -> value objects (validation of single values)
        var lines = new List<(Sku, Quantity, Money)>();
        foreach (var line in command.Lines)
        {
            var sku = Sku.Create(line.Sku);
            if (!sku.IsSuccess) return sku.Error;
            var quantity = Quantity.Create(line.Quantity);
            if (!quantity.IsSuccess) return quantity.Error;
            lines.Add((sku.Value, quantity.Value, Money.Euros(line.UnitPrice)));
        }

        // 2. The aggregate enforces its own invariants
        var customerId = new CustomerId(command.CustomerId);
        var created = Order.Create(customerId, lines, clock.GetUtcNow());
        if (!created.IsSuccess) return created.Error;
        var order = created.Value;

        // 3. A rule across aggregates: domain service, data loaded by the application layer
        var open = await orders.GetOpenTotalAsync(customerId, ct);
        var allowed = credit.CheckCanPlace(open, order.Total);
        if (!allowed.IsSuccess) return allowed.Error;

        // 4. Persist (domain events are dispatched by the unit of work)
        orders.Add(order);
        await unitOfWork.SaveChangesAsync(ct);
        return order.Id;
    }
}
```

```csharp
// file: clean/src/Orders.Application/Orders/PayOrder.cs
using Orders.Application.Abstractions;
using Orders.Domain.Common;
using Orders.Domain.Orders;

namespace Orders.Application.Orders;

public sealed record PayOrder(Guid OrderId, decimal Amount) : ICommand<Result>;

internal sealed class PayOrderHandler(IOrderRepository orders, IUnitOfWork unitOfWork, TimeProvider clock)
    : ICommandHandler<PayOrder, Result>
{
    public async Task<Result> HandleAsync(PayOrder command, CancellationToken ct)
    {
        var id = new OrderId(command.OrderId);
        if (await orders.GetAsync(id, ct) is not { } order)
            return OrderErrors.NotFound(id);

        var paid = order.Pay(Money.Euros(command.Amount), clock.GetUtcNow());
        if (!paid.IsSuccess) return paid;

        await unitOfWork.SaveChangesAsync(ct);
        return Result.Success();
    }
}
```

### Queries: bypass the domain model

The query and DTO are part of the use-case contract (Application); the *handler* is pure data access, so it lives in Infrastructure. An `IOrderReadRepository` with a single projection implementation would add nothing.

```csharp
// file: clean/src/Orders.Application/Orders/GetOrder.cs
using Orders.Application.Abstractions;

namespace Orders.Application.Orders;

public sealed record GetOrder(Guid OrderId) : IQuery<OrderDto?>;

public sealed record OrderDto(Guid Id, Guid CustomerId, string Status, decimal Total, string Currency,
                              DateTimeOffset CreatedAt, IReadOnlyList<OrderLineDto> Items);
public sealed record OrderLineDto(string Sku, int Quantity, decimal UnitPrice);
```

```csharp
// file: clean/src/Orders.Infrastructure/Queries/OrderQueries.cs
using Microsoft.EntityFrameworkCore;
using Orders.Application.Abstractions;
using Orders.Application.Orders;
using Orders.Domain.Orders;
using Orders.Infrastructure.Persistence;

namespace Orders.Infrastructure.Queries;

internal sealed class GetOrderHandler(OrdersDbContext db) : IQueryHandler<GetOrder, OrderDto?>
{
    public async Task<OrderDto?> HandleAsync(GetOrder query, CancellationToken ct)
    {
        var id = new OrderId(query.OrderId);
        var o = await db.Orders.AsNoTracking().FirstOrDefaultAsync(x => x.Id == id, ct);
        return o is null ? null : new OrderDto(o.Id.Value, o.CustomerId.Value, o.Status.ToString(), o.Total.Amount,
            o.Total.Currency, o.CreatedAt, [.. o.Items.Select(i => new OrderLineDto(i.Sku.Value, i.Quantity.Value, i.UnitPrice.Amount))]);
    }
}

```

### Without a mediator: inject the handler

The simplest CQRS needs no dispatcher: an endpoint asks for the handler it needs (`IQueryHandler<GetOrder, OrderDto?> handler`, as the `GET` endpoint below does). It is explicit, fast and navigable. Cross-cutting concerns become **decorators** around `ICommandHandler<,>` ([section 5](#5-structural-patterns-adapter-and-decorator)), registered once for every handler:

```csharp
// file: clean/src/Orders.Application/Behaviors/LoggingDecorator.cs
using System.Diagnostics;
using Microsoft.Extensions.Logging;
using Orders.Application.Abstractions;
using Orders.Domain.Common;
using Orders.Domain.Orders;

namespace Orders.Application.Behaviors;

internal sealed class LoggingDecorator<TCommand, TResult>(ICommandHandler<TCommand, TResult> inner, ILogger<TCommand> log)
    : ICommandHandler<TCommand, TResult> where TCommand : ICommand<TResult>
{
    public async Task<TResult> HandleAsync(TCommand command, CancellationToken ct)
    {
        var started = Stopwatch.GetTimestamp();
        var result = await inner.HandleAsync(command, ct);
        log.LogInformation("{Command} finished in {Elapsed:0.0} ms: {Outcome}", typeof(TCommand).Name,
            Stopwatch.GetElapsedTime(started).TotalMilliseconds, Outcome(result));
        return result;
    }

    private static string Outcome(TResult result) => result switch
    {
        Result { IsSuccess: false } r => r.Error.Code,
        Result<OrderId> { IsSuccess: false } r => r.Error.Code,
        _ => "ok"
    };
}
```

(Adding an interface to the domain's `Result` types only so a logging decorator can read them would let an outer concern shape the inner layer; property patterns avoid that.) The built-in container cannot decorate open generics, so the final `AddApplication` uses Scrutor's `Decorate`:

```csharp
// file: clean/src/Orders.Application/DependencyInjection.cs
using Microsoft.Extensions.DependencyInjection;
using Orders.Application.Abstractions;
using Orders.Application.Behaviors;
using Orders.Domain.Orders;

namespace Orders.Application;

public static class DependencyInjection
{
    public static IServiceCollection AddApplication(this IServiceCollection services)
    {
        services.Scan(scan => scan.FromAssemblyOf<IUnitOfWork>()
            .AddClasses(c => c.AssignableToAny(typeof(ICommandHandler<,>), typeof(IDomainEventHandler<>)), publicOnly: false)
            .AsImplementedInterfaces()
            .WithScopedLifetime());

        services.Decorate(typeof(ICommandHandler<,>), typeof(LoggingDecorator<,>));   // new: every command handler
        services.AddScoped<IDispatcher, Dispatcher>();                                 // new: see below
        services.AddSingleton<CreditPolicy>();
        services.AddSingleton(TimeProvider.System);
        return services;
    }
}
```

### A hand-rolled dispatcher

Sometimes one entry point helps (`dispatcher.SendAsync(command)`), for example in a consumer receiving many command types. `SendAsync<TResult>(ICommand<TResult>)` knows `TResult` but not the concrete command type, so it builds and caches a small generic wrapper per command type:

```csharp
// file: clean/src/Orders.Application/Abstractions/Dispatcher.cs
using System.Collections.Concurrent;
using Microsoft.Extensions.DependencyInjection;

namespace Orders.Application.Abstractions;

public interface IDispatcher
{
    Task<TResult> SendAsync<TResult>(ICommand<TResult> command, CancellationToken ct = default);
}

internal sealed class Dispatcher(IServiceProvider services) : IDispatcher
{
    private static readonly ConcurrentDictionary<Type, object> Wrappers = new();

    public Task<TResult> SendAsync<TResult>(ICommand<TResult> command, CancellationToken ct = default)
    {
        var wrapper = (IWrapper<TResult>)Wrappers.GetOrAdd(command.GetType(),
            t => Activator.CreateInstance(typeof(CommandWrapper<,>).MakeGenericType(t, typeof(TResult)))!);
        return wrapper.Handle(command, services, ct);
    }

    private interface IWrapper<TResult> { Task<TResult> Handle(object message, IServiceProvider sp, CancellationToken ct); }

    private sealed class CommandWrapper<TCommand, TResult> : IWrapper<TResult> where TCommand : ICommand<TResult>
    {
        public Task<TResult> Handle(object message, IServiceProvider sp, CancellationToken ct) =>
            sp.GetRequiredService<ICommandHandler<TCommand, TResult>>().HandleAsync((TCommand)message, ct);
    }

}
```

That is essentially what MediatR does internally; the dispatcher resolves the *decorated* handler, so logging still applies.

### The API

The Api maps HTTP to commands and queries, and results to HTTP ([section 17](#17-error-handling-strategy)):

```csharp
// file: clean/src/Orders.Api/Program.cs
using Microsoft.EntityFrameworkCore;
using Orders.Api;
using Orders.Application;
using Orders.Application.Abstractions;
using Orders.Application.Orders;
using Orders.Infrastructure;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders().AddSimpleConsole(o => o.SingleLine = true);
builder.Logging.AddFilter("Microsoft", LogLevel.Warning);
builder.Services.AddProblemDetails();
builder.Services.AddApplication();
builder.Services.AddInfrastructure(db => db.UseSqlite(builder.Configuration.GetConnectionString("orders") ?? "Data Source=orders.db"));

var app = builder.Build();

await app.Services.ResetDatabaseAsync();

app.MapPost("/orders", async (CreateOrderRequest request, IDispatcher dispatcher, CancellationToken ct) =>
{
    var command = new PlaceOrder(request.CustomerId,
        [.. request.Items.Select(i => new PlaceOrder.Line(i.Sku, i.Quantity, i.UnitPrice))]);
    var result = await dispatcher.SendAsync(command, ct);
    return result.Match(id => Results.Created($"/orders/{id}", new { id = id.Value }), error => error.ToHttpResult());
});

app.MapPost("/orders/{id:guid}/pay", async (Guid id, PayRequest request, IDispatcher dispatcher, CancellationToken ct) =>
{
    var result = await dispatcher.SendAsync(new PayOrder(id, request.Amount), ct);
    return result.IsSuccess ? Results.NoContent() : result.Error.ToHttpResult();
});

// No dispatcher needed: inject the query handler directly
app.MapGet("/orders/{id:guid}", async (Guid id, IQueryHandler<GetOrder, OrderDto?> handler, CancellationToken ct) =>
    await handler.HandleAsync(new GetOrder(id), ct) is { } order ? Results.Ok(order) : Results.NotFound());

app.Run();

public sealed record CreateOrderRequest(Guid CustomerId, List<OrderItemRequest> Items);
public sealed record OrderItemRequest(string Sku, int Quantity, decimal UnitPrice);
public sealed record PayRequest(decimal Amount);
```

```csharp
// file: clean/src/Orders.Api/ErrorMapping.cs
using Orders.Domain.Common;

namespace Orders.Api;

public static class ErrorMapping
{
    public static IResult ToHttpResult(this Error error) => error.Kind switch
    {
        ErrorKind.Validation => Results.ValidationProblem(
            new Dictionary<string, string[]> { [error.Code] = [error.Message] }, title: "Invalid request"),
        ErrorKind.NotFound => Results.Problem(statusCode: 404, title: "Not found", detail: error.Message,
            extensions: new Dictionary<string, object?> { ["code"] = error.Code }),
        ErrorKind.Conflict => Results.Problem(statusCode: 409, title: "Conflict", detail: error.Message,
            extensions: new Dictionary<string, object?> { ["code"] = error.Code }),
        _ => Results.Problem(statusCode: 500)
    };
}
```

Run it; ids and timestamps change on every run:

```console
$ cd clean/src/Orders.Api
$ dotnet run --urls http://127.0.0.1:51210 > api.log 2>&1 &
$ curl -s -D headers.txt -w '%{http_code}\n' -X POST http://127.0.0.1:51210/orders -H 'Content-Type: application/json' -d '{"customerId":"11111111-1111-1111-1111-111111111111","items":[{"sku":"book","quantity":2,"unitPrice":15},{"sku":"PEN","quantity":1,"unitPrice":2.5}]}'
{"id":"<any>"}201
$ ID=$(grep -i '^location' headers.txt | tr -d '\r' | cut -d/ -f3); curl -s -w ' %{http_code}\n' -X POST http://127.0.0.1:51210/orders/$ID/pay -H 'Content-Type: application/json' -d '{"amount":30}'; curl -s -w '%{http_code}\n' -X POST http://127.0.0.1:51210/orders/$ID/pay -H 'Content-Type: application/json' -d '{"amount":32.5}'; curl -s http://127.0.0.1:51210/orders/$ID
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.1","title":"Invalid request","status":400,"errors":{"Order.WrongAmount":["Expected 32.50 EUR, got 30.00 EUR"]},"traceId":"<any>"} 400
204
{"id":"<any>","customerId":"11111111-1111-1111-1111-111111111111","status":"Paid","total":32.5,"currency":"EUR","createdAt":"<any>","items":[{"sku":"BOOK","quantity":2,"unitPrice":15.0},{"sku":"PEN","quantity":1,"unitPrice":2.5}]}
$ curl -s -X POST http://127.0.0.1:51210/orders -H 'Content-Type: application/json' -d '{"customerId":"11111111-1111-1111-1111-111111111111","items":[{"sku":"bad sku","quantity":1,"unitPrice":1}]}'
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.1","title":"Invalid request","status":400,"errors":{"Sku.Invalid":["'bad sku' is not a valid SKU"]},"traceId":"<any>"}
$ curl -s -o /dev/null -w '%{http_code}\n' -X POST http://127.0.0.1:51210/orders -H 'Content-Type: application/json' -d '{"customerId":"11111111-1111-1111-1111-111111111111","items":[{"sku":"TV","quantity":1,"unitPrice":990}]}'
201
$ curl -s -X POST http://127.0.0.1:51210/orders -H 'Content-Type: application/json' -d '{"customerId":"11111111-1111-1111-1111-111111111111","items":[{"sku":"CABLE","quantity":2,"unitPrice":10}]}'
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.10","title":"Conflict","status":409,"detail":"Open orders would reach 1010.00 EUR, limit is 1000.00 EUR","code":"Customer.CreditLimit","traceId":"<any>"}
$ grep -oE '(LoggingEmailSender|Orders.Application.Orders).*' api.log | sed -E 's/in [0-9.]+ ms/in N ms/'
LoggingEmailSender[0] E-mail to customer-11111111-1111-1111-1111-111111111111: Order received - Order <any>: total 32.50 EUR
Orders.Application.Orders.PlaceOrder[0] PlaceOrder finished in N ms: ok
Orders.Application.Orders.PayOrder[0] PayOrder finished in N ms: Order.WrongAmount
Orders.Application.Orders.PayOrder[0] PayOrder finished in N ms: ok
Orders.Application.Orders.PlaceOrder[0] PlaceOrder finished in N ms: Sku.Invalid
LoggingEmailSender[0] E-mail to customer-11111111-1111-1111-1111-111111111111: Order received - Order <any>: total 990.00 EUR
Orders.Application.Orders.PlaceOrder[0] PlaceOrder finished in N ms: ok
Orders.Application.Orders.PlaceOrder[0] PlaceOrder finished in N ms: Customer.CreditLimit
```

The TV order is accepted because the first order is paid and only `New` orders count as open; the next order would reach 1,010 EUR, so `CreditPolicy` rejects it. Every rule lives in the domain. The log shows the decorator around every command (no logging code in the handlers) and `OrderPlaced` dispatched once per saved order, *before* the decorator's line because dispatch happens inside the handler's save; the `GET` proves the aggregate was reloaded from the database. (The book's `unitPrice` came back as `15.0`: the value went through SQLite's JSON column, and a `decimal` keeps the *scale* it was read with.)

### Testing a command handler

Handlers depend only on ports, so tests use in-memory fakes and `FakeTimeProvider` (`Microsoft.Extensions.TimeProvider.Testing`). The handlers are `internal`; the Application project's `InternalsVisibleTo` ([section 11](#11-enforcing-dependency-rules-with-project-references)) lets the tests see them:

```xml
<!-- file: clean/tests/Orders.Application.Tests/Orders.Application.Tests.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="xunit.v3" Version="4.0.4" />
    <PackageReference Include="Microsoft.Extensions.TimeProvider.Testing" Version="11.0.1" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="..\..\src\Orders.Application\Orders.Application.csproj" />
  </ItemGroup>
  <ItemGroup>
    <Using Include="Xunit" />
  </ItemGroup>
</Project>
```

```csharp
// file: clean/tests/Orders.Application.Tests/PlaceOrderHandlerTests.cs
using Microsoft.Extensions.Time.Testing;
using Orders.Application.Abstractions;
using Orders.Application.Orders;
using Orders.Domain.Orders;

namespace Orders.Application.Tests;

public class PlaceOrderHandlerTests
{
    private static readonly Guid Ana = Guid.Parse("11111111-1111-1111-1111-111111111111");
    private readonly InMemoryOrders _orders = new();
    private readonly FakeTimeProvider _clock = new(new DateTimeOffset(2026, 12, 8, 9, 30, 0, TimeSpan.Zero));

    private PlaceOrderHandler Handler() => new(_orders, _orders, new CreditPolicy(), _clock);

    [Fact]
    public async Task Places_and_saves_a_valid_order()
    {
        var result = await Handler().HandleAsync(new PlaceOrder(Ana, [new("BOOK", 2, 15m)]), TestContext.Current.CancellationToken);
        Assert.Equal(result.Value, Assert.Single(_orders.Saved).Id);
        Assert.Equal(_clock.GetUtcNow(), _orders.Saved[0].CreatedAt);
    }

    [Fact]
    public async Task Credit_limit_counts_existing_open_orders()
    {
        var ct = TestContext.Current.CancellationToken;
        Assert.True((await Handler().HandleAsync(new PlaceOrder(Ana, [new("TV", 1, 900m)]), ct)).IsSuccess);
        var second = await Handler().HandleAsync(new PlaceOrder(Ana, [new("CABLE", 1, 150m)]), ct);
        Assert.Equal("Customer.CreditLimit", second.Error.Code);
    }

    // One fake implements both ports
    private sealed class InMemoryOrders : IOrderRepository, IUnitOfWork
    {
        private readonly List<Order> _pending = [];
        public List<Order> Saved { get; } = [];
        public Task<Order?> GetAsync(OrderId id, CancellationToken ct) => Task.FromResult(Saved.FirstOrDefault(o => o.Id == id));
        public Task<Money> GetOpenTotalAsync(CustomerId customerId, CancellationToken ct) =>
            Task.FromResult(Saved.Where(o => o.CustomerId == customerId && o.Status == OrderStatus.New)
                                 .Aggregate(Money.Zero(), (sum, o) => sum + o.Total));
        public void Add(Order order) => _pending.Add(order);
        public Task SaveChangesAsync(CancellationToken ct) { Saved.AddRange(_pending); _pending.Clear(); return Task.CompletedTask; }
    }
}
```

```console
$ cd clean
$ dotnet test --project tests/Orders.Application.Tests
...
Test run summary: Passed!
  total: 2
  failed: 0
  succeeded: 2
  skipped: 0
  duration: <any>
```

(`<InternalsVisibleTo>` is an MSBuild item that generates the assembly attribute. Between *production* projects it usually means a misplaced boundary.)

### With a mediator library

Mediator libraries provide the dispatcher, pipeline behaviors and notifications. The common choices in December 2026:

| Library | Version | License | How it dispatches | Notes |
|---|---|---|---|---|
| **MediatR** | 15.0.0 | Dual: RPL-1.5 or Lucky Penny commercial license (since 13.0) | Reflection + DI | The long-time default; the last Apache-2.0 version is 12.5.0 |
| **Mediator** (martinothamar) | 3.0.2 | MIT | **Source generator**: dispatch code generated at compile time | Near-zero overhead, Native AOT friendly, MediatR-like API |
| **Wolverine** | 6.67.1 | MIT | Runtime code generation, convention-based handlers | A full messaging framework: local and remote queues, outbox, sagas |

**MediatR licensing, verified.** In July 2025 MediatR (from 13.0) and AutoMapper (from 15.0) moved to Lucky Penny Software. The `LICENSE.md` in the MediatR 15.0.0 package offers the **Reciprocal Public License 1.5** (copyleft: you must publish the source of software that uses it) or the **Lucky Penny commercial license**, which has a free *Community* edition (under 5 million USD gross annual revenue, non-profits, education, non-production). Without a license key the library works but logs license messages. MediatR 12.5.0 and earlier stay Apache-2.0, without updates. Check luckypennysoftware.com before adopting or upgrading. MediatR code, not run here because production use needs a key:

```csharp
// MediatR 13+ (not run here)
builder.Services.AddMediatR(cfg =>
{
    cfg.LicenseKey = builder.Configuration["MediatR:LicenseKey"];
    cfg.RegisterServicesFromAssemblyContaining<PlaceOrder>();
    cfg.AddOpenBehavior(typeof(LoggingBehavior<,>));
});

public sealed record PlaceOrder(Guid CustomerId) : IRequest<Guid>;
public sealed class PlaceOrderHandler : IRequestHandler<PlaceOrder, Guid>
{
    public Task<Guid> Handle(PlaceOrder request, CancellationToken ct) => Task.FromResult(Guid.NewGuid());
}
public sealed class LoggingBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse> where TRequest : notnull
{
    // Since MediatR 13 the "next" delegate takes the cancellation token
    public Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken ct) => next(ct);
}
// usage: var id = await mediator.Send(new PlaceOrder(customerId), ct);
```

(Compiled against MediatR 15.0.0, not run.) The **Mediator** source generator has an almost identical API with `ValueTask`, `ICommand`/`IQuery` markers and handlers discovered at compile time; `AddMediator` registers the handlers, your own services (`OrderStore`) still need registrations:

```csharp
// file: cqrs/place-order-mediator.cs
#:package Mediator.SourceGenerator@3.0.2
#:package Mediator.Abstractions@3.0.2
#:package Microsoft.Extensions.DependencyInjection@11.0.0
using Mediator;
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddSingleton<OrderStore>();
services.AddMediator(options =>
{
    options.ServiceLifetime = ServiceLifetime.Scoped;
    options.PipelineBehaviors = [typeof(TimingBehavior<,>)];
});
using var provider = services.BuildServiceProvider();
using var scope = provider.CreateScope();
var mediator = scope.ServiceProvider.GetRequiredService<IMediator>();

var id = await mediator.Send(new PlaceOrder("ana", 30m));
Console.WriteLine($"placed order {id}");

public sealed record PlaceOrder(string Customer, decimal Total) : ICommand<int>;

public sealed class OrderStore { public Dictionary<int, decimal> Totals { get; } = []; }

public sealed class PlaceOrderHandler(OrderStore store) : ICommandHandler<PlaceOrder, int>
{
    public ValueTask<int> Handle(PlaceOrder command, CancellationToken ct)
    {
        var id = store.Totals.Count + 1;
        store.Totals[id] = command.Total;
        return ValueTask.FromResult(id);
    }
}

public sealed class TimingBehavior<TMessage, TResponse> : IPipelineBehavior<TMessage, TResponse> where TMessage : notnull, IMessage
{
    public async ValueTask<TResponse> Handle(TMessage message, MessageHandlerDelegate<TMessage, TResponse> next, CancellationToken ct)
    {
        Console.WriteLine($"  -> {typeof(TMessage).Name}");
        var response = await next(message, ct);
        Console.WriteLine($"  <- {typeof(TMessage).Name}: {response}");
        return response;
    }
}
```

```console
$ cd cqrs
$ dotnet run place-order-mediator.cs
  -> PlaceOrder
  <- PlaceOrder: 1
placed order 1
```

A trap found while writing this: the file was first called `mediator.cs`. A file-based app's assembly is named after the file, assembly names compare case-insensitively, and the runtime found the program itself when looking for `Mediator.dll`: *FileNotFoundException: Could not load file or assembly 'Mediator, Version=3.0.0.0'*. Never name an app like a package it references.

**Wolverine** finds handlers by convention (a `...Handler` class with a `Handle` method, no interfaces) and sends the same messages in-process or through RabbitMQ, Azure Service Bus or Kafka, with a built-in outbox. In 6.67.1 the runtime code compiler is a separate package, `WolverineFx.RuntimeCompilation`; without it startup fails with *"no IAssemblyGenerator (Roslyn) is registered"* unless code is pre-generated.

```csharp
// Wolverine 6.67.1 (packages WolverineFx, WolverineFx.RuntimeCompilation)
builder.Services.AddWolverine(ExtensionDiscovery.ManualOnly, options => options.UseRuntimeCompilation());
// ...
var total = await bus.InvokeAsync<decimal>(new PriceOrder(Quantity: 3, UnitPrice: 2.5m));   // 7.5

public sealed record PriceOrder(int Quantity, decimal UnitPrice);
public static class PriceOrderHandler        // found by convention: no interface, no registration
{
    public static decimal Handle(PriceOrder message) => message.Quantity * message.UnitPrice;
}
```

(This was run while writing the guide; the comment shows its output.)


### Do you need a mediator?

For: a uniform pipeline for every use case and handlers decoupled from the transport. Against: an extra indirection, missing handlers found at run time (except with the source generator), and for MediatR a license to manage. A reasonable default for new .NET 11 services: **inject handlers directly and use decorators**; add the **Mediator source generator** for a `Send` API; choose **Wolverine** when you also need messaging, outbox and sagas.

---

## 15. Modular monolith

A **modular monolith** is one deployable application made of **modules** with strict boundaries: each owns a business capability, its data and its rules, and talks to others only through a small public contract. You get the design benefits of microservices without network calls and distributed deployments, and a clean boundary makes later extraction easy. The rules: a public **contract** and a private implementation per module; **own data** (own `DbContext` and schema, no cross-module joins or foreign keys); communication through contract interfaces and **integration events**; boundaries **enforced** by project references, `internal` and tests.

### Project structure

```text
modular/
├── src/
│   ├── BuildingBlocks/               IIntegrationEvent, IEventBus (shared, tiny)
│   ├── Modules/
│   │   ├── Ordering/
│   │   │   ├── Ordering.Contracts/   IOrderingApi, OrderPaidIntegrationEvent      (public)
│   │   │   └── Ordering.Core/        Order, OrderingDbContext, OrderingApi         (internal)
│   │   └── Shipping/
│   │       └── Shipping.Core/        Shipment, ShippingDbContext, OrderPaidHandler (internal; its Contracts omitted here)
│   └── Host/                         Program.cs: composes the modules
```

`X.Contracts` may reference only `BuildingBlocks`; `X.Core` its own and **other modules' Contracts**; only the `Host` references every `Core`.

### Building blocks: the in-process event bus

```xml
<!-- file: modular/Directory.Build.props -->
<Project>
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>
</Project>
```

```xml
<!-- file: modular/src/BuildingBlocks/BuildingBlocks.csproj -->
<Project Sdk="Microsoft.NET.Sdk" />
```

```csharp
// file: modular/src/BuildingBlocks/EventBus.cs
using Microsoft.Extensions.DependencyInjection;

namespace BuildingBlocks;

// An integration event is part of a module's PUBLIC contract: other modules depend on its shape
public interface IIntegrationEvent;

public interface IIntegrationEventHandler<in TEvent> where TEvent : IIntegrationEvent
{
    Task HandleAsync(TEvent integrationEvent, CancellationToken ct);
}

public interface IEventBus
{
    Task PublishAsync<TEvent>(TEvent integrationEvent, CancellationToken ct = default) where TEvent : IIntegrationEvent;
}

// In-process and synchronous. A broker-based bus (RabbitMQ, Azure Service Bus) can replace it
// without changing any module, because modules only see IEventBus.
internal sealed class InProcessEventBus(IServiceScopeFactory scopes) : IEventBus
{
    public async Task PublishAsync<TEvent>(TEvent integrationEvent, CancellationToken ct) where TEvent : IIntegrationEvent
    {
        // A new scope per event: handlers get their own DbContext, like a real message consumer would
        await using var scope = scopes.CreateAsyncScope();
        foreach (var handler in scope.ServiceProvider.GetServices<IIntegrationEventHandler<TEvent>>())
            await handler.HandleAsync(integrationEvent, ct);
    }
}

public static class BuildingBlocksRegistration
{
    public static IServiceCollection AddInProcessEventBus(this IServiceCollection services) =>
        services.AddSingleton<IEventBus, InProcessEventBus>();
}
```

### The Ordering module

```xml
<!-- file: modular/src/Modules/Ordering/Ordering.Contracts/Ordering.Contracts.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <ProjectReference Include="..\..\..\BuildingBlocks\BuildingBlocks.csproj" />
  </ItemGroup>
</Project>
```

```csharp
// file: modular/src/Modules/Ordering/Ordering.Contracts/Contracts.cs
using BuildingBlocks;

namespace Ordering.Contracts;

// What other modules may ask Ordering
public interface IOrderingApi
{
    Task<Guid> PlaceOrderAsync(string customer, decimal total, CancellationToken ct = default);
    Task PayAsync(Guid orderId, CancellationToken ct = default);
    Task<string?> GetStatusAsync(Guid orderId, CancellationToken ct = default);
}

// What Ordering tells the world. Versioned like a public API: add fields, never rename or remove.
public sealed record OrderPaidIntegrationEvent(Guid OrderId, string Customer, decimal Amount) : IIntegrationEvent;
```

```xml
<!-- file: modular/src/Modules/Ordering/Ordering.Core/Ordering.Core.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <ProjectReference Include="..\Ordering.Contracts\Ordering.Contracts.csproj" />
  </ItemGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="11.0.0" />
  </ItemGroup>
</Project>
```

Everything in `Ordering.Core` is `internal` except the registration method, including the `DbContext`:

```csharp
// file: modular/src/Modules/Ordering/Ordering.Core/Ordering.cs
using BuildingBlocks;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Ordering.Contracts;

namespace Ordering.Core;

internal enum OrderStatus { New, Paid }

internal sealed class Order
{
    public Guid Id { get; private set; } = Guid.CreateVersion7();
    public string Customer { get; private set; } = "";
    public decimal Total { get; private set; }
    public OrderStatus Status { get; private set; }

    public static Order Place(string customer, decimal total) => new() { Customer = customer, Total = total };

    public void Pay()
    {
        if (Status != OrderStatus.New) throw new InvalidOperationException($"Order {Id} is already {Status}");
        Status = OrderStatus.Paid;
    }
}

internal sealed class OrderingDbContext(DbContextOptions<OrderingDbContext> options) : DbContext(options)
{
    public DbSet<Order> Orders => Set<Order>();
    // On SQL Server or PostgreSQL, give each module its own schema:
    // protected override void OnModelCreating(ModelBuilder b) => b.HasDefaultSchema("ordering");
}

internal sealed class OrderingApi(OrderingDbContext db, IEventBus bus) : IOrderingApi
{
    public async Task<Guid> PlaceOrderAsync(string customer, decimal total, CancellationToken ct)
    {
        var order = Order.Place(customer, total);
        db.Orders.Add(order);
        await db.SaveChangesAsync(ct);
        return order.Id;
    }

    public async Task PayAsync(Guid orderId, CancellationToken ct)
    {
        var order = await db.Orders.SingleAsync(o => o.Id == orderId, ct);
        order.Pay();
        await db.SaveChangesAsync(ct);
        // Published after the commit. In production: an outbox, so the event survives a crash (guide 09)
        await bus.PublishAsync(new OrderPaidIntegrationEvent(order.Id, order.Customer, order.Total), ct);
    }

    public async Task<string?> GetStatusAsync(Guid orderId, CancellationToken ct) =>
        (await db.Orders.AsNoTracking().SingleOrDefaultAsync(o => o.Id == orderId, ct))?.Status.ToString();
}

public static class OrderingModule
{
    public static IServiceCollection AddOrderingModule(this IServiceCollection services, string connectionString)
    {
        services.AddDbContext<OrderingDbContext>(o => o.UseSqlite(connectionString));
        services.AddScoped<IOrderingApi, OrderingApi>();
        return services;
    }

    public static async Task InitializeOrderingAsync(this IServiceProvider services)
    {
        await using var scope = services.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<OrderingDbContext>();
        await db.Database.EnsureDeletedAsync();
        await db.Database.EnsureCreatedAsync();
    }
}
```

### The Shipping module

```xml
<!-- file: modular/src/Modules/Shipping/Shipping.Core/Shipping.Core.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <!-- Another module's CONTRACTS only, never its Core -->
    <ProjectReference Include="..\..\Ordering\Ordering.Contracts\Ordering.Contracts.csproj" />
  </ItemGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="11.0.0" />
  </ItemGroup>
</Project>
```

```csharp
// file: modular/src/Modules/Shipping/Shipping.Core/Shipping.cs
using BuildingBlocks;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Ordering.Contracts;

namespace Shipping.Core;

internal sealed class Shipment
{
    public int Id { get; private set; }
    public Guid OrderId { get; private set; }          // a reference by id to another module: no foreign key
    public string Recipient { get; private set; } = "";
    public string Status { get; private set; } = "ReadyToShip";

    public static Shipment ForOrder(Guid orderId, string recipient) => new() { OrderId = orderId, Recipient = recipient };
}

internal sealed class ShippingDbContext(DbContextOptions<ShippingDbContext> options) : DbContext(options)
{
    public DbSet<Shipment> Shipments => Set<Shipment>();
}

// Reacts to another module's integration event
internal sealed class CreateShipmentWhenOrderPaid(ShippingDbContext db) : IIntegrationEventHandler<OrderPaidIntegrationEvent>
{
    public async Task HandleAsync(OrderPaidIntegrationEvent e, CancellationToken ct)
    {
        // Idempotent: a broker may deliver the same event twice
        if (await db.Shipments.AnyAsync(s => s.OrderId == e.OrderId, ct)) return;
        db.Shipments.Add(Shipment.ForOrder(e.OrderId, e.Customer));
        await db.SaveChangesAsync(ct);
        Console.WriteLine($"shipping: shipment for {e.Customer} is {await db.Shipments.CountAsync(ct)} in the queue");
    }
}

public static class ShippingModule
{
    public static IServiceCollection AddShippingModule(this IServiceCollection services, string connectionString)
    {
        services.AddDbContext<ShippingDbContext>(o => o.UseSqlite(connectionString));
        services.AddScoped<IIntegrationEventHandler<OrderPaidIntegrationEvent>, CreateShipmentWhenOrderPaid>();
        return services;
    }

    public static async Task InitializeShippingAsync(this IServiceProvider services)
    {
        await using var scope = services.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<ShippingDbContext>();
        await db.Database.EnsureDeletedAsync();
        await db.Database.EnsureCreatedAsync();
    }
}
```

### The host

The host composes the modules; here a console app, in real systems the ASP.NET Core app (modules also contribute `MapXxxEndpoints()`):

```xml
<!-- file: modular/src/Host/Host.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="..\Modules\Ordering\Ordering.Core\Ordering.Core.csproj" />
    <ProjectReference Include="..\Modules\Shipping\Shipping.Core\Shipping.Core.csproj" />
  </ItemGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.Extensions.DependencyInjection" Version="11.0.0" />
  </ItemGroup>
</Project>
```

```csharp
// file: modular/src/Host/Program.cs
using BuildingBlocks;
using Microsoft.Extensions.DependencyInjection;
using Ordering.Contracts;
using Ordering.Core;
using Shipping.Core;

var services = new ServiceCollection()
    .AddInProcessEventBus()
    .AddOrderingModule("Data Source=ordering.db")     // one database per module here;
    .AddShippingModule("Data Source=shipping.db")     // one schema per module in a shared database also works
    .BuildServiceProvider(new ServiceProviderOptions { ValidateScopes = true, ValidateOnBuild = true });

await services.InitializeOrderingAsync();
await services.InitializeShippingAsync();

await using (var scope = services.CreateAsyncScope())
{
    var ordering = scope.ServiceProvider.GetRequiredService<IOrderingApi>();
    var first = await ordering.PlaceOrderAsync("ana", 30m);
    var second = await ordering.PlaceOrderAsync("bob", 12m);
    await ordering.PayAsync(first);
    Console.WriteLine($"order 1: {await ordering.GetStatusAsync(first)}, order 2: {await ordering.GetStatusAsync(second)}");
}
```

```console
$ cd modular/src/Host
$ dotnet run
shipping: shipment for ana is 1 in the queue
order 1: Paid, order 2: New
```

Only the paid order produced a shipment; Ordering does not know Shipping exists.

### Two walls: project references and `internal`

Suppose someone adds the forbidden reference to "quickly" read Ordering's table:

```csharp
// file: modular/src/Modules/Shipping/Shipping.Core/Shortcut.cs
namespace Shipping.Core;

internal sealed class Shortcut(Ordering.Core.OrderingDbContext orderingDb)
{
    public int CountOrders() => orderingDb.Orders.Count();
}
```

```console
$ cd modular/src/Modules/Shipping/Shipping.Core
$ dotnet add reference ../../Ordering/Ordering.Core/Ordering.Core.csproj
Reference `..\..\Ordering\Ordering.Core\Ordering.Core.csproj` added to the project.
$ dotnet build 2>&1 | grep -o 'error CS[0-9]*: .*' | sed 's/ \[.*//' | sort -u
error CS0122: 'OrderingDbContext' is inaccessible due to its protection level
$ rm Shortcut.cs
$ dotnet remove reference ../../Ordering/Ordering.Core/Ordering.Core.csproj
Project reference `../../Ordering/Ordering.Core/Ordering.Core.csproj` removed.
```

The second wall held: the project reference alone gives no access to `internal` types. Keep module internals `internal` *even when* project references already separate them, and catch the forbidden reference itself with a project-file test ([section 16](#16-architecture-tests-with-netarchtest-and-archunitnet)).

### `InternalsVisibleTo`: who may see inside

Module tests need the internals:

```xml
<ItemGroup>
  <InternalsVisibleTo Include="Ordering.Core.Tests" />
  <!-- also needed if you mock internal interfaces with Moq or NSubstitute: -->
  <InternalsVisibleTo Include="DynamicProxyGenAssembly2" />
</ItemGroup>
```

Grant it to **test projects only**; from `Ordering.Core` to `Shipping.Core` it would silently undo the boundary.

### Modular monolith checklist

| Concern | Rule of thumb |
|---|---|
| Synchronous queries between modules | Through the other module's `Contracts` interface, never its `DbContext` |
| Changes in another module | Publish an integration event; the other module reacts in its own transaction |
| Consistency | Eventual between modules; strong inside one module's aggregate |
| Data | One `DbContext` per module; separate schemas or databases; no cross-module joins or foreign keys |
| Shared code | A tiny `BuildingBlocks` (event bus, `Result`); never shared domain entities |
| Reporting across modules | A read model fed by integration events, or a reporting database; not joins across schemas |
| Reliability of events | Transactional outbox per module ([guide 09](09-distributed-systems-and-aspire.md)) |
| Extraction to a service later | Replace the in-process bus with a broker and the contract interface with an HTTP or gRPC client |

---

## 16. Architecture tests with NetArchTest and ArchUnitNET

**Architecture tests** enforce what project references cannot: naming, visibility, "the Api never touches the `DbContext`". They are unit tests that inspect your compiled assemblies (Java's ArchUnit idea). Two free libraries:

| Library | Version | License | Style | How it finds dependencies |
|---|---|---|---|---|
| **NetArchTest.Rules** | 1.3.2 | MIT | Fluent `Types.InAssembly(...).That()...Should()...GetResult()`; you assert on the result | Reads the IL with Mono.Cecil, including method bodies |
| **ArchUnitNET** (TngTech) | 0.13.5 | Apache-2.0 | A port of Java's ArchUnit: `Types().That()...Should()...Check(architecture)`; integrations for xUnit v3, NUnit, MSTest | Builds a model of the architecture with Mono.Cecil |

NetArchTest is smaller and its last release (1.3.2) is from May 2021; ArchUnitNET is actively developed and richer (layers, slices, cycles).

```xml
<!-- file: clean/tests/Orders.ArchitectureTests/Orders.ArchitectureTests.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="xunit.v3" Version="4.0.4" />
    <PackageReference Include="NetArchTest.Rules" Version="1.3.2" />
    <PackageReference Include="TngTech.ArchUnitNET.xUnitV3" Version="0.13.5" />
  </ItemGroup>
  <ItemGroup>
    <!-- The Api references everything else, so this gives the tests every assembly -->
    <ProjectReference Include="..\..\src\Orders.Api\Orders.Api.csproj" />
  </ItemGroup>
  <ItemGroup>
    <Using Include="Xunit" />
  </ItemGroup>
</Project>
```

```csharp
// file: clean/tests/Orders.ArchitectureTests/Assemblies.cs
using System.Reflection;

namespace Orders.ArchitectureTests;

// One place that names the assemblies, through a type known to live in each
internal static class Assemblies
{
    public static readonly Assembly Domain = typeof(Domain.Orders.Order).Assembly;
    public static readonly Assembly Application = typeof(Application.Abstractions.IUnitOfWork).Assembly;
    public static readonly Assembly Infrastructure = typeof(Infrastructure.DependencyInjection).Assembly;
    public static readonly Assembly Api = typeof(Api.ErrorMapping).Assembly;
}
```

### Layer rules with NetArchTest

```csharp
// file: clean/tests/Orders.ArchitectureTests/LayerTests.cs
using NetArchTest.Rules;

namespace Orders.ArchitectureTests;

public class LayerTests
{
    [Fact]
    public void Domain_depends_on_nothing_else() =>
        AssertRule(Types.InAssembly(Assemblies.Domain)
            .ShouldNot().HaveDependencyOnAny("Orders.Application", "Orders.Infrastructure", "Orders.Api",
                                             "Microsoft.EntityFrameworkCore", "Microsoft.AspNetCore")
            .GetResult(), "the domain is pure");

    [Fact]
    public void Application_does_not_know_infrastructure_or_the_web() =>
        AssertRule(Types.InAssembly(Assemblies.Application)
            .ShouldNot().HaveDependencyOnAny("Orders.Infrastructure", "Orders.Api",
                                             "Microsoft.EntityFrameworkCore", "Microsoft.AspNetCore")
            .GetResult(), "the application layer only knows ports");

    [Fact]
    public void Api_does_not_use_persistence_directly() =>
        AssertRule(Types.InAssembly(Assemblies.Api)
            .ShouldNot().HaveDependencyOn("Orders.Infrastructure.Persistence")
            .GetResult(), "the Api goes through commands and queries");

    // NetArchTest.Rules.TestResult, spelled out: xUnit v3 also has a type called TestResult
    private static void AssertRule(NetArchTest.Rules.TestResult result, string rule) =>
        Assert.True(result.IsSuccessful, $"Rule broken: {rule}. Failing types: {string.Join(", ", result.FailingTypeNames ?? [])}");
}
```

### Conventions with ArchUnitNET

ArchUnitNET loads the assemblies once into an `Architecture` (keep it `static`); `Check` (package `ArchUnitNET.xUnitV3`) fails the test listing every violating type.

```csharp
// file: clean/tests/Orders.ArchitectureTests/ConventionTests.cs
using ArchUnitNET.Domain;
using ArchUnitNET.Fluent;
using ArchUnitNET.Loader;
using ArchUnitNET.xUnitV3;
using Orders.Application.Abstractions;
using static ArchUnitNET.Fluent.ArchRuleDefinition;

namespace Orders.ArchitectureTests;

public class ConventionTests
{
    private static readonly Architecture Architecture = new ArchLoader()
        .LoadAssemblies(Assemblies.Domain, Assemblies.Application, Assemblies.Infrastructure, Assemblies.Api)
        .Build();

    private static readonly IObjectProvider<IType> DomainLayer =
        Types().That().ResideInAssembly(Assemblies.Domain).As("Domain layer");
    private static readonly IObjectProvider<IType> ApplicationLayer =
        Types().That().ResideInAssembly(Assemblies.Application).As("Application layer");
    private static readonly IObjectProvider<IType> InfrastructureLayer =
        Types().That().ResideInAssembly(Assemblies.Infrastructure).As("Infrastructure layer");

    [Fact]
    public void Inner_layers_do_not_depend_on_outer_layers()
    {
        Types().That().Are(DomainLayer).Should().NotDependOnAny(ApplicationLayer).Check(Architecture);
        Types().That().Are(ApplicationLayer).Should().NotDependOnAny(InfrastructureLayer).Check(Architecture);
    }

    [Fact]
    public void Api_uses_only_the_infrastructure_entry_point() =>
        Types().That().ResideInAssembly(Assemblies.Api)
            .Should().NotDependOnAny(Types().That().Are(InfrastructureLayer).And().DoNotHaveName("DependencyInjection"))
            .Check(Architecture);

    [Fact]
    public void Command_handlers_are_internal_sealed_and_named_Handler() =>
        Classes().That().ImplementInterface(typeof(ICommandHandler<,>))
            .And().DoNotHaveNameContaining("Decorator")
            .Should().HaveNameEndingWith("Handler")
            .AndShould().BeSealed()
            .AndShould().NotBePublic()
            .Check(Architecture);

    [Fact]
    public void Query_handlers_live_in_infrastructure() =>
        Classes().That().ImplementInterface(typeof(IQueryHandler<,>))
            .Should().ResideInAssembly(Assemblies.Infrastructure)
            .Check(Architecture);

    [Fact]
    public void Interfaces_start_with_I() =>
        Interfaces().That().ResideInAssembly(Assemblies.Domain, Assemblies.Application)
            .Should().HaveNameStartingWith("I")
            .Check(Architecture);
}
```

### Project reference rules

The compiled assembly only references the projects whose types are actually used, so a forbidden `<ProjectReference>` that nobody uses *yet* is invisible to both libraries. A plain test over the project files closes that gap:

```csharp
// file: clean/tests/Orders.ArchitectureTests/ProjectReferenceTests.cs
using System.Xml.Linq;

namespace Orders.ArchitectureTests;

public class ProjectReferenceTests
{
    // The whole dependency diagram of the solution, as data
    private static readonly Dictionary<string, string[]> Allowed = new()
    {
        ["Orders.Domain"] = [],
        ["Orders.Application"] = ["Orders.Domain"],
        ["Orders.Infrastructure"] = ["Orders.Application"],
        ["Orders.Api"] = ["Orders.Application", "Orders.Infrastructure"],
    };

    public static TheoryData<string> Projects => [.. Allowed.Keys];

    [Theory]
    [MemberData(nameof(Projects))]
    public void Project_references_follow_the_dependency_rule(string project)
    {
        var csproj = Path.Combine(FindSolutionRoot(), "src", project, $"{project}.csproj");
        var references = XDocument.Load(csproj).Descendants("ProjectReference")
            // Project files use Windows separators; on Linux and macOS '\' is not a path separator
            .Select(r => Path.GetFileNameWithoutExtension(r.Attribute("Include")!.Value.Replace('\\', '/')))
            .Order()
            .ToArray();
        Assert.Equal(Allowed[project].Order(), references);
    }

    private static string FindSolutionRoot()
    {
        var dir = new DirectoryInfo(AppContext.BaseDirectory);
        while (dir is not null && !File.Exists(Path.Combine(dir.FullName, "Orders.slnx")))
            dir = dir.Parent;
        return dir?.FullName ?? throw new InvalidOperationException("Orders.slnx not found");
    }
}
```

The `Replace` exists because the first version failed on Linux with *Actual: "..\\Orders.Domain\\Orders.Domain"*: `.csproj` files use backslashes, which `Path` APIs on Linux treat as ordinary characters.

### Proving that the rules bite

A rule that never fails proves nothing. Add a "quick" shortcut in the Api that resets the database through the `DbContext` directly:

```csharp
// file: clean/src/Orders.Api/DebugTools.cs
using Orders.Infrastructure.Persistence;

namespace Orders.Api;

public static class DebugTools
{
    public static void RecreateDatabase(IServiceProvider services)
    {
        var db = services.GetRequiredService<OrdersDbContext>();
        db.Database.EnsureDeleted();
        db.Database.EnsureCreated();
    }
}
```

```console
$ cd clean
$ dotnet test --project tests/Orders.ArchitectureTests 2>&1 | grep -E '^failed|Rule broken|^  total|^  failed:'
failed Orders.ArchitectureTests.LayerTests.Api_does_not_use_persistence_directly (<any>)
  Rule broken: the Api goes through commands and queries. Failing types: Orders.Api.DebugTools
failed Orders.ArchitectureTests.ConventionTests.Api_uses_only_the_infrastructure_entry_point (<any>)
  total: 12
  failed: 2
$ rm src/Orders.Api/DebugTools.cs
```

Both libraries caught it: NetArchTest through the namespace rule, ArchUnitNET through the assembly rule that allows only the `DependencyInjection` entry point. (While writing this guide, ArchUnitNET 0.13.5 did *not* flag the same code when it sat in the top-level statements of `Program.cs`, while NetArchTest did. Libraries differ in what they inspect, so prove each rule with a deliberate violation before relying on it.)

With the shortcut removed, the whole solution passes. Thanks to `global.json`, `dotnet test` on the solution runs all three test projects (in parallel, so only the summary is shown):

```console
$ cd clean
$ dotnet test Orders.slnx 2>&1 | grep -E '^Test run summary|^  (total|failed|succeeded):'
Test run summary: Passed!
  total: 24
  failed: 0
  succeeded: 24
```

### Good architecture rules to start with

| Rule | Tool |
|---|---|
| Domain has no dependency on Application, Infrastructure, EF Core, ASP.NET Core | NetArchTest or ArchUnitNET (and project references) |
| Application has no dependency on Infrastructure or EF Core | Same |
| The Api does not use `DbContext` or repositories directly | NetArchTest `HaveDependencyOn` |
| Handlers are `internal sealed` and named `...Handler` | ArchUnitNET |
| Query handlers live in Infrastructure; command handlers in Application | ArchUnitNET `ResideInAssembly` |
| Modules reference only other modules' `Contracts` | Project-file test, plus `HaveDependencyOn("Ordering.Core")` checks |
| No cycles between namespaces or feature folders | ArchUnitNET slices: `Slices().Matching("Orders.Application.(*)").Should().BeFreeOfCycles()` |
| No `DateTime.Now`, `Console.WriteLine` or `Task.Result` in production code | `BannedApiAnalyzers` (a compile-time analyzer), not an architecture test |

They run in milliseconds, so run them in every CI build: they are *executable* architecture documentation.

---

## 17. Error handling strategy

An error strategy decides, for the whole code base, how each layer reports failures, where they are translated, what clients see and what is logged:

| Layer | Expected failures (business outcomes) | Unexpected failures (bugs, infrastructure) |
|---|---|---|
| Domain | Return `Result` with a typed `Error` (`Validation`, `NotFound`, `Conflict`) | Throw (`ArgumentException`, `InvalidOperationException`) for programming errors |
| Application | Pass `Result`s through; add use-case errors (not found, credit limit) | Let exceptions propagate; do not catch and re-wrap |
| Infrastructure | Translate known technical exceptions into domain terms *only* when the domain cares (`DbUpdateConcurrencyException` → `Conflict`) | Let the rest propagate; resilience policies retry transient faults |
| Api (edge) | Map `Error` → HTTP status + `ProblemDetails` in **one** place | A global `IExceptionHandler` logs once and returns a generic 500 `ProblemDetails` |

Rules: **translate at the edge, once** (`ErrorMapping.ToHttpResult` in [section 14](#14-cqrs-with-and-without-a-mediator) is the only code that knows status codes); **log once**, where the error is handled, not catch-log-rethrow in every layer; **never leak internals** (stack traces, SQL) to clients, give them a `traceId`; **error codes are a contract** (`"code": "Order.InvalidTransition"`), messages may change.

### A global exception handler

`IExceptionHandler` (ASP.NET Core 8+, [guide 07](07-aspnet-core.md)) handles unexpected exceptions. Several can be registered: each returns `false` for exceptions it does not own (for example a handler that maps a concurrency exception to 409), and the last one catches the rest. Two endpoints: a business error returned as a value, and a bug:

```csharp
// file: errors/errors.cs
#:sdk Microsoft.NET.Sdk.Web
#:property PublishAot=false
using Microsoft.AspNetCore.Diagnostics;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders().AddSimpleConsole(o => o.SingleLine = true);
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<LastResortExceptionHandler>();   // register specific handlers before it
var app = builder.Build();
app.UseExceptionHandler();

// 1. Expected business failure: a value, not an exception
app.MapPost("/orders/{id:int}/ship", (int id) => id == 1
    ? Results.NoContent()
    : Results.Problem(statusCode: 409, title: "Conflict", detail: $"Order {id} is not paid",
        extensions: new Dictionary<string, object?> { ["code"] = "Order.InvalidTransition" }));

// 2. A bug
app.MapGet("/orders/{id:int}", (int id) => { int[] ids = [1, 2]; return ids[id]; });

app.Run("http://127.0.0.1:51202");

public sealed class LastResortExceptionHandler(IProblemDetailsService problems, ILogger<LastResortExceptionHandler> log) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext http, Exception exception, CancellationToken ct)
    {
        log.LogError(exception, "Unhandled exception for {Path}", http.Request.Path);   // logged once, here
        http.Response.StatusCode = StatusCodes.Status500InternalServerError;
        return await problems.TryWriteAsync(new()
        {
            HttpContext = http,
            Exception = exception,
            ProblemDetails = { Title = "An unexpected error occurred" }   // no exception message to the client
        });
    }
}
```

```console
$ cd errors
$ dotnet run errors.cs > server.log 2>&1 &
$ curl -s -w '\n%{http_code}\n' -X POST http://127.0.0.1:51202/orders/2/ship
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.10","title":"Conflict","status":409,"detail":"Order 2 is not paid","code":"Order.InvalidTransition","traceId":"<any>"}
409
$ curl -s -w '\n%{http_code}\n' http://127.0.0.1:51202/orders/5
{"type":"https://tools.ietf.org/html/rfc9110#section-15.6.1","title":"An unexpected error occurred","status":500,"traceId":"<any>"}
500
$ grep -c 'IndexOutOfRangeException' server.log
1
```

Clients see the same `ProblemDetails` shape; only the bug was logged with its stack trace, once, and its message stayed on the server. Do not catch `OperationCanceledException` from a cancelled request, nor `Exception` in business code; use exception filters (`catch (HttpRequestException ex) when (ex.StatusCode == HttpStatusCode.NotFound)`) to catch narrowly.

### Choosing a status code

| Error kind | HTTP status | Example |
|---|---|---|
| Validation | 400, `ValidationProblemDetails` with `errors` per field | Quantity out of range |
| Not found | 404 | Order does not exist |
| Conflict with current state | 409 Conflict | Order already shipped; optimistic concurrency |
| Business rule rejected a valid request | 422 Unprocessable Content (or 409; pick one convention and keep it) | Credit limit reached |
| Transient infrastructure failure | 503 Service Unavailable, maybe with `Retry-After` | Database failover |
| Bug | 500 | Null reference |

---

## 18. Validation layering

"Validation" means three different things; give each its own layer:

| Layer | What it checks | Tool | Example |
|---|---|---|---|
| **1. Input shape** (Api) | The request is well-formed: required fields, lengths, ranges, formats | DataAnnotations with the built-in minimal API validation (.NET 10+), or FluentValidation | `quantity` is between 1 and 100; `sku` is at most 20 characters |
| **2. Use case** (Application) | Rules that need context or I/O: the customer exists, the SKU is in the catalog, the delivery date is a working day | FluentValidation (async rules, injected services) or code in the handler | `customerId` refers to an active customer |
| **3. Invariants** (Domain) | Rules that must *always* hold for the model, whoever calls it | Value object factories and aggregate methods | An order has at most 10 lines; paid orders cannot change |

Layer 3 is mandatory (a batch job or consumer may skip layers 1 and 2); layers 1 and 2 give early, field-level messages. Some duplication between 1 and 3 is normal; share the constant. Since .NET 10, minimal APIs validate DataAnnotations (nested objects and collections too) after `builder.Services.AddValidation()`, using a source generator. **FluentValidation** (12.2.0, Apache-2.0) handles rules with services and cross-field logic; its `FluentValidation.AspNetCore` auto-integration package is deprecated ("Legacy" on nuget.org), so call validators explicitly, here from an endpoint filter. All three layers:

```csharp
// file: validation/validation.cs
#:sdk Microsoft.NET.Sdk.Web
#:package FluentValidation@12.2.0
#:package FluentValidation.DependencyInjectionExtensions@12.2.0
#:property PublishAot=false
using System.ComponentModel.DataAnnotations;
using FluentValidation;

var builder = WebApplication.CreateBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddValidation();                                          // layer 1
builder.Services.AddValidatorsFromAssemblyContaining<PlaceOrderValidator>(); // layer 2
builder.Services.AddSingleton<ICustomerDirectory, CustomerDirectory>();
var app = builder.Build();

app.MapPost("/orders", (CreateOrderRequest request) =>
{
    // layer 3: the domain has the final word
    var lines = request.Items.Select(i => OrderLine.Create(i.Sku, i.Quantity)).ToList();
    return lines.Count > OrderLine.MaxLines
        ? Results.Problem(statusCode: 422, title: "Too many lines", detail: $"An order has at most {OrderLine.MaxLines} lines")
        : Results.Ok(new { lines = lines.Count });
})
.AddEndpointFilter<ValidationFilter<CreateOrderRequest>>();

app.Run("http://127.0.0.1:51203");

// ---- Layer 1: shape, declared on the DTO ----
public sealed record CreateOrderRequest(
    [property: Required] string CustomerId,
    [property: MinLength(1)] List<OrderItemRequest> Items);

public sealed record OrderItemRequest(
    [property: Required, StringLength(20)] string Sku,
    [property: Range(1, OrderLine.MaxQuantity)] int Quantity);

// ---- Layer 2: use-case rules that need services ----
public interface ICustomerDirectory { Task<bool> IsActiveAsync(string customerId, CancellationToken ct); }
public sealed class CustomerDirectory : ICustomerDirectory
{
    public Task<bool> IsActiveAsync(string customerId, CancellationToken ct) => Task.FromResult(customerId is "ana" or "bob");
}

public sealed class PlaceOrderValidator : AbstractValidator<CreateOrderRequest>
{
    public PlaceOrderValidator(ICustomerDirectory customers)
    {
        RuleFor(r => r.CustomerId)
            .MustAsync(customers.IsActiveAsync).WithErrorCode("Customer.Inactive").WithMessage("Unknown or inactive customer");
        RuleFor(r => r.Items)
            .Must(items => items.Select(i => i.Sku.ToUpperInvariant()).Distinct().Count() == items.Count)
            .WithMessage("Each SKU may appear only once");
    }
}

public sealed class ValidationFilter<T>(IValidator<T> validator) : IEndpointFilter
{
    public async ValueTask<object?> InvokeAsync(EndpointFilterInvocationContext context, EndpointFilterDelegate next)
    {
        var argument = context.Arguments.OfType<T>().Single();
        var result = await validator.ValidateAsync(argument, context.HttpContext.RequestAborted);
        return result.IsValid ? await next(context) : Results.ValidationProblem(result.ToDictionary());
    }
}

// ---- Layer 3: domain invariants ----
public sealed record OrderLine(string Sku, int Quantity)
{
    public const int MaxQuantity = 100, MaxLines = 3;
    public static OrderLine Create(string sku, int quantity)
    {
        ArgumentOutOfRangeException.ThrowIfLessThan(quantity, 1);           // a bug if we get here: layer 1 checks it
        ArgumentOutOfRangeException.ThrowIfGreaterThan(quantity, MaxQuantity);
        return new OrderLine(sku.ToUpperInvariant(), quantity);
    }
}
```

```console
$ cd validation
$ dotnet run validation.cs &
$ curl -s -X POST http://127.0.0.1:51203/orders -H 'Content-Type: application/json' -d '{"customerId":"ana","items":[{"sku":"BOOK","quantity":2}]}'
{"lines":1}
$ curl -s -X POST http://127.0.0.1:51203/orders -H 'Content-Type: application/json' -d '{"customerId":"ana","items":[{"sku":"","quantity":500}]}'
{"title":"One or more validation errors occurred.","status":400,"errors":{"Items[0].Sku":["The Sku field is required."],"Items[0].Quantity":["The field Quantity must be between 1 and 100."]}}
$ curl -s -X POST http://127.0.0.1:51203/orders -H 'Content-Type: application/json' -d '{"customerId":"zoe","items":[{"sku":"BOOK","quantity":1},{"sku":"book","quantity":1}]}'
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.1","title":"One or more validation errors occurred.","status":400,"errors":{"CustomerId":["Unknown or inactive customer"],"Items":["Each SKU may appear only once"]}}
$ curl -s -X POST http://127.0.0.1:51203/orders -H 'Content-Type: application/json' -d '{"customerId":"ana","items":[{"sku":"A","quantity":1},{"sku":"B","quantity":1},{"sku":"C","quantity":1},{"sku":"D","quantity":1}]}'
{"type":"https://tools.ietf.org/html/rfc4918#section-11.2","title":"Too many lines","status":422,"detail":"An order has at most 3 lines"}
```

Each request was stopped by a different layer. The built-in validation runs *before* endpoint filters, and its response has no `type` field while `Results.ValidationProblem` adds one; test both if clients depend on the shape. Do not validate in `SaveChanges`, do not reference FluentValidation from the domain, and keep database constraints as the last safety net, not the source of user messages.

---

## 19. Mapping between layers

Layers copy data between shapes (request → command, domain → DTO). Three ways to write it:

| Approach | How | Pros | Cons |
|---|---|---|---|
| **Manual** | Extension methods or constructors: `order.ToResponse()` | Explicit, debuggable, compile-time safe, fastest; no dependency | Boilerplate for large DTOs |
| **Source generator: Mapperly** | `[Mapper] partial class` with `partial` methods; code generated at compile time | Generated code you can read; compile-time warnings for unmapped members; AOT friendly; Apache-2.0 | Configuration through attributes |
| **Runtime: Mapster, AutoMapper** | Conventions and reflection or expression compilation at run time | Little code for large, similar models | Errors appear at run time (or in a configuration test); harder to debug; AutoMapper needs a license |

### Mapperly versus Mapster, with a deliberate mistake

The response DTO below calls the field `Customer`, while the domain class calls it `CustomerName`. Watch what each mapper does with the mismatch. First, Mapperly without any configuration:

```csharp
// file: mapping/mappers.cs
#:package Riok.Mapperly@4.3.1
using Riok.Mapperly.Abstractions;

Console.WriteLine(OrderMapper.ToResponse(new Order { Id = 7, CustomerName = "ana", InternalNotes = "VIP" }));

public sealed class Order { public int Id { get; set; } public string CustomerName { get; set; } = ""; public string InternalNotes { get; set; } = ""; }
public sealed record OrderResponse(int Id, string? Customer);

[Mapper]
public static partial class OrderMapper
{
    public static partial OrderResponse ToResponse(Order order);
}
```

```console
$ cd mapping
$ dotnet run mappers.cs
<any>/mappers.cs(13,5): error RMG013: OrderResponse has no accessible constructor with mappable arguments
<any>/mappers.cs(13,5): warning RMG012: The member Customer on the mapping target type OrderResponse was not found on the mapping source type Order
<any>/mappers.cs(13,5): warning RMG020: The member CustomerName on the mapping source type Order is not mapped to any member on the mapping target type OrderResponse
<any>/mappers.cs(13,5): warning RMG020: The member InternalNotes on the mapping source type Order is not mapped to any member on the mapping target type OrderResponse
<any>/OrderMapper.g.cs(8,26): error CS7036: There is no argument given that corresponds to the required parameter 'Id' of 'OrderResponse.OrderResponse(int, string?)'

The build failed. Fix the build errors and run again.
```

Mapperly refused to build: `Customer` is a constructor parameter of the positional record and nothing maps to it (RMG013), and the unused source members are reported (RMG020), which is how you notice `InternalNotes` would be dropped. The CS7036 error comes from the half-generated file. The fix is explicit configuration, which also documents the omission; this version also compares the manual mapper and Mapster:

```csharp
// file: mapping/mappers.cs
#:package Riok.Mapperly@4.3.1
#:package Mapster@10.0.14
#:property PublishAot=false
using Mapster;
using Riok.Mapperly.Abstractions;

var order = new Order
{
    Id = 7, CustomerName = "ana", Status = OrderStatus.Paid, InternalNotes = "VIP, call before delivery",
    Lines = [new OrderLine { Sku = "BOOK", Quantity = 2, UnitPrice = 15m }],
};

Console.WriteLine("manual:   " + order.ToResponse());
Console.WriteLine("mapperly: " + OrderMapper.ToResponse(order));
Console.WriteLine("mapster:  " + order.Adapt<OrderResponse>());

public enum OrderStatus { New, Paid }
public sealed class OrderLine { public string Sku { get; set; } = ""; public int Quantity { get; set; } public decimal UnitPrice { get; set; } }
public sealed class Order
{
    public int Id { get; set; }
    public string CustomerName { get; set; } = "";
    public OrderStatus Status { get; set; }
    public List<OrderLine> Lines { get; set; } = [];
    public string InternalNotes { get; set; } = "";
    public decimal Total => Lines.Sum(l => l.Quantity * l.UnitPrice);
}

public sealed record OrderLineResponse(string Sku, int Quantity, decimal UnitPrice);
public sealed record OrderResponse(int Id, string? Customer, string Status, decimal Total, IReadOnlyList<OrderLineResponse> Lines)
{
    public override string ToString() => $"#{Id} {Customer ?? "(null)"} {Status} {Total} lines={Lines.Count} ({Lines.GetType().Name})";
}

public static class OrderMappings
{
    public static OrderResponse ToResponse(this Order o) => new(o.Id, o.CustomerName, o.Status.ToString(), o.Total,
        [.. o.Lines.Select(l => new OrderLineResponse(l.Sku, l.Quantity, l.UnitPrice))]);
}

[Riok.Mapperly.Abstractions.Mapper]
public static partial class OrderMapper
{
    [MapProperty(nameof(Order.CustomerName), nameof(OrderResponse.Customer))]
    [MapperIgnoreSource(nameof(Order.InternalNotes))]
    public static partial OrderResponse ToResponse(Order order);
}
```

```console
$ cd mapping
$ dotnet run mappers.cs
manual:   #7 ana Paid 30 lines=1 (<>z__ReadOnlyList`1)
mapperly: #7 ana Paid 30 lines=1 (OrderLineResponse[])
mapster:  #7 (null) Paid 30 lines=1 (List`1)
```

**Mapster**, unconfigured, silently returned `Customer = null` at run time: the core trade-off of runtime mappers. Configure it (`TypeAdapterConfig<Order, OrderResponse>.NewConfig().Map(d => d.Customer, s => s.CustomerName)`) and add a test calling `TypeAdapterConfig.GlobalSettings.Compile()`. Note also the three different concrete types for `IReadOnlyList<T>`: a compiler-synthesized wrapper from the collection expression, an array, a `List<T>`; code that casts back to `List<T>` would break.

### AutoMapper licensing, verified

From **version 15.0** (July 2025) **AutoMapper** is published by Lucky Penny Software under the same dual license as MediatR: the `LICENSE.md` in the 17.0.0 package names the **RPL 1.5** or the **Lucky Penny commercial license** (free Community edition under 5 million USD revenue, non-profits, education, non-production). **14.0.0** is the last MIT version. New projects can use the free alternatives above.

Guidelines: map at the boundary in the outer layer (the domain never sees DTOs); never auto-map commands onto entities (aggregates are created through factories that enforce invariants); project in the database for reads (`Select(...)`, Mapperly `IQueryable` projections, Mapster `ProjectToType<T>()`); keep DTOs dumb.

---

## 20. Anti-patterns

| Anti-pattern | Symptom | Better |
|---|---|---|
| **Anemic domain model** | Entities with public setters; rules in services, so `order.Status = "Paid"` elsewhere compiles and skips every rule | Behavior on the aggregate ([section 12](#12-ddd-tactical-patterns-on-the-orders-service)) when there are real rules |
| **Service locator** | `IServiceProvider` or a static `ServiceLocator.Get<T>()` inside business classes | Constructor injection; factories only in composition code |
| **God class** | `OrderManager` with 3,000 lines and 25 constructor dependencies; every change touches it | Split by use case (command handlers) or by responsibility; many dependencies = many reasons to change |
| **Generic repository over EF Core** | `IRepository<T>` with `GetAll()`, `Find(Expression)`, `Update(T)` wrapping `DbSet<T>` | EF Core's `DbContext` is already a unit of work and `DbSet<T>` a repository. Use specific aggregate repositories, or the `DbContext` directly in query handlers |
| **Interface for everything** | `IOrderValidator`, `IOrderMapper`, `IOrderHelper`, each with one implementation and no test double | Interfaces at boundaries (ports) and where you need substitution. A concrete class is fine elsewhere |
| **Entities as API contracts** | `app.MapGet("/orders", (Db db) => db.Orders)` returns EF entities | Separate DTOs: the API contract must not change when the database does, and lazy-loaded navigation properties serialize the database |
| **Distributed monolith** | Microservices that must be deployed together and call each other synchronously in chains | A modular monolith first ([section 15](#15-modular-monolith)); split only along proven boundaries |
| **Architecture astronautics** | Four projects, a mediator, specifications and AutoMapper for a 5-endpoint CRUD app | Start with vertical slices or one project; add structure when complexity appears |

### Service locator: why it hurts

A service locator hides dependencies, so the container cannot validate them at startup:

```csharp
// file: antipatterns/locator.cs
#:package Microsoft.Extensions.DependencyInjection@11.0.0
using Microsoft.Extensions.DependencyInjection;

// In both setups the developer forgot to register IPaymentGateway.

// 1. The locator version: the provider validates and builds fine, the bug waits for the first call
var withLocator = new ServiceCollection().AddTransient<CheckoutWithLocator>();
using (var sp = withLocator.BuildServiceProvider(new ServiceProviderOptions { ValidateOnBuild = true }))
{
    Console.WriteLine("locator: provider built");
    try { sp.GetRequiredService<CheckoutWithLocator>().Pay(10m); }
    catch (InvalidOperationException ex) { Console.WriteLine($"locator: at run time: {ex.Message}"); }
}

// 2. Constructor injection: ValidateOnBuild (on by default in Development) catches it at startup
var withInjection = new ServiceCollection().AddTransient<CheckoutWithInjection>();
try { withInjection.BuildServiceProvider(new ServiceProviderOptions { ValidateOnBuild = true }); }
catch (AggregateException ex) { Console.WriteLine($"injection: at startup: {ex.InnerExceptions[0].Message}"); }

public interface IPaymentGateway { void Charge(decimal amount); }

public sealed class CheckoutWithLocator(IServiceProvider services)   // looks dependency-free
{
    public void Pay(decimal amount) => services.GetRequiredService<IPaymentGateway>().Charge(amount);
}

public sealed class CheckoutWithInjection(IPaymentGateway gateway)  // honest about what it needs
{
    public void Pay(decimal amount) => gateway.Charge(amount);
}
```

```console
$ cd antipatterns
$ dotnet run locator.cs
locator: provider built
locator: at run time: No service for type 'IPaymentGateway' has been registered.
injection: at startup: Error while validating the service descriptor 'ServiceType: CheckoutWithInjection Lifetime: Transient ImplementationType: CheckoutWithInjection': Unable to resolve service for type 'IPaymentGateway' while attempting to activate 'CheckoutWithInjection'.
```

---

## 21. Refactoring walkthrough: from one file to a clean structure

This section refactors a realistic, messy orders endpoint in small steps. The rule: **the tests pass after every step.** The first tests are written *before* any refactoring; they pin down the observable behavior so the structure can change without changing what clients see. Each step shows only the files that change; all other files stay as they were.

| Step | Change | Safety net |
|---|---|---|
| 0 | The starting point: one `Program.cs` | Characterization tests through HTTP |
| 1 | Extract a rich domain model, then use cases, ports and adapters; thin endpoints | + fast domain unit tests |
| 2 | Enforce the layers with architecture tests | + architecture tests |
| 3 | Move the domain to its own project | The compiler, plus all tests |

### Step 0: the starting point

```json
// file: refactor/global.json
{ "test": { "runner": "Microsoft.Testing.Platform" } }
```

```xml
<!-- file: refactor/Shop.slnx -->
<Solution>
  <Project Path="Shop.Api/Shop.Api.csproj" />
  <Project Path="Shop.Tests/Shop.Tests.csproj" />
</Solution>
```

```xml
<!-- file: refactor/Shop.Api/Shop.Api.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" Version="11.0.0" />
  </ItemGroup>
</Project>
```

Read this file the way you would read it in a code review. It works, and it is not unusual.

```csharp
// file: refactor/Shop.Api/Program.cs
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDbContext<ShopDb>(o => o.UseSqlite(builder.Configuration.GetConnectionString("shop") ?? "Data Source=shop.db"));
var app = builder.Build();

using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<ShopDb>();
    db.Database.EnsureDeleted();
    db.Database.EnsureCreated();
    db.Products.AddRange(new Product { Sku = "BOOK", Price = 15m, Stock = 10 },
                         new Product { Sku = "PEN", Price = 2.5m, Stock = 100 },
                         new Product { Sku = "LAMP", Price = 60m, Stock = 1 });
    db.SaveChanges();
}

app.MapPost("/orders", async (OrderDto dto, ShopDb db) =>
{
    if (dto.Customer == null || dto.Customer == "") return Results.BadRequest("customer required");
    if (dto.Items == null || dto.Items.Count == 0) return Results.BadRequest("no items");
    var order = new Order { Customer = dto.Customer, Status = "new", Created = DateTime.Now };
    decimal total = 0;
    foreach (var i in dto.Items)
    {
        var p = await db.Products.FirstOrDefaultAsync(x => x.Sku == i.Sku);
        if (p == null) return Results.BadRequest("unknown sku " + i.Sku);
        if (i.Qty <= 0) return Results.BadRequest("bad qty");
        if (p.Stock < i.Qty) return Results.Conflict("not enough " + i.Sku);
        p.Stock -= i.Qty;
        order.Lines.Add(new OrderLine { Sku = i.Sku, Qty = i.Qty, Price = p.Price });
        total += p.Price * i.Qty;
    }
    if (total > 100) total = total * 0.9m; // 10% off big orders
    order.Total = total;
    db.Orders.Add(order);
    await db.SaveChangesAsync();
    Console.WriteLine($"EMAIL to {order.Customer}: order {order.Id} total {order.Total}");
    return Results.Created("/orders/" + order.Id, new { id = order.Id, total = order.Total, status = order.Status });
});

app.MapPost("/orders/{id}/pay", async (int id, PayDto dto, ShopDb db) =>
{
    var o = await db.Orders.FindAsync(id);
    if (o == null) return Results.NotFound();
    if (o.Status != "new") return Results.Conflict("already " + o.Status);
    if (dto.Amount != o.Total) return Results.BadRequest("wrong amount");
    o.Status = "paid";
    await db.SaveChangesAsync();
    return Results.Ok(new { id = o.Id, total = o.Total, status = o.Status });
});

app.MapGet("/orders/{id}", async (int id, ShopDb db) =>
{
    var o = await db.Orders.Include(x => x.Lines).FirstOrDefaultAsync(x => x.Id == id);
    return o == null ? Results.NotFound() : Results.Ok(new { id = o.Id, customer = o.Customer, total = o.Total, status = o.Status, lines = o.Lines.Count });
});

app.Run();

public class ShopDb(DbContextOptions<ShopDb> options) : DbContext(options)
{
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<Product> Products => Set<Product>();
}
public class Order { public int Id { get; set; } public string Customer { get; set; } = ""; public string Status { get; set; } = ""; public decimal Total { get; set; } public DateTime Created { get; set; } public List<OrderLine> Lines { get; set; } = new(); }
public class OrderLine { public int Id { get; set; } public string Sku { get; set; } = ""; public int Qty { get; set; } public decimal Price { get; set; } }
public class Product { public int Id { get; set; } public string Sku { get; set; } = ""; public decimal Price { get; set; } public int Stock { get; set; } }
public record OrderDto(string? Customer, List<ItemDto>? Items);
public record ItemDto(string Sku, int Qty);
public record PayDto(decimal Amount);
```

What is wrong with it: business rules (discount, stock, "pay once") live in an HTTP handler where nothing else can reuse them and nothing stops `o.Status = "paid"` elsewhere; it cannot be tested without HTTP and a database; `DateTime.Now` and `Console.WriteLine` are hidden dependencies; the state is stringly typed; errors are plain strings. And there is a latent bug: a `BadRequest` in the middle of the loop leaves earlier products' stock decremented in the *tracked* entities. It is not saved only because the handler happens to return before `SaveChangesAsync`.

### Characterization tests first

**Characterization tests** (Michael Feathers' term) describe what the code does today, right or wrong, so that you notice when a refactoring changes it. For an HTTP service, the most stable level is the HTTP contract: status codes and the response fields that clients read. `WebApplicationFactory<Program>` (package `Microsoft.AspNetCore.Mvc.Testing`, [guide 05](05-testing.md)) hosts the real app in memory.

```xml
<!-- file: refactor/Shop.Tests/Shop.Tests.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <OutputType>Exe</OutputType>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="xunit.v3" Version="4.0.4" />
    <PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" Version="11.0.0" />
    <PackageReference Include="NetArchTest.Rules" Version="1.3.2" />  <!-- used in step 3 -->
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="..\Shop.Api\Shop.Api.csproj" />
  </ItemGroup>
  <ItemGroup>
    <Using Include="Xunit" />
  </ItemGroup>
</Project>
```

```csharp
// file: refactor/Shop.Tests/OrderApiTests.cs
using System.Net;
using System.Net.Http.Json;
using System.Text.Json;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;

namespace Shop.Tests;

// A fresh app and a fresh SQLite file per test: tests do not share stock
public sealed class ShopFactory : WebApplicationFactory<Program>
{
    private readonly string _db = Path.Combine(Path.GetTempPath(), $"shop-{Guid.NewGuid():N}.db");
    protected override void ConfigureWebHost(IWebHostBuilder builder) =>
        builder.UseSetting("ConnectionStrings:shop", $"Data Source={_db};Pooling=False");
    public override async ValueTask DisposeAsync()
    {
        await base.DisposeAsync();
        File.Delete(_db);
    }
}

public class OrderApiTests
{
    private static async Task<(HttpStatusCode Status, JsonElement Body)> Send(HttpClient http, string url, object body)
    {
        var response = await http.PostAsJsonAsync(url, body, TestContext.Current.CancellationToken);
        var text = await response.Content.ReadAsStringAsync(TestContext.Current.CancellationToken);
        return (response.StatusCode, text.StartsWith('{') ? JsonDocument.Parse(text).RootElement : default);
    }

    [Theory]
    [InlineData("BOOK", 10, 135)]      // 150 is over 100: 10% off
    [InlineData("PEN", 4, 10)]         // small orders pay full price
    public async Task Orders_over_100_get_10_percent_off(string sku, int qty, int expectedTotal)
    {
        await using var app = new ShopFactory();
        var (status, body) = await Send(app.CreateClient(), "/orders", new { customer = "ana", items = new[] { new { sku, qty } } });
        Assert.Equal(HttpStatusCode.Created, status);
        Assert.Equal(expectedTotal, body.GetProperty("total").GetDecimal());
        Assert.Equal("new", body.GetProperty("status").GetString());
    }

    [Theory]
    [InlineData("ana", "NOPE", 1, HttpStatusCode.BadRequest)]      // unknown SKU
    [InlineData("ana", "BOOK", 0, HttpStatusCode.BadRequest)]      // bad quantity
    [InlineData("", "BOOK", 1, HttpStatusCode.BadRequest)]         // no customer
    [InlineData("ana", "LAMP", 2, HttpStatusCode.Conflict)]        // not enough stock
    public async Task Invalid_orders_are_rejected(string customer, string sku, int qty, HttpStatusCode expected)
    {
        await using var app = new ShopFactory();
        var (status, _) = await Send(app.CreateClient(), "/orders", new { customer, items = new[] { new { sku, qty } } });
        Assert.Equal(expected, status);
    }

    [Fact]
    public async Task An_order_is_paid_with_its_exact_total_and_only_once()
    {
        await using var app = new ShopFactory();
        var http = app.CreateClient();
        var id = (await Send(http, "/orders", new { customer = "ana", items = new[] { new { sku = "BOOK", qty = 2 } } })).Body.GetProperty("id").GetInt32();
        Assert.Equal(HttpStatusCode.BadRequest, (await Send(http, $"/orders/{id}/pay", new { amount = 1m })).Status);
        Assert.Equal(HttpStatusCode.OK, (await Send(http, $"/orders/{id}/pay", new { amount = 30m })).Status);
        Assert.Equal(HttpStatusCode.Conflict, (await Send(http, $"/orders/{id}/pay", new { amount = 30m })).Status);
        Assert.Equal(HttpStatusCode.NotFound, (await Send(http, "/orders/999/pay", new { amount = 30m })).Status);
        var order = await http.GetFromJsonAsync<JsonElement>($"/orders/{id}", TestContext.Current.CancellationToken);
        Assert.Equal(("paid", 1), (order.GetProperty("status").GetString(), order.GetProperty("lines").GetInt32()));
    }

    [Fact]
    public async Task A_rejected_order_does_not_consume_stock()
    {
        await using var app = new ShopFactory();
        var http = app.CreateClient();
        // BOOK is fine, NOPE is unknown: the whole order is rejected...
        Assert.Equal(HttpStatusCode.BadRequest, (await Send(http, "/orders",
            new { customer = "ana", items = new[] { new { sku = "BOOK", qty = 10 }, new { sku = "NOPE", qty = 1 } } })).Status);
        // ...so all 10 books are still available
        Assert.Equal(HttpStatusCode.Created, (await Send(http, "/orders",
            new { customer = "ana", items = new[] { new { sku = "BOOK", qty = 10 } } })).Status);
    }
}
```

The test project can see `Program` because, since .NET 10, the web SDK's source generator makes the implicit `Program` class of top-level statements `public`; the old `public partial class Program { }` workaround is no longer needed.

```console
$ cd refactor
$ dotnet test 2>&1 | grep -E '^Test run summary|^  (total|failed|succeeded):'
Test run summary: Passed!
  total: 8
  failed: 0
  succeeded: 8
```

Eight passing tests describe the current behavior. Now the code can change.

### Step 1a: extract a rich domain model

Move the rules into the entities: `Order` gets a factory and behavior, its status becomes an enum, `Product` owns its stock rule; `Result` comes from [section 9](#9-result-and-option-types-unions-and-closed-hierarchies). (The old classes in `Program.cs` are replaced in step 1b; the tests run once at the end of step 1.)

```csharp
// file: refactor/Shop.Api/Domain/Result.cs
namespace Shop.Domain;

public enum ErrorKind { Validation, NotFound, Conflict }

public sealed record Error(ErrorKind Kind, string Code, string Message);

public readonly struct Result<T>
{
    private readonly T? _value;
    private readonly Error? _error;
    private Result(T value) => _value = value;
    private Result(Error error) => _error = error;
    public bool IsSuccess => _error is null;
    public T Value => _error is null ? _value! : throw new InvalidOperationException(_error.Message);
    public Error Error => _error ?? throw new InvalidOperationException("Success has no error");
    public static implicit operator Result<T>(T value) => new(value);
    public static implicit operator Result<T>(Error error) => new(error);
}
```

```csharp
// file: refactor/Shop.Api/Domain/Order.cs
namespace Shop.Domain;

public enum OrderStatus { New, Paid }

public sealed class Product
{
    public int Id { get; private set; }
    public string Sku { get; private set; } = "";
    public decimal Price { get; private set; }
    public int Stock { get; private set; }
    private Product() { }
    public static Product Create(string sku, decimal price, int stock) => new() { Sku = sku, Price = price, Stock = stock };

    public Error? CheckAvailable(int quantity) =>
        Stock >= quantity ? null : new Error(ErrorKind.Conflict, "Stock.Insufficient", $"Not enough {Sku} in stock");

    internal void Reserve(int quantity) => Stock -= quantity;   // only Order may call it, after the check
}

public sealed class OrderLine
{
    public int Id { get; private set; }
    public string Sku { get; private set; } = "";
    public int Quantity { get; private set; }
    public decimal UnitPrice { get; private set; }
    private OrderLine() { }
    internal OrderLine(string sku, int quantity, decimal unitPrice) => (Sku, Quantity, UnitPrice) = (sku, quantity, unitPrice);
}

public sealed class Order
{
    public const decimal DiscountThreshold = 100m;
    public const decimal DiscountRate = 0.10m;

    private readonly List<OrderLine> _lines = [];
    public int Id { get; private set; }
    public string Customer { get; private set; } = "";
    public OrderStatus Status { get; private set; }
    public decimal Total { get; private set; }
    public DateTimeOffset CreatedAt { get; private set; }
    public IReadOnlyCollection<OrderLine> Lines => _lines.AsReadOnly();

    private Order() { }

    // All-or-nothing: either every line is valid and stock is reserved, or nothing changes
    public static Result<Order> Place(string? customer, IReadOnlyList<(Product? Product, string Sku, int Quantity)> lines, DateTimeOffset now)
    {
        if (string.IsNullOrWhiteSpace(customer)) return new Error(ErrorKind.Validation, "Order.CustomerRequired", "A customer is required");
        if (lines.Count == 0) return new Error(ErrorKind.Validation, "Order.Empty", "An order needs at least one item");

        foreach (var (product, sku, quantity) in lines)
        {
            if (product is null) return new Error(ErrorKind.Validation, "Sku.Unknown", $"Unknown SKU {sku}");
            if (quantity <= 0) return new Error(ErrorKind.Validation, "Quantity.Invalid", "Quantity must be positive");
            if (product.CheckAvailable(quantity) is { } error) return error;
        }

        var order = new Order { Customer = customer, Status = OrderStatus.New, CreatedAt = now };
        foreach (var (product, _, quantity) in lines)
        {
            product!.Reserve(quantity);
            order._lines.Add(new OrderLine(product.Sku, quantity, product.Price));
        }
        order.Total = PriceWithDiscount(order._lines.Sum(l => l.UnitPrice * l.Quantity));
        return order;
    }

    public static decimal PriceWithDiscount(decimal subtotal) =>
        subtotal > DiscountThreshold ? subtotal * (1 - DiscountRate) : subtotal;

    public Error? Pay(decimal amount)
    {
        if (Status != OrderStatus.New) return new Error(ErrorKind.Conflict, "Order.AlreadyPaid", $"Order {Id} is already {Status}");
        if (amount != Total) return new Error(ErrorKind.Validation, "Order.WrongAmount", $"Expected {Total}, got {amount}");
        Status = OrderStatus.Paid;
        return null;
    }
}
```

The stock check now runs for **all** lines before any stock is reserved (the latent bug is gone; `A_rejected_order_does_not_consume_stock` keeps it gone), and the time is passed in. EF Core maps these classes without configuration: private setters and constructors work, and the `_lines` field behind `Lines` is found by convention. The rules can now be tested in microseconds:

```csharp
// file: refactor/Shop.Tests/OrderDomainTests.cs
using Shop.Domain;

namespace Shop.Tests;

public class OrderDomainTests
{
    private static readonly DateTimeOffset Now = new(2026, 12, 8, 12, 0, 0, TimeSpan.Zero);

    // Attributes cannot hold decimal constants, so decimal cases go in TheoryData
    public static TheoryData<decimal, decimal> DiscountCases => new()
    {
        { 100m, 100m },          // the threshold itself is not discounted
        { 100.01m, 90.009m },
        { 150m, 135m },
    };

    [Theory]
    [MemberData(nameof(DiscountCases))]
    public void Discount_applies_above_the_threshold(decimal subtotal, decimal expected) =>
        Assert.Equal(expected, Order.PriceWithDiscount(subtotal));

    [Fact]
    public void Placing_reserves_stock_only_when_every_line_is_valid()
    {
        var book = Product.Create("BOOK", 15m, 10);
        var lamp = Product.Create("LAMP", 60m, 1);

        var rejected = Order.Place("ana", [(book, "BOOK", 5), (lamp, "LAMP", 2)], Now);
        Assert.Equal("Stock.Insufficient", rejected.Error.Code);
        Assert.Equal(10, book.Stock);

        var placed = Order.Place("ana", [(book, "BOOK", 5), (lamp, "LAMP", 1)], Now);
        Assert.True(placed.IsSuccess);
        Assert.Equal((5, 0), (book.Stock, lamp.Stock));
        Assert.Equal(Now, placed.Value.CreatedAt);
    }

    [Fact]
    public void An_order_is_paid_once_with_its_exact_total()
    {
        var order = Order.Place("ana", [(Product.Create("BOOK", 15m, 10), "BOOK", 2)], Now).Value;
        Assert.Equal("Order.WrongAmount", order.Pay(29.99m)?.Code);
        Assert.Null(order.Pay(30m));
        Assert.Equal("Order.AlreadyPaid", order.Pay(30m)?.Code);
    }
}
```

(A trap met while writing these tests: `[InlineData(100.01, 90.009)]` for `decimal` parameters failed with *Expected: 90.00900000000000034106051316, Actual: 90.00900000000000460431692772*. Attributes cannot hold `decimal` constants, so those literals are `double`s converted at run time, rounding error included. Hence `TheoryData<decimal, decimal>`.)

### Step 1b: use cases, ports and adapters

Next, separate *what the application does* from *how it talks to the world*: the endpoint translates, a use-case class coordinates, the database and "e-mail" sit behind ports. Errors become `ProblemDetails` with codes, a deliberate contract improvement; the pinned status codes stay the same.

```csharp
// file: refactor/Shop.Api/Application/Ports.cs
using Shop.Domain;

namespace Shop.Application;

public interface IOrderRepository
{
    Task<Order?> FindAsync(int id, CancellationToken ct);
    void Add(Order order);
}

public interface IProductRepository
{
    Task<IReadOnlyDictionary<string, Product>> FindBySkusAsync(IReadOnlyCollection<string> skus, CancellationToken ct);
}

public interface IUnitOfWork { Task SaveChangesAsync(CancellationToken ct); }

public interface INotifier { Task OrderPlacedAsync(Order order, CancellationToken ct); }
```

```csharp
// file: refactor/Shop.Api/Application/OrderUseCases.cs
using Shop.Domain;

namespace Shop.Application;

public sealed record PlaceOrder(string? Customer, IReadOnlyList<PlaceOrder.Item> Items)
{
    public sealed record Item(string Sku, int Quantity);
}

public sealed record OrderSummary(int Id, string Customer, decimal Total, string Status, int Lines);

public sealed class OrderUseCases(IOrderRepository orders, IProductRepository products, IUnitOfWork unitOfWork,
                                  INotifier notifier, TimeProvider clock)
{
    public async Task<Result<OrderSummary>> PlaceAsync(PlaceOrder command, CancellationToken ct)
    {
        var found = await products.FindBySkusAsync([.. command.Items.Select(i => i.Sku)], ct);
        var placed = Order.Place(command.Customer,
            [.. command.Items.Select(i => (found.GetValueOrDefault(i.Sku), i.Sku, i.Quantity))], clock.GetUtcNow());
        if (!placed.IsSuccess) return placed.Error;

        orders.Add(placed.Value);
        await unitOfWork.SaveChangesAsync(ct);
        await notifier.OrderPlacedAsync(placed.Value, ct);
        return Summarize(placed.Value);
    }

    public async Task<Result<OrderSummary>> PayAsync(int orderId, decimal amount, CancellationToken ct)
    {
        if (await orders.FindAsync(orderId, ct) is not { } order)
            return new Error(ErrorKind.NotFound, "Order.NotFound", $"Order {orderId} does not exist");
        if (order.Pay(amount) is { } error) return error;
        await unitOfWork.SaveChangesAsync(ct);
        return Summarize(order);
    }

    public async Task<OrderSummary?> GetAsync(int orderId, CancellationToken ct) =>
        await orders.FindAsync(orderId, ct) is { } order ? Summarize(order) : null;

    private static OrderSummary Summarize(Order o) =>
        new(o.Id, o.Customer, o.Total, o.Status.ToString().ToLowerInvariant(), o.Lines.Count);
}
```

One `OrderUseCases` class is simpler than a handler per command for three small use cases; split it ([section 14](#14-cqrs-with-and-without-a-mediator)) when it grows. The adapters:

```csharp
// file: refactor/Shop.Api/Infrastructure/Persistence.cs
using Microsoft.EntityFrameworkCore;
using Shop.Application;
using Shop.Domain;

namespace Shop.Infrastructure;

public sealed class ShopDb(DbContextOptions<ShopDb> options) : DbContext(options), IUnitOfWork
{
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<Product> Products => Set<Product>();

    protected override void OnModelCreating(ModelBuilder model) =>
        model.Entity<Order>().Property(o => o.Status).HasConversion<string>();

    Task IUnitOfWork.SaveChangesAsync(CancellationToken ct) => SaveChangesAsync(ct);
}

internal sealed class OrderRepository(ShopDb db) : IOrderRepository
{
    public Task<Order?> FindAsync(int id, CancellationToken ct) =>
        db.Orders.Include(o => o.Lines).FirstOrDefaultAsync(o => o.Id == id, ct);
    public void Add(Order order) => db.Orders.Add(order);
}

internal sealed class ProductRepository(ShopDb db) : IProductRepository
{
    public async Task<IReadOnlyDictionary<string, Product>> FindBySkusAsync(IReadOnlyCollection<string> skus, CancellationToken ct) =>
        await db.Products.Where(p => skus.Contains(p.Sku)).ToDictionaryAsync(p => p.Sku, ct);
}

internal sealed class LogNotifier(ILogger<LogNotifier> log) : INotifier
{
    public Task OrderPlacedAsync(Order order, CancellationToken ct)
    {
        log.LogInformation("E-mail to {Customer}: order {OrderId} total {Total}", order.Customer, order.Id, order.Total);
        return Task.CompletedTask;
    }
}

public static class InfrastructureSetup
{
    public static IServiceCollection AddShopInfrastructure(this IServiceCollection services, string connectionString) => services
        .AddDbContext<ShopDb>(o => o.UseSqlite(connectionString))
        .AddScoped<IUnitOfWork>(sp => sp.GetRequiredService<ShopDb>())
        .AddScoped<IOrderRepository, OrderRepository>()
        .AddScoped<IProductRepository, ProductRepository>()
        .AddSingleton<INotifier, LogNotifier>();

    public static async Task SeedAsync(this IServiceProvider services)
    {
        await using var scope = services.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<ShopDb>();
        await db.Database.EnsureDeletedAsync();
        await db.Database.EnsureCreatedAsync();
        db.Products.AddRange(Product.Create("BOOK", 15m, 10), Product.Create("PEN", 2.5m, 100), Product.Create("LAMP", 60m, 1));
        await db.SaveChangesAsync();
    }
}
```

The endpoints, now only translation:

```csharp
// file: refactor/Shop.Api/Api/OrderEndpoints.cs
using Shop.Application;
using Shop.Domain;

namespace Shop.Api;

public static class OrderEndpoints
{
    public sealed record OrderDto(string? Customer, List<ItemDto>? Items);
    public sealed record ItemDto(string Sku, int Qty);
    public sealed record PayDto(decimal Amount);

    public static void MapOrderEndpoints(this IEndpointRouteBuilder app)
    {
        var orders = app.MapGroup("/orders");

        orders.MapPost("/", async (OrderDto dto, OrderUseCases useCases, CancellationToken ct) =>
        {
            var command = new PlaceOrder(dto.Customer, [.. (dto.Items ?? []).Select(i => new PlaceOrder.Item(i.Sku, i.Qty))]);
            var result = await useCases.PlaceAsync(command, ct);
            return result.IsSuccess
                ? Results.Created($"/orders/{result.Value.Id}", new { id = result.Value.Id, total = result.Value.Total, status = result.Value.Status })
                : result.Error.ToProblem();
        });

        orders.MapPost("/{id:int}/pay", async (int id, PayDto dto, OrderUseCases useCases, CancellationToken ct) =>
        {
            var result = await useCases.PayAsync(id, dto.Amount, ct);
            return result.IsSuccess
                ? Results.Ok(new { id = result.Value.Id, total = result.Value.Total, status = result.Value.Status })
                : result.Error.ToProblem();
        });

        orders.MapGet("/{id:int}", async (int id, OrderUseCases useCases, CancellationToken ct) =>
            await useCases.GetAsync(id, ct) is { } o
                ? Results.Ok(new { id = o.Id, customer = o.Customer, total = o.Total, status = o.Status, lines = o.Lines })
                : Results.NotFound());
    }

    private static IResult ToProblem(this Error error) => Results.Problem(
        statusCode: error.Kind switch { ErrorKind.NotFound => 404, ErrorKind.Conflict => 409, _ => 400 },
        title: error.Code, detail: error.Message,
        extensions: new Dictionary<string, object?> { ["code"] = error.Code });
}
```

And `Program.cs` becomes the composition root:

```csharp
// file: refactor/Shop.Api/Program.cs
using Shop.Api;
using Shop.Application;
using Shop.Infrastructure;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddProblemDetails();
builder.Services.AddSingleton(TimeProvider.System);
builder.Services.AddScoped<OrderUseCases>();
builder.Services.AddShopInfrastructure(builder.Configuration.GetConnectionString("shop") ?? "Data Source=shop.db");

var app = builder.Build();
await app.Services.SeedAsync();
app.MapOrderEndpoints();
app.Run();
```

```console
$ cd refactor
$ dotnet test 2>&1 | grep -E '^Test run summary|^  (total|failed|succeeded):'
Test run summary: Passed!
  total: 13
  failed: 0
  succeeded: 13
```

The eight HTTP tests pass unchanged, plus five new domain tests, through a complete restructuring:

```text
Shop.Api/
├── Domain/           Order, OrderLine, Product, Result, Error        (no dependencies)
├── Application/      OrderUseCases, PlaceOrder, ports                (→ Domain)
├── Infrastructure/   ShopDb, repositories, LogNotifier, setup         (→ Application, Domain, EF Core)
├── Api/              OrderEndpoints                                   (→ Application, Domain)
└── Program.cs        composition root                                 (→ everything)
```

### Step 2: make the structure enforceable

Folders are only a convention: inside one project, the compiler cannot stop `Domain` from using `ShopDb`. Architecture tests can, by namespace (the test project already references NetArchTest):

```csharp
// file: refactor/Shop.Tests/ArchitectureTests.cs
using NetArchTest.Rules;

namespace Shop.Tests;

public class ArchitectureTests
{
    private static readonly System.Reflection.Assembly[] ShopAssemblies =
        [typeof(Shop.Domain.Order).Assembly, typeof(Shop.Application.OrderUseCases).Assembly];

    [Theory]
    [InlineData("Shop.Domain", new[] { "Shop.Application", "Shop.Infrastructure", "Shop.Api", "Microsoft.EntityFrameworkCore", "Microsoft.AspNetCore" })]
    [InlineData("Shop.Application", new[] { "Shop.Infrastructure", "Shop.Api", "Microsoft.EntityFrameworkCore", "Microsoft.AspNetCore" })]
    [InlineData("Shop.Api", new[] { "Shop.Infrastructure", "Microsoft.EntityFrameworkCore" })]
    public void Layers_only_depend_inward(string layer, string[] forbidden)
    {
        var result = Types.InAssemblies(ShopAssemblies.Distinct())
            .That().ResideInNamespaceStartingWith(layer)
            .ShouldNot().HaveDependencyOnAny(forbidden)
            .GetResult();
        Assert.True(result.IsSuccessful, $"{layer} breaks the rule: {string.Join(", ", result.FailingTypeNames ?? [])}");
    }
}
```

```console
$ cd refactor
$ dotnet test 2>&1 | grep -E '^Test run summary|^  (total|failed|succeeded):'
Test run summary: Passed!
  total: 16
  failed: 0
  succeeded: 16
```

### Step 3: move the domain to its own project

Moving the domain into its own project lets the **compiler** enforce its purity: `Shop.Domain.csproj` has no references, so it cannot use EF Core or ASP.NET Core. Because the namespaces were right from step 1, the move is mechanical:

```console
$ cd refactor
$ mkdir Shop.Domain && mv Shop.Api/Domain/*.cs Shop.Domain/ && rmdir Shop.Api/Domain
$ ls Shop.Domain
Order.cs
Result.cs
```

```xml
<!-- file: refactor/Shop.Domain/Shop.Domain.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <!-- No references at all: the compiler now guarantees the domain stays pure -->
</Project>
```

```console
$ cd refactor
$ dotnet sln add Shop.Domain/Shop.Domain.csproj
Project `Shop.Domain/Shop.Domain.csproj` added to the solution.
$ dotnet add Shop.Api reference Shop.Domain
Reference `..\Shop.Domain\Shop.Domain.csproj` added to the project.
$ dotnet test 2>&1 | grep -E '^Test run summary|^  (total|failed|succeeded):'
Test run summary: Passed!
  total: 16
  failed: 0
  succeeded: 16
```

The architecture test's `ShopAssemblies` now really contains two assemblies (hence `typeof(...)` per layer and `Distinct()`), and the domain rule is enforced twice: by the compiler and by the test.

### What the walkthrough shows

- **Tests first, at the most stable level.** The HTTP-level characterization tests survived every structural change; tests against the original classes would have been deleted along the way.
- **Small steps, green after each**, each one a separate commit in real life.
- **Behavior changes are explicit.** The stock bug fix and the `ProblemDetails` bodies were deliberate; the pinned contract (status codes, `id`/`total`/`status`, lowercase status values) did not change.
- **Structure follows need**: one use-case class instead of a mediator, projects only where the compiler should enforce a rule. Separate Application and Infrastructure projects, a `Money` value object or an outbox can follow the same way when they pay for themselves.

---

## 22. Coming from Java

The ideas are the same on the JVM ([Java series](../java/README.md), same orders service); the tools differ:

| Topic | Java / Spring | .NET |
|---|---|---|
| DI container | Spring `ApplicationContext`, `@Component`, `@Autowired`, classpath scanning | `Microsoft.Extensions.DependencyInjection`: explicit registrations, no scanning by default (Scrutor adds it) |
| Decorators / cross-cutting | Spring AOP proxies, `@Transactional`, `@Cacheable` | Explicit decorators (Scrutor `Decorate`), middleware, endpoint filters, mediator pipeline behaviors; no runtime proxies by default |
| Closed hierarchies | `sealed interface ... permits` + pattern matching `switch` | C# 15 `closed` classes and `union` types; earlier: abstract record + discard arm |
| Result types | Vavr `Either`/`Try`, sealed interfaces | Hand-rolled `Result<T>`, C# 15 unions, ErrorOr, FluentResults, OneOf |
| Architecture tests | **ArchUnit** | **ArchUnitNET** (a port of ArchUnit), NetArchTest |
| Module boundaries | JPMS `module-info.java` (`exports`), Maven/Gradle modules, Spring Modulith | Projects + `internal` + `InternalsVisibleTo`; no runtime module system |
| Modular monolith support | **Spring Modulith** (verifies module structure, event publication registry) | No official equivalent; conventions plus ArchUnitNET tests, Wolverine or a custom outbox for events |
| Mediator / CQRS | Axon Framework, Spring application events, hand-rolled | Hand-rolled handlers, Mediator (source generator), Wolverine, MediatR (commercial) |
| Mapping | **MapStruct** (annotation processor) | **Mapperly** (source generator): the closest equivalent; Mapster; AutoMapper (commercial) |
| Domain events | Spring Data `@DomainEvents`, `AbstractAggregateRoot` | A list on the aggregate root, dispatched from `SaveChangesAsync` or an interceptor ([section 13](#13-persisting-aggregates-and-dispatching-domain-events)) |
| Package-private visibility | Default (no modifier) visibility inside a package | `internal` is per *assembly* (project), not per namespace; `file` scope for one source file |

Habits to unlearn from Spring: do not look for annotations that "do the magic" (.NET registers and decorates explicitly); `internal` is package-private at *project* level; and interfaces are not needed for proxies, so add them only where you want substitution.

---

## 23. Legacy you will still see

| Legacy pattern | Where you see it | Modern replacement |
|---|---|---|
| `Startup.cs` with `ConfigureServices`/`Configure` | ASP.NET Core 2.x–5 projects | `WebApplication.CreateBuilder` in `Program.cs` ([guide 07](07-aspnet-core.md)) |
| Generic `IRepository<T>` + `UnitOfWork` class wrapping EF Core | Templates from the EF6 era | Aggregate repositories, or the `DbContext` directly |
| AutoMapper profiles everywhere | Most projects from 2012–2024 | Manual mapping or Mapperly; AutoMapper 15+ is commercial |
| MediatR for every call, including trivial queries | Clean architecture templates 2018–2024 | Direct handler injection; Mediator source generator; MediatR 13+ is commercial |
| `ServiceLocator.Current`, `DependencyResolver.Current` | .NET Framework MVC, WCF | Constructor injection |
| `Exception`-based validation (`throw new ValidationException(...)` caught by a filter) | Many APIs | Result types, `ValidationProblem` |
| Marker interfaces + reflection for "one of" types | Before C# 15 | `union` types, `closed` hierarchies |

---

## 24. Best practices

1. **Start simple**; add layers, projects and patterns when duplication, untestable rules or ripple effects appear.
2. **Keep the domain pure** (no EF Core, ASP.NET Core, logging or clock) and test it without mocks.
3. **Model rules as behavior**: aggregates with methods and private setters, factories, value objects.
4. **One aggregate per transaction**, other aggregates by id, changes propagated by events.
5. **Results for expected failures, exceptions for bugs**; translate to HTTP in one place, log once.
6. **CQRS-lite**: commands through the domain, queries projected straight to DTOs.
7. **Explicit dependencies**: constructor injection, `ValidateOnBuild`, no service locator, no static state.
8. **Enforce boundaries** with project references and `internal` first, then architecture tests.
9. **One library per concern**, license checked before adoption.
10. **Refactor under tests**, written at the HTTP level before restructuring.
11. **Use C# 15 for modeling**: records, `closed` hierarchies and unions for closed sets.
12. **Record decisions** in short Architecture Decision Records (ADRs).

---

## 25. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Registering one implementation under two interfaces with `AddScoped<I1, C>()` and `AddScoped<I2, C>()` | Two instances per scope; state written through one interface is missing in the other | Register `C` once and forward: `AddScoped<I1>(sp => sp.GetRequiredService<C>())` |
| `#:package` after a `using` in a file-based app | `error CS9297: '#:' directives cannot be after first token in file` | Put all `#:` directives at the top |
| Naming a file-based app like a package it uses (`mediator.cs`) | `FileNotFoundException: Could not load file or assembly 'Mediator'` | Give the file a different name |
| Explicit `PackageReference` to `Microsoft.Extensions.*.Abstractions` on .NET 11 | `warning NU1510 ... will not be pruned` (an error with `TreatWarningsAsErrors`) | Remove the reference; the abstractions are in the shared framework since .NET 11 |
| C# 15 `union` targeting .NET 10 | `error CS0518: Predefined type 'System.Runtime.CompilerServices.IUnion' is not defined` | Target `net11.0`, or use a library / closed record hierarchy |
| `default` value of a union reaching a switch | `SwitchExpressionException` at run time, no compiler warning | Add a `null` arm where default unions can appear |
| Domain events published before `SaveChanges` | E-mails sent for orders that failed to save | Dispatch after saving; use an outbox when delivery must be guaranteed |
| Mapster or AutoMapper without a configuration test | Renamed properties silently map to `null`/default | Validate the configuration in a test, or use Mapperly (compile-time errors) |
| `[InlineData(100.01)]` for a `decimal` parameter | Off-by-a-tiny-bit failures (`90.00900000000000460431692772`) | `TheoryData<decimal, ...>` or strings |
| Architecture rule that never fails | A violation goes unnoticed (tools differ in what they inspect, e.g. top-level `Program` code) | Prove each rule with a deliberate violation once |
| Wolverine 6 without the runtime compiler package | Startup fails: *no IAssemblyGenerator (Roslyn) is registered* | Add `WolverineFx.RuntimeCompilation` and `UseRuntimeCompilation()`, or pre-generate code |
| `InternalsVisibleTo` between production modules | Module boundaries silently disappear | Grant it to test assemblies only |
| Upgrading MediatR past 12.x or AutoMapper past 14.x without checking | License key messages in logs; license obligations | Read the Lucky Penny terms, buy/obtain a license, or stay on the last permissive version or switch libraries |

---

## 26. Cheat sheet

```csharp
// --- Value object and strongly typed id ---
public readonly record struct OrderId(Guid Value) { public static OrderId New() => new(Guid.CreateVersion7()); }
public sealed record Money(decimal Amount, string Currency);

// --- Aggregate root skeleton ---
public sealed class Order : AggregateRoot<OrderId>
{
    private readonly List<OrderItem> _items = [];
    public OrderStatus Status { get; private set; }
    public IReadOnlyList<OrderItem> Items => _items.AsReadOnly();
    private Order() { }                                              // EF Core
    public static Result<Order> Create(/* ... */) { /* validate, Raise(new OrderPlaced(...)) */ }
    public Result Pay(Money amount, DateTimeOffset now) { /* check invariants, change state, raise event */ }
}

// --- Result type usage ---
Result<int> Parse(string s) => int.TryParse(s, out var n) ? n : Error.Validation("Q.Invalid", "not a number");
var text = Parse("5").Map(n => n * 2).Match(v => $"ok {v}", e => e.Message);

// --- C# 15 unions and closed hierarchies (.NET 11) ---
public union PlaceOrderResult(OrderPlaced, ValidationFailed, OutOfStock);
public closed record OrderEvent(int OrderId);
var msg = result switch { OrderPlaced p => "ok", ValidationFailed v => "invalid", OutOfStock o => "stock" };

// --- CQRS without a mediator ---
public interface ICommandHandler<in TCommand, TResult> where TCommand : ICommand<TResult>
{ Task<TResult> HandleAsync(TCommand command, CancellationToken ct); }
services.Scan(s => s.FromAssemblyOf<IUnitOfWork>()
    .AddClasses(c => c.AssignableTo(typeof(ICommandHandler<,>)), publicOnly: false)
    .AsImplementedInterfaces().WithScopedLifetime());
services.Decorate(typeof(ICommandHandler<,>), typeof(LoggingDecorator<,>));   // Scrutor

// --- Architecture tests ---
Types.InAssembly(domain).ShouldNot().HaveDependencyOnAny("Orders.Infrastructure", "Microsoft.EntityFrameworkCore").GetResult();
Classes().That().ImplementInterface(typeof(ICommandHandler<,>)).Should().BeSealed().AndShould().NotBePublic().Check(architecture);
```

| Need | Tool |
|---|---|
| Interchangeable algorithm | `Func<>` or interface + keyed services |
| Add logging/caching/retry to a service | Decorator (Scrutor `Decorate`) |
| Reusable query rule | Specification over `Expression<Func<T,bool>>`, or an `IQueryable` extension |
| Expected failure | `Result<T>`, C# 15 `union`, ErrorOr |
| Closed set of types | `union` (unrelated types), `closed` record hierarchy (shared base) |
| Rule spanning aggregates | Domain service, data passed in |
| Side effect of a state change | Domain event, dispatched after save; outbox if it must not be lost |
| Use case entry point | Command/query handler; inject it directly |
| Uniform pipeline / messaging | Mediator source generator; Wolverine |
| Module boundary | Projects + `internal` + Contracts project + integration events |
| Enforce architecture | Project references, NetArchTest, ArchUnitNET, project-file tests |
| Input validation | DataAnnotations + `AddValidation()`; FluentValidation for use-case rules |
| Mapping | Manual or Mapperly |

---

## 27. Official references

- [Architect modern web applications with ASP.NET Core and Azure (e-book, Microsoft)](https://learn.microsoft.com/dotnet/architecture/modern-web-apps-azure/)
- [.NET Microservices: Architecture for containerized .NET applications, DDD and CQRS chapters (e-book, Microsoft)](https://learn.microsoft.com/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/)
- [What's new in C# 15](https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-15)
- [Union types (C# reference)](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/union)
- [The `closed` modifier (C# reference)](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/closed)
- [Breaking change: Microsoft.Extensions abstractions in the shared framework (.NET 11)](https://learn.microsoft.com/dotnet/core/compatibility/extensions/11/extensions-in-shared-framework)
- [Dependency injection guidelines](https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-guidelines)
- [Handle errors in ASP.NET Core APIs (`IExceptionHandler`, `ProblemDetails`)](https://learn.microsoft.com/aspnet/core/fundamentals/error-handling-api)
- [Minimal APIs, including validation](https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis)
- [EF Core complex types and JSON mapping](https://learn.microsoft.com/ef/core/modeling/complex-types)
- [Integration tests with `WebApplicationFactory`](https://learn.microsoft.com/aspnet/core/test/integration-tests)
- [NetArchTest (GitHub)](https://github.com/BenMorris/NetArchTest)
- [ArchUnitNET documentation](https://archunitnet.readthedocs.io/)
- [Mediator source generator (GitHub)](https://github.com/martinothamar/Mediator)
- [Wolverine documentation](https://wolverinefx.net/)
- [MediatR and AutoMapper commercial editions announcement (Jimmy Bogard, July 2025)](https://www.jimmybogard.com/automapper-and-mediatr-commercial-editions-launch-today/)
- [Mapperly documentation](https://mapperly.riok.app/)
- [Mapster (GitHub)](https://github.com/MapsterMapper/Mapster)
- [FluentValidation documentation](https://docs.fluentvalidation.net/)
- [ErrorOr](https://github.com/error-or/error-or), [FluentResults](https://github.com/altmann/FluentResults), [OneOf](https://github.com/mcintyre321/OneOf)
- [Domain-Driven Design Reference (Eric Evans)](https://www.domainlanguage.com/ddd/reference/)
- [Martin Fowler: Anemic Domain Model](https://martinfowler.com/bliki/AnemicDomainModel.html), [CQRS](https://martinfowler.com/bliki/CQRS.html), [Specifications (with Eric Evans)](https://martinfowler.com/apsupp/spec.pdf)
- [Alistair Cockburn: Hexagonal architecture](https://alistair.cockburn.us/hexagonal-architecture/)
