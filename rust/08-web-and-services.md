# Web and services

This guide is about building back ends in Rust: services that speak HTTP, gRPC, WebSockets and SQL. It covers Serde in depth, HTTP clients with `reqwest`, the Axum web framework and the Tower middleware stack it is built on, structured logging with `tracing`, configuration, PostgreSQL with SQLx, authentication with JWT and Argon2, WebSockets and Server-Sent Events, gRPC with Tonic, background jobs, rate limiting and containers. It ends with the **orders service** of the series as a complete multi-module project with integration tests against a real PostgreSQL.

The guide assumes you know the language ([guide 01](01-language-basics-and-ownership.md), [guide 02](02-traits-generics-lifetimes.md)), error handling with `thiserror` and `anyhow` ([guide 03](03-std-collections-errors-io.md)) and, above all, async Rust and Tokio ([guide 05](05-concurrency-and-async.md)): every server here is a Tokio program. Cargo features, workspaces and the testing tools are in [guide 04](04-cargo-tooling-testing.md); serialization formats other than JSON (TOML, YAML, CSV, binary formats) are in [guide 09](09-cli-and-systems-programming.md).

> **Every example was run.** Each source file starts with a `// file:` or `# file:` comment, and the `console` blocks show the real commands and their real output, produced with Rust 1.100.1 (the current patch release of the 1.100 baseline) on Linux x86-64 and Docker 29. Servers are started in the background (`cargo run -q --bin x &`); the `curl` commands that follow are retried until the server answers, and the server is stopped at the end of the block. A line `...` in an output stands for lines that were left out, and `<any>` marks a part that changes from run to run (timestamps, ids, timings, random ports). PostgreSQL runs in a Docker container that the guide starts and removes.

**Versions (December 2026)**, pinned in every `Cargo.toml`: tokio 1.54, serde 1.0.230, serde_json 1.0.157, serde_with 3.25, axum 0.8.9, axum-extra 0.12, tower 0.5.3, tower-http 0.7.1, reqwest 0.13.5, reqwest-middleware 0.5 with reqwest-retry 0.9, tracing 0.1.44, tracing-subscriber 0.3.23, config 0.15, figment 0.10.19, sqlx 0.9.1 (and `sqlx-cli` 0.9.1), jsonwebtoken 12.0, argon2 0.6, tonic and tonic-prost 0.14.9, prost 0.14, tokio-tungstenite 0.30, governor 0.10, testcontainers 0.28, PostgreSQL 19.0 (Docker image `postgres:19.0-alpine`), cargo-chef 0.1.78.

## Table of Contents

