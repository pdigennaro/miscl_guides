# UI in .NET: Blazor, MAUI and Desktop

.NET can build user interfaces for the browser, for phones and tablets, and for the desktop. The options look confusing at first because several frameworks overlap: **Blazor** renders HTML from C# components, on the server or in the browser through WebAssembly; **.NET MAUI** builds native mobile and desktop apps from XAML; **WPF** and **WinForms** are the long-lived Windows desktop frameworks; **Avalonia** and **Uno Platform** are open-source cross-platform alternatives outside Microsoft.
This guide covers Blazor in depth (render modes, components, forms, routing, state, JavaScript interop, testing with bUnit), then the native options (MAUI with the MVVM Toolkit, Blazor Hybrid, WPF, WinForms, Avalonia, Uno), and ends with a table that helps you choose.

Baseline: **.NET 11** with ASP.NET Core 11 and C# 15 (December 2026). Where it matters, the text says what already works on **.NET 10 LTS**. Most of the Blazor features shown here (render modes, streaming rendering, enhanced navigation, `[PersistentState]`) exist in .NET 10; the .NET 11 additions (QuickGrid URL navigation, client-side validation in static SSR, TempData, `EnvironmentView`, `DisplayName`, and others) are marked.

**How the examples were verified.** Every file with a `// file:`, `@* file: *@` or `<!-- file: -->` header was built with the .NET 11.0.100 SDK on Linux. Blazor pages were run as real servers and fetched with `curl`, so the `console` blocks show the HTML that the server really sent. Interactive behavior (clicks, binding, JavaScript calls) was tested with **bUnit**, which renders components in memory. MAUI apps need workloads and devices that the test machine does not have: that code is labeled **not run**. WPF, WinForms and Blazor Hybrid only run on Windows: those projects were **compiled** on Linux (with `EnableWindowsTargeting`) but not run. The MVVM view models that such apps use, and a small Avalonia app with headless UI tests, *were* run.

Related guides: hosting and dependency injection in [guide 06](06-hosting-di-config-logging.md), ASP.NET Core (minimal APIs, authentication, SignalR) in [guide 07](07-aspnet-core.md), EF Core in [guide 08](08-data-access-and-ef-core.md), testing in general in [guide 05](05-testing.md), trimming and Native AOT in [guide 10](10-performance-and-low-level.md), and project structure in [guide 12](12-architecture-and-design.md).

## Table of Contents

**Part I: Blazor**

