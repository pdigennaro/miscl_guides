# Data Access and EF Core: ADO.NET, Dapper and Entity Framework Core

Almost every back-end service stores data in a relational database. .NET gives you three layers to do it, and you will meet all three in real code:

- **ADO.NET** is the low-level API that ships with .NET (`DbConnection`, `DbCommand`, `DbDataReader`). Every database driver ("provider") implements it. Everything else is built on top of it.
- **Dapper** is a small open-source library that adds object mapping to ADO.NET. You write the SQL, Dapper turns rows into objects. It is the .NET equivalent of Spring's `JdbcClient`/`JdbcTemplate` or jOOQ's plain-SQL mode.
- **Entity Framework Core (EF Core)** is Microsoft's object-relational mapper (ORM). You write C# classes and LINQ queries; EF Core generates the SQL, tracks changes and writes them back. It is the .NET equivalent of JPA/Hibernate plus Spring Data.

This guide covers all three, with most of the space on EF Core because it has the most surface. Examples use **SQLite** (in process, no server needed) for the small demos and **PostgreSQL** in a Docker container for the realistic ones, because the SQL that EF Core generates and the behaviour of concurrency, transactions and bulk operations depend on the database.

Versions are a snapshot as of December 2026: **.NET 11**, **EF Core 11.0**, **Npgsql 11.0**, **Microsoft.Data.Sqlite 11.0**, **Dapper 2.1**. Where production teams on **.NET 10 LTS / EF Core 10** see a difference, the text says so. Related topics live in other guides: DI lifetimes and the options pattern in [guide 06](06-hosting-di-config-logging.md); HTTP endpoints in [guide 07](07-aspnet-core.md); Testcontainers and integration tests in [guide 05](05-testing.md); the transactional outbox, Redis and Aspire in [guide 09](09-distributed-systems-and-aspire.md); repositories, DDD aggregates and CQRS in [guide 12](12-architecture-and-design.md).

