# Kotlin Flow

Kotlin Flow from the basics to an Android architecture: builders, operators, context, buffering, combining, error handling, hot flows (`StateFlow`, `SharedFlow`, `Channel`), `stateIn`/`shareIn`, lifecycle-aware collection, repository patterns and testing.
Read it when a value changes over time (database queries, user input, sensors, connectivity) or when building the data layer of a screen. Coroutine fundamentals (scopes, dispatchers, structured concurrency) are in [Kotlin coroutines](12-kotlin-coroutines.md); this file covers only what Flow needs. How ViewModels expose flows to the UI is in [ViewModel and UI state](05-viewmodel-ui-state.md).

## Table of contents

1. [What a Flow is](#1-what-a-flow-is)
2. [Flow builders](#2-flow-builders)
3. [Flows are cold](#3-flows-are-cold)
4. [Intermediate operators](#4-intermediate-operators)
5. [Terminal operators](#5-terminal-operators)
6. [Context and flowOn](#6-context-and-flowon)
7. [Buffering, conflation and collectLatest](#7-buffering-conflation-and-collectlatest)
8. [Combining flows](#8-combining-flows)
9. [Flattening flows](#9-flattening-flows)
10. [Exception handling](#10-exception-handling)
11. [Cancellation](#11-cancellation)
12. [Hot flows: StateFlow, SharedFlow and Channel](#12-hot-flows-stateflow-sharedflow-and-channel)
13. [stateIn, shareIn and SharingStarted](#13-statein-sharein-and-sharingstarted)
14. [Collecting flows on Android](#14-collecting-flows-on-android)
15. [Repository layer patterns](#15-repository-layer-patterns)
16. [LiveData (legacy) and migration](#16-livedata-legacy-and-migration)
17. [Testing flows](#17-testing-flows)
18. [Common pitfalls](#18-common-pitfalls)
19. [Cheat sheet](#19-cheat-sheet)
20. [Official references](#20-official-references)

---

## 1. What a Flow is

A `Flow<T>` is an asynchronous stream that **sequentially** emits zero or more values and then completes normally or with an exception. It's built on coroutines: emitting and collecting are suspending operations.

Three roles:

```
 producer ──emit──► intermediate operators ──► consumer (collect)
 (Room, network,     (map, filter, combine...)   (ViewModel, UI)
  user input)
```

| Return type | Use for |
|---|---|
| `suspend fun load(): T` | One value, one time (a network call, a single DB read, a write) |
| `fun observe(): Flow<T>` | Values over time (DB query that updates, user input, location, connectivity) |
| `StateFlow<T>` | Observable **state** with a current value (UI state) |
| `SharedFlow<T>` / `Channel` | Broadcasts or events |

Imports used throughout: `kotlinx.coroutines.flow.*` and `kotlinx.coroutines.*`. Small examples below use `runBlocking` or `suspend fun main()` so they run as plain Kotlin; on Android you collect inside `viewModelScope`, `lifecycleScope` or Compose.

## 2. Flow builders

### flow { }

The basic builder. The block runs **each time** the flow is collected; `emit` suspends until the collector has processed the value.

```kotlin
fun simpleFlow(): Flow<Int> = flow {
    for (i in 1..3) {
        delay(100)   // simulate async work
        emit(i)
    }
}

fun main() = runBlocking {
    simpleFlow().collect { value -> println("Received: $value") }
}
```

```
Received: 1
Received: 2
Received: 3
```

Rule: inside `flow { }` you may only `emit` from the builder's own coroutine. Calling `emit` from `launch`, or from another dispatcher via `withContext`, throws `IllegalStateException` ("Flow invariant is violated"). For concurrent emission use `channelFlow`; to change dispatcher use `flowOn` ([section 6](#6-context-and-flowon)).

### flowOf, asFlow, emptyFlow

```kotlin
fun main() = runBlocking {
    flowOf(1, 2, 3).collect { println("flowOf: $it") }
    listOf("A", "B").asFlow().collect { println("asFlow: $it") }
    (1..3).asFlow().collect { println("range: $it") }
    emptyFlow<Int>().collect { println("never printed") }
}
```

```
flowOf: 1
flowOf: 2
flowOf: 3
asFlow: A
asFlow: B
range: 1
range: 2
range: 3
```

`suspend` lambdas convert too: `::loadUser.asFlow()` emits the single result.

### callbackFlow: wrap a callback API

For listener-based APIs (location, connectivity, sensors, Firebase listeners). The producer runs in a coroutine with a channel behind it; `trySend` is safe to call from any thread; `awaitClose` keeps the flow alive and **must** unregister the listener.

```kotlin
import android.net.ConnectivityManager
import android.net.Network
import android.net.NetworkCapabilities
import android.net.NetworkRequest
import kotlinx.coroutines.channels.awaitClose
import kotlinx.coroutines.flow.callbackFlow
import kotlinx.coroutines.flow.conflate
import kotlinx.coroutines.flow.distinctUntilChanged

class ConnectivityNetworkMonitor(context: Context) : NetworkMonitor {
    private val connectivityManager = context.getSystemService(ConnectivityManager::class.java)

    override val isOnline: Flow<Boolean> = callbackFlow {
        val callback = object : ConnectivityManager.NetworkCallback() {
            private val networks = mutableSetOf<Network>()

            override fun onAvailable(network: Network) {
                networks += network
                trySend(true)
            }

            override fun onLost(network: Network) {
                networks -= network
                trySend(networks.isNotEmpty())
            }
        }

        val request = NetworkRequest.Builder()
            .addCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET)
            .build()
        connectivityManager.registerNetworkCallback(request, callback)

        // Initial value
        trySend(connectivityManager.activeNetwork != null)

        // Suspends until the collector cancels; then unregister. Forgetting awaitClose
        // throws IllegalStateException; forgetting to unregister leaks the callback.
        awaitClose { connectivityManager.unregisterNetworkCallback(callback) }
    }
        .conflate()               // only the latest connectivity value matters
        .distinctUntilChanged()
}

interface NetworkMonitor {
    val isOnline: Flow<Boolean>
}
```

`trySend` returns a result instead of suspending (it fails only if the buffer is full or the channel closed). Use `send` from a coroutine inside the block if you want to suspend. To end the flow from the producer side call `close()` (or `close(exception)`).

Requires the `ACCESS_NETWORK_STATE` permission.

### channelFlow: emit concurrently

Use it when the producer launches several coroutines that each emit:

```kotlin
fun loadAllPages(api: ArticleApi, pages: List<Int>): Flow<List<Article>> = channelFlow {
    for (page in pages) {
        launch {                         // concurrent: results arrive in completion order
            send(api.getArticles(page))
        }
    }
}
```

`channelFlow` completes when all its child coroutines finish. Unlike `callbackFlow`, it doesn't require `awaitClose`.

| Builder | Use for |
|---|---|
| `flow { }` | Sequential producer (the default) |
| `flowOf`, `asFlow` | Fixed values, collections, ranges |
| `callbackFlow { }` | Wrapping listener/callback APIs (`awaitClose` required) |
| `channelFlow { }` | Concurrent emission from several coroutines |
| `MutableStateFlow` / `MutableSharedFlow` | Hot flows you push to imperatively ([section 12](#12-hot-flows-stateflow-sharedflow-and-channel)) |

## 3. Flows are cold

A cold flow doesn't produce anything until it's collected, and every collector gets its **own** independent execution of the producer.

```kotlin
fun main() = runBlocking {
    val numbers = flow {
        println("Flow started")
        for (i in 1..3) emit(i)
    }

    println("Before collection")
    numbers.collect { println("Collected: $it") }
    println("After collection")

    println("\nCollecting again:")
    numbers.collect { println("Collected: $it") }
}
```

```
Before collection
Flow started
Collected: 1
Collected: 2
Collected: 3
After collection

Collecting again:
Flow started
Collected: 1
Collected: 2
Collected: 3
```

Consequences:

- Declaring a flow (and chaining operators) does no work. Collect it, or nothing happens.
- Two collectors of a cold flow that hits the network make **two** network calls. To share one execution between collectors, turn it hot with `stateIn`/`shareIn` ([section 13](#13-statein-sharein-and-sharingstarted)).
- `collect` suspends until the flow completes. An infinite flow (Room query, `StateFlow`) never completes, so code after `collect` in the same coroutine never runs. Launch separate coroutines for separate collections.

## 4. Intermediate operators

Intermediate operators return a new `Flow` and are **cold** too: they only set up the pipeline. Lambdas can call suspend functions.

### map, filter, mapNotNull, filterIsInstance, transform

```kotlin
fun main() = runBlocking {
    (1..3).asFlow().map { it * it }.collect { println("map: $it") }
    (1..5).asFlow().filter { it % 2 == 0 }.collect { println("filter: $it") }
    flowOf("1", "x", "3").mapNotNull { it.toIntOrNull() }.collect { println("mapNotNull: $it") }

    // transform: emit any number of values (0, 1 or many) per input
    (1..3).asFlow()
        .transform { value ->
            emit("String: $value")
            emit(value * 2)
        }
        .collect { println("transform: $it") }
}
```

```
map: 1
map: 4
map: 9
filter: 2
filter: 4
mapNotNull: 1
mapNotNull: 3
transform: String: 1
transform: 2
transform: String: 2
transform: 4
transform: String: 3
transform: 6
```

`filterIsInstance<T>()` filters by type; `filterNotNull()` drops nulls.

### take, takeWhile, drop

```kotlin
fun main() = runBlocking {
    val numbers = (1..10).asFlow()
    println(numbers.take(3).toList())               // [1, 2, 3]
    println(numbers.takeWhile { it < 5 }.toList())  // [1, 2, 3, 4]
    println(numbers.drop(7).toList())               // [8, 9, 10]
}
```

`take` cancels the upstream once it has enough values (it throws an internal `AbortFlowException`, which is why code after `emit` in the producer doesn't run). Great for "first N" or for testing infinite flows.

### onEach, onStart, onCompletion, onEmpty

Side effects without changing values:

```kotlin
repository.observeArticles()
    .onStart { emit(emptyList()) }                      // emit an initial value before upstream
    .onEach { articles -> analytics.log("loaded ${articles.size}") }
    .onEmpty { emit(emptyList()) }                      // upstream completed without emitting
    .onCompletion { cause -> println("done, cause = $cause") }
```

### distinctUntilChanged

Drops consecutive duplicates (by `equals`, or by a key):

```kotlin
flowOf(1, 1, 2, 2, 1, 3).distinctUntilChanged().toList()        // [1, 2, 1, 3]
usersFlow.distinctUntilChangedBy { it.id }
```

`StateFlow` already behaves this way; applying it on a `StateFlow` is a no-op (and the IDE says so).

### debounce and sample

Both are time-based rate limiters. They're marked `@FlowPreview`, so opt in: `@OptIn(FlowPreview::class)`.

```kotlin
@OptIn(FlowPreview::class)
fun main() = runBlocking {
    // debounce: emit a value only after `timeout` ms with no newer value
    flow {
        emit(1); delay(90)
        emit(2); delay(90)
        emit(3); delay(1010)
        emit(4); delay(1010)
        emit(5)
    }.debounce(1000).collect { print("$it ") }       // 3 4 5
    println()

    // sample: emit the latest value once per period
    flow {
        repeat(10) {
            emit(it)
            delay(110)
        }
    }.sample(200).collect { print("$it ") }           // 1 3 5 7 9
}
```

| Operator | Emits | Typical use |
|---|---|---|
| `debounce(ms)` | The last value after input pauses for `ms` | Search-as-you-type |
| `sample(ms)` | The latest value once per period | Throttling sensor/progress updates to the UI |

The last value of a completing flow is always emitted by `debounce`, which is why `5` appears.

### scan, runningFold, runningReduce

Accumulate state over time and emit every intermediate result (unlike `fold`/`reduce`, which are terminal and return only the final value):

```kotlin
fun main() = runBlocking {
    println((1..4).asFlow().scan(0) { acc, v -> acc + v }.toList())        // [0, 1, 3, 6, 10]
    println((1..4).asFlow().runningFold(0) { acc, v -> acc + v }.toList()) // same as scan
    println((1..4).asFlow().runningReduce { acc, v -> acc + v }.toList())  // [1, 3, 6, 10]
}
```

`scan` is handy for reducers: `actions.scan(initialState) { state, action -> reduce(state, action) }`.

### withIndex, chunked

`withIndex()` wraps values in `IndexedValue(index, value)`. Newer coroutines versions also offer `chunked(size)` to batch values.

## 5. Terminal operators

Terminal operators are **suspending** functions that start the collection and return when it completes (or as soon as they have what they need).

```kotlin
fun main() = runBlocking {
    val numbers = (1..5).asFlow()

    numbers.collect { print("$it ") }                          // 1 2 3 4 5
    println()
    println("toList: ${numbers.toList()}")                      // [1, 2, 3, 4, 5]
    println("toSet: ${numbers.toSet()}")                        // [1, 2, 3, 4, 5]
    println("first: ${numbers.first()}")                        // 1
    println("first even: ${numbers.first { it % 2 == 0 }}")    // 2
    println("firstOrNull >9: ${numbers.firstOrNull { it > 9 }}") // null
    println("last: ${numbers.last()}")                          // 5
    println("count: ${numbers.count()}")                        // 5
    println("reduce: ${numbers.reduce { acc, v -> acc + v }}")  // 15
    println("fold: ${numbers.fold(1) { acc, v -> acc * v }}")   // 120
    println("single: ${flowOf(42).single()}")                   // 42 (throws if 0 or >1 values)
}
```

| Operator | Returns | Note |
|---|---|---|
| `collect { }` | `Unit` when the flow completes | The basic one |
| `collectLatest { }` | `Unit` | Cancels the previous block when a new value arrives ([section 7](#7-buffering-conflation-and-collectlatest)) |
| `first()`, `firstOrNull()` | The first (matching) value | Cancels the upstream afterwards; ideal for "current value of an infinite flow" |
| `single()`, `singleOrNull()` | The only value | Throws/null if not exactly one |
| `toList()`, `toSet()` | All values | Never returns for infinite flows |
| `reduce`, `fold` | Accumulated result | Final value only |
| `launchIn(scope)` | `Job` | Shorthand for `scope.launch { flow.collect() }` |

`launchIn` pairs with `onEach`, and keeps the call chain flat:

```kotlin
searchQueries
    .onEach { query -> println("query: $query") }
    .catch { e -> println("error: $e") }
    .launchIn(viewModelScope)
```

## 6. Context and flowOn

### Context preservation

A flow runs in the coroutine context of the **collector**. The producer doesn't choose its own thread:

```kotlin
fun simpleFlow(): Flow<Int> = flow {
    println("Flow started in: ${Thread.currentThread().name}")
    for (i in 1..3) emit(i)
}

fun main() = runBlocking {
    simpleFlow().collect { println("Collected $it in: ${Thread.currentThread().name}") }
}
```

```
Flow started in: main
Collected 1 in: main
Collected 2 in: main
Collected 3 in: main
```

### Don't use withContext around emit

This is a mistake and crashes at runtime:

```kotlin
// WRONG: java.lang.IllegalStateException: Flow invariant is violated
fun wrong(): Flow<Int> = flow {
    withContext(Dispatchers.IO) {
        emit(readValueFromDisk())
    }
}
```

`withContext` for a computation that *doesn't* emit is fine (`val v = withContext(Dispatchers.IO) { readValueFromDisk() }; emit(v)`), but the idiomatic tool is `flowOn`.

### flowOn

`flowOn(dispatcher)` changes the context of everything **upstream** of it. The collector keeps its own context.

```kotlin
fun main() = runBlocking {
    flow {
        println("Emitting in: ${Thread.currentThread().name}")
        emit(1)
        emit(2)
    }
        .map { it * 10 }                   // also runs on Default (upstream of flowOn)
        .flowOn(Dispatchers.Default)
        .collect { println("Collected $it in: ${Thread.currentThread().name}") }
}
```

```
Emitting in: DefaultDispatcher-worker-1
Collected 10 in: main
Collected 20 in: main
```

Details:

- Only operators **above** `flowOn` are affected. Several `flowOn` calls each apply to their own upstream segment.
- `flowOn` introduces a buffer between the two contexts (producer and collector run in different coroutines), so emission can run ahead of collection.
- In repositories, put `flowOn(ioDispatcher)` at the end of the data pipeline, so callers (ViewModels) can collect from the main thread safely. That's what "main-safe" means.
- Room's `Flow` queries and Retrofit `suspend` functions are already main-safe; `flowOn` is for your own blocking work (file IO, parsing big payloads, CPU-heavy mapping).
- Inject the dispatcher (`@IoDispatcher ioDispatcher: CoroutineDispatcher`) instead of hardcoding `Dispatchers.IO`, so tests can replace it ([08](08-hilt.md)).

## 7. Buffering, conflation and collectLatest

By default producer and collector run **sequentially** in one coroutine: each `emit` waits until the collector finishes processing. When both are slow, total time adds up.

### buffer

Runs the producer in a separate coroutine and queues emitted values, so producing and collecting overlap:

```kotlin
fun main() = runBlocking {
    val time = measureTimeMillis {
        flow {
            for (i in 1..3) {
                delay(100)            // producing takes 100 ms
                emit(i)
            }
        }
            .buffer()
            .collect { value ->
                delay(300)            // processing takes 300 ms
                println("Processed: $value")
            }
    }
    println("Total time: $time ms")
}
```

```
Processed: 1
Processed: 2
Processed: 3
Total time: ~1000 ms   (without buffer: ~1200 ms)
```

`measureTimeMillis` is in `kotlin.system`. `buffer(capacity, onBufferOverflow)` lets you choose the size and what happens when it's full (`SUSPEND`, `DROP_OLDEST`, `DROP_LATEST`).

### conflate

Keeps only the **latest** value when the collector is slow; intermediate values are dropped:

```kotlin
fun main() = runBlocking {
    flow {
        for (i in 1..5) {
            delay(100)
            emit(i)
        }
    }
        .conflate()
        .collect { value ->
            delay(300)
            println("Collected: $value")
        }
}
```

```
Collected: 1
Collected: 3   (or 4: whichever is latest when the collector becomes free)
Collected: 5
```

Use it when only the most recent value matters (progress, location, connectivity). It's equivalent to `buffer(CONFLATED)`.

### collectLatest (and mapLatest)

When a new value arrives, the **previous processing is cancelled** and restarted with the new value:

```kotlin
fun main() = runBlocking {
    flow {
        for (i in 1..5) {
            delay(100)
            emit(i)
        }
    }.collectLatest { value ->
        println("Collecting $value")
        delay(300)
        println("Completed $value")
    }
}
```

```
Collecting 1
Collecting 2
Collecting 3
Collecting 4
Collecting 5
Completed 5
```

| Strategy | Slow collector gets | Use for |
|---|---|---|
| Default (no buffer) | Every value; producer waits | Simple pipelines; when backpressure is desired |
| `buffer()` | Every value; producer runs ahead | Independent producer and consumer work |
| `conflate()` | Latest value; intermediate ones skipped, in-progress work finishes | State-like values |
| `collectLatest {}` / `mapLatest {}` | Latest value; in-progress work **cancelled** | Work that becomes useless when a newer value arrives (rendering, searching) |

This is how Flow handles backpressure: through suspension, plus these explicit operators.

## 8. Combining flows

### zip

Pairs values **one-to-one** by position. Completes when either flow completes.

```kotlin
fun main() = runBlocking {
    val numbers = (1..3).asFlow()
    val strings = flowOf("one", "two", "three", "four")
    numbers.zip(strings) { n, s -> "$n -> $s" }.collect { println(it) }
}
```

```
1 -> one
2 -> two
3 -> three
```

### combine

Emits whenever **any** source emits, using the latest value of each. Nothing is emitted until every source has emitted at least once.

```kotlin
fun main() = runBlocking {
    val numbers = flow {
        emit(1); delay(150)
        emit(2); delay(150)
        emit(3)
    }
    val letters = flow {
        emit("A"); delay(200)
        emit("B"); delay(200)
        emit("C")
    }
    numbers.combine(letters) { n, l -> "$n$l" }.collect { println(it) }
}
```

```
1A      (t=0)
2A      (t=150)
2B      (t=200)
3B      (t=300)
3C      (t=400)
```

`combine` is the workhorse of UI state: combine data flows with user-input flows, then `stateIn`.

```kotlin
val uiState: StateFlow<FeedUiState> = combine(
    articleRepository.observeArticles(),
    userDataRepository.observeBookmarks(),
    selectedTopic,                               // MutableStateFlow<String?>
) { articles, bookmarks, topic ->
    FeedUiState(
        articles = articles
            .filter { topic == null || it.topic == topic }
            .map { it.toUi(bookmarked = it.id in bookmarks) },
    )
}.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), FeedUiState())
```

`combine` has overloads for up to five typed flows and a vararg/`Iterable` overload (`combine(listOfFlows) { array -> ... }`) beyond that.

### merge

Interleaves several flows of the same type into one, emitting values as they arrive:

```kotlin
val allEvents: Flow<UiEvent> = merge(clickEvents, networkEvents, timerEvents)
```

| Operator | Emits when | Output count |
|---|---|---|
| `zip` | Both have a new value (pairs by index) | min(count A, count B) |
| `combine` | Any source emits (after all emitted once) | Up to sum of counts |
| `merge` | Any source emits; values passed through | Sum of counts |

## 9. Flattening flows

When each value maps to **another flow** (`Flow<Flow<T>>`), flatten it. These operators are marked `@ExperimentalCoroutinesApi`: add `@OptIn(ExperimentalCoroutinesApi::class)`.

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
fun main() = runBlocking {
    fun inner(value: Int) = flow {
        emit("$value: First")
        delay(100)
        emit("$value: Second")
    }

    println("flatMapConcat")
    (1..3).asFlow().flatMapConcat { inner(it) }.collect { println(it) }

    println("flatMapMerge")
    (1..3).asFlow().flatMapMerge { inner(it) }.collect { println(it) }

    println("flatMapLatest")
    (1..3).asFlow()
        .onEach { delay(100) }
        .flatMapLatest { value ->
            flow {
                emit("$value: First")
                delay(150)
                emit("$value: Second")
            }
        }
        .collect { println(it) }
}
```

```
flatMapConcat
1: First
1: Second
2: First
2: Second
3: First
3: Second
flatMapMerge
1: First
2: First
3: First
1: Second
2: Second
3: Second
flatMapLatest
1: First
2: First
3: First
3: Second
```

| Operator | Behavior | Android use |
|---|---|---|
| `flatMapLatest` | Cancels the previous inner flow when a new value arrives | **Most common**: switch the DB query when the search text / selected ID / user changes |
| `flatMapConcat` | Inner flows run one after another, in order | Sequential processing that must preserve order |
| `flatMapMerge(concurrency)` | Inner flows run concurrently (default concurrency 16) | Parallel independent work |

Typical `flatMapLatest`:

```kotlin
@OptIn(ExperimentalCoroutinesApi::class, FlowPreview::class)
val results: StateFlow<List<User>> = searchQuery          // MutableStateFlow<String>
    .debounce(300)
    .distinctUntilChanged()
    .flatMapLatest { query ->
        if (query.isBlank()) flowOf(emptyList())
        else userRepository.searchUsers(query)            // a Room Flow
    }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())
```

## 10. Exception handling

### catch

`catch` intercepts exceptions from everything **upstream** of it and can emit fallback values. The collector stops receiving new values from the failed upstream.

```kotlin
fun main() = runBlocking {
    flow {
        emit(1)
        emit(2)
        throw RuntimeException("Error!")
    }
        .catch { e ->
            println("Caught: ${e.message}")
            emit(-1)                         // optional fallback value
        }
        .collect { println("Collected: $it") }
}
```

```
Collected: 1
Collected: 2
Caught: Error!
Collected: -1
```

### catch doesn't see downstream errors

`catch` only protects upstream. An exception thrown inside `collect { }` passes right by it:

```kotlin
flow.catch { /* NOT called for errors thrown in collect */ }
    .collect { value -> check(value > 0) }    // crashes the coroutine
```

Move the logic into `onEach` so it's upstream of `catch`, and collect with an empty terminal:

```kotlin
flow
    .onEach { value -> check(value > 0) }
    .catch { e -> println("Caught $e") }
    .launchIn(scope)
```

### Exception transparency: never try/catch around emit

```kotlin
// WRONG: also catches exceptions thrown by the DOWNSTREAM collector,
// and then tries to emit again after a failure, which violates exception transparency
flow {
    try {
        emit(api.fetch())
    } catch (e: Exception) {
        emit(fallback)
    }
}
```

Flows must be **exception transparent**: an exception from the collector must propagate to the collector, not be swallowed by the producer. If you want to catch only the producer's work, wrap the work, not the `emit`:

```kotlin
flow {
    val data = try { api.fetch() } catch (e: IOException) { fallback }
    emit(data)
}
// or, idiomatically:
flow { emit(api.fetch()) }.catch { e -> if (e is IOException) emit(fallback) else throw e }
```

### retry and retryWhen

Re-collect (restart) the upstream on failure:

```kotlin
fun main() = runBlocking {
    var attemptCount = 0

    flow {
        attemptCount++
        println("Attempt $attemptCount")
        if (attemptCount < 3) throw IOException("Network error")
        emit("Success!")
    }
        .retry(retries = 3) { e ->
            println("Retrying due to: ${e.message}")
            delay(1000)
            e is IOException                 // retry only for IO errors
        }
        .catch { e -> emit("Failed after retries: ${e.message}") }
        .collect { println("Result: $it") }
}
```

```
Attempt 1
Retrying due to: Network error
Attempt 2
Retrying due to: Network error
Attempt 3
Result: Success!
```

`retryWhen` exposes the attempt number, ideal for exponential backoff:

```kotlin
fun <T> Flow<T>.retryWithBackoff(
    maxAttempts: Int = 3,
    initialDelayMillis: Long = 1_000,
): Flow<T> = retryWhen { cause, attempt ->
    if (cause is IOException && attempt < maxAttempts) {
        delay(initialDelayMillis * (1L shl attempt.toInt()))   // 1s, 2s, 4s
        true
    } else {
        false
    }
}
```

Never retry on `CancellationException`; `retry`/`retryWhen` don't (cancellation isn't treated as a failure), but your own predicates shouldn't try either.

### onCompletion

Runs when the flow completes, successfully (`cause == null`), with an exception, or by cancellation. It **doesn't** handle the exception; it only observes it. Combine with `catch` to handle.

```kotlin
fun main() = runBlocking {
    flowOf(1, 2)
        .onCompletion { cause ->
            if (cause != null) println("Flow failed: $cause") else println("Flow completed successfully")
        }
        .collect { println("Collected: $it") }
}
```

```
Collected: 1
Collected: 2
Flow completed successfully
```

Useful for hiding a progress indicator regardless of outcome.

| Tool | Scope | Can emit? | Handles the error? |
|---|---|---|---|
| `catch {}` | Upstream | Yes | Yes |
| `retry`/`retryWhen` | Upstream (restarts it) | (restarts) | Yes, if predicate returns true |
| `onCompletion {}` | Whole flow, observes | Yes (in success case) | No |
| `try/catch` around `collect` | Whole pipeline | No | Yes, but the flow is over |

## 11. Cancellation

Collection is cancelled when its coroutine is cancelled. `flow { }` checks cancellation on every `emit`.

```kotlin
fun main() = runBlocking {
    withTimeoutOrNull(250) {
        flow {
            for (i in 1..5) {
                delay(100)
                emit(i)
                println("Emitted: $i")       // runs after the collector processed i
            }
        }.collect { value -> println("Collected: $value") }
    }
    println("Done")
}
```

```
Collected: 1
Emitted: 1
Collected: 2
Emitted: 2
Done
```

Note the order: `emit` suspends until the collector has processed the value, so "Collected" prints before "Emitted".

Details:

- Busy loops that never suspend don't notice cancellation. `asFlow()` on a range and `flowOf` skip the check for performance; add `.cancellable()` if you collect them in a tight loop and need prompt cancellation.
- Cancel from inside a collector with `cancel()` on the scope, or stop early with `take(n)`, `first()`, `takeWhile`.
- On Android you rarely cancel by hand: `viewModelScope`, `repeatOnLifecycle` and Compose effects cancel for you.
- `CancellationException` is normal control flow. Don't swallow it in `catch (e: Exception)`; rethrow it.

## 12. Hot flows: StateFlow, SharedFlow and Channel

**Cold** flows start a new execution per collector. **Hot** flows exist independently of collectors and share emissions among them.

### StateFlow

A hot flow that **always has a value**, replays the current value to new collectors, and emits only **distinct** values (conflated, compared with `equals`).

```kotlin
class Counter {
    private val _count = MutableStateFlow(0)
    val count: StateFlow<Int> = _count.asStateFlow()

    fun increment() = _count.update { it + 1 }   // atomic, unlike _count.value++
}

fun main() = runBlocking {
    val counter = Counter()
    val job = launch {
        counter.count.collect { println("Observer: $it") }
    }
    delay(100); counter.increment()
    delay(100); counter.increment()
    delay(100)
    job.cancel()        // collecting a StateFlow never completes on its own
}
```

```
Observer: 0
Observer: 1
Observer: 2
```

Key behaviors:

- `.value` reads the current value synchronously; good for event handlers in the ViewModel.
- Assigning an equal value emits nothing. Assigning a **mutated** version of the same object also emits nothing (same reference, equal to itself). Always emit new immutable instances (`copy()`).
- Slow collectors skip intermediate values. Right for state, wrong for events.
- `collect` on a `StateFlow` never completes. Code after it in the same coroutine never runs.

### SharedFlow

A configurable hot flow that broadcasts every emission to **all current collectors**. No initial value required.

```kotlin
fun main() = runBlocking {
    val shared = MutableSharedFlow<Int>()

    val c1 = launch { shared.collect { println("Collector 1: $it") } }
    val c2 = launch { shared.collect { println("Collector 2: $it") } }

    delay(100)                 // give collectors time to subscribe
    shared.emit(1)
    delay(100)
    shared.emit(2)
    delay(100)
    c1.cancel(); c2.cancel()
}
```

```
Collector 1: 1
Collector 2: 1
Collector 1: 2
Collector 2: 2
```

Configuration:

```kotlin
MutableSharedFlow<Event>(
    replay = 0,                                   // values replayed to new subscribers
    extraBufferCapacity = 64,                     // buffer beyond replay, so emitters don't suspend
    onBufferOverflow = BufferOverflow.DROP_OLDEST // SUSPEND (default), DROP_OLDEST, DROP_LATEST
)
```

- `emit` suspends if the buffer is full (with `SUSPEND`); `tryEmit` returns `false` instead. With `replay = 0` and no extra buffer, `tryEmit` **always fails** when there are subscribers, a common surprise.
- With `replay = 0`, values emitted while nobody collects are **lost**.
- `MutableStateFlow(x)` behaves like `MutableSharedFlow(replay = 1, onBufferOverflow = DROP_OLDEST)` plus `distinctUntilChanged` and a required initial value.

### Channel

Not a flow but a coroutine queue: each element is received by **exactly one** receiver, and elements sent while nobody receives are buffered (with a buffered channel). Expose it as a flow with `receiveAsFlow()`.

```kotlin
private val _events = Channel<UiEvent>(Channel.BUFFERED)
val events: Flow<UiEvent> = _events.receiveAsFlow()

fun onSaved() {
    viewModelScope.launch { _events.send(UiEvent.NavigateBack) }
}
```

`receiveAsFlow()` can be collected repeatedly (values are distributed among collectors); `consumeAsFlow()` can be collected only once and cancels the channel when done.

### Comparison

| | `StateFlow` | `SharedFlow` | `Channel` (`receiveAsFlow`) |
|---|---|---|---|
| Initial value | Required | No | No |
| New collector gets | Current value | Last `replay` values | Buffered, not-yet-received values |
| Equal consecutive values | Dropped | Delivered | Delivered |
| Slow collector | Gets latest only (conflated) | Depends on buffer config | Gets all (buffered) |
| Multiple collectors | All get every value | All get every value | Each value goes to **one** collector |
| No collectors | Value kept | Values dropped (beyond replay) | Values buffered |
| Typical Android use | **UI state** | Broadcast to several observers (app-wide signals) | One-time UI events (navigation, snackbar) |

One-time events trade-offs are discussed in [05 one-time events](05-viewmodel-ui-state.md#8-one-time-events).

## 13. stateIn, shareIn and SharingStarted

`stateIn` and `shareIn` convert a **cold** flow into a **hot** one shared by all collectors, so the upstream (a DB query, a network call, a location listener) runs once regardless of how many collectors there are.

```kotlin
// StateFlow: needs an initial value; conflated; distinct
val uiState: StateFlow<FeedUiState> = repository.observeFeed()
    .map { FeedUiState(it) }
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000),
        initialValue = FeedUiState(),
    )

// SharedFlow: no initial value; replay configurable
val locations: SharedFlow<Location> = locationClient.locationUpdates()
    .shareIn(
        scope = applicationScope,
        started = SharingStarted.WhileSubscribed(),
        replay = 1,
    )
```

### SharingStarted strategies

| Strategy | Upstream starts | Upstream stops | Use for |
|---|---|---|---|
| `Eagerly` | Immediately | Never (until scope cancelled) | State needed right away, cheap upstream |
| `Lazily` | On first subscriber | Never | Expensive to start, then keep warm |
| `WhileSubscribed(stopTimeoutMillis, replayExpirationMillis)` | On first subscriber | `stopTimeoutMillis` after the last subscriber leaves | **UI state in ViewModels** |

`WhileSubscribed(5_000)` is the Android standard: the UI stops collecting in background (with `collectAsStateWithLifecycle`/`repeatOnLifecycle`); after 5 s the upstream stops; a configuration change takes less than 5 s, so it's not restarted. `replayExpirationMillis` (default: never) resets the cached value to the initial value after the given time without subscribers, useful if stale data must not be shown.

There's also a **suspending** `stateIn(scope)` without `started`/`initialValue`: it waits for the first value and then shares eagerly. Handy in data-layer code that needs a current value.

### Pitfall: creating a new shared flow per call

```kotlin
// WRONG: every call (or every getter access) starts a new upstream and a new StateFlow
fun uiState() = repository.observeFeed().stateIn(viewModelScope, SharingStarted.Eagerly, null)
val uiState get() = repository.observeFeed().stateIn(viewModelScope, SharingStarted.Eagerly, null)

// RIGHT: create it once
val uiState = repository.observeFeed().stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), null)
```

Also don't call `stateIn`/`shareIn` inside a composable: use `collectAsStateWithLifecycle()` there.

## 14. Collecting flows on Android

### In Compose

```kotlin
import androidx.lifecycle.compose.collectAsStateWithLifecycle

@Composable
fun FeedRoute(viewModel: FeedViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()   // StateFlow: uses its value as initial
    val count by viewModel.countFlow.collectAsStateWithLifecycle(initialValue = 0)  // plain Flow needs one
    FeedScreen(uiState)
}
```

`collectAsStateWithLifecycle` (from `libs.androidx.lifecycle.runtime.compose`) collects only while the lifecycle is at least `STARTED` (configurable with `minActiveState`). That stops upstream work when the app is in background. Plain `collectAsState()` keeps collecting; use it only in non-Android (multiplatform) code where no lifecycle exists.

For flows that trigger side effects rather than state (events), collect in a `LaunchedEffect` with `repeatOnLifecycle`: see the `ObserveAsEvents` helper in [05](05-viewmodel-ui-state.md#8-one-time-events) and [side effects](04-compose-side-effects.md). To turn Compose state into a flow, use `snapshotFlow` ([04](04-compose-side-effects.md)).

### In Views (activities and fragments)

Use `repeatOnLifecycle`: it starts collecting when the lifecycle reaches the given state and **cancels** the collection when it drops below, restarting next time.

```kotlin
class FeedFragment : Fragment(R.layout.fragment_feed) {

    private val viewModel: FeedViewModel by viewModels()

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
                // Launch one coroutine per flow: collect never returns for hot flows
                launch { viewModel.uiState.collect { render(it) } }
                launch { viewModel.events.collect { handle(it) } }
            }
        }
    }
}
```

In fragments, use `viewLifecycleOwner` (not the fragment itself) because the view can be destroyed while the fragment lives.

For a single flow, `flowWithLifecycle` is a shorthand:

```kotlin
lifecycleScope.launch {
    viewModel.uiState
        .flowWithLifecycle(lifecycle, Lifecycle.State.STARTED)
        .collect { render(it) }
}
```

> Legacy you'll still see: `lifecycleScope.launchWhenStarted { flow.collect {} }` is deprecated. It only *suspends* the collector in background while the upstream keeps producing (and keeps location/DB listeners active). Plain `lifecycleScope.launch { flow.collect {} }` keeps collecting until `onDestroy`, also wasteful and possibly unsafe for UI updates.

## 15. Repository layer patterns

The repository is the single entry point to data for the rest of the app. Conventions:

- **Observable data** is exposed as `Flow<T>` (backed by Room/DataStore); **one-shot operations** as `suspend fun`.
- Everything exposed is **main-safe**.
- Expose **domain models**, not entities or DTOs.
- The local database is the **single source of truth** (offline-first): the network only writes into the database; the UI observes the database.

### Data model and mapping

```kotlin
// Domain model (what the app uses)
data class User(
    val id: String,
    val name: String,
    val email: String,
    val age: Int? = null,
) {
    val displayName: String get() = name.ifBlank { email }
}

// Room entity (see 09-room.md)
@Entity(tableName = "users")
data class UserEntity(
    @PrimaryKey val id: String,
    val name: String,
    val email: String,
    val age: Int?,
    val updatedAt: Long,
    val isSynced: Boolean = true,
    val isDeleted: Boolean = false,
)

// Network DTO (see 10-networking-retrofit.md)
@Serializable
data class NetworkUser(val id: String, val name: String, val email: String, val age: Int? = null)

fun UserEntity.toDomain() = User(id = id, name = name, email = email, age = age)
fun NetworkUser.toEntity(now: Long) = UserEntity(id = id, name = name, email = email, age = age, updatedAt = now)
fun User.toEntity(now: Long, isSynced: Boolean) =
    UserEntity(id = id, name = name, email = email, age = age, updatedAt = now, isSynced = isSynced)
```

### DAO with Flow queries

```kotlin
@Dao
interface UserDao {
    @Query("SELECT * FROM users WHERE isDeleted = 0 ORDER BY name ASC")
    fun observeAll(): Flow<List<UserEntity>>          // emits again on every table change

    @Query("SELECT * FROM users WHERE isDeleted = 0 AND (name LIKE '%' || :query || '%' OR email LIKE '%' || :query || '%')")
    fun search(query: String): Flow<List<UserEntity>>

    @Query("SELECT * FROM users WHERE id = :id")
    fun observeById(id: String): Flow<UserEntity?>

    @Query("SELECT * FROM users WHERE id = :id")
    suspend fun getById(id: String): UserEntity?

    @Upsert
    suspend fun upsert(user: UserEntity)

    @Upsert
    suspend fun upsertAll(users: List<UserEntity>)

    @Query("UPDATE users SET isDeleted = 1, isSynced = 0 WHERE id = :id")
    suspend fun markDeleted(id: String)

    @Query("DELETE FROM users WHERE id = :id")
    suspend fun deleteById(id: String)
}
```

### Retrofit API

Retrofit supports `suspend` functions natively. It does **not** return `Flow` out of the box (a network call is one-shot), so don't declare `fun getUsers(): Flow<...>` in a Retrofit interface.

```kotlin
interface UserApi {
    @GET("users") suspend fun getUsers(): List<NetworkUser>
    @POST("users") suspend fun createUser(@Body user: NetworkUser): NetworkUser
    @DELETE("users/{id}") suspend fun deleteUser(@Path("id") id: String)
}
```

### Offline-first repository

```kotlin
interface UserRepository {
    fun observeUsers(): Flow<List<User>>
    fun searchUsers(query: String): Flow<List<User>>
    fun observeUser(id: String): Flow<User?>
    suspend fun refresh()                   // throws on network failure; caller decides how to show it
    suspend fun saveUser(user: User)
    suspend fun deleteUser(id: String)
}

class OfflineFirstUserRepository @Inject constructor(
    private val userDao: UserDao,
    private val userApi: UserApi,
    @IoDispatcher private val ioDispatcher: CoroutineDispatcher,
) : UserRepository {

    private fun now() = System.currentTimeMillis()   // inject a Clock if tests need control


    override fun observeUsers(): Flow<List<User>> =
        userDao.observeAll()
            .map { entities -> entities.map { it.toDomain() } }
            .distinctUntilChanged()
            .flowOn(ioDispatcher)            // mapping big lists off the main thread

    override fun searchUsers(query: String): Flow<List<User>> =
        userDao.search(query).map { list -> list.map { it.toDomain() } }

    override fun observeUser(id: String): Flow<User?> =
        userDao.observeById(id).map { it?.takeUnless { e -> e.isDeleted }?.toDomain() }

    override suspend fun refresh() = withContext(ioDispatcher) {
        val remote = userApi.getUsers()                         // throws IOException/HttpException
        userDao.upsertAll(remote.map { it.toEntity(now()) })  // observers update automatically
    }

    override suspend fun saveUser(user: User) = withContext(ioDispatcher) {
        // Write locally first: the UI updates immediately, even offline
        userDao.upsert(user.toEntity(now(), isSynced = false))
        try {
            userApi.createUser(NetworkUser(user.id, user.name, user.email, user.age))
            userDao.upsert(user.toEntity(now(), isSynced = true))
        } catch (e: IOException) {
            // Stays unsynced; a WorkManager job pushes pending changes later (see 11-services-background-work.md)
        }
    }

    override suspend fun deleteUser(id: String) = withContext(ioDispatcher) {
        userDao.markDeleted(id)                  // hidden from the UI right away
        try {
            userApi.deleteUser(id)
            userDao.deleteById(id)
        } catch (e: IOException) {
            // Deletion will be synced later
        }
    }
}
```

The DAO's `Flow` keeps the UI current: `refresh()` and `saveUser()` only write to the database, and every observer receives the new data. Note the entities are immutable: changes are made by creating new instances, not by mutating fields.

### A Result wrapper for loading/error

When the UI needs loading and error states from a flow, wrap emissions:

```kotlin
sealed interface Result<out T> {
    data class Success<T>(val data: T) : Result<T>
    data class Error(val exception: Throwable) : Result<Nothing>
    data object Loading : Result<Nothing>
}

fun <T> Flow<T>.asResult(): Flow<Result<T>> =
    map<T, Result<T>> { Result.Success(it) }
        .onStart { emit(Result.Loading) }
        .catch { emit(Result.Error(it)) }
```

(Named `Result` in the style of the Now in Android sample; it shadows `kotlin.Result`, so you may prefer `Resource` or `LoadResult`.)

### ViewModel putting it together

```kotlin
@HiltViewModel
class UserListViewModel @Inject constructor(
    private val userRepository: UserRepository,
) : ViewModel() {

    private val searchQuery = MutableStateFlow("")
    private val isRefreshing = MutableStateFlow(false)
    private val errorMessage = MutableStateFlow<String?>(null)

    @OptIn(ExperimentalCoroutinesApi::class, FlowPreview::class)
    private val users: Flow<Result<List<User>>> = searchQuery
        .debounce(300)                     // debounce user input, not the DB flow
        .distinctUntilChanged()
        .flatMapLatest { query ->
            if (query.isBlank()) userRepository.observeUsers()
            else userRepository.searchUsers(query)
        }
        .asResult()

    val uiState: StateFlow<UserListUiState> = combine(
        searchQuery, users, isRefreshing, errorMessage,
    ) { query, usersResult, refreshing, error ->
        UserListUiState(
            query = query,
            users = (usersResult as? Result.Success)?.data.orEmpty(),
            isLoading = usersResult is Result.Loading,
            isRefreshing = refreshing,
            errorMessage = error ?: (usersResult as? Result.Error)?.exception?.message,
        )
    }.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), UserListUiState(isLoading = true))

    init {
        refresh()
    }

    fun onSearchQueryChange(query: String) {
        searchQuery.value = query
    }

    fun refresh() {
        viewModelScope.launch {
            isRefreshing.value = true
            try {
                userRepository.refresh()
            } catch (e: IOException) {
                errorMessage.value = "Couldn't refresh. Showing saved data."
            } finally {
                isRefreshing.value = false
            }
        }
    }

    fun errorShown() {
        errorMessage.value = null
    }
}

data class UserListUiState(
    val query: String = "",
    val users: List<User> = emptyList(),
    val isLoading: Boolean = false,
    val isRefreshing: Boolean = false,
    val errorMessage: String? = null,
)
```

Note: the search query is kept in its own `MutableStateFlow` and exposed through `uiState`. For a `TextField` the value updates synchronously (no debounce on the displayed text), while the query sent to the database is debounced.

```kotlin
@Composable
fun UserListRoute(onUserClick: (String) -> Unit, viewModel: UserListViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    UserListScreen(
        uiState = uiState,
        onQueryChange = viewModel::onSearchQueryChange,
        onRefresh = viewModel::refresh,
        onUserClick = onUserClick,
        onErrorShown = viewModel::errorShown,
    )
}
```

## 16. LiveData (legacy) and migration

`LiveData` is the older lifecycle-aware observable from Architecture Components. You'll meet it in existing View-based code. New code uses `StateFlow` in ViewModels and `Flow` in the data layer.

| | LiveData | Flow / StateFlow |
|---|---|---|
| Platform | Android only | Kotlin (also multiplatform, testable on plain JVM) |
| Lifecycle awareness | Built in (`observe(owner)`) | Via `repeatOnLifecycle` / `collectAsStateWithLifecycle` |
| Operators | Few (`map`, `switchMap`, `distinctUntilChanged`) | Full set (`combine`, `debounce`, `flatMapLatest`, `retry`...) |
| Threading | Values set on main thread (`postValue` from background) | Any dispatcher, `flowOn` |
| Initial value | Optional (can be "not set") | `StateFlow` requires one |
| Cold/hot | Hot-ish holder | Cold `Flow`, hot `StateFlow`/`SharedFlow` |

Bridges (from `androidx.lifecycle:lifecycle-livedata`, add a catalog entry if needed):

```kotlin
// Flow -> LiveData: collection starts when LiveData becomes active,
// and stops 5 s (default timeoutInMs) after it becomes inactive
val usersLiveData: LiveData<List<User>> = userRepository.observeUsers().asLiveData()

// Optional context argument (a CoroutineContext, e.g. a dispatcher, not a scope)
val heavy: LiveData<Report> = reportFlow.asLiveData(Dispatchers.Default)

// LiveData -> Flow
val settingsFlow: Flow<Settings> = legacySettingsLiveData.asFlow()
```

`asLiveData()` does **not** use `GlobalScope`: its coroutine is tied to the LiveData's active observers. Note that it takes a `CoroutineContext`, so `asLiveData(viewModelScope)` doesn't compile.

Migration path for a View-based screen: change ViewModel `MutableLiveData` to `MutableStateFlow` (with an initial value), replace `observe(viewLifecycleOwner)` with `repeatOnLifecycle(STARTED) { flow.collect {} }`, replace `Transformations.map/switchMap` with `map`/`flatMapLatest`. If the screen moves to Compose, `collectAsStateWithLifecycle()` replaces `observeAsState()`.

> Legacy you'll still see: `liveData { emit(...) }` builder, `MediatorLiveData` to combine sources (use `combine`), `SingleLiveEvent` for events (use the patterns in [05](05-viewmodel-ui-state.md#8-one-time-events)), and `observeAsState()` in Compose.

## 17. Testing flows

Tests run with `kotlinx-coroutines-test` (`libs.kotlinx.coroutines.test`) and, optionally, Turbine (`libs.turbine`).

### runTest and virtual time

`runTest` runs the test in a `TestScope` with a **virtual clock**: `delay` doesn't actually wait, so a `debounce(300)` test takes microseconds.

```kotlin
class FlowOperatorsTest {

    @Test
    fun finiteFlow_toList() = runTest {
        val result = flowOf(1, 2, 3).map { it * 2 }.toList()
        assertEquals(listOf(2, 4, 6), result)
    }

    @Test
    fun infiniteFlow_takeFirstValues() = runTest {
        val ticks = flow { var i = 0; while (true) { emit(i++); delay(1_000) } }
        assertEquals(listOf(0, 1, 2), ticks.take(3).toList())   // virtual time: instant
    }

    @Test
    fun currentValueOfInfiniteFlow_first() = runTest {
        val repository = FakeUserRepository(initial = listOf(testUser))
        assertEquals(listOf(testUser), repository.observeUsers().first())
    }
}
```

`advanceTimeBy(ms)`, `advanceUntilIdle()` and `runCurrent()` move virtual time when you need to observe intermediate moments.

### Turbine

Turbine collects a flow in the background and lets you assert emissions one by one. It fails the test if an emission is missing (timeout) or unconsumed.

```kotlin
import app.cash.turbine.test

@OptIn(FlowPreview::class)
@Test
fun debounce_emitsOnlyAfterPause() = runTest {
    val input = MutableSharedFlow<String>()

    input.debounce(300).test {
        input.emit("k"); input.emit("ko"); input.emit("kot")
        expectNoEvents()                  // nothing yet: still within 300 ms
        advanceTimeBy(301)
        assertEquals("kot", awaitItem())
        cancelAndIgnoreRemainingEvents()  // infinite flow: stop the test collector
    }
}

@Test
fun errorIsMappedToResult() = runTest {
    flow<Int> { throw IOException("boom") }
        .asResult()
        .test {
            assertEquals(Result.Loading, awaitItem())
            assertTrue(awaitItem() is Result.Error)
            awaitComplete()
        }
}
```

Main Turbine calls: `awaitItem()`, `awaitComplete()`, `awaitError()`, `expectNoEvents()`, `skipItems(n)`, `cancelAndIgnoreRemainingEvents()`. For several flows at once, use `turbineScope { val a = flowA.testIn(backgroundScope); ... }`.

### Testing StateFlow and stateIn

- `StateFlow` conflates: with a `StandardTestDispatcher` you may only see the final value. Use `UnconfinedTestDispatcher` for the collector if you need intermediate values, or assert only the final state.
- A `stateIn(..., WhileSubscribed(...), initial)` flow doesn't run without a subscriber. Collect it in `backgroundScope`:

```kotlin
@Test
fun uiState_reflectsRepository() = runTest {
    val repository = FakeUserRepository()
    val viewModel = UserListViewModel(repository)      // with MainDispatcherRule installed

    backgroundScope.launch(UnconfinedTestDispatcher(testScheduler)) {
        viewModel.uiState.collect()
    }

    repository.emitUsers(listOf(testUser))
    advanceUntilIdle()                                   // let debounce(300) elapse in virtual time
    assertEquals(listOf(testUser), viewModel.uiState.value.users)
}
```

`MainDispatcherRule` (replacing `Dispatchers.Main` for `viewModelScope`) is shown in [05](05-viewmodel-ui-state.md#13-unit-testing-viewmodels).

### Fakes over mocks for flows

A fake repository backed by `MutableStateFlow`/`MutableSharedFlow` is simpler and more realistic than mocking flow-returning functions:

```kotlin
class FakeUserRepository(initial: List<User> = emptyList()) : UserRepository {
    private val users = MutableStateFlow(initial)
    var refreshError: Throwable? = null

    fun emitUsers(value: List<User>) { users.value = value }

    override fun observeUsers(): Flow<List<User>> = users
    override fun searchUsers(query: String) = users.map { list -> list.filter { query in it.name } }
    override fun observeUser(id: String) = users.map { list -> list.find { it.id == id } }
    override suspend fun refresh() { refreshError?.let { throw it } }
    override suspend fun saveUser(user: User) { users.update { it + user } }
    override suspend fun deleteUser(id: String) { users.update { list -> list.filterNot { it.id == id } } }
}
```

### Injecting dispatchers

Code that hardcodes `Dispatchers.IO` escapes virtual time and makes tests flaky. Inject a `CoroutineDispatcher` and pass the test one:

```kotlin
val testDispatcher = StandardTestDispatcher(testScheduler)
val repository = OfflineFirstUserRepository(dao, api, ioDispatcher = testDispatcher)
```

## 18. Common pitfalls

- **Forgetting to collect**: building a flow does nothing; a cold flow without a terminal operator never runs.
- **Code after `collect` never runs**: `collect` on a `StateFlow`/Room flow never completes. Launch separate coroutines per flow.
- **`withContext` around `emit`**: crashes with "Flow invariant is violated". Use `flowOn`.
- **`catch` placed before the failing operator, or expected to catch collector errors**: it only covers upstream. Use `onEach` + `catch` + `launchIn`.
- **`try/catch` around `emit`**: breaks exception transparency.
- **Swallowing `CancellationException`** in `catch (e: Exception)`: breaks cancellation.
- **Mutating objects inside a `StateFlow`**: no emission (equal to itself). Emit new instances.
- **`_state.value = _state.value.copy(...)` from concurrent coroutines**: lost updates. Use `update {}`.
- **`MutableSharedFlow()` for UI events**: lost when nobody collects (rotation). Use state or a `Channel`.
- **`tryEmit` on a `SharedFlow` without buffer**: always returns `false`.
- **`stateIn`/`shareIn` in a function or getter**: a new upstream per call.
- **Collecting with `launchWhenStarted` or plain `lifecycleScope.launch` in Views**: upstream keeps running in background. Use `repeatOnLifecycle`.
- **`collectAsState()` on Android**: collects in background. Use `collectAsStateWithLifecycle()`.
- **`debounce` on a Room flow**: pointless (DB emissions aren't user input) and delays updates. Debounce the user's input upstream of `flatMapLatest`.
- **Missing opt-ins**: `debounce`/`sample` need `@OptIn(FlowPreview::class)`; `flatMapLatest`/`flatMapConcat`/`flatMapMerge`/`mapLatest` need `@OptIn(ExperimentalCoroutinesApi::class)`.
- **Declaring Retrofit functions that return `Flow`**: Retrofit doesn't support it without a custom adapter; use `suspend`.
- **`callbackFlow` without `awaitClose`**: throws; without unregistering in `awaitClose`: leaks the listener.

## 19. Cheat sheet

```kotlin
// Build
flow { emit(load()) }
flowOf(1, 2, 3); list.asFlow()
callbackFlow { val l = Listener { trySend(it) }; register(l); awaitClose { unregister(l) } }
channelFlow { launch { send(a()) }; launch { send(b()) } }

// Transform
.map { } .filter { } .mapNotNull { } .transform { emit(..) }
.onEach { } .onStart { emit(initial) } .onCompletion { cause -> }
.distinctUntilChanged() .debounce(300) .sample(200) .scan(init) { acc, v -> }
.take(3) .drop(1)

// Context and backpressure
.flowOn(Dispatchers.IO)            // affects upstream only
.buffer() .conflate() .collectLatest { } .mapLatest { }

// Combine / flatten
combine(a, b) { x, y -> } ; a.zip(b) { x, y -> } ; merge(a, b)
.flatMapLatest { id -> repo.observe(id) }

// Errors
.catch { e -> emit(fallback) } .retry(3) { it is IOException } .retryWhen { e, attempt -> }

// Terminal
.collect { } .first() .toList() .launchIn(scope)

// Hot
private val _s = MutableStateFlow(UiState()); val s = _s.asStateFlow(); _s.update { it.copy() }
private val _e = Channel<Event>(Channel.BUFFERED); val e = _e.receiveAsFlow()
coldFlow.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), initial)
coldFlow.shareIn(scope, SharingStarted.WhileSubscribed(), replay = 1)

// Collect on Android
val state by vm.uiState.collectAsStateWithLifecycle()                 // Compose
lifecycleScope.launch { repeatOnLifecycle(Lifecycle.State.STARTED) { vm.uiState.collect { } } }  // Views

// Test
runTest { flow.test { assertEquals(x, awaitItem()); awaitComplete() } }
```

| I need... | Use |
|---|---|
| Observe data that changes | Room/DataStore `Flow` in repository |
| One-shot request | `suspend fun` |
| UI state from several flows | `combine(...).stateIn(WhileSubscribed(5_000))` |
| React to a changing key (query, ID) | `flatMapLatest` |
| Search-as-you-type | `debounce` + `distinctUntilChanged` + `flatMapLatest` |
| Wrap a listener API | `callbackFlow` + `awaitClose` |
| Only latest value matters | `conflate` / `collectLatest` |
| Retry network with backoff | `retryWhen` |
| Share one upstream between collectors | `stateIn` / `shareIn` |
| One-time UI events | State + consumed callback, or `Channel` |
| Lifecycle-aware collection | `collectAsStateWithLifecycle` / `repeatOnLifecycle` |

## 20. Official references

- Kotlin flows on Android: https://developer.android.com/kotlin/flow
- StateFlow and SharedFlow: https://developer.android.com/kotlin/flow/stateflow-and-sharedflow
- Testing Kotlin flows on Android: https://developer.android.com/kotlin/flow/test
- Testing coroutines: https://developer.android.com/kotlin/coroutines/test
- Lifecycle-aware coroutines (`repeatOnLifecycle`): https://developer.android.com/topic/libraries/architecture/coroutines
- Data layer: https://developer.android.com/topic/architecture/data-layer
- Offline-first apps: https://developer.android.com/topic/architecture/data-layer/offline-first
- UI state production: https://developer.android.com/topic/architecture/ui-layer/state-production
- LiveData overview (legacy): https://developer.android.com/topic/libraries/architecture/livedata
- Kotlin docs, Asynchronous Flow: https://kotlinlang.org/docs/flow.html
- Kotlin docs, Channels: https://kotlinlang.org/docs/channels.html
- kotlinx.coroutines API reference (flow package): https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/
- Turbine: https://github.com/cashapp/turbine
