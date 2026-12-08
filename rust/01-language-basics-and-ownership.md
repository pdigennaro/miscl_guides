# Language basics and ownership

This guide is where Rust starts. It explains what Rust is and why it exists, how to install it and drive it with Cargo, and then the core language: variables, types, functions, control flow and, above all, **ownership and borrowing**, the rules that let Rust free memory without a garbage collector and still rule out dangling pointers and data races. It then covers slices, `String` and `&str`, structs, enums, `Option`, pattern matching and modules, and ends with a first larger program that uses all of it.

Generics, traits, lifetimes in depth, closures and iterators are in [Traits, generics and lifetimes](02-traits-generics-lifetimes.md). Collections, strings in depth and error handling with `Result` are in [Standard library: collections, errors and I/O](03-std-collections-errors-io.md). Cargo in depth (workspaces, features, profiles) and testing are in [Cargo, tooling and testing](04-cargo-tooling-testing.md). The most common compiler errors are collected in [Idioms, design and troubleshooting](10-idioms-design-troubleshooting.md); this guide shows the ownership errors where they belong, next to the rule they enforce.

> **Every example was run.** Each source file starts with a `// file:` comment (or `# file:` for TOML). The `console` blocks show the real commands and their real output, produced with Rust 1.100.1 (edition 2024) on x86-64 Linux. Most examples are small programs in one Cargo package called `basics`, one file per program in `src/bin/`, so you run them with `cargo run -q --bin NAME` (`-q` hides Cargo's own progress lines). Code that is wrong on purpose is marked `// ❌` and lives in a second package, `errors`; its `console` block shows the real compiler message. In outputs, `<any>` marks text that changes from machine to machine (paths, timings), and a line `...` stands for lines left out.

Versions (December 2026): Rust 1.100.1 (the patch release of 1.100), edition 2024, rustup 1.29. This guide needs no external crates.

## Table of Contents

1. [What Rust is and why it exists](#1-what-rust-is-and-why-it-exists)
2. [Installing Rust](#2-installing-rust)
3. [Cargo basics](#3-cargo-basics)
4. [Variables, mutability and shadowing](#4-variables-mutability-and-shadowing)
5. [Constants and statics](#5-constants-and-statics)
6. [Scalar types](#6-scalar-types)
7. [Compound types: tuples and arrays](#7-compound-types-tuples-and-arrays)
8. [Functions, statements and expressions](#8-functions-statements-and-expressions)
9. [Control flow](#9-control-flow)
10. [Ownership](#10-ownership)
11. [References and borrowing](#11-references-and-borrowing)
12. [Slices](#12-slices)
13. [`String` and `&str` basics](#13-string-and-str-basics)
14. [Ownership errors and how to fix them](#14-ownership-errors-and-how-to-fix-them)
15. [Structs](#15-structs)
16. [Enums and `Option`](#16-enums-and-option)
17. [Pattern matching](#17-pattern-matching)
18. [Modules and visibility](#18-modules-and-visibility)
19. [A first larger program: a task tracker](#19-a-first-larger-program-a-task-tracker)
20. [Coming from C, C++, Java or C#](#20-coming-from-c-c-java-or-c)
21. [Common pitfalls](#21-common-pitfalls)
22. [Cheat sheet](#22-cheat-sheet)
23. [Official references](#23-official-references)

---

## 1. What Rust is and why it exists

Rust is a compiled, statically typed systems programming language. It compiles to native machine code through LLVM, like C and C++, but it has a much stronger type system and a compile-time check, the **borrow checker**, that proves memory safety before the program runs.

Rust began in 2006 as a personal project of Graydon Hoare, was sponsored by Mozilla from 2009, reached 1.0 in May 2015, and is now governed by the Rust Foundation and the Rust project. A new stable version comes out every six weeks; every stable version stays backward compatible with code written for earlier ones. Larger, opt-in changes come with **editions** (2015, 2018, 2021, 2024): each crate chooses its edition in `Cargo.toml`, and crates of different editions link together freely.

### The three promises

| Goal | How Rust delivers it |
|---|---|
| **Memory safety without a garbage collector** | Every value has one owner; it is freed when the owner goes out of scope. References are checked at compile time so they never outlive their data. No `null`, no dangling pointers, no double frees, no use-after-free, no data races in safe code. |
| **Zero-cost abstractions** | Generics, iterators, closures and traits compile down to the code you would have written by hand (no boxing, no virtual calls unless you ask for them). "What you don't use, you don't pay for; what you do use, you couldn't hand-code any better" (Bjarne Stroustrup's definition, which Rust adopts). |
| **Reliability** | Exhaustive pattern matching, errors as values (`Result`), no implicit numeric conversions, immutability by default, and a compiler that explains its errors. |

The price is a steeper start: the compiler rejects programs that a C compiler would accept, and you have to learn *why*. Most of this guide is about that why.

### Where it fits, compared with languages you may know

| | C / C++ | Java / C# | Go | Rust |
|---|---|---|---|---|
| Memory management | manual / RAII | garbage collector | garbage collector | ownership (RAII checked by the compiler) |
| Null | null pointers | `null` everywhere (C# has nullable reference types as warnings) | `nil` | no null; `Option<T>` |
| Errors | return codes / exceptions | exceptions | multiple return values | `Result<T, E>` values and `?` |
| Data races | undefined behavior | possible, memory-safe | possible, detected by a race detector at run time | rejected at compile time in safe code |
| Runtime | none / tiny | JVM / CLR | Go runtime with GC and scheduler | none (a small standard library) |
| Generics | templates (C++) | type-erased (Java) / reified (C#) | type parameters | monomorphized, like C++ templates but type-checked |

Rust is used for operating system components (the Linux kernel accepts Rust drivers; Windows and Android ship Rust code), browsers, databases, network services and proxies, command-line tools (`ripgrep`, `fd`, `bat`, `uv`), WebAssembly and embedded firmware without an operating system.

### The mental model in one paragraph

Every value has exactly one **owner**, a variable or a field. When the owner goes out of scope, the value is **dropped**: its destructor runs and its memory is freed. Assigning the value or passing it to a function **moves** it to a new owner; the old one cannot be used any more. To use a value without taking it, you **borrow** it: any number of shared references `&T`, *or* exactly one mutable reference `&mut T`, never both at once, and never longer than the value lives. The compiler checks all of this before the program runs. Sections [10](#10-ownership) and [11](#11-references-and-borrowing) explain it in depth.

---

## 2. Installing Rust

### rustup, the toolchain manager

The official way to install Rust on Linux, macOS and Windows is **rustup**. It installs the compiler and tools into your home directory (`~/.rustup` and `~/.cargo`), no administrator rights needed, and later updates them.

```console
$ # skip-test
$ curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

(Not run for this guide: it installs software. The same goes for the other `rustup` commands below that change toolchains.)

On Windows, download and run `rustup-init.exe` from <https://rustup.rs>; it also asks you to install the Microsoft C++ build tools, which Rust uses as its linker on the `x86_64-pc-windows-msvc` target. Linux distributions also package Rust, but their versions lag behind; use rustup unless you have a reason not to.

The installer puts `~/.cargo/bin` on your `PATH`. It contains small proxy programs (`rustc`, `cargo`, `rustfmt`...) that forward each call to the right toolchain. Check the installation:

```console
$ rustc --version
rustc 1.100.1 (20ddd0171 2026-11-25)
$ cargo --version
cargo 1.100.1 (3acc79c0c 2026-11-05)
```

### What gets installed

| Tool | Purpose |
|---|---|
| `rustc` | The compiler. You rarely call it directly; Cargo does. |
| `cargo` | Build system, package manager, test runner, documentation builder |
| `rustup` | Installs and switches toolchains, targets and components |
| `rustfmt` (`cargo fmt`) | The standard code formatter |
| `clippy` (`cargo clippy`) | A linter with hundreds of checks for bugs and unidiomatic code |
| `rust-analyzer` | The language server used by editors (install it as a component or let your editor download it) |
| `rustdoc` (`cargo doc`) | Generates HTML documentation from doc comments |
| `rust-docs` | An offline copy of the book, the standard library docs and more (`rustup doc`) |

### Toolchains, channels and components

A **toolchain** is one complete set of these tools for one **channel** and one host:

- **stable**: a release every six weeks. Use it.
- **beta**: the next stable, for testing.
- **nightly**: built every night, with unstable features behind `#![feature(...)]`. Some tools (Miri, some sanitizers) need it; see [guide 06](06-unsafe-ffi-macros.md).

You can also install an exact version, such as `1.100.0`. Everyday commands:

```console
$ # skip-test
$ rustup update                              # update every installed toolchain
$ rustup toolchain install nightly           # add the nightly channel
$ rustup default stable                      # the toolchain used when nothing else says otherwise
$ rustup component add rust-src rust-analyzer clippy rustfmt
$ rustup target add wasm32-unknown-unknown   # the standard library for another platform
$ cargo +nightly build                       # use another toolchain for one command
$ rustup doc --std                           # open the offline standard library docs
```

**Components** are optional parts of a toolchain: `clippy`, `rustfmt`, `rust-src` (the standard library source, used by rust-analyzer and by some cross-compilation tools), `rust-analyzer`, `llvm-tools`, `miri` (nightly). **Targets** are precompiled standard libraries for other platforms, used for cross-compilation ([guide 04](04-cargo-tooling-testing.md), [guide 07](07-performance-and-low-level.md)).

### Pinning the toolchain per project

A `rust-toolchain.toml` file in a project directory overrides the default toolchain for everything run inside that directory, including CI. rustup installs the named toolchain and components automatically the first time.

```toml
# file: pinned/rust-toolchain.toml
[toolchain]
channel = "stable"                     # or an exact version such as "1.100.0"
components = ["rustfmt", "clippy"]
```

```console
$ cd pinned
$ rustup show active-toolchain
stable-x86_64-unknown-linux-gnu (overridden by '<any>/pinned/rust-toolchain.toml')
```

Pin an exact version (`channel = "1.100.0"`) in applications where reproducible builds matter; use `"stable"` when you just want the components listed.

### Editors

Rust editor support comes from **rust-analyzer**, a language server. It gives completion, go-to-definition, inline type hints, inline errors (it runs `cargo check` on save), refactorings and "expand macro". Choose any editor that speaks the Language Server Protocol:

| Editor | How |
|---|---|
| VS Code | the *rust-analyzer* extension (not the old *Rust* extension); add *CodeLLDB* for debugging |
| RustRover (JetBrains) | built-in support; free for non-commercial use |
| Zed, Helix | built in |
| Neovim | `nvim-lspconfig` with `rust_analyzer`, or the `rustaceanvim` plugin |
| Emacs | `eglot` or `lsp-mode` |

Two settings worth turning on: format on save (rustfmt) and *check with Clippy* (rust-analyzer's `check.command = "clippy"`), so you see lint warnings as you type.

---

## 3. Cargo basics

**Cargo** builds your code, downloads dependencies, runs tests and more. A **package** is a directory with a `Cargo.toml` manifest; it contains one or more **crates** (a crate is one compilation unit: a library or an executable). Cargo has much more than this section shows; the rest is in [guide 04](04-cargo-tooling-testing.md).

### A new project

```console
$ cargo new hello
    Creating binary (application) `hello` package
note: see more `Cargo.toml` keys and their definitions at https://doc.rust-lang.org/cargo/reference/manifest.html
$ cd hello
$ find . -not -path './.git*' | sort
.
./Cargo.toml
./src
./src/main.rs
$ cat Cargo.toml
[package]
name = "hello"
version = "0.1.0"
edition = "2024"

[dependencies]
$ cat src/main.rs
fn main() {
    println!("Hello, world!");
}
```

`cargo new` also runs `git init` and writes a `.gitignore` that ignores `/target` (use `--vcs none` to skip that). `cargo new --lib name` creates a library instead, with `src/lib.rs`. `cargo init` does the same in an existing directory.

- `[package]` names the package. `edition = "2024"` selects the language edition; new projects always get the latest one.
- `[dependencies]` lists the crates you use, with version requirements: `serde = "1.0.228"` means "1.0.228 or any later 1.x". `cargo add serde` edits this table for you.

`fn main()` is the entry point. `println!` is a **macro** (the `!` says so), not a function: macros are expanded at compile time, and `println!` checks its format string against its arguments while compiling.

### Build, run, check

```console
$ cd hello
$ cargo build
...
   Compiling hello v0.1.0 (<any>/hello)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in <any>
$ cargo run
...
    Finished `dev` profile [unoptimized + debuginfo] target(s) in <any>
     Running `<any>/debug/hello`
Hello, world!
$ cargo check
...
    Checking hello v0.1.0 (<any>/hello)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in <any>
$ cargo build --release
...
   Compiling hello v0.1.0 (<any>/hello)
    Finished `release` profile [optimized] target(s) in <any>
$ cargo run -q --release
Hello, world!
```

| Command | What it does |
|---|---|
| `cargo build` | Compile with the `dev` profile (no optimization, debug info, overflow checks) into `target/debug/` |
| `cargo build --release` | Compile with the `release` profile (optimized, no overflow checks) into `target/release/` |
| `cargo run [-- args]` | Build if needed, then run the binary; arguments after `--` go to your program |
| `cargo run --bin NAME` | Choose one binary in a package with several |
| `cargo check` | Type-check and borrow-check only; no code generation. Much faster: use it while writing code. |
| `cargo test` | Build and run tests ([guide 04](04-cargo-tooling-testing.md)) |
| `cargo fmt` / `cargo clippy` | Format / lint |
| `cargo doc --open` | Build and open documentation for your crate and its dependencies |
| `cargo add NAME` / `cargo remove NAME` | Edit `[dependencies]` |
| `cargo update` | Move `Cargo.lock` to the newest versions your requirements allow |
| `cargo clean` | Delete `target/` |
| `-q` / `-v` | Quieter / more verbose output |

The `...` lines stand for messages such as `Blocking waiting for file lock on package cache`, which Cargo prints when another Cargo process is using the same cache at the same moment. Note the timing in `cargo run`: the second time, Cargo saw that nothing changed and did not compile again. Cargo compiles incrementally and caches everything under `target/`, which can grow to gigabytes; `cargo clean` deletes it.

The debug build is easily 10 to 100 times slower than the release build for computation-heavy code. Never measure performance with `cargo run` without `--release`.

### `Cargo.lock`

The first build writes `Cargo.lock`: the exact version of every dependency, direct and indirect, that was selected. Later builds use exactly those versions until you run `cargo update` or change `Cargo.toml`.

```console
$ cd hello
$ cat Cargo.lock
# This file is automatically @generated by Cargo.
# It is not intended for manual editing.
version = 4

[[package]]
name = "hello"
version = "0.1.0"
```

Commit `Cargo.lock` to version control, for applications **and** libraries (this has been Cargo's recommendation since 2023): it makes CI and teammates build the same thing. It does not affect people who use your library as a dependency; their own lock file decides.

### The package used by the rest of this guide

From here on, examples live in one package called `basics`. Cargo treats every file in `src/bin/` as a separate program named after the file, so `src/bin/shadowing.rs` runs with `cargo run --bin shadowing`.

```toml
# file: basics/Cargo.toml
[package]
name = "basics"
version = "0.1.0"
edition = "2024"

[dependencies]
```

The deliberately broken examples live in a second package, `errors`, so that a broken file never stops the others from building:

```toml
# file: errors/Cargo.toml
[package]
name = "errors"
version = "0.1.0"
edition = "2024"

[dependencies]
```

### Printing and formatting

The formatting macros all share one syntax: `println!` (stdout with a newline), `print!`, `eprintln!` / `eprint!` (stderr), `format!` (returns a `String`), `write!` / `writeln!` (into a writer or a `String`), and `panic!`.

```rust
// file: basics/src/bin/printing.rs
fn main() {
    let name = "Ferris";
    let age = 9;
    let pi = 3.14159265;

    println!("Hello, {}!", name); // positional
    println!("Hello, {name}! Age: {age}"); // inline capture of variables
    println!("{0} + {0} = {1}", 2, 4); // indexed arguments
    println!("{who} is {n}", who = name, n = age); // named arguments

    // width, alignment, fill, precision
    println!("[{:>8}] [{:<8}] [{:^8}] [{:*^8}]", "r", "l", "mid", "fill");
    println!("[{pi:.2}] [{pi:10.3}] [{pi:<10.3}] [{:+}]", 5);
    println!("[{:08.3}] [{:05}]", -pi, 42); // zero padding (after the sign)
    let w = 6;
    println!("[{:>w$}] [{0:>1$}]", 7, w); // width taken from a variable

    // number bases
    println!("{:x} {:X} {:#x} {:#b} {:#o} {:#010b}", 255, 255, 255, 5, 8, 5);
    println!("{:e} {:.0}", 1234.5, 2.5); // scientific; .0 rounds half to even

    // Debug formatting: {:?} and pretty {:#?}
    println!("{:?} {:?} {:?}", "quoted", 'c', (1, 2.0, [3, 4]));
    println!("{:#?}", (1, "two"));

    // braces themselves are escaped by doubling
    println!("{{literal braces}}");

    let s = format!("{name}-{age:03}");
    println!("{s}");
    eprintln!("this line goes to stderr");
}
```

```console
$ cd basics
$ cargo run -q --bin printing
Hello, Ferris!
Hello, Ferris! Age: 9
2 + 2 = 4
Ferris is 9
[       r] [l       ] [  mid   ] [**fill**]
[3.14] [     3.142] [3.142     ] [+5]
[-003.142] [00042]
[     7] [     7]
ff FF 0xff 0b101 0o10 0b00000101
1.2345e3 2
"quoted" 'c' (1, 2.0, [3, 4])
(
    1,
    "two",
)
{literal braces}
Ferris-009
this line goes to stderr
```

Things to notice:

- `{}` uses the `Display` trait (meant for users) and `{:?}` uses `Debug` (meant for programmers: strings get quotes, collections get brackets). Your own types get `Debug` from `#[derive(Debug)]` ([section 15](#15-structs)) and `Display` by implementing it ([guide 02](02-traits-generics-lifetimes.md)).
- `{:.0}` of `2.5` prints `2`: Rust rounds ties to even when formatting.
- Inline capture (`{name}`) only works with plain identifiers, not expressions: `{self.x}` and `{a + b}` are errors; write `{}` and pass the expression.

`dbg!(expr)` prints the file, line, expression and its `Debug` value to stderr and **returns the value**, so you can wrap any expression with it while debugging:

```rust
// file: basics/src/bin/dbg_macro.rs
fn main() {
    let a = 2;
    let b = dbg!(a * 3) + 1; // prints, then evaluates to 6
    dbg!(b, "two values at once");
}
```

```console
$ cd basics
$ cargo run -q --bin dbg_macro
[src/bin/dbg_macro.rs:4:13] a * 3 = 6
[src/bin/dbg_macro.rs:5:5] b = 7
[src/bin/dbg_macro.rs:5:5] "two values at once" = "two values at once"
```

`dbg!` takes ownership of its argument (and gives it back as the return value); pass `&value` if you want to keep using the variable. [Section 10](#10-ownership) explains what "takes ownership" means.

---

## 4. Variables, mutability and shadowing

### `let` and immutability by default

`let` introduces a variable (Rust says a **binding**: a name bound to a value). Bindings are immutable unless you write `mut`.

```rust
// file: basics/src/bin/variables.rs
fn main() {
    let x = 5; // immutable, type inferred as i32
    let mut count = 0; // mutable
    count += x;
    count *= 2;
    println!("x = {x}, count = {count}");

    // Declare now, initialize later: allowed, as long as every path
    // assigns exactly once before the first read.
    let message;
    if count > 5 {
        message = "big";
    } else {
        message = "small";
    }
    println!("{message}");

    // Type annotations go after the name.
    let ratio: f64 = 0.75;
    let letters: [char; 3] = ['a', 'b', 'c'];
    println!("{ratio} {letters:?}");

    // Destructuring in a let: one binding per part.
    let (a, mut b) = (1, 2);
    b += a;
    println!("a = {a}, b = {b}");

    // A leading underscore silences the "unused variable" warning.
    let _unused = 42;
}
```

```console
$ cd basics
$ cargo run -q --bin variables
x = 5, count = 10
big
0.75 ['a', 'b', 'c']
a = 1, b = 3
```

Assigning twice to an immutable binding is a compile error, and the compiler suggests the fix:

```rust
// file: errors/src/bin/immutable.rs
// ❌ does not compile
fn main() {
    let x = 5;
    println!("{x}");
    x = 6;
    println!("{x}");
}
```

```console
$ cd errors
$ cargo build -q --bin immutable
error[E0384]: cannot assign twice to immutable variable `x`
 --> src/bin/immutable.rs:6:5
  |
4 |     let x = 5;
  |         - first assignment to `x`
5 |     println!("{x}");
6 |     x = 6;
  |     ^^^^^ cannot assign twice to immutable variable
  |
help: consider making this binding mutable
  |
4 |     let mut x = 5;
  |         +++

For more information about this error, try `rustc --explain E0384`.
error: could not compile `errors` (bin "immutable") due to 1 previous error
```

Why immutable by default? Because most values never change after they are computed, and when a binding *is* `mut`, that tells the reader to watch it. It also matters for borrowing: you can only take a mutable reference to a mutable binding ([section 11](#11-references-and-borrowing)).

Compared with other languages: Rust's `let` is like `final` in Java, `readonly` locals that C# does not have, or `const` locals in C++, but as the default. Note that immutability belongs to the *binding*, not to the value: moving a value into a `mut` binding makes it mutable (`let mut v2 = v;`).

Rust also refuses to read a variable before it has been assigned (error E0381); there are no "default values" for uninitialized locals as in Java fields, and no garbage values as in C.

### Shadowing

A new `let` with the same name creates a **new** variable that hides (shadows) the old one. Unlike `mut`, it can change the type, and the new variable can be immutable again.

```rust
// file: basics/src/bin/shadowing.rs
fn main() {
    // Typical use: transform a value step by step without inventing names.
    let input = "  42  ";
    let input = input.trim(); // &str -> &str
    let input: i32 = input.parse().expect("not a number"); // &str -> i32
    println!("parsed: {}", input + 1);

    // Shadowing in an inner block ends with the block.
    let z = 1;
    {
        let z = z * 10; // reads the outer z, creates an inner z
        println!("inner z = {z}");
    }
    println!("outer z = {z}");

    // Shadowing "freezes" a mutable variable after it is built.
    let mut list = Vec::new();
    list.push(3);
    list.push(1);
    list.sort();
    let list = list; // from here on, immutable
    println!("{list:?}");
}
```

```console
$ cd basics
$ cargo run -q --bin shadowing
parsed: 43
inner z = 10
outer z = 1
[1, 3]
```

The shadowed variable still exists until the end of its scope (its value is not dropped early); you just cannot name it any more. Shadowing is idiomatic in Rust, unlike in C# and Java where redeclaring a local in the same method is an error. Clippy has optional (`allow` by default) lints such as `shadow_unrelated` if your team prefers to forbid it.

---

## 5. Constants and statics

```rust
// file: basics/src/bin/consts.rs
// `const`: a compile-time value. The type is required. Its value is
// inlined at every use, so it has no fixed address.
const MAX_POINTS: u32 = 100_000;
const SECONDS_PER_DAY: u64 = 60 * 60 * 24; // computed by the compiler

// Any expression the compiler can evaluate works, including calls to `const fn`.
const fn square(x: u32) -> u32 {
    x * x
}
const AREA: u32 = square(12);

// `static`: one value at one fixed address for the whole program run.
static GREETING: &str = "hello";
static PRIMES: [u32; 5] = [2, 3, 5, 7, 11];

fn main() {
    println!("{MAX_POINTS} {SECONDS_PER_DAY} {AREA} {GREETING}");
    println!("sum of primes: {}", PRIMES.iter().sum::<u32>());

    // Constants can be local too.
    const LIMIT: usize = 3;
    let firsts = &PRIMES[..LIMIT];
    println!("{firsts:?}");

    // Associated constants on types (more in section 15):
    println!("{} {} {}", u8::MAX, i64::MIN, f64::EPSILON);

    // A `const { ... }` block forces compile-time evaluation inside an expression.
    let mask = const { (1u32 << 10) - 1 };
    println!("{mask:#x}");
}
```

```console
$ cd basics
$ cargo run -q --bin consts
100000 86400 144 hello
sum of primes: 28
[2, 3, 5]
255 -9223372036854775808 0.0000000000000002220446049250313
0x3ff
```

| | `let` | `const` | `static` |
|---|---|---|---|
| Evaluated | at run time | at compile time | at compile time |
| Type annotation | optional | required | required |
| Memory | one per binding | none; copied into every use | exactly one address for the whole run |
| Mutable | with `mut` | never | `static mut` exists but every access is `unsafe`; use atomics, `Mutex` or `OnceLock` instead |
| Where | inside functions | anywhere, including module level | anywhere, including module level |
| Naming | `snake_case` | `SCREAMING_SNAKE_CASE` | `SCREAMING_SNAKE_CASE` |

Use `const` by default. Use `static` when you need one shared location: a large table you do not want copied into every use, a value whose address matters, or global state wrapped in a synchronization type (`static COUNTER: AtomicU64`, `static CONFIG: OnceLock<Config>`; see [guide 05](05-concurrency-and-async.md)). Globals initialized at run time (a `HashMap`, a regex) use `std::sync::LazyLock` ([guide 03](03-std-collections-errors-io.md)). `const fn` and compile-time evaluation are covered further in [guide 02](02-traits-generics-lifetimes.md).

---

## 6. Scalar types

| Family | Types | Notes |
|---|---|---|
| Signed integers | `i8` `i16` `i32` `i64` `i128` `isize` | two's complement; `isize` is pointer-sized |
| Unsigned integers | `u8` `u16` `u32` `u64` `u128` `usize` | `usize` is the type of lengths and indexes |
| Floating point | `f32` `f64` | IEEE 754; `f64` is the default |
| Boolean | `bool` | `true` / `false`, one byte |
| Character | `char` | a Unicode scalar value, 4 bytes; **not** a byte |
| Unit | `()` | the type with one value, `()`; what a function returns when it returns "nothing" |
| Never | `!` | the type with no values: the type of `panic!()`, `loop {}`, `return` |

### Literals, inference and sizes

```rust
// file: basics/src/bin/scalars.rs
use std::mem::size_of;

fn main() {
    // Integer literals: underscores for readability, prefixes, suffixes.
    let decimal = 98_222;
    let hex = 0xff;
    let octal = 0o77;
    let binary = 0b1111_0000;
    let byte = b'A'; // u8 value 65
    let big = 1_000_000_u64; // the suffix fixes the type
    println!("{decimal} {hex} {octal} {binary} {byte} {big}");

    // Inference: an integer literal with no other constraint is i32,
    // a float literal is f64. Usage can change that:
    let n = 5; // becomes u8 because of the call below
    takes_u8(n);
    let f = 2.5; // f64

    // Sizes in bytes
    println!(
        "i8={} i32={} i128={} usize={} f32={} bool={} char={} ()={}",
        size_of::<i8>(),
        size_of::<i32>(),
        size_of::<i128>(),
        size_of::<usize>(),
        size_of::<f32>(),
        size_of::<bool>(),
        size_of::<char>(),
        size_of::<()>()
    );
    println!("u8 {}..={}, i16 {}..={}", u8::MIN, u8::MAX, i16::MIN, i16::MAX);

    // Floats, bool, char
    let pi = 3.141_592_f32;
    let is_ok = true;
    let crab = '🦀'; // char literals use single quotes
    let e_acute = 'é';
    println!("{f} {pi} {is_ok} {crab} {e_acute} {}", crab.len_utf8());

    // Arithmetic
    println!("7 / 2 = {}, -7 / 2 = {}, 7 % 3 = {}, -7 % 3 = {}", 7 / 2, -7 / 2, 7 % 3, -7 % 3);
    println!("-7.rem_euclid(3) = {}, (-7).div_euclid(3) = {}", (-7_i32).rem_euclid(3), (-7_i32).div_euclid(3));
    println!("7.0 / 2.0 = {}, 2^10 = {}, sqrt 2 = {:.4}", 7.0 / 2.0, 2_i32.pow(10), 2.0_f64.sqrt());
    println!("bits: {} {} {}", 0b1011_u8.count_ones(), 1_u32.leading_zeros(), 40_u64.trailing_zeros());
    println!("abs {} signum {} min {} max {} clamp {}", (-5_i32).abs(), (-5_i32).signum(), 3.min(9), 3.max(9), 15.clamp(0, 10));
}

fn takes_u8(v: u8) {
    println!("got a u8: {v}");
}
```

```console
$ cd basics
$ cargo run -q --bin scalars
98222 255 63 240 65 1000000
got a u8: 5
i8=1 i32=4 i128=16 usize=8 f32=4 bool=1 char=4 ()=0
u8 0..=255, i16 -32768..=32767
2.5 3.141592 true 🦀 é 4
7 / 2 = 3, -7 / 2 = -3, 7 % 3 = 1, -7 % 3 = -1
-7.rem_euclid(3) = 2, (-7).div_euclid(3) = -3
7.0 / 2.0 = 3.5, 2^10 = 1024, sqrt 2 = 1.4142
bits: 3 31 3
abs 5 signum -1 min 3 max 9 clamp 10
```

Points that surprise people:

- Integer division truncates toward zero, and `%` takes the sign of the left operand, as in C, Java and C#. For a remainder that is always non-negative (wrapping indexes around, clock arithmetic) use `rem_euclid`.
- Method calls on a negative literal need parentheses: `-7_i32.rem_euclid(3)` is `-(7.rem_euclid(3))` because the method call binds tighter than the unary minus.
- `char` is four bytes and holds any Unicode scalar value; a `String` stores text as UTF-8 bytes, so a `char` like `'🦀'` takes 4 bytes inside a string (`len_utf8`). [Section 13](#13-string-and-str-basics) shows what that means for indexing.
- `usize` is 8 bytes on 64-bit targets and 4 on 32-bit ones; never assume it is the same as `u64` or `u32`.
- There is no `++` or `--`; write `x += 1`. (`--x` compiles, but means `-(-x)`; the compiler warns about it.)

### Floats

```rust
// file: basics/src/bin/floats.rs
fn main() {
    // Floating point is binary: 0.1 + 0.2 is not exactly 0.3.
    let sum = 0.1 + 0.2;
    println!("{sum} == 0.3? {}", sum == 0.3);
    println!("close enough? {}", (sum - 0.3_f64).abs() < 1e-10);

    // Special values
    let inf = 1.0_f64 / 0.0; // no panic for floats
    let nan = 0.0_f64 / 0.0;
    println!("{inf} {} {nan}", -inf);
    println!("nan == nan? {}  nan.is_nan()? {}", nan == nan, nan.is_nan());

    // Because NaN != NaN, f64 is only PartialEq / PartialOrd, not Eq / Ord,
    // so `sort()` does not compile for Vec<f64>. Use total_cmp:
    let mut v = vec![2.5_f64, -1.0, 10.0, 0.5];
    v.sort_by(|a, b| a.total_cmp(b));
    println!("{v:?}");

    // Rounding helpers
    let x = 2.5_f64;
    println!("round {} floor {} ceil {} trunc {} round_ties_even {}", x.round(), x.floor(), x.ceil(), x.trunc(), x.round_ties_even());
    println!("max of f64: {:e}, smallest positive normal: {:e}", f64::MAX, f64::MIN_POSITIVE);
}
```

```console
$ cd basics
$ cargo run -q --bin floats
0.30000000000000004 == 0.3? false
close enough? true
inf -inf NaN
nan == nan? false  nan.is_nan()? true
[-1.0, 0.5, 2.5, 10.0]
round 3 floor 2 ceil 3 trunc 2 round_ties_even 2
max of f64: 1.7976931348623157e308, smallest positive normal: 2.2250738585072014e-308
```

`round()` rounds ties away from zero (2.5 → 3), unlike the formatter, which rounds ties to even ([section 3](#3-cargo-basics)). Rust prints floats with the shortest representation that reads back as the same value, which is why `0.30000000000000004` shows up in full.

### Integer overflow: debug versus release

What happens when an integer operation overflows (`255_u8 + 1`)?

- When the compiler **can see** it at compile time, it is an error (the `arithmetic_overflow` lint is deny-by-default).
- At run time in a **debug** build (`cargo build`, `cargo run`), it **panics**: the program stops with a message.
- At run time in a **release** build, it **wraps** around silently (two's complement): `255_u8 + 1 == 0`.

Overflow is never undefined behavior in Rust (unlike signed overflow in C and C++). The release behavior is controlled by the `overflow-checks` setting of the Cargo profile ([guide 04](04-cargo-tooling-testing.md)); you can turn the checks on for release builds too.

First the compile-time case:

```rust
// file: errors/src/bin/overflow_const.rs
// ❌ does not compile
fn main() {
    let x: u8 = 255;
    let y = x + 1;
    println!("{y}");
}
```

```console
$ cd errors
$ cargo build -q --bin overflow_const
error: this arithmetic operation will overflow
 --> src/bin/overflow_const.rs:5:13
  |
5 |     let y = x + 1;
  |             ^^^^^ attempt to compute `u8::MAX + 1_u8`, which would overflow
  |
  = note: `#[deny(arithmetic_overflow)]` on by default

error: could not compile `errors` (bin "overflow_const") due to 1 previous error
```

The compiler tracked the constant value through the variable. To see the run-time behavior, the value must come from somewhere the compiler cannot see, here the command line:

```rust
// file: basics/src/bin/overflow.rs
fn main() {
    // Read the starting value from the first command-line argument.
    let start: u8 = std::env::args()
        .nth(1)
        .expect("give a number")
        .parse()
        .expect("not a u8");

    println!("start = {start}");
    let next = start + 10; // overflows when start > 245
    println!("start + 10 = {next}");
}
```

```console
$ cd basics
$ cargo run -q --bin overflow -- 250
start = 250

thread 'main' (<any>) panicked at src/bin/overflow.rs:11:16:
attempt to add with overflow
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
$ cargo run -q --release --bin overflow -- 250
start = 250
start + 10 = 4
```

The debug build stopped the program (exit status 101) with the exact location; the release build printed `4`, which is `260 mod 256`. A silent wrap in production is usually a bug, so when overflow is possible, say what you want explicitly:

```rust
// file: basics/src/bin/overflow_methods.rs
fn main() {
    let x: u8 = 250;

    // checked_*: Option, None on overflow. The safe default.
    println!("checked_add(10)    = {:?}", x.checked_add(10));
    println!("checked_add(5)     = {:?}", x.checked_add(5));

    // wrapping_*: modular arithmetic on purpose (hashes, checksums, RNGs).
    println!("wrapping_add(10)   = {}", x.wrapping_add(10));

    // saturating_*: clamp at the type's minimum or maximum (audio, counters).
    println!("saturating_add(10) = {}", x.saturating_add(10));
    println!("saturating_sub 255 = {}", 5_u8.saturating_sub(255));

    // overflowing_*: the wrapped value plus a flag.
    println!("overflowing_add(10)= {:?}", x.overflowing_add(10));

    // strict_*: always panic on overflow, even in release builds.
    println!("strict_add(5)      = {}", x.strict_add(5));

    // The same families exist for sub, mul, div, rem, neg, shl, shr, pow, abs.
    println!("i32::MIN.checked_abs() = {:?}", i32::MIN.checked_abs());
    println!("i32::MIN.wrapping_abs() = {}", i32::MIN.wrapping_abs());
    println!("2u32.checked_pow(40) = {:?}", 2_u32.checked_pow(40));
    println!("10.checked_div(0) = {:?}", 10_i32.checked_div(0));

    // std::num::Wrapping makes ordinary operators wrap.
    use std::num::Wrapping;
    let mut h = Wrapping(0xFFFF_FFF0_u32);
    h += Wrapping(0x20);
    h *= Wrapping(3);
    println!("Wrapping: {:#x}", h.0);
}
```

```console
$ cd basics
$ cargo run -q --bin overflow_methods
checked_add(10)    = None
checked_add(5)     = Some(255)
wrapping_add(10)   = 4
saturating_add(10) = 255
saturating_sub 255 = 0
overflowing_add(10)= (4, true)
strict_add(5)      = 255
i32::MIN.checked_abs() = None
i32::MIN.wrapping_abs() = -2147483648
2u32.checked_pow(40) = None
10.checked_div(0) = None
Wrapping: 0x30
```

| Family | Result on overflow | Typical use |
|---|---|---|
| `a + b` | panic (debug) / wrap (release) | when overflow is a bug |
| `checked_add` | `None` | input-dependent arithmetic; combine with `?` or `ok_or` |
| `wrapping_add`, `Wrapping<T>` | wraps | hashing, checksums, sequence numbers |
| `saturating_add` | clamps to `MIN`/`MAX` | counters, signal processing, UI values |
| `overflowing_add` | `(wrapped, bool)` | multi-word arithmetic, emulators |
| `strict_add` (stable since 1.91) | panics in every build | invariants you want enforced in release too |

Two related cases always panic, in every build: integer **division by zero**, and `i32::MIN / -1` (whose result does not fit). Out-of-range shifts (`1_u32 << 40`) panic in debug and mask the shift amount in release.

### Casting with `as`, and its traps

Rust never converts between numeric types implicitly: `let x: i64 = some_i32;` is an error. You have three tools:

- `as`: a primitive cast. Always compiles, never fails at run time, and therefore **sometimes loses information silently**.
- `From` / `Into`: only conversions that can never lose information (`u8 → u32`, `i32 → i64`, `i32 → f64`).
- `TryFrom` / `TryInto`: checked conversions returning a `Result`.

```rust
// file: basics/src/bin/casting.rs
fn main() {
    // Integer to narrower integer: keeps the low bits (truncation).
    println!("300_i32 as u8     = {}", 300_i32 as u8);
    println!("-1_i32 as u8      = {}", -1_i32 as u8);
    println!("200_u8 as i8      = {}", 200_u8 as i8);

    // Signed to wider unsigned: sign-extends first, then reinterprets.
    println!("-1_i8 as u32      = {}", -1_i8 as u32);
    println!("-1_i32 as u64     = {}", -1_i32 as u64);
    // Unsigned to wider: zero-extends.
    println!("255_u8 as i32     = {}", 255_u8 as i32);

    // Float to integer: rounds toward zero and SATURATES; NaN becomes 0.
    println!("3.99 as i32       = {}", 3.99_f64 as i32);
    println!("-3.99 as i32      = {}", -3.99_f64 as i32);
    println!("1e10 as i32       = {}", 1e10_f64 as i32);
    println!("-1.5 as u8        = {}", -1.5_f64 as u8);
    println!("NaN as i32        = {}", f64::NAN as i32);

    // Integer to float: may round (f32 has 24 bits of precision).
    println!("16_777_217 as f32 = {}", 16_777_217_i32 as f32);
    println!("u64::MAX as f64   = {}", u64::MAX as f64);

    // char, bool and u8
    println!("'A' as u32        = {}", 'A' as u32);
    println!("'é' as u8         = {}  (truncated from {})", 'é' as u8, 'é' as u32);
    println!("97_u8 as char     = {}", 97_u8 as char);
    println!("true as i32       = {}", true as i32);
    // Only u8 converts to char with `as`; other integers need char::from_u32.
    println!("char::from_u32(0x1F980) = {:?}", char::from_u32(0x1F980));
    println!("char::from_u32(0xD800)  = {:?}", char::from_u32(0xD800));

    // The safe alternatives
    let big: i64 = 300;
    let lossless: i64 = i64::from(42_i32); // From: cannot fail
    let into: f64 = 7_i32.into(); // Into: the same, written from the other side
    let checked = u8::try_from(big); // TryFrom: Result
    let ok: Result<u8, _> = 200_i64.try_into();
    println!("{lossless} {into} {checked:?} {ok:?}");

    // Typical use: lengths are usize; convert explicitly and fail loudly.
    let len: usize = 5_000_000_000;
    match u32::try_from(len) {
        Ok(n) => println!("fits: {n}"),
        Err(e) => println!("does not fit in u32: {e}"),
    }
}
```

```console
$ cd basics
$ cargo run -q --bin casting
300_i32 as u8     = 44
-1_i32 as u8      = 255
200_u8 as i8      = -56
-1_i8 as u32      = 4294967295
-1_i32 as u64     = 18446744073709551615
255_u8 as i32     = 255
3.99 as i32       = 3
-3.99 as i32      = -3
1e10 as i32       = 2147483647
-1.5 as u8        = 0
NaN as i32        = 0
16_777_217 as f32 = 16777216
u64::MAX as f64   = 18446744073709552000
'A' as u32        = 65
'é' as u8         = 233  (truncated from 233)
97_u8 as char     = a
true as i32       = 1
char::from_u32(0x1F980) = Some('🦀')
char::from_u32(0xD800)  = None
42 7 Err(TryFromIntError(PosOverflow)) Ok(200)
does not fit in u32: number too large to fit in target type
```

The `'é' as u8` line is a trap that the output hides: `'é'` is U+00E9 (233), which happens to fit in a byte, so nothing seemed lost. `'€' as u8` gives `172`, the low byte of U+20AC, which is meaningless.

Rules of thumb:

- Use `From`/`Into` when the conversion is lossless; it documents that it cannot fail, and the code breaks at compile time if a type change makes it lossy.
- Use `TryFrom` when it can fail, and handle the error.
- Reserve `as` for the cases where truncation or saturation is what you want (hashing, bit manipulation, float-to-int with saturation), and for pointer casts in `unsafe` code. Clippy's `cast_possible_truncation`, `cast_sign_loss` and `cast_lossless` lints (in the `pedantic` group) flag risky `as` casts.
- `usize` ↔ `u64`/`u32` conversions are not `From` because the size of `usize` depends on the platform; use `try_from`, or `as` when you know the platform.

C and C++ convert implicitly and silently; Java and C# convert implicitly only when widening, and need a cast to narrow, which truncates like `as`. C# has `checked(...)` blocks; Rust's equivalent is `try_from` and `checked_*`.

---

## 7. Compound types: tuples and arrays

### Tuples

A tuple groups a fixed number of values of possibly different types. Access fields with `.0`, `.1`, ... or destructure them.

```rust
// file: basics/src/bin/tuples.rs
fn min_max(values: &[i32]) -> (i32, i32) {
    let mut lo = values[0];
    let mut hi = values[0];
    for &v in values {
        lo = lo.min(v);
        hi = hi.max(v);
    }
    (lo, hi) // return two values at once
}

fn main() {
    let tup: (i32, f64, char) = (500, 6.4, 'z');
    let (x, y, z) = tup; // destructuring
    println!("{x} {y} {z} | {} {} {}", tup.0, tup.1, tup.2);

    let (lo, hi) = min_max(&[3, 9, -2, 7]);
    println!("min {lo}, max {hi}");

    // Ignore parts with `_`
    let (_, second, _) = (1, 2, 3);
    println!("second = {second}");

    // Nested tuples and swapping
    let nested = ((1, 2), [3, 4]);
    let ((a, b), [c, d]) = nested;
    let (mut p, mut q) = (1, 2);
    (p, q) = (q, p); // destructuring assignment (no `let`)
    println!("{a}{b}{c}{d} p={p} q={q}");

    // Tuples compare lexicographically and print with {:?}
    println!("{}", (1, "b") < (1, "c"));
    println!("{:?}", (1, ("two", 3.0)));

    // The empty tuple is the unit type `()`.
    let unit: () = ();
    println!("{unit:?}");

    // A one-element tuple needs a trailing comma: (5,) is a tuple, (5) is just 5.
    let single = (5,);
    println!("{single:?} {}", (5));
}
```

```console
$ cd basics
$ cargo run -q --bin tuples
500 6.4 z | 500 6.4 z
min -2, max 9
second = 2
1234 p=2 q=1
true
(1, ("two", 3.0))
()
(5,) 5
```

Tuples are good for returning a few values from a function or for short-lived groupings. When the fields have meaning, use a struct with named fields ([section 15](#15-structs)): `(f64, f64)` says nothing, `Point { x, y }` does.

### Arrays

An array `[T; N]` has a fixed length `N` that is part of its type, and stores its elements inline (on the stack, if the array is a local variable). For a growable list use `Vec<T>` (introduced below and covered in [guide 03](03-std-collections-errors-io.md)).

```rust
// file: basics/src/bin/arrays.rs
fn main() {
    let arr = [1, 2, 3, 4, 5]; // type [i32; 5]
    let zeros = [0u8; 16]; // sixteen zeros: [value; count]
    let months: [&str; 3] = ["Jan", "Feb", "Mar"];
    println!("{} {} {} {}", arr.len(), arr[0], zeros.len(), months[2]);

    // Arrays are values: assignment copies them when the element type is Copy.
    let mut copy = arr;
    copy[0] = 100;
    println!("{arr:?} {copy:?}");

    // Multi-dimensional
    let mut grid = [[0; 3]; 2]; // 2 rows of 3 columns
    grid[1][2] = 7;
    println!("{grid:?}");

    // Iterate
    let mut total = 0;
    for x in arr {
        total += x;
    }
    println!("total = {total}, also {}", arr.iter().sum::<i32>());

    // Safe access with get(): Option instead of a panic.
    println!("{:?} {:?}", arr.get(1), arr.get(10));

    // Arrays of the same type and length compare with ==
    println!("{}", [1, 2] == [1, 2]);

    // Building an array from a function of the index:
    let squares: [u32; 6] = std::array::from_fn(|i| (i * i) as u32);
    println!("{squares:?}");

    // Vec: the growable, heap-allocated cousin.
    let mut v = vec![1, 2, 3];
    v.push(4);
    println!("{v:?} len={}", v.len());
}
```

```console
$ cd basics
$ cargo run -q --bin arrays
5 1 16 Mar
[1, 2, 3, 4, 5] [100, 2, 3, 4, 5]
[[0, 0, 0], [0, 0, 7]]
total = 15, also 15
Some(2) None
true
[0, 1, 4, 9, 16, 25]
[1, 2, 3, 4] len=4
```

Indexing is **bounds-checked**. An index the compiler can see is out of range is a compile error; an index computed at run time that is out of range causes a panic, never a read of random memory as in C:

```rust
// file: basics/src/bin/index_panic.rs
fn main() {
    let arr = [10, 20, 30];
    let i = std::env::args().count() + 4; // 5 when run without arguments
    println!("about to read index {i}");
    println!("{}", arr[i]);
}
```

```console
$ cd basics
$ cargo run -q --bin index_panic
about to read index 5

thread 'main' (<any>) panicked at src/bin/index_panic.rs:6:20:
index out of bounds: the len is 3 but the index is 5
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

The process exits with status 101, the exit code Rust uses for a panic in the main thread. The number in parentheses after `'main'` is the operating system's thread ID, which current Rust versions include in panic messages.

The bounds check costs one comparison and is usually removed by the optimizer when it can prove the index is in range (for example in `for x in arr` or `iter()` loops, which is one reason idiomatic Rust uses iterators rather than index loops).

---

## 8. Functions, statements and expressions

### Defining functions

```rust
// file: basics/src/bin/functions.rs
// Parameters always need type annotations; the return type follows `->`.
fn add(a: i32, b: i32) -> i32 {
    a + b // the last expression, with no semicolon, is the return value
}

// No `->` means the function returns `()`.
fn greet(name: &str) {
    println!("Hi, {name}");
}

// Early return with `return`.
fn first_negative(values: &[i32]) -> Option<i32> {
    for &v in values {
        if v < 0 {
            return Some(v);
        }
    }
    None
}

// Parameters are patterns, so they can destructure.
fn distance((x1, y1): (f64, f64), (x2, y2): (f64, f64)) -> f64 {
    ((x2 - x1).powi(2) + (y2 - y1).powi(2)).sqrt()
}

// `mut` on a parameter makes the local copy mutable; the caller is unaffected.
fn countdown(mut n: u32) -> u32 {
    let mut steps = 0;
    while n > 0 {
        n /= 2;
        steps += 1;
    }
    steps
}

fn main() {
    greet("Ferris");
    println!("{}", add(2, 3));
    println!("{:?} {:?}", first_negative(&[3, -1, -7]), first_negative(&[1]));
    println!("{}", distance((0.0, 0.0), (3.0, 4.0)));
    println!("{}", countdown(1000));

    // Functions can be declared inside other functions (they cannot see
    // the outer function's local variables; closures can).
    fn helper(x: i32) -> i32 {
        x * 10
    }
    println!("{}", helper(4));

    // Functions are values: their names coerce to function pointers `fn(..) -> ..`.
    let op: fn(i32, i32) -> i32 = add;
    let ops: [(&str, fn(i32, i32) -> i32); 3] = [("add", add), ("max", i32::max), ("pow", |a, b| a.pow(b as u32))];
    for (name, f) in ops {
        println!("{name}(2, 5) = {}", f(2, 5));
    }
    println!("{}", op(1, 1));
}
```

```console
$ cd basics
$ cargo run -q --bin functions
Hi, Ferris
5
Some(-1) None
5
10
40
add(2, 5) = 7
max(2, 5) = 5
pow(2, 5) = 32
2
```

Things that differ from C-family languages:

- Functions can be declared in any order; there are no forward declarations or header files.
- There is **no function overloading** and there are **no default arguments** or named arguments. Use different names (`new`, `with_capacity`), an `Option` parameter, a builder, or a trait ([guide 02](02-traits-generics-lifetimes.md)).
- There are no variadic functions in safe Rust; macros like `println!` fill that role.
- Function names are `snake_case`; the compiler warns otherwise.
- A closure that captures nothing (like the `pow` one above) also coerces to a `fn` pointer. Closures are covered in [guide 02](02-traits-generics-lifetimes.md).

### Statements and expressions

Rust is an **expression-oriented** language. An **expression** produces a value; a **statement** performs an action and produces nothing. Blocks `{ }`, `if`, `match` and `loop` are all expressions. A block's value is the value of its last expression; a trailing `;` turns an expression into a statement, and the block's value becomes `()`.

```rust
// file: basics/src/bin/expressions.rs
fn main() {
    // A block is an expression
    let y = {
        let x = 3;
        x + 1 // no semicolon: this is the block's value
    };

    // if is an expression (Rust has no ?: ternary operator; it doesn't need one)
    let label = if y > 3 { "big" } else { "small" };

    // A block whose last item ends with `;` has the value ()
    let unit = {
        println!("side effect");
    };

    // Assignment is an expression of type (), so `a = b = 1` doesn't chain.
    let mut a = 0;
    println!("a starts at {a}");
    let assigned = a = 5;
    println!("{y} {label} {unit:?} {a} {assigned:?}");

    // match is an expression too
    let parity = match y % 2 {
        0 => "even",
        _ => "odd",
    };
    println!("{parity}");
}
```

```console
$ cd basics
$ cargo run -q --bin expressions
side effect
a starts at 0
4 big () 5 ()
even
```

A value computed and then thrown away with `;` is usually a mistake, and the compiler says so:

```rust
// file: basics/src/bin/unused_value.rs
fn main() {
    let y = 4;
    let unit = {
        y + 1;
    };
    println!("{unit:?}");
}
```

```console
$ cd basics
$ cargo run -q --bin unused_value
warning: unused arithmetic operation that must be used
 --> src/bin/unused_value.rs:5:9
  |
5 |         y + 1;
  |         ^^^^^ the arithmetic operation produces a value
  |
  = note: `#[warn(unused_must_use)]` (part of `#[warn(unused)]`) on by default
help: use `let _ = ...` to ignore the resulting value
  |
5 |         let _ = y + 1;
  |         +++++++

()
```

The most common beginner error with expressions is the reverse: an extra semicolon at the end of a function body, which turns the return value into `()`:

```rust
// file: errors/src/bin/semicolon.rs
// ❌ does not compile
fn plus_one(x: i32) -> i32 {
    x + 1;
}

fn main() {
    println!("{}", plus_one(1));
}
```

```console
$ cd errors
$ cargo build -q --bin semicolon
error[E0308]: mismatched types
 --> src/bin/semicolon.rs:3:24
  |
3 | fn plus_one(x: i32) -> i32 {
  |    --------            ^^^ expected `i32`, found `()`
  |    |
  |    implicitly returns `()` as its body has no tail or `return` expression
4 |     x + 1;
  |          - help: remove this semicolon to return this value

For more information about this error, try `rustc --explain E0308`.
error: could not compile `errors` (bin "semicolon") due to 1 previous error
```

### Diverging functions and the never type `!`

A function that never returns normally (it panics, loops forever or exits the process) has the return type `!`, the **never type**. An expression of type `!` can be used where any type is expected, which is why `panic!()`, `return`, `break`, `continue` and `std::process::exit()` fit in any branch:

```rust
// file: basics/src/bin/never.rs
fn fail(msg: &str) -> ! {
    eprintln!("fatal: {msg}");
    std::process::exit(2)
}

fn parse_or_die(s: &str) -> u32 {
    match s.parse() {
        Ok(n) => n,
        Err(_) => fail("not a number"), // `!` coerces to u32
    }
}

fn main() {
    let values = ["7", "x", "3"];
    let mut sum = 0;
    for s in values {
        let n: u32 = match s.parse() {
            Ok(n) => n,
            Err(_) => continue, // `continue` has type `!` too
        };
        sum += n;
    }
    println!("sum = {sum}");
    println!("{}", parse_or_die("41") + 1);
    parse_or_die("oops");
    println!("never printed");
}
```

```console
$ cd basics
$ cargo run -q --bin never
sum = 10
42
fatal: not a number
```

Rust 1.100 stabilized `!` as a full type: you can now write it anywhere a type goes, for example `Result<T, !>` for an operation that cannot fail (and `std::convert::Infallible` is now an alias for `!`). [Guide 02](02-traits-generics-lifetimes.md) shows what that enables.

---

## 9. Control flow

### `if`

```rust
// file: basics/src/bin/if_else.rs
fn main() {
    for n in [3, 5, 15, 7] {
        if n % 15 == 0 {
            println!("{n}: FizzBuzz");
        } else if n % 3 == 0 {
            println!("{n}: Fizz");
        } else if n % 5 == 0 {
            println!("{n}: Buzz");
        } else {
            println!("{n}");
        }
    }

    // if as an expression: both branches must have the same type.
    let temperature = 23;
    let feel = if temperature > 25 { "hot" } else if temperature > 15 { "mild" } else { "cold" };
    println!("{feel}");
}
```

```console
$ cd basics
$ cargo run -q --bin if_else
3: Fizz
5: Buzz
15: FizzBuzz
7
mild
```

The condition must be a `bool`. There is no "truthiness": `if n {}` with an integer is a compile error (`expected bool, found integer`), and so are `if ptr` and `if string`. Write `if n != 0`, `if !s.is_empty()`, `if let Some(x) = opt`. Parentheses around the condition are allowed but unidiomatic (the compiler warns); braces around the body are mandatory, which removes C's dangling-else and `goto fail` bugs.

### `loop`, `while`, `for`

```rust
// file: basics/src/bin/loops.rs
fn main() {
    // loop: repeats until `break`. `break value` makes the loop an expression.
    let mut counter = 0;
    let result = loop {
        counter += 1;
        if counter == 10 {
            break counter * 2;
        }
    };
    println!("loop result = {result}");

    // while: test before every iteration
    let mut n = 3;
    while n > 0 {
        print!("{n}... ");
        n -= 1;
    }
    println!("liftoff");

    // for: iterates over anything iterable. Ranges first:
    for i in 0..3 {
        print!("{i} "); // 0 1 2   (end excluded)
    }
    for i in 0..=3 {
        print!("{i} "); // 0 1 2 3 (end included)
    }
    for i in (0..10).rev().step_by(3) {
        print!("{i} "); // 9 6 3 0
    }
    println!();

    // Over a collection, with the index:
    let names = ["ann", "bob", "cy"];
    for (i, name) in names.iter().enumerate() {
        print!("{i}:{name} ");
    }
    println!();

    // `continue` skips to the next iteration
    for i in 1..=10 {
        if i % 3 != 0 {
            continue;
        }
        print!("{i} ");
    }
    println!();

    // while with a complex condition, then the loop's value is ()
    let mut x = 1u64;
    while x < 1000 {
        x *= 3;
    }
    println!("first power of 3 >= 1000: {x}");
}
```

```console
$ cd basics
$ cargo run -q --bin loops
loop result = 20
3... 2... 1... liftoff
0 1 2 0 1 2 3 9 6 3 0
0:ann 1:bob 2:cy
3 6 9
first power of 3 >= 1000: 2187
```

There is no C-style `for (i = 0; i < n; i++)`. Use a range (`for i in 0..n`) or, better, iterate over the collection directly, which avoids both off-by-one errors and bounds checks. `while` and `for` always evaluate to `()`; only `loop` can `break` with a value, because only `loop` is guaranteed to reach a `break`.

### Labeled loops and labeled blocks

A **label** (`'name:`) on a loop lets `break` and `continue` target an outer loop. A label on a plain block lets you `break` out of the block with a value, a structured replacement for `goto`.

```rust
// file: basics/src/bin/labels.rs
fn main() {
    // continue/break an outer loop
    'outer: for x in 0..5 {
        for y in 0..5 {
            if y > x {
                continue 'outer; // next x
            }
            if x == 3 {
                break 'outer; // leave both loops
            }
            print!("({x},{y}) ");
        }
    }
    println!();

    // break with a value out of a labeled `loop`
    let grid = [[1, 3, 5], [7, 8, 9], [10, 12, 13]];
    let first_even = 'search: loop {
        for (r, row) in grid.iter().enumerate() {
            for (c, &v) in row.iter().enumerate() {
                if v % 2 == 0 {
                    break 'search Some((r, c, v));
                }
            }
        }
        break None;
    };
    println!("{first_even:?}");

    // a labeled block (not a loop) can also break with a value
    let n = 42;
    let class = 'classify: {
        if n < 0 {
            break 'classify "negative";
        }
        if n % 2 == 0 {
            break 'classify "even";
        }
        "odd"
    };
    println!("{class}");
}
```

```console
$ cd basics
$ cargo run -q --bin labels
(0,0) (1,0) (1,1) (2,0) (2,1) (2,2)
Some((1, 1, 8))
even
```

### `match`, briefly

`match` compares a value against patterns, in order, and runs the first arm that matches. It is covered in depth in [section 17](#17-pattern-matching); here is its shape, because the next sections use it:

```rust
// file: basics/src/bin/match_preview.rs
fn main() {
    for n in [0, 7, 20, 42, 99] {
        let kind = match n {
            0 => "zero",
            1..=9 => "small",
            10 | 20 | 30 => "round",
            x if x % 2 == 0 => "even",
            _ => "something else", // `_` matches anything
        };
        println!("{n}: {kind}");
    }
}
```

```console
$ cd basics
$ cargo run -q --bin match_preview
0: zero
7: small
20: round
42: even
99: something else
```

---

## 10. Ownership

Ownership is what makes Rust *Rust*. It is how Rust frees memory without a garbage collector and without `free()` calls, and it is the foundation of the borrowing rules in the next section. Take your time with this section: almost every surprising compiler error in your first weeks traces back to it.

### Stack and heap

A running program keeps data in two main places:

- The **stack** holds the local variables of each active function call. Allocation is just moving the stack pointer, and everything in a function's frame disappears when it returns. Every value on the stack must have a size known at compile time.
- The **heap** holds data whose size is only known at run time (a string read from a file, a list that grows) or that must outlive the function that created it. Allocating means asking the allocator for memory; somebody must give it back later.

In C you call `malloc` and `free` and get it wrong sometimes (leaks, double frees, use-after-free). In Java, C# and Go a garbage collector finds unreachable heap objects and frees them at some later time. Rust does neither: each heap allocation has exactly one **owner** on the stack (or inside another owned value), and the allocation is freed at the exact moment the owner goes away. This is the RAII pattern from C++ ("resource acquisition is initialization"), except that the compiler checks it.

A `String` is a good example. The `String` value itself is three machine words, which live wherever the variable lives (here, on the stack): a pointer to a heap buffer, the length in bytes and the capacity of the buffer.

```text
   s (on the stack)          heap buffer (capacity 5)
 ┌───────────────┐         ┌───┬───┬───┬───┬───┐
 │ ptr       ────┼───────▶ │ h │ e │ l │ l │ o │
 │ len = 5       │         └───┴───┴───┴───┴───┘
 │ capacity = 5  │
 └───────────────┘
```

```rust
// file: basics/src/bin/stack_heap.rs
use std::mem::size_of;

fn main() {
    // The "handle" sizes are fixed; the heap part is not.
    println!("String: {} bytes, Vec<u64>: {} bytes, Box<[u8; 1000]>: {} bytes",
        size_of::<String>(), size_of::<Vec<u64>>(), size_of::<Box<[u8; 1000]>>());
    println!("[u8; 1000] stored inline: {} bytes", size_of::<[u8; 1000]>());

    let mut s = String::with_capacity(5);
    s.push_str("hello");
    println!("len = {}, capacity = {}", s.len(), s.capacity());

    // Growing past the capacity reallocates: the String asks the allocator
    // for a bigger buffer (which may or may not be at the same address).
    s.push_str(", world");
    println!("len = {}, capacity = {}", s.len(), s.capacity());

    // Box<T> puts a single value on the heap.
    let boxed: Box<i32> = Box::new(41);
    let plus_one = *boxed + 1; // * reads the value behind the box
    println!("{plus_one}");
}
```

```console
$ cd basics
$ cargo run -q --bin stack_heap
String: 24 bytes, Vec<u64>: 24 bytes, Box<[u8; 1000]>: 8 bytes
[u8; 1000] stored inline: 1000 bytes
len = 5, capacity = 5
len = 12, capacity = 12
42
```

Types like `i32`, `f64`, `bool`, `char`, fixed-size arrays and tuples of them contain no heap pointers at all: the whole value is the bytes you see. `String`, `Vec<T>`, `Box<T>`, `HashMap<K, V>` own heap memory. That difference decides whether a type is `Copy`, as we will see.

### The ownership rules

1. Each value has exactly one **owner**.
2. When the owner goes out of **scope**, the value is **dropped**: its `Drop` code runs (for `String`, that frees the heap buffer).
3. Ownership can be **moved** to another owner; after the move the old owner can no longer be used.

A scope is usually a block `{ ... }`: a variable lives from its `let` to the closing brace of the block that contains it.

```rust
// file: basics/src/bin/scopes.rs
fn main() {
    let outer = String::from("outer"); // outer is valid from here...
    {
        let inner = String::from("inner"); // inner is valid from here...
        println!("{outer} {inner}");
    } // ...to here: inner is dropped, its buffer freed
    println!("{outer}");
} // ...to here: outer is dropped
```

```console
$ cd basics
$ cargo run -q --bin scopes
outer inner
outer
```

### Move semantics

Assigning a value, passing it to a function or returning it from one **moves** it. For a `String`, a move copies the three words (pointer, length, capacity) into the new place; the heap buffer is not touched. The old variable is then considered uninitialized, so the buffer will be freed exactly once, by the new owner.

```rust
// file: basics/src/bin/moves.rs
fn main() {
    let s1 = String::from("hello");
    let p1 = s1.as_ptr();
    let s2 = s1; // move: s1 is no longer usable
    let p2 = s2.as_ptr();
    println!("{s2}; same heap buffer after the move: {}", p1 == p2);

    // A moved-from variable can be assigned again; it is a fresh value.
    let mut a = String::from("first");
    let b = a; // a is moved out
    a = String::from("second"); // a is valid again
    println!("{a} {b}");

    // Moves into and out of collections
    let name = String::from("Ferris");
    let mut names = Vec::new();
    names.push(name); // `name` moved into the vector
    let first = names.remove(0); // moved back out
    println!("{first} {}", names.len());
}
```

```console
$ cd basics
$ cargo run -q --bin moves
hello; same heap buffer after the move: true
second first
Ferris 0
```

Using a variable after it has been moved is error **E0382**:

```rust
// file: errors/src/bin/e0382_move.rs
// ❌ does not compile
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;
    println!("{s1}, {s2}");
}
```

```console
$ cd errors
$ cargo build -q --bin e0382_move
error[E0382]: borrow of moved value: `s1`
 --> src/bin/e0382_move.rs:6:16
  |
4 |     let s1 = String::from("hello");
  |         -- move occurs because `s1` has type `String`, which does not implement the `Copy` trait
5 |     let s2 = s1;
  |              -- value moved here
6 |     println!("{s1}, {s2}");
  |                ^^ value borrowed here after move
  |
help: consider cloning the value if the performance cost is acceptable
  |
5 |     let s2 = s1.clone();
  |                ++++++++

For more information about this error, try `rustc --explain E0382`.
error: could not compile `errors` (bin "e0382_move") due to 1 previous error
```

Read the message from top to bottom; it tells the whole story: where the value was created and why it is moved (its type does not implement `Copy`), where it was moved, where it was used afterwards, and a possible fix. Rust's error messages are designed to be read; do not skip them.

The same error appears when a value is moved inside a loop, because the second iteration would use a moved value:

```rust
// file: errors/src/bin/e0382_loop.rs
// ❌ does not compile
fn consume(s: String) -> usize {
    s.len()
}

fn main() {
    let s = String::from("data");
    for _ in 0..3 {
        println!("{}", consume(s));
    }
}
```

```console
$ cd errors
$ cargo build -q --bin e0382_loop
error[E0382]: use of moved value: `s`
  --> src/bin/e0382_loop.rs:10:32
   |
 8 |     let s = String::from("data");
   |         - move occurs because `s` has type `String`, which does not implement the `Copy` trait
 9 |     for _ in 0..3 {
   |     ------------- inside of this loop
10 |         println!("{}", consume(s));
   |                                ^ value moved here, in previous iteration of loop
   |
note: consider changing this parameter type in function `consume` to borrow instead if owning the value isn't necessary
  --> src/bin/e0382_loop.rs:3:15
   |
 3 | fn consume(s: String) -> usize {
   |    -------    ^^^^^^ this parameter takes ownership of the value
   |    |
   |    in this function
help: consider cloning the value if the performance cost is acceptable
   |
10 |         println!("{}", consume(s.clone()));
   |                                 ++++++++

For more information about this error, try `rustc --explain E0382`.
error: could not compile `errors` (bin "e0382_loop") due to 1 previous error
```

Here the fix is to change `consume` to borrow (`s: &str`), as the help text suggests. That is the subject of [section 11](#11-references-and-borrowing).

**Compared with C++:** in C++, `auto s2 = s1;` *copies* a `std::string` (a deep copy), and `std::move(s1)` leaves `s1` in a "valid but unspecified" state that you can still use by mistake. In Rust, a plain assignment is a move, a deep copy must be written as `.clone()`, and use after move is a compile error. **Compared with Java and C#:** `String s2 = s1;` copies a reference; both names point to the same object and the GC frees it later. Rust's moves look the same in the source but transfer responsibility for freeing.

### `Clone`: an explicit deep copy

When you really need two independent values, call `.clone()`. For a `String` it allocates a new buffer and copies the bytes; for a `Vec<String>` it clones every element. Clones are visible in the code on purpose: they cost time and memory.

```rust
// file: basics/src/bin/clone.rs
fn main() {
    let s1 = String::from("hello");
    let mut s2 = s1.clone(); // new heap buffer
    s2.push_str(" world");
    println!("{s1} | {s2}");
    println!("different buffers: {}", s1.as_ptr() != s2.as_ptr());

    // Cloning a collection clones every element (a deep copy).
    let v1 = vec![String::from("a"), String::from("b")];
    let mut v2 = v1.clone();
    v2[0].push('!');
    println!("{v1:?} {v2:?}");
}
```

```console
$ cd basics
$ cargo run -q --bin clone
hello | hello world
different buffers: true
["a", "b"] ["a!", "b"]
```

### `Copy`: types that are duplicated instead of moved

Some types are so cheap and simple that moving them would be pointless: copying their bytes produces a fully independent value. Those types implement the **`Copy`** marker trait, and for them assignment and argument passing **copy** instead of moving; the original stays usable.

```rust
// file: basics/src/bin/copy_types.rs
#[derive(Debug, Clone, Copy)] // Copy requires Clone
struct Point {
    x: i32,
    y: i32,
}

fn shift(mut p: Point) -> Point {
    p.x += 10; // changes the function's own copy
    p
}

fn main() {
    let a = 5;
    let b = a; // copy
    println!("{a} {b}");

    let p1 = Point { x: 1, y: 2 };
    let p2 = shift(p1); // p1 is copied into the function
    println!("{p1:?} {p2:?}"); // p1 is still usable and unchanged

    let t = (1, 'x', true);
    let u = t; // tuples of Copy types are Copy
    let arr = [1.5; 3];
    let arr2 = arr; // arrays of Copy types are Copy
    println!("{t:?} {u:?} {arr:?} {arr2:?}");

    let r = &p1; // shared references are Copy
    let r2 = r;
    println!("{} {}", r.x, r2.y);
}
```

```console
$ cd basics
$ cargo run -q --bin copy_types
5 5
Point { x: 1, y: 2 } Point { x: 11, y: 2 }
(1, 'x', true) (1, 'x', true) [1.5, 1.5, 1.5] [1.5, 1.5, 1.5]
1 2
```

| `Copy` | Not `Copy` |
|---|---|
| all integer and float types, `bool`, `char`, `()`, `!` | `String`, `Vec<T>`, `Box<T>`, `HashMap`, any type that owns heap memory |
| shared references `&T` | mutable references `&mut T` (they must stay unique) |
| raw pointers, function pointers | any type that implements `Drop` |
| tuples, arrays and `Option<T>` whose contents are all `Copy` | tuples, arrays, structs containing any non-`Copy` part |
| your structs and enums, if you `#[derive(Clone, Copy)]` and all fields are `Copy` | your types by default |

A type cannot be both `Copy` and `Drop`: a type that needs cleanup code would run that cleanup twice if it were silently duplicated. The compiler rejects such a type, and also rejects `Copy` on a struct with a `String` field:

```rust
// file: errors/src/bin/copy_string_field.rs
// ❌ does not compile
#[derive(Clone, Copy)]
struct User {
    id: u32,
    name: String,
}

fn main() {
    let u = User { id: 1, name: String::new() };
    let _v = u;
}
```

```console
$ cd errors
$ cargo build -q --bin copy_string_field
error[E0204]: the trait `Copy` cannot be implemented for this type
 --> src/bin/copy_string_field.rs:4:8
  |
3 | #[derive(Clone, Copy)]
  |                 ---- in this derive macro expansion
4 | struct User {
  |        ^^^^
5 |     id: u32,
6 |     name: String,
  |     ------------ this field does not implement `Copy`

For more information about this error, try `rustc --explain E0204`.
error: could not compile `errors` (bin "copy_string_field") due to 1 previous error
```

Should your own types be `Copy`? Derive it for small, plain-data types (coordinates, IDs, small enums) whose copies are cheap and whose copying cannot surprise anybody. Do not derive it on types that may later gain a non-`Copy` field: removing `Copy` later breaks every user that relied on it.

### Ownership and functions

Passing a value to a function works exactly like assignment: non-`Copy` values move in. Returning a value moves it out to the caller.

```rust
// file: basics/src/bin/ownership_functions.rs
fn takes(s: String) {
    println!("takes got {s}");
} // s goes out of scope here: the string is freed

fn gives() -> String {
    String::from("yours") // moved out to the caller
}

fn takes_and_gives_back(mut s: String) -> String {
    s.push('!');
    s // moved back out
}

fn makes_copy(n: i32) {
    println!("makes_copy got {n}");
}

fn main() {
    let a = String::from("hi");
    takes(a); // a moved: unusable after this line

    let n = 7;
    makes_copy(n); // i32 is Copy: n still usable
    println!("n is still {n}");

    let b = gives();
    let c = takes_and_gives_back(b);
    println!("{c}");
}
```

```console
$ cd basics
$ cargo run -q --bin ownership_functions
takes got hi
makes_copy got 7
n is still 7
yours!
```

Moving a value into a function and getting it back works, but it is clumsy if the function only needs to look at the value. That is what references are for ([section 11](#11-references-and-borrowing)). A function signature tells you what it does with its argument:

| Parameter | Meaning |
|---|---|
| `s: String` | "give it to me": the function takes ownership (to store it, send it elsewhere or consume it) |
| `s: &String` or better `s: &str` | "let me look at it": shared borrow |
| `s: &mut String` | "let me change it": exclusive borrow |

### Drop and drop order

When a value is dropped, Rust first runs its `Drop::drop` method, if it has one, and then drops each of its fields. You implement `Drop` to release resources: files, sockets, locks, memory obtained from C. (`Drop` is a trait; traits are covered in [guide 02](02-traits-generics-lifetimes.md). Here we only use it to watch drops happen.)

```rust
// file: basics/src/bin/drop_order.rs
struct Noisy(&'static str);

impl Drop for Noisy {
    fn drop(&mut self) {
        println!("  drop {}", self.0);
    }
}

struct Pair {
    _first: Noisy,
    _second: Noisy,
}

fn make(name: &'static str) -> Noisy {
    Noisy(name)
}

fn main() {
    println!("1. locals are dropped in reverse order of declaration:");
    {
        let _a = Noisy("a");
        let _b = Noisy("b");
        let _c = Noisy("c");
    }

    println!("2. struct fields are dropped in declaration order:");
    {
        let _p = Pair { _first: Noisy("first"), _second: Noisy("second") };
    }

    println!("3. vector elements are dropped in order:");
    {
        let _v = vec![Noisy("v0"), Noisy("v1"), Noisy("v2")];
    }

    println!("4. drop() ends a value early:");
    let d = Noisy("d");
    drop(d);
    println!("   after drop(d)");

    println!("5. assigning to a variable drops its old value:");
    let mut x = Noisy("x-old");
    println!("   x holds {}", x.0);
    x = Noisy("x-new");
    println!("   after the assignment, x holds {}", x.0);

    println!("6. a moved-out value is dropped by its new owner, not twice:");
    let y = Noisy("y");
    let moved = y;
    drop(moved);

    println!("7. a temporary is dropped at the end of its statement:");
    let len = make("temporary").0.len();
    println!("   len = {len}");

    println!("8. `let _ = expr` drops at once; `let _name = expr` keeps it:");
    let _ = make("underscore");
    let _kept = make("kept");
    println!("   end of main");
}
```

```console
$ cd basics
$ cargo run -q --bin drop_order
1. locals are dropped in reverse order of declaration:
  drop c
  drop b
  drop a
2. struct fields are dropped in declaration order:
  drop first
  drop second
3. vector elements are dropped in order:
  drop v0
  drop v1
  drop v2
4. drop() ends a value early:
  drop d
   after drop(d)
5. assigning to a variable drops its old value:
   x holds x-old
  drop x-old
   after the assignment, x holds x-new
6. a moved-out value is dropped by its new owner, not twice:
  drop y
7. a temporary is dropped at the end of its statement:
  drop temporary
   len = 9
8. `let _ = expr` drops at once; `let _name = expr` keeps it:
  drop underscore
   end of main
  drop kept
  drop x-new
```

Rules worth remembering:

- Local variables are dropped in **reverse** order of declaration, so a value declared later (which may refer to an earlier one) goes first.
- Fields, elements of arrays and vectors, and tuple parts are dropped in **forward** order.
- A moved-out variable is not dropped at the end of its scope; its new owner is responsible. If a move happens only on some paths (`if cond { consume(x) }`), the compiler keeps a hidden **drop flag** and drops the value at the end of the scope only when it was not moved.
- Temporaries (values created inside an expression and not bound to a name) are dropped at the end of the enclosing statement.
- `let _ = value;` does **not** bind anything: a temporary is dropped immediately. `let _guard = lock();` keeps it to the end of the scope. This difference matters for locks and guards ([guide 05](05-concurrency-and-async.md)).
- You cannot call `x.drop()` yourself (error E0040); call `drop(x)`, which is just a function that takes ownership and lets the value go out of scope.
- Values are also dropped when the stack unwinds after a panic. They are *not* dropped if you call `std::process::exit` or if you leak them on purpose with `std::mem::forget` or `Box::leak`. Leaking is safe in Rust (it is not undefined behavior), just usually a bug.

### Partial moves and moving out of things you don't own

You can move a single field out of a struct you own. The struct becomes **partially moved**: you can still use the other fields, but not the whole struct.

```rust
// file: basics/src/bin/partial_move.rs
#[derive(Debug)]
struct Person {
    name: String,
    age: u32,
}

fn main() {
    let p = Person { name: String::from("Ada"), age: 36 };
    let name = p.name; // moves the String out of p
    println!("{name} is {}", p.age); // p.age (Copy) is still usable
    // println!("{p:?}");           // error: borrow of partially moved value

    // Destructuring moves the fields out and consumes the struct.
    let q = Person { name: String::from("Grace"), age: 45 };
    let Person { name: qn, age: qa } = q;
    println!("{qn} {qa}");
}
```

```console
$ cd basics
$ cargo run -q --bin partial_move
Ada is 36
Grace 45
```

What you cannot do is move a value out of something you only borrow, or out of a vector by indexing: the vector (or the owner behind the reference) would be left with a hole. That is error **E0507**:

```rust
// file: errors/src/bin/e0507.rs
// ❌ does not compile
fn main() {
    let names = vec![String::from("a"), String::from("b")];
    let first = names[0];
    println!("{first} {}", names.len());
}
```

```console
$ cd errors
$ cargo build -q --bin e0507
error[E0507]: cannot move out of index of `Vec<String>`
 --> src/bin/e0507.rs:5:17
  |
5 |     let first = names[0];
  |                 ^^^^^^^^ move occurs because value has type `String`, which does not implement the `Copy` trait
  |
help: consider borrowing here
  |
5 |     let first = &names[0];
  |                 +
help: consider cloning the value if the performance cost is acceptable
  |
5 |     let first = names[0].clone();
  |                         ++++++++

For more information about this error, try `rustc --explain E0507`.
error: could not compile `errors` (bin "e0507") due to 1 previous error
```

The standard library has tools for getting a value out while leaving something valid behind:

```rust
// file: basics/src/bin/take_replace.rs
use std::mem;

#[derive(Debug, Default)]
struct Buffer {
    data: Vec<u8>,
    label: String,
}

fn flush(buf: &mut Buffer) -> Vec<u8> {
    // We only have &mut Buffer, so we cannot move `data` out...
    // ...but we can swap an empty Vec in and take the old one.
    mem::take(&mut buf.data)
}

fn main() {
    let mut names = vec![String::from("a"), String::from("b"), String::from("c")];

    let first = names[0].clone(); // 1. clone (costs an allocation)
    let taken = mem::take(&mut names[1]); // 2. take: leaves Default::default() ("")
    let replaced = mem::replace(&mut names[2], String::from("z")); // 3. replace with a value
    println!("{first} {taken} {replaced} -> {names:?}");

    let removed = names.remove(0); // 4. remove: shifts later elements left
    let swapped = names.swap_remove(0); // 5. swap_remove: O(1), moves the last element into the hole
    println!("{removed:?} {swapped:?} -> {names:?}");

    let mut slot: Option<String> = Some(String::from("x"));
    let inner = slot.take(); // 6. Option::take leaves None behind
    println!("{inner:?} {slot:?}");

    let mut a = String::from("left");
    let mut b = String::from("right");
    mem::swap(&mut a, &mut b); // 7. swap two values in place
    println!("{a} {b}");

    let mut buf = Buffer { data: vec![1, 2, 3], label: "log".into() };
    let out = flush(&mut buf);
    println!("{out:?} {} {:?}", buf.label, buf.data);

    for s in vec![String::from("p"), String::from("q")] {
        // 8. into_iter (what `for` uses on a Vec) moves each element out
        let owned: String = s;
        print!("{owned} ");
    }
    println!();
}
```

```console
$ cd basics
$ cargo run -q --bin take_replace
a b c -> ["a", "", "z"]
"a" "" -> ["z"]
Some("x") None
right left
[1, 2, 3] log []
p q
```

---

## 11. References and borrowing

Moving values in and out of every function would be unbearable. A **reference** lets code use a value without owning it; creating a reference is called **borrowing**. A reference is a pointer that the compiler has proved valid: it always points to a live value of the right type, never to freed memory, and never null.

- `&T` is a **shared reference**: read-only access (except through types designed for shared mutation, see *interior mutability* in [guide 03](03-std-collections-errors-io.md)). You can have as many as you like at the same time.
- `&mut T` is a **mutable (exclusive) reference**: read and write access. While it exists, nothing else may access the value at all.

```rust
// file: basics/src/bin/borrowing.rs
fn length(s: &String) -> usize {
    s.len() // can read through the reference
} // s goes out of scope, but it owns nothing, so nothing is dropped

fn shout(s: &mut String) {
    s.push_str("!!!"); // can modify through the reference
}

fn main() {
    let mut s = String::from("hello");

    let n = length(&s); // & creates a shared reference
    println!("{s} has {n} bytes"); // s is still ours

    shout(&mut s); // &mut creates a mutable reference (s must be `mut`)
    println!("{s}");

    // Dereferencing with * to read or write the value behind a reference.
    let mut x = 10;
    let r = &mut x;
    *r += 1;
    println!("x = {x}");

    // Method calls and field access dereference automatically ("auto-deref"),
    // through as many levels as needed.
    let rr: &&String = &&s;
    println!("{}", rr.len());

    // Comparison operators compare the values, not the addresses.
    let a = 5;
    let b = 5;
    println!("{} {}", &a == &b, std::ptr::eq(&a, &b));
}
```

```console
$ cd basics
$ cargo run -q --bin borrowing
hello has 5 bytes
hello!!!
x = 11
8
true false
```

### The borrowing rules

At any point in the program, for any value, you may have **either**:

- any number of shared references `&T`, **or**
- exactly one mutable reference `&mut T`,

and every reference must be **valid**: it cannot outlive the value it points to.

The short form is "aliasing XOR mutability": data can be shared, or it can be mutated, but not both at the same time. This one rule prevents several classes of bugs:

- **Iterator invalidation**: modifying a collection while a reference into it (or an iterator over it) exists.
- **Dangling references**: a reference to something that has been freed or moved.
- **Data races**: two threads accessing the same data with at least one writing ([guide 05](05-concurrency-and-async.md) shows that the same rule, plus the `Send` and `Sync` traits, is what makes Rust's concurrency safe).
- **Surprising aliasing**: a function that takes `&mut a` and `&b` knows they are different objects, which also lets the compiler optimize more aggressively (like C's `restrict`, but checked).

The checker that enforces these rules is the **borrow checker**. The rest of this section shows each of its errors with the real message, and the usual fix.

### E0499: two mutable borrows at once

```rust
// file: errors/src/bin/e0499.rs
// ❌ does not compile
fn main() {
    let mut s = String::from("hello");
    let r1 = &mut s;
    let r2 = &mut s;
    r1.push('1');
    r2.push('2');
    println!("{s}");
}
```

```console
$ cd errors
$ cargo build -q --bin e0499
error[E0499]: cannot borrow `s` as mutable more than once at a time
 --> src/bin/e0499.rs:6:14
  |
5 |     let r1 = &mut s;
  |              ------ first mutable borrow occurs here
6 |     let r2 = &mut s;
  |              ^^^^^^ second mutable borrow occurs here
7 |     r1.push('1');
  |     -- first borrow later used here

For more information about this error, try `rustc --explain E0499`.
error: could not compile `errors` (bin "e0499") due to 1 previous error
```

If two mutable references to the same `String` could exist, `r1.push` could reallocate the buffer while `r2` still points at the old one. Fix: use one reference at a time (finish with `r1` before creating `r2`), or restructure so only one piece of code mutates.

### E0502: a shared borrow and a mutable borrow at once

This is the classic iterator-invalidation bug that C++ compiles happily: holding a reference to an element while pushing to the vector, which may reallocate and leave the reference dangling.

```rust
// file: errors/src/bin/e0502.rs
// ❌ does not compile
fn main() {
    let mut v = vec![1, 2, 3];
    let first = &v[0];
    v.push(4);
    println!("first = {first}");
}
```

```console
$ cd errors
$ cargo build -q --bin e0502
error[E0502]: cannot borrow `v` as mutable because it is also borrowed as immutable
 --> src/bin/e0502.rs:6:5
  |
5 |     let first = &v[0];
  |                  - immutable borrow occurs here
6 |     v.push(4);
  |     ^^^^^^^^^ mutable borrow occurs here
7 |     println!("first = {first}");
  |                        ----- immutable borrow later used here

For more information about this error, try `rustc --explain E0502`.
error: could not compile `errors` (bin "e0502") due to 1 previous error
```

Fixes: copy the value out (`let first = v[0];`, since `i32` is `Copy`), or do the push first, or keep an index instead of a reference.

### Non-lexical lifetimes: a borrow ends at its last use

A borrow does not last until the end of the block that contains it; it lasts until the **last use** of the reference. This is called **non-lexical lifetimes** (NLL, since 2018). The program above becomes valid when the last use of `first` comes before the push:

```rust
// file: basics/src/bin/nll.rs
fn main() {
    let mut v = vec![1, 2, 3];

    let first = &v[0];
    println!("first = {first}"); // last use of `first`: the shared borrow ends here

    v.push(4); // fine now
    println!("{v:?}");

    let mut s = String::from("hello");
    let r1 = &s;
    let r2 = &s;
    println!("{r1} {r2}"); // last use of r1 and r2
    let r3 = &mut s; // fine: no shared borrow is alive any more
    r3.push('!');
    println!("{r3}");
}
```

```console
$ cd basics
$ cargo run -q --bin nll
first = 1
[1, 2, 3, 4]
hello hello
hello!
```

So when you get a borrow error, look at *where the earlier reference is used later*: the message always points at it ("immutable borrow later used here"). Moving that use earlier, or not keeping the reference around, is often the whole fix.

### E0506: assigning to a value while it is borrowed

```rust
// file: errors/src/bin/e0506.rs
// ❌ does not compile
fn main() {
    let mut score = 10;
    let r = &score;
    score = 20;
    println!("{r}");
}
```

```console
$ cd errors
$ cargo build -q --bin e0506
error[E0506]: cannot assign to `score` because it is borrowed
 --> src/bin/e0506.rs:6:5
  |
5 |     let r = &score;
  |             ------ `score` is borrowed here
6 |     score = 20;
  |     ^^^^^^^^^^ `score` is assigned to here but it was already borrowed
7 |     println!("{r}");
  |                - borrow later used here

warning: value assigned to `score` is never read
 --> src/bin/e0506.rs:6:5
  |
6 |     score = 20;
  |     ^^^^^^^^^^
  |
  = help: maybe it is overwritten before being read?
  = note: `#[warn(unused_assignments)]` (part of `#[warn(unused)]`) on by default

For more information about this error, try `rustc --explain E0506`.
error: could not compile `errors` (bin "e0506") due to 1 previous error; 1 warning emitted
```

### E0505: moving a value while it is borrowed

```rust
// file: errors/src/bin/e0505.rs
// ❌ does not compile
fn consume(s: String) {
    println!("consumed {s}");
}

fn main() {
    let s = String::from("hello");
    let r = &s;
    consume(s);
    println!("{r}");
}
```

```console
$ cd errors
$ cargo build -q --bin e0505
error[E0505]: cannot move out of `s` because it is borrowed
  --> src/bin/e0505.rs:10:13
   |
 8 |     let s = String::from("hello");
   |         - binding `s` declared here
 9 |     let r = &s;
   |             -- borrow of `s` occurs here
10 |     consume(s);
   |             ^ move out of `s` occurs here
11 |     println!("{r}");
   |                - borrow later used here
   |
help: consider cloning the value if the performance cost is acceptable
   |
 9 |     let r = &s.clone();
   |               ++++++++

For more information about this error, try `rustc --explain E0505`.
error: could not compile `errors` (bin "e0505") due to 1 previous error
```

Moving `s` into `consume` will free it at the end of that function, so `r` would point to freed memory.

### E0597: the borrowed value does not live long enough

A reference cannot outlive its value. Here `x` dies at the end of the inner block, but `r` is used after it:

```rust
// file: errors/src/bin/e0597.rs
// ❌ does not compile
fn main() {
    let r;
    {
        let x = 5;
        r = &x;
    }
    println!("r = {r}");
}
```

```console
$ cd errors
$ cargo build -q --bin e0597
error[E0597]: `x` does not live long enough
 --> src/bin/e0597.rs:7:13
  |
6 |         let x = 5;
  |             - binding `x` declared here
7 |         r = &x;
  |             ^^ borrowed value does not live long enough
8 |     }
  |     - `x` dropped here while still borrowed
9 |     println!("r = {r}");
  |                    - borrow later used here

For more information about this error, try `rustc --explain E0597`.
error: could not compile `errors` (bin "e0597") due to 1 previous error
```

This is the error that dangling pointers become in Rust. The fix is to make the value live longer (declare `x` in the outer scope) or to store the value itself instead of a reference.

### E0716: a temporary dropped while still borrowed

A **temporary** is a value created in the middle of an expression and not stored in a variable. It is dropped at the end of the statement, so a reference into it cannot be kept:

```rust
// file: errors/src/bin/e0716.rs
// ❌ does not compile
fn main() {
    let name: &str = String::from("Ferris").as_str();
    println!("{name}");
}
```

```console
$ cd errors
$ cargo build -q --bin e0716
error[E0716]: temporary value dropped while borrowed
 --> src/bin/e0716.rs:4:22
  |
4 |     let name: &str = String::from("Ferris").as_str();
  |                      ^^^^^^^^^^^^^^^^^^^^^^         - temporary value is freed at the end of this statement
  |                      |
  |                      creates a temporary value which is freed while still in use
5 |     println!("{name}");
  |                ---- borrow later used here
  |
help: consider using a `let` binding to create a longer lived value
  |
4 ~     let binding = String::from("Ferris");
5 ~     let name: &str = binding.as_str();
  |

For more information about this error, try `rustc --explain E0716`.
error: could not compile `errors` (bin "e0716") due to 1 previous error
```

The fix is what the help text says: bind the owner to a variable first (`let owned = String::from("Ferris"); let name = owned.as_str();`). As a convenience, Rust *extends* the life of a temporary when you take a reference to it directly in a `let` (`let r = &String::from("x");` is fine: the string lives as long as `r`). It does not do that through a method call like `as_str()`, which is why the example fails.

### E0106: returning a reference to a local

A function cannot return a reference to one of its own local variables, because they are dropped when it returns. The compiler stops you before it even checks the body, because the signature does not say what the returned reference borrows from:

```rust
// file: errors/src/bin/e0106.rs
// ❌ does not compile
fn dangle() -> &String {
    let s = String::from("hi");
    &s
}

fn main() {
    println!("{}", dangle());
}
```

```console
$ cd errors
$ cargo build -q --bin e0106
error[E0106]: missing lifetime specifier
 --> src/bin/e0106.rs:3:16
  |
3 | fn dangle() -> &String {
  |                ^ expected named lifetime parameter
  |
  = help: this function's return type contains a borrowed value, but there is no value for it to be borrowed from
help: consider using the `'static` lifetime, but this is uncommon unless you're returning a borrowed value from a `const` or a `static`
  |
3 | fn dangle() -> &'static String {
  |                 +++++++
help: instead, you are more likely to want to return an owned value
  |
3 - fn dangle() -> &String {
3 + fn dangle() -> String {
  |

For more information about this error, try `rustc --explain E0106`.
error: could not compile `errors` (bin "e0106") due to 1 previous error
```

The compiler offers two fixes. The first (`'static`) is wrong here: it would only lead to the next error, because `s` does not live forever. The second is right: return the owned value, `fn no_dangle() -> String { String::from("hi") }`. Lifetime annotations, which say what a returned reference borrows from, are covered in [guide 02](02-traits-generics-lifetimes.md); for references derived from parameters, the compiler infers them in common cases (the *elision rules*).

### E0596: borrowing an immutable binding as mutable

```rust
// file: errors/src/bin/e0596.rs
// ❌ does not compile
fn main() {
    let v = Vec::new();
    v.push(1);
    println!("{v:?}");
}
```

```console
$ cd errors
$ cargo build -q --bin e0596
error[E0596]: cannot borrow `v` as mutable, as it is not declared as mutable
 --> src/bin/e0596.rs:5:5
  |
5 |     v.push(1);
  |     ^ cannot borrow as mutable
  |
help: consider changing this to be mutable
  |
4 |     let mut v = Vec::new();
  |         +++

For more information about this error, try `rustc --explain E0596`.
error: could not compile `errors` (bin "e0596") due to 1 previous error
```

`push` takes `&mut self`, so calling it borrows `v` mutably, which requires `let mut v`.

### Reborrowing

`&mut T` is not `Copy` (two copies would be two mutable references). So how can you pass the same `&mut` to a function twice? Because Rust implicitly **reborrows**: when a `&mut T` is passed where a `&mut T` is expected, the compiler passes `&mut *r`, a new, shorter mutable borrow *through* `r`. While the reborrow is alive, `r` itself is frozen; when it ends, `r` is usable again.

```rust
// file: basics/src/bin/reborrow.rs
fn add_one(v: &mut Vec<i32>) {
    v.push(1);
}

fn main() {
    let mut v = Vec::new();
    let r = &mut v;

    add_one(r); // implicit reborrow: add_one(&mut *r)
    add_one(r); // r is usable again: the first reborrow ended
    r.push(2); // method calls reborrow too

    // An explicit reborrow, and a shared reborrow of a mutable reference:
    let again: &mut Vec<i32> = &mut *r;
    again.push(3);
    let peek: &Vec<i32> = &*r;
    println!("{peek:?}");

    // `let r2 = r;` without a type annotation MOVES the reference instead
    let r2 = r;
    r2.push(4);
    // r.push(5); // error[E0382]: borrow of moved value: `r`
    println!("{v:?}");
}
```

```console
$ cd basics
$ cargo run -q --bin reborrow
[1, 1, 2, 3]
[1, 1, 2, 3, 4]
```

Reborrowing is automatic when the target type is known to be `&mut T` (function arguments, annotated `let`). In generic code where the parameter is just `T`, the reference is moved instead; writing `&mut *r` explicitly fixes such cases.

### Two-phase borrows

This looks as if it breaks the rules: `v.push(v.len())` needs `&mut v` for `push` and `&v` for `len` at the same time. It compiles thanks to **two-phase borrows**: for method calls with an autoref'd `&mut self`, the mutable borrow is first *reserved* while the arguments are evaluated, and only *activated* when the call starts. Shared reads are allowed during the reservation, mutations are not.

```rust
// file: basics/src/bin/two_phase.rs
fn main() {
    let mut v = vec![10, 20];
    v.push(v.len()); // OK: len() reads during the reservation phase
    v.push(v[0] + v[1]); // OK: reads only
    println!("{v:?}");

    let mut s = String::from("ab");
    s.push_str(&s.clone()); // OK: clone() finishes before the push starts
    println!("{s}");
}
```

```console
$ cd basics
$ cargo run -q --bin two_phase
[10, 20, 2, 30]
abab
```

But an argument that *mutates* the same value during the reservation is still rejected:

```rust
// file: errors/src/bin/two_phase_fail.rs
// ❌ does not compile
fn main() {
    let mut v = vec![1, 2, 3];
    v.push(v.pop().unwrap());
    println!("{v:?}");
}
```

```console
$ cd errors
$ cargo build -q --bin two_phase_fail
error[E0499]: cannot borrow `v` as mutable more than once at a time
 --> src/bin/two_phase_fail.rs:5:12
  |
5 |     v.push(v.pop().unwrap());
  |     - ---- ^ second mutable borrow occurs here
  |     | |
  |     | first borrow later used by call
  |     first mutable borrow occurs here
  |
help: try adding a local storing this argument...
 --> src/bin/two_phase_fail.rs:5:12
  |
5 |     v.push(v.pop().unwrap());
  |            ^^^^^^^
help: ...and then using that local as the argument to this call
 --> src/bin/two_phase_fail.rs:5:5
  |
5 |     v.push(v.pop().unwrap());
  |     ^^^^^^^^^^^^^^^^^^^^^^^^

For more information about this error, try `rustc --explain E0499`.
error: could not compile `errors` (bin "two_phase_fail") due to 1 previous error
```

Fix: evaluate the argument first, `let last = v.pop().unwrap(); v.push(last);`.

### Borrowing disjoint fields

The borrow checker tracks fields of a local struct separately, so you can mutably borrow two different fields at once. It cannot see through a method call, though: a method that takes `&mut self` borrows the *whole* struct.

```rust
// file: basics/src/bin/disjoint_fields.rs
struct Game {
    players: Vec<String>,
    log: Vec<String>,
}

impl Game {
    fn players_mut(&mut self) -> &mut Vec<String> {
        &mut self.players
    }
}

fn main() {
    let mut g = Game { players: vec!["ann".into(), "bob".into()], log: Vec::new() };

    // Two mutable borrows of two different fields: fine.
    let players = &mut g.players;
    let log = &mut g.log;
    for p in players.iter_mut() {
        p.make_ascii_uppercase();
        log.push(format!("renamed {p}"));
    }
    println!("{:?} {:?}", g.players, g.log);

    // Through a method, the whole struct is borrowed. This version would fail
    // with E0499 if `g.log.push` were inside the loop:
    let ps = g.players_mut();
    ps.push("cy".into());
    g.log.push("added cy".into()); // fine: `ps` is no longer used
    println!("{:?} {:?}", g.players, g.log.len());

    // Slices can be split into disjoint mutable halves.
    let mut nums = [1, 2, 3, 4];
    let (left, right) = nums.split_at_mut(2);
    left[0] += right[1];
    println!("{nums:?}");
}
```

```console
$ cd basics
$ cargo run -q --bin disjoint_fields
["ANN", "BOB"] ["renamed ANN", "renamed BOB"]
["ANN", "BOB", "cy"] 3
[5, 2, 3, 4]
```

When a method-level borrow is in your way, the usual fixes are: borrow the fields directly inside the module that owns the struct; split the struct into smaller ones; or have the method return several field references at once (`fn parts_mut(&mut self) -> (&mut A, &mut B)`).

### References are values too

- `&T` is `Copy`: passing a shared reference copies the pointer.
- A reference to a reference is fine (`&&T`), and auto-deref takes care of method calls.
- A reference is never null. "Maybe a reference" is `Option<&T>`, which has the same size as a raw pointer: the `None` case is stored as the null address (the **null-pointer niche**).
- `&mut T` coerces to `&T` where a shared reference is expected (but not the other way).
- References to the same value can be compared by address with `std::ptr::eq`.

**Compared with C++:** a Rust reference is like a C++ pointer that can never be null or dangling, with `const T*`-style read-only access by default. Unlike a C++ reference (`T&`), it is a real value: you can store it, reassign the variable to point elsewhere and compare it. **Compared with Java and C#:** object variables there are shared, mutable references that the GC keeps alive; there is no compile-time limit on aliasing or mutation. Rust's rules are stricter and catch real bugs (a `ConcurrentModificationException` in Java is a run-time version of E0502).

---

## 12. Slices

A **slice** is a borrowed view into a contiguous sequence of elements: part or all of an array, a `Vec`, or a `String`. It does not own the data. A slice reference is a **fat pointer**: a pointer to the first element plus a length.

- `&[T]`: a shared slice of `T`; `&mut [T]`: a mutable slice.
- `&str`: a string slice, a view into UTF-8 bytes.

```rust
// file: basics/src/bin/slices.rs
use std::mem::size_of;

fn sum(xs: &[i32]) -> i32 {
    let mut total = 0;
    for x in xs {
        total += x;
    }
    total
}

fn main() {
    let arr = [10, 20, 30, 40, 50];
    let v = vec![1, 2, 3];

    // Range syntax picks a part: start..end (end excluded)
    let mid: &[i32] = &arr[1..4];
    let head = &arr[..2]; // from the start
    let tail = &arr[3..]; // to the end
    let all = &arr[..]; // everything
    println!("{mid:?} {head:?} {tail:?} {}", all.len());

    // One function serves arrays, vectors and parts of them:
    println!("{} {} {} {}", sum(&arr), sum(&v), sum(&v[1..]), sum(&[]));

    // A slice reference is two words: pointer + length.
    println!("&i32: {} bytes, &[i32]: {} bytes, &str: {} bytes",
        size_of::<&i32>(), size_of::<&[i32]>(), size_of::<&str>());

    // Mutable slices change the underlying data.
    let mut data = [5, 3, 8, 1];
    let part = &mut data[..3];
    part[0] = 50;
    part.sort();
    println!("{data:?}");
}
```

```console
$ cd basics
$ cargo run -q --bin slices
[20, 30, 40] [10, 20] [40, 50] 5
150 6 5 0
&i32: 8 bytes, &[i32]: 16 bytes, &str: 16 bytes
[3, 8, 50, 1]
```

The slice range is checked: `&arr[2..10]` panics with "range end index 10 out of range for slice of length 5". Use `arr.get(2..10)`, which returns `Option<&[T]>`, when the range comes from input.

### Prefer slices in function parameters

`&Vec<T>` derefs to `&[T]`, and `&String` derefs to `&str`, automatically (this is **deref coercion**, explained with the `Deref` trait in [guide 02](02-traits-generics-lifetimes.md)). So a function that takes `&[T]` or `&str` accepts more callers than one that takes `&Vec<T>` or `&String`, at no cost. Clippy flags `&Vec<T>` and `&String` parameters (`ptr_arg`).

```rust
// file: basics/src/bin/slice_params.rs
fn first_word(s: &str) -> &str {
    match s.find(' ') {
        Some(i) => &s[..i],
        None => s,
    }
}

fn largest(xs: &[i32]) -> Option<i32> {
    let mut best = *xs.first()?; // `?` returns None early if the slice is empty
    for &x in xs {
        if x > best {
            best = x;
        }
    }
    Some(best)
}

fn main() {
    let owned = String::from("hello world");
    println!("{}", first_word(&owned)); // &String -> &str
    println!("{}", first_word("literal words")); // &'static str
    println!("{}", first_word(&owned[6..])); // a slice of a String

    let v = vec![3, 9, 2];
    let arr = [7, 1];
    println!("{:?} {:?} {:?}", largest(&v), largest(&arr), largest(&[]));
}
```

```console
$ cd basics
$ cargo run -q --bin slice_params
hello
literal
world
Some(9) Some(7) None
```

`first_word` returns a slice that borrows from its argument. The compiler links the two (lifetime elision, see [guide 02](02-traits-generics-lifetimes.md)), so it will not let the `String` be modified or dropped while the returned word is in use:

```rust
// file: errors/src/bin/slice_borrow.rs
// ❌ does not compile
fn first_word(s: &str) -> &str {
    s.split(' ').next().unwrap_or("")
}

fn main() {
    let mut s = String::from("hello world");
    let word = first_word(&s);
    s.clear();
    println!("first word: {word}");
}
```

```console
$ cd errors
$ cargo build -q --bin slice_borrow
error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable
  --> src/bin/slice_borrow.rs:10:5
   |
 9 |     let word = first_word(&s);
   |                           -- immutable borrow occurs here
10 |     s.clear();
   |     ^^^^^^^^^ mutable borrow occurs here
11 |     println!("first word: {word}");
   |                            ---- immutable borrow later used here

For more information about this error, try `rustc --explain E0502`.
error: could not compile `errors` (bin "slice_borrow") due to 1 previous error
```

In C you would return an index or a pointer, and nothing would stop the string from changing underneath it.

### Useful slice methods

Slices have a large set of methods (and `Vec` and arrays get all of them through deref). A selection:

```rust
// file: basics/src/bin/slice_methods.rs
fn main() {
    let mut data = [5, 3, 8, 1, 9, 2];

    data.sort(); // stable sort; sort_unstable() is faster and in place
    println!("sorted:   {data:?}");
    println!("first {:?} last {:?} contains 8? {}", data.first(), data.last(), data.contains(&8));
    println!("binary_search(8) = {:?}, (4) = {:?}", data.binary_search(&8), data.binary_search(&4));
    println!("iter max {:?}, position of 9 {:?}", data.iter().max(), data.iter().position(|&x| x == 9));

    let (left, right) = data.split_at(2);
    println!("split_at: {left:?} | {right:?}");

    print!("windows(2): ");
    for w in data.windows(2) {
        print!("{w:?} ");
    }
    println!();
    print!("chunks(4):  ");
    for c in data.chunks(4) {
        print!("{c:?} ");
    }
    println!();

    data.reverse();
    data.swap(0, 5);
    data.rotate_left(1);
    println!("reverse, swap, rotate: {data:?}");

    let (a, b) = data.split_at_mut(3); // two disjoint mutable halves
    a[0] += b[0];
    println!("after split_at_mut: {data:?}");

    data.fill(0);
    data[..2].copy_from_slice(&[7, 7]);
    println!("fill + copy_from_slice: {data:?}");

    println!("starts_with [7, 7]? {}", data.starts_with(&[7, 7]));
    let joined = [[1, 2], [3, 4]].concat();
    let words = ["a", "b", "c"].join("-");
    println!("{joined:?} {words}");

    // Splitting by a predicate, and getting a fixed-size array from a slice
    let parts: Vec<&[i32]> = [1, 0, 2, 3, 0, 4].split(|&x| x == 0).collect();
    let pair: Option<&[i32; 2]> = data[..2].as_array();
    println!("{parts:?} {pair:?}");
}
```

```console
$ cd basics
$ cargo run -q --bin slice_methods
sorted:   [1, 2, 3, 5, 8, 9]
first Some(1) last Some(9) contains 8? true
binary_search(8) = Ok(4), (4) = Err(3)
iter max Some(9), position of 9 Some(5)
split_at: [1, 2] | [3, 5, 8, 9]
windows(2): [1, 2] [2, 3] [3, 5] [5, 8] [8, 9]
chunks(4):  [1, 2, 3, 5] [8, 9]
reverse, swap, rotate: [8, 5, 3, 2, 9, 1]
after split_at_mut: [10, 5, 3, 2, 9, 1]
fill + copy_from_slice: [7, 7, 0, 0, 0, 0]
starts_with [7, 7]? true
[1, 2, 3, 4] a-b-c
[[1], [2, 3], [4]] Some([7, 7])
```

### String slices and UTF-8 boundaries

A `&str` is a slice of bytes that are guaranteed to be valid UTF-8. String slicing uses **byte** offsets, and a slice boundary in the middle of a multi-byte character is a panic, not a garbled string:

```rust
// file: basics/src/bin/str_boundaries.rs
fn main() {
    let s = "héllo"; // 'é' takes 2 bytes in UTF-8
    println!("len in bytes = {}, chars = {}", s.len(), s.chars().count());
    println!("{}", &s[0..1]); // "h"
    println!("{}", &s[0..3]); // "hé"
    println!("is 2 a char boundary? {}", s.is_char_boundary(2));
    println!("get(0..2) = {:?}", s.get(0..2)); // safe version: None
    println!("{}", &s[0..2]); // panics
}
```

```console
$ cd basics
$ cargo run -q --bin str_boundaries
len in bytes = 6, chars = 5
h
hé
is 2 a char boundary? false
get(0..2) = None

thread 'main' (<any>) panicked at src/bin/str_boundaries.rs:9:22:
end byte index 2 is not a char boundary; it is inside 'é' (bytes 1..3 of string)
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

Use `get` with ranges that come from outside, and use `char_indices()` or `find()` to compute boundaries instead of guessing byte counts.

---

## 13. `String` and `&str` basics

Rust has two main string types, and knowing which to use is half of writing comfortable Rust:

| | `String` | `&str` |
|---|---|---|
| What | an owned, growable, heap-allocated UTF-8 buffer | a borrowed view into UTF-8 bytes stored somewhere else |
| Like | `std::string` (C++), `StringBuilder` (Java/C#) | `std::string_view` (C++), `ReadOnlySpan<char>` (C#) |
| Size | 3 words (pointer, length, capacity) | 2 words (pointer, length) |
| Can grow? | yes (`push`, `push_str`, `+=`) | no |
| Literal | — | `"text"` has type `&'static str` (the bytes are stored in the binary) |
| Use for | struct fields, return values, building text | function parameters, reading text |

```rust
// file: basics/src/bin/strings.rs
fn greet(name: &str) -> String {
    format!("Hello, {name}!") // returns a new owned String
}

fn main() {
    // Creating Strings
    let a = String::from("one");
    let b = "two".to_string();
    let c = "three".to_owned();
    let d: String = "four".into();
    let e = format!("{a}-{b}");
    let mut s = String::new();
    s.push_str("hi");
    s.push(' ');
    s += "there"; // += takes a &str
    println!("{a} {b} {c} {d} {e} | {s}");

    // &String coerces to &str, and so does a String slice
    println!("{}", greet(&s));
    println!("{}", greet("literal"));
    println!("{}", greet(&e[..3]));

    // + takes ownership of the left side and borrows the right side
    let hello = String::from("Hello, ");
    let world = String::from("world");
    let joined = hello + &world; // `hello` is moved into `joined`
    println!("{joined} (world is still usable: {world})");

    // From &str to String and back
    let owned: String = "slice".to_string();
    let borrowed: &str = &owned; // or owned.as_str()
    println!("{owned} {borrowed}");

    // Lengths are in bytes; chars() iterates Unicode scalar values.
    let word = "naïve";
    println!("{} bytes, {} chars", word.len(), word.chars().count());
    for (i, ch) in word.char_indices() {
        print!("{i}:{ch} ");
    }
    println!();
    println!("{:?}", word.as_bytes());

    // Common operations on &str
    let line = "  key = value  ";
    let trimmed = line.trim();
    if let Some((k, v)) = trimmed.split_once('=') {
        println!("[{}] [{}]", k.trim(), v.trim());
    }
    println!("{} {} {}", trimmed.to_uppercase(), trimmed.starts_with("key"), trimmed.replace(' ', ""));
    let parts: Vec<&str> = "a,b,,c".split(',').collect();
    println!("{parts:?}");
    let n: i32 = " 42 ".trim().parse().expect("a number");
    println!("{}", n * 2);
}
```

```console
$ cd basics
$ cargo run -q --bin strings
one two three four one-two | hi there
Hello, hi there!
Hello, literal!
Hello, one!
Hello, world (world is still usable: world)
slice slice
6 bytes, 5 chars
0:n 1:a 2:ï 4:v 5:e
[110, 97, 195, 175, 118, 101]
[key] [value]
KEY = VALUE true key=value
["a", "b", "", "c"]
84
```

You cannot index a string with an integer (`s[0]`): with UTF-8, "the character at position 0" is not a constant-time byte lookup, and a byte is not a character. The compiler says so:

```rust
// file: errors/src/bin/string_index.rs
// ❌ does not compile
fn main() {
    let s = String::from("hello");
    let c = s[0];
    println!("{c}");
}
```

```console
$ cd errors
$ cargo build -q --bin string_index
error[E0277]: the type `str` cannot be indexed by `{integer}`
   --> src/bin/string_index.rs:5:15
    |
  5 |     let c = s[0];
    |               ^ string indices are ranges of `usize`
    |
    = help: the trait `SliceIndex<str>` is not implemented for `{integer}`
    = note: you can use `.chars().nth()` or `.bytes().nth()`
            for more information, see chapter 8 in The Book: <https://doc.rust-lang.org/book/ch08-02-strings.html#indexing-into-strings>
help: `usize` implements trait `SliceIndex<T>`
   --> <any>/library/core/src/slice/index.rs:179:1
    |
179 | const unsafe impl<T> SliceIndex<[T]> for usize {
    | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ `SliceIndex<[T]>`
    |
   ::: <any>/library/core/src/bstr/traits.rs:201:1
    |
201 | unsafe impl SliceIndex<ByteStr> for usize {
    | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ `SliceIndex<ByteStr>`
    = note: required for `String` to implement `Index<{integer}>`

For more information about this error, try `rustc --explain E0277`.
error: could not compile `errors` (bin "string_index") due to 1 previous error
```

(The `help` lines that point into the standard library source only appear when the `rust-src` component is installed; `<any>` hides the path to it.) Use `s.chars().next()`, `s.chars().nth(i)` (linear time), `s.as_bytes()[i]` (a byte) or a range slice `&s[i..j]` (byte offsets on char boundaries).

**Which type in a function signature?** Take `&str` when you only read the text. Take `String` when you will store it (a struct field, a collection) so the caller can move an existing `String` in without a copy. Return `String` when you create new text. For struct fields, use `String` until you have a reason (and the lifetime knowledge from [guide 02](02-traits-generics-lifetimes.md)) to store `&str`.

Strings in depth (formatting, Unicode, `char` methods, `Cow<str>`, `OsString`, `Path`, byte strings, building strings efficiently) are in [guide 03](03-std-collections-errors-io.md).

---

## 14. Ownership errors and how to fix them

Most borrow-checker fights follow a handful of patterns. Here they are in one place.

| Error | Meaning | Typical fixes |
|---|---|---|
| E0382 use of moved value | the value was moved earlier | borrow instead of moving (`&x`); clone if you need two owners; move later; use `Rc`/`Arc` for shared ownership ([guide 03](03-std-collections-errors-io.md)) |
| E0499 two `&mut` | two mutable borrows overlap | finish using the first before creating the second; split fields; `split_at_mut` |
| E0502 `&` and `&mut` overlap | reading while modifying | copy/clone the value you read; reorder; use indexes; collect changes and apply after the loop |
| E0505 move while borrowed | moving a value that a live reference points into | end the borrow first; clone; move later |
| E0506 assign while borrowed | changing a value that is being read | end the borrow first; compute the new value then assign |
| E0507 move out of borrow/index | taking ownership from something you don't own | `clone()`, `mem::take`, `mem::replace`, `Option::take`, `Vec::remove`, iterate with `into_iter()` |
| E0596 borrow immutable as mutable | the binding is not `mut` | `let mut`; take `&mut self` / `&mut T` |
| E0597 does not live long enough | reference outlives its value | declare the value in an outer scope; store owned data |
| E0716 temporary dropped while borrowed | reference into a temporary | bind the temporary to a variable |
| E0106 missing lifetime specifier | returning a reference without saying from where | return an owned value; or add a parameter it borrows from ([guide 02](02-traits-generics-lifetimes.md)) |

A worked example: modifying a collection while reading from it. The first version fails, the fixes show three common strategies.

```rust
// file: errors/src/bin/modify_while_iterating.rs
// ❌ does not compile
fn main() {
    let mut scores = vec![10, 20, 30];
    for s in &scores {
        if *s > 15 {
            scores.push(*s / 2);
        }
    }
    println!("{scores:?}");
}
```

```console
$ cd errors
$ cargo build -q --bin modify_while_iterating
error[E0502]: cannot borrow `scores` as mutable because it is also borrowed as immutable
 --> src/bin/modify_while_iterating.rs:7:13
  |
5 |       for s in &scores {
  |       -        -------
  |       |        |
  |       |        immutable borrow occurs here
  |  _____|        immutable borrow later used here
  | |
6 | |         if *s > 15 {
7 | |             scores.push(*s / 2);
  | |             ^^^^^^^^^^^^^^^^^^^ mutable borrow occurs here
8 | |         }
9 | |     }
  | |_____- this for loop borrows `scores` immutably, preventing mutation within its body
  |
  = help: consider using an index-based loop instead, or collecting modifications into a separate collection

For more information about this error, try `rustc --explain E0502`.
error: could not compile `errors` (bin "modify_while_iterating") due to 1 previous error
```

```rust
// file: basics/src/bin/modify_fixes.rs
fn main() {
    // Fix 1: collect what to add first, then add it (two phases).
    let mut scores = vec![10, 20, 30];
    let extra: Vec<i32> = scores.iter().filter(|&&s| s > 15).map(|&s| s / 2).collect();
    scores.extend(extra);
    println!("{scores:?}");

    // Fix 2: loop over indexes; each access is a short borrow.
    let mut scores = vec![10, 20, 30];
    let n = scores.len();
    for i in 0..n {
        if scores[i] > 15 {
            let half = scores[i] / 2;
            scores.push(half);
        }
    }
    println!("{scores:?}");

    // Fix 3: modify in place with iter_mut when you don't change the length.
    let mut scores = vec![10, 20, 30];
    for s in scores.iter_mut() {
        if *s > 15 {
            *s /= 2;
        }
    }
    // ... or remove with retain instead of removing while iterating
    scores.retain(|&s| s != 10);
    println!("{scores:?}");
}
```

```console
$ cd basics
$ cargo run -q --bin modify_fixes
[10, 20, 30, 10, 15]
[10, 20, 30, 10, 15]
[15]
```

General advice:

1. **Read the whole error message.** It names the three places involved: where the borrow starts, where the conflicting action is, where the borrow is used later.
2. **Shorten borrows.** Many errors disappear when you stop holding a reference across the conflicting operation: copy small values out, reorder statements, put a borrow in an inner block.
3. **Clone when it is cheap or rare.** Cloning a short string at startup is fine. Cloning in a hot loop is not. Start simple; optimize with measurements.
4. **Use indexes or IDs instead of long-lived references** in data structures (graphs, entity lists). Store `usize` keys, not `&T`.
5. **Change who owns what.** If two parts of the program both need to own a value, that is what `Rc<T>` (single thread) and `Arc<T>` (threads) are for; if you need to mutate through shared ownership, add `RefCell` or `Mutex` ([guide 03](03-std-collections-errors-io.md), [guide 05](05-concurrency-and-async.md)).
6. **Don't fight with lifetimes in struct fields early on.** Own the data (`String`, `Vec<T>`) in your structs; borrow in function parameters.

---

## 15. Structs

A **struct** groups named values into one type, like a C struct, a Java/C# class without inheritance, or a record. Rust has three kinds.

### Named-field, tuple and unit structs

```rust
// file: basics/src/bin/structs.rs
// 1. Named fields: the common kind.
#[derive(Debug, Clone, PartialEq)]
struct User {
    username: String,
    email: String,
    active: bool,
    sign_ins: u64,
}

// 2. Tuple struct: a named type whose fields have no names.
#[derive(Debug, Clone, Copy, PartialEq)]
struct Point(f64, f64);

// The "newtype" pattern: a one-field tuple struct gives a new, distinct type.
#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
struct Meters(f64);
#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
struct Feet(f64);

// 3. Unit struct: no fields at all. Used as markers and to implement traits.
#[derive(Debug, Clone, Copy, PartialEq)]
struct AlwaysEqual;

fn build_user(username: String, email: String) -> User {
    User {
        username, // field init shorthand: same as `username: username`
        email,
        active: true,
        sign_ins: 1,
    }
}

fn main() {
    let mut u1 = build_user("ferris".into(), "ferris@example.com".into());
    u1.sign_ins += 1; // the whole binding must be `mut`; fields can't be mut individually
    println!("{} <{}> active={} sign_ins={}", u1.username, u1.email, u1.active, u1.sign_ins);

    let p = Point(1.0, 2.0);
    let Point(x, y) = p; // destructure a tuple struct
    println!("{p:?} x={x} y={y} p.0={}", p.0);

    let height = Meters(1.8);
    let ceiling = Meters(2.5);
    println!("fits: {}", height < ceiling);
    // height < Feet(6.0) would not compile: different types, no accidental mixing.
    println!("{:?} in feet is {:?}", height, Feet(height.0 * 3.28084));

    let marker = AlwaysEqual;
    println!("{marker:?} {}", marker == AlwaysEqual);

    // Debug output, normal and pretty
    println!("{u1:?}");
    println!("{u1:#?}");
}
```

```console
$ cd basics
$ cargo run -q --bin structs
ferris <ferris@example.com> active=true sign_ins=2
Point(1.0, 2.0) x=1 y=2 p.0=1
fits: true
Meters(1.8) in feet is Feet(5.905512)
AlwaysEqual true
User { username: "ferris", email: "ferris@example.com", active: true, sign_ins: 2 }
User {
    username: "ferris",
    email: "ferris@example.com",
    active: true,
    sign_ins: 2,
}
```

Struct names are `UpperCamelCase`, fields `snake_case`. A struct owns its fields: when the struct is dropped, its fields are dropped. That is why fields are normally owned types (`String`, not `&str`); a struct that holds references needs lifetime parameters, which are covered in [guide 02](02-traits-generics-lifetimes.md).

### Struct update syntax, and the move it hides

`..other` fills the remaining fields from another value of the same type. It **moves** those fields, so if any of them is not `Copy`, the source is partially moved afterwards:

```rust
// file: basics/src/bin/struct_update.rs
#[derive(Debug, Clone, Default)]
struct Config {
    name: String,
    retries: u32,
    verbose: bool,
    tags: Vec<String>,
}

fn main() {
    let base = Config { name: "base".into(), retries: 3, verbose: false, tags: vec!["a".into()] };

    // Only Copy fields are taken from `base`: base stays fully usable.
    let c1 = Config { name: "c1".into(), tags: vec![], ..base };
    println!("{c1:?}");
    println!("base still usable: {base:?}");

    // `tags` (a Vec) is moved out of base here; base.tags is now unusable...
    let c2 = Config { name: "c2".into(), ..base };
    println!("{c2:?}");
    // ...but the fields that were not moved are still fine:
    println!("base.name = {}, base.retries = {}", base.name, base.retries);

    // Common idiom: start from Default and override a few fields.
    let c3 = Config { retries: 5, ..Default::default() };
    println!("{c3:?}");

    // Or clone explicitly when you need to keep the source intact.
    let c4 = Config { verbose: true, ..c3.clone() };
    println!("{c4:?} {}", c3.retries);
    println!("{} {:?}", c4.verbose, c2.tags);
}
```

```console
$ cd basics
$ cargo run -q --bin struct_update
Config { name: "c1", retries: 3, verbose: false, tags: [] }
base still usable: Config { name: "base", retries: 3, verbose: false, tags: ["a"] }
Config { name: "c2", retries: 3, verbose: false, tags: ["a"] }
base.name = base, base.retries = 3
Config { name: "", retries: 5, verbose: false, tags: [] }
Config { name: "", retries: 5, verbose: true, tags: [] } 5
true ["a"]
```

### Methods, associated functions and `impl` blocks

Functions that belong to a type go in an `impl` block. If their first parameter is `self` in some form, they are **methods** and are called with dot syntax; otherwise they are **associated functions** (like static methods in Java/C#), called with `Type::name()`. By convention, the constructor is an associated function called `new`; Rust has no special constructor syntax.

```rust
// file: basics/src/bin/methods.rs
#[derive(Debug, Clone, PartialEq)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    // Associated constant
    const UNIT: Rectangle = Rectangle { width: 1, height: 1 };

    // Associated functions (no self). `Self` is an alias for the type.
    fn new(width: u32, height: u32) -> Self {
        Self { width, height }
    }

    fn square(side: u32) -> Self {
        Self::new(side, side)
    }

    // &self: borrows the value immutably (short for `self: &Self`)
    fn area(&self) -> u32 {
        self.width * self.height
    }

    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }

    // &mut self: borrows mutably
    fn scale(&mut self, factor: u32) {
        self.width *= factor;
        self.height *= factor;
    }

    // Returning &mut Self enables chaining
    fn grow(&mut self, by: u32) -> &mut Self {
        self.width += by;
        self.height += by;
        self
    }

    // self: takes ownership; the caller cannot use the value afterwards
    fn into_tuple(self) -> (u32, u32) {
        (self.width, self.height)
    }

    // A method can have the same name as a field (a "getter").
    fn width(&self) -> u32 {
        self.width
    }
}

// A type can have several impl blocks.
impl Rectangle {
    fn is_square(&self) -> bool {
        self.width == self.height
    }
}

fn main() {
    let mut r = Rectangle::new(3, 4);
    let sq = Rectangle::square(2);
    println!("area {} square? {} holds sq? {}", r.area(), r.is_square(), r.can_hold(&sq));

    r.scale(2); // auto-ref: the compiler writes (&mut r).scale(2)
    r.grow(1).grow(1);
    println!("{r:?} width() = {} unit area = {}", r.width(), Rectangle::UNIT.area());

    // Method call syntax is sugar for a path call:
    println!("{}", Rectangle::area(&r));

    let (w, h) = r.into_tuple(); // r is moved here
    println!("{w}x{h}");
}
```

```console
$ cd basics
$ cargo run -q --bin methods
area 12 square? false holds sq? true
Rectangle { width: 8, height: 10 } width() = 8 unit area = 1
80
8x10
```

| Receiver | Meaning | Caller keeps the value? | Call on |
|---|---|---|---|
| `&self` | shared borrow | yes | any binding |
| `&mut self` | exclusive borrow | yes | a `mut` binding or a `&mut` |
| `self` | takes ownership (or copies, if `Copy`) | no | an owned value |
| `mut self` | takes ownership, mutable inside | no | an owned value |
| *(none)* | associated function | — | `Type::f()` |

**Automatic referencing**: when you call `r.area()`, Rust adds `&`, `&mut` or `*` as needed to match the method's receiver. That is why there is no `->` operator as in C++: `ptr.method()` works whether `ptr` is a value, a reference or a smart pointer.

Rust has no inheritance. Shared behavior comes from **traits** (interfaces with superpowers) and code reuse from composition and generics; both are in [guide 02](02-traits-generics-lifetimes.md). Rust also has no `null` object and no default constructor; `Default` (below) is the closest thing.

### Deriving common traits

`#[derive(...)]` asks the compiler to generate standard trait implementations from the fields:

| Derive | Gives you | Requirement |
|---|---|---|
| `Debug` | `{:?}` and `{:#?}` formatting | all fields `Debug` |
| `Clone` | `.clone()` (field by field) | all fields `Clone` |
| `Copy` | implicit copies instead of moves | `Clone`, all fields `Copy`, no `Drop` |
| `PartialEq`, `Eq` | `==` and `!=` (field by field) | fields `PartialEq` / `Eq`; `Eq` says equality is reflexive (not for floats) |
| `PartialOrd`, `Ord` | `<`, `>`, `sort()`, `max()` — lexicographic, in field declaration order | fields `PartialOrd` / `Ord`; `Ord` needs `Eq` |
| `Hash` | usable as a `HashMap` key or in a `HashSet` | fields `Hash`; keep consistent with `Eq` |
| `Default` | `Type::default()` (each field's default: 0, `false`, empty) | fields `Default`; on enums, mark one unit variant `#[default]` |

```rust
// file: basics/src/bin/derives.rs
use std::collections::HashSet;

#[derive(Debug, Clone, PartialEq, Eq, Hash, PartialOrd, Ord, Default)]
struct Version {
    major: u32, // compared first
    minor: u32, // then this
    patch: u32, // then this
}

fn main() {
    let a = Version { major: 1, minor: 2, patch: 3 };
    let b = Version { major: 1, minor: 10, patch: 0 };
    println!("{a:?} < {b:?}? {}", a < b);
    println!("max = {:?}", a.clone().max(b.clone()));

    let mut list = vec![b.clone(), Version::default(), a.clone()];
    list.sort();
    println!("{list:?}");

    let set: HashSet<Version> = [a.clone(), a.clone(), b].into_iter().collect();
    println!("distinct versions: {}", set.len());
    println!("{}", a == Version { major: 1, minor: 2, patch: 3 });
}
```

```console
$ cd basics
$ cargo run -q --bin derives
Version { major: 1, minor: 2, patch: 3 } < Version { major: 1, minor: 10, patch: 0 }? true
max = Version { major: 1, minor: 10, patch: 0 }
[Version { major: 0, minor: 0, patch: 0 }, Version { major: 1, minor: 2, patch: 3 }, Version { major: 1, minor: 10, patch: 0 }]
distinct versions: 2
true
```

Derived ordering compares fields in declaration order, so field order is part of the meaning. Write `PartialOrd`/`Ord` by hand when you want a different order; implementing traits by hand, including `Display`, is covered in [guide 02](02-traits-generics-lifetimes.md).

---

## 16. Enums and `Option`

### Enums carry data

A Rust **enum** is a type whose value is exactly one of several **variants**, and each variant can carry its own data. Other names for this are *sum type*, *tagged union* or *algebraic data type*. Java and C# enums are only named constants (Java enums can hold the same fields for every constant; C# has no data per value at all); the closest relatives are sealed interfaces with records (Java 17+) or C++'s `std::variant`.

```rust
// file: basics/src/bin/enums.rs
#[derive(Debug, Clone, PartialEq)]
enum Message {
    Quit,                       // no data (unit variant)
    Move { x: i32, y: i32 },    // named fields (struct variant)
    Write(String),              // one value (tuple variant)
    ChangeColor(u8, u8, u8),    // several values
}

impl Message {
    fn describe(&self) -> String {
        match self {
            Message::Quit => "quit".to_string(),
            Message::Move { x, y } => format!("move to ({x}, {y})"),
            Message::Write(text) => format!("write {text:?}"),
            Message::ChangeColor(r, g, b) => format!("color #{r:02x}{g:02x}{b:02x}"),
        }
    }

    fn is_quit(&self) -> bool {
        matches!(self, Message::Quit)
    }
}

fn main() {
    let msgs = [
        Message::Move { x: 3, y: -1 },
        Message::Write("hi".into()),
        Message::ChangeColor(255, 128, 0),
        Message::Quit,
    ];
    for m in &msgs {
        println!("{:<24} quit? {}", m.describe(), m.is_quit());
    }

    // Variants can be imported to shorten the names
    use Message::{Quit, Write};
    let m = Write("x".into());
    println!("{}", m != Quit);
}
```

```console
$ cd basics
$ cargo run -q --bin enums
move to (3, -1)          quit? false
write "hi"               quit? false
color #ff8000            quit? false
quit                     quit? true
true
```

An enum value is as big as its largest variant plus a **tag** (the discriminant) that records which variant it is, rounded up for alignment. The compiler often hides the tag in unused bit patterns (a **niche**), which is why `Option<&T>` and `Option<Box<T>>` are the same size as a pointer:

```rust
// file: basics/src/bin/enum_sizes.rs
use std::mem::size_of;
use std::num::NonZeroU32;

#[allow(dead_code)]
enum Shape {
    Circle(f64),
    Rect(f64, f64),
}

fn main() {
    println!("Shape: {}", size_of::<Shape>()); // 16 bytes of data + tag, aligned
    println!("&u8: {}, Option<&u8>: {}", size_of::<&u8>(), size_of::<Option<&u8>>());
    println!("Box<u8>: {}, Option<Box<u8>>: {}", size_of::<Box<u8>>(), size_of::<Option<Box<u8>>>());
    println!("u32: {}, Option<u32>: {}", size_of::<u32>(), size_of::<Option<u32>>());
    println!("NonZeroU32: {}, Option<NonZeroU32>: {}", size_of::<NonZeroU32>(), size_of::<Option<NonZeroU32>>());
    println!("bool: {}, Option<bool>: {}, Option<Option<bool>>: {}",
        size_of::<bool>(), size_of::<Option<bool>>(), size_of::<Option<Option<bool>>>());
}
```

```console
$ cd basics
$ cargo run -q --bin enum_sizes
Shape: 24
&u8: 8, Option<&u8>: 8
Box<u8>: 8, Option<Box<u8>>: 8
u32: 4, Option<u32>: 8
NonZeroU32: 4, Option<NonZeroU32>: 4
bool: 1, Option<bool>: 1, Option<Option<bool>>: 1
```

### C-like enums and discriminants

Enums with only unit variants are like C enums. You can give them explicit integer values and a fixed representation, and cast them to integers with `as` (the other direction needs a `match` or `TryFrom`, because not every integer is a valid variant):

```rust
// file: basics/src/bin/c_like_enum.rs
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
#[repr(u8)] // stored as one byte, with these exact values
enum Level {
    Low = 1,
    Mid = 5,
    High = 10,
}

impl Level {
    fn from_u8(n: u8) -> Option<Level> {
        match n {
            1 => Some(Level::Low),
            5 => Some(Level::Mid),
            10 => Some(Level::High),
            _ => None,
        }
    }
}

#[derive(Debug, Default, Clone, Copy)]
enum Mode {
    #[default] // the variant Default::default() returns
    Normal,
    Fast,
}

fn main() {
    let l = Level::Mid;
    println!("{:?} = {}, High > Low: {}", l, l as u8, Level::High > Level::Low);
    println!("{:?} {:?}", Level::from_u8(10), Level::from_u8(3));
    println!("{:?} {:?}", Mode::default(), Mode::Fast);
}
```

```console
$ cd basics
$ cargo run -q --bin c_like_enum
Mid = 5, High > Low: true
Some(High) None
Normal Fast
```

### `Option<T>`: Rust has no null

Tony Hoare called the null reference his "billion-dollar mistake". Rust has no null. A value that may be absent has type `Option<T>`, an ordinary enum from the standard library:

```rust
enum Option<T> {
    None,
    Some(T),
}
```

Because `Option<T>` and `T` are different types, you cannot use a maybe-missing value as if it were there: the compiler forces you to handle `None`. (`Option`, `Some` and `None` are in the prelude, so you use them without `use` or a prefix.)

```rust
// file: basics/src/bin/option.rs
fn divide(a: f64, b: f64) -> Option<f64> {
    if b == 0.0 { None } else { Some(a / b) }
}

fn find_user(id: u32) -> Option<String> {
    match id {
        1 => Some("ann".to_string()),
        2 => Some("bob".to_string()),
        _ => None,
    }
}

// `?` on an Option returns None from the function early.
fn initial_of_user(id: u32) -> Option<char> {
    let name = find_user(id)?;
    name.chars().next()
}

fn main() {
    let x = divide(10.0, 4.0);

    // 1. match
    match x {
        Some(v) => println!("got {v}"),
        None => println!("nothing"),
    }

    // 2. if let / let else (section 17)
    if let Some(v) = divide(1.0, 0.0) {
        println!("unexpected {v}");
    } else {
        println!("division by zero");
    }

    // 3. combinators: transform without unpacking
    println!("{:?}", x.map(|v| v * 2.0)); // Some(5.0)
    println!("{:?}", x.and_then(|v| divide(v, 0.0))); // None
    println!("{:?}", x.filter(|v| *v > 100.0)); // None
    println!("{}", divide(1.0, 0.0).unwrap_or(0.0)); // 0
    println!("{}", find_user(9).unwrap_or_default()); // "" (String's default)
    println!("{:?}", find_user(1).ok_or("no such user")); // Ok("ann")
    println!("{}", x.is_some_and(|v| v > 2.0)); // true
    println!("{:?} {:?}", initial_of_user(2), initial_of_user(7));

    // Borrowing the content instead of moving it out
    let name: Option<String> = find_user(1);
    let len = name.as_ref().map(|s| s.len()); // Option<&String> -> Option<usize>
    let as_str: Option<&str> = name.as_deref(); // Option<String> -> Option<&str>
    println!("{len:?} {as_str:?} {name:?}");

    // take() moves the value out and leaves None
    let mut slot = Some(3);
    let taken = slot.take();
    println!("{taken:?} {slot:?}");

    // unwrap/expect: the value, or a panic. Use only when None is a bug.
    let v = divide(9.0, 3.0).expect("divisor is not zero");
    println!("{v}");
}
```

```console
$ cd basics
$ cargo run -q --bin option
got 2.5
division by zero
Some(5.0)
None
None
0

Ok("ann")
true
Some('b') None
Some(3) Some("ann") Some("ann")
Some(3) None
3
```

| Method | Result |
|---|---|
| `unwrap()` / `expect("why")` | the value, or **panic** on `None` (prefer `expect` with a reason) |
| `unwrap_or(d)` / `unwrap_or_else(f)` / `unwrap_or_default()` | the value or a fallback (`unwrap_or_else` computes it lazily) |
| `map(f)` / `map_or(d, f)` / `map_or_default(f)` | transform the value if present |
| `and_then(f)` | chain another `Option`-returning step |
| `filter(pred)` | keep the value only if the predicate holds |
| `or(o)` / `or_else(f)` / `xor(o)` | fallback `Option` |
| `ok_or(e)` / `ok_or_else(f)` | convert to `Result` ([guide 03](03-std-collections-errors-io.md)) |
| `is_some()` / `is_none()` / `is_some_and(f)` / `is_none_or(f)` | tests |
| `take()` / `replace(v)` / `insert(v)` / `get_or_insert_with(f)` | change an `Option` in place |
| `as_ref()` / `as_mut()` / `as_deref()` | borrow the contents (`Option<&T>`, `Option<&mut T>`, `Option<&str>`) |
| `copied()` / `cloned()` | `Option<&T>` → `Option<T>` |
| `zip(o)` / `unzip()` / `flatten()` | combine options |
| `?` | return `None` early from a function that returns `Option` |

`Result<T, E>` is the same idea for operations that can fail with an error value (`Ok(T)` or `Err(E)`). Error handling, `?` with `Result`, and custom error types are the subject of [guide 03](03-std-collections-errors-io.md).

---

## 17. Pattern matching

A **pattern** describes the shape of a value and names its parts. Patterns appear in `match` arms, `if let`, `while let`, `let`, `let else`, function parameters and `for` loops.

### `match` must be exhaustive

`match` checks the arms in order and runs the first one whose pattern matches. The compiler insists that every possible value is covered:

```rust
// file: errors/src/bin/e0004.rs
// ❌ does not compile
enum Direction {
    North,
    East,
    South,
    West,
}

fn turn(d: Direction) -> &'static str {
    match d {
        Direction::North => "up",
        Direction::South => "down",
        Direction::East => "right",
    }
}

fn main() {
    println!("{}", turn(Direction::West));
}
```

```console
$ cd errors
$ cargo build -q --bin e0004
error[E0004]: non-exhaustive patterns: `Direction::West` not covered
  --> src/bin/e0004.rs:11:11
   |
11 |     match d {
   |           ^ pattern `Direction::West` not covered
   |
note: `Direction` defined here
  --> src/bin/e0004.rs:3:6
   |
 3 | enum Direction {
   |      ^^^^^^^^^
...
 7 |     West,
   |     ---- not covered
   = note: the matched value is of type `Direction`
help: ensure that all possible cases are being handled by adding a match arm with a wildcard pattern or an explicit pattern as shown
   |
14 ~         Direction::East => "right",
15 ~         Direction::West => todo!(),
   |

For more information about this error, try `rustc --explain E0004`.
error: could not compile `errors` (bin "e0004") due to 1 previous error
```

This is one of Rust's best features in practice: add a variant to an enum, and the compiler lists every `match` you need to update. A catch-all `_` arm turns that help off, so prefer listing variants in code that should react to new ones.

### The pattern toolbox

```rust
// file: basics/src/bin/patterns.rs
#[derive(Debug)]
enum Shape {
    Circle { radius: f64 },
    Rect { w: f64, h: f64 },
    Triangle(f64, f64, f64),
}

struct Point3 {
    x: i32,
    y: i32,
    z: i32,
}

fn classify(n: i32) -> &'static str {
    match n {
        i32::MIN..0 => "negative", // exclusive range pattern
        0 => "zero",               // literal
        1 | 2 | 3 => "tiny",       // alternatives with |
        4..=99 => "medium",        // inclusive range
        _ => "large",              // wildcard: matches anything, binds nothing
    }
}

fn area(s: &Shape) -> f64 {
    match s {
        Shape::Circle { radius } => std::f64::consts::PI * radius * radius,
        Shape::Rect { w, h } if w == h => w * w, // match guard: an extra condition
        Shape::Rect { w, h } => w * h,
        Shape::Triangle(a, b, c) => {
            let p = (a + b + c) / 2.0; // Heron's formula
            (p * (p - a) * (p - b) * (p - c)).sqrt()
        }
    }
}

fn main() {
    println!("{} {} {} {}", classify(-5), classify(0), classify(2), classify(500));
    for s in [Shape::Circle { radius: 1.0 }, Shape::Rect { w: 2.0, h: 3.0 }, Shape::Triangle(3.0, 4.0, 5.0)] {
        println!("{s:?}: {:.2}", area(&s));
    }

    // Tuples, with a binding that appears in several alternatives
    for pair in [(0, 0), (3, 0), (0, -2), (4, -4), (1, 2)] {
        let text = match pair {
            (0, 0) => "origin".to_string(),
            (x, 0) | (0, x) => format!("on an axis at {x}"),
            (x, y) if x + y == 0 => "opposites".to_string(),
            (x, _) => format!("x = {x}, y ignored"),
        };
        println!("{pair:?}: {text}");
    }

    // Struct patterns: rename fields, ignore the rest with `..`
    let p = Point3 { x: 1, y: 2, z: 3 };
    let Point3 { x: px, .. } = p;
    match p {
        Point3 { x: 0, .. } => println!("on the yz plane"),
        Point3 { z, y: 2, .. } => println!("y is 2, z = {z}, px = {px}"),
        Point3 { .. } => println!("somewhere"),
    }

    // Nested patterns
    let nested: Option<Result<i32, String>> = Some(Ok(7));
    match nested {
        Some(Ok(n)) if n > 5 => println!("big ok {n}"),
        Some(Ok(n)) => println!("ok {n}"),
        Some(Err(e)) => println!("error {e}"),
        None => println!("nothing"),
    }

    // char ranges
    for c in ['a', 'Q', '7', '?'] {
        let kind = match c {
            'a'..='z' => "lower",
            'A'..='Z' => "upper",
            '0'..='9' => "digit",
            _ => "other",
        };
        print!("{c}:{kind} ");
    }
    println!();
}
```

```console
$ cd basics
$ cargo run -q --bin patterns
negative zero tiny large
Circle { radius: 1.0 }: 3.14
Rect { w: 2.0, h: 3.0 }: 6.00
Triangle(3.0, 4.0, 5.0): 6.00
(0, 0): origin
(3, 0): on an axis at 3
(0, -2): on an axis at -2
(4, -4): opposites
(1, 2): x = 1, y ignored
y is 2, z = 3, px = 1
big ok 7
a:lower Q:upper 7:digit ?:other
```

### `@` bindings, slices and constants

```rust
// file: basics/src/bin/patterns_more.rs
const ANSWER: i32 = 42;

fn describe(v: &[i32]) -> String {
    match v {
        [] => "empty".to_string(),
        [one] => format!("one element: {one}"),
        [first, second] => format!("two: {first} and {second}"),
        [first, .., last] => format!("{} elements, {first}..{last}", v.len()),
    }
}

fn main() {
    // `name @ pattern` binds the value while testing it against a pattern
    for age in [5, 15, 40] {
        let s = match age {
            n @ 0..=12 => format!("child ({n})"),
            n @ 13..=19 => format!("teen ({n})"),
            n => format!("adult ({n})"),
        };
        println!("{s}");
    }

    // @ with alternatives and with a sub-slice
    let msg_code = 404;
    if let code @ (400 | 404 | 410) = msg_code {
        println!("client error {code}");
    }

    for v in [&[][..], &[1], &[1, 2], &[1, 2, 3, 4]] {
        println!("{}", describe(v));
    }
    let arr = [1, 2, 3, 4, 5];
    let [head, middle @ .., tail] = arr; // fixed-size arrays: irrefutable
    println!("{head} {middle:?} {tail}");
    if let [a, b, rest @ ..] = &arr[..] {
        println!("{a} {b} and {} more", rest.len());
    }

    // Constants can be used as patterns
    for n in [42, 7] {
        match n {
            ANSWER => println!("{n} is the answer"),
            other => println!("{other} is not"),
        }
    }
}
```

```console
$ cd basics
$ cargo run -q --bin patterns_more
child (5)
teen (15)
adult (40)
client error 404
empty
one element: 1
two: 1 and 2
4 elements, 1..4
1 [2, 3, 4] 5
1 2 and 3 more
42 is the answer
7 is not
```

A pitfall: in a pattern, a lowercase name always **binds** a new variable. If you intended to compare against an existing variable `expected`, `match x { expected => ... }` matches everything and shadows `expected`; the compiler warns that the later arms are unreachable. Compare with a guard instead: `v if v == expected =>`. Only constants (uppercase `const` items) and literals are compared.

### Binding modes and match ergonomics

When a pattern binds a part of a value, it can do so **by value** (moving or copying it) or **by reference**. That choice is the *binding mode*.

When you match a **reference** with a non-reference pattern (for example `match &opt { Some(s) => ... }`), Rust automatically dereferences and switches the default binding mode to "by reference", so `s` becomes a `&String` instead of trying to move the `String` out. This feature is called **match ergonomics** (or default binding modes). It is why the `Message::describe(&self)` method above could match `self` (a `&Message`) with plain variant patterns.

```rust
// file: basics/src/bin/binding_modes.rs
fn main() {
    let opt = Some(String::from("hi"));

    // Matching on a reference: `s` binds as &String; opt is not moved.
    match &opt {
        Some(s) => println!("borrowed {s} ({} bytes)", s.len()),
        None => {}
    }

    // Matching on &mut: `s` binds as &mut String, so we can modify in place.
    let mut opt2 = Some(String::from("hello"));
    if let Some(s) = &mut opt2 {
        s.push_str(" world");
    }
    println!("{opt2:?}");

    // The explicit, older way: `ref` and `ref mut` in the pattern.
    match opt {
        Some(ref s) => println!("ref binding: {s}"),
        None => {}
    }
    println!("opt still usable: {opt:?}");

    // Matching by value MOVES the non-Copy parts out:
    match opt {
        Some(s) => println!("moved out: {s}"),
        None => {}
    }
    // println!("{opt:?}"); // error[E0382]: borrow of partially moved value

    // With iterators over references, a `&` pattern copies Copy values out:
    let nums = vec![1, 2, 3];
    let mut total = 0;
    for &n in &nums {
        total += n; // n: i32
    }
    for n in &nums {
        total += *n; // n: &i32, deref explicitly (or rely on Add for &i32)
    }
    println!("{total}");

    // Tuples of references are destructured the same way
    let pairs = vec![(1, String::from("one")), (2, String::from("two"))];
    for (num, name) in &pairs {
        // num: &i32, name: &String
        println!("{num} -> {name}");
    }
}
```

```console
$ cd basics
$ cargo run -q --bin binding_modes
borrowed hi (2 bytes)
Some("hello world")
ref binding: hi
opt still usable: Some("hi")
moved out: hi
12
1 -> one
2 -> two
```

**Edition 2024 tightened these rules.** Inside a pattern that is already binding by reference (because it matched through a reference), you may no longer write `mut`, `ref` or `ref mut` on a binding, or a `&` pattern, because their meaning there was confusing. For example `mut x` used to silently reset the binding mode to "by value". Now the compiler rejects it and shows how to make the pattern explicit:

```rust
// file: errors/src/bin/binding_mode_2024.rs
// ❌ does not compile (edition 2024)
fn main() {
    let pair = (1, 2);
    let r = &pair;
    let (mut a, b) = r;
    a += 10;
    println!("{a} {b}");
}
```

```console
$ cd errors
$ cargo build -q --bin binding_mode_2024
error: cannot mutably bind by value within an implicitly-borrowing pattern
 --> src/bin/binding_mode_2024.rs:6:10
  |
6 |     let (mut a, b) = r;
  |          ^^^ `mut` binding modifier not allowed when implicitly borrowing
  |
  = note: for more information, see <https://doc.rust-lang.org/reference/patterns.html#binding-modes>
note: matching on a reference type with a non-reference pattern implicitly borrows the contents
 --> src/bin/binding_mode_2024.rs:6:9
  |
6 |     let (mut a, b) = r;
  |         ^^^^^^^^^^ this non-reference pattern matches on a reference type `&_`
help: match on the reference with a reference pattern and borrow explicitly using a variable binding mode
  |
6 |     let &(mut a, ref b) = r;
  |         +        +++

error: could not compile `errors` (bin "binding_mode_2024") due to 1 previous error
```

The fix makes the reference explicit. The compiler's suggestion, `let &(mut a, ref b) = r;`, copies `a` out as a mutable `i32` and keeps `b` as a reference, exactly what the old code meant. For `Copy` values the simpler `let &(mut a, b) = r;` copies both out. `cargo fix --edition` performs this rewrite automatically when migrating older code.

### `if let`, `let else`, `while let`

When only one pattern matters, `match` is verbose. These forms test one pattern:

```rust
// file: basics/src/bin/if_let.rs
fn parse_port(s: &str) -> Option<u16> {
    // let-else: bind, or run the else block, which must diverge
    // (return, break, continue, panic...)
    let Some((_host, port)) = s.split_once(':') else {
        return None;
    };
    let Ok(port) = port.parse::<u16>() else {
        return None;
    };
    Some(port)
}

fn main() {
    let config: Option<&str> = Some("localhost:8080");

    // if let ... else
    if let Some(c) = config {
        println!("config: {c}");
    } else {
        println!("no config");
    }

    println!("{:?} {:?} {:?}", parse_port("a:80"), parse_port("a"), parse_port("a:http"));

    // while let: loop as long as the pattern matches
    let mut stack = vec![1, 2, 3];
    while let Some(top) = stack.pop() {
        print!("{top} ");
    }
    println!();

    // matches!: a pattern test as a bool expression (guards allowed)
    let c = 'x';
    println!("{} {}", matches!(c, 'a'..='z' | 'A'..='Z'), matches!(Some(5), Some(n) if n > 10));
}
```

```console
$ cd basics
$ cargo run -q --bin if_let
config: localhost:8080
Some(80) None None
3 2 1
true false
```

`let else` (stable since 1.65) is the idiomatic way to write "get this value or bail out" without nesting: the happy path stays at the left margin, and the bound names are usable for the rest of the function.

### Let chains (edition 2024) and `if let` guards (Rust 1.95)

Since Rust 1.88, in **edition 2024**, `if` and `while` conditions can chain several `let` patterns and boolean expressions with `&&`. Each binding is usable in the conditions after it and in the body. Since Rust 1.95, a `match` arm guard can also be an `if let` (and chain like an `if`).

```rust
// file: basics/src/bin/let_chains.rs
#[derive(Debug)]
struct Request {
    path: String,
    user: Option<String>,
}

fn port_of(s: &str) -> Option<u16> {
    s.split_once(':')?.1.parse().ok()
}

fn main() {
    let config: Option<&str> = Some("localhost:8080");

    // Before: nested if lets. Now: one flat condition.
    if let Some(c) = config
        && let Some(port) = port_of(c)
        && port > 1024
    {
        println!("unprivileged port {port} in {c}");
    }

    let reqs = [
        Request { path: "/admin".into(), user: Some("root".into()) },
        Request { path: "/admin".into(), user: None },
        Request { path: "/home".into(), user: Some("ann".into()) },
    ];
    for r in &reqs {
        if r.path.starts_with("/admin") && let Some(u) = &r.user && u == "root" {
            println!("{} allowed for {u}", r.path);
        } else {
            println!("{} denied ({:?})", r.path, r.user);
        }
    }

    // while with a let chain
    let mut tokens = vec!["3", "x", "2", "1"];
    while let Some(t) = tokens.pop() && let Ok(n) = t.parse::<i32>() {
        println!("number {n}");
    }
    println!("stopped; left: {tokens:?}");

    // if-let guards in match arms (Rust 1.95+)
    for input in ["42", "-7", "abc"] {
        match input {
            s if let Ok(n) = s.parse::<i32>() && n >= 0 => println!("{s}: non-negative {n}"),
            s if let Ok(n) = s.parse::<i32>() => println!("{s}: negative {n}"),
            s => println!("{s}: not a number"),
        }
    }
}
```

```console
$ cd basics
$ cargo run -q --bin let_chains
unprivileged port 8080 in localhost:8080
/admin allowed for root
/admin denied (None)
/home denied (Some("ann"))
number 1
number 2
stopped; left: ["3"]
42: non-negative 42
-7: negative -7
abc: not a number
```

Let chains require edition 2024 (older editions reject them because of a change in when temporaries in the condition are dropped). `||` cannot be mixed into a let chain.

### Refutable and irrefutable patterns

- **Irrefutable** patterns match every possible value: `x`, `(a, b)`, `Point { x, y }`, `[first, .., last]` on an array. They are required in `let`, function parameters and `for` loops.
- **Refutable** patterns can fail: `Some(x)`, `Ok(v)`, `1..=5`, `[a, b]` on a slice. They need `match`, `if let`, `while let` or `let else`.

```rust
// file: errors/src/bin/e0005.rs
// ❌ does not compile
fn main() {
    let opt: Option<i32> = Some(3);
    let Some(x) = opt;
    println!("{x}");
}
```

```console
$ cd errors
$ cargo build -q --bin e0005
error[E0005]: refutable pattern in local binding
 --> src/bin/e0005.rs:5:9
  |
5 |     let Some(x) = opt;
  |         ^^^^^^^ pattern `None` not covered
  |
  = note: `let` bindings require an "irrefutable pattern", like a `struct` or an `enum` with only one variant
  = note: for more information, visit https://doc.rust-lang.org/book/ch19-02-refutability.html
  = note: the matched value is of type `Option<i32>`
help: you might want to use `let...else` to handle the variant that isn't matched
  |
5 |     let Some(x) = opt else { todo!() };
  |                       ++++++++++++++++

For more information about this error, try `rustc --explain E0005`.
error: could not compile `errors` (bin "e0005") due to 1 previous error
```

A pattern on a type with no values left over is irrefutable too. With the never type stable (Rust 1.100), `let Ok(v) = result;` compiles when the error type is `!` (or `std::convert::Infallible`, now an alias for it), because the `Err` case cannot exist:

```rust
// file: basics/src/bin/irrefutable_never.rs
fn always_works(s: &str) -> Result<usize, !> {
    Ok(s.len())
}

fn main() {
    let Ok(n) = always_works("four"); // no Err case to handle
    println!("{n}");
}
```

```console
$ cd basics
$ cargo run -q --bin irrefutable_never
4
```

---

## 18. Modules and visibility

As a program grows you split it into **modules**: named namespaces that group items (functions, types, constants, other modules) and control what is visible from outside. Modules are about code organization *inside* one crate; crates and packages are about compilation units and dependencies ([guide 04](04-cargo-tooling-testing.md)).

### Modules in one file, and privacy

Everything is **private by default**: visible in the module where it is defined and in that module's children. `pub` makes an item visible to the parent (and further, if the parent re-exports it).

```rust
// file: modules_demo/src/main.rs
mod geometry {
    // pub: usable from outside `geometry`
    pub fn area(w: f64, h: f64) -> f64 {
        check(w);
        check(h);
        w * h
    }

    // private: only usable inside `geometry` (and its child modules)
    fn check(x: f64) {
        assert!(x >= 0.0, "negative length");
    }

    pub mod shapes {
        // A pub struct with a private field: outsiders can't build it with
        // literal syntax or read the field, so they must use `new`.
        #[derive(Debug)]
        pub struct Square {
            pub side: f64,
            id: u32,
        }

        impl Square {
            pub fn new(side: f64) -> Self {
                Square { side, id: next_id() }
            }

            pub fn id(&self) -> u32 {
                self.id
            }

            pub fn area(&self) -> f64 {
                // `super` is the parent module, like `..` in a path
                super::area(self.side, self.side)
            }
        }

        fn next_id() -> u32 {
            7
        }

        // For enums, making the enum pub makes all its variants pub.
        #[derive(Debug)]
        pub enum Kind {
            Small,
            Large,
        }

        pub fn kind(s: &Square) -> Kind {
            if s.side < 10.0 { Kind::Small } else { Kind::Large }
        }
    }

    // Visible in the whole crate, but not to other crates
    pub(crate) const UNIT: f64 = 1.0;
}

// `use` brings names into scope
use geometry::shapes::{self, Square};

fn main() {
    println!("{}", geometry::area(2.0, 3.0)); // full path
    let sq = Square::new(4.0);
    println!("{sq:?} id={} area={}", sq.id(), sq.area());
    println!("{:?} {}", shapes::kind(&sq), geometry::UNIT);
    println!("side is public: {}", sq.side);
}
```

```toml
# file: modules_demo/Cargo.toml
[package]
name = "modules_demo"
version = "0.1.0"
edition = "2024"

[dependencies]
```

```console
$ cd modules_demo
$ cargo run -q
6
Square { side: 4.0, id: 7 } id=7 area=16
Small 1
side is public: 4
```

Accessing a private item is a compile error. These two lines, added to `main`, would fail with **E0603** (private function) and **E0616** (private field):

```rust
// file: errors/src/bin/privacy.rs
// ❌ does not compile
mod bank {
    pub struct Account {
        pub owner: String,
        balance: i64,
    }

    impl Account {
        pub fn open(owner: &str) -> Account {
            Account { owner: owner.to_string(), balance: 0 }
        }
    }

    fn audit() {}
}

fn main() {
    let acc = bank::Account::open("ann");
    println!("{} {}", acc.owner, acc.balance);
    bank::audit();
}
```

```console
$ cd errors
$ cargo build -q --bin privacy
error[E0603]: function `audit` is private
  --> src/bin/privacy.rs:21:11
   |
21 |     bank::audit();
   |           ^^^^^ private function
   |
note: the function `audit` is defined here
  --> src/bin/privacy.rs:15:5
   |
15 |     fn audit() {}
   |     ^^^^^^^^^^

error[E0616]: field `balance` of struct `Account` is private
  --> src/bin/privacy.rs:20:38
   |
20 |     println!("{} {}", acc.owner, acc.balance);
   |                                      ^^^^^^^ private field

Some errors have detailed explanations: E0603, E0616.
For more information about an error, try `rustc --explain E0603`.
error: could not compile `errors` (bin "privacy") due to 2 previous errors
```

Privacy is how Rust enforces **invariants**: if `balance` can only be changed through methods that check the rules, no code outside the module can break them. It is module-level, not type-level: code anywhere in module `bank` can touch `balance`, unlike `private` in Java and C#, which is per class.

| Visibility | Visible to |
|---|---|
| *(nothing)* | the current module and its descendants |
| `pub(self)` | same as nothing |
| `pub(super)` | the parent module (and its descendants) |
| `pub(in crate::a::b)` | the named ancestor module |
| `pub(crate)` | the whole current crate |
| `pub` | everyone who can reach the item through public paths, including other crates |

### Modules in files

`mod name;` (with a semicolon) tells the compiler to load the module's body from a file:

```text
modules_files/
├── Cargo.toml
└── src/
    ├── main.rs          // mod config; mod net;
    ├── config.rs        // the `config` module
    ├── net.rs           // the `net` module: mod http;
    └── net/
        └── http.rs      // the `net::http` module
```

The older layout `net/mod.rs` instead of `net.rs` still works; the newer one (since 2018) avoids having many files called `mod.rs` open in your editor. Do not mix both for the same module.

```rust
// file: modules_files/src/main.rs
mod config; // loads src/config.rs
mod net; // loads src/net.rs

use crate::config::Config; // `crate::` is the root of this crate
use net::http::{self, Method}; // `self` imports the module itself too

fn main() {
    let cfg = Config::from_args(&["--port", "8080"]);
    println!("{cfg:?} (port {})", cfg.port);
    println!("{}", http::request(Method::Get, "/health"));
    println!("{}", http::request(Method::Post, "/orders"));
    println!("{}", net::describe());
}
```

```rust
// file: modules_files/src/config.rs
#[derive(Debug)]
pub struct Config {
    pub port: u16,
}

impl Config {
    pub fn from_args(args: &[&str]) -> Config {
        let mut port = 80;
        if let [flag, value] = args
            && *flag == "--port"
        {
            port = value.parse().unwrap_or(80);
        }
        Config { port }
    }
}
```

```rust
// file: modules_files/src/net.rs
pub mod http; // loads src/net/http.rs

pub fn describe() -> String {
    format!("net module with {} methods", http::METHOD_COUNT)
}
```

```rust
// file: modules_files/src/net/http.rs
pub const METHOD_COUNT: usize = 2;

#[derive(Debug, Clone, Copy)]
pub enum Method {
    Get,
    Post,
}

pub fn request(m: Method, path: &str) -> String {
    let verb = match m {
        Method::Get => "GET",
        Method::Post => "POST",
    };
    format!("{verb} {path}")
}
```

```toml
# file: modules_files/Cargo.toml
[package]
name = "modules_files"
version = "0.1.0"
edition = "2024"

[dependencies]
```

```console
$ cd modules_files
$ cargo run -q
Config { port: 8080 } (port 8080)
GET /health
POST /orders
net module with 2 methods
```

Notice that a file does not declare its own module name; the `mod` line in the parent does. A `.rs` file that no `mod` line refers to is simply not compiled (rust-analyzer warns about it).

### `use`, paths and re-exports

```rust
// file: basics/src/bin/use_paths.rs
use std::collections::HashMap; // import a type
use std::fmt::{self, Write as _}; // import a module and a trait (only for its methods)
use std::io::Result as IoResult; // rename on import

mod shop {
    pub mod inventory {
        pub fn count() -> usize {
            3
        }
    }
    // Re-export: users can write shop::count() instead of the long path.
    pub use self::inventory::count;
}

fn f() -> IoResult<()> {
    Ok(())
}

fn main() {
    let mut m = HashMap::new();
    m.insert("k", 1);
    let mut s = String::new();
    write!(s, "{m:?}").unwrap(); // needs the fmt::Write trait in scope
    let _: fmt::Result = Ok(());
    println!("{s} {} {}", shop::count(), shop::inventory::count());
    println!("{:?}", f().is_ok());
    // Absolute paths always work, no `use` needed:
    println!("{}", std::cmp::max(3, 9));
}
```

```console
$ cd basics
$ cargo run -q --bin use_paths
{"k": 1} 3 3
true
9
```

| Path start | Meaning |
|---|---|
| `crate::` | the root of the current crate |
| `self::` | the current module |
| `super::` | the parent module |
| `std::`, `serde::`, ... | an external crate (dependencies are in scope by their names) |

Conventions: import types, traits and enums by their own name (`use std::collections::HashMap;`); import the *parent module* of functions and call them with one level of path (`use std::cmp; cmp::max(...)`), so readers can tell where a function comes from. Avoid glob imports (`use module::*`) except for preludes and in tests (`use super::*;`). Group and order imports with `cargo fmt`.

A package with both `src/main.rs` and `src/lib.rs` contains two crates: the library and a binary that uses it as `package_name::...`. Keeping the logic in the library makes it testable and reusable; [guide 04](04-cargo-tooling-testing.md) covers that layout, workspaces and the full module/crate system in more depth, and the larger program in the next section uses modules.

---

## 19. A first larger program: a task tracker

This program puts the guide together: structs and enums, ownership and borrowing in methods, `Option`, pattern matching with let-else and let chains, slices and strings, modules in files, and careful handling of input. It reads commands from standard input, one per line, and keeps a list of tasks in memory:

```text
add <priority> <title...>   add a task (priority: low, normal, high)
done <id>                   mark a task as done
rename <id> <title...>      change a title
remove <id>                 delete a task
list [all|open|done]        show tasks, highest priority first
stats                       counts per status
```

```toml
# file: tasks/Cargo.toml
[package]
name = "tasks"
version = "0.1.0"
edition = "2024"

[dependencies]
```

The `task` module defines the data. `Priority` is a small `Copy` enum; `Task` owns its title.

```rust
// file: tasks/src/task.rs
use std::fmt;

#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub enum Priority {
    Low,
    Normal,
    High,
}

impl Priority {
    pub fn parse(s: &str) -> Option<Priority> {
        match s.to_ascii_lowercase().as_str() {
            "low" | "l" => Some(Priority::Low),
            "normal" | "n" => Some(Priority::Normal),
            "high" | "h" => Some(Priority::High),
            _ => None,
        }
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum Status {
    Open,
    Done,
}

#[derive(Debug, Clone)]
pub struct Task {
    pub id: u32,
    pub title: String,
    pub priority: Priority,
    pub status: Status,
}

// Display decides how a Task looks in `{}` (traits: guide 02).
impl fmt::Display for Task {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let mark = match self.status {
            Status::Open => ' ',
            Status::Done => 'x',
        };
        let prio = match self.priority {
            Priority::High => "!!",
            Priority::Normal => "! ",
            Priority::Low => "  ",
        };
        write!(f, "[{mark}] #{:<3} {prio} {}", self.id, self.title)
    }
}
```

The `store` module owns the list and enforces its rules. Note the receivers: `add` and `complete` take `&mut self`, `list` takes `&self` and returns borrowed tasks, and `remove` hands ownership of the removed task back to the caller.

```rust
// file: tasks/src/store.rs
use crate::task::{Priority, Status, Task};

#[derive(Debug)]
pub enum StoreError {
    NotFound(u32),
    AlreadyDone(u32),
    EmptyTitle,
}

#[derive(Default)]
pub struct Store {
    tasks: Vec<Task>, // private: only Store's methods change it
    next_id: u32,
}

pub enum Filter {
    All,
    Open,
    Done,
}

impl Store {
    pub fn new() -> Self {
        Store { tasks: Vec::new(), next_id: 1 }
    }

    pub fn add(&mut self, title: &str, priority: Priority) -> Result<u32, StoreError> {
        let title = title.trim();
        if title.is_empty() {
            return Err(StoreError::EmptyTitle);
        }
        let id = self.next_id;
        self.next_id += 1;
        self.tasks.push(Task { id, title: title.to_string(), priority, status: Status::Open });
        Ok(id)
    }

    // Returns a mutable reference into the vector; the borrow of `self`
    // lasts as long as the caller uses the reference.
    fn find_mut(&mut self, id: u32) -> Result<&mut Task, StoreError> {
        self.tasks.iter_mut().find(|t| t.id == id).ok_or(StoreError::NotFound(id))
    }

    pub fn complete(&mut self, id: u32) -> Result<&Task, StoreError> {
        let task = self.find_mut(id)?;
        if task.status == Status::Done {
            return Err(StoreError::AlreadyDone(id));
        }
        task.status = Status::Done;
        Ok(task) // &mut Task coerces to &Task
    }

    pub fn rename(&mut self, id: u32, title: &str) -> Result<String, StoreError> {
        let title = title.trim();
        if title.is_empty() {
            return Err(StoreError::EmptyTitle);
        }
        let task = self.find_mut(id)?;
        // Put the new title in and get the old one back, without cloning.
        Ok(std::mem::replace(&mut task.title, title.to_string()))
    }

    pub fn remove(&mut self, id: u32) -> Result<Task, StoreError> {
        let index = self.tasks.iter().position(|t| t.id == id).ok_or(StoreError::NotFound(id))?;
        Ok(self.tasks.remove(index)) // ownership moves to the caller
    }

    pub fn list(&self, filter: Filter) -> Vec<&Task> {
        let mut out: Vec<&Task> = self
            .tasks
            .iter()
            .filter(|t| match filter {
                Filter::All => true,
                Filter::Open => t.status == Status::Open,
                Filter::Done => t.status == Status::Done,
            })
            .collect();
        // Highest priority first, then by id. Sorting references moves no tasks.
        out.sort_by(|a, b| b.priority.cmp(&a.priority).then(a.id.cmp(&b.id)));
        out
    }

    pub fn counts(&self) -> (usize, usize) {
        let done = self.tasks.iter().filter(|t| t.status == Status::Done).count();
        (self.tasks.len() - done, done)
    }
}
```

`main.rs` parses each line into a `Command` enum first, then executes it. Separating parsing from execution keeps both simple and makes the parser easy to test.

```rust
// file: tasks/src/main.rs
mod store;
mod task;

use std::io::{self, BufRead};

use store::{Filter, Store, StoreError};
use task::Priority;

enum Command {
    Add(Priority, String),
    Done(u32),
    Rename(u32, String),
    Remove(u32),
    List(Filter),
    Stats,
}

fn parse_id(s: Option<&str>) -> Result<u32, String> {
    let Some(s) = s else {
        return Err("missing id".to_string());
    };
    s.parse().map_err(|_| format!("bad id: {s:?}"))
}

fn parse(line: &str) -> Result<Command, String> {
    let line = line.trim();
    // split_once gives the first word and the rest (which may contain spaces)
    let (word, rest) = line.split_once(' ').unwrap_or((line, ""));
    let rest = rest.trim();
    match word {
        "add" => {
            let (prio, title) = rest.split_once(' ').unwrap_or((rest, ""));
            let Some(p) = Priority::parse(prio) else {
                return Err(format!("bad priority: {prio:?}"));
            };
            Ok(Command::Add(p, title.to_string()))
        }
        "done" => Ok(Command::Done(parse_id(rest.split_whitespace().next())?)),
        "remove" => Ok(Command::Remove(parse_id(rest.split_whitespace().next())?)),
        "rename" => {
            let (id, title) = rest.split_once(' ').unwrap_or((rest, ""));
            Ok(Command::Rename(parse_id(Some(id))?, title.to_string()))
        }
        "list" => match rest {
            "" | "all" => Ok(Command::List(Filter::All)),
            "open" => Ok(Command::List(Filter::Open)),
            "done" => Ok(Command::List(Filter::Done)),
            other => Err(format!("unknown filter: {other:?}")),
        },
        "stats" => Ok(Command::Stats),
        other => Err(format!("unknown command: {other:?}")),
    }
}

fn describe(e: StoreError) -> String {
    match e {
        StoreError::NotFound(id) => format!("no task #{id}"),
        StoreError::AlreadyDone(id) => format!("task #{id} is already done"),
        StoreError::EmptyTitle => "title must not be empty".to_string(),
    }
}

fn execute(store: &mut Store, cmd: Command) {
    match cmd {
        Command::Add(p, title) => match store.add(&title, p) {
            Ok(id) => println!("added #{id}"),
            Err(e) => println!("error: {}", describe(e)),
        },
        Command::Done(id) => match store.complete(id) {
            Ok(task) => println!("completed: {}", task.title),
            Err(e) => println!("error: {}", describe(e)),
        },
        Command::Rename(id, title) => match store.rename(id, &title) {
            Ok(old) => println!("renamed #{id} (was {old:?})"),
            Err(e) => println!("error: {}", describe(e)),
        },
        Command::Remove(id) => match store.remove(id) {
            Ok(task) => println!("removed: {}", task.title), // we own `task` now
            Err(e) => println!("error: {}", describe(e)),
        },
        Command::List(filter) => {
            let tasks = store.list(filter);
            if tasks.is_empty() {
                println!("(no tasks)");
            }
            for t in tasks {
                println!("{t}");
            }
        }
        Command::Stats => {
            let (open, done) = store.counts();
            println!("{open} open, {done} done");
        }
    }
}

fn main() {
    let mut store = Store::new();
    let stdin = io::stdin();
    for (n, line) in stdin.lock().lines().enumerate() {
        let line = line.expect("stdin is readable");
        if line.trim().is_empty() || line.starts_with('#') {
            continue; // skip blank lines and comments
        }
        match parse(&line) {
            Ok(cmd) => execute(&mut store, cmd),
            Err(msg) => println!("line {}: {msg}", n + 1),
        }
    }
}
```

A script of commands, and the run:

```text
# file: tasks/script.txt
# a sample session
add high Write the ownership chapter
add normal Review pull requests
add low Water the plants
add urgent Panic
add high
list
done 1
done 1
done 9
rename 2 Review the two open pull requests
remove 3
list open
list done
stats
fly away
```

```console
$ cd tasks
$ cargo run -q < script.txt
added #1
added #2
added #3
line 6: bad priority: "urgent"
error: title must not be empty
[ ] #1   !! Write the ownership chapter
[ ] #2   !  Review pull requests
[ ] #3      Water the plants
completed: Write the ownership chapter
error: task #1 is already done
error: no task #9
renamed #2 (was "Review pull requests")
removed: Water the plants
[ ] #2   !  Review the two open pull requests
[x] #1   !! Write the ownership chapter
1 open, 1 done
line 17: unknown command: "fly"
```

Things to notice:

- `Store::tasks` is private, so the only way to change tasks is through methods that keep the rules (ids are unique and increasing, titles are never empty).
- `complete` returns `&Task`: a borrow *into* the store. The caller can print it, but cannot call another `&mut self` method on the store while holding it. `remove` returns an owned `Task` because the store no longer has it.
- `rename` uses `mem::replace` to swap the new title in and get the old `String` out without cloning ([section 10](#10-ownership)).
- `list` returns `Vec<&Task>`: sorting references is cheap and leaves the store's order unchanged.
- Errors are values (`Result<_, StoreError>`) and the caller decides how to show them. [Guide 03](03-std-collections-errors-io.md) shows how to make such error types implement `std::error::Error` and use `?` across layers.
- `#[derive(Default)]` on `Store` is unused here; a real program would pick either `new()` or `Default`. Clippy's `new_without_default` lint asks for both when `new()` takes no arguments.

---

## 20. Coming from C, C++, Java or C#

| Concept | C / C++ | Java / C# | Rust |
|---|---|---|---|
| Variable | mutable by default (`const` to opt out) | mutable by default (`final` / `readonly`) | immutable by default (`mut` to opt in) |
| Copy of an object | copy constructor (C++), memberwise (C) | copies the reference | moves; `.clone()` for a deep copy; `Copy` types copy |
| Freeing memory | `free` / destructors (RAII) | garbage collector | `Drop` at end of scope, checked by the compiler |
| Null | `NULL`/`nullptr` | `null` | `Option<T>` |
| Pointer/reference | raw pointers, `T&` | object references | `&T`, `&mut T` (checked); `Box<T>`; raw pointers only in `unsafe` |
| Use after free | undefined behavior | impossible (GC) | compile error |
| Integer overflow | UB (signed, C/C++) / wraps | wraps silently (Java), `checked` blocks (C#) | panic in debug, wrap in release, explicit methods |
| Implicit conversions | many | widening numeric | none; `as`, `From`, `TryFrom` |
| `switch` | falls through (C), no exhaustiveness | `switch` expressions (Java 14+/C# 8+) | `match`: exhaustive, patterns, no fall-through |
| Tagged unions | `union` + tag / `std::variant` | sealed classes + records | `enum` with data |
| Classes | `class` / `struct` | `class` | `struct` + `impl`; no inheritance; traits |
| Constructors | special member | special member | ordinary associated function (`new`) |
| Overloading | yes | yes | no; traits and different names |
| Exceptions | C++ exceptions | exceptions | `Result` + `?`; `panic!` for bugs |
| Headers/imports | `#include`, headers | `import` / `using` | `mod` + `use`; no headers |
| Visibility | `public`/`private` per class | per class / package / assembly | per module: private, `pub(crate)`, `pub` |
| Build tool | make, CMake, ... | Maven/Gradle, MSBuild | Cargo |

Habits to unlearn:

- **From C++**: a plain assignment is a move, not a copy. Do not reach for references in struct fields; own your data. There is no overloading, no default arguments, no implicit conversions and no inheritance.
- **From Java and C#**: you cannot keep several mutable references to the same object around and mutate through all of them. Design with one owner, pass borrows down the call stack, and use `Rc<RefCell<T>>` / `Arc<Mutex<T>>` only when shared mutable state is really needed. There are no exceptions: errors are return values.
- **From C**: there is no "just cast it", and arrays know their length. Strings are UTF-8 and their length is in bytes.

---

## 21. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Using a value after passing it to a function | E0382 *borrow of moved value* | pass `&value` and change the parameter to `&T` / `&str` / `&[T]` |
| Keeping a reference into a `Vec` while pushing | E0502 *cannot borrow as mutable because it is also borrowed as immutable* | copy the value out, use an index, or finish using the reference first |
| Modifying a collection inside `for x in &collection` | E0502 | collect changes then apply; index loop; `retain`; `iter_mut` |
| Returning `&str`/`&T` to a local | E0106 *missing lifetime specifier* or E0515 | return `String` / owned `T` |
| Extra `;` at the end of a function | E0308 *expected `i32`, found `()`* | remove the semicolon from the final expression |
| Testing performance with a debug build | code is 10–100× slower than expected | `cargo run --release`; benchmark properly ([guide 07](07-performance-and-low-level.md)) |
| Overflow that only shows in release | wrong numbers in production, panics in tests | `checked_*` / `saturating_*` / `wrapping_*`; or enable `overflow-checks` in release |
| `as` for narrowing conversions | silent truncation (`300 as u8 == 44`), saturation, NaN → 0 | `try_from` / `try_into` and handle the error |
| Indexing a string `s[i]` | E0277 *the type `str` cannot be indexed by `{integer}`* | `chars()`, `char_indices()`, `as_bytes()`, slices on char boundaries |
| Slicing a string in the middle of a character | panic *byte index N is not a char boundary* | compute offsets with `find` / `char_indices`; use `get(range)` |
| Comparing floats with `==`, sorting `Vec<f64>` | wrong results; `sort()` does not compile (`f64: Ord` not satisfied) | compare with a tolerance; `sort_by(f64::total_cmp)` |
| Matching against a variable name in a pattern | the arm matches everything; "unreachable pattern" warning | use a guard: `v if v == expected` |
| `mut`/`ref`/`&` inside a pattern that matches through a reference (edition 2024) | *cannot mutably bind by value within an implicitly-borrowing pattern* | make the reference explicit: `&(mut a, b)` or match on `*r` |
| `let _ = guard;` | the guard (lock, timer) is dropped immediately | `let _guard = ...;` |
| Struct update syntax `..other` with non-`Copy` fields | E0382 *use of partially moved value* later | `..other.clone()` or set those fields explicitly |
| Calling `x.drop()` | E0040 *explicit use of destructor method* | `drop(x)` |
| `.unwrap()` on user input | panic with a vague message | `match`, `let else`, `?`, or at least `expect("reason")` |
| A module file nobody declares | the code is silently not compiled | add `mod name;` in the parent |
| `&Vec<T>` / `&String` parameters | needlessly restrictive APIs, Clippy `ptr_arg` | take `&[T]` / `&str` |

---

## 22. Cheat sheet

```rust
// Variables
let x = 5;                    // immutable
let mut y = 5;                // mutable
let x = x + 1;                // shadowing (may change type)
const MAX: u32 = 100;         // compile-time constant
static NAME: &str = "app";    // one address for the whole run

// Types
let a: i32 = -1; let b: u64 = 1; let c: f64 = 1.0; let d: bool = true; let e: char = 'z';
let t: (i32, &str) = (1, "a");            // tuple: t.0, t.1
let arr: [u8; 3] = [1, 2, 3];             // array: fixed length
let v: Vec<i32> = vec![1, 2, 3];          // growable
let s: String = String::from("owned");    // owned text
let r: &str = &s[..];                     // borrowed text
let sl: &[i32] = &v[1..];                 // slice

// Overflow and conversions
x.checked_add(1); x.wrapping_add(1); x.saturating_add(1); x.overflowing_add(1); x.strict_add(1);
u8::try_from(300_i32);  i64::from(5_i32);  3.9_f64 as i32 /* 3 */;  300_i32 as u8 /* 44 */;

// Functions and control flow
fn add(a: i32, b: i32) -> i32 { a + b }   // last expression is returned
let v = if c { 1 } else { 2 };
let n = loop { break 42; };
for i in 0..10 {}  for i in (0..=10).rev().step_by(2) {}  while cond {}
'outer: for .. { for .. { break 'outer; } }
let val = 'blk: { if c { break 'blk 1; } 2 };

// Ownership and borrowing
let s2 = s;          // move (s unusable)          let s3 = s2.clone(); // deep copy
fn read(s: &str) {}  // shared borrow              fn edit(s: &mut String) {}
read(&s3); edit(&mut owned);
std::mem::take(&mut x); std::mem::replace(&mut x, new); std::mem::swap(&mut a, &mut b);
opt.take(); vec.remove(i); vec.swap_remove(i); drop(value);

// Structs and enums
#[derive(Debug, Clone, PartialEq, Default)]
struct P { x: i32, y: i32 }
impl P { fn new(x: i32, y: i32) -> Self { Self { x, y } } fn len(&self) -> i32 { self.x + self.y } }
let p2 = P { x: 1, ..p };
enum E { A, B(i32), C { x: i32 } }

// Patterns
match v { 0 => {}, 1 | 2 => {}, 3..=9 => {}, n if n < 0 => {}, n @ 10..=99 => {}, _ => {} }
if let Some(x) = opt {}           while let Some(x) = stack.pop() {}
let Some(x) = opt else { return; };
if let Some(x) = a && let Ok(y) = b && x > y {}      // let chains (edition 2024)
match s { t if let Ok(n) = t.parse::<i32>() => {}, _ => {} }   // if-let guard (1.95)
matches!(c, 'a'..='z')            let [first, .., last] = arr;

// Modules
mod m { pub fn f() {} pub(crate) struct S { pub a: i32, b: i32 } }
use crate::m::f;  use super::*;  pub use inner::Item;
```

| Cargo | |
|---|---|
| `cargo new app` / `--lib` | new binary / library package |
| `cargo run -q --bin NAME -- ARGS` | build and run one binary |
| `cargo check` | fast type and borrow check |
| `cargo build --release` | optimized build |
| `cargo fmt`, `cargo clippy` | format, lint |
| `rustc --explain E0502` | long explanation of an error code |

---

## 23. Official references

- The Rust Programming Language ("the book"): https://doc.rust-lang.org/book/ (ownership: chapter 4; structs: 5; enums and patterns: 6 and 19; modules: 7)
- Rust by Example: https://doc.rust-lang.org/rust-by-example/
- The Rust Reference: https://doc.rust-lang.org/reference/ (patterns and binding modes: https://doc.rust-lang.org/reference/patterns.html ; destructors and drop order: https://doc.rust-lang.org/reference/destructors.html ; temporary lifetime extension: https://doc.rust-lang.org/reference/destructors.html#temporary-lifetime-extension ; visibility: https://doc.rust-lang.org/reference/visibility-and-privacy.html)
- Standard library documentation: https://doc.rust-lang.org/std/ (`Option`: https://doc.rust-lang.org/std/option/ ; `std::mem`: https://doc.rust-lang.org/std/mem/ ; primitive integer methods: https://doc.rust-lang.org/std/primitive.i32.html)
- Compiler error index: https://doc.rust-lang.org/error_codes/ (or `rustc --explain E0XXX`)
- The Edition Guide, Rust 2024: https://doc.rust-lang.org/edition-guide/rust-2024/ (match ergonomics reservations: https://doc.rust-lang.org/edition-guide/rust-2024/match-ergonomics.html ; let chains: https://doc.rust-lang.org/edition-guide/rust-2024/let-chains.html)
- Release notes: https://doc.rust-lang.org/releases.html and https://github.com/rust-lang/rust/blob/master/RELEASES.md
- rustup book: https://rust-lang.github.io/rustup/ (toolchain files: https://rust-lang.github.io/rustup/overrides.html#the-toolchain-file)
- The Cargo book: https://doc.rust-lang.org/cargo/
- rust-analyzer manual: https://rust-analyzer.github.io/book/
- Clippy lints: https://rust-lang.github.io/rust-clippy/stable/
