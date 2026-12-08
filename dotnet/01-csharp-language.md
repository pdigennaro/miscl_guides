# The C# Language: From First Principles to C# 15

C# is a statically typed, object-oriented language with strong functional features. It compiles to Intermediate Language (IL), which the .NET runtime turns into machine code with a just-in-time (JIT) compiler, or ahead of time with Native AOT. C# gets a new version every November together with a new .NET release, so modern C# (records, pattern matching, nullable reference types, collection expressions, extension members, union types) looks very different from the C# 5 code that still fills many codebases.

This guide is a working reference for the language itself: program structure, types, classes, structs, records, interfaces, generics, nullable reference types, pattern matching, unions, delegates and lambdas, extension members, operators, exceptions, iterators and more. It ends with a table of what changed from C# 7 to C# 15 and a Java-to-C# comparison.

The baseline is **C# 15 on .NET 11** (SDK 11.0.100). Features that are new in C# 14 (.NET 10, the current Long Term Support release) and C# 15 are marked, so you know what you can use on .NET 10. The library side (collections, LINQ, strings, dates, JSON, files) is in [guide 02](02-base-class-library.md); `async`/`await` is in [guide 03](03-async-and-concurrency.md); `Span<T>`, `unsafe` code and the GC in depth are in [guide 10](10-performance-and-low-level.md).

> **Every example was run.** Each example file starts with a `// file:` comment, and the `console` block after it shows the real command and its real output, produced with the .NET 11.0.100 SDK on Linux. Most examples are single-file apps that you run with `dotnet run file.cs`; you need nothing else installed.

---

## Table of Contents

