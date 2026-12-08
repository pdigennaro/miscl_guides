# Networking with Retrofit, OkHttp and kotlinx.serialization

Retrofit turns an annotated Kotlin interface into an HTTP client; OkHttp does the actual networking (connections, TLS, caching, interceptors); kotlinx.serialization converts JSON to Kotlin classes.
This guide covers setup, API declarations, JSON, OkHttp configuration, authentication and token refresh, error handling, retries, offline-first repositories, paging, uploads/downloads, testing and security.
It assumes the version catalog from [Project setup](01-project-setup.md), DI from [Hilt](08-hilt.md) and coroutines/Flow from [Kotlin Flow](06-kotlin-flow.md).

## Table of Contents

1. [How the pieces fit](#1-how-the-pieces-fit)
2. [Setup](#2-setup)
3. [Building the Retrofit instance](#3-building-the-retrofit-instance)
4. [Declaring the API interface](#4-declaring-the-api-interface)
5. [JSON with kotlinx.serialization](#5-json-with-kotlinxserialization)
6. [Configuring OkHttp](#6-configuring-okhttp)
7. [Authentication and token refresh](#7-authentication-and-token-refresh)
8. [Error handling](#8-error-handling)
9. [Cancellation, timeouts and retries](#9-cancellation-timeouts-and-retries)
10. [Repositories: Retrofit plus Room](#10-repositories-retrofit-plus-room)
11. [Hilt NetworkModule](#11-hilt-networkmodule)
12. [Pagination](#12-pagination)
13. [File upload and download](#13-file-upload-and-download)
14. [Testing](#14-testing)
15. [Security](#15-security)
16. [Alternative: Ktor client](#16-alternative-ktor-client)
17. [Legacy you will still see](#17-legacy-you-will-still-see)
18. [Common pitfalls](#18-common-pitfalls)
19. [Cheat sheet](#19-cheat-sheet)
20. [Official references](#20-official-references)

---

## 1. How the pieces fit

```
ViewModel ──> Repository ──> ApiService (Retrofit interface)
                  │                 │
                  │           Retrofit: builds requests from annotations,
                  │           converts bodies with a Converter (kotlinx.serialization)
                  │                 │
                  │           OkHttpClient: interceptors ─> cache ─> connection pool ─> TLS ─> network
                  │
                  └──> Room (local cache / single source of truth, see 09-room.md)
```

| Layer | Responsibility | You configure |
|---|---|---|
| API interface | Declares endpoints, parameters, return types | Annotations, DTO types |
| Retrofit | Base URL, converters, call adapters | `Retrofit.Builder` |
| OkHttp | Timeouts, headers, auth, logging, caching, pinning | `OkHttpClient.Builder` |
| Converter | JSON (or protobuf, XML, scalars) <-> Kotlin | `Json { ... }` config |
| Repository | Error mapping, caching, DTO -> domain mapping | Your code |

Versions: Retrofit 3.x and OkHttp 5.x are the current major lines. For everything shown here, the APIs are the same as Retrofit 2.x / OkHttp 4.x (the Kotlin package is still `retrofit2` and `okhttp3`); the most visible difference is MockWebServer's new `mockwebserver3` module (section 14). Check the changelogs when upgrading an existing project.

---

## 2. Setup

### Dependencies

Catalog aliases are defined in [Project setup](01-project-setup.md):

```toml
[libraries]
retrofit = { module = "com.squareup.retrofit2:retrofit", version.ref = "retrofit" }
retrofit-converter-kotlinx-serialization = { module = "com.squareup.retrofit2:converter-kotlinx-serialization", version.ref = "retrofit" }
okhttp-bom = { module = "com.squareup.okhttp3:okhttp-bom", version.ref = "okhttp" }
okhttp = { module = "com.squareup.okhttp3:okhttp" }                     # version from the BOM
okhttp-logging = { module = "com.squareup.okhttp3:logging-interceptor" }
okhttp-mockwebserver = { module = "com.squareup.okhttp3:mockwebserver3" }
kotlinx-serialization-json = { module = "org.jetbrains.kotlinx:kotlinx-serialization-json", version.ref = "kotlinxSerialization" }

[plugins]
kotlin-serialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }
```

Module `build.gradle.kts`:

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.kotlin.serialization)   // generates serializers for @Serializable classes
}

android {
    buildFeatures { buildConfig = true }       // BuildConfig is off by default since AGP 8

    defaultConfig {
        buildConfigField("String", "BASE_URL", "\"https://api.example.com/v1/\"")
    }
    buildTypes {
        debug {
            buildConfigField("String", "BASE_URL", "\"https://staging.api.example.com/v1/\"")
        }
    }
}

dependencies {
    implementation(libs.retrofit)
    implementation(libs.retrofit.converter.kotlinx.serialization)   // first-party converter
    implementation(platform(libs.okhttp.bom))                       // aligns okhttp + logging-interceptor
    implementation(libs.okhttp)
    implementation(libs.okhttp.logging)
    implementation(libs.kotlinx.serialization.json)

    testImplementation(platform(libs.okhttp.bom))
    testImplementation(libs.okhttp.mockwebserver)
    testImplementation(libs.kotlinx.coroutines.test)
}
```

Notes:

- Retrofit already depends on OkHttp; declaring OkHttp explicitly (ideally through its BOM) keeps `okhttp` and `logging-interceptor` on the same version.
- The kotlinx-serialization converter used to be a third-party artifact (`com.jakewharton.retrofit:retrofit2-kotlinx-serialization-converter`); it is now shipped by Retrofit as `com.squareup.retrofit2:converter-kotlinx-serialization`. Use the first-party one.
- The Kotlin serialization plugin version follows the Kotlin version; the runtime library (`kotlinx-serialization-json`) has its own version.

### Manifest permission

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />
    <!-- Optional, only if you check connectivity yourself -->
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <application
        android:networkSecurityConfig="@xml/network_security_config"
        ... >
    </application>
</manifest>
```

`INTERNET` is a normal permission (granted at install, no runtime prompt). Without it every request fails with `SecurityException` / `UnknownHostException`-style errors.

### Cleartext (HTTP) traffic and network security config

Since API 28, cleartext HTTP is **blocked by default**. Production traffic should be HTTPS only. For local development (an emulator talking to a server on your machine at `10.0.2.2`), allow cleartext **only in debug** by overriding the resource per build type:

`src/main/res/xml/network_security_config.xml` (release and default):

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <base-config cleartextTrafficPermitted="false" />
</network-security-config>
```

`src/debug/res/xml/network_security_config.xml` (debug overrides main):

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <base-config cleartextTrafficPermitted="false" />
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="false">10.0.2.2</domain>   <!-- emulator -> host localhost -->
        <domain includeSubdomains="false">localhost</domain>
    </domain-config>
    <!-- Trust user-installed CAs in debug only, e.g. for Charles/Proxyman/mitmproxy -->
    <debug-overrides>
        <trust-anchors>
            <certificates src="user" />
        </trust-anchors>
    </debug-overrides>
</network-security-config>
```

Avoid `android:usesCleartextTraffic="true"` on the whole app; it is a blunt switch that is easy to ship to production by accident.

---

## 3. Building the Retrofit instance

```kotlin
val json = Json {
    ignoreUnknownKeys = true
    explicitNulls = false
}

val okHttpClient = OkHttpClient.Builder()
    .addInterceptor(HttpLoggingInterceptor().apply {
        level = if (BuildConfig.DEBUG) HttpLoggingInterceptor.Level.BODY else HttpLoggingInterceptor.Level.NONE
    })
    .build()

val retrofit = Retrofit.Builder()
    .baseUrl(BuildConfig.BASE_URL)                                      // must end with "/"
    .client(okHttpClient)
    .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
    .build()

val userApi: UserApi = retrofit.create()                                // reified retrofit2.create extension
```

Imports worth knowing: `retrofit2.converter.kotlinx.serialization.asConverterFactory`, `okhttp3.MediaType.Companion.toMediaType`, `retrofit2.create`.

In an app you build this once in a Hilt module (section 11). **Create one `OkHttpClient` and one `Retrofit` per API host**, and reuse them: each `OkHttpClient` owns a connection pool and thread pool. If you need a variant (different timeouts, no auth), derive it with `okHttpClient.newBuilder()`, which shares the pool.

### Base URL and relative paths

| `baseUrl` | Endpoint | Resolved URL |
|---|---|---|
| `https://api.example.com/v1/` | `@GET("users")` | `https://api.example.com/v1/users` |
| `https://api.example.com/v1/` | `@GET("/users")` | `https://api.example.com/users` (leading slash = host root) |
| `https://api.example.com/v1` | anything | Throws: base URL must end in `/` |
| any | `@GET("https://cdn.example.com/x")` or `@Url` | The absolute URL is used as is |

Rule of thumb: base URL ends with `/`, endpoint paths have **no** leading `/`.

---

## 4. Declaring the API interface

Use `suspend` functions. Retrofit runs the call on OkHttp's threads and resumes your coroutine; you do not need `withContext(Dispatchers.IO)`.

```kotlin
interface UserApi {

    // ---- GET ----
    @GET("users")
    suspend fun getUsers(
        @Query("page") page: Int,
        @Query("per_page") perPage: Int = 20,
        @Query("sort") sort: String? = null,         // null query params are omitted
    ): PageDto<UserDto>

    @GET("users/{id}")
    suspend fun getUser(@Path("id") id: Long): UserDto

    @GET("users")
    suspend fun getUsersByIds(@Query("ids") ids: List<Long>): List<UserDto>   // ?ids=1&ids=2&ids=3

    @GET("search/users")
    suspend fun searchUsers(@QueryMap filters: Map<String, String>): List<UserDto>

    @GET("users")
    suspend fun getActiveUsers(@Query("active") active: Boolean): List<UserDto>  // ?active=true

    // ---- POST / PUT / PATCH / DELETE ----
    @POST("users")
    suspend fun createUser(@Body request: CreateUserRequest): UserDto

    @PUT("users/{id}")                                // full replacement
    suspend fun replaceUser(@Path("id") id: Long, @Body user: UpdateUserRequest): UserDto

    @PATCH("users/{id}")                              // partial update: send only changed fields
    suspend fun patchUser(@Path("id") id: Long, @Body patch: PatchUserRequest): UserDto

    @DELETE("users/{id}")
    suspend fun deleteUser(@Path("id") id: Long): Response<Unit>   // 204 No Content safe

    // ---- Form-encoded ----
    @FormUrlEncoded
    @POST("oauth/token")
    suspend fun login(
        @Field("username") username: String,
        @Field("password") password: String,
        @Field("grant_type") grantType: String = "password",
    ): TokenResponse

    // ---- Headers ----
    @Headers("Accept: application/json", "Cache-Control: no-cache")
    @GET("me")
    suspend fun getMe(): UserDto

    @GET("me")
    suspend fun getMeWithToken(@Header("Authorization") bearer: String): UserDto

    @GET("reports")
    suspend fun getReports(@HeaderMap headers: Map<String, String>): List<ReportDto>

    // ---- Dynamic URL ----
    @GET
    suspend fun getByUrl(@Url url: String): PageDto<UserDto>       // e.g. "next" links from the server
}
```

### Parameter annotations

| Annotation | Goes into | Notes |
|---|---|---|
| `@Path("id")` | URL path segment `{id}` | Value is URL-encoded; `encoded = true` to pass pre-encoded values |
| `@Query("q")` | Query string | `null` omits the parameter; `List` repeats it; `encoded = true` available |
| `@QueryMap` | Many query params | `Map<String, String>`; null values are not allowed |
| `@Body` | Request body | Serialized with the converter; cannot combine with `@Field`/`@Part` |
| `@Field` / `@FieldMap` | `application/x-www-form-urlencoded` body | Requires `@FormUrlEncoded` on the method |
| `@Part` / `@PartMap` | `multipart/form-data` body | Requires `@Multipart` (section 13) |
| `@Header("Name")` | One request header | `null` omits it |
| `@Headers(...)` | Static headers on the method | Does not replace headers with the same name; adds |
| `@HeaderMap` | Many headers | `Map<String, String>` |
| `@Url` | Full or relative URL | Method annotation then has no path: `@GET` |
| `@Streaming` | Response body not buffered | For large downloads (section 13) |
| `@Tag` | Attaches a typed tag to the OkHttp `Request` | Read it in interceptors |

### Return types: `T` vs `Response<T>`

| Return type | On 2xx | On 4xx/5xx | On network failure | Use when |
|---|---|---|---|---|
| `suspend fun x(): T` | Returns the body | Throws `HttpException` | Throws `IOException` | Default; error handling centralized (section 8) |
| `suspend fun x(): Response<T>` | `isSuccessful = true`, `body()` | Returns, `isSuccessful = false`, `errorBody()` | Throws `IOException` | You need headers, status codes (e.g. 304, 201 + `Location`), or empty bodies |
| `suspend fun x(): Response<Unit>` / `Unit` | Body ignored | As above | Throws | `DELETE`, 204 No Content |
| `Call<T>` | - | - | - | Legacy callback style or synchronous `execute()` (section 17) |

A `suspend fun x(): UserDto` that receives a 204 or an empty body fails (Retrofit cannot produce a non-null `UserDto`). Use `Response<Unit>`, `Unit`, or a nullable type for endpoints that may return no body.

### Request bodies other than JSON objects

- **Raw string body**: a `String` `@Body` goes through the JSON converter and is sent as a JSON *string literal* (`"..."`), not as raw JSON. Send a `RequestBody` instead: `jsonString.toRequestBody("application/json".toMediaType())`, or add `converter-scalars` before the JSON converter.
- **Dynamic JSON**: kotlinx.serialization cannot serialize `Map<String, Any>`. Use `JsonObject` / `buildJsonObject { put("email", email) }` as the `@Body` type.
- **Partial updates (PATCH)**: use a DTO whose fields are nullable with `null` defaults; with `explicitNulls = false`, unset fields are omitted from the JSON (section 5).

### Skipping auth for some endpoints (`Invocation`)

Retrofit tags each OkHttp request with an `Invocation` describing the interface method. A custom annotation lets interceptors treat endpoints differently:

```kotlin
@Target(AnnotationTarget.FUNCTION)
@Retention(AnnotationRetention.RUNTIME)
annotation class NoAuth

interface AuthApi {
    @NoAuth @POST("auth/login")
    suspend fun login(@Body body: LoginRequest): TokenResponse
}

// In an interceptor:
val skipAuth = chain.request().tag(Invocation::class.java)
    ?.method()?.isAnnotationPresent(NoAuth::class.java) == true
```

---

## 5. JSON with kotlinx.serialization

### DTOs

```kotlin
@Serializable
data class UserDto(
    val id: Long,
    val name: String,
    val email: String,
    @SerialName("avatar_url") val avatarUrl: String? = null,
    @SerialName("created_at") val createdAt: String,          // ISO-8601; convert when mapping
    val role: RoleDto = RoleDto.USER,
)

@Serializable
enum class RoleDto {
    @SerialName("admin") ADMIN,
    @SerialName("user") USER,
}

@Serializable
data class CreateUserRequest(val name: String, val email: String, val phone: String? = null)

@Serializable
data class PatchUserRequest(val name: String? = null, val email: String? = null)

@Serializable
data class PageDto<T>(
    val data: List<T>,
    val page: Int,
    @SerialName("total_pages") val totalPages: Int,
)

@Serializable
data class ApiErrorBody(val code: String? = null, val message: String? = null)
```

Generic classes like `PageDto<T>` work: the converter resolves `PageDto<UserDto>` from the method's return type.

### The `Json` configuration

```kotlin
val networkJson = Json {
    ignoreUnknownKeys = true     // server adds a field -> app does not crash
    coerceInputValues = true     // null or unknown enum for a non-null field with a default -> use the default
    explicitNulls = false        // missing nullable fields decode as null; nulls are not encoded
    // encodeDefaults = false    // (default) properties equal to their default are not sent
    // isLenient = false         // keep strict; lenient parsing hides server bugs
    // prettyPrint = false       // never in production
}
```

| Option | Default | Why change it |
|---|---|---|
| `ignoreUnknownKeys` | `false` | Almost always `true` for client apps: APIs evolve by adding fields |
| `coerceInputValues` | `false` | Tolerate `null` for non-null fields with defaults and unknown enum values (fallback to the default) |
| `explicitNulls` | `true` | `false` makes nullable properties optional on decode and omits nulls on encode (good for PATCH). Caveat: you can no longer send an explicit `null` to clear a field; use `JsonObject` for that |
| `encodeDefaults` | `false` | Set `true` if the server requires every field to be present |
| `classDiscriminator` | `"type"` | For polymorphic sealed hierarchies where the server uses another key |
| `namingStrategy` | none | `JsonNamingStrategy.SnakeCase` maps `avatarUrl` <-> `avatar_url` globally (experimental API); explicit `@SerialName` is clearer |

Create one `Json` instance and share it (provide it from Hilt); building a `Json` per call is wasteful.

### Polymorphism with sealed classes

```kotlin
@Serializable
sealed interface FeedItemDto {
    @Serializable @SerialName("post")
    data class Post(val id: Long, val text: String) : FeedItemDto

    @Serializable @SerialName("ad")
    data class Ad(val id: Long, val imageUrl: String) : FeedItemDto
}
// JSON: {"type":"post","id":1,"text":"hi"}
```

Unknown `type` values throw; if the server can add types, decode to `JsonObject` first or provide a default deserializer via a `SerializersModule`.

### DTO vs domain models

Keep network DTOs separate from domain and database models:

```kotlin
fun UserDto.toDomain(): User = User(
    id = id,
    name = name,
    email = email,
    avatarUrl = avatarUrl,
    createdAt = Instant.parse(createdAt),
    isAdmin = role == RoleDto.ADMIN,
)

fun UserDto.toEntity(): UserEntity = /* see 09-room.md */ TODO()
```

| Model | Shaped by | Annotations |
|---|---|---|
| DTO (`UserDto`) | The server's JSON | `@Serializable`, `@SerialName` |
| Entity (`UserEntity`) | Your database schema | `@Entity`, `@ColumnInfo` |
| Domain (`User`) | What the app needs | None |

The server renaming a field then changes one DTO and one mapper, not your UI.

### Alternatives: Moshi and Gson

- **Moshi** (`converter-moshi`) is a solid choice, especially in existing codebases; use its Kotlin codegen (works with KSP) rather than reflection.
- **Gson** (`converter-gson`) is legacy for Kotlin: it uses reflection, ignores Kotlin nullability and default values (non-null properties can end up `null` at runtime), and needs ProGuard/R8 keep rules. Avoid it in new code.

---

## 6. Configuring OkHttp

```kotlin
val client = OkHttpClient.Builder()
    .connectTimeout(15, TimeUnit.SECONDS)   // TCP + TLS handshake
    .readTimeout(30, TimeUnit.SECONDS)      // max gap between bytes read
    .writeTimeout(30, TimeUnit.SECONDS)     // max gap between bytes written
    .callTimeout(60, TimeUnit.SECONDS)      // whole call including redirects and retries (0 = none)
    .addInterceptor(headersInterceptor)
    .addInterceptor(authInterceptor)
    .addInterceptor(loggingInterceptor)     // last application interceptor: logs final headers
    .authenticator(tokenAuthenticator)      // section 7
    .cache(Cache(File(context.cacheDir, "http_cache"), 20L * 1024 * 1024))
    .build()
```

OkHttp's defaults are 10 s connect/read/write and no call timeout. Connection pooling, HTTP/2, gzip and retry-on-connection-failure are on by default; you rarely need to tune `ConnectionPool`.

### Interceptors vs network interceptors

```kotlin
.addInterceptor(appInterceptor)            // application interceptor
.addNetworkInterceptor(networkInterceptor) // network interceptor
```

| | Application interceptor (`addInterceptor`) | Network interceptor (`addNetworkInterceptor`) |
|---|---|---|
| Called | Once per call | Once per network request (again for each redirect/retry) |
| Sees cached responses | Yes (may never hit the network) | No, only real network traffic |
| Sees redirects | Only the final response | Each hop |
| Sees OkHttp-added headers (`Accept-Encoding: gzip`, `Host`) | No | Yes |
| Can short-circuit (return without `proceed`) | Yes | No, must call `proceed` once |
| Typical uses | Auth headers, common headers, logging of what your app sent, mock responses | Rewriting `Cache-Control` from the server, logging actual wire traffic, network metrics |

Interceptors must only throw `IOException` (or subclasses). Throwing other exception types from an interceptor in an asynchronous call (which is what `suspend` functions use) crashes the app on OkHttp's thread instead of reaching your `catch`.

### Common headers interceptor

```kotlin
class HeadersInterceptor @Inject constructor(
    @ApplicationContext private val context: Context,
) : Interceptor {
    private val userAgent = "MyApp/${BuildConfig.VERSION_NAME} (Android ${Build.VERSION.RELEASE})"

    override fun intercept(chain: Interceptor.Chain): Response =
        chain.proceed(
            chain.request().newBuilder()
                .header("User-Agent", userAgent)
                .header("Accept", "application/json")
                .header("Accept-Language", Locale.getDefault().toLanguageTag())
                .build()
        )
}
```

`header()` replaces an existing value; `addHeader()` appends another value with the same name.

### Auth header interceptor

```kotlin
class AuthInterceptor @Inject constructor(
    private val tokenStore: TokenStore,
) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val request = chain.request()
        val skip = request.tag(Invocation::class.java)?.method()?.isAnnotationPresent(NoAuth::class.java) == true
        val token = tokenStore.accessToken
        if (skip || token == null) return chain.proceed(request)

        return chain.proceed(
            request.newBuilder().header("Authorization", "Bearer $token").build()
        )
    }
}
```

The token source must be readable synchronously and cheaply (an in-memory value), because interceptors run on OkHttp's threads for every request. See section 7 for `TokenStore`.

### Logging

```kotlin
val logging = HttpLoggingInterceptor().apply {
    level = if (BuildConfig.DEBUG) HttpLoggingInterceptor.Level.BODY else HttpLoggingInterceptor.Level.NONE
    redactHeader("Authorization")
    redactHeader("Cookie")
}
```

| Level | Logs |
|---|---|
| `NONE` | Nothing (release) |
| `BASIC` | Method, URL, status, duration, size |
| `HEADERS` | Plus headers |
| `BODY` | Plus bodies (buffers them in memory) |

Never log bodies or tokens in release builds: logs are readable via `adb` and end up in bug reports. `BODY` also buffers entire responses, which defeats `@Streaming` downloads.

### HTTP caching

OkHttp implements a standards-compliant HTTP cache. It only caches what the server allows via `Cache-Control` / `ETag` / `Last-Modified`.

```kotlin
.cache(Cache(File(context.cacheDir, "http_cache"), 20L * 1024 * 1024))   // 20 MB
```

If the server sends no caching headers and you still want short-lived caching, rewrite the response in a **network** interceptor (an application interceptor would be too late, the cache has already decided):

```kotlin
class ForceCacheNetworkInterceptor : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val response = chain.proceed(chain.request())
        return if (chain.request().method == "GET" && response.isSuccessful) {
            response.newBuilder()
                .header("Cache-Control", CacheControl.Builder().maxAge(5, TimeUnit.MINUTES).build().toString())
                .removeHeader("Pragma")
                .build()
        } else response
    }
}
```

To read stale cached data when offline, an application interceptor can set `CacheControl.FORCE_CACHE` (or `maxStale`) on requests when there is no connectivity. For real offline support, prefer persisting data in Room (section 10): an HTTP cache is opaque, expires, and cannot be queried.

| Need | Use |
|---|---|
| Reduce bandwidth for resources the server marks cacheable | OkHttp `Cache` |
| App works offline, data is queryable and observable | Room as single source of truth |
| Images | Coil (has its own memory/disk cache) |

### Certificate pinning (briefly)

Pinning rejects TLS certificates that do not match known public keys, defending against compromised or user-installed CAs.

```kotlin
val pinner = CertificatePinner.Builder()
    .add("api.example.com", "sha256/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=")  // current key
    .add("api.example.com", "sha256/BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB=")  // backup key
    .build()

OkHttpClient.Builder().certificatePinner(pinner)
```

Alternatively declare `<pin-set>` with an `expiration` in the network security config. Pinning has a real operational cost: if the server rotates keys and the app does not have the new pin, **every installed version stops working**. Always pin at least one backup key, coordinate with whoever runs the backend, and only pin where the threat model requires it (banking, health, enterprise).

---

## 7. Authentication and token refresh

The usual scheme: a short-lived **access token** sent on every request, and a long-lived **refresh token** used to get a new access token when the server returns 401.

| Component | Role |
|---|---|
| `TokenStore` | Holds tokens in memory, persists them (DataStore) |
| `AuthInterceptor` | Adds `Authorization: Bearer <access>` to requests (section 6) |
| `Authenticator` | Called by OkHttp on **401**; refreshes and retries the request |
| Separate refresh client | Calls the refresh endpoint without the authenticator (no recursion) |

### Token store

```kotlin
@Serializable
data class Tokens(val accessToken: String, val refreshToken: String)

interface TokenStore {
    val accessToken: String?
    val refreshToken: String?
    fun save(tokens: Tokens)
    fun clear()
}

@Singleton
class DataStoreTokenStore @Inject constructor(
    private val dataStore: DataStore<Preferences>,
    @ApplicationScope private val scope: CoroutineScope,
) : TokenStore {

    @Volatile private var cached: Tokens? = null

    init {
        // Load once at startup; persisted values could also be encrypted with a Keystore-backed key
        scope.launch {
            dataStore.data.first().let { prefs ->
                val a = prefs[ACCESS]; val r = prefs[REFRESH]
                if (a != null && r != null && cached == null) cached = Tokens(a, r)
            }
        }
    }

    override val accessToken get() = cached?.accessToken
    override val refreshToken get() = cached?.refreshToken

    override fun save(tokens: Tokens) {
        cached = tokens
        scope.launch { dataStore.edit { it[ACCESS] = tokens.accessToken; it[REFRESH] = tokens.refreshToken } }
    }

    override fun clear() {
        cached = null
        scope.launch { dataStore.edit { it.remove(ACCESS); it.remove(REFRESH) } }
    }

    private companion object {
        val ACCESS = stringPreferencesKey("access_token")
        val REFRESH = stringPreferencesKey("refresh_token")
    }
}
```

The in-memory cache lets interceptors read the token synchronously. In a real app make sure the initial load completes before the first authenticated request (for example, await it in the splash/startup logic).

### Refresh API (synchronous `Call`)

The `Authenticator` runs synchronously on an OkHttp thread, so a blocking `Call.execute()` fits naturally:

```kotlin
interface AuthRefreshApi {
    @POST("auth/refresh")
    fun refresh(@Body body: RefreshRequest): Call<TokenResponse>   // not suspend: used from Authenticator
}

@Serializable data class RefreshRequest(@SerialName("refresh_token") val refreshToken: String)
@Serializable data class TokenResponse(
    @SerialName("access_token") val accessToken: String,
    @SerialName("refresh_token") val refreshToken: String,
)
```

### Authenticator with synchronization

Several requests may fail with 401 at the same time. Only one of them should refresh; the others should wait and then retry with the new token.

```kotlin
@Singleton
class TokenAuthenticator @Inject constructor(
    private val tokenStore: TokenStore,
    private val refreshApi: AuthRefreshApi,          // built on a client WITHOUT this authenticator
    private val sessionEvents: SessionEvents,        // e.g. a SharedFlow the UI observes to log out
) : Authenticator {

    private val lock = Any()

    override fun authenticate(route: Route?, response: Response): Request? {
        // Give up after one retry to avoid infinite loops
        if (response.priorResponseCount() >= 1) return null

        val failedToken = response.request.header("Authorization")?.removePrefix("Bearer ")

        synchronized(lock) {
            val current = tokenStore.accessToken

            // Another thread already refreshed while we waited for the lock: just retry
            if (current != null && current != failedToken) {
                return response.request.withBearer(current)
            }

            val refreshToken = tokenStore.refreshToken ?: return null.also { sessionEvents.expired() }

            val refreshed = try {
                refreshApi.refresh(RefreshRequest(refreshToken)).execute()
            } catch (e: IOException) {
                return null                                   // network problem: surface the 401
            }

            if (!refreshed.isSuccessful) {
                tokenStore.clear()
                sessionEvents.expired()
                return null
            }

            val body = refreshed.body() ?: return null
            tokenStore.save(Tokens(body.accessToken, body.refreshToken))
            return response.request.withBearer(body.accessToken)
        }
    }

    private fun Request.withBearer(token: String) =
        newBuilder().header("Authorization", "Bearer $token").build()

    private fun Response.priorResponseCount(): Int {
        var count = 0
        var prior = priorResponse
        while (prior != null) { count++; prior = prior.priorResponse }
        return count
    }
}
```

Why these details matter:

- **`synchronized` + "did someone else refresh?" check**: prevents N parallel refreshes, which many servers punish by revoking the refresh token (rotation).
- **Returning `null`** tells OkHttp to give up; the original 401 then reaches your code as `HttpException(401)`.
- **Retry limit via `priorResponse`**: without it, a server that keeps returning 401 causes an endless loop.
- A `Mutex` is the coroutine equivalent of `synchronized`; use it if you refresh from suspend code instead (for example, a proactive refresh before expiry). Inside an `Authenticator` you are on a plain thread, so `synchronized` is correct and `runBlocking` is unnecessary when the refresh API is a `Call`.
- The `Authenticator` only runs on **401**. If your server signals expiry differently (403, or a 200 with an error body), handle that in an interceptor instead.

Wiring (also in section 11): `AuthRefreshApi` must be created from a Retrofit/OkHttp pair that has **no** `TokenAuthenticator`, otherwise a 401 from the refresh endpoint would recurse into itself.

---

## 8. Error handling

### What can go wrong

| Exception | Cause | Typical user message |
|---|---|---|
| `HttpException` (`retrofit2`) | Non-2xx response with a `suspend fun x(): T` | Depends on code: 401 log in again, 404 not found, 5xx try later |
| `IOException` | No connectivity, DNS failure, connection reset, timeout | "Check your connection" |
| `SocketTimeoutException` | Subclass of `IOException` | "Server is taking too long" |
| `UnknownHostException` | Subclass of `IOException`; often offline | "No internet connection" |
| `SerializationException` (kotlinx) | JSON does not match the DTO (missing required field, wrong type) | Generic error; this is a bug, log it |
| `CancellationException` | The coroutine was cancelled (user left the screen) | None: **must be rethrown** |
| Others (`IllegalArgumentException`, etc.) | Programming errors | Generic error; log it |

Order matters when catching: `SocketTimeoutException` and `UnknownHostException` are subclasses of `IOException`, so catch them **before** `IOException` if you want to distinguish them.

### A sealed result type

```kotlin
sealed interface NetworkResult<out T> {
    data class Success<out T>(val data: T) : NetworkResult<T>

    sealed interface Failure : NetworkResult<Nothing>
    data class HttpError(val code: Int, val body: ApiErrorBody?) : Failure
    data class NetworkError(val cause: IOException) : Failure
    data class SerializationError(val cause: SerializationException) : Failure
    data class UnknownError(val cause: Throwable) : Failure
}

inline fun <T, R> NetworkResult<T>.map(transform: (T) -> R): NetworkResult<R> = when (this) {
    is NetworkResult.Success -> NetworkResult.Success(transform(data))
    is NetworkResult.Failure -> this
}
```

`Loading` is deliberately **not** part of this type: loading is UI state, not the result of a call. Model it in your UI state ([ViewModel and UI state](05-viewmodel-ui-state.md)).

### `safeApiCall`

```kotlin
class ApiCaller @Inject constructor(private val json: Json) {

    suspend fun <T> call(block: suspend () -> T): NetworkResult<T> =
        try {
            NetworkResult.Success(block())
        } catch (e: CancellationException) {
            throw e                                            // never turn cancellation into an error
        } catch (e: HttpException) {
            NetworkResult.HttpError(e.code(), e.parseErrorBody(json))
        } catch (e: IOException) {
            NetworkResult.NetworkError(e)
        } catch (e: SerializationException) {
            NetworkResult.SerializationError(e)
        } catch (e: Exception) {
            NetworkResult.UnknownError(e)
        }
}

private fun HttpException.parseErrorBody(json: Json): ApiErrorBody? =
    response()?.errorBody()?.string()                          // can be read only once
        ?.takeIf { it.isNotBlank() }
        ?.let { raw -> runCatching { json.decodeFromString<ApiErrorBody>(raw) }.getOrNull() }
```

Usage in a repository:

```kotlin
class UserRemoteDataSource @Inject constructor(
    private val api: UserApi,
    private val apiCaller: ApiCaller,
) {
    suspend fun getUser(id: Long): NetworkResult<User> =
        apiCaller.call { api.getUser(id) }.map(UserDto::toDomain)
}
```

### When the endpoint returns `Response<T>`

```kotlin
suspend fun <T : Any> ApiCaller.callResponse(block: suspend () -> Response<T>): NetworkResult<T> =
    call {
        val response = block()
        if (response.isSuccessful) {
            response.body() ?: throw IOException("Empty body for ${response.raw().request.url}")
        } else {
            throw HttpException(response)                       // reuse the same mapping
        }
    }
```

### Mapping to messages for the UI

Keep string resources out of the data layer; map the failure to a UI message in the ViewModel:

```kotlin
fun NetworkResult.Failure.toUserMessage(): Int = when (this) {
    is NetworkResult.HttpError -> when (code) {
        400, 422 -> R.string.error_invalid_input
        401 -> R.string.error_session_expired
        403 -> R.string.error_forbidden
        404 -> R.string.error_not_found
        409 -> R.string.error_conflict
        429 -> R.string.error_too_many_requests
        in 500..599 -> R.string.error_server
        else -> R.string.error_generic
    }
    is NetworkResult.NetworkError -> when (cause) {
        is SocketTimeoutException -> R.string.error_timeout
        else -> R.string.error_no_connection
    }
    is NetworkResult.SerializationError, is NetworkResult.UnknownError -> R.string.error_generic
}
```

Prefer showing the server's `ApiErrorBody.message` when the API guarantees it is user-facing and localized.

### Using Kotlin's `Result` instead

`kotlin.Result` works if you do not need typed failures, but be careful: `runCatching { }` catches `CancellationException` too. If you use it in suspend code, rethrow cancellation:

```kotlin
suspend inline fun <T> suspendRunCatching(block: () -> T): Result<T> =
    try { Result.success(block()) }
    catch (e: CancellationException) { throw e }
    catch (e: Exception) { Result.failure(e) }
```

### Wrapped API responses

Some APIs wrap everything as `{"success": true, "data": ..., "message": ...}` and may even return HTTP 200 for failures. Unwrap in one place:

```kotlin
@Serializable
data class Envelope<T>(val success: Boolean, val data: T? = null, val message: String? = null)

class ApiEnvelopeException(message: String?) : IOException(message)   // IOException so it flows like network errors, or define your own Failure subtype

fun <T> Envelope<T>.unwrap(): T =
    if (success && data != null) data else throw ApiEnvelopeException(message)

// apiCaller.call { api.getUserEnvelope(id).unwrap() }
```

---

## 9. Cancellation, timeouts and retries

### Cancellation

Retrofit's `suspend` functions are cancellable: when the calling coroutine is cancelled (for example, `viewModelScope` is cleared when the user leaves), Retrofit cancels the underlying OkHttp call and the socket is released. Consequences:

- Launch network work in a lifecycle-bound scope (`viewModelScope`) so it stops when no longer needed.
- Work that must finish even if the user leaves (uploading a post, syncing) belongs in WorkManager ([Services and background work](11-services-background-work.md)) or an application-scoped `CoroutineScope`.
- Never swallow `CancellationException` (see section 8). A `catch (e: Exception)` without rethrowing it keeps a cancelled coroutine running and can update state for a screen that no longer exists.

### Timeouts

Use OkHttp timeouts for transport-level limits (section 6). For an end-to-end limit on a whole operation, including several calls, use `withTimeout`:

```kotlin
val profile = withTimeoutOrNull(10.seconds) {
    coroutineScope {
        val user = async { api.getUser(id) }
        val stats = async { api.getStats(id) }
        Profile(user.await().toDomain(), stats.await().toDomain())
    }
} ?: return NetworkResult.NetworkError(SocketTimeoutException("Profile load timed out"))
```

`withTimeout` throws `TimeoutCancellationException`, which is a `CancellationException`; `withTimeoutOrNull` returns `null` instead, which is usually easier to handle.

### Retry with exponential backoff

OkHttp already retries some connection failures silently (`retryOnConnectionFailure`, on by default). For application-level retries:

```kotlin
suspend fun <T> retryWithBackoff(
    maxAttempts: Int = 3,
    initialDelay: Duration = 500.milliseconds,
    maxDelay: Duration = 8.seconds,
    factor: Double = 2.0,
    shouldRetry: (Throwable) -> Boolean = ::isTransient,
    block: suspend () -> T,
): T {
    var delayFor = initialDelay
    repeat(maxAttempts - 1) {
        try {
            return block()
        } catch (e: CancellationException) {
            throw e
        } catch (e: Exception) {
            if (!shouldRetry(e)) throw e
        }
        // Jitter avoids many clients retrying in lockstep
        delay(delayFor + Random.nextLong(0, delayFor.inWholeMilliseconds / 2 + 1).milliseconds)
        delayFor = (delayFor * factor).coerceAtMost(maxDelay)
    }
    return block()   // last attempt: let the exception propagate
}

fun isTransient(e: Throwable): Boolean = when (e) {
    is HttpException -> e.code() == 408 || e.code() == 429 || e.code() in 500..599
    is IOException -> true
    else -> false
}

// Usage
val user = apiCaller.call { retryWithBackoff { api.getUser(id) } }
```

Rules:

- Only retry **idempotent** requests (GET, PUT, DELETE) or POSTs the server deduplicates (idempotency key header). Retrying a non-idempotent POST can create duplicates.
- Never retry 4xx (except 408/429): the request will fail again.
- For 429/503, honor the `Retry-After` header if the server sends it.
- For retries across app restarts or network changes, use WorkManager with a backoff policy.

You can also retry a Flow with `retryWhen { cause, attempt -> ... }` (see [Kotlin Flow](06-kotlin-flow.md)).

---

## 10. Repositories: Retrofit plus Room

For screens that should work offline or load instantly, make **Room the single source of truth** and the network a way to refresh it ([Room](09-room.md), section 12):

```kotlin
interface ArticleApi {
    @GET("articles") suspend fun getArticles(): List<ArticleDto>
    @PUT("articles/{id}/favorite") suspend fun setFavorite(@Path("id") id: Long, @Body body: FavoriteRequest): Response<Unit>
}

@Serializable data class FavoriteRequest(val favorite: Boolean)

class ArticleRepository @Inject constructor(
    private val api: ArticleApi,
    private val dao: ArticleDao,
    private val db: AppDatabase,
    private val apiCaller: ApiCaller,
) {
    /** UI observes this. Emits cached data immediately, then updates after refresh. */
    fun observeArticles(): Flow<List<Article>> =
        dao.observeAll()
            .map { list -> list.map(ArticleEntity::toDomain) }
            .distinctUntilChanged()

    /** Pull from network and write to the database. UI updates through the Flow above. */
    suspend fun refresh(): NetworkResult<Unit> =
        apiCaller.call { retryWithBackoff { api.getArticles() } }
            .map { dtos ->
                db.withTransaction {
                    dao.deleteAll()
                    dao.upsertAll(dtos.map(ArticleDto::toEntity))
                }
            }

    /** Optimistic local write, then push; roll back if the server rejects. */
    suspend fun toggleFavorite(id: Long, favorite: Boolean): NetworkResult<Unit> {
        dao.setFavorite(id, favorite)
        val result = apiCaller.call { api.setFavorite(id, FavoriteRequest(favorite)) }
        if (result is NetworkResult.HttpError) dao.setFavorite(id, !favorite)
        return result.map { }
    }
}
```

Note that `map` here calls a suspend function (`db.withTransaction`) inside its lambda; that compiles because `map` is `inline`.

The ViewModel combines the cached data with refresh status:

```kotlin
@HiltViewModel
class ArticlesViewModel @Inject constructor(
    private val repository: ArticleRepository,
) : ViewModel() {

    private val refreshState = MutableStateFlow<RefreshState>(RefreshState.Idle)

    val uiState: StateFlow<ArticlesUiState> =
        combine(repository.observeArticles(), refreshState) { articles, refresh ->
            ArticlesUiState(
                articles = articles,
                isRefreshing = refresh is RefreshState.Loading,
                errorMessage = (refresh as? RefreshState.Failed)?.message,
            )
        }.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), ArticlesUiState())

    init { refresh() }

    fun refresh() {
        if (refreshState.value is RefreshState.Loading) return
        viewModelScope.launch {
            refreshState.value = RefreshState.Loading
            refreshState.value = when (val r = repository.refresh()) {
                is NetworkResult.Success -> RefreshState.Idle
                is NetworkResult.Failure -> RefreshState.Failed(r.toUserMessage())
            }
        }
    }
}

sealed interface RefreshState {
    data object Idle : RefreshState
    data object Loading : RefreshState
    data class Failed(@StringRes val message: Int) : RefreshState
}

data class ArticlesUiState(
    val articles: List<Article> = emptyList(),
    val isRefreshing: Boolean = false,
    @StringRes val errorMessage: Int? = null,
)
```

When offline, the user still sees cached articles plus a non-blocking error; there is no full-screen error state unless the cache is empty.

### Choosing a data strategy

| Data | Strategy |
|---|---|
| Lists/details the user revisits, should work offline | Room as source of truth + refresh |
| Write actions that must reach the server eventually | Local write + WorkManager sync |
| One-off actions with immediate feedback (login, payment) | Direct network call, result to UI, no cache |
| Search results, highly volatile data | Network only, maybe in-memory cache |
| Large paged feeds | Paging 3 with `RemoteMediator` (section 12) |

---

## 11. Hilt NetworkModule

Provide one `Json`, the `OkHttpClient`s, `Retrofit` and the API services as singletons (see [Hilt](08-hilt.md)):

```kotlin
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class AuthenticatedClient
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class RefreshClient

@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {

    @Provides @Singleton
    fun provideJson(): Json = Json {
        ignoreUnknownKeys = true
        coerceInputValues = true
        explicitNulls = false
    }

    @Provides @Singleton
    fun provideLoggingInterceptor(): HttpLoggingInterceptor =
        HttpLoggingInterceptor().apply {
            level = if (BuildConfig.DEBUG) HttpLoggingInterceptor.Level.BODY else HttpLoggingInterceptor.Level.NONE
            redactHeader("Authorization")
        }

    /** Base client: shared pool, timeouts, cache. No auth. */
    @Provides @Singleton
    fun provideBaseOkHttpClient(@ApplicationContext context: Context): OkHttpClient =
        OkHttpClient.Builder()
            .connectTimeout(15, TimeUnit.SECONDS)
            .readTimeout(30, TimeUnit.SECONDS)
            .writeTimeout(30, TimeUnit.SECONDS)
            .cache(Cache(File(context.cacheDir, "http_cache"), 20L * 1024 * 1024))
            .build()

    /** Client for the token refresh endpoint: no Authenticator, avoids recursion. */
    @Provides @Singleton @RefreshClient
    fun provideRefreshClient(base: OkHttpClient, logging: HttpLoggingInterceptor): OkHttpClient =
        base.newBuilder()
            .addInterceptor(logging)
            .build()

    /** Client for normal API calls: auth header + refresh on 401. */
    @Provides @Singleton @AuthenticatedClient
    fun provideAuthenticatedClient(
        base: OkHttpClient,
        headers: HeadersInterceptor,
        auth: AuthInterceptor,
        authenticator: TokenAuthenticator,
        logging: HttpLoggingInterceptor,
    ): OkHttpClient =
        base.newBuilder()
            .addInterceptor(headers)
            .addInterceptor(auth)
            .addInterceptor(logging)          // last: logs the final request
            .authenticator(authenticator)
            .build()

    @Provides @Singleton
    fun provideRetrofit(@AuthenticatedClient client: OkHttpClient, json: Json): Retrofit =
        Retrofit.Builder()
            .baseUrl(BuildConfig.BASE_URL)
            .client(client)
            .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
            .build()

    @Provides @Singleton
    fun provideAuthRefreshApi(@RefreshClient client: OkHttpClient, json: Json): AuthRefreshApi =
        Retrofit.Builder()
            .baseUrl(BuildConfig.BASE_URL)
            .client(client)
            .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
            .build()
            .create()

    @Provides @Singleton
    fun provideUserApi(retrofit: Retrofit): UserApi = retrofit.create()

    @Provides @Singleton
    fun provideArticleApi(retrofit: Retrofit): ArticleApi = retrofit.create()
}

@Module
@InstallIn(SingletonComponent::class)
abstract class AuthModule {
    @Binds @Singleton
    abstract fun bindTokenStore(impl: DataStoreTokenStore): TokenStore
}
```

Notes:

- `HeadersInterceptor`, `AuthInterceptor` and `TokenAuthenticator` have `@Inject` constructors, so Hilt builds them without `@Provides`.
- `newBuilder()` shares the connection pool and dispatcher with the base client: cheap and recommended.
- If two different hosts are involved, provide a second `Retrofit` with a qualifier (`@Named` or a custom `@Qualifier`).
- Creating the `OkHttpClient` does some work (TLS setup) on first use. If you see it on the startup path, inject `dagger.Lazy<UserApi>` or `Provider<...>` where appropriate.
- In tests, replace this module with `@TestInstallIn` to point `BASE_URL` at MockWebServer (section 14).

---

## 12. Pagination

### Paging 3 with a network `PagingSource`

For infinite lists straight from the network:

```kotlin
class UsersPagingSource(
    private val api: UserApi,
    private val query: String?,
) : PagingSource<Int, UserDto>() {

    override suspend fun load(params: LoadParams<Int>): LoadResult<Int, UserDto> {
        val page = params.key ?: 1
        return try {
            val response = api.getUsers(page = page, perPage = params.loadSize, sort = query)
            LoadResult.Page(
                data = response.data,
                prevKey = if (page == 1) null else page - 1,
                nextKey = if (page >= response.totalPages) null else page + 1,
            )
        } catch (e: IOException) {
            LoadResult.Error(e)
        } catch (e: HttpException) {
            LoadResult.Error(e)
        }
    }

    override fun getRefreshKey(state: PagingState<Int, UserDto>): Int? =
        state.anchorPosition?.let { anchor ->
            state.closestPageToPosition(anchor)?.let { it.prevKey?.plus(1) ?: it.nextKey?.minus(1) }
        }
}

// ViewModel
val users: Flow<PagingData<User>> =
    Pager(PagingConfig(pageSize = 20, initialLoadSize = 20)) { UsersPagingSource(api, null) }
        .flow
        .map { paging -> paging.map(UserDto::toDomain) }
        .cachedIn(viewModelScope)
```

With page-number APIs, set `initialLoadSize = pageSize`. The default initial load is three pages' worth, and passing that as `per_page` for page 1 would make page 2 overlap.

In Compose, `val items = viewModel.users.collectAsLazyPagingItems()` and use `items.loadState` to show loading/error footers.

### Network + database (`RemoteMediator`)

For offline-capable paged lists, Room provides the `PagingSource` ([Room](09-room.md), section 13) and a `RemoteMediator` loads pages from the network into the database when the user scrolls to the end. Pager setup: `Pager(config, remoteMediator = ArticlesRemoteMediator(api, db)) { dao.pagingSource() }`. Store the next page key or cursor in a "remote keys" table. This is more code; use it when you need offline paging.

### Manual pagination (without Paging)

For short lists or "load more" buttons, a ViewModel holding `nextPage`, `isLoading` and the accumulated list in a `StateFlow` is perfectly fine. Guard against concurrent loads with a flag or a `Mutex`, and keep the state in the ViewModel, not in a repository singleton.

---

## 13. File upload and download

### Multipart upload

```kotlin
interface UploadApi {
    @Multipart
    @POST("users/{id}/avatar")
    suspend fun uploadAvatar(
        @Path("id") id: Long,
        @Part("description") description: RequestBody,
        @Part file: MultipartBody.Part,
    ): UploadResponse

    @Multipart
    @POST("attachments")
    suspend fun uploadMany(
        @PartMap fields: Map<String, @JvmSuppressWildcards RequestBody>,
        @Part files: List<MultipartBody.Part>,
    ): List<UploadResponse>
}
```

Building parts (modern OkHttp extension functions; `RequestBody.create(MediaType, String)` is deprecated):

```kotlin
val description = "Profile picture".toRequestBody("text/plain".toMediaType())

val file: File = /* a file in cacheDir/filesDir */
val filePart = MultipartBody.Part.createFormData(
    name = "file",
    filename = file.name,
    body = file.asRequestBody("image/jpeg".toMediaType()),
)

api.uploadAvatar(userId, description, filePart)
```

### Uploading from a content `Uri` (photo picker, SAF)

Do **not** try to convert a `content://` Uri into a file path (`MediaStore.Images.Media.DATA`): that column is deprecated and fails under scoped storage. Stream the content directly:

```kotlin
class ContentUriRequestBody(
    private val resolver: ContentResolver,
    private val uri: Uri,
) : RequestBody() {

    override fun contentType(): MediaType? = resolver.getType(uri)?.toMediaTypeOrNull()

    override fun contentLength(): Long =
        resolver.query(uri, arrayOf(OpenableColumns.SIZE), null, null, null)?.use { c ->
            if (c.moveToFirst() && !c.isNull(0)) c.getLong(0) else -1L
        } ?: -1L

    override fun writeTo(sink: BufferedSink) {
        val input = resolver.openInputStream(uri) ?: throw IOException("Cannot open $uri")
        input.source().use { source -> sink.writeAll(source) }   // okio.source
    }
}

fun Context.displayName(uri: Uri): String =
    contentResolver.query(uri, arrayOf(OpenableColumns.DISPLAY_NAME), null, null, null)?.use { c ->
        if (c.moveToFirst()) c.getString(0) else null
    } ?: "upload"

// Usage
val part = MultipartBody.Part.createFormData(
    "file",
    context.displayName(uri),
    ContentUriRequestBody(context.contentResolver, uri),
)
```

For upload progress, wrap the `RequestBody` and count bytes in `writeTo` with a forwarding `Sink`. For large uploads that must survive the user leaving the app, run them in a WorkManager worker (with a foreground notification for long transfers) ([Services and background work](11-services-background-work.md)).

### Streaming download

Without `@Streaming`, Retrofit reads the whole body into memory before returning. For files, stream it:

```kotlin
interface DownloadApi {
    @Streaming
    @GET
    suspend fun download(@Url url: String): ResponseBody
}

suspend fun DownloadApi.downloadTo(
    url: String,
    target: File,
    onProgress: (bytesRead: Long, total: Long) -> Unit = { _, _ -> },
) = withContext(Dispatchers.IO) {                 // reading the body is blocking I/O
    download(url).use { body ->
        val total = body.contentLength()          // -1 if unknown
        val tmp = File(target.parentFile, "${target.name}.part")
        body.byteStream().use { input ->
            tmp.outputStream().use { output ->
                val buffer = ByteArray(DEFAULT_BUFFER_SIZE)
                var read: Int
                var sum = 0L
                while (input.read(buffer).also { read = it } != -1) {
                    ensureActive()                // stop promptly on cancellation
                    output.write(buffer, 0, read)
                    sum += read
                    onProgress(sum, total)
                }
            }
        }
        if (!tmp.renameTo(target)) throw IOException("Could not move download into place")
    }
}
```

Notes:

- The `suspend` call returns once headers arrive; the body is then read with blocking I/O, hence `Dispatchers.IO`.
- Write to a temporary file and rename at the end so a cancelled download never leaves a truncated file at the final path.
- `HttpLoggingInterceptor` at `BODY` level buffers the whole response and defeats streaming; use `HEADERS` or less for download clients.
- For large user-visible downloads, consider `DownloadManager` (system UI, survives process death) or a WorkManager worker.

---

## 14. Testing

### Layers and tools

| What | Tool | Why |
|---|---|---|
| API interface + JSON parsing + interceptors | **MockWebServer** | Real HTTP over localhost; tests annotations, converters and headers |
| Repository logic | Fake `UserApi` (hand-written) + in-memory Room | Fast, deterministic, no HTTP |
| ViewModel | Fake repository | No network or database at all |
| Mapping functions | Plain unit tests | Pure functions |

Hand-written fakes are usually clearer than mocking frameworks for API interfaces. MockK is the common choice if you do need mocks; avoid mocking Retrofit's `Response` class.

### MockWebServer

OkHttp 5 ships MockWebServer as `mockwebserver3` (package `mockwebserver3`) with an immutable `MockResponse.Builder`. The older `mockwebserver` artifact (package `okhttp3.mockwebserver`, mutable `MockResponse().setResponseCode(...).setBody(...)`) still exists for OkHttp 4 projects. Small API details (`url` vs `requestUrl`, `close()` vs `shutdown()`) differ between them; adjust to the one you use.

```kotlin
class UserApiTest {

    private val server = MockWebServer()
    private val json = Json { ignoreUnknownKeys = true; explicitNulls = false }
    private lateinit var api: UserApi

    @Before
    fun setUp() {
        server.start()
        api = Retrofit.Builder()
            .baseUrl(server.url("/"))
            .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
            .build()
            .create()
    }

    @After
    fun tearDown() = server.close()

    @Test
    fun getUser_parsesBody_andCallsCorrectPath() = runTest {
        server.enqueue(
            MockResponse.Builder()
                .code(200)
                .addHeader("Content-Type", "application/json")
                .body("""{"id":1,"name":"Ada","email":"ada@x.io","created_at":"2026-01-01T00:00:00Z","extra":"ignored"}""")
                .build()
        )

        val user = api.getUser(1)

        assertEquals("Ada", user.name)
        assertNull(user.avatarUrl)
        val recorded = server.takeRequest()
        assertEquals("GET", recorded.method)
        assertEquals("/users/1", recorded.url.encodedPath)
    }

    @Test
    fun getUser_404_throwsHttpException() = runTest {
        server.enqueue(MockResponse.Builder().code(404).body("""{"message":"not found"}""").build())

        val error = assertFailsWith<HttpException> { api.getUser(99) }

        assertEquals(404, error.code())
    }

    @Test
    fun safeApiCall_mapsMalformedJson_toSerializationError() = runTest {
        server.enqueue(MockResponse.Builder().code(200).body("""{"id":"not-a-number"}""").build())

        val result = ApiCaller(json).call { api.getUser(1) }

        assertIs<NetworkResult.SerializationError>(result)
    }
}
```

Testing interceptors and the authenticator: build the real `OkHttpClient` with them, enqueue a `401` followed by a refresh response and a `200`, then assert with `takeRequest()` that the retried request carried the new `Authorization` header. MockWebServer also supports a `Dispatcher` to answer by path when request order is not deterministic.

`runTest` with MockWebServer uses real threads and real time for the HTTP part; that is fine (the call completes quickly). Do not use `advanceTimeBy` to simulate OkHttp timeouts.

### Fake API for repository tests

```kotlin
class FakeArticleApi : ArticleApi {
    var articles: List<ArticleDto> = emptyList()
    var failure: Throwable? = null

    override suspend fun getArticles(): List<ArticleDto> {
        failure?.let { throw it }
        return articles
    }

    override suspend fun setFavorite(id: Long, body: FavoriteRequest): Response<Unit> {
        failure?.let { throw it }
        return Response.success(Unit)
    }
}

@Test
fun refresh_offline_keepsCache() = runTest {
    val api = FakeArticleApi().apply { failure = IOException("offline") }
    val repo = ArticleRepository(api, db.articleDao(), db, ApiCaller(json))   // db = in-memory Room
    db.articleDao().upsertAll(listOf(cachedArticle))

    val result = repo.refresh()

    assertIs<NetworkResult.NetworkError>(result)
    assertEquals(1, repo.observeArticles().first().size)
}
```

To create an `HttpException` in a fake: `HttpException(Response.error<Any>(404, "".toResponseBody(null)))`.

---

## 15. Security

| Topic | Guidance |
|---|---|
| HTTPS | HTTPS only in production; cleartext only for debug local hosts via network security config (section 2) |
| Secrets in the APK | Anything in the APK (code, `BuildConfig`, resources, native libs) can be extracted. Real secrets (payment keys, admin API keys, third-party secret keys) must stay on **your server**; the app calls your backend, which calls the third party |
| `BuildConfig` fields | Good for **non-secret** config (base URLs, public/restricted API keys, feature flags). Read values from `local.properties` or Gradle properties / CI env vars so they are not committed; the Secrets Gradle Plugin automates this |
| Restricted keys | For keys that must ship (Maps, some SDKs), restrict them in the provider console by package name and signing certificate |
| Token storage | Keep tokens in DataStore (app-private storage), optionally encrypting values with a Keystore-backed key (for example via Tink). Jetpack Security's `EncryptedSharedPreferences` has been deprecated; do not start new code on it. Never store tokens in plain files on external storage |
| Logging | `HttpLoggingInterceptor` at `NONE` in release; `redactHeader("Authorization")` in debug |
| Pinning | Only where the threat model requires it, always with backup pins (section 6) |
| User-installed CAs | Not trusted by default since API 24; trust them only in `debug-overrides` |
| Input validation | Validate on the server; the client can be modified |
| R8 / ProGuard | kotlinx.serialization and Retrofit ship consumer rules for typical use; verify release builds (minified) actually work, especially with generic types and sealed hierarchies |

Example of non-secret config from `local.properties`:

```kotlin
// build.gradle.kts (module)
val localProps = Properties().apply {
    rootProject.file("local.properties").takeIf { it.exists() }?.inputStream()?.use(::load)
}

android {
    defaultConfig {
        buildConfigField("String", "MAPS_API_KEY", "\"${localProps.getProperty("MAPS_API_KEY", "")}\"")
    }
}
```

Headers such as `X-Content-Type-Options` or `X-Requested-With` are **response** headers or browser conventions; adding them to client requests does not make an Android app more secure.

---

## 16. Alternative: Ktor client

Ktor client (JetBrains) is a coroutine-first, multiplatform HTTP client. Instead of annotated interfaces you write calls directly (`client.get("users/$id").body<UserDto>()`), with plugins for content negotiation (kotlinx.serialization), auth (including bearer token refresh), logging, retries and timeouts, and pluggable engines (OkHttp on Android, Darwin on iOS). Choose it when you share networking code in a Kotlin Multiplatform module or prefer explicit request code over annotations; choose Retrofit for Android-only apps where its declarative interfaces, ecosystem and team familiarity are an advantage. Ktorfit offers Retrofit-style annotated interfaces on top of Ktor if you want both.

---

## 17. Legacy you will still see

### `Call<T>` with `enqueue`

Before suspend support, interfaces returned `Call<T>` and used callbacks:

```kotlin
// Legacy
@GET("users/{id}") fun getUser(@Path("id") id: Int): Call<User>

api.getUser(1).enqueue(object : Callback<User> {
    override fun onResponse(call: Call<User>, response: Response<User>) { /* check isSuccessful */ }
    override fun onFailure(call: Call<User>, t: Throwable) { /* network error */ }
})
```

Problems: callback nesting, manual cancellation (`call.cancel()`), easy leaks of Activity references, results delivered on the main thread with no structured error handling. Migrate by making the method `suspend` and returning `T` or `Response<T>`. If you must bridge, Retrofit provides `Call<T>.await()` / `awaitResponse()` extensions. `Call<Void>` becomes `Response<Unit>`. Synchronous `Call.execute()` is still legitimate inside an OkHttp `Authenticator` or a non-coroutine worker thread.

### RxJava call adapters

`adapter-rxjava2` / `adapter-rxjava3` let methods return `Single`, `Observable`, `Completable`. Fine in existing Rx codebases; for new code use `suspend` and `Flow`. `kotlinx-coroutines-rx3` helps with interop during migration.

### Gson converter

`GsonConverterFactory.create()` was the default in most tutorials. As noted in section 5, Gson ignores Kotlin nullability and default values and relies on reflection (R8 keep rules required). Migrate DTOs to `@Serializable` and swap the converter; both can coexist temporarily (add the kotlinx converter for new services built on a separate `Retrofit` instance).

### Other patterns to replace

| Legacy | Modern |
|---|---|
| `object ApiClient { val instance by lazy { Retrofit... } }` | Hilt `@Singleton` providers (section 11) |
| `LiveData<Resource<T>>` built in repositories with `enqueue` | `suspend` + `NetworkResult`, `StateFlow` UI state in the ViewModel |
| `Resource.Loading` inside the result type | Loading lives in UI state |
| `RequestBody.create(mediaType, content)` | `content.toRequestBody(mediaType)` |
| `"text/plain".toMediaTypeOrNull()` for constants | `"text/plain".toMediaType()` (throws on typos instead of silently `null`) |
| URI to file path via `MediaStore.Images.Media.DATA` | Stream from `ContentResolver` (section 13) |
| `EncryptedSharedPreferences` / plain `SharedPreferences` for tokens | DataStore (+ Keystore encryption if needed) |
| kapt-based Moshi codegen | Moshi codegen with KSP, or kotlinx.serialization |

---

## 18. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Base URL without trailing `/` | `IllegalArgumentException: baseUrl must end in /` | End base URL with `/` |
| Leading `/` in endpoint path | Version prefix (`/v1/`) silently dropped | No leading slash in `@GET("users")` |
| Missing `INTERNET` permission | Every call fails | Add it to the manifest |
| HTTP URL on API 28+ | `CLEARTEXT communication not permitted` | Use HTTPS; debug-only network security config for local hosts |
| `@Field` without `@FormUrlEncoded` (or `@Part` without `@Multipart`) | `IllegalArgumentException` when the interface method is first used | Add the method annotation; for JSON PATCH use `@Body` |
| Non-null return type for 204/empty body | Exception: body was null but declared non-null | `Response<Unit>`, `Unit` or nullable |
| `String` `@Body` expecting raw JSON | Server receives a quoted JSON string | Use `RequestBody` or `converter-scalars` |
| `Map<String, Any>` as `@Body` with kotlinx | Serializer not found | `JsonObject` / `buildJsonObject` or a DTO |
| Forgetting `ignoreUnknownKeys = true` | App crashes when the server adds a field | Configure `Json` once and share it |
| Forgetting the serialization Gradle plugin | `Serializer for class 'X' is not found` at runtime | Apply `kotlin.plugin.serialization` |
| Catching `Exception` in suspend code | Cancellation swallowed, ghost updates | Rethrow `CancellationException` |
| `runCatching` around suspend calls | Same as above | `suspendRunCatching` or explicit `try/catch` |
| Catching `IOException` before `SocketTimeoutException` | Timeout branch never reached | Catch the subclass first |
| New `OkHttpClient`/`Retrofit` per request | Thread and connection leaks, no connection reuse | Singletons; `newBuilder()` for variants |
| Throwing non-`IOException` from an interceptor | App crash on OkHttp thread | Throw `IOException` subclasses |
| Rewriting `Cache-Control` in an application interceptor | Cache never stores the response | Use a network interceptor |
| `BODY` logging in release | Tokens and personal data in logcat | `NONE` in release, `redactHeader` |
| `BODY` logging with downloads | Out-of-memory on large files | `HEADERS` or less on download clients |
| Authenticator without retry limit | Infinite 401 loop | Check `priorResponse` |
| Authenticator refresh call using the same client | Recursion / deadlock | Separate client without the authenticator |
| Parallel 401s each refreshing | Refresh token revoked, user logged out | `synchronized` + "already refreshed" check |
| Reading `errorBody()` twice | Second read is empty | Read once into a `String` |
| Retrying non-idempotent POSTs | Duplicate orders/messages | Retry only idempotent calls or use idempotency keys |
| Converting content `Uri` to a file path | Fails on modern Android | Stream from `ContentResolver` |
| Secrets in `BuildConfig` or resources | Extracted from the APK | Keep secrets server-side |
| Network calls from a ViewModel without a repository | Hard to test, no caching | Repository + data source |
| Not testing a minified (R8) release build | Serialization or Retrofit failures only in release | Run release builds in CI/QA |

---

## 19. Cheat sheet

```kotlin
// build.gradle.kts
plugins { alias(libs.plugins.kotlin.serialization) }
dependencies {
    implementation(libs.retrofit)
    implementation(libs.retrofit.converter.kotlinx.serialization)
    implementation(libs.okhttp.logging)
    implementation(libs.kotlinx.serialization.json)
    testImplementation(libs.okhttp.mockwebserver)
}

// DTO
@Serializable data class ItemDto(val id: Long, @SerialName("item_name") val name: String, val tag: String? = null)

// API
interface ItemApi {
    @GET("items") suspend fun list(@Query("page") page: Int): List<ItemDto>
    @GET("items/{id}") suspend fun get(@Path("id") id: Long): ItemDto
    @POST("items") suspend fun create(@Body body: ItemDto): ItemDto
    @DELETE("items/{id}") suspend fun delete(@Path("id") id: Long): Response<Unit>
}

// Retrofit
val json = Json { ignoreUnknownKeys = true; coerceInputValues = true; explicitNulls = false }
val api: ItemApi = Retrofit.Builder()
    .baseUrl("https://api.example.com/v1/")
    .client(OkHttpClient.Builder().addInterceptor(authInterceptor).authenticator(authenticator).build())
    .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
    .build()
    .create()

// Safe call
try { NetworkResult.Success(api.get(1)) }
catch (e: CancellationException) { throw e }
catch (e: HttpException) { NetworkResult.HttpError(e.code(), null) }
catch (e: IOException) { NetworkResult.NetworkError(e) }
catch (e: SerializationException) { NetworkResult.SerializationError(e) }
```

| Need | Use |
|---|---|
| Path segment | `@Path("id")` |
| Query param (optional) | `@Query("q") q: String? = null` |
| Many query params | `@QueryMap` |
| JSON body | `@Body dto` |
| Form body | `@FormUrlEncoded` + `@Field` |
| File upload | `@Multipart` + `@Part MultipartBody.Part` |
| Per-call header | `@Header("X")` |
| Header on every call | Interceptor |
| Refresh token on 401 | `Authenticator` + separate refresh client |
| Status code / headers / empty body | `Response<T>` |
| Big download | `@Streaming` + `ResponseBody` + `Dispatchers.IO` |
| Absolute or "next" URL | `@Url` |
| Offline support | Room as source of truth + `refresh()` |
| Infinite list | Paging 3 `PagingSource` / `RemoteMediator` |
| Test HTTP layer | MockWebServer |
| Test repository / ViewModel | Fakes |

---

## 20. Official references

- [Retrofit](https://square.github.io/retrofit/) and [Retrofit changelog](https://github.com/square/retrofit/blob/trunk/CHANGELOG.md)
- [Retrofit kotlinx.serialization converter](https://github.com/square/retrofit/tree/trunk/retrofit-converters/kotlinx-serialization)
- [OkHttp](https://square.github.io/okhttp/) (interceptors, caching, HTTPS, certificate pinning)
- [OkHttp changelog](https://square.github.io/okhttp/changelogs/changelog/)
- [MockWebServer](https://github.com/square/okhttp/tree/master/mockwebserver)
- [kotlinx.serialization guide](https://github.com/Kotlin/kotlinx.serialization/blob/master/docs/serialization-guide.md) and [JSON configuration](https://github.com/Kotlin/kotlinx.serialization/blob/master/docs/json.md)
- [Android: Connect to the network](https://developer.android.com/develop/connectivity/network-ops/connecting)
- [Android: Network security configuration](https://developer.android.com/privacy-and-security/security-config)
- [Android: Data layer](https://developer.android.com/topic/architecture/data-layer) and [Offline-first apps](https://developer.android.com/topic/architecture/data-layer/offline-first)
- [Paging 3: Load and display paged data](https://developer.android.com/topic/libraries/architecture/paging/v3-paged-data) and [Page from network and database](https://developer.android.com/topic/libraries/architecture/paging/v3-network-db)
- [Ktor client](https://ktor.io/docs/client-create-new-application.html)
