# Idioms, design and troubleshooting

This guide is about writing Rust that other Rust programmers find natural, and about getting unstuck. It covers the idioms you meet in every good codebase (newtypes, builders, typestate, RAII guards, conversions, iterator-based APIs, combinators, extension and sealed traits, interior mutability), which classic design patterns translate to Rust and which do not, the Rust API Guidelines, how to structure larger programs (modules, crates, workspaces, hexagonal architecture, dependency injection with traits and generics), a catalogue of the most common compiler errors with their real messages and fixes, the editions and what changed release by release up to 1.100, a map of the ecosystem, learning resources, and a cheat sheet for the whole series.

It assumes the language basics of [guide 01](01-language-basics-and-ownership.md) and the traits, generics and lifetimes of [guide 02](02-traits-generics-lifetimes.md); the standard library tools it builds on are in [guide 03](03-std-collections-errors-io.md). Coming from Java, C# or C++, read sections [12](#12-design-patterns-what-translates-and-what-does-not) and [14](#14-structuring-larger-programs) early: they are where habits from those languages most need adjusting.

> **Every example was run.** Each source file starts with a `// file:` or `# file:` comment, and the `console` blocks show the real commands and their real output, produced with Rust 1.100.1 (the current patch release of the 1.100 baseline), edition 2024, on Linux x86-64. Code that is intentionally broken is marked `// ❌` and is followed by the compiler's real message. Compiler errors are shown with plain `rustc --edition 2024 file.rs` so the messages are not mixed with Cargo output; `<any>` marks parts of a message that depend on the machine (paths into the standard library sources). Rust's messages improve from release to release, so yours may differ slightly in wording, never in substance.

## Table of Contents

