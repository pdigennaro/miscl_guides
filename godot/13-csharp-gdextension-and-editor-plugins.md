# C#, GDExtension and editor plugins

GDScript is the main language of this series, but Godot is built to be extended. This guide covers the three ways to go beyond it. **C#** is a second, fully supported scripting language (the .NET build of Godot). **GDExtension** loads native libraries written in C++, Rust or any language with a C interface, and registers new classes in the engine as if they were built in. **Editor plugins** and `@tool` scripts extend the Godot editor itself: custom nodes, docks, inspector widgets, importers and exporters, all written in GDScript (or C#).

GDScript itself is in [guide 03](03-gdscript.md). Exporting, the debugger and profilers in general are in [guide 14](14-export-debugging-performance-and-testing.md); the Godot editor's layout and the project files are in [guide 01](01-getting-started-and-editor.md). Threads, which matter for native code, are in [guide 12](12-networking-multiplayer-and-threads.md). The case study [Godot, explained through Burraco](../godot-guide-burraco.md) is a pure GDScript project and does not use anything from this guide.

> **Every example was run.** Every file with a file marker on its first line (`# file:` for GDScript, shell, TOML and Python, `; file:` for `project.godot`, `.tscn`, `.cfg` and `.gdextension`, `// file:` for C#, C++ and Rust, `<!-- file: -->` for `.csproj`) was written to disk and used by the `console` blocks that follow it, which show the real commands and their real output. Versions (December 2026): Godot **4.8-stable** (`godot`, standard build, and `godot-mono`, the .NET build), .NET SDK 10.0.404 and 11.0.100, `Godot.NET.Sdk` 4.8.0, godot-cpp pinned to commit `7d69bf2` (its sync with 4.8-stable), GCC 16.2, SCons 4.11, Rust 1.100.1 with the `godot` crate 0.5.6, all on x86-64 Linux. In outputs, `<any>` marks text that changes from run to run (timings, object IDs, process IDs), and a line `...` stands for lines left out (mostly the headless editor's progress messages). Clicking in the editor cannot be scripted; those steps are described precisely in prose and are not run, but wherever the same thing can be done in code, it was.

## Table of Contents

1. [Beyond GDScript: the options](#1-beyond-gdscript-the-options)
2. [C#: installing and creating a project](#2-c-installing-and-creating-a-project)
3. [C# scripts: partial classes, source generators and the life cycle](#3-c-scripts-partial-classes-source-generators-and-the-life-cycle)
4. [Exports, global classes and tool scripts in C#](#4-exports-global-classes-and-tool-scripts-in-c)
5. [Signals in C#](#5-signals-in-c)
6. [Variant, marshalling and collections](#6-variant-marshalling-and-collections)
7. [`StringName` and `NodePath` caching](#7-stringname-and-nodepath-caching)
8. [`async`/`await` and `ToSignal`](#8-asyncawait-and-tosignal)
9. [`[IgnoreMember]` (new in 4.8)](#9-ignoremember-new-in-48)
10. [Mixing C# and GDScript](#10-mixing-c-and-gdscript)
11. [Exceptions, debugging, hot reload and NuGet](#11-exceptions-debugging-hot-reload-and-nuget)
12. [Exporting a C# project](#12-exporting-a-c-project)
13. [Performance: GDScript, C# and native code](#13-performance-gdscript-c-and-native-code)
14. [GDExtension: how native extensions work](#14-gdextension-how-native-extensions-work)
15. [A native class with godot-cpp](#15-a-native-class-with-godot-cpp)
16. [Rust with gdext](#16-rust-with-gdext)
17. [LibGodot: Godot as a library](#17-libgodot-godot-as-a-library)
18. [`@tool` scripts](#18-tool-scripts)
19. [`EditorScript`: one-off editor automation](#19-editorscript-one-off-editor-automation)
20. [`EditorPlugin` basics](#20-editorplugin-basics)
21. [Docks and the 4.8 dock system](#21-docks-and-the-48-dock-system)
22. [Undo and redo in plugins](#22-undo-and-redo-in-plugins)
23. [Inspector plugins](#23-inspector-plugins)
24. [Import plugins](#24-import-plugins)
25. [Export plugins](#25-export-plugins)
26. [Scene post-import scripts](#26-scene-post-import-scripts)
27. [3D gizmo plugins](#27-3d-gizmo-plugins)
28. [`EditorInterface`, `EditorSettings` and `EditorFileSystem`](#28-editorinterface-editorsettings-and-editorfilesystem)
29. [`FuzzySearch` (new in 4.8)](#29-fuzzysearch-new-in-48)
30. [A complete plugin: level notes](#30-a-complete-plugin-level-notes)
31. [Legacy you will still see](#31-legacy-you-will-still-see)
32. [Common pitfalls](#32-common-pitfalls)
33. [Cheat sheet](#33-cheat-sheet)
34. [Official references](#34-official-references)

---

## 1. Beyond GDScript: the options

Godot's core is C++. Everything a script can touch (nodes, resources, servers) is a C++ class registered in **`ClassDB`**, the engine's type registry. A language reaches the engine through that registry: it looks up classes, methods and properties by name, and calls them through a uniform calling convention based on **`Variant`**, Godot's tagged union that can hold any engine value (`int`, `float`, `String`, `Vector2`, `Object`, `Array`, ...). The options differ in where their code runs and how they talk to `ClassDB`:

| | GDScript | C# (.NET build) | GDExtension (C++, Rust, ...) | Engine module (C++) |
|---|---|---|---|---|
| What it is | Godot's own interpreted language | .NET language, compiled to IL, JIT-compiled by the .NET runtime | Native shared library (`.so`, `.dll`, `.dylib`) loaded at startup | C++ compiled into the engine itself |
| Needs | nothing | the .NET build of Godot + .NET SDK 10 | a C++/Rust toolchain per target platform | rebuilding Godot from source |
| Edit-and-run cycle | instant (no build) | `dotnet build` (seconds) | compile and link (seconds to minutes) | rebuild the engine (minutes) |
| Speed of pure logic | slowest (bytecode VM, typed code helps) | fast (JIT, value types) | fastest (native) | fastest |
| Cost of calling engine APIs | low (native `Variant` calls) | marshalling between .NET and native | direct C calls through function pointers | none |
| Platforms | all | desktop, Android, iOS (no Web export yet) | all where you can compile the library | all |
| Ships as | text or bytecode in the PCK | .NET assemblies + runtime next to the game | one library per platform/architecture | part of the binary |
| Typical use | gameplay, UI, tools | gameplay in teams that know C#/.NET, using NuGet libraries | hot loops, wrapping C/C++/Rust libraries, new node types | engine changes that the extension API cannot express |

Some ground rules that hold for all of them:

- **All languages see the same classes.** A class registered by a GDExtension is used from GDScript exactly like `Node2D`. A C# class can call a GDScript method, and the other way round, by name.
- **Calls across a language boundary go through `Variant`.** Each crossing converts arguments to `Variant` and back. Inside one language this cost disappears, so the speed advantage of C# or C++ is largest in code that stays inside the language (math loops, data structures) and smallest in code that is mostly engine calls.
- **Editor plugins are usually GDScript**, because they run in the editor without a build step, work in every Godot build and are easy to share. C# editor plugins work too, but only in the .NET editor.
- **There is also `ScriptLanguageExtension`**, which lets a GDExtension add a whole new scripting language (community projects exist for Lua, JavaScript and others). It is out of scope here.

A rule of thumb: start in GDScript, measure, and move only the hot parts to C# or a GDExtension. Section [13](#13-performance-gdscript-c-and-native-code) measures the difference on this machine.

---

## 2. C#: installing and creating a project

### The .NET build of Godot

C# needs a different Godot download: **Godot Engine - .NET** (on godotengine.org the download is labeled ".NET"; the archive is called `Godot_v4.8-stable_mono_linux_x86_64.zip`, because the C# module is still named `mono` internally, from the time it used the Mono runtime). The archive contains the editor binary and a `GodotSharp/` folder next to it, which holds the C# API assemblies (`GodotSharp.dll`, `GodotSharpEditor.dll`), the editor tools and a few NuGet packages. **Keep the two together**: the editor looks for `GodotSharp/` in the folder of the real executable. A symbolic link to the binary works (the editor resolves the link), a copy of the binary somewhere else does not.

You also need the **.NET SDK**. Godot 4.8 requires **.NET 10** or newer (4.7 required .NET 8; this is a breaking change of 4.8, together with Visual Studio 2026 as the minimum Visual Studio version). Install it from https://dotnet.microsoft.com or your package manager, and check that `dotnet` is on `PATH`:

```console
$ godot-mono --version
4.8.stable.mono.official.6b1d9928d
$ dotnet --list-sdks
10.0.404 [<any>]
11.0.100 [<any>]
```

The .NET build runs GDScript projects too; you only need it if a project contains C#. An editor started from the standard build cannot open a project's C# scripts (they show up as plain text files and every node using them loses its script).

### The files of a C# project

A C# project is a normal Godot project plus three things:

| File | Purpose |
|---|---|
| `<Name>.csproj` | The MSBuild project. It uses the `Godot.NET.Sdk` SDK, which knows where Godot keeps build outputs and which Godot assemblies to reference. |
| `<Name>.sln` or `.slnx` | The solution that IDEs open. The editor's build button builds it. |
| `[dotnet]` section in `project.godot` | `project/assembly_name`: the name of the assembly Godot loads at startup. It must match the assembly the `.csproj` produces. |

Build outputs go to `.godot/mono/temp/bin/<Configuration>/` (the SDK moves `bin/` and `obj/` there), so the project folder stays clean and `.godot/` can still be ignored by version control.

**In the editor** you get all three automatically: create the project in the Project Manager with the .NET editor, then either attach a new script to a node and choose **C#** as the language in the *Attach Node Script* dialog, or use **Project > Tools > C# > Create C# solution**. The editor names the files after the project and adds a `RootNamespace` when the project name is not a valid C# identifier. Then **Build** (the hammer icon at the top right, or `Alt+B`) compiles, and **Run** (`F5`) builds first if needed.

**From the command line** you write the same files yourself. This is the project used in sections 2 to 13:

```ini
; file: csharp/project.godot
config_version=5

[application]
config/name="G13 CSharp"
run/main_scene="res://main.tscn"

[dotnet]
project/assembly_name="G13CSharp"
```

```xml
<!-- file: csharp/G13CSharp.csproj -->
<Project Sdk="Godot.NET.Sdk/4.8.0">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <EnableDynamicLoading>true</EnableDynamicLoading>
    <Nullable>enable</Nullable>
    <RootNamespace>G13CSharp</RootNamespace>
  </PropertyGroup>
</Project>
```

What each line does:

- `Sdk="Godot.NET.Sdk/4.8.0"`: the version **must match the editor** (4.8.0 for any 4.8 build). MSBuild downloads the SDK from NuGet (https://www.nuget.org/packages/Godot.NET.Sdk); the editor also ships the same packages in `GodotSharp/Tools/nupkgs/` and registers that folder as a local NuGet source, so it works offline. It pulls in `GodotSharp` (the API), `GodotSharpEditor` (editor API, only in the editor build configuration) and `Godot.SourceGenerators`.
- `TargetFramework net10.0`: 4.8's minimum. The editor's own template writes exactly this.
- `EnableDynamicLoading`: the game assembly is loaded by Godot into a .NET runtime hosted inside the engine process, not started as a program, and this property makes the build produce what such a plugin-style assembly needs. The editor template sets it too.
- `Nullable enable` is not in the editor template. It turns on C# nullable reference types, which catch many `null` mistakes at compile time; recommended.

The SDK defines three build configurations: `Debug` (used by the editor and when running from it), `ExportDebug` and `ExportRelease` (used by exports with and without *Export With Debug*). It also defines symbols you can test with `#if`: `GODOT`, `GODOT4`, `GODOT4_8`, `GODOT4_8_OR_GREATER` (and `..._OR_GREATER` for every earlier version), platform symbols such as `GODOT_LINUXBSD`, `GODOT_WINDOWS`, `GODOT_MACOS`, `GODOT_ANDROID`, `GODOT_IOS`, `GODOT_PC`, `GODOT_MOBILE`, `TOOLS` in the `Debug` (editor) configuration only, `DEBUG` in `Debug` and `ExportDebug`, and `GODOT_REAL_T_IS_DOUBLE` for double-precision engine builds.

A small runner scene: `Main` reads a demo name from the command line (everything after `--` is available as `OS.GetCmdlineUserArgs()`) and adds that class as a child. Each later demo is one class in its own file.

```ini
; file: csharp/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://Main.cs" id="1"]

[node name="Main" type="Node"]
script = ExtResource("1")
```

```csharp
// file: csharp/Main.cs
using System;
using Godot;

// Runs the demo named on the command line:
//   godot-mono --headless --path csharp -- Hello
public partial class Main : Node
{
    public override void _Ready()
    {
        string[] args = OS.GetCmdlineUserArgs();
        string name = args.Length > 0 ? args[0] : "Hello";
        Type? type = Type.GetType(name);
        if (type is null || !type.IsSubclassOf(typeof(Node)))
        {
            GD.PrintErr($"No demo called {name}");
            GetTree().Quit(1);
            return;
        }
        AddChild((Node)Activator.CreateInstance(type)!);
        // Watchdog: if a demo throws before it calls Quit(), stop after 10 s anyway.
        GetTree().CreateTimer(10).Timeout += () => GetTree().Quit(2);
    }
}
```

```csharp
// file: csharp/Hello.cs
using Godot;

public partial class Hello : Node
{
    public override void _Ready()
    {
        GD.Print("Hello from C#, Godot ", Engine.GetVersionInfo()["string"]);
        GD.Print(".NET runtime ", System.Environment.Version, ", my path ", GetPath());
        GetTree().Quit();
    }
}
```

### Building and running

Before the first build, running the project fails: Godot finds `Main.cs` but no compiled assembly that contains the class. (`--quit-after 10` stops the engine after 10 frames, because the failed script never calls `Quit()`.)

```console
$ godot-mono --headless --no-header --path csharp --quit-after 10
ERROR: Cannot instantiate C# script because the associated class could not be found. Script: 'res://Main.cs'. Make sure the script exists and contains a class definition with a name that matches the filename of the script exactly (it's case-sensitive).
   at: can_instantiate (modules/mono/csharp_script.cpp:2559)
```

The error text names the two rules that every C# script follows: **one class per file, and the class name equals the file name**, case included. Godot finds classes through a `[ScriptPath("res://Main.cs")]` attribute that the source generator adds only when the names match.

Build with the .NET CLI from the project folder (`-v q` keeps MSBuild quiet), then run:

```console
$ cd csharp
$ dotnet build -v q -nologo

Build succeeded.
    0 Warning(s)
    0 Error(s)

Time Elapsed <any>
$ godot-mono --headless --no-header --path . -- Hello
Hello from C#, Godot 4.8-stable (official)
.NET runtime 11.0.0, my path /root/Main/@Node@2
```

Two things in that output are worth a closer look:

- **The runtime is .NET 11, not 10.** The project targets `net10.0`, but the editor hosts the .NET runtime with the *roll forward to latest major* policy (see `GodotSharp/Api/Debug/GodotPlugins.runtimeconfig.json`), so it uses the newest runtime installed (this machine has 10.0.15 and 11.0.0). Exported games carry their own runtime and use exactly the version they were built against.
- **`@Node@2`** is an automatic name: nodes created with `new` and added without a name get a generated one. Give nodes a `Name` if paths matter.

Godot can also build for you: the editor's *Build* button, or `--build-solutions` from the command line, which opens the editor headless, builds and quits:

```console
$ godot-mono --headless --no-header --path csharp --build-solutions --quit-after 2
...
[   0% ] dotnet_build_project | Started Building .NET project... (1 steps)
...
[ DONE ] dotnet_build_project
...
```

### A solution file

IDEs open a solution, and the editor's *Build* button builds one, so create it too. Since .NET 10, `dotnet new sln` writes the XML **`.slnx`** format by default; Godot 4.8 accepts both `.sln` (what *Create C# solution* writes) and `.slnx`. Keep only one of them, or the editor complains about multiple solutions.

```console
$ cd csharp
$ dotnet new sln -n G13CSharp
The template "Solution File" was created successfully.

$ dotnet sln add G13CSharp.csproj
Project `G13CSharp.csproj` added to the solution.
$ cat G13CSharp.slnx
<Solution>
  <Project Path="G13CSharp.csproj" />
</Solution>
```

That solution knows only the standard `Debug` and `Release` configurations, but Godot builds `ExportDebug` and `ExportRelease` when it exports, and builds through the solution. The `.sln` written by the editor declares them; a hand-made solution must too, or exports fail with *MSB4126: The specified solution configuration "ExportRelease|Any CPU" is invalid*. The `.slnx` format is small enough to write by hand:

```xml
<!-- file: csharp/G13CSharp.slnx -->
<Solution>
  <Configurations>
    <BuildType Name="Debug" />
    <BuildType Name="ExportDebug" />
    <BuildType Name="ExportRelease" />
  </Configurations>
  <Project Path="G13CSharp.csproj" />
</Solution>
```

```console
$ cd csharp
$ dotnet build -c ExportRelease -v q -nologo | grep -E "rror\(s\)"
    0 Error(s)
$ ls .godot/mono/temp/bin
Debug
ExportRelease
```

With a solution and a project in the same folder, a plain `dotnet build` builds the solution (in the `Debug` configuration).

### Editor settings for .NET

In **Editor > Editor Settings > Dotnet** you choose the external editor (*Editor > External Editor*: Visual Studio, VS Code, Rider, ...; the editor then opens `.cs` files there) and build options. In **Project Settings > Dotnet** (enable *Advanced Settings*) you find `project/assembly_name` and `project/solution_directory` (for a solution kept in a subfolder).

---

## 3. C# scripts: partial classes, source generators and the life cycle

### Anatomy of a script

```csharp
// file: csharp/Lifecycle.cs
using Godot;

public partial class Lifecycle : Node
{
    private int _frames;

    public Lifecycle()
    {
        // Runs when the object is created: no tree, no children yet (like _init).
        GD.Print("constructor, inside tree: ", IsInsideTree());
    }

    public override void _EnterTree() => GD.Print("_EnterTree");

    public override void _Ready() => GD.Print("_Ready, parent: ", GetParent().Name);

    public override void _Process(double delta)
    {
        _frames++;
        if (_frames == 3)
        {
            GD.Print("_Process ran 3 times, delta is a ", delta.GetType().Name);
            QueueFree();
        }
    }

    public override void _ExitTree()
    {
        GD.Print("_ExitTree");
        GetTree().Quit();
    }

    public override void _Notification(int what)
    {
        if (what == NotificationPredelete)
            GD.Print("NOTIFICATION_PREDELETE");
    }
}
```

```console
$ cd csharp
$ dotnet build -v q -nologo | grep -E "error|rror\(s\)"
    0 Error(s)
$ godot-mono --headless --no-header --path . -- Lifecycle
constructor, inside tree: False
_EnterTree
_Ready, parent: Main
_Process ran 3 times, delta is a Double
NOTIFICATION_PREDELETE
_ExitTree
```

Note the last two lines: when a node that is still in the tree is deleted (`QueueFree()` deletes it at the end of the frame), it first receives `NOTIFICATION_PREDELETE`, and *then* it is removed from the tree, which calls `_ExitTree()`. So `_ExitTree` runs while the object is already being destroyed; do not start new work there.

The mapping from GDScript is mechanical:

| GDScript | C# |
|---|---|
| `extends Node` | `public partial class X : Node` |
| `func _ready() -> void:` | `public override void _Ready()` |
| `_process(delta: float)` | `_Process(double delta)` (Godot's `float` is a 64-bit `double`) |
| `_init()` | the constructor (must have a parameterless one if the editor or `new()` from GDScript creates it) |
| `snake_case` methods and properties | `PascalCase`: `get_node()` → `GetNode()`, `global_position` → `GlobalPosition` |
| constants `NOTIFICATION_READY` | `NotificationReady` |
| enums `Node.PROCESS_MODE_ALWAYS` | `Node.ProcessModeEnum.Always` |
| `print()`, `push_error()`, `push_warning()` | `GD.Print()`, `GD.PushError()`, `GD.PushWarning()` (`GD.PrintErr`, `GD.PrintRich`, `GD.PrintS`, `GD.PrintT` too) |
| global functions `randf()`, `lerp()`, `load()` | `GD.Randf()`, `Mathf.Lerp()`, `GD.Load<T>()` |
| `$Path` / `%Unique` | `GetNode<T>("Path")` / `GetNode<T>("%Unique")` |
| `preload()` | no equivalent: use `GD.Load<T>()` once and keep it in a field, or `[Export]` the resource |

### Why `partial`: the source generators

Every class that derives from `GodotObject` (directly or through `Node`, `Resource`, ...) **must be `partial`**. The reason is the **source generators** in `Godot.SourceGenerators`: at compile time they read your class and write a second part of it with the glue Godot needs. Without `partial`, the compiler refuses:

```csharp
// file: csharp-broken/NotPartial.cs
using Godot;

public class NotPartial : Node
{
}
```

The same project has a second mistake, a tool button in a class that is not a tool script (see `[ExportToolButton]` below):

```csharp
// file: csharp-broken/NoTool.cs
using Godot;

public partial class NoTool : Node
{
    [ExportToolButton("Reset")]
    public Callable ResetButton => Callable.From(() => GD.Print("reset"));
}
```

```xml
<!-- file: csharp-broken/Broken.csproj -->
<Project Sdk="Godot.NET.Sdk/4.8.0">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <EnableDynamicLoading>true</EnableDynamicLoading>
  </PropertyGroup>
</Project>
```

```console
$ cd csharp-broken
$ dotnet build -v q -nologo 2>&1 | grep -o "error GD[0-9]*: [^(\[]*" | sort -u
error GD0001: Missing partial modifier on declaration of type 'NotPartial' that derives from 'Godot.GodotObject'
error GD0108: The exported tool button 'NoTool.ResetButton' is not in a tool class
```

Both are **errors** reported by the Godot analyzers that come with the generators, with an ID you can look up in the docs (*C# diagnostics* page). Others: `GD0101` (exported member is static), `GD0102` (type not supported), `GD0103` (exported member is read-only), `GD0107` (a class that is not a `Node` exports a `Node`), `GD0201` (signal delegate name does not end with `EventHandler`).

The generated part contains:

- **`MethodName`, `PropertyName`, `SignalName`**: nested classes with one `static readonly StringName` per member, inheriting from the base class's lists (`Node.MethodName.QueueFree`, `MyNode.PropertyName.Speed`). Use them instead of strings (section [7](#7-stringname-and-nodepath-caching)).
- **Trampolines**: small static methods that convert `Variant` arguments to your C# types and call your method or property. This is how a GDScript `call("TakeDamage", 3)` reaches your code. In 4.8 they are registered as **function pointers** instead of a big `switch` on names (one of the 4.8 interop speedups).
- **Property and method lists** (`GetGodotPropertyList`, `GetGodotMethodList`): what the inspector shows and what `get_property_list()` returns.
- **Signal plumbing**: the `EmitSignal...` helpers and C# events for `[Signal]` delegates.
- **Serialization for hot reload**: code that saves your fields before the assembly is reloaded and restores them afterwards.
- **`[ScriptPath]`**: the link between the class and its `res://` file.

You can look at the generated code: add `<EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>` to the `.csproj` and look in `.godot/mono/temp/obj/Debug/generated/Godot.SourceGenerators/`. IDEs also show it under *Dependencies > Analyzers*. A short extract for a class with one exported property `Visible`:

```csharp
partial class IgnoreDemo
{
    public new class PropertyName : global::Godot.Node.PropertyName {
        public new static readonly global::Godot.StringName @Visible = "Visible";
    }
    // ...
    properties.Add(new(type: (global::Godot.Variant.Type)2, name: PropertyName.@Visible,
        hint: (global::Godot.PropertyHint)0, hintString: "", usage: (global::Godot.PropertyUsageFlags)4102, exported: true));
}
```

### What Godot can see of a class

The generators register **public and non-public** members whose types Godot understands (`Variant`-compatible types, see section [6](#6-variant-marshalling-and-collections)): fields, properties, methods and `[Signal]` delegates. Members with other types (`List<int>`, `Dictionary<string, Foo>`, your own plain C# classes) are silently left out: they work in C#, but GDScript, `Call()` and the inspector cannot see them. Static members are never registered. Section [9](#9-ignoremember-new-in-48) shows how to leave out members on purpose.

Nested classes, namespaces and generic helper classes are fine. A class that is a **script** (attached to a node, created from GDScript, shown in the editor) must be top-level in a file of the same name and must not be generic.

### Nodes in C#: getting children and creating things

```csharp
// file: csharp/Nodes.cs
using Godot;

public partial class Nodes : Node2D
{
    public override void _Ready()
    {
        // Create a small tree in code.
        var body = new Node2D { Name = "Body", Position = new Vector2(10, 20) };
        AddChild(body);
        var sprite = new Sprite2D { Name = "Sprite" };
        body.AddChild(sprite);
        // %Unique names need an owner, and the owner must already be an ancestor:
        // set Owner after AddChild, never in the object initializer.
        sprite.Owner = this;
        sprite.UniqueNameInOwner = true;
        body.AddChild(new Timer { Name = "Cooldown", WaitTime = 0.5, OneShot = true });

        // Typed lookup: throws InvalidCastException if the type is wrong,
        // and returns null (with an error) if the path does not exist.
        var timer = GetNode<Timer>("Body/Cooldown");
        var same = GetNode<Sprite2D>("%Sprite");
        GD.Print(timer.Name, " ", timer.WaitTime, " ", same.GetPath(), " same object: ", same == sprite);

        // GetNodeOrNull<T> returns null for a missing path or a wrong type, without an error.
        GD.Print("missing: ", GetNodeOrNull<Timer>("Nope") is null, ", wrong type: ", GetNodeOrNull<Camera2D>("Body") is null);

        // Global position is computed by the engine: the property call crosses into C++.
        GD.Print("global position of Sprite: ", sprite.GlobalPosition);

        // Loading resources: generic and typed.
        var scene = GD.Load<PackedScene>("res://main.tscn");
        GD.Print("loaded ", scene.ResourcePath, ", can instantiate: ", scene.CanInstantiate());

        // Groups and calling a method on all members.
        body.AddToGroup("enemies");
        GD.Print("in group: ", GetTree().GetNodesInGroup("enemies").Count);
        GetTree().Quit();
    }
}
```

```console
$ cd csharp
$ dotnet build -v q -nologo | grep -E "rror\(s\)"
    0 Error(s)
$ godot-mono --headless --no-header --path . -- Nodes
Cooldown 0.5 /root/Main/@Node2D@2/Body/Sprite same object: True
missing: True, wrong type: True
global position of Sprite: (10, 20)
loaded res://main.tscn, can instantiate: True
in group: 1
```

`GetNode<T>` is a cast on top of `GetNode`; prefer to cache results in fields in `_Ready()` instead of looking up nodes every frame, exactly as in GDScript.

---

## 4. Exports, global classes and tool scripts in C#

### `[Export]` and its variants

`[Export]` is the C# twin of `@export`. It works on fields and properties of `Variant`-compatible types; the type of the member decides the inspector widget, and attributes add hints:

```csharp
// file: csharp/Exports.cs
using Godot;
using Godot.Collections;

public partial class Exports : Node
{
    public enum Element { Fire, Water, Earth }

    [Export] public int Health { get; set; } = 100;
    [Export] public string Title = "Slime";                       // fields work too
    [Export(PropertyHint.Range, "0,10,0.5")] public float Speed { get; set; } = 2.5f;
    [Export] public Element Kind { get; set; } = Element.Water;   // enum -> drop-down
    [Export(PropertyHint.Flags, "Fly,Swim,Climb")] public int Abilities { get; set; } = 3;

    [ExportGroup("Visuals")]
    [Export] public Color Tint { get; set; } = Colors.SkyBlue;
    [Export(PropertyHint.File, "*.png")] public string IconPath { get; set; } = "";

    [ExportCategory("Advanced")]
    [Export] public Array<string> Tags { get; set; } = ["slow", "wet"];
    [Export] public Dictionary<string, int> Loot { get; set; } = new() { ["coin"] = 3 };
    [Export] public Node? Target { get; set; }                     // node reference (Node-derived classes only)
    [Export] public Resource? Data { get; set; }

    public override void _Ready()
    {
        // The list starts with the properties of Node; ours start at the script's category.
        bool mine = false;
        foreach (Dictionary p in GetPropertyList())
        {
            mine |= (string)p["hint_string"] == "res://Exports.cs";
            if (!mine)
                continue;
            GD.Print($"{p["name"],-12} type={(Variant.Type)(long)p["type"],-12} hint={(PropertyHint)(long)p["hint"],-10} \"{p["hint_string"]}\"");
        }
        GetTree().Quit();
    }
}
```

```console
$ cd csharp
$ dotnet build -v q -nologo | grep -E "rror\(s\)"
    0 Error(s)
$ godot-mono --headless --no-header --path . -- Exports
Exports      type=Nil          hint=None       "res://Exports.cs"
Health       type=Int          hint=None       ""
Title        type=String       hint=None       ""
Speed        type=Float        hint=Range      "0,10,0.5"
Kind         type=Int          hint=Enum       "Fire,Water,Earth"
Abilities    type=Int          hint=Flags      "Fly,Swim,Climb"
Visuals      type=Nil          hint=None       ""
Tint         type=Color        hint=None       ""
IconPath     type=String       hint=File       "*.png"
Advanced     type=Nil          hint=None       ""
Tags         type=Array        hint=TypeString "4/0:"
Loot         type=Dictionary   hint=TypeString "4/0:;2/0:"
Target       type=Object       hint=NodeType   "Node"
Data         type=Object       hint=ResourceType "Resource"
```

`GetPropertyList()` returns the same list the inspector uses: first the properties of the base classes, then a **category** entry for the script (named after the class, with the script path as hint string), then the script's own properties. Groups and categories are pseudo-properties with type `Nil`. Note how the hints look inside Godot: the enum became a comma-separated list, and typed collections use the `TypeString` hint `"4/0:"` (element type 4 = `String`, hint 0 = none), exactly what a typed `@export var tags: Array[String]` produces in GDScript. Points to note:

- `[Export]` on a **property** calls your getter and setter, so you can validate values; on a **field** the value is stored directly.
- C# initializers (`= 100`) are the defaults the inspector shows and resets to. The generator records them (`ScriptPropertyDefVal`).
- Exported values set in a scene are applied **after the constructor and before `_EnterTree`**. Do not read exported values in the constructor.
- C# `float` fields are exported as Godot `float` (64-bit in Godot) and rounded to 32 bits on the C# side; use `double` when precision matters.
- More hint attributes: `[ExportSubgroup]`, `[ExportCategory]`, `PropertyHint.MultilineText`, `PropertyHint.Layers2DPhysics`, `PropertyHint.ExpEasing`, and so on: the same set as GDScript's `@export_*` annotations, spelled as `PropertyHint` values.

### Exported values in a scene file

A `.tscn` stores only values that differ from the defaults, under the **C# member names**:

```ini
; file: csharp/enemy.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://Exports.cs" id="1"]

[node name="Enemy" type="Node"]
script = ExtResource("1")
Health = 40
Title = "Big Slime"
Speed = 7.5
Tags = Array[String](["boss"])
```

```csharp
// file: csharp/SceneValues.cs
using Godot;

public partial class SceneValues : Node
{
    public override void _Ready()
    {
        var enemy = GD.Load<PackedScene>("res://enemy.tscn").Instantiate<Exports>();
        GD.Print(enemy.Title, ": health ", enemy.Health, ", speed ", enemy.Speed, ", tags ", enemy.Tags, ", kind ", enemy.Kind);
        enemy.Free();
        GetTree().Quit();
    }
}
```

```console
$ cd csharp
$ dotnet build -v q -nologo | grep -E "rror\(s\)"
    0 Error(s)
$ godot-mono --headless --no-header --path . -- SceneValues
Big Slime: health 40, speed 7.5, tags ["boss"], kind Water
```

`Instantiate<T>()` instantiates and casts in one step; `enemy.Free()` frees the instance immediately because it never entered the tree.

### `[GlobalClass]`: C# classes in the *Create* dialogs

`[GlobalClass]` is the C# `class_name`: the class appears in the *Create New Node* dialog and in resource pickers, and other scripts (also GDScript) can use it by name. It is most useful for custom **resources**:

```csharp
// file: csharp/ItemData.cs
using Godot;

[GlobalClass, Icon("res://icon.svg")]
public partial class ItemData : Resource
{
    [Export] public string DisplayName { get; set; } = "";
    [Export(PropertyHint.Range, "0,999")] public int Price { get; set; }
    [Export(PropertyHint.MultilineText)] public string Description { get; set; } = "";
}
```

```ini
; file: csharp/potion.tres
[gd_resource type="Resource" script_class="ItemData" format=3]

[ext_resource type="Script" path="res://ItemData.cs" id="1"]

[resource]
script = ExtResource("1")
DisplayName = "Potion"
Price = 25
```

```gdscript
# file: csharp/global_class_check.gd
extends SceneTree

func _initialize() -> void:
	# GDScript sees the C# global class by name...
	for c: Dictionary in ProjectSettings.get_global_class_list():
		if c.class == &"ItemData":
			print(c.class, " extends ", c.base, " language ", c.language, " path ", c.path)
	# ...and can load and read C# resources.
	var potion: Resource = load("res://potion.tres")
	print(potion.get_script().resource_path, ": ", potion.DisplayName, " costs ", potion.Price)
	quit()
```

The global class list is written by the editor when it scans the project (to `.godot/global_script_class_cache.cfg`), so open the project in the editor once after adding a global class. Here the headless editor does it, together with a build.

**A quirk of the headless editor on this machine (Linux, 4.7.2 and 4.8 alike):** when it quits very soon after loading a C# assembly or a new GDExtension (as `--import`, `--build-solutions` and short `--quit-after` runs do), it sometimes aborts during shutdown with exit status 134 (*Aborted (core dumped)*). The work is done by then: the class cache, the import, the build are all written. The commands in this guide wrap such runs in `( ...; true )` so the exit status is ignored; when you work in the editor's window, you will not meet this.

```console
$ cd csharp
$ dotnet build -v q -nologo | grep -E "rror\(s\)"
    0 Error(s)
$ (godot-mono --headless --path . --build-solutions --quit-after 2; true) > /dev/null 2>&1
$ godot-mono --headless --no-header --path . --script global_class_check.gd
ItemData extends Resource language C# path res://ItemData.cs
res://ItemData.cs: Potion costs 25
```

`[GlobalClass]` classes must not be generic and must derive from `GodotObject` (analyzer errors `GD0401`/`GD0402`). `[Icon]` sets the icon shown in the scene tree. Since 4.8, `ClassDB.can_instantiate()` no longer looks at global script classes; use `ProjectSettings.get_global_class_list()` as above to find them.

### `[Tool]`: C# code that runs in the editor

`[Tool]` is the C# `@tool`: the script runs inside the editor too. Everything in section [18](#18-tool-scripts) applies (`Engine.IsEditorHint()`, configuration warnings, `NotifyPropertyListChanged()`), with one C#-specific catch: **the editor runs the last successful build**. After changing a tool script you must build (the *Build* button or `Alt+B`) before the editor sees the change, and a build reloads every C# script in the editor (see *hot reload* in section [11](#11-exceptions-debugging-hot-reload-and-nuget)).

```csharp
// file: csharp/Spinner.cs
using Godot;

[Tool]
public partial class Spinner : Node2D
{
    private float _speed = 1.0f;

    [Export]
    public float Speed
    {
        get => _speed;
        set { _speed = value; UpdateConfigurationWarnings(); }
    }

    [ExportToolButton("Reset rotation", Icon = "Reload")]
    public Callable ResetButton => Callable.From(() => Rotation = 0);

    public override void _Process(double delta)
    {
        // Spin in the editor viewport too, but only do game logic in the game.
        Rotation += _speed * (float)delta;
        if (!Engine.IsEditorHint())
        {
            // gameplay code here
        }
    }

    public override string[] _GetConfigurationWarnings() =>
        Mathf.IsZeroApprox(_speed) ? ["Speed is 0: the spinner will not move."] : [];
}
```

The `[ExportToolButton]` property must be expression-bodied (`=>`) and return a `Callable` (analyzer `GD0109` to `GD0111`); in the inspector it becomes a button.

---

## 5. Signals in C#

### Declaring and emitting

A C# signal is a **delegate type** marked `[Signal]` whose name ends in `EventHandler`. The generator turns it into a Godot signal named without the suffix, a C# **event** of the same name, a `SignalName` entry and a typed `EmitSignal<Name>()` helper:

```csharp
// file: csharp/Health.cs
using System;
using Godot;

[GlobalClass]
public partial class Health : Node
{
    // Godot signal "HealthChanged(old_value: int, new_value: int)", C# event HealthChanged.
    [Signal] public delegate void HealthChangedEventHandler(int oldValue, int newValue);
    [Signal] public delegate void DiedEventHandler();

    [Export] public int MaxHealth { get; set; } = 10;
    public int Current { get; private set; }

    public override void _Ready() => Current = MaxHealth;

    public void Damage(int amount)
    {
        int old = Current;
        Current = Math.Max(0, Current - amount);
        // Two equivalent ways to emit:
        EmitSignal(SignalName.HealthChanged, old, Current);   // generic, through Variant
        if (old > 0 && Current == 0)
            EmitSignalDied();                                  // generated, typed helper
    }
}
```

### Connecting

```csharp
// file: csharp/SignalsDemo.cs
using Godot;

public partial class SignalsDemo : Node
{
    private int _calls;

    public override void _Ready()
    {
        var health = new Health { Name = "Health", MaxHealth = 5 };
        AddChild(health);

        // 1. C# event syntax: the most natural in C#. A method group...
        health.HealthChanged += OnHealthChanged;
        // ...or a lambda.
        health.Died += () => GD.Print("  event: died");

        // 2. Connect() with a Callable: needed for flags such as OneShot or Deferred.
        health.Connect(Health.SignalName.HealthChanged,
            Callable.From((int oldValue, int newValue) => GD.Print($"  one-shot: first change {oldValue}->{newValue}")),
            (uint)ConnectFlags.OneShot);

        health.Damage(2);
        health.Damage(4);

        // 3. Unsubscribing: -= with the same method group works; a lambda needs to be kept in a variable.
        health.HealthChanged -= OnHealthChanged;
        health.Damage(1);
        GD.Print("OnHealthChanged ran ", _calls, " times");

        // Engine signals have events too: Timer.Timeout, Button.Pressed, Area2D.BodyEntered...
        var timer = new Timer { WaitTime = 0.05, OneShot = true, Autostart = true };
        timer.Timeout += () => { GD.Print("timer fired"); GetTree().Quit(); };
        AddChild(timer);

        // Introspection works like for any Godot signal.
        GD.Print("connections to Died: ", health.GetSignalConnectionList(Health.SignalName.Died).Count);
    }

    private void OnHealthChanged(int oldValue, int newValue)
    {
        _calls++;
        GD.Print($"  method: {oldValue} -> {newValue}");
    }
}
```

```console
$ cd csharp
$ dotnet build -v q -nologo | grep -E "rror\(s\)"
    0 Error(s)
$ godot-mono --headless --no-header --path . -- SignalsDemo
  method: 5 -> 3
  one-shot: first change 5->3
  method: 3 -> 0
  event: died
OnHealthChanged ran 2 times
connections to Died: 1
timer fired
```

Rules and surprises:

- **Signal parameters must be `Variant`-compatible** (analyzer `GD0202`), and the delegate must return `void` (`GD0203`).
- **`+=` connects through Godot**, not as a plain .NET event: the signal is visible to GDScript and the editor, and emitting from GDScript calls your C# handler. When the handler's target is a `GodotObject` (a method group of a node, or a lambda that captures only `this`), Godot disconnects it automatically when that object is freed. A lambda that captures local variables has a compiler-generated closure as its target, which Godot cannot track: **disconnect such lambdas yourself** (keep the delegate in a field and use `-=` in `_ExitTree`), or a freed node's lambda may run later and throw `ObjectDisposedException`.
- `EmitSignal(SignalName.X, args)` converts every argument to `Variant` (it takes `params Variant[]`); the generated `EmitSignalX(...)` helper is typed, so the compiler checks the arguments.
- The signal name in Godot (and in GDScript) is the C# name without `EventHandler`: `HealthChanged`, not `health_changed`.
- To `await` a signal, see section [8](#8-asyncawait-and-tosignal).

---

## 6. Variant, marshalling and collections

### `Variant` in C#

`Godot.Variant` is a C# struct that wraps a native Godot `Variant`. It appears wherever an API can take or return "anything": `Get()`, `Call()`, `EmitSignal()`, the values of `Godot.Collections.Dictionary`, metadata. C# converts to and from it implicitly for every supported type, and explicitly with `As<T>()` / `AsInt32()` / `(int)v`:

```csharp
// file: csharp/VariantDemo.cs
using Godot;
using Godot.Collections;

public partial class VariantDemo : Node
{
    public override void _Ready()
    {
        Variant a = 42;                       // implicit conversion from int
        Variant b = "hello";
        Variant c = new Vector2(1, 2);
        Variant d = this;                     // any GodotObject
        Variant none = default;               // Nil (null in GDScript)
        foreach (var v in new[] { a, b, c, d, none })
            GD.Print(v.VariantType, ": ", v.VariantType == Variant.Type.Object ? v.AsGodotObject().GetClass() : v);

        int i = (int)a;                       // explicit cast
        string s = b.AsString();
        Vector2 p = c.As<Vector2>();          // generic
        GD.Print(i + 1, " ", s.ToUpper(), " ", p.Length());

        // Conversions follow Godot's rules, not C#'s: no exception for a "wrong" type.
        GD.Print("\"hello\" as int: ", b.AsInt32(), ", 42 as string: ", a.AsString(), ", Vector2 as bool: ", c.AsBool());
        GD.Print("node as object: ", d.AsGodotObject() == this, ", nil as object: ", none.AsGodotObject() is null);

        // Variant.From<T> and Variant.Obj (boxing to a .NET object)
        Variant e = Variant.From(3.5);
        GD.Print(e.Obj?.GetType().Name, " ", e.VariantType);

        // Only Variant-compatible types work; this would not compile:
        // Variant bad = new System.Collections.Generic.List<int>();
        GetTree().Quit();
    }
}
```

```console
$ cd csharp
$ dotnet build -v q -nologo | grep -E "rror\(s\)"
    0 Error(s)
$ godot-mono --headless --no-header --path . -- VariantDemo
Int: 42
String: hello
Vector2: (1.0, 2.0)
Object: Node
Nil:
43 HELLO 2.236068
"hello" as int: 0, 42 as string: 42, Vector2 as bool: True
node as object: True, nil as object: True
Double Float
```

Two details in that output: a `Variant` prints with Godot's own formatting (`(1.0, 2.0)`), while `GD.Print` of a C# `Vector2` uses the C# struct's `ToString()` (`(10, 20)` in section 3). And `GetClass()` returns the **native** class (`Node`), not the script class; use `GetScript()` or C#'s `is`/`GetType()` for that.

`Variant`-compatible types are: `bool`; all integer types (stored as 64-bit); `float`/`double` (stored as `double`); `string`; `StringName`; `NodePath`; the math structs (`Vector2`, `Vector2I`, `Rect2`, `Transform3D`, `Quaternion`, `Color`, `Basis`, `Projection`, `Plane`, `Aabb`, ...); `Rid`; `Callable`; `Signal`; `GodotObject` and every class derived from it; `Godot.Collections.Array`, `Array<T>`, `Dictionary`, `Dictionary<TKey, TValue>`; the C# arrays that map to packed arrays (`byte[]`, `int[]`, `long[]`, `float[]`, `double[]`, `string[]`, `Vector2[]`, `Vector3[]`, `Vector4[]`, `Color[]`) and `StringName[]`, `NodePath[]`, `Rid[]`, `GodotObject[]` (as typed arrays); enums (stored as integers); and `Variant` itself.

### What marshalling costs

**Marshalling** is the conversion of a value between its .NET form and its native Godot form when a call crosses the boundary. The cost depends on the type:

| Type | How it crosses | Cost |
|---|---|---|
| `int`, `float`, `bool`, the math structs (`Vector2`, `Transform3D`, ...) | copied by value; the C# structs have the same memory layout as the C++ ones | cheap |
| `GodotObject` and subclasses | a handle (native pointer + a .NET object kept in a table) | cheap |
| `string` | converted between .NET UTF-16 `string` and Godot `String`: **a new string each time** | allocation + copy |
| `StringName`, `NodePath` | a handle to a native object; but **an implicit conversion from `string` creates a new one on every call** | see section [7](#7-stringname-and-nodepath-caching) |
| C# arrays (`byte[]`, `Vector3[]`, ...) | **copied** to/from a native packed array | O(n) allocation + copy |
| `Godot.Collections.Array`/`Dictionary` | a handle to the native container (no copy) | cheap to pass, but every element access is a native call plus a `Variant` conversion |

Two consequences shape C# code in Godot:

1. **The math types are pure C#.** `Vector3`, `Basis`, `Transform3D`, `Quaternion`, `Color`, `Mathf`: their methods are re-implemented in C# and run without any engine call. Math-heavy code is where C# shines over GDScript, where every `Vector3` operation goes through the `Variant` machinery.
2. **Getting a packed array returns a copy.** `mesh.SurfaceGetArrays(0)`, `image.GetData()`, `curve.GetBakedPoints()` all allocate a new C# array; changing it does not change the engine object, and calling them in a loop allocates every time.

### `Godot.Collections` versus .NET collections

```csharp
// file: csharp/CollectionsDemo.cs
using System.Collections.Generic;
using System.Diagnostics;
using Godot;
using GArray = Godot.Collections.Array;
using GDict = Godot.Collections.Dictionary;

public partial class CollectionsDemo : Node
{
    public override void _Ready()
    {
        // Godot collections are handles to native containers: shared, not copied.
        var shared = new Godot.Collections.Array<int> { 1, 2, 3 };
        var node = new Node();
        node.SetMeta("numbers", shared);                       // passes the handle
        var back = node.GetMeta("numbers").AsGodotArray<int>();
        back.Add(4);
        GD.Print("same native array: ", shared, " ", back);

        // A .NET List must be converted, which copies.
        var list = new List<int> { 1, 2, 3 };
        var copy = new Godot.Collections.Array<int>(list);
        copy.Add(99);
        GD.Print("list ", list.Count, " items, copy ", copy.Count, " items");

        // Untyped Array holds Variants: anything goes.
        var mixed = new GArray { 1, "two", Vector2.One, node };
        GD.Print("mixed[1] type: ", mixed[1].VariantType);

        // Typed Godot arrays reject wrong values when they reach the engine.
        var dict = new GDict { ["hp"] = 10, ["tags"] = new GArray { "a" } };
        GD.Print("dict: ", Json.Stringify(dict));

        // Element access cost: each Godot Array access is a native call + Variant conversion.
        const int N = 1_000_000;
        var godotArray = new Godot.Collections.Array<int>();
        var dotnetList = new List<int>(N);
        for (int i = 0; i < N; i++) { godotArray.Add(i); dotnetList.Add(i); }
        var sw = Stopwatch.StartNew();
        long sum1 = 0;
        foreach (int v in godotArray) sum1 += v;
        double tGodot = sw.Elapsed.TotalMilliseconds;
        sw.Restart();
        long sum2 = 0;
        foreach (int v in dotnetList) sum2 += v;
        double tList = sw.Elapsed.TotalMilliseconds;
        GD.Print($"sum {sum1} == {sum2}: Godot Array {tGodot:F1} ms, List<int> {tList:F1} ms");
        node.Free();
        GetTree().Quit();
    }
}
```

```console
$ cd csharp
$ dotnet build -v q -nologo | grep -E "rror\(s\)"
    0 Error(s)
$ godot-mono --headless --no-header --path . -- CollectionsDemo
same native array: [1, 2, 3, 4] [1, 2, 3, 4]
list 3 items, copy 4 items
mixed[1] type: String
dict: {"hp":10,"tags":["a"]}
sum 499999500000 == 499999500000: Godot Array <any> ms, List<int> <any> ms
```

The rule that follows: **use .NET collections (`List<T>`, `Dictionary<TKey,TValue>`, `HashSet<T>`, arrays) for data that stays in C#, and `Godot.Collections` only at the boundary**: exported properties, signal arguments, values you pass to engine APIs or to GDScript, and values you want to share by reference with GDScript. `Array<T>` and `Dictionary<TKey,TValue>` are the typed versions (the same as `Array[int]` and `Dictionary[String, int]` in GDScript), and should be preferred over the untyped ones at the boundary for the same reasons typed GDScript is preferred.

---

## 7. `StringName` and `NodePath` caching

Godot identifies methods, properties, signals, actions, groups and animation names by **`StringName`**: an interned string, stored once in a global table, so comparing two of them is a pointer comparison. A **`NodePath`** is a pre-parsed path (`"Body/Sprite:position"` split into names and a subpath).

Many C# APIs take `StringName` or `NodePath` parameters, and C# converts a `string` to them **implicitly**. That convenience hides a cost: `Input.IsActionPressed("jump")` creates a new `StringName` every call. The conversion crosses into the engine, hashes the string, looks it up in the global table, and creates a .NET wrapper object that the garbage collector must later clean up. In code that runs every frame, cache them:

```csharp
// file: csharp/CachingDemo.cs
using System.Diagnostics;
using Godot;

public partial class CachingDemo : Node2D
{
    // Cache names once. StringName and NodePath are immutable, so static readonly is safe.
    private static readonly StringName Jump = "jump";
    private static readonly NodePath SpritePath = "Body/Sprite";

    [Export] public float Speed { get; set; } = 3;

    public override void _Ready()
    {
        var body = new Node2D { Name = "Body" };
        AddChild(body);
        body.AddChild(new Sprite2D { Name = "Sprite" });
        InputMap.AddAction(Jump);

        const int N = 200_000;
        var sw = Stopwatch.StartNew();
        for (int i = 0; i < N; i++) Input.IsActionPressed("jump");
        double tString = sw.Elapsed.TotalMilliseconds;
        sw.Restart();
        for (int i = 0; i < N; i++) Input.IsActionPressed(Jump);
        double tCached = sw.Elapsed.TotalMilliseconds;
        GD.Print($"IsActionPressed: string {tString:F1} ms, cached StringName {tCached:F1} ms");

        sw.Restart();
        for (int i = 0; i < N; i++) GetNode("Body/Sprite");
        double tPath = sw.Elapsed.TotalMilliseconds;
        sw.Restart();
        for (int i = 0; i < N; i++) GetNode(SpritePath);
        double tCachedPath = sw.Elapsed.TotalMilliseconds;
        GD.Print($"GetNode: string {tPath:F1} ms, cached NodePath {tCachedPath:F1} ms");

        // The generated PropertyName/MethodName/SignalName classes are caches too.
        sw.Restart();
        for (int i = 0; i < N; i++) Get("Speed");
        double tGetString = sw.Elapsed.TotalMilliseconds;
        sw.Restart();
        for (int i = 0; i < N; i++) Get(PropertyName.Speed);
        double tGetCached = sw.Elapsed.TotalMilliseconds;
        GD.Print($"Get: string {tGetString:F1} ms, PropertyName.Speed {tGetCached:F1} ms");
        GD.Print("cached faster in all three: ", tCached < tString && tCachedPath < tPath && tGetCached < tGetString);
        GetTree().Quit();
    }
}
```

```console
$ cd csharp
$ dotnet build -v q -nologo | grep -E "rror\(s\)"
    0 Error(s)
$ godot-mono --headless --no-header --path . -- CachingDemo
IsActionPressed: string <any> ms, cached StringName <any> ms
GetNode: string <any> ms, cached NodePath <any> ms
Get: string <any> ms, PropertyName.Speed <any> ms
cached faster in all three: True
```

The same advice holds for: `AnimationPlayer.Play("run")`, `IsInGroup("enemies")`, `HasMeta("x")`, `Call("method")`, `EmitSignal("x")`, `SetShaderParameter("tint", ...)`, `Input.GetVector("left", "right", "up", "down")`. In code that runs once (in `_Ready()`, in a menu), strings are fine. GDScript has the same cost in principle but an easy way out: a `&"jump"` literal is a `StringName` created once, when the script is compiled. Prefer `&"..."` literals in hot GDScript code too.

---

## 8. `async`/`await` and `ToSignal`

C# has `async`/`await` built in. Godot connects it to signals with **`ToSignal(source, signalName)`**, which returns an awaiter that completes when the signal is emitted and gives back the signal's arguments as `Variant[]`. It is the equivalent of GDScript's `await some_signal`.

```csharp
// file: csharp/AsyncDemo.cs
using System;
using System.Threading.Tasks;
using Godot;

public partial class AsyncDemo : Node
{
    [Signal] public delegate void AnsweredEventHandler(string text, int code);

    // _Ready can be async void: Godot calls it, the first await returns control to the engine.
    public override async void _Ready()
    {
        ulong start = Engine.GetProcessFrames();
        await ToSignal(GetTree(), SceneTree.SignalName.ProcessFrame);
        GD.Print("1. one frame later: ", Engine.GetProcessFrames() - start, " frame(s)");

        await ToSignal(GetTree().CreateTimer(0.1), SceneTreeTimer.SignalName.Timeout);
        GD.Print("2. after a 0.1 s timer");

        // Signal arguments come back as Variant[].
        CallDeferred(MethodName.Answer);
        Variant[] args = await ToSignal(this, SignalName.Answered);
        GD.Print("3. signal args: ", args[0].AsString(), ", ", args[1].AsInt32());

        // A Task-returning helper can await signals too, and can be awaited.
        int total = await CountFramesAsync(3);
        GD.Print("4. helper waited ", total, " frames");

        // Continuations come back to the main thread: Godot installs a SynchronizationContext.
        // (System.Environment, because Godot.Environment is the WorldEnvironment resource.)
        int mainThread = System.Environment.CurrentManagedThreadId;
        int worker = await Task.Run(() => System.Environment.CurrentManagedThreadId);
        GD.Print("5. Task.Run ran on another thread: ", worker != mainThread,
                 ", back on the main thread after await: ", System.Environment.CurrentManagedThreadId == mainThread);

        // An exception in async void cannot be caught by the caller; Godot logs it.
        try
        {
            await FailLaterAsync();
        }
        catch (InvalidOperationException e)
        {
            GD.Print("6. caught: ", e.Message);
        }
        GetTree().Quit();
    }

    private void Answer() => EmitSignal(SignalName.Answered, "forty-two", 42);

    private async Task<int> CountFramesAsync(int frames)
    {
        for (int i = 0; i < frames; i++)
            await ToSignal(GetTree(), SceneTree.SignalName.ProcessFrame);
        return frames;
    }

    private async Task FailLaterAsync()
    {
        await ToSignal(GetTree(), SceneTree.SignalName.ProcessFrame);
        throw new InvalidOperationException("something broke one frame later");
    }
}
```

```console
$ cd csharp
$ dotnet build -v q -nologo | grep -E "rror\(s\)"
    0 Error(s)
$ godot-mono --headless --no-header --path . -- AsyncDemo
1. one frame later: 0 frame(s)
2. after a 0.1 s timer
3. signal args: forty-two, 42
4. helper waited 3 frames
5. Task.Run ran on another thread: True, back on the main thread after await: True
6. caught: something broke one frame later
```

Line 1 says "0 frame(s)": `_Ready()` ran while the engine was adding the main scene, before the first frame was counted, and `process_frame` is emitted at the start of the next process step, so the frame counter has not advanced yet. Awaiting `process_frame` means "resume at the next process step", not "after exactly one more frame number".

What to know:

- **`async void` only for engine callbacks** (`_Ready`, signal handlers). Everything else should return `Task` or `Task<T>`, so callers can `await` it and catch its exceptions.
- **The main-thread rule still holds.** Most of the scene tree is not thread-safe. Thanks to Godot's `SynchronizationContext`, code after `await` resumes on the main thread when the `await` started there, so it may touch nodes. Inside `Task.Run(...)` you are on a thread-pool thread: compute there, but change nodes only after the `await` (or with `CallDeferred`). See [guide 12](12-networking-multiplayer-and-threads.md) for which APIs are thread-safe.
- **Freed objects.** If the node is freed while a method is suspended, the continuation still runs later and any access to the node throws `ObjectDisposedException`. Check `IsInstanceValid(this)` after long waits, or design so that the awaited signal comes from an object that lives as long as the waiter.
- `ToSignal` on a signal that is never emitted leaks the waiting method. Combine it with a timer if the signal is optional.

---

## 9. `[IgnoreMember]` (new in 4.8)

**New in 4.8:** the `[IgnoreMember]` attribute, in the `Godot` namespace (`Godot.IgnoreMemberAttribute`). Its documentation comment says it "excludes a member from registering as a method or property in Godot". The source generators skip the member: no trampoline, no entry in the property or method list, no `PropertyName`/`MethodName` constant, no hot-reload serialization. The member stays a normal C# member; only Godot no longer sees it.

```csharp
// file: csharp/IgnoreDemo.cs
using System.Linq;
using Godot;

public partial class IgnoreDemo : Node
{
    [Export] public int Visible { get; set; } = 1;
    public int AlsoVisible { get; set; } = 2;
    [IgnoreMember] public int Hidden { get; set; } = 3;
    [Export, IgnoreMember] public int Both { get; set; } = 4;   // IgnoreMember wins, silently

    public void Shout() => GD.Print("shout");
    [IgnoreMember] public void Whisper() => GD.Print("whisper");

    public override void _Ready()
    {
        foreach (var n in new[] { "Visible", "AlsoVisible", "Hidden", "Both" })
            GD.Print($"{n,-12} Get(): {Get(n),-6} in property list: {GetPropertyList().Any(p => (string)p["name"] == n)}");
        GD.Print("HasMethod Shout: ", HasMethod(MethodName.Shout), ", Whisper: ", HasMethod("Whisper"));
        GD.Print("C# still sees it: Hidden = ", Hidden);
        Whisper();
        GetTree().Quit();
    }
}
```

```console
$ cd csharp
$ dotnet build -v q -nologo | grep -E "rror\(s\)"
    0 Error(s)
$ godot-mono --headless --no-header --path . -- IgnoreDemo
Visible      Get(): 1      in property list: True
AlsoVisible  Get(): 2      in property list: False
Hidden       Get():        in property list: False
Both         Get():        in property list: False
HasMethod Shout: True, Whisper: False
C# still sees it: Hidden = 3
whisper
```

`AlsoVisible` (public, not exported) is registered as a script property, so `Get("AlsoVisible")` works, but it is not in `GetPropertyList()`, because that list only includes exported and editor-visible properties. `Hidden` and `Both` are not registered at all: `Get()` returns `Nil`.

When to use it:

- **Public C# API that GDScript should not call**: helpers that are public for other C# classes but would be confusing or unsafe through `Call()`.
- **Less glue**: every registered member costs generated code, startup registration and hot-reload serialization. Classes with many public members used only from C# get smaller and load faster.
- **Hot reload**: fields that hold things that cannot or should not survive an assembly reload (caches, handles) can be excluded from the serialization step.
- **Avoiding name clashes**: a C# member whose name you do not want to expose under Godot's name lookup.

Before 4.8, the workaround was to make such members non-public or of a type Godot does not support; both changed the C# design just to please the generator.

---

## 10. Mixing C# and GDScript

One project can contain both languages; a scene can have GDScript nodes and C# nodes side by side. The two languages meet only through Godot's dynamic API: **every cross-language access is by name through `Variant`**. There is no compile-time checking across the boundary: a typo is a run-time error.

### C# calling GDScript

```gdscript
# file: csharp/scorer.gd
class_name Scorer
extends Node

signal scored(total: int)

var points: int = 0
var multiplier: float = 1.0

func add(amount: int) -> int:
	points += int(amount * multiplier)
	scored.emit(points)
	return points
```

```csharp
// file: csharp/CallGdscript.cs
using Godot;

public partial class CallGdscript : Node
{
    // Cache the names: these are calls by name (section 7).
    private static readonly StringName Add = "add", Points = "points", Multiplier = "multiplier", Scored = "scored";

    public override void _Ready()
    {
        // Load the GDScript class and instantiate it. New() returns a Variant.
        var script = GD.Load<GDScript>("res://scorer.gd");
        var scorer = script.New().As<Node>();
        AddChild(scorer);
        GD.Print("script class: ", scorer.GetScript().As<Script>().GetGlobalName(), ", native base: ", scorer.GetClass());

        // Signals: connect by name.
        scorer.Connect(Scored, Callable.From((int total) => GD.Print("  scored signal: ", total)));

        // Methods: Call(name, args...) returns a Variant.
        int total = scorer.Call(Add, 5).AsInt32();
        // Properties: Set/Get by name.
        scorer.Set(Multiplier, 2.0);
        scorer.Call(Add, 5);
        GD.Print("returned ", total, ", points now ", scorer.Get(Points), ", has method add: ", scorer.HasMethod(Add));

        // A typo is not a compile error: it fails at run time and returns Nil.
        Variant bad = scorer.Call("ad", 1);
        GD.Print("bad call returned ", bad.VariantType);
        GetTree().Quit();
    }
}
```

```console
$ cd csharp
$ dotnet build -v q -nologo | grep -E "rror\(s\)"
    0 Error(s)
$ godot-mono --headless --no-header --path . -- CallGdscript
script class: Scorer, native base: Node
  scored signal: 5
  scored signal: 15
returned 5, points now 15, has method add: True
ERROR: Invalid call. Nonexistent function 'ad' in base 'Godot.Node'.
   at: Godot.Variant Godot.NativeCalls.godot_icall_2_933(nint, nint, Godot.NativeInterop.godot_string_name, System.ReadOnlySpan`1[Godot.Variant], Godot.NativeInterop.godot_string_name) (/root/godot/modules/mono/glue/GodotSharp/GodotSharp/Generated/NativeCalls.cs:8296)
   C# backtrace (most recent call first):
...
bad call returned Nil
```

A common pattern keeps the strings in one place: a small C# **wrapper class** with typed members that forward to `Call()`/`Get()`:

```csharp
// Typed facade over a GDScript node (fragment).
public readonly struct ScorerRef(Node node)
{
    private static readonly StringName AddName = "add", PointsName = "points";
    public int Add(int amount) => node.Call(AddName, amount).AsInt32();
    public int Points => node.Get(PointsName).AsInt32();
}
```

### GDScript calling C#

From GDScript, C# classes look like any other script class. Members keep their **C# names** (PascalCase): Godot does not rename them.

```gdscript
# file: csharp/call_csharp.gd
extends SceneTree

func _initialize() -> void:
	# A C# script is a Script resource: load() it and call new().
	var health: Node = load("res://Health.cs").new()
	health.MaxHealth = 3                       # exported property, C# name
	root.add_child(health)
	await process_frame                        # nodes added in _initialize() get _ready() on the first frame
	health.HealthChanged.connect(func(old_value: int, new_value: int) -> void:
		print("  HealthChanged ", old_value, " -> ", new_value))
	health.Died.connect(func() -> void: print("  Died"))
	health.Damage(2)                           # C# method, dynamic call
	health.Damage(5)
	print("Current = ", health.Current, ", script: ", health.get_script().resource_path)
	# Because Health is a [GlobalClass], its name also works as a type.
	print("is Health: ", health is Health)
	quit()
```

```console
$ cd csharp
$ dotnet build -v q -nologo | grep -E "rror\(s\)"
    0 Error(s)
$ (godot-mono --headless --path . --build-solutions --quit-after 2; true) > /dev/null 2>&1
$ godot-mono --headless --no-header --path . --script call_csharp.gd
  HealthChanged 3 -> 1
  HealthChanged 1 -> 0
  Died
Current = 0, script: res://Health.cs
is Health: true
```

Things that trip people up:

- **Static typing stops at the boundary.** GDScript knows `health` only as `Node` (or as `Health` thanks to `[GlobalClass]`, but the analyzer still cannot see C# members), so `health.Damage(2)` is a dynamic call, checked at run time.
- **Name style.** In a mixed project you will see `health.Damage()` next to `scorer.add()`. Some teams keep C# API names `snake_case` on purpose for GDScript callers; the usual choice is to keep each language's convention.
- **Global classes in both directions** need the editor's class cache (`.godot/global_script_class_cache.cfg`), which the editor rewrites when it scans the project.
- **Performance**: each cross-language call costs about as much as any dynamic call (`Call()` in C#, an untyped call in GDScript). Fine for game logic; avoid it inside tight loops.

---

## 11. Exceptions, debugging, hot reload and NuGet

### Exceptions

An exception that escapes a method Godot called (`_Ready`, `_Process`, a signal handler) does **not** crash the game. Godot catches it at the boundary, prints it with the .NET stack trace (in the editor's *Debugger > Errors* tab, or on the console), and continues: the rest of that method is skipped, the next frame calls `_Process` again.

```csharp
// file: csharp/ExceptionDemo.cs
using System;
using Godot;

public partial class ExceptionDemo : Node
{
    private int _frame;

    public override void _Process(double delta)
    {
        _frame++;
        if (_frame == 2)
            throw new InvalidOperationException("boom in frame 2");
        GD.Print("frame ", _frame, " ran to the end");
        if (_frame == 3)
        {
            // Godot's own errors are NOT exceptions: they print and return a default value.
            var missing = GetNodeOrNull("DoesNotExist");
            GD.Print("missing node is null: ", missing is null);
            GD.PushWarning("a warning from C#");
            GetTree().Quit();
        }
    }
}
```

```console
$ cd csharp
$ dotnet build -v q -nologo | grep -E "rror\(s\)"
    0 Error(s)
$ godot-mono --headless --no-header --path . -- ExceptionDemo
frame 1 ran to the end
ERROR: System.InvalidOperationException: boom in frame 2
   at ExceptionDemo._Process(Double delta) in <any>/csharp/ExceptionDemo.cs:line 13
   at ExceptionDemo.GodotInternal.<GetGodotMethodTrampolines>g__trampoline_1__Process|0_0(Object godotObject, NativeVariantPtrArgs args, godot_variant_call_error& callError) in <any>/csharp/.godot/mono/temp/obj/Debug/Godot.SourceGenerators/Godot.SourceGenerators.ScriptMethodsGenerator/ExceptionDemo_ScriptMethods.generated.cs:line 38
   at Godot.Bridge.CSharpInstanceBridge.CallViaTrampoline( methodTrampoline, IntPtr godotObjectGCHandle, godot_variant** args, Int32 argCount, godot_variant_call_error* refCallError, godot_variant* outRet) in /root/godot/modules/mono/glue/GodotSharp/GodotSharp/Core/Bridge/CSharpInstanceBridge.cs:line 161
   at: void Godot.NativeInterop.ExceptionUtils.LogException(System.Exception) (/root/godot/modules/mono/glue/GodotSharp/GodotSharp/Core/NativeInterop/ExceptionUtils.cs:118)
   C# backtrace (most recent call first):
...
frame 3 ran to the end
missing node is null: True
WARNING: a warning from C#
     at: void ExceptionDemo._Process(double) (res://ExceptionDemo.cs:20)
     C# backtrace (most recent call first):
...
```

So there are two error worlds: **.NET exceptions** (your code, `GetNode<T>` with a wrong type, `null` dereferences) and **engine errors** (Godot's `ERR_FAIL` macros: wrong arguments, missing nodes, which print `ERROR:` and return). Catch exceptions as in any .NET program; check return values for engine errors.

### Debugging

The .NET editor runs the real CoreCLR runtime, so any .NET debugger can attach. Not run here (they need an IDE with a GUI); the setup is:

- **JetBrains Rider** has Godot support built in (the bundled *Godot Support* plugin): open the solution, and Rider creates run configurations that start the game or the editor under its debugger; breakpoints, watches and hot reload work. In Godot set *Editor Settings > Dotnet > Editor > External Editor* to *JetBrains Rider* so double-clicking a script opens it there.
- **Visual Studio 2026** (the minimum since 4.8): add a launch profile `Properties/launchSettings.json` that starts Godot with your project, then press F5:

  ```json
  {
    "profiles": {
      "Godot": {
        "commandName": "Executable",
        "executablePath": "C:\\Godot\\Godot_v4.8-stable_mono_win64.exe",
        "commandLineArgs": "--path . --verbose",
        "workingDirectory": "."
      }
    }
  }
  ```

- **VS Code** with Microsoft's C# extension: a `.vscode/launch.json` configuration of type `coreclr` with `"request": "launch"`, `"program"` set to the Godot binary and `"args": ["--path", "${workspaceFolder}"]`, plus a `preLaunchTask` that runs `dotnet build`. To debug the editor itself (tool scripts and C# editor plugins), add `-e` to the arguments.

You can also attach to a running game (`Attach to Process` in Rider and Visual Studio, `"request": "attach"` in VS Code). Godot's own debugger (breakpoints in the script editor) works only for GDScript; for C# use the IDE. `GD.Print` and the *Debugger* dock (errors, profiler, monitors, remote scene tree) work for both.

### Hot reload

Two different things carry this name:

- **Assembly reload in the editor.** When you build while the editor is open, Godot unloads the old game assembly and loads the new one. Before unloading, the generated serialization code saves every registered field and property of every live C# object (tool scripts, editor plugins, inspected resources); after loading, it restores them. Members marked `[IgnoreMember]` are skipped. Unloading **fails** when something outside the assembly still references its types: a static event of the BCL or a third-party library holding one of your delegates, a running thread, a library that caches `Type` objects (`System.Text.Json` and `Newtonsoft.Json` are typical, though recent versions clear their caches). The editor then prints that the assembly could not be unloaded and you must restart the editor to see new code.
- **.NET Hot Reload** (Edit and Continue) while the game runs under the debugger of Visual Studio or Rider. It applies method-body edits to the running game; adding fields, changing signatures, adding `[Export]` members or new classes are not supported and need a restart. GDScript's own live reload of scripts in a running game (*Debug > Synchronize Script Changes*) does not apply to C#.

### NuGet packages

A Godot C# project is a normal .NET project, so NuGet packages work with `dotnet add package` or your IDE. The package must support `net10.0` (or `netstandard2.0`/`2.1`), and for mobile exports it must not need native libraries that are missing for that platform.

```console
$ cd csharp
$ dotnet add package Humanizer.Core --version 3.0.10 | grep -E "^info : (PackageReference|Package 'Humanizer)"
info : Package 'Humanizer.Core' is compatible with all the specified frameworks in project '<any>/csharp/G13CSharp.csproj'.
info : PackageReference for package 'Humanizer.Core' version '3.0.10' added to file '<any>/csharp/G13CSharp.csproj'.
```

```csharp
// file: csharp/NugetDemo.cs
using Godot;
using Humanizer;

public partial class NugetDemo : Node
{
    public override void _Ready()
    {
        GD.Print("PlayerHealthBar".Humanize(), " | ", 3.ToWords(), " | ", "enemy".ToQuantity(5));
        GetTree().Quit();
    }
}
```

```console
$ cd csharp
$ grep PackageReference G13CSharp.csproj
    <PackageReference Include="Humanizer.Core" Version="3.0.10" />
$ dotnet build -v q -nologo | grep -E "rror\(s\)"
    0 Error(s)
$ godot-mono --headless --no-header --path . -- NugetDemo
Player health bar | three | 5 enemies
```

On export, the package's assemblies are copied next to the game's assembly.

---

## 12. Exporting a C# project

Exporting a C# project needs **.NET export templates**, a separate download from the standard ones (`Godot_v4.8-stable_mono_export_templates.tpz`, installed with *Editor > Manage Export Templates*, into `~/.local/share/godot/export_templates/4.8.stable.mono/` on Linux). This machine has only the standard templates (`4.8.stable`), so the export fails, and the message says exactly where Godot looked:

```ini
; file: csharp/export_presets.cfg
[preset.0]

name="Linux"
platform="Linux"
runnable=true
export_filter="all_resources"
include_filter=""
exclude_filter=""
export_path="build/game.x86_64"

[preset.0.options]

binary_format/embed_pck=false
```

```console
$ cd csharp
$ mkdir -p build
$ (godot-mono --headless --no-header --path . --export-release Linux build/game.x86_64; true) 2>&1 | grep -A5 "Cannot export"
ERROR: Cannot export project with preset "Linux" due to configuration errors:
No export template found at the expected path:
<any>/godot/export_templates/4.8.stable.mono/linux_debug.x86_64
No export template found at the expected path:
<any>/godot/export_templates/4.8.stable.mono/linux_release.x86_64
```

With the .NET templates installed, an export does two things: it runs `dotnet publish` on the project with the `ExportRelease` (or `ExportDebug`) configuration for the target platform and architecture, and it packs the scenes and resources into the PCK as usual. The result on desktop is the game executable, the `.pck`, and a folder **`data_<AssemblyName>_<platform>_<arch>/`** with your assembly, its NuGet dependencies, the Godot C# API and a **self-contained .NET runtime** (no .NET install needed on the player's machine). Ship the folder together with the executable.

Platform support of C# in 4.8:

| Platform | C# export |
|---|---|
| Windows, Linux, macOS | yes |
| Android | yes (arm64, x86_64; the SDK selects the Mono runtime there unless you enable `PublishAot`) |
| iOS | yes (the SDK sets `PublishAot`: .NET NativeAOT, ahead-of-time compiled and trimmed) |
| Web | not supported by the official 4.8 builds (the SDK already defines a `GODOT_WEB` symbol, but exporting a C# project to the Web is not available); use GDScript for web games |

Two points that matter for release builds:

- C# code in an exported game is **IL**, which is easy to decompile (as is GDScript). Do not rely on it to hide secrets; see [guide 14](14-export-debugging-performance-and-testing.md) for PCK encryption, which covers resources but not the .NET assemblies.
- Exports are built by the editor from the `.csproj`, so `#if GODOT_WINDOWS`, `#if DEBUG` and per-configuration `.csproj` conditions work as in any .NET build.

---

## 13. Performance: GDScript, C# and native code

The same small workloads in GDScript and C#, run in the same process (the .NET editor runs GDScript too). The point is not the exact numbers, which depend on the machine, but the **shape**: where C# wins by a lot, where it wins a little, and where it loses.

```gdscript
# file: csharp/bench.gd
extends Node

const N_LOOP := 10_000_000
const N_VEC := 1_000_000
const N_CALLS := 1_000_000

# 1. Pure integer arithmetic: no engine calls at all.
static func int_loop(n: int) -> int:
	var sum := 0
	for i in n:
		sum = (sum + i * i) % 1000003
	return sum

# 2. Vector math: in GDScript every operation goes through Variant.
static func vector_math(n: int) -> float:
	var v := Vector2.ZERO
	var acc := 0.0
	for i in n:
		v = (v + Vector2(1.0, 2.0)) * 0.5
		acc += v.length()
	return acc

# 3. Engine calls: set and get a property of a native object.
static func engine_calls(n: int, node: Node2D) -> float:
	for i in n:
		node.position = Vector2(i, 0)
	return node.position.x

func add(a: int, b: int) -> int:
	return a + b
```

```csharp
// file: csharp/Bench.cs
using System.Diagnostics;
using System.Reflection;
using Godot;

public partial class Bench : Node
{
    private const int NLoop = 10_000_000, NVec = 1_000_000, NCalls = 1_000_000, NCross = 200_000;

    private static long IntLoop(long n)
    {
        long sum = 0;
        for (long i = 0; i < n; i++)
            sum = (sum + i * i) % 1000003;
        return sum;
    }

    private static double VectorMath(int n)
    {
        var v = Vector2.Zero;
        double acc = 0;
        for (int i = 0; i < n; i++)
        {
            v = (v + new Vector2(1, 2)) * 0.5f;
            acc += v.Length();
        }
        return acc;
    }

    private static float EngineCalls(int n, Node2D node)
    {
        for (int i = 0; i < n; i++)
            node.Position = new Vector2(i, 0);
        return node.Position.X;
    }

    private static (T result, double ms) Time<T>(System.Func<T> f)
    {
        var sw = Stopwatch.StartNew();
        T r = f();
        return (r, sw.Elapsed.TotalMilliseconds);
    }

    public override void _Ready()
    {
        var gdScript = GD.Load<GDScript>("res://bench.gd");
        var gd = gdScript.New().As<Node>();
        AddChild(gd);
        var node = new Node2D();
        AddChild(node);
        IntLoop(1000); VectorMath(1000); EngineCalls(1000, node);   // warm up the JIT
        var debuggable = typeof(Bench).Assembly.GetCustomAttribute<DebuggableAttribute>();
        GD.Print("JIT optimizer disabled: ", debuggable?.IsJITOptimizerDisabled ?? false);

        var (gdInt, gdIntMs) = Time(() => gdScript.Call("int_loop", NLoop).AsInt64());
        var (csInt, csIntMs) = Time(() => IntLoop(NLoop));
        GD.Print($"int loop 10M:      checksum {gdInt} == {csInt}   GDScript {gdIntMs,6:F0} ms   C# {csIntMs,6:F0} ms");

        var (gdVec, gdVecMs) = Time(() => gdScript.Call("vector_math", NVec).AsDouble());
        var (csVec, csVecMs) = Time(() => VectorMath(NVec));
        GD.Print($"vector math 1M:    result {gdVec:F0} == {csVec:F0}   GDScript {gdVecMs,6:F0} ms   C# {csVecMs,6:F0} ms");

        var (gdEng, gdEngMs) = Time(() => gdScript.Call("engine_calls", NCalls, node).AsDouble());
        var (csEng, csEngMs) = Time(() => (double)EngineCalls(NCalls, node));
        GD.Print($"engine calls 1M:   same result {gdEng == csEng}   GDScript {gdEngMs,6:F0} ms   C# {csEngMs,6:F0} ms");

        StringName add = "add";
        var (cross, crossMs) = Time(() => { long s = 0; for (int i = 0; i < NCross; i++) s += gd.Call(add, i, 1).AsInt64(); return s; });
        GD.Print($"C# -> GDScript 200k calls: sum {cross}   {crossMs,6:F0} ms");
        GetTree().Quit();
    }
}
```

```console
$ cd csharp
$ dotnet build -v q -nologo | grep -E "rror\(s\)"
    0 Error(s)
$ godot-mono --headless --no-header --path . -- Bench
JIT optimizer disabled: True
int loop 10M:      checksum 990548 == 990548   GDScript <any> ms   C# <any> ms
vector math 1M:    result 2236066 == 2236066   GDScript <any> ms   C# <any> ms
engine calls 1M:   same result True   GDScript <any> ms   C# <any> ms
C# -> GDScript 200k calls: sum 20000100000 <any> ms
```

The first line is the catch: the editor builds the `Debug` configuration, which compiles **without optimizations** (`Optimize=false`). The compiler then marks the assembly with a `DebuggableAttribute` that tells the .NET JIT not to optimize either, so that debuggers can show every variable. Exported release games use `ExportRelease`, which is optimized. To measure what players get, rebuild with optimizations turned on and run again. `--no-incremental` is needed: MSBuild's incremental build does not notice a changed `Optimize` property and would keep the old assembly.

```console
$ cd csharp
$ dotnet build -v q -nologo -p:Optimize=true --no-incremental | grep -E "rror\(s\)"
    0 Error(s)
$ godot-mono --headless --no-header --path . -- Bench
JIT optimizer disabled: False
int loop 10M:      checksum 990548 == 990548   GDScript <any> ms   C# <any> ms
vector math 1M:    result 2236066 == 2236066   GDScript <any> ms   C# <any> ms
engine calls 1M:   same result True   GDScript <any> ms   C# <any> ms
C# -> GDScript 200k calls: sum 20000100000 <any> ms
$ dotnet build -v q -nologo --no-incremental | grep -E "rror\(s\)"
    0 Error(s)
```

The timings vary from run to run, so the output above shows them as `<any>`. Typical values on this machine (a 12-core x86-64 desktop), from the two runs above and several repetitions:

| Workload | GDScript | C#, editor `Debug` build | C#, optimized |
|---|---|---|---|
| integer loop, 10 million iterations | 690 ms | 174 ms | 48 ms |
| `Vector2` math, 1 million iterations | 66 ms | 53 ms | 5 ms |
| set `Node2D.position`, 1 million times | 135 ms | 58 ms | 60 ms |
| C# calling a GDScript method by name, 200,000 times | (not applicable) | 97 ms | 76 ms |

- **Pure logic** (the integer loop) is where compiled code wins by the largest factor: optimized C# is about 14 times faster than GDScript here, as fast as the C++ version in section [15](#15-a-native-class-with-godot-cpp). The GDScript VM executes typed bytecode; it has no JIT in 4.8.
- **Vector math** favors optimized C# even more (about 13 times): `Vector2` arithmetic is plain struct code that the JIT inlines, while in GDScript each `+`, `*` and `length()` goes through `Variant` operators. In the unoptimized `Debug` build the same C# code is barely faster than GDScript, which is why measuring in the editor misleads.
- **Engine calls** are where the gap closes to about 2 times, and optimization does not help: setting `position` must cross into C++ in both languages, and the crossing (in C# with marshalling) dominates. A script that mostly moves nodes, plays animations and emits signals will not be much faster in C#.
- **Cross-language calls** (C# calling GDScript by name) cost under half a microsecond each here: fine for game logic, not for inner loops.

The native numbers (C++ and Rust running the same integer loop) are in sections [15](#15-a-native-class-with-godot-cpp) and [16](#16-rust-with-gdext). Other costs to keep in mind for C#: startup is slower (the runtime and JIT start with the game), the first call of every method pays for JIT compilation, and the garbage collector can cause frame spikes if you allocate a lot every frame (avoid per-frame `string` building, LINQ in `_Process`, and implicit `StringName` conversions). GDScript has none of these, but every line costs more. Measure your game with the profiler ([guide 14](14-export-debugging-performance-and-testing.md)) before rewriting anything.

---

## 14. GDExtension: how native extensions work

A **GDExtension** is a shared library that Godot loads at startup and that registers classes, singletons and functions in `ClassDB` through a C interface. Classes registered this way are indistinguishable from built-in ones: they appear in the *Create New Node* dialog, have inspector properties, can be extended by GDScript and C#, and are saved in scenes. No engine rebuild is needed, and one compiled library works with every later 4.x minor version.

### The pieces

| Piece | What it is |
|---|---|
| `gdextension_interface.h` | The C header of the interface: function pointer types for everything an extension can ask the engine (allocate memory, construct a `Variant`, call a method by pointer, register a class, ...). `godot --dump-gdextension-interface` writes it; `--dump-gdextension-interface-json` writes the same as JSON. |
| `extension_api.json` | A description of every engine class, method, property, signal, enum, utility function and built-in type, with hashes that identify each method's signature. `godot --dump-extension-api` writes it (`--dump-extension-api-with-docs` adds the descriptions). Bindings (godot-cpp, gdext) generate their C++ or Rust classes from it. |
| The library | Your compiled code (`.so`, `.dll`, `.dylib`/`.framework`, `.a` for iOS, `.wasm` for the Web), exporting one C function, the **entry symbol**. |
| `<name>.gdextension` | A small config file inside the project that tells Godot which library to load on which platform and which function to call. |
| `.godot/extension_list.cfg` | The list of `.gdextension` files that the project loads at startup. The **editor writes it** when it scans the project; an exported game gets it in its PCK. |

### The `.gdextension` file

```ini
[configuration]
entry_symbol = "accum_library_init"      ; the C function Godot calls after loading the library
compatibility_minimum = "4.8"            ; refuse to load in older Godot versions
compatibility_maximum = "4.9"            ; optional: refuse to load in newer ones
reloadable = true                        ; editor reloads the library when the file changes

[libraries]
; Keys are feature tags joined by dots; the first key whose tags all match is used.
linux.debug.x86_64 = "res://bin/libaccum.linux.template_debug.x86_64.so"
linux.release.x86_64 = "res://bin/libaccum.linux.template_release.x86_64.so"
windows.debug.x86_64 = "res://bin/libaccum.windows.template_debug.x86_64.dll"
macos.debug = "res://bin/libaccum.macos.template_debug.framework"
android.debug.arm64 = "res://bin/libaccum.android.template_debug.arm64.so"
web.debug.wasm32 = "res://bin/libaccum.web.template_debug.wasm32.nothreads.wasm"

[dependencies]
; Extra files to export with the library, per feature-tag key.
linux.debug.x86_64 = { "res://bin/libsomething.so": "" }

[icons]
; Class name = icon for the scene tree and the Create dialog.
Accumulator = "res://icons/accumulator.svg"
```

`debug` matches the editor and debug exports, `release` matches release exports. The editor itself is a debug build with the extra `editor` tag, so `linux.editor.x86_64 = ...` lets you ship a different library (for example with editor-only classes) to the editor.

### The load sequence

1. At startup Godot reads `.godot/extension_list.cfg`, and for each listed `.gdextension` picks the library for the current platform and `dlopen()`s it.
2. It calls the **entry symbol** with three things: `get_proc_address` (a function to look up every other interface function by name), a library token, and a struct for the extension to fill in: its initialization and deinitialization callbacks and the **minimum initialization level**.
3. The engine initializes in levels: `CORE`, `SERVERS`, `SCENE`, `EDITOR`. At each level it calls the extension's initializer, which registers the classes that belong there. Most extensions register at `SCENE`; editor plugins written in C++ register at `EDITOR`.
4. At shutdown the levels run in reverse and the extension unregisters.

### Compatibility

An extension built against the API of Godot 4.*N* runs on 4.*N* and every later 4.x, not on earlier ones. Godot keeps this promise by never changing a method's signature in place: when an argument is added, the old signature stays available under its old **hash** as a compatibility method. `godot --validate-extension-api old_extension_api.json` checks this for engine developers. `compatibility_minimum` should therefore be the version whose API you built against.

**New in 4.8:** a GDExtension class can **no longer shadow a member of a superclass**: registering a method, property or signal whose name already exists in a parent class fails with `Object 'X' already has member 'Y'`, unless the parent's method is a virtual method meant to be overridden (`GDVIRTUAL`, the `_`-prefixed callbacks). Before 4.8 such a member silently hid the parent's one, which broke code that called the parent's version through `ClassDB`. Section [15](#15-a-native-class-with-godot-cpp) shows the error.

### Bindings

Nobody writes against the raw C interface. Bindings generate a convenient API from `extension_api.json`:

| Language | Binding | Status |
|---|---|---|
| C++ | **godot-cpp** (official, godotengine/godot-cpp) | the reference binding; API close to engine modules |
| Rust | **gdext** (crate `godot`, godot-rust/gdext) | mature community project, used in shipped games |
| Swift | SwiftGodot | community |
| C#, Kotlin, Go, Zig, Nim, D, ... | various community projects | varying maturity; check their activity before depending on one |

You can see what the engine exposes without writing code:

```console
$ mkdir -p api
$ cd api
$ godot --headless --dump-extension-api > /dev/null 2>&1
$ godot --headless --dump-gdextension-interface > /dev/null 2>&1
$ ls
extension_api.json
gdextension_interface.h
$ python3 -c "import json; d = json.load(open('extension_api.json')); print(d['header']['version_full_name'], '|', len(d['classes']), 'classes |', len(d['builtin_classes']), 'built-in types |', len(d['utility_functions']), 'utility functions |', len(d['singletons']), 'singletons')"
Godot Engine v4.8.stable.official | 1069 classes | 38 built-in types | 114 utility functions | 42 singletons
$ python3 -c "import json; d = json.load(open('extension_api.json')); c = next(c for c in d['classes'] if c['name'] == 'Node'); m = next(m for m in c['methods'] if m['name'] == 'add_child'); print(json.dumps(m, indent=1))"
{
 "name": "add_child",
 "is_const": false,
 "is_vararg": false,
 "is_static": false,
 "is_virtual": false,
 "hash": 3863233950,
 "hash_compatibility": [
  3070154285
 ],
 "arguments": [
  {
   "name": "node",
   "type": "Node",
   "meta": "required"
  },
  {
   "name": "force_readable_name",
   "type": "bool",
   "default_value": "false"
  },
  {
   "name": "internal",
   "type": "enum::Node.InternalMode",
   "default_value": "0"
  }
 ]
}
$ grep -c "typedef" gdextension_interface.h
329
```

The `hash` identifies the exact signature of `add_child`; a binding asks the engine for the method by name *and* hash, so a library built for an older signature still gets the matching (compatibility) method.

---

## 15. A native class with godot-cpp

This example builds a C++ class `Accumulator` (a `Node`) with two properties, methods, a static method, a signal and a virtual method that GDScript can override, then uses it from GDScript.

### Getting godot-cpp

**Versioning changed in 2025:** godot-cpp used to have one branch per Godot version (`4.3`, `4.4`, `4.5`). Starting with **godot-cpp 10.0** it is versioned independently and one version targets several Godot versions through the `api_version` option. The latest release, **10.0.0-stable** (September 2026), supports `api_version` up to 4.7; support for **4.8** is on the `master` branch, which was synced with 4.8-stable in commit `7d69bf2` on 10 December 2026. This guide pins that commit. (With 10.0.0-stable you can target 4.8 too by passing the API file you dumped from your Godot binary: `scons custom_api_file=extension_api.json`.) In a real project, add godot-cpp as a **git submodule** so the pinned commit is recorded in your repository.

```console
$ mkdir -p gdext-cpp/godot-cpp
$ cd gdext-cpp/godot-cpp
$ git init -q && git remote add origin https://github.com/godotengine/godot-cpp
$ git fetch -q --depth 1 origin 7d69bf214ce5f4bd2a75ce9047f606bdd536e679 && git checkout -q FETCH_HEAD
$ git log -1 --format="%h %s"
7d69bf2 gdextension: Sync with upstream commit 6b1d9928daae3867beddb1110a99468b4b09cf34 (4.8-stable)
$ ls gdextension
README.md
extension_api-4-3.json
extension_api-4-4.json
extension_api-4-5.json
extension_api-4-6.json
extension_api-4-7.json
extension_api-4-8.json
gdextension_interface.json
```

You need a C++17 compiler (GCC, Clang or MSVC), Python 3 and **SCons** (`pip install scons`, or your package manager); CMake 3.17+ works as well (godot-cpp ships a `CMakeLists.txt`). This machine has GCC 16.2 and SCons 4.11.

### The build script

```python
# file: gdext-cpp/SConstruct
# Build with: scons [target=template_debug|template_release] [-j8]
env = Environment(tools=["default"], PLATFORM="")
# Only generate and compile bindings for the engine classes we use (much faster build).
env["build_profile"] = File("build_profile.json").abspath
env = SConscript("godot-cpp/SConstruct", {"env": env, "api_version": "4.8"})

# `scons shadow_demo=yes` compiles the 4.8 shadowing mistake shown later.
if ARGUMENTS.get("shadow_demo") == "yes":
    env.Append(CPPDEFINES=["SHADOW_DEMO"])

env.Append(CPPPATH=["src/"])
library = env.SharedLibrary(
    "demo/bin/libaccum{}{}".format(env["suffix"], env["SHLIBSUFFIX"]),
    source=Glob("src/*.cpp"),
)
Default(library)
```

`env["suffix"]` becomes `.linux.template_debug.x86_64` for a default build, so the file name encodes platform, target and architecture, matching the `[libraries]` keys. A **build profile** lists the engine classes the extension uses; godot-cpp then generates and compiles bindings only for those (and their parents) instead of all ~1,000 classes. On this machine that cuts a clean build from several minutes to under half a minute. JSON cannot hold a comment, so the file is written with `printf`:

```console
$ cd gdext-cpp
$ printf '{\n  "enabled_classes": ["Node", "Engine", "OS"]\n}\n' > build_profile.json
$ cat build_profile.json
{
  "enabled_classes": ["Node", "Engine", "OS"]
}
```

(`OS` and `Engine` are needed by godot-cpp itself; leave out the profile entirely while you are still exploring the API.)

### The class

```cpp
// file: gdext-cpp/src/accumulator.h
#pragma once

#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/core/binder_common.hpp>
#include <godot_cpp/core/gdvirtual.gen.inc>

namespace godot {

class Accumulator : public Node {
	GDCLASS(Accumulator, Node) // registers the class and its parent with Godot's type system

	int64_t step = 1;
	int64_t threshold = 10;
	int64_t total = 0;

protected:
	static void _bind_methods(); // called once, when the class is registered
	void _notification(int p_what);

	// A virtual method that scripts can override, like _process for nodes.
	GDVIRTUAL1RC(String, _format_total, int64_t)

public:
	void set_step(int64_t p_step);
	int64_t get_step() const;
	void set_threshold(int64_t p_threshold);
	int64_t get_threshold() const;

	int64_t add(int64_t p_times);
	int64_t get_total() const;
	void reset();
	String describe() const;

	static int64_t benchmark(int64_t p_n);
};

} // namespace godot
```

```cpp
// file: gdext-cpp/src/accumulator.cpp
#include "accumulator.h"

#include <godot_cpp/core/class_db.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

void Accumulator::_bind_methods() {
	// Properties: bind the setter and getter, then declare the property with an optional hint.
	ClassDB::bind_method(D_METHOD("set_step", "step"), &Accumulator::set_step);
	ClassDB::bind_method(D_METHOD("get_step"), &Accumulator::get_step);
	ADD_PROPERTY(PropertyInfo(Variant::INT, "step", PROPERTY_HINT_RANGE, "1,100,1"), "set_step", "get_step");

	ClassDB::bind_method(D_METHOD("set_threshold", "threshold"), &Accumulator::set_threshold);
	ClassDB::bind_method(D_METHOD("get_threshold"), &Accumulator::get_threshold);
	ADD_PROPERTY(PropertyInfo(Variant::INT, "threshold"), "set_threshold", "get_threshold");

	// Methods. D_METHOD names the arguments; DEFVAL gives a default value.
	ClassDB::bind_method(D_METHOD("add", "times"), &Accumulator::add, DEFVAL(1));
	ClassDB::bind_method(D_METHOD("get_total"), &Accumulator::get_total);
	ClassDB::bind_method(D_METHOD("reset"), &Accumulator::reset);
	ClassDB::bind_method(D_METHOD("describe"), &Accumulator::describe);
	ClassDB::bind_static_method("Accumulator", D_METHOD("benchmark", "n"), &Accumulator::benchmark);

	// A signal with one typed argument.
	ADD_SIGNAL(MethodInfo("threshold_reached", PropertyInfo(Variant::INT, "total")));

	// The overridable virtual method.
	GDVIRTUAL_BIND(_format_total, "total");

#ifdef SHADOW_DEMO
	// Not allowed since 4.8: Node already has a method get_name and a signal ready.
	ClassDB::bind_method(D_METHOD("get_name"), &Accumulator::describe);
	ADD_SIGNAL(MethodInfo("ready"));
#endif
}

void Accumulator::_notification(int p_what) {
	if (p_what == NOTIFICATION_READY) {
		UtilityFunctions::print("[C++] Accumulator ready, step=", step);
	}
}

void Accumulator::set_step(int64_t p_step) { step = p_step; }
int64_t Accumulator::get_step() const { return step; }
void Accumulator::set_threshold(int64_t p_threshold) { threshold = p_threshold; }
int64_t Accumulator::get_threshold() const { return threshold; }
int64_t Accumulator::get_total() const { return total; }
void Accumulator::reset() { total = 0; }

int64_t Accumulator::add(int64_t p_times) {
	int64_t before = total;
	total += step * p_times;
	if (before < threshold && total >= threshold) {
		emit_signal("threshold_reached", total);
	}
	return total;
}

String Accumulator::describe() const {
	String text;
	// GDVIRTUAL_CALL returns false when no script overrides the method.
	if (GDVIRTUAL_CALL(_format_total, total, text)) {
		return text;
	}
	return vformat("Accumulator(total=%d)", total);
}

int64_t Accumulator::benchmark(int64_t p_n) {
	int64_t sum = 0;
	for (int64_t i = 0; i < p_n; i++) {
		sum = (sum + i * i) % 1000003;
	}
	return sum;
}
```

```cpp
// file: gdext-cpp/src/register_types.h
#pragma once

#include <godot_cpp/core/class_db.hpp>

void initialize_accum_module(godot::ModuleInitializationLevel p_level);
void uninitialize_accum_module(godot::ModuleInitializationLevel p_level);
```

```cpp
// file: gdext-cpp/src/register_types.cpp
#include "register_types.h"

#include <gdextension_interface.h>
#include <godot_cpp/core/defs.hpp>
#include <godot_cpp/godot.hpp>

#include "accumulator.h"

using namespace godot;

void initialize_accum_module(ModuleInitializationLevel p_level) {
	if (p_level != MODULE_INITIALIZATION_LEVEL_SCENE) {
		return;
	}
	GDREGISTER_CLASS(Accumulator);
}

void uninitialize_accum_module(ModuleInitializationLevel p_level) {
	if (p_level != MODULE_INITIALIZATION_LEVEL_SCENE) {
		return;
	}
}

extern "C" {
// The entry symbol named in accum.gdextension. Godot calls it right after loading the library.
GDExtensionBool GDE_EXPORT accum_library_init(GDExtensionInterfaceGetProcAddress p_get_proc_address,
		GDExtensionClassLibraryPtr p_library, GDExtensionInitialization *r_initialization) {
	GDExtensionBinding::InitObject init_obj(p_get_proc_address, p_library, r_initialization);
	init_obj.register_initializer(initialize_accum_module);
	init_obj.register_terminator(uninitialize_accum_module);
	init_obj.set_minimum_library_initialization_level(MODULE_INITIALIZATION_LEVEL_SCENE);
	return init_obj.init();
}
}
```

The parts that do the work:

- **`GDCLASS(Accumulator, Node)`** adds the boilerplate a registered class needs (class name, parent, the static `_bind_methods` hook).
- **`_bind_methods()`** is the class's declaration to Godot: everything not bound here is invisible to scripts and the editor. `D_METHOD("add", "times")` gives the argument names shown in docs and autocompletion.
- **`ADD_PROPERTY`** makes a property out of a bound setter/getter pair; the `PropertyInfo` hint works like `@export_range`.
- **`GDVIRTUAL1RC(String, _format_total, int64_t)`**: a virtual with 1 argument, a **R**eturn value, **C**onst. A script that extends the class can implement `_format_total`; `GDVIRTUAL_CALL` calls the script's version if there is one.
- **`_notification`** receives the same notifications as a script's `_notification` (`NOTIFICATION_READY`, `NOTIFICATION_PROCESS` after `set_process(true)`, ...). godot-cpp also lets you override `_ready()`, `_process()` and the other virtuals directly.
- Other registration macros: `GDREGISTER_VIRTUAL_CLASS` (can be extended, cannot be instantiated), `GDREGISTER_ABSTRACT_CLASS`, `GDREGISTER_INTERNAL_CLASS` (not exposed to scripts or the editor) and `GDREGISTER_RUNTIME_CLASS` (4.3+: its code does not run in the editor; the editor uses a placeholder instance, so gameplay code does not need `Engine::is_editor_hint()` checks).

### Building

```console
$ cd gdext-cpp
$ scons -j8 2>&1 | tail -1
scons: done building targets.
$ ls demo/bin
libaccum.linux.template_debug.x86_64.so
```

The first build generates the bindings into `godot-cpp/gen/` and compiles the static library `godot-cpp/bin/libgodot-cpp.linux.template_debug.x86_64.a`; later builds only recompile your files. `target=template_release` builds the library for release exports (optimized, no debug checks), `target=editor` builds a version with editor-only code (`TOOLS_ENABLED`), `debug_symbols=yes` adds debug information for gdb, lldb or Visual Studio, and `platform=windows`/`android`/`web` cross-compiles when the toolchain is installed.

### Using it from GDScript

```ini
; file: gdext-cpp/demo/project.godot
config_version=5

[application]
config/name="G13 Native Demo"
```

```ini
; file: gdext-cpp/demo/accum.gdextension
[configuration]
entry_symbol = "accum_library_init"
compatibility_minimum = "4.8"
reloadable = true

[libraries]
linux.debug.x86_64 = "res://bin/libaccum.linux.template_debug.x86_64.so"
linux.release.x86_64 = "res://bin/libaccum.linux.template_release.x86_64.so"
windows.debug.x86_64 = "res://bin/libaccum.windows.template_debug.x86_64.dll"
windows.release.x86_64 = "res://bin/libaccum.windows.template_release.x86_64.dll"
```

```gdscript
# file: gdext-cpp/demo/fancy_accumulator.gd
class_name FancyAccumulator
extends Accumulator

# Overrides the C++ virtual method.
func _format_total(total: int) -> String:
	return "*** %d ***" % total
```

```gdscript
# file: gdext-cpp/demo/test.gd
extends SceneTree

func _initialize() -> void:
	var acc := Accumulator.new()               # a native class, used like a built-in one
	acc.step = 3
	acc.threshold = 10
	acc.threshold_reached.connect(func(total: int) -> void: print("signal: threshold reached at ", total))
	root.add_child(acc)
	await process_frame                        # let _ready run
	for i in 4:
		print("add() -> ", acc.add())
	print("add(2) -> ", acc.add(2))
	print(acc.describe())

	var fancy := FancyAccumulator.new()        # GDScript subclass of a C++ class
	fancy.add(5)
	print(fancy.describe())
	fancy.free()

	print("parent class: ", ClassDB.get_parent_class("Accumulator"), ", is Node: ", acc is Node)
	for p: Dictionary in acc.get_property_list():
		if p.name in ["step", "threshold"]:
			print("property ", p.name, " hint ", p.hint, " '", p.hint_string, "'")
	print("loaded extensions: ", GDExtensionManager.get_loaded_extensions())
	quit()
```

Before the first run, the editor must scan the project once so that it writes `.godot/extension_list.cfg`. Without that, the classes do not exist:

```console
$ cd gdext-cpp
$ godot --headless --no-header --path demo --script test.gd 2>&1 | head -2
SCRIPT ERROR: Parse Error: Identifier "Accumulator" not declared in the current scope.
          at: GDScript::reload (res://test.gd:5)
```

Opening the project in the editor does the scan; headless, `--import` does it. **A quirk seen on this machine (4.7.2 and 4.8, Linux):** the headless editor often aborts while shutting down right after a run that discovered a new extension or loaded a C# assembly (exit status 134, *Aborted (core dumped)*). The import itself has finished by then and the extension list is written, so the commands in this guide wrap the import in `( ...; true )` to ignore that exit status:

```console
$ cd gdext-cpp
$ (godot --headless --path demo --import; true) > /dev/null 2>&1
$ cat demo/.godot/extension_list.cfg
res://accum.gdextension
$ godot --headless --no-header --path demo --script test.gd
[C++] Accumulator ready, step=3
add() -> 3
add() -> 6
add() -> 9
signal: threshold reached at 12
add() -> 12
add(2) -> 18
Accumulator(total=18)
*** 5 ***
parent class: Node, is Node: true
property step hint 1 '1,100,1'
property threshold hint 0 ''
loaded extensions: ["res://accum.gdextension"]
```

The C++ class behaves like a built-in node: typed `var acc := Accumulator.new()` works because GDScript sees the class in `ClassDB`, the property hint arrives as `PROPERTY_HINT_RANGE` (1), the signal connects like any signal, and the GDScript subclass's `_format_total` is called from C++.

### The 4.8 shadowing error

Build the variant that registers `get_name` and `ready`, which `Node` already has, and run again:

```console
$ cd gdext-cpp
$ scons -j8 shadow_demo=yes 2>&1 | tail -1
scons: done building targets.
$ godot --headless --no-header --path demo --script test.gd 2>&1 | head -4
ERROR: Object 'Accumulator' already has member 'get_name'.
   at: bind_method (core/object/gdtype.cpp:174)
ERROR: Object 'Accumulator' already has member 'ready'.
   at: add_signal (core/object/gdtype.cpp:161)
$ scons -j8 2>&1 | tail -1
scons: done building targets.
```

Before 4.8 such a registration was accepted without a message and silently hid the parent's member. Since 4.8 registration refuses: the class still loads, without the offending members (the rest of the output is the same as before). If you really mean to replace a parent's behavior, the parent must offer a virtual method (`GDVIRTUAL`) for it.

### Speed

```gdscript
# file: gdext-cpp/demo/bench.gd
extends SceneTree

static func int_loop(n: int) -> int:
	var sum := 0
	for i in n:
		sum = (sum + i * i) % 1000003
	return sum

func _initialize() -> void:
	var n := 10_000_000
	var t0 := Time.get_ticks_usec()
	var a := int_loop(n)
	var t1 := Time.get_ticks_usec()
	var b := Accumulator.benchmark(n)
	var t2 := Time.get_ticks_usec()
	print("checksums equal: ", a == b)
	print("GDScript %d ms, C++ %d ms" % [(t1 - t0) / 1000, (t2 - t1) / 1000])
	quit()
```

```console
$ cd gdext-cpp
$ godot --headless --no-header --path demo --script bench.gd
checksums equal: true
GDScript <any> ms, C++ <any> ms
```

Typical numbers here: GDScript about 700 ms, C++ about 46 ms, roughly 15 times faster, and the same as optimized C# in section [13](#13-performance-gdscript-c-and-native-code). That is the realistic expectation for pure computation: native code and JIT-compiled C# end up close; both are an order of magnitude ahead of GDScript; and none of them speeds up code that is dominated by engine calls.

### More you will need in real extensions

- **Memory**: create engine objects with `memnew(Node)`, free non-reference-counted ones with `memdelete()` or `queue_free()`; hold `RefCounted` objects in `Ref<T>`. Never `new`/`delete` engine objects.
- **Strings**: `String` (UTF-32 internally), `StringName` (cache them in static variables, as in C#), `vformat()` for formatting, `.utf8().get_data()` for a `const char*`.
- **Calling scripts or other extensions** works through `call("method", args...)`, `get("property")` and `emit_signal()`, exactly as in C#.
- **Documentation**: put class reference XML files in `doc_classes/` and compile them in (`env.GodotCPPDocData(...)` in the SConstruct); `godot --doctool doc_classes --gdextension-docs --path demo` generates skeleton XML for your classes. The editor's help then shows your classes like built-in ones.
- **Debugging**: build with `debug_symbols=yes dev_build=yes`, then run Godot under `gdb --args godot --path demo` or attach your IDE's debugger to the running Godot process. A crash in your library crashes the whole editor, so keep a debugger at hand.
- **Hot reload**: with `reloadable = true` (4.2+), the editor reloads the library when it changes on disk: rebuild while the editor is open and instances keep their property values. It works on Linux, Windows and macOS.
- **Exporting**: the `.gdextension` and the matching libraries are exported automatically. You must build a library for every target platform and architecture yourself (CI pipelines usually build them all; the official `godot-cpp-template` repository has a ready-made GitHub Actions workflow).

---

## 16. Rust with gdext

**gdext** (the crate is called `godot`) is the Rust binding for Godot 4, developed by the godot-rust community. It uses Rust macros instead of registration calls: a `#[derive(GodotClass)]` struct is a class, `#[func]` methods are bound methods, `#[export]` fields are inspector properties and `#[signal]` declares signals. The current version is **0.5.6** (November 2026), which needs Rust 1.94 or newer. Its prebuilt bindings target the API of Godot **4.6** by default (the `api-4-2` to `api-4-7` features select others), which runs on 4.8 thanks to forward compatibility; the `api-custom-json` feature with the environment variable `GODOT4_GDEXTENSION_JSON=path/to/extension_api.json` builds against exactly your engine's API.

```toml
# file: gdext-rust/Cargo.toml
[package]
name = "rust_accum"
version = "0.1.0"
edition = "2024"

[lib]
crate-type = ["cdylib"]   # a C-compatible shared library

[dependencies]
godot = "=0.5.6"
```

```rust
// file: gdext-rust/src/lib.rs
use godot::prelude::*;

struct RustAccumExtension;

// Generates the entry symbol (gdext_rust_init by default).
#[gdextension]
unsafe impl ExtensionLibrary for RustAccumExtension {}

#[derive(GodotClass)]
#[class(base = Node, init)]
struct RustAccumulator {
    #[export]
    #[init(val = 1)]
    step: i64,
    total: i64,
    base: Base<Node>, // access to the Node part of the object
}

#[godot_api]
impl INode for RustAccumulator {
    fn ready(&mut self) {
        godot_print!("[Rust] RustAccumulator ready, step={}", self.step);
    }
}

#[godot_api]
impl RustAccumulator {
    #[signal]
    fn total_changed(total: i64);

    #[func]
    fn add(&mut self, times: i64) -> i64 {
        self.total += self.step * times;
        let total = self.total;
        self.signals().total_changed().emit(total); // type-checked signal API
        total
    }

    #[func]
    fn benchmark(n: i64) -> i64 {
        let mut sum: i64 = 0;
        for i in 0..n {
            sum = (sum + i * i) % 1_000_003;
        }
        sum
    }
}
```

```ini
; file: gdext-rust/demo/project.godot
config_version=5

[application]
config/name="G13 Rust Demo"
```

```ini
; file: gdext-rust/demo/rust_accum.gdextension
[configuration]
entry_symbol = "gdext_rust_init"
compatibility_minimum = "4.6"
reloadable = true

[libraries]
linux.debug.x86_64 = "res://bin/librust_accum.so"
windows.debug.x86_64 = "res://bin/rust_accum.dll"
macos.debug = "res://bin/librust_accum.dylib"
```

```gdscript
# file: gdext-rust/demo/test.gd
extends SceneTree

func _initialize() -> void:
	var acc := RustAccumulator.new()
	acc.step = 4
	acc.total_changed.connect(func(t: int) -> void: print("signal: total_changed ", t))
	root.add_child(acc)
	await process_frame
	print("add(2) -> ", acc.add(2))

	var n := 10_000_000
	var t0 := Time.get_ticks_usec()
	var sum := 0
	for i in n:
		sum = (sum + i * i) % 1000003
	var t1 := Time.get_ticks_usec()
	var native_sum := RustAccumulator.benchmark(n)
	var t2 := Time.get_ticks_usec()
	print("checksums equal: ", sum == native_sum)
	print("GDScript %d ms, Rust %d ms" % [(t1 - t0) / 1000, (t2 - t1) / 1000])
	quit()
```

Build, copy the library into the project, register it and run. (`CARGO_TARGET_DIR` is honored if you set it; the default is `target/`.)

```console
$ cd gdext-rust
$ cargo build -q
$ mkdir -p demo/bin && cp ${CARGO_TARGET_DIR:-target}/debug/librust_accum.so demo/bin/
$ (godot --headless --path demo --import; true) > /dev/null 2>&1
$ godot --headless --no-header --path demo --script test.gd
[Rust] RustAccumulator ready, step=4
signal: total_changed 8
add(2) -> 8
checksums equal: true
GDScript <any> ms, Rust <any> ms
```

The library above is a **debug** build (Cargo's default: no optimizations, overflow checks on), and its loop takes about 230 ms here, against about 690 ms for GDScript. A release build replaces it for comparison; `linux.debug` in the `.gdextension` still points to the same file name, which is fine for a test (a real project maps `linux.release.x86_64` to the release build):

```console
$ cd gdext-rust
$ cargo build -q --release
$ cp ${CARGO_TARGET_DIR:-target}/release/librust_accum.so demo/bin/
$ godot --headless --no-header --path demo --script test.gd | tail -1
GDScript <any> ms, Rust <any> ms
```

The release build runs the loop in about 47 ms, the same as C++ (46 ms) and optimized C# (48 ms). For a simple integer loop, all three compile to essentially the same machine code.

How gdext compares to godot-cpp:

- **Safety**: Godot objects are held in `Gd<T>` smart pointers; accessing a freed object panics instead of corrupting memory, and `bind()`/`bind_mut()` enforce Rust's borrowing rules on your struct at run time (a re-entrant call that would alias `&mut self` panics with a clear message).
- **Less boilerplate**: no `_bind_methods`; the macros generate registration from the code.
- **Cargo**: dependencies from crates.io, `cargo build --release` for release libraries, cross-compilation with Rust targets (Android needs the NDK, Web needs emscripten and the `experimental-wasm` feature).
- **Panics** in `#[func]` methods are caught at the boundary and reported as Godot errors, much like C# exceptions.

---

## 17. LibGodot: Godot as a library

Normally Godot is the program and your code is loaded into it. **LibGodot** (desktop platforms since 4.6) turns this around: Godot is built as a shared library (`scons platform=linuxbsd target=template_release library_type=shared_library`; `static_library` also exists) and **your application** loads it, creates an engine instance and drives its main loop. Uses: embedding a Godot viewport in an existing application (a CAD tool, a scientific app, a native UI), running Godot inside a test harness, or controlling the frame loop from another engine.

The C API is two functions in `core/extension/libgodot.h`:

```c
// Not run: requires a custom build of Godot as a shared library.
GDExtensionObjectPtr libgodot_create_godot_instance(int argc, char *argv[], GDExtensionInitializationFunction init_func);
void libgodot_destroy_godot_instance(GDExtensionObjectPtr godot_instance);
```

`init_func` is a GDExtension entry function of the **host** application: the host registers its classes as if it were an extension. The returned object is a **`GodotInstance`**, also visible in the class reference, with the methods `start()`, `iteration()` (run one frame; returns `true` when the engine wants to quit), `is_started()`, `pause()`, `resume()`, `focus_in()` and `focus_out()`. The host calls `start()` once and then `iteration()` from its own loop, and destroys the instance at the end.

**4.8 change:** starting a second engine instance on another thread now stops with a clear error message instead of undefined behavior; one process can run one Godot instance, from one main thread. LibGodot is not part of the official downloads (you build it yourself), so it was not run for this guide.

---

## 18. `@tool` scripts

A script marked **`@tool`** (C#: `[Tool]`) runs in the editor as well as in the game. The editor instantiates the scenes you edit, so the `_ready()`, `_process()`, `_draw()` and setters of tool scripts run while you work. Uses: previews (a node that draws its own shape), self-validating nodes (configuration warnings), inspector buttons, generated content that updates as you change properties.

The project for sections 18 to 30:

```ini
; file: editor/project.godot
config_version=5

[application]
config/name="G13 Editor"
```

```gdscript
# file: editor/shapes/ring.gd
@tool
class_name Ring
extends Node2D
## A ring or a square outline that previews itself in the 2D editor.

enum Kind { CIRCLE, SQUARE }

@export var kind: Kind = Kind.CIRCLE:
	set(value):
		kind = value
		notify_property_list_changed()   # re-run _validate_property: show radius OR size
		queue_redraw()

@export var radius: float = 32.0:
	set(value):
		radius = value
		update_configuration_warnings()  # refresh the warning icon in the Scene dock
		queue_redraw()

@export var size: Vector2 = Vector2(64, 64):
	set(value):
		size = value
		queue_redraw()

@export var color: Color = Color.ORANGE:
	set(value):
		color = value
		queue_redraw()

# An inspector button (4.4+). The value is a Callable; the button calls it.
@export_tool_button("Reset size", "Reload") var reset_action: Callable = reset_size


func _ready() -> void:
	var where := "editor" if Engine.is_editor_hint() else "game"
	print("Ring '%s' _ready in the %s, warnings: %s" % [name, where, _get_configuration_warnings()])


func _process(_delta: float) -> void:
	if Engine.is_editor_hint():
		return  # editor preview only: no game logic in the editor
	rotation += 0.01


func _draw() -> void:
	if kind == Kind.CIRCLE:
		draw_arc(Vector2.ZERO, radius, 0.0, TAU, 48, color, 2.0)
	else:
		draw_rect(Rect2(-size / 2.0, size), color, false, 2.0)


# Hide the property that does not apply to the current kind.
func _validate_property(property: Dictionary) -> void:
	if property.name == "radius" and kind != Kind.CIRCLE:
		property.usage = PROPERTY_USAGE_NO_EDITOR
	elif property.name == "size" and kind != Kind.SQUARE:
		property.usage = PROPERTY_USAGE_NO_EDITOR


# Shown as a warning icon next to the node in the Scene dock.
func _get_configuration_warnings() -> PackedStringArray:
	var warnings := PackedStringArray()
	if kind == Kind.CIRCLE and radius <= 0.0:
		warnings.append("Radius must be positive.")
	if get_parent() is Ring:
		warnings.append("Rings should not be nested inside rings.")
	return warnings


func reset_size() -> void:
	radius = 32.0
	size = Vector2(64, 64)
```

```ini
; file: editor/rings.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://shapes/ring.gd" id="1"]

[node name="Rings" type="Node2D"]

[node name="Good" type="Node2D" parent="."]
script = ExtResource("1")

[node name="Bad" type="Node2D" parent="."]
script = ExtResource("1")
radius = -5.0

[node name="Nested" type="Node2D" parent="Bad"]
script = ExtResource("1")
kind = 1
```

Opening the scene in the editor runs the tool script; running it as a game runs it again, now with `Engine.is_editor_hint()` false. The headless editor (`-e`) shows the first case; it prints its loading progress (the lines in brackets), which later outputs in this guide shorten to `...`:

```console
$ godot --headless --no-header -e --path editor res://rings.tscn --quit-after 10
[   0% ] first_scan_filesystem | Started Project initialization (5 steps)
[   0% ] first_scan_filesystem | Scanning file structure...
[  16% ] first_scan_filesystem | Loading global class names...
[  33% ] first_scan_filesystem | Verifying GDExtensions...
[  50% ] first_scan_filesystem | Creating autoload scripts...
[  66% ] first_scan_filesystem | Initializing plugins...
[  83% ] first_scan_filesystem | Starting file scan...
[ DONE ] first_scan_filesystem

[   0% ] loading_editor_layout | Started Loading editor (5 steps)
[   0% ] loading_editor_layout | Loading editor layout...
[  16% ] loading_editor_layout | Loading docks...
[ DONE ] loading_editor_layout

Ring 'Good' _ready in the editor, warnings: []
Ring 'Nested' _ready in the editor, warnings: ["Rings should not be nested inside rings."]
Ring 'Bad' _ready in the editor, warnings: ["Radius must be positive."]
$ godot --headless --no-header --path editor res://rings.tscn --quit-after 2
Ring 'Good' _ready in the game, warnings: []
Ring 'Nested' _ready in the game, warnings: ["Rings should not be nested inside rings."]
Ring 'Bad' _ready in the game, warnings: ["Radius must be positive."]
```

Children print before their parents: `_ready()` runs bottom-up, so `Nested` is ready before `Bad`. Every warning that the Scene dock would show as a yellow triangle is also available to code.

`_validate_property` in action, from a normal script (the inspector does the same query):

```gdscript
# file: editor/validate_check.gd
extends SceneTree

func _initialize() -> void:
	var ring := Ring.new()
	for kind: Ring.Kind in [Ring.Kind.CIRCLE, Ring.Kind.SQUARE]:
		ring.kind = kind
		var shown: Array[String] = []
		for p: Dictionary in ring.get_property_list():
			if p.name in ["kind", "radius", "size", "color", "reset_action"] and p.usage & PROPERTY_USAGE_EDITOR:
				shown.append(p.name)
		print(Ring.Kind.keys()[kind], ": inspector shows ", shown)
	ring.free()
	quit()
```

```console
$ (godot --headless --path editor --import; true) > /dev/null 2>&1
$ godot --headless --no-header --path editor --script validate_check.gd
CIRCLE: inspector shows ["kind", "radius", "color", "reset_action"]
SQUARE: inspector shows ["kind", "size", "color", "reset_action"]
```

### Rules for tool scripts

- **Guard game logic** with `if Engine.is_editor_hint(): return` (or the opposite). Without it, a tool script's `_process` moves, spawns or deletes things in the scene you are editing, and those changes are saved.
- **Changes are real.** A tool script that calls `queue_free()` on a node of the edited scene deletes it from your scene file at the next save, without undo. Use `EditorUndoRedoManager` (section [22](#22-undo-and-redo-in-plugins)) for changes the user should be able to undo.
- **Setters run when the scene loads.** Every stored property is assigned when the editor instantiates the scene, before `_ready()` and before the node is in the tree. A setter that touches children (`$Sprite.texture = ...`) must check `is_node_ready()` or `is_inside_tree()` first.
- **Inheritance:** `@tool` is not inherited. A tool script extending a non-tool script runs only its own code in the editor, and a non-tool script that extends a tool script is not a tool script.
- **Reloading:** the editor reloads a tool script when you save it, and re-instantiates nodes that use it. Static variables and the state of objects created by the script are lost.
- **Errors in a tool script** appear in the editor's *Output* panel. An infinite loop in a tool script freezes the editor; save often.
- **Editor-only classes** (`EditorInterface`, `EditorPlugin`, `EditorScript`, ...) do not exist in exported games. Referencing them in a script that is also used in the game makes the script fail to load in the export. Keep editor-only code in separate files under `addons/` or behind `Engine.is_editor_hint()` and `Engine.get_singleton(&"EditorInterface")`.
- **`@export_tool_button`** (4.4+) is the supported way to put a button in the inspector. The older trick, an exported `bool` whose setter does the work, still works but leaves a checkbox in the inspector and a value in the scene file.
- For properties that are not fixed at compile time, implement `_get_property_list()`, `_get()`, `_set()` and optionally `_property_can_revert()`/`_property_get_revert()`; call `notify_property_list_changed()` when the list changes. [Guide 03](03-gdscript.md) covers these in more detail.

---

## 19. `EditorScript`: one-off editor automation

An **`EditorScript`** is a script you run by hand in the editor, for a one-time job: rename 200 nodes, generate a level from a CSV, fix all materials in a folder. It extends `EditorScript`, needs `@tool`, and implements `_run()`. Open it in the Script editor and use **File > Run** (`Ctrl+Shift+X`); `print()` goes to the *Output* panel. `EditorInterface.get_edited_scene_root()` returns the root of the scene that is open in the editor. (Older examples use `EditorScript.get_scene()` and `get_editor_interface()`; both are deprecated and print a warning in 4.8.)

```gdscript
# file: editor/tools/make_spawn_grid.gd
@tool
extends EditorScript
## Adds a 3 x 2 grid of Marker2D spawn points to the open scene.

func _run() -> void:
	var root := EditorInterface.get_edited_scene_root()
	if root == null:
		push_error("Open a scene first.")
		return
	for y in 2:
		for x in 3:
			var marker := Marker2D.new()
			marker.name = "Spawn_%d_%d" % [x, y]
			marker.position = Vector2(x * 64, y * 64)
			root.add_child(marker)
			marker.owner = root  # without an owner the node is not saved with the scene
	print("make_spawn_grid: ", root.name, " now has ", root.get_child_count(), " children")
```

The `owner` line is the classic trap: nodes added in the editor without an owner appear in the Scene dock but vanish when the scene is saved and reopened, because a scene file stores only nodes owned by its root. Also note that `EditorScript` changes are **not undoable**: save or commit first.

*File > Run* cannot be clicked in a headless editor, so to show the result, a tiny plugin runs the same script and saves the scene. (Plugins are explained in the next section; the important lines are `new()`, `_run()` and `save_scene()`.)

```ini
; file: editor/level.tscn
[gd_scene format=3]

[node name="Level" type="Node2D"]
```

```ini
; file: editor/addons/script_runner/plugin.cfg
[plugin]
name="Script Runner"
description="Runs the EditorScript given as --run=res://... and saves the open scene (for headless use)."
author="G13"
version="1.0"
script="script_runner.gd"
```

```gdscript
# file: editor/addons/script_runner/script_runner.gd
@tool
extends EditorPlugin

func _ready() -> void:
	for arg in OS.get_cmdline_user_args():
		if arg.begins_with("--run="):
			if EditorInterface.get_edited_scene_root() == null:
				await scene_changed  # plugins start before the editor opens scenes
			var editor_script: EditorScript = load(arg.trim_prefix("--run=")).new()
			editor_script._run()
			EditorInterface.save_scene()
```

```ini
; file: editor/project.godot
config_version=5

[application]
config/name="G13 Editor"

[editor_plugins]
enabled=PackedStringArray("res://addons/script_runner/plugin.cfg")
```

```console
$ godot --headless --no-header -e --path editor res://level.tscn --quit-after 10 -- --run=res://tools/make_spawn_grid.gd
...
make_spawn_grid: Level now has 6 children
...
ERROR: Parameter "t" is null.
   at: texture_2d_get (./servers/rendering/dummy/storage/texture_storage.h:110)
   GDScript backtrace (most recent call first):
       [0] _ready (res://addons/script_runner/script_runner.gd:12)
...
$ grep -o 'node name="[^"]*" type="[^"]*"' editor/level.tscn
node name="Level" type="Node2D"
node name="Spawn_0_0" type="Marker2D"
node name="Spawn_1_0" type="Marker2D"
node name="Spawn_2_0" type="Marker2D"
node name="Spawn_0_1" type="Marker2D"
node name="Spawn_1_1" type="Marker2D"
node name="Spawn_2_1" type="Marker2D"
```

The `ERROR: Parameter "t" is null` line comes from saving: the editor renders a thumbnail of the scene for the FileSystem dock, and the headless editor's dummy renderer has no textures. It is harmless and does not appear in a normal editor. The saved file also contains a `uid` for the scene and a random `unique_id` for each node, which the editor writes in recent 4.x versions (4.7 does too); that is why the command above extracts only names and types.

---

## 20. `EditorPlugin` basics

An **editor plugin** is a folder under `res://addons/<name>/` with a `plugin.cfg` and a script that extends **`EditorPlugin`**. When the plugin is enabled, the editor instantiates the script and adds it to the editor's own scene tree, so `_enter_tree()` runs when the plugin starts (editor startup or enabling) and `_exit_tree()` when it stops (editor shutdown or disabling). Everything a plugin adds in `_enter_tree()` it must remove in `_exit_tree()`, or disabling and re-enabling the plugin leaves duplicates behind.

### `plugin.cfg` and enabling

```ini
; file: editor/addons/hello_tools/plugin.cfg
[plugin]
name="Hello Tools"
description="Shows the basic EditorPlugin extension points."
author="G13"
version="1.2.0"
script="hello_tools.gd"
```

`name`, `description`, `author` and `version` are shown in **Project > Project Settings > Plugins**; `script` is relative to the `plugin.cfg` folder. You can create this skeleton with the **Create New Plugin** button on that tab (it also offers to write the script in C# in the .NET editor). Ticking **Enable** there writes the plugin to `project.godot`:

```ini
; file: editor/project.godot
config_version=5

[application]
config/name="G13 Editor"

[editor_plugins]
enabled=PackedStringArray("res://addons/hello_tools/plugin.cfg")
```

### The plugin script

```gdscript
# file: editor/addons/hello_tools/hello_tools.gd
@tool
extends EditorPlugin

const MENU_COUNT := "Hello: Count Nodes"
const SUBMENU := "Hello"

var _toolbar_button: Button
var _submenu: PopupMenu


func _enter_tree() -> void:
	print("[hello] _enter_tree, plugin version ", get_plugin_version())

	# 1. Project > Tools menu: a plain item and a submenu.
	add_tool_menu_item(MENU_COUNT, count_nodes)
	_submenu = PopupMenu.new()
	_submenu.add_item("Say hi", 0)
	_submenu.add_item("Say bye", 1)
	_submenu.id_pressed.connect(func(id: int) -> void: print("[hello] submenu item ", id))
	add_tool_submenu_item(SUBMENU, _submenu)

	# 2. A button in the 2D editor's toolbar.
	_toolbar_button = Button.new()
	_toolbar_button.text = "Hello"
	_toolbar_button.pressed.connect(count_nodes)
	add_control_to_container(CONTAINER_CANVAS_EDITOR_MENU, _toolbar_button)

	# 3. A custom type in the Create New Node dialog: base class + script + icon.
	var icon := EditorInterface.get_editor_theme().get_icon(&"Marker2D", &"EditorIcons")
	add_custom_type("Waypoint", "Marker2D", preload("waypoint.gd"), icon)

	# 4. Editor events.
	scene_changed.connect(func(root: Node) -> void: print("[hello] scene_changed: ", root.name if root else "none"))
	resource_saved.connect(func(res: Resource) -> void: print("[hello] saved ", res.resource_path))


func _ready() -> void:
	print("[hello] _ready, editor scale ", EditorInterface.get_editor_scale())
	if "--selftest" in OS.get_cmdline_user_args():
		count_nodes()  # what the menu item would do: no scene is open yet
		await scene_changed
		count_nodes()  # now the scene from the command line is open


func _exit_tree() -> void:
	remove_tool_menu_item(MENU_COUNT)
	remove_tool_menu_item(SUBMENU)  # also removes the submenu
	remove_control_from_container(CONTAINER_CANVAS_EDITOR_MENU, _toolbar_button)
	_toolbar_button.queue_free()
	remove_custom_type("Waypoint")
	print("[hello] _exit_tree")


# Called only when the user enables/disables the plugin, not at every editor start.
func _enable_plugin() -> void:
	print("[hello] enabled: a good place for add_autoload_singleton()")


func _disable_plugin() -> void:
	print("[hello] disabled: undo what _enable_plugin did")


func count_nodes() -> void:
	var root := EditorInterface.get_edited_scene_root()
	if root == null:
		print("[hello] no scene open")
		return
	var count := root.find_children("*", "", true, false).size() + 1
	print("[hello] scene '%s' has %d nodes" % [root.name, count])
```

```gdscript
# file: editor/addons/hello_tools/waypoint.gd
@tool
extends Marker2D

@export var wait_time: float = 1.0
```

```console
$ godot --headless --no-header -e --path editor res://level.tscn --quit-after 10 -- --selftest
...
[hello] _enter_tree, plugin version 1.2.0
[hello] _ready, editor scale 1.0
[hello] no scene open
...
[hello] scene_changed: Level
[hello] scene 'Level' has 7 nodes
[hello] _exit_tree
```

What the run shows: `_enter_tree()` runs while the editor initializes plugins, before the project scan finishes; `_ready()` follows right after it. Both run **before the editor opens any scene**, so `get_edited_scene_root()` is still `null` there: wait for the `scene_changed` signal (or react to the user later, as a menu item does). `_exit_tree()` runs when the editor quits. `_enable_plugin()` did not run: the plugin was already enabled in `project.godot`, nobody ticked the checkbox.

### The extension points at a glance

| Method on `EditorPlugin` | Adds |
|---|---|
| `add_tool_menu_item()`, `add_tool_submenu_item()` | entries in **Project > Tools** |
| `add_control_to_container(CONTAINER_*, control)` | controls in toolbars (2D, 3D, inspector bottom, project settings tabs) |
| `add_dock(EditorDock)` | a dock, a bottom panel or (new in 4.8) a main screen (section [21](#21-docks-and-the-48-dock-system)) |
| `add_custom_type(name, base, script, icon)` | an entry in *Create New Node* or *New Resource* |
| `add_autoload_singleton(name, path)` | an autoload in the project (usually in `_enable_plugin()`) |
| `add_inspector_plugin()` | custom inspector widgets (section [23](#23-inspector-plugins)) |
| `add_import_plugin()`, `add_scene_format_importer_plugin()`, `add_scene_post_import_plugin()` | importers (sections [24](#24-import-plugins), [26](#26-scene-post-import-scripts)) |
| `add_export_plugin()`, `add_export_platform()` | export hooks (section [25](#25-export-plugins)) |
| `add_node_3d_gizmo_plugin()` | 3D gizmos (section [27](#27-3d-gizmo-plugins)) |
| `add_context_menu_plugin()` | entries in the context menus of the Scene dock, FileSystem dock, script editor and others |
| `add_debugger_plugin()` | tabs in the *Debugger* panel and messages from the running game |
| `add_translation_parser_plugin()`, `add_resource_conversion_plugin()`, `add_undo_redo_inspector_hook_callback()` | more specialized hooks |

And the virtual methods the editor calls:

| Virtual | When |
|---|---|
| `_handles(object)` | the user selects an object; return `true` to "own" objects of your type |
| `_edit(object)`, `_make_visible(visible)` | the editor gives you the selected object, and shows/hides your UI |
| `_forward_canvas_gui_input(event)`, `_forward_3d_gui_input(camera, event)` | mouse and keyboard input in the 2D/3D viewport while your object is selected; return `true` (or `AFTER_GUI_INPUT_STOP`) to consume it |
| `_forward_canvas_draw_over_viewport(overlay)` | draw over the 2D viewport (call `update_overlays()` to redraw) |
| `_get_state()`, `_set_state()`, `_get_window_layout()`, `_set_window_layout()` | save and restore your plugin's state per scene / per editor layout |
| `_apply_changes()`, `_save_external_data()`, `_get_unsaved_status()` | before saving, to flush your own editors' data |
| `_build()` | before running the project; return `false` to cancel the run |
| `_enable_plugin()`, `_disable_plugin()` | the user toggles the plugin |

**`add_custom_type` versus `class_name`.** A custom type creates a node of the base type with the script attached; it exists only while the plugin is enabled. A `class_name` script with `@icon("res://...")` appears in the same dialogs, works without a plugin and can be used as a type in code, so it is usually the better choice. Custom types remain useful when the plugin should decide at run time which types to offer.

**Distributing a plugin.** Everything lives in `addons/<name>/`, so sharing a plugin is copying that folder. The **Asset Store** (the 4.8 name of the asset library tab in the editor) installs plugins into `addons/`; plugins can also be installed from a ZIP with the *Import* button in the same screen. Keep resource paths in the plugin relative (`preload("waypoint.gd")`) or under `res://addons/<name>/`, so the folder works in any project.

---

## 21. Docks and the 4.8 dock system

### `EditorDock`

Since Godot 4.6, every dock in the editor (Scene, FileSystem, Inspector, the bottom panels) is an **`EditorDock`**, a `MarginContainer` that knows its title, icon, default slot, allowed layouts and shortcut. Plugins create one, put their UI inside, and call `add_dock()`. The editor then handles moving it between slots, floating it in its own window, closing it (*Editor > Editor Docks* menu) and remembering its place in the editor layout. `EditorDock` is marked **experimental** in the class reference: its API may still change.

**New in 4.8: main screens are docks too.** The workspaces in the top bar (2D, 3D, Script, Game, Asset Store) used to be special "main screen plugins". In 4.8 they are `EditorDock`s in the new slot **`DOCK_SLOT_MAIN_SCREEN`**, the script editor's class `ScriptEditor` now inherits `EditorDock`, and the new layout flag `DOCK_LAYOUT_MAIN_SCREEN` lets a dock live there. A plugin that wants its own workspace tab now simply adds a dock with that slot. Main screen docks can even be made floating (the script editor's *Make Floating* now uses this). Other 4.8 additions: `EditorInterface.get_dock_by_name()`, `EditorDock.allow_switch_screen` (may the editor switch away from this main screen when the user selects a node that the 2D or 3D screen handles) and the virtual `_update_layout_and_slot()`, which replaces `_update_layout()`.

| `EditorDock` member | Meaning |
|---|---|
| `title`, `title_color`, `dock_icon` / `icon_name` | the tab: text, color, icon (a texture, or an editor icon name such as `&"Node"`) |
| `default_slot` | where `add_dock()` puts it the first time: `DOCK_SLOT_LEFT_UL` ... `DOCK_SLOT_RIGHT_BR`, `DOCK_SLOT_BOTTOM`, `DOCK_SLOT_BOTTOM_L`/`_R`, `DOCK_SLOT_MAIN_SCREEN` (4.8), or `DOCK_SLOT_NONE` (closed) |
| `available_layouts` | bit flags: `DOCK_LAYOUT_VERTICAL` (side slots), `DOCK_LAYOUT_HORIZONTAL` (bottom), `DOCK_LAYOUT_FLOATING`, `DOCK_LAYOUT_MAIN_SCREEN` (4.8); default: vertical + floating |
| `layout_key` | the key under which the editor saves the dock's position (defaults to the title) |
| `closable`, `global`, `transient` | whether the user can close it, whether it appears in *Editor > Editor Docks*, whether layouts open/close it |
| `dock_shortcut` | a shortcut that opens and focuses the dock |
| `open()`, `close()`, `make_visible()`; signals `opened`, `closed` | control it from code |
| `_save_layout_to_config()`, `_load_layout_from_config()` | persist the dock's own UI state with the editor layout |
| `_update_layout_and_slot(layout, slot)` | react to being moved (for example, switch a `BoxContainer` between vertical and horizontal) |

### A plugin with three docks

```gdscript
# file: editor/addons/dock_demo/scene_stats_dock.gd
@tool
extends EditorDock
## A side dock that lists the node types of the open scene.

var _list: ItemList
var _box: BoxContainer
var _sort_by_count := true


func _init() -> void:
	title = "Scene Stats"
	icon_name = &"Info"
	default_slot = DOCK_SLOT_RIGHT_BL
	available_layouts = DOCK_LAYOUT_VERTICAL | DOCK_LAYOUT_HORIZONTAL | DOCK_LAYOUT_FLOATING
	_box = BoxContainer.new()  # a plain BoxContainer can switch orientation; VBoxContainer cannot
	_box.vertical = true
	add_child(_box)
	var refresh := Button.new()
	refresh.text = "Refresh"
	refresh.pressed.connect(refresh_stats)
	_box.add_child(refresh)
	_list = ItemList.new()
	_list.size_flags_vertical = Control.SIZE_EXPAND_FILL
	_box.add_child(_list)


func refresh_stats() -> Dictionary:
	var counts := {}
	var root := EditorInterface.get_edited_scene_root()
	if root:
		for node: Node in [root] + root.find_children("*", "", true, false):
			var script: Script = node.get_script()
			var type_name := script.get_global_name() if script and script.get_global_name() else node.get_class()
			counts[type_name] = counts.get(type_name, 0) + 1
	_list.clear()
	for type_name: String in counts:
		_list.add_item("%s: %d" % [type_name, counts[type_name]])
	return counts


# Called when the dock is moved: lay out horizontally at the bottom.
func _update_layout_and_slot(layout: int, slot: int) -> void:
	_box.vertical = layout != DOCK_LAYOUT_HORIZONTAL
	print("[docks] Scene Stats moved: layout ", layout, ", slot ", slot)


# Saved and restored with the editor layout (editor_layout.cfg).
func _save_layout_to_config(config: ConfigFile, section: String) -> void:
	config.set_value(section, "sort_by_count", _sort_by_count)


func _load_layout_from_config(config: ConfigFile, section: String) -> void:
	_sort_by_count = config.get_value(section, "sort_by_count", true)
```

```gdscript
# file: editor/addons/dock_demo/dock_demo.gd
@tool
extends EditorPlugin

var _stats: EditorDock
var _log: EditorDock
var _board: EditorDock


func _enter_tree() -> void:
	# 1. A side dock: a class that extends EditorDock.
	_stats = preload("scene_stats_dock.gd").new()
	add_dock(_stats)

	# 2. A bottom panel (what add_control_to_bottom_panel() used to do).
	_log = EditorDock.new()
	_log.title = "Plugin Log"
	_log.icon_name = &"Script"
	_log.default_slot = EditorDock.DOCK_SLOT_BOTTOM
	_log.available_layouts = EditorDock.DOCK_LAYOUT_HORIZONTAL | EditorDock.DOCK_LAYOUT_FLOATING
	var shortcut := Shortcut.new()
	var key := InputEventKey.new()
	key.keycode = KEY_L
	key.alt_pressed = true
	shortcut.events = [key]
	_log.dock_shortcut = shortcut
	var text := TextEdit.new()
	text.text = "log goes here"
	_log.add_child(text)
	add_dock(_log)

	# 3. New in 4.8: a main screen (a tab next to 2D, 3D, Script, Game).
	_board = EditorDock.new()
	_board.title = "Board"
	_board.icon_name = &"GraphEdit"
	_board.default_slot = EditorDock.DOCK_SLOT_MAIN_SCREEN
	_board.available_layouts = EditorDock.DOCK_LAYOUT_MAIN_SCREEN | EditorDock.DOCK_LAYOUT_FLOATING
	var label := Label.new()
	label.text = "A whole workspace for the plugin"
	_board.add_child(label)
	add_dock(_board)

	for dock: EditorDock in [_stats, _log, _board]:
		print("[docks] '%s' added, parent %s" % [dock.title, dock.get_parent().get_class()])


func _ready() -> void:
	await get_tree().process_frame
	print("[docks] get_dock_by_name('Board') is ours: ", EditorInterface.get_dock_by_name("Board") == _board)
	print("[docks] built-in docks: ", ["Scene", "FileSystem", "Inspector", "2D", "3D", "Script"].map(
			func(n: String) -> String: return EditorInterface.get_dock_by_name(n).get_class()))
	_board.make_visible()
	if EditorInterface.get_edited_scene_root() == null:
		await scene_changed
	print("[docks] Board visible: ", _board.is_visible_in_tree(), ", 2D visible: ", EditorInterface.get_dock_by_name("2D").is_visible_in_tree())
	print("[docks] stats: ", _stats.refresh_stats())


func _exit_tree() -> void:
	for dock: EditorDock in [_stats, _log, _board]:
		remove_dock(dock)
		dock.queue_free()
```

```ini
; file: editor/addons/dock_demo/plugin.cfg
[plugin]
name="Dock Demo"
description="A side dock, a bottom dock and a main screen dock."
author="G13"
version="1.0"
script="dock_demo.gd"
```

```ini
; file: editor/project.godot
config_version=5

[application]
config/name="G13 Editor"

[editor_plugins]
enabled=PackedStringArray("res://addons/dock_demo/plugin.cfg")
```

```console
$ godot --headless --no-header -e --path editor res://rings.tscn --quit-after 10
...
[docks] Scene Stats moved: layout 1, slot 5
[docks] 'Scene Stats' added, parent SideDockTabContainer
[docks] 'Plugin Log' added, parent EditorBottomPanel
[docks] 'Board' added, parent EditorMainScreen
...
[docks] get_dock_by_name('Board') is ours: true
[docks] built-in docks: ["SceneTreeDock", "FileSystemDock", "InspectorDock", "CanvasItemEditor", "Node3DEditor", "ScriptEditor"]
...
Ring 'Good' _ready in the editor, warnings: []
Ring 'Nested' _ready in the editor, warnings: ["Rings should not be nested inside rings."]
Ring 'Bad' _ready in the editor, warnings: ["Radius must be positive."]
[docks] Board visible: true, 2D visible: false
[docks] stats: { "Node2D": 1, &"Ring": 3 }
```

The parents show where each dock went: a side slot, the bottom panel and the editor's main screen container. `make_visible()` on the main screen dock switched the workspace away from 2D, exactly as clicking its tab would.

### Legacy main screen plugins still work

Before 4.8 a plugin made a main screen by overriding `_has_main_screen()` (return `true`), `_get_plugin_name()` (the tab text), `_get_plugin_icon()` and `_make_visible(visible)`, and by adding its control to `EditorInterface.get_editor_main_screen()`. In 4.8 `_has_main_screen()`, `_get_plugin_icon()` and `get_editor_main_screen()` are **deprecated but still work**: the editor wraps such plugins in a compatibility dock, and `get_editor_main_screen()` now returns a `LegacyMainScreenContainer` meant only for them. `EditorInterface.set_main_screen_editor("Script")` is deprecated too; use `get_dock_by_name("Script").make_visible()`. Section [31](#31-legacy-you-will-still-see) lists the replacements.

---

## 22. Undo and redo in plugins

Every change a plugin makes to a scene or a resource should go through **`EditorUndoRedoManager`** (`get_undo_redo()` in a plugin, `EditorInterface.get_editor_undo_redo()` anywhere). It records an **action** as a list of "do" and "undo" operations, performs the "do" part on commit, and adds the action to the right history: every open scene has its own history, and there is a global one for changes that are not tied to a scene. `Ctrl+Z` in the editor then undoes your action like any built-in one, and the scene is marked as unsaved.

```gdscript
# file: editor/addons/undo_demo/undo_demo.gd
@tool
extends EditorPlugin


func _ready() -> void:
	if not "--selftest" in OS.get_cmdline_user_args():
		return
	await scene_changed  # wait until the editor has opened the scene
	var root := EditorInterface.get_edited_scene_root()
	add_marker(root, Vector2(100, 50))
	print("[undo] after add:  ", _names(root))
	rename_all_markers(root, "Spawn")
	print("[undo] after rename: ", _names(root))

	var ur := get_undo_redo()
	var history := ur.get_history_undo_redo(ur.get_object_history_id(root))
	print("[undo] scene history id ", ur.get_object_history_id(root), ", current action: ", history.get_current_action_name())
	history.undo()
	print("[undo] after undo: ", _names(root))
	history.undo()
	print("[undo] after undo: ", _names(root))
	history.redo()
	print("[undo] after redo: ", _names(root), ", scene unsaved: ", EditorInterface.get_unsaved_scenes().size() > 0)


func add_marker(root: Node, pos: Vector2) -> void:
	var marker := Marker2D.new()
	marker.name = "Marker"
	marker.position = pos
	var ur := get_undo_redo()
	ur.create_action("Add Marker", UndoRedo.MERGE_DISABLE, root)
	ur.add_do_method(root, "add_child", marker, true)
	ur.add_do_property(marker, "owner", root)     # after add_child, so the owner is an ancestor
	ur.add_do_reference(marker)                   # keep the node alive while the action is in the history
	ur.add_undo_method(root, "remove_child", marker)
	ur.commit_action()                            # runs the "do" operations now


func rename_all_markers(root: Node, prefix: String) -> void:
	var ur := get_undo_redo()
	ur.create_action("Rename Markers", UndoRedo.MERGE_DISABLE, root)
	var i := 0
	for child in root.get_children():
		if child is Marker2D:
			ur.add_do_property(child, "name", "%s%d" % [prefix, i])
			ur.add_undo_property(child, "name", child.name)
			i += 1
	ur.commit_action()


func _names(root: Node) -> Array:
	return root.get_children().map(func(n: Node) -> String: return n.name)
```

```ini
; file: editor/addons/undo_demo/plugin.cfg
[plugin]
name="Undo Demo"
description="EditorUndoRedoManager in practice."
author="G13"
version="1.0"
script="undo_demo.gd"
```

```ini
; file: editor/project.godot
config_version=5

[application]
config/name="G13 Editor"

[editor_plugins]
enabled=PackedStringArray("res://addons/undo_demo/plugin.cfg")
```

```console
$ godot --headless --no-header -e --path editor res://level.tscn --quit-after 10 -- --selftest
...
[undo] after add:  ["Spawn_0_0", "Spawn_1_0", "Spawn_2_0", "Spawn_0_1", "Spawn_1_1", "Spawn_2_1", "Marker"]
[undo] after rename: ["Spawn0", "Spawn1", "Spawn2", "Spawn3", "Spawn4", "Spawn5", "Spawn6"]
[undo] scene history id 1, current action: Rename Markers
[undo] after undo: ["Spawn_0_0", "Spawn_1_0", "Spawn_2_0", "Spawn_0_1", "Spawn_1_1", "Spawn_2_1", "Marker"]
[undo] after undo: ["Spawn_0_0", "Spawn_1_0", "Spawn_2_0", "Spawn_0_1", "Spawn_1_1", "Spawn_2_1"]
[undo] after redo: ["Spawn_0_0", "Spawn_1_0", "Spawn_2_0", "Spawn_0_1", "Spawn_1_1", "Spawn_2_1", "Marker"], scene unsaved: true
```

How to write good actions:

- **Name actions for the user**: the name appears in *Edit > Undo "Add Marker"* and in the *History* dock.
- **One action per user gesture.** Group all the operations of one click into one action, as `rename_all_markers` does.
- **Order matters.** "Do" operations run in the order added; "undo" operations run in the order added too, unless `backward_undo_ops` is `true` in `create_action()`, which reverses them (handy when undo must mirror do step by step).
- **References**: `add_do_reference(node)` keeps a node that was created by the action alive while the action can be redone, and frees it when the action is dropped from history; `add_undo_reference()` does the same for nodes removed by an action.
- **Merging**: `UndoRedo.MERGE_ENDS` merges consecutive actions with the same name, keeping the first "undo" and the last "do": use it for drags and sliders, so one drag is one undo step. `MERGE_ALL` merges all operations.
- **History**: `create_action()` picks the history from the objects you touch, or from `custom_context`; changes to a node of the open scene go to that scene's history, changes to other objects to the global one (`EditorUndoRedoManager.GLOBAL_HISTORY`, id 0).
- Changes made through the **inspector** (including custom `EditorProperty` widgets, next section) are recorded automatically.

---

## 23. Inspector plugins

An **`EditorInspectorPlugin`** customizes how the inspector shows objects. The inspector asks every registered plugin `_can_handle(object)` when it inspects an object, then calls `_parse_begin()`, `_parse_category()`, `_parse_group()`, `_parse_property()` for each property, and `_parse_end()`. In those callbacks the plugin can add controls (`add_custom_control()`), replace a property's editor (`add_property_editor()`, then return `true` from `_parse_property()` to hide the default one), or edit several properties with one widget (`add_property_editor_for_multiple_properties()`).

A property editor is an **`EditorProperty`**: it shows the value of `get_edited_object()[get_edited_property()]` in `_update_property()`, and reports changes with `emit_changed(property, value)`. The inspector then applies the change **with undo/redo**.

This example replaces the editor of an integer `stars` property with five star buttons:

```gdscript
# file: editor/review.gd
@tool
class_name Review
extends Resource

@export var title: String = ""
@export_range(0, 5) var stars: int = 0
```

```gdscript
# file: editor/addons/stars/stars_property.gd
@tool
extends EditorProperty
## Five toggle buttons for an int property in the range 0..5.

var _buttons: Array[Button] = []
var _updating := false


func _init() -> void:
	var row := HBoxContainer.new()
	add_child(row)
	for i in 5:
		var button := Button.new()
		button.text = "*"
		button.toggle_mode = true
		button.flat = true
		button.pressed.connect(set_stars.bind(i + 1))
		row.add_child(button)
		add_focusable(button)  # lets the inspector give focus to it
		_buttons.append(button)


# Called by the inspector when the property's value changes (also on undo).
func _update_property() -> void:
	var value: int = get_edited_object()[get_edited_property()]
	_updating = true
	for i in 5:
		_buttons[i].button_pressed = i < value
	_updating = false


func set_stars(count: int) -> void:
	if _updating:
		return
	emit_changed(get_edited_property(), count)  # the inspector records an undo action
```

```gdscript
# file: editor/addons/stars/stars_inspector.gd
@tool
extends EditorInspectorPlugin

const StarsProperty := preload("stars_property.gd")


func _can_handle(object: Object) -> bool:
	return object is Review


func _parse_begin(object: Object) -> void:
	var hint := Label.new()
	hint.text = "Rate this review:"
	add_custom_control(hint)


func _parse_property(object: Object, type: Variant.Type, name: String, hint_type: PropertyHint,
		hint_string: String, usage_flags: int, wide: bool) -> bool:
	if name == "stars" and type == TYPE_INT:
		add_property_editor(name, StarsProperty.new())
		return true  # true = replace the default editor
	return false
```

```gdscript
# file: editor/addons/stars/stars_plugin.gd
@tool
extends EditorPlugin

var _inspector_plugin: EditorInspectorPlugin


func _enter_tree() -> void:
	_inspector_plugin = preload("stars_inspector.gd").new()
	add_inspector_plugin(_inspector_plugin)


func _exit_tree() -> void:
	remove_inspector_plugin(_inspector_plugin)


func _ready() -> void:
	if not "--selftest" in OS.get_cmdline_user_args():
		return
	# Inspect a resource, find our widget, and "click" the fourth star.
	var review: Review = load("res://good_review.tres")
	EditorInterface.inspect_object(review)
	await get_tree().process_frame
	var widgets := EditorInterface.get_inspector().find_children("*", "EditorProperty", true, false).filter(
			func(p: EditorProperty) -> bool: return p.get_script() == preload("stars_property.gd"))
	print("[stars] custom editors in the inspector: ", widgets.size(), ", stars = ", review.stars)
	widgets[0].set_stars(4)
	print("[stars] after clicking the 4th star: stars = ", review.stars)
	var ur := get_undo_redo()
	var history := ur.get_history_undo_redo(ur.get_object_history_id(review))
	print("[stars] undo action: ", history.get_current_action_name())
	history.undo()
	print("[stars] after undo: stars = ", review.stars)
```

```ini
; file: editor/addons/stars/plugin.cfg
[plugin]
name="Stars"
description="A star-rating editor for Review.stars."
author="G13"
version="1.0"
script="stars_plugin.gd"
```

```ini
; file: editor/good_review.tres
[gd_resource type="Resource" script_class="Review" format=3]

[ext_resource type="Script" path="res://review.gd" id="1"]

[resource]
script = ExtResource("1")
title = "Great game"
stars = 2
```

```ini
; file: editor/project.godot
config_version=5

[application]
config/name="G13 Editor"

[editor_plugins]
enabled=PackedStringArray("res://addons/stars/plugin.cfg")
```

```console
$ godot --headless --no-header -e --path editor --quit-after 10 -- --selftest
...
[stars] custom editors in the inspector: 1, stars = 2
[stars] after clicking the 4th star: stars = 4
[stars] undo action: Set stars
[stars] after undo: stars = 2
...
```

The undo action was created by the inspector, not by our code: `emit_changed()` is all an `EditorProperty` needs to do. Other useful parts: `_set_read_only()`, `set_bottom_editor()` (a widget that spans the full width below the label, as resources and curves use), `label` and `checkable`/`checked` properties, and the signal `property_changed` if you need to know about edits.

---

## 24. Import plugins

Godot never loads source assets directly in a game. The editor **imports** each file (PNG, WAV, glTF, ...) once, writes an engine-ready resource into `.godot/imported/`, and records the mapping in a `<file>.import` file next to the source ([guide 04](04-resources-data-and-saving.md) explains the import system). An **`EditorImportPlugin`** adds an importer for a new file extension, with its own import options in the *Import* dock.

This importer reads a simple `key = value` text format (`.kv`) into a resource:

```gdscript
# file: editor/addons/kv_import/kv_importer.gd
@tool
extends EditorImportPlugin

func _get_importer_name() -> String: return "g13.kv_table"     # unique and stable: stored in .import files
func _get_visible_name() -> String: return "Key-Value Table"
func _get_recognized_extensions() -> PackedStringArray: return PackedStringArray(["kv"])
func _get_save_extension() -> String: return "tres"
func _get_resource_type() -> String: return "Resource"
func _get_priority() -> float: return 1.0
func _get_import_order() -> int: return IMPORT_ORDER_DEFAULT
func _get_format_version() -> int: return 1                     # bump to force reimport of all files
func _get_preset_count() -> int: return 2
func _get_preset_name(preset_index: int) -> String: return ["Default", "Uppercase keys"][preset_index]


func _get_import_options(path: String, preset_index: int) -> Array[Dictionary]:
	return [
		{"name": "uppercase_keys", "default_value": preset_index == 1},
		{"name": "numbers_as_int", "default_value": true},
	]


func _get_option_visibility(path: String, option_name: StringName, options: Dictionary) -> bool:
	return true


func _import(source_file: String, save_path: String, options: Dictionary,
		platform_variants: Array[String], gen_files: Array[String]) -> Error:
	var file := FileAccess.open(source_file, FileAccess.READ)
	if file == null:
		return FileAccess.get_open_error()
	var data := {}
	while not file.eof_reached():
		var line := file.get_line().strip_edges()
		if line.is_empty() or line.begins_with("#"):
			continue
		var parts := line.split("=", true, 1)
		if parts.size() != 2:
			push_error("%s: bad line '%s'" % [source_file, line])
			return ERR_PARSE_ERROR
		var key := parts[0].strip_edges()
		var value: Variant = parts[1].strip_edges()
		if options.numbers_as_int and (value as String).is_valid_int():
			value = (value as String).to_int()
		data[key.to_upper() if options.uppercase_keys else key] = value
	var resource := Resource.new()
	resource.set_meta(&"data", data)
	print("[kv] imported %s -> %s.%s" % [source_file, save_path.get_file(), _get_save_extension()])
	return ResourceSaver.save(resource, "%s.%s" % [save_path, _get_save_extension()])
```

```gdscript
# file: editor/addons/kv_import/kv_import_plugin.gd
@tool
extends EditorPlugin

var _importer: EditorImportPlugin


func _enter_tree() -> void:
	_importer = preload("kv_importer.gd").new()
	add_import_plugin(_importer)


func _exit_tree() -> void:
	remove_import_plugin(_importer)
	_importer = null
```

```ini
; file: editor/addons/kv_import/plugin.cfg
[plugin]
name="KV Import"
description="Imports .kv key-value files."
author="G13"
version="1.0"
script="kv_import_plugin.gd"
```

```ini
; file: editor/project.godot
config_version=5

[application]
config/name="G13 Editor"

[editor_plugins]
enabled=PackedStringArray("res://addons/kv_import/plugin.cfg")
```

```console
$ mkdir -p editor/data
$ printf '# monster stats\nname = Slime\nhp = 12\nspeed = 3\n' > editor/data/slime.kv
$ (godot --headless --no-header --path editor --import; true) 2>&1 | grep "^\[kv\]"
[kv] imported res://data/slime.kv -> slime.kv-e603be747220f8b510d68f772eff3345.tres
$ sed -n '1,4p;/^\[params\]/,$p' editor/data/slime.kv.import
[remap]

importer="g13.kv_table"
importer_version=1
[params]

uppercase_keys=false
numbers_as_int=true
```

```gdscript
# file: editor/show_kv.gd
extends SceneTree

func _initialize() -> void:
	var table: Resource = load("res://data/slime.kv")  # load the SOURCE path: Godot follows the .import remap
	print(table.get_meta(&"data"))
	quit()
```

```console
$ godot --headless --no-header --path editor --script show_kv.gd
{ "hp": 12, "name": "Slime", "speed": 3 }
```

Points to know:

- **Load the source path** (`res://data/slime.kv`); Godot follows the `.import` file to the imported resource. The same works in exported games, where only the imported file is packed.
- **The importer name and the options are stored in the `.import` file.** Changing them in the *Import* dock and clicking *Reimport* rewrites it. Keep `_get_importer_name()` stable, and raise `_get_format_version()` when the output format changes so that every file is reimported.
- `_import()` runs in the editor, possibly on a worker thread (`_can_import_threaded()` controls this, default `true`); keep it self-contained.
- Use `gen_files` to report extra files you created, and `platform_variants` for per-platform outputs (`save_path + ".s3tc.tres"`, ...).
- `append_import_external_resource()` imports a file generated during the import (for example, extracted textures) through its own importer.
- For **scene** formats (a level editor's file, a custom 3D format), extend `EditorSceneFormatImporter` instead and register it with `add_scene_format_importer_plugin()`: the result then goes through the standard scene import pipeline and options.

---

## 25. Export plugins

An **`EditorExportPlugin`** hooks into exporting: it sees every exported file, can skip files, add files, add export options to presets, change resources and scenes on the way out, and add platform-specific things (Android libraries and manifest entries, iOS frameworks and plist entries, shared libraries). [Guide 14](14-export-debugging-performance-and-testing.md) covers exporting itself; this is the plugin side.

```gdscript
# file: editor/addons/build_info/build_info_exporter.gd
@tool
extends EditorExportPlugin

var _seen := 0
var _skipped: Array[String] = []


func _get_name() -> String:
	return "BuildInfo"  # required: identifies the plugin


# An extra option in every export preset (Project > Export > Options).
func _get_export_options(platform: EditorExportPlatform) -> Array[Dictionary]:
	return [{
		"option": {"name": "build_info/enabled", "type": TYPE_BOOL},
		"default_value": true,
	}]


func _export_begin(features: PackedStringArray, is_debug: bool, path: String, flags: int) -> void:
	_seen = 0
	_skipped.clear()
	if not get_option("build_info/enabled"):
		return
	print("[export] begin: preset '%s', debug %s, target %s" % [get_export_preset().get_preset_name(), is_debug, path.get_file()])
	print("[export] platform features include 'linux': ", "linux" in features)
	var info := "engine=%s\nfeatures=%s\n" % [Engine.get_version_info().string, ",".join(features)]
	add_file("res://build_info.txt", info.to_utf8_buffer(), false)  # a file that exists only in the export


func _export_file(path: String, type: String, features: PackedStringArray) -> void:
	_seen += 1
	if path.ends_with(".md") or path.begins_with("res://notes/"):
		_skipped.append(path)
		skip()  # leave this file out of the export


func _export_end() -> void:
	print("[export] end: saw %d files, skipped %s" % [_seen, _skipped])
```

```gdscript
# file: editor/addons/build_info/build_info_plugin.gd
@tool
extends EditorPlugin

var _exporter: EditorExportPlugin


func _enter_tree() -> void:
	_exporter = preload("build_info_exporter.gd").new()
	add_export_plugin(_exporter)


func _exit_tree() -> void:
	remove_export_plugin(_exporter)
	_exporter = null
```

```ini
; file: editor/addons/build_info/plugin.cfg
[plugin]
name="Build Info"
description="Adds build_info.txt to exports and skips notes."
author="G13"
version="1.0"
script="build_info_plugin.gd"
```

```ini
; file: editor/project.godot
config_version=5

[application]
config/name="G13 Editor"

[editor_plugins]
enabled=PackedStringArray("res://addons/build_info/plugin.cfg")
```

```ini
; file: editor/export_presets.cfg
[preset.0]

name="Linux"
platform="Linux"
runnable=true
export_filter="all_resources"
include_filter="*.md"
exclude_filter=""
export_path="build/game.x86_64"

[preset.0.options]

build_info/enabled=true
```

`--export-pack` exports only the PCK (no executable), which is enough to see the plugin at work; the plugin's hooks run exactly as for a full export:

```console
$ mkdir -p editor/build
$ printf '# Design notes\n' > editor/NOTES.md
$ (godot --headless --no-header --path editor --export-pack Linux build/game.pck; true) 2>&1 | grep "^\[export\]"
[export] begin: preset 'Linux', debug false, target game.pck
[export] platform features include 'linux': true
[export] end: saw 22 files, skipped ["res://NOTES.md"]
```

```gdscript
# file: editor/read_pck.gd
extends SceneTree

func _initialize() -> void:
	var pck := "res://build/game.pck"
	print("loaded pck: ", ProjectSettings.load_resource_pack(ProjectSettings.globalize_path(pck), true))
	print(FileAccess.get_file_as_string("res://build_info.txt").strip_edges().split("\n")[0])
	print("NOTES.md in pck: ", FileAccess.file_exists("res://NOTES.md") and FileAccess.get_file_as_string("res://NOTES.md") != "# Design notes\n")
	quit()
```

```console
$ godot --headless --no-header --path editor --script read_pck.gd
loaded pck: true
engine=4.8-stable (official)
NOTES.md in pck: false
```

`build_info.txt` is not in the project at all; it exists only in the exported pack. (The last line checks that `NOTES.md` was left out: the file still exists in the project folder itself, but the copy in the pack does not.)

More hooks: `_begin_customize_resources()`/`_customize_resource()` and `_begin_customize_scenes()`/`_customize_scene()` (4.1+) let you **modify** resources and scenes as they are exported (strip editor-only nodes, bake data, compress); they are cached between exports, keyed by `_get_customization_configuration_hash()`. `add_shared_object()` adds native libraries, `_get_export_features()` adds custom feature tags, and the Android (`_get_android_libraries()`, `_get_android_manifest_*()`) and Apple (`add_apple_embedded_platform_*()`, including the 4.8 `add_apple_embedded_platform_spm_package()` for Swift packages) methods integrate native SDKs.

---

## 26. Scene post-import scripts

When Godot imports a 3D scene (glTF, `.blend`, FBX), you can run a script on the result before it is saved: an **`EditorScenePostImport`** script. It receives the imported scene root and returns the scene to save. Typical jobs: add scripts or metadata from node names, replace placeholder nodes, set up collision layers, create `AnimationTree`s.

First a glTF file to import. Instead of shipping a binary, this script builds a scene in code and writes it with `GLTFDocument` (useful to know in itself). The `-col` suffix is one of Godot's **import hints**: the importer turns such a mesh into a mesh with a static collision body.

```gdscript
# file: editor/make_level_gltf.gd
extends SceneTree

func _initialize() -> void:
	var root := Node3D.new()
	root.name = "Level"
	for node_name: String in ["Crate-col", "Lamp", "Barrel-col"]:
		var mesh := MeshInstance3D.new()
		mesh.name = node_name
		mesh.mesh = BoxMesh.new()
		root.add_child(mesh)
		mesh.owner = root
	var document := GLTFDocument.new()
	var state := GLTFState.new()
	document.append_from_scene(root, state)
	print("write: ", error_string(document.write_to_filesystem(state, "res://models/level.gltf")))
	root.free()
	quit()
```

```gdscript
# file: editor/models/level_post_import.gd
@tool
extends EditorScenePostImport

# Runs in the editor after the importer built the scene, before it is saved.
func _post_import(scene: Node) -> Object:
	print("[post-import] ", get_source_file(), ": root '", scene.name, "'")
	for node in scene.find_children("*", "MeshInstance3D"):
		node.set_meta(&"tagged_by", "level_post_import.gd")
		if node.name.begins_with("Lamp"):
			var light := OmniLight3D.new()
			light.name = "Light"
			node.add_child(light)
			light.owner = scene  # nodes you add need the scene root as owner, or they are not saved
	return scene  # return the (possibly replaced) root
```

```console
$ mkdir -p editor/models
$ godot --headless --no-header --path editor --script make_level_gltf.gd
write: OK
$ (godot --headless --path editor --import; true) > /dev/null 2>&1
$ grep -n "import_script/path" editor/models/level.gltf.import
39:import_script/path=""
```

The script is chosen per file in the *Import* dock (*Import Script > Path*) and stored as `import_script/path` in the `.import` file. Here the same edit is done with `sed`, and the next `--import` notices the changed options and reimports:

Godot notices a changed `.import` file by its modification time, in whole **seconds**; an edit within the same second as the previous import goes unnoticed, hence the `sleep 1` (in the editor you click *Reimport* instead).

```console
$ sleep 1
$ sed -i 's|^import_script/path=""|import_script/path="res://models/level_post_import.gd"|' editor/models/level.gltf.import
$ (godot --headless --no-header --path editor --import; true) 2>&1 | grep "^\[post-import\]"
[post-import] res://models/level.gltf: root 'Level'
```

```gdscript
# file: editor/show_level.gd
extends SceneTree

func _initialize() -> void:
	var level: Node = load("res://models/level.gltf").instantiate()
	for node in level.find_children("*", "", true, false):
		print(level.get_path_to(node), " (", node.get_class(), ") ", node.get_meta(&"tagged_by", ""))
	level.free()
	quit()
```

```console
$ godot --headless --no-header --path editor --script show_level.gd
Crate (MeshInstance3D) level_post_import.gd
Crate/StaticBody3D (StaticBody3D)
Crate/StaticBody3D/CollisionShape3D (CollisionShape3D)
Lamp (MeshInstance3D) level_post_import.gd
Lamp/Light (OmniLight3D)
Barrel (MeshInstance3D) level_post_import.gd
Barrel/StaticBody3D (StaticBody3D)
Barrel/StaticBody3D/CollisionShape3D (CollisionShape3D)
```

`Crate-col` became a mesh named `Crate` with a `StaticBody3D` and a collision shape (the import hint), and every mesh carries the metadata set by the post-import script.

For logic that should apply to **all** imported scenes, with its own options in the *Advanced Import Settings* dialog, write an **`EditorScenePostImportPlugin`** instead and register it with `add_scene_post_import_plugin()` in an editor plugin; it gets callbacks at several stages of the import (`_pre_process`, `_internal_process` per node, `_post_process`).

---

## 27. 3D gizmo plugins

A **gizmo** is what the 3D editor draws for a node: the light's range sphere, the camera's frustum, the collision shape's wireframe, and the handles you drag to change them. **`EditorNode3DGizmoPlugin`** adds gizmos for your own node types.

```gdscript
# file: editor/beacon.gd
@tool
class_name Beacon
extends Node3D
## A point with a radius, e.g. for a trigger zone. Draws nothing in the game.

@export var radius: float = 2.0:
	set(value):
		radius = maxf(value, 0.1)
		update_gizmos()  # ask the editor to redraw this node's gizmos
```

```gdscript
# file: editor/addons/beacon_gizmo/beacon_gizmo_plugin.gd
@tool
extends EditorNode3DGizmoPlugin


func _init() -> void:
	create_material("ring", Color(0.2, 0.8, 1.0))
	create_handle_material("handles")


func _get_gizmo_name() -> String:
	return "Beacon"


func _has_gizmo(node: Node3D) -> bool:
	return node is Beacon


# Called whenever the gizmo must be rebuilt (selection, update_gizmos(), undo...).
func _redraw(gizmo: EditorNode3DGizmo) -> void:
	gizmo.clear()
	var beacon := gizmo.get_node_3d() as Beacon
	var lines := PackedVector3Array()
	for i in 32:
		var a := TAU * i / 32.0
		var b := TAU * (i + 1) / 32.0
		lines.append(Vector3(cos(a), 0, sin(a)) * beacon.radius)
		lines.append(Vector3(cos(b), 0, sin(b)) * beacon.radius)
	gizmo.add_lines(lines, get_material("ring", gizmo))
	gizmo.add_handles(PackedVector3Array([Vector3(beacon.radius, 0, 0)]), get_material("handles", gizmo), [0])
	print("[gizmo] redraw for '%s', radius %.1f, %d line points" % [beacon.name, beacon.radius, lines.size()])


func _get_handle_name(gizmo: EditorNode3DGizmo, handle_id: int, secondary: bool) -> String:
	return "Radius"


func _get_handle_value(gizmo: EditorNode3DGizmo, handle_id: int, secondary: bool) -> Variant:
	return (gizmo.get_node_3d() as Beacon).radius


# While dragging: project the mouse ray onto the XZ plane of the beacon.
func _set_handle(gizmo: EditorNode3DGizmo, handle_id: int, secondary: bool, camera: Camera3D, screen_pos: Vector2) -> void:
	var beacon := gizmo.get_node_3d() as Beacon
	var plane := Plane(beacon.global_basis.y, beacon.global_position)
	var hit: Variant = plane.intersects_ray(camera.project_ray_origin(screen_pos), camera.project_ray_normal(screen_pos))
	if hit != null:
		beacon.radius = beacon.global_position.distance_to(hit)


# When the drag ends: register one undo action (or restore on cancel).
func _commit_handle(gizmo: EditorNode3DGizmo, handle_id: int, secondary: bool, restore: Variant, cancel: bool) -> void:
	var beacon := gizmo.get_node_3d() as Beacon
	if cancel:
		beacon.radius = restore
		return
	var ur := EditorInterface.get_editor_undo_redo()
	ur.create_action("Change Beacon Radius")
	ur.add_do_property(beacon, "radius", beacon.radius)
	ur.add_undo_property(beacon, "radius", restore)
	ur.commit_action()
```

```gdscript
# file: editor/addons/beacon_gizmo/beacon_gizmo.gd
@tool
extends EditorPlugin

var _gizmo_plugin := preload("beacon_gizmo_plugin.gd").new()


func _enter_tree() -> void:
	add_node_3d_gizmo_plugin(_gizmo_plugin)


func _exit_tree() -> void:
	remove_node_3d_gizmo_plugin(_gizmo_plugin)
```

```ini
; file: editor/addons/beacon_gizmo/plugin.cfg
[plugin]
name="Beacon Gizmo"
description="Draws Beacon radii in the 3D editor."
author="G13"
version="1.0"
script="beacon_gizmo.gd"
```

```ini
; file: editor/beacons.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://beacon.gd" id="1"]

[node name="Beacons" type="Node3D"]

[node name="Small" type="Node3D" parent="."]
script = ExtResource("1")
radius = 1.5

[node name="Plain" type="Node3D" parent="."]
```

```ini
; file: editor/project.godot
config_version=5

[application]
config/name="G13 Editor"

[editor_plugins]
enabled=PackedStringArray("res://addons/beacon_gizmo/plugin.cfg")
```

The headless editor has no viewport to show, but it still builds gizmos for the open scene, so `_redraw` runs:

```console
$ (godot --headless --no-header -e --path editor res://beacons.tscn --quit-after 10; true) 2>&1 | grep "^\[gizmo\]" | sort -u
[gizmo] redraw for 'Small', radius 1.5, 64 line points
```

Only `Small` gets a gizmo (`_has_gizmo` returned `false` for the plain `Node3D`). Dragging the handle (not run here, it needs a mouse) calls `_set_handle` repeatedly and `_commit_handle` once, which records a single undo step. For more control (per-gizmo state, custom picking), return your own `EditorNode3DGizmo` subclass from `_create_gizmo()`. For 2D there is no gizmo class: draw over the viewport in `EditorPlugin._forward_canvas_draw_over_viewport()` and handle the mouse in `_forward_canvas_gui_input()`.

---

## 28. `EditorInterface`, `EditorSettings` and `EditorFileSystem`

**`EditorInterface`** is a singleton (since 4.2 you use it by name; `EditorPlugin.get_editor_interface()` is deprecated) that gives plugins and tool scripts access to the editor:

| Area | Methods |
|---|---|
| Scenes | `get_edited_scene_root()`, `open_scene_from_path()`, `reload_scene_from_path()`, `save_scene()`, `save_all_scenes()`, `get_open_scenes()`, `get_unsaved_scenes()`, `mark_scene_as_unsaved()`, `close_scene()` |
| Selection and editing | `get_selection()` (an `EditorSelection`, signal `selection_changed`), `edit_node()`, `edit_resource()`, `edit_script(script, line)`, `inspect_object()`, `get_inspector()` |
| Running | `play_main_scene()`, `play_current_scene()`, `play_custom_scene()`, `is_playing_scene()`, `stop_playing_scene()` |
| Editor parts | `get_base_control()`, `get_editor_theme()`, `get_editor_scale()`, `get_dock_by_name()` (4.8), `get_script_editor()`, `get_file_system_dock()`, `get_editor_viewport_2d()`/`_3d()`, `get_command_palette()`, `get_editor_toaster()` |
| Services | `get_editor_settings()`, `get_editor_paths()`, `get_resource_filesystem()`, `get_resource_previewer()`, `get_editor_undo_redo()` |
| Dialogs | `popup_dialog_centered()`, `popup_node_selector()`, `popup_property_selector()`, `popup_method_selector()`, `popup_create_dialog()`, `popup_quick_open()` |
| Plugins | `is_plugin_enabled()`, `set_plugin_enabled()`, `restart_editor()` |

**`EditorSettings`** holds the user's editor preferences (`~/.config/godot/editor_settings-4.8.tres` on Linux), shared by all projects. Read them with `get_setting()`; a plugin can add its own settings with `set_setting()` + `set_initial_value()` + `add_property_info()` so they appear in *Editor Settings*. For data that belongs to one project but not in version control (last used folder, dock state), use **project metadata**: `set_project_metadata(section, key, value)` writes to `.godot/editor/project_metadata.cfg`.

```gdscript
# Fragment (not run: it would write to the user's global editor settings).
var settings := EditorInterface.get_editor_settings()
if not settings.has_setting("g13/notes/default_color"):
	settings.set_setting("g13/notes/default_color", Color.YELLOW)
settings.set_initial_value("g13/notes/default_color", Color.YELLOW, false)
settings.add_property_info({"name": "g13/notes/default_color", "type": TYPE_COLOR})
```

**`EditorFileSystem`** (`EditorInterface.get_resource_filesystem()`) is the editor's index of `res://`: the tree of `EditorFileSystemDirectory` objects with each file's type, import state and global class. Use it instead of `DirAccess` in plugins: it knows types and is already in memory. Call `scan()` after creating files outside of Godot's APIs, `update_file(path)` after changing one, `reimport_files()` to force imports; listen to `filesystem_changed`, `resources_reimported` and `script_classes_updated`.

```gdscript
# file: editor/addons/editor_tour/editor_tour.gd
@tool
extends EditorPlugin


func _ready() -> void:
	if not "--selftest" in OS.get_cmdline_user_args():
		return
	var fs := EditorInterface.get_resource_filesystem()
	if fs.is_scanning():
		await fs.filesystem_changed
	print("[tour] scenes in the project:")
	_list(fs.get_filesystem(), "PackedScene")
	print("[tour] type of res://review.gd: ", fs.get_file_type("res://review.gd"),
			", of res://good_review.tres: ", fs.get_file_type("res://good_review.tres"))

	var settings := EditorInterface.get_editor_settings()
	print("[tour] editor setting 'text_editor/behavior/indent/type' = ", settings.get_setting("text_editor/behavior/indent/type"), " (0 = tabs)")
	settings.set_project_metadata("g13_tour", "last_run", "ok")
	print("[tour] project metadata: ", settings.get_project_metadata("g13_tour", "last_run", "none"))
	print("[tour] project settings dir: ", EditorInterface.get_editor_paths().get_project_settings_dir())

	EditorInterface.open_scene_from_path("res://rings.tscn")
	EditorInterface.open_scene_from_path("res://level.tscn")
	print("[tour] open scenes: ", EditorInterface.get_open_scenes())
	var root := EditorInterface.get_edited_scene_root()
	EditorInterface.get_selection().clear()
	for child in root.get_children().slice(0, 2):
		EditorInterface.get_selection().add_node(child)
	print("[tour] edited '%s', selected %s" % [root.name, EditorInterface.get_selection().get_selected_nodes().map(func(n: Node) -> String: return n.name)])
	print("[tour] plugin enabled: ", EditorInterface.is_plugin_enabled("editor_tour"))


func _list(dir: EditorFileSystemDirectory, type: String) -> void:
	for i in dir.get_file_count():
		if dir.get_file_type(i) == type:
			print("  ", dir.get_file_path(i))
	for i in dir.get_subdir_count():
		_list(dir.get_subdir(i), type)
```

```ini
; file: editor/addons/editor_tour/plugin.cfg
[plugin]
name="Editor Tour"
description="Prints what EditorInterface and friends know."
author="G13"
version="1.0"
script="editor_tour.gd"
```

```ini
; file: editor/project.godot
config_version=5

[application]
config/name="G13 Editor"

[editor_plugins]
enabled=PackedStringArray("res://addons/editor_tour/plugin.cfg")
```

```console
$ (godot --headless --no-header -e --path editor --quit-after 20 -- --selftest; true) 2>&1 | grep -E "^(\[tour\]|  res://)"
[tour] scenes in the project:
  res://beacons.tscn
  res://level.tscn
  res://rings.tscn
  res://models/level.gltf
[tour] type of res://review.gd: GDScript, of res://good_review.tres: Resource
[tour] editor setting 'text_editor/behavior/indent/type' = 0 (0 = tabs)
[tour] project metadata: ok
[tour] project settings dir: res://.godot/editor
[tour] open scenes: ["res://rings.tscn", "res://level.tscn"]
[tour] edited 'Level', selected ["Spawn_0_0", "Spawn_1_0"]
[tour] plugin enabled: true
```

Notice `is_plugin_enabled("editor_tour")`: plugins are identified by their **folder name** under `addons/` (or the full path to `plugin.cfg`).

---

## 29. `FuzzySearch` (new in 4.8)

**New in 4.8:** the fuzzy matcher behind the editor's *Quick Open* dialog is exposed as **`FuzzySearch`** and **`FuzzySearchMatch`** (both marked experimental). It is a core class, so it works **in games too**: item search boxes, command palettes, cheat consoles, autocompleting names.

```gdscript
# file: fuzzy/fuzzy.gd
extends SceneTree

const ITEMS: PackedStringArray = [
	"Potion of Healing", "Greater Health Potion", "Poison Vial", "Iron Sword",
	"Sword of the Healer", "Shield", "Healing Herb", "Holy Water",
]


func _initialize() -> void:
	var fuzzy := FuzzySearch.new()

	print("search_all('health potion'):")
	for m: FuzzySearchMatch in fuzzy.search_all("health potion", ITEMS):
		print("  %-22s score %5d  index %d  %s" % [m.target, m.score, m.original_index, highlight(m)])

	print("typo 'helaing' (max_misses %d):" % fuzzy.max_misses)
	for m: FuzzySearchMatch in fuzzy.search_all("helaing", ITEMS):
		print("  ", highlight(m))

	fuzzy.use_exact_tokens = true
	print("exact tokens 'heal':")
	for m: FuzzySearchMatch in fuzzy.search_all("heal", ITEMS):
		print("  ", highlight(m))

	# One target at a time: null when it does not match.
	var single := FuzzySearch.new()
	print("search('swd', 'Iron Sword'): ", highlight(single.search("swd", "Iron Sword")))
	print("search('xyz', 'Iron Sword'): ", single.search("xyz", "Iron Sword"))

	# start_offset skips a common prefix, e.g. "res://" in file paths.
	var files := PackedStringArray(["res://player/player.tscn", "res://enemies/slime.tscn", "res://ui/pause_menu.tscn"])
	var paths := FuzzySearch.new()
	paths.start_offset = "res://".length()
	paths.max_results = 2
	print("files matching 'plr': ", paths.search_all("plr", files).map(func(m: FuzzySearchMatch) -> String: return m.target))
	quit()


# Wraps the matched parts in [brackets], using get_matched_substrings() (start, length).
func highlight(m: FuzzySearchMatch) -> String:
	if m == null:
		return "<no match>"
	var text := m.target
	var ranges := m.get_matched_substrings()
	ranges.reverse()
	for r: Vector2i in ranges:
		text = text.insert(r.x + r.y, "]").insert(r.x, "[")
	return text
```

```console
$ mkdir -p fuzzy && printf 'config_version=5\n\n[application]\nconfig/name="G13 Fuzzy"\n' > fuzzy/project.godot
$ godot --headless --no-header --path fuzzy --script fuzzy.gd
search_all('health potion'):
  Greater Health Potion  score   347  index 1  Greater [Health] [Potion]
  Potion of Healing      score   170  index 0  [Potion] o[f He]aling
typo 'helaing' (max_misses 2):
  [He]a[ling] Herb
  Potion of [He]a[ling]
exact tokens 'heal':
  [Heal]ing Herb
  Potion of [Heal]ing
  Sword of the [Heal]er
  Greater [Heal]th Potion
search('swd', 'Iron Sword'): Iron [Sw]or[d]
search('xyz', 'Iron Sword'): <Object#null>
files matching 'plr': ["res://player/player.tscn"]
```

How it ranks: the query is split into **tokens** at spaces; each token is matched against the target allowing gaps between characters and up to `max_misses` characters of the token that are not found at all (typos). Contiguous matches, matches at word starts and in the file-name part of paths score higher. `search_all()` returns at most `max_results` results sorted by score, and drops results far below the best one when `filter_low_scores` is on (tune with `filter_cutoff` and `filter_factor`; turn it off for short lists where every partial match matters). `use_exact_tokens` requires every token to appear as a substring. Scores are only comparable within one query.

---

## 30. A complete plugin: level notes

The pieces of this guide come together in a small but complete plugin that level designers could really use: **sticky notes** you place in 2D levels. It has:

- a `@tool` node type `Note2D` that draws itself only in the editor and warns when it has no text;
- a **dock** that lists the notes of the open scene, filters them with `FuzzySearch`, selects a note when you click it, and adds notes with **undo/redo**;
- an **export plugin** that strips every `Note2D` from exported scenes with `_customize_scene()`, so notes never ship.

```gdscript
# file: editor/addons/level_notes/note_2d.gd
@tool
@icon("res://addons/level_notes/note.svg")
class_name Note2D
extends Node2D
## A sticky note for level designers. Visible only in the editor; removed from exports.

@export_multiline var text: String = "":
	set(value):
		text = value
		update_configuration_warnings()
		queue_redraw()

@export var color: Color = Color(1.0, 0.9, 0.3):
	set(value):
		color = value
		queue_redraw()


func _draw() -> void:
	if not Engine.is_editor_hint():
		return
	var font := ThemeDB.fallback_font
	draw_rect(Rect2(0, 0, 160, 48), color)
	draw_string(font, Vector2(6, 20), text.get_slice("\n", 0), HORIZONTAL_ALIGNMENT_LEFT, 148, 14, Color.BLACK)


func _get_configuration_warnings() -> PackedStringArray:
	return PackedStringArray(["This note is empty."]) if text.strip_edges().is_empty() else PackedStringArray()
```

The `@icon` needs an SVG; any small SVG works:

```console
$ mkdir -p editor/addons/level_notes
$ printf '<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16"><rect x="2" y="2" width="12" height="12" fill="#fe5"/></svg>\n' > editor/addons/level_notes/note.svg
```

```gdscript
# file: editor/addons/level_notes/notes_dock.gd
@tool
extends EditorDock
## Lists the Note2D nodes of the edited scene, with a fuzzy filter.

signal add_requested(text: String)

var _filter: LineEdit
var _list: ItemList
var _notes: Array[Note2D] = []
var _fuzzy := FuzzySearch.new()


func _init() -> void:
	title = "Level Notes"
	icon_name = &"FileList"
	default_slot = DOCK_SLOT_LEFT_BR
	var box := VBoxContainer.new()
	add_child(box)
	_filter = LineEdit.new()
	_filter.placeholder_text = "Filter notes..."
	_filter.text_changed.connect(func(_t: String) -> void: refresh())
	box.add_child(_filter)
	_list = ItemList.new()
	_list.size_flags_vertical = Control.SIZE_EXPAND_FILL
	_list.item_selected.connect(_on_item_selected)
	box.add_child(_list)
	var add := Button.new()
	add.text = "Add Note"
	add.pressed.connect(func() -> void: add_requested.emit("New note"))
	box.add_child(add)


func refresh() -> void:
	_notes.clear()
	_list.clear()
	var root := EditorInterface.get_edited_scene_root()
	if root == null:
		return
	var all_notes: Array[Note2D] = []
	all_notes.assign(root.find_children("*", "Note2D", true, false))
	if _filter.text.is_empty():
		_notes = all_notes
	else:
		var texts := PackedStringArray(all_notes.map(func(n: Note2D) -> String: return n.text))
		for m: FuzzySearchMatch in _fuzzy.search_all(_filter.text, texts):
			_notes.append(all_notes[m.original_index])
	for note in _notes:
		_list.add_item(note.text.get_slice("\n", 0))


func set_filter(text: String) -> void:
	_filter.text = text  # setting .text from code does not emit text_changed
	refresh()


func shown_items() -> Array[String]:
	var items: Array[String] = []
	for i in _list.item_count:
		items.append(_list.get_item_text(i))
	return items


func _on_item_selected(index: int) -> void:
	EditorInterface.edit_node(_notes[index])  # select it in the Scene dock and the inspector
```

```gdscript
# file: editor/addons/level_notes/strip_notes_export.gd
@tool
extends EditorExportPlugin
## Removes every Note2D from exported scenes.

func _get_name() -> String:
	return "StripLevelNotes"


func _begin_customize_scenes(platform: EditorExportPlatform, features: PackedStringArray) -> bool:
	return true  # yes, call _customize_scene for every exported scene


func _customize_scene(scene: Node, path: String) -> Node:
	var notes := scene.find_children("*", "Note2D", true, false)
	if notes.is_empty():
		return null  # null = scene unchanged
	for note in notes:
		note.get_parent().remove_child(note)
		note.free()
	print("[notes] export: stripped %d note(s) from %s" % [notes.size(), path])
	return scene


# Customized scenes are cached between exports; change this value when the logic changes.
func _get_customization_configuration_hash() -> int:
	return 1
```

```gdscript
# file: editor/addons/level_notes/level_notes.gd
@tool
extends EditorPlugin

const MENU_ADD := "Level Notes: Add Note"
var _dock: EditorDock
var _exporter: EditorExportPlugin


func _enter_tree() -> void:
	_dock = preload("notes_dock.gd").new()
	_dock.add_requested.connect(func(text: String) -> void: add_note(text, Vector2.ZERO))
	add_dock(_dock)
	_exporter = preload("strip_notes_export.gd").new()
	add_export_plugin(_exporter)
	add_tool_menu_item(MENU_ADD, func() -> void: add_note("New note", Vector2.ZERO))
	# Keep the list in sync with the editor.
	scene_changed.connect(func(_root: Node) -> void: _dock.refresh())
	get_undo_redo().history_changed.connect(_dock.refresh)  # an action was committed
	get_undo_redo().version_changed.connect(_dock.refresh)  # undo or redo


func _exit_tree() -> void:
	remove_tool_menu_item(MENU_ADD)
	remove_export_plugin(_exporter)
	remove_dock(_dock)
	_dock.queue_free()


## Adds a note to the edited scene as one undoable action.
func add_note(text: String, position: Vector2) -> Note2D:
	var root := EditorInterface.get_edited_scene_root()
	if root == null:
		return null
	var note := Note2D.new()
	note.name = "Note"
	note.text = text
	note.position = position
	var ur := get_undo_redo()
	ur.create_action("Add Level Note", UndoRedo.MERGE_DISABLE, root)
	ur.add_do_method(root, "add_child", note, true)
	ur.add_do_property(note, "owner", root)
	ur.add_do_reference(note)
	ur.add_undo_method(root, "remove_child", note)
	ur.commit_action()
	return note


func _ready() -> void:
	if not "--selftest" in OS.get_cmdline_user_args():
		return
	await scene_changed
	add_note("Door is locked until the boss dies", Vector2(0, -100))
	add_note("Spawn wave 2 here", Vector2(200, -100))
	add_note("TODO: decorate the corridor", Vector2(400, -100))
	print("[notes] dock lists: ", _dock.shown_items())
	_dock.set_filter("lockd")  # a typo on purpose
	print("[notes] filter 'lockd': ", _dock.shown_items())
	_dock.set_filter("")
	var root := EditorInterface.get_edited_scene_root()
	var history := get_undo_redo().get_history_undo_redo(get_undo_redo().get_object_history_id(root))
	history.undo()
	# Ctrl+Z goes through the manager, which emits version_changed; this direct call
	# on the scene's UndoRedo does not, so refresh by hand.
	_dock.refresh()
	print("[notes] after undo: ", _dock.shown_items())
	EditorInterface.save_scene()
	print("[notes] saved ", root.scene_file_path, " with ", root.find_children("*", "Note2D").size(), " notes")
```

```ini
; file: editor/addons/level_notes/plugin.cfg
[plugin]
name="Level Notes"
description="Sticky notes for 2D levels, stripped from exports."
author="G13"
version="1.0"
script="level_notes.gd"
```

```ini
; file: editor/project.godot
config_version=5

[application]
config/name="G13 Editor"

[editor_plugins]
enabled=PackedStringArray("res://addons/level_notes/plugin.cfg")
```

Run it on the level from section [19](#19-editorscript-one-off-editor-automation). The editor needs one scan to learn the new `Note2D` global class first:

```console
$ (godot --headless --path editor --import; true) > /dev/null 2>&1
$ (godot --headless --no-header -e --path editor res://level.tscn --quit-after 10 -- --selftest; true) 2>&1 | grep "^\[notes\]"
[notes] dock lists: ["Door is locked until the boss dies", "Spawn wave 2 here", "TODO: decorate the corridor"]
[notes] filter 'lockd': ["Door is locked until the boss dies"]
[notes] after undo: ["Door is locked until the boss dies", "Spawn wave 2 here"]
[notes] saved res://level.tscn with 2 notes
$ grep -c 'type="Node2D"' editor/level.tscn
3
```

The dock refreshed itself after each `add_note()` through the undo manager's `history_changed` signal (an action was committed); in the editor, `Ctrl+Z` and `Ctrl+Shift+Z` emit `version_changed`. The fuzzy filter found the note despite the typo, and the undo removed the third note through the scene's history. Now export, and check what the game sees:

```gdscript
# file: editor/check_notes.gd
extends SceneTree

func _initialize() -> void:
	var before := (load("res://level.tscn") as PackedScene).instantiate()
	print("in the project: ", before.find_children("*", "Note2D").size(), " notes")
	before.free()
	ProjectSettings.load_resource_pack(ProjectSettings.globalize_path("res://build/game.pck"), true)
	var after := (load("res://level.tscn") as PackedScene).instantiate()
	print("in the export:  ", after.find_children("*", "Note2D").size(), " notes, ", after.get_child_count(), " other children")
	after.free()
	quit()
```

```console
$ (godot --headless --no-header --path editor --export-pack Linux build/game.pck; true) 2>&1 | grep "^\[notes\]"
[notes] export: stripped 2 note(s) from res://level.tscn
$ godot --headless --no-header --path editor --script check_notes.gd
in the project: 2 notes
in the export:  0 notes, 6 other children
```

Ideas to extend it: draw notes over the viewport with `_forward_canvas_draw_over_viewport()` instead of a node (so they never touch the scene), store the dock's filter text with `_save_layout_to_config()`, add an `EditorInspectorPlugin` with a color palette for `Note2D.color`, or a context menu entry in the Scene dock via `add_context_menu_plugin()`.

---

## 31. Legacy you will still see

Code written for earlier 4.x versions uses APIs that 4.8 still accepts but marks as deprecated, or that no longer exist:

| You will see | Status in 4.8 | Use instead |
|---|---|---|
| `_has_main_screen()`, `_make_visible()`, `_get_plugin_name()`, `_get_plugin_icon()` for main screen plugins | `_has_main_screen()` and `_get_plugin_icon()` deprecated in 4.8, still work through a compatibility wrapper | an `EditorDock` with `default_slot = DOCK_SLOT_MAIN_SCREEN` and `available_layouts` including `DOCK_LAYOUT_MAIN_SCREEN`; `title` and `dock_icon`/`icon_name` for the tab |
| `EditorInterface.get_editor_main_screen().add_child(panel)` | deprecated in 4.8; returns a `LegacyMainScreenContainer` | add the panel to a main screen `EditorDock` |
| `EditorInterface.set_main_screen_editor("Script")` | deprecated in 4.8 | `EditorInterface.get_dock_by_name("Script").make_visible()` |
| `EditorDock._update_layout(layout)` | deprecated in 4.8 | `_update_layout_and_slot(layout, slot)` |
| `add_control_to_dock(slot, control)`, `remove_control_from_docks()` | deprecated since `EditorDock` (4.6) | `add_dock()` / `remove_dock()` |
| `add_control_to_bottom_panel(control, title)`, `remove_control_from_bottom_panel()` | deprecated since 4.6 | `add_dock()` with `default_slot = DOCK_SLOT_BOTTOM` |
| `set_dock_tab_icon()` | deprecated | `EditorDock.dock_icon` |
| `get_editor_interface()` (in `EditorPlugin` and `EditorScript`) | deprecated since 4.2 | the `EditorInterface` singleton |
| `EditorScript.get_scene()`, `EditorScript.add_root_node()` | deprecated (prints a warning) | `EditorInterface.get_edited_scene_root()`, `EditorInterface.add_root_node()` |
| `EditorSelection.get_transformable_selected_nodes()` | deprecated | `get_top_selected_nodes()` |
| `EditorPlugin.project_settings_changed` signal | deprecated | `ProjectSettings.settings_changed` |
| `EditorExportPlugin.add_ios_*()` | deprecated | `add_apple_embedded_platform_*()` (they cover iOS and visionOS) |
| An exported `bool` with a setter used as an inspector button | works | `@export_tool_button` (GDScript) / `[ExportToolButton]` (C#), 4.4+ |
| C# projects with `<TargetFramework>net8.0</TargetFramework>` and `Godot.NET.Sdk/4.7.x` | do not build with the 4.8 editor | `net10.0` and `Godot.NET.Sdk/4.8.0` (.NET 10 SDK, Visual Studio 2026) |
| C# members made `private` or given unsupported types only to hide them from Godot | works | `[IgnoreMember]` (4.8) |
| godot-cpp branches `4.3`, `4.4`, `4.5` | still exist; no `4.6`+ branches | godot-cpp 10.x with `api_version` (4.8: `master` or a release after 10.0.0) |
| GDExtension classes that re-register a parent's method, property or signal | **error in 4.8**: `Object 'X' already has member 'Y'` | rename the member, or let the parent expose a `GDVIRTUAL` |
| `ClassDB.can_instantiate("MyScriptClass")` to test a global script class | no longer considers script classes in 4.8 | `ProjectSettings.get_global_class_list()` |
| Godot 3 `GDNative`, `NativeScript`, `.gdnlib`/`.gdns` files | removed in 4.0 | GDExtension and `.gdextension` files |
| Godot 3 `tool` keyword, `EditorPlugin.get_editor_interface()` everywhere | `tool` removed in 4.0 | `@tool`, `EditorInterface` |
| Godot 3 Mono builds (`.csproj` with `Godot.NET.Sdk/3.x`, `[Export]` on `Godot.Object`) | not compatible | rebuild the project with the 4.x template; `Godot.Object` is now `GodotObject` |

---

## 32. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Opening a C# project with the standard (non-.NET) editor | scripts show as text, nodes lose their scripts, "Cannot instantiate C# script" | use the .NET build of the same version |
| Running before building | `Cannot instantiate C# script because the associated class could not be found` | `dotnet build` or the editor's *Build* button (`Alt+B`) |
| Class name differs from file name (or case) | the same error, although it builds | one class per file, class name = file name exactly |
| Class not `partial` | `GD0001: Missing partial modifier` | add `partial` to the class and its containing types |
| `Godot.NET.Sdk` version differs from the editor | build or load errors, missing APIs | `Sdk="Godot.NET.Sdk/4.8.0"` for 4.8.x |
| `TargetFramework` older than `net10.0` | build fails with the 4.8 SDK | `net10.0` (install the .NET 10 SDK) |
| Hand-made solution without `ExportDebug`/`ExportRelease` | export fails: `MSB4126 ... solution configuration "ExportRelease|Any CPU" is invalid` | add the configurations (section [2](#2-c-installing-and-creating-a-project)) or let the editor create the `.sln` |
| `using System;` and `using Godot;` both present | `CS0104: 'Environment' is an ambiguous reference` (also `Range`, `Timer`...) | qualify: `System.Environment`, or a `using` alias |
| Setting `Owner` in an object initializer before `AddChild` | `Invalid owner. Owner must be an ancestor in the tree.`, `%Name` not found | set `Owner` after `AddChild` |
| String literals for actions, properties, node paths in per-frame C# code | GC spikes, slower code (section [7](#7-stringname-and-nodepath-caching)) | `static readonly StringName`/`NodePath`, `PropertyName.X`, `MethodName.X` |
| Lambdas that capture locals connected with `+=` | `ObjectDisposedException` after the subscriber was freed | keep the delegate and `-=` it in `_ExitTree`, or connect a method group |
| Benchmarking C# in the editor | C# looks only a few times faster than GDScript | the `Debug` build disables JIT optimizations; measure with `-p:Optimize=true --no-incremental` or an export |
| Expecting `Godot.Collections.Array` to be as fast as `List<T>` | slow loops over Godot arrays | .NET collections inside C#, Godot collections at the boundary |
| Changing nodes from `Task.Run` | random crashes, "not thread-safe" errors | do the work in the task, touch nodes after `await` (main thread) or with `CallDeferred` |
| Exporting C# without .NET export templates | `No export template found at the expected path: .../4.8.stable.mono/...` | install the .NET templates (*Manage Export Templates* in the .NET editor) |
| GDExtension not in `.godot/extension_list.cfg` | `Identifier "MyClass" not declared in the current scope` | open the project in the editor once (or `--import`) after adding a `.gdextension` |
| `.gdextension` path or feature tags do not match the built file | `Can't open dynamic library, file not found` | compare `[libraries]` keys and paths with the files in `bin/`; build the `template_release` variant for release exports |
| Building against a newer API than the running engine | extension refuses to load (`compatibility_minimum`) | target the oldest Godot version you support (`api_version`) |
| Registering a member a parent class already has (4.8) | `ERROR: Object 'X' already has member 'Y'`, member missing | rename it; override only `GDVIRTUAL` virtuals |
| Headless editor quits right after loading C#/a new extension | exit status 134, *Aborted (core dumped)* at shutdown (seen in 4.7.2 and 4.8) | the work is done; ignore the status in scripts, or let the editor run longer |
| Tool script without an editor guard | the editor moves, spawns or deletes things in your scene | `if Engine.is_editor_hint(): return` in game logic |
| Nodes added by tool scripts, `EditorScript`s or plugins without `owner` | nodes vanish after save and reload | `node.owner = scene_root` after `add_child` |
| Plugin reads `get_edited_scene_root()` in `_enter_tree`/`_ready` | it is `null` | wait for `scene_changed`, or do the work when the user acts |
| Plugin does not undo what `_enter_tree` did | duplicated menu items, docks, toolbar buttons after re-enabling | mirror every `add_*` with a `remove_*` in `_exit_tree` |
| Plugin changes scenes directly | no undo, scene not marked unsaved | `EditorUndoRedoManager` actions |
| Using `VBoxContainer`/`HBoxContainer` when switching orientation | `Can't change orientation of VBoxContainer.` | use `BoxContainer` and set `vertical` |
| Game script references `EditorInterface` or other editor classes | works in the editor, fails to load in the exported game | keep editor code in `addons/` and editor-only scripts |
| Editing a `.import` file right after an import | the change is ignored, no reimport | Godot compares modification times in seconds: reimport from the *Import* dock, or wait a second |

---

## 33. Cheat sheet

```text
C# PROJECT (4.8)
  <Project Sdk="Godot.NET.Sdk/4.8.0">  TargetFramework net10.0  EnableDynamicLoading true
  project.godot: [dotnet] project/assembly_name="Name"
  dotnet build                          godot-mono --headless --path . --build-solutions --quit-after 2
  godot-mono --path . [scene] -- args   OS.GetCmdlineUserArgs()
  outputs: .godot/mono/temp/bin/{Debug,ExportDebug,ExportRelease}
  #if GODOT4_8_OR_GREATER / TOOLS / GODOT_WINDOWS / DEBUG

C# SCRIPT
  public partial class X : Node { public override void _Ready() {} }   // file X.cs
  [Export] [Export(PropertyHint.Range, "0,10")] [ExportGroup("G")] [ExportCategory("C")]
  [ExportToolButton("Text")] public Callable B => Callable.From(Do);    // needs [Tool]
  [GlobalClass] [Icon("res://i.svg")] [Tool] [IgnoreMember] (4.8, namespace Godot)
  [Signal] public delegate void HitEventHandler(int dmg);
     EmitSignal(SignalName.Hit, 3); EmitSignalHit(3); obj.Hit += OnHit; obj.Hit -= OnHit;
     Connect(SignalName.Hit, Callable.From((int d) => ...), (uint)ConnectFlags.OneShot)
  await ToSignal(GetTree().CreateTimer(1), SceneTreeTimer.SignalName.Timeout);
  GetNode<T>("p") GetNodeOrNull<T>("p") GD.Load<T>("res://") scene.Instantiate<T>()
  static readonly StringName Jump = "jump";   PropertyName.X  MethodName.X  SignalName.X
  Variant v = 5; v.AsInt32(); v.As<T>(); v.VariantType; Variant.From(x)
  Godot.Collections.Array<T> / Dictionary<K,V> at the boundary; List<T> inside C#
  GDScript -> C#: load("res://X.cs").new(); node.CSharpMethod(); node.CSharpSignal.connect(f)
  C# -> GDScript: node.Call("m", a); node.Get("p"); node.Set("p", v); node.Connect("s", c)

GDEXTENSION
  godot --dump-extension-api | --dump-extension-api-with-docs | --dump-gdextension-interface[-json]
  .gdextension: [configuration] entry_symbol, compatibility_minimum, reloadable
                [libraries] linux.debug.x86_64 = "res://bin/lib.so"   [dependencies] [icons]
  .godot/extension_list.cfg  <- written by the editor scan (godot --headless --path p --import)
  godot-cpp 10.x: SConscript("godot-cpp/SConstruct", {"env": env, "api_version": "4.8"})
     scons [target=template_debug|template_release|editor] [platform=...] [debug_symbols=yes] -j8
     build_profile.json {"enabled_classes": [...]}   (or custom_api_file=extension_api.json)
  C++: GDCLASS(X, Node)  static void _bind_methods()  ClassDB::bind_method(D_METHOD("m","a"), &X::m, DEFVAL(1))
       ADD_PROPERTY(PropertyInfo(Variant::INT,"p",PROPERTY_HINT_RANGE,"0,10"),"set_p","get_p")
       ADD_SIGNAL(MethodInfo("s", PropertyInfo(Variant::INT,"v")))  emit_signal("s", 1)
       GDVIRTUAL1RC(String, _f, int64_t) + GDVIRTUAL_BIND + GDVIRTUAL_CALL
       GDREGISTER_CLASS / _VIRTUAL_ / _ABSTRACT_ / _RUNTIME_ / _INTERNAL_CLASS
  Rust gdext 0.5.6: #[derive(GodotClass)] #[class(base=Node, init)]  #[godot_api]
       #[func] #[export] #[signal] self.signals().x().emit(..)  entry: gdext_rust_init

EDITOR
  @tool  Engine.is_editor_hint()  update_configuration_warnings()  _get_configuration_warnings()
  notify_property_list_changed() + _validate_property(p)  @export_tool_button("T", "Icon") var b := f
  EditorScript: @tool extends EditorScript; func _run()   File > Run (Ctrl+Shift+X)
  addons/<name>/plugin.cfg [plugin] name description author version script
  project.godot [editor_plugins] enabled=PackedStringArray("res://addons/<name>/plugin.cfg")
  EditorPlugin: _enter_tree/_exit_tree  _enable_plugin/_disable_plugin  scene_changed
     add_tool_menu_item  add_control_to_container  add_custom_type  add_dock (EditorDock)
     add_inspector_plugin  add_import_plugin  add_export_plugin  add_node_3d_gizmo_plugin
     add_scene_post_import_plugin  add_context_menu_plugin  add_debugger_plugin
  EditorDock: title icon_name default_slot available_layouts dock_shortcut open() close() make_visible()
     DOCK_SLOT_MAIN_SCREEN + DOCK_LAYOUT_MAIN_SCREEN (4.8)   EditorInterface.get_dock_by_name("2D") (4.8)
  Undo: ur = get_undo_redo(); ur.create_action("Name"); add_do_method/property/reference;
        add_undo_method/property/reference; ur.commit_action()
  Inspector: EditorInspectorPlugin._can_handle/_parse_property -> add_property_editor(name, EditorProperty)
        EditorProperty._update_property(); emit_changed(get_edited_property(), value)
  Import: EditorImportPlugin _get_importer_name/_get_recognized_extensions/_import(src, save_path, opts, ...)
  Export: EditorExportPlugin _get_name/_export_begin/_export_file(skip())/add_file/_customize_scene
  Post-import: @tool extends EditorScenePostImport; func _post_import(scene) -> Object
  Gizmo: EditorNode3DGizmoPlugin _has_gizmo/_redraw/_set_handle/_commit_handle; node.update_gizmos()
  EditorInterface: get_edited_scene_root get_selection edit_node inspect_object save_scene
     open_scene_from_path get_editor_settings get_resource_filesystem get_editor_undo_redo
  Headless: godot --headless -e --path p [res://scene.tscn] --quit-after N -- --selftest

FUZZYSEARCH (4.8, runtime too)
  var f := FuzzySearch.new(); f.search_all("query", PackedStringArray) -> Array[FuzzySearchMatch]
  m.target m.score m.original_index m.get_matched_substrings() (Vector2i start, length)
  max_results max_misses use_exact_tokens case_sensitive start_offset filter_low_scores
```

---

## 34. Official references

- C# in Godot: https://docs.godotengine.org/en/stable/tutorials/scripting/c_sharp/index.html (basics, features, style guide, exports, signals, variants, collections, global classes, diagnostics `GD0001`...)
- C# API differences to GDScript: https://docs.godotengine.org/en/stable/tutorials/scripting/c_sharp/c_sharp_differences.html
- Cross-language scripting: https://docs.godotengine.org/en/stable/tutorials/scripting/cross_language_scripting.html
- `Godot.NET.Sdk` on NuGet: https://www.nuget.org/packages/Godot.NET.Sdk
- GDExtension overview: https://docs.godotengine.org/en/stable/tutorials/scripting/gdextension/what_is_gdextension.html
- GDExtension C++ example and the `.gdextension` file: https://docs.godotengine.org/en/stable/tutorials/scripting/gdextension/gdextension_cpp_example.html and https://docs.godotengine.org/en/stable/tutorials/scripting/gdextension/gdextension_file.html
- godot-cpp: https://github.com/godotengine/godot-cpp and the template https://github.com/godotengine/godot-cpp-template
- godot-rust (gdext): https://godot-rust.github.io/ (book and API docs), crate https://crates.io/crates/godot
- Making plugins: https://docs.godotengine.org/en/stable/tutorials/plugins/editor/making_plugins.html
- Running code in the editor (`@tool`): https://docs.godotengine.org/en/stable/tutorials/plugins/running_code_in_the_editor.html
- Inspector plugins: https://docs.godotengine.org/en/stable/tutorials/plugins/editor/inspector_plugins.html
- Import plugins: https://docs.godotengine.org/en/stable/tutorials/plugins/editor/import_plugins.html
- 3D gizmos: https://docs.godotengine.org/en/stable/tutorials/plugins/editor/3d_gizmos.html
- Class reference: `EditorPlugin`, `EditorDock`, `EditorInterface`, `EditorUndoRedoManager`, `EditorInspectorPlugin`, `EditorProperty`, `EditorImportPlugin`, `EditorExportPlugin`, `EditorScenePostImport`, `EditorNode3DGizmoPlugin`, `EditorSettings`, `EditorFileSystem`, `FuzzySearch`, `GDExtensionManager`, `GodotInstance`: https://docs.godotengine.org/en/stable/classes/
- Godot 4.8 release notes: https://godotengine.org/releases/4.8/ and the migration guide https://docs.godotengine.org/en/latest/tutorials/migrating/upgrading_to_godot_4.8.html
