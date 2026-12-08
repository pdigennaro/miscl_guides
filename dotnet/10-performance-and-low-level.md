# Performance and Low-Level .NET: Measuring, Memory, the GC, SIMD, Native AOT and Interop

.NET is fast by default: a tiered JIT with profile-guided optimization, a generational garbage collector, and a base library that has been tuned release after release. When the default is not enough, the platform lets you go a long way down: allocation-free code with `Span<T>` and pooling, explicit SIMD, compile-time code generation, ahead-of-time compilation to a native executable, and direct calls into C libraries with pointers and function pointers.
This guide is a working reference for that lower level: how to **measure** (BenchmarkDotNet in depth), how to stop allocating, how the GC and the JIT work and which knobs they have, Native AOT and trimming, source generators and interceptors, SIMD, P/Invoke, `unsafe` code, expression trees, fast reflection alternatives, and `System.IO.Pipelines`.

Versions are a snapshot as of December 2026: the baseline is **.NET 11** with **C# 15**; notes say what differs on **.NET 10 LTS**. Every example with a `// file:` header was built and run with the .NET 11.0.100 SDK on Linux x64 (Intel Core i7-9750H: 6 cores / 12 threads, AVX2 but **no** AVX-512). Benchmark timings and sizes that change from run to run or machine to machine are masked as `<any>` in the `console` blocks; where a sample of real numbers helps, it is shown separately and labeled as one sample run.

