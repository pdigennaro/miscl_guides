# Room: Local Persistence with SQLite

Room is the Jetpack persistence library: a thin, type-safe layer over SQLite that verifies your SQL at compile time, maps rows to Kotlin classes, and exposes queries as `suspend` functions and `Flow`s.
This guide covers setup with KSP, entities, DAOs, relationships, migrations, observation semantics, offline-first repositories and testing.
It assumes the version catalog from [Project setup](01-project-setup.md), Hilt from [Hilt](08-hilt.md) and Flow basics from [Kotlin Flow](06-kotlin-flow.md).

## Table of Contents

1. [Why Room and when to use it](#1-why-room-and-when-to-use-it)
2. [Setup: KSP and the Room Gradle plugin](#2-setup-ksp-and-the-room-gradle-plugin)
3. [Entities](#3-entities)
4. [DAOs](#4-daos)
5. [The database class and providing it with Hilt](#5-the-database-class-and-providing-it-with-hilt)
6. [Relationships](#6-relationships)
7. [Type converters](#7-type-converters)
8. [Observing data with Flow](#8-observing-data-with-flow)
9. [Transactions](#9-transactions)
10. [Migrations](#10-migrations)
11. [Prepopulating a database](#11-prepopulating-a-database)
12. [Repository pattern and offline-first](#12-repository-pattern-and-offline-first)
13. [Paging large lists](#13-paging-large-lists)
14. [Testing](#14-testing)
15. [Room and Kotlin Multiplatform](#15-room-and-kotlin-multiplatform)
16. [Legacy you will still see](#16-legacy-you-will-still-see)
17. [Best practices](#17-best-practices)
18. [Common pitfalls](#18-common-pitfalls)
19. [Cheat sheet](#19-cheat-sheet)
20. [Official references](#20-official-references)

---

## 1. Why Room and when to use it

Room has three building blocks:

| Component | What it is | Annotation |
|---|---|---|
| Entity | A Kotlin class mapped to a table | `@Entity` |
| DAO (Data Access Object) | An interface (or abstract class) whose methods become SQL | `@Dao` |
| Database | The holder of the connection; lists entities and exposes DAOs | `@Database` |

What you get over raw SQLite (`SQLiteOpenHelper`):

- **Compile-time SQL verification**: typos in table/column names and type mismatches fail the build, not the app.
- **No cursor boilerplate**: rows map to data classes automatically.
- **Coroutines and Flow**: `suspend` DAO functions run off the main thread; `Flow` queries re-emit when the underlying tables change.
- **Migrations** (manual and automatic) with schema export and a test helper.
- **Testability**: in-memory databases for fast tests.

### Choosing a local storage option

| Need | Use |
|---|---|
| Structured, relational or queryable data (lists, search, joins, offline cache) | **Room** |
| A handful of key/value settings or a small typed object (theme, onboarding flag, auth token) | **DataStore** (Preferences or typed) |
| Large binary files (images, video, downloads) | Files in `filesDir` / `cacheDir`; store only the **path** in Room |
| Data shared with other apps | `ContentProvider` / MediaStore |
| Shared code across Android/iOS/desktop | Room KMP (section 15) or SQLDelight |

---

## 2. Setup: KSP and the Room Gradle plugin

Room's annotation processor runs through **KSP** (Kotlin Symbol Processing). kapt is legacy and much slower; do not use it in new code.

### Version catalog entries

These aliases are defined in [Project setup](01-project-setup.md); shown here for reference (versions live in `[versions]`, do not hard-code them):

```toml
[libraries]
androidx-room-runtime = { module = "androidx.room:room-runtime", version.ref = "room" }
androidx-room-ktx     = { module = "androidx.room:room-ktx",     version.ref = "room" }
androidx-room-compiler = { module = "androidx.room:room-compiler", version.ref = "room" }
androidx-room-paging  = { module = "androidx.room:room-paging",  version.ref = "room" }
androidx-room-testing = { module = "androidx.room:room-testing", version.ref = "room" }

[plugins]
ksp  = { id = "com.google.devtools.ksp", version.ref = "ksp" }
room = { id = "androidx.room", version.ref = "room" }
```

### Module `build.gradle.kts`

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.ksp)
    alias(libs.plugins.room)
}

android {
    // ...
    sourceSets {
        // Makes exported schemas available to MigrationTestHelper in instrumented tests
        getByName("androidTest").assets.srcDir("$projectDir/schemas")
    }
}

room {
    // Where Room writes one JSON file per database version. Commit this folder to git.
    schemaDirectory("$projectDir/schemas")
}

dependencies {
    implementation(libs.androidx.room.runtime)
    implementation(libs.androidx.room.ktx)      // withTransaction and coroutine helpers
    ksp(libs.androidx.room.compiler)

    // Optional
    implementation(libs.androidx.room.paging)   // PagingSource return types
    androidTestImplementation(libs.androidx.room.testing) // MigrationTestHelper
}
```

Notes:

- **Room Gradle plugin** (`androidx.room`) replaces the old `ksp { arg("room.schemaLocation", ...) }` setup. It configures schema export correctly per variant and keeps builds cacheable. Use either the plugin or the KSP arg, not both.
- **`room-ktx`**: in recent Room versions much of the coroutine API lives in `room-runtime` itself; adding `room-ktx` is harmless and still the place where `withTransaction` historically lives. Check the release notes of your Room version.
- **Kotlin code generation**: Room can generate Kotlin instead of Java with KSP (`ksp { arg("room.generateKotlin", "true") }`); newer versions do this by default. It enables Kotlin-specific features such as value classes in entities.
- Room's KSP version must match your Kotlin version (the KSP version encodes the Kotlin version it targets). See [Project setup](01-project-setup.md).

---

## 3. Entities

An entity is a class annotated with `@Entity`; each instance is a row.

```kotlin
@Entity(
    tableName = "users",
    indices = [
        Index(value = ["email"], unique = true),        // fast lookup + uniqueness
        Index(value = ["last_name", "first_name"]),      // composite index for sorting/filtering
    ],
)
data class UserEntity(
    @PrimaryKey(autoGenerate = true)
    val id: Long = 0,                                    // 0 = "not set yet"; Room assigns the rowid

    @ColumnInfo(name = "first_name")
    val firstName: String,

    @ColumnInfo(name = "last_name")
    val lastName: String,

    val email: String,

    val age: Int,

    @ColumnInfo(name = "is_active", defaultValue = "1")
    val isActive: Boolean = true,

    @ColumnInfo(name = "created_at")
    val createdAt: Instant,                              // needs a TypeConverter, see section 7

    @Embedded(prefix = "addr_")
    val address: Address? = null,
) {
    @Ignore
    val fullName: String = "$firstName $lastName"        // not stored
}

data class Address(
    val street: String,
    val city: String,
    @ColumnInfo(name = "zip_code") val zipCode: String,
)
```

### Entity annotations

| Annotation | Purpose | Notes |
|---|---|---|
| `@Entity(tableName, indices, foreignKeys, primaryKeys)` | Marks a table | Default table name = class name (case-insensitive in SQLite). Set `tableName` explicitly so renaming the class does not rename the table. |
| `@PrimaryKey(autoGenerate = true)` | Primary key | With `autoGenerate`, use `Long` and default `0`; Room treats `0` as "insert a new id". |
| `primaryKeys = ["a", "b"]` | Composite key | Declared on `@Entity`, used for cross-reference tables. |
| `@ColumnInfo(name, defaultValue, typeAffinity, collate)` | Customize column | Use `name` for snake_case columns; `defaultValue` matters for migrations. |
| `@Ignore` | Field not persisted | Must have a default value (or be in the class body). |
| `@Embedded(prefix)` | Flatten another class into this table's columns | Use `prefix` to avoid column name clashes. If the embedded object is nullable and all its columns are null, Room returns `null`. |
| `Index(value, unique)` | Index on columns | Speeds up `WHERE`/`ORDER BY`/joins; slows writes slightly. |
| `@Fts4` | Full-text search table | For search-as-you-type over text. |

### Choosing a primary key

| Situation | Key choice |
|---|---|
| Data created locally only | `@PrimaryKey(autoGenerate = true) val id: Long = 0` |
| Data mirrored from a server | Use the **server id** as the primary key (no `autoGenerate`). This makes upserts idempotent. |
| Data created offline, synced later | A client-generated UUID `String` key (stable before and after sync) |
| Join tables | Composite key `primaryKeys = ["userId", "groupId"]` |

### Nullability is part of the schema

A Kotlin `String` becomes `TEXT NOT NULL`; `String?` becomes `TEXT`. Room validates the real schema against the entity at open time, so changing nullability is a schema change that needs a migration.

### Keep entities separate from domain models (usually)

Entities are a persistence detail. For anything non-trivial, map them to domain models at the repository boundary:

```kotlin
fun UserEntity.toDomain() = User(id = id, name = fullName, email = email, isActive = isActive)
fun User.toEntity(createdAt: Instant) = UserEntity(/* ... */)
```

In very small apps using the entity directly in the UI is acceptable; the cost of mapping grows less than the cost of an entity leaking `@ColumnInfo` concerns everywhere.

---

## 4. DAOs

A DAO declares database operations. Room generates the implementation.

```kotlin
@Dao
interface UserDao {

    // Observation: returns a cold Flow that re-emits whenever "users" changes
    @Query("SELECT * FROM users ORDER BY last_name, first_name")
    fun observeAll(): Flow<List<UserEntity>>

    @Query("SELECT * FROM users WHERE id = :id")
    fun observeById(id: Long): Flow<UserEntity?>

    // One-shot reads: suspend functions
    @Query("SELECT * FROM users WHERE id = :id")
    suspend fun getById(id: Long): UserEntity?

    @Query("SELECT * FROM users WHERE age BETWEEN :minAge AND :maxAge")
    suspend fun getByAgeRange(minAge: Int, maxAge: Int): List<UserEntity>

    @Query("SELECT * FROM users WHERE id IN (:ids)")           // collection params expand automatically
    suspend fun getByIds(ids: List<Long>): List<UserEntity>

    @Query("SELECT * FROM users WHERE first_name LIKE '%' || :query || '%' OR last_name LIKE '%' || :query || '%'")
    fun search(query: String): Flow<List<UserEntity>>

    @Query("SELECT COUNT(*) FROM users")
    fun observeCount(): Flow<Int>

    // Projection into a smaller class (columns matched by name)
    @Query("SELECT id, first_name, last_name FROM users")
    fun observeNames(): Flow<List<UserName>>

    // Writes
    @Insert(onConflict = OnConflictStrategy.ABORT)
    suspend fun insert(user: UserEntity): Long                  // returns the new rowid

    @Insert(onConflict = OnConflictStrategy.IGNORE)
    suspend fun insertAll(users: List<UserEntity>): List<Long>  // -1 for ignored rows

    @Upsert
    suspend fun upsert(user: UserEntity)

    @Upsert
    suspend fun upsertAll(users: List<UserEntity>)

    @Update
    suspend fun update(user: UserEntity): Int                   // number of rows updated

    @Delete
    suspend fun delete(user: UserEntity): Int

    @Query("UPDATE users SET is_active = :active WHERE id = :id")
    suspend fun setActive(id: Long, active: Boolean)

    @Query("DELETE FROM users WHERE id = :id")
    suspend fun deleteById(id: Long)

    @Query("DELETE FROM users")
    suspend fun deleteAll()
}

data class UserName(
    val id: Long,
    @ColumnInfo(name = "first_name") val firstName: String,
    @ColumnInfo(name = "last_name") val lastName: String,
)
```

### Which return type?

| You want | Signature | Threading |
|---|---|---|
| Read once | `suspend fun x(): T` / `T?` / `List<T>` | Room moves it off the main thread |
| Observe changes | `fun x(): Flow<T>` (not `suspend`) | Query runs on Room's executor; collect anywhere |
| Write | `suspend fun insert/update/delete/upsert` | Off main thread |
| Paged list | `fun x(): PagingSource<Int, T>` | See section 13 |
| Blocking call (rare: inside a `Worker`, migration, or `@Transaction` body you control) | plain `fun x(): T` | Throws if called on the main thread |

You do **not** need `withContext(Dispatchers.IO)` around `suspend` DAO calls: Room already dispatches them to its own query/transaction executors. Wrapping them is harmless but redundant.

### `@Insert` conflict strategies

| Strategy | On a unique/PK conflict | Typical use |
|---|---|---|
| `ABORT` (default) | Throws `SQLiteConstraintException`, rolls back the statement | Inserting new data that must not exist yet |
| `IGNORE` | Skips the row, returns `-1` as its rowid | "Insert if missing" |
| `REPLACE` | **Deletes** the old row, then inserts the new one | Rarely what you want (see below) |
| `ROLLBACK`, `FAIL` | Deprecated (behave poorly with Room's transactions) | Do not use |

`REPLACE` is a delete-then-insert. That fires `ON DELETE CASCADE` on child rows (silently wiping them), changes the rowid if it was auto-generated, and resets columns you did not provide. Prefer `@Upsert`.

### `@Upsert`

`@Upsert` tries an insert and, on a primary-key or unique-index conflict, performs an **update** of the existing row instead. Children are not cascaded, and the row keeps its identity. It is the right default for "save this server data locally".

### Multimap return types

For simple joins without defining a relation class, Room can return a map:

```kotlin
@Query(
    "SELECT * FROM users " +
    "JOIN orders ON users.id = orders.user_id"
)
fun observeUsersWithOrders(): Flow<Map<UserEntity, List<OrderEntity>>>
```

Use `@Relation` (section 6) when you need nesting deeper than one level or reuse across queries.

### `@RawQuery` (dynamic SQL)

When the query shape is only known at runtime (user-built filters, dynamic sort columns), use `@RawQuery`. You lose compile-time verification, so keep it to the cases that need it, and **always** bind values with `?` placeholders rather than string concatenation.

```kotlin
@Dao
interface UserDao {
    @RawQuery(observedEntities = [UserEntity::class])   // required for Flow so Room knows what to observe
    fun observeRaw(query: SupportSQLiteQuery): Flow<List<UserEntity>>

    @RawQuery
    suspend fun getRaw(query: SupportSQLiteQuery): List<UserEntity>
}

enum class SortColumn(val sql: String) { NAME("last_name"), AGE("age") }

fun buildUserQuery(minAge: Int?, sort: SortColumn): SupportSQLiteQuery {
    val args = mutableListOf<Any>()
    val sql = buildString {
        append("SELECT * FROM users")
        if (minAge != null) { append(" WHERE age > ?"); args += minAge }
        append(" ORDER BY ${sort.sql} ASC")          // column names cannot be bound: whitelist via enum
    }
    return SimpleSQLiteQuery(sql, args.toTypedArray())
}
```

### DAO as interface vs abstract class

Interfaces are the default. Use an `abstract class` DAO only if you need a constructor parameter (Room can pass the `RoomDatabase`) or protected helpers. Both support concrete methods annotated with `@Transaction` (section 9).

---

## 5. The database class and providing it with Hilt

```kotlin
@Database(
    entities = [
        UserEntity::class,
        OrderEntity::class,
        ProductEntity::class,
    ],
    version = 3,
    exportSchema = true,                       // default true; requires schemaDirectory (section 2)
    autoMigrations = [
        AutoMigration(from = 2, to = 3),
    ],
)
@TypeConverters(Converters::class)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao
    abstract fun orderDao(): OrderDao
    abstract fun productDao(): ProductDao

    companion object {
        const val NAME = "app.db"
    }
}
```

### One instance per process

Opening a database is expensive and multiple instances of the same file break invalidation tracking (Flows stop updating correctly). The database **must** be a singleton. With Hilt this is a `@Singleton` provider (see [Hilt](08-hilt.md)):

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {

    @Provides
    @Singleton
    fun provideDatabase(@ApplicationContext context: Context): AppDatabase =
        Room.databaseBuilder(context, AppDatabase::class.java, AppDatabase.NAME)
            .addMigrations(MIGRATION_1_2)
            // .fallbackToDestructiveMigrationOnDowngrade(dropAllTables = true)  // see section 10
            .build()

    // DAOs are cheap accessors; no need to scope them
    @Provides fun provideUserDao(db: AppDatabase): UserDao = db.userDao()
    @Provides fun provideOrderDao(db: AppDatabase): OrderDao = db.orderDao()
    @Provides fun provideProductDao(db: AppDatabase): ProductDao = db.productDao()
}
```

`Room.databaseBuilder` only configures the database; the file is actually opened lazily on the first query (on a background thread), so providing it from Hilt does not block startup.

### Without Hilt (manual singleton)

If you are not using DI, the classic double-checked singleton is fine:

```kotlin
abstract class AppDatabase : RoomDatabase() {
    // ...
    companion object {
        @Volatile private var instance: AppDatabase? = null

        fun get(context: Context): AppDatabase =
            instance ?: synchronized(this) {
                instance ?: Room.databaseBuilder(
                    context.applicationContext,      // never hold an Activity context
                    AppDatabase::class.java,
                    NAME,
                ).build().also { instance = it }
            }
    }
}
```

### Useful builder options

| Option | Purpose |
|---|---|
| `.addMigrations(...)` | Manual migrations (section 10) |
| `.addCallback(object : RoomDatabase.Callback() { onCreate / onOpen })` | Seed data, enable pragmas |
| `.createFromAsset("db/seed.db")` / `.createFromFile(file)` | Prepopulate (section 11) |
| `.fallbackToDestructiveMigration(dropAllTables = true)` | Wipe instead of migrate (section 10) |
| `.setQueryCoroutineContext(...)` | Custom dispatcher for queries (rarely needed) |
| `.setJournalMode(...)` | WAL is the default on modern devices; leave it |
| `.allowMainThreadQueries()` | **Tests only.** Never in production code |

### Multiple databases

Rare, but valid (for example, a disposable cache database you can delete independently). Give each a distinct class and file; use qualifiers only if two providers return the same type:

```kotlin
@Database(entities = [EventEntity::class], version = 1)
abstract class AnalyticsDb : RoomDatabase() {
    abstract fun eventDao(): EventDao
}

@Provides @Singleton
fun provideAnalyticsDb(@ApplicationContext context: Context): AnalyticsDb =
    Room.databaseBuilder(context, AnalyticsDb::class.java, "analytics.db").build()

@Provides fun provideEventDao(db: AnalyticsDb): EventDao = db.eventDao()
```

Because `AppDatabase` and `AnalyticsDb` are different types, Hilt needs no qualifiers here. DAOs are distinct types too, so repositories inject `UserDao` and `EventDao` without qualifiers.

---

## 6. Relationships

Room does not support object references between entities (lazy loading on the main thread would be a performance trap). Instead you model relationships with foreign keys and load them with intermediate classes annotated with `@Embedded` + `@Relation`.

Every query returning a class with `@Relation` should be annotated with `@Transaction`: Room runs one query for the parent and one per relation, and the transaction guarantees a consistent snapshot.

### One-to-one

```kotlin
@Entity(tableName = "users")
data class UserEntity(@PrimaryKey val userId: Long, val name: String)

@Entity(
    tableName = "libraries",
    foreignKeys = [ForeignKey(
        entity = UserEntity::class,
        parentColumns = ["userId"],
        childColumns = ["ownerId"],
        onDelete = ForeignKey.CASCADE,
    )],
    indices = [Index(value = ["ownerId"], unique = true)],   // unique => at most one library per user
)
data class LibraryEntity(@PrimaryKey val libraryId: Long, val ownerId: Long)

data class UserWithLibrary(
    @Embedded val user: UserEntity,
    @Relation(parentColumn = "userId", entityColumn = "ownerId")
    val library: LibraryEntity?,
)

@Dao
interface UserLibraryDao {
    @Transaction
    @Query("SELECT * FROM users WHERE userId = :id")
    fun observeUserWithLibrary(id: Long): Flow<UserWithLibrary?>
}
```

### One-to-many

```kotlin
@Entity(tableName = "schools")
data class SchoolEntity(@PrimaryKey val schoolId: Long, val name: String)

@Entity(
    tableName = "students",
    foreignKeys = [ForeignKey(
        entity = SchoolEntity::class,
        parentColumns = ["schoolId"],
        childColumns = ["schoolId"],
        onDelete = ForeignKey.CASCADE,     // deleting a school deletes its students
    )],
    indices = [Index("schoolId")],         // index FK columns, or Room warns and joins get slow
)
data class StudentEntity(
    @PrimaryKey val studentId: Long,
    val name: String,
    val schoolId: Long,
)

data class SchoolWithStudents(
    @Embedded val school: SchoolEntity,
    @Relation(parentColumn = "schoolId", entityColumn = "schoolId")
    val students: List<StudentEntity>,
)

@Dao
interface SchoolDao {
    @Transaction
    @Query("SELECT * FROM schools ORDER BY name")
    fun observeSchoolsWithStudents(): Flow<List<SchoolWithStudents>>

    @Transaction
    @Query("SELECT * FROM schools WHERE schoolId = :id")
    suspend fun getSchoolWithStudents(id: Long): SchoolWithStudents?
}
```

`ForeignKey` actions: `CASCADE`, `SET_NULL` (child column must be nullable), `SET_DEFAULT`, `RESTRICT`, `NO_ACTION` (default). Room enables foreign key enforcement automatically.

### Many-to-many (junction table)

```kotlin
@Entity(tableName = "students")
data class StudentEntity(@PrimaryKey val studentId: Long, val name: String)

@Entity(tableName = "courses")
data class CourseEntity(@PrimaryKey val courseId: Long, val title: String)

@Entity(
    tableName = "student_course",
    primaryKeys = ["studentId", "courseId"],
    foreignKeys = [
        ForeignKey(entity = StudentEntity::class, parentColumns = ["studentId"], childColumns = ["studentId"], onDelete = ForeignKey.CASCADE),
        ForeignKey(entity = CourseEntity::class, parentColumns = ["courseId"], childColumns = ["courseId"], onDelete = ForeignKey.CASCADE),
    ],
    indices = [Index("courseId")],   // studentId is covered by the PK's leading column
)
data class StudentCourseCrossRef(val studentId: Long, val courseId: Long)

data class StudentWithCourses(
    @Embedded val student: StudentEntity,
    @Relation(
        parentColumn = "studentId",
        entityColumn = "courseId",
        associateBy = Junction(StudentCourseCrossRef::class),
    )
    val courses: List<CourseEntity>,
)

data class CourseWithStudents(
    @Embedded val course: CourseEntity,
    @Relation(
        parentColumn = "courseId",
        entityColumn = "studentId",
        associateBy = Junction(StudentCourseCrossRef::class),
    )
    val students: List<StudentEntity>,
)

@Dao
interface EnrollmentDao {
    @Insert(onConflict = OnConflictStrategy.IGNORE)
    suspend fun enroll(ref: StudentCourseCrossRef)

    @Delete
    suspend fun unenroll(ref: StudentCourseCrossRef)

    @Transaction
    @Query("SELECT * FROM students")
    fun observeStudentsWithCourses(): Flow<List<StudentWithCourses>>

    @Transaction
    @Query("SELECT * FROM courses WHERE courseId = :courseId")
    fun observeCourseWithStudents(courseId: Long): Flow<CourseWithStudents?>
}
```

`Junction` matches columns by name; if the cross-ref columns are named differently from the parent/entity columns, use `Junction(StudentCourseCrossRef::class, parentColumn = "student_ref", entityColumn = "course_ref")`.

### Nested relationships and partial loading

- **Nested**: a `@Relation` target can itself be a relation class (for example `UserWithPlaylistsAndSongs` containing `List<PlaylistWithSongs>`); specify `entity = PlaylistEntity::class` in `@Relation` when the field type is not an entity.
- **Partial**: `@Relation(..., projection = ["title"]) val courseTitles: List<String>` loads only one column.

### Choosing a relation strategy

| Need | Approach |
|---|---|
| Parent + children, reusable shape | `@Embedded` + `@Relation` + `@Transaction` |
| One-off flat join, aggregated values | `@Query` with `JOIN` into a projection data class |
| Simple 1:N grouping without a wrapper class | Multimap return type `Map<A, List<B>>` |
| Huge child lists | Query children separately with paging; do not load them via `@Relation` |

---

## 7. Type converters

SQLite stores only `INTEGER`, `REAL`, `TEXT`, `BLOB` (and `NULL`). Room handles primitives, `String`, `ByteArray`, enums (as their name) and `UUID` out of the box. For anything else, write a pair of `@TypeConverter` functions.

```kotlin
class Converters {

    // java.time.Instant <-> epoch millis
    // java.time requires API 26+ or core library desugaring (see 01-project-setup.md)
    @TypeConverter
    fun instantFromEpochMillis(value: Long?): Instant? = value?.let(Instant::ofEpochMilli)

    @TypeConverter
    fun instantToEpochMillis(instant: Instant?): Long? = instant?.toEpochMilli()

    // LocalDate <-> ISO-8601 text ("2026-12-08") sorts correctly as text
    @TypeConverter
    fun localDateFromString(value: String?): LocalDate? = value?.let(LocalDate::parse)

    @TypeConverter
    fun localDateToString(date: LocalDate?): String? = date?.toString()

    // List<String> <-> JSON text (safe with commas, quotes, empty strings)
    @TypeConverter
    fun stringListFromJson(value: String): List<String> = Json.decodeFromString(value)

    @TypeConverter
    fun stringListToJson(list: List<String>): String = Json.encodeToString(list)
}
```

Register them on the database (applies everywhere), or narrower on a DAO, entity, or field:

```kotlin
@Database(entities = [/* ... */], version = 1)
@TypeConverters(Converters::class)
abstract class AppDatabase : RoomDatabase()
```

### kotlinx-datetime and `kotlin.time.Instant`

For multiplatform-friendly code, prefer `kotlin.time.Instant` (in the Kotlin standard library since 2.1.20, still marked experimental in some Kotlin versions) or `kotlinx.datetime` types. Recent kotlinx-datetime releases moved their `Instant` to `kotlin.time.Instant`; check which one your project uses.

```kotlin
class TimeConverters {
    @TypeConverter
    fun fromEpochMillis(value: Long?): kotlin.time.Instant? =
        value?.let { kotlin.time.Instant.fromEpochMilliseconds(it) }

    @TypeConverter
    fun toEpochMillis(instant: kotlin.time.Instant?): Long? = instant?.toEpochMilliseconds()

    @TypeConverter
    fun fromIsoDate(value: String?): kotlinx.datetime.LocalDate? =
        value?.let { kotlinx.datetime.LocalDate.parse(it) }

    @TypeConverter
    fun toIsoDate(date: kotlinx.datetime.LocalDate?): String? = date?.toString()
}
```

### Converter guidelines

| Do | Avoid |
|---|---|
| Store timestamps as epoch millis (`INTEGER`): sortable, comparable, indexable | Storing `Date.toString()` or locale-formatted strings |
| Store `LocalDate` as ISO text | Storing local date-times without a zone when the meaning is an instant |
| Use JSON for small lists/maps that you never query inside | JSON blobs you then need to search: model a child table instead |
| Keep converters pure and fast | Network/disk access or heavy parsing in converters |
| Use `@ProvidedTypeConverter` + `.addTypeConverter(instance)` when a converter needs dependencies (for example a configured `Json`) | Global singletons inside converters |

Enums: Room stores them by `name`. Renaming an enum constant is then a data migration. If you want stability, write a converter that stores an explicit code.

---

## 8. Observing data with Flow

A DAO function returning `Flow<T>` gives you a **cold** stream: when collected, Room runs the query, emits the result, registers an observer with its `InvalidationTracker` on every table the query reads, and re-runs the query whenever any of those tables is modified (by Room, in this process).

```kotlin
@Query("SELECT * FROM users WHERE id = :id")
fun observeById(id: Long): Flow<UserEntity?>
```

### Semantics you must know

| Behavior | Consequence | Remedy |
|---|---|---|
| Invalidation is **per table**, not per row | Updating user 42 re-runs a query observing user 7 and emits an identical value | `.distinctUntilChanged()` |
| Every write to an observed table triggers a re-query | Many small writes = many re-queries and recompositions | Batch writes in one transaction (one invalidation at commit) |
| The Flow emits once immediately on collection | No need for a separate "initial load" call | - |
| A single-row query emits `null` if the row does not exist (when the type is nullable) | Model "not found" explicitly | Use `T?` return type |
| Queries in a relation/join observe **all** involved tables | Changes to any of them re-emit | Expected; still use `distinctUntilChanged()` |
| Writes made outside Room (raw `SQLiteDatabase`, another process) are not seen | Flows go stale | Use Room for all writes; for multi-process use `enableMultiInstanceInvalidation()` |
| Collection is cancelled with its scope | No leaks if collected in `viewModelScope` | Expose as `StateFlow` with `stateIn` |

### Exposing to the UI

Room Flows flow naturally into a ViewModel `StateFlow` (details in [ViewModel and UI state](05-viewmodel-ui-state.md) and [Kotlin Flow](06-kotlin-flow.md)):

```kotlin
@HiltViewModel
class UsersViewModel @Inject constructor(
    private val repository: UserRepository,
) : ViewModel() {

    private val query = MutableStateFlow("")

    @OptIn(FlowPreview::class, ExperimentalCoroutinesApi::class)   // debounce, flatMapLatest
    val uiState: StateFlow<UsersUiState> =
        query
            .debounce(300)
            .flatMapLatest { q -> repository.observeUsers(q) }   // cancels previous query on change
            .map { users -> UsersUiState.Content(users) as UsersUiState }
            .catch { emit(UsersUiState.Error(it.message ?: "Database error")) }
            .stateIn(
                scope = viewModelScope,
                started = SharingStarted.WhileSubscribed(5_000),
                initialValue = UsersUiState.Loading,
            )

    fun onQueryChange(value: String) { query.value = value }
}
```

`flatMapLatest` is the Flow equivalent of LiveData's `switchMap`; `combine` replaces `MediatorLiveData`:

```kotlin
val dashboard: StateFlow<DashboardData?> =
    combine(userRepository.observeUsers(), orderRepository.observeOrders()) { users, orders ->
        DashboardData(
            totalUsers = users.size,
            activeUsers = users.count { it.isActive },
            totalOrders = orders.size,
            recentOrders = orders.take(5),
        )
    }.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), null)
```

Collect it in Compose with `collectAsStateWithLifecycle()` (see [Compose state](03-compose-state.md)).

### Do filtering in SQL, not in Kotlin

```kotlin
// Prefer this: SQLite filters and the index is used
@Query("SELECT * FROM users WHERE age BETWEEN :min AND :max")
fun observeByAge(min: Int, max: Int): Flow<List<UserEntity>>

// Over this: loads the whole table on every change
val adults = dao.observeAll().map { list -> list.filter { it.age >= 18 } }
```

Small in-memory transforms (mapping to UI models, formatting) belong in Kotlin; selection, sorting, counting and aggregation belong in SQL.

---

## 9. Transactions

A transaction makes several operations atomic: either all are committed or none are. It also produces a single invalidation (one Flow re-emission instead of many) and is significantly faster for bulk writes.

### `@Transaction` on a DAO method

```kotlin
@Dao
interface OrderDao {
    @Insert suspend fun insertOrder(order: OrderEntity): Long
    @Insert suspend fun insertItems(items: List<OrderItemEntity>)
    @Query("UPDATE products SET stock = stock - :qty WHERE id = :productId")
    suspend fun decrementStock(productId: Long, qty: Int)

    @Transaction
    suspend fun placeOrder(order: OrderEntity, items: List<OrderItemEntity>): Long {
        val orderId = insertOrder(order)
        insertItems(items.map { it.copy(orderId = orderId) })
        items.forEach { decrementStock(it.productId, it.quantity) }
        return orderId
    }

    // Full refresh: replace the cached list atomically, observers see one change
    @Query("DELETE FROM orders") suspend fun clearOrders()
    @Upsert suspend fun upsertOrders(orders: List<OrderEntity>)

    @Transaction
    suspend fun replaceAll(orders: List<OrderEntity>) {
        clearOrders()
        upsertOrders(orders)
    }
}
```

### `withTransaction` across DAOs

When the atomic unit spans several DAOs (typically in a repository), use `RoomDatabase.withTransaction`:

```kotlin
class CheckoutRepository @Inject constructor(
    private val db: AppDatabase,
    private val orderDao: OrderDao,
    private val cartDao: CartDao,
    private val userDao: UserDao,
) {
    suspend fun checkout(userId: Long, items: List<OrderItemEntity>): Long =
        db.withTransaction {
            val orderId = orderDao.placeOrder(OrderEntity(userId = userId), items)
            cartDao.clear(userId)
            userDao.incrementOrderCount(userId)
            orderId                                  // value returned from withTransaction
        }
}
```

Rules:

- Throwing inside the block rolls everything back; the exception propagates.
- Do **not** do network calls or long work inside a transaction; it holds the write lock. Fetch first, then write in one short transaction.
- Nested `withTransaction` / `@Transaction` calls join the outer transaction.
- `@Transaction` on a `@Query` method that returns relations is about read consistency (section 6), not writes.

---

## 10. Migrations

When you change entities, you bump `version` in `@Database` and tell Room how to transform the old schema into the new one. If Room opens a database whose version has no migration path, it throws `IllegalStateException` (unless you configured a destructive fallback).

### Schema export first

With `exportSchema = true` and the Room Gradle plugin's `schemaDirectory`, every build writes `schemas/<db class>/<version>.json`. **Commit these files.** They are needed for auto-migrations, for `MigrationTestHelper`, and as a history of your schema.

### Decision table

| Change | Approach |
|---|---|
| Add a table, add a nullable column, add a column with `defaultValue` | `AutoMigration(from, to)` |
| Rename/delete a column or table | `AutoMigration` with an `AutoMigrationSpec` (`@RenameColumn`, `@DeleteColumn`, `@RenameTable`, `@DeleteTable`) |
| Change a column type, split/merge tables, transform data, add `NOT NULL` without default | Manual `Migration` |
| Pre-release / disposable cache data | Destructive fallback is acceptable |
| Shipped user data | Never destructive; always migrate and test |

### Auto-migrations

```kotlin
@Database(
    entities = [UserEntity::class, OrderEntity::class],
    version = 4,
    autoMigrations = [
        AutoMigration(from = 1, to = 2),                              // e.g. new table
        AutoMigration(from = 2, to = 3, spec = Migration2To3::class), // rename
        AutoMigration(from = 3, to = 4, spec = Migration3To4::class), // delete
    ],
)
abstract class AppDatabase : RoomDatabase() {

    @RenameColumn(tableName = "users", fromColumnName = "phone", toColumnName = "phone_number")
    class Migration2To3 : AutoMigrationSpec

    @DeleteColumn(tableName = "users", columnName = "legacy_flag")
    class Migration3To4 : AutoMigrationSpec {
        override fun onPostMigrate(db: SupportSQLiteDatabase) {
            // optional: data fix-ups after the schema change
        }
    }
}
```

Auto-migrations diff the exported JSON for the two versions. If Room cannot tell whether a column was renamed or deleted-and-added, the build fails and asks you for a spec.

### Manual migrations

```kotlin
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        // Entity field must be `val phoneNumber: String?` (nullable) to match a nullable column
        db.execSQL("ALTER TABLE users ADD COLUMN phone_number TEXT")
    }
}

val MIGRATION_2_3 = object : Migration(2, 3) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL(
            """
            CREATE TABLE IF NOT EXISTS addresses (
                id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
                user_id INTEGER NOT NULL,
                street TEXT NOT NULL,
                FOREIGN KEY(user_id) REFERENCES users(id) ON DELETE CASCADE
            )
            """.trimIndent()
        )
        db.execSQL("CREATE INDEX IF NOT EXISTS index_addresses_user_id ON addresses(user_id)")
    }
}

// Changing a column's type or nullability: SQLite cannot ALTER COLUMN, so recreate the table.
// (Independent example: a given version step uses either an AutoMigration or a manual Migration, not both.)
val MIGRATION_3_4 = object : Migration(3, 4) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL(
            """
            CREATE TABLE users_new (
                id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
                first_name TEXT NOT NULL,
                last_name TEXT NOT NULL,
                email TEXT NOT NULL,
                age INTEGER NOT NULL DEFAULT 0
            )
            """.trimIndent()
        )
        db.execSQL(
            """
            INSERT INTO users_new (id, first_name, last_name, email, age)
            SELECT id, first_name, last_name, email, COALESCE(age, 0) FROM users
            """.trimIndent()
        )
        db.execSQL("DROP TABLE users")
        db.execSQL("ALTER TABLE users_new RENAME TO users")
        db.execSQL("CREATE UNIQUE INDEX IF NOT EXISTS index_users_email ON users(email)")
    }
}

Room.databaseBuilder(context, AppDatabase::class.java, AppDatabase.NAME)
    .addMigrations(MIGRATION_1_2, MIGRATION_2_3, MIGRATION_3_4)
    .build()
```

Tips for manual migrations:

- Copy exact `CREATE TABLE` / `CREATE INDEX` statements from the exported schema JSON (`createSql` fields) so the result matches what Room validates, including index names (`index_<table>_<column>`).
- Room chains migrations: a user on version 1 runs 1->2->3->4. You may also provide shortcuts (`Migration(1, 4)`); Room picks the shortest path.
- Migrations run inside a transaction; you do not need to open one.
- Do not use DAOs or entity classes inside migrations: they reflect the *latest* schema, not the one being migrated.

### Destructive fallback (and its caveats)

```kotlin
Room.databaseBuilder(context, AppDatabase::class.java, AppDatabase.NAME)
    .fallbackToDestructiveMigration(dropAllTables = true)          // any missing path: wipe
    // .fallbackToDestructiveMigrationOnDowngrade(dropAllTables = true) // only on downgrade
    // .fallbackToDestructiveMigrationFrom(dropAllTables = true, 1, 2)  // only from these versions
    .build()
```

- It **deletes all user data** whenever a migration path is missing, silently. Fine during early development or for a pure cache that is re-fetched from the network; dangerous for anything the user created.
- Recent Room versions take a `dropAllTables` parameter and deprecate the no-argument overloads. `dropAllTables = true` also drops tables that are no longer in the schema.
- A common accident: forgetting to bump `version` while changing an entity. Room then fails with "Room cannot verify the data integrity" at open time. Bump the version and add a migration.

### Testing migrations with `MigrationTestHelper`

Requires `room-testing`, exported schemas, and the `androidTest` assets source set configured in section 2. Runs as an instrumented test.

```kotlin
@RunWith(AndroidJUnit4::class)
class MigrationTest {

    private val testDb = "migration-test"

    @get:Rule
    val helper = MigrationTestHelper(
        InstrumentationRegistry.getInstrumentation(),
        AppDatabase::class.java,
        listOf(AppDatabase.Migration3To4()),     // instances of auto-migration specs that need them
        FrameworkSQLiteOpenHelperFactory(),
    )

    @Test
    fun migrate1To2_keepsData() {
        helper.createDatabase(testDb, 1).use { db ->
            // Raw SQL against the version-1 schema
            db.execSQL("INSERT INTO users (id, first_name, last_name, email, age) VALUES (1, 'Ada', 'L', 'ada@x.io', 36)")
        }

        val db = helper.runMigrationsAndValidate(testDb, 2, true, MIGRATION_1_2)

        db.query("SELECT phone_number, email FROM users WHERE id = 1").use { c ->
            assertTrue(c.moveToFirst())
            assertTrue(c.isNull(0))
            assertEquals("ada@x.io", c.getString(1))
        }
    }

    @Test
    fun migrateAll_opensWithLatestSchema() {
        helper.createDatabase(testDb, 1).close()

        // Opens with the real builder and validates the final schema
        Room.databaseBuilder(
            InstrumentationRegistry.getInstrumentation().targetContext,
            AppDatabase::class.java,
            testDb,
        ).addMigrations(MIGRATION_1_2, MIGRATION_2_3, MIGRATION_3_4)
            .build()
            .apply { openHelper.writableDatabase.close() }
    }
}
```

`runMigrationsAndValidate(..., validateDroppedTables = true, ...)` compares the migrated schema to the exported JSON for the target version and fails on any mismatch. Auto-migrations are applied automatically by the helper.

---

## 11. Prepopulating a database

Ship initial data with the app either as a prebuilt database file or by seeding at creation.

### From an asset or file

```kotlin
Room.databaseBuilder(context, AppDatabase::class.java, AppDatabase.NAME)
    .createFromAsset("database/seed.db")   // file at src/main/assets/database/seed.db
    // .createFromFile(File(...))
    .build()
```

- The asset is copied only when the database file does not exist yet (first launch, or after a destructive migration).
- The prepackaged database **must match the schema** Room expects for its version (same tables, columns, types, nullability, indices). Build it from the exported schema's `createSql` statements, then insert data.
- The prepackaged file's `user_version` should equal the schema version; if it is older, Room will run your migrations on the copy.
- Prepackaged data adds APK size; for large data sets consider downloading on first run instead.

### Seeding with a callback

For small seed data, a `Callback.onCreate` is simpler. Use raw SQL there (DAOs are not available yet without risking recursion into the builder):

```kotlin
Room.databaseBuilder(context, AppDatabase::class.java, AppDatabase.NAME)
    .addCallback(object : RoomDatabase.Callback() {
        override fun onCreate(db: SupportSQLiteDatabase) {
            db.execSQL("INSERT INTO categories (id, name) VALUES (1, 'Inbox'), (2, 'Archive')")
        }
    })
    .build()
```

---

## 12. Repository pattern and offline-first

The repository is the single entry point the rest of the app uses for a data type. It hides whether data comes from Room, the network or both, and it maps entities to domain models.

### Room as the single source of truth

The offline-first pattern ([Kotlin Flow](06-kotlin-flow.md), [Networking](10-networking-retrofit.md)):

1. The UI observes **only** the database (`Flow` from the DAO).
2. A refresh fetches from the network and **writes into the database**.
3. Room invalidation pushes the new data to the UI automatically.

```kotlin
interface UserRepository {
    fun observeUsers(query: String = ""): Flow<List<User>>
    fun observeUser(id: Long): Flow<User?>
    suspend fun refresh(): Result<Unit>
    suspend fun setActive(id: Long, active: Boolean)
}

class OfflineFirstUserRepository @Inject constructor(
    private val db: AppDatabase,
    private val userDao: UserDao,
    private val api: UserApi,                       // Retrofit service, see 10-networking-retrofit.md
) : UserRepository {

    override fun observeUsers(query: String): Flow<List<User>> =
        (if (query.isBlank()) userDao.observeAll() else userDao.search(query))
            .map { entities -> entities.map(UserEntity::toDomain) }
            .distinctUntilChanged()

    override fun observeUser(id: Long): Flow<User?> =
        userDao.observeById(id)
            .map { it?.toDomain() }
            .distinctUntilChanged()

    override suspend fun refresh(): Result<Unit> =
        try {
            val remote = api.getUsers()                         // network first, outside the transaction
            db.withTransaction {
                userDao.deleteAll()                              // or a smarter diff/upsert
                userDao.upsertAll(remote.map { it.toEntity() })
            }
            Result.success(Unit)
        } catch (e: CancellationException) {
            throw e                                              // never swallow cancellation
        } catch (e: IOException) {
            Result.failure(e)
        } catch (e: HttpException) {
            Result.failure(e)
        }

    override suspend fun setActive(id: Long, active: Boolean) {
        userDao.setActive(id, active)          // local write first: UI updates instantly
        // enqueue a sync with WorkManager to push the change (see 11-services-background-work.md)
    }
}
```

Bind the interface in a Hilt module:

```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {
    @Binds @Singleton
    abstract fun bindUserRepository(impl: OfflineFirstUserRepository): UserRepository
}
```

### Refresh triggers

| Trigger | Where |
|---|---|
| Screen opened | ViewModel `init { viewModelScope.launch { repository.refresh() } }` or a `LaunchedEffect` that calls a ViewModel function |
| Pull-to-refresh | ViewModel function exposing an `isRefreshing` flag |
| Periodic / when network returns | WorkManager periodic or constraint-based work ([Services and background work](11-services-background-work.md)) |
| Stale-check | Store a `lastFetchedAt` timestamp (in Room or DataStore) and skip refreshes that are too recent |

### Local writes and sync

For data the user edits offline, write locally first and mark rows as pending:

```kotlin
@Entity(tableName = "notes")
data class NoteEntity(
    @PrimaryKey val id: String = UUID.randomUUID().toString(),   // client-generated key
    val text: String,
    val updatedAt: Long,
    @ColumnInfo(name = "sync_state") val syncState: SyncState = SyncState.PENDING,
)

enum class SyncState { SYNCED, PENDING, PENDING_DELETE }

@Query("SELECT * FROM notes WHERE sync_state != 'SYNCED'")
suspend fun getPendingChanges(): List<NoteEntity>
```

A `CoroutineWorker` then pushes pending rows and flips them to `SYNCED`. Conflict resolution (last-write-wins with `updatedAt`, server wins, merge) is a product decision; pick one explicitly.

### Use cases (optional layer)

For logic that combines repositories or enforces rules, a small use-case class keeps ViewModels thin:

```kotlin
class AddUserUseCase @Inject constructor(private val dao: UserDao) {
    suspend operator fun invoke(user: UserEntity): Long {
        require(user.email.isNotBlank()) { "Email cannot be empty" }
        return dao.insert(user)
    }
}
```

Add this layer when a rule is shared by several ViewModels; do not create pass-through use cases for every DAO call.

---

## 13. Paging large lists

For lists that can grow to thousands of rows, let Room return a `PagingSource` (requires `room-paging` and Paging 3):

```kotlin
@Dao
interface MessageDao {
    @Query("SELECT * FROM messages WHERE conversation_id = :id ORDER BY sent_at DESC")
    fun pagingSource(id: Long): PagingSource<Int, MessageEntity>
}

class MessagesViewModel @Inject constructor(dao: MessageDao, savedStateHandle: SavedStateHandle) : ViewModel() {
    private val conversationId: Long = checkNotNull(savedStateHandle["conversationId"])

    val messages: Flow<PagingData<MessageEntity>> =
        Pager(PagingConfig(pageSize = 50)) { dao.pagingSource(conversationId) }
            .flow
            .cachedIn(viewModelScope)
}
```

In Compose, collect with `collectAsLazyPagingItems()`. The generated `PagingSource` invalidates itself when the table changes. For network + database paging, combine it with a `RemoteMediator` (see [Networking](10-networking-retrofit.md)).

---

## 14. Testing

### DAO tests with an in-memory database

An in-memory database lives only for the test, is fast, and needs no cleanup. Run DAO tests either as instrumented tests (`androidTest`) or on the JVM with Robolectric.

```kotlin
@RunWith(AndroidJUnit4::class)
class UserDaoTest {

    private lateinit var db: AppDatabase
    private lateinit var dao: UserDao

    @Before
    fun setUp() {
        db = Room.inMemoryDatabaseBuilder(
            ApplicationProvider.getApplicationContext(),
            AppDatabase::class.java,
        ).build()
        dao = db.userDao()
    }

    @After
    fun tearDown() = db.close()

    @Test
    fun insertAndGetById() = runTest {
        val id = dao.insert(user(firstName = "John"))

        val loaded = dao.getById(id)

        assertEquals("John", loaded?.firstName)
    }

    @Test
    fun upsertUpdatesExistingRow() = runTest {
        val id = dao.insert(user(firstName = "John"))
        dao.upsert(user(firstName = "Johnny").copy(id = id))

        assertEquals("Johnny", dao.getById(id)?.firstName)
        assertEquals(1, dao.observeCount().first())
    }

    @Test
    fun observeAll_emitsOnChange() = runTest {
        dao.observeAll().test {                   // Turbine (app.cash.turbine)
            assertEquals(emptyList<UserEntity>(), awaitItem())
            dao.insert(user(firstName = "Ada"))
            assertEquals(listOf("Ada"), awaitItem().map { it.firstName })
            cancelAndIgnoreRemainingEvents()
        }
    }

    @Test(expected = SQLiteConstraintException::class)
    fun duplicateEmail_aborts() = runTest {
        dao.insert(user(email = "same@x.io"))
        dao.insert(user(email = "same@x.io"))
    }

    private fun user(
        firstName: String = "Test",
        email: String = "${UUID.randomUUID()}@x.io",
    ) = UserEntity(
        firstName = firstName, lastName = "User", email = email, age = 30,
        createdAt = Instant.ofEpochMilli(0),
    )
}
```

Notes:

- Use `runTest` (kotlinx-coroutines-test), not `runBlocking`. Room's suspend functions run on Room's own executors, so they complete normally inside `runTest`.
- Turbine (`flow.test { }`) is the most readable way to assert Flow emissions; without it, use `first()` for a single value or `take(n).toList()`.
- `allowMainThreadQueries()` is only needed if a test calls blocking (non-suspend, non-Flow) DAO methods from the test thread.

### Testing repositories and ViewModels

- **Repository tests**: use a real in-memory Room database plus a fake API. This tests SQL, mapping and the offline-first flow together.
- **ViewModel tests**: inject a **fake repository** (an in-memory `MutableStateFlow`-backed implementation of the interface). Do not spin up Room for ViewModel tests.

```kotlin
class FakeUserRepository : UserRepository {
    private val users = MutableStateFlow<List<User>>(emptyList())
    override fun observeUsers(query: String) = users.map { list -> list.filter { query in it.name } }
    override fun observeUser(id: Long) = users.map { list -> list.find { it.id == id } }
    override suspend fun refresh() = Result.success(Unit)
    override suspend fun setActive(id: Long, active: Boolean) = Unit
    fun emit(list: List<User>) { users.value = list }
}
```

### Hilt tests: replacing the database module

In Hilt instrumented tests, swap the real module for an in-memory one (see [Hilt](08-hilt.md) for the test runner setup):

```kotlin
@Module
@TestInstallIn(components = [SingletonComponent::class], replaces = [DatabaseModule::class])
object TestDatabaseModule {
    @Provides @Singleton
    fun provideDb(@ApplicationContext context: Context): AppDatabase =
        Room.inMemoryDatabaseBuilder(context, AppDatabase::class.java).build()

    @Provides fun provideUserDao(db: AppDatabase): UserDao = db.userDao()
    @Provides fun provideOrderDao(db: AppDatabase): OrderDao = db.orderDao()
    @Provides fun provideProductDao(db: AppDatabase): ProductDao = db.productDao()
}

@HiltAndroidTest
class UserRepositoryTest {
    @get:Rule val hiltRule = HiltAndroidRule(this)

    @Inject lateinit var db: AppDatabase
    @Inject lateinit var repository: UserRepository

    @Before fun setUp() = hiltRule.inject()
    @After fun tearDown() = db.close()

    @Test
    fun setActive_isObserved() = runTest {
        val id = db.userDao().insert(/* ... */)
        repository.setActive(id, false)
        assertEquals(false, repository.observeUser(id).first()?.isActive)
    }
}
```

The test module must provide everything the replaced module provided.

---

## 15. Room and Kotlin Multiplatform

Since Room 2.7, Room supports Kotlin Multiplatform (Android, iOS, JVM desktop; check the release notes for the current target list). The API is the same annotations and DAOs, with a few differences:

- DAO functions in common code must be `suspend` or return `Flow` (no blocking calls).
- The database needs a `@ConstructedBy` annotation with an `expect object ...: RoomDatabaseConstructor<AppDatabase>` that Room generates `actual`s for.
- You choose an SQLite driver, typically `BundledSQLiteDriver` (from `androidx.sqlite:sqlite-bundled`), with `.setDriver(BundledSQLiteDriver())` on the builder.
- Builders are created per platform (Android needs a `Context`; iOS a file path) and passed to common code.

```kotlin
// commonMain
@Database(entities = [TodoEntity::class], version = 1)
@ConstructedBy(AppDatabaseConstructor::class)
abstract class AppDatabase : RoomDatabase() {
    abstract fun todoDao(): TodoDao
}

@Suppress("NO_ACTUAL_FOR_EXPECT")
expect object AppDatabaseConstructor : RoomDatabaseConstructor<AppDatabase> {
    override fun initialize(): AppDatabase
}

fun buildDatabase(builder: RoomDatabase.Builder<AppDatabase>): AppDatabase =
    builder
        .setDriver(BundledSQLiteDriver())
        .setQueryCoroutineContext(Dispatchers.IO)
        .build()
```

If you are Android-only, ignore this: the Android-specific API used in the rest of this guide remains supported. Follow the official KMP setup page for the exact Gradle configuration (KSP must be applied per target).

---

## 16. Legacy you will still see

### kapt

```kotlin
// Legacy - migrate to KSP: replace the kapt plugin with ksp and kapt(...) with ksp(...)
plugins { id("kotlin-kapt") }
dependencies { kapt("androidx.room:room-compiler:<version>") }
```

Room has full KSP support; migrating is typically a mechanical change in Gradle. Mixing kapt and KSP in one module is possible but slows builds; move Hilt to KSP too ([Hilt](08-hilt.md)).

### LiveData DAO return types

Older code returns `LiveData<T>` from DAOs (requires `androidx.lifecycle:lifecycle-livedata`) and composes it with `map`, `switchMap` and `MediatorLiveData` in the ViewModel, then `observe(viewLifecycleOwner)` in Fragments. Room still supports it and the invalidation semantics are the same as Flow. For new code use `Flow` in the DAO and `StateFlow` in the ViewModel. Equivalences when migrating:

| LiveData | Flow |
|---|---|
| `LiveData<T>` from DAO | `Flow<T>` from DAO |
| `Transformations.map` / `.map {}` | `.map {}` |
| `switchMap` | `flatMapLatest` |
| `MediatorLiveData` combining sources | `combine(a, b) { ... }` |
| `distinctUntilChanged()` | `distinctUntilChanged()` |
| `observe(viewLifecycleOwner)` | `repeatOnLifecycle(STARTED) { collect }` / `collectAsStateWithLifecycle()` |
| `getOrAwaitValue()` test helper | Turbine `test { awaitItem() }` or `first()` |

If you must interoperate, `Flow.asLiveData()` and `LiveData.asFlow()` exist in `lifecycle-livedata-ktx`.

### RxJava

`room-rxjava2` / `room-rxjava3` let DAOs return `Flowable`, `Single`, `Completable`, `Maybe`. Still supported; not recommended for new Kotlin code.

### Blocking DAO calls and `AsyncTask`

Very old code calls non-suspend DAO methods from `AsyncTask`, `Executors`, or `Thread`s, sometimes with `allowMainThreadQueries()` in production. Replace with `suspend` / `Flow`.

---

## 17. Best practices

1. **One database instance** per process, provided as a `@Singleton` (section 5).
2. **`suspend` for one-shot operations, `Flow` for observation**; never block the main thread.
3. **Export schemas and commit them**; use the Room Gradle plugin.
4. **Never ship a schema change without a migration** (auto or manual) and a `MigrationTestHelper` test.
5. **Index columns used in `WHERE`, `ORDER BY`, `JOIN`** and every foreign key column.
6. **Use `@Upsert`** instead of `REPLACE` for "insert or update".
7. **Batch writes in a transaction** (`@Transaction` or `withTransaction`) for atomicity and a single invalidation.
8. **Apply `distinctUntilChanged()`** to observed Flows that feed UI.
9. **Filter, sort and aggregate in SQL**, not in Kotlin after loading everything.
10. **Room as the single source of truth** in offline-first apps; the network only writes to Room.
11. **Store files on disk, paths in Room**; keep rows small.
12. **Map entities to domain models** at the repository boundary.
13. **Set `tableName` and `@ColumnInfo(name)` explicitly** so Kotlin refactors do not become schema changes.
14. **Keep type converters simple**: epoch millis for instants, ISO text for dates, JSON only for small opaque values.
15. **Test DAOs against a real in-memory database**, test ViewModels with fakes.

---

## 18. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Querying on the main thread | `IllegalStateException: Cannot access database on the main thread` | Make the DAO function `suspend` or return `Flow` |
| Using `allowMainThreadQueries()` to "fix" the above | Jank and ANRs | Remove it outside tests |
| Changing an entity without bumping `version` | "Room cannot verify the data integrity" crash at open | Bump `version`, add a migration |
| Bumping `version` without a migration | `IllegalStateException: A migration from X to Y was required` | Add `Migration` / `AutoMigration`, or a deliberate destructive fallback |
| `fallbackToDestructiveMigration` in production | Users silently lose data after an update | Only for caches or pre-release builds |
| Migration SQL that does not exactly match the entity (nullability, defaults, index names) | `Migration didn't properly handle` crash listing expected vs found | Copy `createSql` from exported schema JSON; test with `MigrationTestHelper` |
| Multiple database instances | Flows not updating, `database is locked` errors | Single `@Singleton` instance |
| Flow emits on every change to the table, even for unrelated rows | Extra recompositions, repeated side effects | `distinctUntilChanged()`, narrow queries, batch writes |
| `OnConflictStrategy.REPLACE` on parents with `CASCADE` children | Child rows disappear on "update" | Use `@Upsert` or `@Update` |
| Missing index on foreign key column | Build warning; slow joins and cascades | `indices = [Index("parentId")]` |
| `@Relation` query without `@Transaction` | Inconsistent parent/child data under concurrent writes; Room warning | Add `@Transaction` |
| Storing large blobs (images, files) in columns | `CursorWindow` errors (rows over ~2 MB), slow queries, bloated DB | Store files on disk, keep the path in Room |
| Loading a whole table to filter in Kotlin | Slow, memory heavy, re-runs on every change | `WHERE` clauses, paging |
| Comma-joined list converters | Corrupted data when items contain commas | JSON converter or a child table |
| Network calls inside `withTransaction` | Long write locks, blocked UI reads | Fetch first, then write |
| Catching `Exception` around suspend DAO/network calls | Swallows `CancellationException`, coroutines keep running | Rethrow `CancellationException` or catch specific types |
| Using DAOs/entities inside `Migration.migrate` | Code reflects the latest schema, breaks for old versions | Raw SQL only in migrations |
| Not committing the `schemas/` folder | Auto-migrations fail to compile on other machines/CI | Commit it |

---

## 19. Cheat sheet

```kotlin
// Gradle (module)
plugins { alias(libs.plugins.ksp); alias(libs.plugins.room) }
room { schemaDirectory("$projectDir/schemas") }
dependencies {
    implementation(libs.androidx.room.runtime)
    implementation(libs.androidx.room.ktx)
    ksp(libs.androidx.room.compiler)
}

// Entity
@Entity(tableName = "items", indices = [Index(value = ["remote_id"], unique = true)])
data class ItemEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    @ColumnInfo(name = "remote_id") val remoteId: String,
    val title: String,
    val updatedAt: Instant,
)

// DAO
@Dao interface ItemDao {
    @Query("SELECT * FROM items ORDER BY updatedAt DESC") fun observeAll(): Flow<List<ItemEntity>>
    @Query("SELECT * FROM items WHERE id = :id") suspend fun get(id: Long): ItemEntity?
    @Upsert suspend fun upsertAll(items: List<ItemEntity>)
    @Delete suspend fun delete(item: ItemEntity)
    @Transaction suspend fun replaceAll(items: List<ItemEntity>) { deleteAll(); upsertAll(items) }
    @Query("DELETE FROM items") suspend fun deleteAll()
}

// Database
@Database(entities = [ItemEntity::class], version = 2, autoMigrations = [AutoMigration(1, 2)])
@TypeConverters(Converters::class)
abstract class AppDatabase : RoomDatabase() { abstract fun itemDao(): ItemDao }

// Hilt
@Provides @Singleton fun db(@ApplicationContext c: Context) =
    Room.databaseBuilder(c, AppDatabase::class.java, "app.db").addMigrations(/* ... */).build()
@Provides fun itemDao(db: AppDatabase) = db.itemDao()

// Cross-DAO transaction
db.withTransaction { daoA.insert(a); daoB.update(b) }

// Test
val db = Room.inMemoryDatabaseBuilder(context, AppDatabase::class.java).build()
```

| Task | Tool |
|---|---|
| Read once | `suspend fun` |
| Observe | `fun ...: Flow<T>` + `distinctUntilChanged()` |
| Insert or update | `@Upsert` |
| Insert if missing | `@Insert(onConflict = IGNORE)` |
| Atomic multi-step write | `@Transaction` method or `withTransaction {}` |
| Parent + children | `@Embedded` + `@Relation` + `@Transaction` |
| N:M | `@Relation(associateBy = Junction(CrossRef::class))` |
| Custom type | `@TypeConverter` pair + `@TypeConverters` |
| Simple schema change | `AutoMigration(from, to)` (+ spec for rename/delete) |
| Complex schema change | `Migration(from, to) { execSQL(...) }` |
| Verify migration | `MigrationTestHelper.runMigrationsAndValidate` |
| Ship initial data | `createFromAsset` / `Callback.onCreate` |
| Large lists | `PagingSource<Int, T>` |
| Dynamic SQL | `@RawQuery` + `SimpleSQLiteQuery` with `?` args |

---

## 20. Official references

- [Save data in a local database using Room](https://developer.android.com/training/data-storage/room)
- [Accessing data using Room DAOs](https://developer.android.com/training/data-storage/room/accessing-data)
- [Define relationships between objects](https://developer.android.com/training/data-storage/room/relationships)
- [Referencing complex data (type converters)](https://developer.android.com/training/data-storage/room/referencing-data)
- [Write asynchronous DAO queries](https://developer.android.com/training/data-storage/room/async-queries)
- [Migrate your Room database](https://developer.android.com/training/data-storage/room/migrating-db-versions)
- [Prepopulate your Room database](https://developer.android.com/training/data-storage/room/prepopulate)
- [Test and debug your database](https://developer.android.com/training/data-storage/room/testing-db)
- [Room (Kotlin Multiplatform)](https://developer.android.com/kotlin/multiplatform/room)
- [Room release notes](https://developer.android.com/jetpack/androidx/releases/room)
- [Build an offline-first app](https://developer.android.com/topic/architecture/data-layer/offline-first)
- [Paging library overview](https://developer.android.com/topic/libraries/architecture/paging/v3-overview)
