# Jetpack Compose Fundamentals

This guide covers how Compose works and the everyday building blocks of a Compose UI: the mental model, composable conventions, layouts, modifiers, Scaffold and edge-to-edge, Material 3 components, text input and forms, lazy lists, theming, images, animations, accessibility and performance basics.
Read it when you start a new Compose project or need a refresher on "how do I build this screen correctly". State management is covered in [Compose state](03-compose-state.md), effects in [side effects](04-compose-side-effects.md), screen architecture in [ViewModel and UI state](05-viewmodel-ui-state.md), and navigation in [navigation](07-navigation.md).

## Table of Contents

1. [Mental model: composition and recomposition](#1-mental-model-composition-and-recomposition)
2. [Identity, keys, skipping and stability](#2-identity-keys-skipping-and-stability)
3. [Composable conventions and previews](#3-composable-conventions-and-previews)
4. [Layouts](#4-layouts)
5. [Modifiers](#5-modifiers)
6. [Scaffold, insets and edge-to-edge](#6-scaffold-insets-and-edge-to-edge)
7. [Material 3 components](#7-material-3-components)
8. [Text input and form validation](#8-text-input-and-form-validation)
9. [Lists and lazy layouts](#9-lists-and-lazy-layouts)
10. [Theming with Material 3](#10-theming-with-material-3)
11. [Images](#11-images)
12. [Animations](#12-animations)
13. [Accessibility basics](#13-accessibility-basics)
14. [Performance basics](#14-performance-basics)
15. [Common pitfalls](#15-common-pitfalls)
16. [Cheat sheet](#16-cheat-sheet)
17. [Official references](#17-official-references)

---

## 1. Mental model: composition and recomposition

### 1.1 Declarative UI

| Views/XML (legacy)                       | Jetpack Compose                                    |
| ---------------------------------------- | -------------------------------------------------- |
| Layout in XML, logic in Kotlin           | UI written in Kotlin functions                     |
| Imperative: `textView.text = ...`        | Declarative: UI = f(state)                         |
| `findViewById` / View Binding            | Call composables directly                          |
| You mutate widgets to keep them in sync  | You change state; Compose re-runs affected UI code |

A composable function describes what the UI should look like *for the current state*. You never "update a widget": you change state, and Compose calls your functions again with the new values.

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()          // see section 6
        setContent {
            AppTheme {              // see section 10
                Greeting(name = "Compose")
            }
        }
    }
}

@Composable
fun Greeting(name: String, modifier: Modifier = Modifier) {
    Text(text = "Hello, $name!", modifier = modifier)
}
```

### 1.2 Composition, recomposition and the composable lifecycle

- A **Composition** is the tree of composables that describes your UI. It is produced by running your composable functions.
- **Initial composition**: the first time Compose runs your composables, it records which composables were called and where.
- **Recomposition**: when state that a composable *read* changes, Compose schedules that composable to run again and updates the Composition with the result. Recomposition is the *only* way to change a Composition.

Every composable instance in the tree has a simple lifecycle:

```
enter the Composition  ->  recompose 0..N times  ->  leave the Composition
```

This lifecycle is what `remember`, `LaunchedEffect`, `DisposableEffect` and friends are tied to: remembered values live as long as the instance stays in the Composition; effects start when it enters and are cancelled/disposed when it leaves. See [side effects](04-compose-side-effects.md).

### 1.3 Rules that follow from this model

Compose is free to run your composables in ways that differ from normal function calls, so:

- **Composables must be side-effect free.** Do not write to a database, log analytics, increment a non-state counter or start network calls directly in the function body. Use effect APIs or event callbacks.
- **Recomposition can run often** (every animation frame, in the worst case). Keep bodies cheap; move expensive work to a ViewModel or `remember`.
- **Recomposition skips as much as possible.** Only composables whose inputs changed run again; siblings and parents may not.
- **Recomposition is optimistic and can be cancelled.** If state changes again mid-recomposition, Compose may throw away the in-progress result.
- **Do not depend on execution order** between sibling composables.

### 1.4 The three phases

Each frame goes through three phases:

| Phase       | What happens                                    | State read here invalidates |
| ----------- | ----------------------------------------------- | --------------------------- |
| Composition | Runs composables, builds/updates the UI tree    | composition + layout + draw |
| Layout      | Measures and places each node                   | layout + draw               |
| Drawing     | Renders pixels into a Canvas                    | draw only                   |

Compose tracks *where* each state is read. Reading a state in the draw phase (for example inside `Modifier.drawBehind { }`) only triggers a redraw, not a recomposition. This is the basis of the "defer reads" optimisation in [section 14](#14-performance-basics).

### 1.5 State, in one paragraph

A composable recomposes when a `State<T>` it read changes. Local UI state is created with `remember { mutableStateOf(...) }` (or `rememberSaveable` to survive configuration change and process death), and screen state usually comes from a ViewModel `StateFlow` collected with `collectAsStateWithLifecycle()`. Hoisting, `derivedStateOf`, saveable state and state holders are covered in [Compose state](03-compose-state.md).

```kotlin
@Composable
fun ClickCounter(modifier: Modifier = Modifier) {
    var count by rememberSaveable { mutableIntStateOf(0) }
    Button(onClick = { count++ }, modifier = modifier) {
        Text("Clicked $count times")
    }
}
```

---

## 2. Identity, keys, skipping and stability

### 2.1 Call-site identity

Compose identifies each composable instance by its **call site** (where in the source it is called) plus, for repeated calls from the same site, its **execution order**.

```kotlin
@Composable
fun MoviesScreen(movies: List<Movie>) {
    Column {
        for (movie in movies) {
            // Each MovieOverview is identified by call site + index in the loop
            MovieOverview(movie)
        }
    }
}
```

- Adding a movie **at the end**: existing instances keep their positions, so Compose reuses them; only the new one is composed.
- Inserting **at the top or middle**, removing or reordering: every instance after the change now receives a different `movie`, so they all recompose, and any `remember`ed state or running effect stays attached to the *position*, not the movie. If `MovieOverview` loads an image in a `LaunchedEffect(movie)`, those effects are cancelled and restarted.

### 2.2 `key`: tying identity to your data

Wrap repeated content in `key(...)` so identity follows the data, not the position. The key only needs to be unique among siblings at that call site.

```kotlin
@Composable
fun MoviesScreenWithKey(movies: List<Movie>) {
    Column {
        for (movie in movies) {
            key(movie.id) {
                MovieOverview(movie)
            }
        }
    }
}
```

Lazy layouts have a built-in `key` parameter, which you should almost always set (see [section 9](#9-lists-and-lazy-layouts)):

```kotlin
LazyColumn {
    items(movies, key = { movie -> movie.id }) { movie ->
        MovieOverview(movie)
    }
}
```

### 2.3 Skipping

During recomposition, Compose can skip a composable entirely if its parameters have not changed since the last call. A composable is **not** skippable if:

- it returns a non-`Unit` value;
- it is annotated `@NonRestartableComposable` or `@NonSkippableComposable`;
- (only without strong skipping) a parameter has an unstable type.

### 2.4 Stability

A type is **stable** if Compose can trust that:

1. `equals` for the same two instances always returns the same result;
2. if a public property changes, Composition is notified (it is backed by snapshot state);
3. all public property types are stable too.

Inferred as stable without annotations:

- primitives (`Int`, `Long`, `Float`, `Boolean`, `Char`, ...) and `String`;
- function types (lambdas);
- enum classes;
- `data class`/classes whose properties are all `val` of stable types;
- Compose's `MutableState` (mutable, but notifies Composition on change).

Inferred as **unstable**:

- classes with any `var` property not backed by snapshot state;
- `List`, `Set`, `Map` (they are interfaces; the implementation might be mutable);
- interfaces and abstract types in general;
- classes from modules not compiled with the Compose compiler (for example a plain Kotlin `:domain` module), unless configured otherwise.

You can promise stability with annotations:

| Annotation   | Promise                                                                                       | Typical use                       |
| ------------ | --------------------------------------------------------------------------------------------- | --------------------------------- |
| `@Immutable` | No public property ever changes after construction                                            | UI models with read-only data     |
| `@Stable`    | Properties may change, but every change is observable by Compose (snapshot state), `equals` consistent | State holders, interfaces         |

```kotlin
@Immutable
data class ProductUi(
    val id: String,
    val name: String,
    val tags: List<String>,   // List is "unstable" by inference; @Immutable promises it is never mutated
)

// An interface is unstable by default; @Stable applies to all implementations
@Stable
interface LoadState<out T> {
    val data: T?
    val error: Throwable?
    val hasError: Boolean get() = error != null
}
```

These annotations are promises, not checks. If you annotate a class `@Immutable` and then mutate it, the UI will show stale data.

### 2.5 Strong skipping mode (default)

Since Kotlin 2.0.20 strong skipping is **on by default** in the Compose Compiler Gradle plugin. It changes the rules:

- **All restartable composables are skippable**, even with unstable parameters.
- Parameters are compared with `equals` if their type is stable, and with **instance identity (`===`)** if unstable.
- **Lambdas are remembered automatically** (using their captured values as keys), so passing `onClick = { viewModel.onClick(id) }` no longer defeats skipping.

Practical consequence: stability still matters, but in a narrower way. An unstable parameter only breaks skipping if the parent creates a **new instance** on each recomposition:

```kotlin
@Composable
fun ProductsSection(products: List<ProductUi>, query: String) {
    // A new List instance is created on every recomposition -> ProductList never skips
    val filtered = products.filter { it.name.contains(query, ignoreCase = true) }
    ProductList(filtered)

    // Better: recompute only when inputs change (same instance otherwise)
    val filteredRemembered = remember(products, query) {
        products.filter { it.name.contains(query, ignoreCase = true) }
    }
    ProductList(filteredRemembered)
}
```

Even better, do such derivation in the ViewModel and expose a ready-to-render UI state ([ViewModel and UI state](05-viewmodel-ui-state.md)).

Tools when you really need stable types:

- `@Immutable` / `@Stable` on your UI models;
- `kotlinx.collections.immutable` (`ImmutableList`, `persistentListOf()`, `toImmutableList()`), which the compiler treats as stable;
- a **stability configuration file** to mark external types as stable (for example classes from your `:domain` module or `java.time.LocalDate`):

```kotlin
// app/build.gradle.kts
composeCompiler {
    stabilityConfigurationFiles.add(
        rootProject.layout.projectDirectory.file("compose_stability.conf")
    )
    // Optional: generate reports to see which composables/classes are unstable
    reportsDestination = layout.buildDirectory.dir("compose_compiler")
    metricsDestination = layout.buildDirectory.dir("compose_compiler")
}
```

```text
// compose_stability.conf
java.time.LocalDate
java.time.Instant
com.example.shop.domain.model.*
```

> Do not chase stability prematurely. Measure first (Layout Inspector recomposition counts, see section 14), then fix the hot spots.

---

## 3. Composable conventions and previews

### 3.1 Naming and signatures

| Kind of function                         | Naming                        | Example                           |
| ---------------------------------------- | ----------------------------- | --------------------------------- |
| Emits UI, returns `Unit`                 | PascalCase noun               | `ProductCard`, `LoginScreen`      |
| Returns a value (state, objects)         | lowerCamelCase, often `remember*` | `rememberLazyListState()`     |

Parameter order for UI composables (the convention used by all Material components):

1. Required parameters (data, then event callbacks).
2. `modifier: Modifier = Modifier` - **the first optional parameter**.
3. Other optional parameters with defaults.
4. A trailing `content: @Composable () -> Unit` slot, if any.

```kotlin
@Composable
fun ProductCard(
    product: ProductUi,                         // required data
    onClick: () -> Unit,                        // required events
    modifier: Modifier = Modifier,              // first optional parameter
    showPrice: Boolean = true,                  // other options
    trailing: @Composable (() -> Unit)? = null, // optional slot
) {
    Card(onClick = onClick, modifier = modifier) {
        // ...content laid out in section 9 example
    }
}
```

Rules for `modifier`:

- Apply the passed `modifier` to the **root** element of your composable, once, as the first link in the chain; add internal modifiers after it: `modifier.fillMaxWidth().padding(16.dp)`.
- Do not apply it to inner children, and do not create a new `Modifier` at the root ignoring the parameter.
- Callers decide external layout (size, padding around, weight); the component decides its internal look.

### 3.2 State hoisting and screen-level composables

- Reusable components should be **stateless**: take `value` and `onValueChange`-style callbacks (like `TextField`). See [Compose state](03-compose-state.md).
- Split each screen into a **route** composable (gets the ViewModel, collects state) and a **screen** composable (takes plain state + callbacks). Only the route knows about the ViewModel; the screen is previewable and testable.
- Do not pass `ViewModel` or `NavController` down the tree; pass data and lambdas.

```kotlin
@Composable
fun ProfileRoute(
    onBack: () -> Unit,
    viewModel: ProfileViewModel = hiltViewModel(),
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    ProfileScreen(uiState = uiState, onFollowClick = viewModel::toggleFollow, onBack = onBack)
}

@Composable
fun ProfileScreen(
    uiState: ProfileUiState,
    onFollowClick: () -> Unit,
    onBack: () -> Unit,
    modifier: Modifier = Modifier,
) { /* pure UI */ }
```

### 3.3 Slot APIs

Accept `@Composable` lambdas instead of many configuration parameters. Material components do this everywhere (`Button { content }`, `Scaffold(topBar = { ... })`, `TextField(label = { ... })`).

```kotlin
@Composable
fun SectionCard(
    title: String,
    modifier: Modifier = Modifier,
    action: @Composable (() -> Unit)? = null,
    content: @Composable ColumnScope.() -> Unit,
) {
    Card(modifier = modifier.fillMaxWidth()) {
        Column(Modifier.padding(16.dp)) {
            Row(verticalAlignment = Alignment.CenterVertically) {
                Text(title, style = MaterialTheme.typography.titleMedium, modifier = Modifier.weight(1f))
                action?.invoke()
            }
            Spacer(Modifier.height(8.dp))
            content()
        }
    }
}
```

### 3.4 Previews

```kotlin
@Preview(showBackground = true)
@Composable
private fun GreetingPreview() {
    AppTheme { Greeting(name = "Android") }
}
```

Always wrap previews in your app theme, otherwise you preview default Material colors and typography.

Useful preview annotations (from `androidx.compose.ui.tooling.preview`):

| Annotation                                     | Purpose                                     |
| ---------------------------------------------- | ------------------------------------------- |
| `@Preview(name, widthDp, heightDp, showSystemUi, device, locale, fontScale, uiMode)` | Configure a single preview |
| `@PreviewLightDark`                            | Light + dark previews                       |
| `@PreviewFontScale`                            | Several font scales (accessibility)         |
| `@PreviewScreenSizes`                          | Phone, foldable, tablet, desktop            |
| `@PreviewDynamicColors`                        | Several wallpaper-based dynamic color sets  |
| Your own multipreview annotation               | Combine several `@Preview`s once, reuse     |

```kotlin
@Preview(name = "Phone", device = Devices.PIXEL_7)
@Preview(name = "Tablet", device = Devices.PIXEL_TABLET)
annotation class DevicePreviews

@DevicePreviews
@PreviewLightDark
@Composable
private fun ProfileScreenPreview() {
    AppTheme {
        ProfileScreen(uiState = ProfileUiState.sample, onFollowClick = {}, onBack = {})
    }
}
```

**`@PreviewParameter`** feeds a preview with several data sets:

```kotlin
class ProductUiPreviewProvider : PreviewParameterProvider<ProductUi> {
    override val values = sequenceOf(
        ProductUi(id = "1", name = "Sneakers", tags = listOf("Shoes")),
        ProductUi(id = "2", name = "A very long product name that should wrap or ellipsize", tags = emptyList()),
    )
}

@Preview(showBackground = true)
@Composable
private fun ProductCardPreview(
    @PreviewParameter(ProductUiPreviewProvider::class) product: ProductUi,
) {
    AppTheme { ProductCard(product = product, onClick = {}) }
}
```

Preview tips:

- Previews cannot create Hilt ViewModels: preview the stateless `Screen`, not the `Route`.
- `LocalInspectionMode.current` is `true` in previews; use it to swap in placeholders (for example for images loaded from the network).
- Mark previews `private` so they do not pollute autocomplete.
- Interactive mode and "Run preview on device" exist in Android Studio for quick checks.

---

## 4. Layouts

### 4.1 Column, Row, Box

| Layout     | Children are placed                  | Main-axis param         | Cross-axis param        |
| ---------- | ------------------------------------ | ----------------------- | ----------------------- |
| `Column`   | Vertically                           | `verticalArrangement`   | `horizontalAlignment`   |
| `Row`      | Horizontally                         | `horizontalArrangement` | `verticalAlignment`     |
| `Box`      | On top of each other (z-order = order) | -                     | `contentAlignment`      |

**Arrangement** distributes children along the main axis: `Start`/`Top`, `End`/`Bottom`, `Center`, `SpaceBetween`, `SpaceAround`, `SpaceEvenly`, and `spacedBy(8.dp)` (fixed gap, often better than `Spacer`s).
**Alignment** positions children on the cross axis (`Alignment.CenterHorizontally`, `Alignment.CenterVertically`, `Alignment.TopEnd`, ...).

Scope-specific modifiers:

- `Modifier.weight(1f)` in `Row`/`Column`: share the remaining space proportionally. `weight(1f, fill = false)` lets the child be smaller.
- `Modifier.align(...)` in `Row`/`Column`/`Box`: override alignment for a single child.
- `Modifier.matchParentSize()` in `Box`: size to the Box after other children are measured (useful for backgrounds/overlays).

```kotlin
@Composable
fun ProfileHeader(
    name: String,
    role: String,
    isOnline: Boolean,
    modifier: Modifier = Modifier,
) {
    Row(
        modifier = modifier
            .fillMaxWidth()
            .padding(16.dp),
        verticalAlignment = Alignment.CenterVertically,
        horizontalArrangement = Arrangement.spacedBy(12.dp),
    ) {
        Box {
            Image(
                painter = painterResource(R.drawable.avatar_placeholder),
                contentDescription = null, // decorative: the name is announced next to it
                contentScale = ContentScale.Crop,
                modifier = Modifier
                    .size(56.dp)
                    .clip(CircleShape),
            )
            if (isOnline) {
                Box(
                    Modifier
                        .align(Alignment.BottomEnd)
                        .size(14.dp)
                        .clip(CircleShape)
                        .background(MaterialTheme.colorScheme.primary)
                        .border(2.dp, MaterialTheme.colorScheme.surface, CircleShape)
                )
            }
        }
        Column(modifier = Modifier.weight(1f)) {
            Text(name, style = MaterialTheme.typography.titleMedium, maxLines = 1, overflow = TextOverflow.Ellipsis)
            Text(role, style = MaterialTheme.typography.bodyMedium, color = MaterialTheme.colorScheme.onSurfaceVariant)
        }
        IconButton(onClick = { /* open menu */ }) {
            Icon(Icons.Default.MoreVert, contentDescription = "More options")
        }
    }
}
```

### 4.2 A complete card example (profile card)

```kotlin
@Composable
fun ProfileCard(
    name: String,
    role: String,
    bio: String,
    isFollowing: Boolean,
    onFollowClick: () -> Unit,
    modifier: Modifier = Modifier,
) {
    ElevatedCard(modifier = modifier.fillMaxWidth()) {
        Column(
            modifier = Modifier
                .fillMaxWidth()
                .padding(16.dp),
            horizontalAlignment = Alignment.CenterHorizontally,
            verticalArrangement = Arrangement.spacedBy(8.dp),
        ) {
            Image(
                painter = painterResource(R.drawable.avatar_placeholder),
                contentDescription = "Profile picture of $name",
                contentScale = ContentScale.Crop,
                modifier = Modifier
                    .size(100.dp)
                    .clip(CircleShape),
            )
            Text(name, style = MaterialTheme.typography.titleLarge)
            Text(role, style = MaterialTheme.typography.titleSmall, color = MaterialTheme.colorScheme.onSurfaceVariant)
            Text(
                text = bio,
                style = MaterialTheme.typography.bodyMedium,
                textAlign = TextAlign.Center,
                modifier = Modifier.padding(horizontal = 16.dp),
            )
            if (isFollowing) {
                OutlinedButton(onClick = onFollowClick) { Text("Unfollow") }
            } else {
                Button(onClick = onFollowClick) { Text("Follow") }
            }
        }
    }
}

@PreviewLightDark
@Composable
private fun ProfileCardPreview() {
    AppTheme {
        var following by remember { mutableStateOf(false) }
        ProfileCard(
            name = "Alex Johnson",
            role = "Android Developer",
            bio = "Passionate about Kotlin, Compose and clean architecture.",
            isFollowing = following,
            onFollowClick = { following = !following },
            modifier = Modifier.padding(16.dp),
        )
    }
}
```

Note the state (`isFollowing`) is hoisted: the card does not own it. The preview holds it locally to stay interactive.

### 4.3 Text basics

```kotlin
Text(
    text = "Jetpack Compose",
    style = MaterialTheme.typography.headlineSmall,      // prefer theme styles over raw fontSize
    color = MaterialTheme.colorScheme.primary,           // prefer theme colors over Color.Blue
    fontWeight = FontWeight.Bold,                        // per-call overrides are fine
    maxLines = 2,
    overflow = TextOverflow.Ellipsis,
    textAlign = TextAlign.Start,
)

// Mixed styles in one Text
Text(
    buildAnnotatedString {
        append("By ")
        withStyle(SpanStyle(fontWeight = FontWeight.Bold)) { append("Jane Doe") }
    }
)
```

Use `stringResource(R.string.x)` for user-visible text (localisation), `sp` for font sizes (respects user font scale), `dp` for everything else.

### 4.4 Scrolling non-lazy content

```kotlin
Column(
    modifier = Modifier
        .fillMaxSize()
        .verticalScroll(rememberScrollState())
        .padding(16.dp)
) { /* a form or a details page */ }
```

Use `verticalScroll` for a bounded amount of content (forms, details pages). For long or unbounded lists use `LazyColumn`. Never put a `LazyColumn` inside a `verticalScroll` Column in the same direction: it crashes ("infinite height constraints"); use a single `LazyColumn` with multiple `item {}` blocks instead.

### 4.5 ConstraintLayout (briefly)

Usually nested `Row`/`Column`/`Box` is enough and is just as fast in Compose (no measure-twice penalty like nested Views). Use `ConstraintLayout` (dependency `libs.androidx.constraintlayout.compose`) when you need relative positioning that is awkward otherwise, such as aligning to barriers, guidelines or chains.

```kotlin
@Composable
fun ChatBubbleHeader(name: String, time: String, modifier: Modifier = Modifier) {
    ConstraintLayout(modifier = modifier.fillMaxWidth()) {
        val (avatar, title, timestamp) = createRefs()

        Box(
            Modifier
                .size(40.dp)
                .clip(CircleShape)
                .background(MaterialTheme.colorScheme.secondaryContainer)
                .constrainAs(avatar) {
                    start.linkTo(parent.start)
                    top.linkTo(parent.top)
                }
        )
        Text(
            name,
            maxLines = 1,
            overflow = TextOverflow.Ellipsis,
            modifier = Modifier.constrainAs(title) {
                start.linkTo(avatar.end, margin = 12.dp)
                end.linkTo(timestamp.start, margin = 8.dp)
                centerVerticallyTo(avatar)
                width = Dimension.fillToConstraints
            }
        )
        Text(
            time,
            style = MaterialTheme.typography.labelSmall,
            modifier = Modifier.constrainAs(timestamp) {
                end.linkTo(parent.end)
                centerVerticallyTo(avatar)
            }
        )
    }
}
```

### 4.6 Adapting to available space: BoxWithConstraints and window size classes

`BoxWithConstraints` exposes the incoming constraints (`maxWidth`, `maxHeight`) so a component can choose a different layout:

```kotlin
@Composable
fun ArticleLayout(article: Article, modifier: Modifier = Modifier) {
    BoxWithConstraints(modifier) {
        if (maxWidth < 600.dp) {
            Column { ArticleImage(article); ArticleBody(article) }
        } else {
            Row {
                ArticleImage(article, Modifier.weight(1f))
                ArticleBody(article, Modifier.weight(1f))
            }
        }
    }
}
```

`BoxWithConstraints` uses subcomposition (content is composed during layout), which is more expensive. Use it for *component-level* decisions. For *screen-level* decisions (one pane vs two panes, navigation bar vs rail), use window size classes from the Material 3 adaptive library (`currentWindowAdaptiveInfo().windowSizeClass`) and adaptive scaffolds such as `NavigationSuiteScaffold` and `ListDetailPaneScaffold`.

### 4.7 Custom layouts (basics)

When no built-in layout fits, `Layout` gives you full control over measuring and placing children. Rule: each child is measured **exactly once**.

```kotlin
/** Places children left to right and wraps to a new line when the row is full. */
@Composable
fun SimpleFlowRow(
    modifier: Modifier = Modifier,
    spacing: Dp = 8.dp,
    content: @Composable () -> Unit,
) {
    Layout(content = content, modifier = modifier) { measurables, constraints ->
        val spacingPx = spacing.roundToPx()
        val placeables = measurables.map { it.measure(constraints.copy(minWidth = 0, minHeight = 0)) }

        var x = 0
        var y = 0
        var rowHeight = 0
        val positions = placeables.map { placeable ->
            if (x > 0 && x + placeable.width > constraints.maxWidth) {
                x = 0
                y += rowHeight + spacingPx
                rowHeight = 0
            }
            val position = IntOffset(x, y)
            x += placeable.width + spacingPx
            rowHeight = maxOf(rowHeight, placeable.height)
            position
        }

        val height = (y + rowHeight).coerceIn(constraints.minHeight, constraints.maxHeight)
        layout(width = constraints.maxWidth, height = height) {
            placeables.forEachIndexed { i, placeable ->
                placeable.placeRelative(positions[i]) // placeRelative mirrors in RTL
            }
        }
    }
}
```

In practice, use the built-in `FlowRow` / `FlowColumn` for this specific case; the example shows the mechanics. For a single element, `Modifier.layout { measurable, constraints -> ... }` is the lighter alternative.

---

## 5. Modifiers

A `Modifier` is an ordered chain of decorations and behaviours: size, padding, background, click handling, semantics, drawing, gestures.

### 5.1 Order matters

Modifiers are applied from left (outer) to right (inner). Each one wraps what follows.

```kotlin
// Padding OUTSIDE the background: 16dp of transparent space, then a coloured box
Modifier
    .padding(16.dp)
    .background(Color.Yellow)

// Padding INSIDE the background: coloured box including the 16dp
Modifier
    .background(Color.Yellow)
    .padding(16.dp)

// Clickable area includes the padding (bigger touch target, ripple covers it)
Modifier
    .clickable { }
    .padding(16.dp)

// Clickable area excludes the padding
Modifier
    .padding(16.dp)
    .clickable { }

// clip before background, otherwise the background is not clipped
Modifier
    .clip(RoundedCornerShape(12.dp))
    .background(MaterialTheme.colorScheme.surfaceVariant)
```

Rule of thumb for a tappable card-like element: `modifier` (from caller) -> size -> `clip` -> `background` -> `clickable` -> inner `padding`.

### 5.2 Common modifiers

| Category       | Modifiers                                                                                           |
| -------------- | --------------------------------------------------------------------------------------------------- |
| Size           | `size`, `width`, `height`, `fillMaxWidth/Height/Size(fraction)`, `wrapContentSize`, `requiredSize`, `sizeIn`, `heightIn(min=)`, `aspectRatio` |
| Spacing        | `padding`, `offset` (prefer the lambda version for animated values)                                 |
| Scope-specific | `weight` (Row/Column), `align`, `matchParentSize` (Box)                                             |
| Appearance     | `background`, `border`, `clip`, `shadow`, `alpha`, `graphicsLayer { }`, `drawBehind { }`, `drawWithContent { }` |
| Interaction    | `clickable`, `combinedClickable` (long-press/double-tap), `toggleable`, `selectable`, `draggable`, `pointerInput { }` |
| Scrolling      | `verticalScroll`, `horizontalScroll`, `nestedScroll`                                                |
| Insets         | `safeDrawingPadding`, `systemBarsPadding`, `imePadding`, `windowInsetsPadding(...)`, `consumeWindowInsets` |
| Accessibility  | `semantics { }`, `clearAndSetSemantics { }`                                                         |
| Misc           | `testTag`, `animateContentSize`, `focusRequester`, `onFocusChanged`, `onSizeChanged`                |

### 5.3 Clickable and its friends

```kotlin
Row(
    modifier = Modifier
        .fillMaxWidth()
        .clickable(
            onClickLabel = "Open settings",   // announced by TalkBack: "Double tap to open settings"
            role = Role.Button,
            onClick = onSettingsClick,
        )
        .padding(horizontal = 16.dp, vertical = 12.dp),
    verticalAlignment = Alignment.CenterVertically,
) {
    Icon(Icons.Default.Settings, contentDescription = null)
    Spacer(Modifier.width(16.dp))
    Text("Settings")
}
```

- For on/off rows, use `Modifier.toggleable(value, role = Role.Switch, onValueChange = ...)` on the row and pass `onCheckedChange = null` to the inner `Switch`/`Checkbox`, so the whole row is one accessible, tappable element.
- For single choice lists, use `Modifier.selectable(selected, role = Role.RadioButton, onClick = ...)` and wrap the group in `Modifier.selectableGroup()`.
- Many Material components (`Card`, `Surface`, `ListItem` inside a clickable) have an `onClick` overload: prefer `Card(onClick = ...)` to `Card(Modifier.clickable { })` so ripple and shape match.

### 5.4 Custom modifiers

Extract repeated chains as extension functions:

```kotlin
fun Modifier.cardSurface(shape: Shape = RoundedCornerShape(12.dp)): Modifier =
    this
        .clip(shape)
        .border(1.dp, Color.Black.copy(alpha = 0.08f), shape)
```

If the chain needs theme values, it must be read in a composable and passed in; do not use `composed { }` (discouraged for performance). For advanced custom behaviour, implement `Modifier.Node` (see the official "Custom modifiers" docs).

---

## 6. Scaffold, insets and edge-to-edge

### 6.1 Edge-to-edge is the default

Apps targeting **SDK 35+** are drawn edge-to-edge on Android 15+: your content goes behind the status bar and navigation bar, and the system no longer pads it for you. On SDK 36 the temporary opt-out attribute is no longer honoured. Call `enableEdgeToEdge()` so behaviour is consistent on older versions too (and system bar icons get the right contrast):

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()   // before setContent
        setContent { AppTheme { AppRoot() } }
    }
}
```

In the manifest, keep `android:windowSoftInputMode="adjustResize"` on the activity so the IME insets are reported and `imePadding()` works.

Your job is then to handle **insets**: keep important content and touch targets out of the system bars, display cutout and keyboard, while letting backgrounds and scrolling lists draw behind them.

### 6.2 Scaffold

`Scaffold` places the standard Material slots and tells you how much space they take via `innerPadding`.

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun NotesScreen(
    notes: List<NoteUi>,
    onAddClick: () -> Unit,
    onNoteClick: (String) -> Unit,
    modifier: Modifier = Modifier,
) {
    val scrollBehavior = TopAppBarDefaults.enterAlwaysScrollBehavior()
    val snackbarHostState = remember { SnackbarHostState() }

    Scaffold(
        modifier = modifier.nestedScroll(scrollBehavior.nestedScrollConnection),
        topBar = {
            TopAppBar(
                title = { Text("Notes") },
                scrollBehavior = scrollBehavior,
            )
        },
        floatingActionButton = {
            FloatingActionButton(onClick = onAddClick) {
                Icon(Icons.Default.Add, contentDescription = "Add note")
            }
        },
        snackbarHost = { SnackbarHost(snackbarHostState) },
    ) { innerPadding ->
        LazyColumn(
            // Let the list scroll BEHIND the bars, but start/end its content inside them
            contentPadding = innerPadding,
            modifier = Modifier.fillMaxSize(),
        ) {
            items(notes, key = { it.id }) { note ->
                ListItem(
                    headlineContent = { Text(note.title) },
                    supportingContent = { Text(note.preview, maxLines = 2, overflow = TextOverflow.Ellipsis) },
                    modifier = Modifier.clickable { onNoteClick(note.id) },
                )
            }
        }
    }
}
```

Key points:

- You **must** use `innerPadding` (lint warns otherwise). For scrolling content pass it as `contentPadding`; for static content use `Modifier.padding(innerPadding)`.
- `Scaffold` already consumes system bar insets for `topBar`/`bottomBar` (`TopAppBar` and `NavigationBar` handle status/navigation bars themselves) and includes the remaining safe insets in `innerPadding` via `contentWindowInsets` (default: system bars + display cutout).
- **Nested Scaffolds** (an app-level Scaffold with a bottom bar around screen-level Scaffolds) double-apply insets. In the inner Scaffold set `contentWindowInsets = WindowInsets(0, 0, 0, 0)` and apply the outer `innerPadding` (or `consumeWindowInsets(innerPadding)`) once.
- The keyboard is not part of the default `innerPadding`. For forms add `Modifier.imePadding()` (after consuming the Scaffold padding) or set `contentWindowInsets = WindowInsets.safeDrawing`.

### 6.3 Insets without Scaffold

```kotlin
// Simple full-screen content that should avoid bars, cutouts and keyboard
Box(
    Modifier
        .fillMaxSize()
        .background(MaterialTheme.colorScheme.background) // background draws edge-to-edge
        .safeDrawingPadding()                              // content stays in the safe area
) { /* content */ }

// Fine-grained
Column(
    Modifier
        .fillMaxSize()
        .windowInsetsPadding(WindowInsets.statusBars)
) {
    /* header */
    Spacer(Modifier.weight(1f))
    Button(
        onClick = { },
        modifier = Modifier
            .fillMaxWidth()
            .navigationBarsPadding()
            .imePadding()   // move above the keyboard
    ) { Text("Continue") }
}
```

| Inset type                    | Covers                                               |
| ----------------------------- | ---------------------------------------------------- |
| `WindowInsets.statusBars`     | Status bar                                           |
| `WindowInsets.navigationBars` | Gesture/3-button navigation bar                      |
| `WindowInsets.systemBars`     | Both of the above (+ caption bar)                    |
| `WindowInsets.displayCutout`  | Camera notch/hole                                    |
| `WindowInsets.ime`            | Software keyboard                                    |
| `WindowInsets.safeDrawing`    | Everything above: the safe area for content         |
| `WindowInsets.safeGestures`   | Areas where system gestures win over yours           |

Insets are applied once: padding modifiers *consume* insets for descendants, so applying `safeDrawingPadding()` at two levels does not double the padding. Testing tip: try gesture and 3-button navigation, landscape with a cutout, and the keyboard open.

---

## 7. Material 3 components

Use `androidx.compose.material3` (`libs.androidx.compose.material3`). Do not mix with `androidx.compose.material` (Material 2): its components read the M2 theme and will look off.

### 7.1 Overview

| Need                     | Component(s)                                                                                 |
| ------------------------ | -------------------------------------------------------------------------------------------- |
| Buttons (high to low emphasis) | `Button`, `FilledTonalButton`, `ElevatedButton`, `OutlinedButton`, `TextButton`         |
| Icon actions             | `IconButton`, `FilledIconButton`, `IconToggleButton`                                         |
| FAB                      | `FloatingActionButton`, `SmallFloatingActionButton`, `LargeFloatingActionButton`, `ExtendedFloatingActionButton` |
| Containers               | `Card`, `ElevatedCard`, `OutlinedCard`, `Surface`, `ListItem`                                 |
| Top app bars             | `TopAppBar`, `CenterAlignedTopAppBar`, `MediumTopAppBar`, `LargeTopAppBar` (+ scroll behaviours) |
| Navigation               | `NavigationBar`, `NavigationRail`, `ModalNavigationDrawer`, `NavigationSuiteScaffold` (see [navigation](07-navigation.md)) |
| Selection                | `Checkbox`, `TriStateCheckbox`, `RadioButton`, `Switch`, `Slider`, `RangeSlider`, chips (`FilterChip`, `InputChip`, `AssistChip`, `SuggestionChip`), `SegmentedButton` |
| Text input               | `TextField`, `OutlinedTextField`, `SearchBar`, `ExposedDropdownMenuBox`                      |
| Feedback                 | `Snackbar` (via `SnackbarHost`), `CircularProgressIndicator`, `LinearProgressIndicator`, `Badge`/`BadgedBox` |
| Overlays                 | `AlertDialog`, `ModalBottomSheet`, `DropdownMenu`, `TooltipBox`, `DatePicker(Dialog)`, `TimePicker` |
| Other                    | `HorizontalDivider`/`VerticalDivider`, `PullToRefreshBox`, `TabRow`/`PrimaryTabRow`, `HorizontalPager` (foundation) |

Some APIs (top app bar scroll behaviours, date pickers, some sheets) still require `@OptIn(ExperimentalMaterial3Api::class)`.

Icons: `Icons.Default.*` / `Icons.Filled.*` come from the material-icons libraries. Recent Material 3 versions no longer guarantee they are pulled in transitively; add the icons library explicitly (`libs.androidx.compose.material.icons.extended` in [project setup](01-project-setup.md); it is large, so rely on R8 shrinking in release), or import Material Symbols as vector drawables and use `painterResource(R.drawable.ic_x)`.

### 7.2 Common component snippets

```kotlin
// Switch row: whole row toggles, single accessibility node
@Composable
fun SettingSwitchRow(
    title: String,
    checked: Boolean,
    onCheckedChange: (Boolean) -> Unit,
    modifier: Modifier = Modifier,
) {
    Row(
        modifier = modifier
            .fillMaxWidth()
            .toggleable(value = checked, role = Role.Switch, onValueChange = onCheckedChange)
            .padding(horizontal = 16.dp, vertical = 12.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        Text(title, modifier = Modifier.weight(1f))
        Switch(checked = checked, onCheckedChange = null)
    }
}

// Confirmation dialog: visibility is state owned by the caller
@Composable
fun DeleteNoteDialog(onConfirm: () -> Unit, onDismiss: () -> Unit) {
    AlertDialog(
        onDismissRequest = onDismiss,
        title = { Text("Delete note?") },
        text = { Text("This action cannot be undone.") },
        confirmButton = { TextButton(onClick = onConfirm) { Text("Delete") } },
        dismissButton = { TextButton(onClick = onDismiss) { Text("Cancel") } },
    )
}

// Usage
var showDeleteDialog by rememberSaveable { mutableStateOf(false) }
if (showDeleteDialog) {
    DeleteNoteDialog(
        onConfirm = { showDeleteDialog = false; onDelete() },
        onDismiss = { showDeleteDialog = false },
    )
}

// Modal bottom sheet
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun SortSheet(onSortSelected: (SortOrder) -> Unit, onDismiss: () -> Unit) {
    val sheetState = rememberModalBottomSheetState(skipPartiallyExpanded = true)
    ModalBottomSheet(onDismissRequest = onDismiss, sheetState = sheetState) {
        SortOrder.entries.forEach { order ->
            ListItem(
                headlineContent = { Text(order.label) },
                modifier = Modifier.clickable { onSortSelected(order) },
            )
        }
        Spacer(Modifier.navigationBarsPadding())
    }
}

// Overflow menu
@Composable
fun OverflowMenu(onShare: () -> Unit, onDelete: () -> Unit) {
    var expanded by remember { mutableStateOf(false) }
    Box {
        IconButton(onClick = { expanded = true }) {
            Icon(Icons.Default.MoreVert, contentDescription = "More options")
        }
        DropdownMenu(expanded = expanded, onDismissRequest = { expanded = false }) {
            DropdownMenuItem(text = { Text("Share") }, onClick = { expanded = false; onShare() })
            DropdownMenuItem(text = { Text("Delete") }, onClick = { expanded = false; onDelete() })
        }
    }
}

// Progress: determinate progress takes a lambda (read in draw phase -> cheap)
LinearProgressIndicator(progress = { uploadProgress }, modifier = Modifier.fillMaxWidth())
CircularProgressIndicator() // indeterminate

// Pull to refresh
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun RefreshableList(isRefreshing: Boolean, onRefresh: () -> Unit, items: List<String>) {
    PullToRefreshBox(isRefreshing = isRefreshing, onRefresh = onRefresh) {
        LazyColumn(Modifier.fillMaxSize()) {
            items(items) { Text(it, Modifier.padding(16.dp)) }
        }
    }
}
```

### 7.3 Snackbars

`SnackbarHostState.showSnackbar` is a suspend function that returns when the snackbar is dismissed or its action is clicked:

```kotlin
val snackbarHostState = remember { SnackbarHostState() }
val scope = rememberCoroutineScope()

Button(onClick = {
    scope.launch {
        val result = snackbarHostState.showSnackbar(
            message = "Note deleted",
            actionLabel = "Undo",
            duration = SnackbarDuration.Short,
        )
        if (result == SnackbarResult.ActionPerformed) onUndo()
    }
}) { Text("Delete") }
```

Messages that originate in a ViewModel (e.g. "save failed") are shown from a `LaunchedEffect` that reacts to UI state or events; see [side effects](04-compose-side-effects.md) and [ViewModel and UI state](05-viewmodel-ui-state.md).

---

## 8. Text input and form validation

### 8.1 TextField basics

`TextField` (filled) and `OutlinedTextField` are **stateless**: you pass the current `value` and update it in `onValueChange`. If you do not update the state, the field does not change.

```kotlin
var email by rememberSaveable { mutableStateOf("") }

OutlinedTextField(
    value = email,
    onValueChange = { email = it },
    label = { Text("Email") },
    placeholder = { Text("name@example.com") },
    leadingIcon = { Icon(Icons.Default.Email, contentDescription = null) },
    singleLine = true,
    keyboardOptions = KeyboardOptions(
        keyboardType = KeyboardType.Email,
        imeAction = ImeAction.Next,
        autoCorrectEnabled = false,
    ),
    modifier = Modifier.fillMaxWidth(),
)
```

Important parameters:

| Parameter              | Purpose                                                                 |
| ---------------------- | ----------------------------------------------------------------------- |
| `label`, `placeholder` | Floating label vs hint shown when empty                                 |
| `leadingIcon`, `trailingIcon`, `prefix`, `suffix` | Decorations                                  |
| `supportingText`       | Helper/error text below the field (also used for character counters)    |
| `isError`              | Error colours; pair it with `supportingText` explaining the error       |
| `singleLine`, `minLines`, `maxLines` | Line behaviour                                            |
| `keyboardOptions`      | `keyboardType` (Text, Email, Number, Phone, Password, Uri, Decimal), `imeAction` (Next, Done, Search, Send, Go), `capitalization`, `autoCorrectEnabled` |
| `keyboardActions`      | What happens on the IME action (`onNext`, `onDone`, `onSearch`, ...)    |
| `visualTransformation` | e.g. `PasswordVisualTransformation()`                                   |
| `readOnly`, `enabled`  | Interaction                                                             |

> Newer Compose versions also offer a **state-based** text field API (`TextField(state = rememberTextFieldState())`, `TextFieldState`, `InputTransformation`, `OutputTransformation`, and `SecureTextField`/`OutlinedSecureTextField` for passwords). It fixes some long-standing issues with async state updates and makes filters (max length, digits only) easier. The value/onValueChange API shown here is still fully supported and is the simplest choice when the text lives in a ViewModel `StateFlow`.

**Always update text state synchronously.** Do not update the text through an async round trip (for example `onValueChange = { viewModel.onEmailChange(it) }` where the ViewModel then debounces or writes in a coroutine before exposing the new value). The cursor jumps and characters are lost. Update state immediately; debounce side work (search, validation) separately.

### 8.2 Password field with visibility toggle

```kotlin
@Composable
fun PasswordField(
    password: String,
    onPasswordChange: (String) -> Unit,
    onDone: () -> Unit,
    modifier: Modifier = Modifier,
    isError: Boolean = false,
    errorMessage: String? = null,
) {
    var visible by rememberSaveable { mutableStateOf(false) }

    OutlinedTextField(
        value = password,
        onValueChange = onPasswordChange,
        label = { Text("Password") },
        singleLine = true,
        isError = isError,
        supportingText = if (errorMessage != null) { { Text(errorMessage) } } else null,
        visualTransformation = if (visible) VisualTransformation.None else PasswordVisualTransformation(),
        keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Password, imeAction = ImeAction.Done),
        keyboardActions = KeyboardActions(onDone = { onDone() }),
        trailingIcon = {
            IconButton(onClick = { visible = !visible }) {
                Icon(
                    imageVector = if (visible) Icons.Default.VisibilityOff else Icons.Default.Visibility,
                    contentDescription = if (visible) "Hide password" else "Show password",
                )
            }
        },
        modifier = modifier
            .fillMaxWidth()
            .semantics { contentType = ContentType.Password }, // autofill hint
    )
}
```

(`Visibility`/`VisibilityOff` are in the extended icon set.) For autofill, recent Compose versions support `Modifier.semantics { contentType = ContentType.Username / EmailAddress / Password / NewPassword ... }` (from `androidx.compose.ui.autofill`).

### 8.3 Login screen

```kotlin
@Composable
fun LoginScreen(
    email: String,
    password: String,
    isLoading: Boolean,
    onEmailChange: (String) -> Unit,
    onPasswordChange: (String) -> Unit,
    onLoginClick: () -> Unit,
    modifier: Modifier = Modifier,
) {
    val focusManager = LocalFocusManager.current

    Column(
        modifier = modifier
            .fillMaxSize()
            .safeDrawingPadding()                 // bars, cutout, keyboard
            .verticalScroll(rememberScrollState())
            .padding(24.dp),
        verticalArrangement = Arrangement.Center, // replaces fillMaxSize().wrapContentSize(Center)
        horizontalAlignment = Alignment.CenterHorizontally,
    ) {
        Text(
            text = "Login",
            style = MaterialTheme.typography.headlineMedium,
            modifier = Modifier
                .padding(bottom = 24.dp)
                .semantics { heading() },
        )
        OutlinedTextField(
            value = email,
            onValueChange = onEmailChange,
            label = { Text("Email") },
            singleLine = true,
            keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Email, imeAction = ImeAction.Next),
            keyboardActions = KeyboardActions(onNext = { focusManager.moveFocus(FocusDirection.Down) }),
            modifier = Modifier
                .fillMaxWidth()
                .semantics { contentType = ContentType.EmailAddress },
        )
        Spacer(Modifier.height(16.dp))
        PasswordField(
            password = password,
            onPasswordChange = onPasswordChange,
            onDone = {
                focusManager.clearFocus()
                onLoginClick()
            },
        )
        Spacer(Modifier.height(24.dp))
        Button(
            onClick = onLoginClick,
            enabled = !isLoading && email.isNotBlank() && password.isNotBlank(),
            modifier = Modifier.fillMaxWidth(),
        ) {
            if (isLoading) {
                CircularProgressIndicator(modifier = Modifier.size(20.dp), strokeWidth = 2.dp)
            } else {
                Text("Log in")
            }
        }
    }
}
```

The screen is stateless: a ViewModel (or a parent with `rememberSaveable`) owns `email`, `password` and `isLoading`.

### 8.4 Form validation example (feedback form)

Design choices that make validation pleasant and testable:

- Keep validation **pure** (plain Kotlin, no Compose), so it is unit-testable and reusable in a ViewModel.
- Show errors **after the first submit attempt** (or after a field loses focus), not while the user types the first character.
- Use `isError` + `supportingText` (with `MaterialTheme.colorScheme.error` applied automatically) rather than hardcoded `Color.Red` texts and extra borders.
- Enforce length limits by **truncating** (`take(max)`) instead of rejecting the whole change, so pasting a long text still works.

```kotlin
// ---------- Pure validation (unit-testable) ----------
data class FeedbackInput(val name: String = "", val email: String = "", val message: String = "")

data class FeedbackErrors(
    val name: String? = null,
    val email: String? = null,
    val message: String? = null,
) {
    val isValid: Boolean get() = name == null && email == null && message == null
}

object FeedbackLimits {
    const val NAME_MAX = 30
    const val EMAIL_MAX = 50
    const val MESSAGE_MAX = 200
}

private val NamePattern = Regex("""^[\p{L} '\-]+$""")          // letters (any language), spaces, apostrophes, hyphens
private val EmailPattern = Regex("""^[A-Za-z0-9+_.\-]+@[A-Za-z0-9.\-]+\.[A-Za-z]{2,}$""")

fun validateFeedback(input: FeedbackInput): FeedbackErrors = FeedbackErrors(
    name = when {
        input.name.isBlank() -> "Name cannot be empty"
        !input.name.trim().matches(NamePattern) -> "Use letters and spaces only"
        else -> null
    },
    email = when {
        input.email.isBlank() -> "Email cannot be empty"
        !input.email.trim().matches(EmailPattern) -> "Enter a valid email"
        else -> null
    },
    message = when {
        input.message.isBlank() -> "Message cannot be empty"
        input.message.trim().length < 10 -> "Please write at least 10 characters"
        else -> null
    },
)

// ---------- UI ----------
@Composable
fun FeedbackFormScreen(
    onSubmit: (FeedbackInput) -> Unit,
    modifier: Modifier = Modifier,
) {
    var name by rememberSaveable { mutableStateOf("") }
    var email by rememberSaveable { mutableStateOf("") }
    var message by rememberSaveable { mutableStateOf("") }
    var submitAttempted by rememberSaveable { mutableStateOf(false) }

    val input = FeedbackInput(name, email, message)
    // Cheap to compute; only shown after the first submit attempt
    val errors = if (submitAttempted) validateFeedback(input) else FeedbackErrors()

    val snackbarHostState = remember { SnackbarHostState() }
    val scope = rememberCoroutineScope()
    val focusManager = LocalFocusManager.current

    fun submit() {
        submitAttempted = true
        if (validateFeedback(input).isValid) {
            focusManager.clearFocus()
            onSubmit(input)
            scope.launch { snackbarHostState.showSnackbar("Thanks, ${name.trim()}! We'll reply to ${email.trim()}.") }
            name = ""; email = ""; message = ""
            submitAttempted = false
        }
    }

    Scaffold(
        modifier = modifier,
        snackbarHost = { SnackbarHost(snackbarHostState) },
        contentWindowInsets = WindowInsets.safeDrawing, // includes the keyboard
    ) { innerPadding ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(innerPadding)
                .verticalScroll(rememberScrollState())
                .padding(24.dp),
            verticalArrangement = Arrangement.spacedBy(8.dp),
        ) {
            Text(
                "Feedback",
                style = MaterialTheme.typography.headlineSmall,
                modifier = Modifier.semantics { heading() },
            )

            OutlinedTextField(
                value = name,
                onValueChange = { name = it.take(FeedbackLimits.NAME_MAX) },
                label = { Text("Your name") },
                singleLine = true,
                isError = errors.name != null,
                supportingText = {
                    SupportingTextWithCounter(errors.name, name.length, FeedbackLimits.NAME_MAX)
                },
                keyboardOptions = KeyboardOptions(
                    capitalization = KeyboardCapitalization.Words,
                    imeAction = ImeAction.Next,
                ),
                modifier = Modifier.fillMaxWidth(),
            )

            OutlinedTextField(
                value = email,
                onValueChange = { email = it.take(FeedbackLimits.EMAIL_MAX) },
                label = { Text("Your email") },
                singleLine = true,
                isError = errors.email != null,
                supportingText = {
                    SupportingTextWithCounter(errors.email, email.length, FeedbackLimits.EMAIL_MAX)
                },
                keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Email, imeAction = ImeAction.Next),
                modifier = Modifier.fillMaxWidth(),
            )

            OutlinedTextField(
                value = message,
                onValueChange = { message = it.take(FeedbackLimits.MESSAGE_MAX) },
                label = { Text("Your message") },
                minLines = 4,
                maxLines = 6,
                isError = errors.message != null,
                supportingText = {
                    SupportingTextWithCounter(errors.message, message.length, FeedbackLimits.MESSAGE_MAX)
                },
                keyboardOptions = KeyboardOptions(
                    capitalization = KeyboardCapitalization.Sentences,
                    imeAction = ImeAction.Done,
                ),
                keyboardActions = KeyboardActions(onDone = { submit() }),
                modifier = Modifier.fillMaxWidth(),
            )

            Button(onClick = { submit() }, modifier = Modifier.fillMaxWidth()) {
                Text("Submit")
            }
        }
    }
}

@Composable
private fun SupportingTextWithCounter(error: String?, length: Int, max: Int) {
    Row(Modifier.fillMaxWidth()) {
        // Animate the error message in/out
        AnimatedVisibility(visible = error != null, modifier = Modifier.weight(1f)) {
            Text(error.orEmpty())
        }
        Text("$length/$max")
    }
}
```

Notes:

- `isError` already animates the field's colours (label, indicator, supporting text) to the theme error colour. Adding an extra `Modifier.border(...)` on an `OutlinedTextField` draws a second outline and should be avoided.
- `android.util.Patterns.EMAIL_ADDRESS` is an alternative email check, but it is not available in plain JVM unit tests (it returns null there without Robolectric); a regex keeps the validator pure.
- For real apps, move the fields and validation into a ViewModel (`FeedbackUiState`) and keep this composable stateless. The validation function stays identical. See [ViewModel and UI state](05-viewmodel-ui-state.md).

---

## 9. Lists and lazy layouts

### 9.1 Why lazy

`Column` + `forEach` composes, measures and keeps in memory **every** item. Lazy layouts compose and lay out only the visible items (plus a small prefetch), and reuse nodes as you scroll. Use them for any list that can be long or unbounded.

| Layout                          | Use                                                           |
| ------------------------------- | ------------------------------------------------------------- |
| `LazyColumn` / `LazyRow`        | Vertical / horizontal lists                                   |
| `LazyVerticalGrid` / `LazyHorizontalGrid` | Uniform grids                                       |
| `LazyVerticalStaggeredGrid`     | Pinterest-style grids with variable item heights              |
| `HorizontalPager` / `VerticalPager` | Full-page swipeable content (onboarding, image galleries) |

All are in `androidx.compose.foundation` (no extra dependency with the Compose BOM).

### 9.2 The lazy DSL

```kotlin
@Composable
fun ContactList(
    contacts: List<Contact>,
    onContactClick: (Long) -> Unit,
    modifier: Modifier = Modifier,
    contentPadding: PaddingValues = PaddingValues(0.dp),
) {
    LazyColumn(
        modifier = modifier.fillMaxSize(),
        contentPadding = contentPadding,                         // padding around content, scrolls with it
        verticalArrangement = Arrangement.spacedBy(8.dp),        // gap between items
    ) {
        item(key = "header", contentType = "header") {
            Text("Contacts", style = MaterialTheme.typography.titleLarge, modifier = Modifier.padding(16.dp))
        }
        items(
            items = contacts,
            key = { it.id },                 // stable identity: keeps state/animation with the item
            contentType = { "contact" },     // reuse compositions between items of the same type
        ) { contact ->
            ContactCard(
                contact = contact,
                onClick = { onContactClick(contact.id) },
                modifier = Modifier
                    .padding(horizontal = 16.dp)
                    .animateItem(),          // animates insertions, removals and reordering
            )
        }
    }
}

data class Contact(val id: Long, val name: String, val phone: String)

@Composable
fun ContactCard(contact: Contact, onClick: () -> Unit, modifier: Modifier = Modifier) {
    Card(onClick = onClick, modifier = modifier.fillMaxWidth()) {
        Column(Modifier.padding(16.dp)) {
            Text(contact.name, style = MaterialTheme.typography.titleMedium)
            Text(contact.phone, style = MaterialTheme.typography.bodyMedium, color = MaterialTheme.colorScheme.onSurfaceVariant)
        }
    }
}
```

**Keys**: without a key, item state is tied to the index. Insert at the top and every remembered state (expanded flags, text fields, scroll position of a nested row) shifts to the wrong item, and the list cannot keep the scroll position anchored to the item the user was looking at. Keys must be unique within the list and must be types that can be stored in a `Bundle` (String, Int, Long, ...).

**contentType**: when a list mixes item kinds (headers, ads, rows), giving each kind a type lets Compose reuse compositions only between compatible items.

**`itemsIndexed`** gives you the index too; `items(count) { index -> }` works for index-based data.

Avoid zero-size items (for example an image whose height is 0 until loaded): Compose then thinks all items fit and composes them all. Give placeholders a size.

### 9.3 Sticky headers

```kotlin
@Composable
fun GroupedContactList(grouped: Map<Char, List<Contact>>, onContactClick: (Long) -> Unit) {
    LazyColumn {
        grouped.forEach { (initial, contactsForInitial) ->
            stickyHeader(key = "header-$initial", contentType = "header") {
                Text(
                    text = initial.toString(),
                    style = MaterialTheme.typography.titleSmall,
                    modifier = Modifier
                        .fillMaxWidth()
                        .background(MaterialTheme.colorScheme.surfaceContainer)
                        .padding(horizontal = 16.dp, vertical = 8.dp)
                        .semantics { heading() },
                )
            }
            items(contactsForInitial, key = { it.id }, contentType = { "contact" }) { contact ->
                ListItem(
                    headlineContent = { Text(contact.name) },
                    modifier = Modifier.clickable { onContactClick(contact.id) },
                )
            }
        }
    }
}
// grouped = contacts.sortedBy { it.name }.groupBy { it.name.first().uppercaseChar() } (compute in the ViewModel)
```

(`stickyHeader` may still require `@OptIn(ExperimentalFoundationApi::class)` depending on your Compose version.)

### 9.4 Grids: a product catalog

```kotlin
@Immutable
data class Product(
    val id: Long,
    val name: String,
    val priceLabel: String,   // already formatted (e.g. with NumberFormat in the ViewModel)
    @DrawableRes val imageRes: Int,
)

@Composable
fun ProductCard(product: Product, onClick: () -> Unit, modifier: Modifier = Modifier) {
    Card(onClick = onClick, modifier = modifier.fillMaxWidth()) {
        Column {
            Image(
                painter = painterResource(product.imageRes),
                contentDescription = null, // the name below describes the item
                contentScale = ContentScale.Crop,
                modifier = Modifier
                    .fillMaxWidth()
                    .aspectRatio(1f),
            )
            Column(Modifier.padding(12.dp)) {
                Text(product.name, style = MaterialTheme.typography.titleSmall, maxLines = 1, overflow = TextOverflow.Ellipsis)
                Text(product.priceLabel, style = MaterialTheme.typography.bodyMedium, color = MaterialTheme.colorScheme.primary)
            }
        }
    }
}

@Composable
fun ProductGrid(
    products: List<Product>,
    onProductClick: (Long) -> Unit,
    modifier: Modifier = Modifier,
) {
    LazyVerticalGrid(
        columns = GridCells.Adaptive(minSize = 160.dp), // as many 160dp+ columns as fit; Fixed(2) for exactly 2
        modifier = modifier.fillMaxSize(),
        contentPadding = PaddingValues(12.dp),
        horizontalArrangement = Arrangement.spacedBy(12.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp),
    ) {
        item(span = { GridItemSpan(maxLineSpan) }, contentType = "header") {
            Text("Catalog", style = MaterialTheme.typography.titleLarge)
        }
        items(products, key = { it.id }, contentType = { "product" }) { product ->
            ProductCard(product = product, onClick = { onProductClick(product.id) })
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun ProductGridPreview() {
    AppTheme {
        ProductGrid(
            products = List(6) { Product(it.toLong(), "Item $it", "€${20 + it}.00", R.drawable.product_placeholder) },
            onProductClick = {},
        )
    }
}
```

`GridCells.Adaptive` adapts to phones, foldables and tablets automatically; prefer it over `Fixed(2)` unless the design requires an exact column count.

### 9.5 Staggered grid

```kotlin
@Composable
fun PhotoWall(photos: List<Photo>, onPhotoClick: (String) -> Unit) {
    LazyVerticalStaggeredGrid(
        columns = StaggeredGridCells.Adaptive(150.dp),
        contentPadding = PaddingValues(8.dp),
        horizontalArrangement = Arrangement.spacedBy(8.dp),
        verticalItemSpacing = 8.dp,
        modifier = Modifier.fillMaxSize(),
    ) {
        items(photos, key = { it.id }) { photo ->
            AsyncImage(
                model = photo.url,
                contentDescription = photo.description,
                contentScale = ContentScale.Crop,
                modifier = Modifier
                    .fillMaxWidth()
                    .aspectRatio(photo.width.toFloat() / photo.height) // known size -> no layout jumps
                    .clip(RoundedCornerShape(8.dp))
                    .clickable { onPhotoClick(photo.id) },
            )
        }
    }
}
```

Use `StaggeredGridItemSpan.FullLine` for a full-width item.

### 9.6 Scroll state

```kotlin
val listState = rememberLazyListState()
val scope = rememberCoroutineScope()

// Derived value: recomposes only when the boolean flips, not on every scroll pixel
val showScrollToTop by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 0 }
}

Box {
    LazyColumn(state = listState) { /* items */ }
    AnimatedVisibility(visible = showScrollToTop, modifier = Modifier.align(Alignment.BottomEnd).padding(16.dp)) {
        SmallFloatingActionButton(onClick = { scope.launch { listState.animateScrollToItem(0) } }) {
            Icon(Icons.Default.KeyboardArrowUp, contentDescription = "Scroll to top")
        }
    }
}
```

`derivedStateOf` is explained in [Compose state](03-compose-state.md).

### 9.7 Pagination / infinite scroll with a loading footer

Correct pattern:

1. The **ViewModel** owns the list, the loading flag and the "end reached" flag, and guards against concurrent loads.
2. The **UI** observes the scroll position through `derivedStateOf` (so it does not react to every pixel) and calls `onLoadMore()` when the end is near.
3. A footer item shows a progress indicator (or an error with retry).

```kotlin
// ---------- ViewModel ----------
data class CatalogUiState(
    val products: List<Product> = emptyList(),
    val isLoadingMore: Boolean = false,
    val endReached: Boolean = false,
    val loadError: String? = null,
)

@HiltViewModel
class CatalogViewModel @Inject constructor(
    private val repository: ProductRepository,
) : ViewModel() {

    private val _uiState = MutableStateFlow(CatalogUiState())
    val uiState: StateFlow<CatalogUiState> = _uiState.asStateFlow()

    private var nextPage = 0
    private var loadJob: Job? = null

    init { loadMore() }

    fun loadMore() {
        val state = _uiState.value
        if (loadJob?.isActive == true || state.endReached) return   // no concurrent or useless loads

        loadJob = viewModelScope.launch {
            _uiState.update { it.copy(isLoadingMore = true, loadError = null) }
            try {
                val page = repository.getProducts(page = nextPage, pageSize = PAGE_SIZE)
                nextPage++
                _uiState.update {
                    it.copy(
                        products = it.products + page,
                        isLoadingMore = false,
                        endReached = page.size < PAGE_SIZE,
                    )
                }
            } catch (e: IOException) {
                _uiState.update { it.copy(isLoadingMore = false, loadError = "Couldn't load more products") }
            }
        }
    }

    private companion object { const val PAGE_SIZE = 20 }
}

// ---------- UI ----------
@Composable
fun CatalogRoute(onProductClick: (Long) -> Unit, viewModel: CatalogViewModel = hiltViewModel()) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()
    PaginatedProductGrid(
        state = state,
        onLoadMore = viewModel::loadMore,
        onProductClick = onProductClick,
    )
}

@Composable
fun PaginatedProductGrid(
    state: CatalogUiState,
    onLoadMore: () -> Unit,
    onProductClick: (Long) -> Unit,
    modifier: Modifier = Modifier,
    loadMoreThreshold: Int = 6,
) {
    val gridState = rememberLazyGridState()

    // true when the last visible item is within `loadMoreThreshold` items from the end
    val shouldLoadMore by remember {
        derivedStateOf {
            val layoutInfo = gridState.layoutInfo
            val lastVisible = layoutInfo.visibleItemsInfo.lastOrNull()?.index ?: return@derivedStateOf false
            lastVisible >= layoutInfo.totalItemsCount - 1 - loadMoreThreshold
        }
    }
    val currentOnLoadMore by rememberUpdatedState(onLoadMore)

    // Re-runs when any key changes: e.g. after a page loads and we are still near the end, load again
    LaunchedEffect(shouldLoadMore, state.isLoadingMore, state.endReached, state.loadError) {
        if (shouldLoadMore && !state.isLoadingMore && !state.endReached && state.loadError == null) {
            currentOnLoadMore()
        }
    }

    LazyVerticalGrid(
        columns = GridCells.Adaptive(160.dp),
        state = gridState,
        contentPadding = PaddingValues(12.dp),
        horizontalArrangement = Arrangement.spacedBy(12.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp),
        modifier = modifier.fillMaxSize(),
    ) {
        items(state.products, key = { it.id }, contentType = { "product" }) { product ->
            ProductCard(product = product, onClick = { onProductClick(product.id) })
        }

        when {
            state.isLoadingMore -> item(key = "loading", span = { GridItemSpan(maxLineSpan) }, contentType = "footer") {
                Box(Modifier.fillMaxWidth().padding(24.dp), contentAlignment = Alignment.Center) {
                    CircularProgressIndicator()
                }
            }
            state.loadError != null -> item(key = "error", span = { GridItemSpan(maxLineSpan) }, contentType = "footer") {
                Column(Modifier.fillMaxWidth().padding(24.dp), horizontalAlignment = Alignment.CenterHorizontally) {
                    Text(state.loadError, color = MaterialTheme.colorScheme.error)
                    TextButton(onClick = onLoadMore) { Text("Retry") }
                }
            }
        }
    }
}
```

Why this shape:

- `derivedStateOf` turns a value that changes every scroll frame (`layoutInfo`) into one that changes rarely (a Boolean).
- `rememberUpdatedState` lets the long-lived effect always call the latest `onLoadMore` (see [side effects](04-compose-side-effects.md)).
- The ViewModel's `loadJob` guard makes duplicate calls harmless, which keeps the UI logic simple.
- `GridItemSpan(maxLineSpan)` makes the footer full-width whatever the column count.

For large server-backed or database-backed lists, consider **Paging 3** (`androidx.paging`), which handles page keys, retries, refresh and Room/network integration; in Compose you collect it with `collectAsLazyPagingItems()`. See [networking](10-networking-retrofit.md) and [Room](09-room.md).

---

## 10. Theming with Material 3

### 10.1 The three theme systems

`MaterialTheme` provides three systems to everything below it:

| System        | Access                              | Contains                                                       |
| ------------- | ----------------------------------- | -------------------------------------------------------------- |
| `ColorScheme` | `MaterialTheme.colorScheme.primary` | `primary/onPrimary`, `primaryContainer/onPrimaryContainer`, `secondary*`, `tertiary*`, `error*`, `background`, `surface`, `surfaceVariant`, `surfaceContainer{Lowest..Highest}`, `outline`, `outlineVariant`, ... |
| `Typography`  | `MaterialTheme.typography.titleLarge` | 15 styles: `display/headline/title/body/label` x `Large/Medium/Small` |
| `Shapes`      | `MaterialTheme.shapes.medium`       | `extraSmall`, `small`, `medium`, `large`, `extraLarge`          |

Always use the `on*` colour that pairs with a container (`onPrimary` on `primary`, `onSurfaceVariant` for secondary text on `surface`). Material components do this automatically, and `Surface(color = X)` sets `LocalContentColor` to the matching `onX` for its children.

### 10.2 Theme.kt

Generate a full light/dark scheme with the Material Theme Builder (it exports `Color.kt`/`Theme.kt`) instead of defining only 3 colours: a partially specified scheme mixes your colours with the default purple baseline.

```kotlin
// ui/theme/Color.kt (excerpt, normally generated)
val PrimaryLight = Color(0xFF006C4F)
val OnPrimaryLight = Color(0xFFFFFFFF)
val PrimaryContainerLight = Color(0xFF89F8CC)
val SecondaryLight = Color(0xFF4C6358)
val BackgroundLight = Color(0xFFF5FBF6)
val PrimaryDark = Color(0xFF6CDBB1)
val OnPrimaryDark = Color(0xFF003827)
val PrimaryContainerDark = Color(0xFF00513A)
val SecondaryDark = Color(0xFFB3CCBF)
val BackgroundDark = Color(0xFF0F1512)

// ui/theme/Theme.kt
private val LightColors = lightColorScheme(
    primary = PrimaryLight,
    onPrimary = OnPrimaryLight,
    primaryContainer = PrimaryContainerLight,
    secondary = SecondaryLight,
    background = BackgroundLight,
    // ...the generator fills every role
)

private val DarkColors = darkColorScheme(
    primary = PrimaryDark,
    onPrimary = OnPrimaryDark,
    primaryContainer = PrimaryContainerDark,
    secondary = SecondaryDark,
    background = BackgroundDark,
)

@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,   // Material You, Android 12+
    content: @Composable () -> Unit,
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
        }
        darkTheme -> DarkColors
        else -> LightColors
    }

    MaterialTheme(
        colorScheme = colorScheme,
        typography = AppTypography,
        shapes = AppShapes,
        content = content,
    )
}
```

- **Dynamic colour** derives the scheme from the user's wallpaper on Android 12+ (API 31, `Build.VERSION_CODES.S`). It must be guarded by an SDK check. Disable it (`dynamicColor = false`) if brand colours must always win.
- In XML, set the activity theme to a DayNight Material3 theme without action bar (`Theme.Material3.DayNight.NoActionBar`) or a plain platform theme, so the window background and splash screen match before Compose draws.

### 10.3 Typography

```kotlin
// res/font/inter_regular.ttf, inter_medium.ttf, inter_semibold.ttf
val Inter = FontFamily(
    Font(R.font.inter_regular, FontWeight.Normal),
    Font(R.font.inter_medium, FontWeight.Medium),
    Font(R.font.inter_semibold, FontWeight.SemiBold),
)

private val Default = Typography()

// Override only what you need; copy() keeps M3 sizes/line heights
val AppTypography = Typography(
    displayLarge = Default.displayLarge.copy(fontFamily = Inter),
    headlineMedium = Default.headlineMedium.copy(fontFamily = Inter, fontWeight = FontWeight.SemiBold),
    titleLarge = Default.titleLarge.copy(fontFamily = Inter, fontWeight = FontWeight.SemiBold),
    titleMedium = Default.titleMedium.copy(fontFamily = Inter, fontWeight = FontWeight.Medium),
    bodyLarge = Default.bodyLarge.copy(fontFamily = Inter),
    bodyMedium = Default.bodyMedium.copy(fontFamily = Inter),
    labelLarge = Default.labelLarge.copy(fontFamily = Inter, fontWeight = FontWeight.Medium),
)

// Usage
Text("Welcome!", style = MaterialTheme.typography.titleLarge)
```

Downloadable Google Fonts are also possible (`androidx.compose.ui:ui-text-google-fonts`).

### 10.4 Shapes

```kotlin
val AppShapes = Shapes(
    extraSmall = RoundedCornerShape(4.dp),
    small = RoundedCornerShape(8.dp),
    medium = RoundedCornerShape(12.dp),   // cards
    large = RoundedCornerShape(16.dp),    // FABs, sheets (top corners)
    extraLarge = RoundedCornerShape(28.dp), // dialogs
)
```

### 10.5 User-selected theme (light / dark / system)

Store the preference (DataStore, see [Room](09-room.md) for persistence options) and feed it to `AppTheme`:

```kotlin
enum class ThemeMode { System, Light, Dark }

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            val settingsViewModel: SettingsViewModel = hiltViewModel()
            val themeMode by settingsViewModel.themeMode.collectAsStateWithLifecycle()

            val darkTheme = when (themeMode) {
                ThemeMode.System -> isSystemInDarkTheme()
                ThemeMode.Light -> false
                ThemeMode.Dark -> true
            }

            // Keep system bar icon colours in sync with an in-app override
            DisposableEffect(darkTheme) {
                enableEdgeToEdge(
                    statusBarStyle = SystemBarStyle.auto(
                        android.graphics.Color.TRANSPARENT,
                        android.graphics.Color.TRANSPARENT,
                    ) { darkTheme },
                    navigationBarStyle = SystemBarStyle.auto(
                        lightScrim = android.graphics.Color.argb(0xe6, 0xFF, 0xFF, 0xFF),
                        darkScrim = android.graphics.Color.argb(0x80, 0x1b, 0x1b, 0x1b),
                    ) { darkTheme },
                )
                onDispose { }
            }

            AppTheme(darkTheme = darkTheme) { AppRoot() }
        }
    }
}
```

`SettingsViewModel.themeMode` is a `StateFlow<ThemeMode>` built from a DataStore flow with `stateIn(...)` (see [Kotlin Flow](06-kotlin-flow.md)). For the very first frame before the preference loads, either default to `System` or keep the splash screen on screen until it is available.

### 10.6 Custom design tokens

When you need values that are not in Material (spacing scale, brand-specific colours like "success"), provide them through a `CompositionLocal`:

```kotlin
@Immutable
data class ExtendedColors(val success: Color, val onSuccess: Color)

val LocalExtendedColors = staticCompositionLocalOf {
    ExtendedColors(success = Color.Unspecified, onSuccess = Color.Unspecified)
}

// In AppTheme:
// CompositionLocalProvider(LocalExtendedColors provides if (darkTheme) darkExtended else lightExtended) {
//     MaterialTheme(colorScheme = colorScheme, typography = AppTypography, shapes = AppShapes, content = content)
// }

// Usage
val success = LocalExtendedColors.current.success
```

Use `staticCompositionLocalOf` for values that rarely change (theme), `compositionLocalOf` for values that change often. Do not use CompositionLocals to pass ordinary data or callbacks; pass parameters.

---

## 11. Images

### 11.1 Local resources

```kotlin
// Raster or vector drawable
Image(
    painter = painterResource(R.drawable.product_placeholder),
    contentDescription = "Product photo",
    contentScale = ContentScale.Crop,   // Crop, Fit, FillBounds, Inside, FillWidth, ...
    modifier = Modifier.size(120.dp).clip(RoundedCornerShape(8.dp)),
)

// ImageVector icons, tinted with LocalContentColor by default
Icon(Icons.Default.Favorite, contentDescription = "Favourite", tint = MaterialTheme.colorScheme.error)
Icon(painterResource(R.drawable.ic_filter), contentDescription = "Filter")
```

- `contentDescription = null` for purely decorative images (or when adjacent text already says the same); a meaningful, localised description otherwise.
- `Icon` is for small, single-colour, tinted assets; `Image` for everything else.
- Prefer vector drawables for icons; keep large bitmaps in appropriate density buckets or load them with an image library.

### 11.2 Network images with Coil

Coil 3 (`libs.coil.compose` plus a network fetcher such as `libs.coil.network.okhttp`) loads, caches and decodes images off the main thread:

```kotlin
import coil3.compose.AsyncImage

AsyncImage(
    model = product.imageUrl,
    contentDescription = product.name,
    contentScale = ContentScale.Crop,
    placeholder = painterResource(R.drawable.product_placeholder),
    error = painterResource(R.drawable.image_error),
    modifier = Modifier
        .fillMaxWidth()
        .aspectRatio(4f / 3f),           // reserve space: avoids zero-size items and layout jumps
)
```

- Use `ImageRequest.Builder(LocalPlatformContext.current).data(url).crossfade(true).build()` as `model` for more options.
- `SubcomposeAsyncImage` lets you supply composable loading/error slots, but it is slower; avoid it in lists.
- Always size the image (fixed size or `aspectRatio`) so lists do not jump.
- Remember the `INTERNET` permission in the manifest.

---

## 12. Animations

Choose the API by what changes:

| You want to animate                          | Use                                       |
| -------------------------------------------- | ----------------------------------------- |
| A single value when state changes (colour, dp, float) | `animate*AsState`                |
| Appearance / disappearance of content       | `AnimatedVisibility`                      |
| Switching between different content         | `AnimatedContent` (or `Crossfade` for a plain fade) |
| A container's size when its content changes | `Modifier.animateContentSize()`           |
| Several values driven by one state          | `updateTransition`                        |
| Endless animation (pulsing, shimmer)        | `rememberInfiniteTransition`              |
| List item insert/remove/move                | `Modifier.animateItem()` in lazy layouts  |
| Gesture-driven or imperative animation      | `Animatable` in a coroutine (see [side effects](04-compose-side-effects.md)) |
| Elements that move between screens         | Shared element transitions (`SharedTransitionLayout`) |

### 12.1 animate*AsState

```kotlin
@Composable
fun StatusBox(modifier: Modifier = Modifier) {
    var isActive by remember { mutableStateOf(false) }   // must be var: we assign it below
    val backgroundColor by animateColorAsState(
        targetValue = if (isActive) MaterialTheme.colorScheme.primary else MaterialTheme.colorScheme.surfaceVariant,
        label = "statusBackground",
    )
    val size by animateDpAsState(
        targetValue = if (isActive) 120.dp else 80.dp,
        animationSpec = spring(dampingRatio = Spring.DampingRatioMediumBouncy),
        label = "statusSize",
    )

    Box(
        modifier
            .size(size)
            .clip(RoundedCornerShape(16.dp))
            .drawBehind { drawRect(backgroundColor) }   // colour read in draw phase only
            .clickable { isActive = !isActive }
    )
}
```

Variants: `animateFloatAsState`, `animateDpAsState`, `animateColorAsState`, `animateIntAsState`, `animateOffsetAsState`, `animateSizeAsState`, `animateValueAsState`. `animationSpec` options: `spring()` (default, interruptible, natural), `tween(durationMillis, easing = FastOutSlowInEasing)`, `keyframes { }`, `repeatable`, `infiniteRepeatable`. The `label` is shown in Android Studio's animation inspector.

### 12.2 AnimatedVisibility

```kotlin
var visible by rememberSaveable { mutableStateOf(true) }

Column {
    Button(onClick = { visible = !visible }) { Text(if (visible) "Hide" else "Show") }

    AnimatedVisibility(
        visible = visible,
        enter = fadeIn() + expandVertically(),
        exit = shrinkVertically() + fadeOut(),
    ) {
        Text("Animated content here", modifier = Modifier.padding(16.dp))
    }
}
```

Transitions combine with `+`: `fadeIn/Out`, `slideIn/Out`, `slideInVertically/Horizontally`, `expandIn/shrinkOut`, `expandVertically/shrinkVertically`, `scaleIn/Out`. Inside `Row`/`Column`, the scoped versions default to expanding/shrinking along the right axis. Children can animate individually with `Modifier.animateEnterExit(...)`.

### 12.3 AnimatedContent and Crossfade

```kotlin
var count by rememberSaveable { mutableIntStateOf(0) }

Column(horizontalAlignment = Alignment.CenterHorizontally) {
    AnimatedContent(
        targetState = count,
        transitionSpec = {
            // Slide up when increasing, down when decreasing
            if (targetState > initialState) {
                (slideInVertically { height -> height } + fadeIn()) togetherWith
                    (slideOutVertically { height -> -height } + fadeOut())
            } else {
                (slideInVertically { height -> -height } + fadeIn()) togetherWith
                    (slideOutVertically { height -> height } + fadeOut())
            }.using(SizeTransform(clip = false))
        },
        label = "counter",
    ) { targetCount ->
        // Always use the lambda parameter, not the outer `count`
        Text("Count: $targetCount", style = MaterialTheme.typography.headlineMedium)
    }

    Button(onClick = { count++ }) { Text("Increment") }
}
```

`togetherWith` replaced the older infix `with` (deprecated). Typical use: switching between loading / content / error:

```kotlin
AnimatedContent(targetState = uiState, contentKey = { it::class }, label = "screenState") { state ->
    when (state) {
        is UiState.Loading -> LoadingIndicator()
        is UiState.Success -> ProductList(state.products)
        is UiState.Error -> ErrorMessage(state.message)
    }
}

// Simple fade between screens/tabs
Crossfade(targetState = selectedTab, label = "tabs") { tab ->
    when (tab) {
        Tab.Feed -> FeedTab()
        Tab.Saved -> SavedTab()
    }
}
```

`contentKey = { it::class }` makes `AnimatedContent` animate only when the *kind* of state changes, not on every data update inside `Success`.

### 12.4 updateTransition

Animate several properties from one target state, kept in sync:

```kotlin
@Composable
fun SelectableTile(selected: Boolean, onClick: () -> Unit, modifier: Modifier = Modifier) {
    val transition = updateTransition(targetState = selected, label = "tileSelection")

    val size by transition.animateDp(label = "size") { isSelected -> if (isSelected) 150.dp else 80.dp }
    val color by transition.animateColor(label = "color") { isSelected ->
        if (isSelected) MaterialTheme.colorScheme.primary else MaterialTheme.colorScheme.outline
    }
    val corner by transition.animateDp(label = "corner") { isSelected -> if (isSelected) 24.dp else 8.dp }

    Box(
        modifier
            .size(size)
            .clip(RoundedCornerShape(corner))
            .background(color)
            .toggleable(value = selected, role = Role.Checkbox, onValueChange = { onClick() })
    )
}
```

### 12.5 Expandable card (animateContentSize + rotation)

A fixed animated height plus `AnimatedVisibility` would animate twice and clip content when text wraps differently. Let the content define the size and animate size changes instead:

```kotlin
@Composable
fun ExpandableProductCard(
    name: String,
    priceLabel: String,
    description: String,
    @DrawableRes imageRes: Int,
    onAddToCart: () -> Unit,
    modifier: Modifier = Modifier,
) {
    var expanded by rememberSaveable { mutableStateOf(false) }
    val arrowRotation by animateFloatAsState(if (expanded) 180f else 0f, label = "arrow")

    Card(
        onClick = { expanded = !expanded },
        modifier = modifier
            .fillMaxWidth()
            .animateContentSize()                     // smooth height change
            .semantics { stateDescription = if (expanded) "Expanded" else "Collapsed" },
    ) {
        Column(Modifier.padding(12.dp)) {
            Row(verticalAlignment = Alignment.CenterVertically) {
                Image(
                    painter = painterResource(imageRes),
                    contentDescription = null,
                    contentScale = ContentScale.Crop,
                    modifier = Modifier.size(64.dp).clip(RoundedCornerShape(8.dp)),
                )
                Spacer(Modifier.width(12.dp))
                Column(Modifier.weight(1f)) {
                    Text(name, style = MaterialTheme.typography.titleMedium)
                    Text(priceLabel, color = MaterialTheme.colorScheme.onSurfaceVariant)
                }
                Icon(
                    Icons.Default.KeyboardArrowDown,
                    contentDescription = null,             // state is announced via stateDescription
                    modifier = Modifier.graphicsLayer { rotationZ = arrowRotation },
                )
            }
            if (expanded) {
                Spacer(Modifier.height(12.dp))
                Text(description, style = MaterialTheme.typography.bodyMedium)
                Spacer(Modifier.height(12.dp))
                Button(onClick = onAddToCart) { Text("Add to cart") }
            }
        }
    }
}
```

In a list, hoist the expanded IDs to the screen or ViewModel (`Set<Long>`) if expansion must survive item recycling beyond `rememberSaveable`, or must be controlled ("only one expanded at a time").

### 12.6 Infinite transition

```kotlin
@Composable
fun PulsingDot(modifier: Modifier = Modifier) {
    val infinite = rememberInfiniteTransition(label = "pulse")
    val alpha by infinite.animateFloat(
        initialValue = 0.3f,
        targetValue = 1f,
        animationSpec = infiniteRepeatable(tween(800), RepeatMode.Reverse),
        label = "alpha",
    )
    Box(
        modifier
            .size(12.dp)
            .graphicsLayer { this.alpha = alpha }
            .background(MaterialTheme.colorScheme.primary, CircleShape)
    )
}
```

Respect the user's "Remove animations" setting for non-essential motion; Compose's animation APIs already honour the system animator duration scale.

---

## 13. Accessibility basics

Compose builds an accessibility tree (the **semantics tree**) from your UI. Most Material components produce correct semantics automatically; your job is mostly to provide good labels and grouping.

Checklist:

- **Content descriptions**: every meaningful `Image`/`Icon` gets a localised `contentDescription`; decorative ones get `null`. Icon-only buttons must describe the *action* ("Add note", not "Plus icon").
- **Touch targets**: at least 48x48dp. Material components enforce this (`minimumInteractiveComponentSize()`); custom clickable elements need `Modifier.sizeIn(minWidth = 48.dp, minHeight = 48.dp)` or padding inside the clickable.
- **Grouping**: make a list row one focusable element with `Modifier.semantics(mergeDescendants = true) {}` or simply by making the row `clickable`/`toggleable` (those merge descendants).
- **Headings**: `Modifier.semantics { heading() }` on section titles so screen reader users can jump between them.
- **State**: `stateDescription` for custom toggles/expanders; `Role` (`Role.Button`, `Role.Switch`, `Role.Checkbox`, `Role.Tab`) on custom clickables.
- **Custom actions**: for swipe-to-delete or long-press menus, expose `customActions` so they are reachable without gestures.
- **Text scaling**: use `sp` for text, avoid fixed heights on text containers, test with `@PreviewFontScale` and 200% font size.
- **Colour**: do not convey meaning by colour alone; theme colours from the Material builder meet contrast guidelines.
- **Traversal order**: if visual order differs from logical order, use `isTraversalGroup` / `traversalIndex`.

```kotlin
@Composable
fun MessageRow(message: MessageUi, onOpen: () -> Unit, onArchive: () -> Unit, modifier: Modifier = Modifier) {
    Row(
        modifier = modifier
            .fillMaxWidth()
            .clickable(onClickLabel = "Open message", onClick = onOpen) // merges children into one node
            .semantics {
                customActions = listOf(
                    CustomAccessibilityAction(label = "Archive") { onArchive(); true }
                )
            }
            .padding(16.dp),
    ) {
        Column(Modifier.weight(1f)) {
            Text(message.sender, style = MaterialTheme.typography.titleSmall)
            Text(message.preview, maxLines = 1, overflow = TextOverflow.Ellipsis)
        }
        if (message.unread) {
            Badge(Modifier.semantics { contentDescription = "Unread" })
        }
    }
}

// Replace the children's semantics entirely with one summary (e.g. a rating widget)
Row(Modifier.clearAndSetSemantics { contentDescription = "Rated 4 out of 5 stars" }) {
    repeat(5) { index ->
        Icon(if (index < 4) Icons.Filled.Star else Icons.Outlined.StarOutline, contentDescription = null)
    }
}
```

Test with TalkBack and Switch Access, and run the Accessibility Scanner app. Compose UI tests use the same semantics tree (`onNodeWithContentDescription`, `onNodeWithText`), so accessible UIs are also easier to test.

---

## 14. Performance basics

Always judge performance on a **release build** (R8 enabled, not debuggable) with a **Baseline Profile**; debug builds of Compose are much slower and misleading. Use Android Studio's Layout Inspector (recomposition and skip counts) and the compiler reports from [section 2.5](#25-strong-skipping-mode-default) to find hot spots.

### 14.1 Do less in composition

- Move expensive work (sorting, filtering, formatting, mapping) to the ViewModel, or at least into `remember(keys) { }`.
- Set `key` and `contentType` in lazy layouts.
- Do not create objects you could hoist out of the function (e.g. `Regex`, formatters) on every recomposition.

### 14.2 Defer state reads to later phases

If a value changes every frame (scroll offset, animation value), read it as late as possible:

```kotlin
// Bad: reads scroll in composition -> the whole composable recomposes every frame
@Composable
fun CollapsingHeaderBad(scrollState: ScrollState) {
    Image(
        painter = painterResource(R.drawable.header),
        contentDescription = null,
        modifier = Modifier.offset(y = (-scrollState.value / 2).dp),
    )
}

// Good: lambda modifier -> read happens in the layout/draw phase, no recomposition
@Composable
fun CollapsingHeader(scrollProvider: () -> Int) {
    Image(
        painter = painterResource(R.drawable.header),
        contentDescription = null,
        modifier = Modifier
            .offset { IntOffset(x = 0, y = -scrollProvider() / 2) }   // layout phase
            .graphicsLayer { alpha = 1f - (scrollProvider() / 600f).coerceIn(0f, 1f) }, // draw phase
    )
}

// Caller
val scrollState = rememberScrollState()
CollapsingHeader(scrollProvider = { scrollState.value })
```

Lambda-based modifiers to prefer for fast-changing values:

| Instead of                  | Use                                      |
| --------------------------- | ---------------------------------------- |
| `Modifier.offset(x, y)`     | `Modifier.offset { IntOffset(...) }`     |
| `Modifier.alpha(a)`, `rotate`, `scale` | `Modifier.graphicsLayer { alpha = ...; rotationZ = ...; scaleX = ... }` |
| `Modifier.background(animatedColor)` | `Modifier.drawBehind { drawRect(animatedColor) }` |

Passing a **lambda** (`() -> Int`) instead of a value down the tree also defers the read to the child that actually needs it.

### 14.3 Limit how often derived values change

When a fast-changing state feeds a slow-changing decision (e.g. "show the scroll-to-top button"), wrap it in `derivedStateOf`, as in [section 9.6](#96-scroll-state). Details and when *not* to use it: [Compose state](03-compose-state.md).

### 14.4 Avoid backwards writes

Never write to a state that was already read in the same composition (e.g. `count++` in the function body after displaying `count`). It causes an infinite recomposition loop. Write state only in callbacks and effects.

### 14.5 Stability, briefly

With strong skipping, the main remaining cause of unnecessary recomposition is passing **new instances** of unstable types (lists created during composition, new data class copies with identical content from a non-`distinctUntilChanged` flow). Fix at the source; reach for `@Immutable`/stability config when reports show it matters.

---

## 15. Common pitfalls

- **Side effects in the composable body** (network calls, logging, `viewModel.load()` on every recomposition). Use `LaunchedEffect`/ViewModel `init`, see [side effects](04-compose-side-effects.md).
- **Calling `LaunchedEffect` from a callback** (e.g. inside `onClick` or `onLoadMore`): it is a composable and does not compile there. Use `rememberCoroutineScope().launch { }` in callbacks, or let the ViewModel do the work.
- **Ignoring Scaffold `innerPadding`** or applying it twice with nested Scaffolds.
- **Not handling insets** after targeting SDK 35: buttons hidden behind the navigation bar, text under the status bar, fields under the keyboard (missing `imePadding`/`adjustResize`).
- **`modifier` parameter applied to the wrong node**, or a new `Modifier` created at the root ignoring the caller's.
- **Wrong modifier order** (padding vs background vs clickable vs clip).
- **Lazy lists without keys**: state jumps between items after inserts/removals.
- **Nesting same-direction scrollables** (`LazyColumn` inside `verticalScroll`).
- **`val` with a state you later assign** (`val x by remember { mutableStateOf(...) }` then `x = ...`): does not compile; use `var`.
- **Using the outer state inside `AnimatedContent`/`Crossfade` content** instead of the lambda parameter: the exiting content then shows the new value.
- **Infinite-scroll triggers from `snapshotFlow { layoutInfo }`** without `derivedStateOf`/`distinctUntilChanged` and without a loading guard: `onLoadMore` fires many times per scroll.
- **Hardcoded colours** (`Color.Red`, `Color.Gray`): break dark mode and dynamic colour. Use `colorScheme` roles.
- **Mixing Material 2 and Material 3** imports (`androidx.compose.material.*` vs `material3`).
- **Async text field updates** (debounced or round-trip through a coroutine before updating the value): cursor jumps, lost characters.
- **Judging performance in debug builds.**
- **Annotating mutable classes `@Immutable`/`@Stable`**: the UI silently stops updating.

---

## 16. Cheat sheet

```kotlin
// Activity
enableEdgeToEdge(); setContent { AppTheme { AppRoot() } }

// Composable signature
@Composable fun Thing(data: Data, onEvent: () -> Unit, modifier: Modifier = Modifier, content: @Composable () -> Unit = {})

// Layouts
Column(verticalArrangement = Arrangement.spacedBy(8.dp), horizontalAlignment = Alignment.CenterHorizontally) { }
Row(verticalAlignment = Alignment.CenterVertically) { Text("a", Modifier.weight(1f)); Icon(...) }
Box(contentAlignment = Alignment.Center) { }
Column(Modifier.verticalScroll(rememberScrollState())) { }

// Modifier order: outer -> inner
modifier.size(48.dp).clip(CircleShape).background(color).clickable { }.padding(8.dp)

// Scaffold
Scaffold(topBar = { TopAppBar(title = { Text("T") }) }) { innerPadding -> LazyColumn(contentPadding = innerPadding) { } }

// Insets
Modifier.safeDrawingPadding() / .systemBarsPadding() / .imePadding() / .windowInsetsPadding(WindowInsets.statusBars)

// Lists
LazyColumn { items(list, key = { it.id }, contentType = { "row" }) { Row(it, Modifier.animateItem()) } }
LazyVerticalGrid(GridCells.Adaptive(160.dp)) { item(span = { GridItemSpan(maxLineSpan) }) { Header() } }
LazyVerticalStaggeredGrid(StaggeredGridCells.Fixed(2), verticalItemSpacing = 8.dp) { }
stickyHeader { Header() }

// Text field
OutlinedTextField(value, onValueChange, label = { Text("L") }, isError = err != null,
    supportingText = { err?.let { Text(it) } }, singleLine = true,
    keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Email, imeAction = ImeAction.Next))

// Theme access
MaterialTheme.colorScheme.primary / .typography.titleLarge / .shapes.medium

// Images
Image(painterResource(R.drawable.x), contentDescription = null, contentScale = ContentScale.Crop)
AsyncImage(model = url, contentDescription = "...", modifier = Modifier.aspectRatio(1f))

// Animations
val c by animateColorAsState(target, label = "c")
AnimatedVisibility(visible) { }
AnimatedContent(state, transitionSpec = { fadeIn() togetherWith fadeOut() }) { s -> }
Crossfade(tab) { t -> }
Modifier.animateContentSize()

// Accessibility
Modifier.semantics { heading() } / .semantics(mergeDescendants = true) {} / .clearAndSetSemantics { contentDescription = "..." }
Modifier.toggleable(value, role = Role.Switch, onValueChange = ...)

// Performance
Modifier.offset { IntOffset(0, y()) }.graphicsLayer { alpha = a() }
val show by remember { derivedStateOf { listState.firstVisibleItemIndex > 0 } }
```

> **Legacy you will still see**
> - `kotlinOptions { kotlinCompilerExtensionVersion = ... }` / `composeOptions` blocks: replaced by the Compose Compiler Gradle plugin with Kotlin 2.x.
> - `androidx.compose.material.*` (Material 2): `BottomNavigation`, `BottomNavigationItem`, `TopAppBar` from M2, `Scaffold(scaffoldState = ...)`, `Divider` (now `HorizontalDivider`).
> - Accompanist libraries: `systemuicontroller` (use `enableEdgeToEdge`), `insets` (built into foundation), `pager` (use `HorizontalPager`), `flowlayout` (use `FlowRow`), `navigation-animation` (built into Navigation Compose), `swiperefresh` (use `PullToRefreshBox`).
> - `AnimatedContent` with the infix `with` (now `togetherWith`); `Modifier.animateItemPlacement()` (now `animateItem()`).
> - `collectAsState()` for ViewModel flows on Android (prefer `collectAsStateWithLifecycle()`), `LiveData.observeAsState()`.
> - "Strong skipping is experimental / opt in": it is the default since Kotlin 2.0.20.
> - `Modifier.composed { }` for custom modifiers (use `Modifier.Node`).
> - Coil 2 (`coil.compose.AsyncImage`, package `io.coil-kt`): Coil 3 uses the `coil3` package.

---

## 17. Official references

- Thinking in Compose: https://developer.android.com/develop/ui/compose/mental-model
- Lifecycle of composables: https://developer.android.com/develop/ui/compose/lifecycle
- Compose phases: https://developer.android.com/develop/ui/compose/phases
- Stability and strong skipping: https://developer.android.com/develop/ui/compose/performance/stability and https://developer.android.com/develop/ui/compose/performance/stability/strongskipping
- API guidelines for components: https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-component-api-guidelines.md
- Previews: https://developer.android.com/develop/ui/compose/tooling/previews
- Layouts basics: https://developer.android.com/develop/ui/compose/layouts/basics
- Custom layouts: https://developer.android.com/develop/ui/compose/layouts/custom
- Modifiers: https://developer.android.com/develop/ui/compose/modifiers
- Edge-to-edge and insets: https://developer.android.com/develop/ui/compose/system/insets
- Material 3 in Compose: https://developer.android.com/develop/ui/compose/designsystems/material3
- Material 3 components: https://m3.material.io/components
- Material Theme Builder: https://material-foundation.github.io/material-theme-builder/
- Text fields: https://developer.android.com/develop/ui/compose/text/user-input
- Lists and grids: https://developer.android.com/develop/ui/compose/lists
- Animations: https://developer.android.com/develop/ui/compose/animation/introduction
- Accessibility: https://developer.android.com/develop/ui/compose/accessibility
- Performance best practices: https://developer.android.com/develop/ui/compose/performance/bestpractices
- Coil: https://coil-kt.github.io/coil/compose/