1. [C#, .NET and running code](#1-c-net-and-running-code)
2. [Program structure](#2-program-structure)
3. [Types: value types and reference types](#3-types-value-types-and-reference-types)
4. [Conversions, casting and checked arithmetic](#4-conversions-casting-and-checked-arithmetic)
5. [Operators](#5-operators)
6. [Strings, characters and interpolation](#6-strings-characters-and-interpolation)
7. [Control flow](#7-control-flow)
8. [Methods and parameters](#8-methods-and-parameters)
9. [Arrays, indices, ranges and collection expressions](#9-arrays-indices-ranges-and-collection-expressions)
10. [Classes and objects](#10-classes-and-objects)
11. [Properties, indexers and the field keyword](#11-properties-indexers-and-the-field-keyword)
12. [Static members, partial types and nested types](#12-static-members-partial-types-and-nested-types)
13. [Inheritance and polymorphism](#13-inheritance-and-polymorphism)
14. [Interfaces](#14-interfaces)
15. [Structs](#15-structs)
16. [Records](#16-records)
17. [Enums and flags](#17-enums-and-flags)
18. [Tuples and deconstruction](#18-tuples-and-deconstruction)
19. [Generics](#19-generics)
20. [Nullable value types and nullable reference types](#20-nullable-value-types-and-nullable-reference-types)
21. [Pattern matching](#21-pattern-matching)
22. [Closed hierarchies and union types (C# 15)](#22-closed-hierarchies-and-union-types-c-15)
23. [Delegates, lambdas and events](#23-delegates-lambdas-and-events)
24. [Extension methods and extension members](#24-extension-methods-and-extension-members)
25. [Operator overloading and conversions](#25-operator-overloading-and-conversions)
26. [Exceptions and resource cleanup](#26-exceptions-and-resource-cleanup)
27. [Iterators and yield](#27-iterators-and-yield)
28. [Attributes](#28-attributes)
29. [dynamic, unsafe code and Span&lt;T&gt; in brief](#29-dynamic-unsafe-code-and-spant-in-brief)
30. [Preprocessor directives](#30-preprocessor-directives)
31. [A larger example: the orders domain](#31-a-larger-example-the-orders-domain)
32. [What changed from C# 7 to C# 15](#32-what-changed-from-c-7-to-c-15)
33. [C# for Java developers](#33-c-for-java-developers)
34. [Legacy you will still see](#34-legacy-you-will-still-see)
35. [Common pitfalls](#35-common-pitfalls)
36. [Cheat sheet](#36-cheat-sheet)
37. [Official references](#37-official-references)

---

## 1. C#, .NET and running code

### Versions

Each C# version ships with one .NET version and is the default language version for projects that target it:

| .NET | Released | Support | C# |
|---|---|---|---|
| .NET 6 | Nov 2021 | LTS (ended Nov 2024) | C# 10 |
| .NET 7 | Nov 2022 | STS (ended) | C# 11 |
| .NET 8 | Nov 2023 | LTS (ended Nov 2026) | C# 12 |
| .NET 9 | Nov 2024 | STS (ended Nov 2026) | C# 13 |
| .NET 10 | Nov 2025 | **LTS** (3 years) | C# 14 |
| .NET 11 | Nov 2026 | STS (2 years) | **C# 15** |

*LTS* (Long Term Support) releases get three years of fixes; *STS* (Standard Term Support) releases get two years. Production systems often stay on the LTS. The compiler picks the language version from the target framework: a project that targets `net10.0` uses C# 14, one that targets `net11.0` uses C# 15. You can override it with the `LangVersion` property (`<LangVersion>preview</LangVersion>` turns on preview features), but using a newer language version than the default for your target framework is not supported, because some features need runtime or library support.

### Terms you will meet

| Term | Meaning |
|---|---|
| SDK | The `dotnet` command, the compilers and MSBuild. Install one SDK, build for many target frameworks. |
| Runtime | The CLR (Common Language Runtime): JIT, garbage collector, type system. Plus the base class library (BCL). |
| Assembly | A compiled `.dll` (or `.exe`) containing IL and metadata. The unit of deployment and versioning. |
| Target framework (TFM) | What you compile against, for example `net11.0`. |
| Project | An `.csproj` file (MSBuild XML) that lists settings and package references. |
| File-based app | A single `.cs` file you run directly with `dotnet run app.cs` (since .NET 10). |
| NuGet | The package manager and package repository (nuget.org). |

### Running code

The quickest way to run C# is a file-based app: one `.cs` file, no project file.

```csharp
// file: hello.cs
Console.WriteLine("Hello from C#!");
Console.WriteLine($"Runtime: .NET {Environment.Version}");
Console.WriteLine($"Arguments: {string.Join(", ", args)}");
```

```console
$ dotnet run hello.cs -- one two
Hello from C#!
Runtime: .NET 11.0.0
Arguments: one, two
```

Arguments after `--` go to the program. The first run compiles the file (a hidden project is generated and cached); later runs reuse the build if nothing changed. A file-based app can declare packages and build properties with `#:` directives at the top of the file (see [section 30](#30-preprocessor-directives) and [guide 04](04-tooling-build-and-deploy.md)):

```csharp
// file: humanize.cs
#:package Humanizer@3.0.10
using Humanizer;

Console.WriteLine("PlaceOrderRequest".Humanize());
Console.WriteLine(3.ToWords() + " " + "order".ToQuantity(3));
Console.WriteLine(TimeSpan.FromMinutes(135).Humanize(precision: 2));
```

```console
$ dotnet run humanize.cs
Place order request
three 3 orders
2 hours, 15 minutes
```

For anything bigger than one file you create a project:

```console
$ dotnet new console -o HelloApp --framework net11.0
The template "Console App" was created successfully.

Processing post-creation actions...
Restoring <any>/HelloApp/HelloApp.csproj:
...
Restore succeeded.

$ cd HelloApp
$ dotnet run
Hello, World!
```

The generated project file is short. `ImplicitUsings` and `Nullable` are explained in the next sections:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

</Project>
```

A file-based app behaves like a project with these same defaults, plus `PublishAot=true`. Native AOT (ahead-of-time compilation, see [guide 10](10-performance-and-low-level.md)) does not allow runtime code generation, so with that default the compiler warns when you use features such as `dynamic` or reflection-based JSON. You will see this once in [section 29](#29-dynamic-unsafe-code-and-spant-in-brief).

---

## 2. Program structure

### Top-level statements

A C# program needs an entry point. Since C# 9 you can write statements directly at the top of **one** file in the project; the compiler wraps them in a generated `Main` method. `args` is available as a variable, `await` works, and `return 3;` sets the exit code.

```csharp
// file: toplevel.cs
// Statements first...
var greeting = Greet("top-level statements");
Console.WriteLine(greeting);
Console.WriteLine($"args.Length = {args.Length}");
return 3;   // the process exit code

// ...then local functions and type declarations.
static string Greet(string what) => $"Hello, {what}";
```

```console
$ dotnet run toplevel.cs; echo "exit code: $?"
Hello, top-level statements
args.Length = 0
exit code: 3
```

Rules: top-level statements must come before any type or namespace declarations in that file, and only one file in a project may have them. Methods declared between the statements are *local functions* of the generated `Main`, not class methods.

### The classic Main method

The explicit form is still common in libraries, samples and older code. `Main` must be `static` and may return `void`, `int`, `Task` or `Task<int>`, with or without `string[] args`.

```csharp
// file: classicmain.cs
namespace Demo;

internal static class Program
{
    private static int Main(string[] args)
    {
        Console.WriteLine("Hello from Main");
        return 0;
    }
}
```

```console
$ dotnet run classicmain.cs
Hello from Main
```

### Namespaces

A *namespace* groups types and prevents name clashes, like a Java package, but it is not tied to folders and does not control access. The block form can nest; the *file-scoped* form (C# 10) applies to the whole file and saves one level of indentation. Prefer file-scoped namespaces in new code.

```csharp
// Block-scoped (classic)
namespace Orders.Domain
{
    public class Order { }
}

// File-scoped (C# 10): everything below belongs to Orders.Domain
namespace Orders.Domain;

public class Order { }
```

The convention is that the namespace matches the folder path under the project (`Orders.Domain` in `Domain/`), and the analyzer rule IDE0130 can enforce it.

### using directives, aliases and global usings

```csharp
// file: usings.cs
using System.Text;                       // import a namespace
using static System.Math;                // import static members of a type
using Inv = System.Globalization.CultureInfo;  // alias a type
using Point = (int X, int Y);            // C# 12: alias any type, even a tuple
using IntList = System.Collections.Generic.List<int>;

var sb = new StringBuilder();
sb.Append(Sqrt(16)).Append(' ').Append(PI.ToString("F2"));
Console.WriteLine(sb);

Point p = (3, 4);
Console.WriteLine($"{p.X},{p.Y} distance {Sqrt(p.X * p.X + p.Y * p.Y)}");

IntList list = [1, 2, 3];
Console.WriteLine(string.Join("+", list) + " = " + list.Sum().ToString("N1", Inv.InvariantCulture));
```

```console
$ dotnet run usings.cs
4 3.14
3,4 distance 5
1+2+3 = 6.0
```

A `global using` (C# 10) applies to every file in the project. Put them in one file, often called `GlobalUsings.cs`:

```csharp
global using System.Text.Json;
global using static System.Math;
global using Orders.Domain;
```

With `<ImplicitUsings>enable</ImplicitUsings>` (the default in new projects and in file-based apps) the SDK generates global usings for the common namespaces of your project type. For a console app these are `System`, `System.Collections.Generic`, `System.IO`, `System.Linq`, `System.Net.Http`, `System.Threading` and `System.Threading.Tasks`; web projects add ASP.NET Core namespaces. That is why the examples in this guide can use `Console`, `List<T>` and LINQ without any `using` line. You can add or remove entries in the project file:

```xml
<ItemGroup>
  <Using Include="Orders.Domain" />
  <Using Include="System.Net.Http" Remove="true" />
</ItemGroup>
```

### Comments and XML documentation

```csharp
// A single-line comment
/* A block comment */

/// <summary>Returns the order total including tax.</summary>
/// <param name="rate">Tax rate, for example 0.2 for 20 %.</param>
/// <returns>The gross total.</returns>
public decimal GrossTotal(decimal rate) => Total * (1 + rate);
```

`///` comments are XML documentation. IDEs show them as tooltips; `<GenerateDocumentationFile>true</GenerateDocumentationFile>` writes them to an XML file that ships next to a library's `.dll`.

### Naming conventions

| Element | Convention | Example |
|---|---|---|
| Namespaces, types, methods, properties, events, constants | PascalCase | `OrderService`, `PlaceAsync`, `MaxItems` |
| Interfaces | `I` + PascalCase | `IOrderRepository` |
| Type parameters | `T` or `T` + PascalCase | `T`, `TKey`, `TResult` |
| Local variables, parameters | camelCase | `orderId` |
| Private fields | `_camelCase` | `_repository` |
| Async methods | suffix `Async` | `SaveChangesAsync` |

Unlike Java, methods and properties are PascalCase, and there are no getter/setter methods: you use properties ([section 11](#11-properties-indexers-and-the-field-keyword)).

---

## 3. Types: value types and reference types

Every type in C# is either a **value type** or a **reference type**, and the difference matters more than in Java, because you can define your own value types.

- A variable of a **value type** (`int`, `double`, `bool`, `DateTime`, any `struct` or `enum`) holds the value itself. Assignment copies the whole value.
- A variable of a **reference type** (`string`, arrays, any `class`, `record`, `interface`, `delegate`) holds a reference to an object on the managed heap. Assignment copies the reference, so two variables can point to the same object.

```csharp
// file: valueref.cs
var a = new PointStruct { X = 1 };
var b = a;            // copies the whole struct
b.X = 99;
Console.WriteLine($"struct: a.X={a.X}, b.X={b.X}");

var c = new PointClass { X = 1 };
var d = c;            // copies the reference: same object
d.X = 99;
Console.WriteLine($"class:  c.X={c.X}, d.X={d.X}");

struct PointStruct { public int X; }
class PointClass { public int X; }
```

```console
$ dotnet run valueref.cs
struct: a.X=1, b.X=99
class:  c.X=99, d.X=99
```

"Value types live on the stack" is a simplification: a value type lives wherever its container lives. A local `int` is on the stack (or in a register), but an `int` field of a class lives inside that object on the heap, and an `int[]` stores its elements on the heap. What matters is the copy semantics.

All types derive from `System.Object` (`object`), including value types. This *unified type system* means an `int` can be stored in an `object` variable; the runtime then **boxes** it (copies it into a new heap object). Unboxing copies it back out and needs an exact type match.

```csharp
// file: boxing.cs
int n = 42;
object boxed = n;          // boxing: allocates a heap object holding a copy
n = 7;
Console.WriteLine(boxed);  // still 42: the box holds a copy

int back = (int)boxed;     // unboxing: type must match exactly
Console.WriteLine(back);

try
{
    long wrong = (long)boxed;   // an int box cannot be unboxed as long
}
catch (InvalidCastException e)
{
    Console.WriteLine(e.GetType().Name);
}
long right = (int)boxed;        // unbox to int first, then widen to long
Console.WriteLine(right);
```

```console
$ dotnet run boxing.cs
42
42
InvalidCastException
42
```

Boxing happens silently when a value type is converted to `object` or to an interface it implements, for example `IComparable c = 5;`. Generics ([section 19](#19-generics)) exist largely to avoid it: a `List<int>` stores raw `int`s, while the old `ArrayList` boxed every element.

### Built-in types

C# keywords are aliases for .NET types: `int` is exactly `System.Int32`, `string` is exactly `System.String`.

| Keyword | .NET type | Size | Range / precision | Literal |
|---|---|---|---|---|
| `bool` | `Boolean` | 1 byte | `true`, `false` | `true` |
| `byte` | `Byte` | 8 bit | 0 to 255 | `(byte)1` |
| `sbyte` | `SByte` | 8 bit | -128 to 127 | `(sbyte)-1` |
| `short` | `Int16` | 16 bit | -32,768 to 32,767 | `(short)1` |
| `ushort` | `UInt16` | 16 bit | 0 to 65,535 | `(ushort)1` |
| `int` | `Int32` | 32 bit | about ±2.1 billion | `42`, `0x2A`, `0b10_1010` |
| `uint` | `UInt32` | 32 bit | 0 to about 4.3 billion | `42u` |
| `long` | `Int64` | 64 bit | about ±9.2·10^18 | `42L` |
| `ulong` | `UInt64` | 64 bit | 0 to about 1.8·10^19 | `42ul` |
| `nint` / `nuint` | `IntPtr` / `UIntPtr` | 32 or 64 bit | native pointer size | `(nint)42` |
| — | `Int128` / `UInt128` | 128 bit | about ±1.7·10^38 | `(Int128)42` |
| `float` | `Single` | 32 bit | ~7 significant digits | `1.5f` |
| `double` | `Double` | 64 bit | ~15–17 significant digits | `1.5`, `1e6` |
| `decimal` | `Decimal` | 128 bit | 28–29 significant digits, base 10 | `1.5m` |
| — | `Half` | 16 bit | ~3 significant digits | `(Half)1.5` |
| `char` | `Char` | 16 bit | one UTF-16 code unit | `'a'`, `'\u00e9'` |
| `string` | `String` | reference | immutable UTF-16 text | `"text"` |
| `object` | `Object` | reference | base of all types | `new object()` |

Notes that surprise newcomers:

- C# has unsigned integer types (Java does not).
- `decimal` is a base-10 floating-point type: `0.1m + 0.2m == 0.3m` is `true`. Use it for money. `double` is base 2 and fast; use it for measurements and science. [Guide 02](02-base-class-library.md) compares them in depth, with `BigInteger`, `Int128` and generic math.
- `char` is a UTF-16 *code unit*, not a full Unicode character; emoji need two `char`s. [Section 6](#6-strings-characters-and-interpolation) shows `Rune`.
- Digit separators `_` work in any numeric literal: `1_000_000`, `0xFF_FF`, `0b1010_0101`.

```csharp
// file: builtins.cs
Console.WriteLine($"int:     {int.MinValue} .. {int.MaxValue}");
Console.WriteLine($"long:    {long.MaxValue}");
Console.WriteLine($"ulong:   {ulong.MaxValue}");
Console.WriteLine($"Int128:  {Int128.MaxValue}");
Console.WriteLine($"double:  {double.MaxValue}, epsilon {double.Epsilon}");
Console.WriteLine($"decimal: {decimal.MaxValue}");
Console.WriteLine($"sizeof(nint) on this machine: {IntPtr.Size} bytes");
Console.WriteLine($"0.1 + 0.2 == 0.3 as double:  {0.1 + 0.2 == 0.3}");
Console.WriteLine($"0.1 + 0.2 == 0.3 as decimal: {0.1m + 0.2m == 0.3m}");
Console.WriteLine($"0.1 + 0.2 as double = {0.1 + 0.2}");
Console.WriteLine($"1.0 / 0 = {1.0 / 0}, 0.0 / 0 = {0.0 / 0}");
Console.WriteLine($"binary 0b1010_1010 = {0b1010_1010}, hex 0xFF = {0xFF}");
Console.WriteLine($"int is System.Int32: {typeof(int) == typeof(System.Int32)}");
```

```console
$ dotnet run builtins.cs
int:     -2147483648 .. 2147483647
long:    9223372036854775807
ulong:   18446744073709551615
Int128:  170141183460469231731687303715884105727
double:  1.7976931348623157E+308, epsilon 5E-324
decimal: 79228162514264337593543950335
sizeof(nint) on this machine: 8 bytes
0.1 + 0.2 == 0.3 as double:  False
0.1 + 0.2 == 0.3 as decimal: True
0.1 + 0.2 as double = 0.30000000000000004
1.0 / 0 = Infinity, 0.0 / 0 = NaN
binary 0b1010_1010 = 170, hex 0xFF = 255
int is System.Int32: True
```

### Default values

Fields, array elements and `default` get the type's *default value*: all bits zero. That is `0` for numbers, `false` for `bool`, `'\0'` for `char`, `null` for reference types, and a struct with all fields at their defaults. Local variables have no default: the compiler refuses to read one that is not *definitely assigned*.

```csharp
// file: defaults.cs
int[] numbers = new int[2];
string[] names = new string[2];
Console.WriteLine($"[{numbers[0]}] [{names[0] is null}]");
Console.WriteLine($"default(int)={default(int)}, default(bool)={default(bool)}");
Console.WriteLine($"default(DateTime)={default(DateTime):yyyy-MM-dd}");
int x;
// Console.WriteLine(x);  // error CS0165: Use of unassigned local variable 'x'
x = 5;
Console.WriteLine(x);
```

```console
$ dotnet run defaults.cs
[0] [True]
default(int)=0, default(bool)=False
default(DateTime)=0001-01-01
5
```

### var, const and readonly

`var` lets the compiler infer the type of a local from its initializer. The variable is still statically typed; `var` is not `dynamic`. Use it when the type is obvious from the right-hand side.

```csharp
var count = 10;                        // int
var names = new List<string>();        // List<string>
var total = 10m;                       // decimal
// var nothing = null;                 // error: cannot infer a type from null
```

*Target-typed* `new` (C# 9) is the mirror image: the type is on the left and `new()` infers it. It is handy for fields, where `var` is not allowed.

```csharp
private readonly Dictionary<string, List<int>> _index = new();
List<string> names = new() { "Ann", "Bob" };
```

- `const` is a compile-time constant: numbers, `bool`, `char`, `string`, enums, or `null`. Its value is copied into every place that uses it, even in other assemblies, so changing a public `const` requires recompiling callers.
- `readonly` fields can be assigned only in the declaration or a constructor. They can hold any type and are evaluated at run time.
- `static readonly` is the usual choice for "constant" objects: `public static readonly TimeSpan Timeout = TimeSpan.FromSeconds(30);`.

---

## 4. Conversions, casting and checked arithmetic

### Implicit and explicit conversions

A conversion that can never lose information is *implicit*: `int` to `long`, `int` to `double`, `float` to `double`, a derived class to its base class. A conversion that may lose information or fail needs an explicit *cast* `(T)value`.

```csharp
// file: conversions.cs
int i = 1_000;
long l = i;                 // implicit widening
double d = i;               // implicit
byte b = (byte)i;           // explicit: keeps the low 8 bits (1000 = 0x3E8)
Console.WriteLine($"(byte)1000 = {b}");

double pi = 3.99;
Console.WriteLine($"(int)3.99 = {(int)pi}");              // truncates toward zero
Console.WriteLine($"(int)-3.99 = {(int)-3.99}");
Console.WriteLine($"Math.Round(2.5) = {Math.Round(2.5)}");  // banker's rounding!
Console.WriteLine($"Math.Round(3.5) = {Math.Round(3.5)}");
Console.WriteLine($"Math.Round(2.5, MidpointRounding.AwayFromZero) = {Math.Round(2.5, MidpointRounding.AwayFromZero)}");

long big = 1L << 40;
float f = big;              // implicit but can lose precision
Console.WriteLine($"long -> float: {big} -> {f}");
double huge = 1e10, nan = double.NaN;  // variables: constants are checked by the compiler
Console.WriteLine($"(int)1e10 = {(int)huge}");          // out of range: saturates on .NET 9+
Console.WriteLine($"(int)NaN = {(int)nan}");
```

```console
$ dotnet run conversions.cs
(byte)1000 = 232
(int)3.99 = 3
(int)-3.99 = -3
Math.Round(2.5) = 2
Math.Round(3.5) = 4
Math.Round(2.5, MidpointRounding.AwayFromZero) = 3
long -> float: 1099511627776 -> 1.0995116E+12
(int)1e10 = 2147483647
(int)NaN = 0
```

Three surprises:

- The compiler checks conversions of *constants*: `(int)1e10` or `(byte)300` written with literals is a compile error (CS0221). That is why the demo stores the values in variables first.
- `Math.Round` uses *banker's rounding* (round half to even) by default, so `Math.Round(2.5)` is `2`. Pass `MidpointRounding.AwayFromZero` for the school rule.
- Casting an out-of-range floating-point value to an integer used to give platform-dependent garbage. Since .NET 9 it *saturates* on all platforms: values above the range become `MaxValue`, and `NaN` becomes `0`.

### checked and unchecked

Integer arithmetic **wraps around silently** by default, like in Java. Inside a `checked` block or expression, overflow throws `OverflowException` instead. You can make `checked` the default for a whole project with `<CheckForOverflowUnderflow>true</CheckForOverflowUnderflow>`, and opt out locally with `unchecked`.

```csharp
// file: checked.cs
int max = int.MaxValue;
int wrapped = max + 1;                     // silently wraps
Console.WriteLine($"unchecked: {wrapped}");

try
{
    int boom = checked(max + 1);
    Console.WriteLine(boom);
}
catch (OverflowException e)
{
    Console.WriteLine($"checked: {e.Message}");
}

checked
{
    try
    {
        int value = 300;
        byte small = (byte)value; // also checked: casts inside the block
        Console.WriteLine(small);
    }
    catch (OverflowException) { Console.WriteLine("checked cast overflowed"); }
}

// Constant expressions are always checked at compile time:
// int c = int.MaxValue + 1;           // error CS0220
int c = unchecked(int.MaxValue + 1);   // explicitly allowed
Console.WriteLine(c);

// decimal arithmetic always checks overflow; double never throws
decimal dm = decimal.MaxValue;
try { var m = dm + 1m; } catch (OverflowException) { Console.WriteLine("decimal overflow"); }
double dd = double.MaxValue;
Console.WriteLine(dd * 2);
```

```console
$ dotnet run checked.cs
unchecked: -2147483648
checked: Arithmetic operation resulted in an overflow.
checked cast overflowed
-2147483648
decimal overflow
Infinity
```

Use `checked` wherever a silent wrap would be a bug (quantities, money in cents, sizes). Integer division by zero always throws `DivideByZeroException`; floating-point division by zero gives infinity or `NaN`.

### Parsing and converting strings

```csharp
// file: parsing.cs
using System.Globalization;

int a = int.Parse("123");                        // throws FormatException if invalid
bool ok = int.TryParse("12x", out int b);        // no exception: returns false
Console.WriteLine($"{a} {ok} {b}");

if (decimal.TryParse("19.99", NumberStyles.Number, CultureInfo.InvariantCulture, out var price))
    Console.WriteLine($"price {price}");

// Culture matters: in German, ',' is the decimal separator
var de = CultureInfo.GetCultureInfo("de-DE");
Console.WriteLine(double.Parse("1,5", de));
Console.WriteLine(double.Parse("1,5", CultureInfo.InvariantCulture)); // ',' = thousands separator!

Console.WriteLine(Convert.ToInt32("FF", 16));    // base conversion
Console.WriteLine(Convert.ToString(255, 2));
Console.WriteLine(Convert.ToInt32(2.5));         // Convert rounds half to even: 2
Console.WriteLine(Convert.ToBoolean("True"));
```

```console
$ dotnet run parsing.cs
123 False 0
price 19.99
1.5
15
255
11111111
2
True
```

`Parse` and `TryParse` without a culture use the *current* culture of the thread. Code that parses machine data (files, JSON, config) should pass `CultureInfo.InvariantCulture`. [Guide 02](02-base-class-library.md) covers formatting, parsing and cultures in detail.

### Reference conversions: is, as and casts

For reference types a cast checks the runtime type and throws `InvalidCastException` if it does not match. `as` returns `null` instead of throwing. Modern code usually prefers the `is` pattern, which tests and declares a variable in one step ([section 21](#21-pattern-matching)).

```csharp
// file: refcasts.cs
object o = "hello";

string s1 = (string)o;               // cast: throws if o is not a string
string? s2 = o as string;            // as: null if o is not a string
if (o is string s3)                  // pattern: test + assign
    Console.WriteLine($"{s1} {s2} {s3.ToUpper()}");

object number = 42;
Console.WriteLine(number as string ?? "(not a string)");
Console.WriteLine(number is int n && n > 40);

try { var bad = (string)number; }
catch (InvalidCastException e) { Console.WriteLine(e.Message); }
```

```console
$ dotnet run refcasts.cs
hello hello HELLO
(not a string)
True
Unable to cast object of type 'System.Int32' to type 'System.String'.
```

---

## 5. Operators

### Arithmetic, comparison and logic

| Category | Operators | Notes |
|---|---|---|
| Arithmetic | `+ - * / %` | Integer `/` truncates toward zero; `%` takes the sign of the left operand |
| Increment | `++x x++ --x x--` | Prefix returns the new value, postfix the old one |
| Comparison | `== != < > <= >=` | `==` on classes compares references unless overloaded (`string` overloads it) |
| Logical | `&& \|\| !` | Short-circuit |
| Non-short-circuit | `& \| ^` | On `bool`: evaluate both sides; `^` is XOR |
| Bitwise | `& \| ^ ~ << >> >>>` | `>>` is arithmetic on signed types; `>>>` (C# 11) always shifts in zeros |
| Conditional | `c ? a : b` | Also `ref` form: `ref c ? ref a : ref b` |
| Null | `?? ??= ?. ?[]` | See below |
| Type | `is as typeof sizeof nameof default` | |
| Index/range | `^ ..` | `arr[^1]`, `arr[1..3]` ([section 9](#9-arrays-indices-ranges-and-collection-expressions)) |
| Lambda | `=>` | Also expression-bodied members |
| Switch expression | `x switch { ... }` | [Section 21](#21-pattern-matching) |
| `with` | `record with { P = v }` | Non-destructive copy ([section 16](#16-records)) |

```csharp
// file: operators.cs
Console.WriteLine($"7 / 2 = {7 / 2}, -7 / 2 = {-7 / 2}, 7 / 2.0 = {7 / 2.0}");
Console.WriteLine($"7 % 3 = {7 % 3}, -7 % 3 = {-7 % 3}");
int i = 5;
Console.WriteLine($"i++ gives {i++}, then i = {i}; ++i gives {++i}");
Console.WriteLine($"-16 >> 2 = {-16 >> 2}, -16 >>> 2 = {-16 >>> 2}");
Console.WriteLine($"1 << 33 = {1 << 33} (int shift count is masked to 5 bits)");
Console.WriteLine($"0b1100 & 0b1010 = {0b1100 & 0b1010}, | = {0b1100 | 0b1010}, ^ = {0b1100 ^ 0b1010}, ~0 = {~0}");
Console.WriteLine($"true ^ true = {true ^ true}");

int calls = 0;
bool Check() { calls++; return true; }
_ = false && Check();   // short-circuit: Check not called
_ = false & Check();    // both sides evaluated
Console.WriteLine($"Check called {calls} time(s)");

Console.WriteLine($"nameof(i) = {nameof(i)}, typeof(int) = {typeof(int)}, sizeof(long) = {sizeof(long)}");
```

```console
$ dotnet run operators.cs
7 / 2 = 3, -7 / 2 = -3, 7 / 2.0 = 3.5
7 % 3 = 1, -7 % 3 = -1
i++ gives 5, then i = 6; ++i gives 7
-16 >> 2 = -4, -16 >>> 2 = 1073741820
1 << 33 = 2 (int shift count is masked to 5 bits)
0b1100 & 0b1010 = 8, | = 14, ^ = 6, ~0 = -1
true ^ true = False
Check called 1 time(s)
nameof(i) = i, typeof(int) = System.Int32, sizeof(long) = 8
```

`1 << 33` is `2`, not 0: for `int` the shift count is taken modulo 32 (modulo 64 for `long`), the same rule as in Java.

### Null operators

| Operator | Meaning |
|---|---|
| `a ?? b` | `a` if it is not null, otherwise `b` (null-coalescing) |
| `a ??= b` | Assign `b` to `a` only if `a` is null (C# 8) |
| `a?.B` | `null` if `a` is null, otherwise `a.B` (null-conditional member access) |
| `a?[i]` | `null` if `a` is null, otherwise `a[i]` |
| `a?.B = v` | Assign only if `a` is not null (null-conditional assignment, **C# 14**) |
| `x!` | Null-forgiving: tells the compiler "this is not null"; no runtime effect ([section 20](#20-nullable-value-types-and-nullable-reference-types)) |

```csharp
// file: nullops.cs
string? name = null;
Console.WriteLine(name ?? "(no name)");
Console.WriteLine(name?.Length);            // prints an empty line: the result is null
Console.WriteLine(name?.Length ?? -1);

name ??= "Ann";
name ??= "Bob";                             // no effect: name is not null
Console.WriteLine(name);

int[]? numbers = null;
Console.WriteLine(numbers?[0] ?? 0);

// The whole chain stops at the first null ("short-circuits")
Customer? customer = new Customer();
Console.WriteLine(customer.Address?.City.ToUpper() ?? "no address");

// C# 14: null-conditional assignment. The right side runs only if the target is not null.
Customer? nobody = null;
nobody?.Address = Load("not evaluated");
customer?.Address = Load("evaluated");
customer?.Visits += 1;                     // compound assignment works too
Console.WriteLine($"{customer?.Address?.City}, visits {customer?.Visits}");

// Throw expressions combine well with ??
string Require(string? s) => s ?? throw new ArgumentNullException(nameof(s));
Console.WriteLine(Require("ok"));

static Address Load(string why) { Console.WriteLine($"Load({why})"); return new Address("Turin"); }

class Customer { public Address? Address { get; set; } public int Visits { get; set; } }
record Address(string City);
```

```console
$ dotnet run nullops.cs
(no name)

-1
Ann
0
no address
Load(evaluated)
Turin, visits 1
ok
```

Null-conditional assignment does not allow `++` or `--` (`customer?.Visits++` is an error); use `+= 1`.

### Operator precedence

From highest to lowest (operators on the same row have the same precedence):

| Level | Operators |
|---|---|
| Primary | `x.y x?.y x[] x?[] f(x) x++ x-- x! new typeof checked unchecked default nameof sizeof stackalloc` |
| Unary | `+x -x !x ~x ++x --x ^x (T)x await &x *x true false` |
| Range | `x..y` |
| `switch`, `with` | `x switch {...}`, `x with {...}` |
| Multiplicative | `* / %` |
| Additive | `+ -` |
| Shift | `<< >> >>>` |
| Relational, type | `< > <= >= is as` |
| Equality | `== !=` |
| Logical | `&` then `^` then `\|` |
| Conditional | `&&` then `\|\|` |
| Null-coalescing | `??` |
| Conditional | `?:` |
| Assignment, lambda | `= += -= *= /= %= &= \|= ^= <<= >>= >>>= ??= =>` |

Assignment, `??` and `?:` are right-associative; everything else is left-associative. When in doubt, add parentheses: `a ?? b + c` means `a ?? (b + c)`.

---

## 6. Strings, characters and interpolation

`string` is an immutable sequence of UTF-16 `char`s. Every "modification" creates a new string. `==` compares contents (the `string` class overloads it), unlike Java, where `==` compares references.

```csharp
// file: strings.cs
string a = "hello";
string b = string.Concat("hel", "lo");     // built at run time
Console.WriteLine($"a == b: {a == b}, same object: {ReferenceEquals(a, b)}");

string s = "  Hello, World  ";
Console.WriteLine($"[{s.Trim()}] [{s.ToUpperInvariant()}] len={s.Length}");
Console.WriteLine(s.Trim().Replace("World", "C#"));
Console.WriteLine(string.Join(" | ", "a,b,,c".Split(',')));
Console.WriteLine(string.Join(" | ", "a,b,,c".Split(',', StringSplitOptions.RemoveEmptyEntries)));
Console.WriteLine($"Contains: {s.Contains("world", StringComparison.OrdinalIgnoreCase)}");
Console.WriteLine($"IndexOf: {s.IndexOf('W')}, Substring: {s.Substring(2, 5)}, slice: {s[2..7]}");
Console.WriteLine($"StartsWith: {s.TrimStart().StartsWith("Hell", StringComparison.Ordinal)}");
Console.WriteLine($"IsNullOrWhiteSpace: {string.IsNullOrWhiteSpace("   ")}");
Console.WriteLine(new string('-', 10) + "|" + "7".PadLeft(3, '0'));
```

```console
$ dotnet run strings.cs
a == b: True, same object: False
[Hello, World] [  HELLO, WORLD  ] len=16
Hello, C#
a | b |  | c
a | b | c
Contains: True
IndexOf: 9, Substring: Hello, slice: Hello
StartsWith: True
IsNullOrWhiteSpace: True
----------|007
```

Always say which comparison you mean: `StringComparison.Ordinal` (byte-wise, fast, right for identifiers, keys and protocols) or a culture-aware comparison for text shown to users. [Guide 02](02-base-class-library.md) explains comparison, culture, normalization, `StringBuilder` and encodings.

### Literals: escapes, verbatim and raw strings

```csharp
// file: literals.cs
Console.WriteLine("Tab:\t| quote:\" backslash:\\ unicode:\u00e9 escape char code:" + (int)'\e');
Console.WriteLine(@"Verbatim: C:\temp\new ""quoted""");

// Raw string literal (C# 11): starts and ends with at least three quotes.
// No escapes at all; indentation up to the closing quotes is removed.
string json = """
    {
      "name": "Ann",
      "path": "C:\temp"
    }
    """;
Console.WriteLine(json);

// Need """ inside? Use more quotes for the delimiters.
Console.WriteLine(""""He said """hi"""."""");
```

```console
$ dotnet run literals.cs
Tab:	| quote:" backslash:\ unicode:é escape char code:27
Verbatim: C:\temp\new "quoted"
{
  "name": "Ann",
  "path": "C:\temp"
}
He said """hi""".
```

`\e` (C# 13) is the escape character U+001B, used in terminal color codes. In a multi-line raw string, the content starts on the line after the opening quotes, and the whitespace before the closing quotes is removed from every line.

### String interpolation

An *interpolated string* starts with `$`. Inside `{...}` you can put any expression, an *alignment* after a comma (negative = left-aligned), and a *format string* after a colon.

```csharp
// file: interpolation.cs
using System.Globalization;

CultureInfo.CurrentCulture = CultureInfo.InvariantCulture; // stable output for this demo

var name = "Widget";
decimal price = 1234.5m;
var when = new DateTime(2026, 12, 8, 14, 30, 0);

Console.WriteLine($"{name} costs {price:C2} on {when:yyyy-MM-dd HH:mm}");
Console.WriteLine($"|{name,10}|{name,-10}|{price,12:N2}|");
Console.WriteLine($"hex {255:X4}, percent {0.256:P1}, exp {12345.678:E2}, fixed {Math.PI:F3}");
Console.WriteLine($"Braces: {{literal}} and a ternary: {(price > 1000 ? "expensive" : "cheap")}");
Console.WriteLine($"Debug-style: {nameof(price)}={price}");

// Format with a specific culture
var it = CultureInfo.GetCultureInfo("it-IT");
Console.WriteLine(string.Create(it, $"Italian: {price:N2} {when:D}"));
Console.WriteLine(FormattableString.Invariant($"Invariant: {price:N2}"));

// Raw interpolated strings: the number of $ = how many braces open a hole
var raw = $$"""
    { "name": "{{name}}", "price": {{price}} }
    """;
Console.WriteLine(raw);
```

```console
$ dotnet run interpolation.cs
Widget costs ¤1,234.50 on 2026-12-08 14:30
|    Widget|Widget    |    1,234.50|
hex 00FF, percent 25.6 %, exp 1.23E+004, fixed 3.142
Braces: {literal} and a ternary: expensive
Debug-style: price=1234.5
Italian: 1.234,50 martedì 8 dicembre 2026
Invariant: 1,234.50
{ "name": "Widget", "price": 1234.5 }
```

The `¤` in the first line is not a typo: the invariant culture has no currency, so `C` formats with the generic currency sign. Format money with a real culture (`en-US`, `it-IT`) or with `N2` plus an explicit currency code.

Interpolation uses the *current culture* for numbers and dates, which is a classic bug source in servers (the decimal separator changes with the machine's locale). Use `string.Create(CultureInfo.InvariantCulture, $"...")` or `FormattableString.Invariant` for machine-readable output.

Since C# 10, interpolated strings are compiled to *interpolated string handlers*: `$"..."` passed to `StringBuilder.Append` or to a logging method writes directly into a buffer instead of creating a temporary string, and a handler can skip formatting completely (for example `Debug.Assert` when the condition is true).

### UTF-8 string literals

A `u8` suffix (C# 11) produces the UTF-8 bytes of a literal at compile time, as a `ReadOnlySpan<byte>`. It is useful for protocols, HTTP headers and JSON writers.

```csharp
// file: utf8.cs
using System.Text;

ReadOnlySpan<byte> bytes = "héllo"u8;
Console.WriteLine($"{bytes.Length} bytes: {Convert.ToHexString(bytes)}");
Console.WriteLine($"as UTF-16 string: {"héllo".Length} chars");
Console.WriteLine(Encoding.UTF8.GetString(bytes));
byte[] copy = "abc"u8.ToArray();   // ToArray if you need an array
Console.WriteLine(copy.Length);
```

```console
$ dotnet run utf8.cs
6 bytes: 68C3A96C6C6F
as UTF-16 string: 5 chars
héllo
3
```

### char and Rune

```csharp
// file: chars.cs
using System.Text;

char c = 'A';
Console.WriteLine($"{c} {(int)c} {(char)(c + 1)} {char.IsLetter(c)} {char.IsDigit('7')} {char.ToLowerInvariant(c)}");

string emoji = "I ❤ 🍕";   // the pizza is outside the Basic Multilingual Plane
Console.WriteLine($"Length (UTF-16 units): {emoji.Length}");
Console.WriteLine($"Runes (code points):    {emoji.EnumerateRunes().Count()}");
foreach (Rune r in "🍕".EnumerateRunes())
    Console.WriteLine($"U+{r.Value:X} needs {r.Utf16SequenceLength} chars and {r.Utf8SequenceLength} UTF-8 bytes");
Console.WriteLine(char.IsSurrogate(emoji[^1]));
```

```console
$ dotnet run chars.cs
A 65 B True True a
Length (UTF-16 units): 6
Runes (code points):    5
U+1F355 needs 2 chars and 4 UTF-8 bytes
True
```

`string.Length` counts UTF-16 code units. A `Rune` is one Unicode scalar value (code point). What a user sees as one character (a *grapheme cluster*, for example a flag or "é" written as `e` + combining accent) can be several runes; use `StringInfo` from `System.Globalization` for those.

---

## 7. Control flow

### if, else and the conditional operator

```csharp
if (total > 1000) discount = 0.1m;
else if (total > 500) discount = 0.05m;
else discount = 0;

var label = stock == 0 ? "sold out" : "available";
```

The condition must be a `bool`: `if (count)` with an `int` does not compile, as in Java.

### switch statements

A `switch` statement compares a value with *case labels*. Each section must end with `break`, `return`, `throw`, `continue` or `goto`; falling through from one non-empty section into the next is a compile error (a common source of bugs in C and Java that C# forbids). Several labels can share one section. Case labels can be any pattern ([section 21](#21-pattern-matching)), with an optional `when` guard.

```csharp
// file: switchstmt.cs
foreach (var input in new object[] { 1, 2, 7, "hi", 3.5, -4 })
{
    switch (input)
    {
        case 1:
        case 2:
            Console.WriteLine($"{input}: one or two");
            break;
        case int n when n < 0:
            Console.WriteLine($"{input}: negative int");
            break;
        case int n:
            Console.WriteLine($"{input}: other int {n}");
            break;
        case string s:
            Console.WriteLine($"{input}: string of length {s.Length}");
            break;
        default:
            Console.WriteLine($"{input}: something else ({input.GetType().Name})");
            break;
    }
}
```

```console
$ dotnet run switchstmt.cs
1: one or two
2: one or two
7: other int 7
hi: string of length 2
3.5: something else (Double)
-4: negative int
```

For producing a value, prefer the **switch expression** (`x switch { ... }`), shown in [section 21](#21-pattern-matching).

### Loops

```csharp
// file: loops.cs
for (int i = 0; i < 3; i++) Console.Write($"for{i} ");
Console.WriteLine();

int n = 0;
while (n < 3) Console.Write($"while{n++} ");
Console.WriteLine();

do { Console.Write($"do{n} "); } while (n < 3);   // body runs at least once
Console.WriteLine();

foreach (var fruit in new[] { "apple", "banana", "cherry" })
{
    if (fruit == "banana") continue;   // skip to next iteration
    Console.Write($"{fruit} ");
}
Console.WriteLine();

// foreach over a dictionary with deconstruction
var stock = new Dictionary<string, int> { ["apple"] = 3, ["pear"] = 0 };
foreach (var (fruit, count) in stock)
    Console.WriteLine($"{fruit}: {count}");

// Index while iterating
foreach (var (index, fruit) in new[] { "x", "y" }.Index())   // .NET 9 LINQ Index()
    Console.WriteLine($"{index}={fruit}");
```

```console
$ dotnet run loops.cs
for0 for1 for2
while0 while1 while2
do3
apple cherry
apple: 3
pear: 0
0=x
1=y
```

`foreach` works on anything with a `GetEnumerator()` method (it does not need to implement `IEnumerable`). You cannot add or remove elements of a `List<T>` or `Dictionary` while you `foreach` over it; the enumerator throws `InvalidOperationException`.

### Labeled break and continue (C# 15)

`break` and `continue` normally affect the innermost loop. Since C# 15 you can put a label on a loop and name it, which replaces the old "boolean flag" or `goto` workarounds for nested loops.

```csharp
// file: labeled.cs
int[][] grid =
[
    [1, 2, 3],
    [4, -1, 6],   // -1 = skip the rest of this row
    [7, 8, 0],    // 0 = stop everything
    [9, 9, 9],
];

rows: for (int r = 0; r < grid.Length; r++)
{
    foreach (var cell in grid[r])
    {
        if (cell < 0) continue rows;   // next row
        if (cell == 0) break rows;     // leave both loops
        Console.Write($"{cell} ");
    }
    Console.WriteLine($"(end of row {r})");
}
Console.WriteLine();
Console.WriteLine("done");
```

```console
$ dotnet run labeled.cs
1 2 3 (end of row 0)
4 7 8
done
```

Row 1 prints `4`, then `continue rows` jumps straight to row 2 without printing "(end of row 1)"; in row 2, `break rows` leaves both loops. On .NET 10 (C# 14) you would use `goto` or a flag. `goto` still exists (`goto label;`, `goto case 3;`, `goto default;` inside a `switch`), but you rarely need it.

---

## 8. Methods and parameters

A *method* is a function declared in a type. In top-level programs you can also declare *local functions*, which are methods inside another method.

```csharp
// Full syntax
public static int Add(int a, int b)
{
    return a + b;
}

// Expression-bodied member: for a single expression
public static int Multiply(int a, int b) => a * b;
```

### Overloading, optional and named arguments

```csharp
// file: arguments.cs
Console.WriteLine(Describe("Ann"));
Console.WriteLine(Describe("Bob", 42));
Console.WriteLine(Describe("Cid", city: "Rome"));            // skip age, name city
Console.WriteLine(Describe(age: 30, name: "Dee"));           // any order with names
Console.WriteLine(Shapes.Area(2));
Console.WriteLine(Shapes.Area(2, 3));
Console.WriteLine(Shapes.Area(2.0));

static string Describe(string name, int age = 0, string city = "unknown")
    => $"{name}, {age}, {city}";

// Overloads: same name, different parameter lists.
// (Local functions cannot be overloaded, so the overloads live in a class.)
static class Shapes
{
    public static int Area(int side) => side * side;
    public static int Area(int width, int height) => width * height;
    public static double Area(double radius) => Math.Round(Math.PI * radius * radius, 2);
}
```

```console
$ dotnet run arguments.cs
Ann, 0, unknown
Bob, 42, unknown
Cid, 0, Rome
Dee, 30, unknown
4
6
12.57
```

Default values must be compile-time constants (or `default`/`new()` for value types), and they are copied into the *caller's* compiled code, like `const`. Changing a default value in a library does not affect callers until they are recompiled.

### Value, ref, out and in parameters

By default arguments are passed **by value**: the method gets a copy of the variable. For a reference type, the copy is a copy of the reference, so the method can change the object but cannot make the caller's variable point to a different object. Parameter modifiers change that:

| Modifier | Caller writes | Meaning |
|---|---|---|
| (none) | `M(x)` | Copy of the value (or of the reference) |
| `ref` | `M(ref x)` | Alias for the caller's variable; must be assigned before the call; the method can read and write it |
| `out` | `M(out x)` or `M(out var x)` | Alias; the method **must** assign it; the caller need not initialize it |
| `in` | `M(x)` or `M(in x)` | Read-only alias; avoids copying large structs |
| `ref readonly` | `M(ref x)` or `M(in x)` | Read-only alias that should get a variable, not a temporary (C# 12) |

```csharp
// file: refparams.cs
int a = 1, b = 2;
Swap(ref a, ref b);
Console.WriteLine($"after Swap: a={a}, b={b}");

if (TryDivide(10, 3, out int quotient, out _))   // _ discards the remainder
    Console.WriteLine($"10 / 3 = {quotient}");

var list = new List<int> { 1 };
Reassign(list);
Console.WriteLine($"Reassign: count={list.Count}");   // the method only changed its own copy
Mutate(list);
Console.WriteLine($"Mutate:   count={list.Count}");   // but it can change the shared object
ReassignRef(ref list);
Console.WriteLine($"ReassignRef: count={list.Count}");

var big = new BigStruct(1, 2, 3, 4);
Console.WriteLine(Sum(in big));

static void Swap<T>(ref T x, ref T y) => (x, y) = (y, x);

static bool TryDivide(int x, int y, out int q, out int r)
{
    if (y == 0) { q = r = 0; return false; }
    q = x / y; r = x % y;
    return true;
}

static void Reassign(List<int> l) => l = new List<int>();
static void Mutate(List<int> l) => l.Add(2);
static void ReassignRef(ref List<int> l) => l = new List<int> { 7, 8, 9 };
static long Sum(in BigStruct s) => s.A + s.B + s.C + s.D;   // no copy, cannot modify s

readonly record struct BigStruct(long A, long B, long C, long D);
```

```console
$ dotnet run refparams.cs
after Swap: a=2, b=1
10 / 3 = 3
Reassign: count=1
Mutate:   count=2
ReassignRef: count=3
10
```

`out var` declares the variable at the call site. The *TryXxx* pattern (`bool TryParse(string, out T)`) is the idiomatic C# way to report "could not do it" without exceptions.

### ref returns and ref locals

A method can return a *reference* to a storage location, and a local can be a `ref` alias. This avoids copies of large structs and lets you modify array elements in place. It is mostly used in performance-sensitive code ([guide 10](10-performance-and-low-level.md)).

```csharp
// file: refreturn.cs
int[] scores = [10, 20, 30];
ref int highest = ref FindMax(scores);
highest = 0;                                   // writes into the array
Console.WriteLine(string.Join(",", scores));

ref int first = ref scores[0];
first++;
Console.WriteLine(scores[0]);

static ref int FindMax(int[] values)
{
    int index = 0;
    for (int i = 1; i < values.Length; i++)
        if (values[i] > values[index]) index = i;
    return ref values[index];
}
```

```console
$ dotnet run refreturn.cs
10,20,0
11
```

### params: variable numbers of arguments

`params` lets callers pass any number of arguments, or an existing collection. Before C# 13 the parameter had to be an array; since C# 13 it can be any collection type that supports collection expressions, including `ReadOnlySpan<T>` (no heap allocation) and `IEnumerable<T>`.

```csharp
// file: params.cs
Console.WriteLine(Sum());
Console.WriteLine(Sum(1, 2, 3));
Console.WriteLine(Sum([4, 5, 6]));                  // collection expression
Console.WriteLine(Join("-", "a", "b", "c"));
Console.WriteLine(Join("+", new List<string> { "x", "y" }));

static int Sum(params ReadOnlySpan<int> values)     // C# 13: no array allocated
{
    int total = 0;
    foreach (var v in values) total += v;
    return total;
}

static string Join(string separator, params IEnumerable<string> parts) => string.Join(separator, parts);
```

```console
$ dotnet run params.cs
0
6
15
a-b-c
x+y
```

### Local functions

A *local function* is declared inside another method. It can use the enclosing method's variables (it *captures* them), unless you mark it `static`, which forbids capturing and documents that it is a pure helper. Local functions are a good fit for recursive helpers and for validating arguments eagerly in iterators ([section 27](#27-iterators-and-yield)).

```csharp
// file: localfunc.cs
Console.WriteLine(Factorial(10));
Console.WriteLine(CountWords("the quick brown fox", minLength: 4));

static long Factorial(int n)
{
    ArgumentOutOfRangeException.ThrowIfNegative(n);
    return Loop(n);

    static long Loop(int k) => k <= 1 ? 1 : k * Loop(k - 1);   // static: captures nothing
}

static int CountWords(string text, int minLength)
{
    int count = 0;
    foreach (var w in text.Split(' '))
        Visit(w);
    return count;

    void Visit(string word)          // captures count and minLength
    {
        if (word.Length >= minLength) count++;
    }
}
```

```console
$ dotnet run localfunc.cs
3628800
2
```

### Argument validation helpers

The BCL has static "throw helpers" that keep guard clauses short and produce good messages, using `CallerArgumentExpression` ([section 28](#28-attributes)) to capture the argument's name automatically:

```csharp
// file: guards.cs
try { Ship(null!, 1); } catch (ArgumentException e) { Console.WriteLine(e.Message); }
try { Ship("SKU-1", 0); } catch (ArgumentException e) { Console.WriteLine(e.Message); }
try { Ship(" ", 1); } catch (ArgumentException e) { Console.WriteLine(e.Message); }

static void Ship(string sku, int quantity)
{
    ArgumentException.ThrowIfNullOrWhiteSpace(sku);
    ArgumentOutOfRangeException.ThrowIfNegativeOrZero(quantity);
    Console.WriteLine($"shipping {quantity} x {sku}");
}
```

```console
$ dotnet run guards.cs
Value cannot be null. (Parameter 'sku')
quantity ('0') must be a non-negative and non-zero value. (Parameter 'quantity')
Actual value was 0.
The value cannot be an empty string or composed entirely of whitespace. (Parameter 'sku')
```

Other helpers: `ArgumentNullException.ThrowIfNull`, `ArgumentOutOfRangeException.ThrowIfGreaterThan`, `ThrowIfLessThan`, `ThrowIfEqual`, `ObjectDisposedException.ThrowIf`.

---

## 9. Arrays, indices, ranges and collection expressions

### Arrays

An array is a fixed-size, zero-indexed sequence of elements of one type. Arrays are reference types; their length is fixed when created. C# has both *jagged* arrays (arrays of arrays, `int[][]`) and true *multi-dimensional* arrays (`int[,]`), which Java does not have.

```csharp
// file: arrays.cs
int[] a = new int[3];                 // three zeros
int[] b = { 1, 2, 3 };                // array initializer
int[] c = [4, 5, 6];                  // collection expression (C# 12)
var d = new[] { "x", "y" };           // implicitly typed: string[]

Console.WriteLine($"{a.Length} {b[0]} {c[^1]} {d.GetType()}");

int[,] grid = new int[2, 3];          // rectangular 2 x 3
grid[1, 2] = 9;
Console.WriteLine($"rank {grid.Rank}, {grid.GetLength(0)}x{grid.GetLength(1)}, grid[1,2]={grid[1, 2]}");

int[][] jagged = [[1], [2, 3], [4, 5, 6]];   // rows of different lengths
Console.WriteLine(string.Join(" / ", jagged.Select(row => string.Join(",", row))));

Array.Sort(b, (x, y) => y.CompareTo(x));     // sort in place, descending
Console.WriteLine(string.Join(",", b));
Console.WriteLine(Array.IndexOf(b, 2));
Array.Resize(ref b, 5);                      // allocates a new array and copies
Console.WriteLine(string.Join(",", b));

try { Console.WriteLine(a[3]); }
catch (IndexOutOfRangeException e) { Console.WriteLine(e.GetType().Name); }

// Arrays are covariant for reference types (a historical mistake, as in Java):
object[] objects = new string[1];
try { objects[0] = 42; }
catch (ArrayTypeMismatchException e) { Console.WriteLine(e.GetType().Name); }
```

```console
$ dotnet run arrays.cs
3 1 6 System.String[]
rank 2, 2x3, grid[1,2]=9
1 / 2,3 / 4,5,6
3,2,1
1
3,2,1,0,0
IndexOutOfRangeException
ArrayTypeMismatchException
```

For a resizable list use `List<T>` ([guide 02](02-base-class-library.md)). Arrays are the right choice for fixed-size buffers and for performance-critical code.

### Indices and ranges

C# 8 added two operators for sequences:

- `^n` is an index counted **from the end**: `^1` is the last element, `^0` is one past the end.
- `a..b` is a **range**: from index `a` (inclusive) to `b` (exclusive). Either side can be omitted.

```csharp
// file: ranges.cs
int[] n = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];
Console.WriteLine($"n[^1] = {n[^1]}, n[^3] = {n[^3]}");
Console.WriteLine(string.Join(",", n[2..5]));    // 2,3,4
Console.WriteLine(string.Join(",", n[..3]));     // first three
Console.WriteLine(string.Join(",", n[^3..]));    // last three
Console.WriteLine(string.Join(",", n[..]));      // a copy of everything

string s = "Hello, World";
Console.WriteLine(s[7..]);                       // "World"
Console.WriteLine(s[..^7]);                      // "Hello"

Index last = ^1;                                 // Index and Range are real types
Range middle = 3..^3;
Console.WriteLine($"{n[last]} {string.Join(",", n[middle])}");

// A range on an array COPIES; a range on a Span is a view (no copy)
int[] slice = n[0..2];
slice[0] = 100;
Span<int> view = n.AsSpan(0, 2);
view[1] = 200;
Console.WriteLine($"n[0]={n[0]}, n[1]={n[1]}");
```

```console
$ dotnet run ranges.cs
n[^1] = 9, n[^3] = 7
2,3,4
0,1,2
7,8,9
0,1,2,3,4,5,6,7,8,9
World
Hello
9 3,4,5,6
n[0]=0, n[1]=200
```

Ranges work on arrays, strings, spans and any type with an indexer plus a `Slice` method; `^` works on any type with `Count`/`Length` and an `int` indexer (so `list[^1]` works on `List<T>`).

### Collection expressions and the spread element

A *collection expression* (C# 12) is a bracketed list that the compiler turns into whatever collection type is expected: array, `List<T>`, `Span<T>`, `ImmutableArray<T>`, `HashSet<T>`, interfaces like `IEnumerable<T>` or `IReadOnlyList<T>`, and your own types. `..x` is the *spread element*: it inserts all elements of `x`. `[]` is an empty collection of any type.

```csharp
// file: collexpr.cs
using System.Collections.Immutable;

int[] array = [1, 2, 3];
List<int> list = [4, 5];
Span<int> span = [6, 7];
ImmutableArray<int> immutable = [8, 9];
IEnumerable<int> sequence = [10];
HashSet<string> set = ["a", "b", "a"];
IReadOnlyList<int> empty = [];

int[] all = [0, .. array, .. list, .. span, .. immutable, .. sequence, 11];
Console.WriteLine(string.Join(",", all));
Console.WriteLine($"set count {set.Count}, empty count {empty.Count}");

// Pass directly to methods
Console.WriteLine(Total([1, 2, 3]));
Console.WriteLine(Total([.. array, .. array]));

// C# 15: with(...) passes arguments to the collection's constructor
List<int> sized = [with(capacity: 100), .. array];
HashSet<string> names = [with(StringComparer.OrdinalIgnoreCase), "Ann", "ANN", "ann", "Bob"];
Dictionary<string, int> ages = [with(StringComparer.OrdinalIgnoreCase)];
ages["Ann"] = 30;
Console.WriteLine($"capacity {sized.Capacity}, names {names.Count}, ages[\"ANN\"]={ages["ANN"]}");

static int Total(IEnumerable<int> values) => values.Sum();
```

```console
$ dotnet run collexpr.cs
0,1,2,3,4,5,6,7,8,9,10,11
set count 2, empty count 0
6
12
capacity 100, names 2, ages["ANN"]=30
```

Notes:

- The compiler chooses an efficient construction strategy: for an array target, a known number of elements allocates exactly once; for `ReadOnlySpan<T>` of constants, it may use data embedded in the assembly with no allocation at all.
- When the target is an interface such as `IEnumerable<T>`, the compiler picks the concrete type (often an array or a hidden read-only list), so do not cast it back to `List<T>`.
- `var x = [1, 2];` does not compile: a collection expression needs a target type.
- The `with(...)` element (C# 15) must come first. It replaces code such as `new HashSet<string>(StringComparer.OrdinalIgnoreCase) { ... }`.
- Your own types support collection expressions through the `[CollectionBuilder]` attribute or an `Add` method plus a parameterless constructor.

### Object and collection initializers

Before collection expressions, C# used *initializers*, which you will see everywhere. An object initializer sets properties after the constructor runs; a collection initializer calls `Add` for each element; an index initializer calls the indexer.

```csharp
// file: initializers.cs
var order = new OrderLine { Sku = "SKU-1", Quantity = 2 };     // object initializer
var list = new List<string> { "a", "b" };                      // calls Add twice
var dict = new Dictionary<string, int> { ["one"] = 1, ["two"] = 2 }; // indexer
var old = new Dictionary<string, int> { { "three", 3 } };      // calls Add(key, value)
var nested = new Order { Lines = { order, new OrderLine { Sku = "SKU-2" } } }; // adds to existing list

Console.WriteLine($"{order.Sku} x{order.Quantity}; {list.Count}; {dict["two"]}; {old["three"]}; {nested.Lines.Count}");

class OrderLine { public string Sku { get; set; } = ""; public int Quantity { get; set; } = 1; }
class Order { public List<OrderLine> Lines { get; } = []; }
```

```console
$ dotnet run initializers.cs
SKU-1 x2; 2; 2; 3; 2
```

`Lines = { ... }` without `new` does not replace the list: it calls `Add` on the list the property already returns. That is why `Lines` can be get-only.

---

## 10. Classes and objects

A **class** is a reference type that bundles data (*fields*, *properties*) and behavior (*methods*). An instance is created with `new` and lives on the managed heap until the garbage collector reclaims it. Classes support single inheritance and any number of interfaces.

### Members and access modifiers

```csharp
// file: classes.cs
var account = new BankAccount("Ann", 100m);
account.Deposit(50m);
Console.WriteLine(account);
Console.WriteLine($"Accounts opened: {BankAccount.Count}");

try { account.Withdraw(1_000m); }
catch (InvalidOperationException e) { Console.WriteLine(e.Message); }

public class BankAccount
{
    // Fields: private by default; _camelCase by convention
    private decimal _balance;
    private readonly List<string> _log = [];

    // Static field: one per type, shared by all instances
    public static int Count { get; private set; }

    // Constructor: same name as the class, no return type
    public BankAccount(string owner, decimal initialBalance)
    {
        Owner = owner;
        _balance = initialBalance;
        Count++;
    }

    // Read-only auto-property: set only in the constructor
    public string Owner { get; }

    // Computed property
    public decimal Balance => _balance;

    public void Deposit(decimal amount)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(amount);
        _balance += amount;
        _log.Add($"+{amount}");
    }

    public void Withdraw(decimal amount)
    {
        if (amount > _balance)
            throw new InvalidOperationException($"Insufficient funds: balance {_balance}, requested {amount}");
        _balance -= amount;
        _log.Add($"-{amount}");
    }

    public override string ToString() => $"{Owner}: {Balance} ({string.Join(" ", _log)})";
}
```

```console
$ dotnet run classes.cs
Ann: 150 (+50)
Accounts opened: 1
Insufficient funds: balance 150, requested 1000
```

| Modifier | Visible to |
|---|---|
| `public` | Everyone |
| `private` | The containing type only (default for members) |
| `protected` | The containing type and derived types |
| `internal` | The same assembly (default for top-level types) |
| `protected internal` | Same assembly **or** derived types |
| `private protected` | Derived types **in the same assembly** (C# 7.2) |
| `file` | The same source file; top-level types only (C# 11) |

`internal` has no Java equivalent: it is "public inside my assembly". Library authors use it heavily; `[assembly: InternalsVisibleTo("MyLib.Tests")]` opens internals to a test project. A `file`-scoped type is invisible outside its source file, which source generators use to avoid name clashes.

### Constructors and constructor chaining

```csharp
// file: ctors.cs
Console.WriteLine(new Temperature());
Console.WriteLine(new Temperature(21.5));
Console.WriteLine(new Temperature(70, "F"));
Console.WriteLine(new Child("x"));

public class Temperature
{
    public double Value { get; }
    public string Unit { get; }

    public Temperature() : this(20.0) { }                  // chain to another constructor
    public Temperature(double celsius) : this(celsius, "C") { }
    public Temperature(double value, string unit)
    {
        Value = value;
        Unit = unit;
    }

    public override string ToString() => $"{Value} {Unit}";
}

public class Parent
{
    public Parent(string name) => Console.WriteLine($"Parent ctor: {name}");
}

public class Child : Parent
{
    public Child(string name) : base(name.ToUpper())     // call the base constructor first
        => Console.WriteLine("Child ctor");
    public override string ToString() => "a Child";
}
```

```console
$ dotnet run ctors.cs
20 C
21.5 C
70 F
Parent ctor: X
Child ctor
a Child
```

If a class declares no constructor, the compiler adds a public parameterless one. Once you declare any constructor, that default disappears.

Initialization order for `new Child(...)`: the child's field initializers run first, then the base constructor (with the base's field initializers before it), then the child constructor body. This differs from Java, where field initializers run after the super constructor. One consequence: calling a virtual method from a base constructor sees the derived class's fields already initialized (by their initializers), but not set by its constructor body. Avoid virtual calls in constructors.

### Primary constructors (C# 12)

A *primary constructor* puts the parameters on the class declaration. The parameters are in scope in the **whole class body**. They are commonly used for dependency injection.

```csharp
// file: primaryctor.cs
var service = new GreetingService(new ConsoleWriter(), "Hello");
service.Greet("Ann");
service.Greet("Bob");

var p = new Point(3, 4);
Console.WriteLine($"{p.X},{p.Y} length {p.Length}");

public interface IWriter { void Write(string text); }
public class ConsoleWriter : IWriter { public void Write(string text) => Console.WriteLine(text); }

// Parameters used in methods are captured into hidden fields.
public class GreetingService(IWriter writer, string greeting)
{
    private int _count;
    public void Greet(string name) => writer.Write($"{greeting}, {name}! (#{++_count})");
}

// Parameters used only in initializers are not stored at all.
public class Point(double x, double y)
{
    public double X { get; } = x;
    public double Y { get; } = y;
    public double Length { get; } = Math.Sqrt(x * x + y * y);
}
```

```console
$ dotnet run primaryctor.cs
Hello, Ann! (#1)
Hello, Bob! (#2)
3,4 length 5
```

Important differences from records ([section 16](#16-records)):

- In a class or struct, primary constructor parameters are **not** properties. They are not public and you cannot read `service.writer`.
- They are **mutable** hidden fields, not `readonly`. If you want immutability, assign them to a `readonly` field: `private readonly IWriter _writer = writer;`.
- Any other constructor must call the primary one with `: this(...)`.
- A derived class can pass arguments to a base primary constructor: `class Derived(int x) : Base(x)`.

### Object identity, Equals and GetHashCode

Every object inherits `ToString`, `Equals`, `GetHashCode` and `GetType` from `object`. For classes, `Equals` and `==` compare **references** unless you override them. If you override `Equals`, you must override `GetHashCode` too, or dictionaries and hash sets break. In practice, use a **record** when you want value equality: the compiler writes all of this for you.

```csharp
// file: equality.cs
var a = new Money(10, "EUR");
var b = new Money(10, "EUR");
Console.WriteLine($"== {a == b}, Equals {a.Equals(b)}, ReferenceEquals {ReferenceEquals(a, b)}");
Console.WriteLine($"same hash: {a.GetHashCode() == b.GetHashCode()}");
var set = new HashSet<Money> { a, b };
Console.WriteLine($"set count: {set.Count}");

public sealed class Money(decimal amount, string currency) : IEquatable<Money>
{
    public decimal Amount { get; } = amount;
    public string Currency { get; } = currency;

    public bool Equals(Money? other) =>
        other is not null && Amount == other.Amount && Currency == other.Currency;
    public override bool Equals(object? obj) => Equals(obj as Money);
    public override int GetHashCode() => HashCode.Combine(Amount, Currency);
    public static bool operator ==(Money? left, Money? right) => Equals(left, right);
    public static bool operator !=(Money? left, Money? right) => !Equals(left, right);
}
```

```console
$ dotnet run equality.cs
== True, Equals True, ReferenceEquals False
same hash: True
set count: 1
```

`HashCode.Combine` (since .NET Core 2.1) is the right way to build hash codes; do not invent XOR formulas.

### Finalizers

A *finalizer* (`~ClassName()`) runs on a background thread at some unknown time after an object becomes unreachable, if ever. Do not use finalizers to release resources in ordinary code; use `IDisposable` and `using` ([section 26](#26-exceptions-and-resource-cleanup)). Only classes that directly own an unmanaged handle need one, and even then `SafeHandle` does the work for you ([guide 10](10-performance-and-low-level.md)).

---

## 11. Properties, indexers and the field keyword

A **property** looks like a field to callers but is implemented by `get` and `set` (or `init`) *accessors*. Properties are how C# exposes data; public fields are rare. Java's `getName()`/`setName()` pairs become one property `Name`.

### Kinds of properties

```csharp
// file: properties.cs
var p = new Product { Name = "Lamp", Price = 25m, Sku = "L-1" };
p.Stock = 5;   // deliberate mistake, see the output
Console.WriteLine($"{p.Name} {p.Price} {p.Sku} stock={p.Stock} available={p.IsAvailable} code={p.Code}");

try { p.Price = -1; }
catch (ArgumentOutOfRangeException e) { Console.WriteLine(e.ParamName + ": " + e.Message.Split('\n')[0]); }

// p.Sku = "X";   // error CS8852: init-only property can only be set in an object initializer

public class Product
{
    // Auto-implemented property: the compiler creates a hidden backing field
    public string Name { get; set; } = "";

    // init accessor (C# 9): settable only during object creation
    public string Sku { get; init; } = "";

    // Public get, private set
    public int Stock { get; private set; }
    public void Restock(int n) => Stock += n;

    // Computed (expression-bodied) read-only property: no storage
    public bool IsAvailable => Stock > 0;

    // Property with an explicit backing field and validation
    private decimal _price;
    public decimal Price
    {
        get => _price;
        set
        {
            ArgumentOutOfRangeException.ThrowIfNegative(value);  // 'value' is the incoming value
            _price = value;
        }
    }

    // Get-only auto-property, assigned in the constructor or initializer
    public string Code { get; } = Guid.Empty.ToString()[..4];
}
```

```console
$ dotnet run --no-cache properties.cs
<any>/properties.cs(3,1): error CS0272: The property or indexer 'Product.Stock' cannot be used in this context because the set accessor is inaccessible

The build failed. Fix the build errors and run again.
```

The program does not compile, and the error is the point: `private set` means only code inside `Product` can assign `Stock`. (`--no-cache` forces a fresh build so the error is shown even if an earlier build was cached.) Here is the fixed version, which calls `Restock` instead:

```csharp
// file: properties.cs
var p = new Product { Name = "Lamp", Price = 25m, Sku = "L-1" };
p.Restock(5);
Console.WriteLine($"{p.Name} {p.Price} {p.Sku} stock={p.Stock} available={p.IsAvailable} code={p.Code}");

try { p.Price = -1; }
catch (ArgumentOutOfRangeException e) { Console.WriteLine(e.ParamName + ": " + e.Message.Split('\n')[0]); }

public class Product
{
    public string Name { get; set; } = "";
    public string Sku { get; init; } = "";
    public int Stock { get; private set; }
    public void Restock(int n) => Stock += n;
    public bool IsAvailable => Stock > 0;

    private decimal _price;
    public decimal Price
    {
        get => _price;
        set
        {
            ArgumentOutOfRangeException.ThrowIfNegative(value);
            _price = value;
        }
    }

    public string Code { get; } = Guid.Empty.ToString()[..4];
}
```

```console
$ dotnet run properties.cs
Lamp 25 L-1 stock=5 available=True code=0000
value: value ('-1') must be a non-negative value. (Parameter 'value')
```

### The field keyword (C# 14)

Often you want an auto-property with a little logic in one accessor: trimming, validation, change notification, lazy initialization. Before C# 14 that forced you to declare a backing field by hand. Now the contextual keyword `field` refers to the compiler-generated backing field inside an accessor.

```csharp
// file: fieldkeyword.cs
var c = new Customer { Name = "  Ann Smith  ", Email = " ANN@Example.COM " };
Console.WriteLine($"[{c.Name}] [{c.Email}]");
c.Name = "Ann";                 // a different value: prints a message
c.Name = " Ann ";               // the same value after trimming: no message
Console.WriteLine(c.Tags.Count);
try { c.Name = null!; } catch (ArgumentNullException e) { Console.WriteLine(e.ParamName); }

public class Customer
{
    // Only the setter has a body; the getter stays automatic.
    public string Name
    {
        get;
        set
        {
            ArgumentNullException.ThrowIfNull(value);
            var trimmed = value.Trim();
            if (field == trimmed) return;
            field = trimmed;
            Console.WriteLine($"Name changed to {field}");
        }
    } = "";

    public string Email { get; set => field = value.Trim().ToLowerInvariant(); } = "";

    // Lazy initialization without a separate field
    public List<string> Tags => field ??= [];
}
```

```console
$ dotnet run fieldkeyword.cs
Name changed to Ann Smith
[Ann Smith] [ann@example.com]
Name changed to Ann
0
value
```

The initializer (`= ""`) assigns the backing field directly; it does not call the setter. If your class already has a member named `field`, the keyword hides it inside accessors; write `this.field` or `@field` to reach the member, or better, rename it.

### required members (C# 11)

`required` forces callers to set a property or field in the object initializer. It works well with `init` for immutable objects without long constructors.

```csharp
// file: required.cs
using System.Diagnostics.CodeAnalysis;

var ok = new Address { Street = "Via Roma 1", City = "Turin" };
Console.WriteLine($"{ok.Street}, {ok.City}, {ok.Country}");

var viaCtor = new Address("Main St 5", "Springfield");
Console.WriteLine($"{viaCtor.Street}, {viaCtor.City}");

// var bad = new Address { Street = "x" };   // error CS9035: Required member 'Address.City' must be set

public class Address
{
    public required string Street { get; init; }
    public required string City { get; init; }
    public string Country { get; init; } = "IT";

    public Address() { }

    [SetsRequiredMembers]            // tells the compiler this constructor sets them all
    public Address(string street, string city) => (Street, City) = (street, city);
}
```

```console
$ dotnet run required.cs
Via Roma 1, Turin, IT
Main St 5, Springfield
```

### Indexers

An *indexer* lets callers use `obj[key]` syntax. It is a property named `this` with parameters. You can overload indexers by parameter type.

```csharp
// file: indexers.cs
var row = new CsvRow("id,name,city", "7,Ann,Turin");
Console.WriteLine(row[1]);            // by position
Console.WriteLine(row["city"]);       // by column name
row["city"] = "Milan";
Console.WriteLine(row);

var m = new Matrix(2, 2);
m[0, 1] = 5;                          // multi-parameter indexer
Console.WriteLine(m[0, 1]);

public class CsvRow(string header, string line)
{
    private readonly string[] _names = header.Split(',');
    private readonly string[] _values = line.Split(',');

    public string this[int index] => _values[index];

    public string this[string column]
    {
        get => _values[Array.IndexOf(_names, column)];
        set => _values[Array.IndexOf(_names, column)] = value;
    }

    public override string ToString() => string.Join(',', _values);
}

public class Matrix(int rows, int cols)
{
    private readonly double[] _data = new double[rows * cols];
    public double this[int r, int c]
    {
        get => _data[r * cols + c];
        set => _data[r * cols + c] = value;
    }
}
```

```console
$ dotnet run indexers.cs
Ann
Turin
7,Ann,Milan
5
```

### Expression-bodied members

Any member whose body is a single expression can use `=>`: methods, read-only properties, individual accessors, constructors, finalizers, indexers and operators.

```csharp
public class Circle(double radius)
{
    public double Radius { get => radius; set => radius = value; }
    public double Area => Math.PI * radius * radius;
    public override string ToString() => $"Circle({radius})";
}
```

---

## 12. Static members, partial types and nested types

### Static members, static classes and static constructors

A `static` member belongs to the type, not to an instance. A `static class` cannot be instantiated and contains only static members; it is the home of helper functions and extension methods (`Math`, `File`, `Enumerable`). A *static constructor* runs once, before the type is first used, and is thread-safe.

```csharp
// file: statics.cs
Console.WriteLine("start");
Console.WriteLine(Config.Environment);       // triggers the static constructor
Console.WriteLine(Config.Environment);
Console.WriteLine(MathUtil.Clamp(15, 0, 10));
Console.WriteLine($"{Counter<int>.Next()} {Counter<int>.Next()} {Counter<string>.Next()}");

static class MathUtil
{
    public static int Clamp(int value, int min, int max) => Math.Min(Math.Max(value, min), max);
}

class Config
{
    public static readonly string Environment;
    static Config()
    {
        Console.WriteLine("static constructor runs once");
        Environment = "Production";
    }
}

// Each closed generic type has its own static fields
static class Counter<T>
{
    private static int _value;
    public static int Next() => ++_value;
}
```

```console
$ dotnet run statics.cs
start
static constructor runs once
Production
Production
10
1 2 1
```

`Counter<int>` and `Counter<string>` are different types with different static fields. Java has only one set of statics per generic class, because of type erasure.

### Partial types and partial members

`partial` splits a type (or a member) across several declarations, usually in different files. All parts are merged at compile time. The main use is **code generation**: a source generator or designer writes one part, you write the other.

| Partial member | Since | Rule |
|---|---|---|
| Partial method | C# 3 / extended in C# 9 | A declaration without a body plus one implementation. Without access modifiers and returning `void`, the implementation is optional (calls are removed if missing) |
| Partial property and indexer | C# 13 | One declaring part (`{ get; set; }`) plus one implementing part with bodies |
| Partial constructor | **C# 14** | One defining declaration plus one implementing declaration; only the implementing one may call `this(...)`/`base(...)` |
| Partial event | **C# 14** | Defining part is a field-like event; implementing part has `add` and `remove` accessors |

```csharp
// file: partials.cs
var m = new Model(5);
m.Name = "test";
m.Changed += () => Console.WriteLine("changed handler");
m.Raise();
Console.WriteLine(m.Name);

// --- "your" part (imagine a generator wrote the other half) ---
public partial class Model
{
    public partial Model(int id);                  // defining declaration (C# 14)
    public partial string Name { get; set; }       // C# 13
    public partial event Action Changed;           // C# 14
    partial void OnCreated();                      // optional partial method
}

// --- "generated" part ---
public partial class Model
{
    private Action? _changed;
    public int Id { get; }

    public partial Model(int id)
    {
        Id = id;
        OnCreated();
    }

    private string _name = "";
    public partial string Name
    {
        get => _name;
        set { Console.WriteLine($"setting Name on model {Id}"); _name = value; }
    }

    public partial event Action Changed
    {
        add { Console.WriteLine("handler added"); _changed += value; }
        remove { _changed -= value; }
    }

    public void Raise() => _changed?.Invoke();
    partial void OnCreated() => Console.WriteLine("OnCreated");
}
```

```console
$ dotnet run partials.cs
OnCreated
setting Name on model 5
handler added
changed handler
test
```

You will meet partial members mostly with source generators: `[GeneratedRegex]` on a partial method or property ([guide 02](02-base-class-library.md)), `[LoggerMessage]` ([guide 06](06-hosting-di-config-logging.md)), `[LibraryImport]` ([guide 10](10-performance-and-low-level.md)), and MVVM toolkits ([guide 11](11-ui-blazor-maui-desktop.md)).

### Nested types

A type declared inside another type is *nested*. It can access the outer type's private members (given an instance), and its own default accessibility is `private`. Unlike a Java inner class, a C# nested class has **no implicit reference** to an outer instance; it behaves like a Java `static` nested class.

```csharp
public class Order
{
    private readonly List<Line> _lines = [];
    public void Add(string sku, int qty) => _lines.Add(new Line(sku, qty));

    private sealed record Line(string Sku, int Quantity);   // implementation detail
}
```

---

## 13. Inheritance and polymorphism

A class can derive from **one** base class and inherits its members. Methods are **non-virtual by default** in C# (the opposite of Java): a derived class can only override a method that the base class marks `virtual` or `abstract`, and the override must say `override`.

| Keyword | Meaning |
|---|---|
| `virtual` | This method may be overridden |
| `override` | This method overrides a virtual/abstract base method |
| `abstract` | No implementation here; derived non-abstract classes must override. The class must be `abstract` too |
| `sealed` (on a class) | No class may derive from this one (like Java `final`) |
| `sealed override` | This override cannot be overridden further |
| `new` (on a member) | Hides a base member with the same name; no polymorphism |
| `base.M()` | Calls the base class implementation |

```csharp
// file: inheritance.cs
Shape[] shapes = [new Circle(1), new Rectangle(2, 3), new Square(2)];
foreach (var s in shapes)
    Console.WriteLine($"{s.Name,-14} area {s.Area(),6:F2}  {s.Describe()}");

public abstract class Shape
{
    public abstract double Area();                        // must be overridden
    public virtual string Name => GetType().Name;         // may be overridden
    public string Describe() => $"I am a {Name.ToLower()}"; // not virtual
}

public class Circle(double radius) : Shape
{
    public override double Area() => Math.PI * radius * radius;
}

public class Rectangle(double width, double height) : Shape
{
    public override double Area() => width * height;
    public override string Name => "Rect";
}

public sealed class Square(double side) : Rectangle(side, side)   // pass args to base primary ctor
{
    public override string Name => $"Square({base.Name})";       // call the base version
}
```

```console
$ dotnet run inheritance.cs
Circle         area   3.14  I am a circle
Rect           area   6.00  I am a rect
Square(Rect)   area   4.00  I am a square(rect)
```

### Hiding with new versus overriding

If a derived class declares a member with the same signature as a non-virtual base member, it *hides* it. Which method runs then depends on the **static type of the variable**, not on the object. The compiler warns (CS0108) unless you write `new` to show that hiding is intended. Hiding is almost always a design smell; it exists mainly so that a base library can add a member without breaking derived classes.

```csharp
// file: hiding.cs
Base b = new Derived();
Derived d = (Derived)b;
Console.WriteLine($"{b.Virtual()} / {d.Virtual()}");   // override: same result
Console.WriteLine($"{b.Hidden()} / {d.Hidden()}");     // new: depends on variable type

class Base
{
    public virtual string Virtual() => "Base.Virtual";
    public string Hidden() => "Base.Hidden";
}

class Derived : Base
{
    public override string Virtual() => "Derived.Virtual";
    public new string Hidden() => "Derived.Hidden";
}
```

```console
$ dotnet run hiding.cs
Derived.Virtual / Derived.Virtual
Base.Hidden / Derived.Hidden
```

### Upcasts, downcasts and covariant returns

Converting a derived reference to a base type (*upcast*) is implicit. Converting back (*downcast*) needs a cast or a type pattern. Since C# 9 an override may return a **more derived** type than the base method (*covariant return types*), which removes casts in clone-like methods.

```csharp
// file: covariant.cs
Animal a = new Dog();              // upcast: implicit
if (a is Dog dog) Console.WriteLine($"downcast ok: {dog.Bark()}");

Dog puppy = new Dog().Clone();     // no cast needed: Dog.Clone returns Dog
Console.WriteLine(puppy.Bark());

class Animal { public virtual Animal Clone() => new Animal(); }
class Dog : Animal
{
    public override Dog Clone() => new Dog();   // covariant return (C# 9)
    public string Bark() => "Woof";
}
```

```console
$ dotnet run covariant.cs
downcast ok: Woof
Woof
```

### Design notes

- Mark classes `sealed` unless you design them for inheritance. Sealed classes are easier to evolve, and the JIT can call their methods directly (devirtualization).
- Prefer composition and interfaces over deep hierarchies.
- To restrict *who* can derive from a base class, C# 15 adds `closed` classes ([section 22](#22-closed-hierarchies-and-union-types-c-15)), the counterpart of Java's `sealed` classes.

---

## 14. Interfaces

An *interface* is a contract: a set of members that implementing types must provide. A class can implement many interfaces; structs can implement interfaces too. Interface names start with `I` by convention.

### Implementing interfaces, explicit implementation

```csharp
// file: interfaces.cs
var doc = new Document("Report");
doc.Print();
doc.Save();

ISaveable saveable = doc;
saveable.Save();

// Explicit implementation: only reachable through the interface type
var file = new TextFile();
// file.Close();          // error: not a public member of TextFile
((IFile)file).Close();
((INetworkResource)file).Close();

public interface IPrintable { void Print(); }
public interface ISaveable  { void Save(); }

public class Document(string title) : IPrintable, ISaveable
{
    public void Print() => Console.WriteLine($"Printing {title}");
    public void Save() => Console.WriteLine($"Saving {title}");
}

public interface IFile { void Close(); }
public interface INetworkResource { void Close(); }

public class TextFile : IFile, INetworkResource
{
    void IFile.Close() => Console.WriteLine("closing the file handle");
    void INetworkResource.Close() => Console.WriteLine("closing the network stream");
}
```

```console
$ dotnet run interfaces.cs
Printing Report
Saving Report
Saving Report
closing the file handle
closing the network stream
```

Explicit implementation solves name clashes between interfaces, and hides members that make sense only through the interface (for example `IEnumerable.GetEnumerator()` next to the generic version).

### Default interface members (C# 8)

An interface can provide a default implementation. Implementing classes inherit it but can replace it. The main use is evolving a published interface without breaking existing implementations. A default member is reachable only through the interface type, not through the class.

```csharp
// file: defaultmembers.cs
ILogger logger = new ConsoleLogger();
logger.Log("hello");
logger.LogError("disk full");          // default implementation

var quiet = new QuietLogger();
((ILogger)quiet).LogError("ignored?"); // overridden

public interface ILogger
{
    void Log(string message);
    void LogError(string message) => Log($"ERROR: {message}");   // default member
}

public class ConsoleLogger : ILogger
{
    public void Log(string message) => Console.WriteLine(message);
}

public class QuietLogger : ILogger
{
    public void Log(string message) { }
    public void LogError(string message) => Console.WriteLine($"(quiet) {message}");
}
```

```console
$ dotnet run defaultmembers.cs
hello
ERROR: disk full
(quiet) ignored?
```

### Static abstract and static virtual members (C# 11)

An interface can require implementing types to provide **static** members, including operators. This makes *generic math* possible: a generic method can call `T.Zero` or `a + b` when `T` is constrained to such an interface. The BCL's numeric types implement interfaces like `INumber<T>` ([guide 02](02-base-class-library.md)).

```csharp
// file: staticabstract.cs
using System.Numerics;

Console.WriteLine(Sum([1, 2, 3]));             // int
Console.WriteLine(Sum([1.5, 2.5]));            // double
Console.WriteLine(Sum<decimal>([0.1m, 0.2m])); // decimal

Console.WriteLine(Parse<Celsius>("21.5"));
Console.WriteLine(Celsius.Unit);

// Works for any type that has a zero and a + operator
static T Sum<T>(IEnumerable<T> values) where T : INumber<T>
{
    T total = T.Zero;
    foreach (var v in values) total += v;
    return total;
}

static T Parse<T>(string text) where T : IParsableValue<T> => T.Create(double.Parse(text));

public interface IParsableValue<TSelf> where TSelf : IParsableValue<TSelf>
{
    static abstract TSelf Create(double value);     // implementers must provide it
    static virtual string Unit => "?";              // implementers may override it
}

public record Celsius(double Value) : IParsableValue<Celsius>
{
    public static Celsius Create(double value) => new(value);
    public static string Unit => "°C";
}
```

```console
$ dotnet run staticabstract.cs
6
4
0.3
Celsius { Value = 21.5 }
°C
```

The pattern `interface IFoo<TSelf> where TSelf : IFoo<TSelf>` ("curiously recurring template pattern") lets the interface talk about the implementing type. `static abstract` members can only be called through a type parameter (`T.Create`), not through the interface itself.

Interfaces can also contain ordinary **non-virtual static members** (helpers, constants, factory methods) called as `IMeasurement.ToMeters(250)`. C# 15 allows these even when the target runtime does not support default interface members (for example .NET Framework), which matters only for libraries that target old runtimes.

### Common BCL interfaces

| Interface | Implement it to... |
|---|---|
| `IEquatable<T>` | Provide typed, boxing-free equality |
| `IComparable<T>` | Define a natural sort order (`CompareTo`) |
| `IComparer<T>`, `IEqualityComparer<T>` | Provide an external ordering or equality |
| `IEnumerable<T>` | Be usable in `foreach` and LINQ |
| `IDisposable`, `IAsyncDisposable` | Release resources with `using` |
| `IFormattable`, `ISpanFormattable` | Support format strings like `{x:N2}` |
| `IParsable<T>`, `ISpanParsable<T>` | Support generic parsing (`T.Parse`) |
| `ICloneable` | Avoid: unclear whether the copy is deep or shallow |

---

## 15. Structs

A `struct` is a user-defined **value type**. Use one for small, immutable values that behave like numbers: coordinates, money amounts, identifiers, ranges. Copies are cheap when the struct is small (a rule of thumb: 16 bytes or less), and an array of structs stores the values inline with no per-element object, which saves memory and helps the CPU cache.

```csharp
// file: structs.cs
var a = new Vector2(1, 2);
var b = a with { Y = 5 };                 // with works on structs (C# 10)
Console.WriteLine($"{a} {b} {a + b} length {b.Length:F2}");

Vector2 zero = default;                   // all fields zero; no constructor runs
Console.WriteLine(zero);

var points = new Vector2[3];              // three zero vectors, no allocations per element
Console.WriteLine(points[2]);

public readonly struct Vector2(double x, double y)
{
    public double X { get; init; } = x;
    public double Y { get; init; } = y;
    public double Length => Math.Sqrt(X * X + Y * Y);

    public static Vector2 operator +(Vector2 l, Vector2 r) => new(l.X + r.X, l.Y + r.Y);
    public override string ToString() => $"({X}, {Y})";
}
```

```console
$ dotnet run structs.cs
(1, 2) (1, 5) (2, 7) length 5.10
(0, 0)
(0, 0)
```

### Rules and pitfalls

- A struct cannot inherit from another struct or class (it implicitly derives from `System.ValueType`), but it can implement interfaces. Converting a struct to an interface **boxes** it.
- `default(T)` and array elements bypass constructors, so a struct must be valid when all fields are zero. Since C# 10 a struct may declare a parameterless constructor, but `default` still does not call it.
- Since C# 11 the compiler zero-initializes fields that a struct constructor does not assign (*auto-default structs*), so you no longer need to assign every field.
- **Mutable structs are a trap.** A copy is made whenever you read a struct from a property, a `readonly` field, or a `foreach` variable, so a mutating method changes the copy:

```csharp
// file: mutablestruct.cs
var holder = new Holder();
holder.Counter.Increment();                 // increments a COPY returned by the property
Console.WriteLine(holder.Counter.Value);    // 0

var list = new List<MutableCounter> { new() };
// list[0].Value = 5;                       // error CS1612: cannot modify the return value (it is a copy)
var c = list[0]; c.Increment(); list[0] = c; // read, modify, write back
Console.WriteLine(list[0].Value);           // 1

struct MutableCounter
{
    public int Value;
    public void Increment() => Value++;
}

class Holder { public MutableCounter Counter { get; } = new(); }
```

```console
$ dotnet run mutablestruct.cs
0
1
```

Make structs `readonly` (all fields read-only, enforced by the compiler). Then copies cannot surprise you, and the compiler avoids *defensive copies* when you call members on `in` parameters or `readonly` fields. If a whole struct cannot be readonly, mark individual non-mutating members `readonly` (C# 8).

### ref struct

A `ref struct` (C# 7.2) is a value type that can live **only on the stack**: it can never be boxed, stored in a class field or an array, or captured by a lambda. Before C# 13 it also could not be used in `async` methods, iterators or as a generic type argument. In exchange it may contain `ref` fields (C# 11) and references into stack memory. `Span<T>` and `ReadOnlySpan<T>` are ref structs.

```csharp
// file: refstruct.cs
Span<int> buffer = stackalloc int[4];   // memory on the stack, no GC allocation
var writer = new SpanWriter(buffer);
writer.Write(10);
writer.Write(20);
Console.WriteLine($"{writer.Count} written: {string.Join(",", buffer[..writer.Count].ToArray())}");

ref struct SpanWriter(Span<int> target)
{
    private Span<int> _target = target;
    public int Count { get; private set; }
    public void Write(int value) => _target[Count++] = value;
}
```

```console
$ dotnet run refstruct.cs
2 written: 10,20
```

Since C# 13, ref structs can implement interfaces (but cannot be converted to them, because that would box them) and can be used as type arguments when the generic declares `allows ref struct` ([section 19](#19-generics)). Ref structs and `Span<T>` are covered in depth in [guide 10](10-performance-and-low-level.md).

### record struct

A `record struct` (C# 10) is a struct with compiler-generated value equality, `ToString`, deconstruction and `with`. `readonly record struct` makes the positional properties `init`-only; a plain `record struct` has mutable `{ get; set; }` positional properties. See the next section.

---

## 16. Records

A **record** (C# 9) is a type designed for data. From a short declaration the compiler generates:

- properties from the positional parameters (`init`-only for `record` and `readonly record struct`),
- a constructor and a `Deconstruct` method,
- **value equality**: `Equals`, `GetHashCode`, `==` and `!=` compare all fields,
- a readable `ToString()`,
- support for `with` expressions (non-destructive mutation).

`record` (or `record class`) is a reference type; `record struct` is a value type.

```csharp
// file: records.cs
var a = new Person("Ann", "Smith", 30);
var b = new Person("Ann", "Smith", 30);
Console.WriteLine(a);                                      // generated ToString
Console.WriteLine($"a == b: {a == b}, same object: {ReferenceEquals(a, b)}");

var older = a with { Age = 31 };                           // copy with changes
Console.WriteLine(older);

var (first, last, age) = a;                                // Deconstruct
Console.WriteLine($"{first} {last} {age}");

// a.Age = 40;    // error CS8852: init-only property

var set = new HashSet<Person> { a, b, older };
Console.WriteLine($"distinct people: {set.Count}");

public record Person(string FirstName, string LastName, int Age);
```

```console
$ dotnet run records.cs
Person { FirstName = Ann, LastName = Smith, Age = 30 }
a == b: True, same object: False
Person { FirstName = Ann, LastName = Smith, Age = 31 }
Ann Smith 30
distinct people: 2
```

### Customizing records

A record body can add members, validation, and override generated ones. You can redeclare a positional property to change it (for example to add validation or make it mutable).

```csharp
// file: records2.cs
var p = new Product("  lamp ", 25m);
Console.WriteLine(p);
Console.WriteLine(p.DisplayName);

try { var bad = new Product("x", -1m); }
catch (ArgumentOutOfRangeException e) { Console.WriteLine(e.ParamName); }

var t1 = new Tagged("a", ["x", "y"]);
var t2 = new Tagged("a", ["x", "y"]);
Console.WriteLine($"lists compared by reference: {t1 == t2}");

public record Product(string Name, decimal Price)
{
    // Redeclare to normalize the value
    public string Name { get; init; } = Name.Trim();

    // Validation: runs as part of the generated constructor
    public decimal Price { get; init; } = Price >= 0 ? Price : throw new ArgumentOutOfRangeException(nameof(Price));

    // Extra members
    public string DisplayName => $"{char.ToUpper(Name[0])}{Name[1..]} ({Price:0.00})";

    // Custom ToString (sealed so derived records keep it)
    public sealed override string ToString() => $"Product {Name}";
}

public record Tagged(string Name, List<string> Tags);
```

```console
$ dotnet run records2.cs
Product lamp
Lamp (25.00)
Price
lists compared by reference: False
```

The last line shows the most common record surprise: equality compares each field with its own `Equals`, and `List<T>` compares by reference. Two records with equal-looking lists are not equal. Use an immutable collection with value semantics of your own, or override `Equals`.

Also note: validation in a property initializer runs in the constructor, but a `with` expression copies fields **without** running the constructor, so `p with { Price = -5 }` would bypass it. If validation must always hold, put it in an `init` accessor using `field` (C# 14): `public decimal Price { get; init => field = value >= 0 ? value : throw ...; }`.

### Record inheritance and record structs

```csharp
// file: records3.cs
Event e1 = new OrderPlaced(1, 99.5m);
Event e2 = new OrderPlaced(1, 99.5m);
Event e3 = new OrderCancelled(1, "customer request");
Console.WriteLine(e1);
Console.WriteLine($"{e1 == e2} {e1 == e3}");

var p = new Point(1, 2);
p.X = 10;                                    // record struct properties are mutable
Console.WriteLine(p);
var q = new ImmutablePoint(1, 2);
Console.WriteLine(q with { Y = 9 });

public abstract record Event(int OrderId);
public record OrderPlaced(int OrderId, decimal Total) : Event(OrderId);
public record OrderCancelled(int OrderId, string Reason) : Event(OrderId);

public record struct Point(int X, int Y);
public readonly record struct ImmutablePoint(int X, int Y);
```

```console
$ dotnet run records3.cs
OrderPlaced { OrderId = 1, Total = 99.5 }
True False
Point { X = 10, Y = 2 }
ImmutablePoint { X = 1, Y = 9 }
```

Equality between records also checks the runtime type (via a generated `EqualityContract` property), so an `OrderPlaced` is never equal to a different record type with the same values.

### Class, struct or record?

| Choose | When |
|---|---|
| `class` | Entities with identity and behavior; mutable state; services; anything large |
| `record` (class) | Immutable data with value equality: DTOs, messages, events, value objects |
| `readonly record struct` | Small immutable values used in bulk (IDs, coordinates), when allocation matters |
| `struct` | Small values with custom behavior and no need for generated members |
| `ref struct` | Stack-only helpers that wrap spans |
| `union` (C# 15) | A value that is exactly one of several existing types ([section 22](#22-closed-hierarchies-and-union-types-c-15)) |

Java comparison: a C# positional `record` is close to a Java `record`, but C# records can inherit from other records, can be mutable if you declare them so, and support `with`.

---

## 17. Enums and flags

An `enum` is a value type with named integer constants. Unlike Java enums, C# enums are **just numbers**: they cannot have fields or methods (use extension members, [section 24](#24-extension-methods-and-extension-members)), and any integer value can be cast to an enum type, even one that has no name.

```csharp
// file: enums.cs
var status = OrderStatus.Paid;
Console.WriteLine($"{status} = {(int)status}");
Console.WriteLine(Enum.Parse<OrderStatus>("Shipped"));
Console.WriteLine(Enum.TryParse<OrderStatus>("shipped", ignoreCase: true, out var s) ? s : "invalid");
Console.WriteLine(string.Join(", ", Enum.GetNames<OrderStatus>()));
Console.WriteLine(string.Join(", ", Enum.GetValues<OrderStatus>().Select(v => (int)v)));

var weird = (OrderStatus)42;                // compiles and runs!
Console.WriteLine($"{weird}, defined: {Enum.IsDefined(weird)}");
Console.WriteLine(default(OrderStatus));     // the 0 value

Console.WriteLine(status.IsFinal());
Console.WriteLine(Priority.High > Priority.Low);

public enum OrderStatus { New, Paid, Shipped, Cancelled }   // 0, 1, 2, 3

public enum Priority : byte { Low = 1, Normal = 5, High = 10 } // explicit values and underlying type

public static class OrderStatusExtensions
{
    public static bool IsFinal(this OrderStatus s) => s is OrderStatus.Shipped or OrderStatus.Cancelled;
}
```

```console
$ dotnet run enums.cs
Paid = 1
Shipped
Shipped
New, Paid, Shipped, Cancelled
0, 1, 2, 3
42, defined: False
New
False
True
```

Always validate enums that come from outside (`Enum.IsDefined`, or a `switch` with a default arm that throws), because `default(OrderStatus)` and any cast integer are valid values. Give the zero value a meaningful name (`None`, `Unknown`, or the natural initial state).

### Flags

With `[Flags]`, each value is a bit, and you combine them with `|`. `ToString` then prints the combination.

```csharp
// file: flags.cs
var perms = Permissions.Read | Permissions.Write;
Console.WriteLine(perms);
Console.WriteLine($"has Write: {perms.HasFlag(Permissions.Write)}, has Delete: {(perms & Permissions.Delete) != 0}");
perms |= Permissions.Delete;     // add
perms &= ~Permissions.Write;     // remove
Console.WriteLine($"{perms} = {(int)perms}");
Console.WriteLine(Permissions.All);
Console.WriteLine(Enum.Parse<Permissions>("Read, Delete"));

[Flags]
public enum Permissions
{
    None   = 0,
    Read   = 1 << 0,
    Write  = 1 << 1,
    Delete = 1 << 2,
    All    = Read | Write | Delete,
}
```

```console
$ dotnet run flags.cs
Read, Write
has Write: True, has Delete: False
Read, Delete = 5
All
Read, Delete
```

---

## 18. Tuples and deconstruction

A **value tuple** (C# 7) groups several values without declaring a type. Elements can have names; the type is `System.ValueTuple<...>`, a mutable struct. Tuples are ideal for returning several values from a private or local method; for public APIs a named record is clearer.

```csharp
// file: tuples.cs
var (min, max) = MinMax([5, 3, 9, 1]);
Console.WriteLine($"min {min}, max {max}");

(string Name, int Age) person = ("Ann", 30);
Console.WriteLine($"{person.Name} is {person.Age}; Item1 also works: {person.Item1}");

var inferred = (person.Name, Length: person.Name.Length);   // names inferred from expressions (C# 7.1)
Console.WriteLine(inferred);

// Tuple equality compares element by element (C# 7.3)
Console.WriteLine((1, "a") == (1, "a"));

// Swap without a temporary variable
int a = 1, b = 2;
(a, b) = (b, a);
Console.WriteLine($"a={a}, b={b}");

// Discards ignore parts you do not need
var (_, upper) = MinMax([7, 8]);
Console.WriteLine(upper);

// Tuples as dictionary keys: structural equality and hashing for free
var grid = new Dictionary<(int Row, int Col), string> { [(0, 1)] = "x" };
Console.WriteLine(grid[(0, 1)]);

static (int Min, int Max) MinMax(int[] values) => (values.Min(), values.Max());
```

```console
$ dotnet run tuples.cs
min 1, max 9
Ann is 30; Item1 also works: Ann
(Ann, 3)
True
a=2, b=1
8
x
```

Element names exist only at compile time: `(int X, int Y)` and `(int A, int B)` are the same type at run time.

### Deconstruction of your own types

Any type with a `Deconstruct` method (instance or extension) can be deconstructed. Records generate one. `KeyValuePair` has one too, which is why `foreach (var (key, value) in dict)` works.

```csharp
// file: deconstruct.cs
var range = new DateRange(new DateOnly(2026, 12, 1), new DateOnly(2026, 12, 24));
var (from, to) = range;
Console.WriteLine($"{from:yyyy-MM-dd} .. {to:yyyy-MM-dd}");

var (year, month, day) = to;                     // extension Deconstruct below
Console.WriteLine($"{day}/{month}/{year}");

int x; string label;
(x, label) = (1, "one");                         // assign to existing variables
var (y, label2) = (2, "two");                    // declare new variables
Console.WriteLine($"{x} {label} {y} {label2}");

public class DateRange(DateOnly start, DateOnly end)
{
    public void Deconstruct(out DateOnly start2, out DateOnly end2) => (start2, end2) = (start, end);
}

public static class DateOnlyExtensions
{
    public static void Deconstruct(this DateOnly d, out int year, out int month, out int day)
        => (year, month, day) = (d.Year, d.Month, d.Day);
}
```

```console
$ dotnet run deconstruct.cs
2026-12-01 .. 2026-12-24
24/12/2026
1 one 2 two
```

The old `System.Tuple<T1, T2>` class (with `Item1`, `Item2` only, immutable, a reference type) still exists from .NET 4; prefer value tuples.

---

## 19. Generics

*Generics* let you write a type or method once and use it with many types, with full type safety and no boxing. Unlike Java, .NET generics are **reified**: the runtime knows the type arguments. `typeof(T)`, `new T()`, `T[]` and `default(T)` all work, and `List<int>` really stores `int`s. Each value-type instantiation gets its own specialized machine code; reference-type instantiations share code.

```csharp
// file: generics.cs
var box = new Box<int>(42);
Console.WriteLine(box);
var strings = new Box<string>("hi");
Console.WriteLine(strings.Map(s => s.Length));

Console.WriteLine(Max(3, 7));                 // T inferred as int
Console.WriteLine(Max("apple", "banana"));    // T inferred as string
Console.WriteLine(Describe<double>());
Console.WriteLine(Describe<List<string>>());

var pair = Pair.Of(1, "one");                 // generic factory infers both types
Console.WriteLine(pair);

static T Max<T>(T a, T b) where T : IComparable<T> => a.CompareTo(b) >= 0 ? a : b;
static string Describe<T>() => $"{typeof(T)} default={default(T)?.ToString() ?? "null"}";

public class Box<T>(T value)
{
    public T Value { get; } = value;
    public Box<TResult> Map<TResult>(Func<T, TResult> f) => new(f(Value));   // generic method in generic class
    public override string ToString() => $"Box<{typeof(T).Name}>({Value})";
}

public static class Pair
{
    public static (T1, T2) Of<T1, T2>(T1 a, T2 b) => (a, b);
}
```

```console
$ dotnet run generics.cs
Box<Int32>(42)
Box<Int32>(2)
7
banana
System.Double default=0
System.Collections.Generic.List`1[System.String] default=null
(1, one)
```

### Constraints

A `where` clause restricts the type arguments, and in return lets you use the constrained members.

| Constraint | Meaning |
|---|---|
| `where T : struct` | Non-nullable value type |
| `where T : class` | Reference type (non-nullable in a nullable context); `class?` allows nullable |
| `where T : notnull` | Any non-nullable type (value or reference) |
| `where T : unmanaged` | Value type with no references inside (can use pointers, `sizeof`) |
| `where T : new()` | Has a public parameterless constructor (must be last) |
| `where T : SomeBase` | Derives from `SomeBase` |
| `where T : ISomething` | Implements an interface (several allowed) |
| `where T : U` | Derives from another type parameter |
| `where T : default` | Used only in overrides to resolve `T?` ambiguity |
| `where T : allows ref struct` | **Anti-constraint** (C# 13): `T` may also be a ref struct such as `Span<int>` |
| `where T : Enum`, `Delegate` | Enum or delegate types (C# 7.3) |

```csharp
// file: constraints.cs
Console.WriteLine(Create<List<int>>().Count);
Console.WriteLine(SizeOf<long>() + SizeOf<Guid>());
Console.WriteLine(FirstOrNull<int>([]) is null);
Console.WriteLine(string.Join(",", AllValues<DayOfWeek>().Take(3)));
Console.WriteLine(Measure("text".AsSpan()));                    // a ref struct as T
Console.WriteLine(new Repository<Customer>().Describe());

static T Create<T>() where T : new() => new T();
static unsafe int SizeOf<T>() where T : unmanaged => sizeof(T);
static T? FirstOrNull<T>(IEnumerable<T> items) where T : struct
{
    foreach (var item in items) return item;
    return null;                                     // T? is Nullable<T> here
}
static IEnumerable<T> AllValues<T>() where T : struct, Enum => Enum.GetValues<T>();

// allows ref struct: T can be a Span; the compiler then forbids boxing T, storing it in fields, ...
static int Measure<T>(T value) where T : IHasLength, allows ref struct => 0;

public interface IHasLength { }
public interface IEntity { int Id { get; } }
public class Customer : IEntity { public int Id => 1; }
public class Repository<T> where T : class, IEntity, new()
{
    public string Describe() => $"repository of {typeof(T).Name}, sample id {new T().Id}";
}
```

```console
$ dotnet run --no-cache constraints.cs
<any>/constraints.cs(6,19): error CS0315: The type 'System.ReadOnlySpan<char>' cannot be used as type parameter 'T' in the generic type or method 'Measure<T>(T)'. There is no boxing conversion from 'System.ReadOnlySpan<char>' to 'IHasLength'.
<any>/constraints.cs(10,19): error CS0227: Unsafe code may only appear if compiling with /unsafe

The build failed. Fix the build errors and run again.
```

The compiler rejects `Measure("text".AsSpan())` because `ReadOnlySpan<char>` does not implement `IHasLength` (a span cannot be boxed to an interface), and `SizeOf` uses `sizeof(T)`, which needs unsafe code to be allowed. Both errors are worth knowing. The BCL uses `allows ref struct` on many generic APIs since .NET 9 (for example `Func<T, TResult>` and `IEquatable<T>`), so they also accept spans. Here is the corrected program:

```csharp
// file: constraints.cs
#:property AllowUnsafeBlocks=true
Console.WriteLine(Create<List<int>>().Count);
Console.WriteLine(SizeOf<long>() + SizeOf<Guid>());
Console.WriteLine(FirstOrNull<int>([]) is null);
Console.WriteLine(string.Join(",", AllValues<DayOfWeek>().Take(3)));
Console.WriteLine(Show(42));
Console.WriteLine(Show("text".AsSpan()));                    // a ref struct as T
Console.WriteLine(new Repository<Customer>().Describe());

static T Create<T>() where T : new() => new T();
static unsafe int SizeOf<T>() where T : unmanaged => sizeof(T);
static T? FirstOrNull<T>(IEnumerable<T> items) where T : struct
{
    foreach (var item in items) return item;
    return null;                                     // T? is Nullable<T> here
}
static IEnumerable<T> AllValues<T>() where T : struct, Enum => Enum.GetValues<T>();

// allows ref struct: T may be a Span. Inside, T cannot be boxed or stored in a field.
static string Show<T>(T value) where T : allows ref struct => typeof(T).Name;

public interface IEntity { int Id { get; } }
public class Customer : IEntity { public int Id => 1; }
public class Repository<T> where T : class, IEntity, new()
{
    public string Describe() => $"repository of {typeof(T).Name}, sample id {new T().Id}";
}
```

```console
$ dotnet run constraints.cs
0
24
True
Sunday,Monday,Tuesday
Int32
ReadOnlySpan`1
repository of Customer, sample id 1
```

The `#:property AllowUnsafeBlocks=true` directive at the top of a file-based app sets an MSBuild property, like `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` in a project file.

### Variance: in and out

*Variance* says whether `I<Derived>` can be used where `I<Base>` is expected. It applies only to **interfaces and delegates**, and only to reference types:

- `out T` (*covariant*): `T` appears only in output positions. `IEnumerable<string>` converts to `IEnumerable<object>`.
- `in T` (*contravariant*): `T` appears only in input positions. `Action<object>` converts to `Action<string>`, `IComparer<object>` to `IComparer<string>`.
- No modifier (*invariant*): `List<string>` never converts to `List<object>`, because you could then add an `int` to a list of strings.

```csharp
// file: variance.cs
IEnumerable<string> names = ["Ann", "Bob"];
IEnumerable<object> objects = names;           // covariance (out T)
Console.WriteLine(string.Join(",", objects));

Action<object> printAnything = o => Console.WriteLine($"printing {o}");
Action<string> printString = printAnything;    // contravariance (in T)
printString("hello");

Func<string> makeString = () => "made";
Func<object> makeObject = makeString;          // Func<out TResult>
Console.WriteLine(makeObject());

IProducer<Dog> dogs = new DogShelter();
IProducer<Animal> animals = dogs;              // our own covariant interface
Console.WriteLine(animals.Produce().GetType().Name);

// List<object> list = new List<string>();     // error: List<T> is invariant
// IEnumerable<object> ints = new List<int>(); // error: variance does not apply to value types

interface IProducer<out T> { T Produce(); }
class Animal;
class Dog : Animal;
class DogShelter : IProducer<Dog> { public Dog Produce() => new(); }
```

```console
$ dotnet run variance.cs
Ann,Bob
printing hello
made
Dog
```

Java uses *use-site* variance with wildcards (`List<? extends Animal>`); C# uses *declaration-site* variance (`out T` on the interface). `class Animal;` with a semicolon is a type with an empty body (C# 12).

### Generic type inference and default

The compiler infers method type arguments from the arguments, never from the return type. When inference fails, specify them: `Parse<int>("1")`. `default(T)` (or just `default`) gives the default value of any `T`. `T?` on an unconstrained `T` means "may be null if `T` is a reference type"; for value types it does **not** become `Nullable<T>` (see the next section).

---

## 20. Nullable value types and nullable reference types

C# has two related but different features with the same `?` syntax.

### Nullable value types: `int?`

A value type cannot be `null`. `T?` for a value type `T` is shorthand for `Nullable<T>`, a struct with `HasValue` and `Value`. Operators are *lifted*: `null + 1` is `null`, and comparisons with `null` are `false`.

```csharp
// file: nullablevalue.cs
int? maybe = null;
Console.WriteLine($"HasValue {maybe.HasValue}, GetValueOrDefault {maybe.GetValueOrDefault()}, ?? {maybe ?? -1}");
maybe = 5;
Console.WriteLine($"Value {maybe.Value}, plus one {maybe + 1}");

int? nothing = null;
Console.WriteLine($"null + 1 is null: {nothing + 1 is null}");
Console.WriteLine($"null < 5: {nothing < 5}, null >= 5: {nothing >= 5}");   // both false!

bool? unknown = null;
Console.WriteLine($"null & false = {unknown & false}, null | true = {unknown | true}");  // three-valued logic

if (maybe is int value) Console.WriteLine($"pattern: {value}");
try { int boom = nothing!.Value; }
catch (InvalidOperationException e) { Console.WriteLine(e.Message); }
```

```console
$ dotnet run nullablevalue.cs
HasValue False, GetValueOrDefault 0, ?? -1
Value 5, plus one 6
null + 1 is null: True
null < 5: False, null >= 5: False
null & false = False, null | true = True
pattern: 5
Cannot read the Value property of a Nullable object that has no value. Check HasValue before reading Value.
```

### Nullable reference types (NRT)

Reference types have always been able to hold `null`, and `NullReferenceException` is the most common .NET bug. C# 8 added **nullable reference types**: an opt-in, compile-time-only analysis.

- With `<Nullable>enable</Nullable>` (default in new projects and file-based apps), `string` means "never null" and `string?` means "may be null".
- The compiler tracks the *null state* of every variable through the code (flow analysis) and warns when you dereference a maybe-null value or assign null to a non-nullable one.
- Nothing changes at run time: `string?` and `string` are the same type. Warnings are just warnings unless you make them errors (`<WarningsAsErrors>nullable</WarningsAsErrors>`, recommended).

```csharp
// file: nrt.cs
string name = "Ann";
string? nickname = FindNickname(name);

Console.WriteLine(nickname.Length);          // CS8602: possible null dereference
if (nickname is not null)
    Console.WriteLine(nickname.Length);      // fine: the compiler knows it is not null here

string notNull = nickname;                   // CS8600: converting null to non-nullable
string sure = nickname ?? "none";            // fine
string trustMe = nickname!;                  // ! silences the warning (you take the risk)
name = null;                                 // CS8600

static string? FindNickname(string name) => name == "Ann" ? null : "Bobby";
```

```console
$ dotnet run --no-cache nrt.cs
<any>/nrt.cs(5,19): warning CS8602: Dereference of a possibly null reference.
<any>/nrt.cs(9,18): warning CS8600: Converting null literal or possible null value to non-nullable type.
<any>/nrt.cs(12,8): warning CS8600: Converting null literal or possible null value to non-nullable type.
Unhandled exception. System.NullReferenceException: Object reference not set to an instance of an object.
   at Program.<Main>$(String[] args) in <any>/nrt.cs:line 5
```

The warnings are printed and the program still runs, then crashes with exactly the exception the first warning predicted. That is the value of the feature: the bug was visible at compile time.

### Flow analysis in practice

```csharp
// file: nrtflow.cs
Console.WriteLine(Describe(null));
Console.WriteLine(Describe(new Customer("Ann", null)));
Console.WriteLine(Describe(new Customer("Bob", new Address("Turin"))));

static string Describe(Customer? customer)
{
    if (customer is null) return "no customer";          // after this, customer is not null
    if (customer.Address?.City is { Length: > 0 } city)   // property pattern also proves non-null
        return $"{customer.Name} from {city}";
    ArgumentException.ThrowIfNullOrEmpty(customer.Name);  // helpers are annotated too
    return $"{customer.Name}, address unknown";
}

public record Customer(string Name, Address? Address);
public record Address(string? City);
```

```console
$ dotnet run nrtflow.cs
no customer
Ann, address unknown
Bob from Turin
```

### Nullable attributes

Flow analysis stops at method boundaries; attributes from `System.Diagnostics.CodeAnalysis` describe a method's null behavior so that callers get precise analysis.

| Attribute | Meaning | Example |
|---|---|---|
| `[NotNullWhen(true)]` | Out/param is not null when the method returns `true` | `bool TryGet(string key, [NotNullWhen(true)] out User? user)` |
| `[MaybeNullWhen(false)]` | Out param may be null when the method returns `false` | Generic `TryGetValue(out T value)` |
| `[NotNull]` | Param is not null after the call (the method throws otherwise) | `ThrowIfNull([NotNull] object? arg)` |
| `[MaybeNull]` | Return may be null even though `T` is not nullable | `T? FirstOrDefault()` (older style) |
| `[AllowNull]` | Setter/param accepts null even though the type is non-nullable | Property that turns null into a default |
| `[DisallowNull]` | Setter/param rejects null even though the type is nullable | |
| `[NotNullIfNotNull("param")]` | Return is not null if the named param is not null | `string? Normalize(string? s)` |
| `[MemberNotNull(nameof(_field))]` | After this method, the field is not null | `Init()` helper called from constructors |
| `[DoesNotReturn]` | The method never returns (it throws) | `Fail(string message)` |

```csharp
// file: nrtattributes.cs
using System.Diagnostics.CodeAnalysis;

var cache = new UserCache();
if (cache.TryGet("ann", out var user))
    Console.WriteLine($"{user.Name} from {cache.Source}");   // no warning thanks to NotNullWhen(true)

Console.WriteLine(Normalize("  Hi ").Length);    // no warning: input not null, so output not null
Console.WriteLine(Normalize(null) ?? "(null)");

record User(string Name);

class UserCache
{
    private readonly Dictionary<string, User> _users = new() { ["ann"] = new User("Ann") };
    private string _source;

    public UserCache() => Init();
    public string Source => _source;

    [MemberNotNull(nameof(_source))]
    private void Init() => _source = "memory";

    public bool TryGet(string key, [NotNullWhen(true)] out User? user) => _users.TryGetValue(key, out user);
}

static partial class Program
{
    [return: NotNullIfNotNull(nameof(s))]
    static string? Normalize(string? s) => s?.Trim();
}
```

```console
$ dotnet run nrtattributes.cs
Ann from memory
2
(null)
```

### Generics and nullability

For an unconstrained `T`, `T?` means "the default of `T`, which may be null": for reference types it is a nullable reference, for value types it is just `T` (not `Nullable<T>`). That is why `FirstOrDefault()` on a `List<int>` returns `0`, not `null`.

```csharp
// file: nrtgenerics.cs
Console.WriteLine(FirstOrDefault(new List<int>()));            // 0, not null
Console.WriteLine(FirstOrDefault(new List<string>()) ?? "null");
Console.WriteLine(Find<int>([]) is null);                       // Nullable<int> because of the struct constraint

static T? FirstOrDefault<T>(List<T> items) => items.Count > 0 ? items[0] : default;
static T? Find<T>(List<T> items) where T : struct => items.Count > 0 ? items[0] : null;
```

```console
$ dotnet run nrtgenerics.cs
0
null
True
```

### Where the analysis cannot help

- **Arrays and `default`**: `new string[3]` contains nulls typed as `string`. `default(SomeStruct)` leaves its reference fields null.
- **Deserialization and reflection** create objects without running constructors, so a non-nullable property can be null. Use `required` members and validation, or JSON's required-property support ([guide 02](02-base-class-library.md)).
- **Unannotated libraries** produce *oblivious* types: no warnings either way.
- **The `!` operator** is a promise you can break. Use it rarely and leave a comment.

Enable it per file with `#nullable enable` / `#nullable disable` / `#nullable restore` when migrating an old codebase gradually.

---

## 21. Pattern matching

*Patterns* test a value's shape and extract parts of it. They appear in `is` expressions, `switch` statements, and `switch` expressions. C# has many pattern kinds, and they nest.

| Pattern | Example | Since |
|---|---|---|
| Constant | `x is 0`, `s is "admin"`, `o is null` | 7 |
| Type | `o is string` | 9 (bare), 7 (with name) |
| Declaration | `o is string s` | 7 |
| `var` | `x is var v` (always matches, captures) | 7 |
| Discard | `_` in switch expressions | 8 |
| Property | `o is Order { Total: > 100 }` | 8 |
| Extended property | `o is { Customer.Address.City: "Turin" }` | 10 |
| Positional | `p is (0, 0)`, `p is Point(var x, _)` | 8 |
| Relational | `n is > 0 and <= 10` | 9 |
| Logical | `and`, `or`, `not` | 9 |
| Parenthesized | `x is (> 0 and < 5) or 10` | 9 |
| List | `arr is [1, _, .. var rest]` | 11 |
| Slice | `..` or `.. var rest` inside a list pattern | 11 |

### is expressions

```csharp
// file: patternsis.cs
object[] inputs = [42, -3, "hello", "", 3.14, null!, new int[] { 1, 2, 3 }, DayOfWeek.Sunday];

foreach (var o in inputs)
    Console.WriteLine($"{Show(o),-22} -> {Classify(o)}");

static string Classify(object? o)
{
    if (o is null) return "null";
    if (o is int n and > 0) return $"positive int {n}";
    if (o is int) return "other int";
    if (o is string { Length: 0 }) return "empty string";
    if (o is string s) return $"string '{s}'";
    if (o is double and (< 0 or > 3)) return "double outside [0,3]";
    if (o is int[] and [1, .., var last]) return $"int array starting with 1, ending with {last}";
    if (o is DayOfWeek.Saturday or DayOfWeek.Sunday) return "weekend";
    return "something else";
}

static string Show(object? o) => o switch
{
    null => "null",
    int[] a => $"int[{a.Length}]",
    _ => $"{o} ({o.GetType().Name})",
};
```

```console
$ dotnet run patternsis.cs
42 (Int32)             -> positive int 42
-3 (Int32)             -> other int
hello (String)         -> string 'hello'
 (String)              -> empty string
3.14 (Double)          -> double outside [0,3]
null                   -> null
int[3]                 -> int array starting with 1, ending with 3
Sunday (DayOfWeek)     -> weekend
```

Note the `and` in `o is int[] and [1, .., var last]`: written as `o is int[] [1, ..]`, the compiler reads `int[] [...]` as part of an array type and reports a syntax error.

`is not null` is the idiomatic null test: unlike `!= null`, it cannot be redefined by an overloaded `==` operator.

### Switch expressions

A *switch expression* (C# 8) maps an input to a value. Arms are tried in order; `_` matches anything. If no arm matches at run time, it throws `SwitchExpressionException`, and the compiler warns (CS8509) when it can see that the arms are not *exhaustive*.

```csharp
// file: switchexpr.cs
Console.WriteLine(Shipping(new Order(120m, "IT", false)));
Console.WriteLine(Shipping(new Order(30m, "IT", true)));
Console.WriteLine(Shipping(new Order(30m, "DE", false)));
Console.WriteLine(Shipping(new Order(30m, "US", false)));

foreach (var t in new[] { -5, 0, 15, 25, 40 })
    Console.Write($"{t}:{Describe(t)} ");
Console.WriteLine();

Console.WriteLine(Quadrant(new Point(1, 2)));
Console.WriteLine(Quadrant(new Point(-1, 2)));
Console.WriteLine(Quadrant(new Point(0, 0)));

static decimal Shipping(Order order) => order switch
{
    { Total: >= 100 } => 0m,                       // property pattern + relational
    { Express: true } => 15m,
    { Country: "IT" or "SM" or "VA" } => 5m,       // logical or of constants
    { Country: var c } when c.Length == 2 && c != "US" => 9m,   // when guard
    _ => 25m,
};

static string Describe(int celsius) => celsius switch
{
    < 0 => "freezing",
    0 => "zero",
    > 0 and < 20 => "cold",
    >= 20 and < 30 => "nice",
    _ => "hot",
};

static string Quadrant(Point p) => p switch
{
    (0, 0) => "origin",                            // positional pattern via Deconstruct
    ( > 0, > 0) => "first",
    ( < 0, > 0) => "second",
    ( < 0, < 0) => "third",
    _ => "fourth or on an axis",
};

record Order(decimal Total, string Country, bool Express);
record Point(int X, int Y);
```

```console
$ dotnet run switchexpr.cs
0
15
9
25
-5:freezing 0:zero 15:cold 25:nice 40:hot
first
second
origin
```

### Tuple patterns

Switching on a tuple matches several values at once, a compact way to write state machines and decision tables.

```csharp
// file: tuplepatterns.cs
Console.WriteLine(Next(State.Closed, Action.Open));
Console.WriteLine(Next(State.Open, Action.Lock));
Console.WriteLine(Next(State.Closed, Action.Lock));
Console.WriteLine(Next(State.Locked, Action.Unlock));
Console.WriteLine(RockPaperScissors("rock", "scissors"));
Console.WriteLine(RockPaperScissors("paper", "paper"));

static State Next(State current, Action action) => (current, action) switch
{
    (State.Closed, Action.Open) => State.Open,
    (State.Open, Action.Close) => State.Closed,
    (State.Closed, Action.Lock) => State.Locked,
    (State.Locked, Action.Unlock) => State.Closed,
    (_, _) => current,                          // invalid transition: stay
};

static string RockPaperScissors(string a, string b) => (a, b) switch
{
    var (x, y) when x == y => "tie",
    ("rock", "scissors") or ("scissors", "paper") or ("paper", "rock") => "first wins",
    _ => "second wins",
};

enum State { Open, Closed, Locked }
enum Action { Open, Close, Lock, Unlock }
```

```console
$ dotnet run tuplepatterns.cs
Open
Open
Locked
Closed
first wins
tie
```

### List patterns

List patterns (C# 11) match arrays, lists, spans and any type with `Length`/`Count` and an indexer. `_` matches one element, `..` matches zero or more (a *slice*), and `.. var rest` captures the slice when the type supports ranges.

```csharp
// file: listpatterns.cs
int[][] samples = [[], [1], [1, 2], [1, 2, 3], [9, 8, 7, 6], [0, 0, 0]];
foreach (var s in samples)
    Console.WriteLine($"[{string.Join(",", s)}] -> {Describe(s)}");

Console.WriteLine(ParseCommand("move 3 4"));
Console.WriteLine(ParseCommand("say hello big world"));
Console.WriteLine(ParseCommand("quit"));
Console.WriteLine(ParseCommand("fly"));

static string Describe(int[] values) => values switch
{
    [] => "empty",
    [var only] => $"one element: {only}",
    [0, .., 0] => "starts and ends with 0",
    [var first, var second] => $"pair {first},{second}",
    [1, .. var middle, var last] => $"starts with 1, middle [{string.Join(",", middle)}], last {last}",
    [_, _, ..] => $"{values.Length} elements, not starting with 1",
};

static string ParseCommand(string line) => line.Split(' ') switch
{
    ["move", var x, var y] => $"moving to ({x},{y})",
    ["say", .. var words] => $"saying: {string.Join(' ', words)}",
    ["quit" or "exit"] => "bye",
    [var cmd, ..] => $"unknown command '{cmd}'",
    [] => "empty",
};
```

```console
$ dotnet run listpatterns.cs
[] -> empty
[1] -> one element: 1
[1,2] -> pair 1,2
[1,2,3] -> starts with 1, middle [2], last 3
[9,8,7,6] -> 4 elements, not starting with 1
[0,0,0] -> starts and ends with 0
moving to (3,4)
saying: hello big world
bye
unknown command 'fly'
```

### Exhaustiveness

The compiler checks whether a switch expression covers all possible inputs. For enums, it warns unless you handle every named value **and** add a discard, because any integer can be cast to an enum. For `bool`, `true` and `false` are enough. For class hierarchies, before C# 15 the compiler could not know all subclasses, so you needed `_`; C# 15 `closed` classes and unions fix that (next section).

```csharp
// file: exhaustive.cs
Console.WriteLine(Label(Light.Red));
Console.WriteLine(Label((Light)7));

static string Label(Light light) => light switch
{
    Light.Red => "stop",
    Light.Yellow => "careful",
    Light.Green => "go",
};

enum Light { Red, Yellow, Green }
```

```console
$ dotnet run --no-cache exhaustive.cs
<any>/exhaustive.cs(5,43): warning CS8524: The switch expression does not handle some values of its input type (it is not exhaustive) involving an unnamed enum value. For example, the pattern '(Light)3' is not covered.
stop
Unhandled exception. System.Runtime.CompilerServices.SwitchExpressionException: Non-exhaustive switch expression failed to match its input.
Unmatched value was 7.
   at <PrivateImplementationDetails>.ThrowSwitchExpressionException(Object unmatchedValue)
   at Program.<<Main>$>g__Label|0_0(Light light) in <any>/exhaustive.cs:line 5
   at Program.<Main>$(String[] args) in <any>/exhaustive.cs:line 3
```

Warning CS8524 names exactly the case the compiler worried about: an unnamed enum value. Add `_ => throw new ArgumentOutOfRangeException(nameof(light))` as the last arm.

---

## 22. Closed hierarchies and union types (C# 15)

Pattern matching over a fixed set of cases ("an order event is *placed*, *paid* or *cancelled*") is everyday code. Before C# 15 the compiler could not prove that a `switch` handled every case, because anyone could add a subclass. C# 15 adds two features for this, both available by default with the .NET 11 SDK (no preview flag):

- **`closed` classes**: a class hierarchy whose direct subclasses are fixed (like Java's `sealed` classes).
- **`union` types**: a value that is exactly one of a list of *existing* types, which need not share a base class.

### closed classes

A `closed` class can be derived from only inside its own assembly. It is implicitly `abstract`. Because the compiler knows all direct subclasses, a switch that handles each of them is exhaustive and needs no `_` arm; and adding a new subclass makes every incomplete switch warn.

```csharp
// file: closed.cs
OrderEvent[] events = [new Placed(1, 50m), new Paid(1, "card"), new Cancelled(1, "out of stock")];
foreach (var e in events) Console.WriteLine(Describe(e));

static string Describe(OrderEvent e) => e switch
{
    Placed(var id, var total) => $"order {id} placed, total {total}",
    Paid p => $"order {p.OrderId} paid by {p.Method}",
    Cancelled { Reason: var reason } => $"order {e.OrderId} cancelled: {reason}",
    // no "_" arm needed: every direct subclass is handled
};

public closed record OrderEvent(int OrderId);
public sealed record Placed(int OrderId, decimal Total) : OrderEvent(OrderId);
public sealed record Paid(int OrderId, string Method) : OrderEvent(OrderId);
public sealed record Cancelled(int OrderId, string Reason) : OrderEvent(OrderId);
```

```console
$ dotnet run closed.cs
order 1 placed, total 50
order 1 paid by card
order 1 cancelled: out of stock
```

Now add a fourth case without updating the switch:

```csharp
// file: closed2.cs
Console.WriteLine(Describe(new Shipped(1)));

static string Describe(OrderEvent e) => e switch
{
    Placed p => $"placed {p.OrderId}",
    Paid p => $"paid {p.OrderId}",
};

public closed record OrderEvent(int OrderId);
public sealed record Placed(int OrderId) : OrderEvent(OrderId);
public sealed record Paid(int OrderId) : OrderEvent(OrderId);
public sealed record Shipped(int OrderId) : OrderEvent(OrderId);
```

```console
$ dotnet run --no-cache closed2.cs
<any>/closed2.cs(4,43): warning CS8509: The switch expression does not handle all possible values of its input type (it is not exhaustive). For example, the pattern 'Shipped' is not covered.
Unhandled exception. System.Runtime.CompilerServices.SwitchExpressionException: Non-exhaustive switch expression failed to match its input.
Unmatched value was Shipped { OrderId = 1 }.
   at <PrivateImplementationDetails>.ThrowSwitchExpressionException(Object unmatchedValue)
   at Program.<<Main>$>g__Describe|0_0(OrderEvent e) in <any>/closed2.cs:line 4
   at Program.<Main>$(String[] args) in <any>/closed2.cs:line 2
```

Rules: `closed` cannot be combined with `sealed`, `static` or `abstract`. "Closed" is not transitive: a non-closed subclass of a closed class can be extended elsewhere, so mark intermediate classes `closed` too if you want exhaustiveness further down.

### Union types

A `union` lists *case types*; a union value holds exactly one value of one of them. Each case type converts implicitly to the union. A switch over a union is exhaustive when it handles every case type.

```csharp
// file: unions.cs
Pet[] pets = [new Dog("Rex", "Labrador"), new Cat("Tom"), new Bird("Tweety", CanTalk: true)];
foreach (var pet in pets)
    Console.WriteLine(Describe(pet));

Pet one = new Cat("Felix");                    // implicit conversion from a case type
Console.WriteLine(one.Value);                  // the contained value, typed object?
Console.WriteLine(one is Cat { Name: "Felix" }); // type patterns test the CONTENTS

IntOrString a = 42, b = "forty-two";
Console.WriteLine($"{Show(a)}, {Show(b)}");

static string Describe(Pet pet) => pet switch
{
    Dog d => $"{d.Name} the {d.Breed}",
    Cat c => $"{c.Name} the cat",
    Bird { CanTalk: true } b => $"{b.Name}, a talking bird",
    Bird b => $"{b.Name}, a bird",
};

static string Show(IntOrString value) => value switch
{
    int n => $"int {n}",
    string s => $"string \"{s}\"",
};

public record Dog(string Name, string Breed);
public record Cat(string Name);
public record Bird(string Name, bool CanTalk);

public union Pet(Dog, Cat, Bird);              // the case types need no common base
public union IntOrString(int, string);         // value types are boxed inside
```

```console
$ dotnet run unions.cs
Rex the Labrador
Tom the cat
Tweety, a talking bird
Cat { Name = Felix }
True
int 42, string "forty-two"
```

How it works: the compiler turns a `union` declaration into a **struct** marked with `[System.Runtime.CompilerServices.Union]` that implements `IUnion`, with one constructor per case type and an `object? Value` property. Consequences:

- A type pattern on a union (`pet is Dog d`) tests the **contents**, not the union struct itself. `pet is Pet` does not compile.
- `default(Pet)` holds `null`. The `null` pattern tests for that, and you should handle it when default values can reach your code (fields, arrays).
- Value-type cases (`int` above) are boxed. Hand-written *custom unions* (any struct or class with `[Union]`, single-parameter constructors and a `Value` property, optionally `HasValue`/`TryGetValue` to avoid boxing) can choose their own storage.
- A union body may add methods and computed properties, but no instance fields or auto-properties.

```csharp
// file: unions2.cs
Result<int> ok = 42;
Result<int> failed = new Error("E42", "Something broke");
Console.WriteLine(Render(ok));
Console.WriteLine(Render(failed));

Length start = new Meters(1);
Length total = start.Add(new Feet(10));
Console.WriteLine($"{total.TotalMeters:F3} m");

Pet empty = default;
Console.WriteLine(empty switch { Dog d => d.Name, Cat c => c.Name, null => "no pet" });

static string Render(Result<int> r) => r switch
{
    int value => $"ok: {value}",
    Error { Code: var code, Message: var msg } => $"error {code}: {msg}",
};

public record Error(string Code, string Message);
public union Result<T>(T, Error);              // unions can be generic

public record Meters(double Value);
public record Feet(double Value);
public union Length(Meters, Feet)
{
    public double TotalMeters => this switch
    {
        Meters m => m.Value,
        Feet f => f.Value * 0.3048,
        _ => throw new InvalidOperationException("empty Length"),
    };
    public Length Add(Length other) => new Meters(TotalMeters + other.TotalMeters);
}

public record Dog(string Name);
public record Cat(string Name);
public union Pet(Dog, Cat);
```

```console
$ dotnet run unions2.cs
ok: 42
error E42: Something broke
4.048 m
no pet
```

When to use which:

| Use | When |
|---|---|
| `closed` record/class hierarchy | The cases are your own types and share data or behavior (`OrderId` above) |
| `union` | The cases are unrelated or existing types (`int`, `string`, `Exception`, types from other libraries), or you want "either this or that" without inheritance |
| Interface + `_` arm | The set of cases must stay open to other assemblies |

On .NET 10 (C# 14) neither feature exists. The usual substitutes are an abstract record with a private constructor plus a `_ => throw` arm, or a library such as OneOf.

---

## 23. Delegates, lambdas and events

### Delegates

A **delegate** is a type-safe reference to a method: an object you can call. A delegate type declares a signature; any method with a compatible signature can be assigned to it. In practice you rarely declare delegate types, because the BCL has generic ones:

| Type | Signature | Example |
|---|---|---|
| `Action` | `() => void` | `Action log = () => Console.WriteLine("x");` |
| `Action<T1..T16>` | `(T1, ...) => void` | `Action<string> print = Console.WriteLine;` |
| `Func<TResult>` | `() => TResult` | `Func<DateTime> now = () => DateTime.UtcNow;` |
| `Func<T1..T16, TResult>` | `(T1, ...) => TResult` | `Func<int, int, int> add = (a, b) => a + b;` |
| `Predicate<T>` | `T => bool` | Used by `List<T>.FindAll` |
| `Comparison<T>` | `(T, T) => int` | Used by `List<T>.Sort` |
| `EventHandler<TEventArgs>` | `(object? sender, TEventArgs e) => void` | Events |

```csharp
// file: delegates.cs
// A custom delegate type
Operation op = Add;              // method group conversion
Console.WriteLine(op(2, 3));
op = Multiply;
Console.WriteLine(op.Invoke(2, 3));

// Func and Action
Func<int, int, int> f = Add;
Action<string> print = Console.WriteLine;
print($"Func result: {f(10, 20)}");

// Delegates are objects: pass them, store them, return them
Console.WriteLine(Apply([1, 2, 3], x => x * 10));
Func<int, int> addFive = MakeAdder(5);
Console.WriteLine(addFive(1));

// Multicast: += combines delegates; all are called in order
Action<string> log = s => Console.WriteLine($"A: {s}");
log += s => Console.WriteLine($"B: {s}");
log("hello");

static int Add(int a, int b) => a + b;
static int Multiply(int a, int b) => a * b;
static string Apply(int[] xs, Func<int, int> transform) => string.Join(",", xs.Select(transform));
static Func<int, int> MakeAdder(int n) => x => x + n;

delegate int Operation(int a, int b);
```

```console
$ dotnet run delegates.cs
5
6
Func result: 30
10,20,30
6
A: hello
B: hello
```

### Lambda expressions

A *lambda* is an anonymous function: `(parameters) => expression` or `(parameters) => { statements }`. Since C# 10 lambdas have a *natural type*, so `var` works when the compiler can infer a `Func`/`Action`.

```csharp
// file: lambdas.cs
var square = (int x) => x * x;                     // natural type Func<int, int>
var greet = (string name, string greeting = "Hello") => $"{greeting}, {name}";  // default parameter (C# 12)
var parse = int (string s) => int.Parse(s);        // explicit return type (C# 10)
Func<int, int, int> add = (a, b) => a + b;         // types inferred from the target
Func<int, int, int> first = (a, _) => a;           // discard parameter (C# 9)
var sum = (params int[] xs) => xs.Sum();           // params in a lambda (C# 12)
Func<double> random = static () => 4;              // static: cannot capture (C# 9)

Console.WriteLine($"{square(5)} | {greet("Ann")} | {greet("Bob", "Hi")} | {parse("42")} | {add(1, 2)} | {first(7, 8)} | {sum(1, 2, 3)} | {random()}");

// Statement lambda
Func<int, string> classify = n =>
{
    if (n < 0) return "negative";
    return n == 0 ? "zero" : "positive";
};
Console.WriteLine(classify(-3));

// C# 14: modifiers on parameters without writing their types
TryParser<int> tryParse = (text, out result) => int.TryParse(text, out result);
Console.WriteLine(tryParse("123", out var value) ? value : -1);

delegate bool TryParser<T>(string text, out T result);
```

```console
$ dotnet run lambdas.cs
25 | Hello, Ann | Hi, Bob | 42 | 3 | 7 | 6 | 4
negative
123
```

### Closures and captured variables

A lambda can use variables from the enclosing scope. It *captures the variable itself*, not a copy of its value: later changes are visible, and the lambda can modify it. The compiler moves captured variables into a hidden class instance (a *closure*), which costs an allocation. Unlike Java, captured variables do not have to be effectively final.

```csharp
// file: closures.cs
int counter = 0;
Action increment = () => counter++;
increment(); increment();
Console.WriteLine($"counter = {counter}");       // 2: the lambda changed the captured variable

var actions = new List<Func<int>>();
for (int i = 0; i < 3; i++)
    actions.Add(() => i);                         // captures the single loop variable i
Console.WriteLine(string.Join(",", actions.Select(a => a())));   // 3,3,3 !

actions.Clear();
foreach (var j in new[] { 0, 1, 2 })
    actions.Add(() => j);                         // foreach gets a fresh variable each iteration (C# 5+)
Console.WriteLine(string.Join(",", actions.Select(a => a())));

actions.Clear();
for (int i = 0; i < 3; i++)
{
    int copy = i;                                 // fix for 'for': copy into a new variable
    actions.Add(() => copy);
}
Console.WriteLine(string.Join(",", actions.Select(a => a())));
```

```console
$ dotnet run closures.cs
counter = 2
3,3,3
0,1,2
0,1,2
```

Use `static` lambdas in hot paths to make sure you do not capture by accident; the compiler then reports an error if the lambda touches an outer variable.

### Events

An **event** is a delegate field with restricted access: outside code can only subscribe (`+=`) and unsubscribe (`-=`); only the declaring class can raise it. It is the publish/subscribe pattern built into the language, used heavily in UI frameworks ([guide 11](11-ui-blazor-maui-desktop.md)).

```csharp
// file: events.cs
var stock = new StockTicker();
EventHandler<PriceChangedEventArgs> onChange = (sender, e) =>
    Console.WriteLine($"{e.Symbol}: {e.OldPrice} -> {e.NewPrice}");

stock.PriceChanged += onChange;
stock.PriceChanged += (_, e) => { if (e.NewPrice > 150) Console.WriteLine("  alert: above 150"); };

stock.Update("MSFT", 140m);
stock.Update("MSFT", 160m);
stock.PriceChanged -= onChange;                // unsubscribe (needs the same delegate instance)
stock.Update("MSFT", 170m);
// stock.PriceChanged(null, null);             // error: only StockTicker can raise the event

public sealed class PriceChangedEventArgs(string symbol, decimal oldPrice, decimal newPrice) : EventArgs
{
    public string Symbol { get; } = symbol;
    public decimal OldPrice { get; } = oldPrice;
    public decimal NewPrice { get; } = newPrice;
}

public class StockTicker
{
    private readonly Dictionary<string, decimal> _prices = [];

    public event EventHandler<PriceChangedEventArgs>? PriceChanged;

    public void Update(string symbol, decimal price)
    {
        var old = _prices.GetValueOrDefault(symbol);
        _prices[symbol] = price;
        OnPriceChanged(new PriceChangedEventArgs(symbol, old, price));
    }

    // Convention: a protected virtual On<Event> method raises the event
    protected virtual void OnPriceChanged(PriceChangedEventArgs e) => PriceChanged?.Invoke(this, e);
}
```

```console
$ dotnet run events.cs
MSFT: 0 -> 140
MSFT: 140 -> 160
  alert: above 150
  alert: above 150
```

Points to remember:

- `PriceChanged?.Invoke(...)` is the thread-safe way to raise: it reads the delegate once, so a concurrent unsubscribe cannot cause a `NullReferenceException`.
- A subscriber is kept alive by the publisher's delegate list. Forgetting to unsubscribe from a long-lived publisher is a classic **memory leak**.
- An exception in one handler stops the remaining handlers.
- Events are synchronous. For async notifications, consider channels ([guide 03](03-async-and-concurrency.md)) or a message bus.

### Expression trees (pointer)

When a lambda is assigned to `Expression<Func<...>>` instead of `Func<...>`, the compiler builds a *data structure* describing the code instead of compiled code. EF Core translates such trees into SQL ([guide 08](08-data-access-and-ef-core.md)); [guide 10](10-performance-and-low-level.md) shows how to build and compile them.

---

## 24. Extension methods and extension members

### Classic extension methods

An *extension method* (C# 3) is a static method in a static class whose first parameter has the `this` modifier. Callers use it as if it were an instance method of that type. LINQ is built entirely from extension methods on `IEnumerable<T>`. Extension methods are found through `using` directives: if the namespace is not imported, the method is not visible.

```csharp
// file: extmethods.cs
Console.WriteLine("hello world".ToTitleCase());
Console.WriteLine("  ".IsBlank());
Console.WriteLine(new[] { 3, 1, 2 }.Second());
string? missing = null;
Console.WriteLine(missing.OrEmpty().Length);       // works on null: it is just a static call
Console.WriteLine(StringExtensions.ToTitleCase("called statically"));

public static class StringExtensions
{
    public static string ToTitleCase(this string s) =>
        string.Join(' ', s.Split(' ').Select(w => w.Length == 0 ? w : char.ToUpper(w[0]) + w[1..]));
    public static bool IsBlank(this string? s) => string.IsNullOrWhiteSpace(s);
    public static string OrEmpty(this string? s) => s ?? "";
}

public static class SequenceExtensions
{
    public static T Second<T>(this IEnumerable<T> source) => source.Skip(1).First();
}
```

```console
$ dotnet run extmethods.cs
Hello World
True
1
0
Called Statically
```

An instance method always wins over an extension method with the same signature. Extension methods cannot access private members of the extended type.

### Extension members (C# 14)

C# 14 adds **extension blocks**, a new syntax that can declare not only methods but also **properties**, **static members** of the extended type, and **operators**. C# 15 adds **extension indexers**. Inside a static class, `extension(Receiver receiver) { ... }` declares instance-style members, and `extension(Receiver) { ... }` (no parameter name) declares static ones.

```csharp
// file: extmembers.cs
int[] empty = [];
List<string> names = ["Ann", "Bob", "Cid"];

Console.WriteLine($"IsEmpty: {empty.IsEmpty}, {names.IsEmpty}");      // extension property
Console.WriteLine($"Middle: {names.Middle}");
Console.WriteLine(names.JoinWith(" & "));                             // extension method (new syntax)

var ints = List<int>.Of(1, 2, 3);                                     // static extension method
Console.WriteLine($"{ints.Count} items, {List<int>.Description}");    // static extension property

var combined = names + ["Dee"];                                       // extension operator
Console.WriteLine(string.Join(",", combined));

var status = OrderStatus.Shipped;
Console.WriteLine($"{status}: final={status.IsFinal}, label={status.Label}");

IEnumerable<int> sequence = Enumerable.Range(10, 5);
Console.WriteLine(sequence[2]);                                       // C# 15: extension indexer

public enum OrderStatus { New, Paid, Shipped, Cancelled }

public static class CollectionExtensions
{
    // Instance extension members for any IReadOnlyCollection<T>
    extension<T>(IReadOnlyCollection<T> source)
    {
        public bool IsEmpty => source.Count == 0;
        public string JoinWith(string separator) => string.Join(separator, source);
    }

    extension<T>(IReadOnlyList<T> list)
    {
        public T Middle => list[list.Count / 2];
    }

    // Static extension members: called on the type, not on an instance
    extension<T>(List<T>)
    {
        public static List<T> Of(params ReadOnlySpan<T> items) => [.. items];
        public static string Description => $"a List of {typeof(T).Name}";

        public static List<T> operator +(List<T> left, IEnumerable<T> right) => [.. left, .. right];
    }

    // Extension indexer (C# 15): needs a named receiver
    extension<T>(IEnumerable<T> sequence)
    {
        public T this[int index] => sequence.ElementAt(index);
    }
}

public static class OrderStatusExtensions
{
    extension(OrderStatus status)
    {
        public bool IsFinal => status is OrderStatus.Shipped or OrderStatus.Cancelled;
        public string Label => status switch
        {
            OrderStatus.New => "New order",
            OrderStatus.Paid => "Paid, waiting for shipment",
            OrderStatus.Shipped => "On its way",
            OrderStatus.Cancelled => "Cancelled",
            _ => status.ToString(),
        };
    }
}
```

```console
$ dotnet run extmembers.cs
IsEmpty: True, False
Middle: Bob
Ann & Bob & Cid
3 items, a List of Int32
Ann,Bob,Cid,Dee
Shipped: final=True, label=On its way
12
```

Notes:

- Extension blocks are **source- and binary-compatible** with classic extension methods: an extension method declared in a block compiles to the same static method, so you can migrate a library without breaking callers. Both syntaxes can coexist.
- Extension properties cannot have state: there is no backing field (no auto-properties, no `field`). They compute from the receiver.
- Enums finally get "members" this way, which covers most uses of Java enum methods.
- Extension indexers need C# 15 (.NET 11); everything else in this section works on .NET 10.

---

## 25. Operator overloading and conversions

Types can define operators as `public static` methods named `operator X`. Overload operators only when the meaning is obvious (numbers, vectors, money, dates).

```csharp
// file: operatoroverload.cs
var a = new Money(10.50m, "EUR");
var b = new Money(4.25m, "EUR");
Console.WriteLine($"{a + b}, {a - b}, {a * 2}, {-a}");
Console.WriteLine($"a > b: {a > b}, a == new: {a == new Money(10.50m, "EUR")}");

decimal raw = (decimal)a;                 // explicit conversion
Money fromDecimal = 3m;                    // implicit conversion (assumes EUR)
Console.WriteLine($"{raw} {fromDecimal}");

try { var mixed = a + new Money(1, "USD"); }
catch (InvalidOperationException e) { Console.WriteLine(e.Message); }

if (new Money(0, "EUR")) Console.WriteLine("non-zero");    // operator true/false
else Console.WriteLine("zero amount is false");

public readonly record struct Money(decimal Amount, string Currency) : IComparable<Money>
{
    public static Money operator +(Money l, Money r) => new(l.Amount + Same(l, r).Amount, l.Currency);
    public static Money operator -(Money l, Money r) => new(l.Amount - Same(l, r).Amount, l.Currency);
    public static Money operator *(Money m, decimal factor) => m with { Amount = m.Amount * factor };
    public static Money operator -(Money m) => m with { Amount = -m.Amount };

    // Comparison operators come in pairs (< with >, <= with >=)
    public static bool operator >(Money l, Money r) => l.CompareTo(r) > 0;
    public static bool operator <(Money l, Money r) => l.CompareTo(r) < 0;
    public static bool operator >=(Money l, Money r) => l.CompareTo(r) >= 0;
    public static bool operator <=(Money l, Money r) => l.CompareTo(r) <= 0;
    public int CompareTo(Money other) => Amount.CompareTo(Same(this, other).Amount);

    public static explicit operator decimal(Money m) => m.Amount;
    public static implicit operator Money(decimal amount) => new(amount, "EUR");

    public static bool operator true(Money m) => m.Amount != 0;
    public static bool operator false(Money m) => m.Amount == 0;

    private static Money Same(Money l, Money r) =>
        l.Currency == r.Currency ? r : throw new InvalidOperationException($"Currency mismatch: {l.Currency} vs {r.Currency}");

    public override string ToString() => $"{Amount:0.00} {Currency}";
}
```

```console
$ dotnet run operatoroverload.cs
14.75 EUR, 6.25 EUR, 21.00 EUR, -10.50 EUR
a > b: True, a == new: True
10.50 3.00 EUR
Currency mismatch: EUR vs USD
zero amount is false
```

Rules:

- `==` and `!=` must be overloaded together, and then you should also override `Equals` and `GetHashCode` (records do it for you, as here).
- Compound assignments (`+=`) traditionally come for free from `+`: `x += y` means `x = x + y`.
- An implicit conversion must never throw or lose information; otherwise make it explicit.

### Checked operators (C# 11)

A type can provide a separate `checked` version of an operator, used inside `checked` contexts. The built-in numeric types implement this for generic math.

```csharp
public static Int24 operator +(Int24 a, Int24 b) => new(Wrap(a.Value + b.Value));
public static Int24 operator checked +(Int24 a, Int24 b) =>
    new(a.Value + b.Value is var v && v is >= MinValue and <= MaxValue ? v : throw new OverflowException());
```

### User-defined compound assignment and increment (C# 14)

`x += y` normally creates a new value and assigns it back. For a large mutable type (a buffer, a matrix, a big-number accumulator) that wastes an allocation. C# 14 lets a class define **instance** compound assignment operators (`+=`, `-=`, `*=`, ...) and instance `++`/`--` that modify the object in place.

```csharp
// file: compoundops.cs
var total = new Accumulator();
total += 5;          // calls the instance operator +=: no new object
total += 10;
total++;             // instance ++ (C# 14)
Console.WriteLine($"{total.Value}, same object: {ReferenceEquals(total, Accumulator.Last)}");

var copy = total + 100;    // the ordinary static + still creates a new object
Console.WriteLine($"{copy.Value} vs {total.Value}");

public sealed class Accumulator
{
    public static Accumulator? Last;
    public long Value { get; private set; }
    public Accumulator() => Last = this;

    public void operator +=(long amount) => Value += amount;          // instance, returns void
    public void operator ++() => Value++;
    public static Accumulator operator +(Accumulator a, long amount) => new() { Value = a.Value + amount };
}
```

```console
$ dotnet run compoundops.cs
16, same object: True
116 vs 16
```

If a type defines both, `x += y` uses the instance `+=` operator; when only the static `+` exists, the old meaning (`x = x + y`) applies.

### Overloadable operators

| Can overload | Cannot overload |
|---|---|
| Unary `+ - ! ~ ++ -- true false` | `&& \|\|` (they use `& \|` plus `true`/`false`) |
| Binary `+ - * / % & \| ^ << >> >>>` | `= . ?: ?? ??= -> new is as typeof sizeof default` |
| Comparison `== != < > <= >=` (in pairs) | `[]` (use an indexer instead) |
| Compound `+= -= *=` ... (C# 14, instance) | `()` (use a conversion operator instead) |
| Conversions `implicit`/`explicit operator T` | |

---

## 26. Exceptions and resource cleanup

### Throwing and catching

Exceptions signal errors that the current code cannot handle. All exceptions derive from `System.Exception`. C# has **no checked exceptions**: methods do not declare what they throw, and the compiler does not force you to catch anything.

```csharp
// file: exceptions.cs
Console.WriteLine(SafeDivide(10, 2));
Console.WriteLine(SafeDivide(10, 0));
Console.WriteLine(Parse("abc"));
Console.WriteLine(Parse("99999999999"));

static string SafeDivide(int a, int b)
{
    try
    {
        return $"result {a / b}";
    }
    catch (DivideByZeroException e)
    {
        return $"caught {e.GetType().Name}: {e.Message}";
    }
    finally
    {
        Console.WriteLine($"finally runs for {a}/{b}");   // always runs, even after return
    }
}

static string Parse(string s)
{
    try
    {
        return int.Parse(s).ToString();
    }
    catch (FormatException)                 // most specific first
    {
        return "not a number";
    }
    catch (Exception e) when (e is OverflowException or ArgumentException)   // exception filter
    {
        return $"filtered: {e.GetType().Name}";
    }
}
```

```console
$ dotnet run exceptions.cs
finally runs for 10/2
result 5
finally runs for 10/0
caught DivideByZeroException: Attempted to divide by zero.
not a number
filtered: OverflowException
```

### Exception filters

`catch (X e) when (condition)` catches only if the condition is true. Unlike catching and rethrowing, a filter runs **before** the stack unwinds, so the original stack trace stays intact and debuggers break at the real throw site. A common trick is a filter that logs and returns `false`, which observes every exception without catching it.

```csharp
// file: filters.cs
try
{
    try { Fetch(404); }
    catch (HttpError e) when (e.Status == 404) { Console.WriteLine("not found: handled"); }

    try { Fetch(500); }
    catch (HttpError e) when (e.Status == 404) { Console.WriteLine("never printed"); }
}
catch (Exception e) when (Log(e))
{
    // never reached: Log returns false
}
catch (HttpError e)
{
    Console.WriteLine($"outer handler got {e.Status}");
}

static void Fetch(int status) => throw new HttpError(status);
static bool Log(Exception e) { Console.WriteLine($"log: {e.Message}"); return false; }

class HttpError(int status) : Exception($"HTTP {status}") { public int Status { get; } = status; }
```

```console
$ dotnet run filters.cs
not found: handled
log: HTTP 500
outer handler got 500
```

### Rethrowing correctly

```csharp
// file: rethrow.cs
try { Wrapper(useThrowEx: false); }
catch (Exception e) { Console.WriteLine("throw;    -> top frame: " + TopFrame(e)); }

try { Wrapper(useThrowEx: true); }
catch (Exception e) { Console.WriteLine("throw ex; -> top frame: " + TopFrame(e)); }

try { WrapInner(); }
catch (Exception e) { Console.WriteLine($"wrapped: {e.Message} <- inner: {e.InnerException?.Message}"); }

static void Wrapper(bool useThrowEx)
{
    try { Deep(); }
    catch (Exception ex)
    {
        if (useThrowEx) throw ex;   // resets the stack trace: the origin in Deep() is lost (warning CA2200)
        throw;                      // rethrows and keeps the original stack trace
    }
}

static void WrapInner()
{
    try { Deep(); }
    catch (InvalidOperationException ex)
    {
        throw new ApplicationException("Order import failed", ex);   // keep the cause as InnerException
    }
}

static void Deep() => throw new InvalidOperationException("deep failure");
static string TopFrame(Exception e) => e.StackTrace!.Split('\n')[0].Trim().Split(" in ")[0];
```

```console
$ dotnet run --no-cache rethrow.cs
<any>/rethrow.cs(16,25): warning CA2200: Re-throwing caught exception changes stack information (https://learn.microsoft.com/dotnet/fundamentals/code-analysis/quality-rules/ca2200)
throw;    -> top frame: at Program.<<Main>$>g__Deep|0_2()
throw ex; -> top frame: at Program.<<Main>$>g__Wrapper|0_0(Boolean useThrowEx)
wrapped: Order import failed <- inner: deep failure
```

### Custom exceptions and guidelines

```csharp
public class OrderNotFoundException(Guid orderId)
    : Exception($"Order {orderId} was not found.")
{
    public Guid OrderId { get; } = orderId;
}
```

| Guideline | Why |
|---|---|
| Throw the most specific built-in exception that fits: `ArgumentException`, `ArgumentNullException`, `ArgumentOutOfRangeException`, `InvalidOperationException`, `NotSupportedException`, `KeyNotFoundException`, `TimeoutException`, `ObjectDisposedException` | Callers and tools understand them |
| Create a custom exception only if callers need to catch it specifically or need extra data | Fewer types to know |
| Do not use exceptions for normal control flow; offer a `TryXxx` method | Throwing is slow (microseconds) and obscures the logic |
| Do not catch `Exception` except at boundaries (request handler, background loop, `Main`) | You would hide bugs |
| Never `catch { }` silently | Bugs disappear |
| Use `throw;` to rethrow, never `throw ex;` | Keeps the stack trace |
| Do not throw from `finally`, `Dispose`, static constructors, or `ToString` | Hides the original error or makes the type unusable |

Many APIs avoid exceptions for expected failures altogether and return a *result* type instead; [guide 12](12-architecture-and-design.md) discusses that style (and C# 15 unions make it more natural).

### throw expressions

Since C# 7, `throw` can be used as an expression in `??`, `?:`, lambdas and expression-bodied members:

```csharp
public string Name { get; } = name ?? throw new ArgumentNullException(nameof(name));
public int Ratio => _total == 0 ? throw new InvalidOperationException("empty") : _count / _total;
Func<int> notYet = () => throw new NotImplementedException();
```

### IDisposable and using

Garbage collection frees memory, but not other resources: files, sockets, database connections, locks. Types that hold such resources implement `IDisposable` (one method: `Dispose()`). The `using` statement guarantees that `Dispose` is called, even when an exception is thrown, like Java's try-with-resources.

```csharp
// file: using.cs
// using statement with a block
using (var r = new Resource("A"))
{
    r.Work();
}

// using declaration (C# 8): disposed at the end of the enclosing scope, in reverse order
Demo();

// Disposal happens even when an exception is thrown
try
{
    using var failing = new Resource("C");
    throw new InvalidOperationException("boom");
}
catch (InvalidOperationException e) { Console.WriteLine($"caught {e.Message}"); }

static void Demo()
{
    using var first = new Resource("B1");
    using var second = new Resource("B2");
    Console.WriteLine("end of Demo body");
}

sealed class Resource(string name) : IDisposable
{
    public void Work() => Console.WriteLine($"{name}: working");
    public void Dispose() => Console.WriteLine($"{name}: disposed");
}
```

```console
$ dotnet run using.cs
A: working
A: disposed
end of Demo body
B2: disposed
B1: disposed
C: disposed
caught boom
```

### Implementing IDisposable

For a **sealed** class that owns only managed disposable objects (the common case), `Dispose` just disposes them. The full "dispose pattern" with `protected virtual void Dispose(bool disposing)` and a finalizer is only needed for unsealed classes that directly own unmanaged handles, which is rare; use `SafeHandle` instead of finalizers ([guide 10](10-performance-and-low-level.md)).

```csharp
// file: disposable.cs
using (var log = new OrderLog())
{
    log.Write("order 1");
}

var again = new OrderLog();
again.Dispose();
again.Dispose();                    // must be safe to call twice
try { again.Write("too late"); }
catch (ObjectDisposedException e) { Console.WriteLine(e.ObjectName + " is disposed"); }

public sealed class OrderLog : IDisposable
{
    private readonly StringWriter _writer = new();   // owns a disposable resource
    private bool _disposed;

    public void Write(string line)
    {
        ObjectDisposedException.ThrowIf(_disposed, this);
        _writer.WriteLine(line);
        Console.WriteLine($"wrote '{line}'");
    }

    public void Dispose()
    {
        if (_disposed) return;
        _writer.Dispose();
        _disposed = true;
        Console.WriteLine("OrderLog disposed");
    }
}
```

```console
$ dotnet run disposable.cs
wrote 'order 1'
OrderLog disposed
OrderLog disposed
OrderLog is disposed
```

### IAsyncDisposable and await using

Resources whose cleanup is asynchronous (flushing a network stream, closing a database connection) implement `IAsyncDisposable` with `ValueTask DisposeAsync()`. Use `await using`. [Guide 03](03-async-and-concurrency.md) covers `async` in depth.

```csharp
// file: asyncdispose.cs
await using (var conn = new FakeConnection())
{
    await conn.SendAsync("hello");
}
Console.WriteLine("after the block");

sealed class FakeConnection : IAsyncDisposable
{
    public async Task SendAsync(string message)
    {
        await Task.Yield();
        Console.WriteLine($"sent {message}");
    }

    public async ValueTask DisposeAsync()
    {
        await Task.Delay(10);            // e.g. flush buffered data
        Console.WriteLine("connection closed asynchronously");
    }
}
```

```console
$ dotnet run asyncdispose.cs
sent hello
connection closed asynchronously
after the block
```

### Unhandled exceptions and ExceptionDispatchInfo

An exception that escapes `Main` (or any thread) terminates the process and prints the stack trace, as you saw in [section 21](#21-pattern-matching). `AppDomain.CurrentDomain.UnhandledException` lets you log it before the process dies, but not prevent it. To rethrow an exception captured earlier (for example on another thread) without losing its stack trace, use `ExceptionDispatchInfo.Capture(ex).Throw()`; `await` does this for you.

---

## 27. Iterators and yield

An *iterator* is a method that returns `IEnumerable<T>` (or `IEnumerator<T>`) and uses `yield return` to produce values one at a time. The compiler turns it into a state machine. The body runs **lazily**: nothing executes until someone enumerates the result, and it pauses after each `yield return`.

```csharp
// file: iterators.cs
var numbers = Count(1, 3);
Console.WriteLine("iterator created, nothing ran yet");
foreach (var n in numbers)
    Console.WriteLine($"  got {n}");

Console.WriteLine(string.Join(",", Fibonacci().Take(10)));       // infinite sequence, consumed lazily
Console.WriteLine(string.Join(",", Fibonacci().TakeWhile(f => f < 100).Where(f => f % 2 == 0)));

static IEnumerable<int> Count(int from, int to)
{
    Console.WriteLine("  (iterator started)");
    for (int i = from; i <= to; i++)
    {
        Console.WriteLine($"  yielding {i}");
        yield return i;
    }
    Console.WriteLine("  (iterator finished)");
}

static IEnumerable<long> Fibonacci()
{
    long a = 0, b = 1;
    while (true)
    {
        yield return a;
        (a, b) = (b, a + b);
    }
}
```

```console
$ dotnet run iterators.cs
iterator created, nothing ran yet
  (iterator started)
  yielding 1
  got 1
  yielding 2
  got 2
  yielding 3
  got 3
  (iterator finished)
0,1,1,2,3,5,8,13,21,34
0,2,8,34
```

### yield break, eager validation and try/finally

`yield break` ends the sequence. Because the body runs lazily, argument validation inside an iterator would be delayed until the first `MoveNext`. The standard fix is a non-iterator public method that validates and then calls a local iterator function. `finally` blocks in iterators run when the enumeration completes **or** when the consumer stops early (because `foreach` disposes the enumerator).

```csharp
// file: iterators2.cs
try
{
    var lazy = LazyChunks<int>(null!, 2);       // no exception yet!
    Console.WriteLine("lazy version: no exception at call time");
    foreach (var _ in lazy) { }
}
catch (ArgumentNullException) { Console.WriteLine("lazy version threw on enumeration"); }

try { var eager = Chunks<int>(null!, 2); }
catch (ArgumentNullException) { Console.WriteLine("eager version threw immediately"); }

foreach (var chunk in Chunks([1, 2, 3, 4, 5], 2))
    Console.WriteLine($"[{string.Join(",", chunk)}]");

foreach (var line in ReadLines())
{
    Console.WriteLine(line);
    if (line == "line 2") break;                 // stops early: finally still runs
}

static IEnumerable<T[]> LazyChunks<T>(IEnumerable<T> source, int size)
{
    ArgumentNullException.ThrowIfNull(source);   // runs only when enumeration starts
    foreach (var c in source.Chunk(size)) yield return c;
}

static IEnumerable<T[]> Chunks<T>(IEnumerable<T> source, int size)
{
    ArgumentNullException.ThrowIfNull(source);   // runs at call time
    ArgumentOutOfRangeException.ThrowIfNegativeOrZero(size);
    return Iterator();

    IEnumerable<T[]> Iterator()
    {
        var buffer = new List<T>(size);
        foreach (var item in source)
        {
            buffer.Add(item);
            if (buffer.Count == size) { yield return buffer.ToArray(); buffer.Clear(); }
        }
        if (buffer.Count == 0) yield break;
        yield return buffer.ToArray();
    }
}

static IEnumerable<string> ReadLines()
{
    try
    {
        for (int i = 1; i <= 5; i++) yield return $"line {i}";
    }
    finally
    {
        Console.WriteLine("cleanup in finally");
    }
}
```

```console
$ dotnet run iterators2.cs
lazy version: no exception at call time
lazy version threw on enumeration
eager version threw immediately
[1,2]
[3,4]
[5]
line 1
line 2
cleanup in finally
```

Rules: you cannot `yield return` inside a `catch` block or a `try` that has a `catch` (only `try`/`finally`). Since C# 13, iterators may contain `ref` locals and `unsafe` code as long as they are not used across a `yield`. Enumerating an iterator twice runs it twice; materialize with `ToList()` when the work is expensive. Async iterators (`IAsyncEnumerable<T>` with `await foreach`) are in [guide 03](03-async-and-concurrency.md); LINQ, which is built on iterators, is in [guide 02](02-base-class-library.md).

---

## 28. Attributes

An *attribute* attaches metadata to code: types, members, parameters, return values, assemblies. The compiler, the runtime, frameworks and analyzers read it. Syntax: `[Name]` or `[Name(args, Prop = value)]`; the `Attribute` suffix of the class name is optional.

```csharp
// file: attributes.cs
using System.Diagnostics;
using System.Runtime.CompilerServices;

Log("starting");
Validate(2 + 2 == 5);
#pragma warning disable CS0618
OldApi();                                // uses an [Obsolete] member: warning suppressed above
#pragma warning restore CS0618
DebugOnly("you only see this in Debug builds");
Console.WriteLine(string.Join(", ", typeof(Customer).GetCustomAttributes(false).Select(a => a.GetType().Name)));

static void Log(string message,
    [CallerMemberName] string member = "",
    [CallerFilePath] string file = "",
    [CallerLineNumber] int line = 0)
    => Console.WriteLine($"{Path.GetFileName(file)}:{line} {member}: {message}");

static void Validate(bool condition, [CallerArgumentExpression(nameof(condition))] string? expr = null)
    => Console.WriteLine(condition ? "ok" : $"failed: {expr}");

[Obsolete("Use NewApi instead.")]
static void OldApi() => Console.WriteLine("old api called");

[Conditional("DEBUG")]                    // calls are removed unless DEBUG is defined
static void DebugOnly(string message) => Console.WriteLine(message);

[Serializable, DebuggerDisplay("Customer {Name}")]
class Customer { public string Name { get; set; } = ""; }
```

```console
$ dotnet run attributes.cs
attributes.cs:5 <Main>$: starting
failed: 2 + 2 == 5
old api called
you only see this in Debug builds
NullableContextAttribute, NullableAttribute, DebuggerDisplayAttribute, SerializableAttribute
```

The last line lists more attributes than the code shows: `NullableContext` and `Nullable` are emitted by the compiler to record nullable annotations, and `[Serializable]` is stored as a metadata flag but reported as an attribute by reflection.

`dotnet run` builds the Debug configuration by default, which defines `DEBUG`, so the `[Conditional]` call was kept. With `dotnet run -c Release attributes.cs` it would disappear.

Commonly used attributes:

| Attribute | Purpose |
|---|---|
| `[Obsolete("msg", error: false)]` | Warn (or error) when the member is used |
| `[Conditional("DEBUG")]` | Remove calls unless a symbol is defined |
| `[CallerMemberName]`, `[CallerFilePath]`, `[CallerLineNumber]`, `[CallerArgumentExpression]` | Filled in by the compiler at the call site |
| `[Flags]` | Enum is a bit field ([section 17](#17-enums-and-flags)) |
| `[NotNullWhen]` and friends | Nullable analysis ([section 20](#20-nullable-value-types-and-nullable-reference-types)) |
| `[SetsRequiredMembers]` | Constructor sets all `required` members |
| `[Experimental("ID")]` | Using the API is an error unless the diagnostic ID is suppressed (C# 12) |
| `[OverloadResolutionPriority(n)]` | Prefer one overload over another (C# 13), for library evolution |
| `[ModuleInitializer]` | Run a static method when the assembly loads (C# 9) |
| `[MethodImpl(MethodImplOptions.AggressiveInlining)]` | JIT hint ([guide 10](10-performance-and-low-level.md)) |
| `[JsonPropertyName("x")]` | Serializer configuration ([guide 02](02-base-class-library.md)) |
| `[Required]`, `[Range]` | Validation in ASP.NET Core ([guide 07](07-aspnet-core.md)) |

Attribute targets make the destination explicit: `[assembly: InternalsVisibleTo("Tests")]`, `[return: NotNull]`, `[field: NonSerialized]`, `[property: JsonPropertyName("id")]` (useful on positional record parameters).

### Custom attributes and generic attributes

Define an attribute by deriving from `Attribute`, and say where it may be used with `[AttributeUsage]`. Since C# 11 attributes can be generic. Reading attributes at run time uses reflection; [guide 02](02-base-class-library.md) shows reflection in depth, and source generators can read them at compile time ([guide 10](10-performance-and-low-level.md)).

```csharp
// file: customattr.cs
using System.Reflection;

foreach (var prop in typeof(CreateOrder).GetProperties())
{
    var max = prop.GetCustomAttribute<MaxLengthAttribute>();
    var conv = prop.GetCustomAttribute<ConverterAttribute<UpperCaseConverter>>();
    Console.WriteLine($"{prop.Name}: max={max?.Length.ToString() ?? "-"}, converter={(conv is null ? "-" : nameof(UpperCaseConverter))}");
}

[AttributeUsage(AttributeTargets.Property, AllowMultiple = false)]
public sealed class MaxLengthAttribute(int length) : Attribute
{
    public int Length { get; } = length;
}

[AttributeUsage(AttributeTargets.Property)]
public sealed class ConverterAttribute<T> : Attribute where T : new();   // generic attribute (C# 11)

public sealed class UpperCaseConverter;

public class CreateOrder
{
    [MaxLength(20), Converter<UpperCaseConverter>]
    public string Sku { get; set; } = "";
    public int Quantity { get; set; }
}
```

```console
$ dotnet run customattr.cs
Sku: max=20, converter=UpperCaseConverter
Quantity: max=-, converter=-
```

---

## 29. dynamic, unsafe code and Span&lt;T&gt; in brief

### dynamic

A variable of type `dynamic` skips compile-time checking: member access, calls and operators are resolved **at run time** by the *dynamic language runtime* (DLR). Errors become `RuntimeBinderException`s. It was added for COM interop (Office automation) and dynamic languages; in modern code you rarely need it. Prefer generics, interfaces, pattern matching or `JsonNode` for dynamic data.

Because `dynamic` generates code at run time, it does not work with Native AOT, and a file-based app (which defaults to `PublishAot=true`) warns about it. Turning that default off with `#:property PublishAot=false` is the right choice for an app that is not meant to be AOT-compiled:

```csharp
// file: dynamic.cs
#:property PublishAot=false
dynamic value = 10;
Console.WriteLine(value + 5);           // resolved at run time: int + int
value = "text";
Console.WriteLine(value + 5);           // now string + int = concatenation
Console.WriteLine(value.Length);        // string.Length, found at run time

dynamic bag = new System.Dynamic.ExpandoObject();   // add members at run time
bag.Name = "Ann";
bag.Greet = (Func<string>)(() => $"Hi, {bag.Name}");
Console.WriteLine(bag.Greet());

try { Console.WriteLine(value.NoSuchMember); }
catch (Microsoft.CSharp.RuntimeBinder.RuntimeBinderException e) { Console.WriteLine(e.Message); }
```

```console
$ dotnet run dynamic.cs
15
text5
4
Hi, Ann
'string' does not contain a definition for 'NoSuchMember'
```

### unsafe code and pointers

Inside an `unsafe` block (and with `AllowUnsafeBlocks` enabled), C# supports raw pointers, pointer arithmetic, `fixed` to pin managed objects, `stackalloc`, function pointers (`delegate*<int, int>`) and `sizeof` on any unmanaged type. You need this only for native interop and some low-level optimizations; `Span<T>` covers most cases safely. [Guide 10](10-performance-and-low-level.md) covers it properly.

```csharp
// file: unsafe.cs
#:property AllowUnsafeBlocks=true
int[] data = [1, 2, 3, 4];
unsafe
{
    fixed (int* p = data)                    // pin the array so the GC cannot move it
    {
        for (int i = 0; i < data.Length; i++)
            *(p + i) *= 10;                  // pointer arithmetic
    }
    Console.WriteLine($"sizeof(decimal) = {sizeof(decimal)}");
}
Console.WriteLine(string.Join(",", data));
```

```console
$ dotnet run unsafe.cs
sizeof(decimal) = 16
10,20,30,40
```

C# 15 starts a multi-release redesign of memory safety as a **preview** feature (`LangVersion=preview`): declaring pointers, taking addresses and `fixed` no longer need `unsafe`; only *dereferencing* does, and a new `unsafe(expression)` form marks a single expression. Because it is preview, this guide does not use it; see [guide 10](10-performance-and-low-level.md).

### Span&lt;T&gt; in one minute

`Span<T>` is a ref struct that points to a contiguous region of memory (part of an array, stack memory from `stackalloc`, native memory) without copying. `ReadOnlySpan<T>` is the read-only version; a `string` converts to `ReadOnlySpan<char>`. Slicing a span is free. C# 14 added implicit conversions from arrays to spans and between spans, so span-taking methods accept arrays naturally.

```csharp
// file: spanintro.cs
string csv = "2026-12-08,Widget,42";
ReadOnlySpan<char> span = csv;               // no copy
int firstComma = span.IndexOf(',');
ReadOnlySpan<char> date = span[..firstComma];             // slice: no allocation
ReadOnlySpan<char> rest = span[(firstComma + 1)..];
ReadOnlySpan<char> name = rest[..rest.IndexOf(',')];
int quantity = int.Parse(rest[(rest.IndexOf(',') + 1)..]); // parse directly from the span
Console.WriteLine($"{date} | {name} | {quantity * 2}");

int[] numbers = [5, 1, 4, 2, 3];
Span<int> middle = numbers.AsSpan(1, 3);
middle.Sort();                               // sorts part of the array in place
Console.WriteLine(string.Join(",", numbers));
Console.WriteLine(Sum(numbers));             // int[] -> ReadOnlySpan<int> implicitly (C# 14)

static int Sum(ReadOnlySpan<int> values)
{
    int total = 0;
    foreach (var v in values) total += v;
    return total;
}
```

```console
$ dotnet run spanintro.cs
2026-12-08 | Widget | 84
5,1,2,4,3
15
```

[Guide 02](02-base-class-library.md) shows the span-based BCL APIs; [guide 10](10-performance-and-low-level.md) covers `Memory<T>`, pooling, `stackalloc` and the rules for ref structs.

---

## 30. Preprocessor directives

C# has no macro preprocessor, but it has directives for conditional compilation, warnings, regions and nullable context. Each directive is on its own line starting with `#`.

```csharp
// file: directives.cs
#define TRACE_ORDERS
#nullable enable
using System.Runtime.InteropServices;

#if DEBUG
Console.WriteLine("Debug build");
#else
Console.WriteLine("Release build");
#endif

#if TRACE_ORDERS && !NO_TRACE
Console.WriteLine("tracing orders");
#endif

#if NET11_0_OR_GREATER
Console.WriteLine("compiled for .NET 11 or later");
#elif NET10_0_OR_GREATER
Console.WriteLine("compiled for .NET 10");
#endif

Console.WriteLine(OperatingSystem.IsLinux() ? "running on Linux" : RuntimeInformation.OSDescription);

#region Helpers
#pragma warning disable CS0168     // variable declared but never used
int unused;
#pragma warning restore CS0168
#endregion
```

```console
$ dotnet run directives.cs
Debug build
tracing orders
compiled for .NET 11 or later
running on Linux
$ dotnet run -c Release directives.cs
Release build
tracing orders
compiled for .NET 11 or later
running on Linux
```

| Directive | Use |
|---|---|
| `#if`, `#elif`, `#else`, `#endif` | Conditional compilation on symbols: `DEBUG`, `RELEASE`, `NET11_0_OR_GREATER`, `NET10_0`, ... |
| `#define`, `#undef` | Define a symbol for this file (must come before any code); project-wide: `<DefineConstants>` |
| `#nullable enable\|disable\|restore` | Nullable context for the rest of the file |
| `#pragma warning disable\|restore CSxxxx` | Suppress warnings locally |
| `#region`, `#endregion` | Collapsible regions in editors (no effect on code) |
| `#error`, `#warning` | Emit a compiler error or warning |
| `#line` | Change reported line numbers (for generated code) |
| `#!` | Shebang line for file-based apps on Unix (`#!/usr/bin/env dotnet`) |
| `#:package`, `#:property`, `#:sdk`, `#:project` | File-based app directives (.NET 10) |
| `#:include`, `#:ref` | Add more source files, or reference another file-based app (.NET 11) |

The `#:` directives configure a file-based app: `#:package Name@Version` adds a NuGet package, `#:sdk Microsoft.NET.Sdk.Web` changes the project SDK, `#:property Name=Value` sets an MSBuild property, and `#:project path` references another project. .NET 11 adds `#:include other.cs` (compile more files into the app, globs allowed) and `#:ref lib.cs` (reference another file-based app as a library); [guide 02](02-base-class-library.md) uses `#:include` to share a data file between examples. The directives must appear at the top of the file. [Guide 04](04-tooling-build-and-deploy.md) covers them and how to convert a file-based app to a project (`dotnet project convert`).

---

## 31. A larger example: the orders domain

This example brings most of the guide together in a small multi-file project: the domain of the **orders service** that the rest of the series uses. It shows a file-scoped namespace, records for requests, responses and events, an enum with extension members, a class with encapsulated state and invariants, a `closed` event hierarchy, a union result type, pattern matching, LINQ, events and exceptions.

```xml
<!-- file: Orders/Orders.csproj -->
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <RootNamespace>Orders</RootNamespace>
  </PropertyGroup>

</Project>
```

`TreatWarningsAsErrors` makes every nullable warning and every non-exhaustive switch a build error, a good default for new projects.

```csharp
// file: Orders/Domain/OrderStatus.cs
namespace Orders.Domain;

public enum OrderStatus { New, Paid, Shipped, Cancelled }

public static class OrderStatusExtensions
{
    extension(OrderStatus status)
    {
        public bool IsFinal => status is OrderStatus.Shipped or OrderStatus.Cancelled;

        public bool CanMoveTo(OrderStatus next) => (status, next) switch
        {
            (OrderStatus.New, OrderStatus.Paid or OrderStatus.Cancelled) => true,
            (OrderStatus.Paid, OrderStatus.Shipped or OrderStatus.Cancelled) => true,
            _ => false,
        };
    }
}
```

```csharp
// file: Orders/Domain/Contracts.cs
namespace Orders.Domain;

// Requests and responses: immutable records with value equality
public record CreateOrderRequest(Guid CustomerId, List<OrderItemRequest> Items);
public record OrderItemRequest(string Sku, int Quantity, decimal UnitPrice);
public record OrderResponse(Guid Id, Guid CustomerId, OrderStatus Status, decimal Total, DateTimeOffset CreatedAt);

// Domain events: a closed hierarchy, so switches over them are exhaustive
public closed record OrderEvent(Guid OrderId, DateTimeOffset At);
public sealed record OrderPlaced(Guid OrderId, DateTimeOffset At, decimal Total) : OrderEvent(OrderId, At);
public sealed record OrderStatusChanged(Guid OrderId, DateTimeOffset At, OrderStatus From, OrderStatus To) : OrderEvent(OrderId, At);

// Errors as values, and a union result type
public record ValidationError(string Field, string Message);
public record NotAllowed(string Reason);
public union PlaceResult(Order, ValidationError);
public union ChangeResult(Order, NotAllowed);
```

```csharp
// file: Orders/Domain/Order.cs
namespace Orders.Domain;

public sealed record OrderItem(string Sku, int Quantity, decimal UnitPrice)
{
    public decimal LineTotal => Quantity * UnitPrice;
}

public sealed class Order
{
    private readonly List<OrderItem> _items;

    private Order(Guid id, Guid customerId, List<OrderItem> items, DateTimeOffset createdAt)
    {
        Id = id;
        CustomerId = customerId;
        _items = items;
        CreatedAt = createdAt;
    }

    public Guid Id { get; }
    public Guid CustomerId { get; }
    public DateTimeOffset CreatedAt { get; }
    public OrderStatus Status { get; private set; } = OrderStatus.New;
    public IReadOnlyList<OrderItem> Items => _items;
    public decimal Total => _items.Sum(i => i.LineTotal);

    public event Action<OrderEvent>? Raised;

    // Factory method: validation in one place, returns a union instead of throwing
    public static PlaceResult Create(Guid id, CreateOrderRequest request, DateTimeOffset now)
    {
        if (request.Items is [])
            return new ValidationError(nameof(request.Items), "An order needs at least one item.");

        foreach (var (sku, quantity, price) in request.Items)
        {
            if (string.IsNullOrWhiteSpace(sku)) return new ValidationError("Sku", "SKU is required.");
            if (quantity is <= 0 or > 100) return new ValidationError("Quantity", $"Quantity {quantity} for {sku} is out of range.");
            if (price < 0) return new ValidationError("UnitPrice", $"Negative price for {sku}.");
        }

        // Merge duplicate SKUs
        var items = request.Items
            .GroupBy(i => i.Sku.Trim().ToUpperInvariant())
            .Select(g => new OrderItem(g.Key, g.Sum(i => i.Quantity), g.First().UnitPrice))
            .ToList();

        return new Order(id, request.CustomerId, items, now);
    }

    public ChangeResult MoveTo(OrderStatus next, DateTimeOffset now)
    {
        if (!Status.CanMoveTo(next))
            return new NotAllowed($"Cannot move order from {Status} to {next}.");
        var previous = Status;
        Status = next;
        Raised?.Invoke(new OrderStatusChanged(Id, now, previous, next));
        return this;
    }

    public OrderResponse ToResponse() => new(Id, CustomerId, Status, Total, CreatedAt);
}
```

```csharp
// file: Orders/Program.cs
using Orders.Domain;

var now = new DateTimeOffset(2026, 12, 8, 10, 0, 0, TimeSpan.Zero);
var customer = Guid.Parse("11111111-1111-1111-1111-111111111111");
var log = new List<OrderEvent>();

CreateOrderRequest[] requests =
[
    new(customer, [new("sku-1", 2, 9.99m), new("SKU-1", 1, 9.99m), new("SKU-2", 1, 25m)]),
    new(customer, []),
    new(customer, [new("SKU-3", 500, 1m)]),
];

var orderNumber = 0;
foreach (var request in requests)
{
    var id = new Guid(++orderNumber, 0, 0, new byte[8]);
    var result = Order.Create(id, request, now);
    switch (result)
    {
        case Order order:
            order.Raised += log.Add;
            log.Add(new OrderPlaced(order.Id, now, order.Total));
            Console.WriteLine($"placed {Short(order.Id)}: {order.Items.Count} lines, total {order.Total:0.00}");
            foreach (var item in order.Items)
                Console.WriteLine($"  {item.Sku} x{item.Quantity} = {item.LineTotal:0.00}");

            Report(order.MoveTo(OrderStatus.Shipped, now.AddMinutes(1)));   // not allowed yet
            Report(order.MoveTo(OrderStatus.Paid, now.AddMinutes(2)));
            Report(order.MoveTo(OrderStatus.Shipped, now.AddHours(3)));
            Console.WriteLine($"  final? {order.Status.IsFinal}; response: {order.ToResponse() with { CustomerId = Guid.Empty }}");
            break;
        case ValidationError { Field: var field, Message: var message }:
            Console.WriteLine($"rejected: {field}: {message}");
            break;
    }
}

Console.WriteLine("event log:");
foreach (var e in log)
    Console.WriteLine("  " + Describe(e));

static string Describe(OrderEvent e) => e switch
{
    OrderPlaced { Total: > 50 } p => $"{p.At:HH:mm} {Short(p.OrderId)} placed (large order, {p.Total:0.00})",
    OrderPlaced p => $"{p.At:HH:mm} {Short(p.OrderId)} placed ({p.Total:0.00})",
    OrderStatusChanged(var id, var at, var from, var to) => $"{at:HH:mm} {Short(id)} {from} -> {to}",
};

static void Report(ChangeResult result)
{
    if (result is NotAllowed { Reason: var reason })
        Console.WriteLine($"  refused: {reason}");
    else if (result is Order o)
        Console.WriteLine($"  now {o.Status}");
}

static string Short(Guid id) => id.ToString()[..8];
```

```console
$ cd Orders
$ dotnet run
placed 00000001: 2 lines, total 54.97
  SKU-1 x3 = 29.97
  SKU-2 x1 = 25.00
  refused: Cannot move order from New to Shipped.
  now Paid
  now Shipped
  final? True; response: OrderResponse { Id = 00000001-0000-0000-0000-000000000000, CustomerId = 00000000-0000-0000-0000-000000000000, Status = Shipped, Total = 54.97, CreatedAt = 12/08/2026 10:00:00 +00:00 }
rejected: Items: An order needs at least one item.
rejected: Quantity: Quantity 500 for SKU-3 is out of range.
event log:
  10:00 00000001 placed (large order, 54.97)
  10:02 00000001 New -> Paid
  13:00 00000001 Paid -> Shipped
```

Things to notice:

- `Order` protects its invariants: the constructor is private, items are exposed as `IReadOnlyList<OrderItem>`, and `Status` has a private setter. The only ways to change an order are `Create` and `MoveTo`.
- Expected failures (validation, invalid transitions) are values of a union type, not exceptions, so callers must handle them: a `switch` that forgets `ValidationError` would not compile with `TreatWarningsAsErrors`.
- `order.Raised += log.Add` subscribes a method group of a `List<OrderEvent>` to an event.
- `with` works on the `OrderResponse` record to blank out the customer ID for display.
- [Guide 08](08-data-access-and-ef-core.md) persists this model with EF Core and [guide 12](12-architecture-and-design.md) discusses the design choices (rich domain model, result types, domain events).

---

## 32. What changed from C# 7 to C# 15

| Version | .NET | Main features |
|---|---|---|
| **C# 7.0** (2017) | .NET Framework 4.7, .NET Core 2.0 | Value tuples and deconstruction, `out var`, pattern matching in `is` and `switch` (type patterns, `when`), local functions, `ref` locals and returns, discards `_`, binary literals and digit separators, throw expressions, more expression-bodied members |
| **C# 7.1** | | `async Main`, `default` literal, inferred tuple element names |
| **C# 7.2** | .NET Core 2.1 | `in` parameters, `ref readonly` returns, `readonly struct`, `ref struct` (`Span<T>`), `private protected`, non-trailing named arguments |
| **C# 7.3** | | Tuple `==`/`!=`, `unmanaged`, `Enum` and `Delegate` constraints, `stackalloc` initializers, attributes on auto-property backing fields |
| **C# 8** (2019) | .NET Core 3.0 | **Nullable reference types**, **switch expressions**, property/positional/tuple patterns, **async streams** (`IAsyncEnumerable`, `await foreach`), indices and ranges (`^`, `..`), **using declarations**, default interface members, static local functions, `??=`, readonly members, disposable ref structs |
| **C# 9** (2020) | .NET 5 | **Records**, `init` accessors, **top-level statements**, relational and logical patterns (`and`, `or`, `not`), target-typed `new()`, covariant returns, static lambdas, lambda discard parameters, `nint`/`nuint`, function pointers, module initializers, extended partial methods |
| **C# 10** (2021) | .NET 6 | **Record structs**, **global usings**, **file-scoped namespaces**, extended property patterns (`{ A.B: 1 }`), lambda natural types and attributes, constant interpolated strings, `with` on structs and anonymous types, interpolated string handlers, `CallerArgumentExpression`, parameterless struct constructors |
| **C# 11** (2022) | .NET 7 | **Raw string literals**, **list patterns**, **required members**, **generic math** (static abstract/virtual interface members), generic attributes, UTF-8 literals (`u8`), newlines in interpolation holes, `file`-scoped types, `ref` fields and `scoped`, auto-default structs, checked operators, `>>>` |
| **C# 12** (2023) | .NET 8 (LTS) | **Primary constructors** for classes and structs, **collection expressions** and spread `..`, inline arrays, default lambda parameters, `ref readonly` parameters, alias any type (`using P = (int, int);`), `[Experimental]`, interceptors (preview) |
| **C# 13** (2024) | .NET 9 | **`params` collections** (`params ReadOnlySpan<T>`, `params IEnumerable<T>`), new `System.Threading.Lock` type support, `\e` escape, implicit index `^` in object initializers, `ref` locals and `unsafe` in iterators and async methods, ref structs implementing interfaces, `allows ref struct`, **partial properties and indexers**, `[OverloadResolutionPriority]`, `field` keyword (preview) |
| **C# 14** (2025) | .NET 10 (LTS) | **Extension members** (extension blocks: properties, static members, operators), **`field` keyword**, **null-conditional assignment** (`a?.B = x`), `nameof` with unbound generics (`nameof(List<>)`), implicit `Span<T>`/`ReadOnlySpan<T>` conversions, modifiers on simple lambda parameters (`(text, out result) => ...`), **partial constructors and events**, **user-defined compound assignment** and `++`/`--` operators, file-based app directives (`#:package`, ...) |
| **C# 15** (2026) | .NET 11 | **Union types** (`union Pet(Cat, Dog);`), **closed hierarchies** (`closed` classes), **collection expression arguments** (`[with(comparer), ...]`), **extension indexers**, **labeled `break` and `continue`**, non-virtual static interface members on older runtimes; **preview**: memory-safety rules (pointers without `unsafe`, `unsafe(expr)`) |

Every C# 14 and C# 15 item in this table was compiled with the .NET 11.0.100 SDK (C# 15 is the default for `net11.0`; only the memory-safety work needs `<LangVersion>preview</LangVersion>`). The list for C# 14 and 15 follows the official "What's new" pages as of December 2026.

`nameof` with an unbound generic type, one C# 14 feature not shown elsewhere:

```csharp
// file: nameof14.cs
Console.WriteLine(nameof(List<>));              // C# 14: unbound generic type
Console.WriteLine(nameof(Dictionary<,>.Count));
```

```console
$ dotnet run nameof14.cs
List
Count
```

---

## 33. C# for Java developers

| Topic | Java | C# |
|---|---|---|
| Runtime | JVM, bytecode | CLR, IL; JIT or Native AOT |
| Entry point | `public static void main(String[] args)`; since Java 25 `void main()` | Top-level statements, or `static void Main(string[] args)` |
| Packages | `package com.x;` = folder, controls access | `namespace X;`, not tied to folders, no access control |
| Imports | `import java.util.List;` | `using System.Collections.Generic;` (namespace), `global using`, implicit usings |
| Access | `public`, `protected`, package-private (default), `private` | `public`, `protected`, `internal`, `private` (default), `protected internal`, `private protected`, `file` |
| Primitive types | No unsigned (except `char`) | `byte` is unsigned; `sbyte`, `ushort`, `uint`, `ulong`, `decimal`, `nint` |
| Boxing | `Integer` wrapper classes | Automatic boxing to `object`; no wrapper classes; `int?` = `Nullable<int>` |
| User value types | Not yet (Valhalla) | `struct`, `record struct`, `enum` |
| Strings | `equals()` for content, `==` for reference | `==` compares content |
| Text blocks | `"""` (Java 15) | Raw string literals `"""` (C# 11), also interpolated `$"""` |
| Interpolation | `String.format`, `STR` (withdrawn) | `$"Hello {name}"` |
| Getters/setters | Methods, or Lombok | Properties: `public string Name { get; set; }` |
| Virtual methods | Virtual by default; `final` to stop | Non-virtual by default; `virtual`/`override`; `sealed` to stop |
| Final class | `final class` | `sealed class` |
| Sealed hierarchy | `sealed interface ... permits` | `closed` classes (C# 15), unions (C# 15) |
| Constants | `static final` | `const` (compile-time) or `static readonly` |
| Immutable local | `final var x` | No equivalent for locals (`readonly` only for fields); `const` for constants |
| Records | `record P(int x, int y)` | `record P(int X, int Y)` with `with`, inheritance, `record struct` |
| Enums | Full classes with fields and methods | Named integers; add members via extension blocks |
| Generics | Erased; `List<int>` impossible; wildcards | Reified; `List<int>` stores ints; `typeof(T)`, `new T()`; `in`/`out` variance on interfaces |
| Lambdas | Functional interfaces; captured variables effectively final | Delegates (`Func`, `Action`); captured variables can be modified |
| Method references | `String::length` | Method groups: `list.Select(int.Parse)` |
| Streams | `stream().filter().map().collect()` | LINQ: `Where`, `Select`, `ToList()` ([guide 02](02-base-class-library.md)) |
| Optional | `Optional<T>` | Nullable types `T?` + `?.` and `??` |
| Null safety | Annotations (JSpecify) | Nullable reference types, compiler flow analysis |
| Checked exceptions | Yes | No |
| try-with-resources | `try (var r = ...) {}` | `using var r = ...;` / `await using` |
| Pattern matching | `instanceof`, `switch` patterns, record patterns | `is`, `switch` expressions, property/list/relational patterns |
| Switch | `case X ->` | `x switch { X => ... }` |
| Extension methods | None | Extension methods and extension members |
| Operator overloading | None | Yes |
| Events | Listener interfaces | `event` keyword |
| Async | Virtual threads, `CompletableFuture` | `async`/`await`, `Task` ([guide 03](03-async-and-concurrency.md)) |
| Annotations | `@Override`, `@Deprecated` | Attributes `[Obsolete]`; `override` is a keyword |
| Inner classes | Non-static inner classes capture the outer instance | Nested classes never capture the outer instance |
| Anonymous classes | `new Runnable() { ... }` | Lambdas; anonymous *types* `new { Name = "x" }` are data-only |
| Build tool | Maven, Gradle | `dotnet` CLI + MSBuild, NuGet ([guide 04](04-tooling-build-and-deploy.md)) |

Anonymous types, mentioned in the table, are worth a quick look: they are read-only, compiler-generated classes with value equality, used mostly inside LINQ queries.

```csharp
// file: anonymous.cs
var a = new { Name = "Ann", Age = 30 };
var b = new { Name = "Ann", Age = 30 };
Console.WriteLine($"{a} equal: {a.Equals(b)} same type: {a.GetType() == b.GetType()}");
var older = a with { Age = 31 };              // with works on anonymous types (C# 10)
Console.WriteLine(older);
```

```console
$ dotnet run anonymous.cs
{ Name = Ann, Age = 30 } equal: True same type: True
{ Name = Ann, Age = 31 }
```

---

## 34. Legacy you will still see

| Old code | Modern replacement |
|---|---|
| `namespace X { ... }` blocks everywhere | File-scoped `namespace X;` |
| `class Program { static void Main(...) }` in every sample | Top-level statements |
| Long `using` lists in every file | Implicit and global usings |
| `ArrayList`, `Hashtable` (non-generic, boxing) | `List<T>`, `Dictionary<TKey, TValue>` |
| `System.Tuple<T1,T2>` with `Item1` | Value tuples `(int Id, string Name)` |
| `delegate` keyword for anonymous methods: `delegate (int x) { return x * 2; }` | Lambdas `x => x * 2` |
| `if (x != null) x.Foo();` | `x?.Foo();` |
| `x == null ? y : x` | `x ?? y` |
| Explicit backing fields for every property | Auto-properties, `field` keyword (C# 14) |
| Constructors that only copy parameters to fields | Primary constructors, records |
| Manual `Equals`/`GetHashCode` for data classes | Records |
| `new List<int> { 1, 2 }`, `new int[] { 1, 2 }`, `Array.Empty<T>()` | Collection expressions `[1, 2]`, `[]` |
| `string.Format("{0} {1}", a, b)` | Interpolation `$"{a} {b}"` |
| Escaped JSON in `"{\"a\":1}"` or verbatim `@"..."` | Raw strings `"""{"a":1}"""` |
| `switch` statements that assign a variable in each case | Switch expressions |
| `if (o is Foo) { var f = (Foo)o; ... }` | `if (o is Foo f)` |
| `out` parameter declared on a separate line | `out var x` |
| `try { ... } finally { x.Dispose(); }` | `using var x = ...;` |
| `lock (obj)` on a plain `object` | `lock` on a `System.Threading.Lock` (C# 13 / .NET 9) ([guide 03](03-async-and-concurrency.md)) |
| `#nullable disable` / no nullable annotations | Nullable reference types enabled |
| Abstract base class + `default: throw` in every switch | `closed` hierarchies and unions (C# 15) |
| Static helper classes `StringHelper.IsBlank(s)` | Extension methods/members `s.IsBlank` |
| `goto` or flag variables to leave nested loops | Labeled `break`/`continue` (C# 15) |

---

## 35. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Comparing `double` values with `==` | `0.1 + 0.2 == 0.3` is `false` | Use `decimal` for money; compare doubles with a tolerance |
| Integer overflow wraps silently | Negative totals, wrong sizes | `checked` blocks or `<CheckForOverflowUnderflow>` |
| `Math.Round(2.5)` | Gives `2` (banker's rounding) | `MidpointRounding.AwayFromZero` |
| Parsing or formatting with the current culture | `"1.5"` parses as `15` on a German server; wrong decimal separators in files | Pass `CultureInfo.InvariantCulture` for machine data |
| Mutating a struct returned from a property or list | Change is lost (CS1612 or silent) | Make structs `readonly`; replace the whole value |
| Boxing in hot paths | Allocations, GC pressure | Generics, `IEquatable<T>`, avoid `object` parameters |
| Capturing the `for` loop variable in a lambda | All lambdas see the final value | Copy to a local inside the loop, or use `foreach` |
| `==` on classes compares references | Two "equal" objects are not equal | Use records, or implement `IEquatable<T>` and override `Equals`/`GetHashCode` |
| Record with a `List<T>` property | Records with equal-looking lists are not equal | Use custom equality or an immutable value collection |
| `with` bypasses constructor validation | Invalid object after `with { X = -1 }` | Validate in `init` accessors (`field` keyword) |
| Primary constructor parameters assumed readonly | Parameter changed later in a method | Assign to a `readonly` field |
| Ignoring nullable warnings / overusing `!` | `NullReferenceException` in production | Treat nullable warnings as errors; avoid `!` |
| Enum value not validated | `(OrderStatus)42` flows through the system | `Enum.IsDefined` or a `switch` with a throwing default arm |
| `throw ex;` | Original stack trace lost | `throw;` |
| Catching `Exception` everywhere | Bugs hidden, wrong recovery | Catch specific exceptions; global handler at the boundary |
| Forgetting `using` on `IDisposable` | Leaked files, sockets, connections | `using var x = ...;`; enable analyzer CA2000 |
| Iterator argument validation is lazy | Exception thrown far from the call site | Validate in a wrapper and use a local iterator function |
| Enumerating a LINQ query or iterator twice | Work repeated, side effects twice | Materialize with `ToList()` once |
| Not unsubscribing from events | Memory leaks, handlers on dead objects | `-=` in `Dispose`, or weak events |
| Virtual call in a constructor | Derived override sees half-initialized state | Avoid virtual calls in constructors |
| Hiding with `new` instead of `override` | Behavior depends on the variable's type | Make the base member `virtual` and override |
| Changing a public `const` or default parameter value in a library | Callers still use the old value | Use `static readonly`; recompile callers |
| A variable named `union` in code compiled as C# 15 | `union.Add(x);` gives syntax errors: the statement is parsed as a union declaration | Rename the variable or write `@union` |
| Union `default` value | `SwitchExpressionException` on a default union | Handle the `null` pattern when defaults can occur |
| `dynamic` or reflection-based JSON in a file-based app | IL2026/IL3050 warnings, JSON fails at run time | `#:property PublishAot=false`, or source-generated JSON ([guide 02](02-base-class-library.md)) |

---

## 36. Cheat sheet

```csharp
// Program structure
namespace Orders;                                   // file-scoped namespace
global using System.Text.Json;                      // for the whole project
using P = (int X, int Y);                           // alias any type

// Types
int i = 1_000; long l = 1L; double d = 1.5; decimal m = 1.5m; float f = 1.5f;
char c = 'x'; string s = "text"; bool b = true; object o = 42;
int? maybe = null; string? name = null;             // nullable value / reference
var list = new List<int>(); Dictionary<string, int> map = new();
int[] arr = [1, 2, 3]; List<int> l2 = [.. arr, 4];  // collection expressions
HashSet<string> set = [with(StringComparer.OrdinalIgnoreCase), "a"];   // C# 15

// Strings
$"{name,-10}|{m:N2}|{d:F1}"; """raw "quotes" """; $$"""{"id": {{i}}}"""; "abc"u8;

// Null handling
name ?? "default"; name ??= "x"; name?.Length; customer?.Address = addr;   // C# 14

// Types
public record Person(string Name, int Age);                     // immutable data, value equality
public readonly record struct Point(int X, int Y);
public class Service(IRepo repo) { }                            // primary constructor
public string Name { get; set => field = value.Trim(); }        // field keyword (C# 14)
public required string Sku { get; init; }
public closed record Shape;                                     // C# 15
public union Result(Order, Error);                              // C# 15

// Patterns
x is > 0 and < 10; o is string { Length: > 0 } s; arr is [1, .., var last];
var r = shape switch { Circle c => c.R, Square { Side: var side } => side, _ => 0 };

// Lambdas and delegates
Func<int, int> sq = x => x * x; Action<string> print = Console.WriteLine;
var add = (int a, int b = 1) => a + b;

// Extension members (C# 14)
static class Ext { extension(string s) { public bool IsBlank => string.IsNullOrWhiteSpace(s); } }

// Exceptions and cleanup
try { } catch (IOException e) when (e.HResult == 32) { } finally { }
using var file = File.OpenRead("x"); await using var conn = Open();
ArgumentNullException.ThrowIfNull(arg); ArgumentOutOfRangeException.ThrowIfNegative(n);

// Iterators
IEnumerable<int> Evens() { for (var i = 0; ; i += 2) yield return i; }

// Loops (C# 15 labels)
outer: foreach (var row in grid) foreach (var cell in row) if (cell == 0) break outer;
```

```console
$ # skip-test
$ dotnet run app.cs                 # run a file-based app
$ dotnet run app.cs -- arg1 arg2    # pass arguments
$ dotnet run --no-cache app.cs      # force a rebuild (shows warnings again)
$ dotnet new console -o MyApp       # create a project
$ dotnet build -warnaserror         # treat warnings as errors
```

---

## 37. Official references

- What's new in C# 15: https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-15
- What's new in C# 14: https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-14
- C# version history: https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-version-history
- C# language reference: https://learn.microsoft.com/dotnet/csharp/language-reference/
- C# language specification and feature proposals: https://learn.microsoft.com/dotnet/csharp/language-reference/language-specification/
- Union types: https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/union
- Extension members: https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/extension
- Patterns: https://learn.microsoft.com/dotnet/csharp/language-reference/operators/patterns
- Nullable reference types: https://learn.microsoft.com/dotnet/csharp/nullable-references
- Collection expressions: https://learn.microsoft.com/dotnet/csharp/language-reference/operators/collection-expressions
- Configure the language version: https://learn.microsoft.com/dotnet/csharp/language-reference/configure-language-version
- File-based apps: https://learn.microsoft.com/dotnet/core/sdk/file-based-apps
- C# coding conventions: https://learn.microsoft.com/dotnet/csharp/fundamentals/coding-style/coding-conventions
- Roslyn language feature status: https://github.com/dotnet/roslyn/blob/main/docs/Language%20Feature%20Status.md
- C# language design repository: https://github.com/dotnet/csharplang