1. [The Rust web stack in one page](#1-the-rust-web-stack-in-one-page)
2. [Serde in depth](#2-serde-in-depth)
3. [HTTP clients with reqwest](#3-http-clients-with-reqwest)
4. [Axum: routing, handlers and responses](#4-axum-routing-handlers-and-responses)
5. [Axum extractors](#5-axum-extractors)
6. [Application state](#6-application-state)
7. [Error handling](#7-error-handling)
8. [Middleware with Tower and tower-http](#8-middleware-with-tower-and-tower-http)
9. [Graceful shutdown](#9-graceful-shutdown)
10. [Testing axum applications](#10-testing-axum-applications)
11. [Structured logging with tracing](#11-structured-logging-with-tracing)
12. [Configuration](#12-configuration)
13. [Databases with SQLx and PostgreSQL](#13-databases-with-sqlx-and-postgresql)
14. [Authentication: password hashing and JWT](#14-authentication-password-hashing-and-jwt)
15. [WebSockets and Server-Sent Events](#15-websockets-and-server-sent-events)
16. [gRPC with Tonic](#16-grpc-with-tonic)
17. [Background jobs](#17-background-jobs)
18. [Rate limiting and load shedding](#18-rate-limiting-and-load-shedding)
19. [Containerizing a Rust service](#19-containerizing-a-rust-service)
20. [The orders service: complete project](#20-the-orders-service-complete-project)
21. [Comparison with Spring Boot and ASP.NET Core](#21-comparison-with-spring-boot-and-aspnet-core)
22. [Common pitfalls](#22-common-pitfalls)
23. [Cheat sheet](#23-cheat-sheet)
24. [Official references](#24-official-references)

---

## 1. The Rust web stack in one page

Rust has no single "official" web framework, but in practice one stack dominates, and its layers fit together like this:

| Layer | Crate | Role | Spring / ASP.NET equivalent |
|---|---|---|---|
| Async runtime | `tokio` | runs futures on a thread pool, provides async sockets, timers, channels | the thread pool, `Task` scheduler |
| HTTP implementation | `hyper` | HTTP/1 and HTTP/2 on top of Tokio sockets | Tomcat/Netty, Kestrel |
| Service abstraction | `tower` | the `Service` trait (request → future of response) and `Layer` (middleware) | servlet filters, ASP.NET middleware |
| Ready-made middleware | `tower-http` | tracing, CORS, compression, timeouts, request ids, body limits... | Spring filters, `app.UseCors()` etc. |
| Web framework | `axum` | routing, extractors, responses; every handler becomes a `tower::Service` | Spring MVC, minimal APIs |
| (De)serialization | `serde`, `serde_json` | derive-based, format-independent | Jackson, System.Text.Json |
| Database | `sqlx` (or `diesel`, `sea-orm`) | async SQL with compile-time checked queries | JDBC/JPA, ADO.NET/EF Core |
| Logs and traces | `tracing`, `tracing-subscriber` | structured, span-aware diagnostics | SLF4J + MDC, `ILogger` + scopes |
| HTTP client | `reqwest` | async client on top of hyper | `RestClient`/`WebClient`, `HttpClient` |
| gRPC | `tonic` + `prost` | gRPC on top of hyper and tower | grpc-java, Grpc.AspNetCore |

Two facts explain most of the design you will meet:

1. **There is no reflection and no runtime DI container.** Where Spring scans annotations at startup, Rust generates code at compile time (`#[derive(Deserialize)]`, the `sqlx::query!` macro, the `tonic` build script), and dependencies are passed explicitly (the axum *state*). Mistakes that Spring reports at startup or at run time are usually compile errors in Rust.
2. **Everything is a `tower::Service`.** An axum router, a single handler, a middleware stack, a Tonic gRPC server and a `reqwest`-like client stack all share one interface, so middleware is reusable across all of them.

The smallest useful axum program:

```toml
# file: hello/Cargo.toml
[package]
name = "hello"
version = "0.1.0"
edition = "2024"

[dependencies]
axum = "0.8.9"
tokio = { version = "1.54.1", features = ["full"] }
```

```rust
// file: hello/src/main.rs
use axum::{Router, routing::get};

async fn hello() -> &'static str {
    "Hello from axum\n"
}

#[tokio::main]
async fn main() {
    // A Router maps paths and methods to handlers.
    let app = Router::new().route("/", get(hello));

    // Bind a Tokio TCP listener and hand it to axum::serve.
    let listener = tokio::net::TcpListener::bind("127.0.0.1:52800").await.unwrap();
    println!("listening on {}", listener.local_addr().unwrap());
    axum::serve(listener, app).await.unwrap();
}
```

```console
$ cd hello
$ cargo run -q &
$ curl -s http://127.0.0.1:52800/
Hello from axum
$ curl -s -i http://127.0.0.1:52800/nope
HTTP/1.1 404 Not Found
content-length: 0
date: <any>

```

Things to notice:

- `#[tokio::main]` turns `async fn main` into a normal `main` that starts the multi-threaded Tokio runtime ([guide 05](05-concurrency-and-async.md)). The `full` feature turns on every part of Tokio; real projects often list only `rt-multi-thread`, `macros`, `net`, `signal` and `time`.
- A handler is a plain `async fn`. Its return type only has to implement `IntoResponse`; `&'static str` becomes a `200 OK` with `content-type: text/plain; charset=utf-8`.
- An unknown path gets an empty `404` without any configuration. Sections [4](#4-axum-routing-handlers-and-responses) to [10](#10-testing-axum-applications) go through axum in depth.

All examples in this guide bind to `127.0.0.1` (only reachable from the same machine). In a container you bind to `0.0.0.0` instead ([section 19](#19-containerizing-a-rust-service)).

## 2. Serde in depth

[Serde](https://serde.rs) ("**ser**ialize/**de**serialize") is the standard way to convert Rust values to and from JSON, TOML, YAML, query strings, MessagePack and dozens of other formats. It splits the problem in two:

- **Your types** implement the traits `Serialize` and `Deserialize`, almost always through `#[derive]`. The derive describes the value in terms of Serde's *data model* (structs, sequences, maps, strings, integers, enum variants...).
- **A format crate** (`serde_json`, `toml`, `serde_urlencoded`...) maps that data model to bytes.

So one `#[derive(Serialize, Deserialize)]` works for every format, and the derive generates plain code at compile time: there is no reflection at run time, which is why Serde is both fast and strict.

All examples in this section are binaries of one project:

```toml
# file: serde-demo/Cargo.toml
[package]
name = "serde-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
serde = { version = "1.0.230", features = ["derive"] }
serde_json = "1.0.157"
serde_with = "3.25.0"
```

The `derive` feature of `serde` enables the derive macros; without it `#[derive(Serialize)]` does not exist.

### 2.1 Derive and round trip

```rust
// file: serde-demo/src/bin/basics.rs
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize, PartialEq)]
enum OrderStatus {
    New,
    Paid,
    Shipped,
    Cancelled,
}

#[derive(Debug, Serialize, Deserialize, PartialEq)]
struct OrderItem {
    sku: String,
    quantity: u32,
    unit_price_cents: i64,
}

#[derive(Debug, Serialize, Deserialize, PartialEq)]
struct Order {
    id: u64,
    customer: String,
    status: OrderStatus,
    items: Vec<OrderItem>,
    note: Option<String>,
}

fn main() -> Result<(), serde_json::Error> {
    let order = Order {
        id: 7,
        customer: "ada".into(),
        status: OrderStatus::Paid,
        items: vec![OrderItem { sku: "BOOK-1".into(), quantity: 2, unit_price_cents: 1250 }],
        note: None,
    };

    // Rust value -> JSON text
    let compact = serde_json::to_string(&order)?;
    println!("{compact}");
    println!("{}", serde_json::to_string_pretty(&order.items[0])?);

    // JSON text -> Rust value: the target type drives the parsing
    let back: Order = serde_json::from_str(&compact)?;
    assert_eq!(back, order);

    // A missing Option field is fine: it becomes None
    let minimal: Order = serde_json::from_str(
        r#"{"id":8,"customer":"bob","status":"New","items":[]}"#,
    )?;
    println!("{minimal:?}");

    // Also to/from bytes and to/from a serde_json::Value
    let bytes: Vec<u8> = serde_json::to_vec(&OrderStatus::Shipped)?;
    println!("{}", String::from_utf8_lossy(&bytes));
    let value = serde_json::to_value(&order)?;
    println!("items[0].sku = {}", value["items"][0]["sku"]);
    Ok(())
}
```

```console
$ cd serde-demo
$ cargo run -q --bin basics
{"id":7,"customer":"ada","status":"Paid","items":[{"sku":"BOOK-1","quantity":2,"unit_price_cents":1250}],"note":null}
{
  "sku": "BOOK-1",
  "quantity": 2,
  "unit_price_cents": 1250
}
Order { id: 8, customer: "bob", status: New, items: [], note: None }
"Shipped"
items[0].sku = "BOOK-1"
```

Defaults worth knowing:

- Field names are used exactly as written (`unit_price_cents`), and unit enum variants become strings with the variant name (`"Paid"`).
- `None` is written as `null`, and a **missing** `Option` field is read as `None`. Every other missing field is an error unless you add `#[serde(default)]`.
- **Unknown fields are ignored** when deserializing, unless you add `#[serde(deny_unknown_fields)]`.

Deserialization errors are precise and include the line and column:

```rust
// file: serde-demo/src/bin/errors.rs
use serde::Deserialize;

#[allow(dead_code)]
#[derive(Debug, Deserialize)]
struct Item {
    sku: String,
    quantity: u32,
}

fn main() {
    let inputs = [
        r#"{"sku": "A-1"}"#,                       // missing field
        r#"{"sku": "A-1", "quantity": -3}"#,       // wrong range for u32
        r#"{"sku": "A-1", "quantity": "3"}"#,      // string instead of number
        r#"{"sku": "A-1", "quantity": 3"#,         // truncated input
        r#"[1, 2]"#,                               // wrong shape
    ];
    for input in inputs {
        match serde_json::from_str::<Item>(input) {
            Ok(item) => println!("ok: {item:?}"),
            Err(e) => println!("{:<9} {e}", format!("{:?}", e.classify())),
        }
    }
}
```

```console
$ cd serde-demo
$ cargo run -q --bin errors
Data      missing field `quantity` at line 1 column 14
Data      invalid value: integer `-3`, expected u32 at line 1 column 29
Data      invalid type: string "3", expected u32 at line 1 column 30
Eof       EOF while parsing an object at line 1 column 28
Data      invalid type: integer `1`, expected a string at line 1 column 2
```

The last line surprises people: a derived struct accepts a JSON **array** too, with the fields in declaration order (`["A-1", 3]` is a valid `Item`). That is why the error is about the first element, `1`, not being a string. Serde derives it this way so that compact formats work; with JSON, just be aware of it.

`Error::classify()` tells syntax errors (`Syntax`), truncated input (`Eof`), I/O errors and *data* errors (valid JSON with the wrong shape) apart; a web framework turns `Syntax`/`Eof` into `400 Bad Request` and `Data` into `422 Unprocessable Entity` ([section 5](#5-axum-extractors)).

### 2.2 Field and container attributes

Attributes on the struct (*container attributes*) or on a field (*field attributes*) change the mapping without writing code. The ones you will use every day:

```rust
// file: serde-demo/src/bin/attributes.rs
use serde::{Deserialize, Serialize};

fn default_currency() -> String {
    "EUR".to_string()
}

#[allow(dead_code)] // `validated` is never read in this demo
#[derive(Debug, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")] // order_id <-> "orderId", etc.
#[serde(deny_unknown_fields)] // typos in the input become errors
struct CreateOrderRequest {
    customer_id: u64,

    #[serde(rename = "lines")] // the JSON name differs completely
    items: Vec<Line>,

    #[serde(default = "default_currency")] // missing -> "EUR"
    currency: String,

    #[serde(default)] // missing -> bool::default() = false
    gift_wrap: bool,

    #[serde(skip_serializing_if = "Option::is_none")] // omit instead of null
    coupon: Option<String>,

    #[serde(alias = "comment", alias = "remark")] // also accepted on input
    note: Option<String>,

    #[serde(skip)] // never read nor written; Default::default() on input
    validated: bool,
}

#[derive(Debug, Serialize, Deserialize)]
struct Line {
    sku: String,
    #[serde(default = "one")]
    qty: u32,
}

fn one() -> u32 {
    1
}

#[derive(Debug, Serialize, Deserialize)]
#[serde(rename_all = "SCREAMING_SNAKE_CASE")]
enum Priority {
    Low,
    VeryHigh,
}

fn main() -> Result<(), serde_json::Error> {
    let req: CreateOrderRequest = serde_json::from_str(
        r#"{"customerId": 42, "lines": [{"sku": "A-1"}], "remark": "ring twice"}"#,
    )?;
    println!("{req:?}");
    println!("{}", serde_json::to_string(&req)?);

    let typo = serde_json::from_str::<CreateOrderRequest>(
        r#"{"customerId": 42, "lines": [], "giftwrap": true}"#,
    );
    println!("{}", typo.unwrap_err());

    println!("{}", serde_json::to_string(&[Priority::Low, Priority::VeryHigh])?);
    Ok(())
}
```

```console
$ cd serde-demo
$ cargo run -q --bin attributes
CreateOrderRequest { customer_id: 42, items: [Line { sku: "A-1", qty: 1 }], currency: "EUR", gift_wrap: false, coupon: None, note: Some("ring twice"), validated: false }
{"customerId":42,"lines":[{"sku":"A-1","qty":1}],"currency":"EUR","giftWrap":false,"note":"ring twice"}
unknown field `giftwrap`, expected one of `customerId`, `lines`, `currency`, `giftWrap`, `coupon`, `comment`, `note`, `remark` at line 1 column 42
["LOW","VERY_HIGH"]
```

Reference of the common attributes:

| Attribute | Where | Effect |
|---|---|---|
| `rename = "x"` | field, variant, container | use another name (both directions; `rename(serialize = "a", deserialize = "b")` for different ones) |
| `rename_all = "camelCase"` | container (struct or enum) | `lowercase`, `UPPERCASE`, `PascalCase`, `camelCase`, `snake_case`, `SCREAMING_SNAKE_CASE`, `kebab-case`, `SCREAMING-KEBAB-CASE` |
| `alias = "x"` | field, variant | extra name accepted on input only |
| `default` / `default = "path"` | field or container | value for a missing field: `Default::default()` or the given function |
| `skip` | field | never serialized or deserialized (needs `Default`) |
| `skip_serializing` / `skip_deserializing` | field | one direction only |
| `skip_serializing_if = "path"` | field | omit when the function returns `true` (`Option::is_none`, `Vec::is_empty`) |
| `deny_unknown_fields` | container | unknown input keys are errors (does not combine with `flatten`) |
| `flatten` | field | inline the fields of a nested struct or map ([2.3](#23-flatten)) |
| `tag`, `content`, `untagged` | enum | enum representation ([2.4](#24-enum-representations)) |
| `with`, `serialize_with`, `deserialize_with` | field | custom code for one field ([2.6](#26-custom-serialization-for-one-field)) |
| `from`, `try_from`, `into` | container | go through another type ([2.7](#27-validating-while-deserializing-try_from-and-newtypes)) |
| `transparent` | container | a one-field struct (newtype) is (de)serialized as its field |
| `borrow` | field | borrow from the input ([2.9](#29-zero-copy-deserialization-borrowing-from-the-input)) |
| `bound = "..."` | container, field | replace the inferred generic bounds |
| `crate = "..."` | container | path to serde when re-exported by another crate |

> **Pitfall: `skip_serializing_if` and non-self-describing formats.** Omitting a field is fine for JSON (keys have names), but binary formats such as `bincode` or `postcard` rely on field *position*: skipping a field there corrupts the data. Use it only for self-describing formats.

### 2.3 Flatten

`#[serde(flatten)]` inlines the fields of a nested value into the parent object. Two classic uses: **sharing common fields** between types, and **capturing unknown fields** into a map.

```rust
// file: serde-demo/src/bin/flatten.rs
use serde::{Deserialize, Serialize};
use serde_json::{Map, Value};

#[derive(Debug, Serialize, Deserialize)]
struct Pagination {
    page: u32,
    per_page: u32,
}

#[derive(Debug, Serialize, Deserialize)]
struct ListOrders {
    status: Option<String>,
    #[serde(flatten)] // page and per_page live at the top level of the JSON
    pagination: Pagination,
}

#[derive(Debug, Serialize, Deserialize)]
struct Webhook {
    event: String,
    #[serde(flatten)] // every key not matched above ends up here
    extra: Map<String, Value>,
}

fn main() -> Result<(), serde_json::Error> {
    let q: ListOrders = serde_json::from_str(r#"{"status":"paid","page":2,"per_page":50}"#)?;
    println!("{q:?}");
    println!("{}", serde_json::to_string(&q)?);

    let hook: Webhook =
        serde_json::from_str(r#"{"event":"order.paid","order_id":7,"amount":12.5}"#)?;
    println!("{} {:?}", hook.event, hook.extra);
    println!("{}", serde_json::to_string(&hook)?);
    Ok(())
}
```

```console
$ cd serde-demo
$ cargo run -q --bin flatten
ListOrders { status: Some("paid"), pagination: Pagination { page: 2, per_page: 50 } }
{"status":"paid","page":2,"per_page":50}
order.paid {"amount": Number(12.5), "order_id": Number(7)}
{"event":"order.paid","amount":12.5,"order_id":7}
```

Notice that the `extra` map came out sorted (`amount` before `order_id`): `serde_json::Map` is a `BTreeMap` unless you enable the `preserve_order` feature of `serde_json`, which switches it to an insertion-ordered `IndexMap`.

Flatten has costs that surprise people: it buffers the whole object in memory before distributing the keys, it cannot be combined with `deny_unknown_fields`, and numbers inside a flattened field lose some type information (for example a `u128` or a string-encoded number may fail to parse). Use it at API boundaries, not in hot loops.

### 2.4 Enum representations

How should `enum Event { Placed { id: u64 }, Cancelled { id: u64, reason: String } }` look in JSON? Serde offers four representations, chosen with container attributes:

```rust
// file: serde-demo/src/bin/enums.rs
use serde::{Deserialize, Serialize};

// 1. Externally tagged (the default): {"Placed": {...}}
#[derive(Debug, Serialize, Deserialize)]
enum External {
    Placed { id: u64 },
    Cancelled { id: u64, reason: String },
    Archived,
}

// 2. Internally tagged: the tag is a field inside the object
#[derive(Debug, Serialize, Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
enum Internal {
    Placed { id: u64 },
    Cancelled { id: u64, reason: String },
    Archived,
}

// 3. Adjacently tagged: tag and content side by side
#[derive(Debug, Serialize, Deserialize)]
#[serde(tag = "t", content = "c")]
enum Adjacent {
    Placed { id: u64 },
    Note(String),
}

// 4. Untagged: no tag at all; the first variant that fits wins
#[derive(Debug, Serialize, Deserialize)]
#[serde(untagged)]
enum IdOrName {
    Id(u64),
    Name(String),
}

fn main() -> Result<(), serde_json::Error> {
    let ext = vec![
        External::Placed { id: 1 },
        External::Cancelled { id: 2, reason: "late".into() },
        External::Archived,
    ];
    println!("external: {}", serde_json::to_string(&ext)?);

    let int = vec![
        Internal::Placed { id: 1 },
        Internal::Cancelled { id: 2, reason: "late".into() },
        Internal::Archived,
    ];
    println!("internal: {}", serde_json::to_string(&int)?);

    let adj = vec![Adjacent::Placed { id: 1 }, Adjacent::Note("hi".into())];
    println!("adjacent: {}", serde_json::to_string(&adj)?);

    let ids: Vec<IdOrName> = serde_json::from_str(r#"[42, "ada"]"#)?;
    println!("untagged: {ids:?} -> {}", serde_json::to_string(&ids)?);

    // Reading: the tag picks the variant
    let e: Internal = serde_json::from_str(r#"{"reason":"fraud","type":"cancelled","id":9}"#)?;
    println!("{e:?}");

    // Error messages: tagged enums know what went wrong, untagged ones cannot
    println!("{}", serde_json::from_str::<Internal>(r#"{"type":"shipped"}"#).unwrap_err());
    println!("{}", serde_json::from_str::<IdOrName>("true").unwrap_err());
    Ok(())
}
```

```console
$ cd serde-demo
$ cargo run -q --bin enums
external: [{"Placed":{"id":1}},{"Cancelled":{"id":2,"reason":"late"}},"Archived"]
internal: [{"type":"placed","id":1},{"type":"cancelled","id":2,"reason":"late"},{"type":"archived"}]
adjacent: [{"t":"Placed","c":{"id":1}},{"t":"Note","c":"hi"}]
untagged: [Id(42), Name("ada")] -> [42,"ada"]
Cancelled { id: 9, reason: "fraud" }
unknown variant `shipped`, expected one of `placed`, `cancelled`, `archived` at line 1 column 17
data did not match any variant of untagged enum IdOrName
```

How to choose:

| Representation | JSON | Use it when | Limits |
|---|---|---|---|
| external (default) | `{"Placed":{"id":1}}` | Rust-to-Rust, or no API contract yet | unusual for JSON APIs |
| internal `tag = "type"` | `{"type":"placed","id":1}` | events, messages, polymorphic API payloads (like Jackson `@JsonTypeInfo` or `[JsonPolymorphic]`) | no tuple variants with several fields; the tag may appear anywhere in the object (Serde buffers it) |
| adjacent `tag + content` | `{"t":"Placed","c":{...}}` | the content is not an object (strings, numbers) | more verbose |
| `untagged` | `42` or `"ada"` | accepting several input shapes for one field | tries variants in order (slow for big enums), useless error messages; order variants from most to least specific |

A useful trick: for an internally tagged enum, mark one variant `#[serde(other)]` (a unit variant) to accept unknown tags instead of failing; consumers then keep working when producers add event types.

### 2.5 `serde_json::Value` and the `json!` macro

When the shape is not known in advance (proxies, webhooks, tests), use the dynamic `Value`:

```rust
// file: serde-demo/src/bin/value.rs
use serde_json::{Value, json};

fn main() -> Result<(), serde_json::Error> {
    let customer = "ada";
    let mut v = json!({
        "customer": customer,            // any Serialize expression
        "items": [{"sku": "A-1", "qty": 2}],
        "paid": false
    });

    // Index with [] (returns Value::Null when missing) or get() (returns Option)
    println!("{} {} {}", v["customer"], v["items"][0]["qty"], v["missing"]["deep"]);
    println!("{:?}", v.get("paid").and_then(Value::as_bool));

    // Mutate in place
    v["paid"] = json!(true);
    v["items"].as_array_mut().unwrap().push(json!({"sku": "B-2", "qty": 1}));

    // JSON Pointer (RFC 6901)
    println!("{:?}", v.pointer("/items/1/sku"));

    // Value -> typed struct when you know the shape after all
    #[derive(Debug, serde::Deserialize)]
    #[allow(dead_code)]
    struct Item {
        sku: String,
        qty: u32,
    }
    let items: Vec<Item> = serde_json::from_value(v["items"].take())?;
    println!("{items:?}");
    println!("{v}");
    Ok(())
}
```

```console
$ cd serde-demo
$ cargo run -q --bin value
"ada" 2 null
Some(false)
Some(String("B-2"))
[Item { sku: "A-1", qty: 2 }, Item { sku: "B-2", qty: 1 }]
{"customer":"ada","items":null,"paid":true}
```

`Value::take()` moved the array out and left `null` behind, which is why `items` is `null` in the last line. Prefer typed structs whenever you can: they validate input, document the contract and are faster.

### 2.6 Custom serialization for one field

Often only one field needs special treatment: a timestamp as Unix seconds, money as a string, a `Duration` as `"1500ms"`. Three tools, from simplest to most flexible.

**`serde_with`** has ready-made adapters, applied with `#[serde_as]`:

```rust
// file: serde-demo/src/bin/serde_with_demo.rs
use serde::{Deserialize, Serialize};
use serde_with::{DisplayFromStr, DurationMilliSeconds, NoneAsEmptyString, serde_as};
use std::time::Duration;

#[serde_as] // must come BEFORE #[derive]
#[derive(Debug, Serialize, Deserialize)]
struct Settings {
    // u64 written as a string: JavaScript cannot represent all u64 values exactly
    #[serde_as(as = "DisplayFromStr")]
    big_id: u64,

    // Duration as an integer number of milliseconds
    #[serde_as(as = "DurationMilliSeconds<u64>")]
    timeout: Duration,

    // "" <-> None
    #[serde_as(as = "NoneAsEmptyString")]
    nickname: Option<String>,

    // Works inside containers too: Vec<String> of numbers -> Vec<u16>
    #[serde_as(as = "Vec<DisplayFromStr>")]
    ports: Vec<u16>,
}

fn main() -> Result<(), serde_json::Error> {
    let s: Settings = serde_json::from_str(
        r#"{"big_id":"18446744073709551615","timeout":1500,"nickname":"","ports":["80","443"]}"#,
    )?;
    println!("{s:?}");
    println!("{}", serde_json::to_string(&s)?);
    Ok(())
}
```

```console
$ cd serde-demo
$ cargo run -q --bin serde_with_demo
Settings { big_id: 18446744073709551615, timeout: 1.5s, nickname: None, ports: [80, 443] }
{"big_id":"18446744073709551615","timeout":1500,"nickname":"","ports":["80","443"]}
```

**A `with` module** is a module with two functions, `serialize` and `deserialize`, with fixed signatures. Write one when no adapter exists:

```rust
// file: serde-demo/src/bin/with_module.rs
use serde::{Deserialize, Serialize};

/// Money stored as integer cents, written as a decimal string "12.50".
mod cents_as_string {
    use serde::{Deserialize, Deserializer, Serializer, de::Error};

    pub fn serialize<S: Serializer>(cents: &i64, s: S) -> Result<S::Ok, S::Error> {
        s.serialize_str(&format!("{}.{:02}", cents / 100, cents % 100))
    }

    pub fn deserialize<'de, D: Deserializer<'de>>(d: D) -> Result<i64, D::Error> {
        let text = String::deserialize(d)?; // first read it as a plain string
        let (whole, frac) = text.split_once('.').unwrap_or((&text, "00"));
        if frac.len() != 2 {
            return Err(D::Error::custom(format!("expected 2 decimals in {text:?}")));
        }
        let whole: i64 = whole.parse().map_err(D::Error::custom)?;
        let frac: i64 = frac.parse().map_err(D::Error::custom)?;
        Ok(whole * 100 + frac)
    }
}

#[derive(Debug, Serialize, Deserialize)]
struct Price {
    sku: String,
    #[serde(with = "cents_as_string")]
    amount: i64,
    // Only one direction customized: serialize_with / deserialize_with
    #[serde(serialize_with = "upper")]
    currency: String,
}

fn upper<S: serde::Serializer>(v: &str, s: S) -> Result<S::Ok, S::Error> {
    s.serialize_str(&v.to_uppercase())
}

fn main() {
    for input in [
        r#"{"sku":"A-1","amount":"12.50","currency":"eur"}"#,
        r#"{"sku":"A-1","amount":"12.5","currency":"eur"}"#,
        r#"{"sku":"A-1","amount":"x.50","currency":"eur"}"#,
    ] {
        match serde_json::from_str::<Price>(input) {
            Ok(p) => println!("{p:?} -> {}", serde_json::to_string(&p).unwrap()),
            Err(e) => println!("error: {e}"),
        }
    }
}
```

```console
$ cd serde-demo
$ cargo run -q --bin with_module
Price { sku: "A-1", amount: 1250, currency: "eur" } -> {"sku":"A-1","amount":"12.50","currency":"EUR"}
error: expected 2 decimals in "12.5" at line 1 column 28
error: invalid digit found in string at line 1 column 28
```

`D::Error::custom` (from the `serde::de::Error` trait) turns any `Display` message into a format error; serde_json adds the position for you.

**Implementing the traits by hand** is the most general tool. `Serialize` is easy: call the right `serialize_*` method. `Deserialize` uses the *visitor* pattern: you tell the deserializer what you expect (`deserialize_str`, `deserialize_map`, or `deserialize_any` for self-describing formats), and it calls back the matching `visit_*` method of your visitor with what it actually found.

```rust
// file: serde-demo/src/bin/manual.rs
use serde::de::{self, Deserializer, Visitor};
use serde::ser::Serializer;
use serde::{Deserialize, Serialize};
use std::fmt;

/// A semantic version, written as "1.2.3" but also accepted as [1, 2, 3] or 7 (= 7.0.0).
#[derive(Debug, PartialEq)]
struct Version {
    major: u32,
    minor: u32,
    patch: u32,
}

impl Serialize for Version {
    fn serialize<S: Serializer>(&self, s: S) -> Result<S::Ok, S::Error> {
        s.collect_str(&format_args!("{}.{}.{}", self.major, self.minor, self.patch))
    }
}

struct VersionVisitor;

impl<'de> Visitor<'de> for VersionVisitor {
    type Value = Version;

    // Used in error messages: "invalid type: ..., expected <this>"
    fn expecting(&self, f: &mut fmt::Formatter) -> fmt::Result {
        f.write_str("a version as \"x.y.z\", [x, y, z] or an integer")
    }

    fn visit_str<E: de::Error>(self, v: &str) -> Result<Version, E> {
        let parts: Vec<&str> = v.split('.').collect();
        let [a, b, c] = parts.as_slice() else {
            return Err(E::invalid_value(de::Unexpected::Str(v), &self));
        };
        let num = |s: &str| s.parse::<u32>().map_err(E::custom);
        Ok(Version { major: num(a)?, minor: num(b)?, patch: num(c)? })
    }

    fn visit_u64<E: de::Error>(self, v: u64) -> Result<Version, E> {
        let major = u32::try_from(v).map_err(E::custom)?;
        Ok(Version { major, minor: 0, patch: 0 })
    }

    fn visit_seq<A: de::SeqAccess<'de>>(self, mut seq: A) -> Result<Version, A::Error> {
        let mut next = |i| -> Result<u32, A::Error> {
            seq.next_element()?.ok_or_else(|| de::Error::invalid_length(i, &self))
        };
        Ok(Version { major: next(0)?, minor: next(1)?, patch: next(2)? })
    }
}

impl<'de> Deserialize<'de> for Version {
    fn deserialize<D: Deserializer<'de>>(d: D) -> Result<Self, D::Error> {
        // JSON is self-describing, so let the input decide which visit_* runs
        d.deserialize_any(VersionVisitor)
    }
}

fn main() {
    for input in [r#""1.2.3""#, "[4, 5, 6]", "7", r#""1.2""#, "true", "[1]"] {
        match serde_json::from_str::<Version>(input) {
            Ok(v) => println!("{input:>9} -> {v:?} -> {}", serde_json::to_string(&v).unwrap()),
            Err(e) => println!("{input:>9} -> error: {e}"),
        }
    }
}
```

```console
$ cd serde-demo
$ cargo run -q --bin manual
  "1.2.3" -> Version { major: 1, minor: 2, patch: 3 } -> "1.2.3"
[4, 5, 6] -> Version { major: 4, minor: 5, patch: 6 } -> "4.5.6"
        7 -> Version { major: 7, minor: 0, patch: 0 } -> "7.0.0"
    "1.2" -> error: invalid value: string "1.2", expected a version as "x.y.z", [x, y, z] or an integer at line 1 column 5
     true -> error: invalid type: boolean `true`, expected a version as "x.y.z", [x, y, z] or an integer at line 1 column 4
      [1] -> error: invalid length 1, expected a version as "x.y.z", [x, y, z] or an integer at line 1 column 3
```


The visitor only implements the `visit_*` methods for inputs it accepts; for everything else the default implementation produces the "invalid type: ..., expected ..." error using `expecting()`. Hand-written impls are rare in application code; reach for `serde_with`, a `with` module or `try_from` (next) first.

### 2.7 Validating while deserializing: `try_from` and newtypes

*Parse, don't validate*: if a value can only be valid in some shapes, make a type that can only hold valid values, and let Serde construct it through a checked conversion. `#[serde(try_from = "T")]` deserializes a `T` first and then calls `TryFrom<T>`; `#[serde(into = "T")]` (or `transparent`) does the reverse when writing.

```rust
// file: serde-demo/src/bin/try_from.rs
use serde::{Deserialize, Serialize};

/// A SKU like "BOOK-12": uppercase letters, a dash, digits.
#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
#[serde(try_from = "String", into = "String")]
struct Sku(String);

impl TryFrom<String> for Sku {
    type Error = String; // any Display type works
    fn try_from(s: String) -> Result<Self, Self::Error> {
        let ok = s.split_once('-').is_some_and(|(a, b)| {
            !a.is_empty()
                && a.chars().all(|c| c.is_ascii_uppercase())
                && !b.is_empty()
                && b.chars().all(|c| c.is_ascii_digit())
        });
        if ok { Ok(Sku(s)) } else { Err(format!("invalid SKU {s:?}")) }
    }
}

impl From<Sku> for String {
    fn from(s: Sku) -> String {
        s.0
    }
}

/// A quantity between 1 and 999.
#[derive(Debug, Clone, Copy, Serialize, Deserialize)]
#[serde(try_from = "u32")]
struct Quantity(u32);

impl TryFrom<u32> for Quantity {
    type Error = &'static str;
    fn try_from(n: u32) -> Result<Self, Self::Error> {
        if (1..=999).contains(&n) { Ok(Quantity(n)) } else { Err("quantity must be 1..=999") }
    }
}

/// A newtype that is just its inner value on the wire.
#[derive(Debug, Serialize, Deserialize)]
#[serde(transparent)]
struct CustomerId(u64);

#[allow(dead_code)]
#[derive(Debug, Deserialize)]
struct Line {
    customer: CustomerId,
    sku: Sku,
    quantity: Quantity,
}

fn main() {
    for input in [
        r#"{"customer": 1, "sku": "BOOK-12", "quantity": 2}"#,
        r#"{"customer": 1, "sku": "book-12", "quantity": 2}"#,
        r#"{"customer": 1, "sku": "BOOK-12", "quantity": 0}"#,
    ] {
        match serde_json::from_str::<Line>(input) {
            Ok(line) => println!("ok: {line:?}"),
            Err(e) => println!("error: {e}"),
        }
    }
    println!("{}", serde_json::to_string(&Sku("PEN-1".into())).unwrap());
}
```

```console
$ cd serde-demo
$ cargo run -q --bin try_from
ok: Line { customer: CustomerId(1), sku: Sku("BOOK-12"), quantity: Quantity(2) }
error: invalid SKU "book-12" at line 1 column 32
error: quantity must be 1..=999 at line 1 column 48
"PEN-1"
```

Once a `Line` exists, its `sku` *is* valid; no other code has to check it again. This is the cheapest and most robust form of input validation in a Rust service. For many-rule validation with error lists per field (like Bean Validation or DataAnnotations), the `validator` and `garde` crates add a `#[derive(Validate)]`; [section 5](#5-axum-extractors) shows how to run validation in an extractor.

### 2.8 Generic types and `DeserializeOwned`

A generic wrapper such as an API envelope needs bounds. The derive infers them (`T: Serialize` for `Serialize`, `T: Deserialize<'de>` for `Deserialize`), so usually you write nothing. When you write a function that deserializes into a caller-chosen type, the bound you almost always want is `DeserializeOwned`:

```rust
// file: serde-demo/src/bin/generic.rs
use serde::de::DeserializeOwned;
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
struct Page<T> {
    items: Vec<T>,
    total: u64,
}

#[derive(Debug, Serialize, Deserialize)]
struct Order {
    id: u64,
}

/// T must not borrow from `text`, because `text` is dropped when we return.
fn parse<T: DeserializeOwned>(text: String) -> Result<T, serde_json::Error> {
    serde_json::from_str(&text)
}

fn main() -> Result<(), serde_json::Error> {
    let page: Page<Order> = parse(r#"{"items":[{"id":1},{"id":2}],"total":2}"#.to_string())?;
    println!("{page:?}");
    println!("{}", serde_json::to_string(&Page { items: vec!["a", "b"], total: 2 })?);
    Ok(())
}
```

```console
$ cd serde-demo
$ cargo run -q --bin generic
Page { items: [Order { id: 1 }, Order { id: 2 }], total: 2 }
{"items":["a","b"],"total":2}
```

`DeserializeOwned` means "`Deserialize<'de>` for every lifetime `'de`", that is, the result does not borrow from the input. That brings us to borrowing.

### 2.9 Zero-copy deserialization: borrowing from the input

The `'de` lifetime in `Deserialize<'de>` is the lifetime of the input. A struct can borrow strings directly from the JSON text instead of allocating new `String`s:

```rust
// file: serde-demo/src/bin/borrow.rs
use serde::Deserialize;
use std::borrow::Cow;

#[derive(Debug, Deserialize)]
struct Event<'a> {
    kind: &'a str, // borrowed: fails if the JSON string contains escapes
    #[serde(borrow)] // needed for Cow: borrow when possible, own when not
    message: Cow<'a, str>,
}

fn main() {
    let input = String::from(r#"{"kind":"order.paid","message":"plain text"}"#);
    let e: Event = serde_json::from_str(&input).unwrap();
    let borrowed = matches!(e.message, Cow::Borrowed(_));
    println!("{} {:?} borrowed={borrowed}", e.kind, e.message);

    // "\n" in the JSON must be unescaped, so Cow switches to an owned String
    let input = String::from(r#"{"kind":"order.paid","message":"two\nlines"}"#);
    let e: Event = serde_json::from_str(&input).unwrap();
    println!("{:?} borrowed={}", e.message, matches!(e.message, Cow::Borrowed(_)));

    // ...but a plain &str cannot hold an unescaped copy: this is an error
    let input = String::from(r#"{"kind":"order\/paid","message":"x"}"#);
    println!("{}", serde_json::from_str::<Event>(&input).unwrap_err());

    // from_reader cannot borrow at all (the bytes are not kept): use owned types there
}
```

```console
$ cd serde-demo
$ cargo run -q --bin borrow
order.paid "plain text" borrowed=true
"two\nlines" borrowed=false
invalid type: string "order/paid", expected a borrowed string at line 1 column 21
```

Rules of thumb:

- Use owned types (`String`, `Vec<T>`) by default. They work with every input source (`from_reader`, a request body that is dropped after parsing, a value sent to another task).
- Borrow (`&'a str`, `&'a [u8]`, `Cow<'a, str>` with `#[serde(borrow)]`) when you parse a lot of large inputs that stay alive while you use the result, such as log processing. `Cow` is the safe choice for strings because JSON escapes force a copy.
- A struct that borrows from the input implements `Deserialize<'a>` but not `DeserializeOwned`, so it cannot be used with APIs that require `DeserializeOwned` (for example `reqwest::Response::json` or axum's `Json` extractor).

## 3. HTTP clients with reqwest

[`reqwest`](https://docs.rs/reqwest) is the standard async HTTP client. It is built on hyper, handles TLS (rustls by default since 0.13), connection pooling, redirects, proxies, compression, cookies and JSON. This section uses a small local server so that every example runs without the internet; the server is itself an axum app with some deliberately misbehaving endpoints.

```toml
# file: http-client/Cargo.toml
[package]
name = "http-client"
version = "0.1.0"
edition = "2024"

[dependencies]
reqwest = { version = "0.13.5", features = ["json", "query", "stream"] }
reqwest-middleware = "0.5.2"
reqwest-retry = "0.9.1"
tokio = { version = "1.54.1", features = ["full"] }
serde = { version = "1.0.230", features = ["derive"] }
serde_json = "1.0.157"
futures = "0.3.34"
thiserror = "2.0.21"
axum = "0.8.9"
```

Features matter with reqwest: `.json()` needs the `json` feature, `.query()` the `query` feature, `.form()` the `form` feature, `bytes_stream()` the `stream` feature, and `.blocking` the `blocking` feature. If you get "no method named `json` found", a feature is missing. The default features include TLS (rustls with the aws-lc-rs crypto provider), HTTP/2 and system proxy support.

The test server (you do not need to study it now; [section 4](#4-axum-routing-handlers-and-responses) explains axum):

```rust
// file: http-client/src/bin/server.rs
use axum::{
    Json, Router,
    extract::{Path, State},
    http::StatusCode,
    routing::{get, post},
};
use serde_json::{Value, json};
use std::sync::{Arc, atomic::{AtomicU32, Ordering}};
use std::time::Duration;

#[tokio::main]
async fn main() {
    let flaky_calls = Arc::new(AtomicU32::new(0));
    let app = Router::new()
        .route("/orders/{id}", get(get_order))
        .route("/orders", post(|Json(body): Json<Value>| async move {
            (StatusCode::CREATED, Json(json!({"id": 100, "received": body})))
        }))
        .route("/slow", get(|| async {
            tokio::time::sleep(Duration::from_secs(3)).await;
            "finally"
        }))
        // Fails with 503 twice, then succeeds; resets every 3 calls.
        .route("/flaky", get(|State(calls): State<Arc<AtomicU32>>| async move {
            let n = calls.fetch_add(1, Ordering::SeqCst) % 3;
            if n < 2 { (StatusCode::SERVICE_UNAVAILABLE, format!("try again ({n})")) }
            else { (StatusCode::OK, "ok after retries".to_string()) }
        }))
        .route("/lines", get(|| async {
            (1..=5).map(|i| format!("line {i}\n")).collect::<String>()
        }))
        .with_state(flaky_calls);
    let listener = tokio::net::TcpListener::bind("127.0.0.1:52810").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}

async fn get_order(Path(id): Path<u64>) -> Result<Json<Value>, (StatusCode, Json<Value>)> {
    if id == 7 {
        Ok(Json(json!({"id": 7, "customer": "ada", "status": "Paid", "total_cents": 2500})))
    } else {
        Err((StatusCode::NOT_FOUND, Json(json!({"error": format!("order {id} not found")}))))
    }
}
```

### 3.1 GET, POST and JSON

```rust
// file: http-client/src/bin/basics.rs
use serde::{Deserialize, Serialize};

#[allow(dead_code)] // fields are only printed with {:?}
#[derive(Debug, Deserialize)]
struct Order {
    id: u64,
    customer: String,
    status: String,
    total_cents: i64,
}

#[derive(Serialize)]
struct NewOrder<'a> {
    customer: &'a str,
    skus: &'a [&'a str],
}

#[tokio::main]
async fn main() -> Result<(), reqwest::Error> {
    // One Client for the whole program: it owns the connection pool.
    let client = reqwest::Client::new();
    let base = "http://127.0.0.1:52810";

    // GET + decode JSON into a typed struct
    let order: Order = client.get(format!("{base}/orders/7")).send().await?.json().await?;
    println!("{order:?}");

    // The response object: status, headers, then the body (consumed once)
    let resp = client.get(format!("{base}/orders/7")).send().await?;
    println!("{} {:?}", resp.status(), resp.headers()["content-type"]);
    let text = resp.text().await?;
    println!("{text}");

    // POST a JSON body, with a header and query parameters
    let created: serde_json::Value = client
        .post(format!("{base}/orders"))
        .query(&[("dry_run", "false")])
        .header("x-request-id", "abc-123")
        .bearer_auth("secret-token")
        .json(&NewOrder { customer: "ada", skus: &["BOOK-1"] })
        .send()
        .await?
        .json()
        .await?;
    println!("{created}");
    Ok(())
}
```

```console
$ cd http-client
$ cargo build -q --bins
$ cargo run -q --bin server &
$ curl -s -o /dev/null http://127.0.0.1:52810/lines
$ cargo run -q --bin basics
Order { id: 7, customer: "ada", status: "Paid", total_cents: 2500 }
200 OK "application/json"
{"customer":"ada","id":7,"status":"Paid","total_cents":2500}
{"id":100,"received":{"customer":"ada","skus":["BOOK-1"]}}
```

Two rules that prevent most reqwest problems:

1. **Create one `Client` and reuse it** (clone it freely: it is an `Arc` inside). Every `Client::new()` creates a new connection pool and a new TLS configuration; creating one per request is slow and can exhaust sockets.
2. **A non-2xx status is not an error.** `send()` returns `Ok` for a `404` or a `500`; only network failures, timeouts and similar problems are `Err`. Call `error_for_status()` or check `status()` yourself, as the next example shows.

### 3.2 Errors

```rust
// file: http-client/src/bin/errors.rs
use serde::Deserialize;

#[derive(Debug, Deserialize)]
struct ApiError {
    error: String,
}

/// The errors of our little API client, with the cases callers care about.
#[derive(Debug, thiserror::Error)]
enum ClientError {
    #[error("not found: {0}")]
    NotFound(String),
    #[error("server returned {status}: {body}")]
    Status { status: reqwest::StatusCode, body: String },
    #[error("transport error: {0}")]
    Transport(#[from] reqwest::Error),
}

async fn get_order(client: &reqwest::Client, id: u64) -> Result<serde_json::Value, ClientError> {
    let resp = client.get(format!("http://127.0.0.1:52810/orders/{id}")).send().await?;
    let status = resp.status();
    if status.is_success() {
        return Ok(resp.json().await?);
    }
    if status == reqwest::StatusCode::NOT_FOUND {
        // Read the error body the API sends, falling back to the raw text
        let body = resp.text().await?;
        let msg = serde_json::from_str::<ApiError>(&body).map(|e| e.error).unwrap_or(body);
        return Err(ClientError::NotFound(msg));
    }
    Err(ClientError::Status { status, body: resp.text().await? })
}

#[tokio::main]
async fn main() {
    let client = reqwest::Client::new();

    // 1. error_for_status turns 4xx/5xx into reqwest::Error
    let err = client
        .get("http://127.0.0.1:52810/orders/1")
        .send()
        .await
        .unwrap()
        .error_for_status()
        .unwrap_err();
    println!("error_for_status: {err}");
    println!("  status={:?} is_status={}", err.status(), err.is_status());

    // 2. A typed error enum for callers
    for id in [7, 1] {
        match get_order(&client, id).await {
            Ok(v) => println!("order {id}: {v}"),
            Err(e) => println!("order {id}: {e}"),
        }
    }

    // 3. Connection refused: nothing listens on port 52819
    let err = client.get("http://127.0.0.1:52819/").send().await.unwrap_err();
    println!("is_connect={} is_timeout={}", err.is_connect(), err.is_timeout());
    println!("{err}");
    // The Display of reqwest::Error is short; the cause chain has the details
    let mut source = std::error::Error::source(&err);
    while let Some(cause) = source {
        println!("  caused by: {cause}");
        source = cause.source();
    }

    // 4. Decoding errors are reqwest errors too
    let err = client
        .get("http://127.0.0.1:52810/lines")
        .send()
        .await
        .unwrap()
        .json::<serde_json::Value>()
        .await
        .unwrap_err();
    println!("is_decode={} {err}", err.is_decode());
}
```

```console
$ cd http-client
$ cargo run -q --bin server &
$ curl -s -o /dev/null http://127.0.0.1:52810/lines
$ cargo run -q --bin errors
error_for_status: HTTP status client error (404 Not Found) for url (http://127.0.0.1:52810/orders/1)
  status=Some(404) is_status=true
order 7: {"customer":"ada","id":7,"status":"Paid","total_cents":2500}
order 1: not found: order 1 not found
is_connect=true is_timeout=false
error sending request for url (http://127.0.0.1:52819/)
  caused by: client error (Connect)
  caused by: tcp connect error
  caused by: Connection refused (os error 111)
is_decode=true error decoding response body for url (http://127.0.0.1:52810/lines)
```

`reqwest::Error` has predicates for every category: `is_connect()`, `is_timeout()`, `is_status()`, `is_decode()`, `is_body()`, `is_request()`, `is_redirect()`, plus `status()` and `url()`. Use them to decide whether a failure is worth retrying. The cause chain (walk `source()`, or print an `anyhow::Error` with `{:#}`) holds the low-level reason, such as the OS error.

### 3.3 Timeouts

There are three independent timeouts, and by default **none** of them is set: a request to a server that never answers waits forever.

```rust
// file: http-client/src/bin/timeouts.rs
use std::time::{Duration, Instant};

#[tokio::main]
async fn main() -> Result<(), reqwest::Error> {
    let client = reqwest::Client::builder()
        .connect_timeout(Duration::from_secs(2)) // TCP + TLS handshake only
        .timeout(Duration::from_secs(10)) // whole request: connect + send + read body
        .read_timeout(Duration::from_secs(5)) // max silence between two reads
        .pool_idle_timeout(Duration::from_secs(90))
        .user_agent("orders-client/1.0")
        .build()?;

    // A per-request timeout overrides the client-wide one
    let start = Instant::now();
    let err = client
        .get("http://127.0.0.1:52810/slow")
        .timeout(Duration::from_millis(500))
        .send()
        .await
        .unwrap_err();
    println!("is_timeout={} after ~{} ms", err.is_timeout(), start.elapsed().as_millis() / 100 * 100);

    // An outer tokio::time::timeout works for any future, e.g. several requests together
    let res = tokio::time::timeout(Duration::from_millis(300), client.get("http://127.0.0.1:52810/slow").send()).await;
    println!("tokio timeout elapsed: {}", res.is_err());

    // With enough time it succeeds
    let body = client.get("http://127.0.0.1:52810/slow").send().await?.text().await?;
    println!("{body}");
    Ok(())
}
```

```console
$ cd http-client
$ cargo run -q --bin server &
$ curl -s -o /dev/null http://127.0.0.1:52810/lines
$ cargo run -q --bin timeouts
is_timeout=true after ~500 ms
tokio timeout elapsed: true
finally
```

Set at least `connect_timeout` and `timeout` on every client used by a service. When the outer `tokio::time::timeout` fires, it simply drops the request future, which cancels the request (see cancellation in [guide 05](05-concurrency-and-async.md)).

### 3.4 Retries with backoff

Retry only what is safe and likely to succeed next time: connection errors, timeouts, `429 Too Many Requests`, `502`, `503`, `504`, and only for idempotent requests (`GET`, `PUT`, `DELETE`, or a `POST` with an idempotency key). Wait longer after each failure (*exponential backoff*), add randomness (*jitter*) so clients do not retry in lockstep, and stop after a limit.

A hand-written loop shows the logic:

```rust
// file: http-client/src/bin/retry_manual.rs
use std::time::Duration;

fn retryable(result: &Result<reqwest::Response, reqwest::Error>) -> bool {
    match result {
        Ok(r) => matches!(r.status().as_u16(), 429 | 502 | 503 | 504),
        Err(e) => e.is_connect() || e.is_timeout(),
    }
}

async fn get_with_retry(client: &reqwest::Client, url: &str) -> Result<reqwest::Response, reqwest::Error> {
    let max_attempts = 4;
    let mut delay = Duration::from_millis(100);
    for attempt in 1.. {
        let result = client.get(url).send().await;
        if attempt == max_attempts || !retryable(&result) {
            return result;
        }
        let why = match &result {
            Ok(r) => r.status().to_string(),
            Err(e) => e.to_string(),
        };
        println!("attempt {attempt} failed ({why}), retrying in {delay:?}");
        tokio::time::sleep(delay).await;
        delay *= 2; // exponential backoff (add jitter in production)
    }
    unreachable!()
}

#[tokio::main]
async fn main() -> Result<(), reqwest::Error> {
    let client = reqwest::Client::new();
    let resp = get_with_retry(&client, "http://127.0.0.1:52810/flaky").await?;
    println!("{} {}", resp.status(), resp.text().await?);
    Ok(())
}
```

```console
$ cd http-client
$ cargo run -q --bin server &
$ curl -s -o /dev/null http://127.0.0.1:52810/lines
$ cargo run -q --bin retry_manual
attempt 1 failed (503 Service Unavailable), retrying in 100ms
attempt 2 failed (503 Service Unavailable), retrying in 200ms
200 OK ok after retries
```

In production, use the `reqwest-middleware` and `reqwest-retry` crates: they wrap a `Client` in a middleware chain and apply an exponential backoff policy with jitter to transient failures (connection errors, timeouts, 408, 429, 5xx).

```rust
// file: http-client/src/bin/retry_middleware.rs
use reqwest_middleware::ClientBuilder;
use reqwest_retry::{RetryTransientMiddleware, policies::ExponentialBackoff};
use std::time::Duration;

#[tokio::main]
async fn main() {
    let policy = ExponentialBackoff::builder()
        .retry_bounds(Duration::from_millis(50), Duration::from_secs(2))
        .build_with_max_retries(3);

    let client = ClientBuilder::new(reqwest::Client::new())
        .with(RetryTransientMiddleware::new_with_policy(policy))
        .build(); // a ClientWithMiddleware: same request-builder API

    let resp = client.get("http://127.0.0.1:52810/flaky").send().await.unwrap();
    println!("{} {}", resp.status(), resp.text().await.unwrap());

    // When retries run out, you get the last response or error
    let err = client.get("http://127.0.0.1:52819/").send().await.unwrap_err();
    println!("{err}");
}
```

```console
$ cd http-client
$ cargo run -q --bin server &
$ curl -s -o /dev/null http://127.0.0.1:52810/lines
$ cargo run -q --bin retry_middleware
200 OK ok after retries
Request failed after 3 retries
```

`reqwest_middleware::Error` wraps either a `reqwest::Error` or an error from a middleware. The same chain is where you add tracing (`reqwest-tracing`), authentication headers or caching. For a circuit breaker, combine a client with `tower` layers or keep a failure counter of your own; there is no dominant crate.

### 3.5 Concurrency and streaming

```rust
// file: http-client/src/bin/concurrent.rs
use futures::{StreamExt, TryStreamExt, stream};

#[tokio::main]
async fn main() -> Result<(), reqwest::Error> {
    let client = reqwest::Client::new();

    // Many requests, at most 4 in flight at a time, results in completion order
    let ids = [7, 1, 7, 2, 7];
    let statuses: Vec<(u64, u16)> = stream::iter(ids)
        .map(|id| {
            let client = client.clone(); // cheap: Arc inside
            async move {
                let r = client.get(format!("http://127.0.0.1:52810/orders/{id}")).send().await?;
                Ok::<_, reqwest::Error>((id, r.status().as_u16()))
            }
        })
        .buffer_unordered(4)
        .try_collect()
        .await?;
    let mut sorted = statuses.clone();
    sorted.sort();
    println!("{sorted:?}");

    // Two different requests at the same time
    let (a, b) = tokio::join!(
        client.get("http://127.0.0.1:52810/orders/7").send(),
        client.get("http://127.0.0.1:52810/lines").send(),
    );
    println!("{} {}", a?.status(), b?.status());

    // Stream a large body chunk by chunk instead of buffering it
    let mut body = client.get("http://127.0.0.1:52810/lines").send().await?.bytes_stream();
    let mut total = 0;
    while let Some(chunk) = body.next().await {
        total += chunk?.len();
    }
    println!("streamed {total} bytes");
    Ok(())
}
```

```console
$ cd http-client
$ cargo run -q --bin server &
$ curl -s -o /dev/null http://127.0.0.1:52810/lines
$ cargo run -q --bin concurrent
[(1, 404), (2, 404), (7, 200), (7, 200), (7, 200)]
200 OK 200 OK
streamed 35 bytes
```

`buffer_unordered(n)` is the idiomatic way to bound concurrency; spawning one task per request without a limit can overwhelm the server and your own file descriptors. `futures::future::join_all` is fine for a handful of requests. For scripts and CLIs without Tokio, the `blocking` feature gives `reqwest::blocking::Client` with the same API; the small `ureq` crate is an alternative with no async runtime at all.

## 4. Axum: routing, handlers and responses

[Axum](https://docs.rs/axum) is the web framework maintained by the Tokio team. Its core ideas:

- A **`Router`** maps a path and an HTTP method to a **handler**.
- A **handler** is an `async fn` whose arguments are **extractors** (types that know how to build themselves from the request) and whose return type implements **`IntoResponse`**. There are no annotations, no reflection and no base classes: the compiler checks every handler signature.
- Everything is a **`tower::Service`**, so middleware is a `tower::Layer` ([section 8](#8-middleware-with-tower-and-tower-http)).

Sections 4 to 9 share one project with one binary per topic:

```toml
# file: axum-demo/Cargo.toml
[package]
name = "axum-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
axum = { version = "0.8.9", features = ["macros"] }
axum-extra = { version = "0.12.6", features = ["typed-header"] }
tokio = { version = "1.54.1", features = ["full"] }
tokio-util = "0.7.20"
tower = { version = "0.5.3", features = ["util", "limit", "timeout", "buffer"] }
tower-http = { version = "0.7.1", features = ["trace", "cors", "compression-gzip", "timeout", "request-id", "limit", "catch-panic", "set-header", "util"] }
serde = { version = "1.0.230", features = ["derive"] }
serde_json = "1.0.157"
thiserror = "2.0.21"
anyhow = "1.0.105"
tracing = "0.1.44"
tracing-subscriber = { version = "0.3.23", features = ["env-filter"] }
uuid = { version = "1.29.3", features = ["v4", "serde"] }
validator = { version = "0.21.0", features = ["derive"] }
```

The `macros` feature of axum enables `#[debug_handler]` (better error messages, [4.4](#44-when-a-handler-does-not-compile-debug_handler)) and `#[derive(FromRequest)]`.

### 4.1 Routes and methods

```rust
// file: axum-demo/src/bin/routing.rs
use axum::{
    Router,
    extract::Path,
    http::{StatusCode, Uri},
    routing::{any, get, post},
};

async fn list_orders() -> &'static str {
    "list orders\n"
}
async fn create_order() -> (StatusCode, &'static str) {
    (StatusCode::CREATED, "created\n")
}
async fn get_order(Path(id): Path<u64>) -> String {
    format!("order {id}\n")
}
async fn delete_order(Path(id): Path<u64>) -> String {
    format!("deleted {id}\n")
}
async fn item(Path((order_id, line)): Path<(u64, u32)>) -> String {
    format!("order {order_id}, line {line}\n")
}
async fn static_file(Path(path): Path<String>) -> String {
    format!("file: {path}\n")
}
async fn not_found(uri: Uri) -> (StatusCode, String) {
    (StatusCode::NOT_FOUND, format!("nothing at {uri}\n"))
}

fn orders_routes() -> Router {
    Router::new()
        // one path, several methods: chain them on the MethodRouter
        .route("/", get(list_orders).post(create_order))
        // {id} is a path parameter
        .route("/{id}", get(get_order).delete(delete_order))
        .route("/{id}/items/{line}", get(item))
}

#[tokio::main]
async fn main() {
    let api = Router::new()
        .nest("/orders", orders_routes()) // mounts under a prefix
        .route("/health", get(|| async { "ok\n" })); // closures work as handlers

    let app = Router::new()
        .nest("/api/v1", api)
        .route("/static/{*path}", get(static_file)) // {*path}: wildcard, rest of the path
        .route("/echo", any(|body: String| async move { body })) // any method
        .merge(Router::new().route("/version", post(|| async { "1.0\n" }))) // combine routers
        .fallback(not_found); // instead of the empty 404

    let listener = tokio::net::TcpListener::bind("127.0.0.1:52820").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

```console
$ cd axum-demo
$ cargo build -q --bins
$ cargo run -q --bin routing &
$ curl -s http://127.0.0.1:52820/api/v1/health
ok
$ curl -s http://127.0.0.1:52820/api/v1/orders
list orders
$ curl -s -X POST -w '%{http_code}\n' http://127.0.0.1:52820/api/v1/orders
created
201
$ curl -s http://127.0.0.1:52820/api/v1/orders/42/items/3
order 42, line 3
$ curl -s -X DELETE http://127.0.0.1:52820/api/v1/orders/42
deleted 42
$ curl -s http://127.0.0.1:52820/static/css/site/main.css
file: css/site/main.css
$ curl -s -X PUT -d 'hello' http://127.0.0.1:52820/echo; echo
hello
$ curl -s http://127.0.0.1:52820/nothing/here
nothing at /nothing/here
$ curl -s -i -X PUT http://127.0.0.1:52820/api/v1/orders/42
HTTP/1.1 405 Method Not Allowed
allow: GET,HEAD,DELETE
content-length: 0
date: <any>
$ curl -s -i http://127.0.0.1:52820/api/v1/orders/abc
HTTP/1.1 400 Bad Request
content-type: text/plain; charset=utf-8
content-length: 42
date: <any>

Invalid URL: Cannot parse `abc` to a `u64`
```

What the last two requests show:

- A path that exists with the wrong method gets **`405 Method Not Allowed`** with an `allow` header listing the methods that do exist, not the fallback.
- A path parameter that does not parse into the declared type (`abc` into `u64`) is rejected with **`400 Bad Request`** and a plain-text explanation before your handler runs. [Section 7](#7-error-handling) shows how to turn such rejections into JSON.

Routing rules worth knowing:

| Rule | Detail |
|---|---|
| Path syntax | `/{id}` captures one segment, `/{*rest}` captures the rest (axum 0.8; older versions used `/:id` and `/*rest`, which now panic at startup with a message telling you the new syntax) |
| Overlapping routes | `/orders/new` and `/orders/{id}` can coexist: static segments win. Two identical routes panic at startup |
| `nest(prefix, router)` | prefixes every route; the nested router's fallback applies inside it |
| `merge(router)` | union of two routers at the same level; used to split routes across modules |
| Trailing slash | `/orders` and `/orders/` are **different** routes; `tower-http`'s `NormalizePathLayer` can trim slashes |
| `route_service(path, svc)` | mounts any `tower::Service`, for example `tower_http::services::ServeDir` for static files |
| Startup panics | invalid or conflicting routes panic when the router is *built*, so a test that builds the app catches them |

### 4.2 Responses: `IntoResponse`

A handler can return anything that implements `IntoResponse`. The building blocks combine in tuples: an optional status code first, then optional headers (parts), then the body.

```rust
// file: axum-demo/src/bin/responses.rs
use axum::{
    Json, Router,
    body::Body,
    http::{HeaderMap, HeaderValue, StatusCode, header},
    response::{Html, IntoResponse, Redirect, Response},
    routing::get,
};
use serde::Serialize;

#[derive(Serialize)]
struct Order {
    id: u64,
    status: &'static str,
}

#[tokio::main]
async fn main() {
    let app = Router::new()
        // Strings: text/plain; Html: text/html; Json: application/json
        .route("/text", get(|| async { String::from("plain\n") }))
        .route("/html", get(|| async { Html("<h1>Orders</h1>\n") }))
        .route("/json", get(|| async { Json(Order { id: 1, status: "new" }) }))
        // (status, body)
        .route("/created", get(|| async { (StatusCode::CREATED, Json(Order { id: 2, status: "new" })) }))
        // (status, headers, body): headers as an array of pairs
        .route("/headers", get(|| async {
            (
                StatusCode::ACCEPTED,
                [(header::LOCATION, "/orders/3"), (header::CACHE_CONTROL, "no-store")],
                "accepted\n",
            )
        }))
        // HeaderMap works too
        .route("/headermap", get(|| async {
            let mut h = HeaderMap::new();
            h.insert("x-total-count", HeaderValue::from_static("42"));
            (h, "with header map\n")
        }))
        .route("/redirect", get(|| async { Redirect::permanent("/json") }))
        .route("/empty", get(|| async { StatusCode::NO_CONTENT }))
        // Full control: build a Response by hand
        .route("/manual", get(|| async {
            Response::builder()
                .status(StatusCode::IM_A_TEAPOT)
                .header(header::CONTENT_TYPE, "text/plain")
                .body(Body::from("short and stout\n"))
                .unwrap()
        }))
        // Different types on different paths: return impl IntoResponse / Response
        .route("/either/{n}", get(either));

    let listener = tokio::net::TcpListener::bind("127.0.0.1:52821").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}

// Two branches with different types: convert each with .into_response()
async fn either(axum::extract::Path(n): axum::extract::Path<u32>) -> Response {
    if n % 2 == 0 {
        Json(serde_json::json!({ "even": n })).into_response()
    } else {
        (StatusCode::BAD_REQUEST, "odd numbers are not allowed\n").into_response()
    }
}
```

```console
$ cd axum-demo
$ cargo run -q --bin responses &
$ curl -s -i http://127.0.0.1:52821/json
HTTP/1.1 200 OK
content-type: application/json
content-length: 23
date: <any>

{"id":1,"status":"new"}
$ curl -s http://127.0.0.1:52821/html
<h1>Orders</h1>
$ curl -s -i http://127.0.0.1:52821/headers
HTTP/1.1 202 Accepted
content-type: text/plain; charset=utf-8
location: /orders/3
cache-control: no-store
content-length: 9
date: <any>

accepted
$ curl -s -i http://127.0.0.1:52821/headermap
HTTP/1.1 200 OK
content-type: text/plain; charset=utf-8
x-total-count: 42
content-length: 16
date: <any>

with header map
$ curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' http://127.0.0.1:52821/redirect
308 http://127.0.0.1:52821/json
$ curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:52821/empty
204
$ curl -s -w '%{http_code}\n' http://127.0.0.1:52821/manual
short and stout
418
$ curl -s http://127.0.0.1:52821/either/4; echo
{"even":4}
$ curl -s http://127.0.0.1:52821/either/3
odd numbers are not allowed
```

`impl IntoResponse` as a return type works only when all branches return the **same** concrete type; for different types call `.into_response()` on each and return `Response`, as `either` does. Returning `Result<T, E>` where both `T` and `E` implement `IntoResponse` is the standard way to handle errors ([section 7](#7-error-handling)).

### 4.3 Handlers are functions with rules

A function is a valid handler when:

1. it is an `async fn` (or a closure returning a future),
2. it takes **at most 16 arguments**, each an extractor,
3. **all arguments except the last** implement `FromRequestParts` (they only look at the method, URI, headers and extensions), and the **last** one may implement `FromRequest` (it may consume the **body**: `Json`, `String`, `Bytes`, `Form`, `Request`),
4. it returns something that implements `IntoResponse`,
5. the future it returns is `Send` (axum runs it on a multi-threaded runtime).

Rule 3 exists because the body is a stream that can be read only once. Rule 5 is the one that produces the most confusing errors: holding a `std::sync::MutexGuard` or an `Rc` across an `.await` makes the future non-`Send`.

### 4.4 When a handler does not compile: `#[debug_handler]`

When a function breaks one of these rules, the error appears where you call `get(handler)`, and it is a long message about `Handler<_, _>` not being implemented. `#[axum::debug_handler]` (feature `macros`) checks the handler itself and points at the real problem:

```rust
// file: axum-bad/src/main.rs
// ❌ does not compile: two body extractors, and the body extractor is not last
use axum::{Json, Router, routing::post};

#[axum::debug_handler]
async fn create(body: String, Json(v): Json<serde_json::Value>) -> String {
    format!("{body} {v}")
}

fn main() {
    let _app: Router = Router::new().route("/", post(create));
}
```

```toml
# file: axum-bad/Cargo.toml
[package]
name = "axum-bad"
version = "0.1.0"
edition = "2024"

[dependencies]
axum = { version = "0.8.9", features = ["macros"] }
serde_json = "1.0.157"
```

```console
$ cd axum-bad
$ cargo build -q 2>&1 | head -5
error: Can't have two extractors that consume the request body. `String` and `Json<_>` both do that.
 --> src/main.rs:6:17
  |
6 | async fn create(body: String, Json(v): Json<serde_json::Value>) -> String {
  |                 ^^^^
```

Without the attribute you would only get the second error that the compiler also prints: ``the trait bound `fn(String, Json<Value>) -> _ {create}: Handler<_, _>` is not satisfied``, pointing at `post(create)`, with a note suggesting `#[axum::debug_handler]`.

Add `#[debug_handler]` while you write a handler and remove it afterwards (it has no run-time cost, but it only works on plain functions, not on generic ones).

## 5. Axum extractors

An **extractor** is a type that implements `FromRequestParts<S>` or `FromRequest<S>` (where `S` is the state type). Axum calls the extractors of a handler one after the other; if one fails, its **rejection** (an `IntoResponse` error) is returned and the handler is never called.

### 5.1 The built-in extractors

```rust
// file: axum-demo/src/bin/extractors.rs
#![allow(dead_code)] // the demo structs are only printed with {:?}
use axum::{
    Form, Json, Router,
    body::Bytes,
    extract::{ConnectInfo, Path, Query, Request},
    http::{HeaderMap, Method, Uri, header},
    routing::{get, post},
};
use axum_extra::{TypedHeader, headers::UserAgent};
use serde::Deserialize;
use std::{collections::HashMap, net::SocketAddr};

#[derive(Debug, Deserialize)]
struct ItemPath {
    order_id: u64,
    line: u32,
}

#[derive(Debug, Deserialize)]
struct ListParams {
    status: Option<String>,
    #[serde(default = "default_page")]
    page: u32,
    #[serde(default)]
    tags: Vec<String>, // see the note below: this does not work as you hope
}
fn default_page() -> u32 {
    1
}

#[derive(Debug, Deserialize)]
struct NewOrder {
    customer: String,
    quantity: u32,
}

#[derive(Debug, Deserialize)]
struct Login {
    user: String,
    password: String,
}

#[tokio::main]
async fn main() {
    let app = Router::new()
        // Path into a struct: field names match the {names} in the route
        .route("/orders/{order_id}/items/{line}", get(|Path(p): Path<ItemPath>| async move {
            format!("{p:?}\n")
        }))
        // Query string into a struct
        .route("/orders", get(|Query(q): Query<ListParams>| async move { format!("{q:?}\n") }))
        // ...or into a map when you do not know the keys
        .route("/raw-query", get(|Query(q): Query<HashMap<String, String>>| async move {
            let mut keys: Vec<_> = q.into_iter().collect();
            keys.sort();
            format!("{keys:?}\n")
        }))
        // JSON body (requires content-type: application/json)
        .route("/json", post(|Json(o): Json<NewOrder>| async move { format!("{o:?}\n") }))
        // URL-encoded form body
        .route("/login", post(|Form(l): Form<Login>| async move {
            format!("user={} password_len={}\n", l.user, l.password.len())
        }))
        // Request metadata
        .route("/meta", get(|method: Method, uri: Uri, headers: HeaderMap| async move {
            let accept = headers.get(header::ACCEPT).and_then(|v| v.to_str().ok()).unwrap_or("-");
            format!("{method} {uri} accept={accept}\n")
        }))
        // A typed header from axum-extra
        .route("/ua", get(|TypedHeader(ua): TypedHeader<UserAgent>| async move {
            format!("user agent: {}\n", ua.as_str())
        }))
        // Optional extractors: missing header -> None instead of a rejection
        .route("/ua-opt", get(|ua: Option<TypedHeader<UserAgent>>| async move {
            format!("{:?}\n", ua.map(|TypedHeader(u)| u.to_string()))
        }))
        // Raw body as bytes or as a String (UTF-8 checked)
        .route("/bytes", post(|body: Bytes| async move { format!("{} bytes\n", body.len()) }))
        // The client address (needs into_make_service_with_connect_info below)
        .route("/ip", get(|ConnectInfo(addr): ConnectInfo<SocketAddr>| async move {
            format!("you are {}\n", addr.ip())
        }))
        // The whole request: full control, must be the last argument
        .route("/request", post(|req: Request| async move {
            let (parts, body) = req.into_parts();
            let bytes = axum::body::to_bytes(body, 1024).await.unwrap();
            format!("{} {} {} body bytes\n", parts.method, parts.uri.path(), bytes.len())
        }));

    let listener = tokio::net::TcpListener::bind("127.0.0.1:52822").await.unwrap();
    axum::serve(listener, app.into_make_service_with_connect_info::<SocketAddr>())
        .await
        .unwrap();
}
```

```console
$ cd axum-demo
$ cargo run -q --bin extractors &
$ curl -s http://127.0.0.1:52822/orders/7/items/2
ItemPath { order_id: 7, line: 2 }
$ curl -s 'http://127.0.0.1:52822/orders?status=paid'
ListParams { status: Some("paid"), page: 1, tags: [] }
$ curl -s 'http://127.0.0.1:52822/orders?page=3&tags=a'
Failed to deserialize query string: tags: invalid type: string "a", expected a sequence
$ curl -s 'http://127.0.0.1:52822/raw-query?b=2&a=1'
[("a", "1"), ("b", "2")]
$ curl -s -H 'content-type: application/json' -d '{"customer":"ada","quantity":2}' http://127.0.0.1:52822/json
NewOrder { customer: "ada", quantity: 2 }
$ curl -s -d 'user=ada&password=s3cret' http://127.0.0.1:52822/login
user=ada password_len=6
$ curl -s -H 'accept: text/plain' 'http://127.0.0.1:52822/meta?x=1'
GET /meta?x=1 accept=text/plain
$ curl -s -A 'demo/1.0' http://127.0.0.1:52822/ua
user agent: demo/1.0
$ curl -s -H 'user-agent:' http://127.0.0.1:52822/ua-opt
None
$ curl -s --data-binary 'hello' http://127.0.0.1:52822/bytes
5 bytes
$ curl -s http://127.0.0.1:52822/ip
you are 127.0.0.1
$ curl -s -d 'abc' http://127.0.0.1:52822/request
POST /request 3 body bytes
```

Notes on the built-ins:

- `Query` uses `serde_urlencoded`, which does **not** support sequences at all: as the third request shows, a `Vec` field fails as soon as the key is present, even once (`?tags=a`), and repeated keys (`?tags=a&tags=b`) fail too. For lists, use `axum_extra::extract::Query` (backed by `serde_html_form`, which supports repeated keys) or a comma-separated string.
- `Path<T>` for one parameter, `Path<(A, B)>` for several in order, or `Path<Struct>` by name.
- `Json<T>` needs `T: DeserializeOwned` (no borrowing from the body), checks the `content-type` header, and limits the body to **2 MB** by default (`DefaultBodyLimit` changes it).
- In curl, `-H 'user-agent:'` (name, colon, nothing) *removes* the header, while `-H 'user-agent;'` sends it with an empty value.
- `Option<E>` works for extractors that implement `OptionalFromRequestParts` (new in axum 0.8): `TypedHeader`, `Query`, `Path` and a few others. An optional extractor yields `None` when the thing is *missing* but still rejects when it is *present and invalid*. `Result<E, E::Rejection>` gives you the rejection to handle yourself.

### 5.2 Rejections: what the client sees

```console
$ cd axum-demo
$ cargo run -q --bin extractors &
$ curl -s -w ' [%{http_code}]\n' -d '{"customer":"ada","quantity":2}' http://127.0.0.1:52822/json
Expected request with `Content-Type: application/json` [415]
$ curl -s -w ' [%{http_code}]\n' -H 'content-type: application/json' -d '{"customer":"ada",' http://127.0.0.1:52822/json
Failed to parse the request body as JSON: EOF while parsing a value at line 1 column 18 [400]
$ curl -s -w ' [%{http_code}]\n' -H 'content-type: application/json' -d '{"customer":"ada","quantity":-1}' http://127.0.0.1:52822/json
Failed to deserialize the JSON body into the target type: quantity: invalid value: integer `-1`, expected u32 at line 1 column 31 [422]
$ curl -s -w ' [%{http_code}]\n' 'http://127.0.0.1:52822/orders?page=x'
Failed to deserialize query string: page: invalid digit found in string [400]
$ curl -s -w ' [%{http_code}]\n' -H 'user-agent:' http://127.0.0.1:52822/ua
Header of type `user-agent` was missing [400]
```

| Problem | Status | Rejection type |
|---|---|---|
| missing or wrong `content-type` for `Json` | 415 Unsupported Media Type | `JsonRejection::MissingJsonContentType` |
| malformed JSON (syntax error, truncated) | 400 Bad Request | `JsonRejection::JsonSyntaxError` |
| valid JSON, wrong shape or types | 422 Unprocessable Entity | `JsonRejection::JsonDataError` |
| bad query string or path parameter | 400 Bad Request | `QueryRejection`, `PathRejection` |
| missing required header | 400 Bad Request | `TypedHeaderRejection` |
| body larger than the limit | 413 Payload Too Large | `LengthLimitError` inside the rejection |

The bodies are plain text meant for developers. For an API you usually want JSON errors everywhere: [section 7](#7-error-handling) shows how.

### 5.3 Custom extractors

Writing your own extractor is how you move cross-cutting request logic out of handlers: authentication, pagination limits, validation, tenant resolution. Implement `FromRequestParts` when you only need headers, URI or extensions, and `FromRequest` when you need the body. Since axum 0.8 these traits use native `async fn` in traits, so no `#[async_trait]` attribute is needed.

```rust
// file: axum-demo/src/bin/custom_extractors.rs
#![allow(dead_code)] // the demo structs are only printed with {:?}
use axum::{
    Json, Router,
    extract::{FromRequest, FromRequestParts, Query, Request, rejection::JsonRejection},
    http::{StatusCode, request::Parts},
    response::{IntoResponse, Response},
    routing::{get, post},
};
use serde::{Deserialize, de::DeserializeOwned};
use serde_json::json;
use validator::Validate;

// ---------- 1. An API key from a header: FromRequestParts ----------

struct ApiKey(String);

impl<S: Send + Sync> FromRequestParts<S> for ApiKey {
    type Rejection = (StatusCode, Json<serde_json::Value>);

    async fn from_request_parts(parts: &mut Parts, _state: &S) -> Result<Self, Self::Rejection> {
        let key = parts
            .headers
            .get("x-api-key")
            .and_then(|v| v.to_str().ok())
            .ok_or((StatusCode::UNAUTHORIZED, Json(json!({"error": "missing x-api-key"}))))?;
        if !key.starts_with("key-") {
            return Err((StatusCode::FORBIDDEN, Json(json!({"error": "invalid api key"}))));
        }
        Ok(ApiKey(key.to_string()))
    }
}

// ---------- 2. Pagination with defaults and limits, reusing Query ----------

#[derive(Debug)]
struct Pagination {
    page: u32,
    per_page: u32,
}

impl<S: Send + Sync> FromRequestParts<S> for Pagination {
    type Rejection = Response;

    async fn from_request_parts(parts: &mut Parts, state: &S) -> Result<Self, Self::Rejection> {
        #[derive(Deserialize)]
        struct Raw {
            page: Option<u32>,
            per_page: Option<u32>,
        }
        // Delegate to an existing extractor, then post-process
        let Query(raw) = Query::<Raw>::from_request_parts(parts, state)
            .await
            .map_err(IntoResponse::into_response)?;
        Ok(Pagination {
            page: raw.page.unwrap_or(1).max(1),
            per_page: raw.per_page.unwrap_or(20).clamp(1, 100),
        })
    }
}

// ---------- 3. JSON + validation: FromRequest (consumes the body) ----------

struct ValidatedJson<T>(T);

impl<T, S> FromRequest<S> for ValidatedJson<T>
where
    T: DeserializeOwned + Validate,
    S: Send + Sync,
{
    type Rejection = Response;

    async fn from_request(req: Request, state: &S) -> Result<Self, Self::Rejection> {
        let Json(value) = Json::<T>::from_request(req, state).await.map_err(|e: JsonRejection| {
            (e.status(), Json(json!({"error": e.body_text()}))).into_response()
        })?;
        value.validate().map_err(|errors| {
            (StatusCode::UNPROCESSABLE_ENTITY, Json(json!({"error": "validation failed", "fields": errors})))
                .into_response()
        })?;
        Ok(ValidatedJson(value))
    }
}

#[derive(Debug, Deserialize, Validate)]
struct NewOrder {
    #[validate(length(min = 1, max = 50))]
    customer: String,
    #[validate(range(min = 1, max = 999))]
    quantity: u32,
    #[validate(email)]
    email: String,
}

#[tokio::main]
async fn main() {
    let app = Router::new()
        .route("/secret", get(|ApiKey(key): ApiKey| async move { format!("hello, {key}\n") }))
        .route("/orders", get(|p: Pagination| async move { format!("{p:?}\n") }))
        .route("/orders", post(|ValidatedJson(o): ValidatedJson<NewOrder>| async move {
            format!("{o:?}\n")
        }));
    let listener = tokio::net::TcpListener::bind("127.0.0.1:52823").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

```console
$ cd axum-demo
$ cargo run -q --bin custom_extractors &
$ curl -s -w ' [%{http_code}]\n' http://127.0.0.1:52823/secret
{"error":"missing x-api-key"} [401]
$ curl -s -w ' [%{http_code}]\n' -H 'x-api-key: nope' http://127.0.0.1:52823/secret
{"error":"invalid api key"} [403]
$ curl -s -H 'x-api-key: key-123' http://127.0.0.1:52823/secret
hello, key-123
$ curl -s 'http://127.0.0.1:52823/orders?page=0&per_page=500'
Pagination { page: 1, per_page: 100 }
$ curl -s -w ' [%{http_code}]\n' 'http://127.0.0.1:52823/orders?page=-1'
Failed to deserialize query string: page: invalid digit found in string [400]
$ curl -s -H 'content-type: application/json' -d '{"customer":"ada","quantity":3,"email":"ada@example.com"}' http://127.0.0.1:52823/orders
NewOrder { customer: "ada", quantity: 3, email: "ada@example.com" }
$ curl -s -w ' [%{http_code}]\n' -H 'content-type: application/json' -d '{"customer":"","quantity":0,"email":"nope"}' http://127.0.0.1:52823/orders
{"error":"validation failed","fields":{"customer":[{"code":"length","message":null,"params":{"max":50,"min":1,"value":""}}],"email":[{"code":"email","message":null,"params":{"value":"nope"}}],"quantity":[{"code":"range","message":null,"params":{"max":999,"min":1,"value":0}}]}} [422]
```

Design notes:

- A rejection type can be anything `IntoResponse`; `Response` is the most flexible, a dedicated error enum the most self-documenting.
- **Delegating** to existing extractors (`Query::from_request_parts`, `Json::from_request`) keeps custom extractors short.
- An extractor that needs application data (a database pool, a JWT key) reads it from the state: implement `FromRequestParts<AppState>` for your concrete state type, or use `FromRef` bounds so it works with any state that contains what it needs ([section 6](#6-application-state)).
- To make several extractors run once per request and share a result (for example the current user), compute it in a middleware and store it in the request **extensions**; extractors then read it with `Extension<T>` ([section 8](#8-middleware-with-tower-and-tower-http)).
- `#[derive(FromRequest)]` and `#[derive(FromRequestParts)]` (feature `macros`) generate an extractor that is a struct of other extractors, or a wrapper with a custom rejection: `#[derive(FromRequest)] #[from_request(via(Json), rejection(ApiError))] struct AppJson<T>(T);`. The orders service in [section 20](#20-the-orders-service-complete-project) uses this.

## 6. Application state

Handlers need shared things: a database pool, configuration, an HTTP client, caches. Axum passes them as **state**: one value of a type you choose, given to the router with `.with_state(state)` and extracted with `State<T>`. Axum **clones** the state for every request, so make it cheap to clone: put shared data behind `Arc`, and note that pools and clients (`PgPool`, `reqwest::Client`) are already `Arc`s inside.

```rust
// file: axum-demo/src/bin/state.rs
use axum::{
    Json, Router,
    extract::{FromRef, Path, State},
    http::StatusCode,
    routing::get,
};
use serde::{Deserialize, Serialize};
use std::{
    collections::HashMap,
    sync::{
        Arc, RwLock,
        atomic::{AtomicU64, Ordering},
    },
};

#[derive(Debug, Clone, Serialize, Deserialize)]
struct Order {
    id: u64,
    customer: String,
}

/// Read-only configuration, shared by all requests
#[derive(Debug)]
struct Settings {
    service_name: String,
    max_orders: usize,
}

/// The in-memory "database"
#[derive(Default)]
struct OrderStore {
    next_id: AtomicU64,
    orders: RwLock<HashMap<u64, Order>>,
}

/// The state: cheap to clone because every field is an Arc
#[derive(Clone)]
struct AppState {
    settings: Arc<Settings>,
    store: Arc<OrderStore>,
}

// FromRef lets a handler extract only the part it needs: State<Arc<Settings>>
impl FromRef<AppState> for Arc<Settings> {
    fn from_ref(state: &AppState) -> Self {
        state.settings.clone()
    }
}

async fn info(State(settings): State<Arc<Settings>>) -> String {
    format!("{} (max {} orders)\n", settings.service_name, settings.max_orders)
}

#[derive(Deserialize)]
struct NewOrder {
    customer: String,
}

async fn create(
    State(state): State<AppState>,
    Json(new): Json<NewOrder>,
) -> Result<(StatusCode, Json<Order>), (StatusCode, String)> {
    let mut orders = state.store.orders.write().unwrap();
    if orders.len() >= state.settings.max_orders {
        return Err((StatusCode::CONFLICT, "too many orders\n".into()));
    }
    let id = state.store.next_id.fetch_add(1, Ordering::Relaxed) + 1;
    let order = Order { id, customer: new.customer };
    orders.insert(id, order.clone());
    Ok((StatusCode::CREATED, Json(order)))
    // the write guard is dropped here, before the response is sent
}

async fn get_one(State(state): State<AppState>, Path(id): Path<u64>) -> Result<Json<Order>, StatusCode> {
    let orders = state.store.orders.read().unwrap();
    orders.get(&id).cloned().map(Json).ok_or(StatusCode::NOT_FOUND)
}

#[tokio::main]
async fn main() {
    let state = AppState {
        settings: Arc::new(Settings { service_name: "orders".into(), max_orders: 2 }),
        store: Arc::new(OrderStore::default()),
    };
    let app = Router::new()
        .route("/info", get(info))
        .route("/orders", axum::routing::post(create))
        .route("/orders/{id}", get(get_one))
        .with_state(state); // Router<AppState> becomes Router<()>: ready to serve
    let listener = tokio::net::TcpListener::bind("127.0.0.1:52824").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

```console
$ cd axum-demo
$ cargo run -q --bin state &
$ curl -s http://127.0.0.1:52824/info
orders (max 2 orders)
$ curl -s -H 'content-type: application/json' -d '{"customer":"ada"}' http://127.0.0.1:52824/orders; echo
{"id":1,"customer":"ada"}
$ curl -s -H 'content-type: application/json' -d '{"customer":"bob"}' http://127.0.0.1:52824/orders; echo
{"id":2,"customer":"bob"}
$ curl -s -w '[%{http_code}]\n' -H 'content-type: application/json' -d '{"customer":"eve"}' http://127.0.0.1:52824/orders
too many orders
[409]
$ curl -s http://127.0.0.1:52824/orders/2; echo
{"id":2,"customer":"bob"}
```

How the types work: `Router::new()` is a `Router<S>` whose state type is inferred from the handlers (`Router<AppState>` here). A router whose state is still missing cannot be served; `.with_state(state)` supplies it and returns a `Router<()>`. Calling `with_state` on a sub-router before `nest`/`merge` lets different parts of an app have different state types.

Choices you will face:

| Question | Recommendation |
|---|---|
| `State` or `Extension`? | Prefer `State`: it is type-checked at compile time. `Extension<T>` (set with `.layer(Extension(value))`) is checked at run time and fails with a `500` if you forget the layer; use it for per-request data inserted by middleware |
| Global `static` instead? | Avoid: it hides dependencies and makes tests share state. Pass state explicitly |
| `std::sync::Mutex`/`RwLock` or `tokio::sync::Mutex`? | Use **std** locks when the critical section is short and contains no `.await` (the common case; faster). Use **tokio** locks only if you must hold the lock across an `.await`. A std guard held across `.await` makes the handler future non-`Send` and the handler fails to compile |
| Many readers, few writers | `RwLock`, or a concurrent map such as `dashmap`, or `arc-swap` for read-mostly config that is replaced as a whole |
| Something that needs `&mut self` (a connection) | a pool (`sqlx::PgPool`, `deadpool`, `bb8`), or an actor: a task that owns the resource and receives commands on an `mpsc` channel |
| Trait objects for testability | `Arc<dyn OrderRepository>` in the state, a fake implementation in tests (the orders service does this, [section 20](#20-the-orders-service-complete-project)) |

## 7. Error handling

Axum has no exceptions and no global exception handler: a handler that can fail returns `Result<T, E>`, and **`E` must implement `IntoResponse`**. The idiomatic design is one application error enum that:

1. lists the failures clients must distinguish (not found, validation, conflict, unauthorized...),
2. wraps unexpected failures (database down, bugs) in an `Internal` variant that becomes a `500` **without leaking details**, while the details are logged,
3. implements `From` for the error types of your dependencies, so that `?` works in handlers,
4. renders one consistent JSON shape. Here it is [RFC 9457 Problem Details](https://www.rfc-editor.org/rfc/rfc9457) (`application/problem+json`), the same format ASP.NET Core and Spring use.

```rust
// file: axum-demo/src/bin/errors.rs
use axum::{
    Router,
    extract::{FromRequest, Path, rejection::JsonRejection},
    http::{StatusCode, header},
    response::{IntoResponse, Response},
    routing::{get, post},
};
use serde::{Deserialize, Serialize};
use serde_json::json;
use tower_http::catch_panic::CatchPanicLayer;

// ---------- the error type ----------

#[derive(Debug, thiserror::Error)]
enum AppError {
    #[error("order {0} not found")]
    NotFound(u64),
    #[error("{0}")]
    Validation(String),
    #[error("order {id} is {status}; it cannot be cancelled")]
    Conflict { id: u64, status: &'static str },
    #[error(transparent)]
    BadJson(#[from] JsonRejection), // the body could not be read as our JSON type
    #[error(transparent)]
    Internal(#[from] anyhow::Error), // anything unexpected
}

impl AppError {
    fn status(&self) -> StatusCode {
        match self {
            AppError::NotFound(_) => StatusCode::NOT_FOUND,
            AppError::Validation(_) => StatusCode::UNPROCESSABLE_ENTITY,
            AppError::Conflict { .. } => StatusCode::CONFLICT,
            AppError::BadJson(rejection) => rejection.status(),
            AppError::Internal(_) => StatusCode::INTERNAL_SERVER_ERROR,
        }
    }
}

/// The RFC 9457 body. A struct keeps the field order; json!{} would sort the keys.
#[derive(Serialize)]
struct Problem {
    #[serde(rename = "type")]
    kind: &'static str,
    title: &'static str,
    status: u16,
    detail: String,
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let status = self.status();
        let detail = match &self {
            // Never show internal details to clients; log them instead
            AppError::Internal(err) => {
                eprintln!("internal error: {err:#}"); // use tracing::error! in real code
                "an unexpected error occurred".to_string()
            }
            AppError::BadJson(rejection) => rejection.body_text(),
            other => other.to_string(),
        };
        let body = Problem {
            kind: "about:blank",
            title: status.canonical_reason().unwrap_or("Error"),
            status: status.as_u16(),
            detail,
        };
        let json = serde_json::to_string(&body).expect("a Problem always serializes");
        (status, [(header::CONTENT_TYPE, "application/problem+json")], json).into_response()
    }
}

// ---------- a Json extractor whose rejection is our AppError ----------

#[derive(FromRequest)]
#[from_request(via(axum::Json), rejection(AppError))]
struct AppJson<T>(T);

// Also use it as a response, so handlers only ever see AppJson
impl<T: Serialize> IntoResponse for AppJson<T> {
    fn into_response(self) -> Response {
        axum::Json(self.0).into_response()
    }
}

// ---------- handlers: `?` converts errors through From ----------

#[derive(Deserialize)]
struct NewOrder {
    customer: String,
    quantity: u32,
}

async fn create(AppJson(new): AppJson<NewOrder>) -> Result<(StatusCode, AppJson<serde_json::Value>), AppError> {
    if new.quantity == 0 {
        return Err(AppError::Validation("quantity must be at least 1".into()));
    }
    Ok((StatusCode::CREATED, AppJson(json!({"id": 1, "customer": new.customer}))))
}

async fn get_order(Path(id): Path<u64>) -> Result<AppJson<serde_json::Value>, AppError> {
    match id {
        1 => Ok(AppJson(json!({"id": 1, "status": "Paid"}))),
        2 => Err(AppError::Conflict { id, status: "Shipped" }),
        3 => {
            // an unexpected failure from some library: ? + anyhow::Context
            use anyhow::Context;
            let n: u32 = "not a number".parse().context("reading the stock level")?;
            Ok(AppJson(json!({ "n": n })))
        }
        _ => Err(AppError::NotFound(id)),
    }
}

async fn boom() -> &'static str {
    panic!("a bug in a handler")
}

#[tokio::main]
async fn main() {
    let app = Router::new()
        .route("/orders", post(create))
        .route("/orders/{id}", get(get_order))
        .route("/boom", get(boom))
        // Converts a panic into a 500 response instead of dropping the connection
        .layer(CatchPanicLayer::new());
    let listener = tokio::net::TcpListener::bind("127.0.0.1:52825").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

```console
$ cd axum-demo
$ cargo run -q --bin errors 2>errors.log &
$ curl -s -w ' [%{http_code}]\n' http://127.0.0.1:52825/orders/1
{"id":1,"status":"Paid"} [200]
$ curl -s -w ' [%{http_code}]\n' http://127.0.0.1:52825/orders/9
{"type":"about:blank","title":"Not Found","status":404,"detail":"order 9 not found"} [404]
$ curl -s -w ' [%{http_code}]\n' http://127.0.0.1:52825/orders/2
{"type":"about:blank","title":"Conflict","status":409,"detail":"order 2 is Shipped; it cannot be cancelled"} [409]
$ curl -s -w ' [%{http_code}]\n' http://127.0.0.1:52825/orders/3
{"type":"about:blank","title":"Internal Server Error","status":500,"detail":"an unexpected error occurred"} [500]
$ curl -s -w ' [%{http_code}]\n' -H 'content-type: application/json' -d '{"customer":"ada","quantity":0}' http://127.0.0.1:52825/orders
{"type":"about:blank","title":"Unprocessable Entity","status":422,"detail":"quantity must be at least 1"} [422]
$ curl -s -w ' [%{http_code}]\n' -H 'content-type: application/json' -d '{"customer":"ada"}' http://127.0.0.1:52825/orders
{"type":"about:blank","title":"Unprocessable Entity","status":422,"detail":"Failed to deserialize the JSON body into the target type: missing field `quantity` at line 1 column 18"} [422]
$ curl -s -D - -o /dev/null http://127.0.0.1:52825/orders/9 | grep -i content-type
content-type: application/problem+json
$ curl -s -w ' [%{http_code}]\n' http://127.0.0.1:52825/boom
Service panicked [500]
$ cat errors.log
internal error: reading the stock level: invalid digit found in string

thread 'tokio-rt-worker' (<any>) panicked at src/bin/errors.rs:117:5:
a bug in a handler
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

What to take from this:

- `#[error(transparent)]` plus `#[from]` (from `thiserror`, [guide 03](03-std-collections-errors-io.md)) gives a variant that wraps another error and a `From` impl, so `?` converts automatically. With `Internal(#[from] anyhow::Error)`, any error type can be propagated with `?` after `.context(...)`; the `{:#}` format prints the whole chain (`reading the stock level: invalid digit found in string`).
- `#[derive(FromRequest)]` with `via(axum::Json)` and `rejection(AppError)` creates a `Json` look-alike whose rejections go through your error type, so malformed bodies get the same problem+json shape as everything else.
- `CatchPanicLayer` (tower-http) turns a panic into a `500` with the plain-text body `Service panicked` (a custom handler can produce JSON instead: `CatchPanicLayer::custom(...)`). Without it, Tokio catches the panic in the connection task and the client just sees the connection close. The default panic hook still prints the panic to stderr, as `errors.log` shows. Panics are bugs, not error handling: return `Err` for expected failures.
- For the rejections of extractors you do not wrap (`Path`, `Query`), either wrap them the same way (`#[from_request(via(axum::extract::Path), rejection(AppError))]`) or add a middleware that rewrites plain-text `4xx` responses.

## 8. Middleware with Tower and tower-http

### 8.1 The model: `Service` and `Layer`

Tower's central trait is, simplified:

```rust
pub trait Service<Request> {
    type Response;
    type Error;
    type Future: Future<Output = Result<Self::Response, Self::Error>>;

    // "Can you take a request now?" (back-pressure: a rate limiter says "not yet")
    fn poll_ready(&mut self, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>>;
    // Handle one request, asynchronously
    fn call(&mut self, req: Request) -> Self::Future;
}

pub trait Layer<S> {
    type Service;
    fn layer(&self, inner: S) -> Self::Service; // wrap a service in another service
}
```

A **middleware** is a `Service` that wraps an inner `Service`, and a **`Layer`** is a factory that does the wrapping. An axum `Router` is a `Service<Request>`, so any Tower middleware works with it. The order rule to remember:

- With `Router::layer`, **each new layer wraps everything added before it**: the *last* `.layer(...)` call is the *outermost* and sees the request *first*.
- With `tower::ServiceBuilder`, layers are listed **outermost first** (top to bottom = request order), which is easier to read. Use `ServiceBuilder` when you add several layers.
- `Router::layer` applies to all routes added *before* it, including the fallback; `Router::route_layer` applies only to matched routes (so a missing route still gives `404`, not `401`).

### 8.2 Writing middleware with `from_fn`

Most application middleware is easiest to write as an async function that receives the request and a `Next` (the rest of the stack):

```rust
// file: axum-demo/src/bin/middleware.rs
use axum::{
    Extension, Router,
    extract::{Request, State},
    http::{HeaderValue, StatusCode},
    middleware::{self, Next},
    response::{IntoResponse, Response},
    routing::get,
};
use std::time::Instant;

#[derive(Clone)]
struct AppState {
    api_key: &'static str,
}

#[derive(Clone, Debug)]
struct CurrentUser {
    name: String,
}

/// 1. Logging + timing: code before and after the inner service
async fn timing(req: Request, next: Next) -> Response {
    let (method, path) = (req.method().clone(), req.uri().path().to_owned());
    let start = Instant::now();
    let mut res = next.run(req).await; // call the rest of the stack
    let ms = start.elapsed().as_millis();
    println!("timing: {method} {path} -> {} ", res.status().as_u16());
    res.headers_mut().insert("x-response-time-ms", HeaderValue::from(ms as u64));
    res
}

/// 2. Authentication with access to state; stores the user in request extensions
async fn require_key(State(state): State<AppState>, mut req: Request, next: Next) -> Response {
    let provided = req.headers().get("x-api-key").and_then(|v| v.to_str().ok());
    if provided != Some(state.api_key) {
        println!("auth: rejected {}", req.uri().path());
        return (StatusCode::UNAUTHORIZED, "missing or wrong x-api-key\n").into_response(); // short-circuit
    }
    req.extensions_mut().insert(CurrentUser { name: "ada".into() });
    next.run(req).await
}

async fn public() -> &'static str {
    "public\n"
}

async fn private(Extension(user): Extension<CurrentUser>) -> String {
    format!("private data for {}\n", user.name)
}

#[tokio::main]
async fn main() {
    let state = AppState { api_key: "s3cret" };

    let protected = Router::new()
        .route("/private", get(private))
        // route_layer: only for routes that matched (unknown paths still 404)
        .route_layer(middleware::from_fn_with_state(state.clone(), require_key));

    let app = Router::new()
        .route("/public", get(public))
        .merge(protected)
        // map_response: change every response without seeing the request
        .layer(middleware::map_response(|mut res: Response| async {
            res.headers_mut().insert("x-powered-by", HeaderValue::from_static("axum"));
            res
        }))
        .layer(middleware::from_fn(timing)) // added last = outermost = runs first
        .with_state(state);

    let listener = tokio::net::TcpListener::bind("127.0.0.1:52826").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

```console
$ cd axum-demo
$ cargo run -q --bin middleware > middleware.log &
$ curl -s -i http://127.0.0.1:52826/public
HTTP/1.1 200 OK
content-type: text/plain; charset=utf-8
x-powered-by: axum
x-response-time-ms: <any>
content-length: 7
date: <any>

public
$ curl -s -w '[%{http_code}]\n' http://127.0.0.1:52826/private
missing or wrong x-api-key
[401]
$ curl -s -H 'x-api-key: s3cret' http://127.0.0.1:52826/private
private data for ada
$ curl -s -w '[%{http_code}]\n' http://127.0.0.1:52826/missing
[404]
$ cat middleware.log
timing: GET /public -> 200
auth: rejected /private
timing: GET /private -> 401
timing: GET /private -> 200
timing: GET /missing -> 404
```

The log shows the nesting: `timing` (outermost) saw all four requests, including the rejected one and the `404`, because it wraps everything; `require_key` ran only for `/private`.

`Extension<T>` is the channel from middleware to handlers: the middleware inserts a value into the request's **extensions** (a type map carried by every request), and the handler extracts it. If no middleware inserted it, the extractor fails with a `500`, so keep the two close together in the code.

### 8.3 tower-http: the ready-made middleware

[`tower-http`](https://docs.rs/tower-http) provides the middleware almost every service needs; each one is behind a Cargo feature. This example stacks the common ones in a `ServiceBuilder`:

```rust
// file: axum-demo/src/bin/tower_http_stack.rs
use axum::{
    Router,
    body::Body,
    http::{HeaderName, HeaderValue, Method, Request, StatusCode, header},
    routing::{get, post},
};
use std::time::Duration;
use tower::ServiceBuilder;
use tower_http::{
    compression::CompressionLayer,
    cors::CorsLayer,
    limit::RequestBodyLimitLayer,
    request_id::{MakeRequestUuid, PropagateRequestIdLayer, SetRequestIdLayer},
    set_header::SetResponseHeaderLayer,
    timeout::TimeoutLayer,
    trace::{DefaultOnResponse, TraceLayer},
};
use tracing::Level;

const REQUEST_ID: HeaderName = HeaderName::from_static("x-request-id");

#[tokio::main]
async fn main() {
    // Logs to stdout without timestamps, so the output below is stable
    tracing_subscriber::fmt().without_time().with_target(false).with_ansi(false).init();

    let cors = CorsLayer::new()
        .allow_origin(HeaderValue::from_static("https://shop.example.com"))
        .allow_methods([Method::GET, Method::POST])
        .allow_headers([header::CONTENT_TYPE, header::AUTHORIZATION])
        .max_age(Duration::from_secs(3600));

    let middleware = ServiceBuilder::new()
        // 1. give every request an id (keeps one sent by the client)
        .layer(SetRequestIdLayer::new(REQUEST_ID, MakeRequestUuid))
        // 2. log every request in a span that carries the id
        .layer(
            TraceLayer::new_for_http()
                .make_span_with(|req: &Request<Body>| {
                    let id = req.headers().get(REQUEST_ID).and_then(|v| v.to_str().ok()).unwrap_or("-");
                    tracing::info_span!("http", method = %req.method(), path = %req.uri().path(), id)
                })
                .on_request(())
                .on_response(DefaultOnResponse::new().level(Level::INFO)),
        )
        // 3. copy the id to the response
        .layer(PropagateRequestIdLayer::new(REQUEST_ID))
        // 4. CORS, compression, a hard timeout, a body size limit, a security header
        .layer(cors)
        .layer(CompressionLayer::new())
        .layer(TimeoutLayer::with_status_code(StatusCode::GATEWAY_TIMEOUT, Duration::from_millis(500)))
        .layer(RequestBodyLimitLayer::new(1024))
        .layer(SetResponseHeaderLayer::overriding(
            header::X_CONTENT_TYPE_OPTIONS,
            HeaderValue::from_static("nosniff"),
        ));

    let app = Router::new()
        .route("/orders", get(|| async { "order ".repeat(200) }))
        .route("/slow", get(|| async {
            tokio::time::sleep(Duration::from_secs(2)).await;
            "too late"
        }))
        .route("/upload", post(|body: String| async move { format!("{} bytes\n", body.len()) }))
        .layer(middleware);

    let listener = tokio::net::TcpListener::bind("127.0.0.1:52827").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

```console
$ cd axum-demo
$ cargo run -q --bin tower_http_stack > stack.log &
$ curl -s -D - -o /dev/null --compressed http://127.0.0.1:52827/orders
HTTP/1.1 200 OK
content-type: text/plain; charset=utf-8
x-content-type-options: nosniff
vary: accept-encoding
content-encoding: gzip
access-control-allow-origin: https://shop.example.com
x-request-id: <any>
transfer-encoding: chunked
date: <any>
$ curl -s -D - -o /dev/null -H 'x-request-id: my-id-1' http://127.0.0.1:52827/orders
HTTP/1.1 200 OK
content-type: text/plain; charset=utf-8
x-content-type-options: nosniff
vary: accept-encoding
access-control-allow-origin: https://shop.example.com
x-request-id: my-id-1
content-length: 1200
date: <any>
$ curl -s -D - -o /dev/null -X OPTIONS -H 'origin: https://shop.example.com' -H 'access-control-request-method: POST' http://127.0.0.1:52827/orders
HTTP/1.1 200 OK
access-control-allow-methods: GET,POST
access-control-allow-headers: content-type,authorization
access-control-max-age: 3600
access-control-allow-origin: https://shop.example.com
x-request-id: <any>
allow: GET,HEAD
content-length: 0
date: <any>
$ curl -s -w '[%{http_code}]\n' http://127.0.0.1:52827/slow
[504]
$ head -c 2000 /dev/zero | tr '\0' 'x' | curl -s -w '[%{http_code}]\n' --data-binary @- http://127.0.0.1:52827/upload
length limit exceeded[413]
$ cat stack.log
 INFO http{method=GET path=/orders id="<any>"}: finished processing request latency=<any> ms status=200
 INFO http{method=GET path=/orders id="my-id-1"}: finished processing request latency=<any> ms status=200
 INFO http{method=OPTIONS path=/orders id="<any>"}: finished processing request latency=<any> ms status=200
 INFO http{method=GET path=/slow id="<any>"}: finished processing request latency=<any> ms status=504
ERROR http{method=GET path=/slow id="<any>"}: response failed classification=Status code: 504 Gateway Timeout latency=<any> ms
 INFO http{method=POST path=/upload id="<any>"}: finished processing request latency=<any> ms status=413
```

What each layer did:

| Layer (feature) | Effect seen above |
|---|---|
| `SetRequestIdLayer` + `PropagateRequestIdLayer` (`request-id`) | a UUID per request in `x-request-id`, or the client's own id kept; returned in the response |
| `TraceLayer` (`trace`) | one span per request with method, path and id; a log line when the response is sent, with latency and status. Section [11](#11-structured-logging-with-tracing) explains spans |
| `CorsLayer` (`cors`) | answers the `OPTIONS` preflight with the allowed origin, methods, headers and max age |
| `CompressionLayer` (`compression-gzip`, `-br`, `-zstd`) | compressed the 1200-byte body because the client sent `accept-encoding`; small bodies, images and SSE streams are left alone |
| `TimeoutLayer` (`timeout`) | gave up on `/slow` after 500 ms with the status we chose (`504`); the handler future was dropped (cancelled) |
| `RequestBodyLimitLayer` (`limit`) | rejected a 2000-byte body with `413` |
| `SetResponseHeaderLayer` (`set-header`) | added `x-content-type-options` to every response |

Other useful ones: `CatchPanicLayer` ([section 7](#7-error-handling)), `NormalizePathLayer` (trailing slashes), `ServeDir`/`ServeFile` (static files, feature `fs`), `SensitiveHeadersLayer` (hide `authorization` in logs), `ValidateRequestHeaderLayer` (simple bearer or basic auth), `DecompressionLayer`, and the `timeout`, `limit`, `load-shed` and `buffer` middleware of `tower` itself ([section 18](#18-rate-limiting-and-load-shedding)).

> **CORS in one paragraph.** Browsers block JavaScript on `https://shop.example.com` from reading responses of your API on another origin unless the API says it is allowed. For "non-simple" requests (JSON bodies, custom headers) the browser first sends an `OPTIONS` *preflight*; `CorsLayer` answers it. `CorsLayer::permissive()` allows everything and is fine for local development only. CORS protects browser users, not your API: non-browser clients ignore it.

### 8.4 A Tower middleware by hand

`from_fn` covers application logic. A real `Layer` + `Service` pair is worth writing when the middleware must work outside axum too (with Tonic, or around a `reqwest`-like client), or when you need `poll_ready` back-pressure. The pattern:

```rust
// file: axum-demo/src/bin/custom_layer.rs
use axum::{Router, extract::Request, response::Response, routing::get};
use std::{
    sync::{Arc, atomic::{AtomicU64, Ordering}},
    task::{Context, Poll},
};
use tower::{Layer, Service};

/// The Layer: holds configuration and creates the Service
#[derive(Clone)]
struct CountLayer {
    counter: Arc<AtomicU64>,
}

impl<S> Layer<S> for CountLayer {
    type Service = CountService<S>;
    fn layer(&self, inner: S) -> Self::Service {
        CountService { inner, counter: self.counter.clone() }
    }
}

/// The Service: wraps the inner service
#[derive(Clone)]
struct CountService<S> {
    inner: S,
    counter: Arc<AtomicU64>,
}

impl<S> Service<Request> for CountService<S>
where
    S: Service<Request, Response = Response> + Send + 'static,
    S::Future: Send + 'static,
{
    type Response = Response;
    type Error = S::Error;
    // A boxed future is the simplest choice; a hand-written future avoids the allocation
    type Future = std::pin::Pin<Box<dyn Future<Output = Result<Response, S::Error>> + Send>>;

    fn poll_ready(&mut self, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        self.inner.poll_ready(cx) // ready when the inner service is ready
    }

    fn call(&mut self, req: Request) -> Self::Future {
        let n = self.counter.fetch_add(1, Ordering::Relaxed) + 1;
        let fut = self.inner.call(req); // start the inner call synchronously
        Box::pin(async move {
            let mut res = fut.await?;
            res.headers_mut().insert("x-request-number", n.into());
            Ok(res)
        })
    }
}

#[tokio::main]
async fn main() {
    let counter = Arc::new(AtomicU64::new(0));
    let app = Router::new()
        .route("/", get(|| async { "counted\n" }))
        .layer(CountLayer { counter: counter.clone() });
    let listener = tokio::net::TcpListener::bind("127.0.0.1:52828").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

```console
$ cd axum-demo
$ cargo run -q --bin custom_layer &
$ curl -s -o /dev/null http://127.0.0.1:52828/
$ curl -s -D - http://127.0.0.1:52828/ | grep -E 'x-request-number|counted'
x-request-number: 2
counted
```

Two subtleties of hand-written services: `call` must start the inner call *before* returning the future (the `&mut self` borrow ends when `call` returns), and if your `call` needs to move `self.inner` into the future, clone it and swap with `std::mem::replace` so the instance that was driven ready by `poll_ready` is the one used. axum's `from_fn` and `tower::service_fn` hide all this.

## 9. Graceful shutdown

When an orchestrator (Kubernetes, systemd, `docker stop`) stops a service, it sends **SIGTERM**, waits a grace period (30 s by default in Kubernetes, 10 s for `docker stop`), then sends SIGKILL. A well-behaved service, on SIGTERM:

1. stops accepting new connections,
2. lets in-flight requests finish (within a deadline),
3. tells background tasks to stop and waits for them to flush their work,
4. exits with status 0.

Axum does steps 1 and 2 with `with_graceful_shutdown(future)`: when the future completes, the server stops accepting and waits for open connections to finish. For step 3, `tokio_util::sync::CancellationToken` is the standard tool ([guide 05](05-concurrency-and-async.md) covers cancellation in depth).

```rust
// file: axum-demo/src/bin/shutdown.rs
use axum::{Router, routing::get};
use std::time::Duration;
use tokio::task::JoinSet;
use tokio_util::sync::CancellationToken;

/// Completes on Ctrl+C (SIGINT) or SIGTERM.
async fn shutdown_signal() {
    let ctrl_c = async { tokio::signal::ctrl_c().await.expect("install Ctrl+C handler") };
    #[cfg(unix)]
    let terminate = async {
        tokio::signal::unix::signal(tokio::signal::unix::SignalKind::terminate())
            .expect("install SIGTERM handler")
            .recv()
            .await;
    };
    #[cfg(not(unix))]
    let terminate = std::future::pending::<()>();

    tokio::select! {
        _ = ctrl_c => println!("server: got Ctrl+C"),
        _ = terminate => println!("server: got SIGTERM"),
    }
}

/// A background worker that stops when the token is cancelled.
async fn worker(token: CancellationToken) {
    let mut processed = 0;
    loop {
        tokio::select! {
            _ = token.cancelled() => break,
            _ = tokio::time::sleep(Duration::from_millis(100)) => processed += 1,
        }
    }
    tokio::time::sleep(Duration::from_millis(200)).await; // pretend to flush a buffer
    println!("worker: flushed and stopped ({})", if processed > 0 { "did some work" } else { "idle" });
}

#[tokio::main]
async fn main() {
    std::fs::write("shutdown.pid", std::process::id().to_string()).unwrap();

    let token = CancellationToken::new();
    let mut tasks = JoinSet::new();
    tasks.spawn(worker(token.clone()));

    let app = Router::new()
        .route("/health", get(|| async { "ok" }))
        .route("/slow", get(|| async {
            tokio::time::sleep(Duration::from_secs(1)).await;
            "slow request completed\n"
        }));

    let listener = tokio::net::TcpListener::bind("127.0.0.1:52829").await.unwrap();
    println!("server: listening");
    axum::serve(listener, app)
        .with_graceful_shutdown(shutdown_signal())
        .await
        .unwrap();
    println!("server: all connections closed");

    // Stop background work and wait for it, with a deadline
    token.cancel();
    let all_done = async { while tasks.join_next().await.is_some() {} };
    if tokio::time::timeout(Duration::from_secs(5), all_done).await.is_err() {
        println!("server: background tasks did not stop in time");
    }
    println!("server: bye");
}
```

The demo script starts the server, sends a slow request, sends SIGTERM while that request is in flight, and then tries a new request:

```sh
# file: axum-demo/shutdown-demo.sh
#!/bin/sh
rm -f shutdown.pid
cargo run -q --bin shutdown &
until curl -s -o /dev/null http://127.0.0.1:52829/health; do sleep 0.2; done

curl -s http://127.0.0.1:52829/slow > slow.out &   # in flight for 1 s
sleep 0.3
kill -TERM "$(cat shutdown.pid)"               # the server's own PID, not cargo's
sleep 0.2
curl -s -o /dev/null -w 'new request during shutdown: %{http_code}\n' http://127.0.0.1:52829/health
wait
echo "exit status of cargo run: $?"
echo "the slow request got: $(cat slow.out)"
```

```console
$ cd axum-demo
$ sh shutdown-demo.sh
server: listening
server: got SIGTERM
new request during shutdown: 000
server: all connections closed
worker: flushed and stopped (did some work)
server: bye
exit status of cargo run: 0
the slow request got: slow request completed
```

The sequence is exactly the one we wanted: the signal arrives, a new connection is refused (`000` means curl could not connect), the in-flight request still completes (its response is printed last only because the script saved it to a file), then the server returns from `serve`, the worker flushes, and the process exits normally.

Notes:

- `with_graceful_shutdown` waits **forever** for open connections (a slow client or a long-lived WebSocket can block it). The usual safeguard is to race the whole server against a deadline that starts when the signal arrives, or to let the orchestrator's SIGKILL be the deadline. Make the in-process deadline shorter than the orchestrator's grace period.
- In Kubernetes, a pod receives SIGTERM at the same time as it is removed from the Service endpoints, and the removal takes a moment to propagate. Many services therefore keep serving for a few seconds after SIGTERM (or use a `preStop` sleep) before starting the shutdown.
- `cargo run` forwards nothing: signals sent to the `cargo` process do not reach your program reliably. That is why the script kills the PID the server wrote. In a container, run the binary directly as PID 1 (or behind `tini`) so it receives SIGTERM ([section 19](#19-containerizing-a-rust-service)).

## 10. Testing axum applications

Because a `Router` is a `tower::Service`, you can call it **directly in memory**: build a `Request`, call the router with `tower::ServiceExt::oneshot`, and inspect the `Response`. No port, no network, no server task, and each test gets a fresh app. This is the equivalent of Spring's `MockMvc` or ASP.NET Core's `WebApplicationFactory`/`TestServer`. For a smaller number of end-to-end tests you can also start the real server on port 0 and use `reqwest`.

The key to testability is a function that builds the router from its dependencies, separate from `main`:

```toml
# file: testing-demo/Cargo.toml
[package]
name = "testing-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
axum = "0.8.9"
tokio = { version = "1.54.1", features = ["full"] }
serde = { version = "1.0.230", features = ["derive"] }
serde_json = "1.0.157"

[dev-dependencies]
tower = { version = "0.5.3", features = ["util"] } # for ServiceExt::oneshot
http-body-util = "0.1.5"                           # to collect a response body
reqwest = { version = "0.13.5", features = ["json"] }
```

```rust
// file: testing-demo/src/lib.rs
use axum::{
    Json, Router,
    extract::{Path, State},
    http::StatusCode,
    routing::get,
};
use serde::{Deserialize, Serialize};
use std::{collections::HashMap, sync::{Arc, Mutex}};

#[derive(Debug, Clone, Serialize, Deserialize, PartialEq)]
pub struct Order {
    pub id: u64,
    pub customer: String,
}

#[derive(Debug, Deserialize)]
pub struct NewOrder {
    pub customer: String,
}

#[derive(Clone, Default)]
pub struct AppState {
    orders: Arc<Mutex<HashMap<u64, Order>>>,
}

/// Builds the application. main() and the tests both call this.
pub fn app(state: AppState) -> Router {
    Router::new()
        .route("/orders", get(list).post(create))
        .route("/orders/{id}", get(get_one))
        .with_state(state)
}

async fn list(State(s): State<AppState>) -> Json<Vec<Order>> {
    let mut v: Vec<Order> = s.orders.lock().unwrap().values().cloned().collect();
    v.sort_by_key(|o| o.id);
    Json(v)
}

async fn create(State(s): State<AppState>, Json(new): Json<NewOrder>) -> Result<(StatusCode, Json<Order>), StatusCode> {
    if new.customer.is_empty() {
        return Err(StatusCode::UNPROCESSABLE_ENTITY);
    }
    let mut orders = s.orders.lock().unwrap();
    let order = Order { id: orders.len() as u64 + 1, customer: new.customer };
    orders.insert(order.id, order.clone());
    Ok((StatusCode::CREATED, Json(order)))
}

async fn get_one(State(s): State<AppState>, Path(id): Path<u64>) -> Result<Json<Order>, StatusCode> {
    s.orders.lock().unwrap().get(&id).cloned().map(Json).ok_or(StatusCode::NOT_FOUND)
}
```

```rust
// file: testing-demo/src/main.rs
#[tokio::main]
async fn main() {
    let listener = tokio::net::TcpListener::bind("127.0.0.1:52830").await.unwrap();
    axum::serve(listener, testing_demo::app(Default::default())).await.unwrap();
}
```

The in-memory tests:

```rust
// file: testing-demo/tests/oneshot.rs
use axum::{
    body::Body,
    http::{Request, StatusCode, header},
};
use http_body_util::BodyExt; // .collect()
use serde_json::{Value, json};
use testing_demo::{AppState, app};
use tower::ServiceExt; // .oneshot()

/// Small helper: send one request, return status and JSON body.
async fn send(router: axum::Router, req: Request<Body>) -> (StatusCode, Value) {
    let res = router.oneshot(req).await.unwrap(); // Infallible error type: never fails
    let status = res.status();
    let bytes = res.into_body().collect().await.unwrap().to_bytes();
    let json = if bytes.is_empty() { Value::Null } else { serde_json::from_slice(&bytes).unwrap() };
    (status, json)
}

fn post_json(uri: &str, body: Value) -> Request<Body> {
    Request::post(uri)
        .header(header::CONTENT_TYPE, "application/json")
        .body(Body::from(body.to_string()))
        .unwrap()
}

#[tokio::test]
async fn create_then_get() {
    let state = AppState::default();

    // oneshot consumes the router, so clone it (cheap) for each request
    let (status, body) = send(app(state.clone()), post_json("/orders", json!({"customer": "ada"}))).await;
    assert_eq!(status, StatusCode::CREATED);
    assert_eq!(body, json!({"id": 1, "customer": "ada"}));

    let (status, body) = send(app(state), Request::get("/orders/1").body(Body::empty()).unwrap()).await;
    assert_eq!(status, StatusCode::OK);
    assert_eq!(body["customer"], "ada");
}

#[tokio::test]
async fn unknown_order_is_404() {
    let (status, _) = send(app(AppState::default()), Request::get("/orders/9").body(Body::empty()).unwrap()).await;
    assert_eq!(status, StatusCode::NOT_FOUND);
}

#[tokio::test]
async fn validation_and_rejections() {
    let router = app(AppState::default());
    let (status, _) = send(router.clone(), post_json("/orders", json!({"customer": ""}))).await;
    assert_eq!(status, StatusCode::UNPROCESSABLE_ENTITY);

    // Missing content-type: axum's Json extractor rejects with 415
    let req = Request::post("/orders").body(Body::from(r#"{"customer":"x"}"#)).unwrap();
    let res = router.clone().oneshot(req).await.unwrap();
    assert_eq!(res.status(), StatusCode::UNSUPPORTED_MEDIA_TYPE);

    // The router answers 405 for a known path with a wrong method
    let res = router.oneshot(Request::delete("/orders").body(Body::empty()).unwrap()).await.unwrap();
    assert_eq!(res.status(), StatusCode::METHOD_NOT_ALLOWED);
}
```

An end-to-end test with a real socket. Binding to port `0` lets the OS choose a free port, so tests can run in parallel:

```rust
// file: testing-demo/tests/e2e.rs
use testing_demo::{AppState, Order, app};

async fn spawn_app() -> String {
    let listener = tokio::net::TcpListener::bind("127.0.0.1:0").await.unwrap();
    let addr = listener.local_addr().unwrap();
    tokio::spawn(async move { axum::serve(listener, app(AppState::default())).await.unwrap() });
    format!("http://{addr}")
}

#[tokio::test]
async fn real_http_round_trip() {
    let base = spawn_app().await;
    let client = reqwest::Client::new();

    let created: Order = client
        .post(format!("{base}/orders"))
        .json(&serde_json::json!({"customer": "bob"}))
        .send()
        .await
        .unwrap()
        .json()
        .await
        .unwrap();
    assert_eq!(created, Order { id: 1, customer: "bob".into() });

    let all: Vec<Order> = client.get(format!("{base}/orders")).send().await.unwrap().json().await.unwrap();
    assert_eq!(all.len(), 1);
}
```

```console
$ cd testing-demo
$ cargo test -q --test oneshot --test e2e 2>&1 | grep 'test result'
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>s
test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>s
```

Testing tips:

- Keep `main` tiny: read config, build dependencies, call `app(...)`, serve. Everything else is testable through `app`.
- Put fakes behind traits in the state (`Arc<dyn OrderRepository>`), or use a real database in a container for repository tests ([section 20](#20-the-orders-service-complete-project) does both).
- `#[tokio::test]` runs each test on a fresh single-threaded runtime; use `#[tokio::test(flavor = "multi_thread")]` when the code under test needs real parallelism. `tokio::time::pause()` makes time-based tests (timeouts, retries) instant ([guide 05](05-concurrency-and-async.md)).
- `axum-test` is a third-party crate with a fluent test client if you prefer that style; `wiremock` fakes the HTTP services *your* service calls.
- Snapshot testing JSON responses with `insta` is covered in [guide 04](04-cargo-tooling-testing.md).

## 11. Structured logging with tracing

[`tracing`](https://docs.rs/tracing) is the standard diagnostics framework of the Tokio ecosystem. It improves on classic logging in two ways:

- **Structured fields.** An event is not a formatted string but a message plus typed key-value fields (`order_id = 7, total = 2500`), which a JSON log pipeline can index and query.
- **Spans.** A span represents a *period of time* (a request, a database call) with its own fields. Every event emitted inside a span is associated with it, even across `.await` points and across tasks when you instrument them. This is what MDC/`ILogger` scopes do in Java and .NET, but built in and async-aware.

The split is the same as `slf4j` + Logback or `ILogger` + providers: **libraries** emit events and spans using the `tracing` crate only; the **application** installs a *subscriber* (usually from `tracing-subscriber`) once at startup, which decides what to record and where to write it.

```toml
# file: tracing-demo/Cargo.toml
[package]
name = "tracing-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
tracing = "0.1.44"
tracing-subscriber = { version = "0.3.23", features = ["env-filter", "json"] }
tokio = { version = "1.54.1", features = ["full"] }
```

### 11.1 Events, fields, levels and spans

```rust
// file: tracing-demo/src/bin/basics.rs
use tracing::{Level, debug, error, info, info_span, instrument, trace, warn};

#[derive(Debug)]
struct Order {
    id: u64,
    items: usize,
}

// #[instrument] creates a span per call, named after the function, with the
// arguments as fields. skip() leaves out arguments; fields() adds computed ones.
#[instrument(skip(order), fields(order_id = order.id))]
fn process(order: &Order, express: bool) -> Result<u64, String> {
    debug!(items = order.items, "validating");
    if order.items == 0 {
        warn!("empty order");
        return Err("order has no items".into());
    }
    let total = order.items as u64 * 1250;
    info!(total, "order processed"); // shorthand for total = total
    Ok(total)
}

fn main() {
    // Install the subscriber once. without_time() only to make the output below stable.
    tracing_subscriber::fmt()
        .with_max_level(Level::DEBUG)
        .without_time()
        .with_ansi(false)
        .init();

    info!("service starting"); // a plain message
    info!(version = "1.2.0", port = 8080, "config loaded"); // fields + message
    trace!("not shown: TRACE is below the DEBUG maximum");

    let user = "ada";
    let order = Order { id: 7, items: 3 };
    // % records with Display, ? records with Debug
    info!(%user, ?order, "received");

    // A manual span; enter() returns a guard: events until it drops are inside the span
    let span = info_span!("batch", size = 2);
    let _guard = span.enter();
    for o in [Order { id: 7, items: 3 }, Order { id: 8, items: 0 }] {
        if let Err(e) = process(&o, o.id == 7) {
            error!(error = %e, order_id = o.id, "processing failed");
        }
    }
}
```

```console
$ cd tracing-demo
$ cargo run -q --bin basics
 INFO basics: service starting
 INFO basics: config loaded version="1.2.0" port=8080
 INFO basics: received user=ada order=Order { id: 7, items: 3 }
DEBUG batch{size=2}:process{express=true order_id=7}: basics: validating items=3
 INFO batch{size=2}:process{express=true order_id=7}: basics: order processed total=3750
DEBUG batch{size=2}:process{express=false order_id=8}: basics: validating items=0
 WARN batch{size=2}:process{express=false order_id=8}: basics: empty order
ERROR batch{size=2}: basics: processing failed error=order has no items order_id=8
```

Read the output left to right: level, the **span context** (`batch{size=2}:process{express=true order_id=7}:` is the stack of spans the event happened in, with their fields), the target (module path), the message, then the event's own fields.

The macros are `trace!`, `debug!`, `info!`, `warn!`, `error!` for events, and `trace_span!` ... `error_span!` (or `span!(Level::X, ...)`) for spans. Field syntax: `name = value`, `name` alone (a variable with that name), `%name` (Display), `?name` (Debug), and dotted names like `http.status = 200`. Fields must be known when the span is created; declare a field as `tracing::field::Empty` and fill it later with `span.record("name", value)`.

### 11.2 Spans in async code

`span.enter()` must **not** be held across an `.await`: the task may be suspended and another task run on the same thread *inside your span*, producing wrong context. In async code:

- use `#[instrument]` on `async fn` (it handles this correctly), or
- attach a span to a future with `.instrument(span)` from `tracing::Instrument`,
- and remember that `tokio::spawn` starts a task **without** the current span unless you instrument the spawned future (`.in_current_span()`).

```rust
// file: tracing-demo/src/bin/async_spans.rs
use std::time::Duration;
use tracing::{Instrument, info, info_span, instrument};

#[instrument] // the span covers every poll of this future, across awaits
async fn load_customer(id: u64) -> String {
    tokio::time::sleep(Duration::from_millis(10)).await;
    info!("loaded");
    format!("customer-{id}")
}

#[instrument(fields(customer))] // declared now, recorded later
async fn handle_request(request_id: u32) {
    let customer = load_customer(42).await;
    tracing::Span::current().record("customer", customer.as_str());
    info!("handled");

    // A spawned task does NOT inherit the span unless you attach it
    tokio::spawn(async { info!("background task (lost context)") }).await.unwrap();
    tokio::spawn(async { info!("background task (kept context)") }.in_current_span()).await.unwrap();
}

#[tokio::main]
async fn main() {
    tracing_subscriber::fmt().without_time().with_ansi(false).with_target(false).init();
    handle_request(1).await;
    // .instrument() attaches any span to any future
    async { info!("inside a manual span") }.instrument(info_span!("job", name = "cleanup")).await;
}
```

```console
$ cd tracing-demo
$ cargo run -q --bin async_spans
 INFO handle_request{request_id=1}:load_customer{id=42}: loaded
 INFO handle_request{request_id=1 customer="customer-42"}: handled
 INFO background task (lost context)
 INFO handle_request{request_id=1 customer="customer-42"}: background task (kept context)
 INFO job{name="cleanup"}: inside a manual span
```

Note how `customer` appears in the span from the moment it is recorded, and how the first spawned task lost all context.

### 11.3 Filtering with `RUST_LOG`, and JSON output

`EnvFilter` (feature `env-filter`) reads directives such as `RUST_LOG=info,orders=debug,sqlx=warn`: a default level, then per-target levels (a target is a module path such as `orders::db`, or a crate name). Spans can be filtered by name and field too: `RUST_LOG='[process{express=true}]=debug'`.

For production, write **JSON lines**: one JSON object per event, easy to ship to Loki, Elasticsearch, CloudWatch or Datadog.

```rust
// file: tracing-demo/src/bin/json.rs
use tracing::{info, info_span, warn};
use tracing_subscriber::{EnvFilter, fmt, prelude::*};

mod db {
    pub fn query() {
        tracing::debug!(sql = "SELECT 1", "query executed");
    }
}

fn main() {
    // Default to "info" when RUST_LOG is not set
    let filter = EnvFilter::try_from_default_env().unwrap_or_else(|_| EnvFilter::new("info"));

    let json = std::env::var("LOG_FORMAT").as_deref() == Ok("json");
    // Layers compose: one filter, and either a JSON or a human-readable formatter
    let registry = tracing_subscriber::registry().with(filter);
    if json {
        registry
            .with(fmt::layer().json().without_time().flatten_event(true).with_current_span(true).with_span_list(false))
            .init();
    } else {
        registry.with(fmt::layer().without_time().with_ansi(false)).init();
    }

    let span = info_span!("request", request_id = "r-1", method = "POST");
    let _g = span.enter();
    info!(order_id = 7, total_cents = 2500, "order created");
    db::query();
    warn!(retry_in_ms = 200, "payment gateway slow");
}
```

```console
$ cd tracing-demo
$ cargo run -q --bin json
 INFO request{request_id="r-1" method="POST"}: json: order created order_id=7 total_cents=2500
 WARN request{request_id="r-1" method="POST"}: json: payment gateway slow retry_in_ms=200
$ RUST_LOG=warn,json::db=debug cargo run -q --bin json
DEBUG json::db: query executed sql="SELECT 1"
 WARN json: payment gateway slow retry_in_ms=200
$ LOG_FORMAT=json cargo run -q --bin json
{"level":"INFO","message":"order created","order_id":7,"total_cents":2500,"target":"json","span":{"method":"POST","request_id":"r-1","name":"request"}}
{"level":"WARN","message":"payment gateway slow","retry_in_ms":200,"target":"json","span":{"method":"POST","request_id":"r-1","name":"request"}}
```

The second run shows per-target filtering: the default level became `warn`, but the `json::db` module (the binary is called `json`, so its target is `json::db`) was allowed `debug`. Notice also that both lines **lost the `request{...}` span context**: the span is an `INFO` span, and the filter disabled it. Filters apply to spans as well as events. This matters for `TraceLayer`, whose default request span is at `DEBUG` level: with `RUST_LOG=info` your request spans (and the request id in them) vanish, unless you create the span at `INFO` yourself as [section 8.3](#83-tower-http-the-ready-made-middleware) did. In real services, use `RUST_LOG=info,my_service=debug,tower_http=debug,sqlx=warn`; noisy dependencies (`hyper`, `h2`, `rustls`) are usually kept at `warn`.

### 11.4 tracing in an axum service

Put together, a service usually does this at startup:

```rust
fn init_tracing() {
    use tracing_subscriber::{EnvFilter, fmt, prelude::*};
    let filter = EnvFilter::try_from_default_env()
        .unwrap_or_else(|_| EnvFilter::new("info,tower_http=debug,sqlx=warn"));
    tracing_subscriber::registry()
        .with(filter)
        .with(fmt::layer().json())
        .init();
}
```

then adds `TraceLayer` with a span per request that carries the request id ([section 8.3](#83-tower-http-the-ready-made-middleware)), and uses `#[instrument(skip(state))]` on handlers and repository functions. Every log line then carries the request id, which is how you find all lines of one failing request. The orders service in [section 20](#20-the-orders-service-complete-project) does exactly this.

`#[instrument]` options worth knowing: `skip(a, b)` or `skip_all` (do not record large or secret arguments!), `fields(...)`, `level = "debug"`, `err` (emit an error event when the function returns `Err`), `ret` (record the return value), `name = "..."`.

### 11.5 OpenTelemetry (pointer)

To send spans to a tracing backend (Jaeger, Tempo, Honeycomb, Datadog, Azure Monitor...), add a `tracing-opentelemetry` layer next to the `fmt` layer. The spans you already create become OpenTelemetry spans, and with context propagation (the `traceparent` header) a trace follows a request across services. The pieces, as of December 2026: `opentelemetry` 0.33, `opentelemetry_sdk` 0.33, `opentelemetry-otlp` 0.33 (exporter to an OTLP collector over gRPC or HTTP) and `tracing-opentelemetry` 0.34. The wiring looks like this (shown for orientation, **not run** here because it needs a collector; the OpenTelemetry Rust API still changes between 0.x releases, so follow the version-matched examples in the `opentelemetry-otlp` repository):

```rust
// Not run: needs an OTLP collector at localhost:4317.
use opentelemetry::trace::TracerProvider as _;
use tracing_subscriber::prelude::*;

let exporter = opentelemetry_otlp::SpanExporter::builder().with_tonic().build()?;
let provider = opentelemetry_sdk::trace::SdkTracerProvider::builder()
    .with_batch_exporter(exporter)
    .build();
let tracer = provider.tracer("orders-service");

tracing_subscriber::registry()
    .with(tracing_subscriber::EnvFilter::new("info"))
    .with(tracing_subscriber::fmt::layer())
    .with(tracing_opentelemetry::layer().with_tracer(tracer))
    .init();
// ... run the service ...
provider.shutdown()?; // flush spans before exit
```

Metrics are a separate concern: the `metrics` crate with `metrics-exporter-prometheus`, or OpenTelemetry metrics. The [Kubernetes series](../kubernetes/README.md) shows the collector side.

## 12. Configuration

The usual requirements, the same as Spring's `application.yml` + profiles or ASP.NET Core's `appsettings.json` + environment variables:

- defaults in the code or in a checked-in file,
- a file per environment (`development`, `production`),
- **environment variables override files** (the [twelve-factor](https://12factor.net/config) way, and what Kubernetes and Docker give you),
- everything ends up in one **typed** struct, validated at startup, so a typo fails the deployment instead of a request at 3 a.m.

Two crates do the layering: [`config`](https://docs.rs/config) and [`figment`](https://docs.rs/figment). Both deserialize the merged result with Serde into your struct. This section shows both on the same settings.

```toml
# file: config-demo/Cargo.toml
[package]
name = "config-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
config = { version = "0.15.27", default-features = false, features = ["toml"] }
figment = { version = "0.10.19", features = ["toml", "env"] }
serde = { version = "1.0.230", features = ["derive"] }
humantime-serde = "1.1.1"
dotenvy = "0.15.7"
```

```rust
// file: config-demo/src/lib.rs
//! The typed settings, in the library part of the crate so both binaries share them.
use serde::Deserialize;
use std::time::Duration;

#[derive(Debug, Deserialize)]
pub struct Settings {
    pub server: Server,
    pub database: Database,
    pub log_level: String,
}

#[derive(Debug, Deserialize)]
pub struct Server {
    pub host: String,
    pub port: u16,
    #[serde(with = "humantime_serde")] // "30s", "1m 30s", "250ms"
    pub request_timeout: Duration,
}

#[derive(Debug, Deserialize)]
pub struct Database {
    pub url: String,
    pub max_connections: u32,
}

impl Settings {
    /// Checks that types alone cannot express. Run once at startup.
    pub fn validate(&self) -> Result<(), String> {
        if !self.database.url.starts_with("postgres://") {
            return Err(format!("database.url must be a postgres:// URL, got {:?}", self.database.url));
        }
        if self.database.max_connections == 0 {
            return Err("database.max_connections must be > 0".into());
        }
        Ok(())
    }
}
```

The files: defaults, and overrides for production.

```toml
# file: config-demo/config/default.toml
log_level = "info"

[server]
host = "127.0.0.1"
port = 8080
request_timeout = "30s"

[database]
url = "postgres://app:app@localhost:5432/orders"
max_connections = 10
```

```toml
# file: config-demo/config/production.toml
log_level = "warn"

[server]
host = "0.0.0.0"

[database]
max_connections = 50
```

### 12.1 With the `config` crate

```rust
// file: config-demo/src/bin/with_config.rs
use config::{Config, Environment, File};
use config_demo::Settings;

fn load() -> Result<Settings, config::ConfigError> {
    let env = std::env::var("APP_ENV").unwrap_or_else(|_| "development".into());
    Config::builder()
        .add_source(File::with_name("config/default")) // required
        .add_source(File::with_name(&format!("config/{env}")).required(false))
        // APP__SERVER__PORT=9000 -> server.port = 9000
        .add_source(
            Environment::with_prefix("APP")
                .prefix_separator("__")
                .separator("__")
                .try_parsing(true), // "9000" -> number, "true" -> bool
        )
        .build()?
        .try_deserialize()
}

fn main() {
    match load() {
        Ok(s) => match s.validate() {
            Ok(()) => println!("{s:#?}"),
            Err(e) => println!("invalid configuration: {e}"),
        },
        Err(e) => println!("cannot load configuration: {e}"),
    }
}
```

```console
$ cd config-demo
$ cargo run -q --bin with_config
Settings {
    server: Server {
        host: "127.0.0.1",
        port: 8080,
        request_timeout: 30s,
    },
    database: Database {
        url: "postgres://app:app@localhost:5432/orders",
        max_connections: 10,
    },
    log_level: "info",
}
$ APP_ENV=production APP__SERVER__PORT=9000 APP__DATABASE__URL=postgres://prod-db/orders cargo run -q --bin with_config | grep -E 'host|port|url|max_conn|log_level'
        host: "0.0.0.0",
        port: 9000,
        url: "postgres://prod-db/orders",
        max_connections: 50,
    log_level: "warn",
$ APP__SERVER__PORT=99999 cargo run -q --bin with_config
cannot load configuration: invalid type: 64-bit unsigned integer `99999`, expected an unsigned 16 bit integer for key `server.port`
$ APP__DATABASE__URL=mysql://x cargo run -q --bin with_config
invalid configuration: database.url must be a postgres:// URL, got "mysql://x"
```

Note the nesting rule: with `separator("__")`, `APP__DATABASE__MAX_CONNECTIONS` maps to `database.max_connections` (a single `_` stays part of the key name). That is why double underscores are the common convention; it is also what ASP.NET Core uses (`Database__Url`).

### 12.2 With `figment`

Figment, created for the Rocket framework, works the same way and keeps track of **where each value came from**, which makes its error messages better:

```rust
// file: config-demo/src/bin/with_figment.rs
use figment::{
    Figment,
    providers::{Env, Format, Toml},
};
use config_demo::Settings;

fn main() {
    // Optional: load a .env file into the process environment (development convenience)
    let _ = dotenvy::dotenv();

    let env = std::env::var("APP_ENV").unwrap_or_else(|_| "development".into());
    let figment = Figment::new()
        .merge(Toml::file("config/default.toml"))
        .merge(Toml::file(format!("config/{env}.toml"))) // a missing file is simply skipped
        .merge(Env::prefixed("APP__").split("__"));

    match figment.extract::<Settings>() {
        Ok(s) => println!("port={} timeout={:?} db={}", s.server.port, s.server.request_timeout, s.database.url),
        Err(e) => println!("error: {e}"),
    }
}
```

```console
$ cd config-demo
$ cargo run -q --bin with_figment
port=8080 timeout=30s db=postgres://app:app@localhost:5432/orders
$ APP__SERVER__REQUEST_TIMEOUT='1m 30s' cargo run -q --bin with_figment
port=8080 timeout=90s db=postgres://app:app@localhost:5432/orders
$ APP__SERVER__PORT=http cargo run -q --bin with_figment
error: invalid type: found string "http", expected u16 for key "SERVER.PORT" in `APP__` environment variable(s)
$ printf 'APP__SERVER__PORT=7000\n' > .env && cargo run -q --bin with_figment; rm .env
port=7000 timeout=30s db=postgres://app:app@localhost:5432/orders
```

The third error message names the environment variable that produced the bad value. The last run shows `dotenvy`: it loads `KEY=value` lines from a `.env` file into the environment (without overriding variables that are already set); never commit real secrets in it.

Recommendations:

- Load and validate the whole configuration **once** in `main`, fail fast with a clear message, then pass the typed struct (or parts of it) into your state. Do not read `std::env::var` deep inside the code.
- Keep secrets (database passwords, signing keys) out of files: inject them as environment variables or mounted files from your secret manager. The `secrecy` crate wraps them in a `SecretString` whose `Debug` prints `[REDACTED]`, so they do not leak into logs when you print the settings.
- `config` is more widely used and supports more formats (TOML, YAML, JSON, INI, RON, JSON5); `figment` has better provenance in errors and a nicer merge model. Its last release is from 2024, but it is stable and widely used. Either is a good choice.

## 13. Databases with SQLx and PostgreSQL

[SQLx](https://docs.rs/sqlx) is an async SQL toolkit, not an ORM: you write SQL, SQLx runs it on a connection pool and maps rows to Rust types. Its signature feature is that the `query!` family of macros **checks your SQL against a real database at compile time**: a misspelled column, a wrong parameter type or a nullable column read into a non-`Option` field is a compile error. It supports PostgreSQL, MySQL/MariaDB and SQLite.

| | SQLx | Diesel | SeaORM |
|---|---|---|---|
| Style | raw SQL strings, checked at compile time against a live DB (or cached metadata) | typed query builder in Rust, checked by the type system against a generated `schema.rs` | ORM with entities, relations and an ActiveRecord-like API, built on SQLx |
| Async | yes | sync (`diesel-async` adds async) | yes |
| Closest Java/.NET analog | jOOQ-lite / Dapper | jOOQ | Hibernate/JPA, EF Core |

This section uses SQLx with PostgreSQL 19 running in Docker; [13.9](#139-diesel-and-seaorm) shows Diesel and SeaORM.

### 13.1 PostgreSQL in Docker

```console
$ docker run -d --name g08-pg -e POSTGRES_PASSWORD=secret -e POSTGRES_DB=orders -p 127.0.0.1::5432 postgres:19.0-alpine > /dev/null
$ until docker exec g08-pg pg_isready -h 127.0.0.1 -U postgres -q; do sleep 1; done
$ docker port g08-pg 5432
127.0.0.1:<any>
```

`-p 127.0.0.1::5432` lets Docker choose a free host port (the guide does this so it never collides with a PostgreSQL you already run); on your machine `-p 5432:5432` is simpler. The `pg_isready -h 127.0.0.1` check uses TCP on purpose: during its first start the image runs a temporary server on a Unix socket only, and a socket-based check would report "ready" too early.

SQLx reads the connection string from the `DATABASE_URL` environment variable, and also from a `.env` file in the project directory (both at compile time, for the macros, and in our programs through `dotenvy`):

```console
$ mkdir -p sqlx-demo && echo "DATABASE_URL=postgres://postgres:secret@$(docker port g08-pg 5432)/orders" > sqlx-demo/.env
$ sed -E 's/:[0-9]+\/orders/:PORT\/orders/' sqlx-demo/.env
DATABASE_URL=postgres://postgres:secret@127.0.0.1:PORT/orders
```

### 13.2 Migrations

Schema changes live in versioned SQL files that a migration tool applies in order and records in a table (`_sqlx_migrations`), like Flyway or EF Core migrations. SQLx's command-line tool, `sqlx-cli`, creates and runs them:

```console
$ # skip-test
$ cargo install sqlx-cli --version 0.9.1 --no-default-features --features rustls,postgres
$ sqlx migrate add -r create_orders     # creates migrations/<timestamp>_create_orders.up.sql and .down.sql
```

(The guide installed `sqlx-cli` 0.9.1 into a private directory with `cargo install --root`; `--features rustls,postgres` keeps the build small.) `-r` creates *reversible* migrations, an `up` and a `down` file. Our migrations have fixed names instead of generated timestamps. So that the test harness of this guide can write them, they are created by a small shell script with here-documents; in your project they are simply four `.sql` files in `migrations/`:

```sh
# file: sqlx-demo/create-migrations.sh
mkdir -p migrations && cd migrations

cat > 20261201000001_create_orders.up.sql <<'SQL'
CREATE TYPE order_status AS ENUM ('new', 'paid', 'shipped', 'cancelled');

CREATE TABLE customers (
    id    BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email TEXT NOT NULL UNIQUE,
    name  TEXT NOT NULL
);

CREATE TABLE orders (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL REFERENCES customers (id),
    status      order_status NOT NULL DEFAULT 'new',
    note        TEXT,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE order_items (
    order_id         BIGINT NOT NULL REFERENCES orders (id) ON DELETE CASCADE,
    line             INT NOT NULL,
    sku              TEXT NOT NULL,
    quantity         INT NOT NULL CHECK (quantity > 0),
    unit_price_cents BIGINT NOT NULL CHECK (unit_price_cents >= 0),
    PRIMARY KEY (order_id, line)
);
SQL

cat > 20261201000001_create_orders.down.sql <<'SQL'
DROP TABLE order_items;
DROP TABLE orders;
DROP TABLE customers;
DROP TYPE order_status;
SQL

cat > 20261201000002_seed_customers.up.sql <<'SQL'
-- explicit ids, so that revert + run gives the same ids again
INSERT INTO customers (id, email, name) OVERRIDING SYSTEM VALUE
VALUES (1, 'ada@example.com', 'Ada'), (2, 'bob@example.com', 'Bob');
SQL

cat > 20261201000002_seed_customers.down.sql <<'SQL'
DELETE FROM customers WHERE email IN ('ada@example.com', 'bob@example.com');
SQL
```

```console
$ cd sqlx-demo
$ sh create-migrations.sh && ls migrations
20261201000001_create_orders.down.sql
20261201000001_create_orders.up.sql
20261201000002_seed_customers.down.sql
20261201000002_seed_customers.up.sql
$ sqlx migrate info | sed 's/ (.*//'
20261201000001/pending create orders
20261201000002/pending seed customers
$ sqlx migrate run
Applied 20261201000001/migrate create orders (<any>)
Applied 20261201000002/migrate seed customers (<any>)
$ sqlx migrate revert
Applied 20261201000002/revert seed customers (<any>)
$ sqlx migrate run
Applied 20261201000002/migrate seed customers (<any>)
```

Running migrations from the application at startup is also common, and needs no CLI on the server: `sqlx::migrate!()` embeds the `migrations/` directory into the binary at compile time, and `.run(&pool)` applies the pending ones (the orders service does this, [section 20](#20-the-orders-service-complete-project)). Several instances starting at once are safe: SQLx takes a PostgreSQL advisory lock while migrating. Never edit a migration that has been applied somewhere: SQLx stores a checksum and refuses to continue if the file changed. Add a new migration instead.

### 13.3 The project

```toml
# file: sqlx-demo/Cargo.toml
[package]
name = "sqlx-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
sqlx = { version = "0.9.1", default-features = false, features = ["runtime-tokio", "tls-rustls", "postgres", "macros", "migrate", "time", "json"] }
tokio = { version = "1.54.1", features = ["full"] }
time = "0.3.55"
futures = "0.3.34"
dotenvy = "0.15.7"
anyhow = "1.0.105"
```

Feature flags pick the runtime (`runtime-tokio`), TLS for the connection (`tls-rustls`; use it when the database is not on localhost), the databases (`postgres`), the macros, migrations, and type integrations (`time` or `chrono` for timestamps, `uuid`, `json`, `rust_decimal`/`bigdecimal` for `NUMERIC`).

Shared code goes in the library part of the crate: the pool setup and the Rust types for our rows.

```rust
// file: sqlx-demo/src/lib.rs
use sqlx::postgres::{PgPool, PgPoolOptions};
use std::time::Duration;

/// Mirrors the PostgreSQL enum `order_status`.
#[derive(Debug, Clone, Copy, PartialEq, sqlx::Type)]
#[sqlx(type_name = "order_status", rename_all = "lowercase")]
pub enum OrderStatus {
    New,
    Paid,
    Shipped,
    Cancelled,
}

/// One row of `orders`. FromRow maps columns to fields by name.
#[derive(Debug, sqlx::FromRow)]
pub struct Order {
    pub id: i64,
    pub customer_id: i64,
    pub status: OrderStatus,
    pub note: Option<String>, // nullable column -> Option
}

pub async fn connect() -> anyhow::Result<PgPool> {
    dotenvy::dotenv().ok(); // load .env if present
    let url = std::env::var("DATABASE_URL")?;
    let pool = PgPoolOptions::new()
        .max_connections(5) // upper bound of open connections
        .min_connections(0)
        .acquire_timeout(Duration::from_secs(3)) // wait at most 3 s for a free connection
        .idle_timeout(Duration::from_secs(600))
        .connect(&url)
        .await?;
    Ok(pool)
}

/// Start every demo from the same data, so the outputs are repeatable.
pub async fn reset(pool: &PgPool) -> anyhow::Result<()> {
    sqlx::query("TRUNCATE orders, order_items RESTART IDENTITY").execute(pool).await?;
    Ok(())
}
```

### 13.4 Runtime-checked queries: `query`, `query_as`, `query_scalar`

The plain functions build a query at run time. Always pass values with `.bind()` (they become `$1`, `$2`... parameters sent separately from the SQL text); never format values into the SQL string.

```rust
// file: sqlx-demo/src/bin/runtime.rs
use futures::TryStreamExt;
use sqlx::Row;
use sqlx_demo::{Order, OrderStatus, connect, reset};

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let pool = connect().await?;
    reset(&pool).await?;

    // execute(): for statements without rows; returns rows_affected
    for (customer, note) in [(1_i64, Some("gift")), (1, None), (2, None)] {
        let result = sqlx::query("INSERT INTO orders (customer_id, note) VALUES ($1, $2)")
            .bind(customer)
            .bind(note)
            .execute(&pool)
            .await?;
        print!("inserted {} row; ", result.rows_affected());
    }
    println!();

    // query_as: rows -> structs that derive FromRow
    let orders: Vec<Order> = sqlx::query_as("SELECT id, customer_id, status, note FROM orders WHERE customer_id = $1 ORDER BY id")
        .bind(1_i64)
        .fetch_all(&pool)
        .await?;
    println!("{orders:#?}");

    // fetch_optional: zero or one row
    let missing: Option<Order> = sqlx::query_as("SELECT id, customer_id, status, note FROM orders WHERE id = $1")
        .bind(999_i64)
        .fetch_optional(&pool)
        .await?;
    println!("order 999: {missing:?}");

    // query_scalar: a single value
    let count: i64 = sqlx::query_scalar("SELECT count(*) FROM orders").fetch_one(&pool).await?;
    println!("{count} orders");

    // Enums bind as the PostgreSQL enum type
    let paid = sqlx::query("UPDATE orders SET status = $1 WHERE id = $2")
        .bind(OrderStatus::Paid)
        .bind(1_i64)
        .execute(&pool)
        .await?;
    println!("paid: {} row(s)", paid.rows_affected());

    // RETURNING gives you generated values back
    let id: i64 = sqlx::query_scalar("INSERT INTO orders (customer_id) VALUES ($1) RETURNING id")
        .bind(2_i64)
        .fetch_one(&pool)
        .await?;
    println!("new id {id}");

    // Untyped access by column name, and streaming rows one by one
    let mut rows = sqlx::query("SELECT o.id, c.name, o.status::text AS status FROM orders o JOIN customers c ON c.id = o.customer_id ORDER BY o.id")
        .fetch(&pool); // a Stream: rows arrive while you process them
    while let Some(row) = rows.try_next().await? {
        let id: i64 = row.get("id");
        let name: String = row.try_get("name")?;
        let status: String = row.get("status");
        println!("  #{id} {name:<4} {status}");
    }

    // Errors: a constraint violation
    let err = sqlx::query("INSERT INTO orders (customer_id) VALUES ($1)")
        .bind(42_i64)
        .execute(&pool)
        .await
        .unwrap_err();
    if let Some(db) = err.as_database_error() {
        println!("db error: code={:?} constraint={:?}", db.code(), db.constraint());
        println!("  is_foreign_key_violation={}", db.is_foreign_key_violation());
    }
    Ok(())
}
```

```console
$ cd sqlx-demo
$ cargo run -q --bin runtime
inserted 1 row; inserted 1 row; inserted 1 row;
[
    Order {
        id: 1,
        customer_id: 1,
        status: New,
        note: Some(
            "gift",
        ),
    },
    Order {
        id: 2,
        customer_id: 1,
        status: New,
        note: None,
    },
]
order 999: None
3 orders
paid: 1 row(s)
new id 4
  #1 Ada  paid
  #2 Ada  new
  #3 Bob  new
  #4 Bob  new
db error: code=Some("23503") constraint=Some("orders_customer_id_fkey")
  is_foreign_key_violation=true
```

What to know about these functions:

| Method | Returns | Use when |
|---|---|---|
| `execute(&pool)` | `PgQueryResult` (`rows_affected()`) | `INSERT`/`UPDATE`/`DELETE` without `RETURNING` |
| `fetch_one` | the row, or `Err(RowNotFound)` | exactly one row is expected |
| `fetch_optional` | `Option<row>` | zero or one row (lookups by id) |
| `fetch_all` | `Vec<row>` | small result sets |
| `fetch` | a `Stream` of rows | large result sets: constant memory |

The first argument is an **executor**: `&PgPool` (takes a connection from the pool for this one query), `&mut PgConnection`, or `&mut *tx` for a transaction ([13.6](#136-transactions)). Database errors keep the PostgreSQL error code (`23503` is `foreign_key_violation`), so you can map a unique-constraint violation to `409 Conflict` and a foreign-key violation to `422`.

> **SQLx 0.9 and dynamic SQL.** Since 0.9, `sqlx::query()` accepts string literals (`&'static str`) directly, but a `String` built at run time must be wrapped in `sqlx::AssertSqlSafe(...)`. The wrapper is a speed bump against SQL injection: it marks the places where SQL is assembled dynamically, so reviewers can check that only trusted fragments (column names from a fixed list, never user input) go into it. For queries with optional filters, use `sqlx::QueryBuilder`, which pushes bound parameters for you (`push_bind`).

### 13.5 Compile-time checked queries: `query!` and `query_as!`

The macros take the SQL as a literal, connect to `DATABASE_URL` **while compiling**, ask PostgreSQL to prepare the statement, and generate code with the exact parameter and column types:

```rust
// file: sqlx-demo/src/bin/compile_time.rs
use sqlx_demo::{Order, OrderStatus, connect, reset};

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let pool = connect().await?;
    reset(&pool).await?;

    // query!: an anonymous record type with one field per column
    let rec = sqlx::query!(
        "INSERT INTO orders (customer_id, note) VALUES ($1, $2) RETURNING id, created_at",
        1_i64,           // checked against BIGINT
        "ring twice"     // checked against TEXT
    )
    .fetch_one(&pool)
    .await?;
    println!("id={} created_at is {}", rec.id, std::any::type_name_of_val(&rec.created_at));

    // query_as!: into your own struct. Custom types (our enum) need an
    // override in the column alias: "status: OrderStatus"
    let order = sqlx::query_as!(
        Order,
        r#"SELECT id, customer_id, status AS "status: OrderStatus", note FROM orders WHERE id = $1"#,
        rec.id
    )
    .fetch_one(&pool)
    .await?;
    println!("{order:?}");

    // Nullability: PostgreSQL cannot tell that count(*) is never NULL, so SQLx
    // infers Option<i64>. "total!" forces non-null; "x?" forces nullable.
    let n = sqlx::query_scalar!("SELECT count(*) FROM orders").fetch_one(&pool).await?;
    let m = sqlx::query_scalar!(r#"SELECT count(*) AS "total!" FROM orders"#).fetch_one(&pool).await?;
    println!("inferred: {n:?}, forced: {m}");

    // Binding the enum: the parameter type is the PostgreSQL enum, so tell SQLx our type
    let updated = sqlx::query!(
        "UPDATE orders SET status = $1 WHERE id = $2",
        OrderStatus::Paid as OrderStatus,
        rec.id
    )
    .execute(&pool)
    .await?;
    println!("updated {}", updated.rows_affected());
    Ok(())
}
```

```console
$ cd sqlx-demo
$ cargo run -q --bin compile_time
id=1 created_at is time::offset_date_time::OffsetDateTime
Order { id: 1, customer_id: 1, status: New, note: Some("ring twice") }
inferred: Some(1), forced: 1
updated 1
```

Now the point of it all. A query with a typo in a column name, and one that reads a nullable column into a non-`Option` field:

```toml
# file: sqlx-bad/Cargo.toml
[package]
name = "sqlx-bad"
version = "0.1.0"
edition = "2024"

[dependencies]
sqlx = { version = "0.9.1", default-features = false, features = ["runtime-tokio", "postgres", "macros"] }
tokio = { version = "1.54.1", features = ["full"] }
```

```rust
// file: sqlx-bad/src/main.rs
// ❌ does not compile: the SQL is checked against the database
struct Row {
    id: i64,
    note: String, // the column is nullable: must be Option<String>
}

#[tokio::main]
async fn main() {
    let pool = sqlx::PgPool::connect("postgres://unused").await.unwrap();
    let _ = sqlx::query!("SELECT id, notes FROM orders").fetch_all(&pool).await;
    let _ = sqlx::query_as!(Row, "SELECT id, note FROM orders").fetch_all(&pool).await;
}
```

```console
$ cp sqlx-demo/.env sqlx-bad/.env
$ cd sqlx-bad
$ cargo build -q 2>&1 | grep -E -A3 '^error'
error: error returned from database: column "notes" does not exist at line <any>
  --> src/main.rs:11:13
   |
11 |     let _ = sqlx::query!("SELECT id, notes FROM orders").fetch_all(&pool).await;
--
error[E0277]: the trait bound `std::string::String: From<Option<std::string::String>>` is not satisfied
  --> src/main.rs:12:13
   |
12 |     let _ = sqlx::query_as!(Row, "SELECT id, note FROM orders").fetch_all(&pool).await;
--
error: could not compile `sqlx-bad` (bin "sqlx-bad") due to 2 previous errors
```

PostgreSQL itself reported the typo (the `at line N` part is the line in PostgreSQL's own C source that raised the error, not a line of your query), and the type mismatch for `note` was found from the column's nullability. Neither error would have been noticed by the compiler with runtime queries, or by a JPA/EF Core app before it ran the query.

### 13.6 Transactions

`pool.begin()` returns a `Transaction`. Run queries on it with `&mut *tx`; call `tx.commit()` to commit. If the transaction is **dropped without commit** (an early `return`, a `?`, a panic), it is **rolled back**. That makes the error path correct by default.

```rust
// file: sqlx-demo/src/bin/transactions.rs
use sqlx::PgPool;
use sqlx_demo::{connect, reset};

struct Line<'a> {
    sku: &'a str,
    quantity: i32,
    unit_price_cents: i64,
}

/// Inserts an order with its lines atomically: all rows or none.
async fn place_order(pool: &PgPool, customer_id: i64, lines: &[Line<'_>]) -> Result<i64, sqlx::Error> {
    let mut tx = pool.begin().await?;

    let order_id: i64 = sqlx::query_scalar!(
        "INSERT INTO orders (customer_id) VALUES ($1) RETURNING id",
        customer_id
    )
    .fetch_one(&mut *tx)
    .await?;

    for (i, line) in lines.iter().enumerate() {
        sqlx::query!(
            "INSERT INTO order_items (order_id, line, sku, quantity, unit_price_cents) VALUES ($1, $2, $3, $4, $5)",
            order_id,
            i as i32 + 1,
            line.sku,
            line.quantity,
            line.unit_price_cents
        )
        .execute(&mut *tx)
        .await?; // an error here drops tx -> ROLLBACK
    }

    tx.commit().await?;
    Ok(order_id)
}

/// Pessimistic locking: SELECT ... FOR UPDATE inside a transaction.
async fn pay(pool: &PgPool, order_id: i64) -> Result<bool, sqlx::Error> {
    let mut tx = pool.begin().await?;
    let status: Option<String> = sqlx::query_scalar!(
        "SELECT status::text FROM orders WHERE id = $1 FOR UPDATE",
        order_id
    )
    .fetch_optional(&mut *tx)
    .await?
    .flatten();
    if status.as_deref() != Some("new") {
        return Ok(false); // tx dropped: rollback, lock released
    }
    sqlx::query!("UPDATE orders SET status = 'paid' WHERE id = $1", order_id)
        .execute(&mut *tx)
        .await?;
    tx.commit().await?;
    Ok(true)
}

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let pool = connect().await?;
    reset(&pool).await?;

    let ok = place_order(&pool, 1, &[
        Line { sku: "BOOK-1", quantity: 2, unit_price_cents: 1250 },
        Line { sku: "PEN-7", quantity: 1, unit_price_cents: 300 },
    ])
    .await?;
    println!("placed order {ok}");

    // The second line violates CHECK (quantity > 0): the whole order is rolled back
    let err = place_order(&pool, 1, &[
        Line { sku: "BOOK-1", quantity: 1, unit_price_cents: 1250 },
        Line { sku: "BAD-0", quantity: 0, unit_price_cents: 100 },
    ])
    .await
    .unwrap_err();
    println!("failed: {}", err.as_database_error().map(|e| e.message()).unwrap_or_default());

    let orders: i64 = sqlx::query_scalar!(r#"SELECT count(*) AS "n!" FROM orders"#).fetch_one(&pool).await?;
    let items: i64 = sqlx::query_scalar!(r#"SELECT count(*) AS "n!" FROM order_items"#).fetch_one(&pool).await?;
    println!("{orders} order(s), {items} item(s) in the database");

    println!("pay #{ok}: {}", pay(&pool, ok).await?);
    println!("pay #{ok} again: {}", pay(&pool, ok).await?);

    let total: Option<i64> = sqlx::query_scalar!(
        "SELECT sum(quantity * unit_price_cents)::bigint FROM order_items WHERE order_id = $1",
        ok
    )
    .fetch_one(&pool)
    .await?;
    println!("total of #{ok}: {total:?} cents");
    Ok(())
}
```

```console
$ cd sqlx-demo
$ cargo run -q --bin transactions
placed order 1
failed: new row for relation "order_items" violates check constraint "order_items_quantity_check"
1 order(s), 2 item(s) in the database
pay #1: true
pay #1 again: false
total of #1: Some(2800) cents
```

A rolled-back insert still consumes a value of the identity sequence (sequences are not transactional): the next order will get id 3, not 2, so gaps in ids are normal. Other transaction tools: `tx.rollback()` for an explicit rollback; `sqlx::query("SET TRANSACTION ISOLATION LEVEL SERIALIZABLE")` as the first statement for a stricter isolation level (then retry on serialization failures, error code `40001`); savepoints happen automatically when you call `begin()` on a transaction.

### 13.7 Offline mode: building without a database

Compile-time checking needs a database at build time, which is inconvenient in CI and in Docker builds. **Offline mode** solves it: `cargo sqlx prepare` runs the build against the database once and saves the metadata of every query into a `.sqlx/` directory, which you commit. When the environment variable `SQLX_OFFLINE=true` is set (or no `DATABASE_URL` is available), the macros read `.sqlx/` instead of connecting.

```console
$ cd sqlx-demo
$ cargo sqlx prepare 2>&1 | tail -1
query data written to .sqlx in the current directory; please check this into version control
$ ls .sqlx | wc -l
12
$ mv .env .env.off && touch src/bin/compile_time.rs src/bin/transactions.rs
$ SQLX_OFFLINE=true cargo build -q --bins && echo "built offline"
built offline
$ mv .env.off .env
```

`cargo sqlx prepare --check` (for CI) fails when `.sqlx/` is out of date with the queries in the code. In a workspace, run `cargo sqlx prepare --workspace`.

### 13.8 Connection pools

A `PgPool` holds up to `max_connections` open connections. Each query borrows one and returns it; when all are busy, callers wait up to `acquire_timeout` and then fail with `PoolTimedOut`. Sizing rules:

- PostgreSQL has a hard connection limit (`max_connections`, default 100) shared by **all** instances of your service: 10 replicas × 20 connections already need 200. Use a pooler such as PgBouncer when you need many replicas.
- Since a query holds the connection only while it runs, a small pool (5 to 20) usually serves many concurrent requests. A transaction holds its connection until commit or rollback, so keep transactions short and never wait for a slow HTTP call inside one.
- Clone the pool into your axum state; it is an `Arc` inside.

```rust
// file: sqlx-demo/src/bin/pool.rs
use sqlx::postgres::PgPoolOptions;
use std::time::{Duration, Instant};

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    dotenvy::dotenv().ok();
    let pool = PgPoolOptions::new()
        .max_connections(2)
        .acquire_timeout(Duration::from_millis(1500))
        .connect(&std::env::var("DATABASE_URL")?)
        .await?;

    // 6 queries that each take 200 ms, through 2 connections: about 3 rounds
    let start = Instant::now();
    let tasks: Vec<_> = (0..6)
        .map(|_| {
            let pool = pool.clone();
            tokio::spawn(async move { sqlx::query("SELECT pg_sleep(0.2)").execute(&pool).await })
        })
        .collect();
    for t in tasks {
        t.await??;
    }
    println!("6 queries x 200 ms on 2 connections: ~{} ms", start.elapsed().as_millis() / 100 * 100);
    println!("pool size={} idle={}", pool.size(), pool.num_idle());

    // Hold both connections, then try to get a third one
    let _c1 = pool.acquire().await?;
    let _c2 = pool.acquire().await?;
    match pool.acquire().await {
        Ok(_) => println!("got a third connection?"),
        Err(e) => println!("third acquire: {e}"),
    }
    Ok(())
}
```

```console
$ cd sqlx-demo
$ cargo run -q --bin pool
6 queries x 200 ms on 2 connections: ~<any> ms
pool size=2 idle=<any>
third acquire: pool timed out while waiting for an open connection
```

### 13.9 Diesel and SeaORM

**[Diesel](https://diesel.rs)** (2.4) is the oldest Rust ORM/query builder. Queries are Rust expressions over a `schema.rs` that the `diesel` CLI generates from your migrations, so column names and types are checked by the type system, without a database at build time. It is synchronous (`diesel-async` adds async connections for PostgreSQL and MySQL), and it is fast. This runnable example uses SQLite, compiled into the program with the `bundled` feature of `libsqlite3-sys`, so it needs no database server:

```toml
# file: diesel-demo/Cargo.toml
[package]
name = "diesel-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
diesel = { version = "2.4.1", features = ["sqlite", "returning_clauses_for_sqlite_3_35"] }
libsqlite3-sys = { version = "0.40.0", features = ["bundled"] }
```

```rust
// file: diesel-demo/src/main.rs
use diesel::prelude::*;

// Normally generated into src/schema.rs by `diesel migration run`
diesel::table! {
    orders (id) {
        id -> Integer,
        customer -> Text,
        status -> Text,
        total_cents -> BigInt,
    }
}

#[derive(Debug, Queryable, Selectable)]
#[diesel(table_name = orders)]
#[diesel(check_for_backend(diesel::sqlite::Sqlite))] // clearer errors if fields and columns disagree
struct Order {
    id: i32,
    customer: String,
    status: String,
    total_cents: i64,
}

#[derive(Insertable)]
#[diesel(table_name = orders)]
struct NewOrder<'a> {
    customer: &'a str,
    status: &'a str,
    total_cents: i64,
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut conn = SqliteConnection::establish(":memory:")?;
    diesel::sql_query(
        "CREATE TABLE orders (id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
         customer TEXT NOT NULL, status TEXT NOT NULL, total_cents BIGINT NOT NULL)",
    )
    .execute(&mut conn)?;

    // INSERT ... RETURNING, typed
    let new = [
        NewOrder { customer: "ada", status: "new", total_cents: 2500 },
        NewOrder { customer: "bob", status: "paid", total_cents: 900 },
        NewOrder { customer: "ada", status: "paid", total_cents: 4100 },
    ];
    let n = diesel::insert_into(orders::table).values(&new).execute(&mut conn)?;
    println!("{n} rows inserted");

    // A query built from typed columns: a typo or a type mismatch does not compile
    let paid: Vec<Order> = orders::table
        .filter(orders::status.eq("paid"))
        .order(orders::total_cents.desc())
        .select(Order::as_select())
        .load(&mut conn)?;
    for o in &paid {
        println!("{} {} {} {}", o.id, o.customer, o.status, o.total_cents);
    }

    // UPDATE and an aggregate
    diesel::update(orders::table.find(1)).set(orders::status.eq("paid")).execute(&mut conn)?;
    // max() of a BigInt column is a nullable BigInt -> Option<i64>.
    // (sum() would be NUMERIC, as in SQL, and need a decimal type.)
    let ada_max: Option<i64> = orders::table
        .filter(orders::customer.eq("ada"))
        .select(diesel::dsl::max(orders::total_cents))
        .first(&mut conn)?;
    println!("ada's largest order: {ada_max:?}");

    // Transactions: commit on Ok, rollback on Err
    let result: Result<(), diesel::result::Error> = conn.transaction(|conn| {
        diesel::delete(orders::table).execute(conn)?;
        Err(diesel::result::Error::RollbackTransaction) // changed our mind
    });
    let count: i64 = orders::table.count().get_result(&mut conn)?;
    println!("{result:?}; still {count} orders");
    Ok(())
}
```

```console
$ cd diesel-demo
$ cargo run -q
3 rows inserted
3 ada paid 4100
2 bob paid 900
ada's largest order: Some(4100)
Err(RollbackTransaction); still 3 orders
```

**[SeaORM](https://www.sea-ql.org/SeaORM/)** (2.0) is an async ORM on top of SQLx, closest to JPA or EF Core: entities generated by `sea-orm-cli generate entity` from an existing database (or written by hand), relations, an `ActiveModel` for inserts and updates, and a migration framework. A query looks like this (fragment, not run):

```rust
// Fragment (not run): `order` is a module generated by sea-orm-cli.
let paid: Vec<order::Model> = order::Entity::find()
    .filter(order::Column::Status.eq("paid"))
    .order_by_desc(order::Column::TotalCents)
    .all(&db)
    .await?;

let mut am: order::ActiveModel = paid[0].clone().into();
am.status = Set("shipped".to_owned());
am.update(&db).await?;
```

Which one? **SQLx** when you like SQL and want compile-time checked queries with minimal abstraction (the most common choice for services). **Diesel** when you want a type-checked query builder and maximum performance, and sync code (or `diesel-async`) is fine. **SeaORM** when you want an ORM with entities and relations, or when you come from JPA/EF Core and want a familiar model. For embedded SQLite in a CLI or desktop app, the synchronous **`rusqlite`** is the simplest option ([guide 09](09-cli-and-systems-programming.md) has CLI-side storage).

The database container stays up for the next sections; [section 20](#20-the-orders-service-complete-project) removes it.

## 14. Authentication: password hashing and JWT

Two building blocks cover most API authentication:

- **Password hashing** with a slow, salted, memory-hard function. Never store passwords, never hash them with SHA-256 or MD5. The current recommendation (OWASP) is **Argon2id**, provided by the [`argon2`](https://docs.rs/argon2) crate of the RustCrypto project.
- **JSON Web Tokens** (JWT, RFC 7519): after login, the server issues a signed token with *claims* (who the user is, roles, expiry); the client sends it back in `Authorization: Bearer <token>`; the server verifies the signature and the expiry without a database lookup. The [`jsonwebtoken`](https://docs.rs/jsonwebtoken) crate implements it.

```toml
# file: auth-demo/Cargo.toml
[package]
name = "auth-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
argon2 = "0.6.0"
jsonwebtoken = { version = "12.0.0", features = ["rust_crypto"] }
axum = "0.8.9"
axum-extra = { version = "0.12.6", features = ["typed-header"] }
tokio = { version = "1.54.1", features = ["full"] }
serde = { version = "1.0.230", features = ["derive"] }
serde_json = "1.0.157"
```

Since version 10, `jsonwebtoken` makes you choose its cryptography backend with a feature: `rust_crypto` (pure Rust) or `aws_lc_rs` (AWS-LC, faster, needs a C compiler). With neither, you must install your own `CryptoProvider`.

### 14.1 Hashing passwords with Argon2id

```rust
// file: auth-demo/src/bin/hashing.rs
use argon2::{
    Algorithm, Argon2, Params, Version,
    password_hash::{PasswordHasher, PasswordVerifier, phc::PasswordHash},
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Default parameters: Argon2id v19, 19 MiB memory, 2 iterations, 1 lane
    // (the OWASP minimum). A random salt is generated for every hash.
    let argon2 = Argon2::default();
    let hash = argon2.hash_password(b"correct horse battery staple")?.to_string();
    let again = argon2.hash_password(b"correct horse battery staple")?.to_string();

    // A PHC string: algorithm, version, parameters, salt and hash in one field
    let parts: Vec<&str> = hash.split('$').collect();
    println!("algorithm={} version={} params={}", parts[1], parts[2], parts[3]);
    println!("same password, different salts -> different hashes: {}", hash != again);

    // Verification reads the parameters and the salt from the stored string
    let parsed = PasswordHash::new(&hash)?;
    println!("right password: {:?}", argon2.verify_password(b"correct horse battery staple", &parsed));
    println!("wrong password: {:?}", argon2.verify_password(b"Tr0ub4dor&3", &parsed).map_err(|e| e.to_string()));

    // Stronger parameters for new hashes; old hashes still verify with their own parameters
    let strong = Argon2::new(Algorithm::Argon2id, Version::V0x13, Params::new(64 * 1024, 3, 1, None)?);
    let h2 = strong.hash_password(b"pw")?.to_string();
    println!("{}", h2.split('$').nth(3).unwrap());
    println!("verified by the default instance: {}", argon2.verify_password(b"pw", &PasswordHash::new(&h2)?).is_ok());
    Ok(())
}
```

```console
$ cd auth-demo
$ cargo run -q --release --bin hashing
algorithm=argon2id version=v=19 params=m=19456,t=2,p=1
same password, different salts -> different hashes: true
right password: Ok(())
wrong password: Err("invalid password")
m=65536,t=3,p=1
verified by the default instance: true
```

(`--release` because Argon2 is deliberately expensive and the unoptimized debug build is many times slower.) Rules:

- Store the whole PHC string in one column; it contains everything needed to verify.
- Hashing takes tens of milliseconds of CPU on purpose. In an async server, run it with `tokio::task::spawn_blocking` so it does not block a runtime thread ([guide 05](05-concurrency-and-async.md)); the server below does this.
- Compare secrets (API keys, tokens) in constant time; `verify_password` already does.

### 14.2 A login flow with JWT

```rust
// file: auth-demo/src/bin/server.rs
use argon2::{
    Argon2,
    password_hash::{PasswordHasher, PasswordVerifier, phc::PasswordHash},
};
use axum::{
    Json, Router,
    extract::{FromRef, FromRequestParts, State},
    http::{StatusCode, request::Parts},
    response::{IntoResponse, Response},
    routing::{get, post},
};
use axum_extra::{
    TypedHeader,
    headers::{Authorization, authorization::Bearer},
};
use jsonwebtoken::{DecodingKey, EncodingKey, Header, Validation, decode, encode};
use serde::{Deserialize, Serialize};
use serde_json::json;
use std::{
    collections::HashMap,
    sync::{Arc, RwLock},
    time::{SystemTime, UNIX_EPOCH},
};

// ---------- keys and state ----------

#[derive(Clone)]
struct Keys {
    encoding: EncodingKey,
    decoding: DecodingKey,
}

#[derive(Clone)]
struct AppState {
    keys: Keys,
    users: Arc<RwLock<HashMap<String, (String, Role)>>>, // name -> (PHC hash, role)
}

impl FromRef<AppState> for Keys {
    fn from_ref(s: &AppState) -> Keys {
        s.keys.clone()
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
enum Role {
    Customer,
    Admin,
}

// ---------- claims ----------

#[derive(Debug, Serialize, Deserialize)]
struct Claims {
    sub: String, // subject: the user
    role: Role,
    iss: String, // issuer
    exp: u64,    // expiry, seconds since the Unix epoch (validated by default)
    iat: u64,    // issued at
}

const ISSUER: &str = "orders-auth";

fn now() -> u64 {
    SystemTime::now().duration_since(UNIX_EPOCH).unwrap().as_secs()
}

// ---------- errors ----------

enum AuthError {
    MissingToken,
    InvalidToken(String),
    WrongCredentials,
    Forbidden,
}

impl IntoResponse for AuthError {
    fn into_response(self) -> Response {
        let (status, msg) = match self {
            AuthError::MissingToken => (StatusCode::UNAUTHORIZED, "missing bearer token".to_string()),
            AuthError::InvalidToken(why) => (StatusCode::UNAUTHORIZED, format!("invalid token: {why}")),
            AuthError::WrongCredentials => (StatusCode::UNAUTHORIZED, "wrong user name or password".into()),
            AuthError::Forbidden => (StatusCode::FORBIDDEN, "admins only".into()),
        };
        // RFC 6750: tell the client which scheme to use
        (status, [("www-authenticate", "Bearer")], Json(json!({ "error": msg }))).into_response()
    }
}

// ---------- the extractor: a verified user ----------

impl<S> FromRequestParts<S> for Claims
where
    Keys: FromRef<S>, // works with any state that contains Keys
    S: Send + Sync,
{
    type Rejection = AuthError;

    async fn from_request_parts(parts: &mut Parts, state: &S) -> Result<Self, Self::Rejection> {
        let TypedHeader(Authorization(bearer)) =
            TypedHeader::<Authorization<Bearer>>::from_request_parts(parts, state)
                .await
                .map_err(|_| AuthError::MissingToken)?;
        let keys = Keys::from_ref(state);
        let mut validation = Validation::default(); // HS256, checks exp
        validation.set_issuer(&[ISSUER]);
        validation.leeway = 0; // default is 60 s of clock skew tolerance
        let data = decode::<Claims>(bearer.token(), &keys.decoding, &validation)
            .map_err(|e| AuthError::InvalidToken(e.to_string()))?;
        Ok(data.claims)
    }
}

// ---------- handlers ----------

#[derive(Deserialize)]
struct Credentials {
    username: String,
    password: String,
}

async fn register(State(state): State<AppState>, Json(c): Json<Credentials>) -> StatusCode {
    // Hashing is CPU-heavy: keep it off the async worker threads
    let hash = tokio::task::spawn_blocking(move || {
        Argon2::default().hash_password(c.password.as_bytes()).map(|h| h.to_string())
    })
    .await
    .unwrap()
    .unwrap();
    let role = if c.username == "root" { Role::Admin } else { Role::Customer };
    state.users.write().unwrap().insert(c.username, (hash, role));
    StatusCode::CREATED
}

async fn login(State(state): State<AppState>, Json(c): Json<Credentials>) -> Result<Json<serde_json::Value>, AuthError> {
    let stored = state.users.read().unwrap().get(&c.username).cloned();
    let Some((hash, role)) = stored else {
        return Err(AuthError::WrongCredentials); // same message as a wrong password
    };
    let password = c.password.clone();
    let ok = tokio::task::spawn_blocking(move || {
        let parsed = PasswordHash::new(&hash).expect("stored hash is valid");
        Argon2::default().verify_password(password.as_bytes(), &parsed).is_ok()
    })
    .await
    .unwrap();
    if !ok {
        return Err(AuthError::WrongCredentials);
    }
    let iat = now();
    let claims = Claims { sub: c.username, role, iss: ISSUER.into(), iat, exp: iat + 15 * 60 };
    let token = encode(&Header::default(), &claims, &state.keys.encoding).unwrap();
    Ok(Json(json!({ "access_token": token, "token_type": "Bearer", "expires_in": 900 })))
}

async fn me(claims: Claims) -> String {
    format!("hello {} ({:?})\n", claims.sub, claims.role)
}

async fn admin(claims: Claims) -> Result<&'static str, AuthError> {
    if claims.role != Role::Admin {
        return Err(AuthError::Forbidden);
    }
    Ok("admin area\n")
}

#[tokio::main]
async fn main() {
    // In production: a long random secret from a secret store, or RS256/ES256 key pairs
    let secret = std::env::var("JWT_SECRET").unwrap_or_else(|_| "dev-only-secret-at-least-32-bytes-long!".into());
    let keys = Keys {
        encoding: EncodingKey::from_secret(secret.as_bytes()).unwrap(),
        decoding: DecodingKey::from_secret(secret.as_bytes()).unwrap(),
    };
    let state = AppState { keys, users: Default::default() };
    let app = Router::new()
        .route("/register", post(register))
        .route("/login", post(login))
        .route("/me", get(me))
        .route("/admin", get(admin))
        .with_state(state);
    let listener = tokio::net::TcpListener::bind("127.0.0.1:52840").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

A helper script logs in and extracts the token with `sed` (to avoid depending on `jq`):

```sh
# file: auth-demo/login.sh
#!/bin/sh
# usage: login.sh USER PASSWORD -> prints the access token
curl -s -H 'content-type: application/json' \
     -d "{\"username\":\"$1\",\"password\":\"$2\"}" http://127.0.0.1:52840/login |
  sed -n 's/.*"access_token":"\([^"]*\)".*/\1/p'
```

```console
$ cd auth-demo
$ cargo run -q --release --bin server &
$ curl -s -o /dev/null -w '%{http_code}\n' -H 'content-type: application/json' -d '{"username":"ada","password":"s3cret-pass"}' http://127.0.0.1:52840/register
201
$ curl -s -o /dev/null -w '%{http_code}\n' -H 'content-type: application/json' -d '{"username":"root","password":"r00t-pass"}' http://127.0.0.1:52840/register
201
$ curl -s -w ' [%{http_code}]\n' -H 'content-type: application/json' -d '{"username":"ada","password":"nope"}' http://127.0.0.1:52840/login
{"error":"wrong user name or password"} [401]
$ curl -s -w ' [%{http_code}]\n' http://127.0.0.1:52840/me
{"error":"missing bearer token"} [401]
$ curl -s -H "authorization: Bearer $(sh login.sh ada s3cret-pass)" http://127.0.0.1:52840/me
hello ada (Customer)
$ curl -s -w ' [%{http_code}]\n' -H "authorization: Bearer $(sh login.sh ada s3cret-pass)" http://127.0.0.1:52840/admin
{"error":"admins only"} [403]
$ curl -s -H "authorization: Bearer $(sh login.sh root r00t-pass)" http://127.0.0.1:52840/admin
admin area
$ curl -s -w ' [%{http_code}]\n' -H "authorization: Bearer $(sh login.sh ada s3cret-pass)x" http://127.0.0.1:52840/me
{"error":"invalid token: InvalidSignature"} [401]
$ sh login.sh ada s3cret-pass | cut -d. -f2 | tr '_-' '/+' | base64 -d 2>/dev/null | sed -E 's/"(exp|iat)":[0-9]+/"\1":N/g'; echo
{"sub":"ada","role":"customer","iss":"orders-auth","exp":N,"iat":N}
```

The last command decodes the middle part of the token, which is just Base64URL-encoded JSON: **a JWT is signed, not encrypted**. Anyone holding it can read the claims, so never put secrets in them.

### 14.3 What can go wrong with a token

```rust
// file: auth-demo/src/bin/tokens.rs
use jsonwebtoken::{Algorithm, DecodingKey, EncodingKey, Header, Validation, decode, encode};
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
struct Claims {
    sub: String,
    exp: u64,
}

fn main() -> Result<(), jsonwebtoken::errors::Error> {
    let key = EncodingKey::from_secret(b"secret-one-at-least-32-bytes-long!!")?;
    let right = DecodingKey::from_secret(b"secret-one-at-least-32-bytes-long!!")?;
    let wrong = DecodingKey::from_secret(b"secret-two-at-least-32-bytes-long!!")?;
    let now = std::time::SystemTime::now().duration_since(std::time::UNIX_EPOCH).unwrap().as_secs();

    let valid = encode(&Header::default(), &Claims { sub: "ada".into(), exp: now + 60 }, &key)?;
    let expired = encode(&Header::default(), &Claims { sub: "ada".into(), exp: now - 120 }, &key)?;
    let hs512 = encode(&Header::new(Algorithm::HS512), &Claims { sub: "ada".into(), exp: now + 60 }, &key)?;

    let v = Validation::new(Algorithm::HS256);
    let show = |label: &str, r: Result<jsonwebtoken::TokenData<Claims>, _>| match r {
        Ok(t) => println!("{label:<22} ok, sub={}", t.claims.sub),
        Err(e) => println!("{label:<22} {e:?}"),
    };
    show("valid", decode::<Claims>(&valid, &right, &v));
    show("expired", decode::<Claims>(&expired, &right, &v));
    show("wrong key", decode::<Claims>(&valid, &wrong, &v));
    show("unexpected algorithm", decode::<Claims>(&hs512, &right, &v));
    show("garbage", decode::<Claims>("not.a.jwt", &right, &v));
    Ok(())
}
```

```console
$ cd auth-demo
$ cargo run -q --bin tokens
valid                  ok, sub=ada
expired                Error(ExpiredSignature)
wrong key              Error(InvalidSignature)
unexpected algorithm   Error(InvalidAlgorithm)
garbage                Error(Base64(Invalid last symbol 0x74 ('t') at offset 2, decoded as 0b00101101.))
```

Production notes:

- **Pin the algorithm** in `Validation` (it is, by default) and never accept `alg: none`. With HS256 every service that verifies tokens also holds the secret that signs them; when several services verify tokens, use an asymmetric algorithm (RS256, ES256, EdDSA): the identity provider signs with a private key and services verify with the public key, usually fetched as a JWKS document.
- Keep access tokens **short-lived** (5 to 15 minutes) and use refresh tokens (stored server-side, revocable) to get new ones; a JWT cannot be revoked before it expires.
- Validate `iss` and `aud` when the token comes from an identity provider (Keycloak, Auth0, Entra ID, Cognito). Then your service usually only verifies tokens and never sees passwords: use OpenID Connect and let the provider handle login.
- For cookie-based sessions in server-rendered apps, look at `tower-sessions` and `axum-login`.

## 15. WebSockets and Server-Sent Events

Two ways to push data from server to client:

| | WebSockets | Server-Sent Events (SSE) |
|---|---|---|
| Direction | both ways, messages in any order | server → client only |
| Protocol | an HTTP/1.1 `Upgrade` to a separate framed protocol | a normal HTTP response that never ends, `text/event-stream` |
| Browser API | `WebSocket` | `EventSource` (automatic reconnect, `Last-Event-ID`) |
| Through proxies | needs upgrade support | plain HTTP: works almost everywhere, HTTP/2 multiplexing |
| Use for | chat, collaborative editing, games | notifications, progress, live dashboards, LLM token streams |

Choose SSE when the client only listens; it is simpler and more robust. Both are built into axum (WebSockets behind the `ws` feature).

```toml
# file: realtime-demo/Cargo.toml
[package]
name = "realtime-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
axum = { version = "0.8.9", features = ["ws"] }
tokio = { version = "1.54.1", features = ["full"] }
tokio-stream = { version = "0.1.19", features = ["sync"] }
tokio-tungstenite = "0.30.0"
futures = "0.3.34"
serde = { version = "1.0.230", features = ["derive"] }
serde_json = "1.0.157"
```

### 15.1 The server

```rust
// file: realtime-demo/src/bin/server.rs
use axum::{
    Router,
    extract::{
        Path, State,
        ws::{Message, WebSocket, WebSocketUpgrade},
    },
    response::{
        IntoResponse,
        sse::{Event, KeepAlive, Sse},
    },
    routing::{any, get, post},
};
use futures::{SinkExt, Stream, StreamExt, stream};
use serde::Serialize;
use std::{convert::Infallible, time::Duration};
use tokio::sync::broadcast;
use tokio_stream::wrappers::BroadcastStream;

#[derive(Clone, Serialize)]
struct OrderEvent {
    order_id: u64,
    status: &'static str,
}

#[derive(Clone)]
struct AppState {
    chat: broadcast::Sender<String>,
    orders: broadcast::Sender<OrderEvent>,
}

// ---------- WebSocket: echo ----------

async fn ws_echo(ws: WebSocketUpgrade) -> impl IntoResponse {
    // The handler only accepts the upgrade; the socket is handled in a new task
    ws.on_upgrade(|mut socket: WebSocket| async move {
        while let Some(Ok(msg)) = socket.recv().await {
            match msg {
                Message::Text(t) => {
                    let reply = format!("echo: {}", t.to_uppercase());
                    if socket.send(Message::Text(reply.into())).await.is_err() {
                        break; // client went away
                    }
                }
                Message::Close(_) => break,
                _ => {} // Binary, Ping (Pong is answered automatically), Pong
            }
        }
    })
}

// ---------- WebSocket: chat room via a broadcast channel ----------

async fn ws_chat(ws: WebSocketUpgrade, State(state): State<AppState>) -> impl IntoResponse {
    ws.on_upgrade(move |socket| async move {
        let (mut sender, mut receiver) = socket.split(); // write half and read half
        let mut rx = state.chat.subscribe();

        // Task 1: forward room messages to this client
        let mut send_task = tokio::spawn(async move {
            while let Ok(text) = rx.recv().await {
                if sender.send(Message::Text(text.into())).await.is_err() {
                    break;
                }
            }
        });
        // Task 2: publish this client's messages to the room
        let tx = state.chat.clone();
        let mut recv_task = tokio::spawn(async move {
            while let Some(Ok(Message::Text(text))) = receiver.next().await {
                let _ = tx.send(text.to_string());
            }
        });
        // When either side finishes, stop the other
        tokio::select! {
            _ = &mut send_task => recv_task.abort(),
            _ = &mut recv_task => send_task.abort(),
        }
    })
}

// ---------- SSE: a finite demo stream ----------

async fn sse_demo() -> Sse<impl Stream<Item = Result<Event, Infallible>>> {
    let events = stream::iter(1..=3).then(|i| async move {
        tokio::time::sleep(Duration::from_millis(100)).await;
        Ok(Event::default().event("tick").id(i.to_string()).data(format!("tick number {i}")))
    });
    Sse::new(events)
}

// ---------- SSE: live order events from a broadcast channel ----------

async fn sse_orders(State(state): State<AppState>) -> Sse<impl Stream<Item = Result<Event, Infallible>>> {
    let stream = BroadcastStream::new(state.orders.subscribe())
        .filter_map(|msg| async move { msg.ok() }) // skip "lagged" errors of slow clients
        .map(|e| Ok(Event::default().event("order").json_data(e).unwrap()));
    // KeepAlive sends a comment every 15 s so proxies do not close an idle stream
    Sse::new(stream).keep_alive(KeepAlive::new().interval(Duration::from_secs(15)))
}

async fn pay(Path(id): Path<u64>, State(state): State<AppState>) -> &'static str {
    let _ = state.orders.send(OrderEvent { order_id: id, status: "paid" });
    "ok\n"
}

#[tokio::main]
async fn main() {
    let state = AppState {
        chat: broadcast::channel(100).0,
        orders: broadcast::channel(100).0,
    };
    let app = Router::new()
        .route("/ws/echo", any(ws_echo))
        .route("/ws/chat", any(ws_chat))
        .route("/events/demo", get(sse_demo))
        .route("/events/orders", get(sse_orders))
        .route("/orders/{id}/pay", post(pay))
        .with_state(state);
    let listener = tokio::net::TcpListener::bind("127.0.0.1:52850").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

Notes on the WebSocket API:

- `WebSocketUpgrade` is an extractor that checks the upgrade headers; `on_upgrade` returns the `101 Switching Protocols` response and runs your closure once the connection is upgraded. Register the route with `any(...)` (or `get`): HTTP/1.1 upgrades use `GET`, and WebSockets over HTTP/2 (RFC 8441) use `CONNECT`, which `any` also accepts.
- `socket.split()` (from `futures::StreamExt`) gives independent read and write halves, so one task can read while another writes. The `select!` + `abort` pattern ensures that when a client disconnects, both tasks end.
- A `broadcast` channel delivers every message to every subscriber; a subscriber that falls more than the capacity behind gets a `Lagged` error and skips messages.

### 15.2 A WebSocket client

`tokio-tungstenite` is the usual WebSocket client (and the library underneath axum's server side):

```rust
// file: realtime-demo/src/bin/ws_client.rs
use futures::{SinkExt, StreamExt};
use tokio_tungstenite::{connect_async, tungstenite::Message};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Echo
    let (mut ws, response) = connect_async("ws://127.0.0.1:52850/ws/echo").await?;
    println!("handshake status: {}", response.status());
    for text in ["hello", "orders"] {
        ws.send(Message::Text(text.into())).await?;
        if let Some(msg) = ws.next().await {
            println!("{}", msg?.into_text()?);
        }
    }
    ws.close(None).await?;

    // Chat: two clients in the same room
    let (mut alice, _) = connect_async("ws://127.0.0.1:52850/ws/chat").await?;
    let (mut bob, _) = connect_async("ws://127.0.0.1:52850/ws/chat").await?;
    tokio::time::sleep(std::time::Duration::from_millis(100)).await; // let both subscribe
    alice.send(Message::Text("alice: hi bob".into())).await?;
    println!("bob got:   {}", bob.next().await.unwrap()?.into_text()?);
    println!("alice got: {}", alice.next().await.unwrap()?.into_text()?);
    Ok(())
}
```

```console
$ cd realtime-demo
$ cargo build -q --bins
$ cargo run -q --bin server &
$ curl -s -o /dev/null http://127.0.0.1:52850/events/demo
$ cargo run -q --bin ws_client
handshake status: 101 Switching Protocols
echo: HELLO
echo: ORDERS
bob got:   alice: hi bob
alice got: alice: hi bob
```

### 15.3 Server-Sent Events with curl

`curl -N` disables output buffering so events appear as they arrive:

```console
$ cd realtime-demo
$ cargo run -q --bin server &
$ curl -s -N http://127.0.0.1:52850/events/demo
event: tick
id: 1
data: tick number 1

event: tick
id: 2
data: tick number 2

event: tick
id: 3
data: tick number 3
$ curl -s -D - -o /dev/null http://127.0.0.1:52850/events/demo
HTTP/1.1 200 OK
content-type: text/event-stream
cache-control: no-cache
transfer-encoding: chunked
date: <any>
```

The wire format is plain text: `event:` (the type, which `EventSource.addEventListener("tick", ...)` listens for), `id:` (sent back by the browser as `Last-Event-ID` when it reconnects, so you can resume), `data:` (the payload; multi-line data becomes several `data:` lines), and a blank line ends each event.

The live stream: subscribe in the background, then trigger events with ordinary requests.

```console
$ cd realtime-demo
$ cargo run -q --bin server &
$ curl -s -o /dev/null http://127.0.0.1:52850/events/demo
$ (curl -s -N --max-time 1 http://127.0.0.1:52850/events/orders > events.txt &) ; sleep 0.3; curl -s -X POST http://127.0.0.1:52850/orders/7/pay; curl -s -X POST http://127.0.0.1:52850/orders/8/pay; sleep 1
ok
ok
$ cat events.txt
event: order
data: {"order_id":7,"status":"paid"}

event: order
data: {"order_id":8,"status":"paid"}
```

In production, the broadcast channel would be fed by the code that changes orders, or by a message broker subscription (PostgreSQL `LISTEN/NOTIFY` via `sqlx::postgres::PgListener`, Redis pub/sub, NATS, Kafka) so that events reach clients connected to *any* replica.

## 16. gRPC with Tonic

[gRPC](https://grpc.io) is a contract-first RPC protocol: the API is defined in a `.proto` file (Protocol Buffers), and code for clients and servers is generated from it. Messages are compact binary, transport is HTTP/2, and streaming in both directions is built in. It is common between internal services. In Rust:

- [`prost`](https://docs.rs/prost) generates Rust structs from protobuf messages,
- [`tonic`](https://docs.rs/tonic) is the gRPC client and server (on hyper and tower, so Tower middleware works),
- `tonic-prost-build` runs both generators from a **build script** (`build.rs`) at compile time.

Since tonic 0.14 the protobuf integration lives in separate crates (`tonic-prost` at run time, `tonic-prost-build` at build time); older tutorials use `tonic-build` with `tonic_build::compile_protos`.

### 16.1 The contract

```proto
// file: grpc-demo/proto/orders.proto
syntax = "proto3";

package orders.v1;

service OrderService {
  // Unary: one request, one response
  rpc CreateOrder (CreateOrderRequest) returns (Order);
  rpc GetOrder (GetOrderRequest) returns (Order);
  // Server streaming: one request, a stream of responses
  rpc WatchOrder (GetOrderRequest) returns (stream OrderStatusUpdate);
}

enum OrderStatus {
  ORDER_STATUS_UNSPECIFIED = 0;  // proto3 enums must start with 0
  ORDER_STATUS_NEW = 1;
  ORDER_STATUS_PAID = 2;
  ORDER_STATUS_SHIPPED = 3;
}

message OrderItem {
  string sku = 1;
  uint32 quantity = 2;
  int64 unit_price_cents = 3;
}

message CreateOrderRequest {
  string customer = 1;
  repeated OrderItem items = 2;
}

message GetOrderRequest {
  uint64 id = 1;
}

message Order {
  uint64 id = 1;
  string customer = 2;
  OrderStatus status = 3;
  repeated OrderItem items = 4;
  int64 total_cents = 5;
}

message OrderStatusUpdate {
  uint64 id = 1;
  OrderStatus status = 2;
}
```

### 16.2 Build setup: `build.rs` and `protoc`

Code generation needs the Protocol Buffers compiler, **`protoc`**, which is not a Rust program and is often not installed (it is not on this machine). The `protoc-bin-vendored` crate ships prebuilt `protoc` binaries for the common platforms; the build script points the `PROTOC` environment variable at it, so the build works anywhere without a system install.

```toml
# file: grpc-demo/Cargo.toml
[package]
name = "grpc-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
tonic = "0.14.9"
tonic-prost = "0.14.9"
prost = "0.14.6"
tokio = { version = "1.54.1", features = ["full"] }
tokio-stream = "0.1.19"

[build-dependencies]
tonic-prost-build = "0.14.9"
protoc-bin-vendored = "3.3.0"
```

```rust
// file: grpc-demo/build.rs
fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Use the vendored protoc unless the user provides one.
    if std::env::var_os("PROTOC").is_none() {
        // SAFETY: build scripts are single-threaded at this point.
        unsafe { std::env::set_var("PROTOC", protoc_bin_vendored::protoc_bin_path()?) };
    }
    tonic_prost_build::configure()
        .build_server(true)
        .build_client(true)
        .compile_protos(&["proto/orders.proto"], &["proto"])?;
    // Re-run this script only when the contract changes
    println!("cargo:rerun-if-changed=proto/orders.proto");
    Ok(())
}
```

`std::env::set_var` is an `unsafe` function since edition 2024, because changing the environment while other threads read it is undefined behavior on some platforms; a build script's `main` runs before any other thread exists, so it is sound here. The generated code is written to `OUT_DIR` (inside `target/`), and `tonic::include_proto!("orders.v1")` includes it. It is shared by both binaries through the library:

```rust
// file: grpc-demo/src/lib.rs
/// The code generated from proto/orders.proto (package orders.v1)
pub mod pb {
    tonic::include_proto!("orders.v1");
}
```

### 16.3 The server

The build generates a trait, `pb::order_service_server::OrderService`, with one async method per RPC. You implement it:

```rust
// file: grpc-demo/src/bin/server.rs
use grpc_demo::pb::{
    CreateOrderRequest, GetOrderRequest, Order, OrderStatus, OrderStatusUpdate,
    order_service_server::{OrderService, OrderServiceServer},
};
use std::{collections::HashMap, pin::Pin, sync::Mutex, time::Duration};
use tokio_stream::Stream;
use tonic::{Request, Response, Status, transport::Server};

#[derive(Default)]
struct Orders {
    orders: Mutex<HashMap<u64, Order>>,
}

#[tonic::async_trait]
impl OrderService for Orders {
    async fn create_order(&self, req: Request<CreateOrderRequest>) -> Result<Response<Order>, Status> {
        let req = req.into_inner();
        if req.items.is_empty() {
            return Err(Status::invalid_argument("an order needs at least one item"));
        }
        let total_cents = req.items.iter().map(|i| i.quantity as i64 * i.unit_price_cents).sum();
        let mut orders = self.orders.lock().unwrap();
        let order = Order {
            id: orders.len() as u64 + 1,
            customer: req.customer,
            status: OrderStatus::New as i32, // enums are i32 on the wire
            items: req.items,
            total_cents,
        };
        orders.insert(order.id, order.clone());
        Ok(Response::new(order))
    }

    async fn get_order(&self, req: Request<GetOrderRequest>) -> Result<Response<Order>, Status> {
        let id = req.get_ref().id;
        self.orders
            .lock()
            .unwrap()
            .get(&id)
            .cloned()
            .map(Response::new)
            .ok_or_else(|| Status::not_found(format!("order {id} not found")))
    }

    // Server streaming: an associated type for the stream
    type WatchOrderStream = Pin<Box<dyn Stream<Item = Result<OrderStatusUpdate, Status>> + Send>>;

    async fn watch_order(&self, req: Request<GetOrderRequest>) -> Result<Response<Self::WatchOrderStream>, Status> {
        let id = req.into_inner().id;
        let (tx, rx) = tokio::sync::mpsc::channel(4);
        tokio::spawn(async move {
            for status in [OrderStatus::New, OrderStatus::Paid, OrderStatus::Shipped] {
                let update = OrderStatusUpdate { id, status: status as i32 };
                if tx.send(Ok(update)).await.is_err() {
                    break; // the client cancelled the call
                }
                tokio::time::sleep(Duration::from_millis(100)).await;
            }
        });
        Ok(Response::new(Box::pin(tokio_stream::wrappers::ReceiverStream::new(rx))))
    }
}

/// An interceptor runs before every call: here, a static token in the metadata
fn check_token(req: Request<()>) -> Result<Request<()>, Status> {
    match req.metadata().get("authorization").and_then(|v| v.to_str().ok()) {
        Some("Bearer demo-token") => Ok(req),
        _ => Err(Status::unauthenticated("missing or invalid token")),
    }
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let addr = "127.0.0.1:52860".parse()?;
    let service = OrderServiceServer::with_interceptor(Orders::default(), check_token);
    println!("gRPC server on {addr} (service {})", <OrderServiceServer<Orders> as tonic::server::NamedService>::NAME);
    Server::builder().add_service(service).serve(addr).await?;
    Ok(())
}
```

### 16.4 The client

```rust
// file: grpc-demo/src/bin/client.rs
use grpc_demo::pb::{CreateOrderRequest, GetOrderRequest, OrderItem, order_service_client::OrderServiceClient};
use tokio_stream::StreamExt;
use tonic::{Code, Request, metadata::MetadataValue};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let channel = tonic::transport::Channel::from_static("http://127.0.0.1:52860").connect().await?;

    // Without the token: the interceptor rejects every call
    let mut anonymous = OrderServiceClient::new(channel.clone());
    let err = anonymous.get_order(GetOrderRequest { id: 1 }).await.unwrap_err();
    println!("anonymous: {:?} {}", err.code(), err.message());

    // A client-side interceptor adds the token to every request
    let token: MetadataValue<_> = "Bearer demo-token".parse()?;
    let mut client = OrderServiceClient::with_interceptor(channel, move |mut req: Request<()>| {
        req.metadata_mut().insert("authorization", token.clone());
        Ok(req)
    });

    let order = client
        .create_order(CreateOrderRequest {
            customer: "ada".into(),
            items: vec![
                OrderItem { sku: "BOOK-1".into(), quantity: 2, unit_price_cents: 1250 },
                OrderItem { sku: "PEN-7".into(), quantity: 1, unit_price_cents: 300 },
            ],
        })
        .await?
        .into_inner();
    println!("created #{} for {}: {} cents, status {:?}", order.id, order.customer, order.total_cents, order.status());

    let err = client.create_order(CreateOrderRequest { customer: "bob".into(), items: vec![] }).await.unwrap_err();
    println!("empty order: {:?} {}", err.code(), err.message());

    match client.get_order(GetOrderRequest { id: 99 }).await {
        Err(s) if s.code() == Code::NotFound => println!("get 99: not found ({})", s.message()),
        other => println!("unexpected: {other:?}"),
    }

    // Server streaming: read updates as they arrive
    let mut stream = client.watch_order(GetOrderRequest { id: order.id }).await?.into_inner();
    while let Some(update) = stream.next().await {
        let update = update?;
        println!("update: order {} is now {}", update.id, update.status().as_str_name());
    }
    Ok(())
}
```

```console
$ cd grpc-demo
$ cargo build -q --bins
$ cargo run -q --bin server &
$ curl -s --http2-prior-knowledge -o /dev/null http://127.0.0.1:52860/
$ cargo run -q --bin client
anonymous: Unauthenticated missing or invalid token
created #1 for ada: 2800 cents, status New
empty order: InvalidArgument an order needs at least one item
get 99: not found (order 99 not found)
update: order 1 is now ORDER_STATUS_NEW
update: order 1 is now ORDER_STATUS_PAID
update: order 1 is now ORDER_STATUS_SHIPPED
```

(The `curl` line only waits until the server listens: gRPC is HTTP/2, so `--http2-prior-knowledge` gets an answer.)

What the generated code gives you:

- one Rust struct per message (`prost` derives `Message`, `Clone`, `PartialEq`, `Debug`), `repeated` fields as `Vec<T>`, `optional` scalars as `Option<T>`, nested messages as `Option<M>`;
- enums as Rust enums, but the **field** is stored as `i32` (a newer server may send values an older client does not know). Read it with the generated getter (`order.status()`, which maps unknown values to the default) and set it with `OrderStatus::Paid as i32`;
- a client struct with one `async` method per RPC, and a server trait plus a `...Server` wrapper that is a `tower::Service`.

Errors are `tonic::Status`: a gRPC code (`InvalidArgument`, `NotFound`, `Unauthenticated`, `PermissionDenied`, `Unavailable`, `DeadlineExceeded`...) plus a message. Map your domain errors to codes the way you map them to HTTP statuses. Other things you will need: deadlines (`request.set_timeout(...)`), TLS (`tonic` feature `tls-ring` or `tls-aws-lc`), health checking (`tonic-health`), server reflection for tools like `grpcurl` (`tonic-reflection`), and gRPC-Web for browsers (`tonic-web`). Because `tonic` is built on Tower, the `tower-http` layers of [section 8](#8-middleware-with-tower-and-tower-http) (tracing, timeouts) work on gRPC servers too, and an axum router and a tonic service can even share one port.

## 17. Background jobs

Work that should not delay the HTTP response (sending e-mails, calling slow partners, generating reports) or that runs on a schedule (cleanups, retries) belongs in background jobs. There are two families:

- **In-process jobs**: Tokio tasks fed by a channel. Simple and fast, but jobs are lost if the process dies. Fine for best-effort work (cache warm-up, metrics) and for work you can redo.
- **Durable jobs**: the job is a row in a database (or a message in a broker) and survives restarts and crashes. Needed for anything that must happen exactly once from the user's point of view (charge, ship, notify).

```toml
# file: jobs-demo/Cargo.toml
[package]
name = "jobs-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
tokio = { version = "1.54.1", features = ["full"] }
tokio-util = "0.7.20"
sqlx = { version = "0.9.1", default-features = false, features = ["runtime-tokio", "postgres", "json"] }
serde = { version = "1.0.230", features = ["derive"] }
serde_json = "1.0.157"
anyhow = "1.0.105"
dotenvy = "0.15.7"
```

### 17.1 An in-process worker pool

A bounded `mpsc` channel is the queue; a fixed number of worker tasks pull from it. The bound gives **back-pressure**: when workers fall behind, producers wait (or, with `try_send`, get an error they can turn into `503`) instead of using unbounded memory.

```rust
// file: jobs-demo/src/bin/in_process.rs
use std::{sync::Arc, time::Duration};
use tokio::sync::{Mutex, mpsc};
use tokio_util::sync::CancellationToken;

#[derive(Debug)]
enum Job {
    SendEmail { to: String },
    GenerateInvoice { order_id: u64 },
}

async fn handle(worker: usize, job: Job) {
    tokio::time::sleep(Duration::from_millis(50)).await; // pretend to work
    match job {
        Job::SendEmail { to } => println!("worker {worker}: e-mail sent to {to}"),
        Job::GenerateInvoice { order_id } => println!("worker {worker}: invoice for order {order_id}"),
    }
}

#[tokio::main]
async fn main() {
    let (tx, rx) = mpsc::channel::<Job>(8); // capacity 8: back-pressure beyond that
    let rx = Arc::new(Mutex::new(rx)); // workers share the receiving end
    let token = CancellationToken::new();
    let mut workers = tokio::task::JoinSet::new();

    for w in 1..=2 {
        let rx = rx.clone();
        workers.spawn(async move {
            loop {
                // Hold the lock only while receiving, not while working
                let job = rx.lock().await.recv().await;
                match job {
                    Some(job) => handle(w, job).await,
                    None => break, // channel closed and drained: stop
                }
            }
        });
    }

    // A periodic job, stopped by the token
    let ticker_token = token.clone();
    workers.spawn(async move {
        let mut interval = tokio::time::interval(Duration::from_millis(120));
        interval.set_missed_tick_behavior(tokio::time::MissedTickBehavior::Skip);
        let mut runs = 0;
        loop {
            tokio::select! {
                _ = ticker_token.cancelled() => break,
                _ = interval.tick() => runs += 1,
            }
        }
        println!("cleanup job ran {} times", if runs >= 2 { "several" } else { "too few" });
    });

    // Producers (normally: request handlers holding a clone of tx)
    for i in 1..=3 {
        tx.send(Job::GenerateInvoice { order_id: i }).await.unwrap();
    }
    tx.send(Job::SendEmail { to: "ada@example.com".into() }).await.unwrap();
    match tx.try_send(Job::SendEmail { to: "bob@example.com".into() }) {
        Ok(()) => println!("queued without waiting"),
        Err(e) => println!("queue full: {e}"),
    }

    // Shutdown: closing all senders lets workers drain the queue and stop
    drop(tx);
    tokio::time::sleep(Duration::from_millis(400)).await;
    token.cancel();
    while workers.join_next().await.is_some() {}
    println!("all workers stopped");
}
```

```console
$ cd jobs-demo
$ cargo run -q --bin in_process | sed 's/worker [0-9]/worker N/' | sort
all workers stopped
cleanup job ran several times
queued without waiting
worker N: e-mail sent to ada@example.com
worker N: e-mail sent to bob@example.com
worker N: invoice for order 1
worker N: invoice for order 2
worker N: invoice for order 3
```

(The `sed` and `sort` hide which worker ran which job and in what order: two workers run in parallel and that varies from run to run.) Things to get right: limit concurrency (a fixed worker count, or a `Semaphore`); decide what happens to queued jobs on shutdown (here they are drained before exit); catch errors and panics per job so one bad job does not kill a worker (`JoinSet` reports panics as `JoinError`).

### 17.2 Durable jobs in PostgreSQL with `SKIP LOCKED`

PostgreSQL makes a good job queue for moderate volumes: a `jobs` table, and workers that claim rows with `SELECT ... FOR UPDATE SKIP LOCKED`. `SKIP LOCKED` makes each worker skip rows another worker has locked, so several workers (in several processes) never take the same job, and a crashed worker's transaction is rolled back, which releases its job for others. Inserting the job in the **same transaction** as the business change (the order) gives you the *transactional outbox* pattern: either both happen or neither.

This example uses the PostgreSQL container from [section 13](#13-databases-with-sqlx-and-postgresql) and runtime queries (the table is created by the program itself).

```rust
// file: jobs-demo/src/bin/pg_queue.rs
use serde::{Deserialize, Serialize};
use sqlx::{PgPool, Row};
use std::time::Duration;

#[derive(Debug, Serialize, Deserialize)]
#[serde(tag = "kind", rename_all = "snake_case")]
enum Job {
    SendConfirmation { order_id: i64 },
}

async fn setup(pool: &PgPool) -> anyhow::Result<()> {
    sqlx::query("DROP TABLE IF EXISTS jobs").execute(pool).await?;
    sqlx::query(
        "CREATE TABLE jobs (
            id         BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
            payload    JSONB NOT NULL,
            attempts   INT NOT NULL DEFAULT 0,
            run_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
            done_at    TIMESTAMPTZ
        )",
    )
    .execute(pool)
    .await?;
    Ok(())
}

async fn enqueue(pool: &PgPool, job: &Job) -> anyhow::Result<()> {
    sqlx::query("INSERT INTO jobs (payload) VALUES ($1)")
        .bind(sqlx::types::Json(job)) // serialized to JSONB
        .execute(pool)
        .await?;
    Ok(())
}

/// Claims one due job, runs it, marks it done; all in one transaction.
async fn work_one(pool: &PgPool, worker: &str) -> anyhow::Result<bool> {
    let mut tx = pool.begin().await?;
    let row = sqlx::query(
        "SELECT id, payload FROM jobs
         WHERE done_at IS NULL AND run_at <= now()
         ORDER BY id
         FOR UPDATE SKIP LOCKED
         LIMIT 1",
    )
    .fetch_optional(&mut *tx)
    .await?;
    let Some(row) = row else { return Ok(false) }; // nothing to do

    let id: i64 = row.get("id");
    let sqlx::types::Json(job): sqlx::types::Json<Job> = row.get("payload");
    tokio::time::sleep(Duration::from_millis(30)).await; // the actual work
    println!("{worker} ran job {id}: {job:?}");

    sqlx::query("UPDATE jobs SET done_at = now(), attempts = attempts + 1 WHERE id = $1")
        .bind(id)
        .execute(&mut *tx)
        .await?;
    tx.commit().await?;
    Ok(true)
}

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    dotenvy::from_filename("../sqlx-demo/.env").ok(); // reuse section 13's DATABASE_URL
    let pool = PgPool::connect(&std::env::var("DATABASE_URL")?).await?;
    setup(&pool).await?;
    for order_id in 1..=6 {
        enqueue(&pool, &Job::SendConfirmation { order_id }).await?;
    }

    // Three concurrent workers drain the queue without ever sharing a job
    let mut handles = Vec::new();
    for name in ["w1", "w2", "w3"] {
        let pool = pool.clone();
        handles.push(tokio::spawn(async move {
            let mut done = 0;
            while work_one(&pool, name).await.unwrap() {
                done += 1;
            }
            done
        }));
    }
    let mut total = 0;
    for h in handles {
        total += h.await?;
    }
    let left: i64 = sqlx::query_scalar("SELECT count(*) FROM jobs WHERE done_at IS NULL").fetch_one(&pool).await?;
    let max_attempts: i32 = sqlx::query_scalar("SELECT max(attempts) FROM jobs").fetch_one(&pool).await?;
    println!("jobs run: {total}, left: {left}, max attempts per job: {max_attempts}");
    Ok(())
}
```

```console
$ cd jobs-demo
$ cargo run -q --bin pg_queue | sed 's/^w[0-9]/wN/' | sort -k4 -n
jobs run: 6, left: 0, max attempts per job: 1
wN ran job 1: SendConfirmation { order_id: 1 }
wN ran job 2: SendConfirmation { order_id: 2 }
wN ran job 3: SendConfirmation { order_id: 3 }
wN ran job 4: SendConfirmation { order_id: 4 }
wN ran job 5: SendConfirmation { order_id: 5 }
wN ran job 6: SendConfirmation { order_id: 6 }
```

Six jobs, three workers (which worker got which job varies, so the output hides it), each job run exactly once (`max attempts per job: 1`). A production version adds a retry policy (on failure: increment `attempts`, set `run_at = now() + backoff`, give up after N attempts), and wakes workers with `LISTEN/NOTIFY` instead of polling. Do not hold the transaction open during very long jobs; for those, mark the row as `running` with a lease time in a short transaction, and let another worker take it over when the lease expires.

Libraries: [`apalis`](https://docs.rs/apalis) (1.x) is a full job framework with Redis, PostgreSQL and SQLite backends, retries, cron schedules and monitoring; `tokio-cron-scheduler` runs cron-style schedules in process. For high volumes or fan-out to many services, use a broker (Kafka via `rdkafka`, RabbitMQ via `lapin`, NATS via `async-nats`).

## 18. Rate limiting and load shedding

Two different protections, often confused:

- **Rate limiting** caps how many requests *one client* (an IP, an API key, a user) may send per unit of time, to share capacity fairly and to slow down abuse such as password guessing. Excess requests get **`429 Too Many Requests`**, ideally with a `retry-after` header.
- **Load shedding** protects the *service as a whole*: when it is already processing as much as it can, it rejects extra work immediately with **`503 Service Unavailable`** instead of queueing it until everything times out.

The standard algorithm for rate limiting is GCRA, a precise form of the *token bucket*: each client has a bucket of `burst` tokens, a request takes one, and tokens are refilled at a steady rate. The [`governor`](https://docs.rs/governor) crate implements it, and [`tower_governor`](https://docs.rs/tower_governor) wraps it as a Tower layer.

```toml
# file: limits-demo/Cargo.toml
[package]
name = "limits-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
axum = "0.8.9"
tokio = { version = "1.54.1", features = ["full"] }
tower = { version = "0.5.3", features = ["limit", "load-shed", "util"] }
tower_governor = "0.8.0"
```

```rust
// file: limits-demo/src/main.rs
use axum::{
    BoxError, Router,
    error_handling::HandleErrorLayer,
    http::{Request, StatusCode},
    routing::get,
};
use std::{net::SocketAddr, time::Duration};
use tower::ServiceBuilder;
use tower_governor::{
    GovernorError, GovernorLayer, governor::GovernorConfigBuilder, key_extractor::KeyExtractor,
};

/// Rate-limit by API key instead of by IP address
#[derive(Clone)]
struct ApiKeyExtractor;

impl KeyExtractor for ApiKeyExtractor {
    type Key = String;
    fn extract<T>(&self, req: &Request<T>) -> Result<Self::Key, GovernorError> {
        req.headers()
            .get("x-api-key")
            .and_then(|v| v.to_str().ok())
            .map(str::to_owned)
            .ok_or(GovernorError::UnableToExtractKey)
    }
}

#[tokio::main]
async fn main() {
    // Per IP: a burst of 3, then one new token every 2 seconds.
    // Careful: per_second(n) means "one token every n seconds", not "n per second".
    let per_ip = GovernorConfigBuilder::default()
        .per_second(2)
        .burst_size(3)
        .use_headers() // add x-ratelimit-* and retry-after headers
        .finish()
        .unwrap();

    // Per API key: a burst of 2, refilled every 500 ms
    let per_key = GovernorConfigBuilder::default()
        .key_extractor(ApiKeyExtractor)
        .per_millisecond(500)
        .burst_size(2)
        .finish()
        .unwrap();

    // Load shedding: at most 1 request in flight; reject the rest right away
    let shed = ServiceBuilder::new()
        .layer(HandleErrorLayer::new(|err: BoxError| async move {
            if err.is::<tower::load_shed::error::Overloaded>() {
                (StatusCode::SERVICE_UNAVAILABLE, "overloaded, try again later\n".to_string())
            } else {
                (StatusCode::INTERNAL_SERVER_ERROR, format!("unhandled error: {err}\n"))
            }
        }))
        .load_shed()
        .concurrency_limit(1);

    let app = Router::new()
        .route("/ip", get(|| async { "ok\n" }).layer(GovernorLayer::new(per_ip)))
        .route("/key", get(|| async { "ok\n" }).layer(GovernorLayer::new(per_key)))
        .route(
            "/heavy",
            get(|| async {
                tokio::time::sleep(Duration::from_millis(500)).await;
                "done\n"
            })
            .layer(shed),
        );

    let listener = tokio::net::TcpListener::bind("127.0.0.1:52880").await.unwrap();
    // The per-IP extractor needs the peer address: serve with ConnectInfo
    axum::serve(listener, app.into_make_service_with_connect_info::<SocketAddr>()).await.unwrap();
}
```

```console
$ cd limits-demo
$ cargo run -q &
$ curl -s -o /dev/null http://127.0.0.1:52880/heavy
$ for i in 1 2 3 4 5; do curl -s -o /dev/null -w '%{http_code} ' http://127.0.0.1:52880/ip; done; echo
200 200 200 429 429
$ curl -s -D - -o /dev/null http://127.0.0.1:52880/ip | tr -d '\r' | grep -iE '^(HTTP|retry-after|x-ratelimit)' | sed -E 's/(after): [0-9]+$/\1: N/'
HTTP/1.1 429 Too Many Requests
x-ratelimit-after: N
retry-after: N
x-ratelimit-limit: 3
x-ratelimit-remaining: 0
$ for k in a a a b b; do curl -s -o /dev/null -w "$k:%{http_code} " -H "x-api-key: $k" http://127.0.0.1:52880/key; done; echo
a:200 a:200 a:429 b:200 b:200
$ curl -s -w '[%{http_code}]\n' http://127.0.0.1:52880/key
Unable To Extract Key![500]
$ (curl -s http://127.0.0.1:52880/heavy > first.txt &); sleep 0.1; curl -s -w '[%{http_code}]\n' http://127.0.0.1:52880/heavy; sleep 0.6; cat first.txt
overloaded, try again later
[503]
done
```

What happened:

- `/ip`: the first 3 requests used the burst, the next ones got `429`, with headers that tell the client how long to wait. (The first `curl` to `/heavy` only waited for the server to start.)
- `/key`: each API key has its own bucket (`a` was limited after 2 requests, `b` was not), and a request without a key cannot be classified, which `tower_governor` answers with a `500` by default. You probably want `401` there: `GovernorLayer` has an `error_handler` to map `GovernorError`s to your own responses, or you can reject requests without a key in an earlier middleware. (The `sed` hides the number of seconds to wait, which depends on timing.)
- `/heavy`: while one request was running, the second was rejected at once with `503`; the first one completed normally.

Practical advice:

- Behind a reverse proxy or load balancer, every request comes from the proxy's IP. Use `SmartIpKeyExtractor` (reads `x-forwarded-for`, `x-real-ip`, `forwarded`) **only** if the proxy sets those headers and clients cannot spoof them.
- These limiters keep state in process memory, so each replica limits separately. For a global limit across replicas, use a shared store (Redis with a Lua script or the `redis-cell` module) or limit at the gateway (NGINX, Envoy, an API gateway).
- `governor`'s keyed limiter keeps one entry per key; call `retain_recent()` periodically (the `tower_governor` README shows a cleanup task) so memory does not grow with every IP ever seen.
- `tower::limit::RateLimitLayer` also exists, but it is a single global limit and its service is not `Clone`, so it needs a `BufferLayer` in front of it to work with axum. Prefer `tower_governor`.

## 19. Containerizing a Rust service

A Rust service compiles to a single native binary, so its container image can be tiny: the binary plus (for the usual glibc build) a minimal Linux userland. The standard recipe is a **multi-stage Dockerfile**: a large builder image with the Rust toolchain compiles the program, and only the binary is copied into a small runtime image.

The catch is build time. Docker caches layers, but a plain `COPY . .` followed by `cargo build` rebuilds **all dependencies** whenever any source file changes. [`cargo-chef`](https://github.com/LukeMathWalker/cargo-chef) fixes this: it extracts a "recipe" (the dependency information from `Cargo.toml` and `Cargo.lock`) and builds only the dependencies in a separate, cached layer.

The service for this section reads its port from the environment, binds to all interfaces (`0.0.0.0`: inside a container, `127.0.0.1` is not reachable from outside) and shuts down gracefully on SIGTERM:

```toml
# file: container-demo/Cargo.toml
[package]
name = "container-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
axum = "0.8.9"
tokio = { version = "1.54.1", features = ["rt-multi-thread", "macros", "net", "signal"] }

[profile.release]
strip = true      # smaller binary: no symbols
lto = "thin"      # some cross-crate optimization at a modest build-time cost
```

```rust
// file: container-demo/src/main.rs
use axum::{Router, routing::get};

#[tokio::main]
async fn main() {
    let port: u16 = std::env::var("PORT").ok().and_then(|p| p.parse().ok()).unwrap_or(8080);
    let app = Router::new()
        .route("/", get(|| async { "hello from a container\n" }))
        .route("/health", get(|| async { "ok\n" }));
    let listener = tokio::net::TcpListener::bind(("0.0.0.0", port)).await.unwrap();
    println!("listening on {}", listener.local_addr().unwrap());
    axum::serve(listener, app)
        .with_graceful_shutdown(async {
            let mut term = tokio::signal::unix::signal(tokio::signal::unix::SignalKind::terminate()).unwrap();
            tokio::select! {
                _ = term.recv() => {},
                _ = tokio::signal::ctrl_c() => {},
            }
            println!("SIGTERM received, shutting down");
        })
        .await
        .unwrap();
    println!("bye");
}
```

```dockerfile
# file: container-demo/Dockerfile
# ---- base: Rust toolchain + cargo-chef, pinned ----
FROM lukemathwalker/cargo-chef:0.1.78-rust-1.100.1-slim-trixie AS chef
WORKDIR /app

# ---- planner: compute the dependency recipe ----
FROM chef AS planner
COPY . .
RUN cargo chef prepare --recipe-path recipe.json

# ---- builder: dependencies first (cached), then our code ----
FROM chef AS builder
COPY --from=planner /app/recipe.json recipe.json
RUN cargo chef cook --release --recipe-path recipe.json
COPY . .
RUN cargo build --release --locked --bin container-demo

# ---- runtime: small image, non-root user, just the binary ----
FROM debian:trixie-slim AS runtime
RUN useradd --system --uid 10001 --no-create-home app
COPY --from=builder /app/target/release/container-demo /usr/local/bin/container-demo
USER app
ENV PORT=8080
EXPOSE 8080
# exec form: the binary is PID 1 and receives SIGTERM directly
ENTRYPOINT ["/usr/local/bin/container-demo"]
```

```text
# file: container-demo/.dockerignore
target
.env
.git
```

```console
$ cd container-demo
$ cargo generate-lockfile -q
$ docker build -q -t container-demo:guide . > /dev/null && echo built
built
$ docker image inspect container-demo:guide --format '{{.Config.User}} {{.Config.Entrypoint}}'
app [/usr/local/bin/container-demo]
$ docker run -d --name g08-app -p 127.0.0.1::8080 container-demo:guide > /dev/null
$ curl -s "http://$(docker port g08-app 8080)/"
hello from a container
$ docker stop -t 10 g08-app
g08-app
$ docker logs g08-app
listening on 0.0.0.0:8080
SIGTERM received, shutting down
bye
$ docker inspect g08-app --format 'exit code {{.State.ExitCode}}'
exit code 0
$ docker rm g08-app > /dev/null
$ docker run --rm --entrypoint stat container-demo:guide -c '%s bytes' /usr/local/bin/container-demo
1277912 bytes
```

The binary is about 1.3 MB (stripped, thin LTO); everything else in the image is Debian's base layer (Docker 29 reports about 118 MB on disk, about 30 MB compressed, the same as `debian:trixie-slim` itself). `docker stop` sent SIGTERM, the service finished gracefully, and the exit code is 0. A service that ignored SIGTERM would have been killed after the `-t` timeout with exit code 137.

How the caching works: when you change only `src/main.rs`, the `planner` produces the same `recipe.json`, so the expensive `cargo chef cook` layer comes from the cache and only your crate is recompiled. Without cargo-chef, the common manual trick is to copy `Cargo.toml` and `Cargo.lock`, build with a dummy `main.rs`, then copy the real sources; cargo-chef does the same thing correctly for workspaces and multiple binaries. BuildKit cache mounts (`RUN --mount=type=cache,target=/usr/local/cargo/registry ...`) are an alternative.

### 19.1 Choosing the runtime image

| Runtime image | Size | Notes |
|---|---|---|
| `debian:trixie-slim` | ~30 MB compressed | glibc, a shell and `apt` for debugging; add `ca-certificates` if the service makes outgoing TLS calls with the OS trust store |
| `gcr.io/distroless/cc-debian13` | ~10 MB compressed | glibc and CA certificates, no shell, no package manager: smaller attack surface, harder to debug |
| `scratch` or `distroless/static` | binary only | needs a fully static binary: build for `x86_64-unknown-linux-musl` ([guide 04](04-cargo-tooling-testing.md) covers cross-compilation); musl's allocator is slower, so such services often switch to `mimalloc` or `jemalloc` |
| `alpine` | ~4 MB compressed | musl-based; use it with a musl build, not with a glibc binary |

Checklist for production images: pin the base image versions (or digests), run as a non-root user, use the exec form of `ENTRYPOINT` (so the process is PID 1 and receives SIGTERM; with a shell form, `sh` receives it and your program does not), set no secrets at build time, add a `HEALTHCHECK` or (in Kubernetes) liveness and readiness probes on `/health`, and log to stdout. Deploying the image to Kubernetes is the subject of the [Kubernetes series](../kubernetes/README.md).

## 20. The orders service: complete project

This section puts the guide together: the **orders service** of the series as a real multi-module project. It has a PostgreSQL schema managed by migrations, compile-time checked SQLx queries behind a repository trait, domain rules in plain Rust, Problem Details errors, layered configuration, structured logs with request ids, graceful shutdown, an outbox table for the `OrderPlaced` event, handler tests with an in-memory repository, integration tests against a real PostgreSQL started by `testcontainers`, and a container image. The same service exists in the [Java](../java/README.md) and [.NET](../dotnet/README.md) series; [section 21](#21-comparison-with-spring-boot-and-aspnet-core) compares the three.

### 20.1 Layout

```text
orders-service/
├── Cargo.toml
├── Dockerfile
├── create-migrations.sh      # writes migrations/*.sql (see below)
├── migrations/               # applied at startup by sqlx::migrate!()
├── .sqlx/                    # query metadata for offline builds (cargo sqlx prepare)
├── src/
│   ├── main.rs               # wiring only: config, tracing, pool, migrations, serve
│   ├── lib.rs                # pub fn app(state) -> Router, AppState
│   ├── config.rs             # typed settings from defaults + APP__* env vars
│   ├── telemetry.rs          # tracing subscriber (text or JSON)
│   ├── domain.rs             # Order, OrderStatus, requests/responses, rules (no I/O)
│   ├── error.rs              # AppError -> application/problem+json
│   ├── repo.rs               # OrderRepository trait + PostgreSQL + in-memory impls
│   └── routes.rs             # axum handlers
└── tests/
    ├── handlers.rs           # in-memory repository, tower::oneshot
    └── postgres.rs           # real PostgreSQL in a throwaway container (testcontainers)
```

The dependency direction is the point: `domain` depends on nothing; `repo` and `routes` depend on `domain`; `main` wires everything. Swapping PostgreSQL for the in-memory store in tests requires no change to handlers. [Guide 10](10-idioms-design-troubleshooting.md) discusses this hexagonal structure in general.

```toml
# file: orders-service/Cargo.toml
[package]
name = "orders-service"
version = "0.1.0"
edition = "2024"

[dependencies]
anyhow = "1.0.105"
axum = { version = "0.8.9", features = ["macros"] }
config = { version = "0.15.27", default-features = false }
serde = { version = "1.0.230", features = ["derive"] }
serde_json = "1.0.157"
sqlx = { version = "0.9.1", default-features = false, features = ["runtime-tokio", "tls-rustls", "postgres", "macros", "migrate", "time", "json"] }
thiserror = "2.0.21"
time = { version = "0.3.55", features = ["serde", "formatting", "parsing"] }
tokio = { version = "1.54.1", features = ["rt-multi-thread", "macros", "net", "signal", "time"] }
tower-http = { version = "0.7.1", features = ["trace", "request-id", "timeout", "catch-panic", "limit"] }
tracing = "0.1.44"
tracing-subscriber = { version = "0.3.23", features = ["env-filter", "json"] }

[dev-dependencies]
http-body-util = "0.1.5"
testcontainers = "0.28.0"
tower = { version = "0.5.3", features = ["util"] }

[profile.release]
strip = true
```

### 20.2 The schema

As in [section 13](#13-databases-with-sqlx-and-postgresql), the migration files are written by a script so the guide's test harness can create them; in your repository they are plain files.

```sh
# file: orders-service/create-migrations.sh
mkdir -p migrations && cd migrations

cat > 20261201000001_orders.sql <<'SQL'
CREATE TYPE order_status AS ENUM ('new', 'paid', 'shipped', 'cancelled');

CREATE TABLE orders (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id TEXT NOT NULL,
    status      order_status NOT NULL DEFAULT 'new',
    total_cents BIGINT NOT NULL CHECK (total_cents >= 0),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX orders_status_idx ON orders (status, id);

CREATE TABLE order_items (
    order_id         BIGINT NOT NULL REFERENCES orders (id) ON DELETE CASCADE,
    line             INT NOT NULL,
    sku              TEXT NOT NULL,
    quantity         INT NOT NULL CHECK (quantity > 0),
    unit_price_cents BIGINT NOT NULL CHECK (unit_price_cents >= 0),
    PRIMARY KEY (order_id, line)
);

-- Transactional outbox: events written in the same transaction as the change,
-- published later by a background worker (section 17).
CREATE TABLE order_events (
    id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id     BIGINT NOT NULL REFERENCES orders (id) ON DELETE CASCADE,
    kind         TEXT NOT NULL,
    payload      JSONB NOT NULL,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at TIMESTAMPTZ
);
SQL
```

These are simple (non-reversible) migrations: one `.sql` file each.

### 20.3 Configuration and telemetry

```rust
// file: orders-service/src/config.rs
//! Settings: defaults in code, overridden by APP__SECTION__KEY environment variables.
use serde::Deserialize;

#[derive(Debug, Clone, Deserialize)]
pub struct Settings {
    pub server: ServerSettings,
    pub database: DatabaseSettings,
    /// "text" (default) or "json"
    pub log_format: String,
}

#[derive(Debug, Clone, Deserialize)]
pub struct ServerSettings {
    pub host: String,
    pub port: u16,
    pub request_timeout_secs: u64,
}

#[derive(Debug, Clone, Deserialize)]
pub struct DatabaseSettings {
    pub url: String,
    pub max_connections: u32,
}

impl Settings {
    pub fn load() -> Result<Self, config::ConfigError> {
        config::Config::builder()
            .set_default("server.host", "127.0.0.1")?
            .set_default("server.port", 8080)?
            .set_default("server.request_timeout_secs", 10)?
            .set_default("database.url", "postgres://postgres:secret@localhost:5432/orders")?
            .set_default("database.max_connections", 10)?
            .set_default("log_format", "text")?
            .add_source(
                config::Environment::with_prefix("APP")
                    .prefix_separator("__")
                    .separator("__")
                    .try_parsing(true),
            )
            .build()?
            .try_deserialize()
    }
}
```

```rust
// file: orders-service/src/telemetry.rs
use tracing_subscriber::{EnvFilter, fmt, prelude::*};

/// Installs the global tracing subscriber. RUST_LOG overrides the default filter.
pub fn init(format: &str) {
    let filter = EnvFilter::try_from_default_env()
        .unwrap_or_else(|_| EnvFilter::new("info,orders_service=debug,sqlx=warn"));
    let registry = tracing_subscriber::registry().with(filter);
    if format == "json" {
        registry.with(fmt::layer().json().flatten_event(true)).init();
    } else {
        registry.with(fmt::layer().with_target(false)).init();
    }
}
```

### 20.4 The domain

Pure Rust, no I/O: types, validation and the order life cycle. This is the code you test most, and it is trivial to test.

```rust
// file: orders-service/src/domain.rs
use serde::{Deserialize, Serialize};
use time::OffsetDateTime;

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize, sqlx::Type)]
#[serde(rename_all = "snake_case")]
#[sqlx(type_name = "order_status", rename_all = "lowercase")]
pub enum OrderStatus {
    New,
    Paid,
    Shipped,
    Cancelled,
}

impl OrderStatus {
    /// The order life cycle: New -> Paid -> Shipped, and New/Paid -> Cancelled.
    pub fn can_become(self, next: OrderStatus) -> bool {
        use OrderStatus::*;
        matches!((self, next), (New, Paid) | (Paid, Shipped) | (New | Paid, Cancelled))
    }
}

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct OrderItem {
    pub sku: String,
    pub quantity: i32,
    pub unit_price_cents: i64,
}

#[derive(Debug, Clone, PartialEq)]
pub struct Order {
    pub id: i64,
    pub customer_id: String,
    pub status: OrderStatus,
    pub items: Vec<OrderItem>,
    pub created_at: OffsetDateTime,
}

impl Order {
    pub fn total_cents(&self) -> i64 {
        self.items.iter().map(|i| i.quantity as i64 * i.unit_price_cents).sum()
    }
}

/// The body of POST /orders
#[derive(Debug, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct CreateOrderRequest {
    pub customer_id: String,
    pub items: Vec<OrderItem>,
}

/// A request that passed validation: only this type reaches the repository.
#[derive(Debug, Clone)]
pub struct NewOrder {
    pub customer_id: String,
    pub items: Vec<OrderItem>,
}

#[derive(Debug, Clone, PartialEq, Serialize)]
pub struct FieldError {
    pub field: String,
    pub message: String,
}

pub const MAX_ITEMS: usize = 20;

impl CreateOrderRequest {
    /// Collects every problem instead of stopping at the first one.
    pub fn validate(self) -> Result<NewOrder, Vec<FieldError>> {
        let mut errors = Vec::new();
        let mut err = |field: String, message: &str| errors.push(FieldError { field, message: message.into() });
        if self.customer_id.trim().is_empty() {
            err("customer_id".into(), "must not be empty");
        }
        if self.items.is_empty() || self.items.len() > MAX_ITEMS {
            err("items".into(), "must contain between 1 and 20 items");
        }
        for (i, item) in self.items.iter().enumerate() {
            let valid_sku = item.sku.split_once('-').is_some_and(|(a, b)| {
                !a.is_empty() && a.chars().all(|c| c.is_ascii_uppercase()) && !b.is_empty() && b.chars().all(|c| c.is_ascii_digit())
            });
            if !valid_sku {
                err(format!("items[{i}].sku"), "must look like ABC-123");
            }
            if !(1..=999).contains(&item.quantity) {
                err(format!("items[{i}].quantity"), "must be between 1 and 999");
            }
            if item.unit_price_cents < 0 {
                err(format!("items[{i}].unit_price_cents"), "must not be negative");
            }
        }
        if errors.is_empty() {
            Ok(NewOrder { customer_id: self.customer_id.trim().to_string(), items: self.items })
        } else {
            Err(errors)
        }
    }
}

/// What the API returns for an order
#[derive(Debug, Clone, Serialize, Deserialize, PartialEq)]
pub struct OrderResponse {
    pub id: i64,
    pub customer_id: String,
    pub status: OrderStatus,
    pub items: Vec<OrderItem>,
    pub total_cents: i64,
    #[serde(with = "time::serde::rfc3339")]
    pub created_at: OffsetDateTime,
}

impl From<Order> for OrderResponse {
    fn from(o: Order) -> Self {
        OrderResponse {
            total_cents: o.total_cents(),
            id: o.id,
            customer_id: o.customer_id,
            status: o.status,
            items: o.items,
            created_at: o.created_at,
        }
    }
}

/// The domain event written to the outbox when an order is created
#[derive(Debug, Clone, Serialize, Deserialize, PartialEq)]
pub struct OrderPlaced {
    pub order_id: i64,
    pub customer_id: String,
    pub total_cents: i64,
}

#[cfg(test)]
mod tests {
    use super::*;

    fn item(sku: &str, quantity: i32) -> OrderItem {
        OrderItem { sku: sku.into(), quantity, unit_price_cents: 100 }
    }

    #[test]
    fn life_cycle() {
        use OrderStatus::*;
        assert!(New.can_become(Paid));
        assert!(Paid.can_become(Shipped));
        assert!(Paid.can_become(Cancelled));
        assert!(!Shipped.can_become(Cancelled));
        assert!(!Cancelled.can_become(Paid));
        assert!(!New.can_become(Shipped));
    }

    #[test]
    fn validation_collects_all_errors() {
        let req = CreateOrderRequest { customer_id: " ".into(), items: vec![item("bad", 0), item("OK-1", 1)] };
        let fields: Vec<String> = req.validate().unwrap_err().into_iter().map(|e| e.field).collect();
        assert_eq!(fields, ["customer_id", "items[0].sku", "items[0].quantity"]);
    }

    #[test]
    fn total() {
        let order = Order {
            id: 1,
            customer_id: "c".into(),
            status: OrderStatus::New,
            items: vec![item("A-1", 2), item("B-2", 3)],
            created_at: OffsetDateTime::UNIX_EPOCH,
        };
        assert_eq!(order.total_cents(), 500);
    }
}
```

### 20.5 Errors

```rust
// file: orders-service/src/error.rs
use crate::domain::FieldError;
use axum::{
    extract::rejection::{JsonRejection, PathRejection, QueryRejection},
    http::{StatusCode, header},
    response::{IntoResponse, Response},
};
use serde::Serialize;

#[derive(Debug, thiserror::Error)]
pub enum AppError {
    #[error("order {0} not found")]
    NotFound(i64),
    #[error("the request is invalid")]
    Validation(Vec<FieldError>),
    #[error("{0}")]
    Conflict(String),
    #[error(transparent)]
    Json(#[from] JsonRejection),
    #[error(transparent)]
    Path(#[from] PathRejection),
    #[error(transparent)]
    Query(#[from] QueryRejection),
    #[error(transparent)]
    Internal(#[from] anyhow::Error),
}

impl From<sqlx::Error> for AppError {
    fn from(e: sqlx::Error) -> Self {
        AppError::Internal(e.into())
    }
}

/// RFC 9457 problem details
#[derive(Serialize)]
struct Problem {
    #[serde(rename = "type")]
    kind: &'static str,
    title: &'static str,
    status: u16,
    detail: String,
    #[serde(skip_serializing_if = "Vec::is_empty")]
    errors: Vec<FieldError>,
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let status = match &self {
            AppError::NotFound(_) => StatusCode::NOT_FOUND,
            AppError::Validation(_) => StatusCode::UNPROCESSABLE_ENTITY,
            AppError::Conflict(_) => StatusCode::CONFLICT,
            AppError::Json(r) => r.status(),
            AppError::Path(r) => r.status(),
            AppError::Query(r) => r.status(),
            AppError::Internal(_) => StatusCode::INTERNAL_SERVER_ERROR,
        };
        let detail = match &self {
            AppError::Internal(e) => {
                tracing::error!(error = format!("{e:#}"), "internal error");
                "an unexpected error occurred".to_string()
            }
            AppError::Json(r) => r.body_text(),
            AppError::Path(r) => r.body_text(),
            AppError::Query(r) => r.body_text(),
            other => other.to_string(),
        };
        let errors = match self {
            AppError::Validation(errors) => errors,
            _ => Vec::new(),
        };
        let body = Problem {
            kind: "about:blank",
            title: status.canonical_reason().unwrap_or("Error"),
            status: status.as_u16(),
            detail,
            errors,
        };
        let json = serde_json::to_string(&body).expect("a Problem always serializes");
        (status, [(header::CONTENT_TYPE, "application/problem+json")], json).into_response()
    }
}
```

### 20.6 The repository

The trait is the boundary between the HTTP layer and storage. Its methods return `impl Future<...> + Send` (native async functions in traits); handlers are generic over the repository type, so there is no boxing and no `dyn`. The PostgreSQL implementation uses the compile-time checked macros; the in-memory one serves the handler tests.

```rust
// file: orders-service/src/repo.rs
use crate::domain::{NewOrder, Order, OrderItem, OrderPlaced, OrderStatus};
use sqlx::PgPool;
use std::{
    collections::BTreeMap,
    sync::{Arc, Mutex},
};
use time::OffsetDateTime;

#[derive(Debug, thiserror::Error)]
pub enum RepoError {
    #[error("order {0} not found")]
    NotFound(i64),
    #[error("order {id} is {from:?} and cannot become {to:?}")]
    InvalidTransition { id: i64, from: OrderStatus, to: OrderStatus },
    #[error(transparent)]
    Database(#[from] sqlx::Error),
}

pub trait OrderRepository: Clone + Send + Sync + 'static {
    fn create(&self, new: NewOrder) -> impl Future<Output = Result<Order, RepoError>> + Send;
    fn get(&self, id: i64) -> impl Future<Output = Result<Option<Order>, RepoError>> + Send;
    fn list(&self, status: Option<OrderStatus>, limit: i64, after_id: i64)
        -> impl Future<Output = Result<Vec<Order>, RepoError>> + Send;
    fn change_status(&self, id: i64, to: OrderStatus) -> impl Future<Output = Result<Order, RepoError>> + Send;
    fn ping(&self) -> impl Future<Output = Result<(), RepoError>> + Send;
}

// ---------------- PostgreSQL ----------------

#[derive(Clone)]
pub struct PgOrderRepository {
    pool: PgPool,
}

impl PgOrderRepository {
    pub fn new(pool: PgPool) -> Self {
        Self { pool }
    }

    async fn load(&self, ids: &[i64]) -> Result<Vec<Order>, RepoError> {
        let heads = sqlx::query!(
            r#"SELECT id, customer_id, status AS "status: OrderStatus", created_at
               FROM orders WHERE id = ANY($1) ORDER BY id"#,
            ids
        )
        .fetch_all(&self.pool)
        .await?;
        let lines = sqlx::query!(
            "SELECT order_id, sku, quantity, unit_price_cents FROM order_items
             WHERE order_id = ANY($1) ORDER BY order_id, line",
            ids
        )
        .fetch_all(&self.pool)
        .await?;
        let mut items: BTreeMap<i64, Vec<OrderItem>> = BTreeMap::new();
        for l in lines {
            items.entry(l.order_id).or_default().push(OrderItem {
                sku: l.sku,
                quantity: l.quantity,
                unit_price_cents: l.unit_price_cents,
            });
        }
        Ok(heads
            .into_iter()
            .map(|h| Order {
                items: items.remove(&h.id).unwrap_or_default(),
                id: h.id,
                customer_id: h.customer_id,
                status: h.status,
                created_at: h.created_at,
            })
            .collect())
    }
}

impl OrderRepository for PgOrderRepository {
    #[tracing::instrument(skip_all, fields(customer_id = %new.customer_id))]
    async fn create(&self, new: NewOrder) -> Result<Order, RepoError> {
        let total: i64 = new.items.iter().map(|i| i.quantity as i64 * i.unit_price_cents).sum();
        let mut tx = self.pool.begin().await?;
        let head = sqlx::query!(
            "INSERT INTO orders (customer_id, total_cents) VALUES ($1, $2) RETURNING id, created_at",
            new.customer_id,
            total
        )
        .fetch_one(&mut *tx)
        .await?;
        for (line, item) in new.items.iter().enumerate() {
            sqlx::query!(
                "INSERT INTO order_items (order_id, line, sku, quantity, unit_price_cents)
                 VALUES ($1, $2, $3, $4, $5)",
                head.id,
                line as i32 + 1,
                item.sku,
                item.quantity,
                item.unit_price_cents
            )
            .execute(&mut *tx)
            .await?;
        }
        // The OrderPlaced event goes to the outbox in the same transaction
        let event = OrderPlaced { order_id: head.id, customer_id: new.customer_id.clone(), total_cents: total };
        sqlx::query!(
            "INSERT INTO order_events (order_id, kind, payload) VALUES ($1, 'OrderPlaced', $2)",
            head.id,
            sqlx::types::Json(&event) as _
        )
        .execute(&mut *tx)
        .await?;
        tx.commit().await?;
        tracing::debug!(order_id = head.id, total, "order created");
        Ok(Order {
            id: head.id,
            customer_id: new.customer_id,
            status: OrderStatus::New,
            items: new.items,
            created_at: head.created_at,
        })
    }

    async fn get(&self, id: i64) -> Result<Option<Order>, RepoError> {
        Ok(self.load(&[id]).await?.pop())
    }

    async fn list(&self, status: Option<OrderStatus>, limit: i64, after_id: i64) -> Result<Vec<Order>, RepoError> {
        // Keyset pagination: "after this id" instead of OFFSET, stable and fast
        let ids: Vec<i64> = sqlx::query_scalar!(
            r#"SELECT id FROM orders
               WHERE ($1::order_status IS NULL OR status = $1) AND id > $2
               ORDER BY id LIMIT $3"#,
            status as Option<OrderStatus>,
            after_id,
            limit
        )
        .fetch_all(&self.pool)
        .await?;
        self.load(&ids).await
    }

    #[tracing::instrument(skip(self))]
    async fn change_status(&self, id: i64, to: OrderStatus) -> Result<Order, RepoError> {
        let mut tx = self.pool.begin().await?;
        let from = sqlx::query_scalar!(
            r#"SELECT status AS "status: OrderStatus" FROM orders WHERE id = $1 FOR UPDATE"#,
            id
        )
        .fetch_optional(&mut *tx)
        .await?
        .ok_or(RepoError::NotFound(id))?;
        if !from.can_become(to) {
            return Err(RepoError::InvalidTransition { id, from, to }); // rollback on drop
        }
        sqlx::query!("UPDATE orders SET status = $1 WHERE id = $2", to as OrderStatus, id)
            .execute(&mut *tx)
            .await?;
        tx.commit().await?;
        self.get(id).await?.ok_or(RepoError::NotFound(id))
    }

    async fn ping(&self) -> Result<(), RepoError> {
        sqlx::query_scalar!("SELECT 1").fetch_one(&self.pool).await?;
        Ok(())
    }
}

// ---------------- in memory (tests, demos) ----------------

#[derive(Clone, Default)]
pub struct InMemoryOrderRepository {
    orders: Arc<Mutex<BTreeMap<i64, Order>>>,
}

impl OrderRepository for InMemoryOrderRepository {
    async fn create(&self, new: NewOrder) -> Result<Order, RepoError> {
        let mut orders = self.orders.lock().unwrap();
        let id = orders.keys().last().copied().unwrap_or(0) + 1;
        let order = Order {
            id,
            customer_id: new.customer_id,
            status: OrderStatus::New,
            items: new.items,
            created_at: OffsetDateTime::UNIX_EPOCH,
        };
        orders.insert(id, order.clone());
        Ok(order)
    }

    async fn get(&self, id: i64) -> Result<Option<Order>, RepoError> {
        Ok(self.orders.lock().unwrap().get(&id).cloned())
    }

    async fn list(&self, status: Option<OrderStatus>, limit: i64, after_id: i64) -> Result<Vec<Order>, RepoError> {
        let orders = self.orders.lock().unwrap();
        Ok(orders
            .range(after_id + 1..)
            .map(|(_, o)| o)
            .filter(|o| status.is_none_or(|s| o.status == s))
            .take(limit as usize)
            .cloned()
            .collect())
    }

    async fn change_status(&self, id: i64, to: OrderStatus) -> Result<Order, RepoError> {
        let mut orders = self.orders.lock().unwrap();
        let order = orders.get_mut(&id).ok_or(RepoError::NotFound(id))?;
        if !order.status.can_become(to) {
            return Err(RepoError::InvalidTransition { id, from: order.status, to });
        }
        order.status = to;
        Ok(order.clone())
    }

    async fn ping(&self) -> Result<(), RepoError> {
        Ok(())
    }
}
```

### 20.7 Routes and the application

```rust
// file: orders-service/src/routes.rs
use crate::{
    AppState,
    domain::{CreateOrderRequest, OrderResponse, OrderStatus},
    error::AppError,
    repo::{OrderRepository, RepoError},
};
use axum::{
    Json,
    extract::{FromRequest, FromRequestParts, State},
    http::{StatusCode, header},
    response::IntoResponse,
};
use serde::Deserialize;

// Extractors whose rejections become our problem+json errors
#[derive(FromRequest)]
#[from_request(via(axum::Json), rejection(AppError))]
pub struct AppJson<T>(pub T);

#[derive(FromRequestParts)]
#[from_request(via(axum::extract::Path), rejection(AppError))]
pub struct AppPath<T>(pub T);

#[derive(FromRequestParts)]
#[from_request(via(axum::extract::Query), rejection(AppError))]
pub struct AppQuery<T>(pub T);

impl From<RepoError> for AppError {
    fn from(e: RepoError) -> Self {
        match e {
            RepoError::NotFound(id) => AppError::NotFound(id),
            e @ RepoError::InvalidTransition { .. } => AppError::Conflict(e.to_string()),
            RepoError::Database(e) => AppError::Internal(e.into()),
        }
    }
}

#[tracing::instrument(skip_all)]
pub async fn create_order<R: OrderRepository>(
    State(state): State<AppState<R>>,
    AppJson(req): AppJson<CreateOrderRequest>,
) -> Result<impl IntoResponse, AppError> {
    let new = req.validate().map_err(AppError::Validation)?;
    let order = state.repo.create(new).await?;
    let location = format!("/orders/{}", order.id);
    Ok((StatusCode::CREATED, [(header::LOCATION, location)], Json(OrderResponse::from(order))))
}

pub async fn get_order<R: OrderRepository>(
    State(state): State<AppState<R>>,
    AppPath(id): AppPath<i64>,
) -> Result<Json<OrderResponse>, AppError> {
    let order = state.repo.get(id).await?.ok_or(AppError::NotFound(id))?;
    Ok(Json(order.into()))
}

#[derive(Debug, Deserialize)]
pub struct ListParams {
    status: Option<OrderStatus>,
    #[serde(default)]
    after_id: i64,
    limit: Option<i64>,
}

pub async fn list_orders<R: OrderRepository>(
    State(state): State<AppState<R>>,
    AppQuery(p): AppQuery<ListParams>,
) -> Result<Json<Vec<OrderResponse>>, AppError> {
    let limit = p.limit.unwrap_or(20).clamp(1, 100);
    let orders = state.repo.list(p.status, limit, p.after_id).await?;
    Ok(Json(orders.into_iter().map(Into::into).collect()))
}

async fn transition<R: OrderRepository>(state: AppState<R>, id: i64, to: OrderStatus) -> Result<Json<OrderResponse>, AppError> {
    let order = state.repo.change_status(id, to).await?;
    tracing::info!(order_id = id, status = ?order.status, "status changed");
    Ok(Json(order.into()))
}

pub async fn pay<R: OrderRepository>(State(s): State<AppState<R>>, AppPath(id): AppPath<i64>) -> Result<Json<OrderResponse>, AppError> {
    transition(s, id, OrderStatus::Paid).await
}

pub async fn ship<R: OrderRepository>(State(s): State<AppState<R>>, AppPath(id): AppPath<i64>) -> Result<Json<OrderResponse>, AppError> {
    transition(s, id, OrderStatus::Shipped).await
}

pub async fn cancel<R: OrderRepository>(State(s): State<AppState<R>>, AppPath(id): AppPath<i64>) -> Result<Json<OrderResponse>, AppError> {
    transition(s, id, OrderStatus::Cancelled).await
}

pub async fn health<R: OrderRepository>(State(state): State<AppState<R>>) -> Result<&'static str, AppError> {
    state.repo.ping().await?;
    Ok("ok\n")
}
```

```rust
// file: orders-service/src/lib.rs
//! The orders service as a library: main.rs and the tests both build the app here.
pub mod config;
pub mod domain;
pub mod error;
pub mod repo;
pub mod routes;
pub mod telemetry;

use axum::{
    Router,
    body::Body,
    http::{HeaderName, Request, StatusCode},
    routing::{get, post},
};
use repo::OrderRepository;
use std::time::Duration;
use tower_http::{
    catch_panic::CatchPanicLayer,
    limit::RequestBodyLimitLayer,
    request_id::{MakeRequestUuid, PropagateRequestIdLayer, SetRequestIdLayer},
    timeout::TimeoutLayer,
    trace::TraceLayer,
};

#[derive(Clone)]
pub struct AppState<R> {
    pub repo: R,
}

const REQUEST_ID: HeaderName = HeaderName::from_static("x-request-id");

pub fn app<R: OrderRepository>(state: AppState<R>, request_timeout: Duration) -> Router {
    use routes::*;
    Router::new()
        .route("/orders", post(create_order::<R>).get(list_orders::<R>))
        .route("/orders/{id}", get(get_order::<R>))
        .route("/orders/{id}/pay", post(pay::<R>))
        .route("/orders/{id}/ship", post(ship::<R>))
        .route("/orders/{id}/cancel", post(cancel::<R>))
        .route("/health", get(health::<R>))
        .with_state(state)
        // Listed innermost first: each .layer wraps the ones above it
        .layer(CatchPanicLayer::new())
        .layer(RequestBodyLimitLayer::new(64 * 1024))
        .layer(TimeoutLayer::with_status_code(StatusCode::GATEWAY_TIMEOUT, request_timeout))
        .layer(PropagateRequestIdLayer::new(REQUEST_ID))
        .layer(TraceLayer::new_for_http().make_span_with(|req: &Request<Body>| {
            let id = req.headers().get(&REQUEST_ID).and_then(|v| v.to_str().ok()).unwrap_or("-");
            tracing::info_span!("request", method = %req.method(), uri = %req.uri(), request_id = %id)
        }))
        .layer(SetRequestIdLayer::new(REQUEST_ID, MakeRequestUuid))
}
```

```rust
// file: orders-service/src/main.rs
use anyhow::Context;
use orders_service::{AppState, app, config::Settings, repo::PgOrderRepository, telemetry};
use sqlx::postgres::PgPoolOptions;
use std::time::Duration;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let settings = Settings::load().context("loading configuration")?;
    telemetry::init(&settings.log_format);

    let pool = PgPoolOptions::new()
        .max_connections(settings.database.max_connections)
        .acquire_timeout(Duration::from_secs(3))
        .connect(&settings.database.url)
        .await
        .context("connecting to PostgreSQL")?;
    sqlx::migrate!().run(&pool).await.context("running migrations")?;

    let state = AppState { repo: PgOrderRepository::new(pool.clone()) };
    let app = app(state, Duration::from_secs(settings.server.request_timeout_secs));

    let addr = (settings.server.host.as_str(), settings.server.port);
    let listener = tokio::net::TcpListener::bind(addr).await.context("binding the listener")?;
    tracing::info!(addr = %listener.local_addr()?, "orders service listening");
    axum::serve(listener, app).with_graceful_shutdown(shutdown_signal()).await?;

    pool.close().await; // close connections cleanly
    tracing::info!("stopped");
    Ok(())
}

async fn shutdown_signal() {
    let mut term = tokio::signal::unix::signal(tokio::signal::unix::SignalKind::terminate()).expect("SIGTERM handler");
    tokio::select! {
        _ = term.recv() => {},
        _ = tokio::signal::ctrl_c() => {},
    }
    tracing::info!("shutdown signal received");
}
```

### 20.8 Building with a database, preparing offline data

The service uses its own database in the PostgreSQL container from section 13. The first build needs the database (for the query macros), and the migrations must exist in it first, so the console session applies them with `sqlx-cli`, builds, and then records the offline data with `cargo sqlx prepare` for the Docker build:

```console
$ cd orders-service
$ sh create-migrations.sh
$ docker exec g08-pg createdb -U postgres orders_svc
$ echo "DATABASE_URL=postgres://postgres:secret@$(docker port g08-pg 5432)/orders_svc" > .env
$ sqlx migrate run | sed 's/ (.*//'
Applied 20261201000001/migrate orders
$ cargo build -q
$ cargo sqlx prepare 2>&1 | tail -1
query data written to .sqlx in the current directory; please check this into version control
```

### 20.9 Running it

```console
$ cd orders-service
$ APP__SERVER__PORT=52890 APP__DATABASE__URL="$(sed 's/^DATABASE_URL=//' .env)" cargo run -q > service.log 2>&1 &
$ curl -s http://127.0.0.1:52890/health
ok
$ curl -s -i -H 'content-type: application/json' -d '{"customer_id":"ada","items":[{"sku":"BOOK-1","quantity":2,"unit_price_cents":1250},{"sku":"PEN-7","quantity":1,"unit_price_cents":300}]}' http://127.0.0.1:52890/orders | tr -d '\r' | sed -E 's/"created_at":"[^"]+"/"created_at":"<time>"/'
HTTP/1.1 201 Created
content-type: application/json
location: /orders/1
x-request-id: <any>
content-length: <any>
date: <any>

{"id":1,"customer_id":"ada","status":"new","items":[{"sku":"BOOK-1","quantity":2,"unit_price_cents":1250},{"sku":"PEN-7","quantity":1,"unit_price_cents":300}],"total_cents":2800,"created_at":"<time>"}
$ curl -s -X POST http://127.0.0.1:52890/orders/1/pay | sed -E 's/"created_at":"[^"]+"/"created_at":"<time>"/'; echo
{"id":1,"customer_id":"ada","status":"paid","items":[{"sku":"BOOK-1","quantity":2,"unit_price_cents":1250},{"sku":"PEN-7","quantity":1,"unit_price_cents":300}],"total_cents":2800,"created_at":"<time>"}
$ curl -s -w ' [%{http_code}]\n' -X POST http://127.0.0.1:52890/orders/1/pay
{"type":"about:blank","title":"Conflict","status":409,"detail":"order 1 is Paid and cannot become Paid"} [409]
$ curl -s -w ' [%{http_code}]\n' -H 'content-type: application/json' -d '{"customer_id":"","items":[{"sku":"book","quantity":0,"unit_price_cents":5}]}' http://127.0.0.1:52890/orders
{"type":"about:blank","title":"Unprocessable Entity","status":422,"detail":"the request is invalid","errors":[{"field":"customer_id","message":"must not be empty"},{"field":"items[0].sku","message":"must look like ABC-123"},{"field":"items[0].quantity","message":"must be between 1 and 999"}]} [422]
$ curl -s -w ' [%{http_code}]\n' -H 'content-type: application/json' -d '{"customer_id":"bob","itemz":[]}' http://127.0.0.1:52890/orders
{"type":"about:blank","title":"Unprocessable Entity","status":422,"detail":"Failed to deserialize the JSON body into the target type: itemz: unknown field `itemz`, expected `customer_id` or `items` at line 1 column 28"} [422]
$ curl -s -w ' [%{http_code}]\n' http://127.0.0.1:52890/orders/abc
{"type":"about:blank","title":"Bad Request","status":400,"detail":"Invalid URL: Cannot parse `abc` to a `i64`"} [400]
$ curl -s -w ' [%{http_code}]\n' http://127.0.0.1:52890/orders/42
{"type":"about:blank","title":"Not Found","status":404,"detail":"order 42 not found"} [404]
$ curl -s -H 'content-type: application/json' -d '{"customer_id":"bob","items":[{"sku":"MUG-3","quantity":1,"unit_price_cents":900}]}' -o /dev/null http://127.0.0.1:52890/orders
$ curl -s 'http://127.0.0.1:52890/orders?status=new' | sed -E 's/"created_at":"[^"]+"/"created_at":"<time>"/g'; echo
[{"id":2,"customer_id":"bob","status":"new","items":[{"sku":"MUG-3","quantity":1,"unit_price_cents":900}],"total_cents":900,"created_at":"<time>"}]
$ docker exec g08-pg psql -U postgres -d orders_svc -Atc "SELECT id, order_id, kind, payload FROM order_events ORDER BY id"
1|1|OrderPlaced|{"order_id": 1, "customer_id": "ada", "total_cents": 2800}
2|2|OrderPlaced|{"order_id": 2, "customer_id": "bob", "total_cents": 900}
$ sed -E 's/^[0-9T:.-]+Z +//; s/request_id=[0-9a-f-]+/request_id=<id>/; s/latency=[0-9]+ ms/latency=<n> ms/' service.log | grep -v 'slow statement'
INFO orders service listening addr=127.0.0.1:52890
DEBUG request{method=POST uri=/orders request_id=<id>}:create_order:create{customer_id=ada}: order created order_id=1 total=2800
INFO request{method=POST uri=/orders/1/pay request_id=<id>}: status changed order_id=1 status=Paid
DEBUG request{method=POST uri=/orders request_id=<id>}:create_order:create{customer_id=bob}: order created order_id=2 total=900
```

The log shows the request span (with its id) on every line, nested with the handler and repository spans, including the `debug` event inside `create`. There is no `error` line: every failure above was an expected one, answered with a `4xx`, and only `Internal` errors are logged as errors. (The `grep -v` removes a line that appears only sometimes: SQLx logs a `WARN` "slow statement" for any statement that takes more than one second, which a busy test machine occasionally triggers on the first `COMMIT`. In production, that warning is useful.)

### 20.10 Handler tests with the in-memory repository

```rust
// file: orders-service/tests/handlers.rs
use axum::{
    body::Body,
    http::{Request, StatusCode, header},
};
use http_body_util::BodyExt;
use orders_service::{AppState, app, repo::InMemoryOrderRepository};
use serde_json::{Value, json};
use std::time::Duration;
use tower::ServiceExt;

fn test_app() -> axum::Router {
    app(AppState { repo: InMemoryOrderRepository::default() }, Duration::from_secs(5))
}

async fn call(app: &axum::Router, method: &str, uri: &str, body: Option<Value>) -> (StatusCode, Value) {
    let mut req = Request::builder().method(method).uri(uri);
    let body = match body {
        Some(json) => {
            req = req.header(header::CONTENT_TYPE, "application/json");
            Body::from(json.to_string())
        }
        None => Body::empty(),
    };
    let res = app.clone().oneshot(req.body(body).unwrap()).await.unwrap();
    let status = res.status();
    let bytes = res.into_body().collect().await.unwrap().to_bytes();
    (status, serde_json::from_slice(&bytes).unwrap_or(Value::Null))
}

fn order_json() -> Value {
    json!({"customer_id": "ada", "items": [{"sku": "BOOK-1", "quantity": 2, "unit_price_cents": 1250}]})
}

#[tokio::test]
async fn create_pay_ship() {
    let app = test_app();
    let (status, order) = call(&app, "POST", "/orders", Some(order_json())).await;
    assert_eq!(status, StatusCode::CREATED);
    assert_eq!(order["total_cents"], 2500);
    assert_eq!(order["status"], "new");

    let (status, order) = call(&app, "POST", "/orders/1/pay", None).await;
    assert_eq!((status, order["status"].as_str()), (StatusCode::OK, Some("paid")));
    let (status, order) = call(&app, "POST", "/orders/1/ship", None).await;
    assert_eq!((status, order["status"].as_str()), (StatusCode::OK, Some("shipped")));

    // A shipped order cannot be cancelled
    let (status, problem) = call(&app, "POST", "/orders/1/cancel", None).await;
    assert_eq!(status, StatusCode::CONFLICT);
    assert_eq!(problem["detail"], "order 1 is Shipped and cannot become Cancelled");
}

#[tokio::test]
async fn validation_problem_lists_fields() {
    let app = test_app();
    let (status, problem) =
        call(&app, "POST", "/orders", Some(json!({"customer_id": "x", "items": []}))).await;
    assert_eq!(status, StatusCode::UNPROCESSABLE_ENTITY);
    assert_eq!(problem["errors"][0]["field"], "items");
}

#[tokio::test]
async fn not_found_and_bad_path() {
    let app = test_app();
    assert_eq!(call(&app, "GET", "/orders/9", None).await.0, StatusCode::NOT_FOUND);
    let (status, problem) = call(&app, "GET", "/orders/x", None).await;
    assert_eq!(status, StatusCode::BAD_REQUEST);
    assert_eq!(problem["title"], "Bad Request");
}

#[tokio::test]
async fn list_filters_by_status_and_paginates() {
    let app = test_app();
    for _ in 0..3 {
        call(&app, "POST", "/orders", Some(order_json())).await;
    }
    call(&app, "POST", "/orders/2/cancel", None).await;
    let (_, list) = call(&app, "GET", "/orders?status=new&limit=1&after_id=1", None).await;
    let ids: Vec<i64> = list.as_array().unwrap().iter().map(|o| o["id"].as_i64().unwrap()).collect();
    assert_eq!(ids, [3]);
}
```

### 20.11 Integration tests against a real PostgreSQL

The repository's SQL deserves tests against the real database, not a fake. [`testcontainers`](https://docs.rs/testcontainers) starts a throwaway PostgreSQL container for the test (on a random port) and removes it when the container handle is dropped. Docker must be available where the tests run (it is on GitHub-hosted Linux runners).

```rust
// file: orders-service/tests/postgres.rs
use orders_service::{
    domain::{NewOrder, OrderItem, OrderStatus},
    repo::{OrderRepository, PgOrderRepository, RepoError},
};
use sqlx::PgPool;
use std::time::Duration;
use testcontainers::{
    ContainerAsync, GenericImage, ImageExt,
    core::{IntoContainerPort, WaitFor},
    runners::AsyncRunner,
};

/// Starts PostgreSQL in Docker and returns the container (keep it alive!) and a migrated pool.
async fn database() -> (ContainerAsync<GenericImage>, PgPool) {
    let container = GenericImage::new("postgres", "19.0-alpine")
        .with_exposed_port(5432.tcp())
        .with_wait_for(WaitFor::message_on_stderr("database system is ready to accept connections"))
        .with_env_var("POSTGRES_PASSWORD", "test")
        .start()
        .await
        .expect("start postgres (is Docker running?)");
    let port = container.get_host_port_ipv4(5432.tcp()).await.unwrap();
    let url = format!("postgres://postgres:test@127.0.0.1:{port}/postgres");

    // The image restarts PostgreSQL once after initialization: retry briefly
    let mut attempts = 0;
    let pool = loop {
        match PgPool::connect(&url).await {
            Ok(pool) => break pool,
            Err(_) if attempts < 30 => {
                attempts += 1;
                tokio::time::sleep(Duration::from_millis(200)).await;
            }
            Err(e) => panic!("cannot connect: {e}"),
        }
    };
    sqlx::migrate!().run(&pool).await.unwrap();
    (container, pool)
}

fn new_order(customer: &str, quantities: &[i32]) -> NewOrder {
    NewOrder {
        customer_id: customer.into(),
        items: quantities
            .iter()
            .map(|&q| OrderItem { sku: "SKU-1".into(), quantity: q, unit_price_cents: 100 })
            .collect(),
    }
}

#[tokio::test]
async fn postgres_repository_end_to_end() {
    let (_container, pool) = database().await;
    let repo = PgOrderRepository::new(pool.clone());

    // create writes the order, its lines and the outbox event atomically
    let order = repo.create(new_order("ada", &[2, 3])).await.unwrap();
    assert_eq!((order.id, order.total_cents()), (1, 500));
    let events: i64 = sqlx::query_scalar("SELECT count(*) FROM order_events").fetch_one(&pool).await.unwrap();
    assert_eq!(events, 1);

    // a CHECK violation rolls back everything, including the event
    let err = repo.create(new_order("bob", &[1, 0])).await.unwrap_err();
    assert!(matches!(err, RepoError::Database(_)));
    let orders: i64 = sqlx::query_scalar("SELECT count(*) FROM orders").fetch_one(&pool).await.unwrap();
    assert_eq!(orders, 1);

    // reading back gives the same order
    let loaded = repo.get(order.id).await.unwrap().unwrap();
    assert_eq!(loaded.items, order.items);

    // the life cycle is enforced inside a transaction
    assert_eq!(repo.change_status(1, OrderStatus::Paid).await.unwrap().status, OrderStatus::Paid);
    let err = repo.change_status(1, OrderStatus::Paid).await.unwrap_err();
    assert!(matches!(err, RepoError::InvalidTransition { from: OrderStatus::Paid, .. }));
    assert!(matches!(repo.change_status(99, OrderStatus::Paid).await, Err(RepoError::NotFound(99))));

    // filtering and keyset pagination
    repo.create(new_order("carl", &[1])).await.unwrap();
    let new_ones = repo.list(Some(OrderStatus::New), 10, 0).await.unwrap();
    assert_eq!(new_ones.iter().map(|o| o.customer_id.as_str()).collect::<Vec<_>>(), ["carl"]);
    assert_eq!(repo.list(None, 1, 1).await.unwrap()[0].customer_id, "carl");
}
```

```console
$ cd orders-service
$ cargo test -q 2>&1 | grep -E '^(running|test result|error|failures)' | sed -E 's/finished in [0-9.]+s/finished in <t>/'
running 3 tests
test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <t>
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <t>
running 4 tests
test result: ok. 4 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <t>
running 1 test
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <t>
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <t>
```

Eight tests in three groups: the domain unit tests (no I/O), the handler tests (the full HTTP stack with the in-memory repository, in milliseconds) and one integration test that starts PostgreSQL (a few seconds, most of it container startup). That is the usual pyramid.

### 20.12 The container image

The Dockerfile follows [section 19](#19-containerizing-a-rust-service), with one addition: `SQLX_OFFLINE=true`, so the query macros use the `.sqlx/` metadata instead of a database during `docker build`.

```dockerfile
# file: orders-service/Dockerfile
FROM lukemathwalker/cargo-chef:0.1.78-rust-1.100.1-slim-trixie AS chef
WORKDIR /app

FROM chef AS planner
COPY . .
RUN cargo chef prepare --recipe-path recipe.json

FROM chef AS builder
COPY --from=planner /app/recipe.json recipe.json
RUN cargo chef cook --release --recipe-path recipe.json
COPY . .
ENV SQLX_OFFLINE=true
RUN cargo build --release --locked --bin orders-service

FROM debian:trixie-slim AS runtime
RUN useradd --system --uid 10001 --no-create-home app
COPY --from=builder /app/target/release/orders-service /usr/local/bin/orders-service
USER app
ENV APP__SERVER__HOST=0.0.0.0 \
    APP__SERVER__PORT=8080 \
    APP__LOG_FORMAT=json
EXPOSE 8080
ENTRYPOINT ["/usr/local/bin/orders-service"]
```

```text
# file: orders-service/.dockerignore
target
.env
service.log
```

The container joins a Docker network with the database, so it reaches PostgreSQL by its container name:

```console
$ cd orders-service
$ docker build -q -t orders-service:guide . > /dev/null && echo built
built
$ docker network create g08-net > /dev/null && docker network connect g08-net g08-pg
$ docker run -d --name g08-orders --network g08-net -p 127.0.0.1::8080 -e APP__DATABASE__URL=postgres://postgres:secret@g08-pg:5432/orders_svc orders-service:guide > /dev/null
$ curl -s "http://$(docker port g08-orders 8080)/health"
ok
$ curl -s "http://$(docker port g08-orders 8080)/orders/1" | sed -E 's/"created_at":"[^"]+"/"created_at":"<time>"/'; echo
{"id":1,"customer_id":"ada","status":"paid","items":[{"sku":"BOOK-1","quantity":2,"unit_price_cents":1250},{"sku":"PEN-7","quantity":1,"unit_price_cents":300}],"total_cents":2800,"created_at":"<time>"}
$ docker stop g08-orders > /dev/null
$ docker logs g08-orders | sed -E 's/"timestamp":"[^"]+",//' | cut -c1-120
{"level":"INFO","message":"orders service listening","addr":"0.0.0.0:8080","target":"orders_service"}
{"level":"INFO","message":"shutdown signal received","target":"orders_service"}
{"level":"INFO","message":"stopped","target":"orders_service"}
$ docker rm g08-orders > /dev/null && docker network disconnect g08-net g08-pg && docker network rm g08-net > /dev/null
$ docker rm -f g08-pg > /dev/null && echo "database container removed"
database container removed
```

The image found the data created earlier (order 1, now `paid`), logged JSON lines to stdout as a container should, and shut down cleanly on `docker stop`. From here, deploying it is a matter for your platform; the [Kubernetes series](../kubernetes/README.md) takes it from an image to a running, observable deployment.

## 21. Comparison with Spring Boot and ASP.NET Core

| Concern | Rust (this guide) | Spring Boot (Java) | ASP.NET Core (.NET) |
|---|---|---|---|
| Web framework | axum (+ tower, hyper) | Spring MVC / WebFlux | minimal APIs / controllers |
| Routing | `Router::new().route("/orders/{id}", get(h))` | `@GetMapping("/orders/{id}")` | `app.MapGet("/orders/{id}", h)` |
| Binding input | extractors: `Path`, `Query`, `Json`, custom `FromRequestParts` | `@PathVariable`, `@RequestParam`, `@RequestBody`, argument resolvers | parameter binding, `[FromRoute]`, `[FromBody]`, `BindAsync` |
| JSON | serde (derive, compile time) | Jackson (reflection) | System.Text.Json (reflection or source generators) |
| Validation | types (`try_from` newtypes), `validator`/`garde`, hand-written | Bean Validation (`@Valid`, `@NotNull`) | DataAnnotations, built-in validation, FluentValidation |
| Errors | `Result<T, AppError>` + `IntoResponse` | `@ControllerAdvice` + `ProblemDetail` | `IExceptionHandler`, `Results.Problem` |
| Dependency injection | explicit: `State<AppState>`, `FromRef`, generics/traits | container: `@Component`, constructor injection | container: `builder.Services.Add...` |
| Middleware | tower `Layer`s, `middleware::from_fn` | servlet filters, `HandlerInterceptor` | `app.Use(...)`, middleware classes |
| Configuration | `config`/`figment` + serde struct | `application.yml`, `@ConfigurationProperties` | `appsettings.json`, options pattern |
| Logging / tracing | `tracing` + `tracing-subscriber`, spans | SLF4J/Logback + MDC, Micrometer Tracing | `ILogger` + scopes, `Activity` |
| Data access | SQLx (compile-time checked SQL), Diesel, SeaORM | JDBC/JdbcClient, JPA/Hibernate, Spring Data | ADO.NET, Dapper, EF Core |
| Migrations | `sqlx migrate`, `sqlx::migrate!()` | Flyway, Liquibase | EF Core migrations, DbUp |
| HTTP client | reqwest (+ reqwest-middleware) | `RestClient`, `WebClient` | `HttpClient` + `IHttpClientFactory`, resilience handlers |
| Auth | `jsonwebtoken`, `argon2`, custom extractor | Spring Security | ASP.NET Core authentication/authorization |
| gRPC | tonic + prost (build.rs) | grpc-java, Spring gRPC | Grpc.AspNetCore |
| Testing | `tower::ServiceExt::oneshot`, `#[tokio::test]`, testcontainers | MockMvc, `@SpringBootTest`, Testcontainers | `WebApplicationFactory`, Testcontainers |
| Startup time / memory | milliseconds / a few MB | seconds / hundreds of MB (less with native images) | sub-second / tens of MB (less with Native AOT) |
| Container image | ~1 MB binary on a slim base | JRE + JAR, or a native image | runtime + DLLs, or a Native AOT binary |

What changes in practice:

- **No container, no annotations.** Dependencies are passed explicitly; what Spring does with classpath scanning and proxies, Rust does with types and generics. There is more wiring code in `main`, and nothing happens implicitly.
- **More checks move to compile time**: handler signatures, JSON shapes, SQL (with SQLx macros), and thread safety (`Send`). Fewer errors show up at startup or in production; more show up as compiler messages you must learn to read ([guide 10](10-idioms-design-troubleshooting.md)).
- **Async is explicit**: `async fn` and `.await` everywhere I/O happens, like `CompletableFuture`/WebFlux or `Task`/`await`, but with cancellation by dropping futures.
- **Errors are values**: no exception filter catches everything; each handler's return type says how it can fail, and the conversion to HTTP is one `IntoResponse` impl.
- **The ecosystem is assembled, not given**: you choose crates for configuration, validation and auth. This guide's choices are the mainstream ones as of December 2026.

## 22. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| A new `reqwest::Client` per request | slow requests, many sockets in `TIME_WAIT`, TLS handshakes every time | create one `Client` at startup, clone it |
| No timeouts on HTTP clients | requests hang forever when a dependency stalls | set `connect_timeout` and `timeout` on every `Client` |
| Treating `send()` success as HTTP success | 404/500 bodies parsed as data, confusing decode errors | `error_for_status()` or check `status()` |
| Body extractor not last, or two body extractors | long `Handler<_, _>` is not implemented error | put `Json`/`String`/`Bytes`/`Request` last; use `#[debug_handler]` |
| `std::sync::MutexGuard` held across `.await` | handler does not compile: future is not `Send` | drop the guard before awaiting, or use `tokio::sync::Mutex` |
| Old route syntax `/:id` or `/*rest` | panic at startup in axum 0.8 | use `/{id}` and `/{*rest}` |
| `Query<T>` with a `Vec` field | `400 Failed to deserialize query string` | `axum_extra::extract::Query` or a comma-separated string |
| Forgetting `into_make_service_with_connect_info` | `ConnectInfo` or per-IP rate limiting fails with 500 | serve the router with `into_make_service_with_connect_info::<SocketAddr>()` |
| Layer order misunderstood | auth runs after logging that should see the user, CORS headers missing on errors | `Router::layer`: last added runs first; prefer `ServiceBuilder` (top = outermost) |
| `Router::layer` vs `route_layer` | unknown paths return `401` instead of `404` | use `route_layer` for auth |
| `span.enter()` across `.await` | log lines attributed to the wrong request | `#[instrument]` or `.instrument(span)` |
| `TraceLayer` spans filtered out | request ids missing from logs at `RUST_LOG=info` | create the span at `INFO` with `make_span_with`, or enable `tower_http=debug` |
| `query!` macros without a database in CI/Docker | `set DATABASE_URL to use query macros online` | commit `.sqlx/` from `cargo sqlx prepare`; set `SQLX_OFFLINE=true` |
| Nullable column into a non-`Option` field | ``String: From<Option<String>>`` not satisfied | use `Option<T>`, or override with `AS "col!"` when you know it is not null |
| `count(*)` inferred as `Option<i64>` | needs unwrap everywhere | `SELECT count(*) AS "n!"` |
| Pool too large across replicas | `too many clients already` from PostgreSQL | small pools, PgBouncer, sum connections over all replicas |
| Long work inside a transaction | pool exhaustion, lock waits, `PoolTimedOut` | keep transactions short; no HTTP calls inside |
| Argon2 hashing on the async runtime | latency spikes for all requests during logins | `tokio::task::spawn_blocking` |
| Secrets in JWT claims | data readable by anyone holding the token | JWTs are signed, not encrypted; keep claims minimal |
| Binding `127.0.0.1` in a container | connection refused from the host | bind `0.0.0.0` inside containers |
| Shell-form `ENTRYPOINT` | `docker stop` waits 10 s, exit code 137 | exec form `["/usr/local/bin/app"]` and handle SIGTERM |
| `protoc` not installed | `tonic-prost-build` fails: "Could not find `protoc`" | install it, or use `protoc-bin-vendored` in `build.rs` |
| Unbounded queues for background work | memory grows until the process is killed | bounded channels; `try_send` → `503` |

## 23. Cheat sheet

```rust
// --- serde ---
#[derive(Serialize, Deserialize)]
#[serde(rename_all = "camelCase", deny_unknown_fields)]
struct Dto {
    #[serde(default)] tags: Vec<String>,
    #[serde(skip_serializing_if = "Option::is_none")] note: Option<String>,
    #[serde(rename = "type")] kind: Kind,
    #[serde(with = "humantime_serde")] timeout: Duration,
    #[serde(flatten)] extra: serde_json::Map<String, Value>,
}
#[derive(Serialize, Deserialize)] #[serde(tag = "type", rename_all = "snake_case")] enum Event { .. }
#[derive(Deserialize)] #[serde(try_from = "String")] struct Sku(String);
serde_json::from_str::<T>(s)?; serde_json::to_string(&v)?; json!({"a": 1});

// --- reqwest ---
let client = reqwest::Client::builder().connect_timeout(d).timeout(d).build()?;
let v: T = client.get(url).query(&q).bearer_auth(t).send().await?.error_for_status()?.json().await?;
client.post(url).json(&body).send().await?;

// --- axum ---
let app = Router::new()
    .route("/orders", get(list).post(create))
    .route("/orders/{id}", get(get_one))
    .nest("/api", api).fallback(not_found)
    .route_layer(middleware::from_fn_with_state(state.clone(), auth))
    .layer(ServiceBuilder::new().layer(TraceLayer::new_for_http()).layer(CorsLayer::permissive()))
    .with_state(state);
axum::serve(listener, app).with_graceful_shutdown(signal).await?;
async fn h(State(s): State<AppState>, Path(id): Path<u64>, Query(q): Query<P>, Json(b): Json<B>)
    -> Result<(StatusCode, Json<R>), AppError> { .. }
impl IntoResponse for AppError { fn into_response(self) -> Response { (status, body).into_response() } }
impl<S: Send + Sync> FromRequestParts<S> for User { type Rejection = AppError; async fn from_request_parts(..) }
app.oneshot(Request::get("/x").body(Body::empty())?).await?;   // tests (tower::ServiceExt)

// --- tracing ---
tracing_subscriber::fmt().with_env_filter(EnvFilter::from_default_env()).json().init();
info!(order_id, %user, ?order, "message");   #[instrument(skip(state), err)]
fut.instrument(info_span!("job", id)).await;

// --- sqlx ---
let pool = PgPoolOptions::new().max_connections(10).connect(&url).await?;
sqlx::migrate!().run(&pool).await?;
let rows: Vec<T> = sqlx::query_as("SELECT .. WHERE id = $1").bind(id).fetch_all(&pool).await?;
let r = sqlx::query!("SELECT id, note FROM orders WHERE id = $1", id).fetch_optional(&pool).await?;
sqlx::query_as!(Order, r#"SELECT status AS "status: OrderStatus", count(*) AS "n!" .."#);
let mut tx = pool.begin().await?; /* .execute(&mut *tx) */ tx.commit().await?;
```

```sh
sqlx migrate add -r name      # new reversible migration
sqlx migrate run              # apply; `sqlx migrate revert` undoes the last one
cargo sqlx prepare            # write .sqlx/ for offline builds; --check in CI
SQLX_OFFLINE=true cargo build # build without a database
RUST_LOG=info,my_crate=debug,tower_http=debug cargo run
docker build -t svc . && docker run -p 8080:8080 svc
```

## 24. Official references

- Serde: <https://serde.rs> (attributes: <https://serde.rs/attributes.html>, enum representations: <https://serde.rs/enum-representations.html>); serde_json: <https://docs.rs/serde_json>; serde_with: <https://docs.rs/serde_with>
- reqwest: <https://docs.rs/reqwest>; reqwest-middleware and reqwest-retry: <https://github.com/TrueLayer/reqwest-middleware>
- Axum: <https://docs.rs/axum> (the module docs on extractors, middleware, error handling are the best documentation), examples: <https://github.com/tokio-rs/axum/tree/main/examples>
- Tower: <https://docs.rs/tower>; tower-http: <https://docs.rs/tower-http>; Tokio tutorial: <https://tokio.rs/tokio/tutorial>
- tracing: <https://docs.rs/tracing>, tracing-subscriber: <https://docs.rs/tracing-subscriber>; OpenTelemetry Rust: <https://github.com/open-telemetry/opentelemetry-rust>
- config: <https://docs.rs/config>; figment: <https://docs.rs/figment>
- SQLx: <https://docs.rs/sqlx>, README and FAQ: <https://github.com/launchbadge/sqlx>; sqlx-cli: <https://github.com/launchbadge/sqlx/tree/main/sqlx-cli>
- Diesel: <https://diesel.rs>; SeaORM: <https://www.sea-ql.org/SeaORM/>
- jsonwebtoken: <https://docs.rs/jsonwebtoken>; argon2: <https://docs.rs/argon2>; OWASP Password Storage Cheat Sheet: <https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html>
- Tonic: <https://docs.rs/tonic>, examples: <https://github.com/hyperium/tonic/tree/master/examples>; prost: <https://docs.rs/prost>; protoc-bin-vendored: <https://docs.rs/protoc-bin-vendored>
- tokio-tungstenite: <https://docs.rs/tokio-tungstenite>; SSE spec: <https://html.spec.whatwg.org/multipage/server-sent-events.html>
- governor / tower_governor: <https://docs.rs/governor>, <https://docs.rs/tower_governor>; apalis: <https://docs.rs/apalis>
- testcontainers for Rust: <https://docs.rs/testcontainers>
- cargo-chef: <https://github.com/LukeMathWalker/cargo-chef>; Docker multi-stage builds: <https://docs.docker.com/build/building/multi-stage/>
- RFC 9457 Problem Details: <https://www.rfc-editor.org/rfc/rfc9457>; RFC 7519 JWT: <https://www.rfc-editor.org/rfc/rfc7519>
- Book: *Zero To Production In Rust* (Luca Palmieri) builds a complete axum/actix + SQLx service step by step.