> **Every example in this guide was run.** Each runnable file starts with a `// file:` comment, and the `console` block after it shows the real command and its real output, produced with the .NET 11.0.100 SDK on Linux with Docker 29. PostgreSQL examples start a throw-away `postgres:18-alpine` container with [Testcontainers](https://dotnet.testcontainers.org/), so you need Docker running to reproduce them.

## Table of Contents

1. [The data access landscape](#1-the-data-access-landscape)
2. [Running the examples](#2-running-the-examples)
3. [The orders domain used in this guide](#3-the-orders-domain-used-in-this-guide)
4. [ADO.NET](#4-adonet)
5. [Dapper](#5-dapper)
6. [EF Core fundamentals: DbContext, providers and lifetime](#6-ef-core-fundamentals-dbcontext-providers-and-lifetime)
7. [Modeling: conventions, annotations and the Fluent API](#7-modeling-conventions-annotations-and-the-fluent-api)
8. [Keys and value generation](#8-keys-and-value-generation)
9. [Relationships](#9-relationships)
10. [Owned types, complex types and JSON columns](#10-owned-types-complex-types-and-json-columns)
11. [Value converters, enums, shadow properties and backing fields](#11-value-converters-enums-shadow-properties-and-backing-fields)
12. [Inheritance: TPH, TPT and TPC](#12-inheritance-tph-tpt-and-tpc)
13. [Migrations](#13-migrations)
14. [Querying](#14-querying)
15. [Raw SQL](#15-raw-sql)
16. [Change tracking](#16-change-tracking)
17. [Saving, batching and bulk operations](#17-saving-batching-and-bulk-operations)
18. [Transactions, execution strategies and retries](#18-transactions-execution-strategies-and-retries)
19. [Optimistic concurrency](#19-optimistic-concurrency)
20. [Interceptors and events](#20-interceptors-and-events)
21. [Global query filters: soft delete and multi-tenancy](#21-global-query-filters-soft-delete-and-multi-tenancy)
22. [Seeding](#22-seeding)
23. [Performance](#23-performance)
24. [Putting it together: the orders service](#24-putting-it-together-the-orders-service)
25. [Testing, repositories and architecture](#25-testing-repositories-and-architecture)
26. [Coming from Java: JPA, Hibernate and Spring Data](#26-coming-from-java-jpa-hibernate-and-spring-data)
27. [Legacy you will still see](#27-legacy-you-will-still-see)
28. [Best practices](#28-best-practices)
29. [Common pitfalls](#29-common-pitfalls)
30. [Cheat sheet](#30-cheat-sheet)
31. [Official references](#31-official-references)

---

## 1. The data access landscape

### Which tool for which job

| Need | Use | Why |
|---|---|---|
| CRUD-heavy business service with a rich domain model | **EF Core** | Change tracking, migrations, relationships, LINQ, unit of work built in |
| Hand-tuned SQL, reporting queries, read models | **Dapper** (or EF Core `SqlQuery`) | You control the SQL exactly; mapping is still automatic |
| Bulk loading, streaming millions of rows, provider-specific features (PostgreSQL `COPY`, SQL Server `SqlBulkCopy`) | **ADO.NET** (the provider's own API) | Nothing in between; fastest path |
| A library that must work with any database | **ADO.NET** base classes (`DbConnection`, `DbProviderFactory`) | Provider-agnostic abstractions |

The tools mix well. A common production setup is EF Core for writes and most reads, plus Dapper or raw SQL for a few heavy queries, all on the same connection string. EF Core even exposes its connection (`db.Database.GetDbConnection()`) so Dapper can run inside an EF Core transaction ([section 5](#5-dapper)).

### Packages used in this guide

| Package | Version | What it is |
|---|---|---|
| `Microsoft.Data.Sqlite` | 11.0.0 | ADO.NET provider for SQLite (Microsoft's, lightweight) |
| `Npgsql` | 11.0.0 | ADO.NET provider for PostgreSQL |
| `Dapper` | 2.1.100 | Micro-ORM: extension methods on `DbConnection` |
| `Microsoft.EntityFrameworkCore.Sqlite` | 11.0.0 | EF Core + SQLite provider |
| `Npgsql.EntityFrameworkCore.PostgreSQL` | 11.0.0 | EF Core provider for PostgreSQL (maintained by the Npgsql team) |
| `Microsoft.EntityFrameworkCore.SqlServer` | 11.0.0 | EF Core provider for SQL Server and Azure SQL |
| `Microsoft.EntityFrameworkCore.Design` | 11.0.0 | Design-time services needed by the `dotnet ef` tool |
| `dotnet-ef` (tool) | 11.0.0 | Command-line tool for migrations, scaffolding, compiled models |
| `Testcontainers.PostgreSql` | 4.17.0 | Starts PostgreSQL in Docker for demos and tests |

EF Core major versions follow .NET: EF Core 11 needs the .NET 11 runtime, EF Core 10 needs .NET 10. EF Core 10 is the LTS release (supported until November 2028); EF Core 11 is STS (Standard Term Support, 24 months). The provider packages (Npgsql, Pomelo for MySQL, Oracle) follow the same major version numbers, usually a few days or weeks after Microsoft's release.

### Java mapping at a glance

| Java | .NET |
|---|---|
| JDBC (`Connection`, `PreparedStatement`, `ResultSet`) | ADO.NET (`DbConnection`, `DbCommand`, `DbDataReader`) |
| JDBC driver (`org.postgresql:postgresql`) | ADO.NET provider (`Npgsql`) |
| `DataSource` + HikariCP pool | `NpgsqlDataSource`; pooling is built into every provider, no extra library |
| Spring `JdbcClient` / `JdbcTemplate` | Dapper |
| JPA / Hibernate `EntityManager` | EF Core `DbContext` |
| Persistence context | `DbContext` change tracker |
| Spring Data `JpaRepository` | `DbSet<T>` plus LINQ (no generated repositories) |
| JPQL / Criteria API | LINQ (type-checked, translated to SQL) |
| Flyway / Liquibase | EF Core migrations (generated from the model) |
| `@Transactional` | Implicit transaction per `SaveChanges`, explicit `BeginTransactionAsync` |

[Section 26](#26-coming-from-java-jpa-hibernate-and-spring-data) goes deeper.

---

## 2. Running the examples

### SQLite in memory: keep the connection open

SQLite runs inside your process, so it needs no Docker and starts in milliseconds. The connection string `Data Source=:memory:` creates a database that lives **only as long as that one connection is open**. EF Core opens and closes its connection around every operation, so if you pass the connection *string*, the database disappears after the first command. This is the most common surprise with SQLite in demos and tests:

```csharp
// file: memory-pitfall.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.EntityFrameworkCore;

using var db = new ShopDb();
db.Database.EnsureCreated();             // opens, creates the table, closes -> database gone
db.Products.Add(new Product { Name = "Pen" });
try
{
    db.SaveChanges();                    // opens a NEW, empty in-memory database
}
catch (DbUpdateException ex)
{
    Console.WriteLine(ex.InnerException!.Message);
}

class Product { public int Id { get; set; } public string Name { get; set; } = ""; }

class ShopDb : DbContext
{
    public DbSet<Product> Products => Set<Product>();
    protected override void OnConfiguring(DbContextOptionsBuilder options)
        => options.UseSqlite("Data Source=:memory:");
}
```

```console
$ dotnet run memory-pitfall.cs
SQLite Error 1: 'no such table: Products'.
```

The fix is to open a `SqliteConnection` yourself and hand the open connection to EF Core. EF Core does not close a connection it did not open:

```csharp
// file: memory-ok.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();                       // lives until the end of Main

var options = new DbContextOptionsBuilder<ShopDb>().UseSqlite(connection).Options;
using (var db = new ShopDb(options))
{
    db.Database.EnsureCreated();
    db.Products.Add(new Product { Name = "Pen" });
    db.SaveChanges();
}
using (var db = new ShopDb(options))     // a second context sees the same database
{
    Console.WriteLine($"Products: {db.Products.Count()}");
}

class Product { public int Id { get; set; } public string Name { get; set; } = ""; }

class ShopDb(DbContextOptions<ShopDb> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
}
```

```console
$ dotnet run memory-ok.cs
Products: 1
```

`EnsureCreated()` creates the schema straight from the model, without migrations. It is right for demos and tests, wrong for production databases ([section 13](#13-migrations)).

### Why every EF Core file-based app sets `PublishAot=false`

File-based apps (`dotnet run app.cs`, see [guide 04](04-tooling-build-and-deploy.md)) are created with `PublishAot=true` by default. That setting also turns on the AOT and trimming *analysis* at run time, and EF Core reacts to it: building a model by reflection is not supported under Native AOT, so EF Core refuses to start:

```csharp
// file: aot-default.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
using Microsoft.EntityFrameworkCore;

using var db = new ShopDb();
try { db.Database.EnsureCreated(); }
catch (InvalidOperationException ex) { Console.WriteLine(ex.Message); }

class Product { public int Id { get; set; } }
class ShopDb : DbContext
{
    public DbSet<Product> Products => Set<Product>();
    protected override void OnConfiguring(DbContextOptionsBuilder o) => o.UseSqlite("Data Source=:memory:");
}
```

```console
$ dotnet run aot-default.cs
...
Model building is not supported when publishing with NativeAOT. Use a compiled model.
```

The build also prints trimming and AOT warnings (`IL2026`, `IL3050`) for every EF Core API that needs reflection; they are cut from the output above. So every EF Core example here has `#:property PublishAot=false`. EF Core *can* run under Native AOT with a pre-compiled model and pre-compiled queries ([section 23](#23-performance)), but that is still marked experimental and is not what you want while learning.

### PostgreSQL in Docker with Testcontainers

For the realistic demos we start a real PostgreSQL server in a container. Testcontainers picks a free host port, waits until the server accepts connections, and removes the container when the program ends:

```csharp
// file: pg-hello.cs
#:package Testcontainers.PostgreSql@4.17.0
#:package Npgsql@11.0.0
using Microsoft.Extensions.Logging.Abstractions;
using Npgsql;
using Testcontainers.PostgreSql;

await using var container = new PostgreSqlBuilder("postgres:18-alpine")
    .WithLogger(NullLogger.Instance)     // keep Testcontainers' own log lines out of the output
    .Build();
await container.StartAsync();

string cs = container.GetConnectionString();
Console.WriteLine(cs.Contains("Host=127.0.0.1") ? "Connection string ready" : cs);

await using var dataSource = NpgsqlDataSource.Create(cs);
await using var cmd = dataSource.CreateCommand("select version()");
var version = (string)(await cmd.ExecuteScalarAsync())!;
Console.WriteLine(version[..version.IndexOf(" on ")]);
```

```console
$ dotnet run pg-hello.cs
Connection string ready
PostgreSQL 18.7
```

The first run pulls the image, which can take a while; later runs start the container in two or three seconds. In your own projects you would use a local PostgreSQL, `docker compose`, or Aspire ([guide 09](09-distributed-systems-and-aspire.md)) instead; Testcontainers is mainly a testing tool ([guide 05](05-testing.md)).

---

## 3. The orders domain used in this guide

The examples use the orders service of the whole series. The core types look like this (later sections add relationships, concurrency tokens and so on):

```csharp
namespace Orders;

public enum OrderStatus { New, Paid, Shipped, Cancelled }

public class Order
{
    public Guid Id { get; set; }
    public Guid CustomerId { get; set; }
    public OrderStatus Status { get; set; }
    public DateTimeOffset CreatedAt { get; set; }
    public List<OrderItem> Items { get; } = [];
    public decimal Total => Items.Sum(i => i.UnitPrice * i.Quantity);
}

public class OrderItem
{
    public int Id { get; set; }
    public Guid OrderId { get; set; }
    public string Sku { get; set; } = "";
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}

public record OrderResponse(Guid Id, Guid CustomerId, OrderStatus Status, decimal Total, DateTimeOffset CreatedAt);
```

Because each example is a self-contained file, the types are repeated (and trimmed to what the example needs) in every file. That keeps each example runnable on its own.

---

## 4. ADO.NET

ADO.NET is a set of abstract base classes in `System.Data.Common`. Each provider derives from them:

| Abstraction | SQLite | PostgreSQL | SQL Server | Purpose |
|---|---|---|---|---|
| `DbConnection` | `SqliteConnection` | `NpgsqlConnection` | `SqlConnection` | One session with the database |
| `DbCommand` | `SqliteCommand` | `NpgsqlCommand` | `SqlCommand` | A SQL statement plus parameters |
| `DbParameter` | `SqliteParameter` | `NpgsqlParameter` | `SqlParameter` | One parameter value |
| `DbDataReader` | `SqliteDataReader` | `NpgsqlDataReader` | `SqlDataReader` | Forward-only cursor over results |
| `DbTransaction` | `SqliteTransaction` | `NpgsqlTransaction` | `SqlTransaction` | A local transaction |
| `DbDataSource` | generic one from `SqliteFactory.Instance.CreateDataSource(cs)` | `NpgsqlDataSource` | generic one from `SqlClientFactory` | Factory for connections and commands; Npgsql's also owns the pool and type mapping (.NET 7+) |
| `DbBatch` | (not supported: `CanCreateBatch` is `false`) | `NpgsqlBatch` | `SqlBatch` | Several commands in one round trip (.NET 6+) |

SQL Server's provider is `Microsoft.Data.SqlClient` (not the old `System.Data.SqlClient`, which is deprecated).

### Connection, command, reader

```csharp
// file: ado-basics.cs
#:package Microsoft.Data.Sqlite@11.0.0
using Microsoft.Data.Sqlite;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();

// DDL and other statements without results: ExecuteNonQuery
using (var ddl = connection.CreateCommand())
{
    ddl.CommandText = """
        CREATE TABLE orders (
            id          INTEGER PRIMARY KEY,
            customer    TEXT    NOT NULL,
            status      TEXT    NOT NULL,
            total       NUMERIC NOT NULL
        )
        """;
    ddl.ExecuteNonQuery();
}

// INSERT with parameters; ExecuteNonQuery returns the number of affected rows
using (var insert = connection.CreateCommand())
{
    insert.CommandText = "INSERT INTO orders (customer, status, total) VALUES ($customer, $status, $total)";
    var pCustomer = insert.Parameters.Add("$customer", SqliteType.Text);
    var pStatus = insert.Parameters.Add("$status", SqliteType.Text);
    var pTotal = insert.Parameters.Add("$total", SqliteType.Real);

    foreach (var (customer, status, total) in new[] { ("ann", "Paid", 30.5m), ("bob", "New", 12m), ("ann", "Shipped", 99.99m) })
    {
        pCustomer.Value = customer;          // reuse the command, change the values
        pStatus.Value = status;
        pTotal.Value = total;
        Console.WriteLine($"inserted {insert.ExecuteNonQuery()} row");
    }
}

// A single value: ExecuteScalar returns object? (null when there are no rows)
using (var count = connection.CreateCommand())
{
    count.CommandText = "SELECT count(*) FROM orders WHERE customer = $c";
    count.Parameters.AddWithValue("$c", "ann");
    long n = (long)count.ExecuteScalar()!;   // SQLite integers come back as long
    Console.WriteLine($"ann has {n} orders");
}

// Rows: ExecuteReader + a loop over Read()
using (var query = connection.CreateCommand())
{
    query.CommandText = "SELECT id, customer, status, total FROM orders ORDER BY id";
    using var reader = query.ExecuteReader();
    int idCol = reader.GetOrdinal("id");     // look ordinals up once, outside the loop
    int totalCol = reader.GetOrdinal("total");
    while (reader.Read())
    {
        Console.WriteLine($"#{reader.GetInt64(idCol)} {reader.GetString(1),-4} {reader.GetString(2),-8} {reader.GetDecimal(totalCol),7:F2}");
    }
}
```

```console
$ dotnet run ado-basics.cs
inserted 1 row
inserted 1 row
inserted 1 row
ann has 2 orders
#1 ann  Paid       30.50
#2 bob  New        12.00
#3 ann  Shipped    99.99
```

Points to notice:

- Every ADO.NET object is `IDisposable`. Dispose the connection to return it to the pool; dispose readers before you run the next command on the same connection (most providers allow only one open reader per connection; SQL Server needs `MultipleActiveResultSets=True` for more).
- `ExecuteNonQuery` returns affected rows, `ExecuteScalar` returns the first column of the first row, `ExecuteReader` returns a cursor.
- Parameter prefixes depend on the provider: SQLite accepts `$name`, `@name` and `:name`; SQL Server uses `@name`; Npgsql accepts `@name` and also native positional `$1, $2` ([below](#postgresql-with-npgsql-data-sources-async-and-batching)).
- Column values come back as provider types. `GetFieldValue<T>(i)` is the generic accessor; check `IsDBNull(i)` before reading a nullable column, because a database `NULL` is `DBNull.Value`, not `null`.

### Always use parameters

Building SQL by string concatenation lets the input rewrite the statement (SQL injection). Parameters are sent separately from the SQL text, so the database never parses them as SQL:

```csharp
// file: ado-injection.cs
#:package Microsoft.Data.Sqlite@11.0.0
using Microsoft.Data.Sqlite;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
Exec("CREATE TABLE users (name TEXT, is_admin INTEGER)");
Exec("INSERT INTO users VALUES ('ann', 1), ('bob', 0)");

string input = "nobody' OR '1'='1";      // what an attacker types into a search box

using (var bad = connection.CreateCommand())
{
    bad.CommandText = $"SELECT count(*) FROM users WHERE name = '{input}'";   // DON'T
    Console.WriteLine($"concatenated: {bad.ExecuteScalar()} rows match");
}
using (var good = connection.CreateCommand())
{
    good.CommandText = "SELECT count(*) FROM users WHERE name = $name";
    good.Parameters.AddWithValue("$name", input);
    Console.WriteLine($"parameter:    {good.ExecuteScalar()} rows match");
}

void Exec(string sql)
{
    using var cmd = connection.CreateCommand();
    cmd.CommandText = sql;
    cmd.ExecuteNonQuery();
}
```

```console
$ dotnet run ado-injection.cs
concatenated: 2 rows match
parameter:    0 rows match
```

Parameters also let the database cache one execution plan for many values. Identifiers (table and column names) cannot be parameters; if they must be dynamic, choose them from a fixed allow-list in code.

### Transactions

A transaction groups statements so they all succeed or all fail. In ADO.NET you start it on the connection and attach it to each command (`command.Transaction`). Some providers (SQL Server) throw if you forget to attach it; SQLite and Npgsql enlist the command automatically, but setting it explicitly keeps code portable.

```csharp
// file: ado-transaction.cs
#:package Microsoft.Data.Sqlite@11.0.0
using Microsoft.Data.Sqlite;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
Exec("CREATE TABLE stock (sku TEXT PRIMARY KEY, qty INTEGER NOT NULL CHECK (qty >= 0))");
Exec("INSERT INTO stock VALUES ('PEN', 5), ('INK', 1)");

Reserve(new() { ["PEN"] = 2, ["INK"] = 1 });   // succeeds
Reserve(new() { ["PEN"] = 2, ["INK"] = 1 });   // INK would go negative -> whole reservation rolls back
Print();

void Reserve(Dictionary<string, int> lines)
{
    using var tx = connection.BeginTransaction();
    try
    {
        foreach (var (sku, qty) in lines)
        {
            using var cmd = connection.CreateCommand();
            cmd.Transaction = tx;
            cmd.CommandText = "UPDATE stock SET qty = qty - $q WHERE sku = $s";
            cmd.Parameters.AddWithValue("$q", qty);
            cmd.Parameters.AddWithValue("$s", sku);
            cmd.ExecuteNonQuery();
        }
        tx.Commit();
        Console.WriteLine("reserved");
    }
    catch (SqliteException ex)
    {
        tx.Rollback();                           // Dispose() without Commit() also rolls back
        Console.WriteLine($"rolled back: {ex.Message}");
    }
}

void Print()
{
    using var cmd = connection.CreateCommand();
    cmd.CommandText = "SELECT sku, qty FROM stock ORDER BY sku";
    using var r = cmd.ExecuteReader();
    while (r.Read()) Console.WriteLine($"{r.GetString(0)} = {r.GetInt32(1)}");
}

void Exec(string sql)
{
    using var cmd = connection.CreateCommand();
    cmd.CommandText = sql;
    cmd.ExecuteNonQuery();
}
```

```console
$ dotnet run ado-transaction.cs
reserved
rolled back: SQLite Error 19: 'CHECK constraint failed: qty >= 0'.
INK = 0
PEN = 3
```

`BeginTransaction(IsolationLevel.Serializable)` sets the isolation level. Savepoints (`tx.Save("name")`, `tx.Rollback("name")`) let you undo part of a transaction. For distributed transactions across databases, `System.Transactions.TransactionScope` exists, but most cloud databases and message brokers do not support two-phase commit; use the outbox pattern instead ([guide 09](09-distributed-systems-and-aspire.md)).

### PostgreSQL with Npgsql: data sources, async and batching

Modern Npgsql code starts from an **`NpgsqlDataSource`**: one object per database, usually a DI singleton, that owns the connection pool, the type mapping configuration and logging. It is the equivalent of a JDBC `DataSource` with HikariCP built in. Always use the async methods in server code; they release the thread while the database works ([guide 03](03-async-and-concurrency.md)).

```csharp
// file: npgsql-basics.cs
#:package Testcontainers.PostgreSql@4.17.0
#:package Npgsql@11.0.0
using Microsoft.Extensions.Logging.Abstractions;
using Npgsql;
using NpgsqlTypes;
using Testcontainers.PostgreSql;

await using var container = new PostgreSqlBuilder("postgres:18-alpine").WithLogger(NullLogger.Instance).Build();
await container.StartAsync();

await using var dataSource = NpgsqlDataSource.Create(container.GetConnectionString());

await using (var ddl = dataSource.CreateCommand("""
    CREATE TABLE orders (
        id          uuid PRIMARY KEY DEFAULT uuidv7(),
        customer_id uuid NOT NULL,
        status      text NOT NULL,
        total       numeric(12,2) NOT NULL,
        created_at  timestamptz NOT NULL DEFAULT now()
    )
    """))
{
    await ddl.ExecuteNonQueryAsync();
}

// Positional parameters ($1, $2) are PostgreSQL's native syntax and the fastest in Npgsql.
var customer = Guid.Parse("11111111-1111-1111-1111-111111111111");
await using (var insert = dataSource.CreateCommand(
    "INSERT INTO orders (customer_id, status, total) VALUES ($1, $2, $3) RETURNING id"))
{
    insert.Parameters.Add(new NpgsqlParameter<Guid> { TypedValue = customer });
    insert.Parameters.Add(new NpgsqlParameter<string> { TypedValue = "New" });
    insert.Parameters.Add(new NpgsqlParameter<decimal> { TypedValue = 42.50m });
    var id = (Guid)(await insert.ExecuteScalarAsync())!;
    Console.WriteLine($"RETURNING gave a version 7 UUID: {id.Version == 7}");
}

// A batch sends several statements in ONE network round trip.
await using (var batch = dataSource.CreateBatch())
{
    foreach (var total in new[] { 10m, 20m, 30m })
    {
        var cmd = new NpgsqlBatchCommand("INSERT INTO orders (customer_id, status, total) VALUES ($1, 'Paid', $2)");
        cmd.Parameters.Add(new NpgsqlParameter<Guid> { TypedValue = customer });
        cmd.Parameters.Add(new NpgsqlParameter<decimal> { TypedValue = total });
        batch.BatchCommands.Add(cmd);
    }
    Console.WriteLine($"batch inserted {await batch.ExecuteNonQueryAsync()} rows");
}

// Binary COPY: the fastest way to load many rows into PostgreSQL.
await using (var conn = await dataSource.OpenConnectionAsync())
await using (var writer = await conn.BeginBinaryImportAsync(
    "COPY orders (customer_id, status, total) FROM STDIN (FORMAT BINARY)"))
{
    for (int i = 0; i < 10_000; i++)
    {
        await writer.StartRowAsync();
        await writer.WriteAsync(customer, NpgsqlDbType.Uuid);
        await writer.WriteAsync("Shipped", NpgsqlDbType.Text);
        await writer.WriteAsync(1.25m, NpgsqlDbType.Numeric);
    }
    Console.WriteLine($"COPY wrote {await writer.CompleteAsync()} rows");
}

// Reading asynchronously, with typed getters.
await using (var query = dataSource.CreateCommand(
    "SELECT status, count(*), sum(total) FROM orders GROUP BY status ORDER BY status"))
await using (var reader = await query.ExecuteReaderAsync())
{
    while (await reader.ReadAsync())
    {
        Console.WriteLine($"{reader.GetString(0),-8} {reader.GetInt64(1),6} {reader.GetFieldValue<decimal>(2),10:F2}");
    }
}
```

```console
$ dotnet run npgsql-basics.cs
RETURNING gave a version 7 UUID: True
batch inserted 3 rows
COPY wrote 10000 rows
New           1      42.50
Paid          3      60.00
Shipped   10000   12500.00
```

`uuidv7()` is a PostgreSQL 18 function that returns time-ordered UUIDs (good for index locality); in .NET the equivalent is `Guid.CreateVersion7()`. Connection pooling is on by default for every provider: `OpenConnectionAsync` takes a physical connection from the pool and `DisposeAsync` gives it back, so opening and closing connections per operation is cheap and correct. Tune it in the connection string (`Maximum Pool Size=100;Minimum Pool Size=0;Connection Idle Lifetime=300`).

### Provider-agnostic code

Library code that must not depend on a specific provider can use the base classes and a `DbProviderFactory` (or a `DbDataSource`):

```csharp
DbProviderFactory factory = SqliteFactory.Instance;           // or NpgsqlFactory.Instance, SqlClientFactory.Instance
await using DbConnection connection = factory.CreateConnection()!;
connection.ConnectionString = "Data Source=app.db";
await connection.OpenAsync();
await using DbCommand cmd = connection.CreateCommand();
cmd.CommandText = "SELECT 1";
DbParameter p = cmd.CreateParameter();                          // provider-specific parameter object
```

In practice, SQL dialects differ enough (paging, upserts, identity retrieval, parameter syntax) that fully portable SQL is rare. This is one of the strongest arguments for EF Core or Dapper with per-provider SQL.

---

## 5. Dapper

[Dapper](https://github.com/DapperLib/Dapper) is a set of extension methods on `DbConnection` (`Query<T>`, `Execute`, `QueryMultiple` ...). It creates the command, adds parameters from an object, executes, and maps each row to a `T` by matching column names to properties or constructor parameters. It caches the mapping code per query, so after the first call it is almost as fast as hand-written ADO.NET. It has no change tracking, no relationships and no SQL generation: you write all the SQL.

Dapper generates its mapping code at run time with `System.Reflection.Emit`. A file-based app that keeps the default `PublishAot=true` runs with dynamic code *disabled*, so every Dapper call fails with `PlatformNotSupportedException: Dynamic code generation is not supported on this platform`. The examples therefore set `#:property PublishAot=false`, like the EF Core ones.

Dapper is licensed under Apache 2.0. Version 2.1 targets .NET 8+ (and older frameworks); there is a separate source-generated variant, `Dapper.AOT`, for Native AOT ([guide 10](10-performance-and-low-level.md)).

### Queries, parameters and commands

```csharp
// file: dapper-basics.cs
#:package Microsoft.Data.Sqlite@11.0.0
#:package Dapper@2.1.100
#:property PublishAot=false
using Dapper;
using Microsoft.Data.Sqlite;

using var db = new SqliteConnection("Data Source=:memory:");
db.Open();      // Dapper opens a closed connection itself, but an in-memory DB must stay open

db.Execute("""
    CREATE TABLE orders (id INTEGER PRIMARY KEY, customer TEXT NOT NULL, status TEXT NOT NULL, total REAL NOT NULL);
    """);

// Execute with an anonymous object: property names become parameter names.
int rows = db.Execute("INSERT INTO orders (customer, status, total) VALUES (@Customer, @Status, @Total)",
    new { Customer = "ann", Status = "Paid", Total = 30.5 });
Console.WriteLine($"inserted {rows}");

// Execute with a SEQUENCE of objects runs the command once per element.
rows = db.Execute("INSERT INTO orders (customer, status, total) VALUES (@Customer, @Status, @Total)",
    new[]
    {
        new { Customer = "bob", Status = "New", Total = 12.0 },
        new { Customer = "ann", Status = "Shipped", Total = 99.99 },
        new { Customer = "cid", Status = "Cancelled", Total = 5.0 },
    });
Console.WriteLine($"inserted {rows}");

// Query<T> maps columns to properties by name (case-insensitive).
foreach (var o in db.Query<OrderRow>("SELECT id, customer, status, total FROM orders WHERE customer = @c ORDER BY id", new { c = "ann" }))
    Console.WriteLine(o);

// Scalars and single rows
long count = db.ExecuteScalar<long>("SELECT count(*) FROM orders");
var first = db.QuerySingle<OrderRow>("SELECT * FROM orders WHERE id = @id", new { id = 1 });
var missing = db.QuerySingleOrDefault<OrderRow>("SELECT * FROM orders WHERE id = @id", new { id = 42 });
Console.WriteLine($"count={count}, first={first.Customer}, missing is null: {missing is null}");

// List parameters: Dapper expands "IN @ids" into "IN (@ids1, @ids2, ...)".
var ids = new[] { 1, 3, 4 };
var some = db.Query<string>("SELECT customer FROM orders WHERE id IN @ids ORDER BY id", new { ids });
Console.WriteLine(string.Join(", ", some));

// Dynamic rows when you do not want a type (each row is a DapperRow / IDictionary<string, object>)
foreach (dynamic r in db.Query("SELECT status, count(*) AS n FROM orders GROUP BY status ORDER BY status"))
    Console.WriteLine($"{r.status}: {r.n}");

class OrderRow
{
    public long Id { get; set; }
    public string Customer { get; set; } = "";
    public string Status { get; set; } = "";
    public double Total { get; set; }
    public override string ToString() => $"#{Id} {Customer} {Status} {Total}";
}
```

```console
$ dotnet run dapper-basics.cs
inserted 1
inserted 3
#1 ann Paid 30.5
#3 ann Shipped 99.99
count=4, first=ann, missing is null: True
ann, ann, cid
Cancelled: 1
New: 1
Paid: 1
Shipped: 1
```

The method names tell you what they expect, the same way LINQ does:

| Method | Rows expected | Zero rows | Several rows |
|---|---|---|---|
| `Query<T>` | any | empty sequence | all of them |
| `QueryFirst<T>` | at least 1 | throws | takes the first |
| `QueryFirstOrDefault<T>` | 0 or more | `default` | takes the first |
| `QuerySingle<T>` | exactly 1 | throws | throws |
| `QuerySingleOrDefault<T>` | 0 or 1 | `default` | throws |
| `ExecuteScalar<T>` | first column of first row | `default` | ignores the rest |
| `Execute` | none (returns affected rows) | | |

Every method has an `...Async` twin (`QueryAsync`, `ExecuteAsync` ...). Use them in server code.

### Records and exact types

Dapper can also map to a record (or any type with a constructor), but then it matches the constructor **by name and by type**. With SQLite every integer is a 64-bit `long`, so a record with an `int Id` does not match:

```csharp
// file: dapper-records.cs
#:package Microsoft.Data.Sqlite@11.0.0
#:package Dapper@2.1.100
#:property PublishAot=false
using Dapper;
using Microsoft.Data.Sqlite;

using var db = new SqliteConnection("Data Source=:memory:");
db.Open();
db.Execute("CREATE TABLE t (id INTEGER, name TEXT); INSERT INTO t VALUES (1, 'pen');");

try
{
    var bad = db.QuerySingle<WithInt>("SELECT id, name FROM t");
}
catch (InvalidOperationException ex)
{
    Console.WriteLine(ex.Message);
}

var ok = db.QuerySingle<WithLong>("SELECT id, name FROM t");
Console.WriteLine(ok);

record WithInt(int Id, string Name);
record WithLong(long Id, string Name);
```

```console
$ dotnet run dapper-records.cs
A parameterless default constructor or one matching signature (System.Int64 id, System.String name) is required for WithInt materialization
WithLong { Id = 1, Name = pen }
```

The error message tells you the exact signature Dapper looked for: `(System.Int64 id, System.String name)`. So either use a class with settable properties (Dapper converts compatible numeric types when it sets a property) or make the record's parameter types match what the provider returns. `CAST(id AS INT)` does not help on SQLite, because SQLite stores every integer as 64 bits.

### Multi-mapping: joins into object graphs

A join returns one flat row per order item. Dapper's multi-mapping splits each row into several objects at the column named in `splitOn` (default `Id`), and calls your function to stitch them together. Because the order is repeated on every row, de-duplicate with a dictionary:

```csharp
// file: dapper-multimap.cs
#:package Microsoft.Data.Sqlite@11.0.0
#:package Dapper@2.1.100
#:property PublishAot=false
using Dapper;
using Microsoft.Data.Sqlite;

using var db = new SqliteConnection("Data Source=:memory:");
db.Open();
db.Execute("""
    CREATE TABLE orders (id INTEGER PRIMARY KEY, customer TEXT, status TEXT);
    CREATE TABLE order_items (id INTEGER PRIMARY KEY, order_id INTEGER, sku TEXT, quantity INTEGER, unit_price REAL);
    INSERT INTO orders VALUES (1, 'ann', 'Paid'), (2, 'bob', 'New');
    INSERT INTO order_items VALUES (10, 1, 'PEN', 2, 1.5), (11, 1, 'INK', 1, 7.0), (12, 2, 'PAD', 3, 2.0);
    """);

const string sql = """
    SELECT o.id, o.customer, o.status,
           i.id AS item_id, i.sku, i.quantity, i.unit_price AS unitprice
    FROM orders o JOIN order_items i ON i.order_id = o.id
    ORDER BY o.id, i.id
    """;

var byId = new Dictionary<long, Order>();
db.Query<Order, OrderItem, Order>(sql, (order, item) =>
    {
        if (!byId.TryGetValue(order.Id, out var existing))
            byId.Add(order.Id, existing = order);
        existing.Items.Add(item);
        return existing;
    },
    splitOn: "item_id");      // columns from item_id onwards belong to OrderItem

foreach (var o in byId.Values)
    Console.WriteLine($"{o.Id} {o.Customer} {o.Status}: {string.Join(", ", o.Items.Select(i => $"{i.Quantity}x{i.Sku}@{i.UnitPrice}"))}");

// QueryMultiple: several result sets in one round trip
using var multi = db.QueryMultiple("SELECT count(*) FROM orders; SELECT sku FROM order_items ORDER BY sku;");
long orderCount = multi.ReadSingle<long>();
var skus = multi.Read<string>().ToList();
Console.WriteLine($"{orderCount} orders, skus: {string.Join(",", skus)}");

class Order
{
    public long Id { get; set; }
    public string Customer { get; set; } = "";
    public string Status { get; set; } = "";
    public List<OrderItem> Items { get; } = [];
}
class OrderItem
{
    public long Item_Id { get; set; }
    public string Sku { get; set; } = "";
    public long Quantity { get; set; }
    public double UnitPrice { get; set; }
}
```

```console
$ dotnet run dapper-multimap.cs
1 ann Paid: 2xPEN@1.5, 1xINK@7
2 bob New: 3xPAD@2
2 orders, skus: INK,PAD,PEN
```

Column-to-property matching ignores case but not underscores, which is why the SQL aliases `unit_price AS unitprice`. To map `snake_case` columns globally, set `DefaultTypeMap.MatchNamesWithUnderscores = true;` once at startup.

### Dapper with PostgreSQL: async, arrays, transactions, output

```csharp
// file: dapper-pg.cs
#:package Testcontainers.PostgreSql@4.17.0
#:package Npgsql@11.0.0
#:package Dapper@2.1.100
#:property PublishAot=false
using Dapper;
using Microsoft.Extensions.Logging.Abstractions;
using Npgsql;
using Testcontainers.PostgreSql;

await using var container = new PostgreSqlBuilder("postgres:18-alpine").WithLogger(NullLogger.Instance).Build();
await container.StartAsync();
await using var dataSource = NpgsqlDataSource.Create(container.GetConnectionString());

DefaultTypeMap.MatchNamesWithUnderscores = true;   // customer_id -> CustomerId

await using var conn = await dataSource.OpenConnectionAsync();
await conn.ExecuteAsync("""
    CREATE TABLE orders (
        id uuid PRIMARY KEY, customer_id uuid NOT NULL, status text NOT NULL,
        total numeric(12,2) NOT NULL, created_at timestamptz NOT NULL);
    CREATE TABLE audit (id bigint GENERATED ALWAYS AS IDENTITY, message text NOT NULL);
    """);

var ann = Guid.Parse("11111111-1111-1111-1111-111111111111");
var created = new DateTimeOffset(2026, 12, 1, 9, 0, 0, TimeSpan.Zero);

// A transaction: pass it to every call (Dapper does not find it by itself).
await using (var tx = await conn.BeginTransactionAsync())
{
    for (int i = 1; i <= 3; i++)
    {
        await conn.ExecuteAsync(
            "INSERT INTO orders VALUES (@Id, @CustomerId, @Status, @Total, @CreatedAt)",
            new
            {
                Id = Guid.CreateVersion7(created.AddMinutes(i)), CustomerId = ann,
                Status = i == 3 ? "Paid" : "New", Total = 10m * i, CreatedAt = created.AddMinutes(i),
            },
            tx);
    }
    long auditId = await conn.ExecuteScalarAsync<long>(
        "INSERT INTO audit (message) VALUES (@m) RETURNING id", new { m = "3 orders imported" }, tx);
    await tx.CommitAsync();
    Console.WriteLine($"committed, audit id {auditId}");
}

// PostgreSQL arrays: pass a .NET array and use = ANY(@p) instead of Dapper's IN expansion.
var statuses = new[] { "Paid", "Shipped" };
var paid = await conn.QueryAsync<Order>(
    "SELECT * FROM orders WHERE status = ANY(@statuses) ORDER BY created_at", new { statuses });
foreach (var o in paid) Console.WriteLine($"{o.Status} {o.Total} {o.CreatedAt:yyyy-MM-dd HH:mm}");

// Positional record: the constructor signature must match the column types exactly.
var summary = await conn.QuerySingleAsync<Summary>(
    "SELECT count(*) AS count, sum(total) AS total FROM orders WHERE customer_id = @ann", new { ann });
Console.WriteLine(summary);

// Unbuffered streaming for big result sets: rows are mapped while they arrive.
await foreach (var o in conn.QueryUnbufferedAsync<Order>("SELECT * FROM orders ORDER BY created_at"))
    Console.Write($"{o.Total} ");
Console.WriteLine();

// Npgsql returns timestamptz as DateTime with Kind=Utc, so the record uses DateTime, not DateTimeOffset.
record Order(Guid Id, Guid CustomerId, string Status, decimal Total, DateTime CreatedAt);
record Summary(long Count, decimal Total);
```

```console
$ dotnet run dapper-pg.cs
committed, audit id 1
Paid 30.00 2026-12-01 09:03
Summary { Count = 3, Total = 60.00 }
10.00 20.00 30.00
```

A surprise hides in the `Order` record: PostgreSQL `timestamptz` columns are read by Npgsql as `DateTime` with `Kind = Utc`, not as `DateTimeOffset`. A record declared with `DateTimeOffset CreatedAt` fails with *"A parameterless default constructor or one matching signature (System.Guid id, System.Guid customer_id, System.String status, System.Decimal total, System.DateTime created_at) is required"*. Writing works either way: Npgsql accepts a `DateTimeOffset` parameter as long as its offset is zero (it rejects other offsets rather than converting silently). EF Core hides this, because its Npgsql provider maps `DateTimeOffset` properties for you.

`Query` is **buffered** by default: the whole result is read into a list before you see the first row, and the connection is free again when the call returns. `QueryUnbufferedAsync` returns an `IAsyncEnumerable<T>` that maps rows as they arrive; the connection stays busy until you finish enumerating.

### Type handlers

For types Dapper does not know (strongly typed IDs, JSON documents), register a `SqlMapper.TypeHandler<T>`:

```csharp
// file: dapper-typehandler.cs
#:package Microsoft.Data.Sqlite@11.0.0
#:package Dapper@2.1.100
#:property PublishAot=false
using System.Data;
using Dapper;
using Microsoft.Data.Sqlite;

SqlMapper.AddTypeHandler(new OrderIdHandler());

using var db = new SqliteConnection("Data Source=:memory:");
db.Open();
db.Execute("CREATE TABLE orders (id TEXT PRIMARY KEY, customer TEXT)");

var id = new OrderId(Guid.Parse("0193a5f0-0000-7000-8000-000000000001"));
db.Execute("INSERT INTO orders VALUES (@id, @customer)", new { id, customer = "ann" });
var row = db.QuerySingle<OrderRow>("SELECT id, customer FROM orders");
Console.WriteLine($"{row.Id} -> {row.Customer}");

readonly record struct OrderId(Guid Value)
{
    public override string ToString() => $"order-{Value}";
}

class OrderIdHandler : SqlMapper.TypeHandler<OrderId>
{
    public override void SetValue(IDbDataParameter parameter, OrderId value) => parameter.Value = value.Value.ToString();
    public override OrderId Parse(object value) => new(Guid.Parse((string)value));
}

class OrderRow
{
    public OrderId Id { get; set; }
    public string Customer { get; set; } = "";
}
```

```console
$ dotnet run dapper-typehandler.cs
order-0193a5f0-0000-7000-8000-000000000001 -> ann
```

### Dapper or EF Core?

Dapper is not "faster EF Core"; it is a different trade-off. EF Core 11 with `AsNoTracking` and projections is within a small margin of Dapper for typical queries, and it writes the SQL, handles relationships and migrations, and catches typos at compile time. Dapper wins when the SQL is the point: complex reporting queries, database-specific features, stored procedures, and teams who want to see every statement. Many projects use both: EF Core for the write side, Dapper or `SqlQuery` ([section 15](#15-raw-sql)) for a few read models.

---

## 6. EF Core fundamentals: DbContext, providers and lifetime

### The moving parts

| Concept | What it is | Java/JPA analogue |
|---|---|---|
| **Entity type** | A class mapped to a table (has a key, has identity) | `@Entity` |
| **`DbContext`** | A session: holds the connection, the change tracker and the model; unit of work | `EntityManager` / Hibernate `Session` |
| **`DbSet<T>`** | The entry point for queries and adds for one entity type | Spring Data repository, `em.createQuery` |
| **Model** | EF Core's metadata (tables, columns, keys, relationships) built from your classes, conventions and configuration; built once and cached per context type | Hibernate metamodel |
| **Provider** | Translates queries and updates to a specific database (`UseSqlite`, `UseNpgsql`, `UseSqlServer`) | Hibernate dialect + JDBC driver |
| **Change tracker** | Remembers loaded entities and their original values; `SaveChanges` turns differences into `INSERT`/`UPDATE`/`DELETE` | Persistence context + dirty checking |

### A first complete program

```csharp
// file: ef-first.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<OrdersDb>().UseSqlite(connection).Options;

var customer = Guid.Parse("11111111-1111-1111-1111-111111111111");

// 1. Create the schema and add data
using (var db = new OrdersDb(options))
{
    db.Database.EnsureCreated();
    var order = new Order { Id = Guid.CreateVersion7(), CustomerId = customer, CreatedAt = DateTimeOffset.UnixEpoch };
    order.Items.Add(new OrderItem { Sku = "PEN", Quantity = 2, UnitPrice = 1.50m });
    order.Items.Add(new OrderItem { Sku = "INK", Quantity = 1, UnitPrice = 7.00m });
    db.Orders.Add(order);                 // the whole graph is tracked as Added
    int written = db.SaveChanges();       // one transaction: 1 order + 2 items
    Console.WriteLine($"SaveChanges wrote {written} rows");
}

// 2. Query in a NEW context (a fresh unit of work)
using (var db = new OrdersDb(options))
{
    var order = db.Orders.Include(o => o.Items).Single(o => o.CustomerId == customer);
    Console.WriteLine($"{order.Status}, {order.Items.Count} items, total {order.Total}");

    order.Status = OrderStatus.Paid;      // just change the object...
    db.SaveChanges();                     // ...EF Core detects the change and issues an UPDATE
}

using (var db = new OrdersDb(options))
{
    Console.WriteLine(db.Orders.Select(o => o.Status).Single());
}

public enum OrderStatus { New, Paid, Shipped, Cancelled }

public class Order
{
    public Guid Id { get; set; }
    public Guid CustomerId { get; set; }
    public OrderStatus Status { get; set; }
    public DateTimeOffset CreatedAt { get; set; }
    public List<OrderItem> Items { get; } = [];
    public decimal Total => Items.Sum(i => i.UnitPrice * i.Quantity);   // not mapped: no setter
}

public class OrderItem
{
    public int Id { get; set; }
    public Guid OrderId { get; set; }
    public string Sku { get; set; } = "";
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}

public class OrdersDb(DbContextOptions<OrdersDb> options) : DbContext(options)
{
    public DbSet<Order> Orders => Set<Order>();
}
```

```console
$ dotnet run ef-first.cs
SaveChanges wrote 3 rows
New, 2 items, total 10.0
Paid
```

The total prints as `10.0`, not `10.00`: SQLite has no decimal type, so EF Core stored the prices as text, and `1.50` came back as `1.5`. Keep that in mind when you test money with SQLite.

Things EF Core worked out by itself (these are **conventions**, [section 7](#7-modeling-conventions-annotations-and-the-fluent-api)):

- `Order.Id` and `OrderItem.Id` are primary keys because they are called `Id`.
- `Order.Items` plus `OrderItem.OrderId` form a one-to-many relationship with a required foreign key.
- `OrderItem` is part of the model even without a `DbSet`, because `Order` references it.
- `Total` is not mapped: it has no setter. Read-only computed properties are ignored.
- The enum is stored as an integer.

### Configuring a context

There are two ways to give a context its options. Use constructor injection (`DbContextOptions<T>`) in applications; `OnConfiguring` is fine for tools and tiny programs.

```csharp
// Option 1: options from outside (DI, tests). Preferred.
public class OrdersDb(DbContextOptions<OrdersDb> options) : DbContext(options) { ... }

// Option 2: the context configures itself.
public class OrdersDb : DbContext
{
    protected override void OnConfiguring(DbContextOptionsBuilder options)
        => options.UseNpgsql("Host=localhost;Database=orders;Username=app;Password=secret");
}
```

The most useful options:

| Option | Effect |
|---|---|
| `UseNpgsql(cs, o => ...)` / `UseSqlite` / `UseSqlServer` | Provider and provider options (`o.EnableRetryOnFailure()`, `o.CommandTimeout(30)`, `o.MigrationsAssembly("...")`, `o.UseQuerySplittingBehavior(...)`) |
| `LogTo(Console.WriteLine, LogLevel.Information)` | Simple logging without a logger factory |
| `EnableSensitiveDataLogging()` | Log parameter values (development only: PII!) |
| `EnableDetailedErrors()` | Better messages for materialization errors (small cost) |
| `UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking)` | Make every query no-tracking by default |
| `AddInterceptors(...)` | Plug interceptors in ([section 20](#20-interceptors-and-events)) |
| `UseSeeding` / `UseAsyncSeeding` | Seed data on `EnsureCreated`/`Migrate` ([section 22](#22-seeding)) |
| `UseModel(CompiledModel.Instance)` | Use a pre-compiled model ([section 23](#23-performance)) |
| `ConfigureWarnings(w => w.Throw(...))` | Turn specific warnings into exceptions |

### Lifetime: one context per unit of work

A `DbContext` is designed to be **short-lived and used by one thread at a time**. In a web app, the natural unit of work is one HTTP request, so `AddDbContext` registers the context as **scoped** ([guide 06](06-hosting-di-config-logging.md) explains lifetimes):

```csharp
builder.Services.AddDbContext<OrdersDb>(o => o.UseNpgsql(builder.Configuration.GetConnectionString("orders")));
// or, recycling context instances (section 23):
builder.Services.AddDbContextPool<OrdersDb>(o => o.UseNpgsql(...));
```

Why short-lived?

- The change tracker grows with every entity loaded; a long-lived context gets slower and holds stale data.
- After an exception in `SaveChanges`, the tracked state may be half-applied; throwing the context away is the easy recovery.
- A context is **not thread-safe**. Two concurrent operations on the same instance throw:

```csharp
// file: ef-concurrency-misuse.cs
#:package Npgsql.EntityFrameworkCore.PostgreSQL@11.0.0
#:package Testcontainers.PostgreSql@4.17.0
#:property PublishAot=false
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Logging.Abstractions;
using Testcontainers.PostgreSql;

await using var pg = new PostgreSqlBuilder("postgres:18-alpine").WithLogger(NullLogger.Instance).Build();
await pg.StartAsync();

var options = new DbContextOptionsBuilder<ShopDb>().UseNpgsql(pg.GetConnectionString()).Options;
await using var db = new ShopDb(options);
await db.Database.EnsureCreatedAsync();
db.Products.AddRange(Enumerable.Range(1, 500).Select(i => new Product { Name = $"P{i}" }));
await db.SaveChangesAsync();

try
{
    // Two queries in flight on ONE context: a classic bug with Task.WhenAll.
    // The first one is slow (pg_sleep) so that the two calls are guaranteed to overlap.
    var a = db.Database.SqlQuery<int>($"SELECT 1 AS \"Value\" FROM pg_sleep(0.5)").ToListAsync();
    var b = db.Products.Where(p => p.Name.Contains("2")).ToListAsync();
    await Task.WhenAll(a, b);
}
catch (InvalidOperationException ex)
{
    Console.WriteLine(ex.Message);
}

class Product { public int Id { get; set; } public string Name { get; set; } = ""; }
class ShopDb(DbContextOptions<ShopDb> o) : DbContext(o) { public DbSet<Product> Products => Set<Product>(); }
```

```console
$ dotnet run ef-concurrency-misuse.cs
A second operation was started on this context instance before a previous operation completed. This is usually caused by different threads concurrently using the same instance of DbContext. For more information on how to avoid threading issues with DbContext, see https://go.microsoft.com/fwlink/?linkid=2097913.
```

EF Core's concurrency detector stops the second call. The nasty part is that the check only fires when the calls really overlap: with two fast queries the same code usually passes (when this example used two ordinary queries it printed nothing at all), and with SQLite, whose async methods complete synchronously, it always passes. The bug then shows up under production load. Await each operation before starting the next (`await db.X.ToListAsync(); await db.Y.ToListAsync();`). If you really need parallel queries, give each one its own context through `IDbContextFactory<T>`.

### `IDbContextFactory<T>`: contexts on demand

Where there is no request scope, or where one scope needs several independent units of work (background services, Blazor Server components, parallel work), register a factory and create contexts yourself:

```csharp
// file: ef-factory.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:package Microsoft.Extensions.DependencyInjection@11.0.0
#:property PublishAot=false
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddDbContextFactory<ShopDb>(o => o.UseSqlite("Data Source=factory-demo.db"));
using var provider = services.BuildServiceProvider();

var factory = provider.GetRequiredService<IDbContextFactory<ShopDb>>();
await using (var db = await factory.CreateDbContextAsync())
{
    await db.Database.EnsureDeletedAsync();
    await db.Database.EnsureCreatedAsync();
    db.Products.AddRange(Enumerable.Range(1, 100).Select(i => new Product { Name = $"P{i}", Price = i }));
    await db.SaveChangesAsync();
}

// Parallel queries are fine: every task gets its own context (and its own connection).
var results = await Task.WhenAll(
    Task.Run(async () => { await using var db = await factory.CreateDbContextAsync(); return await db.Products.CountAsync(p => p.Price < 50); }),
    Task.Run(async () => { await using var db = await factory.CreateDbContextAsync(); return await db.Products.CountAsync(p => p.Price >= 50); }));
Console.WriteLine($"cheap={results[0]}, expensive={results[1]}");

class Product { public int Id { get; set; } public string Name { get; set; } = ""; public decimal Price { get; set; } }
class ShopDb(DbContextOptions<ShopDb> o) : DbContext(o) { public DbSet<Product> Products => Set<Product>(); }
```

```console
$ dotnet run ef-factory.cs
cheap=49, expensive=51
```

`AddDbContextFactory` also registers the context itself as scoped, so you can inject either.

### Seeing the SQL: `ToQueryString` and logging

You should always know what SQL your LINQ becomes. Two tools:

- `query.ToQueryString()` returns the SQL for a query **without running it** (parameters are shown as `DECLARE`/`.param set` lines depending on the provider).
- `LogTo(...)` (or the normal `ILoggerFactory` from the host) logs every command that is executed. Filter on `DbLoggerCategory.Database.Command.Name` or on the `RelationalEventId.CommandExecuted` event.

```csharp
// file: ef-sql.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Diagnostics;
using Microsoft.Extensions.Logging;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<ShopDb>()
    .UseSqlite(connection)
    .LogTo(Console.WriteLine,
           [RelationalEventId.CommandExecuted],        // only executed commands
           LogLevel.Information,
           DbContextLoggerOptions.None)                 // no timestamp/category header
    .Options;

using var db = new ShopDb(options);
db.Database.EnsureCreated();

decimal max = 10m;
var query = db.Products.Where(p => p.Price < max && p.Name.StartsWith("P")).OrderBy(p => p.Name).Take(3);

Console.WriteLine("--- ToQueryString (not executed)");
Console.WriteLine(query.ToQueryString());
Console.WriteLine("--- executed");
var list = query.ToList();

class Product { public int Id { get; set; } public string Name { get; set; } = ""; public decimal Price { get; set; } }
class ShopDb(DbContextOptions<ShopDb> o) : DbContext(o) { public DbSet<Product> Products => Set<Product>(); }
```

```console
$ dotnet run ef-sql.cs
Executed DbCommand (<any>ms) [Parameters=[], CommandType='Text', CommandTimeout='30']
SELECT COUNT(*) FROM "sqlite_master" WHERE "type" = 'table' AND "rootpage" IS NOT NULL;
Executed DbCommand (<any>ms) [Parameters=[], CommandType='Text', CommandTimeout='30']
CREATE TABLE "Products" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_Products" PRIMARY KEY AUTOINCREMENT,
    "Name" TEXT NOT NULL,
    "Price" TEXT NOT NULL
);
--- ToQueryString (not executed)
.param set @max '10.0'
.param set @p 3

SELECT "p"."Id", "p"."Name", "p"."Price"
FROM "Products" AS "p"
WHERE ef_compare("p"."Price", @max) < 0 AND "p"."Name" LIKE 'P%'
ORDER BY "p"."Name"
LIMIT @p
--- executed
Executed DbCommand (<any>ms) [Parameters=[@max='?' (DbType = Decimal), @p='?' (DbType = Int32)], CommandType='Text', CommandTimeout='30']
SELECT "p"."Id", "p"."Name", "p"."Price"
FROM "Products" AS "p"
WHERE ef_compare("p"."Price", @max) < 0 AND "p"."Name" LIKE 'P%'
ORDER BY "p"."Name"
LIMIT @p
```

Notice that the `EnsureCreated` DDL was logged too (it is a command), that parameter values show as `?` (EF Core does not log values unless you call `EnableSensitiveDataLogging()`), and that `decimal` comparisons on SQLite go through a custom `ef_compare` function, because SQLite has no decimal type ([section 11](#11-value-converters-enums-shadow-properties-and-backing-fields) shows how to store money).

In an ASP.NET Core app you do not need `LogTo`: EF Core logs through the host's `ILogger`. Set `"Microsoft.EntityFrameworkCore.Database.Command": "Information"` in `appsettings.Development.json` to see SQL.

---

## 7. Modeling: conventions, annotations and the Fluent API

EF Core builds its model from three sources (later wins, with one twist that the example below shows):

1. **Conventions**: rules applied to every class (a property called `Id` is the key, `string` maps to text, a non-nullable reference type is `NOT NULL` ...).
2. **Data annotations**: attributes on classes and properties (`[MaxLength(200)]`, `[Table("customers")]`). Simple, visible next to the property, but they put persistence details in your domain classes and cannot express everything.
3. **Fluent API**: code in `OnModelCreating` (or in `IEntityTypeConfiguration<T>` classes). Most powerful, keeps domain classes clean, and overrides everything else.

Pick one style per project. A common choice is Fluent API only, one configuration class per entity, plus model-wide rules in `ConfigureConventions`.

The example below uses all three and prints the PostgreSQL DDL that EF Core would create. `GenerateCreateScript()` needs only the provider, not a running server, so it is a quick way to check a mapping:

```csharp
// file: modeling.cs
#:package Npgsql.EntityFrameworkCore.PostgreSQL@11.0.0
#:property PublishAot=false
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

using var db = new CatalogDb();
Console.WriteLine(db.Database.GenerateCreateScript());

// --- Data annotations -------------------------------------------------------
[Table("customers")]
[Index(nameof(Email), IsUnique = true)]
public class Customer
{
    public int Id { get; set; }                       // convention: key + identity
    [MaxLength(200)] public required string Name { get; set; }
    [MaxLength(320)] public required string Email { get; set; }
    public string? Phone { get; set; }                // nullable reference type -> NULL
    [Column("vip")] public bool IsVip { get; set; }
    [NotMapped] public string DisplayName => $"{Name} <{Email}>";
}

// --- Fluent API in a configuration class -------------------------------------
public class Product
{
    public int Id { get; set; }
    public string Sku { get; set; } = "";
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
    public int Stock { get; set; }
    public bool Discontinued { get; set; }
}

public class ProductConfiguration : IEntityTypeConfiguration<Product>
{
    public void Configure(EntityTypeBuilder<Product> b)
    {
        b.ToTable("products", t =>
        {
            t.HasComment("Sellable items");
            t.HasCheckConstraint("ck_products_stock", "\"Stock\" >= 0");
        });
        b.Property(p => p.Sku).HasMaxLength(32).IsRequired();
        b.HasIndex(p => p.Sku).IsUnique();
        b.Property(p => p.Price).HasPrecision(10, 2);        // overrides the convention below
        b.HasIndex(p => p.Name).HasFilter("NOT \"Discontinued\"");   // partial index
    }
}

public class CatalogDb : DbContext
{
    public DbSet<Customer> Customers => Set<Customer>();
    public DbSet<Product> Products => Set<Product>();

    protected override void OnConfiguring(DbContextOptionsBuilder o)
        => o.UseNpgsql("Host=unused");                    // never connects in this example

    // Model-wide rules ("pre-convention configuration")
    protected override void ConfigureConventions(ModelConfigurationBuilder c)
    {
        c.Properties<decimal>().HavePrecision(18, 4);
        c.Properties<string>().HaveMaxLength(500);       // default for strings without [MaxLength]
    }

    protected override void OnModelCreating(ModelBuilder b)
    {
        b.ApplyConfigurationsFromAssembly(typeof(CatalogDb).Assembly);   // finds ProductConfiguration
    }
}
```

```console
$ dotnet run modeling.cs
CREATE TABLE customers (
    "Id" integer GENERATED BY DEFAULT AS IDENTITY,
    "Name" character varying(500) NOT NULL,
    "Email" character varying(500) NOT NULL,
    "Phone" character varying(500),
    vip boolean NOT NULL,
    CONSTRAINT "PK_customers" PRIMARY KEY ("Id")
);


CREATE TABLE products (
    "Id" integer GENERATED BY DEFAULT AS IDENTITY,
    "Sku" character varying(32) NOT NULL,
    "Name" character varying(500) NOT NULL,
    "Price" numeric(10,2) NOT NULL,
    "Stock" integer NOT NULL,
    "Discontinued" boolean NOT NULL,
    CONSTRAINT "PK_products" PRIMARY KEY ("Id"),
    CONSTRAINT ck_products_stock CHECK ("Stock" >= 0)
);
COMMENT ON TABLE products IS 'Sellable items';


CREATE UNIQUE INDEX "IX_customers_Email" ON customers ("Email");


CREATE INDEX "IX_products_Name" ON products ("Name") WHERE NOT "Discontinued";


CREATE UNIQUE INDEX "IX_products_Sku" ON products ("Sku");
```

Read the DDL against the code:

- `required string Name` became `NOT NULL`; `string? Phone` became nullable. With nullable reference types enabled (the default in new projects), the C# nullability *is* the database nullability.
- **Surprise:** `Name` and `Email` are `varchar(500)`, not 200 and 320. The model-wide `HaveMaxLength(500)` in `ConfigureConventions` ("pre-convention configuration") is applied as an explicit setting, and it beats data annotations such as `[MaxLength]`. Only the Fluent API (`HasMaxLength(32)` on `Sku`) overrides it. So the real order of precedence is: conventions < data annotations < `ConfigureConventions` < Fluent API in `OnModelCreating`. If you use model-wide defaults, configure the exceptions with the Fluent API.
- `Price` uses `numeric(10,2)` (Fluent API beats the convention), while a `decimal` without configuration would get `numeric(18,4)`.
- Identity columns use `GENERATED BY DEFAULT AS IDENTITY` on PostgreSQL.

Useful model-building APIs at a glance:

| Goal | Fluent API | Annotation |
|---|---|---|
| Table name / schema | `ToTable("orders", "sales")` | `[Table("orders", Schema = "sales")]` |
| Column name / type | `Property(x => x.P).HasColumnName("p").HasColumnType("jsonb")` | `[Column("p", TypeName = "jsonb")]` |
| Required / optional | `IsRequired()` / `IsRequired(false)` | `[Required]` |
| Length / precision | `HasMaxLength(50)`, `HasPrecision(10, 2)` | `[MaxLength(50)]`, `[Precision(10, 2)]` |
| Exclude a property / type | `Ignore(x => x.P)` / `modelBuilder.Ignore<T>()` | `[NotMapped]` |
| Index | `HasIndex(x => new { x.A, x.B }).IsUnique().HasFilter(...)` | `[Index(nameof(A), nameof(B), IsUnique = true)]` |
| Key | `HasKey(x => x.Code)` | `[Key]`, `[PrimaryKey(nameof(A), nameof(B))]` |
| Default value | `HasDefaultValue(0)`, `HasDefaultValueSql("now()")` | (none) |
| Check constraint | `ToTable(t => t.HasCheckConstraint(...))` | (none) |
| Comment | `HasComment("...")` | `[Comment("...")]` |
| Keyless type (view, raw SQL) | `HasNoKey()`, `ToView("v_orders")` | `[Keyless]` |

### Naming conventions: PascalCase or snake_case

By default EF Core uses your C# names, so PostgreSQL gets quoted identifiers like `"CustomerId"`. Many PostgreSQL teams prefer `snake_case`. The community package `EFCore.NamingConventions` (by the Npgsql maintainer, version 11.0.0) does it in one line:

```csharp
options.UseNpgsql(cs).UseSnakeCaseNamingConvention();   // "CustomerId" -> customer_id, "OrderItems" -> order_items
```

Decide this before the first migration; changing it later renames every table and column.

---

## 8. Keys and value generation

### Primary keys

| Key type | How EF Core generates values | Notes |
|---|---|---|
| `int` / `long` | Database identity (`IDENTITY`, `GENERATED ... AS IDENTITY`, SQLite `AUTOINCREMENT`) | Value known only after `INSERT`; EF Core reads it back (`RETURNING`/`OUTPUT`) |
| `Guid` | Generated **on the client** by EF Core before the insert | No round trip needed; works with batching; see below for ordering |
| `string`, natural keys | Not generated: you set it | e.g. ISO country code |
| Composite | Not generated | `HasKey(x => new { x.OrderId, x.LineNo })` or `[PrimaryKey(...)]` |

A key property whose value is the CLR default (`0`, `Guid.Empty`) is treated as "not set yet" and gets a generated value on `Add`. If you set it yourself, EF Core uses your value.

Random (version 4) GUIDs are bad clustered-index keys because inserts land on random pages. EF Core's SQL Server provider generates sequential GUIDs, and the Npgsql provider generates **version 7** UUIDs (time-ordered), as the example shows. In your own code, `Guid.CreateVersion7()` (.NET 9+) gives the same property.

### Value generation on PostgreSQL

```csharp
// file: keys.cs
#:package Npgsql.EntityFrameworkCore.PostgreSQL@11.0.0
#:package Testcontainers.PostgreSql@4.17.0
#:property PublishAot=false
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Logging.Abstractions;
using Testcontainers.PostgreSql;

await using var pg = new PostgreSqlBuilder("postgres:18-alpine").WithLogger(NullLogger.Instance).Build();
await pg.StartAsync();
var options = new DbContextOptionsBuilder<KeysDb>().UseNpgsql(pg.GetConnectionString()).Options;

await using (var db = new KeysDb(options))
{
    await db.Database.EnsureCreatedAsync();

    var order = new Order { Customer = "ann" };
    db.Orders.Add(order);
    Console.WriteLine($"After Add:  Id version {order.Id.Version}, Number {order.Number}, CreatedAt set: {order.CreatedAt != default}");

    order.Lines.Add(new OrderLine { LineNo = 1, Sku = "PEN", Quantity = 2, UnitPrice = 1.5m });
    order.Lines.Add(new OrderLine { LineNo = 2, Sku = "INK", Quantity = 1, UnitPrice = 7m });
    db.Invoices.Add(new Invoice { OrderNumberText = "X" });
    db.Invoices.Add(new Invoice { OrderNumberText = "Y" });
    await db.SaveChangesAsync();

    Console.WriteLine($"After Save: Number {order.Number}, CreatedAt set: {order.CreatedAt != default}");
    foreach (var l in order.Lines) Console.WriteLine($"  line {l.OrderId == order.Id}/{l.LineNo}: {l.Sku} amount {l.Amount}");
    Console.WriteLine($"Invoice numbers: {string.Join(", ", db.Invoices.OrderBy(i => i.Number).Select(i => i.Number))}");
}

public class Order
{
    public Guid Id { get; set; }                       // client-generated UUIDv7
    public long Number { get; set; }                   // alternate key, from a sequence
    public string Customer { get; set; } = "";
    public DateTimeOffset CreatedAt { get; set; }      // database default now()
    public List<OrderLine> Lines { get; } = [];
}

public class OrderLine
{
    public Guid OrderId { get; set; }                  // composite key part 1 (and FK)
    public int LineNo { get; set; }                    // composite key part 2
    public string Sku { get; set; } = "";
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
    public decimal Amount { get; private set; }        // computed column, read back after save
}

public class Invoice
{
    public int Id { get; set; }
    public int Number { get; set; }
    public string OrderNumberText { get; set; } = "";
}

public class KeysDb(DbContextOptions<KeysDb> o) : DbContext(o)
{
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<Invoice> Invoices => Set<Invoice>();

    protected override void OnModelCreating(ModelBuilder b)
    {
        b.HasSequence<long>("order_numbers").StartsAt(1000).IncrementsBy(1);
        b.HasSequence<int>("invoice_numbers").StartsAt(1).IncrementsBy(10);

        b.Entity<Order>(e =>
        {
            e.Property(o => o.Number).HasDefaultValueSql("nextval('order_numbers')");
            e.HasAlternateKey(o => o.Number);                    // UNIQUE constraint, can be an FK target
            e.Property(o => o.CreatedAt).HasDefaultValueSql("now()");
        });

        b.Entity<OrderLine>(e =>
        {
            e.HasKey(l => new { l.OrderId, l.LineNo });
            e.Property(l => l.UnitPrice).HasPrecision(10, 2);
            e.Property(l => l.Amount)
                .HasPrecision(12, 2)
                .HasComputedColumnSql("\"Quantity\" * \"UnitPrice\"", stored: true);
        });

        b.Entity<Invoice>().Property(i => i.Number).HasDefaultValueSql("nextval('invoice_numbers')");
    }
}
```

```console
$ dotnet run keys.cs
After Add:  Id version 7, Number 0, CreatedAt set: False
After Save: Number 1000, CreatedAt set: True
  line True/1: PEN amount 3.00
  line True/2: INK amount 7.00
Invoice numbers: 1, 11
```

What happened, step by step:

- `Add` generated the `Guid` immediately (version 7). `Number` and `CreatedAt` are still `0`/`default`: they come from the database.
- `SaveChanges` sent the `INSERT ... RETURNING "Number", "CreatedAt"` and copied the values back into the object. The same happened for the computed `Amount` column.
- `OrderLine` has a composite key; its `OrderId` part was filled from the parent order (relationship fix-up).
- A database default (`HasDefaultValueSql`) is used only when EF Core does not send a value. Since `CreatedAt` is a non-nullable `DateTimeOffset`, EF Core treats `default` as "not set" and omits the column, so the database default applies.

Other generation strategies:

- **HiLo** (`UseHiLo()` on Npgsql and SQL Server): EF Core reserves blocks of numbers from a sequence, so integer keys are known before `SaveChanges` without one round trip per row.
- **`[DatabaseGenerated(DatabaseGeneratedOption.None)]`** / `ValueGeneratedNever()`: you always provide the key.
- **`ValueGeneratedOnAddOrUpdate()`** with a database trigger: EF Core reads the value back after every update.
- **Custom `ValueGenerator<T>`**: `HasValueGenerator<MyGenerator>()` for client-side schemes (for example prefixed string IDs).

---

## 9. Relationships

A relationship links a **principal** (the "one" side, which owns the key) and a **dependent** (the side with the foreign key). EF Core discovers relationships from **navigation properties** (references and collections) and **foreign key properties** named `<Navigation>Id` or `<Principal>Id`.

| Kind | Example | Default mapping |
|---|---|---|
| One-to-many | `Customer.Orders` / `Order.Customer` | FK column on the "many" table |
| One-to-one | `Order.Shipment` / `Shipment.Order` | FK (with unique index) on the dependent |
| Many-to-many, no payload | `Order.Tags` / `Tag.Orders` | Join table created by EF Core (`OrderTag`) |
| Many-to-many with payload | `Order` - `OrderItem` - `Product` | Explicit join entity with its own columns |

```csharp
// file: relationships.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<ShopDb>().UseSqlite(connection).Options;

using (var db = new ShopDb(options))
{
    Console.WriteLine(db.Database.GenerateCreateScript());
    db.Database.EnsureCreated();

    var ann = new Customer { Name = "ann" };
    var pen = new Product { Sku = "PEN", Price = 1.5m };
    var ink = new Product { Sku = "INK", Price = 7m };
    var urgent = new Tag { Name = "urgent" };
    var gift = new Tag { Name = "gift" };

    var order = new Order { Customer = ann };                              // 1:N via reference
    order.Items.Add(new OrderItem { Product = pen, Quantity = 2, UnitPrice = pen.Price });   // N:N with payload
    order.Items.Add(new OrderItem { Product = ink, Quantity = 1, UnitPrice = ink.Price });
    order.Tags.Add(urgent);                                                // N:N skip navigation
    order.Tags.Add(gift);
    order.Shipment = new Shipment { Carrier = "DHL" };                     // 1:1

    db.Add(order);          // adds the whole graph: customer, products, tags, items, shipment
    Console.WriteLine($"rows written: {db.SaveChanges()}");
}

using (var db = new ShopDb(options))
{
    var o = db.Orders
        .Include(o => o.Customer)
        .Include(o => o.Shipment)
        .Include(o => o.Tags)
        .Include(o => o.Items).ThenInclude(i => i.Product)
        .Single();
    Console.WriteLine($"{o.Customer.Name}: {string.Join(", ", o.Items.Select(i => $"{i.Quantity}x{i.Product.Sku}"))}; " +
                      $"tags [{string.Join(",", o.Tags.Select(t => t.Name).Order())}]; shipped by {o.Shipment!.Carrier}");

    // Querying across relationships: the navigation becomes a JOIN or a subquery
    var tagged = db.Tags.Select(t => new { t.Name, Orders = t.Orders.Count }).OrderBy(x => x.Name).ToList();
    Console.WriteLine(string.Join(", ", tagged));
}

public class Customer
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public List<Order> Orders { get; } = [];
}

public class Order
{
    public int Id { get; set; }
    public int CustomerId { get; set; }                    // FK (required, because int is not nullable)
    public Customer Customer { get; set; } = null!;        // reference navigation
    public List<OrderItem> Items { get; } = [];            // collection navigation
    public List<Tag> Tags { get; } = [];                   // many-to-many skip navigation
    public Shipment? Shipment { get; set; }                // optional one-to-one
}

public class Shipment
{
    public int Id { get; set; }
    public int OrderId { get; set; }                       // FK on the dependent side of 1:1
    public string Carrier { get; set; } = "";
}

public class Tag
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public List<Order> Orders { get; } = [];
}

public class Product
{
    public int Id { get; set; }
    public string Sku { get; set; } = "";
    public decimal Price { get; set; }
}

public class OrderItem                                     // join entity WITH payload
{
    public int OrderId { get; set; }
    public int ProductId { get; set; }
    public Product Product { get; set; } = null!;
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}

public class ShopDb(DbContextOptions<ShopDb> o) : DbContext(o)
{
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<Tag> Tags => Set<Tag>();

    protected override void OnModelCreating(ModelBuilder b)
    {
        b.Entity<OrderItem>().HasKey(i => new { i.OrderId, i.ProductId });
        // Everything else is found by convention. The explicit equivalent would be:
        // b.Entity<Order>().HasOne(o => o.Customer).WithMany(c => c.Orders).HasForeignKey(o => o.CustomerId);
        // b.Entity<Order>().HasOne(o => o.Shipment).WithOne().HasForeignKey<Shipment>(s => s.OrderId);
        // b.Entity<Order>().HasMany(o => o.Tags).WithMany(t => t.Orders);
        // b.Entity<Order>().HasMany(o => o.Items).WithOne().HasForeignKey(i => i.OrderId);
    }
}
```

```console
$ dotnet run relationships.cs
CREATE TABLE "Customer" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_Customer" PRIMARY KEY AUTOINCREMENT,
    "Name" TEXT NOT NULL
);


CREATE TABLE "Product" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_Product" PRIMARY KEY AUTOINCREMENT,
    "Sku" TEXT NOT NULL,
    "Price" TEXT NOT NULL
);


CREATE TABLE "Tags" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_Tags" PRIMARY KEY AUTOINCREMENT,
    "Name" TEXT NOT NULL
);


CREATE TABLE "Orders" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_Orders" PRIMARY KEY AUTOINCREMENT,
    "CustomerId" INTEGER NOT NULL,
    CONSTRAINT "FK_Orders_Customer_CustomerId" FOREIGN KEY ("CustomerId") REFERENCES "Customer" ("Id") ON DELETE CASCADE
);


CREATE TABLE "OrderItem" (
    "OrderId" INTEGER NOT NULL,
    "ProductId" INTEGER NOT NULL,
    "Quantity" INTEGER NOT NULL,
    "UnitPrice" TEXT NOT NULL,
    CONSTRAINT "PK_OrderItem" PRIMARY KEY ("OrderId", "ProductId"),
    CONSTRAINT "FK_OrderItem_Orders_OrderId" FOREIGN KEY ("OrderId") REFERENCES "Orders" ("Id") ON DELETE CASCADE,
    CONSTRAINT "FK_OrderItem_Product_ProductId" FOREIGN KEY ("ProductId") REFERENCES "Product" ("Id") ON DELETE CASCADE
);


CREATE TABLE "OrderTag" (
    "OrdersId" INTEGER NOT NULL,
    "TagsId" INTEGER NOT NULL,
    CONSTRAINT "PK_OrderTag" PRIMARY KEY ("OrdersId", "TagsId"),
    CONSTRAINT "FK_OrderTag_Orders_OrdersId" FOREIGN KEY ("OrdersId") REFERENCES "Orders" ("Id") ON DELETE CASCADE,
    CONSTRAINT "FK_OrderTag_Tags_TagsId" FOREIGN KEY ("TagsId") REFERENCES "Tags" ("Id") ON DELETE CASCADE
);


CREATE TABLE "Shipment" (
    "Id" INTEGER NOT NULL CONSTRAINT "PK_Shipment" PRIMARY KEY AUTOINCREMENT,
    "OrderId" INTEGER NOT NULL,
    "Carrier" TEXT NOT NULL,
    CONSTRAINT "FK_Shipment_Orders_OrderId" FOREIGN KEY ("OrderId") REFERENCES "Orders" ("Id") ON DELETE CASCADE
);


CREATE INDEX "IX_OrderItem_ProductId" ON "OrderItem" ("ProductId");


CREATE INDEX "IX_Orders_CustomerId" ON "Orders" ("CustomerId");


CREATE INDEX "IX_OrderTag_TagsId" ON "OrderTag" ("TagsId");


CREATE UNIQUE INDEX "IX_Shipment_OrderId" ON "Shipment" ("OrderId");



rows written: 11
ann: 2xPEN, 1xINK; tags [gift,urgent]; shipped by DHL
{ Name = gift, Orders = 1 }, { Name = urgent, Orders = 1 }
```

Notes on the DDL:

- `OrderTag` is the join table EF Core created for the skip navigations, with a composite key `(OrdersId, TagsId)`. You never see it in C#. To control its name or columns, use `HasMany(o => o.Tags).WithMany(t => t.Orders).UsingEntity("order_tags", ...)`.
- `Shipment.OrderId` has a **unique** index: that is what makes it one-to-one.
- Every foreign key got an index (EF Core adds one by convention; PostgreSQL would not create it for you).
- `ON DELETE CASCADE` on all required relationships ([below](#delete-behaviors)).

### Required vs optional relationships

Whether a relationship is required is decided by the nullability of the foreign key property: `int CustomerId` is required, `int? CustomerId` is optional. Without an FK property, the nullability of the reference navigation decides (`Customer Customer` vs `Customer? Customer`). The usual trick for a required navigation that EF Core sets is `public Customer Customer { get; set; } = null!;`.

### Navigation choices

You do not need navigations on both sides. A **unidirectional** relationship (only `Order.Items`, no `OrderItem.Order`) is fine and often cleaner. In DDD-style models, navigations between aggregates are usually replaced by plain ID properties ([guide 12](12-architecture-and-design.md)): `Order.CustomerId` without `Order.Customer`.

### Delete behaviors

What happens to dependents when a principal is deleted, or when a dependent is removed from a collection, is configured with `OnDelete(DeleteBehavior.X)`:

| Behavior | Database FK | Tracked dependents in memory | Default for |
|---|---|---|---|
| `Cascade` | `ON DELETE CASCADE` | Deleted too | Required relationships |
| `ClientSetNull` | `NO ACTION` | FK set to `null` | Optional relationships |
| `SetNull` | `ON DELETE SET NULL` | FK set to `null` | |
| `Restrict` / `NoAction` | `RESTRICT` / `NO ACTION` | Error if dependents are tracked | |
| `ClientCascade` | `NO ACTION` | Deleted (only the loaded ones) | |

Removing an item from a required collection (`order.Items.Remove(item)`) makes it an **orphan**, and EF Core deletes it on `SaveChanges`. That is usually what you want for owned parts of an aggregate, and surprising if you expected an `UPDATE`.

```csharp
// file: delete-behaviors.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<ShopDb>().UseSqlite(connection).Options;
using (var db = new ShopDb(options))
{
    db.Database.EnsureCreated();
    var rep = new SalesRep { Name = "zoe" };
    db.Orders.Add(new Order { Rep = rep, Items = { new() { Sku = "PEN" }, new() { Sku = "INK" } } });
    db.Orders.Add(new Order { Rep = rep, Items = { new() { Sku = "PAD" } } });
    db.SaveChanges();
}

using (var db = new ShopDb(options))
{
    // 1. Orphan removal: removing from a required collection DELETEs the item
    var first = db.Orders.Include(o => o.Items).OrderBy(o => o.Id).First();
    first.Items.RemoveAt(0);
    db.SaveChanges();
    Console.WriteLine($"items left: {db.Set<OrderItem>().Count()}");

    // 2. Cascade: deleting an order deletes its items (in the database, even if not loaded)
    db.Orders.Remove(first);
    db.SaveChanges();
    Console.WriteLine($"orders: {db.Orders.Count()}, items: {db.Set<OrderItem>().Count()}");

    // 3. Optional relationship: deleting the rep nulls the FK of the loaded orders
    var rep = db.Reps.Include(r => r.Orders).Single();
    db.Reps.Remove(rep);
    db.SaveChanges();
    Console.WriteLine($"orders: {db.Orders.Count()}, without rep: {db.Orders.Count(o => o.RepId == null)}");
}

class SalesRep { public int Id { get; set; } public string Name { get; set; } = ""; public List<Order> Orders { get; } = []; }
class Order
{
    public int Id { get; set; }
    public int? RepId { get; set; }                      // nullable FK -> optional relationship
    public SalesRep? Rep { get; set; }
    public List<OrderItem> Items { get; init; } = [];
}
class OrderItem { public int Id { get; set; } public int OrderId { get; set; } public string Sku { get; set; } = ""; }

class ShopDb(DbContextOptions<ShopDb> o) : DbContext(o)
{
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<SalesRep> Reps => Set<SalesRep>();
}
```

```console
$ dotnet run delete-behaviors.cs
items left: 2
orders: 1, items: 1
orders: 1, without rep: 1
```

Deleting the rep worked only because its orders were *loaded*: EF Core set their `RepId` to `null` before deleting the rep (`ClientSetNull`). If they had not been loaded, the database's `NO ACTION` foreign key would have rejected the `DELETE`. Use `OnDelete(DeleteBehavior.SetNull)` if you want the database to do it.

---

## 10. Owned types, complex types and JSON columns

Not everything in a domain model is an entity. An address, a money amount or a set of preferences has no identity of its own: two equal addresses are interchangeable. EF Core offers two ways to map such **value objects** into the owner's table:

| | Complex types (`ComplexProperty`) | Owned entity types (`OwnsOne`/`OwnsMany`) |
|---|---|---|
| Available since | EF Core 8 (columns), EF Core 10 (JSON, optional, structs, collections in JSON) | EF Core 2 |
| Semantics | **Value** semantics: compared by content, can be shared/copied | **Entity** semantics with a hidden key |
| Assign the same instance to two properties | Works (values are copied) | Fails |
| Compare in LINQ (`c.Billing == c.Shipping`) | Compares the contents | Compares hidden identities |
| `ExecuteUpdate` on inner properties | Supported (EF 10+, also inside JSON) | Not supported |
| Storage | Columns in the owner table, or one JSON column | Columns, separate table, or JSON |
| Status | **Recommended** for new code | Still supported; use when you need a separate table |

EF Core 10's release notes advise users of owned types for JSON or table splitting to switch to complex types. EF Core 11 adds complex types on TPT/TPC hierarchies, keys and indexes on complex-type properties (`HasIndex(c => c.Address.PostalCode)`), and a shorter syntax to configure their properties (`Property(c => c.Address.City).HasMaxLength(100)`).

### Complex types: columns and JSON

```csharp
// file: complex-types.cs
#:package Npgsql.EntityFrameworkCore.PostgreSQL@11.0.0
#:package Testcontainers.PostgreSql@4.17.0
#:property PublishAot=false
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Logging.Abstractions;
using Testcontainers.PostgreSql;

await using var pg = new PostgreSqlBuilder("postgres:18-alpine").WithLogger(NullLogger.Instance).Build();
await pg.StartAsync();
var options = new DbContextOptionsBuilder<CustomersDb>().UseNpgsql(pg.GetConnectionString()).Options;

await using (var db = new CustomersDb(options))
{
    Console.WriteLine(db.Database.GenerateCreateScript());
    await db.Database.EnsureCreatedAsync();

    var home = new Address("Via Roma 1", "Milano", "20121");
    db.Customers.Add(new Customer
    {
        Name = "ann",
        Shipping = home,
        Billing = home,                                    // same instance twice: fine for complex types
        Preferences = new Preferences { Newsletter = true, Language = "it", Channels = ["email", "sms"] },
        SavedAddresses = [home, new Address("Main St 5", "Dublin", "D02")],
    });
    db.Customers.Add(new Customer
    {
        Name = "bob",
        Shipping = new Address("High St 2", "London", "N1"),
        Billing = null,                                    // optional complex type
        Preferences = new Preferences { Newsletter = false, Language = "en" },
    });
    await db.SaveChangesAsync();
}

await using (var db = new CustomersDb(options))
{
    // Query into columns and into JSON documents with ordinary LINQ
    var milan = db.Customers.Where(c => c.Shipping.City == "Milano").Select(c => c.Name);
    Console.WriteLine(milan.ToQueryString());
    Console.WriteLine(string.Join(",", await milan.ToListAsync()));

    var newsletter = db.Customers.Where(c => c.Preferences.Newsletter && c.Preferences.Language == "it").Select(c => c.Name);
    Console.WriteLine(newsletter.ToQueryString());
    Console.WriteLine(string.Join(",", await newsletter.ToListAsync()));

    // Value semantics: compare two complex properties by content
    var same = await db.Customers.Where(c => c.Billing == c.Shipping).Select(c => c.Name).ToListAsync();
    Console.WriteLine($"billing == shipping: {string.Join(",", same)}");

    // Bulk update of a property inside a JSON column (EF Core 10+)
    int n = await db.Customers.ExecuteUpdateAsync(s => s.SetProperty(c => c.Preferences.Language, "de"));
    Console.WriteLine($"updated {n}");

    var ann = await db.Customers.SingleAsync(c => c.Name == "ann");
    Console.WriteLine($"{ann.Preferences.Language} {string.Join("|", ann.Preferences.Channels)} saved={ann.SavedAddresses.Count}");
}

public record Address(string Street, string City, string PostalCode);   // records are natural value objects

public class Preferences
{
    public bool Newsletter { get; set; }
    public required string Language { get; set; }
    public List<string> Channels { get; set; } = [];
}

public class Customer
{
    public int Id { get; set; }
    public required string Name { get; set; }
    public required Address Shipping { get; set; }
    public Address? Billing { get; set; }
    public required Preferences Preferences { get; set; }
    public List<Address> SavedAddresses { get; set; } = [];
}

public class CustomersDb(DbContextOptions<CustomersDb> o) : DbContext(o)
{
    public DbSet<Customer> Customers => Set<Customer>();

    protected override void OnModelCreating(ModelBuilder b)
    {
        b.Entity<Customer>(e =>
        {
            e.ComplexProperty(c => c.Shipping);                         // -> Shipping_Street, Shipping_City ...
            e.ComplexProperty(c => c.Billing);                          // optional: all columns nullable
            e.ComplexProperty(c => c.Preferences, p => p.ToJson());     // -> one jsonb column
            e.ComplexCollection(c => c.SavedAddresses, a => a.ToJson()); // collection -> jsonb array
        });
    }
}
```

```console
$ dotnet run complex-types.cs
CREATE TABLE "Customers" (
    "Id" integer GENERATED BY DEFAULT AS IDENTITY,
    "Name" text NOT NULL,
    "Billing_City" text,
    "Billing_PostalCode" text,
    "Billing_Street" text,
    "Shipping_City" text NOT NULL,
    "Shipping_PostalCode" text NOT NULL,
    "Shipping_Street" text NOT NULL,
    "Preferences" jsonb NOT NULL,
    "SavedAddresses" jsonb NOT NULL,
    CONSTRAINT "PK_Customers" PRIMARY KEY ("Id")
);



SELECT c."Name"
FROM "Customers" AS c
WHERE c."Shipping_City" = 'Milano'
ann
SELECT c."Name"
FROM "Customers" AS c
WHERE (CAST(c."Preferences" ->> 'Newsletter' AS boolean)) AND (c."Preferences" ->> 'Language') = 'it'
ann
billing == shipping: ann
updated 2
de email|sms saved=2
```

Things to notice:

- `Shipping` and `Billing` were flattened into columns of the `Customers` table (table splitting). `Billing` is optional, so its columns are nullable.
- `Preferences` and `SavedAddresses` became `jsonb` columns. Collections of complex types are only possible as JSON.
- Queries into JSON use PostgreSQL's JSON operators; you still write plain LINQ.
- `ExecuteUpdateAsync` changed a property *inside* the JSON document with one `UPDATE`.

On SQL Server, JSON goes into `nvarchar(max)`, or into the native `json` type when you target SQL Server 2025 / Azure SQL (`UseAzureSql()` or `UseCompatibilityLevel(170)`). On SQLite, JSON is stored as text and queried with `json_extract`.

### Owned types (the older way)

You will meet owned types in existing code. The Fluent API looks similar:

```csharp
modelBuilder.Entity<Customer>(e =>
{
    e.OwnsOne(c => c.Shipping);                                // columns Shipping_Street, ...
    e.OwnsOne(c => c.Preferences, p => p.ToJson());            // JSON column
    e.OwnsMany(c => c.SavedAddresses, a => a.ToTable("customer_addresses"));   // separate table with its own key
});
```

`OwnsMany` to a separate table has no complex-type equivalent; for everything else prefer complex types in new code.

### Primitive collections

A property of type `List<string>`, `string[]`, `int[]` (any collection of a primitive type) is mapped without extra configuration since EF Core 8. PostgreSQL stores it as a native array (`text[]`), other databases as a JSON array. You can query it with LINQ (`o.Tags.Contains("gift")`, `o.Tags.Count > 2`). The `Channels` list inside `Preferences` above is a primitive collection too, stored inside the JSON document.

---

## 11. Value converters, enums, shadow properties and backing fields

### Value converters

A **value converter** transforms a property value on the way to and from the database. Typical uses: enums as strings, strongly typed IDs, units, encryption, types the provider does not know.

```csharp
// file: converters.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Storage.ValueConversion;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<OrdersDb>().UseSqlite(connection).Options;

using (var db = new OrdersDb(options))
{
    Console.WriteLine(db.Database.GenerateCreateScript());
    db.Database.EnsureCreated();
    db.Orders.Add(new Order { Id = new OrderId(Guid.Parse("0193a5f0-0000-7000-8000-000000000001")), Status = OrderStatus.Paid, Total = new Money(42.5m, "EUR") });
    db.Orders.Add(new Order { Id = new OrderId(Guid.Parse("0193a5f0-0000-7000-8000-000000000002")), Status = OrderStatus.New, Total = new Money(10m, "USD") });
    db.SaveChanges();
}

using (var db = new OrdersDb(options))
{
    var paid = db.Orders.Where(o => o.Status == OrderStatus.Paid);
    Console.WriteLine(paid.ToQueryString());
    var o = paid.Single();
    Console.WriteLine($"{o.Id.Value} {o.Status} {o.Total}");

    var id = new OrderId(Guid.Parse("0193a5f0-0000-7000-8000-000000000002"));
    Console.WriteLine(db.Orders.Single(x => x.Id == id).Total);   // strongly typed ID in a query

    // Raw values in the table
    using var cmd = connection.CreateCommand();
    cmd.CommandText = "SELECT \"Id\", \"Status\", \"Total\" FROM \"Orders\" ORDER BY \"Id\"";
    using var r = cmd.ExecuteReader();
    while (r.Read()) Console.WriteLine($"raw: {r.GetString(0)} | {r.GetString(1)} | {r.GetString(2)}");
}

public enum OrderStatus { New, Paid, Shipped, Cancelled }
public readonly record struct OrderId(Guid Value);
public record Money(decimal Amount, string Currency)
{
    public override string ToString() => $"{Amount:F2} {Currency}";
    public static Money Parse(string s) { var p = s.Split(' '); return new(decimal.Parse(p[0], System.Globalization.CultureInfo.InvariantCulture), p[1]); }
    public string Format() => $"{Amount.ToString(System.Globalization.CultureInfo.InvariantCulture)} {Currency}";
}

public class Order
{
    public OrderId Id { get; set; }
    public OrderStatus Status { get; set; }
    public required Money Total { get; set; }
}

public class OrderIdConverter() : ValueConverter<OrderId, Guid>(id => id.Value, g => new OrderId(g));

public class OrdersDb(DbContextOptions<OrdersDb> o) : DbContext(o)
{
    public DbSet<Order> Orders => Set<Order>();

    protected override void ConfigureConventions(ModelConfigurationBuilder c)
    {
        c.Properties<OrderId>().HaveConversion<OrderIdConverter>();        // every OrderId in the model
        c.Properties<OrderStatus>().HaveConversion<string>().HaveMaxLength(16);   // every OrderStatus as text
    }

    protected override void OnModelCreating(ModelBuilder b)
    {
        b.Entity<Order>().Property(o => o.Total)
            .HasConversion(m => m.Format(), s => Money.Parse(s));         // inline converter for one property
    }
}
```

```console
$ dotnet run converters.cs
CREATE TABLE "Orders" (
    "Id" TEXT NOT NULL CONSTRAINT "PK_Orders" PRIMARY KEY,
    "Status" TEXT NOT NULL,
    "Total" TEXT NOT NULL
);



SELECT "o"."Id", "o"."Status", "o"."Total"
FROM "Orders" AS "o"
WHERE "o"."Status" = 'Paid'
0193a5f0-0000-7000-8000-000000000001 Paid 42.50 EUR
10.00 USD
raw: 0193A5F0-0000-7000-8000-000000000001 | Paid | 42.5 EUR
raw: 0193A5F0-0000-7000-8000-000000000002 | New | 10 USD
```

Points to remember:

- **Enums** are stored as integers by default. `HasConversion<string>()` stores the name, which is readable and survives reordering the enum, at the cost of a few bytes. Renaming an enum member then needs a data migration. On PostgreSQL you can also map to a native `enum` type with Npgsql's `MapEnum<OrderStatus>()`.
- A converted property can be used in `Where` only for **equality and comparisons of the whole value**: EF Core cannot translate `o.Total.Amount > 10` because the database sees one text column. If you need to query parts of a value object, map it as a complex type instead ([section 10](#10-owned-types-complex-types-and-json-columns)).
- The raw values show that SQLite stores a `Guid` as upper-case text. Other providers use native types (`uuid` on PostgreSQL, `uniqueidentifier` on SQL Server).
- Converted keys cannot use database-generated values unless you configure a value generator; client-generated GUIDs avoid the problem.
- For a **mutable** type (for example a `List<T>` serialized to a string), EF Core must know how to detect changes inside it: supply a `ValueComparer`. Immutable types like the records above need nothing.

Built-in converters you can name with `HasConversion<T>()` include `string` for enums, `bool` to `int`/`string`, `DateTimeOffset` to `long` (binary), `Guid` to `byte[]`/`string`, and `Uri`/`IPAddress`/`PhysicalAddress` to `string`.

### Shadow properties

A **shadow property** exists in the EF Core model and in the table, but not in your class. Use them for technical columns that the domain does not care about (audit timestamps, tenant IDs, foreign keys you do not want to expose). You read and write them through the change tracker, and query them with `EF.Property<T>`:

```csharp
// file: shadow.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<NotesDb>().UseSqlite(connection).Options;

using var db = new NotesDb(options);
db.Database.EnsureCreated();

var note = new Note { Text = "call ann" };
db.Notes.Add(note);
db.Entry(note).Property("UpdatedBy").CurrentValue = "system";       // write a shadow property
db.SaveChanges();

Console.WriteLine($"UpdatedBy = {db.Entry(note).Property<string>("UpdatedBy").CurrentValue}");
var bySystem = db.Notes.Where(n => EF.Property<string>(n, "UpdatedBy") == "system").Select(n => n.Text);
Console.WriteLine(bySystem.ToQueryString());
Console.WriteLine(string.Join(",", bySystem));

class Note { public int Id { get; set; } public string Text { get; set; } = ""; }

class NotesDb(DbContextOptions<NotesDb> o) : DbContext(o)
{
    public DbSet<Note> Notes => Set<Note>();
    protected override void OnModelCreating(ModelBuilder b)
        => b.Entity<Note>().Property<string>("UpdatedBy").HasMaxLength(50);
}
```

```console
$ dotnet run shadow.cs
UpdatedBy = system
SELECT "n"."Text"
FROM "Notes" AS "n"
WHERE "n"."UpdatedBy" = 'system'
call ann
```

EF Core also creates shadow properties on its own: if a relationship has a navigation but no FK property, the FK (for example `CustomerId`) becomes a shadow property.

### Backing fields and encapsulated entities

EF Core does not need public setters. It can write to private fields and private setters, and it can call constructors. This lets you keep invariants inside the entity, the way DDD aggregates do ([guide 12](12-architecture-and-design.md)):

```csharp
// file: encapsulated.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<OrdersDb>().UseSqlite(connection).Options;

using (var db = new OrdersDb(options))
{
    db.Database.EnsureCreated();
    var order = Order.Create(customerId: 7);
    order.AddItem("PEN", 2, 1.5m);
    order.AddItem("PEN", 1, 1.5m);           // merges into the existing line
    order.AddItem("INK", 1, 7m);
    db.Orders.Add(order);
    db.SaveChanges();
}

using (var db = new OrdersDb(options))
{
    var order = db.Orders.Include(o => o.Items).Single();
    Console.WriteLine($"{order.Status}: {string.Join(", ", order.Items.Select(i => $"{i.Quantity}x{i.Sku}"))} = {order.Total}");
    order.Pay();
    try { order.AddItem("PAD", 1, 2m); }
    catch (InvalidOperationException ex) { Console.WriteLine(ex.Message); }
    db.SaveChanges();
    Console.WriteLine(db.Orders.Select(o => o.Status).Single());
}

public enum OrderStatus { New, Paid, Shipped, Cancelled }

public class Order
{
    private readonly List<OrderItem> _items = [];               // EF Core finds the field by convention

    private Order(int customerId) => CustomerId = customerId;  // EF Core binds constructor parameters by name

    public int Id { get; private set; }
    public int CustomerId { get; private set; }
    public OrderStatus Status { get; private set; }
    public IReadOnlyList<OrderItem> Items => _items;           // callers cannot Add/Remove
    public decimal Total => _items.Sum(i => i.Quantity * i.UnitPrice);

    public static Order Create(int customerId) => new(customerId);

    public void AddItem(string sku, int quantity, decimal unitPrice)
    {
        if (Status != OrderStatus.New) throw new InvalidOperationException($"Cannot add items to a {Status} order");
        var existing = _items.FirstOrDefault(i => i.Sku == sku);
        if (existing is null) _items.Add(new OrderItem(sku, quantity, unitPrice));
        else existing.Increase(quantity);
    }

    public void Pay() => Status = Status == OrderStatus.New ? OrderStatus.Paid : throw new InvalidOperationException("Not payable");
}

public class OrderItem(string sku, int quantity, decimal unitPrice)
{
    public int Id { get; private set; }
    public string Sku { get; private set; } = sku;
    public int Quantity { get; private set; } = quantity;
    public decimal UnitPrice { get; private set; } = unitPrice;
    internal void Increase(int by) => Quantity += by;
}

public class OrdersDb(DbContextOptions<OrdersDb> o) : DbContext(o)
{
    public DbSet<Order> Orders => Set<Order>();
}
```

```console
$ dotnet run encapsulated.cs
New: 3xPEN, 1xINK = 11.5
Cannot add items to a Paid order
Paid
```

How EF Core coped:

- `Items` is a read-only property backed by `_items`. EF Core matched the field by naming convention (`_items`, `_Items`, `m_items` for `Items`) and used it to load and track the collection. Configure it explicitly with `Navigation(o => o.Items).HasField("_items")` if the name differs.
- Private setters are fine; EF Core sets them through the backing field.
- The private constructor `Order(int customerId)` is used to materialize rows: EF Core binds constructor parameters to properties with the same name (case-insensitive). Properties not covered by the constructor are set afterwards.
- `OrderItem` has a primary constructor with parameters that match its properties, which works the same way.

---

## 12. Inheritance: TPH, TPT and TPC

When entity types form a class hierarchy, EF Core can map it in three ways:

| Strategy | Tables | Pros | Cons |
|---|---|---|---|
| **TPH** (table per hierarchy), default | One table for all types, plus a **discriminator** column | Fastest queries (no joins), simplest | Subtype columns must be nullable; wide sparse table |
| **TPT** (table per type) | One table per type; subtypes join to the base table | Normalized; subtype columns can be `NOT NULL` | Joins on every query: slow for deep or wide hierarchies |
| **TPC** (table per concrete type) | One table per concrete type, each with all columns | No joins for queries of one concrete type; constraints per table | Polymorphic queries need `UNION ALL`; keys must be unique across tables (needs a shared sequence or GUIDs) |

```csharp
// file: inheritance.cs
#:package Npgsql.EntityFrameworkCore.PostgreSQL@11.0.0
#:property PublishAot=false
using Microsoft.EntityFrameworkCore;

foreach (PaymentsDb db in new PaymentsDb[] { new TphDb(), new TptDb(), new TpcDb() })
{
    using (db)
    {
        Console.WriteLine($"===== {db.GetType().Name}");
        Console.WriteLine(db.Database.GenerateCreateScript().Trim());
        Console.WriteLine("-- query: all payments over 100");
        Console.WriteLine(db.Payments.Where(p => p.Amount > 100).ToQueryString());
    }
}

public abstract class Payment
{
    public Guid Id { get; set; }
    public decimal Amount { get; set; }
}
public class CardPayment : Payment { public string Last4 { get; set; } = ""; }
public class BankTransfer : Payment { public string Iban { get; set; } = ""; }

public abstract class PaymentsDb : DbContext
{
    public DbSet<Payment> Payments => Set<Payment>();
    protected override void OnConfiguring(DbContextOptionsBuilder o) => o.UseNpgsql("Host=unused");
    protected override void OnModelCreating(ModelBuilder b)
    {
        b.Entity<CardPayment>();         // subtypes must be in the model
        b.Entity<BankTransfer>();
        Configure(b.Entity<Payment>());
    }
    protected abstract void Configure(Microsoft.EntityFrameworkCore.Metadata.Builders.EntityTypeBuilder<Payment> payment);
}

public class TphDb : PaymentsDb
{
    protected override void Configure(Microsoft.EntityFrameworkCore.Metadata.Builders.EntityTypeBuilder<Payment> p)
        => p.HasDiscriminator<string>("Kind").HasValue<CardPayment>("card").HasValue<BankTransfer>("bank");
}
public class TptDb : PaymentsDb
{
    protected override void Configure(Microsoft.EntityFrameworkCore.Metadata.Builders.EntityTypeBuilder<Payment> p)
        => p.UseTptMappingStrategy();
}
public class TpcDb : PaymentsDb
{
    protected override void Configure(Microsoft.EntityFrameworkCore.Metadata.Builders.EntityTypeBuilder<Payment> p)
        => p.UseTpcMappingStrategy();
}
```

```console
$ dotnet run inheritance.cs
===== TphDb
CREATE TABLE "Payments" (
    "Id" uuid NOT NULL,
    "Amount" numeric NOT NULL,
    "Kind" character varying(8) NOT NULL,
    "Iban" text,
    "Last4" text,
    CONSTRAINT "PK_Payments" PRIMARY KEY ("Id")
);
-- query: all payments over 100
SELECT p."Id", p."Amount", p."Kind", p."Iban", p."Last4"
FROM "Payments" AS p
WHERE p."Amount" > 100.0
===== TptDb
CREATE TABLE "Payments" (
    "Id" uuid NOT NULL,
    "Amount" numeric NOT NULL,
    CONSTRAINT "PK_Payments" PRIMARY KEY ("Id")
);


CREATE TABLE "BankTransfer" (
    "Id" uuid NOT NULL,
    "Iban" text NOT NULL,
    CONSTRAINT "PK_BankTransfer" PRIMARY KEY ("Id"),
    CONSTRAINT "FK_BankTransfer_Payments_Id" FOREIGN KEY ("Id") REFERENCES "Payments" ("Id") ON DELETE CASCADE
);


CREATE TABLE "CardPayment" (
    "Id" uuid NOT NULL,
    "Last4" text NOT NULL,
    CONSTRAINT "PK_CardPayment" PRIMARY KEY ("Id"),
    CONSTRAINT "FK_CardPayment_Payments_Id" FOREIGN KEY ("Id") REFERENCES "Payments" ("Id") ON DELETE CASCADE
);
-- query: all payments over 100
SELECT p."Id", p."Amount", b."Iban", c."Last4", CASE
    WHEN c."Id" IS NOT NULL THEN 'CardPayment'
    WHEN b."Id" IS NOT NULL THEN 'BankTransfer'
END AS "Discriminator"
FROM "Payments" AS p
LEFT JOIN "BankTransfer" AS b ON p."Id" = b."Id"
LEFT JOIN "CardPayment" AS c ON p."Id" = c."Id"
WHERE p."Amount" > 100.0
===== TpcDb
CREATE TABLE "BankTransfer" (
    "Id" uuid NOT NULL,
    "Amount" numeric NOT NULL,
    "Iban" text NOT NULL,
    CONSTRAINT "PK_BankTransfer" PRIMARY KEY ("Id")
);


CREATE TABLE "CardPayment" (
    "Id" uuid NOT NULL,
    "Amount" numeric NOT NULL,
    "Last4" text NOT NULL,
    CONSTRAINT "PK_CardPayment" PRIMARY KEY ("Id")
);
-- query: all payments over 100
SELECT u."Id", u."Amount", u."Iban", u."Last4", u."Discriminator"
FROM (
    SELECT b."Id", b."Amount", b."Iban", NULL AS "Last4", 'BankTransfer' AS "Discriminator"
    FROM "BankTransfer" AS b
    UNION ALL
    SELECT c."Id", c."Amount", NULL AS "Iban", c."Last4", 'CardPayment' AS "Discriminator"
    FROM "CardPayment" AS c
) AS u
WHERE u."Amount" > 100.0
```

Compare the three queries: TPH filters one table, TPT `LEFT JOIN`s every subtype table and computes the discriminator with `CASE`, TPC `UNION ALL`s the concrete tables. Querying a single subtype (`db.Payments.OfType<CardPayment>()` or `db.Set<CardPayment>()`) is where TPC shines: it reads only that table.

Guidance from the EF Core team: use **TPH** unless you have a reason not to; use **TPC** when you mostly query concrete types and want per-type constraints; avoid **TPT** for anything performance-sensitive. EF Core 11 added support for complex types and JSON columns in TPT and TPC hierarchies, which earlier versions rejected.

---

## 13. Migrations

`EnsureCreated()` builds a schema from scratch, but it cannot *change* an existing database. **Migrations** can. Each migration is a C# class with an `Up` method (apply the change) and a `Down` method (revert it), generated by comparing the current model with a **model snapshot** of the previous state. EF Core records applied migrations in a table called `__EFMigrationsHistory`.

The Java equivalent is Flyway or Liquibase, with one big difference: you do not write the migration scripts by hand; EF Core generates them from the model diff, and you review and adjust them.

### Project setup and the `dotnet ef` tool

Migrations need a normal project (the `dotnet ef` tool does not work with file-based apps), the `Microsoft.EntityFrameworkCore.Design` package, and the `dotnet-ef` tool. Install the tool **locally** in a tool manifest, so every developer and the CI server use the same version ([guide 04](04-tooling-build-and-deploy.md) explains tool manifests):

```xml
<!-- file: migrations-demo/Orders.Data.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <RootNamespace>Orders.Data</RootNamespace>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="11.0.0" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="11.0.0">
      <PrivateAssets>all</PrivateAssets>   <!-- design-time only: not shipped with the app -->
    </PackageReference>
  </ItemGroup>
</Project>
```

```csharp
// file: migrations-demo/OrdersDb.cs
using Microsoft.EntityFrameworkCore;

namespace Orders.Data;

public enum OrderStatus { New, Paid, Shipped, Cancelled }

public class Order
{
    public Guid Id { get; set; }
    public Guid CustomerId { get; set; }
    public OrderStatus Status { get; set; }
    public DateTimeOffset CreatedAt { get; set; }
    public List<OrderItem> Items { get; } = [];
}

public class OrderItem
{
    public int Id { get; set; }
    public Guid OrderId { get; set; }
    public string Sku { get; set; } = "";
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}

public class OrdersDb(DbContextOptions<OrdersDb> options) : DbContext(options)
{
    public DbSet<Order> Orders => Set<Order>();

    protected override void OnModelCreating(ModelBuilder b)
    {
        b.Entity<Order>().Property(o => o.Status).HasConversion<string>().HasMaxLength(16);
        b.Entity<OrderItem>().Property(i => i.Sku).HasMaxLength(32);
        b.Entity<OrderItem>().Property(i => i.UnitPrice).HasPrecision(10, 2);
    }
}
```

The tool needs to create a context at design time. If the project uses the Generic Host, `dotnet ef` finds the context through `CreateHostBuilder`/`WebApplication` in `Program.cs`. A simpler and more explicit way is an `IDesignTimeDbContextFactory<T>`:

```csharp
// file: migrations-demo/DesignTimeFactory.cs
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Design;

namespace Orders.Data;

// Used only by dotnet ef. Most commands (add, script, bundle) never connect to the database.
public class DesignTimeFactory : IDesignTimeDbContextFactory<OrdersDb>
{
    public OrdersDb CreateDbContext(string[] args)
    {
        var cs = Environment.GetEnvironmentVariable("ORDERS_DB")
                 ?? "Host=localhost;Database=orders;Username=postgres;Password=postgres";
        return new OrdersDb(new DbContextOptionsBuilder<OrdersDb>().UseNpgsql(cs).Options);
    }
}
```

```csharp
// file: migrations-demo/Program.cs
using Microsoft.EntityFrameworkCore;
using Orders.Data;

var cs = Environment.GetEnvironmentVariable("ORDERS_DB") ?? throw new InvalidOperationException("ORDERS_DB not set");
await using var db = new OrdersDb(new DbContextOptionsBuilder<OrdersDb>().UseNpgsql(cs).Options);

if (args is ["migrate"])
{
    // Apply pending migrations at startup (see the trade-offs below)
    var pending = (await db.Database.GetPendingMigrationsAsync()).ToList();
    Console.WriteLine($"pending: {pending.Count}");
    await db.Database.MigrateAsync();
}

var applied = await db.Database.GetAppliedMigrationsAsync();
Console.WriteLine($"applied: {string.Join(", ", applied.Select(m => m[15..]))}");   // strip the timestamp prefix
```

Create the tool manifest, install `dotnet-ef`, and add the first migration:

```console
$ cd migrations-demo
$ dotnet new tool-manifest
The template "Dotnet local tool manifest file" was created successfully.
$ dotnet tool install dotnet-ef --version 11.0.0
You can invoke the tool from this directory using the following commands: 'dotnet tool run dotnet-ef' or 'dotnet dotnet-ef'.
Tool 'dotnet-ef' (version '11.0.0') was successfully installed. Entry is added to the manifest file <any>/migrations-demo/dotnet-tools.json.
$ dotnet restore --verbosity quiet
$ dotnet ef migrations add InitialCreate
Build started...
Build succeeded.
Done. To undo this action, use 'ef migrations remove'
$ ls Migrations | sed 's/^[0-9]*_/<timestamp>_/'
<timestamp>_InitialCreate.Designer.cs
<timestamp>_InitialCreate.cs
OrdersDbModelSnapshot.cs
```

`dotnet ef` builds the project before it runs, but it does **not restore** it: on a freshly cloned project it fails with *"Assets file ... project.assets.json not found ... Restore the project ... and try again"*. Run `dotnet restore` (or `dotnet build`) once first, as above.

Three files were generated (the timestamp prefix, `yyyyMMddHHmmss`, keeps migrations in order):

- `<timestamp>_InitialCreate.cs`: the migration you read and edit.
- `<timestamp>_InitialCreate.Designer.cs`: metadata (the model at that point). Do not edit.
- `OrdersDbModelSnapshot.cs`: the current model, used to compute the *next* diff. Since EF Core 11 it also records the latest migration ID, so two developers adding migrations on different branches get a merge conflict in this file, which warns them to re-create one of the migrations.

```console
$ cd migrations-demo
$ cat Migrations/*_InitialCreate.cs
using System;
using Microsoft.EntityFrameworkCore.Migrations;
using Npgsql.EntityFrameworkCore.PostgreSQL.Metadata;

#nullable disable

namespace Orders.Data.Migrations;

/// <inheritdoc />
public partial class _<any>_InitialCreate : Migration
{
    /// <inheritdoc />
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.CreateTable(
            name: "Orders",
            columns: table => new
            {
                Id = table.Column<Guid>(type: "uuid", nullable: false),
                CustomerId = table.Column<Guid>(type: "uuid", nullable: false),
                Status = table.Column<string>(type: "character varying(16)", maxLength: 16, nullable: false),
                CreatedAt = table.Column<DateTimeOffset>(type: "timestamp with time zone", nullable: false)
            },
            constraints: table =>
            {
                table.PrimaryKey("PK_Orders", x => x.Id);
            });

        migrationBuilder.CreateTable(
            name: "OrderItem",
            columns: table => new
            {
                Id = table.Column<int>(type: "integer", nullable: false)
                    .Annotation("Npgsql:ValueGenerationStrategy", NpgsqlValueGenerationStrategy.IdentityByDefaultColumn),
                OrderId = table.Column<Guid>(type: "uuid", nullable: false),
                Sku = table.Column<string>(type: "character varying(32)", maxLength: 32, nullable: false),
                Quantity = table.Column<int>(type: "integer", nullable: false),
                UnitPrice = table.Column<decimal>(type: "numeric(10,2)", precision: 10, scale: 2, nullable: false)
            },
            constraints: table =>
            {
                table.PrimaryKey("PK_OrderItem", x => x.Id);
                table.ForeignKey(
                    name: "FK_OrderItem_Orders_OrderId",
                    column: x => x.OrderId,
                    principalTable: "Orders",
                    principalColumn: "Id",
                    onDelete: ReferentialAction.Cascade);
            });

        migrationBuilder.CreateIndex(
            name: "IX_OrderItem_OrderId",
            table: "OrderItem",
            column: "OrderId");
    }

    /// <inheritdoc />
    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DropTable(
            name: "OrderItem");

        migrationBuilder.DropTable(
            name: "Orders");
    }
}
```

In this version the generated class name also carries the timestamp (`_<timestamp>_InitialCreate`), so the masked part of the output above changes on every run.

### Generating SQL scripts

For production, the safest approach is a **SQL script** that a person or a pipeline reviews and runs. `--idempotent` produces a script that checks `__EFMigrationsHistory` and only applies the migrations that are missing, so it can run against any version of the database:

```console
$ cd migrations-demo
$ dotnet ef migrations script --idempotent --output initial.sql
Build started...
Build succeeded.
$ cat initial.sql
<any>DO $EFHistory$
BEGIN
    IF pg_catalog.to_regclass('"__EFMigrationsHistory"') IS NULL THEN
        BEGIN
            CREATE TABLE IF NOT EXISTS "__EFMigrationsHistory" (
    "MigrationId" character varying(150) NOT NULL,
    "ProductVersion" character varying(32) NOT NULL,
    CONSTRAINT "PK___EFMigrationsHistory" PRIMARY KEY ("MigrationId")
);
        EXCEPTION WHEN duplicate_schema OR duplicate_table OR duplicate_object OR unique_violation THEN
            NULL;
        END;
        PERFORM 1 FROM pg_catalog.pg_class LIMIT 1;
    END IF;
END $EFHistory$;

START TRANSACTION;

DO $EF$
BEGIN
    IF NOT EXISTS(SELECT 1 FROM "__EFMigrationsHistory" WHERE "MigrationId" = '<any>_InitialCreate') THEN
    CREATE TABLE "Orders" (
        "Id" uuid NOT NULL,
        "CustomerId" uuid NOT NULL,
        "Status" character varying(16) NOT NULL,
        "CreatedAt" timestamp with time zone NOT NULL,
        CONSTRAINT "PK_Orders" PRIMARY KEY ("Id")
    );
    END IF;
END $EF$;

DO $EF$
BEGIN
    IF NOT EXISTS(SELECT 1 FROM "__EFMigrationsHistory" WHERE "MigrationId" = '<any>_InitialCreate') THEN
    CREATE TABLE "OrderItem" (
        "Id" integer GENERATED BY DEFAULT AS IDENTITY,
        "OrderId" uuid NOT NULL,
        "Sku" character varying(32) NOT NULL,
        "Quantity" integer NOT NULL,
        "UnitPrice" numeric(10,2) NOT NULL,
        CONSTRAINT "PK_OrderItem" PRIMARY KEY ("Id"),
        CONSTRAINT "FK_OrderItem_Orders_OrderId" FOREIGN KEY ("OrderId") REFERENCES "Orders" ("Id") ON DELETE CASCADE
    );
    END IF;
END $EF$;

DO $EF$
BEGIN
    IF NOT EXISTS(SELECT 1 FROM "__EFMigrationsHistory" WHERE "MigrationId" = '<any>_InitialCreate') THEN
    CREATE INDEX "IX_OrderItem_OrderId" ON "OrderItem" ("OrderId");
    END IF;
END $EF$;

DO $EF$
BEGIN
    IF NOT EXISTS(SELECT 1 FROM "__EFMigrationsHistory" WHERE "MigrationId" = '<any>_InitialCreate') THEN
    INSERT INTO "__EFMigrationsHistory" ("MigrationId", "ProductVersion")
    VALUES ('<any>_InitialCreate', '11.0.0');
    END IF;
END $EF$;
COMMIT;
```

### Evolving the model

Now change the model: add a `ShippedAt` column and an index on `CustomerId`, then add a second migration and script only the difference between the two:

```csharp
// file: migrations-demo/OrdersDb.cs
using Microsoft.EntityFrameworkCore;

namespace Orders.Data;

public enum OrderStatus { New, Paid, Shipped, Cancelled }

public class Order
{
    public Guid Id { get; set; }
    public Guid CustomerId { get; set; }
    public OrderStatus Status { get; set; }
    public DateTimeOffset CreatedAt { get; set; }
    public DateTimeOffset? ShippedAt { get; set; }                     // NEW
    public List<OrderItem> Items { get; } = [];
}

public class OrderItem
{
    public int Id { get; set; }
    public Guid OrderId { get; set; }
    public string Sku { get; set; } = "";
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
}

public class OrdersDb(DbContextOptions<OrdersDb> options) : DbContext(options)
{
    public DbSet<Order> Orders => Set<Order>();

    protected override void OnModelCreating(ModelBuilder b)
    {
        b.Entity<Order>().Property(o => o.Status).HasConversion<string>().HasMaxLength(16);
        b.Entity<Order>().HasIndex(o => o.CustomerId);                    // NEW
        b.Entity<OrderItem>().Property(i => i.Sku).HasMaxLength(32);
        b.Entity<OrderItem>().Property(i => i.UnitPrice).HasPrecision(10, 2);
    }
}
```

```console
$ cd migrations-demo
$ dotnet ef migrations add AddShippedAt
Build started...
Build succeeded.
Done. To undo this action, use 'ef migrations remove'
$ dotnet ef migrations script InitialCreate AddShippedAt
Build started...
Build succeeded.
START TRANSACTION;
ALTER TABLE "Orders" ADD "ShippedAt" timestamp with time zone;

CREATE INDEX "IX_Orders_CustomerId" ON "Orders" ("CustomerId");

INSERT INTO "__EFMigrationsHistory" ("MigrationId", "ProductVersion")
VALUES ('<any>_AddShippedAt', '11.0.0');

COMMIT;
```

Since EF Core 11, `dotnet ef` writes its status messages ("Build started...") to standard error and only the SQL to standard output, so `dotnet ef migrations script > file.sql` gives a clean file.

### Editing a migration

Generated migrations are a starting point. Edit them when the diff is not what you mean, typically:

- **Renames.** EF Core cannot tell a rename from "drop column + add column", and the latter loses data. Check every migration for `DropColumn` and replace it with `RenameColumn` when appropriate.
- **Data migrations.** Use `migrationBuilder.Sql("UPDATE ...")` to transform data between schema steps, for example to fill a new `NOT NULL` column before adding the constraint.
- **Things EF Core does not model**: views, functions, triggers, extensions (`CREATE EXTENSION`), grants. Put them in `migrationBuilder.Sql(...)`.

```csharp
public partial class SplitCustomerName : Migration
{
    protected override void Up(MigrationBuilder mb)
    {
        mb.AddColumn<string>(name: "LastName", table: "Customers", nullable: true);
        mb.Sql("""UPDATE "Customers" SET "LastName" = split_part("Name", ' ', 2)""");
        mb.AlterColumn<string>(name: "LastName", table: "Customers", nullable: false);
    }

    protected override void Down(MigrationBuilder mb) => mb.DropColumn(name: "LastName", table: "Customers");
}
```

### Applying migrations: four options

| Option | How | Pros | Cons |
|---|---|---|---|
| **SQL script** | `dotnet ef migrations script --idempotent`, run by a DBA or the pipeline (`psql -f`) | Reviewable, auditable, works with restricted permissions | One more deployment step |
| **Migration bundle** | `dotnet ef migrations bundle` builds a self-contained executable; run it in the pipeline | No SDK or source needed at deploy time; applies migrations in a transaction per migration; returns an exit code | Build per target runtime; still a separate step |
| **`dotnet ef database update`** | From a developer machine or CI | Simplest | Needs the SDK and source code; not for production |
| **At application startup** | `await db.Database.MigrateAsync()` in `Program.cs` | Zero extra steps, great for development, tests and demos | Several instances may migrate concurrently; the app needs DDL permissions; a failed migration takes the app down; long migrations delay startup and fail health checks |

EF Core 9 added a migration lock so that concurrent `Migrate()` calls from several instances wait for each other (on providers that support it), which removes the worst risk of migrating at startup. Even so, the recommendation from the EF Core docs is: **scripts or bundles for production**, `Migrate()` at startup for development and tests. A common middle ground is a separate "migrator" job or Kubernetes init container that runs the bundle before the new version of the app starts ([guide 09](09-distributed-systems-and-aspire.md)).

### Bundles and startup migration, against a real database

The next session starts a PostgreSQL container on a random port, builds a migration bundle, uses it to apply only the first migration, then lets the application apply the rest at startup. Finally it removes the container:

```console
$ cd migrations-demo
$ docker run -d --rm -P -e POSTGRES_PASSWORD=postgres --name ef-guide-08-pg postgres:18-alpine > /dev/null 2>&1
$ until docker exec ef-guide-08-pg pg_isready -h 127.0.0.1 -U postgres -q; do sleep 1; done; echo ready
ready
$ dotnet ef migrations bundle --force --output ./efbundle
Build started...
Build succeeded.
Building bundle...
Done. Migrations Bundle: <any>/migrations-demo/efbundle
$ ./efbundle --connection "Host=127.0.0.1;Port=$(docker port ef-guide-08-pg 5432/tcp | head -1 | cut -d: -f2);Username=postgres;Password=postgres;Database=orders" InitialCreate
Acquiring an exclusive lock for migration application. See https://aka.ms/efcore-docs-migrations-lock for more information if this takes too long.
Applying migration '<any>_InitialCreate'.
Done.
$ ORDERS_DB="Host=127.0.0.1;Port=$(docker port ef-guide-08-pg 5432/tcp | head -1 | cut -d: -f2);Username=postgres;Password=postgres;Database=orders" dotnet run -- migrate
pending: 1
applied: InitialCreate, AddShippedAt
$ docker exec ef-guide-08-pg psql -U postgres -d orders -c '\d "Orders"'
                         Table "public.Orders"
   Column   |           Type           | Collation | Nullable | Default
------------+--------------------------+-----------+----------+---------
 Id         | uuid                     |           | not null |
 CustomerId | uuid                     |           | not null |
 Status     | character varying(16)    |           | not null |
 CreatedAt  | timestamp with time zone |           | not null |
 ShippedAt  | timestamp with time zone |           |          |
Indexes:
    "PK_Orders" PRIMARY KEY, btree ("Id")
    "IX_Orders_CustomerId" btree ("CustomerId")
Referenced by:
    TABLE ""OrderItem"" CONSTRAINT "FK_OrderItem_Orders_OrderId" FOREIGN KEY ("OrderId") REFERENCES "Orders"("Id") ON DELETE CASCADE
$ docker rm -f ef-guide-08-pg > /dev/null && echo removed
removed
```

The bundle printed *"Acquiring an exclusive lock for migration application"*: that is the migration lock added in EF Core 9, which makes concurrent migrators wait for each other. The bundle takes an optional target migration (here `InitialCreate`), exactly like `dotnet ef database update`. Run without one, it applies everything. In a pipeline you pass the connection string from a secret store with `--connection`.

### More `dotnet ef` commands

| Command | Does |
|---|---|
| `dotnet ef migrations add <Name>` | Create a migration from the model diff |
| `dotnet ef migrations remove` | Delete the last migration (if not applied; EF 11 adds `--offline` and `--connection`) |
| `dotnet ef migrations list` | List migrations and whether they are applied (`--no-connect` to skip the database) |
| `dotnet ef migrations has-pending-model-changes` | Exit code 1 if the model changed without a migration (put it in CI) |
| `dotnet ef migrations script [From] [To] --idempotent` | SQL script |
| `dotnet ef migrations bundle` | Self-contained migrator executable |
| `dotnet ef database update [Target]` | Apply (or revert to) a migration; EF 11: `--add` creates and applies one in a single step |
| `dotnet ef database drop` | Drop the database |
| `dotnet ef dbcontext scaffold "<cs>" Npgsql.EntityFrameworkCore.PostgreSQL` | Reverse-engineer entities from an existing database ("database first") |
| `dotnet ef dbcontext optimize` | Generate a compiled model ([section 23](#23-performance)) |

Options you will use often: `--project` (the project with the migrations), `--startup-project` (the project that configures the context), `--context` (when there are several; EF 11 accepts `*` for all), `--output-dir`. EF Core 11 can read defaults for these from a `.config/dotnet-ef.json` file, so you no longer have to repeat them:

```json
{
  "project": "src/Orders.Infrastructure",
  "startupProject": "src/Orders.Api",
  "context": "OrdersDb"
}
```

In a layered solution the migrations usually live in the infrastructure project, and the API project is the startup project. Set `MigrationsAssembly("Orders.Infrastructure")` in the provider options if they live in a different assembly than the context.

---

## 14. Querying

### How LINQ becomes SQL

A query on a `DbSet<T>` is an `IQueryable<T>`: each operator (`Where`, `Select`, `OrderBy` ...) adds a node to an **expression tree** instead of running code. Nothing is sent to the database until you **execute** the query with an operator that needs results: `ToListAsync`, `ToArrayAsync`, `FirstAsync`, `SingleOrDefaultAsync`, `CountAsync`, `AnyAsync`, `SumAsync`, `MaxAsync`, `ToDictionaryAsync`, `await foreach` over `AsAsyncEnumerable()`, or a plain `foreach`. EF Core then translates the tree into SQL for the provider, runs it, and materializes the results. Translated queries are cached, so the translation cost is paid once per query shape.

The rules that matter in practice:

1. Everything **before** the final `Select` must be translatable to SQL. A call to your own C# method inside `Where` cannot be translated and throws.
2. The final `Select` (the *top-level projection*) may call C# code: EF Core fetches the columns it needs and runs your code on the client.
3. Variables captured in the lambda become **parameters**; literal constants are inlined into the SQL.

```csharp
// file: query-basics.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<OrdersDb>().UseSqlite(connection).Options;
using (var seed = new OrdersDb(options)) { seed.Database.EnsureCreated(); Seed.Run(seed); }

using var db = new OrdersDb(options);

// Filtering, ordering, projection into a DTO: only the needed columns are read.
var minTotal = 20m;
var bigOrders = db.Orders
    .Where(o => o.Status != OrderStatus.Cancelled && o.Items.Sum(i => i.Quantity * i.UnitPrice) >= minTotal)
    .OrderByDescending(o => o.CreatedAt)
    .Select(o => new OrderSummary(o.Id, o.Customer.Name, o.Status, o.Items.Count))
    .AsQueryable();
Console.WriteLine(bigOrders.ToQueryString());
foreach (var s in bigOrders) Console.WriteLine(s);

// Aggregates and GroupBy are translated to SQL GROUP BY.
var perStatus = db.Orders
    .GroupBy(o => o.Status)
    .Select(g => new { Status = g.Key, Count = g.Count(), Items = g.Sum(o => o.Items.Count) })
    .OrderBy(x => x.Status)
    .ToList();
Console.WriteLine(string.Join(" | ", perStatus));

// Single-value operators
Console.WriteLine($"any shipped: {db.Orders.Any(o => o.Status == OrderStatus.Shipped)}, " +
                  $"customers: {db.Customers.Count()}, " +
                  $"max quantity: {db.Set<OrderItem>().Max(i => i.Quantity)}");

// Client code in the FINAL projection is fine...
var labels = db.Customers.OrderBy(c => c.Name).Select(c => Labels.Format(c.Name)).ToList();
Console.WriteLine(string.Join(", ", labels));

// ...but not in a filter: EF Core cannot translate Format() to SQL.
try
{
    db.Customers.Where(c => Labels.Format(c.Name) == "[ANN]").ToList();
}
catch (InvalidOperationException ex)
{
    Console.WriteLine(ex.Message[..ex.Message.IndexOf("Either rewrite")].Trim());
}

static class Labels
{
    public static string Format(string name) => $"[{name.ToUpperInvariant()}]";
}

public record OrderSummary(int Id, string Customer, OrderStatus Status, int Lines);

public enum OrderStatus { New, Paid, Shipped, Cancelled }
public class Customer { public int Id { get; set; } public string Name { get; set; } = ""; public List<Order> Orders { get; } = []; }
public class Order
{
    public int Id { get; set; }
    public int CustomerId { get; set; }
    public Customer Customer { get; set; } = null!;
    public OrderStatus Status { get; set; }
    public DateTime CreatedAt { get; set; }
    public List<OrderItem> Items { get; } = [];
}
public class OrderItem { public int Id { get; set; } public int OrderId { get; set; } public string Sku { get; set; } = ""; public int Quantity { get; set; } public decimal UnitPrice { get; set; } }

public class OrdersDb(DbContextOptions<OrdersDb> o) : DbContext(o)
{
    public DbSet<Customer> Customers => Set<Customer>();
    public DbSet<Order> Orders => Set<Order>();
    protected override void ConfigureConventions(ModelConfigurationBuilder c)
        => c.Properties<decimal>().HaveConversion<double>();   // SQLite: store money as REAL so SUM works in SQL
}

public static class Seed
{
    public static void Run(OrdersDb db)
    {
        var ann = new Customer { Name = "ann" };
        var bob = new Customer { Name = "bob" };
        var day = new DateTime(2026, 12, 1);
        db.Orders.AddRange(
            new Order { Customer = ann, Status = OrderStatus.Paid, CreatedAt = day.AddHours(1), Items = { new() { Sku = "PEN", Quantity = 10, UnitPrice = 1.5m }, new() { Sku = "INK", Quantity = 1, UnitPrice = 7m } } },
            new Order { Customer = ann, Status = OrderStatus.Shipped, CreatedAt = day.AddHours(2), Items = { new() { Sku = "PAD", Quantity = 2, UnitPrice = 4m } } },
            new Order { Customer = bob, Status = OrderStatus.New, CreatedAt = day.AddHours(3), Items = { new() { Sku = "PEN", Quantity = 20, UnitPrice = 1.5m } } },
            new Order { Customer = bob, Status = OrderStatus.Cancelled, CreatedAt = day.AddHours(4), Items = { new() { Sku = "INK", Quantity = 5, UnitPrice = 7m } } });
        db.SaveChanges();
    }
}
```

```console
$ dotnet run query-basics.cs
.param set @minTotal 20.0

SELECT "o"."Id", "c"."Name", "o"."Status", (
    SELECT COUNT(*)
    FROM "OrderItem" AS "o1"
    WHERE "o"."Id" = "o1"."OrderId")
FROM "Orders" AS "o"
INNER JOIN "Customers" AS "c" ON "o"."CustomerId" = "c"."Id"
WHERE "o"."Status" <> 3 AND (
    SELECT COALESCE(SUM(CAST("o0"."Quantity" AS REAL) * "o0"."UnitPrice"), 0.0)
    FROM "OrderItem" AS "o0"
    WHERE "o"."Id" = "o0"."OrderId") >= @minTotal
ORDER BY "o"."CreatedAt" DESC
OrderSummary { Id = 3, Customer = bob, Status = New, Lines = 1 }
OrderSummary { Id = 1, Customer = ann, Status = Paid, Lines = 2 }
{ Status = New, Count = 1, Items = 1 } | { Status = Paid, Count = 1, Items = 2 } | { Status = Shipped, Count = 1, Items = 1 } | { Status = Cancelled, Count = 1, Items = 1 }
any shipped: True, customers: 2, max quantity: 20
[ANN], [BOB]
The LINQ expression 'DbSet<Customer>()
    .Where(c => Labels.Format(c.Name) == "[ANN]")' could not be translated. Additional information: Translation of method 'Labels.Format' failed. If this method can be mapped to your custom function, see https://go.microsoft.com/fwlink/?linkid=2132413 for more information.
```

Things to notice in the SQL: the navigation `o.Customer.Name` became an `INNER JOIN`; `o.Items.Count` and the `Sum` became correlated subqueries; `minTotal` became the parameter `@minTotal` (EF Core 10 simplified parameter names from `@__minTotal_0`), while the constant `OrderStatus.Cancelled` was inlined as `3`.

The `HaveConversion<double>()` line is a SQLite-only workaround: SQLite has no decimal type, and EF Core refuses to translate `Sum` over `decimal` on SQLite. On PostgreSQL and SQL Server, keep `decimal`.

### Loading related data

Navigations are **not** loaded automatically. You choose how:

| Strategy | Code | SQL | Use when |
|---|---|---|---|
| **Eager** | `.Include(o => o.Items).ThenInclude(i => i.Product)` | JOINs (or split queries) in the same query | You know you need the related data |
| **Projection** | `.Select(o => new { o.Id, Items = o.Items.Select(...) })` | Only the selected columns | Read-only views and APIs (usually the best) |
| **Explicit** | `await db.Entry(order).Collection(o => o.Items).LoadAsync()` | A separate query, when you call it | Load conditionally, after the fact |
| **Lazy** | `UseLazyLoadingProxies()` + `virtual` navigations | A query on first access | Rarely: causes N+1 queries ([section 23](#23-performance)) |

```csharp
// file: query-include.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Diagnostics;
using Microsoft.Extensions.Logging;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
var seedOptions = new DbContextOptionsBuilder<OrdersDb>().UseSqlite(connection).Options;
using (var seed = new OrdersDb(seedOptions))
{
    seed.Database.EnsureCreated();
    var pen = new Product { Sku = "PEN" }; var ink = new Product { Sku = "INK" };
    seed.Orders.Add(new Order { Customer = "ann", Items = { new() { Product = pen, Quantity = 2 }, new() { Product = ink, Quantity = 1 } } });
    seed.Orders.Add(new Order { Customer = "bob", Items = { new() { Product = pen, Quantity = 5 } } });
    seed.SaveChanges();
}

// Log only the SQL text of executed commands
var options = new DbContextOptionsBuilder<OrdersDb>().UseSqlite(connection)
    .LogTo(m => Console.WriteLine(m[(m.IndexOf('\n') + 1)..]), [RelationalEventId.CommandExecuted], LogLevel.Information, DbContextLoggerOptions.None)
    .Options;
using var db = new OrdersDb(options);

Console.WriteLine("=== Include + ThenInclude (single query)");
var orders = db.Orders.Include(o => o.Items).ThenInclude(i => i.Product).OrderBy(o => o.Id).ToList();
Console.WriteLine(string.Join("; ", orders.Select(o => $"{o.Customer}: {string.Join(",", o.Items.Select(i => i.Product.Sku))}")));

Console.WriteLine("=== Filtered include");
var withPens = db.Orders.AsNoTracking().Include(o => o.Items.Where(i => i.Quantity > 1)).OrderBy(o => o.Id).ToList();
Console.WriteLine(string.Join("; ", withPens.Select(o => $"{o.Customer}: {o.Items.Count} item(s)")));

Console.WriteLine("=== Split query");
var split = db.Orders.AsNoTracking().Include(o => o.Items).AsSplitQuery().OrderBy(o => o.Id).ToList();

Console.WriteLine("=== Projection");
var dto = db.Orders.OrderBy(o => o.Id)
    .Select(o => new { o.Customer, Skus = o.Items.Select(i => i.Product.Sku).ToList() })
    .ToList();
Console.WriteLine(string.Join("; ", dto.Select(d => $"{d.Customer}: {string.Join(",", d.Skus)}")));

Console.WriteLine("=== Explicit loading");
using var db2 = new OrdersDb(options);
var bob = db2.Orders.Single(o => o.Customer == "bob");
Console.WriteLine($"before: {bob.Items.Count} items");
db2.Entry(bob).Collection(o => o.Items).Load();
Console.WriteLine($"after: {bob.Items.Count} items");

public class Order { public int Id { get; set; } public string Customer { get; set; } = ""; public List<OrderItem> Items { get; } = []; }
public class OrderItem { public int Id { get; set; } public int OrderId { get; set; } public int ProductId { get; set; } public Product Product { get; set; } = null!; public int Quantity { get; set; } }
public class Product { public int Id { get; set; } public string Sku { get; set; } = ""; }
public class OrdersDb(DbContextOptions<OrdersDb> o) : DbContext(o) { public DbSet<Order> Orders => Set<Order>(); }
```

```console
$ dotnet run query-include.cs
=== Include + ThenInclude (single query)
SELECT "o"."Id", "o"."Customer", "s"."Id", "s"."OrderId", "s"."ProductId", "s"."Quantity", "s"."Id0", "s"."Sku"
FROM "Orders" AS "o"
LEFT JOIN (
    SELECT "o0"."Id", "o0"."OrderId", "o0"."ProductId", "o0"."Quantity", "p"."Id" AS "Id0", "p"."Sku"
    FROM "OrderItem" AS "o0"
    INNER JOIN "Product" AS "p" ON "o0"."ProductId" = "p"."Id"
) AS "s" ON "o"."Id" = "s"."OrderId"
ORDER BY "o"."Id"
ann: PEN,INK; bob: PEN
=== Filtered include
SELECT "o"."Id", "o"."Customer", "o1"."Id", "o1"."OrderId", "o1"."ProductId", "o1"."Quantity"
FROM "Orders" AS "o"
LEFT JOIN (
    SELECT "o0"."Id", "o0"."OrderId", "o0"."ProductId", "o0"."Quantity"
    FROM "OrderItem" AS "o0"
    WHERE "o0"."Quantity" > 1
) AS "o1" ON "o"."Id" = "o1"."OrderId"
ORDER BY "o"."Id"
ann: 1 item(s); bob: 1 item(s)
=== Split query
SELECT "o"."Id", "o"."Customer"
FROM "Orders" AS "o"
ORDER BY "o"."Id"
SELECT "o0"."Id", "o0"."OrderId", "o0"."ProductId", "o0"."Quantity", "o"."Id"
FROM "Orders" AS "o"
INNER JOIN "OrderItem" AS "o0" ON "o"."Id" = "o0"."OrderId"
ORDER BY "o"."Id"
=== Projection
SELECT "o"."Customer", "o"."Id", "s"."Sku", "s"."Id"
FROM "Orders" AS "o"
LEFT JOIN (
    SELECT "p"."Sku", "o0"."Id", "o0"."OrderId"
    FROM "OrderItem" AS "o0"
    INNER JOIN "Product" AS "p" ON "o0"."ProductId" = "p"."Id"
) AS "s" ON "o"."Id" = "s"."OrderId"
ORDER BY "o"."Id"
ann: INK,PEN; bob: PEN
=== Explicit loading
SELECT "o"."Id", "o"."Customer"
FROM "Orders" AS "o"
WHERE "o"."Customer" = 'bob'
LIMIT 2
before: 0 items
SELECT "o"."Id", "o"."OrderId", "o"."ProductId", "o"."Quantity"
FROM "OrderItem" AS "o"
WHERE "o"."OrderId" = @p
after: 1 items
```

**Single vs split queries.** Including one collection in a single query repeats the parent columns once per child row. Including *two* sibling collections (say `Items` and `Payments`) multiplies the rows: 50 items × 20 payments = 1,000 rows for one order. This is the **cartesian explosion**. `AsSplitQuery()` loads each collection with its own `SELECT`, joined back on the parent key, at the price of more round trips and no consistency guarantee between the queries unless you use a serializable or snapshot transaction. Set a default with `UseNpgsql(cs, o => o.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery))`; EF Core logs a warning when a single query loads multiple collections and no behavior is configured.

**Prefer projections** for read paths. They read only the columns you need, never track anything, and avoid both the explosion and the "half-loaded entity" problem.

### Tracking and no-tracking queries

By default, entities returned by a query are **tracked**: the context keeps them in its identity map and snapshots their values, so `SaveChanges` can detect changes. For read-only work this is wasted effort:

```csharp
// file: query-tracking.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<OrdersDb>().UseSqlite(connection).Options;
using (var seed = new OrdersDb(options))
{
    seed.Database.EnsureCreated();
    var ann = new Customer { Name = "ann" };
    seed.Orders.AddRange(new Order { Customer = ann }, new Order { Customer = ann });
    seed.SaveChanges();
}

using var db = new OrdersDb(options);

var tracked = db.Orders.Include(o => o.Customer).ToList();
Console.WriteLine($"tracked:   entries={db.ChangeTracker.Entries().Count()}, same customer instance: {ReferenceEquals(tracked[0].Customer, tracked[1].Customer)}");
db.ChangeTracker.Clear();

var untracked = db.Orders.AsNoTracking().Include(o => o.Customer).ToList();
Console.WriteLine($"no-track:  entries={db.ChangeTracker.Entries().Count()}, same customer instance: {ReferenceEquals(untracked[0].Customer, untracked[1].Customer)}");

var resolved = db.Orders.AsNoTrackingWithIdentityResolution().Include(o => o.Customer).ToList();
Console.WriteLine($"resolved:  entries={db.ChangeTracker.Entries().Count()}, same customer instance: {ReferenceEquals(resolved[0].Customer, resolved[1].Customer)}");

// Find() checks the change tracker first and only queries if the entity is not there
var first = db.Orders.Find(1);
var again = db.Orders.Find(1);
Console.WriteLine($"Find returns the tracked instance: {ReferenceEquals(first, again)}");

public class Customer { public int Id { get; set; } public string Name { get; set; } = ""; }
public class Order { public int Id { get; set; } public int CustomerId { get; set; } public Customer Customer { get; set; } = null!; }
public class OrdersDb(DbContextOptions<OrdersDb> o) : DbContext(o) { public DbSet<Order> Orders => Set<Order>(); }
```

```console
$ dotnet run query-tracking.cs
tracked:   entries=3, same customer instance: True
no-track:  entries=0, same customer instance: False
resolved:  entries=0, same customer instance: True
Find returns the tracked instance: True
```

With `AsNoTracking()` every row becomes a new object, even when two rows refer to the same customer. `AsNoTrackingWithIdentityResolution()` de-duplicates within one query without tracking. For APIs that only read, configure no-tracking as the default (`UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking)`) and opt in with `AsTracking()` where you update.

### Pagination: offset and keyset

`Skip`/`Take` (offset pagination) is simple, but the database still reads and discards all skipped rows, so page 10,000 is slow, and rows inserted between requests shift pages. **Keyset pagination** (also called seek pagination) remembers the last key of the previous page and continues from there. It needs a unique, indexed sort key (add the primary key as a tie-breaker):

```csharp
// file: query-paging.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<OrdersDb>().UseSqlite(connection).Options;
using var db = new OrdersDb(options);
db.Database.EnsureCreated();
var start = new DateTime(2026, 12, 1);
db.Orders.AddRange(Enumerable.Range(1, 10).Select(i => new Order { CreatedAt = start.AddMinutes(i % 4) }));   // duplicate timestamps on purpose
db.SaveChanges();

// Offset pagination
int page = 2, size = 3;
var offset = db.Orders.OrderBy(o => o.CreatedAt).ThenBy(o => o.Id).Skip((page - 1) * size).Take(size);
Console.WriteLine(offset.ToQueryString());
Console.WriteLine("page 2: " + string.Join(",", offset.Select(o => o.Id)));

// Keyset pagination: walk through all pages using the last (CreatedAt, Id) seen
DateTime? lastAt = null; int lastId = 0; int n = 1;
while (true)
{
    var q = db.Orders.AsQueryable();
    if (lastAt is { } at)
        q = q.Where(o => o.CreatedAt > at || (o.CreatedAt == at && o.Id > lastId));
    var rows = q.OrderBy(o => o.CreatedAt).ThenBy(o => o.Id).Take(size).ToList();
    if (rows.Count == 0) break;
    Console.WriteLine($"keyset page {n++}: {string.Join(",", rows.Select(r => r.Id))}");
    (lastAt, lastId) = (rows[^1].CreatedAt, rows[^1].Id);
}

public class Order { public int Id { get; set; } public DateTime CreatedAt { get; set; } }
public class OrdersDb(DbContextOptions<OrdersDb> o) : DbContext(o)
{
    public DbSet<Order> Orders => Set<Order>();
    protected override void OnModelCreating(ModelBuilder b) => b.Entity<Order>().HasIndex(o => new { o.CreatedAt, o.Id });
}
```

```console
$ dotnet run query-paging.cs
.param set @p 3

SELECT "o"."Id", "o"."CreatedAt"
FROM "Orders" AS "o"
ORDER BY "o"."CreatedAt", "o"."Id"
LIMIT @p OFFSET @p
page 2: 5,9,2
keyset page 1: 4,8,1
keyset page 2: 5,9,2
keyset page 3: 6,10,3
keyset page 4: 7
```

Look at the offset SQL: `LIMIT @p OFFSET @p`. Skip and Take were both 3, so EF Core reused one parameter for both values. Always order before paging: `Skip`/`Take` without `OrderBy` returns rows in an undefined order, and EF Core logs a warning. In an API, return the keyset as an opaque cursor (for example Base64 of `CreatedAt|Id`).

### Collections as parameters, joins and other operators

```csharp
// file: query-operators.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<ShopDb>().UseSqlite(connection).Options;
using var db = new ShopDb(options);
db.Database.EnsureCreated();
db.Products.AddRange(new Product { Sku = "PEN" }, new Product { Sku = "INK" }, new Product { Sku = "PAD" });
db.Stock.AddRange(new StockLevel { Sku = "PEN", Quantity = 40 }, new StockLevel { Sku = "PAD", Quantity = 0 });
db.SaveChanges();

// 1. Contains over a local list: since EF Core 10 each element becomes its own parameter,
//    padded to reduce the number of distinct SQL statements.
string[] wanted = ["PEN", "PAD", "XXX"];
var found = db.Products.Where(p => wanted.Contains(p.Sku)).Select(p => p.Sku);
Console.WriteLine(found.ToQueryString());
Console.WriteLine(string.Join(",", found.Order()));

// 2. LeftJoin (new LINQ operator in .NET 10) between two unrelated entity sets
var levels = db.Products
    .LeftJoin(db.Stock, p => p.Sku, s => s.Sku, (p, s) => new { p.Sku, Quantity = s == null ? (int?)null : s.Quantity })
    .OrderBy(x => x.Sku);
Console.WriteLine(levels.ToQueryString());
foreach (var l in levels) Console.WriteLine($"{l.Sku}: {l.Quantity?.ToString() ?? "no stock row"}");

// 3. String functions translate to SQL functions
var q = db.Products.Where(p => p.Sku.ToLower().StartsWith("p") && p.Sku.Length == 3).Select(p => p.Sku);
Console.WriteLine(q.ToQueryString());

public class Product { public int Id { get; set; } public string Sku { get; set; } = ""; }
public class StockLevel { public int Id { get; set; } public string Sku { get; set; } = ""; public int Quantity { get; set; } }
public class ShopDb(DbContextOptions<ShopDb> o) : DbContext(o)
{
    public DbSet<Product> Products => Set<Product>();
    public DbSet<StockLevel> Stock => Set<StockLevel>();
}
```

```console
$ dotnet run query-operators.cs
.param set @wanted1 'PEN'
.param set @wanted2 'PAD'
.param set @wanted3 'XXX'

SELECT "p"."Sku"
FROM "Products" AS "p"
WHERE "p"."Sku" IN (@wanted1, @wanted2, @wanted3)
PAD,PEN
SELECT "p"."Sku", "s"."Quantity"
FROM "Products" AS "p"
LEFT JOIN "Stock" AS "s" ON "p"."Sku" = "s"."Sku"
ORDER BY "p"."Sku"
INK: no stock row
PAD: 0
PEN: 40
SELECT "p"."Sku"
FROM "Products" AS "p"
WHERE lower("p"."Sku") LIKE 'p%' AND length("p"."Sku") = 3
```

Before EF Core 10, `LeftJoin` did not exist and a left join had to be written as `GroupJoin` + `SelectMany` + `DefaultIfEmpty`; you will see that pattern in older code. EF Core 11 also translates the .NET 11 `FullJoin` operator to `FULL JOIN`, and `MaxBy`/`MinBy`.

The translation of `Contains` over a parameter list has changed three times, which matters when you read query plans: up to EF Core 7 the values were inlined as constants; EF Core 8 and 9 sent one JSON array parameter (`json_each`/`OPENJSON`/`= ANY(@p)`); EF Core 10+ sends one parameter per value, padded to the next bucket size. You can choose per query with `EF.Constant(list)` / `EF.Parameter(list)` or globally with `UseParameterizedCollectionMode(...)`.

### Compiled queries

For very hot queries, `EF.CompileAsyncQuery` skips even the cache lookup of the query translation pipeline. The gain is small (microseconds per call) and only matters at high throughput; measure first ([guide 10](10-performance-and-low-level.md) covers BenchmarkDotNet).

```csharp
// file: query-compiled.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<ShopDb>().UseSqlite(connection).Options;
using var db = new ShopDb(options);
db.Database.EnsureCreated();
db.Products.AddRange(Enumerable.Range(1, 5).Select(i => new Product { Sku = $"SKU{i}", Price = i * 10 }));
db.SaveChanges();

Console.WriteLine((await Queries.BySku(db, "SKU3"))?.Price);
await foreach (var p in Queries.CheaperThan(db, 25)) Console.Write($"{p.Sku} ");
Console.WriteLine();

static class Queries
{
    // Compiled once, reused with different parameters. The delegate is thread-safe; the context is not.
    public static readonly Func<ShopDb, string, Task<Product?>> BySku =
        EF.CompileAsyncQuery((ShopDb db, string sku) => db.Products.AsNoTracking().FirstOrDefault(p => p.Sku == sku));

    public static readonly Func<ShopDb, double, IAsyncEnumerable<Product>> CheaperThan =
        EF.CompileAsyncQuery((ShopDb db, double max) => db.Products.AsNoTracking().Where(p => p.Price < max).OrderBy(p => p.Price).AsQueryable());
    // AsQueryable(): without it the IOrderedQueryable picks the Task-returning overload and the assignment does not compile
}

public class Product { public int Id { get; set; } public string Sku { get; set; } = ""; public double Price { get; set; } }
public class ShopDb(DbContextOptions<ShopDb> o) : DbContext(o) { public DbSet<Product> Products => Set<Product>(); }
```

```console
$ dotnet run query-compiled.cs
30
SKU1 SKU2
```

### Query tags

`TagWith("...")` adds a SQL comment to the generated statement. It costs nothing and makes the query easy to find in database monitoring tools (`pg_stat_statements`, Query Store):

```csharp
var orders = await db.Orders.TagWith("OrdersController.List").Where(...).ToListAsync();
// -- OrdersController.List
// SELECT ...
```

`TagWithCallSite()` adds the file name and line number automatically.

---

## 15. Raw SQL

LINQ covers most queries, but sometimes SQL is clearer or necessary (window functions, CTEs, full-text search, hints, stored procedures). EF Core has several entry points; all of them parameterize interpolated values:

| API | Returns | Use for |
|---|---|---|
| `db.Orders.FromSql($"...")` | `IQueryable<Order>` of **entities** (tracked, composable with LINQ) | Custom SQL that returns entity rows |
| `db.Database.SqlQuery<T>($"...")` | `IQueryable<T>` of **any type** (scalars, DTOs; not tracked) | Reports and read models; T need not be in the model |
| `db.Database.ExecuteSqlAsync($"...")` | number of affected rows | `UPDATE`/`DELETE`/DDL statements |
| `FromSqlRaw` / `SqlQueryRaw` / `ExecuteSqlRawAsync` | same | Dynamic SQL **you** have sanitized; pass values as `DbParameter`s |

```csharp
// file: raw-sql.cs
#:package Npgsql.EntityFrameworkCore.PostgreSQL@11.0.0
#:package Testcontainers.PostgreSql@4.17.0
#:package Dapper@2.1.100
#:property PublishAot=false
using Dapper;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Storage;          // GetDbTransaction()
using Microsoft.Extensions.Logging.Abstractions;
using Npgsql;
using Testcontainers.PostgreSql;

await using var pg = new PostgreSqlBuilder("postgres:18-alpine").WithLogger(NullLogger.Instance).Build();
await pg.StartAsync();
var options = new DbContextOptionsBuilder<OrdersDb>().UseNpgsql(pg.GetConnectionString()).Options;
await using var db = new OrdersDb(options);
await db.Database.EnsureCreatedAsync();
var day = new DateTime(2026, 12, 1, 0, 0, 0, DateTimeKind.Utc);
db.Orders.AddRange(
    new Order { Customer = "ann", Total = 30m, CreatedAt = day.AddHours(1) },
    new Order { Customer = "ann", Total = 12m, CreatedAt = day.AddHours(2) },
    new Order { Customer = "bob", Total = 99m, CreatedAt = day.AddHours(3) });
await db.SaveChangesAsync();

// 1. FromSql: interpolated values become parameters (@p0 ...), NOT string concatenation.
string customer = "ann";
var q = db.Orders.FromSql($"SELECT * FROM \"Orders\" WHERE \"Customer\" = {customer}")
                 .Where(o => o.Total > 20)          // composed: EF wraps the SQL in a subquery
                 .OrderBy(o => o.Id);
Console.WriteLine(q.ToQueryString());
Console.WriteLine(string.Join(",", await q.Select(o => o.Total).ToListAsync()));

// 2. SqlQuery<T> to an unmapped DTO, using a window function LINQ cannot express directly
var running = await db.Database.SqlQuery<RunningTotal>($"""
    SELECT "Customer", "Total", sum("Total") OVER (PARTITION BY "Customer" ORDER BY "CreatedAt") AS "Running"
    FROM "Orders" ORDER BY "Customer", "CreatedAt"
    """).ToListAsync();
running.ForEach(r => Console.WriteLine(r));

// 3. Scalars: the column must be called "Value" when composing; here we don't compose.
var count = await db.Database.SqlQuery<long>($"SELECT count(*) AS \"Value\" FROM \"Orders\"").SingleAsync();
Console.WriteLine($"count = {count}");

// 4. ExecuteSql for commands
int n = await db.Database.ExecuteSqlAsync($"UPDATE \"Orders\" SET \"Total\" = \"Total\" * 1.1 WHERE \"Customer\" = {customer}");
Console.WriteLine($"updated {n}");

// 5. Dynamic identifiers: sanitize via an allow-list, pass values as parameters
string sortColumn = "Total";
if (sortColumn is not ("Total" or "CreatedAt")) throw new ArgumentException("bad column");
string sql = $"SELECT * FROM \"Orders\" WHERE \"Total\" > @min ORDER BY \"{sortColumn}\" DESC";
var sorted = await db.Orders
    .FromSqlRaw(sql, new NpgsqlParameter("min", 15m))
    .Select(o => o.Customer).ToListAsync();
Console.WriteLine(string.Join(",", sorted));

// 6. Dapper on EF Core's connection, inside EF Core's transaction
await using (var tx = await db.Database.BeginTransactionAsync())
{
    db.Orders.Add(new Order { Customer = "cid", Total = 5m, CreatedAt = day });
    await db.SaveChangesAsync();
    var conn = db.Database.GetDbConnection();
    var seen = await conn.ExecuteScalarAsync<long>("SELECT count(*) FROM \"Orders\"", transaction: tx.GetDbTransaction());
    Console.WriteLine($"Dapper inside the EF transaction sees {seen} orders");
    await tx.RollbackAsync();
}
Console.WriteLine($"after rollback: {await db.Orders.CountAsync()}");

public record RunningTotal(string Customer, decimal Total, decimal Running);
public class Order { public int Id { get; set; } public string Customer { get; set; } = ""; public decimal Total { get; set; } public DateTime CreatedAt { get; set; } }
public class OrdersDb(DbContextOptions<OrdersDb> o) : DbContext(o) { public DbSet<Order> Orders => Set<Order>(); }
```

```console
$ dotnet run raw-sql.cs
-- p0='ann'
SELECT o."Id", o."CreatedAt", o."Customer", o."Total"
FROM (
    SELECT * FROM "Orders" WHERE "Customer" = @p0
) AS o
WHERE o."Total" > 20.0
ORDER BY o."Id"
30
RunningTotal { Customer = ann, Total = 30, Running = 30 }
RunningTotal { Customer = ann, Total = 12, Running = 42 }
RunningTotal { Customer = bob, Total = 99, Running = 99 }
count = 3
updated 2
bob,ann
Dapper inside the EF transaction sees 4 orders
after rollback: 3
```

Rules for raw SQL:

- With `FromSql`, the SQL must return **all** columns of the entity with the mapped names, and it cannot contain related data. If you compose LINQ on top, EF Core wraps your SQL in a subquery, so it must be composable (on SQL Server, no trailing `;`, no `ORDER BY` without `TOP`).
- `FromSql($"... {value}")` takes a `FormattableString`: the interpolation holes become parameters. Building the string first (`var sql = $"..."; FromSqlRaw(sql)`) turns them back into concatenation. EF Core 10 added an analyzer (EF1002) for this: when an earlier version of this example interpolated `sortColumn` directly inside the `FromSqlRaw(...)` call, the build printed *"warning EF1002: Method 'FromSqlRaw' inserts interpolated strings directly into the SQL, without any protection against SQL injection"*. The analyzer only sees the call itself, so moving the interpolation into a variable (as the example does, after checking the allow-list) silences it; that is fine only when the inserted text is validated.
- `SqlQuery<T>` maps columns to properties by name, like Dapper, but uses EF Core's type mapping (including value converters for types it knows).

---

## 16. Change tracking

The change tracker is the heart of EF Core's unit of work. Every entity it knows has an **entry** with a **state**:

| State | Meaning | `SaveChanges` sends |
|---|---|---|
| `Detached` | Not tracked by this context | nothing |
| `Added` | New; not in the database yet | `INSERT` |
| `Unchanged` | Loaded (or attached) and not modified | nothing |
| `Modified` | At least one property differs from its original value | `UPDATE` of the modified columns only |
| `Deleted` | Marked for deletion | `DELETE` |

For tracked queries, EF Core stores a **snapshot** of the original values. `DetectChanges()` compares current and original values to find modifications. It runs automatically before `SaveChanges`, before `ChangeTracker.Entries()` and in a few other places, so you rarely call it yourself.

```csharp
// file: change-tracking.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Diagnostics;
using Microsoft.Extensions.Logging;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<OrdersDb>().UseSqlite(connection)
    .LogTo(m => Console.WriteLine("SQL> " + m[(m.IndexOf('\n') + 1)..].ReplaceLineEndings(" ")),
           [RelationalEventId.CommandExecuted], LogLevel.Information, DbContextLoggerOptions.None)
    .Options;

using (var setup = new OrdersDb(new DbContextOptionsBuilder<OrdersDb>().UseSqlite(connection).Options))
{
    setup.Database.EnsureCreated();
    setup.Orders.AddRange(new Order { Customer = "ann", Status = "New", Note = "" }, new Order { Customer = "bob", Status = "New", Note = "" });
    setup.SaveChanges();
}

using var db = new OrdersDb(options);
var ann = db.Orders.Single(o => o.Customer == "ann");
var bob = db.Orders.Single(o => o.Customer == "bob");
Console.WriteLine($"after query: ann={db.Entry(ann).State}");

ann.Status = "Paid";                                         // plain property set, no notification
Console.WriteLine($"before DetectChanges: {db.Entry(ann).State}"); // Entry() detects changes for this entity
var entry = db.Entry(ann).Property(o => o.Status);
Console.WriteLine($"Status: original={entry.OriginalValue}, current={entry.CurrentValue}, modified={entry.IsModified}");

db.Orders.Remove(bob);
db.Orders.Add(new Order { Customer = "cid", Status = "New", Note = "" });

Console.WriteLine(db.ChangeTracker.DebugView.ShortView);
db.SaveChanges();                                            // UPDATE touches only "Status"
Console.WriteLine($"after save: ann={db.Entry(ann).State}, bob={db.Entry(bob).State}");

public class Order
{
    public int Id { get; set; }
    public string Customer { get; set; } = "";
    public string Status { get; set; } = "";
    public string Note { get; set; } = "";
}
public class OrdersDb(DbContextOptions<OrdersDb> o) : DbContext(o) { public DbSet<Order> Orders => Set<Order>(); }
```

```console
$ dotnet run change-tracking.cs
SQL> SELECT "o"."Id", "o"."Customer", "o"."Note", "o"."Status" FROM "Orders" AS "o" WHERE "o"."Customer" = 'ann' LIMIT 2
SQL> SELECT "o"."Id", "o"."Customer", "o"."Note", "o"."Status" FROM "Orders" AS "o" WHERE "o"."Customer" = 'bob' LIMIT 2
after query: ann=Unchanged
before DetectChanges: Modified
Status: original=New, current=Paid, modified=True
Order {Id: -2147482645} Added
Order {Id: 1} Modified
Order {Id: 2} Deleted

SQL> DELETE FROM "Orders" WHERE "Id" = @p0 RETURNING 1;
SQL> UPDATE "Orders" SET "Status" = @p0 WHERE "Id" = @p1 RETURNING 1;
SQL> INSERT INTO "Orders" ("Customer", "Note", "Status") VALUES (@p0, @p1, @p2) RETURNING "Id";
after save: ann=Unchanged, bob=Detached
```

Things to notice:

- The added order shows a **temporary key** (`-2147482645`) until the database assigns the real identity value during `SaveChanges`.
- The `UPDATE` only sets `Status`, the one property that changed.
- With SQLite each statement is sent as its own command (SQLite runs in-process, so there is no network round trip to save). With PostgreSQL or SQL Server, EF Core sends them together as one batch ([section 17](#17-saving-batching-and-bulk-operations) shows it).
- The deleted entity becomes `Detached` after the save.

### Disconnected entities: Attach, Update and SetValues

In a web API, the entity arrives in a request, not from a query in the current context. There are three ways to save it:

```csharp
// file: disconnected.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Diagnostics;
using Microsoft.Extensions.Logging;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
var plain = new DbContextOptionsBuilder<OrdersDb>().UseSqlite(connection).Options;
var logged = new DbContextOptionsBuilder<OrdersDb>().UseSqlite(connection)
    .LogTo(m => Console.WriteLine("SQL> " + m[(m.IndexOf('\n') + 1)..].ReplaceLineEndings(" ")),
           [RelationalEventId.CommandExecuted], LogLevel.Information, DbContextLoggerOptions.None)
    .Options;
using (var setup = new OrdersDb(plain))
{
    setup.Database.EnsureCreated();
    setup.Orders.Add(new Order { Id = 1, Customer = "ann", Status = "New", Note = "fragile" });
    setup.SaveChanges();
}

// A DTO that came from a client: it only carries the fields the client may change.
var request = new UpdateStatus(1, "Paid");

Console.WriteLine("--- 1. Update(): marks EVERY property as modified");
using (var db = new OrdersDb(logged))
{
    var detached = new Order { Id = request.Id, Status = request.Status };   // Customer and Note are empty!
    db.Orders.Update(detached);
    db.SaveChanges();
}
Console.WriteLine($"data lost: Customer='{Reload().Customer}', Note='{Reload().Note}'");
using (var fix = new OrdersDb(plain)) { fix.Orders.Where(o => o.Id == 1).ExecuteUpdate(s => s.SetProperty(o => o.Customer, "ann").SetProperty(o => o.Note, "fragile")); }

Console.WriteLine("--- 2. Attach() + mark single properties");
using (var db = new OrdersDb(logged))
{
    var stub = new Order { Id = request.Id };
    db.Orders.Attach(stub);                                   // Unchanged
    stub.Status = request.Status;
    db.Entry(stub).Property(o => o.Status).IsModified = true; // only this column
    db.SaveChanges();
}
Console.WriteLine($"kept: Customer='{Reload().Customer}', Note='{Reload().Note}', Status='{Reload().Status}'");

Console.WriteLine("--- 3. Load, then copy values (one extra SELECT, but validation can see the current row)");
using (var db = new OrdersDb(logged))
{
    var current = db.Orders.Single(o => o.Id == request.Id);
    db.Entry(current).CurrentValues.SetValues(new { Status = "Shipped" });   // copies matching property names
    db.SaveChanges();
}
Console.WriteLine($"final: {Reload().Status}");

Order Reload() { using var db = new OrdersDb(plain); return db.Orders.AsNoTracking().Single(); }

record UpdateStatus(int Id, string Status);
public class Order
{
    public int Id { get; set; }
    public string Customer { get; set; } = "";
    public string Status { get; set; } = "";
    public string Note { get; set; } = "";
}
public class OrdersDb(DbContextOptions<OrdersDb> o) : DbContext(o) { public DbSet<Order> Orders => Set<Order>(); }
```

```console
$ dotnet run disconnected.cs
--- 1. Update(): marks EVERY property as modified
SQL> UPDATE "Orders" SET "Customer" = @p0, "Note" = @p1, "Status" = @p2 WHERE "Id" = @p3 RETURNING 1;
data lost: Customer='', Note=''
--- 2. Attach() + mark single properties
SQL> UPDATE "Orders" SET "Status" = @p0 WHERE "Id" = @p1 RETURNING 1;
kept: Customer='ann', Note='fragile', Status='Paid'
--- 3. Load, then copy values (one extra SELECT, but validation can see the current row)
SQL> SELECT "o"."Id", "o"."Customer", "o"."Note", "o"."Status" FROM "Orders" AS "o" WHERE "o"."Id" = @request_Id LIMIT 2
SQL> UPDATE "Orders" SET "Status" = @p0 WHERE "Id" = @p1 RETURNING 1;
final: Shipped
```

`Update()` is the dangerous one: it writes every column, so any property the client did not send is overwritten with its default. Prefer "load, modify, save" (option 3) for business operations: it costs one `SELECT`, lets your domain methods enforce rules, and works with optimistic concurrency. For a single-column change without loading, `ExecuteUpdateAsync` ([section 17](#17-saving-batching-and-bulk-operations)) is even simpler.

Other change-tracker tools:

- `db.ChangeTracker.Clear()` detaches everything (useful in long-running loops and tests).
- `db.Entry(entity).ReloadAsync()` re-reads the row and discards local changes.
- `db.ChangeTracker.AutoDetectChangesEnabled = false` speeds up adding many entities in a loop; call `DetectChanges()` yourself before saving.
- `db.ChangeTracker.TrackGraph(root, callback)` walks a graph of disconnected entities and lets you decide the state of each one.
- Events: `ChangeTracker.Tracked` and `ChangeTracker.StateChanged`, plus `SavingChanges`/`SavedChanges` on the context.

---

## 17. Saving, batching and bulk operations

### What `SaveChanges` does

1. Calls `DetectChanges()`.
2. Opens the connection and starts a transaction (unless you already started one).
3. Sorts the commands so that foreign keys are satisfied (principals inserted before dependents).
4. Sends them in **batches**: several statements per round trip (the default maximum batch size is 42 statements on SQL Server; Npgsql uses its native batching).
5. Reads back generated values (identity, defaults, computed columns, concurrency tokens).
6. Commits, and marks all entries as `Unchanged` (deleted ones become `Detached`).

If anything fails, the transaction is rolled back and the tracked entries keep their state, so you can fix the problem and try again (or, usually better, throw the context away).

### Bulk updates and deletes: `ExecuteUpdate` and `ExecuteDelete`

Loading 10,000 entities to change one column is slow. `ExecuteUpdateAsync` and `ExecuteDeleteAsync` (EF Core 7+) translate a LINQ query directly into one `UPDATE` or `DELETE` statement:

```csharp
// file: bulk.cs
#:package Npgsql.EntityFrameworkCore.PostgreSQL@11.0.0
#:package Testcontainers.PostgreSql@4.17.0
#:property PublishAot=false
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Diagnostics;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Logging.Abstractions;
using Testcontainers.PostgreSql;

await using var pg = new PostgreSqlBuilder("postgres:18-alpine").WithLogger(NullLogger.Instance).Build();
await pg.StartAsync();

var logged = new DbContextOptionsBuilder<OrdersDb>().UseNpgsql(pg.GetConnectionString())
    .LogTo(m => Console.WriteLine(m[(m.IndexOf('\n') + 1)..]), [RelationalEventId.CommandExecuted], LogLevel.Information, DbContextLoggerOptions.None)
    .Options;
await using (var setup = new OrdersDb(new DbContextOptionsBuilder<OrdersDb>().UseNpgsql(pg.GetConnectionString()).Options))
    await setup.Database.EnsureCreatedAsync();
await using var db = new OrdersDb(logged);

Console.WriteLine("=== AddRange + SaveChanges: one batch, one round trip");
db.Orders.AddRange(Enumerable.Range(1, 3).Select(i => new Order { Customer = $"c{i}", Status = OrderStatus.New, Total = i * 10 }));
await db.SaveChangesAsync();
db.ChangeTracker.Clear();

Console.WriteLine("=== ExecuteUpdate");
int updated = await db.Orders
    .Where(o => o.Status == OrderStatus.New && o.Total >= 20)
    .ExecuteUpdateAsync(s => s
        .SetProperty(o => o.Status, OrderStatus.Cancelled)
        .SetProperty(o => o.Total, o => o.Total * 0));
Console.WriteLine($"updated {updated}");

Console.WriteLine("=== ExecuteUpdate with a statement lambda (EF Core 10+)");
bool alsoRename = true;
await db.Orders.Where(o => o.Customer == "c1").ExecuteUpdateAsync(s =>
{
    s.SetProperty(o => o.Status, OrderStatus.Paid);
    if (alsoRename) s.SetProperty(o => o.Customer, "ann");     // build the update dynamically
});

Console.WriteLine("=== ExecuteDelete");
int deleted = await db.Orders.Where(o => o.Status == OrderStatus.Cancelled).ExecuteDeleteAsync();
Console.WriteLine($"deleted {deleted}");

public enum OrderStatus { New, Paid, Shipped, Cancelled }
public class Order { public int Id { get; set; } public string Customer { get; set; } = ""; public OrderStatus Status { get; set; } public decimal Total { get; set; } }
public class OrdersDb(DbContextOptions<OrdersDb> o) : DbContext(o) { public DbSet<Order> Orders => Set<Order>(); }
```

```console
$ dotnet run bulk.cs
=== AddRange + SaveChanges: one batch, one round trip
INSERT INTO "Orders" ("Customer", "Status", "Total")
VALUES (@p0, @p1, @p2)
RETURNING "Id";
INSERT INTO "Orders" ("Customer", "Status", "Total")
VALUES (@p3, @p4, @p5)
RETURNING "Id";
INSERT INTO "Orders" ("Customer", "Status", "Total")
VALUES (@p6, @p7, @p8)
RETURNING "Id";
=== ExecuteUpdate
UPDATE "Orders" AS o
SET "Status" = @p,
    "Total" = o."Total" * 0.0
WHERE o."Status" = 0 AND o."Total" >= 20.0
updated 2
=== ExecuteUpdate with a statement lambda (EF Core 10+)
UPDATE "Orders" AS o
SET "Status" = @p,
    "Customer" = @p1
WHERE o."Customer" = 'c1'
=== ExecuteDelete
DELETE FROM "Orders" AS o
WHERE o."Status" = 3
deleted 2
```

Before EF Core 10, `ExecuteUpdateAsync` took an *expression* (`Expression<Func<SetPropertyCalls<T>, ...>>`), so conditional setters required building expression trees by hand. EF Core 10 accepts a normal lambda with statements, as shown.

Know what `ExecuteUpdate`/`ExecuteDelete` **skip**:

- The **change tracker**: entities already loaded in the context keep their old values. Run bulk operations before loading, or call `ChangeTracker.Clear()`.
- **`SaveChanges` interceptors and events**, so audit fields set in `SavingChanges` are not set. Command interceptors still see the SQL.
- **Client-side cascade** behaviors: only the database's own `ON DELETE` rules apply.
- They run **immediately**, in their own statement, not as part of the next `SaveChanges`. Wrap them in an explicit transaction if they must be atomic with other changes ([section 18](#18-transactions-execution-strategies-and-retries)).

### Bulk inserts

`AddRange` + `SaveChanges` batches inserts and is fine for thousands of rows. For hundreds of thousands, use the database's bulk path:

- PostgreSQL: Npgsql's binary `COPY` ([section 4](#4-adonet)), on the connection from `db.Database.GetDbConnection()`.
- SQL Server: `SqlBulkCopy` from `Microsoft.Data.SqlClient`.
- Third-party libraries wrap these for EF Core entities. **`EFCore.BulkExtensions`** (version 11.0.0) is dual-licensed: free for companies with less than 1 million USD annual revenue, non-profits and open-source projects, commercial license otherwise. Entity Framework Extensions (ZZZ Projects) is commercial. Check the license before adding either.

---

## 18. Transactions, execution strategies and retries

### Implicit and explicit transactions

Every `SaveChanges` call runs in a transaction by default: either all its statements succeed or none does. When a business operation needs **several** `SaveChanges` calls, raw SQL or `ExecuteUpdate` to be atomic, start a transaction explicitly:

```csharp
// file: transactions.cs
#:package Npgsql.EntityFrameworkCore.PostgreSQL@11.0.0
#:package Testcontainers.PostgreSql@4.17.0
#:property PublishAot=false
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Logging.Abstractions;
using Testcontainers.PostgreSql;

await using var pg = new PostgreSqlBuilder("postgres:18-alpine").WithLogger(NullLogger.Instance).Build();
await pg.StartAsync();
var options = new DbContextOptionsBuilder<ShopDb>().UseNpgsql(pg.GetConnectionString()).Options;
await using (var setup = new ShopDb(options))
{
    await setup.Database.EnsureCreatedAsync();
    setup.Stock.Add(new StockLevel { Sku = "PEN", Quantity = 5 });
    await setup.SaveChangesAsync();
}

await PlaceOrder("ann", 3);   // ok
await PlaceOrder("bob", 3);   // only 2 left: the whole operation rolls back
await using (var db = new ShopDb(options))
{
    Console.WriteLine($"stock={db.Stock.Single().Quantity}, orders={string.Join(",", db.Orders.Select(o => o.Customer))}");
}

async Task PlaceOrder(string customer, int quantity)
{
    await using var db = new ShopDb(options);
    await using var tx = await db.Database.BeginTransactionAsync();
    try
    {
        db.Orders.Add(new Order { Customer = customer, Quantity = quantity });
        await db.SaveChangesAsync();                                     // 1st statement batch, inside tx

        int reserved = await db.Stock                                    // 2nd statement, same tx
            .Where(s => s.Sku == "PEN" && s.Quantity >= quantity)
            .ExecuteUpdateAsync(s => s.SetProperty(x => x.Quantity, x => x.Quantity - quantity));
        if (reserved == 0) throw new InvalidOperationException($"not enough stock for {customer}");

        await tx.CommitAsync();
        Console.WriteLine($"{customer}: committed");
    }
    catch (InvalidOperationException ex)
    {
        await tx.RollbackAsync();                                        // also happens on Dispose without Commit
        Console.WriteLine($"{customer}: rolled back ({ex.Message})");
    }
}

public class Order { public int Id { get; set; } public string Customer { get; set; } = ""; public int Quantity { get; set; } }
public class StockLevel { public int Id { get; set; } public string Sku { get; set; } = ""; public int Quantity { get; set; } }
public class ShopDb(DbContextOptions<ShopDb> o) : DbContext(o)
{
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<StockLevel> Stock => Set<StockLevel>();
}
```

```console
$ dotnet run transactions.cs
ann: committed
bob: rolled back (not enough stock for bob)
stock=2, orders=ann
```

More transaction features:

- **Isolation level**: `BeginTransactionAsync(IsolationLevel.Serializable)`. PostgreSQL's default is Read Committed, like SQL Server's.
- **Savepoints**: when you call `SaveChanges` inside your own transaction, EF Core creates a savepoint first and rolls back to it if the save fails, so your transaction stays usable. You can also create them yourself with `tx.CreateSavepointAsync("before-pay")` and `tx.RollbackToSavepointAsync(...)`.
- **Sharing a transaction** with Dapper or ADO.NET code: `db.Database.GetDbConnection()` and `tx.GetDbTransaction()` ([section 15](#15-raw-sql)), or the other way round, `db.Database.UseTransactionAsync(existingDbTransaction)`.
- **`TransactionScope`** works with EF Core for local transactions, but avoid distributed (two-phase) transactions in cloud systems; use the outbox pattern ([guide 09](09-distributed-systems-and-aspire.md)).

### Connection resiliency: execution strategies

Cloud databases have **transient failures**: a failover, a dropped connection, a throttled request. EF Core can retry automatically with an **execution strategy**:

```csharp
options.UseNpgsql(cs, o => o.EnableRetryOnFailure(maxRetryCount: 5, maxRetryDelay: TimeSpan.FromSeconds(10), errorCodesToAdd: null));
options.UseSqlServer(cs, o => o.EnableRetryOnFailure());   // Azure SQL: UseAzureSql(...) enables it by default
```

The strategy re-runs a whole operation (a query, or a `SaveChanges` with its implicit transaction) when the provider classifies the exception as transient. It cannot know how to replay **your** explicit transaction, so it refuses to run one, unless you wrap the entire unit of work in `strategy.ExecuteAsync(...)`:

```csharp
// file: retries.cs
#:package Npgsql.EntityFrameworkCore.PostgreSQL@11.0.0
#:package Testcontainers.PostgreSql@4.17.0
#:property PublishAot=false
using System.Data.Common;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Diagnostics;
using Microsoft.Extensions.Logging.Abstractions;
using Npgsql;
using Testcontainers.PostgreSql;

await using var pg = new PostgreSqlBuilder("postgres:18-alpine").WithLogger(NullLogger.Instance).Build();
await pg.StartAsync();

var flaky = new FlakyInterceptor();
var options = new DbContextOptionsBuilder<ShopDb>()
    .UseNpgsql(pg.GetConnectionString(), o => o.EnableRetryOnFailure(3, TimeSpan.FromMilliseconds(200), null))
    .AddInterceptors(flaky)
    .Options;

await using (var db = new ShopDb(options)) await db.Database.EnsureCreatedAsync();

// 1. A user transaction under a retrying strategy is rejected
await using (var db = new ShopDb(options))
{
    try
    {
        await using var tx = await db.Database.BeginTransactionAsync();
        db.Orders.Add(new Order { Customer = "zoe" });
        await db.SaveChangesAsync();                  // the check happens here, not at BeginTransaction
        await tx.CommitAsync();
    }
    catch (InvalidOperationException ex)
    {
        Console.WriteLine(ex.Message);
    }
}

// 2. The right way: the whole unit of work is a retriable delegate
await using (var db = new ShopDb(options))
{
    var strategy = db.Database.CreateExecutionStrategy();
    flaky.FailNextCommands = 2;                       // simulate two transient failures
    int attempts = 0;
    await strategy.ExecuteAsync(async () =>
    {
        attempts++;
        db.ChangeTracker.Clear();                     // start each attempt from a clean state
        await using var tx = await db.Database.BeginTransactionAsync();
        db.Orders.Add(new Order { Customer = "ann" });
        await db.SaveChangesAsync();
        await tx.CommitAsync();
    });
    Console.WriteLine($"succeeded after {attempts} attempts; orders in db: {await db.Orders.CountAsync()}");
}

// Throws a transient-looking NpgsqlException for the next N commands.
class FlakyInterceptor : DbCommandInterceptor
{
    public int FailNextCommands;
    public override ValueTask<InterceptionResult<DbDataReader>> ReaderExecutingAsync(
        DbCommand command, CommandEventData eventData, InterceptionResult<DbDataReader> result, CancellationToken ct = default)
    {
        if (FailNextCommands > 0)
        {
            FailNextCommands--;
            throw new NpgsqlException("simulated network failure", new TimeoutException());   // IsTransient == true
        }
        return base.ReaderExecutingAsync(command, eventData, result, ct);
    }
}

public class Order { public int Id { get; set; } public string Customer { get; set; } = ""; }
public class ShopDb(DbContextOptions<ShopDb> o) : DbContext(o) { public DbSet<Order> Orders => Set<Order>(); }
```

```console
$ dotnet run retries.cs
The configured execution strategy 'NpgsqlRetryingExecutionStrategy' does not support user-initiated transactions. Use the execution strategy returned by 'DbContext.Database.CreateExecutionStrategy()' to execute all the operations in the transaction as a retriable unit.
succeeded after 3 attempts; orders in db: 1
```

A retry can execute the operation twice if the failure happened *after* the commit reached the database (the classic "did my commit succeed?" problem). For idempotency-sensitive operations, check in the retried delegate whether the work was already done, or use the `ExecuteInTransactionAsync(operation, verifySucceeded)` overload. In distributed systems, retries are one layer of a bigger resilience story ([guide 09](09-distributed-systems-and-aspire.md) covers Polly and idempotent consumers).

---

## 19. Optimistic concurrency

Two users load the same order, both change it, both save. Without protection, the second save silently overwrites the first ("last writer wins"). EF Core implements **optimistic concurrency**: a **concurrency token** column is included in the `WHERE` clause of every `UPDATE`/`DELETE`. If another transaction changed the row in the meantime, no row matches, EF Core sees "0 rows affected" and throws `DbUpdateConcurrencyException`.

| Database | Token | Mapping |
|---|---|---|
| SQL Server | `rowversion` column, changed by the server on every update | `[Timestamp] public byte[] Version { get; set; }` or `.IsRowVersion()` |
| PostgreSQL | the system column `xmin` (ID of the last transaction that wrote the row) | `[Timestamp] public uint Version { get; set; }` (Npgsql maps a `uint` row version to `xmin`) |
| Any (SQLite, MySQL ...) | an application-managed value, e.g. a `Guid` you change on every save | `[ConcurrencyCheck]` or `.IsConcurrencyToken()` |

```csharp
// file: concurrency.cs
#:package Npgsql.EntityFrameworkCore.PostgreSQL@11.0.0
#:package Testcontainers.PostgreSql@4.17.0
#:property PublishAot=false
using System.ComponentModel.DataAnnotations;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Diagnostics;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Logging.Abstractions;
using Testcontainers.PostgreSql;

await using var pg = new PostgreSqlBuilder("postgres:18-alpine").WithLogger(NullLogger.Instance).Build();
await pg.StartAsync();
var options = new DbContextOptionsBuilder<OrdersDb>().UseNpgsql(pg.GetConnectionString()).Options;

await using (var setup = new OrdersDb(options))
{
    await setup.Database.EnsureCreatedAsync();
    Console.WriteLine(setup.Database.GenerateCreateScript().Trim());
    setup.Orders.Add(new Order { Customer = "ann", Status = "New" });
    await setup.SaveChangesAsync();
}

// Two "users" load the same row in separate contexts
await using var alice = new OrdersDb(options);
await using var bob = new OrdersDb(options);
var a = await alice.Orders.SingleAsync();
var b = await bob.Orders.SingleAsync();
Console.WriteLine($"both loaded version {a.Version == b.Version}");

a.Status = "Paid";
await alice.SaveChangesAsync();                       // succeeds, xmin changes
Console.WriteLine("alice saved Paid");

b.Status = "Cancelled";
try
{
    await bob.SaveChangesAsync();                     // WHERE xmin = <old value> matches 0 rows
}
catch (DbUpdateConcurrencyException ex)
{
    Console.WriteLine($"bob: {ex.GetType().Name}");
    var entry = ex.Entries.Single();
    var dbValues = await entry.GetDatabaseValuesAsync();
    Console.WriteLine($"  bob wanted '{entry.Property("Status").CurrentValue}', database has '{dbValues!["Status"]}'");

    // Strategy chosen here: "client wins" after showing the conflict.
    // Refresh the original values (including the token) from the database, then save again.
    entry.OriginalValues.SetValues(dbValues);
    await bob.SaveChangesAsync();
    Console.WriteLine("  bob retried and saved Cancelled");
}

await using (var check = new OrdersDb(options))
{
    Console.WriteLine($"final: {(await check.Orders.SingleAsync()).Status}");
}

// The UPDATE statement EF Core generates
var sqlOptions = new DbContextOptionsBuilder<OrdersDb>().UseNpgsql(pg.GetConnectionString())
    .LogTo(m => Console.WriteLine(m[(m.IndexOf('\n') + 1)..]), [RelationalEventId.CommandExecuted], LogLevel.Information, DbContextLoggerOptions.None)
    .Options;
await using (var db = new OrdersDb(sqlOptions))
{
    var o = await db.Orders.AsTracking().SingleAsync();
    o.Status = "Shipped";
    await db.SaveChangesAsync();
}

public class Order
{
    public int Id { get; set; }
    public string Customer { get; set; } = "";
    public string Status { get; set; } = "";
    [Timestamp] public uint Version { get; set; }      // mapped to PostgreSQL's xmin
}
public class OrdersDb(DbContextOptions<OrdersDb> o) : DbContext(o) { public DbSet<Order> Orders => Set<Order>(); }
```

```console
$ dotnet run concurrency.cs
CREATE TABLE "Orders" (
    "Id" integer GENERATED BY DEFAULT AS IDENTITY,
    "Customer" text NOT NULL,
    "Status" text NOT NULL,
    CONSTRAINT "PK_Orders" PRIMARY KEY ("Id")
);
both loaded version True
alice saved Paid
bob: DbUpdateConcurrencyException
  bob wanted 'Cancelled', database has 'Paid'
  bob retried and saved Cancelled
final: Cancelled
SELECT o."Id", o."Customer", o."Status", o.xmin
FROM "Orders" AS o
LIMIT 2
UPDATE "Orders" SET "Status" = @p0
WHERE "Id" = @p1 AND xmin = @p2
RETURNING xmin;
```

`xmin` is a system column, so the table has no extra column. The `UPDATE` includes `WHERE "Id" = @p1 AND xmin = @p2` and reads the new `xmin` back with `RETURNING`.

How to resolve a conflict is a **business decision**:

| Strategy | Code | When |
|---|---|---|
| **Fail** and tell the user | Catch, return HTTP 409 Conflict / 412 Precondition Failed | Most user-facing edits |
| **Database wins** | `await entry.ReloadAsync()` and discard local changes | Background jobs where the latest data matters |
| **Client wins** | `entry.OriginalValues.SetValues(await entry.GetDatabaseValuesAsync())`, save again | When this change must be applied anyway |
| **Merge** | Compare `OriginalValues`, `CurrentValues` and database values property by property | Rich editing UIs |

In HTTP APIs, send the token to the client (for example as an `ETag` header) and back in `If-Match`, so the conflict check spans the whole edit, not just the request ([guide 07](07-aspnet-core.md)). Set the token's original value from the request with `db.Entry(order).Property(o => o.Version).OriginalValue = versionFromClient;`.

---

## 20. Interceptors and events

**Interceptors** let you observe, change or suppress EF Core operations: commands, connections, transactions, `SaveChanges`, and materialization of entities. They are the EF Core counterpart of Hibernate interceptors and entity listeners. Register them with `AddInterceptors(...)`.

| Interface / base class | Hooks | Typical use |
|---|---|---|
| `SaveChangesInterceptor` | `SavingChanges`, `SavedChanges`, `SaveChangesFailed` | Audit fields, soft delete, domain events, outbox |
| `DbCommandInterceptor` | `ReaderExecuting`, `CommandCreated`, `NonQueryExecuted` ... | Logging slow queries, adding hints, counting queries, simulating failures |
| `DbConnectionInterceptor` | `ConnectionOpening`, `ConnectionOpened` ... | Setting session variables, access tokens (Azure AD) |
| `DbTransactionInterceptor` | `TransactionStarting`, `TransactionCommitted` ... | Diagnostics |
| `IMaterializationInterceptor` | `InitializedInstance` ... | Injecting services into entities, post-load logic |
| `IQueryExpressionInterceptor` | `QueryCompilationStarting` | Rewriting LINQ expression trees |

```csharp
// file: interceptors.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using System.Data.Common;
using System.Diagnostics;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Diagnostics;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();

var clock = new FixedClock(new DateTimeOffset(2026, 12, 8, 10, 0, 0, TimeSpan.Zero));
var options = new DbContextOptionsBuilder<OrdersDb>()
    .UseSqlite(connection)
    .AddInterceptors(new AuditInterceptor(clock), new SlowQueryInterceptor(TimeSpan.Zero))   // threshold 0: log everything
    .Options;

using (var db = new OrdersDb(options))
{
    db.Database.EnsureCreated();
    var order = new Order { Customer = "ann" };
    db.Orders.Add(order);
    db.SaveChanges();
    Console.WriteLine($"created {order.CreatedAt:HH:mm}, updated {order.UpdatedAt:HH:mm}");

    clock.Advance(TimeSpan.FromMinutes(30));
    order.Customer = "ann b.";
    db.SaveChanges();
    Console.WriteLine($"created {order.CreatedAt:HH:mm}, updated {order.UpdatedAt:HH:mm}");

    _ = db.Orders.TagWith("orders-by-customer").Where(o => o.Customer.StartsWith("ann")).ToList();
}

public interface IAudited
{
    DateTimeOffset CreatedAt { get; set; }
    DateTimeOffset UpdatedAt { get; set; }
}

public class Order : IAudited
{
    public int Id { get; set; }
    public string Customer { get; set; } = "";
    public DateTimeOffset CreatedAt { get; set; }
    public DateTimeOffset UpdatedAt { get; set; }
}

// Sets audit timestamps on every save, for every IAudited entity.
public class AuditInterceptor(TimeProvider clock) : SaveChangesInterceptor
{
    public override InterceptionResult<int> SavingChanges(DbContextEventData eventData, InterceptionResult<int> result)
    {
        Stamp(eventData.Context!);
        return result;
    }

    public override ValueTask<InterceptionResult<int>> SavingChangesAsync(DbContextEventData eventData, InterceptionResult<int> result, CancellationToken ct = default)
    {
        Stamp(eventData.Context!);
        return ValueTask.FromResult(result);
    }

    void Stamp(DbContext db)
    {
        var now = clock.GetUtcNow();
        foreach (var e in db.ChangeTracker.Entries<IAudited>())
        {
            if (e.State == EntityState.Added) e.Entity.CreatedAt = now;
            if (e.State is EntityState.Added or EntityState.Modified) e.Entity.UpdatedAt = now;
        }
    }
}

// Logs queries slower than a threshold, with the tag first line.
public class SlowQueryInterceptor(TimeSpan threshold) : DbCommandInterceptor
{
    public override DbDataReader ReaderExecuted(DbCommand command, CommandExecutedEventData eventData, DbDataReader result)
    {
        if (eventData.Duration >= threshold && command.CommandText.StartsWith("--"))
            Console.WriteLine($"query tagged '{command.CommandText.Split('\n')[0][3..]}' ran with {command.Parameters.Count} parameter(s)");
        return result;
    }
}

public class FixedClock(DateTimeOffset start) : TimeProvider
{
    DateTimeOffset now = start;
    public override DateTimeOffset GetUtcNow() => now;
    public void Advance(TimeSpan by) => now += by;
}

public class OrdersDb(DbContextOptions<OrdersDb> o) : DbContext(o) { public DbSet<Order> Orders => Set<Order>(); }
```

```console
$ dotnet run interceptors.cs
created 10:00, updated 10:00
created 10:00, updated 10:30
query tagged 'orders-by-customer' ran with 0 parameter(s)
```

Override both the sync and the async method of an interceptor: `SaveChanges()` calls the sync hook and `SaveChangesAsync()` calls only the async one. In tests, `Microsoft.Extensions.TimeProvider.Testing`'s `FakeTimeProvider` replaces the hand-written `FixedClock` ([guide 05](05-testing.md)).

With dependency injection, register the interceptor as a service and resolve it when configuring the context:

```csharp
builder.Services.AddSingleton(TimeProvider.System);
builder.Services.AddSingleton<AuditInterceptor>();
builder.Services.AddDbContext<OrdersDb>((sp, o) => o
    .UseNpgsql(builder.Configuration.GetConnectionString("orders"))
    .AddInterceptors(sp.GetRequiredService<AuditInterceptor>()));
```

Interceptors added this way are part of the options, which are cached; keep them stateless (or thread-safe), because one instance serves all contexts.

For simple cases, **events** are an alternative: `db.SavingChanges += (sender, args) => ...`, `db.ChangeTracker.Tracked += ...`, `db.ChangeTracker.StateChanged += ...`. They are per context instance, so they suit code that lives inside the `DbContext` class (subscribe in the constructor).

---

## 21. Global query filters: soft delete and multi-tenancy

A **global query filter** is a `Where` predicate attached to an entity type in the model; EF Core adds it to every query for that type, including `Include`s and navigations. The classic uses are **soft delete** (rows are flagged instead of deleted) and **multi-tenancy** (each tenant sees only its rows).

Before EF Core 10 an entity type could have only one filter, and `IgnoreQueryFilters()` switched off all of them. EF Core 10 added **named filters**, so you can have several and disable them one by one:

```csharp
// file: query-filters.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Diagnostics;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
DbContextOptions<OrdersDb> Options() => new DbContextOptionsBuilder<OrdersDb>()
    .UseSqlite(connection).AddInterceptors(new SoftDeleteInterceptor()).Options;

using (var setup = new OrdersDb(Options(), new TenantContext("acme")))
{
    setup.Database.EnsureCreated();
    setup.Orders.AddRange(
        new Order { TenantId = "acme", Customer = "ann" },
        new Order { TenantId = "acme", Customer = "bob" },
        new Order { TenantId = "globex", Customer = "cid" });
    setup.SaveChanges();
}

using (var db = new OrdersDb(Options(), new TenantContext("acme")))
{
    var bob = db.Orders.Single(o => o.Customer == "bob");
    db.Orders.Remove(bob);          // the interceptor turns this DELETE into an UPDATE
    db.SaveChanges();

    Console.WriteLine("default:         " + string.Join(",", db.Orders.Select(o => o.Customer)));
    Console.WriteLine("with deleted:    " + string.Join(",", db.Orders.IgnoreQueryFilters([OrdersDb.SoftDelete]).Select(o => o.Customer).Order()));
    Console.WriteLine("all tenants:     " + string.Join(",", db.Orders.IgnoreQueryFilters([OrdersDb.Tenant]).Select(o => o.Customer).Order()));
    Console.WriteLine("no filters:      " + string.Join(",", db.Orders.IgnoreQueryFilters().Select(o => o.Customer).Order()));
    Console.WriteLine(db.Orders.Where(o => o.Customer != "x").ToQueryString());
}

using (var db = new OrdersDb(Options(), new TenantContext("globex")))
{
    Console.WriteLine("tenant globex:   " + string.Join(",", db.Orders.Select(o => o.Customer)));
}

public record TenantContext(string TenantId);   // in a web app: resolved per request from the token or host name

public class Order
{
    public int Id { get; set; }
    public string TenantId { get; set; } = "";
    public string Customer { get; set; } = "";
    public bool IsDeleted { get; set; }
}

public class OrdersDb(DbContextOptions<OrdersDb> options, TenantContext tenant) : DbContext(options)
{
    public const string SoftDelete = "SoftDelete";
    public const string Tenant = "Tenant";

    public DbSet<Order> Orders => Set<Order>();
    string CurrentTenant => tenant.TenantId;   // read per query: the filter references the context instance

    protected override void OnModelCreating(ModelBuilder b)
    {
        b.Entity<Order>()
            .HasQueryFilter(SoftDelete, o => !o.IsDeleted)
            .HasQueryFilter(Tenant, o => o.TenantId == CurrentTenant);
        b.Entity<Order>().HasIndex(o => new { o.TenantId, o.IsDeleted });
    }
}

public class SoftDeleteInterceptor : SaveChangesInterceptor
{
    public override InterceptionResult<int> SavingChanges(DbContextEventData eventData, InterceptionResult<int> result)
    {
        foreach (var e in eventData.Context!.ChangeTracker.Entries<Order>().Where(e => e.State == EntityState.Deleted))
        {
            e.State = EntityState.Modified;
            e.Entity.IsDeleted = true;
        }
        return result;
    }
}
```

```console
$ dotnet run query-filters.cs
default:         ann
with deleted:    ann,bob
all tenants:     ann,cid
no filters:      ann,bob,cid
.param set @ef_filter__CurrentTenant 'acme'

SELECT "o"."Id", "o"."Customer", "o"."IsDeleted", "o"."TenantId"
FROM "Orders" AS "o"
WHERE NOT ("o"."IsDeleted") AND "o"."TenantId" = @ef_filter__CurrentTenant AND "o"."Customer" <> 'x'
tenant globex:   cid
```

How the tenant filter works: the lambda references `CurrentTenant`, a member of the **context instance**. EF Core recognizes that and turns it into a parameter (`@ef_filter__CurrentTenant`) that is evaluated for each query, so one cached model serves all tenants. A filter that captured a local variable or a static field would freeze the first value into the model, which is a serious multi-tenant data leak. Always read tenant information through the context.

Caveats:

- Filters also apply to **required navigations**: if a filtered-out principal is referenced by a dependent you query with `Include`, the dependent can disappear from results. EF Core logs a warning for this setup; make such navigations optional or filter both sides consistently.
- `ExecuteUpdate`/`ExecuteDelete` respect filters (good), but **raw SQL does not** (you must add the conditions yourself).
- Soft delete and unique indexes conflict: add `IsDeleted` to the index filter (`HasFilter("\"IsDeleted\" = false")`) so a deleted row does not block a new one with the same key.
- For strict tenant isolation, combine filters with database-level row-level security (PostgreSQL `CREATE POLICY`); a forgotten `IgnoreQueryFilters()` is then not a breach.

---

## 22. Seeding

There are two ways to put initial data into the database:

| | `UseSeeding` / `UseAsyncSeeding` (EF Core 9+) | `HasData` (model seed data) |
|---|---|---|
| Where | Options (`OnConfiguring` or `AddDbContext`) | `OnModelCreating` |
| Runs | During `EnsureCreated()` and `Migrate()`, every time, after the schema is ready (and inside the migration lock) | As `INSERT`/`UPDATE`/`DELETE` statements **inside migrations** |
| Logic | Any C# code: check for existing rows, read files, call services | Static values only; keys must be given explicitly |
| Best for | Development/test data, reference data that needs logic | Small, fixed reference data (countries, statuses) that should be versioned with the schema |

Microsoft's recommendation since EF Core 9 is `UseSeeding` for most cases. Implement **both** the sync and the async callback, because tools (like `dotnet ef database update`) use the sync path:

```csharp
// file: seeding.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:property PublishAot=false
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
var options = new DbContextOptionsBuilder<ShopDb>()
    .UseSqlite(connection)
    .UseSeeding((db, _) =>
    {
        if (!db.Set<Product>().Any())                  // idempotent: runs on every EnsureCreated/Migrate
        {
            db.Set<Product>().AddRange(new Product { Sku = "PEN", CountryCode = "IT" }, new Product { Sku = "INK", CountryCode = "DE" });
            db.SaveChanges();
            Console.WriteLine("seeded products (sync)");
        }
    })
    .UseAsyncSeeding(async (db, _, ct) =>
    {
        if (!await db.Set<Product>().AnyAsync(ct))
        {
            db.Set<Product>().AddRange(new Product { Sku = "PEN", CountryCode = "IT" }, new Product { Sku = "INK", CountryCode = "DE" });
            await db.SaveChangesAsync(ct);
            Console.WriteLine("seeded products (async)");
        }
    })
    .Options;

using (var db = new ShopDb(options))
{
    await db.Database.EnsureCreatedAsync();             // creates schema, inserts HasData rows, then calls UseAsyncSeeding
    Console.WriteLine($"countries: {string.Join(",", db.Countries.OrderBy(c => c.Code).Select(c => c.Code))}");
    Console.WriteLine($"products: {string.Join(",", db.Products.OrderBy(p => p.Sku).Select(p => p.Sku))}");
}

public class Country { public string Code { get; set; } = ""; public string Name { get; set; } = ""; }
public class Product { public int Id { get; set; } public string Sku { get; set; } = ""; public string CountryCode { get; set; } = ""; }

public class ShopDb(DbContextOptions<ShopDb> o) : DbContext(o)
{
    public DbSet<Country> Countries => Set<Country>();
    public DbSet<Product> Products => Set<Product>();
    protected override void OnModelCreating(ModelBuilder b)
    {
        b.Entity<Country>().HasKey(c => c.Code);
        b.Entity<Country>().HasData(                     // part of the model: becomes migration code
            new Country { Code = "DE", Name = "Germany" },
            new Country { Code = "IT", Name = "Italy" });
    }
}
```

```console
$ dotnet run seeding.cs
seeded products (async)
countries: DE,IT
products: INK,PEN
```

`HasData` rows are compared by key between migrations: change a value and the next migration contains an `UpdateData` call; remove a row and it contains `DeleteData`. That is why the keys must be fixed values, never generated.

---

## 23. Performance

Most EF Core performance problems are not EF Core overhead; they are **too many queries**, **too much data** or **missing indexes**. Look at the SQL first ([section 6](#6-ef-core-fundamentals-dbcontext-providers-and-lifetime)), then at the database's query plan (`EXPLAIN ANALYZE` on PostgreSQL).

### The N+1 problem

The most common performance bug in any ORM: you load N parents with one query, then touch a navigation on each, and lazy loading (or a loop of explicit loads) sends one more query per parent. The example counts executed commands with a small interceptor:

```csharp
// file: n-plus-one.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:package Microsoft.EntityFrameworkCore.Proxies@11.0.0
#:property PublishAot=false
using System.Data.Common;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Diagnostics;

using var connection = new SqliteConnection("Data Source=:memory:");
connection.Open();
var counter = new CommandCounter();
var options = new DbContextOptionsBuilder<OrdersDb>()
    .UseSqlite(connection)
    .UseLazyLoadingProxies()                         // navigations load themselves on first access
    .AddInterceptors(counter)
    .Options;

using (var db = new OrdersDb(options))
{
    db.Database.EnsureCreated();
    for (int i = 0; i < 50; i++)
        db.Orders.Add(new Order { Customer = $"c{i}", Items = { new() { Sku = "PEN", Quantity = 1 }, new() { Sku = "INK", Quantity = 2 } } });
    db.SaveChanges();
}

Measure("lazy loading in a loop", db =>
{
    int total = 0;
    foreach (var order in db.Orders.ToList())        // 1 query
        total += order.Items.Sum(i => i.Quantity);   // + 1 query per order
    return total;
});

Measure("Include", db => db.Orders.Include(o => o.Items).ToList().SelectMany(o => o.Items).Sum(i => i.Quantity));

Measure("projection", db => db.Orders.Select(o => o.Items.Sum(i => i.Quantity)).ToList().Sum());

Measure("aggregate in SQL", db => db.Set<OrderItem>().Sum(i => i.Quantity));

void Measure(string name, Func<OrdersDb, int> work)
{
    using var db = new OrdersDb(options);
    counter.Count = 0;
    int result = work(db);
    Console.WriteLine($"{name,-24} result={result}  commands={counter.Count}");
}

class CommandCounter : DbCommandInterceptor
{
    public int Count;
    public override DbDataReader ReaderExecuted(DbCommand c, CommandExecutedEventData e, DbDataReader r) { Count++; return r; }
    public override object? ScalarExecuted(DbCommand c, CommandExecutedEventData e, object? r) { Count++; return r; }
}

public class Order
{
    public int Id { get; set; }
    public string Customer { get; set; } = "";
    public virtual List<OrderItem> Items { get; } = [];   // virtual: required by the proxies
}
public class OrderItem { public int Id { get; set; } public int OrderId { get; set; } public string Sku { get; set; } = ""; public int Quantity { get; set; } }
public class OrdersDb(DbContextOptions<OrdersDb> o) : DbContext(o) { public DbSet<Order> Orders => Set<Order>(); }
```

```console
$ dotnet run n-plus-one.cs
lazy loading in a loop   result=150  commands=51
Include                  result=150  commands=1
projection               result=150  commands=1
aggregate in SQL         result=150  commands=1
```

51 queries instead of 1, and with a network database each one costs a round trip. Lazy loading makes N+1 invisible in the code, which is why it is off by default in EF Core and why many teams never enable it. If you do use it, `ConfigureWarnings(w => w.Throw(CoreEventId.LazyLoadOnDisposedContextWarning))` and query counting in tests help catch problems.

### DbContext pooling

Creating a `DbContext` is cheap, but not free: in high-throughput services the setup of a few hundred objects per request shows up in profiles. **Pooling** keeps disposed contexts and resets them for reuse:

```csharp
// file: pooling.cs
#:package Microsoft.EntityFrameworkCore.Sqlite@11.0.0
#:package Microsoft.Extensions.DependencyInjection@11.0.0
#:property PublishAot=false
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Infrastructure;   // PooledDbContextFactory
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddDbContextPool<ShopDb>(o => o.UseSqlite("Data Source=pool-demo.db"), poolSize: 128);
using var provider = services.BuildServiceProvider();

ShopDb first, second;
using (var scope = provider.CreateScope())
{
    first = scope.ServiceProvider.GetRequiredService<ShopDb>();
    first.Database.EnsureDeleted();
    first.Database.EnsureCreated();
    first.Products.Add(new Product { Sku = "PEN" });   // tracked, never saved
    Console.WriteLine($"scope 1: tracked entries = {first.ChangeTracker.Entries().Count()}");
}   // scope disposed -> context returned to the pool and reset

using (var scope = provider.CreateScope())
{
    second = scope.ServiceProvider.GetRequiredService<ShopDb>();
    Console.WriteLine($"scope 2: same instance = {ReferenceEquals(first, second)}, tracked entries = {second.ChangeTracker.Entries().Count()}");
}

// Without DI: a pooled factory
var options = new DbContextOptionsBuilder<ShopDb>().UseSqlite("Data Source=pool-demo.db").Options;
var factory = new PooledDbContextFactory<ShopDb>(options);
await using (var db = factory.CreateDbContext()) Console.WriteLine($"factory: {await db.Products.CountAsync()} products");

class Product { public int Id { get; set; } public string Sku { get; set; } = ""; }
class ShopDb(DbContextOptions<ShopDb> o) : DbContext(o) { public DbSet<Product> Products => Set<Product>(); }
```

```console
$ dotnet run pooling.cs
scope 1: tracked entries = 1
scope 2: same instance = True, tracked entries = 0
factory: 0 products
```

`poolSize` is the maximum number of contexts kept (default 1024); beyond it, contexts are created and disposed normally. The constraint: a pooled context is created once and reused, so its constructor may take **only** `DbContextOptions` (no scoped services injected), and you must not keep per-request state in fields. For per-request values like the tenant ID ([section 21](#21-global-query-filters-soft-delete-and-multi-tenancy)), set a property after resolving the context, or use a custom factory that sets it; the EF Core docs show both patterns.

### Compiled models

For large models (hundreds of entity types), building the model at startup can take seconds. `dotnet ef dbcontext optimize` generates C# code for the model, which loads much faster. Here it runs on the project from [section 13](#13-migrations):

```console
$ cd migrations-demo
$ dotnet ef dbcontext optimize --output-dir CompiledModels --namespace Orders.Data.CompiledModels
Build started...
Build succeeded.
Successfully generated a compiled model, it will be discovered automatically, but you can also call 'options.UseModel(Orders.Data.CompiledModels.OrdersDbModel.Instance)'. Run this command again when the model is modified.
<any>/migrations-demo/CompiledModels/OrdersDbAssemblyAttributes.cs
<any>/migrations-demo/CompiledModels/OrdersDbModel.cs
<any>/migrations-demo/CompiledModels/OrdersDbModelBuilder.cs
<any>/migrations-demo/CompiledModels/OrderEntityType.cs
<any>/migrations-demo/CompiledModels/OrderItemEntityType.cs
$ ls CompiledModels
OrderEntityType.cs
OrderItemEntityType.cs
OrdersDbAssemblyAttributes.cs
OrdersDbModel.cs
OrdersDbModelBuilder.cs
```

As the tool says, the compiled model "will be discovered automatically": the generated `OrdersDbAssemblyAttributes.cs` registers it for the context, and you can still pass it explicitly with `options.UseModel(Orders.Data.CompiledModels.OrdersDbModel.Instance)`. The documented limitations: global query filters are not supported, value converters must not reference private methods, custom `IModelCacheKeyFactory` implementations are not supported, and you must regenerate the model after every model change (put the command in the build, or let the `Microsoft.EntityFrameworkCore.Tasks` package do it during build/publish). For small models like this one the gain is negligible; measure before adopting it.

**Precompiled queries and Native AOT** (`dotnet ef dbcontext optimize --precompile-queries --nativeaot`) go one step further and generate code for every LINQ query, so that EF Core can run without runtime code generation. The EF Core docs still label this **"highly experimental, not yet suited for production use"** in EF Core 10 and 11.

### Performance checklist

| Problem | Fix |
|---|---|
| N+1 queries | `Include`, projections, or aggregate in SQL; never lazy-load in loops |
| Loading whole entities to show three columns | Project with `Select` into a DTO |
| Tracking overhead on read paths | `AsNoTracking()` or no-tracking by default |
| Cartesian explosion with several `Include`s | `AsSplitQuery()` or separate queries |
| Updating/deleting many rows one by one | `ExecuteUpdateAsync` / `ExecuteDeleteAsync` |
| Inserting very many rows | `AddRange` (batched), or `COPY`/`SqlBulkCopy` for huge loads |
| Deep `Skip` pages | Keyset pagination |
| Missing indexes on filter/sort columns | `HasIndex(...)`; check `EXPLAIN` |
| Many short-lived contexts at high request rates | `AddDbContextPool` |
| Slow startup with a big model | Compiled model |
| Hot query called thousands of times per second | `EF.CompileAsyncQuery` |
| Sync I/O blocking threads | Always use the `...Async` methods in servers |
| Huge result sets loaded into memory | Stream with `AsAsyncEnumerable()` |
| Client-side evaluation of filters | Rewrite with translatable expressions; read the SQL |

---

## 24. Putting it together: the orders service

This example combines the pieces into a small HTTP service on PostgreSQL: a context with configuration, an encapsulated `Order` aggregate, an `OrderService`, DTO projections, keyset pagination, and optimistic concurrency exposed through HTTP `ETag`/`If-Match` headers. Minimal APIs are covered in [guide 07](07-aspnet-core.md); here they are only the transport. To keep the example self-contained, the program starts its own PostgreSQL container with Testcontainers; a real service gets its connection string from configuration ([guide 06](06-hosting-di-config-logging.md)) or from Aspire ([guide 09](09-distributed-systems-and-aspire.md)).

```csharp
// file: orders-api.cs
#:sdk Microsoft.NET.Sdk.Web
#:package Npgsql.EntityFrameworkCore.PostgreSQL@11.0.0
#:package Testcontainers.PostgreSql@4.17.0
#:property PublishAot=false
using System.Text.Json.Serialization;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Logging.Abstractions;
using Orders;
using Testcontainers.PostgreSql;

await using var pg = new PostgreSqlBuilder("postgres:18-alpine").WithLogger(NullLogger.Instance).Build();
await pg.StartAsync();

var builder = WebApplication.CreateBuilder(args);
builder.WebHost.UseUrls("http://127.0.0.1:50800");
builder.Logging.SetMinimumLevel(LogLevel.Warning);
builder.Services.AddDbContextPool<OrdersDb>(o => o
    .UseNpgsql(pg.GetConnectionString(), npgsql => npgsql.EnableRetryOnFailure())
    .UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking));    // read paths are the majority
builder.Services.AddSingleton(TimeProvider.System);
builder.Services.AddScoped<OrderService>();
builder.Services.ConfigureHttpJsonOptions(o => o.SerializerOptions.Converters.Add(new JsonStringEnumConverter()));

var app = builder.Build();
await using (var scope = app.Services.CreateAsyncScope())
    await scope.ServiceProvider.GetRequiredService<OrdersDb>().Database.EnsureCreatedAsync();   // demo only: use migrations

app.MapPost("/orders", async (CreateOrderRequest request, OrderService orders, CancellationToken ct) =>
{
    var created = await orders.PlaceAsync(request, ct);
    return Results.Created($"/orders/{created.Id}", created);
});

app.MapGet("/orders/{id:guid}", async (Guid id, OrdersDb db, HttpContext http, CancellationToken ct) =>
{
    var found = await db.Orders.Where(o => o.Id == id)
        .Select(o => new { Response = new OrderResponse(o.Id, o.CustomerId, o.Status, o.Total, o.CreatedAt), o.Version })   // projection: only these columns
        .SingleOrDefaultAsync(ct);
    if (found is null) return Results.NotFound();
    http.Response.Headers.ETag = $"\"{found.Version}\"";
    return Results.Ok(found.Response);
});

app.MapPost("/orders/{id:guid}/pay", async (Guid id, [FromHeader(Name = "If-Match")] string? ifMatch, OrderService orders, CancellationToken ct) =>
    await orders.PayAsync(id, ifMatch, ct) switch
    {
        PayResult.Paid => Results.NoContent(),
        PayResult.NotFound => Results.NotFound(),
        PayResult.Conflict => Results.Problem(statusCode: 412, title: "The order was changed by someone else"),
        _ => Results.Problem(statusCode: 409, title: "Order cannot be paid in its current state"),
    });

app.MapGet("/customers/{customerId:guid}/orders", async (Guid customerId, Guid? after, OrdersDb db, CancellationToken ct) =>
{
    var query = db.Orders.Where(o => o.CustomerId == customerId);
    if (after is { } cursor) query = query.Where(o => o.Id.CompareTo(cursor) > 0);   // UUIDv7 ids are time-ordered
    var page = await query.OrderBy(o => o.Id).Take(2)
        .Select(o => new OrderResponse(o.Id, o.CustomerId, o.Status, o.Total, o.CreatedAt)).ToListAsync(ct);
    return Results.Ok(new { items = page, next = page.Count == 2 ? page[^1].Id : (Guid?)null });
});

app.Run();

namespace Orders
{
    public enum OrderStatus { New, Paid, Shipped, Cancelled }
    public enum PayResult { Paid, NotFound, Conflict, InvalidState }

    public record CreateOrderRequest(Guid CustomerId, List<OrderItemRequest> Items);
    public record OrderItemRequest(string Sku, int Quantity, decimal UnitPrice);
    public record OrderResponse(Guid Id, Guid CustomerId, OrderStatus Status, decimal Total, DateTimeOffset CreatedAt);

    public class Order
    {
        private readonly List<OrderItem> _items = [];
        private Order() { }

        public Guid Id { get; private set; }
        public Guid CustomerId { get; private set; }
        public OrderStatus Status { get; private set; }
        public DateTimeOffset CreatedAt { get; private set; }
        public decimal Total { get; private set; }               // stored, so queries can filter and sort on it
        public uint Version { get; private set; }                 // xmin concurrency token
        public IReadOnlyList<OrderItem> Items => _items;

        public static Order Create(Guid customerId, IEnumerable<OrderItemRequest> items, DateTimeOffset now)
        {
            var order = new Order { Id = Guid.CreateVersion7(now), CustomerId = customerId, CreatedAt = now };
            foreach (var i in items)
            {
                if (i.Quantity <= 0) throw new ArgumentException($"Quantity must be positive for {i.Sku}");
                order._items.Add(new OrderItem { Sku = i.Sku, Quantity = i.Quantity, UnitPrice = i.UnitPrice });
            }
            order.Total = order._items.Sum(i => i.Quantity * i.UnitPrice);
            return order;
        }

        public bool Pay()
        {
            if (Status != OrderStatus.New) return false;
            Status = OrderStatus.Paid;
            return true;
        }

        public OrderResponse ToResponse() => new(Id, CustomerId, Status, Total, CreatedAt);
    }

    public class OrderItem
    {
        public int Id { get; set; }
        public string Sku { get; set; } = "";
        public int Quantity { get; set; }
        public decimal UnitPrice { get; set; }
    }

    public class OrdersDb(DbContextOptions<OrdersDb> options) : DbContext(options)
    {
        public DbSet<Order> Orders => Set<Order>();

        protected override void OnModelCreating(ModelBuilder b)
        {
            b.Entity<Order>(e =>
            {
                e.Property(o => o.Status).HasConversion<string>().HasMaxLength(16);
                e.Property(o => o.Total).HasPrecision(12, 2);
                e.Property(o => o.Version).IsRowVersion();          // Npgsql: maps uint row version to xmin
                e.HasIndex(o => new { o.CustomerId, o.Id });
                e.HasMany(o => o.Items).WithOne().HasForeignKey("OrderId");   // shadow FK, no navigation back
            });
            b.Entity<OrderItem>().Property(i => i.UnitPrice).HasPrecision(10, 2);
            b.Entity<OrderItem>().Property(i => i.Sku).HasMaxLength(32);
        }
    }

    public class OrderService(OrdersDb db, TimeProvider clock, ILogger<OrderService> log)
    {
        public async Task<OrderResponse> PlaceAsync(CreateOrderRequest request, CancellationToken ct)
        {
            var order = Order.Create(request.CustomerId, request.Items, clock.GetUtcNow());
            db.Orders.Add(order);
            await db.SaveChangesAsync(ct);
            log.LogInformation("Order {OrderId} placed, total {Total}", order.Id, order.Total);
            return order.ToResponse();
        }

        public async Task<PayResult> PayAsync(Guid id, string? ifMatch, CancellationToken ct)
        {
            var order = await db.Orders.AsTracking().SingleOrDefaultAsync(o => o.Id == id, ct);
            if (order is null) return PayResult.NotFound;
            if (ifMatch is not null && uint.TryParse(ifMatch.Trim('"'), out var expected))
                db.Entry(order).Property(o => o.Version).OriginalValue = expected;   // check against the client's version
            if (!order.Pay()) return PayResult.InvalidState;
            try
            {
                await db.SaveChangesAsync(ct);
                return PayResult.Paid;
            }
            catch (DbUpdateConcurrencyException)
            {
                return PayResult.Conflict;
            }
        }
    }
}
```

```console
$ dotnet run orders-api.cs &
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:50800/customers/11111111-1111-1111-1111-111111111111/orders
200
$ curl -s -X POST http://127.0.0.1:50800/orders -H 'Content-Type: application/json' -d '{"customerId":"11111111-1111-1111-1111-111111111111","items":[{"sku":"PEN","quantity":2,"unitPrice":1.50},{"sku":"INK","quantity":1,"unitPrice":7.00}]}' | tee order.json | jq -c '{status, total}'
{"status":"New","total":10.00}
$ curl -s -i http://127.0.0.1:50800/orders/$(jq -r .id order.json) | grep -iE '^(HTTP|etag)' | sed 's/"[0-9]*"/"<xmin>"/'
HTTP/1.1 200 OK
ETag: "<xmin>"
$ curl -s -o /dev/null -w '%{http_code}\n' -X POST -H 'If-Match: "1"' http://127.0.0.1:50800/orders/$(jq -r .id order.json)/pay
412
$ ETAG=$(curl -s -i http://127.0.0.1:50800/orders/$(jq -r .id order.json) | grep -i '^etag' | cut -d' ' -f2 | tr -d '\r'); curl -s -o /dev/null -w '%{http_code}\n' -X POST -H "If-Match: $ETAG" http://127.0.0.1:50800/orders/$(jq -r .id order.json)/pay
204
$ curl -s -X POST -H 'Content-Type: application/json' -w '\n' http://127.0.0.1:50800/orders/$(jq -r .id order.json)/pay
{"type":"https://tools.ietf.org/html/rfc9110#section-15.5.10","title":"Order cannot be paid in its current state","status":409}
$ for i in 1 2; do curl -s -o /dev/null -X POST http://127.0.0.1:50800/orders -H 'Content-Type: application/json' -d '{"customerId":"11111111-1111-1111-1111-111111111111","items":[{"sku":"PAD","quantity":1,"unitPrice":4}]}'; done
$ curl -s http://127.0.0.1:50800/customers/11111111-1111-1111-1111-111111111111/orders | jq -c '[.items[] | {status, total}], (.next != null)'
[{"status":"Paid","total":10.00},{"status":"New","total":4.00}]
true
$ curl -s "http://127.0.0.1:50800/customers/11111111-1111-1111-1111-111111111111/orders?after=$(curl -s http://127.0.0.1:50800/customers/11111111-1111-1111-1111-111111111111/orders | jq -r .next)" | jq -c '[.items[] | {status, total}], .next'
[{"status":"New","total":4.00}]
null
```

What the session shows:

1. `POST /orders` created the order; the response is the `OrderResponse` record with the enum serialized as a string.
2. `GET` returns the order and the current `xmin` as an `ETag`.
3. Paying with a stale `If-Match` value returns **412 Precondition Failed**: the `UPDATE ... WHERE xmin = 1` matched no row.
4. Paying with the current `ETag` succeeds (**204**).
5. Paying again fails the domain rule (**409** with a `ProblemDetails` body, [guide 07](07-aspnet-core.md)).
6. Keyset pagination over time-ordered UUIDv7 keys returns pages of two and a cursor for the next page. Version 7 UUIDs are ordered by their millisecond timestamp; two IDs created in the same millisecond are ordered by their random part, so the order is stable and unique, but not necessarily the creation order. If exact creation order matters, page on `(CreatedAt, Id)` as in [section 14](#14-querying).

---

## 25. Testing, repositories and architecture

### Testing data access

[Guide 05](05-testing.md) covers testing in depth; the short version for EF Core:

| Approach | Fidelity | Speed | Recommendation |
|---|---|---|---|
| **Real database in a container** (Testcontainers, Aspire testing) | Same SQL, constraints, transactions and concurrency as production | Seconds to start, then fast; reuse the container across tests and reset data with transactions or Respawn | **Default for repository/query/integration tests** |
| **SQLite in memory** | Different SQL dialect: no `decimal`, different case sensitivity, no `xmin`, different JSON functions | Very fast | Acceptable for simple logic when PostgreSQL behavior does not matter |
| **EF Core InMemory provider** (`UseInMemoryDatabase`) | Not relational: no SQL, no transactions, no constraints, LINQ evaluated in memory | Fast | **Avoid**; the EF Core team itself recommends against it for testing |
| **Mocking `DbSet`/`DbContext`** | Tests your mocks, not your queries | Fast | Avoid; test business logic without EF Core instead |

Several examples in this guide already show behavior that only a real database reproduces: `decimal` comparisons via `ef_compare` on SQLite, concurrency detection that only fires when calls overlap on a real network database, `xmin` tokens, JSON operators.

### Repository and unit of work: do you need them?

`DbContext` already *is* a unit of work (it tracks changes and commits them together), and `DbSet<T>` already *is* a repository (a collection-like interface over a table). Wrapping them in generic `IRepository<T>` and `IUnitOfWork` interfaces is a habit carried over from older ORMs and from Java/Spring Data, and the debate is real:

- **Against a generic repository**: it hides EF Core features (`Include`, projections, `AsNoTracking`, `ExecuteUpdate`) behind a lowest-common-denominator interface, leaks `IQueryable` anyway, or multiplies methods like `GetByCustomerWithItemsAndPaymentsAsync`. Swapping the ORM later almost never happens.
- **For a specific (aggregate) repository**: in a DDD-style domain, an `IOrderRepository` with a few intention-revealing methods (`GetAsync(OrderId)`, `Add(Order)`) keeps the domain project free of EF Core, gives one place to define what "loading an aggregate" includes, and is easy to fake in unit tests of domain services.

A pragmatic default: use `DbContext` directly in application services and query handlers; introduce a repository per aggregate root when you adopt DDD and want the domain isolated. [Guide 12](12-architecture-and-design.md) discusses this together with CQRS (EF Core for commands, projections or Dapper for queries) and clean architecture.

---

## 26. Coming from Java: JPA, Hibernate and Spring Data

| JPA / Hibernate / Spring Data | EF Core | Notes |
|---|---|---|
| `@Entity`, `@Table`, `@Column` | Conventions, `[Table]`, `[Column]`, Fluent API | EF Core needs far fewer annotations: conventions cover most mappings |
| `@Id @GeneratedValue(strategy = IDENTITY)` | `int Id` by convention | `SEQUENCE` ↔ `UseHiLo()` or `HasDefaultValueSql("nextval(...)")` |
| `@Embeddable` / `@Embedded` | Complex type (`ComplexProperty`) | Also to JSON with `ToJson()` |
| `@ElementCollection` | Primitive collections, `ComplexCollection(...).ToJson()`, `OwnsMany` | |
| `@OneToMany(mappedBy=...)`, `@ManyToOne` | Navigations + FK property, found by convention | |
| `@ManyToMany` + `@JoinTable` | Skip navigations, `UsingEntity(...)` | |
| `@Inheritance(SINGLE_TABLE / JOINED / TABLE_PER_CLASS)` | TPH / TPT / TPC | Same three strategies |
| `@Version` | `[Timestamp]`/`IsRowVersion()` (`xmin`, `rowversion`) or `[ConcurrencyCheck]` | `OptimisticLockException` ↔ `DbUpdateConcurrencyException` |
| `@Convert` / `AttributeConverter` | `HasConversion(...)` / `ValueConverter` | |
| `@Where` / `@SQLRestriction`, Hibernate filters | Global query filters (named since EF Core 10) | |
| `@PrePersist`, `@PreUpdate`, entity listeners | `SaveChangesInterceptor`, `SavingChanges` event | |
| `EntityManager.persist` / `merge` / `remove` | `Add` / `Update` (or `Attach`) / `Remove` | `merge` copies state into a managed instance; EF Core's closest match is `Entry(e).CurrentValues.SetValues(dto)` |
| Persistence context, flush | Change tracker, `SaveChanges` | EF Core never flushes implicitly before queries: queries hit the database and do not see unsaved changes (except `Find` and the identity map) |
| `FetchType.LAZY` (default for collections) | No lazy loading by default; `Include` or proxies | Hibernate's `LazyInitializationException` ↔ EF Core simply returning empty collections when you forgot `Include` |
| `JOIN FETCH`, entity graphs | `Include` / `ThenInclude` | |
| JPQL, Criteria API | LINQ | Type-checked at compile time |
| `@Query(nativeQuery = true)` | `FromSql`, `SqlQuery<T>` | |
| `@Modifying @Query("update ...")` | `ExecuteUpdateAsync` / `ExecuteDeleteAsync` | |
| Spring Data derived queries (`findByCustomerIdAndStatus`) | Write the LINQ: `db.Orders.Where(o => o.CustomerId == c && o.Status == s)` | No generated repository interfaces |
| Spring Data projections (interface/DTO) | `Select(o => new OrderDto(...))` | |
| `Pageable`, `Page<T>` | `Skip`/`Take` + `CountAsync`, or keyset | No built-in page type |
| `@Transactional` | Implicit transaction per `SaveChanges`; `BeginTransactionAsync`; execution strategy for retries | No declarative transactions in EF Core; some teams add a filter or a MediatR behavior |
| Flyway / Liquibase | EF Core migrations, bundles, idempotent scripts | Flyway can still be used with .NET if you prefer hand-written SQL |
| `hibernate.hbm2ddl.auto=create` | `EnsureCreated()` | Tests and demos only |
| `spring.jpa.show-sql=true` | `LogTo(...)` or `Microsoft.EntityFrameworkCore.Database.Command` log level | |
| HikariCP | Built-in provider pooling | |
| Hibernate second-level cache | None built in; cache at the service level (`HybridCache`, [guide 09](09-distributed-systems-and-aspire.md)) | |

The biggest mindset difference: Hibernate's persistence context is often long-lived and flushes automatically; EF Core contexts are short-lived, never write without an explicit `SaveChanges`, and queries always go to the database. There is also no "managed vs detached" exception surprise: an entity from another context is simply not tracked.

---

## 27. Legacy you will still see

- **Entity Framework 6** (`System.Data.Entity`, EDMX designer files, `DbModelBuilder`, `Database.SetInitializer`): the .NET Framework ORM. It runs on modern .NET (EF 6.4+) but receives only fixes. Porting to EF Core is mostly mechanical for code-first models; EDMX models need to be converted to code first.
- **`DataSet` / `DataTable` / `DataAdapter`**: in-memory relational caches from .NET 1.0, still used in old WinForms apps and reporting code. Avoid in new code.
- **`System.Data.SqlClient`**: replaced by `Microsoft.Data.SqlClient`; the old package is deprecated.
- **LINQ to SQL** (`DataContext`, `.dbml` files): SQL Server-only predecessor of EF. Not available on .NET Core.
- **`AddDbContext` in `Startup.ConfigureServices`**: the pre-.NET 6 hosting model ([guide 06](06-hosting-di-config-logging.md)); same API, different place.
- **`Database.EnsureCreated()` in production**: common in old samples; it cannot evolve a schema. Use migrations.
- **`FromSqlRaw` with string concatenation** and **`ExecuteSqlCommand`** (EF Core 2): SQL injection risks; use `FromSql`/`ExecuteSql` with interpolation.
- **`UseXminAsConcurrencyToken()`** (older Npgsql): replaced by a `uint` property with `IsRowVersion()`/`[Timestamp]`.
- **Owned types for value objects and JSON**: still supported, but complex types are the recommended mapping since EF Core 10.

---

## 28. Best practices

1. **One `DbContext` per unit of work**, scoped per request; never share one across threads; use `IDbContextFactory` for background work.
2. **Read the SQL.** Turn on command logging in development and look at every new query once.
3. **Project for reads, track for writes.** `Select` into DTOs for queries; load entities (tracked) only when you change them.
4. **Async all the way** in servers, with `CancellationToken`s passed through.
5. **Model deliberately**: explicit max lengths, precision for money, indexes for every filter and sort you use, `snake_case` decided up front if you want it.
6. **Migrations reviewed like code**; apply them with scripts or bundles in production; `has-pending-model-changes` in CI.
7. **Optimistic concurrency** on aggregates users edit concurrently; surface conflicts as 409/412.
8. **Bulk operations** (`ExecuteUpdate`/`ExecuteDelete`) for set-based changes, remembering they bypass the change tracker.
9. **Test against the real database engine** in containers.
10. **Keep raw SQL parameterized**: `FromSql`/`SqlQuery`/`ExecuteSql` with interpolation, never concatenation.
11. **Enable retries** (`EnableRetryOnFailure`) for cloud databases and wrap explicit transactions in the execution strategy.
12. **Use complex types** for value objects and JSON documents in new code.

---

## 29. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| SQLite `:memory:` with a connection *string* | `no such table` right after `EnsureCreated` | Open a `SqliteConnection` yourself and pass it to `UseSqlite(connection)` |
| EF Core or Dapper in a file-based app with default settings | `Model building is not supported when publishing with NativeAOT` / `Dynamic code generation is not supported` | `#:property PublishAot=false` (or a compiled model for EF Core) |
| Sharing one `DbContext` across threads or `Task.WhenAll` | `A second operation was started on this context instance...`, only under load | One context per unit of work; `IDbContextFactory` for parallel work |
| Long-lived context (singleton, static) | Growing memory, stale data, slow `SaveChanges` | Scoped lifetime; `ChangeTracker.Clear()` in long loops |
| Forgetting `Include` | Empty collections / `null` navigations, no error | `Include`, projection, or explicit loading |
| Lazy loading in a loop | Hundreds of tiny queries (N+1) | `Include`, projections, aggregates in SQL |
| Several collection `Include`s | Huge result sets, slow queries (cartesian explosion) | `AsSplitQuery()` or projections |
| C# method inside `Where` | `The LINQ expression ... could not be translated` | Rewrite with translatable operations, or move the call to the final `Select` |
| `Update(entity)` with a partial DTO | Columns the client did not send are overwritten with defaults | Load-modify-save, `Attach` + `IsModified`, or `ExecuteUpdateAsync` |
| `ExecuteUpdate`/`ExecuteDelete` and tracked entities | Loaded entities show old values; audit interceptors don't run | Run bulk operations first or clear the tracker; set audit columns in the bulk statement |
| Removing a child from a required collection | The child row is `DELETE`d (orphan), not unlinked | Expected for aggregates; make the FK nullable if the child should survive |
| `EnableRetryOnFailure` + `BeginTransaction` | `The configured execution strategy ... does not support user-initiated transactions` | Wrap the unit of work in `Database.CreateExecutionStrategy().ExecuteAsync(...)` |
| No concurrency token | Last writer silently wins | `[Timestamp]` (`xmin`/`rowversion`), handle `DbUpdateConcurrencyException` |
| Tenant ID captured in a static/local in a query filter | All tenants see the first tenant's data | Reference a property of the context in the filter |
| `ConfigureConventions` defaults vs `[MaxLength]` | Annotations seem ignored | Pre-convention configuration beats annotations; override with the Fluent API |
| Npgsql `timestamptz` read with Dapper into `DateTimeOffset` | Dapper constructor mismatch / `DateTime` with `Kind=Utc` | Use `DateTime` (UTC) with raw Npgsql/Dapper, or let EF Core map it |
| Npgsql rejects a `DateTime` with `Kind=Unspecified`/`Local` for `timestamptz` | `Cannot write DateTime with Kind=...` | Use UTC `DateTime`s or `DateTimeOffset` with offset 0 |
| `decimal` on SQLite | `Sum` not translated; `ef_compare` in SQL; `1.50` read back as `1.5` | Test money logic on the real database; on SQLite store as `double` or cents |
| Interpolated string built *before* `FromSqlRaw` | SQL injection | `FromSql($"...")` so holes become parameters; allow-list identifiers |
| `dotnet ef` on a fresh clone | `Assets file ... project.assets.json not found` | `dotnet restore` first |
| `Migrate()` at startup in a scaled-out deployment | Startup failures or slow starts during deploys | Bundles or scripts in the pipeline; at least rely on the migration lock and good health checks |
| Renamed property | Migration drops and re-adds the column (data loss) | Review migrations; use `RenameColumn` |
| `Skip`/`Take` without `OrderBy` | Pages overlap or miss rows | Always order by a unique key; consider keyset pagination |
| EF Core InMemory provider in tests | Tests pass, production fails (no constraints/transactions/SQL) | Testcontainers with the real engine |

---

## 30. Cheat sheet

```csharp
// ---- Registration (Program.cs) ---------------------------------------------------
builder.Services.AddDbContext<OrdersDb>(o => o
    .UseNpgsql(builder.Configuration.GetConnectionString("orders"), n => n.EnableRetryOnFailure())
    .UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking));
builder.Services.AddDbContextPool<OrdersDb>(...);          // pooled
builder.Services.AddDbContextFactory<OrdersDb>(...);       // IDbContextFactory<OrdersDb>

// ---- Context ------------------------------------------------------------------------
public class OrdersDb(DbContextOptions<OrdersDb> o) : DbContext(o)
{
    public DbSet<Order> Orders => Set<Order>();
    protected override void ConfigureConventions(ModelConfigurationBuilder c)
        => c.Properties<decimal>().HavePrecision(12, 2);
    protected override void OnModelCreating(ModelBuilder b)
        => b.ApplyConfigurationsFromAssembly(typeof(OrdersDb).Assembly);
}

// ---- Mapping -------------------------------------------------------------------------
b.Entity<Order>(e =>
{
    e.ToTable("orders");
    e.HasKey(o => o.Id);
    e.Property(o => o.Status).HasConversion<string>().HasMaxLength(16);
    e.Property(o => o.Version).IsRowVersion();                         // xmin / rowversion
    e.HasIndex(o => new { o.CustomerId, o.CreatedAt });
    e.HasMany(o => o.Items).WithOne().HasForeignKey(i => i.OrderId).OnDelete(DeleteBehavior.Cascade);
    e.ComplexProperty(o => o.ShippingAddress);                         // columns
    e.ComplexProperty(o => o.Metadata, m => m.ToJson());               // JSON column
    e.HasQueryFilter("SoftDelete", o => !o.IsDeleted);                 // named filter (EF 10+)
});

// ---- Queries ---------------------------------------------------------------------------
var dto  = await db.Orders.Where(o => o.CustomerId == id).Select(o => new OrderDto(o.Id, o.Total)).ToListAsync(ct);
var full = await db.Orders.Include(o => o.Items).ThenInclude(i => i.Product).AsSplitQuery().SingleAsync(o => o.Id == id, ct);
var ro   = await db.Orders.AsNoTracking().FirstOrDefaultAsync(o => o.Id == id, ct);
var page = await db.Orders.OrderBy(o => o.CreatedAt).ThenBy(o => o.Id).Where(o => o.CreatedAt > lastAt || (o.CreatedAt == lastAt && o.Id > lastId)).Take(20).ToListAsync(ct);
string sql = db.Orders.Where(o => o.Total > 10).ToQueryString();
var raw  = await db.Orders.FromSql($"SELECT * FROM orders WHERE customer_id = {id}").ToListAsync(ct);
var rows = await db.Database.SqlQuery<ReportRow>($"SELECT ... WHERE x = {value}").ToListAsync(ct);
var any  = await db.Orders.IgnoreQueryFilters(["SoftDelete"]).CountAsync(ct);

// ---- Writes ----------------------------------------------------------------------------
db.Orders.Add(order);  db.Orders.Remove(order);  await db.SaveChangesAsync(ct);
await db.Orders.Where(o => o.Status == OrderStatus.New && o.CreatedAt < cutoff)
    .ExecuteUpdateAsync(s => s.SetProperty(o => o.Status, OrderStatus.Cancelled), ct);
await db.Orders.Where(o => o.IsDeleted).ExecuteDeleteAsync(ct);

// ---- Transactions and retries ------------------------------------------------------------
var strategy = db.Database.CreateExecutionStrategy();
await strategy.ExecuteAsync(async () =>
{
    await using var tx = await db.Database.BeginTransactionAsync(ct);
    /* SaveChanges, ExecuteUpdate, raw SQL ... */
    await tx.CommitAsync(ct);
});

// ---- Concurrency ---------------------------------------------------------------------------
try { await db.SaveChangesAsync(ct); }
catch (DbUpdateConcurrencyException ex) { /* reload, merge, or return 409/412 */ }

// ---- Dapper ----------------------------------------------------------------------------------
var list = await conn.QueryAsync<OrderRow>("SELECT ... WHERE customer_id = @customerId", new { customerId });
int n    = await conn.ExecuteAsync("UPDATE ... WHERE id = @Id", new { Id = id }, transaction: tx);
```

```sh
# ---- dotnet ef (local tool) -------------------------------------------------------------
dotnet new tool-manifest && dotnet tool install dotnet-ef --version 11.0.0
dotnet ef migrations add AddShippedAt
dotnet ef migrations script --idempotent -o migrate.sql
dotnet ef migrations bundle --self-contained -r linux-x64 -o efbundle
./efbundle --connection "$ORDERS_DB"
dotnet ef migrations has-pending-model-changes      # CI check
dotnet ef dbcontext scaffold "Host=...;Database=..." Npgsql.EntityFrameworkCore.PostgreSQL -o Entities
dotnet ef dbcontext optimize                         # compiled model
```

| Task | API |
|---|---|
| See SQL without running | `query.ToQueryString()` |
| Log SQL | `LogTo(Console.WriteLine, LogLevel.Information)` / logging category `Microsoft.EntityFrameworkCore.Database.Command` |
| Read-only query | `AsNoTracking()` / projection |
| Related data | `Include`/`ThenInclude`, filtered include, `AsSplitQuery()` |
| Raw SQL returning entities / DTOs / commands | `FromSql` / `SqlQuery<T>` / `ExecuteSqlAsync` |
| Set-based update/delete | `ExecuteUpdateAsync` / `ExecuteDeleteAsync` |
| Value object | `ComplexProperty` (columns or `ToJson()`), `ComplexCollection(...).ToJson()` |
| Enum as text | `HasConversion<string>()` |
| Strongly typed ID | `ValueConverter<OrderId, Guid>` via `ConfigureConventions` |
| Technical column not in the class | Shadow property + `EF.Property<T>(e, "Name")` |
| Audit fields | `SaveChangesInterceptor` |
| Soft delete / tenants | Named query filters + interceptor |
| Seed data | `UseSeeding`/`UseAsyncSeeding`, or `HasData` for static reference data |
| Optimistic concurrency | `[Timestamp] uint Version` (PostgreSQL) / `byte[]` (SQL Server) |
| Retries | `EnableRetryOnFailure()` + `CreateExecutionStrategy()` |
| Many contexts per second | `AddDbContextPool` |

---

## 31. Official references

- [EF Core documentation (Microsoft Learn)](https://learn.microsoft.com/ef/core/)
- [What's new in EF Core 11](https://learn.microsoft.com/ef/core/what-is-new/ef-core-11.0/whatsnew) and [breaking changes in EF Core 11](https://learn.microsoft.com/ef/core/what-is-new/ef-core-11.0/breaking-changes)
- [What's new in EF Core 10](https://learn.microsoft.com/ef/core/what-is-new/ef-core-10.0/whatsnew) (complex types and JSON, named query filters, `LeftJoin`, parameterized collections)
- [What's new in EF Core 9](https://learn.microsoft.com/ef/core/what-is-new/ef-core-9.0/whatsnew) (`UseSeeding`, migration locking)
- [DbContext lifetime, configuration and initialization](https://learn.microsoft.com/ef/core/dbcontext-configuration/)
- [Creating and configuring a model](https://learn.microsoft.com/ef/core/modeling/)
- [Relationships](https://learn.microsoft.com/ef/core/modeling/relationships)
- [Complex types](https://learn.microsoft.com/ef/core/modeling/complex-types) and [owned entity types](https://learn.microsoft.com/ef/core/modeling/owned-entities)
- [Value conversions](https://learn.microsoft.com/ef/core/modeling/value-conversions)
- [Inheritance](https://learn.microsoft.com/ef/core/modeling/inheritance)
- [Migrations overview](https://learn.microsoft.com/ef/core/managing-schemas/migrations/) and [applying migrations](https://learn.microsoft.com/ef/core/managing-schemas/migrations/applying)
- [EF Core tools reference (`dotnet ef`)](https://learn.microsoft.com/ef/core/cli/dotnet)
- [Querying data](https://learn.microsoft.com/ef/core/querying/), [single vs split queries](https://learn.microsoft.com/ef/core/querying/single-split-queries), [SQL queries](https://learn.microsoft.com/ef/core/querying/sql-queries), [global query filters](https://learn.microsoft.com/ef/core/querying/filters)
- [Change tracking](https://learn.microsoft.com/ef/core/change-tracking/)
- [Saving data](https://learn.microsoft.com/ef/core/saving/), [ExecuteUpdate and ExecuteDelete](https://learn.microsoft.com/ef/core/saving/execute-insert-update-delete), [transactions](https://learn.microsoft.com/ef/core/saving/transactions), [concurrency conflicts](https://learn.microsoft.com/ef/core/saving/concurrency)
- [Connection resiliency](https://learn.microsoft.com/ef/core/miscellaneous/connection-resiliency)
- [Interceptors](https://learn.microsoft.com/ef/core/logging-events-diagnostics/interceptors)
- [Data seeding](https://learn.microsoft.com/ef/core/modeling/data-seeding)
- [Performance guide](https://learn.microsoft.com/ef/core/performance/) and [advanced performance topics](https://learn.microsoft.com/ef/core/performance/advanced-performance-topics)
- [NativeAOT and precompiled queries (experimental)](https://learn.microsoft.com/ef/core/performance/nativeaot-and-precompiled-queries)
- [Testing strategies](https://learn.microsoft.com/ef/core/testing/)
- [Npgsql documentation](https://www.npgsql.org/doc/) and [Npgsql EF Core provider](https://www.npgsql.org/efcore/) (including [concurrency tokens with `xmin`](https://www.npgsql.org/efcore/modeling/concurrency.html))
- [Microsoft.Data.Sqlite](https://learn.microsoft.com/dotnet/standard/data/sqlite/)
- [ADO.NET overview](https://learn.microsoft.com/dotnet/framework/data/adonet/)
- [Dapper on GitHub](https://github.com/DapperLib/Dapper)
- [Testcontainers for .NET](https://dotnet.testcontainers.org/)
- [EF Core source and issues (GitHub)](https://github.com/dotnet/efcore)
