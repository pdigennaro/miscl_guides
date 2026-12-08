# Compose State

How state drives the UI in Jetpack Compose: creating and remembering state, surviving configuration changes and process death, hoisting, state holders, derived state, stability and skipping, and CompositionLocal.
Read it before writing your first non-trivial screen, and come back when something recomposes too often or not at all. Screen-level state that lives in a ViewModel is covered in [ViewModel and UI state](05-viewmodel-ui-state.md); effects that react to state (`LaunchedEffect`, `snapshotFlow`...) are in [side effects](04-compose-side-effects.md).

## Table of contents

1. [Composition, recomposition and state](#1-composition-recomposition-and-state)
2. [State and MutableState](#2-state-and-mutablestate)
3. [remember vs rememberSaveable](#3-remember-vs-remembersaveable)
4. [Observable collections](#4-observable-collections)
5. [Stateful vs stateless composables](#5-stateful-vs-stateless-composables)
6. [State hoisting](#6-state-hoisting)
7. [Plain state holder classes](#7-plain-state-holder-classes)
8. [derivedStateOf](#8-derivedstateof)
9. [The snapshot system in a nutshell](#9-the-snapshot-system-in-a-nutshell)
10. [Stability and skipping](#10-stability-and-skipping)
11. [Reading state in the right phase](#11-reading-state-in-the-right-phase)
12. [CompositionLocal](#12-compositionlocal)
13. [State in lists and keys](#13-state-in-lists-and-keys)
14. [Common pitfalls](#14-common-pitfalls)
15. [Cheat sheet](#15-cheat-sheet)
16. [Official references](#16-official-references)

---

## 1. Composition, recomposition and state

Key terms:

| Term | Meaning |
|---|---|
| **Composition** | The tree-shaped description of your UI that Compose builds by running your composables. |
| **Initial composition** | The first run of the composables that creates the Composition. |
| **Recomposition** | Re-running the composables whose inputs may have changed, to update the Composition. |
| **State** | Any value that can change over time and that the UI depends on. |

A Composition can only be created by the initial composition and updated by recomposition; there is no other way to modify it. You never "set the text of a Text": you change the **state** that the `Text` reads, and Compose re-runs the functions that read it.

```
 state changes ──► Compose schedules recomposition ──► only composables that READ
                                                       the changed state re-run
```

Two consequences drive everything in this guide:

1. Compose only notices changes to **observable** state (`State<T>`, snapshot collections, flows converted to state). Changing a plain `var` or a `MutableList` does nothing.
2. Local variables inside a composable are recreated on every recomposition unless you **remember** them.

Composables may run often, in any order, and recomposition can be skipped or cancelled. Keep them free of side effects (no network calls, no writing to shared objects); see [side effects](04-compose-side-effects.md).

## 2. State and MutableState

`mutableStateOf(value)` creates a `MutableState<T>`: an observable holder whose `.value` reads are tracked and whose writes trigger recomposition of the readers.

There are three ways to declare one inside a composable:

```kotlin
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue

// 1. Hold the State object; read/write through .value
val nameState = remember { mutableStateOf("") }
nameState.value = "Ada"

// 2. Property delegation (most common) - needs the getValue/setValue imports
var name by remember { mutableStateOf("") }
name = "Ada"

// 3. Destructuring into value + setter
val (text, setText) = remember { mutableStateOf("") }
setText("Ada")
```

The `by` form needs `import androidx.compose.runtime.getValue` and `import androidx.compose.runtime.setValue` (`getValue` only for a `val`). If the IDE shows "Property delegate must have a 'getValue' method", that import is what's missing.

When to use which: `by` reads best almost everywhere. Keep the `State` object (form 1) when you need to pass the holder itself (for example to defer the read to a lambda, see [section 11](#11-reading-state-in-the-right-phase)).

### Using state to drive the UI

State can be passed to other composables or used in logic to decide what is shown:

```kotlin
@Composable
fun HelloContent() {
    Column(modifier = Modifier.padding(16.dp)) {
        var name by remember { mutableStateOf("") }
        if (name.isNotEmpty()) {
            Text(
                text = "Hello, $name!",
                modifier = Modifier.padding(bottom = 8.dp),
                style = MaterialTheme.typography.bodyMedium
            )
        }
        OutlinedTextField(
            value = name,
            onValueChange = { name = it },
            label = { Text("Name") }
        )
    }
}
```

### Primitive specializations

For `Int`, `Long`, `Float` and `Double` use the primitive variants. They avoid boxing on every read and write, which matters for state that changes every frame (animations, scroll, drag offsets). Lint suggests them automatically.

```kotlin
var count by remember { mutableIntStateOf(0) }       // MutableIntState
var elapsed by remember { mutableLongStateOf(0L) }   // MutableLongState
var progress by remember { mutableFloatStateOf(0f) } // MutableFloatState
var ratio by remember { mutableDoubleStateOf(1.0) }  // MutableDoubleState
```

There is no `mutableBooleanStateOf`; use `mutableStateOf(false)`.

### Mutation policies

`mutableStateOf` decides whether a write counts as a change with a `SnapshotMutationPolicy`:

| Policy | A write is a change when | Use |
|---|---|---|
| `structuralEqualityPolicy()` (default) | `old != new` (`equals`) | Almost always |
| `referentialEqualityPolicy()` | `old !== new` | Mutable objects you replace by reference |
| `neverEqualPolicy()` | Always | Force a notification even with an equal value (rare) |

Because the default uses `equals`, assigning an equal data class does **not** recompose. That's usually what you want.

### Other sources of State

You rarely create every `State` by hand. These also produce a `State<T>` that Compose tracks:

| Source | API | Where it's covered |
|---|---|---|
| `StateFlow` / `Flow` | `collectAsStateWithLifecycle()` | [05](05-viewmodel-ui-state.md), [06](06-kotlin-flow.md) |
| Any suspend/callback source | `produceState` | [04](04-compose-side-effects.md) |
| Other state | `derivedStateOf` | [section 8](#8-derivedstateof) |
| Animations | `animateFloatAsState`, `Animatable`... | Compose animation docs |

> Legacy you'll still see: `LiveData.observeAsState()` (from `runtime-livedata`) and RxJava `subscribeAsState()`. They work, but new code exposes `StateFlow` and uses `collectAsStateWithLifecycle()`.

## 3. remember vs rememberSaveable

`remember` stores a value in the Composition so it survives **recomposition**. It's forgotten when the composable leaves the Composition, and also on configuration changes (rotation, dark mode, language, window resize), because the activity and its Composition are recreated.

`rememberSaveable` additionally saves the value in the saved instance state (`Bundle`), so it survives **configuration changes and process death** (the system killing your app in the background and restoring it later).

| Survives | `remember` | `rememberSaveable` | ViewModel |
|---|---|---|---|
| Recomposition | Yes | Yes | Yes |
| Leaving the Composition (e.g. an `if` turning false) | No | Only where a `SaveableStateHolder` keeps it: Navigation back stack entries, lazy list items | Yes, while its owner (e.g. back stack entry) exists |
| Configuration change | No | Yes | Yes |
| Process death | No | Yes | Only via `SavedStateHandle` |
| Can hold any object | Yes | Only Bundle-able or with a `Saver` | Yes |

Rules of thumb:

- `remember`: derived or cheap-to-recreate objects (a `Paint`, a formatter, an `Animatable`, an interaction source), and state you happily lose on rotation.
- `rememberSaveable`: small user-entered UI state: text in a field, a selected tab, an expanded/collapsed flag, a scroll position (the built-in `rememberLazyListState()` already does this).
- ViewModel: screen UI state and anything coming from business logic or data layers. See [05](05-viewmodel-ui-state.md).

Keep saved state **small**. The Bundle is transferred through Binder and large payloads crash with `TransactionTooLargeException`. Save IDs, not entire lists of objects.

### Keys: reset remembered values when inputs change

Both functions accept keys. When any key changes, the cached value is discarded and the calculation runs again:

```kotlin
@Composable
fun Avatar(userId: String, imageLoader: ImageLoader) {
    // Recomputed only when userId changes, not on every recomposition
    val request = remember(userId) { buildAvatarRequest(userId) }

    // The draft is reset when the user changes; otherwise it survives rotation
    var draft by rememberSaveable(userId) { mutableStateOf("") }
}
```

### What can be saved automatically

`rememberSaveable` uses `autoSaver()`, which handles anything a `Bundle` accepts: primitives, `String`, primitive arrays, `Parcelable`, `Serializable`, and `MutableState` of those. For anything else you need `@Parcelize` or a `Saver`.

### @Parcelize

Apply the `kotlin-parcelize` plugin (`alias(libs.plugins.kotlin.parcelize)`, see [project setup](01-project-setup.md)):

```kotlin
import android.os.Parcelable
import kotlinx.parcelize.Parcelize

@Parcelize
data class City(val name: String, val country: String) : Parcelable

@Composable
fun CityScreen() {
    var selectedCity by rememberSaveable { mutableStateOf(City("Madrid", "Spain")) }
}
```

### Custom Saver, mapSaver and listSaver

When the type isn't yours or you don't want it to be `Parcelable`, write a `Saver`. It converts the value into something Bundle-able and back.

```kotlin
data class City(val name: String, val country: String)

// mapSaver: save as a map of keys to Bundle-able values
val CityMapSaver = run {
    val nameKey = "name"
    val countryKey = "country"
    mapSaver(
        save = { mapOf(nameKey to it.name, countryKey to it.country) },
        restore = { City(it[nameKey] as String, it[countryKey] as String) }
    )
}

// listSaver: save as a list; avoids key names, relies on index order
val CityListSaver = listSaver<City, Any>(
    save = { listOf(it.name, it.country) },
    restore = { City(it[0] as String, it[1] as String) }
)

// Fully custom Saver
val CitySaver = Saver<City, String>(
    save = { "${it.name}|${it.country}" },
    restore = { saved -> saved.split("|").let { City(it[0], it[1]) } }
)
```

Note the difference between `saver` and `stateSaver`:

```kotlin
// The value itself is saved: use `saver`
val city = rememberSaveable(saver = CityListSaver) { City("Madrid", "Spain") }

// A MutableState<City> is saved: use `stateSaver`, which wraps the Saver for the State
var selectedCity by rememberSaveable(stateSaver = CityListSaver) {
    mutableStateOf(City("Madrid", "Spain"))
}
```

Passing `saver = CityListSaver` with a `mutableStateOf(...)` lambda does not compile (type mismatch), and this is the most common Saver mistake.

> Newer runtime versions also offer `retain { }`, which keeps an object (not serialized) across configuration changes but not process death. Treat it as a complement for non-serializable objects; prefer a ViewModel for screen state.

## 4. Observable collections

Compose cannot see inside ordinary collections. This looks right and is broken:

```kotlin
// BROKEN: the list is mutated, but the State still points to the same list object
val items = remember { mutableStateOf(mutableListOf<String>()) }
Button(onClick = { items.value.add("New") }) { Text("Add") }   // no recomposition
LazyColumn { items(items.value) { Text(it) } }
```

`items.value.add(...)` never writes to the `MutableState`; it mutates an object Compose doesn't observe. Same story for `ArrayList`, a mutable data class with `var` properties, or any other non-observable mutable object: the user sees stale data until something else happens to trigger recomposition.

Two correct options:

**A. Immutable list inside a State, replace on change** (simple, works well with `StateFlow` and ViewModels):

```kotlin
var items by remember { mutableStateOf(listOf<String>()) }
Button(onClick = { items = items + "New" }) { Text("Add") }
```

**B. Snapshot-aware collections** (efficient for frequent in-place edits of local UI state):

```kotlin
import androidx.compose.runtime.mutableStateListOf
import androidx.compose.runtime.mutableStateMapOf
import androidx.compose.runtime.toMutableStateList

val todos = remember { mutableStateListOf<Todo>() }           // SnapshotStateList<Todo>
val checked = remember { mutableStateMapOf<Long, Boolean>() } // SnapshotStateMap<Long, Boolean>
val fromExisting = remember { initialTodos.toMutableStateList() }

todos.add(Todo(id = 1, title = "Buy milk"))   // triggers recomposition of readers
todos.removeAll { it.done }
checked[1L] = true
```

`SnapshotStateList` and `SnapshotStateMap` are not `Parcelable`, so they don't work with `rememberSaveable` by default; give them a `listSaver` or keep them in a ViewModel.

Note that a `SnapshotStateList` only observes the **list structure** (add, remove, set). If an element is itself a mutable object and you change one of its fields, nothing recomposes. Keep elements immutable and replace them: `todos[index] = todo.copy(done = true)`.

## 5. Stateful vs stateless composables

A composable that uses `remember` to create and own state is **stateful**. `HelloContent` in section 2 is stateful: it holds and modifies `name` internally. That's convenient for callers that don't care about the state, but stateful composables are less reusable and harder to test and preview.

A **stateless** composable holds no state: everything it shows arrives as parameters and everything that happens leaves as callbacks. You make a composable stateless through **state hoisting**.

When building reusable components it's common to offer both versions: a stateless one that is the real implementation, and a thin stateful wrapper for callers who don't need control. Material does this everywhere (`TextField(value, onValueChange)` is stateless; `rememberScrollState()` + `Modifier.verticalScroll(state)` lets callers hoist scroll).

```kotlin
// Stateless: the real implementation, easy to preview and test
@Composable
fun Counter(count: Int, onIncrement: () -> Unit, modifier: Modifier = Modifier) {
    Button(onClick = onIncrement, modifier = modifier) { Text("Clicked $count times") }
}

// Stateful convenience wrapper
@Composable
fun Counter(modifier: Modifier = Modifier) {
    var count by rememberSaveable { mutableIntStateOf(0) }
    Counter(count = count, onIncrement = { count++ }, modifier = modifier)
}
```

## 6. State hoisting

State hoisting moves state to a composable's caller, making the composable stateless. The general pattern replaces the state variable with two parameters:

- `value: T`: the current value to display.
- `onValueChange: (T) -> Unit`: an event that **requests** a change, where `T` is the proposed new value.

You aren't limited to `onValueChange`. Prefer specific events when they describe intent better: `onExpand()`, `onCollapse()`, `onDelete(id)`.

```kotlin
@Composable
fun HelloScreen() {
    var name by rememberSaveable { mutableStateOf("") }
    HelloContent(name = name, onNameChange = { name = it })
}

@Composable
fun HelloContent(name: String, onNameChange: (String) -> Unit, modifier: Modifier = Modifier) {
    Column(modifier = modifier.padding(16.dp)) {
        Text(
            text = "Hello, $name",
            modifier = Modifier.padding(bottom = 8.dp),
            style = MaterialTheme.typography.bodyMedium
        )
        OutlinedTextField(value = name, onValueChange = onNameChange, label = { Text("Name") })
    }
}
```

`HelloContent` is now decoupled from how its state is stored: you can replace or change `HelloScreen` (or move `name` into a ViewModel) without touching `HelloContent`.

Hoisted state has these properties:

- **Single source of truth**: state is moved, not duplicated, which avoids inconsistencies.
- **Encapsulated**: only the owner can modify the state.
- **Shareable**: several composables can read the same hoisted state.
- **Interceptable**: callers can ignore or transform events before changing state (e.g. reject non-digits).
- **Decoupled**: the state can live anywhere: a parent composable, a state holder class, a ViewModel.

### Unidirectional data flow

```
┌────────────────┐
│  HelloScreen   │   owns state
└────────────────┘
     │ state ▲
     ▼       │ events
┌────────────────┐
│  HelloContent  │   displays state, emits events
└────────────────┘
```

State goes **down**, events go **up**. This is unidirectional data flow (UDF), and the same shape repeats at screen level with a ViewModel ([05](05-viewmodel-ui-state.md#7-unidirectional-data-flow-and-actions)).

### Where should state live?

Three rules from the official guidance:

1. Hoist state to at least the **lowest common ancestor** of all composables that **read** it.
2. Hoist state to at least the **highest level where it may be changed** (written).
3. If two states change in response to the **same events**, hoist them **together**.

You can hoist higher than these rules require; under-hoisting is what makes UDF impossible. But don't hoist needlessly: state that only one leaf composable uses (an "is this tooltip expanded" flag) should stay in that leaf.

Example: a chat screen where the message list and a "jump to latest" button both need the `LazyListState`, and sending a message must scroll to the bottom:

```kotlin
@Composable
fun ConversationScreen(messages: List<Message>, onSend: (String) -> Unit) {
    val listState = rememberLazyListState()          // lowest common ancestor of all readers/writers
    val scope = rememberCoroutineScope()

    Column {
        Box(Modifier.weight(1f)) {
            // MessageList uses reverseLayout = true, so item 0 is the latest message
            MessageList(messages = messages, listState = listState)
            JumpToBottomButton(
                visible = listState.firstVisibleItemIndex > 0,  // better with derivedStateOf, see section 8
                onClick = { scope.launch { listState.animateScrollToItem(0) } },
                modifier = Modifier.align(Alignment.BottomCenter),
            )
        }
        UserInput(onSend = { text ->
            onSend(text)
            scope.launch { listState.animateScrollToItem(0) }
        })
    }
}
```

### Decision table: who owns this state?

| Kind of state / logic | Owner |
|---|---|
| Simple UI element state used in one place (expanded, focused, local text) | `remember`/`rememberSaveable` in that composable |
| UI element state shared by siblings | Hoisted to their lowest common ancestor |
| Complex UI logic over several UI states (scroll + drawer + snackbar...) | A plain state holder class ([section 7](#7-plain-state-holder-classes)) |
| Screen UI state produced from business logic or data (lists from Room, user profile, loading/error) | A ViewModel ([05](05-viewmodel-ui-state.md)) |
| App-wide UI concerns (theme, window size) | Top-level composable, passed down or provided via [CompositionLocal](#12-compositionlocal) |

## 7. Plain state holder classes

When a composable juggles several related pieces of UI state and logic, extract them into a **plain class** (not a ViewModel) created with a `rememberXState()` function. This is exactly how Material's `rememberScrollState()`, `rememberDrawerState()`, `rememberLazyListState()` and `SnackbarHostState` work.

Use it for UI logic (what's expanded, what's selected, which part to scroll to). It lives as long as the composable that remembers it, can depend on other Compose state, and can hold references to UI-scoped objects (`CoroutineScope` from `rememberCoroutineScope`, `LazyListState`, resources) that a ViewModel must never hold.

```kotlin
import androidx.compose.runtime.Stable
import androidx.compose.runtime.saveable.Saver
import androidx.compose.runtime.saveable.listSaver
import androidx.compose.runtime.saveable.rememberSaveable

@Stable
class SearchBarState(
    initialQuery: String = "",
    initialExpanded: Boolean = false,
) {
    var query by mutableStateOf(initialQuery)
        private set
    var expanded by mutableStateOf(initialExpanded)
        private set

    val showClearButton: Boolean
        get() = query.isNotEmpty()

    fun onQueryChange(newQuery: String) {
        query = newQuery
        expanded = newQuery.isNotEmpty()
    }

    fun clear() {
        query = ""
        expanded = false
    }

    companion object {
        val Saver: Saver<SearchBarState, *> = listSaver(
            save = { listOf(it.query, it.expanded) },
            restore = { SearchBarState(it[0] as String, it[1] as Boolean) }
        )
    }
}

@Composable
fun rememberSearchBarState(initialQuery: String = ""): SearchBarState =
    rememberSaveable(saver = SearchBarState.Saver) { SearchBarState(initialQuery) }

@Composable
fun SearchBar(
    onSearch: (String) -> Unit,
    modifier: Modifier = Modifier,
    state: SearchBarState = rememberSearchBarState(),  // hoistable: callers may pass their own
) {
    OutlinedTextField(
        value = state.query,
        onValueChange = state::onQueryChange,
        modifier = modifier,
        singleLine = true,
        trailingIcon = {
            if (state.showClearButton) {
                IconButton(onClick = state::clear) {
                    Icon(Icons.Default.Clear, contentDescription = "Clear search")
                }
            }
        },
        keyboardOptions = KeyboardOptions(imeAction = ImeAction.Search),
        keyboardActions = KeyboardActions(onSearch = { onSearch(state.query) }),
    )
}
```

Points to notice:

- Properties are backed by `mutableStateOf`, so reads are tracked and the class is legitimately `@Stable`.
- Setters are private; changes go through named functions (the UDF events).
- The `state` parameter with a default value makes the composable stateful by default and hoistable on demand.
- If the holder depends on other remembered things, pass them as `remember` keys: `remember(listState, scope) { MyState(listState, scope) }`.

State holder vs ViewModel: if the logic needs the data layer (repositories, use cases) or must survive leaving the screen, it belongs to a ViewModel. If it's purely about UI elements, a plain state holder is simpler, faster to test and easier to reuse.

> Text input: newer Compose versions offer `TextFieldState` (`rememberTextFieldState()`) with `BasicTextField(state = ...)` and Material 3 text field overloads that take `state`. It's a state holder built in exactly this style. The `value`/`onValueChange` overloads used in this guide remain fully supported.

## 8. derivedStateOf

`derivedStateOf { ... }` creates a `State` whose value is computed from other states. Its point is narrow: **readers recompose only when the computed result changes, not every time the inputs change.** Use it when inputs change more often than you want to update the UI.

Classic case: show a "scroll to top" button once the list has scrolled.

```kotlin
val listState = rememberLazyListState()

// firstVisibleItemIndex changes constantly while scrolling;
// showButton flips only twice: false -> true -> false
val showButton by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 0 }
}

AnimatedVisibility(visible = showButton) {
    ScrollToTopButton(onClick = { /* ... */ })
}
```

Without `derivedStateOf`, every scrolled pixel that changes the index would recompose this composable.

### When it's useless (or wrong)

```kotlin
// USELESS: output changes exactly as often as the inputs; adds overhead for nothing
val fullName by remember { derivedStateOf { "$firstName $lastName" } }
// Just write:
val fullName = "$firstName $lastName"
```

```kotlin
// WRONG: missing remember - a new derived state is created on every recomposition
val showButton by derivedStateOf { listState.firstVisibleItemIndex > 0 }
```

```kotlin
// WRONG: `threshold` is a plain parameter, not State. derivedStateOf only tracks State reads,
// so the captured value goes stale when threshold changes.
val isOverLimit by remember { derivedStateOf { items.size > threshold } }

// RIGHT: key the remember on non-State inputs
val isOverLimit by remember(threshold) { derivedStateOf { items.size > threshold } }
```

| Situation | Use |
|---|---|
| Input changes often, output rarely (scroll position to boolean, list to "is empty", text to "is valid") | `remember { derivedStateOf { } }` |
| Output changes as often as input | Plain computation in the composable |
| Expensive computation that only depends on non-State parameters | `remember(key) { compute() }` |
| Turning State into a Flow to react with coroutines | `snapshotFlow { }`, see [04](04-compose-side-effects.md) |

## 9. The snapshot system in a nutshell

All Compose state (`mutableStateOf`, `mutableStateListOf`, ...) is built on the **snapshot system**, an in-memory transactional model:

- Reads of state objects are **tracked** while a composable, layout or draw block runs. That's how Compose knows exactly which scopes to invalidate when a value changes.
- Writes happen inside a snapshot and become visible to others when the snapshot is **applied**. Writes from event handlers on the main thread go into the global snapshot and are picked up for the next frame.
- State objects are **thread-safe**: you may write them from a background thread. Recomposition still happens on the main thread.
- To change several states atomically from a background thread, so nobody observes a half-updated combination, use `Snapshot.withMutableSnapshot { a = 1; b = 2 }`.
- Compose can run a recomposition in its own snapshot and discard it if inputs changed mid-way. That's one more reason composables must be free of side effects.

Practical consequences:

- If a value isn't in a snapshot state object, Compose cannot observe it.
- `snapshotFlow { state.value }` converts state reads into a `Flow` ([04](04-compose-side-effects.md)).
- **Backwards writes** (writing a state after it was read in the same composition) cause an endless loop of recompositions:

```kotlin
@Composable
fun BadCounter() {
    var count by remember { mutableIntStateOf(0) }
    Text("Recomposed $count times")
    count++   // BACKWARDS WRITE: invalidates what was just read -> infinite recomposition
}
```

Only write state in response to events (`onClick`, callbacks) or inside effects.

## 10. Stability and skipping

During recomposition Compose **skips** a composable when all its parameters are equal to the previous call. Skipping is what keeps recomposition cheap.

A composable is not skippable when:

- it returns a non-`Unit` value;
- it's annotated with `@NonRestartableComposable` or `@NonSkippableComposable`.

### Strong skipping (the default)

Since Kotlin 2.0.20 the Compose compiler enables **strong skipping mode** by default. With it:

- Every restartable composable is skippable, **even with unstable parameters**.
- **Stable** parameters are compared with `equals`.
- **Unstable** parameters are compared by **instance** (`===`).
- Lambdas are remembered automatically (keyed on what they capture), so passing `{ viewModel.onAction(it) }` no longer defeats skipping.

So stability still matters: an unstable parameter skips only when you pass the *very same instance*. If you build a new but equal `List<Item>` on every recomposition (`items.filter { ... }` inline), the child can't skip.

> Legacy you'll still see: before strong skipping, a single unstable parameter made a composable non-skippable. Older articles recommend wrapping lambdas in `remember` or passing method references everywhere; that's no longer necessary.

### What is stable?

A type is stable when it fulfils this contract:

1. `equals` for the same two instances always returns the same result;
2. if a public property changes, Composition is notified;
3. all public property types are stable.

The compiler infers stability automatically for:

- primitives (`Int`, `Boolean`, `Float`...), `String`, and function types (lambdas);
- `enum` classes;
- classes whose public properties are all `val` of stable types (e.g. `data class User(val id: Long, val name: String)`);
- Compose state types (`MutableState`, `SnapshotStateList`...): mutable, but every change is notified, so they're stable.

It infers **unstable** for:

- classes with a public `var` (not backed by snapshot state);
- `List`, `Set`, `Map` from `kotlin.collections`: they are interfaces, and the actual instance might be a `MutableList`;
- interfaces and abstract classes in general;
- classes from modules **not compiled with the Compose compiler** (your `:domain` or `:data` module if it's pure Kotlin, third-party libraries, `java.time` types...).

Check what the compiler decided with Compose compiler reports:

```kotlin
// app/build.gradle.kts
composeCompiler {
    reportsDestination = layout.buildDirectory.dir("compose_compiler")
    metricsDestination = layout.buildDirectory.dir("compose_compiler")
}
```

### Making types stable

| Tool | Meaning | Use when |
|---|---|---|
| `@Immutable` | Promise: public properties never change after construction | Data/UI models that are deeply immutable but contain e.g. `List` |
| `@Stable` | Promise: `equals` is consistent and any change to public properties is notified (they're snapshot state) | State holder classes, interfaces whose implementations follow the contract |
| `kotlinx.collections.immutable` (`ImmutableList`, `persistentListOf()`, `toImmutableList()`) | Collections the compiler knows are immutable | UI state with lists |
| Stability configuration file | Declare external classes stable without modifying them | Types from other modules or libraries |

```kotlin
import androidx.compose.runtime.Immutable
import kotlinx.collections.immutable.ImmutableList
import kotlinx.collections.immutable.persistentListOf

// Option 1: annotate. You promise nobody mutates `tags` (never pass a MutableList you keep changing).
@Immutable
data class Article(val id: Long, val title: String, val tags: List<String>)

// Option 2: immutable collections, stable by inference
data class FeedUiState(
    val articles: ImmutableList<Article> = persistentListOf(),
    val isRefreshing: Boolean = false,
)
```

`kotlinx-collections-immutable` is a separate dependency (`org.jetbrains.kotlinx:kotlinx-collections-immutable`); add a catalog entry such as `libs.kotlinx.collections.immutable` if you use it.

`@Stable` on an interface makes Compose treat parameters of that interface type as stable, and you are promising every implementation honours the contract:

```kotlin
@Stable
interface LoadableState<T> {
    val value: T?
    val error: Throwable?
    val hasError: Boolean get() = error != null
}
```

Stability configuration file, for types you don't own:

```text
// app/compose_stability.conf
java.time.LocalDate
java.time.Instant
com.example.domain.model.*
kotlin.collections.*
```

```kotlin
composeCompiler {
    stabilityConfigurationFiles.add(rootProject.layout.projectDirectory.file("compose_stability.conf"))
}
```

Listing `kotlin.collections.*` is a common team decision: it treats all standard collections as stable, which is correct as long as you never mutate a list after handing it to the UI.

These annotations are **promises the compiler doesn't verify**. Lying (marking a class with a mutable `var` as `@Immutable`) leads to UI that doesn't update.

### Don't over-optimize

Measure first (Layout Inspector recomposition counts, compiler reports). Most screens are fine without annotations. Focus on lists, frequently updated state and expensive subtrees.

## 11. Reading state in the right phase

Compose renders a frame in three phases: **Composition** (what to show) → **Layout** (measure and place) → **Draw** (render). A state read invalidates only the phase where it happens. Reading state as late as possible avoids work.

```kotlin
// Reads scroll in COMPOSITION: the whole composable recomposes on every scroll pixel
Image(
    painter = painterResource(R.drawable.header),
    contentDescription = null,
    modifier = Modifier.offset(y = (scrollState.value / 2).dp)
)

// Reads scroll in LAYOUT (lambda modifier): only placement is redone, no recomposition
Image(
    painter = painterResource(R.drawable.header),
    contentDescription = null,
    modifier = Modifier.offset { IntOffset(x = 0, y = scrollState.value / 2) }
)
```

Lambda-based modifiers that defer reads:

| Instead of (reads in composition) | Use (reads later) | Phase |
|---|---|---|
| `Modifier.offset(x, y)` | `Modifier.offset { IntOffset(...) }` | Layout |
| `Modifier.alpha(a)`, `.scale(s)`, `.rotate(r)` | `Modifier.graphicsLayer { alpha = a; scaleX = s }` | Draw |
| `Modifier.background(animatedColor)` | `Modifier.drawBehind { drawRect(animatedColor) }` | Draw |

To defer a read through a parent/child boundary, pass a lambda (`() -> Int`) or the `State` itself instead of the value:

```kotlin
@Composable
fun CollapsingHeader(scrollProvider: () -> Int) {   // the child reads, at the latest phase
    Box(Modifier.graphicsLayer { translationY = -scrollProvider() * 0.5f }) { /* ... */ }
}

// Caller
CollapsingHeader(scrollProvider = { scrollState.value })
```

Use this for values that change every frame (scroll, animations, drag). For ordinary state it's unnecessary complexity.

## 12. CompositionLocal

`CompositionLocal` passes data **implicitly** down the tree: any descendant can read `LocalX.current` without every intermediate composable declaring a parameter. `MaterialTheme.colorScheme`, `LocalContext`, `LocalDensity` and `LocalLifecycleOwner` are all CompositionLocals.

```kotlin
import androidx.compose.runtime.CompositionLocalProvider
import androidx.compose.runtime.staticCompositionLocalOf
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.dp

@Immutable
data class Spacing(val small: Dp = 4.dp, val medium: Dp = 8.dp, val large: Dp = 16.dp)

val LocalSpacing = staticCompositionLocalOf { Spacing() }

@Composable
fun AppTheme(content: @Composable () -> Unit) {
    MaterialTheme {
        CompositionLocalProvider(LocalSpacing provides Spacing()) {
            content()
        }
    }
}

@Composable
fun ProfileCard() {
    val spacing = LocalSpacing.current
    Column(Modifier.padding(spacing.large)) { /* ... */ }
}
```

### compositionLocalOf vs staticCompositionLocalOf

| | `compositionLocalOf` | `staticCompositionLocalOf` |
|---|---|---|
| When the provided value changes | Only composables that **read** `.current` recompose | The **whole subtree** under the provider recomposes |
| Tracking cost | Read tracking per reader | None |
| Use for | Values that may change (e.g. a dynamic accent color) | Values that rarely or never change (spacing, analytics logger, clock, image loader) |

### Default values

The factory lambda provides the default when nothing was provided. If there is no sensible default, fail loudly so missing providers are found early:

```kotlin
val LocalAnalytics = staticCompositionLocalOf<Analytics> {
    error("No Analytics provided. Wrap the content in CompositionLocalProvider(LocalAnalytics provides ...)")
}
```

### When it's appropriate

Good fits: tree-wide, cross-cutting **UI** concerns with a sensible default: theme values, design tokens, a content color, platform objects.

Bad fits, which make data flow invisible and composables harder to reuse and test:

- Passing screen state or a ViewModel to deeply nested composables. Pass explicit parameters instead; that's what makes previews and tests easy.
- Values that only one or two levels need. A parameter is clearer.
- Anything without a meaningful default that a component *must* receive. Make it a parameter.

Platform locals worth knowing: `LocalContext`, `LocalConfiguration`, `LocalDensity`, `LocalLayoutDirection`, `LocalFocusManager`, `LocalSoftwareKeyboardController`, `LocalUriHandler`, `LocalActivity` (activity-compose), `LocalLifecycleOwner`.

> Legacy you'll still see: `androidx.compose.ui.platform.LocalLifecycleOwner` is deprecated; import `androidx.lifecycle.compose.LocalLifecycleOwner` instead. Casting `LocalContext.current as Activity` is unsafe (the context can be a `ContextWrapper`); use `LocalActivity.current`.

## 13. State in lists and keys

Compose identifies each composable instance in the Composition by its **call site** and, for repeated calls, by **execution order**.

```kotlin
@Composable
fun MoviesScreen(movies: List<Movie>) {
    Column {
        for (movie in movies) {
            // Each MovieOverview is identified by its position in the loop
            MovieOverview(movie)
        }
    }
}
```

Adding a movie at the **end** is fine: existing instances keep their positions and inputs. But inserting at the top or in the middle, removing or reordering shifts positions: every `MovieOverview` from that point on gets a different `movie` and recomposes. Worse, `remember`ed state stays attached to the **position**, not the movie, so an "expanded" flag can jump to the wrong item, and an effect keyed on the movie (e.g. image loading in a `LaunchedEffect`) is cancelled and restarted.

Use `key` to tie identity to data:

```kotlin
@Composable
fun MoviesScreenWithKey(movies: List<Movie>) {
    Column {
        for (movie in movies) {
            key(movie.id) {        // unique among siblings at this call site only
                MovieOverview(movie)
            }
        }
    }
}
```

The key needs to be unique only among the invocations at that call site, not globally.

Lazy layouts take keys directly in the DSL. Always provide them for lists that can change:

```kotlin
@Composable
fun MoviesScreenLazy(movies: List<Movie>, onToggleFavorite: (Long) -> Unit) {
    LazyColumn {
        items(
            items = movies,
            key = { movie -> movie.id },          // stable identity: state and animations follow the item
            contentType = { "movie" },            // helps reuse compositions between items of the same type
        ) { movie ->
            // Item-local UI state, saved per key (also survives scrolling off screen and back)
            var expanded by rememberSaveable { mutableStateOf(false) }
            MovieRow(
                movie = movie,
                expanded = expanded,
                onExpandToggle = { expanded = !expanded },
                onToggleFavorite = { onToggleFavorite(movie.id) },
                modifier = Modifier.animateItem(),  // placement animations require keys
            )
        }
    }
}
```

Lazy-list key rules:

- The key must be **Bundle-saveable** on Android (`Long`, `Int`, `String`, `Parcelable`) because it's used to restore scroll position and `rememberSaveable` state.
- Keys must be unique within the list; duplicates crash at runtime.
- Without keys, the item's index is used, with the same problems as the `for` loop above.
- Items scrolled off screen leave the Composition: their `remember` state is lost, `rememberSaveable` state is kept. State that must outlive that belongs in the list's data (hoisted), not in the item.

## 14. Common pitfalls

- **Forgetting `remember`**: `var x by mutableStateOf(0)` inside a composable resets on every recomposition. Lint flags it ("Creating a state object during composition without using remember").
- **Mutating non-observable objects**: `list.add()` on a `MutableList` held in `mutableStateOf`, or changing a `var` in a data class, doesn't recompose. Replace with a new immutable value or use `mutableStateListOf`.
- **Wrong saver parameter**: use `stateSaver` when the lambda returns `mutableStateOf(...)`, `saver` when it returns the value.
- **Saving too much**: big lists in `rememberSaveable` cause `TransactionTooLargeException`. Save IDs; reload data.
- **Missing delegate imports**: `by` needs `androidx.compose.runtime.getValue` / `setValue`.
- **Backwards writes**: writing state during composition after reading it causes infinite recomposition.
- **`derivedStateOf` misuse**: without `remember`, with non-State inputs and no keys, or when output changes as often as input.
- **Under-hoisting**: two siblings each owning a copy of the same state that then diverge.
- **Over-hoisting into a ViewModel**: pure UI element state (a dropdown's expanded flag) in a ViewModel adds boilerplate and leaks UI concerns.
- **Holding UI objects in a ViewModel**: `LazyListState`, `SnackbarHostState`, `Context` or a `CoroutineScope` from composition belong in composables or plain state holders.
- **Lying with `@Immutable`/`@Stable`**: the UI stops updating when the "immutable" object is mutated.
- **Reading fast-changing state in composition**: use lambda modifiers (`offset {}`, `graphicsLayer {}`) for scroll/animation values.
- **No keys in dynamic lists**: item state jumps between rows; animations don't work.
- **CompositionLocal for everything**: hidden dependencies make components hard to preview and test.

## 15. Cheat sheet

```kotlin
// Imports for delegation
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue

// Local state
var text by remember { mutableStateOf("") }
var count by remember { mutableIntStateOf(0) }            // also Long/Float/Double variants
var tab by rememberSaveable { mutableIntStateOf(0) }       // survives rotation + process death
val cached = remember(key1) { expensive(key1) }           // recompute when key changes

// Custom types in rememberSaveable
@Parcelize data class City(val name: String) : Parcelable
var city by rememberSaveable(stateSaver = CitySaver) { mutableStateOf(City("Rome")) }

// Collections
var items by remember { mutableStateOf(listOf<Item>()) }; items = items + newItem
val todos = remember { mutableStateListOf<Todo>() }; todos.add(todo)

// Hoisting
@Composable fun Field(value: String, onValueChange: (String) -> Unit, modifier: Modifier = Modifier)

// State holder
@Stable class FooState { var x by mutableStateOf(0); private set }
@Composable fun rememberFooState() = remember { FooState() }

// Derived
val showFab by remember { derivedStateOf { listState.firstVisibleItemIndex > 0 } }

// Phase-aware reads
Modifier.offset { IntOffset(0, scroll.value) }
Modifier.graphicsLayer { alpha = animatedAlpha }

// CompositionLocal
val LocalSpacing = staticCompositionLocalOf { Spacing() }
CompositionLocalProvider(LocalSpacing provides Spacing()) { content() }

// Lists
LazyColumn { items(list, key = { it.id }, contentType = { "row" }) { Row(it) } }
```

| Need | API |
|---|---|
| Survive recomposition | `remember` |
| Survive rotation + process death | `rememberSaveable` |
| Screen state from data/business logic | ViewModel + `StateFlow` ([05](05-viewmodel-ui-state.md)) |
| Collect a flow in UI | `collectAsStateWithLifecycle()` ([06](06-kotlin-flow.md)) |
| Fewer recompositions from a fast input | `derivedStateOf` |
| React to state with coroutines | `LaunchedEffect`, `snapshotFlow` ([04](04-compose-side-effects.md)) |
| Lists of models in UI state | `ImmutableList` or `@Immutable` |
| Implicit tree-wide value | `staticCompositionLocalOf` / `compositionLocalOf` |

## 16. Official references

- State and Jetpack Compose: https://developer.android.com/develop/ui/compose/state
- Where to hoist state: https://developer.android.com/develop/ui/compose/state-hoisting
- Save UI state in Compose: https://developer.android.com/develop/ui/compose/state-saving
- State holders and UI state: https://developer.android.com/topic/architecture/ui-layer/stateholders
- Lifecycle of composables: https://developer.android.com/develop/ui/compose/lifecycle
- Stability in Compose: https://developer.android.com/develop/ui/compose/performance/stability
- Fix stability issues: https://developer.android.com/develop/ui/compose/performance/stability/fix
- Strong skipping mode: https://developer.android.com/develop/ui/compose/performance/stability/strongskipping
- Compose phases: https://developer.android.com/develop/ui/compose/phases
- Performance best practices: https://developer.android.com/develop/ui/compose/performance/bestpractices
- Locally scoped data with CompositionLocal: https://developer.android.com/develop/ui/compose/compositionlocal
- Lists and grids: https://developer.android.com/develop/ui/compose/lists