1. [The .NET UI landscape](#1-the-net-ui-landscape)
2. [Blazor fundamentals](#2-blazor-fundamentals)
3. [The Blazor Web App template and project layout](#3-the-blazor-web-app-template-and-project-layout)
4. [Render modes](#4-render-modes)
5. [Streaming rendering, enhanced navigation and enhanced forms](#5-streaming-rendering-enhanced-navigation-and-enhanced-forms)
6. [Components: Razor syntax and parameters](#6-components-razor-syntax-and-parameters)
7. [Event handling and data binding](#7-event-handling-and-data-binding)
8. [Component lifecycle](#8-component-lifecycle)
9. [Cascading values and parameters](#9-cascading-values-and-parameters)
10. [RenderFragment, templated and generic components](#10-renderfragment-templated-and-generic-components)
11. [Forms and validation](#11-forms-and-validation)
12. [Routing and navigation](#12-routing-and-navigation)
13. [Layouts](#13-layouts)
14. [State management and persisting prerendered state](#14-state-management-and-persisting-prerendered-state)
15. [Dependency injection in components](#15-dependency-injection-in-components)
16. [JavaScript interop](#16-javascript-interop)
17. [Error handling and error boundaries](#17-error-handling-and-error-boundaries)
18. [Authentication and authorization in Blazor](#18-authentication-and-authorization-in-blazor)
19. [QuickGrid](#19-quickgrid)
20. [Virtualization](#20-virtualization)
21. [CSS isolation](#21-css-isolation)
22. [Blazor WebAssembly standalone](#22-blazor-webassembly-standalone)
23. [Testing components with bUnit](#23-testing-components-with-bunit)

**Part II: Native and desktop UI**

24. [.NET MAUI](#24-net-maui)
25. [MVVM with the CommunityToolkit.Mvvm](#25-mvvm-with-the-communitytoolkitmvvm)
26. [Blazor Hybrid](#26-blazor-hybrid)
27. [WPF](#27-wpf)
28. [Windows Forms](#28-windows-forms)
29. [Avalonia UI and Uno Platform](#29-avalonia-ui-and-uno-platform)

**Part III: Choosing, comparing, reference**

30. [Choosing a UI stack](#30-choosing-a-ui-stack)
31. [Java comparison](#31-java-comparison)
32. [Legacy you will still see](#32-legacy-you-will-still-see)
33. [Best practices](#33-best-practices)
34. [Common pitfalls](#34-common-pitfalls)
35. [Cheat sheet](#35-cheat-sheet)
36. [Official references](#36-official-references)

---

## 1. The .NET UI landscape

| Framework | Runs on | UI is written in | Rendering | Status (Dec 2026) |
|---|---|---|---|---|
| **Blazor** (Web App) | Any browser; code runs on the server, in the browser (WebAssembly), or both | Razor components (`.razor`: HTML + C#) | HTML in the browser DOM | Microsoft's main web UI framework, ships with ASP.NET Core |
| **Blazor WebAssembly standalone** | Any browser, static hosting | Razor components | HTML; .NET runtime compiled to WebAssembly | Part of ASP.NET Core |
| **.NET MAUI** | Android, iOS, macOS (Mac Catalyst), Windows | XAML or C# markup, MVVM | Native platform controls | Microsoft, successor of Xamarin.Forms |
| **Blazor Hybrid** | Same as MAUI, plus WPF and WinForms | Razor components inside a native app | HTML in a local `WebView`, .NET runs natively | Part of MAUI / ASP.NET Core |
| **WPF** | Windows only | XAML, MVVM | DirectX, own controls | Mature, maintained, open source |
| **WinForms** | Windows only | C# + visual designer | Win32/GDI+ controls | Mature, maintained, open source |
| **Avalonia UI** | Windows, macOS, Linux, iOS, Android, browser | XAML (WPF-like), MVVM | Own renderer (Skia) | Open source, community/company backed |
| **Uno Platform** | Windows, macOS, Linux, iOS, Android, browser | WinUI XAML or C# markup | Native or Skia | Open source, company backed |
| **WinUI 3** (Windows App SDK) | Windows 10/11 | XAML | Native Windows | Microsoft, the modern Windows-only stack |

Two questions decide most choices:

1. **Is it a web app?** Then Blazor (or a JavaScript framework with an ASP.NET Core API, see [guide 07](07-aspnet-core.md)).
2. **Must it be a native installed app?** Then MAUI (mobile first), WPF/WinForms (Windows desktop, often existing apps), or Avalonia/Uno (desktop on Linux too, or a single code base everywhere). [Section 30](#30-choosing-a-ui-stack) has the full decision table.

---

## 2. Blazor fundamentals

### Components and the render tree

A **component** is a C# class that implements `IComponent`. In practice you write a **Razor component**: a `.razor` file that mixes HTML markup and C#. The Razor compiler turns the file into a class that derives from `ComponentBase` and overrides `BuildRenderTree`. When the component renders, it does not produce an HTML string; it produces a **render tree**, a compact list of "open element", "add attribute", "add text" instructions. Blazor compares the new tree with the previous one (a **diff**) and applies only the changes to the real page. This is the same idea as React's virtual DOM.

You can write the render tree by hand. That is rare in applications, but it shows exactly what Razor generates. The class below is a complete component, and `HtmlRenderer` (in `Microsoft.AspNetCore.Components.Web`) renders it to an HTML string outside any web server. `HtmlRenderer` is also useful in real code, for example to render email bodies from components.

```csharp
// file: render/render.cs
#:package Microsoft.AspNetCore.Components.Web@11.0.0
#:package Microsoft.Extensions.Logging@11.0.0
using Microsoft.AspNetCore.Components;
using Microsoft.AspNetCore.Components.Rendering;
using Microsoft.AspNetCore.Components.Web;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

var services = new ServiceCollection().AddLogging().BuildServiceProvider();
await using var renderer = new HtmlRenderer(services, services.GetRequiredService<ILoggerFactory>());

// Components may only be touched on the renderer's dispatcher (its "UI thread").
var html = await renderer.Dispatcher.InvokeAsync(async () =>
{
    var parameters = ParameterView.FromDictionary(new Dictionary<string, object?>
    {
        [nameof(Greeting.Name)] = "Ada <admin>",
        [nameof(Greeting.Items)] = new[] { "keyboard", "mouse" },
    });
    var output = await renderer.RenderComponentAsync<Greeting>(parameters);
    return output.ToHtmlString();
});
Console.WriteLine(html);

// What the Razor compiler generates from:
//   <p class="greeting">Hello, @Name</p>
//   <ul>@foreach (var item in Items) { <li>@item</li> }</ul>
class Greeting : ComponentBase
{
    [Parameter] public string Name { get; set; } = "";
    [Parameter] public string[] Items { get; set; } = [];

    protected override void BuildRenderTree(RenderTreeBuilder builder)
    {
        builder.OpenElement(0, "p");
        builder.AddAttribute(1, "class", "greeting");
        builder.AddContent(2, "Hello, ");
        builder.AddContent(3, Name);          // text is HTML-encoded automatically
        builder.CloseElement();
        builder.OpenElement(4, "ul");
        foreach (var item in Items)
        {
            builder.OpenElement(5, "li");      // same sequence number in every loop pass
            builder.AddContent(6, item);
            builder.CloseElement();
        }
        builder.CloseElement();
    }
}
```

```console
$ cd render
$ dotnet run render.cs
<p class="greeting">Hello, Ada &lt;admin&gt;</p><ul><li>keyboard</li><li>mouse</li></ul>
```

Three things to notice:

- **Text is encoded.** `Ada <admin>` became `Ada &lt;admin&gt;`. Razor never injects raw HTML unless you ask for it with `MarkupString` (then *you* are responsible for XSS safety).
- **Sequence numbers are fixed per source line**, not per loop iteration. The diff algorithm uses them to match old and new nodes. This is why hand-written render trees must use literal numbers, and why Razor is the normal way to write components.
- **Rendering happens on a dispatcher.** Each renderer has a synchronization context. In interactive code you call `InvokeAsync(...)` when you change component state from another thread (a timer, a message from a background service), the same rule as `Dispatcher.Invoke` in WPF or `runOnUiThread` on Android.

### Hosting models and render modes in one picture

Blazor separates *what a component is* from *where it runs*. The same `Counter.razor` can run in four ways, called **render modes**:

| Render mode | Where C# runs | How the browser gets updates | Interactive? |
|---|---|---|---|
| **Static server-side rendering (static SSR)** | Server, once per request | Normal HTTP response with HTML | No: no event handlers; links and forms are plain HTTP |
| **Interactive Server** | Server, in a long-lived *circuit* | Diffs over a WebSocket (SignalR) | Yes |
| **Interactive WebAssembly** | Browser, on the .NET WebAssembly runtime | Directly in the page | Yes |
| **Interactive Auto** | Server first, then WebAssembly once it is downloaded and cached | SignalR first, then local | Yes |

A **Blazor Web App** (the default template since .NET 8) can mix all four in one application: static pages for content, an interactive server component for a live dashboard, a WebAssembly component for an offline-capable editor. Before .NET 8 you picked one *hosting model* for the whole app ("Blazor Server" or "Blazor WebAssembly"); you will still see those names in older code ([section 32](#32-legacy-you-will-still-see)).

**Prerendering** ties the modes together: by default, interactive components are first rendered to HTML on the server (exactly like static SSR) so the user sees content immediately, and then they become interactive when the circuit connects or the WebAssembly runtime starts. Prerendering is why `OnInitializedAsync` can run twice, a classic surprise covered in [section 14](#14-state-management-and-persisting-prerendered-state).

| Java world | Closest .NET equivalent |
|---|---|
| JSF / Facelets, Thymeleaf (server-rendered templates) | Blazor static SSR (or Razor Pages/MVC) |
| Vaadin Flow (server-side Java components, UI state on the server, WebSocket updates) | Blazor Interactive Server, almost one to one |
| GWT / TeaVM / J2CL (Java compiled for the browser) | Blazor WebAssembly |

---

## 3. The Blazor Web App template and project layout

### Creating an app

```console
$ rm -rf template-demo
$ dotnet new blazor -o template-demo --interactivity Auto --empty
The template "Blazor Web App" was created successfully.
This template contains technologies from parties other than Microsoft, see https://aka.ms/aspnetcore/11.0-third-party-notices for details.

Processing post-creation actions...
Restoring <any>
...
Restore succeeded.
$ find template-demo -type f -not -path '*/obj/*' | sort
template-demo/template-demo.Client/Program.cs
template-demo/template-demo.Client/_Imports.razor
template-demo/template-demo.Client/template-demo.Client.csproj
template-demo/template-demo.sln
template-demo/template-demo/Components/App.razor
template-demo/template-demo/Components/Layout/MainLayout.razor
template-demo/template-demo/Components/Layout/MainLayout.razor.css
template-demo/template-demo/Components/Layout/ReconnectModal.razor
template-demo/template-demo/Components/Layout/ReconnectModal.razor.css
template-demo/template-demo/Components/Layout/ReconnectModal.razor.js
template-demo/template-demo/Components/Pages/Error.razor
template-demo/template-demo/Components/Pages/Home.razor
template-demo/template-demo/Components/Pages/NotFound.razor
template-demo/template-demo/Components/Routes.razor
template-demo/template-demo/Components/_Imports.razor
template-demo/template-demo/Program.cs
template-demo/template-demo/Properties/launchSettings.json
template-demo/template-demo/appsettings.Development.json
template-demo/template-demo/appsettings.json
template-demo/template-demo/template-demo.csproj
template-demo/template-demo/wwwroot/app.css
```

The useful options of `dotnet new blazor`:

| Option | Values | Effect |
|---|---|---|
| `--interactivity` / `-int` | `None`, `Server` (default), `WebAssembly`, `Auto` | Which interactive render modes are wired up. `WebAssembly` and `Auto` add a second project, `*.Client` |
| `--all-interactive` / `-ai` | flag | Apply the render mode to the whole app (on `<Routes>`), instead of per page |
| `--empty` / `-e` | flag | No sample pages, no Bootstrap |
| `--auth Individual` | | Adds ASP.NET Core Identity pages (login, register, passkeys) with EF Core + SQLite |
| `-f net10.0` | | Target .NET 10 LTS instead |

With `--interactivity Auto` or `WebAssembly` the solution has two projects:

```text
template-demo/
├── template-demo/                 # server project (Microsoft.NET.Sdk.Web)
│   ├── Program.cs
│   ├── Components/
│   │   ├── App.razor              # the HTML document: <head>, <body>, scripts
│   │   ├── Routes.razor           # the Router
│   │   ├── _Imports.razor         # @using lines for every .razor file below it
│   │   ├── Layout/MainLayout.razor, ReconnectModal.razor (+ .css, .js)
│   │   └── Pages/Home.razor, Error.razor, NotFound.razor
│   └── wwwroot/app.css
└── template-demo.Client/          # WebAssembly project (Microsoft.NET.Sdk.BlazorWebAssembly)
    ├── Program.cs                 # WebAssemblyHostBuilder
    ├── _Imports.razor
    └── Pages/ (components that must be able to run in the browser)
```

**Rule:** a component that may run in WebAssembly (render mode `InteractiveWebAssembly` or `InteractiveAuto`) must live in the `.Client` project (or a Razor class library it references), because only that assembly is downloaded to the browser. Static and Interactive Server components can live in either project. The server project references the client project, never the other way round, so anything the browser needs (DTOs, shared interfaces) also goes into the client project or a shared library.

### The orders UI used in this guide

The rest of the Blazor part builds one application, `OrdersUi`, with the same orders domain as the rest of the series. It is written by hand (no template) so that every file is shown. The layout is minimal and has no CSS framework, so the HTML in the `curl` outputs stays short.

```xml
<!-- file: orders-ui/OrdersUi.Client/OrdersUi.Client.csproj -->
<Project Sdk="Microsoft.NET.Sdk.BlazorWebAssembly">

  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <NoDefaultLaunchSettingsFile>true</NoDefaultLaunchSettingsFile>
    <StaticWebAssetProjectMode>Default</StaticWebAssetProjectMode>
    <BlazorDisableThrowNavigationException>true</BlazorDisableThrowNavigationException>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.Components.WebAssembly" Version="11.0.0" />
  </ItemGroup>

</Project>
```

`StaticWebAssetProjectMode=Default` lets the server project serve the client's static files. `BlazorDisableThrowNavigationException=true` (new in .NET 10, set by the template) changes how `NavigationManager.NavigateTo` behaves during static SSR; [section 12](#12-routing-and-navigation) explains it.

The client project holds the domain types, because WebAssembly components need them in the browser:

```csharp
// file: orders-ui/OrdersUi.Client/Orders/Model.cs
namespace Orders;

public enum OrderStatus { New, Paid, Shipped, Cancelled }

public sealed record OrderItem(string Sku, int Quantity, decimal UnitPrice)
{
    public decimal LineTotal => Quantity * UnitPrice;
}

public sealed record Order(
    Guid Id, int Number, string Customer, OrderStatus Status, DateOnly PlacedOn,
    IReadOnlyList<OrderItem> Items)
{
    public decimal Total => Items.Sum(i => i.LineTotal);
}

public sealed record OrderItemRequest(string Sku, int Quantity, decimal UnitPrice);
public sealed record CreateOrderRequest(string Customer, List<OrderItemRequest> Items);

/// <summary>The port the UI depends on. The server and the browser provide different implementations.</summary>
public interface IOrderRepository
{
    Task<IReadOnlyList<Order>> ListAsync(CancellationToken ct = default);
    Task<Order?> FindAsync(int number, CancellationToken ct = default);
    Task<Order> PlaceAsync(CreateOrderRequest request, CancellationToken ct = default);
}
```

In the browser, data must come over HTTP, so the client project implements the interface with `HttpClient`:

```csharp
// file: orders-ui/OrdersUi.Client/Orders/HttpOrderRepository.cs
using System.Net.Http.Json;

namespace Orders;

public sealed class HttpOrderRepository(HttpClient http) : IOrderRepository
{
    public async Task<IReadOnlyList<Order>> ListAsync(CancellationToken ct = default) =>
        await http.GetFromJsonAsync<List<Order>>("api/orders", ct) ?? [];

    public Task<Order?> FindAsync(int number, CancellationToken ct = default) =>
        http.GetFromJsonAsync<Order?>($"api/orders/{number}", ct);

    public async Task<Order> PlaceAsync(CreateOrderRequest request, CancellationToken ct = default)
    {
        var response = await http.PostAsJsonAsync("api/orders", request, ct);
        response.EnsureSuccessStatusCode();
        return (await response.Content.ReadFromJsonAsync<Order>(ct))!;
    }
}
```

```csharp
// file: orders-ui/OrdersUi.Client/Program.cs
using Microsoft.AspNetCore.Components.WebAssembly.Hosting;
using Orders;

var builder = WebAssemblyHostBuilder.CreateDefault(args);

// In the browser the "server" is the origin the page came from.
builder.Services.AddScoped(_ => new HttpClient { BaseAddress = new Uri(builder.HostEnvironment.BaseAddress) });
builder.Services.AddScoped<IOrderRepository, HttpOrderRepository>();

await builder.Build().RunAsync();
```

```razor
@* file: orders-ui/OrdersUi.Client/_Imports.razor *@
@using System.Net.Http
@using System.Net.Http.Json
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.AspNetCore.Components.Routing
@using Microsoft.AspNetCore.Components.Web
@using static Microsoft.AspNetCore.Components.Web.RenderMode
@using Microsoft.AspNetCore.Components.Web.Virtualization
@using Microsoft.JSInterop
@using OrdersUi.Client
@using Orders
```

The server project references the client project and the package that serves WebAssembly components:

```xml
<!-- file: orders-ui/OrdersUi/OrdersUi.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <BlazorDisableThrowNavigationException>true</BlazorDisableThrowNavigationException>
  </PropertyGroup>

  <ItemGroup>
    <ProjectReference Include="..\OrdersUi.Client\OrdersUi.Client.csproj" />
    <PackageReference Include="Microsoft.AspNetCore.Components.WebAssembly.Server" Version="11.0.0" />
    <PackageReference Include="Microsoft.AspNetCore.Components.QuickGrid" Version="11.0.0" />
  </ItemGroup>

</Project>
```

On the server the repository is a simple in-memory store with 40 deterministic sample orders:

```csharp
// file: orders-ui/OrdersUi/Orders/InMemoryOrderRepository.cs
namespace Orders;

public sealed class InMemoryOrderRepository : IOrderRepository
{
    private static readonly string[] Customers = ["Ada", "Grace", "Linus", "Barbara", "Alan", "Margaret"];
    private static readonly string[] Skus = ["KB-01", "MS-02", "MON-27", "USB-C", "DOCK-9"];
    private readonly List<Order> _orders = [];
    private readonly Lock _lock = new();

    public InMemoryOrderRepository()
    {
        var random = new Random(7);                       // fixed seed: same data every run
        for (var n = 1; n <= 40; n++)
        {
            var items = Enumerable.Range(0, random.Next(1, 4))
                .Select(_ => new OrderItem(Skus[random.Next(Skus.Length)], random.Next(1, 5), random.Next(5, 300)))
                .ToList();
            _orders.Add(new Order(
                Guid.Parse($"00000000-0000-0000-0000-{n:D12}"), 1000 + n,
                Customers[random.Next(Customers.Length)], (OrderStatus)random.Next(4),
                new DateOnly(2026, 10, 1).AddDays(n), items));
        }
    }

    public Task<IReadOnlyList<Order>> ListAsync(CancellationToken ct = default)
    {
        lock (_lock) return Task.FromResult<IReadOnlyList<Order>>(_orders.ToList());
    }

    public Task<Order?> FindAsync(int number, CancellationToken ct = default)
    {
        lock (_lock) return Task.FromResult(_orders.FirstOrDefault(o => o.Number == number));
    }

    public Task<Order> PlaceAsync(CreateOrderRequest request, CancellationToken ct = default)
    {
        lock (_lock)
        {
            var number = _orders.Max(o => o.Number) + 1;
            var order = new Order(Guid.CreateVersion7(), number, request.Customer, OrderStatus.New,
                new DateOnly(2026, 12, 8),
                request.Items.Select(i => new OrderItem(i.Sku, i.Quantity, i.UnitPrice)).ToList());
            _orders.Add(order);
            return Task.FromResult(order);
        }
    }
}
```

`Program.cs` registers Razor components with both interactive render modes, maps them, and adds a small JSON API that the WebAssembly side calls:

```csharp
// file: orders-ui/OrdersUi/Program.cs
using Orders;
using OrdersUi.Components;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddRazorComponents()              // static SSR
    .AddInteractiveServerComponents()              // + Interactive Server (SignalR circuits)
    .AddInteractiveWebAssemblyComponents();        // + Interactive WebAssembly
builder.Services.AddSingleton<IOrderRepository, InMemoryOrderRepository>();
builder.Services.AddValidation();                  // nested form validation, section 11

var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/error", createScopeForErrors: true);
}
app.UseStatusCodePagesWithReExecute("/not-found", createScopeForStatusCodePages: true);

app.MapStaticAssets();                             // wwwroot + _framework/blazor.web.js, fingerprinted

var api = app.MapGroup("/api/orders");
api.MapGet("/", (IOrderRepository repo, CancellationToken ct) => repo.ListAsync(ct));
api.MapGet("/{number:int}", async (int number, IOrderRepository repo, CancellationToken ct) =>
    await repo.FindAsync(number, ct) is { } order ? Results.Ok(order) : Results.NotFound());
api.MapPost("/", async (CreateOrderRequest request, IOrderRepository repo, CancellationToken ct) =>
{
    var order = await repo.PlaceAsync(request, ct);
    return Results.Created($"/api/orders/{order.Number}", order);
});

app.MapRazorComponents<App>()                      // App.razor is the root component
    .AddInteractiveServerRenderMode()
    .AddInteractiveWebAssemblyRenderMode()
    .AddAdditionalAssemblies(typeof(OrdersUi.Client._Imports).Assembly);  // find @page components there too

app.Run();

public partial class Program;                      // lets tests reference the entry point
```

The template also calls `app.UseHttpsRedirection()` and `app.UseHsts()`; they are left out here because the demo listens on plain HTTP. Note what is *not* there: since .NET 11 the template no longer calls `app.UseAntiforgery()`. Forms are still protected against cross-site request forgery (CSRF); the check now happens automatically ([section 5](#5-streaming-rendering-enhanced-navigation-and-enhanced-forms) shows it). On .NET 8–10 you must keep `app.UseAntiforgery()` after `UseRouting`/`UseAuthentication`.

`App.razor` is the whole HTML document. It is always rendered statically; it only *contains* interactive parts.

```razor
@* file: orders-ui/OrdersUi/Components/App.razor *@
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <BasePath />
    <ResourcePreloader />
    <link rel="stylesheet" href="@Assets["OrdersUi.styles.css"]" />
    <ImportMap />
    <HeadOutlet />
</head>
<body>
    <Routes />
    <script src="@Assets["_framework/blazor.web.js"]"></script>
</body>
</html>
```

| Element | Purpose |
|---|---|
| `<BasePath />` | Renders `<base href="/">` from the app's path base (new in .NET 11; older apps write the tag by hand) |
| `<ResourcePreloader />` | Emits preload hints for WebAssembly framework files (.NET 10) |
| `@Assets["..."]` | Resolves the *fingerprinted* URL of a static file (`app.k0efxlh1wi.css`), so browsers can cache it forever |
| `<ImportMap />` | Emits a JavaScript import map that maps module names to fingerprinted files |
| `<HeadOutlet />` | Where `<PageTitle>` and `<HeadContent>` from pages end up |
| `<Routes />` | The router (next file) |
| `blazor.web.js` | The client script: enhanced navigation, streaming, starting circuits and WebAssembly |

```razor
@* file: orders-ui/OrdersUi/Components/Routes.razor *@
<Router AppAssembly="typeof(Program).Assembly"
        AdditionalAssemblies="[typeof(OrdersUi.Client._Imports).Assembly]"
        NotFoundPage="typeof(Pages.NotFound)">
    <Found Context="routeData">
        <RouteView RouteData="routeData" DefaultLayout="typeof(Layout.MainLayout)" />
        <FocusOnNavigate RouteData="routeData" Selector="h1" />
    </Found>
</Router>
```

```razor
@* file: orders-ui/OrdersUi/Components/_Imports.razor *@
@using System.Net.Http
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.AspNetCore.Components.Routing
@using Microsoft.AspNetCore.Components.Web
@using static Microsoft.AspNetCore.Components.Web.RenderMode
@using Microsoft.AspNetCore.Components.Web.Virtualization
@using Microsoft.AspNetCore.Components.QuickGrid
@using Microsoft.JSInterop
@using OrdersUi
@using OrdersUi.Client
@using OrdersUi.Components
@using OrdersUi.Components.Layout
@using Orders
```

```razor
@* file: orders-ui/OrdersUi/Components/Layout/MainLayout.razor *@
@inherits LayoutComponentBase

<nav><a href="">Home</a> | <a href="orders">Orders</a></nav>
<main>
@Body
</main>
```

```razor
@* file: orders-ui/OrdersUi/Components/Pages/Home.razor *@
@page "/"

<PageTitle>Orders UI</PageTitle>

<h1>Orders UI</h1>
<p>Rendered by: @RendererInfo.Name, interactive: @RendererInfo.IsInteractive</p>
```

```razor
@* file: orders-ui/OrdersUi/Components/Pages/NotFound.razor *@
@page "/not-found"

<h1>Not found</h1>
<p>There is no page at this address.</p>
```

Now run it. `dotnet run` builds both projects; `--urls` binds the port. The first `curl` waits until the server answers and prints the status code; the next ones print the HTML, and `sed` keeps only the `<main>` element so the output stays readable:

```console
$ cd orders-ui/OrdersUi
$ dotnet build -v q 2>&1 | grep -E "Warn|Error"
    0 Warning(s)
    0 Error(s)
$ dotnet run --no-build --urls http://127.0.0.1:51100 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51100/
200
$ curl -s http://127.0.0.1:51100/ | sed -n '/<main>/,/<\/main>/p'
<main>

<h1>Orders UI</h1>
<p>Rendered by: Static, interactive: False</p></main>
$ curl -s http://127.0.0.1:51100/ | grep -o '<title>.*</title>\|<base[^>]*>'
<base href="/" />
<title>Orders UI</title>
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51100/no-such-page
404
$ curl -s http://127.0.0.1:51100/no-such-page | sed -n '/<main>/,/<\/main>/p'
<main><h1>Not found</h1>
<p>There is no page at this address.</p></main>
```

The home page has no render mode, so it is **static SSR**: `RendererInfo.Name` is `Static` and nothing on it reacts to clicks. That is the default in a Blazor Web App. The unknown URL returned a real HTTP 404 with the `NotFound` page as its body, thanks to `NotFoundPage` on the router (.NET 10+) and `UseStatusCodePagesWithReExecute`.

---

## 4. Render modes

### Applying a render mode

A render mode is applied in one of three places:

| Where | Syntax | Effect |
|---|---|---|
| On a component **instance** | `<Counter @rendermode="InteractiveServer" />` | Only this instance is interactive |
| On a component **definition** | `@rendermode InteractiveWebAssembly` at the top of the `.razor` file | Every use of the component is interactive (common for pages) |
| On the whole app | `<Routes @rendermode="InteractiveServer" />` and `<HeadOutlet @rendermode="InteractiveServer" />` in `App.razor` | Every page is interactive ("global interactivity", the `--all-interactive` template option) |

`InteractiveServer`, `InteractiveWebAssembly` and `InteractiveAuto` are static properties of the `RenderMode` class, imported with `@using static Microsoft.AspNetCore.Components.Web.RenderMode` in `_Imports.razor`. Each one is an instance of a render-mode class (`InteractiveServerRenderMode` and so on), so you can also write `new InteractiveServerRenderMode(prerender: false)` to turn prerendering off.

Here is a counter that reports where it runs. It lives in the client project so that it can run in WebAssembly too:

```razor
@* file: orders-ui/OrdersUi.Client/Components/Counter.razor *@
<div class="counter">
    <p>@Label: count=@count, renderer=@RendererInfo.Name, interactive=@RendererInfo.IsInteractive, assigned=@(AssignedRenderMode?.GetType().Name ?? "none")</p>
    <button @onclick="Increment">+1</button>
</div>

@code {
    [Parameter] public string Label { get; set; } = "";

    private int count;

    private void Increment() => count++;
}
```

`RendererInfo` (since .NET 9) tells you where the component is running *right now*: `Name` is `Static`, `Server`, `WebAssembly` or `WebView` (Blazor Hybrid), and `IsInteractive` says whether events work. `AssignedRenderMode` is the render mode the component *was given*, or `null` if none. During prerendering the two disagree: the component is assigned an interactive mode but runs statically, which is a good moment to show a "loading" state or disable buttons.

A page that uses the same counter five times:

```razor
@* file: orders-ui/OrdersUi/Components/Pages/RenderModes.razor *@
@page "/render-modes"
@using OrdersUi.Client.Components

<h1>Render modes</h1>

<Counter Label="static" />
<Counter Label="server" @rendermode="InteractiveServer" />
<Counter Label="wasm" @rendermode="InteractiveWebAssembly" />
<Counter Label="auto" @rendermode="InteractiveAuto" />
<Counter Label="server-no-prerender" @rendermode="new InteractiveServerRenderMode(prerender: false)" />
```

```console
$ cd orders-ui/OrdersUi
$ dotnet run --urls http://127.0.0.1:51101 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51101/render-modes
200
$ curl -s http://127.0.0.1:51101/render-modes | sed -n '/<main>/,/<\/main>/p' | sed -E 's/"(descriptor|prerenderId|locationHash)":"[^"]*"/"\1":"…"/g'
<main><h1>Render modes</h1>

<div class="counter"><p>static: count=0, renderer=Static, interactive=False, assigned=none</p>
    <button>&#x2B;1</button></div>
<!--Blazor-Configuration:eyJ3ZWJBc3NlbWJseSI6eyJlbnZpcm9ubWVudE5hbWUiOiJQcm9kdWN0aW9uIiwiZW52aXJvbm1lbnRWYXJpYWJsZXMiOnt9fSwic2VydmVyIjp7fSwic3NyIjp7fX0=--><!--Blazor:{"type":"server","prerenderId":"…","key":{"locationHash":"…","formattedComponentKey":""},"sequence":0,"descriptor":"…"}--><div class="counter"><p>server: count=0, renderer=Static, interactive=False, assigned=InteractiveServerRenderMode</p>
    <button>&#x2B;1</button></div><!--Blazor:{"prerenderId":"…"}-->
<!--Blazor:{"type":"webassembly","prerenderId":"…","key":{"locationHash":"…","formattedComponentKey":""},"assembly":"OrdersUi.Client","typeName":"OrdersUi.Client.Components.Counter","parameterDefinitions":"W3sibmFtZSI6IkxhYmVsIiwidHlwZU5hbWUiOiJTeXN0ZW0uU3RyaW5nIiwiYXNzZW1ibHkiOiJTeXN0ZW0uUHJpdmF0ZS5Db3JlTGliIn1d","parameterValues":"WyJ3YXNtIl0="}--><div class="counter"><p>wasm: count=0, renderer=Static, interactive=False, assigned=InteractiveWebAssemblyRenderMode</p>
    <button>&#x2B;1</button></div><!--Blazor:{"prerenderId":"…"}-->
<!--Blazor:{"type":"auto","prerenderId":"…","key":{"locationHash":"…","formattedComponentKey":""},"sequence":1,"descriptor":"…","assembly":"OrdersUi.Client","typeName":"OrdersUi.Client.Components.Counter","parameterDefinitions":"W3sibmFtZSI6IkxhYmVsIiwidHlwZU5hbWUiOiJTeXN0ZW0uU3RyaW5nIiwiYXNzZW1ibHkiOiJTeXN0ZW0uUHJpdmF0ZS5Db3JlTGliIn1d","parameterValues":"WyJhdXRvIl0="}--><div class="counter"><p>auto: count=0, renderer=Static, interactive=False, assigned=InteractiveAutoRenderMode</p>
    <button>&#x2B;1</button></div><!--Blazor:{"prerenderId":"…"}-->
<!--Blazor:{"type":"server","key":{"locationHash":"…","formattedComponentKey":""},"sequence":2,"descriptor":"…"}--></main>
$ echo W3sibmFtZSI6IkxhYmVsIiwidHlwZU5hbWUiOiJTeXN0ZW0uU3RyaW5nIiwiYXNzZW1ibHkiOiJTeXN0ZW0uUHJpdmF0ZS5Db3JlTGliIn1d | base64 -d; echo
[{"name":"Label","typeName":"System.String","assembly":"System.Private.CoreLib"}]
$ echo WyJ3YXNtIl0= | base64 -d; echo
["wasm"]
```

(The second `sed` replaces long random values with `…` so the output fits on screen.) Read the HTML from top to bottom:

- The **static** counter is plain HTML. The `<button>` has no `onclick` attribute: in static SSR there is nothing that could handle the click.
- Each **interactive** counter is *prerendered*: its HTML is there, it reports `renderer=Static, interactive=False`, but `assigned` already names the interactive mode. Around it are two HTML comments, `<!--Blazor:{...}-->`, the **component markers**. When `blazor.web.js` starts, it finds the markers and replaces the static HTML with a live component.
- A **server** marker carries a `descriptor`: the component type and parameters, encrypted and signed with ASP.NET Core Data Protection. The browser sends it back when it opens the circuit. The server only starts components that it rendered itself, so a user cannot ask the server to run an arbitrary component.
- A **WebAssembly** marker is not secret: it names the assembly and type, and the parameters are plain Base64 JSON (decoded above). Everything sent to WebAssembly is visible to the user, so never put secrets in parameters of WebAssembly components.
- An **auto** marker has both the server descriptor *and* the WebAssembly data, because the browser makes the decision.
- The **server-no-prerender** counter has a marker but no HTML: the user sees nothing in that spot until the circuit is up.
- The `Blazor-Configuration` comment is Base64 JSON too (`{"webAssembly":{"environmentName":"Production",...}}`): the server tells the WebAssembly runtime which environment it runs in.

### What happens after the page loads

| Mode | What the browser does next | Cost |
|---|---|---|
| Interactive Server | Opens a WebSocket to `/_blazor` (SignalR). The server creates a **circuit**: an in-memory object that holds the components, their state and a DI scope. Each click goes to the server; the server sends back a render-tree diff | Server memory per connected user, a network round trip on every interaction, sticky sessions when scaled out |
| Interactive WebAssembly | Downloads `_framework/dotnet.js`, the .NET runtime (`dotnet.native.wasm`) and the app's assemblies, then runs the component in the browser | First load of a few MB (cached afterwards), no server resources, data only through HTTP APIs |
| Interactive Auto | First visit: like Server, while the WebAssembly files download in the background. Later visits (files cached): like WebAssembly | Two code paths: the component must work with server-side *and* browser-side services |

The Auto decision is made **per component, when it starts**. A component that started on the server stays on the server until the page is reloaded.

### Interactive Server details

- A circuit lives as long as the connection. When the connection drops, the client tries to reconnect (the template's `ReconnectModal` component shows the progress). After `DisconnectedCircuitRetentionPeriod` (3 minutes by default) the server discards the circuit and its state. Since .NET 10 a circuit can be **paused** and its state persisted, so a user who comes back later gets their state back (`Blazor.pauseCircuit()` in JavaScript). .NET 11 adds `Circuit.RequestCircuitPauseAsync` on the server and the opt-in `Microsoft.AspNetCore.Components.Server.AutoPause` package, which pauses circuits of hidden browser tabs.
- Options are set with `AddInteractiveServerComponents(o => ...)`: `DisconnectedCircuitMaxRetained`, `DisconnectedCircuitRetentionPeriod`, `JSInteropDefaultCallTimeout`, `MaxBufferedUnacknowledgedRenderBatches`, `DetailedErrors`.
- Behind a load balancer you need **sticky sessions** (session affinity), because the circuit lives in the memory of one server. Azure SignalR Service handles this for you.
- The code runs on the server, so components can use EF Core, the file system or secrets directly. That is the main reason to choose Server.
- Each circuit is a **DI scope** that lives as long as the circuit. A "scoped" service in Interactive Server is therefore per *user session*, not per HTTP request. A scoped `DbContext` would live for hours; use `IDbContextFactory` instead ([section 15](#15-dependency-injection-in-components)).

### Interactive WebAssembly details

- The .NET runtime in the browser interprets IL by default. Optional **AOT compilation** to WebAssembly (`<RunAOTCompilation>true</RunAOTCompilation>`) makes CPU-heavy code much faster, but it needs the `wasm-tools` workload and makes the download bigger. **Trimming** is on by default when you publish.
- Everything runs in the browser sandbox: no direct database, no file system, and only one thread unless you opt into multithreading. Data comes from HTTP APIs, so each WebAssembly feature needs a server endpoint (`/api/orders` in this app).
- Since .NET 11, `IHostedService` registrations run in WebAssembly and environment variables are available through `IConfiguration`.

### Rules at render-mode boundaries

1. **Parameters that cross into an interactive component must be serializable.** The static parent renders on the server; the interactive child is created again in the circuit or in the browser, from serialized parameters (the Base64 JSON shown above). Simple values, records and collections are fine; delegates, `RenderFragment` child content and services are not.
2. **You cannot switch modes inside an interactive tree.** A child of an Interactive Server component cannot be `InteractiveWebAssembly`. Children inherit the parent's mode.
3. **A WebAssembly or Auto component must be in an assembly the browser loads** (the `.Client` project or a library it references).

Rule 1 used to bite everyone who passed child content to an interactive component, because `RenderFragment` is a delegate. **.NET 11 relaxed it** (observed with 11.0.0, tracked in dotnet/aspnetcore issue 52768): the static side now *runs* the fragment and serializes the resulting markup. Delegates such as `Action` or `EventCallback` still cannot cross. This panel takes both:

```razor
@* file: orders-ui/OrdersUi.Client/Components/Panel.razor *@
<section class="panel">
    @ChildContent
    @if (OnClose is not null)
    {
        <button @onclick="OnClose">Close</button>
    }
</section>

@code {
    [Parameter] public RenderFragment? ChildContent { get; set; }
    [Parameter] public Action? OnClose { get; set; }
}
```

```razor
@* file: orders-ui/OrdersUi/Components/Pages/BoundaryFragment.razor *@
@page "/boundary-fragment"
@using OrdersUi.Client.Components

<Panel @rendermode="InteractiveWebAssembly">
    <p>Some content, 6 x 7 = @(6 * 7)</p>
    <button @onclick="@(() => Console.WriteLine("clicked"))">Inner button</button>
</Panel>
```

The page that `UseExceptionHandler("/error")` shows in production (the template's version also shows the request ID):

```razor
@* file: orders-ui/OrdersUi/Components/Pages/Error.razor *@
@page "/error"

<h1>Error</h1>
<p>An error occurred while processing your request.</p>
```

```razor
@* file: orders-ui/OrdersUi/Components/Pages/BoundaryError.razor *@
@page "/boundary-error"
@using OrdersUi.Client.Components

<Panel @rendermode="InteractiveServer" OnClose="@(() => Console.WriteLine("closed"))" />
```

```console
$ cd orders-ui/OrdersUi
$ dotnet run --urls http://127.0.0.1:51102 > server.log 2>&1 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51102/boundary-fragment
200
$ curl -s http://127.0.0.1:51102/boundary-fragment | grep -o '"parameter[A-Za-z]*":"[^"]*"' | cut -d'"' -f4 | while read -r b64; do echo "$b64" | base64 -d; echo; done
[{"name":"ChildContent","typeName":"Microsoft.AspNetCore.Components.SerializedRenderFragment","assembly":"Microsoft.AspNetCore.Components.Endpoints"}]
[{"nodes":[{"type":"element","tag":"p","children":[{"type":"text","content":"Some content, 6 x 7 = "},{"type":"text","content":"42"}]},{"type":"markup","content":"\n    "},{"type":"element","tag":"button","children":[{"type":"text","content":"Inner button"}]}]}]
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51102/boundary-error
500
$ grep -o "System.InvalidOperationException: .*" server.log
System.InvalidOperationException: Cannot pass the parameter 'OnClose' to component 'Panel' with rendermode 'InteractiveServerRenderMode'. This is because the parameter is of the delegate type 'System.Action', which is arbitrary code and cannot be serialized.
```

What the experiment shows:

- The child content arrived in the browser as a **serialized tree of static nodes** (`SerializedRenderFragment`). The expression `@(6 * 7)` was evaluated on the server. The inner button's `@onclick` handler is **gone**: the fragment is HTML only. If the child content must be interactive, put it in its own component inside the interactive component, or make the parent interactive too.
- A real delegate (`Action OnClose`) still fails, during the static render, with an `InvalidOperationException` and HTTP 500. On .NET 8–10 the `ChildContent` page fails in the same way.
- An interactive `MainLayout` is still not possible per page, because the layout's `Body` is the page itself. For an interactive layout, make the whole app interactive (`<Routes @rendermode=...>`).

### Global interactivity and opting out

With `--all-interactive`, `App.razor` contains:

```razor
<HeadOutlet @rendermode="InteractiveServer" />
...
<Routes @rendermode="InteractiveServer" />
```

Every page, the layout and the router then run in a circuit. Navigation between pages no longer makes HTTP requests: the router in the circuit swaps components. Some pages still need a real HTTP request, typically the Identity pages that set cookies. Mark them with `@attribute [ExcludeFromInteractiveRouting]` and compute the mode in `App.razor`:

```razor
<Routes @rendermode="PageRenderMode" />

@code {
    [CascadingParameter] private HttpContext HttpContext { get; set; } = default!;

    private IComponentRenderMode? PageRenderMode =>
        HttpContext.AcceptsInteractiveRouting() ? InteractiveServer : null;
}
```

`HttpContext` is available as a cascading parameter **only during static rendering** (static SSR and prerendering). In an interactive component it is `null`: there is no HTTP request behind a click in a circuit. Code that reads cookies or headers from `HttpContext` in an interactive component is a common bug.

### Choosing a render mode

| Situation | Mode |
|---|---|
| Content pages, product pages, blogs, SEO | Static SSR (+ streaming rendering, enhanced navigation and forms) |
| Internal line-of-business app, data close to the server, fast to build | Interactive Server |
| Rich client, offline, many users, low server cost, public internet | Interactive WebAssembly |
| Want a fast first load *and* WebAssembly later | Auto (accept the cost of two code paths) |
| Mostly static site with a few interactive widgets | Static SSR pages with per-component interactive islands |


---

## 5. Streaming rendering, enhanced navigation and enhanced forms

Static SSR would feel like a 2005 web site if every click reloaded the whole page and every slow query blocked the response. Three features of `blazor.web.js` fix that **without** making components interactive.

### Streaming rendering

A page marked `[StreamRendering]` sends its first HTML as soon as the synchronous part of the first render is done, keeps the HTTP response open while `OnInitializedAsync` runs, and then sends the updated parts at the end of the same response. The browser script patches them into the page.

```razor
@* file: orders-ui/OrdersUi/Components/Pages/Ordering/OrderList.razor *@
@page "/orders"
@attribute [StreamRendering]
@inject IOrderRepository Repository

<PageTitle>Orders</PageTitle>
<h1>Orders</h1>

@if (orders is null)
{
    <p><em>Loading orders...</em></p>
}
else
{
    <table>
        <thead><tr><th>#</th><th>Customer</th><th>Status</th><th>Total</th></tr></thead>
        <tbody>
        @foreach (var order in orders.Take(Count ?? 3))
        {
            <tr><td><a href="orders/@order.Number">@order.Number</a></td><td>@order.Customer</td><td>@order.Status</td><td>@order.Total.ToString("0.00")</td></tr>
        }
        </tbody>
    </table>
}

@code {
    private IReadOnlyList<Order>? orders;

    // ?count=5 in the URL. Nullable on purpose: see the note below the example.
    [SupplyParameterFromQuery] public int? Count { get; set; }

    protected override async Task OnInitializedAsync()
    {
        await Task.Delay(500);                 // pretend the database is slow
        orders = await Repository.ListAsync();
    }
}
```

`curl -N` turns off output buffering. What matters here is *what* arrives, in which order. The first chunk contains the "Loading" text; at the very end of the same response comes a `<blazor-ssr>` element with the final content:

```console
$ cd orders-ui/OrdersUi
$ dotnet run --urls http://127.0.0.1:51103 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51103/orders
200
$ curl -sN http://127.0.0.1:51103/orders | sed -n '/<main>/,/<\/main>/p'
<main><!--bl:15--><!--bl:16--><!--bl:17--><!--/bl:17--><!--/bl:16-->
<h1>Orders</h1><p><em>Loading orders...</em></p><!--/bl:15--></main>
$ curl -sN http://127.0.0.1:51103/orders | perl -0ne 'print "$1\n" if /(<blazor-ssr>.*?<\/blazor-ssr>)/s' | sed 's/<\/tr>/&\n/g'
<blazor-ssr><template blazor-component-id="18"><title>Orders</title></template><template blazor-component-id="15"><!--bl:16--><!--bl:17--><!--/bl:17--><!--/bl:16-->
<h1>Orders</h1><table><thead><tr><th>#</th><th>Customer</th><th>Status</th><th>Total</th></tr>
</thead>
        <tbody><tr><td><a href="orders/1001">1001</a></td><td>Margaret</td><td>Cancelled</td><td>111.00</td></tr>
<tr><td><a href="orders/1002">1002</a></td><td>Ada</td><td>Shipped</td><td>1556.00</td></tr>
<tr><td><a href="orders/1003">1003</a></td><td>Linus</td><td>Shipped</td><td>284.00</td></tr>
</tbody></table></template><blazor-ssr-end></blazor-ssr-end></blazor-ssr>
```

How it works: the first response renders "Loading" and wraps every component that may change in `<!--bl:N-->` comment pairs. When the task completes, the server writes `<blazor-ssr><template blazor-component-id="N">...</template></blazor-ssr>` to the still-open response; `blazor.web.js` replaces the content between the matching comments. Without JavaScript (curl, search engines without script support) the final HTML is still in the response, just in a template element. Without `[StreamRendering]`, the server would wait the full 500 ms and send everything at once.

Use streaming rendering for slow reads on static pages. It does not make the page interactive, and it cannot be used to *push* updates later: once the response ends, the page is static again.

Query string values bind to properties with `[SupplyParameterFromQuery]` (the name match is case-insensitive). The property is `int?` and the default is applied in the markup, because **a missing query parameter sets the property to `default`**, overwriting any initializer: with `public int Count { get; set; } = 3;` a request without `?count=` renders zero rows. The same is true for `[SupplyParameterFromForm]`.

```console
$ cd orders-ui/OrdersUi
$ dotnet run --urls http://127.0.0.1:51104 &
$ curl -s -o /dev/null -w '%{http_code}\n' 'http://127.0.0.1:51104/orders?count=2'
200
$ curl -s 'http://127.0.0.1:51104/orders?count=2' | grep -o '<tr><td>.*</tr>' | sed 's/<\/tr>/&\n/g'
<tr><td><a href="orders/1001">1001</a></td><td>Margaret</td><td>Cancelled</td><td>111.00</td></tr>
<tr><td><a href="orders/1002">1002</a></td><td>Ada</td><td>Shipped</td><td>1556.00</td></tr>
```

### Enhanced navigation

When `blazor.web.js` is on the page, clicks on internal links are intercepted. Instead of a full page load, the script fetches the new page with `fetch()`, receives normal server-rendered HTML, and **patches the DOM** (it diffs the new HTML against the current document). Scroll position, focus and unchanged elements (like a playing video in the layout) survive. This is **enhanced navigation**. It is on by default; the server does not need to do anything special, and the same URL works with a full reload.

| Control | Effect |
|---|---|
| `data-enhance-nav="false"` on a link or a container | Full page load for those links (useful for links to non-Blazor endpoints that return files or redirects) |
| `data-permanent` on an element | Keep that element as it is during enhanced navigation (e.g. a third-party widget) |
| `NavigationManager.Refresh(forceReload: false)` | Re-fetch the current page with enhanced navigation |
| `Blazor.addEventListener('enhancedload', ...)` (JavaScript) | Run script after every enhanced page update; normal `DOMContentLoaded` fires only once |

The JavaScript event is a frequent surprise: scripts that initialize widgets on `DOMContentLoaded` do not run again after an enhanced navigation. Either listen to `enhancedload` or wrap the widget in a component that uses JS interop ([section 16](#16-javascript-interop)).

### Enhanced forms

A form on a static SSR page posts back to the same page. Blazor routes the POST to the component whose `@formname` matches the hidden `_handler` field, binds fields to `[SupplyParameterFromForm]` properties, and calls the `@onsubmit` handler. With `data-enhance` (or `Enhance` on `EditForm`), the browser posts with `fetch()` and patches the page instead of reloading it.

```razor
@* file: orders-ui/OrdersUi/Components/Pages/Subscribe.razor *@
@page "/subscribe"

<h1>Newsletter</h1>

<form method="post" @onsubmit="Submit" @formname="subscribe" data-enhance>
    <AntiforgeryToken />
    <input name="Email" value="@Email" />
    <button type="submit">Subscribe</button>
</form>

@if (subscribed)
{
    <p>Thanks, @Email!</p>
}

@code {
    [SupplyParameterFromForm] public string? Email { get; set; }

    private bool subscribed;

    private void Submit() => subscribed = !string.IsNullOrWhiteSpace(Email);
}
```

**Cross-site request forgery (CSRF)** is the attack where a malicious site makes the user's browser post a form to your site, with the user's cookies attached. Up to .NET 10 the defense was an **antiforgery token**: `<AntiforgeryToken />` (or `EditForm`, automatically) rendered a hidden field, `app.UseAntiforgery()` set a matching cookie, and posts without both were rejected.

**.NET 11 changes the default.** `WebApplication.CreateBuilder` now adds an *automatic CSRF protection* middleware that does not use tokens at all. It reads the `Sec-Fetch-Site` header (and `Origin` as a fallback) that every modern browser adds to requests and that page scripts cannot forge:

| Request | Verdict |
|---|---|
| `Sec-Fetch-Site: same-origin` or `none` (typed URL, bookmark) | allowed |
| `Sec-Fetch-Site: same-site` or `cross-site`, origin not trusted through CORS | denied: a form post gets **400** |
| No `Sec-Fetch-Site`, `Origin` present | allowed only if `Origin` matches the request's scheme, host and port |
| Neither header (curl, mobile apps, server-to-server) | allowed: CSRF is a browser-only attack |

Since the app no longer calls `UseAntiforgery()`, `<AntiforgeryToken />` renders **nothing**. The commands below show the rendered form (only the `_handler` field), then the same POST sent as a cross-site browser would send it, as a same-origin browser would, and as a non-browser client:

```console
$ cd orders-ui/OrdersUi
$ dotnet run --urls http://127.0.0.1:51105 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51105/subscribe
200
$ curl -s http://127.0.0.1:51105/subscribe | sed -n '/<form/,/<\/form>/p'
<form method="post" data-enhance action="/subscribe"><input type="hidden" name="_handler" value="subscribe" />
    <input name="Email" />
    <button type="submit">Subscribe</button></form></main>
$ curl -s -o /dev/null -w '%{http_code}\n' -H 'Sec-Fetch-Site: cross-site' -d '_handler=subscribe&Email=eve@example.com' http://127.0.0.1:51105/subscribe
400
$ curl -s -o /dev/null -w '%{http_code}\n' -H 'Origin: https://evil.example' -d '_handler=subscribe&Email=eve@example.com' http://127.0.0.1:51105/subscribe
400
$ curl -s -H 'Sec-Fetch-Site: same-origin' -d '_handler=subscribe&Email=ada@example.com' http://127.0.0.1:51105/subscribe | sed -n '/<main>/,/<\/main>/p'
<main><h1>Newsletter</h1>

<form method="post" data-enhance action="/subscribe"><input type="hidden" name="_handler" value="subscribe" />
    <input name="Email" value="ada@example.com" />
    <button type="submit">Subscribe</button></form><p>Thanks, ada@example.com!</p></main>
$ curl -s -o /dev/null -w '%{http_code}\n' -d '_handler=subscribe&Email=bot@example.com' http://127.0.0.1:51105/subscribe
200
```

Notes:

- The `_handler` field selects which form on the page handles the post, so several forms can live on one page. Its value comes from `@formname` (or `FormName` on `EditForm`), which must be unique per page.
- To allow a trusted cross-origin site to post forms, configure a CORS policy with that origin **and** `.AllowCredentials()` ([guide 07](07-aspnet-core.md) covers CORS). To keep token-based antiforgery (for very old browsers, or as defense in depth), call `app.UseAntiforgery()` as before: the token check then decides, and `<AntiforgeryToken />` renders a token again. The escape hatch `"DisableCsrfProtection": true` in configuration turns the middleware off.
- On **.NET 8–10** you must call `app.UseAntiforgery()`; without it, posting a form to a Razor component throws an exception.
- Static SSR forms work without JavaScript. With `data-enhance`, the browser posts through `fetch()` and patches the page; without it, the browser does a normal full-page POST. Both reach the same handler.

---

## 6. Components: Razor syntax and parameters

### Razor syntax in one table

A `.razor` file is HTML with C# mixed in. `@` switches to C#; the compiler finds where the C# ends.

| Syntax | Meaning |
|---|---|
| `@order.Customer` | Implicit expression: output a value (HTML-encoded) |
| `@(order.Total * 1.2m)` | Explicit expression: needed when the expression has spaces or generics |
| `@if (...) { ... } else { ... }`, `@foreach`, `@for`, `@while`, `@switch` | Control flow; the blocks contain markup |
| `@{ var x = 1; }` | A C# statement block inside the markup |
| `@code { ... }` | Members of the component class (fields, properties, methods) |
| `@* comment *@` | Razor comment, not sent to the browser (an HTML `<!-- -->` comment *is* sent) |
| `@:text` / `<text>...</text>` | Plain text inside a C# block |
| `@page "/route"` | Makes the component routable ([section 12](#12-routing-and-navigation)) |
| `@using`, `@namespace`, `@inherits`, `@implements`, `@attribute [X]`, `@typeparam T` | Class-level directives |
| `@inject IService Name` | Property injection from DI ([section 15](#15-dependency-injection-in-components)) |
| `@layout MyLayout` | Choose a layout ([section 13](#13-layouts)) |
| `@rendermode InteractiveServer` | Render mode of this component ([section 4](#4-render-modes)) |
| `@onclick="Handler"` | Event handler (directive attribute) |
| `@bind="field"`, `@bind-Value="..."` | Two-way binding |
| `@ref="field"` | Keep a reference to a component or element |
| `@key="item.Id"` | Identity for the diff algorithm in lists |
| `@attributes="dict"` | Splat a dictionary of attributes onto an element |
| `@preservewhitespace true` | Keep whitespace that Razor normally trims |

Directive attributes (`@onclick`, `@bind`, ...) only work when `Microsoft.AspNetCore.Components.Web` is imported, normally in `_Imports.razor`. Without it, `@onclick="..."` compiles as a *plain HTML attribute* with the C# text in it: no error, the button just does nothing. The compiler's only hint is a warning such as "field is never assigned". This happens most often in new test projects or Razor class libraries.

A component's class name is the file name; its namespace comes from the project's root namespace plus the folder path (`OrdersUi.Client.Components` for `OrdersUi.Client/Components/X.razor`). **Watch out for folder names that equal a namespace you use.** A folder `Pages/Orders` creates the namespace `OrdersUi.Components.Pages.Orders`, and inside it the name `Orders` refers to that folder namespace, not to the `Orders` domain namespace: the build fails with "The type or namespace name 'Order' could not be found". This guide's pages live in `Pages/Ordering` for that reason.

### Parameters

A **parameter** is a public property with `[Parameter]`. The parent sets it as an attribute. `[EditorRequired]` makes the compiler warn when a parent forgets it (warning RZ2012). Here is a badge that shows an order status:

```razor
@* file: orders-ui/OrdersUi.Client/Components/OrderStatusBadge.razor *@
<span class="badge @CssClass" @attributes="AdditionalAttributes">@Status</span>

@code {
    [Parameter, EditorRequired] public OrderStatus Status { get; set; }

    // Any attribute that does not match a parameter ends up here ("attribute splatting").
    [Parameter(CaptureUnmatchedValues = true)]
    public IReadOnlyDictionary<string, object>? AdditionalAttributes { get; set; }

    private string CssClass => Status switch
    {
        OrderStatus.New => "badge-new",
        OrderStatus.Paid => "badge-paid",
        OrderStatus.Shipped => "badge-shipped",
        OrderStatus.Cancelled => "badge-cancelled",
        _ => "",
    };
}
```

Rules that surprise people:

- **Parameters are set by the parent on every parent render.** Never assign a parameter property from inside the component (for example `Status = OrderStatus.Paid;` in a click handler): the next time the parent renders, your value is silently overwritten. Copy the parameter to a private field in `OnParametersSet` if you need local state, or raise an event so the parent changes it (two-way binding, [section 7](#7-event-handling-and-data-binding)). The analyzer `BL0005` warns when you set a component's parameter from *outside*.
- Parameters should be **auto-properties** with no logic in the getter or setter. Put logic in `OnParametersSet`.
- Values are compared to decide whether a child needs to re-render. For **immutable** primitive types (string, int, enums, `DateTime`...) Blazor can skip unchanged children. For any other type (a record, a list, an object) Blazor cannot know whether it changed, so the child re-renders every time the parent does. Records are still a good fit; the cost is rarely a problem, and [section 8](#8-component-lifecycle) shows how to skip work.
- **Attribute splatting** with `CaptureUnmatchedValues` lets callers add `id`, `title`, `aria-*` and `class` without one parameter per attribute. The *position* of `@attributes` matters: attributes to the right of it win.

### Code-behind with partial classes

Larger components put the C# in a `.razor.cs` file. Both halves form one `partial` class; this is a matter of taste, not performance.

```razor
@* file: orders-ui/OrdersUi.Client/Components/OrderSummary.razor *@
<div class="order-summary">
    <h2>Order @Order.Number <OrderStatusBadge Status="Order.Status" title="Current status" /></h2>
    <p>Customer: @Order.Customer, placed on @Order.PlacedOn.ToString("yyyy-MM-dd")</p>
    <ul>
        @foreach (var item in Order.Items)
        {
            <li @key="item">@item.Quantity x @item.Sku at @item.UnitPrice.ToString("0.00") = @item.LineTotal.ToString("0.00")</li>
        }
    </ul>
    <p class="total">Total: @Order.Total.ToString("0.00")@(IsLarge ? " (large order)" : "")</p>
</div>
```

```csharp
// file: orders-ui/OrdersUi.Client/Components/OrderSummary.razor.cs
using Microsoft.AspNetCore.Components;
using Orders;

namespace OrdersUi.Client.Components;

public partial class OrderSummary
{
    [Parameter, EditorRequired] public Order Order { get; set; } = default!;

    [Parameter] public decimal LargeOrderThreshold { get; set; } = 1000m;

    private bool IsLarge => Order.Total >= LargeOrderThreshold;
}
```

The details page uses both components. Its route has a parameter with a constraint (`{Number:int}`), covered in [section 12](#12-routing-and-navigation). When the order does not exist, it calls `NavigationManager.NotFound()` (.NET 10+), which sets the status code to 404 in static SSR and renders the router's `NotFoundPage`:

```razor
@* file: orders-ui/OrdersUi/Components/Pages/Ordering/OrderDetails.razor *@
@page "/orders/{Number:int}"
@using OrdersUi.Client.Components
@inject IOrderRepository Repository
@inject NavigationManager Navigation

@if (order is not null)
{
    <PageTitle>Order @order.Number</PageTitle>
    <OrderSummary Order="order" />
}

@code {
    [Parameter] public int Number { get; set; }

    private Order? order;

    protected override async Task OnParametersSetAsync()
    {
        order = await Repository.FindAsync(Number);
        if (order is null)
        {
            Navigation.NotFound();
        }
    }
}
```

```console
$ cd orders-ui/OrdersUi
$ dotnet run --urls http://127.0.0.1:51106 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51106/orders/1002
200
$ curl -s http://127.0.0.1:51106/orders/1002 | sed -n '/<main>/,/<\/main>/p'
<main>
    <div class="order-summary"><h2>Order 1002 <span class="badge badge-shipped" title="Current status">Shipped</span></h2>
    <p>Customer: Ada, placed on 2026-10-03</p>
    <ul><li>4 x MON-27 at 136.00 = 544.00</li><li>4 x KB-01 at 123.00 = 492.00</li><li>2 x DOCK-9 at 260.00 = 520.00</li></ul>
    <p class="total">Total: 1556.00 (large order)</p></div></main>
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51106/orders/9999
404
$ curl -s http://127.0.0.1:51106/orders/9999 | sed -n '/<main>/,/<\/main>/p'
<main><h1>Not found</h1>
<p>There is no page at this address.</p></main>
```

The `title="Current status"` attribute on `<OrderStatusBadge>` matched no parameter, so it was captured and splatted onto the `<span>`. The `@key` on each `<li>` is invisible in the HTML; it only guides the diff when the list changes.

---

## 7. Event handling and data binding

Events and binding only do something in an **interactive** component. To show them working without a browser, this guide uses **bUnit**: it renders components in memory, lets a test "click" and "type", and checks the resulting markup. [Section 23](#23-testing-components-with-bunit) covers bUnit in depth; here is the minimum setup.

### The test project

```json
// file: orders-ui/global.json
{
  "test": { "runner": "Microsoft.Testing.Platform" }
}
```

The `global.json` entry tells `dotnet test` (SDK 10+) to use Microsoft.Testing.Platform, which xUnit v3 uses ([guide 05](05-testing.md) explains the two test platforms).

```xml
<!-- file: orders-ui/OrdersUi.Tests/OrdersUi.Tests.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Razor">

  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <OutputType>Exe</OutputType>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="bunit" Version="2.15.2" />
    <PackageReference Include="xunit.v3.mtp-v2" Version="4.0.4" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\OrdersUi\OrdersUi.csproj" />
  </ItemGroup>

</Project>
```

The project uses the Razor SDK so that tests can also be written as `.razor` files ([section 23](#23-testing-components-with-bunit)), and it needs its own `_Imports.razor`:

```razor
@* file: orders-ui/OrdersUi.Tests/_Imports.razor *@
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.AspNetCore.Components.Web
@using Bunit
@using Xunit
@using Orders
@using OrdersUi.Client.Components
```

### Event handlers

`@onclick`, `@onchange`, `@oninput`, `@onkeydown`, `@onsubmit`, `@onfocus`, ... take a method or a lambda. The handler may have no parameter or one parameter of the matching event-args type (`MouseEventArgs`, `ChangeEventArgs`, `KeyboardEventArgs`, ...), and may return `void` or `Task`. **After every handler, the component re-renders automatically**; for an async handler, it renders once when the handler hits its first `await` and again when it completes. That is how a "Saving..." message appears without extra code.

| Modifier | Effect |
|---|---|
| `@onkeydown:preventDefault` | Calls `preventDefault()` in the browser (e.g. stop Enter from submitting a form) |
| `@onclick:stopPropagation` | Stops the event from bubbling to parent elements |
| Both accept a bool: `@onkeydown:preventDefault="shouldPrevent"` | Decide at render time |

### Component events: `EventCallback`

A child tells its parent that something happened through an `EventCallback` or `EventCallback<T>` parameter. Prefer it to `Action`/`Func`: `EventCallback` calls the handler on the right component and **re-renders the parent** afterwards, and it supports both sync and async handlers.

### Two-way binding

`@bind` on an HTML element connects a field to the element's value: Blazor renders `value="..."` and updates the field on the `onchange` event (on blur for text inputs). `@bind:event="oninput"` updates on every keystroke. `@bind:after="Method"` runs code after the value has been set (the place for "recalculate" or "save"). `@bind:get`/`@bind:set` split the read and write sides when you need custom logic.

On a **component**, `@bind-Value="x"` works when the component has a `Value` parameter and a `ValueChanged` event callback (the names must follow this `X`/`XChanged` pattern). Here is a quantity picker that supports it:

```razor
@* file: orders-ui/OrdersUi.Client/Components/QuantityPicker.razor *@
<span class="quantity-picker">
    <button class="minus" disabled="@(Value <= Min)" @onclick="() => SetAsync(Value - 1)">-</button>
    <input type="number" @bind:get="Value" @bind:set="SetAsync" />
    <button class="plus" disabled="@(Value >= Max)" @onclick="() => SetAsync(Value + 1)">+</button>
</span>

@code {
    [Parameter] public int Value { get; set; }
    [Parameter] public EventCallback<int> ValueChanged { get; set; }
    [Parameter] public int Min { get; set; } = 1;
    [Parameter] public int Max { get; set; } = 99;

    private Task SetAsync(int value) => ValueChanged.InvokeAsync(Math.Clamp(value, Min, Max));
}
```

The picker does **not** assign `Value` itself. It asks the parent to change it through `ValueChanged`; the parent's binding stores the new value and re-renders the picker with it. The parent is the single source of truth. An order line editor uses it, together with `@bind` on plain inputs, `@bind:after`, a keyboard handler and an `EventCallback<OrderItem>` for its own parent:

```razor
@* file: orders-ui/OrdersUi.Client/Components/OrderLineEditor.razor *@
<div class="line-editor">
    <input class="sku" placeholder="SKU" @bind="sku" @bind:event="oninput"
           @onkeydown="OnKeyDown" />
    <QuantityPicker @bind-Value="quantity" @bind-Value:after="Recalculate" Max="10" />
    <input class="price" type="number" @bind="unitPrice" @bind:after="Recalculate" />
    <span class="line-total">@lineTotal.ToString("0.00")</span>
    <button class="add" disabled="@string.IsNullOrWhiteSpace(sku)" @onclick="AddAsync">Add</button>
</div>
<p class="status">@status</p>

@code {
    private string sku = "";
    private int quantity = 1;
    private decimal unitPrice;
    private decimal lineTotal;
    private string status = "";

    [Parameter] public EventCallback<OrderItem> OnAdd { get; set; }

    private void Recalculate() => lineTotal = quantity * unitPrice;

    private async Task OnKeyDown(KeyboardEventArgs e)
    {
        if (e.Key == "Enter") await AddAsync();
    }

    private async Task AddAsync()
    {
        if (string.IsNullOrWhiteSpace(sku)) return;
        status = "Adding...";                       // rendered at the first await
        await OnAdd.InvokeAsync(new OrderItem(sku.Trim().ToUpperInvariant(), quantity, unitPrice));
        status = $"Added {quantity} x {sku.Trim().ToUpperInvariant()}";
        sku = "";
        quantity = 1;
    }
}
```

The tests drive the components like a user would. `Find` takes a CSS selector; `Click()`, `Change(value)`, `Input(value)` and `KeyDown(...)` raise the events; `MarkupMatches` compares HTML semantically (whitespace and attribute order do not matter):

```csharp
// file: orders-ui/OrdersUi.Tests/EventsAndBindingTests.cs
using Bunit;
using Microsoft.AspNetCore.Components;
using Microsoft.AspNetCore.Components.Web;
using Orders;
using OrdersUi.Client.Components;
using Xunit;

namespace OrdersUi.Tests;

public class EventsAndBindingTests : BunitContext
{
    [Fact]
    public void Picker_asks_parent_to_change_value_and_clamps_it()
    {
        var current = 9;
        var cut = Render<QuantityPicker>(p => p
            .Add(c => c.Value, current)
            .Add(c => c.Max, 10)
            .Add(c => c.ValueChanged, (int v) => current = v));   // what @bind-Value generates

        cut.Find("button.plus").Click();
        Assert.Equal(10, current);

        cut.Find("input").Change("500");                          // typed value is clamped
        Assert.Equal(10, current);
    }

    [Fact]
    public void Picker_never_changes_its_own_value()
    {
        var cut = Render<QuantityPicker>(p => p.Add(c => c.Value, 3));
        cut.Find("button.plus").Click();                          // nobody handles ValueChanged
        Assert.Equal("3", cut.Find("input").GetAttribute("value"));
    }

    [Fact]
    public void Line_editor_binds_recalculates_and_raises_OnAdd()
    {
        var added = new List<OrderItem>();
        var cut = Render<OrderLineEditor>(p => p.Add(c => c.OnAdd, (OrderItem item) => added.Add(item)));

        Assert.True(cut.Find("button.add").HasAttribute("disabled"));
        cut.Find("input.sku").Input("kb-01");                     // @bind:event="oninput"
        Assert.False(cut.Find("button.add").HasAttribute("disabled"));

        cut.Find("button.plus").Click();                          // quantity 2, via @bind-Value
        cut.Find("input.price").Change("19.50");                  // @bind + @bind:after
        cut.Find(".line-total").MarkupMatches("<span class=\"line-total\">39.00</span>");

        cut.Find("input.sku").KeyDown(new KeyboardEventArgs { Key = "Enter" });

        var item = Assert.Single(added);
        Assert.Equal(new OrderItem("KB-01", 2, 19.50m), item);
        cut.Find(".status").MarkupMatches("<p class=\"status\">Added 2 x KB-01</p>");
        Assert.Equal("", cut.Find("input.sku").GetAttribute("value"));
    }

    [Fact]
    public async Task Async_handler_renders_at_first_await()
    {
        var gate = new TaskCompletionSource();
        var cut = Render<OrderLineEditor>(p => p.Add(c => c.OnAdd, (OrderItem _) => gate.Task));
        cut.Find("input.sku").Input("ms-02");

        var click = cut.Find("button.add").ClickAsync(new MouseEventArgs());
        cut.Find(".status").MarkupMatches("<p class=\"status\">Adding...</p>");

        gate.SetResult();
        await click;
        cut.Find(".status").MarkupMatches("<p class=\"status\">Added 1 x MS-02</p>");
    }
}
```

To keep the outputs in this guide short, a small script runs one test class and prints one line per test, sorted, without timings, plus any line a test writes with the prefix `OUT:` (`--filter-class` is an xUnit v3 option; `--output detailed` makes `dotnet test` list every test):

```sh
# file: orders-ui/test.sh
#!/bin/sh
cd "$(dirname "$0")/OrdersUi.Tests" || exit 1
dotnet test --output detailed --filter-class "OrdersUi.Tests.$1" 2>&1 \
  | grep -E '^(passed|failed|OUT:)|error|Assert' | sed -E 's/ \([^)]*\)$//' | sort
```

```console
$ sh orders-ui/test.sh EventsAndBindingTests
passed OrdersUi.Tests.EventsAndBindingTests.Async_handler_renders_at_first_await
passed OrdersUi.Tests.EventsAndBindingTests.Line_editor_binds_recalculates_and_raises_OnAdd
passed OrdersUi.Tests.EventsAndBindingTests.Picker_asks_parent_to_change_value_and_clamps_it
passed OrdersUi.Tests.EventsAndBindingTests.Picker_never_changes_its_own_value
```

Two things the tests prove:

- `Picker_never_changes_its_own_value`: when nobody handles `ValueChanged`, the input still shows 3 after the click. A component that receives its value from a parameter must not keep its own copy.
- `Async_handler_renders_at_first_await`: the "Adding..." text was visible *while* the parent's handler was still running. Blazor re-rendered when `AddAsync` reached its first incomplete `await`, then again when it finished.

### Binding formats and culture

- `@bind` on `<input type="number">`, `date`, `datetime-local`, `month`, `time` uses the **invariant culture**, because browsers send those values in a fixed format. Other inputs use the current culture; set `@bind:culture="CultureInfo.GetCultureInfo("de-DE")"` to pick one explicitly.
- `@bind:format="yyyy-MM-dd"` formats `DateTime`/`DateOnly` values in text inputs.
- An unparsable value (letters in a number input) is rejected: the field keeps its old value and the input reverts. Inside a form, the `Input*` components report a validation message instead ([section 11](#11-forms-and-validation)).

| Java / JavaFX / Vaadin | Blazor |
|---|---|
| JavaFX property binding `textProperty().bindBidirectional(...)` | `@bind` / `@bind-Value` |
| Vaadin `Binder` with `forField(...).bind(...)` | `EditForm` + `@bind-Value` on `Input*` components |
| Listener interface / `addClickListener` | `@onclick`, `EventCallback<T>` |

---

## 8. Component lifecycle

`ComponentBase` calls a fixed sequence of virtual methods. The program below logs every one of them. It uses bUnit as a plain library (no test framework) to render a component, deliver data later, change a parameter, click, and dispose. The data comes from a `TaskCompletionSource`, so the order is deterministic.

```csharp
// file: lifecycle/lifecycle.cs
#:package bunit@2.15.2
using Bunit;
using Microsoft.AspNetCore.Components;
using Microsoft.AspNetCore.Components.Rendering;
using Microsoft.AspNetCore.Components.Web;

using var ctx = new BunitContext();
var data = new TaskCompletionSource<string>();

Console.WriteLine("-- first render");
var cut = ctx.Render<Life>(p => p.Add(c => c.Title, "first").Add(c => c.Data, data.Task));
Console.WriteLine("-- data arrives");
data.SetResult("42 orders");
cut.WaitForState(() => cut.Instance.Loaded);
Console.WriteLine("-- parent passes a new parameter");
cut.Render(p => p.Add(c => c.Title, "second"));
Console.WriteLine("-- click");
cut.Find("button").Click();
Console.WriteLine("-- dispose");
await ctx.DisposeComponentsAsync();

class Life : ComponentBase, IDisposable
{
    [Parameter] public string Title { get; set; } = "";
    [Parameter] public Task<string> Data { get; set; } = Task.FromResult("");

    public bool Loaded => text is not null;
    private string? text;
    private int clicks;

    private void Log(string step) =>
        Console.WriteLine($"{step,-36} Title={Title,-6} text={text ?? "null",-9} clicks={clicks}");

    public override Task SetParametersAsync(ParameterView parameters)
    {
        Log("SetParametersAsync (before)");
        return base.SetParametersAsync(parameters);         // assigns the [Parameter] properties
    }

    protected override void OnInitialized() => Log("OnInitialized");

    protected override async Task OnInitializedAsync()
    {
        Log("OnInitializedAsync: awaiting data");
        text = await Data;
        Log("OnInitializedAsync: data received");
    }

    protected override void OnParametersSet() => Log("OnParametersSet");

    protected override Task OnParametersSetAsync()
    {
        Log("OnParametersSetAsync");
        return Task.CompletedTask;
    }

    protected override bool ShouldRender()
    {
        Log("ShouldRender");
        return true;
    }

    protected override void BuildRenderTree(RenderTreeBuilder b)
    {
        Log("BuildRenderTree");
        b.OpenElement(0, "button");
        b.AddAttribute(1, "onclick", EventCallback.Factory.Create<MouseEventArgs>(this, () => clicks++));
        b.AddContent(2, $"{Title}: {text}");
        b.CloseElement();
    }

    protected override void OnAfterRender(bool firstRender) => Log($"OnAfterRender(firstRender: {firstRender})");

    public void Dispose() => Log("Dispose");
}
```

```console
$ cd lifecycle
$ dotnet run lifecycle.cs
-- first render
SetParametersAsync (before)          Title=       text=null      clicks=0
OnInitialized                        Title=first  text=null      clicks=0
OnInitializedAsync: awaiting data    Title=first  text=null      clicks=0
BuildRenderTree                      Title=first  text=null      clicks=0
OnAfterRender(firstRender: True)     Title=first  text=null      clicks=0
-- data arrives
OnInitializedAsync: data received    Title=first  text=42 orders clicks=0
OnParametersSet                      Title=first  text=42 orders clicks=0
OnParametersSetAsync                 Title=first  text=42 orders clicks=0
ShouldRender                         Title=first  text=42 orders clicks=0
BuildRenderTree                      Title=first  text=42 orders clicks=0
OnAfterRender(firstRender: False)    Title=first  text=42 orders clicks=0
-- parent passes a new parameter
SetParametersAsync (before)          Title=first  text=42 orders clicks=0
OnParametersSet                      Title=second text=42 orders clicks=0
OnParametersSetAsync                 Title=second text=42 orders clicks=0
ShouldRender                         Title=second text=42 orders clicks=0
BuildRenderTree                      Title=second text=42 orders clicks=0
OnAfterRender(firstRender: False)    Title=second text=42 orders clicks=0
-- click
ShouldRender                         Title=second text=42 orders clicks=1
BuildRenderTree                      Title=second text=42 orders clicks=1
OnAfterRender(firstRender: False)    Title=second text=42 orders clicks=1
-- dispose
Dispose                              Title=second text=42 orders clicks=1
```

Read the log carefully; it answers most "why did my component do that?" questions:

1. **`SetParametersAsync` runs before the parameters are assigned** (`Title` is still empty), then `base.SetParametersAsync` assigns them and starts the rest of the sequence.
2. **`OnInitialized{Async}` runs once** per component instance. `OnParametersSet{Async}` runs after it and again every time the parent passes parameters.
3. **The first render does not wait for `OnInitializedAsync`.** As soon as the task is incomplete, Blazor renders (with `text = null`). Your markup must handle "not loaded yet": that is why every data-loading component has an `@if (orders is null) { Loading... }` branch. When the task completes, Blazor continues with `OnParametersSet{Async}` and renders again.
4. **`ShouldRender` is not called for the first render**, and it is called before every later render. Return `false` to skip rendering, for example for a component that draws a big chart and only needs to re-render when its data changed.
5. **`OnAfterRender(firstRender: true)` is the place for JavaScript interop**: only then does the element exist in the browser. It does **not run during prerendering or static SSR** at all, because nothing is rendered in a browser.
6. After an event handler (the click), the component re-renders: `ShouldRender`, `BuildRenderTree`, `OnAfterRender`. No `OnParametersSet`, because no parameters changed.
7. `Dispose` (or `DisposeAsync` with `IAsyncDisposable`) runs when the component leaves the UI: navigation, an `@if` that turns false, a circuit that closes.

### Lifecycle rules of thumb

| Task | Where |
|---|---|
| Load data that depends only on services | `OnInitializedAsync` |
| Load data that depends on a route or parameter value (`/orders/{Number}`) | `OnParametersSetAsync`: the router *reuses* the page component when only the parameter changes, so `OnInitialized` does not run again |
| Call JavaScript, measure elements, focus | `OnAfterRenderAsync(firstRender)` |
| Subscribe to events, start timers | `OnInitialized`; unsubscribe in `Dispose` |
| Cancel work when the user leaves | A `CancellationTokenSource` field, cancelled in `Dispose` |

### Re-rendering from outside: `StateHasChanged` and `InvokeAsync`

Blazor re-renders automatically after lifecycle methods and event handlers. When state changes for any other reason (a timer, a message from a service, a SignalR push), call `StateHasChanged()` yourself. If the change comes from another thread, wrap it in `InvokeAsync`, which runs the code on the component's dispatcher:

```csharp
// Inside a component
private Timer? timer;

protected override void OnInitialized() =>
    timer = new Timer(_ => InvokeAsync(() =>
    {
        now = TimeProvider.System.GetLocalNow();
        StateHasChanged();
    }), null, TimeSpan.Zero, TimeSpan.FromSeconds(1));

public void Dispose() => timer?.Dispose();
```

Calling `StateHasChanged()` from a background thread without `InvokeAsync` throws "The current thread is not associated with the Dispatcher" in Interactive Server. In WebAssembly (single thread) the same code happens to work, which hides the bug until the component runs on the server.

### Prerendering: the double initialization

With prerendering, an interactive component is created **twice**: once on the server to produce HTML, and again when it becomes interactive. `OnInitializedAsync` runs both times, so data is loaded twice and the screen may flicker (prerendered data, then "Loading...", then data again). [Section 14](#14-state-management-and-persisting-prerendered-state) shows how `[PersistentState]` hands the first result to the second instance.

---

## 9. Cascading values and parameters

A **cascading value** is offered by an ancestor and received by any descendant that declares a `[CascadingParameter]` of that type, without passing it through every level ("prop drilling" in React terms). Typical uses: the current user (`Task<AuthenticationState>`), the `EditContext` of a form, a theme, UI settings.

Three ways to provide one:

| Provider | Scope | Notes |
|---|---|---|
| `<CascadingValue Value="settings">...</CascadingValue>` in markup | The child content | Add `Name="..."` to distinguish two values of the same type; `IsFixed="true"` if the value never changes (saves change tracking) |
| `builder.Services.AddCascadingValue(sp => new UiSettings(...))` | The whole app, **across render-mode boundaries** | The only way to cascade into interactive components from a static layout |
| `CascadingValueSource<T>` registered with `AddCascadingValue` | Whole app, with change notifications | Call `NotifyChangedAsync()` to update subscribers |

The key rule: **a `<CascadingValue>` in a static component does not reach interactive children**. Values cannot cross the render-mode boundary unless they are root-level values from DI. This is why the authentication state is registered with `AddCascadingAuthenticationState()` rather than wrapping the router in a `<CascadingAuthenticationState>` component, as older code did.

A money formatter that receives UI settings from an ancestor:

```csharp
// file: orders-ui/OrdersUi.Client/Components/UiSettings.cs
namespace OrdersUi.Client.Components;

public sealed record UiSettings(string CurrencySymbol, int Decimals);
```

```razor
@* file: orders-ui/OrdersUi.Client/Components/Money.razor *@
<span class="money">@Format()</span>

@code {
    [Parameter, EditorRequired] public decimal Amount { get; set; }

    // Null when no ancestor provides UiSettings: always handle that case.
    [CascadingParameter] public UiSettings? Settings { get; set; }

    // Named value: only matches <CascadingValue Name="Highlight" ...>.
    [CascadingParameter(Name = "Highlight")] public bool Highlight { get; set; }

    private string Format()
    {
        var s = Settings ?? new UiSettings("", 2);
        var text = $"{s.CurrencySymbol}{Math.Round(Amount, s.Decimals).ToString("F" + s.Decimals)}";
        return Highlight ? text.ToUpperInvariant() + "!" : text;
    }
}
```

```csharp
// file: orders-ui/OrdersUi.Tests/CascadingTests.cs
using Bunit;
using Microsoft.AspNetCore.Components;
using Microsoft.Extensions.DependencyInjection;
using OrdersUi.Client.Components;
using Xunit;

namespace OrdersUi.Tests;

public class CascadingTests : BunitContext
{
    [Fact]
    public void Without_provider_the_parameter_is_null()
    {
        var cut = Render<Money>(p => p.Add(c => c.Amount, 12.345m));
        cut.MarkupMatches("<span class=\"money\">12.34</span>");    // 12.34, not 12.35: see below
    }

    [Fact]
    public void Value_from_a_CascadingValue_ancestor()
    {
        var cut = Render<CascadingValue<UiSettings>>(p => p
            .Add(c => c.Value, new UiSettings("EUR ", 1))
            .AddChildContent<Money>(m => m.Add(c => c.Amount, 12.345m)));
        cut.MarkupMatches("<span class=\"money\">EUR 12.3</span>");
    }

    [Fact]
    public void Named_value_matches_only_by_name()
    {
        var cut = Render<CascadingValue<bool>>(p => p
            .Add(c => c.Name, "Highlight")
            .Add(c => c.Value, true)
            .AddChildContent<Money>(m => m.Add(c => c.Amount, 5m)));
        cut.MarkupMatches("<span class=\"money\">5.00!</span>");
    }

    [Fact]
    public async Task Root_level_value_source_notifies_subscribers()
    {
        var source = new CascadingValueSource<UiSettings>(new UiSettings("$", 2), isFixed: false);
        Services.AddCascadingValue(_ => source);                      // same call as in Program.cs

        var cut = Render<Money>(p => p.Add(c => c.Amount, 7m));
        cut.MarkupMatches("<span class=\"money\">$7.00</span>");

        await source.NotifyChangedAsync(new UiSettings("CHF ", 0));
        cut.WaitForAssertion(() => cut.MarkupMatches("<span class=\"money\">CHF 7</span>"));
    }
}
```

```console
$ sh orders-ui/test.sh CascadingTests
passed OrdersUi.Tests.CascadingTests.Named_value_matches_only_by_name
passed OrdersUi.Tests.CascadingTests.Root_level_value_source_notifies_subscribers
passed OrdersUi.Tests.CascadingTests.Value_from_a_CascadingValue_ancestor
passed OrdersUi.Tests.CascadingTests.Without_provider_the_parameter_is_null
```

The first test documents a surprise that has nothing to do with Blazor: `Math.Round(12.345m, 2)` is **12.34**. The default rounding mode is `MidpointRounding.ToEven` ("banker's rounding"): a value exactly halfway rounds to the even neighbor. A first version of this test expected 12.35 and failed. For money, decide the rule explicitly (`Math.Round(x, 2, MidpointRounding.AwayFromZero)`); [guide 02](02-base-class-library.md) covers rounding.

---

## 10. RenderFragment, templated and generic components

### RenderFragment

A `RenderFragment` is a delegate that writes part of a render tree: a piece of UI passed around as a value. A parameter named **`ChildContent`** of type `RenderFragment` receives whatever the parent writes between the component's tags. `RenderFragment<T>` is a fragment that takes an argument, which is how a component lets its caller decide how to render each item. Inside the caller's markup, the argument is called `context` (rename it with `Context="order"`).

You can also create fragments in C#:

```csharp
// Razor syntax for a fragment inside @code
private RenderFragment Empty => @<p class="empty">No orders.</p>;
private RenderFragment<Order> Row => order => @<li>@order.Number: @order.Customer</li>;
```

### A generic, templated list

`@typeparam TItem` makes the component generic. The type is usually inferred from the `Items` argument. Templated components are how Blazor reuses *behavior* (paging, selection, empty state) while the caller controls the *markup*:

```razor
@* file: orders-ui/OrdersUi.Client/Components/DataList.razor *@
@typeparam TItem where TItem : notnull
@attribute [CascadingTypeParameter(nameof(TItem))]

<div class="data-list">
    @if (Header is not null)
    {
        <div class="header">@Header</div>
    }
    @if (Items.Count == 0)
    {
        @(Empty ?? DefaultEmpty)
    }
    else
    {
        <ul>
            @foreach (var item in Items.Take(MaxItems))
            {
                <li @key="KeySelector(item)" class="@(Selected?.Equals(item) == true ? "selected" : null)"
                    @onclick="() => SelectAsync(item)">@ItemTemplate(item)</li>
            }
        </ul>
        @if (Items.Count > MaxItems)
        {
            <p class="more">and @(Items.Count - MaxItems) more</p>
        }
    }
</div>

@code {
    [Parameter, EditorRequired] public IReadOnlyList<TItem> Items { get; set; } = [];
    [Parameter, EditorRequired] public RenderFragment<TItem> ItemTemplate { get; set; } = default!;
    [Parameter] public RenderFragment? Header { get; set; }
    [Parameter] public RenderFragment? Empty { get; set; }
    [Parameter] public Func<TItem, object> KeySelector { get; set; } = item => item;
    [Parameter] public int MaxItems { get; set; } = int.MaxValue;
    [Parameter] public TItem? Selected { get; set; }
    [Parameter] public EventCallback<TItem> SelectedChanged { get; set; }

    private static readonly RenderFragment DefaultEmpty = @<p class="empty">Nothing to show.</p>;

    private Task SelectAsync(TItem item) => SelectedChanged.InvokeAsync(item);
}
```

Using it from a page, with named templates and a renamed context:

```razor
@* file: orders-ui/OrdersUi/Components/Pages/Ordering/RecentOrders.razor *@
@page "/orders/recent"
@using OrdersUi.Client.Components
@inject IOrderRepository Repository

<h1>Recent orders</h1>

@if (orders is not null)
{
    <DataList Items="orders" KeySelector="o => o.Id" MaxItems="3">
        <Header>Last @orders.Count orders</Header>
        <ItemTemplate Context="order">
            <a href="orders/@order.Number">@order.Number</a> @order.Customer <OrderStatusBadge Status="order.Status" />
        </ItemTemplate>
    </DataList>

    <DataList Items="Array.Empty<Order>()" ItemTemplate="o => o.Customer" />
}

@code {
    private IReadOnlyList<Order>? orders;

    protected override async Task OnInitializedAsync() =>
        orders = (await Repository.ListAsync()).Where(o => o.Status != OrderStatus.Cancelled).TakeLast(5).ToList();
}
```

The second `DataList` tries a shortcut: a lambda that returns a string, hoping it converts to `RenderFragment<Order>`. It does not, and the compiler says so:

```console
$ cd orders-ui/OrdersUi
$ dotnet build -v q 2>&1 | grep -o 'error [A-Z0-9]*: [^[]*' | sort -u
error CS0029: Cannot implicitly convert type 'string' to 'Microsoft.AspNetCore.Components.RenderFragment'
error CS1662: Cannot convert lambda expression to intended delegate type because some of the return types in the block are not implicitly convertible to the delegate return type
```

A `RenderFragment<T>` is `Func<T, RenderFragment>`, so the lambda must return a fragment, not a string. Pass the template as child content instead (the type argument is still inferred from `Items`):

```razor
@* file: orders-ui/OrdersUi/Components/Pages/Ordering/RecentOrders.razor *@
@page "/orders/recent"
@using OrdersUi.Client.Components
@inject IOrderRepository Repository

<h1>Recent orders</h1>

@if (orders is not null)
{
    <DataList Items="orders" KeySelector="o => o.Id" MaxItems="3">
        <Header>Last @orders.Count orders</Header>
        <ItemTemplate Context="order">
            <a href="orders/@order.Number">@order.Number</a> @order.Customer <OrderStatusBadge Status="order.Status" />
        </ItemTemplate>
    </DataList>

    <DataList Items="Array.Empty<Order>()">
        <ItemTemplate>@context.Customer</ItemTemplate>
    </DataList>
}

@code {
    private IReadOnlyList<Order>? orders;

    protected override async Task OnInitializedAsync() =>
        orders = (await Repository.ListAsync()).Where(o => o.Status != OrderStatus.Cancelled).TakeLast(5).ToList();
}
```

```console
$ cd orders-ui/OrdersUi
$ dotnet run --urls http://127.0.0.1:51107 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51107/orders/recent
200
$ curl -s http://127.0.0.1:51107/orders/recent | tr -d '\n' | grep -o '<main>.*</main>' | sed -E 's#(</li>|</div>)#\1\n#g'
<main><h1>Recent orders</h1><div class="data-list"><div class="header">Last 5 orders</div>
<ul><li><a href="orders/1035">1035</a> Grace <span class="badge badge-paid">Paid</span></li>
<li><a href="orders/1036">1036</a> Linus <span class="badge badge-paid">Paid</span></li>
<li><a href="orders/1037">1037</a> Alan <span class="badge badge-shipped">Shipped</span></li>
</ul><p class="more">and 2 more</p></div>
<div class="data-list"><p class="empty">Nothing to show.</p></div>
</main>
```

The second list fell back to the component's `DefaultEmpty` fragment. `[CascadingTypeParameter]` (on `DataList`) lets child components written *inside* a `DataList` infer `TItem` from it, which matters for component families like `<Grid Items="orders"><Column Field="..."/></Grid>`, where `Column` is also generic.

Interaction (selection through `SelectedChanged`) is again tested with bUnit. `Render<DataList<Order>>` needs the type argument spelled out; `Add` for a `RenderFragment<T>` parameter accepts a lambda that returns markup as a string:

```csharp
// file: orders-ui/OrdersUi.Tests/TemplatedTests.cs
using Bunit;
using Orders;
using OrdersUi.Client.Components;
using Xunit;

namespace OrdersUi.Tests;

public class TemplatedTests : BunitContext
{
    private static readonly Order[] Orders =
    [
        new(Guid.NewGuid(), 1, "Ada", OrderStatus.New, new DateOnly(2026, 12, 1), []),
        new(Guid.NewGuid(), 2, "Grace", OrderStatus.Paid, new DateOnly(2026, 12, 2), []),
    ];

    [Fact]
    public void Renders_each_item_with_the_template()
    {
        var cut = Render<DataList<Order>>(p => p
            .Add(c => c.Items, Orders)
            .Add(c => c.ItemTemplate, o => $"<b>{o.Customer}</b>"));

        Assert.Equal(["Ada", "Grace"], cut.FindAll("li b").Select(b => b.TextContent));
    }

    [Fact]
    public void Click_raises_SelectedChanged_and_parent_marks_selection()
    {
        Order? selected = null;
        var cut = Render<DataList<Order>>(p => p
            .Add(c => c.Items, Orders)
            .Add(c => c.ItemTemplate, o => o.Customer)
            .Add(c => c.SelectedChanged, (Order o) => selected = o));

        cut.FindAll("li")[1].Click();
        Assert.Equal(2, selected?.Number);

        cut.Render(p => p.Add(c => c.Selected, selected));           // the parent passes it back
        Assert.Equal("selected", cut.FindAll("li")[1].ClassName);
    }

    [Fact]
    public void Custom_empty_template_wins_over_default()
    {
        var cut = Render<DataList<Order>>(p => p
            .Add(c => c.Items, Array.Empty<Order>())
            .Add(c => c.ItemTemplate, o => o.Customer)
            .Add(c => c.Empty, "<em>No orders yet</em>"));

        cut.Find(".data-list").MarkupMatches("<div class=\"data-list\"><em>No orders yet</em></div>");
    }
}
```

```console
$ sh orders-ui/test.sh TemplatedTests
passed OrdersUi.Tests.TemplatedTests.Click_raises_SelectedChanged_and_parent_marks_selection
passed OrdersUi.Tests.TemplatedTests.Custom_empty_template_wins_over_default
passed OrdersUi.Tests.TemplatedTests.Renders_each_item_with_the_template
```

### More component techniques

- **`DynamicComponent`** renders a component chosen at run time: `<DynamicComponent Type="widgetType" Parameters="parameters" />`, with `Parameters` as `IDictionary<string, object>`. Useful for dashboards configured from data.
- **`@ref`** captures a child component instance (`<DataList @ref="list" ... />`, field `DataList<Order>? list;`) so you can call its public methods. The reference is set only after rendering, so use it in event handlers or `OnAfterRender`, never in `OnInitialized`. Prefer parameters; references create tight coupling.
- **Sections** (`<SectionOutlet SectionName="toolbar" />` in a layout and `<SectionContent SectionName="toolbar">...</SectionContent>` in a page) let a page put content into the layout, like `<PageTitle>` does for the `<head>`. Outlet and content must be in the same render mode; the template's warning "Sections cannot connect across render mode boundaries" means they are not.
- **`MarkupString`** outputs raw HTML: `@((MarkupString)html)`. Only for trusted HTML (sanitize user content first).
- **Generic constraints** on `@typeparam` (`where TItem : notnull`) work as in C#.

---

## 11. Forms and validation

### The building blocks

| Component | Purpose |
|---|---|
| `EditForm` | Renders `<form>`, creates an `EditContext` (field state + validation messages) for `Model`, cascades it to the inputs |
| `DataAnnotationsValidator` | Validates with `System.ComponentModel.DataAnnotations` attributes (`[Required]`, `[Range]`, `[StringLength]`, `[EmailAddress]`, `IValidatableObject`) |
| `ValidationSummary` / `ValidationMessage For="() => Model.X"` | Show all messages / the messages of one field |
| `InputText`, `InputTextArea`, `InputNumber<T>`, `InputDate<T>`, `InputCheckbox`, `InputSelect<T>`, `InputRadioGroup<T>` + `InputRadio<T>`, `InputFile`, `InputHidden` (.NET 10) | Inputs that bind with `@bind-Value`, add `valid`/`invalid`/`modified` CSS classes, and report parse errors as validation messages |
| `Label`-like `DisplayName For="() => Model.X"` (.NET 11) | Renders the `[Display(Name=...)]` text of a property |
| `OnValidSubmit` / `OnInvalidSubmit` / `OnSubmit` | Submit callbacks; use `OnSubmit` alone to run validation yourself with `editContext.Validate()` |

The same `EditForm` works in static SSR and in interactive components. The differences are in how the data arrives:

| | Static SSR | Interactive |
|---|---|---|
| Data arrives | As an HTTP form POST; fields bind to the `[SupplyParameterFromForm]` model | Through `@bind-Value` on every change |
| Needs `FormName` | Yes, unique on the page | No |
| Validation runs | On the server when the form posts; since .NET 11 also in the browser before posting (client-side validation, on by default with `DataAnnotationsValidator`) | On every field change and on submit |
| After success | Usually `NavigationManager.NavigateTo` (a redirect: Post/Redirect/Get) | Update state, show a message, or navigate |

### A static SSR order form with nested validation

The model uses .NET 10's improved validation: `[ValidatableType]` on the root type plus `builder.Services.AddValidation()` make `DataAnnotationsValidator` validate **nested objects and collections** (here, every order line). A source generator produces the validation code, so it is also trimming- and AOT-friendly. Two requirements: the model types must be in a `.cs` file (not inside a `.razor` file, because one source generator cannot see another's output), and `AddValidation()` must be called. Without both, only the top-level properties are validated, as in .NET 9 and earlier.

```csharp
// file: orders-ui/OrdersUi/Forms/NewOrderForm.cs
using System.ComponentModel.DataAnnotations;
using Microsoft.Extensions.Validation;

namespace OrdersUi.Forms;

[ValidatableType]
public sealed class NewOrderForm : IValidatableObject
{
    [Required, StringLength(40, MinimumLength = 2)]
    [Display(Name = "Customer name")]
    public string? Customer { get; set; }

    [EmailAddress]
    [Display(Name = "E-mail for the receipt")]
    public string? Email { get; set; }

    public List<LineForm> Lines { get; set; } = [new()];

    // Runs only after all property attributes (including nested ones) passed.
    public IEnumerable<ValidationResult> Validate(ValidationContext context)
    {
        if (Lines.Sum(l => l.Quantity * l.UnitPrice) > 5_000m)
            yield return new ValidationResult("Orders above 5000 need approval.", [nameof(Lines)]);
    }
}

public sealed class LineForm
{
    [Required(ErrorMessage = "SKU is required.")]
    [RegularExpression("^[A-Z]{2,4}-[0-9A-Z]{1,3}$", ErrorMessage = "SKU must look like KB-01.")]
    public string? Sku { get; set; }

    [Range(1, 10)]
    public int Quantity { get; set; } = 1;

    [Range(0.01, 10_000)]
    [Display(Name = "Unit price")]
    public decimal UnitPrice { get; set; }
}
```

`Program.cs` already calls `builder.Services.AddValidation()` ([section 3](#3-the-blazor-web-app-template-and-project-layout)); that call registers the generated validators.

The page. In static SSR the model property must be marked `[SupplyParameterFromForm]` and initialized with `??=` in `OnInitialized`, because on a POST the framework creates and fills it *before* `OnInitialized` runs, and on a GET it is `null`:

```razor
@* file: orders-ui/OrdersUi/Components/Pages/Ordering/NewOrder.razor *@
@page "/orders/new"
@using OrdersUi.Forms
@inject IOrderRepository Repository
@inject NavigationManager Navigation

<PageTitle>New order</PageTitle>
<h1>New order</h1>

<EditForm Model="Model" FormName="new-order" OnValidSubmit="SaveAsync" Enhance>
    <DataAnnotationsValidator />
    <ValidationSummary />

    <label><DisplayName For="() => Model!.Customer" /> <InputText @bind-Value="Model!.Customer" /></label>
    <label><DisplayName For="() => Model!.Email" /> <InputText @bind-Value="Model!.Email" type="email" /></label>

    @for (var i = 0; i < Model!.Lines.Count; i++)
    {
        var line = Model.Lines[i];
        <fieldset>
            <InputText @bind-Value="line.Sku" placeholder="SKU" />
            <InputNumber @bind-Value="line.Quantity" />
            <InputNumber @bind-Value="line.UnitPrice" />
        </fieldset>
    }

    <button type="submit">Place order</button>
</EditForm>

@code {
    [SupplyParameterFromForm] public NewOrderForm? Model { get; set; }

    protected override void OnInitialized() => Model ??= new NewOrderForm();

    private async Task SaveAsync()
    {
        var request = new CreateOrderRequest(Model!.Customer!,
            Model.Lines.Select(l => new OrderItemRequest(l.Sku!, l.Quantity, l.UnitPrice)).ToList());
        var order = await Repository.PlaceAsync(request);
        Navigation.NavigateTo($"/orders/{order.Number}");      // Post/Redirect/Get
    }
}
```

First, look at the `name` attributes of the rendered inputs. When the form is posted, these names are how the values find their way back into `Model`:

```console
$ cd orders-ui/OrdersUi
$ dotnet run --urls http://127.0.0.1:51108 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51108/orders/new
200
$ curl -s http://127.0.0.1:51108/orders/new | grep -o ' name="[^"]*"'
 name="_handler"
 name="Model.Customer"
 name="Model.Email"
 name="line.Sku"
 name="line.Quantity"
 name="line.UnitPrice"
```

The order lines are named `line.Sku`, `line.Quantity` and `line.UnitPrice`: Blazor builds the name from the **text of the binding expression**, and the expression was `line.Sku`, a local variable. A posted `line.Sku` field does not map to anything in `NewOrderForm`, so the lines would come back empty. This is a classic static SSR bug: it works perfectly in interactive mode (where binding does not go through form field names) and breaks silently in SSR.

The fix is to bind through the model, with an index copied into a local variable (copying is still needed, because a lambda that captured the loop variable `i` would see its final value):

```razor
@* file: orders-ui/OrdersUi/Components/Pages/Ordering/NewOrder.razor *@
@page "/orders/new"
@using OrdersUi.Forms
@inject IOrderRepository Repository
@inject NavigationManager Navigation

<PageTitle>New order</PageTitle>
<h1>New order</h1>

<EditForm Model="Model" FormName="new-order" OnValidSubmit="SaveAsync" Enhance>
    <DataAnnotationsValidator />
    <ValidationSummary />

    <label><DisplayName For="() => Model!.Customer" /> <InputText @bind-Value="Model!.Customer" /></label>
    <label><DisplayName For="() => Model!.Email" /> <InputText @bind-Value="Model!.Email" type="email" /></label>

    @for (var i = 0; i < Model!.Lines.Count; i++)
    {
        var index = i;
        <fieldset>
            <InputText @bind-Value="Model.Lines[index].Sku" placeholder="SKU" />
            <InputNumber @bind-Value="Model.Lines[index].Quantity" />
            <InputNumber @bind-Value="Model.Lines[index].UnitPrice" />
        </fieldset>
    }

    <button type="submit">Place order</button>
</EditForm>

@code {
    [SupplyParameterFromForm] public NewOrderForm? Model { get; set; }

    // A one-time message for the next page (TempData, section 14).
    [SupplyParameterFromTempData] public string? FlashMessage { get; set; }

    protected override void OnInitialized() => Model ??= new NewOrderForm();

    private async Task SaveAsync()
    {
        var request = new CreateOrderRequest(Model!.Customer!,
            Model.Lines.Select(l => new OrderItemRequest(l.Sku!, l.Quantity, l.UnitPrice)).ToList());
        var order = await Repository.PlaceAsync(request);
        FlashMessage = $"Order {order.Number} placed.";
        Navigation.NavigateTo($"/orders/{order.Number}");      // Post/Redirect/Get
    }
}
```

Now the names are right, and the .NET 11 client-side validation rules (rendered as JSON in a `<blazor-client-validation-data>` element that `blazor.web.js` reads) include the nested fields too. Then three posts, sent as a browser without JavaScript would send them (the client-side check is skipped, the server validates anyway: never trust the browser):

```console
$ cd orders-ui/OrdersUi
$ dotnet run --urls http://127.0.0.1:51109 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51109/orders/new
200
$ curl -s http://127.0.0.1:51109/orders/new | grep -o ' name="[^"]*"'
 name="_handler"
 name="Model.Customer"
 name="Model.Email"
 name="Model.Lines[0].Sku"
 name="Model.Lines[0].Quantity"
 name="Model.Lines[0].UnitPrice"
$ curl -s http://127.0.0.1:51109/orders/new | grep -o 'data-rules="[^"]*"' | sed 's/^data-rules="//; s/"$//; s/&quot;/"/g' | python3 -c 'import json,sys; [print(f["name"], "->", ", ".join(r["name"] for r in f["rules"])) for f in json.load(sys.stdin)["fields"]]'
Model.Customer -> required, length
Model.Email -> email
Model.Lines[0].Sku -> required, regex
Model.Lines[0].Quantity -> range
Model.Lines[0].UnitPrice -> range
$ curl -s -d '_handler=new-order' -d 'Model.Customer=A' -d 'Model.Email=not-an-email' -d 'Model.Lines[0].Sku=kb01' -d 'Model.Lines[0].Quantity=20' -d 'Model.Lines[0].UnitPrice=abc' http://127.0.0.1:51109/orders/new | grep -o '<li class="validation-message">[^<]*</li>' | sed "s/<[^>]*>//g; s/&#x27;/'/g"
The value 'abc' is not valid for 'UnitPrice'.
The field Unit price must be between 0.01 and 10000.
The field Customer name must be a string with a minimum length of 2 and a maximum length of 40.
The E-mail for the receipt field is not a valid e-mail address.
SKU must look like KB-01.
The field Quantity must be between 1 and 10.
$ curl -s -d '_handler=new-order' -d 'Model.Customer=Ada' -d 'Model.Lines[0].Sku=MON-27' -d 'Model.Lines[0].Quantity=10' -d 'Model.Lines[0].UnitPrice=999' http://127.0.0.1:51109/orders/new | grep -o '<li class="validation-message">[^<]*</li>' | sed "s/<[^>]*>//g; s/&#x27;/'/g"
Orders above 5000 need approval.
$ curl -s -i -d '_handler=new-order' -d 'Model.Customer=Ada' -d 'Model.Lines[0].Sku=KB-01' -d 'Model.Lines[0].Quantity=2' -d 'Model.Lines[0].UnitPrice=49.90' http://127.0.0.1:51109/orders/new | grep -i -E '^(HTTP|location)'
HTTP/1.1 302 Found
Location: http://127.0.0.1:51109/orders/1041
$ curl -s http://127.0.0.1:51109/orders/1041 | sed -n '/<main>/,/<\/main>/p'
<main>
    <div class="order-summary"><h2>Order 1041 <span class="badge badge-new" title="Current status">New</span></h2>
    <p>Customer: Ada, placed on 2026-12-08</p>
    <ul><li>2 x KB-01 at 49.90 = 99.80</li></ul>
    <p class="total">Total: 99.80</p></div></main>
```

What the three posts show:

1. **Invalid fields.** Every rule fired, including those of the nested line (`Lines[0].Sku`, `Quantity`), thanks to `[ValidatableType]` + `AddValidation()`. `UnitPrice=abc` could not be converted: form binding reported "The value 'abc' is not valid for 'UnitPrice'" (with the property name, not the display name) and left the property at 0, so the `[Range]` rule fired as well. The class-level `Validate` method did not run, because property validation failed first.
2. **Valid fields, invalid object.** All properties passed, so `IValidatableObject.Validate` ran and rejected the 9990 total.
3. **Valid.** `OnValidSubmit` placed order 1041 and `NavigateTo` produced a **302 redirect** to the new order: the Post/Redirect/Get pattern, so a browser refresh does not post the order again.

In a browser with JavaScript, the first post would not even leave the page: the .NET 11 client-side validation shows the same messages immediately (except the class-level rule, which only the server can run). With `Enhance`, the server's answer is patched into the page without a reload.

### Interactive forms

In an interactive component the same `EditForm` validates as the user types. The model below lives in the client project, so it can run in WebAssembly. One extra technique: errors that only the server can detect (an unknown SKU) are added to a **`ValidationMessageStore`**, so they appear next to the field like any other validation message.

```csharp
// file: orders-ui/OrdersUi.Client/Components/QuickOrderModel.cs
using System.ComponentModel.DataAnnotations;

namespace OrdersUi.Client.Components;

public sealed class QuickOrderModel
{
    [Required, RegularExpression("^[A-Z]{2,4}-[0-9A-Z]{1,3}$", ErrorMessage = "SKU must look like KB-01.")]
    public string? Sku { get; set; }

    [Range(1, 10)]
    public int Quantity { get; set; } = 1;
}
```

```razor
@* file: orders-ui/OrdersUi.Client/Components/QuickOrderForm.razor *@
<EditForm EditContext="editContext" OnValidSubmit="SubmitAsync">
    <DataAnnotationsValidator />
    <InputText class="sku" @bind-Value="model.Sku" />
    <ValidationMessage For="() => model.Sku" />
    <InputNumber class="qty" @bind-Value="model.Quantity" />
    <ValidationMessage For="() => model.Quantity" />
    <button type="submit">Order</button>
</EditForm>
<p class="result">@result</p>

@code {
    private readonly QuickOrderModel model = new();
    private EditContext editContext = default!;
    private ValidationMessageStore serverErrors = default!;
    private string result = "";

    [Parameter, EditorRequired] public Func<QuickOrderModel, Task<string?>> Submit { get; set; } = default!;

    protected override void OnInitialized()
    {
        editContext = new EditContext(model);
        serverErrors = new ValidationMessageStore(editContext);
        // Clear the server error for a field as soon as the user edits it.
        editContext.OnFieldChanged += (_, e) => serverErrors.Clear(e.FieldIdentifier);
    }

    private async Task SubmitAsync()
    {
        var error = await Submit(model);              // null = accepted, otherwise an error for the SKU
        if (error is null)
        {
            result = $"Ordered {model.Quantity} x {model.Sku}";
            return;
        }
        serverErrors.Add(() => model.Sku, error);
        editContext.NotifyValidationStateChanged();
    }
}
```

```csharp
// file: orders-ui/OrdersUi.Tests/FormTests.cs
using Bunit;
using OrdersUi.Client.Components;
using Xunit;

namespace OrdersUi.Tests;

public class FormTests : BunitContext
{
    private static readonly HashSet<string> KnownSkus = ["KB-01", "MS-02"];

    private IRenderedComponent<QuickOrderForm> RenderForm() =>
        Render<QuickOrderForm>(p => p.Add(c => c.Submit,
            m => Task.FromResult(KnownSkus.Contains(m.Sku!) ? null : $"Unknown SKU {m.Sku}.")));

    // .NET 11 renders a hidden, empty placeholder for every ValidationMessage: skip those.
    private static string[] Messages(IRenderedComponent<QuickOrderForm> cut) =>
        cut.FindAll(".validation-message:not([hidden])").Select(e => e.TextContent).ToArray();

    [Fact]
    public void Submitting_an_empty_form_shows_messages_and_does_not_submit()
    {
        var cut = RenderForm();
        cut.Find("form").Submit();

        Assert.Equal(["The Sku field is required."], Messages(cut));
        Assert.Equal("", cut.Find(".result").TextContent);
        Assert.Contains("invalid", cut.Find("input.sku").ClassName);
    }

    [Fact]
    public void Field_is_validated_on_change()
    {
        var cut = RenderForm();
        cut.Find("input.qty").Change("42");

        Assert.Equal(["The field Quantity must be between 1 and 10."], Messages(cut));
    }

    [Fact]
    public void Server_error_appears_next_to_the_field_and_clears_on_edit()
    {
        var cut = RenderForm();
        cut.Find("input.sku").Change("ZZ-9");
        cut.Find("form").Submit();
        Assert.Equal(["Unknown SKU ZZ-9."], Messages(cut));

        cut.Find("input.sku").Change("KB-01");
        Assert.Empty(Messages(cut));
        cut.Find("form").Submit();
        Assert.Equal("Ordered 1 x KB-01", cut.Find(".result").TextContent);
    }
}
```

```console
$ sh orders-ui/test.sh FormTests
passed OrdersUi.Tests.FormTests.Field_is_validated_on_change
passed OrdersUi.Tests.FormTests.Server_error_appears_next_to_the_field_and_clears_on_edit
passed OrdersUi.Tests.FormTests.Submitting_an_empty_form_shows_messages_and_does_not_submit
```

The comment on `Messages` records another .NET 11 change found while writing these tests: `<ValidationMessage>` now always renders `<div class="validation-message" data-valmsg-for="model.Sku" hidden></div>`, even when there is no message, so that client-side validation in static SSR has a place to write into. Tests (and CSS) that counted `.validation-message` elements saw extra empty entries; select `:not([hidden])`.

### More on forms

- **Async validation (.NET 11)**: `AsyncValidationAttribute` and `IAsyncValidatableObject` run inside `DataAnnotationsValidator`; `EditContext.IsValidationPending(field)` lets the UI show "Checking availability...". Before .NET 11, run async checks in the submit handler and report them through a `ValidationMessageStore` as above.
- **FluentValidation** is popular for complex rules; Blazor has no built-in adapter, and community packages (for example `Blazored.FluentValidation`) provide a `<FluentValidationValidator />` component. [Guide 12](12-architecture-and-design.md) compares the two validation styles.
- **`InputFile`** gives you `IBrowserFile` objects; read them with `OpenReadStream(maxAllowedSize)` (default limit 500 KB) and stream them to storage. On Server, the bytes travel over the circuit.
- **Display names** in messages come from `[Display(Name = ...)]`; the `DisplayName` component (.NET 11) renders the same text as a label, so labels and messages stay consistent.
- **Antiforgery** is handled automatically ([section 5](#5-streaming-rendering-enhanced-navigation-and-enhanced-forms)); interactive forms do not post over HTTP, so it does not apply to them.
- **Multiple forms** on one static page need distinct `FormName`s; a form inside a reusable component can get a scoped name with `<FormMappingScope Name="...">`.

---

## 12. Routing and navigation

### Route templates

`@page` turns a component into a page. A component may have several `@page` lines. The `Router` (in `Routes.razor`) scans the assemblies for them at startup.

| Template | Matches |
|---|---|
| `@page "/orders"` | `/orders` (case-insensitive) |
| `@page "/orders/{Number:int}"` | `/orders/1002`; `Number` is bound to a `[Parameter] public int Number` |
| `@page "/orders/{Id:guid}"` | A GUID |
| `@page "/reports/{Year:int}/{Month:int?}"` | Optional parameter: the property must be nullable (`int?`) |
| `@page "/files/{*Path}"` | Catch-all: `/files/a/b/c.txt` gives `Path = "a/b/c.txt"` |
| `@page "/search/{Term:nonfile}"` | Excludes values that look like file names |

Constraints: `bool`, `datetime`, `decimal`, `double`, `float`, `guid`, `int`, `long`, `nonfile`. Constraints only *select* a route; they are not validation. A route parameter without a constraint is a string. In a Blazor Web App every page is also a real ASP.NET Core endpoint (that is what `MapRazorComponents` does), so `/orders/1002` works on a full page load, with the same templates as minimal APIs.

Query strings bind to `[SupplyParameterFromQuery]` properties (shown in [section 5](#5-streaming-rendering-enhanced-navigation-and-enhanced-forms)); names are case-insensitive, and arrays bind from repeated keys (`?tag=a&tag=b`).

### NavigationManager

Inject `NavigationManager` to read the URL and to navigate from code:

| Member | Use |
|---|---|
| `Uri`, `BaseUri` | Current absolute URI, and the app's base (`<base href>`) |
| `ToBaseRelativePath(uri)` | `"orders/1002"` from an absolute URI |
| `NavigateTo("/orders/1002")` | Navigate (enhanced navigation if possible) |
| `NavigateTo(url, forceLoad: true)` | Full page reload (needed for non-Blazor endpoints, e.g. a login that sets cookies) |
| `NavigateTo(url, replace: true)` | Replace the history entry instead of pushing one |
| `NavigateTo(url, new NavigationOptions { RelativeToCurrentUri = true })` | .NET 11: resolve a relative URL against the current page instead of the base |
| `GetUriWithQueryParameter("page", 2)` / `GetUriWithQueryParameters(dict)` | Build URLs that change only some query values |
| `GetUriWithFragment("section-1")` | .NET 11: same page, with `#section-1` |
| `Refresh(forceReload: false)` | Reload the current page (enhanced navigation) |
| `NotFound()` | .NET 10: render the Not Found page (404 in static SSR) |
| `LocationChanged` event, `RegisterLocationChangingHandler` | React to navigation; the second can *cancel* it (e.g. "unsaved changes") |

`NavigateTo` during **static SSR** works by sending a redirect. Historically it threw a `NavigationException` that the framework caught, which confused debuggers and broke `try/catch` blocks around it. .NET 10 added `<BlazorDisableThrowNavigationException>true</BlazorDisableThrowNavigationException>` (set by the template): `NavigateTo` then just records the redirect, and **the code after it keeps running**. The redirect is real, as the `302` in [section 11](#11-forms-and-validation) showed. If you upgrade old code, check for statements after `NavigateTo` that were never executed before.

The `<NavLink>` component renders an `<a>` and adds the CSS class `active` when its `href` matches the current URL (`Match="NavLinkMatch.All"` for an exact match, `Prefix` by default). The layout's `<nav>` in this app uses plain links; the template uses `NavLink`.

### Not found and errors

- **Unknown URL** → the `Router`'s `NotFoundPage` (since .NET 10; the old `<NotFound>` render fragment is no longer used in Blazor Web Apps) together with `UseStatusCodePagesWithReExecute("/not-found")` for URLs that never reach the router.
- **Known route, missing data** → call `NavigationManager.NotFound()`, as `OrderDetails` does. In static SSR the response gets status 404; in interactive mode the router renders the Not Found page; with streaming rendering it works without a reload.

### Focus and page titles

`<FocusOnNavigate RouteData="routeData" Selector="h1" />` in `Routes.razor` moves the keyboard focus to the first `<h1>` after each navigation, which screen readers rely on. `<PageTitle>` sets `<title>`, and `<HeadContent>` adds tags (meta description, canonical link) to `<head>` through the `<HeadOutlet>` in `App.razor`.

---

## 13. Layouts

A **layout** is a component that inherits `LayoutComponentBase` and renders `@Body` where the page goes. The router applies `DefaultLayout`; a page can choose another one with `@layout`, and a whole folder can get one through an `_Imports.razor` file in that folder (`@layout AdminLayout` there applies to every component below it). Layouts can be nested: a layout can itself have `@layout`.

```razor
@* file: orders-ui/OrdersUi/Components/Layout/AdminLayout.razor *@
@inherits LayoutComponentBase
@layout MainLayout

<div class="admin">
    <aside>Admin tools</aside>
    @Body
</div>
```

```razor
@* file: orders-ui/OrdersUi/Components/Pages/Admin/_Imports.razor *@
@layout AdminLayout
```

```razor
@* file: orders-ui/OrdersUi/Components/Pages/Admin/Dashboard.razor *@
@page "/admin"

<h1>Dashboard</h1>
<p>@count orders today.</p>

@code {
    private int count = 3;
}
```

```console
$ cd orders-ui/OrdersUi
$ dotnet run --urls http://127.0.0.1:51110 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51110/admin
200
$ curl -s http://127.0.0.1:51110/admin | sed -n '/<nav>/,/<\/main>/p'
<body><nav><a href>Home</a> | <a href="orders">Orders</a></nav>
<main><div class="admin"><aside>Admin tools</aside>
    <h1>Dashboard</h1>
<p>3 orders today.</p></div></main>
```

The admin page sits inside `AdminLayout`, which sits inside `MainLayout`. Facts about layouts:

- A layout is rendered in the **same render mode as the page** only if the whole app is interactive. With per-page interactivity, layouts are static: a button in the layout cannot have an `@onclick`. Put interactive parts of the layout (a user menu, a cart counter) in their own components with a render mode, or make the app globally interactive.
- `@Body` is a `RenderFragment`, which is why a layout cannot be given a render mode per page ([section 4](#4-render-modes)).
- `LayoutView` renders arbitrary content inside a layout outside of routing (rarely needed).

---

## 14. State management and persisting prerendered state

"State" in a Blazor app lives in different places with different lifetimes. Choosing the right place is most of the design work.

| Where | Lifetime | Typical use |
|---|---|---|
| Fields of a component | Until the component is disposed | Form input, UI toggles |
| Parent component, passed down as parameters / cascading values | Until the parent is disposed | Shared state of a page |
| A **scoped service** ("state container") | Interactive Server: the circuit (one browser tab). WebAssembly: the app in that tab. Static SSR: **one HTTP request** | Shopping cart, wizard steps, user preferences in memory |
| URL (route and query) | As long as the link exists; bookmarkable | Filters, paging, selected tab |
| Browser storage (`localStorage`, `sessionStorage`) | Survives reloads | Drafts, preferences. On Server, `ProtectedLocalStorage`/`ProtectedSessionStorage` encrypt the values |
| TempData / Session (static SSR, .NET 11) | Next request (TempData) / the session | Flash messages after a redirect |
| Server database | Forever | Everything that matters |
| `[PersistentState]` | From prerendering to the interactive instance (and across circuit pauses) | Avoid loading data twice |

### A state container service

A scoped service with an event lets unrelated components share state. Components subscribe in `OnInitialized` and **must unsubscribe in `Dispose`**, or the service keeps every disposed component alive (a memory leak in Interactive Server, where the service lives as long as the circuit).

```csharp
// file: orders-ui/OrdersUi.Client/Components/CartState.cs
using Orders;

namespace OrdersUi.Client.Components;

public sealed class CartState
{
    private readonly List<OrderItem> _items = [];

    public IReadOnlyList<OrderItem> Items => _items;
    public decimal Total => _items.Sum(i => i.LineTotal);

    public event Action? Changed;

    public void Add(OrderItem item)
    {
        _items.Add(item);
        Changed?.Invoke();
    }
}
```

```razor
@* file: orders-ui/OrdersUi.Client/Components/CartBadge.razor *@
@implements IDisposable
@inject CartState Cart

<span class="cart-badge">@Cart.Items.Count items, <Money Amount="Cart.Total" /></span>

@code {
    protected override void OnInitialized() => Cart.Changed += OnCartChanged;

    // The event may be raised from another component's handler: re-render through InvokeAsync.
    private void OnCartChanged() => InvokeAsync(StateHasChanged);

    public void Dispose() => Cart.Changed -= OnCartChanged;
}
```

```csharp
// file: orders-ui/OrdersUi.Tests/StateContainerTests.cs
using Bunit;
using Microsoft.Extensions.DependencyInjection;
using Orders;
using OrdersUi.Client.Components;
using Xunit;

namespace OrdersUi.Tests;

public class StateContainerTests : BunitContext
{
    [Fact]
    public void Badge_updates_when_another_component_adds_to_the_cart()
    {
        Services.AddScoped<CartState>();
        var badge = Render<CartBadge>();
        var editor = Render<OrderLineEditor>(p => p.Add(c => c.OnAdd,
            (OrderItem item) => Services.GetRequiredService<CartState>().Add(item)));

        editor.Find("input.sku").Input("kb-01");
        editor.Find("input.price").Change("10");
        editor.Find("button.add").Click();

        badge.MarkupMatches("<span class=\"cart-badge\">1 items, <span class=\"money\">10.00</span></span>");
    }

    [Fact]
    public async Task Disposed_badge_unsubscribes()
    {
        Services.AddScoped<CartState>();
        var cart = Services.GetRequiredService<CartState>();
        Render<CartBadge>();

        await DisposeComponentsAsync();         // like navigating away
        cart.Add(new OrderItem("X-1", 1, 1m));  // must not touch the disposed component

        Assert.Single(cart.Items);
    }
}
```

```console
$ sh orders-ui/test.sh StateContainerTests
passed OrdersUi.Tests.StateContainerTests.Badge_updates_when_another_component_adds_to_the_cart
passed OrdersUi.Tests.StateContainerTests.Disposed_badge_unsubscribes
```

### Persisting prerendered state with `[PersistentState]`

[Section 8](#8-component-lifecycle) ended with the double initialization problem: an interactive component that loads data in `OnInitializedAsync` loads it once during prerendering on the server and again when it becomes interactive. Besides doing the work twice, the user sees the data, then "Loading...", then the data again.

Since .NET 10, mark a **public** property with `[PersistentState]` and write the loading code with `??=`. During prerendering, the framework serializes the property (as JSON) into the page. When the interactive instance starts, the framework restores the property *before* `OnInitializedAsync`, so `??=` skips the second load:

```razor
@* file: orders-ui/OrdersUi.Client/Components/TopCustomers.razor *@
@inject IOrderRepository Repository

<div class="top-customers">
    @if (Data is null)
    {
        <p>Loading...</p>
    }
    else
    {
        <ol>
            @foreach (var row in Data.Rows)
            {
                <li>@row.Customer: <Money Amount="row.Total" /></li>
            }
        </ol>
        <p class="source">Running on @RendererInfo.Name, data loaded on @Data.LoadedOn</p>
    }
</div>

@code {
    public sealed record Row(string Customer, decimal Total);
    public sealed record Snapshot(string LoadedOn, List<Row> Rows);

    [PersistentState]
    public Snapshot? Data { get; set; }

    protected override async Task OnInitializedAsync()
    {
        Data ??= await LoadAsync();          // skipped when the value was restored
    }

    private async Task<Snapshot> LoadAsync()
    {
        var orders = await Repository.ListAsync();
        var rows = orders.GroupBy(o => o.Customer)
            .Select(g => new Row(g.Key, g.Sum(o => o.Total)))
            .OrderByDescending(r => r.Total).Take(3).ToList();
        return new Snapshot(RendererInfo.Name, rows);
    }
}
```

```razor
@* file: orders-ui/OrdersUi/Components/Pages/Ordering/Stats.razor *@
@page "/orders/stats"
@using OrdersUi.Client.Components

<h1>Top customers</h1>
<TopCustomers @rendermode="InteractiveWebAssembly" />
```

The prerendered page carries the state in an HTML comment at the end, `<!--Blazor-WebAssembly-Component-State:...-->`. For WebAssembly it is Base64 JSON (for Server it is encrypted, because it goes back to the server). Decoding it shows exactly what will be restored in the browser:

```console
$ cd orders-ui/OrdersUi
$ dotnet run --urls http://127.0.0.1:51111 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51111/orders/stats
200
$ curl -s http://127.0.0.1:51111/orders/stats | sed -n '/<main>/,/<\/main>/p' | sed -E 's/<!--Blazor:[^>]*-->//g'
<main><h1>Top customers</h1>
<!--Blazor-Configuration:eyJ3ZWJBc3NlbWJseSI6eyJlbnZpcm9ubWVudE5hbWUiOiJQcm9kdWN0aW9uIiwiZW52aXJvbm1lbnRWYXJpYWJsZXMiOnt9fSwic2VydmVyIjp7fSwic3NyIjp7fX0=--><div class="top-customers"><ol><li>Ada: <span class="money">5739.00</span></li><li>Grace: <span class="money">5367.00</span></li><li>Alan: <span class="money">4855.00</span></li></ol>
        <p class="source">Running on Static, data loaded on Static</p></div></main>
$ curl -s http://127.0.0.1:51111/orders/stats | grep -o 'Blazor-WebAssembly-Component-State:[^-]*' | cut -d: -f2 | base64 -d | python3 -c 'import json,sys,base64; [print(k[:12] + "… =>", base64.b64decode(v).decode()[:200]) for k, v in json.load(sys.stdin).items()]'
<any>… => {"loadedOn":"Static","rows":[{"customer":"Ada","total":5739},{"customer":"Grace","total":5367},{"customer":"Alan","total":4855}]}
<any>… => "./_framework/resource-collection.<any>.js"
Microsoft.As… => [{"assembly":"Microsoft.AspNetCore.Components.Endpoints","fullTypeName":"Microsoft.AspNetCore.Components.ResourceCollectionProvider"},{"assembly":"Microsoft.AspNetCore.Components.Web","fullTypeName":"
```

The prerendered HTML already shows the data ("loaded on Static"). The persisted state holds three entries: the first is our `Snapshot` as JSON; the other two belong to the framework itself (the URL of the static-asset manifest and the list of services whose state it persists). Our entry is stored under a key that the framework computes from the component's type and position, so two instances of the same component on one page do not collide. In the browser, the WebAssembly instance restores `Data` from it, `Data ??= ...` skips the HTTP call, and the paragraph keeps saying "data loaded on Static" while `RendererInfo.Name` becomes `WebAssembly`.

Options and rules:

| Option | Effect |
|---|---|
| `[PersistentState(AllowUpdates = true)]` | Also update the value during later **enhanced navigations** (by default, state is restored only when the component first becomes interactive, so user edits are not overwritten) |
| `RestoreBehavior = RestoreBehavior.SkipInitialValue` | Do not restore the prerendered value |
| `RestoreBehavior = RestoreBehavior.SkipLastSnapshot` | Do not restore after a circuit reconnection/pause |
| `builder.Services.AddRazorComponents().RegisterPersistentService<T>(renderMode)` | Persist `[PersistentState]` properties of a *service* |

- The property must be **public** and its type JSON-serializable. Do not persist secrets: for WebAssembly the state is readable in the page source, as shown above.
- Keep it small: everything is embedded in the HTML of every prerendered response.
- Before .NET 10 you write the same thing imperatively with the `PersistentComponentState` service:

```csharp
// .NET 8/9 style, still supported
@implements IDisposable
@inject PersistentComponentState AppState

private PersistingComponentStateSubscription subscription;

protected override async Task OnInitializedAsync()
{
    subscription = AppState.RegisterOnPersisting(() =>
    {
        AppState.PersistAsJson(nameof(Data), Data);
        return Task.CompletedTask;
    });
    if (!AppState.TryTakeFromJson<Snapshot>(nameof(Data), out var restored))
        restored = await LoadAsync();
    Data = restored;
}

public void Dispose() => subscription.Dispose();
```

The alternative to persisting state is to **turn prerendering off** for that component (`new InteractiveWebAssemblyRenderMode(prerender: false)`): simpler, but the user sees an empty area until WebAssembly has started, and search engines see nothing.

### TempData for static SSR (.NET 11)

After a Post/Redirect/Get, the page you redirect to often needs a one-time message ("Order 1041 placed"). .NET 11 brings MVC's **TempData** to Razor components: values written in one request are available in the next request and then removed. They travel in a cookie by default. Read and write a single value with `[SupplyParameterFromTempData]`, or the whole dictionary through the `ITempData` cascading parameter.

The new-order page of [section 11](#11-forms-and-validation) already writes `FlashMessage` before redirecting. The details page shows it once:

```razor
@* file: orders-ui/OrdersUi/Components/Pages/Ordering/OrderDetails.razor *@
@page "/orders/{Number:int}"
@using OrdersUi.Client.Components
@inject IOrderRepository Repository
@inject NavigationManager Navigation

@if (flash is not null)
{
    <p class="flash">@flash</p>
}
@if (order is not null)
{
    <PageTitle>Order @order.Number</PageTitle>
    <OrderSummary Order="order" />
}

@code {
    [Parameter] public int Number { get; set; }

    [SupplyParameterFromTempData] public string? FlashMessage { get; set; }

    private Order? order;
    private string? flash;

    protected override void OnInitialized()
    {
        flash = FlashMessage;
        FlashMessage = null;        // consume it: the property's value is written back at the end of the request
    }

    protected override async Task OnParametersSetAsync()
    {
        order = await Repository.FindAsync(Number);
        if (order is null)
        {
            Navigation.NotFound();
        }
    }
}
```

A `curl` cookie jar plays the browser: post the form, follow the redirect, then load the same page again:

```console
$ cd orders-ui/OrdersUi
$ dotnet run --urls http://127.0.0.1:51112 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51112/orders/new
200
$ curl -s -L -c jar.txt -b jar.txt -d '_handler=new-order' -d 'Model.Customer=Grace' -d 'Model.Lines[0].Sku=USB-C' -d 'Model.Lines[0].Quantity=3' -d 'Model.Lines[0].UnitPrice=9.99' http://127.0.0.1:51112/orders/new | grep -o '<p class="flash">.*</p>\|<h2>.*</h2>'
<p class="flash">Order 1041 placed.</p>
<h2>Order 1041 <span class="badge badge-new" title="Current status">New</span></h2>
$ curl -s -c jar.txt -b jar.txt http://127.0.0.1:51112/orders/1041 | grep -o 'class="flash"' | wc -l
0
```

The message appeared once and is gone on the second load. Note the two lines in `OnInitialized`: a `[SupplyParameterFromTempData]` property is **read and write**. At the end of the request, the framework writes the property's current value back into TempData. A first version of this page displayed `FlashMessage` directly, and the message then appeared on *every* later visit, because each request read it and wrote it back. Setting the property to `null` after copying it consumes the message. (The `ITempData` cascading parameter offers MVC's `Peek` and `Keep` for finer control.) For values that must stay, use `[SupplyParameterFromSession]` (.NET 11; requires `AddSession()` and `app.UseSession()`).

---

## 15. Dependency injection in components

Components get services from the same container as the rest of ASP.NET Core ([guide 06](06-hosting-di-config-logging.md)):

- `@inject IOrderRepository Repository` in Razor, or `[Inject] public IOrderRepository Repository { get; set; } = default!;` in a code-behind file. Injection is by **property**, because the framework creates components itself; constructor injection is supported since .NET 9 (`public partial class OrderSummary(IOrderRepository repository)` in code-behind), and keyed services work with `[Inject(Key = "...")]`.
- Injected services are available from `OnInitialized` on, never in the constructor body.

### Lifetimes are different in Blazor

| Lifetime | Static SSR | Interactive Server | Interactive WebAssembly |
|---|---|---|---|
| Singleton | Whole app, all users | Whole app, **all users** | The browser tab |
| Scoped | One HTTP request | **One circuit**: one tab, minutes to hours | The browser tab (same as singleton) |
| Transient | New each time | New each time | New each time |

Consequences:

1. **Never keep per-user data in a singleton** in a Server app: every user sees it. In WebAssembly the same code works, which hides the bug.
2. **A scoped `DbContext` in Interactive Server lives as long as the circuit.** It caches entities, it is not thread-safe, and two concurrent event handlers can use it at the same time ("A second operation was started on this context instance..."). Register `AddDbContextFactory<OrdersDb>()` and create a short-lived context per operation:

```csharp
@inject IDbContextFactory<OrdersDb> DbFactory

private async Task SaveAsync()
{
    await using var db = await DbFactory.CreateDbContextAsync();
    db.Orders.Add(order);
    await db.SaveChangesAsync();
}
```

3. **`OwningComponentBase<TService>`** gives a component its *own* DI scope that ends when the component is disposed. Use it when a component needs scoped services with the component's lifetime instead of the circuit's (since .NET 10 it also implements `IAsyncDisposable`).
4. Services that need `HttpContext` (`IHttpContextAccessor`) do not work in interactive components: there is no HTTP request. Read what you need during prerendering and pass it on (for example as a persisted value or a cascading value), or use `AuthenticationStateProvider` for the user.
5. **Services in Auto and WebAssembly components** must exist in *both* containers: the server's (for prerendering and Server mode) and the browser's `Program.cs`. This app does it with one interface and two implementations: `InMemoryOrderRepository` on the server, `HttpOrderRepository` in the browser. Forgetting the browser registration gives "Cannot provide a value for property 'Repository' on type ... There is no registered service of type ..." only when the component starts in WebAssembly.

---

## 16. JavaScript interop

Blazor components can call JavaScript, and JavaScript can call .NET. You need it for browser APIs that Blazor does not wrap (clipboard, geolocation, `IntersectionObserver`), for existing JS libraries (charts, maps, editors), and for focus or scroll control.

### Calling JavaScript from .NET

`IJSRuntime` (inject it as `JS`) has:

| Method | Use |
|---|---|
| `InvokeVoidAsync("fn", args...)` | Call a global function, ignore the result (analyzer BL0010 in .NET 11 suggests it when you call `InvokeAsync<object>` and drop the result) |
| `InvokeAsync<T>("fn", args...)` | Call and deserialize the result from JSON |
| `InvokeAsync<IJSObjectReference>("import", "./path/module.js")` | Load an **ES module**; then call its exports on the returned reference. The recommended way: no global functions |
| `InvokeConstructorAsync`, `GetValueAsync<T>`, `SetValueAsync<T>` (.NET 10) | `new X(...)`, read or write a JS property, without writing wrapper functions |
| `ElementReference.FocusAsync()` | Focus an element captured with `@ref` |

Arguments and results are serialized with `System.Text.Json`. An `ElementReference` argument arrives in JavaScript as the DOM element.

**JavaScript only exists in an interactive browser session.** During static SSR and prerendering there is no browser to call, and `IJSRuntime` throws `InvalidOperationException` ("JavaScript interop calls cannot be issued at this time..."). Make JS calls from **`OnAfterRenderAsync`** or event handlers, never from `OnInitializedAsync`. On Server, a call can also fail with `JSDisconnectedException` when the user has closed the tab; catch it in `DisposeAsync`.

A copy-to-clipboard button with a **collocated JS module**: a `.razor.js` file next to the component is published as a static asset automatically.

```js
// file: orders-ui/OrdersUi.Client/Components/CopyButton.razor.js
export async function copy(text) {
  await navigator.clipboard.writeText(text);
  return text.length;
}

export function select(element) {
  element.select();
}
```

```razor
@* file: orders-ui/OrdersUi.Client/Components/CopyButton.razor *@
@implements IAsyncDisposable
@inject IJSRuntime JS

<input @ref="input" readonly value="@Text" />
<button @onclick="CopyAsync" disabled="@(module is null)">Copy</button>
<span class="result">@result</span>

@code {
    [Parameter, EditorRequired] public string Text { get; set; } = "";

    private ElementReference input;
    private IJSObjectReference? module;
    private string result = "";

    protected override async Task OnAfterRenderAsync(bool firstRender)
    {
        if (firstRender)
        {
            // The .Client project of a Blazor Web App is served from the app root.
            // In a Razor class library the path would be ./_content/<LibraryName>/...
            module = await JS.InvokeAsync<IJSObjectReference>("import", "./Components/CopyButton.razor.js");
            StateHasChanged();                     // enable the button
        }
    }

    private async Task CopyAsync()
    {
        await module!.InvokeVoidAsync("select", input);
        var length = await module.InvokeAsync<int>("copy", Text);
        result = $"Copied {length} characters";
    }

    public async ValueTask DisposeAsync()
    {
        try
        {
            if (module is not null) await module.DisposeAsync();
        }
        catch (JSDisconnectedException)
        {
            // The circuit is gone (tab closed): nothing to clean up in the browser.
        }
    }
}
```

The module is a static asset of the client project. Like all static assets, it also gets a fingerprinted name, and the import map in `App.razor` (`<ImportMap />`) maps the plain name to it, so `import` with the plain name gets the cache-friendly file. (The server runs in the `Development` environment here. Without publishing, the files of *referenced* projects are served from their build folders only in Development; in Production, `dotnet run` answers with empty bodies and logs "The application is not running against the published output and Static Web Assets are not enabled". Real deployments use `dotnet publish`, which copies everything into `wwwroot`.)

```console
$ cd orders-ui/OrdersUi
$ ASPNETCORE_ENVIRONMENT=Development dotnet run --urls http://127.0.0.1:51113 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51113/Components/CopyButton.razor.js
200
$ curl -s http://127.0.0.1:51113/Components/CopyButton.razor.js | head -4
// file: orders-ui/OrdersUi.Client/Components/CopyButton.razor.js
export async function copy(text) {
  await navigator.clipboard.writeText(text);
  return text.length;
$ curl -s http://127.0.0.1:51113/ | grep -o '"./Components/CopyButton.razor.js": "[^"]*"'
"./Components/CopyButton.razor.js": "./Components/CopyButton.<any>.razor.js"
```

bUnit has a fake `IJSRuntime`. In its default **strict** mode, any JS call that the test did not set up fails the test, which documents exactly which calls a component makes:

```csharp
// file: orders-ui/OrdersUi.Tests/JsInteropTests.cs
using Bunit;
using OrdersUi.Client.Components;
using Xunit;

namespace OrdersUi.Tests;

public class JsInteropTests : BunitContext
{
    private const string ModulePath = "./Components/CopyButton.razor.js";

    [Fact]
    public void Copies_through_the_module()
    {
        var module = JSInterop.SetupModule(ModulePath);
        module.SetupVoid("select", _ => true).SetVoidResult();
        module.Setup<int>("copy", "ORD-1002").SetResult(8);

        var cut = Render<CopyButton>(p => p.Add(c => c.Text, "ORD-1002"));
        cut.Find("button").Click();

        cut.Find(".result").MarkupMatches("<span class=\"result\">Copied 8 characters</span>");
        var call = Assert.Single(module.Invocations["copy"]);
        Assert.Equal("ORD-1002", call.Arguments[0]);
    }

    [Fact]
    public void Unplanned_calls_fail_in_strict_mode()
    {
        var ex = Assert.ThrowsAny<Exception>(() => Render<CopyButton>(p => p.Add(c => c.Text, "x")));
        Console.WriteLine("OUT: " + ex.GetType().Name + ": " + ex.Message.Split('\n')[0]);
    }
}
```

```console
$ sh orders-ui/test.sh JsInteropTests
OUT: JSRuntimeUnhandledInvocationException: bUnit's JSInterop has not been configured to handle the call:
passed OrdersUi.Tests.JsInteropTests.Copies_through_the_module
passed OrdersUi.Tests.JsInteropTests.Unplanned_calls_fail_in_strict_mode
```

### Calling .NET from JavaScript

- **Instance methods**: pass `DotNetObjectReference.Create(this)` to JavaScript; JS calls `dotNetRef.invokeMethodAsync('OnScrolled', 42)`; the C# method is marked `[JSInvokable]`. Dispose the reference in `Dispose`, or the component leaks.
- **Static methods**: `[JSInvokable] public static Task<int[]> GetNumbers()`, called with `DotNet.invokeMethodAsync('OrdersUi.Client', 'GetNumbers')`.

```csharp
// Component side
private DotNetObjectReference<Map>? self;

protected override async Task OnAfterRenderAsync(bool firstRender)
{
    if (firstRender)
    {
        self = DotNetObjectReference.Create(this);
        await module!.InvokeVoidAsync("watchScroll", self);
    }
}

[JSInvokable]
public void OnScrolled(int position) { scroll = position; StateHasChanged(); }

public void Dispose() => self?.Dispose();
```

```js
// Module side
export function watchScroll(dotNetRef) {
  window.addEventListener('scroll', () => dotNetRef.invokeMethodAsync('OnScrolled', Math.round(window.scrollY)));
}
```

### WebAssembly-only interop: `[JSImport]` / `[JSExport]`

In WebAssembly, `IJSInProcessRuntime` allows **synchronous** calls (`Invoke<T>`), and the lower-level `System.Runtime.InteropServices.JavaScript` API (`[JSImport("copy", "clipboard")] static partial Task CopyAsync(string text);`) generates marshalling code at compile time: faster, but only usable in WebAssembly components. Check `OperatingSystem.IsBrowser()` before calling it in Auto components.

### Rules of thumb

- Keep JS in modules, one per component, and dispose module references.
- Do not let JavaScript and Blazor change the **same** DOM elements: Blazor's diff does not know about the JS changes and will overwrite them or fail. Give the JS library an empty `<div @ref="host">` that Blazor never renders children into.
- Batch calls: each call is a network round trip on Server.
- Large data: pass `byte[]` or streams (`DotNetStreamReference`, `IJSStreamReference`) instead of huge JSON strings. Interactive Server limits incoming SignalR messages to 32 KB by default (`MaximumReceiveMessageSize`).

---

## 17. Error handling and error boundaries

What happens to an unhandled exception depends on the render mode:

| Mode | Unhandled exception in a component |
|---|---|
| Static SSR | The request fails: the exception handler page (production) or the developer exception page (development), status 500 |
| Interactive Server | The **circuit is terminated**: the user sees the yellow `#blazor-error-ui` bar from the layout and must reload. All state of that tab is lost |
| Interactive WebAssembly | The app keeps running in an undefined state; the error bar is shown |

An **error boundary** contains the damage. `<ErrorBoundary>` wraps part of the UI; when a descendant throws during rendering, a lifecycle method or an event handler, the boundary shows `ErrorContent` instead of its child content, and the rest of the page keeps working. Exceptions in code that Blazor does not call (a `Task` you started yourself and did not await, a timer callback) are not caught: handle those yourself.

```razor
@* file: orders-ui/OrdersUi.Client/Components/FlakyWidget.razor *@
<div class="widget">
    <p>Widget @Name</p>
    <button @onclick="Explode">Break it</button>
</div>

@code {
    [Parameter] public string Name { get; set; } = "";
    [Parameter] public bool FailOnLoad { get; set; }

    protected override void OnInitialized()
    {
        if (FailOnLoad) throw new InvalidOperationException($"Widget {Name} could not load its data.");
    }

    private void Explode() => throw new InvalidOperationException($"Widget {Name} broke.");
}
```

```razor
@* file: orders-ui/OrdersUi/Components/Pages/Widgets.razor *@
@page "/widgets"
@using OrdersUi.Client.Components

<h1>Widgets</h1>

<ErrorBoundary>
    <ChildContent><FlakyWidget Name="A" /></ChildContent>
</ErrorBoundary>

<ErrorBoundary>
    <ChildContent><FlakyWidget Name="B" FailOnLoad="true" /></ChildContent>
    <ErrorContent Context="ex"><p class="error">B is unavailable: @ex.Message</p></ErrorContent>
</ErrorBoundary>

<p>The rest of the page still renders.</p>
```

```console
$ cd orders-ui/OrdersUi
$ dotnet run --urls http://127.0.0.1:51114 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51114/widgets
200
$ curl -s http://127.0.0.1:51114/widgets | sed -n '/<main>/,/<\/main>/p'
<main><h1>Widgets</h1>

<div class="widget"><p>Widget A</p>
    <button>Break it</button></div>

<p class="error">B is unavailable: Widget B could not load its data.</p>

<p>The rest of the page still renders.</p></main>
```

Showing `ex.Message` to users is acceptable for a demo; in production show a generic text and log the details (an `ErrorBoundary` logs the exception through `ILogger` automatically, under the `Microsoft.AspNetCore.Components.Web.ErrorBoundary` category).

In an interactive component, a boundary can be reset with `Recover()`, for example when the user navigates or clicks "Try again". This is tested with bUnit:

```csharp
// file: orders-ui/OrdersUi.Tests/ErrorBoundaryTests.cs
using Bunit;
using Microsoft.AspNetCore.Components;
using Microsoft.AspNetCore.Components.Web;
using OrdersUi.Client.Components;
using Xunit;

namespace OrdersUi.Tests;

public class ErrorBoundaryTests : BunitContext
{
    [Fact]
    public void Exception_in_event_handler_is_contained_and_can_be_recovered()
    {
        var cut = Render<ErrorBoundary>(p => p
            .AddChildContent<FlakyWidget>(w => w.Add(c => c.Name, "A"))
            .Add(c => c.ErrorContent, (Exception ex) => $"<p class=\"error\">{ex.Message}</p>"));

        cut.Find("button").Click();
        cut.MarkupMatches("<p class=\"error\">Widget A broke.</p>");

        cut.InvokeAsync(() => cut.Instance.Recover());
        cut.Find("p").MarkupMatches("<p>Widget A</p>");
    }

    [Fact]
    public void Default_error_content_is_a_div_with_class_blazor_error_boundary()
    {
        var cut = Render<ErrorBoundary>(p => p
            .AddChildContent<FlakyWidget>(w => w.Add(c => c.Name, "B").Add(c => c.FailOnLoad, true)));

        cut.MarkupMatches("<div class=\"blazor-error-boundary\"></div>");
    }
}
```

```console
$ sh orders-ui/test.sh ErrorBoundaryTests
passed OrdersUi.Tests.ErrorBoundaryTests.Default_error_content_is_a_div_with_class_blazor_error_boundary
passed OrdersUi.Tests.ErrorBoundaryTests.Exception_in_event_handler_is_contained_and_can_be_recovered
```

Guidelines:

- Put boundaries around **independent parts** of a page (each dashboard widget), not one around the whole app: a boundary around `@Body` in the layout replaces the entire page with an error.
- `MaximumErrorCount` (default 100) stops a boundary that keeps failing from looping.
- Subclass `ErrorBoundary` and override `OnErrorAsync` to send the error somewhere (telemetry), or to show a correlation ID.
- Validation problems are not exceptions: use the form validation of [section 11](#11-forms-and-validation). Expected failures from services (order not found, conflict) are better returned as results than thrown ([guide 12](12-architecture-and-design.md) discusses result types).

---

## 18. Authentication and authorization in Blazor

Blazor does not authenticate users itself. It uses ASP.NET Core authentication (cookies, OpenID Connect, Microsoft Entra ID, ASP.NET Core Identity) on the server, as described in [guide 07](07-aspnet-core.md), and exposes the result to components. This section is an overview with one small runnable example.

### The pieces

| Piece | Role |
|---|---|
| `AuthenticationStateProvider` | Service that returns the current `ClaimsPrincipal` as `Task<AuthenticationState>` |
| `builder.Services.AddCascadingAuthenticationState()` | Makes `Task<AuthenticationState>` a root-level cascading value, so it reaches interactive components too |
| `<AuthorizeView>` (with `<Authorized>`, `<NotAuthorized>`, `<Authorizing>`, `Roles`, `Policy`) | Show markup depending on the user |
| `@attribute [Authorize]` / `[Authorize(Roles = "admin")]` / `[Authorize(Policy = "...")]` on a page | Protect the page. In static SSR the endpoint's authorization middleware enforces it (redirect to login or 401/403); for interactive routing, `<AuthorizeRouteView>` in `Routes.razor` enforces it |
| `AddAuthenticationStateSerialization()` (server) + `AddAuthenticationStateDeserialization()` (client) | .NET 9+: flow the user's claims from the server to WebAssembly components |
| `dotnet new blazor --auth Individual` | Full ASP.NET Core Identity UI as Razor components, including passkeys (WebAuthn) since .NET 10 |

**Security rule:** authorization checks in a WebAssembly component are only **UI decisions**. The code and data in the browser are under the user's control. Every API that the WebAssembly side calls must enforce authorization on the server. In Interactive Server, checks run on the server and are trustworthy.

Since .NET 11, Interactive Server circuits receive a **refreshed `ClaimsPrincipal`** when the authentication cookie is renewed, without reconnecting; `AuthorizeView` re-renders automatically.

### A runnable example with a demo authentication scheme

Real schemes need a login page or an identity provider. To keep the example testable with `curl`, it uses a tiny custom scheme that trusts an `X-Demo-User` header. **Never do this in production**; it only shows how components see the result.

```csharp
// file: orders-ui/OrdersUi/Security/DemoHeaderAuthHandler.cs
using System.Security.Claims;
using System.Text.Encodings.Web;
using Microsoft.AspNetCore.Authentication;
using Microsoft.Extensions.Options;

namespace OrdersUi.Security;

/// <summary>DEMO ONLY: "authenticates" whoever is named in the X-Demo-User header.</summary>
public sealed class DemoHeaderAuthHandler(
    IOptionsMonitor<AuthenticationSchemeOptions> options, ILoggerFactory logger, UrlEncoder encoder)
    : AuthenticationHandler<AuthenticationSchemeOptions>(options, logger, encoder)
{
    public const string Scheme = "DemoHeader";

    protected override Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        if (!Request.Headers.TryGetValue("X-Demo-User", out var user) || string.IsNullOrWhiteSpace(user))
            return Task.FromResult(AuthenticateResult.NoResult());

        var name = user.ToString();
        List<Claim> claims = [new(ClaimTypes.Name, name)];
        if (name == "ada") claims.Add(new Claim(ClaimTypes.Role, "admin"));

        var principal = new ClaimsPrincipal(new ClaimsIdentity(claims, Scheme));
        return Task.FromResult(AuthenticateResult.Success(new AuthenticationTicket(principal, Scheme)));
    }
}
```

`Program.cs` gains three lines (authentication, authorization, the cascading state):

```csharp
// file: orders-ui/OrdersUi/Program.cs
using Microsoft.AspNetCore.Authentication;
using Orders;
using OrdersUi.Components;
using OrdersUi.Security;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddRazorComponents()
    .AddInteractiveServerComponents()
    .AddInteractiveWebAssemblyComponents();
builder.Services.AddSingleton<IOrderRepository, InMemoryOrderRepository>();
builder.Services.AddValidation();

builder.Services.AddAuthentication(DemoHeaderAuthHandler.Scheme)
    .AddScheme<AuthenticationSchemeOptions, DemoHeaderAuthHandler>(DemoHeaderAuthHandler.Scheme, null);
builder.Services.AddAuthorization();
builder.Services.AddCascadingAuthenticationState();

var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/error", createScopeForErrors: true);
}
app.UseStatusCodePagesWithReExecute("/not-found", createScopeForStatusCodePages: true);

app.MapStaticAssets();

var api = app.MapGroup("/api/orders");
api.MapGet("/", (IOrderRepository repo, CancellationToken ct) => repo.ListAsync(ct));
api.MapGet("/{number:int}", async (int number, IOrderRepository repo, CancellationToken ct) =>
    await repo.FindAsync(number, ct) is { } order ? Results.Ok(order) : Results.NotFound());
api.MapPost("/", async (CreateOrderRequest request, IOrderRepository repo, CancellationToken ct) =>
{
    var order = await repo.PlaceAsync(request, ct);
    return Results.Created($"/api/orders/{order.Number}", order);
});

app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode()
    .AddInteractiveWebAssemblyRenderMode()
    .AddAdditionalAssemblies(typeof(OrdersUi.Client._Imports).Assembly);

app.Run();

public partial class Program;
```

`WebApplication` adds the authentication and authorization middleware automatically when the services are registered, so there is no `UseAuthentication()`/`UseAuthorization()` here. Two pages: one for everyone, one for admins only.

```razor
@* file: orders-ui/OrdersUi/Components/Pages/Account.razor *@
@page "/account"
@using Microsoft.AspNetCore.Components.Authorization

<h1>Account</h1>

<AuthorizeView>
    <Authorized>
        <p>Signed in as @context.User.Identity!.Name.</p>
        <AuthorizeView Roles="admin" Context="adminContext">
            <p><a href="admin/reports">Admin reports</a></p>
        </AuthorizeView>
    </Authorized>
    <NotAuthorized>
        <p>You are not signed in.</p>
    </NotAuthorized>
</AuthorizeView>
```

```razor
@* file: orders-ui/OrdersUi/Components/Pages/Admin/Reports.razor *@
@page "/admin/reports"
@using Microsoft.AspNetCore.Authorization
@attribute [Authorize(Roles = "admin")]

<h1>Reports</h1>
<p>Only admins see this.</p>
```

```console
$ cd orders-ui/OrdersUi
$ dotnet run --urls http://127.0.0.1:51115 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51115/account
200
$ curl -s http://127.0.0.1:51115/account | sed -n '/<main>/,/<\/main>/p'
<main><h1>Account</h1>

<p>You are not signed in.</p></main>
$ curl -s -H 'X-Demo-User: grace' http://127.0.0.1:51115/account | sed -n '/<main>/,/<\/main>/p'
<main><h1>Account</h1>

<p>Signed in as grace.</p>
        </main>
$ curl -s -H 'X-Demo-User: ada' http://127.0.0.1:51115/account | sed -n '/<main>/,/<\/main>/p'
<main><h1>Account</h1>

<p>Signed in as ada.</p>
        <p><a href="admin/reports">Admin reports</a></p></main>
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51115/admin/reports
401
$ curl -s -o /dev/null -w '%{http_code}\n' -H 'X-Demo-User: grace' http://127.0.0.1:51115/admin/reports
403
$ curl -s -H 'X-Demo-User: ada' http://127.0.0.1:51115/admin/reports | sed -n '/<main>/,/<\/main>/p'
<main><div class="admin"><aside>Admin tools</aside>
    <h1>Reports</h1>
<p>Only admins see this.</p></div></main>
```

Anonymous users get **401** (the demo scheme's challenge), an authenticated non-admin gets **403** (forbidden), and the admin sees the page inside `AdminLayout` (the folder's `_Imports.razor` applies). With cookie authentication, the 401 would instead be a redirect to the login page.

In bUnit, `AddAuthorization()` on the test context returns a fake that sets the user: `var auth = this.AddAuthorization(); auth.SetAuthorized("ada"); auth.SetRoles("admin");`.

### Production options

| Scenario | Approach |
|---|---|
| Users and passwords in your own database | `--auth Individual` (ASP.NET Core Identity, cookie auth, passkeys) |
| Company accounts, single sign-on | OpenID Connect / Microsoft Entra ID with cookie auth on the server (`AddOpenIdConnect`). Microsoft's "BlazorWebAppOidc" samples show the Backend-for-Frontend pattern for WebAssembly |
| Standalone WebAssembly calling APIs | `Microsoft.AspNetCore.Components.WebAssembly.Authentication` (OIDC in the browser, access tokens attached by `AuthorizationMessageHandler`) |
| Calling downstream APIs from Interactive Server | Get tokens on the server (e.g. Microsoft.Identity.Web), never from the browser |

---

## 19. QuickGrid

**QuickGrid** (`Microsoft.AspNetCore.Components.QuickGrid` package) is Microsoft's data grid: sorting, paging, templated columns, virtualization, and an adapter for EF Core `IQueryable` (`Microsoft.AspNetCore.Components.QuickGrid.EntityFrameworkAdapter`, registered with `AddQuickGridEntityFrameworkAdapter()`, which runs queries asynchronously). It is deliberately simple; for Excel-like grids (grouping, editing, filtering UI, export) teams use commercial suites (Telerik, Syncfusion, DevExpress, Radzen, MudBlazor's data grid).

**New in .NET 11:** QuickGrid's sorting and paging work in **static SSR**. The sort headers and paginator buttons are now links that put the state in the query string (`?page=2&sort=Customer&direction=...`), so the grid works without interactivity and the URL can be bookmarked. Before .NET 11 the grid needed an interactive render mode to sort or page.

```razor
@* file: orders-ui/OrdersUi/Components/Pages/Ordering/OrderGrid.razor *@
@page "/orders/grid"
@using Microsoft.AspNetCore.Components.QuickGrid
@inject IOrderRepository Repository

<h1>Order grid</h1>

@if (orders is not null)
{
    <QuickGrid Items="orders" Pagination="pagination" RowClass="RowClass">
        <PropertyColumn Property="o => o.Number" Title="Number" Sortable="true" />
        <PropertyColumn Property="o => o.Customer" Sortable="true" />
        <PropertyColumn Property="o => o.Status" Sortable="true" />
        <PropertyColumn Property="o => o.Total" Format="0.00" Sortable="true" Align="Align.End" />
        <TemplateColumn Title="Actions">
            <a href="orders/@context.Number">Open</a>
        </TemplateColumn>
    </QuickGrid>
    <Paginator State="pagination" />
}

@code {
    private IQueryable<Order>? orders;
    private readonly PaginationState pagination = new() { ItemsPerPage = 4 };

    protected override async Task OnInitializedAsync() =>
        orders = (await Repository.ListAsync()).AsQueryable();

    private static string? RowClass(Order o) => o.Status == OrderStatus.Cancelled ? "cancelled" : null;
}
```

The `sed`/`grep` pipeline below reduces the grid HTML to one line per row (cells separated by `|`), and lists the sort links of the header:

```console
$ cd orders-ui/OrdersUi
$ dotnet run --urls http://127.0.0.1:51116 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51116/orders/grid
200
$ curl -s http://127.0.0.1:51116/orders/grid | tr -d '\n' | grep -o '<tbody[^>]*>.*</tbody>' | sed -E 's#</tr>#\n#g; s#</td>#|#g; s#<[^>]*>##g; s#  +# #g'
1001|Margaret|Cancelled|111.00|Open|
1002|Ada|Shipped|1556.00|Open|
1003|Linus|Shipped|284.00|Open|
1004|Margaret|Shipped|1139.00|Open|
$ curl -s http://127.0.0.1:51116/orders/grid | grep -o '<a class="col-title" href="[^"]*"' | head -3
<a class="col-title" href="http://127.0.0.1:51116/orders/grid?sort=Number&amp;direction=asc"
<a class="col-title" href="http://127.0.0.1:51116/orders/grid?sort=Customer&amp;direction=asc"
<a class="col-title" href="http://127.0.0.1:51116/orders/grid?sort=Status&amp;direction=asc"
$ curl -s 'http://127.0.0.1:51116/orders/grid?page=2' | tr -d '\n' | grep -o '<tbody[^>]*>.*</tbody>' | sed -E 's#</tr>#\n#g; s#</td>#|#g; s#<[^>]*>##g; s#  +# #g'
1005|Alan|Shipped|861.00|Open|
1006|Barbara|Paid|1156.00|Open|
1007|Barbara|Shipped|573.00|Open|
1008|Grace|Paid|530.00|Open|
$ curl -s 'http://127.0.0.1:51116/orders/grid?sort=Total&direction=desc' | tr -d '\n' | grep -o '<tbody[^>]*>.*</tbody>' | sed -E 's#</tr>#\n#g; s#</td>#|#g; s#<[^>]*>##g; s#  +# #g'
1018|Alan|New|1869.00|Open|
1033|Grace|Paid|1706.00|Open|
1002|Ada|Shipped|1556.00|Open|
1015|Alan|Paid|1481.00|Open|
$ curl -s 'http://127.0.0.1:51116/orders/grid?page=2' | grep -o 'class="go-[a-z]*" href="[^"]*"'
class="go-first" href="http://127.0.0.1:51116/orders/grid"
class="go-previous" href="http://127.0.0.1:51116/orders/grid"
class="go-next" href="http://127.0.0.1:51116/orders/grid?page=3"
class="go-last" href="http://127.0.0.1:51116/orders/grid?page=10"
```

The grid rendered plain links: `?page=2` shows rows 5 to 8, and `?sort=Total&direction=desc` sorts the whole list on the server before paging. The sort key in the URL is the column's **title** (`sort=Number` because of `Title="Number"`). A first version of this page used `Title="#"`, which produced `sort=%23` in every link: readable URLs need readable titles, and renaming a title breaks bookmarked links (the grid silently falls back to the default order).

Points to know:

- `Items` takes an `IQueryable<T>`. With an EF Core `DbSet` plus the EF adapter, sorting and paging become SQL `ORDER BY ... OFFSET ... FETCH`. With the in-memory list here, LINQ to Objects does it.
- For remote data that is not `IQueryable` (an HTTP API), use `ItemsProvider` instead of `Items`: a callback that receives `StartIndex`, `Count` and the sort, and returns the page plus the total count.
- `Virtualize="true"` (with `ItemSize`) renders only the visible rows instead of paging (interactive only).
- `PropertyColumn` derives the title from the property name (or `[Display(Name)]`); `TemplateColumn` renders anything and sorts with `SortBy="GridSort<Order>.ByAscending(o => o.Customer)"`.
- Several grids on one page need distinct `QueryParameterNameOptions` (prefixes) and separate `PaginationState` objects. The old interactive behavior can be restored with the `Microsoft.AspNetCore.Components.QuickGrid.EnableUrlBasedQuickGridNavigationAndSorting` AppContext switch set to `false`.
- The .NET 11 sort headers and pager are `<a>` elements now; CSS that targeted `button.col-title` must also target `a.col-title`.
- `OnRowClick` (.NET 11) gives a callback with the clicked item in interactive mode.

---

## 20. Virtualization

`<Virtualize>` renders only the items that are visible in a scrolling container, plus a few extra ("overscan"), and replaces the rest with empty spacer elements of the right height. A list of 100,000 rows then costs as much as a list of 30. It needs an interactive render mode, because the browser reports the scroll position through JavaScript.

```razor
<div style="height: 400px; overflow-y: auto">
    <Virtualize Items="orders" Context="order" ItemSize="32" OverscanCount="10">
        <ItemContent><div class="row">@order.Number @order.Customer</div></ItemContent>
        <Placeholder><div class="row">Loading...</div></Placeholder>
        <EmptyContent><p>No orders.</p></EmptyContent>
    </Virtualize>
</div>
```

| Parameter | Meaning |
|---|---|
| `Items` | An in-memory `ICollection<T>` |
| `ItemsProvider` | `ItemsProviderDelegate<T>`: called with `ItemsProviderRequest` (`StartIndex`, `Count`, `CancellationToken`), returns `ItemsProviderResult<T>(items, totalCount)`. Fetches only what is visible, from a database or API |
| `ItemSize` | Estimated height in pixels (initial guess; .NET 11 measures real heights and supports variable-height items) |
| `OverscanCount` | Extra items before and after the visible area. **Default changed from 3 to 15 in .NET 11** |
| `Placeholder` | Shown while `ItemsProvider` is loading |
| `RefreshDataAsync()` | Ask the provider again (after data changed) |
| `InitialItemIndex`, `ScrollToItemAsync(index)`, `AnchorMode` | .NET 11: open at an item, jump to an item, keep the view anchored at the start or end (chat-style lists) |

The test below renders a virtualized list with an `ItemsProvider` in bUnit. bUnit handles the JavaScript part of `Virtualize` itself; with no real browser there is no viewport measurement and no scrolling, so the component asks only for its first batch:

```csharp
// file: orders-ui/OrdersUi.Tests/VirtualizeTests.cs
using Bunit;
using Microsoft.AspNetCore.Components;
using Microsoft.AspNetCore.Components.Web.Virtualization;
using Xunit;

namespace OrdersUi.Tests;

public class VirtualizeTests : BunitContext
{
    [Fact]
    public void Provider_is_asked_for_a_small_window_not_for_everything()
    {
        var requests = new List<(int Start, int Count)>();
        ItemsProviderDelegate<int> provider = request =>
        {
            requests.Add((request.StartIndex, request.Count));
            var items = Enumerable.Range(request.StartIndex, request.Count).ToList();
            return ValueTask.FromResult(new ItemsProviderResult<int>(items, totalItemCount: 100_000));
        };

        var cut = Render<Virtualize<int>>(p => p
            .Add(c => c.ItemsProvider, provider)
            .Add(c => c.ItemSize, 30)
            .Add(c => c.ItemContent, (int i) => $"<div class=\"row\">Row {i}</div>"));

        var rows = cut.FindAll(".row");
        Console.WriteLine($"OUT: requests: {string.Join(", ", requests)}; rendered rows: {rows.Count}");
        Assert.True(rows.Count < 1_000);                 // not 100,000
        Assert.Equal("Row 0", rows[0].TextContent);
    }
}
```

```console
$ sh orders-ui/test.sh VirtualizeTests
OUT: requests: (0, 130); rendered rows: 130
passed OrdersUi.Tests.VirtualizeTests.Provider_is_asked_for_a_small_window_not_for_everything
```

Without a browser the component cannot measure the viewport, so the size of the first window comes from its defaults; in a real browser it is the visible rows plus `OverscanCount` on each side. Either way, the provider was asked for one small window out of 100,000 items, and only those rows exist in the DOM. A first version of this test asserted "fewer than 100 rows" and failed: assert the *property* you care about (a small window), not a number that depends on the environment.

---

## 21. CSS isolation

A file named `Component.razor.css` next to a component holds styles that apply **only to that component**. At build time the SDK gives the component a scope identifier, adds an attribute like `b-3xxtam6d07` to every element the component renders, and rewrites each selector to require it (`.badge` becomes `.badge[b-3xxtam6d07]`). All scoped files are bundled into `{AssemblyName}.styles.css`, which `App.razor` links. Styles from referenced projects and libraries (`_content/...bundle.scp.css`) are imported into that bundle automatically.

```css
/* OrdersUi.Client/Components/OrderStatusBadge.razor.css */
.badge { padding: 0 .4em; border-radius: .3em; }
.badge-cancelled { text-decoration: line-through; }
```

(The test harness of this guide cannot put a marker comment in a CSS file, so the file is created with `printf` in the console session below; the content is the same.)

The scope identifier is a hash and changes when the project or path changes. For predictable selectors (or for tests), set it explicitly in the project file:

```xml
<!-- file: orders-ui/OrdersUi.Client/Directory.Build.targets -->
<Project>
  <ItemGroup>
    <None Update="Components/OrderStatusBadge.razor.css" CssScope="order-badge" />
  </ItemGroup>
</Project>
```

```console
$ printf '.badge { padding: 0 .4em; border-radius: .3em; }\n.badge-cancelled { text-decoration: line-through; }\n' > orders-ui/OrdersUi.Client/Components/OrderStatusBadge.razor.css
$ cd orders-ui/OrdersUi
$ ASPNETCORE_ENVIRONMENT=Development dotnet run --urls http://127.0.0.1:51117 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51117/orders/1002
200
$ curl -s http://127.0.0.1:51117/orders/1002 | grep -o '<span class="badge[^>]*>[^<]*</span>'
<span class="badge badge-shipped" title="Current status" order-badge>Shipped</span>
$ curl -s http://127.0.0.1:51117/ | grep -o 'href="OrdersUi[^"]*styles.css"'
href="OrdersUi.<any>.styles.css"
$ curl -s http://127.0.0.1:51117/OrdersUi.styles.css | grep import
@import 'OrdersUi.Client.<any>.bundle.scp.css';
@import '_content/Microsoft.AspNetCore.Components.QuickGrid/Microsoft.AspNetCore.Components.QuickGrid.<any>.bundle.scp.css';
$ curl -s http://127.0.0.1:51117/OrdersUi.Client.bundle.scp.css | grep -v '^$'
/* /Components/OrderStatusBadge.razor.rz.scp.css */
.badge[order-badge] { padding: 0 .4em; border-radius: .3em; }
.badge-cancelled[order-badge] { text-decoration: line-through; }
```

The badge carries the scope attribute `order-badge`, the selectors in the client project's bundle require it, and the app's bundle `OrdersUi.styles.css` imports the bundles of the client project and of QuickGrid (whose own isolated styles come from the package). The fingerprinted names (`OrdersUi.<hash>.styles.css`) change whenever the content changes, so browsers can cache them forever. Like the JS module in [section 16](#16-javascript-interop), the files of the referenced client project are served from its build output only in the `Development` environment when the app is not published.

Rules:

- Scoped styles apply to the **elements the component itself renders**, not to child components. To style a child's markup from the parent, wrap it in an element and use `::deep`: `.order-summary ::deep .badge { ... }`. `::deep` needs a parent element in the component that carries the scope attribute.
- Global styles (fonts, resets, Bootstrap) stay in `wwwroot/app.css`.
- CSS isolation is a build-time feature; it costs nothing at run time and works in every render mode.
- `ReconnectModal.razor.css` in the template is an example: it no longer injects styles from JavaScript, which keeps strict Content Security Policies (`style-src`) happy.

---

## 22. Blazor WebAssembly standalone

A **standalone** Blazor WebAssembly app has no ASP.NET Core server at all: `dotnet publish` produces static files (HTML, JavaScript, the .NET runtime as WebAssembly, the app's assemblies), which any static host can serve: GitHub Pages, Azure Static Web Apps, S3 + CloudFront, nginx. Choose it for offline-capable apps and PWAs (`--pwa` adds a service worker), for apps whose back end is a separate API (maybe not .NET), and when hosting cost must be zero. You lose server prerendering (the first paint is a loading spinner, and search engines see little) and everything runs in the browser.

```console
$ rm -rf standalone
$ dotnet new blazorwasm -o standalone --empty
The template "Blazor WebAssembly Standalone App" was created successfully.
This template contains technologies from parties other than Microsoft, see https://aka.ms/aspnetcore/11.0-third-party-notices for details.

Processing post-creation actions...
Restoring <any>
...
Restore succeeded.
$ cat standalone/standalone.csproj
<Project Sdk="Microsoft.NET.Sdk.BlazorWebAssembly">

  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <OverrideHtmlAssetPlaceholders>true</OverrideHtmlAssetPlaceholders>
    <StaticWebAssetSpaFallbackEnabled>true</StaticWebAssetSpaFallbackEnabled>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.Components.WebAssembly" Version="11.0.0" />
    <PackageReference Include="Microsoft.AspNetCore.Components.Gateway" Version="11.0.0" PrivateAssets="all" />
  </ItemGroup>

</Project>
$ cat standalone/Program.cs
using Microsoft.AspNetCore.Components.Web;
using Microsoft.AspNetCore.Components.WebAssembly.Hosting;
using standalone;

var builder = WebAssemblyHostBuilder.CreateDefault(args);
builder.RootComponents.Add<App>("#app");
builder.RootComponents.Add<HeadOutlet>("head::after");

builder.Services.AddScoped(sp => new HttpClient { BaseAddress = new Uri(builder.HostEnvironment.BaseAddress) });

await builder.Build().RunAsync();
```

Differences from the Blazor Web App:

- `index.html` (in `wwwroot`) is the page, instead of `App.razor`. `builder.RootComponents.Add<App>("#app")` mounts the root component into the `<div id="app">`.
- The page references `_framework/blazor.webassembly#[.{fingerprint}].js`; with `OverrideHtmlAssetPlaceholders` (.NET 10) the build replaces the placeholder with the fingerprinted file name and fills the `<script type="importmap">`.
- **.NET 11**: the development server is the new `Microsoft.AspNetCore.Components.Gateway` package (it replaced `Microsoft.AspNetCore.Components.WebAssembly.DevServer`), and `StaticWebAssetSpaFallbackEnabled` makes every unknown URL return `index.html`, so client-side routes like `/orders/1002` work on reload. A production host needs the same fallback rule.
- The environment is fixed at build time with `<WasmApplicationEnvironmentName>` (.NET 10): `Development` for `dotnet build`/`run`, `Production` for `dotnet publish` by default.

Run it with the development server and fetch the page and the framework script:

```console
$ cd standalone
$ dotnet run --urls http://127.0.0.1:51118 &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:51118/
200
$ curl -s http://127.0.0.1:51118/ | grep -o '<script src="[^"]*"></script>\|<div id="app">'
<div id="app">
<script src="_framework/blazor.webassembly.<any>.js"></script>
$ curl -s -o /dev/null -w '%{http_code} %{content_type}\n' http://127.0.0.1:51118/some/client/route
200 text/html
```

The fingerprint placeholder was replaced, and an unknown path returned `index.html` (status 200, HTML) thanks to the SPA fallback: the Blazor router in the browser decides what `/some/client/route` shows.

### Publishing and download size

```console
$ cd standalone
$ dotnet publish -c Release -o out 2>&1 | grep -c "error" || true
0
$ ls out/wwwroot/_framework/*.wasm | wc -l
39
$ du -cb out/wwwroot/_framework/*.wasm | tail -1 | awk '{printf "uncompressed .wasm: %.1f MB\n", $1/1048576}'
uncompressed .wasm: 6.6 MB
$ du -cb out/wwwroot/_framework/*.wasm.br | tail -1 | awk '{printf "brotli-compressed .wasm: %.1f MB\n", $1/1048576}'
brotli-compressed .wasm: 2.1 MB
$ ls out/wwwroot/_framework | grep -c '^icudt.*\.dat$'
3
```

What is in `_framework`:

- `dotnet.native.*.wasm`: the .NET runtime (Mono) compiled to WebAssembly.
- One `.wasm` file per **.NET assembly** (`Microsoft.AspNetCore.Components.*.wasm`, `System.Private.CoreLib.*.wasm`, ...). Since .NET 8 assemblies are packaged in the **Webcil** format, a WebAssembly wrapper around IL, because some firewalls and proxies block downloads of `.dll` files.
- `icudt_*.dat`: ICU globalization data (culture-specific formatting and sorting).
- `.br` and `.gz` siblings: precompressed copies. The host must serve the `.br` file with `Content-Encoding: br` for the browser to download the small version.

Publishing **trims** unused code by default (`PublishTrimmed`), which is why a hello-world app is a few megabytes and not the whole framework. Ways to make it smaller or faster:

| Setting | Effect |
|---|---|
| `<InvariantGlobalization>true</InvariantGlobalization>` | No ICU data files; culture-specific formatting uses the invariant culture |
| `<BlazorWebAssemblyLoadAllGlobalizationData>` / `<HybridGlobalization>` | Load all, or use the browser's own globalization APIs |
| `<RunAOTCompilation>true</RunAOTCompilation>` | Compile IL to WebAssembly ahead of time: much faster CPU-bound code, bigger download, needs the `wasm-tools` workload (not installed on the test machine, which is why publish printed a recommendation to install it) |
| `<WasmStripILAfterAOT>` | Remove the IL after AOT to save size |
| Lazy loading (`<BlazorWebAssemblyLazyLoad Include="Reports.wasm" />` + `LazyAssemblyLoader`) | Download rarely used assemblies only when a route needs them |
| `<WasmEnableThreads>true</WasmEnableThreads>` | Multithreading (needs cross-origin isolation headers on the host) |

```console
$ cd standalone
$ dotnet publish -c Release -o out-invariant -p:InvariantGlobalization=true 2>&1 | grep -c "error" || true
0
$ ls out-invariant/wwwroot/_framework | grep -c '^icudt.*\.dat$' || true
0
$ du -cb out-invariant/wwwroot/_framework/*.br | tail -1 | awk '{printf "all .br files: %.1f MB\n", $1/1048576}'
all .br files: 2.3 MB
$ du -cb out/wwwroot/_framework/*.br | tail -1 | awk '{printf "all .br files: %.1f MB\n", $1/1048576}'
all .br files: 3.0 MB
```

The empty app downloads about 2 MB of compressed WebAssembly (39 files after trimming); dropping the ICU data with `InvariantGlobalization` saves another 0.7 MB of the 3.0 MB of `.br` files (which also include source maps that browsers fetch only when developer tools are open). The first visit pays this cost once; afterwards the files come from the browser cache.

Calling APIs from a standalone app works with `HttpClient` against an absolute base address (and CORS on the API, [guide 07](07-aspnet-core.md)); authentication uses OIDC in the browser (`Microsoft.AspNetCore.Components.WebAssembly.Authentication`).

---

## 23. Testing components with bUnit

**bUnit** (open source, bunit.dev; version 2.15.2 used here) renders Blazor components in memory, without a browser. A test can set parameters, register services, raise DOM events, and inspect the resulting markup with CSS selectors. It works with xUnit, NUnit and MSTest. The earlier sections already used it; this section collects the techniques. End-to-end tests in a real browser (Playwright, `dotnet new mstest-playwright`) complement bUnit for JavaScript-heavy behavior, and `WebApplicationFactory` tests the static SSR HTML over HTTP ([guide 05](05-testing.md)).

bUnit 2 renamed the main types; you will see the old names in older blog posts:

| bUnit 1.x | bUnit 2.x |
|---|---|
| `TestContext` | `BunitContext` |
| `RenderComponent<T>(...)` | `Render<T>(...)` |
| `cut.SetParametersAndRender(...)` | `cut.Render(...)` |
| `TestAuthorizationContext` via `this.AddTestAuthorization()` | `this.AddAuthorization()` |
| `ctx.DisposeComponents()` | `await ctx.DisposeComponentsAsync()` |

### The essentials

| Task | API |
|---|---|
| Render with parameters | `Render<T>(p => p.Add(c => c.Prop, value).AddChildContent("<b>x</b>"))` |
| Find elements | `cut.Find("css selector")`, `cut.FindAll(...)` (AngleSharp DOM) |
| Compare markup | `cut.MarkupMatches("<p>...</p>")` (semantic; `diff:ignore` attribute to skip parts) |
| Raise events | `element.Click()`, `.Change(value)`, `.Input(value)`, `.KeyDown(...)`, `.Submit()`, `...Async` variants |
| Async rendering | `cut.WaitForState(() => condition)`, `cut.WaitForAssertion(() => ...)`, `cut.WaitForElement(selector)` |
| Services | `Services.AddSingleton<IOrderRepository>(fake)` before the first `Render` |
| Navigation | `Services.GetRequiredService<NavigationManager>()` is a `BunitNavigationManager` that records history |
| JavaScript | `JSInterop.Setup<T>(...)`, `SetupModule(...)`, `JSInterop.Mode = JSRuntimeMode.Loose` |
| Authentication | `var auth = this.AddAuthorization(); auth.SetAuthorized("ada"); auth.SetRoles("admin");` |
| Replace child components | `ComponentFactories.AddStub<HeavyChart>()` renders a stub instead |
| Render mode simulation | `cut = Render<T>(p => p.SetAssignedRenderMode(...))` and `SetRendererInfo(new RendererInfo("Server", true))` |

### Testing a page with fake services and navigation

The `OrderDetails` page from [section 6](#6-components-razor-syntax-and-parameters) needs an `IOrderRepository`, `NavigationManager` and TempData. The test supplies an in-memory repository, renders the page as the router would (route parameters are ordinary parameters), and checks the `NotFound()` call through the fake navigation manager's event:

```csharp
// file: orders-ui/OrdersUi.Tests/PageTests.cs
using Bunit;
using Microsoft.AspNetCore.Components;
using Microsoft.AspNetCore.Components.Routing;
using Microsoft.Extensions.DependencyInjection;
using Orders;
using OrdersUi.Client.Components;
using OrdersUi.Components.Pages.Ordering;
using Xunit;

namespace OrdersUi.Tests;

public class PageTests : BunitContext
{
    public PageTests() => Services.AddSingleton<IOrderRepository, InMemoryOrderRepository>();

    [Fact]
    public void Details_page_shows_the_order()
    {
        var cut = Render<OrderDetails>(p => p.Add(c => c.Number, 1002));

        cut.WaitForAssertion(() =>
            Assert.Equal("Order 1002 Shipped", cut.Find("h2").TextContent.Trim()));
        Assert.Equal(3, cut.FindAll("li").Count);
    }

    [Fact]
    public void Unknown_order_calls_NotFound()
    {
        var navigation = Services.GetRequiredService<NavigationManager>();
        var notFound = false;
        navigation.OnNotFound += (_, _) => notFound = true;

        Render<OrderDetails>(p => p.Add(c => c.Number, 9999));

        Assert.True(notFound);
    }

    [Fact]
    public void RendererInfo_must_be_chosen_by_the_test()
    {
        var ex = Assert.ThrowsAny<Exception>(() => Render<TopCustomers>());
        Console.WriteLine("OUT: " + ex.Message.Split('\n')[0]);
    }

    [Fact]
    public void Top_customers_render_from_the_repository()
    {
        SetRendererInfo(new RendererInfo("WebAssembly", isInteractive: true));
        var cut = Render<TopCustomers>();

        cut.WaitForAssertion(() => Assert.Equal(3, cut.FindAll("li").Count));
        Console.WriteLine("OUT: " + cut.Find(".source").TextContent);
        Assert.StartsWith("Ada:", cut.Find("li").TextContent);
    }

    [Fact]
    public void Stub_replaces_a_heavy_child_component()
    {
        ComponentFactories.AddStub<OrderSummary>("<p>summary stub</p>");

        var cut = Render<OrderDetails>(p => p.Add(c => c.Number, 1002));

        cut.WaitForAssertion(() => cut.MarkupMatches("<p>summary stub</p>"));
    }
}
```

```console
$ sh orders-ui/test.sh PageTests
OUT: A component under test is trying to access the 'RendererInfo' property, which has not been specified. Set it via TestContext.Renderer.SetRendererInfo.
OUT: Running on WebAssembly, data loaded on WebAssembly
passed OrdersUi.Tests.PageTests.Details_page_shows_the_order
passed OrdersUi.Tests.PageTests.RendererInfo_must_be_chosen_by_the_test
passed OrdersUi.Tests.PageTests.Stub_replaces_a_heavy_child_component
passed OrdersUi.Tests.PageTests.Top_customers_render_from_the_repository
passed OrdersUi.Tests.PageTests.Unknown_order_calls_NotFound
```

bUnit refuses to guess where a component runs: a component that reads `RendererInfo` throws until the test calls `SetRendererInfo(...)` (first `OUT:` line). That is a feature: a component that behaves differently in static and interactive rendering should be tested in both modes. With `RendererInfo("WebAssembly", true)`, `TopCustomers` loaded its data "on WebAssembly", since in bUnit there is no prerendered state to restore (second `OUT:` line). Use `SetAssignedRenderMode(...)` on the parameter builder to test code that reads `AssignedRenderMode`.

### Tests written in Razor

With the Razor SDK in the test project, a test class can be a `.razor` file. Markup inside the test is real Razor, which makes tests for components with child content and templates much easier to read than the C# builder:

```razor
@* file: orders-ui/OrdersUi.Tests/DataListRazorTests.razor *@
@inherits BunitContext

@code {
    private readonly List<Order> orders =
    [
        new(Guid.Empty, 1, "Ada", OrderStatus.Paid, new DateOnly(2026, 12, 1), []),
        new(Guid.Empty, 2, "Grace", OrderStatus.New, new DateOnly(2026, 12, 2), []),
    ];

    [Fact]
    public void Header_and_templates_render_as_written()
    {
        var cut = Render(@<DataList Items="orders" MaxItems="1">
                              <Header>Orders</Header>
                              <ItemTemplate>@context.Customer <OrderStatusBadge Status="context.Status" /></ItemTemplate>
                          </DataList>);

        cut.MarkupMatches(@<div class="data-list">
                               <div class="header">Orders</div>
                               <ul><li diff:ignoreAttributes>Ada <span class="badge badge-paid" order-badge>Paid</span></li></ul>
                               <p class="more">and 1 more</p>
                           </div>);
    }
}
```

```console
$ sh orders-ui/test.sh DataListRazorTests
passed OrdersUi.Tests.DataListRazorTests.Header_and_templates_render_as_written
```

`diff:ignoreAttributes` tells the semantic comparer to ignore attributes on that element (Blazor adds internal ones for event handlers). Note `order-badge` in the expected markup: bUnit renders the CSS isolation scope attribute too.

### What bUnit does not do

- It does not run JavaScript, CSS or layout: no real scrolling, focus, or `getBoundingClientRect`.
- It does not test the render-mode plumbing (circuits, WebAssembly startup, prerender + persisted state together). Test that with `WebApplicationFactory` (HTTP, static HTML) and Playwright (browser).

---

## 24. .NET MAUI

**.NET Multi-platform App UI (MAUI)** builds native apps for Android, iOS, macOS (through Mac Catalyst) and Windows from one project. It is the successor of Xamarin.Forms (support for Xamarin ended in May 2024). MAUI ships as a set of SDK **workloads** (`dotnet workload install maui`), versioned together with .NET: MAUI 10 with .NET 10, MAUI 11 with .NET 11.

> **Not run.** The test machine for this guide has no MAUI workload and no Android, iOS or Windows targets, so the MAUI project code in this section was not built. The view models and services that a MAUI app uses are ordinary .NET code; [section 25](#25-mvvm-with-the-communitytoolkitmvvm) runs them for real.

### Architecture

```text
          Your app (XAML pages, view models, services)       one project, many targets
                          │
          Microsoft.Maui.Controls  (Page, Grid, Button, CollectionView, Shell, bindings)
                          │
          Handlers  (map each cross-platform control to a native control)
        ┌─────────────┬──────────────┬───────────────┬──────────────┐
     Android        iOS          Mac Catalyst       Windows
   (Android views) (UIKit)         (UIKit)         (WinUI 3)
```

- **Single project**: one `.csproj` with several target frameworks (`net11.0-android;net11.0-ios;net11.0-maccatalyst;net11.0-windows10.0.19041.0`). Platform-specific code goes into `Platforms/Android`, `Platforms/iOS`, and so on, or behind `#if ANDROID` / partial classes.
- **Handlers** replaced Xamarin's renderers. Customize a native control for all instances with `ButtonHandler.Mapper.AppendToMapping("NoBorder", (handler, view) => { ... })`.
- **Native controls**: a MAUI `Button` is a real Android `MaterialButton`, a real `UIButton` on iOS. The app looks native on each platform; pixel-identical UI across platforms is not a goal (that is where Avalonia or Uno with Skia differ, [section 29](#29-avalonia-ui-and-uno-platform)).
- **Hosting**: `MauiProgram.CreateMauiApp()` uses the same `HostApplicationBuilder` concepts as ASP.NET Core: DI, configuration, logging ([guide 06](06-hosting-di-config-logging.md)).
- Builds for iOS and Mac Catalyst require a Mac (Xcode); Windows targets require Windows.

### Project files

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFrameworks>net11.0-android;net11.0-ios;net11.0-maccatalyst</TargetFrameworks>
    <TargetFrameworks Condition="$([MSBuild]::IsOSPlatform('windows'))">$(TargetFrameworks);net11.0-windows10.0.19041.0</TargetFrameworks>
    <OutputType>Exe</OutputType>
    <UseMaui>true</UseMaui>
    <SingleProject>true</SingleProject>
    <Nullable>enable</Nullable>
    <ApplicationTitle>Orders</ApplicationTitle>
    <ApplicationId>com.example.orders</ApplicationId>
    <!-- XAML source generation: XAML is compiled to C# at build time (faster startup, AOT friendly) -->
    <MauiXamlInflator>SourceGen</MauiXamlInflator>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="CommunityToolkit.Mvvm" Version="8.4.2" />
  </ItemGroup>
</Project>
```

`MauiXamlInflator=SourceGen` is the .NET 10+ XAML source generator. Earlier versions compiled XAML with XamlC; very old apps parsed it at run time.

```csharp
// MauiProgram.cs
public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder.UseMauiApp<App>()
               .ConfigureFonts(fonts => fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular"));

        builder.Services.AddSingleton<IOrderRepository, HttpOrderRepository>();
        builder.Services.AddSingleton(new HttpClient { BaseAddress = new Uri("https://orders.example.com/") });
        builder.Services.AddTransient<OrderListViewModel>();
        builder.Services.AddTransient<OrderListPage>();      // pages are resolved from DI too

#if DEBUG
        builder.Logging.AddDebug();
#endif
        return builder.Build();
    }
}
```

### XAML

XAML is an XML language for object trees: each element creates an object, each attribute sets a property. **Bindings** connect properties of controls to properties of the `BindingContext` (the view model). With `x:DataType`, bindings are **compiled**: the compiler checks the property names and generates fast code instead of reflection.

```xml
<!-- OrderListPage.xaml -->
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:vm="clr-namespace:Orders.ViewModels"
             xmlns:orders="clr-namespace:Orders"
             x:Class="Orders.Pages.OrderListPage"
             x:DataType="vm:OrderListViewModel"
             Title="Orders">
    <Grid RowDefinitions="Auto,*,Auto" Padding="12" RowSpacing="8">
        <SearchBar Text="{Binding Filter}" Placeholder="Customer" />

        <RefreshView Grid.Row="1" IsRefreshing="{Binding LoadCommand.IsRunning}" Command="{Binding LoadCommand}">
            <CollectionView ItemsSource="{Binding VisibleOrders}" SelectionMode="Single"
                            SelectedItem="{Binding Selected}">
                <CollectionView.ItemTemplate>
                    <DataTemplate x:DataType="orders:Order">
                        <HorizontalStackLayout Spacing="12" Padding="4">
                            <Label Text="{Binding Number}" FontAttributes="Bold" />
                            <Label Text="{Binding Customer}" />
                            <Label Text="{Binding Total, StringFormat='{0:0.00}'}" />
                        </HorizontalStackLayout>
                    </DataTemplate>
                </CollectionView.ItemTemplate>
            </CollectionView>
        </RefreshView>

        <Label Grid.Row="2" Text="{Binding Summary}" />
    </Grid>
</ContentPage>
```

```csharp
// OrderListPage.xaml.cs: the "code-behind" stays almost empty in MVVM
public partial class OrderListPage : ContentPage
{
    public OrderListPage(OrderListViewModel viewModel)
    {
        InitializeComponent();
        BindingContext = viewModel;
    }

    protected override async void OnAppearing()
    {
        base.OnAppearing();
        await ((OrderListViewModel)BindingContext).LoadCommand.ExecuteAsync(null);
    }
}
```

Layouts: `Grid`, `VerticalStackLayout`/`HorizontalStackLayout`, `FlexLayout`, `AbsoluteLayout`. Lists: `CollectionView` (virtualized), `CarouselView`. Navigation: **Shell** (`AppShell.xaml` with flyout/tabs and URI routes: `await Shell.Current.GoToAsync($"orders/details?number={n}")`).

**C# markup** is the alternative to XAML: the same tree built in C# (`new Grid { Children = { new Label().Bind(Label.TextProperty, ...) } }`), helped by the `CommunityToolkit.Maui.Markup` package. Some teams prefer it because it refactors like any other code.

### Platform features

`Microsoft.Maui.Essentials` APIs (now in `Microsoft.Maui.*` namespaces) wrap device features: `Geolocation`, `MediaPicker`, `Preferences`, `SecureStorage`, `Connectivity`, `FilePicker`, `Share`, `Permissions`. Register them through their interfaces (`IGeolocation`, `IPreferences`) in DI so view models stay testable.

### Recent changes worth knowing (.NET 10)

- `ListView`, `TableView` and the `*Cell` types are deprecated: use `CollectionView`.
- `MessagingCenter` became internal: use `WeakReferenceMessenger` from CommunityToolkit.Mvvm ([section 25](#25-mvvm-with-the-communitytoolkitmvvm)).
- `DisplayAlert`/`DisplayActionSheet` and the animation methods (`FadeTo`, ...) got `...Async` replacements; `Page.IsBusy` is obsolete.
- Global XAML namespaces (`http://schemas.microsoft.com/dotnet/maui/global`) remove most `xmlns:` boilerplate.
- `dotnet run` works for Android projects (`-p:AdbTarget=-e` for the emulator), and an Aspire service-defaults template wires telemetry and service discovery into MAUI apps.
- Android runs on Mono by default; CoreCLR on Android is an experimental opt-in (`<UseMonoRuntime>false</UseMonoRuntime>`).

### Weak points to know

- Build times and tooling (emulators, provisioning profiles, Xcode versions) are the biggest day-to-day cost.
- Some controls behave differently per platform; test on real devices.
- The community toolkit (`CommunityToolkit.Maui`) fills many gaps: popups, behaviors, converters, media element.

---

## 25. MVVM with the CommunityToolkit.Mvvm

**Model-View-ViewModel (MVVM)** is the standard pattern for XAML frameworks (MAUI, WPF, WinUI, Avalonia, Uno):

- The **View** (XAML) only displays and binds.
- The **ViewModel** holds the screen's state as properties and its actions as **commands**. It raises `INotifyPropertyChanged.PropertyChanged` when a property changes, so bindings update the view. It knows nothing about controls, so it can be unit tested and reused.
- The **Model** is the domain and services (the orders, the repository).

Writing `INotifyPropertyChanged` by hand is tedious. **CommunityToolkit.Mvvm** (the "MVVM Toolkit", from the .NET Foundation; version 8.4.2) generates the boilerplate with **source generators**. It does not depend on any UI framework, which is why this section can run it in plain .NET projects on Linux. The same view models would work unchanged in MAUI, WPF, WinUI and Avalonia ([section 29](#29-avalonia-ui-and-uno-platform) reuses them in a real Avalonia window).

| Toolkit feature | Generates / provides |
|---|---|
| `ObservableObject` | Base class with `INotifyPropertyChanged`/`INotifyPropertyChanging` and `SetProperty` |
| `[ObservableProperty]` on a `partial` property | The property body that raises `PropertyChanged`, plus `partial void OnXxxChanging/OnXxxChanged` hooks |
| `[NotifyPropertyChangedFor(nameof(Other))]` | Also raises `PropertyChanged` for a dependent computed property |
| `[RelayCommand]` on a method | An `IRelayCommand` / `IAsyncRelayCommand` property named `XxxCommand` (`LoadAsync` → `LoadCommand`), with `IsRunning`, cancellation and `CanExecute` support |
| `[NotifyCanExecuteChangedFor(nameof(XxxCommand))]` | Re-evaluates a command's `CanExecute` when the property changes (buttons enable/disable) |
| `ObservableValidator` + `[NotifyDataErrorInfo]` | `INotifyDataErrorInfo` with DataAnnotations attributes |
| `WeakReferenceMessenger` / `IRecipient<T>` | Loosely coupled messages between view models (replaces MAUI's `MessagingCenter`) |

Since version 8.4 the recommended form is a **partial property** (C# 13+), not a field: `[ObservableProperty] public partial string Filter { get; set; }`. The older field form (`[ObservableProperty] private string filter;`) still works but produces analyzer suggestions, and it is not compatible with trimming/AOT on WinUI.

### The view models

```xml
<!-- file: mvvm/Orders.ViewModels/Orders.ViewModels.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="CommunityToolkit.Mvvm" Version="8.4.2" />
  </ItemGroup>
</Project>
```

```csharp
// file: mvvm/Orders.ViewModels/Services.cs
namespace Orders.ViewModels;

public sealed record OrderRow(int Number, string Customer, string Status, decimal Total);

/// <summary>What the view models need from the outside world. A MAUI app implements it with HttpClient.</summary>
public interface IOrderService
{
    Task<IReadOnlyList<OrderRow>> GetOrdersAsync(CancellationToken ct);
    Task<int> PlaceAsync(string customer, string sku, int quantity, decimal unitPrice, CancellationToken ct);
}

/// <summary>Sent through the messenger when an order was placed.</summary>
public sealed record OrderPlacedMessage(int Number);
```

```csharp
// file: mvvm/Orders.ViewModels/OrderListViewModel.cs
using System.Collections.ObjectModel;
using CommunityToolkit.Mvvm.ComponentModel;
using CommunityToolkit.Mvvm.Input;
using CommunityToolkit.Mvvm.Messaging;

namespace Orders.ViewModels;

public partial class OrderListViewModel : ObservableRecipient, IRecipient<OrderPlacedMessage>
{
    private readonly IOrderService _service;
    private IReadOnlyList<OrderRow> _all = [];

    public OrderListViewModel(IOrderService service, IMessenger messenger) : base(messenger)
    {
        _service = service;
        Filter = "";
        IsActive = true;                      // ObservableRecipient: registers the IRecipient<T> handlers
    }

    public ObservableCollection<OrderRow> VisibleOrders { get; } = [];

    [ObservableProperty]
    public partial string Filter { get; set; }

    [ObservableProperty]
    [NotifyCanExecuteChangedFor(nameof(OpenCommand))]
    public partial OrderRow? Selected { get; set; }

    public string Summary => $"{VisibleOrders.Count} of {_all.Count} orders";

    // Generated hook: runs after Filter changed.
    partial void OnFilterChanged(string value) => ApplyFilter();

    [RelayCommand]
    private async Task LoadAsync(CancellationToken ct)   // generates LoadCommand (IAsyncRelayCommand)
    {
        _all = await _service.GetOrdersAsync(ct);
        ApplyFilter();
    }

    [RelayCommand(CanExecute = nameof(CanOpen))]
    private void Open() => Opened?.Invoke(Selected!.Number);

    private bool CanOpen() => Selected is not null;

    /// <summary>Navigation is a UI concern: the view (or a navigation service) handles it.</summary>
    public event Action<int>? Opened;

    public void Receive(OrderPlacedMessage message) => LoadCommand.Execute(null);

    private void ApplyFilter()
    {
        VisibleOrders.Clear();
        foreach (var o in _all.Where(o => o.Customer.Contains(Filter, StringComparison.OrdinalIgnoreCase)))
            VisibleOrders.Add(o);
        OnPropertyChanged(nameof(Summary));
    }
}
```

```csharp
// file: mvvm/Orders.ViewModels/NewOrderViewModel.cs
using System.ComponentModel.DataAnnotations;
using CommunityToolkit.Mvvm.ComponentModel;
using CommunityToolkit.Mvvm.Input;
using CommunityToolkit.Mvvm.Messaging;

namespace Orders.ViewModels;

public partial class NewOrderViewModel(IOrderService service, IMessenger messenger) : ObservableValidator
{
    [ObservableProperty]
    [NotifyDataErrorInfo]
    [Required, MinLength(2)]
    public partial string? Customer { get; set; }

    [ObservableProperty]
    [NotifyDataErrorInfo]
    [Required, RegularExpression("^[A-Z]{2,4}-[0-9A-Z]{1,3}$", ErrorMessage = "SKU must look like KB-01.")]
    public partial string? Sku { get; set; }

    [ObservableProperty]
    [NotifyDataErrorInfo]
    [Range(1, 10)]
    [NotifyPropertyChangedFor(nameof(LineTotal))]
    public partial int Quantity { get; set; }

    [ObservableProperty]
    [NotifyPropertyChangedFor(nameof(LineTotal))]
    public partial decimal UnitPrice { get; set; }

    public decimal LineTotal => Quantity * UnitPrice;

    [ObservableProperty]
    public partial string Status { get; set; } = "";

    [RelayCommand]
    private async Task PlaceAsync(CancellationToken ct)
    {
        ValidateAllProperties();                       // also validates fields the user never touched
        if (HasErrors)
        {
            Status = string.Join(" ", GetErrors().Select(e => e.ErrorMessage));
            return;
        }
        var number = await service.PlaceAsync(Customer!, Sku!, Quantity, UnitPrice, ct);
        Status = $"Order {number} placed.";
        messenger.Send(new OrderPlacedMessage(number));
    }
}
```

`NewOrderViewModel` initializes `Status` with `= ""` directly on the partial property declaration; the .NET 11 compiler accepts that, so no constructor is needed for defaults. `OrderListViewModel` sets `Filter` in its constructor instead, which works with any compiler version.

### Running the view models without any UI

A small console program plays the role of the view. (`PublishAot=false`: file-based apps default to Native AOT, which turns on the trimming analyzers, and `ObservableValidator` validates through reflection. Without the property, every setter call on `NewOrderViewModel` produces warning IL2026 "can break functionality when trimming". That warning is real information: `ObservableValidator` is not trim-safe; [guide 10](10-performance-and-low-level.md) explains trimming.) The program it subscribes to `PropertyChanged` like a binding engine would, sets properties like a user typing, and executes commands like button clicks. A fake service stands in for the HTTP API. The `#:project` directive lets a file-based app reference a project.

```csharp
// file: mvvm/demo.cs
#:project Orders.ViewModels/Orders.ViewModels.csproj
#:property PublishAot=false
using CommunityToolkit.Mvvm.Messaging;
using Orders.ViewModels;

var service = new FakeOrderService();
var messenger = new WeakReferenceMessenger();
var list = new OrderListViewModel(service, messenger);
var form = new NewOrderViewModel(service, messenger);

list.PropertyChanged += (_, e) => Console.WriteLine($"  list changed: {e.PropertyName}");
form.PropertyChanged += (_, e) => Console.WriteLine($"  form changed: {e.PropertyName}");
form.ErrorsChanged += (_, e) => Console.WriteLine($"  form errors changed: {e.PropertyName}");

Console.WriteLine("Load:");
await list.LoadCommand.ExecuteAsync(null);
Console.WriteLine($"  {list.Summary}; Open enabled: {list.OpenCommand.CanExecute(null)}");

Console.WriteLine("Type 'gr' in the filter:");
list.Filter = "gr";
Console.WriteLine($"  {list.Summary}: {string.Join(", ", list.VisibleOrders.Select(o => o.Number))}");

Console.WriteLine("Select the first row:");
list.Selected = list.VisibleOrders[0];
Console.WriteLine($"  Open enabled: {list.OpenCommand.CanExecute(null)}");

Console.WriteLine("Place an invalid order:");
form.Quantity = 0;
await form.PlaceCommand.ExecuteAsync(null);
Console.WriteLine($"  Status: {form.Status}");

Console.WriteLine("Place a valid order:");
form.Customer = "Grace";
form.Sku = "KB-01";
form.Quantity = 2;
form.UnitPrice = 10m;
await form.PlaceCommand.ExecuteAsync(null);
Console.WriteLine($"  Status: {form.Status}; list now: {list.Summary}");

sealed class FakeOrderService : IOrderService
{
    private readonly List<OrderRow> _orders =
    [
        new(1001, "Ada", "Paid", 120m), new(1002, "Grace", "New", 80m), new(1003, "Linus", "Shipped", 45m),
    ];

    public Task<IReadOnlyList<OrderRow>> GetOrdersAsync(CancellationToken ct) =>
        Task.FromResult<IReadOnlyList<OrderRow>>(_orders.ToList());

    public Task<int> PlaceAsync(string customer, string sku, int quantity, decimal unitPrice, CancellationToken ct)
    {
        var number = _orders.Max(o => o.Number) + 1;
        _orders.Add(new OrderRow(number, customer, "New", quantity * unitPrice));
        return Task.FromResult(number);
    }
}
```

```console
$ cd mvvm
$ dotnet run demo.cs
Load:
  list changed: Summary
  3 of 3 orders; Open enabled: False
Type 'gr' in the filter:
  list changed: Summary
  list changed: Filter
  1 of 3 orders: 1002
Select the first row:
  list changed: Selected
  Open enabled: True
Place an invalid order:
  form changed: HasErrors
  form errors changed: Customer
  form errors changed: Sku
  form errors changed: Quantity
  form changed: Status
  Status: The Customer field is required. The Sku field is required. The field Quantity must be between 1 and 10.
Place a valid order:
  form errors changed: Customer
  form changed: Customer
  form errors changed: Sku
  form changed: Sku
  form changed: HasErrors
  form errors changed: Quantity
  form changed: Quantity
  form changed: LineTotal
  form changed: UnitPrice
  form changed: LineTotal
  form changed: Status
  list changed: Summary
  Status: Order 1004 placed.; list now: 2 of 4 orders
```

What the output shows about the toolkit:

- `OnFilterChanged` runs **before** the `PropertyChanged` event for `Filter`: the generated setter stores the value, calls the `On...Changed` hook (which raised `Summary`), then raises `PropertyChanged(Filter)`.
- Setting `Quantity = 0` printed nothing: the value was already 0, and the generated setter does not raise events for unchanged values.
- `ValidateAllProperties()` validated `Customer` and `Sku`, which the "user" never touched, and raised `ErrorsChanged` for each: in XAML, the fields turn red at that moment.
- Setting a valid value clears its error (`form errors changed: Customer` before `form changed: Customer`); `HasErrors` changes once, when the last error disappears.
- `[NotifyPropertyChangedFor(nameof(LineTotal))]` raised `LineTotal` after both `Quantity` and `UnitPrice`.
- The messenger delivered `OrderPlacedMessage` to the list view model, which reloaded itself (`list now: 2 of 4 orders`, since the "gr" filter is still active). The two view models do not reference each other. `WeakReferenceMessenger` holds recipients weakly, so a view model that is no longer used can be garbage-collected even if nobody unregisters it.

### Unit tests for view models

Because view models have no UI dependencies, they are tested like any class ([guide 05](05-testing.md)). A test that waits for an async command and checks `CanExecute` and `IsRunning`:

```xml
<!-- file: mvvm/Orders.ViewModels.Tests/Orders.ViewModels.Tests.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <OutputType>Exe</OutputType>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="xunit.v3.mtp-v2" Version="4.0.4" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="..\Orders.ViewModels\Orders.ViewModels.csproj" />
  </ItemGroup>
</Project>
```

```json
// file: mvvm/global.json
{
  "test": { "runner": "Microsoft.Testing.Platform" }
}
```

```csharp
// file: mvvm/Orders.ViewModels.Tests/OrderListViewModelTests.cs
using CommunityToolkit.Mvvm.Messaging;
using Orders.ViewModels;
using Xunit;

namespace Orders.ViewModels.Tests;

public class OrderListViewModelTests
{
    private sealed class SlowService(TaskCompletionSource<IReadOnlyList<OrderRow>> result) : IOrderService
    {
        public Task<IReadOnlyList<OrderRow>> GetOrdersAsync(CancellationToken ct) => result.Task.WaitAsync(ct);
        public Task<int> PlaceAsync(string c, string s, int q, decimal p, CancellationToken ct) => Task.FromResult(1);
    }

    [Fact]
    public async Task Load_command_reports_IsRunning_and_fills_the_list()
    {
        var result = new TaskCompletionSource<IReadOnlyList<OrderRow>>();
        var vm = new OrderListViewModel(new SlowService(result), new WeakReferenceMessenger());

        var running = vm.LoadCommand.ExecuteAsync(null);
        Assert.True(vm.LoadCommand.IsRunning);               // a spinner would be visible now

        result.SetResult([new OrderRow(1, "Ada", "New", 10m)]);
        await running;

        Assert.False(vm.LoadCommand.IsRunning);
        Assert.Equal("1 of 1 orders", vm.Summary);
    }

    [Fact]
    public async Task Load_can_be_cancelled()
    {
        var vm = new OrderListViewModel(new SlowService(new()), new WeakReferenceMessenger());

        var running = vm.LoadCommand.ExecuteAsync(null);
        vm.LoadCommand.Cancel();                             // the generated command passes a CancellationToken

        await Assert.ThrowsAnyAsync<OperationCanceledException>(() => running);
        Assert.True(vm.LoadCommand.ExecutionTask!.IsCanceled);
    }

    [Fact]
    public void Open_is_enabled_only_with_a_selection()
    {
        var vm = new OrderListViewModel(new SlowService(new()), new WeakReferenceMessenger());
        var changes = 0;
        vm.OpenCommand.CanExecuteChanged += (_, _) => changes++;

        Assert.False(vm.OpenCommand.CanExecute(null));
        vm.Selected = new OrderRow(7, "Ada", "New", 1m);

        Assert.True(vm.OpenCommand.CanExecute(null));
        Assert.Equal(1, changes);                            // a bound Button re-checks IsEnabled
    }
}
```

```console
$ cd mvvm/Orders.ViewModels.Tests
$ dotnet test --output detailed 2>&1 | grep -E '^(passed|failed)' | sed -E 's/ \([^)]*\)$//' | sort
passed Orders.ViewModels.Tests.OrderListViewModelTests.Load_can_be_cancelled
passed Orders.ViewModels.Tests.OrderListViewModelTests.Load_command_reports_IsRunning_and_fills_the_list
passed Orders.ViewModels.Tests.OrderListViewModelTests.Open_is_enabled_only_with_a_selection
```

| Java | .NET MVVM |
|---|---|
| JavaFX properties (`StringProperty`, `bind`) | `[ObservableProperty]` + XAML `{Binding}` |
| JavaFX `Service`/`Task` with `runningProperty` | `IAsyncRelayCommand` with `IsRunning` and cancellation |
| Event bus (Guava `EventBus`, CDI events) | `WeakReferenceMessenger` |

---

## 26. Blazor Hybrid

**Blazor Hybrid** runs Razor components inside a native app. The components execute in the app's own .NET process (not WebAssembly, not a server) and render into a local **WebView** control (WebView2 on Windows, WKWebView on Apple platforms, Android WebView). There is no network hop between the UI and .NET code, components have full access to the device (files, sensors, native APIs), and the same components can be shared with a Blazor web app through a Razor class library.

| Host | Package / template | Platforms |
|---|---|---|
| .NET MAUI | `dotnet new maui-blazor` (and `maui-blazor-web`: a MAUI app + Blazor Web App sharing a Razor class library) | Android, iOS, Mac Catalyst, Windows |
| WPF | `Microsoft.AspNetCore.Components.WebView.Wpf` | Windows |
| Windows Forms | `Microsoft.AspNetCore.Components.WebView.WindowsForms` | Windows |

`RendererInfo.Name` is `WebView` in a hybrid app. The render-mode concepts of Blazor Web Apps (static SSR, prerendering, `@rendermode`) do not apply: everything is interactive from the start.

The example adds a Blazor component to a WPF window. It was **compiled on Linux but not run**: WPF only runs on Windows. Building is possible anywhere with `EnableWindowsTargeting=true`, which downloads the Windows Desktop reference assemblies; that catches compile errors in C#, XAML and Razor, which is why the console block below shows a successful build.

```xml
<!-- file: desktop/OrdersHybrid/OrdersHybrid.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Razor">

  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net11.0-windows</TargetFramework>
    <UseWPF>true</UseWPF>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <RootNamespace>OrdersHybrid</RootNamespace>
    <!-- Lets this project build on Linux/macOS; it still only runs on Windows. -->
    <EnableWindowsTargeting>true</EnableWindowsTargeting>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.Components.WebView.Wpf" Version="11.0.10" />
  </ItemGroup>

</Project>
```

```xml
<!-- file: desktop/OrdersHybrid/MainWindow.xaml -->
<Window x:Class="OrdersHybrid.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:blazor="clr-namespace:Microsoft.AspNetCore.Components.WebView.Wpf;assembly=Microsoft.AspNetCore.Components.WebView.Wpf"
        xmlns:local="clr-namespace:OrdersHybrid"
        Title="Orders (Blazor Hybrid)" Height="450" Width="800">
    <DockPanel>
        <TextBlock DockPanel.Dock="Top" Margin="8">Native WPF header above a Blazor component</TextBlock>
        <blazor:BlazorWebView HostPage="wwwroot\index.html" Services="{DynamicResource services}">
            <blazor:BlazorWebView.RootComponents>
                <blazor:RootComponent Selector="#app" ComponentType="{x:Type local:OrderCounter}" />
            </blazor:BlazorWebView.RootComponents>
        </blazor:BlazorWebView>
    </DockPanel>
</Window>
```

```csharp
// file: desktop/OrdersHybrid/MainWindow.xaml.cs
using System.Windows;
using Microsoft.Extensions.DependencyInjection;

namespace OrdersHybrid;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        var services = new ServiceCollection();
        services.AddWpfBlazorWebView();
#if DEBUG
        services.AddBlazorWebViewDeveloperTools();     // F12 tools inside the WebView
#endif
        Resources.Add("services", services.BuildServiceProvider());
        InitializeComponent();
    }
}
```

```razor
@* file: desktop/OrdersHybrid/OrderCounter.razor *@
@using Microsoft.AspNetCore.Components.Web

<h1>Orders today: @count</h1>
<p>Running on @RendererInfo.Name, machine @Environment.MachineName</p>
<button @onclick="() => count++">Add</button>

@code {
    private int count;
}
```

```html
<!-- file: desktop/OrdersHybrid/wwwroot/index.html -->
<!DOCTYPE html>
<html>
<head><meta charset="utf-8" /><base href="/" /></head>
<body>
    <div id="app">Loading...</div>
    <script src="_framework/blazor.webview.js"></script>
</body>
</html>
```

```csharp
// file: desktop/OrdersHybrid/App.xaml.cs
using System.Windows;

namespace OrdersHybrid;

public partial class App : Application;
```

```xml
<!-- file: desktop/OrdersHybrid/App.xaml -->
<Application x:Class="OrdersHybrid.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             StartupUri="MainWindow.xaml" />
```

The package version is `11.0.10`, not the newest `11.0.20`: at the time of writing, 11.0.20 depended on `Microsoft.AspNetCore.Components.WebView` 11.0.1, which was not yet published on nuget.org, so restore failed with error NU1102. The `WebView.*` host packages follow MAUI's version numbers, while the core `WebView` package follows ASP.NET Core's; when restore fails like this, pick the newest host version whose dependencies exist.

```console
$ cd desktop/OrdersHybrid
$ dotnet build -v q 2>&1 | grep -E "Warn|Error|error"
    0 Warning(s)
    0 Error(s)
```

Notes:

- `Environment.MachineName` in a component: hybrid components run as a normal desktop process, so any .NET API is available, unlike WebAssembly.
- Navigation to external URLs opens the system browser by default (`UrlLoading` event to change that).
- Blazor Hybrid is a good way to reuse an existing Blazor UI in a desktop or mobile shell, or to build a native app with web skills. For a "real" native look, use MAUI controls (they can be mixed: a MAUI page with a `BlazorWebView` in one area).

---

## 27. WPF

**Windows Presentation Foundation (WPF)** has been the main Windows desktop UI framework since 2006. It runs on modern .NET (open source at github.com/dotnet/wpf), is fully supported, and still receives improvements (Fluent theme since .NET 9, `ThemeMode` for light/dark). It renders with DirectX, uses XAML with a very rich binding, styling and templating system, and is the framework MVVM was invented for. Use it for Windows-only line-of-business desktop apps, especially when you extend an existing WPF code base.

> **Compiled, not run.** WPF only runs on Windows. The project below reuses the `Orders.ViewModels` library from [section 25](#25-mvvm-with-the-communitytoolkitmvvm) (the same view models that ran on Linux) and was **built** on Linux with `EnableWindowsTargeting`; the window itself was not shown.

```xml
<!-- file: desktop/OrdersWpf/OrdersWpf.csproj -->
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net11.0-windows</TargetFramework>
    <UseWPF>true</UseWPF>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <EnableWindowsTargeting>true</EnableWindowsTargeting>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.Extensions.Hosting" Version="11.0.0" />
    <ProjectReference Include="..\..\mvvm\Orders.ViewModels\Orders.ViewModels.csproj" />
  </ItemGroup>

</Project>
```

The Generic Host gives a WPF app the same DI, configuration and logging as a web app ([guide 06](06-hosting-di-config-logging.md)). `App` builds the host, resolves the main window, and shows it:

```xml
<!-- file: desktop/OrdersWpf/App.xaml -->
<Application x:Class="OrdersWpf.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             ThemeMode="System">
    <!-- ThemeMode (.NET 9+): Fluent styles that follow the Windows light/dark setting -->
</Application>
```

```csharp
// file: desktop/OrdersWpf/App.xaml.cs
using System.Windows;
using CommunityToolkit.Mvvm.Messaging;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Orders.ViewModels;

namespace OrdersWpf;

public partial class App : Application
{
    private readonly IHost _host = Host.CreateDefaultBuilder()
        .ConfigureServices(services =>
        {
            services.AddSingleton<IMessenger>(WeakReferenceMessenger.Default);
            services.AddSingleton<IOrderService, InMemoryOrderService>();
            services.AddTransient<OrderListViewModel>();
            services.AddTransient<MainWindow>();
        })
        .Build();

    protected override async void OnStartup(StartupEventArgs e)
    {
        base.OnStartup(e);
        await _host.StartAsync();
        var window = _host.Services.GetRequiredService<MainWindow>();
        window.Show();
    }

    protected override async void OnExit(ExitEventArgs e)
    {
        await _host.StopAsync();
        _host.Dispose();
        base.OnExit(e);
    }
}

internal sealed class InMemoryOrderService : IOrderService
{
    private readonly List<OrderRow> _orders = [new(1001, "Ada", "Paid", 120m), new(1002, "Grace", "New", 80m)];

    public Task<IReadOnlyList<OrderRow>> GetOrdersAsync(CancellationToken ct) =>
        Task.FromResult<IReadOnlyList<OrderRow>>(_orders.ToList());

    public Task<int> PlaceAsync(string customer, string sku, int quantity, decimal unitPrice, CancellationToken ct) =>
        Task.FromResult(0);
}
```

```xml
<!-- file: desktop/OrdersWpf/MainWindow.xaml -->
<Window x:Class="OrdersWpf.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:vm="clr-namespace:Orders.ViewModels;assembly=Orders.ViewModels"
        mc:Ignorable="d"
        d:DataContext="{d:DesignInstance Type=vm:OrderListViewModel}"
        Title="Orders" Height="400" Width="600">
    <DockPanel Margin="12">
        <StackPanel DockPanel.Dock="Top" Orientation="Horizontal" Margin="0,0,0,8">
            <TextBox Width="200" Text="{Binding Filter, UpdateSourceTrigger=PropertyChanged}" />
            <Button Content="Reload" Margin="8,0" Command="{Binding LoadCommand}" />
            <Button Content="Open" Command="{Binding OpenCommand}" />
        </StackPanel>
        <TextBlock DockPanel.Dock="Bottom" Text="{Binding Summary}" />
        <DataGrid ItemsSource="{Binding VisibleOrders}" SelectedItem="{Binding Selected}"
                  AutoGenerateColumns="False" IsReadOnly="True">
            <DataGrid.Columns>
                <DataGridTextColumn Header="#" Binding="{Binding Number}" />
                <DataGridTextColumn Header="Customer" Binding="{Binding Customer}" Width="*" />
                <DataGridTextColumn Header="Status" Binding="{Binding Status}" />
                <DataGridTextColumn Header="Total" Binding="{Binding Total, StringFormat=0.00}" />
            </DataGrid.Columns>
        </DataGrid>
    </DockPanel>
</Window>
```

```csharp
// file: desktop/OrdersWpf/MainWindow.xaml.cs
using System.Windows;
using Orders.ViewModels;

namespace OrdersWpf;

public partial class MainWindow : Window
{
    public MainWindow(OrderListViewModel viewModel)
    {
        InitializeComponent();
        DataContext = viewModel;
        viewModel.Opened += number => MessageBox.Show(this, $"Open order {number}");
        Loaded += async (_, _) => await viewModel.LoadCommand.ExecuteAsync(null);
    }
}
```

```console
$ cd desktop/OrdersWpf
$ dotnet build -v q 2>&1 | grep -E "Warn|Error|error"
    0 Warning(s)
    0 Error(s)
```

WPF concepts in one table:

| Concept | Meaning |
|---|---|
| `DependencyProperty` | The property system behind bindings, styles and animations (controls' properties are dependency properties) |
| `{Binding Path, Mode, UpdateSourceTrigger, Converter, StringFormat}` | Data binding to the `DataContext`; `UpdateSourceTrigger=PropertyChanged` updates on every keystroke (the default for `TextBox.Text` is on focus loss) |
| `ICommand` | Buttons bind `Command` to view-model commands; `CanExecute` enables/disables them automatically |
| `DataTemplate`, `ControlTemplate`, `Style` | Visual customization: how data looks, how a control looks, shared property values |
| `Dispatcher` | The UI thread; `Dispatcher.InvokeAsync` from background threads (`await` in event handlers returns to the UI thread automatically) |
| `d:DataContext` (design-time) | IntelliSense and designer support for bindings; WPF has no compiled bindings like MAUI's `x:DataType`, so binding typos show up only as runtime trace warnings |

WPF has no cross-platform story. For a WPF-like experience on Linux and macOS, look at Avalonia ([section 29](#29-avalonia-ui-and-uno-platform)); for a modern Windows-only stack, WinUI 3.

---

## 28. Windows Forms

**Windows Forms (WinForms)** wraps the classic Win32 controls. It is the quickest way to build a simple Windows tool: drag controls in the Visual Studio designer, double-click to write event handlers. It runs on modern .NET (open source at github.com/dotnet/winforms) and is maintained: .NET 8–10 improved data binding (commands and `INotifyPropertyChanged` view models), high-DPI support, async APIs like `Control.InvokeAsync` and `Form.ShowAsync` (.NET 9), and dark mode (`Application.SetColorMode`, .NET 9, experimental at first).

> **Compiled, not run** (Windows only), as with WPF.

The designer normally generates `Form1.Designer.cs`. Writing the controls in code shows what the designer does and keeps the example in one file:

```xml
<!-- file: desktop/OrdersWinForms/OrdersWinForms.csproj -->
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net11.0-windows</TargetFramework>
    <UseWindowsForms>true</UseWindowsForms>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <EnableWindowsTargeting>true</EnableWindowsTargeting>
  </PropertyGroup>

</Project>
```

```csharp
// file: desktop/OrdersWinForms/Program.cs
namespace OrdersWinForms;

internal static class Program
{
    [STAThread]
    private static void Main()
    {
        ApplicationConfiguration.Initialize();   // generated: high DPI mode, visual styles, default font
        Application.Run(new OrdersForm());
    }
}

public sealed record OrderRow(int Number, string Customer, string Status, decimal Total);

public sealed class OrdersForm : Form
{
    private readonly BindingSource _orders = new();
    private readonly DataGridView _grid = new() { Dock = DockStyle.Fill, ReadOnly = true, AutoGenerateColumns = true };
    private readonly TextBox _filter = new() { PlaceholderText = "Customer", Width = 200 };
    private readonly Button _reload = new() { Text = "Reload", AutoSize = true };
    private readonly Label _status = new() { Dock = DockStyle.Bottom, AutoSize = true };
    private List<OrderRow> _all = [];

    public OrdersForm()
    {
        Text = "Orders";
        Width = 600;
        Height = 400;

        var top = new FlowLayoutPanel { Dock = DockStyle.Top, AutoSize = true };
        top.Controls.AddRange([_filter, _reload]);
        Controls.Add(_grid);                 // Fill first, docked bars after: docking order matters
        Controls.Add(top);
        Controls.Add(_status);

        _grid.DataSource = _orders;
        _filter.TextChanged += (_, _) => ApplyFilter();
        _reload.Click += async (_, _) => await LoadAsync();
        Load += async (_, _) => await LoadAsync();
    }

    private async Task LoadAsync()
    {
        _reload.Enabled = false;
        _status.Text = "Loading...";
        // Simulated I/O. After the await we are back on the UI thread (WindowsFormsSynchronizationContext).
        _all = await Task.Run(() => new List<OrderRow>
        {
            new(1001, "Ada", "Paid", 120m), new(1002, "Grace", "New", 80m), new(1003, "Linus", "Shipped", 45m),
        });
        ApplyFilter();
        _reload.Enabled = true;
    }

    private void ApplyFilter()
    {
        _orders.DataSource = _all.Where(o => o.Customer.Contains(_filter.Text, StringComparison.OrdinalIgnoreCase)).ToList();
        _status.Text = $"{_orders.Count} of {_all.Count} orders";
    }
}
```

```console
$ cd desktop/OrdersWinForms
$ dotnet build -v q 2>&1 | grep -E "Warn|Error|error"
    0 Warning(s)
    0 Error(s)
```

Rules that still matter in WinForms:

- **Only the UI thread may touch controls.** Use `async`/`await` in event handlers (as above) and the continuation returns to the UI thread; from other threads use `control.InvokeAsync(...)` (.NET 9) or `BeginInvoke`. A violation throws "Cross-thread operation not valid" in Debug.
- `async void` is acceptable only for event handlers; catch exceptions in them, or they crash the app.
- Keep logic out of forms: a form full of business code is the classic WinForms maintenance problem. The MVVM view models of section 25 can be bound in WinForms too (`Button.Command`, `BindingSource` over a view model, since .NET 7).
- WinForms does not run on Linux or macOS (Mono's old implementation is not maintained).

---

## 29. Avalonia UI and Uno Platform

Microsoft's own native UI stacks either skip Linux (MAUI) or are Windows-only (WPF, WinForms, WinUI). Two open-source frameworks fill the gap and are widely used for cross-platform desktop apps in .NET.

### Avalonia UI

**Avalonia** (avaloniaui.net, MIT license; version 12.2.1 used here) is a XAML framework in the spirit of WPF that runs on Windows, macOS, Linux (X11 and Wayland via its own windowing), iOS, Android and the browser (WebAssembly). It **draws every control itself** with Skia instead of wrapping native controls, so an app looks and behaves the same everywhere. Commercial add-ons exist (Avalonia Accelerate: a WebView, a visual designer, and more), but the framework itself is free. A related commercial product, *Avalonia XPF*, runs existing WPF apps unchanged on macOS and Linux.

Differences from WPF worth knowing: styling uses CSS-like selectors (`<Style Selector="Button.primary:pointerover">`), XAML files are `.axaml`, bindings are **compiled** when `x:DataType` is set (typos are build errors), and `DataGrid` is a separate package.

Avalonia builds and runs on Linux, so this example was built and its UI was tested with **Avalonia.Headless**, which runs the real framework (layout, bindings, input, rendering) without a screen. The window reuses the `Orders.ViewModels` project from [section 25](#25-mvvm-with-the-communitytoolkitmvvm): the same view model that WPF uses in [section 27](#27-wpf).

```xml
<!-- file: desktop/OrdersAvalonia/OrdersAvalonia.csproj -->
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Avalonia" Version="12.2.1" />
    <PackageReference Include="Avalonia.Desktop" Version="12.2.1" />
    <PackageReference Include="Avalonia.Themes.Fluent" Version="12.2.1" />
    <ProjectReference Include="..\..\mvvm\Orders.ViewModels\Orders.ViewModels.csproj" />
  </ItemGroup>

</Project>
```

```csharp
// file: desktop/OrdersAvalonia/Program.cs
using Avalonia;

namespace OrdersAvalonia;

public static class Program
{
    [STAThread]
    public static void Main(string[] args) =>
        BuildAvaloniaApp().StartWithClassicDesktopLifetime(args);

    // Also used by the designer and by the headless tests.
    public static AppBuilder BuildAvaloniaApp() =>
        AppBuilder.Configure<App>().UsePlatformDetect().LogToTrace();
}
```

```xml
<!-- file: desktop/OrdersAvalonia/App.axaml -->
<Application xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             x:Class="OrdersAvalonia.App"
             RequestedThemeVariant="Default">
    <Application.Styles>
        <FluentTheme />
    </Application.Styles>
</Application>
```

```csharp
// file: desktop/OrdersAvalonia/App.axaml.cs
using Avalonia;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Markup.Xaml;
using CommunityToolkit.Mvvm.Messaging;
using Orders.ViewModels;

namespace OrdersAvalonia;

public partial class App : Application
{
    public override void Initialize() => AvaloniaXamlLoader.Load(this);

    public override void OnFrameworkInitializationCompleted()
    {
        if (ApplicationLifetime is IClassicDesktopStyleApplicationLifetime desktop)
        {
            var viewModel = new OrderListViewModel(new SampleOrderService(), WeakReferenceMessenger.Default);
            desktop.MainWindow = new MainWindow { DataContext = viewModel };
        }
        base.OnFrameworkInitializationCompleted();
    }
}

public sealed class SampleOrderService : IOrderService
{
    public Task<IReadOnlyList<OrderRow>> GetOrdersAsync(CancellationToken ct) =>
        Task.FromResult<IReadOnlyList<OrderRow>>(
        [
            new(1001, "Ada", "Paid", 120m), new(1002, "Grace", "New", 80m),
            new(1003, "Linus", "Shipped", 45m), new(1004, "Grace", "Paid", 300m),
        ]);

    public Task<int> PlaceAsync(string customer, string sku, int quantity, decimal unitPrice, CancellationToken ct) =>
        Task.FromResult(0);
}
```

```xml
<!-- file: desktop/OrdersAvalonia/MainWindow.axaml -->
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:vm="using:Orders.ViewModels"
        x:Class="OrdersAvalonia.MainWindow"
        x:DataType="vm:OrderListViewModel"
        Title="Orders" Width="500" Height="350">
    <DockPanel Margin="12">
        <StackPanel DockPanel.Dock="Top" Orientation="Horizontal" Spacing="8">
            <TextBox x:Name="FilterBox" Width="200" Text="{Binding Filter}" PlaceholderText="Customer" />
            <Button x:Name="ReloadButton" Content="Reload" Command="{Binding LoadCommand}" />
            <Button x:Name="OpenButton" Content="Open" Command="{Binding OpenCommand}" />
        </StackPanel>
        <TextBlock x:Name="SummaryText" DockPanel.Dock="Bottom" Text="{Binding Summary}" />
        <ListBox x:Name="OrdersList" ItemsSource="{Binding VisibleOrders}" SelectedItem="{Binding Selected}">
            <ListBox.ItemTemplate>
                <DataTemplate x:DataType="vm:OrderRow">
                    <TextBlock>
                        <Run Text="{Binding Number}" FontWeight="Bold" />
                        <Run Text="{Binding Customer}" />
                        <Run Text="{Binding Total, StringFormat='{}{0:0.00}'}" />
                    </TextBlock>
                </DataTemplate>
            </ListBox.ItemTemplate>
        </ListBox>
    </DockPanel>
</Window>
```

```csharp
// file: desktop/OrdersAvalonia/MainWindow.axaml.cs
using Avalonia.Controls;
using Orders.ViewModels;

namespace OrdersAvalonia;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
        Opened += async (_, _) => await ((OrderListViewModel)DataContext!).LoadCommand.ExecuteAsync(null);
    }
}
```

The headless tests drive the real window: they type into the `TextBox` with simulated keyboard input and click the button with a simulated mouse, then read what the controls display.

```xml
<!-- file: desktop/OrdersAvalonia.Tests/OrdersAvalonia.Tests.csproj -->
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <OutputType>Exe</OutputType>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Avalonia.Headless.XUnit" Version="12.2.1" />
    <!-- 3.2.2, not 4.x: Avalonia.Headless.XUnit 12.2.1 is compiled against xUnit v3 3.x -->
    <PackageReference Include="xunit.v3.mtp-v2" Version="3.2.2" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\OrdersAvalonia\OrdersAvalonia.csproj" />
  </ItemGroup>

</Project>
```

```json
// file: desktop/global.json
{
  "test": { "runner": "Microsoft.Testing.Platform" }
}
```

```csharp
// file: desktop/OrdersAvalonia.Tests/MainWindowTests.cs
using Avalonia;
using Avalonia.Controls;
using Avalonia.Headless;
using Avalonia.Headless.XUnit;
using Avalonia.Input;
using Avalonia.Threading;
using CommunityToolkit.Mvvm.Messaging;
using Orders.ViewModels;
using OrdersAvalonia;
using Xunit;

[assembly: AvaloniaTestApplication(typeof(TestAppBuilder))]

public static class TestAppBuilder
{
    public static AppBuilder BuildAvaloniaApp() =>
        AppBuilder.Configure<App>().UseHeadless(new AvaloniaHeadlessPlatformOptions());
}

public class MainWindowTests
{
    private static MainWindow OpenWindow()
    {
        var window = new MainWindow
        {
            DataContext = new OrderListViewModel(new SampleOrderService(), new WeakReferenceMessenger()),
        };
        window.Show();                                    // raises Opened, which loads the orders
        Dispatcher.UIThread.RunJobs();
        return window;
    }

    [AvaloniaFact]
    public void Window_loads_orders_on_open()
    {
        var window = OpenWindow();

        Assert.Equal("4 of 4 orders", window.FindControl<TextBlock>("SummaryText")!.Text);
        Assert.Equal(4, window.FindControl<ListBox>("OrdersList")!.ItemCount);
    }

    [AvaloniaFact]
    public void Typing_in_the_filter_box_filters_the_list()
    {
        var window = OpenWindow();
        window.FindControl<TextBox>("FilterBox")!.Focus();

        window.KeyTextInput("gra");                       // simulated keyboard input
        Dispatcher.UIThread.RunJobs();

        Assert.Equal("2 of 4 orders", window.FindControl<TextBlock>("SummaryText")!.Text);
    }

    [AvaloniaFact]
    public void Open_button_is_enabled_by_selecting_a_row()
    {
        var window = OpenWindow();
        var open = window.FindControl<Button>("OpenButton")!;
        Assert.False(open.IsEffectivelyEnabled);

        window.FindControl<ListBox>("OrdersList")!.SelectedIndex = 1;
        Dispatcher.UIThread.RunJobs();

        Assert.True(open.IsEffectivelyEnabled);
        var vm = (OrderListViewModel)window.DataContext!;
        int? opened = null;
        vm.Opened += n => opened = n;
        open.Command!.Execute(null);
        Assert.Equal(1002, opened);
    }
}
```

```console
$ cd desktop/OrdersAvalonia.Tests
$ dotnet test --output detailed 2>&1 | grep -E '^(passed|failed)|error' | sed -E 's/ \([^)]*\)$//' | sort
passed MainWindowTests.Open_button_is_enabled_by_selecting_a_row
passed MainWindowTests.Typing_in_the_filter_box_filters_the_list
passed MainWindowTests.Window_loads_orders_on_open
```

The first version of this test project referenced `xunit.v3.mtp-v2` 4.0.4, the newest xUnit at the time. It compiled, but every test failed during discovery with `System.MissingMethodException: Method not found: ... Xunit.v3.TestIntrospectionHelper.GetTestCaseDetails(...)`: `Avalonia.Headless.XUnit` 12.2.1 was compiled against xUnit v3 3.x, whose internal API changed in 4.0. Integration packages that plug into a test framework's extensibility API pin you to the major version they were built against; check their dependency list on nuget.org before upgrading the test framework.

To run the app itself on a desktop: `dotnet run --project desktop/OrdersAvalonia`. Templates are available with `dotnet new install Avalonia.Templates` (`avalonia.app`, `avalonia.mvvm`, `avalonia.xplat`).

### Uno Platform

**Uno Platform** (platform.uno, Apache 2.0) takes the opposite starting point: it implements the **WinUI 3 API** (the modern Windows XAML) on every platform. Code written for WinUI runs on Windows natively and on iOS, Android, macOS, Linux and WebAssembly through Uno. It renders with its own Skia-based engine: Skia became the default for new apps in Uno 6.4, and Uno 7 retired the native renderers on non-Windows targets (on Windows, the WinAppSDK target uses real WinUI). It offers C# Markup as an alternative to XAML, and provides "Uno Extensions" (navigation, DI, configuration based on the Generic Host) and the MVUX pattern (immutable state with feeds). Uno projects use the `Uno.Sdk` MSBuild SDK (version 7.0.22 at the time of writing) with a single project for all targets.

Uno was **not built** for this guide (its project setup depends on the `uno-check` tool and platform workloads), so no Uno example is shown here; its XAML and view-model code look like WinUI/WPF code with the same MVVM Toolkit view models.

### Avalonia, Uno or MAUI?

| | Avalonia | Uno Platform | .NET MAUI |
|---|---|---|---|
| API style | WPF-like XAML (`.axaml`) | WinUI 3 XAML | MAUI XAML (Xamarin.Forms heritage) |
| Rendering | Own (Skia), identical everywhere | Own (Skia) since Uno 7; WinUI on Windows | Native controls per platform |
| Linux desktop | Yes | Yes | No (community efforts only) |
| Browser | Yes (WebAssembly) | Yes (WebAssembly) | No (use Blazor) |
| Mobile | Yes | Yes | Yes (main focus) |
| Best fit | Desktop-first cross-platform apps, WPF migration | WinUI apps that must also run elsewhere | Mobile apps with native look, Microsoft-supported stack |

---

## 30. Choosing a UI stack

| Requirement | First choice | Also consider |
|---|---|---|
| Public web site, content, SEO | Blazor static SSR (+ streaming, enhanced navigation, islands of interactivity) | Razor Pages / MVC; a JavaScript framework + ASP.NET Core API |
| Internal line-of-business web app, small team, data on the server | Blazor Interactive Server | Blazor Auto |
| Web app for many anonymous users, low server cost, offline | Blazor WebAssembly (in a Blazor Web App, or standalone/PWA) | JavaScript SPA (React, Angular, Vue) |
| Team already strong in a JS framework | Keep the JS framework; ASP.NET Core for the API ([guide 07](07-aspnet-core.md)) | Blazor for new internal tools |
| Mobile app (iOS + Android) with native look | .NET MAUI | Uno Platform, Avalonia; Blazor Hybrid inside MAUI to share web UI |
| Mobile + web sharing one UI | Blazor Web App + MAUI Blazor Hybrid sharing a Razor class library (`maui-blazor-web` template) | Uno Platform (WebAssembly + mobile) |
| Windows desktop, new app | WPF (mature, huge ecosystem) or WinUI 3 (modern Windows look) | Avalonia if Linux/macOS may come later |
| Windows desktop, existing WPF/WinForms app | Keep it, move to modern .NET (`dotnet upgrade-assistant`), add Blazor Hybrid for new screens | Avalonia XPF to run WPF on other OSes |
| Small internal Windows tool, quickly | WinForms | WPF |
| Cross-platform desktop (Windows, macOS, Linux) | Avalonia | Uno Platform; Electron/Tauri + Blazor (outside .NET's mainstream) |
| Kiosk/embedded Linux device | Avalonia (framebuffer/DRM support) | Uno Platform |

Questions that settle most debates:

1. **Where must it run?** Browser only → Blazor. Phones → MAUI/Uno/Avalonia. Linux desktop → Avalonia/Uno. Windows only → anything.
2. **Who maintains it?** Web developers → Blazor (HTML/CSS skills transfer). XAML developers → WPF/MAUI/Avalonia/Uno.
3. **How long must it live?** Prefer stacks with a clear owner: Blazor, MAUI, WPF, WinForms are supported by Microsoft; Avalonia and Uno by companies with commercial offerings around open-source cores.
4. **What already exists?** Reuse beats rewrite: view models built with CommunityToolkit.Mvvm move between XAML frameworks almost unchanged (this guide used the same view model in a console demo, WPF and Avalonia); Razor components move between Blazor Web Apps and Blazor Hybrid.

---

## 31. Java comparison

| Java | .NET | Notes |
|---|---|---|
| Swing | WinForms | Classic widget toolkits with event handlers. Swing is cross-platform, WinForms is Windows-only |
| JavaFX (FXML, properties, bindings, CSS) | WPF / Avalonia (XAML, dependency properties, bindings, styles) | Closest pair. JavaFX's FXML ≈ XAML; `ObservableValue` ≈ `INotifyPropertyChanged`. Avalonia's CSS-like selectors are close to JavaFX CSS |
| SceneBuilder | Visual Studio XAML designer, Avalonia designer previewer | |
| Vaadin Flow (server-side components, WebSocket) | Blazor Interactive Server | Same architecture: UI state on the server, DOM diffs over a socket, sticky sessions |
| Vaadin Hilla, GWT/J2CL (Java in the browser) | Blazor WebAssembly | |
| Thymeleaf / JSP / JSF | Blazor static SSR, Razor Pages | |
| Android (Kotlin/Java, Jetpack Compose) | .NET MAUI (Android target) | MAUI wraps the native Android views; Compose ≈ C# Markup in spirit |
| Compose Multiplatform | Avalonia, Uno Platform | Both draw their own UI on desktop and mobile |
| JUnit + TestFX (JavaFX UI tests) | bUnit (Blazor), Avalonia.Headless | |
| Selenium / Playwright for Java | Playwright for .NET | Same tool, different binding |

The biggest conceptual difference: Java desktop UI has largely stagnated (Swing is in maintenance, JavaFX lives on as OpenJFX), while .NET has several actively developed UI stacks. The flip side is the choice problem this guide's [section 30](#30-choosing-a-ui-stack) tries to solve.

---

## 32. Legacy you will still see

| Legacy | Modern replacement |
|---|---|
| "Blazor Server" app (`blazorserver` template, `_Host.cshtml`, `MapBlazorHub()`, `MapFallbackToPage("/_Host")`) | Blazor Web App with `AddInteractiveServerComponents()`/`MapRazorComponents<App>()` (.NET 8+) |
| "Blazor WebAssembly hosted" (`--hosted`: Client/Server/Shared projects) | Blazor Web App with `--interactivity WebAssembly` (server + `.Client` project) |
| `<component type="typeof(App)" render-mode="ServerPrerendered" />` in a Razor page | `@rendermode` and `<Routes @rendermode=...>` |
| `<CascadingAuthenticationState>` wrapping the router | `builder.Services.AddCascadingAuthenticationState()` |
| `<NotFound>` fragment in the `Router` | `NotFoundPage` parameter + `NavigationManager.NotFound()` (.NET 10) |
| `PersistentComponentState` + `RegisterOnPersisting` by hand | `[PersistentState]` (.NET 10) |
| `app.UseAntiforgery()` (required in .NET 8–10) | Automatic CSRF protection (.NET 11) |
| `blazor.server.js` / `blazor.webassembly.js` in a server-rendered page | `blazor.web.js` |
| `Microsoft.AspNetCore.Components.WebAssembly.DevServer` | `Microsoft.AspNetCore.Components.Gateway` (.NET 11) |
| `BlazorCacheBootResources`, `blazor.boot.json` | Removed/inlined (.NET 10) |
| bUnit 1.x `TestContext`, `RenderComponent` | bUnit 2.x `BunitContext`, `Render` |
| Xamarin.Forms (`Xamarin.Forms` namespaces, renderers) | .NET MAUI (handlers); Xamarin support ended May 2024 |
| MAUI `ListView`, `MessagingCenter` | `CollectionView`, `WeakReferenceMessenger` |
| MVVM Toolkit field syntax `[ObservableProperty] private string name;` | Partial property syntax (8.4+) |
| MvvmLight, Prism's older versions | CommunityToolkit.Mvvm (Prism is still active and commercial-licensed in v9) |
| WPF/WinForms on .NET Framework 4.x (`packages.config`, `app.config`) | Same frameworks on modern .NET (`net11.0-windows`, SDK-style projects) |

---

## 33. Best practices

- **Default to static SSR** in a Blazor Web App and add interactivity per component where it pays off. Every interactive component costs either server memory (circuits) or download size (WebAssembly).
- **Design components for prerendering**: render a sensible "loading" state, load data in `OnInitializedAsync` with `??=` and `[PersistentState]`, call JavaScript only in `OnAfterRenderAsync`.
- **Keep components small** and push logic into services (or view models for XAML). Test logic with plain unit tests, components with bUnit, the whole app with Playwright.
- **Never trust the browser**: validate on the server, authorize every API, and remember that WebAssembly code and parameters are public.
- **Respect lifetimes**: no per-user state in singletons; `IDbContextFactory` instead of a scoped `DbContext` in Interactive Server; unsubscribe events in `Dispose`.
- **Use `@key` in lists** whose items can be inserted, removed or reordered.
- **Pin and check versions** of UI packages: integration packages (bUnit, Avalonia.Headless.XUnit, WebView hosts) depend on specific versions of other frameworks.
- For XAML apps, use **compiled bindings** (`x:DataType`) where the framework supports them (MAUI, Avalonia, WinUI) and **source-generated view models** (CommunityToolkit.Mvvm).
- Test static SSR pages over HTTP (as this guide did with `curl`, or `WebApplicationFactory` in tests): the HTML that reaches the browser is the contract.

---

## 34. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| `@onclick` in a component without `@using Microsoft.AspNetCore.Components.Web` | Button does nothing; warning "field is never assigned"; `onclick` appears as text attribute | Import the namespace in `_Imports.razor` (also in test projects and class libraries) |
| Expecting events to work on a static SSR page | Clicks do nothing, no error | Give the component (or page) an interactive render mode, or use a form post |
| Folder named like a namespace (`Pages/Orders` while using namespace `Orders`) | "The type or namespace name 'Order' could not be found" | Rename the folder or fully qualify (`global::Orders.Order`) |
| `[SupplyParameterFromQuery]`/`[SupplyParameterFromForm]` property with an initializer | Value is `0`/`null` when the key is missing, initializer ignored | Make it nullable and apply the default where it is used, or use `??=` in `OnInitialized` |
| Binding inputs through a local variable in a static SSR form (`var line = Model.Lines[i]; @bind-Value="line.Sku"`) | Field names become `line.Sku`; posted values are lost | Bind through the model: `Model.Lines[index].Sku` |
| Loading data in `OnInitializedAsync` of a prerendered interactive component | Data loads twice, UI flickers | `[PersistentState]` + `??=`, or disable prerendering |
| Calling JavaScript in `OnInitialized{Async}` | `InvalidOperationException` during prerendering | Call it in `OnAfterRenderAsync(firstRender)` |
| Modifying a `[Parameter]` from inside the component | Value resets when the parent re-renders | Keep a private copy, or raise `ValueChanged` and let the parent own the value |
| `StateHasChanged()` from a timer or background thread | "The current thread is not associated with the Dispatcher" (Server) | `await InvokeAsync(StateHasChanged)` |
| Scoped `DbContext` in Interactive Server | "A second operation was started on this context", stale data | `IDbContextFactory<T>` and short-lived contexts |
| Per-user state in a singleton | Users see each other's data (Server only) | Scoped service or component state |
| Event subscriptions without unsubscribe | Memory grows per circuit; handlers run on disposed components | `@implements IDisposable`, unsubscribe in `Dispose` |
| Delegate parameter (`Action`, `EventCallback`) into a component with a different render mode | HTTP 500 "Cannot pass the parameter ... arbitrary code and cannot be serialized" | Pass data, not delegates; put the interactive boundary higher |
| `RenderFragment` child content into an interactive component (.NET 11) | Content appears but its event handlers do nothing | It is serialized as static HTML; move interactive markup into a component inside the boundary |
| `<CascadingValue>` in a static layout feeding interactive components | Cascading parameter is `null` in the interactive component | `builder.Services.AddCascadingValue(...)` (root-level) |
| Reading `HttpContext` in an interactive component | `null` reference | Read it during static rendering/prerendering and persist the value |
| `[SupplyParameterFromTempData]` value displayed directly | Flash message never goes away | Copy it, then set the property to `null` |
| Counting `.validation-message` elements (.NET 11) | Extra empty, hidden entries | Select `.validation-message:not([hidden])` |
| Static assets of the `.Client` project when running unpublished in Production | Empty responses; log "Static Web Assets are not enabled" | Run in Development, or `dotnet publish` |
| QuickGrid column titles changed (.NET 11 URL navigation) | Bookmarked sort links silently stop sorting | Keep titles stable; prefix query names for multiple grids |
| Test framework integration package on a newer framework major (Avalonia.Headless.XUnit + xUnit 4) | `MissingMethodException` during test discovery | Use the major version the integration package was built against |
| `Math.Round(12.345m, 2)` expected to give 12.35 | 12.34 | Banker's rounding is the default; pass `MidpointRounding.AwayFromZero` |
| WPF/WinForms project built on Linux CI | "NETSDK1100: To build a project targeting Windows on this operating system, set the EnableWindowsTargeting property to true" | Set `EnableWindowsTargeting` to build (it still only runs on Windows) |

---

## 35. Cheat sheet

```text
dotnet new blazor -o App [--interactivity None|Server|WebAssembly|Auto] [--all-interactive] [--empty] [--auth Individual]
dotnet new blazorwasm -o App [--pwa] [--empty]          standalone WebAssembly
dotnet new razorclasslib -o Components                 shared components
dotnet new maui | maui-blazor | maui-blazor-web         (needs: dotnet workload install maui)
dotnet new wpf | winforms                               (Windows; build elsewhere with -p:EnableWindowsTargeting=true)
```

```razor
@page "/orders/{Number:int}"                @* route + constraint *@
@rendermode InteractiveServer               @* or InteractiveWebAssembly / InteractiveAuto *@
@attribute [StreamRendering]                @* stream async content in static SSR *@
@attribute [Authorize(Roles = "admin")]
@inject IOrderRepository Repository
@implements IDisposable

<PageTitle>Order @Number</PageTitle>
<Child Value="x" @bind-Value="y" @bind-Value:after="Save" OnAdd="HandleAdd" @key="item.Id" @ref="child" />
<input @bind="name" @bind:event="oninput" @onkeydown="OnKey" @onkeydown:preventDefault />
<Counter @rendermode="new InteractiveServerRenderMode(prerender: false)" />

@code {
    [Parameter, EditorRequired] public int Number { get; set; }
    [Parameter] public EventCallback<OrderItem> OnAdd { get; set; }
    [Parameter] public RenderFragment? ChildContent { get; set; }
    [Parameter] public RenderFragment<Order>? ItemTemplate { get; set; }
    [CascadingParameter] public UiSettings? Settings { get; set; }
    [SupplyParameterFromQuery] public int? Page { get; set; }
    [SupplyParameterFromForm] public NewOrderForm? Model { get; set; }
    [SupplyParameterFromTempData] public string? Flash { get; set; }     // .NET 11
    [PersistentState] public List<Order>? Orders { get; set; }           // .NET 10

    protected override async Task OnInitializedAsync() => Orders ??= await Repository.ListAsync();
    protected override async Task OnAfterRenderAsync(bool firstRender) { if (firstRender) { /* JS interop */ } }
    public void Dispose() { /* unsubscribe */ }
}
```

| Task | API |
|---|---|
| Where am I running? | `RendererInfo.Name` (`Static`/`Server`/`WebAssembly`/`WebView`), `RendererInfo.IsInteractive`, `AssignedRenderMode` |
| Re-render from outside | `await InvokeAsync(StateHasChanged)` |
| Navigate / 404 | `Navigation.NavigateTo(url)`, `Navigation.NotFound()` |
| Form (static SSR) | `<EditForm Model FormName OnValidSubmit Enhance>` + `[SupplyParameterFromForm]` |
| Nested validation | `[ValidatableType]` + `builder.Services.AddValidation()` |
| App-wide cascading value | `builder.Services.AddCascadingValue(...)` |
| Auth state in components | `AddCascadingAuthenticationState()`, `<AuthorizeView>`, `[Authorize]` |
| JS module | `await JS.InvokeAsync<IJSObjectReference>("import", "./Components/X.razor.js")` |
| Grid | `<QuickGrid Items Pagination><PropertyColumn Sortable="true" /></QuickGrid><Paginator State />` |
| Long lists | `<Virtualize Items | ItemsProvider ItemSize>` |
| Scoped CSS | `Component.razor.css`, `::deep`, `{Assembly}.styles.css` |
| Error containment | `<ErrorBoundary><ChildContent/><ErrorContent Context="ex"/></ErrorBoundary>`, `Recover()` |
| bUnit | `BunitContext`, `Render<T>(p => p.Add(...))`, `Find`, `Click`, `MarkupMatches`, `WaitForAssertion`, `JSInterop.SetupModule`, `AddAuthorization`, `SetRendererInfo` |
| MVVM Toolkit | `ObservableObject`, `[ObservableProperty] public partial T X { get; set; }`, `[RelayCommand]`, `[NotifyPropertyChangedFor]`, `[NotifyCanExecuteChangedFor]`, `ObservableValidator`, `WeakReferenceMessenger` |
| Avalonia UI test | `[AvaloniaFact]`, `UseHeadless(...)`, `window.KeyTextInput(...)`, `Dispatcher.UIThread.RunJobs()` |

| Version | Blazor/UI milestones |
|---|---|
| .NET 8 | Blazor Web App, render modes, static SSR, streaming rendering, enhanced navigation/forms |
| .NET 9 | `RendererInfo`, `AssignedRenderMode`, constructor injection in components, WinForms dark mode (experimental), WPF Fluent theme |
| .NET 10 (LTS) | `[PersistentState]`, `NotFoundPage`/`NotFound()`, `ReconnectModal`, circuit pause/persist, nested validation (`AddValidation`), JS interop constructors/properties, `BlazorDisableThrowNavigationException`, passkeys, MAUI XAML source generator |
| .NET 11 | Automatic CSRF protection, serialized `RenderFragment` across boundaries, QuickGrid URL navigation in static SSR, client-side validation in static SSR, async validation, TempData/Session in static SSR, `DisplayName`, `EnvironmentView`, `CacheView`, `BasePath`, Virtualize variable heights, `Microsoft.AspNetCore.Components.Gateway` |

---

## 36. Official references

- [ASP.NET Core Blazor documentation](https://learn.microsoft.com/aspnet/core/blazor/)
- [Blazor render modes](https://learn.microsoft.com/aspnet/core/blazor/components/render-modes)
- [Prerender and persist state](https://learn.microsoft.com/aspnet/core/blazor/components/prerender)
- [Blazor forms and validation](https://learn.microsoft.com/aspnet/core/blazor/forms/)
- [Blazor JavaScript interop](https://learn.microsoft.com/aspnet/core/blazor/javascript-interoperability/)
- [Blazor state management](https://learn.microsoft.com/aspnet/core/blazor/state-management)
- [QuickGrid component](https://learn.microsoft.com/aspnet/core/blazor/components/quickgrid)
- [What's new in ASP.NET Core 11](https://learn.microsoft.com/aspnet/core/release-notes/aspnetcore-11)
- [What's new in ASP.NET Core 10](https://learn.microsoft.com/aspnet/core/release-notes/aspnetcore-10.0)
- [Prevent CSRF attacks in ASP.NET Core (automatic CSRF protection)](https://learn.microsoft.com/aspnet/core/security/anti-request-forgery)
- [bUnit documentation](https://bunit.dev/)
- [.NET MAUI documentation](https://learn.microsoft.com/dotnet/maui/)
- [What's new in .NET MAUI for .NET 10](https://learn.microsoft.com/dotnet/maui/whats-new/dotnet-10)
- [Blazor Hybrid](https://learn.microsoft.com/aspnet/core/blazor/hybrid/)
- [CommunityToolkit.Mvvm (MVVM Toolkit)](https://learn.microsoft.com/dotnet/communitytoolkit/mvvm/)
- [WPF documentation](https://learn.microsoft.com/dotnet/desktop/wpf/)
- [Windows Forms documentation](https://learn.microsoft.com/dotnet/desktop/winforms/)
- [Avalonia documentation](https://docs.avaloniaui.net/) and [headless testing](https://docs.avaloniaui.net/docs/concepts/headless/)
- [Uno Platform documentation](https://platform.uno/docs/)
