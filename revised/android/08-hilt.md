# Dependency Injection with Hilt

Hilt is the recommended dependency injection (DI) library for Android. It is built on Dagger, so the dependency graph is checked and generated at compile time, and it adds standard components tied to Android lifecycles, so you write almost none of Dagger's setup code.
This guide covers setup, bindings and scopes, ViewModels with Compose, a full wiring example for the Notes app used throughout these guides, WorkManager, testing, multi-module projects and the errors you will hit.

## Table of Contents

1. [Why DI, and why Hilt](#1-why-di-and-why-hilt)
2. [Components, scopes and default bindings](#2-components-scopes-and-default-bindings)
3. [Setup](#3-setup)
4. [Entry points into Android classes](#4-entry-points-into-android-classes)
5. [Constructor and field injection](#5-constructor-and-field-injection)
6. [Modules: @Provides and @Binds](#6-modules-provides-and-binds)
7. [Scoping: when to, and when not to](#7-scoping-when-to-and-when-not-to)
8. [Qualifiers](#8-qualifiers)
9. [Dispatchers and an application CoroutineScope](#9-dispatchers-and-an-application-coroutinescope)
10. [Multibindings](#10-multibindings)
11. [Provider, Lazy and assisted injection](#11-provider-lazy-and-assisted-injection)
12. [ViewModels and Compose](#12-viewmodels-and-compose)
13. [@EntryPoint: injecting into classes Hilt does not manage](#13-entrypoint-injecting-into-classes-hilt-does-not-manage)
14. [Full wiring example](#14-full-wiring-example)
15. [WorkManager integration](#15-workmanager-integration)
16. [Testing](#16-testing)
17. [Multi-module projects](#17-multi-module-projects)
18. [Migrating from Dagger](#18-migrating-from-dagger)
19. [Troubleshooting](#19-troubleshooting)
20. [Common pitfalls](#20-common-pitfalls)
21. [Cheat sheet](#21-cheat-sheet)
22. [Official references](#22-official-references)

---

## 1. Why DI, and why Hilt

### The problem DI solves

A class that builds its own dependencies is hard-wired to them:

```kotlin
// Without DI: the repository decides how the API and DB are built.
class NotesRepository(context: Context) {
    private val api = Retrofit.Builder().baseUrl("https://api.example.com/").build()
        .create(NotesApi::class.java)
    private val dao = Room.databaseBuilder(context, NotesDatabase::class.java, "notes.db")
        .build().noteDao()          // a new database per repository: wrong and slow
}
```

You cannot swap the API for a fake in tests, two repositories open two databases, and configuration (base URL, logging) is scattered. With DI, a class *declares* what it needs and someone else supplies it:

```kotlin
class OfflineFirstNotesRepository(
    private val api: NotesApi,
    private val dao: NoteDao,
) : NotesRepository { /* ... */ }
```

Benefits: loose coupling, one place for configuration, shared instances where they should be shared, and trivial testing (pass fakes to the constructor).

### Who builds the graph?

| Approach | How | Good for | Downsides |
|---|---|---|---|
| Manual DI | An `AppContainer` class you write, holding `val api = ...`, `val repo = ...`; you pass it around | Tiny apps, learning, libraries | You maintain factories, lifecycles and ViewModel factories by hand; grows badly |
| Dagger | Annotations + generated code; you write `@Component` interfaces and `inject(...)` methods | Non-Android JVM code, very custom graphs | Lots of Android-specific boilerplate (components per Activity/Fragment, subcomponent wiring) |
| **Hilt** | Dagger + predefined Android components + Gradle plugin | **Almost every Android app** | Fixed component hierarchy (rarely a problem); compile-time cost of annotation processing |
| Koin / service locators | Runtime registry, no codegen | Kotlin Multiplatform, fast builds | Errors surface at runtime, not compile time |

Manual DI means writing an `AppContainer` that builds and holds these objects, exposing it from your `Application`, and hand-writing a `ViewModelProvider.Factory` per ViewModel. Hilt generates all of that.

### What Hilt adds over plain Dagger

- **Predefined components** for Application, Activity, Fragment, View, ViewModel and Service, created and destroyed at the right lifecycle callbacks for you.
- **`@AndroidEntryPoint`**: one annotation replaces `(application as App).component.inject(this)`.
- **`@HiltViewModel`**: no ViewModel factories; `SavedStateHandle` comes for free.
- **Default bindings**: `Application`, `@ApplicationContext Context`, `Activity`, `Fragment`, `SavedStateHandle`...
- **Testing APIs**: replace modules per test or globally, `@BindValue`, a generated test application.
- **Jetpack integrations**: WorkManager (`@HiltWorker`), Compose (`hiltViewModel()`), Navigation (graph-scoped ViewModels).

Everything is still Dagger: errors are compile-time, generated code is plain Java you can read, and `@Inject`, `@Module`, `@Provides`, `@Binds`, qualifiers and multibindings work the same.

---

## 2. Components, scopes and default bindings

A **component** is a container that knows how to create objects and holds the instances of its scoped bindings. Hilt generates one component class per Android lifecycle and creates/destroys instances of it for you. Child components see everything their parents can provide; parents never see their children's bindings.

```
                    SingletonComponent                    @Singleton
                            |
                 ActivityRetainedComponent                @ActivityRetainedScoped
                   /                   \
     ViewModelComponent           ActivityComponent       @ViewModelScoped / @ActivityScoped
                                   /           \
                     FragmentComponent       ViewComponent           @FragmentScoped / @ViewScoped
                            |
               ViewWithFragmentComponent                  @ViewScoped

     ServiceComponent (child of SingletonComponent)       @ServiceScoped
```

### Lifetimes and scopes

| Component | Scope annotation | Injects into | Created at | Destroyed at |
|---|---|---|---|---|
| `SingletonComponent` | `@Singleton` | `Application`, `BroadcastReceiver` | `Application#onCreate()` | process death |
| `ActivityRetainedComponent` | `@ActivityRetainedScoped` | (parent of ViewModel/Activity) | first `Activity#onCreate()` | last `Activity#onDestroy()` (survives rotation) |
| `ViewModelComponent` | `@ViewModelScoped` | `@HiltViewModel` classes | ViewModel created | ViewModel cleared |
| `ActivityComponent` | `@ActivityScoped` | `Activity` | `Activity#onCreate()` | `Activity#onDestroy()` (every rotation) |
| `FragmentComponent` | `@FragmentScoped` | `Fragment` | `Fragment#onAttach()` | `Fragment#onDestroy()` |
| `ViewComponent` | `@ViewScoped` | `View` | `View#super()` | view destroyed |
| `ViewWithFragmentComponent` | `@ViewScoped` | `View` annotated `@WithFragmentBindings` | `View#super()` | view destroyed |
| `ServiceComponent` | `@ServiceScoped` | `Service` | `Service#onCreate()` | `Service#onDestroy()` |

Notes:

- There is no `ApplicationComponent` any more: it was replaced by `SingletonComponent` (deprecated in Hilt 2.31, later removed). Delete it from any code you copy.
- There is no `WorkerComponent`. Workers get their dependencies from `SingletonComponent` (section 15).
- `ViewModelComponent` is a child of `ActivityRetainedComponent`, **not** of `ActivityComponent`: a ViewModel cannot receive an `Activity`, `Fragment` or anything `@ActivityScoped`. That is deliberate, it would leak the Activity across rotation.
- Fragments get their own component, but with a Compose single-activity app you rarely use `FragmentComponent`, `ViewComponent` or `ViewWithFragmentComponent`.

### Default bindings (no module needed)

| Component | Available without writing a module |
|---|---|
| `SingletonComponent` | `Application`, `@ApplicationContext Context` |
| `ActivityRetainedComponent` | `Application`, `ActivityRetainedLifecycle` |
| `ViewModelComponent` | `SavedStateHandle`, `ViewModelLifecycle` (+ parents) |
| `ActivityComponent` | `Activity`, `@ActivityContext Context` (+ parents) |
| `FragmentComponent` | `Fragment` (+ `Activity`, ...) |
| `ViewComponent` | `View` (+ `Activity`, ...) |
| `ViewWithFragmentComponent` | `View`, `Fragment` (+ `Activity`, ...) |
| `ServiceComponent` | `Service` (+ `Application`, ...) |

There is **no unqualified `Context` binding**. Always ask for `@ApplicationContext Context` or `@ActivityContext Context`. Do not write a module that provides them again: Hilt already does, and a second binding is a duplicate-binding error.

```kotlin
class ClipboardHelper @Inject constructor(
    @ApplicationContext private val context: Context,   // safe to keep in singletons
)

class PermissionPrompter @Inject constructor(
    private val activity: Activity,                       // only from ActivityComponent or below
)
```

### Which component should a binding live in?

| The object... | Install in | Typical examples |
|---|---|---|
| is used app-wide, or is expensive to create | `SingletonComponent` | `OkHttpClient`, `Retrofit`, Room database, DAOs, repositories, `DataStore`, `WorkManager` |
| must survive rotation and be shared by several ViewModels of one Activity | `ActivityRetainedComponent` | in-memory wizard/session state of one Activity |
| belongs to one ViewModel's dependency tree | `ViewModelComponent` | a use case holding state shared by two collaborators of the same ViewModel |
| needs the `Activity` | `ActivityComponent` | permission launchers, activity-result helpers, navigators in View-based apps |
| belongs to a `Service` | `ServiceComponent` | a player controller shared by the service's helpers |

Rule of thumb: install modules in `SingletonComponent` unless the binding *needs* something only a lower component has. Installing in a lower component does **not** make the object scoped (see section 7); it only controls visibility.

---

## 3. Setup

### Gradle

The version catalog in [Project setup](01-project-setup.md) already declares these aliases. Root `build.gradle.kts`:

```kotlin
plugins {
    // ...android / kotlin plugins, see 01-project-setup.md
    alias(libs.plugins.ksp) apply false
    alias(libs.plugins.hilt) apply false
}
```

`app/build.gradle.kts`:

```kotlin
plugins {
    // ...android application / kotlin / compose plugins
    alias(libs.plugins.ksp)
    alias(libs.plugins.hilt)
}

android {
    defaultConfig {
        // Only needed for instrumented Hilt tests (section 16)
        testInstrumentationRunner = "com.example.notes.HiltTestRunner"
    }
}

dependencies {
    implementation(libs.hilt.android)
    ksp(libs.hilt.compiler)

    // hiltViewModel() for Compose
    implementation(libs.androidx.hilt.lifecycle.viewmodel.compose)

    // WorkManager integration (optional): runtime + androidx.hilt's own processor
    implementation(libs.androidx.hilt.work)
    ksp(libs.androidx.hilt.compiler)

    // Tests
    testImplementation(libs.hilt.android.testing)          // Robolectric tests
    kspTest(libs.hilt.compiler)
    androidTestImplementation(libs.hilt.android.testing)   // instrumented tests
    kspAndroidTest(libs.hilt.compiler)
}
```

Two families of artifacts, two version refs:

| Group | What | Processor |
|---|---|---|
| `com.google.dagger:hilt-*` | Hilt itself (`@HiltAndroidApp`, `@AndroidEntryPoint`, `@HiltViewModel`, testing) | `hilt-android-compiler` |
| `androidx.hilt:hilt-*` | Jetpack integrations (`hiltViewModel()`, `@HiltWorker`) | `androidx.hilt:hilt-compiler`, only needed for `hilt-work` |

What the Hilt Gradle plugin does: it rewrites the bytecode so `@AndroidEntryPoint class MainActivity : ComponentActivity()` actually extends the generated `Hilt_MainActivity`, and it aggregates Hilt metadata across modules (`enableAggregatingTask`, on by default), which is what lets `implementation` dependencies in multi-module builds contribute modules (section 17).

> **Legacy you'll still see.** Older projects use kapt: `id("kotlin-kapt")`, `kapt("com.google.dagger:hilt-compiler:...")`, sometimes `kapt { correctErrorTypes = true }`, and a `buildscript { classpath("com.google.dagger:hilt-android-gradle-plugin:...") }` with `apply plugin: 'dagger.hilt.android.plugin'`. Replace all of it with the `ksp` and `hilt` plugin aliases above; KSP is significantly faster and kapt is in maintenance mode. Don't mix kapt and KSP for Hilt in the same module.
>
> Very old code also used `androidx.hilt:hilt-lifecycle-viewmodel` with `@ViewModelInject`: that was removed long ago, use `@HiltViewModel` + `@Inject constructor`.

### Application class and manifest

Every Hilt app needs exactly one `Application` annotated with `@HiltAndroidApp`. It triggers generation of all components and is the root of the graph.

```kotlin
@HiltAndroidApp
class NotesApplication : Application() {

    @Inject lateinit var appInitializers: Set<@JvmSuppressWildcards AppInitializer>  // section 10

    override fun onCreate() {
        super.onCreate()        // injection happens here: fields are set after this line
        appInitializers.forEach { it.init(this) }
    }
}
```

```xml
<application
    android:name=".NotesApplication"
    ... >
```

Forgetting `android:name` is the classic cause of `Hilt Activity must be attached to an @HiltAndroidApp Application` at runtime.

---

## 4. Entry points into Android classes

`@AndroidEntryPoint` lets Hilt inject fields into Android framework classes, which you cannot construct yourself. Supported types:

| Type | Requirement | Component |
|---|---|---|
| `Application` | use `@HiltAndroidApp` instead | `SingletonComponent` |
| `Activity` | must extend `ComponentActivity` (so `AppCompatActivity`, `FragmentActivity` are fine) | `ActivityComponent` |
| `Fragment` | must extend `androidx.fragment.app.Fragment`; host Activity must also be `@AndroidEntryPoint`; retained fragments not supported | `FragmentComponent` |
| `View` | host Activity (and Fragment, if `@WithFragmentBindings`) must be `@AndroidEntryPoint` | `ViewComponent` / `ViewWithFragmentComponent` |
| `Service` | any `Service`, including `LifecycleService` | `ServiceComponent` |
| `BroadcastReceiver` | manifest or runtime-registered | bindings from `SingletonComponent` |

`ViewModel` uses `@HiltViewModel`, `Worker` uses `@HiltWorker`. **Do not** put `@AndroidEntryPoint` on ordinary classes (repositories, managers, helpers): they use `@Inject constructor`. The annotation is only valid on the types above and the build fails otherwise.

The rule that trips people up: **if a Fragment is `@AndroidEntryPoint`, its Activity must be too** (and the same for Views). Hilt walks up to the parent component at runtime.

### Activity (Compose host)

```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity() {

    @Inject lateinit var analytics: Analytics   // available after super.onCreate()

    override fun onCreate(savedInstanceState: Bundle?) {
        enableEdgeToEdge()
        super.onCreate(savedInstanceState)      // Hilt injects fields here
        analytics.trackScreen("main")
        setContent {
            NotesTheme { NotesNavHost() }       // ViewModels come from hiltViewModel(), section 12
        }
    }
}
```

### Fragment (View system)

```kotlin
@AndroidEntryPoint                       // the host Activity must be @AndroidEntryPoint too
class ProfileFragment : Fragment(R.layout.fragment_profile) {
    @Inject lateinit var imageLoader: ImageLoader                   // injected in onAttach()
    private val viewModel: ProfileViewModel by viewModels()          // fragment-scoped, Hilt factory
    private val sharedVm: SettingsViewModel by activityViewModels()  // activity-scoped
}
```

### Service

```kotlin
@AndroidEntryPoint
class PlaybackService : LifecycleService() {

    @Inject lateinit var player: PlayerController         // may be @ServiceScoped
    @Inject lateinit var notifications: NotificationHelper

    override fun onCreate() {
        super.onCreate()                                   // injection happens here
        player.prepare()
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        super.onStartCommand(intent, flags, startId)
        // start foreground etc., see 11-services-background-work.md
        return START_NOT_STICKY
    }
}

@ServiceScoped
class PlayerController @Inject constructor(
    private val service: Service,                          // default binding of ServiceComponent
)
```

### BroadcastReceiver

```kotlin
@AndroidEntryPoint
class BootReceiver : BroadcastReceiver() {

    @Inject lateinit var syncScheduler: SyncScheduler     // must come from SingletonComponent

    override fun onReceive(context: Context, intent: Intent) {
        // Fields are injected when onReceive is invoked (the Hilt Gradle plugin's
        // generated parent class does it), so they are ready here.
        if (intent.action == Intent.ACTION_BOOT_COMPLETED) {
            syncScheduler.schedulePeriodicSync()
        }
    }
}
```

Receivers run on the main thread with a ~10 s budget: hand real work to WorkManager, or use `goAsync()` with your `@ApplicationScope` scope (section 9).

Custom Views work the same way: `@AndroidEntryPoint class AvatarView(...) : AppCompatImageView(...)` with `@Inject lateinit var` fields.

Injected fields **cannot be `private`** (Dagger writes them from generated code) and are `lateinit var`. Accessing them before the injection callback (`super.onCreate()`, `onAttach()`, ...) throws `UninitializedPropertyAccessException`.

---

## 5. Constructor and field injection

### Constructor injection (default choice)

Annotate the constructor with `@Inject` and Hilt can build the class, provided it can build every parameter:

```kotlin
class NoteFormatter @Inject constructor(
    private val clock: Clock,
    @ApplicationContext private val context: Context,
)
```

- Works for any class you own. No module needed.
- Dependencies are `private val`, immutable, and visible in the signature.
- Tests call the constructor directly with fakes, no Hilt involved.
- Only **one** constructor may carry `@Inject`.

What constructor injection **cannot** do, and therefore needs a module (section 6):

| Situation | Why | Fix |
|---|---|---|
| Interface type (`NotesRepository`) | Hilt doesn't know which implementation | `@Binds` |
| Third-party class (`OkHttpClient`, `Retrofit`) | You can't annotate its constructor | `@Provides` |
| Built with a builder (`Room.databaseBuilder`, `Retrofit.Builder`) | Not a constructor call | `@Provides` |
| Two bindings of the same type (two `Retrofit`s) | Ambiguous | Qualifiers (section 8) |

### Field injection

Only for classes whose constructor the framework calls (section 4). Everywhere else use constructor injection.

```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    @Inject lateinit var analytics: Analytics          // not private
    @Inject @ApplicationScope lateinit var appScope: CoroutineScope   // qualifier on the field
}
```

Method injection (`@Inject fun setX(x: X)`) also exists but you will rarely need it.

---

## 6. Modules: @Provides and @Binds

A module tells Hilt how to build types it cannot construct itself. Every Hilt module needs `@Module` **and** `@InstallIn(SomeComponent::class)`; the build fails without `@InstallIn` (unless you deliberately disable that check).

### @Provides: you write the creation code

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object StorageModule {

    @Provides
    @Singleton
    fun provideDataStore(@ApplicationContext context: Context): DataStore<Preferences> =
        PreferenceDataStoreFactory.create(
            produceFile = { context.preferencesDataStoreFile("settings") },
        )

    @Provides
    fun provideResources(@ApplicationContext context: Context): Resources = context.resources

    @Provides
    fun provideAssetManager(@ApplicationContext context: Context): AssetManager = context.assets
}
```

- Use an `object` so the functions are static (no module instance is created).
- Parameters of a `@Provides` function are themselves injected.
- The return type is what is bound. Return the interface type if callers should only see the interface.

### @Binds: map an interface to an implementation

```kotlin
interface NotesRepository { /* ... */ }

class OfflineFirstNotesRepository @Inject constructor(
    private val api: NotesApi,
    private val dao: NoteDao,
) : NotesRepository { /* ... */ }

@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {

    @Binds
    @Singleton
    abstract fun bindNotesRepository(impl: OfflineFirstNotesRepository): NotesRepository
}
```

- `@Binds` functions are `abstract`, take exactly one parameter (the implementation, which must itself be injectable) and return the bound type.
- They generate less code than `@Provides fun provide(impl: X): Y = impl`, because Dagger just aliases the binding.
- Modules containing `@Binds` must be `abstract class` (or `interface`).

### Mixing both in one module

An abstract module cannot have instance `@Provides` functions. Put them in a `companion object` (or, cleaner, in a separate `object` module):

```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class LoggingModule {

    @Binds
    abstract fun bindLogger(impl: TimberLogger): Logger

    companion object {
        @Provides
        fun provideClock(): Clock = Clock.systemDefaultZone()
    }
}
```

### Decision table

| You need to... | Use |
|---|---|
| Inject a class you own | `@Inject constructor`, no module |
| Inject an interface implemented by a class you own | `@Binds` in an abstract module |
| Inject a third-party class or a builder result | `@Provides` in an `object` module |
| Run logic to choose the implementation at runtime (flag, build type) | `@Provides` taking both candidates or `Provider`s |
| Provide a value (`String`, `Int`, `Boolean`) | `@Provides` + qualifier (section 8) |

Choosing an implementation at runtime:

```kotlin
@Provides
fun provideCrashReporter(
    real: Provider<FirebaseCrashReporter>,
    noop: Provider<NoopCrashReporter>,
): CrashReporter = if (BuildConfig.DEBUG) noop.get() else real.get()
```

### Wrapping a lambda: a corrected "string resolver"

You may want ViewModels to resolve string resources without holding a `Context`. Bind a small interface, not a raw function type:

```kotlin
interface StringResolver {
    fun get(@StringRes id: Int, vararg args: Any): String
}

class AndroidStringResolver @Inject constructor(
    @ApplicationContext private val context: Context,
) : StringResolver {
    override fun get(id: Int, vararg args: Any): String = context.getString(id, *args)
}

@Module
@InstallIn(SingletonComponent::class)
abstract class ResourcesModule {
    @Binds abstract fun bindStringResolver(impl: AndroidStringResolver): StringResolver
}
```

Caveat: the application context does not follow per-app language changes made after the string is resolved. For UI text, prefer exposing `@StringRes` ids in UI state and resolving them in Compose with `stringResource`.

---

## 7. Scoping: when to, and when not to

**Unscoped is the default**: every injection point gets a *new* instance. Annotating a binding with a scope makes its component hold **one instance** for the component's lifetime.

```kotlin
@Singleton                                    // one per app
class SessionManager @Inject constructor(...)

@ActivityRetainedScoped                       // one per Activity, survives rotation
class CheckoutSession @Inject constructor()

@ViewModelScoped                              // one per ViewModel instance
class FormValidator @Inject constructor()
```

Where the scope annotation goes:

| Binding style | Put the scope on |
|---|---|
| `@Inject constructor` | the class |
| `@Provides` | the function |
| `@Binds` | the `@Binds` function **or** the implementation class (scoping the class also scopes direct injections of the impl) |

The scope must match the component the binding ends up in. A `@Singleton` class requested from an `ActivityComponent` is fine (it lives in `SingletonComponent`, which the Activity can see). An `@ActivityScoped` binding in a module `@InstallIn(SingletonComponent::class)` fails to compile.

### When to scope

| Scope it if... | Example |
|---|---|
| It holds shared mutable state that all users must see | in-memory cache, session, `MutableStateFlow` used as an event bus |
| It is expensive to create | `OkHttpClient` (connection pool, threads), `Retrofit`, Room database |
| Its identity matters | `DataStore` (two instances on the same file crash), WorkManager config |

### When NOT to scope

- **Stateless, cheap objects** (mappers, use cases, formatters, DAOs which Room caches anyway). Scoping costs a double-checked lock on every access and keeps the object in memory for the whole component lifetime.
- **To "make it faster"**: unscoped object creation is cheap; premature `@Singleton` is a memory leak waiting to happen when the object captures something short-lived.
- **Anything holding an `Activity`, `View` or `Fragment` in `@Singleton`**: it outlives them. Use `@ApplicationContext`.

`@Reusable` (Dagger) is a middle ground: the instance *may* be cached but there's no guarantee of a single instance. Good for stateless objects that are somewhat costly; it never leaks to a wider lifetime than the component that uses it.

### Installing vs scoping

These are independent: `@InstallIn(ActivityComponent::class)` controls *visibility* (Activity and below can inject it, and it may depend on `Activity`), while `@ActivityScoped` on the provider controls *instance count* (one per Activity). An unscoped `@Provides` in an `ActivityComponent` module still returns a new instance per injection.

### Custom components

Hilt's hierarchy is fixed by design; the Dagger pattern of declaring your own `@Component`/`@UserScoped` component and calling `inject()` does not apply. If you really need a component with a custom lifetime (e.g. "logged-in user"), Hilt offers `@DefineComponent` + `@DefineComponent.Builder` and you manage the instance yourself. Most apps are better served by a `@Singleton` `UserSessionRepository` whose state is cleared on logout.

---

## 8. Qualifiers

When two bindings have the same type, distinguish them with a qualifier.

### @Named (quick, stringly typed)

```kotlin
@Provides @Named("auth")
fun provideAuthPrefs(@ApplicationContext c: Context): SharedPreferences =
    c.getSharedPreferences("auth_prefs", Context.MODE_PRIVATE)

class TokenStore @Inject constructor(
    @Named("auth") private val prefs: SharedPreferences,
)
```

Typos compile fine and fail later as a missing binding. Fine for prototypes; prefer custom qualifiers.

### Custom @Qualifier (recommended)

```kotlin
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class AuthPrefs
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class SettingsPrefs

@Module
@InstallIn(SingletonComponent::class)
object PreferencesModule {

    @Provides @Singleton @AuthPrefs
    fun provideAuthPrefs(@ApplicationContext c: Context): SharedPreferences =
        c.getSharedPreferences("auth_prefs", Context.MODE_PRIVATE)

    @Provides @Singleton @SettingsPrefs
    fun provideSettingsPrefs(@ApplicationContext c: Context): SharedPreferences =
        c.getSharedPreferences("settings_prefs", Context.MODE_PRIVATE)
}

// The qualifiers must be on the constructor parameters, otherwise Hilt looks for an
// unqualified SharedPreferences and fails.
@Singleton
class PreferencesRepositoryImpl @Inject constructor(
    @AuthPrefs private val authPrefs: SharedPreferences,
    @SettingsPrefs private val settingsPrefs: SharedPreferences,
) : PreferencesRepository {

    override fun authToken(): String? = authPrefs.getString("auth_token", null)
    override fun isDarkMode(): Boolean = settingsPrefs.getBoolean("dark_mode", false)
    // ...setters with prefs.edit { putX(...) }
}
```

(For new code prefer DataStore over SharedPreferences; the qualifier technique is identical. Tokens belong in encrypted storage.)

Qualifier usage cheat sheet:

| Where | Syntax |
|---|---|
| `@Provides` / `@Binds` function | `@Provides @AuthPrefs fun ...` |
| Constructor parameter | `@AuthPrefs private val prefs: SharedPreferences` |
| Field | `@Inject @AuthPrefs lateinit var prefs: SharedPreferences` |
| `@EntryPoint` method | `@AuthPrefs fun authPrefs(): SharedPreferences` |

### Two Retrofit instances

```kotlin
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class AuthApi

@Provides @Singleton @AuthApi
fun provideAuthRetrofit(client: OkHttpClient, json: Json): Retrofit = Retrofit.Builder()
    .baseUrl("https://auth.example.com/")
    .client(client)
    .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
    .build()

@Provides @Singleton
fun provideAuthService(@AuthApi retrofit: Retrofit): AuthService = retrofit.create()
// The main, unqualified Retrofit is provided in NetworkModule (section 14).
```

Expose the service interfaces (`AuthService`), not the qualified `Retrofit`s, to the rest of the app.

Built-in qualifiers you already have: `@ApplicationContext`, `@ActivityContext`.

---

## 9. Dispatchers and an application CoroutineScope

Hard-coding `Dispatchers.IO` makes code hard to test (tests want a `TestDispatcher`). Inject dispatchers through qualifiers instead:

```kotlin
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class IoDispatcher
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class DefaultDispatcher
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class MainDispatcher
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class ApplicationScope

@Module
@InstallIn(SingletonComponent::class)
object DispatchersModule {
    @Provides @IoDispatcher fun provideIo(): CoroutineDispatcher = Dispatchers.IO
    @Provides @DefaultDispatcher fun provideDefault(): CoroutineDispatcher = Dispatchers.Default
    @Provides @MainDispatcher fun provideMain(): CoroutineDispatcher = Dispatchers.Main
}

@Module
@InstallIn(SingletonComponent::class)
object CoroutineScopesModule {
    @Provides
    @Singleton                                   // must be a single scope for the whole app
    @ApplicationScope
    fun provideApplicationScope(
        @DefaultDispatcher dispatcher: CoroutineDispatcher,
    ): CoroutineScope = CoroutineScope(SupervisorJob() + dispatcher)
}
```

Using them:

```kotlin
class NoteExporter @Inject constructor(
    private val dao: NoteDao,
    @IoDispatcher private val io: CoroutineDispatcher,
    @ApplicationScope private val appScope: CoroutineScope,
) {
    suspend fun exportTo(file: File) = withContext(io) {          // blocking file I/O off main
        file.writeText(dao.observeNotes("").first().joinToString("\n") { it.title })
    }

    /** Work that must finish even if the screen that started it goes away. */
    fun exportInBackground(file: File) {
        appScope.launch { exportTo(file) }
    }
}
```

Why `SupervisorJob`: a failing child must not cancel the whole app scope. Why `@Singleton`: an unscoped provider would create a new scope per injection, defeating its purpose. Use `@ApplicationScope` for short fire-and-forget work that should outlive a ViewModel (e.g. "save on exit"); work that must survive process death belongs in WorkManager ([Services and background work](11-services-background-work.md)). See [Kotlin Flow](06-kotlin-flow.md) for using the app scope with `shareIn`/`stateIn`.

Note that Room `suspend`/`Flow` DAO functions and Retrofit `suspend` functions are already main-safe; you need `@IoDispatcher` for *your own* blocking work (files, `SharedPreferences.commit()`, legacy blocking SDKs) and `@DefaultDispatcher` for CPU-heavy work (parsing, sorting large lists).

---

## 10. Multibindings

Multibindings let several modules contribute elements to one `Set` or `Map`, without the consumer knowing the contributors. Typical uses: OkHttp interceptors, app startup initializers, plugin-style features.

### Set: @IntoSet and @ElementsIntoSet

```kotlin
interface AppInitializer { fun init(application: Application) }

class LoggingInitializer @Inject constructor() : AppInitializer {
    override fun init(application: Application) { if (BuildConfig.DEBUG) Timber.plant(Timber.DebugTree()) }
}

class StrictModeInitializer @Inject constructor() : AppInitializer { /* ... */ }

@Module
@InstallIn(SingletonComponent::class)
abstract class InitializersModule {
    @Binds @IntoSet abstract fun logging(impl: LoggingInitializer): AppInitializer
    @Binds @IntoSet abstract fun strictMode(impl: StrictModeInitializer): AppInitializer

    // Declares the set even if no module contributes, so injection never fails:
    @Multibinds abstract fun initializers(): Set<AppInitializer>
}
```

Consume with `@JvmSuppressWildcards`, because Kotlin's `Set<AppInitializer>` compiles to `Set<? extends AppInitializer>` in some positions and Dagger then looks for a different type:

```kotlin
@Inject lateinit var appInitializers: Set<@JvmSuppressWildcards AppInitializer>
```

OkHttp interceptors contributed by different modules:

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object InterceptorsModule {
    @Provides @IntoSet
    fun provideUserAgent(): Interceptor = Interceptor { chain ->
        chain.proceed(chain.request().newBuilder().header("User-Agent", "Notes/${BuildConfig.VERSION_NAME}").build())
    }

    @Provides @ElementsIntoSet            // contribute zero or more at once
    fun provideDebugInterceptors(): Set<Interceptor> =
        if (BuildConfig.DEBUG) setOf(HttpLoggingInterceptor().apply { level = HttpLoggingInterceptor.Level.BODY })
        else emptySet()
}

@Provides @Singleton
fun provideOkHttp(interceptors: Set<@JvmSuppressWildcards Interceptor>): OkHttpClient =
    OkHttpClient.Builder().apply { interceptors.forEach(::addInterceptor) }.build()
```

Sets have no defined order. If order matters (it often does for interceptors), use a map keyed by priority or an explicit list.

### Map: @IntoMap with a key

```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class ExportersModule {
    @Binds @IntoMap @StringKey("markdown")
    abstract fun markdown(impl: MarkdownExporter): NoteExporterStrategy

    @Binds @IntoMap @StringKey("pdf")
    abstract fun pdf(impl: PdfExporter): NoteExporterStrategy
}

class ExportUseCase @Inject constructor(
    // Provider values: only the chosen exporter is instantiated
    private val exporters: Map<String, @JvmSuppressWildcards Provider<NoteExporterStrategy>>,
) {
    operator fun invoke(format: String, note: Note): ByteArray =
        exporters[format]?.get()?.export(note) ?: error("Unknown format $format")
}
```

Built-in keys: `@StringKey`, `@IntKey`, `@LongKey`, `@ClassKey`; custom keys (e.g. an enum) are annotations marked `@MapKey`.

---

## 11. Provider, Lazy and assisted injection

### Provider<T> and Lazy<T>

You can inject a *handle* instead of an instance:

| Inject | Behavior | Use when |
|---|---|---|
| `T` | instance created when the owner is created | the default |
| `javax.inject.Provider<T>` | `get()` asks the component each time: new instance if unscoped, same if scoped | you need several instances, or to defer and choose at runtime |
| `dagger.Lazy<T>` | created on first `get()`, then cached **by that Lazy** | expensive object that may not be needed |

```kotlin
class SyncCoordinator @Inject constructor(
    private val heavyIndexer: dagger.Lazy<SearchIndexer>,       // NOT kotlin.Lazy
    private val requestFactory: Provider<UploadRequestBuilder>,
) {
    fun reindexIfNeeded(stale: Boolean) {
        if (stale) heavyIndexer.get().rebuild()                  // built only here
    }
    fun newUpload() = requestFactory.get()                       // fresh builder each call
}
```

Gotchas:

- `kotlin.Lazy` is not understood by Dagger; import `dagger.Lazy`.
- `Lazy<T>` of an unscoped binding: each injected `Lazy` caches its own instance, so two classes get two different objects.
- Both also break dependency cycles (`A -> B -> Provider<A>`), but a cycle usually signals a design problem.

### Assisted injection: runtime parameters + injected dependencies

When a class needs both graph dependencies and values only known at runtime (an id, a `Uri`), use assisted injection instead of `@Inject` + setters:

```kotlin
class AttachmentUploader @AssistedInject constructor(
    @Assisted private val noteId: String,
    @Assisted private val uri: Uri,
    private val api: NotesApi,                         // from the graph
    @IoDispatcher private val io: CoroutineDispatcher,
) {
    suspend fun upload() { /* ... */ }

    @AssistedFactory
    interface Factory {
        fun create(noteId: String, uri: Uri): AttachmentUploader
    }
}

class AttachmentsRepository @Inject constructor(
    private val uploaderFactory: AttachmentUploader.Factory,
) {
    suspend fun attach(noteId: String, uri: Uri) = uploaderFactory.create(noteId, uri).upload()
}
```

Rules:

- Inject the `@AssistedFactory`, never the assisted class itself (it has no binding).
- Two `@Assisted` parameters of the same type need identifiers: `@Assisted("from") from: String, @Assisted("to") to: String`, with the same ids in the factory method.
- Assisted-injected types cannot be scoped.
- For ViewModels, see the assisted `@HiltViewModel` in section 12; for Workers, section 15.

---

## 12. ViewModels and Compose

### @HiltViewModel

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)   // flatMapLatest
@HiltViewModel
class NoteListViewModel @Inject constructor(
    private val notesRepository: NotesRepository,
    private val savedStateHandle: SavedStateHandle,       // default binding, no module
) : ViewModel() {

    val query: StateFlow<String> = savedStateHandle.getStateFlow("query", "")

    val uiState: StateFlow<NoteListUiState> = query
        .flatMapLatest { notesRepository.observeNotes(it) }
        .map<List<Note>, NoteListUiState> { NoteListUiState.Success(it) }
        .catch { emit(NoteListUiState.Error(it.message ?: "Unknown error")) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), NoteListUiState.Loading)

    fun onQueryChange(value: String) { savedStateHandle["query"] = value }
}
```

- Exactly one `@Inject` (or `@AssistedInject`) constructor.
- Dependencies come from `ViewModelComponent` and its parents (`SingletonComponent`, `ActivityRetainedComponent`), never from `ActivityComponent`.
- `SavedStateHandle` carries navigation arguments and survives process death. See [ViewModel and UI state](05-viewmodel-ui-state.md) for state modeling.

### Getting it in Compose: hiltViewModel()

Preferred (current `androidx.hilt` releases), artifact `libs.androidx.hilt.lifecycle.viewmodel.compose`:

```kotlin
import androidx.hilt.lifecycle.viewmodel.compose.hiltViewModel

@Composable
fun NoteListRoute(
    onNoteClick: (String) -> Unit,
    viewModel: NoteListViewModel = hiltViewModel(),
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    val query by viewModel.query.collectAsStateWithLifecycle()
    NoteListScreen(                       // stateless, previewable (section 14 adds pull-to-refresh)
        uiState = uiState,
        query = query,
        onQueryChange = viewModel::onQueryChange,
        onNoteClick = onNoteClick,
    )
}
```

The function you'll see in older code and samples:

```kotlin
import androidx.hilt.navigation.compose.hiltViewModel   // artifact androidx.hilt:hilt-navigation-compose
```

It behaves the same; newer versions of `hilt-navigation-compose` deprecate it in favor of the `androidx.hilt.lifecycle.viewmodel.compose` one, which does not depend on Navigation. When migrating, change the import and the dependency.

What `hiltViewModel()` does: it finds the current `ViewModelStoreOwner` (`LocalViewModelStoreOwner`: the nav back stack entry inside a `NavHost`, otherwise the Activity), and creates the ViewModel with Hilt's factory. The owner must be backed by an `@AndroidEntryPoint` Activity.

| You want the ViewModel scoped to | Call |
|---|---|
| the current destination (default) | `hiltViewModel()` |
| a nested navigation graph (shared by its screens) | `hiltViewModel(parentEntry)` |
| the Activity (shared app-wide UI state) | `hiltViewModel(LocalActivity.current as ComponentActivity)` (rarely needed) |

Do not use plain `viewModel()` from `lifecycle-viewmodel-compose` for Hilt ViewModels in a `NavHost`: the back stack entry's default factory isn't Hilt's and creation fails with "Cannot create an instance of class ...". Only `hiltViewModel()` is safe everywhere.

Keep `hiltViewModel()` at the **route** level and pass state + lambdas down. Stateless screens stay previewable and testable without Hilt ([Compose state](03-compose-state.md)).

### Navigation arguments via SavedStateHandle

With type-safe navigation ([Navigation](07-navigation.md)), arguments of the route are in the `SavedStateHandle`:

```kotlin
@Serializable data class NoteDetail(val noteId: String)

@HiltViewModel
class NoteDetailViewModel @Inject constructor(
    savedStateHandle: SavedStateHandle,
    notesRepository: NotesRepository,
) : ViewModel() {
    private val route = savedStateHandle.toRoute<NoteDetail>()

    val note: StateFlow<Note?> = notesRepository.observeNote(route.noteId)
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), null)
}

// In the NavHost:
composable<NoteDetail> { NoteDetailRoute(onBack = navController::popBackStack) }
```

### Assisted ViewModels

When an argument doesn't come from navigation (e.g. a screen embedded in another, or an id from a non-nav source), inject it directly:

```kotlin
@HiltViewModel(assistedFactory = NoteEditorViewModel.Factory::class)
class NoteEditorViewModel @AssistedInject constructor(
    @Assisted private val noteId: String,
    private val notesRepository: NotesRepository,
) : ViewModel() {

    @AssistedFactory
    interface Factory {
        fun create(noteId: String): NoteEditorViewModel
    }
}

@Composable
fun NoteEditorPane(noteId: String) {
    val viewModel = hiltViewModel<NoteEditorViewModel, NoteEditorViewModel.Factory>(
        key = noteId,                                     // a different id gets a different VM
        creationCallback = { factory -> factory.create(noteId) },
    )
}
```

The `creationCallback` runs only when the ViewModel is first created; on recomposition or rotation you get the existing instance. Pass a `key` if the same owner may host ViewModels for different arguments.

From a Fragment or Activity:

```kotlin
private val viewModel by viewModels<NoteEditorViewModel>(
    extrasProducer = {
        defaultViewModelCreationExtras.withCreationCallback<NoteEditorViewModel.Factory> { factory ->
            factory.create(requireArguments().getString("noteId")!!)
        }
    },
)
```

Prefer `SavedStateHandle` for navigation arguments (it survives process death automatically); use assisted ViewModels when the value isn't in the back stack entry.

### ViewModel scoped to a navigation graph

A multi-step flow (checkout, onboarding) can share one ViewModel across its screens by scoping it to the nested graph's back stack entry:

```kotlin
@Serializable object CheckoutGraph
@Serializable object CheckoutAddress
@Serializable object CheckoutPayment

navigation<CheckoutGraph>(startDestination = CheckoutAddress) {
    composable<CheckoutAddress> { entry ->
        val parentEntry = remember(entry) { navController.getBackStackEntry<CheckoutGraph>() }
        val checkoutVm: CheckoutViewModel = hiltViewModel(parentEntry)
        AddressScreen(checkoutVm, onNext = { navController.navigate(CheckoutPayment) })
    }
    composable<CheckoutPayment> { entry ->
        val parentEntry = remember(entry) { navController.getBackStackEntry<CheckoutGraph>() }
        val checkoutVm: CheckoutViewModel = hiltViewModel(parentEntry)   // same instance
        PaymentScreen(checkoutVm)
    }
}
```

The ViewModel is cleared when `CheckoutGraph` is popped. Remember on `entry` so the lookup isn't repeated on every recomposition. (In Fragment-based navigation the equivalent is `by hiltNavGraphViewModels(R.id.checkout_graph)`.) If you use Navigation 3, ViewModels are scoped to entries through a ViewModel store decorator instead; see [Navigation](07-navigation.md).

### Never inject a ViewModel into another class

```kotlin
class Bad @Inject constructor(private val vm: NoteListViewModel)   // compile error, and wrong
```

ViewModels are not bindings in the graph: their lifetime is owned by a `ViewModelStoreOwner`, and constructing one directly would bypass that (no `onCleared()`, no survival across rotation). Share logic through a repository or use case instead; share *state* by scoping the ViewModel to a common owner (graph or Activity).

### Injecting into composables

There is no `@Inject` for composables. In order of preference:

1. Get dependencies through the ViewModel and expose state.
2. For UI-only infrastructure (image loader, analytics), `@Inject` it into the Activity and expose it with `CompositionLocalProvider(LocalAnalytics provides analytics) { ... }` inside `setContent`.
3. As a last resort, an `@EntryPoint` (next section).

---

## 13. @EntryPoint: injecting into classes Hilt does not manage

Some objects are created by code you don't control and Hilt doesn't support: `ContentProvider`, a third-party library callback, a class in a dynamic feature module, a composable. An **entry point** is an interface installed in a component from which you pull dependencies manually.

```kotlin
@EntryPoint
@InstallIn(SingletonComponent::class)
interface NotesProviderEntryPoint {
    fun notesRepository(): NotesRepository
    @IoDispatcher fun ioDispatcher(): CoroutineDispatcher       // qualifiers work here too
}
```

### ContentProvider

`ContentProvider.onCreate()` runs **before** `Application.onCreate()`, so Hilt can't inject it via `@AndroidEntryPoint`. Fetch lazily from the entry point:

```kotlin
class NotesSearchProvider : ContentProvider() {

    private val entryPoint by lazy {
        EntryPointAccessors.fromApplication(
            requireNotNull(context).applicationContext,
            NotesProviderEntryPoint::class.java,
        )
    }

    override fun onCreate(): Boolean = true          // don't touch the graph here

    override fun query(
        uri: Uri, projection: Array<String>?, selection: String?,
        selectionArgs: Array<String>?, sortOrder: String?,
    ): Cursor? {
        val repo = entryPoint.notesRepository()
        // ... build a MatrixCursor from repo results
        return null
    }
    // insert/update/delete/getType ...
}
```

### From a composable

```kotlin
@EntryPoint
@InstallIn(SingletonComponent::class)
interface ImageLoaderEntryPoint {
    fun imageLoader(): ImageLoader
}

@Composable
fun rememberInjectedImageLoader(): ImageLoader {
    val appContext = LocalContext.current.applicationContext
    return remember(appContext) {
        EntryPointAccessors.fromApplication(appContext, ImageLoaderEntryPoint::class.java).imageLoader()
    }
}
```

This works but hides a dependency inside UI code and makes previews need a Hilt app. Prefer the ViewModel or `CompositionLocal` approaches from section 12.

### Which accessor

| Entry point installed in | Accessor |
|---|---|
| `SingletonComponent` | `EntryPointAccessors.fromApplication(context, X::class.java)` (any `Context`; it takes the application) |
| `ActivityComponent` | `EntryPointAccessors.fromActivity(activity, X::class.java)` |
| `FragmentComponent` | `EntryPointAccessors.fromFragment(fragment, X::class.java)` |
| `ViewComponent` | `EntryPointAccessors.fromView(view, X::class.java)` |

Entry points are also the bridge for **dynamic feature modules**, which cannot use Hilt directly: the feature builds a plain Dagger component that depends on an entry point interface from the app.

---

## 14. Full wiring example

The Notes app end to end, in the package layout from [Project setup](01-project-setup.md). Entities, DAOs and migrations are covered in depth in [Room](09-room.md); the API, DTOs and error handling in [Networking with Retrofit](10-networking-retrofit.md). Here the focus is how Hilt connects them.

```
com.example.notes
├── NotesApplication.kt            @HiltAndroidApp
├── MainActivity.kt                @AndroidEntryPoint
├── core/common/                   Dispatchers qualifiers, @ApplicationScope (section 9)
├── core/data/local/               NoteEntity, NoteDao, NotesDatabase
├── core/data/remote/              NotesApi, NoteDto, AuthInterceptor
├── core/data/                     NotesRepository, OfflineFirstNotesRepository
├── core/di/                       NetworkModule, DatabaseModule, RepositoryModule,
│                                  DispatchersModule, CoroutineScopesModule
└── feature/notelist/              NoteListViewModel, NoteListRoute, NoteListScreen
```

### Data sources

Defined in [Room](09-room.md) and [Networking with Retrofit](10-networking-retrofit.md); what matters here is how they are built:

| Type | Kind | How Hilt gets it |
|---|---|---|
| `NotesApi` | Retrofit interface (`suspend fun getNotes(): List<NoteDto>`, `upsertNote`, `deleteNote`) | `@Provides` from `Retrofit.create()` |
| `AuthInterceptor` | `class AuthInterceptor @Inject constructor(tokenStore: TokenStore) : Interceptor`, adds the `Authorization` header | constructor injection |
| `NotesDatabase` | `@Database abstract class ... : RoomDatabase()` | `@Provides` from `Room.databaseBuilder` |
| `NoteDao` | `@Dao interface` (`observeNotes(query): Flow<List<NoteEntity>>`, `observeNote(id)`, `@Upsert`, `deleteById`) | `@Provides` from `database.noteDao()` |

### Modules

```kotlin
// core/di/NetworkModule.kt
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {

    @Provides
    @Singleton
    fun provideJson(): Json = Json {
        ignoreUnknownKeys = true          // tolerate new server fields
        explicitNulls = false
    }

    @Provides
    @Singleton
    fun provideOkHttpClient(authInterceptor: AuthInterceptor): OkHttpClient =
        OkHttpClient.Builder()
            .addInterceptor(authInterceptor)
            .apply {
                if (BuildConfig.LOG_HTTP) {
                    addInterceptor(HttpLoggingInterceptor().apply {
                        level = HttpLoggingInterceptor.Level.BODY
                    })
                }
            }
            .connectTimeout(30, TimeUnit.SECONDS)
            .readTimeout(30, TimeUnit.SECONDS)
            .build()

    @Provides
    @Singleton
    fun provideRetrofit(
        okHttpClient: dagger.Lazy<OkHttpClient>,     // see tip below
        json: Json,
    ): Retrofit = Retrofit.Builder()
        .baseUrl(BuildConfig.API_BASE_URL)
        .callFactory { request -> okHttpClient.get().newCall(request) }
        .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
        .build()

    @Provides
    @Singleton
    fun provideNotesApi(retrofit: Retrofit): NotesApi = retrofit.create()
}
```

Tip: building `OkHttpClient` is not free. Taking it as `dagger.Lazy` and using `callFactory` means it's created on the first request, not eagerly when the first screen's injection builds the repository graph on the main thread at startup. Plain `.client(okHttpClient)` is also fine.

No `CoroutineCallAdapterFactory`: Retrofit supports `suspend` functions natively. No Gson: kotlinx.serialization is the modern default (`retrofit2.converter.kotlinx.serialization.asConverterFactory`).

```kotlin
// core/di/DatabaseModule.kt
@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {

    @Provides
    @Singleton                                       // one database per process, always
    fun provideNotesDatabase(@ApplicationContext context: Context): NotesDatabase =
        Room.databaseBuilder(context, NotesDatabase::class.java, "notes.db")
            .addMigrations(MIGRATION_1_2)
            .build()

    @Provides                                        // unscoped: Room caches DAO instances itself
    fun provideNoteDao(database: NotesDatabase): NoteDao = database.noteDao()
}

val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE notes ADD COLUMN pinned INTEGER NOT NULL DEFAULT 0")
    }
}
```

Provide the database in exactly one module. Two modules both providing `NotesDatabase` is a `DuplicateBindings` error, and an unscoped database provider opens a new database per injection.

```kotlin
// core/di/RepositoryModule.kt
@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {

    @Binds
    @Singleton
    abstract fun bindNotesRepository(impl: OfflineFirstNotesRepository): NotesRepository

    @Binds
    abstract fun bindPreferencesRepository(impl: PreferencesRepositoryImpl): PreferencesRepository
}
```

Repositories don't belong in `DatabaseModule` or `NetworkModule`: keep modules focused on one concern so tests can replace them independently. `DispatchersModule` and `CoroutineScopesModule` are as in section 9.

### Repository

```kotlin
// core/data/NotesRepository.kt
interface NotesRepository {
    fun observeNotes(query: String = ""): Flow<List<Note>>
    fun observeNote(id: String): Flow<Note?>
    suspend fun refresh()
    suspend fun save(note: Note)
    suspend fun delete(id: String)
}

// core/data/OfflineFirstNotesRepository.kt
class OfflineFirstNotesRepository @Inject constructor(
    private val api: NotesApi,
    private val dao: NoteDao,
    @DefaultDispatcher private val default: CoroutineDispatcher,
    @ApplicationScope private val appScope: CoroutineScope,
) : NotesRepository {

    // The database is the single source of truth; the UI observes it.
    override fun observeNotes(query: String): Flow<List<Note>> =
        dao.observeNotes(query).map { entities -> entities.map(NoteEntity::asDomain) }

    override fun observeNote(id: String): Flow<Note?> =
        dao.observeNote(id).map { it?.asDomain() }

    // The network only refreshes the database.
    override suspend fun refresh() {
        val remote = api.getNotes()                                   // main-safe (Retrofit)
        val entities = withContext(default) { remote.map(NoteDto::asEntity) }  // CPU work
        dao.upsertAll(entities)                                       // main-safe (Room)
    }

    override suspend fun save(note: Note) {
        dao.upsert(note.asEntity())                                   // local first
        // Push to the server even if the caller's scope is cancelled (screen closed).
        // For guaranteed delivery across process death use WorkManager instead (section 15).
        appScope.launch {
            // Helper from 05-viewmodel-ui-state.md: like runCatching, but rethrows CancellationException
            runCatchingNonCancellation { api.upsertNote(note.id, note.asDto()) }
        }
    }

    override suspend fun delete(id: String) { /* same pattern as save */ }
}
```

### Optional use case

Only when logic is shared by several ViewModels. Use cases are stateless, so unscoped:

```kotlin
class GetPinnedFirstNotesUseCase @Inject constructor(private val notesRepository: NotesRepository) {
    operator fun invoke(query: String): Flow<List<Note>> =
        notesRepository.observeNotes(query).map { notes -> notes.sortedByDescending { it.pinned } }
}
```

### ViewModel

```kotlin
// feature/notelist/NoteListViewModel.kt
sealed interface NoteListUiState {
    data object Loading : NoteListUiState
    data class Success(val notes: List<Note>, val isRefreshing: Boolean = false) : NoteListUiState
    data class Error(val message: String) : NoteListUiState
}

@OptIn(ExperimentalCoroutinesApi::class)
@HiltViewModel
class NoteListViewModel @Inject constructor(
    private val getNotes: GetPinnedFirstNotesUseCase,
    private val notesRepository: NotesRepository,
    private val savedStateHandle: SavedStateHandle,
) : ViewModel() {

    val query: StateFlow<String> = savedStateHandle.getStateFlow(KEY_QUERY, "")
    private val isRefreshing = MutableStateFlow(false)

    val uiState: StateFlow<NoteListUiState> =
        combine(query.flatMapLatest { getNotes(it) }, isRefreshing) { notes, refreshing ->
            NoteListUiState.Success(notes, refreshing)
        }
            .catch<NoteListUiState> { emit(NoteListUiState.Error(it.message ?: "Unknown error")) }
            .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), NoteListUiState.Loading)

    init { refresh() }

    fun onQueryChange(value: String) { savedStateHandle[KEY_QUERY] = value }

    fun refresh() {
        viewModelScope.launch {
            isRefreshing.value = true
            try {
                notesRepository.refresh()
            } catch (e: IOException) {
                // offline: keep showing cached notes; surface a message as UI state if needed
            } finally {
                isRefreshing.value = false
            }
        }
    }

    private companion object { const val KEY_QUERY = "query" }
}
```

### Screen

```kotlin
// feature/notelist/NoteListScreen.kt
@Composable
fun NoteListRoute(
    onNoteClick: (String) -> Unit,
    viewModel: NoteListViewModel = hiltViewModel(),
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    val query by viewModel.query.collectAsStateWithLifecycle()
    NoteListScreen(
        uiState = uiState,
        query = query,
        onQueryChange = viewModel::onQueryChange,
        onRefresh = viewModel::refresh,
        onNoteClick = onNoteClick,
    )
}

@Composable
fun NoteListScreen(
    uiState: NoteListUiState,
    query: String,
    onQueryChange: (String) -> Unit,
    onRefresh: () -> Unit,
    onNoteClick: (String) -> Unit,
    modifier: Modifier = Modifier,
) {
    // Plain Compose: search field + PullToRefreshBox + LazyColumn of notes.
    // See 02-compose-fundamentals.md and 03-compose-state.md.
}
```

`NoteListScreen` knows nothing about Hilt: previews and UI tests pass plain values. Only `NoteListRoute` touches `hiltViewModel()`.

What Hilt resolved for `NoteListViewModel`, bottom-up:

```
NoteListViewModel
├── GetPinnedFirstNotesUseCase      @Inject constructor (unscoped)
│   └── NotesRepository             @Binds -> OfflineFirstNotesRepository (@Singleton)
│       ├── NotesApi                NetworkModule (@Singleton) <- Retrofit <- Lazy<OkHttpClient>, Json
│       │                                                         OkHttpClient <- AuthInterceptor <- TokenStore
│       ├── NoteDao                 DatabaseModule <- NotesDatabase (@Singleton) <- @ApplicationContext
│       ├── @DefaultDispatcher      DispatchersModule
│       └── @ApplicationScope       CoroutineScopesModule (@Singleton)
├── NotesRepository                 (same singleton instance)
└── SavedStateHandle                ViewModelComponent default binding
```

---

## 15. WorkManager integration

Workers are instantiated by WorkManager, possibly in a fresh process long after your UI is gone. `androidx.hilt:hilt-work` gives you a `WorkerFactory` that injects them. Full WorkManager usage (constraints, unique work, expedited work, testing) is in [Services and background work](11-services-background-work.md).

**1. Dependencies** (section 3): `implementation(libs.androidx.hilt.work)` and `ksp(libs.androidx.hilt.compiler)`. Without the androidx processor, `@HiltWorker` is silently ignored and you get `NoSuchMethodException` for the worker constructor at runtime.

**2. The worker**: `@HiltWorker` + `@AssistedInject`, with `Context` and `WorkerParameters` as `@Assisted`:

```kotlin
@HiltWorker
class SyncWorker @AssistedInject constructor(
    @Assisted appContext: Context,
    @Assisted params: WorkerParameters,
    private val notesRepository: NotesRepository,     // any SingletonComponent binding
) : CoroutineWorker(appContext, params) {

    override suspend fun doWork(): Result = try {
        notesRepository.refresh()
        Result.success()
    } catch (e: IOException) {
        if (runAttemptCount < 3) Result.retry() else Result.failure()
    }

    companion object { const val UNIQUE_NAME = "notes_sync" }
}
```

Dependencies come from `SingletonComponent`; there is no worker component, so don't write `@InstallIn(WorkerComponent::class)` modules.

**3. The Application provides the configuration**:

```kotlin
@HiltAndroidApp
class NotesApplication : Application(), Configuration.Provider {

    @Inject lateinit var workerFactory: HiltWorkerFactory

    override val workManagerConfiguration: Configuration
        get() = Configuration.Builder()
            .setWorkerFactory(workerFactory)
            .setMinimumLoggingLevel(if (BuildConfig.DEBUG) Log.DEBUG else Log.INFO)
            .build()
}
```

**4. Remove the default initializer** so WorkManager uses your configuration (on-demand initialization):

```xml
<!-- AndroidManifest.xml, inside <application>; needs xmlns:tools on <manifest> -->
<provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge">
    <meta-data
        android:name="androidx.work.WorkManagerInitializer"
        android:value="androidx.startup"
        tools:node="remove" />
</provider>
```

If you forget this step, WorkManager initializes itself with the default factory before your Application runs, and `@HiltWorker` classes fail with "Could not instantiate ...SyncWorker". (If you use no other App Startup initializers you may remove the whole provider with `tools:node="remove"` on `<provider>`.)

**5. Schedule from an injectable class**, not from an Activity:

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object WorkModule {
    @Provides
    fun provideWorkManager(@ApplicationContext context: Context): WorkManager =
        WorkManager.getInstance(context)
}

class SyncScheduler @Inject constructor(private val workManager: WorkManager) {

    private val networkConstraint = Constraints.Builder()
        .setRequiredNetworkType(NetworkType.CONNECTED)
        .build()

    fun schedulePeriodicSync() {
        val request = PeriodicWorkRequestBuilder<SyncWorker>(1, TimeUnit.HOURS)
            .setConstraints(networkConstraint)
            .build()
        workManager.enqueueUniquePeriodicWork(
            SyncWorker.UNIQUE_NAME,
            ExistingPeriodicWorkPolicy.KEEP,   // or UPDATE to apply a changed request; REPLACE is deprecated
            request,
        )
    }

    fun syncNow() {
        val request = OneTimeWorkRequestBuilder<SyncWorker>()
            .setConstraints(networkConstraint)
            .build()
        workManager.enqueueUniqueWork("notes_sync_now", ExistingWorkPolicy.REPLACE, request)
    }
}
```

Checking connectivity inside `doWork()` is unnecessary when the work has a `CONNECTED` constraint: WorkManager only runs it when the network is available.

---

## 16. Testing

### Which kind of test, which tool

| Test | Hilt involved? | Tools |
|---|---|---|
| ViewModel, repository, use case logic | **No**: call the constructor with fakes | JUnit, `kotlinx-coroutines-test`, Turbine |
| Stateless composable | **No**: pass state directly | `createComposeRule()` |
| Screen with real ViewModel, wiring, navigation | Yes | `@HiltAndroidTest`, `HiltAndroidRule`, `HiltTestActivity` |
| Activity/Fragment/Service with injected fields | Yes | `@HiltAndroidTest` (instrumented or Robolectric) |

Most tests should be in the first two rows. Constructor injection is what makes that possible.

### Unit tests without Hilt

```kotlin
class FakeNotesRepository : NotesRepository {
    private val notes = MutableStateFlow<List<Note>>(emptyList())
    var refreshError: Exception? = null

    fun emit(value: List<Note>) { notes.value = value }

    override fun observeNotes(query: String) = notes.map { list -> list.filter { query in it.title } }
    override fun observeNote(id: String) = notes.map { list -> list.find { it.id == id } }
    override suspend fun refresh() { refreshError?.let { throw it } }
    override suspend fun save(note: Note) = notes.update { it.filterNot { n -> n.id == note.id } + note }
    override suspend fun delete(id: String) = notes.update { it.filterNot { n -> n.id == id } }
}

class NoteListViewModelTest {

    @get:Rule val mainDispatcherRule = MainDispatcherRule()   // sets Dispatchers.Main, see 05-viewmodel-ui-state.md

    private val repository = FakeNotesRepository()
    private val viewModel = NoteListViewModel(
        getNotes = GetPinnedFirstNotesUseCase(repository),
        notesRepository = repository,
        savedStateHandle = SavedStateHandle(),
    )

    @Test
    fun `emits notes from repository`() = runTest {
        repository.emit(listOf(Note(id = "1", title = "Groceries")))

        viewModel.uiState.test {                                    // Turbine
            var state = awaitItem()
            if (state is NoteListUiState.Loading) state = awaitItem()   // initial value may be skipped
            val success = state as NoteListUiState.Success
            assertEquals("Groceries", success.notes.single().title)
        }
    }
}
```

Prefer fakes over mocks for your own interfaces: they are reusable, readable and test behavior rather than calls. Use a mocking library (MockK) for awkward third-party types. Never combine `@Inject` and `@Mock` on the same field: Hilt and the mocking library would both try to set it.

### Instrumented test setup

**1. A custom runner** that swaps your Application for the generated `HiltTestApplication`:

```kotlin
// app/src/androidTest/java/com/example/notes/HiltTestRunner.kt
class HiltTestRunner : AndroidJUnitRunner() {
    override fun newApplication(cl: ClassLoader?, className: String?, context: Context?): Application =
        super.newApplication(cl, HiltTestApplication::class.java.name, context)
}
```

```kotlin
// app/build.gradle.kts
android { defaultConfig { testInstrumentationRunner = "com.example.notes.HiltTestRunner" } }
dependencies {
    androidTestImplementation(libs.hilt.android.testing)
    kspAndroidTest(libs.hilt.compiler)
}
```

`HiltTestApplication` replaces `NotesApplication`, so your `onCreate()` code does not run in tests. If tests need it (e.g. the `Configuration.Provider` for WorkManager), annotate an interface with `@CustomTestApplication(BaseApplication::class)` and use the generated `<Name>_Application` in the runner; the base class must not itself be `@HiltAndroidApp`.

**2. The test class**:

```kotlin
@HiltAndroidTest
class NotesDatabaseWiringTest {

    @get:Rule val hiltRule = HiltAndroidRule(this)

    @Inject lateinit var repository: NotesRepository           // real graph, or replaced bindings

    @Before fun setUp() { hiltRule.inject() }                   // populates @Inject fields

    @Test fun savedNoteIsObservable() = runTest {
        repository.save(Note(id = "1", title = "Hello"))
        assertEquals("Hello", repository.observeNote("1").first()?.title)
    }
}
```

Each test gets a **new** component, so `@Singleton` objects don't leak between tests.

### Replacing bindings

| Tool | Scope of effect | Use when |
|---|---|---|
| `@TestInstallIn(components = [...], replaces = [ProdModule::class])` | every test in the source set (put shared ones in `:core:testing`) | the same fake for all tests: in-memory DB, test dispatchers, fake network |
| `@UninstallModules(ProdModule::class)` + a nested `@Module @InstallIn(...)` in the test | this test class only | one test class needs a special setup |
| `@BindValue` field | this test class only (requires uninstalling the module that binds the type) | you want to hold a reference to the fake and drive it from the test |

`@TestInstallIn` is cheaper: tests sharing the same set of modules share one generated component. Each distinct `@UninstallModules` combination generates a separate component and slows the build, so use it sparingly.

Global replacements:

```kotlin
// androidTest (or :core:testing): replaces DatabaseModule for all tests
@Module
@TestInstallIn(components = [SingletonComponent::class], replaces = [DatabaseModule::class])
object TestDatabaseModule {

    @Provides @Singleton
    fun provideInMemoryDb(@ApplicationContext context: Context): NotesDatabase =
        Room.inMemoryDatabaseBuilder(context, NotesDatabase::class.java)
            .allowMainThreadQueries()
            .build()

    @Provides fun provideNoteDao(db: NotesDatabase): NoteDao = db.noteDao()  // replace *everything* the module provided
}

@Module
@TestInstallIn(components = [SingletonComponent::class], replaces = [DispatchersModule::class])
object TestDispatchersModule {
    @Provides @Singleton fun provideTestDispatcher(): TestDispatcher = UnconfinedTestDispatcher()

    @Provides @IoDispatcher fun io(d: TestDispatcher): CoroutineDispatcher = d
    @Provides @DefaultDispatcher fun default(d: TestDispatcher): CoroutineDispatcher = d
    @Provides @MainDispatcher fun main(): CoroutineDispatcher = Dispatchers.Main
}
```

A replacement module must provide **everything** the replaced module provided that the graph uses, otherwise you get a `MissingBinding`. This is another reason to keep modules small.

Replacing the network: rather than pointing Retrofit at a `MockWebServer` from a module (the server must be started first and its URL is only known at runtime), it's usually simpler to replace the repository or the `NotesApi` with a fake. Test the Retrofit layer itself with `MockWebServer` in plain JVM tests ([Networking](10-networking-retrofit.md)).

Per-class replacement with `@BindValue`:

```kotlin
@UninstallModules(RepositoryModule::class)
@HiltAndroidTest
class SyncSchedulerTest {
    @get:Rule val hiltRule = HiltAndroidRule(this)

    private val fakeNotes = FakeNotesRepository()

    @BindValue @JvmField val notesRepository: NotesRepository = fakeNotes   // bound as NotesRepository
    @BindValue @JvmField val preferences: PreferencesRepository = FakePreferencesRepository()
    // RepositoryModule bound both types, so both must be re-bound here.
}
```

Variants: `@BindValueIntoSet`, `@BindElementsIntoSet`, `@BindValueIntoMap`. Also `@TestInstallIn`/`@UninstallModules` work only on modules annotated with `@InstallIn`, not on classes using `@Inject constructor`: to replace an injectable class, bind it through an interface + `@Binds` module in production.

### Compose UI tests with Hilt: HiltTestActivity

`hiltViewModel()` needs an `@AndroidEntryPoint` Activity. The usual choices don't work:

- `createComposeRule()` uses a plain `ComponentActivity` (from `ui-test-manifest`): not an entry point, so `hiltViewModel()` crashes.
- `createAndroidComposeRule<MainActivity>()` launches your real Activity, which calls `setContent` itself; calling `composeRule.setContent { }` afterwards fails, and you test the whole app instead of one screen.

Solution: an empty `@AndroidEntryPoint` Activity declared in the **debug** source set of the app (or of a shared `:core:testing`-style module). It must be in the app's manifest, not the androidTest one, because instrumented tests launch Activities that belong to the app under test; the debug source set keeps it out of release builds.

```kotlin
// app/src/debug/java/com/example/notes/HiltTestActivity.kt
@AndroidEntryPoint
class HiltTestActivity : ComponentActivity()
```

```xml
<!-- app/src/debug/AndroidManifest.xml -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application>
        <activity android:name=".HiltTestActivity" android:exported="false" />
    </application>
</manifest>
```

```kotlin
@UninstallModules(RepositoryModule::class)
@HiltAndroidTest
class NoteListRouteTest {

    @get:Rule(order = 0) val hiltRule = HiltAndroidRule(this)          // must run first
    @get:Rule(order = 1) val composeRule = createAndroidComposeRule<HiltTestActivity>()

    private val fakeNotes = FakeNotesRepository()
    @BindValue @JvmField val notesRepository: NotesRepository = fakeNotes
    @BindValue @JvmField val preferences: PreferencesRepository = FakePreferencesRepository()

    @Before fun setUp() { hiltRule.inject() }

    @Test
    fun showsNotesFromRepository() {
        fakeNotes.emit(listOf(Note(id = "1", title = "Groceries")))

        composeRule.setContent { NoteListRoute(onNoteClick = {}) }   // real hiltViewModel()

        composeRule.onNodeWithText("Groceries").assertIsDisplayed()
    }
}
```

Rule order matters: `HiltAndroidRule` must be applied before the Activity launches. To wait for asynchronous work, use `composeRule.waitUntil { ... }` or `waitForIdle()`; `advanceTimeBy` inside `runTest` does not drive the Compose clock or Android's main looper.

For Fragments the same idea applies: a `launchFragmentInHiltContainer` helper that launches `HiltTestActivity` and adds the fragment (the `ui-test-hilt` patterns in Google's architecture samples).

### Robolectric (JVM) Hilt tests

The same test class runs on the JVM with `@RunWith(RobolectricTestRunner::class)` and `@Config(application = HiltTestApplication::class)` (or `application=dagger.hilt.android.testing.HiltTestApplication` in `src/test/resources/robolectric.properties`). Dependencies: `testImplementation(libs.hilt.android.testing)` and `kspTest(libs.hilt.compiler)`.

---

## 17. Multi-module projects

Layout as in [Project setup](01-project-setup.md#10-multi-module-projects):

```
:app                 @HiltAndroidApp, MainActivity, NavHost; depends on everything
:feature:notelist    @HiltViewModel, screens                 -> :core:data, :core:designsystem
:core:data           NotesRepository + impl, RepositoryModule -> :core:database, :core:network
:core:database       NotesDatabase, DAOs, DatabaseModule
:core:network        NotesApi, NetworkModule
:core:common         Dispatchers qualifiers, DispatchersModule, @ApplicationScope
:core:testing        fakes, @TestInstallIn modules, HiltTestRunner, (debug) HiltTestActivity
```

How it works and what to watch:

- **Modules live next to what they provide.** `DatabaseModule` in `:core:database`, `RepositoryModule` in `:core:data`. A feature module typically has no Hilt module at all (just `@HiltViewModel`s).
- **Every Gradle module that uses Hilt annotations** applies the `ksp` and `hilt` plugins and depends on `hilt-android` + `ksp(hilt-compiler)`. Put this in a convention plugin (e.g. `notes.android.hilt`) instead of repeating it.
- **`@InstallIn` visibility**: a module is installed only if its Gradle module is in the `:app` module's dependency graph. The Hilt Gradle plugin's aggregating task (on by default) collects modules from transitive `implementation` dependencies too, so `:app` doesn't need `api` everywhere. If a binding is "missing" only in the app, check that `:app` actually (transitively) depends on the Gradle module holding the `@Module`.
- **Interfaces vs implementations**: expose `NotesRepository` publicly; the implementation and its `@Binds` module can be `internal` to `:core:data`. Features depend on the interface only, which also lets `:core:testing` provide a fake.
- **Test replacements across modules**: `@TestInstallIn` modules in `:core:testing` apply to every test source set that depends on `:core:testing`, which is the cleanest way to share test doubles.
- **Pure Kotlin modules** (`:core:model`) can use `@Inject constructor` with only `javax.inject` (or Dagger's runtime) on the classpath; they don't need the Android Hilt plugin. Classes there are still injectable from Android modules.
- **Dynamic feature modules** can't contribute to Hilt's components (the base app can't see them at compile time). Use plain Dagger in the feature with a component that depends on an `@EntryPoint` interface exposed by the app (section 13).

---

## 18. Migrating from Dagger

Hilt can be adopted incrementally: Hilt and existing Dagger components can coexist while you migrate.

| Dagger | Hilt |
|---|---|
| `@Component(modules = [...]) interface AppComponent` | delete; `@HiltAndroidApp` generates `SingletonComponent` |
| `DaggerAppComponent.builder().appModule(AppModule(this)).build()` in `Application` | delete; `@HiltAndroidApp` on the Application |
| `AppModule(application)` providing `Context` | delete; use `@ApplicationContext Context` / `Application` |
| `@Module class NetworkModule` (listed in component) | add `@InstallIn(SingletonComponent::class)` |
| `appComponent.inject(this)` in Activity/Fragment | delete; `@AndroidEntryPoint` |
| Activity/Fragment subcomponents, `@ContributesAndroidInjector` (dagger-android) | delete; `ActivityComponent` / `FragmentComponent` |
| `ViewModelProvider.Factory` + `@IntoMap @ViewModelKey` multibinding | delete; `@HiltViewModel` + `@Inject constructor` |
| Custom `@PerActivity` scope | `@ActivityScoped` (or `@ActivityRetainedScoped` if it should survive rotation) |
| Component `fun repo(): Repo` exposure for non-injectable classes | `@EntryPoint` interface |

The visible difference in an Activity: no more `(application as App).appComponent.inject(this)` before `super.onCreate()`; the class gets `@AndroidEntryPoint` and its `@Inject` fields are set inside `super.onCreate()`.

Migration order that works: add Hilt and `@HiltAndroidApp`, install existing modules with `@InstallIn(SingletonComponent::class)`, expose the old component's needs via `@EntryPoint` temporarily, then convert Activities/Fragments one by one (parents before children), then ViewModels, then delete the old components.

---

## 19. Troubleshooting

Dagger error messages are long but structured: the first line names the problem, then a "requested by" trace from the missing piece up to the entry point. Read the trace bottom-up to find who needs what.

| Error (abridged) | Cause | Fix |
|---|---|---|
| `[Dagger/MissingBinding] NotesRepository cannot be provided without an @Provides-annotated method` | Interface with no `@Binds`/`@Provides`; or the module isn't on `:app`'s classpath; or a qualifier mismatch | Add a `@Binds` module; check Gradle deps; check qualifiers on both sides |
| `MissingBinding ... Context cannot be provided` | Asked for unqualified `Context` | Use `@ApplicationContext` or `@ActivityContext` |
| `MissingBinding ... Activity` from a ViewModel or `@Singleton` | Activity bindings aren't visible in `ViewModelComponent`/`SingletonComponent` | Redesign: pass data, not the Activity; use `@ApplicationContext` |
| `MissingBinding ... Set<? extends Interceptor>` | Kotlin wildcard generics | `Set<@JvmSuppressWildcards Interceptor>` |
| `[Dagger/DuplicateBindings] NotesDatabase is bound multiple times` | Two modules provide the same type (often a copy-pasted `provideDatabase`, or re-providing `@ApplicationContext`), or a `@BindValue` without uninstalling the module | Keep one provider; use qualifiers if you really need two |
| `[Dagger/IncompatiblyScopedBindings] ... SingletonComponent scoped with @Singleton may not reference bindings with different scopes: @ActivityScoped ...` | A scoped binding installed in a component with a different scope | Make the scope match the `@InstallIn` component |
| `[Dagger/DependencyCycle]` | A needs B needs A | Break the cycle by redesign; as a stopgap inject `Provider<A>` / `Lazy<A>` |
| `Hilt Activity must be attached to an @HiltAndroidApp Application` | Missing `@HiltAndroidApp`, or `android:name` missing in the manifest; or tests not using `HiltTestApplication` | Fix the Application/manifest; set the custom test runner |
| `Hilt Fragments must be attached to an @AndroidEntryPoint Activity` | Parent of an entry point is not an entry point | Annotate the host Activity (and Fragment for Views) |
| `Expected @AndroidEntryPoint to have a value. Did you forget to apply the Gradle Plugin?` | Hilt Gradle plugin not applied in that module | `alias(libs.plugins.hilt)` |
| `Hilt_MainActivity` / `Hilt_NotesApplication` unresolved, "Hilt components not generated" | KSP not applied, processor added as `implementation` instead of `ksp`, kapt/KSP mixed, or an earlier compile error stopped processing | Apply KSP, use `ksp(libs.hilt.compiler)`, fix the *first* error in the build log, clean build |
| `@InstallIn ... is missing` / `@Module must have @InstallIn` | Hilt checks every module | Add `@InstallIn` |
| `Dagger does not support injection into private fields` | `@Inject private lateinit var` | Remove `private` |
| `Cannot create an instance of class NoteListViewModel` | ViewModel created with the non-Hilt factory: `viewModel()` in a `NavHost`, missing `@HiltViewModel`, or host not `@AndroidEntryPoint` | Use `hiltViewModel()`, add annotations |
| `@HiltViewModel annotated class should contain exactly one @Inject or @AssistedInject annotated constructor` | Zero or two annotated constructors, or `@AssistedInject` without `assistedFactory = ...` | Fix the constructor/annotation |
| `UninitializedPropertyAccessException: lateinit property x has not been initialized` | Field used before injection (e.g. in a property initializer or before `super.onCreate()`) | Use it after `super.onCreate()` / `onAttach()` |
| Worker: `Could not instantiate ...SyncWorker` / `NoSuchMethodException` | Default WorkManager initializer still active, or `androidx.hilt:hilt-compiler` missing | Section 15 steps 1 and 4 |

---

## 20. Common pitfalls

- **Unqualified `Context`.** There's no such binding. Use `@ApplicationContext` in anything that may outlive an Activity.
- **Re-providing built-in bindings** (`@ApplicationContext Context`, `Application`, `SavedStateHandle`): duplicate binding errors.
- **`@AndroidEntryPoint` on non-Android classes** (managers, helpers): only valid on Activity, Fragment, View, Service, BroadcastReceiver.
- **Forgetting the parent entry point**: an `@AndroidEntryPoint` Fragment inside a non-annotated Activity crashes at runtime.
- **Over-scoping**: `@Singleton` on everything retains memory forever and hides shared mutable state. Scope only for shared state, identity or cost.
- **Installing in a lower component and expecting a single instance**: `@InstallIn(ActivityComponent::class)` without `@ActivityScoped` still creates a new instance per injection.
- **Scoped object holding an Activity** (`@Singleton` with `Activity` dependency): leak. `@ActivityRetainedScoped` objects also must not hold the Activity.
- **Two providers for one database or OkHttp client**: duplicate bindings, or worse, two instances. One module per concern.
- **Providing repositories from `@Provides` with manual `Impl(a, b, c)` calls** when the impl has an `@Inject constructor`: use `@Binds`, so new constructor parameters don't require editing the module.
- **Qualifier on the provider but not the consumer** (or the reverse): missing binding.
- **`kotlin.Lazy` instead of `dagger.Lazy`**: missing binding.
- **Injecting a ViewModel** into another class, or creating it with `NoteListViewModel(...)` in UI code: use `hiltViewModel()`.
- **Calling `hiltViewModel()` deep in the UI tree**: keep it at the route level and pass state down, or previews and tests need Hilt.
- **Using the `MainActivity` in Compose UI tests**: use an `@AndroidEntryPoint` `HiltTestActivity` from the debug source set.
- **Wrong rule order in tests**: `HiltAndroidRule` must have `order = 0`.
- **Overusing `@UninstallModules`**: each combination costs a new generated component; prefer `@TestInstallIn`.
- **Reading injected fields in `ContentProvider.onCreate()`**: the Application isn't created yet; use a lazy `@EntryPoint`.
- **WorkManager default initializer left in the manifest**: Hilt workers can't be created.
- **Using kapt in new code**, or both kapt and KSP for Hilt in one module.

---

## 21. Cheat sheet

| Goal | Code |
|---|---|
| Enable Hilt | `@HiltAndroidApp class App : Application()` + `android:name=".App"` |
| Inject into Activity/Fragment/Service/Receiver/View | `@AndroidEntryPoint` + `@Inject lateinit var x: X` |
| Make a class injectable | `class X @Inject constructor(...)` |
| Bind interface | `@Binds abstract fun bind(impl: Impl): Api` in `abstract class` module |
| Provide third-party | `@Provides fun provide(...): T` in `object` module |
| Install module | `@Module @InstallIn(SingletonComponent::class)` |
| One instance per app / Activity-retained / ViewModel / Activity | `@Singleton` / `@ActivityRetainedScoped` / `@ViewModelScoped` / `@ActivityScoped` |
| Context | `@ApplicationContext context: Context`, `@ActivityContext` |
| Distinguish same type | `@Qualifier @Retention(BINARY) annotation class Io` |
| Dispatchers | `@IoDispatcher io: CoroutineDispatcher` |
| App-wide scope | `@ApplicationScope scope: CoroutineScope` (`@Singleton`, `SupervisorJob()`) |
| Set / map contribution | `@IntoSet`, `@ElementsIntoSet`, `@IntoMap @StringKey("k")`, `@Multibinds` |
| Consume set in Kotlin | `Set<@JvmSuppressWildcards T>` |
| Defer / many instances | `dagger.Lazy<T>` / `javax.inject.Provider<T>` |
| Runtime params | `@AssistedInject constructor(@Assisted id: String, ...)` + `@AssistedFactory interface Factory` |
| ViewModel | `@HiltViewModel class VM @Inject constructor(handle: SavedStateHandle, ...)` |
| ViewModel in Compose | `hiltViewModel()` from `androidx.hilt.lifecycle.viewmodel.compose` |
| Graph-scoped ViewModel | `hiltViewModel(navController.getBackStackEntry<Graph>())` inside `remember(entry)` |
| Assisted ViewModel | `@HiltViewModel(assistedFactory = F::class)` + `hiltViewModel<VM, F>(creationCallback = { it.create(id) })` |
| Non-Hilt class | `@EntryPoint @InstallIn(...) interface E` + `EntryPointAccessors.fromApplication(ctx, E::class.java)` |
| Worker | `@HiltWorker` + `@AssistedInject` + `HiltWorkerFactory` in `Configuration.Provider` + remove default initializer |
| Instrumented test | `@HiltAndroidTest`, `HiltAndroidRule(this)` (`order = 0`), `hiltRule.inject()`, runner using `HiltTestApplication` |
| Replace module | `@TestInstallIn(components = [...], replaces = [M::class])` (global) / `@UninstallModules(M::class)` (per class) |
| Swap a binding inline | `@BindValue @JvmField val repo: Repo = FakeRepo()` |
| Compose + Hilt test | `createAndroidComposeRule<HiltTestActivity>()` (debug-only `@AndroidEntryPoint` activity) |

---

## 22. Official references

- [Dependency injection in Android](https://developer.android.com/training/dependency-injection)
- [Manual dependency injection](https://developer.android.com/training/dependency-injection/manual)
- [Dependency injection with Hilt](https://developer.android.com/training/dependency-injection/hilt-android)
- [Use Hilt with other Jetpack libraries](https://developer.android.com/training/dependency-injection/hilt-jetpack) (ViewModel, Navigation, Compose, WorkManager)
- [Hilt testing guide](https://developer.android.com/training/dependency-injection/hilt-testing)
- [Hilt in multi-module apps](https://developer.android.com/training/dependency-injection/hilt-multi-module)
- [Hilt and Dagger annotations cheat sheet](https://developer.android.com/training/dependency-injection/hilt-cheatsheet)
- [Compose and other libraries: Hilt](https://developer.android.com/develop/ui/compose/libraries#hilt)
- [Custom WorkManager configuration and initialization](https://developer.android.com/develop/background-work/background-tasks/persistent/configuration/custom-configuration)
- [androidx.hilt release notes](https://developer.android.com/jetpack/androidx/releases/hilt)
- [Hilt documentation (dagger.dev)](https://dagger.dev/hilt/)
- [Hilt components](https://dagger.dev/hilt/components)
- [Entry points](https://dagger.dev/hilt/entry-points)
- [Hilt testing (dagger.dev)](https://dagger.dev/hilt/testing)
- [Assisted injection](https://dagger.dev/dev-guide/assisted-injection)
- [Multibindings](https://dagger.dev/dev-guide/multibindings)
- [Migrating to Hilt](https://dagger.dev/hilt/migration-guide)