Related guides: language features such as `ref`, structs and records are introduced in [C# language](01-csharp-language.md); `Span<T>` basics, strings and collections in [Base class library](02-base-class-library.md); async code and threading in [Async and concurrency](03-async-and-concurrency.md); publishing options, `dotnet-trace`, `dotnet-counters` and project files in [Tooling, build and deployment](04-tooling-build-and-deploy.md); BenchmarkDotNet as part of a test suite in [Testing](05-testing.md); EF Core performance in [Data access and EF Core](08-data-access-and-ef-core.md).

## Table of Contents

1. [Measure first](#1-measure-first)
2. [BenchmarkDotNet in depth](#2-benchmarkdotnet-in-depth)
3. [Span&lt;T&gt;, ReadOnlySpan&lt;T&gt; and Memory&lt;T&gt;](#3-spant-readonlyspant-and-memoryt)
4. [stackalloc, ref structs, scoped and ref returns](#4-stackalloc-ref-structs-scoped-and-ref-returns)
5. [Pooling: ArrayPool, MemoryPool and ObjectPool](#5-pooling-arraypool-memorypool-and-objectpool)
6. [Avoiding string and collection allocations](#6-avoiding-string-and-collection-allocations)
7. [Structs, classes and boxing](#7-structs-classes-and-boxing)
8. [The garbage collector in depth](#8-the-garbage-collector-in-depth)
9. [The JIT: tiered compilation, dynamic PGO and ReadyToRun](#9-the-jit-tiered-compilation-dynamic-pgo-and-readytorun)
10. [Native AOT and trimming](#10-native-aot-and-trimming)
11. [Source generators](#11-source-generators)
12. [Interceptors](#12-interceptors)
13. [SIMD: Vector128/256/512, Vector&lt;T&gt; and hardware intrinsics](#13-simd-vector128256512-vectort-and-hardware-intrinsics)
14. [P/Invoke and LibraryImport](#14-pinvoke-and-libraryimport)
15. [Unsafe code, pointers and function pointers](#15-unsafe-code-pointers-and-function-pointers)
16. [NativeMemory, Unsafe and MemoryMarshal](#16-nativememory-unsafe-and-memorymarshal)
17. [Expression trees](#17-expression-trees)
18. [Reflection performance and UnsafeAccessor](#18-reflection-performance-and-unsafeaccessor)
19. [High-performance I/O with System.IO.Pipelines](#19-high-performance-io-with-systemiopipelines)
20. [A worked example: speeding up an order-file parser](#20-a-worked-example-speeding-up-an-order-file-parser)
21. [Java comparison](#21-java-comparison)
22. [Legacy you will still see](#22-legacy-you-will-still-see)
23. [Common pitfalls](#23-common-pitfalls)
24. [Cheat sheet](#24-cheat-sheet)
25. [Official references](#25-official-references)

---

## 1. Measure first

Performance work without measurement is guessing, and the guesses are usually wrong: the JIT inlines, hoists and vectorizes code you thought was slow, and the real cost is often somewhere unexpected (an allocation in a hot loop, a lock, a `LINQ` query run 10,000 times, a missing database index). The process that works:

1. **Define the goal** in numbers: "p99 latency under 50 ms at 2,000 requests per second", "parse a 1 GB file in under 3 s", "start in under 100 ms". Without a goal you never know when to stop.
2. **Measure the whole system** under realistic load first (load tests, production metrics, OpenTelemetry traces). Find which component is slow.
3. **Profile** that component to find the hot code: CPU sampling (`dotnet-trace`, Visual Studio, Rider/dotTrace, PerfView), allocation profiling, and runtime counters (GC count, allocation rate, thread-pool queue, lock contention).
4. **Micro-benchmark** the hot method with BenchmarkDotNet, change one thing, and compare.
5. **Verify** the improvement at the system level again. A 10× faster method that takes 1 % of the request time gains nothing.

| Tool | What it answers | Where |
|---|---|---|
| BenchmarkDotNet | how fast is this method, how much does it allocate, which version is faster | [section 2](#2-benchmarkdotnet-in-depth) |
| `dotnet-counters` | live runtime metrics: CPU, GC, allocation rate, thread pool, exceptions | [guide 04](04-tooling-build-and-deploy.md) |
| `dotnet-trace` + PerfView / speedscope / VS | where CPU time goes; GC and allocation events | [guide 04](04-tooling-build-and-deploy.md) |
| `dotnet-gcdump` | what is on the heap, who holds it | [guide 04](04-tooling-build-and-deploy.md) |
| `GC.GetAllocatedBytesForCurrentThread()`, `GC.GetGCMemoryInfo()` | in-process allocation and heap numbers | [section 8](#8-the-garbage-collector-in-depth) |
| `Stopwatch` | rough timings in a test or a log | below |

`Stopwatch` is fine for coarse numbers (milliseconds and up, the whole operation). For anything smaller it lies: the first call includes JIT compilation, later calls run code of a different tier, the GC may run in the middle, and the CPU frequency changes. The next example shows the first-call effect:

```csharp
// file: firstcall.cs
using System.Diagnostics;

for (int run = 1; run <= 3; run++)
{
    long start = Stopwatch.GetTimestamp();
    int result = Work();
    TimeSpan elapsed = Stopwatch.GetElapsedTime(start);
    Console.WriteLine($"run {run}: {elapsed.TotalMicroseconds:0} µs");
}

static int Work() => Enumerable.Range(0, 1000).Where(x => x % 3 == 0).Select(x => x * 2).Sum();
```

```console
$ dotnet run -c Release firstcall.cs
run 1: <any> µs
run 2: <any> µs
run 3: <any> µs
```

On the test machine the first run took a few thousand microseconds (JIT-compiling LINQ's generic code for `int`) and the next ones a few microseconds. `Stopwatch.GetTimestamp()` plus `Stopwatch.GetElapsedTime(start)` (.NET 7+) is the allocation-free way to time a region.

---

## 2. BenchmarkDotNet in depth

**BenchmarkDotNet** (BDN) is the standard micro-benchmarking library for .NET; the .NET runtime team uses it for its own performance tests. It handles everything a hand-written loop gets wrong: it builds your benchmarks in Release, runs each in a **separate process**, warms up until the JIT has produced its final code, picks the number of invocations per iteration automatically, runs many iterations, removes outliers, computes statistics (mean, error, standard deviation, percentiles), and can measure allocations, disassemble the code, and compare runtimes.

### Version note: BenchmarkDotNet and .NET 11

The latest **stable** BDN at the time of writing, **0.15.8**, does not recognize `net11.0` and stops with an exception before it runs anything. Use the **0.16.0 preview** for .NET 11 projects; on .NET 10 LTS, 0.15.8 works. This is the real failure with 0.15.8 on a `net11.0` project:

```xml
<!-- file: bench-old/BenchOld.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="BenchmarkDotNet" Version="0.15.8" />
  </ItemGroup>
</Project>
```

```csharp
// file: bench-old/Program.cs
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

BenchmarkRunner.Run<Empty>();

public class Empty
{
    [Benchmark] public void Nothing() { }
}
```

```console
$ cd bench-old
$ dotnet run -c Release 2>&1 | grep -m1 NotImplementedException
Unhandled exception. System.NotImplementedException: GetRuntimeVersion not implemented for NotRecognized
```

### Setting up a benchmark project

Benchmarks live in their own console project (never in a test project, never in Debug). The project used throughout this guide:

```xml
<!-- file: bench/Bench.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
    <!-- Keep debug symbols so the disassembler can map code to methods -->
    <DebugType>portable</DebugType>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="BenchmarkDotNet" Version="0.16.0-preview.2" />
  </ItemGroup>
</Project>
```

```csharp
// file: bench/Program.cs
using BenchmarkDotNet.Running;

// BenchmarkSwitcher lets you choose benchmarks on the command line:
//   dotnet run -c Release -- --filter '*StringBuilding*'
BenchmarkSwitcher.FromAssembly(typeof(Program).Assembly).Run(args);
```

### A first benchmark: Params, Baseline and MemoryDiagnoser

```csharp
// file: bench/StringBuildingBenchmarks.cs
using System.Text;
using BenchmarkDotNet.Attributes;

[MemoryDiagnoser]                       // adds Gen0/Gen1/Gen2 collections and Allocated bytes per operation
public class StringBuildingBenchmarks
{
    [Params(10, 1000)]                  // every benchmark runs once per value
    public int Count;

    private string[] _parts = [];

    [GlobalSetup]                       // runs once per parameter combination, not measured
    public void Setup() => _parts = Enumerable.Range(0, Count).Select(i => $"item{i}").ToArray();

    [Benchmark(Baseline = true)]        // other rows show a Ratio relative to this one
    public string Concat()
    {
        string result = "";
        foreach (var p in _parts) result += p + ",";
        return result;                  // always return results: the JIT may delete unused work
    }

    [Benchmark]
    public string Builder()
    {
        var sb = new StringBuilder();
        foreach (var p in _parts) sb.Append(p).Append(',');
        return sb.ToString();
    }

    [Benchmark]
    public string Join() => string.Join(",", _parts) + ",";
}
```

```console
$ cd bench
$ dotnet run -c Release -- --filter '*StringBuilding*' --job short | grep '^|'
| Method  | Count |<any>
|-------- |------ |<any>
| Concat  | 10    |<any>|     920 B |        1.00 |
| Builder | 10    |<any>|     488 B |        0.53 |
| Join    | 10    |<any>|     288 B |        0.31 |
|         |       |<any>
| Concat  | 1000  |<any>| 7825704 B |       1.000 |
| Builder | 1000  |<any>|   32912 B |       0.004 |
| Join    | 1000  |<any>|   31608 B |       0.004 |
```

How to read the table:

| Column | Meaning |
|---|---|
| `Mean` | average time of one call |
| `Error` | half of the 99.9 % confidence interval: the real mean is within `Mean ± Error` with high probability |
| `StdDev` | spread of the measurements; a large value means noisy results (other processes, thermal throttling) |
| `Ratio` / `RatioSD` | mean relative to the `Baseline = true` method, and its spread |
| `Gen0`, `Gen1`, `Gen2` | garbage collections **per 1,000 operations** |
| `Allocated` | managed bytes allocated per operation (exact, deterministic) |
| `Alloc Ratio` | allocation relative to the baseline |

What the run shows, and what was stable across runs: for 10 items the three versions are within a factor of about three of each other; for 1,000 items `Concat` is about 50 times slower and allocates 7.8 MB per call, because every `+=` copies the whole string built so far (quadratic work), while `Builder` and `Join` stay linear. `Join` allocates least because it computes the final length first and allocates the result once. The `Allocated` column is exact and identical on every run; the times vary by machine and run, which is why they are masked here. One sample run on the test machine:

```text
| Method  | Count | Mean         | Error         | StdDev       | Ratio | RatioSD | Gen0      | Gen1    | Allocated | Alloc Ratio |
|-------- |------ |-------------:|--------------:|-------------:|------:|--------:|----------:|--------:|----------:|------------:|
| Concat  | 10    |     271.9 ns |     109.72 ns |      6.01 ns |  1.00 |    0.00 |    0.1464 |       - |     920 B |        1.00 |
| Builder | 10    |     247.8 ns |     492.76 ns |     27.01 ns |  0.91 |    0.09 |    0.0777 |       - |     488 B |        0.53 |
| Join    | 10    |     111.7 ns |      19.72 ns |      1.08 ns |  0.41 |    0.01 |    0.0459 |       - |     288 B |        0.31 |
|         |       |              |               |              |       |         |           |         |           |             |
| Concat  | 1000  | 735,916.7 ns | 317,303.78 ns | 17,392.49 ns |  1.00 |    0.00 | 1246.0938 | 48.8281 | 7825704 B |       1.000 |
| Builder | 1000  |  12,386.4 ns |  10,884.68 ns |    596.63 ns |  0.02 |    0.00 |    5.2338 |  0.3052 |   32912 B |       0.004 |
| Join    | 1000  |  10,523.0 ns |  12,152.81 ns |    666.14 ns |  0.01 |    0.00 |    5.0201 |  0.2899 |   31608 B |       0.004 |
```

Note how large `Error` is compared to `Mean` in some rows (for example `Builder` with 10 items): `--job short` runs only three iterations, so the confidence interval is wide. For a decision that matters, run the default job.

### Choosing a job: precision versus time

A *job* describes how to run: runtime, JIT settings, launch count, warmup and iteration counts. The default job aims for statistical accuracy and can take a minute per benchmark. Command-line shortcuts:

| Option | Effect |
|---|---|
| `--job short` | 1 launch, 3 warmup, 3 iterations: fast, less precise; good while iterating |
| `--job medium`, `--job long` | more launches and iterations |
| `--job dry` | run each benchmark once: checks that everything works |
| `--filter '*Name*'` | glob over `Namespace.Class.Method` |
| `--runtimes net10.0 net11.0` | compare runtimes side by side (each must be a target framework of the project) |
| `--memory`, `--disasm` | same as `[MemoryDiagnoser]`, `[DisassemblyDiagnoser]` |
| `--list flat` | list benchmarks without running |
| `--envVars DOTNET_TieredPGO:0` | run with environment variables (useful to compare JIT settings, [section 9](#9-the-jit-tiered-compilation-dynamic-pgo-and-readytorun)) |

The same can be configured in code with attributes (`[ShortRunJob]`, `[SimpleJob(RuntimeMoniker.Net10_0, baseline: true)]`, `[SimpleJob(launchCount: 1, warmupCount: 3, iterationCount: 5)]`) or a `ManualConfig`.

### More attributes

```csharp
// file: bench/LookupBenchmarks.cs
using System.Collections.Frozen;
using BenchmarkDotNet.Attributes;

[MemoryDiagnoser]
[HideColumns("Error", "StdDev", "RatioSD")]          // keep the table narrow
public class LookupBenchmarks
{
    private string[] _keys = [];
    private List<string> _list = [];
    private HashSet<string> _set = [];
    private FrozenSet<string> _frozen = FrozenSet<string>.Empty;

    [Params(8, 512)]
    public int Size;

    [GlobalSetup]
    public void Setup()
    {
        _keys = Enumerable.Range(0, Size).Select(i => $"SKU-{i:D5}").ToArray();
        _list = [.. _keys];
        _set = [.. _keys];
        _frozen = _keys.ToFrozenSet();
    }

    // [Arguments] passes values to a benchmark method; [ArgumentsSource] can point to a method.
    // A key that is NOT in the collection: the worst case for a linear search.
    [Benchmark(Baseline = true)]
    [Arguments("SKU-99999")]
    public bool ListContains(string key) => _list.Contains(key);

    [Benchmark]
    [Arguments("SKU-99999")]
    public bool HashSetContains(string key) => _set.Contains(key);

    [Benchmark]
    [Arguments("SKU-99999")]
    public bool FrozenSetContains(string key) => _frozen.Contains(key);
}
```

```console
$ cd bench
$ dotnet run -c Release -- --filter '*LookupBenchmarks*' --job short | grep '^|'
| Method            | Size | key       |<any>
|------------------ |----- |---------- |<any>
| ListContains      | 8    | SKU-99999 |<any>|         - |          NA |
| HashSetContains   | 8    | SKU-99999 |<any>|         - |          NA |
| FrozenSetContains | 8    | SKU-99999 |<any>|         - |          NA |
|                   |      |           |<any>
| ListContains      | 512  | SKU-99999 |<any>|         - |          NA |
| HashSetContains   | 512  | SKU-99999 |<any>|         - |          NA |
| FrozenSetContains | 512  | SKU-99999 |<any>|         - |          NA |
```

In the sample run, looking up a missing key took about 55 ns in an 8-element `List<string>` and about 3,400 ns in a 512-element one (a linear scan comparing strings), while `HashSet` and `FrozenSet` stayed between 9 and 15 ns for both sizes. `FrozenSet` was the fastest for the small set: when it is built, it analyzes the keys (here: all keys have the same length and differ in the last characters) and picks a specialized hash and comparer. A `-` in `Allocated` means zero bytes. The first draft of this benchmark looked up `SKU-00005`, which sits at index 5 of both lists, and showed *no* difference between 8 and 512 elements: the data you choose decides what you measure.

Other attributes you will use:

| Attribute | Purpose |
|---|---|
| `[GlobalSetup]` / `[GlobalCleanup]` | once per benchmark and parameter set |
| `[IterationSetup]` / `[IterationCleanup]` | before/after each *iteration* (many invocations); avoid for microsecond benchmarks, it distorts results |
| `[ParamsSource(nameof(Values))]`, `[ParamsAllValues]` | parameters from a property, or all values of a `bool`/enum |
| `[BenchmarkCategory("x")]` + `--anyCategories x` | group benchmarks |
| `[OperationsPerInvoke(n)]` | when one benchmark call performs n operations: report time per operation |
| `[MinColumn, MaxColumn, MedianColumn]`, `[Percentiles]` | more statistics |
| `[ThreadingDiagnoser]` | lock contentions and completed work items |
| `[ExceptionDiagnoser]` | exceptions thrown per operation |
| `[EventPipeProfiler(EventPipeProfile.CpuSampling)]` | collect a trace (`.nettrace`/speedscope) per benchmark |

### DisassemblyDiagnoser: see the machine code

`[DisassemblyDiagnoser]` writes the JIT-compiled assembly of each benchmark (and of the methods it calls, up to `maxDepth`) to `BenchmarkDotNet.Artifacts/results/*-asm.md`. It answers questions like "was this loop vectorized?", "was the bounds check removed?", "was this call inlined?".

```csharp
// file: bench/SumBenchmarks.cs
using BenchmarkDotNet.Attributes;

[DisassemblyDiagnoser(maxDepth: 1, printSource: true)]
public class SumBenchmarks
{
    private int[] _data = Enumerable.Range(0, 4096).ToArray();

    [Benchmark(Baseline = true)]
    public int ForLoop()
    {
        int sum = 0;
        int[] data = _data;
        for (int i = 0; i < data.Length; i++) sum += data[i];     // bounds check removed: i < data.Length
        return sum;
    }

    [Benchmark]
    public int LinqSum() => _data.Sum();                            // vectorized inside the BCL
}
```

```console
$ cd bench
$ dotnet run -c Release -- --filter '*SumBenchmarks*' --job short | grep '^|'
| Method  |<any>
|-------- |<any>
| ForLoop |<any>|      33 B |
| LinqSum |<any>|     759 B |
$ grep -q "vpaddd" BenchmarkDotNet.Artifacts/results/SumBenchmarks-asm.md && echo "the disassembly contains AVX2 vector additions"
the disassembly contains AVX2 vector additions
```

`vpaddd` is the AVX2 instruction that adds eight 32-bit integers at once: `Enumerable.Sum` for `int[]` is vectorized inside the library, while the plain `for` loop is not vectorized by the JIT (the JIT does not auto-vectorize loops; [section 13](#13-simd-vector128256512-vectort-and-hardware-intrinsics) shows how to vectorize by hand).

### Benchmarking rules

- **Always Release**, never with a debugger attached. BDN refuses Debug builds by default.
- **Return results** or store them in a field; otherwise the JIT may remove the work as dead code.
- Keep setup out of the measured method (`[GlobalSetup]`), but do not let the benchmark measure a trivially cached result.
- Benchmark **realistic data sizes**: a 10-element list and a 10-million-element list have different winners.
- Close other heavy programs; on laptops, plug in power. Compare results only from the same machine and session.
- A difference smaller than `Error` is not a difference.
- Use `[MemoryDiagnoser]` always: allocations matter as much as time in server code, because they cost GC time later, somewhere else.

---

## 3. Span&lt;T&gt;, ReadOnlySpan&lt;T&gt; and Memory&lt;T&gt;

A **`Span<T>`** is a view over a contiguous region of memory: part of an array, a string, stack memory or native memory. It is a pair (reference to the first element, length) and has no memory of its own. Slicing a span creates a new view without copying. `ReadOnlySpan<T>` is the read-only version; a `string` converts to `ReadOnlySpan<char>` for free. [Guide 02](02-base-class-library.md) introduces the basics; this section focuses on why spans make code fast and what their rules are.

```csharp
// file: spans.cs
int[] numbers = [1, 2, 3, 4, 5, 6, 7, 8];

Span<int> middle = numbers.AsSpan(2, 4);       // view of elements 2..5, no copy
middle[0] = 30;                                 // writes through to the array
Console.WriteLine($"array: {string.Join(",", numbers)}");
Console.WriteLine($"slice: {string.Join(",", middle.ToArray())}, length {middle.Length}");

// Spans over strings: parse without Substring allocations
ReadOnlySpan<char> line = "ORD-2026-0042;3;19.90";
int first = line.IndexOf(';');
ReadOnlySpan<char> id = line[..first];          // range syntax works on spans
ReadOnlySpan<char> rest = line[(first + 1)..];
int qty = int.Parse(rest[..rest.IndexOf(';')]);
decimal price = decimal.Parse(rest[(rest.IndexOf(';') + 1)..], System.Globalization.CultureInfo.InvariantCulture);
Console.WriteLine($"id={id}, qty={qty}, price={price}");

// Spans over stack memory and over a single value
Span<byte> buffer = stackalloc byte[4];
BitConverter.TryWriteBytes(buffer, 0x01020304);
Console.WriteLine($"little-endian bytes: {Convert.ToHexString(buffer)}");

// Useful span methods (MemoryExtensions)
Span<int> data = [5, 3, 9, 1];
data.Sort();
Console.WriteLine($"sorted: {string.Join(",", data.ToArray())}, contains 9: {data.Contains(9)}, index of 5: {data.IndexOf(5)}");
Console.WriteLine($"starts with [1,3]: {data.StartsWith([1, 3])}, sequence equal: {data.SequenceEqual([1, 3, 5, 9])}");
```

```console
$ dotnet run spans.cs
array: 1,2,30,4,5,6,7,8
slice: 30,4,5,6, length 4
id=ORD-2026-0042, qty=3, price=19.90
little-endian bytes: 04030201
sorted: 1,3,5,9, contains 9: True, index of 5: 2
starts with [1,3]: True, sequence equal: True
```

### Allocation-free parsing

The gain is not that one `Substring` is slow; it is that a parser that creates a string for every field produces garbage proportional to the input. With spans, the parser touches the input in place and allocates only the results it keeps.

```csharp
// file: span-parse.cs
const string csv = "SKU-1,2,9.99\nSKU-2,1,24.50\nSKU-3,10,0.99\n";

// Warm up both methods once so JIT allocations are not counted.
SumWithSplit(csv); SumWithSpans(csv);

long before = GC.GetAllocatedBytesForCurrentThread();
decimal a = SumWithSplit(csv);
long splitBytes = GC.GetAllocatedBytesForCurrentThread() - before;

before = GC.GetAllocatedBytesForCurrentThread();
decimal b = SumWithSpans(csv);
long spanBytes = GC.GetAllocatedBytesForCurrentThread() - before;

Console.WriteLine($"string.Split version: total {a}, allocated {splitBytes} bytes");
Console.WriteLine($"span version:         total {b}, allocated {spanBytes} bytes");

static decimal SumWithSplit(string text)
{
    decimal total = 0;
    foreach (var line in text.Split('\n', StringSplitOptions.RemoveEmptyEntries))
    {
        var f = line.Split(',');
        total += int.Parse(f[1]) * decimal.Parse(f[2], System.Globalization.CultureInfo.InvariantCulture);
    }
    return total;
}

static decimal SumWithSpans(string text)
{
    decimal total = 0;
    Span<Range> fields = stackalloc Range[3];                    // once, outside the loop
    foreach (Range lineRange in text.AsSpan().Split('\n'))      // .NET 9+: enumerates ranges, no allocation
    {
        ReadOnlySpan<char> line = text.AsSpan(lineRange);
        if (line.IsEmpty) continue;
        line.Split(fields, ',');                                  // fills up to 3 ranges
        total += int.Parse(line[fields[1]]) * decimal.Parse(line[fields[2]], System.Globalization.CultureInfo.InvariantCulture);
    }
    return total;
}
```

```console
$ dotnet run -c Release span-parse.cs
string.Split version: total 54.38, allocated 664 bytes
span version:         total 54.38, allocated 0 bytes
```

The first draft of this example declared the `stackalloc` *inside* the loop, and the build printed analyzer warning CA2014 ("Potential stack overflow. Move the stackalloc out of the loop"): stack memory is only released when the method returns, so a `stackalloc` in a loop grows the frame on every iteration.

### The rules: why Span&lt;T&gt; is a ref struct

`Span<T>` can point into the stack, so it must never outlive the stack frame that created it. The compiler enforces this by making `Span<T>` a **`ref struct`**: a type that can only live on the stack. A ref struct:

- cannot be a field of a class or a normal struct (only of another ref struct);
- cannot be boxed, cannot be converted to `object` or an interface (until C# 13, see below), cannot be an element of an array;
- cannot be captured by a lambda or a local function, and cannot be used across an `await` or a `yield return` (C# 13 relaxed this: a ref struct local is allowed in an async method or iterator as long as it is not alive across an `await`/`yield`);
- cannot be a generic type argument unless the type parameter says `allows ref struct` (C# 13).

When you need to store a buffer in a field, keep it across an `await`, or pass it to a lambda, use **`Memory<T>` / `ReadOnlyMemory<T>`**: a normal struct that can live on the heap and gives you a `Span` on demand with `.Span`.

```csharp
// file: memory.cs
var buffer = new byte[16];
var reader = new ChunkReader(buffer);          // Memory<T> can be stored in a field
int n = await reader.FillAsync();
Console.WriteLine($"read {n} bytes: {Convert.ToHexString(buffer.AsSpan(0, n))}");

class ChunkReader(Memory<byte> target)
{
    public async Task<int> FillAsync()
    {
        await Task.Yield();                    // Memory<T> survives an await; Span<T> could not
        Span<byte> span = target.Span;         // get a span when you actually touch the data
        for (int i = 0; i < 4; i++) span[i] = (byte)(i + 0xA0);
        return 4;
    }
}
```

```console
$ dotnet run memory.cs
read 4 bytes: A0A1A2A3
```

| Type | Lives | Use for |
|---|---|---|
| `Span<T>`, `ReadOnlySpan<T>` | stack only | synchronous processing; method parameters; the fast path |
| `Memory<T>`, `ReadOnlyMemory<T>` | anywhere | fields, async methods, collections of buffers |
| `ReadOnlySequence<T>` | anywhere | data split over several buffers (pipelines, [section 19](#19-high-performance-io-with-systemiopipelines)) |
| `ArraySegment<T>` | anywhere | older API, same idea as `Memory<T>` over an array |

Guideline for APIs: accept `ReadOnlySpan<T>` for synchronous inputs (callers can pass arrays, strings, stack buffers, slices), `Span<T>` for outputs the method fills (and return how many elements were written), and `ReadOnlyMemory<T>`/`Memory<T>` for async methods.

### First-class spans in C# 14

C# 14 added implicit conversions from arrays to `Span<T>`/`ReadOnlySpan<T>` and from `Span<T>` to `ReadOnlySpan<T>` *in more places*, including the receiver of extension methods and generic type inference. Before C# 14, `array.StartsWith(...)` on an `int[]` needed `array.AsSpan().StartsWith(...)`; now span extension methods apply to arrays directly. One consequence to know: overload resolution may now prefer a span-based overload over an `IEnumerable<T>` one, which in rare cases changes which method is called (for example in expression trees, which cannot use spans).

```csharp
// file: firstclassspans.cs
int[] values = [1, 2, 3, 4];
Console.WriteLine(values.StartsWith([1, 2]));       // MemoryExtensions.StartsWith on ReadOnlySpan<int>: no AsSpan() needed
Console.WriteLine(Sum(values));                      // int[] -> ReadOnlySpan<int> implicitly
Console.WriteLine(Sum([5, 6]));                      // collection expression straight into a span

static int Sum(ReadOnlySpan<int> items)
{
    int s = 0;
    foreach (var i in items) s += i;
    return s;
}
```

```console
$ dotnet run firstclassspans.cs
True
10
11
```

`params ReadOnlySpan<T>` (C# 13) lets a method take a variable number of arguments without allocating an array: `static int Max(params ReadOnlySpan<int> values)`. Many BCL methods (`string.Concat`, `Path.Combine`, `Task.WhenAll`, `Console.WriteLine` formats) gained such overloads, so existing calls became allocation-free just by recompiling.

---

## 4. stackalloc, ref structs, scoped and ref returns

### stackalloc

`stackalloc T[n]` allocates `n` elements on the current stack frame. The memory is freed automatically when the method returns, costs nothing for the GC, and is very fast. Assign it to a `Span<T>` to use it safely (no `unsafe` needed).

```csharp
// file: stackalloc.cs
Console.WriteLine(FormatOrderId(42));
Console.WriteLine(FormatOrderId(1_234_567));
Console.WriteLine(Reverse("stackalloc"));

static string FormatOrderId(int id)
{
    Span<char> buffer = stackalloc char[16];             // small, fixed upper bound: safe on the stack
    "ORD-".CopyTo(buffer);
    id.TryFormat(buffer[4..], out int written, "D7");    // writes digits straight into the buffer
    return new string(buffer[..(4 + written)]);         // one allocation: the result
}

static string Reverse(string s)
{
    // Pattern for variable sizes: stack for small inputs, heap (or a pool) for large ones.
    const int StackLimit = 256;
    Span<char> chars = s.Length <= StackLimit ? stackalloc char[StackLimit] : new char[s.Length];
    chars = chars[..s.Length];
    s.CopyTo(chars);
    chars.Reverse();
    return new string(chars);
}
```

```console
$ dotnet run stackalloc.cs
ORD-0000042
ORD-1234567
collakcats
```

Rules:

- **Never `stackalloc` a size controlled by input** without an upper bound. The default thread stack is 1.5 MB on Linux (1 MB for the main thread on Windows) and overflowing it kills the process with no exception you can catch. Keep stack buffers to a few hundred bytes or a few KB; above that, rent from `ArrayPool` ([section 5](#5-pooling-arraypool-memorypool-and-objectpool)).
- Avoid `stackalloc` inside loops: each iteration grows the frame until the method returns.
- By default the memory is zeroed (the `SkipLocalsInit` attribute removes the zeroing for speed in hot code; then you must write before you read).

### Inline arrays (C# 12)

A struct marked `[InlineArray(n)]` contains `n` elements of one field type laid out contiguously, like a fixed-size C array, but safe and usable as a span. Useful for small fixed buffers inside other structs.

```csharp
// file: inlinearray.cs
using System.Diagnostics.CodeAnalysis;
using System.Runtime.CompilerServices;

var recent = new RecentPrices();
foreach (var p in new[] { 10m, 11m, 12m, 13m, 14m, 15m }) recent.Add(p);
Console.WriteLine($"last 4 prices: {string.Join(", ", recent.AsSpan().ToArray())}, size of struct: {Unsafe.SizeOf<RecentPrices>()} bytes");

[InlineArray(4)]
struct Buffer4<T> { private T _element0; }       // exactly one field: the element type

struct RecentPrices
{
    private Buffer4<decimal> _items;               // 4 decimals stored inline, no array object
    private int _count;
    public void Add(decimal price)
    {
        Span<decimal> items = _items;              // an inline array converts to Span<T>
        if (_count == 4) { items[1..].CopyTo(items); _count = 3; }
        items[_count++] = price;
    }
    // A struct method may not return a reference into 'this' unless it says so explicitly:
    [UnscopedRef] public ReadOnlySpan<decimal> AsSpan() => ((ReadOnlySpan<decimal>)_items)[.._count];
}
```

Without `[UnscopedRef]` this does not compile: `error CS8170: Struct members cannot return 'this' or other instance members by reference`. A struct's `this` is a reference to wherever the struct lives (perhaps a local on the stack), so by default the compiler forbids returning spans into it; the attribute moves that responsibility to the caller, who must not keep the span longer than the struct.

```console
$ dotnet run inlinearray.cs
last 4 prices: 12, 13, 14, 15, size of struct: 72 bytes
```

### Your own ref structs, ref fields and scoped

You can declare `ref struct` types yourself, typically small parsers or writers that wrap a span. Since C# 11 a ref struct can have **`ref` fields** (a reference to a variable, not a copy), which is how `Span<T>` itself is written in C#.

```csharp
// file: refstruct.cs
var reader = new FieldReader("SKU-9;3;12.50");
while (reader.TryRead(out ReadOnlySpan<char> field))
    Console.WriteLine($"field: {field}");

int counter = 0;
var inc = new Incrementer(ref counter);
inc.Bump(); inc.Bump();
Console.WriteLine($"counter = {counter}");       // the ref field wrote to our local

// A tiny tokenizer over a span: never allocates.
ref struct FieldReader(ReadOnlySpan<char> text)
{
    private ReadOnlySpan<char> _rest = text;

    public bool TryRead(out ReadOnlySpan<char> field)
    {
        if (_rest.IsEmpty) { field = default; return false; }
        int i = _rest.IndexOf(';');
        field = i < 0 ? _rest : _rest[..i];
        _rest = i < 0 ? default : _rest[(i + 1)..];
        return true;
    }
}

ref struct Incrementer(ref int target)
{
    private ref int _target = ref target;          // C# 11 ref field
    public void Bump() => _target++;
}
```

```console
$ dotnet run refstruct.cs
field: SKU-9
field: 3
field: 12.50
counter = 2
```

**`scoped`** tells the compiler that a `ref` or span parameter (or local) does not escape the method. That lets callers pass stack memory where the compiler would otherwise refuse, because it cannot prove the method does not store it:

```csharp
ref struct Writer
{
    private Span<byte> _buffer;
    // Without 'scoped', the compiler assumes 'data' might be stored in _buffer (same "ref safe context"),
    // so calling w.Write(stackalloc byte[4]) on a Writer over a heap buffer would be an error.
    public void Write(scoped ReadOnlySpan<byte> data) { /* copy data into _buffer, never store it */ }
}
```

Removing `scoped` from that parameter and calling `writer.Write(stackalloc byte[4])` fails with errors CS8350 ("This combination of arguments ... is disallowed because it may expose variables referenced by parameter 'data' outside of their declaration scope") and CS8353 (checked with the .NET 11 SDK). The C# compiler tracks a *safe context* for every ref-like value: whether it may escape to the caller or only live in the current method. Errors such as CS8352 ("cannot use variable in this context because it may expose referenced variables outside of their declaration scope") come from this analysis; `scoped` and `[UnscopedRef]` are how you adjust it.

### ref struct generics and interfaces (C# 13)

C# 13 allows ref structs to implement interfaces, and generic methods/types can accept ref structs with the `allows ref struct` anti-constraint. The BCL uses it, for example, so that `IEnumerable<T>`-like patterns and `Func<...>` delegates can work over spans.

```csharp
// file: allowsrefstruct.cs
Console.WriteLine(Measure(new SpanBox("hello".AsSpan())));
Console.WriteLine(Measure(new TextBox("a normal class")));

// T may be a ref struct; the method body must then follow ref struct rules (no boxing, no fields of type T in classes).
static int Measure<T>(T item) where T : IHasLength, allows ref struct => item.Length;

interface IHasLength { int Length { get; } }

ref struct SpanBox(ReadOnlySpan<char> s) : IHasLength       // C# 13: ref structs can implement interfaces
{
    private ReadOnlySpan<char> _s = s;
    public int Length => _s.Length;
}

class TextBox(string s) : IHasLength                         // ordinary types still work
{
    public int Length => s.Length;
}
```

```console
$ dotnet run allowsrefstruct.cs
5
14
```

### ref returns and ref locals

A method can return a **reference** to a storage location instead of a copy. The caller can then read or write the original element in place, which matters for large structs and for updating values inside collections without a second lookup.

```csharp
// file: refreturns.cs
using System.Runtime.InteropServices;

var stock = new int[] { 5, 0, 7 };
ref int slot = ref FindFirstEmpty(stock);       // ref local: an alias of stock[1]
slot = 99;
Console.WriteLine(string.Join(",", stock));

// Update dictionary values in place: one hash lookup instead of two.
var counts = new Dictionary<string, int>();
foreach (var word in "a b a c b a".Split(' '))
{
    ref int count = ref CollectionsMarshal.GetValueRefOrAddDefault(counts, word, out bool existed);
    count++;                                    // writes directly into the dictionary's entry
}
Console.WriteLine(string.Join(", ", counts.Select(kv => $"{kv.Key}={kv.Value}")));

// ref readonly: pass a large struct without copying it and without allowing writes
var big = new Matrix4(1, 2, 3, 4);
Console.WriteLine(Trace(in big));

static ref int FindFirstEmpty(int[] items)
{
    for (int i = 0; i < items.Length; i++)
        if (items[i] == 0) return ref items[i];
    throw new InvalidOperationException("full");
}

static float Trace(ref readonly Matrix4 m) => m.M11 + m.M22 + m.M33 + m.M44;

readonly record struct Matrix4(float M11, float M22, float M33, float M44);
```

```console
$ dotnet run refreturns.cs
5,99,7
a=3, b=2, c=1
10
```

`in` and `ref readonly` parameters pass by reference without allowing modification. Use them for **large readonly structs** (more than about 16-24 bytes) in hot paths. For small structs, or non-readonly structs, plain by-value is often as fast or faster: calling a non-readonly member on an `in` parameter forces the compiler to make a *defensive copy*.

---

## 5. Pooling: ArrayPool, MemoryPool and ObjectPool

Allocating big buffers repeatedly is expensive twice: once to allocate (and zero) the memory, and again when the GC has to collect it. Buffers of 85,000 bytes or more go to the Large Object Heap, which is only collected with Gen 2 ([section 8](#8-the-garbage-collector-in-depth)). A **pool** keeps buffers and hands them out again.

### ArrayPool&lt;T&gt;

```csharp
// file: arraypool.cs
using System.Buffers;

// Rent may return a LARGER array than requested: always track the length you asked for.
byte[] buffer = ArrayPool<byte>.Shared.Rent(1000);
Console.WriteLine($"asked for 1000, got {buffer.Length}");
try
{
    Span<byte> used = buffer.AsSpan(0, 1000);           // work only with the part you asked for
    used.Fill(0xAB);
}
finally
{
    ArrayPool<byte>.Shared.Return(buffer);               // always return, even on exceptions
}

byte[] again = ArrayPool<byte>.Shared.Rent(1000);
Console.WriteLine($"same array handed out again: {ReferenceEquals(buffer, again)}");
Console.WriteLine($"old contents still there (pool does not clear by default): {again[0]:X2}");
ArrayPool<byte>.Shared.Return(again, clearArray: true);   // clear if it held sensitive data

// Allocation comparison over many iterations
long before = GC.GetAllocatedBytesForCurrentThread();
for (int i = 0; i < 1000; i++) { var b = new byte[64 * 1024]; b[0] = 1; }
Console.WriteLine($"new byte[64 KB] x1000: {(GC.GetAllocatedBytesForCurrentThread() - before) / 1024 / 1024} MB allocated");

before = GC.GetAllocatedBytesForCurrentThread();
for (int i = 0; i < 1000; i++)
{
    var b = ArrayPool<byte>.Shared.Rent(64 * 1024); b[0] = 1;
    ArrayPool<byte>.Shared.Return(b);
}
Console.WriteLine($"ArrayPool Rent/Return x1000: {GC.GetAllocatedBytesForCurrentThread() - before} bytes allocated");
```

```console
$ dotnet run -c Release arraypool.cs
asked for 1000, got 1024
same array handed out again: True
old contents still there (pool does not clear by default): AB
new byte[64 KB] x1000: 62 MB allocated
ArrayPool Rent/Return x1000: 65560 bytes allocated
```

Pool rules, each of which causes real bugs when broken:

- **Return exactly once**, and never use the array after returning it: another caller may already own it. Returning twice puts the same array in the pool twice and two callers will share it.
- **Do not assume the size or contents**: `Rent(1000)` returns at least 1000 elements (power-of-two buckets), with whatever data the previous user left.
- `ArrayPool<T>.Shared` is thread-safe and tuned for typical sizes (up to about 1 GB of elements per array). `ArrayPool<T>.Create(maxArrayLength, maxArraysPerBucket)` makes a private pool.
- Pair rent/return in `try`/`finally`, or wrap them in a small `IDisposable` struct.

### MemoryPool&lt;T&gt; and IMemoryOwner&lt;T&gt;

`MemoryPool<T>.Shared.Rent(size)` returns an `IMemoryOwner<T>`: a disposable owner of a `Memory<T>`. Disposing returns the memory. It suits async code and APIs that transfer ownership (the receiver disposes).

```csharp
// file: memorypool.cs
using System.Buffers;

using (IMemoryOwner<byte> owner = MemoryPool<byte>.Shared.Rent(512))
{
    Memory<byte> memory = owner.Memory[..512];       // may be larger: slice to what you need
    int written = await FillAsync(memory);
    Console.WriteLine($"filled {written} bytes, first = {memory.Span[0]}");
}                                                    // returned to the pool here

static async Task<int> FillAsync(Memory<byte> target)
{
    await Task.Yield();
    target.Span.Fill(7);
    return target.Length;
}
```

```console
$ dotnet run memorypool.cs
filled 512 bytes, first = 7
```

### ObjectPool&lt;T&gt;

For expensive *objects* (a `StringBuilder` with a large buffer, a parser with big internal tables, a serializer), `Microsoft.Extensions.ObjectPool` provides `ObjectPool<T>` with a *policy* that says how to create and reset objects. ASP.NET Core uses it internally; register it via DI with `AddSingleton<ObjectPoolProvider, DefaultObjectPoolProvider>()`.

```csharp
// file: objectpool.cs
#:package Microsoft.Extensions.ObjectPool@11.0.0
using System.Text;
using Microsoft.Extensions.ObjectPool;

var provider = new DefaultObjectPoolProvider();
ObjectPool<StringBuilder> pool = provider.CreateStringBuilderPool(initialCapacity: 256, maximumRetainedCapacity: 4096);

string Render(int orderId, decimal total)
{
    StringBuilder sb = pool.Get();
    try
    {
        return sb.Append("Order ").Append(orderId).Append(": ").Append(total.ToString("0.00")).ToString();
    }
    finally
    {
        pool.Return(sb);                 // the policy clears it; oversized builders are dropped
    }
}

Console.WriteLine(Render(1, 10m));
Console.WriteLine(Render(2, 99.5m));

// Custom policy for your own type
ObjectPool<Parser> parsers = provider.Create(new ParserPolicy());
var p1 = parsers.Get(); parsers.Return(p1);
var p2 = parsers.Get();
Console.WriteLine($"parser reused: {ReferenceEquals(p1, p2)}, created: {Parser.Created}");

class Parser { public static int Created; public Parser() => Created++; public List<string> Tokens { get; } = new(1024); }

class ParserPolicy : PooledObjectPolicy<Parser>
{
    public override Parser Create() => new();
    public override bool Return(Parser obj) { obj.Tokens.Clear(); return true; }   // false = drop it
}
```

```console
$ dotnet run objectpool.cs
Order 1: 10.00
Order 2: 99.50
parser reused: True, created: 1
```

Pool only what is measurably expensive. Pooling small, short-lived objects is usually *slower* than allocating them: Gen 0 allocation is a pointer bump, and a pool adds synchronization and makes objects live long enough to be promoted to older generations. `RecyclableMemoryStream` (the `Microsoft.IO.RecyclableMemoryStream` package) is the pooled replacement for `MemoryStream` in services that create many large streams.

---

## 6. Avoiding string and collection allocations

Strings are immutable, so every transformation creates a new one. In hot paths (logging, serialization, request parsing), these allocations add up. The tools below remove them.

### string.Create

`string.Create(length, state, action)` allocates the final string once and lets you write its characters directly, with no intermediate buffer:

```csharp
// file: stringcreate.cs
Console.WriteLine(MaskCard("4111111111111111"));
Console.WriteLine(OrderKey(2026, 42));

static string MaskCard(string number) =>
    string.Create(number.Length, number, static (span, n) =>   // static lambda: no closure allocation
    {
        span.Fill('*');
        n.AsSpan(n.Length - 4).CopyTo(span[^4..]);
    });

static string OrderKey(int year, int seq) =>
    string.Create(14, (year, seq), static (span, s) =>
    {
        "ORD-".CopyTo(span);
        s.year.TryFormat(span[4..], out _);
        span[8] = '-';
        s.seq.TryFormat(span[9..], out _, "D5");
    });
```

```console
$ dotnet run stringcreate.cs
************1111
ORD-2026-00042
```

### Interpolated string handlers

Since C# 10, `$"..."` is not compiled to `string.Format`. The compiler calls an **interpolated string handler** that appends each part directly into a buffer, with no boxing of value types and no format string parsing. You can write handlers for your own APIs, for example a logger that **does not even build the string** when the log level is disabled (this is how `Debug.Assert` and `ILogger` source generators avoid work).

```csharp
// file: interpolationhandler.cs
using System.Runtime.CompilerServices;
using System.Text;

var log = new TinyLogger { MinLevel = 2 };
int expensiveCalls = 0;
string Expensive() { expensiveCalls++; return "details"; }

log.Log(1, $"debug: {Expensive()}");     // level 1 < 2: handler says "skip", Expensive() never runs
log.Log(3, $"error: {Expensive()} code={42}");
Console.WriteLine($"Expensive() was called {expensiveCalls} time(s)");

// Formatting straight into a span, no string at all:
Span<char> dest = stackalloc char[32];
bool ok = dest.TryWrite($"total={19.99m:0.00};qty={3}", out int written);
Console.WriteLine($"{ok}: {dest[..written]}");

class TinyLogger
{
    public int MinLevel;
    public void Log(int level, [InterpolatedStringHandlerArgument("", "level")] LogHandler message)
    {
        if (message.Enabled) Console.WriteLine($"[{level}] {message.ToStringAndClear()}");
    }
}

[InterpolatedStringHandler]
ref struct LogHandler
{
    private StringBuilder? _sb;
    public bool Enabled { get; }

    // The compiler passes literalLength/formattedCount plus the arguments named in the attribute.
    // The 'out bool shouldAppend' parameter lets the handler skip evaluating every hole.
    public LogHandler(int literalLength, int formattedCount, TinyLogger logger, int level, out bool shouldAppend)
    {
        Enabled = shouldAppend = level >= logger.MinLevel;
        _sb = Enabled ? new StringBuilder(literalLength) : null;
    }
    public void AppendLiteral(string s) => _sb!.Append(s);
    public void AppendFormatted<T>(T value) => _sb!.Append(value);
    public string ToStringAndClear() => _sb?.ToString() ?? "";
}
```

```console
$ dotnet run interpolationhandler.cs
[3] error: details code=42
Expensive() was called 1 time(s)
True: total=19.99;qty=3
```

### SearchValues: fast searching for sets of values

`SearchValues<T>` (.NET 8, string sets in .NET 9) precomputes the best search strategy (bitmaps, vectorized lookups, Aho-Corasick or Teddy for multiple strings) for a set of characters, bytes or strings. Create it once in a `static readonly` field and use it with `IndexOfAny`, `ContainsAny`, `IndexOfAnyExcept`.

```csharp
// file: searchvalues.cs
using System.Buffers;

Console.WriteLine(IsSafeSku("SKU-123_A"));
Console.WriteLine(IsSafeSku("SKU-123;DROP TABLE"));
Console.WriteLine(ContainsBannedWord("Please refund my order"));
Console.WriteLine(ContainsBannedWord("Great service"));

static bool IsSafeSku(string sku) => sku.AsSpan().IndexOfAnyExcept(Allowed.Chars) < 0;
static bool ContainsBannedWord(string text) => text.AsSpan().ContainsAny(Allowed.Words);

static class Allowed
{
    public static readonly SearchValues<char> Chars =
        SearchValues.Create("ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-_");
    public static readonly SearchValues<string> Words =
        SearchValues.Create(["refund", "chargeback", "lawyer"], StringComparison.OrdinalIgnoreCase);
}
```

```console
$ dotnet run searchvalues.cs
True
False
True
False
```

### Collections without hidden allocations

```csharp
// file: collections-perf.cs
using System.Collections.Frozen;
using System.Runtime.InteropServices;

// 1) Pre-size collections when you know the count: avoids repeated grow-and-copy
Console.WriteLine($"List<int>(1000) + 1000 Adds: {AllocatedBy(() => Fill(new List<int>(1000)))} bytes");
Console.WriteLine($"List<int>()     + 1000 Adds: {AllocatedBy(() => Fill(new List<int>()))} bytes (grows 4, 8, 16 ... 1024)");
var list = new List<int>(1000);
Fill(list);
long before;

// 2) CollectionsMarshal.AsSpan: iterate/modify a List<T>'s backing array without the enumerator
Span<int> span = CollectionsMarshal.AsSpan(list);
for (int i = 0; i < span.Length; i++) span[i] *= 2;
Console.WriteLine($"list[999] = {list[999]}");

// 3) Alternate lookup (.NET 9): look up string keys with a ReadOnlySpan<char>, no substring
var stock = new Dictionary<string, int> { ["SKU-1"] = 5, ["SKU-2"] = 0 };
var bySpan = stock.GetAlternateLookup<ReadOnlySpan<char>>();
ReadOnlySpan<char> line = "SKU-1;qty=3";
before = GC.GetAllocatedBytesForCurrentThread();
int qty = bySpan[line[..line.IndexOf(';')]];
Console.WriteLine($"looked up SKU-1 from a slice: {qty}, allocated {GC.GetAllocatedBytesForCurrentThread() - before} bytes");

// 4) Frozen collections: build once, read fast forever
FrozenDictionary<string, decimal> prices = new Dictionary<string, decimal> { ["SKU-1"] = 9.99m, ["SKU-2"] = 4.5m }
    .ToFrozenDictionary(StringComparer.Ordinal);
Console.WriteLine($"frozen lookup: {prices["SKU-2"]}");

static void Fill(List<int> target) { for (int i = 0; i < 1000; i++) target.Add(i); }

static long AllocatedBy(Action action)
{
    action();                                                   // first run: JIT and type loading allocate too
    long start = GC.GetAllocatedBytesForCurrentThread();
    action();
    return GC.GetAllocatedBytesForCurrentThread() - start;
}
```

```console
$ dotnet run -c Release collections-perf.cs
List<int>(1000) + 1000 Adds: 4056 bytes
List<int>()     + 1000 Adds: 8424 bytes (grows 4, 8, 16 ... 1024)
list[999] = 1998
looked up SKU-1 from a slice: 5, allocated 0 bytes
frozen lookup: 4.5
```

Other allocation sources worth knowing:

| Hidden allocation | Avoid with |
|---|---|
| LINQ in a hot loop (iterators, delegates, closures) | a plain loop; or keep LINQ but out of the hot path |
| Lambda capturing a local (closure object + delegate) | `static` lambdas with a state argument (`GetOrAdd(key, static (k, s) => ..., state)`) |
| `foreach` over an interface (`IEnumerable<T>`) | `foreach` over the concrete type (struct enumerator), `CollectionsMarshal.AsSpan` |
| `params object[]` (old `string.Format`, `Console.WriteLine(fmt, a, b)`) | interpolation, `params ReadOnlySpan<T>` overloads |
| `ToString()` then parse/concatenate | `TryFormat` into a span, `ISpanFormattable`, `IUtf8SpanFormattable` |
| `Encoding.UTF8.GetBytes(string)` for constants | UTF-8 literals: `"OK"u8` is a `ReadOnlySpan<byte>` stored in the binary |
| Enum `ToString()`, `HasFlag` (older runtimes) | source-generated lookup ([section 11](#11-source-generators)) or switch |
| `async` method that completes synchronously with `Task<T>` | `ValueTask<T>` ([guide 03](03-async-and-concurrency.md)) |

---

## 7. Structs, classes and boxing

### Value types versus reference types

A **class** instance lives on the heap; variables hold a reference (8 bytes on 64-bit) to it. Every instance has an object header and a method-table pointer (16 bytes of overhead on 64-bit) and is managed by the GC. A **struct** is stored inline: in a local variable (on the stack or in registers), inside the array that contains it, or inside the object that has it as a field. No header, no GC tracking of its own.

```csharp
// file: struct-vs-class.cs
using System.Runtime.CompilerServices;

const int N = 1_000_000;
long before = GC.GetAllocatedBytesForCurrentThread();
var classes = new PointClass[N];
for (int i = 0; i < N; i++) classes[i] = new PointClass(i, i);
long classBytes = GC.GetAllocatedBytesForCurrentThread() - before;

before = GC.GetAllocatedBytesForCurrentThread();
var structs = new PointStruct[N];
for (int i = 0; i < N; i++) structs[i] = new PointStruct(i, i);
long structBytes = GC.GetAllocatedBytesForCurrentThread() - before;

Console.WriteLine($"1M class points:  {classBytes / 1_000_000.0:0.0} MB  (array of references + 1M objects)");
Console.WriteLine($"1M struct points: {structBytes / 1_000_000.0:0.0} MB  (one array, values inline)");
Console.WriteLine($"Unsafe.SizeOf<PointStruct>() = {Unsafe.SizeOf<PointStruct>()} bytes");

sealed class PointClass(double x, double y) { public double X = x, Y = y; }
readonly record struct PointStruct(double X, double Y);
```

```console
$ dotnet run -c Release struct-vs-class.cs
1M class points:  40.0 MB  (array of references + 1M objects)
1M struct points: 16.0 MB  (one array, values inline)
Unsafe.SizeOf<PointStruct>() = 16 bytes
```

40 MB versus 16 MB (each class instance costs 16 bytes of header and method-table pointer plus 16 bytes of data, plus an 8-byte reference in the array), and more importantly one object instead of a million for the GC to trace. Arrays of structs are also contiguous in memory, which is much friendlier to CPU caches than following a million references.

When to choose a struct:

- small (rule of thumb: up to 16-24 bytes), logically a single value (a point, a money amount, a key, a range);
- immutable (`readonly struct` or `readonly record struct`);
- not boxed frequently (see below).

Large structs are copied on every assignment and method call, which can be slower than passing a reference. Mutable structs cause subtle bugs (modifying a copy instead of the original), so make structs `readonly` unless you have a specific reason.

### Boxing

**Boxing** converts a value type to `object` or to an interface it implements: the runtime allocates a heap object and copies the value into it. **Unboxing** copies it back. Boxing happens silently in many places:

```csharp
// file: boxing.cs
using System.Collections;

var arrayList = new ArrayList();
var list = new List<int>();
int i = 1, j = 2;

Measure("int to object", () => { object o = 42; return o; });
Measure("struct to interface", () => { IComparable<int> c = 42; return c; });
Measure("ArrayList.Add(int) (non-generic)", () => { arrayList.Add(1); arrayList.Clear(); return 0; });
Measure("List<int>.Add(int) (generic)", () => { list.Add(1); list.Clear(); return 0; });
Measure("string.Format(\"{0}{1}\", i, j)", () => string.Format("{0}{1}", i, j));
Measure("$\"{i}{j}\" (interpolation handler)", () => $"{i}{j}");
Measure("Equals(object) on a struct w/o IEquatable", () => new NoEquatable(1).Equals(new NoEquatable(1)));
Measure("EqualityComparer<T>.Default, IEquatable<T>", () => EqualityComparer<WithEquatable>.Default.Equals(new(1), new(1)));
Measure("generic method with constraint", () => IsGreater(5, 3));

// Generic helper: the result is stored as T, so the helper itself never boxes.
static void Measure<T>(string label, Func<T> action)
{
    Sink<T>.Value = action();                               // warm up (JIT, caches)
    long before = GC.GetAllocatedBytesForCurrentThread();
    for (int n = 0; n < 1000; n++) Sink<T>.Value = action();
    long perCall = (GC.GetAllocatedBytesForCurrentThread() - before) / 1000;
    Console.WriteLine($"{label,-45} {perCall,3} bytes/call");
}

static bool IsGreater<T>(T a, T b) where T : IComparable<T> => a.CompareTo(b) > 0;

static class Sink<T> { public static T? Value; }
struct NoEquatable(int v) { public int V = v; }
readonly struct WithEquatable(int v) : IEquatable<WithEquatable>
{
    public readonly int V = v;
    public bool Equals(WithEquatable other) => V == other.V;
}
```

```console
$ dotnet run -c Release boxing.cs
int to object                                  24 bytes/call
struct to interface                            24 bytes/call
ArrayList.Add(int) (non-generic)               24 bytes/call
List<int>.Add(int) (generic)                    0 bytes/call
string.Format("{0}{1}", i, j)                  80 bytes/call
$"{i}{j}" (interpolation handler)              32 bytes/call
Equals(object) on a struct w/o IEquatable      48 bytes/call
EqualityComparer<T>.Default, IEquatable<T>      0 bytes/call
generic method with constraint                  0 bytes/call
```

How to avoid boxing:

- Use generic collections and generic methods with constraints (`where T : IComparable<T>`): the JIT compiles a specialized version for each value type and calls the method directly.
- Implement `IEquatable<T>` on structs used as dictionary keys or in `Contains`/`IndexOf`; override `GetHashCode` (or use `record struct`, which does both).
- Avoid `object`-typed APIs (`ArrayList`, `Hashtable`, `string.Format` with value types) in hot code.
- Enums: `HasFlag` and `Enum.Equals` used to box; on current runtimes `HasFlag` is a JIT intrinsic, but `Enum.ToString()` still allocates and uses reflection metadata.

---

## 8. The garbage collector in depth

The .NET garbage collector (GC) is a **generational, compacting, tracing** collector. It finds live objects by following references from *roots* (static fields, local variables on thread stacks, CPU registers, GC handles), frees everything else, and compacts the survivors to remove holes.

### Generations

Most objects die young (a request's temporary strings, LINQ iterators). The GC exploits this by dividing the heap into generations and collecting young objects much more often:

| Generation | Contains | Collected |
|---|---|---|
| **Gen 0** | newly allocated objects | very often (every few MB of allocation); cheap |
| **Gen 1** | objects that survived one Gen 0 collection | a buffer between young and old |
| **Gen 2** | long-lived objects (caches, singletons, static data) | rarely; a *full* collection |
| **LOH** (Large Object Heap) | objects ≥ 85,000 bytes (mostly big arrays) | only with Gen 2; not compacted by default |
| **POH** (Pinned Object Heap, .NET 5+) | objects allocated as pinned (`GC.AllocateArray(..., pinned: true)`) | only with Gen 2; never moved |

```csharp
// file: generations.cs
var survivor = new object();
Console.WriteLine($"new object:              gen {GC.GetGeneration(survivor)}");
GC.Collect(0);
Console.WriteLine($"after one Gen0 GC:       gen {GC.GetGeneration(survivor)}");
GC.Collect(1);
Console.WriteLine($"after a Gen1 GC:         gen {GC.GetGeneration(survivor)}");

var small = new byte[84_000];
var large = new byte[85_000];                       // >= 85,000 bytes: Large Object Heap
var pinned = GC.AllocateArray<byte>(1_000, pinned: true);
Console.WriteLine($"byte[84,000]:            gen {GC.GetGeneration(small)}");
Console.WriteLine($"byte[85,000] (LOH):      gen {GC.GetGeneration(large)}  (LOH objects report generation 2)");
Console.WriteLine($"pinned array (POH):      gen {GC.GetGeneration(pinned)}");

int gen0 = GC.CollectionCount(0);
for (int i = 0; i < 100_000; i++) Sink.Last = new byte[1_000];   // 100 MB of short-lived garbage
Console.WriteLine($"Gen0 collections caused by 100 MB of temporary arrays: more than 10 = {GC.CollectionCount(0) - gen0 > 10}");
GC.KeepAlive(survivor);

// Storing into a static field makes each array "escape"; see the note below.
static class Sink { public static object? Last; }
```

```console
$ dotnet run -c Release generations.cs
new object:              gen 0
after one Gen0 GC:       gen 1
after a Gen1 GC:         gen 2
byte[84,000]:            gen 0
byte[85,000] (LOH):      gen 2  (LOH objects report generation 2)
pinned array (POH):      gen 2
Gen0 collections caused by 100 MB of temporary arrays: more than 10 = True
```

Why the `Sink` field? The first version of this example wrote `_ = new byte[1_000];` and reported **no** Gen 0 collections in a Release build: the JIT saw that the arrays were never used and did not allocate them on the heap at all (escape analysis, [section 9](#9-the-jit-tiered-compilation-dynamic-pgo-and-readytorun)). Benchmarks and GC experiments must make their allocations observable, or the optimizer removes them.

What makes the GC expensive is not how much you allocate, but how much **survives**: a Gen 0 collection only has to trace and copy *live* young objects. Code that allocates many objects which then live a medium time (long enough to be promoted to Gen 1/Gen 2, then die) causes the costly full collections. This "mid-life crisis" is typical of caches without limits and of pooled objects held too long.

### How a collection works, and pauses

1. **Suspend** managed threads at safe points (for blocking collections).
2. **Mark**: trace from the roots and mark reachable objects.
3. **Plan/sweep/compact**: decide whether to compact; move survivors together and update references, or build free lists.
4. **Resume** threads.

Gen 0 and Gen 1 collections are always blocking, but short (often well under a millisecond). Gen 2 collections can run as **background GC**: most of the marking happens concurrently with your threads, with only short pauses at the start and end, and Gen 0/1 collections can still happen during a background Gen 2.

Since .NET 7 the heap is organized in **regions** (small, independently managed blocks) instead of large contiguous segments, which makes it easier to return memory to the OS and to move memory between generations.

### Workstation versus Server GC, and DATAS

| Mode | Heaps | Typical use | Enable |
|---|---|---|---|
| **Workstation** (default for console/desktop apps) | 1 | client apps, small services, containers with little CPU | default |
| **Server** (default for ASP.NET Core apps) | one per core (with DATAS: starts at 1 and adapts) | high-throughput services | `<ServerGarbageCollector>true</ServerGarbageCollector>`, `DOTNET_gcServer=1` |
| **Concurrent / background** | (applies to both) | on by default; Gen 2 runs in the background | `<ConcurrentGarbageCollection>false</ConcurrentGarbageCollection>` to disable |

**DATAS** (*Dynamic Adaptation To Application Sizes*) is enabled by default with Server GC since .NET 9. Classic Server GC creates one heap per core and grows memory generously for throughput; on a 64-core machine a small service could use gigabytes. DATAS starts with fewer heaps and adds or removes heaps and adjusts Gen 0 budgets based on the actual load, so memory follows the working set. Disable it (`<GarbageCollectionAdaptationMode>0</GarbageCollectionAdaptationMode>` or `DOTNET_GCDynamicAdaptationMode=0`) only when you have measured that maximum throughput matters more than memory.

`GC.GetConfigurationVariables()` (.NET 7+) shows the effective settings:

```csharp
// file: gcconfig.cs
using System.Runtime;

var config = GC.GetConfigurationVariables();
Console.WriteLine($"Server GC:     {GCSettings.IsServerGC}");
Console.WriteLine($"Concurrent GC: {config["ConcurrentGC"]}");
Console.WriteLine($"Heap count:    {config["HeapCount"]}");
Console.WriteLine($"DATAS mode:    {config["GCDynamicAdaptationMode"]}");
Console.WriteLine($"Latency mode:  {GCSettings.LatencyMode}");
```

```console
$ dotnet run -c Release gcconfig.cs
Server GC:     False
Concurrent GC: True
Heap count:    1
DATAS mode:    1
Latency mode:  Interactive
$ DOTNET_gcServer=1 dotnet run -c Release gcconfig.cs
Server GC:     True
Concurrent GC: True
Heap count:    12
DATAS mode:    1
Latency mode:  Interactive
$ DOTNET_gcServer=1 DOTNET_GCDynamicAdaptationMode=0 dotnet run -c Release gcconfig.cs
Server GC:     True
Concurrent GC: True
Heap count:    12
DATAS mode:    0
Latency mode:  Interactive
```

The reported `HeapCount` with Server GC is the *maximum*; with DATAS the number of heaps actually in use changes at run time (12 is the number of logical processors on the test machine).

### GC settings you may need

Settings go in the project file (as MSBuild properties, copied to `runtimeconfig.json`), in `runtimeconfig.template.json`, or in environment variables (`DOTNET_` prefix, hexadecimal values for numbers).

| Setting | MSBuild / runtimeconfig | Env var | Purpose |
|---|---|---|---|
| Server GC | `ServerGarbageCollector` / `System.GC.Server` | `DOTNET_gcServer=1` | throughput on multi-core servers |
| Concurrent GC | `ConcurrentGarbageCollection` / `System.GC.Concurrent` | `DOTNET_gcConcurrent=0` | disable background GC |
| DATAS | `GarbageCollectionAdaptationMode` / `System.GC.DynamicAdaptationMode` | `DOTNET_GCDynamicAdaptationMode=0` | turn adaptation off |
| Heap limit | `System.GC.HeapHardLimit` / `HeapHardLimitPercent` | `DOTNET_GCHeapHardLimit=0x...` | cap the managed heap (containers set it to 75 % of the memory limit by default) |
| Heap count | `System.GC.HeapCount` | `DOTNET_GCHeapCount` | fewer server heaps |
| Conserve memory | `System.GC.ConserveMemory` (0-9) | `DOTNET_GCConserveMemory` | compact the LOH more aggressively to reduce fragmentation |
| Retain VM | `System.GC.RetainVM` | `DOTNET_GCRetainVM=1` | keep freed memory instead of returning it to the OS |
| LOH threshold | `System.GC.LOHThreshold` | `DOTNET_GCLOHThreshold` | raise the 85,000-byte limit |

In containers the runtime reads the cgroup CPU and memory limits: the number of heaps follows the CPU limit and the default heap hard limit is 75 % of the memory limit. A frequent production problem is a service that is OOM-killed because the memory limit leaves no room for native memory; set realistic limits and watch the working set, not only the managed heap.

### GC.GetGCMemoryInfo: what the last collections did

```csharp
// file: gcmemoryinfo.cs
var cache = new List<byte[]>();
for (int i = 0; i < 200; i++)
{
    cache.Add(new byte[50_000]);                         // kept: survives into Gen 2
    for (int j = 0; j < 100; j++) Sink.Last = new byte[1_000];   // garbage
}
GC.Collect();

GCMemoryInfo info = GC.GetGCMemoryInfo(GCKind.Any);
Console.WriteLine($"last GC: generation {info.Generation}, concurrent (background) {info.Concurrent}, index {info.Index}");
Console.WriteLine($"heap size after GC:   {info.HeapSizeBytes / 1024 / 1024} MB (expected about 10 MB live)");
Console.WriteLine($"promoted bytes:       {info.PromotedBytes / 1024 / 1024} MB");
Console.WriteLine($"pause count recorded: {info.PauseDurations.Length}, pause time: {info.PauseDurations[0].TotalMilliseconds:0.000} ms");
Console.WriteLine($"generation sizes after: {string.Join(", ", info.GenerationInfo.ToArray().Select((g, n) => $"{GenName(n)}={g.SizeAfterBytes / 1024} KB"))}");
Console.WriteLine($"total allocated so far: more than 25 MB = {GC.GetTotalAllocatedBytes() > 25_000_000}");
Console.WriteLine($"total pause time: {GC.GetTotalPauseDuration().TotalMilliseconds:0.0} ms");

static string GenName(int n) => n switch { 0 => "gen0", 1 => "gen1", 2 => "gen2", 3 => "LOH", _ => "POH" };
GC.KeepAlive(cache);

static class Sink { public static object? Last; }
```

```console
$ dotnet run -c Release gcmemoryinfo.cs
last GC: generation 2, concurrent (background) False, index <any>
heap size after GC:   <any> MB (expected about 10 MB live)
promoted bytes:       <any> MB
pause count recorded: 2, pause time: <any> ms
generation sizes after: gen0=0 KB, gen1=<any> KB, gen2=<any> KB, LOH=0 KB, POH=<any> KB
total allocated so far: more than 25 MB = True
total pause time: <any> ms
```

`GC.GetGCMemoryInfo` is cheap enough to export periodically as a metric; `GC.GetTotalPauseDuration()` (.NET 7+) gives the total time the app spent paused by the GC, the best single number for "how much is the GC costing me".

### Latency modes and no-GC regions

```csharp
// file: latency.cs
using System.Runtime;

// SustainedLowLatency: avoid blocking Gen 2 collections while it is set (background GC still runs).
var old = GCSettings.LatencyMode;
GCSettings.LatencyMode = GCLatencyMode.SustainedLowLatency;
Console.WriteLine($"latency mode: {GCSettings.LatencyMode}");
GCSettings.LatencyMode = old;

// A no-GC region: pre-commit memory for a critical section that must not be interrupted by a GC.
int before = GC.CollectionCount(0);
if (GC.TryStartNoGCRegion(totalSize: 16 * 1024 * 1024))
{
    try
    {
        for (int i = 0; i < 10_000; i++) Sink.Last = new byte[1_000];    // 10 MB, inside the budget
    }
    finally
    {
        if (GCSettings.LatencyMode == GCLatencyMode.NoGCRegion) GC.EndNoGCRegion();
    }
}
Console.WriteLine($"collections since TryStartNoGCRegion was called: {GC.CollectionCount(0) - before}");

static class Sink { public static object? Last; }
```

```console
$ dotnet run -c Release latency.cs
latency mode: SustainedLowLatency
collections since TryStartNoGCRegion was called: 1
```

The one collection is not a failure: `TryStartNoGCRegion` itself performs a GC to make room for the requested budget, and then none happens while the region is active. These are niche tools (trading systems, games, audio). For services, the effective levers are: allocate less, keep fewer long-lived objects, and choose the right GC mode.

### Finalizers, IDisposable and weak references

- A **finalizer** (`~MyType()`) runs on the finalizer thread some time after the object becomes unreachable. Objects with finalizers survive at least one extra collection (they are kept alive until the finalizer has run), so they are expensive. Write a finalizer only in a class that directly owns an unmanaged resource, and usually use `SafeHandle` instead ([section 14](#14-pinvoke-and-libraryimport)).
- **`IDisposable`** is deterministic cleanup; call `GC.SuppressFinalize(this)` in `Dispose` when the class has a finalizer.
- `WeakReference<T>` lets you reference an object without keeping it alive (caches of re-creatable data). `ConditionalWeakTable<TKey,TValue>` attaches data to an object for exactly as long as that object lives.
- `GC.Collect()` in production code is almost always wrong: it promotes live objects to older generations and wastes CPU. Exceptions: tests, benchmarks, and after a known one-time phase (for example after loading a huge data set at startup) with `GCCollectionMode.Optimized` or `GCSettings.LargeObjectHeapCompactionMode = CompactOnce`.

### Allocation profiling

To find *where* allocations come from:

- **BenchmarkDotNet `[MemoryDiagnoser]`** for a method ([section 2](#2-benchmarkdotnet-in-depth)).
- **`GC.GetAllocatedBytesForCurrentThread()`** around a code region (used throughout this guide); `GC.GetTotalAllocatedBytes()` for the process.
- **`dotnet-trace collect --profile gc-verbose`** records `AllocationTick` events (a sample every ~100 KB allocated, with the type and stack) for PerfView or Visual Studio's allocation view.
- **`dotnet-gcdump`** snapshots what is *on* the heap now (types, counts, sizes, and who holds them): the tool for memory leaks.
- **Visual Studio's .NET Object Allocation Tracking** and **JetBrains dotMemory** for interactive analysis.

The following session uses `dotnet-gcdump` on an app that "leaks" through an unbounded static cache:

```csharp
// file: leak/leak.cs
// A service with an unbounded cache keyed by request id: memory grows forever.
File.WriteAllText("app.pid", Environment.ProcessId.ToString());
for (int i = 0; ; i++)
{
    ResponseCache.Items[$"request-{i}"] = new CachedResponse(new byte[1024], DateTime.UtcNow);
    if (i % 1000 == 0) Thread.Sleep(10);
}

record CachedResponse(byte[] Body, DateTime CreatedAt);
static class ResponseCache { public static readonly Dictionary<string, CachedResponse> Items = new(); }
```

```console
$ cd leak
$ dotnet new tool-manifest > /dev/null && dotnet tool install dotnet-gcdump --version 10.0.750501 > /dev/null && echo installed
installed
$ dotnet build leak.cs -v q -nologo > /dev/null && (dotnet run --no-build leak.cs > /dev/null 2>&1 &) ; sleep 4; dotnet gcdump collect -p $(cat app.pid) -o leak.gcdump > /dev/null && kill $(cat app.pid) && echo collected
collected
$ dotnet gcdump report leak.gcdump | grep -E "GC Heap bytes|Object Bytes|Entry<System.String,CachedResponse>|System.Byte\[\] \(Bytes > 1K\)|  CachedResponse|  System.String "
<any>  GC Heap bytes
   Object Bytes     Count  Type
     16,147,872         1  Entry<System.String,CachedResponse>[] (Bytes > 10M)  [System.Private.CoreLib.dll]
          1,048 <any>  System.Byte[] (Bytes > 1K)  [System.Private.CoreLib.dll]
             32 <any>  CachedResponse  [leak.dll]
             22 <any>  System.String  [System.Private.CoreLib.dll]
```

The report starts with the total heap size (hundreds of MB after four seconds), then lists types ordered by the size of a single object, with the number of instances: one huge `Entry<String,CachedResponse>[]` (the dictionary's storage, more than 10 MB), and hundreds of thousands of `byte[]` bodies, `CachedResponse` records and key strings. That points straight at the cache. A bounded cache (`MemoryCache` with a size limit, `HybridCache`, [guide 09](09-distributed-systems-and-aspire.md)) fixes it.

---

## 9. The JIT: tiered compilation, dynamic PGO and ReadyToRun

.NET compiles C# to **IL** (intermediate language). At run time the **JIT** (just-in-time compiler, RyuJIT) turns each method into machine code the first time it is called. Several mechanisms balance startup speed against peak performance:

| Mechanism | What it does |
|---|---|
| **Tier 0** | first compilation of a method: fast to produce, minimal optimization |
| **Call counting** | after 30 calls (and a 100 ms startup quiet period), a method is queued for re-compilation |
| **Tier 1** | fully optimized re-compilation in a background thread: inlining, loop optimizations, bounds-check elimination, devirtualization, escape analysis |
| **OSR** (on-stack replacement) | a long-running loop in Tier 0 code jumps into an optimized version *in the middle of the method* |
| **Dynamic PGO** (default since .NET 8) | Tier 0 code is instrumented to record which types and branches actually occur; Tier 1 uses that profile (e.g. *guarded devirtualization*: "this interface call is almost always `SqlOrderRepository`, so call it directly and inline it") |
| **ReadyToRun** (R2R) | precompiled native code stored in the assembly; used at startup instead of Tier 0, later replaced by Tier 1 for hot methods |
| **Native AOT** | everything compiled ahead of time; no JIT at all ([section 10](#10-native-aot-and-trimming)) |

### Seeing tiers and code with JitDisasm

The release runtime can print the code it generates: `DOTNET_JitDisasm=MethodName` (wildcards allowed) and `DOTNET_JitDisasmSummary=1` (one line per compiled method with its tier).

```csharp
// file: tiers.cs
using System.Runtime.CompilerServices;

for (int round = 0; round < 4; round++)
{
    int total = 0;
    for (int i = 0; i < 1_000; i++) total += Hot.Square(i);
    Thread.Sleep(150);                                // give the background Tier 1 compiler time
}
Console.WriteLine("done");

static class Hot
{
    [MethodImpl(MethodImplOptions.NoInlining)]        // keep it a separate method so we can watch it
    public static int Square(int x) => x * x;
}
```

```console
$ DOTNET_JitDisasmSummary=1 DOTNET_JitStdOutFile=jit.txt dotnet run -c Release tiers.cs && grep "Hot:Square" jit.txt
done
   2: JIT compiled Hot:Square(int) [Tier0, IL size=4, code size=26]
   3: JIT compiled Hot:Square(int) [Instrumented Tier0, IL size=4, code size=26]
   4: JIT compiled Hot:Square(int) [Tier1, IL size=4, code size=6]
$ DOTNET_JitDisasm=Square dotnet run -c Release tiers.cs | grep -E "^; (Assembly listing|Tier|optimized)|imul|ret"
; Assembly listing for method Hot:Square(int):int (Tier0)
; Tier0 code
       imul     eax, dword ptr [rbp-0x04]
       ret
; Assembly listing for method Hot:Square(int):int (Instrumented Tier0)
       imul     eax, dword ptr [rbp-0x04]
       ret
; Assembly listing for method Hot:Square(int):int (Tier1)
; Tier1 code
; optimized code
; optimized using Synthesized PGO
       imul     eax, edi
       ret
```

The same tiny method was compiled **three** times: plain Tier 0 at the first call; then, once it proved hot, an *instrumented* Tier 0 version that records a profile (the runtime instruments only methods that are hot, to keep startup cheap); and finally Tier 1, which uses that profile (`Synthesized PGO` here, because a method this simple has no branches or virtual calls to profile). The Tier 1 code works on registers (`imul eax, edi`) instead of stack slots (`dword ptr [rbp-0x04]`).

### Observing dynamic PGO with BenchmarkDotNet

Guarded devirtualization is easiest to see with an interface call in a loop. The benchmark runs twice, once with the default settings and once with `DOTNET_TieredPGO=0`:

```csharp
// file: bench/PgoBenchmarks.cs
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Configs;
using BenchmarkDotNet.Jobs;

[Config(typeof(PgoConfig))]
[HideColumns("Error", "StdDev", "RatioSD")]
public class PgoBenchmarks
{
    private readonly IDiscount[] _discounts = Enumerable.Range(0, 1024).Select(_ => (IDiscount)new TenPercent()).ToArray();

    [Benchmark]
    public decimal ApplyAll()
    {
        decimal total = 0;
        foreach (var d in _discounts) total += d.Apply(100m);     // interface call per item
        return total;
    }

    private class PgoConfig : ManualConfig
    {
        public PgoConfig()
        {
            AddJob(Job.ShortRun.WithId("PGO on (default)").AsBaseline());
            AddJob(Job.ShortRun.WithId("PGO off").WithEnvironmentVariable("DOTNET_TieredPGO", "0"));
        }
    }
}

public interface IDiscount { decimal Apply(decimal price); }
public sealed class TenPercent : IDiscount { public decimal Apply(decimal price) => price * 0.9m; }
```

```console
$ cd bench
$ dotnet run -c Release -- --filter '*PgoBenchmarks*' | grep '^|'
| Method   | Job              | EnvironmentVariables |<any>
|--------- |----------------- |--------------------- |<any>
| ApplyAll | PGO off          | DOTNET_TieredPGO=0   |<any>|
| ApplyAll | PGO on (default) | Empty                |<any>|
```

One sample run: PGO on 11.34 µs (ratio 1.00), PGO off 26.18 µs (ratio 2.31). With PGO on, the JIT observed that every `IDiscount` was a `TenPercent`, emitted a type check plus a direct, inlined call, and only falls back to the interface dispatch if another type shows up.

### Escape analysis and stack allocation (.NET 10+)

.NET 10's JIT can allocate small objects and arrays **on the stack** when it proves they do not escape the method, and .NET 11 extends this. You cannot request it; you can only observe it:

```csharp
// file: escape.cs
using System.Runtime.CompilerServices;

Run();                                                     // first call: JIT and type loading allocate
long before = GC.GetAllocatedBytesForCurrentThread();
int total = Run();
long perCall = (GC.GetAllocatedBytesForCurrentThread() - before) / 100_000;
Console.WriteLine($"allocated per call: {perCall} bytes (total {total})");

[MethodImpl(MethodImplOptions.AggressiveOptimization)]    // compile straight to optimized code (see below)
static int Run()
{
    int total = 0;
    for (int i = 0; i < 100_000; i++) total += Calc.SumOfThree(i);
    return total;
}

static class Calc
{
    [MethodImpl(MethodImplOptions.AggressiveOptimization)]
    public static int SumOfThree(int x)
    {
        int[] values = [x, x + 1, x + 2];                   // a small array that never leaves the method
        int sum = 0;
        foreach (var v in values) sum += v;
        return sum;
    }
}
```

```console
$ dotnet run -c Release escape.cs
allocated per call: 0 bytes (total 2115248112)
$ DOTNET_JitObjectStackAllocation=0 dotnet run -c Release escape.cs
allocated per call: 40 bytes (total 2115248112)
```

With the optimization on, 100,000 calls allocate nothing: the 3-element array lives on the stack. With `DOTNET_JitObjectStackAllocation=0` each call allocates a 40-byte array. A caveat found while writing this example: without the `AggressiveOptimization` attributes (normal tiering), the loop was compiled through OSR and the allocations were **not** removed in the test runs. Stack allocation is an opportunistic optimization; never design around it, and verify with a measurement when it matters. (`AggressiveOptimization` itself disables tiering and dynamic PGO for that method, so do not sprinkle it around; it is used here only to get deterministic optimized code.)

### ReadyToRun and startup

ReadyToRun assemblies contain precompiled native code next to the IL, so the app starts without JIT-compiling everything. The framework itself ships as R2R. Publish your own app with `-p:PublishReadyToRun=true -r linux-x64` (bigger files, faster startup; Tier 1 still replaces hot code later). The observable effect of R2R on the framework: disable it with `DOTNET_ReadyToRun=0` and the same app has to JIT every framework method it touches.

```csharp
// file: startup/startup.cs
#:property PublishAot=false
// A small app that touches a fair amount of the framework at startup.
using System.Text.Json;
using System.Text.RegularExpressions;

var doc = JsonDocument.Parse("""{"orders":[{"id":1,"total":9.5},{"id":2,"total":20}]}""");
var totals = doc.RootElement.GetProperty("orders").EnumerateArray().Select(o => o.GetProperty("total").GetDecimal());
var ok = Regex.IsMatch("ORD-2026-0001", @"^ORD-\d{4}-\d{4}$");
Console.WriteLine($"{totals.Sum()} {ok}");
```

```python
# file: startup/measure.py
# Runs a command N times and prints the median wall-clock time in milliseconds.
import os, statistics, subprocess, sys, time
env = dict(os.environ)
for kv in sys.argv[1].split(",") if sys.argv[1] != "-" else []:
    k, v = kv.split("="); env[k] = v
cmd = sys.argv[2:]
subprocess.run(cmd, env=env, capture_output=True)            # warm the file cache
times = []
for _ in range(7):
    t = time.perf_counter(); subprocess.run(cmd, env=env, capture_output=True); times.append((time.perf_counter() - t) * 1000)
print(f"{statistics.median(times):.0f}")
```

```console
$ cd startup
$ dotnet build startup.cs -c Release -o bin -v q -nologo > /dev/null && dotnet bin/startup.dll
29.5 True
$ R2R=$(python3 measure.py - dotnet bin/startup.dll); NOR2R=$(python3 measure.py DOTNET_ReadyToRun=0 dotnet bin/startup.dll); echo "with R2R framework: $R2R ms, DOTNET_ReadyToRun=0: $NOR2R ms, slower without R2R: $(( NOR2R > R2R ))"
with R2R framework: <any> ms, DOTNET_ReadyToRun=0: <any> ms, slower without R2R: 1
```

On the test machine the median startup was about 50 ms with the ReadyToRun framework and about 230 ms with `DOTNET_ReadyToRun=0`. The related knobs:

| Setting | Effect |
|---|---|
| `<TieredCompilation>false</TieredCompilation>` / `DOTNET_TieredCompilation=0` | compile everything fully optimized at first call (slower startup, no PGO) |
| `<TieredPGO>false</TieredPGO>` / `DOTNET_TieredPGO=0` | turn off dynamic PGO |
| `<TieredCompilationQuickJitForLoops>false</TieredCompilationQuickJitForLoops>` | methods with loops skip Tier 0 (OSR not needed) |
| `DOTNET_TC_CallCountThreshold`, `DOTNET_TC_CallCountingDelayMs` | tune when tier-up happens |
| `<PublishReadyToRun>true</PublishReadyToRun>` | precompile your assemblies (per runtime identifier) |
| `[MethodImpl(MethodImplOptions.AggressiveOptimization)]` | skip tiering for one method (no PGO) |
| `[MethodImpl(MethodImplOptions.AggressiveInlining / NoInlining)]` | influence inlining |

---

## 10. Native AOT and trimming

### How it works

**Native AOT** compiles the whole application, including the parts of the runtime and libraries it uses, into a single native executable at publish time. The steps:

1. Build to IL as usual.
2. **ILLink (the trimmer)** and the **ILCompiler** start from `Main` and follow every reachable method and type (*whole-program analysis*). Everything not reachable is removed.
3. ILCompiler compiles the reachable IL to native code (with the same RyuJIT back end) and links it with a small runtime (GC, type system, exception handling) into one executable.

Results: no JIT at run time, fast startup, small memory footprint, a single file with no .NET runtime to install. Costs: everything must be known at compile time. **No runtime code generation** (`Reflection.Emit`, compiled expression trees fall back to an interpreter), **no loading of plugins** (`Assembly.LoadFrom`), and **reflection only on what the compiler can see** (anything accessed through strings or unknown types may have been trimmed away). The executable is specific to one OS and CPU architecture, and there is no Tier 1 re-compilation with dynamic PGO, so peak throughput of long-running services can be somewhat lower than with the JIT.

**Trimming** without AOT (`PublishTrimmed=true` on a self-contained app) applies only step 2: smaller output, still JIT-compiled.

Note on file-based apps: `dotnet run app.cs` programs have `PublishAot=true` by default (that is why many examples in this series add `#:property PublishAot=false` or use a `JsonSerializerContext`), so `dotnet publish app.cs` produces a native executable directly.

### Size and startup, measured

The same small program (the `startup.cs` above, which uses `System.Text.Json` and `Regex`) published four ways:

```console
$ cd startup
$ dotnet publish startup.cs -p:PublishAot=false -o out-fdd -v q -nologo > /dev/null && echo framework-dependent ok
framework-dependent ok
$ dotnet publish startup.cs -p:PublishAot=false -r linux-x64 --self-contained -o out-sc -v q -nologo > /dev/null && echo self-contained ok
self-contained ok
$ dotnet publish startup.cs -p:PublishAot=false -r linux-x64 --self-contained -p:PublishTrimmed=true -o out-trim -v q -nologo > /dev/null && echo trimmed ok
trimmed ok
$ dotnet publish startup.cs -p:PublishAot=true -o out-aot -v q -nologo 2>&1 | grep -c warning; ls out-aot
0
startup
startup.dbg
$ for d in out-fdd out-sc out-trim out-aot; do printf "%-9s %6s MB\n" $d $(du -sm $d | cut -f1); done
out-fdd   <any> MB
out-sc    <any> MB
out-trim  <any> MB
out-aot   <any> MB
$ ./out-aot/startup
29.5 True
$ echo "JIT: $(python3 measure.py - dotnet out-fdd/startup.dll) ms, AOT: $(python3 measure.py - ./out-aot/startup) ms"
JIT: <any> ms, AOT: <any> ms
```

One sample run on the test machine (`du` of the output folder; the AOT folder also contains `startup.dbg`, 4.3 MB of debug symbols that you do not deploy):

```text
variant                         output size     median startup   peak memory (RSS)
framework-dependent (JIT)       60 KB (+ runtime)    50 ms          36 MB
self-contained                  82 MB                52 ms
self-contained + trimmed        20 MB               204 ms
Native AOT                      2.2 MB executable     5 ms          12 MB
```

Two lessons from these numbers. First, Native AOT starts about ten times faster and uses a third of the memory for this small app. Second, a surprise: the **trimmed** app started four times *slower* than the untrimmed one. The trimmer rewrites the framework assemblies it keeps, and the rewritten assemblies no longer contain the precompiled ReadyToRun code, so everything is JIT-compiled at startup (compare the `DOTNET_ReadyToRun=0` measurement above). If you trim a JIT-based app, also set `PublishReadyToRun=true`, or go all the way to Native AOT.

### Trim and AOT warnings

The compiler warns whenever it cannot prove that code is safe to trim or compile ahead of time:

| Warning | Meaning |
|---|---|
| **IL2026** | calls a member marked `[RequiresUnreferencedCode]`: it uses reflection the trimmer cannot follow |
| **IL3050** | calls a member marked `[RequiresDynamicCode]`: it needs runtime code generation |
| IL2070-IL2075, IL2087... | a `Type` flows into reflection (`GetMethod`, `Activator.CreateInstance`) without the annotation that says which members must be kept |
| IL3000 | `Assembly.Location` is empty in single-file/AOT apps |

**Treat these warnings as errors.** An app that publishes with trim warnings may work in testing and fail in production when a code path hits a trimmed member. Reflection-based `System.Text.Json` is the most common source:

```csharp
// file: aotjson/reflection.cs
#:property JsonSerializerIsReflectionEnabledByDefault=true
using System.Text.Json;

var order = new OrderResponse(42, "Paid", 19.90m);
Console.WriteLine(JsonSerializer.Serialize(order));      // reflection-based: IL2026 + IL3050

record OrderResponse(int Id, string Status, decimal Total);
```

```console
$ cd aotjson
$ dotnet publish reflection.cs -o out-refl -v q -nologo 2>&1 | grep -o "warning IL[0-9]*" | sort | uniq -c
      2 warning IL2026
      2 warning IL3050
```

(The `#:property` line turns reflection-based serialization back on; without it, AOT apps have it disabled and the call throws `InvalidOperationException` at run time.) The fix is the **System.Text.Json source generator**: a `JsonSerializerContext` lists the types, and the generator writes the serialization code at compile time.

```csharp
// file: aotjson/sourcegen.cs
using System.Text.Json;
using System.Text.Json.Serialization;

var order = new OrderResponse(42, "Paid", 19.90m);
string json = JsonSerializer.Serialize(order, AppJson.Default.OrderResponse);   // no reflection
Console.WriteLine(json);
var back = JsonSerializer.Deserialize(json, AppJson.Default.OrderResponse)!;
Console.WriteLine($"round-trip equal: {back == order}");

record OrderResponse(int Id, string Status, decimal Total);

[JsonSourceGenerationOptions(PropertyNamingPolicy = JsonKnownNamingPolicy.CamelCase)]
[JsonSerializable(typeof(OrderResponse))]
partial class AppJson : JsonSerializerContext;
```

```console
$ cd aotjson
$ dotnet publish sourcegen.cs -o out-sg -v q -nologo 2>&1 | grep -c "warning IL"
0
$ ./out-sg/sourcegen
{"id":42,"status":"Paid","total":19.90}
round-trip equal: True
```

In ASP.NET Core, register the context with `builder.Services.ConfigureHttpJsonOptions(o => o.SerializerOptions.TypeInfoResolverChain.Insert(0, AppJson.Default))` ([guide 07](07-aspnet-core.md)).

### Annotating your own code

When you write reflection-based code in a library, tell the analyzers (and your callers) what it needs:

```csharp
// file: aotannotations/annotations.cs
using System.Diagnostics.CodeAnalysis;

// 1) DynamicallyAccessedMembers: "keep the public parameterless constructor of whatever type flows here".
Console.WriteLine(Factory.Create<Plugin>().Name);
Console.WriteLine(Factory.Create(typeof(Plugin)) is Plugin);

// 2) RequiresUnreferencedCode: "this API is not trim-safe"; callers get IL2026.
// Calling it from Main would produce a warning, so we only reference it here:
Console.WriteLine(nameof(Factory.CreateByName));

class Plugin { public string Name => "plugin created"; }

static class Factory
{
    public static T Create<[DynamicallyAccessedMembers(DynamicallyAccessedMemberTypes.PublicParameterlessConstructor)] T>()
        where T : new() => new T();

    public static object Create([DynamicallyAccessedMembers(DynamicallyAccessedMemberTypes.PublicParameterlessConstructor)] Type type)
        => Activator.CreateInstance(type)!;          // OK: the annotation tells the trimmer what to keep

    [RequiresUnreferencedCode("Loads a type by name; the type may have been trimmed.")]
    public static object CreateByName(string typeName)
        => Activator.CreateInstance(Type.GetType(typeName, throwOnError: true)!)!;
}
```

```console
$ cd aotannotations
$ dotnet publish annotations.cs -o out -v q -nologo 2>&1 | grep -c "warning IL"
0
$ ./out/annotations
plugin created
True
CreateByName
```

| Annotation | Use |
|---|---|
| `[DynamicallyAccessedMembers(...)]` on a `Type` parameter, field, return value or generic parameter | declares which members the reflection code needs; the trimmer keeps them in every type that flows there |
| `[RequiresUnreferencedCode("why")]` | method is not trim-compatible; warning moves to callers |
| `[RequiresDynamicCode("why")]` | method needs runtime code generation; warning moves to callers |
| `[UnconditionalSuppressMessage("Trimming", "IL2026", Justification = "...")]` | you have *proved* it is safe (for example the type is also referenced statically) |
| `[DynamicDependency(...)]` | keep a member that is only accessed by reflection |
| `<IsAotCompatible>true</IsAotCompatible>` in a library project | enables all trim/AOT/single-file analyzers when building the library |
| `<TrimmerRootAssembly Include="X" />`, `rd.xml`-like descriptors (`ILLink.Descriptors.xml`) | keep whole assemblies or types (last resort) |

### What works and what does not

| Works with Native AOT | Needs care | Does not work |
|---|---|---|
| ASP.NET Core minimal APIs with `CreateSlimBuilder`, gRPC, Kestrel | EF Core (precompiled queries and compiled models, still experimental) | MVC controllers with Razor views, Blazor Server |
| `System.Text.Json` with source generation | DI with open generics, `Configuration.Bind` (use the configuration binder source generator, on by default with AOT) | `Reflection.Emit`, `Assembly.LoadFrom`, runtime plugins |
| `ILogger` with `LoggerMessage` source generator, Options validation generator | Expression trees (`Compile()` falls back to the interpreter: slow) | Built-in COM on Linux, C++/CLI |
| Regex with `[GeneratedRegex]` | Third-party libraries (check for `IsAotCompatible` / warnings) | `dynamic` (needs runtime binder) |

Container images for AOT apps can use the tiny `runtime-deps` base image (or `chiseled` images) because no .NET runtime is needed; [guide 04](04-tooling-build-and-deploy.md) shows the Dockerfiles.

---

## 11. Source generators

A **source generator** is a compiler plug-in that runs during the build, inspects your code (syntax trees and semantic model), and **adds new C# source files** to the compilation. It cannot change existing code. Generators replace work that used to happen at run time with reflection: the BCL ships generators for JSON (`JsonSerializerContext`), regular expressions (`[GeneratedRegex]`), logging (`[LoggerMessage]`), P/Invoke (`[LibraryImport]`), configuration binding, options validation, and ASP.NET Core minimal APIs. The results are faster startup, no reflection, and trimming/AOT compatibility.

Modern generators implement **`IIncrementalGenerator`**: they describe a *pipeline* of transformations, and the compiler caches each step and re-runs only what changed. That matters because generators run on every keystroke in the IDE. (The older `ISourceGenerator` interface is deprecated.)

### A real generator: fast enum names

`Enum.ToString()` uses reflection metadata and allocates. The generator below finds every enum marked `[FastEnum]` and generates `ToStringFast()` and `TryParseFast()` extension methods as `switch` expressions.

Generator projects target **`netstandard2.0`** (the compiler loads them in Visual Studio's .NET Framework process too) and reference `Microsoft.CodeAnalysis.CSharp`. The version must not be newer than the compiler that will run it: 5.0.0 here works with the .NET 10 SDK and later (the .NET 11.0.100 SDK contains Roslyn 5.12).

```xml
<!-- file: gen/Orders.Generators/Orders.Generators.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
    <LangVersion>latest</LangVersion>
    <Nullable>enable</Nullable>
    <IsRoslynComponent>true</IsRoslynComponent>
    <EnforceExtendedAnalyzerRules>true</EnforceExtendedAnalyzerRules>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.CodeAnalysis.CSharp" Version="5.0.0" PrivateAssets="all" />
  </ItemGroup>
</Project>
```

```csharp
// file: gen/Orders.Generators/FastEnumGenerator.cs
using System.Collections.Immutable;
using System.Linq;
using System.Text;
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.Text;

namespace Orders.Generators;

[Generator]
public sealed class FastEnumGenerator : IIncrementalGenerator
{
    private const string AttributeSource = """
        // <auto-generated/>
        namespace Orders
        {
            [System.AttributeUsage(System.AttributeTargets.Enum)]
            internal sealed class FastEnumAttribute : System.Attribute { }
        }
        """;

    public void Initialize(IncrementalGeneratorInitializationContext context)
    {
        // 1) Add the marker attribute to every compilation that uses the generator.
        context.RegisterPostInitializationOutput(ctx =>
            ctx.AddSource("FastEnumAttribute.g.cs", SourceText.From(AttributeSource, Encoding.UTF8)));

        // 2) Find enums with the attribute. ForAttributeWithMetadataName is the fast, cached way to do this.
        IncrementalValuesProvider<EnumModel> enums = context.SyntaxProvider.ForAttributeWithMetadataName(
            "Orders.FastEnumAttribute",
            predicate: static (node, _) => node is Microsoft.CodeAnalysis.CSharp.Syntax.EnumDeclarationSyntax,
            transform: static (ctx, _) =>
            {
                var symbol = (INamedTypeSymbol)ctx.TargetSymbol;
                // Extract only plain data (strings, arrays): models must be equatable for caching to work.
                return new EnumModel(
                    symbol.ContainingNamespace.IsGlobalNamespace ? "" : symbol.ContainingNamespace.ToDisplayString(),
                    symbol.Name,
                    symbol.GetMembers().OfType<IFieldSymbol>().Where(f => f.IsConst).Select(f => f.Name).ToImmutableArray());
            });

        // 3) Generate one file per enum.
        context.RegisterSourceOutput(enums, static (spc, model) =>
        {
            var sb = new StringBuilder();
            sb.AppendLine("// <auto-generated/>");
            if (model.Namespace.Length > 0) sb.AppendLine($"namespace {model.Namespace};");
            sb.AppendLine();
            sb.AppendLine($"public static class {model.Name}Extensions");
            sb.AppendLine("{");
            sb.AppendLine($"    public static string ToStringFast(this {model.Name} value) => value switch");
            sb.AppendLine("    {");
            foreach (var m in model.Members)
                sb.AppendLine($"        {model.Name}.{m} => nameof({model.Name}.{m}),");
            sb.AppendLine("        _ => value.ToString(),");
            sb.AppendLine("    };");
            sb.AppendLine();
            sb.AppendLine($"    public static bool TryParseFast(System.ReadOnlySpan<char> text, out {model.Name} value)");
            sb.AppendLine("    {");
            foreach (var m in model.Members)
                sb.AppendLine($"        if (text.SequenceEqual(\"{m}\")) {{ value = {model.Name}.{m}; return true; }}");
            sb.AppendLine("        value = default;");
            sb.AppendLine("        return false;");
            sb.AppendLine("    }");
            sb.AppendLine("}");
            spc.AddSource($"{model.Name}Extensions.g.cs", SourceText.From(sb.ToString(), Encoding.UTF8));
        });
    }
}

// A record with an ImmutableArray is NOT value-equal by default (ImmutableArray compares by reference),
// so the generator implements equality by hand to keep the incremental cache effective.
internal sealed record EnumModel(string Namespace, string Name, ImmutableArray<string> Members)
{
    public bool Equals(EnumModel? other) =>
        other is not null && Namespace == other.Namespace && Name == other.Name && Members.SequenceEqual(other.Members);
    public override int GetHashCode() => (Namespace, Name, Members.Length).GetHashCode();
}
```

```csharp
// file: gen/Orders.Generators/IsExternalInit.cs
// netstandard2.0 lacks this type, which records and init accessors need.
namespace System.Runtime.CompilerServices { internal static class IsExternalInit { } }
```

The consuming project references the generator as an **analyzer**, not as a normal assembly reference. `EmitCompilerGeneratedFiles` writes the generated sources to disk so you can read them (in the IDE you can also expand *Dependencies → Analyzers*).

```xml
<!-- file: gen/Orders.App/Orders.App.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>
    <CompilerGeneratedFilesOutputPath>generated</CompilerGeneratedFilesOutputPath>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="../Orders.Generators/Orders.Generators.csproj"
                      OutputItemType="Analyzer" ReferenceOutputAssembly="false" />
  </ItemGroup>
  <ItemGroup>
    <Compile Remove="generated/**" />
  </ItemGroup>
</Project>
```

```csharp
// file: gen/Orders.App/Program.cs
using Orders;

var status = OrderStatus.Shipped;
Console.WriteLine(status.ToStringFast());
Console.WriteLine(OrderStatusExtensions.TryParseFast("Paid", out var parsed) ? $"parsed {parsed}" : "unknown");

long before = GC.GetAllocatedBytesForCurrentThread();
for (int i = 0; i < 1000; i++) _ = status.ToStringFast();
Console.WriteLine($"ToStringFast x1000 allocated {GC.GetAllocatedBytesForCurrentThread() - before} bytes");

namespace Orders
{
    [FastEnum]
    public enum OrderStatus { New, Paid, Shipped, Cancelled }
}
```

```console
$ cd gen/Orders.App
$ dotnet run
Shipped
parsed Paid
ToStringFast x1000 allocated 0 bytes
$ find generated -name "*.cs" | sort
generated/Orders.Generators/Orders.Generators.FastEnumGenerator/FastEnumAttribute.g.cs
generated/Orders.Generators/Orders.Generators.FastEnumGenerator/OrderStatusExtensions.g.cs
$ cat generated/Orders.Generators/Orders.Generators.FastEnumGenerator/OrderStatusExtensions.g.cs
﻿// <auto-generated/>
namespace Orders;

public static class OrderStatusExtensions
{
    public static string ToStringFast(this OrderStatus value) => value switch
    {
        OrderStatus.New => nameof(OrderStatus.New),
        OrderStatus.Paid => nameof(OrderStatus.Paid),
        OrderStatus.Shipped => nameof(OrderStatus.Shipped),
        OrderStatus.Cancelled => nameof(OrderStatus.Cancelled),
        _ => value.ToString(),
    };

    public static bool TryParseFast(System.ReadOnlySpan<char> text, out OrderStatus value)
    {
        if (text.SequenceEqual("New")) { value = OrderStatus.New; return true; }
        if (text.SequenceEqual("Paid")) { value = OrderStatus.Paid; return true; }
        if (text.SequenceEqual("Shipped")) { value = OrderStatus.Shipped; return true; }
        if (text.SequenceEqual("Cancelled")) { value = OrderStatus.Cancelled; return true; }
        value = default;
        return false;
    }
}
```

`ToStringFast` returns string literals (interned constants), so it allocates nothing; `nameof` keeps the generated code correct if a member is renamed.

### Generator guidelines

- **Use `ForAttributeWithMetadataName`** to find annotated types: it is much faster than scanning every syntax node with `CreateSyntaxProvider`.
- **Keep pipeline models small and equatable**: extract strings and value types from symbols in the transform step; never put `ISymbol`, `SyntaxNode` or `Compilation` into the model (they are never equal between runs, which defeats caching and keeps old compilations in memory).
- **Report problems with diagnostics** (`spc.ReportDiagnostic(Diagnostic.Create(...))`), never by throwing.
- **Test generators** with `CSharpGeneratorDriver` and snapshot tests of the output (Verify has `Verify.SourceGenerators`; [guide 05](05-testing.md)).
- To ship a generator in a NuGet package, put the DLL in `analyzers/dotnet/cs/` inside the package.
- Generated code should start with `// <auto-generated/>` so analyzers skip it, and use fully qualified names (`global::System...`) when it must not depend on the user's `using`s.

---

## 12. Interceptors

**Interceptors** let a source generator *redirect a specific call site* to a different method at compile time. The generator emits a method marked `[InterceptsLocation(...)]` that points to one call in the user's source; the compiler then compiles that call as a call to the interceptor. Unlike a generator alone, this replaces existing calls without the user changing their code. ASP.NET Core uses interceptors to replace reflection-based `MapGet(...)`/`MapPost(...)` calls with generated, AOT-friendly code (the Request Delegate Generator), and the configuration binder generator intercepts `Bind`/`Get<T>` calls.

Status (checked December 2026): interceptors were experimental in .NET 8 and are **stable since the .NET 9.0.2xx SDK**. A project must opt in by listing the namespaces that may contain interceptors with `<InterceptorsNamespaces>` (the older `<InterceptorsPreviewNamespaces>` still works as an alias). The location is produced by the Roslyn API `SemanticModel.GetInterceptableLocation(invocation)` (Roslyn 4.12+), and the generator declares the attribute itself:

```csharp
namespace System.Runtime.CompilerServices
{
    [AttributeUsage(AttributeTargets.Method, AllowMultiple = true)]
    file sealed class InterceptsLocationAttribute(int version, string data) : Attribute;
}
```

### Example: replacing a reflection-based call with generated code

A small library method prints an object's properties using reflection (slow, not trim-safe). The generator finds every call to `Describe.Properties<T>(value)` and emits a specialized, reflection-free method for that `T`, intercepting the call.

```csharp
// file: gen/Orders.Generators/DescribeInterceptorGenerator.cs
using System.Collections.Immutable;
using System.Linq;
using System.Text;
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp;
using Microsoft.CodeAnalysis.CSharp.Syntax;

namespace Orders.Generators;

[Generator]
public sealed class DescribeInterceptorGenerator : IIncrementalGenerator
{
    public void Initialize(IncrementalGeneratorInitializationContext context)
    {
        IncrementalValuesProvider<CallModel?> calls = context.SyntaxProvider.CreateSyntaxProvider(
            // Cheap syntactic filter: something.Properties(x)
            predicate: static (node, _) => node is InvocationExpressionSyntax
            {
                Expression: MemberAccessExpressionSyntax { Name.Identifier.ValueText: "Properties" },
                ArgumentList.Arguments.Count: 1
            },
            // Semantic check: is it really Orders.Describe.Properties<T>?
            transform: static (ctx, ct) =>
            {
                var invocation = (InvocationExpressionSyntax)ctx.Node;
                if (ctx.SemanticModel.GetSymbolInfo(invocation, ct).Symbol is not IMethodSymbol method) return null;
                if (method.ContainingType.ToDisplayString() != "Orders.Describe" || method.TypeArguments.Length != 1) return null;
                ITypeSymbol type = method.TypeArguments[0];
                var props = type.GetMembers().OfType<IPropertySymbol>()
                    .Where(p => p.DeclaredAccessibility == Accessibility.Public && !p.IsStatic && p.GetMethod is not null)
                    .Select(p => p.Name).ToImmutableArray();
                var location = ctx.SemanticModel.GetInterceptableLocation(invocation, ct);
                if (location is null) return null;
                return new CallModel(type.ToDisplayString(SymbolDisplayFormat.FullyQualifiedFormat), type.Name, props,
                    location.Version, location.Data, System.IO.Path.GetFileName(location.GetDisplayLocation()));
            });

        context.RegisterSourceOutput(calls.Where(static c => c is not null).Collect(), static (spc, models) =>
        {
            var sb = new StringBuilder();
            sb.AppendLine("// <auto-generated/>");
            sb.AppendLine("namespace System.Runtime.CompilerServices");
            sb.AppendLine("{");
            sb.AppendLine("    [global::System.AttributeUsage(global::System.AttributeTargets.Method, AllowMultiple = true)]");
            sb.AppendLine("    file sealed class InterceptsLocationAttribute : global::System.Attribute");
            sb.AppendLine("    {");
            sb.AppendLine("        public InterceptsLocationAttribute(int version, string data) { _ = version; _ = data; }");
            sb.AppendLine("    }");
            sb.AppendLine("}");
            sb.AppendLine();
            sb.AppendLine("namespace Orders.Generated");
            sb.AppendLine("{");
            sb.AppendLine("    file static class DescribeInterceptors");
            sb.AppendLine("    {");
            int i = 0;
            foreach (var m in models)
            {
                var c = m!;
                sb.AppendLine($"        // intercepts the call at {c.DisplayLocation}");
                sb.AppendLine($"        [global::System.Runtime.CompilerServices.InterceptsLocation({c.Version}, \"{c.Data}\")]");
                sb.AppendLine($"        public static string Properties_{c.ShortName}_{i++}({c.TypeName} value) =>");
                var parts = c.Properties.Select(p => $"{p}={{value.{p}}}");
                sb.AppendLine($"            $\"{c.ShortName} {{{{ {string.Join(", ", parts)} }}}}\";");
            }
            sb.AppendLine("    }");
            sb.AppendLine("}");
            spc.AddSource("DescribeInterceptors.g.cs", sb.ToString());
        });
    }
}

internal sealed record CallModel(string TypeName, string ShortName, ImmutableArray<string> Properties,
    int Version, string Data, string DisplayLocation)
{
    public bool Equals(CallModel? o) => o is not null && TypeName == o.TypeName && Data == o.Data && Properties.SequenceEqual(o.Properties);
    public override int GetHashCode() => Data.GetHashCode();
}
```

The application, with the reflection-based method it calls and the opt-in property:

```xml
<!-- file: gen/Orders.App/Orders.App.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>
    <CompilerGeneratedFilesOutputPath>generated</CompilerGeneratedFilesOutputPath>
    <!-- Interceptors are only allowed in the namespaces listed here -->
    <InterceptorsNamespaces>$(InterceptorsNamespaces);Orders.Generated</InterceptorsNamespaces>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="../Orders.Generators/Orders.Generators.csproj"
                      OutputItemType="Analyzer" ReferenceOutputAssembly="false" />
  </ItemGroup>
  <ItemGroup>
    <Compile Remove="generated/**" />
  </ItemGroup>
</Project>
```

```csharp
// file: gen/Orders.App/Describe.cs
namespace Orders;

public static class Describe
{
    // The "slow path": reflection. Calls that the generator can see are intercepted and never get here.
    public static string Properties<T>(T value) =>
        $"{typeof(T).Name} (reflection) {{ {string.Join(", ", typeof(T).GetProperties().Select(p => $"{p.Name}={p.GetValue(value)}"))} }}";
}

public record OrderLine(string Sku, int Quantity, decimal UnitPrice);
public record Customer(int Id, string Name);
```

```csharp
// file: gen/Orders.App/Program.cs
using Orders;

var status = OrderStatus.Shipped;
Console.WriteLine(status.ToStringFast());

Console.WriteLine(Describe.Properties(new OrderLine("SKU-1", 2, 9.99m)));   // intercepted
Console.WriteLine(Describe.Properties(new Customer(7, "Ada")));             // intercepted

Func<OrderLine, string> viaDelegate = Describe.Properties;                  // not an invocation: not intercepted
Console.WriteLine(viaDelegate(new OrderLine("SKU-2", 1, 5m)));

namespace Orders
{
    [FastEnum]
    public enum OrderStatus { New, Paid, Shipped, Cancelled }
}
```

```console
$ cd gen/Orders.App
$ dotnet run
Shipped
OrderLine { Sku=SKU-1, Quantity=2, UnitPrice=9.99 }
Customer { Id=7, Name=Ada }
OrderLine (reflection) { Sku=SKU-2, Quantity=1, UnitPrice=5 }
$ sed -n '/file static class/,$p' generated/Orders.Generators/Orders.Generators.DescribeInterceptorGenerator/DescribeInterceptors.g.cs
    file static class DescribeInterceptors
    {
        // intercepts the call at Program.cs(7,28)
        [global::System.Runtime.CompilerServices.InterceptsLocation(1, "XnwPNCAyoaKD5iD6/mt+EpoAAABQcm9ncmFtLmNz")]
        public static string Properties_OrderLine_0(global::Orders.OrderLine value) =>
            $"OrderLine {{ Sku={value.Sku}, Quantity={value.Quantity}, UnitPrice={value.UnitPrice} }}";
        // intercepts the call at Program.cs(8,28)
        [global::System.Runtime.CompilerServices.InterceptsLocation(1, "XnwPNCAyoaKD5iD6/mt+EvUAAABQcm9ncmFtLmNz")]
        public static string Properties_Customer_1(global::Orders.Customer value) =>
            $"Customer {{ Id={value.Id}, Name={value.Name} }}";
    }
}
```

The two direct calls ran generated code (no "(reflection)" in the output), while the call through a delegate still used reflection: interceptors replace *call sites*, nothing else. Interceptors are a tool for library and framework authors who already ship a generator; application code should not need them. The interceptor attribute data is tied to the exact file content (it contains a checksum), so interceptors must always be produced by a generator, never written by hand.

---

## 13. SIMD: Vector128/256/512, Vector&lt;T&gt; and hardware intrinsics

**SIMD** (*single instruction, multiple data*) instructions process several values at once: one AVX2 instruction adds eight `int`s, one AVX-512 instruction sixteen. The .NET JIT does **not** auto-vectorize your loops (unlike C compilers at `-O3`), but the BCL is heavily vectorized (`Span.IndexOf`, `SequenceEqual`, `Sum`, `Min`/`Max`, Base64, UTF-8 transcoding, `SearchValues`), and you can write vectorized code yourself at three levels:

| Level | API | Portability |
|---|---|---|
| Highest | `System.Numerics.Tensors.TensorPrimitives` (NuGet): `Sum`, `Dot`, `CosineSimilarity`, `Max`, `Softmax`, ... over spans | everywhere; picks the best instructions for you |
| Middle | `Vector128<T>`, `Vector256<T>`, `Vector512<T>` (fixed width), `Vector<T>` (width of the machine) with cross-platform operators | x64 and ARM64; you choose width and handle the remainder |
| Lowest | `System.Runtime.Intrinsics.X86.Avx2`, `Avx512F`, `Arm.AdvSimd`, `Sve`, ... | one instruction set; must check `IsSupported` |

```csharp
// file: simd-info.cs
using System.Numerics;
using System.Runtime.Intrinsics;
using System.Runtime.Intrinsics.X86;
using System.Runtime.Intrinsics.Arm;

Console.WriteLine($"Vector<int>.Count:               {Vector<int>.Count}  (ints per Vector<T> on this machine)");
Console.WriteLine($"Vector128 accelerated:           {Vector128.IsHardwareAccelerated}");
Console.WriteLine($"Vector256 accelerated:           {Vector256.IsHardwareAccelerated}");
Console.WriteLine($"Vector512 accelerated:           {Vector512.IsHardwareAccelerated}");
Console.WriteLine($"x86: Sse42={Sse42.IsSupported} Avx2={Avx2.IsSupported} Avx512F={Avx512F.IsSupported}");
Console.WriteLine($"Arm: AdvSimd={AdvSimd.IsSupported}");

// Cross-platform vector operations
var a = Vector128.Create(1, 2, 3, 4);
var b = Vector128.Create(10, 20, 30, 40);
Console.WriteLine($"a + b = {a + b}, sum of lanes = {Vector128.Sum(a + b)}, max = {Vector128.Max(a, b)}");
Console.WriteLine($"a * 2 > 5 mask: {Vector128.GreaterThan(a * 2, Vector128.Create(5))}");

// .NET 11: lane construction helpers
Console.WriteLine($"geometric sequence: {Vector128.CreateGeometricSequence(1, 2)}");
```

```console
$ dotnet run simd-info.cs
Vector<int>.Count:               8  (ints per Vector<T> on this machine)
Vector128 accelerated:           True
Vector256 accelerated:           True
Vector512 accelerated:           False
x86: Sse42=True Avx2=True Avx512F=False
Arm: AdvSimd=False
a + b = <11, 22, 33, 44>, sum of lanes = 110, max = <10, 20, 30, 40>
a * 2 > 5 mask: <0, 0, -1, -1>
geometric sequence: <1, 2, 4, 8>
```

(A first version of this example also printed `Sve.IsSupported`; the build failed with error SYSLIB5003, because the ARM SVE intrinsics are marked as *experimental* and must be opted into with `#pragma warning disable SYSLIB5003` or `NoWarn`.) The test machine supports AVX2 but not AVX-512, so `Vector512` operations would be emulated with two 256-bit operations (correct, not faster). Always write a fallback and let `IsHardwareAccelerated` choose.

### Vectorizing a sum by hand

The canonical pattern: process full vectors in a loop, then finish the remaining elements (the *tail*) with scalar code.

```csharp
// file: bench/SimdSumBenchmarks.cs
using System.Numerics;
using System.Numerics.Tensors;
using System.Runtime.InteropServices;
using System.Runtime.Intrinsics;
using System.Runtime.Intrinsics.X86;
using BenchmarkDotNet.Attributes;

[HideColumns("Error", "StdDev", "RatioSD")]
public class SimdSumBenchmarks
{
    private float[] _data = [];

    [GlobalSetup]
    public void Setup() => _data = Enumerable.Range(0, 10_000).Select(i => (float)(i % 100) / 10).ToArray();

    [Benchmark(Baseline = true)]
    public float Scalar() => SimdMath.SumScalar(_data);

    [Benchmark]
    public float VectorT() => SimdMath.SumVectorT(_data);

    [Benchmark]
    public float Vector256Api() => SimdMath.SumVector256(_data);

    [Benchmark]
    public float Avx2Intrinsics() => SimdMath.SumAvx(_data);

    [Benchmark]
    public float Tensor() => TensorPrimitives.Sum<float>(_data);
}

public static class SimdMath
{
    public static float SumScalar(ReadOnlySpan<float> values)
    {
        float sum = 0;
        foreach (var v in values) sum += v;
        return sum;
    }

    // Vector<T>: width chosen by the runtime (8 floats with AVX2, 16 with AVX-512, 4 on ARM64 NEON)
    public static float SumVectorT(ReadOnlySpan<float> values)
    {
        var acc = Vector<float>.Zero;
        int i = 0;
        for (; i <= values.Length - Vector<float>.Count; i += Vector<float>.Count)
            acc += new Vector<float>(values.Slice(i));
        float sum = Vector.Sum(acc);
        for (; i < values.Length; i++) sum += values[i];          // tail
        return sum;
    }

    // Fixed-width 256-bit vectors with a cross-platform API (falls back to 128-bit or scalar if needed)
    public static float SumVector256(ReadOnlySpan<float> values)
    {
        if (!Vector256.IsHardwareAccelerated || values.Length < Vector256<float>.Count)
            return SumScalar(values);
        ref float start = ref MemoryMarshal.GetReference(values);
        var acc = Vector256<float>.Zero;
        int i = 0;
        for (; i <= values.Length - Vector256<float>.Count; i += Vector256<float>.Count)
            acc += Vector256.LoadUnsafe(ref start, (nuint)i);        // no bounds checks inside the loop
        float sum = Vector256.Sum(acc);
        for (; i < values.Length; i++) sum += values[i];
        return sum;
    }

    // Raw x86 intrinsics: only valid when Avx.IsSupported (the JIT removes the check and the dead branch)
    public static unsafe float SumAvx(ReadOnlySpan<float> values)
    {
        if (!Avx.IsSupported) return SumScalar(values);
        fixed (float* p = values)
        {
            Vector256<float> acc = Vector256<float>.Zero;
            int i = 0;
            for (; i <= values.Length - 8; i += 8)
                acc = Avx.Add(acc, Avx.LoadVector256(p + i));
            float sum = Vector256.Sum(acc);
            for (; i < values.Length; i++) sum += p[i];
            return sum;
        }
    }
}
```

```xml
<!-- file: bench/Bench.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
    <DebugType>portable</DebugType>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="BenchmarkDotNet" Version="0.16.0-preview.2" />
    <PackageReference Include="System.Numerics.Tensors" Version="11.0.0" />
  </ItemGroup>
</Project>
```

```console
$ cd bench
$ dotnet run -c Release -- --filter '*SimdSumBenchmarks*' --job short | grep '^|'
| Method         |<any>
|--------------- |<any>
| Scalar         |<any>|
| VectorT        |<any>|
| Vector256Api   |<any>|
| Avx2Intrinsics |<any>|
| Tensor         |<any>|
```

In the sample run the scalar loop took 15.4 µs for 10,000 floats and every vectorized version between 1.9 and 2.3 µs (ratio 0.12-0.15): about eight times faster, which is exactly the number of floats in one 256-bit AVX2 register. All four vector variants land close to each other: the hardware is the limit, not the API. One subtlety: the vector versions add the numbers in a **different order** (eight partial sums, then combined), so with floating-point values the result can differ from the scalar sum in the last bits. That is expected; compare floats with a tolerance.

### TensorPrimitives

For common numeric kernels, do not write SIMD yourself: `TensorPrimitives` (package `System.Numerics.Tensors`) has vectorized implementations for spans of `float`, `double`, `Half`, integers and other numeric types (the generic overloads, `TensorPrimitives.Sum<T>` etc., need .NET 8+).

```csharp
// file: tensors.cs
#:package System.Numerics.Tensors@11.0.0
using System.Numerics.Tensors;

float[] query = [0.1f, 0.9f, 0.3f, 0.5f];
float[] docA  = [0.1f, 0.8f, 0.35f, 0.5f];
float[] docB  = [0.9f, 0.1f, 0.0f, 0.2f];

Console.WriteLine($"cosine(query, A) = {TensorPrimitives.CosineSimilarity(query, docA):0.000}");
Console.WriteLine($"cosine(query, B) = {TensorPrimitives.CosineSimilarity(query, docB):0.000}");
Console.WriteLine($"dot(query, A)    = {TensorPrimitives.Dot(query, docA):0.000}");
Console.WriteLine($"distance(A, B)   = {TensorPrimitives.Distance(docA, docB):0.000}");

float[] scores = [2.0f, 1.0f, 0.1f];
float[] probabilities = new float[3];
TensorPrimitives.SoftMax(scores, probabilities);
Console.WriteLine($"softmax          = [{string.Join(", ", probabilities.Select(p => p.ToString("0.000")))}]");

int[] quantities = [3, 7, 1, 9, 4];
Console.WriteLine($"max index = {TensorPrimitives.IndexOfMax<int>(quantities)}, sum = {TensorPrimitives.Sum<int>(quantities)}");
```

```console
$ dotnet run tensors.cs
cosine(query, A) = 0.996
cosine(query, B) = 0.280
dot(query, A)    = 1.085
distance(A, B)   = 1.159
softmax          = [0.659, 0.242, 0.099]
max index = 3, sum = 24
```

This is the building block for embedding search and small ML workloads in .NET (the `Microsoft.Extensions.AI` and vector-store libraries use it).

---

## 14. P/Invoke and LibraryImport

**P/Invoke** (*platform invoke*) calls functions exported by native libraries (C APIs: libc, OpenSSL, SQLite, OS APIs). You declare the function in C# with its library name and signature, and the runtime loads the library, finds the symbol, and **marshals** arguments (converts them between .NET and native representations).

Two ways to declare:

| | `[DllImport]` | `[LibraryImport]` (.NET 7+) |
|---|---|---|
| Marshalling code | generated at run time by the runtime (IL stubs) | generated at **compile time** by a source generator |
| Native AOT / trimming | works, but complex marshalling costs startup | fully compatible, inspectable |
| Declaration | `static extern` | `static partial`, needs `AllowUnsafeBlocks` |
| Strings | `CharSet` | `StringMarshalling = Utf8 / Utf16` or a custom marshaller |

Use `[LibraryImport]` for new code. The analyzer (SYSLIB1054) suggests converting `DllImport`s.

### Calling libc: getpid, strlen, qsort with a callback

```csharp
// file: pinvoke.cs
#:property AllowUnsafeBlocks=true
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices;

// 1) Simple call, blittable return type
Console.WriteLine($"getpid() matches Environment.ProcessId: {LibC.getpid() == Environment.ProcessId}");

// 2) String marshalling: .NET strings are UTF-16; the generator converts to a NUL-terminated UTF-8 buffer
Console.WriteLine($"strlen(\"héllo\") = {LibC.strlen("héllo")} bytes (é is 2 bytes in UTF-8)");

// 3) A native function that calls back into C#: qsort with a function pointer to an [UnmanagedCallersOnly] method
int[] quantities = [42, 7, 19, 3, 25];
unsafe
{
    fixed (int* p = quantities)                                   // pin the array: the GC must not move it
        LibC.qsort(p, (nuint)quantities.Length, (nuint)sizeof(int), &CompareInts);
}
Console.WriteLine($"qsort result: {string.Join(", ", quantities)}");

// 4) Errors: errno is captured when SetLastError = true
int fd = LibC.open("/no/such/file", 0);
Console.WriteLine($"open() returned {fd}, errno {Marshal.GetLastPInvokeError()}: {Marshal.GetLastPInvokeErrorMessage()}");

// 5) Output struct: clock_gettime fills a blittable struct
LibC.clock_gettime(LibC.CLOCK_MONOTONIC, out var ts);
Console.WriteLine($"monotonic clock is running: {ts.tv_sec > 0 || ts.tv_nsec > 0}");

[UnmanagedCallersOnly(CallConvs = [typeof(CallConvCdecl)])]
static unsafe int CompareInts(void* a, void* b) => (*(int*)a).CompareTo(*(int*)b);

static unsafe partial class LibC
{
    private const string Lib = "libc";                           // resolved to the C library by the runtime
    public const int CLOCK_MONOTONIC = 1;

    [LibraryImport(Lib)]
    public static partial int getpid();

    [LibraryImport(Lib, StringMarshalling = StringMarshalling.Utf8)]
    public static partial nuint strlen(string s);

    [LibraryImport(Lib)]
    public static partial void qsort(void* @base, nuint count, nuint size,
        delegate* unmanaged[Cdecl]<void*, void*, int> compare);

    [LibraryImport(Lib, SetLastError = true, StringMarshalling = StringMarshalling.Utf8)]
    public static partial int open(string path, int flags);

    [LibraryImport(Lib)]
    public static partial int clock_gettime(int clockId, out Timespec ts);

    [StructLayout(LayoutKind.Sequential)]
    public struct Timespec { public long tv_sec; public long tv_nsec; }   // matches struct timespec on 64-bit Linux
}
```

```console
$ dotnet run pinvoke.cs
getpid() matches Environment.ProcessId: True
strlen("héllo") = 6 bytes (é is 2 bytes in UTF-8)
qsort result: 3, 7, 19, 25, 42
open() returned -1, errno 2: No such file or directory
monotonic clock is running: True
```

What happened in each call:

- `getpid` takes and returns only **blittable** types (types with the same memory layout in .NET and C: integers, floats, pointers, structs of those). No conversion is needed, so the call is just a native call plus a GC transition.
- `strlen`: the generated stub converted the UTF-16 string to UTF-8 in a temporary buffer (on the stack for small strings), passed a pointer, and freed it.
- `qsort`: `delegate* unmanaged[Cdecl]<void*, void*, int>` is an **unmanaged function pointer** type. `&CompareInts` takes the native-callable address of a static method marked `[UnmanagedCallersOnly]`; no delegate object, no marshalling, no risk of the delegate being garbage-collected while native code holds it (the classic bug with `Marshal.GetFunctionPointerForDelegate`). The array is **pinned** with `fixed` so the GC cannot move it while native code reads it.
- `open` with `SetLastError = true`: the stub saves `errno` right after the call (before other runtime code can overwrite it); read it with `Marshal.GetLastPInvokeError()`.
- `out Timespec`: a blittable struct passed by pointer.

### Marshalling cheat sheet

| C type | C# parameter |
|---|---|
| `int32_t`, `int64_t`, `double` | `int`, `long`, `double` |
| `size_t`, `ssize_t` | `nuint`, `nint` |
| `long` (C) | `CLong` / `CULong` (32-bit on Windows, 64-bit on Linux/macOS) |
| `bool` (C99, 1 byte) / `BOOL` (Win32, 4 bytes) | `[MarshalAs(UnmanagedType.U1)] bool` / `[MarshalAs(UnmanagedType.Bool)] bool` |
| `const char*` (UTF-8 in) | `string` with `StringMarshalling.Utf8` |
| `char*` buffer to fill | `byte*` / `Span<byte>` + length, then `Encoding.UTF8.GetString` |
| `T*` input array | `T[]`, `ReadOnlySpan<T>` (pinned for the call) or `T*` |
| `T*` output | `out T`, `ref T`, `Span<T>` |
| struct by value / pointer | `[StructLayout(LayoutKind.Sequential)]` struct / `ref`/`out`/`in` struct |
| callback | `delegate* unmanaged[Cdecl]<...>` + `[UnmanagedCallersOnly]` |
| handle that must be closed | a `SafeHandle` subclass |

### Library loading and SafeHandle

- The runtime probes several file names for a library name: `"sqlite3"` becomes `libsqlite3.so`, `sqlite3.so`, `libsqlite3.dylib`, `sqlite3.dll` depending on the OS. Ship native libraries in `runtimes/<rid>/native/` inside NuGet packages.
- `NativeLibrary.SetDllImportResolver(assembly, resolver)` and `NativeLibrary.Load`/`TryGetExport` let you choose the library at run time (for example a different OpenSSL version).
- Wrap native handles in a **`SafeHandle`** subclass: it guarantees the handle is released exactly once (even if an exception or thread abort occurs), is reference-counted during calls so another thread cannot close it mid-call, and has a finalizer as a safety net.

```csharp
// file: safehandle.cs
#:property AllowUnsafeBlocks=true
using System.Runtime.InteropServices;
using System.Text;

File.WriteAllText("hello.txt", "hello from a native read()");
using (FileDescriptor fd = Posix.open("hello.txt", 0))
{
    if (fd.IsInvalid) throw new IOException($"open failed: errno {Marshal.GetLastPInvokeError()}");
    Span<byte> buffer = stackalloc byte[64];
    nint n = Posix.read(fd, buffer, (nuint)buffer.Length);
    Console.WriteLine($"read {n} bytes: {Encoding.UTF8.GetString(buffer[..(int)n])}");
}                                                               // ReleaseHandle -> close()
Console.WriteLine($"close() was called {Posix.CloseCalls} time(s)");

sealed class FileDescriptor : SafeHandle
{
    public FileDescriptor() : base(invalidHandleValue: -1, ownsHandle: true) { }
    public override bool IsInvalid => handle == -1;
    protected override bool ReleaseHandle() => Posix.close((int)handle) == 0;
}

static partial class Posix
{
    public static int CloseCalls;

    [LibraryImport("libc", EntryPoint = "open", SetLastError = true, StringMarshalling = StringMarshalling.Utf8)]
    public static partial FileDescriptor open(string path, int flags);       // the generator wraps the int in the SafeHandle

    [LibraryImport("libc", EntryPoint = "read", SetLastError = true)]
    public static partial nint read(FileDescriptor fd, Span<byte> buffer, nuint count);

    [LibraryImport("libc", EntryPoint = "close")]
    private static partial int close_native(int fd);
    public static int close(int fd) { CloseCalls++; return close_native(fd); }
}
```

```console
$ dotnet run safehandle.cs
read 26 bytes: hello from a native read()
close() was called 1 time(s)
```

---

## 15. Unsafe code, pointers and function pointers

`unsafe` code uses **pointers**: raw memory addresses with no bounds checks and no GC tracking. You need it for some interop, for squeezing the last bit of performance out of a hot loop, and for working with native memory. It requires `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` (or `#:property AllowUnsafeBlocks=true`).

```csharp
// file: unsafe.cs
#:property AllowUnsafeBlocks=true

unsafe
{
    // Pointers to locals (stack memory is never moved by the GC)
    int quantity = 5;
    int* p = &quantity;
    *p += 10;
    Console.WriteLine($"quantity via pointer: {quantity}, sizeof(decimal) = {sizeof(decimal)}");

    // Pointer arithmetic over a pinned array
    int[] prices = [100, 200, 300, 400];
    fixed (int* first = prices)                       // pin: the GC must not move the array while we hold a pointer
    {
        int* end = first + prices.Length;
        long sum = 0;
        for (int* q = first; q < end; q++) sum += *q;
        Console.WriteLine($"sum via pointers: {sum}");
        first[1] = 250;                               // indexing a pointer: no bounds check!
    }
    Console.WriteLine($"prices[1] after pointer write: {prices[1]}");

    // stackalloc to a pointer, and struct pointers with ->
    Point* points = stackalloc Point[2];
    points[0] = new Point { X = 1, Y = 2 };
    (points + 1)->X = 3;
    Console.WriteLine($"points[1].X = {points[1].X}");

    // Fixed-size buffer inside a struct (C-style array field)
    var header = new PacketHeader();
    header.Magic[0] = 0xCA; header.Magic[1] = 0xFE; header.Length = 4;
    Console.WriteLine($"magic: {header.Magic[0]:X2}{header.Magic[1]:X2}, struct size {sizeof(PacketHeader)}");

    // Managed function pointers: a typed, allocation-free alternative to delegates for static methods
    delegate*<int, int, int> op = &Add;
    Console.WriteLine($"function pointer call: {op(20, 22)}");
}

static int Add(int a, int b) => a + b;

struct Point { public int X, Y; }
unsafe struct PacketHeader { public fixed byte Magic[4]; public int Length; }
```

```console
$ dotnet run unsafe.cs
quantity via pointer: 15, sizeof(decimal) = 16
sum via pointers: 1000
prices[1] after pointer write: 250
points[1].X = 3
magic: CAFE, struct size 8
function pointer call: 42
```

Rules for staying out of trouble:

- Never keep a pointer to a managed object after the `fixed` block ends: the GC may move the object, and the pointer then points at garbage. Prefer `Span<T>` and `ref` (tracked by the GC) whenever possible; most code that used pointers in 2010 uses spans today.
- Pinning many objects for a long time fragments the heap. For long-lived pinned buffers, allocate on the POH (`GC.AllocateArray<T>(n, pinned: true)`) or in native memory ([section 16](#16-nativememory-unsafe-and-memorymarshal)).
- `delegate*` function pointers are for static methods and native code. They cannot capture state and are not type-safe across `unmanaged` boundaries if you lie about the signature.

### C# 15 memory safety (preview)

C# 15 starts a multi-release effort to redefine `unsafe`: the goal is to mark the operations that actually *access* memory unsafely, rather than the mere existence of pointer types. With `<LangVersion>preview</LangVersion>`, declaring a pointer, taking an address with `&`, `fixed` and `sizeof` no longer need an `unsafe` context; dereferencing still does, and a new `unsafe(expression)` form marks a single expression. The stricter "requires-unsafe" caller rules need the additional `updated-memory-safety-rules` feature flag. It is a **preview**: do not use it in production code yet.

```csharp
// file: memorysafety.cs
#:property AllowUnsafeBlocks=true
#:property LangVersion=preview
int number = 42;
int* pointer = &number;                    // no 'unsafe' needed in C# 15 preview
Console.WriteLine(unsafe(*pointer + 1));   // dereferencing still requires an unsafe context
```

```console
$ dotnet run memorysafety.cs
43
```

---

## 16. NativeMemory, Unsafe and MemoryMarshal

### NativeMemory

`System.Runtime.InteropServices.NativeMemory` (.NET 6+) allocates memory outside the GC heap (`malloc`/`free` under the hood). Use it for big buffers shared with native code, very large or long-lived buffers that should not burden the GC, and custom allocators. You must free it yourself.

```csharp
// file: nativememory.cs
#:property AllowUnsafeBlocks=true
using System.Runtime.InteropServices;

unsafe
{
    nuint count = 1_000_000;
    int* data = (int*)NativeMemory.AllocZeroed(count, (nuint)sizeof(int));
    try
    {
        var span = new Span<int>(data, (int)count);       // safe view over native memory
        for (int i = 0; i < span.Length; i++) span[i] = i;
        Console.WriteLine($"last = {span[^1]}, sum = {span.ToArray().Select(x => (long)x).Sum()}");
        Console.WriteLine($"GC heap does not see it: {GC.GetGCMemoryInfo().HeapSizeBytes < 4_000_000}");
    }
    finally
    {
        NativeMemory.Free(data);
    }

    // Aligned allocation, for SIMD loads that want 32/64-byte alignment
    void* aligned = NativeMemory.AlignedAlloc(byteCount: 1024, alignment: 64);
    Console.WriteLine($"64-byte aligned: {(nuint)aligned % 64 == 0}");
    NativeMemory.AlignedFree(aligned);
}
```

```console
$ dotnet run nativememory.cs
last = 999999, sum = 499999500000
GC heap does not see it: True
64-byte aligned: True
```

Tell the GC about large native allocations owned by managed objects with `GC.AddMemoryPressure(bytes)`/`RemoveMemoryPressure`, so it schedules collections appropriately (finalizers of those objects free the memory).

### Unsafe and MemoryMarshal

`System.Runtime.CompilerServices.Unsafe` and `System.Runtime.InteropServices.MemoryMarshal` provide pointer-like operations on `ref`s and spans **without** `unsafe` blocks. They skip type and bounds checks, so misuse corrupts memory just like pointers. The BCL uses them in its hottest code.

```csharp
// file: memorymarshal.cs
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices;

// Reinterpret a span of one primitive type as another: no copy
int[] numbers = [1, 2, 3, 4];
Span<byte> bytes = MemoryMarshal.AsBytes(numbers.AsSpan());
Console.WriteLine($"{numbers.Length} ints = {bytes.Length} bytes; first bytes: {Convert.ToHexString(bytes[..8])}");
Span<long> asLongs = MemoryMarshal.Cast<int, long>(numbers);
Console.WriteLine($"as 2 longs: {asLongs[0]:X16} {asLongs[1]:X16}");

// Read a struct from a byte buffer (e.g., a binary file header)
byte[] packet = [0x01, 0x00, 0x2A, 0x00, 0x00, 0x00, 0x10, 0x27, 0x00, 0x00];
var header = MemoryMarshal.Read<Header>(packet);
Console.WriteLine($"version {header.Version}, order {header.OrderId}, sizeof {Unsafe.SizeOf<Header>()}");

// GetReference + Unsafe.Add: iterate without bounds checks
ref int r0 = ref MemoryMarshal.GetReference(numbers.AsSpan());
int total = 0;
for (int i = 0; i < numbers.Length; i++) total += Unsafe.Add(ref r0, i);
Console.WriteLine($"total via Unsafe.Add: {total}");

// BitCast between same-size unmanaged types
float f = 1.0f;
Console.WriteLine($"bits of 1.0f: 0x{Unsafe.BitCast<float, uint>(f):X8}");

// CreateSpan over a single field / struct
var point = new P(3, 4);
Span<int> coords = MemoryMarshal.CreateSpan(ref point.X, 2);    // X and Y are adjacent
coords[1] = 40;
Console.WriteLine($"point after span write: {point.X}, {point.Y}");

[StructLayout(LayoutKind.Sequential, Pack = 1)]
readonly struct Header { public readonly ushort Version; public readonly int OrderId; public readonly int Amount; }

struct P(int x, int y) { public int X = x; public int Y = y; }
```

```console
$ dotnet run memorymarshal.cs
4 ints = 16 bytes; first bytes: 0100000002000000
as 2 longs: 0000000200000001 0000000400000003
version 1, order 42, sizeof 10
total via Unsafe.Add: 10
bits of 1.0f: 0x3F800000
point after span write: 3, 40
```

Notes: `MemoryMarshal.Cast` and `Read<T>` only work for types without references (`unmanaged` types); the byte order is the machine's (little-endian on x64 and ARM64): use `BinaryPrimitives.ReadInt32LittleEndian`/`BigEndian` for file formats and network protocols. `CollectionsMarshal` ([section 6](#6-avoiding-string-and-collection-allocations)) is the same idea for `List<T>` and `Dictionary`.

---

## 17. Expression trees

An **expression tree** is code represented as data: a tree of `Expression` objects (parameters, constants, member accesses, calls, operators) that you can inspect, transform and **compile into a delegate at run time**. The C# compiler builds one for you when a lambda is assigned to `Expression<Func<...>>`; that is how EF Core reads `o => o.Total > 100` and translates it to SQL ([guide 08](08-data-access-and-ef-core.md)). You can also build trees by hand with the `Expression` factory methods, which is how libraries generate fast accessors, mappers and validators.

```csharp
// file: expressions.cs
#:property PublishAot=false
using System.Linq.Expressions;

// 1) The compiler builds a tree from a lambda
Expression<Func<Order, bool>> isBig = o => o.Total > 100m && o.Status == "Paid";
Console.WriteLine($"tree:      {isBig}");
Console.WriteLine($"body type: {isBig.Body.NodeType}, left: {((BinaryExpression)isBig.Body).Left}");

// 2) Compile it into a delegate and run it
Func<Order, bool> compiled = isBig.Compile();
Console.WriteLine($"compiled:  {compiled(new Order(1, 150m, "Paid"))}, {compiled(new Order(2, 50m, "Paid"))}");

// 3) Build a tree by hand: a getter for any property name, chosen at run time
Func<Order, object> getter = BuildGetter<Order>("Total");
Console.WriteLine($"built getter for Total: {getter(new Order(3, 42.5m, "New"))}");

// 4) Build a predicate dynamically (e.g. from a filter in a query string)
var param = Expression.Parameter(typeof(Order), "o");
var filter = Expression.Lambda<Func<Order, bool>>(
    Expression.GreaterThanOrEqual(Expression.Property(param, nameof(Order.Total)), Expression.Constant(40m)),
    param);
Console.WriteLine($"dynamic filter: {filter}");
var orders = new[] { new Order(1, 10m, "New"), new Order(2, 40m, "Paid"), new Order(3, 99m, "Paid") };
Console.WriteLine($"matches: {string.Join(", ", orders.Where(filter.Compile()).Select(o => o.Id))}");

// 5) Rewrite a tree with an ExpressionVisitor: replace the constant 100 with 10
var rewritten = (Expression<Func<Order, bool>>)new ConstantReplacer(100m, 10m).Visit(isBig);
Console.WriteLine($"rewritten: {rewritten}");

static Func<T, object> BuildGetter<T>(string propertyName)
{
    var obj = Expression.Parameter(typeof(T), "obj");
    var body = Expression.Convert(Expression.Property(obj, propertyName), typeof(object));   // box value types
    return Expression.Lambda<Func<T, object>>(body, obj).Compile();
}

record Order(int Id, decimal Total, string Status);

class ConstantReplacer(object from, object to) : ExpressionVisitor
{
    protected override Expression VisitConstant(ConstantExpression node) =>
        Equals(node.Value, from) ? Expression.Constant(to, node.Type) : base.VisitConstant(node);
}
```

```console
$ dotnet run expressions.cs
tree:      o => ((o.Total > 100) AndAlso (o.Status == "Paid"))
body type: AndAlso, left: (o.Total > 100)
compiled:  True, False
built getter for Total: 42.5
dynamic filter: o => (o.Total >= 40)
matches: 2, 3
rewritten: o => ((o.Total > 10) AndAlso (o.Status == "Paid"))
```

The `#:property PublishAot=false` line matters: file-based apps default to `PublishAot=true`, which turns on the trim and AOT analyzers, and without it the build prints warning IL2026 for both `Expression.Property(param, "Total")` calls ("Creating Expressions requires unreferenced code because the members being referenced by the Expression may be trimmed"): a property looked up by *name* might have been removed by the trimmer. `dotnet run` uses the JIT either way, so `Compile()` generates real IL here.

Performance facts:

- `Compile()` is expensive (it emits IL and JIT-compiles it: tens to hundreds of microseconds). **Compile once and cache the delegate**; calling the compiled delegate is then as fast as a normal delegate call.
- Under **Native AOT** there is no IL generation: `Compile()` silently falls back to an **interpreter**, which is far slower. AOT-friendly libraries use source generators instead ([section 11](#11-source-generators)).
- `Compile(preferInterpretation: true)` forces the interpreter (cheaper to create, slower to run): useful for an expression evaluated only once.

---

## 18. Reflection performance and UnsafeAccessor

Reflection (`Type.GetProperty`, `MethodInfo.Invoke`, `Activator.CreateInstance`) is flexible but slow: every call checks arguments, boxes value types into `object[]`, and goes through a generic invocation path. .NET 8+ made `Invoke` much faster than it was (it now emits invocation stubs after a few calls), but it is still far from a direct call. Alternatives, from most to least dynamic:

| Technique | Speed after setup | AOT-friendly | Use when |
|---|---|---|---|
| `PropertyInfo.GetValue` / `MethodInfo.Invoke` | slowest | partly (members may be trimmed) | rare calls, tooling |
| `MethodInvoker` / `ConstructorInvoker` (.NET 8+) | faster than `Invoke`, no `object[]` | partly | dynamic but repeated calls |
| `Delegate.CreateDelegate` / `MethodInfo.CreateDelegate<T>()` | near direct | yes for known signatures | you know the signature, not the target |
| Compiled expression tree | near direct | no (interpreted under AOT) | you need to compose logic at run time |
| **`[UnsafeAccessor]`** (.NET 8+) | **direct call** (inlinable) | **yes** | access a private/internal member you know at compile time |
| Source generator | direct call | yes | the set of types is known at compile time |

### UnsafeAccessor

`[UnsafeAccessor]` declares an `extern` method whose implementation the runtime provides: a direct access to a field, method or constructor that is normally inaccessible (private), with **no reflection at run time**. It is how serializers and test helpers reach private state in AOT-compatible code. .NET 9 added support for generic members, and .NET 10 added `[UnsafeAccessorType]` for types that are themselves inaccessible.

```csharp
// file: unsafeaccessor.cs
using System.Runtime.CompilerServices;

var order = new Order(42);
Console.WriteLine($"private field read:      {Accessors.Status(order)}");
Accessors.Status(order) = "Paid";                        // the accessor returns a ref: we can write too
Console.WriteLine($"after write:             {order.Describe()}");
Console.WriteLine($"private method call:     {Accessors.ComputeTax(order, 100m)}");
Order created = Accessors.CreateOrder(7, "Imported");
Console.WriteLine($"private constructor:     {created.Describe()}");
Console.WriteLine($"private static field:    {Accessors.Counter(null)}");

class Order
{
    private static int s_created;
    private string _status = "New";
    public int Id { get; }

    public Order(int id) { Id = id; s_created++; }
    private Order(int id, string status) : this(id) => _status = status;

    private decimal ComputeTax(decimal amount) => amount * 0.21m;
    public string Describe() => $"order {Id} is {_status}";
}

static class Accessors
{
    [UnsafeAccessor(UnsafeAccessorKind.Field, Name = "_status")]
    public static extern ref string Status(Order order);

    [UnsafeAccessor(UnsafeAccessorKind.Method, Name = "ComputeTax")]
    public static extern decimal ComputeTax(Order order, decimal amount);

    [UnsafeAccessor(UnsafeAccessorKind.Constructor)]
    public static extern Order CreateOrder(int id, string status);

    [UnsafeAccessor(UnsafeAccessorKind.StaticField, Name = "s_created")]
    public static extern ref int Counter(Order? ignored);       // the parameter only selects the type
}
```

```console
$ dotnet run unsafeaccessor.cs
private field read:      New
after write:             order 42 is Paid
private method call:     21.00
private constructor:     order 7 is Imported
private static field:    2
```

If the name or signature is wrong, the call throws `MissingFieldException`/`MissingMethodException` at run time; there is no compile-time check. Accessing private members couples you to implementation details of the other type: use it for serializers, ORMs, test code and interop with code you do not control, not as a design tool.

### Measuring the alternatives

```csharp
// file: bench/ReflectionBenchmarks.cs
using System.Linq.Expressions;
using System.Reflection;
using System.Runtime.CompilerServices;
using BenchmarkDotNet.Attributes;

[MemoryDiagnoser]
[HideColumns("Error", "StdDev", "RatioSD")]
public class ReflectionBenchmarks
{
    private readonly Customer _customer = new("Ada");
    private readonly MethodInfo _method = typeof(Customer).GetMethod("Greet", BindingFlags.NonPublic | BindingFlags.Instance)!;
    private MethodInvoker _invoker = null!;
    private Func<Customer, string> _delegate = null!;
    private Func<Customer, string> _expression = null!;

    [GlobalSetup]
    public void Setup()
    {
        _invoker = MethodInvoker.Create(_method);
        _delegate = _method.CreateDelegate<Func<Customer, string>>();
        var p = Expression.Parameter(typeof(Customer));
        _expression = Expression.Lambda<Func<Customer, string>>(Expression.Call(p, _method), p).Compile();
    }

    [Benchmark(Baseline = true)] public string Direct() => _customer.GreetPublic();
    [Benchmark] public string MethodInfoInvoke() => (string)_method.Invoke(_customer, null)!;
    [Benchmark] public string MethodInvokerInvoke() => (string)_invoker.Invoke(_customer)!;
    [Benchmark] public string CreateDelegate() => _delegate(_customer);
    [Benchmark] public string CompiledExpression() => _expression(_customer);
    [Benchmark] public string UnsafeAccessor() => CustomerAccessors.Greet(_customer);
}

public class Customer(string name)
{
    private readonly string _greeting = $"Hello, {name}";
    private string Greet() => _greeting;
    public string GreetPublic() => _greeting;
}

public static class CustomerAccessors
{
    [UnsafeAccessor(UnsafeAccessorKind.Method, Name = "Greet")]
    public static extern string Greet(Customer c);
}
```

```console
$ cd bench
$ dotnet run -c Release -- --filter '*ReflectionBenchmarks*' --job short | grep '^|'
| Method              |<any>
|-------------------- |<any>
| Direct              |<any>|         - |          NA |
| MethodInfoInvoke    |<any>|         - |          NA |
| MethodInvokerInvoke |<any>|         - |          NA |
| CreateDelegate      |<any>|         - |          NA |
| CompiledExpression  |<any>|         - |          NA |
| UnsafeAccessor      |<any>|         - |          NA |
```

One sample run: direct call 1.68 ns, `MethodInfo.Invoke` 13.9 ns (8.3×), `MethodInvoker` 11.9 ns (7.1×), `CreateDelegate` 5.1 ns (3.1×), compiled expression 3.2 ns (1.9×), `UnsafeAccessor` 1.67 ns (1.0×: it compiles to a direct call). `Allocated` stays at zero for all of them here because `Greet` takes no arguments and returns a reference type; with value-type arguments or results, `Invoke` also allocates for boxing and the `object[]`.

---

## 19. High-performance I/O with System.IO.Pipelines

`System.IO.Pipelines` (part of the .NET runtime libraries; the NuGet package is only needed on .NET Framework or .NET Standard, and referencing it from a .NET 11 app produces warning NU1510 "will not be pruned... does not need to be referenced"; Kestrel is built on it) solves the hard parts of high-performance stream parsing:

- **Buffer management**: the pipe rents memory from a pool; you never allocate read buffers.
- **Partial messages**: a message (a line, a frame) can be split across reads; the pipe keeps unconsumed data and gives it back with the next read, as a `ReadOnlySequence<byte>` that may span several buffers.
- **Backpressure**: the writer pauses when the reader falls behind (`PauseWriterThreshold`).

The reading loop always looks the same: `ReadAsync` → parse as many complete messages as possible from `result.Buffer` → `AdvanceTo(consumed, examined)` to say how far you got → stop when `result.IsCompleted`.

```csharp
// file: pipelines.cs
using System.Buffers;
using System.Buffers.Text;
using System.IO.Pipelines;
using System.Text;

// Simulate a network stream that delivers data in awkward 7-byte chunks, splitting lines anywhere.
byte[] payload = Encoding.UTF8.GetBytes("ORD-1;3;19.90\nORD-2;1;5.00\nORD-3;12;0.99\nORD-4;2;100.00\n");
var stream = new ChunkedStream(payload, chunkSize: 7);

PipeReader reader = PipeReader.Create(stream, new StreamPipeReaderOptions(bufferSize: 16));
decimal total = 0;
int lines = 0, reads = 0;
while (true)
{
    ReadResult result = await reader.ReadAsync();
    reads++;
    ReadOnlySequence<byte> buffer = result.Buffer;
    while (TryReadLine(ref buffer, out ReadOnlySequence<byte> line))
    {
        total += ParseLine(line);
        lines++;
    }
    // consumed = where the unparsed part starts; examined = everything we looked at
    reader.AdvanceTo(buffer.Start, buffer.End);
    if (result.IsCompleted) break;
}
await reader.CompleteAsync();
Console.WriteLine($"{lines} lines in {reads} reads, total = {total}");

static bool TryReadLine(ref ReadOnlySequence<byte> buffer, out ReadOnlySequence<byte> line)
{
    SequencePosition? newline = buffer.PositionOf((byte)'\n');
    if (newline is null) { line = default; return false; }     // incomplete line: wait for more data
    line = buffer.Slice(0, newline.Value);
    buffer = buffer.Slice(buffer.GetPosition(1, newline.Value));
    return true;
}

static decimal ParseLine(ReadOnlySequence<byte> line)
{
    var reader = new SequenceReader<byte>(line);                // works across buffer boundaries
    reader.TryAdvanceTo((byte)';');                             // skip the order id
    reader.TryReadTo(out ReadOnlySpan<byte> qtyBytes, (byte)';');
    Utf8Parser.TryParse(qtyBytes, out int qty, out _);          // parse UTF-8 bytes directly: no string
    Span<byte> priceBytes = stackalloc byte[32];
    int len = (int)reader.Remaining;
    reader.UnreadSequence.CopyTo(priceBytes);
    Utf8Parser.TryParse(priceBytes[..len], out decimal price, out _);
    return qty * price;
}

// A stream that returns at most chunkSize bytes per read, like a slow network.
class ChunkedStream(byte[] data, int chunkSize) : MemoryStream(data)
{
    public override ValueTask<int> ReadAsync(Memory<byte> buffer, CancellationToken ct = default) =>
        base.ReadAsync(buffer[..Math.Min(buffer.Length, chunkSize)], ct);
}
```

```console
$ dotnet run pipelines.cs
4 lines in 9 reads, total = 276.58
```

Points that make pipelines different from a `StreamReader` loop:

- `AdvanceTo(consumed, examined)` is mandatory after every read. Marking data as *examined* but not *consumed* tells the pipe "I need more data before I can parse this", so the next `ReadAsync` waits for new bytes instead of returning the same incomplete line again.
- Never use `result.Buffer` after calling `AdvanceTo`: the memory may already have been returned to the pool.
- `ReadOnlySequence<byte>` may consist of several segments. `SequenceReader<T>` and `PositionOf` handle that; for the common case where a message fits in one segment, check `sequence.IsSingleSegment` and use `sequence.FirstSpan` directly.
- `Pipe` (a writer and a reader connected in memory) is used when you produce the bytes yourself, for example reading from a socket in one task and parsing in another. `PipeWriter.Create(stream)` and `PipeReader.Create(stream)` adapt existing streams.
- On ASP.NET Core, `HttpContext.Request.BodyReader` and `Response.BodyWriter` are a `PipeReader` and `PipeWriter` ([guide 07](07-aspnet-core.md)).

---

## 20. A worked example: speeding up an order-file parser

A nightly job imports an order file with lines like `ORD-000123;SKU-42;3;19.90` and computes the revenue per SKU. The first version is the obvious one; the optimized version applies this guide's techniques. Both are measured with BenchmarkDotNet on 100,000 lines.

```csharp
// file: bench/OrderFileBenchmarks.cs
using System.Buffers;
using System.Buffers.Text;
using System.Globalization;
using System.Runtime.InteropServices;
using System.Text;
using BenchmarkDotNet.Attributes;

[MemoryDiagnoser]
[HideColumns("Error", "StdDev", "RatioSD")]
public class OrderFileBenchmarks
{
    private string _path = "";

    [GlobalSetup]
    public void Setup()
    {
        _path = Path.Combine(Path.GetTempPath(), "orders-bench.csv");
        var rnd = new Random(42);
        using var w = new StreamWriter(_path);
        for (int i = 0; i < 100_000; i++)
            w.Write($"ORD-{i:D6};SKU-{rnd.Next(100)};{rnd.Next(1, 10)};{rnd.Next(100, 10000) / 100m:0.00}\n");
    }

    [Benchmark(Baseline = true)]
    public Dictionary<string, decimal> Naive() => OrderFileParser.Naive(_path);

    [Benchmark]
    public Dictionary<string, decimal> Optimized() => OrderFileParser.Optimized(_path);
}

public static class OrderFileParser
{
    // Version 1: readable, allocation-heavy
    public static Dictionary<string, decimal> Naive(string path)
    {
        var revenue = new Dictionary<string, decimal>();
        foreach (var line in File.ReadAllLines(path))                    // one string per line, all in memory
        {
            var parts = line.Split(';');                                 // an array + 4 strings per line
            var sku = parts[1];
            var amount = int.Parse(parts[2]) * decimal.Parse(parts[3], CultureInfo.InvariantCulture);
            if (revenue.ContainsKey(sku)) revenue[sku] += amount;        // two lookups
            else revenue[sku] = amount;
        }
        return revenue;
    }

    // Version 2: stream UTF-8 bytes, parse in place, one lookup per line, allocate only SKU keys
    public static Dictionary<string, decimal> Optimized(string path)
    {
        var revenue = new Dictionary<string, decimal>(capacity: 128);
        var lookup = revenue.GetAlternateLookup<ReadOnlySpan<char>>();  // look up with a span, no substring
        using var file = new FileStream(path, FileMode.Open, FileAccess.Read, FileShare.Read, bufferSize: 1, FileOptions.SequentialScan);
        byte[] buffer = ArrayPool<byte>.Shared.Rent(64 * 1024);
        Span<char> skuChars = stackalloc char[64];
        try
        {
            int carry = 0, read;
            while ((read = file.Read(buffer, carry, buffer.Length - carry)) > 0 || carry > 0)
            {
                int length = carry + read;
                ReadOnlySpan<byte> data = buffer.AsSpan(0, length);
                int lastNewline = data.LastIndexOf((byte)'\n');
                if (lastNewline < 0) { if (read == 0) break; carry = length; continue; }
                ReadOnlySpan<byte> complete = data[..(lastNewline + 1)];
                foreach (Range r in complete.Split((byte)'\n'))
                {
                    ReadOnlySpan<byte> line = complete[r];
                    if (line.IsEmpty) continue;
                    line = line[(line.IndexOf((byte)';') + 1)..];                    // skip order id
                    int s1 = line.IndexOf((byte)';');
                    ReadOnlySpan<byte> skuBytes = line[..s1];
                    line = line[(s1 + 1)..];
                    int s2 = line.IndexOf((byte)';');
                    Utf8Parser.TryParse(line[..s2], out int qty, out _);
                    Utf8Parser.TryParse(line[(s2 + 1)..], out decimal price, out _);
                    int n = Encoding.ASCII.GetChars(skuBytes, skuChars);
                    ref decimal total = ref CollectionsMarshal.GetValueRefOrAddDefault(lookup, skuChars[..n], out _);
                    total += qty * price;                                             // one hash lookup per line
                }
                carry = length - (lastNewline + 1);
                data[(lastNewline + 1)..].CopyTo(buffer);                            // keep the partial line
                if (read == 0) break;
            }
        }
        finally
        {
            ArrayPool<byte>.Shared.Return(buffer);
        }
        return revenue;
    }
}
```

First check that both versions agree (always verify correctness before measuring speed):

```csharp
// file: bench/VerifyParsers.cs
public static class VerifyParsers
{
    public static void Run()
    {
        var b = new OrderFileBenchmarks();
        b.Setup();
        var naive = b.Naive();
        var fast = b.Optimized();
        bool same = naive.Count == fast.Count && naive.All(kv => fast.TryGetValue(kv.Key, out var v) && v == kv.Value);
        Console.WriteLine($"SKUs: {naive.Count}, same results: {same}, total revenue: {naive.Values.Sum()}");
    }
}
```

```csharp
// file: bench/Program.cs
using BenchmarkDotNet.Running;

if (args is ["verify"]) { VerifyParsers.Run(); return; }
BenchmarkSwitcher.FromAssembly(typeof(Program).Assembly).Run(args);
```

```console
$ cd bench
$ dotnet run -c Release -- verify
SKUs: 100, same results: True, total revenue: 25250051.80
$ dotnet run -c Release -- --filter '*OrderFileBenchmarks*' --job short | grep '^|'
| Method    |<any>
|---------- |<any>
| Naive     |<any>| 2933<any> KB |       1.000 |
| Optimized |<any>|<any> KB |<any>
```

One sample run: the naive version took 68 ms and allocated 29 MB per file (with Gen 2 collections), the optimized one 12.9 ms and 8.7 KB: 5.3 times faster (another run measured 62 ms versus 17.6 ms; `--job short` is noisy, but the allocation numbers never change) and 3,400 times less garbage. What made the difference, in order of impact:

1. **No per-line strings**: the naive version creates a string per line plus an array and four strings per `Split`: about a million objects for 100,000 lines. The optimized version parses UTF-8 bytes in place with `Utf8Parser` and allocates only the 100 dictionary keys.
2. **One hash lookup instead of two**, with `CollectionsMarshal.GetValueRefOrAddDefault`, and lookups by `ReadOnlySpan<char>` through the alternate lookup.
3. **Streaming** with a pooled buffer instead of loading the whole file as strings.

The optimized version is several times longer and harder to read. That is the usual trade: do it for the hot path you measured, keep the simple version elsewhere, and keep a test that checks both agree.

---

## 21. Java comparison

| Topic | .NET | Java |
|---|---|---|
| JIT | RyuJIT, tiered (Tier 0 → instrumented → Tier 1), dynamic PGO on by default, OSR | HotSpot: interpreter → C1 → C2 with profiling; Graal JIT optional |
| Startup precompilation | ReadyToRun (per assembly), the framework ships precompiled | CDS / AppCDS, Project Leyden AOT cache (JDK 24+) |
| Full AOT | Native AOT (`PublishAot`), first-party, same compiler back end | GraalVM Native Image (separate distribution) |
| Closed-world config | trim/AOT warnings + annotations (`DynamicallyAccessedMembers`) | `reflect-config.json` metadata, tracing agent |
| GC | generational, regions; Workstation / Server (+DATAS), background Gen 2 | G1 (default), ZGC (generational, sub-ms pauses), Shenandoah, Parallel |
| Value types | `struct`, `ref struct`, `Span<T>` today | Project Valhalla value classes (in preview/early access) |
| Stack allocation | `stackalloc`, escape analysis (.NET 10+) | escape analysis / scalar replacement in C2 |
| SIMD | `Vector128/256/512<T>`, `Vector<T>`, intrinsics, `TensorPrimitives` | Vector API (`jdk.incubator.vector`, still incubating) |
| Native interop | P/Invoke, `[LibraryImport]` source generator, function pointers | JNI (legacy), Foreign Function & Memory API (Panama, final in Java 22) |
| Off-heap memory | `NativeMemory`, `Span<T>` over pointers | `MemorySegment`, `Arena` (FFM API) |
| Unsafe access to privates | `[UnsafeAccessor]` (compile-time declared, AOT-safe) | `MethodHandles.privateLookupIn`, `VarHandle` |
| Code generation | source generators, interceptors (compile time); expression trees (run time) | annotation processors (compile time); bytecode libraries (ByteBuddy, ASM) |
| Micro-benchmarks | BenchmarkDotNet | JMH |
| Profiling | dotnet-trace, dotnet-counters, PerfView, VS, dotTrace | JFR + JMC, async-profiler, VisualVM |

Two practical differences for Java developers: .NET has had real value types and `Span<T>` for years, so allocation-free code is idiomatic rather than exotic; and .NET's Native AOT is part of the standard SDK and works for console apps and ASP.NET Core minimal APIs without a separate toolchain. Conversely, Java's ZGC offers lower pause times for huge heaps than .NET's GC today. The [Java concurrency and JVM guide](../java/02-concurrency-and-jvm.md) covers the JVM side.

---

## 22. Legacy you will still see

| Legacy | Modern replacement |
|---|---|
| `[DllImport]` with complex marshalling, `Marshal.PtrToStructure`, `Marshal.AllocHGlobal` | `[LibraryImport]`, blittable structs, `NativeMemory`, `Span<T>` |
| `Marshal.GetFunctionPointerForDelegate` + keeping the delegate alive | `delegate* unmanaged` + `[UnmanagedCallersOnly]` |
| `unsafe` pointer loops for parsing | `Span<T>`, `MemoryMarshal`, `Utf8Parser`, `SearchValues` |
| `System.Numerics.Vectors` package, hand-written `Vector<T>` loops for common math | built-in `Vector128/256/512`, `TensorPrimitives` |
| `Reflection.Emit` / `DynamicMethod` for fast accessors | source generators, `[UnsafeAccessor]` |
| `ISourceGenerator` (v1 generators) | `IIncrementalGenerator` |
| T4 templates for code generation | source generators |
| `GCSettings.LatencyMode = LowLatency` hacks, `GC.Collect()` calls in app code | measure; reduce allocations; Server GC + DATAS |
| `<gcServer>`, `<gcConcurrent>` in `app.config` (.NET Framework) | MSBuild properties / `runtimeconfig.json` |
| NGen (.NET Framework native images) | ReadyToRun, Native AOT |
| `string.Format`/`StringBuilder` everywhere in hot paths | interpolated string handlers, `string.Create`, `TryFormat` |
| `MemoryStream` for big buffers in services | `RecyclableMemoryStream`, `ArrayPool`, pipelines |
| BenchmarkDotNet `[ClrJob]`, `[CoreJob]` | `[SimpleJob(RuntimeMoniker.Net10_0)]`, `--runtimes` |

---

## 23. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Timing with `Stopwatch` in a Debug build, one iteration | numbers dominated by JIT and noise | BenchmarkDotNet, Release, enough iterations |
| Benchmark result not used | impossibly fast results (dead-code elimination) | return the value from the benchmark method |
| Benchmark data chosen badly (key found at index 0, sizes too small) | "no difference" or misleading winners | test realistic sizes and worst cases, several `[Params]` |
| BenchmarkDotNet 0.15.x on a `net11.0` project | `NotImplementedException: GetRuntimeVersion not implemented for NotRecognized` | 0.16 preview for .NET 11; 0.15.8 is fine on .NET 10 |
| `stackalloc` with an input-controlled size or in a loop | `StackOverflowException`: process dies | fixed small bound, `ArrayPool` above it; move out of loops (CA2014) |
| Using a pooled array after `Return`, or returning twice | corrupted data in unrelated requests | one owner, return once in `finally`, clear references |
| Assuming `ArrayPool.Rent(n)` returns exactly `n` elements | reading garbage beyond `n` | always slice to the requested length |
| Storing a `Span<T>` in a field / across `await` | compiler errors CS8345, CS4012 | `Memory<T>`; or restructure into a sync helper |
| Returning a span over a struct's own field | CS8170 | `[UnscopedRef]`, or return `Memory<T>`/copy |
| Large mutable structs, `in` parameters on non-readonly structs | slower code from copies (defensive copies) | `readonly struct`, keep structs small, pass by `ref readonly` |
| Struct without `IEquatable<T>` used as a dictionary key | boxing and reflection-based `Equals` on every lookup | `record struct` or implement `IEquatable<T>` and `GetHashCode` |
| Unbounded caches, static lists of "recent" items | memory grows until OOM; Gen 2 collections | bounded caches with eviction; `dotnet-gcdump` to find the holder |
| Calling `GC.Collect()` "to free memory" | longer pauses, objects promoted to Gen 2 | remove it; fix the allocation pattern |
| Allocations in a GC experiment or benchmark optimized away | "zero allocations"/"zero collections" that are not real | make results escape (store in a field, return them) |
| Trimming a JIT app without ReadyToRun | slower startup than untrimmed | `PublishReadyToRun=true` with trimming, or Native AOT |
| Ignoring IL2026/IL3050 warnings | works locally, `MissingMethodException` or wrong JSON in the AOT build | source generators, annotations; treat trim warnings as errors |
| Reflection-based `System.Text.Json` in AOT apps | `InvalidOperationException` at run time | `JsonSerializerContext` |
| `Expression.Compile()` in a hot path or under AOT | high CPU, slow interpreted delegates | compile once and cache; source generators for AOT |
| Generator models containing `ISymbol`/`SyntaxNode` | IDE slowdowns, generator re-runs on every keystroke | extract plain equatable data in the transform |
| `Vector512` code on a machine without AVX-512 | no speedup | check `IsHardwareAccelerated`, provide fallbacks, benchmark on target hardware |
| Comparing SIMD float sums with `==` against scalar sums | "wrong" results in the last digits | tolerance-based comparisons |
| Passing a delegate to native code without keeping it alive | random crash when native code calls back later | `[UnmanagedCallersOnly]` + function pointer, or keep a reference/`GCHandle` |
| Reading `errno` with `Marshal.GetLastWin32Error` without `SetLastError = true` | wrong error codes | `SetLastError = true`, `Marshal.GetLastPInvokeError()` |
| Holding a pointer from `fixed` after the block | memory corruption, crashes at random | keep pointer use inside `fixed`; use spans |
| Forgetting `AdvanceTo` or using `ReadResult.Buffer` after it | hangs, `InvalidOperationException`, corrupted data | always `AdvanceTo(consumed, examined)` once per read |

---

## 24. Cheat sheet

```csharp
// BenchmarkDotNet
[MemoryDiagnoser, DisassemblyDiagnoser(maxDepth: 1)]
public class B { [Params(10, 1000)] public int N; [GlobalSetup] public void S() { }
                 [Benchmark(Baseline = true)] public int A() => ...; [Benchmark] public int C() => ...; }
// dotnet run -c Release -- --filter '*B*' --job short

// Spans and stack memory
ReadOnlySpan<char> s = text.AsSpan(start, length);
Span<byte> buf = len <= 256 ? stackalloc byte[256] : new byte[len];
foreach (Range r in span.Split(',')) Use(span[r]);
int.TryParse(span, out var n);  Utf8Parser.TryParse(utf8, out decimal d, out _);

// Pools
var arr = ArrayPool<byte>.Shared.Rent(size); try { ... } finally { ArrayPool<byte>.Shared.Return(arr); }
using IMemoryOwner<byte> owner = MemoryPool<byte>.Shared.Rent(size);

// Strings
string.Create(len, state, static (span, st) => { ... });
dest.TryWrite($"{a}:{b}", out int written);
static readonly SearchValues<char> Allowed = SearchValues.Create("abc...");
"literal"u8   // ReadOnlySpan<byte>

// Collections
ref var v = ref CollectionsMarshal.GetValueRefOrAddDefault(dict, key, out bool exists);
var lookup = dict.GetAlternateLookup<ReadOnlySpan<char>>();
Span<T> items = CollectionsMarshal.AsSpan(list);
FrozenDictionary<K, V> frozen = source.ToFrozenDictionary();

// GC
GC.GetAllocatedBytesForCurrentThread();  GC.GetGCMemoryInfo();  GC.GetTotalPauseDuration();
<ServerGarbageCollector>true</ServerGarbageCollector>  <ConcurrentGarbageCollection>true</ConcurrentGarbageCollection>

// JIT
DOTNET_JitDisasm=MethodName   DOTNET_JitDisasmSummary=1   DOTNET_TieredPGO=0   DOTNET_ReadyToRun=0
<PublishReadyToRun>true</PublishReadyToRun>   <TieredCompilation>false</TieredCompilation>

// Native AOT
<PublishAot>true</PublishAot>  <IsAotCompatible>true</IsAotCompatible>   // dotnet publish -r linux-x64
[JsonSerializable(typeof(T))] partial class AppJson : JsonSerializerContext;
[DynamicallyAccessedMembers(DynamicallyAccessedMemberTypes.PublicProperties)] Type t
[RequiresUnreferencedCode("...")]  [RequiresDynamicCode("...")]

// SIMD
if (Vector256.IsHardwareAccelerated) { var v = Vector256.LoadUnsafe(ref r, (nuint)i); }
TensorPrimitives.Sum<float>(span);  TensorPrimitives.CosineSimilarity(a, b);

// Interop
[LibraryImport("libc", StringMarshalling = StringMarshalling.Utf8, SetLastError = true)]
static partial int open(string path, int flags);
[UnmanagedCallersOnly] static int Cb(void* a, void* b) => ...;  delegate* unmanaged<void*, void*, int> f = &Cb;
void* p = NativeMemory.Alloc(n); NativeMemory.Free(p);

// Private access without reflection
[UnsafeAccessor(UnsafeAccessorKind.Field, Name = "_x")] static extern ref int X(T obj);
```

| Goal | First tool to reach for |
|---|---|
| know if a change is faster | BenchmarkDotNet with `[MemoryDiagnoser]` |
| find what is slow in a running app | `dotnet-trace`, `dotnet-counters` |
| find a memory leak | `dotnet-gcdump`, dotMemory, VS |
| fewer allocations when parsing | `Span<T>`, `Utf8Parser`, `SearchValues`, alternate lookups |
| big temporary buffers | `ArrayPool<T>`, `MemoryPool<T>` |
| faster startup, smaller deploy | Native AOT (or ReadyToRun) |
| remove reflection | source generators, `[UnsafeAccessor]`, `JsonSerializerContext` |
| number crunching over arrays | `TensorPrimitives`, then `Vector256`/`Vector<T>` |
| call a C library | `[LibraryImport]` |
| parse a network protocol | `System.IO.Pipelines` |

---

## 25. Official references

- Performance in .NET (overview): <https://learn.microsoft.com/dotnet/core/performance/>
- What's new in .NET 11 runtime: <https://learn.microsoft.com/dotnet/core/whats-new/dotnet-11/runtime>
- What's new in .NET 10 runtime (stack allocation, devirtualization): <https://learn.microsoft.com/dotnet/core/whats-new/dotnet-10/runtime>
- BenchmarkDotNet documentation: <https://benchmarkdotnet.org/articles/overview.html>
- Memory and spans usage guidelines: <https://learn.microsoft.com/dotnet/standard/memory-and-spans/memory-t-usage-guidelines>
- `ref struct` types and `scoped`: <https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/ref-struct>
- Fundamentals of garbage collection: <https://learn.microsoft.com/dotnet/standard/garbage-collection/fundamentals>
- GC configuration settings: <https://learn.microsoft.com/dotnet/core/runtime-config/garbage-collector>
- DATAS: <https://learn.microsoft.com/dotnet/standard/garbage-collection/datas>
- Tiered compilation and PGO configuration: <https://learn.microsoft.com/dotnet/core/runtime-config/compilation>
- ReadyToRun: <https://learn.microsoft.com/dotnet/core/deploying/ready-to-run>
- Native AOT deployment: <https://learn.microsoft.com/dotnet/core/deploying/native-aot/>
- Prepare libraries for trimming: <https://learn.microsoft.com/dotnet/core/deploying/trimming/prepare-libraries-for-trimming>
- Source generators (incremental generators cookbook): <https://github.com/dotnet/roslyn/blob/main/docs/features/incremental-generators.md>
- Interceptors: <https://github.com/dotnet/roslyn/blob/main/docs/features/interceptors.md>
- Hardware intrinsics and SIMD: <https://learn.microsoft.com/dotnet/standard/simd>
- `TensorPrimitives`: <https://learn.microsoft.com/dotnet/api/system.numerics.tensors.tensorprimitives>
- Native interoperability and P/Invoke source generation: <https://learn.microsoft.com/dotnet/standard/native-interop/pinvoke-source-generation>
- Unsafe code, pointers and function pointers: <https://learn.microsoft.com/dotnet/csharp/language-reference/unsafe-code>
- `UnsafeAccessorAttribute`: <https://learn.microsoft.com/dotnet/api/system.runtime.compilerservices.unsafeaccessorattribute>
- Expression trees: <https://learn.microsoft.com/dotnet/csharp/advanced-topics/expression-trees/>
- System.IO.Pipelines: <https://learn.microsoft.com/dotnet/standard/io/pipelines>
- Stephen Toub's yearly "Performance improvements in .NET" posts: <https://devblogs.microsoft.com/dotnet/category/performance/>
