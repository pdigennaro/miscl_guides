# Kotlin Coroutines

The asynchronous foundation under everything else in this folder: suspending functions, builders, `CoroutineContext` and dispatchers, structured concurrency, cancellation, exception handling, shared state, channels, Android integration, bridging callback and blocking APIs, practical patterns, testing and debugging.
Read it before [ViewModel and UI state](05-viewmodel-ui-state.md) and [Kotlin Flow](06-kotlin-flow.md) if coroutines are new to you, and come back to it whenever a coroutine doesn't cancel, crashes the app, or behaves differently in tests. Flow itself is covered in 06; Compose effects (`LaunchedEffect`, `rememberCoroutineScope`) in [Compose side effects](04-compose-side-effects.md).

## Table of Contents

1. [Mental model: suspending, not blocking](#1-mental-model-suspending-not-blocking)
2. [Setup and suspend functions](#2-setup-and-suspend-functions)
3. [Coroutine builders](#3-coroutine-builders)
4. [Jobs and the coroutine lifecycle](#4-jobs-and-the-coroutine-lifecycle)
5. [CoroutineContext](#5-coroutinecontext)
6. [Dispatchers](#6-dispatchers)
7. [Structured concurrency and scopes](#7-structured-concurrency-and-scopes)
8. [Cancellation](#8-cancellation)
9. [Exception handling](#9-exception-handling)
10. [Shared mutable state](#10-shared-mutable-state)
11. [Channels and select](#11-channels-and-select)
12. [Where Flow fits](#12-where-flow-fits)
13. [Coroutines on Android](#13-coroutines-on-android)
14. [Bridging callbacks, futures and blocking code](#14-bridging-callbacks-futures-and-blocking-code)
15. [Practical patterns](#15-practical-patterns)
16. [Testing coroutines](#16-testing-coroutines)
17. [Debugging](#17-debugging)
18. [Legacy you will still see](#18-legacy-you-will-still-see)
19. [Common pitfalls](#19-common-pitfalls)
20. [Cheat sheet](#20-cheat-sheet)
21. [Official references](#21-official-references)

---

## 1. Mental model: suspending, not blocking

A **coroutine** is a computation that can **pause (suspend) without holding a thread** and resume later, possibly on another thread. It is not a thread: coroutines *run on* threads, which are provided by a **dispatcher**. While a coroutine waits (for a network response, a timer, a database query), its thread is free to run other coroutines or, on the main thread, to draw frames.

```kotlin
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch
import kotlinx.coroutines.runBlocking

fun main() = runBlocking {          // plain-Kotlin entry point; on Android you use viewModelScope etc.
    launch {
        delay(1_000)                // suspends this coroutine; the thread keeps working
        println("World")
    }
    println("Hello")                // printed first
}
// Hello
// World
```

### Blocking vs suspending

| | Blocking call (`Thread.sleep`, `InputStream.read`, `future.get()`) | Suspending call (`delay`, `withContext`, Retrofit/Room `suspend` funs) |
|---|---|---|
| What the thread does while waiting | Sits idle, unusable | Returns to the dispatcher and runs other work |
| On the main thread | Freezes the UI; long enough and you get an ANR | Fine: the UI keeps drawing |
| Cancellable | Only through interruption, if the code checks for it | Yes, cooperatively (section 8) |
| Where it may be called | Anywhere | Only from a coroutine or another `suspend` function |

`suspend` doesn't make a function asynchronous or move it off the main thread by itself. It only means "this function *may* suspend". A `suspend fun` that calls `Thread.sleep` or parses a 20 MB JSON still blocks whatever thread it runs on. Moving work to another thread is the dispatcher's job ([section 6](#6-dispatchers)).

### Continuations and the state machine (briefly)

The compiler rewrites every `suspend` function in **continuation-passing style**: it gets a hidden extra parameter, a `Continuation<T>` (essentially a callback holding "what to do next"), and its body becomes a **state machine** with one state per suspension point. Local variables that live across a suspension are stored in the continuation object on the heap, not on the thread's stack.

```kotlin
suspend fun loadProfile(id: Long): Profile {
    val user = api.getUser(id)          // suspension point 1 -> state 0 ends here
    val stats = api.getStats(id)        // suspension point 2 -> state 1 ends here
    return Profile(user, stats)         // state 2
}
// Roughly compiled to: fun loadProfile(id: Long, cont: Continuation<Profile>): Any?
// It returns either the result or the marker COROUTINE_SUSPENDED; when the awaited
// work finishes, someone calls cont.resumeWith(result) and the state machine continues.
```

Consequences worth knowing:

- Suspending is cheap: a coroutine is a small heap object, not an OS thread with its own stack.
- Code reads sequentially, but between two lines of a `suspend` function **other code may run**, and the second line may run on a different thread if the dispatcher has several threads.
- You rarely touch `Continuation` directly; you do when wrapping callback APIs with `suspendCancellableCoroutine` ([section 14](#14-bridging-callbacks-futures-and-blocking-code)).

### Coroutines vs threads

| Aspect | Threads | Coroutines |
|---|---|---|
| What they are | OS-level execution units, scheduled by the OS | Suspendable computations scheduled by a dispatcher **on top of** threads |
| Cost | Each thread reserves a stack (typically hundreds of KB to ~1 MB of address space) plus kernel bookkeeping; thousands of threads strain the system | A small heap object per coroutine; hundreds of thousands are feasible in a test, thousands in an app are routine |
| Waiting | Blocks the thread (`sleep`, blocking I/O) | Suspends; the thread is released |
| Scheduling | Preemptive: the OS can switch at any instruction | Cooperative between suspension points; the underlying threads are still preempted by the OS |
| Lifecycle | Manual: track, join and stop each thread yourself | Structured: children are tied to a parent scope ([section 7](#7-structured-concurrency-and-scopes)) |
| Cancellation | `interrupt()`, which only works if the code checks for it | Cooperative and built in: `cancel()`, `CancellationException`, cancellable suspend functions |
| Errors | An uncaught exception kills that thread only; easy to lose | Propagate up the job hierarchy; supervision available |
| Composition | Callbacks, futures, latches | `suspend` functions, `async`/`await`, `Flow` |
| CPU-bound speed | Same | Same: coroutines don't make computation faster, they make *waiting* cheaper |

Two corrections to common claims:

- "Coroutines are faster than threads": for CPU-bound work they run on the same threads and are exactly as fast. The gains are cheaper waiting, cheaper context switches between coroutines on one thread, and simpler code.
- "Coroutines are single-threaded" / "coroutines are always parallel": both wrong. Concurrency (interleaving) is always possible; parallelism (simultaneous execution) happens only when the dispatcher has more than one thread (`Default`, `IO`).

JVM virtual threads (Project Loom) also make blocking cheap on the server JVM, but they are not available on Android, and they don't provide structured concurrency or cancellation the way `kotlinx.coroutines` does.

### When plain threads (or executors) are still fine

- A library requires them: it takes an `Executor`, calls you on its own thread, or uses `ThreadLocal`-heavy APIs. Bridge with `asCoroutineDispatcher()` or `runInterruptible` ([section 14](#14-bridging-callbacks-futures-and-blocking-code)).
- Callbacks that are already on a background thread and must return a value synchronously (OkHttp `Authenticator`/`Interceptor`): blocking there is expected ([Networking](10-networking-retrofit.md)).
- Low-level code that needs a dedicated thread with strict affinity (an audio loop, a native library bound to one thread). Even then you can wrap that thread in a dispatcher.

Everything else in an Android app (UI events, network, database, file I/O, timers, parallel work) is simpler and safer with coroutines.

## 2. Setup and suspend functions

```kotlin
// app/build.gradle.kts (aliases from 01-project-setup.md)
dependencies {
    implementation(libs.kotlinx.coroutines.android)     // brings kotlinx-coroutines-core + Dispatchers.Main for Android
    testImplementation(libs.kotlinx.coroutines.test)    // runTest, TestDispatchers
    testImplementation(libs.turbine)                    // Flow assertions (06)
}
```

`androidx.lifecycle` (`viewModelScope`, `lifecycleScope`, `repeatOnLifecycle`) and Room/Retrofit/WorkManager already depend on coroutines; you only add the artifacts above explicitly so the version is under your control. For plain JVM modules use `kotlinx-coroutines-core`.

### Rules of suspend functions

- A `suspend` function can be called only from another `suspend` function or from inside a coroutine (a builder lambda such as `launch { }`). Calling one from a regular function is a compile error: "Suspend function should be called only from a coroutine or another suspend function".
- A `suspend` function **does not start** a new coroutine. It runs in the caller's coroutine, sequentially, unless it explicitly uses a builder inside (`coroutineScope { async { } }`).
- `suspend fun main()` is valid in plain Kotlin and handy for samples. Android code never has a `main`; coroutines start from a scope (`viewModelScope.launch`).
- Lambdas passed to inline functions (`forEach`, `map`, `let`) can call suspend functions; lambdas stored for later (`Runnable`, listener callbacks) cannot.

### Naming and return types

| Shape | Use for |
|---|---|
| `suspend fun load(): T` | One-shot operation that returns a value (a request, a DB read, a write) |
| `fun observe(): Flow<T>` | Values over time. **Not** `suspend fun observe(): Flow<T>`: creating a flow doesn't suspend, collecting it does |
| `fun refresh()` launching in an owned scope | Only in a class that owns a scope (a ViewModel); fire-and-forget from the caller's point of view |
| `fun CoroutineScope.startX(): Job` | A function that launches work in a scope the caller owns (the extension receiver makes that explicit) |

### The main-safety convention

A function is **main-safe** if it's safe to call from the main thread. On Android every `suspend` function you expose should be main-safe: the function that does the blocking work is responsible for moving it to the right dispatcher, not every caller.

```kotlin
class NotesFileExporter @Inject constructor(
    @IoDispatcher private val io: CoroutineDispatcher,       // injected, see section 6
) {
    // Main-safe: callers (ViewModels) just call it; the blocking write happens on IO.
    suspend fun export(notes: List<Note>, file: File) = withContext(io) {
        file.bufferedWriter().use { writer ->
            notes.forEach { writer.appendLine(it.title) }
        }
    }
}
```

Room `suspend`/`Flow` DAO methods and Retrofit `suspend` functions are already main-safe ([Room](09-room.md), [Networking](10-networking-retrofit.md)); don't wrap them in `withContext(Dispatchers.IO)`.

## 3. Coroutine builders

Builders start coroutines (or scoped blocks). The ones you use daily:

| Builder | Kind | Returns | Waits for children? | Typical use |
|---|---|---|---|---|
| `scope.launch { }` | Extension on `CoroutineScope` | `Job` | n/a (non-suspending) | Fire-and-forget work owned by a scope |
| `scope.async { }` | Extension on `CoroutineScope` | `Deferred<T>` | n/a | Concurrent work whose result you `await()` |
| `coroutineScope { }` | `suspend` function | Block result | Yes | Parallel decomposition inside a suspend function |
| `supervisorScope { }` | `suspend` function | Block result | Yes | Like `coroutineScope`, but a failing child doesn't cancel siblings |
| `withContext(ctx) { }` | `suspend` function | Block result | Yes | Switch dispatcher (or other context) for a block |
| `runBlocking { }` | Regular function | Block result | Yes | Blocks the current thread: `main()` of samples, rare bridges. **Never on the Android main thread** |

### launch

```kotlin
fun refresh() {
    viewModelScope.launch {                 // starts a child of viewModelScope and returns immediately
        _uiState.update { it.copy(isRefreshing = true) }
        try {
            repository.refresh()            // suspends; the main thread stays free
        } finally {
            _uiState.update { it.copy(isRefreshing = false) }
        }
    }
}
```

`launch` returns a `Job` you can `cancel()` or `join()`. Exceptions thrown inside are **uncaught** from the coroutine's point of view and propagate to the parent ([section 9](#9-exception-handling)).

### async, await and awaitAll

```kotlin
suspend fun loadDashboard(userId: Long): Dashboard = coroutineScope {
    val user = async { api.getUser(userId) }             // starts now
    val posts = async { api.getPosts(userId) }           // starts now, runs concurrently
    val friends = async { api.getFriends(userId) }
    Dashboard(user.await(), posts.await(), friends.await())   // total time ~ the slowest call
}

suspend fun loadAll(ids: List<Long>): List<User> = coroutineScope {
    ids.map { id -> async { api.getUser(id) } }.awaitAll()    // fails fast if any fails
}
```

Facts that are often misstated:

- **`async` inside a regular scope propagates its failure to the parent immediately**, not only on `await()`. In `coroutineScope { }` above, if `posts` fails, `user` and `friends` are cancelled and `coroutineScope` rethrows, whether or not you reached `await()`. "Exceptions are deferred until `await()`" is true only for a *root* `async` (created directly in a scope with a `SupervisorJob`, or in `supervisorScope`).
- An `async` you never `await()` still runs to completion and still keeps its parent scope waiting. It isn't cancelled because nobody awaited it; it's just a `launch` with a lost result (and, if root, a lost exception). Use `launch` when you don't need the value.
- `awaitAll()` is better than `map { it.await() }`: it fails as soon as *any* deferred fails, instead of waiting in list order.
- Don't write `async { ... }.await()` immediately: that's sequential code with extra overhead. Use `withContext` if you only want another dispatcher.

### launch vs async: decision table

| You need | Use |
|---|---|
| A side effect, no result (save, log, navigate after work) | `launch` |
| A result from concurrent work in a suspend function | `async` + `await`/`awaitAll` inside `coroutineScope` |
| A result from sequential work on another dispatcher | `withContext(dispatcher) { }`, not `async` |
| To start work from a non-suspending function (click handler, ViewModel method) | `scope.launch` |
| To expose a suspend function's result to Java or a future-based API | `scope.future { }` (JDK `CompletableFuture`), see [section 14](#14-bridging-callbacks-futures-and-blocking-code) |

### coroutineScope and supervisorScope

`coroutineScope { }` creates a child scope inside a suspend function, runs the block, **waits for every child**, and returns the block's value. If any child fails, all other children are cancelled and the exception is rethrown to the caller. This is the tool for "do these N things in parallel and give me all results or fail".

`supervisorScope { }` does the same, except a failing **child** doesn't cancel its siblings or the scope (the failure of the block itself still cancels everything). Use it when partial results are acceptable; handle each child's failure yourself ([section 9](#9-exception-handling)).

```kotlin
suspend fun loadHome(): Home = coroutineScope {
    val feed = async { feedRepository.load() }
    val banner = async { bannerRepository.load() }
    Home(feed.await(), banner.await())
}
```

### withContext

`withContext(context) { }` runs the block with a modified context (usually another dispatcher), suspends the caller until it finishes, then resumes the caller in its original context. It's the standard way to make a function main-safe. It's cheap: switching between `Default` and `IO` often doesn't even change thread, since they share a pool. Nesting it pointlessly (`Default` -> `IO` -> `Default`) adds overhead and noise, not correctness.

### runBlocking

`runBlocking` starts a coroutine and **blocks the calling thread** until it, and all its children, complete. Legitimate uses: `main()` in samples and command-line tools, and a few synchronous callbacks that run on a background thread and must return a value. In tests use `runTest` instead ([section 16](#16-testing-coroutines)); in app code it's almost always a bug, and on the main thread it can deadlock (a coroutine inside that needs `Dispatchers.Main` waits for the thread that `runBlocking` is blocking).

### CoroutineStart

Both `launch` and `async` accept a `start` parameter:

| Value | Behavior |
|---|---|
| `DEFAULT` | Scheduled for execution immediately on its dispatcher |
| `LAZY` | Starts only when you call `start()`, `join()` or `await()`; if never started, it keeps its parent waiting forever |
| `UNDISPATCHED` | Runs immediately in the current thread until its first suspension, then continues on its dispatcher |
| `ATOMIC` | Like `DEFAULT` but can't be cancelled before it starts (rarely needed) |

```kotlin
val config = scope.async(start = CoroutineStart.LAZY) { loadConfig() }
// ... later, only if needed:
val value = config.await()        // starts it now
```

`LAZY` is used in the single-flight pattern in [section 15](#15-practical-patterns). Otherwise you rarely need these.

## 4. Jobs and the coroutine lifecycle

Every coroutine has a `Job` (a `Deferred<T>` for `async`, which is a `Job` with a result). A job is a handle for the coroutine's lifecycle and its place in the hierarchy.

```
                       wait for children
 New ──start──► Active ───────────────► Completing ──► Completed
  (LAZY only)      │                         │
                   │ cancel / failure        │ cancel / failure
                   ▼                         ▼
               Cancelling ─────────────────────────► Cancelled
```

| State | `isActive` | `isCompleted` | `isCancelled` |
|---|---|---|---|
| New (lazy, not started) | false | false | false |
| Active / Completing | true | false | false |
| Cancelling | false | false | true |
| Cancelled | false | true | true |
| Completed | false | true | false |

| API | Meaning |
|---|---|
| `job.join()` | Suspend until the job completes (normally or not); doesn't throw the job's exception |
| `job.cancel()` | Request cancellation; returns immediately |
| `job.cancelAndJoin()` | Cancel and wait until cleanup (`finally` blocks) finished |
| `deferred.await()` | Suspend for the result; rethrows the coroutine's exception |
| `job.children` | Sequence of child jobs |
| `job.invokeOnCompletion { cause -> }` | Synchronous callback on completion (`cause` is null on success, a `CancellationException` on cancellation). Keep it short and thread-agnostic |
| `joinAll(j1, j2)` / `jobs.joinAll()` | Wait for several jobs |
| `scope.coroutineContext.cancelChildren()` | Cancel the children but keep the scope usable |

A `Job()` or `SupervisorJob()` you create yourself (for a custom scope) stays active until you cancel it or call `complete()`.

## 5. CoroutineContext

A `CoroutineContext` is an immutable, indexed set of **elements**, each with a unique key. The elements you meet:

| Element | Key | Purpose |
|---|---|---|
| `Job` (`SupervisorJob`) | `Job` | Lifecycle, parent/child relation, cancellation |
| `CoroutineDispatcher` | `ContinuationInterceptor` | Which thread(s) run the coroutine |
| `CoroutineName("sync")` | `CoroutineName` | Name for logs and debugging |
| `CoroutineExceptionHandler { }` | `CoroutineExceptionHandler` | Last-resort handler for uncaught exceptions of root coroutines |
| Test/thread-local elements (`ThreadContextElement`, `MDCContext`) | their own | Carry thread-local values across suspensions |

### Composition with `+`

Elements combine with `+`; an element on the right **replaces** one with the same key on the left.

```kotlin
val handler = CoroutineExceptionHandler { _, e -> Log.e("Sync", "Uncaught", e) }

val context = SupervisorJob() + Dispatchers.Default + CoroutineName("sync") + handler
val ioContext = context + Dispatchers.IO        // same Job, name, handler; dispatcher replaced

println(context[CoroutineName]?.name)           // "sync"
```

### Inheritance

When you call `scope.launch(extra) { }`, the new coroutine's context is:

```
parent context (scope.coroutineContext)  +  extra  +  a NEW Job whose parent is the context's Job
```

So the child inherits dispatcher, name and handler unless `extra` overrides them, but it **always gets its own new `Job`**. That's why `launch(Dispatchers.IO)` is fine (overrides the dispatcher) while `launch(Job())` or `launch(SupervisorJob())` is a mistake: the Job you pass becomes the *parent* of the new coroutine instead of the scope's Job, which detaches it from structured concurrency ([section 9](#9-exception-handling)).

Inside a coroutine, read the context with `coroutineContext` (property of `CoroutineScope`) or, in any suspend function, `currentCoroutineContext()`:

```kotlin
suspend fun logWhere() {
    val ctx = currentCoroutineContext()
    Log.d("Ctx", "job=${ctx[Job]} name=${ctx[CoroutineName]} dispatcher=${ctx[ContinuationInterceptor]}")
}
```

## 6. Dispatchers

| Dispatcher | Threads | Use for | Don't use for |
|---|---|---|---|
| `Dispatchers.Main` | The Android main (UI) thread | UI updates, calling main-safe suspend functions, light work | Anything that blocks or computes for more than a few ms |
| `Dispatchers.Main.immediate` | Main thread, but **no re-dispatch** if already on it | Default of `viewModelScope` and `lifecycleScope`: state updates happen in the same frame | Same as `Main` |
| `Dispatchers.Default` | Shared pool, as many threads as CPU cores (at least 2) | CPU-bound work: parsing large JSON, sorting/filtering big lists, image processing, diffing | Blocking I/O (it would starve the small pool) |
| `Dispatchers.IO` | Elastic pool shared with `Default`, up to 64 threads (or the number of cores if larger) | Blocking I/O: files, `SharedPreferences.commit()`, legacy blocking SDKs, JDBC-style APIs | CPU-heavy loops; Room/Retrofit `suspend` calls (already main-safe) |
| `Dispatchers.Unconfined` | Starts in the caller's thread, resumes in whatever thread the suspending function resumed on | Almost nothing in app code; some framework internals and tests | General use: thread is unpredictable |

Notes:

- Calling `launch { }` without a dispatcher **inherits** the scope's dispatcher. `Unconfined` is something else: it doesn't inherit anything, it just runs wherever the last resume happened.
- "Use `Dispatchers.IO` for network requests" is only true for *blocking* network APIs. Suspending clients (Retrofit `suspend`, Ktor) don't need it.
- `Dispatchers.Main` doesn't exist in local JVM unit tests: replace it with `Dispatchers.setMain` ([section 16](#16-testing-coroutines)).
- `Default` and `IO` share threads, so `withContext(Dispatchers.IO)` from `Default` often continues on the same thread with no actual switch.

### limitedParallelism

`dispatcher.limitedParallelism(n)` returns a **view** of a dispatcher that runs at most `n` coroutines at the same time.

```kotlin
// At most 4 concurrent DB-file operations, without creating new threads.
private val diskDispatcher = Dispatchers.IO.limitedParallelism(4)

// A serial dispatcher: one coroutine at a time, but not tied to one specific thread.
// Useful to confine mutable state without a lock (section 10).
private val serial = Dispatchers.Default.limitedParallelism(1)
```

- Views of `Dispatchers.IO` are **elastic**: each view gets its own limit, independent of IO's 64-thread cap. Use this to give a heavy blocking library its own bounded pool instead of creating a thread pool.
- Views of `Default` can't exceed `Default`'s parallelism.
- `limitedParallelism(1)` guarantees no two coroutines run *in parallel*, not that work runs in submission order across suspensions: after a coroutine suspends, another one may run.
- Newer versions accept an optional `name` argument (`limitedParallelism(4, "disk")`) that shows up in thread dumps.

Prefer this over `newSingleThreadContext`/`newFixedThreadPoolContext` (delicate APIs that allocate threads you must `close()`).

### Custom executors

```kotlin
val legacyExecutor: ExecutorService = Executors.newFixedThreadPool(2)
val legacyDispatcher = legacyExecutor.asCoroutineDispatcher()    // close() it (or shut down the executor) when done
```

Use this when a library already owns an executor whose threads it expects you to use.

### Inject dispatchers

Hard-coding `Dispatchers.IO` makes classes impossible to drive with a test dispatcher. Inject them through qualifiers (`@IoDispatcher`, `@DefaultDispatcher`, `@MainDispatcher`); the Hilt module is in [Hilt, section 9](08-hilt.md#9-dispatchers-and-an-application-coroutinescope). Without Hilt, use a constructor parameter with a default:

```kotlin
class ImageResizer(
    private val default: CoroutineDispatcher = Dispatchers.Default,
) {
    suspend fun resize(bytes: ByteArray, maxSide: Int): ByteArray = withContext(default) {
        decodeScaleEncode(bytes, maxSide)            // CPU-bound
    }
}
```

Exception: `viewModelScope` and `lifecycleScope` use `Dispatchers.Main.immediate` internally; you don't inject that one, you replace Main in tests with `Dispatchers.setMain`.

### Which dispatcher? Quick decision

| The work is | Dispatcher |
|---|---|
| Calling Room/Retrofit/DataStore suspend APIs | None: call from wherever you are (usually Main) |
| Updating UI state (`StateFlow.update`) | Whatever you're on; `StateFlow` is thread-safe |
| Reading/writing files, blocking SDK calls | `withContext(io)` inside the data-layer function |
| Parsing/sorting/transforming large data | `withContext(default)` |
| A blocking library that needs its own bounded pool | `Dispatchers.IO.limitedParallelism(n)` |
| Mutable state touched by many coroutines | `limitedParallelism(1)` view or `Mutex` ([section 10](#10-shared-mutable-state)) |

## 7. Structured concurrency and scopes

**Structured concurrency** means every coroutine is launched in a `CoroutineScope` that has a defined lifetime, and coroutines form a tree:

```
viewModelScope (SupervisorJob)
├── launch: refresh()                    Job
│   └── coroutineScope
│       ├── async: getUser               Job
│       └── async: getPosts              Job
└── launch: observeSearch()              Job
```

The rules that make it useful:

1. **A parent waits for its children.** A coroutine (or `coroutineScope`) doesn't complete until all its children complete. You can't "forget" work.
2. **Cancelling a parent cancels all its children**, recursively. Clearing the ViewModel cancels every request it started.
3. **A failing child cancels its parent** (and therefore its siblings), unless the parent is a supervisor. Errors can't be silently lost.
4. **Cancelling a child doesn't cancel the parent.** Cancellation is a normal way to end a coroutine, not a failure.

### Which scope owns the work?

| Scope | Lifetime | Use for | Guide |
|---|---|---|---|
| `viewModelScope` | Until `ViewModel.onCleared()` (survives rotation) | Screen logic: loading, user actions, `stateIn` | [05](05-viewmodel-ui-state.md#11-coroutines-inside-a-viewmodel) |
| `lifecycleScope` (Activity/Fragment) | Until `DESTROYED` | View-based UI work, with `repeatOnLifecycle` for collection | [section 13](#13-coroutines-on-android) |
| `rememberCoroutineScope()` / `LaunchedEffect` | While the composable is in composition | UI-only work: animations, snackbars, scroll | [04](04-compose-side-effects.md#4-remembercoroutinescope) |
| `@ApplicationScope` `CoroutineScope` | The process | Short work that must outlive a screen (finish a write, warm a cache, `shareIn`) | [08](08-hilt.md#9-dispatchers-and-an-application-coroutinescope), [11](11-services-background-work.md#32-an-application-scope-work-that-outlives-the-screen) |
| `CoroutineWorker.doWork()` | One WorkManager execution | Deferrable work that must survive process death | [11](11-services-background-work.md#92-coroutineworker-basics) |
| `coroutineScope { }` / `supervisorScope { }` | One suspend call | Parallel decomposition inside a function | [section 3](#3-coroutine-builders) |
| Custom `CoroutineScope(SupervisorJob() + dispatcher)` | Until you `cancel()` it | Components with their own lifecycle (a service, a player, an SDK client) | below |

### Custom scopes

A class with its own lifecycle can own a scope, as long as **something cancels it**:

```kotlin
class LocationTracker(
    private val client: LocationClient,
    dispatcher: CoroutineDispatcher = Dispatchers.Default,
) : AutoCloseable {
    private val scope = CoroutineScope(SupervisorJob() + dispatcher + CoroutineName("LocationTracker"))

    fun start() {
        scope.launch { client.updates().collect { onLocation(it) } }
    }

    override fun close() = scope.cancel()          // called from the owner (service onDestroy, etc.)
}
```

- Use `SupervisorJob()` so one failing task doesn't kill the scope for good: after a plain `Job()` fails, the scope is cancelled and every later `launch` is silently ignored.
- Don't make a class implement `CoroutineScope` (`class Repo : CoroutineScope by ...`): every method then accidentally has `launch` available on `this`, and the lifetime is unclear. Hold a private `scope` property instead.
- Don't write `CoroutineScope(Dispatchers.IO).launch { }` inline: a new, unreferenced scope that nobody can cancel is `GlobalScope` with extra steps.
- Prefer exposing `suspend` functions and letting the **caller** choose the scope. Owning a scope is the exception (ViewModels, long-lived components), not the default for repositories.

### Why GlobalScope is discouraged

`GlobalScope` has no `Job`: coroutines launched there are roots that nobody cancels, aren't tied to any screen, and aren't waited for by anyone. A request launched there keeps running (and keeps references to the objects it captured) after the user leaves; in tests nothing waits for it. It's marked `@DelicateCoroutinesApi` for that reason. When work really must outlive a screen, inject an `@ApplicationScope` scope instead: same lifetime, but you control its dispatcher and exception handler, and tests can replace it.

### Work that must outlive the screen

| Requirement | Tool |
|---|---|
| Stop when the user leaves the screen | `viewModelScope` |
| Finish even if the user leaves, but fine to lose if the process dies (save a draft on exit, flush a small log) | `@ApplicationScope` scope |
| Must eventually run even after process death or reboot (upload, sync) | WorkManager `CoroutineWorker` ([11](11-services-background-work.md)) |
| Must run now, user-visible, for minutes (navigation, recording, playback) | Foreground service with its own scope ([11](11-services-background-work.md)) |

A common idiom to keep a single write alive after the caller is cancelled, while still letting the caller wait for it:

```kotlin
class DraftRepository @Inject constructor(
    private val dao: DraftDao,
    @ApplicationScope private val appScope: CoroutineScope,
) {
    // If the ViewModel is cleared mid-save, the caller is cancelled but the save completes.
    suspend fun save(draft: Draft) {
        appScope.launch { dao.upsert(draft) }.join()
    }
}
```

## 8. Cancellation

Cancellation is how structured concurrency stops work nobody needs any more: the user left the screen, a newer search replaced an older one, a timeout expired.

### Cancellation is cooperative

`job.cancel()` doesn't kill anything. It moves the job to *Cancelling* and the coroutine stops the next time it **checks**: every suspending function in `kotlinx.coroutines` (`delay`, `withContext`, `yield`, `await`, `join`, `Channel.send/receive`, `Flow.collect`, `Mutex.lock`...) checks for cancellation and throws `CancellationException` if the coroutine was cancelled. Well-behaved library suspend functions (Room, Retrofit, Ktor, DataStore) are cancellable too.

```kotlin
val job = scope.launch {
    repeat(1_000) { i ->
        println("Working $i")
        delay(500)              // cancellation point
    }
}
delay(1_300)
job.cancelAndJoin()             // stops during the third delay; prints Working 0..2
```

Code that **never suspends** can't be cancelled:

```kotlin
// BAD: tight CPU loop or blocking call, no suspension points; cancel() has no effect until it ends
scope.launch(Dispatchers.Default) {
    for (row in hugeTable) process(row)
}
```

### Making your own code cancellable

| Situation | Tool |
|---|---|
| CPU loop in a coroutine | `ensureActive()` (throws if cancelled) or check `isActive` and exit |
| CPU loop that should also let other coroutines run on a busy dispatcher | `yield()`: checks cancellation and gives the thread away |
| Blocking, interruptible call (`Thread.sleep`, `BlockingQueue.take`, some I/O) | `runInterruptible(dispatcher) { }`: interrupts the thread on cancellation |
| Blocking, non-interruptible call (most socket/file reads) | Close the underlying resource on cancellation (`invokeOnCancellation`, `Job.invokeOnCompletion`) or accept that it finishes first |

```kotlin
suspend fun checksum(files: List<File>): Long = withContext(Dispatchers.Default) {
    var sum = 0L
    for (file in files) {
        ensureActive()                       // stop between files once cancelled
        sum += crc32(file.readBytes())
    }
    sum
}

// In a suspend function without a CoroutineScope receiver:
suspend fun process(items: List<Item>) {
    for (item in items) {
        currentCoroutineContext().ensureActive()
        heavyTransform(item)
    }
}

// Wrapping a blocking call that responds to Thread.interrupt():
suspend fun takeNext(queue: BlockingQueue<Event>): Event =
    runInterruptible(Dispatchers.IO) { queue.take() }
```

`isActive` vs `ensureActive()`: `while (isActive)` lets you exit the loop normally and run code after it; `ensureActive()` throws, so code after it doesn't run (but `finally` does). Switching dispatcher doesn't make blocking code cancellable: `withContext(Dispatchers.IO) { blockingCall() }` moves the blocking off the main thread but `blockingCall()` still runs to the end after cancellation. Only interruption, closing the resource or checking a flag stops it.

A loop that checks `isActive` only at the top of each iteration still finishes the iteration in progress after `cancel()`.

### Cleanup: finally, use and NonCancellable

`CancellationException` unwinds the coroutine like any exception, so `finally` blocks and `use { }` run:

```kotlin
scope.launch {
    val socket = openSocket()
    try {
        socket.streamTo(sink)                 // suspends; may be cancelled
    } finally {
        socket.close()                        // runs on cancellation too (non-suspending: fine)
    }
}
```

A **cancelled coroutine can't suspend**: any suspending call inside `finally` throws `CancellationException` immediately. If cleanup must suspend (write to the database, notify a server, `delay`), wrap it in `withContext(NonCancellable)`:

```kotlin
try {
    uploadChunks()
} finally {
    withContext(NonCancellable) {
        dao.markUploadInterrupted(uploadId)   // a suspend call that must complete
    }
}
```

Use `NonCancellable` **only** in `withContext` for cleanup. `launch(NonCancellable)` or `async(NonCancellable)` detaches the new coroutine from its parent (it becomes a root nobody waits for or cancels), which defeats structured concurrency.

### Timeouts

```kotlin
// Throws TimeoutCancellationException after 5 s
val profile = withTimeout(5.seconds) { api.getProfile() }

// Returns null instead
val cached = withTimeoutOrNull(300.milliseconds) { remoteConfig.fetch() } ?: defaults
```

- The timeout cancels the block; the code inside must be cancellable for it to stop promptly.
- `TimeoutCancellationException` is a subclass of `CancellationException`. If you let it escape from `withTimeout` at the top of a `launch`, the coroutine simply ends as *cancelled*: **no crash and no log**. Prefer `withTimeoutOrNull`, or catch `TimeoutCancellationException` right around `withTimeout`.
- A resource acquired inside the block and returned as the result can leak if the timeout fires right after it was acquired but before the block returns. Acquire inside, but release in `finally` inside the block, or assign it to an outer variable and close it outside.
- Tests: timeouts use virtual time under `runTest` ([section 16](#16-testing-coroutines)).
- For HTTP, transport timeouts belong to OkHttp; `withTimeout` is for an end-to-end limit on an operation ([Networking, section 9](10-networking-retrofit.md#9-cancellation-timeouts-and-retries)).

### Never swallow CancellationException

Because cancellation travels as an exception, a broad `catch` can eat it. The coroutine then keeps running after it was cancelled: it updates state for a screen that's gone, retries a request nobody wants, or loops forever.

```kotlin
// BAD: catches CancellationException too
viewModelScope.launch {
    try {
        val items = repository.load()
        _uiState.update { it.copy(items = items) }
    } catch (e: Exception) {                         // CancellationException is an Exception
        _uiState.update { it.copy(error = e.message) }
    }
}
```

Options, in order of preference:

1. **Catch only what you expect**: `catch (e: IOException)`, `catch (e: HttpException)`.
2. If you must catch broadly, **rethrow cancellation first**:

```kotlin
try {
    work()
} catch (e: CancellationException) {
    throw e
} catch (e: Exception) {
    handle(e)
}
```

3. **Don't use `runCatching` around suspend calls**: it catches `Throwable`, cancellation included (it's a stdlib function, unaware of coroutines). Use a variant that rethrows it. The same helper is used in [05](05-viewmodel-ui-state.md#11-coroutines-inside-a-viewmodel):

```kotlin
import kotlin.coroutines.cancellation.CancellationException

// inline: the block may call suspend functions when used inside a coroutine
inline fun <T> runCatchingNonCancellation(block: () -> T): Result<T> =
    try {
        Result.success(block())
    } catch (e: CancellationException) {
        throw e
    } catch (e: Exception) {
        Result.failure(e)
    }
```

A subtle case: a `CancellationException` thrown by *someone else's* cancelled `Deferred` (you awaited a job that another scope cancelled) reaches you even though *your* coroutine is still active. If you need to tell the two apart, call `currentCoroutineContext().ensureActive()` in the catch block: it rethrows only if *you* were cancelled.

Also don't throw `CancellationException` yourself to signal an error: it's treated as normal cancellation (no crash, no handler), so the error disappears.

## 9. Exception handling

### How an exception travels

When a coroutine throws an uncaught exception (anything other than `CancellationException`):

1. The coroutine fails.
2. It **cancels its parent** with that exception (unless the parent is a supervisor).
3. The parent cancels all its other children, waits for them, and fails in turn, up to the root.
4. At the **root**, the exception is either delivered to the caller (`coroutineScope`, `withContext`, `runBlocking` rethrow it; root `async` stores it for `await`) or treated as **uncaught**: it goes to the `CoroutineExceptionHandler` in the context if any, otherwise to the thread's uncaught-exception handler. **On Android that crashes the app.**

| Where the failing coroutine is | What happens |
|---|---|
| `launch` child of a normal scope | Parent and siblings cancelled; exception goes up to the root |
| `async` child of a normal scope (e.g. inside `coroutineScope`) | Same as `launch`: parent cancelled **immediately**; `await()` also rethrows |
| Root `launch` (direct child of a `SupervisorJob` scope such as `viewModelScope`) | Siblings unaffected; exception is uncaught: handler or crash |
| Root `async` (direct child of a supervisor) | Siblings unaffected; exception stored; thrown from `await()`; lost if nobody awaits |
| Inside `coroutineScope { }` | All children cancelled; `coroutineScope` rethrows to its caller, where try/catch works |
| Inside `supervisorScope { }` | Only that child fails; its `launch` failure goes to a handler (or crash); its `async` failure is thrown from `await()` |

### try/catch placement

`try`/`catch` works normally **inside** a coroutine around the call that throws. It does **not** work around a builder, because the builder returns before the coroutine runs:

```kotlin
// BAD: launch returns immediately; the exception is thrown later in the coroutine
try {
    viewModelScope.launch { repository.refresh() }
} catch (e: IOException) { /* never reached */ }

// GOOD: catch inside the coroutine, around the suspend call
viewModelScope.launch {
    try {
        repository.refresh()
    } catch (e: IOException) {
        _uiState.update { it.copy(userMessage = R.string.offline) }
    }
}
```

With `async` in `coroutineScope`, catching around `await()` is **not enough**: the failed child has already cancelled the scope, so `coroutineScope` rethrows anyway. Catch around the whole `coroutineScope`, or catch inside each `async`:

```kotlin
// Either everything or nothing: catch around the scope
val home = try {
    coroutineScope {
        val feed = async { feedApi.load() }
        val banner = async { bannerApi.load() }
        Home(feed.await(), banner.await())
    }
} catch (e: IOException) {
    null
}

// Partial results allowed: handle each child's failure inside it
suspend fun loadHome(): Home = coroutineScope {
    val feed = async { feedApi.load() }                                       // required
    val banner = async { runCatchingNonCancellation { bannerApi.load() }.getOrNull() }  // optional
    Home(feed.await(), banner.await())
}
```

### CoroutineExceptionHandler

A `CoroutineExceptionHandler` is a **last-resort** callback for uncaught exceptions. Its rules:

- It is used only by **root coroutines** (and children of a supervisor, which behave like roots): installing it on a child `launch` inside a normal scope does nothing, because the child hands its exception to the parent.
- It's used only by `launch`-style coroutines. An `async` never calls it; its exception belongs to whoever calls `await()`.
- When it runs, the coroutine has **already completed**; you can't recover or resume, only log, report and update state.

```kotlin
private val handler = CoroutineExceptionHandler { _, throwable ->
    crashReporter.recordNonFatal(throwable)
    _uiState.update { it.copy(userMessage = R.string.generic_error) }
}

fun sync() {
    viewModelScope.launch(handler) {        // a root: direct child of viewModelScope's SupervisorJob
        repository.sync()
    }
}
```

Useful places: an `@ApplicationScope` scope (`CoroutineScope(SupervisorJob() + Dispatchers.Default + handler)`) so a failed fire-and-forget task is logged instead of crashing the app; a ViewModel-wide handler for unexpected errors. Prefer explicit try/catch for errors you expect.

Two common misconceptions: `runBlocking(handler) { launch { error("boom") } }` does **not** use the handler (the child hands its exception to `runBlocking`, which rethrows it); and `async(handler)` inside `supervisorScope` never calls the handler: the exception surfaces from `awaitAll()` and, uncaught, fails the whole `supervisorScope`.

### SupervisorJob vs supervisorScope

Both stop a child's failure from cancelling siblings and the parent. The difference is where you use them:

| | `SupervisorJob()` | `supervisorScope { }` |
|---|---|---|
| What it is | A `Job` element for a scope you **create** | A `suspend` function, like `coroutineScope` |
| Where | `CoroutineScope(SupervisorJob() + ...)`: app scope, component scopes. `viewModelScope` and `lifecycleScope` already use one | Inside a suspend function that launches independent children |
| Lifetime | Until you cancel it | Ends when the block and all children finish |

**The common mistake**: passing a `SupervisorJob` to a builder.

```kotlin
// BAD: does NOT make the children supervised, and breaks structure
viewModelScope.launch(SupervisorJob()) {
    launch { mayFail() }            // its failure still cancels the sibling below
    launch { other() }
}
// The SupervisorJob becomes the parent of the outer launch, so:
// - the outer coroutine is no longer a child of viewModelScope (not cancelled in onCleared)
// - its own children have a normal Job parent (the outer coroutine), so they are NOT supervised

// GOOD
viewModelScope.launch {
    supervisorScope {
        launch { mayFail() }        // failure handled by a handler or crashes, sibling keeps going
        launch { other() }
    }
}
```

A related mistake is `CoroutineScope(coroutineContext + SupervisorJob())` inside a coroutine: it replaces the parent's `Job`, detaching the new scope from `runBlocking` (nobody waits for or cancels it) and the supervisor job is never completed. Use `supervisorScope { }`.

Remember: supervision only changes how **failure of a child** propagates. Cancelling a supervisor still cancels all children, and an exception in a supervised `launch` child still needs a handler (or a try/catch inside it), otherwise it's uncaught and crashes the app.

### Multiple failures

If several children fail, the first exception wins; later ones are attached as **suppressed** exceptions (`throwable.suppressedExceptions`). `CancellationException`s caused by the first failure are ignored.

### Error recovery patterns

**Map to a result at the boundary.** Repositories can expose exceptions (`IOException`, `HttpException`) or a `Result`/sealed type; the ViewModel turns them into UI state. Whatever you choose, keep cancellation out of it.

**Fallback:**

```kotlin
suspend fun loadArticles(): List<Article> =
    try {
        api.getArticles().also { dao.replaceAll(it) }
    } catch (e: IOException) {
        dao.getAll()                     // stale but usable
    }
```

**Retry with exponential backoff** (generic; the HTTP-aware version with `isTransient` and jitter is in [Networking, section 9](10-networking-retrofit.md#9-cancellation-timeouts-and-retries)):

```kotlin
suspend fun <T> retry(
    times: Int = 3,
    initialDelay: Duration = 200.milliseconds,
    maxDelay: Duration = 5.seconds,
    factor: Double = 2.0,
    retryOn: (Throwable) -> Boolean = { it is IOException },
    block: suspend () -> T,
): T {
    require(times >= 1)
    var currentDelay = initialDelay
    repeat(times - 1) {
        try {
            return block()
        } catch (e: CancellationException) {
            throw e                                // never retry a cancellation
        } catch (e: Exception) {
            if (!retryOn(e)) throw e
        }
        delay(currentDelay)                        // cancellable wait
        currentDelay = (currentDelay * factor).coerceAtMost(maxDelay)
    }
    return block()                                 // last attempt: let the exception out
}

val user = retry { api.getUser(id) }
```

Don't catch `Throwable` in a retry loop: it would retry cancellations and `Error`s such as `OutOfMemoryError`. For flows, use the built-in `retry`/`retryWhen` operators ([06](06-kotlin-flow.md#10-exception-handling)) rather than a custom operator with the same name.

**Per-task timeouts with partial results:**

```kotlin
suspend fun loadWidgets(ids: List<String>): List<Widget?> = coroutineScope {
    ids.map { id ->
        async { withTimeoutOrNull(2.seconds) { runCatchingNonCancellation { api.widget(id) }.getOrNull() } }
    }.awaitAll()                                   // slow or failing widgets become null
}
```

**Circuit breaker**: worth it only for a client hammering a flaky backend; if you need one, keep its state behind a `Mutex` and don't count `CancellationException` as a failure.

## 10. Shared mutable state

Coroutines on a multi-threaded dispatcher (`Default`, `IO`) run **in parallel**, so the usual data races apply:

```kotlin
var counter = 0
coroutineScope {
    repeat(1_000) {
        launch(Dispatchers.Default) { counter++ }   // read-modify-write race: result is often < 1000
    }
}
```

Even on a single thread, state can change **between suspension points**: a `check-then-act` that suspends in the middle (`if (cache == null) cache = api.load()`) can run twice concurrently.

### Options

| Technique | How | Good for |
|---|---|---|
| Don't share | Immutable data, return results instead of mutating, `StateFlow` of immutable state | The default |
| `StateFlow.update { }` | Atomic compare-and-set loop on the state | UI state in ViewModels ([05](05-viewmodel-ui-state.md)) |
| Atomics | `AtomicInteger`, `AtomicLong`, `AtomicReference.updateAndGet { }` (`java.util.concurrent.atomic`) | Counters, flags, single references; non-suspending updates |
| Thread confinement | Touch the state only from `Dispatchers.Main` (UI state) | State owned by the UI layer |
| Serial dispatcher | `withContext(Dispatchers.Default.limitedParallelism(1)) { }` around every access | A component with complex in-memory state |
| `Mutex` | `mutex.withLock { }` | Critical sections that **contain suspension points** (load-if-missing, token refresh) |
| `Semaphore(n)` | `semaphore.withPermit { }` | Limit how many coroutines run a section at once ([section 15](#15-practical-patterns)) |
| Concurrent collections | `ConcurrentHashMap` | Maps accessed from several threads; no suspension needed |

### Mutex

```kotlin
class TokenStore(private val api: AuthApi) {
    private val mutex = Mutex()
    private var token: Token? = null

    // Concurrent callers wait; only the first one refreshes.
    suspend fun validToken(): Token = mutex.withLock {
        token?.takeIf { !it.isExpired() } ?: api.refresh().also { token = it }
    }
}
```

- `withLock` suspends instead of blocking while waiting, and always unlocks (even on exception or cancellation).
- `Mutex` is **not reentrant**: calling `withLock` on the same mutex from inside its own critical section deadlocks.
- Keep critical sections short; don't hold a lock while doing unrelated slow I/O if you can avoid it.

### Why not synchronized

`synchronized` (and `ReentrantLock`) block the thread and are tied to it:

- The compiler rejects a suspension point inside a `synchronized` block. With `ReentrantLock.withLock { }` it compiles but is broken: the coroutine may resume on another thread, which then tries to unlock a lock it doesn't own, and other coroutines waiting on the lock block their threads.
- A short `synchronized` block **without** suspension points is still fine (it's what atomics and concurrent collections do internally), and in non-coroutine callbacks (OkHttp `Authenticator`) it's the right tool.

### Confinement with a serial dispatcher

```kotlin
class InMemoryCart(
    default: CoroutineDispatcher = Dispatchers.Default,
) {
    private val serial = default.limitedParallelism(1)
    private val items = mutableMapOf<String, Int>()        // touched only on `serial`

    suspend fun add(sku: String) = withContext(serial) { items[sku] = (items[sku] ?: 0) + 1 }
    suspend fun snapshot(): Map<String, Int> = withContext(serial) { items.toMap() }
}
```

This replaces the `actor { }` pattern from older guides (`actor` is obsolete; see [section 18](#18-legacy-you-will-still-see)). Careful: confinement protects only the non-suspending parts. If a `withContext(serial)` block suspends in the middle, another coroutine can run on `serial` meanwhile; use a `Mutex` when the critical section must include a suspension.

## 11. Channels and select

A `Channel<T>` is a coroutine-friendly queue: `send` suspends when the channel is full, `receive` suspends when it's empty. Each element is received by **exactly one** receiver. Channels are **hot**: they exist independently of receivers. In app code you rarely need them directly; most streams are better modeled as `Flow` ([section 12](#12-where-flow-fits)).

```kotlin
val channel = Channel<Int>()                 // rendezvous by default

launch {
    for (i in 1..5) channel.send(i * i)      // suspends until a receiver takes it
    channel.close()                          // no more elements; receivers' for-loops end
}
launch {
    for (value in channel) println(value)    // iterates until closed
}
```

### Capacities

| `Channel(capacity)` | Buffer | `send` when full | Use |
|---|---|---|---|
| `RENDEZVOUS` (0, **the default**) | None: sender and receiver meet | Suspends until received | Hand-off, strict back-pressure |
| `BUFFERED` | Default size, 64 | Suspends | Events that must not be lost, with moderate bursts |
| `n` (e.g. `Channel(4)`) | `n` elements | Suspends | Bounded work queues |
| `CONFLATED` | Keeps only the latest element | Never suspends; replaces | "Latest value wins" signals |
| `UNLIMITED` | Unbounded | Never suspends | Rarely: a fast producer can exhaust memory |

Note: `Channel()` without arguments is rendezvous, not `BUFFERED`; and `send` suspends, it never blocks the thread.

Overflow policy and dropped elements:

```kotlin
val latestOnly = Channel<Frame>(capacity = 1, onBufferOverflow = BufferOverflow.DROP_OLDEST)
val noBacklog = Channel<Tick>(capacity = 8, onBufferOverflow = BufferOverflow.DROP_LATEST)
val tracked = Channel<Resource>(capacity = 16, onUndeliveredElement = { it.close() })   // release lost elements
```

From non-suspending code (callbacks, UI listeners) use `trySend(value)`, which returns a `ChannelResult` instead of suspending (`isSuccess`, `isClosed`, `isFailure`). `tryReceive()` is the receiving counterpart.

### Closing and cancelling

- `close()`: the producer says "no more elements"; already-buffered elements are still delivered, then `for` loops end. Sending after close throws `ClosedSendChannelException`.
- `cancel()`: the consumer says "I'm not interested"; buffered elements are dropped and both sides fail with `CancellationException`.
- `consumeEach { }` and `consume { }` cancel the channel when the consumer stops, including on failure. A bare `for` loop doesn't.

### produce

`produce { }` launches a coroutine with a channel attached and returns a `ReceiveChannel`; the channel is closed when the coroutine completes, so you can't forget `close()`. It's marked `@ExperimentalCoroutinesApi` but widely used.

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
fun CoroutineScope.numbers(): ReceiveChannel<Int> = produce {
    var x = 1
    while (true) send(x++)                    // suspends until consumed; cancellable
}
```

### Pipelines, fan-out, fan-in

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
fun CoroutineScope.square(input: ReceiveChannel<Int>): ReceiveChannel<Int> = produce {
    for (x in input) send(x * x)
}

// Fan-out: several workers receive from one channel; each element goes to exactly one worker.
fun CoroutineScope.startWorkers(jobs: ReceiveChannel<UploadTask>, count: Int) =
    List(count) { index ->
        launch(CoroutineName("uploader-$index")) {
            for (task in jobs) upload(task)
        }
    }

// Fan-in: several producers send to one channel.
suspend fun mergeInto(sources: List<ReceiveChannel<Event>>, out: SendChannel<Event>) = coroutineScope {
    sources.forEach { source -> launch { for (e in source) out.send(e) } }
}

fun main() = runBlocking {
    val squares = square(numbers())
    repeat(5) { println(squares.receive()) }  // 1 4 9 16 25
    coroutineContext.cancelChildren()         // stop the infinite producers
}
```

A bounded worker pool (fan-out from a `Channel(capacity)`) is the channel solution for "process a queue with at most N in parallel"; with Flow the same thing is `flatMapMerge(concurrency = N)`, and for a fixed list a `Semaphore` is simplest ([section 15](#15-practical-patterns)).

### select

`select { }` waits for the **first** of several suspending clauses to become ready.

```kotlin
suspend fun firstResponse(primary: Deferred<Data>, mirror: Deferred<Data>): Data =
    select {
        primary.onAwait { it }
        mirror.onAwait { it }
    }.also {
        primary.cancel(); mirror.cancel()     // cancel the loser (cancelling a completed one is a no-op)
    }

@OptIn(ExperimentalCoroutinesApi::class)
suspend fun nextEventOrTimeout(events: ReceiveChannel<Event>): Event? =
    select {
        events.onReceive { it }
        onTimeout(1_000) { null }             // instead of a "timeout channel"
    }
```

Clauses: `onAwait` (Deferred), `onReceive` / `onReceiveCatching` (channel; the latter doesn't throw on close), `onSend`, `onJoin`, `onTimeout` (experimental). If several are ready, the first listed wins (`selectUnbiased` picks randomly).

After a `select` on channels, don't `close()` channels whose producers are still suspended in `send`: those `send`s throw `ClosedSendChannelException` and fail the parent. Cancel the producers instead.

### Channel or Flow?

| Need | Use |
|---|---|
| A stream of values computed on demand per collector (DB query, network paging, sensor) | `Flow` (cold) |
| Observable state with a current value | `StateFlow` |
| Broadcast to many collectors | `SharedFlow` |
| One-time UI events from a ViewModel to one collector | `Channel(BUFFERED)` + `receiveAsFlow()` ([06](06-kotlin-flow.md#12-hot-flows-stateflow-sharedflow-and-channel)) |
| A work queue consumed by N workers (each item once) | `Channel` |
| Producer/consumer hand-off with back-pressure between coroutines you manage | `Channel` |
| Wrapping a callback listener as a stream | `callbackFlow` ([06](06-kotlin-flow.md#callbackflow-wrap-a-callback-api)), which uses a channel internally |

## 12. Where Flow fits

`Flow<T>` is the coroutine-based type for **values over time**: a cold, sequential stream that runs in the collector's coroutine, respects its cancellation, and supports operators (`map`, `filter`, `debounce`, `combine`, `flatMapLatest`, `retry`). `StateFlow` and `SharedFlow` are its hot, observable variants. Everything in this guide applies to flows: collection happens in a scope, cancellation stops upstream work, `flowOn` changes the dispatcher of upstream operators the way `withContext` does for a block, and exceptions follow the same propagation rules. Builders, operators, `stateIn`/`shareIn`, lifecycle-aware collection, `callbackFlow` and Turbine-based testing are all in [Kotlin Flow](06-kotlin-flow.md).

## 13. Coroutines on Android

### viewModelScope

`viewModelScope` (from `lifecycle-viewmodel-ktx`, now part of `lifecycle-viewmodel`) is `SupervisorJob() + Dispatchers.Main.immediate`, cancelled in `onCleared()`. It's where screen logic runs; full patterns are in [ViewModel and UI state, section 11](05-viewmodel-ui-state.md#11-coroutines-inside-a-viewmodel).

```kotlin
@HiltViewModel
class NoteEditorViewModel @Inject constructor(
    private val repository: NotesRepository,
) : ViewModel() {

    private val _uiState = MutableStateFlow(NoteEditorUiState())
    val uiState: StateFlow<NoteEditorUiState> = _uiState.asStateFlow()

    fun save() {
        viewModelScope.launch {
            _uiState.update { it.copy(isSaving = true) }
            try {
                repository.save(_uiState.value.toNote())       // main-safe suspend function
                _uiState.update { it.copy(isSaving = false, saved = true) }
            } catch (e: IOException) {
                _uiState.update { it.copy(isSaving = false, errorMessage = R.string.save_failed) }
            }
        }
    }
}
```

Rules of thumb:

- The ViewModel exposes plain functions (`save()`) that launch; it doesn't expose `suspend` functions for the UI to call, otherwise the work runs in the UI's scope and dies with it (for example on rotation).
- Because it's a `SupervisorJob` scope, each `launch` is a root: one failing action doesn't cancel the others, but an **uncaught** exception still crashes the app. Catch expected errors inside the coroutine.
- Because it's `Main.immediate`, updates made before the first suspension happen synchronously, in the same frame as the click.

### lifecycleScope and repeatOnLifecycle (Views)

`lifecycleScope` belongs to an Activity, a Fragment or any `LifecycleOwner`; it's cancelled at `DESTROYED`. Collecting flows directly in it keeps collecting while the app is in the background. Use `repeatOnLifecycle`, which launches the block each time the lifecycle reaches the state and **cancels** it when it drops below:

```kotlin
class NotesFragment : Fragment(R.layout.fragment_notes) {
    private val viewModel: NotesViewModel by viewModels()

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
                launch { viewModel.uiState.collect(::render) }       // parallel collectors:
                launch { viewModel.events.collect(::handleEvent) }   // one launch each
            }
        }
    }
}
```

In Fragments use `viewLifecycleOwner`, not the Fragment's own lifecycle, for anything touching views. `launchWhenStarted`/`launchWhenResumed` are deprecated ([section 18](#18-legacy-you-will-still-see)). Details and the Compose equivalent (`collectAsStateWithLifecycle`) are in [06, section 14](06-kotlin-flow.md#14-collecting-flows-on-android).

### Compose

- `LaunchedEffect(key) { }` runs a coroutine tied to the composable's presence in the composition, restarted when the key changes.
- `rememberCoroutineScope()` gives a scope for **event handlers** (`onClick = { scope.launch { snackbarHostState.showSnackbar(...) } }`), cancelled when the composable leaves.
- Business logic still belongs in the ViewModel; composable scopes are for UI work (animations, scrolling, snackbars).

See [Compose side effects](04-compose-side-effects.md#3-launchedeffect) and [rememberCoroutineScope](04-compose-side-effects.md#4-remembercoroutinescope).

### WorkManager

`CoroutineWorker.doWork()` is a `suspend` function. It runs on `Dispatchers.Default` by default; switch with `withContext` for blocking I/O. When the work is stopped (constraints no longer met, cancelled, quota exceeded) the coroutine is **cancelled**, so the cancellation rules of [section 8](#8-cancellation) apply: don't swallow `CancellationException`, and use `NonCancellable` only for short cleanup. See [Services and background work, section 9](11-services-background-work.md#92-coroutineworker-basics).

### Services

A `Service` has no built-in scope. Create one in `onCreate` (`CoroutineScope(SupervisorJob() + Dispatchers.Main.immediate)`) and cancel it in `onDestroy`, or extend `LifecycleService` and use its `lifecycleScope`. See [11](11-services-background-work.md#45-a-started-service-with-a-service-owned-scope).

### Room and Retrofit are main-safe

| Library | What's suspend / Flow | Dispatcher work you do |
|---|---|---|
| Room | `suspend` DAO methods run on Room's query/transaction executors; `Flow` queries emit on them too; `withTransaction { }` is suspend | None. Only `withContext(default)` for heavy mapping of results |
| Retrofit | `suspend` interface methods run the call asynchronously on OkHttp's threads and are cancelled with the coroutine | None. `withContext(default)` only for heavy post-processing |
| DataStore | `data: Flow`, `updateData`/`edit` are suspend | None |
| `SharedPreferences`, `File`, `ContentResolver`, `Bitmap` decoding | Blocking | `withContext(io)` (I/O) or `withContext(default)` (decoding) |

So a typical repository looks like this:

```kotlin
class NotesRepository @Inject constructor(
    private val api: NotesApi,                      // Retrofit, suspend funs
    private val dao: NoteDao,                       // Room, suspend + Flow
    @DefaultDispatcher private val default: CoroutineDispatcher,
) {
    fun observeNotes(): Flow<List<Note>> = dao.observeAll().map { list -> list.map { it.toDomain() } }

    suspend fun refresh() {
        val remote = api.getNotes()                                 // no withContext needed
        val entities = withContext(default) { remote.map { it.toEntity() } }   // only if large
        dao.replaceAll(entities)
    }
}
```

See [Room](09-room.md#4-daos) and [Networking](10-networking-retrofit.md#4-declaring-the-api-interface).

## 14. Bridging callbacks, futures and blocking code

### Callback -> suspend function: suspendCancellableCoroutine

For a callback API that delivers **one** result, wrap it in `suspendCancellableCoroutine`. Always:

1. resume exactly once (success **or** failure);
2. register `invokeOnCancellation` to cancel the underlying operation and release the listener.

```kotlin
import kotlin.coroutines.resume
import kotlin.coroutines.resumeWithException
import kotlinx.coroutines.suspendCancellableCoroutine

// A hypothetical SDK: client.fetch(id, callback) returns a cancellable handle.
suspend fun SdkClient.fetchSuspending(id: String): Item =
    suspendCancellableCoroutine { cont ->
        val request = fetch(id, object : SdkCallback<Item> {
            override fun onSuccess(result: Item) {
                cont.resume(result)
            }
            override fun onError(error: SdkException) {
                cont.resumeWithException(error)
            }
        })
        cont.invokeOnCancellation {
            request.cancel()           // may be called on any thread; keep it thread-safe and quick
        }
    }
```

- If the callback could fire more than once, or after cancellation, guard with `if (cont.isActive)`; resuming a completed continuation throws `IllegalStateException`.
- Use `suspendCancellableCoroutine`, not `suspendCoroutine`: the latter can't be cancelled, so a screen that leaves keeps waiting for a callback that may never come.
- For a **stream** of callbacks (location updates, connectivity, listeners), use `callbackFlow` with `awaitClose { unregister() }` instead ([06](06-kotlin-flow.md#callbackflow-wrap-a-callback-api)).
- Many Android APIs already have suspending wrappers: Google Play services `Task<T>.await()` (`org.jetbrains.kotlinx:kotlinx-coroutines-play-services`), `ListenableFuture.await()` (below), `withFrameNanos`/`awaitFrame` for frames. Check the library's `-ktx` artifact before writing your own.

### Futures

| You have | Suspend on it with | Artifact |
|---|---|---|
| `CompletableFuture<T>` / `CompletionStage<T>` (API 24+) | `future.await()` | `kotlinx-coroutines-core` (`kotlinx.coroutines.future`) |
| Guava/AndroidX `ListenableFuture<T>` (CameraX, WorkManager, Media3) | `future.await()` | `androidx.concurrent:concurrent-futures-ktx` or `kotlinx-coroutines-guava` |
| Play services `Task<T>` | `task.await()` | `kotlinx-coroutines-play-services` |
| A plain `java.util.concurrent.Future<T>` | `runInterruptible(Dispatchers.IO) { future.get() }` (it has no completion callback) | core |

Add any extra artifact to the version catalog the usual way ([01](01-project-setup.md#3-the-version-catalog-gradlelibsversionstoml)). The `await()` extensions cancel the future if the coroutine is cancelled.

Don't hand-roll these bridges: `whenComplete` exists only on `CompletableFuture`, not on `Future`, and spawning an executor per call to block on `get()` leaks threads.

Going the other way, to hand a suspend result to Java code that expects a future:

```kotlin
fun loadUserAsync(id: Long): CompletableFuture<User> =
    appScope.future { repository.getUser(id) }       // kotlinx.coroutines.future.future
```

### Blocking code from coroutines

Use `withContext(io)` for blocking I/O, `runInterruptible(io)` when the call responds to interruption (so cancellation stops it), `executor.asCoroutineDispatcher()` when a library owns its threads, and `Dispatchers.IO.limitedParallelism(n)` to cap concurrent calls into a fragile library ([sections 6](#6-dispatchers) and [8](#8-cancellation)).

### Coroutines from blocking code

- **App code**: start coroutines from a scope (`viewModelScope.launch`); never call `runBlocking` on the main thread.
- **Synchronous callbacks on a background thread** that must return a value (OkHttp `Authenticator`/`Interceptor`, a `ContentProvider` query, a test `main`): `runBlocking { }` is an accepted bridge, kept small. Prefer a synchronous API if the library offers one (Retrofit `Call.execute()`), see [Networking, section 7](10-networking-retrofit.md#7-authentication-and-token-refresh).
- **Java callers**: expose a callback or future API (`scope.future { }`) rather than a `suspend` function (Java sees a `suspend fun` as a method taking a `Continuation`, which is unusable by hand).
- **BroadcastReceiver**: `goAsync()` plus an application scope, finishing the `PendingResult` in `finally` ([08](08-hilt.md#9-dispatchers-and-an-application-coroutinescope), [11](11-services-background-work.md)).

## 15. Practical patterns

### Parallel decomposition

Use `coroutineScope` + `async` when calls are independent; keep sequential code sequential when one depends on another.

```kotlin
suspend fun loadOrderScreen(orderId: Long): OrderScreen = coroutineScope {
    val order = api.getOrder(orderId)                         // needed by the next calls: sequential
    val customer = async { api.getCustomer(order.customerId) }
    val items = async { api.getItems(order.itemIds) }
    OrderScreen(order, customer.await(), items.await())       // the two in parallel
}
```

### Limiting concurrency with a Semaphore

Launching 500 requests at once floods the network and the server. Limit how many run concurrently:

```kotlin
suspend fun downloadAll(urls: List<String>, maxParallel: Int = 4): List<ByteArray> = coroutineScope {
    val permits = Semaphore(maxParallel)                      // kotlinx.coroutines.sync.Semaphore
    urls.map { url ->
        async { permits.withPermit { downloader.download(url) } }
    }.awaitAll()
}
```

Coroutines are cheap, so creating 500 waiting `async`s is fine; only 4 run at a time. For a stream of inputs use `flatMapMerge(concurrency = 4)` ([06](06-kotlin-flow.md#9-flattening-flows)).

### Rate limiting (spacing calls in time)

```kotlin
/** At most one call start every [minInterval]; callers queue fairly on the Mutex. */
class Pacer(
    private val minInterval: Duration,
    private val timeSource: TimeSource = TimeSource.Monotonic,
) {
    private val mutex = Mutex()
    private var nextSlot: TimeMark? = null

    suspend fun <T> paced(block: suspend () -> T): T {
        mutex.withLock {
            val wait = nextSlot?.let { -it.elapsedNow() } ?: Duration.ZERO    // negative elapsed = still in the future
            if (wait.isPositive()) delay(wait)
            nextSlot = timeSource.markNow() + minInterval
        }
        return block()                                                         // the call itself runs outside the lock
    }
}
```

In tests, pass `testScheduler.timeSource` so the pacer follows virtual time.

### Per-call and overall timeouts

```kotlin
suspend fun search(query: String): SearchResults = withTimeout(8.seconds) {       // whole operation
    coroutineScope {
        val local = async { dao.search(query) }
        val remote = async { withTimeoutOrNull(3.seconds) { api.search(query) } }  // optional part
        SearchResults(local.await(), remote.await().orEmpty())
    }
}
```

### Debounce and throttle with a Job

When input comes from plain function calls (not a Flow), keep a reference to the last job:

```kotlin
class SearchViewModel @Inject constructor(private val repository: SearchRepository) : ViewModel() {
    private var searchJob: Job? = null
    private var refreshJob: Job? = null

    // Debounce / latest wins: cancel the previous search, wait for a pause in typing.
    fun onQueryChanged(query: String) {
        searchJob?.cancel()
        searchJob = viewModelScope.launch {
            delay(300.milliseconds)
            val results = repository.search(query)
            _uiState.update { it.copy(results = results) }
        }
    }

    // Throttle / first wins: ignore new requests while one is running.
    fun onRefreshClicked() {
        if (refreshJob?.isActive == true) return
        refreshJob = viewModelScope.launch { repository.refresh() }
    }
}
```

If the input is already a `StateFlow` (a text field's query), the Flow version is shorter: `query.debounce(300).flatMapLatest { repository.search(it) }` ([06](06-kotlin-flow.md#debounce-and-sample)). Don't write your own operators named `debounce` or `retry`: a hand-written "debounce" that drops values arriving too soon is really a throttle, and it shadows the real operator.

### Polling

```kotlin
// As a Flow: polls only while collected (stateIn WhileSubscribed / repeatOnLifecycle stop it)
fun observeJobStatus(id: String, every: Duration = 5.seconds): Flow<JobStatus> = flow {
    while (true) {
        emit(api.getStatus(id))
        delay(every)                                   // cancellation point
    }
}.distinctUntilChanged()

// As a loop in a scope you own
fun startPolling(): Job = viewModelScope.launch {
    while (isActive) {
        runCatchingNonCancellation { repository.refresh() }
        delay(30.seconds)
    }
}
```

Polling every few seconds in the foreground is fine; periodic background refresh belongs to WorkManager (minimum interval 15 minutes) or push messages.

### Single-flight: deduplicate concurrent requests

Several screens ask for the same resource at the same time; only one request should go out and everyone gets its result:

```kotlin
class SingleFlight<K : Any, V>(
    private val scope: CoroutineScope,     // app scope (never cancelled): the shared call survives one caller's cancellation
) {
    private val inFlight = ConcurrentHashMap<K, Deferred<V>>()

    suspend fun run(key: K, block: suspend () -> V): V {
        val deferred = inFlight.computeIfAbsent(key) {
            scope.async(start = CoroutineStart.LAZY) { block() }.also { d ->
                d.invokeOnCompletion { inFlight.remove(key, d) }      // next call after completion starts fresh
            }
        }
        return deferred.await()                                     // starts the lazy job on first await
    }
}

class UserRepository @Inject constructor(
    private val api: UserApi,
    @ApplicationScope appScope: CoroutineScope,
) {
    private val singleFlight = SingleFlight<Long, User>(appScope)
    suspend fun getUser(id: Long): User = singleFlight.run(id) { api.getUser(id) }
}
```

- `LAZY` makes sure the coroutine doesn't start (and can't complete) inside `computeIfAbsent`.
- If one caller is cancelled, its `await()` throws but the shared request continues for the others; that's why the work runs in the app scope (whose `SupervisorJob` also means a failure reaches only the awaiters, not a crash: `async` failures go to `await()`).
- For a token refresh, a `Mutex` plus "check again inside the lock" (section 10) is simpler.

### Beyond Android

The same tools cover server-style patterns too: aggregating several backend services is parallel decomposition with partial failure (section 9); a connection pool is a `Semaphore` plus a guarded queue; a fixed-rate loop is `while (isActive) { tick(); delay(frame) }`.

## 16. Testing coroutines

Local unit tests (`src/test`) use `kotlinx-coroutines-test` (`libs.kotlinx.coroutines.test`) and, for flows, Turbine (`libs.turbine`). Several of the APIs below (`advanceTimeBy`, `currentTime`, `Dispatchers.setMain`...) carry `@ExperimentalCoroutinesApi`; opt in at class level with `@OptIn(ExperimentalCoroutinesApi::class)`.

### runTest and virtual time

`runTest { }` runs the test body in a `TestScope` driven by a `TestCoroutineScheduler` with a **virtual clock**: `delay` doesn't wait in real time, it advances the clock. A test with `delay(10.minutes)` finishes in milliseconds. At the end, `runTest` runs all remaining scheduled work and **fails the test** if a coroutine launched in it threw an uncaught exception.

```kotlin
class RetryTest {
    @Test
    fun retriesThreeTimesWithBackoff() = runTest {
        var calls = 0
        val result = retry(times = 3, initialDelay = 100.milliseconds) {
            calls++
            if (calls < 3) throw IOException("flaky") else "ok"
        }
        assertEquals("ok", result)
        assertEquals(3, calls)
        assertEquals(300, currentTime)            // 100 ms + 200 ms of virtual time
    }
}
```

| API (on `TestScope` / `testScheduler`) | Effect |
|---|---|
| `currentTime` | Current virtual time in ms |
| `advanceTimeBy(ms)` | Run tasks scheduled **before** now + ms, then set the clock to now + ms |
| `runCurrent()` | Run tasks scheduled at the current time (use after `advanceTimeBy` to include tasks at exactly that instant) |
| `advanceUntilIdle()` | Run everything until no tasks remain (careful with infinite loops: they never idle; use `backgroundScope`) |
| `testScheduler.timeSource` | A `TimeSource` following virtual time, for code that measures durations |

`runTest` also has a real-time timeout for hung tests (60 s by default in recent versions, configurable with `runTest(timeout = ...)`). Unlike `runBlocking`, `runTest` must be the test function's body, and you shouldn't nest it.

### StandardTestDispatcher vs UnconfinedTestDispatcher

| | `StandardTestDispatcher` (the default of `runTest`) | `UnconfinedTestDispatcher` |
|---|---|---|
| New coroutines | **Queued**: they run when the test thread yields (`advanceUntilIdle`, `runCurrent`, `join`, a `delay` in the test body) | Start **eagerly**, running until their first suspension |
| Order | Predictable, like a real single-thread dispatcher | Can differ from production ordering |
| Typical use | Most tests; checking intermediate states precisely | `Dispatchers.setMain` for ViewModel tests; collectors that must be active before the test emits |

```kotlin
@Test
fun standardQueuesLaunch() = runTest {
    var started = false
    launch { started = true }
    assertFalse(started)              // not run yet
    runCurrent()
    assertTrue(started)
}

@Test
fun unconfinedStartsEagerly() = runTest(UnconfinedTestDispatcher()) {
    var started = false
    launch { started = true }
    assertTrue(started)
}
```

**All test dispatchers in one test must share one scheduler**, otherwise they have separate clocks. Pass `testScheduler` when creating them inside `runTest`. If `Dispatchers.Main` was replaced with a test dispatcher, `runTest` and newly created test dispatchers pick up its scheduler automatically.

### Injecting test dispatchers

Classes that receive their dispatcher ([section 6](#6-dispatchers)) are easy to test: pass a test dispatcher on the test's scheduler.

```kotlin
@Test
fun export_writesAllTitles() = runTest {
    val exporter = NotesFileExporter(io = StandardTestDispatcher(testScheduler))
    val file = tempFolder.newFile()
    exporter.export(listOf(Note(1, "A"), Note(2, "B")), file)
    assertEquals(listOf("A", "B"), file.readLines())
}
```

If a class hard-codes `Dispatchers.IO`, its code runs on real threads, outside the virtual clock: delays there take real time and the test becomes slow or flaky. That's the practical reason for injecting dispatchers.

### Dispatchers.Main and ViewModels

`viewModelScope` uses `Dispatchers.Main`, which doesn't exist in local tests. Install a test dispatcher as Main with `Dispatchers.setMain(...)` before the test and `Dispatchers.resetMain()` after; the JUnit `MainDispatcherRule` that does this is in [05, section 13](05-viewmodel-ui-state.md#13-unit-testing-viewmodels).

```kotlin
class NoteEditorViewModelTest {
    @get:Rule val mainDispatcherRule = MainDispatcherRule()     // UnconfinedTestDispatcher as Main

    @Test
    fun save_showsProgressThenSaved() = runTest {
        val repository = FakeNotesRepository(saveDelay = 1.seconds)
        val viewModel = NoteEditorViewModel(repository)

        viewModel.save()                                      // runs until the repository's delay
        assertTrue(viewModel.uiState.value.isSaving)

        advanceUntilIdle()                                    // same scheduler as Main: the delay elapses
        assertFalse(viewModel.uiState.value.isSaving)
        assertTrue(viewModel.uiState.value.saved)
    }
}
```

Instrumented tests run on a device where `Dispatchers.Main` is real; there you usually test UI behavior rather than timing.

### backgroundScope: never-ending coroutines

Coroutines that never complete (collectors of a `StateFlow`, tickers, polling loops) would make `runTest` hang at the end waiting for them. Launch them in `backgroundScope`, which is cancelled automatically when the test body finishes:

```kotlin
@Test
fun ticker_emitsEverySecond() = runTest {
    val values = mutableListOf<Int>()
    backgroundScope.launch(UnconfinedTestDispatcher(testScheduler)) {
        tickerFlow(period = 1.seconds).collect { values += it }
    }
    advanceTimeBy(3_500)
    assertEquals(listOf(0, 1, 2, 3), values)
}

// Emits 0 immediately, then 1, 2, ... every period; never completes.
fun tickerFlow(period: Duration): Flow<Int> = flow {
    var i = 0
    while (true) {
        emit(i++)
        delay(period)
    }
}
```

### Testing timeouts, cancellation and failures

```kotlin
@Test
fun slowServer_timesOutAfterThreeSeconds() = runTest {
    val api = FakeApi(responseDelay = 10.seconds)
    val result = withTimeoutOrNull(3.seconds) { api.search("kotlin") }
    assertNull(result)
    assertEquals(3_000, currentTime)                 // virtual time: the test is instant
}

@Test
fun cancellation_releasesResource() = runTest {
    val resource = FakeResource()
    val job = launch { streamFrom(resource) }        // suspends forever
    runCurrent()                                     // let it start
    job.cancelAndJoin()
    assertTrue(resource.isClosed)
}

@Test
fun refresh_propagatesNetworkError() = runTest {
    val repository = NotesRepository(
        api = FailingApi(IOException()),
        dao = FakeNoteDao(),
        default = StandardTestDispatcher(testScheduler),
    )
    assertFailsWith<IOException> { repository.refresh() }      // kotlin.test, works with suspend calls
}
```

### Flows: Turbine

For flows, collect with `toList()`/`first()` for finite ones, and use Turbine (`flow.test { awaitItem() ... }`) for hot or infinite ones. Examples are in [06, section 17](06-kotlin-flow.md#17-testing-flows).

### Fakes over mocks for suspend functions

Hand-written fakes (`class FakeNotesRepository : NotesRepository`) with configurable delays and failures read better than mocks and naturally use virtual time. If you use a mocking library, choose one with coroutine support (MockK's `coEvery`/`coVerify`); stubbing a `suspend` function through plain Mockito `when(...)` doesn't work reliably.

## 17. Debugging

### Name your coroutines

```kotlin
viewModelScope.launch(CoroutineName("refresh-notes")) { repository.refresh() }
```

The name appears in thread names in debug mode, in the debugger, and in `coroutineContext[CoroutineName]`.

### Debug mode

When the system property `kotlinx.coroutines.debug` is on (or JVM assertions are enabled with `-ea`, which Gradle does by default for unit tests):

- every coroutine gets an id, and the thread name shows it while it runs: `main @refresh-notes#12`;
- **stack-trace recovery** is enabled on the JVM: an exception rethrown across coroutines (from `await()`, `withContext`, `coroutineScope`) includes the frames of the caller side as well, separated by a `Coroutine boundary` marker.

On Android, enable it for debug builds before any coroutine starts:

```kotlin
class NotesApp : Application() {
    override fun onCreate() {
        if (BuildConfig.DEBUG) System.setProperty("kotlinx.coroutines.debug", "on")
        super.onCreate()
    }
}
```

It adds some overhead; keep it out of release builds.

### Logging thread and coroutine

```kotlin
fun log(message: String) = Log.d("Coroutines", "[${Thread.currentThread().name}] $message")
```

With debug mode on, this one line tells you which coroutine and which thread did what, which is usually enough to diagnose "ran on the wrong dispatcher" and ordering issues.

### The debugger

- Breakpoints work inside coroutines as in normal code; **Step Over** across a suspension point continues in the same coroutine.
- IntelliJ IDEA and Android Studio have a **Coroutines** view in the debugger that lists coroutines with their state, stack and context. It relies on the coroutine debug agent, so it works best for JVM processes (unit tests, plain Kotlin), see the kotlinlang.org "Debug coroutines" tutorial. For an app running on a device its support is limited; rely on names, logs and breakpoints there.
- `kotlinx-coroutines-debug` (`DebugProbes.install()`, `DebugProbes.dumpCoroutines()`) prints all live coroutines and where they're suspended. It's JVM-only: useful in unit tests to find a coroutine that never completes.

### Finding main-thread blocking

- `StrictMode` (`detectDiskReads()`, `detectDiskWrites()`, `detectNetwork()`) in debug builds flags blocking I/O on the main thread, which usually means a missing `withContext(io)`.
- The Android Studio CPU profiler (system trace) shows long main-thread slices and the worker threads (`DefaultDispatcher-worker-N`) that ran the rest.

## 18. Legacy you will still see

| Legacy | Use instead |
|---|---|
| `GlobalScope.launch { }` | A lifecycle scope (`viewModelScope`, `lifecycleScope`) or an injected `@ApplicationScope` scope |
| `runBlocking` in app code (often on the main thread) | `suspend` functions called from a scope; `runBlocking` only in `main`, and narrow background-thread bridges |
| `TestCoroutineDispatcher`, `TestCoroutineScope`, `runBlockingTest`, `pauseDispatcher()`/`resumeDispatcher()` | `runTest`, `StandardTestDispatcher`/`UnconfinedTestDispatcher`, `advanceUntilIdle()` (the old APIs were deprecated and then removed) |
| `CoroutineCallAdapterFactory` (Retrofit returning `Deferred<T>`) | Retrofit's built-in `suspend` functions |
| `actor { }` | `Mutex`, a `limitedParallelism(1)` dispatcher, or a `Channel` consumed by one coroutine you launch ([section 10](#10-shared-mutable-state)) |
| `BroadcastChannel`, `ConflatedBroadcastChannel` | `SharedFlow`, `StateFlow` ([06](06-kotlin-flow.md)) |
| `launchWhenStarted` / `launchWhenResumed` / `launchWhenCreated` | `repeatOnLifecycle`, `flowWithLifecycle`, `collectAsStateWithLifecycle` |
| `class MainActivity : AppCompatActivity(), CoroutineScope by MainScope()` | `lifecycleScope` |
| `newSingleThreadContext("x")` for confinement | `Dispatchers.Default.limitedParallelism(1)` |
| `kotlinx-coroutines-jdk8` artifact | Merged into `kotlinx-coroutines-core` (`kotlinx.coroutines.future`) |
| `suspendCoroutine` for callbacks | `suspendCancellableCoroutine` with `invokeOnCancellation` |
| `withContext(Dispatchers.IO) { dao.insert(x) }` around Room/Retrofit suspend calls | Call them directly: they're main-safe |
| `AsyncTask`, `Handler` + `Thread`, `Executors` with callbacks to the UI | Coroutines in `viewModelScope`; `AsyncTask` is deprecated |
| `liveData { }` builder, `LiveData` + `postValue` from threads | `StateFlow` ([06, section 16](06-kotlin-flow.md#16-livedata-legacy-and-migration)) |

## 19. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Catching `Exception`/`Throwable` or using `runCatching` around suspend calls | Cancelled coroutines keep running, update a dead screen, retry forever | Catch specific exceptions, rethrow `CancellationException`, use `runCatchingNonCancellation` ([section 8](#8-cancellation)) |
| Blocking calls inside coroutines (`Thread.sleep`, `future.get()`, file I/O on Main) | Jank, ANR, uncancellable work | `delay`, `withContext(io)`, `runInterruptible`, `await()` extensions |
| Wrapping Room/Retrofit `suspend` calls in `withContext(Dispatchers.IO)` | Noise; nothing breaks but it hides where real blocking happens | Call them directly; reserve `io` for your own blocking code |
| `try`/`catch` around `launch { }` or only around `await()` inside `coroutineScope` | Exception not caught; app crashes or scope fails anyway | Catch inside the coroutine, or around the whole `coroutineScope` ([section 9](#9-exception-handling)) |
| `launch(SupervisorJob())`, `launch(Job())`, `launch(NonCancellable)` | Coroutine detached from its scope: not cancelled with the screen, not supervised as intended | `supervisorScope { }`; `NonCancellable` only in `withContext` for cleanup |
| `CoroutineExceptionHandler` on a child coroutine or on `async` | Handler never called | Install it on the root `launch` or on the scope |
| `GlobalScope` or `CoroutineScope(...).launch` created inline | Leaks, work after the screen is gone, untestable | Lifecycle scopes or an injected application scope |
| A custom scope built with `Job()` instead of `SupervisorJob()` | After the first failure every later `launch` silently does nothing | `SupervisorJob()` plus a handler |
| Tight CPU loops without `ensureActive()`/`yield()` | `cancel()` has no effect until the loop ends | Check cancellation in the loop |
| Suspending in `finally` without `NonCancellable` | Cleanup throws `CancellationException` and doesn't run | `withContext(NonCancellable) { }` |
| `withTimeout` escaping at the top of a `launch` | Operation silently stops; nobody notices the timeout | `withTimeoutOrNull`, or catch `TimeoutCancellationException` |
| `synchronized`/`ReentrantLock` around suspension points; reentrant `Mutex` use | Compile error, wrong-thread unlock, deadlock | `Mutex.withLock`, non-reentrant by design; atomics; serial dispatcher |
| Forgetting `close()` on a hand-made channel, or closing it while producers still send | Consumers hang forever, or producers crash with `ClosedSendChannelException` | `produce { }`, `consumeEach`, cancel producers instead of closing under them |
| `async { }.await()` immediately, or `async` without `await` | Sequential code with overhead; lost results and exceptions | `withContext` or `launch` |
| `runBlocking` on the main thread | Freeze, ANR, deadlock with `Dispatchers.Main` | Launch in a scope |
| Collecting flows in `lifecycleScope.launch` without `repeatOnLifecycle` | Work continues in the background | `repeatOnLifecycle(STARTED)` / `collectAsStateWithLifecycle` |
| Hard-coded dispatchers in classes under test; never-ending coroutines in `runTest` | Slow or flaky tests; test hangs at the end | Inject dispatchers; `backgroundScope` |
| An older, slower response overwriting a newer one | Stale UI after quick input changes | Cancel the previous job (debounce pattern, [section 15](#15-practical-patterns)), or `flatMapLatest`/`collectLatest` |

## 20. Cheat sheet

```kotlin
// Start work from a non-suspending function
viewModelScope.launch { repository.refresh() }

// Main-safe suspend function doing blocking or CPU work
suspend fun read(file: File) = withContext(io) { file.readText() }
suspend fun parse(json: String) = withContext(default) { decode(json) }

// Parallel decomposition: all or nothing
suspend fun load() = coroutineScope {
    val a = async { api.a() }; val b = async { api.b() }
    Result(a.await(), b.await())
}
ids.map { async { api.get(it) } }.awaitAll()            // inside coroutineScope

// Independent children
supervisorScope { launch { optionalA() }; launch { optionalB() } }

// Timeouts
withTimeout(5.seconds) { op() }                          // throws TimeoutCancellationException
withTimeoutOrNull(5.seconds) { op() } ?: fallback

// Cancellation
job.cancel(); job.cancelAndJoin(); scope.coroutineContext.cancelChildren()
ensureActive(); yield(); runInterruptible(io) { blockingCall() }
try { work() } finally { withContext(NonCancellable) { suspendCleanup() } }
catch (e: CancellationException) { throw e }             // always first when catching broadly

// Errors
val handler = CoroutineExceptionHandler { _, e -> log(e) }   // roots only
val appScope = CoroutineScope(SupervisorJob() + Dispatchers.Default + handler)

// Shared state
mutex.withLock { /* may suspend */ }
semaphore.withPermit { /* at most N at once */ }
val serial = Dispatchers.Default.limitedParallelism(1)

// Callback -> suspend
suspendCancellableCoroutine { cont -> /* cont.resume / resumeWithException; cont.invokeOnCancellation { } */ }

// Futures
completableFuture.await(); listenableFuture.await(); task.await()

// Tests
@Test fun t() = runTest { advanceTimeBy(1_000); runCurrent(); advanceUntilIdle(); currentTime }
StandardTestDispatcher(testScheduler); UnconfinedTestDispatcher(testScheduler)
Dispatchers.setMain(dispatcher); Dispatchers.resetMain()   // MainDispatcherRule (05)
backgroundScope.launch { infiniteCollector() }
```

| Question | Answer |
|---|---|
| Need a result? | `async`/`await` in `coroutineScope` (parallel) or just call the suspend function (sequential) |
| Need another thread for a block? | `withContext(dispatcher)` |
| Blocking I/O / CPU work? | `io` / `default`, injected |
| Should one failure cancel the others? | Yes: `coroutineScope`. No: `supervisorScope` / `SupervisorJob` |
| Where do I catch? | Inside the coroutine, around the call that throws |
| Work must outlive the screen? | `@ApplicationScope` scope; must survive process death: WorkManager |
| Shared mutable state? | Immutable + `StateFlow.update`, atomics, `Mutex`, `limitedParallelism(1)` |
| Stream of values? | `Flow` ([06](06-kotlin-flow.md)); queue between coroutines: `Channel` |

## 21. Official references

- Coroutines overview: https://kotlinlang.org/docs/coroutines-overview.html
- Coroutines basics: https://kotlinlang.org/docs/coroutines-basics.html
- Composing suspending functions: https://kotlinlang.org/docs/composing-suspending-functions.html
- Coroutine context and dispatchers: https://kotlinlang.org/docs/coroutine-context-and-dispatchers.html
- Cancellation and timeouts: https://kotlinlang.org/docs/cancellation-and-timeouts.html
- Coroutine exceptions handling: https://kotlinlang.org/docs/exception-handling.html
- Shared mutable state and concurrency: https://kotlinlang.org/docs/shared-mutable-state-and-concurrency.html
- Channels: https://kotlinlang.org/docs/channels.html
- Select expression: https://kotlinlang.org/docs/select-expression.html
- Debug coroutines using IntelliJ IDEA: https://kotlinlang.org/docs/debug-coroutines-with-idea.html
- kotlinx.coroutines API reference: https://kotlinlang.org/api/kotlinx.coroutines/
- kotlinx-coroutines-test API: https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/
- Kotlin coroutines on Android: https://developer.android.com/kotlin/coroutines
- Improve app performance with Kotlin coroutines: https://developer.android.com/kotlin/coroutines/coroutines-adv
- Best practices for coroutines in Android: https://developer.android.com/kotlin/coroutines/coroutines-best-practices
- Testing Kotlin coroutines on Android: https://developer.android.com/kotlin/coroutines/test
- Use Kotlin coroutines with lifecycle-aware components: https://developer.android.com/topic/libraries/architecture/coroutines
