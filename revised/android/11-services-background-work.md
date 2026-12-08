# Background Work on Modern Android: Services, WorkManager and Friends

Services are now just one of several tools for running work outside the visible UI, and often not the right one. This guide covers how to pick the right tool. It then goes through each one with current-Android rules (Android 12 to 16): coroutine scopes, started/bound/foreground services, WorkManager, jobs, alarms and broadcast receivers. Every example uses Kotlin, coroutines, Hilt and Compose.

## Table of Contents

1. [The mental model: what "background" means today](#1-the-mental-model-what-background-means-today)
2. [Decision guide: which tool for which job](#2-decision-guide-which-tool-for-which-job)
3. [Coroutine scopes: viewModelScope and an application scope](#3-coroutine-scopes-viewmodelscope-and-an-application-scope)
4. [Service fundamentals](#4-service-fundamentals)
5. [Foreground services done right](#5-foreground-services-done-right)
6. [Notifications and the POST_NOTIFICATIONS permission](#6-notifications-and-the-post_notifications-permission)
7. [Bound services](#7-bound-services)
8. [Worked example: a foreground transfer service end to end](#8-worked-example-a-foreground-transfer-service-end-to-end)
9. [WorkManager in depth](#9-workmanager-in-depth)
10. [Other schedulers: user-initiated jobs, exact alarms, DownloadManager](#10-other-schedulers-user-initiated-jobs-exact-alarms-downloadmanager)
11. [Broadcast receivers](#11-broadcast-receivers)
12. [Doze, App Standby and battery optimizations](#12-doze-app-standby-and-battery-optimizations)
13. [Troubleshooting](#13-troubleshooting)
14. [Legacy you will still see](#14-legacy-you-will-still-see)
15. [Common pitfalls](#15-common-pitfalls)
16. [Cheat sheet](#16-cheat-sheet)
17. [Official references](#17-official-references)

---

## 1. The mental model: what "background" means today

Two separate ideas are often mixed up:

- **Off the main thread**: work that must not block the UI thread, such as disk I/O, network calls or heavy computation. Solve this with **coroutines and dispatchers** (`Dispatchers.IO`, `Dispatchers.Default`). This has nothing to do with services. A `Service` runs its callbacks **on the main thread**.
- **Outside the visible UI**: work that has to continue, or start, when no activity of yours is on screen. Here the OS has a say. Android keeps restricting what an app can do when the user is not looking at it.

The OS decides how long your **process** lives. Your process holds your Activities, ViewModels, singletons and services. Once the user leaves the app, Android can kill the process at any time to reclaim memory. Each component type tells the system something different about how important the process is:

| Process state (simplified) | Typical reason | Kill likelihood |
|---|---|---|
| Foreground | Visible activity, or a foreground service | Very low |
| Visible / perceptible | Foreground service with a notification, bound by a foreground app | Low |
| Service | Started (non-foreground) service | Medium; since Android 8 it gets stopped about a minute after the app leaves the foreground |
| Cached | Nothing running, just kept warm | High |

The restrictions that shape today's choices, roughly in order:

| Android version | Change that matters |
|---|---|
| 6 (API 23) | Doze and App Standby |
| 8 (API 26) | Background execution limits: `startService()` from the background throws `IllegalStateException`. Added `startForegroundService()` |
| 9 (API 28) | App Standby Buckets. `FOREGROUND_SERVICE` permission required |
| 10 (API 29) | `foregroundServiceType` attribute introduced (location, camera, and so on) |
| 12 (API 31) | Apps cannot start foreground services from the background (with exemptions). Exact alarms need `SCHEDULE_EXACT_ALARM`. Expedited WorkManager jobs. Restricted standby bucket |
| 13 (API 33) | `POST_NOTIFICATIONS` runtime permission. Foreground Services Task Manager |
| 14 (API 34) | A foreground service **type is mandatory**, plus a matching `FOREGROUND_SERVICE_*` permission. `shortService` type. User-initiated data transfer jobs. Exact alarms denied by default for most new installs. FGS notifications can be dismissed by the user. Context-registered receivers need an export flag |
| 15 (API 35) | `dataSync` and `mediaProcessing` FGS have a 6-hour daily limit and get an `onTimeout()` callback. `BOOT_COMPLETED` receivers cannot start some FGS types. Stricter `SYSTEM_ALERT_WINDOW` exemption |
| 16 (API 36) | Tighter job runtime quotas, including for jobs that run while the app has a foreground service. Check the behavior-changes page for your target SDK |

The practical takeaway: **pick the most constrained tool that still does the job**. The system manages WorkManager and JobScheduler work for you. A foreground service is a promise to the user, and it comes with paperwork.

---

## 2. Decision guide: which tool for which job

### 2.1 The quick table

| Situation | Use | Why |
|---|---|---|
| Load data for a screen, or save a form when the user taps Save | Coroutine in `viewModelScope` | Lives exactly as long as the screen's data needs it, cancelled automatically |
| Work that must finish even if the user leaves the screen, but only matters while the process is alive (writing a cache, sending analytics, finishing a DB write) | Application `CoroutineScope` (injected singleton) | Survives navigation and config changes. Does not survive process death |
| Must run eventually, even after app exit or reboot (sync, upload logs, periodic refresh, retry on failure) | **WorkManager** | Persistent, guaranteed, constraints, backoff, chaining, survives reboot |
| Must start now, is short, and is important (sending a chat message, applying a purchase) | WorkManager **expedited** work | Starts right away, survives the user leaving, quota-managed |
| User-visible, ongoing, and the user would notice if it stopped: music, navigation, workout tracking, a call, screen recording | **Foreground service** with the matching type | Only tool that keeps running with an ongoing notification |
| Large user-initiated download or upload (backup, big file) on Android 14+ | **User-initiated data transfer job** (JobScheduler) | Purpose-built: not limited by the 6-hour `dataSync` limit, shows a notification, can run long |
| Plain HTTP download of a file to public storage, system-managed | **DownloadManager** | The system handles retries, connectivity and the notification |
| An activity or widget needs a live, two-way API to a running component in **your** process | **Bound service** (LocalBinder) | Method calls plus lifecycle tied to the clients |
| Another **app** calls into yours | Bound service with **Messenger** or **AIDL** | Cross-process IPC |
| Something must happen at an exact wall-clock time (alarm clock, calendar reminder) | **AlarmManager** exact alarm (`setAlarmClock`, `setExactAndAllowWhileIdle`) | Only API that fires exactly, even in Doze. Needs a permission |
| Approximate time is fine ("around 9am every day") | WorkManager periodic or initial-delay work | No special permission, battery friendly |
| React to system events (boot, locale change, package replaced) | Manifest `BroadcastReceiver` that enqueues WorkManager | The receiver has about 10 s; hand work off |
| React to events only while a screen is visible (connectivity, battery) | Context-registered receiver or a callback-to-Flow wrapper | Tied to the UI lifecycle |

### 2.2 As a flowchart

```
Does the work only matter while a screen is showing?
├── yes -> viewModelScope (or LaunchedEffect for pure UI work)
└── no
    Is it fine if it dies with the process (best effort)?
    ├── yes -> application CoroutineScope
    └── no, it must complete
        Does the user need to see it running and expect it to continue right now?
        ├── no  -> WorkManager (expedited if it should start immediately)
        └── yes
            Is it a user-started large data transfer on Android 14+?
            ├── yes -> user-initiated data transfer job
            └── no  -> foreground service with the correct type
                       (media -> Media3 MediaSessionService,
                        location -> FGS type "location",
                        under ~3 minutes -> shortService)
```

### 2.3 Rules of thumb

- **Never use a plain started service for "background work".** Since Android 8 it gets stopped shortly after your app leaves the foreground, so it is not reliable. Use WorkManager.
- **Do not pick a foreground service because it is "the one that doesn't get killed".** Google Play reviews FGS type declarations, and every type has rules. If the user did not start the work and would not miss it, it is not a foreground service.
- **WorkManager can itself run as a foreground service** (`setForeground`). That is often the best of both worlds: persistence and retry from WorkManager, plus the ongoing notification.
- **For media playback, use Media3** (`MediaSessionService`). It handles the foreground state, notification, media session and audio focus for you. Writing a `MediaPlayer` service by hand is a lot of work and easy to get wrong.

---

## 3. Coroutine scopes: viewModelScope and an application scope

Most "background" work in an app is plain coroutine work. Get these two scopes right before reaching for anything else.

### 3.1 viewModelScope: UI-bound work

```kotlin
@HiltViewModel
class ArticlesViewModel @Inject constructor(
    private val repository: ArticleRepository,
) : ViewModel() {

    private val _uiState = MutableStateFlow(ArticlesUiState())
    val uiState: StateFlow<ArticlesUiState> = _uiState.asStateFlow()

    fun refresh() {
        viewModelScope.launch {
            _uiState.update { it.copy(isRefreshing = true) }
            // The repository switches to Dispatchers.IO internally (main-safe API).
            // runCatchingNonCancellation (defined in 05-viewmodel-ui-state.md) rethrows CancellationException
            val result = runCatchingNonCancellation { repository.refresh() }
            _uiState.update {
                it.copy(isRefreshing = false, error = result.exceptionOrNull()?.message)
            }
        }
    }
}
```

The scope is cancelled when the ViewModel is cleared, which happens when the user leaves the screen for good. Rotation does not clear it. See [ViewModel and UI state](05-viewmodel-ui-state.md) and [Kotlin Flow](06-kotlin-flow.md).

### 3.2 An application scope: work that outlives the screen

Some work should keep going when the user presses Back, such as finishing a write or flushing a log, but it does not need to survive process death. Inject a singleton scope with Hilt:

```kotlin
@Qualifier
@Retention(AnnotationRetention.BINARY)
annotation class ApplicationScope

@Module
@InstallIn(SingletonComponent::class)
object CoroutineScopesModule {
    @Provides
    @Singleton
    @ApplicationScope
    fun provideApplicationScope(): CoroutineScope =
        CoroutineScope(SupervisorJob() + Dispatchers.Default)
}

class BookmarkRepository @Inject constructor(
    private val dao: BookmarkDao,
    @ApplicationScope private val externalScope: CoroutineScope,
) {
    // Called from a ViewModel. Keeps running even if the ViewModel is cleared mid-way.
    suspend fun toggleBookmark(id: Long) {
        externalScope.launch { dao.toggle(id) }.join()
    }
}
```

Why `SupervisorJob`: one failing child must not cancel the whole app-wide scope. Add a `CoroutineExceptionHandler` if you want to log uncaught failures. See [Hilt](08-hilt.md) for qualifiers.

**Do not** use `GlobalScope`, and do not create `CoroutineScope(Dispatchers.IO).launch { }` inline. Nothing can cancel or test such a scope.

---

## 4. Service fundamentals

A `Service` is an application component with no UI. The system instantiates it, it runs **on the main thread**, and it keeps your process at a higher priority while it runs. It does not create a thread by itself. You bring your own coroutine scope.

### 4.1 Started vs bound

| | Started service | Bound service |
|---|---|---|
| Started by | `startService()` / `startForegroundService()` | `bindService()` |
| Entry callback | `onStartCommand()` (once per start request) | `onBind()` (once per distinct Intent) |
| Lives until | It calls `stopSelf()` or someone calls `stopService()` | The last client unbinds |
| Talks to caller | Only through Intents in, plus shared state out | Direct method calls through an `IBinder` |
| Typical use today | Foreground service | In-process API for a running service, or IPC for other apps |

A service can be **both** started and bound. A music service, for example, is started so it outlives the UI and bound so the UI can control it. It is destroyed only when it is stopped **and** no clients are bound.

### 4.2 Lifecycle

```
Started:  onCreate() -> onStartCommand() [called again for each start] -> ... -> onDestroy()
Bound:    onCreate() -> onBind() -> ... -> onUnbind() -> [onRebind() if onUnbind returned true] -> onDestroy()
```

| Callback | Called when | Notes |
|---|---|---|
| `onCreate()` | First time the service is created | One-time setup: notification channel, scope, player |
| `onStartCommand(intent, flags, startId)` | Each `startService` / `startForegroundService` | `intent` can be `null` after a `START_STICKY` restart |
| `onBind(intent)` | First client binds with a given Intent | Return the `IBinder`, or `null` if binding is not supported |
| `onUnbind(intent)` | All clients bound with that Intent have unbound | Return `true` to get `onRebind()` later |
| `onRebind(intent)` | New client after `onUnbind` returned `true` | |
| `onTimeout(startId, fgsType)` | API 35+: a time-limited FGS type ran out | Must stop within seconds (see 5.8) |
| `onTaskRemoved(rootIntent)` | User swiped the app from Recents | Good place to stop non-essential work |
| `onDestroy()` | Service is being destroyed | Cancel the scope, release resources |

### 4.3 onStartCommand return values

| Return value | If the process is killed while the service is started... | Use for |
|---|---|---|
| `START_NOT_STICKY` | Not restarted unless there are pending start Intents | Most services. Re-trigger from the app if needed. Safest default |
| `START_STICKY` | Recreated later, `onStartCommand` called with a **null** Intent | Services that hold their own state (a media player waiting for commands) |
| `START_REDELIVER_INTENT` | Recreated, last Intent redelivered (until you `stopSelf(startId)`) | Processing a specific Intent that must be completed |

Notes:

- With `START_STICKY`, **handle `intent == null`**. A restarted foreground service must call `startForeground` again, and the restart can happen while your app is in the background, where the FGS start restrictions apply. For most apps `START_NOT_STICKY`, plus WorkManager for guaranteed work, is the more predictable choice.
- The `flags` argument tells you about redelivery: `START_FLAG_REDELIVERY` or `START_FLAG_RETRY`.
- `stopSelf(startId)` stops the service only if `startId` is the most recent start ID. This prevents stopping a service that has just received a newer request.

### 4.4 Manifest declaration

```xml
<service
    android:name=".sync.ExampleService"
    android:exported="false" />
```

- `android:exported="false"` unless other apps really need to reach it. Since Android 12 `exported` must be explicit for components with intent filters.
- Always start services with an **explicit** Intent (`Intent(context, ExampleService::class.java)`). Implicit Intents for services throw on Android 5+.

### 4.5 A started service with a service-owned scope

```kotlin
class ExampleService : Service() {

    // Service-owned scope: SupervisorJob so one failed task doesn't kill the others,
    // Dispatchers.Default/IO so work is off the main thread.
    private val serviceScope = CoroutineScope(SupervisorJob() + Dispatchers.IO)
    private var workJob: Job? = null

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        when (intent?.action) {
            ACTION_START -> startWork(startId)
            ACTION_STOP -> stopSelf()
            null -> stopSelf(startId) // restarted with no instructions: nothing to do
        }
        return START_NOT_STICKY
    }

    private fun startWork(startId: Int) {
        if (workJob?.isActive == true) return // idempotent: ignore duplicate starts
        workJob = serviceScope.launch {
            try {
                repeat(30) { i ->
                    Log.d(TAG, "Working... step $i")
                    delay(2_000)
                }
            } finally {
                stopSelf(startId)
            }
        }
    }

    override fun onBind(intent: Intent?): IBinder? = null // not bindable

    override fun onDestroy() {
        serviceScope.cancel() // cancel ALL work; the scope cannot be reused afterwards
        super.onDestroy()
    }

    companion object {
        private const val TAG = "ExampleService"
        const val ACTION_START = "com.example.action.START"
        const val ACTION_STOP = "com.example.action.STOP"
    }
}
```

This is a plain started service. It works while your app is in the foreground. If it must keep running after the user leaves the app, it has to be a **foreground** service (section 5) or the work should move to WorkManager (section 9).

You don't need a separate `isRunning` flag: coroutine cancellation does that job. `delay()` is a cancellation point, and `isActive` / `ensureActive()` cover CPU loops. To stop one task, cancel its `Job`. Calling `serviceScope.cancel()` kills the scope for good, so any later `launch` on it silently does nothing.

### 4.6 LifecycleService: lifecycleScope inside a service

`androidx.lifecycle:lifecycle-service` provides `LifecycleService`. It is a `LifecycleOwner`, so you get `lifecycleScope`, which is cancelled automatically in `onDestroy`, and you can collect flows with `repeatOnLifecycle`.

```kotlin
// libs.versions.toml: androidx-lifecycle-service = { module = "androidx.lifecycle:lifecycle-service", version.ref = "lifecycle" }
// build.gradle.kts:    implementation(libs.androidx.lifecycle.service)

class TickerService : LifecycleService() {

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        super.onStartCommand(intent, flags, startId) // REQUIRED: drives the lifecycle
        lifecycleScope.launch(Dispatchers.Default) {
            while (isActive) {
                // ...
                delay(1_000)
            }
        }
        return START_NOT_STICKY
    }

    override fun onBind(intent: Intent): IBinder? {
        super.onBind(intent) // REQUIRED as well
        return null
    }
}
```

`lifecycleScope` defaults to `Dispatchers.Main.immediate`, so pass a dispatcher, or call main-safe suspend functions, for heavy work. With Hilt, annotate the service with `@AndroidEntryPoint` and use field injection (`@Inject lateinit var`). See [Hilt](08-hilt.md).

### 4.7 Stopping a service

- From inside: `stopSelf()` or `stopSelf(startId)`.
- From outside: `context.stopService(Intent(context, X::class.java))`.
- A foreground service should also remove its foreground state: `ServiceCompat.stopForeground(this, ServiceCompat.STOP_FOREGROUND_REMOVE)`. Use `STOP_FOREGROUND_DETACH` to leave the notification behind, for example "Download complete".
- Always stop when the work is done. A foreground service that never stops drains the battery, and the user sees it in the task manager.

---

## 5. Foreground services done right

A foreground service (FGS) is a started service that has called `startForeground()` with a notification. While it runs, the process is treated almost like a foreground app. In exchange, Android requires:

1. A **type** that describes what the service does (mandatory when targeting API 34+).
2. The **permissions** for that type.
3. A **notification**, posted within a time limit after the start.
4. A legitimate **start context**. Since Android 12, you usually cannot start an FGS while the app is in the background.

### 5.1 Choosing a foreground service type

| Type | For | Extra type permission (API 34+) | Other prerequisites |
|---|---|---|---|
| `mediaPlayback` | Audio/video playback continuing in background | `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Prefer Media3 `MediaSessionService` |
| `location` | Navigation, workout tracking, location sharing | `FOREGROUND_SERVICE_LOCATION` | `ACCESS_COARSE_LOCATION` or `ACCESS_FINE_LOCATION` granted |
| `phoneCall` | Ongoing calls (VoIP, telecom) | `FOREGROUND_SERVICE_PHONE_CALL` | Default dialer role, or `MANAGE_OWN_CALLS` |
| `camera` | Camera use in background (video chat) | `FOREGROUND_SERVICE_CAMERA` | `CAMERA` runtime permission |
| `microphone` | Recording or ongoing mic use | `FOREGROUND_SERVICE_MICROPHONE` | `RECORD_AUDIO` runtime permission |
| `connectedDevice` | Talking to BLE, USB, wearables | `FOREGROUND_SERVICE_CONNECTED_DEVICE` | One of the Bluetooth/USB/NFC/network permissions |
| `mediaProjection` | Screen capture/casting | `FOREGROUND_SERVICE_MEDIA_PROJECTION` | User consent through `MediaProjectionManager` first |
| `health` | Fitness/health tracking (not location based) | `FOREGROUND_SERVICE_HEALTH` | Body sensors / activity recognition permissions as relevant |
| `dataSync` | Uploads, downloads, backup, import/export | `FOREGROUND_SERVICE_DATA_SYNC` | 6 h per 24 h on API 35+. Consider WorkManager or UIDT jobs first |
| `mediaProcessing` (API 35+) | Transcoding/processing media | `FOREGROUND_SERVICE_MEDIA_PROCESSING` | 6 h per 24 h |
| `remoteMessaging` | Moving text messages between devices | `FOREGROUND_SERVICE_REMOTE_MESSAGING` | |
| `shortService` (API 34+) | Critical work that must finish, at most about 3 minutes | none (just `FOREGROUND_SERVICE`) | Not sticky. `onTimeout(startId)` called at the limit |
| `specialUse` | Valid use cases no other type covers | `FOREGROUND_SERVICE_SPECIAL_USE` | Declare a `<property>` explaining the use. Play Console review |
| `systemExempted` | System/privileged apps, some VPN and alarm apps | `FOREGROUND_SERVICE_SYSTEM_EXEMPTED` | Restricted |

Every FGS also needs the base `android.permission.FOREGROUND_SERVICE`. These permissions are normal permissions, granted at install. The type's **runtime** prerequisites, such as location or camera, must already be granted **before** you call `startForeground`, or you get a `SecurityException`.

You must also declare the types in the Play Console with a justification. Google Play rejects apps whose declared FGS usage does not match the type.

### 5.2 Manifest

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_DATA_SYNC" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

    <application>
        <service
            android:name=".transfer.TransferService"
            android:exported="false"
            android:foregroundServiceType="dataSync" />

        <!-- A service can declare several types: android:foregroundServiceType="location|camera" -->

        <!-- specialUse requires an explanation for reviewers -->
        <service
            android:name=".special.SpecialService"
            android:exported="false"
            android:foregroundServiceType="specialUse">
            <property
                android:name="android.app.PROPERTY_SPECIAL_USE_FGS_SUBTYPE"
                android:value="Explain here why no other FGS type fits" />
        </service>
    </application>
</manifest>
```

### 5.3 Starting it: startForegroundService, then startForeground in time

The sequence:

1. The caller (activity, ViewModel through an app-context helper, notification action, receiver) calls `ContextCompat.startForegroundService(context, intent)`.
2. The system creates the service and calls `onCreate()`, then `onStartCommand()`.
3. The service **must** call `startForeground()` within a few seconds; the documented limit is 5 seconds after the start request. If it does not, the system stops the service and crashes the app with `ForegroundServiceDidNotStartInTimeException` (API 31+). Older versions show a `RemoteServiceException` or ANR.

Call `startForeground` **first thing** in `onStartCommand`. Do any slow setup after it, not before.

```kotlin
override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
    // 1. Promote to foreground immediately.
    ServiceCompat.startForeground(
        /* service = */ this,
        /* id = */ NOTIFICATION_ID,
        /* notification = */ buildNotification(progress = 0),
        /* foregroundServiceType = */
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC
        } else {
            0 // ignored before API 29
        }
    )
    // 2. Then start the actual work.
    startTransfer()
    return START_NOT_STICKY
}
```

Why `ServiceCompat.startForeground`: the type argument only exists on the platform `startForeground` from API 29. `ServiceCompat` handles the version check internally. The `SDK_INT` check above only exists because the `FOREGROUND_SERVICE_TYPE_*` constants are API 29+. The type you pass must be a **subset** of the types in the manifest. Passing a type that is not declared throws `IllegalArgumentException`. On API 34+, omitting the type when the manifest has none throws `MissingForegroundServiceTypeException`.

**Rule:** if you called `startForegroundService()`, you **must** call `startForeground()`, even if you immediately decide there is nothing to do. Otherwise the app crashes. Call `startForeground`, then stop.

**Ways to start a foreground service, by situation:**

| Situation | How |
|---|---|
| App has a visible activity | `ContextCompat.startForegroundService(...)`; plain `startService` also works, but use the FGS variant for consistency |
| The service is already running and you send it a command (notification action) | `startService` or `startForegroundService` to the running service |
| From a notification action | `PendingIntent.getForegroundService(...)` (API 26+) or `PendingIntent.getService(...)`. Tapping a notification grants a temporary exemption |
| From WorkManager | Do not start an FGS. Use `setForeground()` in the worker (section 9.9) |

### 5.4 Background start restrictions (Android 12+) and exemptions

When targeting API 31+, calling `startForegroundService()` while your app is in the background throws **`ForegroundServiceStartNotAllowedException`**. Common exemptions, where starting from the background is allowed:

- The app has a visible activity, or one was visible within the last few seconds.
- The user acted on a UI element of yours: notification, notification action, widget, bubble (tap or PendingIntent).
- A **high-priority FCM message** was received. Use these sparingly; Android demotes them if you don't show a notification.
- An **exact alarm** fired (`setExact*`, `setAlarmClock`) that the user scheduled.
- The app received `BOOT_COMPLETED`, `LOCKED_BOOT_COMPLETED` or `MY_PACKAGE_REPLACED`. On API 35+ this no longer allows `dataSync`, `camera`, `mediaPlayback`, `phoneCall`, `mediaProjection` or `microphone` types; `microphone` was already excluded on 14.
- The app holds a companion device association (`CompanionDeviceManager`), or is the device/profile owner.
- The user disabled battery optimizations for your app.
- `SYSTEM_ALERT_WINDOW` permission. Since API 35, this exemption only applies if your app **currently shows a visible overlay window**.
- The service is started from an already running foreground service of the same app. Exception: `shortService` cannot start other FGSs.
- The app is the active VPN app, or holds certain roles (for example the default dialer).

If you are not exempt, use WorkManager (possibly expedited, possibly with `setForeground`) instead. You can also show a notification that, when tapped, starts the service. Defensive code:

```kotlin
fun Context.tryStartTransferService(intent: Intent): Boolean = try {
    ContextCompat.startForegroundService(this, intent)
    true
} catch (e: IllegalStateException) {
    // ForegroundServiceStartNotAllowedException (API 31+) extends IllegalStateException;
    // the pre-12 background-start failure is also an IllegalStateException.
    Log.w("FGS", "Cannot start FGS from background", e)
    false
}
```

### 5.5 Stopping a foreground service correctly

```kotlin
private fun finish(success: Boolean) {
    // Remove foreground state; detach keeps a final "done/failed" notification on screen.
    ServiceCompat.stopForeground(this, ServiceCompat.STOP_FOREGROUND_DETACH)
    notificationManager.notify(NOTIFICATION_ID, buildFinishedNotification(success))
    stopSelf()
}
```

Use `STOP_FOREGROUND_REMOVE` to remove the notification together with the foreground state.

### 5.6 What the user sees and can do

- The FGS notification is shown in the drawer. On Android 13+, if the user **denied `POST_NOTIFICATIONS`**, the FGS still runs, but the notification does not appear in the drawer. It only appears in the **Foreground Services Task Manager** in quick settings.
- On Android 13+, the user can **stop your app** from the Task Manager. That stops the whole app (no callbacks); it is not a crash.
- On Android 14+, the user can swipe away most FGS notifications, even with `setOngoing(true)`. The service keeps running; only the notification disappears. Exceptions are media-style notifications for `mediaPlayback`, `phoneCall` and a few others. Do not rely on the notification as your "is it running" signal; keep that in your state holder.
- The system may delay showing the notification for up to 10 s for short-lived FGSs. Use `setForegroundServiceBehavior(NotificationCompat.FOREGROUND_SERVICE_IMMEDIATE)` if it must show at once.

### 5.7 shortService

For work that must finish but is short: committing a transaction, sending a message with an attachment, saving after the user leaves.

```kotlin
// Manifest: android:foregroundServiceType="shortService" (no extra permission)
ServiceCompat.startForeground(
    this, NOTIFICATION_ID, notification,
    ServiceInfo.FOREGROUND_SERVICE_TYPE_SHORT_SERVICE // API 34+ only
)

override fun onTimeout(startId: Int) { // API 34, called at roughly 3 minutes
    stopSelf(startId)
}
```

Rules: about 3 minutes maximum, cannot be sticky, cannot start other FGSs. If you don't stop after `onTimeout`, the app gets an ANR. A `shortService` must still be started from an allowed context. WorkManager expedited work is often a simpler alternative.

### 5.8 Android 15+ timeouts for dataSync and mediaProcessing

Apps targeting API 35+ get a combined budget of **6 hours per 24 hours** per type (`dataSync` and `mediaProcessing` each have their own). The timer resets when the user brings the app to the foreground. At the limit the system calls:

```kotlin
// Service.onTimeout(int startId, int fgsType), API 35+
override fun onTimeout(startId: Int, fgsType: Int) {
    // You have a few seconds to stop. Persist progress so the work can resume later.
    repository.markInterrupted()
    ServiceCompat.stopForeground(this, ServiceCompat.STOP_FOREGROUND_REMOVE)
    stopSelf()
}
```

If the service doesn't stop within a few seconds, the system throws a `RemoteServiceException` ("did not stop within its timeout") and the app crashes. Once the budget is spent, starting another FGS of that type throws `ForegroundServiceStartNotAllowedException` until the user opens the app. This is why long transfers belong in **user-initiated data transfer jobs** or resumable **WorkManager** chains, not in a never-ending `dataSync` service.

For testing, the timeout can be shortened with adb; see section 12.4.

---

## 6. Notifications and the POST_NOTIFICATIONS permission

### 6.1 Channels

Since Android 8 every notification needs a channel. Creating a channel that already exists is a no-op, so do it once at startup (`Application.onCreate`) or in `Service.onCreate()`.

```kotlin
object NotificationChannels {
    const val TRANSFERS = "transfers"

    fun create(context: Context) {
        val channel = NotificationChannelCompat.Builder(
            TRANSFERS, NotificationManagerCompat.IMPORTANCE_LOW // no sound for progress
        )
            .setName(context.getString(R.string.channel_transfers_name))
            .setDescription(context.getString(R.string.channel_transfers_description))
            .build()
        NotificationManagerCompat.from(context).createNotificationChannel(channel)
    }
}
```

Use `NotificationChannelCompat`; it is a no-op below API 26, so you don't need SDK checks. Use `IMPORTANCE_LOW` for ongoing or progress notifications. They are still visible but don't make a sound on every update. Once created, the user owns the channel settings. Changing importance in code later has no effect; create a new channel ID instead.

### 6.2 Building an ongoing notification with actions

```kotlin
fun buildTransferNotification(context: Context, progress: Int, fileName: String): Notification {
    val openApp = PendingIntent.getActivity(
        context, 0,
        Intent(context, MainActivity::class.java).addFlags(Intent.FLAG_ACTIVITY_SINGLE_TOP),
        PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
    )
    val cancel = PendingIntent.getService(
        context, 1,
        Intent(context, TransferService::class.java).setAction(TransferService.ACTION_CANCEL),
        PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
    )
    return NotificationCompat.Builder(context, NotificationChannels.TRANSFERS)
        .setSmallIcon(R.drawable.ic_notification) // monochrome, required
        .setContentTitle("Uploading $fileName")
        .setContentText("$progress%")
        .setProgress(100, progress, false)
        .setContentIntent(openApp)
        .addAction(R.drawable.ic_cancel, "Cancel", cancel)
        .setOngoing(true)
        .setOnlyAlertOnce(true) // don't re-alert on every progress update
        .setForegroundServiceBehavior(NotificationCompat.FOREGROUND_SERVICE_IMMEDIATE)
        .setCategory(NotificationCompat.CATEGORY_PROGRESS)
        .build()
}
```

Points that changed since older guides:

- `PendingIntent.FLAG_IMMUTABLE` (or `FLAG_MUTABLE`, only when really needed, for example inline reply) is **mandatory** when targeting API 31+. With minSdk 23+ no SDK check is needed.
- Use different `requestCode` values (0, 1, ...) or different actions for different PendingIntents. Otherwise they overwrite each other.
- To update progress, call `NotificationManagerCompat.notify(NOTIFICATION_ID, newNotification)` with the same ID. Throttle updates to about once per second; the system rate-limits notification updates anyway.

### 6.3 Requesting POST_NOTIFICATIONS from Compose (Android 13+)

When targeting API 33+, notifications (other than the FGS task manager entry) are only shown if the user grants `POST_NOTIFICATIONS`. Ask in context, right before you start something that notifies:

```kotlin
@Composable
fun rememberNotificationPermissionRequester(
    onResult: (granted: Boolean) -> Unit,
): () -> Unit {
    val context = LocalContext.current
    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted -> onResult(granted) }

    return remember(context, launcher) {
        {
            if (Build.VERSION.SDK_INT < Build.VERSION_CODES.TIRAMISU ||
                ContextCompat.checkSelfPermission(
                    context, Manifest.permission.POST_NOTIFICATIONS
                ) == PackageManager.PERMISSION_GRANTED
            ) {
                onResult(true) // nothing to ask
            } else {
                launcher.launch(Manifest.permission.POST_NOTIFICATIONS)
            }
        }
    }
}

// Usage
@Composable
fun StartButton(onStart: () -> Unit) {
    val requestNotifications = rememberNotificationPermissionRequester { granted ->
        // Start anyway: the FGS still runs without the permission, just without a
        // drawer notification. Optionally show a hint if !granted.
        onStart()
    }
    Button(onClick = requestNotifications) { Text("Start upload") }
}
```

Notes:

- On Android 13+ the system can show the dialog only twice. After two denials, `launch` returns `false` immediately. Then deep-link to the settings screen: `Intent(Settings.ACTION_APP_NOTIFICATION_SETTINGS).putExtra(Settings.EXTRA_APP_PACKAGE, context.packageName)`.
- To show a rationale first, check `ActivityCompat.shouldShowRequestPermissionRationale(activity, permission)`. You need the `Activity` (`LocalActivity.current` in recent Compose, or unwrap `LocalContext`).
- For runtime prerequisites of FGS types (location, camera, mic), use `RequestMultiplePermissions()` the same way, **before** starting the service.

---

## 7. Bound services

Binding gives a client a direct handle to a running service. For same-process communication, the classic pattern is a `LocalBinder` that returns the service instance.

### 7.1 When binding is worth it

Binding is useful when:

- A UI needs to call methods on an **already running** service and observe its state, and the service owns a resource such as a player, a Bluetooth connection or a recording session.
- You want the service to live **exactly while clients are bound**, with no explicit start/stop.
- Other apps need to call you (Messenger/AIDL, section 7.6).

For many apps there is a simpler design: **put the state in a Hilt `@Singleton` repository** that the service writes to and the ViewModel reads from. No binder, no `ServiceConnection`, no nullable service reference in the UI. Section 7.5 and the worked example use this.

### 7.2 The service: LocalBinder plus StateFlow

```kotlin
class CounterService : Service() {

    inner class LocalBinder : Binder() {
        fun getService(): CounterService = this@CounterService
    }

    private val binder = LocalBinder()
    private val serviceScope = CoroutineScope(SupervisorJob() + Dispatchers.Default)
    private var countingJob: Job? = null

    private val _count = MutableStateFlow(0)
    val count: StateFlow<Int> = _count.asStateFlow()

    override fun onBind(intent: Intent): IBinder = binder

    fun startCounting() {
        if (countingJob?.isActive == true) return
        countingJob = serviceScope.launch {
            while (isActive) {
                delay(1_000)
                _count.update { it + 1 }
            }
        }
    }

    fun stopCounting() {
        countingJob?.cancel() // cancel the job, NOT the scope
        countingJob = null
    }

    override fun onDestroy() {
        serviceScope.cancel()
        super.onDestroy()
    }
}
```

`onBind` is on the main thread; return quickly. Expose **read-only** `StateFlow`s and plain methods, not mutable state.

### 7.3 ServiceConnection basics

```kotlin
val connection = object : ServiceConnection {
    override fun onServiceConnected(name: ComponentName, binder: IBinder) {
        service = (binder as CounterService.LocalBinder).getService()
    }
    // Called ONLY when the service's process crashes or is killed, NOT on unbindService().
    override fun onServiceDisconnected(name: ComponentName) {
        service = null
    }
    // API 28+: the binding is dead for good; unbind and bind again if you still need it.
    override fun onBindingDied(name: ComponentName) { service = null }
    // onBind returned null.
    override fun onNullBinding(name: ComponentName) { }
}

val bound: Boolean = context.bindService(
    Intent(context, CounterService::class.java), connection, Context.BIND_AUTO_CREATE
)
// Later: unbind if bindService() returned true, even if onServiceConnected never ran.
if (bound) context.unbindService(connection)
```

`BIND_AUTO_CREATE` creates the service if needed, and the binding keeps it alive. Binding is asynchronous; `onServiceConnected` arrives on the main thread later.

### 7.4 Binding from Compose with DisposableEffect

Binding is a resource you acquire and must release, which is exactly what `DisposableEffect` is for (see [Side effects](04-compose-side-effects.md)).

```kotlin
@Composable
fun rememberBoundCounterService(): CounterService? {
    val context = LocalContext.current
    var service by remember { mutableStateOf<CounterService?>(null) }

    DisposableEffect(context) {
        val connection = object : ServiceConnection {
            override fun onServiceConnected(name: ComponentName, binder: IBinder) {
                service = (binder as CounterService.LocalBinder).getService()
            }
            override fun onServiceDisconnected(name: ComponentName) {
                service = null
            }
        }
        val bound = context.bindService(
            Intent(context, CounterService::class.java),
            connection,
            Context.BIND_AUTO_CREATE,
        )
        onDispose {
            if (bound) context.unbindService(connection)
            service = null
        }
    }
    return service
}

@Composable
fun CounterScreen() {
    val service = rememberBoundCounterService()

    // Collect the service's StateFlow lifecycle-aware; fall back to an empty flow while unbound.
    val countFlow = remember(service) { service?.count ?: flowOf(0) }
    val count by countFlow.collectAsStateWithLifecycle(initialValue = 0)

    Column(Modifier.padding(16.dp)) {
        Text("Count: $count", style = MaterialTheme.typography.headlineMedium)
        Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            Button(onClick = { service?.startCounting() }, enabled = service != null) {
                Text("Start")
            }
            Button(onClick = { service?.stopCounting() }, enabled = service != null) {
                Text("Stop")
            }
        }
    }
}
```

Why it is written this way:

- Unbind based on the **return value of `bindService`**, not on a flag set in `onServiceConnected`. Otherwise, if the composable leaves before the connection arrives, the binding leaks.
- Avoid `service?.state?.collectAsState() ?: remember { ... }`. That calls different composables depending on a nullable value, and it is not lifecycle-aware. `remember(service) { ... }` plus `collectAsStateWithLifecycle` is stable and stops collecting when the app is in the background.
- The connection object is created inside the effect, so the binding and the unbinding always use the same instance.

Limits of binding from a composable: the binding lasts only as long as the composable. On **rotation**, the activity is recreated, so you unbind and bind again. If nothing else keeps the service alive (it is not also started), it is **destroyed and recreated**, and its state is lost. That is a strong argument for 7.5. Binding from a ViewModel with the application context also works, but you then have to handle `onCleared()` unbinding yourself. The repository pattern is cleaner.

### 7.5 Preferred: share state through a @Singleton repository

The service and the UI both talk to the same singleton. The service **does** the work and **writes** state. The ViewModel **reads** state and **sends commands**, by starting or stopping the service with Intents. No binding is needed.

```
          Compose screen
               │ collectAsStateWithLifecycle
               ▼
          ViewModel ──── start/stop Intents ────► Foreground service
               │                                       │
               └──── reads StateFlow ◄── @Singleton Repository ◄── writes state
```

```kotlin
@Singleton
class PlaybackStateRepository @Inject constructor() {
    private val _state = MutableStateFlow(PlaybackState())
    val state: StateFlow<PlaybackState> = _state.asStateFlow()

    fun update(transform: (PlaybackState) -> PlaybackState) = _state.update(transform)
}
```

Why this is better for most in-process cases:

- State survives configuration changes and screen navigation, and does not depend on whether a binding is active.
- The ViewModel is easy to unit test. Fake the repository; no Android `Service` is involved.
- The same state can feed the notification, a widget, a Quick Settings tile, or several screens.
- The service lifecycle is explicit: started by a command, stopped when done.

Caveat: the repository is **in memory**. After process death it restarts empty. Persist what must survive (Room, DataStore) and treat the service's state as "live progress". See [Room](09-room.md) and [Hilt](08-hilt.md).

### 7.6 Cross-process: Messenger and AIDL (briefly)

Only needed when **another app**, or a service you put in a separate process with `android:process=":remote"`, must call you.

- **Messenger**: the service exposes a `Messenger(Handler)`; the client sends `Message` objects. Calls are queued onto one thread, so it is simple and thread-safe, but one-way unless you set `replyTo`. Good for simple commands.
- **AIDL**: you define an interface in a `.aidl` file. The build generates `Stub` and `Proxy` classes, and clients call methods as if they were local. Calls arrive on **binder threads** concurrently, so the implementation must be thread-safe. Enable it with `buildFeatures { aidl = true }` in the module's Gradle file.

```aidl
// src/main/aidl/com/example/service/IRemoteService.aidl
package com.example.service;

interface IRemoteService {
    String getServiceData();
    void setServiceData(String data);
}
```

```kotlin
class RemoteService : Service() {
    @Volatile private var data: String = ""

    private val binder = object : IRemoteService.Stub() {
        override fun getServiceData(): String = data
        override fun setServiceData(value: String) { data = value }
    }

    override fun onBind(intent: Intent): IBinder = binder
}

// Client side, inside onServiceConnected:
val remote = IRemoteService.Stub.asInterface(binder)
val value = remote.serviceData // may throw RemoteException; avoid calling on main thread if slow
```

For IPC services exported to other apps, set `android:exported="true"` and protect them with a custom `android:permission` (signature level for apps from the same developer). Since Android 11 the client also needs a `<queries>` entry to see the service's package.

---

## 8. Worked example: a foreground transfer service end to end

A complete feature: the user taps "Start upload" in a Compose screen. The app asks for notification permission, then starts a `dataSync` foreground service. The service shows a progress notification with a **Cancel** action, publishes progress to a `@Singleton` repository, handles the Android 15 timeout, and stops itself when done. The ViewModel exposes the state; the screen renders it.

> Treat this as a template for **any** user-visible ongoing service. For location, media or connected devices, change the type and permissions. For real large uploads on Android 14+, also consider the user-initiated job API (section 10.1). For retryable or deferrable transfers, WorkManager with `setForeground` (section 9.9) is the more robust choice.

### 8.1 Dependencies

```kotlin
// app/build.gradle.kts (aliases from the version catalog; see 01-project-setup.md)
dependencies {
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.lifecycle.service)
    implementation(libs.androidx.lifecycle.runtime.compose)   // collectAsStateWithLifecycle
    implementation(libs.androidx.lifecycle.viewmodel.compose)
    implementation(libs.androidx.activity.compose)            // rememberLauncherForActivityResult
    implementation(libs.hilt.android)
    ksp(libs.hilt.compiler)
    implementation(libs.androidx.hilt.navigation.compose)     // hiltViewModel()
}
```

### 8.2 Manifest

```xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_DATA_SYNC" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
<uses-permission android:name="android.permission.INTERNET" />

<application
    android:name=".App"
    ...>
    <service
        android:name=".transfer.TransferService"
        android:exported="false"
        android:foregroundServiceType="dataSync" />
</application>
```

### 8.3 State and repository

```kotlin
sealed interface TransferState {
    data object Idle : TransferState
    data class Running(val fileName: String, val progress: Int) : TransferState
    data class Completed(val fileName: String) : TransferState
    data class Failed(val fileName: String, val reason: String) : TransferState
}

@Singleton
class TransferRepository @Inject constructor(
    private val api: UploadApi, // your Retrofit/OkHttp wrapper, see 10-networking-retrofit.md
) {
    private val _state = MutableStateFlow<TransferState>(TransferState.Idle)
    val state: StateFlow<TransferState> = _state.asStateFlow()

    /** Does the work; must be called from a coroutine. Reports progress through [state]. */
    suspend fun upload(fileName: String) {
        _state.value = TransferState.Running(fileName, 0)
        try {
            api.upload(fileName) { percent ->
                _state.value = TransferState.Running(fileName, percent)
            }
            _state.value = TransferState.Completed(fileName)
        } catch (e: CancellationException) {
            _state.value = TransferState.Idle
            throw e // always rethrow cancellation
        } catch (e: Exception) {
            _state.value = TransferState.Failed(fileName, e.message ?: "Unknown error")
        }
    }

    fun markInterrupted(reason: String) {
        val current = _state.value
        if (current is TransferState.Running) {
            _state.value = TransferState.Failed(current.fileName, reason)
        }
    }
}

// A fake API you can use to run the example without a server:
interface UploadApi {
    suspend fun upload(fileName: String, onProgress: (Int) -> Unit)
}

class FakeUploadApi @Inject constructor() : UploadApi {
    override suspend fun upload(fileName: String, onProgress: (Int) -> Unit) {
        for (p in 0..100 step 5) {
            delay(300)
            onProgress(p)
        }
    }
}

@Module
@InstallIn(SingletonComponent::class)
abstract class TransferModule {
    @Binds abstract fun bindUploadApi(impl: FakeUploadApi): UploadApi
}
```

### 8.4 The service

```kotlin
@AndroidEntryPoint
class TransferService : LifecycleService() {

    @Inject lateinit var repository: TransferRepository

    private var transferJob: Job? = null
    private val notificationManager by lazy { NotificationManagerCompat.from(this) }

    override fun onCreate() {
        super.onCreate()
        NotificationChannels.create(this)
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        super.onStartCommand(intent, flags, startId)

        when (intent?.action) {
            ACTION_START -> {
                val fileName = intent.getStringExtra(EXTRA_FILE_NAME) ?: "file.bin"
                // 1. Go foreground immediately (within the few-second limit).
                ServiceCompat.startForeground(
                    this, NOTIFICATION_ID,
                    buildTransferNotification(this, progress = 0, fileName = fileName),
                    fgsType(),
                )
                // 2. Start work once.
                if (transferJob?.isActive != true) startTransfer(fileName)
            }
            ACTION_CANCEL -> {
                transferJob?.cancel()
                stopEverything(removeNotification = true)
            }
            else -> stopSelf(startId) // null intent (unexpected restart) or unknown action
        }
        return START_NOT_STICKY
    }

    private fun startTransfer(fileName: String) {
        // Mirror repository state into the notification while the transfer runs.
        val notifierJob = lifecycleScope.launch {
            repository.state
                .filterIsInstance<TransferState.Running>()
                .map { it.progress }
                .distinctUntilChanged()
                .sample(1_000) // throttle notification updates
                .collect { progress ->
                    if (hasNotificationPermission()) {
                        notificationManager.notify(
                            NOTIFICATION_ID,
                            buildTransferNotification(this@TransferService, progress, fileName),
                        )
                    }
                }
        }

        transferJob = lifecycleScope.launch {
            withContext(Dispatchers.IO) { repository.upload(fileName) }
            notifierJob.cancel()
            val success = repository.state.value is TransferState.Completed
            showFinishedNotification(fileName, success)
            stopEverything(removeNotification = false)
        }
    }

    // Android 15+: dataSync budget exhausted. Stop within seconds or the app crashes.
    override fun onTimeout(startId: Int, fgsType: Int) {
        transferJob?.cancel()
        repository.markInterrupted("Paused by the system. Open the app to resume.")
        stopEverything(removeNotification = true)
    }

    private fun stopEverything(removeNotification: Boolean) {
        ServiceCompat.stopForeground(
            this,
            if (removeNotification) ServiceCompat.STOP_FOREGROUND_REMOVE
            else ServiceCompat.STOP_FOREGROUND_DETACH,
        )
        stopSelf()
    }

    private fun showFinishedNotification(fileName: String, success: Boolean) {
        if (!hasNotificationPermission()) return
        val notification = NotificationCompat.Builder(this, NotificationChannels.TRANSFERS)
            .setSmallIcon(R.drawable.ic_notification)
            .setContentTitle(if (success) "Upload complete" else "Upload failed")
            .setContentText(fileName)
            .setAutoCancel(true)
            .build()
        notificationManager.notify(NOTIFICATION_ID, notification)
    }

    private fun hasNotificationPermission(): Boolean =
        Build.VERSION.SDK_INT < Build.VERSION_CODES.TIRAMISU ||
            ContextCompat.checkSelfPermission(this, Manifest.permission.POST_NOTIFICATIONS) ==
            PackageManager.PERMISSION_GRANTED

    private fun fgsType(): Int =
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC
        } else 0

    companion object {
        const val ACTION_START = "com.example.transfer.START"
        const val ACTION_CANCEL = "com.example.transfer.CANCEL"
        const val EXTRA_FILE_NAME = "file_name"
        private const val NOTIFICATION_ID = 42
    }
}
```

`sample` is a `@FlowPreview` operator in kotlinx.coroutines. Opt in with `@OptIn(FlowPreview::class)` or throttle by hand. `notify()` requires the permission check shown; lint enforces it.

### 8.5 A small controller so the ViewModel doesn't touch Intents

```kotlin
class TransferController @Inject constructor(
    @ApplicationContext private val context: Context,
) {
    /** Returns false if Android refused the start (background start restriction). */
    fun start(fileName: String): Boolean {
        val intent = Intent(context, TransferService::class.java)
            .setAction(TransferService.ACTION_START)
            .putExtra(TransferService.EXTRA_FILE_NAME, fileName)
        return try {
            ContextCompat.startForegroundService(context, intent)
            true
        } catch (e: IllegalStateException) {
            false
        }
    }

    fun cancel() {
        // The service is running (and foreground), so a plain startService is allowed.
        context.startService(
            Intent(context, TransferService::class.java).setAction(TransferService.ACTION_CANCEL)
        )
    }
}
```

### 8.6 ViewModel

```kotlin
data class TransferUiState(
    val transfer: TransferState = TransferState.Idle,
    val startRefused: Boolean = false,
) {
    val canStart: Boolean get() = transfer !is TransferState.Running
}

@HiltViewModel
class TransferViewModel @Inject constructor(
    repository: TransferRepository,
    private val controller: TransferController,
) : ViewModel() {

    private val startRefused = MutableStateFlow(false)

    val uiState: StateFlow<TransferUiState> =
        combine(repository.state, startRefused) { transfer, refused ->
            TransferUiState(transfer, refused)
        }.stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5_000),
            initialValue = TransferUiState(),
        )

    fun onStartClicked(fileName: String) {
        startRefused.value = !controller.start(fileName)
    }

    fun onCancelClicked() = controller.cancel()
}
```

### 8.7 Compose screen

```kotlin
@Composable
fun TransferRoute(viewModel: TransferViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    TransferScreen(
        uiState = uiState,
        onStart = { viewModel.onStartClicked("photos-backup.zip") },
        onCancel = viewModel::onCancelClicked,
    )
}

@Composable
fun TransferScreen(
    uiState: TransferUiState,
    onStart: () -> Unit,
    onCancel: () -> Unit,
) {
    var showNotificationHint by rememberSaveable { mutableStateOf(false) }
    val requestNotificationPermission = rememberNotificationPermissionRequester { granted ->
        showNotificationHint = !granted
        onStart() // the service works either way
    }

    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp),
    ) {
        Text("Backup", style = MaterialTheme.typography.headlineMedium)

        when (val t = uiState.transfer) {
            TransferState.Idle -> Text("Ready to upload")
            is TransferState.Running -> {
                Text("Uploading ${t.fileName}")
                LinearProgressIndicator(
                    progress = { t.progress / 100f }, // lambda overload (current Material 3 API)
                    modifier = Modifier.fillMaxWidth(),
                )
                Text("${t.progress}%")
            }
            is TransferState.Completed -> Text("Uploaded ${t.fileName}")
            is TransferState.Failed -> Text(
                "Failed: ${t.reason}",
                color = MaterialTheme.colorScheme.error,
            )
        }

        Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            Button(onClick = requestNotificationPermission, enabled = uiState.canStart) {
                Text("Start upload")
            }
            OutlinedButton(onClick = onCancel, enabled = !uiState.canStart) {
                Text("Cancel")
            }
        }

        if (showNotificationHint) {
            Text(
                "Notifications are off: progress will only appear in the app " +
                    "and in the system's active-apps list.",
                style = MaterialTheme.typography.bodySmall,
            )
        }
        if (uiState.startRefused) {
            Text(
                "The system did not allow the upload to start. Try again with the app open.",
                color = MaterialTheme.colorScheme.error,
            )
        }
    }
}
```

What the example demonstrates:

| Concern | Where |
|---|---|
| FGS type in manifest and in `startForeground` | 8.2, `fgsType()` |
| `startForeground` immediately in `onStartCommand` | `ACTION_START` branch |
| Notification actions into the running service | `ACTION_CANCEL` + `PendingIntent.getService` (6.2) |
| Service-owned scope cancelled automatically | `LifecycleService.lifecycleScope` |
| Android 15 timeout | `onTimeout(startId, fgsType)` |
| Background start refusal handled | `TransferController.start` returns `false` |
| POST_NOTIFICATIONS from Compose | `rememberNotificationPermissionRequester` |
| Lifecycle-aware collection | `collectAsStateWithLifecycle` |
| No binding, state survives rotation | `@Singleton TransferRepository` |

The same structure fits a **music player**. Swap the hand-written service for Media3's `MediaSessionService`, which provides the notification and the playback controls. Your repository or ViewModel then talks to a `MediaController`.

---

## 9. WorkManager in depth

WorkManager is the default tool for **persistent** background work: work that must run even if the user leaves the app, the process dies, or the device reboots. It stores requests in its own database and picks the best scheduler underneath (JobScheduler on API 23+). It respects Doze and standby buckets for you.

What it is not for: exact-time execution, or work that must start and stay running visibly right now. For those, use alarms or a foreground service.

### 9.1 Setup

```toml
# gradle/libs.versions.toml
[libraries]
androidx-work-runtime-ktx = { module = "androidx.work:work-runtime-ktx", version.ref = "work" }
androidx-work-testing     = { module = "androidx.work:work-testing", version.ref = "work" }
androidx-hilt-work        = { module = "androidx.hilt:hilt-work", version.ref = "androidxHilt" }
androidx-hilt-compiler    = { module = "androidx.hilt:hilt-compiler", version.ref = "androidxHilt" }
```

```kotlin
dependencies {
    implementation(libs.androidx.work.runtime.ktx)
    implementation(libs.androidx.hilt.work)
    ksp(libs.androidx.hilt.compiler)
    testImplementation(libs.androidx.work.testing)
    androidTestImplementation(libs.androidx.work.testing)
}
```

Note that `androidx.hilt:hilt-compiler` (the AndroidX extension processor) is **in addition to** Dagger's `com.google.dagger:hilt-compiler`. You need both. See [Project setup](01-project-setup.md).

### 9.2 CoroutineWorker basics

```kotlin
class SyncWorker(
    appContext: Context,
    params: WorkerParameters,
) : CoroutineWorker(appContext, params) {

    override suspend fun doWork(): Result {
        val since = inputData.getLong(KEY_SINCE, 0L)
        return try {
            val count = doSync(since) // doWork runs on Dispatchers.Default; switch for blocking I/O
            Result.success(workDataOf(KEY_SYNCED_COUNT to count))
        } catch (e: IOException) {
            if (runAttemptCount < 5) Result.retry() else Result.failure()
        }
    }

    private suspend fun doSync(since: Long): Int = withContext(Dispatchers.IO) {
        // network + DB work
        42
    }

    companion object {
        const val KEY_SINCE = "since"
        const val KEY_SYNCED_COUNT = "synced_count"
        const val KEY_PROGRESS = "progress" // reported with setProgress()
    }
}
```

| Result | Meaning |
|---|---|
| `Result.success(outputData)` | Done. Output is passed to dependent work in a chain |
| `Result.retry()` | Try again later using the backoff policy. `runAttemptCount` increases |
| `Result.failure(outputData)` | Give up. Dependent work in the chain is marked failed too |

Execution limits:

- A single run is limited to **10 minutes**. After that the worker is stopped and retried. For longer work, use `setForeground` (9.9) or split it into a chain.
- When constraints stop being met, or the system needs resources, the worker is **stopped**. In a `CoroutineWorker`, the coroutine is cancelled, so write cancellable code. `stopReason` (WorkManager 2.9+, values meaningful on API 31+) tells you why.
- `doWork()` must be **idempotent**. It can run more than once for the same request.

### 9.3 One-time vs periodic

```kotlin
val workManager = WorkManager.getInstance(context)

// One-time
val oneTime = OneTimeWorkRequestBuilder<SyncWorker>()
    .setInputData(workDataOf(SyncWorker.KEY_SINCE to lastSyncMillis))
    .setInitialDelay(10, TimeUnit.MINUTES)  // optional
    .addTag("sync")
    .build()
workManager.enqueue(oneTime)

// Periodic: min interval 15 minutes. Optional flex window: runs somewhere in the LAST `flex` of each period.
val periodic = PeriodicWorkRequestBuilder<SyncWorker>(
    repeatInterval = 6, repeatIntervalTimeUnit = TimeUnit.HOURS,
    flexTimeInterval = 1, flexTimeIntervalUnit = TimeUnit.HOURS,
).build()
```

| | OneTimeWorkRequest | PeriodicWorkRequest |
|---|---|---|
| Runs | Once (plus retries) | Repeatedly until cancelled |
| Minimum interval | n/a | 15 minutes; flex at least 5 minutes |
| Output data | Available in `WorkInfo.outputData` | Not meaningful (never "succeeds" terminally) |
| Chaining | Yes | No |
| Exact timing | No | No, and drift is expected |
| Expedited | Yes | No |

Periodic work suits "refresh every few hours". It does not suit "run at 9:00 exactly". For a daily approximate time, compute an initial delay to the target time, or use a one-time request that re-enqueues itself.

### 9.4 Constraints and backoff

```kotlin
val constraints = Constraints.Builder()
    .setRequiredNetworkType(NetworkType.UNMETERED) // CONNECTED, UNMETERED, NOT_ROAMING, METERED, TEMPORARILY_UNMETERED
    .setRequiresCharging(true)
    .setRequiresBatteryNotLow(true)
    .setRequiresStorageNotLow(true)
    .setRequiresDeviceIdle(false) // true = only when the user is not using the device
    .build()

val request = OneTimeWorkRequestBuilder<UploadLogsWorker>()
    .setConstraints(constraints)
    .setBackoffCriteria(
        BackoffPolicy.EXPONENTIAL,     // or LINEAR
        30, TimeUnit.SECONDS,          // initial backoff (minimum 10 s)
    )
    .build()
```

- With constraints, the request waits in `ENQUEUED` until they are met. If they stop being met while it runs, the worker is stopped and retried later. That is not counted as a failure.
- Backoff applies only to `Result.retry()`. Exponential backoff grows from the initial value up to a maximum of 5 hours.
- Recent WorkManager versions also accept a full `NetworkRequest` (`setRequiredNetworkRequest`, API 28+) for finer network requirements.

### 9.5 Input and output Data

`Data` is a small key-value map of primitives, strings and their arrays, **limited to 10 KB**. Pass IDs or URIs, not payloads. Store large data in Room or files and pass the key.

```kotlin
val input = workDataOf(
    "file_uri" to uri.toString(),
    "attempt_label" to "manual",
)
// In the worker:
val uri = inputData.getString("file_uri")?.toUri() ?: return Result.failure()
```

**Progress** is separate from output. It is reported while running and observed through `WorkInfo.progress`:

```kotlin
setProgress(workDataOf(KEY_PROGRESS to 40))
```

### 9.6 Unique work and ExistingWorkPolicy

Unique work prevents duplicates, such as tapping "Sync" twice or enqueueing the periodic sync on every app start.

```kotlin
// One-time unique
workManager.enqueueUniqueWork(
    "manual-sync",
    ExistingWorkPolicy.KEEP,
    oneTime,
)

// Periodic unique: typical "schedule once at startup" call
workManager.enqueueUniquePeriodicWork(
    "periodic-sync",
    ExistingPeriodicWorkPolicy.UPDATE,
    periodic,
)
```

| `ExistingWorkPolicy` (one-time) | Behavior if work with that name is pending or running |
|---|---|
| `KEEP` | Ignore the new request |
| `REPLACE` | Cancel the existing one, enqueue the new one |
| `APPEND` | Run the new one after the existing one. If the existing one fails or is cancelled, the new one does too |
| `APPEND_OR_REPLACE` | Like `APPEND`, but if the existing chain failed or was cancelled, start a fresh chain |

| `ExistingPeriodicWorkPolicy` | Behavior |
|---|---|
| `KEEP` | Keep the existing schedule |
| `UPDATE` | Update the existing request's spec (constraints, interval, worker args) while keeping its timing. **Use this for "schedule at app start"** |
| `CANCEL_AND_REENQUEUE` | Cancel and enqueue fresh. Replaces the deprecated `REPLACE` |

### 9.7 Chaining

```kotlin
val compress = OneTimeWorkRequestBuilder<CompressWorker>().build()
val uploadA = OneTimeWorkRequestBuilder<UploadWorker>().setInputData(workDataOf("part" to 1)).build()
val uploadB = OneTimeWorkRequestBuilder<UploadWorker>().setInputData(workDataOf("part" to 2)).build()
val cleanup = OneTimeWorkRequestBuilder<CleanupWorker>()
    .setInputMerger(ArrayCreatingInputMerger::class) // merge outputs of A and B into arrays
    .build()

workManager
    .beginUniqueWork("backup", ExistingWorkPolicy.KEEP, compress)
    .then(listOf(uploadA, uploadB)) // run in parallel
    .then(cleanup)                  // runs after both succeed
    .enqueue()
```

- The outputs of parent workers become the input of the children. The default `OverwritingInputMerger` keeps the last value per key; `ArrayCreatingInputMerger` collects values into arrays.
- If any worker fails, all dependents are marked `FAILED`. If one is cancelled, they are `CANCELLED`.
- Workers waiting on parents are in the `BLOCKED` state.

### 9.8 Observing work state as Flow in Compose

WorkManager exposes `Flow` APIs: `getWorkInfoByIdFlow(id)`, `getWorkInfosForUniqueWorkFlow(name)`, `getWorkInfosByTagFlow(tag)`, `getWorkInfosFlow(WorkQuery)`. Wrap them in a repository, map them in the ViewModel, and collect them with `collectAsStateWithLifecycle`.

```kotlin
@Singleton
class SyncScheduler @Inject constructor(
    @ApplicationContext context: Context,
) {
    private val workManager = WorkManager.getInstance(context)

    fun syncNow() {
        val request = OneTimeWorkRequestBuilder<SyncWorker>()
            .setConstraints(Constraints(requiredNetworkType = NetworkType.CONNECTED))
            .setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST)
            .build()
        workManager.enqueueUniqueWork(UNIQUE_NAME, ExistingWorkPolicy.KEEP, request)
    }

    fun cancel() = workManager.cancelUniqueWork(UNIQUE_NAME)

    val syncInfo: Flow<WorkInfo?> =
        workManager.getWorkInfosForUniqueWorkFlow(UNIQUE_NAME)
            .map { infos -> infos.firstOrNull() }

    private companion object { const val UNIQUE_NAME = "manual-sync" }
}

sealed interface SyncUi {
    data object Idle : SyncUi
    data class Running(val progress: Int) : SyncUi
    data class Done(val count: Int) : SyncUi
    data object Failed : SyncUi
}

@HiltViewModel
class SyncViewModel @Inject constructor(
    private val scheduler: SyncScheduler,
) : ViewModel() {

    val state: StateFlow<SyncUi> = scheduler.syncInfo
        .map { info ->
            when (info?.state) {
                null, WorkInfo.State.CANCELLED -> SyncUi.Idle
                WorkInfo.State.ENQUEUED, WorkInfo.State.BLOCKED -> SyncUi.Running(0)
                WorkInfo.State.RUNNING -> SyncUi.Running(info.progress.getInt(SyncWorker.KEY_PROGRESS, 0))
                WorkInfo.State.SUCCEEDED ->
                    SyncUi.Done(info.outputData.getInt(SyncWorker.KEY_SYNCED_COUNT, 0))
                WorkInfo.State.FAILED -> SyncUi.Failed
            }
        }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), SyncUi.Idle)

    fun onSyncClicked() = scheduler.syncNow()
    fun onCancelClicked() = scheduler.cancel()
}

@Composable
fun SyncSection(viewModel: SyncViewModel = hiltViewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    when (val s = state) {
        SyncUi.Idle -> Button(onClick = viewModel::onSyncClicked) { Text("Sync now") }
        is SyncUi.Running -> Column {
            LinearProgressIndicator(progress = { s.progress / 100f })
            TextButton(onClick = viewModel::onCancelClicked) { Text("Cancel") }
        }
        is SyncUi.Done -> Text("Synced ${s.count} items")
        SyncUi.Failed -> Button(onClick = viewModel::onSyncClicked) { Text("Retry") }
    }
}
```

Finished work (`SUCCEEDED`, `FAILED`, `CANCELLED`) stays queryable for a while, at least a day, and is then pruned. That is why the UI above shows "Done" after the app restarts. Map finished states to `Idle` if you don't want that.

### 9.9 Long-running and expedited work: setForeground and getForegroundInfo

**Expedited work** is for short, important, user-initiated tasks that should start immediately:

```kotlin
OneTimeWorkRequestBuilder<SendMessageWorker>()
    .setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST) // or DROP_WORK_REQUEST
    .build()
```

- On Android 12+ it runs as an expedited job, subject to a per-app quota. When the quota is exhausted, the `OutOfQuotaPolicy` decides what happens.
- **Before Android 12, expedited work runs as a foreground service.** WorkManager calls your worker's `getForegroundInfo()` to get the notification. If you don't override it, the work crashes on those devices. Always override it in workers that may be expedited.

**Long-running work** (more than 10 minutes, such as a big download): call `setForeground()` from `doWork()`. WorkManager then runs the worker in its own foreground service (`SystemForegroundService`) and shows your notification.

A resumable-by-retry file download with progress, as a worker:

```kotlin
@HiltWorker
class DownloadWorker @AssistedInject constructor(
    @Assisted appContext: Context,
    @Assisted params: WorkerParameters,
    private val okHttpClient: OkHttpClient, // injected singleton, not created per call
) : CoroutineWorker(appContext, params) {

    override suspend fun getForegroundInfo(): ForegroundInfo = createForegroundInfo(progress = 0)

    override suspend fun doWork(): Result {
        val url = inputData.getString(KEY_URL) ?: return Result.failure()
        val fileName = inputData.getString(KEY_FILE_NAME) ?: return Result.failure()

        // Promote to foreground. Can throw on API 31+ if the app is in the background and
        // not exempt (ForegroundServiceStartNotAllowedException): enqueue while the app is visible.
        setForeground(createForegroundInfo(progress = 0))

        return withContext(Dispatchers.IO) {
            try {
                val dir = applicationContext.getExternalFilesDir(Environment.DIRECTORY_DOWNLOADS)
                val target = File(dir, fileName)
                val request = Request.Builder().url(url).build()
                okHttpClient.newCall(request).execute().use { response ->
                    if (!response.isSuccessful) return@withContext Result.retry()
                    val body = response.body ?: return@withContext Result.failure() // OkHttp 4: property, not body()
                    val total = body.contentLength()
                    var lastReported = -1
                    body.byteStream().use { input ->
                        target.outputStream().use { output ->
                            val buffer = ByteArray(8 * 1024)
                            var readTotal = 0L
                            while (true) {
                                ensureActive() // react to stop/cancel
                                val read = input.read(buffer)
                                if (read == -1) break
                                output.write(buffer, 0, read)
                                readTotal += read
                                if (total > 0) {
                                    val pct = (readTotal * 100 / total).toInt()
                                    if (pct != lastReported) {
                                        lastReported = pct
                                        setProgress(workDataOf(KEY_PROGRESS to pct))
                                        setForeground(createForegroundInfo(pct)) // updates notification
                                    }
                                }
                            }
                        }
                    }
                }
                Result.success(workDataOf(KEY_FILE_PATH to target.absolutePath))
            } catch (e: IOException) {
                if (runAttemptCount < 3) Result.retry() else Result.failure()
            }
        }
    }

    private fun createForegroundInfo(progress: Int): ForegroundInfo {
        val cancelIntent = WorkManager.getInstance(applicationContext).createCancelPendingIntent(id)
        val notification = NotificationCompat.Builder(applicationContext, NotificationChannels.TRANSFERS)
            .setSmallIcon(R.drawable.ic_notification)
            .setContentTitle("Downloading")
            .setProgress(100, progress, progress == 0)
            .setOngoing(true)
            .setOnlyAlertOnce(true)
            .addAction(R.drawable.ic_cancel, "Cancel", cancelIntent)
            .build()
        return if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            ForegroundInfo(NOTIFICATION_ID, notification, ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC)
        } else {
            ForegroundInfo(NOTIFICATION_ID, notification)
        }
    }

    companion object {
        const val KEY_URL = "url"
        const val KEY_FILE_NAME = "file_name"
        const val KEY_FILE_PATH = "file_path"
        const val KEY_PROGRESS = "progress"
        private const val NOTIFICATION_ID = 7
    }
}
```

The FGS type for WorkManager's service must be declared by **merging** into the library's manifest entry. Add the matching permission too:

```xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_DATA_SYNC" />

<application>
    <service
        android:name="androidx.work.impl.foreground.SystemForegroundService"
        android:foregroundServiceType="dataSync"
        tools:node="merge" />
</application>
```

(This needs `xmlns:tools="http://schemas.android.com/tools"` on the `<manifest>` element.) If your workers use different types (for example `location`), list them all, `dataSync|location`, and pass the right one in each `ForegroundInfo`. The Android 15 6-hour `dataSync` limit applies here as well.

The worker gets a `ForegroundServiceStartNotAllowedException` from `setForeground` when it starts while the app is in the background and not exempt. Enqueue long-running work while the app is visible, or catch the exception and fall back to doing the work in smaller non-foreground chunks.

### 9.10 Hilt integration

Injecting dependencies into workers requires a custom `WorkerFactory`. Hilt provides `HiltWorkerFactory`. Three steps:

**1. Annotate the worker** with `@HiltWorker` and use assisted injection for the framework-provided parameters:

```kotlin
@HiltWorker
class SyncWorker @AssistedInject constructor(
    @Assisted appContext: Context,
    @Assisted params: WorkerParameters,
    private val repository: SyncRepository, // any Hilt binding
) : CoroutineWorker(appContext, params) {
    override suspend fun doWork(): Result =
        if (repository.sync()) Result.success() else Result.retry()
}
```

**2. Make the Application provide the WorkManager configuration:**

```kotlin
@HiltAndroidApp
class App : Application(), Configuration.Provider {

    @Inject lateinit var workerFactory: HiltWorkerFactory

    override val workManagerConfiguration: Configuration
        get() = Configuration.Builder()
            .setWorkerFactory(workerFactory)
            .setMinimumLoggingLevel(if (BuildConfig.DEBUG) Log.DEBUG else Log.ERROR)
            .build()

    override fun onCreate() {
        super.onCreate()
        NotificationChannels.create(this)
    }
}
```

**3. Disable WorkManager's default initializer**, so it uses your configuration (on-demand initialization):

```xml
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

If you forget step 3, WorkManager initializes with the default factory before Hilt injects yours. Workers with injected constructors then fail with `NoSuchMethodException: <init> [Context, WorkerParameters]` ("Could not instantiate ..."). Always call `WorkManager.getInstance(context)`; with on-demand initialization this picks up your `Configuration.Provider`. More in [Hilt](08-hilt.md).

### 9.11 Testing workers

**Unit-testing a worker's logic** with `TestListenableWorkerBuilder` (Robolectric or instrumented):

```kotlin
@RunWith(AndroidJUnit4::class)
class SyncWorkerTest {

    private val context: Context = ApplicationProvider.getApplicationContext()

    private fun factoryReturning(repo: SyncRepository) = object : WorkerFactory() {
        override fun createWorker(
            appContext: Context, workerClassName: String, workerParameters: WorkerParameters,
        ): ListenableWorker = SyncWorker(appContext, workerParameters, repo)
    }

    @Test
    fun returnsSuccess_whenRepositorySyncs() = runTest {
        val worker = TestListenableWorkerBuilder<SyncWorker>(context)
            .setWorkerFactory(factoryReturning(FakeSyncRepository(result = true)))
            .build()

        assertThat(worker.doWork()).isEqualTo(ListenableWorker.Result.success())
    }

    @Test
    fun retries_onFailure() = runTest {
        val worker = TestListenableWorkerBuilder<SyncWorker>(context)
            .setRunAttemptCount(1)
            .setWorkerFactory(factoryReturning(FakeSyncRepository(result = false)))
            .build()

        assertThat(worker.doWork()).isEqualTo(ListenableWorker.Result.retry())
    }
}
```

**Testing scheduling, constraints and delays** with the test WorkManager and `TestDriver`:

```kotlin
@Before
fun setUp() {
    val config = Configuration.Builder()
        .setMinimumLoggingLevel(Log.DEBUG)
        .setExecutor(SynchronousExecutor())
        .setWorkerFactory(testWorkerFactory)
        .build()
    WorkManagerTestInitHelper.initializeTestWorkManager(context, config)
}

@Test
fun periodicWork_runsWhenConstraintsAndPeriodMet() {
    val request = PeriodicWorkRequestBuilder<SyncWorker>(15, TimeUnit.MINUTES)
        .setConstraints(Constraints(requiredNetworkType = NetworkType.CONNECTED))
        .build()
    val workManager = WorkManager.getInstance(context)
    workManager.enqueue(request).result.get()

    val driver = WorkManagerTestInitHelper.getTestDriver(context)!!
    driver.setAllConstraintsMet(request.id)
    driver.setPeriodDelayMet(request.id)  // setInitialDelayMet(...) for initial delays

    val info = workManager.getWorkInfoById(request.id).get()
    assertThat(info?.state).isEqualTo(WorkInfo.State.ENQUEUED) // periodic work goes back to ENQUEUED
}
```

Also useful:

- In debug builds, `adb shell am broadcast -a "androidx.work.diagnostics.REQUEST_DIAGNOSTICS" -p "<your.package>"` dumps WorkManager's state to logcat.
- **Background Task Inspector** in Android Studio's App Inspection shows workers, chains and their state live.

---

## 10. Other schedulers: user-initiated jobs, exact alarms, DownloadManager

### 10.1 User-initiated data transfer jobs (Android 14+)

For **user-initiated**, potentially long downloads and uploads, such as "back up my photos now" or "download this season for offline", Android 14 added user-initiated data transfer (UIDT) jobs to JobScheduler. Compared to a `dataSync` FGS, they:

- may run for a long time, as long as the system conditions allow;
- are not subject to the Android 15 6-hour FGS limit, and are the recommended replacement;
- show a notification that the system ties to the job;
- must be scheduled while the app is **visible** to the user (or under the FGS-start exemptions);
- must have a network constraint (they are data transfers by definition).

At the time of writing, WorkManager does not expose UIDT jobs, so you use `JobScheduler` directly. Check the WorkManager release notes before writing this by hand.

```xml
<uses-permission android:name="android.permission.RUN_USER_INITIATED_JOBS" />

<service
    android:name=".backup.BackupJobService"
    android:exported="false"
    android:permission="android.permission.BIND_JOB_SERVICE" />
```

```kotlin
@RequiresApi(Build.VERSION_CODES.UPSIDE_DOWN_CAKE)
fun scheduleBackup(context: Context, estimatedUploadBytes: Long) {
    val job = JobInfo.Builder(BACKUP_JOB_ID, ComponentName(context, BackupJobService::class.java))
        .setUserInitiated(true)
        .setRequiredNetwork(
            NetworkRequest.Builder()
                .addCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET)
                .addCapability(NetworkCapabilities.NET_CAPABILITY_NOT_METERED)
                .build()
        )
        .setEstimatedNetworkBytes(JobInfo.NETWORK_BYTES_UNKNOWN, estimatedUploadBytes)
        .build()
    context.getSystemService(JobScheduler::class.java).schedule(job)
}

@RequiresApi(Build.VERSION_CODES.UPSIDE_DOWN_CAKE)
class BackupJobService : JobService() {
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.IO)

    override fun onStartJob(params: JobParameters): Boolean {
        // Attach the notification right away.
        updateNotification(params, 0)
        scope.launch {
            val ok = runCatchingNonCancellation { performBackup { pct -> updateNotification(params, pct) } }.isSuccess
            jobFinished(params, /* wantsReschedule = */ !ok)
        }
        return true // work continues asynchronously
    }

    override fun onStopJob(params: JobParameters): Boolean {
        scope.coroutineContext.cancelChildren() // constraints lost or user stopped it
        return true // reschedule
    }

    override fun onDestroy() {
        scope.cancel()
        super.onDestroy()
    }

    private fun updateNotification(params: JobParameters, pct: Int) =
        setNotification(
            params, NOTIFICATION_ID, buildBackupNotification(this, pct),
            JOB_END_NOTIFICATION_POLICY_REMOVE,
        )

    private suspend fun performBackup(onProgress: (Int) -> Unit) { /* ... */ }

    private companion object { const val NOTIFICATION_ID = 99 }
}
```

On older versions, fall back to WorkManager with `setForeground`. `JobService` callbacks also run on the main thread, which is why the coroutine scope is there. `runCatchingNonCancellation` (from [ViewModel and UI state](05-viewmodel-ui-state.md)) is used instead of `runCatching` so that `onStopJob` cancelling the scope is not mistaken for a failure.

### 10.2 AlarmManager and exact alarms

Use alarms only when **wall-clock precision matters to the user**: alarm clocks, timers, calendar reminders, medication reminders. For anything else, use WorkManager.

| API | Exact? | Fires in Doze? | Permission |
|---|---|---|---|
| `set()` / `setWindow()` | No / within a window | No (deferred to maintenance window) | none |
| `setAndAllowWhileIdle()` | No | Yes (rate-limited) | none |
| `setExact()` | Yes | No | exact-alarm permission |
| `setExactAndAllowWhileIdle()` | Yes | Yes (rate-limited) | exact-alarm permission |
| `setAlarmClock()` | Yes | Yes, and the device exits Doze shortly before | exact-alarm permission. Shown to the user as an upcoming alarm |

**Exact-alarm permissions:**

- `SCHEDULE_EXACT_ALARM` (Android 12+): special app access the user can revoke. On Android 14+ it is **denied by default** for most newly installed apps targeting API 33+. You must check and send the user to settings.
- `USE_EXACT_ALARM` (Android 13+): granted at install and not revocable, but **Google Play only allows it** for apps whose core function is an alarm clock or calendar. Don't declare it otherwise.

```xml
<uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" />
```

```kotlin
class ReminderScheduler @Inject constructor(
    @ApplicationContext private val context: Context,
) {
    private val alarmManager = context.getSystemService(AlarmManager::class.java)

    fun canScheduleExact(): Boolean =
        Build.VERSION.SDK_INT < Build.VERSION_CODES.S || alarmManager.canScheduleExactAlarms()

    /** Opens the "Alarms & reminders" settings for this app. Only call on API 31+. */
    @RequiresApi(Build.VERSION_CODES.S)
    fun exactAlarmSettingsIntent(): Intent =
        Intent(Settings.ACTION_REQUEST_SCHEDULE_EXACT_ALARM, Uri.parse("package:${context.packageName}"))

    fun schedule(reminderId: Long, triggerAtMillis: Long) {
        val pi = PendingIntent.getBroadcast(
            context, reminderId.toInt(),
            Intent(context, ReminderReceiver::class.java).putExtra("id", reminderId),
            PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT,
        )
        if (canScheduleExact()) {
            AlarmManagerCompat.setExactAndAllowWhileIdle(
                alarmManager, AlarmManager.RTC_WAKEUP, triggerAtMillis, pi,
            )
        } else {
            // Graceful degradation: inexact but Doze-friendly.
            AlarmManagerCompat.setAndAllowWhileIdle(
                alarmManager, AlarmManager.RTC_WAKEUP, triggerAtMillis, pi,
            )
        }
    }
}
```

From Compose: if `!canScheduleExact()`, explain why and launch `exactAlarmSettingsIntent()` with `context.startActivity(...)`. Re-check `canScheduleExact()` when the screen resumes, using `LifecycleResumeEffect` or a `LifecycleEventObserver` (see [Side effects](04-compose-side-effects.md)). You can also listen for `AlarmManager.ACTION_SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED`.

Things to know about alarms:

- Alarms are **cleared on reboot** and when the app is force-stopped. Persist them (Room) and re-register them in a `BOOT_COMPLETED` receiver (section 11.3).
- When the user **revokes** `SCHEDULE_EXACT_ALARM`, the app process is killed and all its exact alarms are cancelled.
- The `PendingIntent` should target a `BroadcastReceiver`. The receiver can post a notification, or start an FGS; an exact alarm grants a temporary exemption. For longer work, enqueue WorkManager.

### 10.3 DownloadManager

For plain HTTP(S) downloads of files the user should see (PDFs, media, large assets), the system service does the work: retries, connectivity changes, a notification, and survival of your process dying.

```kotlin
fun enqueueDownload(context: Context, url: String, fileName: String): Long {
    val request = DownloadManager.Request(Uri.parse(url))
        .setTitle(fileName)
        .setDescription("Downloading")
        .setNotificationVisibility(DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED)
        .setDestinationInExternalFilesDir(context, Environment.DIRECTORY_DOWNLOADS, fileName)
        .setAllowedOverMetered(true)
    return context.getSystemService(DownloadManager::class.java).enqueue(request)
}

/** Polls progress as a Flow; collect it in a ViewModel. */
fun DownloadManager.progressFlow(id: Long): Flow<Int> = flow {
    while (true) {
        val finished = query(DownloadManager.Query().setFilterById(id)).use { c ->
            if (!c.moveToFirst()) return@use true
            val status = c.getInt(c.getColumnIndexOrThrow(DownloadManager.COLUMN_STATUS))
            val done = c.getLong(c.getColumnIndexOrThrow(DownloadManager.COLUMN_BYTES_DOWNLOADED_SO_FAR))
            val total = c.getLong(c.getColumnIndexOrThrow(DownloadManager.COLUMN_TOTAL_SIZE_BYTES))
            if (total > 0) emit((done * 100 / total).toInt())
            status == DownloadManager.STATUS_SUCCESSFUL || status == DownloadManager.STATUS_FAILED
        }
        if (finished) break
        delay(500)
    }
}.flowOn(Dispatchers.IO)
```

The system broadcasts `DownloadManager.ACTION_DOWNLOAD_COMPLETE` when a download finishes. Because the system's download provider sends it, register for it with `RECEIVER_EXPORTED`.

| Use DownloadManager when | Use WorkManager / your own code when |
|---|---|
| Simple GET to app-specific or public storage | Authentication headers that refresh, custom protocols, uploads |
| You want the system notification and retry for free | You need post-processing (unzip, import into Room) in the same unit of work |
| You don't need fine control | You need precise progress, cancellation semantics, chaining |

---

## 11. Broadcast receivers

A `BroadcastReceiver` reacts to system- or app-wide Intents. Its `onReceive` runs on the main thread and has about **10 seconds**. It is not a place to do work. Do one of:

- update in-memory state or a flow;
- `goAsync()` for a few seconds of async work;
- enqueue WorkManager for anything real.

### 11.1 Context-registered receivers from Compose

Register while a composable is on screen, unregister on dispose:

```kotlin
@Composable
fun SystemBroadcastReceiver(
    action: String,
    exported: Boolean = false,
    onEvent: (Intent) -> Unit,
) {
    val context = LocalContext.current
    val currentOnEvent by rememberUpdatedState(onEvent) // always call the latest lambda

    DisposableEffect(context, action, exported) {
        val receiver = object : BroadcastReceiver() {
            override fun onReceive(context: Context, intent: Intent) {
                currentOnEvent(intent)
            }
        }
        ContextCompat.registerReceiver(
            context,
            receiver,
            IntentFilter(action),
            if (exported) ContextCompat.RECEIVER_EXPORTED else ContextCompat.RECEIVER_NOT_EXPORTED,
        )
        onDispose { context.unregisterReceiver(receiver) }
    }
}

// Usage: react to airplane mode while this screen is shown
@Composable
fun AirplaneBanner() {
    var airplane by remember { mutableStateOf(false) }
    SystemBroadcastReceiver(Intent.ACTION_AIRPLANE_MODE_CHANGED) { intent ->
        airplane = intent.getBooleanExtra("state", false)
    }
    if (airplane) Text("Airplane mode is on")
}
```

The export flag:

- Since Android 14 (targeting API 34+), context-registered receivers for **non-system** broadcasts **must** specify `RECEIVER_EXPORTED` or `RECEIVER_NOT_EXPORTED`, or registration throws `SecurityException`. `ContextCompat.registerReceiver` requires the flag on all versions, which is a good habit.
- `RECEIVER_NOT_EXPORTED`: only your app (and the system) can deliver to it. Use it for app-internal broadcasts, and send those with `intent.setPackage(context.packageName)`.
- `RECEIVER_EXPORTED`: other apps can deliver to it. Needed for broadcasts sent by other apps, or by system components that are not "protected" broadcasts, such as `DownloadManager.ACTION_DOWNLOAD_COMPLETE`.
- Protected system broadcasts (battery, airplane mode, screen on/off) reach the receiver whichever flag you use.

For state that lives longer than one composable, wrap the receiver in a `callbackFlow` in a repository and expose a `StateFlow` (see [Kotlin Flow](06-kotlin-flow.md)). For **connectivity**, prefer `ConnectivityManager.registerDefaultNetworkCallback` in a `callbackFlow`; the old `CONNECTIVITY_ACTION` broadcast is deprecated.

App-internal events (service to UI) should not use broadcasts at all. Use a shared `StateFlow` or `SharedFlow` in a singleton. That replaces `LocalBroadcastManager`, which is deprecated.

### 11.2 Manifest-registered receivers and their limits

Since Android 8, apps targeting API 26+ **cannot** receive most implicit broadcasts through manifest receivers. There is a short exception list, including `BOOT_COMPLETED`, `LOCKED_BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`, `LOCALE_CHANGED`, `TIMEZONE_CHANGED`, `ACTION_TIME_CHANGED` and some USB, telephony and account events. Explicit broadcasts (to your component) and `PendingIntent` targets (alarms, notification actions) always work.

```xml
<receiver
    android:name=".reminders.ReminderReceiver"
    android:exported="false" />
```

### 11.3 BOOT_COMPLETED for rescheduling

What does **not** survive a reboot: alarms, and services that were running. WorkManager re-registers its own work automatically; you don't need a boot receiver for it.

```xml
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />

<receiver
    android:name=".boot.BootReceiver"
    android:exported="true"> <!-- the system sends BOOT_COMPLETED; exported is needed to receive it -->
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
        <action android:name="android.intent.action.MY_PACKAGE_REPLACED" />
    </intent-filter>
</receiver>
```

```kotlin
@AndroidEntryPoint
class BootReceiver : BroadcastReceiver() {

    @Inject lateinit var reminderRepository: ReminderRepository
    @Inject lateinit var reminderScheduler: ReminderScheduler
    @Inject @ApplicationScope lateinit var appScope: CoroutineScope

    override fun onReceive(context: Context, intent: Intent) {
        if (intent.action != Intent.ACTION_BOOT_COMPLETED &&
            intent.action != Intent.ACTION_MY_PACKAGE_REPLACED
        ) return

        val pending = goAsync() // keep the receiver alive briefly while we read the DB
        appScope.launch {
            try {
                reminderRepository.upcoming().forEach {
                    reminderScheduler.schedule(it.id, it.triggerAtMillis)
                }
            } finally {
                pending.finish()
            }
        }
    }
}
```

`BOOT_COMPLETED` is delivered after the user unlocks the device. Use `LOCKED_BOOT_COMPLETED` together with direct-boot-aware components only if you must run before unlock. On Android 15+, a `BOOT_COMPLETED` receiver may not start `dataSync`, `camera`, `mediaPlayback`, `phoneCall`, `mediaProjection` or `microphone` foreground services. Enqueue WorkManager or show a notification instead.

---

## 12. Doze, App Standby and battery optimizations

### 12.1 Doze

When the device is unplugged, stationary and screen-off for a while, it enters **Doze**. A lighter variant applies when it is just screen-off. During Doze:

- network access is suspended for apps;
- wake locks are ignored;
- standard alarms are deferred to periodic **maintenance windows**, while `*AllowWhileIdle` and `setAlarmClock` alarms still fire (rate-limited);
- JobScheduler/WorkManager jobs are deferred to maintenance windows;
- Wi-Fi scans stop.

Expect deferred work, and design for it. High-priority FCM messages can wake the app briefly when something truly needs attention right away.

### 12.2 App Standby Buckets

Android ranks each app by how recently and how often it is used. The bucket limits how often its jobs and alarms can run and how much quota expedited work gets.

| Bucket | Typical app | Effect |
|---|---|---|
| Active | In use now or just used, or running an FGS | No restrictions |
| Working set | Used regularly | Mild job/alarm deferral |
| Frequent | Used often but not daily | Stronger limits |
| Rare | Rarely used | Strict limits, network access limited for jobs |
| Restricted (Android 12+) | Rarely used and heavy on resources, or set by the user | Jobs about once a day in a batched window, alarms very limited |

The exact quotas depend on the OS version and the device maker. Never build features that assume work runs at a precise frequency in the background.

### 12.3 Battery optimization settings

- Users can set each app to **Unrestricted**, **Optimized** (default) or **Restricted** in its battery settings. Restricted apps get almost nothing in the background. If your feature needs background work, explain that in the UI.
- `PowerManager.isIgnoringBatteryOptimizations(packageName)` tells you whether the app is exempt from Doze and standby restrictions.
- `Settings.ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS` opens the list where the user can exempt you. Direct prompting with `ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` needs the `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` permission, and **Google Play only allows that permission for specific use cases**. Most apps should not ask.
- Some OEM builds kill background apps more aggressively than AOSP. If a feature works on a Pixel but not on other brands, this is often why. Test on the devices your users have.

### 12.4 Testing with adb

```bash
PKG=com.example.app

# --- Doze ---
adb shell dumpsys battery unplug                 # pretend the device is unplugged
adb shell dumpsys deviceidle force-idle          # enter deep Doze immediately
adb shell dumpsys deviceidle step light          # step through light Doze states
adb shell dumpsys deviceidle unforce             # leave forced idle
adb shell dumpsys battery reset                  # restore real battery state

# --- App Standby Buckets ---
adb shell am get-standby-bucket $PKG
adb shell am set-standby-bucket $PKG rare        # active | working_set | frequent | rare | restricted
adb shell am set-inactive $PKG true              # simulate App Standby
adb shell am get-inactive $PKG

# --- Background restrictions ---
adb shell cmd appops set $PKG RUN_ANY_IN_BACKGROUND ignore   # like "Restricted"; 'allow' to undo
adb shell am make-uid-idle $PKG                  # put the app's UID into the idle state

# --- JobScheduler / WorkManager ---
adb shell dumpsys jobscheduler | grep -A 20 $PKG # scheduled jobs and their constraints
adb shell cmd jobscheduler run -f $PKG <JOB_ID>  # force-run a job (WorkManager's job IDs appear in dumpsys)
adb shell am broadcast -a "androidx.work.diagnostics.REQUEST_DIAGNOSTICS" -p $PKG

# --- Services ---
adb shell dumpsys activity services $PKG         # running services, foreground state, bindings

# --- Alarms ---
adb shell dumpsys alarm | grep -A 5 $PKG

# --- Simulate process death while in background ---
# (press Home first) then:
adb shell am kill $PKG

# --- Android 15 FGS timeouts: shorten for testing (milliseconds) ---
adb shell device_config put activity_manager data_sync_fgs_timeout_duration 60000
adb shell device_config put activity_manager media_processing_fgs_timeout_duration 60000
adb shell device_config put activity_manager short_fgs_timeout_duration 30000
```

Notes:

- `am kill` only kills a process that is in the background and safe to kill, which is exactly what you want for testing state restoration.
- `am force-stop` is different: it clears alarms and stops WorkManager until the app is opened again. That models the user tapping "Force stop", not a normal process death.
- The `device_config` keys for FGS timeouts are the ones given on the FGS timeout and `shortService` documentation pages. Verify them for your Android version if they don't take effect.

---

## 13. Troubleshooting

| Symptom / exception | Cause | Fix |
|---|---|---|
| `ForegroundServiceDidNotStartInTimeException` ("Context.startForegroundService() did not then call Service.startForeground()") | `startForeground` not called within the time limit after `startForegroundService`, or not called at all on some code path (early return, null Intent, slow `onCreate`) | Call `ServiceCompat.startForeground` first thing in `onStartCommand` on **every** path, then stop if there is nothing to do. Move slow init after it |
| `ForegroundServiceStartNotAllowedException` | Starting an FGS from the background on API 31+ without an exemption. Or (API 35+) the `dataSync`/`mediaProcessing` time budget is exhausted. Or a `BOOT_COMPLETED` start of a disallowed type | Start it while the app is visible or from a notification action. Use WorkManager (expedited, or `setForeground` when enqueued from the foreground). Use UIDT jobs for big transfers |
| `MissingForegroundServiceTypeException` | Targeting API 34+ with no `foregroundServiceType` in the manifest | Declare the type on the `<service>` and pass it to `startForeground` |
| `InvalidForegroundServiceTypeException` / `IllegalArgumentException` on `startForeground` | Type passed is not in the manifest, or an invalid type combination | Pass a subset of the manifest types |
| `SecurityException: Starting FGS with type X ... requires permissions` | Missing `FOREGROUND_SERVICE_<TYPE>` permission, or the type's runtime prerequisite (location, camera, mic) not granted **at the time of the call** | Add the manifest permission. Request the runtime permission first. Don't start the FGS from the background for while-in-use permissions (location, camera, mic) |
| `SecurityException` when registering a receiver | API 34+ target, no export flag | `ContextCompat.registerReceiver(..., RECEIVER_NOT_EXPORTED or RECEIVER_EXPORTED)` |
| Crash after `onTimeout` ("did not stop within its timeout") | `shortService` / `dataSync` / `mediaProcessing` limit hit and the service didn't stop | Implement `onTimeout` and call `stopSelf()` promptly |
| `IllegalStateException: Not allowed to start service Intent` | `startService()` of a non-foreground service while in the background (API 26+) | Use WorkManager, or an FGS from a valid context |
| Notification doesn't appear, service runs | `POST_NOTIFICATIONS` denied (API 33+), or the channel is blocked or low importance | Request the permission. Check `NotificationManagerCompat.areNotificationsEnabled()`. The FGS appears in the Task Manager regardless |
| Service stops when the app is swiped away | Normal for non-foreground services. Some OEMs also stop FGSs | Use an FGS for user-visible work, WorkManager for the rest. Handle `onTaskRemoved` |
| Service gets killed and doesn't come back | Process killed under memory pressure. `START_NOT_STICKY` | Persist progress. Make work resumable. Use WorkManager for guaranteed completion |
| Bound service null in the UI after rotation | Binding is per-composable/activity; the service was destroyed when unbound | Also start the service, or move state to a singleton repository (7.5) |
| `onServiceDisconnected` never called after `unbindService` | Expected: it is only called when the service process dies | Clean up your own state when you unbind |
| Leaked `ServiceConnection` warning | Unbinding conditional on a flag set in `onServiceConnected` | Unbind whenever `bindService` returned `true` (7.4) |
| Work stays `ENQUEUED` forever | Constraints not met (network, charging, idle), Doze/standby deferral, battery "Restricted", app force-stopped | Inspect with `dumpsys jobscheduler` / Background Task Inspector. Relax constraints. Open the app after force-stop |
| Worker never runs with Hilt: `Could not instantiate ... NoSuchMethodException` | Default WorkManager initializer not removed, or Application doesn't implement `Configuration.Provider` | Section 9.10 steps 2 and 3. Check that `androidx.hilt:hilt-compiler` is on `ksp` |
| Expedited worker crashes on Android 11 and lower | No `getForegroundInfo()` override | Override `getForegroundInfo()` |
| Periodic work runs at "odd" times | Periodic work is inexact by design (flex, Doze, buckets) | Accept it, or use exact alarms if precision is a real user requirement |
| Duplicated work after each app launch | `enqueue` instead of `enqueueUniquePeriodicWork` | Unique work with `KEEP` / `UPDATE` |
| Exact alarms silently inexact or missing | `SCHEDULE_EXACT_ALARM` not granted (default-denied on 14+), or alarms lost on reboot | Check `canScheduleExactAlarms()`. Fall back or send the user to settings. Reschedule on boot |
| ANR in a receiver | Work done in `onReceive` beyond the time limit | `goAsync()` briefly, or enqueue WorkManager |

---

## 14. Legacy you will still see

Recognize these in older codebases and tutorials, and migrate when you touch them:

- **`IntentService`**: deprecated in API 30. A started service with one worker thread that stopped itself. Replace with WorkManager, or a service with a coroutine scope.
- **`JobIntentService`**: deprecated. It existed to bridge `IntentService` and JobScheduler on Android 8. Replace with WorkManager.
- **`AsyncTask`**: deprecated in API 30. Leaked activities and mishandled config changes. Replace with coroutines in `viewModelScope`.
- **`LocalBroadcastManager`**: deprecated. An app-wide event bus built on Intents. Replace with `StateFlow`/`SharedFlow` in a singleton (7.5, 11.1).
- **`Handler` / `Looper` / `HandlerThread` messaging** for background threads and service communication: replace with coroutines and flows. Messenger-based IPC (7.6) still uses `Handler` underneath, and that is fine.
- **`Firebase JobDispatcher`, `GcmNetworkManager`, Evernote android-job**: replaced by WorkManager.
- **`startService()` for long-running background work**: stopped by the system since Android 8 (section 1).
- **`stopForeground(true)`**: deprecated boolean overload. Use `ServiceCompat.stopForeground(service, STOP_FOREGROUND_REMOVE)`.
- **`WakefulBroadcastReceiver`**: deprecated. WorkManager and JobScheduler hold wake locks for you.
- **`ExistingPeriodicWorkPolicy.REPLACE`**: deprecated. Use `UPDATE` or `CANCEL_AND_REENQUEUE`.

---

## 15. Common pitfalls

Most crash-type mistakes are in the troubleshooting table above. The design-level ones:

1. **Treating "service" as "background thread".** Service callbacks run on the main thread. You need your own scope and dispatcher.
2. **Reaching for a foreground service for work the user would not miss.** Use WorkManager. The FGS type will not survive Play review, and the start will fail from the background anyway.
3. **`startForeground` not on every path, or not first**, after `startForegroundService`. Crashes.
4. **Using `dataSync` FGS for endless syncing.** On API 35+ it has a 6-hour daily budget. Make work resumable; use UIDT jobs or WorkManager.
5. **Cancelling the service scope to stop one task.** A cancelled scope can't launch again. Cancel the `Job`.
6. **Forgetting `super.onStartCommand` / `super.onBind` in `LifecycleService`.** The lifecycle never reaches STARTED.
7. **Binding from a composable and expecting state to survive rotation.** Use a singleton repository, or also start the service. Unbind based on the `bindService` return value.
8. **`collectAsState()` instead of `collectAsStateWithLifecycle()`** for service or WorkManager flows.
9. **Relying on the notification as the "running" signal.** It can be dismissed (Android 14+) or hidden (no `POST_NOTIFICATIONS`). Keep state in the repository.
10. **Non-idempotent workers, large `Data` payloads, `enqueue()` instead of unique work.** Workers run more than once. `Data` is limited to 10 KB. Duplicates pile up on every launch.
11. **Expecting periodic work or inexact alarms at precise times.** Doze and buckets defer them.
12. **Forgetting that alarms are wiped on reboot and force-stop.** Persist them and reschedule from `BOOT_COMPLETED`.
13. **Doing real work in `BroadcastReceiver.onReceive`, or creating an `OkHttpClient()` per call** in services and workers. Hand off to WorkManager, and inject singletons (see [Networking](10-networking-retrofit.md)).
14. **Hand-rolling a media playback service.** Use Media3 `MediaSessionService`.
15. **Swallowing `CancellationException`** in `catch (e: Exception)`. Rethrow it, or stop requests and cancellation break.

---

## 16. Cheat sheet

**Pick the tool**

| Need | Tool |
|---|---|
| Screen-scoped async | `viewModelScope.launch` |
| Outlive screen, not process | `@ApplicationScope CoroutineScope` |
| Guaranteed, deferrable, constraints, retries | `WorkManager` + `CoroutineWorker` |
| Guaranteed + start now | `setExpedited(...)` |
| Guaranteed + long + visible | Worker + `setForeground(ForegroundInfo(id, n, type))` |
| User-visible ongoing (media, location, call) | Foreground service with type (media: Media3) |
| Under 3 min, must finish | FGS `shortService` or expedited work |
| User-started large transfer, API 34+ | UIDT job (`setUserInitiated(true)`) |
| Exact time | `AlarmManager.setExactAndAllowWhileIdle` / `setAlarmClock` + permission |
| Simple file download | `DownloadManager` |
| Live API into a running in-process service | Bound service + `LocalBinder` |
| Other apps call you | Messenger / AIDL |

**Foreground service checklist**

```
[ ] <uses-permission FOREGROUND_SERVICE> + FOREGROUND_SERVICE_<TYPE>
[ ] <service android:foregroundServiceType="..." android:exported="false">
[ ] Runtime prerequisites (location/camera/mic) granted BEFORE starting
[ ] POST_NOTIFICATIONS requested (API 33+) before starting
[ ] Notification channel created
[ ] ContextCompat.startForegroundService() from an allowed context
[ ] ServiceCompat.startForeground(this, id, notification, type) FIRST in onStartCommand
[ ] Work in a service-owned scope (lifecycleScope or SupervisorJob scope), cancelled in onDestroy
[ ] onTimeout(...) implemented for shortService / dataSync / mediaProcessing
[ ] stopForeground + stopSelf when done
[ ] Play Console FGS declaration
```

**Service snippets**

```kotlin
ContextCompat.startForegroundService(context, Intent(context, S::class.java).setAction(ACTION_START))
ServiceCompat.startForeground(this, ID, notification, ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC)
ServiceCompat.stopForeground(this, ServiceCompat.STOP_FOREGROUND_REMOVE); stopSelf()
val bound = context.bindService(intent, connection, Context.BIND_AUTO_CREATE)
if (bound) context.unbindService(connection)
```

**WorkManager snippets**

```kotlin
val wm = WorkManager.getInstance(context)
wm.enqueueUniqueWork("name", ExistingWorkPolicy.KEEP, OneTimeWorkRequestBuilder<W>().build())
wm.enqueueUniquePeriodicWork("name", ExistingPeriodicWorkPolicy.UPDATE,
    PeriodicWorkRequestBuilder<W>(6, TimeUnit.HOURS).setConstraints(c).build())
wm.getWorkInfosForUniqueWorkFlow("name")   // Flow<List<WorkInfo>>
wm.getWorkInfoByIdFlow(request.id)         // Flow<WorkInfo?>
wm.cancelUniqueWork("name")
setProgress(workDataOf("progress" to 50))  // inside doWork
setForeground(ForegroundInfo(ID, notification, FOREGROUND_SERVICE_TYPE_DATA_SYNC))
```

**onStartCommand returns**: `START_NOT_STICKY` (default choice), `START_STICKY` (null Intent on restart), `START_REDELIVER_INTENT` (last Intent again).

**Compose hooks**: `rememberLauncherForActivityResult(RequestPermission())` for permissions; `DisposableEffect` for bind/unbind and register/unregister; `collectAsStateWithLifecycle()` for every flow.

**Version gates to remember**:

| API | What changed |
|---|---|
| 26 | Background service limits |
| 31 | FGS background-start ban, exact-alarm permission, `FLAG_IMMUTABLE` required |
| 33 | `POST_NOTIFICATIONS` |
| 34 | Mandatory FGS types, `shortService`, UIDT jobs, receiver export flags, exact alarms denied by default |
| 35 | `dataSync`/`mediaProcessing` 6 h limit, `onTimeout(startId, fgsType)`, boot-start limits |

---

## 17. Official references

- [Background work overview](https://developer.android.com/develop/background-work/background-tasks)
- [Services overview](https://developer.android.com/develop/background-work/services)
- [Bound services](https://developer.android.com/develop/background-work/services/bound-services)
- [Foreground services overview](https://developer.android.com/develop/background-work/services/fgs)
- [Foreground service types](https://developer.android.com/develop/background-work/services/fgs/service-types)
- [Restrictions on starting a foreground service from the background](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start)
- [Foreground service timeouts](https://developer.android.com/develop/background-work/services/fgs/timeout)
- [Troubleshoot foreground services](https://developer.android.com/develop/background-work/services/fgs/troubleshooting)
- [Notification runtime permission](https://developer.android.com/develop/ui/views/notifications/notification-permission)
- [Create and manage notification channels](https://developer.android.com/develop/ui/views/notifications/channels)
- [WorkManager (persistent work) guide](https://developer.android.com/develop/background-work/background-tasks/persistent)
- [Define work requests](https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work)
- [Support for long-running workers](https://developer.android.com/develop/background-work/background-tasks/persistent/how-to/long-running)
- [Hilt and Jetpack integrations (WorkManager)](https://developer.android.com/training/dependency-injection/hilt-jetpack#workmanager)
- [Testing WorkManager](https://developer.android.com/develop/background-work/background-tasks/testing/persistent/integration-testing)
- [User-initiated data transfer jobs](https://developer.android.com/develop/background-work/background-tasks/uidt)
- [Schedule alarms](https://developer.android.com/develop/background-work/services/alarms/schedule)
- [Broadcasts overview](https://developer.android.com/develop/background-work/background-tasks/broadcasts)
- [Optimize for Doze and App Standby](https://developer.android.com/training/monitoring-device-state/doze-standby)
- [App Standby Buckets](https://developer.android.com/topic/performance/appstandby)
- [Media3 background playback](https://developer.android.com/media/media3/session/background-playback)
- [Android 14 behavior changes](https://developer.android.com/about/versions/14/behavior-changes-14)
- [Android 15 behavior changes](https://developer.android.com/about/versions/15/behavior-changes-15)
