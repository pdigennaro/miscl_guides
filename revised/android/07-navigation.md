# Navigation in Compose

This guide covers multi-screen navigation with Navigation Compose using type-safe `@Serializable` routes: NavHost structure, arguments, nested graphs, bottom navigation, back stack operations, returning results, deep links, transitions, navigation triggered by ViewModels, and testing. It ends with a short introduction to Navigation 3, the newer library where you own the back stack.
Read it when you set up the navigation skeleton of a new app or add a flow (login, checkout, tabs). Prerequisites: [Compose fundamentals](02-compose-fundamentals.md) and [ViewModel and UI state](05-viewmodel-ui-state.md).

## Table of Contents

1. [Setup](#1-setup)
2. [Core concepts](#2-core-concepts)
3. [Type-safe routes and a first NavHost](#3-type-safe-routes-and-a-first-navhost)
4. [Passing arguments](#4-passing-arguments)
5. [Recommended project structure](#5-recommended-project-structure)
6. [Nested graphs and graph-scoped ViewModels](#6-nested-graphs-and-graph-scoped-viewmodels)
7. [Bottom navigation (top-level destinations)](#7-bottom-navigation-top-level-destinations)
8. [Back stack operations](#8-back-stack-operations)
9. [Returning a result to the previous screen](#9-returning-a-result-to-the-previous-screen)
10. [Deep links](#10-deep-links)
11. [Animated transitions](#11-animated-transitions)
12. [Navigating in response to ViewModel events](#12-navigating-in-response-to-viewmodel-events)
13. [Testing navigation](#13-testing-navigation)
14. [Navigation 3 (the newer alternative)](#14-navigation-3-the-newer-alternative)
15. [Common pitfalls](#15-common-pitfalls)
16. [Cheat sheet](#16-cheat-sheet)
17. [Official references](#17-official-references)

---

## 1. Setup

Type-safe navigation needs Navigation Compose 2.8+ and the Kotlin Serialization plugin (routes are `@Serializable` classes). With the version catalog from [project setup](01-project-setup.md):

```kotlin
// app/build.gradle.kts
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.kotlin.compose)
    alias(libs.plugins.kotlin.serialization)   // required for @Serializable routes
}

dependencies {
    implementation(libs.androidx.navigation.compose)
    implementation(libs.kotlinx.serialization.json)       // usually needed anyway (networking etc.)
    // With Hilt: hiltViewModel() for destinations, see 08-hilt.md for the artifact
    androidTestImplementation(libs.androidx.navigation.testing)
}
```

---

## 2. Core concepts

| Piece                     | Role                                                                                         |
| ------------------------- | -------------------------------------------------------------------------------------------- |
| **Route**                 | A `@Serializable` object or data class that identifies a destination (and carries its arguments) |
| **Destination**           | A screen registered in the graph with `composable<Route> { }` (or `dialog<Route>`)           |
| **NavGraph**              | The set of destinations (and nested graphs), built inside `NavHost { }`                       |
| **NavHost**               | The composable that displays the current destination of a graph                              |
| **NavController**         | Owns the back stack; `navigate(...)`, `popBackStack(...)`, `navigateUp()`                     |
| **NavBackStackEntry**     | One entry in the back stack: holds the destination, its arguments, its `Lifecycle`, `ViewModelStore` and `SavedStateHandle` |

Each `NavBackStackEntry` is a `LifecycleOwner`, `ViewModelStoreOwner` and `SavedStateRegistryOwner`. This is why a ViewModel obtained inside `composable<Route> { }` is **scoped to that destination**: it lives while the entry is on the back stack and is cleared when the entry is popped.

---

## 3. Type-safe routes and a first NavHost

### 3.1 Define routes

```kotlin
import kotlinx.serialization.Serializable

@Serializable
data object Home                                  // no arguments -> object

@Serializable
data class Profile(val username: String)          // arguments -> data class
```

Before 2.8 routes were strings like `"details/{username}"` with manual argument parsing; type-safe routes give you compile-time checking of names and types.

### 3.2 Build the NavHost

```kotlin
@Composable
fun AppNavHost(
    modifier: Modifier = Modifier,
    navController: NavHostController = rememberNavController(),
) {
    NavHost(
        navController = navController,
        startDestination = Home,
        modifier = modifier,
    ) {
        composable<Home> {
            HomeScreen(
                onOpenProfile = { username -> navController.navigate(Profile(username)) },
            )
        }
        composable<Profile> { backStackEntry ->
            val route: Profile = backStackEntry.toRoute()
            ProfileScreen(
                username = route.username,
                onBack = { navController.popBackStack() },
            )
        }
    }
}
```

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            AppTheme {
                AppNavHost()
            }
        }
    }
}
```

### 3.3 Screens know nothing about navigation

Screens receive **lambdas**, never the `NavController`. The NavHost is the only place that maps "user wants X" to `navController.navigate(...)`. Benefits: screens are previewable, testable in isolation, and reusable in another graph.

```kotlin
@Composable
fun HomeScreen(onOpenProfile: (String) -> Unit, modifier: Modifier = Modifier) {
    var input by rememberSaveable { mutableStateOf("") }

    Column(
        modifier = modifier
            .fillMaxSize()
            .safeDrawingPadding()
            .padding(24.dp),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally,
    ) {
        OutlinedTextField(
            value = input,
            onValueChange = { input = it },
            label = { Text("Enter a username") },
            singleLine = true,
        )
        Spacer(Modifier.height(16.dp))
        Button(onClick = { onOpenProfile(input.trim()) }, enabled = input.isNotBlank()) {
            Text("Open profile")
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun ProfileScreen(username: String, onBack: () -> Unit, modifier: Modifier = Modifier) {
    Scaffold(
        modifier = modifier,
        topBar = {
            TopAppBar(
                title = { Text(username) },
                navigationIcon = {
                    IconButton(onClick = onBack) {
                        Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "Back")
                    }
                },
            )
        },
    ) { innerPadding ->
        Box(Modifier.padding(innerPadding).fillMaxSize(), contentAlignment = Alignment.Center) {
            Text("Welcome, $username!", style = MaterialTheme.typography.headlineSmall)
        }
    }
}
```

### 3.4 Where to create the NavController

Create it once with `rememberNavController()` at the top of your UI (the app root or the NavHost's default parameter) and hoist it there. Do not create it inside a screen, and do not store it in a ViewModel (it references the Activity context and composition).

### 3.5 Current destination

```kotlin
val currentBackStackEntry by navController.currentBackStackEntryAsState()
val currentDestination = currentBackStackEntry?.destination

val isOnHome = currentDestination?.hasRoute<Home>() == true
```

`hasRoute<T>()` / `hasRoute(KClass)` replace comparing `destination.route` strings.

---

## 4. Passing arguments

### 4.1 Supported argument types

Route properties become navigation arguments automatically:

- primitives (`Int`, `Long`, `Float`, `Double`, `Boolean`), `String`, enums;
- nullable versions and **default values** (they become optional query parameters);
- arrays/lists of those basic types.

```kotlin
@Serializable
data class ProductDetail(val productId: Long)

@Serializable
data class Search(
    val query: String? = null,          // optional
    val category: Category = Category.All,
    val inStockOnly: Boolean = false,
)

@Serializable
enum class Category { All, Shoes, Bags }

navController.navigate(Search())                                   // all defaults
navController.navigate(Search(query = "boots", inStockOnly = true))
```

Custom classes require a `typeMap` with a custom `NavType`; in practice you rarely need it (see 4.3).

### 4.2 Reading arguments

**In the destination**, use `backStackEntry.toRoute<T>()`:

```kotlin
composable<ProductDetail> { backStackEntry ->
    val productId = backStackEntry.toRoute<ProductDetail>().productId
    ProductDetailRoute(onBack = navController::popBackStack)
}
```

**In the ViewModel** (preferred when the ViewModel loads data for that ID), use `SavedStateHandle.toRoute<T>()`. The `SavedStateHandle` of a destination-scoped ViewModel already contains the navigation arguments:

```kotlin
@HiltViewModel
class ProductDetailViewModel @Inject constructor(
    savedStateHandle: SavedStateHandle,
    private val productRepository: ProductRepository,
) : ViewModel() {

    private val productId: Long = savedStateHandle.toRoute<ProductDetail>().productId

    val uiState: StateFlow<ProductDetailUiState> =
        productRepository.observeProduct(productId)
            .map<Product, ProductDetailUiState> { ProductDetailUiState.Success(it) }
            .catch { emit(ProductDetailUiState.Error(it.message ?: "Unknown error")) }
            .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), ProductDetailUiState.Loading)
}

@Composable
fun ProductDetailRoute(
    onBack: () -> Unit,
    viewModel: ProductDetailViewModel = hiltViewModel(),
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    ProductDetailScreen(uiState = uiState, onBack = onBack)
}
```

This way the composable never has to forward the ID to the ViewModel, and the ID survives process death (it is in the saved state). Note: `SavedStateHandle.toRoute()` relies on Android `Bundle` APIs; in plain JVM unit tests use Robolectric, or construct the ViewModel with `SavedStateHandle(mapOf("productId" to 42L))`, since argument names match the property names.

### 4.3 Pass IDs, not objects

Navigation arguments are saved in the back stack state (a `Bundle`), which has size limits and survives process death. Pass the **minimum identifier** (`productId`, `userId`), then load the data from the single source of truth (repository, Room cache) in the destination's ViewModel.

| Do                                                     | Don't                                                       |
| ------------------------------------------------------ | ----------------------------------------------------------- |
| `navigate(ProductDetail(productId = product.id))`      | Serialize the whole `Product` into the route                |
| Load from repository by ID (cached in Room/memory)     | Share data through a global singleton set before navigating |
| Keep the repository the source of truth                | Pass `Parcelable` objects as arguments                       |

Passing full objects creates stale copies (the user edits the product, the previous screen still holds the old one), breaks with process death and large payloads, and makes deep links impossible (a URL cannot contain your object).

---

## 5. Recommended project structure

For anything beyond a couple of screens, give each feature its own route definitions and a `NavGraphBuilder` extension that registers its destinations. The app module wires them together.

```
app/src/main/java/com/example/shop/
  navigation/
    AppNavHost.kt              <- NavHost + top-level wiring
    TopLevelDestinations.kt    <- bottom bar items
  feature/catalog/
    navigation/CatalogNavigation.kt
    CatalogRoute.kt / CatalogScreen.kt / CatalogViewModel.kt
  feature/product/
    navigation/ProductNavigation.kt
    ...
```

```kotlin
// feature/product/navigation/ProductNavigation.kt
@Serializable
data class ProductDetail(val productId: Long)

fun NavController.navigateToProduct(productId: Long, navOptions: NavOptionsBuilder.() -> Unit = {}) =
    navigate(ProductDetail(productId), navOptions)

fun NavGraphBuilder.productDetailScreen(onBack: () -> Unit) {
    composable<ProductDetail> {
        ProductDetailRoute(onBack = onBack)
    }
}
```

```kotlin
// navigation/AppNavHost.kt
@Composable
fun AppNavHost(navController: NavHostController, modifier: Modifier = Modifier) {
    NavHost(navController = navController, startDestination = Catalog, modifier = modifier) {
        catalogScreen(onProductClick = navController::navigateToProduct)
        productDetailScreen(onBack = navController::popBackStack)
        cartScreen(onCheckout = navController::navigateToCheckout)
        checkoutGraph(navController)
    }
}
```

The route classes can be `internal` to the feature module except for the ones other features navigate to (or you expose only the `navigateToX` functions).

---

## 6. Nested graphs and graph-scoped ViewModels

### 6.1 Nested graphs

Group destinations that form a flow (authentication, onboarding, checkout) into a nested graph with its own start destination. Other code navigates to the **graph**, not to its first screen.

```kotlin
@Serializable data object AuthGraph
@Serializable data object Login
@Serializable data object Register
@Serializable data object ForgotPassword

fun NavGraphBuilder.authGraph(navController: NavController, onAuthenticated: () -> Unit) {
    navigation<AuthGraph>(startDestination = Login) {
        composable<Login> {
            LoginRoute(
                onLoginSuccess = onAuthenticated,
                onRegisterClick = { navController.navigate(Register) },
                onForgotPasswordClick = { navController.navigate(ForgotPassword) },
            )
        }
        composable<Register> {
            RegisterRoute(onRegistered = onAuthenticated, onBack = navController::popBackStack)
        }
        composable<ForgotPassword> {
            ForgotPasswordRoute(onBack = navController::popBackStack)
        }
    }
}
```

### 6.2 Sharing a ViewModel across a flow

A multi-step flow (cart -> shipping -> payment) often needs shared state. Scope a ViewModel to the **nested graph's back stack entry**: it lives as long as any screen of the flow is on the back stack and is cleared when the whole flow is popped.

```kotlin
@Serializable data object CheckoutGraph
@Serializable data object Shipping
@Serializable data object Payment

fun NavGraphBuilder.checkoutGraph(navController: NavController) {
    navigation<CheckoutGraph>(startDestination = Shipping) {
        composable<Shipping> { entry ->
            val checkoutViewModel = entry.sharedCheckoutViewModel(navController)
            ShippingRoute(viewModel = checkoutViewModel, onNext = { navController.navigate(Payment) })
        }
        composable<Payment> { entry ->
            val checkoutViewModel = entry.sharedCheckoutViewModel(navController)
            PaymentRoute(
                viewModel = checkoutViewModel,
                onPaid = {
                    navController.navigate(OrderConfirmation) {
                        popUpTo<CheckoutGraph> { inclusive = true }  // flow done: remove it
                    }
                },
            )
        }
    }
}

@Composable
private fun NavBackStackEntry.sharedCheckoutViewModel(navController: NavController): CheckoutViewModel {
    val graphEntry = remember(this) { navController.getBackStackEntry<CheckoutGraph>() }
    return hiltViewModel(graphEntry)   // or viewModel(graphEntry) without Hilt
}
```

| ViewModel scope         | How                                         | Lifetime                                 |
| ----------------------- | ------------------------------------------- | ---------------------------------------- |
| Destination (default)   | `hiltViewModel()` inside `composable<T>`    | While that entry is on the back stack    |
| Nested graph            | `hiltViewModel(navController.getBackStackEntry<Graph>())` | While any entry of the graph is on the stack |
| Activity                | `hiltViewModel(LocalActivity.current as ComponentActivity)` or pass from the activity | Whole activity (use sparingly) |

Avoid activity-scoped ViewModels as a way to "share data between screens": prefer a repository (the single source of truth) injected into each screen's ViewModel.

---

## 7. Bottom navigation (top-level destinations)

### 7.1 Define top-level destinations

```kotlin
@Serializable data object HomeGraph
@Serializable data object Home
@Serializable data object ProfileTab
@Serializable data object Settings

data class TopLevelDestination<T : Any>(
    val route: T,
    @StringRes val labelRes: Int,
    val selectedIcon: ImageVector,
    val unselectedIcon: ImageVector,
)

val TopLevelDestinations = listOf(
    TopLevelDestination(HomeGraph, R.string.tab_home, Icons.Filled.Home, Icons.Outlined.Home),
    TopLevelDestination(ProfileTab, R.string.tab_profile, Icons.Filled.Person, Icons.Outlined.Person),
    TopLevelDestination(Settings, R.string.tab_settings, Icons.Filled.Settings, Icons.Outlined.Settings),
)
```

### 7.2 Scaffold + NavigationBar + NavHost

```kotlin
@Composable
fun MainScaffold(navController: NavHostController = rememberNavController()) {
    val currentBackStackEntry by navController.currentBackStackEntryAsState()
    val currentDestination = currentBackStackEntry?.destination

    // Hide the bar on screens that are not top-level (e.g. details) if desired
    val showBottomBar = TopLevelDestinations.any { dest ->
        currentDestination?.hierarchy?.any { it.hasRoute(dest.route::class) } == true
    }

    Scaffold(
        bottomBar = {
            if (showBottomBar) {
                NavigationBar {
                    TopLevelDestinations.forEach { destination ->
                        // hierarchy: a tab stays selected while you are inside its nested graph
                        val selected = currentDestination?.hierarchy?.any {
                            it.hasRoute(destination.route::class)
                        } == true

                        NavigationBarItem(
                            selected = selected,
                            onClick = { navController.navigateToTopLevel(destination.route) },
                            icon = {
                                Icon(
                                    imageVector = if (selected) destination.selectedIcon else destination.unselectedIcon,
                                    contentDescription = null, // label already describes it
                                )
                            },
                            label = { Text(stringResource(destination.labelRes)) },
                        )
                    }
                }
            }
        },
    ) { innerPadding ->
        NavHost(
            navController = navController,
            startDestination = HomeGraph,
            modifier = Modifier.padding(innerPadding),
        ) {
            navigation<HomeGraph>(startDestination = Home) {
                composable<Home> {
                    HomeFeedRoute(onProductClick = { id -> navController.navigate(ProductDetail(id)) })
                }
                composable<ProductDetail> {
                    ProductDetailRoute(onBack = navController::popBackStack)
                }
            }
            composable<ProfileTab> { ProfileTabRoute() }
            composable<Settings> { SettingsRoute() }
        }
    }
}

fun NavController.navigateToTopLevel(route: Any) {
    navigate(route) {
        // Pop up to the start destination of the graph to avoid building up a large stack of tabs
        popUpTo(graph.findStartDestination().id) {
            saveState = true          // save the state (back stack + UI state) of the tab we leave
        }
        launchSingleTop = true        // re-selecting the current tab does not add a copy
        restoreState = true           // restore the saved state of the tab we go to
    }
}
```

What each option does:

| Option                         | Effect                                                                                       |
| ------------------------------ | -------------------------------------------------------------------------------------------- |
| `popUpTo(startDestination)`    | Back stack is always `[start, currentTab...]`: Back from any tab returns to the start tab, then exits |
| `saveState = true`             | The popped entries (the tab's inner stack, scroll positions, `rememberSaveable`, ViewModels) are saved instead of destroyed |
| `restoreState = true`          | If the target tab has saved state, it is restored (user returns to where they were, e.g. a detail screen inside the tab) |
| `launchSingleTop = true`       | Avoid duplicate entries when tapping the selected tab                                        |

Notes:

- Each tab whose inner stack must be preserved should be a **nested graph** (like `HomeGraph` above) so `saveState`/`restoreState` operate on the whole tab.
- Re-tapping the selected tab: many apps scroll to top or pop to the tab's root. Implement that explicitly (e.g. `navController.popBackStack(Home, inclusive = false)` when `selected` is true).
- For adaptive layouts (navigation bar on phones, rail on tablets, drawer on desktops), use `NavigationSuiteScaffold` from the Material 3 adaptive library with the same `navigateToTopLevel` logic.
- With nested Scaffolds (screen-level Scaffold inside this one), avoid double insets: see [Compose fundamentals, Scaffold](02-compose-fundamentals.md#62-scaffold).

---

## 8. Back stack operations

### 8.1 Basics

```kotlin
navController.navigate(ProductDetail(42))     // push
navController.popBackStack()                  // pop the top entry; returns false if nothing was popped
navController.navigateUp()                    // "Up" (toolbar arrow): like pop, but handles deep-link task semantics
```

- Use `navigateUp()` for the top app bar's Up arrow and `popBackStack()` for "close this screen" actions; in most in-app situations they behave the same.
- If `popBackStack()` returns `false`, the back stack is empty and you are showing a blank NavHost: call `activity.finish()` or avoid popping the last entry.

### 8.2 popUpTo and inclusive

```kotlin
// Go to Home and remove everything above the existing Home entry
navController.navigate(Home) {
    popUpTo<Home> { inclusive = false }   // keep the existing Home entry
    launchSingleTop = true
}

// Pop back to a specific destination already on the stack
navController.popBackStack<Catalog>(inclusive = false)

// After login: go to Home and remove the whole auth flow so Back does not return to Login
navController.navigate(HomeGraph) {
    popUpTo<AuthGraph> { inclusive = true }
}
```

`inclusive = true` also removes the destination named in `popUpTo`.

### 8.3 Clearing the stack on logout

```kotlin
fun NavController.navigateToLoginClearingStack() {
    navigate(AuthGraph) {
        popUpTo(graph.id) { inclusive = true }   // remove everything, including the root graph's entries
        launchSingleTop = true
    }
}
```

Usually the decision "logged in or not" belongs to app-level state (a session repository exposing a `StateFlow`), observed at the root; see [section 12](#12-navigating-in-response-to-viewmodel-events).

### 8.4 Choosing the start destination

Do not navigate to Login from Home's `LaunchedEffect` on every start (it flashes Home and pollutes the stack). Instead, decide the start destination from state at the root, and show a splash screen while it is unknown:

```kotlin
@Composable
fun AppRoot(sessionViewModel: SessionViewModel = hiltViewModel()) {
    val sessionState by sessionViewModel.sessionState.collectAsStateWithLifecycle()

    when (sessionState) {
        SessionState.Unknown -> Unit  // keep the system splash screen (installSplashScreen().setKeepOnScreenCondition)
        SessionState.LoggedOut -> MainNavHost(startDestination = AuthGraph)
        SessionState.LoggedIn -> MainNavHost(startDestination = HomeGraph)
    }
}
```

Changing `startDestination` of an existing `NavHost` after composition does not reset the stack, which is why the branch above creates the NavHost after the state is known. For logout while the app is running, use `navigateToLoginClearingStack()`.

### 8.5 Preventing double navigation

Fast double taps can call `navigate` twice before recomposition and push two copies. Guard with the entry's lifecycle:

```kotlin
fun NavBackStackEntry.isResumed() = lifecycle.currentState == Lifecycle.State.RESUMED

composable<Catalog> { entry ->
    CatalogRoute(
        onProductClick = { id ->
            if (entry.isResumed()) navController.navigate(ProductDetail(id))
        },
    )
}
```

During a transition the outgoing entry is no longer `RESUMED`, so the second tap is ignored. `launchSingleTop = true` helps only when the same destination would be on top.

### 8.6 System Back and BackHandler

Navigation Compose handles system Back automatically (it pops the stack). Use `BackHandler` only for screen-specific behaviour, such as closing a search mode or confirming exit with unsaved changes:

```kotlin
@Composable
fun EditNoteRoute(onBack: () -> Unit, viewModel: EditNoteViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    var showDiscardDialog by rememberSaveable { mutableStateOf(false) }

    // Enabled only when there is something to lose; otherwise the default Back (pop) applies
    BackHandler(enabled = uiState.hasUnsavedChanges) { showDiscardDialog = true }

    EditNoteScreen(uiState = uiState, onBack = {
        if (uiState.hasUnsavedChanges) showDiscardDialog = true else onBack()
    })

    if (showDiscardDialog) {
        AlertDialog(
            onDismissRequest = { showDiscardDialog = false },
            title = { Text("Discard changes?") },
            confirmButton = { TextButton(onClick = { showDiscardDialog = false; onBack() }) { Text("Discard") } },
            dismissButton = { TextButton(onClick = { showDiscardDialog = false }) { Text("Keep editing") } },
        )
    }
}
```

**Predictive back**: on Android 14+ users can preview the back destination while swiping. Navigation Compose supports it; keep the app opted in (`android:enableOnBackInvokedCallback="true"` in the manifest; it is the default for newer target SDKs). An always-enabled `BackHandler` defeats the preview, so enable it only when needed, as above. For custom in-screen predictive animations see `PredictiveBackHandler`.

---

## 9. Returning a result to the previous screen

Each back stack entry has a `SavedStateHandle`. The screen that produces a result writes into the **previous** entry's handle and pops; the receiver observes its **own** entry's handle.

```kotlin
const val SELECTED_ADDRESS_ID = "selected_address_id"

fun NavGraphBuilder.checkoutDestinations(navController: NavController) {
    composable<CheckoutSummary> { entry ->
        // Receive: observe our own SavedStateHandle
        val selectedAddressId by entry.savedStateHandle
            .getStateFlow<Long?>(SELECTED_ADDRESS_ID, null)
            .collectAsStateWithLifecycle()

        CheckoutSummaryRoute(
            selectedAddressId = selectedAddressId,
            onChangeAddress = { navController.navigate(AddressPicker) },
        )
    }

    composable<AddressPicker> {
        AddressPickerRoute(
            onAddressSelected = { addressId ->
                // Send: write into the previous entry, then go back
                navController.previousBackStackEntry
                    ?.savedStateHandle
                    ?.set(SELECTED_ADDRESS_ID, addressId)
                navController.popBackStack()
            },
        )
    }
}
```

Notes:

- Results must be `Bundle`-compatible types (primitives, String, Parcelable). Return IDs, not big objects.
- The value persists in the handle (and across process death). For a **one-time** result (e.g. "show a snackbar once"), consume and clear it: `entry.savedStateHandle.remove<Long>(KEY)` after handling, inside a `LaunchedEffect`.
- The receiving ViewModel can read the same value because a destination-scoped ViewModel's `SavedStateHandle` is the entry's handle: `savedStateHandle.getStateFlow<Long?>(SELECTED_ADDRESS_ID, null)`.
- When the "result" is really shared data (the selected address *is* the user's checkout state), store it in a repository or graph-scoped ViewModel instead.

---

## 10. Deep links

### 10.1 Declare deep links on destinations

```kotlin
private const val BASE_URI = "https://shop.example.com"

composable<ProductDetail>(
    deepLinks = listOf(
        // https://shop.example.com/product/42 -> ProductDetail(productId = 42)
        navDeepLink<ProductDetail>(basePath = "$BASE_URI/product"),
        // custom scheme also possible: shop://product/42
        navDeepLink<ProductDetail>(basePath = "shop://product"),
    ),
) {
    ProductDetailRoute(onBack = navController::navigateUp)
}
```

With type-safe deep links, required properties become path segments and optional ones (with defaults / nullable) become query parameters, using the property names (`.../search?query=boots&inStockOnly=true` for the `Search` route).

### 10.2 Manifest

```xml
<activity
    android:name=".MainActivity"
    android:exported="true"
    android:launchMode="singleTop">
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https" android:host="shop.example.com" android:pathPrefix="/product" />
    </intent-filter>
</activity>
```

- `android:autoVerify="true"` + a `/.well-known/assetlinks.json` on your domain make them **App Links** (open directly in your app without a chooser).
- The `NavHost` handles the launching intent automatically. With `launchMode="singleTop"`, new intents arrive in `onNewIntent`; call `navController.handleDeepLink(intent)` there (or rely on the activity's default handling if you use the standard launch mode).
- When opened from a deep link in a new task, the back stack is synthesized with the graph's start destinations, so Up/Back lead to sensible parents.

Test from the command line:

```bash
adb shell am start -W -a android.intent.action.VIEW -d "https://shop.example.com/product/42" com.example.shop
```

Always validate deep-link input in the ViewModel (the ID may not exist, the user may not be logged in).

---

## 11. Animated transitions

Transitions are built into Navigation Compose (no Accompanist). Set defaults on the `NavHost` and override per destination. The default is a fade.

```kotlin
NavHost(
    navController = navController,
    startDestination = Home,
    enterTransition = {
        slideIntoContainer(AnimatedContentTransitionScope.SlideDirection.Start, tween(300))
    },
    exitTransition = {
        slideOutOfContainer(AnimatedContentTransitionScope.SlideDirection.Start, tween(300))
    },
    popEnterTransition = {
        slideIntoContainer(AnimatedContentTransitionScope.SlideDirection.End, tween(300))
    },
    popExitTransition = {
        slideOutOfContainer(AnimatedContentTransitionScope.SlideDirection.End, tween(300))
    },
) {
    composable<Home> { HomeScreen(onOpenProfile = { navController.navigate(Profile(it)) }) }

    // Per-destination override: a modal-like screen sliding up from the bottom
    composable<Filters>(
        enterTransition = { slideIntoContainer(AnimatedContentTransitionScope.SlideDirection.Up) },
        popExitTransition = { slideOutOfContainer(AnimatedContentTransitionScope.SlideDirection.Down) },
    ) {
        FiltersRoute(onClose = navController::popBackStack)
    }
}
```

| Lambda                | Runs on                         | When                     |
| --------------------- | ------------------------------- | ------------------------ |
| `enterTransition`     | The destination being shown     | navigate forward         |
| `exitTransition`      | The destination being covered   | navigate forward         |
| `popEnterTransition`  | The destination being revealed  | pop / back               |
| `popExitTransition`   | The destination being removed   | pop / back               |

Inside the lambdas, `initialState` and `targetState` are the `NavBackStackEntry`s involved, so you can vary the animation by route (e.g. `targetState.destination.hasRoute<Settings>()`). Use `SlideDirection.Start/End` (not Left/Right) so animations mirror correctly in RTL. For tab switches, a simple `fadeIn()`/`fadeOut()` is usually more appropriate than slides.

Shared element transitions between destinations are possible with `SharedTransitionLayout` wrapping the `NavHost` and passing the `AnimatedVisibilityScope` from `composable { }` (this lambda receiver) to `Modifier.sharedElement(...)`; see the official shared elements guide.

---

## 12. Navigating in response to ViewModel events

Sometimes navigation must happen after async work: "after the order is saved, go to the confirmation screen". Rules:

- The ViewModel **never** holds a `NavController` (lifecycle and context leaks, untestable).
- The ViewModel exposes **state** (preferred) or a **one-off event**; the route composable observes it and calls the navigation lambda it received.

### 12.1 Preferred: model it as state

```kotlin
data class CheckoutUiState(
    val isPlacingOrder: Boolean = false,
    val placedOrderId: Long? = null,   // non-null -> navigate
    val error: String? = null,
)

@HiltViewModel
class CheckoutViewModel @Inject constructor(private val orders: OrderRepository) : ViewModel() {
    private val _uiState = MutableStateFlow(CheckoutUiState())
    val uiState: StateFlow<CheckoutUiState> = _uiState.asStateFlow()

    fun placeOrder() {
        if (_uiState.value.isPlacingOrder) return
        viewModelScope.launch {
            _uiState.update { it.copy(isPlacingOrder = true, error = null) }
            // Helper from 05-viewmodel-ui-state.md: like runCatching, but rethrows CancellationException
            runCatchingNonCancellation { orders.placeOrder() }
                .onSuccess { id -> _uiState.update { it.copy(isPlacingOrder = false, placedOrderId = id) } }
                .onFailure { e -> _uiState.update { it.copy(isPlacingOrder = false, error = e.message) } }
        }
    }

    fun onNavigatedToConfirmation() = _uiState.update { it.copy(placedOrderId = null) }
}

@Composable
fun CheckoutRoute(
    onOrderPlaced: (orderId: Long) -> Unit,
    viewModel: CheckoutViewModel = hiltViewModel(),
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    val currentOnOrderPlaced by rememberUpdatedState(onOrderPlaced)

    LaunchedEffect(uiState.placedOrderId) {
        uiState.placedOrderId?.let { orderId ->
            currentOnOrderPlaced(orderId)
            viewModel.onNavigatedToConfirmation()   // consume
        }
    }

    CheckoutScreen(uiState = uiState, onPlaceOrderClick = viewModel::placeOrder)
}

// In the graph
composable<Checkout> {
    CheckoutRoute(onOrderPlaced = { orderId ->
        navController.navigate(OrderConfirmation(orderId)) {
            popUpTo<Cart> { inclusive = true }    // user can't go back into a completed checkout
        }
    })
}
```

State survives configuration changes and is never lost while the UI is in the background: when the user returns, the effect runs and navigation happens.

### 12.2 Alternative: a Channel of events

Common in existing codebases; acceptable when collected with lifecycle awareness on the main immediate dispatcher:

```kotlin
sealed interface LoginEvent {
    data object NavigateHome : LoginEvent
}

// ViewModel
private val _events = Channel<LoginEvent>(Channel.BUFFERED)
val events: Flow<LoginEvent> = _events.receiveAsFlow()
// ... on success: _events.send(LoginEvent.NavigateHome)

// Route composable
val lifecycleOwner = LocalLifecycleOwner.current
LaunchedEffect(viewModel, lifecycleOwner) {
    lifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        withContext(Dispatchers.Main.immediate) {
            viewModel.events.collect { event ->
                when (event) {
                    LoginEvent.NavigateHome -> onLoginSuccess()
                }
            }
        }
    }
}
```

Avoid `SharedFlow(replay = 0)` for navigation events: events emitted while nobody collects (e.g. during a configuration change) are dropped. The trade-offs are discussed in [ViewModel and UI state](05-viewmodel-ui-state.md) and [side effects](04-compose-side-effects.md).

---

## 13. Testing navigation

### 13.1 Test screens without navigation

Because screens take lambdas, most UI tests do not need a NavController at all: assert that the lambda was called.

```kotlin
@get:Rule val composeTestRule = createComposeRule()

@Test
fun clickingOpenProfile_invokesCallbackWithUsername() {
    var openedUsername: String? = null
    composeTestRule.setContent {
        AppTheme { HomeScreen(onOpenProfile = { openedUsername = it }) }
    }

    composeTestRule.onNodeWithText("Enter a username").performTextInput("alex")
    composeTestRule.onNodeWithText("Open profile").performClick()

    assertEquals("alex", openedUsername)
}
```

### 13.2 Test the NavHost with TestNavHostController

Dependency: `libs.androidx.navigation.testing` (androidTest).

```kotlin
class AppNavHostTest {
    @get:Rule val composeTestRule = createComposeRule()
    private lateinit var navController: TestNavHostController

    @Before
    fun setUp() {
        composeTestRule.setContent {
            navController = TestNavHostController(LocalContext.current).apply {
                navigatorProvider.addNavigator(ComposeNavigator())
            }
            AppTheme { AppNavHost(navController = navController) }
        }
    }

    @Test
    fun startDestination_isHome() {
        assertTrue(navController.currentBackStackEntry?.destination?.hasRoute<Home>() == true)
    }

    @Test
    fun openProfile_navigatesWithArgument() {
        composeTestRule.onNodeWithText("Enter a username").performTextInput("alex")
        composeTestRule.onNodeWithText("Open profile").performClick()

        val entry = navController.currentBackStackEntry!!
        assertTrue(entry.destination.hasRoute<Profile>())
        assertEquals("alex", entry.toRoute<Profile>().username)
    }

    @Test
    fun navigatingDirectly_showsProfile() {
        composeTestRule.runOnUiThread { navController.navigate(Profile("sam")) }
        composeTestRule.onNodeWithText("Welcome, sam!").assertIsDisplayed()
    }
}
```

If destinations use Hilt ViewModels, run these as Hilt instrumented tests (`@HiltAndroidTest`, `HiltAndroidRule`, an `@AndroidEntryPoint` test activity with `createAndroidComposeRule`); see [Hilt](08-hilt.md).

---

## 14. Navigation 3 (the newer alternative)

**Navigation 3** (`androidx.navigation3`) is a newer, Compose-first navigation library, built separately from Navigation Compose (Navigation 2). Its central idea: **you own the back stack**. The back stack is a plain observable list of keys in your state; navigating means adding or removing elements, and the library just renders what the list says.

### 14.1 Mental model

| Navigation Compose (Nav 2)                         | Navigation 3                                                  |
| -------------------------------------------------- | ------------------------------------------------------------- |
| `NavController` owns an opaque back stack          | You own a `SnapshotStateList` of keys                         |
| `navController.navigate(Route)`                    | `backStack.add(Route)`                                        |
| `popBackStack()` / `popUpTo`                       | `backStack.removeLastOrNull()` / any list operation           |
| `NavHost` + graph DSL (`composable<T>`)            | `NavDisplay` + `entryProvider { entry<T> { } }`               |
| One destination shown at a time                    | "Scenes" can show several entries (list-detail, dialogs, panes) |

### 14.2 Minimal example

Artifacts (add them to your version catalog, see [project setup](01-project-setup.md)): `androidx.navigation3:navigation3-runtime` and `androidx.navigation3:navigation3-ui`, plus `androidx.lifecycle:lifecycle-viewmodel-navigation3` for ViewModel scoping per entry.

```kotlin
@Serializable data object Home : NavKey
@Serializable data class ProductDetail(val productId: Long) : NavKey

@Composable
fun AppNavDisplay() {
    // Saveable back stack: survives configuration change and process death (keys must be @Serializable NavKey)
    val backStack = rememberNavBackStack(Home)

    NavDisplay(
        backStack = backStack,
        onBack = { backStack.removeLastOrNull() },
        entryDecorators = listOf(
            rememberSaveableStateHolderNavEntryDecorator(), // rememberSaveable per entry
            rememberViewModelStoreNavEntryDecorator(),      // ViewModels scoped to each entry
        ),
        entryProvider = entryProvider {
            entry<Home> {
                HomeFeedRoute(onProductClick = { id -> backStack.add(ProductDetail(id)) })
            }
            entry<ProductDetail> { key ->
                // The key carries the arguments; pass the ID to the ViewModel (e.g. assisted injection or a parameter)
                ProductDetailRoute(productId = key.productId, onBack = { backStack.removeLastOrNull() })
            }
        },
    )
}
```

Because the back stack is just a list, things that needed special APIs in Nav 2 become ordinary code: clearing on logout is `backStack.clear(); backStack.add(Login)`, multiple back stacks for tabs are several lists you switch between, and the key object itself carries the arguments (no `toRoute()`).

### 14.3 When to choose which

| Situation                                                     | Recommendation                                     |
| ------------------------------------------------------------- | -------------------------------------------------- |
| Existing app on Navigation Compose                            | Stay on Nav 2; it is mature and maintained          |
| New Compose-only app, simple-to-medium navigation             | Either works; Nav 2 has more docs, samples and Q&A  |
| Adaptive layouts (list-detail, multi-pane) are central        | Nav 3's scenes are designed for this; evaluate it  |
| You want full control/testability of the back stack as state  | Nav 3                                              |

Navigation 3 is younger and its APIs (especially entry decorator names and scene strategies) have changed between releases. Check the current official docs and the version in your catalog before adopting it, and expect fewer community answers than for Nav 2.

---

## 15. Common pitfalls

- **Passing the `NavController` into screens or ViewModels.** Pass lambdas to screens; expose state/events from ViewModels.
- **Passing whole objects as arguments.** Pass IDs; load from the repository.
- **Forgetting the serialization plugin**: `@Serializable` routes fail to compile or crash at runtime ("serializer not found").
- **Bottom navigation without `saveState`/`restoreState`/`launchSingleTop`**: tabs lose their state, Back cycles through every tab tapped, duplicate entries pile up.
- **Selecting tabs by comparing route strings**: breaks with nested graphs and arguments. Use `destination.hierarchy.any { it.hasRoute(...) }`.
- **Calling `navigate` in the composable body** (not in a callback or effect): it runs on every recomposition and loops.
- **Login -> Home without `popUpTo<AuthGraph> { inclusive = true }`**: Back returns to the login screen.
- **Navigating to login from a `LaunchedEffect` on Home at startup** instead of choosing the start destination from state.
- **Double navigation on fast taps**: guard with `lifecycle.currentState == RESUMED`.
- **Always-enabled `BackHandler`**: breaks predictive back and default popping.
- **Results via `previousBackStackEntry.savedStateHandle` never cleared**: the one-time action repeats after configuration change.
- **Creating `rememberNavController()` in several places**: each creates a separate back stack.
- **Nested Scaffold insets applied twice** around the NavHost.
- **`popBackStack()` on the last entry**: blank screen.

---

## 16. Cheat sheet

```kotlin
// Routes
@Serializable data object Home
@Serializable data class Detail(val id: Long)
@Serializable data class Search(val query: String? = null)   // optional arg
@Serializable data object AuthGraph                           // nested graph

// Host
val navController = rememberNavController()
NavHost(navController, startDestination = Home) {
    composable<Home> { HomeScreen(onOpen = { navController.navigate(Detail(it)) }) }
    composable<Detail> { entry -> DetailScreen(entry.toRoute<Detail>().id) }
    navigation<AuthGraph>(startDestination = Login) { composable<Login> { } }
    dialog<ConfirmDelete> { ConfirmDeleteDialog() }
}

// Args in ViewModel
val id = savedStateHandle.toRoute<Detail>().id

// Back stack
navController.popBackStack()
navController.popBackStack<Home>(inclusive = false)
navController.navigate(HomeGraph) { popUpTo<AuthGraph> { inclusive = true } }
navController.navigate(AuthGraph) { popUpTo(navController.graph.id) { inclusive = true } } // logout

// Bottom nav
navController.navigate(tab) {
    popUpTo(navController.graph.findStartDestination().id) { saveState = true }
    launchSingleTop = true; restoreState = true
}
val selected = currentDestination?.hierarchy?.any { it.hasRoute(tab::class) } == true

// Current destination
val entry by navController.currentBackStackEntryAsState()
entry?.destination?.hasRoute<Home>()

// Result
navController.previousBackStackEntry?.savedStateHandle?.set("key", value); navController.popBackStack()
entry.savedStateHandle.getStateFlow<Long?>("key", null).collectAsStateWithLifecycle()

// Graph-scoped ViewModel
val parent = remember(entry) { navController.getBackStackEntry<CheckoutGraph>() }
val vm: CheckoutViewModel = hiltViewModel(parent)

// Deep link
composable<Detail>(deepLinks = listOf(navDeepLink<Detail>(basePath = "https://example.com/detail"))) { }

// Transitions
NavHost(..., enterTransition = { slideIntoContainer(SlideDirection.Start) }, popExitTransition = { slideOutOfContainer(SlideDirection.End) })

// Navigation 3
val backStack = rememberNavBackStack(Home)
NavDisplay(backStack, onBack = { backStack.removeLastOrNull() }, entryProvider = entryProvider { entry<Home> { } })
```

> **Legacy you will still see**
> - String routes: `composable("details/{username}")`, `navArgument("username") { type = NavType.StringType }`, `backStackEntry.arguments?.getString("username")`, sealed `Screen(val route: String)` classes with `createRoute(...)` helpers. Same concepts, no type safety; migrate to `@Serializable` routes.
> - Comparing `destination?.route == screen.route` for tab selection.
> - Accompanist `AnimatedNavHost` / `accompanist-navigation-animation` / `accompanist-navigation-material` (bottom sheet destinations): transitions are built into `NavHost` since Navigation 2.7.
> - Material 2 `BottomNavigation` / `BottomNavigationItem`: use Material 3 `NavigationBar` / `NavigationBarItem`.
> - Fragment-based Navigation with XML graphs and Safe Args (still valid in View-based apps).
> - `popUpTo(navController.graph.startDestinationId)`: works, but `graph.findStartDestination().id` is correct when the start destination is a nested graph.
> - `hiltViewModel()` imported from `androidx.hilt.navigation.compose` (check [Hilt](08-hilt.md) for the current artifact).

---

## 17. Official references

- Navigation with Compose: https://developer.android.com/develop/ui/compose/navigation
- Type safety in Navigation: https://developer.android.com/guide/navigation/design/type-safety
- Navigation principles: https://developer.android.com/guide/navigation/principles
- Nested graphs: https://developer.android.com/guide/navigation/design/nested-graphs
- Navigation bar (Compose): https://developer.android.com/develop/ui/compose/components/navigation-bar
- Multiple back stacks: https://developer.android.com/guide/navigation/backstack/multi-back-stacks
- Back stack and popUpTo: https://developer.android.com/guide/navigation/backstack
- Returning a result: https://developer.android.com/guide/navigation/use-graph/programmatic#returning_a_result
- Deep links: https://developer.android.com/guide/navigation/design/deep-link
- Android App Links: https://developer.android.com/training/app-links
- Animations between destinations: https://developer.android.com/guide/navigation/use-graph/animate-transitions
- Predictive back: https://developer.android.com/guide/navigation/custom-back/predictive-back-gesture
- Testing navigation: https://developer.android.com/guide/navigation/testing
- UI events guidance: https://developer.android.com/topic/architecture/ui-layer/events
- Navigation 3: https://developer.android.com/guide/navigation/navigation-3
