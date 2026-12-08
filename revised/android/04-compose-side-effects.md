# Compose Side Effects

How to run code that reaches outside a composable safely: coroutines, listeners, analytics, system APIs, lifecycle callbacks, permissions, back handling and focus.
Read this after [Compose fundamentals](02-compose-fundamentals.md) and [Compose state](03-compose-state.md), and whenever you are unsure which effect API to use or why an effect fires too often, too rarely, or with stale values.
Business logic itself belongs in the ViewModel ([ViewModel and UI state](05-viewmodel-ui-state.md)); this guide covers the UI-side glue.

## Table of contents

1. [What a side effect is](#1-what-a-side-effect-is)
2. [The effect APIs at a glance](#2-the-effect-apis-at-a-glance)
3. [LaunchedEffect](#3-launchedeffect)
4. [rememberCoroutineScope](#4-remembercoroutinescope)
5. [rememberUpdatedState](#5-rememberupdatedstate)
6. [DisposableEffect](#6-disposableeffect)
7. [SideEffect](#7-sideeffect)
8. [produceState](#8-producestate)
9. [derivedStateOf](#9-derivedstateof)
10. [snapshotFlow](#10-snapshotflow)
11. [Lifecycle-aware effects and collection](#11-lifecycle-aware-effects-and-collection)
12. [Choosing keys correctly](#12-choosing-keys-correctly)
13. [Decision guide: which API do I need?](#13-decision-guide-which-api-do-i-need)
14. [Where side effects should not live](#14-where-side-effects-should-not-live)
15. [Practical patterns](#15-practical-patterns)
16. [Testing effects](#16-testing-effects)
17. [Common pitfalls](#17-common-pitfalls)
18. [Cheat sheet](#18-cheat-sheet)
19. [Official references](#19-official-references)

---

## 1. What a side effect is

A **side effect** is any change to the state of the app or the outside world that happens outside the scope of a composable function: starting a coroutine, writing to a database, logging an analytics event, registering a listener, showing a snackbar, navigating, requesting focus, changing a window flag.

Composables should be **side-effect free** because Compose makes very few promises about *when* and *how often* a composable body runs:

| Property of composition | Consequence for code in the composable body |
| --- | --- |
| Recomposition can happen **very often** (every frame during an animation or scroll) | Work in the body is repeated many times |
| Recomposition can be **skipped** if inputs did not change | Work you expected to run may not run at all |
| Composables can run **in any order** and (potentially) in parallel | You cannot rely on one body running before another |
| Composition can be **discarded** (e.g. a newer state arrived mid-composition) | Work done in a discarded body "happened" for UI that never appeared |
| A composable **leaves** the composition (navigation, `if` turned false, lazy item scrolled off) | Anything it started keeps running unless something cancels it |

> **Key term:** an *effect* is a composable function that emits no UI and causes side effects to run **after a composition has been successfully applied**, under lifecycle control that Compose manages for you.

Every composable call site has a simple lifecycle: it **enters** the composition, is **recomposed** zero or more times, and **leaves** the composition. Effect APIs attach work to that lifecycle.

```text
 enter composition ──► recompose (0..n times) ──► leave composition
        │                     │                          │
  LaunchedEffect starts   SideEffect runs after    LaunchedEffect cancelled
  DisposableEffect setup  each applied recompose   DisposableEffect.onDispose
  produceState starts     keys changed? restart    rememberCoroutineScope cancelled
```

### The classic mistake

```kotlin
// WRONG: launches a new coroutine on EVERY recomposition
@Composable
fun Clock() {
    val scope = rememberCoroutineScope()
    var now by remember { mutableLongStateOf(System.currentTimeMillis()) }

    scope.launch {               // runs during composition
        while (true) {
            delay(1_000)
            now = System.currentTimeMillis() // triggers recomposition -> launches another loop
        }
    }
    Text("Time: $now")
}
```

Each state write causes a recomposition, which launches another infinite loop: an ever-growing pile of coroutines. The fix is to let an effect own the coroutine:

```kotlin
@Composable
fun Clock() {
    var now by remember { mutableLongStateOf(System.currentTimeMillis()) }

    LaunchedEffect(Unit) {       // started once when Clock enters, cancelled when it leaves
        while (true) {
            delay(1_000)
            now = System.currentTimeMillis()
        }
    }
    Text("Time: $now")
}
```

Other things that must never be done directly in a composable body: `viewModel.load()` (runs on every recomposition), `analytics.logEvent(...)`, `navController.navigate(...)`, `context.startActivity(...)`, registering listeners, blocking I/O.

### Guiding principles

1. **Keep effects UI-related.** Effects are glue between Compose and the Android/UI world. Data loading, validation, saving and retry logic belong in the ViewModel and data layer (see [section 14](#14-where-side-effects-should-not-live)).
2. **Do not break unidirectional data flow.** Effects read state and call callbacks; they should not become a hidden second source of truth.
3. **Pick the API by lifecycle need**: "start/stop with the composable", "run on user event", "setup + teardown", "after every recomposition".
4. **Choose keys deliberately.** Keys decide when an effect restarts; most effect bugs are key bugs ([section 12](#12-choosing-keys-correctly)).
5. **Clean up.** Anything registered must be unregistered; anything started must be cancellable.

---

## 2. The effect APIs at a glance

| API | Runs | Suspend? | Cleanup | Restarts when | Typical use |
| --- | --- | --- | --- | --- | --- |
| `LaunchedEffect(keys)` | Coroutine started after the call site enters composition | Yes | Coroutine cancelled on leave/restart | Any key changes (by `equals`) | Snackbar, animation, collecting a flow, delayed action |
| `rememberCoroutineScope()` | Whenever you call `scope.launch` (event handlers) | Yes | Scope cancelled on leave | Never (you launch manually) | `onClick` → scroll, open drawer, show snackbar |
| `rememberUpdatedState(value)` | Updates a `State` on every recomposition | No | None | Never restarts anything | Latest callback inside a long-lived effect |
| `DisposableEffect(keys)` | Synchronous setup after enter | No | `onDispose {}` (mandatory) | Any key changes | Listeners, observers, receivers, sensors |
| `SideEffect {}` | After **every** successful recomposition of the call site | No | None | Runs every time | Push Compose state into non-Compose objects |
| `produceState(initial, keys)` | Coroutine that writes to a returned `State<T>` | Yes | Cancelled on leave; `awaitDispose {}` | Any key changes | Turn callbacks/suspend calls into `State` |
| `derivedStateOf {}` | Recomputes when read states change | No | None | Read states change | Reduce recompositions (scroll → boolean) |
| `snapshotFlow {}` | Cold `Flow` emitting when read states change | Collected in a coroutine | Collection cancelled | Read states change | React to Compose state with Flow operators |
| `LifecycleEventEffect` / `LifecycleStartEffect` / `LifecycleResumeEffect` | On Android lifecycle events of `LocalLifecycleOwner` | No | `onStopOrDispose` / `onPauseOrDispose` | Keys or lifecycle owner change | Start/stop work only while visible |
| `collectAsStateWithLifecycle()` | Collects a Flow while lifecycle is at least `STARTED` | Yes (internally) | Stops when below min state | Flow/lifecycle changes | Observe ViewModel state |

Strictly speaking `derivedStateOf`, `rememberUpdatedState` and `snapshotFlow` are *state utilities* rather than effects, but they are almost always used together with effects, so they are covered here. `derivedStateOf` is also discussed in [Compose state](03-compose-state.md).

---

## 3. LaunchedEffect

### What it is

`LaunchedEffect` launches a coroutine scoped to the call site. The coroutine starts after the composition that contains the call is applied, is **cancelled when the call site leaves the composition**, and is **cancelled and relaunched when any key changes**.

```kotlin
LaunchedEffect(key1) { /* suspend block, receiver is CoroutineScope */ }
LaunchedEffect(key1, key2) { ... }
LaunchedEffect(key1, key2, key3) { ... }
LaunchedEffect(*keys) { ... }          // vararg overload
```

A keyless `LaunchedEffect { }` does not compile (it is a deprecated-with-error overload): Compose forces you to think about restart semantics.

| Event | What happens |
| --- | --- |
| Call site enters composition | Coroutine launched, block runs |
| Recomposition, keys equal (`equals`) to previous | Nothing; the running coroutine continues |
| Recomposition, any key changed | Running coroutine cancelled, new one launched with the new values |
| Call site leaves composition | Coroutine cancelled |

Execution details worth knowing:

- The coroutine runs on the **main thread** (the composition's dispatcher) and has a `MonotonicFrameClock` in its context, so Compose animation APIs (`Animatable.animateTo`, `LazyListState.animateScrollToItem`, `withFrameNanos`) work inside it.
- Because it runs on the main thread, **blocking calls freeze the UI**. Call main-safe suspend functions (Room, Retrofit, DataStore are main-safe) or wrap blocking code in `withContext(Dispatchers.IO)`.
- Cancellation is **cooperative**. Suspending calls (`delay`, `collect`, `withContext`, Retrofit/Room suspend functions) react to cancellation; a blocking call inside `withContext(Dispatchers.IO)` keeps running until it returns, its result is just discarded. Use `ensureActive()`/`yield()` in long CPU loops.
- It is tied to the **composition**, not to the Android lifecycle. When the app goes to the background the composition stays alive and the coroutine keeps running. When the Activity is recreated (rotation, dark mode switch) the whole composition is rebuilt, so `LaunchedEffect(Unit)` **runs again**. When you navigate away from a Navigation Compose destination its content leaves the composition; coming back runs the effect again.

### When to use

- Show a snackbar/toast or trigger navigation in response to a state value.
- Run a Compose animation in response to a state change.
- Collect a Flow of UI events (prefer the lifecycle-aware helper in [section 14](#142-one-time-ui-events)).
- Do a delayed or repeated action tied to a piece of UI being on screen (splash timeout, auto-advance carousel).
- Request focus when a screen appears.

### When NOT to use

- **Responding to a click**: you cannot call a composable from `onClick`; use [`rememberCoroutineScope`](#4-remembercoroutinescope).
- **Loading screen data that should survive rotation**: `LaunchedEffect(Unit) { viewModel.load() }` reloads on every configuration change and every return to the destination. Load in the ViewModel (`init`, or a `stateIn(WhileSubscribed)` flow). See [section 14.1](#141-data-loading-belongs-in-the-viewmodel).
- **Non-suspending setup that needs teardown**: use [`DisposableEffect`](#6-disposableeffect).
- **Pushing state to a non-Compose object after every recomposition**: use [`SideEffect`](#7-sideeffect).
- **Turning a callback API into `State`**: [`produceState`](#8-producestate) is more direct.

### Example: show a snackbar for an error message

The ViewModel exposes a message in its UI state; the UI shows it once and tells the ViewModel it was shown.

```kotlin
data class UserMessage(val id: Long, val text: String)

data class ProfileUiState(
    val name: String = "",
    val isLoading: Boolean = false,
    val userMessage: UserMessage? = null,
)

@Composable
fun ProfileScreen(
    uiState: ProfileUiState,
    onMessageShown: (Long) -> Unit,
    modifier: Modifier = Modifier,
) {
    val snackbarHostState = remember { SnackbarHostState() }
    val currentOnMessageShown by rememberUpdatedState(onMessageShown)

    // Keyed on the message: a new message restarts the effect, the same one does not.
    uiState.userMessage?.let { message ->
        LaunchedEffect(message.id) {
            snackbarHostState.showSnackbar(message.text) // suspends until dismissed
            currentOnMessageShown(message.id)
        }
    }

    Scaffold(
        modifier = modifier,
        snackbarHost = { SnackbarHost(snackbarHostState) },
    ) { padding ->
        ProfileContent(uiState, Modifier.padding(padding))
    }
}
```

Why keyed on `message.id` and not `message.text`: two consecutive errors with the same text ("Network error") would compare equal and the second would never be shown. An id makes each message unique.

### Example: animation triggered by state (shake on error)

```kotlin
@Composable
fun PinField(
    pin: String,
    errorCount: Int,          // incremented by the ViewModel on each wrong PIN
    onPinChange: (String) -> Unit,
) {
    val offsetX = remember { Animatable(0f) }

    LaunchedEffect(errorCount) {
        if (errorCount == 0) return@LaunchedEffect   // nothing to do on first composition
        offsetX.animateTo(
            targetValue = 0f,
            animationSpec = keyframes {
                durationMillis = 400
                -24f at 50
                24f at 100
                -16f at 175
                16f at 250
                0f at 400
            },
        )
    }

    OutlinedTextField(
        value = pin,
        onValueChange = onPinChange,
        modifier = Modifier.offset { IntOffset(offsetX.value.roundToInt(), 0) },
        label = { Text("PIN") },
    )
}
```

If the user fails again while the shake is running, `errorCount` changes, the running animation coroutine is cancelled and a new one starts: exactly the behavior you want. (For simple "animate to a target value" cases, `animateFloatAsState` and friends are simpler; use `LaunchedEffect` + `Animatable` when the animation is a *reaction to an event* or a sequence.)

### Example: restartable loop (pulse whose speed can change)

```kotlin
@Composable
fun PulsingDot(pulseRateMs: Long) {
    val alpha = remember { Animatable(1f) }

    LaunchedEffect(pulseRateMs) {     // new rate -> cancel old loop, start a new one
        while (isActive) {
            delay(pulseRateMs)
            alpha.animateTo(0f)
            alpha.animateTo(1f)
        }
    }

    Box(
        Modifier
            .size(16.dp)
            .graphicsLayer { this.alpha = alpha.value }
            .background(MaterialTheme.colorScheme.primary, CircleShape),
    )
}
```

### Example: collecting a Flow of events

```kotlin
@Composable
fun CheckoutScreen(viewModel: CheckoutViewModel, onOrderPlaced: (String) -> Unit) {
    val currentOnOrderPlaced by rememberUpdatedState(onOrderPlaced)

    LaunchedEffect(viewModel) {
        viewModel.events.collect { event ->
            when (event) {
                is CheckoutEvent.OrderPlaced -> currentOnOrderPlaced(event.orderId)
            }
        }
    }
    // ...
}
```

This works but keeps collecting while the app is in the background. The lifecycle-aware `ObserveAsEvents` helper in [section 14.2](#142-one-time-ui-events) is the production version.

### Example: keys as a trigger (retry)

A key does not have to be data the effect *uses*; it can be a counter that exists only to restart the effect:

```kotlin
@Composable
fun AvatarImage(url: String) {
    var attempt by remember(url) { mutableIntStateOf(0) }
    val result by produceState<LoadResult<ImageBitmap>>(LoadResult.Loading, url, attempt) {
        value = LoadResult.Loading
        value = runCatching { loadBitmap(url) }      // loadBitmap is a main-safe suspend fun
            .fold({ LoadResult.Success(it) }, { LoadResult.Error(it) })
    }

    when (val r = result) {
        LoadResult.Loading -> CircularProgressIndicator()
        is LoadResult.Success -> Image(r.data, contentDescription = null)
        is LoadResult.Error -> TextButton(onClick = { attempt++ }) { Text("Retry") }
    }
}
```

(`runCatching` also catches `CancellationException`; here that is harmless because the cancelled coroutine's write is thrown away, but in general rethrow it, see [pitfalls](#17-common-pitfalls). In a real app image loading is done by Coil; this shows the restart technique.)

### Pitfalls specific to LaunchedEffect

- **Stale captures with `Unit` keys**: `LaunchedEffect(Unit) { load(userId) }` uses the first `userId` forever. Either key on `userId` or, if it must not restart, read it through `rememberUpdatedState`.
- **Over-restarting**: keying on a value that changes every frame (scroll offset, text on every keystroke) restarts the coroutine constantly. Sometimes that is the point (debounce, [section 15.2](#152-debounced-search)); often it is a bug.
- **State written by the effect used as its own key**: `LaunchedEffect(state) { state = next }` cancels itself as soon as it writes. Drive state machines from the ViewModel.
- **Swallowing cancellation**: `catch (e: Exception)` around a suspend call also catches `CancellationException`; the coroutine then continues after it was cancelled. Rethrow it or catch narrower types.
- **Inside lazy list items** the effect runs every time the item is composed again (scrolled back into view).

---

## 4. rememberCoroutineScope

### What it is

`rememberCoroutineScope()` returns a `CoroutineScope` bound to the point in the composition where it is called. The same scope instance is returned across recompositions, and the scope is **cancelled when that call site leaves the composition**. Its context includes the main dispatcher and the frame clock, so you can call Compose suspend APIs from it.

```kotlin
val scope = rememberCoroutineScope()
Button(onClick = { scope.launch { /* suspend work */ } }) { Text("Go") }
```

`LaunchedEffect` is itself a composable, so it cannot be called from `onClick`. `rememberCoroutineScope` fills that gap: **launch coroutines from event handlers**, still cancelled automatically with the UI.

### When to use

- `onClick` / gesture callbacks that call suspend UI APIs: `drawerState.open()`, `sheetState.hide()`, `listState.animateScrollToItem(0)`, `pagerState.animateScrollToPage(n)`, `snackbarHostState.showSnackbar(...)`.
- Manually controlling the lifetime of a coroutine (start on one event, cancel on another), e.g. cancelling an animation when the user taps.

### When NOT to use

- **In the composable body** (the classic mistake from [section 1](#the-classic-mistake)). If the work should start because the UI appeared or a value changed, use `LaunchedEffect`.
- **Work that must finish even if the user leaves the screen**: saving a form, sending a message, a payment. If the user presses Save and immediately goes back, the UI scope is cancelled and the save is lost. Call a ViewModel function instead (it uses `viewModelScope`), or WorkManager for work that must survive the process ([Services and background work](11-services-background-work.md)).
- **Inside a `LaunchedEffect`**: the effect already has a scope; use `launch { }` on it directly. Wrapping in another scope's `launch` detaches the child from the effect's restart/cancel semantics.
- **Never use `GlobalScope`** as an alternative: it outlives the UI and leaks.

### Example: drawer, scroll-to-top and snackbar with undo

```kotlin
@Composable
fun InboxScreen(
    uiState: InboxUiState,
    onArchive: (Long) -> Unit,
    onUndoArchive: (Long) -> Unit,
) {
    val scope = rememberCoroutineScope()
    val drawerState = rememberDrawerState(DrawerValue.Closed)
    val listState = rememberLazyListState()
    val snackbarHostState = remember { SnackbarHostState() }

    val showScrollToTop by remember {
        derivedStateOf { listState.firstVisibleItemIndex > 0 }
    }

    ModalNavigationDrawer(drawerState = drawerState, drawerContent = { InboxDrawer() }) {
        Scaffold(
            topBar = {
                TopAppBar(
                    title = { Text("Inbox") },
                    navigationIcon = {
                        IconButton(onClick = { scope.launch { drawerState.open() } }) {
                            Icon(Icons.Default.Menu, contentDescription = "Open menu")
                        }
                    },
                )
            },
            snackbarHost = { SnackbarHost(snackbarHostState) },
            floatingActionButton = {
                AnimatedVisibility(visible = showScrollToTop) {
                    FloatingActionButton(onClick = { scope.launch { listState.animateScrollToItem(0) } }) {
                        Icon(Icons.Default.KeyboardArrowUp, contentDescription = "Scroll to top")
                    }
                }
            },
        ) { padding ->
            LazyColumn(state = listState, contentPadding = padding) {
                items(uiState.emails, key = { it.id }) { email ->
                    EmailRow(
                        email = email,
                        onArchive = {
                            onArchive(email.id)               // the real work: ViewModel
                            scope.launch {                    // the UI feedback: local scope
                                val result = snackbarHostState.showSnackbar(
                                    message = "Archived",
                                    actionLabel = "Undo",
                                    duration = SnackbarDuration.Short,
                                )
                                if (result == SnackbarResult.ActionPerformed) onUndoArchive(email.id)
                            }
                        },
                    )
                }
            }
        }
    }
}
```

Note the split: archiving is delegated to the ViewModel (must not be cancelled); only the snackbar lives in the UI scope.

### Cancel the job, never the scope

```kotlin
@Composable
fun AutoScrollingTicker(items: List<String>) {
    val scope = rememberCoroutineScope()
    val listState = rememberLazyListState()
    var tickerJob by remember { mutableStateOf<Job?>(null) }

    Column {
        Row {
            Button(onClick = {
                tickerJob?.cancel()
                tickerJob = scope.launch {
                    while (true) {
                        delay(2_000)
                        val next = (listState.firstVisibleItemIndex + 1) % items.size
                        listState.animateScrollToItem(next)
                    }
                }
            }) { Text("Start") }
            Button(
                onClick = { tickerJob?.cancel(); tickerJob = null },
                enabled = tickerJob != null,
            ) { Text("Stop") }
        }
        LazyRow(state = listState) { items(items) { Text(it, Modifier.padding(16.dp)) } }
    }
}
```

Calling `scope.cancel()` or `scope.coroutineContext.job.cancel()` (as one of the original examples did for a "Cancel download" button) cancels the **scope itself**: every later `scope.launch` is dead on arrival and nothing works until the composable leaves and re-enters the composition. Keep a reference to the `Job` and cancel that.

### Pitfalls

- Launching from composition instead of from a callback.
- Using it for work that must outlive the screen (lost saves).
- Cancelling the scope instead of the job.
- "Always pair `rememberCoroutineScope` with a `DisposableEffect` to clean up": unnecessary, the scope is cancelled automatically when the call site leaves.
- Multiple `rememberCoroutineScope()` calls in one composable are harmless but pointless; one scope per composable is enough. Sequential work goes in one `launch { a(); b() }`.

---

## 5. rememberUpdatedState

### What it is

`rememberUpdatedState(value)` returns a `State<T>` that is updated to the latest `value` on every recomposition **without being a key** of anything. A long-lived effect can read the current value through it instead of the value captured when the effect started.

Its implementation is essentially:

```kotlin
@Composable
fun <T> rememberUpdatedState(newValue: T): State<T> =
    remember { mutableStateOf(newValue) }.apply { value = newValue }
```

### The problem it solves

A lambda passed to `LaunchedEffect`/`DisposableEffect` captures values at the moment the effect starts. If the effect should not restart when a value changes, the effect keeps using the old one:

```kotlin
@Composable
fun LandingScreen(onTimeout: () -> Unit) {
    LaunchedEffect(Unit) {
        delay(SplashWaitTimeMillis)
        onTimeout()     // BUG: the onTimeout from the first composition, maybe stale
    }
}
```

Adding `onTimeout` as a key would restart the timer whenever the parent passes a new lambda (and with strong skipping, a lambda that captures changing values *is* a new instance when those values change). The right answer:

```kotlin
private const val SplashWaitTimeMillis = 2_000L

@Composable
fun LandingScreen(onTimeout: () -> Unit, modifier: Modifier = Modifier) {
    // Always refers to the latest onTimeout passed to this composable
    val currentOnTimeout by rememberUpdatedState(onTimeout)

    // Tied to the call site's lifetime: does not restart when LandingScreen recomposes
    LaunchedEffect(true) {
        delay(SplashWaitTimeMillis)
        currentOnTimeout()
    }

    Box(modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
        Image(painterResource(R.drawable.ic_logo), contentDescription = null)
    }
}
```

`LaunchedEffect(true)` and `LaunchedEffect(Unit)` are equivalent: a constant key that never changes, meaning "run once per time this call site enters the composition". Treat a constant key like `while (true)`: legitimate, but pause and confirm that "never restart" is really what you want.

### When to use

| Situation | Example |
| --- | --- |
| Callback invoked from an effect that must not restart | Splash timeout, auto-dismiss, polling callback |
| Callback invoked from a listener registered in `DisposableEffect` | Lifecycle observer calling `onStart`/`onStop` |
| Value read by a long-running loop that should pick up changes live | Polling interval, threshold, config |
| Callback used inside `Modifier.pointerInput(Unit)` | `detectTapGestures { currentOnTap(it) }` |
| Generic reusable helpers taking callbacks | `ObserveAsEvents`, `SystemBroadcastReceiver` |

### When NOT to use

- When a change **should** restart the effect: `userId` for loading a user, `query` for a search. Use it as a key.
- For values used only during composition (just use the parameter).
- Inside `onClick` lambdas: event handlers are recreated/updated on recomposition and always see current values.

### Example: polling with a live interval

```kotlin
@Composable
fun LivePriceTicker(
    intervalMs: Long,                    // can change from settings without restarting
    onRefresh: suspend () -> Unit,
) {
    val currentInterval by rememberUpdatedState(intervalMs)
    val currentOnRefresh by rememberUpdatedState(onRefresh)

    LaunchedEffect(Unit) {
        while (isActive) {
            currentOnRefresh()
            delay(currentInterval)       // read at each iteration -> picks up changes
        }
    }
}
```

Read the delegated property **inside** the loop. Copying it into a local before the loop (`val interval = currentInterval`) reintroduces the stale-capture bug. (For real polling, prefer doing it in the ViewModel and stopping it in the background, see [section 15.3](#153-timers-countdowns-and-polling).)

### Example: pointer input

```kotlin
@Composable
fun DoubleTapLikeArea(onDoubleTap: () -> Unit, content: @Composable () -> Unit) {
    val currentOnDoubleTap by rememberUpdatedState(onDoubleTap)
    Box(
        Modifier.pointerInput(Unit) {         // gesture detector is not restarted
            detectTapGestures(onDoubleTap = { currentOnDoubleTap() })
        },
    ) { content() }
}
```

### Pitfalls

- The "fix" seen in one original example, wrapping both config and processor in `rememberUpdatedState` and running `while (true) { process() }` with **no suspension point**, is an infinite busy loop on the main thread. Every long-running loop needs a `delay`/suspending call.
- Not a replacement for keys. If you find yourself wrapping *everything* in `rememberUpdatedState`, the effect probably should have proper keys.
- Strong skipping mode does not remove the need for it: it memoizes lambdas, but a lambda capturing a changed value is still a new instance, and an effect that started earlier still holds the old one.

---

## 6. DisposableEffect

### What it is

`DisposableEffect` runs **synchronous setup** when the call site enters the composition (or its keys change) and requires an `onDispose { }` block that runs when the call site leaves the composition **or before the effect restarts because a key changed**.

```kotlin
DisposableEffect(key1, key2) {
    // setup: register, acquire, start
    onDispose {
        // teardown: unregister, release, stop
    }
}
```

The block must end with `onDispose` (its return type is `DisposableEffectResult`); omitting it does not compile.

| Event | What happens |
| --- | --- |
| Enter composition | Setup block runs |
| Keys unchanged on recomposition | Nothing |
| Any key changed | **Old** `onDispose` runs, then setup runs again with the new values |
| Leave composition | `onDispose` runs |

It is not a coroutine: no `suspend` calls inside. Effects are set up in composition order and disposed in reverse order.

### When to use

Anything with a **register/unregister** or **acquire/release** pair:

- Lifecycle observers, `OnBackPressedCallback`s, `ViewTreeObserver` listeners.
- `BroadcastReceiver`s, sensor listeners, location callbacks, `NetworkCallback`s.
- Media players, camera bindings, wake/screen-on flags, orientation locks.
- Objects from non-Compose SDKs that need `close()`/`release()`.

### When NOT to use

- Nothing to clean up: an empty `onDispose {}` is a smell. Use `LaunchedEffect` (async work) or `SideEffect` (sync publish).
- The setup must **suspend** (e.g. awaiting a connection): use `LaunchedEffect` with `try { awaitCancellation() } finally { cleanup() }`:

  ```kotlin
  LaunchedEffect(deviceId) {
      val connection = bleClient.connect(deviceId)    // suspend
      try {
          awaitCancellation()                         // keep it open while composed
      } finally {
          connection.close()                          // runs on leave or key change
      }
  }
  ```

- The resource should follow the **Android** lifecycle (stop when backgrounded) rather than composition: use `LifecycleStartEffect`/`LifecycleResumeEffect` ([section 11](#11-lifecycle-aware-effects-and-collection)).
- The resource belongs to a View hosted with `AndroidView`: use its `onRelease` parameter ([section 15.8](#158-view-interop-and-players)).

### Example: lifecycle observer (analytics on start/stop)

```kotlin
import androidx.lifecycle.compose.LocalLifecycleOwner

@Composable
fun HomeScreen(
    onStart: () -> Unit,   // send the "started" analytics event
    onStop: () -> Unit,    // send the "stopped" analytics event
    lifecycleOwner: LifecycleOwner = LocalLifecycleOwner.current,
) {
    // Latest callbacks, without restarting the effect when they change
    val currentOnStart by rememberUpdatedState(onStart)
    val currentOnStop by rememberUpdatedState(onStop)

    // If lifecycleOwner changes, dispose and reset the effect
    DisposableEffect(lifecycleOwner) {
        val observer = LifecycleEventObserver { _, event ->
            when (event) {
                Lifecycle.Event.ON_START -> currentOnStart()
                Lifecycle.Event.ON_STOP -> currentOnStop()
                else -> Unit
            }
        }
        lifecycleOwner.lifecycle.addObserver(observer)
        onDispose { lifecycleOwner.lifecycle.removeObserver(observer) }
    }

    /* Home screen content */
}
```

`LocalLifecycleOwner` lives in `androidx.lifecycle.compose` (artifact `lifecycle-runtime-compose`); the old `androidx.compose.ui.platform.LocalLifecycleOwner` is deprecated. For this specific need, `LifecycleEventEffect` or `LifecycleStartEffect` ([section 11](#11-lifecycle-aware-effects-and-collection)) is shorter.

### Example: sensor exposed as state

```kotlin
@Composable
fun rememberAmbientLight(): State<Float?> {
    val context = LocalContext.current
    val lux = remember { mutableStateOf<Float?>(null) }

    DisposableEffect(context) {
        val sensorManager = context.getSystemService(SensorManager::class.java)
        val sensor = sensorManager.getDefaultSensor(Sensor.TYPE_LIGHT)
        val listener = object : SensorEventListener {
            override fun onSensorChanged(event: SensorEvent) { lux.value = event.values[0] }
            override fun onAccuracyChanged(sensor: Sensor, accuracy: Int) = Unit
        }
        if (sensor != null) {
            sensorManager.registerListener(listener, sensor, SensorManager.SENSOR_DELAY_NORMAL)
        }
        onDispose { sensorManager.unregisterListener(listener) }
    }
    return lux
}
```

Sensors drain the battery while registered, and a `DisposableEffect` keeps the listener registered while the app is in the background. For sensors, location and camera, prefer `LifecycleResumeEffect` (or `LifecycleStartEffect`) so they stop when the screen is not visible.

### Example: BroadcastReceiver helper

```kotlin
@Composable
fun SystemBroadcastReceiver(
    systemAction: String,
    onSystemEvent: (Intent?) -> Unit,
) {
    val context = LocalContext.current
    val currentOnSystemEvent by rememberUpdatedState(onSystemEvent)

    DisposableEffect(context, systemAction) {
        val receiver = object : BroadcastReceiver() {
            override fun onReceive(context: Context?, intent: Intent?) {
                currentOnSystemEvent(intent)
            }
        }
        ContextCompat.registerReceiver(
            context,
            receiver,
            IntentFilter(systemAction),
            ContextCompat.RECEIVER_NOT_EXPORTED,
        )
        onDispose { context.unregisterReceiver(receiver) }
    }
}

// Usage
@Composable
fun BatteryAwareBanner() {
    var isCharging by remember { mutableStateOf(false) }
    SystemBroadcastReceiver(Intent.ACTION_BATTERY_CHANGED) { intent ->
        val status = intent?.getIntExtra(BatteryManager.EXTRA_STATUS, -1) ?: -1
        isCharging = status == BatteryManager.BATTERY_STATUS_CHARGING ||
            status == BatteryManager.BATTERY_STATUS_FULL
    }
    if (isCharging) Text("Charging")
}
```

Use `ContextCompat.registerReceiver` with an explicit exported flag: since Android 14, runtime-registered receivers must declare whether they are exported. Protected system broadcasts are still delivered to non-exported receivers.

### Example: keep the screen on while a composable is visible

```kotlin
@Composable
fun KeepScreenOn() {
    val view = LocalView.current
    DisposableEffect(view) {
        view.keepScreenOn = true
        onDispose { view.keepScreenOn = false }
    }
}

// Usage: inside a video or recipe-steps screen
if (uiState.isPlaying) KeepScreenOn()
```

Recent Compose UI versions also ship a `Modifier.keepScreenOn()`; if it is available in your BOM, prefer it.

### Conditional effects: use composition, not flags

The original guides contained a "key-based cleanup" example that tried to start/stop tracking with an `if` inside the setup and another `if` in `onDispose`. Because `onDispose` captures the old key value, that logic is confusing and easy to get wrong. Two clean options:

```kotlin
// Option A: let the effect enter/leave the composition with the condition
if (isTracking) {
    DisposableEffect(Unit) {
        tracker.start()
        onDispose { tracker.stop() }
    }
}

// Option B: key on the condition and only register when true
DisposableEffect(isTracking) {
    if (!isTracking) return@DisposableEffect onDispose { }
    tracker.start()
    onDispose { tracker.stop() }   // runs when isTracking becomes false or on leave
}
```

### Pitfalls

- **Missing keys for captured objects**: if the setup uses `context`, `lifecycleOwner`, `view`, a player or an id, key on it, otherwise a new one is ignored and the old one leaks.
- **Unregistering a different instance**: create the listener inside the setup block and unregister that exact instance. Storing listeners in `mutableStateOf` (as several originals did) is unnecessary and risks unregistering a newer one.
- **Holding resources in Compose state for no reason**: `var player by remember { mutableStateOf<MediaPlayer?>(null) }` causes recompositions on assignment; non-UI objects go in `remember { }` or plain locals.
- **Heavy or blocking work in setup/dispose**: both run on the main thread during the apply phase. `MediaPlayer.prepare()`, `ProcessCameraProvider.getInstance(context).get()` and file I/O block the UI; use the async variants (`prepareAsync`, `await()` in a `LaunchedEffect`).
- **Casting `LocalContext.current` to `LifecycleOwner`/`Activity`**: the context can be a `ContextWrapper`. Use `LocalLifecycleOwner.current` and `LocalActivity.current` (activity-compose).
- **Calling callbacks captured at setup**: use `rememberUpdatedState` for any callback invoked from the listener.

---

## 7. SideEffect

### What it is

`SideEffect { }` runs its block **after every successful recomposition of the composable that contains it** (and after the initial composition). It is the safe place to publish Compose state to objects that are not managed by Compose, because it only runs when the composition has actually been applied; a discarded composition never triggers it.

```kotlin
SideEffect {
    externalObject.property = composeStateValue
}
```

It is synchronous, has no keys and no cleanup.

### When to use

- Keep a non-Compose object in sync with Compose state: analytics user properties, a legacy View controller, a map SDK's padding, system bar appearance.
- Lightweight debug logging of recompositions (debug builds only; the Layout Inspector's recomposition counts are usually better).

### When NOT to use

- **Writing Compose state** read by the same composition: `SideEffect { count++ }` triggers another recomposition, which runs the SideEffect again: an infinite recomposition loop. (Two original examples did exactly this to "count renders".)
- **One-time events** such as a `screen_view` analytics event: SideEffect fires on every recomposition, so you would log dozens of screen views. Use `LaunchedEffect(screenName)` or, better, log screen views from a navigation listener.
- **I/O, network, database, heavy computation**: it runs on the main thread during the apply phase.
- **Suspend work**: not a coroutine; use `LaunchedEffect`.
- **Reading CompositionLocals**: `LocalContext.current` cannot be called inside the block (it is not composable). Read it in the composable body and capture the value.

### Example: analytics user property (official pattern)

```kotlin
@Composable
fun rememberAnalytics(user: User): FirebaseAnalytics {
    val context = LocalContext.current
    val analytics = remember(context) { FirebaseAnalytics.getInstance(context) }

    // On every successful composition, reflect the latest user type
    SideEffect {
        analytics.setUserProperty("userType", user.userType)
    }
    return analytics
}
```

Setting the same property repeatedly is cheap and idempotent, which is exactly the profile SideEffect needs.

### Example: status bar icon color from the theme

```kotlin
@Composable
fun AppTheme(darkTheme: Boolean = isSystemInDarkTheme(), content: @Composable () -> Unit) {
    val colorScheme = if (darkTheme) darkColorScheme() else lightColorScheme()
    val view = LocalView.current
    if (!view.isInEditMode) {
        SideEffect {
            val window = (view.context as Activity).window
            WindowCompat.getInsetsController(window, view).isAppearanceLightStatusBars = !darkTheme
        }
    }
    MaterialTheme(colorScheme = colorScheme, content = content)
}
```

(With `enableEdgeToEdge()` in the Activity, system bar styling is usually handled for you; this pattern is for apps that must override it.) Note the original "theme sync" example, which assigned `MaterialTheme.colorScheme = ...` inside a SideEffect: that property is read-only and the code does not compile. Themes change by passing a different `colorScheme` to `MaterialTheme`.

### Pitfalls

- State writes inside SideEffect (loops).
- Expecting it to run "once": it runs after every recomposition of that scope.
- Expecting it to run on *every app recomposition*: it runs only when its own enclosing composable recomposes.

---

## 8. produceState

### What it is

`produceState` launches a coroutine scoped to the composition that produces values into a returned `State<T>`. It is shorthand for `remember { mutableStateOf(initial) }` + `LaunchedEffect(keys) { ... }`:

```kotlin
@Composable
fun <T> produceState(
    initialValue: T,
    vararg keys: Any?,
    producer: suspend ProduceStateScope<T>.() -> Unit,
): State<T>
```

- Inside the producer, assign `value = ...` as often as you like; equal values do not cause recomposition (`mutableStateOf` uses structural equality).
- The producer is cancelled when the call site leaves or a key changes.
- For **callback-based** (non-suspending) sources, call `awaitDispose { unregister() }` at the end: it suspends until cancellation and then runs the cleanup.
- `collectAsState()` is itself implemented with `produceState`.

### When to use

- Turn a one-shot suspend call into `State` for a small, UI-local need.
- Turn a callback/listener API into `State` with automatic cleanup.
- Build reusable `rememberXxx()`/`produceXxx()` helpers that return `State`.

### When NOT to use

- You already have a `Flow`/`StateFlow`: use `collectAsStateWithLifecycle()`.
- The data is screen data that should survive configuration changes and be testable: produce it in the ViewModel.
- The source is app-wide (connectivity, auth state): expose it as a `Flow` from a repository with `callbackFlow` ([Kotlin Flow](06-kotlin-flow.md)) so multiple screens share one registration.

### Example: suspend loader with a result type

Kotlin's `Result` has no `Loading` state (the original example used `Result.Loading`, which does not exist), so define a small sealed type:

```kotlin
sealed interface LoadResult<out T> {
    data object Loading : LoadResult<Nothing>
    data class Success<T>(val data: T) : LoadResult<T>
    data class Error(val throwable: Throwable) : LoadResult<Nothing>
}

@Composable
fun produceArticle(
    articleId: String,
    repository: ArticleRepository,
): State<LoadResult<Article>> =
    // Restarts if articleId or repository changes
    produceState<LoadResult<Article>>(initialValue = LoadResult.Loading, articleId, repository) {
        value = try {
            LoadResult.Success(repository.getArticle(articleId))
        } catch (e: CancellationException) {
            throw e
        } catch (e: Exception) {
            LoadResult.Error(e)
        }
    }

@Composable
fun ArticleScreen(articleId: String, repository: ArticleRepository) {
    val article by produceArticle(articleId, repository)
    when (val a = article) {
        LoadResult.Loading -> CircularProgressIndicator()
        is LoadResult.Error -> Text("Could not load the article")
        is LoadResult.Success -> ArticleBody(a.data)
    }
}
```

### Example: callback API with awaitDispose (network status)

```kotlin
@Composable
fun rememberIsOnline(): State<Boolean> {
    val context = LocalContext.current
    return produceState(initialValue = context.isCurrentlyOnline(), context) {
        val cm = context.getSystemService(ConnectivityManager::class.java)
        val callback = object : ConnectivityManager.NetworkCallback() {
            override fun onAvailable(network: Network) { value = true }
            override fun onLost(network: Network) { value = false }
        }
        cm.registerDefaultNetworkCallback(callback)
        awaitDispose { cm.unregisterNetworkCallback(callback) }
    }
}

private fun Context.isCurrentlyOnline(): Boolean {
    val cm = getSystemService(ConnectivityManager::class.java)
    val caps = cm.getNetworkCapabilities(cm.activeNetwork) ?: return false
    return caps.hasCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET)
}
```

Requires the `ACCESS_NETWORK_STATE` permission. Snapshot state may be written from the callback's background thread. For use in more than one screen, move this into a `NetworkMonitor` class exposing `Flow<Boolean>` via `callbackFlow`.

### Example: ticking clock

```kotlin
@Composable
fun produceCurrentTime(tickMs: Long = 1_000): State<Instant> =
    produceState(initialValue = Instant.now(), tickMs) {
        while (true) {
            delay(tickMs)
            value = Instant.now()
        }
    }
```

---

## 9. derivedStateOf

`derivedStateOf` is covered in depth in [Compose state](03-compose-state.md); here is what matters when working with effects.

### What it is

`derivedStateOf { calculation }` creates a `State` whose value is computed from other `State` objects read inside the block. It recomputes when those states change, but **readers are only invalidated when the result changes**. Wrap it in `remember` so the derived state object survives recomposition.

### When to use

When an input changes **more often than the UI needs to update**, similar to `Flow.distinctUntilChanged()`:

- Scroll position (changes every frame) → "show the scroll-to-top button?" (changes once).
- Text field content → "is the form valid?" (changes rarely).
- A large list in state → "number of selected items above threshold?".

### Example: scroll-to-top button (correct usage)

```kotlin
@Composable
fun MessageList(messages: List<Message>, modifier: Modifier = Modifier) {
    Box(modifier) {
        val listState = rememberLazyListState()
        val scope = rememberCoroutineScope()

        LazyColumn(state = listState) {
            items(messages, key = { it.id }) { MessageRow(it) }
        }

        // firstVisibleItemIndex changes on every scrolled item; the boolean rarely changes
        val showButton by remember {
            derivedStateOf { listState.firstVisibleItemIndex > 0 }
        }

        AnimatedVisibility(visible = showButton, modifier = Modifier.align(Alignment.BottomEnd)) {
            ScrollToTopButton(onClick = { scope.launch { listState.animateScrollToItem(0) } })
        }
    }
}
```

### When it is useless (or wrong)

```kotlin
// DO NOT USE: fullName changes exactly as often as its inputs, so derivedStateOf is pure overhead
var firstName by remember { mutableStateOf("") }
var lastName by remember { mutableStateOf("") }
val fullNameBad by remember { derivedStateOf { "$firstName $lastName" } }  // Bad
val fullNameGood = "$firstName $lastName"                                  // Good
```

```kotlin
// DO NOT USE: items is a plain parameter, not State; derivedStateOf has nothing to observe
@Composable
fun CartSummary(items: List<CartItem>) {
    val totalBad by remember(items) { derivedStateOf { items.sumOf { it.price } } }  // Bad
    val total = remember(items) { items.sumOf { it.price } }  // Good: plain memoization
    // ...or just compute it if the list is small, or (best) compute it in the ViewModel
    Text("Total: ${total.formatAsCurrency()}")
}
```

### Keys pitfall: reading non-state values

If the block reads a plain parameter, that parameter must be a `remember` key, otherwise the derived state keeps using the first value:

```kotlin
@Composable
fun ScrollToTopFab(listState: LazyListState, threshold: Int) {
    val visible by remember(threshold) {          // threshold is not State -> key it
        derivedStateOf { listState.firstVisibleItemIndex > threshold }
    }
    // ...
}
```

---

## 10. snapshotFlow

### What it is

`snapshotFlow { block }` converts reads of Compose `State` into a cold `Flow`. When collected, it runs the block, emits the result, and then re-runs the block and emits again whenever any `State` read inside it changes, **skipping results equal to the previous emission**. This gives you the full Flow operator toolbox (`map`, `filter`, `debounce`, `collectLatest`...) for Compose state.

It is typically collected inside a `LaunchedEffect` keyed on the state object being observed.

### When to use

- Analytics/logging based on scroll or pager position.
- Triggering "load more" when the user nears the end of a list.
- Debouncing a text field state before calling back.
- Reacting to `PagerState.currentPage`, `DrawerState.currentValue`, `SheetState` changes.

### When NOT to use

- When you just need to *display* a value: read the state directly.
- When you need a derived value for UI: `derivedStateOf`.
- Reading values that are not snapshot state (plain properties, `LiveData`): changes will not be observed.

### Example: analytics after scrolling past the first item

```kotlin
@Composable
fun FeedList(items: List<FeedItem>, analytics: AnalyticsService) {
    val listState = rememberLazyListState()

    LazyColumn(state = listState) {
        items(items, key = { it.id }) { FeedRow(it) }
    }

    LaunchedEffect(listState) {
        snapshotFlow { listState.firstVisibleItemIndex }
            .map { index -> index > 0 }
            .distinctUntilChanged()          // needed: map can produce repeated `true`
            .filter { it }
            .collect { analytics.sendScrolledPastFirstItemEvent() }
    }
}
```

### Example: infinite scroll / pagination trigger

```kotlin
@Composable
fun PagedList(
    items: List<Product>,
    isLoadingMore: Boolean,
    onLoadMore: () -> Unit,
    prefetchDistance: Int = 5,
) {
    val listState = rememberLazyListState()
    val currentOnLoadMore by rememberUpdatedState(onLoadMore)

    LazyColumn(state = listState) {
        items(items, key = { it.id }) { ProductRow(it) }
        if (isLoadingMore) item { CircularProgressIndicator(Modifier.padding(16.dp)) }
    }

    LaunchedEffect(listState, prefetchDistance) {
        snapshotFlow {
            val info = listState.layoutInfo
            val lastVisible = info.visibleItemsInfo.lastOrNull()?.index ?: 0
            info.totalItemsCount > 0 && lastVisible >= info.totalItemsCount - prefetchDistance
        }
            .distinctUntilChanged()
            .filter { it }
            .collect { currentOnLoadMore() }   // ViewModel ignores calls while already loading
    }
}
```

For server-backed lists, Paging 3 with `collectAsLazyPagingItems()` handles this for you; this pattern is for simple custom pagination.

### Example: report pager page changes

```kotlin
val pagerState = rememberPagerState(pageCount = { pages.size })
LaunchedEffect(pagerState) {
    snapshotFlow { pagerState.settledPage }
        .collect { page -> analytics.logPageViewed(pages[page].id) }
}
```

---

## 11. Lifecycle-aware effects and collection

### Composition lifecycle is not the Android lifecycle

A composable stays in the composition while its Activity is in the background (`STOPPED`). Consequently:

- `LaunchedEffect` loops keep running in the background (polling, timers).
- `collectAsState()` keeps collecting upstream flows in the background (wasting location updates, database queries, network streams).
- `DisposableEffect` listeners (sensors, location) stay registered.

The `androidx.lifecycle:lifecycle-runtime-compose` artifact provides APIs that follow the `LocalLifecycleOwner` instead. In Navigation Compose, each back stack entry is the `LocalLifecycleOwner` of its destination, so these APIs follow the *destination's* lifecycle (only `RESUMED` when it is the visible screen). Add the dependency through the version catalog as described in [Project setup](01-project-setup.md).

### collectAsStateWithLifecycle

The default way to observe ViewModel state:

```kotlin
import androidx.lifecycle.compose.collectAsStateWithLifecycle

@Composable
fun OrdersRoute(viewModel: OrdersViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    OrdersScreen(uiState = uiState, onRefresh = viewModel::refresh)
}
```

- Collects only while the lifecycle is at least `minActiveState` (default `Lifecycle.State.STARTED`), stops below it and restarts when it comes back.
- On a `StateFlow` it uses `.value` as the initial value; for a plain `Flow` pass `initialValue`.
- Combined with `stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), initial)` in the ViewModel, upstream work stops 5 s after the app goes to the background and does not restart on rotation. See [ViewModel and UI state](05-viewmodel-ui-state.md) and [Kotlin Flow](06-kotlin-flow.md).
- `collectAsState()` is the lifecycle-unaware version: use it only in multiplatform code or where the flow must be collected in the background on purpose.

### LifecycleEventEffect

Runs a block when a specific lifecycle event occurs:

```kotlin
@Composable
fun NotificationsScreen(viewModel: NotificationsViewModel) {
    // Re-check every time the screen comes back (e.g. user returns from system settings)
    LifecycleEventEffect(Lifecycle.Event.ON_RESUME) {
        viewModel.refreshPermissionState()
    }
    // ...
}
```

It cannot be used with `ON_DESTROY`: the composition is disposed before that event is dispatched, so the call throws. Use `DisposableEffect`'s `onDispose` for teardown.

### LifecycleStartEffect and LifecycleResumeEffect

Paired start/stop and resume/pause effects with mandatory cleanup, the lifecycle-aware equivalent of `DisposableEffect`:

```kotlin
// LocationTracker and ScannerSession are your own wrappers around platform/SDK APIs
@Composable
fun LocationTrackingScreen(tracker: LocationTracker, onLocation: (Location) -> Unit) {
    val currentOnLocation by rememberUpdatedState(onLocation)

    // Start when the screen is STARTED, stop when it STOPs or leaves the composition.
    LifecycleStartEffect(tracker) {
        val listener = LocationListener { location -> currentOnLocation(location) }
        tracker.addListener(listener)
        onStopOrDispose { tracker.removeListener(listener) }
    }
}

@Composable
fun BarcodeScannerScreen(session: ScannerSession) {
    // Camera and sensors: only while RESUMED (not while a dialog or another app covers it)
    LifecycleResumeEffect(session) {
        session.start()
        onPauseOrDispose { session.stop() }
    }
}
```

- Keys are required (pass `Unit` if nothing varies); like `DisposableEffect`, a changed key runs the cleanup and then the effect again.
- The `onStopOrDispose`/`onPauseOrDispose` block runs on the lifecycle event **or** when the call site leaves the composition, whichever comes first.

### Collecting flows only while visible (repeatOnLifecycle)

For things that are not state (events) or loops that should pause in the background:

```kotlin
val lifecycleOwner = LocalLifecycleOwner.current
LaunchedEffect(lifecycleOwner) {
    lifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        // cancelled on STOP, relaunched on START
        tickerFlow.collect { /* ... */ }
    }
}
```

### Which one?

| Need | API |
| --- | --- |
| Display a Flow/StateFlow from the ViewModel | `collectAsStateWithLifecycle()` |
| Run something on a specific event (`ON_RESUME`, `ON_PAUSE`...) | `LifecycleEventEffect(event)` |
| Start on `ON_START`, stop on `ON_STOP` | `LifecycleStartEffect(keys)` |
| Start on `ON_RESUME`, stop on `ON_PAUSE` (camera, sensors) | `LifecycleResumeEffect(keys)` |
| Collect events or run a loop only while visible | `LaunchedEffect` + `repeatOnLifecycle` |
| Observe several events with custom logic | `DisposableEffect` + `LifecycleEventObserver` |

---

## 12. Choosing keys correctly

Keys apply to `LaunchedEffect`, `DisposableEffect`, `produceState`, `LifecycleStartEffect`/`LifecycleResumeEffect` and `remember`. On each recomposition Compose compares each key with its previous value using `equals()`; if any differs, the effect is cancelled/disposed and started again.

### Rules of thumb

1. **Every value used inside the effect that can change must be either a key or read through `rememberUpdatedState`.**
   - Key it if a change **should restart** the work (`userId` for loading, `lifecycleOwner` for an observer, `context` for a receiver).
   - Wrap it with `rememberUpdatedState` if a change should be **picked up without restarting** (callbacks, live config).
2. Values created with `remember { }` without keys never change identity and do not need to be keys (e.g. `SnackbarHostState`, `Animatable`). State holders such as `listState` are often used as keys anyway, which is harmless and documents intent.
3. Constant keys (`Unit`, `true`) mean "once per entry into the composition". Make sure that is what you want.
4. Prefer **stable, small, meaningful** keys: ids over whole objects, values over lambdas.

### Key choice table

| Key | Restarts when | Good for | Watch out |
| --- | --- | --- | --- |
| `Unit` / `true` | Never (only on re-entry) | Splash timers, one-time focus, collecting a VM event flow | Stale captures; reruns after rotation/navigation back |
| An id (`userId`, `message.id`) | The id changes | Loading/observing a specific entity, one-shot messages | Two different events with the same id will not re-trigger |
| A whole data object (`user`) | Any field changes (`equals`) | When any field change really requires a restart | Over-restarting when unrelated fields change |
| A value that changes every frame (scroll offset, text) | Constantly | Debounce-by-restart on purpose | Accidental thrash; use `snapshotFlow` inside a stable effect instead |
| A lambda (`onDone`) | Whenever the lambda instance changes | Rarely correct | Use `rememberUpdatedState` instead |
| A mutable collection mutated in place | **Never** (same instance, `equals` to itself) | Nothing | Use immutable lists, or `snapshotFlow` over a `SnapshotStateList` |
| A `State` object (`countState`) vs its value (`count`) | Object: never; value: on each change | Object + `snapshotFlow` inside: observe changes without restarting | Pick consciously |
| A counter (`attempt`) | Each increment | Retry/refresh triggers | Reset when appropriate |

### Stale capture vs over-restarting

```kotlin
// Stale: always loads the first userId
LaunchedEffect(Unit) { viewModel.loadUser(userId) }

// Correct: reloads when userId changes
LaunchedEffect(userId) { viewModel.loadUser(userId) }

// Over-restarting: restarts whenever ANY field of filter changes, including `sortLabel`,
// which the effect does not use
LaunchedEffect(filter) { analytics.logCategory(filter.categoryId) }

// Precise: restarts only when the used value changes
LaunchedEffect(filter.categoryId) { analytics.logCategory(filter.categoryId) }
```

### Observe changes without restarting

Instead of keying on a fast-changing value, key on the stable *holder* and observe it inside:

```kotlin
// Restarts the coroutine on every keystroke: each restart cancels the previous work
LaunchedEffect(query) { /* ... */ }

// One coroutine for the lifetime of the call site; reacts to each change with Flow operators
LaunchedEffect(queryState) {
    snapshotFlow { queryState.text.toString() }   // queryState: TextFieldState
        .debounce(300)
        .collectLatest { currentOnSearch(it) }
}
```

Both are valid; restarting is a cheap debounce, `snapshotFlow` gives you more control. See [section 15.2](#152-debounced-search).

### Resetting state with `key()`

To reset *all* remembered state and effects of a subtree when an identity changes, wrap it in `key(id) { ... }`: the old subtree leaves the composition and a fresh one enters.

```kotlin
key(conversationId) {
    ConversationPane(conversationId)   // its remember {} and effects start from scratch
}
```

---

## 13. Decision guide: which API do I need?

### "I need to..."

| I need to... | Use |
| --- | --- |
| Run suspend code when a composable appears | `LaunchedEffect(Unit)` |
| Run suspend code again when a value changes | `LaunchedEffect(value)` |
| Launch a coroutine from `onClick`/a gesture | `rememberCoroutineScope()` |
| Show a snackbar after a click | `rememberCoroutineScope()` + `showSnackbar` |
| Show a snackbar because state contains a message | `LaunchedEffect(message.id)` |
| Register a listener and unregister it later | `DisposableEffect(keys)` |
| Register something only while the screen is visible | `LifecycleStartEffect` / `LifecycleResumeEffect` |
| Do something on `ON_RESUME` | `LifecycleEventEffect(ON_RESUME)` |
| Push Compose state into a non-Compose object | `SideEffect` |
| Use the latest callback in a long-lived effect | `rememberUpdatedState` |
| Turn a callback API or a suspend call into `State` | `produceState` (+ `awaitDispose`) |
| Observe a ViewModel `StateFlow` | `collectAsStateWithLifecycle()` |
| Handle one-time events from the ViewModel | State + "consumed" callback, or `ObserveAsEvents` ([14.2](#142-one-time-ui-events)) |
| Derive a rarely-changing value from a frequently-changing state | `remember { derivedStateOf { } }` |
| Apply Flow operators (debounce, filter) to Compose state | `snapshotFlow` inside `LaunchedEffect` |
| Reset all state/effects when an id changes | `key(id) { }` |
| Intercept system back | `BackHandler` / `PredictiveBackHandler` |
| Request a permission or start an activity for result | `rememberLauncherForActivityResult` |
| Load screen data / save / validate / retry | **The ViewModel**, not an effect |

### Flowchart

```text
Is it triggered by a user event (click, gesture)?
├── yes ─► Must it finish even if the user leaves the screen?
│           ├── yes ─► ViewModel function (viewModelScope) / WorkManager
│           └── no  ─► rememberCoroutineScope().launch { }
└── no (triggered by composition or a state change)
     ├── Is it business/data work (load, save, sync)? ─► ViewModel
     ├── Does it suspend?
     │    ├── produces a value for the UI? ─► collectAsStateWithLifecycle / produceState
     │    └── otherwise ─► LaunchedEffect(keys)
     │                     (should it pause in background? ─► + repeatOnLifecycle)
     ├── Does it need cleanup?
     │    ├── tied to visibility  ─► LifecycleStartEffect / LifecycleResumeEffect
     │    └── tied to composition ─► DisposableEffect(keys)
     └── Sync publish after each recomposition? ─► SideEffect
```

---

## 14. Where side effects should not live

### 14.1 Data loading belongs in the ViewModel

Effects are easy to reach for, and the original guides frequently used them to load data, sync, validate forms, retry, refresh periodically and run auth state machines **inside composables**. That breaks in practice:

- `LaunchedEffect(Unit) { load() }` reruns after every rotation, process recreation and return from another destination: duplicate requests, flicker, lost in-flight work.
- `remember { mutableStateOf(...) }` loses its value on configuration change.
- Logic inside composables is hard to unit test.
- Work in a UI scope is cancelled when the user navigates away (lost saves).

| Responsibility | Where it goes |
| --- | --- |
| Load data, combine sources, map to UI state | ViewModel (`stateIn`, `init`) + repository |
| Save, delete, send, sync | ViewModel (`viewModelScope`); WorkManager for guaranteed work |
| Validation, retry, polling rules, state machines | ViewModel |
| Snackbar display, navigation call, focus, scroll, animation | Composable effects |
| Listener/receiver tied to a visible UI element | Composable effects (or a repository Flow if app-wide) |
| Permission launcher, back interception | Composable effects |

Preferred loading shape (details in [ViewModel and UI state](05-viewmodel-ui-state.md)):

```kotlin
@HiltViewModel
class ProductViewModel @Inject constructor(
    savedStateHandle: SavedStateHandle,
    repository: ProductRepository,
) : ViewModel() {
    private val productId: String = checkNotNull(savedStateHandle["productId"])

    val uiState: StateFlow<ProductUiState> = repository.observeProduct(productId)
        .map<Product, ProductUiState> { ProductUiState.Success(it) }
        .catch { emit(ProductUiState.Error) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), ProductUiState.Loading)
}

@Composable
fun ProductRoute(viewModel: ProductViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    ProductScreen(uiState)                 // no LaunchedEffect needed for loading
}
```

`LaunchedEffect(id) { viewModel.load(id) }` is acceptable when the id genuinely comes from UI state (for example the selected item in a list-detail layout), as long as `load` is idempotent (does nothing if that id is already loaded).

### 14.2 One-time UI events

"Show a snackbar", "navigate to the confirmation screen", "open the share sheet" happen once. Two accepted approaches:

**A. Model the event as state and acknowledge it (the approach in Android's architecture guidance).** The ViewModel puts the event in its UI state; the UI acts on it in a `LaunchedEffect` and calls back to clear it. Nothing can be lost during configuration changes, and it is easy to test. The snackbar example in [section 3](#example-show-a-snackbar-for-an-error-message) uses this approach; navigation looks like:

```kotlin
// ViewModel
data class EditUiState(val isSaving: Boolean = false, val savedNoteId: String? = null)
fun onNavigatedAfterSave() = _uiState.update { it.copy(savedNoteId = null) }

// UI
uiState.savedNoteId?.let { id ->
    LaunchedEffect(id) {
        onNoteSaved(id)                  // navigate
        viewModel.onNavigatedAfterSave() // consume
    }
}
```

Without the "consume" step, returning to this destination from the back stack would navigate again.

**B. A `Channel` exposed as a Flow, collected lifecycle-aware.** Convenient and widely used, but an event can be lost if it is emitted while nobody collects; mitigate by collecting on `Dispatchers.Main.immediate` while `STARTED`:

```kotlin
// ViewModel
private val _events = Channel<CheckoutEvent>(Channel.BUFFERED)
val events: Flow<CheckoutEvent> = _events.receiveAsFlow()

fun placeOrder() = viewModelScope.launch {
    val id = repository.placeOrder()
    _events.send(CheckoutEvent.OrderPlaced(id))
}

// Reusable collector
@Composable
fun <T> ObserveAsEvents(
    flow: Flow<T>,
    key1: Any? = null,
    onEvent: (T) -> Unit,
) {
    val lifecycleOwner = LocalLifecycleOwner.current
    val currentOnEvent by rememberUpdatedState(onEvent)
    LaunchedEffect(flow, lifecycleOwner, key1) {
        lifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
            withContext(Dispatchers.Main.immediate) {
                flow.collect { currentOnEvent(it) }
            }
        }
    }
}

// UI
ObserveAsEvents(viewModel.events) { event ->
    when (event) {
        is CheckoutEvent.OrderPlaced -> onOrderPlaced(event.orderId)
    }
}
```

Avoid a `MutableSharedFlow()` without replay or buffer for events: emissions with no active collector are silently dropped. Avoid app-wide "event buses" built from composables and `CompositionLocal`s (one original pattern): they hide data flow and duplicate what the ViewModel and navigation already provide.

### 14.3 Navigation from effects

Navigation is a side effect: never call `navController.navigate()` in the composable body. Call it from `onClick` (user-initiated) or from an effect reacting to consumed state/events (result-initiated). Screens should receive navigation lambdas (`onNoteSaved: (String) -> Unit`) rather than the `NavController`. See [Navigation](07-navigation.md).

---

## 15. Practical patterns

### 15.1 Combining effects on one screen

A chat screen needs several effects at once; each concern uses the API whose lifecycle matches it:

```kotlin
@Composable
fun ChatRoute(
    onOpenProfile: (String) -> Unit,
    viewModel: ChatViewModel = hiltViewModel(),
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()   // state, lifecycle-aware
    val listState = rememberLazyListState()
    val scope = rememberCoroutineScope()
    val snackbarHostState = remember { SnackbarHostState() }

    // One-time events from the ViewModel
    ObserveAsEvents(viewModel.events) { event ->
        when (event) {
            is ChatEvent.SendFailed -> scope.launch { snackbarHostState.showSnackbar("Message not sent") }
            is ChatEvent.OpenProfile -> onOpenProfile(event.userId)
        }
    }

    // Mark messages as read only while the chat is actually visible
    LifecycleResumeEffect(uiState.conversationId) {
        viewModel.setChatVisible(true)
        onPauseOrDispose { viewModel.setChatVisible(false) }
    }

    // Auto-scroll to the newest message (index 0 with reverseLayout) only if already near it
    val isNearNewest by remember { derivedStateOf { listState.firstVisibleItemIndex <= 1 } }
    LaunchedEffect(uiState.messages.size) {
        if (isNearNewest && uiState.messages.isNotEmpty()) listState.animateScrollToItem(0)
    }

    // Typing indicator: "debounced" by restarting on each draft change
    LaunchedEffect(uiState.draft) {
        if (uiState.draft.isEmpty()) {
            viewModel.setTyping(false)
            return@LaunchedEffect
        }
        viewModel.setTyping(true)
        delay(2_000)                 // cancelled if the user keeps typing
        viewModel.setTyping(false)
    }

    ChatScreen(
        uiState = uiState,
        listState = listState,       // LazyColumn(reverseLayout = true) inside
        snackbarHostState = snackbarHostState,
        onDraftChange = viewModel::onDraftChange,
        onSend = viewModel::send,
    )
}
```

Note what is **not** here: connecting to the chat server, sending messages, reconnect loops, the typing-status network calls. Those are ViewModel/repository concerns (the original "real-world apps" did all of them inside composables). `setTyping` only records intent; the ViewModel decides when to talk to the server.

### 15.2 Debounced search

**UI-only debounce (fine for UI-local filtering):** restarting a `LaunchedEffect` cancels the pending `delay`, which is a debounce for free.

```kotlin
@Composable
fun SearchBox(onSearch: (String) -> Unit) {
    var query by rememberSaveable { mutableStateOf("") }
    val currentOnSearch by rememberUpdatedState(onSearch)

    LaunchedEffect(query) {
        if (query.length < 2) return@LaunchedEffect
        delay(300)                      // cancelled if query changes within 300 ms
        currentOnSearch(query)
    }

    OutlinedTextField(
        value = query,
        onValueChange = { query = it },
        label = { Text("Search") },
        singleLine = true,
    )
}
```

**Recommended for real searches: debounce in the ViewModel.** It survives rotation, cancels stale requests with `flatMapLatest`, and is unit testable:

```kotlin
@OptIn(FlowPreview::class, ExperimentalCoroutinesApi::class)
@HiltViewModel
class SearchViewModel @Inject constructor(private val repo: SearchRepository) : ViewModel() {
    private val query = MutableStateFlow("")

    val uiState: StateFlow<SearchUiState> = query
        .debounce(300)
        .map { it.trim() }
        .distinctUntilChanged()
        .flatMapLatest { q ->
            if (q.length < 2) flowOf(SearchUiState.Idle)
            else flow {
                emit(SearchUiState.Loading)
                emit(SearchUiState.Results(repo.search(q)))
            }.catch { emit(SearchUiState.Error) }
        }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), SearchUiState.Idle)

    fun onQueryChange(newQuery: String) { query.value = newQuery }
}
```

Keep the text field's own value in the UI (or in a `TextFieldState`) so typing is never delayed; only the search is debounced.

### 15.3 Timers, countdowns and polling

**Countdown driven by state** (a corrected version of the originals' practice exercise):

```kotlin
@Composable
fun TaskCountdown(totalSeconds: Int = 10) {
    var remaining by rememberSaveable { mutableIntStateOf(totalSeconds) }
    var running by rememberSaveable { mutableStateOf(false) }

    LaunchedEffect(running) {
        while (running && remaining > 0) {
            delay(1_000)
            remaining--
        }
        running = false
    }

    Column(horizontalAlignment = Alignment.CenterHorizontally) {
        Text(if (remaining == 0) "Task complete!" else "Time left: $remaining s")
        LinearProgressIndicator(
            progress = { (totalSeconds - remaining) / totalSeconds.toFloat() },
            modifier = Modifier.fillMaxWidth().padding(16.dp),
        )
        Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            Button(onClick = { running = !running }, enabled = remaining > 0) {
                Text(if (running) "Pause" else "Start")
            }
            OutlinedButton(onClick = { running = false; remaining = totalSeconds }) { Text("Reset") }
        }
    }
}
```

`delay(1_000)` drifts slightly per tick; for a countdown that must be precise, compute the remaining time from a deadline (`SystemClock.elapsedRealtime()`) at each tick. A countdown that must keep going when the app is closed is not UI work: use `AlarmManager`, WorkManager or a foreground service ([Services and background work](11-services-background-work.md)).

**Polling only while visible.** `LaunchedEffect(Unit) { while (true) { refresh(); delay(30_000) } }` keeps polling in the background. Either pause it with `repeatOnLifecycle`:

```kotlin
val lifecycleOwner = LocalLifecycleOwner.current
LaunchedEffect(lifecycleOwner) {
    lifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        while (true) {
            viewModel.refresh()
            delay(30_000)
        }
    }
}
```

or, better, make polling a ViewModel flow that only runs while someone collects it:

```kotlin
val prices: StateFlow<List<Price>> = flow {
    while (true) {
        emit(repository.fetchPrices())
        delay(30_000)
    }
}.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())
// collectAsStateWithLifecycle() stops collecting on STOP -> polling stops 5 s later
```

**Frame-based animation loops** should use the animation APIs or `withFrameNanos`/`withFrameMillis` instead of `delay(16)`: they are synchronized with the display and pause when no frames are drawn.

### 15.4 Runtime permissions

```kotlin
@Composable
fun CameraPermissionGate(content: @Composable () -> Unit) {
    val context = LocalContext.current
    val activity = LocalActivity.current
    var hasPermission by remember { mutableStateOf(context.hasPermission(Manifest.permission.CAMERA)) }
    var showRationale by remember { mutableStateOf(false) }

    val launcher = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.RequestPermission(),
    ) { granted ->
        hasPermission = granted
        showRationale = !granted && activity != null &&
            ActivityCompat.shouldShowRequestPermissionRationale(activity, Manifest.permission.CAMERA)
    }

    // The user may grant or revoke in system settings and come back
    LifecycleEventEffect(Lifecycle.Event.ON_RESUME) {
        hasPermission = context.hasPermission(Manifest.permission.CAMERA)
    }

    if (hasPermission) {
        content()
    } else {
        PermissionRequestCard(
            explanation = if (showRationale) "The camera is needed to scan receipts."
            else "Allow camera access to scan receipts.",
            onRequest = { launcher.launch(Manifest.permission.CAMERA) },   // user-initiated
            onOpenSettings = {
                context.startActivity(
                    Intent(
                        Settings.ACTION_APPLICATION_DETAILS_SETTINGS,
                        Uri.fromParts("package", context.packageName, null),
                    ),
                )
            },
        )
    }
}

private fun Context.hasPermission(permission: String): Boolean =
    ContextCompat.checkSelfPermission(this, permission) == PackageManager.PERMISSION_GRANTED
```

- `rememberLauncherForActivityResult` registers and unregisters the launcher for you. Never call `launch()` during composition; call it from a click or an effect.
- Prefer requesting from a **user action** that explains why. Auto-requesting in `LaunchedEffect(Unit)` on screen entry is possible but fires again on every re-entry and annoys users after a denial.
- Multiple permissions: `ActivityResultContracts.RequestMultiplePermissions()` returns `Map<String, Boolean>`. On Android 13+ notifications need `POST_NOTIFICATIONS`.
- `LocalActivity` comes from activity-compose; it can be `null` (e.g. in previews).
- Other contracts work the same way: `PickVisualMedia` (photo picker, no permission needed), `TakePicture`, `CreateDocument`, `StartActivityForResult`.

```kotlin
val pickImage = rememberLauncherForActivityResult(ActivityResultContracts.PickVisualMedia()) { uri ->
    uri?.let(onImagePicked)
}
Button(onClick = {
    pickImage.launch(PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly))
}) { Text("Choose photo") }
```

### 15.5 Back handling

`BackHandler` (activity-compose) intercepts system back while `enabled` is true and the call site is in the composition. When several are enabled, the most recently composed one wins.

```kotlin
@Composable
fun EditNoteScreen(uiState: EditUiState, onDiscard: () -> Unit) {
    var showDiscardDialog by remember { mutableStateOf(false) }

    BackHandler(enabled = uiState.hasUnsavedChanges) {
        showDiscardDialog = true
    }

    if (showDiscardDialog) {
        AlertDialog(
            onDismissRequest = { showDiscardDialog = false },
            title = { Text("Discard changes?") },
            confirmButton = { TextButton(onClick = onDiscard) { Text("Discard") } },
            dismissButton = { TextButton(onClick = { showDiscardDialog = false }) { Text("Keep editing") } },
        )
    }
    // ...
}
```

Only enable it when there is something to intercept: an always-enabled `BackHandler` disables the system's predictive back-to-home animation for that screen.

`PredictiveBackHandler` exposes the gesture progress so custom UI can follow the swipe (closing a custom panel, collapsing a search bar):

```kotlin
@Composable
fun SidePanel(isOpen: Boolean, onClose: () -> Unit, content: @Composable () -> Unit) {
    var backProgress by remember { mutableFloatStateOf(0f) }

    PredictiveBackHandler(enabled = isOpen) { progress: Flow<BackEventCompat> ->
        try {
            progress.collect { event -> backProgress = event.progress }  // 0f..1f while swiping
            onClose()                                                   // gesture committed
        } catch (e: CancellationException) {
            throw e                                                     // gesture cancelled
        } finally {
            backProgress = 0f
        }
    }

    if (isOpen) {
        Box(
            Modifier.graphicsLayer {
                translationX = -size.width * backProgress * 0.3f
                alpha = 1f - backProgress * 0.5f
            },
        ) { content() }
    }
}
```

Material 3 components (`ModalBottomSheet`, `ModalNavigationDrawer`, `SearchBar`) and Navigation Compose already handle back and predictive back; these APIs are for custom UI. Apps targeting Android 16 (API 36) get predictive back animations by default; earlier targets opt in with `android:enableOnBackInvokedCallback="true"` in the manifest.

### 15.6 Keyboard and focus

```kotlin
@Composable
fun LoginForm(
    uiState: LoginUiState,
    onEmailChange: (String) -> Unit,
    onPasswordChange: (String) -> Unit,
    onSubmit: () -> Unit,
) {
    val emailFocus = remember { FocusRequester() }
    val passwordFocus = remember { FocusRequester() }
    val keyboard = LocalSoftwareKeyboardController.current
    val focusManager = LocalFocusManager.current

    // Focus the first field when the form first appears (not on every recomposition)
    LaunchedEffect(Unit) { emailFocus.requestFocus() }

    // Move focus to the invalid field after each failed submit
    LaunchedEffect(uiState.submitAttempt) {
        when (uiState.errorField) {
            LoginField.Email -> emailFocus.requestFocus()
            LoginField.Password -> passwordFocus.requestFocus()
            null -> Unit
        }
    }

    Column {
        OutlinedTextField(
            value = uiState.email,
            onValueChange = onEmailChange,
            label = { Text("Email") },
            modifier = Modifier.focusRequester(emailFocus),
            keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Email, imeAction = ImeAction.Next),
            keyboardActions = KeyboardActions(onNext = { passwordFocus.requestFocus() }),
        )
        OutlinedTextField(
            value = uiState.password,
            onValueChange = onPasswordChange,
            label = { Text("Password") },
            modifier = Modifier.focusRequester(passwordFocus),
            visualTransformation = PasswordVisualTransformation(),
            keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Password, imeAction = ImeAction.Done),
            keyboardActions = KeyboardActions(onDone = {
                keyboard?.hide()
                focusManager.clearFocus()
                onSubmit()
            }),
        )
    }
}
```

- `requestFocus()` must run after the `focusRequester` modifier is attached: from an effect or a callback, never during composition (it throws).
- Hide the keyboard from event handlers (`onDone`, `onSearch`, before navigating), not from the composable body.
- To react to keyboard visibility, read `WindowInsets.isImeVisible` (experimental layout API) or observe it via `snapshotFlow` in a `LaunchedEffect`.

### 15.7 Scroll-related effects

- **Scroll to a newly added item**: `LaunchedEffect(items.size) { if (items.isNotEmpty()) listState.animateScrollToItem(items.lastIndex) }`.
- **Scroll to top when the filter changes**: `LaunchedEffect(filter) { listState.scrollToItem(0) }`.
- **Collapse an extended FAB while scrolling**: `val expanded by remember { derivedStateOf { listState.firstVisibleItemIndex == 0 } }` passed to `ExtendedFloatingActionButton(expanded = expanded, ...)`.
- **Restore position across rotation/process death**: `rememberLazyListState()` is already saveable; no effect needed.

### 15.8 View interop and players

**`AndroidView` resources: use `onRelease`**, which runs when the View leaves the composition (or is discarded from reuse in a lazy list):

```kotlin
@Composable
fun ArticleWebView(url: String, onPageFinished: (String) -> Unit, modifier: Modifier = Modifier) {
    val currentOnPageFinished by rememberUpdatedState(onPageFinished)
    AndroidView(
        modifier = modifier,
        factory = { context ->
            WebView(context).apply {
                webViewClient = object : WebViewClient() {
                    override fun onPageFinished(view: WebView, url: String) {
                        currentOnPageFinished(url)
                    }
                }
            }
        },
        update = { webView -> if (webView.url != url) webView.loadUrl(url) },
        onRelease = { webView -> webView.destroy() },
    )
}
```

(The original WebView example wrote `webViewClient = webViewClient` inside `apply`, a self-assignment that never installed its client, and destroyed the WebView from a separate `DisposableEffect`.)

**A media player owned by a composable** (for background playback use a `MediaSessionService`, see [Services and background work](11-services-background-work.md)):

```kotlin
@Composable
fun VideoPlayer(uri: Uri, modifier: Modifier = Modifier) {
    val context = LocalContext.current
    val player = remember(context) { ExoPlayer.Builder(context).build() }

    // Release when this composable leaves the composition
    DisposableEffect(player) {
        onDispose { player.release() }
    }

    // Load new media when the uri changes
    LaunchedEffect(player, uri) {
        player.setMediaItem(MediaItem.fromUri(uri))
        player.prepare()                      // asynchronous, does not block
    }

    // Play only while the screen is visible
    LifecycleStartEffect(player) {
        player.play()
        onStopOrDispose { player.pause() }
    }

    AndroidView(
        modifier = modifier,
        factory = { PlayerView(it).apply { this.player = player } },
    )
}
```

Compare with the original `MediaPlayer` example: it called the blocking `prepare()` on the main thread inside `DisposableEffect`, stored the player in `mutableStateOf`, and kept playing in the background.

### 15.9 Patterns from the originals that were dropped

| Original pattern | Why it was dropped | Use instead |
| --- | --- | --- |
| Auth state machine, cart totals, task sync, chat connection inside composables | Business logic in UI; lost on rotation; untestable | ViewModel + repository |
| "Effect-based dependency injection" (`ServiceContainer` composable) | Recreates services per composition; DI is not a UI concern | Hilt ([Hilt](08-hilt.md)) |
| Composable "event bus" provided through a `CompositionLocal` | Hidden global data flow | ViewModel state/events, navigation callbacks |
| `SideEffect` for render counts, memory checks, `System.gc()`, installing crash handlers | State-write loops; global work on every recomposition | Layout Inspector, Macrobenchmark, crash reporter initialized in `Application` |
| Custom animation engines built on `delay(16)` loops | Not frame-synchronized; reinvents the animation APIs | `Animatable`, `animate*AsState`, `updateTransition`, `withFrameNanos` |
| `CoroutineScope(Dispatchers.Main).launch` inside `DisposableEffect` | Unstructured scope, easy to leak | `LaunchedEffect` |
| `DisposableEffect` whose only content is `onDispose { /* could cancel here */ }` | Does nothing | Remove it; scopes cancel automatically |
| Multi-source data merging, caching strategies, health checks in composables | Data layer work | Repository + `combine` ([Kotlin Flow](06-kotlin-flow.md)) |

---

## 16. Testing effects

Effects are tested with Compose UI tests (`androidx.compose.ui:ui-test-junit4`). The test clock (`mainClock`) drives recomposition and frame-based work; in the standard `createComposeRule()` setup, `delay()` inside effects also runs on virtual time advanced by that clock, so tests do not wait in real time.

### Time-based effect (splash timeout)

```kotlin
class LandingScreenTest {
    @get:Rule val composeTestRule = createComposeRule()

    @Test
    fun callsOnTimeoutAfterDelay() {
        var timedOut = false
        composeTestRule.mainClock.autoAdvance = false     // take manual control of time
        composeTestRule.setContent { LandingScreen(onTimeout = { timedOut = true }) }

        composeTestRule.mainClock.advanceTimeBy(1_000)
        composeTestRule.runOnIdle { assertFalse(timedOut) }

        composeTestRule.mainClock.advanceTimeBy(1_500)
        composeTestRule.runOnIdle { assertTrue(timedOut) }
    }

    @Test
    fun usesLatestCallback() {
        var calls = ""
        var callback by mutableStateOf({ calls += "old" })
        composeTestRule.mainClock.autoAdvance = false
        composeTestRule.setContent { LandingScreen(onTimeout = callback) }

        composeTestRule.runOnIdle { callback = { calls += "new" } }  // parent passes a new lambda
        composeTestRule.mainClock.advanceTimeBy(2_500)
        composeTestRule.runOnIdle { assertEquals("new", calls) }     // rememberUpdatedState works
    }
}
```

### Snackbar from state

```kotlin
@Test
fun showsSnackbarAndReportsShown() {
    var shownId: Long? = null
    composeTestRule.setContent {
        ProfileScreen(
            uiState = ProfileUiState(userMessage = UserMessage(id = 1, text = "Saved")),
            onMessageShown = { shownId = it },
        )
    }
    composeTestRule.onNodeWithText("Saved").assertIsDisplayed()

    // showSnackbar suspends until the snackbar is dismissed (Short is a few seconds)
    composeTestRule.mainClock.advanceTimeBy(10_000)
    composeTestRule.runOnIdle { assertEquals(1L, shownId) }
}
```

### Disposal

Toggle a state that removes the composable and verify the cleanup ran:

```kotlin
@Test
fun stopsTrackerOnLeave() {
    val tracker = FakeTracker()
    var visible by mutableStateOf(true)
    composeTestRule.setContent {
        if (visible) TrackingEffect(tracker)     // DisposableEffect { start(); onDispose { stop() } }
    }
    composeTestRule.runOnIdle { assertTrue(tracker.isRunning) }

    composeTestRule.runOnIdle { visible = false }
    composeTestRule.runOnIdle { assertFalse(tracker.isRunning) }
}
```

### Lifecycle-aware effects

Provide a `TestLifecycleOwner` (artifact `androidx.lifecycle:lifecycle-runtime-testing`) and drive its state:

```kotlin
@Test
fun pausesPlayerOnStop() {
    val owner = TestLifecycleOwner(Lifecycle.State.RESUMED)
    val player = FakePlayer()
    composeTestRule.setContent {
        CompositionLocalProvider(LocalLifecycleOwner provides owner) {
            PlayerLifecycleBinding(player)      // uses LifecycleStartEffect
        }
    }
    composeTestRule.runOnIdle { assertTrue(player.isPlaying) }

    composeTestRule.runOnIdle { owner.handleLifecycleEvent(Lifecycle.Event.ON_STOP) }
    composeTestRule.runOnIdle { assertFalse(player.isPlaying) }
}
```

Tips:

- Keep effects thin and push logic into the ViewModel: most behavior is then covered by plain unit tests with `runTest` (and Turbine for flows), and UI tests only verify the wiring.
- Pass collaborators (analytics, trackers, players) as parameters so tests can use fakes, rather than calling singletons inside effects.
- In static `@Preview`s, `LaunchedEffect` bodies do not run (use interactive preview mode to see them); guard SDK calls that would crash in previews with `LocalInspectionMode.current`.

---

## 17. Common pitfalls

| Pitfall | Symptom | Fix |
| --- | --- | --- |
| Launching coroutines / calling `viewModel.load()` / logging in the composable body | Repeated work, infinite loops | Use an effect API or an event handler |
| `LaunchedEffect(Unit)` capturing a parameter | Uses the first value forever | Key on it, or `rememberUpdatedState` |
| Keying on objects whose unrelated fields change | Effect restarts unexpectedly | Key on the specific id/value used |
| Same-valued events as keys (same message text twice) | Second event ignored | Give events a unique id |
| Loading data in `LaunchedEffect(Unit)` | Reloads on rotation and when returning to the screen | Load in the ViewModel (`stateIn(WhileSubscribed)`) |
| Save/send in `rememberCoroutineScope` | Lost when the user navigates away | `viewModelScope` / WorkManager |
| `scope.cancel()` / `scope.coroutineContext.job.cancel()` | Scope dead, later launches do nothing | Keep and cancel the `Job` |
| `catch (e: Exception)` (or `runCatching`) around suspend calls | Cancellation swallowed, coroutine keeps going | Rethrow `CancellationException` |
| Blocking calls in effects (`MediaPlayer.prepare()`, `Future.get()`, file I/O) | Jank, ANR | Main-safe suspend APIs or `withContext(Dispatchers.IO)` |
| Assuming `withContext(Dispatchers.IO)` makes blocking code cancellable | Work keeps running after cancel | Cooperative checks; cancellable APIs |
| Writing state in `SideEffect` | Infinite recomposition | Write state from events/effects |
| `SideEffect` for screen-view analytics | Event logged on every recomposition | `LaunchedEffect(screen)` or a navigation listener |
| Calling composables (`LocalContext.current`, `isSystemInDarkTheme()`) inside effect lambdas | Does not compile | Read in the body, capture the value |
| Empty `onDispose {}` as the only content | Wrong API | `LaunchedEffect` or `SideEffect` |
| Missing `context`/`lifecycleOwner` keys in `DisposableEffect` | Observes the wrong owner, leaks | Key on everything the setup captures |
| `collectAsState()` for ViewModel flows on Android | Collects in the background | `collectAsStateWithLifecycle()` |
| Sensors/location/polling in plain `DisposableEffect`/`LaunchedEffect` | Battery drain in background | `LifecycleResumeEffect` / `repeatOnLifecycle` |
| `derivedStateOf` for values that change as often as their inputs | Pure overhead | Compute directly |
| `derivedStateOf` reading a plain parameter without a `remember` key | Stale derived value | `remember(param) { derivedStateOf { } }` |
| Mutable collections as keys | Effect never restarts | Immutable data, or `snapshotFlow` |
| Always-enabled `BackHandler` | Breaks predictive back-to-home | `enabled = hasSomethingToIntercept` |
| `requestFocus()` during composition | Crash | Call from `LaunchedEffect` or a callback |
| `LifecycleEventEffect(ON_DESTROY)` | Throws | `DisposableEffect`'s `onDispose` |
| Importing `androidx.compose.ui.platform.LocalLifecycleOwner` | Deprecation warning | `androidx.lifecycle.compose.LocalLifecycleOwner` |
| `LocalContext.current as Activity` / `as LifecycleOwner` | `ClassCastException` with wrapped contexts | `LocalActivity.current`, `LocalLifecycleOwner.current` |

---

## 18. Cheat sheet

```kotlin
// Suspend work when entering / when a key changes; cancelled on leave
LaunchedEffect(message.id) { snackbarHostState.showSnackbar(message.text) }

// Coroutine from an event handler
val scope = rememberCoroutineScope()
Button(onClick = { scope.launch { listState.animateScrollToItem(0) } }) { Text("Top") }

// Latest value inside a long-lived effect
val currentOnTimeout by rememberUpdatedState(onTimeout)
LaunchedEffect(Unit) { delay(2_000); currentOnTimeout() }

// Setup + mandatory teardown
DisposableEffect(lifecycleOwner) {
    val observer = LifecycleEventObserver { _, event -> /* ... */ }
    lifecycleOwner.lifecycle.addObserver(observer)
    onDispose { lifecycleOwner.lifecycle.removeObserver(observer) }
}

// Publish to non-Compose code after each successful recomposition
SideEffect { analytics.setUserProperty("userType", user.userType) }

// Async or callback source -> State
val isOnline by produceState(initialValue = true, monitor) {
    val listener = monitor.addListener { online -> value = online }
    awaitDispose { monitor.removeListener(listener) }
}

// Fewer recompositions from chatty state
val showFab by remember { derivedStateOf { listState.firstVisibleItemIndex > 0 } }

// Compose state -> Flow
LaunchedEffect(listState) {
    snapshotFlow { listState.firstVisibleItemIndex }.collect { index -> log(index) }
}

// Lifecycle-aware
val uiState by viewModel.uiState.collectAsStateWithLifecycle()
LifecycleEventEffect(Lifecycle.Event.ON_RESUME) { viewModel.refresh() }
LifecycleStartEffect(player) { player.play(); onStopOrDispose { player.pause() } }
LifecycleResumeEffect(Unit) { sensor.start(); onPauseOrDispose { sensor.stop() } }

// Activity results, back, focus
val launcher = rememberLauncherForActivityResult(ActivityResultContracts.RequestPermission()) { granted -> }
BackHandler(enabled = hasUnsavedChanges) { showDiscardDialog = true }
LaunchedEffect(Unit) { focusRequester.requestFocus() }
```

| Key | Meaning |
| --- | --- |
| `Unit` / `true` | Once per entry into the composition |
| An id | Restart per entity/event |
| `lifecycleOwner`, `context`, `view`, player | Restart if the platform object changes |
| A callback | Do not key; use `rememberUpdatedState` |

| Effect | Coroutine | Cleanup | Lifecycle |
| --- | --- | --- | --- |
| `LaunchedEffect` | Yes | Auto-cancel | Composition |
| `rememberCoroutineScope` | Yes (manual) | Auto-cancel scope | Composition |
| `DisposableEffect` | No | `onDispose` | Composition |
| `SideEffect` | No | None | Every recomposition |
| `produceState` | Yes | Auto-cancel / `awaitDispose` | Composition |
| `LifecycleStartEffect` / `LifecycleResumeEffect` | No | `onStopOrDispose` / `onPauseOrDispose` | Android lifecycle |
| `collectAsStateWithLifecycle` | Internal | Auto | Android lifecycle |

---

## 19. Official references

- [Side-effects in Compose](https://developer.android.com/develop/ui/compose/side-effects)
- [Lifecycle of composables](https://developer.android.com/develop/ui/compose/lifecycle)
- [State and Jetpack Compose](https://developer.android.com/develop/ui/compose/state)
- [Integrate Lifecycle with Compose](https://developer.android.com/topic/libraries/architecture/compose) (`collectAsStateWithLifecycle`, `LifecycleEventEffect`, `LifecycleStartEffect`, `LifecycleResumeEffect`)
- [UI events](https://developer.android.com/topic/architecture/ui-layer/events)
- [Compose performance best practices](https://developer.android.com/develop/ui/compose/performance/bestpractices) (`derivedStateOf`)
- [Activity result APIs in Compose](https://developer.android.com/develop/ui/compose/libraries#activity_result)
- [Request runtime permissions](https://developer.android.com/training/permissions/requesting)
- [Predictive back in Compose](https://developer.android.com/develop/ui/compose/system/predictive-back)
- [Focus in Compose](https://developer.android.com/develop/ui/compose/touch-input/focus)
- [Using Views in Compose (`AndroidView`)](https://developer.android.com/develop/ui/compose/migrate/interoperability-apis/views-in-compose)
- [Testing: synchronization and the test clock](https://developer.android.com/develop/ui/compose/testing/synchronization)
