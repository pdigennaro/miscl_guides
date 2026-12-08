# Tooling, Build and Deployment: the dotnet CLI, MSBuild, NuGet and Publishing

This guide is about everything around your C# code: installing and selecting SDKs, the `dotnet` command-line interface, single-file apps, project files and MSBuild, NuGet packages and Central Package Management, analyzers, publishing (self-contained, single-file, trimmed, Native AOT), container images, CI, and the command-line diagnostics tools. If a build fails, a package resolves to the wrong version, a container is too big, or a production process eats memory, the answer is in one of these sections.

Versions are a snapshot as of December 2026: the baseline is the **.NET 11 SDK (11.0.100)** with the 11.0.0 runtime, and **.NET 10** (LTS) notes where production teams need them. **Every example with a `// file:` header was built and run** on Linux with that SDK (and Docker 29 for the container sections); the `console` blocks show real commands and their real output. Where output naturally changes from run to run (timings, hashes, paths), the guide says so. The C# language is covered in [guide 01](01-csharp-language.md), testing in [guide 05](05-testing.md), and performance work beyond publishing options in [guide 10](10-performance-and-low-level.md).

Coming from Java: think of the .NET SDK as JDK + Maven/Gradle + jlink/jpackage + Jib in one download, MSBuild as the build engine (closer to Ant with conventions than to Maven), and NuGet as Maven Central plus dependency resolution. Section [24](#24-coming-from-java-mavengradle-and-msbuildnuget) has a full mapping table.

## Table of Contents

1. [The pieces: SDK, runtime, shared frameworks and the host](#1-the-pieces-sdk-runtime-shared-frameworks-and-the-host)
2. [Installing .NET](#2-installing-net)
3. [Releases and support policy](#3-releases-and-support-policy)
4. [Choosing the SDK and runtime: global.json and roll-forward](#4-choosing-the-sdk-and-runtime-globaljson-and-roll-forward)
5. [A tour of the dotnet CLI](#5-a-tour-of-the-dotnet-cli)
6. [Templates: using and authoring](#6-templates-using-and-authoring)
7. [File-based apps in depth](#7-file-based-apps-in-depth)
8. [SDK-style project files](#8-sdk-style-project-files)
9. [MSBuild fundamentals](#9-msbuild-fundamentals)
10. [Directory.Build.props, custom targets and build diagnostics](#10-directorybuildprops-custom-targets-and-build-diagnostics)
11. [Solutions, project references and repository layout](#11-solutions-project-references-and-repository-layout)
12. [NuGet: sources, versions, restore and lock files](#12-nuget-sources-versions-restore-and-lock-files)
13. [Central Package Management and auditing](#13-central-package-management-and-auditing)
14. [Authoring and packing a library](#14-authoring-and-packing-a-library)
15. [.NET tools: local, global and dnx](#15-net-tools-local-global-and-dnx)
16. [Analyzers, code style and warnings](#16-analyzers-code-style-and-warnings)
17. [Publishing: deployment models](#17-publishing-deployment-models)
18. [Trimming, ReadyToRun and Native AOT](#18-trimming-readytorun-and-native-aot)
19. [Container images](#19-container-images)
20. [CI with GitHub Actions](#20-ci-with-github-actions)
21. [Diagnostics tools](#21-diagnostics-tools)
22. [Debugging](#22-debugging)
23. [Environment variables](#23-environment-variables)
24. [Coming from Java: Maven/Gradle and MSBuild/NuGet](#24-coming-from-java-mavengradle-and-msbuildnuget)
25. [Legacy you will still see](#25-legacy-you-will-still-see)
26. [Best practices](#26-best-practices)
27. [Common pitfalls](#27-common-pitfalls)
28. [Cheat sheet](#28-cheat-sheet)
29. [Official references](#29-official-references)

---

## 1. The pieces: SDK, runtime, shared frameworks and the host

| Piece | What it is | You need it to |
|---|---|---|
| **.NET runtime** (`Microsoft.NETCore.App`) | The CLR (JIT, garbage collector, type system) plus the base class library | Run console apps and services |
| **ASP.NET Core runtime** (`Microsoft.AspNetCore.App`) | An extra *shared framework* on top of the runtime | Run web apps |
| **Windows Desktop runtime** (`Microsoft.WindowsDesktop.App`) | WPF and WinForms (Windows only) | Run desktop apps |
| **.NET SDK** | Compilers (C#, F#, VB), MSBuild, NuGet, the CLI commands, templates — *and* the runtimes it needs | Build anything |
| **The host / muxer** (`dotnet` executable) | Finds the right SDK for `dotnet build`, or the right runtime for `dotnet app.dll` | Always |
| **apphost** (`./MyApp`, `MyApp.exe`) | A small native launcher generated next to your DLL; it finds a runtime and starts it | Optional convenience |

A **shared framework** is a set of assemblies installed once per machine (in `<dotnet root>/shared/<name>/<version>/`) and used by every framework-dependent app — like a JRE, but there can be many side-by-side versions. An app's `runtimeconfig.json` names the framework and minimum version it needs.

```console
$ dotnet --list-sdks | sed "s|$HOME|~|"
10.0.404 [~/.dotnet/sdk]
11.0.100 [~/.dotnet/sdk]
$ dotnet --list-runtimes | sed "s|$HOME|~|"
Microsoft.AspNetCore.App 10.0.15 [~/.dotnet/shared/Microsoft.AspNetCore.App]
Microsoft.AspNetCore.App 11.0.0 [~/.dotnet/shared/Microsoft.AspNetCore.App]
Microsoft.NETCore.App 10.0.15 [~/.dotnet/shared/Microsoft.NETCore.App]
Microsoft.NETCore.App 11.0.0 [~/.dotnet/shared/Microsoft.NETCore.App]
$ dotnet --version
11.0.100
```

`dotnet --info` prints all of this plus the OS, the RID and the install location. SDK versions have the form **`major.minor.Fnn`**: `11.0.100` is the first **feature band** (`1xx`) of the 11.0 SDK; `11.0.2xx`, `3xx`... are later bands released during the year with new tooling features (the runtime stays 11.0.x). Patch releases increase the last two digits (`11.0.101`, `11.0.102`). The runtime has a plain `major.minor.patch` version (`11.0.0`, `11.0.1`).

Where things live:

| | Linux (script install) | Windows | macOS |
|---|---|---|---|
| Install root | `~/.dotnet` (script) or `/usr/lib/dotnet`, `/usr/share/dotnet` (packages) | `C:\Program Files\dotnet` | `/usr/local/share/dotnet` |
| NuGet packages | `~/.nuget/packages` | `%USERPROFILE%\.nuget\packages` | `~/.nuget/packages` |
| Global tools | `~/.dotnet/tools` | `%USERPROFILE%\.dotnet\tools` | `~/.dotnet/tools` |

## 2. Installing .NET

| Method | Command | Notes |
|---|---|---|
| Windows installer / winget | `winget install Microsoft.DotNet.SDK.11` (also `.Runtime.11`, `.AspNetCore.11`, `.DesktopRuntime.11`; `.10` for .NET 10) | Visual Studio also installs an SDK |
| macOS installer | `.pkg` from dot.net | Homebrew (`brew install --cask dotnet-sdk`) is community-maintained |
| Linux distribution packages | `sudo apt install dotnet-sdk-10.0` (Ubuntu), `sudo dnf install dotnet-sdk-10.0` (Fedora/RHEL) | Built and patched by the distribution; see below |
| **dotnet-install script** | `curl -sSL https://dot.net/v1/dotnet-install.sh \| bash -s -- --channel 11.0` | Per-user, no root, any version; ideal for CI and for several versions side by side |
| Containers | `mcr.microsoft.com/dotnet/sdk:11.0` | Build inside Docker (section [19](#19-container-images)) |
| `dotnetup` | New user-level SDK/runtime manager listed on Microsoft's Windows and macOS install pages | Newer than this guide's tests; not covered further |

**Linux packages.** Since Ubuntu 24.04, Microsoft's own package repository no longer carries .NET for new Ubuntu releases; Canonical ships it. On Ubuntu 24.04 the built-in feed has .NET 8 and 10, and .NET 11 comes from the `ppa:dotnet/backports` PPA; Ubuntu 26.04 has .NET 10 built in and 11 in backports; Ubuntu 26.10 has 11 and 10 built in. **Use one feed only**: mixing Microsoft and distribution packages causes "The SDK could not be found" style mix-ups, because the two install into different folders.

The **dotnet-install script** options you will use:

```console
$ # skip-test
$ curl -sSL https://dot.net/v1/dotnet-install.sh -o dotnet-install.sh && chmod +x dotnet-install.sh
$ ./dotnet-install.sh --channel 11.0                     # latest 11.0 SDK
$ ./dotnet-install.sh --channel LTS                      # latest LTS SDK (the default)
$ ./dotnet-install.sh --version 10.0.404                 # an exact SDK
$ ./dotnet-install.sh --channel 11.0 --runtime aspnetcore  # runtime only: aspnetcore | dotnet | windowsdesktop
$ ./dotnet-install.sh --channel 12.0 --quality preview   # previews (daily | preview | GA)
$ ./dotnet-install.sh --install-dir /opt/dotnet --channel 11.0
$ export DOTNET_ROOT=$HOME/.dotnet PATH=$HOME/.dotnet:$HOME/.dotnet/tools:$PATH
```

Not run here, because the test machine's SDKs must not change. The script does not edit your shell profile: set `PATH` and **`DOTNET_ROOT`** yourself (apphosts and global tools use `DOTNET_ROOT` to find a runtime that is not in a default location).

Several SDKs install side by side in the same root; nothing is replaced. Remove old ones by deleting `sdk/<version>` and `shared/*/<version>` folders (script installs), with the package manager, or with the `dotnet-core-uninstall` tool on Windows/macOS.

**Keeping up to date**: `dotnet sdk check` compares what you have with the release feed and prints a status per SDK and runtime (`Up to date.`, `Patch 11.0.101 is available.`, or an end-of-support warning). Only the version column is shown here, because the status changes over time:

```console
$ dotnet sdk check | grep -E "^(10|11)\.0\.[0-9]+ " | sed 's/ .*//'
10.0.404
11.0.100
```

**Editors**: Visual Studio 2026 (Windows), Visual Studio Code with the **C# Dev Kit** extension (all platforms), and JetBrains **Rider** (all platforms) are the main choices; section [22](#22-debugging) compares their debuggers. Telemetry: the CLI sends anonymous usage data unless `DOTNET_CLI_TELEMETRY_OPTOUT=1` is set.

## 3. Releases and support policy

A new major version of .NET ships **every November**. Even-numbered releases are **LTS** (Long Term Support, 3 years); odd-numbered ones are **STS** (Standard Term Support). Since September 2025, STS releases are supported for **24 months** instead of 18, starting with .NET 9 — so an STS and the following LTS now reach end of support on the same day.

| Version | Type | Released | End of support | Status in December 2026 |
|---|---|---|---|---|
| .NET 8 | LTS | 2023-11-14 | 2026-11-10 | Out of support (last patch 8.0.34) |
| .NET 9 | STS | 2024-11-12 | 2026-11-10 | Out of support |
| **.NET 10** | **LTS** | 2025-11-11 | **2028-11-14** | Supported (10.0.15 at the time of writing) |
| **.NET 11** | STS | 2026-11-10 | **2028-11-14** | Supported (11.0.0) |
| .NET 12 | LTS | November 2027 (planned) | — | Previews during 2027 |

Rules of thumb:

- **Patches** ship on *Patch Tuesday* (the second Tuesday of the month) when there are fixes, often including security fixes. Only the latest patch of a supported version is supported: staying on `10.0.3` when `10.0.15` exists means running unsupported, possibly vulnerable code.
- Production services usually target the current LTS (**.NET 10**) and upgrade every two years; teams that like new features take every release (now that STS lasts 24 months, that is a smaller risk).
- An **SDK** builds for its own runtime version and all older ones: the .NET 11 SDK builds `net10.0` and `net8.0` projects. So you can use the newest SDK while targeting the LTS runtime.
- Out-of-support versions get no security fixes; NuGet audit and `dotnet sdk check` will tell you.

## 4. Choosing the SDK and runtime: global.json and roll-forward

### 4.1 Which SDK runs `dotnet build`?

By default the **newest installed SDK** (including previews) runs every command. A **`global.json`** in the current folder or any parent folder changes that:

```json
// file: gj/pinned/global.json
{
  "sdk": {
    "version": "10.0.400",
    "rollForward": "latestPatch"
  }
}
```

```console
$ cd gj/pinned
$ dotnet --version
10.0.404
```

`10.0.400` is not installed, but `latestPatch` allowed the highest installed patch of the same feature band (`4xx`): 10.0.404. The `rollForward` values:

| `rollForward` | Accepts (at or above `version`) |
|---|---|
| `patch` (**default** when `version` is set) | The exact version, else the latest patch in the same feature band |
| `feature` | Latest patch of the same band, else the next higher band of the same major.minor |
| `minor` | Like `feature`, then a higher minor version |
| `major` | Like `minor`, then a higher major version |
| `latestPatch` | The *highest* installed patch of the same band |
| `latestFeature` | The highest band and patch of the same major.minor |
| `latestMinor` | The highest minor, band and patch of the same major |
| `latestMajor` | The highest installed SDK of all (what you get without `global.json`) |
| `disable` | Exactly this version; nothing else |

Other `sdk` settings: `allowPrerelease` (default `true` on the command line), and since the .NET 10 SDK **`paths`** (folders to search for SDKs, e.g. a repository-local `.dotnet` folder: `"paths": [".dotnet", "$host$"]`) and **`errorMessage`** (your own text when no SDK matches). `global.json` can also pin NuGet-hosted MSBuild SDKs (`"msbuild-sdks": { "MSTest.Sdk": "4.5.3" }`) and choose the test runner (`"test": { "runner": "Microsoft.Testing.Platform" }`, see [guide 05](05-testing.md)).

When no SDK matches, every command fails before doing anything:

```json
// file: gj/strict/global.json
{
  "sdk": {
    "version": "9.0.100",
    "rollForward": "disable"
  }
}
```

```console
$ cd gj/strict
$ dotnet build 2>&1 | grep -E "Requested SDK|compatible .NET SDK"
      A compatible .NET SDK was not found.
Requested SDK version: 9.0.100
```

```json
// file: gj/custom/global.json
{
  "sdk": {
    "version": "12.0.100",
    "errorMessage": "This repository needs the .NET 12 SDK. Run ./build/install-sdk.sh (see docs/setup.md)."
  }
}
```

```console
$ cd gj/custom
$ dotnet build 2>&1 | grep "This repository"
      This repository needs the .NET 12 SDK. Run ./build/install-sdk.sh (see docs/setup.md).
```

Recommendation: commit a `global.json` with the SDK you test with and `"rollForward": "latestFeature"` (or `latestPatch` for strict teams). That gives every developer and CI the same compiler, analyzers and NuGet behavior, while still accepting security patches. Create one with `dotnet new globaljson --sdk-version 11.0.100 --roll-forward latestFeature`.

### 4.2 Which runtime runs the app?

Separately from the SDK, a framework-dependent app *rolls forward* to a runtime when it starts. The default policy is **`Minor`**: use the requested major.minor if installed (latest patch), else the next higher minor of the same major — **never a new major version**. So a `net10.0` app does not run on a machine that only has .NET 11, unless you allow it:

| Setting | Where |
|---|---|
| `<RollForward>LatestMajor</RollForward>` | Project file (written to `runtimeconfig.json`) |
| `DOTNET_ROLL_FORWARD=Major` | Environment variable |
| `dotnet --roll-forward Major app.dll` | Command line |

Values: `Disable`, `LatestPatch`, `Minor` (default), `LatestMinor`, `Major`, `LatestMajor`.

```xml
<!-- file: gj/rollfwd/Rollfwd.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
  </PropertyGroup>
</Project>
```

```csharp
// file: gj/rollfwd/Program.cs
System.Console.WriteLine($"Built for net10.0, running on {System.Environment.Version}");
```

```console
$ cd gj/rollfwd
$ dotnet build -v q -o out > /dev/null
$ dotnet out/Rollfwd.dll
Built for net10.0, running on 10.0.15
$ dotnet --roll-forward LatestMajor out/Rollfwd.dll
Built for net10.0, running on 11.0.0
$ DOTNET_ROLL_FORWARD=LatestMajor ./out/Rollfwd
Built for net10.0, running on 11.0.0
```

Allowing major roll-forward is useful for tools (a .NET tool built for .NET 8 can run on a machine with only .NET 11), but for services prefer retargeting and testing: a major version can contain breaking changes.


## 5. A tour of the dotnet CLI

`dotnet` is one executable with two jobs. Called with a path to a `.dll` (`dotnet app.dll`) it is the **muxer** that starts the runtime. Called with a command (`dotnet build`) it forwards to the **SDK**. Every command has `--help`, and `dotnet <command> --help` is usually faster than searching the web.

The commands you use every day:

| Command | What it does | Java equivalent |
|---|---|---|
| `dotnet new <template>` | Create a project, a file (`.gitignore`, `global.json`...) or a solution from a template | `mvn archetype:generate`, `gradle init` |
| `dotnet restore` | Download NuGet packages into the global packages folder and write `obj/project.assets.json` | `mvn dependency:resolve` |
| `dotnet build` | Restore (implicitly) and compile | `mvn compile`, `gradle classes` |
| `dotnet run` | Build and run a project or a single `.cs` file | `mvn exec:java`, `gradle run`, `java App.java` |
| `dotnet test` | Build and run tests | `mvn test`, `gradle test` |
| `dotnet publish` | Produce a deployable folder (optionally self-contained, single-file, AOT, or a container image) | `mvn package` + jlink/jpackage |
| `dotnet pack` | Produce a NuGet package (`.nupkg`) | `mvn package` (jar) |
| `dotnet package add/remove/list/search/update` | Manage `PackageReference`s | edit `<dependencies>` |
| `dotnet reference add/remove/list` | Manage `ProjectReference`s | `<dependency>` on a module |
| `dotnet sln` (alias `dotnet solution`) | Manage solution files | parent POM `<modules>` |
| `dotnet format` | Apply `.editorconfig` style and analyzer fixes | Spotless |
| `dotnet watch` | Rebuild / hot-reload on file changes | Spring Boot devtools |
| `dotnet tool` and `dnx` | Install or run .NET tools (CLI programs distributed as NuGet packages) | `mvn` plugins, `jbang` |
| `dotnet workload` | Install optional SDK components (MAUI, WASM tools, Android, iOS) | Android SDK manager |
| `dotnet dev-certs` | Create and trust the local HTTPS development certificate | `keytool` |
| `dotnet user-secrets` | Store development secrets outside the repository | (no standard) |
| `dotnet nuget` | Push packages, manage sources, `why` (dependency path) | `mvn deploy`, `dependency:tree` |
| `dotnet clean` | Delete build outputs of a project (or the file-based app cache) | `mvn clean` |
| `dotnet sdk check` | Show installed SDKs/runtimes and whether updates exist | — |

> **Noun-first commands.** Since .NET 10 the CLI prefers *noun verb* order: `dotnet package add`, `dotnet reference add`, `dotnet package list`. The old *verb noun* forms (`dotnet add package`, `dotnet add reference`, `dotnet list package`) still work, so you will see both in blog posts and scripts.

### 5.1 Creating a small solution

This builds the repository shape used throughout the guide: a library, a console app that uses it, and a test project. `--no-restore` skips the automatic restore after each template so the output stays short; the first build restores everything anyway.

```console
$ dotnet new sln -n Orders -o cli
The template "Solution File" was created successfully.
$ cd cli
$ dotnet new classlib -o src/Orders.Core --no-restore
The template "Class Library" was created successfully.
$ dotnet new console -o src/Orders.Cli --no-restore
The template "Console App" was created successfully.
$ dotnet new xunit -o tests/Orders.Core.Tests --no-restore
The template "xUnit Test Project" was created successfully.
$ dotnet sln add src/Orders.Core src/Orders.Cli tests/Orders.Core.Tests
Project `src/Orders.Core/Orders.Core.csproj` added to the solution.
Project `src/Orders.Cli/Orders.Cli.csproj` added to the solution.
Project `tests/Orders.Core.Tests/Orders.Core.Tests.csproj` added to the solution.
$ dotnet reference add src/Orders.Core --project src/Orders.Cli
Reference `..\Orders.Core\Orders.Core.csproj` added to the project.
$ dotnet reference add src/Orders.Core --project tests/Orders.Core.Tests
Reference `..\..\src\Orders.Core\Orders.Core.csproj` added to the project.
$ ls
Orders.slnx
src
tests
```

Two things to notice:

- `dotnet new sln` created **`Orders.slnx`**, the XML solution format, not the old `.sln` text format. Section [11](#11-solutions-project-references-and-repository-layout) explains both.
- The project reference paths use backslashes even on Linux. MSBuild normalizes them, so this is correct on every OS.

The solution file is small and readable:

```console
$ cat cli/Orders.slnx
<Solution>
  <Folder Name="/src/">
    <Project Path="src/Orders.Cli/Orders.Cli.csproj" />
    <Project Path="src/Orders.Core/Orders.Core.csproj" />
  </Folder>
  <Folder Name="/tests/">
    <Project Path="tests/Orders.Core.Tests/Orders.Core.Tests.csproj" />
  </Folder>
</Solution>
```

Now replace the template code with something real. The library:

```csharp
// file: cli/src/Orders.Core/Order.cs
namespace Orders;

public enum OrderStatus { New, Paid, Shipped, Cancelled }

public sealed record OrderItem(string Sku, int Quantity, decimal UnitPrice)
{
    public decimal Subtotal => Quantity * UnitPrice;
}

public sealed class Order(Guid id, IReadOnlyList<OrderItem> items)
{
    public Guid Id { get; } = id;
    public IReadOnlyList<OrderItem> Items { get; } = items;
    public OrderStatus Status { get; private set; } = OrderStatus.New;
    public decimal Total => Items.Sum(i => i.Subtotal);

    public void Pay()
    {
        if (Status != OrderStatus.New)
            throw new InvalidOperationException($"Cannot pay an order in status {Status}.");
        Status = OrderStatus.Paid;
    }
}
```

The console app reads its arguments (`SKU:QTY:PRICE` triples):

```csharp
// file: cli/src/Orders.Cli/Program.cs
using System.Globalization;
using Orders;

var items = args.Select(a => a.Split(':'))
                .Select(p => new OrderItem(p[0], int.Parse(p[1]), decimal.Parse(p[2], CultureInfo.InvariantCulture)))
                .ToList();
var order = new Order(Guid.NewGuid(), items);
order.Pay();
Console.WriteLine($"{items.Count} item(s), total {order.Total.ToString("0.00", CultureInfo.InvariantCulture)}, status {order.Status}");
```

And one test (testing itself is the subject of [guide 05](05-testing.md)):

```csharp
// file: cli/tests/Orders.Core.Tests/UnitTest1.cs
using Orders;

namespace Orders.Core.Tests;

public class OrderTests
{
    [Fact]
    public void Paying_twice_is_rejected()
    {
        var order = new Order(Guid.NewGuid(), [new OrderItem("A-1", 2, 5m)]);
        order.Pay();
        Assert.Throws<InvalidOperationException>(order.Pay);
    }
}
```

The class library template also created `Class1.cs`; delete it. Then build, run and test:

```console
$ cd cli
$ rm src/Orders.Core/Class1.cs
$ dotnet build -v q

Build succeeded.
    0 Warning(s)
    0 Error(s)

Time Elapsed <any>
```

`-v q` (quiet verbosity) hides the per-project lines. Without it you see one `Project -> path/to/Project.dll` line per project. Arguments after `--` go to your program, not to `dotnet run`:

```console
$ cd cli
$ dotnet run --project src/Orders.Cli -- A-1:2:9.99 B-7:1:20
2 item(s), total 39.98, status Paid
$ dotnet test 2>&1 | tail -1
Passed!  - Failed:     0, Passed:     1, Skipped:     0, Total:     1, Duration: <any> - Orders.Core.Tests.dll (net11.0)
```

Where did the output go? By default each project writes to its own `bin/<Configuration>/<TargetFramework>/` and intermediate files to `obj/`:

```console
$ cd cli
$ ls src/Orders.Cli/bin/Debug/net11.0/
Orders.Cli
Orders.Cli.deps.json
Orders.Cli.dll
Orders.Cli.pdb
Orders.Cli.runtimeconfig.dev.json
Orders.Cli.runtimeconfig.json
Orders.Core.dll
Orders.Core.pdb
```

| File | Purpose |
|---|---|
| `Orders.Cli` | The **apphost**: a small native launcher, so you can type `./Orders.Cli` instead of `dotnet Orders.Cli.dll` |
| `Orders.Cli.dll` | Your compiled code (IL, intermediate language: the .NET equivalent of bytecode) |
| `Orders.Cli.pdb` | Debug symbols (portable PDB format) for stack-trace line numbers and debuggers |
| `Orders.Cli.deps.json` | The dependency manifest: which assemblies come from which packages |
| `Orders.Cli.runtimeconfig.json` | Which shared framework (and version) the host must load |
| `Orders.Cli.runtimeconfig.dev.json` | Development-only probing paths (not copied by `publish`) |
| `Orders.Core.dll/.pdb` | The referenced project, copied next to the app |

The `runtimeconfig.json` is the file the host reads to choose a runtime:

```console
$ cat cli/src/Orders.Cli/bin/Debug/net11.0/Orders.Cli.runtimeconfig.json
{
  "runtimeOptions": {
    "tfm": "net11.0",
    "framework": {
      "name": "Microsoft.NETCore.App",
      "version": "11.0.0"
    },
    "configProperties": {
      "System.Runtime.Serialization.EnableUnsafeBinaryFormatterSerialization": false
    }
  }
}
```

### 5.2 Common options that work on most commands

| Option | Meaning |
|---|---|
| `-c Release` / `--configuration` | Build configuration. `Debug` is the default for `build`/`run`/`test`; `publish` and `pack` default to **`Release`** since .NET 8 |
| `-f net10.0` / `--framework` | Pick one target framework of a multi-targeted project |
| `-r linux-x64` / `--runtime` | Target a runtime identifier (RID) |
| `-o dir` / `--output` | Output directory (careful with solutions: see the pitfalls) |
| `-p:Name=Value` / `--property:Name=Value` | Set any MSBuild property (`/p:` also works) |
| `-v q\|m\|n\|d\|diag` | Verbosity |
| `-bl` | Write a binary log (`msbuild.binlog`) for troubleshooting (section [10](#10-directorybuildprops-custom-targets-and-build-diagnostics)) |
| `--no-restore`, `--no-build` | Skip the implicit steps (useful in CI after a separate restore/build step) |
| `--artifacts-path dir` | Put all outputs under one folder (see section [11](#11-solutions-project-references-and-repository-layout)) |
| `-tl:off` / `-tl:on` | Turn the *terminal logger* (the live, colored build display) off or on |

> **Terminal logger.** In an interactive terminal, `dotnet build` shows a compact live view. In CI logs, or when output is redirected, it falls back to the classic text logger. You can force the classic logger with `-tl:off` or `MSBUILDTERMINALLOGGER=off`. All outputs in this guide use the classic logger.

### 5.3 Managing packages and references from the CLI

```console
$ cd cli
$ dotnet package add Humanizer.Core --version 3.0.10 --project src/Orders.Cli 2>&1 | grep -E "PackageReference|error"
info : Adding PackageReference for package 'Humanizer.Core' into project '<any>/Orders.Cli.csproj'.
info : PackageReference for package 'Humanizer.Core' version '3.0.10' added to file '<any>/Orders.Cli.csproj'.
$ dotnet package list --project src/Orders.Cli
  Determining projects to restore...
  All projects are up-to-date for restore.
Project 'Orders.Cli' has the following package references
   [net11.0]:
   Top-level Package      Requested   Resolved
   > Humanizer.Core       3.0.10      3.0.10
$ dotnet reference list --project src/Orders.Cli
Project reference(s)
--------------------
../Orders.Core/Orders.Core.csproj
$ dotnet package remove Humanizer.Core --project src/Orders.Cli
info : Removing PackageReference for package 'Humanizer.Core' from project '<any>/Orders.Cli.csproj'.
```

`dotnet package add` without `--version` picks the latest stable version and writes it into the project file. Always commit the resulting version: there are no floating "latest" dependencies in a normal .NET build unless you write a wildcard range on purpose (section [12](#12-nuget-sources-versions-restore-and-lock-files)).

Finding a package and its versions without leaving the terminal:

```console
$ dotnet package search Humanizer.Core --exact-match | tail -4
| Humanizer.Core | 3.0.8   |        | N/A             |
| -------------- | ------- | ------ | --------------- |
| Humanizer.Core | 3.0.10  |        | N/A             |
| -------------- | ------- | ------ | --------------- |
```

### 5.4 `dotnet format`

`dotnet format` rewrites code so that it matches your `.editorconfig` (section [16](#16-analyzers-code-style-and-warnings)). It has three sub-commands: `whitespace` (indentation, spacing, newlines), `style` (code-style rules such as `var` preferences or file-scoped namespaces) and `analyzers` (fixes offered by third-party analyzers). Without a sub-command it runs all three.

```csharp
// file: fmt/messy.cs
#:property PublishAot=false
var   numbers=new[]{3,1,2};
foreach(var n in numbers.Order()){
Console.WriteLine( n );
}
```

`--verify-no-changes` is the CI mode: it changes nothing and fails if something *would* change.

```console
$ cd fmt
$ dotnet format whitespace messy.cs --verify-no-changes > report.txt 2>&1; echo "exit code $?"
exit code 2
$ head -3 report.txt | sed 's| \[.*||; s|^.*/fmt/||'
messy.cs(3,5): error WHITESPACE: Fix whitespace formatting. Delete 2 characters.
messy.cs(3,14): error WHITESPACE: Fix whitespace formatting. Insert '\s'.
messy.cs(3,15): error WHITESPACE: Fix whitespace formatting. Insert '\s'.
$ dotnet format whitespace messy.cs
$ cat messy.cs
// file: fmt/messy.cs
#:property PublishAot=false
var numbers = new[] { 3, 1, 2 };
foreach (var n in numbers.Order())
{
    Console.WriteLine(n);
}
```

Since .NET 11, `dotnet format` accepts a single `.cs` file-based app as shown here; for projects and solutions pass the `.csproj`/`.slnx` or run it in the folder.

### 5.5 `dotnet watch`

`dotnet watch` runs a command (by default `run`) and restarts or **hot-reloads** the app when files change. Hot reload applies many code edits (method bodies, new methods, new types, lambdas) to the running process without a restart; *rude edits* such as changing a method signature in some contexts force a restart, and `dotnet watch` asks (or restarts automatically with `--non-interactive`).

```console
$ # skip-test
$ dotnet watch                       # watch the project in the current folder (runs `dotnet run`)
$ dotnet watch test                  # re-run tests on every change
$ dotnet watch --non-interactive     # restart automatically on rude edits (good for containers)
$ dotnet watch run app.cs            # file-based apps work too
$ dotnet watch --list                # show which files are watched, then exit
```

These lines were not run by the test harness because `dotnet watch` waits for edits forever. `--list` is the exception; it prints the watched files and exits:

```console
$ cd cli/src/Orders.Cli
$ dotnet watch --list | sed 's|.*/cli/|cli/|' | sort
cli/src/Orders.Cli/Orders.Cli.csproj
cli/src/Orders.Cli/Program.cs
cli/src/Orders.Core/Order.cs
cli/src/Orders.Core/Orders.Core.csproj
```

Notice that the referenced library's sources are watched too.

### 5.6 Development certificates and user secrets

ASP.NET Core apps listen on HTTPS in development with a self-signed **development certificate**. `dotnet dev-certs https` creates it, `--trust` adds it to the OS/browser trust store (automatic on Windows and macOS; on Linux it covers OpenSSL-based clients and Chromium/Firefox profiles where possible), `--check` reports its state, `--clean` removes it.

```console
$ # skip-test
$ dotnet dev-certs https --check --trust
$ dotnet dev-certs https --trust
$ dotnet dev-certs https --clean
$ dotnet dev-certs https -ep ./certs/aspnetapp.pfx -p 'pa55w0rd!'   # export for a container
```

These were not run: they change the user's certificate store, which the test machine must not do.

**User secrets** keep development-only secrets (API keys, connection strings) out of the repository. They are stored as plain JSON in your user profile (`~/.microsoft/usersecrets/<id>/secrets.json` on Linux/macOS, `%APPDATA%\Microsoft\UserSecrets\<id>\secrets.json` on Windows) and loaded by the configuration system only when the environment is `Development` (see [guide 06](06-hosting-di-config-logging.md)). They are **not encrypted**: they protect against committing secrets, not against someone who can read your home directory.

```csharp
// file: secrets/secrets.cs
#:package Microsoft.Extensions.Configuration.UserSecrets@11.0.0
#:property PublishAot=false
using Microsoft.Extensions.Configuration;

var config = new ConfigurationBuilder()
    .AddUserSecrets(typeof(Program).Assembly)   // finds the UserSecretsId compiled into the assembly
    .Build();
Console.WriteLine($"Payments:ApiKey = {config["Payments:ApiKey"] ?? "(not set)"}");
```

A file-based app gets a `UserSecretsId` automatically (a hash of the file path). For a project, `dotnet user-secrets init` adds a `<UserSecretsId>` GUID to the `.csproj`.

```console
$ cd secrets
$ dotnet run secrets.cs
Payments:ApiKey = (not set)
$ dotnet user-secrets set "Payments:ApiKey" "test-key-123" --file secrets.cs
Successfully saved Payments:ApiKey to the secret store.
$ dotnet run secrets.cs
Payments:ApiKey = test-key-123
$ dotnet user-secrets list --file secrets.cs
Payments:ApiKey = test-key-123
$ dotnet user-secrets clear --file secrets.cs
```

### 5.7 Workloads

A **workload** is an optional, large SDK component that you install on demand: `maui`, `android`, `ios`, `wasm-tools` (WebAssembly AOT and relinking for Blazor), `wasi-experimental`, `aspire` (only in old Aspire versions; Aspire is now plain NuGet packages, see [guide 09](09-distributed-systems-and-aspire.md)).

```console
$ dotnet workload list

Workload version: 11.0.100-manifests.08e30c08

Installed Workload Id      Manifest Version      Installation Source
--------------------------------------------------------------------

Use `dotnet workload search` to find additional workloads to install.
```

```console
$ # skip-test
$ dotnet workload search                 # what can be installed
$ dotnet workload install wasm-tools     # needs admin rights if the SDK is in a system folder
$ dotnet workload restore                # install what the projects in this folder need
$ dotnet workload update
```

These were not run: installing a workload changes the shared SDK installation. Workloads are versioned with **workload sets** (one version number for all workloads of an SDK band); you can pin one in `global.json` with `"sdk": { "workloadVersion": "..." }`. Workloads are the reason CI images for MAUI are large; most server applications need none.

## 6. Templates: using and authoring

### 6.1 Using templates

`dotnet new list` shows installed templates, `dotnet new <short-name> --help` shows a template's options, and `dotnet new search <text>` searches NuGet.org for template packages.

```console
$ dotnet new list --tag Test
These templates matched your input: --tag='Test'

Template Name                   Short Name         Language    Tags
------------------------------  -----------------  ----------  ----------------------------------
MSTest Playwright Test Project  mstest-playwright  [C#]        Test/MSTest/Playwright/Desktop/Web
MSTest Test Class               mstest-class       [C#],F#,VB  Test/MSTest
MSTest Test Project             mstest             [C#],F#,VB  Test/MSTest/Desktop/Web
NUnit Playwright Test Project   nunit-playwright   [C#]        Test/NUnit/Playwright/Desktop/Web
NUnit Test Item                 nunit-test         [C#],F#,VB  Test/NUnit
NUnit Test Project              nunit              [C#],F#,VB  Test/NUnit/Desktop/Web
xUnit Test Project              xunit              [C#],F#,VB  Test/xUnit/Desktop/Web
$ dotnet new console --help | sed -n '/Template options/,$p'
Template options:
  -f, --framework <choice>     The target framework for the project.
                               Type: choice
                                 net11.0  Target net11.0
                                 net10.0  Target net10.0
                               Default: net11.0
  --langVersion <langVersion>  Sets the LangVersion property in the created
                               project file
                               Type: text
  --no-restore                 If specified, skips the automatic restore of the
                               project on create.
                               Type: bool
                               Default: false
  --use-program-main           Whether to generate an explicit Program class
                               and Main method instead of top-level statements.
                               Type: bool
                               Default: false
  --aot                        Whether to enable the project for publishing as
                               native AOT.
                               Type: bool
                               Default: false

To see help for other template languages (F#, VB), use --language option:
   dotnet new console -h --language F#
```

Useful item templates (single files, not projects): `gitignore`, `editorconfig`, `globaljson`, `nugetconfig`, `buildprops` (`Directory.Build.props`), `buildtargets`, `packagesprops` (`Directory.Packages.props`), `tool-manifest`, `sln`, `proto`, `razorcomponent`.

> **The built-in `xunit` template is still xUnit v2.** In the 11.0.100 SDK, `dotnet new xunit` references `xunit` 2.9.3, not xUnit v3. To start an xUnit v3 project, install the xUnit templates (`dotnet new install xunit.v3.templates`) and use `dotnet new xunit3`, or edit the package references by hand. [Guide 05](05-testing.md) shows a v3 project file.

Template packages are installed per user: `dotnet new install <PackageId>[::version]` (from NuGet), `dotnet new install <folder>` (from disk), `dotnet new uninstall <id-or-folder>`, `dotnet new update`.

### 6.2 Authoring a project template

A template is an ordinary, buildable project plus a `.template.config/template.json` file. The template engine copies the files and replaces text. There is no special template language for most cases:

- **`sourceName`**: every occurrence of this text in file names *and* file contents is replaced by the value of `-n/--name`. Name your sample project with a unique placeholder such as `Company.Orders.Module` and it becomes `Acme.Orders.Billing`.
- **`symbols`**: parameters (`-F`, `--IncludeSample`) that replace text (`replaces`) or control conditions.
- **Conditions in files**: `#if (Symbol)` ... `#endif` in C# files (processed by the template engine, not the compiler), `<!--#if (Symbol) -->` in XML.
- **`sources.modifiers`**: include or exclude whole files depending on a condition.

```json
// file: tpl/templates/orders-lib/.template.config/template.json
{
  "$schema": "http://json.schemastore.org/template",
  "author": "Orders Team",
  "classifications": ["Library", "Orders"],
  "identity": "Orders.Templates.Library",
  "name": "Orders library",
  "shortName": "orders-lib",
  "sourceName": "Company.Orders.Module",
  "preferNameDirectory": true,
  "tags": { "language": "C#", "type": "project" },
  "symbols": {
    "Framework": {
      "type": "parameter",
      "datatype": "choice",
      "choices": [ { "choice": "net11.0" }, { "choice": "net10.0" } ],
      "defaultValue": "net11.0",
      "replaces": "TARGET_FRAMEWORK"
    },
    "IncludeSample": {
      "type": "parameter",
      "datatype": "bool",
      "defaultValue": "true"
    }
  },
  "sources": [ { "modifiers": [ { "condition": "(!IncludeSample)", "exclude": [ "Sample.cs" ] } ] } ]
}
```

The `// file:` line above is only for this guide's test harness; the template engine accepts comments in `template.json`. The template content:

```xml
<!-- file: tpl/templates/orders-lib/Company.Orders.Module.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>TARGET_FRAMEWORK</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

```csharp
// file: tpl/templates/orders-lib/Sample.cs
namespace Company.Orders.Module;

public static class Sample
{
#if (IncludeSample)
    public static string Describe() => "Generated by the orders-lib template";
#endif
}
```

Installing a template changes your user-wide template list. While you develop a template, use a private **custom hive** (`--debug:custom-hive <dir>`) so that nothing global changes; pass the same option to every `dotnet new` call (use an absolute path when installing a template *package* from NuGet into a custom hive; a relative one failed with "Template package location ... is not supported" in our tests):

```console
$ cd tpl
$ dotnet new install ./templates/orders-lib --debug:custom-hive .hive | tail -3
--------------  ----------  --------  --------------
Orders library  orders-lib  [C#]      Library/Orders
$ dotnet new orders-lib -n Acme.Orders.Billing -F net10.0 --debug:custom-hive .hive
The template "Orders library" was created successfully.
$ grep TargetFramework Acme.Orders.Billing/Acme.Orders.Billing.csproj
    <TargetFramework>net10.0</TargetFramework>
$ grep -v "file:" Acme.Orders.Billing/Sample.cs
namespace Acme.Orders.Billing;

public static class Sample
{
    public static string Describe() => "Generated by the orders-lib template";
}
$ dotnet new orders-lib -n Acme.Orders.Minimal --IncludeSample false --debug:custom-hive .hive
The template "Orders library" was created successfully.
$ ls Acme.Orders.Minimal
Acme.Orders.Minimal.csproj
$ dotnet new orders-lib --help --debug:custom-hive .hive | sed -n '/Template options/,$p'
Template options:
  -F, --Framework <choice>  Type: choice
                              net11.0
                              net10.0
                            Default: net11.0
  -I, --IncludeSample       Type: bool
                            Default: true
```

The file name, the `TargetFramework`, and the namespace all changed; the `#if` lines disappeared. The `-F` short option was generated from the symbol name.

To ship templates, put one or more template folders in a NuGet package with `<PackageType>Template</PackageType>` and pack it like any other package (section [14](#14-authoring-and-packing-a-library)):

```xml
<!-- file: tpl/Orders.Templates.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <PackageId>Orders.Templates</PackageId>
    <Version>1.0.0</Version>
    <PackageType>Template</PackageType>
    <Description>Project templates for the Orders team</Description>
    <Authors>Orders Team</Authors>
    <TargetFramework>net11.0</TargetFramework>
    <IncludeContentInPack>true</IncludeContentInPack>
    <IncludeBuildOutput>false</IncludeBuildOutput>
    <ContentTargetFolders>content</ContentTargetFolders>
    <NoDefaultExcludes>true</NoDefaultExcludes>
    <EnableDefaultItems>false</EnableDefaultItems>
    <NoWarn>$(NoWarn);NU5128</NoWarn>
  </PropertyGroup>
  <ItemGroup>
    <Content Include="templates/**/*" Exclude="templates/**/bin/**;templates/**/obj/**" />
  </ItemGroup>
</Project>
```

```console
$ cd tpl
$ dotnet pack -o nupkgs -v q
$ unzip -l nupkgs/Orders.Templates.1.0.0.nupkg | grep content/ | awk '{print $4}'
content/templates/orders-lib/.template.config/template.json
content/templates/orders-lib/Company.Orders.Module.csproj
content/templates/orders-lib/Sample.cs
```

`NoDefaultExcludes` keeps the `.template.config` folder (dot-folders are excluded by default); `NU5128` is a warning about the package having no `lib/` folder, which is expected for a template package. Install it with `dotnet new install Orders.Templates` once it is on a feed, or `dotnet new install ./nupkgs/Orders.Templates.1.0.0.nupkg`.


## 7. File-based apps in depth

A **file-based app** is a C# program in a single `.cs` file, run with `dotnet run app.cs` or just `dotnet app.cs`, with no `.csproj`. It arrived in .NET 10 and grew in .NET 11. It is the .NET answer to `java App.java` (JEP 330) and to scripting languages: perfect for utilities, demos, CI scripts and experiments, and the default for small examples in this series.

### 7.1 Running a file

```csharp
// file: fba/hello.cs
Console.WriteLine($"Hello from {System.Runtime.InteropServices.RuntimeInformation.FrameworkDescription}");
Console.WriteLine($"Arguments: [{string.Join(", ", args)}]");
```

```console
$ cd fba
$ dotnet run hello.cs
Hello from .NET 11.0.0
Arguments: []
$ dotnet hello.cs -- one two
Hello from .NET 11.0.0
Arguments: [one, two]
$ dotnet run hello.cs --verbosity quiet -- --verbosity loud
Hello from .NET 11.0.0
Arguments: [--verbosity, loud]
```

The rules are the same as for projects: options *before* `--` belong to `dotnet run`, everything *after* `--` goes to your program. `dotnet hello.cs` is a shortcut for `dotnet run hello.cs`.

You can even pipe code in with `-` (useful in shell scripts that generate code):

```console
$ echo 'Console.WriteLine(6 * 7);' | dotnet run -
42
```

### 7.2 Shebang: making a script executable

On Linux and macOS a file-based app can be an executable script. The first line is a *shebang*; `-S` lets `env` pass two arguments, and the `--` stops `dotnet` from interpreting your script's own options:

```csharp
// file: fba/wc.cs
#!/usr/bin/env -S dotnet --
// Count lines, words and characters of stdin, like `wc`.
var text = Console.In.ReadToEnd();
var words = text.Split((char[]?)null, StringSplitOptions.RemoveEmptyEntries).Length;
Console.WriteLine($"{text.Count(c => c == '\n')} {words} {text.Length}");
```

The kernel only honors `#!` on the **very first line** (and the file must use LF line endings and no byte-order mark). Every example in this guide starts with a `// file:` comment for the test harness, so the first command below deletes that line:

```console
$ cd fba
$ sed -i 1d wc.cs
$ chmod +x wc.cs
$ printf 'one two\nthree\n' | ./wc.cs
2 3 14
```

Without `-S` support in `env` (very old systems), use `#!/usr/bin/env dotnet`; then `dotnet` may grab arguments such as `--help` that were meant for your script.

### 7.3 Directives

Lines that start with `#:` at the top of the file are **directives**. The C# compiler ignores them; the SDK reads them to build a *virtual project file*. They must come before any C# code (comments and blank lines are fine).

| Directive | Meaning | Project-file equivalent |
|---|---|---|
| `#:package Name@1.2.3` | NuGet package reference (`@*` = latest; the version may be omitted with Central Package Management) | `<PackageReference Include="Name" Version="1.2.3" />` |
| `#:sdk Microsoft.NET.Sdk.Web` | Project SDK (default `Microsoft.NET.Sdk`); `Name@version` for SDKs from NuGet such as `Aspire.AppHost.Sdk@13.0.2` | `<Project Sdk="...">` |
| `#:property Name=Value` | MSBuild property; .NET 11 allows quoted values with spaces: `#:property AssemblyTitle="My tool"` | `<PropertyGroup><Name>Value</Name></PropertyGroup>` |
| `#:project ../Lib/Lib.csproj` | Reference a normal project (a file or a directory containing one project) | `<ProjectReference Include="..." />` |
| `#:ref ./lib.cs` (.NET 11) | Reference *another file-based app* as a separately compiled library | `<ProjectReference>` to a virtual project |
| `#:include helpers.cs` (.NET 11, SDK 10.0.300+) | Add files to *this* compilation; globs (`shared/**/*.cs`) and MSBuild properties allowed | `<Compile Include="..." />` etc. |
| `#:exclude path` (.NET 11) | Remove files that an `#:include` glob or an SDK default picked up | `<Compile Remove="..." />` |
| `#!...` | Shebang line (must be the very first line) | — |

`#:include` maps files to MSBuild item types by extension: `.cs` → `Compile`, `.resx` → `EmbeddedResource`, `.json` → `None`, `.razor` → `Content`, `.dll` → `Reference` (a precompiled assembly). Since .NET 11, `#:package`, `#:project` and `#:ref` also accept MSBuild item metadata as trailing `Name=Value` pairs, for example `#:package Serilog@4.4.2 PrivateAssets=all` or `Aliases=...` for `extern alias`.

An example with a package and a property:

```csharp
// file: fba/humanize.cs
#:package Humanizer.Core@3.0.10
#:property InvariantGlobalization=true
using Humanizer;

Console.WriteLine(TimeSpan.FromMinutes(135).Humanize(precision: 2));
Console.WriteLine("OrderPlacedEvent".Humanize());
Console.WriteLine(3.ToWords());
```

```console
$ cd fba
$ dotnet run humanize.cs
2 hours, 15 minutes
Order placed event
three
```

#### `#:include` and `#:ref`: growing beyond one file

`#:include` compiles more source files *into the same assembly*. Included `.cs` files can declare types and methods but not top-level statements (only the entry file has those). `#:ref` instead builds another file-based app as a **separate library** and references it; that file must declare `#:property OutputType=Library` if it has no entry point.

```csharp
// file: multi/lib/pricing.cs
#:property OutputType=Library
namespace Pricing;

public static class Tax
{
    public static decimal Add(decimal net, decimal rate) => Math.Round(net * (1 + rate), 2);
}
```

```csharp
// file: multi/helpers/format.cs
static class Fmt
{
    public static string Money(decimal value) => value.ToString("0.00", System.Globalization.CultureInfo.InvariantCulture) + " EUR";
}
```

```csharp
// file: multi/app.cs
#:include helpers/*.cs
#:ref lib/pricing.cs
Console.WriteLine(Fmt.Money(Pricing.Tax.Add(100m, 0.22m)));
```

```console
$ cd multi
$ dotnet run app.cs 2>&1 | sed 's|^.*/multi/||'
app.cs(2,1): warning CA2266: File-based program entry point should start with '#!' (https://learn.microsoft.com/dotnet/fundamentals/code-analysis/quality-rules/ca2266)
122.00 EUR
```

The build succeeded and printed the result, but with **CA2266**: since .NET 10, the code-analysis rule CA2266 asks the *entry point* of a multi-file file-based app to start with a shebang (`#!`), so that a reader (and tools) can tell which of several `.cs` files is the program and which are helpers. Add the line and the warning disappears:

```csharp
// file: multi/app.cs
#!/usr/bin/env dotnet
#:include helpers/*.cs
#:ref lib/pricing.cs
Console.WriteLine(Fmt.Money(Pricing.Tax.Add(100m, 0.22m)));
```

The `// file:` comment that this guide's test harness puts on line 1 pushes the `#!` to line 2. Watch what the compiler says:

```console
$ cd multi
$ dotnet run app.cs 2>&1 | sed 's|^.*/multi/||'
app.cs(2,1): error CS9378: '#!' must be the first characters on the first line of the file

The build failed. Fix the build errors and run again.
```

A shebang anywhere but on the first line is a compile error (CS9378), not just ignored. Remove the harness line and it works, with no warning:

```console
$ cd multi
$ sed -i 1d app.cs
$ dotnet run app.cs
122.00 EUR
```

#### `#:project`: using a normal library

```xml
<!-- file: withproj/Orders.Domain/Orders.Domain.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

```csharp
// file: withproj/Orders.Domain/Money.cs
namespace Orders.Domain;

public readonly record struct Money(decimal Amount, string Currency)
{
    public static Money operator +(Money a, Money b) =>
        a.Currency == b.Currency ? new(a.Amount + b.Amount, a.Currency)
                                 : throw new InvalidOperationException("Currency mismatch");
    public override string ToString() => $"{Amount:0.00} {Currency}";
}
```

```csharp
// file: withproj/scripts/sum.cs
#:project ../Orders.Domain
using Orders.Domain;

var total = new Money(10.50m, "EUR") + new Money(4.25m, "EUR");
Console.WriteLine(total);
```

```console
$ cd withproj/scripts
$ dotnet run sum.cs
14.75 EUR
```

`dotnet reference add --file sum.cs ../Orders.Domain` and `dotnet package add Name --file app.cs` edit the directives for you (.NET 11).

### 7.4 How a file-based app is built

There is no magic compiler mode: the SDK generates an in-memory project file from the directives, then runs a normal MSBuild build. The virtual project is roughly:

```xml
<Project Sdk="Microsoft.NET.Sdk">            <!-- or the #:sdk value -->
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework> <!-- the SDK's own version -->
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <PublishAot>true</PublishAot>
    <PackAsTool>true</PackAsTool>
    <!-- plus UserSecretsId, the #:property values, items from #:package/#:project/#:include... -->
  </PropertyGroup>
</Project>
```

You can ask MSBuild for any evaluated property of a file-based app with `-getProperty` (section [10](#10-directorybuildprops-custom-targets-and-build-diagnostics)):

```console
$ cd fba
$ dotnet build hello.cs -getProperty:TargetFramework -getProperty:OutputType -getProperty:PublishAot -getProperty:PackAsTool -getProperty:Nullable -getProperty:EnableTrimAnalyzer
{
  "Properties": {
    "TargetFramework": "net11.0",
    "OutputType": "Exe",
    "PublishAot": "true",
    "PackAsTool": "true",
    "Nullable": "enable",
    "EnableTrimAnalyzer": "true"
  }
}
```

**Where do outputs go?** Not next to the file. Build outputs go to a per-user cache: on Linux and macOS `~/.local/share/dotnet/runfile/<name>-<hash>/` (the documentation calls it "the temp directory"; on Windows it is under `%TEMP%\dotnet\runfile`). The hash comes from the full path of the file, so two `app.cs` files in different folders never collide.

```csharp
// file: fba/where.cs
Console.WriteLine(AppContext.BaseDirectory.Replace(Environment.GetFolderPath(Environment.SpecialFolder.UserProfile), "~"));
```

```console
$ cd fba
$ dotnet run where.cs
~/.local/share/dotnet/runfile/where-<any>/bin/debug/
```

**Caching.** The first `dotnet run app.cs` performs a full restore and build (a second or two). Later runs check a cache key (file contents, directives, SDK version, implicit build files) and, if nothing changed, start the existing binary directly — in .NET 11 this check is done by a natively compiled fast path in the CLI, so an unchanged script starts in well under 100 ms. Things to know:

- Changing a `Directory.Build.props` *above* the file may not invalidate the cache. Use `dotnet clean app.cs` or `dotnet run app.cs --no-cache`.
- Running the same app many times **in parallel** can fail because the instances race to rebuild. Build once with `dotnet build app.cs`, then start instances with `dotnet run app.cs --no-build`.
- `dotnet clean file-based-apps` removes cache folders unused for 30 days (`--days N` to change).
- If a build is killed halfway (Ctrl+C at the wrong moment, a crashed terminal), the cache folder can be left with a half-written file, and every later build of that script fails with an odd error (while writing this guide: `DefineStaticWebAssets task failed unexpectedly ... The input does not contain any JSON tokens` for a web script). `dotnet clean app.cs` did not repair it; deleting the folder `~/.local/share/dotnet/runfile/<app>-<hash>` did. The path is printed by `dotnet build app.cs`.

```console
$ cd fba
$ dotnet clean file-based-apps --days 365 | head -1
Scanning for folders to remove in: <any>/dotnet/runfile
```

**Implicit build files apply.** A file-based app is a project, so `Directory.Build.props`, `Directory.Build.targets`, `Directory.Packages.props`, `nuget.config` and `global.json` in the same or a parent folder affect it. Keep scripts in their own folder, outside the directory tree of your `.csproj` projects, or give the scripts folder its own `Directory.Build.props`.

```xml
<!-- file: scripts-with-props/Directory.Build.props -->
<Project>
  <PropertyGroup>
    <!-- Applies to every file-based app (and project) in this folder and below -->
    <PublishAot>false</PublishAot>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>
</Project>
```

```csharp
// file: scripts-with-props/check.cs
int unused = 42;
Console.WriteLine("compiled");
```

```console
$ cd scripts-with-props
$ dotnet run check.cs 2>&1 | sed 's|^.*/scripts-with-props/||'
check.cs(2,5): error CS0219: The variable 'unused' is assigned but its value is never used

The build failed. Fix the build errors and run again.
```

The warning became an error because of a file the script never mentions. This is the most common "why does my script not build?" surprise.

### 7.5 The `PublishAot=true` default and its consequences

File-based apps set **`PublishAot=true`** by default, so that `dotnet publish app.cs` produces a small, fast native executable (section [18](#18-trimming-readytorun-and-native-aot)). This has effects even when you only `dotnet run`:

1. **AOT and trim analyzers are on.** Code that uses reflection in ways AOT cannot handle produces warnings (`IL2026`, `IL3050`, `IL3000`) on every first build.
2. **Reflection-based JSON is switched off.** With `PublishAot=true`, the SDK sets `JsonSerializerIsReflectionEnabledByDefault=false` *also for normal JIT runs*, so the behavior in development matches the published binary. `JsonSerializer.Serialize(obj)` without a source-generated context throws.

```csharp
// file: fba/json-reflection.cs
using System.Text.Json;

try
{
    Console.WriteLine(JsonSerializer.Serialize(new Order("A-1", 2)));
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"{ex.GetType().Name}: {ex.Message}");
}

record Order(string Sku, int Quantity);
```

```console
$ cd fba
$ dotnet run json-reflection.cs 2>&1 | sed 's|^.*/fba/||'
json-reflection.cs(6,23): warning IL2026: Using member 'System.Text.Json.JsonSerializer.Serialize<TValue>(TValue, JsonSerializerOptions)' which has 'RequiresUnreferencedCodeAttribute' can break functionality when trimming application code. JSON serialization and deserialization might require types that cannot be statically analyzed. Use the overload that takes a JsonTypeInfo or JsonSerializerContext, or make sure all of the required types are preserved.
json-reflection.cs(6,23): warning IL3050: Using member 'System.Text.Json.JsonSerializer.Serialize<TValue>(TValue, JsonSerializerOptions)' which has 'RequiresDynamicCodeAttribute' can break functionality when AOT compiling. JSON serialization and deserialization might require types that cannot be statically analyzed and might need runtime code generation. Use System.Text.Json source generation for native AOT applications.
InvalidOperationException: Reflection-based serialization has been disabled for this application. Either use the source generator APIs or explicitly configure the 'JsonSerializerOptions.TypeInfoResolver' property.
```

The two warnings told you in advance; the exception is the result. There are two fixes.

**Fix 1: use the System.Text.Json source generator** (AOT-friendly, the recommended fix for anything you will publish). A `JsonSerializerContext` generates serialization code at compile time:

```csharp
// file: fba/json-sourcegen.cs
using System.Text.Json;
using System.Text.Json.Serialization;

Console.WriteLine(JsonSerializer.Serialize(new Order("A-1", 2), AppJson.Default.Order));

record Order(string Sku, int Quantity);

[JsonSerializable(typeof(Order))]
partial class AppJson : JsonSerializerContext;
```

```console
$ cd fba
$ dotnet run json-sourcegen.cs
{"Sku":"A-1","Quantity":2}
```

**Fix 2: turn AOT off** for scripts where you do not care about publishing natively:

```csharp
// file: fba/json-jit.cs
#:property PublishAot=false
using System.Text.Json;

Console.WriteLine(JsonSerializer.Serialize(new Order("A-1", 2)));

record Order(string Sku, int Quantity);
```

```console
$ cd fba
$ dotnet run json-jit.cs
{"Sku":"A-1","Quantity":2}
```

The same trap is worse in web APIs, because the exception happens at request time and the client sees a bare **HTTP 500**. A minimal API that returns an anonymous type cannot be source-generated (anonymous types have no name to put in `[JsonSerializable]`):

```csharp
// file: fba/api.cs
#:sdk Microsoft.NET.Sdk.Web
var app = WebApplication.Create(args);
app.MapGet("/orders/{id:int}", (int id) => new { Id = id, Status = "New" });
app.Run("http://127.0.0.1:50410");
```

```console
$ cd fba
$ dotnet run api.cs > api.log 2>&1 &
$ curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:50410/orders/7
500
$ sleep 2
$ grep -m1 -o "NotSupportedException: JsonTypeInfo metadata for type '[^']*'" api.log
NotSupportedException: JsonTypeInfo metadata for type '<>f__AnonymousType0`2[System.Int32,System.String]'
```

With `#:property PublishAot=false` the same file returns `{"id":7,"status":"New"}`. For an AOT-ready API, return named records and register a `JsonSerializerContext` with `builder.Services.ConfigureHttpJsonOptions(o => o.SerializerOptions.TypeInfoResolverChain.Insert(0, AppJson.Default))` ([guide 07](07-aspnet-core.md), [guide 10](10-performance-and-low-level.md)).

Other things that break or warn under `PublishAot=true`: `Assembly.Location` (always empty; use `AppContext.BaseDirectory`), `Type.GetType("Name")` with computed strings, `Activator.CreateInstance(Type)` on types the trimmer cannot see, `System.Linq.Expressions` compilation (interpreted, slower), runtime code generation (`Reflection.Emit`), and libraries that rely on them (older ORMs, AutoMapper-style mappers, some serializers). Rule of thumb: **for scripts add `#:property PublishAot=false` the first time you see an IL warning, unless you actually plan to publish natively.**

### 7.6 Publishing, packing and launch profiles

`dotnet publish app.cs` makes a native executable (because of the AOT default) in `./artifacts/<app>/` next to the file:

```console
$ cd fba
$ dotnet publish wc.cs -v q
$ ls artifacts/wc
wc
wc.dbg
$ printf 'a b c\n' | ./artifacts/wc/wc
1 3 6
```

The `.dbg` file holds the native debug symbols; you do not deploy it. `dotnet pack app.cs` creates a **.NET tool** package (because `PackAsTool=true` by default), which others can install with `dotnet tool install` or run with `dnx` (section [15](#15-net-tools-local-global-and-dnx)):

```console
$ cd fba
$ dotnet pack wc.cs -v q
$ ls artifacts/wc/*.nupkg
artifacts/wc/wc.1.0.0.nupkg
```

**Launch profiles.** A project keeps launch profiles in `Properties/launchSettings.json`. A file-based app uses a flat file named `<app>.run.json` next to it:

```json
// file: fba/profiled.run.json
{
  "profiles": {
    "dev": {
      "commandName": "Project",
      "environmentVariables": { "ORDERS_MODE": "development" }
    },
    "prod": {
      "commandName": "Project",
      "environmentVariables": { "ORDERS_MODE": "production" }
    }
  }
}
```

```csharp
// file: fba/profiled.cs
Console.WriteLine($"ORDERS_MODE={Environment.GetEnvironmentVariable("ORDERS_MODE") ?? "(unset)"}");
```

```console
$ cd fba
$ dotnet run profiled.cs
Using launch settings from <any>/fba/profiled.run.json...
ORDERS_MODE=development
$ dotnet run profiled.cs --launch-profile prod
Using launch settings from <any>/fba/profiled.run.json...
ORDERS_MODE=production
$ dotnet run profiled.cs --no-launch-profile
ORDERS_MODE=(unset)
```

Without `--launch-profile`, the first profile is used (or the one named in `DOTNET_LAUNCH_PROFILE`).

### 7.7 Converting to a project

When a script grows up, `dotnet project convert` turns it into a normal project: it creates a folder named after the app, copies the `.cs` file without the directives, and writes a `.csproj` that contains the same settings. The original file stays unless you pass `--delete-source`.

```csharp
// file: convert/report.cs
#:package Humanizer.Core@3.0.10
#:property LangVersion=preview
using Humanizer;
Console.WriteLine("monthly_sales_report".Humanize(LetterCasing.Title));
```

```console
$ cd convert
$ dotnet project convert report.cs
$ find report -type f | sort
report/report.cs
report/report.csproj
$ cat report/report.csproj | sed 's/^\xEF\xBB\xBF//'
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <PublishAot>true</PublishAot>
    <PackAsTool>true</PackAsTool>
    <UserSecretsId>report-<any></UserSecretsId>
    <LangVersion>preview</LangVersion>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Humanizer.Core" Version="3.0.10" />
  </ItemGroup>

</Project>
$ head -3 report/report.cs
// file: convert/report.cs
using Humanizer;
Console.WriteLine("monthly_sales_report".Humanize(LetterCasing.Title));
$ dotnet run --project report
Monthly Sales Report
```

Note what the converted project contains: the defaults that were implicit in the file-based app (`PublishAot`, `PackAsTool`, a generated `UserSecretsId`) become explicit. Delete the ones you do not want — in a normal service you almost certainly want neither `PackAsTool` nor, unless you planned for it, `PublishAot`. `--dry-run` shows what would happen without writing; `-o dir` picks the output folder.

### 7.8 When to use a file-based app

| Use a file-based app for | Use a project for |
|---|---|
| Scripts, CI helpers, one-off tools, demos, bug reproductions | Anything with several source files you edit together |
| Teaching and documentation examples | Libraries that other projects reference often |
| Small tools you publish as a native executable or a .NET tool | Services with configuration files, tests, Docker builds |
| A quick API spike (`#:sdk Microsoft.NET.Sdk.Web`) | Code that needs IDE features across many files (the IDE support for file-based apps works, but projects are richer) |


## 8. SDK-style project files

A `.csproj` is an **MSBuild** file. Modern projects are *SDK-style*: the `Sdk` attribute imports hundreds of lines of defaults, so the file only says what is different. Compare with a Maven POM: there is no `<build>` section, no plugin list, no source-folder configuration. **Every `.cs` file under the project folder is compiled** (except `bin/` and `obj/`); you do not list files.

```xml
<!-- file: proj/Orders.Pricing/Orders.Pricing.csproj -->
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFrameworks>net11.0;net10.0</TargetFrameworks>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <LangVersion>latest</LangVersion>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <RootNamespace>Orders.Pricing</RootNamespace>
    <Version>1.2.0</Version>
  </PropertyGroup>

</Project>
```

### 8.1 The SDKs

| `Sdk` | Use for | Adds |
|---|---|---|
| `Microsoft.NET.Sdk` | Libraries, console apps, workers, tests | The basics |
| `Microsoft.NET.Sdk.Web` | ASP.NET Core apps | Reference to `Microsoft.AspNetCore.App`, web implicit usings, `appsettings*.json` and `wwwroot/**` as content, static web assets |
| `Microsoft.NET.Sdk.Worker` | Background services | Hosting implicit usings |
| `Microsoft.NET.Sdk.Razor` | Razor class libraries | Razor compilation |
| `Microsoft.NET.Sdk.BlazorWebAssembly` | Blazor WebAssembly apps | WASM build ([guide 11](11-ui-blazor-maui-desktop.md)) |
| `MSTest.Sdk/4.5.3`, `Aspire.AppHost.Sdk/13.0.2` | MSTest projects, Aspire app hosts | *NuGet-hosted SDKs* resolved by name and version (pin versions in `global.json` `msbuild-sdks`) |

### 8.2 Target frameworks and multi-targeting

The **target framework moniker** (TFM) says which API surface you compile against: `net11.0`, `net10.0`, `netstandard2.0` (old cross-platform library contract, still used by libraries that must also run on .NET Framework), `net48` (.NET Framework 4.8), `net11.0-windows` (Windows-only APIs such as WPF), `net11.0-android`, `net11.0-ios`.

`<TargetFramework>` (singular) builds once; `<TargetFrameworks>` (plural, semicolon-separated) builds once per framework. The SDK defines preprocessor symbols such as `NET11_0`, `NET11_0_OR_GREATER`, `NET10_0_OR_GREATER`, `NETSTANDARD2_0` so that code can differ per target:

```csharp
// file: proj/Orders.Pricing/PriceCalculator.cs
namespace Orders.Pricing;

public static class PriceCalculator
{
    public static decimal Total(IEnumerable<decimal> prices) => prices.Sum();

    public static string BuiltFor =>
#if NET11_0_OR_GREATER
        ".NET 11 build";
#elif NET10_0_OR_GREATER
        ".NET 10 build";
#else
        "older build";
#endif
}
```

```xml
<!-- file: proj/Orders.Pricing.Demo/Orders.Pricing.Demo.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFrameworks>net11.0;net10.0</TargetFrameworks>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="../Orders.Pricing/Orders.Pricing.csproj" />
  </ItemGroup>
</Project>
```

```csharp
// file: proj/Orders.Pricing.Demo/Program.cs
using Orders.Pricing;
Console.WriteLine($"{PriceCalculator.BuiltFor} running on {Environment.Version}, total {PriceCalculator.Total([1.5m, 2.25m])}");
```

```console
$ cd proj/Orders.Pricing.Demo
$ dotnet build -v q 2>&1 | grep -E "Warn|Err"
    0 Warning(s)
    0 Error(s)
$ dotnet run -f net11.0
.NET 11 build running on 11.0.0, total 3.75
$ dotnet run -f net10.0
.NET 10 build running on 10.0.15, total 3.75
$ ls ../Orders.Pricing/bin/Debug/
net10.0
net11.0
```

`dotnet run` needs `-f` when several frameworks are targeted. The `net10.0` build ran on the 10.0 runtime because a `net10.0` app rolls forward only to newer *patches* of 10.0 by default (section [4](#4-choosing-the-sdk-and-runtime-globaljson-and-roll-forward)).

When to multi-target: libraries that must support users on an older LTS (`net10.0;net11.0`, or `netstandard2.0` for .NET Framework consumers). Applications almost never multi-target; pick one framework.

### 8.3 Important properties

| Property | Typical value | What it does |
|---|---|---|
| `OutputType` | `Exe`, `Library` (default), `WinExe` | Kind of output |
| `TargetFramework(s)` | `net11.0` | See above |
| `Nullable` | `enable` | Nullable reference types: warnings when `null` can flow where it should not ([guide 01](01-csharp-language.md)). `warnings` / `annotations` are partial modes for migration |
| `ImplicitUsings` | `enable` | Generates `global using` directives for common namespaces |
| `LangVersion` | (default by TFM), `latest`, `preview`, `14` | C# version. The default is the version that ships with the TFM (C# 15 for `net11.0`, C# 14 for `net10.0`); `preview` unlocks preview features |
| `TreatWarningsAsErrors` | `true` | Every warning fails the build. Combine with `WarningsNotAsErrors` for exceptions |
| `WarningsAsErrors` / `NoWarn` | `CS8600;CS8602` / `CS1591` | Promote / silence specific warnings |
| `InvariantGlobalization` | `true` | Run without ICU culture data: only the invariant culture exists; smaller containers (see below) |
| `RootNamespace`, `AssemblyName` | | Default namespace for new files; output file name |
| `Version`, `VersionPrefix`, `VersionSuffix` | `1.2.0`, `1.2.0`, `beta.1` | Assembly and package version (`Version` = `VersionPrefix-VersionSuffix`) |
| `GenerateDocumentationFile` | `true` | Produce the XML doc file (and warn CS1591 on missing docs for public APIs) |
| `Deterministic` | `true` (default) | Same inputs → byte-identical output |
| `IsPackable` | `false` | Exclude from `dotnet pack` (test projects set this) |
| `UseArtifactsOutput` | `true` | Put all output under `artifacts/` (section [11](#11-solutions-project-references-and-repository-layout)) |
| `ServerGarbageCollector`, `ConcurrentGarbageCollection`, `TieredPGO` | | Runtime settings written to `runtimeconfig.json` ([guide 10](10-performance-and-low-level.md)) |
| `PublishAot`, `PublishTrimmed`, `PublishSingleFile`, `SelfContained`, `RuntimeIdentifier` | | Publishing (sections [17](#17-publishing-deployment-models)–[18](#18-trimming-readytorun-and-native-aot)) |
| `IsAotCompatible`, `IsTrimmable` | `true` | For libraries: enable AOT/trim analyzers and mark the assembly as safe |

#### Implicit usings: where do `System.Linq` and friends come from?

`ImplicitUsings=enable` generates a file in `obj/` with `global using` directives. You can look at it:

```console
$ cd proj/Orders.Pricing
$ cat obj/Debug/net11.0/Orders.Pricing.GlobalUsings.g.cs
// <auto-generated/>
global using System;
global using System.Collections.Generic;
global using System.IO;
global using System.Linq;
global using System.Net.Http;
global using System.Net.Http.Json;
global using System.Threading;
global using System.Threading.Tasks;
```

Add or remove namespaces in the project file:

```xml
<ItemGroup>
  <Using Include="System.Text.Json" />                 <!-- global using System.Text.Json; -->
  <Using Include="Orders.Pricing" Static="true" />      <!-- global using static ... -->
  <Using Include="System.Net.Http" Alias="Http" />      <!-- global using Http = System.Net.Http; -->
  <Using Remove="System.Threading" />
</ItemGroup>
```

The web SDK adds more (`Microsoft.AspNetCore.Builder`, `Microsoft.Extensions.DependencyInjection`, `Microsoft.Extensions.Logging` and others).

#### `TreatWarningsAsErrors` in practice

```csharp
// file: proj/warn/warn.cs
#:property PublishAot=false
#:property TreatWarningsAsErrors=true
#:property WarningsNotAsErrors=CS0168
string? name = args.Length > 0 ? args[0] : null;
Console.WriteLine(name.Length);   // CS8602: dereference of a possibly null reference
try { } catch (Exception ex) { }  // CS0168: variable declared but never used
```

```console
$ cd proj/warn
$ dotnet build warn.cs 2>&1 | grep -oE "(warning|error) CS[0-9]+: [^[]*" | sort -u
error CS8602: Dereference of a possibly null reference.
warning CS0168: The variable 'ex' is declared but never used
```

The nullable warning became an error; CS0168 stayed a warning because of `WarningsNotAsErrors`. A good policy for new code: `TreatWarningsAsErrors=true` in CI (or everywhere), `Nullable=enable` from day one, and explicit, commented `NoWarn` entries for the few rules you disagree with.

#### `InvariantGlobalization`

By default .NET uses the **ICU** library for culture data (date and number formats, string comparison, casing). With `InvariantGlobalization=true` the app does not load ICU at all: smaller container images (chiseled images without ICU, section [19](#19-container-images)), but every culture behaves like the invariant culture.

```csharp
// file: proj/glob/glob.cs
#:property PublishAot=false
using System.Globalization;
var de = CultureInfo.GetCultureInfo("de-DE");
Console.WriteLine($"{1234.5m.ToString("N2", de)} | {new DateTime(2026, 12, 8).ToString("D", de)} | {"straße".ToUpper(de)}");
```

```console
$ cd proj/glob
$ dotnet run glob.cs
1.234,50 | Dienstag, 8. Dezember 2026 | STRAßE
$ DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1 dotnet run glob.cs 2>&1 | head -2
Unhandled exception. System.Globalization.CultureNotFoundException: Only the invariant culture is supported in globalization-invariant mode. See https://aka.ms/GlobalizationInvariantMode for more information. (Parameter 'name')
de-de is an invalid culture identifier.
```

In invariant mode, asking for a specific culture **throws** `CultureNotFoundException` (the `PredefinedCulturesOnly` setting defaults to `true` in this mode). Code that only uses `CultureInfo.InvariantCulture` — typical for a JSON API — is unaffected; code that formats dates or numbers for people in their own language breaks at runtime, not at build time. Search for `CultureInfo.GetCultureInfo`, `new CultureInfo(` and `CurrentCulture` before you switch it on. The environment variable `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT` overrides the project setting.

### 8.4 Items: what gets compiled and copied

Items are lists of files (or other things) with metadata. The SDK fills default items with globs:

| Item type | Default content | Meaning |
|---|---|---|
| `Compile` | `**/*.cs` | C# source files |
| `EmbeddedResource` | `**/*.resx` | Compiled into the assembly |
| `None` | Everything else not excluded | Shown in the IDE; not copied unless asked |
| `Content` | `wwwroot/**`, `appsettings*.json` (web SDK) | Copied to output/publish |
| `PackageReference`, `ProjectReference`, `Reference` | — | Dependencies |

Copy a data file to the output folder (a classic need):

```xml
<ItemGroup>
  <None Update="data/prices.csv" CopyToOutputDirectory="PreserveNewest" />
  <Compile Remove="Legacy/**" />                       <!-- exclude a folder from compilation -->
  <EmbeddedResource Include="templates/*.html" />      <!-- embed files as resources -->
</ItemGroup>
```

Use `Update` for files already included by a default glob, `Include` for new files, `Remove` to exclude. Writing `Include` for a `.cs` file that the default glob already includes gives the error *NETSDK1022: Duplicate 'Compile' items were included*.


## 9. MSBuild fundamentals

**MSBuild** is the build engine behind `dotnet build`. It is closer to Ant than to Maven: an XML language with four building blocks.

| Concept | Syntax | Read with | Java analogy |
|---|---|---|---|
| **Property**: a named string | `<PropertyGroup><Name>value</Name></PropertyGroup>` | `$(Name)` | Maven `<properties>`, Gradle `ext` |
| **Item**: a list of values (often files) with metadata | `<ItemGroup><Compile Include="*.cs" /></ItemGroup>` | `@(Compile)`, `%(Compile.Filename)` | Gradle `FileCollection` |
| **Target**: a named group of tasks with dependencies | `<Target Name="X" DependsOnTargets="Y" BeforeTargets="Z">` | `-t:X` | Maven phase/goal, Gradle task |
| **Task**: a unit of work implemented in .NET | `<Message>`, `<Exec>`, `<Copy>`, `<WriteLinesToFile>`, `<Csc>` | — | Ant task, Gradle action |

Two phases matter. **Evaluation** reads all the XML (including imported `.props`/`.targets`) top to bottom and computes every property and item — properties first, then items. **Execution** runs the requested targets and their dependencies. A property set *inside a target* only exists from that moment on.

### 9.1 A tour in one file

You can run MSBuild on any XML project file; no SDK is needed for this demo:

```xml
<!-- file: msb/tour.proj -->
<Project>

  <PropertyGroup>
    <Configuration Condition="'$(Configuration)' == ''">Debug</Configuration>
    <Greeting>Hello</Greeting>
    <Greeting>$(Greeting), MSBuild</Greeting>           <!-- later definitions win; can refer to the old value -->
    <IsRelease>false</IsRelease>
    <IsRelease Condition="'$(Configuration)' == 'Release'">true</IsRelease>
    <Upper>$(Greeting.ToUpperInvariant())</Upper>        <!-- property functions call .NET methods -->
    <OutDirFull>$([System.IO.Path]::Combine('out', '$(Configuration)'))</OutDirFull>
  </PropertyGroup>

  <ItemGroup>
    <Sku Include="A-1;B-7;C-3" Price="10" />
    <Sku Update="B-7" Price="25" />                     <!-- change metadata of an existing item -->
    <Sku Remove="C-3" />
    <SourceFile Include="src/**/*.txt" Exclude="src/**/skip*.txt" />
  </ItemGroup>

  <Target Name="Show" DependsOnTargets="Prepare">
    <Message Importance="high" Text="Greeting:      $(Greeting)" />
    <Message Importance="high" Text="Upper:         $(Upper)" />
    <Message Importance="high" Text="Configuration: $(Configuration) (release: $(IsRelease)), out: $(OutDirFull)" />
    <Message Importance="high" Text="Skus:          @(Sku)" />
    <Message Importance="high" Text="Sku list:      @(Sku->'%(Identity)=%(Price)', ', ')" />
    <Message Importance="high" Text="Each sku:      %(Sku.Identity) costs %(Sku.Price)" />
    <Message Importance="high" Text="Files:         @(SourceFile->'%(Filename)%(Extension)')" />
    <Message Importance="high" Text="Computed in Prepare: $(StampedAt)" />
  </Target>

  <Target Name="Prepare">
    <PropertyGroup>
      <StampedAt>step-1</StampedAt>                    <!-- property created during execution -->
    </PropertyGroup>
    <Message Importance="high" Text="(Prepare ran first)" />
  </Target>

  <Target Name="Fail" Condition="'$(IsRelease)' == 'true'">
    <Error Text="Refusing to run in Release" />
  </Target>

</Project>
```

```console
$ cd msb
$ mkdir -p src/a && touch src/one.txt src/a/two.txt src/a/skip-me.txt
$ dotnet msbuild tour.proj -t:Show -nologo -v:m
  (Prepare ran first)
  Greeting:      Hello, MSBuild
  Upper:         HELLO, MSBUILD
  Configuration: Debug (release: false), out: out/Debug
  Skus:          A-1;B-7
  Sku list:      A-1=10, B-7=25
  Each sku:      A-1 costs 10
  Each sku:      B-7 costs 25
  Files:         <any>
  Computed in Prepare: step-1
$ dotnet msbuild tour.proj -t:Show -p:Configuration=Release -nologo -v:m | grep Configuration
  Configuration: Release (release: true), out: out/Release
$ dotnet msbuild tour.proj -t:Fail -p:Configuration=Release -nologo -v:m
<any>/msb/tour.proj(40,5): error : Refusing to run in Release
```

What this shows:

- `$(Prop)` expands a property, `@(Item)` expands an item list (joined with `;`), `@(Item->'transform', 'separator')` maps each item, and `%(Item.Metadata)` **batches**: the task runs once per distinct metadata value (here, once per SKU).
- Conditions are string comparisons: `'$(X)' == 'value'`. Always quote both sides.
- Command-line properties (`-p:Configuration=Release`) are **global properties**: they override anything the project file sets. That is why the `Condition="'$(Configuration)' == ''"` pattern exists — to set a default only when nobody passed a value.
- Well-known item metadata comes for free: `%(Filename)`, `%(Extension)`, `%(FullPath)`, `%(RecursiveDir)`, `%(Identity)`.

### 9.2 Property functions

`$([Class]::Method(args))` calls a limited set of safe .NET static methods; `$(Prop.Method())` calls string instance methods; `$([MSBuild]::...)` gives helpers:

| Expression | Result |
|---|---|
| `$([MSBuild]::IsOSPlatform('Linux'))` | `true` on Linux |
| `$([MSBuild]::VersionGreaterThanOrEquals('$(NETCoreSdkVersion)', '11.0'))` | Version comparison |
| `$([MSBuild]::ValueOrDefault('$(MY_ENV)', 'fallback'))` | Environment variables are properties too |
| `$([MSBuild]::NormalizeDirectory('$(MSBuildThisFileDirectory)', 'build'))` | Path with trailing slash |
| `$([MSBuild]::GetDirectoryNameOfFileAbove('$(MSBuildProjectDirectory)', 'global.json'))` | Find a file in a parent folder |
| `$([System.DateTime]::UtcNow.ToString('yyyy'))` | Current year (breaks deterministic builds; use carefully) |
| `$(TargetFramework.StartsWith('net11'))` | String instance method |

Reserved properties are always available: `$(MSBuildProjectDirectory)`, `$(MSBuildProjectName)`, `$(MSBuildThisFileDirectory)` (the folder of the *file being evaluated*, which matters inside imported `.props`), `$(MSBuildStartupDirectory)`.

### 9.3 Asking MSBuild what it computed

Since .NET 8 you can query evaluated properties, items and target results without writing a target:

```console
$ cd proj/Orders.Pricing
$ dotnet msbuild -getProperty:TargetFrameworks -getProperty:Version -getProperty:LangVersion
{
  "Properties": {
    "TargetFrameworks": "net11.0;net10.0",
    "Version": "1.2.0",
    "LangVersion": "latest"
  }
}
$ dotnet msbuild -getProperty:MaxSupportedLangVersion -getProperty:EffectiveAnalysisLevel -p:TargetFramework=net10.0
{
  "Properties": {
    "MaxSupportedLangVersion": "14.0",
    "EffectiveAnalysisLevel": "10.0"
  }
}
$ dotnet msbuild -getProperty:MaxSupportedLangVersion -p:TargetFramework=net11.0
15.0
$ dotnet msbuild -getItem:Compile -p:TargetFramework=net11.0 | grep -E '"(Identity|DefiningProjectName)"'
        "Identity": "PriceCalculator.cs",
        "DefiningProjectName": "Microsoft.NET.Sdk.DefaultItems",
```

Two lessons hide in this output. First, a multi-targeted project is evaluated in two stages: an *outer* build that only knows `TargetFrameworks`, and one *inner* build per framework. Framework-specific values (the C# version, the analysis level) exist only in the inner builds, so pass `-p:TargetFramework=...` to see them. `LangVersion=latest` means "the newest the compiler for this target supports": C# 14 for `net10.0`, C# 15 for `net11.0`. Second, `DefiningProjectName` tells you that the `Compile` item came from the SDK's `DefaultItems.props` glob, not from your project file.

With a single `-getProperty` the output is the bare value; with several (or with `-getItem`) it is JSON (easy to use with `jq` in scripts). `-getTargetResult:Build` runs a target and prints what it returned. `dotnet build -getProperty:X` evaluates after building, useful for properties set by targets.

`dotnet msbuild -preprocess:full.xml` (`-pp`) writes the entire project with every import inlined — thousands of lines, but the definitive answer to "where is this property set?".


## 10. Directory.Build.props, custom targets and build diagnostics

### 10.1 Shared settings for a whole repository

MSBuild automatically imports two files if it finds them in the project folder or **any parent folder** (it stops at the first one found going up):

- **`Directory.Build.props`** is imported *early*, before your project file's content. Put default **properties** here (target framework, nullable, warnings, company name, analyzers).
- **`Directory.Build.targets`** is imported *late*, after the project file and the SDK targets. Put **targets** and settings that must see the project's final values here (for example "if this is a test project, then...").

This is the .NET equivalent of a Maven parent POM or a Gradle convention plugin, without any explicit `<parent>` reference. Here is a small repository:

```xml
<!-- file: repo/Directory.Build.props -->
<Project>
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <Company>Orders Inc.</Company>
    <Authors>Orders Team</Authors>
    <!-- One place for the version of every project in the repo -->
    <VersionPrefix>2.4.0</VersionPrefix>
    <!-- Is this a test project? Decided by naming convention. -->
    <IsTestProject Condition="$(MSBuildProjectName.EndsWith('.Tests'))">true</IsTestProject>
  </PropertyGroup>
</Project>
```

```xml
<!-- file: repo/Directory.Build.targets -->
<Project>
  <!-- Test projects are never packed. -->
  <PropertyGroup Condition="'$(IsTestProject)' == 'true'">
    <IsPackable>false</IsPackable>
  </PropertyGroup>

  <!-- A custom target: generate a C# file with build information before compiling. -->
  <Target Name="GenerateBuildInfo" BeforeTargets="CoreCompile" Condition="'$(OutputType)' == 'Exe'">
    <PropertyGroup>
      <_BuildInfoFile>$(IntermediateOutputPath)BuildInfo.g.cs</_BuildInfoFile>
      <_BuildInfoText>
internal static class BuildInfo
{
    public const string Version = "$(Version)"%3B
    public const string Configuration = "$(Configuration)"%3B
    public const string TargetFramework = "$(TargetFramework)"%3B
}
      </_BuildInfoText>
    </PropertyGroup>
    <WriteLinesToFile File="$(_BuildInfoFile)" Lines="$(_BuildInfoText)" Overwrite="true" WriteOnlyWhenDifferent="true" />
    <ItemGroup>
      <Compile Include="$(_BuildInfoFile)" />
      <FileWrites Include="$(_BuildInfoFile)" />   <!-- so that `dotnet clean` deletes it -->
    </ItemGroup>
  </Target>
</Project>
```

The projects become tiny:

```xml
<!-- file: repo/src/Orders.App/Orders.App.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
  </PropertyGroup>
</Project>
```

```csharp
// file: repo/src/Orders.App/Program.cs
Console.WriteLine($"Orders.App {BuildInfo.Version} ({BuildInfo.Configuration}, {BuildInfo.TargetFramework})");
```

```xml
<!-- file: repo/tests/Orders.App.Tests/Orders.App.Tests.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
</Project>
```

```console
$ cd repo/src/Orders.App
$ dotnet run
Orders.App 2.4.0 (Debug, net11.0)
$ dotnet run -c Release -p:VersionSuffix=rc.1
Orders.App 2.4.0-rc.1 (Release, net11.0)
$ cd ../../tests/Orders.App.Tests
$ dotnet msbuild -getProperty:IsTestProject -getProperty:IsPackable -getProperty:Company -getProperty:TargetFramework
{
  "Properties": {
    "IsTestProject": "true",
    "IsPackable": "false",
    "Company": "Orders Inc.",
    "TargetFramework": "net11.0"
  }
}
```

Notes on the target:

- `BeforeTargets="CoreCompile"` hooks into the SDK's pipeline (Maven: binding a plugin to a phase). Other common hooks: `BeforeTargets="Build"`, `AfterTargets="Publish"`, `AfterTargets="Pack"`.
- `%3B` is an escaped `;`. A semicolon inside a property would otherwise split the text into separate lines/items.
- `WriteOnlyWhenDifferent` keeps incremental builds fast: if the file did not change, the compiler is not re-run.
- Names starting with `_` are a convention for "private" properties and targets.
- For a real build stamp you would use the commit hash, which the SDK already puts into the assembly's informational version when Source Link is active (section [14](#14-authoring-and-packing-a-library)).

**Nested `Directory.Build.props`.** Only the *nearest* file is imported automatically. If `tests/Directory.Build.props` exists, the root one is ignored for tests unless the nested file imports it explicitly:

```xml
<!-- file: repo/tests/Directory.Build.props -->
<Project>
  <Import Project="$([MSBuild]::GetPathOfFileAbove('Directory.Build.props', '$(MSBuildThisFileDirectory)../'))" />
  <PropertyGroup>
    <NoWarn>$(NoWarn);CA1707</NoWarn>   <!-- allow underscores in test method names -->
  </PropertyGroup>
</Project>
```

```console
$ cd repo/tests/Orders.App.Tests
$ dotnet msbuild -getProperty:Company -getProperty:NoWarn
{
  "Properties": {
    "Company": "Orders Inc.",
    "NoWarn": ";CA1707"
  }
}
```

Without the `<Import>`, `Company` would be empty here. Other well-known automatically imported files: `Directory.Packages.props` (section [13](#13-central-package-management-and-auditing)), `Directory.Solution.props/targets` (for solution-level builds) and `$(MSBuildProjectName).csproj.user` (per-user IDE settings, never commit).

### 10.2 Incremental targets: `Inputs` and `Outputs`

A target with `Inputs` and `Outputs` is skipped when every output is newer than every input — the same idea as `make` or Gradle's up-to-date checks:

```xml
<!-- file: msb/incremental.proj -->
<Project>
  <ItemGroup>
    <Template Include="templates/*.txt" />
  </ItemGroup>
  <Target Name="Render" Inputs="@(Template)" Outputs="@(Template->'out/%(Filename).html')">
    <MakeDir Directories="out" />
    <Copy SourceFiles="@(Template)" DestinationFiles="@(Template->'out/%(Filename).html')" />
    <Message Importance="high" Text="Rendered @(Template->Count()) template(s)" />
  </Target>
</Project>
```

```console
$ cd msb
$ mkdir -p templates && echo hi > templates/a.txt && echo yo > templates/b.txt
$ dotnet msbuild incremental.proj -t:Render -nologo -v:m
  Rendered 2 template(s)
$ dotnet msbuild incremental.proj -t:Render -nologo -v:n | grep -E "Skipping|Rendered"
       Skipping target "Render" because all output files are up-to-date with respect to the input files.
$ touch templates/a.txt
$ dotnet msbuild incremental.proj -t:Render -nologo -v:m
  Rendered 1 template(s)
```

The third run shows **partial incrementality**: MSBuild matched inputs to outputs one-to-one (thanks to the transform) and re-ran the target only for the changed file.

### 10.3 Running tools and failing the build

```xml
<!-- file: msb/tools.proj -->
<Project>
  <Target Name="CheckTools">
    <Exec Command="git --version" ConsoleToMSBuild="true" StandardOutputImportance="low">
      <Output TaskParameter="ConsoleOutput" PropertyName="GitVersion" />
      <Output TaskParameter="ExitCode" PropertyName="GitExit" />
    </Exec>
    <Message Importance="high" Text="git found: $(GitVersion.StartsWith('git version'))" />
    <Warning Text="Building on a non-Linux machine" Condition="!$([MSBuild]::IsOSPlatform('Linux'))" />
    <Error Code="ORD001" Text="Set ORDERS_ENV before building" Condition="'$(ORDERS_ENV)' == ''" />
    <Message Importance="high" Text="ORDERS_ENV = $(ORDERS_ENV)" />
  </Target>
</Project>
```

```console
$ cd msb
$ dotnet msbuild tools.proj -t:CheckTools -nologo -v:m 2>&1 | sed 's|^.*/msb/||'
  git found: True
tools.proj(10,5): error ORD001: Set ORDERS_ENV before building
$ ORDERS_ENV=dev dotnet msbuild tools.proj -t:CheckTools -nologo -v:m
  git found: True
  ORDERS_ENV = dev
```

Environment variables appear as properties (`$(ORDERS_ENV)`). `Exec` fails the build when the command's exit code is not zero (unless `ContinueOnError="true"` or `IgnoreExitCode="true"`).

### 10.4 Binary logs: the build debugger

When a build does something you do not understand, do not raise verbosity to `diag` and scroll; record a **binary log**. `-bl` writes `msbuild.binlog` with every property, item, target, task, input and output, and how long each took. Open it with the **MSBuild Structured Log Viewer** (Windows/macOS/Linux app, or the web version at `live.msbuildlog.com`), where you can search "where was `TreatWarningsAsErrors` set?" and see the exact file and line.

```console
$ cd repo/src/Orders.App
$ dotnet build -bl -v q > /dev/null
$ ls *.binlog
msbuild.binlog
$ dotnet msbuild msbuild.binlog -v:diag -nologo | grep -m1 "Target \"GenerateBuildInfo"
<any>Target "GenerateBuildInfo: (TargetId:<any>)" in file "<any>/repo/Directory.Build.targets" from project "<any>/Orders.App.csproj" (target "CoreCompile" depends on it):
```

`dotnet msbuild file.binlog` *replays* the log through a normal console logger at any verbosity, which is handy on a CI machine without a GUI. Binary logs contain environment variables and command lines, so **treat them as secrets** before attaching them to a public issue. `-bl:name.binlog` chooses the name; `-bl:{}` adds a unique timestamp (useful when a script builds several times).

Other troubleshooting switches:

| Switch | Use |
|---|---|
| `-v:d` / `-v:diag` | Detailed / diagnostic console log |
| `-pp:out.xml` | Preprocess: all imports inlined into one file |
| `-getProperty`, `-getItem`, `-getTargetResult` | Query values (section [9.3](#93-asking-msbuild-what-it-computed)) |
| `-tl:off` | Classic logger (when the live terminal UI hides something) |
| `-m:1` | Build one project at a time (find race conditions between projects) |
| `-restore:false` / `--no-restore` | Isolate restore problems from build problems |
| `dotnet build-server shutdown` | Stop MSBuild node, Roslyn and Razor servers that keep running in the background (fixes "file is locked" and stale-task-DLL problems) |


## 11. Solutions, project references and repository layout

### 11.1 Solution files: `.sln`, `.slnx`, `.slnf`

A **solution** groups projects so that IDEs open them together and `dotnet build`/`dotnet test` can process them in one command. It does *not* define dependencies — project references do (unlike a Maven aggregator POM, which also orders the build; MSBuild computes the order from the references).

| Format | Since | Notes |
|---|---|---|
| `.sln` | Always | Text format with GUIDs and configuration matrices; hard to merge |
| `.slnx` | VS 17.13 / SDK 9.0.200; **default for `dotnet new sln` since .NET 10** | Small XML, merge-friendly, supported by Visual Studio, Rider, VS Code C# Dev Kit and the CLI |
| `.slnf` | — | *Solution filter*: a JSON subset of a solution's projects, for huge repos (`dotnet new slnf` in .NET 11) |

Converting an old solution:

```console
$ mkdir legacy && cd legacy && dotnet new sln -n Legacy --format sln && dotnet new classlib -o Lib --no-restore > /dev/null && dotnet sln Legacy.sln add Lib > /dev/null
The template "Solution File" was created successfully.
$ cd legacy
$ dotnet sln Legacy.sln migrate
.slnx file <any>/legacy/Legacy.slnx generated.
$ cat Legacy.slnx
<Solution>
  <Configurations>
    <Platform Name="Any CPU" />
    <Platform Name="x64" />
    <Platform Name="x86" />
  </Configurations>
  <Project Path="Lib/Lib.csproj" />
</Solution>
$ dotnet sln Legacy.slnx list
Project(s)
----------
Lib/Lib.csproj
```

After migrating, delete the `.sln` (keeping both invites them to drift apart). If a folder contains exactly one project or solution file, commands use it automatically; with two, you must name one.

### 11.2 Project references

`dotnet reference add` writes a `<ProjectReference>`. References are **transitive**: if `Api → Core → Domain`, then `Api` can use `Domain` types too (and the build copies all three DLLs). That is convenient and also how layering rules erode; to forbid using a transitive project directly, set `<DisableTransitiveProjectReferences>true</DisableTransitiveProjectReferences>` in the consuming project, or use architecture tests ([guide 12](12-architecture-and-design.md)).

Useful `ProjectReference` metadata:

```xml
<ItemGroup>
  <!-- Build-order dependency only: e.g. a code generator project; no assembly reference -->
  <ProjectReference Include="..\Tools\Gen.csproj" ReferenceOutputAssembly="false" />
  <!-- Roslyn analyzer or source generator in the same repo -->
  <ProjectReference Include="..\Orders.Generators\Orders.Generators.csproj"
                    OutputItemType="Analyzer" ReferenceOutputAssembly="false" />
  <!-- Do not flow this reference to projects that reference me (also for packing) -->
  <ProjectReference Include="..\Internal\Internal.csproj" PrivateAssets="all" />
</ItemGroup>
```

`InternalsVisibleTo` lets a test project see `internal` members (similar to Java package-private access from tests in the same package):

```xml
<ItemGroup>
  <InternalsVisibleTo Include="Orders.Core.Tests" />
</ItemGroup>
```

### 11.3 A typical repository layout

```text
orders/
├── .editorconfig                 code style for every project (section 16)
├── .gitignore                    dotnet new gitignore
├── Directory.Build.props         shared properties (section 10)
├── Directory.Build.targets       shared targets
├── Directory.Packages.props      central package versions (section 13)
├── dotnet-tools.json             local tools manifest (section 15)
├── global.json                   SDK version (section 4)
├── nuget.config                  package sources (section 12)
├── Orders.slnx
├── src/
│   ├── Orders.Api/               Microsoft.NET.Sdk.Web
│   ├── Orders.Core/              domain + application logic
│   └── Orders.Infrastructure/    EF Core, messaging
└── tests/
    ├── Orders.Core.Tests/
    └── Orders.Api.IntegrationTests/
```

This is a convention, not a rule; MSBuild does not care about folder names. Keep one project per folder and the folder name equal to the project name.

### 11.4 The artifacts output layout

By default every project writes its own `bin/` and `obj/`. With **`UseArtifactsOutput`** (since .NET 8), all outputs go under one `artifacts/` folder at the repository root, which makes `.gitignore`, CI caching and cleanup simpler and avoids `bin/obj` clutter in source folders. Set it in `Directory.Build.props`:

```xml
<!-- file: artifacts-demo/Directory.Build.props -->
<Project>
  <PropertyGroup>
    <UseArtifactsOutput>true</UseArtifactsOutput>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

```xml
<!-- file: artifacts-demo/src/Shop.Lib/Shop.Lib.csproj -->
<Project Sdk="Microsoft.NET.Sdk" />
```

```csharp
// file: artifacts-demo/src/Shop.Lib/Cart.cs
namespace Shop;
public static class Cart { public static int Count(params int[] items) => items.Length; }
```

```xml
<!-- file: artifacts-demo/src/Shop.App/Shop.App.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup><OutputType>Exe</OutputType></PropertyGroup>
  <ItemGroup><ProjectReference Include="../Shop.Lib/Shop.Lib.csproj" /></ItemGroup>
</Project>
```

```csharp
// file: artifacts-demo/src/Shop.App/Program.cs
Console.WriteLine($"{Shop.Cart.Count(1, 2, 3)} items");
```

```console
$ cd artifacts-demo/src/Shop.App
$ dotnet run
3 items
$ dotnet publish -v q
$ cd ../..
$ find artifacts -maxdepth 3 -type d | sort
artifacts
artifacts/bin
artifacts/bin/Shop.App
artifacts/bin/Shop.App/debug
artifacts/bin/Shop.App/release
artifacts/bin/Shop.Lib
artifacts/bin/Shop.Lib/debug
artifacts/bin/Shop.Lib/release
artifacts/obj
artifacts/obj/Shop.App
artifacts/obj/Shop.App/debug
artifacts/obj/Shop.App/release
artifacts/obj/Shop.Lib
artifacts/obj/Shop.Lib/debug
artifacts/obj/Shop.Lib/release
artifacts/publish
artifacts/publish/Shop.App
artifacts/publish/Shop.App/release
$ ls src/Shop.App
Program.cs
Shop.App.csproj
```

The layout is `artifacts/<kind>/<project>/<pivot>`, where kind is `bin`, `obj`, `publish` or `package`, and the pivot is the configuration (plus target framework and RID when needed, in lower case: `debug`, `release_net10.0`, `release_linux-x64`). The artifacts folder is placed next to the `Directory.Build.props` that sets the property. `dotnet build --artifacts-path dir` does the same for a single command.


## 12. NuGet: sources, versions, restore and lock files

**NuGet** is the package manager of .NET: the equivalent of Maven Central plus the dependency-resolution part of Maven/Gradle. A package (`.nupkg`) is a zip file with compiled assemblies per target framework (`lib/net10.0/...`), a manifest (`.nuspec`), and optionally build logic, analyzers, native libraries and content.

### 12.1 How restore works

1. `dotnet restore` (implicit in `build`, `run`, `test`, `publish`, `pack`) reads every `PackageReference`.
2. It resolves the full graph (direct and transitive dependencies) and downloads missing packages into the **global packages folder** (`~/.nuget/packages`, or `NUGET_PACKAGES`). There is no per-project copy, much like `~/.m2/repository`.
3. It writes `obj/project.assets.json` (the resolved graph that the build uses) and, if enabled, `packages.lock.json`.

Resolution rules differ from Maven in important ways:

| Rule | NuGet | Maven | Gradle |
|---|---|---|---|
| Version picked for a range or a minimum | **Lowest** version that satisfies the constraint | Nearest declaration wins | Highest version wins |
| Two paths ask for different versions | **Direct dependency wins**; otherwise the lowest version satisfying all constraints ("cousin" dependencies) | Nearest wins | Highest wins |
| A transitive dependency would *downgrade* a package | Warning **NU1605**, an error by default in SDK projects | Silent | n/a |
| Missing exact version on the feed | Next higher version is used, with warning NU1603 | Error | Error |

### 12.2 Version syntax

| `Version="..."` | Meaning |
|---|---|
| `1.2.3` | **Minimum** version 1.2.3 (≥ 1.2.3). Not exact! Restore picks the lowest available, normally 1.2.3 itself |
| `[1.2.3]` | Exactly 1.2.3 |
| `[1.0,2.0)` | ≥ 1.0 and < 2.0 (lowest match is chosen) |
| `(,2.0]` | ≤ 2.0 |
| `1.*`, `1.2.*`, `*` | **Floating**: the *highest* matching version at restore time (`*-*` includes prereleases) |
| `2.0.0-beta.1` | Prerelease (SemVer 2.0); prereleases are only chosen if asked for explicitly |

Floating versions make builds non-reproducible; use them only together with lock files, or not at all.

### 12.3 A private feed, `nuget.config` and package source mapping

Let us build a tiny package in three versions and put it in a local folder feed (a folder of `.nupkg` files is a valid NuGet source, as is any NuGet server: Azure Artifacts, GitHub Packages, Artifactory, Nexus, BaGet...).

```xml
<!-- file: nuget/Orders.Money/Orders.Money.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <PackageId>Orders.Money</PackageId>
    <Authors>Orders Team</Authors>
    <Description>Money type for the orders service.</Description>
  </PropertyGroup>
</Project>
```

```csharp
// file: nuget/Orders.Money/Money.cs
namespace Orders.Money;

public readonly record struct Money(decimal Amount, string Currency)
{
    public static string LibraryVersion =>
        typeof(Money).Assembly.GetName().Version!.ToString(3);
    public override string ToString() => $"{Amount:0.00} {Currency}";
}
```

```console
$ cd nuget/Orders.Money
$ for v in 1.0.0 1.1.0 2.0.0; do dotnet pack -p:Version=$v -o ../feed -v q; sleep 2; done
$ ls ../feed
Orders.Money.1.0.0.nupkg
Orders.Money.1.1.0.nupkg
Orders.Money.2.0.0.nupkg
```

Why the `sleep 2`? The three DLLs differ only in their version number, so they have the same size, and a zip entry stores time with two-second precision. When the app later switches from 1.0.0 to 1.1.0, MSBuild's copy step (which skips files whose size *and* timestamp are unchanged) would keep the old DLL in `bin/`, and the app would crash with `FileNotFoundException: Could not load file or assembly 'Orders.Money, Version=1.1.0.0'`. That happened while this guide was being written. Real packages built minutes apart never hit this, but if you ever see a "could not load" error right after changing a package version, delete `bin/` and `obj/` first.

The consumer has its own `nuget.config`. NuGet merges config files from the project folder up to the root of the drive, then the user-level file (`~/.nuget/NuGet/NuGet.Config`); `<clear />` throws away everything inherited so that the build does not depend on what is configured on a developer's machine:

```xml
<!-- file: nuget/app/nuget.config -->
<configuration>
  <config>
    <!-- Keep packages for this demo out of the shared ~/.nuget/packages cache -->
    <add key="globalPackagesFolder" value="packages" />
  </config>
  <packageSources>
    <clear />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
    <add key="orders-feed" value="../feed" />
  </packageSources>
  <!-- Package source mapping: which package IDs may come from which source -->
  <packageSourceMapping>
    <packageSource key="orders-feed">
      <package pattern="Orders.*" />
    </packageSource>
    <packageSource key="nuget.org">
      <package pattern="*" />
    </packageSource>
  </packageSourceMapping>
</configuration>
```

**Package source mapping** is a supply-chain defense: without it, if an attacker published a package called `Orders.Money` on nuget.org with a higher version, a project with both sources could pick it up (*dependency confusion*). With mapping, the most specific pattern wins and `Orders.*` can only come from the private feed. When more than one source is configured without mapping, restore warns with **NU1507**.

```xml
<!-- file: nuget/app/App.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Orders.Money" Version="[1.0,2.0)" />
  </ItemGroup>
</Project>
```

```csharp
// file: nuget/app/Program.cs
using Orders.Money;
Console.WriteLine($"{new Money(12.5m, "EUR")} from Orders.Money {Money.LibraryVersion}");
```

```console
$ cd nuget/app
$ dotnet run
12.50 EUR from Orders.Money 1.0.0
```

The range `[1.0,2.0)` resolved to **1.0.0**, the lowest match, not 1.1.0. This surprises people coming from Gradle. Now try a floating version:

```console
$ cd nuget/app
$ sed -i 's/Version="\[1.0,2.0)"/Version="1.*"/' App.csproj
$ dotnet run
12.50 EUR from Orders.Money 1.1.0
$ ls packages/orders.money
1.0.0
1.1.0
```

`1.*` floats to the highest 1.x. Note the downloaded packages in the local `packages/` folder (package IDs are lower-cased on disk).

### 12.4 Lock files

A **lock file** (`packages.lock.json`) records the exact resolved version of every direct and transitive package, plus a content hash. With it, restore is repeatable even with ranges or floating versions, and CI can refuse to restore anything different (`--locked-mode`).

```xml
<!-- file: nuget/app/Directory.Build.props -->
<Project>
  <PropertyGroup>
    <RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>
  </PropertyGroup>
</Project>
```

```console
$ cd nuget/app
$ dotnet restore -v q
$ grep -A4 '"Orders.Money"' packages.lock.json
      "Orders.Money": {
        "type": "Direct",
        "requested": "[1.*, )",
        "resolved": "1.1.0",
        "contentHash": "<any>"
$ cd ../Orders.Money
$ dotnet pack -p:Version=1.2.0 -o ../feed -v q
$ cd ../app
$ dotnet restore --locked-mode -v q && dotnet run --no-restore
12.50 EUR from Orders.Money 1.1.0
$ dotnet restore --force-evaluate -v q && dotnet run --no-restore
12.50 EUR from Orders.Money 1.2.0
```

Even though 1.2.0 appeared on the feed, the lock file kept 1.1.0 until we explicitly re-evaluated with `--force-evaluate`. In CI use `dotnet restore --locked-mode`: it fails if the project files no longer match the lock file (someone changed a reference without updating the lock file). Commit `packages.lock.json`.

### 12.5 Why is this package here? `dotnet nuget why`

```xml
<!-- file: nuget/why/Why.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Serilog.Sinks.Console" Version="6.1.2" />
  </ItemGroup>
</Project>
```

```console
$ cd nuget/why
$ dotnet restore -v q
$ dotnet nuget why Serilog
Project 'Why' has the following dependency graph(s) for 'Serilog':

  [net11.0]
  └── Serilog.Sinks.Console@6.1.2 (>= 6.1.2)
      └── Serilog@4.4.2 (>= 4.4.2)
$ dotnet package list --include-transitive | sed -n '/Top-level/,$p'
   Top-level Package            Requested   Resolved
   > Serilog.Sinks.Console      6.1.2       6.1.2

   Transitive Package      Resolved
   > Serilog               4.4.2
```

`dotnet nuget why` is the equivalent of `mvn dependency:tree -Dincludes=...` / `gradle dependencyInsight`.

### 12.6 Controlling how dependencies flow

`PackageReference` metadata decides which parts of a package you consume and what flows to *your* consumers:

```xml
<ItemGroup>
  <!-- Analyzer / build-time only: not a dependency of my package -->
  <PackageReference Include="Microsoft.CodeAnalysis.NetAnalyzers" Version="11.0.0" PrivateAssets="all" />
  <!-- Use the compile-time API but do not copy the DLL (e.g. provided by a host) -->
  <PackageReference Include="Some.Plugin.Api" Version="3.0.0" ExcludeAssets="runtime" />
  <!-- Don't let the package's .targets files run in my build -->
  <PackageReference Include="Some.Package" Version="1.0.0" ExcludeAssets="build;buildTransitive" />
</ItemGroup>
```

Asset names: `compile` (reference assemblies), `runtime` (DLLs copied to output), `contentFiles`, `build` (`.props`/`.targets` run in your build), `buildTransitive`, `native`, `analyzers`, or `all`/`none`. `PrivateAssets="all"` is the Maven `<optional>true</optional>`/`provided` equivalent for build-only tools.

**Package pruning** (default on for projects targeting .NET 10 and later): packages that duplicate assemblies already in the shared framework (for example `System.Text.Json` or `System.Memory` in a `net11.0` project) are removed from the graph at restore time. A *direct* reference to such a package produces **NU1510** ("will not be pruned... does not need to be referenced explicitly"): delete it.


## 13. Central Package Management and auditing

### 13.1 Central Package Management (CPM)

In a repository with twenty projects, twenty `Version="..."` attributes for the same package drift apart. **Central Package Management** moves all versions into one `Directory.Packages.props` at the root (like Maven's `<dependencyManagement>` or a Gradle version catalog). Projects then reference packages *without* versions.

```xml
<!-- file: cpm/Directory.Packages.props -->
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
    <!-- Also pin transitive dependencies to the versions listed here -->
    <CentralPackageTransitivePinningEnabled>true</CentralPackageTransitivePinningEnabled>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="Serilog" Version="4.4.2" />
    <PackageVersion Include="Serilog.Sinks.Console" Version="6.0.0" />
    <PackageVersion Include="Humanizer.Core" Version="3.0.10" />
  </ItemGroup>
  <ItemGroup>
    <!-- Referenced by EVERY project (typically analyzers); PrivateAssets=all is implied -->
    <GlobalPackageReference Include="Microsoft.SourceLink.GitHub" Version="11.0.100" />
  </ItemGroup>
</Project>
```

```xml
<!-- file: cpm/src/Orders.Logging/Orders.Logging.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Serilog.Sinks.Console" />
    <PackageReference Include="Humanizer.Core" VersionOverride="2.14.1" />
  </ItemGroup>
</Project>
```

```csharp
// file: cpm/src/Orders.Logging/Program.cs
using Humanizer;
using Serilog;

Log.Logger = new LoggerConfiguration()
    .WriteTo.Console(outputTemplate: "{Level:u3} {Message:lj}{NewLine}")
    .CreateLogger();
Log.Information("Order {OrderId} placed {When}", 42, TimeSpan.FromMinutes(3).Humanize());
Log.CloseAndFlush();
```

```console
$ cd cpm/src/Orders.Logging
$ dotnet run
INF Order 42 placed 3 minutes
$ dotnet package list --include-transitive | sed -n '/Top-level/,$p'
   Top-level Package                  Requested   Resolved
   > Humanizer.Core                   2.14.1      2.14.1
   > Microsoft.SourceLink.GitHub      11.0.100    11.0.100
   > Serilog.Sinks.Console            6.0.0       6.0.0

   Transitive Package                 Resolved
   > Microsoft.Build.Tasks.Git        11.0.100
   > Microsoft.SourceLink.Common      11.0.100
   > Serilog                          4.4.2
   > System.IO.Hashing                11.0.0
```

What to notice:

- `VersionOverride` lets one project deviate (here an old Humanizer). Use it rarely, and forbid it with `<CentralPackageVersionOverrideEnabled>false</CentralPackageVersionOverrideEnabled>` if you want strictness.
- `GlobalPackageReference` added Source Link to every project without touching any project file.
- **Transitive pinning**: the sink 6.0.0 only asks for `Serilog` ≥ 4.0.0, so NuGet would normally pick 4.0.0. Because `Serilog` is listed centrally and pinning is on, it resolved to 4.4.2. This is how you force a patched version of a vulnerable *transitive* package — the most common reason to enable it.
- A `Version` attribute on a `PackageReference` is now an error (**NU1008**), and a reference to a package with no `PackageVersion` is also an error (**NU1010**).

`dotnet package add Foo` knows about CPM: it adds the `PackageVersion` to `Directory.Packages.props` and a version-less reference to the project. File-based apps also honor `Directory.Packages.props`: there, `#:package Serilog` without `@version` works.

### 13.2 Vulnerability auditing

Restore checks every package against the GitHub Advisory Database (served by nuget.org) and warns:

| Warning | Severity |
|---|---|
| NU1901 / NU1902 / NU1903 / NU1904 | low / moderate / high / critical |
| NU1900 | The vulnerability data could not be downloaded |
| NU1905 | An audit source has no vulnerability data |

Settings (MSBuild properties):

| Property | Default | Meaning |
|---|---|---|
| `NuGetAudit` | `true` | Turn auditing on/off |
| `NuGetAuditMode` | `all` for projects targeting .NET 10+, else `direct` | Check transitive packages too |
| `NuGetAuditLevel` | `low` | Minimum severity reported |

```xml
<!-- file: audit/Audit.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Newtonsoft.Json" Version="12.0.1" />
    <PackageReference Include="System.Text.Json" Version="8.0.4" />
  </ItemGroup>
</Project>
```

```console
$ cd audit
$ dotnet restore 2>&1 | grep -oE "warning NU[0-9]+: .*" | sort
warning NU1510: PackageReference System.Text.Json will not be pruned. This package is automatically available and does not need to be referenced explicitly. Remove the PackageReference item.
warning NU1903: Package 'Newtonsoft.Json' 12.0.1 has a known high severity vulnerability, https://github.com/advisories/GHSA-5crp-9r3c-p9vr
warning NU1903: Package 'System.Text.Json' 8.0.4 has a known high severity vulnerability, https://github.com/advisories/GHSA-8g4q-xg66-9fp4
$ dotnet package list --vulnerable | sed -n '/Top-level/,$p'
   Top-level Package       Requested   Resolved   Severity   Advisory URL
   > Newtonsoft.Json       12.0.1      12.0.1     High       https://github.com/advisories/GHSA-5crp-9r3c-p9vr
   > System.Text.Json      8.0.4       8.0.4      High       https://github.com/advisories/GHSA-8g4q-xg66-9fp4
```

Two different problems in one restore:

1. **NU1903** for both packages: they have known high-severity advisories. The fix is to update (`dotnet package update --vulnerable` updates every vulnerable package to the lowest non-vulnerable version).
2. **NU1510** for `System.Text.Json`: the package is part of the `net11.0` shared framework, so the reference is pointless (and here harmful, because it pins an old, vulnerable version as a *direct* dependency). Remove it.

To make vulnerabilities fail CI, promote the warnings: `<WarningsAsErrors>$(WarningsAsErrors);NU1902;NU1903;NU1904</WarningsAsErrors>` (or `TreatWarningsAsErrors`). To accept a specific advisory after assessing it, suppress it by URL rather than disabling auditing:

```xml
<ItemGroup>
  <NuGetAuditSuppress Include="https://github.com/advisories/GHSA-5crp-9r3c-p9vr" />
</ItemGroup>
```

Beyond auditing: `dotnet package list --outdated` (what has newer versions), `--deprecated` (packages marked deprecated by their authors), and SBOM generation with `Microsoft.Sbom.Targets` for supply-chain compliance.


## 14. Authoring and packing a library

### 14.1 Package metadata

Any SDK-style project can become a NuGet package with `dotnet pack`. The project's properties become the package manifest:

```xml
<!-- file: lib/Orders.Contracts/Orders.Contracts.csproj -->
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFrameworks>net11.0;net10.0</TargetFrameworks>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
    <IsAotCompatible>true</IsAotCompatible>

    <!-- Package identity and description -->
    <PackageId>Orders.Contracts</PackageId>
    <Version>1.0.0</Version>
    <Authors>Orders Team</Authors>
    <Company>Orders Inc.</Company>
    <Description>Request and response contracts for the Orders service.</Description>
    <PackageTags>orders;contracts;dto</PackageTags>
    <PackageLicenseExpression>MIT</PackageLicenseExpression>
    <PackageProjectUrl>https://example.com/orders</PackageProjectUrl>
    <PackageReadmeFile>README.md</PackageReadmeFile>
    <PackageIcon>icon.png</PackageIcon>
    <PackageReleaseNotes>First release.</PackageReleaseNotes>

    <!-- Source Link, symbols and reproducibility -->
    <PublishRepositoryUrl>true</PublishRepositoryUrl>
    <IncludeSymbols>true</IncludeSymbols>
    <SymbolPackageFormat>snupkg</SymbolPackageFormat>
    <ContinuousIntegrationBuild Condition="'$(CI)' == 'true'">true</ContinuousIntegrationBuild>
  </PropertyGroup>

  <ItemGroup>
    <None Include="README.md" Pack="true" PackagePath="/" />
    <None Include="icon.png" Pack="true" PackagePath="/" />
  </ItemGroup>

</Project>
```

```csharp
// file: lib/Orders.Contracts/Contracts.cs
namespace Orders.Contracts;

/// <summary>A request to create an order.</summary>
/// <param name="CustomerId">The customer placing the order.</param>
/// <param name="Items">The order lines.</param>
public sealed record CreateOrderRequest(Guid CustomerId, IReadOnlyList<OrderItemRequest> Items);

/// <summary>One order line.</summary>
/// <param name="Sku">Stock keeping unit.</param>
/// <param name="Quantity">Number of units, at least 1.</param>
/// <param name="UnitPrice">Price per unit.</param>
public sealed record OrderItemRequest(string Sku, int Quantity, decimal UnitPrice);
```

```markdown
<!-- file: lib/Orders.Contracts/README.md -->
# Orders.Contracts

DTOs shared by the Orders service and its clients.

    var request = new CreateOrderRequest(customerId, [new("A-1", 2, 9.99m)]);
```

The checklist behind these properties:

| Property | Why |
|---|---|
| `PackageLicenseExpression` | An SPDX expression (`MIT`, `Apache-2.0`); nuget.org shows it and license scanners read it. Use `PackageLicenseFile` for custom licenses |
| `PackageReadmeFile` + `None Pack="true"` | The README is shown on nuget.org and in IDEs. Without one, `pack` prints a reminder |
| `PackageIcon` | A 128×128 PNG/JPEG inside the package (the old `PackageIconUrl` is deprecated) |
| `GenerateDocumentationFile` | Ships the XML docs so IDEs show your `///` comments; also warns (CS1591) for undocumented public members |
| `TargetFrameworks` | One `lib/<tfm>/` folder per target. Consumers get the best match |
| `IsAotCompatible` | Turns on trim/AOT analyzers for your library and marks it as safe for AOT users |
| `IncludeSymbols` + `snupkg` | Produces a separate symbol package that nuget.org serves to debuggers |
| `PublishRepositoryUrl` | Writes the repository URL and commit into the package metadata |
| `ContinuousIntegrationBuild` | Normalizes file paths in the PDB (`/_/src/...`) so builds are reproducible; set it only in CI (it would confuse local debugging) |

**Source Link** has been built into the .NET SDK since .NET 8 for GitHub, GitLab, Azure Repos and Bitbucket: when the project is in a git repository with a remote, the PDB records the commit and a URL for each source file. A debugger stepping into your package then downloads the exact source from the repository. No package reference is needed (adding `Microsoft.SourceLink.GitHub` explicitly, as in section [13](#13-central-package-management-and-auditing), only pins a specific version). The commit hash is also appended to the assembly's informational version (`1.0.0+<sha>`).

### 14.2 Packing and looking inside

For a realistic result, put the library in a git repository with a remote (the remote URL does not need to exist for packing):

```console
$ cd lib
$ printf '\x89PNG\r\n\x1a\n' > Orders.Contracts/icon.png
$ git init -q -b main && git remote add origin https://github.com/example/orders-contracts.git
$ git add -A && git -c user.name=ci -c user.email=ci@example.com commit -q -m "Initial commit"
$ cd Orders.Contracts
$ CI=true dotnet pack -o ../out -v q
$ ls ../out
Orders.Contracts.1.0.0.nupkg
Orders.Contracts.1.0.0.snupkg
$ unzip -l ../out/Orders.Contracts.1.0.0.nupkg | awk 'NR>3 {print $4}' | grep -v '^$' | sort
Orders.Contracts.nuspec
README.md
[Content_Types].xml
_rels/.rels
icon.png
lib/net10.0/Orders.Contracts.dll
lib/net10.0/Orders.Contracts.xml
lib/net11.0/Orders.Contracts.dll
lib/net11.0/Orders.Contracts.xml
package/services/metadata/core-properties/nuget.psmdcp
$ unzip -p ../out/Orders.Contracts.1.0.0.nupkg Orders.Contracts.nuspec | grep -E "<(id|version|license|readme|icon|repository|dependencies|group)" | sed 's/commit="[0-9a-f]*"/commit="..."/'
    <id>Orders.Contracts</id>
    <version>1.0.0</version>
    <license type="expression">MIT</license>
    <licenseUrl>https://licenses.nuget.org/MIT</licenseUrl>
    <icon>icon.png</icon>
    <readme>README.md</readme>
    <repository type="git" url="https://github.com/example/orders-contracts.git" branch="refs/heads/main" commit="..." />
    <dependencies>
      <group targetFramework="net10.0" />
      <group targetFramework="net11.0" />
```

(The `icon.png` here is just a PNG signature so the example stays short; use a real image.) Notice that the nuspec lists a dependency `group` per target framework (empty here because the library has no package dependencies), and the `<repository>` element carries the commit that Source Link recorded.

The informational version includes the commit as well:

```csharp
// file: lib/check.cs
#:property PublishAot=false
using System.Reflection;
var asm = Assembly.LoadFrom(args[0]);
var parts = asm.GetCustomAttribute<AssemblyInformationalVersionAttribute>()!.InformationalVersion.Split('+');
Console.WriteLine($"InformationalVersion: {parts[0]} + a {parts[1].Length}-character commit hash");
Console.WriteLine($"AssemblyVersion:      {asm.GetName().Version}");
```

```console
$ cd lib
$ dotnet run check.cs -- Orders.Contracts/bin/Release/net11.0/Orders.Contracts.dll
InformationalVersion: 1.0.0 + a 40-character commit hash
AssemblyVersion:      1.0.0.0
```

### 14.3 Versioning a library

| Version | Where | Changes when |
|---|---|---|
| `Version` / package version | `<Version>` | Every release (SemVer: `MAJOR.MINOR.PATCH[-prerelease]`) |
| `AssemblyVersion` | Defaults to `Version` without the prerelease part | Strong-named libraries often keep it at `MAJOR.0.0.0` to avoid binding issues |
| `FileVersion` | Defaults to `Version` | Informational for Windows Explorer |
| `InformationalVersion` | `Version+commit` | Shown by `--version` style output |

Common practices: set `VersionPrefix` in `Directory.Build.props` and pass `-p:VersionSuffix=beta.3` in CI, or compute versions from git tags with a tool such as **MinVer** or **Nerdbank.GitVersioning** (both are NuGet packages that set these properties during the build).

### 14.4 Publishing a package

```console
$ # skip-test
$ dotnet nuget push out/Orders.Contracts.1.0.0.nupkg --source https://api.nuget.org/v3/index.json --api-key $NUGET_API_KEY
$ dotnet nuget push out/*.nupkg --source "github" --api-key $GITHUB_TOKEN --skip-duplicate
```

Not run (it needs an API key and would publish a real package). `dotnet nuget push` also pushes the matching `.snupkg` automatically when it sits next to the `.nupkg`. For nuget.org, prefer **Trusted Publishing** from GitHub Actions (short-lived tokens through OpenID Connect) over long-lived API keys. Packages pushed to nuget.org cannot be deleted, only *unlisted* or *deprecated*.

### 14.5 Library design rules that affect packaging

- **Avoid strict upper bounds** on dependencies (`[1.0,2.0)`); they cause unresolvable conflicts for your users. Depend on the lowest version you need.
- **Multi-target only when needed**; each target is another build and another thing to test. Current advice for new libraries: the oldest supported LTS (`net10.0`) plus `netstandard2.0` only if .NET Framework users matter.
- **Do not ship `PrivateAssets` tools as dependencies**: analyzers and build tools in your project should use `PrivateAssets="all"`.
- **Run `dotnet pack` in CI** and inspect the package (or turn on the SDK's built-in `<EnablePackageValidation>true</EnablePackageValidation>`, which checks API compatibility between target frameworks and against a baseline version with `<PackageValidationBaselineVersion>`).


## 15. .NET tools: local, global and `dnx`

A **.NET tool** is a console app distributed as a NuGet package (`PackAsTool=true`). Examples: `dotnet-ef` (EF Core migrations), `dotnet-counters`/`dotnet-trace` (diagnostics), `dotnet-reportgenerator-globaltool` (coverage reports), `dotnet-stryker` (mutation testing), `csharpier` (formatter), your own internal tools.

| Kind | Install | Stored in | Use when |
|---|---|---|---|
| **Local** (recommended) | `dotnet tool install <id>` in a folder with a manifest | `dotnet-tools.json` (committed) + NuGet cache | The repository needs the tool: everyone and CI get the same version with `dotnet tool restore` |
| **Global** | `dotnet tool install -g <id>` | `~/.dotnet/tools` (on `PATH`) | Personal utilities you use everywhere |
| **Tool path** | `dotnet tool install <id> --tool-path ./bin` | Any folder | CI images, isolated installs |
| **One-shot** | `dnx <id>` (= `dotnet tool exec`, .NET 10+) | NuGet cache | Run once without installing, like `npx` |

### 15.1 Local tools with a manifest

We reuse the word-count script from section [7](#7-file-based-apps-in-depth) and pack it as a tool with a unique package ID and command name (a file-based app is `PackAsTool=true` by default). The consuming repository has a `nuget.config` that uses only the local feed:

```xml
<!-- file: tools-demo/repo/nuget.config -->
<configuration>
  <packageSources>
    <clear />
    <add key="local" value="../feed" />
  </packageSources>
</configuration>
```

```console
$ cd tools-demo
$ cp ../fba/wc.cs .
$ dotnet pack wc.cs -p:PackageId=Orders.WordCount -p:ToolCommandName=orders-wc -p:Version=1.0.0 -o feed -v q
$ ls feed
Orders.WordCount.1.0.0.nupkg
$ cd repo
$ dotnet new tool-manifest
The template "Dotnet local tool manifest file" was created successfully.
$ dotnet tool install Orders.WordCount | sed 's|/.*/tools-demo/|./|'
You can invoke the tool from this directory using the following commands: 'dotnet tool run orders-wc' or 'dotnet orders-wc'.
Tool 'orders.wordcount' (version '1.0.0') was successfully installed. Entry is added to the manifest file ./repo/dotnet-tools.json.
$ cat dotnet-tools.json
{
  "version": 1,
  "isRoot": true,
  "tools": {
    "orders.wordcount": {
      "version": "1.0.0",
      "commands": [
        "orders-wc"
      ],
      "rollForward": false
    }
  }
}
$ printf 'to be or not to be\n' | dotnet orders-wc
1 6 19
$ printf 'to be\n' | dotnet tool run orders-wc
1 2 6
```

On a fresh clone, `dotnet tool restore` installs every tool listed in the manifest (CI does this as one of its first steps). Since .NET 10 `dotnet new tool-manifest` creates `dotnet-tools.json` in the current folder; older SDKs created `.config/dotnet-tools.json` — both locations are searched, from the current folder upward.

`"rollForward": false` means the tool must run on the runtime it was built for. Install with `--allow-roll-forward` to let an older tool run on a newer runtime (common for tools that target .NET 8 or 10 on a machine that only has .NET 11).

### 15.2 Global tools and `dnx`

```console
$ # skip-test
$ dotnet tool install -g dotnet-ef --version 11.0.0     # then just: dotnet-ef or dotnet ef
$ dotnet tool update -g dotnet-ef
$ dotnet tool list -g
$ dotnet tool uninstall -g dotnet-ef
$ dnx dotnet-counters ps                                 # download (after confirmation) and run once
$ dnx csharpier@1.2.0 check .                            # a specific version
```

These were not run: global installs change the user's machine, and `dnx` downloads and runs third-party code after a confirmation prompt. `dnx` asks before running a package it has not run before (pass `--yes` in scripts only for tools you trust), and honors the same `nuget.config` sources as restore.

### 15.3 Writing your own tool

Any console project becomes a tool with three properties:

```xml
<PropertyGroup>
  <PackAsTool>true</PackAsTool>
  <ToolCommandName>orders-admin</ToolCommandName>   <!-- defaults to the assembly name -->
  <PackageId>Orders.Admin.Tool</PackageId>
</PropertyGroup>
```

Since .NET 10 a tool package can also contain **RID-specific** or **Native AOT** builds (`<RuntimeIdentifiers>linux-x64;win-x64;osx-arm64</RuntimeIdentifiers>` with `PublishAot=true`), so users get a fast native executable without a runtime dependency; the SDK picks the right asset at install time.


## 16. Analyzers, code style and warnings

The C# compiler (Roslyn) runs **analyzers** during every build: plug-ins that inspect the syntax tree and report diagnostics. Three families matter:

| Family | IDs | Comes from | On by default in builds? |
|---|---|---|---|
| Compiler warnings | `CS....` (e.g. CS8602 nullable, CS0168 unused variable) | The compiler | Yes |
| **.NET code-quality analyzers** | `CA....` (design, performance, reliability, security, usage) | The SDK (`EnableNETAnalyzers`, on for .NET 5+) | Yes, but only a small default set as warnings |
| **Code-style analyzers** | `IDE....` (naming, `var`, braces, usings, expression bodies) | The SDK | Only in the IDE, unless `EnforceCodeStyleInBuild=true` |
| Third-party | `xUnit1004`, `NS1000`, `MA0001`, `S1234`... | NuGet packages (xunit.analyzers, NSubstitute.Analyzers, Meziantou.Analyzer, SonarAnalyzer.CSharp, Roslynator) | When referenced |

### 16.1 `AnalysisLevel` and `AnalysisMode`

`AnalysisLevel` picks *which version* of the CA rule set applies; `AnalysisMode` picks *how many* rules are enabled as build warnings:

| Setting | Values |
|---|---|
| `AnalysisLevel` | `latest` (default when the TFM is the newest the SDK knows), `preview`, `11.0`, `10.0`... Pinning a number keeps upgrades of the SDK from adding new warnings |
| `AnalysisMode` | `None`, `Default` (a few important rules as warnings), `Minimum`, `Recommended`, `All` |
| Combined | `<AnalysisLevel>latest-recommended</AnalysisLevel>` |
| Per category | `<AnalysisModePerformance>All</AnalysisModePerformance>`, `AnalysisModeSecurity`, `AnalysisModeReliability`... |

A project that turns on more analysis:

```xml
<!-- file: analyzers/Orders.Analysis/Orders.Analysis.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <AnalysisLevel>latest-recommended</AnalysisLevel>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
    <!-- IDE0005 (unnecessary using) needs the documentation file to be generated -->
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
    <NoWarn>$(NoWarn);CS1591</NoWarn>
  </PropertyGroup>
</Project>
```

```csharp
// file: analyzers/Orders.Analysis/OrderReport.cs
using System.Text;

namespace Orders.Analysis
{
    public class OrderReport
    {
        private readonly List<decimal> _totals = new();

        public void Add(decimal total) => _totals.Add(total);

        public string Format(decimal value)
        {
            return value.ToString("0.00");
        }

        public async Task<string> LoadAsync(string path, CancellationToken ct)
        {
            return await File.ReadAllTextAsync(path);
        }

        public bool HasLarge() => _totals.Where(t => t > 1000).Count() > 0;
    }
}
```

The `.editorconfig` file configures style preferences and the severity of individual rules. It applies to every file in its folder and below; `root = true` stops the search for parent `.editorconfig` files.

```ini
# file: analyzers/.editorconfig
root = true

[*.cs]
indent_style = space
indent_size = 4

# Style preferences (IDE rules) with a severity
csharp_style_namespace_declarations = file_scoped:warning
dotnet_diagnostic.IDE0005.severity = warning       # remove unnecessary usings
dotnet_diagnostic.IDE0161.severity = warning       # use file-scoped namespace

# Quality rules (CA)
dotnet_diagnostic.CA1305.severity = warning        # specify IFormatProvider
dotnet_diagnostic.CA2016.severity = error          # forward the CancellationToken
dotnet_diagnostic.CA1822.severity = suggestion     # could be static: only an IDE hint
dotnet_diagnostic.CA1848.severity = none           # LoggerMessage delegates: not for this project
```

```console
$ cd analyzers/Orders.Analysis
$ dotnet build 2>&1 | grep -oE "(warning|error) (CA|IDE|CS)[0-9]+: [^[]*" | sort -u
error CA2016: Forward the 'ct' parameter to the 'ReadAllTextAsync' method or pass in 'CancellationToken.None' explicitly to indicate intentionally not propagating the token (https://learn.microsoft.com/dotnet/fundamentals/code-analysis/quality-rules/ca2016)
warning CA1305: The behavior of 'decimal.ToString(string)' could vary based on the current user's locale settings. Replace this call in 'OrderReport.Format(decimal)' with a call to 'decimal.ToString(string, IFormatProvider)'. (https://learn.microsoft.com/dotnet/fundamentals/code-analysis/quality-rules/ca1305)
warning CA1827: Count() is used where Any() could be used instead to improve performance (https://learn.microsoft.com/dotnet/fundamentals/code-analysis/quality-rules/ca1827)
warning IDE0005: Using directive is unnecessary. (https://learn.microsoft.com/dotnet/fundamentals/code-analysis/style-rules/ide0005)
warning IDE0161: Convert to file-scoped namespace (https://learn.microsoft.com/dotnet/fundamentals/code-analysis/style-rules/ide0161)
```

Every finding is real:

- **CA2016** (error, because we said so): `File.ReadAllTextAsync(path)` ignores the `ct` parameter the method received; cancellation would silently not work ([guide 03](03-async-and-concurrency.md)).
- **CA1305**: `ToString("0.00")` uses the current culture; on a German server the output is `12,50`. Pass `CultureInfo.InvariantCulture` for machine-readable text.
- **CA1827**: `Where(...).Count() > 0` enumerates everything; `Any(...)` stops at the first match.
- **IDE0005** and **IDE0161**: style rules, enforced in the build because of `EnforceCodeStyleInBuild`.

Most rules have automatic fixes (the light bulb in the IDE). From the command line, `dotnet format style` applies code-style fixes; for these two IDE rules:

```console
$ cd analyzers/Orders.Analysis
$ dotnet format style --diagnostics IDE0005 IDE0161 -v q
$ head -4 OrderReport.cs
// file: analyzers/Orders.Analysis/OrderReport.cs
namespace Orders.Analysis;

public class OrderReport
```

The `using System.Text;` line is gone and the namespace is file-scoped. `dotnet format` did not rewrite the CA1827 `Count()` call in this run (a `dotnet format --diagnostics CA1827` attempt changed nothing), so fix quality findings in the IDE or by hand.

### 16.2 Severity levels and suppression

| Severity in `.editorconfig` | Build | IDE |
|---|---|---|
| `error` | Fails the build | Red squiggle |
| `warning` | Warning (error with `TreatWarningsAsErrors`) | Green squiggle |
| `suggestion` | Not reported | Dots under the code |
| `silent` | Not reported | Only offered as a refactoring |
| `none` | Off | Off |

Ways to silence a diagnostic, from most to least targeted:

```csharp
// 1. One line, with a justification
#pragma warning disable CA1305 // Output is for logs only, culture doesn't matter
var text = value.ToString("0.00");
#pragma warning restore CA1305

// 2. One member or type, with an attribute (shows up in code review)
[System.Diagnostics.CodeAnalysis.SuppressMessage("Performance", "CA1822:Mark members as static",
    Justification = "Instance method kept for the public API")]
public int Size() => 42;
```

3. A folder or file pattern in `.editorconfig` (`[**/Migrations/*.cs]` → `dotnet_diagnostic.CA1062.severity = none`; generated code is usually excluded automatically with `generated_code = true`).
4. The whole project: `<NoWarn>$(NoWarn);CA1707</NoWarn>`.

`.globalconfig` files are an alternative to `.editorconfig` for severities that should apply by *project* rather than by folder; they can also ship inside NuGet packages as a company-wide rule set.

### 16.3 Nullable warnings as a migration tool

Nullable reference types ([guide 01](01-csharp-language.md)) are a compile-time analysis. In an old code base, turn them on gradually:

1. `<Nullable>enable</Nullable>` for new projects, `#nullable enable` at the top of files you touch in old projects.
2. Make nullable warnings errors early: `<WarningsAsErrors>$(WarningsAsErrors);nullable</WarningsAsErrors>` — `nullable` is a group name that covers every nullable diagnostic (CS8600–CS8899).
3. Avoid the *null-forgiving operator* `!` except where you can prove the compiler wrong (and add a comment why).

### 16.4 Third-party analyzers worth knowing

| Package | What it adds |
|---|---|
| `Meziantou.Analyzer` | Hundreds of practical rules (culture, async, performance, security) |
| `Roslynator.Analyzers` | Refactorings and code-quality rules |
| `SonarAnalyzer.CSharp` | Sonar rules locally (bugs, code smells, security hotspots) |
| `StyleCop.Analyzers` | Strict layout and documentation rules (opinionated) |
| `xunit.analyzers`, `NSubstitute.Analyzers.CSharp`, `Microsoft.EntityFrameworkCore.Analyzers` | Misuse of specific libraries (usually come with the library) |

Add analyzers with `PrivateAssets="all"` (or as a `GlobalPackageReference` with CPM) so they do not become dependencies of your packages.


## 17. Publishing: deployment models

`dotnet build` produces something you can run on your machine. `dotnet publish` produces a folder you can **deploy**: only the files needed at runtime, in `Release` configuration by default (since .NET 8), in `bin/Release/<tfm>/[<rid>/]publish/`. The main decisions:

| Decision | Options | Property / option |
|---|---|---|
| Does the target machine have .NET installed? | **Framework-dependent** (needs the runtime) or **self-contained** (carries the runtime) | `--self-contained` / `--sc`, `SelfContained` |
| Which OS/CPU? | Portable (any, framework-dependent only) or a **RID** such as `linux-x64` | `-r`, `RuntimeIdentifier` |
| How many files? | Folder, or **single file** | `PublishSingleFile` |
| Startup work at runtime? | JIT only, **ReadyToRun** (precompiled + JIT), or **Native AOT** (no JIT at all) | `PublishReadyToRun`, `PublishAot` |
| Remove unused code? | No, or **trimming** | `PublishTrimmed` (implied by AOT) |
| Packaging | Folder, zip, or **container image** | `/t:PublishContainer` (section [19](#19-container-images)) |

### 17.1 Runtime identifiers (RIDs)

A **RID** names a platform: `<os>-<arch>`. The common ones: `linux-x64`, `linux-arm64`, `linux-musl-x64` (Alpine), `linux-musl-arm64`, `win-x64`, `win-arm64`, `osx-arm64` (Apple Silicon), `osx-x64`. Since .NET 8 the SDK uses only these *portable* RIDs; distro-specific ones like `ubuntu.22.04-x64` are obsolete. Cross-publishing works for framework-dependent, self-contained and single-file apps (you can publish `win-x64` from Linux); **Native AOT** must be compiled on the target OS (cross-architecture on the same OS is possible with extra tooling).

### 17.2 One app, six ways

```xml
<!-- file: pub/Hello/Hello.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

```csharp
// file: pub/Hello/Program.cs
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices;

Console.WriteLine($"Hello from {RuntimeInformation.FrameworkDescription} on {RuntimeInformation.RuntimeIdentifier}, " +
                  $"JIT available: {RuntimeFeature.IsDynamicCodeSupported}");
```

```console
$ cd pub/Hello
$ dotnet publish -o ../out/fdd -v q
$ dotnet publish -r linux-x64 --sc -o ../out/self-contained -v q
$ dotnet publish -r linux-x64 --sc -p:PublishSingleFile=true -o ../out/single-file -v q
$ dotnet publish -r linux-x64 --sc -p:PublishSingleFile=true -p:PublishTrimmed=true -o ../out/trimmed -v q
$ dotnet publish -r linux-x64 --sc -p:PublishSingleFile=true -p:PublishTrimmed=true -p:PublishReadyToRun=true -o ../out/trimmed-r2r -v q
$ dotnet publish -r linux-x64 -p:PublishAot=true -o ../out/aot -v q
$ cd ../out
$ for d in fdd self-contained single-file trimmed trimmed-r2r aot; do printf '%-15s %5s %4s files\n' $d $(du -sh --apparent-size $d | cut -f1) $(ls $d | wc -l); done
fdd               49K    5 files
self-contained    81M  201 files
single-file       74M    2 files
trimmed           14M    2 files
trimmed-r2r       18M    2 files
aot              4.0M    2 files
$ ls fdd aot
aot:
Hello
Hello.dbg

fdd:
Hello
Hello.deps.json
Hello.dll
Hello.pdb
Hello.runtimeconfig.json
$ ./aot/Hello
Hello from .NET 11.0.0 on linux-x64, JIT available: False
$ dotnet fdd/Hello.dll
Hello from .NET 11.0.0 on linux-x64, JIT available: True
```

What each folder contains:

- **fdd** (framework-dependent, portable): your DLL, its PDB, the `deps.json`/`runtimeconfig.json` and an apphost for the build machine's platform. Tiny. Needs the .NET 11 runtime on the target. `dotnet Hello.dll` works on any OS.
- **self-contained**: the whole runtime and base class library (~200 files, ~80 MB). Needs nothing installed — only OS libraries such as `libc`, `libssl` and `libicu`.
- **single-file**: the same, bundled into one executable (plus the PDB). The bundle is extracted to memory, not to disk, for managed code; native libraries are kept beside it unless `IncludeNativeLibrariesForSelfExtract=true`. `EnableCompressionInSingleFile=true` shrinks it further at some startup cost.
- **trimmed**: unused code removed from the framework and your app, down to ~14 MB.
- **aot**: one native executable of about 1.3 MB plus a `.dbg` file (native debug symbols, not deployed). No runtime, no JIT (`JIT available: False`).

### 17.3 Startup time: a measurement and a surprise

```console
$ cd pub/out
$ for d in fdd self-contained single-file trimmed trimmed-r2r aot; do s=$(date +%s%N); for i in $(seq 20); do ./$d/Hello > /dev/null; done; e=$(date +%s%N); printf '%-15s %4d ms\n' $d $(( (e - s) / 20000000 )); done
fdd <any> ms
self-contained <any> ms
single-file <any> ms
trimmed <any> ms
trimmed-r2r <any> ms
aot <any> ms
```

The numbers above (average of 20 runs of a "hello world") vary from machine to machine and run to run, so the test harness does not compare them. On the test machine they were stable at:

| Variant | Size | Startup |
|---|---|---|
| Framework-dependent | 49 KB (+ installed runtime) | ~30 ms |
| Self-contained | 81 MB, 201 files | ~31 ms |
| Single file | 74 MB | ~29 ms |
| Single file + trimmed | 14 MB | **~94 ms** |
| Single file + trimmed + ReadyToRun | 18 MB | ~31 ms |
| Native AOT | 1.3 MB executable (+ 2.7 MB `.dbg`, not deployed) | **~2 ms** |

The surprise is the trimmed build: three times *slower* to start. The framework assemblies that ship with .NET are **ReadyToRun** images: they contain precompiled native code next to the IL, so the JIT has little to do at startup. The trimmer rewrites those assemblies and keeps only IL, so every method must be JIT-compiled again. Adding `PublishReadyToRun=true` restores the precompiled code (at the cost of size). The lesson: **measure startup after trimming**, and combine `PublishTrimmed` with `PublishReadyToRun` when startup matters but you cannot use Native AOT.

### 17.4 ReadyToRun

`PublishReadyToRun=true` precompiles *your* assemblies (and, for self-contained apps, everything) with the **crossgen** compiler. The result still contains IL, so the JIT can recompile hot methods with better optimizations (tiered compilation), and everything that works with JIT still works. It needs a RID. Typical gain: noticeably faster startup for large apps (ASP.NET Core services with many assemblies), 2–3× bigger assemblies. `PublishReadyToRunComposite` compiles the framework and the app into one composite image for the last bit of startup speed (used by the `-composite` container images).

### 17.5 Framework-dependent vs self-contained: how to choose

| Prefer framework-dependent when | Prefer self-contained when |
|---|---|
| You deploy into a container whose base image already has the runtime (`mcr.microsoft.com/dotnet/aspnet`) | You ship to machines you do not control (desktop users, customer servers) |
| Many apps share one server and you want the OS/package manager to patch the runtime | You need a runtime version that the target machine does not have |
| Small artifacts matter (CI caches, many deploys) | You want to pin the exact runtime patch version your tests ran against |

Security note: a self-contained app **does not receive runtime security patches** when the server is updated. You must rebuild and redeploy it on every .NET patch release (Patch Tuesday). Framework-dependent apps roll forward to the newest installed patch automatically.


## 18. Trimming, ReadyToRun and Native AOT

This section covers what you need to *publish* trimmed and AOT apps. Why the runtime works this way, and how to write AOT-friendly libraries in depth, is in [guide 10](10-performance-and-low-level.md).

### 18.1 Trimming and its warnings

The **trimmer** (ILLink) starts from your `Main` method and keeps only code that is statically reachable. Code reached only through reflection with computed names is invisible to it. The trimmer reports such places as **IL2xxx warnings** at publish time; *every warning is a potential runtime failure*.

```xml
<!-- file: trim/Plugins/Plugins.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

```csharp
// file: trim/Plugins/Program.cs
// Loads a "discount rule" by name, as a plugin system or a config file would.
var typeName = args.Length > 0 ? args[0] : "BlackFridayDiscount";
var type = Type.GetType(typeName) ?? throw new InvalidOperationException($"Type {typeName} not found");
var rule = (IDiscountRule)Activator.CreateInstance(type)!;
Console.WriteLine($"{type.Name}: 100.00 -> {rule.Apply(100m):0.00}");

public interface IDiscountRule { decimal Apply(decimal amount); }
public sealed class BlackFridayDiscount : IDiscountRule { public decimal Apply(decimal amount) => amount * 0.7m; }
public sealed class LoyaltyDiscount : IDiscountRule { public decimal Apply(decimal amount) => amount - 5m; }
```

```console
$ cd trim/Plugins
$ dotnet run -- LoyaltyDiscount
LoyaltyDiscount: 100.00 -> 95.00
$ dotnet publish -r linux-x64 --sc -p:PublishTrimmed=true -o ../out 2>&1 | grep -oE "warning IL[0-9]+: Unrecognized value[^.]*" | sort -u
warning IL2057: Unrecognized value passed to the parameter 'typeName' of method 'System
$ ../out/Plugins LoyaltyDiscount 2>&1 | head -1
Unhandled exception. System.InvalidOperationException: Type LoyaltyDiscount not found
```

Under `dotnet run` (no trimming) it works. The trimmed app fails: the trimmer saw that nothing references `LoyaltyDiscount` directly, removed the class, and warned (**IL2057**) that `Type.GetType(string)` with a computed name cannot be analyzed. The warning predicted the failure exactly.

A first attempt at a fix: keep a dictionary of known types and annotate the parameter with **`[DynamicallyAccessedMembers]`**, which tells the trimmer "whatever type flows into here, keep its public parameterless constructor":

```csharp
// file: trim/Plugins/Program.cs
using System.Diagnostics.CodeAnalysis;

var typeName = args.Length > 0 ? args[0] : "BlackFridayDiscount";
var rule = RuleFactory.Create(typeName);
Console.WriteLine($"{rule.GetType().Name}: 100.00 -> {rule.Apply(100m):0.00}");

static class RuleFactory
{
    static readonly Dictionary<string, Type> Known = new()
    {
        [nameof(BlackFridayDiscount)] = typeof(BlackFridayDiscount),
        [nameof(LoyaltyDiscount)] = typeof(LoyaltyDiscount),
    };

    public static IDiscountRule Create(string name) => Instantiate(Known[name]);

    static IDiscountRule Instantiate(
        [DynamicallyAccessedMembers(DynamicallyAccessedMemberTypes.PublicParameterlessConstructor)] Type type)
        => (IDiscountRule)Activator.CreateInstance(type)!;
}

public interface IDiscountRule { decimal Apply(decimal amount); }
public sealed class BlackFridayDiscount : IDiscountRule { public decimal Apply(decimal amount) => amount * 0.7m; }
public sealed class LoyaltyDiscount : IDiscountRule { public decimal Apply(decimal amount) => amount - 5m; }
```

```console
$ cd trim/Plugins
$ dotnet publish -r linux-x64 --sc -p:PublishTrimmed=true -o ../out 2>&1 | grep -oE "warning IL[0-9]+" | sort | uniq -c
      2 warning IL2072
$ ../out/Plugins LoyaltyDiscount 2>&1 | head -1
Unhandled exception. System.MissingMethodException: Cannot dynamically create an instance of type 'LoyaltyDiscount'. Reason: No parameterless constructor defined.
```

Still broken, differently. `typeof(LoyaltyDiscount)` keeps the *type*, but the trimmer removed its constructor, because the `Type` values pass through a `Dictionary<string, Type>` whose indexer has no annotation: **IL2072** says the annotation is lost on the way. Annotations must flow along the whole path from where the type is known to where it is used.

The robust fix is to stop using reflection at all. Store factories instead of types:

```csharp
// file: trim/Plugins/Program.cs
var typeName = args.Length > 0 ? args[0] : "BlackFridayDiscount";
var rule = RuleFactory.Create(typeName);
Console.WriteLine($"{rule.GetType().Name}: 100.00 -> {rule.Apply(100m):0.00}");

static class RuleFactory
{
    // A closed list of factories: plain method calls the trimmer can follow.
    static readonly Dictionary<string, Func<IDiscountRule>> Known = new()
    {
        [nameof(BlackFridayDiscount)] = () => new BlackFridayDiscount(),
        [nameof(LoyaltyDiscount)] = () => new LoyaltyDiscount(),
    };

    public static IDiscountRule Create(string name) =>
        Known.TryGetValue(name, out var factory) ? factory() : throw new ArgumentException($"Unknown rule {name}");
}

public interface IDiscountRule { decimal Apply(decimal amount); }
public sealed class BlackFridayDiscount : IDiscountRule { public decimal Apply(decimal amount) => amount * 0.7m; }
public sealed class LoyaltyDiscount : IDiscountRule { public decimal Apply(decimal amount) => amount - 5m; }
```

```console
$ cd trim/Plugins
$ dotnet publish -r linux-x64 --sc -p:PublishTrimmed=true -o ../out 2>&1 | grep -c "warning IL"
0
$ ../out/Plugins LoyaltyDiscount
LoyaltyDiscount: 100.00 -> 95.00
```

Zero warnings means the trimmed app behaves like the untrimmed one. One more trap seen while testing this: trim warnings are produced only when the trimmer actually runs. An incremental `dotnet publish` with no code changes skips it and prints **no warnings**, which looks like success. Check warnings on a clean publish (or in CI, which always starts clean).

The general strategy:

1. Fix warnings in your code by replacing reflection with plain code (factories, `switch`), with `[DynamicallyAccessedMembers]` along the whole data flow, or (best) with **source generators** that do at compile time what reflection did at runtime: `System.Text.Json` source generation, the configuration binder generator (`EnableConfigurationBindingGenerator`), the logging generator (`[LoggerMessage]`), `[GeneratedRegex]`, the minimal-API request delegate generator.
2. For libraries you do not own, check whether they are annotated as trim/AOT-compatible. If not, `<TrimmerRootAssembly Include="ThatLibrary" />` keeps the whole assembly (bigger, but safe).
3. Do not hide warnings with `NoWarn` or `<SuppressTrimAnalysisWarnings>`; that just moves the failure to production.
4. Library authors: set `<IsAotCompatible>true</IsAotCompatible>` (enables the trim, AOT and single-file analyzers during normal builds, so users get warnings at build time rather than publish time).

| Property | Meaning |
|---|---|
| `PublishTrimmed=true` | Enable trimming (requires self-contained) |
| `TrimMode` | `full` (default since .NET 8: trim all assemblies) or `partial` (only assemblies that opt in with `IsTrimmable`) |
| `EnableTrimAnalyzer=true` | Show trim warnings during build, not just publish |
| `TrimmerSingleWarn=false` | Show each warning instead of one summary per assembly |
| Feature switches: `InvariantGlobalization`, `UseSystemResourceKeys`, `EventSourceSupport=false`, `HttpActivityPropagationSupport=false` | Remove optional features (smaller output) |

### 18.2 Native AOT

**Native AOT** compiles the app and the needed parts of the runtime into one native executable with the **ILCompiler** (based on the same RyuJIT code generator, run ahead of time). Benefits: startup in milliseconds, lower memory, no JIT (works where JIT is forbidden, such as iOS or locked-down environments), one small file. Costs: no runtime code generation (`Reflection.Emit`, `Assembly.LoadFrom` of new code, dynamic proxies), everything trimming implies, longer builds, and publishing must happen on the target OS.

Requirements on Linux: `clang` (or `gcc`) and the platform linker. On Windows: Visual Studio's "Desktop development with C++" workload. Turn it on in the project:

```xml
<PropertyGroup>
  <PublishAot>true</PublishAot>
  <!-- Optional size/speed knobs -->
  <OptimizationPreference>Size</OptimizationPreference>   <!-- or Speed -->
  <StripSymbols>true</StripSymbols>                       <!-- default on Linux: symbols go to the .dbg file -->
</PropertyGroup>
```

Setting `PublishAot=true` in the project also enables the AOT analyzers for normal `dotnet build`, so incompatibilities show up as warnings while you develop (the same effect you saw with file-based apps in section [7.5](#75-the-publishaottrue-default-and-its-consequences)).

A realistic AOT web API for the orders service, with source-generated JSON:

```xml
<!-- file: aotapi/Orders.AotApi/Orders.AotApi.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <PublishAot>true</PublishAot>
    <InvariantGlobalization>true</InvariantGlobalization>
  </PropertyGroup>
</Project>
```

```csharp
// file: aotapi/Orders.AotApi/Program.cs
using System.Text.Json.Serialization;

var builder = WebApplication.CreateSlimBuilder(args);
builder.Services.ConfigureHttpJsonOptions(o => o.SerializerOptions.TypeInfoResolverChain.Insert(0, OrdersJson.Default));

var app = builder.Build();
var orders = new List<OrderResponse>
{
    new(1, "A-1", 2, OrderStatus.Paid),
    new(2, "B-7", 1, OrderStatus.New),
};
app.MapGet("/orders", () => orders);
app.MapGet("/orders/{id:int}", (int id) =>
    orders.FirstOrDefault(o => o.Id == id) is { } order ? Results.Ok(order) : Results.NotFound());
app.Run();

public enum OrderStatus { New, Paid, Shipped, Cancelled }
public sealed record OrderResponse(int Id, string Sku, int Quantity, OrderStatus Status);

[JsonSourceGenerationOptions(UseStringEnumConverter = true)]
[JsonSerializable(typeof(List<OrderResponse>))]
internal partial class OrdersJson : JsonSerializerContext;
```

```console
$ cd aotapi/Orders.AotApi
$ dotnet publish -r linux-x64 -o ../out -v q
$ ls ../out
Orders.AotApi
Orders.AotApi.dbg
Orders.AotApi.staticwebassets.endpoints.json
$ du -h --apparent-size ../out/Orders.AotApi | cut -f1
9.4M
$ ASPNETCORE_URLS=http://127.0.0.1:50420 ../out/Orders.AotApi &
$ curl -s http://127.0.0.1:50420/orders
[{"id":1,"sku":"A-1","quantity":2,"status":"Paid"},{"id":2,"sku":"B-7","quantity":1,"status":"New"}]
$ curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:50420/orders/99
404
$ ps -o rss= -C Orders.AotApi | awk '{printf "%d MB resident\n", $1/1024}'
<any> MB resident
```

The whole web server is a single native file of about 9.4 MB (plus a 24 MB `.dbg` symbol file you keep for debugging crash dumps but do not deploy, and a tiny static-web-assets manifest), and it used about 19 MB of memory after serving two requests on the test machine. `CreateSlimBuilder` leaves out features that are expensive or incompatible with AOT (HTTPS configuration from `appsettings`, some logging providers, MVC controllers — which do not support Native AOT at all). See [guide 07](07-aspnet-core.md) for the minimal API side.


## 19. Container images

### 19.1 `dotnet publish /t:PublishContainer`: no Dockerfile needed

Since .NET 8 the SDK can build an OCI container image directly: it publishes the app, picks a base image from Microsoft's registry, adds the published files as a layer, and pushes the result to the local Docker (or Podman) daemon or to a remote registry. No Dockerfile, no Docker build context, and it even works on a machine without Docker when you push to a registry or write a tarball.

```xml
<!-- file: containers/Orders.Api/Orders.Api.csproj -->
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <ContainerRepository>guide04/orders-api</ContainerRepository>
    <ContainerImageTags>1.0.0;latest</ContainerImageTags>
  </PropertyGroup>
  <ItemGroup>
    <ContainerLabel Include="org.opencontainers.image.source" Value="https://github.com/example/orders" />
    <ContainerEnvironmentVariable Include="ORDERS__REGION" Value="eu-west" />
  </ItemGroup>
</Project>
```

```csharp
// file: containers/Orders.Api/Program.cs
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/health", () => "ok");
app.MapGet("/whoami", () => new
{
    user = Environment.UserName,
    os = System.Runtime.InteropServices.RuntimeInformation.OSDescription.Split(' ')[0],
    region = app.Configuration["ORDERS:REGION"],
    culture = System.Globalization.CultureInfo.GetCultureInfo("de-DE").DisplayName
});
app.Run();
```

```console
$ cd containers/Orders.Api
$ dotnet publish /t:PublishContainer 2>&1 | grep -E "Building image|Pushed image"
  Building image 'guide04/orders-api' with tags '1.0.0,latest' on top of base image 'mcr.microsoft.com/dotnet/aspnet:11.0'.
  Pushed image 'guide04/orders-api:1.0.0, latest' to local registry via 'Docker'.
$ docker image inspect guide04/orders-api:1.0.0 --format '{{.Config.User}} {{json .Config.ExposedPorts}} {{.Config.WorkingDir}} {{json .Config.Entrypoint}}'
1654 {"8080/tcp":{}} /app/ ["dotnet","/app/Orders.Api.dll"]
$ docker run -d --rm --name guide04-api -p 127.0.0.1:50430:8080 guide04/orders-api:1.0.0 > /dev/null
$ curl -s http://127.0.0.1:50430/whoami
{"user":"app","os":"Ubuntu","region":"eu-west","culture":"German (Germany)"}
$ docker stop guide04-api > /dev/null
```

Defaults worth knowing (all can be overridden with properties):

| Aspect | Default | Property |
|---|---|---|
| Base image | `mcr.microsoft.com/dotnet/aspnet:11.0` for web apps, `runtime:11.0` for console apps, `runtime-deps:11.0` for self-contained/AOT apps; tag from the TFM | `ContainerBaseImage`, or `ContainerFamily` to pick a variant |
| Distribution | **Ubuntu 26.04 "resolute"** for .NET 11 (Ubuntu 24.04 "noble" for .NET 10; Debian images were dropped with .NET 10) | `ContainerFamily` (`resolute-chiseled`, `alpine`, `azurelinux3.0`...) |
| User | **Non-root** user `app` (UID 1654, also exposed as the env var `APP_UID`) | `ContainerUser` (`root` to opt out — don't) |
| Port | 8080 (`ASPNETCORE_HTTP_PORTS=8080` in the base image), exposed automatically | `ContainerPort` items |
| Working directory | `/app` | `ContainerWorkingDirectory` |
| Repository / tags | Assembly name (lower-cased) / `latest` | `ContainerRepository`, `ContainerImageTag(s)` |
| Destination | Local Docker or Podman daemon | `ContainerRegistry` (e.g. `ghcr.io`), `ContainerArchiveOutputPath` (write a `.tar.gz`) |
| Architecture | The machine's | `ContainerRuntimeIdentifier(s)` (several RIDs → a multi-arch image index) |

Port 8080 and the non-root user are deliberate: an unprivileged user cannot bind ports below 1024, and running as root inside a container makes container escapes more dangerous. Kubernetes `runAsNonRoot: true` policies work out of the box.

### 19.2 Smaller and safer: chiseled images

**Chiseled** Ubuntu images contain only the files needed to run .NET: no shell, no package manager, non-root by default. Less software means fewer CVEs to patch and a smaller attack surface (an attacker who gets code execution has no `sh`, `curl` or `apt`). Choose them with `ContainerFamily`:

```console
$ cd containers/Orders.Api
$ dotnet publish /t:PublishContainer -p:ContainerFamily=resolute-chiseled -p:ContainerImageTags=chiseled 2>&1 | grep -o "on top of base image '[^']*'"
on top of base image 'mcr.microsoft.com/dotnet/aspnet:11.0-resolute-chiseled-extra'
$ dotnet publish /t:PublishContainer -p:ContainerFamily=resolute-chiseled -p:ContainerImageTags=chiseled-invariant -p:InvariantGlobalization=true 2>&1 | grep -o "on top of base image '[^']*'"
on top of base image 'mcr.microsoft.com/dotnet/aspnet:11.0-resolute-chiseled'
$ docker images guide04/orders-api --format '{{.Tag}} {{.Size}}' | sort
1.0.0 390MB
chiseled 250MB
chiseled-invariant 189MB
latest 390MB
```

The SDK picked **`-chiseled-extra`** in the first case: the `extra` variant adds the ICU and time-zone data that the app needs, because it does not declare `InvariantGlobalization`. With invariant globalization it used the plain chiseled image. On the test machine the sizes were: full Ubuntu image 390 MB, chiseled-extra 250 MB, chiseled 189 MB (the `docker images` sizes above include all layers, uncompressed). But remember the trade-off from section [8.3](#83-important-properties): our `/whoami` endpoint calls `GetCultureInfo("de-DE")`, which works in the `extra` image and throws in the invariant one:

```console
$ docker run -d --rm --name guide04-inv -p 127.0.0.1:50431:8080 guide04/orders-api:chiseled-invariant > /dev/null
$ curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:50431/whoami
500
$ curl -s http://127.0.0.1:50431/health
ok
$ docker stop guide04-inv > /dev/null
```

There is no shell to debug with in a chiseled container; use `docker logs`, `docker cp` and the `dotnet-monitor` / diagnostics sidecar approach, or temporarily run the non-chiseled image.

For **Native AOT** and trimmed self-contained apps the SDK chooses a `runtime-deps` image (no .NET runtime inside, only the native dependencies) and a chiseled variant by default. With the 11.0.100 SDK that default is broken:

```console
$ cd aotapi/Orders.AotApi
$ dotnet publish /t:PublishContainer -r linux-x64 -p:ContainerRepository=guide04/orders-aot 2>&1 | grep -o "error CONTAINER1015: .*registry ''"
error CONTAINER1015: Unable to access the repository 'dotnet/runtime-deps' at tag '11.0-noble-chiseled' in the registry ''
```

The SDK's inference still uses the .NET 10 codename `noble` for the chiseled AOT image, but .NET 11 images exist only for `resolute` (Ubuntu 26.04). Until a fixed SDK ships, name the family explicitly:

```console
$ cd aotapi/Orders.AotApi
$ dotnet publish /t:PublishContainer -r linux-x64 -p:ContainerRepository=guide04/orders-aot -p:ContainerFamily=resolute-chiseled 2>&1 | grep -o "on top of base image '[^']*'"
on top of base image 'mcr.microsoft.com/dotnet/runtime-deps:11.0-resolute-chiseled'
$ docker images guide04/orders-aot --format '{{.Tag}} {{.Size}}'
latest 70.9MB
$ docker run -d --rm --name guide04-aot -p 127.0.0.1:50433:8080 guide04/orders-aot:latest > /dev/null
$ curl -s http://127.0.0.1:50433/orders/1
{"id":1,"sku":"A-1","quantity":2,"status":"Paid"}
$ docker stop guide04-aot > /dev/null
```

An AOT web API in a 71 MB image, against 390 MB for the default ASP.NET image. In your own projects, put `<ContainerFamily>resolute-chiseled</ContainerFamily>` in the project file rather than on the command line.

### 19.3 Dockerfiles: multi-stage builds

You still need a Dockerfile when the image needs extra OS packages, when your platform builds images from Dockerfiles only, or when you want the build itself to happen inside a container (reproducible toolchain). The standard pattern is a **multi-stage** build: compile in the large SDK image, copy only the publish output into the small runtime image.

```dockerfile
# file: containers/Orders.Api/Dockerfile
# syntax=docker/dockerfile:1

# ---- build stage: full SDK (~1 GB), never shipped ----
FROM mcr.microsoft.com/dotnet/sdk:11.0 AS build
WORKDIR /src

# Restore first, using only the project file, so this layer is cached
# until dependencies change (not on every source edit).
COPY Orders.Api.csproj ./
RUN dotnet restore

COPY . .
RUN dotnet publish -c Release -o /app --no-restore

# ---- runtime stage: small, non-root ----
FROM mcr.microsoft.com/dotnet/aspnet:11.0-resolute-chiseled-extra AS final
WORKDIR /app
COPY --from=build /app .
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "Orders.Api.dll"]
```

```text
# file: containers/Orders.Api/.dockerignore
bin/
obj/
Dockerfile
.dockerignore
```

```console
$ cd containers/Orders.Api
$ docker build -q -t guide04/orders-api:dockerfile . > /dev/null && echo built
built
$ docker run -d --rm --name guide04-df -p 127.0.0.1:50432:8080 guide04/orders-api:dockerfile > /dev/null
$ curl -s http://127.0.0.1:50432/health
ok
$ docker stop guide04-df > /dev/null
$ docker rmi -f guide04/orders-api:1.0.0 guide04/orders-api:latest guide04/orders-api:chiseled guide04/orders-api:chiseled-invariant guide04/orders-api:dockerfile guide04/orders-aot:latest > /dev/null && echo cleaned
cleaned
```

Dockerfile tips for .NET:

- **`.dockerignore` `bin/` and `obj/`**: copying a host `obj/project.assets.json` into the container breaks restore with confusing path errors.
- For a solution, copy all `*.csproj` files (and `Directory.Build.props`, `Directory.Packages.props`, `nuget.config`, `global.json`) before `dotnet restore`, then the sources.
- Cache NuGet packages across builds with BuildKit: `RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages dotnet restore`.
- Multi-architecture images: `FROM --platform=$BUILDPLATFORM mcr.microsoft.com/dotnet/sdk:11.0` and `dotnet publish -a $TARGETARCH`, so the SDK runs natively and cross-compiles (no slow emulation).
- Health checks: chiseled images have no `curl`; expose a health endpoint ([guide 06](06-hosting-di-config-logging.md)) and let the orchestrator probe it.
- Pin base images by digest (`aspnet:11.0@sha256:...`) for reproducibility, and rebuild regularly to pick up patches.

| | `dotnet publish /t:PublishContainer` | Dockerfile |
|---|---|---|
| Setup | A few MSBuild properties | A Dockerfile to maintain |
| Needs Docker to build | No (only to load the image locally) | Yes |
| Custom OS packages (`apt install`) | No (choose another base image) | Yes |
| Build inside a container | No (uses the host SDK) | Yes |
| Speed | Fast: no build context, reuses the host build | Slower on cold caches |


## 20. CI with GitHub Actions

A CI pipeline for a .NET repository does the same steps everywhere: install the SDK from `global.json`, restore (in locked mode), build with warnings as errors, test with results and coverage, pack or publish, and upload artifacts. The workflow below was **not run** by the test harness (it needs GitHub's runners), but every command in it appears, tested, elsewhere in this guide.

```yaml
# file: ci/.github/workflows/ci.yml
name: ci

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

env:
  DOTNET_NOLOGO: true
  DOTNET_CLI_TELEMETRY_OPTOUT: true
  CI: true                                  # our Directory.Build.props sets ContinuousIntegrationBuild from this

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0                    # full history: needed by MinVer/Nerdbank.GitVersioning and Source Link

      - uses: actions/setup-dotnet@v6
        with:
          global-json-file: global.json     # install exactly the SDK the repo asks for
          cache: true                       # cache ~/.nuget/packages, keyed on packages.lock.json
          cache-dependency-path: '**/packages.lock.json'

      - name: Restore
        run: dotnet restore --locked-mode

      - name: Tools
        run: dotnet tool restore

      - name: Format check
        run: dotnet format --verify-no-changes --no-restore

      - name: Build
        run: dotnet build --no-restore -c Release -warnaserror

      - name: Test
        run: dotnet test --no-build -c Release --logger trx --results-directory TestResults

      - name: Pack
        run: dotnet pack --no-build -c Release -o artifacts/packages

      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: test-results
          path: TestResults

      - uses: actions/upload-artifact@v4
        with:
          name: packages
          path: artifacts/packages
```

Notes:

- `actions/setup-dotnet@v6` with `global-json-file` installs the SDK version (and roll-forward policy) from your `global.json`, so local and CI builds match. Its `cache: true` option requires lock files (section [12.4](#124-lock-files)).
- Split **restore**, **build** and **test** with `--no-restore`/`--no-build`, so each step's log shows one kind of failure and nothing is done twice.
- `-warnaserror` makes CI stricter than local builds without annoying developers mid-refactoring. Many teams prefer `TreatWarningsAsErrors` everywhere instead.
- The `dotnet test` options depend on the test platform (VSTest or Microsoft.Testing.Platform); [guide 05](05-testing.md) covers TRX reports, coverage and the `global.json` test runner setting.
- Build a matrix (`strategy.matrix.os: [ubuntu-latest, windows-latest, macos-latest]`) for libraries that must work everywhere; services usually need only Linux.
- To publish a container from CI: `dotnet publish /t:PublishContainer -p:ContainerRegistry=ghcr.io -p:ContainerRepository=${{ github.repository }}` after `docker/login-action`.
- Azure DevOps (`UseDotNet@2` task), GitLab CI (`image: mcr.microsoft.com/dotnet/sdk:11.0`) and others run the same `dotnet` commands.

## 21. Diagnostics tools

When a running app is slow, uses too much memory, or hangs, four command-line tools from the `dotnet/diagnostics` repository attach to it through the runtime's **diagnostic port** (an IPC socket every .NET process opens, in `/tmp/dotnet-diagnostic-<pid>-*` on Linux). No restart, no special build, no debugger.

| Tool | Answers | Java equivalent |
|---|---|---|
| `dotnet-counters` | Live metrics: CPU, GC, allocation rate, thread pool, exceptions, HTTP requests | `jstat`, JMX + VisualVM |
| `dotnet-trace` | Where does the time go? CPU sampling and runtime events (`.nettrace`, viewable in PerfView, Visual Studio, speedscope.app) | Java Flight Recorder, async-profiler |
| `dotnet-dump` | Full process memory dump, and an analyzer (SOS commands) for heap and stack inspection | `jcmd GC.heap_dump` + `jhsdb`, Eclipse MAT |
| `dotnet-gcdump` | Lightweight managed-heap snapshot (object counts and sizes only) | `jmap -histo` |
| `dotnet-stack` | Managed stacks of all threads right now | `jstack` |

Install them as local tools so the versions are pinned in the repository (or use `dnx` for a one-off):

```console
$ mkdir -p diag && cd diag && dotnet new tool-manifest > /dev/null
$ cd diag
$ for t in dotnet-counters dotnet-trace dotnet-dump dotnet-gcdump; do dotnet tool install $t --version 10.0.750501 > /dev/null; done
$ dotnet tool list | awk 'NR>2 {print $1, $2}'
dotnet-counters 10.0.750501
dotnet-trace 10.0.750501
dotnet-dump 10.0.750501
dotnet-gcdump 10.0.750501
```

The tools are versioned independently (10.0.x at the time of writing) and work with any supported runtime, including .NET 11.

### 21.1 A target to diagnose

A deliberately wasteful program: it hashes random 64 KB buffers forever and keeps up to 2,000 of them alive.

```csharp
// file: diag/diagdemo.cs
#:property PublishAot=false
using System.Security.Cryptography;

var keep = new List<byte[]>();
Console.WriteLine($"diagdemo started, pid {Environment.ProcessId}");
while (true)
{
    Work.Hash(keep);
    if (keep.Count > 2_000) keep.RemoveRange(0, 1_000);
}

static class Work
{
    public static void Hash(List<byte[]> keep)
    {
        var data = new byte[64 * 1024];          // 64 KB: just below the 85,000-byte Large Object Heap threshold
        Random.Shared.NextBytes(data);
        keep.Add(SHA256.HashData(data));
        keep.Add(data);
    }
}
```

All the following commands run in one session against the same process. `--name diagdemo` finds the process by name (a file-based app's process is named after the file); `-p <pid>` works too.

```console
$ cd diag
$ dotnet build diagdemo.cs -v q > /dev/null
$ dotnet run diagdemo.cs --no-build > diagdemo.log &
$ sleep 3
$ dotnet counters ps | grep -c diagdemo
1
$ dotnet counters collect --name diagdemo --duration 00:00:00:05 --format csv -o counters.csv > /dev/null
$ cut -d, -f3 counters.csv | grep -E "^dotnet\.(gc\.heap\.total_allocated|gc\.collections|process\.cpu\.time|thread_pool\.thread\.count)" | sort -u
dotnet.gc.collections ({collection} / 1 sec)[gc.heap.generation=gen0]
dotnet.gc.collections ({collection} / 1 sec)[gc.heap.generation=gen1]
dotnet.gc.collections ({collection} / 1 sec)[gc.heap.generation=gen2]
dotnet.gc.heap.total_allocated (By / 1 sec)
dotnet.process.cpu.time (s / 1 sec)[cpu.mode=system]
dotnet.process.cpu.time (s / 1 sec)[cpu.mode=user]
dotnet.thread_pool.thread.count ({thread})
$ awk -F, '$3 ~ /total_allocated/ {sum += $5; n++} END {printf "allocation rate: %s MB/s\n", (sum/n > 100000000 ? "more than 100" : "less than 100")}' counters.csv
allocation rate: more than 100 MB/s
$ dotnet trace collect --name diagdemo --duration 00:00:00:05 -o diagdemo.nettrace > /dev/null
$ dotnet trace report diagdemo.nettrace topN -n 5 | grep -o "SHA256.HashData([^)]*)"
SHA256.HashData(unsigned int8[])
$ dotnet gcdump collect --name diagdemo -o diagdemo.gcdump > /dev/null
$ dotnet gcdump report diagdemo.gcdump | grep -m1 "System.Byte\[\]"
<any>System.Byte[] (Bytes > 10K)  [System.Private.CoreLib.dll]
$ dotnet dump collect --name diagdemo -o diagdemo.dmp > /dev/null
$ dotnet dump analyze diagdemo.dmp -c "clrstack" -c "exit" | grep -oE "(Work.Hash|Program.<Main>\\$)\([^)]*\)" | sort -u
Program.<Main>$(System.String[])
Work.Hash(System.Collections.Generic.List`1<Byte[]>)
$ du -m diagdemo.dmp | awk '{print ($1 > 100 ? "more than 100 MB" : "small")}'; rm diagdemo.dmp
more than 100 MB
```

What each step showed:

1. **`dotnet-counters`** (`monitor` for a live view in the terminal, `collect` to write CSV/JSON): the default `System.Runtime` meter reports allocation rate (`dotnet.gc.heap.total_allocated`), GC counts per generation, CPU time and thread-pool size. An allocation rate of hundreds of MB/s is the first sign of a GC-bound program. Add providers such as `--counters Microsoft.AspNetCore.Hosting,System.Net.Http` for request rates and HTTP client metrics.
2. **`dotnet-trace`** recorded CPU samples; `dotnet trace report ... topN` showed `SHA256.HashData` among the hottest methods, which matches the code. For real investigations, open the `.nettrace` in PerfView or Visual Studio, or add `--format Speedscope` and drop the JSON file on speedscope.app for a flame graph.
3. **`dotnet-gcdump`** gave a cheap histogram of the managed heap: `byte[]` dominates. A gcdump pauses the process only briefly and contains no data values, so it is reasonably safe in production.
4. **`dotnet-dump`** wrote a full core dump (hundreds of MB: it contains all memory, including secrets — handle it like a database backup), and `dotnet dump analyze` ran SOS commands on it: `clrstack` (managed stack of the current thread), `dumpheap -stat` (objects by type), and also `gcroot <address>` (why is this object alive?), `threads`, `pe` (print exception), `dumpasync` (async state machines).

The background process is stopped automatically at the end of the session. In a container, either include the tools in a debug image, or run them from a *sidecar* container that shares the `/tmp` volume (the diagnostic port is a file there); **`dotnet-monitor`** packages all of this as an HTTP API for Kubernetes. Set `DOTNET_EnableDiagnostics=0` to disable the diagnostic port entirely on hardened systems (it also disables debugging and these tools).

Profiling in depth (PerfView, allocation profiling, BenchmarkDotNet) is covered in [guide 10](10-performance-and-low-level.md); metrics and tracing with OpenTelemetry in [guide 06](06-hosting-di-config-logging.md) and [guide 09](09-distributed-systems-and-aspire.md).


## 22. Debugging

The debugger choices, and what they are allowed to do:

| Tool | Platforms | Debug engine | License notes |
|---|---|---|---|
| **Visual Studio 2026** | Windows | Visual Studio debugger | Community free for individuals, open source and small teams; Professional/Enterprise otherwise. The richest feature set: hot reload, IntelliTrace (Enterprise), memory and CPU profilers, parallel stacks |
| **VS Code + C# Dev Kit** | Windows, Linux, macOS | `vsdbg` (Microsoft) | C# Dev Kit uses a Community license: free for individuals, open source, academia and commercial teams of up to 5 people; larger teams need a Visual Studio subscription. The plain **C# extension** (no Dev Kit) is enough for debugging |
| **JetBrains Rider** | Windows, Linux, macOS | JetBrains' own debugger | Free for non-commercial use since October 2024; paid for commercial work |
| **netcoredbg** | Linux, macOS, Windows | Samsung's open-source (MIT) engine | For editors that cannot use `vsdbg` (VSCodium, Neovim/Emacs via DAP, Eclipse Theia) |

**`vsdbg` may only be used with Microsoft products** (Visual Studio, Visual Studio Code from Microsoft). That is why open-source VS Code builds such as VSCodium and other DAP clients use **netcoredbg** instead.

### 22.1 VS Code configuration

With C# Dev Kit, F5 on a project "just works" (it creates a configuration from the project). For a file-based app or a custom setup, a `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Orders.Api",
      "type": "coreclr",
      "request": "launch",
      "preLaunchTask": "build",
      "program": "${workspaceFolder}/src/Orders.Api/bin/Debug/net11.0/Orders.Api.dll",
      "cwd": "${workspaceFolder}/src/Orders.Api",
      "env": { "ASPNETCORE_ENVIRONMENT": "Development" },
      "justMyCode": true
    },
    {
      "name": "Attach to process",
      "type": "coreclr",
      "request": "attach",
      "processId": "${command:pickProcess}"
    }
  ]
}
```

(Not run: it needs the editor.) For a launch profile from `launchSettings.json`, Dev Kit uses `"type": "dotnet"` with `"projectPath"`.

### 22.2 Techniques that work in every debugger

- **Just My Code** (on by default) hides framework frames; turn it off and enable **Source Link** to step into NuGet packages and the .NET runtime itself (the PDBs are downloaded from symbol servers, the sources from GitHub — section [14](#14-authoring-and-packing-a-library)).
- **Exception settings**: break when an exception is *thrown*, not only when unhandled. Essential for "exception swallowed somewhere" bugs.
- **Conditional breakpoints**, **tracepoints** (log a message without stopping), **hit counts**.
- **Debug a running process**: attach by PID — locally, over SSH (VS and Rider support SSH attach), or into a container (VS Code's Dev Containers / Docker extension; Rider's Docker debugging).
- **Debug a crash after the fact**: collect a dump (`dotnet-dump collect`, or automatically on crash with `DOTNET_DbgEnableMiniDump=1` and `DOTNET_DbgMiniDumpType=4`), then open it in Visual Studio, Rider, or `dotnet dump analyze` (section [21](#21-diagnostics-tools)).
- **`System.Diagnostics.Debugger.Break()`** in code stops in an attached debugger; `Debugger.Launch()` asks to attach one (Windows).
- Release builds are optimized: locals can disappear and lines may be skipped. Debug the `Debug` configuration, or set `<Optimize>false</Optimize>` temporarily.

## 23. Environment variables

Environment variables configure the SDK, the host and the runtime. Variables for the runtime map to `runtimeconfig.json` settings (`DOTNET_gcServer` ⇔ `"System.GC.Server": true`); numeric GC values are **hexadecimal**.

| Variable | Affects | Meaning |
|---|---|---|
| `DOTNET_ROOT` (`DOTNET_ROOT_X64`, `_ARM64`...) | apphost | Where to find runtimes when not installed in the default location |
| `DOTNET_ROLL_FORWARD` | host | Runtime roll-forward policy (section [4.2](#42-which-runtime-runs-the-app)) |
| `DOTNET_HOST_TRACE=1` | host | Explain how the host chose SDK/runtime (was `COREHOST_TRACE` before .NET 10) |
| `DOTNET_CLI_TELEMETRY_OPTOUT=1` | SDK | No usage telemetry |
| `DOTNET_NOLOGO=1` | SDK | Hide the first-run banner |
| `DOTNET_CLI_UI_LANGUAGE=en` | SDK | Language of CLI messages (useful on localized machines and when searching for errors) |
| `NUGET_PACKAGES` | SDK | Global packages folder location (CI caches) |
| `MSBUILDTERMINALLOGGER=off` | SDK | Classic build output |
| `DOTNET_ENVIRONMENT` / `ASPNETCORE_ENVIRONMENT` | App (host builder) | `Development`, `Staging`, `Production` (default): picks `appsettings.{Env}.json`, enables user secrets in Development ([guide 06](06-hosting-di-config-logging.md)) |
| `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` | runtime | Invariant culture mode (section [8.3](#83-important-properties)) |
| `DOTNET_gcServer=1` | runtime | Server GC: one heap per core, higher throughput, more memory |
| `DOTNET_GCHeapHardLimit=0x20000000` | runtime | Cap the GC heap (here 512 MB, hex) |
| `DOTNET_GCHeapHardLimitPercent=0x4B` | runtime | Cap as a percentage of the memory limit (hex: 0x4B = 75 %) |
| `DOTNET_TieredCompilation=0`, `DOTNET_TieredPGO=0`, `DOTNET_ReadyToRun=0` | runtime | JIT behavior switches (diagnostics and benchmarking, rarely in production) |
| `DOTNET_EnableDiagnostics=0` | runtime | Disable the diagnostic port, debugger and profiler attach |
| `DOTNET_DbgEnableMiniDump=1` | runtime | Write a dump when the process crashes |

Configuration-system variables use `__` (double underscore) as the section separator: `ConnectionStrings__orders=Host=db` becomes `ConnectionStrings:orders` ([guide 06](06-hosting-di-config-logging.md)). The `COMPlus_` prefix is the old name for `DOTNET_` runtime settings; it still works but is documented as legacy.

A program that shows what the runtime actually picked up:

```csharp
// file: envdemo/env.cs
#:property PublishAot=false
using System.Runtime;

Console.WriteLine($"Server GC:        {GCSettings.IsServerGC}");
Console.WriteLine($"Heap hard limit:  {GC.GetGCMemoryInfo().TotalAvailableMemoryBytes / (1024 * 1024)} MB available to the GC");
Console.WriteLine($"Environment:      {Environment.GetEnvironmentVariable("DOTNET_ENVIRONMENT") ?? "(not set: Production)"}");
```

```console
$ cd envdemo
$ dotnet run env.cs | head -1
Server GC:        False
$ DOTNET_gcServer=1 DOTNET_GCHeapHardLimit=0x20000000 DOTNET_ENVIRONMENT=Staging dotnet run env.cs
Server GC:        True
Heap hard limit:  512 MB available to the GC
Environment:      Staging
```

Note that `dotnet run` passes the variables through to the app. In containers, the same settings come from `ENV` lines or Kubernetes `env:`; the GC also respects the container's memory limit automatically (it treats the cgroup limit as the machine's memory).


## 24. Coming from Java: Maven/Gradle and MSBuild/NuGet

| Java (Maven / Gradle) | .NET | Notes |
|---|---|---|
| JDK | .NET SDK | Includes compilers, build engine, package manager, test runner |
| JRE | .NET runtime / shared framework | Several versions side by side; chosen per app via `runtimeconfig.json` |
| `sdkman`, `.sdkmanrc`, Gradle toolchains | `global.json` | Pins the SDK; runtimes are separate |
| `pom.xml` / `build.gradle.kts` | `.csproj` (MSBuild XML) | No source-folder config; all `*.cs` files compile |
| Parent POM, convention plugins | `Directory.Build.props` / `.targets` | Imported automatically from parent folders |
| `<dependencyManagement>`, BOM, version catalog | `Directory.Packages.props` (Central Package Management) | `PackageVersion` items |
| Maven Central | nuget.org | |
| `~/.m2/repository`, Gradle cache | `~/.nuget/packages` | One global packages folder |
| `settings.xml` mirrors/repositories | `nuget.config` (`packageSources`, `packageSourceMapping`) | Hierarchical, per folder |
| `groupId:artifactId:version` | `PackageId` + `Version` | No group concept; prefixes such as `Microsoft.` can be reserved on nuget.org |
| `<scope>test</scope>` | Separate test project | Test code never lives in the production project |
| `<scope>provided</scope>`, `compileOnly` | `PrivateAssets="all"`, `ExcludeAssets="runtime"` | |
| `<optional>true</optional>` | `PrivateAssets="all"` | |
| Nearest-wins / highest-wins conflict resolution | Lowest applicable version, direct dependency wins, NU1605 on downgrade | Section [12.1](#121-how-restore-works) |
| `mvn dependency:tree`, `gradle dependencyInsight` | `dotnet package list --include-transitive`, `dotnet nuget why` | |
| Gradle dependency locking | `packages.lock.json` + `--locked-mode` | |
| OWASP dependency-check | Built-in NuGet audit (NU1901–NU1904) | Runs on every restore |
| Multi-module build (`<modules>`, `settings.gradle`) | Solution (`.slnx`) + `ProjectReference` | Build order from references |
| Maven phases / Gradle tasks | MSBuild targets (`BeforeTargets`, `AfterTargets`) | |
| `mvn package` → jar | `dotnet build` → DLL; `dotnet pack` → `.nupkg` | |
| Shaded / fat jar | Single-file publish | |
| `jlink` custom runtime | Self-contained + trimming | |
| GraalVM `native-image` | Native AOT (`PublishAot`) | Similar constraints (closed world, reflection config) |
| Jib (`jib:dockerBuild`) | `dotnet publish /t:PublishContainer` | No Dockerfile, no daemon needed for registries |
| `java App.java` (JEP 330), jbang | File-based apps (`dotnet run app.cs`), `#:package` | |
| Maven wrapper (`mvnw`) | `global.json` + `dotnet-install` script | No wrapper script in the repository by convention |
| Maven plugins as CLI (`mvn versions:...`) | .NET tools (`dotnet tool`, `dnx`) | Manifest `dotnet-tools.json` |
| Checkstyle, SpotBugs, Error Prone | Roslyn analyzers (`CA`, `IDE`), `.editorconfig` | Run inside the compiler |
| Spotless / google-java-format | `dotnet format`, CSharpier | |
| `jcmd`, `jstat`, JFR, `jmap`, `jstack` | `dotnet-counters`, `dotnet-trace`, `dotnet-gcdump`, `dotnet-dump`, `dotnet-stack` | Section [21](#21-diagnostics-tools) |
| `-Xmx`, `-XX:+UseG1GC` | `DOTNET_GCHeapHardLimit`, `DOTNET_gcServer` / `runtimeconfig.json` | Section [23](#23-environment-variables) |
| JDWP remote debugging | Attach to process (VS, Rider, `vsdbg`/netcoredbg over SSH) | |

The same orders service is built with Maven and Gradle in [Java guide 03](../java/03-build-tools-maven-gradle.md).

## 25. Legacy you will still see

| You see | It is | Today |
|---|---|---|
| `<Project ToolsVersion="15.0" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">` with hundreds of lines and every `.cs` file listed in `<Compile Include>` | Old-style (non-SDK) project, usually .NET Framework | Convert to SDK-style (`upgrade-assistant`, or by hand); SDK-style projects can target `net48` too |
| `packages.config` + a `packages/` folder in the repository | NuGet's old per-solution package model | `PackageReference` (Visual Studio can migrate) |
| `.nuspec` files next to projects, `nuget.exe pack` | Hand-written package manifests | Package properties in the `.csproj`, `dotnet pack` |
| `AssemblyInfo.cs` with `[assembly: AssemblyVersion(...)]` | Manual assembly attributes | Generated from project properties (`GenerateAssemblyInfo`, on by default); duplicates cause CS0579 |
| `project.json`, `*.xproj` | .NET Core 1.0 preview project system | Gone since 2017 |
| `.sln` files with GUID soup | Old solution format | `dotnet sln migrate` → `.slnx` |
| `netcoreapp3.1`, `net5.0`... `net7.0`, `net9.0` targets | Out-of-support frameworks | Retarget to `net10.0` or `net11.0` |
| `dotnet add package`, `dotnet list package` | Verb-first CLI forms | Still work; noun-first `dotnet package add/list` since .NET 10 |
| `COMPlus_gcServer=1` | Old runtime setting prefix | `DOTNET_gcServer=1` |
| `<RuntimeIdentifier>ubuntu.20.04-x64</RuntimeIdentifier>` | Distro-specific RIDs | Portable RIDs (`linux-x64`) since .NET 8 |
| `mcr.microsoft.com/dotnet/aspnet:6.0-bullseye-slim`, images running as root, port 80 | Debian-based, root containers | Ubuntu (resolute/noble) or chiseled, non-root, port 8080 |
| `Microsoft.SourceLink.GitHub` package in every project | Source Link before .NET 8 | Built into the SDK |
| `.config/dotnet-tools.json` | Tool manifest location before .NET 10 | Still found; new manifests are created at the root |

## 26. Best practices

1. **Pin the SDK** with `global.json` (`rollForward: latestFeature` or `latestPatch`) and install it in CI with `setup-dotnet`'s `global-json-file`.
2. **Centralize**: `Directory.Build.props` for shared properties, `Directory.Packages.props` for versions, `.editorconfig` for style, one `nuget.config` with `<clear/>` and package source mapping.
3. **Make builds strict and reproducible**: `Nullable=enable`, `TreatWarningsAsErrors` (at least in CI), lock files with `--locked-mode`, `ContinuousIntegrationBuild=true` in CI, no floating versions.
4. **Keep the supply chain clean**: leave NuGet audit on, promote NU1903/NU1904 to errors, enable transitive pinning to patch vulnerable transitive packages, remove pruned (NU1510) references.
5. **Use local tools** with a committed `dotnet-tools.json`; `dotnet tool restore` in CI.
6. **Prefer file-based apps for scripts**, kept outside the project tree, and convert them with `dotnet project convert` when they grow.
7. **Choose a publish model deliberately**: framework-dependent in an `aspnet` container for most services; chiseled images; Native AOT when startup and memory matter and your dependencies support it; measure size *and* startup.
8. **Run as non-root** in containers (the default) and keep base images patched; self-contained apps must be rebuilt on every .NET patch.
9. **Use binary logs** (`-bl`) instead of guessing when a build misbehaves.
10. **Treat dumps and binlogs as sensitive**: they contain environment variables, secrets in memory and file paths.

## 27. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Reflection-based JSON in a file-based app (`PublishAot=true` default) | `InvalidOperationException: Reflection-based serialization has been disabled`, or HTTP 500 with `NotSupportedException: JsonTypeInfo metadata ... was not provided` in a minimal API | Add `#:property PublishAot=false`, or use a `JsonSerializerContext` and named types |
| Shebang not on the first line | `error CS9378: '#!' must be the first characters on the first line of the file` | Move `#!` to line 1, LF line endings, no BOM |
| Multi-file file-based app without shebang | `warning CA2266` | Add `#!/usr/bin/env dotnet` as line 1 of the entry file |
| File-based app inside a project folder, or under a `Directory.Build.props` | Unexpected warnings-as-errors, wrong properties, cached builds not refreshing | Keep scripts in a separate folder with its own props; `dotnet clean app.cs` |
| Build of a file-based app interrupted | Every later build fails with a strange error (e.g. `DefineStaticWebAssets` JSON error) even after `dotnet clean app.cs` | Delete `~/.local/share/dotnet/runfile/<app>-<hash>` |
| Version range in `PackageReference` | `[1.0,2.0)` resolves to 1.0.0, not the newest 1.x | Specify the minimum you want; use floating versions only with lock files |
| Changed a package version, app crashes with "Could not load file or assembly ... Version=X" | Stale DLL in `bin/` (same size and timestamp) | Delete `bin/` and `obj/`, rebuild |
| Two NuGet sources without source mapping | NU1507 warning; risk of dependency confusion | `packageSourceMapping` in `nuget.config` |
| `Version=` on `PackageReference` with CPM enabled | NU1008 error | Move versions to `Directory.Packages.props`; use `VersionOverride` for exceptions |
| Direct reference to a framework-provided package (`System.Text.Json` in `net11.0`) | NU1510 warning; possibly an old vulnerable version pinned | Remove the reference |
| Multi-targeted project queried with `-getProperty` | Framework-specific properties are empty | Add `-p:TargetFramework=net11.0` |
| `TreatWarningsAsErrors` after an SDK upgrade | New CA warnings break the build | Pin `AnalysisLevel` to a version; upgrade it deliberately |
| Trimming without checking warnings | Trimmed app throws `TypeLoadException`/`MissingMethodException`/"type not found" in production | Treat IL2xxx warnings as errors; fix with source generators or factories; check on a *clean* publish (incremental publishes skip the warnings) |
| Trimmed single-file app starts slowly | Startup 3× slower than untrimmed | Add `PublishReadyToRun=true`, or use Native AOT |
| AOT container with the 11.0.100 SDK | `CONTAINER1015 ... tag '11.0-noble-chiseled'` | Set `ContainerFamily=resolute-chiseled` (or `ContainerBaseImage`) |
| `InvariantGlobalization=true` / chiseled non-extra image | `CultureNotFoundException` at runtime | Keep ICU (`-extra` image) if you format for specific cultures |
| `dotnet publish -o out` on a solution | Projects overwrite each other's files in one folder (warning NETSDK1194) | Publish each app project separately, or use `UseArtifactsOutput` |
| `global.json` pins an SDK that is not installed | Every command fails with "A compatible .NET SDK was not found" | Install it, or relax `rollForward`; add an `errorMessage` that says how |
| `net10.0` app on a machine with only .NET 11 | "You must install or update .NET to run this application" | Install the 10.0 runtime, retarget, or `RollForward=Major` for tools |
| Self-contained deployment never updated | Known runtime CVEs in production | Rebuild and redeploy on every Patch Tuesday, or go framework-dependent |
| A local tool reinstalled after its package folder moved | `Run "dotnet tool restore"` even right after a successful restore | Delete the stale entry in `~/.dotnet/toolResolverCache/1/<package-id>` |
| Copying host `bin/obj` into a Docker build | Restore errors about missing paths | `.dockerignore` `bin/` and `obj/` |
| Mixing Microsoft and distribution packages on Linux | SDK or runtime "not found" depending on how `dotnet` is started | Use one source of packages |

## 28. Cheat sheet

```console
$ # skip-test
# --- SDK & runtimes ---
dotnet --info | --list-sdks | --list-runtimes | --version
dotnet sdk check
dotnet new globaljson --sdk-version 11.0.100 --roll-forward latestFeature

# --- create ---
dotnet new list | dotnet new console -o App | dotnet new sln -n Shop
dotnet sln add src/App | dotnet sln migrate          # .sln -> .slnx
dotnet reference add ../Lib --project src/App
dotnet package add Serilog --version 4.4.2 [--project p] [--file app.cs]
dotnet new gitignore | editorconfig | buildprops | packagesprops | nugetconfig | tool-manifest

# --- file-based apps ---
dotnet app.cs [-- args] | dotnet run app.cs | echo 'code' | dotnet run -
#:package Name@1.2.3   #:sdk Microsoft.NET.Sdk.Web   #:property Name=Value
#:project ../Lib       #:ref ./lib.cs                #:include helpers/*.cs
dotnet build app.cs | dotnet publish app.cs | dotnet pack app.cs | dotnet clean file-based-apps
dotnet project convert app.cs

# --- build & run ---
dotnet build [-c Release] [-f net10.0] [-v q] [-bl] [-p:Prop=Value] [-warnaserror]
dotnet run [--project p] [-f tfm] [--launch-profile x] [-- args]
dotnet watch [run|test]
dotnet msbuild -getProperty:Version -getItem:Compile -pp:full.xml
dotnet msbuild msbuild.binlog -v:diag              # replay a binlog
dotnet build-server shutdown

# --- packages ---
dotnet restore [--locked-mode] [--force-evaluate]
dotnet package list [--include-transitive] [--vulnerable] [--outdated] [--deprecated]
dotnet package update --vulnerable
dotnet nuget why <PackageId>
dotnet pack -c Release -o out [-p:Version=1.2.3]
dotnet nuget push out/*.nupkg --source <url> --api-key <key>

# --- quality ---
dotnet format [--verify-no-changes] | dotnet format whitespace|style|analyzers
dotnet test   (see guide 05)

# --- publish ---
dotnet publish [-r linux-x64] [--sc] [-p:PublishSingleFile=true] [-p:PublishTrimmed=true]
               [-p:PublishReadyToRun=true] [-p:PublishAot=true] [-o dir]
dotnet publish /t:PublishContainer [-p:ContainerFamily=resolute-chiseled] [-p:ContainerRepository=x]
               [-p:ContainerImageTags='1.0;latest'] [-p:ContainerRegistry=ghcr.io]

# --- tools & diagnostics ---
dotnet tool install <id> [-g] | dotnet tool restore | dotnet tool list | dnx <id>
dotnet-counters monitor|collect -n app     dotnet-trace collect -n app --format Speedscope
dotnet-gcdump collect -n app               dotnet-dump collect -n app; dotnet-dump analyze f.dmp
dotnet dev-certs https --trust             dotnet user-secrets set K V [--file app.cs]
```

Key project properties:

```xml
<PropertyGroup>
  <TargetFramework>net11.0</TargetFramework>            <!-- or TargetFrameworks: net11.0;net10.0 -->
  <Nullable>enable</Nullable>
  <ImplicitUsings>enable</ImplicitUsings>
  <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  <AnalysisLevel>latest-recommended</AnalysisLevel>
  <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
  <InvariantGlobalization>true</InvariantGlobalization>
  <UseArtifactsOutput>true</UseArtifactsOutput>
  <RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>
  <PublishAot>true</PublishAot>                         <!-- or PublishTrimmed / PublishSingleFile / PublishReadyToRun -->
  <ContainerFamily>resolute-chiseled</ContainerFamily>
</PropertyGroup>
```

## 29. Official references

- .NET SDK and CLI overview: https://learn.microsoft.com/dotnet/core/tools/
- File-based apps: https://learn.microsoft.com/dotnet/core/sdk/file-based-apps
- Install .NET (Windows, Linux, macOS) and the dotnet-install script: https://learn.microsoft.com/dotnet/core/install/ , https://learn.microsoft.com/dotnet/core/tools/dotnet-install-script
- Support policy and release dates: https://dotnet.microsoft.com/platform/support/policy/dotnet-core , https://github.com/dotnet/core/blob/main/releases.md
- global.json: https://learn.microsoft.com/dotnet/core/tools/global-json
- Runtime roll-forward and runtimeconfig settings: https://learn.microsoft.com/dotnet/core/versions/selection , https://learn.microsoft.com/dotnet/core/runtime-config/
- Custom templates: https://learn.microsoft.com/dotnet/core/tools/custom-templates
- MSBuild: https://learn.microsoft.com/visualstudio/msbuild/msbuild , property functions: https://learn.microsoft.com/visualstudio/msbuild/property-functions
- MSBuild reference for .NET SDK projects: https://learn.microsoft.com/dotnet/core/project-sdk/msbuild-props
- Customize the build (Directory.Build.props): https://learn.microsoft.com/visualstudio/msbuild/customize-by-directory
- Binary logs and the Structured Log Viewer: https://msbuildlog.com/
- Artifacts output layout: https://learn.microsoft.com/dotnet/core/sdk/artifacts-output
- NuGet docs (PackageReference, versions, nuget.config, source mapping, lock files): https://learn.microsoft.com/nuget/
- Central Package Management: https://learn.microsoft.com/nuget/consume-packages/central-package-management
- NuGet audit: https://learn.microsoft.com/nuget/concepts/auditing-packages
- Package authoring best practices: https://learn.microsoft.com/nuget/create-packages/package-authoring-best-practices
- Source Link: https://github.com/dotnet/sourcelink , symbol packages: https://learn.microsoft.com/nuget/create-packages/symbol-packages-snupkg
- .NET tools: https://learn.microsoft.com/dotnet/core/tools/global-tools
- Code analysis (CA rules, AnalysisLevel, .editorconfig): https://learn.microsoft.com/dotnet/fundamentals/code-analysis/overview
- Deployment overview, single-file, ReadyToRun, trimming, Native AOT: https://learn.microsoft.com/dotnet/core/deploying/
- Containerize with the SDK: https://learn.microsoft.com/dotnet/core/containers/sdk-publish , configuration: https://learn.microsoft.com/dotnet/core/containers/publish-configuration
- .NET container images: https://github.com/dotnet/dotnet-docker
- GitHub Actions setup-dotnet: https://github.com/actions/setup-dotnet
- Diagnostics tools: https://learn.microsoft.com/dotnet/core/diagnostics/
- Environment variables: https://learn.microsoft.com/dotnet/core/tools/dotnet-environment-variables
- C# Dev Kit FAQ (licensing): https://code.visualstudio.com/docs/csharp/cs-dev-kit-faq , netcoredbg: https://github.com/Samsung/netcoredbg

