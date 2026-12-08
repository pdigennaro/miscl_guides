# ViewModel and UI State

How to hold and expose screen-level state with `ViewModel` and `StateFlow`, model UI state, handle user actions and one-time events, survive process death with `SavedStateHandle`, wire ViewModels with or without Hilt, and unit test them.
Read it when designing a screen. It closes with a full worked example (the Unscramble game). Local UI element state (`remember`, hoisting, state holders) is in [Compose state](03-compose-state.md); Flow operators and `stateIn` details are in [Kotlin Flow](06-kotlin-flow.md).

## Table of contents

1. [What a ViewModel is](#1-what-a-viewmodel-is)
2. [Lifecycle and scope](#2-lifecycle-and-scope)
3. [Getting a ViewModel: viewModel() and hiltViewModel()](#3-getting-a-viewmodel-viewmodel-and-hiltviewmodel)
4. [Modeling UI state](#4-modeling-ui-state)
5. [Exposing state with StateFlow](#5-exposing-state-with-stateflow)
6. [Collecting state in Compose: Route vs Screen](#6-collecting-state-in-compose-route-vs-screen)
7. [Unidirectional data flow and actions](#7-unidirectional-data-flow-and-actions)
8. [One-time events](#8-one-time-events)
9. [SavedStateHandle and process death](#9-savedstatehandle-and-process-death)
10. [Factories without Hilt](#10-factories-without-hilt)
11. [Coroutines inside a ViewModel](#11-coroutines-inside-a-viewmodel)
12. [Worked example: the Unscramble game](#12-worked-example-the-unscramble-game)
13. [Unit testing ViewModels](#13-unit-testing-viewmodels)
14. [Common pitfalls](#14-common-pitfalls)
15. [Cheat sheet](#15-cheat-sheet)
16. [Official references](#16-official-references)

---

## 1. What a ViewModel is

`ViewModel` is a **screen-level state holder**. It exposes UI state to the UI and encapsulates the business logic related to that screen (calling repositories and use cases, validating input, deciding what to show).

Two key benefits:

- **It persists UI state** across configuration changes (rotation, dark mode, resizing, language). The UI doesn't refetch data after a rotation.
- **It gives access to business logic** in a place that outlives the UI and can run coroutines (`viewModelScope`) that aren't cancelled by a rotation.

```
+-------------+     +----------+         /''''''\
| UI elements |  +  | UI state |    =   (   UI   )
+-------------+     +----------+         \______/
```

The **UI** is what the user sees; the **UI state** is what the app says they should see. The UI is a visual function of the UI state, and the ViewModel produces that state.

What a ViewModel must **not** hold: `View`s, `Context` of an activity, `Lifecycle`, composables' state objects (`LazyListState`, `SnackbarHostState`), or a `CoroutineScope` from composition. The ViewModel outlives them, so holding one leaks the activity. If you need resources, inject an abstraction (e.g. a `StringProvider`) or emit resource IDs and resolve them in the UI.

| Use a ViewModel for | Don't use a ViewModel for |
|---|---|
| Screen UI state built from data/business logic | UI element state used by one composable (`expanded`, focus) |
| Calling repositories, use cases | Reusable UI components (use a plain state holder, [03](03-compose-state.md#7-plain-state-holder-classes)) |
| State that must survive rotation and navigation to another screen and back | Things that must outlive the screen (use the data layer / repositories) |

## 2. Lifecycle and scope

A ViewModel is scoped to a `ViewModelStoreOwner`. It stays in memory until that owner goes away **permanently**, then `onCleared()` runs and `viewModelScope` is cancelled.

The owners you'll use:

| Owner | Typical use | ViewModel cleared when |
|---|---|---|
| `ComponentActivity` | Single-activity app without Navigation, or activity-wide state | The activity finishes (not on rotation) |
| `NavBackStackEntry` (a destination) | **The default in Compose apps**: one ViewModel per screen | The destination is popped off the back stack |
| `NavBackStackEntry` of a nested graph | State shared by a multi-screen flow (checkout, onboarding) | The whole graph is popped |
| `Fragment` | Legacy View/fragment apps | The fragment is removed for good |

```
Activity created ── rotation ──► Activity recreated ── finish() ──► Activity destroyed
       │                                 │                                  │
ViewModel created ───────── same instance survives ───────────────► onCleared()
```

What survives what:

| Event | ViewModel state | `SavedStateHandle` / `rememberSaveable` |
|---|---|---|
| Configuration change | Kept (same instance) | Kept |
| Navigate forward, then back | Kept (entry still on back stack) | Kept |
| Pop the destination / finish activity | **Lost** (cleared) | Lost (user dismissed it) |
| **Process death** (system kills the app in background) | **Lost** (new instance) | **Restored** |

Process death is the case people forget. Test it with "Don't keep activities" or `adb shell am kill <package>` after sending the app to background. Small, user-generated state that must survive it (form input, selected ID, current step) goes in `SavedStateHandle` ([section 9](#9-savedstatehandle-and-process-death)); everything else should be reloadable from the data layer.

### A composable is not a ViewModelStoreOwner

You can't scope a ViewModel to a composable. Calling `viewModel<FooViewModel>()` from two different composables under the same owner returns the **same instance**, which is rarely what you want for a reusable component. So:

- Get ViewModels **as close as possible to the navigation destination** (the "Route" composable, [section 6](#6-collecting-state-in-compose-route-vs-screen)) and let Navigation scope them.
- Don't call `viewModel()` inside reusable components or list items. Use parameters or plain state holders.
- If you really need two instances of the same type under one owner, pass a distinct `key`: `viewModel(key = "left")`.

> Navigation 3 (`androidx.navigation3`) scopes ViewModels per entry through an entry decorator instead of `NavBackStackEntry`; the principles in this guide are the same. This reference uses Navigation Compose with type-safe routes ([07](07-navigation.md)).

## 3. Getting a ViewModel: viewModel() and hiltViewModel()

| Where | API | Artifact / alias |
|---|---|---|
| Compose, no DI | `viewModel()` | `libs.androidx.lifecycle.viewmodel.compose` |
| Compose, Hilt | `hiltViewModel()` | `libs.androidx.hilt.lifecycle.viewmodel.compose` |
| Activity (Views) | `by viewModels()` | `androidx.activity` (activity-ktx, included by activity-compose) |
| Fragment | `by viewModels()`, `by activityViewModels()` | fragment-ktx |

```kotlin
import androidx.lifecycle.viewmodel.compose.viewModel

@Composable
fun DiceRollRoute(viewModel: DiceRollViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    DiceRollScreen(uiState = uiState, onRoll = viewModel::rollDice)
}
```

`viewModel()` uses the nearest `LocalViewModelStoreOwner`: inside a `NavHost` destination that's the back stack entry; directly in `setContent` it's the activity.

With Hilt (setup in [Hilt](08-hilt.md)):

```kotlin
import androidx.hilt.lifecycle.viewmodel.compose.hiltViewModel

@HiltViewModel
class TaskListViewModel @Inject constructor(
    private val taskRepository: TaskRepository,
    private val savedStateHandle: SavedStateHandle,
) : ViewModel() { /* ... */ }

@Composable
fun TaskListRoute(viewModel: TaskListViewModel = hiltViewModel()) { /* ... */ }
```

> Legacy you'll still see: `androidx.hilt.navigation.compose.hiltViewModel` (from `hilt-navigation-compose`). It works, but `hiltViewModel()` now lives in `hilt-lifecycle-viewmodel-compose`. Also `ViewModelProvider(this)[MyViewModel::class.java]` in old activities/fragments, and `AndroidViewModel` (holds `Application`; prefer injecting what you need).

### Sharing a ViewModel across a nested graph

```kotlin
@Serializable object CheckoutGraph
@Serializable object Shipping
@Serializable object Payment

navigation<CheckoutGraph>(startDestination = Shipping) {
    composable<Shipping> { entry ->
        // Scope to the graph's entry, not to this destination
        val graphEntry = remember(entry) { navController.getBackStackEntry<CheckoutGraph>() }
        val checkoutViewModel: CheckoutViewModel = viewModel(graphEntry)   // or hiltViewModel(graphEntry)
        ShippingRoute(checkoutViewModel, onNext = { navController.navigate(Payment) })
    }
    composable<Payment> { entry ->
        val graphEntry = remember(entry) { navController.getBackStackEntry<CheckoutGraph>() }
        val checkoutViewModel: CheckoutViewModel = viewModel(graphEntry)   // same instance
        PaymentRoute(checkoutViewModel)
    }
}
```

More in [Navigation](07-navigation.md).

## 4. Modeling UI state

UI state is an **immutable** snapshot of everything the screen needs to render. Immutability guarantees that nobody alters the state behind the UI's back; the UI's only job is to read it and render. Never modify UI state in the UI; send an event instead.

### Option A: a single data class

Good when the screen always shows the same structure, and loading/error are overlays on existing content (pull-to-refresh, inline errors, forms).

```kotlin
data class DiceUiState(
    val firstDieValue: Int? = null,
    val secondDieValue: Int? = null,
    val numberOfRolls: Int = 0,
)

data class NewsUiState(
    val isSignedIn: Boolean = false,
    val isPremium: Boolean = false,
    val newsItems: List<NewsItemUiState> = emptyList(),
    val isRefreshing: Boolean = false,
    val userMessage: String? = null,
) {
    // Derived values: computed from the state, never stored separately
    val canBookmarkNews: Boolean get() = isSignedIn && isPremium
}

data class NewsItemUiState(
    val id: Long,
    val title: String,
    val body: String,
    val bookmarked: Boolean = false,
)
```

### Option B: a sealed interface

Good when the screen is in **mutually exclusive** modes and each mode has different data. Impossible combinations ("loading with an error and data") can't be represented.

```kotlin
sealed interface ProfileUiState {
    data object Loading : ProfileUiState
    data class Success(val user: UserProfile, val posts: List<Post>) : ProfileUiState
    data class Error(val message: String) : ProfileUiState
}

@Composable
fun ProfileScreen(uiState: ProfileUiState, onRetry: () -> Unit) {
    when (uiState) {
        ProfileUiState.Loading -> CenteredProgress()
        is ProfileUiState.Success -> ProfileContent(uiState.user, uiState.posts)
        is ProfileUiState.Error -> ErrorMessage(uiState.message, onRetry = onRetry)
    }
}
```

### Option C: combine them

A data class with a sealed part for the content and independent flags for the rest:

```kotlin
data class SearchUiState(
    val query: String = "",
    val results: SearchResults = SearchResults.Idle,
    val recentQueries: List<String> = emptyList(),
)

sealed interface SearchResults {
    data object Idle : SearchResults
    data object Loading : SearchResults
    data class Loaded(val items: List<SearchItem>) : SearchResults
    data object Empty : SearchResults
    data class Failed(val message: String) : SearchResults
}
```

| Situation | Model |
|---|---|
| Form, settings, editor | Data class |
| Load once, then show content or error | Sealed interface |
| Content refreshes while visible (keep showing old data during refresh) | Data class with `isRefreshing` |
| Independent sections loading separately | Data class with a sealed type per section |

Tips:

- Use `data object` (not `object`) for sealed singletons: you get a readable `toString()` and correct `equals`.
- Keep UI state free of Android types where possible, which makes it easy to test. Strings that need resources can be `@StringRes Int` IDs resolved in the UI.
- Lists in UI state: consider `ImmutableList` for stability ([03](03-compose-state.md#10-stability-and-skipping)).
- One UI state per screen is the norm. Several flows are fine when they change independently and at very different rates.

## 5. Exposing state with StateFlow

`StateFlow` is an observable, hot flow that always has a current value (`.value`) and emits each new distinct value to collectors. It's the standard way to expose UI state from a ViewModel.

### The backing property pattern

```kotlin
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update
import kotlin.random.Random

class DiceRollViewModel : ViewModel() {

    // Private and mutable: only this class can change the state
    private val _uiState = MutableStateFlow(DiceUiState())

    // Public and read-only: the UI can observe but not modify
    val uiState: StateFlow<DiceUiState> = _uiState.asStateFlow()

    fun rollDice() {
        _uiState.update { currentState ->
            currentState.copy(
                firstDieValue = Random.nextInt(from = 1, until = 7),
                secondDieValue = Random.nextInt(from = 1, until = 7),
                numberOfRolls = currentState.numberOfRolls + 1,
            )
        }
    }
}
```

What a backing property is, in plain Kotlin: a private mutable property plus a public read-only one that exposes it.

```kotlin
private var _count = 0       // private, mutable
val count: Int               // public, read-only
    get() = _count
```

`asStateFlow()` wraps the `MutableStateFlow` in a read-only view. A plain upcast (`val uiState: StateFlow<X> = _uiState`) also hides the type, but a caller could cast it back to `MutableStateFlow`; `asStateFlow()` makes that impossible.

> Kotlin 2.x has an experimental "explicit backing fields" feature (`val uiState: StateFlow<X>` with `field = MutableStateFlow(X())`) that removes the `_uiState` duplicate. Until it's stable, the backing property is the standard pattern.

### `update {}` vs `value =`

```kotlin
_uiState.value = _uiState.value.copy(isLoading = true)  // read-modify-write: NOT atomic
_uiState.update { it.copy(isLoading = true) }            // atomic compare-and-set loop
```

Two coroutines doing read-copy-write with `.value` at the same time can lose one update. `update {}` retries until the change applies to the latest value. Use `update` whenever the new state depends on the old one. Assigning `.value` directly is fine for a complete replacement (`_uiState.value = GameUiState()`).

Because `update` may **re-run its lambda**, keep the lambda pure: no side effects (no logging analytics, no picking random words that also mutate a set), just compute the new state.

`StateFlow` is **conflated** and uses **equality**: setting a value equal to the current one emits nothing, and a fast sequence of values may deliver only the latest to a slow collector. That's exactly right for state, and exactly why it's wrong for events ([section 8](#8-one-time-events)).

### Deriving state from data flows with `stateIn`

When the state comes from repositories that already expose `Flow`s (Room, DataStore), don't collect them into a `MutableStateFlow` by hand. Transform them and convert the result with `stateIn`:

```kotlin
class TaskListViewModel(
    private val taskRepository: TaskRepository,
) : ViewModel() {

    private val filter = MutableStateFlow(TaskFilter.ALL)

    val uiState: StateFlow<TaskListUiState> =
        // Explicit type arguments so the flow is Flow<TaskListUiState>, not Flow<Success>,
        // which lets catch {} emit an Error
        combine<List<Task>, TaskFilter, TaskListUiState>(
            taskRepository.observeTasks(),
            filter,
        ) { tasks, currentFilter ->
            TaskListUiState.Success(
                tasks = tasks.filter { currentFilter.matches(it) },
                filter = currentFilter,
            )
        }
            .catch { e -> emit(TaskListUiState.Error(e.message ?: "Unknown error")) }
            .stateIn(
                scope = viewModelScope,
                started = SharingStarted.WhileSubscribed(5_000),
                initialValue = TaskListUiState.Loading,
            )

    fun onFilterChange(newFilter: TaskFilter) {
        filter.value = newFilter
    }
}

enum class TaskFilter {
    ALL, ACTIVE, COMPLETED;
    fun matches(task: Task) = when (this) {
        ALL -> true
        ACTIVE -> !task.isCompleted
        COMPLETED -> task.isCompleted
    }
}

sealed interface TaskListUiState {
    data object Loading : TaskListUiState
    data class Success(val tasks: List<Task>, val filter: TaskFilter) : TaskListUiState
    data class Error(val message: String) : TaskListUiState
}
```

Why `SharingStarted.WhileSubscribed(5_000)`:

- The upstream (e.g. a Room query) runs only while the UI collects.
- When the app goes to background the UI stops collecting; after 5 seconds the upstream is stopped, saving resources.
- A rotation takes far less than 5 seconds, so the upstream is **not** restarted on configuration change.

Other choices: `SharingStarted.Eagerly` (start immediately, never stop; for state you always want warm), `SharingStarted.Lazily` (start on first subscriber, never stop). Details in [Kotlin Flow](06-kotlin-flow.md#13-statein-sharein-and-sharingstarted).

| Pattern | Use when |
|---|---|
| `MutableStateFlow` + `update {}` | State mainly changes in response to user actions / one-shot loads |
| `combine(...).stateIn(...)` | State is a function of data streams (+ small inputs like a filter/query held in `MutableStateFlow`) |
| Both | Common: user-input flows combined with repository flows, then `stateIn` |

Avoid kicking off work in `init {}` when you can: a `stateIn` pipeline starts lazily when the UI subscribes, which is easier to test and doesn't do work for a ViewModel nobody observes. If you load in `init`, it's still correct, just eager.

### Compose `mutableStateOf` in a ViewModel?

You may hold Compose state in a ViewModel (`var userGuess by mutableStateOf("") private set`). It's officially supported and is the recommended way to back a `TextField` from a ViewModel: updates are synchronous, so the cursor never jumps (asynchronous updates to a text field's value cause lost characters and cursor glitches). The trade-off: the ViewModel then depends on the Compose runtime and its state can't be transformed with Flow operators. Use `StateFlow` for screen state and consider `mutableStateOf` (or `TextFieldState`) for text input. The worked example in [section 12](#12-worked-example-the-unscramble-game) does exactly this.

## 6. Collecting state in Compose: Route vs Screen

### collectAsStateWithLifecycle

```kotlin
import androidx.lifecycle.compose.collectAsStateWithLifecycle

val uiState by viewModel.uiState.collectAsStateWithLifecycle()
```

It collects only while the lifecycle is at least `STARTED` and stops in background, so `WhileSubscribed` upstreams can stop too. It comes from `libs.androidx.lifecycle.runtime.compose`.

> Legacy you'll still see: `collectAsState()`. It keeps collecting while the app is in background (wasting resources and keeping upstreams alive). Use the lifecycle-aware version on Android.

### Split: stateful Route, stateless Screen

```kotlin
// Route: knows about the ViewModel and navigation. Not previewable, thin.
@Composable
fun TaskListRoute(
    onTaskClick: (Long) -> Unit,
    viewModel: TaskListViewModel = hiltViewModel(),
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    TaskListScreen(
        uiState = uiState,
        onFilterChange = viewModel::onFilterChange,
        onTaskClick = onTaskClick,
    )
}

// Screen: pure function of state + callbacks. Previewable and testable.
@Composable
fun TaskListScreen(
    uiState: TaskListUiState,
    onFilterChange: (TaskFilter) -> Unit,
    onTaskClick: (Long) -> Unit,
    modifier: Modifier = Modifier,
) {
    when (uiState) {
        TaskListUiState.Loading -> CenteredProgress(modifier)
        is TaskListUiState.Error -> ErrorMessage(uiState.message, modifier)
        is TaskListUiState.Success -> TaskList(uiState.tasks, uiState.filter, onFilterChange, onTaskClick, modifier)
    }
}

@Preview(showBackground = true)
@Composable
private fun TaskListScreenPreview() {
    AppTheme {
        TaskListScreen(
            uiState = TaskListUiState.Success(
                tasks = listOf(Task(id = 1, title = "Write guide", isCompleted = false)),
                filter = TaskFilter.ALL,
            ),
            onFilterChange = {},
            onTaskClick = {},
        )
    }
}
```

Why:

- Previews can't create Hilt ViewModels (and shouldn't hit repositories). A stateless Screen previews any state, including loading and error.
- Compose UI tests set any state directly, with no fake repositories.
- Navigation callbacks (`onTaskClick`) stay at the Route level; the ViewModel never holds a `NavController`.

### Never pass the ViewModel down the tree

```kotlin
// AVOID
@Composable fun TaskRow(task: Task, viewModel: TaskListViewModel) { /* viewModel.toggle(task.id) */ }

// DO
@Composable fun TaskRow(task: Task, onToggle: () -> Unit, modifier: Modifier = Modifier) { /* onToggle() */ }
```

Passing a ViewModel down couples every child to a specific screen, makes children unpreviewable, and hides which state each child really reads. Pass only the data each child needs and lambdas for events. The same goes for providing a ViewModel through a `CompositionLocal`.

## 7. Unidirectional data flow and actions

UDF: **state flows down, events flow up**.

```
   +-----------------+
   |   Data layer    |
   +-----------------+
        : application data (Flow / suspend)
        v
+-----------------------+
|       UI layer        |
|  +-----------------+  |
|  |    ViewModel    |  |
|  +-----------------+  |
|     ^        |        |
|  events   UI state    |
|     |        v        |
|  +-----------------+  |
|  |   UI elements   |  |
|  +-----------------+  |
+-----------------------+
```

The loop:

1. **Event**: the UI (a click) or another layer (session expired) produces an event and passes it up to the ViewModel.
2. **Update state**: the ViewModel handles it, possibly calls the data layer, and updates the state.
3. **Display state**: the new state flows down and the UI renders it.

Implications: the ViewModel holds and exposes state; the UI state is application data transformed by the ViewModel; the UI only notifies events; the updated state is fed back to the UI. This repeats for every state mutation.

### One function per event, or a single `onAction`

For small screens, one public function per event is clear (`rollDice()`, `onFilterChange()`). When a screen has many events, a sealed `Action` type keeps the Screen signature short and makes all inputs explicit:

```kotlin
sealed interface TaskEditAction {
    data class TitleChanged(val title: String) : TaskEditAction
    data class DescriptionChanged(val description: String) : TaskEditAction
    data class DueDateSelected(val epochDay: Long?) : TaskEditAction
    data object SaveClicked : TaskEditAction
    data object DeleteClicked : TaskEditAction
}

class TaskEditViewModel(/* ... */) : ViewModel() {
    private val _uiState = MutableStateFlow(TaskEditUiState())
    val uiState: StateFlow<TaskEditUiState> = _uiState.asStateFlow()

    fun onAction(action: TaskEditAction) {
        when (action) {
            is TaskEditAction.TitleChanged -> _uiState.update { it.copy(title = action.title, titleError = null) }
            is TaskEditAction.DescriptionChanged -> _uiState.update { it.copy(description = action.description) }
            is TaskEditAction.DueDateSelected -> _uiState.update { it.copy(dueEpochDay = action.epochDay) }
            TaskEditAction.SaveClicked -> save()
            TaskEditAction.DeleteClicked -> delete()
        }
    }

    private fun save() { /* validate, call repository, update state */ }
    private fun delete() { /* ... */ }
}

@Composable
fun TaskEditScreen(uiState: TaskEditUiState, onAction: (TaskEditAction) -> Unit) {
    OutlinedTextField(
        value = uiState.title,
        onValueChange = { onAction(TaskEditAction.TitleChanged(it)) },
        isError = uiState.titleError != null,
    )
    Button(onClick = { onAction(TaskEditAction.SaveClicked) }) { Text("Save") }
}
```

Navigation-only actions (back, open details) are usually handled in the Route and not sent to the ViewModel, unless the ViewModel must decide (e.g. "navigate only if save succeeded").

## 8. One-time events

"Show a snackbar", "navigate after save", "play a sound": things that should happen **once**. There are two schools; know both.

### Preferred: model the event as state

Official guidance: ViewModel events should become **UI state**, and the UI tells the ViewModel when it has handled them. State can't be lost (it survives rotation, and the `StateFlow` holds it until consumed).

```kotlin
data class SettingsUiState(
    val isSaving: Boolean = false,
    val userMessage: String? = null,     // the "event"
    val isSaved: Boolean = false,        // drives navigation
)

class SettingsViewModel(private val repository: SettingsRepository) : ViewModel() {
    private val _uiState = MutableStateFlow(SettingsUiState())
    val uiState: StateFlow<SettingsUiState> = _uiState.asStateFlow()

    fun save(settings: Settings) {
        viewModelScope.launch {
            _uiState.update { it.copy(isSaving = true) }
            val result = runCatchingNonCancellation { repository.save(settings) }
            _uiState.update {
                if (result.isSuccess) it.copy(isSaving = false, isSaved = true)
                else it.copy(isSaving = false, userMessage = "Could not save settings")
            }
        }
    }

    fun userMessageShown() {
        _uiState.update { it.copy(userMessage = null) }
    }
}

@Composable
fun SettingsRoute(onSaved: () -> Unit, viewModel: SettingsViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    val snackbarHostState = remember { SnackbarHostState() }

    // Snackbar: show, then tell the ViewModel it's consumed
    uiState.userMessage?.let { message ->
        LaunchedEffect(message) {
            snackbarHostState.showSnackbar(message)
            viewModel.userMessageShown()
        }
    }

    // Navigation driven by state
    val currentOnSaved by rememberUpdatedState(onSaved)
    LaunchedEffect(uiState.isSaved) {
        if (uiState.isSaved) currentOnSaved()
    }

    Scaffold(snackbarHost = { SnackbarHost(snackbarHostState) }) { padding ->
        SettingsScreen(uiState = uiState, onSave = viewModel::save, modifier = Modifier.padding(padding))
    }
}
```

`runCatchingNonCancellation` is a small helper (see [section 11](#11-coroutines-inside-a-viewmodel)) that, unlike `runCatching`, doesn't swallow cancellation. Effects (`LaunchedEffect`, `rememberUpdatedState`) are explained in [side effects](04-compose-side-effects.md).

### Alternative: a Channel

Many teams prefer a `Channel` for fire-and-forget effects, especially navigation. A `Channel` buffers events until someone receives them, and each event is delivered to **one** collector.

```kotlin
sealed interface SettingsEvent {
    data object NavigateBack : SettingsEvent
    data class ShowMessage(val text: String) : SettingsEvent
}

class SettingsViewModel(private val repository: SettingsRepository) : ViewModel() {
    private val _events = Channel<SettingsEvent>(Channel.BUFFERED)
    val events: Flow<SettingsEvent> = _events.receiveAsFlow()

    fun save(settings: Settings) {
        viewModelScope.launch {
            repository.save(settings)
            _events.send(SettingsEvent.NavigateBack)
        }
    }
}
```

Collect it lifecycle-aware, on `Dispatchers.Main.immediate` to minimize the window where an event is received but the UI can't process it:

```kotlin
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.compose.LocalLifecycleOwner
import androidx.lifecycle.repeatOnLifecycle

@Composable
fun <T> ObserveAsEvents(events: Flow<T>, vararg keys: Any?, onEvent: (T) -> Unit) {
    val lifecycleOwner = LocalLifecycleOwner.current
    val currentOnEvent by rememberUpdatedState(onEvent)
    LaunchedEffect(events, lifecycleOwner, *keys) {
        lifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
            withContext(Dispatchers.Main.immediate) {
                events.collect { currentOnEvent(it) }
            }
        }
    }
}

// In the Route
val scope = rememberCoroutineScope()
val snackbarHostState = remember { SnackbarHostState() }
ObserveAsEvents(viewModel.events) { event ->
    when (event) {
        SettingsEvent.NavigateBack -> onBack()
        is SettingsEvent.ShowMessage -> scope.launch { snackbarHostState.showSnackbar(event.text) }
    }
}
```

### Why not `MutableSharedFlow()` for events?

With default settings (`replay = 0`), a `SharedFlow` drops events emitted while nobody collects: during a rotation, or while the app is in background. The event is silently lost. `StateFlow` is wrong too: it conflates and ignores equal values, so two identical "show error" events show once.

| Approach | Lost on rotation/background? | Survives process death? | Multiple collectors | Notes |
|---|---|---|---|---|
| State + "consumed" callback | No | Yes, if in `SavedStateHandle` | All see it | Official recommendation; slightly more code |
| `Channel` + `receiveAsFlow()` | Very unlikely (buffered; tiny window covered by `Main.immediate`) | No | One receives each event | Popular, concise; fine for navigation/snackbars |
| `MutableSharedFlow()` (replay 0) | **Yes** | No | All active collectors | Only for true broadcasts where loss is acceptable |
| `MutableStateFlow<Event?>` | No | Possibly | All | Conflates/drops duplicates; needs reset |

Pick one approach per project and use it consistently.

## 9. SavedStateHandle and process death

`SavedStateHandle` is a key-value map passed to the ViewModel, backed by the saved instance state. It survives process death. It also contains the **navigation arguments** of the destination.

Hilt and `viewModelFactory { }` provide it automatically; just add it to the constructor.

```kotlin
class SearchViewModel(
    private val savedStateHandle: SavedStateHandle,
    private val searchRepository: SearchRepository,
) : ViewModel() {

    // A StateFlow that reads and survives process death; updated by writing the key
    val query: StateFlow<String> = savedStateHandle.getStateFlow(QUERY_KEY, "")

    @OptIn(ExperimentalCoroutinesApi::class, FlowPreview::class)
    val results: StateFlow<SearchResults> = query
        .debounce(300)
        .flatMapLatest { q ->
            if (q.isBlank()) flowOf(SearchResults.Idle)
            else searchRepository.search(q).map { items ->
                if (items.isEmpty()) SearchResults.Empty else SearchResults.Loaded(items)
            }
        }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), SearchResults.Idle)

    fun onQueryChange(newQuery: String) {
        savedStateHandle[QUERY_KEY] = newQuery
    }

    private companion object {
        const val QUERY_KEY = "query"
    }
}
```

API summary:

| API | Purpose |
|---|---|
| `savedStateHandle["key"] = value` / `savedStateHandle.get<T>("key")` | Read/write a value |
| `getStateFlow(key, initial)` | Read-only `StateFlow` of a key; write with `set` |
| `getMutableStateFlow(key, initial)` | Newer lifecycle versions: a writable `MutableStateFlow` backed by the key |
| `savedStateHandle.toRoute<Route>()` | Decode the type-safe navigation route (arguments) |
| `saveable { mutableStateOf(...) }` | Compose `MutableState` backed by the handle (`@OptIn(SavedStateHandleSaveableApi::class)`) |
| `contains`, `remove`, `keys()` | Housekeeping |

Values must be Bundle-able (primitives, `String`, `Parcelable`, arrays, lists of those). Keep them small, just like `rememberSaveable`.

### Navigation arguments with type-safe routes

```kotlin
import androidx.navigation.toRoute

@Serializable
data class TaskDetail(val taskId: Long)

class TaskDetailViewModel(
    savedStateHandle: SavedStateHandle,
    private val taskRepository: TaskRepository,
) : ViewModel() {

    private val route: TaskDetail = savedStateHandle.toRoute<TaskDetail>()

    val uiState: StateFlow<TaskDetailUiState> = taskRepository.observeTask(route.taskId)
        .map { task -> if (task == null) TaskDetailUiState.NotFound else TaskDetailUiState.Success(task) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), TaskDetailUiState.Loading)
}
```

Pass IDs as arguments and load the data from the repository; don't pass whole objects. For unit tests, the `navigation-testing` artifact can build a `SavedStateHandle` from a route object; otherwise construct it with the raw keys, e.g. `SavedStateHandle(mapOf("taskId" to 42L))`. See [Navigation](07-navigation.md).

### What goes where

| Data | Store in |
|---|---|
| Data loaded from DB/network | Repository; reload after process death |
| Navigation arguments | Route (read via `toRoute`) |
| Small user input not yet persisted (search query, draft, current step, selected tab ID) | `SavedStateHandle` |
| Pure UI element state | `rememberSaveable` in the composable |

## 10. Factories without Hilt

The default factory can only create ViewModels with a no-argument constructor (or a `SavedStateHandle`-only one). For dependencies, give the ViewModel a factory. The modern way uses `CreationExtras` and the `viewModelFactory` DSL:

```kotlin
import androidx.lifecycle.ViewModelProvider.AndroidViewModelFactory.Companion.APPLICATION_KEY
import androidx.lifecycle.createSavedStateHandle
import androidx.lifecycle.viewmodel.initializer
import androidx.lifecycle.viewmodel.viewModelFactory

class TaskListViewModel(
    private val taskRepository: TaskRepository,
    private val savedStateHandle: SavedStateHandle,
) : ViewModel() {
    // ...

    companion object {
        val Factory: ViewModelProvider.Factory = viewModelFactory {
            initializer {
                // `this` is CreationExtras
                val app = this[APPLICATION_KEY] as TodoApplication
                TaskListViewModel(
                    taskRepository = app.container.taskRepository,
                    savedStateHandle = createSavedStateHandle(),
                )
            }
        }
    }
}

// A minimal manual DI container held by the Application
class TodoApplication : Application() {
    lateinit var container: AppContainer
    override fun onCreate() {
        super.onCreate()
        container = DefaultAppContainer(this)
    }
}
```

Use it:

```kotlin
@Composable
fun TaskListRoute(viewModel: TaskListViewModel = viewModel(factory = TaskListViewModel.Factory)) { /* ... */ }

// Or inline, with the initializer overload of viewModel():
val viewModel = viewModel {
    TaskListViewModel(
        taskRepository = (this[APPLICATION_KEY] as TodoApplication).container.taskRepository,
        savedStateHandle = createSavedStateHandle(),
    )
}

// Activity / Fragment
private val viewModel: TaskListViewModel by viewModels { TaskListViewModel.Factory }
```

Passing a runtime value (an ID that isn't a nav argument) works by capturing it in the initializer: `viewModel(key = "task-$id") { TaskViewModel(id, repo) }`. With Hilt, use assisted injection ([08](08-hilt.md)).

> Legacy you'll still see: classes implementing `ViewModelProvider.Factory` with `override fun <T : ViewModel> create(modelClass: Class<T>): T` and an unchecked cast, or `AbstractSavedStateViewModelFactory`. They still work; the DSL is shorter and type-safe.

For anything beyond a small app, use Hilt and skip factories entirely ([08](08-hilt.md)).

## 11. Coroutines inside a ViewModel

`viewModelScope` is a `CoroutineScope` tied to the ViewModel: it runs on `Dispatchers.Main.immediate` and is cancelled in `onCleared()`. Launch screen work there.

```kotlin
fun refresh() {
    viewModelScope.launch {
        _uiState.update { it.copy(isRefreshing = true) }
        try {
            newsRepository.refresh()            // main-safe suspend function; switches dispatcher internally
        } catch (e: IOException) {
            _uiState.update { it.copy(userMessage = "No connection") }
        } finally {
            _uiState.update { it.copy(isRefreshing = false) }
        }
    }
}
```

Rules:

- Repositories expose **main-safe** suspend functions and flows (they use `withContext(Dispatchers.IO)`/`flowOn` internally), so the ViewModel doesn't switch dispatchers itself.
- Don't catch `Exception` or `Throwable` broadly without rethrowing `CancellationException`, otherwise cancellation stops working. `runCatching` has the same problem. A helper:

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

- Never use `GlobalScope`. Work that must outlive the screen (upload, sync) belongs in WorkManager or an application-scoped `CoroutineScope` in the data layer ([11](11-services-background-work.md)).
- Release non-coroutine resources in `onCleared()` or register them with `addCloseable(closeable)`.
- Don't expose `suspend` functions from the ViewModel for the UI to call; expose plain functions that launch in `viewModelScope`. Otherwise the work runs in the composition's scope and dies on rotation.

## 12. Worked example: the Unscramble game

The Android Basics codelab app, modernized: the player sees a scrambled word and must guess it. Ten words per game; a correct guess gives 20 points; Skip moves on without points; at the end a dialog shows the score and offers Play again or Exit.

What changed from the original codelab code: `collectAsStateWithLifecycle()` instead of `collectAsState()`, a Route/Screen split, the ViewModel isn't passed into the layout, the final dialog shows the **real** score (the original hardcoded `0`), Exit is a hoisted callback (`LocalActivity`) instead of casting `LocalContext.current as Activity`, random word picking happens outside the `update {}` lambda, the shuffle can't loop forever, and the ViewModel accepts its word list and `Random` for testability.

### Data

```kotlin
// data/WordsData.kt
package com.example.unscramble.data

const val MAX_NO_OF_WORDS = 10
const val SCORE_INCREASE = 20

val allWords: Set<String> = setOf(
    "animal", "auto", "anecdote", "alphabet", "balloon", "basket", "birthday", "camera",
    "candle", "classroom", "coffee", "creative", "dinosaur", "doorknob", "elephant", "emerald",
    "flowers", "frequent", "guitar", "grocery", "homemade", "honey", "igloo", "journal",
    "kangaroo", "keyboard", "kitchen", "landscape", "lemon", "magazine", "melody", "mountain",
    "octopus", "painting", "pillow", "podcast", "puzzle", "recipe", "restaurant", "spaceship",
    "sunrise", "together", "tourist", "unicorn", "violin", "volcano", "waffle", "xylophone",
    "yogurt", "zebra",
)
```

### UI state

```kotlin
// ui/GameUiState.kt
package com.example.unscramble.ui

data class GameUiState(
    val currentScrambledWord: String = "",
    val currentWordCount: Int = 1,
    val score: Int = 0,
    val isGuessedWordWrong: Boolean = false,
    val isGameOver: Boolean = false,
)
```

### ViewModel

```kotlin
// ui/GameViewModel.kt
package com.example.unscramble.ui

import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import androidx.lifecycle.ViewModel
import com.example.unscramble.data.MAX_NO_OF_WORDS
import com.example.unscramble.data.SCORE_INCREASE
import com.example.unscramble.data.allWords
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update
import kotlin.random.Random

class GameViewModel(
    private val words: Set<String> = allWords,
    private val random: Random = Random.Default,
) : ViewModel() {

    init {
        require(words.size >= MAX_NO_OF_WORDS) { "Need at least $MAX_NO_OF_WORDS words" }
    }

    // Screen state: observed by the UI, only modified here
    private val _uiState = MutableStateFlow(GameUiState())
    val uiState: StateFlow<GameUiState> = _uiState.asStateFlow()

    // Text field state: Compose state for synchronous updates (no cursor jumps), see section 5
    var userGuess by mutableStateOf("")
        private set

    // Internal game data: not part of the UI state
    private val usedWords = mutableSetOf<String>()
    private var currentWord = ""

    init {
        resetGame()
    }

    fun resetGame() {
        usedWords.clear()
        userGuess = ""
        _uiState.value = GameUiState(currentScrambledWord = pickRandomWordAndShuffle())
    }

    fun updateUserGuess(guessedWord: String) {
        userGuess = guessedWord
    }

    fun checkUserGuess() {
        if (userGuess.trim().equals(currentWord, ignoreCase = true)) {
            // Correct: increase the score and move to the next round
            updateGameState(updatedScore = _uiState.value.score + SCORE_INCREASE)
        } else {
            // Wrong: flag the error, keep the same word
            _uiState.update { it.copy(isGuessedWordWrong = true) }
        }
        updateUserGuess("")
    }

    fun skipWord() {
        updateGameState(updatedScore = _uiState.value.score)
        updateUserGuess("")
    }

    private fun updateGameState(updatedScore: Int) {
        if (usedWords.size == MAX_NO_OF_WORDS) {
            // Last round played
            _uiState.update {
                it.copy(isGuessedWordWrong = false, score = updatedScore, isGameOver = true)
            }
        } else {
            // Pick OUTSIDE update {}: the lambda may re-run and must not have side effects
            val nextScrambled = pickRandomWordAndShuffle()
            _uiState.update {
                it.copy(
                    isGuessedWordWrong = false,
                    currentScrambledWord = nextScrambled,
                    currentWordCount = it.currentWordCount + 1,
                    score = updatedScore,
                )
            }
        }
    }

    private fun pickRandomWordAndShuffle(): String {
        currentWord = (words - usedWords).random(random)
        usedWords += currentWord
        return shuffle(currentWord)
    }

    private fun shuffle(word: String): String {
        if (word.toSet().size < 2) return word     // "aaa" can't be scrambled: avoid an endless loop
        val chars = word.toCharArray()
        do {
            chars.shuffle(random)
        } while (String(chars) == word)
        return String(chars)
    }
}
```

All constructor parameters have defaults, so Kotlin generates a no-argument constructor and the default `viewModel()` factory can create it. Tests pass their own words and a seeded `Random`.

### Strings

```xml
<!-- res/values/strings.xml -->
<resources>
    <string name="app_name">Unscramble</string>
    <string name="instructions">Unscramble the word using all the letters.</string>
    <string name="word_count">%1$d/%2$d</string>
    <string name="score">Score: %d</string>
    <string name="enter_your_word">Enter your word</string>
    <string name="wrong_guess">Wrong guess!</string>
    <string name="submit">Submit</string>
    <string name="skip">Skip</string>
    <string name="congratulations">Congratulations!</string>
    <string name="you_scored">You scored: %d</string>
    <string name="play_again">Play again</string>
    <string name="exit">Exit</string>
</resources>
```

### Route and Screen

```kotlin
// ui/GameScreen.kt
package com.example.unscramble.ui

import androidx.activity.compose.LocalActivity
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.text.KeyboardActions
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.res.stringResource
import androidx.compose.ui.text.input.ImeAction
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.lifecycle.viewmodel.compose.viewModel
import com.example.unscramble.R
import com.example.unscramble.data.MAX_NO_OF_WORDS

// Stateful entry point: owns the ViewModel, wires callbacks
@Composable
fun GameRoute(gameViewModel: GameViewModel = viewModel()) {
    val gameUiState by gameViewModel.uiState.collectAsStateWithLifecycle()
    val activity = LocalActivity.current

    GameScreen(
        uiState = gameUiState,
        userGuess = gameViewModel.userGuess,
        onUserGuessChanged = gameViewModel::updateUserGuess,
        onSubmit = gameViewModel::checkUserGuess,
        onSkip = gameViewModel::skipWord,
        onPlayAgain = gameViewModel::resetGame,
        onExit = { activity?.finish() },
    )
}

// Stateless screen: previewable and testable
@Composable
fun GameScreen(
    uiState: GameUiState,
    userGuess: String,
    onUserGuessChanged: (String) -> Unit,
    onSubmit: () -> Unit,
    onSkip: () -> Unit,
    onPlayAgain: () -> Unit,
    onExit: () -> Unit,
    modifier: Modifier = Modifier,
) {
    val mediumPadding = 16.dp

    Column(
        modifier = modifier
            .verticalScroll(rememberScrollState())
            .safeDrawingPadding()
            .padding(mediumPadding),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally,
    ) {
        Text(
            text = stringResource(R.string.app_name),
            style = MaterialTheme.typography.titleLarge,
        )
        GameLayout(
            currentScrambledWord = uiState.currentScrambledWord,
            wordCount = uiState.currentWordCount,
            userGuess = userGuess,
            isGuessWrong = uiState.isGuessedWordWrong,
            onUserGuessChanged = onUserGuessChanged,
            onKeyboardDone = onSubmit,
            modifier = Modifier
                .fillMaxWidth()
                .wrapContentHeight()
                .padding(mediumPadding),
        )
        Column(
            modifier = Modifier
                .fillMaxWidth()
                .padding(mediumPadding),
            verticalArrangement = Arrangement.spacedBy(mediumPadding),
            horizontalAlignment = Alignment.CenterHorizontally,
        ) {
            Button(modifier = Modifier.fillMaxWidth(), onClick = onSubmit) {
                Text(text = stringResource(R.string.submit))
            }
            OutlinedButton(modifier = Modifier.fillMaxWidth(), onClick = onSkip) {
                Text(text = stringResource(R.string.skip))
            }
        }
        GameStatus(score = uiState.score, modifier = Modifier.padding(20.dp))

        if (uiState.isGameOver) {
            FinalScoreDialog(
                score = uiState.score,
                onPlayAgain = onPlayAgain,
                onExit = onExit,
            )
        }
    }
}

@Composable
fun GameLayout(
    currentScrambledWord: String,
    wordCount: Int,
    userGuess: String,
    isGuessWrong: Boolean,
    onUserGuessChanged: (String) -> Unit,
    onKeyboardDone: () -> Unit,
    modifier: Modifier = Modifier,
) {
    val mediumPadding = 16.dp

    Card(modifier = modifier, elevation = CardDefaults.cardElevation(defaultElevation = 5.dp)) {
        Column(
            verticalArrangement = Arrangement.spacedBy(mediumPadding),
            horizontalAlignment = Alignment.CenterHorizontally,
            modifier = Modifier.padding(mediumPadding),
        ) {
            Text(
                text = stringResource(R.string.word_count, wordCount, MAX_NO_OF_WORDS),
                modifier = Modifier
                    .clip(RoundedCornerShape(8.dp))
                    .background(MaterialTheme.colorScheme.surfaceTint)
                    .padding(horizontal = 10.dp, vertical = 4.dp)
                    .align(Alignment.End),
                style = MaterialTheme.typography.titleMedium,
                color = MaterialTheme.colorScheme.onPrimary,
            )
            Text(text = currentScrambledWord, style = MaterialTheme.typography.displayMedium)
            Text(
                text = stringResource(R.string.instructions),
                textAlign = TextAlign.Center,
                style = MaterialTheme.typography.titleMedium,
            )
            OutlinedTextField(
                value = userGuess,
                singleLine = true,
                shape = MaterialTheme.shapes.large,
                modifier = Modifier.fillMaxWidth(),
                onValueChange = onUserGuessChanged,
                label = {
                    Text(
                        if (isGuessWrong) stringResource(R.string.wrong_guess)
                        else stringResource(R.string.enter_your_word)
                    )
                },
                isError = isGuessWrong,
                keyboardOptions = KeyboardOptions(imeAction = ImeAction.Done),
                keyboardActions = KeyboardActions(onDone = { onKeyboardDone() }),
            )
        }
    }
}

@Composable
fun GameStatus(score: Int, modifier: Modifier = Modifier) {
    Card(modifier = modifier) {
        Text(
            text = stringResource(R.string.score, score),
            style = MaterialTheme.typography.headlineMedium,
            modifier = Modifier.padding(8.dp),
        )
    }
}
```

Data flowing through the screen:

```
+------------------------------------------------------+
|                    GameViewModel                     |
|   uiState: StateFlow<GameUiState>   userGuess: State |
+------------------------------------------------------+
     |  GameUiState, userGuess          ^  updateUserGuess(), checkUserGuess(),
     v                                  |  skipWord(), resetGame()
+------------------------------------------------------+
|  GameRoute -> GameScreen -> GameLayout / GameStatus  |
+------------------------------------------------------+
```

### The final score AlertDialog

```kotlin
@Composable
private fun FinalScoreDialog(
    score: Int,
    onPlayAgain: () -> Unit,
    onExit: () -> Unit,
    modifier: Modifier = Modifier,
) {
    AlertDialog(
        onDismissRequest = {
            // Called on outside tap or back press. Leaving it empty keeps the dialog open,
            // forcing the user to pick an option. Use onPlayAgain() here to dismiss instead.
        },
        title = { Text(stringResource(R.string.congratulations)) },
        text = { Text(stringResource(R.string.you_scored, score)) },
        modifier = modifier,
        dismissButton = {
            TextButton(onClick = onExit) { Text(stringResource(R.string.exit)) }
        },
        confirmButton = {
            TextButton(onClick = onPlayAgain) { Text(stringResource(R.string.play_again)) }
        },
    )
}
```

Dialogs are UI state like any other: shown when a condition in the state is true (`isGameOver`), dismissed by an event that changes the state (`resetGame()`). If you need `DialogProperties` (e.g. `dismissOnClickOutside = false`), pass `properties = DialogProperties(...)`.

### Preview

```kotlin
@Preview(showBackground = true)
@Composable
private fun GameScreenPreview() {
    UnscrambleTheme {
        GameScreen(
            uiState = GameUiState(currentScrambledWord = "lbaloon", currentWordCount = 3, score = 40),
            userGuess = "",
            onUserGuessChanged = {}, onSubmit = {}, onSkip = {}, onPlayAgain = {}, onExit = {},
        )
    }
}
```

### Activity

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        enableEdgeToEdge()
        super.onCreate(savedInstanceState)
        setContent {
            UnscrambleTheme {
                Surface(modifier = Modifier.fillMaxSize()) {
                    GameRoute()
                }
            }
        }
    }
}
```

Rotate the device mid-game: score, word and count are preserved because the `GameViewModel` survives. Kill the process in background and the game restarts. To survive that too, move `currentWord`, `usedWords` and the score into `SavedStateHandle`.

## 13. Unit testing ViewModels

ViewModels are plain classes: test them with local JVM tests (`src/test`), fake repositories and `kotlinx-coroutines-test` (`libs.kotlinx.coroutines.test`). Add Turbine (`libs.turbine`) for asserting flow emissions.

### MainDispatcherRule

`viewModelScope` uses `Dispatchers.Main`, which doesn't exist on the JVM. Replace it with a test dispatcher:

```kotlin
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.test.TestDispatcher
import kotlinx.coroutines.test.UnconfinedTestDispatcher
import kotlinx.coroutines.test.resetMain
import kotlinx.coroutines.test.setMain
import org.junit.rules.TestWatcher
import org.junit.runner.Description

@OptIn(ExperimentalCoroutinesApi::class)
class MainDispatcherRule(
    val testDispatcher: TestDispatcher = UnconfinedTestDispatcher(),
) : TestWatcher() {
    override fun starting(description: Description) = Dispatchers.setMain(testDispatcher)
    override fun finished(description: Description) = Dispatchers.resetMain()
}
```

`runTest` picks up the scheduler of the dispatcher installed as Main, so virtual time (`advanceTimeBy`, `advanceUntilIdle`) is shared between the test and `viewModelScope`.

### Testing the Unscramble ViewModel (no coroutines needed)

```kotlin
class GameViewModelTest {

    // Words with distinct letter sets, so a scrambled word maps to exactly one answer
    private val words = setOf("cat", "dog", "bird", "fish", "lion", "bear", "wolf", "frog", "duck", "goat", "mouse")
    private val viewModel = GameViewModel(words = words, random = Random(42))

    private fun unscramble(scrambled: String) =
        words.first { it.toList().sorted() == scrambled.toList().sorted() }

    @Test
    fun correctGuess_scoreIncreasedAndErrorFlagUnset() {
        val answer = unscramble(viewModel.uiState.value.currentScrambledWord)

        viewModel.updateUserGuess(answer)
        viewModel.checkUserGuess()

        val state = viewModel.uiState.value
        assertEquals(SCORE_INCREASE, state.score)
        assertFalse(state.isGuessedWordWrong)
        assertEquals(2, state.currentWordCount)
        assertEquals("", viewModel.userGuess)
    }

    @Test
    fun wrongGuess_errorFlagSet_scoreUnchanged() {
        viewModel.updateUserGuess("zzz")
        viewModel.checkUserGuess()

        val state = viewModel.uiState.value
        assertTrue(state.isGuessedWordWrong)
        assertEquals(0, state.score)
        assertEquals(1, state.currentWordCount)
    }

    @Test
    fun allWordsGuessed_gameOverWithMaxScore() {
        repeat(MAX_NO_OF_WORDS) {
            viewModel.updateUserGuess(unscramble(viewModel.uiState.value.currentScrambledWord))
            viewModel.checkUserGuess()
        }
        val state = viewModel.uiState.value
        assertTrue(state.isGameOver)
        assertEquals(SCORE_INCREASE * MAX_NO_OF_WORDS, state.score)
        assertEquals(MAX_NO_OF_WORDS, state.currentWordCount)
    }
}
```

### Testing a `stateIn` ViewModel with a fake repository

```kotlin
class FakeTaskRepository : TaskRepository {
    private val tasks = MutableSharedFlow<List<Task>>(replay = 1)
    suspend fun emit(value: List<Task>) = tasks.emit(value)
    override fun observeTasks(): Flow<List<Task>> = tasks
    // other members...
}

class TaskListViewModelTest {

    @get:Rule
    val mainDispatcherRule = MainDispatcherRule()

    private lateinit var repository: FakeTaskRepository
    private lateinit var viewModel: TaskListViewModel

    @Before
    fun setUp() {
        // Create after the rule has installed the test Main dispatcher
        repository = FakeTaskRepository()
        viewModel = TaskListViewModel(repository)
    }

    @Test
    fun initialState_isLoading() {
        assertEquals(TaskListUiState.Loading, viewModel.uiState.value)
    }

    @Test
    fun tasksEmitted_successState() = runTest {
        // WhileSubscribed: nothing runs until someone collects. Collect in the background.
        backgroundScope.launch(UnconfinedTestDispatcher(testScheduler)) {
            viewModel.uiState.collect()
        }

        val tasks = listOf(Task(id = 1, title = "A", isCompleted = false))
        repository.emit(tasks)

        assertEquals(TaskListUiState.Success(tasks, TaskFilter.ALL), viewModel.uiState.value)
    }

    @Test
    fun filterCompleted_hidesActiveTasks() = runTest {
        viewModel.uiState.test {                                  // Turbine
            assertEquals(TaskListUiState.Loading, awaitItem())

            val active = Task(id = 1, title = "A", isCompleted = false)
            val done = Task(id = 2, title = "B", isCompleted = true)
            repository.emit(listOf(active, done))
            assertEquals(TaskListUiState.Success(listOf(active, done), TaskFilter.ALL), awaitItem())

            viewModel.onFilterChange(TaskFilter.COMPLETED)
            assertEquals(TaskListUiState.Success(listOf(done), TaskFilter.COMPLETED), awaitItem())
        }
    }
}
```

Notes:

- Reading `.value` of a `WhileSubscribed` `StateFlow` without a collector only ever shows the initial value. Start a collector in `backgroundScope` (cancelled automatically at the end of the test) or use Turbine's `test {}`.
- `StateFlow` conflates. With `UnconfinedTestDispatcher` you see each intermediate state; with `StandardTestDispatcher` you may only see the last one after `advanceUntilIdle()`. Assert on the final state, not on every intermediate one, unless the intermediate ones matter.
- Channel events: `viewModel.events.test { viewModel.save(settings); assertEquals(SettingsEvent.NavigateBack, awaitItem()) }`.
- Inject dispatchers (`ioDispatcher: CoroutineDispatcher`) in repositories rather than hardcoding `Dispatchers.IO`, so tests can pass the test dispatcher. More in [Kotlin Flow](06-kotlin-flow.md#17-testing-flows).

## 14. Common pitfalls

- **Passing the ViewModel down to child composables**: couples them to the screen and breaks previews. Pass state and lambdas.
- **Calling `viewModel()` in a reusable component**: all instances share one ViewModel.
- **Holding `Context`, Views, `NavController` or Compose state objects in the ViewModel**: memory leaks.
- **Exposing `MutableStateFlow` publicly**: the UI can modify state, breaking UDF. Expose `StateFlow` via `asStateFlow()`.
- **Read-modify-write with `.value`**: lost updates under concurrency. Use `update {}`, and keep its lambda side-effect free.
- **Mutable objects inside UI state** (`var` properties, `MutableList`): `StateFlow` compares with `equals`, so in-place mutations emit nothing. Always `copy()`.
- **`collectAsState()` on Android**: keeps collecting in background. Use `collectAsStateWithLifecycle()`.
- **`SharedFlow` with replay 0 for events**: events emitted during rotation are lost.
- **Forgetting process death**: test with "Don't keep activities"; put input drafts and IDs in `SavedStateHandle`.
- **Swallowing `CancellationException`** with `catch (e: Exception)` or `runCatching` in coroutines.
- **Calling `stateIn` in a function or getter**: each call creates a new shared flow and upstream. Assign it once to a `val`.
- **Exposing suspend functions to the UI**: work gets cancelled on rotation. Launch in `viewModelScope`.
- **Asserting `.value` of a `WhileSubscribed` flow in tests without a collector**: always the initial value.

## 15. Cheat sheet

```kotlin
// ViewModel skeleton
@HiltViewModel                                  // or a Factory without Hilt
class FooViewModel @Inject constructor(
    private val repo: FooRepository,
    private val savedStateHandle: SavedStateHandle,
) : ViewModel() {

    private val route = savedStateHandle.toRoute<FooRoute>()          // nav args

    private val _uiState = MutableStateFlow(FooUiState())
    val uiState: StateFlow<FooUiState> = _uiState.asStateFlow()

    // or derived from data:
    val items: StateFlow<List<Item>> = repo.observeItems(route.id)
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())

    fun onAction(action: FooAction) {
        when (action) {
            is FooAction.NameChanged -> _uiState.update { it.copy(name = action.name) }
            FooAction.Save -> viewModelScope.launch { repo.save(_uiState.value.name) }
        }
    }
}

// Route / Screen
@Composable
fun FooRoute(onBack: () -> Unit, viewModel: FooViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    FooScreen(uiState, viewModel::onAction, onBack)
}

@Composable
fun FooScreen(uiState: FooUiState, onAction: (FooAction) -> Unit, onBack: () -> Unit, modifier: Modifier = Modifier)

// Factory without Hilt
companion object {
    val Factory = viewModelFactory {
        initializer { FooViewModel((this[APPLICATION_KEY] as MyApp).container.fooRepo, createSavedStateHandle()) }
    }
}
```

| Need | Use |
|---|---|
| Get a ViewModel in Compose | `viewModel()` / `hiltViewModel()` in the Route |
| Share between screens of a flow | `viewModel(navController.getBackStackEntry<Graph>())` |
| Expose state | `private MutableStateFlow` + `asStateFlow()` |
| Update state | `_uiState.update { it.copy(...) }` |
| State from repository flows | `combine(...).stateIn(viewModelScope, WhileSubscribed(5_000), initial)` |
| Collect in UI | `collectAsStateWithLifecycle()` |
| Mutually exclusive screen modes | `sealed interface` with `data object Loading` |
| Snackbar / navigation once | State + consumed callback, or `Channel` + `receiveAsFlow()` |
| Survive process death | `SavedStateHandle` (`getStateFlow`, `set`) |
| Nav arguments | `savedStateHandle.toRoute<Route>()` |
| Tests | `MainDispatcherRule`, `runTest`, `backgroundScope`, Turbine `test {}` |

## 16. Official references

- ViewModel overview: https://developer.android.com/topic/libraries/architecture/viewmodel
- ViewModel scoping APIs: https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-apis
- ViewModel factories / CreationExtras: https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-factories
- Saved state module for ViewModel: https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-savedstate
- UI layer: https://developer.android.com/topic/architecture/ui-layer
- UI events: https://developer.android.com/topic/architecture/ui-layer/events
- State holders and UI state: https://developer.android.com/topic/architecture/ui-layer/stateholders
- UI state production: https://developer.android.com/topic/architecture/ui-layer/state-production
- Compose and other libraries (ViewModel, Hilt, Navigation): https://developer.android.com/develop/ui/compose/libraries
- Testing Kotlin coroutines on Android: https://developer.android.com/kotlin/coroutines/test
- Codelab, ViewModel and State in Compose (Unscramble): https://developer.android.com/codelabs/basic-android-kotlin-compose-viewmodel-and-state
- Unscramble sample: https://github.com/google-developer-training/basic-android-kotlin-compose-training-unscramble
- Dialogs in Compose: https://developer.android.com/develop/ui/compose/components/dialog
