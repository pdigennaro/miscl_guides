# Android Reference (revised)

A consolidated, up-to-date reference for building Android apps with Kotlin, Jetpack Compose, Hilt, Room, Retrofit and WorkManager.
These guides are revised and completed versions of the original notes in `compose/`, `compose/Hilt/`, `services/` and `coroutines/`. The originals are kept unchanged.

## Reading order

| # | Guide | Read it when you… |
|---|---|---|
| 01 | [Project setup](01-project-setup.md) | create a new project: Gradle, version catalog, packages, architecture overview |
| 02 | [Compose fundamentals](02-compose-fundamentals.md) | build UI: composition, layouts, modifiers, lists, theming, animation |
| 03 | [Compose state](03-compose-state.md) | decide where state lives: remember, hoisting, saveable, stability |
| 04 | [Compose side effects](04-compose-side-effects.md) | need coroutines, listeners or cleanup inside composables |
| 05 | [ViewModel and UI state](05-viewmodel-ui-state.md) | model a screen: UiState, StateFlow, events, SavedStateHandle |
| 06 | [Kotlin Flow](06-kotlin-flow.md) | work with streams: operators, StateFlow/SharedFlow, repositories |
| 07 | [Navigation](07-navigation.md) | move between screens: type-safe routes, bottom bar, back stack |
| 08 | [Hilt](08-hilt.md) | wire dependencies: modules, scopes, ViewModels, testing |
| 09 | [Room](09-room.md) | store data locally: entities, DAOs, relations, migrations |
| 10 | [Networking with Retrofit](10-networking-retrofit.md) | call HTTP APIs: OkHttp, serialization, errors, auth |
| 11 | [Services and background work](11-services-background-work.md) | run work outside the UI: WorkManager, foreground services |
| 12 | [Kotlin coroutines](12-kotlin-coroutines.md) | need the async foundations: scopes, dispatchers, cancellation, exceptions, testing (read before 05 and 06 if coroutines are new to you) |

## Where the original material went

| Original file | Revised in |
|---|---|
| `compose/ComposeIntro.md` | 02 (composition lifecycle, keys, skipping), 03 |
| `compose/JETPACK_COMPOSE.md` | 02 (modules 1-4, 6, 7), 07 (module 5 and advanced navigation) |
| `compose/ComposeState.md` | 03 |
| `compose/JetpackCompose.md` | 04 |
| `compose/JetpackSideEffects.md` | 04 |
| `compose/ComposeSideEffectsAdvanced.md` | 04 (condensed: distinct ideas and best examples kept) |
| `compose/ComposeViewmodels.md` | 05 (Unscramble example kept as a worked example) |
| `compose/KotlinFlow.md` | 06 |
| `compose/Flow_Reactive_Architecture.md` | 06 (LiveData kept as a short legacy section) |
| `compose/Hilt/hilt_android_integration_guide.md` | 08 |
| `compose/Hilt/hilt_jetpack_compose_guide.md` | 08 (generic Compose sections moved to 02) |
| `compose/RoomIntro.md` | 09 |
| `services/retrofit_android_guide.md` | 10 |
| `services/android_services_jetpack_compose_guide.md` | 11 |
| `coroutines/*.md`, `coroutines/kotlin-coroutines-guide/*.md` | 12 (Flow parts merged into 06) |
| `compose/Links.md` | links merged into each guide's "Official references" |
| *(new)* | 01 project setup |

## Conventions used in every guide

- **Modern stack**: Kotlin 2.x with the Compose Compiler Gradle plugin, KSP (no kapt), Compose BOM, Material 3, `collectAsStateWithLifecycle`, `StateFlow`, type-safe Navigation with `@Serializable` routes, Hilt via KSP. Deprecated approaches appear only in short "legacy you'll still see" notes, so you can recognize them in older code.
- **Dependencies** are written as version-catalog aliases (`libs.androidx.room.runtime`); the catalog is in [01-project-setup.md](01-project-setup.md#3-the-version-catalog-gradlelibsversionstoml). Its version numbers are a snapshot: refresh them when you start a project.
- **Structure**: each guide has a table of contents, numbered sections, then *Common pitfalls*, a *Cheat sheet* and *Official references*.
- **Naming**: `XxxRoute` (stateful, talks to the ViewModel) / `XxxScreen` (stateless, previewable), `XxxViewModel`, `XxxUiState`, `XxxAction`, `XxxEntity` (Room), `XxxDto` (network).

## Quick start: the shape of a feature

```kotlin
// Data
interface NotesRepository { fun observeNotes(): Flow<List<Note>>; suspend fun refresh() }

// ViewModel (05, 08)
@HiltViewModel
class NoteListViewModel @Inject constructor(
    private val repository: NotesRepository,
) : ViewModel() {
    val uiState: StateFlow<NoteListUiState> = repository.observeNotes()
        .map { NoteListUiState(notes = it, isLoading = false) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), NoteListUiState())
}

data class NoteListUiState(val notes: List<Note> = emptyList(), val isLoading: Boolean = true)

// UI (02, 03)
@Composable
fun NoteListRoute(
    onNoteClick: (Long) -> Unit,
    viewModel: NoteListViewModel = hiltViewModel(),
) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()
    NoteListScreen(state = state, onNoteClick = onNoteClick)
}

@Composable
fun NoteListScreen(
    state: NoteListUiState,
    onNoteClick: (Long) -> Unit,
    modifier: Modifier = Modifier,
) {
    LazyColumn(modifier) {
        items(state.notes, key = { it.id }) { note ->
            ListItem(
                headlineContent = { Text(note.title) },
                modifier = Modifier.clickable { onNoteClick(note.id) },
            )
        }
    }
}
```
