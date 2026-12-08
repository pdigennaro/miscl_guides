# Android Project Setup (Compose + Hilt + Room + Retrofit)

The starting point for a new Android app: Gradle layout, a version catalog that every other guide in this folder refers to (`libs.…` aliases), plugin configuration, package structure and the first files to write.
Read this first when you create a project. Then go to [Compose fundamentals](02-compose-fundamentals.md).

## Table of Contents

1. [Creating the project](#1-creating-the-project)
2. [Gradle file layout](#2-gradle-file-layout)
3. [The version catalog](#3-the-version-catalog-gradlelibsversionstoml)
4. [Root and settings scripts](#4-root-and-settings-scripts)
5. [App module build script](#5-app-module-build-script)
6. [Manifest, Application and MainActivity](#6-manifest-application-and-mainactivity)
7. [Package structure](#7-package-structure)
8. [Architecture in one page](#8-architecture-in-one-page)
9. [Build types, flavors and secrets](#9-build-types-flavors-and-secrets)
10. [Multi-module projects](#10-multi-module-projects)
11. [Code quality and tooling](#11-code-quality-and-tooling)
12. [Keeping dependencies up to date](#12-keeping-dependencies-up-to-date)
13. [Common pitfalls](#13-common-pitfalls)
14. [Cheat sheet](#14-cheat-sheet)
15. [Official references](#15-official-references)

---

## 1. Creating the project

In Android Studio: **New Project → Empty Activity** (the Compose template). Choose:

| Setting | Recommendation |
|---|---|
| Language | Kotlin |
| Build configuration language | Kotlin DSL (`build.gradle.kts`) + version catalog |
| Minimum SDK | 26 (Android 8.0) covers almost all active devices and avoids many compat paths; 24 if you must reach older devices |
| Package name | Reverse domain, e.g. `com.example.notes`; it becomes `namespace` and the default `applicationId` |

The template already generates a version catalog, the Compose compiler plugin and a Material 3 theme. The rest of this guide shows what a complete, production-ready configuration looks like once you add Hilt, Room, Retrofit, Navigation and testing.

## 2. Gradle file layout

```
my-app/
├── settings.gradle.kts         # repositories, included modules
├── build.gradle.kts            # root: declares plugins with `apply false`
├── gradle.properties           # JVM args, AndroidX flags
├── gradle/
│   ├── libs.versions.toml      # version catalog (single source of versions)
│   └── wrapper/gradle-wrapper.properties
└── app/
    ├── build.gradle.kts        # the application module
    ├── proguard-rules.pro
    ├── schemas/                # exported Room schemas (commit these)
    └── src/
        ├── main/  (java/, res/, AndroidManifest.xml)
        ├── test/              # JVM unit tests
        └── androidTest/       # instrumented tests (device/emulator)
```

## 3. The version catalog (`gradle/libs.versions.toml`)

Every guide in this folder uses these aliases. **The version numbers below are a snapshot and will age**: when you create a project, let Android Studio highlight newer versions (it underlines outdated entries in the catalog) or check each library's release page.

```toml
[versions]
agp = "8.13.0"
kotlin = "2.2.21"
ksp = "2.3.0"                     # KSP2: since 2.3.0 its version is no longer tied to Kotlin's
coreKtx = "1.17.0"
activityCompose = "1.11.0"
composeBom = "2025.12.00"
lifecycle = "2.9.4"
navigation = "2.9.5"
hilt = "2.57.2"
androidxHilt = "1.3.0"
room = "2.8.3"
retrofit = "3.0.0"
okhttp = "5.2.1"
kotlinxSerialization = "1.9.0"
coroutines = "1.10.2"
work = "2.11.0"
datastore = "1.1.7"
coil = "3.3.0"
junit = "4.13.2"
androidxJunit = "1.3.0"
espresso = "3.7.0"
turbine = "1.2.1"
mockk = "1.14.6"
constraintlayoutCompose = "1.1.1"
collectionsImmutable = "0.4.0"

[libraries]
# Core / lifecycle
androidx-core-ktx = { module = "androidx.core:core-ktx", version.ref = "coreKtx" }
androidx-activity-compose = { module = "androidx.activity:activity-compose", version.ref = "activityCompose" }
androidx-lifecycle-runtime-ktx = { module = "androidx.lifecycle:lifecycle-runtime-ktx", version.ref = "lifecycle" }
androidx-lifecycle-runtime-compose = { module = "androidx.lifecycle:lifecycle-runtime-compose", version.ref = "lifecycle" }
androidx-lifecycle-viewmodel-compose = { module = "androidx.lifecycle:lifecycle-viewmodel-compose", version.ref = "lifecycle" }
androidx-lifecycle-service = { module = "androidx.lifecycle:lifecycle-service", version.ref = "lifecycle" }
androidx-lifecycle-livedata = { module = "androidx.lifecycle:lifecycle-livedata", version.ref = "lifecycle" }  # legacy interop only

# Compose (versions come from the BOM)
androidx-compose-bom = { module = "androidx.compose:compose-bom", version.ref = "composeBom" }
androidx-compose-ui = { module = "androidx.compose.ui:ui" }
androidx-compose-ui-graphics = { module = "androidx.compose.ui:ui-graphics" }
androidx-compose-ui-tooling = { module = "androidx.compose.ui:ui-tooling" }
androidx-compose-ui-tooling-preview = { module = "androidx.compose.ui:ui-tooling-preview" }
androidx-compose-ui-test-junit4 = { module = "androidx.compose.ui:ui-test-junit4" }
androidx-compose-ui-test-manifest = { module = "androidx.compose.ui:ui-test-manifest" }
androidx-compose-material3 = { module = "androidx.compose.material3:material3" }
androidx-compose-material-icons-extended = { module = "androidx.compose.material:material-icons-extended" }
androidx-constraintlayout-compose = { module = "androidx.constraintlayout:constraintlayout-compose", version.ref = "constraintlayoutCompose" }
kotlinx-collections-immutable = { module = "org.jetbrains.kotlinx:kotlinx-collections-immutable", version.ref = "collectionsImmutable" }

# Navigation
androidx-navigation-compose = { module = "androidx.navigation:navigation-compose", version.ref = "navigation" }
androidx-navigation-testing = { module = "androidx.navigation:navigation-testing", version.ref = "navigation" }

# Hilt
hilt-android = { module = "com.google.dagger:hilt-android", version.ref = "hilt" }
hilt-compiler = { module = "com.google.dagger:hilt-android-compiler", version.ref = "hilt" }
hilt-android-testing = { module = "com.google.dagger:hilt-android-testing", version.ref = "hilt" }
androidx-hilt-lifecycle-viewmodel-compose = { module = "androidx.hilt:hilt-lifecycle-viewmodel-compose", version.ref = "androidxHilt" }
androidx-hilt-navigation-compose = { module = "androidx.hilt:hilt-navigation-compose", version.ref = "androidxHilt" }
androidx-hilt-work = { module = "androidx.hilt:hilt-work", version.ref = "androidxHilt" }
androidx-hilt-compiler = { module = "androidx.hilt:hilt-compiler", version.ref = "androidxHilt" }

# Room
androidx-room-runtime = { module = "androidx.room:room-runtime", version.ref = "room" }
androidx-room-ktx = { module = "androidx.room:room-ktx", version.ref = "room" }
androidx-room-compiler = { module = "androidx.room:room-compiler", version.ref = "room" }
androidx-room-paging = { module = "androidx.room:room-paging", version.ref = "room" }
androidx-room-testing = { module = "androidx.room:room-testing", version.ref = "room" }

# Networking / serialization
retrofit = { module = "com.squareup.retrofit2:retrofit", version.ref = "retrofit" }
retrofit-converter-kotlinx-serialization = { module = "com.squareup.retrofit2:converter-kotlinx-serialization", version.ref = "retrofit" }
okhttp-bom = { module = "com.squareup.okhttp3:okhttp-bom", version.ref = "okhttp" }
okhttp = { module = "com.squareup.okhttp3:okhttp" }                         # versions from the OkHttp BOM
okhttp-logging = { module = "com.squareup.okhttp3:logging-interceptor" }
okhttp-mockwebserver = { module = "com.squareup.okhttp3:mockwebserver3" }
kotlinx-serialization-json = { module = "org.jetbrains.kotlinx:kotlinx-serialization-json", version.ref = "kotlinxSerialization" }

# Coroutines
kotlinx-coroutines-android = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-android", version.ref = "coroutines" }
kotlinx-coroutines-test = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-test", version.ref = "coroutines" }

# Background work / storage / images
androidx-work-runtime-ktx = { module = "androidx.work:work-runtime-ktx", version.ref = "work" }
androidx-work-testing = { module = "androidx.work:work-testing", version.ref = "work" }
androidx-datastore-preferences = { module = "androidx.datastore:datastore-preferences", version.ref = "datastore" }
coil-compose = { module = "io.coil-kt.coil3:coil-compose", version.ref = "coil" }
coil-network-okhttp = { module = "io.coil-kt.coil3:coil-network-okhttp", version.ref = "coil" }

# Testing
junit = { module = "junit:junit", version.ref = "junit" }
androidx-junit = { module = "androidx.test.ext:junit", version.ref = "androidxJunit" }
androidx-espresso-core = { module = "androidx.test.espresso:espresso-core", version.ref = "espresso" }
turbine = { module = "app.cash.turbine:turbine", version.ref = "turbine" }
mockk = { module = "io.mockk:mockk", version.ref = "mockk" }

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
android-library = { id = "com.android.library", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
kotlin-compose = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
kotlin-serialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }
kotlin-parcelize = { id = "org.jetbrains.kotlin.plugin.parcelize", version.ref = "kotlin" }
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
hilt = { id = "com.google.dagger.hilt.android", version.ref = "hilt" }
room = { id = "androidx.room", version.ref = "room" }
```

Why a catalog: one place for versions, type-safe accessors (`libs.androidx.room.runtime`), IDE update hints, and it is shared by all modules of a multi-module build.

Why a BOM for Compose: Compose is many artifacts (`ui`, `foundation`, `material3`, `animation`…) that must be version-aligned. The BOM pins them all; you declare artifacts without versions.

> **Kotlin and the Compose compiler.** Since Kotlin 2.0 the Compose compiler ships with Kotlin and is applied with the `org.jetbrains.kotlin.plugin.compose` plugin, using the same version as Kotlin. The old `composeOptions { kotlinCompilerExtensionVersion = "1.5.x" }` block and the Kotlin/Compose compatibility table are gone.
>
> **AGP 9 and built-in Kotlin.** Recent Android Gradle Plugin releases (9.x) can compile Kotlin themselves, which makes the `org.jetbrains.kotlin.android` plugin unnecessary. If your template doesn't apply `kotlin-android`, that's why; keep the other Kotlin plugins (compose, serialization, parcelize) as they are.

## 4. Root and settings scripts

`settings.gradle.kts`

```kotlin
pluginManagement {
    repositories {
        google {
            content {
                includeGroupByRegex("com\\.android.*")
                includeGroupByRegex("com\\.google.*")
                includeGroupByRegex("androidx.*")
            }
        }
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}

rootProject.name = "Notes"
include(":app")
```

`build.gradle.kts` (root): declare plugins once, apply them in modules.

```kotlin
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.android.library) apply false
    alias(libs.plugins.kotlin.android) apply false
    alias(libs.plugins.kotlin.compose) apply false
    alias(libs.plugins.kotlin.serialization) apply false
    alias(libs.plugins.kotlin.parcelize) apply false
    alias(libs.plugins.ksp) apply false
    alias(libs.plugins.hilt) apply false
    alias(libs.plugins.room) apply false
}
```

`gradle.properties`

```properties
org.gradle.jvmargs=-Xmx4g -Dfile.encoding=UTF-8
org.gradle.caching=true
org.gradle.configuration-cache=true
org.gradle.parallel=true
android.useAndroidX=true
android.nonTransitiveRClass=true
kotlin.code.style=official
```

## 5. App module build script

`app/build.gradle.kts`

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.kotlin.compose)
    alias(libs.plugins.kotlin.serialization)   // @Serializable: nav routes, JSON
    alias(libs.plugins.kotlin.parcelize)       // @Parcelize for rememberSaveable / SavedStateHandle
    alias(libs.plugins.ksp)                    // annotation processing for Hilt + Room
    alias(libs.plugins.hilt)
    alias(libs.plugins.room)
}

android {
    namespace = "com.example.notes"
    compileSdk = 36

    defaultConfig {
        applicationId = "com.example.notes"
        minSdk = 26
        targetSdk = 36
        versionCode = 1
        versionName = "1.0"

        // Needed for Hilt instrumented tests, see 08-hilt.md
        testInstrumentationRunner = "com.example.notes.HiltTestRunner"

        buildConfigField("String", "API_BASE_URL", "\"https://api.example.com/\"")
    }

    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro",
            )
        }
        debug {
            applicationIdSuffix = ".debug"
        }
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }

    buildFeatures {
        compose = true
        buildConfig = true
    }

    testOptions {
        unitTests.isReturnDefaultValues = true
    }
}

kotlin {
    jvmToolchain(17)
}

room {
    // Exported schemas are required for AutoMigrations and migration tests (09-room.md)
    schemaDirectory("$projectDir/schemas")
}

dependencies {
    // Core
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.activity.compose)
    implementation(libs.androidx.lifecycle.runtime.ktx)
    implementation(libs.androidx.lifecycle.runtime.compose)     // collectAsStateWithLifecycle
    implementation(libs.androidx.lifecycle.viewmodel.compose)   // viewModel()
    implementation(libs.kotlinx.coroutines.android)

    // Compose
    implementation(platform(libs.androidx.compose.bom))
    implementation(libs.androidx.compose.ui)
    implementation(libs.androidx.compose.ui.graphics)
    implementation(libs.androidx.compose.ui.tooling.preview)
    implementation(libs.androidx.compose.material3)
    implementation(libs.androidx.compose.material.icons.extended)
    debugImplementation(libs.androidx.compose.ui.tooling)
    debugImplementation(libs.androidx.compose.ui.test.manifest)

    // Navigation
    implementation(libs.androidx.navigation.compose)

    // Hilt
    implementation(libs.hilt.android)
    ksp(libs.hilt.compiler)
    implementation(libs.androidx.hilt.lifecycle.viewmodel.compose)  // hiltViewModel()
    implementation(libs.androidx.hilt.work)
    ksp(libs.androidx.hilt.compiler)

    // Room
    implementation(libs.androidx.room.runtime)
    implementation(libs.androidx.room.ktx)
    ksp(libs.androidx.room.compiler)

    // Networking
    implementation(libs.retrofit)
    implementation(libs.retrofit.converter.kotlinx.serialization)
    implementation(platform(libs.okhttp.bom))   // aligns okhttp + logging-interceptor
    implementation(libs.okhttp)
    implementation(libs.okhttp.logging)
    implementation(libs.kotlinx.serialization.json)

    // Background work, storage, images
    implementation(libs.androidx.work.runtime.ktx)
    implementation(libs.androidx.datastore.preferences)
    implementation(libs.coil.compose)
    implementation(libs.coil.network.okhttp)

    // Unit tests (JVM)
    testImplementation(libs.junit)
    testImplementation(libs.kotlinx.coroutines.test)
    testImplementation(libs.turbine)
    testImplementation(libs.mockk)
    testImplementation(platform(libs.okhttp.bom))
    testImplementation(libs.okhttp.mockwebserver)

    // Instrumented tests
    androidTestImplementation(libs.androidx.junit)
    androidTestImplementation(libs.androidx.espresso.core)
    androidTestImplementation(platform(libs.androidx.compose.bom))
    androidTestImplementation(libs.androidx.compose.ui.test.junit4)
    androidTestImplementation(libs.hilt.android.testing)
    kspAndroidTest(libs.hilt.compiler)
    androidTestImplementation(libs.androidx.room.testing)
    androidTestImplementation(libs.androidx.work.testing)
    androidTestImplementation(libs.androidx.navigation.testing)
}
```

Notes:

- **`compileSdk`/`targetSdk`**: use the latest stable API level. Raising `targetSdk` opts you into new behavior (e.g. edge-to-edge is enforced from 35, foreground-service types from 34); read the behavior-changes page for each level when you bump it. Google Play requires a recent `targetSdk` for updates.
- **KSP, not kapt**: kapt is in maintenance mode and much slower. Hilt and Room both support KSP. If you see `kapt(...)` and `id("kotlin-kapt")` in older projects, that's the legacy setup.
- **Release shrinking**: R8 is on for release. Libraries using reflection (Retrofit interfaces, kotlinx.serialization) ship their own consumer rules; add rules only when a release build breaks.

## 6. Manifest, Application and MainActivity

`AndroidManifest.xml`

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:name=".NotesApplication"
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:enableOnBackInvokedCallback="true"
        android:theme="@style/Theme.Notes">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:windowSoftInputMode="adjustResize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

`enableOnBackInvokedCallback` turns on predictive back animations; `adjustResize` lets the IME insets reach Compose (`Modifier.imePadding()`).

`NotesApplication.kt`

```kotlin
@HiltAndroidApp
class NotesApplication : Application()
```

`MainActivity.kt`: a single activity hosting the whole Compose UI.

```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        enableEdgeToEdge()          // draw behind system bars; handle insets in Compose
        super.onCreate(savedInstanceState)
        setContent {
            NotesTheme {
                NotesNavHost()      // see 07-navigation.md
            }
        }
    }
}
```

For a splash screen, use `androidx.core:core-splashscreen` (`installSplashScreen()` before `super.onCreate`) instead of a dedicated splash activity.

## 7. Package structure

Package **by feature**, then by layer inside each feature. It keeps related code together and maps cleanly to modules later.

```
com.example.notes
├── NotesApplication.kt
├── MainActivity.kt
├── core/
│   ├── data/            # Room database, Retrofit client, shared repositories
│   │   ├── local/       # NotesDatabase, DAOs, entities, converters
│   │   └── remote/      # ApiService, DTOs, interceptors
│   ├── di/              # Hilt modules: Network, Database, Dispatchers, Repositories
│   ├── designsystem/    # theme (Color, Type, Shape), reusable components
│   └── common/          # Result wrappers, extensions, dispatchers qualifiers
├── feature/
│   ├── notelist/
│   │   ├── NoteListScreen.kt      # Route + stateless Screen + previews
│   │   ├── NoteListViewModel.kt
│   │   └── NoteListUiState.kt
│   └── notedetail/
│       └── ...
└── navigation/
    ├── Routes.kt        # @Serializable route types
    └── NotesNavHost.kt
```

Naming conventions used across these guides:

| Kind | Name |
|---|---|
| Screen entry that talks to the ViewModel | `NoteListRoute` |
| Stateless UI (previewable) | `NoteListScreen` |
| ViewModel / state / user actions | `NoteListViewModel`, `NoteListUiState`, `NoteListAction` |
| Repository interface / implementation | `NotesRepository` / `OfflineFirstNotesRepository` |
| Room / network models | `NoteEntity`, `NoteDto`; domain model `Note` |

## 8. Architecture in one page

The recommended app architecture, and where each guide fits:

```
 UI layer                         Data layer
 ┌───────────────────────────┐    ┌──────────────────────────────────────┐
 │ Composables  (02, 03, 04) │    │ Repository (single source of truth)  │
 │   ▲ state      │ events   │    │   ├─ Room DAO          (09)          │
 │   │            ▼          │    │   └─ Retrofit service  (10)          │
 │ ViewModel  (05)           │───▶│ exposes Flow / suspend functions (06)│
 │   StateFlow<UiState>      │◀───│                                      │
 └───────────────────────────┘    └──────────────────────────────────────┘
        Navigation (07)       DI wiring: Hilt (08)     Background: WorkManager / services (11)
```

Rules that hold everywhere:

1. **Unidirectional data flow**: state flows down (ViewModel → UI), events flow up (UI → ViewModel).
2. **Single source of truth**: for persisted data, the database is the truth; the network only refreshes it.
3. **Main-safe data layer**: repositories expose `suspend` functions and `Flow`s that are safe to call from the main thread (they switch dispatchers internally).
4. **Immutable UI state**: the UI renders a `data class` snapshot; it never mutates it.
5. **Inject, don't construct**: classes take dependencies through their constructor; Hilt provides them. Tests pass fakes.
6. An optional **domain layer** (use cases) is worth adding only when logic is reused by several ViewModels or gets complex.

## 9. Build types, flavors and secrets

Different configuration per build:

```kotlin
android {
    buildTypes {
        debug { buildConfigField("Boolean", "LOG_HTTP", "true") }
        release { buildConfigField("Boolean", "LOG_HTTP", "false") }
    }

    flavorDimensions += "environment"
    productFlavors {
        create("staging") {
            dimension = "environment"
            applicationIdSuffix = ".staging"
            buildConfigField("String", "API_BASE_URL", "\"https://staging.api.example.com/\"")
        }
        create("prod") {
            dimension = "environment"
            buildConfigField("String", "API_BASE_URL", "\"https://api.example.com/\"")
        }
    }
}
```

Secrets: keep API keys out of version control by reading them from `local.properties` (git-ignored) or environment variables in CI:

```kotlin
import java.util.Properties

val localProps = Properties().apply {
    val file = rootProject.file("local.properties")
    if (file.exists()) file.inputStream().use { load(it) }
}

android {
    defaultConfig {
        buildConfigField("String", "MAPS_API_KEY", "\"${localProps.getProperty("MAPS_API_KEY", "")}\"")
    }
}
```

Anything compiled into the APK can be extracted. Real secrets belong on your server; the app should only hold keys that are designed to be public and restricted (e.g. by package name and signing certificate).

## 10. Multi-module projects

Start with a single `:app` module organized by packages (section 7). Split into modules when build times grow or teams need boundaries. The common layout (as in Google's *Now in Android* sample):

```
:app                      # Application, MainActivity, NavHost
:feature:notelist         # UI + ViewModel per feature, depends on :core:*
:feature:notedetail
:core:data                # repositories
:core:database            # Room
:core:network             # Retrofit
:core:model               # plain Kotlin models (no Android)
:core:designsystem        # theme, shared components
:core:testing             # fakes, test rules
```

- Features never depend on other features; navigation between them goes through route types exposed by each feature.
- Hilt modules can live in any module; they are picked up when the module is on the `:app` classpath (see [Hilt](08-hilt.md)).
- Repeated build configuration is extracted into **convention plugins** (an included `build-logic` build) instead of copy-pasting `android {}` blocks.

## 11. Code quality and tooling

| Tool | Purpose |
|---|---|
| Android Lint (`./gradlew lint`) | Android-specific issues; Compose lint checks ship with the Compose libraries |
| ktlint or detekt (+ compose rules) | Formatting and Kotlin/Compose style rules |
| Layout Inspector | Recomposition counts and skip counts per composable |
| Compose compiler reports | `composeCompiler { reportsDestination = layout.buildDirectory.dir("compose_compiler") }` shows stability of each class/composable |
| Baseline Profiles | Faster startup and first-frame rendering in release (`androidx.baselineprofile` plugin) |
| LeakCanary (debug only) | Detects memory leaks |
| StrictMode (debug) | Flags disk/network access on the main thread |

Useful Gradle commands:

```bash
./gradlew assembleDebug            # build debug APK
./gradlew installDebug             # build + install on the connected device
./gradlew test                     # JVM unit tests
./gradlew connectedAndroidTest     # instrumented tests on a device/emulator
./gradlew lint                     # lint report in app/build/reports
./gradlew :app:dependencies        # resolved dependency tree
```

## 12. Keeping dependencies up to date

- Android Studio flags newer versions in `libs.versions.toml`; **Tools → AGP Upgrade Assistant** handles Android Gradle Plugin bumps.
- Upgrade Kotlin, the Compose compiler plugin and KSP together; KSP2 versions are now independent of Kotlin, but check its release notes for compatibility.
- Bump the Compose BOM as a single unit and read the Compose release notes for behavior changes.
- When raising `targetSdk`, read the "Behavior changes: apps targeting Android N" page and test foreground services, notifications, permissions and edge-to-edge.

## 13. Common pitfalls

- **Mixing kapt and KSP for the same library** (e.g. `kapt(hilt-compiler)` and `ksp(room-compiler)` is OK, but `kapt` + `ksp` for Hilt is not). Prefer KSP for everything.
- **Forgetting the Compose compiler plugin** on Kotlin 2.x: the build fails with "Starting in Kotlin 2.0, the Compose Compiler Gradle plugin is required".
- **Declaring Compose artifacts with explicit versions** while also using the BOM: the explicit version wins and can misalign libraries.
- **Missing `@HiltAndroidApp` or `android:name` in the manifest**: Hilt crashes at the first injection.
- **Not committing `app/schemas/`**: AutoMigrations and migration tests need the history of schema JSON files.
- **`buildConfig = true` forgotten**: `BuildConfig` isn't generated by default with recent AGP versions.
- **Hard-coding the base URL / secrets in source**: use `buildConfigField` and `local.properties`.
- **Forgetting `enableEdgeToEdge()` handling**: on targetSdk 35+ content draws under the system bars anyway; use `Scaffold`'s `innerPadding` or `WindowInsets` (see [Compose fundamentals](02-compose-fundamentals.md)).

## 14. Cheat sheet

```text
New project checklist
[ ] Empty Activity (Compose) template, Kotlin DSL, minSdk 26
[ ] Version catalog filled (section 3), versions refreshed
[ ] Plugins: android, kotlin(-android), kotlin.compose, serialization, parcelize, ksp, hilt, room
[ ] @HiltAndroidApp Application registered in the manifest
[ ] @AndroidEntryPoint MainActivity with enableEdgeToEdge() + setContent { Theme { NavHost() } }
[ ] Packages: core/{data,di,designsystem,common}, feature/*, navigation/
[ ] room { schemaDirectory("$projectDir/schemas") } and schemas/ committed
[ ] buildConfig = true, API_BASE_URL per build type/flavor, secrets in local.properties
[ ] HiltTestRunner set as testInstrumentationRunner
[ ] Lint + ktlint/detekt in CI; Baseline Profile before release
```

| Need | Add |
|---|---|
| UI | Compose BOM + material3 + activity-compose |
| Observe flows in UI | lifecycle-runtime-compose |
| ViewModel in Compose | lifecycle-viewmodel-compose (+ hilt-lifecycle-viewmodel-compose) |
| Navigation | navigation-compose + kotlin serialization plugin |
| DI | hilt-android + ksp(hilt-android-compiler) + hilt plugin |
| Database | room-runtime + room-ktx + ksp(room-compiler) + room plugin |
| HTTP | retrofit + converter-kotlinx-serialization + okhttp-bom + okhttp + logging-interceptor |
| Background | work-runtime-ktx (+ hilt-work) |
| Key-value settings | datastore-preferences |
| Images | coil-compose + coil-network-okhttp |

## 15. Official references

- Project configuration: https://developer.android.com/build
- Version catalogs: https://developer.android.com/build/migrate-to-catalogs
- Compose compiler Gradle plugin: https://developer.android.com/develop/ui/compose/compiler
- Compose BOM: https://developer.android.com/develop/ui/compose/bom
- KSP: https://kotlinlang.org/docs/ksp-overview.html
- Guide to app architecture: https://developer.android.com/topic/architecture
- Modularization: https://developer.android.com/topic/modularization
- Now in Android (reference app): https://github.com/android/nowinandroid
- Baseline Profiles: https://developer.android.com/topic/performance/baselineprofiles/overview
