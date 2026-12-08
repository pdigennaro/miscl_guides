# Async and Concurrency in .NET: Tasks, async/await, Channels, Parallelism and Locks

Modern .NET code is asynchronous almost everywhere: a web request handler awaits the database, a worker awaits a message queue, a desktop app awaits a file read so the window stays responsive. The same runtime also runs CPU-heavy work in parallel on every core and shares data between threads safely.
This guide is a working reference for all of it: threads and the thread pool, `Task` and `ValueTask`, how `async`/`await` really works, cancellation, exceptions, async streams, channels, `Parallel` and PLINQ, locks and lock-free code, concurrent collections, timers, rate limiting, TPL Dataflow, and the bugs (races and deadlocks) that you will meet, shown so that they happen every time you run the example.

Versions are a snapshot as of December 2026: the baseline is **.NET 11** with **C# 15**; notes say what differs on **.NET 10 LTS**. Every example with a `// file:` header was run with the .NET 11.0.100 SDK on Linux (x64, 12 logical cores); the `console` blocks show the real output. Where timings appear they are masked as `<any>` because they change from run to run.

Related guides: the language itself (lambdas, delegates, exceptions, `using`) is in [C# language](01-csharp-language.md); `TimeProvider` basics and collections in [Base class library](02-base-class-library.md); `dotnet-counters`, `dotnet-trace` and `dotnet-dump` installation in [Tooling, build and deployment](04-tooling-build-and-deploy.md); testing with `FakeTimeProvider` in [Testing](05-testing.md); `BackgroundService` and the Generic Host in [Hosting, DI, configuration and logging](06-hosting-di-config-logging.md); ASP.NET Core rate limiting middleware in [ASP.NET Core](07-aspnet-core.md); `Span<T>`, pooling and BenchmarkDotNet in [Performance and low-level .NET](10-performance-and-low-level.md).

## Table of Contents

1. [Concepts: asynchrony, concurrency and parallelism](#1-concepts-asynchrony-concurrency-and-parallelism)
2. [Threads and the thread pool](#2-threads-and-the-thread-pool)
3. [Task, Task&lt;T&gt; and ValueTask](#3-task-taskt-and-valuetask)
4. [How async and await work](#4-how-async-and-await-work)
5. [SynchronizationContext, ConfigureAwait and sync-over-async deadlocks](#5-synchronizationcontext-configureawait-and-sync-over-async-deadlocks)
6. [async void, fire-and-forget and Task.Run](#6-async-void-fire-and-forget-and-taskrun)
7. [Runtime async in .NET 11](#7-runtime-async-in-net-11)
8. [Composing tasks: WhenAll, WhenAny, WhenEach and timeouts](#8-composing-tasks-whenall-whenany-wheneach-and-timeouts)
9. [Cancellation](#9-cancellation)
10. [Exceptions in async code](#10-exceptions-in-async-code)
11. [Progress reporting with IProgress&lt;T&gt;](#11-progress-reporting-with-iprogresst)
12. [Async streams: IAsyncEnumerable&lt;T&gt;](#12-async-streams-iasyncenumerablet)
13. [Channels: producer/consumer pipelines](#13-channels-producerconsumer-pipelines)
14. [Data parallelism: Parallel.For, ForEach and ForEachAsync](#14-data-parallelism-parallelfor-foreach-and-foreachasync)
15. [PLINQ](#15-plinq)
16. [Locks: lock, System.Threading.Lock and Monitor](#16-locks-lock-systemthreadinglock-and-monitor)
17. [Other synchronization primitives](#17-other-synchronization-primitives)
18. [Interlocked, Volatile and the memory model](#18-interlocked-volatile-and-the-memory-model)
19. [Concurrent collections](#19-concurrent-collections)
20. [Immutable and frozen data for concurrency](#20-immutable-and-frozen-data-for-concurrency)
21. [Timers and TimeProvider](#21-timers-and-timeprovider)
22. [Thread-local state and AsyncLocal&lt;T&gt;](#22-thread-local-state-and-asynclocalt)
23. [TaskCompletionSource: bridging callbacks and events](#23-taskcompletionsource-bridging-callbacks-and-events)
24. [Rate limiting with System.Threading.RateLimiting](#24-rate-limiting-with-systemthreadingratelimiting)
25. [TPL Dataflow](#25-tpl-dataflow)
26. [Background work in applications](#26-background-work-in-applications)
27. [Races and deadlocks you can reproduce](#27-races-and-deadlocks-you-can-reproduce)
28. [Debugging and diagnostics](#28-debugging-and-diagnostics)
29. [A larger example: an order-processing pipeline](#29-a-larger-example-an-order-processing-pipeline)
30. [Java comparison](#30-java-comparison)
31. [Legacy you will still see](#31-legacy-you-will-still-see)
32. [Common pitfalls](#32-common-pitfalls)
33. [Cheat sheet](#33-cheat-sheet)
34. [Official references](#34-official-references)

---

## 1. Concepts: asynchrony, concurrency and parallelism

Three words are often mixed up. They mean different things, and .NET has different tools for each.

| Term | Meaning | Typical .NET tool |
|---|---|---|
| **Asynchrony** | Start an operation and do not block a thread while it waits (for the network, the disk, a timer). | `async`/`await`, `Task`, `IAsyncEnumerable<T>` |
| **Concurrency** | Several operations are *in progress* at the same time. They may or may not run at the same instant. | `Task.WhenAll`, channels, `SemaphoreSlim`, locks |
| **Parallelism** | Several operations *execute* at the same instant on different CPU cores. | `Parallel.For`, PLINQ, `Task.Run`, SIMD ([guide 10](10-performance-and-low-level.md)) |

Two kinds of work need different handling:

- **I/O-bound** work spends most of its time waiting: HTTP calls, database queries, file reads. The right tool is asynchronous I/O with `await`. No thread is used while the operation waits; the operating system tells .NET when the data arrives. A server with 50 threads can have 10,000 requests waiting on a database.
- **CPU-bound** work spends its time computing: image resizing, hashing, parsing large files, number crunching. Awaiting does not make it faster. You make it faster by running pieces in parallel on several cores (`Parallel`, PLINQ) or you move it off a thread that must stay free (a UI thread) with `Task.Run`.

The single most important rule of this guide: **async is about not blocking threads, not about running things in parallel.** `await` on its own never starts a new thread.

```mermaid
flowchart LR
    A[Work to do] --> B{Mostly waiting?}
    B -- yes, I/O-bound --> C[async/await on real async APIs<br/>HttpClient, DbCommand, Stream.ReadAsync]
    B -- no, CPU-bound --> D{Many independent items?}
    D -- yes --> E[Parallel.For / ForEach, PLINQ]
    D -- no, one long job --> F[Task.Run to keep a UI or request thread free]
    C --> G{Many at once?}
    G -- yes --> H[Task.WhenAll, Parallel.ForEachAsync,<br/>SemaphoreSlim, channels]
```

> **Java readers**: Java 21+ solved the same "do not block a precious thread" problem with *virtual threads*: you write blocking code and the JVM parks a cheap virtual thread. .NET chose the other road in 2012: the compiler rewrites `async` methods so that the *method* is suspended, not a thread. [Section 30](#30-java-comparison) compares the two in detail.

---

## 2. Threads and the thread pool

A **thread** is the operating system's unit of execution: it has its own stack (1.5 MB on Linux x64 by default for .NET threads, 1 MB on Windows) and is scheduled by the OS onto a core. Creating a thread is expensive (tens of microseconds and a stack), and switching between threads costs a few microseconds. That is why .NET code rarely creates threads directly.

### Creating a thread directly

```csharp
// file: threads.cs
// A dedicated thread: rarely needed, but it is the base of everything else.
var worker = new Thread(() =>
{
    var me = Thread.CurrentThread;
    Console.WriteLine($"worker: name={me.Name}, background={me.IsBackground}, pool={me.IsThreadPoolThread}");
})
{
    Name = "my-worker",
    IsBackground = true,   // background threads do not keep the process alive
};

worker.Start();
worker.Join();             // block the main thread until the worker ends
Console.WriteLine($"main: pool={Thread.CurrentThread.IsThreadPoolThread}, state of worker={worker.ThreadState}");
```

```console
$ dotnet run threads.cs
worker: name=my-worker, background=True, pool=False
main: pool=False, state of worker=Stopped
```

A *foreground* thread (the default, `IsBackground = false`) keeps the process running until it ends, even after `Main` returns. A *background* thread is killed when the last foreground thread ends. Thread-pool threads are always background threads.

Use a dedicated `Thread` only when you need something the pool does not give you: a long-running loop that blocks for its whole life (for example a loop reading from a blocking native API), a specific stack size, or a single-threaded apartment for Windows COM. For everything else use the thread pool, usually through `Task`.

### The thread pool

The **thread pool** is a set of worker threads that the runtime creates on demand and reuses. You hand it small work items; it runs them on whatever thread is free. Almost everything in .NET runs on it: `Task.Run`, timer callbacks, continuations after `await` (in apps without a UI), ASP.NET Core request handling.

```csharp
// file: pool.cs
ThreadPool.GetMinThreads(out int minWorkers, out int minIo);
ThreadPool.GetMaxThreads(out int maxWorkers, out int maxIo);
Console.WriteLine($"cores:       {Environment.ProcessorCount}");
Console.WriteLine($"min threads: {minWorkers} workers, {minIo} I/O");
Console.WriteLine($"max threads: {maxWorkers} workers, {maxIo} I/O");

// Queue 6 work items and wait for them with a CountdownEvent (see section 17).
using var done = new CountdownEvent(6);
for (int i = 0; i < 6; i++)
{
    int item = i;
    ThreadPool.QueueUserWorkItem(_ =>
    {
        bool isPool = Thread.CurrentThread.IsThreadPoolThread;
        Console.WriteLine($"item {item} on a pool thread: {isPool}");
        done.Signal();
    });
}
done.Wait();
Console.WriteLine($"completed work items: {ThreadPool.CompletedWorkItemCount}");
```

```console
$ dotnet run pool.cs
cores:       12
min threads: 12 workers, 1 I/O
max threads: 32767 workers, 1000 I/O
item <any> on a pool thread: True
item <any> on a pool thread: True
item <any> on a pool thread: True
item <any> on a pool thread: True
item <any> on a pool thread: True
item <any> on a pool thread: True
completed work items: <any>
```

The order of the items is not deterministic: they run on several threads at once. Things to know about the pool:

- **Minimum threads** (default: one per logical core) is not a pre-created set: it is the number of threads the pool creates *immediately* when there is work. Above the minimum, the pool adds threads slowly (an algorithm called *hill climbing*, plus a starvation detector that adds about one thread every half second when work items are stuck in the queue).
- Each worker thread has a **local queue**. Work queued from a pool thread goes to that thread's local queue (last in, first out, good for cache locality); idle threads **steal** from other threads' queues. Work queued from outside the pool goes to a global queue.
- On Linux the "I/O threads" numbers are mostly irrelevant: asynchronous socket completions are handled by a few dedicated event-loop threads and then dispatched to worker threads.

### Thread-pool starvation

If work items *block* (call `Thread.Sleep`, `.Result`, a synchronous database call), the pool's threads are all busy doing nothing, and new work waits in the queue. This is **thread-pool starvation**, the most common cause of "the server is slow but the CPU is idle". The example below blocks 24 pool threads on a 12-core machine and measures how long a new, trivial work item waits before it runs.

```csharp
// file: starvation.cs
using System.Diagnostics;

// 1) Occupy every minimum thread twice over with blocking work.
int blockers = Environment.ProcessorCount * 2;
using var release = new ManualResetEventSlim(false);
for (int i = 0; i < blockers; i++)
    ThreadPool.QueueUserWorkItem(_ => release.Wait());   // blocks a pool thread

// 2) Queue one tiny work item and measure when it starts.
var sw = Stopwatch.StartNew();
var started = new TaskCompletionSource();
ThreadPool.QueueUserWorkItem(_ => started.SetResult());
started.Task.Wait();
Console.WriteLine($"tiny item waited {sw.ElapsedMilliseconds} ms");
Console.WriteLine($"pool threads now: {ThreadPool.ThreadCount} (min was {Environment.ProcessorCount})");
Console.WriteLine($"waited more than 1 second: {sw.ElapsedMilliseconds > 1000}");
release.Set();
```

```console
$ dotnet run starvation.cs
tiny item waited <any> ms
pool threads now: <any> (min was 12)
waited more than 1 second: True
```

A work item that should take microseconds waited for seconds, because the pool injects new threads only gradually once the minimum is used up. In a web server this shows up as requests that take seconds while the CPU sits idle. The fixes, in order of preference:

1. Do not block: use `await` all the way down (sections [4](#4-how-async-and-await-work) and [5](#5-synchronizationcontext-configureawait-and-sync-over-async-deadlocks)).
2. Run genuinely blocking long-lived loops on a dedicated thread (`TaskCreationOptions.LongRunning`, below), not on the pool.
3. As a last resort, raise the minimum with `ThreadPool.SetMinThreads` or the `System.Threading.ThreadPool.MinThreads` runtime setting. This hides the symptom; it does not remove the blocking.

[Section 28](#28-debugging-and-diagnostics) shows how to spot starvation with `dotnet-counters` (the *ThreadPool Queue Length* counter grows, *ThreadPool Thread Count* climbs slowly).

---

## 3. Task, Task&lt;T&gt; and ValueTask

A **`Task`** represents an operation that will complete in the future. A **`Task<TResult>`** also carries a result. A task is not a thread: it is a small object with a state (running, completed, faulted, canceled), an optional result or exception, and a list of *continuations* to run when it completes.

| Type | Use it for |
|---|---|
| `Task` | an async operation with no result (`async Task SaveAsync()`) |
| `Task<T>` | an async operation with a result (`async Task<Order> LoadAsync()`) |
| `ValueTask` / `ValueTask<T>` | a hot path that *usually completes synchronously* (a cache hit, a buffered read); avoids allocating a `Task` |
| `IAsyncEnumerable<T>` | a sequence produced asynchronously ([section 12](#12-async-streams-iasyncenumerablet)) |

### Creating and inspecting tasks

```csharp
// file: tasks.cs
// Ways to get a Task, and what its state looks like.
Task<int> completed = Task.FromResult(42);                    // already done, no thread used
Task failed = Task.FromException(new InvalidOperationException("boom"));
Task canceled = Task.FromCanceled(new CancellationToken(canceled: true));
Task<int> computed = Task.Run(() => 6 * 7);                   // runs on the thread pool
Task delayed = Task.Delay(50);                                // a timer, no thread used

Show("FromResult", completed);
Show("FromException", failed);
Show("FromCanceled", canceled);

await Task.WhenAll(computed, delayed);
Show("Task.Run", computed);
Show("Delay", delayed);
Console.WriteLine($"result: {computed.Result}");              // safe: the task has completed

static void Show(string name, Task t) =>
    Console.WriteLine($"{name,-14} Status={t.Status,-16} IsCompletedSuccessfully={t.IsCompletedSuccessfully} IsFaulted={t.IsFaulted} IsCanceled={t.IsCanceled}");
```

```console
$ dotnet run tasks.cs
FromResult     Status=RanToCompletion  IsCompletedSuccessfully=True IsFaulted=False IsCanceled=False
FromException  Status=Faulted          IsCompletedSuccessfully=False IsFaulted=True IsCanceled=False
FromCanceled   Status=Canceled         IsCompletedSuccessfully=False IsFaulted=False IsCanceled=True
Task.Run       Status=RanToCompletion  IsCompletedSuccessfully=True IsFaulted=False IsCanceled=False
Delay          Status=RanToCompletion  IsCompletedSuccessfully=True IsFaulted=False IsCanceled=False
result: 42
```

Notes:

- `IsCompleted` is true for all three final states (success, fault, cancel). Use `IsCompletedSuccessfully` when you mean "finished and has a result".
- `Task.CompletedTask` is a cached, already-completed `Task`. Return it from a non-async method that implements a `Task`-returning interface: `public Task FlushAsync() => Task.CompletedTask;`.
- Reading `.Result` or calling `.Wait()` on a task that is **not** complete blocks the current thread. On a completed task it is harmless. [Section 5](#5-synchronizationcontext-configureawait-and-sync-over-async-deadlocks) shows why blocking on incomplete tasks is dangerous.

### Task.Run, Task.Factory.StartNew and LongRunning

`Task.Run(work)` queues `work` to the thread pool and returns a task for it. It is the right way to start CPU-bound work in the background. `Task.Factory.StartNew` is the older, lower-level API with more options and some traps; you need it only for `TaskCreationOptions.LongRunning`, which asks for a dedicated thread instead of a pool thread.

```csharp
// file: longrunning.cs
var pooled = Task.Run(() => Thread.CurrentThread.IsThreadPoolThread);
var dedicated = Task.Factory.StartNew(
    () => Thread.CurrentThread.IsThreadPoolThread,
    CancellationToken.None,
    TaskCreationOptions.LongRunning,      // hint: give this its own thread
    TaskScheduler.Default);

Console.WriteLine($"Task.Run on a pool thread:  {await pooled}");
Console.WriteLine($"LongRunning on a pool thread: {await dedicated}");

// The StartNew trap: with an async lambda it returns Task<Task>.
Task<Task> outer = Task.Factory.StartNew(async () => { await Task.Delay(100); Console.WriteLine("inner done"); });
await outer;                               // only waits until the first await inside!
Console.WriteLine("outer awaited");
await outer.Unwrap();                      // Unwrap() gives the inner task
Console.WriteLine("inner awaited");
```

```console
$ dotnet run longrunning.cs
Task.Run on a pool thread:  True
LongRunning on a pool thread: False
outer awaited
inner done
inner awaited
```

`Task.Run` understands async lambdas and unwraps automatically; `StartNew` does not. Also note that `LongRunning` combined with an async lambda is pointless: the dedicated thread is released at the first `await`, and the rest runs on the pool.

### ValueTask and ValueTask&lt;T&gt;

`Task<T>` is a class, so every call to an async method that does not complete synchronously with a cached result allocates. `ValueTask<T>` is a struct that holds *either* a result (no allocation) *or* a `Task<T>` *or* an `IValueTaskSource<T>` (a reusable, pooled object). It pays off on hot paths that usually complete synchronously.

```csharp
// file: valuetask.cs
var cache = new PriceCache();
Console.WriteLine(await cache.GetPriceAsync("SKU-1"));   // miss: really async
Console.WriteLine(await cache.GetPriceAsync("SKU-1"));   // hit: completes synchronously, no Task allocated

// Measure allocations for many cache hits.
long before = GC.GetAllocatedBytesForCurrentThread();
decimal sum = 0;
for (int i = 0; i < 100_000; i++)
    sum += await cache.GetPriceAsync("SKU-1");
long after = GC.GetAllocatedBytesForCurrentThread();
Console.WriteLine($"sum={sum}, bytes allocated for 100,000 hits: {after - before}");

class PriceCache
{
    private readonly Dictionary<string, decimal> _prices = new();

    public ValueTask<decimal> GetPriceAsync(string sku)
    {
        if (_prices.TryGetValue(sku, out var price))
            return ValueTask.FromResult(price);            // synchronous fast path: no allocation
        return new ValueTask<decimal>(LoadAsync(sku));      // slow path wraps a real Task
    }

    private async Task<decimal> LoadAsync(string sku)
    {
        await Task.Delay(10);                               // pretend: database call
        return _prices[sku] = 9.99m;
    }
}
```

```console
$ dotnet run valuetask.cs
9.99
9.99
sum=999000.00, bytes allocated for 100,000 hits: 0
```

Zero bytes for 100,000 awaits. With `Task<decimal>` instead, each hit would allocate a new task (decimal results are not cached by the runtime; only a few values such as `true`/`false`, `null` and small `int`s are).

**Rules for consuming a `ValueTask`** (break them and you get corrupted results when the source is pooled):

- Await it **exactly once**. Do not await it twice, do not await it concurrently.
- Do not call `.Result` / `.GetAwaiter().GetResult()` unless `IsCompletedSuccessfully` is true.
- If you need to do any of those things, convert it once with `.AsTask()` and use the task.

Default to `Task`/`Task<T>`. Choose `ValueTask` for an interface or hot method where measurements show the synchronous path dominates (for example `Stream.ReadAsync(Memory<byte>)` and `IAsyncEnumerator<T>.MoveNextAsync()` return `ValueTask`).

---

## 4. How async and await work

### What the compiler does

An `async` method is rewritten by the compiler into a **state machine**: a struct with a field for every local variable that lives across an `await`, a `state` integer, and a `MoveNext()` method that contains your code cut into pieces at every `await`.

When execution reaches `await someTask`:

1. It calls `someTask.GetAwaiter()` and checks `IsCompleted`.
2. **If already complete**, it continues synchronously, like a normal method call. No thread switch, no allocation.
3. **If not complete**, it saves the state, registers `MoveNext` as a continuation on the awaiter, and **returns** to its caller. The caller receives an incomplete `Task`. The current thread is now free to do other work.
4. When the awaited operation completes, the continuation runs `MoveNext()`, which jumps to the saved state and resumes after the `await`, possibly on a *different thread*.

The next example makes those steps visible by printing the thread ID around awaits.

```csharp
// file: awaitflow.cs
Log("Main: before calling DoWorkAsync");
Task work = DoWorkAsync();
Log($"Main: DoWorkAsync returned a task, IsCompleted={work.IsCompleted}");
await work;
Log("Main: after await");

static async Task DoWorkAsync()
{
    Log("DoWorkAsync: start (runs synchronously on the caller's thread)");
    await Task.CompletedTask;                  // already complete: continues synchronously
    Log("DoWorkAsync: after awaiting a completed task (same thread)");
    await Task.Delay(100);                     // not complete: method returns to caller here
    Log("DoWorkAsync: after Task.Delay (resumed by a timer callback on a pool thread)");
}

static void Log(string message) =>
    Console.WriteLine($"[pool={Thread.CurrentThread.IsThreadPoolThread,-5}] {message}");
```

```console
$ dotnet run awaitflow.cs
[pool=False] Main: before calling DoWorkAsync
[pool=False] DoWorkAsync: start (runs synchronously on the caller's thread)
[pool=False] DoWorkAsync: after awaiting a completed task (same thread)
[pool=False] Main: DoWorkAsync returned a task, IsCompleted=False
[pool=True ] DoWorkAsync: after Task.Delay (resumed by a timer callback on a pool thread)
[pool=True ] Main: after await
```

Two things surprise newcomers:

- Everything before the first *incomplete* await runs **synchronously** on the caller's thread. An `async` method that does heavy CPU work before its first `await` blocks its caller for that time.
- After an await, the method can continue on another thread. In a console app or ASP.NET Core there is no `SynchronizationContext`, so continuations run on whatever pool thread completed the operation. Thread-affine things (thread-local variables, `Monitor` locks) do not survive an `await`.

### Writing the state machine by hand

Seeing a hand-written equivalent removes the magic. This is roughly what the compiler generates (the real code uses a struct, a builder type and pooled boxes, but the idea is identical):

```csharp
// file: statemachine.cs
// The method we "compile":   async Task<int> AddSlowlyAsync(int a, int b)
//                            { await Task.Delay(50); int sum = a + b; await Task.Delay(50); return sum * 10; }
Console.WriteLine(await AddSlowlyAsync(2, 3));

static Task<int> AddSlowlyAsync(int a, int b)
{
    var sm = new AddSlowlyStateMachine { A = a, B = b, State = 0 };
    sm.MoveNext();                 // run until the first incomplete await
    return sm.Completion.Task;     // the caller gets this task immediately
}

class AddSlowlyStateMachine
{
    public int A, B, State, Sum;
    public TaskCompletionSource<int> Completion = new();
    private System.Runtime.CompilerServices.TaskAwaiter _awaiter;

    public void MoveNext()
    {
        try
        {
            switch (State)
            {
                case 0:
                    _awaiter = Task.Delay(50).GetAwaiter();
                    if (!_awaiter.IsCompleted) { State = 1; _awaiter.OnCompleted(MoveNext); return; }
                    goto case 1;
                case 1:
                    _awaiter.GetResult();                 // rethrows if the Delay failed
                    Sum = A + B;                          // a local that lives across an await -> field
                    _awaiter = Task.Delay(50).GetAwaiter();
                    if (!_awaiter.IsCompleted) { State = 2; _awaiter.OnCompleted(MoveNext); return; }
                    goto case 2;
                case 2:
                    _awaiter.GetResult();
                    Completion.SetResult(Sum * 10);
                    return;
            }
        }
        catch (Exception ex) { Completion.SetException(ex); }
    }
}
```

```console
$ dotnet run statemachine.cs
50
```

Consequences you can now explain:

- Exceptions thrown inside an `async` method are **caught and stored in the returned task**, not thrown to the caller at call time. They appear when you `await` the task. (Argument validation in an async method therefore throws late; [section 10](#10-exceptions-in-async-code) shows how to throw early.)
- An `async` method that never hits an incomplete await completes synchronously and still returns a `Task` (cached for common results, otherwise allocated).
- `await` works on anything with a `GetAwaiter()` method that returns a type with `IsCompleted`, `OnCompleted` and `GetResult`. You can make your own types awaitable, and extension methods count too.

### Eliding async/await

You can sometimes return the inner task directly instead of awaiting it:

```csharp
// With async/await: small state machine, correct exception and using semantics
public async Task<string> ReadConfigAsync(string path) => await File.ReadAllTextAsync(path);

// Elided: no state machine
public Task<string> ReadConfigFastAsync(string path) => File.ReadAllTextAsync(path);
```

Eliding is fine for trivial pass-through methods. Do **not** elide when the method has a `using`, a `try`/`catch`/`finally`, or a lock: the method would return (and dispose the resource or leave the `try`) before the task completes. The example below shows the bug.

```csharp
// file: elide.cs
try
{
    Console.WriteLine(await WithAwait());
    Console.WriteLine(await Elided());
}
catch (ObjectDisposedException ex)
{
    Console.WriteLine($"Elided version failed: {ex.GetType().Name}");
}

static async Task<int> WithAwait()
{
    using var stream = new SlowStream();
    return await stream.ReadSlowAsync();      // stream disposed AFTER the read completes
}

static Task<int> Elided()
{
    using var stream = new SlowStream();
    return stream.ReadSlowAsync();            // stream disposed as soon as we return the task!
}

class SlowStream : IDisposable
{
    private bool _disposed;
    public async Task<int> ReadSlowAsync()
    {
        await Task.Delay(50);
        ObjectDisposedException.ThrowIf(_disposed, this);
        return 1;
    }
    public void Dispose() => _disposed = true;
}
```

```console
$ dotnet run elide.cs
1
Elided version failed: ObjectDisposedException
```

### Async all the way

Once a method is async, its callers should be async too, up to the entry point (`async Task Main`, a top-level `await`, an ASP.NET Core endpoint, an event handler). Mixing in a blocking `.Result` in the middle of the chain causes starvation ([section 2](#2-threads-and-the-thread-pool)) or deadlocks ([section 5](#5-synchronizationcontext-configureawait-and-sync-over-async-deadlocks)). Naming convention: methods that return an awaitable end in `Async` (`SaveAsync`, `ReadLinesAsync`); keep a synchronous twin only if the underlying API has a real synchronous version.

---

## 5. SynchronizationContext, ConfigureAwait and sync-over-async deadlocks

### What a SynchronizationContext is

A **`SynchronizationContext`** is an object that decides *where* a continuation runs. UI frameworks install one so that code after `await` returns to the UI thread (only that thread may touch controls):

| Environment | `SynchronizationContext.Current` | Where code after `await` runs |
|---|---|---|
| Console app, worker service | `null` | any thread-pool thread |
| ASP.NET Core | `null` | any thread-pool thread |
| WPF, WinForms, MAUI, Avalonia | a single-threaded UI context | back on the UI thread |
| Blazor (Server and WebAssembly) | a renderer context that runs one piece of work at a time | the component's context |
| Classic ASP.NET (.NET Framework) | `AspNetSynchronizationContext` | the request's context, one at a time |

When you write `await task`, the awaiter captures `SynchronizationContext.Current` (or, if there is none, the current `TaskScheduler` if it is not the default). When the task completes, the continuation is *posted* back to that context.

### ConfigureAwait(false)

`await task.ConfigureAwait(false)` says: "I do not need to come back to the captured context; continue wherever the task completed." Use it in **library code** that does not touch UI elements or context-bound state: it avoids an unnecessary hop to the UI thread and prevents the deadlock below. In application code (ASP.NET Core endpoints, console apps) there is no context, so it changes nothing; many teams omit it there.

.NET 8 added `ConfigureAwaitOptions` for more control:

| Option | Effect |
|---|---|
| `None` | same as `ConfigureAwait(false)` |
| `ContinueOnCapturedContext` | same as `ConfigureAwait(true)` (the default) |
| `SuppressThrowing` | do not throw if the task faulted or was canceled (only for non-generic `Task`) |
| `ForceYielding` | always yield, even if the task is already complete (like `Task.Yield()`) |

### The classic deadlock, reproduced

The deadlock needs two things: a single-threaded context, and code that **blocks** that one thread waiting for a task whose continuation needs **the same thread**. Real UI frameworks are not available on Linux, so the example builds a minimal single-threaded context: a thread that processes a queue of callbacks, which is exactly what a WPF dispatcher or WinForms message loop does.

```csharp
// file: deadlock.cs
using System.Collections.Concurrent;

Console.WriteLine("1) .Result on the UI thread, library awaits WITHOUT ConfigureAwait(false):");
Console.WriteLine(RunOnUiThread(() => GetGreetingAsync(configureAwait: true).Result, TimeSpan.FromSeconds(2)));

Console.WriteLine("2) .Result on the UI thread, library awaits WITH ConfigureAwait(false):");
Console.WriteLine(RunOnUiThread(() => GetGreetingAsync(configureAwait: false).Result, TimeSpan.FromSeconds(2)));

static async Task<string> GetGreetingAsync(bool configureAwait)
{
    await Task.Delay(100).ConfigureAwait(configureAwait);   // continuation wants the captured context?
    return "   hello";
}

// Runs 'work' on a dedicated thread that has a single-threaded SynchronizationContext installed,
// like a UI thread. Returns the result, or "   DEADLOCK" if it does not finish in time.
static string RunOnUiThread(Func<string> work, TimeSpan timeout)
{
    string result = "   DEADLOCK (gave up waiting)";
    var ui = new Thread(() =>
    {
        var ctx = new SingleThreadContext();
        SynchronizationContext.SetSynchronizationContext(ctx);
        ctx.Post(_ => { result = work(); ctx.Complete(); }, null);
        ctx.RunLoop();                                        // the "message loop"
    }) { IsBackground = true };
    ui.Start();
    ui.Join(timeout);
    return result;
}

sealed class SingleThreadContext : SynchronizationContext
{
    private readonly BlockingCollection<(SendOrPostCallback, object?)> _queue = new();
    public override void Post(SendOrPostCallback d, object? state) => _queue.Add((d, state));
    public void Complete() => _queue.CompleteAdding();
    public void RunLoop()
    {
        foreach (var (callback, state) in _queue.GetConsumingEnumerable())
            callback(state);
    }
}
```

```console
$ dotnet run deadlock.cs
1) .Result on the UI thread, library awaits WITHOUT ConfigureAwait(false):
   DEADLOCK (gave up waiting)
2) .Result on the UI thread, library awaits WITH ConfigureAwait(false):
   hello
```

What happens in case 1, step by step:

1. The UI thread calls `GetGreetingAsync()`. It starts the delay, captures the UI context, and returns an incomplete task.
2. The UI thread calls `.Result` and **blocks**, waiting for the task.
3. After 100 ms the delay completes. The continuation (`return "hello"`) is *posted* to the UI context's queue.
4. Nobody processes that queue: the only thread that could is blocked in step 2. Neither side can make progress.

In case 2 the continuation runs on a pool thread, completes the task, and `.Result` returns. But the real fix is not `ConfigureAwait(false)` everywhere; it is **not blocking**: make the caller `async` and `await`. `ConfigureAwait(false)` in libraries is a defense for callers who block anyway.

In ASP.NET Core and console apps this exact deadlock cannot happen (no context), but sync-over-async still blocks a pool thread per call and leads to starvation under load.

### When you really must call async code synchronously

Sometimes an interface forces a synchronous signature (an old plugin API, a `Dispose` method, a constructor). Options, from best to worst:

1. Change the interface: add `IAsyncDisposable`, an async factory method (`static async Task<Foo> CreateAsync()`), or an async overload.
2. Use a synchronous API if one exists (many .NET APIs have both).
3. Block with `task.GetAwaiter().GetResult()` (it throws the original exception instead of an `AggregateException`) and make sure every await underneath uses `ConfigureAwait(false)`, or wrap the call: `Task.Run(() => FooAsync()).GetAwaiter().GetResult()` so the async code starts on the pool without the caller's context. Both still waste a thread.

---

## 6. async void, fire-and-forget and Task.Run

### Why async void is dangerous

An `async void` method returns nothing the caller can await. Two consequences:

- The caller cannot know when it finished.
- An exception thrown inside it has no task to be stored in. It is re-thrown on the `SynchronizationContext` that was current when the method started, or, if there was none, **on the thread pool, where it crashes the process**.

```csharp
// file: asyncvoid.cs
try
{
    FireAndForgetVoid();                   // returns at the first await; caller cannot catch later errors
    Console.WriteLine("Called the async void method, no exception here.");
}
catch (Exception ex)
{
    Console.WriteLine($"never printed: {ex.Message}");
}
await Task.Delay(500);                    // the process dies while we wait
Console.WriteLine("never reached");

static async void FireAndForgetVoid()
{
    await Task.Delay(100);
    throw new InvalidOperationException("thrown from async void");
}
```

```console
$ dotnet run asyncvoid.cs; echo "exit code: $?"
Called the async void method, no exception here.
Unhandled exception. System.InvalidOperationException: thrown from async void
...
exit code: 134
```

Exit code 134 means the process aborted (`SIGABRT`) because of an unhandled exception. The `try`/`catch` around the call is useless.

Rules:

- Use `async void` **only** for event handlers whose signature you cannot change (`button.Click += async (s, e) => ...`), and put a `try`/`catch` inside them.
- Watch for lambdas that silently become `async void`: passing an async lambda to a parameter of type `Action` (for example `List<T>.ForEach(async x => ...)`, `new Timer(async _ => ...)`, `Parallel.ForEach(items, async x => ...)`) creates an `async void` delegate. The call "finishes" immediately while the work is still running, and exceptions crash the process. [Section 14](#14-data-parallelism-parallelfor-foreach-and-foreachasync) shows the `Parallel.ForEach` case.

### Fire-and-forget done safely

Sometimes you really want to start work and not wait for it (send a metric, warm a cache). An unobserved `Task` is safer than `async void` because exceptions stay in the task, but they are then silently lost. Make the intent explicit and observe the failure:

```csharp
// file: fireforget.cs
var tracker = new BackgroundTasks();
tracker.Run(() => SendMetricAsync(ok: true), "metric-ok");
tracker.Run(() => SendMetricAsync(ok: false), "metric-bad");
Console.WriteLine("request handled, not waiting for metrics");
await tracker.DrainAsync();               // at shutdown: wait for what is still running
Console.WriteLine("drained");

static async Task SendMetricAsync(bool ok)
{
    await Task.Delay(50);
    if (!ok) throw new HttpRequestException("metrics endpoint down");
}

sealed class BackgroundTasks
{
    private readonly List<Task> _running = new();
    private readonly Lock _gate = new();

    public void Run(Func<Task> work, string name)
    {
        Task task = Task.Run(async () =>
        {
            try { await work(); }
            catch (Exception ex) { Console.WriteLine($"background '{name}' failed: {ex.Message}"); }
        });
        lock (_gate) _running.Add(task);
    }

    public Task DrainAsync()
    {
        lock (_gate) return Task.WhenAll(_running);
    }
}
```

```console
$ dotnet run fireforget.cs
request handled, not waiting for metrics
background 'metric-bad' failed: metrics endpoint down
drained
```

In a hosted app, prefer a queue drained by a `BackgroundService` ([section 26](#26-background-work-in-applications)) so that work survives the request and shutdown waits for it. Writing `_ = SomethingAsync();` (a *discard*) is the idiomatic way to say "I am deliberately not awaiting this" and silences the compiler warning CS4014, but it does not handle exceptions for you.

### Task.Run: when to use it and when not

| Situation | Use `Task.Run`? |
|---|---|
| UI app: run a CPU-heavy computation without freezing the window | **Yes**: `var result = await Task.Run(() => Compute(data));` |
| Start several CPU-bound computations in parallel and await them | Yes (or `Parallel`, [section 14](#14-data-parallelism-parallelfor-foreach-and-foreachasync)) |
| Wrap an I/O call that already has an async version | **No**: call the async API directly |
| Wrap a synchronous I/O call to "make it async" in a library | **No**: this is "fake async"; it just blocks a pool thread instead. Expose the sync method and let the caller decide |
| In an ASP.NET Core request handler, offload CPU work | Usually **no**: the request is already on a pool thread; `Task.Run` adds a thread switch and frees nothing |

The example below shows why "async over sync" gives no benefit: wrapping a blocking call in `Task.Run` still consumes one pool thread per concurrent call, while real async I/O (here represented by `Task.Delay`, which uses a timer and no thread) consumes none.

```csharp
// file: fakeasync.cs
using System.Diagnostics;

ThreadPool.SetMinThreads(4, 4);           // make the effect visible quickly
ThreadPool.SetMaxThreads(4, 4);           // a tiny pool: 4 threads

var sw = Stopwatch.StartNew();
await Task.WhenAll(Enumerable.Range(0, 40).Select(_ => Task.Delay(200)));
Console.WriteLine($"40 real async waits on a 4-thread pool:  ~{Round(sw.ElapsedMilliseconds)} ms");

sw.Restart();
await Task.WhenAll(Enumerable.Range(0, 40).Select(_ => Task.Run(() => Thread.Sleep(200))));
Console.WriteLine($"40 fake async waits on a 4-thread pool: ~{Round(sw.ElapsedMilliseconds)} ms");

static long Round(long ms) => (ms + 100) / 200 * 200;   // round to 200 ms steps for stable output
```

```console
$ dotnet run fakeasync.cs
40 real async waits on a 4-thread pool:  ~200 ms
40 fake async waits on a 4-thread pool: ~2000 ms
```

Forty real asynchronous waits overlap completely: no thread is held during a wait. Forty `Thread.Sleep` calls wrapped in `Task.Run` can only run four at a time, so they take ten rounds.

---

## 7. Runtime async in .NET 11

Since C# 5 the compiler has generated a state machine for every `async` method (section 4). .NET 11 ships **runtime async**: the runtime itself knows how to suspend and resume async methods, and the compiler emits much simpler code. Benefits: fewer allocations, smaller code, cleaner stack traces in profilers and debuggers, and better debugger stepping.

Status in .NET 11 (checked against the "What's new in .NET 11 runtime" page, December 2026):

- The .NET 11 runtime libraries themselves are compiled with runtime async.
- For **your** code it is **opt-in** for projects that target `net11.0`: set `<Features>runtime-async=on</Features>` in the project file (no preview flag is needed any more). To opt out explicitly use `<UseRuntimeAsync>false</UseRuntimeAsync>`.
- It works with Native AOT and ReadyToRun.
- The semantics of `async`/`await` do not change: same `Task` types, same exception behavior, same `SynchronizationContext` and `ConfigureAwait` rules. Everything in this guide applies either way.
- On .NET 10 LTS it is not available.

The visible difference is in *live* stack traces (what `new StackTrace()`, a profiler or the debugger sees), not in exception stack traces, which were already cleaned up. In a file-based app the feature is enabled with a `#:property` directive. (The example uses `DiagnosticMethodInfo.Create(frame)` rather than `frame.GetMethod()`: file-based apps are trim- and AOT-checked by default, and `GetMethod()` triggers trimming warning IL2026; [guide 10](10-performance-and-low-level.md) explains why.)

```csharp
// file: runtimeasync-off.cs
using System.Diagnostics;

await OuterAsync();

static async Task OuterAsync() { await Task.CompletedTask; await InnerAsync(); }
static async Task InnerAsync()
{
    await Task.CompletedTask;
    var frames = new StackTrace().GetFrames().Select(f => DiagnosticMethodInfo.Create(f)?.Name);
    Console.WriteLine(string.Join(" <- ", frames));
}
```

```csharp
// file: runtimeasync-on.cs
#:property Features=runtime-async=on
using System.Diagnostics;

await OuterAsync();

static async Task OuterAsync() { await Task.CompletedTask; await InnerAsync(); }
static async Task InnerAsync()
{
    await Task.CompletedTask;
    var frames = new StackTrace().GetFrames().Select(f => DiagnosticMethodInfo.Create(f)?.Name);
    Console.WriteLine(string.Join(" <- ", frames));
}
```

```console
$ dotnet run runtimeasync-off.cs
MoveNext <- Start <- <<Main>$>g__InnerAsync|0_1 <- MoveNext <- Start <- <<Main>$>g__OuterAsync|0_0 <- MoveNext <- Start <- <Main>$ <- <Main>
$ dotnet run runtimeasync-on.cs
<<Main>$>g__InnerAsync|0_1 <- <<Main>$>g__OuterAsync|0_0 <- <Main>$ <- <Main>
```

With the classic compiler-generated state machines, every async method appears as three frames: the stub method you wrote (`InnerAsync`, now just a launcher), the builder's `Start`, and the state machine's `MoveNext` (which holds your code). With runtime async, the stack is the plain call chain. (After a *real* suspension, for example `await Task.Delay(1)`, both modes show only the resumed method on top of thread-pool frames: the callers are not on the stack any more, they are waiting in continuations.)

When to turn it on: new services on .NET 11 that want lower async overhead and better diagnostics. Measure ([guide 10](10-performance-and-low-level.md) shows BenchmarkDotNet) before and after, and keep in mind that a library you ship for .NET 10 consumers cannot depend on it.

---

## 8. Composing tasks: WhenAll, WhenAny, WhenEach and timeouts

### Start first, await later

The most common performance bug in async code is awaiting independent operations one after another. Each `await` waits for the previous call before *starting* the next one.

```csharp
// file: sequential.cs
using System.Diagnostics;

var sw = Stopwatch.StartNew();
var a = await GetAsync("customer", 300);
var b = await GetAsync("orders", 300);
var c = await GetAsync("prices", 300);
Console.WriteLine($"sequential: {a}, {b}, {c} in ~{Round(sw.ElapsedMilliseconds)} ms");

sw.Restart();
Task<string> ta = GetAsync("customer", 300);    // all three start now
Task<string> tb = GetAsync("orders", 300);
Task<string> tc = GetAsync("prices", 300);
string[] all = await Task.WhenAll(ta, tb, tc);  // results in the order of the arguments
Console.WriteLine($"concurrent: {string.Join(", ", all)} in ~{Round(sw.ElapsedMilliseconds)} ms");

static async Task<string> GetAsync(string what, int ms) { await Task.Delay(ms); return what; }
static long Round(long ms) => (ms + 150) / 300 * 300;
```

```console
$ dotnet run sequential.cs
sequential: customer, orders, prices in ~900 ms
concurrent: customer, orders, prices in ~300 ms
```

After `await Task.WhenAll(...)`, the individual tasks are complete, so reading `await ta` or `ta.Result` again is instant and safe. With different result types, start the tasks, await `Task.WhenAll(ta, tb)` (the non-generic overload), then read each result with `await`.

### Task.WhenAll and errors

`Task.WhenAll` waits for **all** tasks, even when some fail. The resulting task is faulted with *all* exceptions, but `await` rethrows only the **first** one. To see all of them, keep a reference to the `WhenAll` task and read its `Exception` property.

```csharp
// file: whenall-errors.cs
Task t1 = FailAsync("db", 100);
Task t2 = FailAsync("cache", 50);
Task t3 = Task.Delay(150);
Task all = Task.WhenAll(t1, t2, t3);
try
{
    await all;
}
catch (Exception ex)
{
    Console.WriteLine($"await threw only one: {ex.Message}");
    Console.WriteLine($"all.Exception holds {all.Exception!.InnerExceptions.Count}:");
    foreach (var inner in all.Exception.InnerExceptions)
        Console.WriteLine($"  - {inner.Message}");
    Console.WriteLine($"t3 still ran to the end: {t3.IsCompletedSuccessfully}");
}

static async Task FailAsync(string what, int ms) { await Task.Delay(ms); throw new InvalidOperationException($"{what} failed"); }
```

```console
$ dotnet run whenall-errors.cs
await threw only one: cache failed
all.Exception holds 2:
  - cache failed
  - db failed
t3 still ran to the end: True
```

Do not depend on *which* exception `await` throws. On .NET 11 the exceptions are collected in the order the tasks failed (here `cache`, which failed after 50 ms, before `db`), and the documentation does not promise any order. If you need to react to a specific failure, inspect `all.Exception.InnerExceptions` or the individual tasks (`t1.IsFaulted`, `t1.Exception`).

### Task.WhenAny: first to finish

`Task.WhenAny` completes when **any** of the tasks completes and returns *that task* (it never throws itself; await the returned task to get its result or exception). Typical uses: racing replicas, and "whichever comes first".

```csharp
// file: whenany.cs
using var cts = new CancellationTokenSource();
var replicas = new[] { ("eu-west", 300), ("us-east", 120), ("ap-south", 500) };
var tasks = replicas.Select(r => QueryAsync(r.Item1, r.Item2, cts.Token)).ToList();

Task<string> winner = await Task.WhenAny(tasks);
Console.WriteLine($"fastest: {await winner}");
cts.Cancel();                                        // stop the losers

try { await Task.WhenAll(tasks); }
catch (OperationCanceledException) { }
Console.WriteLine(string.Join(", ", tasks.Select(t => t.Status)));

static async Task<string> QueryAsync(string region, int ms, CancellationToken ct)
{
    await Task.Delay(ms, ct);
    return region;
}
```

```console
$ dotnet run whenany.cs
fastest: us-east
Canceled, RanToCompletion, Canceled
```

Always cancel or at least observe the losing tasks; otherwise they keep running and any exception they throw goes unobserved.

### Task.WhenEach: process results as they complete (.NET 9+)

Before .NET 9, processing tasks in completion order meant a `while` loop with `WhenAny` and `List.Remove`, which is O(n²). `Task.WhenEach` returns an `IAsyncEnumerable<Task<T>>` that yields each task as it completes.

```csharp
// file: wheneach.cs
var downloads = new[] { ("a.csv", 300), ("b.csv", 100), ("c.csv", 200) }
    .Select(f => DownloadAsync(f.Item1, f.Item2));

await foreach (Task<string> done in Task.WhenEach(downloads))
{
    Console.WriteLine($"finished: {await done}");   // done is already complete; await gets result or throws
}

static async Task<string> DownloadAsync(string name, int ms) { await Task.Delay(ms); return name; }
```

```console
$ dotnet run wheneach.cs
finished: b.csv
finished: c.csv
finished: a.csv
```

### Timeouts: WaitAsync and CancelAfter

`task.WaitAsync(timeout)` (.NET 6+) returns a task that completes like the original, or faults with `TimeoutException` when the time runs out. Important: it **stops waiting**, it does **not stop the operation**. The original work keeps running. To actually stop it, pass a `CancellationToken` that you cancel after a timeout ([section 9](#9-cancellation)).

```csharp
// file: timeout.cs
Task<string> slow = SlowAsync();
try
{
    string s = await slow.WaitAsync(TimeSpan.FromMilliseconds(100));
}
catch (TimeoutException)
{
    Console.WriteLine($"gave up waiting; the operation is still running: {!slow.IsCompleted}");
}
Console.WriteLine($"it eventually finished anyway: {await slow}");

// The cooperative way: the operation itself stops.
using var cts = new CancellationTokenSource(TimeSpan.FromMilliseconds(100));
try
{
    await SlowAsync(cts.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("operation canceled by the timeout token");
}

static async Task<string> SlowAsync(CancellationToken ct = default)
{
    await Task.Delay(300, ct);
    return "slow result";
}
```

```console
$ dotnet run timeout.cs
gave up waiting; the operation is still running: True
it eventually finished anyway: slow result
operation canceled by the timeout token
```

`WaitAsync` also has overloads with a `CancellationToken` and a `TimeProvider`. The `TimeProvider` overload lets tests advance time instantly with `FakeTimeProvider` ([section 21](#21-timers-and-timeprovider)).

### Task.Delay and Task.Yield

- `Task.Delay(ms, ct)` is an asynchronous sleep: it uses a timer, holds no thread, and can be canceled. Never use `Thread.Sleep` in async code.
- `await Task.Yield()` forces the method to return to its caller and continue later (on the pool, or posted to the current context). Use it rarely, for example to make sure a method returns an incomplete task before it starts long synchronous work, or to let a UI repaint between chunks of work.

---

## 9. Cancellation

.NET uses **cooperative cancellation**: nobody can kill a running operation from the outside. Instead, the caller signals a request, and the operation checks for that request and stops itself cleanly. Two types do this:

- **`CancellationTokenSource`** (CTS): owned by whoever decides to cancel. It has `Cancel()`, `CancelAsync()`, `CancelAfter(...)` and the `Token` property. It is `IDisposable` (it may own a timer).
- **`CancellationToken`**: a small struct handed to the operation. It can only *observe*: `IsCancellationRequested`, `ThrowIfCancellationRequested()`, `Register(callback)`, `WaitHandle`.

By convention, the last parameter of every async method is `CancellationToken cancellationToken = default` (often named `ct`), and you **pass it down** to every async call you make.

### The basics

```csharp
// file: cancel-basics.cs
using var cts = new CancellationTokenSource();
cts.CancelAfter(TimeSpan.FromMilliseconds(500));     // cancel automatically after 500 ms

try
{
    await ProcessAsync(Enumerable.Range(1, 10), cts.Token);
}
catch (OperationCanceledException ex) when (ex.CancellationToken == cts.Token)
{
    Console.WriteLine("processing was canceled");
}

static async Task ProcessAsync(IEnumerable<int> items, CancellationToken ct)
{
    foreach (var item in items)
    {
        ct.ThrowIfCancellationRequested();              // check between steps of CPU or mixed work
        await Task.Delay(200, ct);                      // pass the token to every async API
        Console.WriteLine($"processed {item}");
    }
}
```

```console
$ dotnet run cancel-basics.cs
processed 1
processed 2
processing was canceled
```

How cancellation surfaces:

- APIs that observe a canceled token throw **`OperationCanceledException`** (OCE) or its subclass **`TaskCanceledException`**. Always catch the base type `OperationCanceledException`.
- An `async` method that throws OCE for its own token ends in the **`Canceled`** state, not `Faulted`.
- The `when (ex.CancellationToken == cts.Token)` filter distinguishes "we canceled" from "something else timed out" (for example an `HttpClient` timeout also throws a `TaskCanceledException`).

### Making your own code cancelable

Three ways to react to a token, depending on what the code does:

| Code shape | How to observe the token |
|---|---|
| Loop of CPU work | `ct.ThrowIfCancellationRequested()` every iteration (or every N iterations if iterations are tiny) |
| Calls to async APIs | Pass `ct` to each call |
| Wait on something that has no token parameter (a callback API, a legacy library) | `using var reg = ct.Register(() => thing.Abort());` |
| An awaitable that ignores tokens | `await task.WaitAsync(ct)`: stops *waiting* (the work continues) |

```csharp
// file: cancel-register.cs
// A legacy "client" with Start/Abort but no CancellationToken support.
var client = new LegacyDownloader();
using var cts = new CancellationTokenSource(TimeSpan.FromMilliseconds(100));

using (cts.Token.Register(() => client.Abort()))     // callback runs when the token is canceled
{
    Console.WriteLine(await client.DownloadAsync());
}

class LegacyDownloader
{
    private volatile bool _aborted;
    public void Abort() { _aborted = true; Console.WriteLine("Abort() called by the token callback"); }
    public async Task<string> DownloadAsync()
    {
        for (int i = 0; i < 10; i++)
        {
            if (_aborted) return $"aborted after {i} chunks";
            await Task.Delay(30);
        }
        return "complete";
    }
}
```

```console
$ dotnet run cancel-register.cs
Abort() called by the token callback
aborted after <any> chunks
```

Dispose the registration (the `using`) when the operation finishes, otherwise the callback stays registered on a long-lived token and leaks.

### Linked tokens: combine a caller's token with your own timeout

A method often has two reasons to stop: the caller canceled (an HTTP request was aborted) **or** an internal timeout expired. `CancellationTokenSource.CreateLinkedTokenSource` creates a source that is canceled when any of its parent tokens is canceled.

```csharp
// file: cancel-linked.cs
using var caller = new CancellationTokenSource();

// Case 1: our own 200 ms timeout fires first
Console.WriteLine(await FetchWithTimeoutAsync(500, caller.Token));

// Case 2: the caller cancels first
caller.CancelAfter(50);
try { await FetchWithTimeoutAsync(500, caller.Token); }
catch (OperationCanceledException) { Console.WriteLine("caller canceled: exception propagates"); }

static async Task<string> FetchWithTimeoutAsync(int workMs, CancellationToken ct)
{
    using var timeout = CancellationTokenSource.CreateLinkedTokenSource(ct);
    timeout.CancelAfter(TimeSpan.FromMilliseconds(200));
    try
    {
        await Task.Delay(workMs, timeout.Token);
        return "ok";
    }
    catch (OperationCanceledException) when (!ct.IsCancellationRequested)
    {
        return "our own timeout fired: returning a fallback";   // translate timeout, let caller cancel flow up
    }
}
```

```console
$ dotnet run cancel-linked.cs
our own timeout fired: returning a fallback
caller canceled: exception propagates
```

The exception filter `when (!ct.IsCancellationRequested)` is the standard way to tell the two causes apart. Dispose linked sources: they register callbacks on the parent tokens.

### Cancel, CancelAsync, TryReset and callbacks

- `Cancel()` runs all registered callbacks **synchronously on the calling thread** before it returns. A slow callback delays the canceler. `CancelAsync()` (.NET 8+) runs them on the thread pool.
- `CancellationTokenSource.TryReset()` (.NET 6+) lets you reuse a source whose token was **not** canceled (useful for pooling sources in hot loops). It returns `false` once canceled.
- `CancellationToken.None` (same as `default`) can never be canceled. `token.CanBeCanceled` tells you whether checking it is worth anything.
- `ct.UnsafeRegister` skips capturing the `ExecutionContext`; `ct.Register` with a `(state, token)` callback avoids a closure allocation.
- `ct.WaitHandle` gives a `WaitHandle` for legacy `WaitHandle.WaitAny` code.

```csharp
// file: cancel-callbacks.cs
using var cts = new CancellationTokenSource();
cts.Token.Register(() => Console.WriteLine($"callback 1 on thread {Environment.CurrentManagedThreadId == MainThread.Id}"));
cts.Token.Register(() => Console.WriteLine("callback 2"));
Console.WriteLine("calling Cancel()");
cts.Cancel();                                    // callbacks run now, in reverse registration order
Console.WriteLine("Cancel() returned");

Console.WriteLine($"TryReset after cancel: {cts.TryReset()}");
using var fresh = new CancellationTokenSource();
Console.WriteLine($"TryReset when not canceled: {fresh.TryReset()}");

static class MainThread { public static readonly int Id = Environment.CurrentManagedThreadId; }
```

```console
$ dotnet run cancel-callbacks.cs
calling Cancel()
callback 2
callback 1 on thread True
Cancel() returned
TryReset after cancel: False
TryReset when not canceled: True
```

Callbacks run in **reverse** registration order (last registered, first called), synchronously inside `Cancel()`, on the canceling thread.

### Cancellation in ASP.NET Core and the host

You rarely create the top-level token yourself:

- ASP.NET Core binds a `CancellationToken` parameter of an endpoint to `HttpContext.RequestAborted`: it is canceled when the client disconnects ([guide 07](07-aspnet-core.md)).
- `BackgroundService.ExecuteAsync(CancellationToken stoppingToken)` receives a token canceled at shutdown; `IHostApplicationLifetime.ApplicationStopping` exposes the same signal ([guide 06](06-hosting-di-config-logging.md)).
- In a console app, `Console.CancelKeyPress` (Ctrl+C) or `PosixSignalRegistration` can drive a CTS.

### What should *not* be canceled

Do not pass the request token into operations that must finish once started, such as writing an audit record after the payment succeeded, or into compensating actions. Use `CancellationToken.None` (or a separate shutdown token) there and say so in a comment.

---

## 10. Exceptions in async code

### Where exceptions go

| Code | Exception thrown... |
|---|---|
| `async Task` method throws | stored in the task; rethrown at `await` |
| `await t` on a faulted task | the **first** inner exception, with its original stack trace |
| `t.Wait()`, `t.Result` | an **`AggregateException`** wrapping the inner exception(s) |
| `t.GetAwaiter().GetResult()` | the first inner exception, unwrapped (like `await`) |
| `async void` method throws | on the captured `SynchronizationContext`, or crashes the process |
| A task fails and nobody ever looks | silently lost (see *unobserved* below) |

```csharp
// file: exceptions.cs
Task failing = ThrowAsync();

try { await failing; }
catch (Exception ex) { Console.WriteLine($"await:                    {ex.GetType().Name}: {ex.Message}"); }

try { failing.Wait(); }
catch (Exception ex) { Console.WriteLine($"Wait():                   {ex.GetType().Name} -> {ex.InnerException!.GetType().Name}"); }

try { failing.GetAwaiter().GetResult(); }
catch (Exception ex) { Console.WriteLine($"GetAwaiter().GetResult(): {ex.GetType().Name}"); }

// AggregateException.Flatten and Handle
var nested = new AggregateException(new InvalidOperationException("a"),
    new AggregateException(new TimeoutException("b"), new ArgumentException("c")));
Console.WriteLine($"flattened: {string.Join(", ", nested.Flatten().InnerExceptions.Select(e => e.GetType().Name))}");
try
{
    nested.Flatten().Handle(e => e is not ArgumentException);   // handled = true for all but ArgumentException
}
catch (AggregateException rest)
{
    Console.WriteLine($"not handled: {rest.InnerExceptions.Single().Message}");
}

static async Task ThrowAsync()
{
    await Task.Yield();
    throw new InvalidOperationException("broken");
}
```

```console
$ dotnet run exceptions.cs
await:                    InvalidOperationException: broken
Wait():                   AggregateException -> InvalidOperationException
GetAwaiter().GetResult(): InvalidOperationException
flattened: InvalidOperationException, TimeoutException, ArgumentException
not handled: c
```

### Argument validation: throw eagerly

Because an `async` method stores every exception in its task, an invalid argument is only reported when someone awaits. If the task is stored and awaited much later, the error appears far from the bug. Split the method: validate synchronously, then call a private async implementation (a *local function* is convenient).

```csharp
// file: eager.cs
Task lazy = LazyAsync(null!);         // no exception yet
Console.WriteLine($"lazy: call returned, task faulted = {lazy.IsFaulted}");

try { Task eager = EagerAsync(null!); }
catch (ArgumentNullException) { Console.WriteLine("eager: threw at the call site"); }

static async Task LazyAsync(string name)
{
    ArgumentNullException.ThrowIfNull(name);
    await Task.Delay(10);
}

static Task EagerAsync(string name)
{
    ArgumentNullException.ThrowIfNull(name);     // runs synchronously, throws to the caller
    return Core();

    async Task Core() { await Task.Delay(10); Console.WriteLine(name); }
}
```

```console
$ dotnet run eager.cs
lazy: call returned, task faulted = True
eager: threw at the call site
```

### Unobserved task exceptions

If a task faults and nobody awaits it, reads `.Exception`, or calls `.Wait()`, the exception is *unobserved*. When the garbage collector finalizes that task, the runtime raises `TaskScheduler.UnobservedTaskException`. Since .NET 4.5 this does **not** crash the process (the default behavior is to ignore it); it is a useful hook for logging lost errors.

```csharp
// file: unobserved.cs
using System.Runtime.CompilerServices;

TaskScheduler.UnobservedTaskException += (_, e) =>
{
    Console.WriteLine($"unobserved: {e.Exception.InnerException!.Message}");
    e.SetObserved();                              // mark as handled
};

StartAndForget();
await Task.Delay(100);                            // let the task fail
GC.Collect();                                     // the faulted task is now garbage...
GC.WaitForPendingFinalizers();                    // ...its finalizer raises the event
Console.WriteLine("process still alive");

[MethodImpl(MethodImplOptions.NoInlining)]
static void StartAndForget() => _ = Task.Run(() => throw new InvalidOperationException("nobody awaited me"));
```

```console
$ dotnet run unobserved.cs
unobserved: nobody awaited me
process still alive
```

In production the event fires at some random later GC, if at all, so do not rely on it for correctness; rely on awaiting your tasks.

### Exceptions in finally and when awaiting in catch

- You can `await` inside `catch` and `finally` blocks (since C# 6).
- `ExceptionDispatchInfo.Capture(ex).Throw()` rethrows an exception captured elsewhere while preserving its original stack trace (this is what `await` does internally). `ExceptionDispatchInfo.Throw(ex)` is the shorter static form.
- `throw;` inside a `catch` preserves the stack trace; `throw ex;` resets it. That rule is the same as in synchronous code.

---

## 11. Progress reporting with IProgress&lt;T&gt;

`IProgress<T>` has one method, `Report(T value)`. A long operation takes an optional `IProgress<T>` and reports to it; the caller decides what to do with the values. The built-in `Progress<T>` class captures the `SynchronizationContext` when it is **constructed** and posts each report there, so in a UI app the handler runs on the UI thread and can update a progress bar safely.

```csharp
// file: progress.cs
var progress = new SyncProgress<ImportProgress>(p =>
    Console.WriteLine($"{p.Done}/{p.Total} rows ({p.Percent:P0})"));

int imported = await ImportAsync(rows: 5, progress, CancellationToken.None);
Console.WriteLine($"imported {imported}");

static async Task<int> ImportAsync(int rows, IProgress<ImportProgress>? progress, CancellationToken ct)
{
    for (int i = 1; i <= rows; i++)
    {
        await Task.Delay(20, ct);                   // import one row
        progress?.Report(new ImportProgress(i, rows));
    }
    return rows;
}

record ImportProgress(int Done, int Total) { public double Percent => (double)Done / Total; }

// Progress<T> posts each report to the thread pool in a console app (no context), so the
// handler could run out of order. For deterministic console output we report synchronously.
sealed class SyncProgress<T>(Action<T> handler) : IProgress<T>
{
    public void Report(T value) => handler(value);
}
```

```console
$ dotnet run progress.cs
1/5 rows (20 %)
2/5 rows (40 %)
3/5 rows (60 %)
4/5 rows (80 %)
5/5 rows (100 %)
imported 5
```

Notes:

- In a console app or ASP.NET Core, `Progress<T>` has no context to post to, so it runs each handler on the thread pool: handlers can run concurrently and out of order. The example uses a tiny synchronous implementation to keep the order.
- Make the progress parameter optional (`IProgress<T>? progress = null`) and report immutable values (a record), not a mutable object that the worker keeps changing.
- Do not report too often: each `Report` on `Progress<T>` posts a work item. Report every N items or every 100 ms.

---

## 12. Async streams: IAsyncEnumerable&lt;T&gt;

An **async stream** is a sequence whose items arrive asynchronously: rows from a database, pages from a paginated API, lines from a network stream, messages from a queue. `IAsyncEnumerable<T>` is the async twin of `IEnumerable<T>`: you produce it with `yield return` inside an `async` method and consume it with `await foreach`.

### Producing and consuming

```csharp
// file: asyncstream.cs
await foreach (var order in FetchAllOrdersAsync(pageSize: 3))
    Console.WriteLine($"order {order}");

// Pages through an API: each page is fetched only when the consumer needs it.
static async IAsyncEnumerable<int> FetchAllOrdersAsync(int pageSize)
{
    int page = 0;
    while (true)
    {
        int[] batch = await FetchPageAsync(page++, pageSize);
        Console.WriteLine($"  (fetched page {page - 1}: {batch.Length} items)");
        if (batch.Length == 0) yield break;
        foreach (var id in batch)
            yield return id;
    }
}

static async Task<int[]> FetchPageAsync(int page, int size)
{
    await Task.Delay(20);                                       // HTTP call
    return Enumerable.Range(page * size + 1, size).Where(id => id <= 7).ToArray();
}
```

```console
$ dotnet run asyncstream.cs
  (fetched page 0: 3 items)
order 1
order 2
order 3
  (fetched page 1: 3 items)
order 4
order 5
order 6
  (fetched page 2: 1 items)
order 7
  (fetched page 3: 0 items)
```

The stream is **lazy** and **pull-based**: the producer runs only when the consumer asks for the next item. A consumer that stops early (with `break`) never causes the remaining pages to be fetched, and the producer's `finally` blocks and `using` disposals run when the `await foreach` ends.

### Cancellation and [EnumeratorCancellation]

An async iterator can accept a `CancellationToken`. There are two ways a token can reach it: as a normal argument, or through `.WithCancellation(token)` at the consumer. Marking the parameter with **`[EnumeratorCancellation]`** makes the compiler combine both into the parameter.

```csharp
// file: asyncstream-cancel.cs
using System.Runtime.CompilerServices;

using var cts = new CancellationTokenSource();
try
{
    // The token is NOT passed as an argument: it flows in through WithCancellation.
    await foreach (var tick in TicksAsync().WithCancellation(cts.Token))
    {
        Console.WriteLine($"tick {tick}");
        if (tick == 3) cts.Cancel();
    }
}
catch (OperationCanceledException)
{
    Console.WriteLine("stream canceled");
}

static async IAsyncEnumerable<int> TicksAsync([EnumeratorCancellation] CancellationToken ct = default)
{
    try
    {
        for (int i = 1; ; i++)
        {
            await Task.Delay(10, ct);
            yield return i;
        }
    }
    finally
    {
        Console.WriteLine("producer cleanup ran");
    }
}
```

```console
$ dotnet run asyncstream-cancel.cs
tick 1
tick 2
tick 3
producer cleanup ran
stream canceled
```

Without `[EnumeratorCancellation]` the compiler warns (CS8425) and the token given to `WithCancellation` is silently ignored.

### ConfigureAwait, LINQ and buffering

- `await foreach (var x in source.ConfigureAwait(false))` applies `ConfigureAwait(false)` to every `MoveNextAsync` and `DisposeAsync`.
- **LINQ over async streams is built in since .NET 10**: the `System.Linq.AsyncEnumerable` class (`Where`, `Select`, `Take`, `ToListAsync`, `FirstAsync`, ...) ships in the framework. On older targets, the `System.Linq.Async` NuGet package provided the same operators; on .NET 10+ remove that package, because the two sets of extension methods conflict.
- `IAsyncEnumerable<T>` is also returned by EF Core (`AsAsyncEnumerable()`, [guide 08](08-data-access-and-ef-core.md)), by `HttpClient`/`System.Text.Json` (`JsonSerializer.DeserializeAsyncEnumerable`, `GetFromJsonAsAsyncEnumerable`), by `ChannelReader<T>.ReadAllAsync()`, and ASP.NET Core can stream one as a JSON array response.

```csharp
// file: asynclinq.cs
var bigOrders = await NumbersAsync(20)
    .Where(n => n % 3 == 0)
    .Select(n => n * 10)
    .Take(4)
    .ToListAsync();
Console.WriteLine(string.Join(", ", bigOrders));

// Async predicates and selectors are also supported
var first = await NumbersAsync(20).FirstAsync(async (n, ct) => { await Task.Delay(1, ct); return n > 15; });
Console.WriteLine(first);

static async IAsyncEnumerable<int> NumbersAsync(int count)
{
    for (int i = 1; i <= count; i++) { await Task.Yield(); yield return i; }
}
```

```console
$ dotnet run asynclinq.cs
30, 60, 90, 120
16
```

### Converting between sync and async sequences

- `syncEnumerable.ToAsyncEnumerable()` wraps a normal sequence (.NET 10+).
- `asyncEnumerable.ToBlockingEnumerable()` (.NET 7+) blocks a thread per `MoveNext`: the async equivalent of `.Result`, use only at the edge of a synchronous program.

---

## 13. Channels: producer/consumer pipelines

`System.Threading.Channels` (built in since .NET Core 3.0) provides an asynchronous, thread-safe queue with a **writer** side and a **reader** side. It is the modern tool for producer/consumer code: one or more producers write items, one or more consumers read them, and both sides can `await` instead of blocking threads.

| Factory | Capacity | When the channel is full |
|---|---|---|
| `Channel.CreateUnbounded<T>()` | unlimited | never full: memory grows if consumers are slower |
| `Channel.CreateBounded<T>(capacity)` | fixed | `WriteAsync` waits (**backpressure**), or drops items depending on `FullMode` |
| `Channel.CreateUnboundedPrioritized<T>()` (.NET 9+) | unlimited | reads return the smallest item first (by `IComparer<T>`) |

### A basic producer/consumer

```csharp
// file: channel-basic.cs
using System.Threading.Channels;

var channel = Channel.CreateBounded<int>(new BoundedChannelOptions(capacity: 2)
{
    FullMode = BoundedChannelFullMode.Wait,   // producer waits when 2 items are queued
    SingleReader = true,                      // optimizations when you promise one reader...
    SingleWriter = true,                      // ...and one writer
});

var producer = Task.Run(async () =>
{
    for (int i = 1; i <= 5; i++)
    {
        await channel.Writer.WriteAsync(i);   // waits while the channel is full
        Console.WriteLine($"produced {i}");
    }
    channel.Writer.Complete();                // no more items: lets ReadAllAsync finish
});

await foreach (int item in channel.Reader.ReadAllAsync())
{
    await Task.Delay(50);                     // slow consumer
    Console.WriteLine($"  consumed {item}");
}
await producer;
Console.WriteLine("done");
```

```console
$ dotnet run channel-basic.cs
produced 1
produced 2
produced 3
  consumed 1
produced 4
  consumed 2
produced 5
  consumed 3
  consumed 4
  consumed 5
done
```

Notice that the producer wrote **three** items before the first "consumed" line, although the capacity is two. The consumer had already *taken* item 1 out of the channel (it was busy in `Task.Delay`), so items 2 and 3 fit in the buffer. After that, every "produced" line has to wait for a "consumed" line. The producer runs ahead by at most the capacity and then waits: that is **backpressure**. A fast producer cannot fill memory, and the system as a whole runs at the speed of its slowest stage.

Key API points:

- `Writer.Complete(exception?)` ends the stream. Readers drain remaining items, then `ReadAllAsync` ends (or rethrows the exception you passed). `Reader.Completion` is a task that completes when the channel is completed *and* empty.
- `TryWrite`/`TryRead` never wait; `WaitToWriteAsync`/`WaitToReadAsync` wait for space or data without taking or adding an item. The classic fast consumer loop is `while (await reader.WaitToReadAsync(ct)) while (reader.TryRead(out var item)) Handle(item);`.
- `SingleReader`/`SingleWriter` are promises that enable faster implementations; breaking them is undefined behavior.
- `AllowSynchronousContinuations = true` lets a writer run a waiting reader's continuation inline. Faster, but the writer then executes consumer code on its own thread; leave it `false` unless you have measured.

### Full modes: wait or drop

```csharp
// file: channel-drop.cs
using System.Threading.Channels;

foreach (var mode in new[] { BoundedChannelFullMode.DropOldest, BoundedChannelFullMode.DropNewest, BoundedChannelFullMode.DropWrite })
{
    var dropped = new List<int>();
    var ch = Channel.CreateBounded<int>(
        new BoundedChannelOptions(3) { FullMode = mode },
        itemDropped: item => dropped.Add(item));          // callback for every dropped item

    for (int i = 1; i <= 5; i++)
        ch.Writer.TryWrite(i);                           // returns true even when an item is dropped
    ch.Writer.Complete();

    var kept = new List<int>();
    await foreach (var x in ch.Reader.ReadAllAsync()) kept.Add(x);
    Console.WriteLine($"{mode,-10} kept [{string.Join(",", kept)}] dropped [{string.Join(",", dropped)}]");
}
```

```console
$ dotnet run channel-drop.cs
DropOldest kept [3,4,5] dropped [1,2]
DropNewest kept [1,2,5] dropped [3,4]
DropWrite  kept [1,2,3] dropped [4,5]
```

| Mode | Use for |
|---|---|
| `Wait` | work that must not be lost (orders, payments): backpressure |
| `DropOldest` | telemetry, latest-state updates: keep the freshest data |
| `DropNewest` | rarely: replaces the most recently queued item |
| `DropWrite` | load shedding: refuse new work when overloaded |

### Several consumers, a pipeline, and completion propagation

A pipeline is a chain of stages connected by channels. Each stage reads from one channel and writes to the next; completion and errors flow down the chain.

```csharp
// file: channel-pipeline.cs
using System.Threading.Channels;

var raw = Channel.CreateBounded<string>(10);
var parsed = Channel.CreateBounded<int>(10);

// Stage 1: producer
var produce = Task.Run(async () =>
{
    foreach (var line in new[] { "10", "20", "x", "30", "40", "50" })
        await raw.Writer.WriteAsync(line);
    raw.Writer.Complete();
});

// Stage 2: three parallel parsers share one input channel (work distribution)
var parsers = Enumerable.Range(1, 3).Select(id => Task.Run(async () =>
{
    await foreach (var line in raw.Reader.ReadAllAsync())
    {
        if (int.TryParse(line, out var n)) await parsed.Writer.WriteAsync(n);
        else Console.WriteLine($"parser skipped bad line '{line}'");
    }
})).ToArray();

// When ALL parsers are done, complete the next channel (propagate completion).
_ = Task.WhenAll(parsers).ContinueWith(t => parsed.Writer.Complete(t.Exception));

// Stage 3: single consumer aggregates
int sum = 0, count = 0;
await foreach (var n in parsed.Reader.ReadAllAsync()) { sum += n; count++; }
await produce;
Console.WriteLine($"{count} numbers, sum {sum}");
```

```console
$ dotnet run channel-pipeline.cs
parser skipped bad line 'x'
5 numbers, sum 150
```

With several consumers the *order* of processing is not deterministic, which is why the example prints only an aggregate. If order matters, use one consumer per partition key (for example one channel per customer), or sort afterwards.

When to use what:

| Need | Tool |
|---|---|
| async producer/consumer queue, backpressure | `Channel<T>` |
| blocking (non-async) producer/consumer | `BlockingCollection<T>` (legacy, [section 19](#19-concurrent-collections)) |
| a graph of processing blocks with built-in parallelism, batching, linking | TPL Dataflow ([section 25](#25-tpl-dataflow)) |
| queue across processes or machines | a message broker ([guide 09](09-distributed-systems-and-aspire.md)) |

---

## 14. Data parallelism: Parallel.For, ForEach and ForEachAsync

**Data parallelism** means applying the same operation to many items at once, splitting the items across cores. **Task parallelism** means running *different* operations at the same time (`Task.WhenAll` of different calls, `Parallel.Invoke`). The `System.Threading.Tasks.Parallel` class does both for CPU-bound work and, with `ForEachAsync`, throttled async work.

### Parallel.For and Parallel.ForEach

```csharp
// file: parallel-for.cs
using System.Diagnostics;

// CPU-bound work: count primes below 3 million, sequentially and in parallel
const int Max = 3_000_000;
var sw = Stopwatch.StartNew();
int sequential = 0;
for (int n = 2; n < Max; n++) if (IsPrime(n)) sequential++;
long seqMs = sw.ElapsedMilliseconds;

sw.Restart();
int parallel = 0;
Parallel.For(2, Max,
    localInit: () => 0,                                   // one counter per worker thread...
    body: (n, state, local) => IsPrime(n) ? local + 1 : local,
    localFinally: local => Interlocked.Add(ref parallel, local)); // ...merged once per thread
long parMs = sw.ElapsedMilliseconds;

Console.WriteLine($"sequential: {sequential} primes in {seqMs} ms");
Console.WriteLine($"parallel:   {parallel} primes in {parMs} ms");
Console.WriteLine($"same result: {sequential == parallel}, parallel faster: {parMs < seqMs}");

static bool IsPrime(int n)
{
    if (n < 2) return false;
    for (int d = 2; (long)d * d <= n; d++) if (n % d == 0) return false;
    return true;
}
```

```console
$ dotnet run parallel-for.cs
sequential: 216816 primes in <any> ms
parallel:   216816 primes in <any> ms
same result: True, parallel faster: True
```

Points to notice:

- `Parallel.For` blocks the calling thread until all iterations finish (the caller thread also does work). In a UI app, wrap it in `await Task.Run(() => Parallel.For(...))`.
- Iterations run in no particular order. Do not write to shared state without synchronization. The `localInit`/`localFinally` overload gives each worker thread its own accumulator, so the shared variable is touched once per thread instead of once per item.
- The work per iteration must be big enough to pay for scheduling. Summing integers in a `Parallel.For` is slower than a plain loop; use SIMD for that ([guide 10](10-performance-and-low-level.md)).

### ParallelOptions, Break, Stop and exceptions

```csharp
// file: parallel-options.cs
using System.Collections.Concurrent;

var options = new ParallelOptions { MaxDegreeOfParallelism = 4 };    // at most 4 concurrent iterations

// Stop(): end as soon as possible (any order). Used for "find any match".
var found = new ConcurrentBag<int>();
var result = Parallel.For(0, 1_000_000, options, (i, state) =>
{
    if (i % 250_000 == 123) { found.Add(i); state.Stop(); }
});
Console.WriteLine($"completed all: {result.IsCompleted}, found at least one: {!found.IsEmpty}");

// Exceptions: all iterations that threw are collected in one AggregateException
try
{
    Parallel.ForEach(new[] { 1, 2, 3, 4 }, options, n =>
    {
        if (n % 2 == 0) throw new InvalidOperationException($"item {n} failed");
    });
}
catch (AggregateException ex)
{
    var messages = ex.InnerExceptions.Select(e => e.Message).Order();
    Console.WriteLine($"AggregateException: {string.Join("; ", messages)}");
}

// Cancellation: throws OperationCanceledException (not AggregateException)
using var cts = new CancellationTokenSource();
cts.Cancel();
try { Parallel.For(0, 10, new ParallelOptions { CancellationToken = cts.Token }, _ => { }); }
catch (OperationCanceledException) { Console.WriteLine("canceled"); }
```

```console
$ dotnet run parallel-options.cs
completed all: False, found at least one: True
AggregateException: item 2 failed; item 4 failed
canceled
```

`state.Break()` is the ordered variant: it guarantees that all iterations *below* the current index run, which is what you want for "find the first match".

`MaxDegreeOfParallelism` defaults to "as many as the scheduler likes" for `For`/`ForEach` (usually the core count, but it can grow when iterations block). Set it explicitly when iterations block or when you share the machine with other work.

### Parallel.ForEachAsync: throttled async work (.NET 6+)

For I/O-bound work on many items (call an API for 1,000 order IDs), you want *limited concurrency*: not one at a time, not all 1,000 at once. `Parallel.ForEachAsync` does exactly that. Its default `MaxDegreeOfParallelism` is `Environment.ProcessorCount`; for I/O you usually set it to what the remote system tolerates.

```csharp
// file: foreachasync.cs
int current = 0, peak = 0;
var orderIds = Enumerable.Range(1, 20);

await Parallel.ForEachAsync(orderIds, new ParallelOptions { MaxDegreeOfParallelism = 5 }, async (id, ct) =>
{
    int now = Interlocked.Increment(ref current);
    InterlockedMax(ref peak, now);
    await Task.Delay(20, ct);                    // HTTP call for this order
    Interlocked.Decrement(ref current);
});
Console.WriteLine($"processed 20 orders, peak concurrency {peak}");

static void InterlockedMax(ref int target, int value)
{
    int seen;
    while ((seen = Volatile.Read(ref target)) < value &&
           Interlocked.CompareExchange(ref target, value, seen) != seen) { }
}
```

```console
$ dotnet run foreachasync.cs
processed 20 orders, peak concurrency 5
```

The first exception stops the loop (no new items start; running ones see their `ct` canceled) and is rethrown as is.

### The async lambda trap in Parallel.ForEach

`Parallel.ForEach` takes an `Action<T>`. An `async` lambda passed to it becomes `async void`: the loop considers each item finished at its first `await`.

```csharp
// file: parallel-asyncvoid.cs
int finishedVoid = 0;
Parallel.ForEach(Enumerable.Range(1, 10), async i =>      // async void lambda!
{
    await Task.Delay(100);
    Interlocked.Increment(ref finishedVoid);
});
Console.WriteLine($"Parallel.ForEach returned; items finished so far: {finishedVoid}");
await Task.Delay(300);
Console.WriteLine($"300 ms later, the 'finished' loop is still completing items: {finishedVoid}");

int finished = 0;
await Parallel.ForEachAsync(Enumerable.Range(1, 10), async (i, ct) =>
{
    await Task.Delay(100, ct);
    Interlocked.Increment(ref finished);
});
Console.WriteLine($"Parallel.ForEachAsync returned; items finished: {finished}");
```

```console
$ dotnet run parallel-asyncvoid.cs
Parallel.ForEach returned; items finished so far: 0
300 ms later, the 'finished' loop is still completing items: 10
Parallel.ForEachAsync returned; items finished: 10
```

The first version is worse than useless: `Parallel.ForEach` returns immediately, the items keep running in the background, and an exception in any of them would crash the process. (While writing this guide, the first draft of this example reused one counter for both loops, and the second loop reported 20 finished items: the "finished" first loop was still incrementing it.)

### Task parallelism: Parallel.Invoke and Task.WhenAll

`Parallel.Invoke(a, b, c)` runs a few different synchronous actions in parallel and waits for all of them. For async operations use `Task.WhenAll` ([section 8](#8-composing-tasks-whenall-whenany-wheneach-and-timeouts)).

```csharp
// file: invoke.cs
int a = 0, b = 0, c = 0;
Parallel.Invoke(
    () => a = Enumerable.Range(1, 1000).Sum(),
    () => b = Enumerable.Range(1, 100).Count(x => x % 7 == 0),
    () => c = "parallel".Length);
Console.WriteLine($"{a} {b} {c}");
```

```console
$ dotnet run invoke.cs
500500 14 8
```

---

## 15. PLINQ

**PLINQ** (Parallel LINQ) runs a LINQ-to-objects query on several cores. You opt in with `.AsParallel()`; everything after it is parallel.

```csharp
// file: plinq.cs
var numbers = Enumerable.Range(1, 2_000_000);

// Unordered by default: fastest, results come back in any order
long count = numbers.AsParallel().Where(IsPrime).LongCount();
Console.WriteLine($"primes: {count}");

// AsOrdered keeps source order (costs some speed)
var firstFive = numbers.AsParallel().AsOrdered().Where(IsPrime).Take(5).ToArray();
Console.WriteLine($"first five, ordered: {string.Join(", ", firstFive)}");

// Without AsOrdered, Take(5) gives *some* five primes
var anyFive = numbers.AsParallel().Where(IsPrime).Take(5).ToArray();
Console.WriteLine($"some five primes: {anyFive.Length} items");

// Options
var squares = numbers.AsParallel()
    .WithDegreeOfParallelism(4)
    .WithCancellation(CancellationToken.None)
    .WithExecutionMode(ParallelExecutionMode.ForceParallelism)   // even if PLINQ thinks sequential is better
    .Select(n => (long)n * n)
    .Sum();
Console.WriteLine($"sum of squares: {squares}");

// ForAll: consume results in parallel without merging them back to one thread
int seen = 0;
numbers.AsParallel().Where(n => n % 100_000 == 0).ForAll(_ => Interlocked.Increment(ref seen));
Console.WriteLine($"ForAll saw {seen} items");

static bool IsPrime(int n)
{
    if (n < 2) return false;
    for (int d = 2; (long)d * d <= n; d++) if (n % d == 0) return false;
    return true;
}
```

```console
$ dotnet run plinq.cs
primes: 148933
first five, ordered: 2, 3, 5, 7, 11
some five primes: 5 items
sum of squares: 2666668666667000000
ForAll saw 20 items
```

PLINQ guidance:

- Use it for **CPU-heavy per-item work** on in-memory data. Cheap per-item work (`x => x + 1`) is usually *slower* in parallel because of partitioning and merging costs. Measure.
- Results are **unordered** unless you add `AsOrdered()`. `AsUnordered()` drops ordering again for later operators.
- Exceptions come back as an `AggregateException`.
- Do not use PLINQ for I/O (it blocks threads); use `Parallel.ForEachAsync` or `Task.WhenAll` with throttling.
- Lambdas must be free of side effects on shared state (or synchronize it).

---

## 16. Locks: lock, System.Threading.Lock and Monitor

### Why you need them: a race you can see

A **race condition** happens when the result depends on the timing of threads. `count++` looks atomic but is three steps: read, add, write. Two threads can read the same value and both write back value+1, losing one increment.

```csharp
// file: race.cs
const int PerThread = 1_000_000;
int unsafeCount = 0, lockedCount = 0, interlockedCount = 0;
var gate = new Lock();

Run(() => unsafeCount++);
Run(() => { lock (gate) lockedCount++; });
Run(() => Interlocked.Increment(ref interlockedCount));

int expected = 4 * PerThread;
Console.WriteLine($"expected:     {expected}");
Console.WriteLine($"no sync:      lost updates = {unsafeCount < expected}");
Console.WriteLine($"lock:         {lockedCount}");
Console.WriteLine($"Interlocked:  {interlockedCount}");

static void Run(Action increment)
{
    var threads = Enumerable.Range(0, 4)
        .Select(_ => new Thread(() => { for (int i = 0; i < PerThread; i++) increment(); }))
        .ToList();
    threads.ForEach(t => t.Start());
    threads.ForEach(t => t.Join());
}
```

```console
$ dotnet run race.cs
expected:     4000000
no sync:      lost updates = True
lock:         4000000
Interlocked:  4000000
```

### The lock statement and the System.Threading.Lock type

`lock (obj) { ... }` guarantees that only one thread at a time executes the block for a given lock object, and it inserts the memory barriers that make the writes inside visible to the next thread that takes the lock.

Since **.NET 9 / C# 13** there is a dedicated type, **`System.Threading.Lock`**. When the expression in a `lock` statement is of type `Lock`, the compiler uses its fast `EnterScope()` API instead of `Monitor`. Use `Lock` for new code:

```csharp
// file: locktype.cs
var account = new Account();
Parallel.For(0, 1000, _ => account.Deposit(10));
Console.WriteLine($"balance: {account.Balance}");

// The lock statement on a Lock compiles to this pattern:
var gate = new Lock();
using (gate.EnterScope())
{
    Console.WriteLine($"held by this thread: {gate.IsHeldByCurrentThread}");
}

// TryEnter with a timeout
if (gate.TryEnter(TimeSpan.FromMilliseconds(10)))
{
    try { Console.WriteLine("entered with TryEnter"); }
    finally { gate.Exit(); }
}

class Account
{
    private readonly Lock _gate = new();      // private, readonly, dedicated to locking
    private decimal _balance;

    public void Deposit(decimal amount)
    {
        lock (_gate)
        {
            _balance += amount;
        }
    }

    public decimal Balance { get { lock (_gate) return _balance; } }
}
```

```console
$ dotnet run locktype.cs
balance: 10000
held by this thread: True
entered with TryEnter
```

Rules for every lock:

- Lock on a **private, readonly** object dedicated to that purpose. Never lock on `this`, a `Type` (`typeof(X)`), a string literal, or anything outside code can also lock on.
- Keep the critical section **short**: no I/O, no calls to unknown code (callbacks, events, virtual methods), which could take other locks and deadlock.
- **You cannot `await` inside a `lock`** (compiler error CS1996), because the continuation may run on another thread and locks are owned by threads. Use `SemaphoreSlim.WaitAsync` for async mutual exclusion ([section 17](#17-other-synchronization-primitives)).
- Locks are **re-entrant**: the same thread can enter a lock it already holds.
- If you convert a `Lock` to `object` (for example pass it to a method taking `object` and lock there), the compiler falls back to `Monitor` and warns (CS9216). Keep it typed as `Lock`.

### Monitor: TryEnter, Wait and Pulse

Before `Lock`, `lock(obj)` compiled to `Monitor.Enter(obj, ref taken)` / `Monitor.Exit(obj)` in a `try`/`finally`. `Monitor` also offers condition variables: `Monitor.Wait(obj)` releases the lock and sleeps until another thread calls `Monitor.Pulse(obj)`/`PulseAll(obj)`. Today `Channel<T>`, `BlockingCollection<T>` or `SemaphoreSlim` cover almost every use; you will see `Wait`/`Pulse` in older code, such as this hand-written blocking queue:

```csharp
// file: monitor.cs
var queue = new TinyBlockingQueue<string>();
var consumer = new Thread(() =>
{
    for (int i = 0; i < 3; i++) Console.WriteLine($"took {queue.Take()}");
});
consumer.Start();
foreach (var s in new[] { "a", "b", "c" }) { Thread.Sleep(20); queue.Add(s); }
consumer.Join();

class TinyBlockingQueue<T>
{
    private readonly Queue<T> _items = new();
    private readonly object _sync = new();      // Monitor needs an object, not a Lock

    public void Add(T item)
    {
        lock (_sync)
        {
            _items.Enqueue(item);
            Monitor.Pulse(_sync);              // wake one waiting thread
        }
    }

    public T Take()
    {
        lock (_sync)
        {
            while (_items.Count == 0)          // always re-check the condition in a loop
                Monitor.Wait(_sync);           // releases the lock while waiting
            return _items.Dequeue();
        }
    }
}
```

```console
$ dotnet run monitor.cs
took a
took b
took c
```

---

## 17. Other synchronization primitives

| Primitive | What it does | Async-friendly? |
|---|---|---|
| `SemaphoreSlim` | at most N holders at a time | **Yes**: `WaitAsync` |
| `ReaderWriterLockSlim` | many readers or one writer | No (thread-affine) |
| `Mutex` | lock that can be **named** and shared across processes | No (thread-affine) |
| `Barrier` | N threads wait for each other at the end of each phase | No |
| `CountdownEvent` | wait until a counter reaches zero | No (`WaitHandle` only) |
| `ManualResetEventSlim` | a gate: `Set` opens it for all waiters, `Reset` closes it | No |
| `AutoResetEvent` | a turnstile: `Set` lets exactly one waiter through | No |
| `TaskCompletionSource` | a one-shot async signal | **Yes** ([section 23](#23-taskcompletionsource-bridging-callbacks-and-events)) |

### SemaphoreSlim: async mutual exclusion and throttling

A semaphore holds a count. `Wait`/`WaitAsync` takes one unit (waiting if the count is zero), `Release` returns it. With a count of 1 it is an **async lock**; with N it **throttles** concurrency.

```csharp
// file: semaphore.cs
// 1) Async lock: a cache refresh that must not run twice at the same time.
var cache = new TokenCache();
var callers = Enumerable.Range(0, 5).Select(_ => cache.GetTokenAsync());
Console.WriteLine($"tokens: {string.Join(", ", await Task.WhenAll(callers))}");
Console.WriteLine($"refreshes performed: {cache.Refreshes}");

// 2) Throttling: at most 3 downloads at a time.
using var throttle = new SemaphoreSlim(3);
int active = 0, peak = 0;
var downloads = Enumerable.Range(1, 12).Select(async i =>
{
    await throttle.WaitAsync();
    try
    {
        int now = Interlocked.Increment(ref active);
        lock (throttle) peak = Math.Max(peak, now);
        await Task.Delay(30);
    }
    finally
    {
        Interlocked.Decrement(ref active);
        throttle.Release();                         // always in finally
    }
});
await Task.WhenAll(downloads);
Console.WriteLine($"peak concurrent downloads: {peak}");

class TokenCache
{
    private readonly SemaphoreSlim _mutex = new(1, 1);
    private string? _token;
    public int Refreshes;

    public async Task<string> GetTokenAsync()
    {
        if (_token is not null) return _token;          // fast path without the lock
        await _mutex.WaitAsync();
        try
        {
            if (_token is null)                          // re-check inside the lock
            {
                await Task.Delay(50);                    // call the identity provider
                Refreshes++;
                _token = "tok-1";
            }
            return _token;
        }
        finally { _mutex.Release(); }
    }
}
```

```console
$ dotnet run semaphore.cs
tokens: tok-1, tok-1, tok-1, tok-1, tok-1
refreshes performed: 1
peak concurrent downloads: 3
```

`SemaphoreSlim` is **not re-entrant** and not owned: any code can call `Release`, and calling `WaitAsync` twice from the same flow with a count of 1 deadlocks. Always pair `WaitAsync` with `Release` in a `finally`.

### ReaderWriterLockSlim

When data is read very often and written rarely, a reader/writer lock lets readers proceed in parallel and gives writers exclusive access.

```csharp
// file: rwlock.cs
var config = new SettingsStore();
var readers = Enumerable.Range(0, 4).Select(r => Task.Run(() =>
{
    for (int i = 0; i < 1000; i++) _ = config.Get("mode");
}));
var writer = Task.Run(() => config.Set("mode", "maintenance"));
await Task.WhenAll(readers.Append(writer));
Console.WriteLine($"mode = {config.Get("mode")}");

class SettingsStore
{
    private readonly ReaderWriterLockSlim _rw = new();
    private readonly Dictionary<string, string> _values = new() { ["mode"] = "normal" };

    public string? Get(string key)
    {
        _rw.EnterReadLock();
        try { return _values.GetValueOrDefault(key); }
        finally { _rw.ExitReadLock(); }
    }

    public void Set(string key, string value)
    {
        _rw.EnterWriteLock();
        try { _values[key] = value; }
        finally { _rw.ExitWriteLock(); }
    }
}
```

```console
$ dotnet run rwlock.cs
mode = maintenance
```

In practice, measure before choosing it: a plain `lock` is often faster for short critical sections, and for read-mostly data an immutable snapshot swapped atomically ([section 20](#20-immutable-and-frozen-data-for-concurrency)) has no read cost at all.

### Mutex: cross-process exclusion

A named `Mutex` is visible to other processes of the same user (on Linux .NET implements it with a file in `/tmp/.dotnet/shm`). The typical use is "only one instance of this tool may run".

```csharp
// file: singleinstance.cs
using var mutex = new Mutex(initiallyOwned: false, name: "orders-import-tool");
bool owned = mutex.WaitOne(TimeSpan.Zero);
Console.WriteLine(owned ? "first instance: running" : "another instance is running: exiting");
if (owned)
{
    Thread.Sleep(3000);
    mutex.ReleaseMutex();
}
```

```console
$ dotnet build singleinstance.cs -v q -nologo > /dev/null; (dotnet run --no-build singleinstance.cs &) ; sleep 1.5; dotnet run --no-build singleinstance.cs; sleep 2
first instance: running
another instance is running: exiting
```

The first process (started in the background) takes the mutex and holds it for 3 seconds; the second process, started 1.5 s later, cannot take it and exits. A `Mutex` is owned by a thread: release it on the same thread, never across an `await`. A process that dies while holding it causes `AbandonedMutexException` in the next waiter.

### Barrier, CountdownEvent and ManualResetEventSlim

```csharp
// file: coordination.cs
// Barrier: 3 workers run phase by phase; nobody starts phase N+1 before all finished phase N.
using var barrier = new Barrier(3, b => Console.WriteLine($"-- phase {b.CurrentPhaseNumber} complete --"));
var workers = Enumerable.Range(1, 3).Select(id => Task.Run(() =>
{
    for (int phase = 0; phase < 2; phase++)
    {
        Thread.Sleep(10 * id);                   // uneven work
        barrier.SignalAndWait();                  // wait for the others
    }
})).ToArray();
Task.WaitAll(workers);

// CountdownEvent: wait for N signals
using var countdown = new CountdownEvent(3);
for (int i = 0; i < 3; i++) ThreadPool.QueueUserWorkItem(_ => countdown.Signal());
countdown.Wait();
Console.WriteLine($"countdown reached zero: {countdown.IsSet}");

// ManualResetEventSlim: a gate that releases every waiter at once
using var gate = new ManualResetEventSlim(false);
int passed = 0;
var waiters = Enumerable.Range(0, 4).Select(_ => Task.Run(() => { gate.Wait(); Interlocked.Increment(ref passed); })).ToArray();
Thread.Sleep(50);
Console.WriteLine($"before Set: {passed} passed");
gate.Set();
Task.WaitAll(waiters);
Console.WriteLine($"after Set: {passed} passed");
```

```console
$ dotnet run coordination.cs
-- phase 0 complete --
-- phase 1 complete --
countdown reached zero: True
before Set: 0 passed
after Set: 4 passed
```

The `Slim` variants (`SemaphoreSlim`, `ManualResetEventSlim`, `ReaderWriterLockSlim`) spin briefly in user mode before falling back to the kernel, so they are much cheaper than the older kernel-object types (`Semaphore`, `ManualResetEvent`) when waits are short. Use the non-slim versions only for cross-process (named) synchronization or `WaitHandle.WaitAny` interop.

---

## 18. Interlocked, Volatile and the memory model

### Interlocked: atomic operations

`System.Threading.Interlocked` performs single operations atomically using CPU instructions (`lock xadd`, `cmpxchg` on x64, `ldadd`/`cas` on ARM64). No lock is taken.

| Method | Effect |
|---|---|
| `Increment(ref x)`, `Decrement(ref x)`, `Add(ref x, n)` | atomic arithmetic, returns the new value |
| `Exchange(ref x, v)` | set and return the old value |
| `CompareExchange(ref x, newValue, comparand)` | set only if `x == comparand`; returns the old value (the basis of lock-free code) |
| `And`, `Or` | atomic bitwise operations |
| `Read(ref long)` | atomic 64-bit read on 32-bit platforms |
| `MemoryBarrier()` | full fence |

The **compare-and-swap loop** (CAS loop) implements any atomic update: read the current value, compute a new one, and try to publish it; if another thread changed the value in between, retry.

```csharp
// file: cas.cs
var stats = new LatencyStats();
Parallel.For(1, 10_001, i => stats.Record(i % 500));
Console.WriteLine($"count={stats.Count}, max={stats.Max}");

// Exchange: take ownership of a value exactly once
string? pending = "flush-me";
var winners = 0;
Parallel.For(0, 8, _ =>
{
    if (Interlocked.Exchange(ref pending, null) is not null) Interlocked.Increment(ref winners);
});
Console.WriteLine($"threads that got the pending value: {winners}");

class LatencyStats
{
    private long _count;
    private int _max;

    public long Count => Interlocked.Read(ref _count);
    public int Max => Volatile.Read(ref _max);

    public void Record(int ms)
    {
        Interlocked.Increment(ref _count);
        int current = Volatile.Read(ref _max);
        while (ms > current)
        {
            int previous = Interlocked.CompareExchange(ref _max, ms, current);
            if (previous == current) break;      // we won
            current = previous;                  // someone else changed it: retry with their value
        }
    }
}
```

```console
$ dotnet run cas.cs
count=10000, max=499
threads that got the pending value: 1
```

### The memory model: what can be reordered

Compilers, the JIT and the CPU reorder memory operations to go faster, as long as a *single* thread cannot tell the difference. Other threads can. The .NET memory model (documented in `docs/design/specs/Memory-model.md` in the dotnet/runtime repository) guarantees:

- Reads and writes of aligned values up to the pointer size (`int`, references, `long` on 64-bit) are **atomic** (no torn values). `decimal`, `Guid` and other structs larger than that are not.
- Ordinary reads and writes may be reordered with each other, and the JIT may cache a field in a register (it can assume no other thread changes it).
- `Volatile.Read` has **acquire** semantics (later operations cannot move before it); `Volatile.Write` has **release** semantics (earlier operations cannot move after it). The `volatile` keyword on a field makes every access volatile.
- Locks, `Interlocked` operations, `Task` start/completion and `await` all include full barriers. Code that only shares data through these never needs `Volatile` directly.

#### A loop that never ends

The JIT is allowed to read a non-volatile field once and keep it in a register. In a Debug build it does not optimize, so the bug is invisible; in Release it appears:

```csharp
// file: hoist.cs
var worker = new Worker();
var thread = new Thread(worker.Run) { IsBackground = true };
thread.Start();
Thread.Sleep(500);                               // let the loop get hot and optimized
worker.Stop = true;
Console.WriteLine($"worker stopped within 2 s: {thread.Join(2000)}");

class Worker
{
    public bool Stop;                            // not volatile!
    public long Iterations;
    public void Run() { while (!Stop) Iterations++; }
}
```

```console
$ dotnet run hoist.cs
worker stopped within 2 s: True
$ dotnet run -c Release hoist.cs
worker stopped within 2 s: False
```

`dotnet run app.cs` builds in Debug by default; with `-c Release` the optimized loop reads `Stop` only once and spins forever. The fix is `Volatile.Read(ref Stop)` in the loop, or `public volatile bool Stop;`, or, better, a `CancellationToken` (whose `IsCancellationRequested` is a volatile read).

```csharp
// file: hoist-fixed.cs
var worker = new Worker();
var thread = new Thread(worker.Run) { IsBackground = true };
thread.Start();
Thread.Sleep(500);
worker.Stop = true;
Console.WriteLine($"worker stopped within 2 s: {thread.Join(2000)}");

class Worker
{
    public volatile bool Stop;                   // every read goes to memory
    public long Iterations;
    public void Run() { while (!Stop) Iterations++; }
}
```

```console
$ dotnet run -c Release hoist-fixed.cs
worker stopped within 2 s: True
```

#### Store-load reordering on real hardware

Even with volatile accesses, a write followed by a read of a *different* variable may be reordered by the CPU (the write sits in the core's store buffer while the read goes ahead). This is the classic *store buffering* test: each thread writes its flag and reads the other's. Intuitively at least one thread must see a 1. In reality both can read 0:

```csharp
// file: storebuffer.cs
int x = 0, y = 0, r1 = 0, r2 = 0, bothZero = 0;
const int Rounds = 200_000;
var barrier = new Barrier(2);

var t1 = new Thread(() =>
{
    for (int i = 0; i < Rounds; i++)
    {
        barrier.SignalAndWait();
        Volatile.Write(ref x, 1);
        r1 = Volatile.Read(ref y);
        barrier.SignalAndWait();
    }
});
var t2 = new Thread(() =>
{
    for (int i = 0; i < Rounds; i++)
    {
        barrier.SignalAndWait();
        Volatile.Write(ref y, 1);
        r2 = Volatile.Read(ref x);
        barrier.SignalAndWait();
        if (r1 == 0 && r2 == 0) bothZero++;
        x = 0; y = 0;
    }
});
t1.Start(); t2.Start(); t1.Join(); t2.Join();
Console.WriteLine($"rounds where BOTH threads read 0: {(bothZero > 0 ? "some (reordering observed)" : "none")}");
```

```console
$ dotnet run storebuffer.cs
rounds where BOTH threads read 0: some (reordering observed)
```

Only a full fence (`Interlocked.MemoryBarrier()`, an `Interlocked` operation, or a lock) between the write and the read prevents this. The lesson: **lock-free code is very hard to get right. Use locks, `Interlocked`, concurrent collections, and channels; reach for `Volatile` only for simple flags and published references.**

### Lazy initialization

Thread-safe lazy initialization is common enough to have dedicated helpers:

```csharp
// file: lazy.cs
var lazy = new Lazy<ExpensiveClient>(() => new ExpensiveClient());   // thread-safe by default
Parallel.For(0, 10, i => _ = lazy.Value);
Console.WriteLine($"instances created: {ExpensiveClient.Created}");

ExpensiveClient.Created = 0;
ExpensiveClient? field = null;
var seen = new System.Collections.Concurrent.ConcurrentBag<ExpensiveClient>();
Parallel.For(0, 10, i => seen.Add(LazyInitializer.EnsureInitialized(ref field, () => new ExpensiveClient())));
Console.WriteLine($"EnsureInitialized: factory ran more than once: {ExpensiveClient.Created > 1}");
Console.WriteLine($"EnsureInitialized: every caller got the same instance: {seen.All(c => ReferenceEquals(c, field))}");

class ExpensiveClient
{
    public static int Created;
    public ExpensiveClient() { Interlocked.Increment(ref Created); Thread.Sleep(20); }
}
```

```console
$ dotnet run lazy.cs
instances created: 1
EnsureInitialized: factory ran more than once: True
EnsureInitialized: every caller got the same instance: True
```

`Lazy<T>` with the default `LazyThreadSafetyMode.ExecutionAndPublication` runs the factory exactly once. `LazyInitializer.EnsureInitialized(ref field, factory)` without a lock object uses the *publication-only* mode: several threads may run the factory at the same time, but only one result is stored. A `static readonly` field initialized in a static constructor is also thread-safe (the runtime runs type initializers once).

---

## 19. Concurrent collections

`System.Collections.Concurrent` contains collections that many threads can use at once without external locks:

| Type | Description |
|---|---|
| `ConcurrentDictionary<TKey,TValue>` | hash map with fine-grained locking; lock-free reads |
| `ConcurrentQueue<T>` | lock-free FIFO queue |
| `ConcurrentStack<T>` | lock-free LIFO stack |
| `ConcurrentBag<T>` | unordered bag with per-thread lists (good when the same threads add and take) |
| `BlockingCollection<T>` | blocking producer/consumer wrapper (legacy; prefer channels) |

A normal `Dictionary<TKey,TValue>` or `List<T>` written from several threads without a lock can corrupt its internal state (lost items, exceptions, or even infinite loops in old .NET versions). Reads from several threads are safe only if nobody writes.

### ConcurrentDictionary and the GetOrAdd trap

`GetOrAdd(key, factory)` and `AddOrUpdate` are atomic as far as the *dictionary* is concerned, but the **factory runs outside the lock**. Two threads that miss the same key at the same time both run the factory; only one value is stored, the other is thrown away. That is a problem when the factory is expensive or has side effects (opens a connection, calls an API, increments a counter).

```csharp
// file: getoradd.cs
using System.Collections.Concurrent;

var cache = new ConcurrentDictionary<string, string>();
int factoryCalls = 0;
using var bothInside = new Barrier(2);           // forces both threads into the factory at once

string Factory(string key)
{
    Interlocked.Increment(ref factoryCalls);
    bothInside.SignalAndWait();                  // wait until the other thread is also here
    return $"{key}-connection-{Environment.CurrentManagedThreadId}";
}

var results = await Task.WhenAll(
    Task.Run(() => cache.GetOrAdd("db", Factory)),
    Task.Run(() => cache.GetOrAdd("db", Factory)));
Console.WriteLine($"factory calls: {factoryCalls}");
Console.WriteLine($"both callers got the same stored value: {results[0] == results[1]}");

// Fix: store Lazy<T> so that only the cheap Lazy wrapper can be created twice;
// the expensive work runs once, inside Lazy.Value.
var safe = new ConcurrentDictionary<string, Lazy<string>>();
int expensiveCalls = 0;
await Task.WhenAll(Enumerable.Range(0, 8).Select(_ => Task.Run(() =>
    safe.GetOrAdd("db", k => new Lazy<string>(() =>
    {
        Interlocked.Increment(ref expensiveCalls);
        Thread.Sleep(50);
        return $"{k}-connection";
    })).Value)));
Console.WriteLine($"with Lazy<T>: expensive factory calls = {expensiveCalls}");
```

```console
$ dotnet run getoradd.cs
factory calls: 2
both callers got the same stored value: True
with Lazy<T>: expensive factory calls = 1
```

Other `ConcurrentDictionary` facts:

- Use the overloads that take a state argument (`GetOrAdd(key, static (k, arg) => ..., arg)`) to avoid allocating a closure on every call.
- `AddOrUpdate(key, addValue, (k, old) => newValue)` may call the update delegate **several times** under contention (it retries); keep it pure.
- `TryUpdate(key, newValue, comparisonValue)` is the dictionary's compare-and-swap.
- `Count`, `IsEmpty` (in older versions), `Keys`, `Values` and `ToArray()` take **all** internal locks: expensive on a busy dictionary. Enumerating with `foreach` takes no locks but is not a snapshot: it may or may not see concurrent changes.
- Doing "check then act" with two calls (`if (!d.ContainsKey(k)) d[k] = v;`) is a race, even on a concurrent dictionary. Use the single atomic method that does what you need.

### ConcurrentQueue, ConcurrentStack, ConcurrentBag

```csharp
// file: concurrent-queue.cs
using System.Collections.Concurrent;

var queue = new ConcurrentQueue<int>();
Parallel.For(0, 1000, i => queue.Enqueue(i));
int dequeued = 0;
Parallel.For(0, 4, w => { while (queue.TryDequeue(out _)) Interlocked.Increment(ref dequeued); });
Console.WriteLine($"enqueued 1000, dequeued {dequeued}, left {queue.Count}");

var stack = new ConcurrentStack<int>();
stack.PushRange([1, 2, 3, 4, 5]);
var top = new int[2];
int popped = stack.TryPopRange(top);
Console.WriteLine($"popped {popped}: {string.Join(",", top)}");

var bag = new ConcurrentBag<string>();
Parallel.ForEach(new[] { "a", "b", "c" }, s => bag.Add(s));
Console.WriteLine($"bag has {bag.Count} items: {string.Join(",", bag.Order())}");
```

```console
$ dotnet run concurrent-queue.cs
enqueued 1000, dequeued 1000, left 0
popped 2: 5,4
bag has 3 items: a,b,c
```

### BlockingCollection (legacy)

`BlockingCollection<T>` wraps a concurrent collection with a bounded capacity and *blocking* `Add`/`Take`. It predates async/await: every waiting consumer blocks a thread. You will see it in older code; for new code use `Channel<T>` ([section 13](#13-channels-producerconsumer-pipelines)).

```csharp
// file: blockingcollection.cs
using System.Collections.Concurrent;

using var jobs = new BlockingCollection<string>(boundedCapacity: 2);
var consumer = Task.Run(() =>
{
    foreach (var job in jobs.GetConsumingEnumerable())   // blocks until an item or CompleteAdding
        Console.WriteLine($"processing {job}");
});
foreach (var j in new[] { "j1", "j2", "j3" }) jobs.Add(j);  // blocks when 2 items are waiting
jobs.CompleteAdding();
consumer.Wait();
```

```console
$ dotnet run blockingcollection.cs
processing j1
processing j2
processing j3
```

---

## 20. Immutable and frozen data for concurrency

Data that never changes needs no locks: any number of threads can read it. Two patterns make this practical.

**Copy-on-write with an atomic swap.** Keep the current state in an immutable object referenced by one field. Readers read the field (one volatile read) and use the snapshot. Writers build a *new* object and swap the reference with `Interlocked.CompareExchange` (or `ImmutableInterlocked.Update`, which does the CAS loop for you).

**Frozen collections** (`FrozenDictionary`, `FrozenSet`, .NET 8+) are built once and optimized for lookups; ideal for configuration, routing tables and reference data that changes rarely (rebuild and swap the reference when it does).

```csharp
// file: immutable.cs
using System.Collections.Frozen;
using System.Collections.Immutable;

// Copy-on-write subscriber list: readers never lock.
var hub = new EventHub();
Parallel.For(0, 100, i => hub.Subscribe($"client-{i}"));
Console.WriteLine($"subscribers: {hub.Subscribers.Count}");
var snapshot = hub.Subscribers;                 // a stable snapshot
hub.Subscribe("late-client");
Console.WriteLine($"old snapshot still has {snapshot.Count}, new state has {hub.Subscribers.Count}");

// Read-mostly reference data: build once, swap atomically on reload.
var catalog = new PriceCatalog(new Dictionary<string, decimal> { ["SKU-1"] = 9.99m });
Console.WriteLine($"price: {catalog.Get("SKU-1")}");
catalog.Reload(new Dictionary<string, decimal> { ["SKU-1"] = 8.49m, ["SKU-2"] = 3m });
Console.WriteLine($"price after reload: {catalog.Get("SKU-1")}");

class EventHub
{
    private ImmutableList<string> _subscribers = ImmutableList<string>.Empty;
    public ImmutableList<string> Subscribers => Volatile.Read(ref _subscribers);
    public void Subscribe(string name) =>
        ImmutableInterlocked.Update(ref _subscribers, list => list.Add(name));   // CAS loop inside
}

class PriceCatalog(IDictionary<string, decimal> initial)
{
    private FrozenDictionary<string, decimal> _prices = initial.ToFrozenDictionary();
    public decimal Get(string sku) => Volatile.Read(ref _prices)[sku];
    public void Reload(IDictionary<string, decimal> fresh) =>
        Volatile.Write(ref _prices, fresh.ToFrozenDictionary());
}
```

```console
$ dotnet run immutable.cs
subscribers: 100
old snapshot still has 100, new state has 101
price: 9.99
price after reload: 8.49
```

Records with `init` properties and `with` expressions ([guide 01](01-csharp-language.md)) give you immutable domain objects for free: an `Order` snapshot passed to another thread cannot be changed under it. Messages passed through channels should be immutable for the same reason.

---

## 21. Timers and TimeProvider

.NET has several timers. Choose by what the callback does:

| Timer | Callback style | Use it for |
|---|---|---|
| `PeriodicTimer` (.NET 6+) | `await timer.WaitForNextTickAsync(ct)` in a loop | **default choice** for periodic async work: no overlap, easy cancellation |
| `System.Threading.Timer` | callback on the thread pool | low-level, fire-and-forget callbacks; base of the others |
| `System.Timers.Timer` | `Elapsed` event on the pool (or a `SynchronizingObject`) | older component-style code |
| `DispatcherTimer`, WinForms `Timer` | on the UI thread | UI apps only ([guide 11](11-ui-blazor-maui-desktop.md)) |
| `TimeProvider.CreateTimer` | like `System.Threading.Timer`, but testable | library code that needs fake time in tests |

### PeriodicTimer

```csharp
// file: periodictimer.cs
using System.Diagnostics;

using var timer = new PeriodicTimer(TimeSpan.FromMilliseconds(100));
var sw = Stopwatch.StartNew();
long last = 0;
for (int tick = 1; tick <= 4 && await timer.WaitForNextTickAsync(); tick++)
{
    long gap = sw.ElapsedMilliseconds - last;
    string when = tick == 3 ? (gap < 50 ? "immediately after the slow tick" : "late") : "on schedule";
    Console.WriteLine($"tick {tick}: {when}");
    if (tick == 2) await Task.Delay(250);        // a slow iteration: ticks at 300 and 400 ms are missed
    last = sw.ElapsedMilliseconds;
}

timer.Dispose();                                  // stops the timer...
Console.WriteLine($"after Dispose, WaitForNextTickAsync returns {await timer.WaitForNextTickAsync()}");
```

```console
$ dotnet run periodictimer.cs
tick 1: on schedule
tick 2: on schedule
tick 3: immediately after the slow tick
tick 4: on schedule
after Dispose, WaitForNextTickAsync returns False
```

`PeriodicTimer` never runs your code concurrently with itself. If one iteration is slow, the timer remembers **one** missed tick (tick 3 is delivered at once), and the other missed ticks are dropped, so the loop cannot pile up. Pass a `CancellationToken` to `WaitForNextTickAsync(ct)` to stop the loop with an `OperationCanceledException`. `WaitForNextTickAsync` returns `false` after `timer.Dispose()`, which is another clean way to stop the loop. Only one consumer may wait on a `PeriodicTimer` at a time.

### System.Threading.Timer and overlapping callbacks

`System.Threading.Timer` invokes its callback on the thread pool every period **regardless of whether the previous callback has finished**. A callback that is slower than the period runs concurrently with itself.

```csharp
// file: threadingtimer.cs
int running = 0, maxRunning = 0, calls = 0;
using var timer = new Timer(_ =>
{
    int now = Interlocked.Increment(ref running);
    InterlockedMax(ref maxRunning, now);
    Interlocked.Increment(ref calls);
    Thread.Sleep(250);                       // slower than the 50 ms period
    Interlocked.Decrement(ref running);
}, state: null, dueTime: 0, period: 50);

await Task.Delay(600);
timer.Change(Timeout.Infinite, Timeout.Infinite);     // stop future callbacks
Console.WriteLine($"callbacks overlapped: {maxRunning > 1}");

static void InterlockedMax(ref int target, int value)
{
    int seen;
    while ((seen = Volatile.Read(ref target)) < value &&
           Interlocked.CompareExchange(ref target, value, seen) != seen) { }
}
```

```console
$ dotnet run threadingtimer.cs
callbacks overlapped: True
```

Other gotchas: keep a reference to the timer (an unreferenced `Timer` can be garbage-collected and stop firing), dispose it, and do not pass an async lambda (it becomes `async void`). `timer.Dispose(WaitHandle)` or `await timer.DisposeAsync()` wait for running callbacks to finish.

### TimeProvider and fake time in tests

`TimeProvider` (.NET 8+) is an abstraction over the clock and timers ([guide 02](02-base-class-library.md) covers `GetUtcNow` and time zones). For concurrency code the important members are `CreateTimer`, `GetTimestamp`, and the `TimeProvider` overloads of `Task.Delay`, `Task.WaitAsync`, `new CancellationTokenSource(delay, provider)` and `new PeriodicTimer(period, provider)`. In production you pass `TimeProvider.System`; in tests you pass a **`FakeTimeProvider`** from the `Microsoft.Extensions.TimeProvider.Testing` package and move time forward by hand, so a test of "retry after 30 seconds" runs in microseconds. [Guide 05](05-testing.md) shows it inside xUnit tests; here is the mechanism:

```csharp
// file: faketime.cs
#:package Microsoft.Extensions.TimeProvider.Testing@11.0.1
using Microsoft.Extensions.Time.Testing;

var fake = new FakeTimeProvider(startDateTime: new DateTimeOffset(2026, 12, 1, 8, 0, 0, TimeSpan.Zero));
var poller = new StatusPoller(fake);
Task loop = poller.RunAsync(maxPolls: 3);

Console.WriteLine($"polls before advancing time: {poller.Polls}");
for (int i = 0; i < 3; i++)
{
    fake.Advance(TimeSpan.FromSeconds(30));     // instantly "wait" 30 seconds
    await Task.Yield();                          // let the continuation run
    Console.WriteLine($"after +{30 * (i + 1)} s: polls = {poller.Polls}, clock = {fake.GetUtcNow():HH:mm:ss}");
}
await loop;

// Timeouts are testable too
using var cts = new CancellationTokenSource(TimeSpan.FromMinutes(5), fake);
fake.Advance(TimeSpan.FromMinutes(5));
Console.WriteLine($"token canceled after fake 5 minutes: {cts.IsCancellationRequested}");

class StatusPoller(TimeProvider time)
{
    public int Polls;
    public async Task RunAsync(int maxPolls)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromSeconds(30), time);
        while (Polls < maxPolls && await timer.WaitForNextTickAsync())
            Polls++;
    }
}
```

```console
$ dotnet run faketime.cs
polls before advancing time: 0
after +30 s: polls = 1, clock = 08:00:30
after +60 s: polls = 2, clock = 08:01:00
after +90 s: polls = 3, clock = 08:01:30
token canceled after fake 5 minutes: True
```

To make your own code testable, take a `TimeProvider` in the constructor (register `TimeProvider.System` as a singleton in DI) and never call `DateTime.UtcNow`, `Task.Delay(ms)` or `new Timer(...)` directly in logic that you want to test.

---

## 22. Thread-local state and AsyncLocal&lt;T&gt;

Sometimes data should be *ambient*: available to all code in a flow without passing it as a parameter (a correlation ID, the current user, a transaction). There are three mechanisms, and only one works with `async`.

| Mechanism | Scope | Survives `await`? |
|---|---|---|
| `[ThreadStatic] static T field` | per thread | **No**: after an await you may be on another thread |
| `ThreadLocal<T>` | per thread, with a lazy factory and `.Values` | **No** |
| `AsyncLocal<T>` | per *logical flow* (`ExecutionContext`) | **Yes** |

```csharp
// file: asynclocal.cs
var threadLocal = new ThreadLocal<string?>();
var asyncLocal = new AsyncLocal<string?>();

await HandleRequestAsync("req-1");

async Task HandleRequestAsync(string id)
{
    threadLocal.Value = id;
    asyncLocal.Value = id;
    await Task.Delay(50);                                  // probably resumes on another thread
    Console.WriteLine($"after await: ThreadLocal={threadLocal.Value ?? "(null)"}, AsyncLocal={asyncLocal.Value}");

    await Task.Run(() =>
    {
        Console.WriteLine($"in child task: AsyncLocal={asyncLocal.Value}");  // flows into children
        asyncLocal.Value = "changed-by-child";                               // does NOT flow back
    });
    Console.WriteLine($"after child: AsyncLocal={asyncLocal.Value}");
}
```

```console
$ dotnet run asynclocal.cs
after await: ThreadLocal=(null), AsyncLocal=req-1
in child task: AsyncLocal=req-1
after child: AsyncLocal=req-1
```

How `AsyncLocal<T>` behaves:

- The value is stored in the `ExecutionContext`, which is captured when you `await`, call `Task.Run`, queue a work item, or start a timer, and restored when the continuation runs.
- It flows **down** (into awaited methods and child tasks), never **up**: a change made inside an awaited `async` method is not visible to the caller after the `await`. (Changes made inside a synchronous method call *are* visible, because no context is captured.)
- Store immutable values. If you store a mutable object, every flow that captured it shares and can mutate the same instance.
- `ExecutionContext.SuppressFlow()` stops the flow (for example, so that a long-lived background loop started during a request does not keep the request's state alive).
- Frameworks use it for you: `Activity.Current` (OpenTelemetry tracing), `ILogger` scopes, `IHttpContextAccessor`, ambient `TransactionScope` (with `TransactionScopeAsyncFlowOption.Enabled`).

`ThreadLocal<T>` is still useful for per-thread caches in CPU-bound parallel code (for example a `Random` or a buffer per worker thread), where there is no `await`.

---

## 23. TaskCompletionSource: bridging callbacks and events

`TaskCompletionSource<T>` (TCS) creates a task that **you** complete by hand with `SetResult`, `SetException` or `SetCanceled` (or the `Try...` versions, which do not throw if the task is already complete). It is the adapter from any callback- or event-based API to `await`. A non-generic `TaskCompletionSource` exists for tasks without a result.

### Wrapping an event

```csharp
// file: tcs-event.cs
var device = new Thermometer();
double reading = await device.ReadOnceAsync(TimeSpan.FromSeconds(1));
Console.WriteLine($"reading: {reading} °C");

class Thermometer
{
    public event EventHandler<double>? ReadingAvailable;

    public void StartMeasurement() =>
        ThreadPool.QueueUserWorkItem(_ => { Thread.Sleep(50); ReadingAvailable?.Invoke(this, 21.5); });

    public async Task<double> ReadOnceAsync(TimeSpan timeout, CancellationToken ct = default)
    {
        var tcs = new TaskCompletionSource<double>(TaskCreationOptions.RunContinuationsAsynchronously);
        EventHandler<double> handler = (_, value) => tcs.TrySetResult(value);
        ReadingAvailable += handler;
        try
        {
            StartMeasurement();
            return await tcs.Task.WaitAsync(timeout, ct);   // timeout and cancellation for free
        }
        finally
        {
            ReadingAvailable -= handler;                      // always unsubscribe
        }
    }
}
```

```console
$ dotnet run tcs-event.cs
reading: 21.5 °C
```

### Why RunContinuationsAsynchronously matters

By default, `SetResult` runs the awaiting code (the continuation) **synchronously, inside the `SetResult` call**, on the thread that completes the task. The thread that calls `SetResult` is then hijacked by someone else's code: it may hold a lock, it may be an I/O callback thread, and it does not get control back until the continuation reaches its next await. This causes surprising deadlocks and stalls. `TaskCreationOptions.RunContinuationsAsynchronously` queues the continuation to the thread pool instead.

```csharp
// file: tcs-inline.cs
await Demo(TaskCreationOptions.None);
await Demo(TaskCreationOptions.RunContinuationsAsynchronously);

static async Task Demo(TaskCreationOptions options)
{
    Console.WriteLine($"--- {options}");
    var tcs = new TaskCompletionSource(options);
    var waiter = Task.Run(async () =>
    {
        await tcs.Task;
        Console.WriteLine("  continuation runs");
        Thread.Sleep(200);                 // continuation does slow work
        Console.WriteLine("  continuation done");
    });
    await Task.Delay(100);                 // make sure the waiter is waiting
    Console.WriteLine("  calling SetResult");
    tcs.SetResult();
    Console.WriteLine("  SetResult returned");
    await waiter;
}
```

```console
$ dotnet run tcs-inline.cs
--- None
  calling SetResult
  continuation runs
  continuation done
  SetResult returned
--- RunContinuationsAsynchronously
  calling SetResult
  SetResult returned
  continuation runs
  continuation done
```

With `None`, `SetResult` does not return until the continuation has done its 200 ms of work. Use `RunContinuationsAsynchronously` for every TCS unless you have a measured reason not to.

### Other bridges

- **Old APM APIs** (`BeginXxx`/`EndXxx`): `Task.Factory.FromAsync(BeginRead, EndRead, ...)`.
- **A `WaitHandle`**: `ThreadPool.RegisterWaitForSingleObject` plus a TCS, or simply `await Task.Run(() => handle.WaitOne())` if it is rare.
- **A cancellation token as a task**: `var tcs = new TaskCompletionSource(); using var reg = ct.Register(() => tcs.TrySetCanceled(ct));` (or `Task.Delay(Timeout.Infinite, ct)`).
- **Process exit**: `await process.WaitForExitAsync(ct)` already exists; you do not need a TCS.

---

## 24. Rate limiting with System.Threading.RateLimiting

The `System.Threading.RateLimiting` package (part of the ASP.NET Core shared framework; a NuGet package for other apps) provides limiters that decide whether an operation may proceed now. ASP.NET Core's rate-limiting middleware is built on it ([guide 07](07-aspnet-core.md)); you can also use it directly to protect outgoing calls (stay below a partner API's quota) or internal resources.

| Limiter | Rule |
|---|---|
| `ConcurrencyLimiter` | at most N operations at the same time (like a semaphore, with a queue) |
| `FixedWindowRateLimiter` | at most N per window (for example 100 per minute; resets at window boundaries) |
| `SlidingWindowRateLimiter` | at most N per window, window divided into segments to avoid bursts at boundaries |
| `TokenBucketRateLimiter` | a bucket of tokens refilled at a fixed rate; allows short bursts up to the bucket size |
| `PartitionedRateLimiter<T>` | a separate limiter per key (per user, per tenant, per IP) |

Each call returns a `RateLimitLease`: check `IsAcquired`, and dispose the lease when done (for a `ConcurrencyLimiter`, disposing releases the slot).

```csharp
// file: ratelimit.cs
#:package System.Threading.RateLimiting@11.0.0
using System.Threading.RateLimiting;

// Token bucket: 3 tokens, refill 1 token per 100 ms period. AutoReplenishment = false means the
// limiter's internal timer is off and we call TryReplenish ourselves (it still respects the period).
using var bucket = new TokenBucketRateLimiter(new TokenBucketRateLimiterOptions
{
    TokenLimit = 3,
    TokensPerPeriod = 1,
    ReplenishmentPeriod = TimeSpan.FromMilliseconds(100),
    AutoReplenishment = false,
    QueueLimit = 0,
});

for (int i = 1; i <= 5; i++)
{
    using RateLimitLease lease = bucket.AttemptAcquire();
    Console.WriteLine($"request {i}: {(lease.IsAcquired ? "allowed" : "rejected")}");
}
Thread.Sleep(150);                                       // one period passes...
bucket.TryReplenish();                                   // ...so this adds 1 token
using (var lease = bucket.AttemptAcquire())
    Console.WriteLine($"after refill: {(lease.IsAcquired ? "allowed" : "rejected")}");

// Concurrency limiter with a queue: callers wait (asynchronously) for a slot.
using var concurrency = new ConcurrencyLimiter(new ConcurrencyLimiterOptions
{
    PermitLimit = 2,
    QueueLimit = 10,
    QueueProcessingOrder = QueueProcessingOrder.OldestFirst,
});
int active = 0, peak = 0;
await Task.WhenAll(Enumerable.Range(0, 8).Select(async _ =>
{
    using RateLimitLease lease = await concurrency.AcquireAsync();
    int now = Interlocked.Increment(ref active);
    lock (concurrency) peak = Math.Max(peak, now);
    await Task.Delay(20);
    Interlocked.Decrement(ref active);
}));
Console.WriteLine($"concurrency limiter peak: {peak}");

// Partitioned: a fixed window per customer.
using var perCustomer = PartitionedRateLimiter.Create<string, string>(customer =>
    RateLimitPartition.GetFixedWindowLimiter(customer, _ => new FixedWindowRateLimiterOptions
    {
        PermitLimit = 2,
        Window = TimeSpan.FromMinutes(1),
        QueueLimit = 0,
    }));
foreach (var customer in new[] { "alice", "alice", "alice", "bob" })
{
    using var lease = perCustomer.AttemptAcquire(customer);
    string retry = lease.TryGetMetadata(MetadataName.RetryAfter, out TimeSpan after) ? $" (retry after {after.TotalSeconds:0} s)" : "";
    Console.WriteLine($"{customer}: {(lease.IsAcquired ? "allowed" : "rejected")}{retry}");
}
```

```console
$ dotnet run ratelimit.cs
request 1: allowed
request 2: allowed
request 3: allowed
request 4: rejected
request 5: rejected
after refill: allowed
concurrency limiter peak: 2
alice: allowed
alice: allowed
alice: rejected (retry after 60 s)
bob: allowed
```

To limit an `HttpClient`, put the limiter in a `DelegatingHandler` that acquires a lease before `base.SendAsync` and returns a `429` response (or waits) when the lease is not acquired. The `Microsoft.Extensions.Http.Resilience` package includes a ready-made rate limiter strategy ([guide 09](09-distributed-systems-and-aspire.md)).

---

## 25. TPL Dataflow

**TPL Dataflow** (`System.Threading.Tasks.Dataflow`, included in the .NET shared framework) builds processing graphs out of *blocks*. Each block has an input buffer, runs a delegate with configurable parallelism, and passes results to linked blocks. It predates channels and is higher level: parallelism, bounded buffers, batching, ordering and completion propagation are options instead of code you write.

| Block | Role |
|---|---|
| `TransformBlock<TIn,TOut>` | one input → one output (async delegates allowed) |
| `TransformManyBlock<TIn,TOut>` | one input → zero or more outputs |
| `ActionBlock<T>` | consumer at the end of the pipeline |
| `BatchBlock<T>` | groups N items into an array |
| `BufferBlock<T>` | a plain async queue |
| `BroadcastBlock<T>` | sends every item to all linked targets |
| `JoinBlock<T1,T2>` | pairs items from two sources |

```csharp
// file: dataflow.cs
using System.Threading.Tasks.Dataflow;

var options = new ExecutionDataflowBlockOptions
{
    MaxDegreeOfParallelism = 4,     // 4 items processed at once in this block
    BoundedCapacity = 8,            // backpressure: SendAsync waits when 8 items are buffered
    EnsureOrdered = true,           // outputs keep input order even with parallelism (default)
};
var link = new DataflowLinkOptions { PropagateCompletion = true };

var parse = new TransformBlock<string, int>(line => int.Parse(line), options);
var enrich = new TransformBlock<int, (int Id, decimal Total)>(async id =>
{
    await Task.Delay(10 * (5 - id % 5));     // uneven latency: later items may finish first
    return (id, id * 9.99m);
}, options);
var batch = new BatchBlock<(int Id, decimal Total)>(batchSize: 3);
var save = new ActionBlock<(int Id, decimal Total)[]>(rows =>
    Console.WriteLine($"saving batch: {string.Join(", ", rows.Select(r => r.Id))}"));

parse.LinkTo(enrich, link);
enrich.LinkTo(batch, link);
batch.LinkTo(save, link);

foreach (var line in Enumerable.Range(1, 8).Select(i => i.ToString()))
    await parse.SendAsync(line);              // respects BoundedCapacity (Post would just return false)
parse.Complete();                             // completion flows down the links
await save.Completion;
Console.WriteLine("pipeline complete");
```

```console
$ dotnet run dataflow.cs
saving batch: 1, 2, 3
saving batch: 4, 5, 6
saving batch: 7, 8
pipeline complete
```

Even though items finish out of order inside `enrich`, `EnsureOrdered = true` releases them in input order, and the last incomplete batch (7, 8) is flushed when completion arrives.

Dataflow or channels? Channels are smaller, faster and the modern default for a queue between producer and consumer code you write yourself. Dataflow pays off when you need its built-in features: per-block parallelism with ordering, batching, broadcast or join, and declarative linking with completion and fault propagation. Errors: an exception in a block faults that block; with `PropagateCompletion` the fault flows to linked blocks and surfaces at the final `Completion` as an `AggregateException`.

---

## 26. Background work in applications

In an application built on the Generic Host (ASP.NET Core, worker services), long-running background work belongs in an `IHostedService`, usually a subclass of `BackgroundService`. The host starts it, passes a `stoppingToken` that is canceled on shutdown, and waits (up to `HostOptions.ShutdownTimeout`, 30 seconds by default) for it to finish. [Guide 06](06-hosting-di-config-logging.md) covers the host, lifetimes, scopes and configuration in depth; this section shows the concurrency pattern that appears most often: **a request handler queues work, a background service processes it**.

```csharp
// file: queued-worker.cs
#:package Microsoft.Extensions.Hosting@11.0.0
using System.Threading.Channels;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

var builder = Host.CreateApplicationBuilder(args);
builder.Logging.ClearProviders();
builder.Services.AddSingleton(Channel.CreateBounded<OrderPlaced>(new BoundedChannelOptions(100)
{
    FullMode = BoundedChannelFullMode.Wait,
}));
builder.Services.AddHostedService<EmailSender>();
using var host = builder.Build();
await host.StartAsync();

// Simulate three requests that enqueue work and return immediately.
var queue = host.Services.GetRequiredService<Channel<OrderPlaced>>().Writer;
foreach (var id in new[] { 101, 102, 103 })
{
    await queue.WriteAsync(new OrderPlaced(id));
    Console.WriteLine($"request: order {id} accepted");
}
queue.Complete();                                 // demo only: lets the worker drain and finish
await Task.Delay(300);
await host.StopAsync();                           // cancels stoppingToken and waits for the worker

record OrderPlaced(int OrderId);

sealed class EmailSender(Channel<OrderPlaced> channel) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        try
        {
            await foreach (var evt in channel.Reader.ReadAllAsync(stoppingToken))
            {
                try
                {
                    await Task.Delay(50, stoppingToken);          // send the email
                    Console.WriteLine($"worker: confirmation sent for order {evt.OrderId}");
                }
                catch (Exception ex) when (ex is not OperationCanceledException)
                {
                    Console.WriteLine($"worker: failed for {evt.OrderId}: {ex.Message}");  // one bad item must not kill the loop
                }
            }
        }
        catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested) { }
        Console.WriteLine("worker: stopped");
    }
}
```

```console
$ dotnet run queued-worker.cs
request: order 101 accepted
request: order 102 accepted
request: order 103 accepted
worker: confirmation sent for order 101
worker: confirmation sent for order 102
worker: confirmation sent for order 103
worker: stopped
```

Rules for background services:

- Catch exceptions **per item** inside the loop. Since .NET 6, an unhandled exception that escapes `ExecuteAsync` stops the whole host by default (`BackgroundServiceExceptionBehavior.StopHost`).
- `ExecuteAsync` should return a task quickly (do not block before the first `await`), because hosted services are started one after another. In .NET 10+, `BackgroundService.StartAsync` runs `ExecuteAsync` on a background task, so a blocking start no longer delays other services, but await-friendly code is still the rule.
- Scoped services (a `DbContext`) must be resolved from a scope created per item with `IServiceScopeFactory`, not injected into the singleton hosted service.
- An in-memory queue loses its items if the process crashes. For work that must survive restarts, use a durable queue or the outbox pattern ([guide 09](09-distributed-systems-and-aspire.md)).

---

## 27. Races and deadlocks you can reproduce

Concurrency bugs are timing-dependent, which makes them hard to reproduce. The examples in this section use barriers and events to **force** the bad interleaving every time. This is also a useful technique for writing regression tests for concurrency bugs.

### Check-then-act race (TOCTOU)

*Time of check to time of use*: a thread checks a condition, then acts on it, but another thread changes the state in between.

```csharp
// file: race-checkthenact.cs
var stock = new Inventory(available: 1);
using var bothChecked = new Barrier(2);

var buyers = new[] { "alice", "bob" }.Select(name => Task.Run(() =>
    stock.TryBuyRacy(name, afterCheck: () => bothChecked.SignalAndWait()))).ToArray();
await Task.WhenAll(buyers);
Console.WriteLine($"racy version: sold {stock.Sold} of 1 item, stock now {stock.Available}");

var safe = new Inventory(available: 1);
var results = await Task.WhenAll(new[] { "alice", "bob" }.Select(n => Task.Run(() => safe.TryBuySafe(n))));
Console.WriteLine($"safe version: sold {safe.Sold} of 1 item, stock now {safe.Available}");

class Inventory(int available)
{
    private readonly Lock _gate = new();
    public int Available = available;
    public int Sold;

    public bool TryBuyRacy(string who, Action afterCheck)
    {
        if (Available > 0)               // check
        {
            afterCheck();                // the "unlucky timing", forced by a barrier
            Available--;                 // act
            Interlocked.Increment(ref Sold);
            return true;
        }
        return false;
    }

    public bool TryBuySafe(string who)
    {
        lock (_gate)                     // check and act are one atomic step
        {
            if (Available == 0) return false;
            Available--;
            Sold++;
            return true;
        }
    }
}
```

```console
$ dotnet run race-checkthenact.cs
racy version: sold 2 of 1 item, stock now -1
safe version: sold 1 of 1 item, stock now 0
```

The same bug happens across processes when two web servers read a row, check it, and update it. The fix there is optimistic concurrency or a database-side atomic update ([guide 08](08-data-access-and-ef-core.md)), not a `lock`.

### Lock-ordering deadlock

Thread 1 takes lock A then B; thread 2 takes B then A. If each gets its first lock, both wait forever. The example forces that timing and uses `TryEnter` with a timeout to detect the deadlock instead of hanging.

```csharp
// file: deadlock-order.cs
var accountA = new Lock();
var accountB = new Lock();
using var bothHoldFirst = new Barrier(2);

bool Transfer(Lock first, Lock second)
{
    lock (first)
    {
        bothHoldFirst.SignalAndWait();                   // force: both threads hold their first lock
        if (!second.TryEnter(TimeSpan.FromMilliseconds(500)))
            return false;                                 // would wait forever with a plain lock
        try { return true; }
        finally { second.Exit(); }
    }
}

var t1 = Task.Run(() => Transfer(accountA, accountB));
var t2 = Task.Run(() => Transfer(accountB, accountA));   // opposite order!
var ok = await Task.WhenAll(t1, t2);
Console.WriteLine($"opposite lock order: transfers completed = [{string.Join(", ", ok)}] -> deadlock");

// Fix: always acquire locks in one global order (here: by a stable id).
bool TransferOrdered(int fromId, Lock from, int toId, Lock to)
{
    var (first, second) = fromId < toId ? (from, to) : (to, from);
    lock (first) lock (second) return true;
}
var r = await Task.WhenAll(
    Task.Run(() => TransferOrdered(1, accountA, 2, accountB)),
    Task.Run(() => TransferOrdered(2, accountB, 1, accountA)));
Console.WriteLine($"consistent lock order: transfers completed = [{string.Join(", ", r)}]");
```

```console
$ dotnet run deadlock-order.cs
opposite lock order: transfers completed = [False, False] -> deadlock
consistent lock order: transfers completed = [True, True]
```

### Async re-entrancy deadlock with SemaphoreSlim

`SemaphoreSlim` is not re-entrant. A method that holds it and calls another method that waits on the same semaphore waits for itself.

```csharp
// file: deadlock-semaphore.cs
var repo = new OrderRepository();
var save = repo.SaveWithAuditAsync();
var finished = await Task.WhenAny(save, Task.Delay(1000));
Console.WriteLine(finished == save ? "completed" : "stuck: SaveWithAuditAsync waits for a semaphore it already holds");

class OrderRepository
{
    private readonly SemaphoreSlim _mutex = new(1, 1);

    public async Task SaveWithAuditAsync()
    {
        await _mutex.WaitAsync();
        try
        {
            await Task.Delay(10);
            await WriteAuditAsync();             // also takes _mutex -> waits forever
        }
        finally { _mutex.Release(); }
    }

    public async Task WriteAuditAsync()
    {
        await _mutex.WaitAsync();
        try { await Task.Delay(10); }
        finally { _mutex.Release(); }
    }
}
```

```console
$ dotnet run deadlock-semaphore.cs
stuck: SaveWithAuditAsync waits for a semaphore it already holds
```

The fix is structural: public methods take the lock and call private "already locked" helpers (`WriteAuditCoreAsync`) that do not.

### Closures that capture a shared variable

A lambda captures *variables*, not values. A `for` loop has one variable for all iterations, so every lambda sees its final value. (`foreach` creates a fresh variable per iteration since C# 5, so it does not have this problem.)

```csharp
// file: race-closure.cs
var actions = new List<Action>();
for (int i = 0; i < 3; i++)
    actions.Add(() => Console.Write($"{i} "));      // captures the single variable i
actions.ForEach(a => a());
Console.WriteLine("<- for loop");

actions.Clear();
for (int i = 0; i < 3; i++)
{
    int copy = i;                                    // a fresh variable per iteration
    actions.Add(() => Console.Write($"{copy} "));
}
actions.ForEach(a => a());
Console.WriteLine("<- copied");
```

```console
$ dotnet run race-closure.cs
3 3 3 <- for loop
0 1 2 <- copied
```

With `Task.Run(() => Use(i))` in a `for` loop the same bug appears, but the printed values change from run to run depending on how fast the tasks start.

### Torn reads of large structs

Reads and writes larger than the pointer size are not atomic. A reader can see half of one write and half of another: a value that was never written.

```csharp
// file: race-torn.cs
var shared = new Holder();
bool stop = false;
var writer = new Thread(() =>
{
    var a = new Money(1, 1, 1); var b = new Money(2, 2, 2);
    while (!Volatile.Read(ref stop)) { shared.Value = a; shared.Value = b; }
});
writer.Start();

bool torn = false;
for (int i = 0; i < 50_000_000 && !torn; i++)
{
    Money m = shared.Value;
    if (m.Units != m.Cents || m.Cents != m.Scale) torn = true;   // only (1,1,1) and (2,2,2) are written
}
Volatile.Write(ref stop, true);
writer.Join();
Console.WriteLine($"observed a torn 24-byte struct: {torn}");

record struct Money(long Units, long Cents, long Scale);
class Holder { public Money Value; }
```

```console
$ dotnet run race-torn.cs
observed a torn 24-byte struct: True
```

The first draft of this example used a 16-byte struct (two `long`s) and never observed a torn value on this x64 machine: the JIT copied it with one 16-byte SSE instruction, which happens to be atomic on current CPUs. Nothing guarantees that (a different JIT decision, an ARM64 CPU or a bigger struct changes it), which is exactly why such bugs survive testing. With three `long`s the tear shows up immediately.

Protect multi-field values with a lock, or store them in an immutable class and swap the reference (reference writes are atomic).

### A deadlock checklist

| Deadlock | Cause | Fix |
|---|---|---|
| Sync over async on a UI or classic ASP.NET context | `.Result`/`.Wait()` while the continuation needs the blocked thread | `await` all the way; `ConfigureAwait(false)` in libraries ([section 5](#5-synchronizationcontext-configureawait-and-sync-over-async-deadlocks)) |
| Lock ordering | two locks taken in different orders | global lock order; fewer, coarser locks; no calls to unknown code under a lock |
| Non-re-entrant async lock | `SemaphoreSlim` taken twice in one flow | split public (locking) and private (already locked) methods |
| Inline continuation | `TaskCompletionSource.SetResult` under a lock runs a continuation that takes the lock | `RunContinuationsAsynchronously`; complete tasks outside locks |
| Thread-pool starvation (a "soft" deadlock) | every pool thread blocked waiting for work queued behind them | do not block; `LongRunning` for blocking loops |
| Bounded channel with a single thread doing both sides | `WriteAsync` waits for a reader that is the same code path | separate producer and consumer tasks |

---

## 28. Debugging and diagnostics

### In the debugger

Visual Studio and Rider show **Parallel Stacks** (all threads, merged by common frames) and **Parallel Tasks / Tasks** windows (all tasks with their state and the `await` chain); VS Code with C# Dev Kit shows threads and async call stacks. Break into a hung process and look for many threads with the same blocking frame (`Task.Wait`, `Monitor.Enter`, `SemaphoreSlim.Wait`).

### Reading runtime metrics from inside the process

The runtime publishes metrics on the `System.Runtime` meter (.NET 9+), including `dotnet.thread_pool.thread.count`, `dotnet.thread_pool.queue.length`, `dotnet.thread_pool.work_item.count` and `dotnet.monitor.lock_contentions`. Tools like `dotnet-counters` and OpenTelemetry read them; you can also listen in process with `MeterListener`, which is handy in an integration test that asserts "no starvation". This example starves the pool on purpose and prints what the meters report:

```csharp
// file: threadpool-metrics.cs
using System.Diagnostics.Metrics;

var values = new Dictionary<string, long>();
using var listener = new MeterListener();
listener.InstrumentPublished = (instrument, l) =>
{
    if (instrument.Meter.Name == "System.Runtime" && instrument.Name.StartsWith("dotnet.thread_pool"))
        l.EnableMeasurementEvents(instrument);
};
listener.SetMeasurementEventCallback<long>((instrument, value, _, _) => values[instrument.Name] = value);
listener.SetMeasurementEventCallback<int>((instrument, value, _, _) => values[instrument.Name] = value);
listener.Start();

// Starve the pool: 48 work items that block, on a 12-core machine.
using var release = new ManualResetEventSlim();
for (int i = 0; i < 48; i++) ThreadPool.QueueUserWorkItem(_ => release.Wait());
Thread.Sleep(1500);

listener.RecordObservableInstruments();          // observable instruments are read on demand
foreach (var (name, value) in values.OrderBy(kv => kv.Key))
    Console.WriteLine($"{name,-36} {value}");
Console.WriteLine($"queue is backing up: {values["dotnet.thread_pool.queue.length"] > 0}");
release.Set();
```

```console
$ dotnet run threadpool-metrics.cs
dotnet.thread_pool.queue.length      <any>
dotnet.thread_pool.thread.count      <any>
dotnet.thread_pool.work_item.count   <any>
queue is backing up: True
```

A growing `queue.length` while the CPU is idle and `thread.count` creeps up by about one per half second is the signature of thread-pool starvation.

### dotnet-counters, dotnet-stack and dotnet-dump

The diagnostic tools are .NET tools installed per user or in a local tool manifest ([guide 04](04-tooling-build-and-deploy.md) covers installation and `dotnet-trace`). The commands for concurrency problems:

| Symptom | Command |
|---|---|
| Is the pool starving? Lock contention? | `dotnet-counters monitor -p <pid> --counters System.Runtime` and watch the `dotnet.thread_pool.*` and `dotnet.monitor.lock_contentions` values |
| What is every thread doing right now? | `dotnet-stack report -p <pid>` |
| Full post-mortem: threads, async state machines, objects | `dotnet-dump collect -p <pid>`, then `dotnet-dump analyze <file>` with `parallelstacks` (`pstacks`), `threadpool`, `dumpasync`, `syncblk` |

> Note: on the test machine, `dotnet-counters` 10.0.750501 attached to the .NET 11.0.0 process but recorded no samples (empty CSV/JSON output from `collect`), so its output is not shown. The metric values above come from the same `System.Runtime` meter read in process. `dotnet-stack` and `dotnet-dump` worked and are shown below.

The following session runs an app that simulates a web server doing sync-over-async, takes a dump, and asks `dotnet-dump` about the thread pool and the merged stacks. The tools are installed in a local tool manifest:

```csharp
// file: diag/starve.cs
// Simulates a server whose request handlers block on async code (sync over async).
File.WriteAllText("app.pid", Environment.ProcessId.ToString());
for (int i = 0; i < 200; i++)
    _ = Task.Run(() => HandleRequest());
await Task.Delay(Timeout.Infinite);

static void HandleRequest() => LoadOrderAsync().Wait();     // blocks a pool thread for 60 s
static async Task LoadOrderAsync() => await Task.Delay(60_000);
```

```console
$ cd diag
$ dotnet new tool-manifest > /dev/null && dotnet tool install dotnet-dump --version 10.0.750501 > /dev/null && dotnet tool install dotnet-stack --version 10.0.750501 > /dev/null && echo tools installed
tools installed
$ dotnet build starve.cs -v q -nologo > /dev/null && (dotnet run --no-build starve.cs > /dev/null 2>&1 &) ; sleep 4; dotnet dump collect -p $(cat app.pid) -o starve.dmp > /dev/null && echo dump written
dump written
$ dotnet stack report -p $(cat app.pid) | grep -c "HandleRequest" | awk '{ print ($1 > 12 ? "more than 12 threads are inside HandleRequest" : "few threads") }'
more than 12 threads are inside HandleRequest
$ dotnet dump analyze starve.dmp -c "threadpool" -c "exit" | grep -E "Worker|CPU"
CPU utilization:  <any>
Workers Total:    <any>
Workers Running:  <any>
Workers Idle:     0
Worker Min Limit: 12
Worker Max Limit: 32767
$ dotnet dump analyze starve.dmp -c "parallelstacks" -c "exit" | grep -E "Task.Wait\(\)|HandleRequest|WorkerThreadStart"
<any> System.Threading.Tasks.Task.Wait()
<any> Program.<<Main>$>g__HandleRequest|0_0()
<any> System.Threading.PortableThreadPool+WorkerThread.WorkerThreadStart()
$ kill $(cat app.pid); rm starve.dmp
```

How to read it: every worker thread is *running* (none idle) but the CPU is near 0 %, and `parallelstacks` shows dozens of pool threads with the same frames `HandleRequest` → `Task.Wait()`. That is sync-over-async starvation, and the stack names the guilty method. `dumpasync` lists the pending async state machines (on .NET 11 it prints a warning that runtime-async methods may be missing from its output).

### Other tools

- `dotnet-trace collect -p <pid>` records CPU samples and runtime events (contention, thread-pool adjustments, GC) into a `.nettrace` file for PerfView, Visual Studio or `speedscope`.
- `DOTNET_ThreadPool_ForceMinWorkerThreads`, `System.Threading.ThreadPool.MinThreads` in `runtimeconfig.json`: emergency knobs when you cannot fix blocking code right away.
- Analyzers catch many bugs at compile time: CS4014 (call not awaited), CA2007 (consider `ConfigureAwait`), CA2008 (`StartNew` without scheduler), CA1849 (call async method in async context), CA2012 (use `ValueTask` correctly), VSTHRD rules from the `Microsoft.VisualStudio.Threading.Analyzers` package (async void, sync-over-async, missing `Async` suffix).

---

## 29. A larger example: an order-processing pipeline

This example puts the pieces together in the **orders service** used across the series. It receives a stream of `CreateOrderRequest`s, and:

1. validates each request (CPU, cheap);
2. prices the items by calling a "pricing API" with at most 3 concurrent calls (`SemaphoreSlim` throttling) and a per-call timeout (linked cancellation);
3. saves the order through `IOrderRepository` (a thread-safe in-memory implementation);
4. publishes an `OrderPlaced` event on a bounded channel, consumed by a notifier;
5. supports cancellation of the whole run and isolates per-order failures.

This one is a normal project rather than a file-based app, because it has several source files:

```xml
<!-- file: orders-pipeline/OrdersPipeline.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
</Project>
```

```csharp
// file: orders-pipeline/Orders.cs
using System.Collections.Concurrent;

namespace Orders;

public enum OrderStatus { New, Paid, Shipped, Cancelled }
public record OrderItemRequest(string Sku, int Quantity);
public record CreateOrderRequest(int CustomerId, List<OrderItemRequest> Items);
public record OrderItem(string Sku, int Quantity, decimal UnitPrice);
public record OrderPlaced(int OrderId, int CustomerId, decimal Total);

public sealed record Order(int Id, int CustomerId, IReadOnlyList<OrderItem> Items, OrderStatus Status)
{
    public decimal Total => Items.Sum(i => i.Quantity * i.UnitPrice);
}

public interface IOrderRepository
{
    Task<Order> AddAsync(int customerId, IReadOnlyList<OrderItem> items, CancellationToken ct);
    int Count { get; }
}

public sealed class InMemoryOrderRepository : IOrderRepository
{
    private readonly ConcurrentDictionary<int, Order> _orders = new();
    private int _nextId = 1000;

    public async Task<Order> AddAsync(int customerId, IReadOnlyList<OrderItem> items, CancellationToken ct)
    {
        await Task.Delay(5, ct);                                  // simulated database latency
        var order = new Order(Interlocked.Increment(ref _nextId), customerId, items, OrderStatus.New);
        _orders[order.Id] = order;
        return order;
    }

    public int Count => _orders.Count;
}

public interface IPricingClient
{
    Task<decimal> GetPriceAsync(string sku, CancellationToken ct);
}

// A fake remote API: slow for one SKU, failing for another, and it records its peak concurrency.
public sealed class FakePricingClient : IPricingClient
{
    private int _active, _peak;
    public int PeakConcurrency => _peak;

    public async Task<decimal> GetPriceAsync(string sku, CancellationToken ct)
    {
        int now = Interlocked.Increment(ref _active);
        lock (this) _peak = Math.Max(_peak, now);
        try
        {
            await Task.Delay(sku == "SLOW-1" ? 2_000 : 20, ct);
            if (sku == "BAD-1") throw new HttpRequestException("pricing API returned 500");
            return sku.Length * 1.25m;
        }
        finally { Interlocked.Decrement(ref _active); }
    }
}
```

```csharp
// file: orders-pipeline/OrderService.cs
using System.Threading.Channels;

namespace Orders;

public sealed class OrderService(IOrderRepository repository, IPricingClient pricing, ChannelWriter<OrderPlaced> events)
{
    private readonly SemaphoreSlim _pricingThrottle = new(3);             // partner allows 3 concurrent calls
    private static readonly TimeSpan PricingTimeout = TimeSpan.FromMilliseconds(300);

    public async Task<Order> PlaceAsync(CreateOrderRequest request, CancellationToken ct)
    {
        Validate(request);                                                 // cheap checks before any I/O

        var priced = await Task.WhenAll(request.Items.Select(item => PriceItemAsync(item, ct)));
        var order = await repository.AddAsync(request.CustomerId, priced, ct);
        await events.WriteAsync(new OrderPlaced(order.Id, order.CustomerId, order.Total), ct);  // backpressure
        return order;
    }

    private static void Validate(CreateOrderRequest request)
    {
        if (request.Items.Count == 0) throw new ArgumentException("an order needs at least one item");
        if (request.Items.Any(i => i.Quantity <= 0)) throw new ArgumentException("quantities must be positive");
    }

    private async Task<OrderItem> PriceItemAsync(OrderItemRequest item, CancellationToken ct)
    {
        await _pricingThrottle.WaitAsync(ct);
        try
        {
            using var timeout = CancellationTokenSource.CreateLinkedTokenSource(ct);
            timeout.CancelAfter(PricingTimeout);
            try
            {
                decimal price = await pricing.GetPriceAsync(item.Sku, timeout.Token);
                return new OrderItem(item.Sku, item.Quantity, price);
            }
            catch (OperationCanceledException) when (!ct.IsCancellationRequested)
            {
                throw new TimeoutException($"pricing {item.Sku} took longer than {PricingTimeout.TotalMilliseconds} ms");
            }
        }
        finally { _pricingThrottle.Release(); }
    }
}
```

```csharp
// file: orders-pipeline/Program.cs
using System.Collections.Concurrent;
using System.Threading.Channels;
using Orders;

var events = Channel.CreateBounded<OrderPlaced>(new BoundedChannelOptions(10) { SingleReader = true });
var repository = new InMemoryOrderRepository();
var pricing = new FakePricingClient();
var service = new OrderService(repository, pricing, events.Writer);

// Consumer: the notifier reads events until the channel is completed.
var notifications = new ConcurrentBag<string>();
var notifier = Task.Run(async () =>
{
    await foreach (var e in events.Reader.ReadAllAsync())
        notifications.Add($"customer {e.CustomerId}: order {e.OrderId} placed, total {e.Total:0.00}");
});

var requests = new List<CreateOrderRequest>
{
    new(1, [new("BOOK-1", 2), new("PEN-22", 10)]),
    new(2, [new("LAPTOP-7", 1)]),
    new(3, []),                                    // invalid: no items
    new(4, [new("BAD-1", 1)]),                     // pricing API fails
    new(5, [new("SLOW-1", 1)]),                    // pricing API too slow -> timeout
    new(6, [new("MUG-3", 4), new("CAP-1", 1), new("TEE-9", 3), new("SOCK-4", 6)]),
};

using var run = new CancellationTokenSource(TimeSpan.FromSeconds(10));   // cancel the whole batch if it hangs
var outcomes = new ConcurrentDictionary<int, string>();

await Parallel.ForEachAsync(requests, new ParallelOptions { MaxDegreeOfParallelism = 4, CancellationToken = run.Token },
    async (request, ct) =>
    {
        try
        {
            var order = await service.PlaceAsync(request, ct);
            outcomes[request.CustomerId] = $"placed ({order.Items.Count} items, {order.Total:0.00})";
        }
        catch (Exception ex) when (ex is not OperationCanceledException || !ct.IsCancellationRequested)
        {
            outcomes[request.CustomerId] = $"failed: {ex.GetType().Name}: {ex.Message}";   // isolate per-order failures
        }
    });

events.Writer.Complete();                          // no more events: the notifier drains and ends
await notifier;

foreach (var (customer, outcome) in outcomes.OrderBy(kv => kv.Key))
    Console.WriteLine($"customer {customer}: {outcome}");
Console.WriteLine($"orders saved: {repository.Count}, notifications sent: {notifications.Count}");
Console.WriteLine($"peak concurrent pricing calls: {pricing.PeakConcurrency} (limit 3)");
```

```console
$ cd orders-pipeline
$ dotnet run
customer 1: placed (2 items, 90.00)
customer 2: placed (1 items, 10.00)
customer 3: failed: ArgumentException: an order needs at least one item
customer 4: failed: HttpRequestException: pricing API returned 500
customer 5: failed: TimeoutException: pricing SLOW-1 took longer than 300 ms
customer 6: placed (4 items, 95.00)
orders saved: 3, notifications sent: 3
peak concurrent pricing calls: 3 (limit 3)
```

Design points worth copying:

- The **throttle lives in the service** that talks to the partner API, so every caller shares the same limit no matter how many requests run in parallel.
- **Two levels of cancellation**: the caller's token (whole run, or the HTTP request in a web app) and a per-call timeout, combined with a linked source; the exception filter turns *our* timeout into a meaningful `TimeoutException` and lets the caller's cancellation flow up.
- **Per-item error isolation**: one bad order does not stop the batch, and the `when` filter still lets a real cancellation stop everything.
- **Completion propagation**: the producer side completes the channel after all work is done, so the consumer loop ends naturally.
- Output is sorted by customer before printing because completion order is not deterministic.

---

## 30. Java comparison

| Concept | .NET | Java (21–25) |
|---|---|---|
| Future value | `Task<T>` (hot: already running when you get it) | `CompletableFuture<T>`, `Future<T>` |
| Compose | `await`, `Task.WhenAll`, `WhenAny`, `WhenEach` | `thenCompose`, `thenCombine`, `allOf`, `anyOf`; or plain blocking code on virtual threads |
| Non-blocking waits | `async`/`await`: the compiler (or, in .NET 11, the runtime) suspends the **method** | **virtual threads**: the JVM suspends a cheap **thread**; blocking APIs become non-blocking under the hood |
| Pool | one shared `ThreadPool` (work stealing, hill climbing) | `ForkJoinPool.commonPool()`, `ExecutorService`s you create |
| Cancellation | `CancellationToken` passed explicitly, cooperative | `Thread.interrupt()`, `Future.cancel(true)`; structured concurrency (`StructuredTaskScope`, preview) cancels subtasks |
| Ambient state | `AsyncLocal<T>` | `ThreadLocal`, `ScopedValue` (final in Java 25) |
| Streams of async values | `IAsyncEnumerable<T>`, `await foreach` | Reactive Streams / `Flow` (Reactor, RxJava), or blocking iteration on a virtual thread |
| Producer/consumer queue | `Channel<T>` | `BlockingQueue` (blocking is cheap on virtual threads) |
| Data parallelism | `Parallel.For`, PLINQ | parallel streams (`.parallel()`) |
| Locks | `lock`/`Lock`, `Monitor`, `SemaphoreSlim` | `synchronized`, `ReentrantLock`, `Semaphore` |
| Atomics | `Interlocked`, `Volatile` | `AtomicInteger`, `VarHandle`, `volatile` |
| Concurrent map | `ConcurrentDictionary` (`GetOrAdd` factory may run twice) | `ConcurrentHashMap` (`computeIfAbsent` runs once, under a bin lock) |
| Timers | `PeriodicTimer`, `TimeProvider` | `ScheduledExecutorService` |
| Rate limiting | `System.Threading.RateLimiting` | libraries (Resilience4j, Bucket4j, Guava `RateLimiter`) |

The big difference is **async/await versus virtual threads**:

- In .NET, asynchrony is visible in signatures: a method that can wait returns `Task`. This "colors" the call chain (async all the way), but it also makes waiting points explicit and lets one thread serve thousands of operations with very little memory per operation (a state machine is tens to hundreds of bytes).
- In Java with virtual threads, any blocking call on a virtual thread releases the carrier thread automatically. Code stays synchronous-looking and no signature changes are needed, at the cost of a per-virtual-thread stack (grows as needed) and some pitfalls (pinning inside `synchronized` blocks before Java 24, native calls).
- `CompletableFuture` chains are closer to .NET's `ContinueWith`, which modern C# code rarely uses because `await` is clearer.
- A `ConcurrentHashMap.computeIfAbsent` that runs the mapping function at most once is a real behavioral difference from `ConcurrentDictionary.GetOrAdd` ([section 19](#19-concurrent-collections)). Java developers porting caching code should use `Lazy<T>` values.
- Java's memory model (JSR-133) and .NET's are similar in practice on x64 and ARM64: `volatile` gives acquire/release, locks and atomics give full ordering.

The [Java concurrency guide](../java/02-concurrency-and-jvm.md) covers the Java side in detail.

---

## 31. Legacy you will still see

| Legacy | What it is | Modern replacement |
|---|---|---|
| `BeginXxx`/`EndXxx` + `IAsyncResult` (APM) | the .NET 1.0 async pattern | `XxxAsync` methods; wrap with `Task.Factory.FromAsync` if needed |
| `XxxAsync` + `XxxCompleted` event (EAP), `BackgroundWorker` | event-based async from .NET 2.0 | `async`/`await`, `IProgress<T>` |
| `Thread.Abort`, `Thread.Suspend` | forced termination | throws `PlatformNotSupportedException` on .NET Core+; use `CancellationToken` |
| `ContinueWith` chains | callbacks on tasks | `await`; `ContinueWith` has subtle scheduler defaults (`TaskScheduler.Current`) |
| `Task.Factory.StartNew(async ...)` | starting async work | `Task.Run` (unwraps), or just call the async method |
| `.Result` / `.Wait()` in application code | blocking on async | `await` |
| `lock (this)`, `lock (typeof(X))`, `[MethodImpl(MethodImplOptions.Synchronized)]` | locking on public objects | a private `Lock` field |
| `Semaphore`, `ManualResetEvent`, `AutoResetEvent` (kernel objects) | heavy wait handles | `SemaphoreSlim`, `ManualResetEventSlim`, `TaskCompletionSource`, channels |
| `BlockingCollection<T>` | blocking producer/consumer | `Channel<T>` |
| `System.Timers.Timer`, `Timer` callbacks with `async void` | periodic work | `PeriodicTimer` in a `BackgroundService` |
| `System.Linq.Async` package (`ToAsyncEnumerable`, async LINQ) | async LINQ before .NET 10 | built-in `System.Linq.AsyncEnumerable` (.NET 10+) |
| `SynchronizationContext` tricks such as `AsyncContext.Run` (Nito.AsyncEx) | running async code in sync entry points | `async Task Main` (C# 7.1+), top-level `await` |
| `ThreadPool.SetMinThreads(…)` in `Main` "to fix performance" | hiding starvation | remove the blocking calls |

---

## 32. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| `.Result` / `.Wait()` on an incomplete task | deadlock on UI/legacy contexts; thread-pool starvation and slow requests on servers | `await`; async all the way |
| `async void` method or lambda | exceptions crash the process; caller cannot wait for completion | return `Task`; `async void` only for event handlers, with `try`/`catch` inside |
| Async lambda passed to `Action` (`List.ForEach`, `Parallel.ForEach`, `Timer`) | loop "finishes" before the work; crashes on errors | `Parallel.ForEachAsync`, `Task.WhenAll`, `PeriodicTimer` |
| Awaiting independent calls one by one | total time = sum of latencies | start all, then `await Task.WhenAll` |
| Unbounded `Task.WhenAll` over 10,000 items | partner API overload, socket exhaustion, 429s | `Parallel.ForEachAsync` with `MaxDegreeOfParallelism`, `SemaphoreSlim`, rate limiter |
| Not passing the `CancellationToken` down | work continues after the client disconnected or shutdown began | accept `ct` and pass it to every async call |
| Catching `TaskCanceledException` only | some cancellations slip through | catch `OperationCanceledException` |
| Treating `WaitAsync(timeout)` as cancellation | operation keeps running in the background | pass a token with `CancelAfter` to the operation |
| `ValueTask` awaited twice or stored | random wrong results, `InvalidOperationException` | await once, or `.AsTask()` |
| `Task.Run` around async I/O or in ASP.NET Core handlers | extra thread hops, no benefit | call the async API directly |
| `TaskCompletionSource` without `RunContinuationsAsynchronously` | `SetResult` caller hijacked; deadlocks under locks | always pass the option |
| `await` inside `lock` | compiler error CS1996 | `SemaphoreSlim(1,1)` with `WaitAsync`/`Release` in `finally` |
| `SemaphoreSlim` taken twice in one flow | hang | split locked/unlocked methods |
| `ConcurrentDictionary.GetOrAdd` with an expensive factory | factory runs more than once | store `Lazy<T>` |
| Check-then-act on shared state | double booking, negative stock | one atomic operation (lock, `Interlocked`, `TryUpdate`, DB constraint) |
| Non-volatile flag read in a loop | loop never ends in Release builds | `CancellationToken`, `volatile`, `Volatile.Read` |
| `Progress<T>` in a console/server app | reports out of order, on pool threads | expect it, or use a synchronous `IProgress<T>` |
| Forgetting `[EnumeratorCancellation]` | `WithCancellation(token)` ignored | add the attribute (CS8425 warns) |
| `System.Threading.Timer` callback slower than the period | overlapping executions | `PeriodicTimer`, or a non-reentrant guard |
| Unobserved fire-and-forget tasks | silent failures | track tasks and log failures; background queue + `BackgroundService` |
| Exception escaping `BackgroundService.ExecuteAsync` | the whole host stops | catch per item inside the loop |
| `AsyncLocal` set inside an awaited method | caller does not see the change | return the value; set it before awaiting |
| PLINQ / `Parallel` for tiny work items | slower than sequential | measure; batch work; use SIMD for arithmetic |
| Mutating a `List<T>`/`Dictionary` from several threads | corrupted state, `InvalidOperationException`, lost items | lock, concurrent collection, or immutable snapshot |

---

## 33. Cheat sheet

```csharp
// Run things concurrently and wait for all
var (a, b) = (GetAAsync(ct), GetBAsync(ct));
await Task.WhenAll(a, b);
Use(await a, await b);

// Process as they complete (.NET 9+)
await foreach (var t in Task.WhenEach(tasks)) Handle(await t);

// Timeout that really stops the work
using var cts = CancellationTokenSource.CreateLinkedTokenSource(ct);
cts.CancelAfter(TimeSpan.FromSeconds(5));
await DoAsync(cts.Token);

// Only stop waiting
var result = await task.WaitAsync(TimeSpan.FromSeconds(5), ct);

// Throttled async work over many items
await Parallel.ForEachAsync(items, new ParallelOptions { MaxDegreeOfParallelism = 8, CancellationToken = ct },
    async (item, token) => await ProcessAsync(item, token));

// Async lock / throttle
await _sem.WaitAsync(ct);
try { /* ... */ } finally { _sem.Release(); }

// Sync lock (.NET 9+)
private readonly Lock _gate = new();
lock (_gate) { /* short, no await */ }

// Atomic counter and CAS
Interlocked.Increment(ref _count);
Interlocked.CompareExchange(ref _field, newValue, expected);

// Bounded channel pipeline
var ch = Channel.CreateBounded<T>(new BoundedChannelOptions(100) { FullMode = BoundedChannelFullMode.Wait });
await ch.Writer.WriteAsync(item, ct);   ch.Writer.Complete();
await foreach (var x in ch.Reader.ReadAllAsync(ct)) { }

// Async stream with cancellation
async IAsyncEnumerable<T> ReadAsync([EnumeratorCancellation] CancellationToken ct = default) { yield return ...; }

// Periodic work
using var timer = new PeriodicTimer(TimeSpan.FromSeconds(30), timeProvider);
while (await timer.WaitForNextTickAsync(ct)) await TickAsync(ct);

// Callback -> Task
var tcs = new TaskCompletionSource<T>(TaskCreationOptions.RunContinuationsAsynchronously);

// Safe lazy cache entries
var cache = new ConcurrentDictionary<string, Lazy<Task<T>>>();
var value = await cache.GetOrAdd(key, k => new Lazy<Task<T>>(() => LoadAsync(k))).Value;

// CPU-bound in parallel
Parallel.For(0, n, i => Work(i));
var sum = data.AsParallel().Where(Pred).Sum(Map);
```

| Need | Use |
|---|---|
| wait for I/O | `await` an `XxxAsync` API |
| keep a UI responsive during CPU work | `await Task.Run(...)` |
| N independent async calls | `Task.WhenAll` |
| first result wins | `Task.WhenAny` + cancel the rest |
| many items, limited concurrency | `Parallel.ForEachAsync` / `SemaphoreSlim` |
| CPU work over a big collection | `Parallel.For/ForEach`, PLINQ |
| producer/consumer | `Channel<T>` |
| async mutual exclusion | `SemaphoreSlim(1, 1)` |
| sync mutual exclusion | `lock` on a `Lock` |
| counters, flags | `Interlocked`, `volatile` / `CancellationToken` |
| shared read-mostly data | immutable or frozen snapshot + atomic swap |
| periodic background work | `PeriodicTimer` in a `BackgroundService` |
| quotas | `System.Threading.RateLimiting` |
| ambient per-request data | `AsyncLocal<T>` |

---

## 34. Official references

- Asynchronous programming with async and await: <https://learn.microsoft.com/dotnet/csharp/asynchronous-programming/>
- Task-based asynchronous pattern (TAP): <https://learn.microsoft.com/dotnet/standard/asynchronous-programming-patterns/task-based-asynchronous-pattern-tap>
- What's new in .NET 11 runtime (runtime async): <https://learn.microsoft.com/dotnet/core/whats-new/dotnet-11/runtime>
- ConfigureAwait FAQ (Stephen Toub): <https://devblogs.microsoft.com/dotnet/configureawait-faq/>
- How async/await really works in C#: <https://devblogs.microsoft.com/dotnet/how-async-await-really-works/>
- Cancellation in managed threads: <https://learn.microsoft.com/dotnet/standard/threading/cancellation-in-managed-threads>
- Iterating with async enumerables: <https://learn.microsoft.com/dotnet/csharp/asynchronous-programming/generate-consume-asynchronous-stream>
- System.Threading.Channels: <https://learn.microsoft.com/dotnet/core/extensions/channels>
- Parallel programming in .NET (TPL, PLINQ, Dataflow): <https://learn.microsoft.com/dotnet/standard/parallel-programming/>
- Overview of synchronization primitives: <https://learn.microsoft.com/dotnet/standard/threading/overview-of-synchronization-primitives>
- `System.Threading.Lock`: <https://learn.microsoft.com/dotnet/api/system.threading.lock>
- Managed threading best practices: <https://learn.microsoft.com/dotnet/standard/threading/managed-threading-best-practices>
- .NET memory model specification: <https://github.com/dotnet/runtime/blob/main/docs/design/specs/Memory-model.md>
- Thread-safe collections: <https://learn.microsoft.com/dotnet/standard/collections/thread-safe/>
- `TimeProvider` and `FakeTimeProvider`: <https://learn.microsoft.com/dotnet/standard/datetime/timeprovider-overview>
- Rate limiting (`System.Threading.RateLimiting`): <https://devblogs.microsoft.com/dotnet/announcing-rate-limiting-for-dotnet/>
- Built-in metrics (`System.Runtime` meter): <https://learn.microsoft.com/dotnet/core/diagnostics/built-in-metrics-runtime>
- Debug thread-pool starvation: <https://learn.microsoft.com/dotnet/core/diagnostics/debug-threadpool-starvation>
- dotnet-dump: <https://learn.microsoft.com/dotnet/core/diagnostics/dotnet-dump>
- Background tasks with hosted services: <https://learn.microsoft.com/aspnet/core/fundamentals/host/hosted-services>