1. [Idiomatic Rust in one page](#1-idiomatic-rust-in-one-page)
2. [The newtype pattern](#2-the-newtype-pattern)
3. [Constructors, `Default` and the builder pattern](#3-constructors-default-and-the-builder-pattern)
4. [The typestate pattern](#4-the-typestate-pattern)
5. [RAII and guards](#5-raii-and-guards)
6. [Conversions: `From`, `Into`, `TryFrom`, `AsRef`, `FromStr`](#6-conversions-from-into-tryfrom-asref-fromstr)
7. [Iterator-based APIs](#7-iterator-based-apis)
8. [`Option` and `Result` combinators](#8-option-and-result-combinators)
9. [Extension traits](#9-extension-traits)
10. [Sealed traits](#10-sealed-traits)
11. [Interior mutability: choosing the right cell](#11-interior-mutability-choosing-the-right-cell)
12. [Design patterns: what translates and what does not](#12-design-patterns-what-translates-and-what-does-not)
13. [API design guidelines](#13-api-design-guidelines)
14. [Structuring larger programs](#14-structuring-larger-programs)
15. [The most common compiler errors and how to fix them](#15-the-most-common-compiler-errors-and-how-to-fix-them)
16. [Editions](#16-editions)
17. [What changed release by release](#17-what-changed-release-by-release)
18. [The ecosystem map](#18-the-ecosystem-map)
19. [A tour of more libraries](#19-a-tour-of-more-libraries)
20. [Learning resources](#20-learning-resources)
21. [Common pitfalls](#21-common-pitfalls)
22. [Cheat sheet for the whole series](#22-cheat-sheet-for-the-whole-series)
23. [Official references](#23-official-references)

---

## 1. Idiomatic Rust in one page

"Idiomatic" Rust is not a matter of taste. Most idioms exist because they let the compiler check more, or because they make ownership obvious. The short version:

- **Make invalid states unrepresentable.** Use enums instead of flag combinations, newtypes instead of raw `String`/`u64`, and `Option` instead of sentinel values. A value that exists is valid ([sections 2](#2-the-newtype-pattern) and [4](#4-the-typestate-pattern)).
- **Validate at the boundary, then trust the types** ("parse, don't validate").
- **Borrow in parameters, own in return values**: accept `&str`, `&[T]`, `impl AsRef<Path>`, `impl IntoIterator<Item = T>`; return `String`, `Vec<T>`, `impl Iterator<Item = T>`.
- **Errors are values.** Return `Result`, propagate with `?`, use `thiserror` in libraries and `anyhow` in applications ([guide 03](03-std-collections-errors-io.md)). `panic!` is for bugs, not for expected failures.
- **Prefer iterators to index loops**, and expressions to statements (`let x = match ...`, `if` as an expression).
- **Use the standard traits** (`Debug`, `Clone`, `Default`, `PartialEq`, `From`, `Display`, `Iterator`) so your types work with everything else ([section 13](#13-api-design-guidelines)).
- **Composition over inheritance**: structs contain structs; behavior is shared through traits and generics, not base classes.
- **Explicit over magic**: dependencies are passed in, not looked up in a container; conversions are called (`into()`), not implicit (except deref coercion).
- **Let the tools teach you**: `cargo clippy` knows hundreds of idioms; `cargo fmt` ends style debates ([guide 04](04-cargo-tooling-testing.md)).

All runnable examples of sections 2 to 13 are binaries of one project without dependencies:

```toml
# file: idioms/Cargo.toml
[package]
name = "idioms"
version = "0.1.0"
edition = "2024"

[dependencies]
```

## 2. The newtype pattern

A **newtype** is a tuple struct with one field: `struct Meters(f64);`. It has the same memory layout and run-time cost as the wrapped type (zero), but it is a **different type** to the compiler. Use it to:

1. **prevent mix-ups** between values with the same representation (an order id and a customer id are both `u64`),
2. **carry a guarantee** ("this string is a valid e-mail address") by making the constructor the only way in,
3. **implement a foreign trait on a foreign type** (the orphan rule forbids `impl Display for Vec<u8>`, but allows it for your wrapper, see [E0117](#e0117-only-traits-defined-in-the-current-crate-can-be-implemented-for-types-defined-outside-of-the-crate)),
4. **hide** the representation behind a small API, so you can change it later.

```rust
// file: idioms/src/bin/newtype.rs
use std::fmt;

// 1. Distinct id types: same layout as u64, but not interchangeable
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord)]
struct OrderId(u64);
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
struct CustomerId(u64);

fn cancel(order: OrderId, by: CustomerId) -> String {
    format!("order {} cancelled by customer {}", order.0, by.0)
}

// 2. A validated value: the field is private to this module, so the only
//    way to get an Email is Email::parse
mod email {
    #[derive(Debug, Clone, PartialEq, Eq, Hash)]
    pub struct Email(String);

    impl Email {
        pub fn parse(raw: &str) -> Result<Email, String> {
            let raw = raw.trim();
            match raw.split_once('@') {
                Some((user, domain)) if !user.is_empty() && domain.contains('.') => Ok(Email(raw.to_lowercase())),
                _ => Err(format!("`{raw}` is not a valid e-mail address")),
            }
        }
        pub fn as_str(&self) -> &str {
            &self.0
        }
        pub fn domain(&self) -> &str {
            self.0.split_once('@').map(|(_, d)| d).unwrap_or_default()
        }
    }
}
use email::Email;

// 3. Units of measure: arithmetic only where it makes sense
#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
struct Meters(f64);
#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
struct Seconds(f64);
#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
struct MetersPerSecond(f64);

impl std::ops::Add for Meters {
    type Output = Meters;
    fn add(self, rhs: Meters) -> Meters {
        Meters(self.0 + rhs.0)
    }
}
impl std::ops::Div<Seconds> for Meters {
    type Output = MetersPerSecond;
    fn div(self, rhs: Seconds) -> MetersPerSecond {
        MetersPerSecond(self.0 / rhs.0)
    }
}

// 4. A foreign trait (Display) for a foreign type (Vec<u8>), through a wrapper
struct Hex<'a>(&'a [u8]);
impl fmt::Display for Hex<'_> {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        for b in self.0 {
            write!(f, "{b:02x}")?;
        }
        Ok(())
    }
}

fn main() {
    println!("{}", cancel(OrderId(7), CustomerId(42)));
    // cancel(CustomerId(42), OrderId(7));   // ❌ E0308: arguments swapped -> compile error

    match Email::parse("  Ada@Example.COM ") {
        Ok(e) => println!("{} (domain {})", e.as_str(), e.domain()),
        Err(e) => println!("{e}"),
    }
    println!("{:?}", Email::parse("not-an-email"));

    let total = Meters(100.0) + Meters(300.0);
    println!("{:?}", total / Seconds(50.0));
    // Meters(1.0) + Seconds(2.0);           // ❌ E0308: no Add<Seconds> for Meters

    println!("{}", Hex(&[0xde, 0xad, 0xbe, 0xef]));
    println!("size of OrderId = {} bytes", std::mem::size_of::<OrderId>());
}
```

```console
$ cd idioms
$ cargo run -q --bin newtype
order 7 cancelled by customer 42
ada@example.com (domain example.com)
Err("`not-an-email` is not a valid e-mail address")
MetersPerSecond(8.0)
deadbeef
size of OrderId = 8 bytes
```

Newtype ergonomics:

- `#[derive(...)]` the traits that make sense for the domain: an id gets `Eq + Hash + Ord`, an amount might get `PartialOrd` and arithmetic.
- Add `From`/`TryFrom` impls or a `parse` constructor, and accessor methods (`as_str`, `into_inner`). With Serde, `#[serde(transparent)]` or `#[serde(try_from = "String")]` keeps the wire format the plain value ([guide 08](08-web-and-services.md)).
- **Do not implement `Deref` to the inner type** just to avoid writing methods. It makes the newtype leak every method of the inner type (including ones that break your invariant, like `String::push_str` on an `Email` if you also implemented `DerefMut`) and surprises readers; the API Guidelines reserve `Deref` for smart pointers (C-DEREF). Implement `AsRef<str>` or a few forwarding methods instead.
- `#[repr(transparent)]` guarantees the same ABI as the field, which matters for FFI ([guide 06](06-unsafe-ffi-macros.md)).

## 3. Constructors, `Default` and the builder pattern

Rust has no constructors in the language: by convention a type has an associated function `new` (and variants such as `with_capacity`, `from_parts`). For types with many optional settings there are three idiomatic tools, from simplest to most flexible.

**`Default` plus struct update syntax**, when all fields are public and every field has a sensible default:

```rust
// file: idioms/src/bin/defaults.rs
#[derive(Debug, Clone, PartialEq)]
struct RetryPolicy {
    max_attempts: u32,
    initial_delay_ms: u64,
    multiplier: f64,
    jitter: bool,
}

impl Default for RetryPolicy {
    fn default() -> Self {
        RetryPolicy { max_attempts: 3, initial_delay_ms: 100, multiplier: 2.0, jitter: true }
    }
}

// derive(Default) works when every field's own default is right
#[allow(dead_code)] // some fields are only printed
#[derive(Debug, Default)]
struct Stats {
    requests: u64,
    errors: u64,
    last_error: Option<String>,
}

fn main() {
    // Override some fields, take the rest from Default
    let policy = RetryPolicy { max_attempts: 5, ..Default::default() };
    println!("{policy:?}");
    println!("{:?}", Stats::default());

    // Default also powers many std APIs
    let mut counts: std::collections::HashMap<&str, Stats> = Default::default();
    counts.entry("api").or_default().requests += 1;
    let taken = std::mem::take(&mut counts.get_mut("api").unwrap().requests); // leaves 0
    println!("took {taken}, left {:?}", counts["api"].requests);
}
```

```console
$ cd idioms
$ cargo run -q --bin defaults
RetryPolicy { max_attempts: 5, initial_delay_ms: 100, multiplier: 2.0, jitter: true }
Stats { requests: 0, errors: 0, last_error: None }
took 1, left 0
```

**A builder**, when construction needs validation, required parameters, or when you want to keep the fields private (so you can add fields later without a breaking change). The consuming style (`fn x(mut self, ...) -> Self`) allows one-expression chains:

```rust
// file: idioms/src/bin/builder.rs
use std::time::Duration;

#[allow(dead_code)] // the demo only prints the client
#[derive(Debug)]
pub struct HttpClient {
    base_url: String,
    timeout: Duration,
    retries: u32,
    headers: Vec<(String, String)>,
}

#[derive(Debug)]
pub struct HttpClientBuilder {
    base_url: String,   // required: taken by builder()
    timeout: Duration,  // optional: has a default
    retries: u32,
    headers: Vec<(String, String)>,
}

impl HttpClient {
    pub fn builder(base_url: impl Into<String>) -> HttpClientBuilder {
        HttpClientBuilder { base_url: base_url.into(), timeout: Duration::from_secs(30), retries: 0, headers: vec![] }
    }
}

#[derive(Debug, PartialEq)]
pub enum BuildError {
    InvalidUrl(String),
    TooManyRetries(u32),
}

impl HttpClientBuilder {
    #[must_use = "a builder does nothing until .build() is called"]
    pub fn timeout(mut self, t: Duration) -> Self {
        self.timeout = t;
        self
    }
    #[must_use]
    pub fn retries(mut self, n: u32) -> Self {
        self.retries = n;
        self
    }
    #[must_use]
    pub fn header(mut self, k: &str, v: &str) -> Self {
        self.headers.push((k.into(), v.into()));
        self
    }
    /// Validation happens once, here.
    pub fn build(self) -> Result<HttpClient, BuildError> {
        if !self.base_url.starts_with("https://") {
            return Err(BuildError::InvalidUrl(self.base_url));
        }
        if self.retries > 10 {
            return Err(BuildError::TooManyRetries(self.retries));
        }
        Ok(HttpClient { base_url: self.base_url, timeout: self.timeout, retries: self.retries, headers: self.headers })
    }
}

fn main() {
    let client = HttpClient::builder("https://api.example.com")
        .timeout(Duration::from_secs(5))
        .retries(3)
        .header("accept", "application/json")
        .build();
    println!("{client:#?}");

    // Conditional configuration: rebind the builder
    let mut b = HttpClient::builder("https://x.example");
    if std::env::var("SLOW_NETWORK").is_ok() {
        b = b.timeout(Duration::from_secs(120));
    }
    println!("{:?}", b.build().map(|c| c.timeout));

    println!("{:?}", HttpClient::builder("http://insecure").build().unwrap_err());
    println!("{:?}", HttpClient::builder("https://a.b").retries(99).build().unwrap_err());
}
```

```console
$ cd idioms
$ cargo run -q --bin builder
Ok(
    HttpClient {
        base_url: "https://api.example.com",
        timeout: 5s,
        retries: 3,
        headers: [
            (
                "accept",
                "application/json",
            ),
        ],
    },
)
Ok(30s)
InvalidUrl("http://insecure")
TooManyRetries(99)
```

The standard library uses builders too: `std::thread::Builder`, `std::process::Command` (a non-consuming builder: methods take `&mut self`, so you can configure it in several statements and call `spawn()` more than once), `std::fs::OpenOptions`. The `bon` and `typed-builder` crates generate builders with a derive; `bon` can even check at compile time that required fields were set. **Typestate** ([next section](#4-the-typestate-pattern)) is the general technique behind that check.

## 4. The typestate pattern

**Typestate** encodes the *state* of an object in its *type*, so that calling an operation in the wrong state is a compile error rather than a run-time check. Each state is a type; a transition is a method that consumes `self` and returns the object in the new state. Since the old value is moved, it can no longer be used.

```rust
// file: idioms/src/bin/typestate.rs
use std::marker::PhantomData;

// States are zero-sized marker types
pub struct New;
pub struct Paid;
pub struct Shipped;

pub struct Order<State> {
    id: u64,
    total_cents: i64,
    tracking: Option<String>,
    _state: PhantomData<State>, // zero-sized: "uses" the type parameter
}

// Methods available in every state
impl<S> Order<S> {
    pub fn id(&self) -> u64 {
        self.id
    }
    fn into_state<T>(self) -> Order<T> {
        Order { id: self.id, total_cents: self.total_cents, tracking: self.tracking, _state: PhantomData }
    }
}

impl Order<New> {
    pub fn new(id: u64, total_cents: i64) -> Self {
        Order { id, total_cents, tracking: None, _state: PhantomData }
    }
    pub fn pay(self, amount: i64) -> Result<Order<Paid>, (Self, String)> {
        if amount != self.total_cents {
            let msg = format!("expected {} cents, got {amount}", self.total_cents);
            return Err((self, msg)); // give the order back so the caller can retry
        }
        Ok(self.into_state())
    }
}

impl Order<Paid> {
    pub fn ship(mut self, tracking: &str) -> Order<Shipped> {
        self.tracking = Some(tracking.to_string());
        self.into_state()
    }
}

impl Order<Shipped> {
    pub fn tracking(&self) -> &str {
        self.tracking.as_deref().expect("a shipped order always has a tracking number")
    }
}

fn main() {
    let order = Order::new(7, 2500);
    let order = match order.pay(2000) {
        Ok(_) => unreachable!(),
        Err((order, why)) => {
            println!("payment refused: {why}");
            order
        }
    };
    let paid = order.pay(2500).unwrap_or_else(|_| panic!("should be paid"));
    // paid.pay(2500);           // ❌ E0599: no method named `pay` found for struct `Order<Paid>`
    let shipped = paid.ship("TRACK-123");
    println!("order {} shipped with {}", shipped.id(), shipped.tracking());
    println!("size of Order<Shipped>: {} bytes (the state costs nothing)", std::mem::size_of::<Order<Shipped>>());
}
```

```console
$ cd idioms
$ cargo run -q --bin typestate
payment refused: expected 2500 cents, got 2000
order 7 shipped with TRACK-123
size of Order<Shipped>: 40 bytes (the state costs nothing)
```

And the misuse, compiled for real:

```rust
// file: errors/typestate_misuse.rs
// ❌ does not compile: shipping an order that was never paid
use std::marker::PhantomData;
struct New;
struct Paid;
struct Order<S> { _s: PhantomData<S> }
impl Order<New> { fn new() -> Self { Order { _s: PhantomData } } }
impl Order<Paid> { fn ship(self) {} }

fn main() {
    Order::new().ship();
}
```

```console
$ rustc --edition 2024 errors/typestate_misuse.rs
error[E0599]: no method named `ship` found for struct `Order<New>` in the current scope
  --> errors/typestate_misuse.rs:11:18
   |
 6 | struct Order<S> { _s: PhantomData<S> }
   | --------------- method `ship` not found for this struct
...
11 |     Order::new().ship();
   |                  ^^^^ method not found in `Order<New>`
   |
   = note: the method was found for `Order<Paid>`

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0599`.
```

When to use typestate: protocols and life cycles with a few states where misuse is costly (a connection that must be authenticated before queries, a builder whose required fields must be set, a file that must be opened before reading). When **not** to: when the state is only known at run time (an order loaded from the database can be in any state; an `enum OrderStatus` with a `match` is the right tool there, as the orders service in [guide 08](08-web-and-services.md) does), or when the number of states explodes. `PhantomData<State>` is how a struct "uses" a type parameter without storing a value of it; [guide 02](02-traits-generics-lifetimes.md) covers its variance details.

## 5. RAII and guards

**RAII** (Resource Acquisition Is Initialization) means: a value owns a resource, and its destructor (`Drop`) releases it. Rust calls `drop` at the end of the owner's scope, on early `return`, on `?`, and during panic unwinding, so cleanup cannot be forgotten. Files, sockets, locks (`MutexGuard`), transactions (`sqlx::Transaction` rolls back on drop) and spans (`tracing`'s entered guard) all work this way. You write your own guards for "undo on failure" and "measure this scope".

```rust
// file: idioms/src/bin/guards.rs
use std::cell::RefCell;
use std::mem::DropGuard;
use std::time::Instant;

/// Logs how long a scope took, however it is left.
struct ScopeTimer {
    label: &'static str,
    start: Instant,
}
impl ScopeTimer {
    fn new(label: &'static str) -> Self {
        println!("enter {label}");
        ScopeTimer { label, start: Instant::now() }
    }
}
impl Drop for ScopeTimer {
    fn drop(&mut self) {
        let fast = self.start.elapsed().as_millis() < 100;
        println!("leave {} ({})", self.label, if fast { "fast" } else { "slow" });
    }
}

fn work(fail: bool) -> Result<(), String> {
    let _t = ScopeTimer::new(if fail { "work(fail)" } else { "work(ok)" });
    if fail {
        return Err("boom".into()); // _t is dropped here too
    }
    Ok(())
}

/// Transaction-like guard: undo unless commit() is called.
struct Undo<'a> {
    log: &'a RefCell<Vec<String>>,
    len_before: usize,
    committed: bool,
}
impl<'a> Undo<'a> {
    fn begin(log: &'a RefCell<Vec<String>>) -> Self {
        let len_before = log.borrow().len();
        Undo { log, len_before, committed: false }
    }
    fn commit(mut self) {
        self.committed = true;
    }
}
impl Drop for Undo<'_> {
    fn drop(&mut self) {
        if !self.committed {
            self.log.borrow_mut().truncate(self.len_before);
            println!("rolled back");
        }
    }
}

fn main() {
    let _ = work(false);
    let _ = work(true);

    let log = RefCell::new(vec!["a".to_string()]);
    {
        let tx = Undo::begin(&log);
        log.borrow_mut().push("b".into());
        tx.commit();
    }
    {
        let _tx = Undo::begin(&log);
        log.borrow_mut().push("c".into());
        // no commit: dropped at the end of the block
    }
    println!("log = {:?}", log.borrow());

    // std::mem::DropGuard (stable since 1.100): an ad-hoc guard from a closure
    let guard = DropGuard::new(String::from("temp-file.txt"), |name| println!("cleanup: delete {name}"));
    println!("using {}", *guard); // DropGuard derefs to the value
    drop(guard); // runs the closure; DropGuard::dismiss(guard) would return the value without running it

    // Pitfall: `let _ = ...` drops IMMEDIATELY, `let _name = ...` at end of scope
    let _ = ScopeTimer::new("let _");
    println!("after let _");
}
```

```console
$ cd idioms
$ cargo run -q --bin guards
enter work(ok)
leave work(ok) (fast)
enter work(fail)
leave work(fail) (fast)
rolled back
log = ["a", "b"]
using temp-file.txt
cleanup: delete temp-file.txt
enter let _
leave let _ (fast)
after let _
```

The last lines show a classic trap: `let _ = guard_expression;` does not bind the value, so it is dropped at once; use `let _guard = ...`. Related tools: `std::mem::take(&mut x)` moves a value out of a `&mut` and leaves `Default::default()` behind, `std::mem::replace(&mut x, new)` returns the old value, and `Option::take` does the same for options. They let you move out of a field you only have a mutable reference to (the fix for [E0507](#e0507-cannot-move-out-of-a-borrow)).

## 6. Conversions: `From`, `Into`, `TryFrom`, `AsRef`, `FromStr`

The conversion traits make APIs flexible without overloading:

| Trait | Meaning | Implement it when |
|---|---|---|
| `From<T> for U` | infallible, value-to-value conversion | the conversion cannot fail and is unsurprising; you get `Into` for free |
| `TryFrom<T> for U` | fallible conversion with an error type | validation can fail (`u64` → `u8`, `String` → `Email`) |
| `FromStr` | parse from `&str` (`"42".parse::<T>()`) | the type has a canonical text form |
| `Display` | the canonical text form; gives `to_string()` | the type is shown to users |
| `AsRef<T>` | cheap reference-to-reference conversion | accepting "anything that can be viewed as a `&Path`/`&str`/`&[u8]`" |
| `Borrow<T>` | like `AsRef`, plus `Hash`/`Eq`/`Ord` agree | map keys looked up by a borrowed form (`HashMap<String, V>::get(&str)`) |
| `ToOwned` | borrowed → owned (`&str` → `String`) | rarely by hand; `Clone` types get it automatically |

```rust
// file: idioms/src/bin/conversions.rs
use std::fmt;
use std::path::Path;
use std::str::FromStr;

#[derive(Debug, Clone, Copy, PartialEq)]
struct Celsius(f64);
#[derive(Debug, Clone, Copy, PartialEq)]
struct Fahrenheit(f64);

// Implement From; Into comes for free (never implement Into directly)
impl From<Celsius> for Fahrenheit {
    fn from(c: Celsius) -> Self {
        Fahrenheit(c.0 * 9.0 / 5.0 + 32.0)
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
enum Status {
    New,
    Paid,
}

impl FromStr for Status {
    type Err = String;
    fn from_str(s: &str) -> Result<Self, Self::Err> {
        match s.to_ascii_lowercase().as_str() {
            "new" => Ok(Status::New),
            "paid" => Ok(Status::Paid),
            other => Err(format!("unknown status {other:?}")),
        }
    }
}

impl fmt::Display for Status {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(match self {
            Status::New => "new",
            Status::Paid => "paid",
        })
    }
}

#[allow(dead_code)]
#[derive(Debug)]
struct Percent(u8);
impl TryFrom<i32> for Percent {
    type Error = String;
    fn try_from(v: i32) -> Result<Self, Self::Error> {
        u8::try_from(v).ok().filter(|p| *p <= 100).map(Percent).ok_or_else(|| format!("{v} is not a percentage"))
    }
}

// Flexible parameters: Into<String> for owned text, AsRef<Path> for paths
fn greet(name: impl Into<String>) -> String {
    let mut s: String = name.into();
    s.insert_str(0, "hello ");
    s
}
fn extension(p: impl AsRef<Path>) -> Option<String> {
    p.as_ref().extension().map(|e| e.to_string_lossy().into_owned())
}

fn main() {
    let f: Fahrenheit = Celsius(100.0).into();
    println!("{f:?} {:?}", Fahrenheit::from(Celsius(-40.0)));

    let s: Status = "PAID".parse().unwrap();
    println!("{s} {:?} {}", "shipped".parse::<Status>(), Status::New.to_string());

    println!("{:?} {:?}", Percent::try_from(42), Percent::try_from(250));
    let p: Result<Percent, _> = 77.try_into();
    println!("{p:?}");

    println!("{} {}", greet("ada"), greet(String::from("bob")));
    println!("{:?} {:?}", extension("a/b.tar.gz"), extension(std::path::PathBuf::from("README")));

    // Numeric conversions: `as` truncates silently, From/TryFrom do not
    let big: i64 = 300;
    println!("{} {:?} {}", big as u8, u8::try_from(big), i64::from(7u8));
}
```

```console
$ cd idioms
$ cargo run -q --bin conversions
Fahrenheit(212.0) Fahrenheit(-40.0)
paid Err("unknown status \"shipped\"") new
Ok(Percent(42)) Err("250 is not a percentage")
Ok(Percent(77))
hello ada hello bob
Some("gz") None
44 Err(TryFromIntError(PosOverflow)) 7
```

Rules: implement `From`, never `Into`; do not implement `From` for conversions that lose information or can fail (use `TryFrom`); prefer `u8::try_from(x)` over `x as u8` unless you really want truncation; and remember that `From` impls power `?` error conversion ([guide 03](03-std-collections-errors-io.md)).

## 7. Iterator-based APIs

Rust code avoids exposing collections when it can expose iterators: returning `impl Iterator<Item = T>` lets callers filter, map, take the first few, or collect into whatever container they want, without allocating a `Vec` up front. Accepting `impl IntoIterator<Item = T>` lets callers pass a `Vec`, an array, a slice iterator, a `HashSet` or a chain of adapters.

```rust
// file: idioms/src/bin/iterators.rs
use std::collections::{BTreeMap, HashSet};

#[derive(Debug, Clone)]
struct Order {
    id: u64,
    customer: &'static str,
    total_cents: i64,
    paid: bool,
}

struct OrderBook {
    orders: Vec<Order>,
}

impl OrderBook {
    /// Lazy: nothing is computed until the caller consumes the iterator.
    fn unpaid(&self) -> impl Iterator<Item = &Order> + '_ {
        self.orders.iter().filter(|o| !o.paid)
    }

    /// Accept anything iterable of orders
    fn extend_from(&mut self, more: impl IntoIterator<Item = Order>) {
        self.orders.extend(more);
    }
}

// Make `for o in &book` work: implement IntoIterator for a reference
impl<'a> IntoIterator for &'a OrderBook {
    type Item = &'a Order;
    type IntoIter = std::slice::Iter<'a, Order>;
    fn into_iter(self) -> Self::IntoIter {
        self.orders.iter()
    }
}

/// An iterator of our own: implement next() and get ~75 adapter methods for free
struct Fibonacci {
    a: u64,
    b: u64,
}
impl Iterator for Fibonacci {
    type Item = u64;
    fn next(&mut self) -> Option<u64> {
        let r = self.a;
        (self.a, self.b) = (self.b, self.a.checked_add(self.b)?); // stops on overflow
        Some(r)
    }
}

fn main() {
    let mut book = OrderBook { orders: vec![] };
    book.extend_from([
        Order { id: 1, customer: "ada", total_cents: 2500, paid: true },
        Order { id: 2, customer: "bob", total_cents: 900, paid: false },
    ]);
    book.extend_from(vec![Order { id: 3, customer: "ada", total_cents: 4100, paid: false }]);

    let ids: Vec<u64> = book.unpaid().map(|o| o.id).collect();
    println!("unpaid: {ids:?}");

    // Group and sum without a single index
    let mut per_customer: BTreeMap<&str, i64> = BTreeMap::new();
    for o in &book {
        *per_customer.entry(o.customer).or_default() += o.total_cents;
    }
    println!("{per_customer:?}");

    // collect() builds any FromIterator type: sets, strings, maps, Results...
    let customers: HashSet<&str> = book.orders.iter().map(|o| o.customer).collect();
    println!("{} distinct customers", customers.len());
    let csv: String = book.orders.iter().map(|o| o.id.to_string()).collect::<Vec<_>>().join(",");
    println!("{csv}");

    // Collecting Results: stops at the first error
    let ok: Result<Vec<i32>, _> = ["1", "2", "3"].iter().map(|s| s.parse::<i32>()).collect();
    let bad: Result<Vec<i32>, _> = ["1", "x", "3"].iter().map(|s| s.parse::<i32>()).collect();
    println!("{ok:?} {bad:?}");

    // Our own iterator with std adapters
    let evens: Vec<u64> = Fibonacci { a: 0, b: 1 }.filter(|n| n % 2 == 0).take(6).collect();
    println!("{evens:?}, {} fibonacci numbers fit in u64", Fibonacci { a: 0, b: 1 }.count());

    // Other useful adapters
    let (paid, unpaid): (Vec<&Order>, Vec<&Order>) = book.orders.iter().partition(|o| o.paid);
    let max = book.orders.iter().max_by_key(|o| o.total_cents).map(|o| o.id);
    let pos = book.orders.iter().position(|o| o.customer == "bob");
    println!("{} paid, {} unpaid, max {max:?}, bob at {pos:?}", paid.len(), unpaid.len());
    for (i, w) in [1, 4, 9, 16].windows(2).enumerate() {
        print!("d{i}={} ", w[1] - w[0]);
    }
    println!();
}
```

```console
$ cd idioms
$ cargo run -q --bin iterators
unpaid: [2, 3]
{"ada": 6600, "bob": 900}
2 distinct customers
1,2,3
Ok([1, 2, 3]) Err(ParseIntError { kind: InvalidDigit })
[0, 2, 8, 34, 144, 610], 92 fibonacci numbers fit in u64
1 paid, 2 unpaid, max Some(3), bob at Some(1)
d0=3 d1=5 d2=7
```

Iterator chains compile to the same machine code as hand-written loops (they are generic and inlined), so there is no performance reason to prefer indices. Indices are still fine when the algorithm really is about positions (swapping, two-pointer scans). [Guide 02](02-traits-generics-lifetimes.md) covers closures and iterator adapters in depth.

## 8. `Option` and `Result` combinators

Instead of nested `match` expressions, chain small transformations. The vocabulary is shared by `Option` and `Result`:

| You have | You want | Use |
|---|---|---|
| `Option<T>` | transform the value if present | `.map(f)` |
| `Option<T>` | chain another optional step | `.and_then(f)` (`f` returns `Option`) |
| `Option<T>` | a default | `.unwrap_or(v)`, `.unwrap_or_else(f)`, `.unwrap_or_default()` |
| `Option<T>` | keep only if a predicate holds | `.filter(p)` |
| `Option<T>` | an error if missing | `.ok_or(e)`, `.ok_or_else(f)` → `Result` |
| `Option<T>` | test the value | `.is_some_and(p)`, `.is_none_or(p)` |
| `Option<&String>` | `Option<&str>` | `.as_deref()` |
| `&mut Option<T>` | take it, leave `None` | `.take()`; insert if missing: `.get_or_insert_with(f)` |
| `Result<T, E>` | transform the error | `.map_err(f)` |
| `Result<T, E>` | ignore the error | `.ok()` → `Option<T>` |
| `Result<T, E>` | recover from an error | `.or_else(f)`, `.unwrap_or_else(f)` |
| `Result<T, E>` | default after mapping | `.map_or(d, f)`, `.map_or_else(fe, f)`, `.map_or_default(f)` (1.98) |
| `Option<Result<T,E>>` | `Result<Option<T>,E>` | `.transpose()` |
| `bool` | `Option` / `Result` | `b.then(|| v)`, `b.then_some(v)`, `b.ok_or(e)` (1.98) |
| two `Option`s | both | `a.zip(b)`; either: `a.or(b)`, `a.xor(b)` |

```rust
// file: idioms/src/bin/combinators.rs
use std::collections::HashMap;

#[derive(Debug)]
struct User {
    name: String,
    email: Option<String>,
    manager: Option<u32>,
}

fn find(users: &HashMap<u32, User>, id: u32) -> Option<&User> {
    users.get(&id)
}

/// The e-mail domain of a user's manager, if all the links exist
fn manager_domain(users: &HashMap<u32, User>, id: u32) -> Option<&str> {
    find(users, id)?
        .manager
        .and_then(|m| find(users, m))
        .and_then(|m| m.email.as_deref())
        .and_then(|e| e.split_once('@'))
        .map(|(_, domain)| domain)
}

fn parse_port(raw: Option<&str>) -> Result<u16, String> {
    raw.ok_or("PORT is not set")?
        .trim()
        .parse::<u16>()
        .map_err(|e| format!("PORT is not a port number: {e}"))
}

fn main() {
    let mut users = HashMap::new();
    users.insert(1, User { name: "Ada".into(), email: Some("ada@corp.example".into()), manager: None });
    users.insert(2, User { name: "Bob".into(), email: None, manager: Some(1) });
    users.insert(3, User { name: "Eve".into(), email: None, manager: Some(2) });

    println!("{:?} {:?} {:?}", manager_domain(&users, 2), manager_domain(&users, 3), manager_domain(&users, 9));

    // Defaults and tests
    let bob = &users[&2];
    println!("{}", bob.email.as_deref().unwrap_or("<no e-mail>"));
    println!("{}", bob.manager.is_some_and(|m| m == 1));
    println!("{}", users[&1].manager.is_none_or(|m| m == 0));

    // Result combinators and transpose
    println!("{:?} {:?} {:?}", parse_port(Some(" 8080 ")), parse_port(None), parse_port(Some("http")));
    let maybe: Option<&str> = Some("42");
    let n: Result<Option<i32>, _> = maybe.map(str::parse::<i32>).transpose();
    println!("{n:?}");

    // bool -> Option
    let discount = (users.len() > 2).then_some(10);
    println!("{discount:?}");

    // let-else: bind or leave the function early (no nesting)
    let Some(eve) = users.get(&3) else {
        return;
    };
    // if-let chains (edition 2024) combine patterns and conditions
    if let Some(m) = eve.manager
        && let Some(manager) = users.get(&m)
        && manager.email.is_none()
    {
        println!("{}'s manager {} has no e-mail", eve.name, manager.name);
    }
}
```

```console
$ cd idioms
$ cargo run -q --bin combinators
Some("corp.example") None None
<no e-mail>
true
true
Ok(8080) Err("PORT is not set") Err("PORT is not a port number: invalid digit found in string")
Ok(Some(42))
Some(10)
Eve's manager Bob has no e-mail
```

When a chain grows longer than three or four steps, or needs different error messages per step, switch to `?` in a small function (like `manager_domain` and `parse_port`) or to `let ... else`: readability beats cleverness. `?` works on `Option` in functions returning `Option`, and on `Result` in functions returning `Result`; to cross between them use `.ok_or(...)` or `.ok()`.

## 9. Extension traits

You cannot add methods to a type you do not own (`str`, `Vec`, `reqwest::Response`), but you can define a **trait** with the methods and implement it for that type. Callers `use` the trait to get the methods. The ecosystem is full of them: `futures::StreamExt`, `itertools::Itertools`, `tower::ServiceExt`, `anyhow::Context`.

```rust
// file: idioms/src/bin/extension.rs
/// Extra methods for string slices
pub trait StrExt {
    fn truncate_chars(&self, max: usize) -> String;
    fn is_blank(&self) -> bool;
}

impl StrExt for str {
    fn truncate_chars(&self, max: usize) -> String {
        match self.char_indices().nth(max) {
            Some((byte_idx, _)) => format!("{}…", &self[..byte_idx]),
            None => self.to_string(),
        }
    }
    fn is_blank(&self) -> bool {
        self.trim().is_empty()
    }
}

/// An extension trait for every iterator, with a blanket impl
pub trait SumCentsExt: Iterator<Item = i64> + Sized {
    fn sum_as_money(self) -> String {
        let total: i64 = self.sum();
        format!("{}.{:02} EUR", total / 100, total % 100)
    }
}
impl<I: Iterator<Item = i64>> SumCentsExt for I {}

fn main() {
    println!("{}", "Grüße aus Köln".truncate_chars(8));
    println!("{} {}", "   ".is_blank(), "x".is_blank());
    println!("{}", [1250_i64, 300, 99].into_iter().sum_as_money());
}
```

```console
$ cd idioms
$ cargo run -q --bin extension
Grüße au…
true false
16.49 EUR
```

Conventions: name the trait `<Type>Ext`, put default method bodies in the trait when they only use the supertrait's methods (as `SumCentsExt` does), and add a blanket impl. Keep extension traits small and specific; if a method would be useful to everyone, it might belong upstream. Note that `truncate_chars` slices at a `char` boundary found with `char_indices`; slicing a `str` at an arbitrary byte index would panic on multi-byte characters.

## 10. Sealed traits

A public trait can normally be implemented by anyone. That makes **adding a method later a breaking change** (downstream impls would lack it) and lets users implement it for types you do not expect. A **sealed** trait is public to *use* but impossible to *implement* outside your crate: it has a supertrait in a private module.

```rust
// file: idioms/src/bin/sealed.rs
mod money {
    mod private {
        pub trait Sealed {} // public trait in a private module: unnameable outside
    }

    /// Currencies supported by this crate. Sealed: users cannot add their own.
    pub trait Currency: private::Sealed {
        const CODE: &'static str;
        const DECIMALS: u32;
    }

    pub struct Eur;
    pub struct Jpy;
    impl private::Sealed for Eur {}
    impl private::Sealed for Jpy {}
    impl Currency for Eur {
        const CODE: &'static str = "EUR";
        const DECIMALS: u32 = 2;
    }
    impl Currency for Jpy {
        const CODE: &'static str = "JPY";
        const DECIMALS: u32 = 0;
    }

    pub fn format<C: Currency>(minor_units: i64) -> String {
        let div = 10_i64.pow(C::DECIMALS);
        if C::DECIMALS == 0 {
            format!("{minor_units} {}", C::CODE)
        } else {
            format!("{}.{:0w$} {}", minor_units / div, minor_units % div, C::CODE, w = C::DECIMALS as usize)
        }
    }
}

use money::{Eur, Jpy, format};

fn main() {
    println!("{} | {}", format::<Eur>(123456), format::<Jpy>(1500));
}
```

```console
$ cd idioms
$ cargo run -q --bin sealed
1234.56 EUR | 1500 JPY
```

Trying to implement it outside the module fails:

```rust
// file: errors/sealed_outside.rs
// ❌ does not compile: the supertrait is private
mod money {
    mod private { pub trait Sealed {} }
    pub trait Currency: private::Sealed { const CODE: &'static str; }
}
struct Btc;
impl money::Currency for Btc { const CODE: &'static str = "BTC"; }
fn main() {}
```

```console
$ rustc --edition 2024 errors/sealed_outside.rs
error[E0277]: the trait bound `Btc: Sealed` is not satisfied
 --> errors/sealed_outside.rs:8:26
  |
8 | impl money::Currency for Btc { const CODE: &'static str = "BTC"; }
  |                          ^^^ unsatisfied trait bound
  |
help: the trait `Sealed` is not implemented for `Btc`
 --> errors/sealed_outside.rs:7:1
  |
7 | struct Btc;
  | ^^^^^^^^^^
help: this trait has no implementations, consider adding one
 --> errors/sealed_outside.rs:4:19
  |
4 |     mod private { pub trait Sealed {} }
  |                   ^^^^^^^^^^^^^^^^
note: required by a bound in `Currency`
 --> errors/sealed_outside.rs:5:25
  |
5 |     pub trait Currency: private::Sealed { const CODE: &'static str; }
  |                         ^^^^^^^^^^^^^^^ required by this bound in `Currency`
  = note: `Currency` is a "sealed trait", because to implement it you also need to implement `money::private::Sealed`, which is not accessible; this is usually done to force you to use one of the provided types that already implement it

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0277`.
```

The compiler recognizes the pattern and says so in its last note. The standard library and many crates seal traits this way (for example the `Pattern`-like traits, `tokio`'s internal I/O traits). Document that the trait is sealed, because rustdoc does not say it explicitly.

## 11. Interior mutability: choosing the right cell

Rust's rule is "shared XOR mutable": through a `&T` you cannot mutate. **Interior mutability** types move the check from compile time to run time (or make it unnecessary), so you can mutate through a shared reference. Choose by two questions: *one thread or many?* and *what do I store?*

| Type | Threads | Cost / check | Use for |
|---|---|---|---|
| `Cell<T>` | one (`!Sync`) | none; get/set by value (`T: Copy` for `get`) | counters, flags, small `Copy` values in a struct used through `&self` |
| `RefCell<T>` | one | run-time borrow flag; **panics** on conflicting borrows | graphs, caches, observers within one thread (`Rc<RefCell<T>>`) |
| `OnceCell<T>` | one | set once | lazily computed field |
| `LazyCell<T, F>` | one | computed on first access | lazy local or field |
| `Mutex<T>` | many | OS lock; poisoning on panic | shared mutable state (`Arc<Mutex<T>>`) |
| `RwLock<T>` | many | many readers or one writer | read-mostly shared state |
| `OnceLock<T>` / `LazyLock<T>` | many | synchronized one-time init | globals: `static CONFIG: LazyLock<Config> = LazyLock::new(load);` |
| `AtomicU64`, `AtomicBool`... | many | lock-free CPU instructions | counters, flags, ids |
| `tokio::sync::Mutex` | many, async | async lock (await to acquire) | only when holding the lock across `.await` ([guide 05](05-concurrency-and-async.md)) |

```rust
// file: idioms/src/bin/cells.rs
use std::cell::{Cell, OnceCell, RefCell};
use std::collections::HashMap;
use std::rc::Rc;
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::{Arc, LazyLock, Mutex};

struct Parser {
    calls: Cell<u32>,                      // mutate a counter through &self
    cache: RefCell<HashMap<String, usize>>, // memoize through &self
    config: OnceCell<String>,             // computed once, on first use
}

impl Parser {
    fn word_count(&self, text: &str) -> usize {
        self.calls.set(self.calls.get() + 1);
        if let Some(&n) = self.cache.borrow().get(text) {
            return n; // the shared borrow ends with this statement
        }
        let n = text.split_whitespace().count();
        self.cache.borrow_mut().insert(text.to_string(), n);
        n
    }
    fn config(&self) -> &str {
        self.config.get_or_init(|| {
            println!("(loading config once)");
            "strict".to_string()
        })
    }
}

static NEXT_ID: AtomicU64 = AtomicU64::new(1);
static SETTINGS: LazyLock<HashMap<&str, &str>> = LazyLock::new(|| HashMap::from([("mode", "fast")]));

fn main() {
    let p = Parser { calls: Cell::new(0), cache: RefCell::new(HashMap::new()), config: OnceCell::new() };
    p.word_count("a b c");
    p.word_count("a b c");
    println!("calls={} cached={} config={} {}", p.calls.get(), p.cache.borrow().len(), p.config(), p.config());

    // RefCell enforces the borrow rules at run time: this would panic
    let shared = Rc::new(RefCell::new(vec![1, 2]));
    let r = shared.borrow();
    println!("try_borrow_mut while borrowed: {}", shared.try_borrow_mut().is_err());
    drop(r);
    shared.borrow_mut().push(3);
    println!("{:?}", shared.borrow());

    // Many threads: atomics and Mutex
    let total = Arc::new(Mutex::new(0_u64));
    std::thread::scope(|s| {
        for _ in 0..4 {
            let total = Arc::clone(&total);
            s.spawn(move || {
                let id = NEXT_ID.fetch_add(1, Ordering::Relaxed);
                *total.lock().unwrap() += id;
            });
        }
    });
    println!("sum of ids = {}, mode = {}", total.lock().unwrap(), SETTINGS["mode"]);
}
```

```console
$ cd idioms
$ cargo run -q --bin cells
(loading config once)
calls=2 cached=1 config=strict strict
try_borrow_mut while borrowed: true
[1, 2, 3]
sum of ids = 10, mode = fast
```

Guidelines: first try to restructure so you do not need interior mutability (pass `&mut`, return new values, split structs). Reach for `Cell` before `RefCell` when the value is small; keep `RefCell` borrows short (a `borrow()` that is still alive when `borrow_mut()` runs panics with `already borrowed: BorrowMutError`); and in multi-threaded code use `Mutex`/`RwLock`/atomics, never `RefCell` (the compiler enforces it: `RefCell` is not `Sync`). Globals: `static` + `LazyLock` or atomics; `static mut` is almost never the answer (since edition 2024, taking a reference to one is denied by default by the `static_mut_refs` lint).

## 12. Design patterns: what translates and what does not

The Gang-of-Four patterns were written for languages with classes, inheritance, `null` and garbage collection. Rust has none of those, but it has enums with data, traits, generics, closures and ownership. Some patterns disappear (the language already does the job), some change shape, and a few fight the borrow checker.

| Pattern | In Rust | Notes |
|---|---|---|
| Strategy | a closure (`impl Fn`), a generic `S: Strategy`, or `Box<dyn Strategy>` | closures cover most cases |
| Command | an `enum Command { ... }` with a `match`, or `Box<dyn FnOnce()>` | enums make undo/redo and serialization easy |
| Visitor | usually a `match` on an enum; a `Visitor` trait for open hierarchies (serde, syn) | exhaustive `match` replaces double dispatch |
| Observer | callbacks `Vec<Box<dyn Fn(&Event)>>`, or **channels** (`mpsc`, `broadcast`) | avoid `Rc<RefCell<>>` webs of mutual references |
| State | an `enum` with transitions (run-time state) or typestate (compile-time) | [section 4](#4-the-typestate-pattern) |
| Builder | consuming builder, `Default` + struct update, or derive (`bon`) | [section 3](#3-constructors-default-and-the-builder-pattern) |
| Iterator | `impl Iterator` | built into the language |
| Decorator / middleware | a wrapper struct implementing the same trait (`tower::Layer`) | generic wrappers cost nothing at run time |
| Adapter | a newtype implementing the target trait | [section 2](#2-the-newtype-pattern) |
| Factory / abstract factory | associated functions (`new`, `from_*`), `Default`, or a closure `impl Fn() -> T` | no `new` keyword to hide |
| Singleton | `static X: LazyLock<T>`, or (better) pass the value explicitly | globals make testing hard |
| Template method | a trait with required methods and default methods that call them | no base class needed |
| Null object | `Option<T>` | `None` is checked by the compiler |
| Dependency injection | constructor parameters with generics or `Arc<dyn Trait>` | [section 14](#14-structuring-larger-programs) |
| RAII / dispose | `Drop` | [section 5](#5-raii-and-guards) |
| Inheritance hierarchies | traits + composition; enums for closed sets | no data inheritance at all |

The four patterns most asked about, side by side:

```rust
// file: idioms/src/bin/patterns.rs
use std::collections::HashMap;
use std::sync::mpsc;

// ---------- Strategy: three ways ----------

trait Pricing {
    fn price(&self, base_cents: i64) -> i64;
}
struct Regular;
struct Sale(i64); // percent off
impl Pricing for Regular {
    fn price(&self, b: i64) -> i64 {
        b
    }
}
impl Pricing for Sale {
    fn price(&self, b: i64) -> i64 {
        b * (100 - self.0) / 100
    }
}

// a) generic: static dispatch, one copy of the function per strategy type
fn checkout_generic<P: Pricing>(p: &P, items: &[i64]) -> i64 {
    items.iter().map(|&i| p.price(i)).sum()
}
// b) trait object: chosen at run time, stored in collections
fn checkout_dyn(p: &dyn Pricing, items: &[i64]) -> i64 {
    items.iter().map(|&i| p.price(i)).sum()
}
// c) closure: the lightest option when the strategy is one function
fn checkout_fn(price: impl Fn(i64) -> i64, items: &[i64]) -> i64 {
    items.iter().map(|&i| price(i)).sum()
}

// ---------- Command: an enum, so commands are data ----------

#[derive(Debug, Clone)]
enum Command {
    Add { sku: String, qty: u32 },
    Remove { sku: String },
}

#[derive(Default, Debug)]
struct Cart {
    lines: HashMap<String, u32>,
    history: Vec<Command>, // for undo
}

impl Cart {
    fn execute(&mut self, cmd: Command) {
        match &cmd {
            Command::Add { sku, qty } => *self.lines.entry(sku.clone()).or_default() += qty,
            Command::Remove { sku } => {
                self.lines.remove(sku);
            }
        }
        self.history.push(cmd);
    }
    fn undo(&mut self) {
        // Simplified undo: replay everything except the last command
        let mut history = std::mem::take(&mut self.history);
        history.pop();
        self.lines.clear();
        for cmd in history {
            self.execute(cmd);
        }
    }
}

// ---------- Visitor: a match over an enum (closed set of node types) ----------

enum Expr {
    Num(f64),
    Add(Box<Expr>, Box<Expr>),
    Mul(Box<Expr>, Box<Expr>),
    Neg(Box<Expr>),
}

fn eval(e: &Expr) -> f64 {
    match e {
        Expr::Num(n) => *n,
        Expr::Add(a, b) => eval(a) + eval(b),
        Expr::Mul(a, b) => eval(a) * eval(b),
        Expr::Neg(a) => -eval(a),
    }
}
fn show(e: &Expr) -> String {
    match e {
        Expr::Num(n) => n.to_string(),
        Expr::Add(a, b) => format!("({} + {})", show(a), show(b)),
        Expr::Mul(a, b) => format!("{} * {}", show(a), show(b)),
        Expr::Neg(a) => format!("-{}", show(a)),
    }
}

// ---------- Observer: callbacks, or a channel ----------

#[derive(Debug, Clone)]
enum Event {
    OrderPlaced(u64),
}

#[derive(Default)]
struct EventBus {
    subscribers: Vec<Box<dyn Fn(&Event)>>,
}
impl EventBus {
    fn subscribe(&mut self, f: impl Fn(&Event) + 'static) {
        self.subscribers.push(Box::new(f));
    }
    fn publish(&self, e: &Event) {
        for s in &self.subscribers {
            s(e);
        }
    }
}

fn main() {
    let items = [1000, 2500];
    let sale = Sale(20);
    println!(
        "strategy: {} {} {}",
        checkout_generic(&Regular, &items),
        checkout_dyn(&sale, &items),
        checkout_fn(|b| b - 100, &items)
    );
    let strategies: Vec<Box<dyn Pricing>> = vec![Box::new(Regular), Box::new(Sale(50))];
    println!("all: {:?}", strategies.iter().map(|p| checkout_dyn(p.as_ref(), &items)).collect::<Vec<_>>());

    let mut cart = Cart::default();
    cart.execute(Command::Add { sku: "BOOK-1".into(), qty: 2 });
    cart.execute(Command::Add { sku: "PEN-7".into(), qty: 1 });
    cart.execute(Command::Remove { sku: "BOOK-1".into() });
    println!("command: {:?}", cart.lines);
    cart.undo();
    let mut lines: Vec<_> = cart.lines.iter().collect();
    lines.sort();
    println!("after undo: {lines:?}");

    let e = Expr::Add(Box::new(Expr::Num(2.0)), Box::new(Expr::Mul(Box::new(Expr::Num(3.0)), Box::new(Expr::Neg(Box::new(Expr::Num(4.0)))))));
    println!("visitor: {} = {}", show(&e), eval(&e));

    let mut bus = EventBus::default();
    bus.subscribe(|e| println!("observer A got {e:?}"));
    bus.subscribe(|e| {
        let Event::OrderPlaced(id) = e; // irrefutable: Event has one variant
        println!("observer B: send mail for order {id}");
    });
    bus.publish(&Event::OrderPlaced(7));

    // The channel version decouples producer and consumer (and threads)
    let (tx, rx) = mpsc::channel::<Event>();
    let consumer = std::thread::spawn(move || rx.iter().map(|e| format!("{e:?}")).collect::<Vec<_>>());
    tx.send(Event::OrderPlaced(8)).unwrap();
    tx.send(Event::OrderPlaced(9)).unwrap();
    drop(tx); // closing the channel ends rx.iter()
    println!("channel observer got {:?}", consumer.join().unwrap());
}
```

```console
$ cd idioms
$ cargo run -q --bin patterns
strategy: 3500 2800 3300
all: [3500, 1750]
command: {"PEN-7": 1}
after undo: [("BOOK-1", 2), ("PEN-7", 1)]
visitor: (2 + 3 * -4) = -10
observer A got OrderPlaced(7)
observer B: send mail for order 7
channel observer got ["OrderPlaced(8)", "OrderPlaced(9)"]
```

Why some patterns hurt in Rust:

- **Observer with back-references** (the subject holds observers, observers hold the subject) needs shared ownership and mutation in both directions: `Rc<RefCell<...>>` on both sides, `Weak` to break cycles, and run-time borrow panics when a callback re-enters. Prefer callbacks that receive data, or channels.
- **Deep inheritance hierarchies** do not exist. Model closed sets of variants as an `enum` (the compiler checks every `match` is exhaustive when you add a variant), and open sets as a trait with implementations in different crates.
- **Classic visitor with double dispatch** is rarely needed: `match` on an enum is exhaustive and fast. Visitor traits appear where the set of *operations* is open but the data structure is fixed and large, as in `serde` (the `Visitor` you met in [guide 08](08-web-and-services.md)) or `syn::visit`.
- **Mutable object graphs** (a doubly linked list, a scene graph with parent pointers) fight ownership. The idiomatic replacement is an **arena**: store nodes in a `Vec` and refer to them by index (or use crates like `slotmap`, `petgraph`).

Enum or trait object? A rule of thumb: if *you* own the full list of variants and add operations often, use an **enum**; if *users* add variants (plugins, drivers) and the operations are fixed, use a **trait**. [Guide 02](02-traits-generics-lifetimes.md) compares the costs of static and dynamic dispatch.

## 13. API design guidelines

The [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) are the community checklist for library design; each item has an id such as `C-COMMON-TRAITS`. The most important ones, with what they mean in practice:

| Id | Guideline | In practice |
|---|---|---|
| C-CASE | casing conforms to RFC 430 | `snake_case` functions, variables, modules; `UpperCamelCase` types, traits, enum variants; `SCREAMING_SNAKE_CASE` constants and statics; acronyms as words: `Uuid`, `HttpClient`, not `UUID`, `HTTPClient` |
| C-CONV | `as_`, `to_`, `into_` naming | `as_` is free and borrowed (`as_str`), `to_` is expensive or allocates (`to_string`, `to_lowercase`), `into_` consumes `self` (`into_bytes`, `into_inner`) |
| C-GETTER | getters without `get_` | `fn name(&self) -> &str`, not `get_name`; `get` is for keyed access (`map.get(k)`) |
| C-ITER | collections have `iter`, `iter_mut`, `into_iter` | and implement `IntoIterator` for `T`, `&T`, `&mut T` |
| C-ITER-TY | iterator type names match the method | `iter()` returns `Iter`, `into_iter()` returns `IntoIter` |
| C-COMMON-TRAITS | types eagerly implement common traits | `Debug`, `Clone`, `Copy` (if small and plain), `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, `Default`, `Display` where they make sense. Downstream crates *cannot* add them for you (orphan rule) |
| C-CONV-TRAITS | conversions use `From`, `TryFrom`, `AsRef`, `AsMut` | never `Into`/`TryInto` directly |
| C-COLLECT | collections implement `FromIterator` and `Extend` | so `collect()` and `extend()` work |
| C-SERDE | data structures implement Serde's traits | usually behind an optional `serde` feature |
| C-SEND-SYNC | types are `Send` and `Sync` where possible | avoid `Rc`/`RefCell` in public types meant for threads; test with `fn assert_send<T: Send>() {}` |
| C-GOOD-ERR | error types are meaningful and well-behaved | implement `std::error::Error`, `Display`, `Debug`, and are `Send + Sync + 'static` |
| C-NUM-FMT | number types implement the formatting traits | `Display`, `Binary`, `LowerHex`... |
| C-CALLER-CONTROL | caller decides where to copy and place data | take `T` by value if you need ownership, `&T` if not; do not clone inside |
| C-GENERIC | functions minimize assumptions with generics | `impl AsRef<Path>`, `impl IntoIterator`, `impl Read` |
| C-OBJECT | traits that may be used as trait objects stay dyn-compatible | no generic methods without `where Self: Sized` |
| C-NEWTYPE | newtypes provide static distinctions | [section 2](#2-the-newtype-pattern) |
| C-CUSTOM-TYPE | arguments convey meaning through types, not `bool` or `Option` | `Compression::Fast` instead of `compress(true)` |
| C-BUILDER | builders enable construction of complex values | [section 3](#3-constructors-default-and-the-builder-pattern) |
| C-DEREF | only smart pointers implement `Deref` | not newtypes, not "inheritance" |
| C-CTOR | constructors are static inherent methods | `new`, `with_capacity`, `from_*`; no `new` for conversions that `From` covers |
| C-STRUCT-PRIVATE | structs have private fields | so you can change them without a major version |
| C-SEALED | sealed traits protect against downstream implementations | [section 10](#10-sealed-traits) |
| C-STABLE | public dependencies of a stable crate are stable | a `1.x` crate should not expose `0.x` types in its API |
| C-DEBUG-NONEMPTY | `Debug` representation is never empty | |
| C-EXAMPLE | all items have a rustdoc example | doc tests ([guide 04](04-cargo-tooling-testing.md)) |
| C-FAILURE | docs have `# Errors`, `# Panics`, `# Safety` sections | |
| C-METADATA | `Cargo.toml` has all common metadata | `description`, `license`, `repository`, `documentation`, `keywords`, `categories`, `rust-version` |

Other conventions worth following:

- `is_`, `has_`, `can_` for boolean queries; `try_` for the fallible twin (`try_from`, `try_recv`); `_mut` for the mutable twin (`get_mut`); `_unchecked` for the `unsafe` twin; `_or`, `_or_else` for defaults; `with_` for builder-style setters that set one property.
- Mark functions whose result must not be ignored with `#[must_use]` (builders, pure functions returning new values).
- Use `#[non_exhaustive]` on public enums and structs that may grow, so adding a variant or field is not a breaking change (users must add a `_ =>` arm).
- Accept the most general input and return the most specific output: `fn parse(input: &str) -> Config`, not `fn parse(input: &String) -> Box<dyn Any>`.
- Avoid `bool` parameters; prefer two functions or an enum.
- Keep panics for contract violations and document them; return `Result` for anything the caller can cause with valid inputs.
- Semantic versioning: removing a public item, adding a required trait method, adding a field to a public struct with public fields, or changing a function signature is a **breaking** change. `cargo-semver-checks` detects many of these automatically before you publish ([guide 04](04-cargo-tooling-testing.md)).

A small example of a few of these rules at work:

```rust
// file: idioms/src/bin/api.rs
use std::fmt;

/// Compression level. #[non_exhaustive]: we may add levels later.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Default)]
#[non_exhaustive]
pub enum Level {
    Fast,
    #[default]
    Balanced,
    Best,
}

/// A compressed blob. Private fields (C-STRUCT-PRIVATE), common traits (C-COMMON-TRAITS).
#[derive(Debug, Clone, PartialEq, Eq, Hash, Default)]
pub struct Blob {
    bytes: Vec<u8>,
    level: Level,
}

impl Blob {
    /// C-CTOR + C-GENERIC: accepts anything that can be viewed as bytes.
    #[must_use]
    pub fn compress(data: impl AsRef<[u8]>, level: Level) -> Self {
        // (a real implementation would compress; we just copy)
        Blob { bytes: data.as_ref().to_vec(), level }
    }
    /// C-GETTER: no get_ prefix
    pub fn level(&self) -> Level {
        self.level
    }
    pub fn len(&self) -> usize {
        self.bytes.len()
    }
    pub fn is_empty(&self) -> bool {
        self.bytes.is_empty()
    }
    /// C-CONV: as_ = borrowed view, into_ = consumes self
    pub fn as_bytes(&self) -> &[u8] {
        &self.bytes
    }
    pub fn into_bytes(self) -> Vec<u8> {
        self.bytes
    }
}

impl fmt::Display for Blob {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{} bytes ({:?})", self.len(), self.level)
    }
}

impl From<Vec<u8>> for Blob {
    fn from(bytes: Vec<u8>) -> Self {
        Blob { bytes, level: Level::default() }
    }
}

fn assert_send_sync<T: Send + Sync>() {} // C-SEND-SYNC check at compile time

fn main() {
    assert_send_sync::<Blob>();
    let a = Blob::compress("hello", Level::Best);
    let b = Blob::compress(vec![1u8, 2, 3], Level::Fast);
    let c: Blob = vec![9u8; 4].into();
    println!("{a} | {b} | {c} | empty={}", Blob::default().is_empty());
    println!("{:?} {}", a.as_bytes(), String::from_utf8(a.clone().into_bytes()).unwrap());
    // A match on a #[non_exhaustive] enum from ANOTHER crate needs a `_` arm;
    // inside the defining crate (as here) it does not.
    let speed = match b.level() {
        Level::Fast => "fast",
        Level::Balanced => "balanced",
        Level::Best => "best",
    };
    println!("{speed}");
}
```

```console
$ cd idioms
$ cargo run -q --bin api
5 bytes (Best) | 3 bytes (Fast) | 4 bytes (Balanced) | empty=true
[104, 101, 108, 108, 111] hello
fast
```

## 14. Structuring larger programs

### 14.1 Modules, visibility and files

The module system is covered in [guide 01](01-language-basics-and-ownership.md); the rules that matter for structure are:

- A crate is a tree of modules. `mod orders;` in `lib.rs` loads `src/orders.rs` (or `src/orders/mod.rs`); a module's children live in `src/orders/` next to `src/orders.rs`.
- Everything is **private by default**, visible to the module and its children. `pub(crate)` exposes an item to the whole crate but not to users; `pub(super)` to the parent; `pub` to everyone who can reach the module.
- Group by **feature or domain** (`orders`, `billing`, `shipping`), not by technical layer (`models`, `services`, `utils`), so that a change touches one module.
- Keep the public surface small and deliberate: re-export what users need at the top (`pub use orders::{Order, OrderId};`) and keep the internal layout private, so you can reorganize freely.
- A binary crate with a `main.rs` that only parses arguments and calls into `lib.rs` is easier to test than one with logic in `main.rs` (integration tests in `tests/` can only use the library).

### 14.2 When to split into several crates

A **workspace** ([guide 04](04-cargo-tooling-testing.md)) holds several crates that share one `Cargo.lock` and one `target/`. Split a crate when:

- a part has **different dependencies** (the domain should not depend on `sqlx` or `axum`),
- you want to **enforce boundaries** (a crate can only use what another crate makes `pub`, and dependency cycles between crates are impossible),
- **compile times** suffer: the crate is the unit of parallel and incremental compilation, so a 100 000-line crate recompiles a lot after each change,
- several binaries (a server, a CLI, a worker) share code.

Do not split too early: each crate has some overhead (its own `Cargo.toml`, public API design, slower cross-crate inlining without LTO). Around 10 000 to 20 000 lines per crate, or a clear dependency boundary, is a reasonable trigger.

### 14.3 Hexagonal architecture (ports and adapters) in Rust

The idea is the same as in Java or .NET: the **domain** (business rules) and the **application** (use cases) depend only on abstractions (*ports*: traits), and the outside world (databases, HTTP, message brokers) is plugged in through *adapters* that implement those traits. In Rust, a workspace makes the dependency rule a compiler-checked fact: the `domain` crate simply does not list `sqlx` as a dependency.

```text
shop/
├── Cargo.toml          (workspace)
├── domain/             types, rules, port traits         (no I/O dependencies)
├── app/                use cases, generic over the ports  (depends on domain)
├── adapters/           implementations of the ports       (depends on domain)
└── cli/                the composition root: wires adapters into the app
```

```toml
# file: shop/Cargo.toml
[workspace]
resolver = "3"
members = ["domain", "app", "adapters", "cli"]

[workspace.package]
edition = "2024"
version = "0.1.0"

[workspace.dependencies]
domain = { path = "domain" }
app = { path = "app" }
adapters = { path = "adapters" }
```

```toml
# file: shop/domain/Cargo.toml
[package]
name = "domain"
edition.workspace = true
version.workspace = true

[dependencies]
```

```rust
// file: shop/domain/src/lib.rs
//! The domain: pure types and rules, plus the ports (traits) the application needs.
use std::fmt;

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord)]
pub struct OrderId(pub u64);

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum OrderStatus {
    New,
    Paid,
}

#[derive(Debug, Clone, PartialEq)]
pub struct Order {
    pub id: OrderId,
    pub customer: String,
    pub total_cents: i64,
    pub status: OrderStatus,
}

#[derive(Debug, PartialEq)]
pub enum DomainError {
    EmptyCustomer,
    NonPositiveTotal(i64),
    NotFound(OrderId),
    AlreadyPaid(OrderId),
}

impl fmt::Display for DomainError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            DomainError::EmptyCustomer => write!(f, "customer must not be empty"),
            DomainError::NonPositiveTotal(t) => write!(f, "total must be positive, got {t}"),
            DomainError::NotFound(id) => write!(f, "order {} not found", id.0),
            DomainError::AlreadyPaid(id) => write!(f, "order {} is already paid", id.0),
        }
    }
}
impl std::error::Error for DomainError {}

impl Order {
    /// Business rule: the only way to create a valid new order.
    pub fn place(id: OrderId, customer: &str, total_cents: i64) -> Result<Order, DomainError> {
        if customer.trim().is_empty() {
            return Err(DomainError::EmptyCustomer);
        }
        if total_cents <= 0 {
            return Err(DomainError::NonPositiveTotal(total_cents));
        }
        Ok(Order { id, customer: customer.trim().into(), total_cents, status: OrderStatus::New })
    }

    pub fn pay(&mut self) -> Result<(), DomainError> {
        match self.status {
            OrderStatus::New => {
                self.status = OrderStatus::Paid;
                Ok(())
            }
            OrderStatus::Paid => Err(DomainError::AlreadyPaid(self.id)),
        }
    }
}

// ---- ports: what the application needs from the outside world ----

pub trait OrderRepository {
    fn next_id(&mut self) -> OrderId;
    fn save(&mut self, order: &Order);
    fn find(&self, id: OrderId) -> Option<Order>;
}

pub trait Notifier {
    fn order_paid(&self, order: &Order);
}
```

```toml
# file: shop/app/Cargo.toml
[package]
name = "app"
edition.workspace = true
version.workspace = true

[dependencies]
domain.workspace = true
```

```rust
// file: shop/app/src/lib.rs
//! Use cases. Generic over the ports: static dispatch, no allocation, and the
//! compiler checks that every adapter implements exactly what is needed.
use domain::{DomainError, Notifier, Order, OrderId, OrderRepository};

pub struct OrderService<R, N> {
    repo: R,
    notifier: N,
}

impl<R: OrderRepository, N: Notifier> OrderService<R, N> {
    /// Constructor injection: dependencies are parameters.
    pub fn new(repo: R, notifier: N) -> Self {
        OrderService { repo, notifier }
    }

    pub fn place_order(&mut self, customer: &str, total_cents: i64) -> Result<OrderId, DomainError> {
        let id = self.repo.next_id();
        let order = Order::place(id, customer, total_cents)?;
        self.repo.save(&order);
        Ok(id)
    }

    pub fn pay(&mut self, id: OrderId) -> Result<Order, DomainError> {
        let mut order = self.repo.find(id).ok_or(DomainError::NotFound(id))?;
        order.pay()?;
        self.repo.save(&order);
        self.notifier.order_paid(&order);
        Ok(order)
    }

    /// Access to the repository, for inspection in tests and demos
    pub fn repo(&self) -> &R {
        &self.repo
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::cell::RefCell;
    use std::collections::HashMap;

    // Test doubles are a few lines each: no mocking framework needed
    #[derive(Default)]
    struct FakeRepo(HashMap<OrderId, Order>, u64);
    impl OrderRepository for FakeRepo {
        fn next_id(&mut self) -> OrderId {
            self.1 += 1;
            OrderId(self.1)
        }
        fn save(&mut self, o: &Order) {
            self.0.insert(o.id, o.clone());
        }
        fn find(&self, id: OrderId) -> Option<Order> {
            self.0.get(&id).cloned()
        }
    }
    #[derive(Default)]
    struct SpyNotifier(RefCell<Vec<OrderId>>);
    impl Notifier for &SpyNotifier {
        fn order_paid(&self, o: &Order) {
            self.0.borrow_mut().push(o.id);
        }
    }

    #[test]
    fn paying_notifies_once() {
        let spy = SpyNotifier::default();
        let mut svc = OrderService::new(FakeRepo::default(), &spy);
        let id = svc.place_order("ada", 500).unwrap();
        svc.pay(id).unwrap();
        assert_eq!(svc.pay(id), Err(DomainError::AlreadyPaid(id)));
        assert_eq!(*spy.0.borrow(), vec![id]);
    }

    #[test]
    fn invalid_orders_are_not_saved() {
        let spy = SpyNotifier::default();
        let mut svc = OrderService::new(FakeRepo::default(), &spy);
        assert_eq!(svc.place_order(" ", 500), Err(DomainError::EmptyCustomer));
        assert!(svc.repo().0.is_empty());
    }
}
```

```toml
# file: shop/adapters/Cargo.toml
[package]
name = "adapters"
edition.workspace = true
version.workspace = true

[dependencies]
domain.workspace = true
```

```rust
// file: shop/adapters/src/lib.rs
//! Adapters: concrete implementations of the ports. A real project would have
//! a PostgreSQL repository here (guide 08) and an e-mail or Kafka notifier.
use domain::{Notifier, Order, OrderId, OrderRepository};
use std::collections::BTreeMap;

#[derive(Default)]
pub struct InMemoryRepo {
    orders: BTreeMap<OrderId, Order>,
    last_id: u64,
}

impl InMemoryRepo {
    pub fn all(&self) -> impl Iterator<Item = &Order> {
        self.orders.values()
    }
}

impl OrderRepository for InMemoryRepo {
    fn next_id(&mut self) -> OrderId {
        self.last_id += 1;
        OrderId(self.last_id)
    }
    fn save(&mut self, order: &Order) {
        self.orders.insert(order.id, order.clone());
    }
    fn find(&self, id: OrderId) -> Option<Order> {
        self.orders.get(&id).cloned()
    }
}

pub struct ConsoleNotifier;

impl Notifier for ConsoleNotifier {
    fn order_paid(&self, order: &Order) {
        println!("[notify] order {} paid by {}", order.id.0, order.customer);
    }
}

/// A notifier chosen at run time: trait objects when the choice is dynamic
pub struct MultiNotifier(pub Vec<Box<dyn Notifier>>);

impl Notifier for MultiNotifier {
    fn order_paid(&self, order: &Order) {
        for n in &self.0 {
            n.order_paid(order);
        }
    }
}
```

```toml
# file: shop/cli/Cargo.toml
[package]
name = "cli"
edition.workspace = true
version.workspace = true

[dependencies]
domain.workspace = true
app.workspace = true
adapters.workspace = true
```

```rust
// file: shop/cli/src/main.rs
//! The composition root: the only place that knows every concrete type.
use adapters::{ConsoleNotifier, InMemoryRepo, MultiNotifier};
use app::OrderService;

struct AuditLog;
impl domain::Notifier for AuditLog {
    fn order_paid(&self, o: &domain::Order) {
        println!("[audit] {} cents received", o.total_cents);
    }
}

fn main() {
    let notifier = MultiNotifier(vec![Box::new(ConsoleNotifier), Box::new(AuditLog)]);
    let mut service = OrderService::new(InMemoryRepo::default(), notifier);

    let a = service.place_order("ada", 2500).unwrap();
    let _b = service.place_order("bob", 900).unwrap();
    println!("{:?}", service.place_order("", 100));
    service.pay(a).unwrap();
    println!("{}", service.pay(a).unwrap_err());

    for o in service.repo().all() {
        println!("{:?} {} {} {:?}", o.id, o.customer, o.total_cents, o.status);
    }
}
```

```console
$ cd shop
$ cargo run -q -p cli
Err(EmptyCustomer)
[notify] order 1 paid by ada
[audit] 2500 cents received
order 1 is already paid
OrderId(1) ada 2500 Paid
OrderId(2) bob 900 New
$ cargo test -q -p app 2>&1 | grep 'test result'
test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>s
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>s
$ cargo tree -p domain 2>/dev/null
domain v0.1.0 (<any>/shop/domain)
```

The last command proves the point of the structure: `domain` depends on nothing, so no database or web type can leak into the business rules.

### 14.4 Dependency injection: generics or trait objects

There is no DI container in idiomatic Rust; dependencies are constructor parameters. The choice is how to type them:

| | Generics (`OrderService<R: OrderRepository>`) | Trait objects (`Arc<dyn OrderRepository>`) |
|---|---|---|
| Dispatch | static: calls are inlined, zero cost | dynamic: one indirect call per method |
| Types | the dependency is part of the type (`OrderService<PgRepo, SmtpNotifier>`) | the type stays `OrderService` |
| Async traits | `async fn` in traits works directly | needs `dyn`-compatible signatures: return `Pin<Box<dyn Future + Send>>` or use the `async-trait` crate |
| Choosing at run time (config, plugins) | awkward (an enum of implementations) | natural |
| Compile time and binary size | one copy per combination (monomorphization) | one copy |
| Use when | the set of implementations is known at compile time (production + test fake): most services | the implementation is chosen at run time, or generic parameters spread everywhere |

Both are fine; many codebases use generics in the core and `Arc<dyn Trait>` at the edges. The [orders service in guide 08](08-web-and-services.md) is generic over its repository and uses the in-memory implementation in handler tests. The `mockall` crate generates mock implementations of traits if writing fakes by hand gets tedious ([guide 04](04-cargo-tooling-testing.md)), but small hand-written fakes like the ones above are often clearer.

Other structuring advice:

- **Functional core, imperative shell**: keep decisions in pure functions that take data and return data (easy to test), and keep I/O at the edges. The `domain` crate above has no I/O at all.
- **Pass context explicitly** (configuration, clients, pools). Global state (`static`, `LazyLock`) is fine for truly global, immutable things (a compiled regex), not for dependencies.
- **Errors per layer**: the domain has its own error enum; adapters wrap infrastructure errors; the edge (HTTP handler, CLI `main`) converts everything into responses or messages. `thiserror` in libraries, `anyhow` in binaries ([guide 03](03-std-collections-errors-io.md)).
- **Feature flags** for optional adapters (`features = ["postgres", "kafka"]`), so users of a library compile only what they use.

## 15. The most common compiler errors and how to fix them

Rust's compiler messages are unusually good, and reading them in full (including every `help:` and `note:` line) solves most problems. Each entry below has a minimal program that triggers the error, compiled for real with `rustc --edition 2024`, the **real** message, and a fixed version that compiles and runs. `rustc --explain E0382` prints the long official explanation of any code; the index is at <https://doc.rust-lang.org/error_codes/>.

Errors are grouped by theme: ownership and borrowing, lifetimes, types and traits, names and visibility, patterns and expressions, functions and async. The fixed programs are compiled into an `out/` directory:

```console
$ mkdir -p out
```

### 15.1 Ownership and borrowing

#### E0382: use of moved value / borrow of moved value

A non-`Copy` value was moved (into a function, another variable, a closure, or a `for` loop) and then used again.

```rust
// file: errors/e0382.rs
// ❌ does not compile
fn consume(v: Vec<i32>) -> usize {
    v.len()
}

fn main() {
    let v = vec![1, 2, 3];
    let n = consume(v);
    println!("{n} {v:?}");
}
```

```console
$ rustc --edition 2024 errors/e0382.rs
error[E0382]: borrow of moved value: `v`
  --> errors/e0382.rs:10:20
   |
 8 |     let v = vec![1, 2, 3];
   |         - move occurs because `v` has type `Vec<i32>`, which does not implement the `Copy` trait
 9 |     let n = consume(v);
   |                     - value moved here
10 |     println!("{n} {v:?}");
   |                    ^ value borrowed here after move
   |
note: consider changing this parameter type in function `consume` to borrow instead if owning the value isn't necessary
  --> errors/e0382.rs:3:15
   |
 3 | fn consume(v: Vec<i32>) -> usize {
   |    -------    ^^^^^^^^ this parameter takes ownership of the value
   |    |
   |    in this function
help: consider cloning the value if the performance cost is acceptable
   |
 9 |     let n = consume(v.clone());
   |                      ++++++++

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0382`.
```

The fix:

```rust
// file: errors/e0382_fix.rs
fn inspect(v: &[i32]) -> usize {
    v.len()
}

fn main() {
    let v = vec![1, 2, 3];
    let n = inspect(&v); // 1. borrow instead of moving
    let copy = v.clone(); // 2. or clone when two owners are really needed
    println!("{n} {v:?} {copy:?}");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0382_fix.rs && out/e0382_fix
3 [1, 2, 3] [1, 2, 3]
```

The message points at the move (`value moved here`) and the later use. Fixes, in order of preference: borrow (`&v`), restructure so the use happens before the move, clone (explicit cost), or use `Rc`/`Arc` for shared ownership. A frequent variant is `for x in v` (moves `v`); iterate over `&v` instead. The `help:` lines suggest exactly these fixes.

#### E0499: cannot borrow as mutable more than once at a time

Two `&mut` borrows of the same value are alive at the same time.

```rust
// file: errors/e0499.rs
// ❌ does not compile
fn main() {
    let mut scores = vec![10, 20, 30];
    let a = &mut scores[0];
    let b = &mut scores[1];
    std::mem::swap(a, b);
    println!("{scores:?}");
}
```

```console
$ rustc --edition 2024 errors/e0499.rs
error[E0499]: cannot borrow `scores` as mutable more than once at a time
 --> errors/e0499.rs:6:18
  |
5 |     let a = &mut scores[0];
  |                  ------ first mutable borrow occurs here
6 |     let b = &mut scores[1];
  |                  ^^^^^^ second mutable borrow occurs here
7 |     std::mem::swap(a, b);
  |                    - first borrow later used here
  |
  = help: use `.split_at_mut(position)` to obtain two mutable non-overlapping sub-slices

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0499`.
```

The fix:

```rust
// file: errors/e0499_fix.rs
fn main() {
    let mut scores = vec![10, 20, 30];
    scores.swap(0, 1); // an API designed for it
    let (left, right) = scores.split_at_mut(1); // or split the borrow
    std::mem::swap(&mut left[0], &mut right[0]);
    println!("{scores:?}");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0499_fix.rs && out/e0499_fix
[10, 20, 30]
```

Indexing borrows the *whole* vector, so the compiler cannot tell that `scores[0]` and `scores[1]` are different elements. Use `swap`, `split_at_mut`, `get_disjoint_mut` (stable since 1.86), iterators (`iter_mut`), or end the first borrow before taking the second. With struct fields, borrowing two *different fields* mutably is fine: the borrow checker tracks fields separately.

#### E0502: cannot borrow as mutable because it is also borrowed as immutable

A shared borrow is still in use when a mutable borrow is taken (or the reverse).

```rust
// file: errors/e0502.rs
// ❌ does not compile
fn main() {
    let mut names = vec![String::from("ada")];
    let first = &names[0];
    names.push(String::from("bob"));
    println!("{first}");
}
```

```console
$ rustc --edition 2024 errors/e0502.rs
error[E0502]: cannot borrow `names` as mutable because it is also borrowed as immutable
 --> errors/e0502.rs:6:5
  |
5 |     let first = &names[0];
  |                  ----- immutable borrow occurs here
6 |     names.push(String::from("bob"));
  |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ mutable borrow occurs here
7 |     println!("{first}");
  |                ----- immutable borrow later used here

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0502`.
```

The fix:

```rust
// file: errors/e0502_fix.rs
fn main() {
    let mut names = vec![String::from("ada")];
    let first = names[0].clone(); // own a copy, so no borrow is alive
    names.push(String::from("bob"));
    println!("{first} {}", names.len());
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0502_fix.rs && out/e0502_fix
ada 2
```

This is the error that prevents iterator invalidation: `push` may reallocate the vector, which would leave `first` dangling. Fixes: use the reference before mutating, copy or clone the value out, or keep an index instead of a reference. Thanks to non-lexical lifetimes, a borrow ends at its *last use*, not at the end of the scope, so often moving one line is enough.

#### E0505: cannot move out of a value because it is borrowed

A value is moved while a reference to it is still alive.

```rust
// file: errors/e0505.rs
// ❌ does not compile
fn main() {
    let s = String::from("hello");
    let r = &s;
    let moved = s;
    println!("{r} {moved}");
}
```

```console
$ rustc --edition 2024 errors/e0505.rs
error[E0505]: cannot move out of `s` because it is borrowed
 --> errors/e0505.rs:6:17
  |
4 |     let s = String::from("hello");
  |         - binding `s` declared here
5 |     let r = &s;
  |             -- borrow of `s` occurs here
6 |     let moved = s;
  |                 ^ move out of `s` occurs here
7 |     println!("{r} {moved}");
  |                - borrow later used here
  |
help: consider cloning the value if the performance cost is acceptable
  |
5 |     let r = &s.clone();
  |               ++++++++

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0505`.
```

The fix:

```rust
// file: errors/e0505_fix.rs
fn main() {
    let s = String::from("hello");
    let r = &s;
    println!("{r}"); // last use of the borrow
    let moved = s; // now the move is fine
    println!("{moved}");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0505_fix.rs && out/e0505_fix
hello
hello
```

Finish using the reference before the move, clone, or restructure so that the borrower owns the data.

#### E0506: cannot assign to a value because it is borrowed

A value is overwritten while a reference to it is still alive.

```rust
// file: errors/e0506.rs
// ❌ does not compile
fn main() {
    let mut total = 10;
    let r = &total;
    total = 20;
    println!("{r} {total}");
}
```

```console
$ rustc --edition 2024 errors/e0506.rs
error[E0506]: cannot assign to `total` because it is borrowed
 --> errors/e0506.rs:6:5
  |
5 |     let r = &total;
  |             ------ `total` is borrowed here
6 |     total = 20;
  |     ^^^^^^^^^^ `total` is assigned to here but it was already borrowed
7 |     println!("{r} {total}");
  |                - borrow later used here

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0506`.
```

The fix:

```rust
// file: errors/e0506_fix.rs
fn main() {
    let mut total = 10;
    let before = total; // copy the old value (i32 is Copy)
    total = 20;
    println!("{before} {total}");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0506_fix.rs && out/e0506_fix
10 20
```

Same principle as E0502: the reference must not observe the change. Copy the old value if you need it.

#### E0507: cannot move out of a borrow

You tried to take ownership of something you only have a reference to: a field behind `&self`, an element of a borrowed `Vec`, or the content of an `Option` behind a reference. (Older compilers called this "cannot move out of borrowed content".)

```rust
// file: errors/e0507.rs
// ❌ does not compile
struct Config {
    name: String,
    tags: Option<Vec<String>>,
}

fn take_name(c: &Config) -> String {
    c.name
}

fn main() {
    let c = Config { name: "a".into(), tags: None };
    println!("{}", take_name(&c));
}
```

```console
$ rustc --edition 2024 errors/e0507.rs
error[E0507]: cannot move out of `c.name` which is behind a shared reference
 --> errors/e0507.rs:9:5
  |
9 |     c.name
  |     ^^^^^^ move occurs because `c.name` has type `String`, which does not implement the `Copy` trait
  |
help: consider cloning the value if the performance cost is acceptable
  |
9 |     c.name.clone()
  |           ++++++++

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0507`.
```

The fix:

```rust
// file: errors/e0507_fix.rs
struct Config {
    name: String,
    tags: Option<Vec<String>>,
}

fn name_ref(c: &Config) -> &str {
    &c.name // 1. return a reference
}

fn name_owned(c: &Config) -> String {
    c.name.clone() // 2. clone
}

fn take_tags(c: &mut Config) -> Option<Vec<String>> {
    c.tags.take() // 3. with &mut: take()/mem::take/mem::replace leave something behind
}

fn main() {
    let mut c = Config { name: "a".into(), tags: Some(vec!["x".into()]) };
    println!("{} {}", name_ref(&c), name_owned(&c));
    let tags = take_tags(&mut c);
    println!("{tags:?} {:?}", c.tags);
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0507_fix.rs && out/e0507_fix
a a
Some(["x"]) None
```

With `&mut` access, `Option::take`, `std::mem::take` and `std::mem::replace` move the value out and leave a valid one behind. With a `&T` only, borrow or clone. In a `match` on a reference, bind by reference (`Some(ref x)` or just match on `&opt` / `opt.as_ref()`).

#### E0515: cannot return reference to local variable

A function returns a reference to data that is dropped when the function returns.

```rust
// file: errors/e0515.rs
// ❌ does not compile
fn greeting(name: &str) -> &str {
    let s = format!("hello {name}");
    &s
}

fn main() {
    println!("{}", greeting("ada"));
}
```

```console
$ rustc --edition 2024 errors/e0515.rs
error[E0515]: cannot return reference to local variable `s`
 --> errors/e0515.rs:5:5
  |
5 |     &s
  |     ^^ returns a reference to data owned by the current function

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0515`.
```

The fix:

```rust
// file: errors/e0515_fix.rs
fn greeting(name: &str) -> String {
    format!("hello {name}") // return the owned value
}

fn main() {
    println!("{}", greeting("ada"));
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0515_fix.rs && out/e0515_fix
hello ada
```

The local `String` is freed at the end of the function, so the reference would dangle. Return the owned value. This is also the error you get when returning `.as_str()` or `.iter()` of a local. If you want to avoid the allocation when nothing changes, return `Cow<'_, str>`.

#### E0597: borrowed value does not live long enough

A reference outlives the value it points to.

```rust
// file: errors/e0597.rs
// ❌ does not compile
fn main() {
    let r;
    {
        let x = 5;
        r = &x;
    }
    println!("{r}");
}
```

```console
$ rustc --edition 2024 errors/e0597.rs
error[E0597]: `x` does not live long enough
 --> errors/e0597.rs:7:13
  |
6 |         let x = 5;
  |             - binding `x` declared here
7 |         r = &x;
  |             ^^ borrowed value does not live long enough
8 |     }
  |     - `x` dropped here while still borrowed
9 |     println!("{r}");
  |                - borrow later used here

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0597`.
```

The fix:

```rust
// file: errors/e0597_fix.rs
fn main() {
    let x = 5; // the owner lives as long as the reference
    let r = &x;
    println!("{r}");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0597_fix.rs && out/e0597_fix
5
```

Move the owner to an outer scope, or store an owned value instead of a reference. Variants: pushing `&local` into a longer-lived `Vec`, or storing a reference into a struct that outlives the data.

#### E0716: temporary value dropped while borrowed

A reference points into a temporary that is destroyed at the end of the statement.

```rust
// file: errors/e0716.rs
// ❌ does not compile
fn main() {
    let trimmed = String::from("  hi  ").trim();
    println!("[{trimmed}]");
}
```

```console
$ rustc --edition 2024 errors/e0716.rs
error[E0716]: temporary value dropped while borrowed
 --> errors/e0716.rs:4:19
  |
4 |     let trimmed = String::from("  hi  ").trim();
  |                   ^^^^^^^^^^^^^^^^^^^^^^       - temporary value is freed at the end of this statement
  |                   |
  |                   creates a temporary value which is freed while still in use
5 |     println!("[{trimmed}]");
  |                 ------- borrow later used here
  |
help: consider using a `let` binding to create a longer lived value
  |
4 ~     let binding = String::from("  hi  ");
5 ~     let trimmed = binding.trim();
  |

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0716`.
```

The fix:

```rust
// file: errors/e0716_fix.rs
fn main() {
    let owned = String::from("  hi  "); // give the temporary a name
    let trimmed = owned.trim();
    println!("[{trimmed}]");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0716_fix.rs && out/e0716_fix
[hi]
```

Temporaries live until the end of the enclosing statement (with some lifetime extension for `let x = &temp;`). Bind the temporary to a variable first. Common with `.lock().unwrap().get(..)`, `.to_string().as_str()`, `format!(..).as_str()`.

#### E0596: cannot borrow as mutable, as it is not declared as mutable

A mutating method is called on a variable (or through a `&` reference) that is not mutable.

```rust
// file: errors/e0596.rs
// ❌ does not compile
fn main() {
    let v = Vec::new();
    v.push(1);
    println!("{v:?}");
}
```

```console
$ rustc --edition 2024 errors/e0596.rs
error[E0596]: cannot borrow `v` as mutable, as it is not declared as mutable
 --> errors/e0596.rs:5:5
  |
5 |     v.push(1);
  |     ^ cannot borrow as mutable
  |
help: consider changing this to be mutable
  |
4 |     let mut v = Vec::new();
  |         +++

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0596`.
```

The fix:

```rust
// file: errors/e0596_fix.rs
fn main() {
    let mut v = Vec::new();
    v.push(1);
    println!("{v:?}");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0596_fix.rs && out/e0596_fix
[1]
```

Add `mut` to the binding, or take `&mut T` instead of `&T` in the function signature. Through an `Rc` or `Arc` you cannot get `&mut` at all: use `RefCell`/`Mutex` ([section 11](#11-interior-mutability-choosing-the-right-cell)).

#### E0384: cannot assign twice to immutable variable

A `let` binding without `mut` is assigned again.

```rust
// file: errors/e0384.rs
// ❌ does not compile
fn main() {
    let count = 0;
    for _ in 0..3 {
        count += 1;
    }
    println!("{count}");
}
```

```console
$ rustc --edition 2024 errors/e0384.rs
error[E0384]: cannot assign twice to immutable variable `count`
 --> errors/e0384.rs:6:9
  |
4 |     let count = 0;
  |         ----- first assignment to `count`
5 |     for _ in 0..3 {
6 |         count += 1;
  |         ^^^^^^^^^^ cannot assign twice to immutable variable
  |
help: consider making this binding mutable
  |
4 |     let mut count = 0;
  |         +++

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0384`.
```

The fix:

```rust
// file: errors/e0384_fix.rs
fn main() {
    let mut count = 0;
    for _ in 0..3 {
        count += 1;
    }
    let count = count * 10; // or shadow with a new binding when the value changes meaning
    println!("{count}");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0384_fix.rs && out/e0384_fix
30
```

Add `mut`, or shadow (`let x = ...;` again) when you transform a value step by step. Function parameters are immutable bindings too: `fn f(mut x: i32)`.

#### E0381: used binding is possibly-uninitialized

A variable is read on a path where it was never assigned.

```rust
// file: errors/e0381.rs
// ❌ does not compile
fn main() {
    let level: u8;
    if std::env::args().count() > 5 {
        level = 3;
    }
    println!("{level}");
}
```

```console
$ rustc --edition 2024 errors/e0381.rs
error[E0381]: used binding `level` is possibly-uninitialized
 --> errors/e0381.rs:8:16
  |
4 |     let level: u8;
  |         ----- binding declared here but left uninitialized
5 |     if std::env::args().count() > 5 {
  |        ---------------------------- if this `if` condition is `false`, `level` is not initialized
6 |         level = 3;
7 |     }
  |      - an `else` arm might be missing here, initializing `level`
8 |     println!("{level}");
  |                ^^^^^ `level` used here but it is possibly-uninitialized
  |
  = note: when checking initialization, the compiler describes possible control-flow paths without evaluating whether branch conditions can actually have the values shown

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0381`.
```

The fix:

```rust
// file: errors/e0381_fix.rs
fn main() {
    let level: u8 = if std::env::args().count() > 5 { 3 } else { 1 };
    println!("{level}");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0381_fix.rs && out/e0381_fix
1
```

Rust has no default values for locals. Initialize on every path, preferably by making the assignment an expression (`if`/`match` returning a value).

#### E0373: closure may outlive the current function, but it borrows a local

A closure that may run later (a thread, a task, a returned closure) captures a local variable by reference.

```rust
// file: errors/e0373.rs
// ❌ does not compile
use std::thread;

fn main() {
    let name = String::from("worker");
    let handle = thread::spawn(|| println!("hello from {name}"));
    handle.join().unwrap();
}
```

```console
$ rustc --edition 2024 errors/e0373.rs
error[E0373]: closure may outlive the current function, but it borrows `name`, which is owned by the current function
 --> errors/e0373.rs:7:32
  |
7 |     let handle = thread::spawn(|| println!("hello from {name}"));
  |                                ^^                       ---- `name` is borrowed here
  |                                |
  |                                may outlive borrowed value `name`
  |
note: function requires argument type to outlive `'static`
 --> errors/e0373.rs:7:18
  |
7 |     let handle = thread::spawn(|| println!("hello from {name}"));
  |                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
help: to force the closure to take ownership of `name` (and any other referenced variables), use the `move` keyword
  |
7 |     let handle = thread::spawn(move || println!("hello from {name}"));
  |                                ++++

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0373`.
```

The fix:

```rust
// file: errors/e0373_fix.rs
use std::thread;

fn main() {
    let name = String::from("worker");
    let handle = thread::spawn(move || println!("hello from {name}")); // move ownership in
    handle.join().unwrap();

    // Or borrow with scoped threads, which are guaranteed to end before the scope
    let data = vec![1, 2, 3];
    thread::scope(|s| {
        s.spawn(|| println!("sum {}", data.iter().sum::<i32>()));
    });
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0373_fix.rs && out/e0373_fix
hello from worker
sum 6
```

Add `move` (clone first if you still need the value afterwards: `let name2 = name.clone();`), or use `std::thread::scope` to borrow safely. With `tokio::spawn` the same rule applies, and the fix is `async move` plus `Arc` for shared data.

### 15.2 Lifetimes

#### E0106: missing lifetime specifier

A function returns a reference, but its parameters do not tell the compiler which input it borrows from (or a struct field is a reference without a lifetime).

```rust
// file: errors/e0106.rs
// ❌ does not compile
fn longest(a: &str, b: &str) -> &str {
    if a.len() >= b.len() { a } else { b }
}

struct Excerpt {
    part: &str,
}

fn main() {
    let e = Excerpt { part: longest("ab", "c") };
    println!("{}", e.part);
}
```

```console
$ rustc --edition 2024 errors/e0106.rs
error[E0106]: missing lifetime specifier
 --> errors/e0106.rs:3:33
  |
3 | fn longest(a: &str, b: &str) -> &str {
  |               ----     ----     ^ expected named lifetime parameter
  |
  = help: this function's return type contains a borrowed value, but the signature does not say whether it is borrowed from `a` or `b`
help: consider introducing a named lifetime parameter
  |
3 | fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
  |           ++++     ++          ++          ++

error[E0106]: missing lifetime specifier
 --> errors/e0106.rs:8:11
  |
8 |     part: &str,
  |           ^ expected named lifetime parameter
  |
help: consider introducing a named lifetime parameter
  |
7 ~ struct Excerpt<'a> {
8 ~     part: &'a str,
  |

error: aborting due to 2 previous errors

For more information about this error, try `rustc --explain E0106`.
```

The fix:

```rust
// file: errors/e0106_fix.rs
fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}

struct Excerpt<'a> {
    part: &'a str,
}

// Or avoid the question entirely by owning the data
struct OwnedExcerpt {
    part: String,
}

fn main() {
    let e = Excerpt { part: longest("ab", "c") };
    let o = OwnedExcerpt { part: e.part.to_string() };
    println!("{} {}", e.part, o.part);
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0106_fix.rs && out/e0106_fix
ab ab
```

The elision rules ([guide 02](02-traits-generics-lifetimes.md)) cover one input reference or `&self`; with two input references you must say which one the output borrows from. For structs, consider whether the struct should own the data (`String`) instead: references in structs are for short-lived views.

#### "lifetime may not live long enough"

A reference with a shorter lifetime is returned or stored where a longer one is required. This error has no code; it comes from the borrow checker's region analysis.

```rust
// file: errors/lifetime.rs
// ❌ does not compile
struct Parser<'a> {
    input: &'a str,
}

impl<'a> Parser<'a> {
    fn first_word<'b>(&'b self) -> &'a str {
        let s: &'b str = &self.input[..];
        s.split(' ').next().unwrap_or("")
    }
}

fn main() {
    let p = Parser { input: "hello world" };
    println!("{}", p.first_word());
}
```

```console
$ rustc --edition 2024 errors/lifetime.rs
error: lifetime may not live long enough
  --> errors/lifetime.rs:10:9
   |
 7 | impl<'a> Parser<'a> {
   |      -- lifetime `'a` defined here
 8 |     fn first_word<'b>(&'b self) -> &'a str {
   |                   -- lifetime `'b` defined here
 9 |         let s: &'b str = &self.input[..];
10 |         s.split(' ').next().unwrap_or("")
   |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ method was supposed to return data with lifetime `'a` but it is returning data with lifetime `'b`
   |
   = help: consider adding the following bound: `'b: 'a`

error: aborting due to 1 previous error
```

The fix:

```rust
// file: errors/lifetime_fix.rs
struct Parser<'a> {
    input: &'a str,
}

impl<'a> Parser<'a> {
    // Borrow from the data the parser points to ('a), not from the parser itself
    fn first_word(&self) -> &'a str {
        self.input.split(' ').next().unwrap_or("")
    }
}

fn main() {
    let word;
    {
        let p = Parser { input: "hello world" };
        word = p.first_word(); // outlives p: fine, it borrows the string literal
    }
    println!("{word}");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/lifetime_fix.rs && out/lifetime_fix
hello
```

Read the message as "you promised `'a`, but this value only lives for `'b`". Either change the signature to promise less (return `&'b str`), or produce a value that really lives for `'a` (here: slice `self.input`, which has lifetime `'a`, instead of a reborrow through `&'b self`). In closures and `impl Trait` returns, the same message often means a missing `move` or a missing `+ 'a` bound.

#### E0310: the parameter type may not live long enough

A generic type is stored somewhere that requires `'static` (a `Box<dyn Trait>` without a lifetime, a thread, a `tokio::spawn`), but the type could contain short-lived references.

```rust
// file: errors/e0310.rs
// ❌ does not compile
use std::fmt::Debug;

fn boxed<T: Debug>(value: T) -> Box<dyn Debug> {
    Box::new(value)
}

fn main() {
    println!("{:?}", boxed(5));
}
```

```console
$ rustc --edition 2024 errors/e0310.rs
error[E0310]: the parameter type `T` may not live long enough
 --> errors/e0310.rs:6:5
  |
5 | fn boxed<T: Debug>(value: T) -> Box<dyn Debug> {
  |                                     --------- this `dyn Trait` has an implicit `'static` lifetime bound
6 |     Box::new(value)
  |     ^^^^^^^^^^^^^^^
  |     |
  |     the parameter type `T` must be valid for the static lifetime...
  |     ...so that the type `T` will meet its required lifetime bounds
  |
help: consider adding an explicit lifetime bound
  |
5 | fn boxed<T: Debug + 'static>(value: T) -> Box<dyn Debug> {
  |                   +++++++++

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0310`.
```

The fix:

```rust
// file: errors/e0310_fix.rs
use std::fmt::Debug;

// Either require 'static (no borrowed data inside T)...
fn boxed<T: Debug + 'static>(value: T) -> Box<dyn Debug> {
    Box::new(value)
}

// ...or carry the lifetime through
fn boxed_borrowing<'a, T: Debug + 'a>(value: T) -> Box<dyn Debug + 'a> {
    Box::new(value)
}

fn main() {
    let local = String::from("x");
    println!("{:?} {:?}", boxed(5), boxed_borrowing(&local));
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0310_fix.rs && out/e0310_fix
5 "x"
```

`Box<dyn Trait>` means `Box<dyn Trait + 'static>`. Add the `'static` bound the compiler suggests, or make the trait object's lifetime explicit. `T: 'static` does not mean "lives forever"; it means "contains no non-static references" (`String` and `i32` qualify).

### 15.3 Types and traits

#### E0308: mismatched types

The most common error of all: an expression has a different type from what the context expects.

```rust
// file: errors/e0308.rs
// ❌ does not compile
fn half(n: i64) -> i64 {
    n / 2;
}

fn main() {
    let small: i32 = 7;
    let big: i64 = half(small);
    let name = String::from("x");
    let s: &str = name;
    println!("{big} {s}");
}
```

```console
$ rustc --edition 2024 errors/e0308.rs
error[E0308]: mismatched types
 --> errors/e0308.rs:3:20
  |
3 | fn half(n: i64) -> i64 {
  |    ----            ^^^ expected `i64`, found `()`
  |    |
  |    implicitly returns `()` as its body has no tail or `return` expression
4 |     n / 2;
  |          - help: remove this semicolon to return this value

error[E0308]: mismatched types
 --> errors/e0308.rs:9:25
  |
9 |     let big: i64 = half(small);
  |                    ---- ^^^^^ expected `i64`, found `i32`
  |                    |
  |                    arguments to this function are incorrect
  |
note: function defined here
 --> errors/e0308.rs:3:4
  |
3 | fn half(n: i64) -> i64 {
  |    ^^^^ ------
help: you can convert an `i32` to an `i64`
  |
9 |     let big: i64 = half(small.into());
  |                              +++++++

error[E0308]: mismatched types
  --> errors/e0308.rs:11:19
   |
11 |     let s: &str = name;
   |            ----   ^^^^ expected `&str`, found `String`
   |            |
   |            expected due to this
   |
help: consider borrowing here
   |
11 |     let s: &str = &name;
   |                   +

error: aborting due to 3 previous errors

For more information about this error, try `rustc --explain E0308`.
```

The fix:

```rust
// file: errors/e0308_fix.rs
fn half(n: i64) -> i64 {
    n / 2 // no semicolon: the last expression is the return value
}

fn main() {
    let small: i32 = 7;
    let big: i64 = half(i64::from(small)); // explicit widening conversion
    let name = String::from("x");
    let s: &str = &name; // borrow: &String coerces to &str
    println!("{big} {s}");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0308_fix.rs && out/e0308_fix
3 x
```

Read the `expected X, found Y` pair. Usual causes: a trailing `;` that turns the return value into `()`, numeric types that do not convert implicitly (use `From`/`try_from`/`as`), `String` versus `&str` (borrow with `&`), `Option<T>` versus `T` (handle the `None`), and `if`/`match` arms of different types.

#### E0277: the trait bound is not satisfied

A type is used where a trait is required, and the type does not implement it: printing without `Debug`, a map key without `Hash`, `?` in a function that does not return `Result`, a `!Send` value in a thread.

```rust
// file: errors/e0277.rs
// ❌ does not compile
use std::collections::HashMap;

struct Key(String);

fn main() {
    let mut map = HashMap::new();
    map.insert(Key("a".into()), 1);
    let n: i32 = "5".parse()?;
    println!("{n}");
}
```

```console
$ rustc --edition 2024 errors/e0277.rs
error[E0277]: the trait bound `Key: Eq` is not satisfied
    --> errors/e0277.rs:9:9
     |
   9 |     map.insert(Key("a".into()), 1);
     |         ^^^^^^ --------------- `Key` doesn't satisfy the trait bound
     |         |
     |         the trait `Eq` is not implemented for `Key`
     |
note: required by a bound in `HashMap::<K, V, S, A>::insert`
    --> <any>/library/std/src/collections/hash/map.rs:891:8
     |
 889 | impl<K, V, S, A> HashMap<K, V, S, A>
 890 | where
 891 |     K: Eq + Hash,
     |        ^^ required by this bound in `HashMap::<K, V, S, A>::insert`
...
1332 |     pub fn insert(&mut self, k: K, v: V) -> Option<V> {
     |
help: consider annotating `Key` with `#[derive(Eq)]`
     |
   5 + #[derive(Eq)]
   6 | struct Key(String);
     |

error[E0277]: the trait bound `Key: Hash` is not satisfied
    --> errors/e0277.rs:9:9
     |
   9 |     map.insert(Key("a".into()), 1);
     |         ^^^^^^ --------------- `Key` doesn't satisfy the trait bound
     |         |
     |         the trait `Hash` is not implemented for `Key`
     |
note: required by a bound in `HashMap::<K, V, S, A>::insert`
    --> <any>/library/std/src/collections/hash/map.rs:891:13
     |
 889 | impl<K, V, S, A> HashMap<K, V, S, A>
 890 | where
 891 |     K: Eq + Hash,
     |             ^^^^ required by this bound in `HashMap::<K, V, S, A>::insert`
...
1332 |     pub fn insert(&mut self, k: K, v: V) -> Option<V> {
     |
help: consider annotating `Key` with `#[derive(Hash)]`
     |
   5 + #[derive(Hash)]
   6 | struct Key(String);
     |

error[E0277]: the `?` operator can only be used in a function that returns `Result` or `Option` (or another type that implements `FromResidual`)
  --> errors/e0277.rs:10:29
   |
 7 | fn main() {
   | --------- this function should return `Result` or `Option` to accept `?`
...
10 |     let n: i32 = "5".parse()?;
   |                             ^ cannot use the `?` operator in a function that returns `()`
   |
help: consider adding return type
   |
 7 ~ fn main() -> Result<(), Box<dyn std::error::Error>> {
 8 |     let mut map = HashMap::new();
...
11 |     println!("{n}");
12 +     Ok(())
   |

error: aborting due to 3 previous errors

For more information about this error, try `rustc --explain E0277`.
```

The fix:

```rust
// file: errors/e0277_fix.rs
use std::collections::HashMap;

#[derive(Debug, PartialEq, Eq, Hash)] // derive what the API needs
struct Key(String);

fn main() -> Result<(), std::num::ParseIntError> {
    // `?` needs a function returning Result (or Option)
    let mut map = HashMap::new();
    map.insert(Key("a".into()), 1);
    let n: i32 = "5".parse()?;
    println!("{n} {map:?}");
    Ok(())
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0277_fix.rs && out/e0277_fix
5 {Key("a"): 1}
```

The message names the missing trait and, in a `note: required by a bound in ...`, the API that requires it. Derive the trait, implement it, wrap the type in a newtype that implements it, or choose another API. For `?` in `main`, return `Result<(), E>` (or `anyhow::Result<()>`). For your own traits, `#[diagnostic::on_unimplemented]` lets you customize this message ([guide 02](02-traits-generics-lifetimes.md)).

#### E0369: binary operation cannot be applied to type

An operator (`+`, `==`, `<`...) is used on a type that does not implement the corresponding trait (`Add`, `PartialEq`, `PartialOrd`...).

```rust
// file: errors/e0369.rs
// ❌ does not compile
struct Money(i64);

fn main() {
    let a = Money(5);
    let b = Money(7);
    let c = a + b;
    println!("{}", a == b);
}
```

```console
$ rustc --edition 2024 errors/e0369.rs
error[E0369]: cannot add `Money` to `Money`
  --> errors/e0369.rs:8:15
   |
 8 |     let c = a + b;
   |             - ^ - Money
   |             |
   |             Money
   |
note: an implementation of `Add` might be missing for `Money`
  --> errors/e0369.rs:3:1
   |
 3 | struct Money(i64);
   | ^^^^^^^^^^^^ must implement `Add`
note: the trait `Add` must be implemented
  --> <any>/library/core/src/ops/arith.rs:76:1
   |
76 | pub const trait Add<Rhs = Self> {
   | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

error[E0369]: binary operation `==` cannot be applied to type `Money`
 --> errors/e0369.rs:9:22
  |
9 |     println!("{}", a == b);
  |                    - ^^ - Money
  |                    |
  |                    Money
  |
note: an implementation of `PartialEq` might be missing for `Money`
 --> errors/e0369.rs:3:1
  |
3 | struct Money(i64);
  | ^^^^^^^^^^^^ must implement `PartialEq`
help: consider annotating `Money` with `#[derive(PartialEq)]`
  |
3 + #[derive(PartialEq)]
4 | struct Money(i64);
  |

error: aborting due to 2 previous errors

For more information about this error, try `rustc --explain E0369`.
```

The fix:

```rust
// file: errors/e0369_fix.rs
use std::ops::Add;

#[derive(Debug, Clone, Copy, PartialEq)]
struct Money(i64);

impl Add for Money {
    type Output = Money;
    fn add(self, rhs: Money) -> Money {
        Money(self.0 + rhs.0)
    }
}

fn main() {
    let a = Money(5);
    let b = Money(7);
    println!("{:?} {}", a + b, a == b);
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0369_fix.rs && out/e0369_fix
Money(12) false
```

Derive `PartialEq`/`PartialOrd` for comparisons, implement `std::ops::Add` and friends for arithmetic. A frequent case is `String + String`: the `Add` impl is `String + &str`, so write `a + &b` or `format!("{a}{b}")`.

#### E0599: no method named `x` found

The method does not exist for this type, or it exists in a trait that is not in scope, or its trait bounds are not met.

```rust
// file: errors/e0599.rs
// ❌ does not compile
fn main() {
    let v = vec![3, 1, 2];
    let s: Vec<String> = v.iter().map(|n| n.to_string()).sorted().collect();
    let mut out = String::new();
    write!(out, "{s:?}").unwrap();
    println!("{out}");
}
```

```console
$ rustc --edition 2024 errors/e0599.rs
error[E0599]: no method named `sorted` found for struct `Map<I, F>` in the current scope
 --> errors/e0599.rs:5:58
  |
5 |     let s: Vec<String> = v.iter().map(|n| n.to_string()).sorted().collect();
  |                                                          ^^^^^^
  |
help: there is a method `is_sorted` with a similar name
  |
5 |     let s: Vec<String> = v.iter().map(|n| n.to_string()).is_sorted().collect();
  |                                                          +++

error[E0599]: cannot write into `String`
   --> errors/e0599.rs:7:12
    |
  7 |     write!(out, "{s:?}").unwrap();
    |            ^^^
    |
   ::: <any>/library/core/src/fmt/mod.rs:214:8
    |
214 |     fn write_fmt(&mut self, args: Arguments<'_>) -> Result {
    |        --------- the method is available for `String` here
    |
note: must implement `io::Write`, `fmt::Write`, or have a `write_fmt` method
   --> errors/e0599.rs:7:12
    |
  7 |     write!(out, "{s:?}").unwrap();
    |            ^^^
    = help: items from traits can only be used if the trait is in scope
help: trait `Write` which provides `write_fmt` is implemented but not in scope; perhaps you want to import it
    |
  3 + use std::fmt::Write;
    |

error: aborting due to 2 previous errors

For more information about this error, try `rustc --explain E0599`.
```

The fix:

```rust
// file: errors/e0599_fix.rs
use std::fmt::Write; // bring the trait that provides write! for String into scope

fn main() {
    let v = vec![3, 1, 2];
    let mut s: Vec<String> = v.iter().map(|n| n.to_string()).collect();
    s.sort(); // sorted() is from the itertools crate; std sorts in place
    let mut out = String::new();
    write!(out, "{s:?}").unwrap();
    println!("{out}");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0599_fix.rs && out/e0599_fix
["1", "2", "3"]
```

If the method comes from a trait, `use` the trait: the compiler usually suggests the exact `use` line in a `help:`. If the method exists only when a bound holds (for example `.clone()` on a `Vec<T>` where `T: !Clone`), the message says which bound is missing. Methods of extension traits like `Itertools::sorted` or `StreamExt::next` need both the crate and the `use`.

#### E0614: type cannot be dereferenced

The `*` operator is applied to something that is not a reference or smart pointer.

```rust
// file: errors/e0614.rs
// ❌ does not compile
fn main() {
    let total: u32 = 10;
    let doubled = *total * 2;
    println!("{doubled}");
}
```

```console
$ rustc --edition 2024 errors/e0614.rs
error[E0614]: type `u32` cannot be dereferenced
 --> errors/e0614.rs:5:19
  |
5 |     let doubled = *total * 2;
  |                   ^^^^^^ can't be dereferenced

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0614`.
```

The fix:

```rust
// file: errors/e0614_fix.rs
fn main() {
    let total: u32 = 10;
    let r = &total;
    let doubled = *r * 2; // dereference references and smart pointers only
    println!("{doubled} {}", total * 2);
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0614_fix.rs && out/e0614_fix
20 20
```

Often appears after a refactoring changed a parameter from `&u32` to `u32`, or inside closures where iterator adapters already gave you a value (`.copied()`, `into_iter()` on a `Vec`). Remove the `*`.

#### E0282: type annotations needed

The compiler cannot infer a type because nothing constrains it: `collect()`, `parse()`, `Default::default()`, an empty `Vec::new()` never used.

```rust
// file: errors/e0282.rs
// ❌ does not compile
fn main() {
    let items = Vec::new();
    println!("{}", items.len());
}
```

```console
$ rustc --edition 2024 errors/e0282.rs
error[E0282]: type annotations needed for `Vec<_>`
 --> errors/e0282.rs:4:9
  |
4 |     let items = Vec::new();
  |         ^^^^^   ---------- type must be known at this point
  |
help: consider giving `items` an explicit type, where the type for type parameter `T` is specified
  |
4 |     let items: Vec<T> = Vec::new();
  |              ++++++++

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0282`.
```

The fix:

```rust
// file: errors/e0282_fix.rs
fn main() {
    let items: Vec<String> = Vec::new(); // or Vec::<String>::new()
    println!("{}", items.len());
    // Annotate the variable...
    let numbers: Vec<i32> = "1 2 3".split(' ').map(|s| s.parse().unwrap()).collect();
    // ...or use the turbofish on the method
    let other = "4 5".split(' ').map(|s| s.parse::<i64>().unwrap()).collect::<Vec<_>>();
    println!("{numbers:?} {other:?}");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0282_fix.rs && out/e0282_fix
0
[1, 2, 3] [4, 5]
```

An unused empty collection gives inference nothing to work with. The other classic is `let numbers = text.split(' ').map(|s| s.parse().unwrap()).collect();`, which the 1.100 compiler reports as E0284 ("cannot satisfy `<_ as FromStr>::Err == _`"): same problem, same fix. Give the type at one place and inference fills in the rest: a `let x: Vec<_>` annotation, a turbofish (`collect::<Vec<_>>()`, `parse::<u16>()`), or a function signature that uses the value.

#### E0283: type annotations needed (multiple implementations)

Inference knows *some* constraints, but several types satisfy them and the compiler will not pick one.

```rust
// file: errors/e0283.rs
// ❌ does not compile
fn main() {
    let total = [1u32, 2, 3].iter().sum();
    let value = "42".parse().unwrap();
    println!("{total} {}", value);
}
```

```console
$ rustc --edition 2024 errors/e0283.rs
error[E0283]: type annotations needed
    --> errors/e0283.rs:4:9
     |
   4 |     let total = [1u32, 2, 3].iter().sum();
     |         ^^^^^                       --- type must be known at this point
     |
     = note: the type must implement `Sum<&u32>`
     = help: the following types implement trait `Sum<A>`:
               `Duration` implements `Sum<&'a Duration>`
               `Duration` implements `Sum`
               `Option<T>` implements `Sum<Option<U>>`
               `Result<T, E>` implements `Sum<Result<U, E>>`
               `Saturating<u128>` implements `Sum<&'a Saturating<u128>>`
               `Saturating<u128>` implements `Sum`
               `Saturating<u16>` implements `Sum<&'a Saturating<u16>>`
               `Saturating<u16>` implements `Sum`
             and 88 others
note: required by a bound in `std::iter::Iterator::sum`
    --> <any>/library/core/src/iter/traits/iterator.rs:3678:12
     |
  42 | pub const trait Iterator {
...
3675 |     fn sum<S>(self) -> S
...
3678 |         S: [const] Sum<Self::Item>,
     |            ^^^^^^^^^^^^^^^^^^^^^^^ required by this bound in `Iterator::sum`
help: consider giving `total` an explicit type
     |
   4 |     let total: /* Type */ = [1u32, 2, 3].iter().sum();
     |              ++++++++++++

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0283`.
```

The fix:

```rust
// file: errors/e0283_fix.rs
fn main() {
    let total: u32 = [1u32, 2, 3].iter().sum(); // Sum can produce many types
    let value: u8 = "42".parse().unwrap(); // FromStr is implemented by many types
    println!("{total} {value}");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0283_fix.rs && out/e0283_fix
6 42
```

Same remedy as E0282: annotate the result type. The difference is that here the compiler lists candidate impls, because a trait (`Sum`, `FromStr`, `Into`, `Default`) has many implementations.

#### E0038: the trait is not dyn compatible

A trait is used as `dyn Trait`, but it has a method that cannot work through a vtable: a generic method, a method returning `Self`, or a method without a receiver. (This used to be called "object safety".)

```rust
// file: errors/e0038.rs
// ❌ does not compile
trait Shape {
    fn area(&self) -> f64;
    fn scaled(&self, factor: f64) -> Self;
    fn describe<W: std::fmt::Write>(&self, out: &mut W);
}

struct Square(f64);

fn main() {
    let shapes: Vec<Box<dyn Shape>> = Vec::new();
    println!("{}", shapes.len());
}
```

```console
$ rustc --edition 2024 errors/e0038.rs
error[E0038]: the trait `Shape` is not dyn compatible
  --> errors/e0038.rs:12:29
   |
12 |     let shapes: Vec<Box<dyn Shape>> = Vec::new();
   |                             ^^^^^ `Shape` is not dyn compatible
   |
note: for a trait to be dyn compatible it needs to allow building a vtable
      for more information, visit <https://doc.rust-lang.org/reference/items/traits.html#dyn-compatibility>
  --> errors/e0038.rs:5:38
   |
 3 | trait Shape {
   |       ----- this trait is not dyn compatible...
 4 |     fn area(&self) -> f64;
 5 |     fn scaled(&self, factor: f64) -> Self;
   |                                      ^^^^ ...because method `scaled` references the `Self` type in its return type
 6 |     fn describe<W: std::fmt::Write>(&self, out: &mut W);
   |        ^^^^^^^^ ...because method `describe` has generic type parameters
   = help: consider moving `scaled` to another trait
   = help: consider moving `describe` to another trait

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0038`.
```

The fix:

```rust
// file: errors/e0038_fix.rs
trait Shape {
    fn area(&self) -> f64;
    // Exclude non-dyn-compatible methods from the vtable with `where Self: Sized`
    fn scaled(&self, factor: f64) -> Self
    where
        Self: Sized;
    // Or make the method dyn-compatible: &mut dyn instead of a generic parameter
    fn describe(&self, out: &mut dyn std::fmt::Write);
}

struct Square(f64);

impl Shape for Square {
    fn area(&self) -> f64 {
        self.0 * self.0
    }
    fn scaled(&self, f: f64) -> Self {
        Square(self.0 * f)
    }
    fn describe(&self, out: &mut dyn std::fmt::Write) {
        write!(out, "square {}", self.0).unwrap();
    }
}

fn main() {
    let shapes: Vec<Box<dyn Shape>> = vec![Box::new(Square(2.0)), Box::new(Square(1.0).scaled(3.0))];
    let mut s = String::new();
    shapes[1].describe(&mut s);
    println!("{} {s}", shapes.iter().map(|x| x.area()).sum::<f64>());
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0038_fix.rs && out/e0038_fix
13 square 3
```

Fixes: add `where Self: Sized` to the offending methods (they become unavailable on `dyn Trait` but the rest works), replace generic parameters with `&dyn` or `Box<dyn>`, or use an `enum` instead of a trait object. `async fn` in traits also makes a trait non-dyn-compatible; see [guide 05](05-concurrency-and-async.md).

#### E0117: only traits defined in the current crate can be implemented for types defined outside of the crate

The **orphan rule**: `impl ForeignTrait for ForeignType` is forbidden, so that two crates can never provide conflicting impls.

```rust
// file: errors/e0117.rs
// ❌ does not compile
use std::fmt;

impl fmt::Display for Vec<u8> {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "{} bytes", self.len())
    }
}

fn main() {
    println!("{}", vec![1u8, 2]);
}
```

```console
$ rustc --edition 2024 errors/e0117.rs
error[E0117]: only traits defined in the current crate can be implemented for types defined outside of the crate
 --> errors/e0117.rs:5:1
  |
5 | impl fmt::Display for Vec<u8> {
  | ^^^^^^^^^^^^^^^^^^^^^^-------
  |                       |
  |                       `Vec` is not defined in the current crate
  |
  = note: impl doesn't have any local type before any uncovered type parameters
  = note: for more information see https://doc.rust-lang.org/reference/items/implementations.html#orphan-rules
  = note: define and implement a trait or new type instead

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0117`.
```

The fix:

```rust
// file: errors/e0117_fix.rs
use std::fmt;

struct Bytes(Vec<u8>); // a local newtype makes the impl legal

impl fmt::Display for Bytes {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "{} bytes", self.0.len())
    }
}

fn main() {
    println!("{}", Bytes(vec![1u8, 2]));
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0117_fix.rs && out/e0117_fix
2 bytes
```

Wrap the foreign type in a newtype ([section 2](#2-the-newtype-pattern)), or define a local trait (an extension trait, [section 9](#9-extension-traits)). A library that wants its types to work with Serde or another ecosystem trait must implement it itself, usually behind a Cargo feature; that is why C-COMMON-TRAITS matters.

#### E0119: conflicting implementations of trait

Two impls of the same trait could apply to the same type, often because a blanket impl (`impl<T: X> Trait for T`) overlaps with a specific one.

```rust
// file: errors/e0119.rs
// ❌ does not compile
trait Describe {
    fn describe(&self) -> String;
}

impl<T: std::fmt::Debug> Describe for T {
    fn describe(&self) -> String {
        format!("{self:?}")
    }
}

impl Describe for i32 {
    fn describe(&self) -> String {
        format!("the number {self}")
    }
}

fn main() {
    println!("{}", 5.describe());
}
```

```console
$ rustc --edition 2024 errors/e0119.rs
error[E0119]: conflicting implementations of trait `Describe` for type `i32`
  --> errors/e0119.rs:13:1
   |
 7 | impl<T: std::fmt::Debug> Describe for T {
   | --------------------------------------- first implementation here
...
13 | impl Describe for i32 {
   | ^^^^^^^^^^^^^^^^^^^^^ conflicting implementation for `i32`

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0119`.
```

The fix:

```rust
// file: errors/e0119_fix.rs
trait Describe {
    fn describe(&self) -> String;
}

// Implement for specific types only (or use a macro to stamp out many impls)
impl Describe for i32 {
    fn describe(&self) -> String {
        format!("the number {self}")
    }
}
impl Describe for &str {
    fn describe(&self) -> String {
        format!("the text {self:?}")
    }
}

fn main() {
    println!("{} / {}", 5.describe(), "hi".describe());
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0119_fix.rs && out/e0119_fix
the number 5 / the text "hi"
```

Stable Rust has no specialization, so a blanket impl and a specific impl cannot overlap. Choose one: a blanket impl for everything that has the bound, or individual impls (a declarative macro helps). Also appears when you derive a trait and implement it by hand at the same time (remove the derive), or with `From<T> for T` conflicts.

#### E0658: use of unstable library feature / feature is unstable

The code uses a feature that is only available on the nightly compiler behind a `#![feature(...)]` flag.

```rust
// file: errors/e0658.rs
// ❌ does not compile
fn main() {
    // `try` blocks are still unstable in Rust 1.100
    let total: Result<i32, std::num::ParseIntError> = try {
        let a: i32 = "1".parse()?;
        let b: i32 = "2".parse()?;
        a + b
    };
    println!("{total:?}");
}
```

```console
$ rustc --edition 2024 errors/e0658.rs
error[E0658]: `try` expression is experimental
 --> errors/e0658.rs:5:55
  |
5 |       let total: Result<i32, std::num::ParseIntError> = try {
  |  _______________________________________________________^
6 | |         let a: i32 = "1".parse()?;
7 | |         let b: i32 = "2".parse()?;
8 | |         a + b
9 | |     };
  | |_____^
  |
  = note: see issue #154391 <https://github.com/rust-lang/rust/issues/154391> for more information

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0658`.
```

The fix:

```rust
// file: errors/e0658_fix.rs
fn main() {
    // Stable alternative: a closure (or a small function) that returns Result and uses `?`
    let total = (|| -> Result<i32, std::num::ParseIntError> {
        let a: i32 = "1".parse()?;
        let b: i32 = "2".parse()?;
        Ok(a + b)
    })();
    println!("{total:?}");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0658_fix.rs && out/e0658_fix
Ok(3)
```

Find a stable alternative (the docs of the unstable item usually link to its tracking issue, which says whether it is close to stabilization), use a crate that provides it, or switch to nightly for that project with a `rust-toolchain.toml`. Also check your version: an API that is stable in a newer Rust gives this error on an older toolchain, which is what the `rust-version` field in `Cargo.toml` protects against ([guide 04](04-cargo-tooling-testing.md)).

### 15.4 Names, paths and visibility

#### E0425: cannot find value in this scope

A name is not defined where it is used: a typo, a variable defined in an inner scope, a missing `self.` in a method, or a function that is not imported.

```rust
// file: errors/e0425.rs
// ❌ does not compile
struct Counter {
    count: u32,
}

impl Counter {
    fn bump(&mut self) {
        count += 1;
    }
}

fn main() {
    let mut c = Counter { count: 0 };
    c.bump();
    println!("{}", c.cuont);
    println!("{totl}");
}
```

```console
$ rustc --edition 2024 errors/e0425.rs
error[E0425]: cannot find value `count` in this scope
 --> errors/e0425.rs:9:9
  |
9 |         count += 1;
  |         ^^^^^
  |
help: you might have meant to use the available field
  |
9 |         self.count += 1;
  |         +++++

error[E0425]: cannot find value `totl` in this scope
  --> errors/e0425.rs:17:16
   |
17 |     println!("{totl}");
   |                ^^^^ not found in this scope

error[E0609]: no field `cuont` on type `Counter`
  --> errors/e0425.rs:16:22
   |
16 |     println!("{}", c.cuont);
   |                      ^^^^^ unknown field
   |
help: a field with a similar name exists
   |
16 -     println!("{}", c.cuont);
16 +     println!("{}", c.count);
   |

error: aborting due to 3 previous errors

Some errors have detailed explanations: E0425, E0609.
For more information about an error, try `rustc --explain E0425`.
```

The fix:

```rust
// file: errors/e0425_fix.rs
struct Counter {
    count: u32,
}

impl Counter {
    fn bump(&mut self) {
        self.count += 1; // fields are always accessed through self
    }
}

fn main() {
    let mut c = Counter { count: 0 };
    c.bump();
    let total = c.count;
    println!("{} {total}", c.count);
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0425_fix.rs && out/e0425_fix
1 1
```

The compiler suggests similar names (`help: a local variable with a similar name exists`) and tells you when a field needs `self.`. Notice that the program had three mistakes but only some are reported together: the field typo `c.cuont` is a different error (E0609) that rustc reports in a later phase, after the name errors are fixed.

#### E0433: failed to resolve: use of undeclared type or module

A path (`HashMap::new()`, `fs::read`) uses a name that was never imported or does not exist.

```rust
// file: errors/e0433.rs
// ❌ does not compile
fn main() {
    let mut m = HashMap::new();
    m.insert(1, 2);
    let text = fs::read_to_string("Cargo.toml");
    println!("{m:?} {}", text.is_ok());
}
```

```console
$ rustc --edition 2024 errors/e0433.rs
error[E0433]: cannot find type `HashMap` in this scope
 --> errors/e0433.rs:4:17
  |
4 |     let mut m = HashMap::new();
  |                 ^^^^^^^ use of undeclared type `HashMap`
  |
help: consider importing this struct
  |
3 + use std::collections::HashMap;
  |

error[E0433]: cannot find module or crate `fs` in this scope
 --> errors/e0433.rs:6:16
  |
6 |     let text = fs::read_to_string("Cargo.toml");
  |                ^^ use of unresolved module or unlinked crate `fs`
  |
  = help: you might be missing a crate named `fs`
help: consider importing this module
  |
3 + use std::fs;
  |

error: aborting due to 2 previous errors

For more information about this error, try `rustc --explain E0433`.
```

The fix:

```rust
// file: errors/e0433_fix.rs
use std::collections::HashMap;
use std::fs;

fn main() {
    let mut m = HashMap::new();
    m.insert(1, 2);
    let text = fs::read_to_string("Cargo.toml");
    println!("{m:?} {}", text.is_ok());
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0433_fix.rs && out/e0433_fix
{1: 2} false
```

Add the `use` the compiler suggests. For an external crate, add it to `Cargo.toml` first (`cargo add name`); remember that a crate name with a dash is used with an underscore in code (`serde-json` does not exist, but `tokio-util` is `tokio_util`).

#### E0412, now reported as E0425: cannot find type in this scope

A type name is not defined or not imported: a typo, a missing `use`, or a generic parameter that was not declared. Older compilers used the code E0412 for types; current ones report E0425 for values and types alike (`rustc --explain E0412` says the code is no longer emitted), so search for both when you read older answers online.

```rust
// file: errors/e0412.rs
// ❌ does not compile
fn largest(items: &[T]) -> Option<&T> {
    items.iter().max()
}

fn parse(s: &str) -> Result<Config, ParseError> {
    todo!()
}

fn main() {
    println!("{:?}", largest(&[1, 5, 3]));
}
```

```console
$ rustc --edition 2024 errors/e0412.rs
error[E0425]: cannot find type `T` in this scope
 --> errors/e0412.rs:3:21
  |
3 | fn largest(items: &[T]) -> Option<&T> {
  |                     ^ not found in this scope
  |
help: you might be missing a type parameter
  |
3 | fn largest<T>(items: &[T]) -> Option<&T> {
  |           +++

error[E0425]: cannot find type `T` in this scope
 --> errors/e0412.rs:3:36
  |
3 | fn largest(items: &[T]) -> Option<&T> {
  |                                    ^ not found in this scope
  |
help: you might be missing a type parameter
  |
3 | fn largest<T>(items: &[T]) -> Option<&T> {
  |           +++

error[E0425]: cannot find type `Config` in this scope
 --> errors/e0412.rs:7:29
  |
7 | fn parse(s: &str) -> Result<Config, ParseError> {
  |                             ^^^^^^ not found in this scope
  |
help: you might be missing a type parameter
  |
7 | fn parse<Config>(s: &str) -> Result<Config, ParseError> {
  |         ++++++++

error[E0425]: cannot find type `ParseError` in this scope
 --> errors/e0412.rs:7:37
  |
7 | fn parse(s: &str) -> Result<Config, ParseError> {
  |                                     ^^^^^^^^^^ not found in this scope
  |
help: consider importing this type alias
  |
3 + use std::string::ParseError;
  |

error: aborting due to 4 previous errors

For more information about this error, try `rustc --explain E0425`.
```

The fix:

```rust
// file: errors/e0412_fix.rs
// Declare the generic parameter (and its bound)
fn largest<T: Ord>(items: &[T]) -> Option<&T> {
    items.iter().max()
}

#[derive(Debug)]
struct Config;
#[derive(Debug)]
struct ParseError;

fn parse(_s: &str) -> Result<Config, ParseError> {
    Ok(Config)
}

fn main() {
    println!("{:?} {:?}", largest(&[1, 5, 3]), parse("x"));
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0412_fix.rs && out/e0412_fix
Some(5) Ok(Config)
```

For generics, the help line suggests adding `<T>` to the function. For types from other modules or crates, add the `use`.

#### E0432: unresolved import

A `use` path does not point to anything: wrong module path, missing crate, or an item that moved between versions.

```rust
// file: errors/e0432.rs
// ❌ does not compile
use std::collection::HashMap;
use crate::models::Order;

fn main() {
    let m: HashMap<u8, u8> = HashMap::new();
    println!("{}", m.len());
}
```

```console
$ rustc --edition 2024 errors/e0432.rs
error[E0432]: unresolved import `std::collection`
 --> errors/e0432.rs:3:10
  |
3 | use std::collection::HashMap;
  |          ^^^^^^^^^^ could not find `collection` in `std`

error[E0432]: unresolved import `crate::models`
 --> errors/e0432.rs:4:12
  |
4 | use crate::models::Order;
  |            ^^^^^^ could not find `models` in the crate root

error: aborting due to 2 previous errors

For more information about this error, try `rustc --explain E0432`.
```

The fix:

```rust
// file: errors/e0432_fix.rs
mod models {
    pub struct Order;
}

use crate::models::Order;
use std::collections::HashMap; // collections, with an s

fn main() {
    let m: HashMap<u8, u8> = HashMap::new();
    let _o = Order;
    println!("{}", m.len());
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0432_fix.rs && out/e0432_fix
0
```

Check the module path (`crate::` for your crate root, `super::` for the parent, the crate name for dependencies), that the module is declared with `mod` somewhere, and that the item is `pub`. After a dependency upgrade, check the changelog: items move between modules.

#### E0603: item is private

An item exists but is not visible from where it is used.

```rust
// file: errors/e0603.rs
// ❌ does not compile
mod billing {
    pub struct Invoice {
        total: i64,
    }

    fn compute(total: i64) -> Invoice {
        Invoice { total }
    }
}

fn main() {
    let inv = billing::compute(5);
    println!("{}", inv.total);
}
```

```console
$ rustc --edition 2024 errors/e0603.rs
error[E0603]: function `compute` is private
  --> errors/e0603.rs:14:24
   |
14 |     let inv = billing::compute(5);
   |                        ^^^^^^^ private function
   |
note: the function `compute` is defined here
  --> errors/e0603.rs:8:5
   |
 8 |     fn compute(total: i64) -> Invoice {
   |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

error[E0616]: field `total` of struct `Invoice` is private
  --> errors/e0603.rs:15:24
   |
15 |     println!("{}", inv.total);
   |                        ^^^^^ private field

error: aborting due to 2 previous errors

Some errors have detailed explanations: E0603, E0616.
For more information about an error, try `rustc --explain E0603`.
```

The fix:

```rust
// file: errors/e0603_fix.rs
mod billing {
    pub struct Invoice {
        total: i64, // still private: expose it through a method
    }

    impl Invoice {
        pub fn total(&self) -> i64 {
            self.total
        }
    }

    pub fn compute(total: i64) -> Invoice {
        Invoice { total }
    }
}

fn main() {
    let inv = billing::compute(5);
    println!("{}", inv.total());
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0603_fix.rs && out/e0603_fix
5
```

Make the item `pub` (or `pub(crate)`) if it is part of the module's API, or use another public item. Private *fields* produce E0616 (`field is private`); keeping fields private and offering methods is usually right ([C-STRUCT-PRIVATE](#13-api-design-guidelines)).

### 15.5 Patterns, structs and expressions

#### E0004: non-exhaustive patterns

A `match` does not handle every possible value.

```rust
// file: errors/e0004.rs
// ❌ does not compile
enum Status {
    New,
    Paid,
    Shipped,
}

fn label(s: Status) -> &'static str {
    match s {
        Status::New => "new",
        Status::Paid => "paid",
    }
}

fn main() {
    println!("{}", label(Status::Shipped));
}
```

```console
$ rustc --edition 2024 errors/e0004.rs
error[E0004]: non-exhaustive patterns: `Status::Shipped` not covered
  --> errors/e0004.rs:10:11
   |
10 |     match s {
   |           ^ pattern `Status::Shipped` not covered
   |
note: `Status` defined here
  --> errors/e0004.rs:3:6
   |
 3 | enum Status {
   |      ^^^^^^
...
 6 |     Shipped,
   |     ------- not covered
   = note: the matched value is of type `Status`
help: ensure that all possible cases are being handled by adding a match arm with a wildcard pattern or an explicit pattern as shown
   |
12 ~         Status::Paid => "paid",
13 ~         Status::Shipped => todo!(),
   |

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0004`.
```

The fix:

```rust
// file: errors/e0004_fix.rs
enum Status {
    New,
    Paid,
    Shipped,
}

fn label(s: Status) -> &'static str {
    match s {
        Status::New => "new",
        Status::Paid => "paid",
        Status::Shipped => "shipped", // handle it (preferred over `_ =>`)
    }
}

fn main() {
    for s in [Status::New, Status::Paid, Status::Shipped] {
        print!("{} ", label(s));
    }
    println!();
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0004_fix.rs && out/e0004_fix
new paid shipped
```

This is a feature: adding a variant to an enum makes every `match` that forgot it a compile error. Prefer listing variants explicitly over a catch-all `_ =>`, so the compiler keeps helping you; use `_` for enums marked `#[non_exhaustive]` by other crates, where it is required.

#### E0061: this function takes N arguments but M were supplied

A function is called with the wrong number of arguments. Rust has no default or optional parameters.

```rust
// file: errors/e0061.rs
// ❌ does not compile
fn connect(host: &str, port: u16, tls: bool) -> String {
    format!("{host}:{port} tls={tls}")
}

fn main() {
    println!("{}", connect("db", 5432));
}
```

```console
$ rustc --edition 2024 errors/e0061.rs
error[E0061]: this function takes 3 arguments but 2 arguments were supplied
 --> errors/e0061.rs:8:20
  |
8 |     println!("{}", connect("db", 5432));
  |                    ^^^^^^^------------ argument #3 of type `bool` is missing
  |
note: function defined here
 --> errors/e0061.rs:3:4
  |
3 | fn connect(host: &str, port: u16, tls: bool) -> String {
  |    ^^^^^^^                        ---------
help: provide the argument
  |
8 |     println!("{}", connect("db", 5432, /* bool */));
  |                                      ++++++++++++

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0061`.
```

The fix:

```rust
// file: errors/e0061_fix.rs
#[derive(Default)]
struct ConnectOptions {
    tls: bool,
}

fn connect(host: &str, port: u16, opts: ConnectOptions) -> String {
    format!("{host}:{port} tls={}", opts.tls)
}

fn main() {
    println!("{}", connect("db", 5432, ConnectOptions::default()));
    println!("{}", connect("db", 5432, ConnectOptions { tls: true }));
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0061_fix.rs && out/e0061_fix
db:5432 tls=false
db:5432 tls=true
```

Pass all arguments. To emulate optional parameters, use an options struct with `Default`, a builder ([section 3](#3-constructors-default-and-the-builder-pattern)), or `Option<T>` parameters.

#### E0063: missing field in initializer

A struct literal does not set every field.

```rust
// file: errors/e0063.rs
// ❌ does not compile
struct Order {
    id: u64,
    customer: String,
    note: Option<String>,
}

fn main() {
    let o = Order { id: 1, customer: "ada".into() };
    println!("{}", o.id);
}
```

```console
$ rustc --edition 2024 errors/e0063.rs
error[E0063]: missing field `note` in initializer of `Order`
  --> errors/e0063.rs:10:13
   |
10 |     let o = Order { id: 1, customer: "ada".into() };
   |             ^^^^^ missing `note`

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0063`.
```

The fix:

```rust
// file: errors/e0063_fix.rs
#[derive(Default)]
struct Order {
    id: u64,
    customer: String,
    note: Option<String>,
}

fn main() {
    let o = Order { id: 1, customer: "ada".into(), ..Default::default() };
    println!("{} {} {:?}", o.id, o.customer, o.note);
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0063_fix.rs && out/e0063_fix
1 ada None
```

Set every field, or use struct update syntax with `..Default::default()` (or `..other_value`).

#### E0609: no field on type

A field name does not exist on the type (typo, wrong type, or a method called without parentheses).

```rust
// file: errors/e0609.rs
// ❌ does not compile
struct User {
    name: String,
}

fn main() {
    let u = User { name: "ada".into() };
    println!("{} {}", u.nmae, u.name.len);
}
```

```console
$ rustc --edition 2024 errors/e0609.rs
error[E0609]: no field `nmae` on type `User`
 --> errors/e0609.rs:9:25
  |
9 |     println!("{} {}", u.nmae, u.name.len);
  |                         ^^^^ unknown field
  |
help: a field with a similar name exists
  |
9 -     println!("{} {}", u.nmae, u.name.len);
9 +     println!("{} {}", u.name, u.name.len);
  |

error[E0615]: attempted to take value of method `len` on type `String`
 --> errors/e0609.rs:9:38
  |
9 |     println!("{} {}", u.nmae, u.name.len);
  |                                      ^^^ method, not a field
  |
help: use parentheses to call the method
  |
9 |     println!("{} {}", u.nmae, u.name.len());
  |                                         ++

error: aborting due to 2 previous errors

Some errors have detailed explanations: E0609, E0615.
For more information about an error, try `rustc --explain E0609`.
```

The fix:

```rust
// file: errors/e0609_fix.rs
struct User {
    name: String,
}

fn main() {
    let u = User { name: "ada".into() };
    println!("{} {}", u.name, u.name.len()); // len is a method
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0609_fix.rs && out/e0609_fix
ada 3
```

The compiler suggests similar field names and, for methods, tells you to add `()`.

#### E0599 on enums: no variant or associated item

A variant or associated function is misspelled or does not exist.

```rust
// file: errors/e0599b.rs
// ❌ does not compile
#[derive(Debug)]
enum Status {
    New,
    Paid,
}

fn main() {
    let s = Status::Payed;
    let t = Status::default();
    println!("{s:?} {t:?}");
}
```

```console
$ rustc --edition 2024 errors/e0599b.rs
error[E0599]: no variant, associated function, or constant named `Payed` found for enum `Status` in the current scope
  --> errors/e0599b.rs:10:21
   |
 4 | enum Status {
   | ----------- variant, associated function, or constant `Payed` not found for this enum
...
10 |     let s = Status::Payed;
   |                     ^^^^^ variant, associated function, or constant not found in `Status`

error[E0599]: no variant, associated function, or constant named `default` found for enum `Status` in the current scope
  --> errors/e0599b.rs:11:21
   |
 4 | enum Status {
   | ----------- variant, associated function, or constant `default` not found for this enum
...
11 |     let t = Status::default();
   |                     ^^^^^^^ variant, associated function, or constant not found in `Status`
   |
   = help: items from traits can only be used if the trait is implemented and in scope
   = note: the following trait defines an item `default`, perhaps you need to implement it:
           candidate #1: `Default`

error: aborting due to 2 previous errors

For more information about this error, try `rustc --explain E0599`.
```

The fix:

```rust
// file: errors/e0599b_fix.rs
#[derive(Debug, Default)]
enum Status {
    #[default]
    New,
    Paid,
}

fn main() {
    let s = Status::Paid;
    let t = Status::default(); // derive(Default) with #[default] on a variant
    println!("{s:?} {t:?}");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0599b_fix.rs && out/e0599b_fix
Paid New
```

Same code as E0599, different situation: the compiler lists similarly named variants and tells you which trait would provide a missing associated function.

### 15.6 Functions, closures, constants and async

#### E0434: can't capture dynamic environment in a fn item

An inner `fn` tries to use a local variable of the outer function. Inner functions are not closures.

```rust
// file: errors/e0434.rs
// ❌ does not compile
fn main() {
    let rate = 0.2;
    fn with_tax(amount: f64) -> f64 {
        amount * (1.0 + rate)
    }
    println!("{}", with_tax(10.0));
}
```

```console
$ rustc --edition 2024 errors/e0434.rs
error[E0434]: can't capture dynamic environment in a fn item
 --> errors/e0434.rs:6:25
  |
6 |         amount * (1.0 + rate)
  |                         ^^^^
  |
  = help: use the `|| { ... }` closure form instead

warning: unused variable: `rate`
 --> errors/e0434.rs:4:9
  |
4 |     let rate = 0.2;
  |         ^^^^ help: if this is intentional, prefix it with an underscore: `_rate`
  |
  = note: `#[warn(unused_variables)]` (part of `#[warn(unused)]`) on by default

error: aborting due to 1 previous error; 1 warning emitted

For more information about this error, try `rustc --explain E0434`.
```

The fix:

```rust
// file: errors/e0434_fix.rs
fn main() {
    let rate = 0.2;
    let with_tax = |amount: f64| amount * (1.0 + rate); // a closure captures `rate`
    println!("{}", with_tax(10.0));
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0434_fix.rs && out/e0434_fix
12
```

Use a closure, or pass the value as a parameter. Inner `fn`s can only use constants and statics from outside.

#### E0525: expected a closure that implements `Fn`, but this closure only implements `FnOnce`

A closure that moves a captured value out (so it can run only once) is passed where a closure must be callable many times.

```rust
// file: errors/e0525.rs
// ❌ does not compile
fn call_twice(f: impl Fn() -> String) {
    println!("{} {}", f(), f());
}

fn main() {
    let name = String::from("ada");
    let give_name = move || name; // returns the captured String: can run only once
    call_twice(give_name);
}
```

```console
$ rustc --edition 2024 errors/e0525.rs
error[E0525]: expected a closure that implements the `Fn` trait, but this closure only implements `FnOnce`
  --> errors/e0525.rs:9:21
   |
 9 |     let give_name = move || name; // returns the captured String: can run only once
   |                     ^^^^^^^ ---- closure is `FnOnce` because it moves the variable `name` out of its environment
   |                     |
   |                     this closure implements `FnOnce`, not `Fn`
10 |     call_twice(give_name);
   |     ---------- --------- the requirement to implement `Fn` derives from here
   |     |
   |     required by a bound introduced by this call
   |
note: required by a bound in `call_twice`
  --> errors/e0525.rs:3:23
   |
 3 | fn call_twice(f: impl Fn() -> String) {
   |                       ^^^^^^^^^^^^^^ required by this bound in `call_twice`

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0525`.
```

The fix:

```rust
// file: errors/e0525_fix.rs
fn call_twice(f: impl Fn() -> String) {
    println!("{} {}", f(), f());
}

fn main() {
    let name = String::from("ada");
    call_twice(move || name.clone()); // return a clone: the closure keeps `name`
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0525_fix.rs && out/e0525_fix
ada ada
```

When the closure is written directly in the call (`call_twice(move || name)`), the 1.100 compiler reports the same mistake as E0507 ("cannot move out of `name`, a captured variable in an `Fn` closure"); when the closure is created first and passed later, you get E0525. `Fn` closures only read their captures, `FnMut` closures modify them, `FnOnce` closures consume them ([guide 02](02-traits-generics-lifetimes.md)). Clone inside the closure, or change the API to accept `FnOnce` if it only calls the closure once.

#### E0728: `await` is only allowed inside `async` functions and blocks

`.await` is used in a normal function.

```rust
// file: errors/e0728.rs
// ❌ does not compile
async fn fetch() -> u32 {
    42
}

fn main() {
    let n = fetch().await;
    println!("{n}");
}
```

```console
$ rustc --edition 2024 errors/e0728.rs
error[E0728]: `await` is only allowed inside `async` functions and blocks
 --> errors/e0728.rs:8:21
  |
7 | fn main() {
  | --------- this is not `async`
8 |     let n = fetch().await;
  |                     ^^^^^ only allowed inside `async` functions and blocks

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0728`.
```

The fix:

```rust
// file: errors/e0728_fix.rs
async fn fetch() -> u32 {
    42
}

fn main() {
    // In a real program: #[tokio::main] async fn main(). Without a runtime crate,
    // the standard library can still drive a simple future to completion:
    let n = block_on(fetch());
    println!("{n}");
}

// A minimal executor for futures that never wait (enough for this demo)
fn block_on<F: Future>(fut: F) -> F::Output {
    use std::task::{Context, Poll, Waker};
    let mut fut = std::pin::pin!(fut);
    let mut cx = Context::from_waker(Waker::noop());
    loop {
        if let Poll::Ready(v) = fut.as_mut().poll(&mut cx) {
            return v;
        }
    }
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0728_fix.rs && out/e0728_fix
42
```

Make the calling function `async` too (all the way up to `#[tokio::main] async fn main`), or, at the boundary between sync and async code, use the runtime's `block_on` (`tokio::runtime::Runtime::block_on`, or `Handle::block_on` from a blocking thread). [Guide 05](05-concurrency-and-async.md) explains runtimes; the tiny executor above only works for futures that complete without waiting.

#### "future cannot be sent between threads safely"

A future passed to `tokio::spawn` (or used as an axum handler) must be `Send`, but it holds a non-`Send` value (`Rc`, a `RefCell` borrow, a `std::sync::MutexGuard`) across an `.await`. This one is E0277 with a special message; the example needs no external crate because it reproduces the `Send` requirement with a helper function.

```rust
// file: errors/send.rs
// ❌ does not compile
use std::rc::Rc;

fn spawn<F: Future + Send + 'static>(_f: F) {}

async fn save() {}

fn main() {
    spawn(async {
        let cache = Rc::new(5);
        save().await;
        println!("{cache}");
    });
}
```

```console
$ rustc --edition 2024 errors/send.rs
error: future cannot be sent between threads safely
  --> errors/send.rs:10:5
   |
10 | /     spawn(async {
11 | |         let cache = Rc::new(5);
12 | |         save().await;
13 | |         println!("{cache}");
14 | |     });
   | |______^ future created by async block is not `Send`
   |
   = help: within `{async block@errors/send.rs:10:11: 10:16}`, the trait `Send` is not implemented for `Rc<i32>`
note: future is not `Send` as this value is used across an await
  --> errors/send.rs:12:16
   |
11 |         let cache = Rc::new(5);
   |             ----- has type `Rc<i32>` which is not `Send`
12 |         save().await;
   |                ^^^^^ await occurs here, with `cache` maybe used later
note: required by a bound in `spawn`
  --> errors/send.rs:5:22
   |
 5 | fn spawn<F: Future + Send + 'static>(_f: F) {}
   |                      ^^^^ required by this bound in `spawn`

error: aborting due to 1 previous error
```

The fix:

```rust
// file: errors/send_fix.rs
use std::sync::Arc;

fn spawn<F: Future + Send + 'static>(_f: F) {}

async fn save() {}

fn main() {
    spawn(async {
        let cache = Arc::new(5); // Arc is Send; Rc is not
        save().await;
        println!("{cache}");
    });
    // Or make sure the non-Send value is dropped before the .await:
    spawn(async {
        {
            let tmp = std::rc::Rc::new(1);
            println!("{tmp}");
        } // dropped here
        save().await;
    });
    println!("compiled");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/send_fix.rs && out/send_fix
compiled
```

The notes point at the exact `.await` where the non-`Send` value is still alive. Fixes: use `Arc` instead of `Rc`, `tokio::sync::Mutex` (or drop the `std` guard before awaiting), or end the value's scope before the `.await`. [Guide 05](05-concurrency-and-async.md) covers `Send` futures in depth.

#### E0746: return type cannot be a trait object without pointer indirection

A function returns `dyn Trait` directly; a trait object has no size known at compile time.

```rust
// file: errors/e0746.rs
// ❌ does not compile
fn make_greeter(formal: bool) -> dyn Fn(&str) -> String {
    if formal { |n| format!("Good day, {n}") } else { |n| format!("hi {n}") }
}

fn main() {
    println!("{}", make_greeter(true)("Ada"));
}
```

```console
$ rustc --edition 2024 errors/e0746.rs
error[E0746]: return type cannot be a trait object without pointer indirection
 --> errors/e0746.rs:3:34
  |
3 | fn make_greeter(formal: bool) -> dyn Fn(&str) -> String {
  |                                  ^^^^^^^^^^^^^^^^^^^^^^ doesn't have a size known at compile-time
  |
help: consider returning an `impl Trait` instead of a `dyn Trait`
  |
3 - fn make_greeter(formal: bool) -> dyn Fn(&str) -> String {
3 + fn make_greeter(formal: bool) -> impl Fn(&str) -> String {
  |
help: alternatively, box the return type, and wrap all of the returned values in `Box::new`
  |
3 ~ fn make_greeter(formal: bool) -> Box<dyn Fn(&str) -> String> {
4 ~     if formal { Box::new(|n| format!("Good day, {n}")) } else { Box::new(|n| format!("hi {n}")) }
  |

error[E0277]: the size for values of type `(dyn for<'a> Fn(&'a str) -> String + 'static)` cannot be known at compilation time
 --> errors/e0746.rs:8:20
  |
8 |     println!("{}", make_greeter(true)("Ada"));
  |                    ^^^^^^^^^^^^^^^^^^ doesn't have a size known at compile-time
  |
  = help: the trait `Sized` is not implemented for `(dyn for<'a> Fn(&'a str) -> String + 'static)`
  = note: the return type of a function must have a statically known size

error: aborting due to 2 previous errors

Some errors have detailed explanations: E0277, E0746.
For more information about an error, try `rustc --explain E0277`.
```

The fix:

```rust
// file: errors/e0746_fix.rs
// Box the trait object when different branches return different types...
fn make_greeter(formal: bool) -> Box<dyn Fn(&str) -> String> {
    if formal { Box::new(|n| format!("Good day, {n}")) } else { Box::new(|n| format!("hi {n}")) }
}

// ...or return `impl Trait` when there is a single concrete type
fn make_shouter() -> impl Fn(&str) -> String {
    |n| n.to_uppercase()
}

fn main() {
    println!("{} / {}", make_greeter(true)("Ada"), make_shouter()("bob"));
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0746_fix.rs && out/e0746_fix
Good day, Ada / BOB
```

Use `impl Trait` for one concrete type (no allocation) or `Box<dyn Trait>` when the concrete type varies at run time. Every closure has its own anonymous type, so two closures in two branches are two different types even with the same signature.

#### E0015: cannot call non-const function in constants

A `const` or `static` initializer calls a function that is not `const fn`, or allocates.

```rust
// file: errors/e0015.rs
// ❌ does not compile
use std::collections::HashMap;

static LIMITS: HashMap<&str, u32> = HashMap::new();
const GREETING: String = String::from("hi");

fn main() {
    println!("{} {}", LIMITS.len(), GREETING);
}
```

```console
$ rustc --edition 2024 errors/e0015.rs
error[E0015]: cannot call non-const associated function `HashMap::<&str, u32>::new` in statics
 --> errors/e0015.rs:5:37
  |
5 | static LIMITS: HashMap<&str, u32> = HashMap::new();
  |                                     ^^^^^^^^^^^^^^
  |
  = note: calls in statics are limited to constant functions, tuple structs and tuple variants
  = note: consider wrapping this expression in `std::sync::LazyLock::new(|| ...)`

error[E0015]: cannot call non-const associated function `<String as From<&str>>::from` in constants
 --> errors/e0015.rs:6:26
  |
6 | const GREETING: String = String::from("hi");
  |                          ^^^^^^^^^^^^^^^^^^
  |
  = note: calls in constants are limited to constant functions, tuple structs and tuple variants

error: aborting due to 2 previous errors

For more information about this error, try `rustc --explain E0015`.
```

The fix:

```rust
// file: errors/e0015_fix.rs
use std::collections::HashMap;
use std::sync::LazyLock;

// Computed on first access, thread-safe
static LIMITS: LazyLock<HashMap<&str, u32>> = LazyLock::new(|| HashMap::from([("orders", 100)]));
const GREETING: &str = "hi"; // a &'static str is a constant

fn main() {
    println!("{} {}", LIMITS["orders"], GREETING);
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0015_fix.rs && out/e0015_fix
100 hi
```

Use `LazyLock` (or `OnceLock`) for values that need run-time initialization or allocation, a `&'static str` instead of a `String`, or make your own helper a `const fn`. `String::new()` and `Vec::new()` are `const`, but anything that allocates is not.

#### E0133: call to unsafe function requires unsafe block

An `unsafe fn` is called (or a raw pointer dereferenced, or a `static mut` accessed) outside an `unsafe` block.

```rust
// file: errors/e0133.rs
// ❌ does not compile
fn main() {
    let v = vec![10, 20, 30];
    let x = v.get_unchecked(1);
    println!("{x}");
}
```

```console
$ rustc --edition 2024 errors/e0133.rs
error[E0133]: call to unsafe function `core::slice::<impl [T]>::get_unchecked` is unsafe and requires unsafe block
 --> errors/e0133.rs:5:13
  |
5 |     let x = v.get_unchecked(1);
  |             ^^^^^^^^^^^^^^^^^^ call to unsafe function
  |
  = note: consult the function's documentation for information on how to avoid undefined behavior

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0133`.
```

The fix:

```rust
// file: errors/e0133_fix.rs
fn main() {
    let v = vec![10, 20, 30];
    // SAFETY: index 1 is in bounds because v has 3 elements.
    let x = unsafe { v.get_unchecked(1) };
    let y = v.get(1).copied().unwrap_or_default(); // usually: just use the safe API
    println!("{x} {y}");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0133_fix.rs && out/e0133_fix
20 20
```

First ask whether you need the unsafe operation at all (here `v[1]` or `v.get(1)` is the right code; the bounds check is almost free). If you do, wrap the smallest possible expression in `unsafe { }` and write a `// SAFETY:` comment saying why the preconditions hold ([guide 06](06-unsafe-ffi-macros.md)). Since edition 2024, the body of an `unsafe fn` is not implicitly an unsafe block either (`unsafe_op_in_unsafe_fn` warns).

#### E0046: not all trait items implemented

An `impl Trait for Type` block is missing required methods or associated types.

```rust
// file: errors/e0046.rs
// ❌ does not compile
use std::fmt;

struct Point(i32, i32);

impl fmt::Display for Point {}

impl Iterator for Point {
    fn next(&mut self) -> Option<i32> {
        None
    }
}

fn main() {
    println!("{}", Point(1, 2));
}
```

```console
$ rustc --edition 2024 errors/e0046.rs
error[E0046]: not all trait items implemented, missing: `fmt`
 --> errors/e0046.rs:7:1
  |
7 | impl fmt::Display for Point {}
  | ^^^^^^^^^^^^^^^^^^^^^^^^^^^ missing `fmt` in implementation
  |
  = help: implement the missing item: `fn fmt(&self, _: &mut Formatter<'_>) -> Result<(), std::fmt::Error> { todo!() }`

error[E0046]: not all trait items implemented, missing: `Item`
 --> errors/e0046.rs:9:1
  |
9 | impl Iterator for Point {
  | ^^^^^^^^^^^^^^^^^^^^^^^ missing `Item` in implementation
  |
  = help: implement the missing item: `type Item = /* Type */;`

error: aborting due to 2 previous errors

For more information about this error, try `rustc --explain E0046`.
```

The fix:

```rust
// file: errors/e0046_fix.rs
use std::fmt;

struct Point(i32, i32);

impl fmt::Display for Point {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "({}, {})", self.0, self.1)
    }
}

impl Iterator for Point {
    type Item = i32; // associated types are required items too
    fn next(&mut self) -> Option<i32> {
        None
    }
}

fn main() {
    println!("{} {:?}", Point(1, 2), Point(0, 0).next());
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0046_fix.rs && out/e0046_fix
(1, 2) None
```

The message lists the missing items with their signatures; rust-analyzer's "implement missing members" action writes the stubs for you.

#### E0204: the trait `Copy` cannot be implemented for this type

`#[derive(Copy)]` on a type with a field that is not `Copy` (a `String`, a `Vec`, a `Box`).

```rust
// file: errors/e0204.rs
// ❌ does not compile
#[derive(Clone, Copy)]
struct Product {
    id: u32,
    name: String,
}

fn main() {
    let p = Product { id: 1, name: "pen".into() };
    let q = p;
    println!("{} {}", p.id, q.name);
}
```

```console
$ rustc --edition 2024 errors/e0204.rs
error[E0204]: the trait `Copy` cannot be implemented for this type
 --> errors/e0204.rs:4:8
  |
3 | #[derive(Clone, Copy)]
  |                 ---- in this derive macro expansion
4 | struct Product {
  |        ^^^^^^^
5 |     id: u32,
6 |     name: String,
  |     ------------ this field does not implement `Copy`

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0204`.
```

The fix:

```rust
// file: errors/e0204_fix.rs
#[derive(Clone)] // Clone only: copying a String must be explicit
struct Product {
    id: u32,
    name: String,
}

fn main() {
    let p = Product { id: 1, name: "pen".into() };
    let q = p.clone();
    println!("{} {}", p.id, q.name);
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0204_fix.rs && out/e0204_fix
1 pen
```

`Copy` means "a bitwise copy is a valid duplicate", which is false for types that own heap memory. Derive only `Clone`, and call `.clone()` where you need a copy.

#### E0597 in loops and collections: storing references to shorter-lived values

A frequent real-world variant: pushing references to loop-local values into a collection that outlives the loop.

```rust
// file: errors/e0716b.rs
// ❌ does not compile
fn main() {
    let mut names: Vec<&str> = Vec::new();
    for i in 0..3 {
        let name = format!("user{i}");
        names.push(&name);
    }
    println!("{names:?}");
}
```

```console
$ rustc --edition 2024 errors/e0716b.rs
error[E0597]: `name` does not live long enough
 --> errors/e0716b.rs:7:20
  |
4 |     let mut names: Vec<&str> = Vec::new();
  |         --------- variable `names` declared here
5 |     for i in 0..3 {
6 |         let name = format!("user{i}");
  |             ---- binding `name` declared here
7 |         names.push(&name);
  |                    ^^^^^ borrowed value does not live long enough
8 |     }
  |     - `name` dropped here while still borrowed
9 |     println!("{names:?}");
  |                ----- borrow later used here
  |
  = note: `names` is a collection that stores borrowed references, but `name` does not live long enough to be stored in it
  = help: buffer reuse with borrowed references requires unsafe code or restructuring

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0597`.
```

The fix:

```rust
// file: errors/e0716b_fix.rs
fn main() {
    let mut names: Vec<String> = Vec::new(); // store owned values
    for i in 0..3 {
        names.push(format!("user{i}"));
    }
    // Or build the owned values first, then borrow them
    let owned: Vec<String> = (0..3).map(|i| format!("u{i}")).collect();
    let borrowed: Vec<&str> = owned.iter().map(String::as_str).collect();
    println!("{names:?} {borrowed:?}");
}
```

```console
$ rustc --edition 2024 --out-dir out errors/e0716b_fix.rs && out/e0716b_fix
["user0", "user1", "user2"] ["u0", "u1", "u2"]
```

Each iteration's `name` dies at the end of the iteration. Store owned `String`s, or keep the owners in a collection that lives long enough and borrow from it.

### 15.7 When you are stuck with the borrow checker

1. **Read the whole message.** It shows where the borrow starts, where it is used later, and where the conflicting action happens, with labels on each span.
2. **Shorten the borrow.** Use the reference before the conflicting action; copy or clone small values out; end the borrow in an inner `{ }` block.
3. **Borrow less.** Borrow one field instead of the whole struct (the checker tracks fields separately), or split a slice with `split_at_mut`.
4. **Use indices or keys** into a `Vec` or `HashMap` instead of long-lived references; for graphs, use an arena.
5. **Change who owns what.** Pass values in and return new values out; move data into the struct that needs it; split a large struct into smaller ones.
6. **Clone deliberately.** A `clone()` of a small value or an `Arc` is cheap and often the simplest correct answer; cloning a large `Vec` in a hot loop is not.
7. **Shared ownership** (`Rc`/`Arc`) and **interior mutability** (`RefCell`/`Mutex`) come last, when the data really has several owners or must be mutated through shared references ([section 11](#11-interior-mutability-choosing-the-right-cell)).
8. **Ask the tools.** `cargo clippy` explains many patterns; rust-analyzer shows inferred types and lifetimes inline; reducing the problem to a 20-line program on the [Playground](https://play.rust-lang.org) often reveals it, and is the best way to ask for help on the [users forum](https://users.rust-lang.org).

## 16. Editions

Rust promises **stability without stagnation**: code that compiles on a stable compiler keeps compiling on later ones. Changes that would break old code (new keywords, different defaults) are introduced through **editions**: an opt-in setting per crate (`edition = "2024"` in `Cargo.toml`). Key facts:

- Every compiler supports **every** edition. A 2015 crate and a 2024 crate can depend on each other freely; the edition only changes how *that crate's* source is parsed and checked.
- Editions are not versions of the standard library or of the language's features: almost all new features (async, const generics, GATs...) arrive in all editions at once. Editions change only what could not be changed compatibly.
- Moving to a new edition is mostly automatic: `cargo fix --edition` rewrites the code so it compiles the same way under the next edition, then you change the `edition` field. The [Edition Guide](https://doc.rust-lang.org/edition-guide/) lists every change.

| Edition | Stable since | Main changes |
|---|---|---|
| **2015** | 1.0 (May 2015) | the original language |
| **2018** | 1.31 (December 2018) | the module system overhaul (`use crate::...`, no more `extern crate` for most uses, `mod.rs` optional); `async`, `await`, `dyn`, `try` become keywords; `dyn Trait` syntax (bare `Trait` objects deprecated); non-lexical lifetimes first enabled here (in 2015 from 1.36); anonymous trait parameters forbidden; `?` Kleene operator in macros |
| **2021** | 1.56 (October 2021) | closures capture **disjoint fields** instead of whole variables; `array.into_iter()` iterates **by value**; new prelude with `TryFrom`, `TryInto`, `FromIterator`; Cargo feature **resolver 2** by default; `panic!("{}")` must be a format string; reserved prefixes (`k#ident`, `f"..."`); bare trait objects and `...` range patterns become errors; or-patterns in `macro_rules!` `pat` |
| **2024** | 1.85 (February 2025) | `if let` temporaries dropped before `else`, and tail-expression temporaries dropped before locals; `impl Trait` in return position **captures all in-scope lifetimes** (control with `use<..>`); `unsafe extern` blocks and `unsafe` attributes (`#[unsafe(no_mangle)]`); `unsafe_op_in_unsafe_fn` warns; references to `static mut` denied by default; `std::env::set_var`/`remove_var` are `unsafe`; `gen` is a reserved keyword; never-type fallback changes to `!`; `Box<[T]>: IntoIterator` by value; `expr` macro fragment also matches `const` and `_`; new prelude items `Future` and `IntoFuture`; Cargo **resolver 3** (MSRV-aware dependency resolution); rustfmt "style edition" 2024 |

No 2027 edition had been released by December 2026; check the Edition Guide for its status.

The same file behaves differently depending on the edition. This program prints what it observes:

```rust
// file: editions/demo.rs
struct Noisy(&'static str);
impl Drop for Noisy {
    fn drop(&mut self) {
        println!("  drop {}", self.0);
    }
}
impl Noisy {
    fn get(&self) -> Option<u8> {
        None
    }
}

#[allow(array_into_iter)] // the 2018 behavior is what we want to show
fn main() {
    // 2018 vs 2021: arrays iterate by reference in 2018, by value since 2021
    let arr = [1, 2, 3];
    let first = arr.into_iter().next();
    println!("into_iter item: {}", if std::any::type_name_of_val(&first).contains('&') { "&i32 (2015/2018)" } else { "i32 (2021+)" });

    // 2021 vs 2024: when is the temporary in an `if let` scrutinee dropped?
    println!("if let:");
    if let Some(v) = Noisy("temporary").get() {
        println!("  then {v}");
    } else {
        println!("  else branch runs");
    }
    println!("after if let");
}
```

```console
$ rustc --edition 2018 -o editions/e2018 editions/demo.rs && editions/e2018
into_iter item: &i32 (2015/2018)
if let:
  else branch runs
  drop temporary
after if let
$ rustc --edition 2021 -o editions/e2021 editions/demo.rs && editions/e2021
into_iter item: i32 (2021+)
if let:
  else branch runs
  drop temporary
after if let
$ rustc --edition 2024 -o editions/e2024 editions/demo.rs && editions/e2024
into_iter item: i32 (2021+)
if let:
  drop temporary
  else branch runs
after if let
```

In 2021 the temporary `Noisy` lives until the end of the whole `if let ... else`, so it is still alive in the `else` branch; in 2024 it is dropped before `else` runs. This matters when the temporary is a lock guard: with `if let Some(x) = mutex.lock().unwrap().get(..) { } else { mutex.lock() }`, the 2021 edition deadlocks in the `else` branch and 2024 does not.

Keywords are edition-dependent too: `async` was a normal identifier in 2015:

```rust
// file: editions/keywords.rs
fn main() {
    let async = 1; // fine in 2015; a keyword since 2018
    let r#gen = 2; // `gen` is reserved since 2024; r# makes any keyword an identifier
    println!("{async} {}", r#gen);
}
```

```console
$ rustc --edition 2015 -o editions/k2015 editions/keywords.rs && editions/k2015
1 2
$ rustc --edition 2018 -o editions/k2018 editions/keywords.rs 2>&1 | head -3
error: expected identifier, found keyword `async`
 --> editions/keywords.rs:3:9
  |
```

**Raw identifiers** (`r#async`, `r#gen`, `r#type`) let code in a newer edition call functions from an older-edition crate that used those names.

Migrating a crate: run `cargo fix --edition` (on a clean working tree), review the diff, set `edition = "2024"` in `Cargo.toml`, run `cargo fix --edition-idioms` for optional idiom updates, then `cargo clippy` and the tests. In a workspace, migrate crate by crate; mixed editions are fine.

## 17. What changed release by release

Rust releases a new stable version every **six weeks**, from the `beta` branch, which was branched from `nightly` six weeks earlier. Point releases (like 1.100.1) fix regressions or security issues. The table lists notable features per release, verified against the official [release notes](https://doc.rust-lang.org/releases.html) (`RELEASES.md` in the `rust-lang/rust` repository). It is selective: each release has dozens more changes, and the standard library gains new APIs in every one.

| Version | Date | Notable additions |
|---|---|---|
| 1.0 | 2015-05 | first stable release; the stability promise starts |
| 1.6 | 2016-01 | `#![no_std]` libraries on stable (`core`) |
| 1.13 | 2016-11 | the `?` operator |
| 1.15 | 2017-02 | custom derive (procedural macros 1.1): Serde and Diesel on stable |
| 1.17 | 2017-04 | field init shorthand `Point { x, y }` |
| 1.19 | 2017-07 | `union`s |
| 1.20 | 2017-08 | associated constants |
| 1.24 | 2018-02 | incremental compilation on by default for development builds |
| 1.26 | 2018-05 | `impl Trait` (argument and return position); `main` returning `Result`; inclusive ranges `..=`; default match bindings |
| 1.27 | 2018-06 | `dyn Trait` syntax; SIMD intrinsics in `std::arch` |
| 1.30 | 2018-10 | attribute and function-like procedural macros; `use` of macros |
| 1.31 | 2018-12 | **edition 2018**; non-lexical lifetimes (2018); `const fn` (minimal); Clippy and rustfmt 1.0 |
| 1.32 | 2019-01 | `dbg!` macro; system allocator by default |
| 1.34 | 2019-04 | alternative Cargo registries; `TryFrom`/`TryInto` |
| 1.36 | 2019-07 | `Future` trait stable; `alloc` crate; `MaybeUninit`; NLL for edition 2015 |
| 1.39 | 2019-11 | **`async`/`.await`** |
| 1.40 | 2019-12 | `#[non_exhaustive]`; `todo!()` |
| 1.42 | 2020-03 | `matches!` macro; subslice patterns `[first, .., last]` |
| 1.45 | 2020-07 | function-like proc macros in expressions; saturating float-to-int `as` casts |
| 1.46 | 2020-08 | `if`, `match`, `loop` in `const fn`; `#[track_caller]` |
| 1.51 | 2021-03 | **const generics** (minimum version); Cargo feature resolver 2 |
| 1.53 | 2021-06 | or-patterns nested anywhere; arrays implement `IntoIterator` (by value in 2021); Unicode identifiers |
| 1.56 | 2021-10 | **edition 2021**; `rust-version` in `Cargo.toml` |
| 1.58 | 2022-01 | captured identifiers in format strings `format!("{name}")` |
| 1.59 | 2022-02 | inline assembly `asm!`; destructuring assignment `(a, b) = (b, a)` |
| 1.60 | 2022-04 | `dep:` and `?` in Cargo features; `cargo --timings`; source-based coverage |
| 1.62 | 2022-06 | `cargo add`; `#[derive(Default)]` on enums with `#[default]` |
| 1.63 | 2022-08 | scoped threads `std::thread::scope`; `const` `Mutex::new` |
| 1.64 | 2022-09 | `IntoFuture`; workspace inheritance in Cargo; rust-analyzer shipped with rustup |
| 1.65 | 2022-11 | **generic associated types** (GATs); `let ... else`; labeled block `break` |
| 1.66 | 2022-12 | explicit discriminants on enums with fields; `std::hint::black_box` |
| 1.67 | 2023-01 | `#[must_use]` on `async fn` |
| 1.68 | 2023-03 | sparse crates.io protocol by default; `pin!` macro |
| 1.70 | 2023-06 | `OnceCell` and `OnceLock`; `IsTerminal` |
| 1.71 | 2023-07 | C-unwind ABI; `debugger_visualizer` |
| 1.72 | 2023-08 | several Clippy lints uplifted into the compiler (`invalid_reference_casting`...); errors mention items disabled by `cfg` |
| 1.74 | 2023-11 | `[lints]` table in `Cargo.toml`; `io::Error::other` |
| 1.75 | 2023-12 | **`async fn` and return-position `impl Trait` in traits** |
| 1.77 | 2024-03 | C-string literals `c"..."`; recursion in `async fn`; `offset_of!` |
| 1.78 | 2024-05 | `#[diagnostic::on_unimplemented]` |
| 1.79 | 2024-06 | inline `const { }` blocks; associated type bounds `T: Trait<Assoc: Bound>`; longer temporary lifetime extension |
| 1.80 | 2024-07 | `LazyCell` and `LazyLock`; exclusive range patterns `a..b`; checked `cfg` names |
| 1.81 | 2024-09 | `#[expect(lint)]`; `core::error::Error`; new sort implementations |
| 1.82 | 2024-10 | `cargo info`; precise capturing `use<..>`; `&raw const`/`&raw mut`; `unsafe extern` blocks; `Option::is_none_or`; patterns that omit empty types |
| 1.83 | 2024-11 | mutable references and `&mut` in `const`; many `const` APIs |
| 1.84 | 2025-01 | MSRV-aware resolver (opt-in); strict provenance APIs |
| 1.85 | 2025-02 | **edition 2024**; **async closures** (`async \|\| {}`, `AsyncFn` traits); `#[diagnostic::do_not_recommend]` |
| 1.86 | 2025-04 | **trait upcasting** (`&dyn Sub` → `&dyn Super`); `get_disjoint_mut`; `#[target_feature]` on safe functions |
| 1.87 | 2025-05 | anonymous pipes `std::io::pipe`; `asm_goto`; precise capturing in traits |
| 1.88 | 2025-06 | **let chains** (`if let A = x && let B = y && cond`, edition 2024); naked functions; `cfg(true)`/`cfg(false)`; Cargo automatic cache cleaning |
| 1.89 | 2025-08 | inferred const arguments `[0; _]`-style `_`; `mismatched_lifetime_syntaxes` lint; `File::lock`; AVX-512 target features |
| 1.90 | 2025-09 | LLD linker by default on `x86_64-unknown-linux-gnu`; `cargo publish --workspace` |
| 1.91 | 2025-10 | `strict_*` integer arithmetic; `Path::file_prefix`; `Duration::from_mins`/`from_hours`; Cargo `build.build-dir` |
| 1.92 | 2025-12 | `RwLockWriteGuard::downgrade`; `Box/Rc/Arc::new_zeroed`; never-type lints deny-by-default |
| 1.93 | 2026-01 | `fmt::from_fn`; `Vec::into_raw_parts`; `asm_cfg`; C-variadic declarations for the `system` ABI |
| 1.94 | 2026-03 | `array_windows`; `LazyLock::get`; Unicode 17; Cargo config `include`, TOML 1.1 |
| 1.95 | 2026-04 | **`if let` guards** in `match` arms; `cfg_select!`; `core::range` types; `Vec::push_mut`; atomic `update` |
| 1.96 | 2026-05 | `assert_matches!`; new `core::range` iterators; `expr` metavariables in `cfg` |
| 1.97 | 2026-07 | integer bit helpers (`isolate_highest_one`, `bit_width`); Cargo `build.warnings` |
| 1.98 | 2026-08 | `bool::ok_or`; `Option/Result::map_or_default`; `str::substr_range`; UTF-16 `String` constructors |
| 1.99 | 2026-10 | C-variadic function definitions; `VaList`; `Vec::into_parts`/`from_parts`; `String::from_utf8_lossy_owned`; `fs::set_times` |
| **1.100** | 2026-11 | **the never type `!` is stable**; **the `Allocator` API** (`Box::new_in`, `Vec::new_in`); `std::mem::DropGuard`; `bool::toggle`; `str::trim_prefix`/`trim_suffix`; `Vec::from_fn`; `Box::map`, `Rc::map`, `Arc::map`; Cargo lints table with `unused_dependencies`, dependency cooldowns (minimum publish age) |

A few of the newest features, compiled with 1.100:

```rust
// file: editions/new_features.rs
use std::mem::DropGuard;

// `!` as a type (stable in 1.100): a function that never returns
fn fail(msg: &str) -> ! {
    panic!("{msg}")
}

fn classify(n: i32) -> &'static str {
    match n {
        // if-let guard (1.95)
        x if let Some(half) = x.checked_div(2) && half > 10 => "big",
        0 => "zero",
        _ => "small",
    }
}

fn main() {
    // let chains (1.88, edition 2024)
    let input = Some("42");
    if let Some(s) = input
        && let Ok(n) = s.parse::<i32>()
        && n > 40
    {
        println!("let chain: {n}");
    }

    println!("{} {} {}", classify(30), classify(0), classify(3));

    // Vec::from_fn, bool::toggle, str::trim_prefix (1.100)
    let squares = Vec::from_fn(5, |i| i * i);
    let mut flag = false;
    flag.toggle();
    println!("{squares:?} {flag} {}", "v1.2.3".trim_prefix('v'));

    // Option::map_or_default (1.98) and bool::ok_or (1.98)
    let len = Some("abc").map_or_default(|s| s.len());
    let checked: Result<(), &str> = (len == 3).ok_or("wrong length");
    println!("{len} {checked:?}");

    // DropGuard (1.100)
    let g = DropGuard::new(1, |v| println!("guard released {v}"));
    println!("value {}", *g);
    drop(g);

    // assert_matches! (1.96)
    std::assert_matches!(classify(100), "big"); // a macro at the crate root of std

    // ! coerces to any type, so it fits in any branch
    let n: u8 = if squares.len() == 5 { 7 } else { fail("unreachable") };
    println!("n = {n}");
}
```

```console
$ rustc --edition 2024 -o editions/new_features editions/new_features.rs && editions/new_features
let chain: 42
big zero small
[0, 1, 4, 9, 16] true 1.2.3
3 Ok(())
value 1
guard released 1
n = 7
```

Keeping up: the [Rust blog](https://blog.rust-lang.org) announces each release with the highlights; `rustup update` installs it; the `rust-version` field in `Cargo.toml` documents your minimum supported Rust version (MSRV), and with resolver 3 Cargo prefers dependency versions compatible with it.

## 18. The ecosystem map

Rust's standard library is deliberately small; most functionality lives in crates on [crates.io](https://crates.io). The table lists the widely used choices by domain, with the latest stable version in December 2026 and where this series covers them.

| Domain | Crates (version, December 2026) | In this series |
|---|---|---|
| Serialization | `serde` 1.0.230, `serde_json` 1.0.157, `toml` 1.2, `serde_yaml_ng` 0.10, `csv` 1.4, `bincode` 3.0, `postcard` 1.2, `rmp-serde` 1.3 | [08](08-web-and-services.md), [09](09-cli-and-systems-programming.md) |
| Errors | `thiserror` 2.0 (libraries), `anyhow` 1.0 / `eyre` 0.6 (applications), `miette` 7.6 (diagnostics) | [03](03-std-collections-errors-io.md) |
| Async runtime | `tokio` 1.54, `futures` 0.3, `smol` 2.0, `async-trait` 0.1 | [05](05-concurrency-and-async.md) |
| HTTP server | `axum` 0.8, `actix-web` 4.22, `rocket` 0.5, `hyper` 1.13, `tower` 0.5, `tower-http` 0.7 | [08](08-web-and-services.md) |
| HTTP client | `reqwest` 0.13, `ureq` 3.6 (blocking, small) | [08](08-web-and-services.md) |
| gRPC, messaging | `tonic` 0.14, `prost` 0.14, `async-nats` 0.53, `rdkafka` 0.40, `lapin` 4.13 (RabbitMQ) | [08](08-web-and-services.md) |
| Databases | `sqlx` 0.9, `diesel` 2.4, `sea-orm` 2.0, `rusqlite` 0.43, `redis` 1.8, `mongodb` 3.10 | [08](08-web-and-services.md), [19.4](#194-rusqlite-embedded-sqlite) |
| Validation, API docs | `validator` 0.21, `garde` 0.23, `utoipa` 6.0 (OpenAPI), `aide` 0.15 | [08](08-web-and-services.md) |
| Auth and crypto | `rustls` 0.23, `ring` 0.17, `aws-lc-rs` 1.19, `sha2` 0.11, `argon2` 0.6, `ed25519-dalek` 3.0, `jsonwebtoken` 12 | [08](08-web-and-services.md) |
| Logging, tracing | `tracing` 0.1, `tracing-subscriber` 0.3, `log` 0.4 + `env_logger` 0.11, `opentelemetry` 0.33 | [08](08-web-and-services.md) |
| Configuration | `config` 0.15, `figment` 0.10, `dotenvy` 0.15, `secrecy` 0.10 | [08](08-web-and-services.md) |
| Command line | `clap` 4.6, `dialoguer` 0.12, `indicatif` 0.18, `console`, `owo-colors` | [09](09-cli-and-systems-programming.md) |
| Terminal UI | `ratatui` 0.30, `crossterm` 0.29 | [09](09-cli-and-systems-programming.md) |
| Files and system | `walkdir` 3.0, `ignore` 0.4, `tempfile` 3.27, `notify` 9.0, `directories` 6.0, `memmap2` 0.9, `sysinfo` 0.40 | [03](03-std-collections-errors-io.md), [09](09-cli-and-systems-programming.md) |
| Parallelism, concurrency | `rayon` 1.12, `crossbeam` 0.8, `parking_lot` 0.13, `dashmap` 6.2, `flume` 0.12 | [05](05-concurrency-and-async.md) |
| Caching, rate limiting | `moka` 0.12, `cached` 4.2, `governor` 0.10 | [08](08-web-and-services.md) |
| Text and parsing | `regex` 1.13, `nom` 8.0, `winnow` 1.0, `chumsky` 0.14, `pulldown-cmark` 0.13 | [09](09-cli-and-systems-programming.md), [19.3](#193-nom-parser-combinators) |
| Date and time | `jiff` 1.1, `chrono` 0.4, `time` 0.3 | [03](03-std-collections-errors-io.md) |
| Randomness, ids | `rand` 0.10, `fastrand` 2.5, `uuid` 1.29 | [19.1](#191-rand-random-numbers) |
| Collections and data | `itertools` 0.15, `indexmap` 2.14, `smallvec` 1.16, `arrayvec` 0.7, `hashbrown` 0.17, `bytes` 1.12, `bitflags` 2.13 | [19.2](#192-itertools-and-small-data-crates) |
| Numerics, data frames | `num` 0.4, `ndarray` 0.17, `nalgebra` 0.35, `polars` 0.55, `arrow` 60 | [19.5](#195-polars-data-frames) |
| GUI | `egui`/`eframe` 0.38, `iced` 0.14, `slint` 1.19, `tauri` 2.13, `dioxus` 0.7, `gpui` 0.2 | [19.6](#196-gui-applications) |
| Games and graphics | `bevy` 0.20, `macroquad` 0.4, `wgpu` 31, `winit` 0.30, `glam` 0.34, `rapier3d` 0.36 | [19.7](#197-games-and-the-ecs-bevy) |
| Web front end (WASM) | `leptos` 0.8, `dioxus` 0.7, `yew` 0.23, `wasm-bindgen` 0.2, `web-sys` 0.3 | [07](07-performance-and-low-level.md) |
| Testing | `proptest` 1.12, `quickcheck` 1.1, `insta` 1.49, `mockall` 0.15, `rstest` 0.29, `criterion` 0.8, `divan` 0.1, `wiremock` 0.6, `testcontainers` 0.28 | [04](04-cargo-tooling-testing.md), [08](08-web-and-services.md) |
| Macros | `syn` 3.0, `quote` 1.0, `proc-macro2` 1.0, `paste` 1.0, `derive_more` 2.1, `strum` 0.28 | [06](06-unsafe-ffi-macros.md), [19.2](#192-itertools-and-small-data-crates) |
| FFI and bindings | `bindgen` 0.73, `cbindgen` 0.29, `cxx` 1.0, `pyo3` 0.30, `napi` 3.17 (Node.js), `uniffi` 0.33 (mobile), `libc` 0.2 | [06](06-unsafe-ffi-macros.md), [19.8](#198-python-extensions-with-pyo3) |
| Embedded | `embedded-hal` 1.0, `embassy-executor` 0.10, `rtic` 2.4, `heapless` 0.9, `defmt` 1.2, `probe-rs` 0.32 | [07](07-performance-and-low-level.md) |

### 18.1 Choosing a crate

- **Look at activity and adoption**: recent releases, downloads and reverse dependencies on crates.io, open issues and pull requests in the repository. A crate without releases for two years can still be fine if it is small and done (`dotenvy`, `paste`), but check.
- **Read the docs on [docs.rs](https://docs.rs)**: good documentation with examples is the best quality signal. Check the `features` list on docs.rs too.
- **Curated lists**: [blessed.rs](https://blessed.rs) (recommended crates by task) and [lib.rs](https://lib.rs) (a crates.io front end with rankings and categories).
- **Check the dependency tree** (`cargo tree`) and **security advisories** (`cargo audit`, `cargo deny check`, [guide 04](04-cargo-tooling-testing.md)). Since 1.100, Cargo can also refuse versions published less than a configured time ago ("dependency cooldowns"), a defense against compromised releases.
- **`0.x` is normal.** Many core crates (`tokio-util`, `axum`, `reqwest`, `rand`) are below 1.0. That signals the API may change between minor versions, not poor quality: pin the version, read the changelog when upgrading, and let Dependabot or Renovate propose upgrades.
- **Prefer the ecosystem's common choice** when there is one (serde, tokio, tracing, clap): everything integrates with it, and help is easier to find.

## 19. A tour of more libraries

The libraries that the other guides do not cover in depth, each with a small verified example. Sections 19.1 to 19.4 share one project:

```toml
# file: tour/Cargo.toml
[package]
name = "tour"
version = "0.1.0"
edition = "2024"

[dependencies]
rand = "0.10.4"
itertools = "0.15.0"
nom = "8.0.0"
rusqlite = { version = "0.43.0", features = ["bundled"] }
uuid = { version = "1.29.3", features = ["v4", "v7"] }
indexmap = "2.14.2"
smallvec = "1.16.6"
bytes = "1.12.2"
bitflags = "2.13.2"
strum = { version = "0.28.0", features = ["derive"] }
derive_more = { version = "2.1.1", features = ["display", "from", "add"] }
```

### 19.1 rand: random numbers

`rand` 0.10 splits its API in two traits: `Rng` (the core trait that generators implement) and **`RngExt`** (the convenience methods you call, such as `random_range`), so you `use rand::RngExt`. A seeded generator gives reproducible sequences, which is what you want in tests and simulations; `rand::rng()` gives a fast, automatically seeded generator for everything else.

```rust
// file: tour/src/bin/rand_demo.rs
use rand::rngs::StdRng;
use rand::seq::{IndexedRandom, SliceRandom};
use rand::{RngExt, SeedableRng};

fn main() {
    // Reproducible: same seed, same sequence (on the same rand version)
    let mut rng = StdRng::seed_from_u64(42);
    let die: u8 = rng.random_range(1..=6);
    let x: f64 = rng.random(); // uniform in [0, 1)
    let coin = rng.random_bool(0.5);
    let mut deck: Vec<u32> = (1..=10).collect();
    deck.shuffle(&mut rng);
    let pick = ["apple", "pear", "plum"].choose(&mut rng);
    println!("die={die} x={x:.3} coin={coin}");
    println!("deck={deck:?} pick={pick:?}");

    // Not reproducible: the thread-local generator, seeded from the OS
    let mut r = rand::rng();
    let n: u32 = r.random_range(0..100);
    println!("0 <= n < 100: {}", n < 100);
}
```

```console
$ cd tour
$ cargo run -q --bin rand_demo
die=1 x=0.249 coin=false
deck=[10, 9, 2, 6, 7, 3, 4, 1, 8, 5] pick=Some("plum")
0 <= n < 100: true
```

`StdRng` is a cryptographically strong generator (ChaCha); the documentation does not promise that its output stays the same across `rand` versions, so pin the version or use a named algorithm crate (`rand_chacha`, `rand_pcg`) when you store seeds. For security-sensitive values (tokens, keys), use `rand::rng()` or the operating system directly (`getrandom`); never a seeded generator. `fastrand` is a tiny, fast non-cryptographic alternative.

### 19.2 itertools and small data crates

[`itertools`](https://docs.rs/itertools) adds iterator adapters that `std` does not have (an extension trait, [section 9](#9-extension-traits)). The other crates here are small, widely used building blocks.

```rust
// file: tour/src/bin/data_crates.rs
use bitflags::bitflags;
use bytes::{Buf, BufMut, BytesMut};
use derive_more::{Add, Display, From};
use indexmap::IndexMap;
use itertools::Itertools;
use smallvec::{SmallVec, smallvec};
use strum::{EnumIter, EnumString, IntoEnumIterator};

#[derive(Debug, Clone, Copy, PartialEq, strum::Display, EnumString, EnumIter)]
#[strum(serialize_all = "snake_case")]
enum Status {
    New,
    Paid,
    Shipped,
}

bitflags! {
    #[derive(Debug, Clone, Copy, PartialEq, Eq)]
    struct Perms: u8 {
        const READ = 0b001;
        const WRITE = 0b010;
        const ADMIN = 0b100;
    }
}

// derive_more: derives for common traits std does not derive
#[derive(Debug, Clone, Copy, PartialEq, Add, Display, From)]
#[display("{_0} cents")]
struct Cents(i64);

fn main() {
    // itertools: grouping, joining, combinations, sorting by key, deduplication
    let orders = [("ada", 25), ("bob", 9), ("ada", 41), ("eve", 3), ("bob", 1)];
    let by_customer = orders.iter().into_group_map_by(|(c, _)| *c);
    for (c, list) in by_customer.iter().sorted_by_key(|(c, _)| **c) {
        println!("{c}: {}", list.iter().map(|(_, n)| n).join(" + "));
    }
    println!("{:?}", [3, 1, 3, 2, 1].into_iter().unique().sorted().collect_vec());
    println!("{:?}", ["a", "b", "c"].iter().array_combinations::<2>().collect_vec());
    println!("{:?}", (1..=7).chunks(3).into_iter().map(|c| c.sum::<i32>()).collect_vec());
    let (min, max) = [4, 9, 2, 7].iter().minmax().into_option().unwrap();
    println!("min {min} max {max}");

    // strum: enum <-> string, iterate over variants
    let all: Vec<String> = Status::iter().map(|s| s.to_string()).collect();
    println!("{all:?} {:?}", "paid".parse::<Status>());

    // bitflags: type-safe bit sets
    let p = Perms::READ | Perms::WRITE;
    println!("{p:?} contains WRITE: {} admin: {}", p.contains(Perms::WRITE), p.contains(Perms::ADMIN));

    // indexmap: a HashMap that remembers insertion order
    let mut m = IndexMap::new();
    for k in ["zeta", "alpha", "mid"] {
        m.insert(k, k.len());
    }
    println!("{m:?}");

    // smallvec: up to N items inline, on the heap only beyond that
    let mut v: SmallVec<[u32; 4]> = smallvec![1, 2, 3];
    println!("inline: {}", !v.spilled());
    v.extend([4, 5]);
    println!("after 5 items, spilled to the heap: {}", v.spilled());

    // bytes: cheap-to-clone byte buffers (used by tokio, hyper, tonic)
    let mut buf = BytesMut::with_capacity(16);
    buf.put_u16(0xCAFE);
    buf.put_slice(b"hi");
    let mut frozen = buf.freeze(); // Bytes: immutable, clone = refcount bump
    let copy = frozen.clone();
    println!("{:#x} {:?} len={}", frozen.get_u16(), &frozen[..], copy.len());

    // derive_more
    let total = Cents(1250) + Cents::from(300);
    println!("{total}");

    // uuid: random (v4) and time-ordered (v7, good as database keys)
    let id = uuid::Uuid::now_v7();
    println!("uuid version {} string length {}", id.get_version_num(), id.to_string().len());
}
```

```console
$ cd tour
$ cargo run -q --bin data_crates
ada: 25 + 41
bob: 9 + 1
eve: 3
[1, 2, 3]
[["a", "b"], ["a", "c"], ["b", "c"]]
[6, 15, 7]
min 2 max 9
["new", "paid", "shipped"] Ok(Paid)
Perms(READ | WRITE) contains WRITE: true admin: false
{"zeta": 4, "alpha": 5, "mid": 3}
inline: true
after 5 items, spilled to the heap: true
0xcafe [104, 105] len=4
1550 cents
uuid version 7 string length 36
```

### 19.3 nom: parser combinators

[`nom`](https://docs.rs/nom) builds parsers from small functions combined with combinators. It is the classic choice for binary formats and small text grammars; [`winnow`](https://docs.rs/winnow) is a fork with a similar style and friendlier errors, and [`chumsky`](https://docs.rs/chumsky) focuses on error recovery for programming languages. Since nom 8, parsers are values implementing the `Parser` trait and are run with `.parse(input)`.

```rust
// file: tour/src/bin/nom_demo.rs
use nom::{
    IResult, Parser,
    branch::alt,
    bytes::complete::{tag, take_while1},
    character::complete::{char, digit1, space0, space1},
    combinator::{map_res, opt, recognize},
    multi::separated_list1,
    sequence::{preceded, separated_pair},
};

#[derive(Debug, PartialEq)]
struct Line {
    sku: String,
    quantity: u32,
    price_cents: u64,
}

// "BOOK-12"
fn sku(input: &str) -> IResult<&str, &str> {
    recognize(separated_pair(take_while1(|c: char| c.is_ascii_uppercase()), char('-'), digit1)).parse(input)
}

// "12.50" or "12" -> cents
fn price(input: &str) -> IResult<&str, u64> {
    let (rest, (whole, frac)) = (
        map_res(digit1, str::parse::<u64>),
        opt(preceded(char('.'), map_res(digit1, str::parse::<u64>))),
    )
        .parse(input)?;
    Ok((rest, whole * 100 + frac.unwrap_or(0)))
}

// "BOOK-12 x3 @12.50" (the quantity defaults to 1)
fn line(input: &str) -> IResult<&str, Line> {
    let (rest, (sku, qty, _, p)) = (
        sku,
        opt(preceded((space1, alt((tag("x"), tag("×")))), map_res(digit1, str::parse::<u32>))),
        (space1, char('@')),
        price,
    )
        .parse(input)?;
    Ok((rest, Line { sku: sku.to_string(), quantity: qty.unwrap_or(1), price_cents: p }))
}

// several lines separated by ";"
fn order(input: &str) -> IResult<&str, Vec<Line>> {
    separated_list1((space0, char(';'), space0), line).parse(input)
}

fn main() {
    println!("{:?}", line("BOOK-12 x3 @12.50"));
    println!("{:?}", order("BOOK-12 x3 @12.50; PEN-7 @0.99 ;MUG-1 x2 @8"));
    // Errors say where parsing stopped and which parser failed
    println!("{:?}", line("book-12 x3 @12.50"));
    println!("{:?}", line("BOOK-12 x3 12.50"));
}
```

```console
$ cd tour
$ cargo run -q --bin nom_demo
Ok(("", Line { sku: "BOOK-12", quantity: 3, price_cents: 1250 }))
Ok(("", [Line { sku: "BOOK-12", quantity: 3, price_cents: 1250 }, Line { sku: "PEN-7", quantity: 1, price_cents: 99 }, Line { sku: "MUG-1", quantity: 2, price_cents: 800 }]))
Err(Error(Error { input: "book-12 x3 @12.50", code: TakeWhile1 }))
Err(Error(Error { input: "12.50", code: Char }))
```

`IResult<I, O>` is `Result<(remaining_input, output), Err<Error<I>>>`: every parser returns what it did not consume, so combinators can chain them. Tuples of parsers parse in sequence; `alt` tries alternatives; `opt`, `map_res`, `preceded`, `separated_list1` compose. For large grammars, a parser generator (`pest`, `lalrpop`) or a hand-written recursive-descent parser may be clearer.

### 19.4 rusqlite: embedded SQLite

For a local database in a CLI or desktop application, [`rusqlite`](https://docs.rs/rusqlite) is the direct, synchronous route. The `bundled` feature compiles SQLite into the program, so there is no system library to install.

```rust
// file: tour/src/bin/sqlite_demo.rs
use rusqlite::{Connection, OptionalExtension, params};

#[derive(Debug)]
struct Note {
    id: i64,
    title: String,
    pinned: bool,
}

fn main() -> rusqlite::Result<()> {
    let mut conn = Connection::open_in_memory()?; // or Connection::open("notes.db")
    conn.execute_batch(
        "CREATE TABLE notes (
            id     INTEGER PRIMARY KEY,
            title  TEXT NOT NULL,
            pinned INTEGER NOT NULL DEFAULT 0
        );",
    )?;

    // A transaction: all inserts or none. Parameters are always bound, never formatted in.
    let tx = conn.transaction()?;
    for (title, pinned) in [("Buy milk", false), ("Learn Rust", true), ("Call Ann", false)] {
        tx.execute("INSERT INTO notes (title, pinned) VALUES (?1, ?2)", params![title, pinned])?;
    }
    tx.commit()?;

    // Map rows to structs
    let mut stmt = conn.prepare("SELECT id, title, pinned FROM notes WHERE title LIKE ?1 ORDER BY id")?;
    let notes = stmt
        .query_map(["%a%"], |row| Ok(Note { id: row.get(0)?, title: row.get(1)?, pinned: row.get("pinned")? }))?
        .collect::<rusqlite::Result<Vec<Note>>>()?;
    for n in &notes {
        println!("{} {} {}", n.id, n.title, if n.pinned { "(pinned)" } else { "" });
    }

    // A single value; optional() turns "no rows" into None
    let count: i64 = conn.query_row("SELECT count(*) FROM notes", [], |r| r.get(0))?;
    let missing: Option<String> = conn.query_row("SELECT title FROM notes WHERE id = ?1", [99], |r| r.get(0)).optional()?;
    println!("{count} notes, id 99: {missing:?}");
    let version: String = conn.query_row("SELECT sqlite_version()", [], |r| r.get(0))?;
    println!("bundled SQLite 3: {}", version.starts_with("3."));
    Ok(())
}
```

```console
$ cd tour
$ cargo run -q --bin sqlite_demo
2 Learn Rust (pinned)
3 Call Ann
3 notes, id 99: None
bundled SQLite 3: true
```

For async services, use SQLx with SQLite instead ([guide 08](08-web-and-services.md)); `rusqlite` calls block the thread.

### 19.5 Polars: data frames

[Polars](https://pola.rs) is a fast data-frame library (the Rust core of the Python package of the same name) built on Apache Arrow memory. Its *lazy* API builds a query plan that is optimized before it runs. It is a large dependency: the first build takes a few minutes, and features select what is compiled (`lazy`, `csv`, `parquet`, `json`, `temporal`...).

```toml
# file: polars-demo/Cargo.toml
[package]
name = "polars-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
polars = { version = "0.55.2", features = ["lazy"] }
```

```rust
// file: polars-demo/src/main.rs
use polars::prelude::*;

fn main() -> PolarsResult<()> {
    let orders = df!(
        "customer" => ["ada", "bob", "ada", "eve", "bob", "ada"],
        "status"   => ["paid", "new", "paid", "paid", "paid", "new"],
        "total"    => [25.0, 9.5, 41.0, 3.0, 12.5, 7.0],
    )?;
    println!("{orders}");

    // Lazy query: filter, group, aggregate, sort; optimized as a whole, then collected
    let summary = orders
        .clone()
        .lazy()
        .filter(col("status").eq(lit("paid")))
        .group_by([col("customer")])
        .agg([col("total").sum().alias("revenue"), col("total").count().alias("orders")])
        .sort(["revenue"], SortMultipleOptions::default().with_order_descending(true))
        .collect()?;
    println!("{summary}");

    // Eager access to a column
    let total: f64 = orders.column("total")?.f64()?.sum().unwrap_or(0.0);
    println!("total of all orders: {total}");
    Ok(())
}
```

```console
$ cd polars-demo
$ cargo run -q
shape: (6, 3)
┌──────────┬────────┬───────┐
│ customer ┆ status ┆ total │
│ ---      ┆ ---    ┆ ---   │
│ str      ┆ str    ┆ f64   │
╞══════════╪════════╪═══════╡
│ ada      ┆ paid   ┆ 25.0  │
│ bob      ┆ new    ┆ 9.5   │
│ ada      ┆ paid   ┆ 41.0  │
│ eve      ┆ paid   ┆ 3.0   │
│ bob      ┆ paid   ┆ 12.5  │
│ ada      ┆ new    ┆ 7.0   │
└──────────┴────────┴───────┘
shape: (3, 3)
┌──────────┬─────────┬────────┐
│ customer ┆ revenue ┆ orders │
│ ---      ┆ ---     ┆ ---    │
│ str      ┆ f64     ┆ u32    │
╞══════════╪═════════╪════════╡
│ ada      ┆ 66.0    ┆ 2      │
│ bob      ┆ 12.5    ┆ 1      │
│ eve      ┆ 3.0     ┆ 1      │
└──────────┴─────────┴────────┘
total of all orders: 98
```

Alternatives: `arrow` (the raw columnar format), `datafusion` (SQL on Arrow), `ndarray` (n-dimensional arrays, NumPy-like), `nalgebra` (linear algebra).

### 19.6 GUI applications

Rust has several mature GUI toolkits, with different models:

| Toolkit | Model | Rendering | Good for |
|---|---|---|---|
| [`egui`](https://docs.rs/egui) + `eframe` | immediate mode: the UI is a function called every frame | OpenGL/wgpu; also web (WASM) | tools, debug UIs, editors, quick internal apps |
| [`iced`](https://docs.rs/iced) | Elm architecture: state, messages, `update`, `view` | wgpu or software | classic retained-style desktop apps |
| [`slint`](https://slint.dev) | declarative `.slint` markup language + Rust logic | own renderer; also embedded/MCU | desktop and embedded devices |
| [`tauri`](https://tauri.app) | web front end (HTML/JS/any framework) + Rust back end | the system webview | apps with a web UI and native capabilities, small binaries |
| [`dioxus`](https://dioxuslabs.com) | React-like components | webview, web, native (in progress) | apps sharing code between web and desktop |
| `gtk4-rs`, `gpui` | GTK bindings / Zed's GPU UI framework | native | Linux desktop integration / high-performance editors |

This machine has no display, so the GUI programs below are **built but not run as windows**. What *can* run headlessly is the application logic, and egui even has a test harness that drives the UI itself.

**egui.** An immediate-mode UI is plain code: every frame, `update` describes the widgets, and a widget call returns whether it was clicked. The state is an ordinary struct.

```toml
# file: egui-demo/Cargo.toml
[package]
name = "egui-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
eframe = "0.38.0"

[dev-dependencies]
egui_kittest = "0.38.0"
```

```rust
// file: egui-demo/src/lib.rs
/// The application state: an order line being edited.
#[derive(Default)]
pub struct OrderApp {
    pub sku: String,
    pub quantity: u32,
    pub unit_price_cents: u64,
}

impl OrderApp {
    pub fn total_text(&self) -> String {
        let cents = self.quantity as u64 * self.unit_price_cents;
        format!("Total: {}.{:02} EUR", cents / 100, cents % 100)
    }

    /// The whole UI. Called every frame; widgets return what the user did.
    pub fn show(&mut self, ui: &mut eframe::egui::Ui) {
        ui.heading("New order line");
        ui.horizontal(|ui| {
            let label = ui.label("SKU");
            // Tie the text field to its label: screen readers (and the test harness) need a name
            ui.text_edit_singleline(&mut self.sku).labelled_by(label.id);
        });
        ui.horizontal(|ui| {
            if ui.button("-").clicked() && self.quantity > 0 {
                self.quantity -= 1;
            }
            ui.label(format!("Quantity: {}", self.quantity));
            if ui.button("+").clicked() {
                self.quantity += 1;
            }
        });
        ui.label(self.total_text());
    }
}

// eframe 0.38: App::ui receives the root Ui (older versions had update(ctx, frame))
impl eframe::App for OrderApp {
    fn ui(&mut self, ui: &mut eframe::egui::Ui, _frame: &mut eframe::Frame) {
        eframe::egui::Frame::central_panel(ui.style()).show(ui, |ui| self.show(ui));
    }
}
```

```rust
// file: egui-demo/src/main.rs
// Not run here (no display): opens a native window with the UI from lib.rs.
fn main() -> eframe::Result {
    let app = egui_demo::OrderApp { sku: "BOOK-12".into(), quantity: 1, unit_price_cents: 1250 };
    eframe::run_native("Orders", eframe::NativeOptions::default(), Box::new(|_cc| Ok(Box::new(app))))
}
```

[`egui_kittest`](https://docs.rs/egui_kittest) runs the UI without a window and finds widgets through the accessibility tree, so a test can click buttons by label and read text, like a browser test. It also checks accessibility: the first version of this example used a bare `text_edit_singleline` and the test failed with `1 widget(s) lack accessible name ... TextInput`, which is why the field above is `labelled_by` its label.

```rust
// file: egui-demo/tests/ui.rs
use egui_demo::OrderApp;
use egui_kittest::{Harness, kittest::Queryable};

#[test]
fn plus_and_minus_buttons_change_the_total() {
    let app = OrderApp { sku: "BOOK-12".into(), quantity: 1, unit_price_cents: 1250 };
    let mut harness = Harness::new_ui_state(|ui, app: &mut OrderApp| app.show(ui), app);

    harness.get_by_label("+").click();
    harness.run(); // process the click and render the next frame
    harness.get_by_label("+").click();
    harness.run();
    assert_eq!(harness.state().quantity, 3);
    harness.get_by_label("Total: 37.50 EUR"); // panics if no such widget

    harness.get_by_label("-").click();
    harness.run();
    assert_eq!(harness.state().total_text(), "Total: 25.00 EUR");
}
```

```console
$ cd egui-demo
$ cargo build -q && echo "GUI binary built (not run: no display)"
GUI binary built (not run: no display)
$ cargo test -q --test ui 2>&1 | grep 'test result'
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>s
```

**Iced.** The Elm architecture separates a pure `update(state, message)` from a `view(state)` that describes widgets and the messages they emit. Because `update` is a plain function, the logic is unit-testable without any window.

```toml
# file: iced-demo/Cargo.toml
[package]
name = "iced-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
iced = "0.14.0"
```

```rust
// file: iced-demo/src/main.rs
use iced::widget::{button, column, row, text};
use iced::{Element, Task};

#[derive(Default)]
struct Cart {
    quantity: u32,
    unit_price_cents: u64,
}

#[derive(Debug, Clone, Copy)]
enum Message {
    Increment,
    Decrement,
}

fn update(cart: &mut Cart, message: Message) -> Task<Message> {
    match message {
        Message::Increment => cart.quantity += 1,
        Message::Decrement => cart.quantity = cart.quantity.saturating_sub(1),
    }
    Task::none()
}

fn view(cart: &Cart) -> Element<'_, Message> {
    let total = cart.quantity as u64 * cart.unit_price_cents;
    column![
        row![button("-").on_press(Message::Decrement), text(cart.quantity), button("+").on_press(Message::Increment)],
        text(format!("Total: {}.{:02} EUR", total / 100, total % 100)),
    ]
    .into()
}

// Not run here (no display)
fn main() -> iced::Result {
    iced::application(|| Cart { quantity: 1, unit_price_cents: 1250 }, update, view).title("Cart").run()
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn update_is_pure_logic() {
        let mut cart = Cart { quantity: 0, unit_price_cents: 100 };
        let _ = update(&mut cart, Message::Decrement); // does not underflow
        let _ = update(&mut cart, Message::Increment);
        let _ = update(&mut cart, Message::Increment);
        assert_eq!(cart.quantity, 2);
    }
}
```

```console
$ cd iced-demo
$ cargo build -q && echo "GUI binary built (not run: no display)"
GUI binary built (not run: no display)
$ cargo test -q 2>&1 | grep 'test result'
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>s
```

**Slint, Tauri and Dioxus** (not built here). Slint describes the UI in its own markup, compiled by a build script or the `slint!` macro, with callbacks implemented in Rust:

```rust
// Not built here: Slint 1.19.
slint::slint! {
    export component Cart inherits Window {
        in-out property <int> quantity: 1;
        callback add();
        VerticalLayout {
            Text { text: "Quantity: \{quantity}"; }
            Button { text: "+"; clicked => { root.add(); } }
        }
    }
}

fn main() -> Result<(), slint::PlatformError> {
    let ui = Cart::new()?;
    let weak = ui.as_weak();
    ui.on_add(move || {
        let ui = weak.unwrap();
        ui.set_quantity(ui.get_quantity() + 1);
    });
    ui.run()
}
```

Tauri apps are created with `cargo create-tauri-app` (or `npm create tauri-app`): a web front end in `src/` and a Rust back end in `src-tauri/`, where `#[tauri::command]` functions are callable from JavaScript with `invoke("name", { args })`. Tauri 2 also targets Android and iOS. It needs the system webview (WebKitGTK on Linux), which is why it is not built here. Dioxus apps are written as components with an `rsx!` macro and run on the web (WASM), desktop (webview) or mobile with `dx serve`.

### 19.7 Games and the ECS: Bevy

[Bevy](https://bevyengine.org) is a data-driven game engine built around an **ECS** (Entity Component System): *entities* are ids, *components* are plain structs attached to them, and *systems* are functions that query components. The scheduler runs systems in parallel when their queries do not conflict. The full engine (rendering, audio, windowing) is a large build and needs a display; the ECS is a separate crate, `bevy_ecs`, which runs anywhere, so the example uses it headlessly:

```toml
# file: ecs-demo/Cargo.toml
[package]
name = "ecs-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
bevy_ecs = "0.20.1"
```

```rust
// file: ecs-demo/src/main.rs
use bevy_ecs::prelude::*;

#[derive(Component, Debug)]
struct Position(f32, f32);

#[derive(Component)]
struct Velocity(f32, f32);

#[derive(Component)]
struct Name(&'static str);

#[derive(Resource, Default)]
struct Tick(u32);

// Systems are plain functions; their parameters declare what they access
fn movement(mut query: Query<(&mut Position, &Velocity)>) {
    for (mut pos, vel) in &mut query {
        pos.0 += vel.0;
        pos.1 += vel.1;
    }
}

fn advance(mut tick: ResMut<Tick>) {
    tick.0 += 1;
}

fn report(tick: Res<Tick>, query: Query<(&Name, &Position)>) {
    let mut rows: Vec<String> = query.iter().map(|(n, p)| format!("{}=({:.0},{:.0})", n.0, p.0, p.1)).collect();
    rows.sort();
    println!("tick {}: {}", tick.0, rows.join(" "));
}

fn main() {
    let mut world = World::new();
    world.init_resource::<Tick>();
    world.spawn((Name("ship"), Position(0.0, 0.0), Velocity(1.0, 2.0)));
    world.spawn((Name("rock"), Position(10.0, 10.0), Velocity(-1.0, 0.0)));
    world.spawn((Name("station"), Position(5.0, 5.0))); // no Velocity: movement skips it

    let mut schedule = Schedule::default();
    schedule.add_systems((advance, movement, report.after(movement).after(advance)));
    for _ in 0..3 {
        schedule.run(&mut world); // one frame
    }
}
```

```console
$ cd ecs-demo
$ cargo run -q
tick 1: rock=(9,10) ship=(1,2) station=(5,5)
tick 2: rock=(8,10) ship=(2,4) station=(5,5)
tick 3: rock=(7,10) ship=(3,6) station=(5,5)
```

In a full Bevy app, `App::new().add_plugins(DefaultPlugins).add_systems(Update, movement).run()` opens a window and runs the same kind of systems every frame, with rendering, input and audio as more systems and resources. For simpler 2D games, `macroquad` is a much smaller dependency; `wgpu` is the portable GPU API underneath Bevy, Iced and egui.

### 19.8 Python extensions with PyO3

[PyO3](https://pyo3.rs) writes Python modules in Rust (and embeds Python in Rust programs); [maturin](https://www.maturin.rs) builds and packages them as wheels. A Rust function annotated with `#[pyfunction]` becomes a Python function, with arguments and return values converted automatically.

```toml
# file: pyo3-demo/Cargo.toml
[package]
name = "orders_ext"
version = "0.1.0"
edition = "2024"

[lib]
crate-type = ["cdylib"] # a shared library that Python can import

[dependencies]
pyo3 = "0.30.1"
```

```rust
// file: pyo3-demo/src/lib.rs
use pyo3::exceptions::PyValueError;
use pyo3::prelude::*;

/// Total in cents of (quantity, unit_price_cents) pairs.
#[pyfunction]
fn total_cents(lines: Vec<(u32, u64)>) -> u64 {
    lines.iter().map(|(q, p)| *q as u64 * p).sum()
}

/// Parses "BOOK-12" into ("BOOK", 12); raises ValueError otherwise.
#[pyfunction]
fn parse_sku(sku: &str) -> PyResult<(String, u32)> {
    let (prefix, number) = sku
        .split_once('-')
        .ok_or_else(|| PyValueError::new_err(format!("invalid SKU {sku:?}")))?;
    let n = number.parse().map_err(|e| PyValueError::new_err(format!("invalid SKU number: {e}")))?;
    Ok((prefix.to_string(), n))
}

/// A Rust struct exposed as a Python class
#[pyclass]
struct Cart {
    #[pyo3(get)]
    items: u32,
}

#[pymethods]
impl Cart {
    #[new]
    fn new() -> Self {
        Cart { items: 0 }
    }
    fn add(&mut self, n: u32) {
        self.items += n;
    }
}

/// The module: its name must match the library name in Cargo.toml
#[pymodule]
fn orders_ext(m: &Bound<'_, PyModule>) -> PyResult<()> {
    m.add_function(wrap_pyfunction!(total_cents, m)?)?;
    m.add_function(wrap_pyfunction!(parse_sku, m)?)?;
    m.add_class::<Cart>()?;
    Ok(())
}
```

```python
# file: pyo3-demo/try_it.py
import orders_ext

print(orders_ext.total_cents([(2, 1250), (1, 300)]))
print(orders_ext.parse_sku("BOOK-12"))
try:
    orders_ext.parse_sku("nonsense")
except ValueError as e:
    print("ValueError:", e)
cart = orders_ext.Cart()
cart.add(3)
print("cart items:", cart.items)
```

The normal workflow is `maturin develop` (build and install into the active virtualenv) or `maturin build --release` (build a wheel). To keep this machine's Python untouched, the guide builds the shared library with Cargo and imports it directly: on Linux, an extension module is just the `.so` file renamed to the module name. PyO3 finds the Python interpreter at build time (here Python 3.13, without development headers, which PyO3 does not need). One detail matters: an extension module must **not** link against `libpython` (the interpreter that loads it provides the symbols). maturin arranges that automatically; with plain Cargo, set `PYO3_BUILD_EXTENSION_MODULE=1`, which replaced the deprecated `extension-module` Cargo feature. Without it, the build fails with `unable to find library -lpython3.13` on a machine without the Python development files.

```console
$ cd pyo3-demo
$ PYO3_BUILD_EXTENSION_MODULE=1 cargo build -q --release
$ cp "$(cargo metadata --format-version 1 --no-deps | python3 -c 'import json,sys; print(json.load(sys.stdin)["target_directory"])')/release/liborders_ext.so" orders_ext.so
$ python3 try_it.py
2800
('BOOK', 12)
ValueError: invalid SKU "nonsense"
cart items: 3
```

The GIL (Global Interpreter Lock) is held while Rust code runs in a `#[pyfunction]`; release it for long computations with `py.detach(|| ...)` so other Python threads can run, and consider `rayon` inside for parallelism Python cannot do. For Node.js the equivalent is `napi-rs`; for Kotlin/Swift mobile bindings, `uniffi`.

## 20. Learning resources

### Official, free

| Resource | What it is |
|---|---|
| [The Rust Programming Language](https://doc.rust-lang.org/book/) ("the Book") | the standard introduction; also installed locally (`rustup doc --book`) |
| [Rust by Example](https://doc.rust-lang.org/rust-by-example/) | runnable examples for each feature |
| [Rustlings](https://github.com/rust-lang/rustlings) | small exercises to fix in your editor, with hints |
| [Standard library docs](https://doc.rust-lang.org/std/) | every `std` type and trait, with examples (`rustup doc --std` works offline) |
| [The Rust Reference](https://doc.rust-lang.org/reference/) | the precise language definition |
| [The Cargo Book](https://doc.rust-lang.org/cargo/) | everything about Cargo |
| [The Edition Guide](https://doc.rust-lang.org/edition-guide/) | what each edition changed and how to migrate |
| [The Rustonomicon](https://doc.rust-lang.org/nomicon/) | unsafe Rust in depth |
| [Asynchronous Programming in Rust](https://rust-lang.github.io/async-book/) | the async book |
| [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) | library design checklist ([section 13](#13-api-design-guidelines)) |
| [Rust Compiler Error Index](https://doc.rust-lang.org/error_codes/) | every error code explained (also `rustc --explain`) |
| [Clippy lints](https://rust-lang.github.io/rust-clippy/) | searchable list of every lint, with examples |
| [The Rust Performance Book](https://nnethercote.github.io/perf-book/) | practical optimization |
| [Rust Design Patterns](https://rust-unofficial.github.io/patterns/) | idioms, patterns and anti-patterns (community book) |
| [Rust Playground](https://play.rust-lang.org/) | run and share Rust in the browser, with the top crates available |
| [Tokio tutorial](https://tokio.rs/tokio/tutorial) | async, hands-on |
| [Comprehensive Rust](https://google.github.io/comprehensive-rust/) | Google's multi-day course, also for Android and bare-metal |
| [Release notes](https://doc.rust-lang.org/releases.html) and [blog](https://blog.rust-lang.org) | what changed in each release |

### Books

- *Programming Rust*, 2nd edition (Blandy, Orendorff, Tindall): thorough and precise.
- *Rust for Rustaceans* (Jon Gjengset): intermediate to advanced, the "second book".
- *Rust Atomics and Locks* (Mara Bos): concurrency primitives from the ground up; free online.
- *Zero To Production in Rust* (Luca Palmieri): building a real web service ([guide 08](08-web-and-services.md) territory).
- *Effective Rust* (David Drysdale): specific ways to improve your code; free online.
- *Rust in Action* (Tim McNamara): systems programming projects.

### Community

- [users.rust-lang.org](https://users.rust-lang.org/): the help forum, friendly to beginners; post a minimal Playground link.
- [This Week in Rust](https://this-week-in-rust.org/): the weekly newsletter.
- The official Rust Discord and Zulip, and the `r/rust` subreddit.
- Talks: RustConf, EuroRust and RustNation recordings on YouTube; Jon Gjengset's "Crust of Rust" streams for deep dives.

### A learning path through this series

1. **Foundations**: [guide 01](01-language-basics-and-ownership.md), with Rustlings alongside. Write small command-line programs.
2. **Abstraction**: [guides 02](02-traits-generics-lifetimes.md) and [03](03-std-collections-errors-io.md). Build a library with traits, generics, error types and tests ([guide 04](04-cargo-tooling-testing.md)).
3. **A real project** in your domain: a web API ([guide 08](08-web-and-services.md)), a CLI or TUI ([guide 09](09-cli-and-systems-programming.md)), a GUI tool ([section 19.6](#196-gui-applications)).
4. **Concurrency and async**: [guide 05](05-concurrency-and-async.md).
5. **Going deeper**: [guides 06](06-unsafe-ffi-macros.md) and [07](07-performance-and-low-level.md): read the standard library's source, write a `macro_rules!` DSL, a small unsafe data structure tested under Miri.

The fastest way to learn Rust is to write it: pick a project slightly beyond your comfort zone, let the compiler teach you, and read every error message to the end.

## 21. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Fighting the borrow checker with `clone()` everywhere or `Rc<RefCell<T>>` by default | slow, noisy code, run-time borrow panics | restructure ownership first ([15.7](#157-when-you-are-stuck-with-the-borrow-checker)) |
| Porting class hierarchies | traits with many methods, `Box<dyn Base>` everywhere, downcasting | enums for closed sets, composition, small traits |
| Stringly-typed APIs | invalid values deep in the code, repeated validation | newtypes and enums; parse at the boundary |
| `bool` and `Option` parameters | unreadable calls like `connect(true, None, false)` | enums, options structs, builders |
| `unwrap()` in library code | panics in users' programs | return `Result`; `expect("why it cannot fail")` only for true invariants |
| Returning `impl Trait` from branches with different types | E0308 "`if` and `else` have incompatible types" | `Box<dyn Trait>`, an enum, or `Either` |
| `Deref` on newtypes for convenience | leaked inner API, confusing method resolution | forwarding methods, `AsRef` |
| Public struct fields in a library | every new field is a breaking change | private fields with constructors and accessors, `#[non_exhaustive]` |
| Missing common traits on public types | users cannot put your types in `HashMap`s or print them, and cannot add the impls (orphan rule) | derive `Debug`, `Clone`, `PartialEq`, `Eq`, `Hash`, `Default` where they make sense |
| `let _ = guard;` | the guard (lock, timer, transaction) is dropped immediately | `let _guard = ...;` |
| `RefCell` borrow held too long | `already borrowed: BorrowMutError` panic | shorten borrows; copy values out |
| Large `match` with `_ =>` on your own enums | new variants silently ignored | list variants explicitly |
| Ignoring `cargo clippy` | non-idiomatic code, subtle bugs | run it in CI with `-D warnings` |
| Old answers online | advice about `extern crate`, `try!`, `lazy_static`, `failure`, `async-trait` for every trait | check the date; prefer `std::sync::LazyLock`, `?`, `thiserror`/`anyhow`, native `async fn` in traits |
| Error codes changed between versions | searching E0412 finds nothing new | the message text matters more than the code; `rustc --explain` says when a code is retired |
| Upgrading the edition by hand | subtle behavior changes (closure captures, `if let` drop order) | `cargo fix --edition`, then review and test |

## 22. Cheat sheet for the whole series

### Syntax at a glance

```rust
use std::collections::HashMap;
use std::fmt::Display;

const LIMIT: u32 = 10;                                // constant (inlined)
static NAME: &str = "app";                            // static (one address)

#[derive(Debug, Clone, PartialEq)]
struct Point { x: f64, y: f64 }                       // struct
struct Meters(f64);                                   // tuple struct / newtype
enum Shape { Circle(f64), Rect { w: f64, h: f64 } }   // enum with data

trait Area { fn area(&self) -> f64; }                 // trait
impl Area for Shape {
    fn area(&self) -> f64 {
        match self {
            Shape::Circle(r) => std::f64::consts::PI * r * r,
            Shape::Rect { w, h } => w * h,
        }
    }
}
impl Point { fn new(x: f64, y: f64) -> Self { Self { x, y } } }

fn largest<T: PartialOrd + Copy>(xs: &[T]) -> Option<T> { xs.iter().copied().reduce(|a, b| if b > a { b } else { a }) }
fn show(items: &[impl Display]) -> String { items.iter().map(|i| i.to_string()).collect::<Vec<_>>().join(",") }
fn longest<'a>(a: &'a str, b: &'a str) -> &'a str { if a.len() >= b.len() { a } else { b } }
fn parse(s: &str) -> Result<i32, std::num::ParseIntError> { Ok(s.trim().parse::<i32>()? * 2) }

fn main() {
    let x = 5; let mut y = 10; y += x;                // bindings
    let v = vec![1, 2, 3]; let s = String::from("hi"); let slice = &v[1..];
    let mut map = HashMap::new(); map.insert("k", 1);
    let doubled: Vec<i32> = v.iter().map(|n| n * 2).collect();
    for (i, n) in v.iter().enumerate() { print!("{i}:{n} "); }
    let found = loop { y += 1; if y > 20 { break y; } };
    if let Some(first) = v.first() { println!("{first}"); }
    let Some(last) = v.last() else { return };
    match parse("21") { Ok(n) if n > 40 => {}, Ok(_) => {}, Err(e) => eprintln!("{e}") }
    let boxed: Box<dyn Area> = Box::new(Shape::Circle(1.0));
    println!("{s} {slice:?} {map:?} {doubled:?} {found} {last} {:.2} {:?} {}",
             boxed.area(), largest(&v), show(&v));
    let _ = (Point::new(0.0, 0.0), Meters(1.0), longest("a", "b"), LIMIT, NAME);
}
```

### Ownership and borrowing

| You write | Meaning | Afterwards the caller... |
|---|---|---|
| `f(x)` with `x: T` (not `Copy`) | move | cannot use `x` any more |
| `f(x)` with `x: T: Copy` | copy | still has `x` |
| `f(x.clone())` | explicit deep copy | still has `x` |
| `f(&x)` | shared borrow | still has `x`; many `&` at once allowed |
| `f(&mut x)` | exclusive borrow | still has `x`; one `&mut` at a time, no `&` meanwhile |

### Conversions

| From → to | How |
|---|---|
| `&str` → `String` | `.to_string()`, `.to_owned()`, `String::from(s)`, `.into()` |
| `String` → `&str` | `&s`, `s.as_str()` |
| number → `String` / `&str` → number | `n.to_string()`, `format!("{n}")` / `s.parse::<i32>()?` |
| `String` ↔ bytes | `s.into_bytes()`, `s.as_bytes()` / `String::from_utf8(v)?`, `String::from_utf8_lossy(&v)` |
| `Vec<String>` → `String` | `v.join(", ")`, `v.concat()` |
| `&str` → `Vec<&str>` | `s.split(',').collect()` |
| integer widths | `i64::from(x)` (lossless), `u8::try_from(x)?` (checked), `x as u8` (truncates) |
| `Option` ↔ `Result` | `opt.ok_or(e)?`, `res.ok()` |
| `&Path` ↔ `&str` | `path.to_str()` (Option), `Path::new(s)` |

### `Option` and `Result`

| Goal | Option | Result |
|---|---|---|
| value or panic | `unwrap()`, `expect("msg")` | same |
| value or default | `unwrap_or(v)`, `unwrap_or_else(f)`, `unwrap_or_default()` | same |
| transform | `map(f)`, `and_then(f)`, `filter(p)` | `map(f)`, `and_then(f)`, `map_err(f)` |
| propagate | `?` | `?` (converts errors with `From`) |
| test | `is_some_and(p)`, `is_none_or(p)` | `is_ok_and(p)`, `is_err_and(p)` |
| borrow | `as_ref()`, `as_deref()`, `as_mut()` | `as_ref()`, `as_deref()` |
| move out of `&mut` | `take()`, `replace(v)` | — |
| patterns | `if let Some(x) = o`, `let Some(x) = o else { .. }` | `match r { Ok(v) => .., Err(e) => .. }` |

### Smart pointers and cells

| Need | Use |
|---|---|
| heap value, one owner / recursive type | `Box<T>` |
| shared ownership, one thread / many threads | `Rc<T>` / `Arc<T>` |
| shared and mutable, one thread / many threads | `Rc<RefCell<T>>` / `Arc<Mutex<T>>`, `Arc<RwLock<T>>` |
| mutate a `Copy` value through `&self` | `Cell<T>` |
| back-reference without a cycle | `Weak<T>` |
| borrowed or owned | `Cow<'a, T>` |
| global initialized on first use | `static X: LazyLock<T>` |
| shared counter or flag | `AtomicU64`, `AtomicBool` |

### Formatting

| Spec | Result |
|---|---|
| `{}` / `{:?}` / `{:#?}` | Display / Debug / pretty Debug |
| `{name}`, `{0}`, `{name:>8}` | captured variable, positional, with format spec |
| `{:5}` `{:<5}` `{:>5}` `{:^5}` `{:*^9}` | width and alignment, custom fill |
| `{:05}` `{:+}` `{:.2}` `{:8.2}` | zero padding, sign, precision, width + precision |
| `{:x}` `{:#x}` `{:b}` `{:o}` `{:e}` `{:p}` | hex, `0x` hex, binary, octal, scientific, pointer |
| `{{` `}}` | literal braces |

### Concurrency and async (guide 05)

```rust
std::thread::scope(|s| { s.spawn(|| work(&data)); });            // borrow in threads
let (tx, rx) = std::sync::mpsc::channel();                        // message passing
let shared = Arc::new(Mutex::new(0)); *shared.lock().unwrap() += 1;
data.par_iter().map(f).sum::<u64>();                              // rayon
#[tokio::main] async fn main() { let h = tokio::spawn(async move { .. }); h.await?; }
tokio::select! { v = rx.recv() => .., _ = tokio::time::sleep(d) => .. }
tokio::time::timeout(Duration::from_secs(1), fut).await?;
let mut set = tokio::task::JoinSet::new(); set.spawn(fut); while let Some(r) = set.join_next().await {}
```

### Web services (guide 08)

```rust
let app = Router::new().route("/orders/{id}", get(get_order)).layer(TraceLayer::new_for_http()).with_state(state);
async fn get_order(State(s): State<AppState>, Path(id): Path<i64>) -> Result<Json<Order>, AppError> { .. }
let order: Order = reqwest::Client::new().get(url).send().await?.error_for_status()?.json().await?;
let row = sqlx::query_as!(Order, "SELECT .. WHERE id = $1", id).fetch_optional(&pool).await?;
#[derive(Serialize, Deserialize)] #[serde(rename_all = "camelCase")] struct Dto { .. }
```

### Cargo and tools (guide 04)

| Task | Command |
|---|---|
| new project | `cargo new app`, `cargo new --lib mylib`, `cargo init` |
| build, run, check | `cargo build [--release]`, `cargo run -- args`, `cargo check` |
| test | `cargo test`, `cargo test name`, `cargo test -- --nocapture`, `cargo nextest run` |
| format and lint | `cargo fmt`, `cargo clippy --all-targets -- -D warnings` |
| dependencies | `cargo add name -F feature`, `cargo remove`, `cargo update`, `cargo tree -i name` |
| docs | `cargo doc --open` |
| edition migration | `cargo fix --edition` |
| explain an error | `rustc --explain E0502` |
| security and licenses | `cargo audit`, `cargo deny check` |
| semver check before publishing | `cargo semver-checks` |
| toolchains | `rustup update`, `rustup target add <triple>`, `rustup component add clippy rustfmt rust-src` |

### Unsafe, FFI, macros, performance (guides 06 and 07)

```rust
// SAFETY: explain why the preconditions hold
let x = unsafe { *ptr };
unsafe extern "C" { fn strlen(s: *const c_char) -> usize; }
#[unsafe(no_mangle)] pub extern "C" fn add(a: i32, b: i32) -> i32 { a + b }
macro_rules! square { ($x:expr) => { $x * $x }; }
#[inline] #[cold] #[repr(C)] #[repr(transparent)] #[target_feature(enable = "avx2")]
cargo +nightly miri test        # detect undefined behavior
cargo build --release; perf record ...; cargo flamegraph
```

## 23. Official references

- The Rust Programming Language: <https://doc.rust-lang.org/book/>
- Rust API Guidelines (checklist): <https://rust-lang.github.io/api-guidelines/checklist.html>
- Rust Compiler Error Index: <https://doc.rust-lang.org/error_codes/>
- The Rust Edition Guide: <https://doc.rust-lang.org/edition-guide/>
- Release notes: <https://doc.rust-lang.org/releases.html> and `RELEASES.md` in <https://github.com/rust-lang/rust>
- Rust blog (release announcements): <https://blog.rust-lang.org>
- The Rust Reference: <https://doc.rust-lang.org/reference/>
- Standard library: <https://doc.rust-lang.org/std/> (`std::mem::DropGuard`, `std::cell`, `std::sync::LazyLock`, `std::convert`)
- Clippy lint list: <https://rust-lang.github.io/rust-clippy/>
- Rust Design Patterns (unofficial book): <https://rust-unofficial.github.io/patterns/>
- crates.io: <https://crates.io>; docs.rs: <https://docs.rs>; blessed.rs: <https://blessed.rs>; lib.rs: <https://lib.rs>
- Crate documentation used in section 19: rand <https://docs.rs/rand>, itertools <https://docs.rs/itertools>, nom <https://docs.rs/nom>, rusqlite <https://docs.rs/rusqlite>, Polars <https://docs.pola.rs>, egui <https://docs.rs/egui> and egui_kittest <https://docs.rs/egui_kittest>, Iced <https://docs.rs/iced>, Slint <https://docs.slint.dev>, Tauri <https://tauri.app>, Bevy <https://bevyengine.org/learn/> and bevy_ecs <https://docs.rs/bevy_ecs>, PyO3 user guide <https://pyo3.rs>, maturin <https://www.maturin.rs>
