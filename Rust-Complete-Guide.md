# The Complete Rust Guide

*From first program to advanced systems programming.*

> **About this guide.** Every example targets **stable Rust, edition 2024**. The examples were compiled with `rustc 1.97`, and the library examples against the crate versions named next to them. Rust ships a new stable release every six weeks and is strongly backward compatible, so everything here keeps working on newer compilers. Blocks marked `// ❌` are *intentionally* broken to show a compiler error.

---

## Table of Contents

**Part I — Foundations**

1. [What Is Rust?](#1-what-is-rust)
2. [Setup and Tooling](#2-setup-and-tooling)
3. [Hello, Cargo](#3-hello-cargo)
4. [Variables and Mutability](#4-variables-and-mutability)
5. [Data Types](#5-data-types)
6. [Functions](#6-functions)
7. [Control Flow](#7-control-flow)
8. [Ownership](#8-ownership)
9. [References and Borrowing](#9-references-and-borrowing)
10. [Slices](#10-slices)
11. [Structs](#11-structs)
12. [Enums and Pattern Matching](#12-enums-and-pattern-matching)
13. [Collections](#13-collections)
14. [Strings in Depth](#14-strings-in-depth)
15. [Error Handling](#15-error-handling)
16. [Files, I/O, and the Operating System](#16-files-io-and-the-operating-system)

**Part II — Abstraction and Tooling**

17. [Generics](#17-generics)
18. [Traits](#18-traits)
19. [Lifetimes](#19-lifetimes)
20. [Closures](#20-closures)
21. [Iterators](#21-iterators)
22. [Modules, Crates, and Packages](#22-modules-crates-and-packages)
23. [Cargo in Depth](#23-cargo-in-depth)
24. [Testing](#24-testing)
25. [Documentation](#25-documentation)
26. [Attributes and Lints](#26-attributes-and-lints)
27. [Debugging](#27-debugging)
28. [Building, Releasing, and Publishing](#28-building-releasing-and-publishing)

**Part III — Memory and Concurrency**

29. [Smart Pointers](#29-smart-pointers)
30. [Interior Mutability](#30-interior-mutability)
31. [Concurrency with Threads](#31-concurrency-with-threads)
32. [Async / Await](#32-async--await)

**Part IV — Advanced Rust**

33. [Trait Objects and Dynamic Dispatch](#33-trait-objects-and-dynamic-dispatch)
34. [Advanced Traits](#34-advanced-traits)
35. [Advanced Types](#35-advanced-types)
36. [Const Evaluation and Const Generics](#36-const-evaluation-and-const-generics)
37. [Declarative Macros](#37-declarative-macros)
38. [Procedural Macros](#38-procedural-macros)
39. [Unsafe Rust](#39-unsafe-rust)
40. [FFI: Talking to C](#40-ffi-talking-to-c)
41. [Inline Assembly and SIMD](#41-inline-assembly-and-simd)
42. [Custom Allocators](#42-custom-allocators)
43. [Panics in Depth](#43-panics-in-depth)
44. [Pin and Self-Referential Types](#44-pin-and-self-referential-types)
45. [Performance](#45-performance)
46. [Idioms and Design Patterns](#46-idioms-and-design-patterns)
47. [`no_std`, Embedded, and WebAssembly](#47-no_std-embedded-and-webassembly)

**Part V — Libraries and Reference**

48. [The Ecosystem](#48-the-ecosystem)
49. [Common Libraries by Example](#49-common-libraries-by-example) (serde, clap, reqwest, axum, sqlx, egui, tracing, regex, rand, chrono, itertools)
50. [More Libraries by Example](#50-more-libraries-by-example) (ratatui, bevy, iced, tauri, diesel, rusqlite, tonic, nom, polars, pyo3, and utility crates)
51. [Common Compiler Errors and How to Fix Them](#51-common-compiler-errors-and-how-to-fix-them)
52. [Cheat Sheet](#52-cheat-sheet)
53. [Where to Go Next](#53-where-to-go-next)

---

# Part I — Foundations

## 1. What Is Rust?

Rust is a compiled, statically typed systems language built around three goals:

| Goal | How Rust delivers it |
|---|---|
| **Memory safety** | Ownership and borrowing are checked at compile time. No garbage collector, no dangling pointers, no double frees, no data races in safe code. |
| **Performance** | Compiles to native code through LLVM. Abstractions (iterators, generics, closures) are *zero-cost*: they compile down to what you would write by hand. |
| **Reliability** | A strong type system, exhaustive pattern matching, no `null`, and errors as values make whole classes of bugs unrepresentable. |

### Where Rust is used

- Operating systems and drivers (Linux kernel modules, Windows components, Android)
- Network services, databases, and cloud infrastructure
- Command-line tools (`ripgrep`, `fd`, `bat`, `uv`)
- WebAssembly, browsers, and game engines
- Embedded firmware with no operating system

### The mental model in one paragraph

Every value has exactly one **owner**. When the owner goes out of scope, the value is dropped (freed). You can lend a value out through **references**: any number of shared, read-only references (`&T`) *or* exactly one exclusive, mutable reference (`&mut T`), never both at once. The compiler (the **borrow checker**) proves these rules hold before your program ever runs. Almost everything else in the language is built on top of this idea.

---

## 2. Setup and Tooling

### Install

```bash
# Linux / macOS
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Windows: download and run rustup-init.exe from https://rustup.rs
```

`rustup` installs and manages the toolchain:

| Tool | Purpose |
|---|---|
| `rustc` | The compiler |
| `cargo` | Build system, package manager, test runner |
| `rustup` | Toolchain manager (stable / beta / nightly, cross targets) |
| `rustfmt` | Code formatter (`cargo fmt`) |
| `clippy` | Linter with hundreds of checks (`cargo clippy`) |
| `rust-analyzer` | Language server for editors |
| `rustdoc` | Documentation generator (`cargo doc`) |

### Everyday `rustup` commands

```bash
rustup update                       # update all toolchains
rustup toolchain install nightly    # add the nightly channel
rustup default stable               # set the default toolchain
rustup target add wasm32-unknown-unknown   # add a cross-compilation target
rustup component add miri --toolchain nightly
rustup doc                          # open the offline docs (book + std)
```

### Editor

Any editor with **rust-analyzer** works well: VS Code, Zed, Neovim, Helix, or RustRover (JetBrains).

---

## 3. Hello, Cargo

```bash
cargo new hello        # creates a binary project
cd hello
cargo run              # build + run
```

Project layout:

```text
hello/
├── Cargo.toml         # manifest: name, version, dependencies
├── Cargo.lock         # exact dependency versions (generated)
└── src/
    └── main.rs        # entry point
```

`src/main.rs`:

```rust
fn main() {
    println!("Hello, world!");
}
```

`Cargo.toml`:

```toml
[package]
name = "hello"
version = "0.1.0"
edition = "2024"

[dependencies]
```

### Commands you will use every day

| Command | What it does |
|---|---|
| `cargo new name` / `cargo new --lib name` | Create a binary / library project |
| `cargo build` | Debug build into `target/debug/` |
| `cargo build --release` | Optimized build into `target/release/` |
| `cargo run -- arg1 arg2` | Build and run, passing arguments |
| `cargo check` | Type-check without producing a binary (fast) |
| `cargo test` | Run all tests |
| `cargo fmt` | Format the code |
| `cargo clippy` | Lint the code |
| `cargo doc --open` | Build and open documentation |
| `cargo add serde` | Add a dependency |
| `cargo update` | Update `Cargo.lock` within semver ranges |

### Printing and formatting

```rust
fn main() {
    let name = "Ferris";
    let age = 9;

    println!("Hello, {}!", name);            // positional
    println!("Hello, {name}! Age: {age}");   // inline capture
    println!("{0} + {0} = {1}", 2, 4);       // indexed
    println!("{:>8}|{:<8}|{:^8}|", "r", "l", "mid"); // alignment
    println!("{:08.3}", 3.14159);            // width 8, 3 decimals, zero-padded
    println!("{:#x} {:#b} {:#o}", 255, 5, 8); // hex, binary, octal
    println!("{:?}", (1, "two", 3.0));       // Debug formatting
    println!("{:#?}", vec![1, 2, 3]);        // pretty Debug
    eprintln!("this goes to stderr");

    let s = format!("{name} is {age}");      // build a String
    dbg!(&s);                                // prints file:line and value to stderr
}
```

---

## 4. Variables and Mutability

### `let`, `mut`, and shadowing

```rust
fn main() {
    let x = 5;          // immutable by default
    // x = 6;           // ❌ cannot assign twice to immutable variable

    let mut y = 5;      // opt in to mutability
    y += 1;

    // Shadowing: a new variable that reuses the name.
    let spaces = "   ";         // &str
    let spaces = spaces.len();  // usize (the type may change)

    // Shadowing in an inner scope ends with the scope.
    let z = 1;
    {
        let z = z * 10;
        println!("inner z = {z}");  // 10
    }
    println!("outer z = {z}, y = {y}, spaces = {spaces}, x = {x}"); // 1
}
```

### Constants and statics

```rust
const MAX_POINTS: u32 = 100_000;        // inlined at every use; type required
const SECONDS_PER_DAY: u64 = 60 * 60 * 24; // computed at compile time

static GREETING: &str = "hello";        // one fixed memory location, 'static lifetime

fn main() {
    println!("{MAX_POINTS} {SECONDS_PER_DAY} {GREETING}");
}
```

| | `let` | `const` | `static` |
|---|---|---|---|
| Evaluated | at runtime | at compile time | at compile time |
| Type annotation | optional | required | required |
| Has an address | yes | no (inlined) | yes (single address) |
| Mutable | with `mut` | never | `static mut` (unsafe, avoid) |
| Scope | block | any, including global | any, including global |

### Type inference and annotations

```rust
fn main() {
    let a = 42;                 // i32 (integer default)
    let b = 2.5;                // f64 (float default)
    let c: u8 = 255;            // explicit annotation
    let d = 1_000u64;           // literal suffix
    let e = "42".parse::<i32>().unwrap();    // "turbofish" on the method
    let f: i32 = "42".parse().unwrap();      // or annotate the binding
    let v: Vec<_> = (1..4).collect();        // `_` lets the compiler fill in part
    println!("{a} {b} {c} {d} {e} {f} {v:?}");
}
```

---

## 5. Data Types

### Scalar types

| Family | Types | Notes |
|---|---|---|
| Signed integers | `i8` `i16` `i32` `i64` `i128` `isize` | `isize` is pointer-sized |
| Unsigned integers | `u8` `u16` `u32` `u64` `u128` `usize` | `usize` is used for indexing and lengths |
| Floats | `f32` `f64` | IEEE 754 |
| Boolean | `bool` | `true` / `false` |
| Character | `char` | A 4-byte Unicode scalar value, not a byte |
| Unit | `()` | The "nothing" value; the return type of functions that return nothing |

```rust
fn main() {
    // Integer literals
    let decimal = 98_222;
    let hex = 0xff;
    let octal = 0o77;
    let binary = 0b1111_0000;
    let byte = b'A';            // u8

    // Floats, bool, char
    let pi = 3.14159_f32;
    let is_ok = true;
    let crab = '🦀';

    // Numeric operations
    let quotient = 7 / 2;       // 3  (integer division truncates)
    let remainder = 7 % 2;      // 1
    let float_div = 7.0 / 2.0;  // 3.5
    let power = 2_i32.pow(10);  // 1024
    let root = 2.0_f64.sqrt();

    println!("{decimal} {hex} {octal} {binary} {byte} {pi} {is_ok} {crab}");
    println!("{quotient} {remainder} {float_div} {power} {root:.4}");
}
```

### Conversions between numeric types

Rust never converts numeric types implicitly.

```rust
fn main() {
    let a: i32 = 300;

    // `as`: always compiles, may truncate or wrap silently
    let b = a as u8;                 // 44  (300 mod 256)
    let c = -1_i32 as u32;           // 4294967295
    let d = 3.99_f64 as i32;         // 3   (truncates toward zero)

    // `From` / `Into`: only lossless conversions
    let e: i64 = a.into();
    let f = f64::from(a);

    // `TryFrom` / `TryInto`: fallible, checked conversions
    let g = u8::try_from(a);         // Err(...)
    let h: Result<u8, _> = 200_i32.try_into(); // Ok(200)

    println!("{b} {c} {d} {e} {f} {g:?} {h:?}");
}
```

### Integer overflow

In debug builds overflow **panics**; in release builds it **wraps**. Choose the behavior explicitly when it matters:

```rust
fn main() {
    let x: u8 = 250;

    println!("{:?}", x.checked_add(10));      // None
    println!("{}",   x.wrapping_add(10));     // 4
    println!("{}",   x.saturating_add(10));   // 255
    println!("{:?}", x.overflowing_add(10));  // (4, true)
}
```

### Compound types: tuples and arrays

```rust
fn main() {
    // Tuple: fixed length, mixed types
    let tup: (i32, f64, char) = (500, 6.4, 'z');
    let (x, y, z) = tup;            // destructuring
    let first = tup.0;              // index access
    println!("{x} {y} {z} {first}");

    // Array: fixed length, single type, lives on the stack
    let arr = [1, 2, 3, 4, 5];      // [i32; 5]
    let zeros = [0u8; 16];          // sixteen zeros
    let len = arr.len();
    let second = arr[1];
    // let oops = arr[10];          // ❌ compile error for a constant index;
                                    //    runtime panic for a dynamic one
    let maybe = arr.get(10);        // None: the safe way
    println!("{len} {second} {maybe:?} {}", zeros.len());

    // Multi-dimensional
    let grid = [[0; 3]; 2];         // 2 rows of 3 columns
    println!("{grid:?}");
}
```

---

## 6. Functions

```rust
// Parameters must be annotated; the return type follows `->`.
fn add(a: i32, b: i32) -> i32 {
    a + b            // last expression is the return value: no semicolon
}

// Early return with `return`.
fn first_even(nums: &[i32]) -> Option<i32> {
    for &n in nums {
        if n % 2 == 0 {
            return Some(n);
        }
    }
    None
}

// No return type means it returns `()`.
fn greet(name: &str) {
    println!("Hi, {name}");
}

// Returning multiple values with a tuple.
fn min_max(nums: &[i32]) -> (i32, i32) {
    let mut min = nums[0];
    let mut max = nums[0];
    for &n in nums {
        if n < min { min = n; }
        if n > max { max = n; }
    }
    (min, max)
}

fn main() {
    greet("Ferris");
    println!("{}", add(2, 3));
    println!("{:?}", first_even(&[1, 3, 4, 5]));
    let (lo, hi) = min_max(&[3, 9, 1, 7]);
    println!("{lo}..{hi}");
}
```

### Statements vs. expressions

Rust is expression-oriented. Blocks, `if`, `match`, and `loop` all produce values.

```rust
fn main() {
    let y = {
        let x = 3;
        x + 1          // no semicolon: this is the block's value
    };

    let label = if y > 3 { "big" } else { "small" };

    let unit = {
        let _ = 5;     // a trailing semicolon turns the value into ()
    };

    println!("{y} {label} {unit:?}");   // 4 big ()
}
```

### Function pointers and nested functions

```rust
fn double(x: i32) -> i32 { x * 2 }

fn apply(f: fn(i32) -> i32, v: i32) -> i32 {
    f(v)
}

fn main() {
    fn local_helper(x: i32) -> i32 { x + 1 }   // functions can nest

    let f: fn(i32) -> i32 = double;
    println!("{} {}", apply(f, 5), apply(local_helper, 5));
}
```

### Diverging functions

A function that never returns has the return type `!` (the *never* type).

```rust
fn fail(msg: &str) -> ! {
    panic!("fatal: {msg}");
}

fn main() {
    let n: i32 = if true { 1 } else { fail("unreachable") }; // `!` coerces to any type
    println!("{n}");
}
```

---

## 7. Control Flow

### `if` / `else`

```rust
fn main() {
    let n = 7;

    if n % 15 == 0 {
        println!("FizzBuzz");
    } else if n % 3 == 0 {
        println!("Fizz");
    } else if n % 5 == 0 {
        println!("Buzz");
    } else {
        println!("{n}");
    }

    // The condition must be a `bool`; there is no "truthiness".
    // if n { }   // ❌ expected `bool`, found integer
}
```

### `loop`, `while`, `for`

```rust
fn main() {
    // `loop`: infinite until `break`; can return a value
    let mut counter = 0;
    let result = loop {
        counter += 1;
        if counter == 10 {
            break counter * 2;
        }
    };
    println!("{result}");               // 20

    // `while`
    let mut n = 3;
    while n > 0 {
        println!("{n}...");
        n -= 1;
    }

    // `for` over ranges and iterators
    for i in 0..3 { print!("{i} "); }           // 0 1 2
    for i in 0..=3 { print!("{i} "); }          // 0 1 2 3
    for i in (0..10).rev().step_by(3) { print!("{i} "); } // 9 6 3 0
    println!();

    let names = ["ann", "bob", "cy"];
    for name in names { print!("{name} "); }
    for (i, name) in names.iter().enumerate() {
        print!("{i}:{name} ");
    }
    println!();
}
```

### Loop labels

```rust
fn main() {
    'outer: for x in 0..5 {
        for y in 0..5 {
            if y == 3 { continue 'outer; }   // skip to the next x
            if x == 2 { break 'outer; }      // leave both loops
            println!("({x}, {y})");
        }
    }

    // Labeled blocks can `break` with a value too.
    let found = 'search: {
        for n in [4, 8, 15, 16] {
            if n % 5 == 0 { break 'search Some(n); }
        }
        None
    };
    println!("{found:?}");
}
```

### `match` (preview)

`match` is covered in depth in [section 12](#12-enums-and-pattern-matching); here is the shape:

```rust
fn main() {
    let n = 42;
    let kind = match n {
        0 => "zero",
        1..=9 => "small",
        10 | 20 | 30 => "round",
        x if x % 2 == 0 => "even",
        _ => "odd",
    };
    println!("{kind}");
}
```

---

## 8. Ownership

Ownership is what makes Rust *Rust*. Three rules:

1. Each value has exactly one **owner**.
2. There can be only one owner at a time.
3. When the owner goes out of scope, the value is **dropped**.

### Stack and heap

- **Stack**: fixed-size values (`i32`, `bool`, arrays, structs made of them). Fast; freed automatically when the function returns.
- **Heap**: values whose size is unknown at compile time or that must outlive a stack frame (`String`, `Vec<T>`, `Box<T>`). The owner on the stack holds a pointer to the heap data.

A `String` is three words on the stack (pointer, length, capacity) plus a heap buffer:

```text
   stack                   heap
 ┌──────────┐          ┌───┬───┬───┬───┬───┐
 │ ptr    ──┼────────▶ │ h │ e │ l │ l │ o │
 │ len = 5  │          └───┴───┴───┴───┴───┘
 │ cap = 5  │
 └──────────┘
```

### Move semantics

Assigning or passing a heap-owning value **moves** it. The old binding becomes invalid, so the buffer is freed exactly once.

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;                 // ownership moves to s2

    // println!("{s1}");         // ❌ borrow of moved value: `s1`
    println!("{s2}");
}
```

### `Clone`: explicit deep copy

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1.clone();         // new heap allocation
    println!("{s1} {s2}");       // both valid
}
```

### `Copy`: implicit bitwise copy

Types that live entirely on the stack and need no cleanup implement `Copy`. Assignment copies instead of moving.

```rust
fn main() {
    let x = 5;
    let y = x;                   // copy
    println!("{x} {y}");         // both valid
}
```

`Copy` types: all integers and floats, `bool`, `char`, `()`, shared references `&T`, raw pointers, function pointers, and tuples/arrays of `Copy` types. **Not** `Copy`: `String`, `Vec<T>`, `Box<T>`, `&mut T`, or anything that implements `Drop`.

### Ownership and functions

```rust
fn takes(s: String) {            // s moves in
    println!("{s}");
}                                // s dropped here

fn gives() -> String {           // ownership moves out to the caller
    String::from("yours")
}

fn takes_and_gives(s: String) -> String {
    s                            // moved in, then moved back out
}

fn main() {
    let a = String::from("hi");
    takes(a);
    // println!("{a}");          // ❌ a was moved

    let b = gives();
    let c = takes_and_gives(b);
    println!("{c}");
}
```

Passing ownership back and forth is tedious, which is why Rust has references.

### Drop order

```rust
struct Noisy(&'static str);

impl Drop for Noisy {
    fn drop(&mut self) {
        println!("drop {}", self.0);
    }
}

fn main() {
    let _a = Noisy("a");
    let _b = Noisy("b");
    {
        let _c = Noisy("c");
    }                            // prints: drop c
    let d = Noisy("d");
    drop(d);                     // explicit early drop: prints "drop d"
    println!("end of main");
}                                // prints: drop b, then drop a (reverse declaration order)
```

---

## 9. References and Borrowing

A **reference** lets you use a value without taking ownership. Creating one is called **borrowing**.

```rust
fn length(s: &String) -> usize { // borrows; does not own
    s.len()
}                                // nothing is dropped here

fn main() {
    let s = String::from("hello");
    let n = length(&s);          // pass a reference
    println!("{s} has {n} bytes"); // s still valid
}
```

### Mutable references

```rust
fn shout(s: &mut String) {
    s.push_str("!!!");
}

fn main() {
    let mut s = String::from("hey");
    shout(&mut s);
    println!("{s}");             // hey!!!
}
```

### The borrowing rules

At any given time you may have **either**

- any number of shared references `&T`, **or**
- exactly one mutable reference `&mut T`,

and references must never outlive the data they point to.

```rust
// ❌ does not compile
fn main() {
    let mut s = String::from("hello");

    let r1 = &s;
    let r2 = &s;          // fine: many shared borrows
    let r3 = &mut s;      // ERROR: cannot borrow `s` as mutable because
                          //        it is also borrowed as immutable
    println!("{r1} {r2} {r3}");
}
```

### Non-lexical lifetimes (NLL)

A borrow ends at its **last use**, not at the end of the scope:

```rust
fn main() {
    let mut s = String::from("hello");

    let r1 = &s;
    let r2 = &s;
    println!("{r1} {r2}");   // last use of r1 and r2

    let r3 = &mut s;         // fine: the shared borrows are over
    r3.push('!');
    println!("{r3}");
}
```

### Why the rules exist

They rule out data races and iterator invalidation at compile time:

```rust
// ❌ does not compile
fn main() {
    let mut v = vec![1, 2, 3];
    let first = &v[0];       // shared borrow into the buffer
    v.push(4);               // ERROR: push may reallocate, leaving `first` dangling
    println!("{first}");
}
```

### No dangling references

```rust
// ❌ does not compile
fn dangle() -> &String {     // ERROR: missing lifetime specifier
    let s = String::from("hi");
    &s                       // s is dropped at the end of the function
}
```

Fix: return the owned value (`fn no_dangle() -> String`).

### Dereferencing

```rust
fn main() {
    let mut x = 10;
    let r = &mut x;
    *r += 1;                 // explicit deref to write through the reference
    println!("{x}");         // 11

    // Method calls and field access auto-dereference:
    let s = String::from("hi");
    let rr = &&s;
    println!("{}", rr.len()); // works through two levels of reference
}
```

---

## 10. Slices

A slice is a **borrowed view** into a contiguous sequence. It stores a pointer and a length, and never owns the data.

```rust
fn main() {
    let s = String::from("hello world");

    let hello: &str = &s[0..5];
    let world = &s[6..];         // to the end
    let whole = &s[..];          // everything
    println!("{hello} {world} {whole}");

    let arr = [10, 20, 30, 40, 50];
    let mid: &[i32] = &arr[1..4]; // [20, 30, 40]
    println!("{mid:?} len={}", mid.len());
}
```

### Prefer `&str` and `&[T]` in function signatures

They accept more argument types than `&String` and `&Vec<T>`:

```rust
fn first_word(s: &str) -> &str {
    s.split_whitespace().next().unwrap_or("")
}

fn sum(xs: &[i32]) -> i32 {
    xs.iter().sum()
}

fn main() {
    let owned = String::from("hello world");
    println!("{}", first_word(&owned));       // &String coerces to &str
    println!("{}", first_word("literal str"));

    let v = vec![1, 2, 3];
    println!("{} {}", sum(&v), sum(&[4, 5])); // &Vec<i32> coerces to &[i32]
}
```

### Mutable slices and useful slice methods

```rust
fn main() {
    let mut data = [5, 3, 8, 1, 9, 2];

    let part = &mut data[..3];
    part[0] = 50;
    part.sort();

    data.reverse();
    data.sort_unstable();
    println!("{data:?}");

    println!("{:?}", data.first());                 // Some(1)
    println!("{:?}", data.last());                  // Some(50)
    println!("{}", data.contains(&8));              // true
    println!("{:?}", data.binary_search(&8));       // Ok(index)

    let (left, right) = data.split_at(3);
    println!("{left:?} | {right:?}");

    for w in data.windows(2) { print!("{w:?} "); }  // overlapping pairs
    println!();
    for c in data.chunks(4) { print!("{c:?} "); }   // non-overlapping chunks
    println!();

    // Split into two disjoint mutable halves (safe!)
    let (a, b) = data.split_at_mut(3);
    a[0] += b[0];
    println!("{data:?}");
}
```

---

## 11. Structs

### Three kinds of struct

```rust
// Named-field struct
#[derive(Debug, Clone, PartialEq)]
struct User {
    username: String,
    email: String,
    active: bool,
    sign_ins: u64,
}

// Tuple struct: named type, unnamed fields
#[derive(Debug, Clone, Copy, PartialEq)]
struct Point(f64, f64);

// Unit struct: no data; useful as a marker or for trait impls
#[derive(Debug)]
struct Marker;

fn build_user(username: String, email: String) -> User {
    User {
        username,            // field init shorthand
        email,
        active: true,
        sign_ins: 1,
    }
}

fn main() {
    let mut u1 = build_user("ferris".into(), "ferris@example.com".into());
    u1.sign_ins += 1;        // the whole binding must be `mut`

    // Struct update syntax: take the remaining fields from another instance
    let u2 = User {
        email: "crab@example.com".into(),
        ..u1.clone()
    };

    let p = Point(1.0, 2.0);
    let Point(x, y) = p;     // destructure a tuple struct
    let User { username, active, .. } = &u2;   // destructure named fields

    println!("{u1:?}\n{u2:#?}");
    println!("{x} {y} {} {username} {active} {:?}", p.0, Marker);
}
```

### Methods and associated functions

```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    // Associated function (no `self`): called as Rectangle::new(..)
    fn new(width: u32, height: u32) -> Self {
        Self { width, height }
    }

    fn square(side: u32) -> Self {
        Self::new(side, side)
    }

    // Associated constant
    const ORIGIN_AREA: u32 = 0;

    // &self: read-only borrow
    fn area(&self) -> u32 {
        self.width * self.height
    }

    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }

    // &mut self: mutable borrow
    fn scale(&mut self, factor: u32) {
        self.width *= factor;
        self.height *= factor;
    }

    // self: consumes the value
    fn into_tuple(self) -> (u32, u32) {
        (self.width, self.height)
    }
}

fn main() {
    let mut r = Rectangle::new(3, 4);
    let sq = Rectangle::square(2);

    println!("area = {}", r.area());
    println!("holds? {}", r.can_hold(&sq));
    r.scale(2);
    println!("{r:?} {}", Rectangle::ORIGIN_AREA);

    let (w, h) = r.into_tuple();   // r is moved; it cannot be used afterwards
    println!("{w}x{h}");
}
```

| Receiver | Meaning | Caller keeps the value? |
|---|---|---|
| `&self` | Shared borrow | Yes |
| `&mut self` | Exclusive borrow | Yes |
| `self` | Takes ownership | No |
| *(none)* | Associated function | n/a |

### Commonly derived traits

| Derive | Gives you |
|---|---|
| `Debug` | `{:?}` formatting |
| `Clone` | `.clone()` |
| `Copy` | Implicit copies (requires `Clone` and all-`Copy` fields) |
| `PartialEq`, `Eq` | `==` and `!=` |
| `PartialOrd`, `Ord` | `<`, `>`, sorting (compares fields in declaration order) |
| `Hash` | Usable as a `HashMap` / `HashSet` key |
| `Default` | `T::default()` |

```rust
#[derive(Debug, Default, Clone, PartialEq, Eq, Hash, PartialOrd, Ord)]
struct Config {
    name: String,
    retries: u32,
    verbose: bool,
}

fn main() {
    let c = Config { retries: 3, ..Default::default() };
    println!("{c:?}");   // Config { name: "", retries: 3, verbose: false }
}
```

---

## 12. Enums and Pattern Matching

### Enums carry data

Each variant can hold different data. Rust enums are *sum types* (tagged unions).

```rust
#[derive(Debug)]
enum Message {
    Quit,                           // no data
    Move { x: i32, y: i32 },        // named fields
    Write(String),                  // one value
    ChangeColor(u8, u8, u8),        // several values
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
}

fn main() {
    let msgs = [
        Message::Quit,
        Message::Move { x: 3, y: -1 },
        Message::Write("hi".into()),
        Message::ChangeColor(255, 128, 0),
    ];
    for m in &msgs {
        println!("{}", m.describe());
    }
}
```

### C-like enums

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
#[repr(u8)]
enum Level {
    Low = 1,
    Mid = 5,
    High = 10,
}

fn main() {
    let l = Level::Mid;
    println!("{:?} = {}", l, l as u8);   // Mid = 5
}
```

### `Option<T>`: Rust has no `null`

```rust
fn divide(a: f64, b: f64) -> Option<f64> {
    if b == 0.0 { None } else { Some(a / b) }
}

fn main() {
    let x = divide(10.0, 4.0);

    // 1. match
    match x {
        Some(v) => println!("got {v}"),
        None => println!("nothing"),
    }

    // 2. if let
    if let Some(v) = x {
        println!("got {v}");
    }

    // 3. combinators
    let doubled = x.map(|v| v * 2.0);                 // Some(5.0)
    let or_zero = divide(1.0, 0.0).unwrap_or(0.0);    // 0.0
    let chained = x.and_then(|v| divide(v, 2.0));     // Some(1.25)
    let filtered = x.filter(|v| *v > 100.0);          // None
    let as_result = x.ok_or("division by zero");      // Ok(2.5)

    println!("{doubled:?} {or_zero} {chained:?} {filtered:?} {as_result:?}");
}
```

Frequently used `Option` methods:

| Method | Result |
|---|---|
| `unwrap()` / `expect("msg")` | The value, or **panic** on `None` |
| `unwrap_or(d)` / `unwrap_or_else(f)` / `unwrap_or_default()` | The value or a fallback |
| `map(f)` | Transform the inner value |
| `and_then(f)` | Chain another `Option`-returning call |
| `filter(pred)` | Keep only if the predicate holds |
| `or(other)` / `or_else(f)` | Fallback `Option` |
| `ok_or(err)` | Convert to `Result` |
| `is_some()` / `is_none()` / `is_some_and(f)` | Tests |
| `take()` | Take the value out, leaving `None` |
| `as_ref()` / `as_mut()` / `as_deref()` | Borrow the contents |
| `?` | Return `None` early from a function returning `Option` |

### `match` in depth

`match` must be **exhaustive**: every possible value has to be handled.

```rust
#[derive(Debug)]
enum Shape {
    Circle { radius: f64 },
    Rect { w: f64, h: f64 },
    Triangle(f64, f64, f64),
}

fn classify(n: i32) -> &'static str {
    match n {
        i32::MIN..0 => "negative",          // range patterns
        0 => "zero",
        1 | 2 | 3 => "tiny",                // alternatives
        4..=99 => "medium",
        _ => "large",                       // catch-all
    }
}

fn area(s: &Shape) -> f64 {
    match s {
        Shape::Circle { radius } => std::f64::consts::PI * radius * radius,
        Shape::Rect { w, h } if w == h => w * w,   // match guard
        Shape::Rect { w, h } => w * h,
        Shape::Triangle(a, b, c) => {
            let p = (a + b + c) / 2.0;
            (p * (p - a) * (p - b) * (p - c)).sqrt()
        }
    }
}

fn main() {
    println!("{} {}", classify(-5), classify(50));
    println!("{:.2}", area(&Shape::Circle { radius: 1.0 }));
    println!("{:.2}", area(&Shape::Rect { w: 2.0, h: 2.0 }));
    println!("{:.2}", area(&Shape::Triangle(3.0, 4.0, 5.0)));
}
```

### The pattern toolbox

```rust
struct Point3 { x: i32, y: i32, z: i32 }

fn main() {
    // Tuples and nesting
    let pair = (3, -3);
    match pair {
        (0, 0) => println!("origin"),
        (x, 0) | (0, x) => println!("on an axis at {x}"),
        (x, y) if x + y == 0 => println!("opposites"),
        _ => println!("elsewhere"),
    }

    // Struct patterns, ignoring fields with `..`
    let p = Point3 { x: 1, y: 2, z: 3 };
    let Point3 { x, .. } = p;
    println!("x = {x}, y+z = {}", p.y + p.z);

    // `@` bindings: test a value and bind it at the same time
    let age = 15;
    match age {
        n @ 13..=19 => println!("teen ({n})"),
        n => println!("not a teen ({n})"),
    }

    // Slice patterns
    let v = [1, 2, 3, 4, 5];
    match v {
        [first, .., last] => println!("{first}..{last}"),
    }
    match &v[..] {
        [] => println!("empty"),
        [one] => println!("one: {one}"),
        [head, tail @ ..] => println!("head {head}, {} more", tail.len()),
    }

    // References in patterns
    let opt = Some(String::from("hi"));
    match &opt {                       // match on a reference: binds `s` as &String
        Some(s) => println!("{s}"),
        None => {}
    }
    println!("{opt:?}");               // opt is still usable

    // Nested enums
    let nested: Option<Result<i32, String>> = Some(Ok(7));
    if let Some(Ok(n)) = nested {
        println!("deep {n}");
    }
}
```

### `if let`, `let else`, `while let`, and let chains

```rust
fn parse_port(s: &str) -> Option<u16> {
    // let-else: bind or diverge (return / break / continue / panic)
    let Some((_, port)) = s.split_once(':') else {
        return None;
    };
    port.parse().ok()
}

fn main() {
    let config: Option<&str> = Some("localhost:8080");

    // if let ... else
    if let Some(c) = config {
        println!("config: {c}");
    } else {
        println!("no config");
    }

    // Let chains (edition 2024): mix patterns and boolean conditions with &&
    if let Some(c) = config
        && let Some(port) = parse_port(c)
        && port > 1024
    {
        println!("unprivileged port {port}");
    }

    // while let: loop as long as the pattern matches
    let mut stack = vec![1, 2, 3];
    while let Some(top) = stack.pop() {
        print!("{top} ");
    }
    println!();

    // matches! macro: a pattern test as a bool
    let c = 'x';
    println!("{}", matches!(c, 'a'..='z' | 'A'..='Z'));
}
```

### Refutable vs. irrefutable patterns

- **Irrefutable** patterns always match: `let (a, b) = pair;`, function parameters, `for` loops.
- **Refutable** patterns may fail: `Some(x)`, `Ok(v)`, literals. They need `if let`, `while let`, `let else`, or `match`.

---

## 13. Collections

### `Vec<T>`: growable array

```rust
fn main() {
    // Creating
    let mut v: Vec<i32> = Vec::new();
    let w = vec![1, 2, 3];
    let zeros = vec![0; 5];
    let with_cap: Vec<u8> = Vec::with_capacity(1024);  // preallocate

    // Adding and removing
    v.push(10);
    v.push(20);
    v.extend([30, 40, 50]);
    v.insert(1, 15);               // O(n)
    let last = v.pop();            // Some(50)
    let removed = v.remove(0);     // 10, O(n)
    let swapped = v.swap_remove(0);// O(1), does not preserve order

    // Reading
    let third = v[2];              // panics if out of bounds
    let maybe = v.get(99);         // None

    println!("{v:?} {last:?} {removed} {swapped} {third} {maybe:?}");
    println!("{} {} {}", w.len(), zeros.len(), with_cap.capacity());

    // Iterating
    for x in &v { print!("{x} "); }        // borrow each element
    for x in &mut v { *x *= 2; }           // mutate in place
    println!("{v:?}");
    for x in v { print!("{x} "); }         // consume the vector
    println!();

    // Handy operations
    let mut nums = vec![3, 1, 4, 1, 5, 9, 2, 6];
    nums.sort();
    nums.dedup();                          // remove consecutive duplicates
    nums.retain(|&n| n != 4);              // keep only matching elements
    nums.truncate(4);
    println!("{nums:?} {}", nums.is_empty());

    let drained: Vec<i32> = nums.drain(1..3).collect();  // remove a range
    println!("{nums:?} {drained:?}");

    let mut people = vec![("bo", 31), ("al", 25), ("cy", 31)];
    people.sort_by(|a, b| b.1.cmp(&a.1).then(a.0.cmp(b.0)));  // age desc, then name
    people.sort_by_key(|p| p.1);
    println!("{people:?}");
}
```

### `HashMap<K, V>`

```rust
use std::collections::HashMap;

fn main() {
    let mut scores: HashMap<String, i32> = HashMap::new();

    scores.insert("blue".to_string(), 10);
    scores.insert("red".to_string(), 50);
    let old = scores.insert("blue".to_string(), 25);    // overwrite; returns Some(10)

    // Lookup
    let blue = scores.get("blue").copied().unwrap_or(0);
    println!("{old:?} {blue} {}", scores.contains_key("green"));

    // The entry API: insert-or-update without double lookups
    scores.entry("green".to_string()).or_insert(5);
    *scores.entry("red".to_string()).or_insert(0) += 1;
    scores.entry("blue".to_string()).and_modify(|v| *v *= 2).or_insert(1);

    // Iterate (order is arbitrary)
    for (team, score) in &scores {
        println!("{team}: {score}");
    }

    scores.remove("green");
    scores.retain(|_, v| *v > 20);

    // Classic: word frequency
    let text = "the quick brown fox jumps over the lazy dog the end";
    let mut freq: HashMap<&str, usize> = HashMap::new();
    for word in text.split_whitespace() {
        *freq.entry(word).or_default() += 1;
    }
    let mut top: Vec<_> = freq.into_iter().collect();
    top.sort_by(|a, b| b.1.cmp(&a.1).then(a.0.cmp(b.0)));
    println!("{:?}", &top[..3]);

    // Build from an iterator of pairs
    let lookup: HashMap<_, _> = [("a", 1), ("b", 2)].into_iter().collect();
    println!("{:?}", lookup.get("b"));
}
```

### The rest of `std::collections`

```rust
use std::collections::{BTreeMap, BTreeSet, BinaryHeap, HashSet, VecDeque};
use std::cmp::Reverse;

fn main() {
    // HashSet: unique values, O(1) membership
    let a: HashSet<i32> = [1, 2, 3, 4].into_iter().collect();
    let b: HashSet<i32> = [3, 4, 5].into_iter().collect();
    let mut inter: Vec<_> = a.intersection(&b).copied().collect();
    inter.sort();
    println!("{inter:?} {}", a.union(&b).count());

    // BTreeMap / BTreeSet: sorted by key, range queries
    let mut tree = BTreeMap::new();
    tree.insert(3, "c");
    tree.insert(1, "a");
    tree.insert(2, "b");
    println!("{:?}", tree.range(2..).collect::<Vec<_>>());   // [(2, "b"), (3, "c")]
    println!("{:?}", tree.first_key_value());
    let sorted: BTreeSet<char> = "hello".chars().collect();
    println!("{sorted:?}");

    // VecDeque: ring buffer, O(1) push/pop at both ends
    let mut q = VecDeque::new();
    q.push_back(1);
    q.push_back(2);
    q.push_front(0);
    println!("{:?} {:?}", q.pop_front(), q);

    // BinaryHeap: max-heap priority queue
    let mut heap = BinaryHeap::from(vec![3, 1, 4, 1, 5]);
    println!("{:?}", heap.pop());                // Some(5)
    let mut min_heap = BinaryHeap::new();
    min_heap.push(Reverse(3));
    min_heap.push(Reverse(1));
    println!("{:?}", min_heap.pop().map(|Reverse(x)| x));   // Some(1)
}
```

| Collection | Use it when |
|---|---|
| `Vec<T>` | Default choice; contiguous, cache-friendly |
| `VecDeque<T>` | Queue or deque |
| `HashMap<K, V>` / `HashSet<T>` | Fast lookup, order irrelevant |
| `BTreeMap<K, V>` / `BTreeSet<T>` | Sorted iteration, range queries |
| `BinaryHeap<T>` | Priority queue |
| `LinkedList<T>` | Almost never (`Vec`/`VecDeque` are usually faster) |

---

## 14. Strings in Depth

Rust strings are always valid **UTF-8**.

| Type | Owned? | Description |
|---|---|---|
| `String` | Yes | Growable heap buffer |
| `&str` | No | Borrowed string slice (pointer + length) |
| `&'static str` | No | String literal baked into the binary |
| `OsString` / `&OsStr` | Yes / No | Platform-native strings (file names, env vars) |
| `PathBuf` / `&Path` | Yes / No | File system paths |
| `CString` / `&CStr` | Yes / No | NUL-terminated strings for C interop |
| `Vec<u8>` / `&[u8]` | Yes / No | Raw bytes with no encoding guarantee |

### Creating and converting

```rust
fn main() {
    let a = String::from("hello");
    let b = "hello".to_string();
    let c: String = "hello".into();
    let d = "hello".to_owned();
    let e = String::new();
    let f = 42.to_string();                 // anything implementing Display
    let g = format!("{a}-{f}");

    let slice: &str = &a;                   // String -> &str (cheap)
    let slice2 = a.as_str();
    let bytes = a.as_bytes();               // &[u8]

    let from_bytes = String::from_utf8(vec![104, 105]).unwrap();   // "hi"
    let lossy = String::from_utf8_lossy(&[104, 105, 0xff]);        // invalid bytes -> U+FFFD

    println!("{b}{c}{d}{e}{g} {slice}{slice2} {bytes:?} {from_bytes} {lossy}");
}
```

### Building and modifying

```rust
fn main() {
    let mut s = String::with_capacity(32);
    s.push('H');
    s.push_str("ello");
    s += ", world";                         // += takes a &str
    s.insert(0, '>');
    s.insert_str(1, " ");

    let s1 = String::from("tic");
    let s2 = String::from("tac");
    let joined = s1 + "-" + &s2;            // s1 is moved; s2 is borrowed
    let parts = ["a", "b", "c"].join("/");
    let repeated = "ab".repeat(3);

    println!("{s} | {joined} | {parts} | {repeated}");

    let mut t = String::from("  Hello, World!  ");
    t = t.trim().to_string();
    t = t.replace("World", "Rust");
    println!("{} {} {}", t.to_uppercase(), t.to_lowercase(), t.len());
    t.truncate(5);
    t.clear();
    println!("{}", t.is_empty());
}
```

### Bytes, chars, and why you cannot index a `String`

```rust
fn main() {
    let s = "héllo 🦀";

    println!("{}", s.len());               // 11 bytes, not 7 characters
    println!("{}", s.chars().count());     // 7 Unicode scalar values

    // let c = s[1];                       // ❌ `str` cannot be indexed by integer

    for (i, c) in s.char_indices() {       // byte offset + char
        print!("{i}:{c} ");
    }
    println!();
    for b in s.bytes().take(3) {           // raw bytes
        print!("{b:#04x} ");
    }
    println!();

    println!("{:?}", s.chars().nth(1));    // Some('é'): O(n), not O(1)
    println!("{}", &s[0..1]);              // "h": byte range; must fall on char boundaries
    // &s[0..2] would panic: byte 2 is inside 'é'
    println!("{:?}", s.get(0..2));         // None: the non-panicking version

    let reversed: String = s.chars().rev().collect();
    println!("{reversed}");
}
```

> For user-perceived characters (grapheme clusters such as `👨‍👩‍👧` or `é` written as two code points), use the `unicode-segmentation` crate.

### Searching, splitting, parsing

```rust
fn main() {
    let s = "key=value; other=thing; flag";

    println!("{}", s.contains("value"));
    println!("{}", s.starts_with("key"));
    println!("{:?}", s.find('='));                     // Some(3): byte index
    println!("{:?}", s.split_once('='));               // Some(("key", "value; other=thing; flag"))
    println!("{:?}", s.strip_prefix("key="));

    let pairs: Vec<(&str, &str)> = s
        .split(';')
        .map(str::trim)
        .filter_map(|kv| kv.split_once('='))
        .collect();
    println!("{pairs:?}");

    let lines = "one\ntwo\r\nthree";
    println!("{:?}", lines.lines().collect::<Vec<_>>());
    println!("{:?}", "a,b,,c".split(',').collect::<Vec<_>>());         // keeps the empty item
    println!("{:?}", "  a  b ".split_whitespace().collect::<Vec<_>>());
    println!("{:?}", "1-2-3".rsplitn(2, '-').collect::<Vec<_>>());     // ["3", "1-2"]

    // Parsing
    let n: i32 = "42".parse().unwrap();
    let f = "3.5".parse::<f64>().unwrap();
    let bad = "abc".parse::<u8>();
    println!("{n} {f} {bad:?}");

    let nums: Result<Vec<i32>, _> = "1 2 3".split(' ').map(str::parse::<i32>).collect();
    println!("{nums:?}");
}
```

### Literals

```rust
fn main() {
    let escaped = "tab\there, quote \", newline\\n, unicode \u{1F980}";
    let raw = r"C:\path\no\escapes";
    let raw_quotes = r#"she said "hi""#;
    let bytes: &[u8; 3] = b"abc";
    let c_string: &std::ffi::CStr = c"nul-terminated";
    let multi = "line one \
                 continues here";            // backslash joins lines, eats indentation
    println!("{escaped}\n{raw}\n{raw_quotes}\n{bytes:?}\n{c_string:?}\n{multi}");
}
```

---

## 15. Error Handling

Rust splits errors into two categories:

| | Mechanism | Use for |
|---|---|---|
| **Unrecoverable** | `panic!` | Bugs, broken invariants, "this cannot happen" |
| **Recoverable** | `Result<T, E>` | Anything a caller might reasonably handle: I/O, parsing, network |

### `panic!`

```rust
fn main() {
    let v = vec![1, 2, 3];

    // All of these panic:
    // panic!("something went badly wrong");
    // v[99];
    // None::<i32>.unwrap();
    // unreachable!("the state machine never reaches here");
    // todo!("implement later");
    // assert!(v.len() > 5, "vector too short: {}", v.len());

    assert_eq!(v.len(), 3);
    debug_assert!(v[0] == 1);     // checked only in debug builds
}
```

Set `RUST_BACKTRACE=1` to print a backtrace when a panic occurs.

### `Result<T, E>`

```rust
use std::fs;
use std::io;
use std::num::ParseIntError;

fn parse_number(s: &str) -> Result<i32, ParseIntError> {
    s.trim().parse::<i32>()
}

fn main() {
    // match
    match parse_number("42") {
        Ok(n) => println!("number {n}"),
        Err(e) => println!("error: {e}"),
    }

    // Matching on the kind of error
    match fs::read_to_string("missing.txt") {
        Ok(text) => println!("{text}"),
        Err(e) if e.kind() == io::ErrorKind::NotFound => println!("no such file"),
        Err(e) => println!("other error: {e}"),
    }

    // Combinators
    let doubled = parse_number("21").map(|n| n * 2);                 // Ok(42)
    let fallback = parse_number("x").unwrap_or(0);                   // 0
    let described = parse_number("x").map_err(|e| format!("bad input: {e}"));
    let as_option = parse_number("7").ok();                          // Some(7)
    println!("{doubled:?} {fallback} {described:?} {as_option:?}");

    // unwrap / expect: panic on Err. Fine in tests, prototypes, and
    // when failure is a bug.
    let n = parse_number("5").expect("hard-coded literal is a valid number");
    println!("{n}");
}
```

### The `?` operator

`?` unwraps an `Ok`, or returns the `Err` from the current function, converting it with `From` if the types differ.

```rust
use std::fs::File;
use std::io::{self, BufRead, BufReader};

fn first_line(path: &str) -> Result<String, io::Error> {
    let file = File::open(path)?;                 // return early on error
    let mut line = String::new();
    BufReader::new(file).read_line(&mut line)?;
    Ok(line.trim_end().to_string())
}

// `?` works on Option too.
fn last_char_of_first_word(s: &str) -> Option<char> {
    s.split_whitespace().next()?.chars().last()
}

fn main() {
    match first_line("/etc/hostname") {
        Ok(l) => println!("{l}"),
        Err(e) => println!("failed: {e}"),
    }
    println!("{:?}", last_char_of_first_word("hello world"));
}
```

### Custom error types

A library should expose a precise error enum that implements `std::error::Error`.

```rust
use std::fmt;
use std::num::ParseIntError;

#[derive(Debug)]
enum ConfigError {
    Missing(String),
    Invalid { key: String, source: ParseIntError },
    OutOfRange { key: String, value: i64 },
}

impl fmt::Display for ConfigError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ConfigError::Missing(k) => write!(f, "missing key `{k}`"),
            ConfigError::Invalid { key, .. } => write!(f, "key `{key}` is not a number"),
            ConfigError::OutOfRange { key, value } => {
                write!(f, "key `{key}` out of range: {value}")
            }
        }
    }
}

impl std::error::Error for ConfigError {
    // Expose the underlying cause so callers can walk the error chain.
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        match self {
            ConfigError::Invalid { source, .. } => Some(source),
            _ => None,
        }
    }
}

fn read_port(raw: Option<&str>) -> Result<u16, ConfigError> {
    let raw = raw.ok_or_else(|| ConfigError::Missing("port".into()))?;
    let value: i64 = raw
        .parse()
        .map_err(|source| ConfigError::Invalid { key: "port".into(), source })?;
    u16::try_from(value).map_err(|_| ConfigError::OutOfRange { key: "port".into(), value })
}

fn main() {
    for input in [Some("8080"), Some("abc"), Some("99999"), None] {
        match read_port(input) {
            Ok(p) => println!("port {p}"),
            Err(e) => println!("error: {e}"),
        }
    }
}
```

### `From` makes `?` convert errors automatically

```rust
use std::{fmt, fs, io, num::ParseIntError};

#[derive(Debug)]
enum AppError {
    Io(io::Error),
    Parse(ParseIntError),
}

impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            AppError::Io(e) => write!(f, "I/O error: {e}"),
            AppError::Parse(e) => write!(f, "parse error: {e}"),
        }
    }
}

impl std::error::Error for AppError {}

impl From<io::Error> for AppError {
    fn from(e: io::Error) -> Self { AppError::Io(e) }
}

impl From<ParseIntError> for AppError {
    fn from(e: ParseIntError) -> Self { AppError::Parse(e) }
}

fn read_count(path: &str) -> Result<u32, AppError> {
    let text = fs::read_to_string(path)?;   // io::Error -> AppError via From
    let n = text.trim().parse::<u32>()?;    // ParseIntError -> AppError via From
    Ok(n)
}

fn main() {
    if let Err(e) = read_count("count.txt") {
        println!("{e}");
    }
}
```

### `Box<dyn Error>` and returning errors from `main`

```rust
use std::error::Error;

fn run() -> Result<(), Box<dyn Error>> {
    let n: i32 = "12".parse()?;          // any error type converts into Box<dyn Error>
    let text = std::fs::read_to_string("Cargo.toml").unwrap_or_default();
    println!("{n} {}", text.len());
    if n > 100 {
        return Err("number too large".into());   // &str converts too
    }
    Ok(())
}

// If main returns Err, the process prints the error's Debug output and exits with code 1.
fn main() -> Result<(), Box<dyn Error>> {
    run()?;
    Ok(())
}
```

### The ecosystem standard: `thiserror` and `anyhow`

- **`thiserror`** for *libraries*: derives `Display`, `Error`, and `From` for your error enum.
- **`anyhow`** for *applications*: one catch-all error type with context and backtraces.

```rust
// Cargo.toml:  thiserror = "2"   anyhow = "1"
use anyhow::{bail, Context, Result};
use thiserror::Error;

#[derive(Debug, Error)]
pub enum StoreError {
    #[error("item `{0}` not found")]
    NotFound(String),
    #[error("invalid quantity {qty} for `{name}`")]
    InvalidQuantity { name: String, qty: i64 },
    #[error("storage failure")]
    Io(#[from] std::io::Error),          // generates From<io::Error>
}

fn lookup(name: &str) -> Result<u32, StoreError> {
    match name {
        "apple" => Ok(3),
        other => Err(StoreError::NotFound(other.to_string())),
    }
}

fn load_config(path: &str) -> Result<String> {
    let text = std::fs::read_to_string(path)
        .with_context(|| format!("failed to read config at {path}"))?;
    if text.is_empty() {
        bail!("config file {path} is empty");
    }
    Ok(text)
}

fn main() -> Result<()> {
    println!("{:?}", lookup("apple"));
    println!("{}", lookup("pear").unwrap_err());
    if let Err(e) = load_config("/nonexistent.toml") {
        println!("{e:#}");               // prints the whole context chain
    }
    Ok(())
}
```

### Guidelines

- Return `Result` for anything the caller could handle; `panic!` only for bugs.
- Prefer `expect("why this cannot fail")` over a bare `unwrap()`.
- Add context as errors travel up (`.context(..)`, `map_err`).
- Libraries: specific error enums. Applications: `anyhow::Result` or `Box<dyn Error>`.
- Collecting an iterator of `Result`s into `Result<Vec<_>, _>` stops at the first error.

---

## 16. Files, I/O, and the Operating System

Everything in this section is in the standard library; no crates are needed.

| Module | What it gives you |
|---|---|
| `std::io` | `Read`, `Write`, `BufRead`, `Seek`; stdin, stdout, stderr; buffering; `io::Error` |
| `std::fs` | Files and directories |
| `std::path` | `Path` and `PathBuf` |
| `std::env` | Command-line arguments, environment variables, current directory |
| `std::process` | Running other programs; exit codes |
| `std::net` | Blocking TCP and UDP sockets |
| `std::time` | `Instant`, `Duration`, `SystemTime` |

Almost every I/O function returns `io::Result<T>`, an alias for `Result<T, io::Error>`, so I/O code leans heavily on `?`.

### Reading from standard input

```rust
use std::io::{self, BufRead, Read, Write};

fn main() -> io::Result<()> {
    // Prompt and read one line
    print!("Your name: ");
    io::stdout().flush()?;                            // print! does not flush by itself

    let mut name = String::new();
    let bytes = io::stdin().read_line(&mut name)?;    // keeps the trailing newline; 0 means end of input
    let name = name.trim();
    if bytes == 0 || name.is_empty() {
        println!("(no name given)");
    } else {
        println!("Hello, {name}!");
    }

    // Read numbers, one per line, until end of input (Ctrl+D, or Ctrl+Z on Windows)
    let mut total = 0i64;
    for line in io::stdin().lock().lines() {
        let line = line?;
        let text = line.trim();
        if text.is_empty() {
            continue;
        }
        match text.parse::<i64>() {
            Ok(n) => total += n,
            Err(e) => eprintln!("skipping {text:?}: {e}"),
        }
    }
    println!("total = {total}");

    // Or read everything that is left in one go
    let mut rest = String::new();
    io::stdin().read_to_string(&mut rest)?;
    println!("{} bytes left", rest.len());
    Ok(())
}
```

### Arguments, environment variables, and exit codes

```rust
use std::env;
use std::process::ExitCode;

fn main() -> ExitCode {
    let args: Vec<String> = env::args().collect();    // args[0] is the program itself
    println!("program: {}", args[0]);

    // Hand-rolled parsing is fine for tiny tools; use clap for anything bigger
    let mut verbose = false;
    let mut files = Vec::new();
    for arg in env::args().skip(1) {
        match arg.as_str() {
            "-v" | "--verbose" => verbose = true,
            "-h" | "--help" => {
                println!("usage: tool [-v] FILE...");
                return ExitCode::SUCCESS;
            }
            other if other.starts_with('-') => {
                eprintln!("unknown option: {other}");
                return ExitCode::from(2);
            }
            file => files.push(file.to_string()),
        }
    }
    println!("verbose = {verbose}, files = {files:?}");

    // Environment variables
    match env::var("HOME") {
        Ok(home) => println!("HOME = {home}"),
        Err(_) => println!("HOME is not set"),
    }
    let editor = env::var("EDITOR").unwrap_or_else(|_| "vi".to_string());
    let debug = env::var_os("APP_DEBUG").is_some();
    println!("{editor} {debug} ({} variables set)", env::vars().count());

    // Where am I?
    println!("cwd:  {:?}", env::current_dir());
    println!("exe:  {:?}", env::current_exe().ok());
    println!("temp: {}", env::temp_dir().display());
    println!("{} / {}", env::consts::OS, env::consts::ARCH);

    // 0 = success. `std::process::exit(code)` also works, but skips destructors.
    ExitCode::SUCCESS
}
```

### Files

```rust
use std::fs::{self, File, OpenOptions};
use std::io::{self, BufRead, BufReader, BufWriter, Read, Seek, SeekFrom, Write};

fn main() -> io::Result<()> {
    let dir = std::env::temp_dir().join("rust_guide_files");
    fs::create_dir_all(&dir)?;
    let path = dir.join("notes.txt");

    // Whole-file helpers: the simplest way for small files
    fs::write(&path, "first line\nsecond line\n")?;         // creates or truncates
    let text: String = fs::read_to_string(&path)?;
    let bytes: Vec<u8> = fs::read(&path)?;
    println!("{} lines, {} bytes", text.lines().count(), bytes.len());

    // Append
    let mut file = OpenOptions::new().append(true).create(true).open(&path)?;
    writeln!(file, "third line")?;
    drop(file);                                             // files close when dropped

    // Line by line: constant memory, even for huge files
    let reader = BufReader::new(File::open(&path)?);
    for (number, line) in reader.lines().enumerate() {
        println!("{:>3}: {}", number + 1, line?);
    }

    // Buffered writing: many small writes become few system calls
    let csv = dir.join("squares.csv");
    let mut out = BufWriter::new(File::create(&csv)?);
    writeln!(out, "n,square")?;
    for n in 1..=5 {
        writeln!(out, "{n},{}", n * n)?;
    }
    out.flush()?;                                           // report errors; a plain drop would hide them

    // Binary data and random access
    let bin = dir.join("data.bin");
    let mut f = OpenOptions::new().read(true).write(true).create(true).truncate(true).open(&bin)?;
    f.write_all(&42u32.to_le_bytes())?;
    f.write_all(&7u32.to_le_bytes())?;
    f.seek(SeekFrom::Start(4))?;                            // jump to the second value
    let mut buf = [0u8; 4];
    f.read_exact(&mut buf)?;
    println!("second value = {}", u32::from_le_bytes(buf));

    // Metadata and file operations
    let meta = fs::metadata(&csv)?;
    println!("{} bytes, is_file = {}, read-only = {}", meta.len(), meta.is_file(), meta.permissions().readonly());
    fs::copy(&csv, dir.join("copy.csv"))?;
    fs::rename(dir.join("copy.csv"), dir.join("renamed.csv"))?;
    fs::remove_file(dir.join("renamed.csv"))?;

    // Tell "not found" apart from other failures
    match fs::read_to_string(dir.join("missing.txt")) {
        Ok(_) => {}
        Err(e) if e.kind() == io::ErrorKind::NotFound => println!("no such file"),
        Err(e) => return Err(e),
    }

    fs::remove_dir_all(&dir)?;
    Ok(())
}
```

`OpenOptions` flags: `read`, `write`, `append`, `create` (create if missing), `create_new` (fail if it exists), `truncate` (empty it first).

### Paths and directories

```rust
use std::fs;
use std::io;
use std::path::{Path, PathBuf};

// Collect all files under `dir`, recursively
fn walk(dir: &Path, out: &mut Vec<PathBuf>) -> io::Result<()> {
    for entry in fs::read_dir(dir)? {
        let entry = entry?;
        let path = entry.path();
        if entry.file_type()?.is_dir() {
            walk(&path, out)?;
        } else {
            out.push(path);
        }
    }
    Ok(())
}

fn main() -> io::Result<()> {
    // Path is to PathBuf what str is to String: a borrowed view vs. an owned buffer
    let path = Path::new("/home/ferris/app/src/main.rs");
    println!("{:?}", path.file_name());      // Some("main.rs")
    println!("{:?}", path.file_stem());      // Some("main")
    println!("{:?}", path.extension());      // Some("rs")
    println!("{:?}", path.parent());         // Some("/home/ferris/app/src")
    println!("{} {}", path.is_absolute(), path.starts_with("/home"));

    // Build paths with join / push; never by gluing strings with "/"
    let mut exe = PathBuf::from("target");
    exe.push("release");
    exe.push("app");
    exe.set_extension("exe");
    println!("{}", exe.display());           // display(): paths are not guaranteed to be UTF-8

    let cfg = Path::new("config").join("app").with_extension("toml");
    println!("{} {:?}", cfg.display(), cfg.to_str());

    // Directories
    let root = std::env::temp_dir().join("rust_guide_dirs");
    fs::create_dir_all(root.join("a").join("b"))?;          // like `mkdir -p`
    fs::write(root.join("top.txt"), "x")?;
    fs::write(root.join("a").join("one.rs"), "x")?;
    fs::write(root.join("a").join("b").join("two.rs"), "x")?;

    let mut files = Vec::new();
    walk(&root, &mut files)?;
    files.sort();
    for file in &files {
        println!("{}", file.strip_prefix(&root).unwrap().display());
    }
    let rust_files = files.iter().filter(|f| f.extension().is_some_and(|e| e == "rs")).count();
    println!("{rust_files} .rs files");
    println!("{} {}", root.exists(), root.join("nope").exists());
    println!("{}", fs::canonicalize(&root)?.is_absolute());  // resolve symlinks and `..`

    fs::remove_dir_all(&root)?;
    Ok(())
}
```

For serious directory traversal (symlinks, ignore files, parallelism) use the `walkdir` or `ignore` crates.

### The `Read` and `Write` traits

Write your functions against the traits, not against `File`, and they work with files, sockets, stdin, in-memory buffers, and compressed streams alike. This also makes them trivial to test.

```rust
use std::io::{self, BufRead, BufReader, Cursor, Read, Write};

// Accepts a File, stdin, a TcpStream, a byte slice...
fn count_words(reader: impl Read) -> io::Result<usize> {
    let mut words = 0;
    for line in BufReader::new(reader).lines() {
        words += line?.split_whitespace().count();
    }
    Ok(words)
}

// Accepts a File, stdout, a TcpStream, a Vec<u8>...
fn write_report(mut out: impl Write, items: &[(&str, u32)]) -> io::Result<()> {
    for (name, quantity) in items {
        writeln!(out, "{name:<10}{quantity:>5}")?;
    }
    out.flush()
}

fn main() -> io::Result<()> {
    println!("{}", count_words("one two three".as_bytes())?);          // &[u8] implements Read
    println!("{}", count_words(Cursor::new(b"four five".to_vec()))?);

    let items = [("apples", 3), ("pears", 12)];
    write_report(io::stdout().lock(), &items)?;       // to the terminal
    let mut buffer: Vec<u8> = Vec::new();
    write_report(&mut buffer, &items)?;               // into memory: Vec<u8> implements Write
    println!("{} bytes captured", buffer.len());

    // Copy any reader into any writer
    let mut sink = Vec::new();
    let copied = io::copy(&mut "streamed data".as_bytes(), &mut sink)?;
    println!("{copied} bytes: {}", String::from_utf8_lossy(&sink));

    // Read in fixed-size chunks
    let mut reader = Cursor::new(vec![1u8; 10]);
    let mut chunk = [0u8; 4];
    loop {
        let n = reader.read(&mut chunk)?;             // may return fewer bytes than asked for
        if n == 0 {
            break;                                    // 0 = end of stream
        }
        print!("{n} ");
    }
    println!();
    Ok(())
}
```

| Trait | Key methods | Notes |
|---|---|---|
| `Read` | `read`, `read_exact`, `read_to_end`, `read_to_string` | Raw byte source |
| `BufRead` | `read_line`, `lines`, `split`, `read_until` | A `Read` with a buffer; wrap with `BufReader` |
| `Write` | `write_all`, `flush`, and the `write!` / `writeln!` macros | Wrap with `BufWriter` for many small writes |
| `Seek` | `seek`, `rewind`, `stream_position` | Random access |

### Running other programs

```rust
use std::io::Write;
use std::process::{Command, Stdio};

fn main() -> std::io::Result<()> {
    // Run a program and capture its output
    let output = Command::new("rustc").arg("--version").output()?;
    println!("success = {}", output.status.success());
    println!("{}", String::from_utf8_lossy(&output.stdout).trim());

    // Run with inherited stdout, silence stderr, and inspect the exit code
    let status = Command::new("ls").args(["-l", "/nonexistent"]).stderr(Stdio::null()).status()?;
    println!("exit code: {:?}", status.code());

    // Set environment variables and the working directory
    let out = Command::new("sh")
        .arg("-c")
        .arg("echo \"$GREETING from $(pwd)\"")
        .env("GREETING", "hello")
        .current_dir("/tmp")
        .output()?;
    print!("{}", String::from_utf8_lossy(&out.stdout));

    // Pipe data into the child's stdin and read its stdout
    let mut child = Command::new("sort").stdin(Stdio::piped()).stdout(Stdio::piped()).spawn()?;
    child
        .stdin
        .take()
        .expect("stdin was piped")
        .write_all(b"pear\napple\nfig\n")?;           // the handle is dropped here, which closes the pipe
    let sorted = child.wait_with_output()?;
    println!("{:?}", String::from_utf8_lossy(&sorted.stdout).lines().collect::<Vec<_>>());

    // A missing program is an ordinary Err
    if let Err(e) = Command::new("definitely-not-installed").status() {
        println!("could not start: {e}");
    }
    Ok(())
}
```

Arguments are passed to the program directly, not through a shell, so there is no quoting to get wrong and no shell injection. (The example uses Unix commands; on Windows, substitute `cmd /C ...`.)

### Networking

The standard library has blocking sockets: fine for clients, tools, and small servers with a thread per connection. For many concurrent connections use async ([section 32](#32-async--await)).

```rust
use std::io::{BufRead, BufReader, Write};
use std::net::{Shutdown, TcpListener, TcpStream, UdpSocket};
use std::thread;
use std::time::Duration;

fn main() -> std::io::Result<()> {
    // Port 0 asks the operating system for any free port
    let listener = TcpListener::bind("127.0.0.1:0")?;
    let addr = listener.local_addr()?;

    // Server: answer every line in upper case.
    // A real server loops over `listener.incoming()` and spawns a thread per connection.
    let server = thread::spawn(move || -> std::io::Result<()> {
        let (stream, peer) = listener.accept()?;
        println!("server: connection from {}", peer.ip());
        let mut writer = stream.try_clone()?;         // a second handle to the same socket
        for line in BufReader::new(stream).lines() {
            writeln!(writer, "{}", line?.to_uppercase())?;
        }
        Ok(())                                        // the client closed its side
    });

    // Client
    let mut stream = TcpStream::connect(addr)?;
    stream.set_read_timeout(Some(Duration::from_secs(2)))?;
    stream.write_all(b"hello\nworld\n")?;
    stream.shutdown(Shutdown::Write)?;                // signal "no more data"
    for line in BufReader::new(stream).lines() {
        println!("client: {}", line?);
    }
    server.join().expect("server thread panicked")?;

    // UDP: connectionless datagrams
    let a = UdpSocket::bind("127.0.0.1:0")?;
    let b = UdpSocket::bind("127.0.0.1:0")?;
    a.send_to(b"ping", b.local_addr()?)?;
    let mut buf = [0u8; 16];
    let (len, from) = b.recv_from(&mut buf)?;
    println!("udp: {:?}, from a = {}", std::str::from_utf8(&buf[..len]), from == a.local_addr()?);
    Ok(())
}
```

### Time

```rust
use std::thread;
use std::time::{Duration, Instant, SystemTime, UNIX_EPOCH};

fn main() {
    // Instant: a monotonic clock, for measuring elapsed time
    let start = Instant::now();
    thread::sleep(Duration::from_millis(20));
    let elapsed = start.elapsed();
    println!("{elapsed:?} = {} ms = {:.3} s", elapsed.as_millis(), elapsed.as_secs_f64());

    // Duration arithmetic
    let d = Duration::from_secs(90) + Duration::from_millis(500);
    println!("{d:?}: {} min, {} s, {} ms", d.as_secs() / 60, d.as_secs() % 60, d.subsec_millis());
    println!("{:?}", Duration::from_secs(1).checked_sub(Duration::from_secs(2)));   // None

    // Deadlines
    let deadline = Instant::now() + Duration::from_millis(5);
    let mut spins = 0u64;
    while Instant::now() < deadline {
        spins += 1;
    }
    println!("spun {} times", if spins > 0 { "many" } else { "zero" });

    // SystemTime: the wall clock (it can jump); for timestamps
    let unix = SystemTime::now().duration_since(UNIX_EPOCH).expect("clock is before 1970");
    println!("unix time: {} s", unix.as_secs());
}
```

The standard library has no calendar (dates, time zones, formatting). For that use `chrono` or `jiff` ([section 49](#49-common-libraries-by-example)).

### Putting it together: a small `wc`

A complete command-line tool: it counts lines, words, and bytes in the files given as arguments, or in standard input when there are none.

```rust
use std::env;
use std::fs::File;
use std::io::{self, BufRead, BufReader};
use std::process::ExitCode;

#[derive(Debug, Default, Clone, Copy)]
struct Counts {
    lines: usize,
    words: usize,
    bytes: usize,
}

impl Counts {
    fn add(&mut self, other: Counts) {
        self.lines += other.lines;
        self.words += other.words;
        self.bytes += other.bytes;
    }

    fn print(&self, label: &str) {
        println!("{:>8}{:>8}{:>8} {label}", self.lines, self.words, self.bytes);
    }
}

// Generic over the source, so files and stdin share one code path
fn count(mut reader: impl BufRead) -> io::Result<Counts> {
    let mut counts = Counts::default();
    let mut line = String::new();
    loop {
        line.clear();                              // reuse one buffer for every line
        let bytes = reader.read_line(&mut line)?;
        if bytes == 0 {
            return Ok(counts);
        }
        counts.lines += 1;
        counts.words += line.split_whitespace().count();
        counts.bytes += bytes;
    }
}

fn main() -> ExitCode {
    let files: Vec<String> = env::args().skip(1).collect();
    let mut failed = false;

    if files.is_empty() {
        match count(io::stdin().lock()) {
            Ok(counts) => counts.print(""),
            Err(e) => {
                eprintln!("wc: {e}");
                failed = true;
            }
        }
    }

    let mut total = Counts::default();
    for name in &files {
        match File::open(name).map(BufReader::new).and_then(count) {
            Ok(counts) => {
                counts.print(name);
                total.add(counts);
            }
            Err(e) => {
                eprintln!("wc: {name}: {e}");          // report and carry on with the next file
                failed = true;
            }
        }
    }
    if files.len() > 1 {
        total.print("total");
    }

    if failed { ExitCode::FAILURE } else { ExitCode::SUCCESS }
}
```

It shows the usual shape of a Rust command-line program: parse arguments, do the work in functions that return `Result`, print errors to stderr, and report success or failure through the exit code.

---

# Part II — Abstraction and Tooling

## 17. Generics

Generics let one definition work for many types. The compiler **monomorphizes** them: it generates a specialized copy for each concrete type used, so generic code runs as fast as hand-written code.

### Generic functions

```rust
// T must support comparison (PartialOrd) and be copyable out of the slice (Copy).
fn largest<T: PartialOrd + Copy>(items: &[T]) -> T {
    let mut max = items[0];
    for &item in items {
        if item > max {
            max = item;
        }
    }
    max
}

fn swap_pair<A, B>(pair: (A, B)) -> (B, A) {
    (pair.1, pair.0)
}

fn main() {
    println!("{}", largest(&[3, 7, 2]));
    println!("{}", largest(&[1.5, 0.2]));
    println!("{}", largest(&['x', 'b']));
    println!("{:?}", swap_pair(("a", 1)));
}
```

### Generic structs, enums, and methods

```rust
#[derive(Debug, Clone, Copy, PartialEq)]
struct Point<T> {
    x: T,
    y: T,
}

// Methods for every T
impl<T> Point<T> {
    fn new(x: T, y: T) -> Self {
        Self { x, y }
    }

    // A method may introduce its own type parameters.
    fn zip<U>(self, other: Point<U>) -> Point<(T, U)> {
        Point { x: (self.x, other.x), y: (self.y, other.y) }
    }
}

// Methods only for one concrete type
impl Point<f64> {
    fn distance_from_origin(&self) -> f64 {
        (self.x * self.x + self.y * self.y).sqrt()
    }
}

// Methods only when T satisfies a bound
impl<T: std::ops::Add<Output = T> + Copy> Point<T> {
    fn sum(&self) -> T {
        self.x + self.y
    }
}

// The standard library's two most famous generic enums look like this:
#[allow(dead_code)]
enum MyOption<T> { Some(T), None }
#[allow(dead_code)]
enum MyResult<T, E> { Ok(T), Err(E) }

fn main() {
    let p = Point::new(3.0, 4.0);
    let q = Point::new(1, 2);
    println!("{} {} {:?}", p.distance_from_origin(), q.sum(), p.zip(q));
}
```

### `where` clauses

When bounds get long, move them out of the angle brackets:

```rust
use std::collections::HashMap;
use std::fmt::Debug;
use std::hash::Hash;

fn count_items<I, T>(items: I) -> HashMap<T, usize>
where
    I: IntoIterator<Item = T>,
    T: Eq + Hash + Debug,
{
    let mut counts = HashMap::new();
    for item in items {
        *counts.entry(item).or_insert(0) += 1;
    }
    counts
}

fn main() {
    let counts = count_items(vec!["a", "b", "a"]);
    println!("{:?}", counts.get("a"));
}
```

### Default type parameters and the turbofish

```rust
#[derive(Debug)]
struct Wrapper<T = i32> {
    value: T,
}

fn main() {
    let w: Wrapper = Wrapper { value: 5 };          // T defaults to i32
    let s = Wrapper::<&str> { value: "explicit" };  // turbofish on a type

    let v = Vec::<u8>::with_capacity(8);
    let parsed = "7".parse::<u64>().unwrap();
    let collected = (0..3).collect::<Vec<_>>();
    println!("{w:?} {s:?} {} {parsed} {collected:?}", v.capacity());
}
```

---

## 18. Traits

A trait defines shared behavior: a set of methods a type promises to provide. Traits are Rust's version of interfaces, with extra powers.

### Defining and implementing

```rust
trait Summary {
    // Required method
    fn author(&self) -> String;

    // Provided (default) method; implementors may override it
    fn summarize(&self) -> String {
        format!("(Read more from {}...)", self.author())
    }
}

struct Article { title: String, author: String }
struct Post { user: String, text: String }

impl Summary for Article {
    fn author(&self) -> String {
        self.author.clone()
    }
    fn summarize(&self) -> String {
        format!("{}, by {}", self.title, self.author)
    }
}

impl Summary for Post {
    fn author(&self) -> String {
        format!("@{}", self.user)
    }
    // uses the default `summarize`
}

fn main() {
    let a = Article { title: "Ownership".into(), author: "Ann".into() };
    let p = Post { user: "ferris".into(), text: "hello".into() };
    println!("{}\n{} [{}]", a.summarize(), p.summarize(), p.text);
}
```

### Traits as parameters and return types

```rust
use std::fmt::{Debug, Display};

// 1. `impl Trait` in argument position: concise
fn notify(item: &impl Display) {
    println!("Breaking: {item}");
}

// 2. Trait bound syntax: required when two parameters must be the same type
fn same_type<T: Display>(a: &T, b: &T) {
    println!("{a} / {b}");
}

// 3. Several bounds with `+`
fn show<T: Display + Debug>(x: T) {
    println!("{x} {x:?}");
}

// 4. `impl Trait` in return position: "some concrete type implementing this"
fn evens(limit: u32) -> impl Iterator<Item = u32> {
    (0..limit).filter(|n| n % 2 == 0)
}

fn main() {
    notify(&"news");
    same_type(&1, &2);
    show("hi");
    println!("{:?}", evens(10).collect::<Vec<_>>());
}
```

> A function returning `impl Trait` must return **one** concrete type on every path. To return different types, use a trait object (`Box<dyn Trait>`, [section 33](#33-trait-objects-and-dynamic-dispatch)) or an enum.

### Implementing standard traits

```rust
use std::fmt;
use std::ops::{Add, AddAssign, Index, Mul, Neg};
use std::str::FromStr;

#[derive(Debug, Clone, Copy, PartialEq, Default)]
struct Vec2 {
    x: f64,
    y: f64,
}

// Display: user-facing formatting; gives you `.to_string()` for free
impl fmt::Display for Vec2 {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "({}, {})", self.x, self.y)
    }
}

// Operator overloading
impl Add for Vec2 {
    type Output = Vec2;
    fn add(self, rhs: Vec2) -> Vec2 {
        Vec2 { x: self.x + rhs.x, y: self.y + rhs.y }
    }
}

impl AddAssign for Vec2 {
    fn add_assign(&mut self, rhs: Vec2) {
        self.x += rhs.x;
        self.y += rhs.y;
    }
}

impl Mul<f64> for Vec2 {            // Vec2 * f64
    type Output = Vec2;
    fn mul(self, k: f64) -> Vec2 {
        Vec2 { x: self.x * k, y: self.y * k }
    }
}

impl Neg for Vec2 {
    type Output = Vec2;
    fn neg(self) -> Vec2 {
        Vec2 { x: -self.x, y: -self.y }
    }
}

impl Index<usize> for Vec2 {        // v[0], v[1]
    type Output = f64;
    fn index(&self, i: usize) -> &f64 {
        match i {
            0 => &self.x,
            1 => &self.y,
            _ => panic!("index out of range"),
        }
    }
}

// From / Into: infallible conversions. Implement From; Into comes for free.
impl From<(f64, f64)> for Vec2 {
    fn from((x, y): (f64, f64)) -> Self {
        Vec2 { x, y }
    }
}

// FromStr: powers `"1,2".parse::<Vec2>()`
impl FromStr for Vec2 {
    type Err = String;
    fn from_str(s: &str) -> Result<Self, Self::Err> {
        let (x, y) = s.split_once(',').ok_or("expected `x,y`")?;
        Ok(Vec2 {
            x: x.trim().parse().map_err(|e| format!("bad x: {e}"))?,
            y: y.trim().parse().map_err(|e| format!("bad y: {e}"))?,
        })
    }
}

fn main() {
    let a = Vec2 { x: 1.0, y: 2.0 };
    let b: Vec2 = (3.0, 4.0).into();
    let mut c = a + b * 2.0;
    c += -a;
    let parsed: Vec2 = "5, 6".parse().unwrap();
    println!("{c} {} {parsed} {}", c[0], Vec2::default());
}
```

### The standard traits worth knowing

| Trait | Purpose |
|---|---|
| `Debug`, `Display` | Formatting with `{:?}` and `{}` |
| `Clone`, `Copy` | Explicit and implicit duplication |
| `PartialEq`, `Eq`, `PartialOrd`, `Ord` | Equality and ordering |
| `Hash` | Hashing for map keys |
| `Default` | A default value |
| `From`, `Into`, `TryFrom`, `TryInto` | Conversions |
| `AsRef`, `AsMut`, `Borrow` | Cheap reference conversions |
| `FromStr`, `ToString` | String conversions |
| `Iterator`, `IntoIterator`, `FromIterator`, `Extend` | Iteration |
| `Deref`, `DerefMut` | Smart pointer dereferencing |
| `Drop` | Custom cleanup |
| `Fn`, `FnMut`, `FnOnce` | Callables |
| `Add`, `Sub`, `Mul`, `Index`, `Neg`, `Not`, ... | Operator overloading (`std::ops`) |
| `Send`, `Sync` | Thread-safety markers |
| `Sized`, `Unpin` | Auto traits describing layout and pinning |
| `Error` | Error types |
| `Read`, `Write`, `BufRead`, `Seek` | I/O |

### Ordering: `PartialOrd` and `Ord`

```rust
use std::cmp::Ordering;

#[derive(Debug, PartialEq, Eq)]
struct Version {
    major: u32,
    minor: u32,
    label: String,     // not part of the ordering
}

impl Ord for Version {
    fn cmp(&self, other: &Self) -> Ordering {
        self.major
            .cmp(&other.major)
            .then_with(|| self.minor.cmp(&other.minor))
    }
}

impl PartialOrd for Version {
    fn partial_cmp(&self, other: &Self) -> Option<Ordering> {
        Some(self.cmp(other))
    }
}

fn main() {
    let mut versions = vec![
        Version { major: 1, minor: 10, label: "b".into() },
        Version { major: 1, minor: 2, label: "a".into() },
        Version { major: 0, minor: 9, label: "c".into() },
    ];
    versions.sort();
    let order: Vec<_> = versions.iter().map(|v| format!("{}.{}", v.major, v.minor)).collect();
    println!("{order:?}  max label: {}", versions.iter().max().unwrap().label);

    // Floats are only PartialOrd because of NaN. Use total_cmp to sort them.
    let mut fs: Vec<f64> = vec![2.5, -1.0, 9.75];
    fs.sort_by(|a, b| a.total_cmp(b));
    println!("{fs:?}");
}
```

### Supertraits

A trait can require another trait:

```rust
use std::fmt::Display;

trait Labeled: Display {
    fn label(&self) -> String {
        format!("[{}]", self)      // can use Display because it is a supertrait
    }
}

struct Tag(&'static str);

impl Display for Tag {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "{}", self.0)
    }
}

impl Labeled for Tag {}

fn main() {
    println!("{}", Tag("rust").label());
}
```

### Associated types and constants

```rust
trait Container {
    type Item;                       // chosen by each implementor
    const KIND: &'static str;

    fn get(&self, i: usize) -> Option<&Self::Item>;
    fn first(&self) -> Option<&Self::Item> {
        self.get(0)
    }
}

struct Stack<T> {
    items: Vec<T>,
}

impl<T> Container for Stack<T> {
    type Item = T;
    const KIND: &'static str = "stack";

    fn get(&self, i: usize) -> Option<&T> {
        self.items.get(i)
    }
}

fn describe<C: Container>(c: &C) -> String
where
    C::Item: std::fmt::Debug,
{
    format!("{} starting with {:?}", C::KIND, c.first())
}

fn main() {
    println!("{}", describe(&Stack { items: vec![1, 2, 3] }));
}
```

**Associated type vs. generic parameter:** use an associated type when there is exactly one sensible choice per implementing type (`Iterator::Item`); use a generic parameter when a type can implement the trait many times (`From<T>`).

### Blanket implementations and extension traits

```rust
use std::fmt::Display;

// Extension trait: add methods to types you do not own.
trait Shout {
    fn shout(&self) -> String;
}

// Blanket impl: implement for *every* type that is Display.
impl<T: Display> Shout for T {
    fn shout(&self) -> String {
        self.to_string().to_uppercase() + "!"
    }
}

fn main() {
    println!("{} {} {}", "hello".shout(), 42.shout(), 1.5.shout());
}
```

The standard library does the same: `impl<T: Display> ToString for T` is why everything printable has `.to_string()`.

### `AsRef`, `Into`, and flexible APIs

```rust
use std::path::Path;

// Accepts &str, String, &Path, PathBuf, ...
fn file_len(path: impl AsRef<Path>) -> u64 {
    std::fs::metadata(path.as_ref()).map(|m| m.len()).unwrap_or(0)
}

struct Person {
    name: String,
}

impl Person {
    // Accepts &str or String without forcing callers to write .to_string()
    fn new(name: impl Into<String>) -> Self {
        Person { name: name.into() }
    }
}

fn main() {
    println!("{}", file_len("Cargo.toml"));
    println!("{}", file_len(String::from("/etc/hosts")));
    println!("{} {}", Person::new("Ann").name, Person::new(String::from("Bo")).name);
}
```

---

## 19. Lifetimes

Every reference has a **lifetime**: the region of code for which it is valid. Usually the compiler infers lifetimes. You annotate them only when the relationship between input and output references is ambiguous.

Lifetime annotations **do not change how long anything lives**. They describe relationships so the borrow checker can verify them.

### The problem

```rust
// ❌ does not compile
fn longest(a: &str, b: &str) -> &str {   // ERROR: missing lifetime specifier
    if a.len() > b.len() { a } else { b }
}
```

The compiler cannot tell whether the result borrows from `a` or from `b`.

### The fix

```rust
// "The returned reference is valid as long as BOTH inputs are."
fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() > b.len() { a } else { b }
}

fn main() {
    let s1 = String::from("long string");
    let result;
    {
        let s2 = String::from("short");
        result = longest(&s1, &s2).to_string();   // copy out before s2 dies
    }
    println!("{result}");
}
```

What the annotation forbids:

```rust
// ❌ does not compile
fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() > b.len() { a } else { b }
}

fn main() {
    let s1 = String::from("long string");
    let result;
    {
        let s2 = String::from("short");
        result = longest(&s1, &s2);
    }                          // ERROR: `s2` does not live long enough
    println!("{result}");
}
```

### Lifetime elision rules

You rarely write lifetimes because the compiler applies three rules:

1. Each elided input lifetime becomes its own parameter.
2. If there is exactly one input lifetime, it is assigned to all output lifetimes.
3. If one of the inputs is `&self` or `&mut self`, its lifetime is assigned to all output lifetimes.

```rust
fn first_word(s: &str) -> &str {              // rule 2
    s.split(' ').next().unwrap_or("")
}
// expands to: fn first_word<'a>(s: &'a str) -> &'a str

struct Parser { input: String }

impl Parser {
    fn head(&self, _other: &str) -> &str {    // rule 3: tied to &self
        &self.input[..1]
    }
}

fn main() {
    let p = Parser { input: "abc".into() };
    println!("{} {}", first_word("hello world"), p.head("x"));
}
```

### Structs that hold references

```rust
#[derive(Debug)]
struct Excerpt<'a> {
    part: &'a str,           // the struct cannot outlive the string it borrows
}

impl<'a> Excerpt<'a> {
    fn new(text: &'a str) -> Self {
        Excerpt { part: text.split('.').next().unwrap_or(text) }
    }

    // Returns the *original* lifetime 'a, not the shorter borrow of &self.
    fn part(&self) -> &'a str {
        self.part
    }
}

fn main() {
    let novel = String::from("Call me Ishmael. Some years ago...");
    let part = {
        let e = Excerpt::new(&novel);
        e.part()             // still valid after `e` is gone: it borrows from `novel`
    };
    println!("{part}");
}
```

### Multiple lifetimes and bounds

```rust
// The result borrows only from `text`, so `sep` may be short-lived.
fn before<'t, 's>(text: &'t str, sep: &'s str) -> &'t str {
    text.split(sep).next().unwrap_or(text)
}

// 'long: 'short reads "'long outlives 'short".
fn pick<'short, 'long: 'short>(a: &'long str, _b: &'short str) -> &'short str {
    a                        // a longer lifetime coerces to a shorter one
}

// T: 'a means "any references inside T live at least as long as 'a".
struct Ref<'a, T: 'a>(&'a T);

fn main() {
    let text = String::from("key=value");
    let key = {
        let sep = String::from("=");
        before(&text, &sep)
    };
    println!("{key} {} {}", pick("a", "b"), Ref(&5).0);
}
```

### `'static`

`'static` means "can live for the entire program". Two different uses:

```rust
use std::fmt::Display;

// 1. A reference valid forever: string literals, statics, leaked data.
static BANNER: &str = "v1.0";
fn name() -> &'static str {
    "ferris"
}

// 2. As a bound: `T: 'static` means T contains no *non-static borrows*.
//    Owned types like String and Vec<i32> satisfy it.
fn spawn_printer<T: Display + Send + 'static>(value: T) {
    std::thread::spawn(move || println!("{value}")).join().unwrap();
}

fn main() {
    spawn_printer(String::from("owned data is 'static"));
    println!("{} {BANNER}", name());
}
```

> `T: 'static` does **not** mean "lives forever". It means "*could* live as long as needed because it does not borrow anything temporary".

### The anonymous lifetime `'_`

```rust
struct Wrapper<'a>(&'a str);

impl Wrapper<'_> {                        // "some lifetime, I don't need to name it"
    fn get(&self) -> &str {
        self.0
    }
}

fn wrap(s: &str) -> Wrapper<'_> {         // makes the borrow visible in the signature
    Wrapper(s)
}

fn main() {
    println!("{}", wrap("hi").get());
}
```

---

## 20. Closures

Closures are anonymous functions that can **capture** variables from their environment.

```rust
fn main() {
    let add_one = |x: i32| -> i32 { x + 1 };   // fully annotated
    let double = |x| x * 2;                     // types inferred from first use
    let hello = || println!("hello");           // no parameters

    hello();
    println!("{} {}", add_one(1), double(4));

    let offset = 10;
    let shift = |x| x + offset;                 // captures `offset` from the scope
    println!("{}", shift(5));
}
```

### Capture modes

The compiler captures each variable in the least restrictive way the body needs:

```rust
fn main() {
    // By shared reference (&T): the closure only reads
    let list = vec![1, 2, 3];
    let print = || println!("{list:?}");
    print();
    println!("still usable: {list:?}");

    // By mutable reference (&mut T): the closure modifies
    let mut count = 0;
    let mut bump = || count += 1;
    bump();
    bump();
    println!("{count}");

    // By value (T): the closure moves the variable out
    let name = String::from("ferris");
    let consume = || drop(name);
    consume();
    // consume();            // ❌ this closure can be called only once
    // println!("{name}");   // ❌ name was moved

    // `move` forces capture by value: needed for threads and returned closures
    let data = vec![1, 2, 3];
    let handle = std::thread::spawn(move || data.iter().sum::<i32>());
    println!("{}", handle.join().unwrap());
}
```

### `Fn`, `FnMut`, `FnOnce`

Every closure implements one or more of these traits depending on what it does with its captures:

| Trait | Can be called | The closure... | Receiver |
|---|---|---|---|
| `FnOnce` | Once | may move captured values out | `self` |
| `FnMut` | Many times | may mutate captured values | `&mut self` |
| `Fn` | Many times, even concurrently | only reads captured values | `&self` |

`Fn` implies `FnMut`, which implies `FnOnce`. Ask for the weakest bound you need.

```rust
fn call_once<F: FnOnce() -> String>(f: F) -> String {
    f()
}

fn call_twice<F: FnMut()>(mut f: F) {
    f();
    f();
}

fn apply<F: Fn(i32) -> i32>(f: F, x: i32) -> i32 {
    f(f(x))
}

fn main() {
    let s = String::from("moved out");
    println!("{}", call_once(move || s));

    let mut total = 0;
    call_twice(|| total += 5);
    println!("{total}");

    println!("{}", apply(|x| x * 3, 2));
}
```

### Returning and storing closures

```rust
// Return a closure: `impl Fn`, with `move` so it owns its captures.
fn make_adder(n: i32) -> impl Fn(i32) -> i32 {
    move |x| x + n
}

// Different closures have different types, so a collection needs trait objects.
fn make_ops() -> Vec<(&'static str, Box<dyn Fn(f64, f64) -> f64>)> {
    vec![
        ("add", Box::new(|a, b| a + b)),
        ("mul", Box::new(|a, b| a * b)),
        ("pow", Box::new(f64::powf)),        // plain functions work too
    ]
}

// Store a closure in a struct with a generic parameter.
struct Cache<F: Fn(u64) -> u64> {
    compute: F,
    value: Option<u64>,
}

impl<F: Fn(u64) -> u64> Cache<F> {
    fn new(compute: F) -> Self {
        Cache { compute, value: None }
    }

    fn get(&mut self, arg: u64) -> u64 {
        *self.value.get_or_insert_with(|| (self.compute)(arg))
    }
}

fn main() {
    let add5 = make_adder(5);
    println!("{}", add5(10));

    for (name, op) in make_ops() {
        println!("{name}: {}", op(2.0, 3.0));
    }

    let mut cache = Cache::new(|x| {
        println!("computing...");
        x * x
    });
    println!("{} {}", cache.get(4), cache.get(4));   // "computing..." printed once
}
```

---

## 21. Iterators

An iterator produces a sequence of values, lazily. The whole abstraction is one trait with one required method:

```rust
#[allow(dead_code)]
trait MyIterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
    // ...plus about 75 provided methods built on `next`
}
```

### Three ways to iterate a collection

```rust
fn main() {
    let mut v = vec![String::from("a"), String::from("b")];

    for s in v.iter() { print!("{s} "); }             // yields &String
    for s in v.iter_mut() { s.push('!'); }            // yields &mut String
    for s in v.clone().into_iter() { drop(s); }       // yields String (consumes)

    // `for` calls IntoIterator for you:
    for s in &v { print!("{s} "); }                   // same as v.iter()
    for s in &mut v { s.push('?'); }                  // same as v.iter_mut()
    for s in v { print!("{s} "); }                    // same as v.into_iter()
    println!();
}
```

### Adapters (lazy) and consumers (eager)

**Adapters** transform an iterator into another iterator and do nothing until consumed. **Consumers** drive the iterator and produce a result.

```rust
fn main() {
    let nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

    // map + filter + collect
    let even_squares: Vec<i32> = nums.iter().filter(|n| *n % 2 == 0).map(|n| n * n).collect();
    println!("{even_squares:?}");

    // Reductions
    let sum: i32 = nums.iter().sum();
    let product: i64 = nums.iter().map(|&n| n as i64).product();
    let max = nums.iter().max();
    let folded = nums.iter().fold(String::new(), |acc, n| acc + &n.to_string());
    let reduced = nums.iter().copied().reduce(|a, b| a.max(b));
    println!("{sum} {product} {max:?} {folded} {reduced:?}");

    // Searching and testing (short-circuit)
    println!("{:?}", nums.iter().find(|&&n| n > 4));          // Some(5)
    println!("{:?}", nums.iter().position(|&n| n == 4));      // Some(3)
    println!("{}", nums.iter().any(|&n| n > 9));              // true
    println!("{}", nums.iter().all(|&n| n > 0));              // true
    println!("{}", nums.iter().filter(|&&n| n > 5).count());  // 5

    // Slicing the stream
    let window: Vec<_> = nums.iter().skip(2).take(3).collect();          // [3, 4, 5]
    let prefix: Vec<_> = nums.iter().take_while(|&&n| n < 4).collect();  // [1, 2, 3]
    let rest: Vec<_> = nums.iter().skip_while(|&&n| n < 8).collect();    // [8, 9, 10]
    let sparse: Vec<_> = nums.iter().step_by(4).collect();               // [1, 5, 9]
    println!("{window:?} {prefix:?} {rest:?} {sparse:?}");

    // Combining
    let names = ["ann", "bob"];
    let zipped: Vec<_> = names.iter().zip(nums.iter()).collect();        // [("ann",1),("bob",2)]
    let chained: Vec<_> = (1..3).chain(7..9).collect();                  // [1, 2, 7, 8]
    let indexed: Vec<_> = names.iter().enumerate().collect();
    let reversed: Vec<_> = nums.iter().rev().take(2).collect();          // [10, 9]
    println!("{zipped:?} {chained:?} {indexed:?} {reversed:?}");

    // Flattening
    let nested = vec![vec![1, 2], vec![], vec![3]];
    let flat: Vec<i32> = nested.into_iter().flatten().collect();         // [1, 2, 3]
    let chars: Vec<char> = names.iter().flat_map(|s| s.chars()).collect();
    let parsed: Vec<i32> = ["1", "x", "3"].iter().filter_map(|s| s.parse().ok()).collect();
    println!("{flat:?} {chars:?} {parsed:?}");

    // Splitting
    let (small, big): (Vec<i32>, Vec<i32>) = nums.iter().partition(|&&n| n <= 5);
    let (letters, digits): (Vec<char>, Vec<u32>) = [('a', 1), ('b', 2)].into_iter().unzip();
    println!("{small:?} {big:?} {letters:?} {digits:?}");

    // By key
    let words = ["apple", "fig", "banana"];
    println!("{:?}", words.iter().max_by_key(|w| w.len()));              // Some("banana")
    println!("{:?}", words.iter().min_by(|a, b| a.len().cmp(&b.len()))); // Some("fig")

    // Stateful
    let running: Vec<i32> = nums.iter().scan(0, |acc, &n| { *acc += n; Some(*acc) }).collect();
    println!("{running:?}");

    // Debugging a pipeline
    let total: i32 = nums.iter().inspect(|n| if **n == 10 { println!("saw {n}") }).sum();
    println!("{total}");
}
```

### `collect` into anything

`collect` builds any type that implements `FromIterator`:

```rust
use std::collections::{BTreeSet, HashMap, HashSet};

fn main() {
    let v: Vec<u32> = (1..=3).collect();
    let set: HashSet<char> = "hello".chars().collect();
    let sorted: BTreeSet<char> = "hello".chars().collect();
    let map: HashMap<&str, usize> = ["a", "bb"].iter().map(|s| (*s, s.len())).collect();
    let text: String = vec!["a", "b", "c"].into_iter().collect();
    let joined = v.iter().map(|n| n.to_string()).collect::<Vec<_>>().join(", ");

    // Result<Vec<_>, E>: stops at the first error
    let ok: Result<Vec<i32>, _> = ["1", "2"].iter().map(|s| s.parse::<i32>()).collect();
    let bad: Result<Vec<i32>, _> = ["1", "x"].iter().map(|s| s.parse::<i32>()).collect();
    // Option<Vec<_>>: None if any element is None
    let all: Option<Vec<u32>> = ["1", "2"].iter().map(|s| s.parse().ok()).collect();

    println!("{v:?} {} {sorted:?} {} {text} {joined}", set.len(), map.len());
    println!("{ok:?} {} {all:?}", bad.is_err());
}
```

### Laziness

```rust
fn main() {
    let v = vec![1, 2, 3];

    // Nothing is printed: no consumer drives the iterator.
    // (The compiler warns: "unused `Map` that must be used".)
    let _lazy = v.iter().map(|x| println!("visit {x}"));

    // Infinite iterators are fine as long as you stop somewhere.
    let first_big_square = (1u64..).map(|n| n * n).find(|&sq| sq > 1_000);
    println!("{first_big_square:?}");               // Some(1024)

    let powers: Vec<u32> = std::iter::successors(Some(1u32), |&n| n.checked_mul(10)).collect();
    println!("{powers:?}");

    let mut state = 0;
    let evens: Vec<i32> = std::iter::from_fn(|| { state += 2; Some(state) }).take(3).collect();
    println!("{evens:?} {:?}", std::iter::repeat("ab").take(2).collect::<String>());
}
```

### Implementing `Iterator`

```rust
struct Fibonacci {
    curr: u64,
    next: u64,
}

impl Iterator for Fibonacci {
    type Item = u64;

    fn next(&mut self) -> Option<u64> {
        let value = self.curr;
        let new_next = self.curr.checked_add(self.next)?;   // stop on overflow
        self.curr = self.next;
        self.next = new_next;
        Some(value)
    }
}

fn fib() -> Fibonacci {
    Fibonacci { curr: 0, next: 1 }
}

fn main() {
    // All adapter methods come for free.
    let v: Vec<u64> = fib().take(10).collect();
    let even_sum: u64 = fib().take_while(|&n| n < 4_000_000).filter(|n| n % 2 == 0).sum();
    println!("{v:?} {even_sum}");
}
```

### Implementing `IntoIterator` for your own collection

```rust
struct Playlist {
    songs: Vec<String>,
}

// `for song in playlist` (consuming)
impl IntoIterator for Playlist {
    type Item = String;
    type IntoIter = std::vec::IntoIter<String>;
    fn into_iter(self) -> Self::IntoIter {
        self.songs.into_iter()
    }
}

// `for song in &playlist` (borrowing)
impl<'a> IntoIterator for &'a Playlist {
    type Item = &'a String;
    type IntoIter = std::slice::Iter<'a, String>;
    fn into_iter(self) -> Self::IntoIter {
        self.songs.iter()
    }
}

// `.collect::<Playlist>()`
impl FromIterator<String> for Playlist {
    fn from_iter<I: IntoIterator<Item = String>>(iter: I) -> Self {
        Playlist { songs: iter.into_iter().collect() }
    }
}

fn main() {
    let p: Playlist = ["intro", "outro"].iter().map(|s| s.to_string()).collect();
    for song in &p {
        print!("{song} ");
    }
    for song in p {
        print!("{} ", song.to_uppercase());
    }
    println!();
}
```

### Peekable, double-ended, and exact-size iterators

```rust
fn main() {
    // peekable: look at the next item without consuming it (great for parsers)
    let mut it = "12+345".chars().peekable();
    let mut tokens = Vec::new();
    while let Some(&c) = it.peek() {
        if c.is_ascii_digit() {
            let mut n = String::new();
            while let Some(d) = it.next_if(|ch| ch.is_ascii_digit()) {
                n.push(d);
            }
            tokens.push(n);
        } else {
            tokens.push(c.to_string());
            it.next();
        }
    }
    println!("{tokens:?}");                 // ["12", "+", "345"]

    // DoubleEndedIterator: take from both ends
    let mut r = 1..=5;
    println!("{:?} {:?}", r.next(), r.next_back());   // Some(1) Some(5)

    // ExactSizeIterator: knows its length
    println!("{}", [1, 2, 3].iter().len());
}
```

> **Performance:** iterator chains compile to the same machine code as hand-written loops, and often faster, because they avoid bounds checks. Prefer them.

---

## 22. Modules, Crates, and Packages

| Term | Meaning |
|---|---|
| **Crate** | One compilation unit: a binary or a library. The smallest thing `rustc` compiles. |
| **Package** | A `Cargo.toml` plus one or more crates (at most one library crate). |
| **Module** | A namespace inside a crate; controls organization and privacy. |
| **Workspace** | Several packages sharing one `Cargo.lock` and `target/` directory. |

### Modules and privacy

Everything is **private by default**; `pub` makes an item visible to the parent module's users.

```rust
mod restaurant {
    pub mod front_of_house {
        pub fn seat_guest(name: &str) -> String {
            format!("{name} seated; {}", super::kitchen::status())   // `super` = parent module
        }
    }

    mod kitchen {                                // private to `restaurant`
        pub fn status() -> &'static str {
            "kitchen open"
        }
    }

    pub struct Breakfast {
        pub toast: String,                       // public field
        fruit: String,                           // private field
    }

    impl Breakfast {
        pub fn summer(toast: &str) -> Self {     // constructor needed: `fruit` is private
            Breakfast { toast: toast.to_string(), fruit: "peach".to_string() }
        }
        pub fn fruit(&self) -> &str {
            &self.fruit
        }
    }

    #[derive(Debug)]
    pub enum Appetizer {                         // pub enum: all variants are public
        Soup,
        Salad,
    }

    pub(crate) fn internal_audit() {}            // visible within this crate only
}

// Bring names into scope
use restaurant::front_of_house::seat_guest;
use restaurant::{Appetizer, Breakfast};

fn main() {
    println!("{}", seat_guest("Ann"));
    println!("{}", crate::restaurant::front_of_house::seat_guest("Bo"));   // absolute path

    let mut meal = Breakfast::summer("rye");
    meal.toast = "wheat".into();
    // meal.fruit = "kiwi".into();               // ❌ field `fruit` is private
    println!("{} with {} {:?} {:?}", meal.toast, meal.fruit(), Appetizer::Soup, Appetizer::Salad);
    restaurant::internal_audit();
}
```

Visibility levels:

| Syntax | Visible to |
|---|---|
| *(nothing)* | The current module and its children |
| `pub` | Everyone who can reach the parent module |
| `pub(crate)` | The whole current crate |
| `pub(super)` | The parent module |
| `pub(in path)` | A specific ancestor module |

### Modules in separate files

```text
my_app/
├── Cargo.toml
└── src/
    ├── main.rs            // declares: mod config; mod network;
    ├── lib.rs             // (optional) library crate root
    ├── config.rs          // contents of `mod config`
    ├── network.rs         // contents of `mod network`; declares: pub mod http;
    └── network/
        └── http.rs        // contents of `mod network::http`
```

```rust
// src/main.rs
mod config;      // loads src/config.rs
mod network;     // loads src/network.rs

use network::http::get;

fn main() {
    let cfg = config::load();
    get(&cfg.url);
}
```

A `mod name;` declaration tells the compiler to load `name.rs` (or the older `name/mod.rs`). You declare each module **once**, in its parent; everywhere else you `use` it.

### `use` in detail

```rust
use std::collections::HashMap;                 // one item
use std::io::{self, Read, Write};              // std::io plus two of its items
use std::fmt::Result as FmtResult;             // rename to avoid a clash
use std::collections::*;                       // glob: use sparingly (tests, preludes)

// Re-export: make an inner item part of your public API
mod shapes {
    pub mod circle {
        pub struct Circle(pub f64);
    }
}
pub use shapes::circle::Circle;                // callers write crate::Circle

fn main() {
    let _m: HashMap<u8, u8> = HashMap::new();
    let _s: BTreeSet<u8> = BTreeSet::new();
    let _r: FmtResult = Ok(());
    let _ = io::stdout().flush();
    let _ = io::empty().read(&mut [0u8; 1]);
    println!("{}", Circle(1.0).0);
}
```

Path conventions: `crate::` starts at the crate root, `self::` at the current module, `super::` at the parent. Idiom: import **functions** via their parent module (`io::stdin()`), but import **types** directly (`HashMap`).

### Binary plus library

A package with both `src/main.rs` and `src/lib.rs` has two crates. Put the logic in the library and keep `main.rs` thin; this makes the logic testable and reusable:

```rust
// src/main.rs  (the package is named `my_app`)
use my_app::run;       // the library crate is referenced by the package name

fn main() {
    if let Err(e) = run() {
        eprintln!("error: {e}");
        std::process::exit(1);
    }
}
```

---

## 23. Cargo in Depth

### `Cargo.toml` anatomy

```toml
[package]
name = "my_app"
version = "0.3.1"
edition = "2024"
rust-version = "1.85"            # minimum supported Rust version (MSRV)
description = "A short description"
license = "MIT OR Apache-2.0"
repository = "https://github.com/me/my_app"

[dependencies]
serde = { version = "1", features = ["derive"] }
tokio = { version = "1", features = ["full"] }
rand = "0.10"                                    # same as "^0.10": >=0.10.0, <0.11.0
log = { version = "0.4", optional = true }       # only with a feature
my_utils = { path = "../my_utils" }              # local path dependency
some_fork = { git = "https://github.com/me/some_fork", branch = "main" }

[dev-dependencies]            # tests, examples, and benchmarks only
criterion = "0.8"

[build-dependencies]          # for build.rs
cc = "1"

[target.'cfg(unix)'.dependencies]
libc = "0.2"

[features]
default = ["logging"]
logging = ["dep:log"]         # enables the optional dependency
fast-math = []

[profile.release]
opt-level = 3                 # 0-3, "s" or "z" for size
lto = "fat"                   # link-time optimization
codegen-units = 1             # slower build, faster code
panic = "abort"               # smaller binary, no unwinding
strip = true                  # strip symbols

[profile.dev]
opt-level = 1                 # slightly optimized debug builds

[profile.dev.package."*"]
opt-level = 3                 # fully optimize dependencies even in dev

[lints.rust]
unsafe_code = "forbid"

[lints.clippy]
pedantic = { level = "warn", priority = -1 }
```

### Semantic versioning

| Requirement | Matches |
|---|---|
| `"1.2.3"` or `"^1.2.3"` | `>=1.2.3, <2.0.0` |
| `"0.2.3"` | `>=0.2.3, <0.3.0` (for `0.x`, the minor version is the breaking one) |
| `"~1.2.3"` | `>=1.2.3, <1.3.0` |
| `"=1.2.3"` | Exactly that version |
| `">=1.2, <1.5"` | An explicit range |

`Cargo.lock` pins the exact resolved versions. Commit it for applications (and, by current guidance, for libraries too if you want reproducible CI).

### Features and conditional compilation

```rust
// Compiled only when the `logging` feature is enabled
#[cfg(feature = "logging")]
pub fn log(msg: &str) {
    println!("[log] {msg}");
}

#[cfg(not(feature = "logging"))]
pub fn log(_msg: &str) {}

// Platform-specific code
#[cfg(target_os = "linux")]
fn platform() -> &'static str { "linux" }

#[cfg(target_os = "windows")]
fn platform() -> &'static str { "windows" }

#[cfg(not(any(target_os = "linux", target_os = "windows")))]
fn platform() -> &'static str { "other" }

fn main() {
    log("starting");

    // cfg! evaluates to a bool; both branches must still compile
    if cfg!(debug_assertions) {
        println!("debug build on {}", platform());
    } else {
        println!("release build on {}", platform());
    }
}
```

```bash
cargo build --features fast-math
cargo build --no-default-features --features "logging,fast-math"
cargo build --all-features
```

### Workspaces

```toml
# Cargo.toml at the workspace root
[workspace]
resolver = "3"
members = ["crates/core", "crates/cli", "crates/server"]

[workspace.package]            # shared metadata
edition = "2024"
license = "MIT"

[workspace.dependencies]       # one place to pin shared dependency versions
serde = { version = "1", features = ["derive"] }
```

```toml
# crates/cli/Cargo.toml
[package]
name = "cli"
version = "0.1.0"
edition.workspace = true

[dependencies]
serde.workspace = true
core = { path = "../core" }
```

```bash
cargo build --workspace
cargo test -p core            # one package
cargo run -p cli
```

### Project layout conventions

```text
my_crate/
├── Cargo.toml
├── build.rs               # build script, runs before compilation
├── src/
│   ├── lib.rs             # library root
│   ├── main.rs            # default binary
│   └── bin/
│       └── tool.rs        # extra binary: cargo run --bin tool
├── examples/
│   └── demo.rs            # cargo run --example demo
├── tests/
│   └── integration.rs     # integration tests
└── benches/
    └── speed.rs           # benchmarks
```

### Build scripts

`build.rs` runs before your crate compiles. Use it to generate code, compile C, or pass configuration to `rustc`.

```rust
// build.rs
fn main() {
    // Re-run only when this file changes
    println!("cargo::rerun-if-changed=build.rs");
    // Expose a value to the crate: read it with env!("BUILD_PROFILE")
    let profile = std::env::var("PROFILE").unwrap_or_default();
    println!("cargo::rustc-env=BUILD_PROFILE={profile}");
}
```

### Useful Cargo commands and plugins

| Command | Purpose |
|---|---|
| `cargo tree` | Show the dependency graph (`-d` for duplicates, `-i crate` to invert) |
| `cargo doc --open` | Build docs for your crate and all dependencies |
| `cargo install ripgrep` | Install a binary crate |
| `cargo publish` | Publish to crates.io |
| `cargo fix --edition` | Migrate code to the next edition |
| `cargo expand` *(plugin)* | Show macro-expanded code |
| `cargo audit` / `cargo deny` *(plugins)* | Check dependencies for vulnerabilities and license problems |
| `cargo nextest` *(plugin)* | A faster test runner |
| `cargo machete` / `cargo udeps` *(plugins)* | Find unused dependencies |
| `cargo flamegraph` *(plugin)* | Profile and draw a flame graph |
| `cargo bloat` *(plugin)* | See what takes space in the binary |
| `cargo semver-checks` *(plugin)* | Detect accidental breaking API changes |

### Editions

An **edition** (2015, 2018, 2021, 2024) is an opt-in set of small syntax changes. Crates on different editions interoperate freely, and old editions are supported forever, so upgrading the compiler never breaks your code. Set it with `edition = "2024"`.

---

## 24. Testing

### Unit tests

Unit tests live next to the code in a `tests` module that is compiled only for `cargo test`. They can test private functions.

```rust
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn is_even(n: i32) -> bool {       // private
    n % 2 == 0
}

pub fn divide(a: i32, b: i32) -> Result<i32, String> {
    if b == 0 {
        return Err("division by zero".to_string());
    }
    Ok(a / b)
}

#[cfg(test)]
mod tests {
    use super::*;                  // bring the parent module's items into scope

    #[test]
    fn adds_two_numbers() {
        assert_eq!(add(2, 3), 5);
        assert_ne!(add(2, 3), 6);
    }

    #[test]
    fn private_functions_are_testable() {
        assert!(is_even(4));
        assert!(!is_even(5), "5 should be odd");     // custom failure message
    }

    #[test]
    fn divide_reports_errors() {
        assert_eq!(divide(10, 2), Ok(5));
        assert!(divide(1, 0).is_err());
        assert!(matches!(divide(1, 0), Err(msg) if msg.contains("zero")));
    }

    // Tests can return Result, so `?` works inside them.
    #[test]
    fn with_question_mark() -> Result<(), String> {
        let q = divide(9, 3)?;
        assert_eq!(q, 3);
        Ok(())
    }

    #[test]
    #[should_panic(expected = "out of bounds")]
    fn indexing_panics() {
        let v: Vec<i32> = Vec::new();
        let _ = v[0];
    }

    #[test]
    #[ignore = "slow; run with `cargo test -- --ignored`"]
    fn expensive() {
        std::thread::sleep(std::time::Duration::from_secs(5));
    }
}
```

### Running tests

```bash
cargo test                        # everything
cargo test adds                   # tests whose name contains "adds"
cargo test tests::divide          # by module path
cargo test -- --nocapture         # show println! output from passing tests
cargo test -- --test-threads=1    # run serially
cargo test -- --ignored           # only #[ignore] tests
cargo test --doc                  # only doc tests
cargo test --release              # with optimizations
```

### Integration tests

Files in `tests/` are separate crates that use your library through its **public API** only.

```rust
// tests/api.rs
use my_crate::add;

mod common;                       // tests/common/mod.rs: shared helpers

#[test]
fn adds_through_public_api() {
    common::setup();
    assert_eq!(add(2, 2), 4);
}
```

### Doc tests

Code blocks in documentation comments are compiled and run by `cargo test`, so your examples can never go stale. See [section 25](#25-documentation).

### Test organization tips

- Arrange tests as *given / when / then*; one behavior per test.
- Use `#[cfg(test)]` helper functions and builders to keep tests short.
- For temporary files use the `tempfile` crate; tests run in parallel by default.
- **Property-based testing:** `proptest` or `quickcheck` generate inputs for you.
- **Snapshot testing:** `insta`.
- **Mocking:** define a trait for the dependency and pass a fake implementation, or use `mockall`.
- **Benchmarks:** `criterion` or `divan` on stable Rust.

```rust
// Cargo.toml:  [dev-dependencies] proptest = "1"
use proptest::prelude::*;

fn reverse<T: Clone>(v: &[T]) -> Vec<T> {
    v.iter().rev().cloned().collect()
}

proptest! {
    #[test]
    fn reversing_twice_is_identity(v in prop::collection::vec(any::<i32>(), 0..100)) {
        prop_assert_eq!(reverse(&reverse(&v)), v);
    }
}
```

---

## 25. Documentation

````rust
//! # geometry
//!
//! `//!` comments document the *enclosing* item: here, the crate or module.

/// Computes the area of a rectangle.
///
/// `///` comments document the item that follows. They are Markdown.
///
/// # Examples
///
/// ```
/// let area = geometry::rect_area(3.0, 4.0);
/// assert_eq!(area, 12.0);
/// ```
///
/// # Panics
///
/// Panics if either side is negative.
///
/// # Errors
///
/// (For functions returning `Result`: describe when they return `Err`.)
///
/// # Safety
///
/// (For `unsafe fn`: describe what the caller must guarantee.)
pub fn rect_area(width: f64, height: f64) -> f64 {
    assert!(width >= 0.0 && height >= 0.0, "sides must be non-negative");
    width * height
}

/// A 2D shape. See also [`rect_area`] and [`Shape::area`] (intra-doc links).
pub enum Shape {
    /// A circle with the given radius.
    Circle(f64),
    /// A square with the given side.
    Square(f64),
}

impl Shape {
    /// Returns the area of the shape.
    pub fn area(&self) -> f64 {
        match self {
            Shape::Circle(r) => std::f64::consts::PI * r * r,
            Shape::Square(s) => rect_area(*s, *s),
        }
    }
}
````

Doc test annotations:

| Fence | Effect |
|---|---|
| ` ``` ` | Compiled and run |
| ` ```no_run ` | Compiled, not run (network, files) |
| ` ```should_panic ` | Must panic |
| ` ```compile_fail ` | Must fail to compile |
| ` ```ignore ` | Skipped |
| ` ```text ` | Not Rust |

Lines starting with `# ` inside a doc test are compiled but hidden from the rendered docs, which keeps examples short.

```bash
cargo doc --open               # build and open the docs
cargo doc --no-deps            # skip dependencies
```

Useful attributes: `#![warn(missing_docs)]` (require docs on public items), `#[doc(hidden)]`, `#[doc(alias = "name")]`, `#[deprecated(since = "1.2.0", note = "use new_fn instead")]`, and `#[must_use]`.

---

## 26. Attributes and Lints

Attributes are metadata attached to code. They drive derives, conditional compilation, lints, layout, testing, and documentation.

```rust
// Inner attribute `#![...]`: applies to the item that CONTAINS it (here, the whole crate).
// Inner attributes must come first in the file.
#![warn(missing_debug_implementations)]

// Outer attribute `#[...]`: applies to the item that FOLLOWS it.
#[derive(Debug, Clone)]
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    println!("{:?}", Point { x: 1, y: 2 }.clone());
}
```

### The attributes you will meet

| Category | Attributes |
|---|---|
| Derives | `#[derive(Debug, Clone, ...)]`, plus helper attributes such as `#[default]`, `#[serde(...)]` |
| Conditional compilation | `#[cfg(...)]`, `#[cfg_attr(condition, attribute)]` |
| Lints | `#[allow(..)]`, `#[expect(..)]`, `#[warn(..)]`, `#[deny(..)]`, `#[forbid(..)]` |
| API hints | `#[must_use]`, `#[deprecated]`, `#[non_exhaustive]`, `#[track_caller]` |
| Optimization hints | `#[inline]`, `#[inline(always)]`, `#[inline(never)]`, `#[cold]` |
| Layout | `#[repr(C)]`, `#[repr(u8)]`, `#[repr(transparent)]`, `#[repr(align(N))]`, `#[repr(packed)]` |
| Testing | `#[test]`, `#[ignore]`, `#[should_panic]`, `#[cfg(test)]` |
| Documentation | `#[doc = "..."]` (what `///` expands to), `#[doc(hidden)]`, `#[doc(alias = "...")]` |
| Macros | `#[macro_export]`, `#[proc_macro]`, `#[proc_macro_derive]`, `#[proc_macro_attribute]` |
| Linking and FFI | `#[unsafe(no_mangle)]`, `#[link(name = "...")]`, `#[unsafe(export_name = "...")]` |
| Crate-level | `#![no_std]`, `#![no_main]`, `#![forbid(unsafe_code)]`, `#[global_allocator]`, `#[panic_handler]` |
| Modules | `#[path = "file.rs"]`, `#[macro_use]` |
| Tool attributes | `#[rustfmt::skip]`, `#[clippy::...]`, `#[diagnostic::on_unimplemented(...)]` |

### API hints in action

```rust
// must_use on a type: forgetting to use a value of this type is a warning
#[must_use = "a builder does nothing until `.build()` is called"]
#[derive(Debug, Default)]
struct Builder {
    name: String,
}

impl Builder {
    fn name(mut self, name: &str) -> Self {
        self.name = name.to_string();
        self
    }

    // must_use on a function: ignoring the return value is a warning
    #[must_use]
    fn build(self) -> String {
        format!("<{}>", self.name)
    }
}

// deprecated: callers get a warning that points them to the replacement
#[deprecated(since = "2.0.0", note = "use `area_f64` instead")]
fn area(w: u32, h: u32) -> u32 {
    w * h
}

fn area_f64(w: f64, h: f64) -> f64 {
    w * h
}

// non_exhaustive: other crates must add a `_ =>` arm when matching, so you can
// add variants later without breaking them. `#[default]` picks the Default variant.
#[non_exhaustive]
#[derive(Debug, Default, Clone, Copy, PartialEq)]
pub enum Level {
    #[default]
    Info,
    Warn,
    Error,
}

// track_caller: a panic inside reports the CALLER's file and line (as `unwrap` does)
#[track_caller]
fn expect_positive(n: i32) -> i32 {
    if n <= 0 {
        panic!("expected a positive number, got {n}");
    }
    n
}

#[track_caller]
fn called_from() -> u32 {
    std::panic::Location::caller().line()
}

// Optimization hints. The compiler usually decides well on its own.
#[inline]
fn tiny(x: u32) -> u32 {
    x + 1
}

#[cold]             // rarely called: keep it out of the hot path
#[inline(never)]
fn report_failure(code: u32) -> String {
    format!("failed with code {code}")
}

fn main() {
    let tag = Builder::default().name("ferris").build();
    // Builder::default().name("unused");       // warning: unused `Builder` that must be used

    #[allow(deprecated)]                         // silence one specific use
    let old = area(2, 3);

    println!("{tag} {old} {} {:?}", area_f64(2.0, 3.0), Level::default());
    println!("{} {}", expect_positive(5), tiny(1));
    println!("called from line {}", called_from());
    if old > 100 {
        println!("{}", report_failure(old));
    }
}
```

### Layout and conditional attributes

```rust
use std::mem::{align_of, size_of};

// cfg_attr: apply an attribute only when a condition holds.
// Typical use: optional derives behind a Cargo feature.
#[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
#[derive(Debug, Clone, Copy, PartialEq)]
#[repr(u8)]                         // stored as one byte with these exact values
enum Color {
    Red = 1,
    Green = 2,
    Blue = 4,
}

#[repr(transparent)]                // same layout and ABI as the single field
struct Meters(f64);

#[repr(C)]                          // C field order and padding
struct Header {
    tag: u8,
    length: u32,
}

#[repr(C, packed)]                  // no padding: fields may be unaligned
struct Packed {
    tag: u8,
    length: u32,
}

#[repr(align(64))]                  // one cache line: avoids false sharing between threads
struct CacheLine(u8);

fn main() {
    println!("{} {}", size_of::<Color>(), Color::Blue as u8);          // 1 4
    println!("{}", size_of::<Meters>() == size_of::<f64>());           // true
    println!("{} {}", size_of::<Header>(), size_of::<Packed>());       // 8 5
    println!("{} {}", size_of::<CacheLine>(), align_of::<CacheLine>()); // 64 64

    let header = Header { tag: 7, length: 512 };
    let p = Packed { tag: 1, length: 2 };
    let length = p.length;          // copy out: taking `&p.length` is an error (unaligned)
    println!("{} {} {} {length}", header.tag, header.length, p.tag);
    println!("{:?} {:?} {} {}", Color::Red, Color::Green, Meters(1.5).0, CacheLine(0).0);
}
```

### Better error messages for your own traits

```rust
#[diagnostic::on_unimplemented(
    message = "`{Self}` cannot be used as a plugin",
    label = "this type does not implement `Plugin`",
    note = "implement `Plugin` for it, or wrap it in `Adapter`"
)]
trait Plugin {
    fn name(&self) -> String;
}

struct Logger;

impl Plugin for Logger {
    fn name(&self) -> String {
        "logger".to_string()
    }
}

fn register(plugin: impl Plugin) -> String {
    plugin.name()
}

fn main() {
    println!("{}", register(Logger));
    // register(42);     // error: `{integer}` cannot be used as a plugin
}
```

### Lints

A lint is a compiler or Clippy check with a configurable level:

| Level | Effect |
|---|---|
| `allow` | Silence the lint |
| `expect` | Silence it, **and warn if it never fires** (so stale suppressions get cleaned up) |
| `warn` | Print a warning |
| `deny` | Turn it into a compile error |
| `forbid` | Like `deny`, and it cannot be overridden further down |

```rust
// Crate-wide levels go at the top of main.rs or lib.rs
#![warn(unreachable_pub, unused_qualifications)]
#![deny(unsafe_op_in_unsafe_fn)]

// Scope a suppression as narrowly as possible, and say why
#[expect(dead_code, reason = "used only by the benchmarks")]
fn helper() -> u32 {
    42
}

#[allow(clippy::too_many_arguments)]
fn configure(a: u8, b: u8, c: u8, d: u8, e: u8, f: u8, g: u8, h: u8) -> u32 {
    [a, b, c, d, e, f, g, h].iter().map(|&x| x as u32).sum()
}

fn main() {
    #[allow(unused_variables)]
    let not_used_yet = 5;

    println!("{}", configure(1, 2, 3, 4, 5, 6, 7, 8));
}
```

Project-wide configuration belongs in `Cargo.toml`, where it applies to every file and is visible in review:

```toml
[lints.rust]
unsafe_code = "forbid"
missing_docs = "warn"
unreachable_pub = "warn"

[lints.clippy]
pedantic = { level = "warn", priority = -1 }   # a whole group, at lower priority...
module_name_repetitions = "allow"              # ...so single lints can override it
unwrap_used = "warn"
dbg_macro = "deny"
todo = "warn"
```

In a workspace, put the table under `[workspace.lints]` once and add `[lints] workspace = true` to each member.

Lints worth knowing:

| Lint | Catches |
|---|---|
| `unused_must_use` (warn by default) | Ignored `Result`s and other `#[must_use]` values |
| `dead_code`, `unused_imports`, `unused_variables` | Leftovers |
| `missing_docs` | Public items without documentation |
| `unsafe_code` | Any use of `unsafe` |
| `unreachable_pub` | `pub` items that are not actually reachable from outside |
| `clippy::unwrap_used`, `clippy::expect_used` | Panicking shortcuts in production code |
| `clippy::dbg_macro`, `clippy::todo`, `clippy::print_stdout` | Debugging leftovers |
| `clippy::pedantic`, `clippy::nursery` | Stricter, more opinionated groups |

In CI, fail the build on any warning with `cargo clippy --all-targets -- -D warnings`, while keeping warnings non-fatal during local development.

---

## 27. Debugging

Rust catches many bugs at compile time, but logic errors, panics, deadlocks, and performance problems still need investigation at runtime.

### Printing, `dbg!`, and custom `Debug`

```rust
use std::any::type_name_of_val;
use std::backtrace::Backtrace;
use std::fmt;

struct Connection {
    host: String,
    port: u16,
    password: String,
    buffer: Vec<u8>,
}

// A hand-written Debug: hide secrets, summarize large fields
impl fmt::Debug for Connection {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.debug_struct("Connection")
            .field("host", &self.host)
            .field("port", &self.port)
            .field("password", &"<redacted>")
            .field("buffer_len", &self.buffer.len())
            .finish()
    }
}

fn mean(values: &[f64]) -> f64 {
    debug_assert!(!values.is_empty(), "mean of an empty slice");    // checked in debug builds only
    values.iter().sum::<f64>() / values.len() as f64
}

fn main() {
    let conn = Connection {
        host: "db.internal".into(),
        port: 5432,
        password: "hunter2".into(),
        buffer: vec![0; 4096],
    };

    // dbg! prints file, line, the expression, and its value to stderr, and returns the value
    let doubled = dbg!(conn.port * 2);
    dbg!(&conn, doubled);                              // several values; borrow to keep ownership

    eprintln!("{conn:?}");                             // one line
    eprintln!("{conn:#?}");                            // pretty-printed

    // What type did inference choose?
    let numbers = [1.5, 2.5].iter().map(|x| x * 2.0);
    eprintln!("{}", type_name_of_val(&numbers));
    eprintln!("{}", type_name_of_val(&mean));
    eprintln!("{} bytes", size_of_val(&conn));

    // Where am I, and how did I get here?
    eprintln!("{}:{} in {}", file!(), line!(), module_path!());
    let trace = Backtrace::force_capture();            // capture() honors RUST_BACKTRACE instead
    eprintln!("{} frames captured", trace.to_string().lines().count());

    println!("{}", mean(&[1.0, 2.0, 6.0]));
}
```

`dbg!` and `eprintln!` write to stderr, so they do not mix with the program's real output. Remove them before committing (`clippy::dbg_macro` catches leftovers), or switch to structured logging with `tracing` ([section 49](#49-common-libraries-by-example)).

### Backtraces

```bash
RUST_BACKTRACE=1 cargo run        # backtrace when a panic occurs
RUST_BACKTRACE=full cargo run     # include every frame, even runtime internals
```

Backtraces need debug information to show file names and line numbers. Debug builds have it; for release builds add it explicitly (it makes the file bigger, not the code slower):

```toml
[profile.release]
debug = true                 # or "line-tables-only" for just file:line information
```

### Using a debugger

Rust works with **GDB** and **LLDB**. `rustup` installs the wrappers `rust-gdb` and `rust-lldb`, which load pretty-printers so that `String`, `Vec`, enums, and slices display readably.

The program:

```rust
#[derive(Debug)]
struct Account {
    owner: String,
    balance: i64,
}

fn apply(account: &mut Account, amounts: &[i64]) -> usize {
    let mut applied = 0;
    for &amount in amounts {
        if account.balance + amount < 0 {
            continue;                      // would overdraw: skip
        }
        account.balance += amount;
        applied += 1;
    }
    applied
}

fn main() {
    let mut account = Account { owner: "ferris".to_string(), balance: 100 };
    let applied = apply(&mut account, &[50, -500, -20]);
    println!("{applied} applied: {account:?}");
}
```

A real session (`cargo build`, then `rust-gdb target/debug/dbgdemo`), lightly trimmed:

```text
(gdb) break dbgdemo::apply
Breakpoint 1 at 0x15232: file src/main.rs, line 8.
(gdb) run
Breakpoint 1, dbgdemo::apply (account=0x7fffffff9d20, amounts=&[i64](size=3) = {...}) at src/main.rs:8
8	    let mut applied = 0;
(gdb) bt
#0  dbgdemo::apply (account=0x7fffffff9d20, amounts=&[i64](size=3) = {...}) at src/main.rs:8
#1  0x0000555555569110 in dbgdemo::main () at src/main.rs:21
(gdb) next
9	    for &amount in amounts {
(gdb) next
10	        if account.balance + amount < 0 {
(gdb) info locals
amount = 50
applied = 0
(gdb) print *account
$1 = dbgdemo::Account {owner: "ferris", balance: 100}
(gdb) print amounts
$2 = &[i64](size=3) = {50, -500, -20}
(gdb) print account.balance + amount
$3 = 150
(gdb) break src/main.rs:13 if amount < 0
Breakpoint 2 at 0x5555555692ca: file src/main.rs, line 13.
(gdb) continue
Breakpoint 2, dbgdemo::apply (...) at src/main.rs:13
13	        account.balance += amount;
(gdb) print amount
$4 = -20
(gdb) finish
Run till exit from #0  dbgdemo::apply (...)
Value returned is $5 = 2
```

The commands you need most:

| Action | GDB | LLDB |
|---|---|---|
| Break at a function | `break crate::module::function` | `breakpoint set --name function` |
| Break at a line | `break src/main.rs:13` | `breakpoint set --file main.rs --line 13` |
| Conditional breakpoint | `break src/main.rs:13 if amount < 0` | `breakpoint set -f main.rs -l 13 -c 'amount < 0'` |
| Break on a panic | `break core::panicking::panic_fmt` | `breakpoint set --name core::panicking::panic_fmt` |
| Start / continue | `run` / `continue` | `run` / `continue` |
| Step over / into / out | `next` / `step` / `finish` | `next` / `step` / `finish` |
| Call stack | `bt` | `bt` |
| Local variables | `info locals` | `frame variable` |
| Evaluate an expression | `print expr` | `expression expr` (or `p expr`) |
| Stop when a value changes | `watch account.balance` | `watchpoint set variable account.balance` |
| All threads' stacks | `thread apply all bt` | `thread backtrace all` |

Practical notes:

- **Debug in the `dev` profile.** In optimized builds variables are "optimized out" and lines execute out of order.
- **Debugging a test:** `cargo test --no-run` prints the path of the test executable; run that under the debugger and pass the test name as an argument.
- **In an editor:** VS Code with *rust-analyzer* plus the *CodeLLDB* extension gives a "Debug" button above `main` and every test; RustRover has a built-in debugger. Both provide breakpoints, stepping, and variable inspection without typing commands.
- **Crashes after the fact:** enable core dumps (`ulimit -c unlimited`), then open one with `rust-gdb target/debug/app core`.
- **Hangs and deadlocks:** attach to the running process (`rust-gdb -p <pid>`) and print all thread stacks to see who is waiting for which lock.

### Specialized tools

| Problem | Tool |
|---|---|
| Undefined behavior in unsafe code | Miri: `cargo +nightly miri test` |
| Memory errors, leaks, data races | AddressSanitizer, LeakSanitizer, ThreadSanitizer (nightly `-Zsanitizer=...`); Valgrind |
| "Where does the time go?" | `cargo flamegraph`, `perf`, `samply` |
| "Where does the memory go?" | `heaptrack`, `dhat`, a counting allocator ([section 42](#42-custom-allocators)) |
| Async tasks that are stuck or slow | `tokio-console` |
| What a macro expands to | `cargo expand` |
| Which system calls a program makes | `strace` (Linux), `dtruss` (macOS) |
| A test that fails only sometimes | `cargo test -- --test-threads=1`, then a loop: `while cargo test name; do :; done` |
| Which commit introduced a bug | `git bisect run cargo test name` |

### A debugging routine

1. Reproduce the bug with the smallest input you can, ideally as a failing test.
2. Read the panic message and the backtrace; find the first frame in **your** code.
3. Add `dbg!` or a breakpoint just before that point and compare the values with what you expect.
4. State the assumption that is being violated as a `debug_assert!`, so it is checked from now on.
5. Fix it, keep the test.

---

## 28. Building, Releasing, and Publishing

Getting from "it works on my machine" to something other people can install: reproducible builds, other platforms, continuous integration, crates.io, and binary releases.

### Reproducible builds

```toml
# rust-toolchain.toml (in the project root): everyone, including CI, uses this toolchain
[toolchain]
channel = "1.97"                       # or "stable", or a date-pinned nightly
components = ["rustfmt", "clippy"]
```

- Commit `Cargo.lock` and build with `--locked` in CI, so a release is built from exactly the dependency versions you tested.
- Declare the minimum supported Rust version with `rust-version = "1.85"` in `Cargo.toml`, and test it in CI.
- Check dependencies regularly: `cargo audit` (known vulnerabilities), `cargo deny check` (licenses, banned or duplicate crates), `cargo outdated`.

### Release builds and binary size

The same small program, built four ways on x86-64 Linux:

| Build | Size |
|---|---|
| `cargo build` (debug) | 4.4 MB |
| `cargo build --release` | 448 KB |
| ... plus `strip = true` | 344 KB |
| ... plus `opt-level = "z"`, `lto = true`, `codegen-units = 1`, `panic = "abort"` | 290 KB |

```toml
[profile.release]
strip = true            # remove symbols
opt-level = "z"         # optimize for size ("s" is slightly less aggressive; 3 is fastest)
lto = true              # link-time optimization across all crates
codegen-units = 1       # better optimization, slower compile
panic = "abort"         # no unwinding machinery (see section 43)
```

For speed rather than size keep `opt-level = 3` (see [section 45](#45-performance)). `cargo bloat --release --crates` shows which dependencies take the space.

### Cross-compilation

A **target triple** names the platform: architecture, vendor, operating system, and ABI.

| Target | Platform |
|---|---|
| `x86_64-unknown-linux-gnu` | 64-bit Linux, glibc (the default on Linux) |
| `x86_64-unknown-linux-musl` | 64-bit Linux, **statically linked**: one file that runs on any distribution |
| `aarch64-unknown-linux-gnu` | 64-bit ARM Linux (Raspberry Pi 4/5, ARM servers) |
| `x86_64-pc-windows-msvc` / `x86_64-pc-windows-gnu` | Windows with the MSVC or MinGW toolchain |
| `aarch64-apple-darwin` / `x86_64-apple-darwin` | macOS on Apple silicon / Intel |
| `wasm32-unknown-unknown` / `wasm32-wasip2` | WebAssembly for browsers / WASI |
| `thumbv7em-none-eabihf` | Bare-metal ARM Cortex-M microcontrollers |
| `aarch64-linux-android`, `aarch64-apple-ios` | Mobile |

```bash
rustup target list                                   # everything rustup can install
rustup target add x86_64-unknown-linux-musl
cargo build --release --target x86_64-unknown-linux-musl
# the result is in target/x86_64-unknown-linux-musl/release/
```

Rust itself can generate code for any installed target. What you additionally need is a **linker** (and C libraries, if a dependency uses them) for that target. Tell Cargo which one to use:

```toml
# .cargo/config.toml
[target.aarch64-unknown-linux-gnu]
linker = "aarch64-linux-gnu-gcc"         # Debian/Ubuntu: apt install gcc-aarch64-linux-gnu

[target.x86_64-pc-windows-gnu]
linker = "x86_64-w64-mingw32-gcc"        # Debian/Ubuntu: apt install mingw-w64
```

Tools that remove most of that setup:

| Tool | How it works |
|---|---|
| `cross` | Runs the build inside a ready-made Docker image for the target: `cross build --target aarch64-unknown-linux-gnu` |
| `cargo-zigbuild` | Uses Zig as the linker; can also pin an old glibc version: `cargo zigbuild --target x86_64-unknown-linux-gnu.2.17` |
| `cargo-xwin` | Builds for Windows MSVC from Linux or macOS |
| CI runners | The simplest reliable route for macOS and Windows: build natively on a runner of that OS |

Platform-specific code stays manageable with `cfg`:

```rust
#[cfg(unix)]
fn config_dir() -> std::path::PathBuf {
    let home = std::env::var_os("HOME").unwrap_or_default();
    std::path::PathBuf::from(home).join(".config").join("myapp")
}

#[cfg(windows)]
fn config_dir() -> std::path::PathBuf {
    let appdata = std::env::var_os("APPDATA").unwrap_or_default();
    std::path::PathBuf::from(appdata).join("myapp")
}

fn main() {
    println!("{}", config_dir().display());
    println!("{} {} {}", std::env::consts::OS, std::env::consts::ARCH, cfg!(target_pointer_width = "64"));
}
```

(In real code, the `directories` crate does this properly for every platform.)

### Continuous integration

A typical GitHub Actions workflow: formatting, lints, and docs once; tests on three operating systems, plus the minimum supported Rust version.

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:

env:
  CARGO_TERM_COLOR: always
  RUSTFLAGS: -D warnings            # any warning fails the build in CI

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: rustup toolchain install stable --profile minimal --component rustfmt,clippy
      - run: rustup default stable
      - uses: Swatinem/rust-cache@v2          # caches ~/.cargo and target/ between runs
      - run: cargo fmt --all --check
      - run: cargo clippy --workspace --all-targets --all-features
      - run: cargo doc --workspace --no-deps
        env:
          RUSTDOCFLAGS: -D warnings

  test:
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        toolchain: [stable]
        include:
          - os: ubuntu-latest
            toolchain: "1.85"                 # the MSRV declared in Cargo.toml
          - os: ubuntu-latest
            toolchain: beta                   # early warning for upcoming releases
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v6
      - run: rustup toolchain install ${{ matrix.toolchain }} --profile minimal
      - run: rustup default ${{ matrix.toolchain }}
      - uses: Swatinem/rust-cache@v2
      - run: cargo test --workspace --all-features --locked
```

GitHub's hosted runners come with `rustup` preinstalled, which is why plain `rustup` commands are enough. Other CI systems follow the same steps inside the official `rust` Docker image. Check the action versions (`@v6`, `@v2`) against their repositories when you set this up; they move on.

Useful additional jobs: `cargo audit` or `cargo deny check` on a schedule, `cargo semver-checks` for libraries, code coverage with `cargo llvm-cov`, and `cargo +nightly miri test` for crates with unsafe code.

### Publishing a library to crates.io

**1. Fill in the metadata.** `description` and `license` are required; the rest decides how findable the crate is.

```toml
[package]
name = "textwidth-demo"
version = "0.1.0"
edition = "2024"
rust-version = "1.85"
description = "Measure the display width of text in terminal columns"
license = "MIT OR Apache-2.0"
repository = "https://github.com/example/textwidth-demo"
readme = "README.md"
keywords = ["text", "terminal", "width"]             # at most five
categories = ["text-processing", "command-line-interface"]
exclude = ["/.github", "/benches/data"]             # keep the package small
```

**2. Check what will be uploaded, and that it builds from the packaged files alone.**

```bash
cargo package --list          # the files that go into the .crate archive
cargo publish --dry-run       # package, build the package, but do not upload
```

```text
   Packaging textwidth-demo v0.1.0
    Packaged 6 files, 1.9KiB (1.1KiB compressed)
   Verifying textwidth-demo v0.1.0
   Compiling textwidth-demo v0.1.0 (target/package/textwidth-demo-0.1.0)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.55s
   Uploading textwidth-demo v0.1.0
warning: aborting upload due to dry run
```

**3. Log in once, then publish.**

```bash
cargo login                   # paste an API token created at crates.io/settings/tokens
cargo publish
```

Facts to know before you press Enter:

- **Publishing is permanent.** A version can never be overwritten or deleted. `cargo yank --version 0.1.0` only stops *new* projects from selecting it; existing lock files keep working.
- Names are first come, first served, and all code on crates.io is public.
- [docs.rs](https://docs.rs) builds and hosts your documentation automatically for every published version.
- In a workspace, publish dependencies before the crates that depend on them (`cargo publish --workspace` does the ordering for you).
- From CI, prefer crates.io's *trusted publishing* over storing a long-lived token as a secret.

**4. Version according to SemVer.**

| Change | Bump (at `1.x.y`) | Bump (at `0.x.y`) |
|---|---|---|
| Bug fix, internal change | patch: `1.2.3` → `1.2.4` | patch: `0.2.3` → `0.2.4` |
| New function, new optional feature | minor: `1.2.3` → `1.3.0` | patch |
| Removed or renamed item, changed signature, new required trait method, raised MSRV (by many projects' policy) | major: `1.2.3` → `2.0.0` | minor: `0.2.3` → `0.3.0` |

`cargo semver-checks` compares your public API with the last published version and reports accidental breaking changes. `#[non_exhaustive]` and sealed traits ([sections 26](#26-attributes-and-lints) and [34](#34-advanced-traits)) leave room to grow without breaking anyone.

### Releasing applications

Users of an application want a binary, not a build from source.

```yaml
# .github/workflows/release.yml: build binaries when a tag like v1.2.3 is pushed
name: Release

on:
  push:
    tags: ["v*"]

permissions:
  contents: write

jobs:
  build:
    strategy:
      matrix:
        include:
          - { os: ubuntu-latest, target: x86_64-unknown-linux-musl, ext: "" }
          - { os: macos-latest, target: aarch64-apple-darwin, ext: "" }
          - { os: windows-latest, target: x86_64-pc-windows-msvc, ext: ".exe" }
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v6
      - run: rustup target add ${{ matrix.target }}
      - run: cargo build --release --locked --target ${{ matrix.target }}
      - name: Upload to the GitHub release
        shell: bash
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          asset="myapp-${{ github.ref_name }}-${{ matrix.target }}${{ matrix.ext }}"
          cp "target/${{ matrix.target }}/release/myapp${{ matrix.ext }}" "$asset"
          gh release create "${{ github.ref_name }}" --generate-notes || true
          gh release upload "${{ github.ref_name }}" "$asset" --clobber
```

A container image, built in two stages so the final image contains only the binary:

```dockerfile
FROM rust:1 AS builder
WORKDIR /app
COPY . .
RUN cargo build --release --locked

FROM debian:stable-slim
COPY --from=builder /app/target/release/myapp /usr/local/bin/myapp
USER 1000
ENTRYPOINT ["myapp"]
```

With a `musl` target the binary is fully static and the second stage can be `FROM scratch`.

Tools that automate the routine:

| Tool | Does |
|---|---|
| `cargo-release` | Bumps the version, updates the changelog, tags, and publishes, in one command run locally |
| `release-plz` | Opens a "release" pull request from CI with version bumps and changelog; publishes when it is merged |
| `dist` (formerly `cargo-dist`) | Generates the release workflow itself: builds for many targets and produces archives and installers |
| `cargo-binstall` | For your users: installs prebuilt binaries instead of compiling (`cargo binstall myapp`) |
| `git-cliff` | Generates a changelog from commit messages |

Other ways to reach users: `cargo install myapp` (compiles from crates.io), Homebrew, Scoop or winget, distribution packages (`cargo-deb`, `cargo-generate-rpm`), and Nix.

### Release checklist

1. `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test`, `cargo doc` are clean.
2. `CHANGELOG.md` describes what changed, in terms users care about.
3. The version in `Cargo.toml` is bumped according to SemVer; `Cargo.lock` is updated and committed.
4. `cargo publish --dry-run` succeeds (libraries), or a release build runs on each target platform (applications).
5. Tag the commit (`git tag v1.2.3 && git push --tags`) and let CI publish.

---

# Part III — Memory and Concurrency

## 29. Smart Pointers

A smart pointer owns the data it points to and adds behavior: heap allocation, reference counting, locking, and so on.

| Type | Ownership | Thread-safe | Use for |
|---|---|---|---|
| `Box<T>` | Single owner | If `T` is | Heap allocation, recursive types, trait objects |
| `Rc<T>` | Shared, reference counted | No | Multiple owners on one thread |
| `Arc<T>` | Shared, atomically counted | Yes | Multiple owners across threads |
| `Weak<T>` | Non-owning | Matches `Rc`/`Arc` | Breaking reference cycles, caches, parent links |
| `Cow<'a, T>` | Borrowed *or* owned | If `T` is | Avoiding clones until mutation is needed |
| `Cell<T>` / `RefCell<T>` | Single owner | No | Interior mutability ([section 30](#30-interior-mutability)) |
| `Mutex<T>` / `RwLock<T>` | Single owner | Yes | Interior mutability across threads |

### `Box<T>`

```rust
// Recursive types need indirection: without Box the size would be infinite.
#[derive(Debug)]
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

fn main() {
    let boxed: Box<i32> = Box::new(5);       // value on the heap
    println!("{}", *boxed + 1);              // deref like a reference

    // (1 + 2) * -4
    let e = Expr::Mul(
        Box::new(Expr::Add(Box::new(Expr::Num(1.0)), Box::new(Expr::Num(2.0)))),
        Box::new(Expr::Neg(Box::new(Expr::Num(4.0)))),
    );
    println!("{}", eval(&e));                // -12

    // Large values: moving a Box moves 8 bytes, not the megabyte.
    let big: Box<[u8]> = vec![0u8; 1_000_000].into_boxed_slice();
    println!("{}", big.len());
}
```

### A singly linked stack

The classic exercise in `Option<Box<T>>` and `take()`:

```rust
struct Node<T> {
    value: T,
    next: Option<Box<Node<T>>>,
}

pub struct Stack<T> {
    head: Option<Box<Node<T>>>,
    len: usize,
}

impl<T> Stack<T> {
    pub fn new() -> Self {
        Stack { head: None, len: 0 }
    }

    pub fn push(&mut self, value: T) {
        let next = self.head.take();              // move the old head out, leave None
        self.head = Some(Box::new(Node { value, next }));
        self.len += 1;
    }

    pub fn pop(&mut self) -> Option<T> {
        self.head.take().map(|node| {
            self.head = node.next;
            self.len -= 1;
            node.value
        })
    }

    pub fn peek(&self) -> Option<&T> {
        self.head.as_ref().map(|node| &node.value)
    }

    pub fn iter(&self) -> impl Iterator<Item = &T> {
        let mut cur = self.head.as_deref();
        std::iter::from_fn(move || {
            let node = cur?;
            cur = node.next.as_deref();
            Some(&node.value)
        })
    }
}

fn main() {
    let mut s = Stack::new();
    s.push(1);
    s.push(2);
    s.push(3);
    println!("{:?} {:?}", s.peek(), s.iter().collect::<Vec<_>>());
    println!("{:?} {:?} len={}", s.pop(), s.pop(), s.len);
}
```

### `Deref` and deref coercion

```rust
use std::ops::{Deref, DerefMut};

struct Wrapper<T>(T);

impl<T> Deref for Wrapper<T> {
    type Target = T;
    fn deref(&self) -> &T {
        &self.0
    }
}

impl<T> DerefMut for Wrapper<T> {
    fn deref_mut(&mut self) -> &mut T {
        &mut self.0
    }
}

fn greet(name: &str) {
    println!("Hello, {name}");
}

fn main() {
    let mut w = Wrapper(String::from("Ferris"));

    // Deref coercion chain: &Wrapper<String> -> &String -> &str
    greet(&w);

    // Methods of the inner type are available directly
    println!("{}", w.len());
    w.push('!');                 // through DerefMut
    println!("{}", *w);
}
```

Deref coercion is why `&String` works where `&str` is expected, `&Vec<T>` where `&[T]` is expected, and `&Box<T>` where `&T` is expected.

> Implement `Deref` only for pointer-like types. Using it to fake inheritance leads to confusing APIs.

### `Drop`: RAII cleanup

```rust
struct TempFile {
    path: std::path::PathBuf,
}

impl TempFile {
    fn create(name: &str) -> std::io::Result<Self> {
        let path = std::env::temp_dir().join(name);
        std::fs::write(&path, b"scratch")?;
        Ok(TempFile { path })
    }
}

impl Drop for TempFile {
    fn drop(&mut self) {
        let _ = std::fs::remove_file(&self.path);   // never panic in drop
        println!("removed {}", self.path.display());
    }
}

fn main() -> std::io::Result<()> {
    let tmp = TempFile::create("guide-demo.txt")?;
    println!("exists: {}", tmp.path.exists());
    Ok(())
}   // tmp dropped here: the file is deleted even on early return or panic
```

`Drop` is how `Vec` frees its buffer, `File` closes its descriptor, and `MutexGuard` releases its lock. Call `drop(value)` to release early; you cannot call `.drop()` directly.

### `Rc<T>`: shared ownership on one thread

```rust
use std::rc::Rc;

#[derive(Debug)]
struct Texture {
    name: String,
}

struct Sprite {
    texture: Rc<Texture>,     // many sprites share one texture
}

fn main() {
    let tex = Rc::new(Texture { name: "grass".into() });
    println!("count = {}", Rc::strong_count(&tex));       // 1

    let a = Sprite { texture: Rc::clone(&tex) };          // increments the count; no deep copy
    let b = Sprite { texture: Rc::clone(&tex) };
    println!("count = {}", Rc::strong_count(&tex));       // 3

    drop(a);
    println!("count = {}", Rc::strong_count(&tex));       // 2
    println!("{} {}", b.texture.name, Rc::ptr_eq(&tex, &b.texture));
}   // the Texture is freed when the last Rc is dropped
```

`Rc<T>` gives only **shared** (`&T`) access. For mutation, combine it with `RefCell`: `Rc<RefCell<T>>`.

### `Weak<T>`: avoiding reference cycles

Two `Rc`s pointing at each other never reach a count of zero: a memory leak. Use `Weak` for back-references.

```rust
use std::cell::RefCell;
use std::rc::{Rc, Weak};

#[derive(Debug)]
struct TreeNode {
    name: String,
    parent: RefCell<Weak<TreeNode>>,         // child -> parent: weak (does not own)
    children: RefCell<Vec<Rc<TreeNode>>>,    // parent -> child: strong (owns)
}

fn node(name: &str) -> Rc<TreeNode> {
    Rc::new(TreeNode {
        name: name.to_string(),
        parent: RefCell::new(Weak::new()),
        children: RefCell::new(Vec::new()),
    })
}

fn main() {
    let root = node("root");
    let leaf = node("leaf");

    root.children.borrow_mut().push(Rc::clone(&leaf));
    *leaf.parent.borrow_mut() = Rc::downgrade(&root);

    // upgrade() returns Option<Rc<T>>: None if the target is already gone
    let parent = leaf.parent.borrow().upgrade();
    println!("{:?}", parent.map(|p| p.name.clone()));
    println!(
        "root: strong={} weak={}, children={}",
        Rc::strong_count(&root),
        Rc::weak_count(&root),
        root.children.borrow().len()
    );
}
```

### `Cow<T>`: clone on write

```rust
use std::borrow::Cow;

// Allocates only when a change is actually needed.
fn normalize(input: &str) -> Cow<'_, str> {
    if input.contains(' ') {
        Cow::Owned(input.replace(' ', "_"))
    } else {
        Cow::Borrowed(input)
    }
}

fn main() {
    let a = normalize("no_spaces");      // borrowed: zero allocation
    let b = normalize("has spaces");     // owned: one allocation
    println!("{a} {b}");
    println!("{} {}", matches!(a, Cow::Borrowed(_)), matches!(b, Cow::Owned(_)));

    let mut c = Cow::Borrowed("abc");
    c.to_mut().push('d');                // clones on first mutation
    let owned: String = c.into_owned();
    println!("{owned}");
}
```

---

## 30. Interior Mutability

Normally mutation requires `&mut T`. **Interior mutability** types let you mutate through a shared `&T` by moving the borrow rules from compile time to runtime (or by restricting what you can do).

| Type | Check | Thread-safe | Access style |
|---|---|---|---|
| `Cell<T>` | None needed | No | Copy/replace the whole value: `get`, `set`, `replace`, `take` |
| `RefCell<T>` | Runtime; **panics** on violation | No | `borrow()` / `borrow_mut()` return guards |
| `OnceCell<T>` / `OnceLock<T>` | Write once | No / Yes | `get_or_init` |
| `LazyCell<T>` / `LazyLock<T>` | Initialized on first use | No / Yes | Deref |
| `Mutex<T>` | Runtime; **blocks** | Yes | `lock()` returns a guard |
| `RwLock<T>` | Runtime; blocks | Yes | `read()` / `write()` |
| `AtomicUsize`, `AtomicBool`, ... | Lock-free | Yes | `load`, `store`, `fetch_add`, ... |

### `Cell<T>`

```rust
use std::cell::Cell;

struct Counter {
    hits: Cell<u32>,
}

impl Counter {
    fn record(&self) {                // note: &self, not &mut self
        self.hits.set(self.hits.get() + 1);
    }
}

fn main() {
    let c = Counter { hits: Cell::new(0) };
    c.record();
    c.record();
    println!("{}", c.hits.get());
}
```

### `RefCell<T>`

```rust
use std::cell::RefCell;
use std::collections::HashMap;

// Memoization behind a `&self` API.
struct Squares {
    cache: RefCell<HashMap<u64, u64>>,
}

impl Squares {
    fn get(&self, n: u64) -> u64 {
        if let Some(&v) = self.cache.borrow().get(&n) {
            return v;
        }                                          // shared borrow guard dropped here
        let v = n * n;
        self.cache.borrow_mut().insert(n, v);      // exclusive borrow
        v
    }
}

fn main() {
    let s = Squares { cache: RefCell::new(HashMap::new()) };
    println!("{} {} cached={}", s.get(12), s.get(12), s.cache.borrow().len());

    // The borrow rules still apply, but at runtime:
    let cell = RefCell::new(vec![1]);
    let reader = cell.borrow();
    // let writer = cell.borrow_mut();             // would PANIC: already borrowed
    println!("{:?}", cell.try_borrow_mut().is_err());   // true: the non-panicking check
    drop(reader);
    cell.borrow_mut().push(2);
    println!("{:?}", cell.borrow());
}
```

### `Rc<RefCell<T>>`: shared *and* mutable

```rust
use std::cell::RefCell;
use std::rc::Rc;

#[derive(Debug)]
struct Account {
    balance: i64,
}

fn main() {
    let account = Rc::new(RefCell::new(Account { balance: 100 }));

    let for_deposits = Rc::clone(&account);
    let for_withdrawals = Rc::clone(&account);

    for_deposits.borrow_mut().balance += 50;
    for_withdrawals.borrow_mut().balance -= 30;

    println!("{:?}", account.borrow());     // Account { balance: 120 }
}
```

The multithreaded equivalent is `Arc<Mutex<T>>`.

### Lazy and one-time initialization

```rust
use std::collections::HashMap;
use std::sync::{LazyLock, OnceLock};

// Initialized on first access, thread-safe; the modern replacement for lazy_static!
static KEYWORDS: LazyLock<HashMap<&'static str, u8>> = LazyLock::new(|| {
    println!("(building table once)");
    HashMap::from([("fn", 1), ("let", 2), ("match", 3)])
});

// Set at most once, at a time you choose
static CONFIG: OnceLock<String> = OnceLock::new();

fn config() -> &'static str {
    CONFIG.get_or_init(|| std::env::var("APP_MODE").unwrap_or_else(|_| "dev".into()))
}

fn main() {
    println!("{:?} {:?}", KEYWORDS.get("let"), KEYWORDS.get("fn"));
    println!("{} {}", config(), config());
}
```

---

## 31. Concurrency with Threads

Rust's slogan is *fearless concurrency*: the ownership rules that prevent memory bugs also prevent **data races**, at compile time.

### Spawning and joining

```rust
use std::thread;
use std::time::Duration;

fn main() {
    let handle = thread::spawn(|| {
        for i in 1..=3 {
            println!("worker: {i}");
            thread::sleep(Duration::from_millis(5));
        }
        42                                      // the thread's return value
    });

    println!("main keeps running");
    let result = handle.join().unwrap();        // wait; Err if the thread panicked
    println!("worker returned {result}");

    // `move` transfers ownership of captured values into the thread
    let data = vec![1, 2, 3];
    let sum = thread::spawn(move || data.iter().sum::<i32>()).join().unwrap();
    println!("{sum}");

    println!("cores: {:?}", thread::available_parallelism());
}
```

### Scoped threads: borrow from the stack

`thread::scope` guarantees that all threads finish before the scope returns, so they may borrow local data without `Arc` or `move`.

```rust
use std::thread;

fn main() {
    let mut data = vec![1, 2, 3, 4, 5, 6];
    let total_len = data.len();

    let (left, right) = data.split_at_mut(3);
    thread::scope(|s| {
        s.spawn(|| left.iter_mut().for_each(|x| *x *= 2));
        s.spawn(|| right.iter_mut().for_each(|x| *x *= 10));
        s.spawn(|| println!("len is {total_len}"));      // shared borrow of a local
    });   // all threads are joined here

    println!("{data:?}");   // [2, 4, 6, 40, 50, 60]

    // Parallel sum with chunks
    let nums: Vec<u64> = (1..=1_000_000).collect();
    let total: u64 = thread::scope(|s| {
        let handles: Vec<_> = nums
            .chunks(250_000)
            .map(|chunk| s.spawn(move || chunk.iter().sum::<u64>()))
            .collect();
        handles.into_iter().map(|h| h.join().unwrap()).sum()
    });
    println!("{total}");
}
```

### Message passing with channels

*"Do not communicate by sharing memory; share memory by communicating."*

```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    // mpsc = multiple producer, single consumer
    let (tx, rx) = mpsc::channel::<String>();

    for id in 0..3 {
        let tx = tx.clone();                     // one sender per producer
        thread::spawn(move || {
            for i in 0..2 {
                tx.send(format!("worker {id}: message {i}")).unwrap();
                thread::sleep(Duration::from_millis(5));
            }
        });                                      // this clone of tx is dropped here
    }
    drop(tx);   // drop the original; the channel closes when all senders are gone

    for msg in rx {                              // blocks; ends when the channel closes
        println!("{msg}");
    }

    // Bounded channel: send blocks when the buffer is full (backpressure)
    let (tx, rx) = mpsc::sync_channel::<u32>(2);
    let producer = thread::spawn(move || {
        for i in 0..5 {
            tx.send(i).unwrap();
        }
    });
    thread::sleep(Duration::from_millis(10));
    println!("{:?}", rx.try_recv());             // non-blocking
    println!("{:?}", rx.recv_timeout(Duration::from_millis(100)));
    println!("{:?}", rx.iter().collect::<Vec<_>>());
    producer.join().unwrap();
}
```

> For multi-consumer or higher-performance channels, use the `crossbeam-channel` or `flume` crates.

### Shared state: `Arc<Mutex<T>>`

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0u64));

    let handles: Vec<_> = (0..8)
        .map(|_| {
            let counter = Arc::clone(&counter);
            thread::spawn(move || {
                for _ in 0..1_000 {
                    let mut guard = counter.lock().unwrap();   // blocks until acquired
                    *guard += 1;
                }                                              // guard dropped: unlocked
            })
        })
        .collect();

    for h in handles {
        h.join().unwrap();
    }
    println!("{}", *counter.lock().unwrap());    // 8000
}
```

Things to know about `Mutex`:

- The lock is released when the **guard** goes out of scope. Keep critical sections short; `drop(guard)` to release early.
- **Poisoning:** if a thread panics while holding the lock, later `lock()` calls return `Err`. `.unwrap()` propagates the panic; `.unwrap_or_else(|e| e.into_inner())` recovers the data.
- **Deadlocks** are *not* prevented by the compiler. Always acquire multiple locks in the same order, and never hold a lock while calling unknown code.

### `RwLock`, `Condvar`, and atomics

```rust
use std::sync::atomic::{AtomicBool, AtomicUsize, Ordering};
use std::sync::{Arc, Condvar, Mutex, RwLock};
use std::thread;

static REQUESTS: AtomicUsize = AtomicUsize::new(0);

fn main() {
    // RwLock: many readers OR one writer
    let config = RwLock::new(String::from("v1"));
    {
        let r1 = config.read().unwrap();
        let r2 = config.read().unwrap();         // concurrent readers are fine
        println!("{r1} {r2}");
    }
    config.write().unwrap().push_str("-patched");
    println!("{}", config.read().unwrap());

    // Atomics: lock-free shared counters and flags
    let done = AtomicBool::new(false);
    thread::scope(|s| {
        for _ in 0..4 {
            s.spawn(|| {
                for _ in 0..1_000 {
                    REQUESTS.fetch_add(1, Ordering::Relaxed);
                }
            });
        }
    });
    done.store(true, Ordering::Release);
    println!("{} {}", REQUESTS.load(Ordering::Relaxed), done.load(Ordering::Acquire));

    // Condvar: wait for a condition without spinning
    let pair = Arc::new((Mutex::new(false), Condvar::new()));
    let pair2 = Arc::clone(&pair);
    thread::spawn(move || {
        let (lock, cvar) = &*pair2;
        *lock.lock().unwrap() = true;
        cvar.notify_one();
    });
    let (lock, cvar) = &*pair;
    let mut ready = lock.lock().unwrap();
    while !*ready {                               // loop: guards against spurious wakeups
        ready = cvar.wait(ready).unwrap();
    }
    println!("ready = {}", *ready);
}
```

Atomic orderings in brief: `Relaxed` for independent counters; `Acquire`/`Release` for handing data from one thread to another; `SeqCst` when in doubt (strongest, slowest).

### `Send` and `Sync`

Two marker traits, implemented automatically, encode thread safety in the type system:

| Trait | Meaning | Not implemented by |
|---|---|---|
| `Send` | Safe to **move** to another thread | `Rc<T>`, raw pointers, `MutexGuard` |
| `Sync` | Safe to **share** (`&T`) between threads | `Cell<T>`, `RefCell<T>`, `Rc<T>` |

`T` is `Sync` exactly when `&T` is `Send`. A type made only of `Send`/`Sync` parts is automatically `Send`/`Sync`.

```rust
// ❌ does not compile
use std::rc::Rc;
use std::thread;

fn main() {
    let rc = Rc::new(5);
    thread::spawn(move || {       // ERROR: `Rc<i32>` cannot be sent between threads safely
        println!("{rc}");
    });
}
```

The fix is `Arc`. This is the heart of fearless concurrency: the mistake is a compile error, not a heisenbug.

### Thread-local storage

```rust
use std::cell::Cell;
use std::thread;

thread_local! {
    static DEPTH: Cell<u32> = const { Cell::new(0) };
}

fn main() {
    DEPTH.set(5);
    thread::spawn(|| {
        DEPTH.set(DEPTH.get() + 1);              // each thread has its own copy
        println!("spawned thread: {}", DEPTH.get());   // 1
    })
    .join()
    .unwrap();
    println!("main thread: {}", DEPTH.get());    // 5
}
```

### Data parallelism with Rayon

For CPU-bound work, `rayon` turns iterators into parallel iterators with one method call:

```rust
// Cargo.toml:  rayon = "1"
use rayon::prelude::*;

fn is_prime(n: u64) -> bool {
    n >= 2 && (2..).take_while(|d| d * d <= n).all(|d| n % d != 0)
}

fn main() {
    let count = (1..200_000u64).into_par_iter().filter(|&n| is_prime(n)).count();
    println!("{count} primes");

    let mut words = vec!["pear", "fig", "apple", "kiwi"];
    words.par_sort_unstable();
    let total: usize = words.par_iter().map(|w| w.len()).sum();
    println!("{words:?} {total}");
}
```

---

## 32. Async / Await

Threads suit CPU-bound work. For **I/O-bound** work with thousands of concurrent connections, async is far cheaper: tasks are small state machines multiplexed over a few threads.

### The model

- An `async fn` returns a **`Future`**: a value describing a computation that has not run yet.
- Futures are **lazy**: nothing happens until they are `.await`ed or spawned.
- `.await` suspends the current task until the future is ready, letting the thread run other tasks.
- The standard library defines the `Future` trait but ships **no runtime**. You choose one: **Tokio** is the de facto standard (`smol` and `embassy` are alternatives).

### What a future really is

```rust
use std::future::Future;
use std::pin::{pin, Pin};
use std::sync::Arc;
use std::task::{Context, Poll, Wake, Waker};
use std::thread::{self, Thread};

// A hand-written future: becomes ready after being polled N times.
struct Countdown(u32);

impl Future for Countdown {
    type Output = &'static str;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        if self.0 == 0 {
            Poll::Ready("liftoff")
        } else {
            self.0 -= 1;
            cx.waker().wake_by_ref();     // "poll me again"
            Poll::Pending
        }
    }
}

// A minimal single-future executor: poll, and sleep until woken.
struct ThreadWaker(Thread);

impl Wake for ThreadWaker {
    fn wake(self: Arc<Self>) {
        self.0.unpark();
    }
}

fn block_on<F: Future>(fut: F) -> F::Output {
    let mut fut = pin!(fut);
    let waker = Waker::from(Arc::new(ThreadWaker(thread::current())));
    let mut cx = Context::from_waker(&waker);
    loop {
        match fut.as_mut().poll(&mut cx) {
            Poll::Ready(value) => return value,
            Poll::Pending => thread::park(),
        }
    }
}

async fn double(x: u32) -> u32 {
    x * 2
}

fn main() {
    println!("{}", block_on(Countdown(3)));

    let answer = block_on(async {
        let a = double(10).await;
        let b = double(a).await;
        a + b + 2
    });
    println!("{answer}");   // 62
}
```

The compiler turns each `async fn` into a state machine implementing `Future`, with one state per `.await` point. A runtime is "just" a sophisticated version of `block_on` plus an I/O event loop, timers, and a task scheduler.

### Tokio basics

```rust
// Cargo.toml:  tokio = { version = "1", features = ["full"] }
use tokio::time::{sleep, Duration, Instant};

async fn fetch(id: u32) -> String {
    sleep(Duration::from_millis(100)).await;     // stands in for network I/O
    format!("result {id}")
}

#[tokio::main]
async fn main() {
    let start = Instant::now();

    // Sequential: about 200 ms
    let a = fetch(1).await;
    let b = fetch(2).await;
    println!("{a}, {b} after {:?}", start.elapsed());

    // Concurrent on one task: about 100 ms
    let (c, d) = tokio::join!(fetch(3), fetch(4));
    println!("{c}, {d} after {:?}", start.elapsed());

    // Spawned tasks: run in parallel on the runtime's thread pool
    let handles: Vec<_> = (5..8).map(|id| tokio::spawn(fetch(id))).collect();
    for h in handles {
        println!("{}", h.await.unwrap());        // Err if the task panicked
    }

    // try_join!: stop at the first error
    async fn check(n: i32) -> Result<i32, String> {
        if n >= 0 { Ok(n) } else { Err(format!("{n} is negative")) }
    }
    println!("{:?}", tokio::try_join!(check(1), check(-2)));
}
```

`#[tokio::main]` expands to a normal `fn main` that builds a runtime and calls `block_on` on your async body.

### `select!`, timeouts, and channels

```rust
use tokio::sync::{mpsc, oneshot};
use tokio::time::{interval, sleep, timeout, Duration};

#[tokio::main]
async fn main() {
    // Timeout: cancel a future that takes too long
    let slow = async {
        sleep(Duration::from_secs(5)).await;
        "done"
    };
    match timeout(Duration::from_millis(50), slow).await {
        Ok(v) => println!("{v}"),
        Err(_) => println!("timed out"),
    }

    let (tx, mut rx) = mpsc::channel::<u32>(16);          // bounded, async
    let (stop_tx, mut stop_rx) = oneshot::channel::<()>(); // single-value

    tokio::spawn(async move {
        for i in 0..3 {
            tx.send(i).await.unwrap();
            sleep(Duration::from_millis(30)).await;
        }
    });
    tokio::spawn(async move {
        sleep(Duration::from_millis(500)).await;
        let _ = stop_tx.send(());
    });

    // select!: wait on several futures; run the branch that completes first
    let mut ticker = interval(Duration::from_millis(40));
    loop {
        tokio::select! {
            maybe = rx.recv() => match maybe {
                Some(n) => println!("received {n}"),
                None => {
                    println!("channel closed");
                    break;
                }
            },
            _ = &mut stop_rx => {
                println!("stop requested");
                break;
            }
            _ = ticker.tick() => println!("tick"),
        }
    }
}
```

Tokio channel types:

| Channel | Shape | Use for |
|---|---|---|
| `mpsc` | Many senders, one receiver | Work queues, actor mailboxes |
| `oneshot` | One value, once | Returning a response to a request |
| `broadcast` | Many senders, many receivers; each gets every value | Events, pub/sub |
| `watch` | Latest value only | Configuration, state changes, shutdown signals |

### Shared state, task sets, and blocking code

```rust
use std::sync::Arc;
use tokio::sync::{Mutex, Semaphore};
use tokio::task::JoinSet;
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    let total = Arc::new(Mutex::new(0u64));
    let limit = Arc::new(Semaphore::new(3));       // at most 3 jobs at once
    let mut set = JoinSet::new();

    for i in 1..=10u64 {
        let total = Arc::clone(&total);
        let limit = Arc::clone(&limit);
        set.spawn(async move {
            let _permit = limit.acquire().await.unwrap();
            sleep(Duration::from_millis(10)).await;
            *total.lock().await += i;
            i
        });
    }

    let mut finished = Vec::new();
    while let Some(result) = set.join_next().await {   // results in completion order
        finished.push(result.unwrap());
    }
    println!("{} jobs, total {}", finished.len(), *total.lock().await);

    // CPU-heavy or blocking work must not run on the async threads
    let checksum = tokio::task::spawn_blocking(|| (0..5_000_000u64).fold(0, |a, b| a ^ b))
        .await
        .unwrap();
    println!("{checksum}");
}
```

Which mutex?

- `std::sync::Mutex`: fine (and faster) when the lock is held briefly and **never across an `.await`**.
- `tokio::sync::Mutex`: required when the guard must be held across an `.await`.

### Streams: async iterators

```rust
// Cargo.toml:  futures = "0.3"   tokio = { version = "1", features = ["full"] }
use futures::stream::{self, StreamExt};
use tokio::time::{sleep, Duration};

async fn square(n: u64) -> u64 {
    sleep(Duration::from_millis(20)).await;
    n * n
}

#[tokio::main]
async fn main() {
    // Run up to 3 futures concurrently; results arrive as they complete
    let mut results: Vec<u64> = stream::iter(1..=6)
        .map(square)
        .buffer_unordered(3)
        .collect()
        .await;
    results.sort();
    println!("{results:?}");

    // Consume a stream item by item
    let mut evens = stream::iter(1..=10).filter(|n| std::future::ready(n % 2 == 0));
    while let Some(n) = evens.next().await {
        print!("{n} ");
    }
    println!();
}
```

### Async traits and async closures

```rust
use std::future::Future;
use std::pin::Pin;
use std::sync::atomic::{AtomicU32, Ordering};

// `async fn` works directly in traits (static dispatch).
trait Storage {
    async fn get(&self, key: &str) -> Option<String>;
}

struct Memory;

impl Storage for Memory {
    async fn get(&self, key: &str) -> Option<String> {
        Some(format!("value of {key}"))
    }
}

async fn show(store: &impl Storage, key: &str) {
    println!("{:?}", store.get(key).await);
}

// Traits with `async fn` are not dyn-compatible. For `dyn Trait`, return a
// boxed future by hand (or use the `async-trait` crate, which generates this).
trait DynStorage {
    fn get<'a>(&'a self, key: &'a str) -> Pin<Box<dyn Future<Output = Option<String>> + Send + 'a>>;
}

impl DynStorage for Memory {
    fn get<'a>(&'a self, key: &'a str) -> Pin<Box<dyn Future<Output = Option<String>> + Send + 'a>> {
        Box::pin(async move { Some(format!("dyn value of {key}")) })
    }
}

// Async closures and the AsyncFn / AsyncFnMut / AsyncFnOnce traits
async fn retry<F>(mut attempts: u32, op: F) -> Result<u32, String>
where
    F: AsyncFn() -> Result<u32, String>,
{
    loop {
        match op().await {
            Ok(v) => return Ok(v),
            Err(e) if attempts <= 1 => return Err(e),
            Err(_) => attempts -= 1,
        }
    }
}

#[tokio::main]
async fn main() {
    show(&Memory, "a").await;

    let stores: Vec<Box<dyn DynStorage>> = vec![Box::new(Memory)];
    println!("{:?}", stores[0].get("b").await);

    let calls = AtomicU32::new(0);
    let result = retry(5, async || {
        let n = calls.fetch_add(1, Ordering::Relaxed) + 1;
        if n < 3 { Err(format!("attempt {n} failed")) } else { Ok(n) }
    })
    .await;
    println!("{result:?}");     // Ok(3)
}
```

### Cancellation

Dropping a future **cancels** it: it simply stops at its current `.await` point and its local variables are dropped. This is what `timeout` and the losing branches of `select!` do.

- Make sure state is consistent at every `.await` (this property is called *cancel safety*).
- To cancel a spawned task: `handle.abort()`, or cooperatively with `tokio_util::sync::CancellationToken`.
- For graceful shutdown: listen for `tokio::signal::ctrl_c()`, broadcast a shutdown signal, then await the outstanding tasks.

### Common async pitfalls

| Pitfall | Fix |
|---|---|
| Blocking the runtime (`std::thread::sleep`, heavy CPU work, synchronous file or network I/O) | `tokio::time::sleep`, `spawn_blocking`, async I/O APIs |
| Holding a `std::sync::MutexGuard` across `.await` | Scope the guard so it drops first, or use `tokio::sync::Mutex` |
| Forgetting to `.await` (the future never runs) | Heed the `unused_must_use` warning |
| "future cannot be sent between threads safely" | Do not hold non-`Send` values (`Rc`, `RefCell` guards) across `.await` in spawned tasks |
| Unbounded queues growing without limit | Use bounded channels for backpressure |
| Recursion in `async fn` | Box the recursive call: `Box::pin(recurse()).await` |

### A small TCP echo server

```rust
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpListener;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    println!("listening on {}", listener.local_addr()?);

    loop {
        let (mut socket, addr) = listener.accept().await?;
        tokio::spawn(async move {                    // one lightweight task per connection
            let mut buf = [0u8; 1024];
            loop {
                match socket.read(&mut buf).await {
                    Ok(0) => break,                  // connection closed
                    Ok(n) => {
                        if socket.write_all(&buf[..n]).await.is_err() {
                            break;
                        }
                    }
                    Err(e) => {
                        eprintln!("{addr}: {e}");
                        break;
                    }
                }
            }
        });
    }
}
```

---

# Part IV — Advanced Rust

## 33. Trait Objects and Dynamic Dispatch

Generics give **static dispatch**: the compiler generates one copy of the code per concrete type and calls are resolved at compile time. **Trait objects** (`dyn Trait`) give **dynamic dispatch**: one copy of the code, and calls go through a table of function pointers (a *vtable*) at runtime.

```rust
trait Shape {
    fn area(&self) -> f64;
    fn name(&self) -> String {
        "shape".to_string()
    }
}

struct Circle(f64);
struct Square(f64);

impl Shape for Circle {
    fn area(&self) -> f64 { std::f64::consts::PI * self.0 * self.0 }
    fn name(&self) -> String { "circle".into() }
}

impl Shape for Square {
    fn area(&self) -> f64 { self.0 * self.0 }
}

// Static dispatch: monomorphized for each T; calls can be inlined
fn print_static<T: Shape>(s: &T) {
    println!("{} {:.2}", s.name(), s.area());
}

// Dynamic dispatch: one function; calls go through the vtable
fn print_dyn(s: &dyn Shape) {
    println!("{} {:.2}", s.name(), s.area());
}

fn total_area(shapes: &[Box<dyn Shape>]) -> f64 {
    shapes.iter().map(|s| s.area()).sum()
}

// Choose the concrete type at runtime
fn make(kind: &str, size: f64) -> Option<Box<dyn Shape>> {
    match kind {
        "circle" => Some(Box::new(Circle(size))),
        "square" => Some(Box::new(Square(size))),
        _ => None,
    }
}

fn main() {
    print_static(&Circle(1.0));
    print_dyn(&Square(2.0));

    // A heterogeneous collection: impossible with plain generics
    let shapes: Vec<Box<dyn Shape>> = vec![Box::new(Circle(1.0)), Box::new(Square(2.0))];
    println!("{:.2}", total_area(&shapes));
    println!("{:?}", make("square", 3.0).map(|s| s.area()));
}
```

| | Generics (`T: Trait`, `impl Trait`) | Trait objects (`dyn Trait`) |
|---|---|---|
| Dispatch | Static, at compile time | Dynamic, through a vtable |
| Speed | Fastest; inlinable | One pointer indirection; rarely inlined |
| Binary size | Grows with each instantiation | One copy |
| Mixed types in one collection | No | Yes |
| Requirement | None | The trait must be **dyn-compatible** |

A `&dyn Trait` or `Box<dyn Trait>` is a **fat pointer**: one pointer to the data and one to the vtable.

### Dyn compatibility (formerly "object safety")

A trait can be used as `dyn Trait` only if its methods:

- do not return `Self` or take `Self` by value in arguments,
- have no generic type parameters,
- are not `async fn` and do not return `impl Trait`,

and the trait has no associated constants and does not require `Self: Sized`. You can exempt individual methods with `where Self: Sized`:

```rust
trait Plugin {
    fn name(&self) -> String;

    // Not callable on `dyn Plugin`, but it no longer blocks dyn compatibility.
    fn duplicate(&self) -> Self
    where
        Self: Sized;
}

#[derive(Clone)]
struct Logger;

impl Plugin for Logger {
    fn name(&self) -> String { "logger".into() }
    fn duplicate(&self) -> Self { self.clone() }
}

fn main() {
    let p: Box<dyn Plugin> = Box::new(Logger);
    println!("{}", p.name());
    let copy = Logger.duplicate();
    println!("{}", copy.name());
}
```

### Extra bounds, upcasting, and `Any`

```rust
use std::any::Any;
use std::fmt::Debug;

trait Animal {
    fn name(&self) -> String;
}

trait Dog: Animal {
    fn bark(&self) -> String;
}

struct Corgi;

impl Animal for Corgi {
    fn name(&self) -> String { "corgi".into() }
}

impl Dog for Corgi {
    fn bark(&self) -> String { "woof".into() }
}

// Runtime type inspection with Any
fn describe(value: &dyn Any) -> String {
    if let Some(n) = value.downcast_ref::<i32>() {
        format!("an i32: {n}")
    } else if let Some(s) = value.downcast_ref::<String>() {
        format!("a String: {s}")
    } else {
        "something else".to_string()
    }
}

fn main() {
    // Combine a trait with auto traits and lifetimes
    let job: Box<dyn Fn() -> u32 + Send + Sync + 'static> = Box::new(|| 7);
    let shown: &dyn Debug = &vec![1, 2];
    println!("{} {shown:?}", job());

    // Trait upcasting: dyn Dog -> dyn Animal
    let dog: Box<dyn Dog> = Box::new(Corgi);
    println!("{}", dog.bark());
    let animal: Box<dyn Animal> = dog;
    println!("{}", animal.name());

    println!("{}", describe(&42));
    println!("{}", describe(&String::from("hi")));
    println!("{}", describe(&1.5));
}
```

### The enum alternative

When the set of types is closed and known, an enum is often simpler and faster than `dyn Trait`: no allocation, no vtable, exhaustive matching.

```rust
enum Shape {
    Circle(f64),
    Square(f64),
}

impl Shape {
    fn area(&self) -> f64 {
        match self {
            Shape::Circle(r) => std::f64::consts::PI * r * r,
            Shape::Square(s) => s * s,
        }
    }
}

fn main() {
    let shapes = [Shape::Circle(1.0), Shape::Square(2.0)];
    println!("{:.2}", shapes.iter().map(Shape::area).sum::<f64>());
}
```

Rule of thumb: **enum** for a closed set you control, **generics** for speed with an open set known at compile time, **`dyn Trait`** for an open set chosen at runtime (plugins, callbacks, heterogeneous collections).

---

## 34. Advanced Traits

### Fully qualified syntax

When several traits (or the type itself) define the same method name:

```rust
trait Pilot {
    fn fly(&self) -> &'static str;
}

trait Wizard {
    fn fly(&self) -> &'static str;
}

trait Named {
    fn name() -> &'static str;       // associated function: no `self`
}

struct Human;

impl Pilot for Human {
    fn fly(&self) -> &'static str { "This is your captain speaking." }
}

impl Wizard for Human {
    fn fly(&self) -> &'static str { "Up!" }
}

impl Named for Human {
    fn name() -> &'static str { "human (trait)" }
}

impl Human {
    fn fly(&self) -> &'static str { "*waves arms*" }
    fn name() -> &'static str { "human (inherent)" }
}

fn main() {
    let h = Human;
    println!("{}", h.fly());                     // inherent methods win
    println!("{}", Pilot::fly(&h));
    println!("{}", <Human as Wizard>::fly(&h));  // fully qualified
    println!("{}", Human::name());
    println!("{}", <Human as Named>::name());
}
```

### The orphan rule and the newtype pattern

You may implement a trait for a type only if **the trait or the type is defined in your crate**. This keeps two crates from providing conflicting implementations. To implement a foreign trait on a foreign type, wrap the type:

```rust
use std::fmt;

// Cannot `impl fmt::Display for Vec<String>`: both are foreign.
struct Csv(Vec<String>);

impl fmt::Display for Csv {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{}", self.0.join(","))
    }
}

fn main() {
    println!("{}", Csv(vec!["a".into(), "b".into()]));
}
```

### Generic traits with default type parameters

`Add` is declared as `trait Add<Rhs = Self>`, so you can overload for different right-hand types:

```rust
use std::ops::Add;

#[derive(Debug, Clone, Copy)]
struct Millimeters(u32);
#[derive(Debug, Clone, Copy)]
struct Meters(u32);

impl Add for Millimeters {                    // Rhs defaults to Self
    type Output = Millimeters;
    fn add(self, rhs: Millimeters) -> Millimeters {
        Millimeters(self.0 + rhs.0)
    }
}

impl Add<Meters> for Millimeters {            // a second impl with a different Rhs
    type Output = Millimeters;
    fn add(self, rhs: Meters) -> Millimeters {
        Millimeters(self.0 + rhs.0 * 1000)
    }
}

fn main() {
    println!("{:?}", Millimeters(5) + Millimeters(5) + Meters(2));
}
```

### Marker traits and sealed traits

```rust
// Marker trait: no methods; it only tags types.
trait Validated {}

// Sealed trait: public to use, impossible to implement outside this crate.
mod sealed {
    pub trait Sealed {}
}

pub trait Format: sealed::Sealed {
    fn extension(&self) -> &'static str;
}

pub struct Json;
pub struct Toml;

impl sealed::Sealed for Json {}
impl sealed::Sealed for Toml {}
impl Format for Json { fn extension(&self) -> &'static str { "json" } }
impl Format for Toml { fn extension(&self) -> &'static str { "toml" } }

struct Checked(String);
impl Validated for Checked {}

fn store<T: Validated>(_value: &T) -> &'static str {
    "stored"
}

fn main() {
    println!("{} {} {}", Json.extension(), Toml.extension(), store(&Checked("ok".into())));
}
```

Sealing lets you add methods to a public trait later without it being a breaking change.

### Generic associated types (GATs)

An associated type can have its own generic parameters, most usefully a lifetime. The classic use is a *lending iterator*, whose items borrow from the iterator itself (impossible with `Iterator`):

```rust
trait LendingIterator {
    type Item<'a>
    where
        Self: 'a;

    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>>;
}

// Overlapping *mutable* windows over a slice.
struct WindowsMut<'s, T> {
    slice: &'s mut [T],
    start: usize,
    size: usize,
}

impl<'s, T> LendingIterator for WindowsMut<'s, T> {
    type Item<'a> = &'a mut [T]
    where
        Self: 'a;

    fn next<'a>(&'a mut self) -> Option<Self::Item<'a>> {
        let end = self.start + self.size;
        if end > self.slice.len() {
            return None;
        }
        let window = &mut self.slice[self.start..end];
        self.start += 1;
        Some(window)
    }
}

fn main() {
    let mut data = [1, 2, 3, 4, 5];
    let mut windows = WindowsMut { slice: &mut data, start: 0, size: 2 };
    while let Some(w) = windows.next() {
        w[1] += w[0];                    // running sum, in place
    }
    println!("{data:?}");                // [1, 3, 6, 10, 15]
}
```

### Higher-ranked trait bounds (HRTB)

`for<'a>` means "for **every** lifetime `'a`". It is needed when a closure must accept references whose lifetime the caller cannot name:

```rust
// `f` must work for a reference of ANY lifetime, including one to a local
// variable created inside this function.
fn with_local<F>(f: F) -> String
where
    F: for<'a> Fn(&'a str) -> &'a str,
{
    let local = String::from("  padded  ");
    f(&local).to_string()
}

fn main() {
    println!("[{}]", with_local(|s| s.trim()));
    println!("[{}]", with_local(str::trim_start));
}
```

Plain `Fn(&str) -> &str` is sugar for exactly this `for<'a>` form; you need to write it out only in more complex bounds.

### `impl Trait` and precise capturing

In edition 2024, a returned `impl Trait` is assumed to borrow from **all** generic parameters in scope, including lifetimes. Use `use<..>` to state precisely what it captures:

```rust
// Without `+ use<T>`, the result would be tied to the borrow of `items`.
fn indices<T>(items: &[T]) -> impl Iterator<Item = usize> + use<T> {
    let n = items.len();
    0..n
}

fn main() {
    let it = {
        let v = vec!['a', 'b', 'c'];
        indices(&v)                 // `v` is dropped here; the iterator lives on
    };
    println!("{:?}", it.collect::<Vec<_>>());
}
```

### Not on stable yet

Useful to recognize in nightly code and discussions: **specialization** (overlapping impls with a more specific one winning), **trait aliases**, **`impl Trait` in type aliases** (TAIT), **generators** (`gen` blocks), and **const traits**.

---

## 35. Advanced Types

### Newtypes and type aliases

```rust
// Newtype: a distinct type with zero runtime cost.
#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
struct Meters(f64);
#[derive(Debug, Clone, Copy, PartialEq, PartialOrd)]
struct Seconds(f64);

fn speed(distance: Meters, time: Seconds) -> f64 {
    distance.0 / time.0
}

// Type alias: just another name, NOT a new type.
type Kilometers = f64;
type Callback = Box<dyn Fn(&str) -> Result<(), String> + Send>;
type Result<T, E = std::io::Error> = std::result::Result<T, E>;   // the io::Result idiom

fn run(cb: &Callback) -> Result<(), String> {
    cb("event")
}

fn main() {
    println!("{}", speed(Meters(100.0), Seconds(9.58)));
    // speed(Seconds(9.58), Meters(100.0));   // ❌ mismatched types: caught at compile time

    let k: Kilometers = 5.0;
    let plain: f64 = k;                        // interchangeable
    let cb: Callback = Box::new(|s| if s.is_empty() { Err("empty".into()) } else { Ok(()) });
    println!("{plain} {:?}", run(&cb));
}
```

### Dynamically sized types and `?Sized`

Most types have a size known at compile time (`Sized`). `str`, `[T]`, and `dyn Trait` do not: they are **dynamically sized types** (DSTs) and can only be used behind a pointer, which becomes a *fat pointer* carrying the length or vtable.

```rust
use std::fmt::Debug;
use std::mem::size_of;

// Generic parameters are implicitly `T: Sized`. `?Sized` relaxes that,
// so T can be `str`, `[i32]`, or `dyn Debug`.
fn show<T: ?Sized + Debug>(value: &T) {
    println!("{value:?}");
}

fn main() {
    show("a str");                 // T = str
    show(&[1, 2, 3][..]);          // T = [i32]
    show(&42);                     // T = i32

    println!("{}", size_of::<&u8>());              // 8: thin pointer
    println!("{}", size_of::<&[u8]>());            // 16: pointer + length
    println!("{}", size_of::<&str>());             // 16: pointer + length
    println!("{}", size_of::<&dyn Debug>());       // 16: pointer + vtable
    println!("{}", size_of::<Box<dyn Debug>>());   // 16

    // Niche optimization: None is represented by the null pointer
    println!("{}", size_of::<Option<Box<i32>>>()); // 8
    println!("{}", size_of::<Option<&u8>>());      // 8

    // Zero-sized types take no space at all
    println!("{} {}", size_of::<()>(), size_of::<[u64; 0]>());
}
```

### `PhantomData` and the typestate pattern

Encode an object's **state** in its type so that invalid operations do not compile:

```rust
use std::marker::PhantomData;

// States: zero-sized marker types
struct Closed;
struct Open;

struct Connection<State> {
    addr: String,
    sent: usize,
    _state: PhantomData<State>,      // "uses" the parameter without storing anything
}

impl Connection<Closed> {
    fn new(addr: &str) -> Self {
        Connection { addr: addr.to_string(), sent: 0, _state: PhantomData }
    }

    // Consumes the closed connection and returns an open one.
    fn open(self) -> Connection<Open> {
        println!("connecting to {}", self.addr);
        Connection { addr: self.addr, sent: self.sent, _state: PhantomData }
    }
}

impl Connection<Open> {
    fn send(&mut self, msg: &str) {
        self.sent += msg.len();
    }

    fn close(self) -> Connection<Closed> {
        println!("closed after {} bytes", self.sent);
        Connection { addr: self.addr, sent: self.sent, _state: PhantomData }
    }
}

fn main() {
    let conn = Connection::new("10.0.0.1:443");
    // conn.send("hi");              // ❌ no method `send` on Connection<Closed>

    let mut conn = conn.open();
    conn.send("hello");
    let conn = conn.close();
    // conn.send("again");           // ❌ closed again
    let _ = conn;
}
```

`PhantomData<T>` is also used in unsafe code to tell the compiler that a type logically owns a `T` or borrows for a lifetime `'a` (which affects drop checking and variance).

### The never type `!`

`!` is the type of expressions that never produce a value: `panic!()`, `return`, `break`, `continue`, `loop {}` without `break`, `std::process::exit()`. It coerces to any type, which is why this compiles:

```rust
fn main() {
    let inputs = ["1", "x", "3"];
    let mut total = 0;
    for s in inputs {
        let n: i32 = match s.parse() {
            Ok(n) => n,
            Err(_) => continue,      // type `!` coerces to i32
        };
        total += n;
    }
    println!("{total}");

    // An enum with no variants can never be constructed.
    // Result<T, Infallible> therefore can never be Err.
    let always: Result<u8, std::convert::Infallible> = Ok(1);
    let Ok(value) = always;          // irrefutable: the compiler knows Err is impossible
    println!("{value}");
}
```

### Variance in one table

Variance decides when a longer lifetime may stand in for a shorter one.

| Type | In `'a` | In `T` | Intuition |
|---|---|---|---|
| `&'a T` | covariant | covariant | A longer-lived reference can be used where a shorter one is expected |
| `&'a mut T` | covariant | **invariant** | You could write a shorter-lived value through it |
| `Box<T>`, `Vec<T>`, `Option<T>` | — | covariant | They own `T` |
| `Cell<T>`, `RefCell<T>`, `Mutex<T>` | — | **invariant** | Interior mutability |
| `fn(T) -> U` | — | **contravariant** in `T`, covariant in `U` | A function accepting more can stand in for one accepting less |
| `*const T` / `*mut T` | — | covariant / invariant | |

You mostly meet variance as the error "lifetime may not live long enough" involving `&mut` or `Cell`.

---

## 36. Const Evaluation and Const Generics

### `const fn` and compile-time computation

```rust
const fn factorial(n: u64) -> u64 {
    let mut result = 1;
    let mut i = 2;
    while i <= n {                  // `for` is not available in const fn yet
        result *= i;
        i += 1;
    }
    result
}

const FACT_10: u64 = factorial(10);           // computed by the compiler

// Build a lookup table at compile time
const SQUARES: [u32; 16] = {
    let mut table = [0; 16];
    let mut i = 0;
    while i < 16 {
        table[i] = (i * i) as u32;
        i += 1;
    }
    table
};

// Compile-time assertions: the build fails if they do not hold
const _: () = assert!(size_of::<usize>() >= 4, "need at least a 32-bit target");
const _: () = assert!(FACT_10 == 3_628_800);

fn main() {
    println!("{FACT_10} {}", SQUARES[12]);
    println!("{}", factorial(5));             // const fn also works at runtime

    // Inline const block: force compile-time evaluation inside an expression
    let big = const { factorial(15) };
    println!("{big}");
}
```

### Const generics

Types and functions can be generic over **values** (integers, `bool`, `char`):

```rust
#[derive(Debug, Clone, Copy, PartialEq)]
struct Matrix<const R: usize, const C: usize> {
    data: [[f64; C]; R],
}

impl<const R: usize, const C: usize> Matrix<R, C> {
    fn zero() -> Self {
        Matrix { data: [[0.0; C]; R] }
    }

    fn transpose(&self) -> Matrix<C, R> {
        let mut out = Matrix::<C, R>::zero();
        for r in 0..R {
            for c in 0..C {
                out.data[c][r] = self.data[r][c];
            }
        }
        out
    }

    // Dimensions are checked by the type system: (R x C) * (C x K) = (R x K)
    fn mul<const K: usize>(&self, rhs: &Matrix<C, K>) -> Matrix<R, K> {
        let mut out = Matrix::<R, K>::zero();
        for r in 0..R {
            for k in 0..K {
                out.data[r][k] = (0..C).map(|c| self.data[r][c] * rhs.data[c][k]).sum();
            }
        }
        out
    }
}

impl<const N: usize> Matrix<N, N> {          // only square matrices
    fn identity() -> Self {
        let mut m = Self::zero();
        for i in 0..N {
            m.data[i][i] = 1.0;
        }
        m
    }
}

// The array length is inferred from how the result is used.
fn first_n<const N: usize>(slice: &[i32]) -> Option<[i32; N]> {
    slice.get(..N)?.try_into().ok()
}

fn main() {
    let a = Matrix::<2, 3> { data: [[1.0, 2.0, 3.0], [4.0, 5.0, 6.0]] };
    let b = a.transpose();                   // Matrix<3, 2>
    let c = a.mul(&b);                       // Matrix<2, 2>
    // a.mul(&a);                            // ❌ expected Matrix<3, _>, found Matrix<2, 3>
    println!("{:?}", c.data);
    println!("{}", c.mul(&Matrix::identity()) == c);

    if let Some([x, y]) = first_n(&[10, 20, 30]) {   // N = 2
        println!("{x} {y}");
    }
}
```

---

## 37. Declarative Macros

Macros generate code at compile time. `macro_rules!` macros work by **pattern matching on syntax**.

```rust
// A map literal: hashmap! { "a" => 1, "b" => 2 }
macro_rules! hashmap {
    () => {
        ::std::collections::HashMap::new()
    };
    ($($key:expr => $value:expr),+ $(,)?) => {{
        let mut map = ::std::collections::HashMap::new();
        $( map.insert($key, $value); )+
        map
    }};
}

// Recursion: maximum!(a, b, c, ...)
macro_rules! maximum {
    ($x:expr) => { $x };
    ($x:expr, $($rest:expr),+) => {{
        let a = $x;
        let b = maximum!($($rest),+);
        if a > b { a } else { b }
    }};
}

// Implement a trait for many types at once
trait Zero {
    fn zero() -> Self;
    fn is_zero(&self) -> bool;
}

macro_rules! impl_zero {
    ($($t:ty),* $(,)?) => {
        $(
            impl Zero for $t {
                fn zero() -> Self { 0 as $t }
                fn is_zero(&self) -> bool { *self == 0 as $t }
            }
        )*
    };
}

impl_zero!(i32, u64, f64);

// Generate a struct plus helper code
macro_rules! make_struct {
    ($name:ident { $($field:ident : $ty:ty),* $(,)? }) => {
        #[derive(Debug, Default)]
        struct $name {
            $($field: $ty),*
        }

        impl $name {
            fn field_names() -> &'static [&'static str] {
                &[$(stringify!($field)),*]
            }
        }
    };
}

make_struct!(Config { host: String, port: u16, verbose: bool });

fn main() {
    let m = hashmap! { "one" => 1, "two" => 2, };
    let empty: std::collections::HashMap<u8, u8> = hashmap!();
    println!("{:?} {}", m.get("two"), empty.len());

    println!("{}", maximum!(3, 9, 4));
    println!("{} {}", i32::zero(), 0.0_f64.is_zero());
    println!("{:?} {:?}", Config::field_names(), Config::default());
}
```

### Fragment specifiers

| Specifier | Matches | Example |
|---|---|---|
| `expr` | An expression | `1 + 2`, `foo()` |
| `ident` | An identifier | `x`, `MyType` |
| `ty` | A type | `Vec<u8>`, `&str` |
| `pat` | A pattern | `Some(x)`, `1..=5` |
| `stmt` | A statement | `let x = 1` |
| `block` | A block | `{ ... }` |
| `item` | An item | `fn f() {}`, `struct S;` |
| `path` | A path | `std::fmt::Debug` |
| `tt` | A single token tree | Anything; the most flexible |
| `literal` | A literal | `42`, `"hi"` |
| `lifetime` | A lifetime | `'a` |
| `meta` | Attribute contents | `derive(Debug)` |
| `vis` | A visibility qualifier (maybe empty) | `pub`, `pub(crate)` |

Repetition: `$( ... ),*` (zero or more, comma separated), `$( ... );+` (one or more, semicolon separated), `$( ... )?` (optional).

### Hygiene, scoping, and exporting

```rust
macro_rules! swap {
    ($a:expr, $b:expr) => {{
        let tmp = $a;        // this `tmp` cannot clash with a caller's `tmp` (hygiene)
        $a = $b;
        $b = tmp;
    }};
}

fn main() {
    let mut tmp = 1;
    let mut other = 2;
    swap!(tmp, other);
    println!("{tmp} {other}");   // 2 1
}
```

- A `macro_rules!` macro is visible only **after** its definition in the file (textual scoping).
- `#[macro_export]` exports it at the crate root for other crates.
- Inside an exported macro, refer to your own crate's items with `$crate::path::Item`.
- Debug with `cargo expand` to see the generated code.

### Built-in macros worth knowing

| Macro | Purpose |
|---|---|
| `println!`, `eprintln!`, `format!`, `write!`, `writeln!` | Formatting |
| `vec!`, `matches!`, `dbg!` | Everyday helpers |
| `assert!`, `assert_eq!`, `assert_ne!`, `debug_assert!` | Assertions |
| `panic!`, `todo!`, `unimplemented!`, `unreachable!` | Diverging placeholders |
| `include_str!`, `include_bytes!` | Embed a file in the binary |
| `env!`, `option_env!` | Read environment variables at **compile** time |
| `concat!`, `stringify!` | Build string literals from tokens |
| `file!`, `line!`, `column!`, `module_path!` | Source location |
| `cfg!`, `compile_error!` | Conditional compilation |
| `thread_local!` | Thread-local statics |

---

## 38. Procedural Macros

Procedural macros are Rust functions that run **inside the compiler**, take a token stream, and return a token stream. There are three kinds:

| Kind | Looks like | Example |
|---|---|---|
| Derive | `#[derive(Serialize)]` | Adds an impl for a struct or enum |
| Attribute | `#[tokio::main]`, `#[get("/")]` | Rewrites the item it is attached to |
| Function-like | `sql!(SELECT ...)`, `html! { ... }` | A custom DSL |

They must live in their own crate:

```toml
# describe_macros/Cargo.toml
[package]
name = "describe_macros"
version = "0.1.0"
edition = "2024"

[lib]
proc-macro = true

[dependencies]
syn = { version = "2", features = ["full"] }   # parse Rust code
quote = "1"                                    # generate Rust code
proc-macro2 = "1"
```

```rust
// describe_macros/src/lib.rs
use proc_macro::TokenStream;
use quote::quote;
use syn::{parse_macro_input, Data, DeriveInput, Fields, ItemFn};

/// `#[derive(Describe)]`: generates `fn describe() -> String` listing the field names.
#[proc_macro_derive(Describe)]
pub fn derive_describe(input: TokenStream) -> TokenStream {
    let input = parse_macro_input!(input as DeriveInput);
    let name = &input.ident;
    let (impl_generics, ty_generics, where_clause) = input.generics.split_for_impl();

    let fields: Vec<String> = match &input.data {
        Data::Struct(s) => match &s.fields {
            Fields::Named(named) => named
                .named
                .iter()
                .map(|f| f.ident.as_ref().unwrap().to_string())
                .collect(),
            _ => Vec::new(),
        },
        _ => {
            // Report a proper compiler error, pointing at the offending type
            return syn::Error::new_spanned(name, "Describe supports only structs")
                .to_compile_error()
                .into();
        }
    };

    let expanded = quote! {
        impl #impl_generics Describe for #name #ty_generics #where_clause {
            fn describe() -> String {
                let fields: &[&str] = &[#(#fields),*];
                format!("{} {{ {} }}", stringify!(#name), fields.join(", "))
            }
        }
    };
    expanded.into()
}

/// `#[timed]`: wraps a function and prints how long each call took.
#[proc_macro_attribute]
pub fn timed(_attr: TokenStream, item: TokenStream) -> TokenStream {
    let ItemFn { attrs, vis, sig, block } = parse_macro_input!(item as ItemFn);
    let name = sig.ident.to_string();

    quote! {
        #(#attrs)*
        #vis #sig {
            let __start = ::std::time::Instant::now();
            let __result = (move || #block)();
            eprintln!("{} took {:?}", #name, __start.elapsed());
            __result
        }
    }
    .into()
}

/// `make_answer!()`: a function-like macro that defines a function.
#[proc_macro]
pub fn make_answer(_input: TokenStream) -> TokenStream {
    "fn answer() -> u32 { 42 }".parse().unwrap()
}
```

Using them from another crate:

```rust
// app/src/main.rs   (Cargo.toml: describe_macros = { path = "../describe_macros" })
use describe_macros::{make_answer, timed, Describe};

pub trait Describe {
    fn describe() -> String;
}

#[derive(Describe)]
#[allow(dead_code)]
struct User {
    name: String,
    age: u8,
}

#[timed]
fn slow_sum(n: u64) -> u64 {
    (0..n).sum()
}

make_answer!();

fn main() {
    println!("{}", User::describe());      // User { name, age }
    println!("{}", slow_sum(1_000_000));   // also prints: slow_sum took ...
    println!("{}", answer());
}
```

Tips:

- `syn` parses tokens into a syntax tree; `quote!` turns templates back into tokens (`#var` interpolates, `#(#items),*` repeats).
- Real derive macros refer to their trait by absolute path (`::my_crate::Describe`) so they work regardless of the caller's imports.
- Use `cargo expand` to inspect output, and the `trybuild` crate to test error messages.
- Proc macros slow down compilation; reach for `macro_rules!` or generics first.

---

## 39. Unsafe Rust

`unsafe` does **not** turn off the borrow checker. It unlocks exactly five extra abilities, and makes *you* responsible for upholding the rules the compiler can no longer check:

1. Dereference a raw pointer
2. Call an `unsafe` function or method
3. Access or modify a mutable static
4. Implement an `unsafe` trait
5. Access fields of a `union`

### Raw pointers

```rust
fn main() {
    let mut x = 10;

    // Creating raw pointers is safe; dereferencing them is not.
    let p_const: *const i32 = &raw const x;
    let p_mut: *mut i32 = &raw mut x;

    unsafe {
        *p_mut += 1;
        println!("{} {}", *p_const, *p_mut);
    }

    // Pointer arithmetic
    let arr = [1u32, 2, 3, 4];
    let p = arr.as_ptr();
    unsafe {
        println!("{}", *p.add(2));          // 3
        println!("{}", p.add(1).read());    // 2
    }

    // Raw pointers can be null and are neither Send nor Sync
    let null: *const u8 = std::ptr::null();
    println!("{} {:p}", null.is_null(), p);

    // Safe conversion back to a reference, with a null check
    let maybe: Option<&i32> = unsafe { p_const.as_ref() };
    println!("{maybe:?}");
}
```

### Unsafe functions and safe abstractions

The goal of unsafe code is to build a **safe API** on top of it: callers cannot cause undefined behavior no matter what they do.

```rust
/// Returns the element at `index` without a bounds check.
///
/// # Safety
///
/// `index` must be less than `slice.len()`.
unsafe fn get_unchecked_copy<T: Copy>(slice: &[T], index: usize) -> T {
    // Edition 2024: the body of an `unsafe fn` is not implicitly an unsafe block.
    unsafe { *slice.as_ptr().add(index) }
}

/// A safe wrapper around unsafe code (this is how std implements it).
fn split_at_mut<T>(slice: &mut [T], mid: usize) -> (&mut [T], &mut [T]) {
    let len = slice.len();
    let ptr = slice.as_mut_ptr();
    assert!(mid <= len, "mid out of bounds");

    // SAFETY: `mid <= len`, so both ranges lie inside the original slice,
    // and they do not overlap, so the two `&mut` never alias.
    unsafe {
        (
            std::slice::from_raw_parts_mut(ptr, mid),
            std::slice::from_raw_parts_mut(ptr.add(mid), len - mid),
        )
    }
}

fn main() {
    let v = [10, 20, 30];
    // SAFETY: 1 < v.len()
    let second = unsafe { get_unchecked_copy(&v, 1) };
    println!("{second}");

    let mut data = [1, 2, 3, 4, 5];
    let (a, b) = split_at_mut(&mut data, 2);
    a[0] = 100;
    b[0] = 300;
    println!("{data:?}");
}
```

Convention: every `unsafe` block gets a `// SAFETY:` comment explaining why it is sound, and every `unsafe fn` documents its requirements under `# Safety`.

### `MaybeUninit`: working with uninitialized memory

```rust
use std::mem::MaybeUninit;

/// A fixed-capacity stack stored inline, with no heap allocation.
struct ArrayStack<T, const N: usize> {
    items: [MaybeUninit<T>; N],
    len: usize,                       // invariant: items[..len] are initialized
}

impl<T, const N: usize> ArrayStack<T, N> {
    fn new() -> Self {
        ArrayStack { items: [const { MaybeUninit::uninit() }; N], len: 0 }
    }

    fn push(&mut self, value: T) -> Result<(), T> {
        if self.len == N {
            return Err(value);        // full: hand the value back
        }
        self.items[self.len].write(value);
        self.len += 1;
        Ok(())
    }

    fn pop(&mut self) -> Option<T> {
        if self.len == 0 {
            return None;
        }
        self.len -= 1;
        // SAFETY: the slot at `len` was initialized by `push`, and decrementing
        // `len` first means it will never be read or dropped again.
        Some(unsafe { self.items[self.len].assume_init_read() })
    }
}

impl<T, const N: usize> Drop for ArrayStack<T, N> {
    fn drop(&mut self) {
        for slot in &mut self.items[..self.len] {
            // SAFETY: slots below `len` are initialized.
            unsafe { slot.assume_init_drop() };
        }
    }
}

fn main() {
    let mut s: ArrayStack<String, 2> = ArrayStack::new();
    s.push("a".into()).unwrap();
    s.push("b".into()).unwrap();
    println!("{:?}", s.push("c".into()));     // Err("c")
    println!("{:?} {}", s.pop(), s.len);
}
```

### Unions, `transmute`, and unsafe traits

```rust
#[repr(C)]
union IntOrFloat {
    i: u32,
    f: f32,
}

struct Handle(*mut u8);

impl Handle {
    fn is_null(&self) -> bool {
        self.0.is_null()
    }
}

// SAFETY: the pointer is only an opaque token here; we never dereference it,
// so moving a Handle to another thread cannot cause a data race.
unsafe impl Send for Handle {}

fn main() {
    let u = IntOrFloat { f: 1.0 };
    // SAFETY: both fields are plain 4-byte values; every bit pattern is a valid u32.
    println!("{:#x}", unsafe { u.i });               // 0x3f800000

    // transmute reinterprets bits. It is the most dangerous tool in the box.
    let bits: u32 = unsafe { std::mem::transmute::<f32, u32>(1.0) };
    println!("{:#x} {:#x}", bits, 1.0_f32.to_bits()); // prefer the safe method

    let h = Handle(std::ptr::null_mut());
    std::thread::spawn(move || println!("{}", h.is_null())).join().unwrap();
}
```

### Mutable statics

`static mut` is nearly impossible to use correctly, and taking a reference to one is an error in edition 2024. Use an atomic, a `Mutex`, or `LazyLock` instead:

```rust
use std::sync::atomic::{AtomicU32, Ordering};
use std::sync::Mutex;

static COUNTER: AtomicU32 = AtomicU32::new(0);
static LOG: Mutex<Vec<String>> = Mutex::new(Vec::new());

fn main() {
    COUNTER.fetch_add(1, Ordering::Relaxed);
    LOG.lock().unwrap().push("started".into());
    println!("{} {:?}", COUNTER.load(Ordering::Relaxed), LOG.lock().unwrap());
}
```

### Undefined behavior you must never cause

- Dereferencing a dangling, null, or misaligned pointer
- Creating a `&mut T` that aliases any other live reference to the same data
- Mutating data behind a `&T` (unless it is inside an `UnsafeCell`)
- Reading uninitialized memory
- Producing an invalid value: a `bool` other than 0 or 1, an invalid `char` or enum discriminant, a null reference or `Box`
- Data races
- Unwinding (panicking) across a non-unwinding FFI boundary

### Tools for unsafe code

| Tool | What it finds |
|---|---|
| **Miri** (`cargo +nightly miri test`) | Undefined behavior, by interpreting your tests |
| AddressSanitizer / ThreadSanitizer (`-Zsanitizer=address`) | Memory errors and data races at runtime |
| `cargo fuzz` | Crashes from random inputs |
| `loom` | Concurrency bugs, by exploring thread interleavings |
| `cargo geiger` | How much unsafe code your dependencies contain |

---

## 40. FFI: Talking to C

### Calling C from Rust

```rust
use std::ffi::{c_char, c_int, c_void, CStr, CString};

// Edition 2024: extern blocks are `unsafe extern`. Individual items can be
// declared `safe` when calling them can never cause undefined behavior.
unsafe extern "C" {
    safe fn abs(x: c_int) -> c_int;
    fn strlen(s: *const c_char) -> usize;
    fn atoi(s: *const c_char) -> c_int;
    fn qsort(
        base: *mut c_void,
        count: usize,
        size: usize,
        compare: extern "C" fn(*const c_void, *const c_void) -> c_int,
    );
}

// A Rust function with the C calling convention, usable as a C callback
extern "C" fn compare_i32(a: *const c_void, b: *const c_void) -> c_int {
    // SAFETY: qsort passes pointers to two valid elements of the i32 array.
    let (a, b) = unsafe { (*(a as *const i32), *(b as *const i32)) };
    a.cmp(&b) as c_int
}

fn main() {
    println!("{}", abs(-3));                      // no unsafe block needed

    // Rust strings are not NUL-terminated; CString adds the terminator.
    let text = CString::new("12345").expect("no interior NUL bytes");
    // SAFETY: `text` is a valid NUL-terminated string that outlives both calls.
    let (len, number) = unsafe { (strlen(text.as_ptr()), atoi(text.as_ptr())) };
    println!("{len} {number}");

    // Borrow a C string as &CStr, then convert to &str
    let borrowed: &CStr = unsafe { CStr::from_ptr(text.as_ptr()) };
    println!("{:?}", borrowed.to_str());

    let mut nums = [5, 2, 9, 1];
    // SAFETY: the pointer, count, and element size describe `nums` exactly.
    unsafe {
        qsort(nums.as_mut_ptr().cast(), nums.len(), size_of::<i32>(), compare_i32);
    }
    println!("{nums:?}");
}
```

### Exposing Rust to C

```toml
# Cargo.toml
[lib]
crate-type = ["cdylib", "staticlib"]    # .so/.dll/.dylib and .a
```

```rust
#[repr(C)]                               // C-compatible field layout
pub struct Point {
    pub x: f64,
    pub y: f64,
}

#[unsafe(no_mangle)]                     // keep the symbol name `point_length`
pub extern "C" fn point_length(p: Point) -> f64 {
    (p.x * p.x + p.y * p.y).sqrt()
}

// Opaque handle pattern: C only ever sees a pointer.
pub struct Counter {
    n: u64,
}

#[unsafe(no_mangle)]
pub extern "C" fn counter_new() -> *mut Counter {
    Box::into_raw(Box::new(Counter { n: 0 }))     // give ownership to C
}

/// # Safety
/// `c` must be a live pointer returned by `counter_new`.
#[unsafe(no_mangle)]
pub unsafe extern "C" fn counter_increment(c: *mut Counter) -> u64 {
    let counter = unsafe { &mut *c };
    counter.n += 1;
    counter.n
}

/// # Safety
/// `c` must come from `counter_new` and must not be used afterwards.
#[unsafe(no_mangle)]
pub unsafe extern "C" fn counter_free(c: *mut Counter) {
    if !c.is_null() {
        drop(unsafe { Box::from_raw(c) });        // take ownership back and free
    }
}
```

The matching C header:

```c
typedef struct { double x; double y; } Point;
typedef struct Counter Counter;          /* opaque */

double   point_length(Point p);
Counter *counter_new(void);
uint64_t counter_increment(Counter *c);
void     counter_free(Counter *c);
```

### FFI rules of thumb

- Only `#[repr(C)]` types, primitives, and raw pointers cross the boundary. Never `String`, `Vec`, `&str`, or trait objects.
- Whoever allocates must free: pair every `into_raw` with a `from_raw` on the same side.
- Do not let a panic escape an `extern "C"` function (it aborts the process); catch it with `std::panic::catch_unwind` if needed.
- Generate bindings instead of writing them by hand:

| Tool | Direction |
|---|---|
| `bindgen` | C/C++ headers → Rust declarations |
| `cbindgen` | Rust → C/C++ headers |
| `cc` | Compile bundled C/C++ from `build.rs` |
| `cxx` | Safe C++ ↔ Rust interop |
| `PyO3` + `maturin` | Python extensions in Rust |
| `napi-rs` | Node.js add-ons |
| `uniffi` | Kotlin, Swift, Python bindings |
| `wasm-bindgen` | JavaScript ↔ Rust (WebAssembly) |

---

## 41. Inline Assembly and SIMD

Rust lets you drop down to machine instructions when nothing else will do. Reach for the tools in this order:

1. **Plain Rust.** The optimizer is very good; integer methods such as `count_ones` already compile to single instructions.
2. **Intrinsics** (`std::arch`): one function per CPU instruction, type-checked, portable across compilers.
3. **Inline assembly** (`asm!`): for instructions with no intrinsic, system calls, context switches, boot code, and exact control over registers.

All examples in this section are for **x86-64** and are guarded with `#[cfg(target_arch = ...)]`, so they still compile (to nothing) elsewhere. `asm!` itself is stable on x86, x86-64, ARM, AArch64, RISC-V, and several other architectures, each with its own mnemonics and register names.

### First, check whether you need it at all

```rust
fn main() {
    let x: u32 = 0b0000_1111_0000_0000_0000_0000_1010_0000;

    // Each of these becomes one instruction on CPUs that have it
    println!("{}", x.count_ones());                        // popcnt   -> 6
    println!("{}", x.leading_zeros());                     // lzcnt    -> 4
    println!("{}", x.trailing_zeros());                    // tzcnt    -> 5
    println!("{:#x}", x.rotate_left(8));                   // rol
    println!("{:#x}", x.swap_bytes());                     // bswap
    println!("{:#x}", x.reverse_bits());

    // Carry and wide multiplication, without assembly
    println!("{:?}", 200u8.overflowing_add(100));          // (44, true)
    let wide = u64::MAX as u128 * 2;                       // one `mul`: 64 x 64 -> 128 bits
    println!("{} {}", (wide >> 64) as u64, wide as u64);
}
```

### `asm!` basics

```rust
use std::arch::asm;

#[cfg(target_arch = "x86_64")]
fn add(a: u64, b: u64) -> u64 {
    let result: u64;
    // SAFETY: the code reads two registers and writes one; it touches no memory.
    unsafe {
        asm!(
            "mov {out}, {a}",              // one string per instruction
            "add {out}, {b}",
            a = in(reg) a,                 // input: any general-purpose register
            b = in(reg) b,
            out = out(reg) result,         // output: written to `result` afterwards
            options(pure, nomem, nostack), // promises that let the optimizer do more
        );
    }
    result
}

// The same function for 64-bit ARM: same macro, different instructions
#[cfg(target_arch = "aarch64")]
fn add(a: u64, b: u64) -> u64 {
    let result: u64;
    // SAFETY: as above.
    unsafe {
        asm!(
            "add {out}, {a}, {b}",
            a = in(reg) a,
            b = in(reg) b,
            out = out(reg) result,
            options(pure, nomem, nostack),
        );
    }
    result
}

// Always keep a portable fallback
#[cfg(not(any(target_arch = "x86_64", target_arch = "aarch64")))]
fn add(a: u64, b: u64) -> u64 {
    a + b
}

fn main() {
    println!("{}", add(40, 2));
}
```

How it works:

- The template strings use `{name}` placeholders, like `format!`. The compiler picks the registers and substitutes their names.
- On x86 the default is **Intel syntax** (`mov destination, source`). Add `options(att_syntax)` for AT&T syntax.
- `asm!` is always `unsafe`: the compiler cannot check what the instructions do.

### Operands, explicit registers, memory, and labels

```rust
#[cfg(target_arch = "x86_64")]
mod x86 {
    use std::arch::asm;

    /// Full 64 x 64 -> 128-bit multiplication.
    pub fn mul_wide(a: u64, b: u64) -> u128 {
        let lo: u64;
        let hi: u64;
        // SAFETY: `mul` reads rax and one operand and writes rax and rdx; both are declared.
        unsafe {
            asm!(
                "mul {b}",                    // rdx:rax = rax * b
                b = in(reg) b,
                inout("rax") a => lo,         // explicit register: input a, output lo
                out("rdx") hi,
                options(pure, nomem, nostack),
            );
        }
        ((hi as u128) << 64) | lo as u128
    }

    /// Number of set bits, using a template modifier and a late output.
    pub fn popcount32(x: u32) -> u32 {
        let count: u32;
        // SAFETY: register-only arithmetic.
        unsafe {
            asm!(
                "popcnt {out:e}, {x:e}",      // `:e` selects the 32-bit name (eax, not rax)
                x = in(reg) x,
                out = lateout(reg) count,     // lateout: may reuse an input register
                options(pure, nomem, nostack),
            );
        }
        count
    }

    /// The CPU timestamp counter.
    pub fn timestamp() -> u64 {
        let lo: u32;
        let hi: u32;
        // SAFETY: rdtsc only writes eax and edx.
        unsafe {
            asm!("rdtsc", out("eax") lo, out("edx") hi, options(nomem, nostack));
        }
        ((hi as u64) << 32) | lo as u64
    }

    /// Sum a slice with a hand-written loop: memory operands and local labels.
    pub fn sum(values: &[u64]) -> u64 {
        let mut total: u64 = 0;
        // SAFETY: the loop reads exactly `len` u64 values starting at `ptr`,
        // which is what the slice guarantees to be valid.
        unsafe {
            asm!(
                "test {len}, {len}",
                "jz 3f",                      // 3f = label 3, searching forward
                "2:",
                "add {total}, [{ptr}]",
                "add {ptr}, 8",
                "dec {len}",
                "jnz 2b",                     // 2b = label 2, searching backward
                "3:",
                ptr = inout(reg) values.as_ptr() => _,   // `=> _` : clobbered, result discarded
                len = inout(reg) values.len() => _,
                total = inout(reg) total,
                options(readonly, nostack),
            );
        }
        total
    }

    /// The 12-character CPU vendor string, via CPUID.
    pub fn vendor() -> String {
        let mut name = [0u8; 12];
        // SAFETY: rbx is reserved by the compiler, so it is saved and restored by hand.
        // The code writes 12 bytes through rdi, which points at a 12-byte buffer.
        unsafe {
            asm!(
                "push rbx",
                "cpuid",
                "mov [rdi], ebx",
                "mov [rdi + 4], edx",
                "mov [rdi + 8], ecx",
                "pop rbx",
                in("rdi") name.as_mut_ptr(),
                inout("eax") 0 => _,          // leaf 0
                out("ecx") _,
                out("edx") _,
            );
        }
        String::from_utf8_lossy(&name).into_owned()
    }

    /// A raw Linux system call: write(1, msg, len).
    #[cfg(target_os = "linux")]
    pub fn raw_write(msg: &[u8]) -> isize {
        let written: isize;
        // SAFETY: the kernel reads `len` bytes from a valid buffer. `syscall`
        // clobbers rcx and r11, which are declared.
        unsafe {
            asm!(
                "syscall",
                inlateout("rax") 1isize => written,   // syscall number in, result out
                in("rdi") 1usize,                     // file descriptor: stdout
                in("rsi") msg.as_ptr(),
                in("rdx") msg.len(),
                lateout("rcx") _,
                lateout("r11") _,
                options(nostack),
            );
        }
        written
    }
}

fn main() {
    #[cfg(target_arch = "x86_64")]
    {
        println!("{}", x86::mul_wide(u64::MAX, 2));          // 36893488147419103230
        println!("{}", x86::popcount32(0b1011_0110));        // 5
        println!("{} {}", x86::sum(&[1, 2, 3, 4]), x86::sum(&[]));   // 10 0
        println!("{}", x86::timestamp() > 0);
        println!("{}", x86::vendor());                       // e.g. GenuineIntel or AuthenticAMD
        #[cfg(target_os = "linux")]
        println!("{}", x86::raw_write(b"hello from a raw syscall\n"));   // 25 bytes written
    }
}
```

Operand kinds:

| Operand | Meaning |
|---|---|
| `in(reg) expr` | Load `expr` into a register before the code runs |
| `out(reg) place` | Store the register into `place` afterwards |
| `inout(reg) place` | Same register for input and output |
| `inout(reg) expr => place` | Same register; different input value and output place |
| `lateout(reg) place` / `inlateout(..)` | Like `out` / `inout`, but the register may be shared with an input: use when all inputs are read before the output is written |
| `out(reg) _` | Clobber: "this register is overwritten, discard it" |
| `in("rax") expr`, `out("xmm0") place` | A specific register instead of a class |
| `const EXPR` | Insert a compile-time constant into the template |
| `sym path` | Insert the symbol name of a function or static |
| `clobber_abi("C")` | Mark every register that a C function call may overwrite |

Register classes on x86-64 include `reg` (general purpose), `reg_abcd`, `reg_byte`, `xmm_reg`, `ymm_reg`, and `zmm_reg`. Template modifiers choose the register width: `{x:r}` 64-bit, `{x:e}` 32-bit, `{x:x}` 16-bit, `{x:l}` low 8 bits.

Options:

| Option | You promise that the code... |
|---|---|
| `pure` | has no side effects and its outputs depend only on its inputs (requires `nomem` or `readonly`) |
| `nomem` | neither reads nor writes memory |
| `readonly` | does not write memory |
| `nostack` | does not push to the stack or use the red zone |
| `preserves_flags` | leaves the status flags unchanged |
| `noreturn` | never returns (the block has type `!`) |
| `att_syntax` | *(not a promise)* uses AT&T syntax on x86 |
| `raw` | *(not a promise)* the template is passed through without `{}` parsing |

### Rules that keep `asm!` sound

- **Declare everything you touch.** Every register the code writes must be an output or a clobber. An undeclared clobber silently corrupts the surrounding Rust code.
- **Some registers are off limits** as operands: the stack pointer, and on x86-64 `rbx` (and the frame pointer `rbp`), which the compiler reserves. Save and restore them by hand, as `vendor()` does.
- **The status flags are assumed to be overwritten** unless you say `preserves_flags`.
- **Do not lie in `options`.** A wrong `pure`, `nomem`, or `nostack` is undefined behavior.
- **Leave the stack as you found it**, and do not jump out of the block.
- **Use numeric local labels** (`2:` with `2b` / `2f`). Avoid labels made only of the digits 0 and 1, which the assembler can misread as binary literals in Intel syntax.
- A pointer passed in a register does not keep its borrow alive: make sure the data outlives the block.
- When calling a function from assembly, add `clobber_abi("C")` and do not use `nostack`.

### `global_asm!` and naked functions

```rust
use std::arch::{global_asm, naked_asm};

// A whole function written in assembly, outside any Rust function.
#[cfg(all(target_arch = "x86_64", target_os = "linux"))]
global_asm!(
    ".global asm_triple",
    "asm_triple:",
    "lea rax, [rdi + rdi*2]",       // System V ABI: first argument in rdi, result in rax
    "ret",
);

#[cfg(all(target_arch = "x86_64", target_os = "linux"))]
unsafe extern "C" {
    safe fn asm_triple(x: u64) -> u64;
}

// A naked function: the compiler emits no prologue or epilogue, so the body
// must be a single naked_asm! block that handles the calling convention itself.
#[cfg(target_arch = "x86_64")]
#[unsafe(naked)]
extern "C" fn asm_add(a: u64, b: u64) -> u64 {
    naked_asm!(
        "lea rax, [rdi + rsi]",
        "ret",
    )
}

fn main() {
    #[cfg(all(target_arch = "x86_64", target_os = "linux"))]
    println!("{}", asm_triple(14));     // 42
    #[cfg(target_arch = "x86_64")]
    println!("{}", asm_add(40, 2));     // 42
}
```

These are the tools for interrupt handlers, context switches, and program entry points in kernels and embedded firmware, where no compiler-generated code may run first. Calling conventions and symbol naming differ between operating systems (the `global_asm!` example is for Linux; Windows passes arguments in different registers and macOS prefixes symbols with an underscore).

### SIMD: let the compiler do it

SIMD instructions process several values at once (4, 8, 16, or more per instruction). In release builds the compiler **auto-vectorizes** simple loops over slices:

```rust
// Element-wise work on slices vectorizes well: no bounds checks, no early exits.
pub fn scale_and_add(out: &mut [f32], a: &[f32], b: &[f32], k: f32) {
    for ((o, x), y) in out.iter_mut().zip(a).zip(b) {
        *o = x * k + y;
    }
}

// Integer reductions vectorize too.
pub fn count_matching(data: &[u8], needle: u8) -> usize {
    data.iter().filter(|&&b| b == needle).count()
}

fn main() {
    let a = [1.0, 2.0, 3.0, 4.0];
    let b = [10.0, 20.0, 30.0, 40.0];
    let mut out = [0.0; 4];
    scale_and_add(&mut out, &a, &b, 2.0);
    println!("{out:?} {}", count_matching(b"banana", b'a'));
}
```

To help it: iterate with `zip` or `chunks_exact` instead of indexing, keep loop bodies free of branches and function calls, and build with `-C target-cpu=native` (or a specific level such as `x86-64-v3`) so wider instructions may be used. One limit to know: a floating-point **sum** is not reordered automatically, because that could change the rounded result, so float reductions usually need explicit SIMD.

### SIMD by hand: `std::arch` intrinsics

When auto-vectorization is not enough, use the CPU's instructions through intrinsics, and choose the implementation at runtime so the same binary runs on every CPU:

```rust
#[cfg(target_arch = "x86_64")]
mod simd {
    use std::arch::x86_64::*;

    /// Sum of f32 values, eight at a time.
    /// The attribute lets this one function use AVX2 instructions.
    #[target_feature(enable = "avx2")]
    pub fn sum_avx2(values: &[f32]) -> f32 {
        let mut acc = _mm256_setzero_ps();                 // 8 lanes of 0.0
        let chunks = values.chunks_exact(8);
        let tail = chunks.remainder();
        for chunk in chunks {
            // SAFETY: `chunk` holds exactly 8 f32; loadu allows unaligned pointers.
            let v = unsafe { _mm256_loadu_ps(chunk.as_ptr()) };
            acc = _mm256_add_ps(acc, v);
        }
        let mut lanes = [0.0f32; 8];
        // SAFETY: `lanes` has room for 8 f32.
        unsafe { _mm256_storeu_ps(lanes.as_mut_ptr(), acc) };
        lanes.iter().sum::<f32>() + tail.iter().sum::<f32>()
    }

    /// Count bytes equal to `needle`, 32 at a time.
    #[target_feature(enable = "avx2")]
    pub fn count_byte_avx2(haystack: &[u8], needle: u8) -> usize {
        let target = _mm256_set1_epi8(needle as i8);       // 32 copies of the needle
        let chunks = haystack.chunks_exact(32);
        let tail = chunks.remainder();
        let mut count = 0usize;
        for chunk in chunks {
            // SAFETY: `chunk` holds exactly 32 bytes.
            let block = unsafe { _mm256_loadu_si256(chunk.as_ptr().cast()) };
            let equal = _mm256_cmpeq_epi8(block, target);  // 0xFF where bytes match
            let mask = _mm256_movemask_epi8(equal) as u32; // one bit per byte
            count += mask.count_ones() as usize;
        }
        count + tail.iter().filter(|&&b| b == needle).count()
    }
}

/// Portable entry point: picks the best implementation at runtime.
fn sum(values: &[f32]) -> f32 {
    #[cfg(target_arch = "x86_64")]
    if is_x86_feature_detected!("avx2") {
        // SAFETY: we just checked that this CPU supports AVX2.
        return unsafe { simd::sum_avx2(values) };
    }
    values.iter().sum()
}

fn count_byte(haystack: &[u8], needle: u8) -> usize {
    #[cfg(target_arch = "x86_64")]
    if is_x86_feature_detected!("avx2") {
        // SAFETY: AVX2 support was just verified.
        return unsafe { simd::count_byte_avx2(haystack, needle) };
    }
    haystack.iter().filter(|&&b| b == needle).count()
}

fn main() {
    let values: Vec<f32> = (1..=100).map(|n| n as f32).collect();
    println!("{}", sum(&values));                          // 5050

    let text = "the quick brown fox jumps over the lazy dog ".repeat(10);
    println!("{}", count_byte(text.as_bytes(), b'o'));     // 40

    #[cfg(target_arch = "x86_64")]
    println!(
        "sse4.2: {}, avx2: {}, avx512f: {}",
        is_x86_feature_detected!("sse4.2"),
        is_x86_feature_detected!("avx2"),
        is_x86_feature_detected!("avx512f"),
    );
}
```

The pattern has three parts:

1. `#[target_feature(enable = "...")]` on the specialized function. Inside it, the register-only intrinsics are safe to call; only those that take raw pointers need `unsafe`.
2. `is_x86_feature_detected!` at the call site (on ARM: `is_aarch64_feature_detected!`). Calling the specialized function from ordinary code is `unsafe`, because running it on a CPU without the feature is undefined behavior.
3. A scalar fallback, which also handles the leftover elements.

Each architecture has its own module: `std::arch::x86_64` (SSE, AVX, AVX-512), `std::arch::aarch64` (NEON), `std::arch::wasm32` (SIMD128). For portable SIMD, the standard library's `std::simd` is still nightly-only; on stable, the `wide` and `pulp` crates offer portable vector types, and `multiversion` generates the runtime dispatch for you.

### Reading the generated assembly

Before and after any low-level optimization, look at what the compiler actually produced:

```bash
cargo rustc --release -- --emit asm          # writes target/release/deps/*.s
cargo install cargo-show-asm
cargo asm --lib my_crate::scale_and_add      # assembly for one function
```

[Compiler Explorer](https://godbolt.org) shows the assembly for a snippet as you type; add `-C opt-level=3` to its compiler flags. Mark the function `pub` or `#[inline(never)]` so it is not inlined away, and wrap benchmark inputs in `std::hint::black_box`.

---

## 42. Custom Allocators

Every `Box`, `Vec`, `String`, and `Rc` asks the **global allocator** for memory. By default that is the operating system's allocator (`malloc` on Unix, `HeapAlloc` on Windows). You can replace it for the whole program, measure it, or bypass it with arenas.

### `Layout` and the raw allocation API

A request for memory is described by a `Layout`: a size and an alignment.

```rust
use std::alloc::{alloc, dealloc, handle_alloc_error, Layout};

fn main() {
    // A Layout is a size plus an alignment
    let one = Layout::new::<u64>();
    let array = Layout::array::<u32>(4).expect("size overflow");
    let page = Layout::from_size_align(4096, 4096).expect("alignment must be a power of two");
    println!("{} / {}", one.size(), one.align());         // 8 / 8
    println!("{} / {}", array.size(), array.align());     // 16 / 4
    println!("{} / {}", page.size(), page.align());       // 4096 / 4096

    // SAFETY: the layout has non-zero size; the pointer is checked for null, written
    // before it is read, and freed exactly once with the same layout.
    unsafe {
        let ptr = alloc(array) as *mut u32;
        if ptr.is_null() {
            handle_alloc_error(array);                    // the standard way to report out-of-memory
        }
        for i in 0..4 {
            ptr.add(i).write(i as u32 * 10);
        }
        println!("{:?}", std::slice::from_raw_parts(ptr, 4));
        dealloc(ptr as *mut u8, array);
    }

    // Safe code can ask for memory without aborting on failure
    let mut big: Vec<u8> = Vec::new();
    match big.try_reserve(usize::MAX / 2) {
        Ok(()) => println!("reserved"),
        Err(e) => println!("refused: {e}"),
    }
}
```

You rarely call `alloc` and `dealloc` yourself: `Box`, `Vec`, and `MaybeUninit` cover almost every case. When you do, the rules are strict: free with the **same layout** you allocated with, exactly once, and never use the pointer afterwards.

### Replacing the global allocator

Implement `GlobalAlloc` and register an instance with `#[global_allocator]`. This one forwards to the system allocator and counts what passes through, which makes allocation behavior visible:

```rust
use std::alloc::{GlobalAlloc, Layout, System};
use std::sync::atomic::{AtomicUsize, Ordering};

static ALLOCATIONS: AtomicUsize = AtomicUsize::new(0);
static LIVE_BYTES: AtomicUsize = AtomicUsize::new(0);
static PEAK_BYTES: AtomicUsize = AtomicUsize::new(0);

/// Forwards to the system allocator and keeps statistics.
struct Counting;

// SAFETY: every request is passed to `System` unchanged, so its guarantees hold.
// The bookkeeping uses only atomics: it never allocates and never panics.
unsafe impl GlobalAlloc for Counting {
    unsafe fn alloc(&self, layout: Layout) -> *mut u8 {
        let ptr = unsafe { System.alloc(layout) };
        if !ptr.is_null() {
            ALLOCATIONS.fetch_add(1, Ordering::Relaxed);
            let live = LIVE_BYTES.fetch_add(layout.size(), Ordering::Relaxed) + layout.size();
            PEAK_BYTES.fetch_max(live, Ordering::Relaxed);
        }
        ptr
    }

    unsafe fn dealloc(&self, ptr: *mut u8, layout: Layout) {
        unsafe { System.dealloc(ptr, layout) };
        LIVE_BYTES.fetch_sub(layout.size(), Ordering::Relaxed);
    }
    // `alloc_zeroed` and `realloc` have default implementations built on the two above.
}

// One per program: every Box, Vec, String, ... now goes through `Counting`.
#[global_allocator]
static GLOBAL: Counting = Counting;

/// Runs `f` and returns how many allocations it made.
fn allocations_in<T>(f: impl FnOnce() -> T) -> (T, usize) {
    let before = ALLOCATIONS.load(Ordering::Relaxed);
    let value = f();
    (value, ALLOCATIONS.load(Ordering::Relaxed) - before)
}

fn main() {
    let (grown, n) = allocations_in(|| {
        let mut v = Vec::new();
        for i in 0..1000u64 {
            v.push(i);                       // grows 4, 8, 16, ... 1024
        }
        v
    });
    println!("push without capacity: {n} allocations");

    let (reserved, n) = allocations_in(|| {
        let mut v = Vec::with_capacity(1000);
        for i in 0..1000u64 {
            v.push(i);
        }
        v
    });
    println!("with_capacity:         {n} allocation");

    let (_, n) = allocations_in(|| (0..1000u64).collect::<Vec<_>>());
    println!("collect from a range:  {n} allocation (the size is known up front)");

    let (_, n) = allocations_in(|| ["a", "b", "c"].iter().map(|s| s.to_string()).collect::<Vec<_>>());
    println!("three Strings in a Vec: {n} allocations");

    println!("live: {} bytes", LIVE_BYTES.load(Ordering::Relaxed));
    drop((grown, reserved));
    println!("live after drop: {} bytes, peak: {} bytes",
        LIVE_BYTES.load(Ordering::Relaxed), PEAK_BYTES.load(Ordering::Relaxed));
}
```

Output:

```text
push without capacity: 9 allocations
with_capacity:         1 allocation
collect from a range:  1 allocation (the size is known up front)
three Strings in a Vec: 4 allocations
```

The same technique gives you memory limits, leak detection in tests ("live bytes must return to the starting value"), and allocation profiling.

Rules for a `GlobalAlloc` implementation:

- It must be thread-safe (`alloc` takes `&self` and may be called from any thread).
- It must **not panic** and must not allocate through the global allocator itself (no `println!`, no `Vec`) or it will recurse.
- `alloc` returns a null pointer on failure; the caller then calls `handle_alloc_error`, which aborts the process.
- Only one `#[global_allocator]` may exist in the whole program, including dependencies. Libraries should therefore never set one; leave the choice to the application.

### Using a faster allocator

General-purpose replacements can speed up allocation-heavy, multithreaded programs noticeably. Switching is one line, shown here together with an arena:

```rust
// Cargo.toml:  mimalloc = "0.1"   bumpalo = "3"
use bumpalo::Bump;
use mimalloc::MiMalloc;

// Replace the system allocator for the whole program with one line
#[global_allocator]
static GLOBAL: MiMalloc = MiMalloc;

#[derive(Debug)]
struct Token<'a> {
    text: &'a str,
    line: u32,
}

fn main() {
    // Ordinary collections now allocate through mimalloc
    let numbers: Vec<u64> = (0..1_000_000).collect();
    println!("{}", numbers.iter().sum::<u64>());

    // bumpalo: an arena. Allocation is a pointer bump; everything is freed together.
    let arena = Bump::new();
    let source = "let x = 42";
    let mut tokens: Vec<&Token> = Vec::new();
    for word in source.split(' ') {
        let text = arena.alloc_str(word);                       // copied into the arena
        tokens.push(arena.alloc(Token { text, line: 1 }));      // returns &mut Token tied to the arena
    }
    let squares: &mut [u32] = arena.alloc_slice_fill_with(5, |i| (i * i) as u32);

    println!("{:?} line {}", tokens.iter().map(|t| t.text).collect::<Vec<_>>(), tokens[0].line);
    println!("{squares:?} in {} bytes", arena.allocated_bytes());
}   // the arena is dropped here: one deallocation for all of it (destructors of the contents do not run)
```

| Crate | Allocator |
|---|---|
| `mimalloc` | Microsoft's mimalloc: small, fast, good default choice |
| `tikv-jemallocator` | jemalloc: mature, low fragmentation for long-running servers, built-in profiling |
| `snmalloc-rs` | snmalloc: designed for message-passing workloads |
| `dhat` | Not for speed: a heap profiler that reports where allocations come from |

Measure before and after; the system allocator is already good, and the gain depends entirely on the workload.

### Arenas

An **arena** (or bump allocator) hands out memory by advancing a pointer and frees everything at once. It is ideal for many small objects with the same lifetime: the nodes of a syntax tree, the entities of one frame, the temporaries of one request. `bumpalo`, used above, is the standard crate; `typed-arena` is a simpler variant for values of a single type.

A bump allocator is also the classic first allocator for embedded systems, where a fixed block of memory is all there is:

```rust
use std::alloc::{GlobalAlloc, Layout};
use std::cell::UnsafeCell;
use std::sync::atomic::{AtomicUsize, Ordering};

/// A bump allocator over a fixed buffer: allocation is "move a counter forward".
/// Individual frees do nothing; all memory is reclaimed at once with `reset`.
struct Bump<const N: usize> {
    heap: UnsafeCell<[u8; N]>,
    next: AtomicUsize,                    // offset of the first free byte
}

// SAFETY: the buffer is only handed out in disjoint pieces, reserved atomically.
unsafe impl<const N: usize> Sync for Bump<N> {}

impl<const N: usize> Bump<N> {
    const fn new() -> Self {
        Bump { heap: UnsafeCell::new([0; N]), next: AtomicUsize::new(0) }
    }

    fn used(&self) -> usize {
        self.next.load(Ordering::Relaxed)
    }

    /// # Safety
    /// No pointer handed out earlier may be used after this call.
    unsafe fn reset(&self) {
        self.next.store(0, Ordering::Relaxed);
    }
}

// SAFETY: returned blocks lie inside `heap`, are aligned as requested, and never overlap,
// because `next` only moves forward and each range is claimed with compare-and-swap.
unsafe impl<const N: usize> GlobalAlloc for Bump<N> {
    unsafe fn alloc(&self, layout: Layout) -> *mut u8 {
        let base = self.heap.get() as *mut u8;
        let mut current = self.next.load(Ordering::Relaxed);
        loop {
            // Round the address up to the requested alignment
            let start = (base as usize + current).next_multiple_of(layout.align()) - base as usize;
            let Some(end) = start.checked_add(layout.size()) else {
                return std::ptr::null_mut();
            };
            if end > N {
                return std::ptr::null_mut();           // out of memory
            }
            match self.next.compare_exchange_weak(current, end, Ordering::Relaxed, Ordering::Relaxed) {
                Ok(_) => return unsafe { base.add(start) },
                Err(actual) => current = actual,       // another thread got there first: retry
            }
        }
    }

    unsafe fn dealloc(&self, _ptr: *mut u8, _layout: Layout) {
        // Nothing to do: a bump allocator frees everything at once.
    }
}

static ARENA: Bump<1024> = Bump::new();

fn main() {
    // On a microcontroller you would register it with #[global_allocator].
    // Here we call it directly to see what it does.
    unsafe {
        let a = ARENA.alloc(Layout::new::<u8>());
        let b = ARENA.alloc(Layout::new::<u64>());       // skips padding to reach 8-byte alignment
        let c = ARENA.alloc(Layout::array::<u32>(10).unwrap());
        println!("aligned: {} {}", b as usize % 8 == 0, c as usize % 4 == 0);
        println!("distinct: {}", a != b && b != c);
        println!("used: {} of 1024 bytes", ARENA.used());

        let too_big = ARENA.alloc(Layout::array::<u8>(2000).unwrap());
        println!("too big -> null: {}", too_big.is_null());

        ARENA.reset();
        println!("after reset: {} bytes used", ARENA.used());
    }
}
```

In a `#![no_std]` firmware you would write `#[global_allocator] static HEAP: Bump<4096> = Bump::new();` and then `Box`, `Vec`, and `String` from the `alloc` crate become available ([section 47](#47-no_std-embedded-and-webassembly)). For production use on microcontrollers, prefer the tested `embedded-alloc` crate, or avoid the heap entirely with `heapless`.

### Per-collection allocators and out-of-memory handling

- Choosing an allocator **per collection** (`Vec::new_in(&arena)`) uses the `Allocator` trait, which is still nightly-only (`allocator_api`). On stable, `bumpalo` ships its own arena-backed `Vec` and `String` (feature `collections`), and the `allocator-api2` crate provides a compatible trait.
- By default, running out of memory **aborts** the process. Code that must survive it uses the fallible APIs: `Vec::try_reserve`, `String::try_reserve`, `Box::try_new` (nightly), and checks the `Result`.
- Zero-sized types never allocate, and an empty `Vec` or `String` does not allocate until the first element is pushed.

---

## 43. Panics in Depth

[Section 15](#15-error-handling) covered *when* to panic. This section covers what a panic actually does, and how to observe, contain, and configure it.

### What happens during a panic

1. The **panic hook** runs: by default it prints the message, the location, and (with `RUST_BACKTRACE=1`) a backtrace to stderr.
2. The stack **unwinds**: each function on the stack is exited in turn and the destructors of its local variables run, so files are closed and locks released.
3. Unwinding stops at the nearest `catch_unwind`, or at the top of the thread. A panicking thread ends; if it is the main thread, the process exits with status **101**.

```rust
use std::panic;

struct Guard(&'static str);

impl Drop for Guard {
    fn drop(&mut self) {
        println!("drop: {}", self.0);
    }
}

fn risky(n: u32) -> u32 {
    let _guard = Guard("risky's local");
    if n == 0 {
        panic!("n must not be zero");
    }
    100 / n
}

fn main() {
    // catch_unwind runs a closure and turns a panic into an Err
    let fine = panic::catch_unwind(|| risky(5));
    println!("{fine:?}");

    // The panic message is printed (by the panic hook), then the stack unwinds:
    // `_guard` is dropped on the way out.
    let failed = panic::catch_unwind(|| risky(0));
    println!("caught a panic: {}", failed.is_err());

    // The Err holds the panic payload: Box<dyn Any + Send>
    if let Err(payload) = failed {
        let message = if let Some(s) = payload.downcast_ref::<&str>() {
            s.to_string()                              // panic!("literal")
        } else if let Some(s) = payload.downcast_ref::<String>() {
            s.clone()                                  // panic!("formatted {x}")
        } else {
            "non-string payload".to_string()
        };
        println!("payload: {message}");
    }

    println!("still running; unwinding = {}", cfg!(panic = "unwind"));
}
```

Abridged output:

```text
drop: risky's local
Ok(20)
thread 'main' panicked at src/main.rs:14:9:
n must not be zero
drop: risky's local
caught a panic: true
payload: n must not be zero
still running; unwinding = true
```

### A custom panic hook

The hook is a global callback: the place for crash reports, flushing logs, or restoring the terminal. It runs **before** unwinding starts, on the panicking thread.

```rust
use std::backtrace::Backtrace;
use std::panic::{self, PanicHookInfo};

fn install_crash_reporter() {
    let default_hook = panic::take_hook();             // keep the standard one to chain to

    panic::set_hook(Box::new(move |info: &PanicHookInfo<'_>| {
        let message = info.payload_as_str().unwrap_or("<non-string payload>");
        let location = info
            .location()
            .map(|l| format!("{}:{}:{}", l.file(), l.line(), l.column()))
            .unwrap_or_else(|| "<unknown>".to_string());
        let thread = std::thread::current();
        let name = thread.name().unwrap_or("<unnamed>");

        // In a real program: write a crash file, flush logs, notify a monitoring service
        eprintln!("[crash] thread `{name}` panicked at {location}: {message}");

        let backtrace = Backtrace::capture();          // empty unless RUST_BACKTRACE is set
        if backtrace.status() == std::backtrace::BacktraceStatus::Captured {
            eprintln!("{backtrace}");
        }

        if std::env::var_os("CRASH_VERBOSE").is_some() {
            default_hook(info);                        // also print the standard message
        }
    }));
}

fn main() {
    install_crash_reporter();

    let result = panic::catch_unwind(|| {
        let values: Vec<i32> = Vec::new();
        values[3]                                      // index out of bounds
    });
    println!("caught: {}", result.is_err());

    let worker = std::thread::Builder::new()
        .name("worker-1".to_string())
        .spawn(|| {
            let code = 7;
            panic!("job failed with code {code}");
        })
        .unwrap();

    // A panicking thread does not take the process down: join() returns Err(payload)
    match worker.join() {
        Ok(()) => println!("worker finished"),
        Err(payload) => println!("worker panicked: {:?}", payload.downcast_ref::<String>()),
    }

    let _ = panic::take_hook();                        // back to the default hook
}
```

Useful hook crates: `color-eyre` and `human-panic` (friendly reports for end users), `better-panic` (readable backtraces), and `sentry` (send crashes to a monitoring service). Terminal UI libraries such as `ratatui` install a hook that restores the terminal before the message is printed.

### Catching panics correctly

```rust
use std::panic::{self, AssertUnwindSafe};
use std::sync::{Arc, Mutex};

#[derive(Debug)]
struct Cancelled {
    reason: &'static str,
}

fn main() {
    panic::set_hook(Box::new(|_| {}));                 // keep the demo output quiet

    // 1. UnwindSafe: a closure that captures `&mut` could leave the data half-updated
    //    when it panics, so catch_unwind refuses it unless you take responsibility.
    let mut log: Vec<&str> = Vec::new();
    let result = panic::catch_unwind(AssertUnwindSafe(|| {
        log.push("step 1");
        if log.len() == 1 {
            panic!("failed between step 1 and step 2");
        }
        log.push("step 2");
    }));
    println!("{} {log:?}", result.is_err());           // true ["step 1"]: a partial update

    // 2. Any `Any + Send` value can be a payload
    let result = panic::catch_unwind(|| {
        panic::panic_any(Cancelled { reason: "user pressed Ctrl+C" });
    });
    let payload = result.unwrap_err();
    match payload.downcast::<Cancelled>() {
        Ok(cancelled) => println!("typed payload: {cancelled:?} ({})", cancelled.reason),
        Err(other) => panic::resume_unwind(other),     // not ours: keep unwinding, without re-running the hook
    }

    // 3. Mutex poisoning: a panic while holding a lock marks the data as suspect
    let shared = Arc::new(Mutex::new(vec![1, 2, 3]));
    let clone = Arc::clone(&shared);
    let _ = std::thread::spawn(move || {
        let mut guard = clone.lock().unwrap();
        guard.push(4);
        panic!("crashed while holding the lock");
    })
    .join();

    println!("poisoned: {}", shared.is_poisoned());
    let data = shared.lock().unwrap_or_else(|poisoned| poisoned.into_inner());   // recover deliberately
    println!("{data:?}");
    drop(data);
    shared.clear_poison();
    println!("poisoned: {}", shared.is_poisoned());

    // 4. Scoped threads re-raise a child's panic in the parent when the scope ends
    let outcome = panic::catch_unwind(|| {
        std::thread::scope(|s| {
            s.spawn(|| panic!("child failed"));
        });
    });
    println!("scope propagated the panic: {}", outcome.is_err());
}
```

`catch_unwind` is for **boundaries**, not for error handling:

| Good use | Why |
|---|---|
| A server handling each request in a worker | One bad request must not take the whole service down |
| A thread pool or task runtime | A panicking job is reported to its caller; the pool survives (Tokio and Rayon do this for you) |
| Calling Rust from C | Unwinding into C code is not allowed |
| A test harness or plugin host | Report the failure and continue with the next item |

It does not catch everything: not `panic = "abort"` builds, not `std::process::abort()`, not stack overflow, not out-of-memory aborts, and not a panic that happens while another panic is already unwinding.

### Unwind or abort

```toml
[profile.release]
panic = "abort"        # the default is "unwind"
```

| | `panic = "unwind"` | `panic = "abort"` |
|---|---|---|
| After the hook runs | Destructors run, the thread ends | The process is killed immediately |
| `catch_unwind`, `JoinHandle::join` errors | Work | Never reached |
| Binary size and code speed | Larger; landing pads for cleanup | Smaller, slightly faster |
| Cleanup (temporary files, terminal state) | Runs through `Drop` | Skipped: do it in the panic hook |
| Typical use | Servers, libraries, tests | Embedded, WebAssembly, small command-line tools |

Libraries cannot assume either mode: correctness must never depend on a destructor running, and never on a panic being catchable.

Three situations abort even in unwind mode:

- **A panic inside a destructor while already unwinding** (a "double panic"). Keep `Drop` implementations panic-free.
- **A panic that reaches an `extern "C"` boundary.** Use `extern "C-unwind"` if unwinding across the boundary is really intended, or catch the panic before returning ([section 40](#40-ffi-talking-to-c)).
- **`std::process::abort()`**, which skips the hook and all cleanup.

### Without the standard library

```rust
#![no_std]

use core::panic::PanicInfo;

// Without std there is no default panic behavior: the program must define it.
#[panic_handler]
fn panic(_info: &PanicInfo) -> ! {
    // Typical choices: log over a serial port, blink an LED, reset the chip
    loop {}
}
```

Ready-made handlers exist as crates: `panic-halt` (loop forever), `panic-abort`, `panic-probe` and `panic-semihosting` (report through a debugger).

### Guidelines

- A panic means "there is a bug in this program". Anything a caller could reasonably handle is a `Result`.
- Write messages for the person who will read the crash: `expect("config was validated at startup")` says why it cannot fail; `unwrap()` says nothing.
- Document panics in a `# Panics` section, and mark helpers with `#[track_caller]` so the reported location is the caller's ([section 26](#26-attributes-and-lints)).
- Do not use panics for control flow, and do not catch them to turn them into ordinary errors inside a library.
- Assume a panic can happen at almost any call. Keep data structures valid at every step (or use a guard that restores them in `Drop`), especially in unsafe code, where a half-updated structure can become undefined behavior.
- Test the panicking paths too: `#[should_panic(expected = "...")]`.

---

## 44. Pin and Self-Referential Types

**The problem.** Moving a value copies its bytes to a new address. If the value contains a pointer to *itself*, that pointer now dangles. The state machines generated for `async fn` are exactly such values: a local reference held across an `.await` points into the future's own storage.

**The solution.** `Pin<P>` wraps a pointer `P` and promises that the pointee **will not be moved again** (unless its type is `Unpin`).

| Concept | Meaning |
|---|---|
| `Pin<&mut T>`, `Pin<Box<T>>` | A pointer whose target is pinned in place |
| `Unpin` | Auto trait: "moving me is always fine". Almost every type is `Unpin`. |
| `!Unpin` | Async blocks, `async fn` futures, types containing `PhantomPinned` |
| `Box::pin(value)` | Pin on the heap |
| `std::pin::pin!(value)` | Pin on the stack |

```rust
use std::marker::PhantomPinned;
use std::pin::Pin;

struct SelfRef {
    data: String,
    ptr: *const String,          // points at `data` inside this same struct
    _pin: PhantomPinned,         // opt out of Unpin
}

impl SelfRef {
    fn new(text: &str) -> Pin<Box<Self>> {
        let mut boxed = Box::pin(SelfRef {
            data: text.to_string(),
            ptr: std::ptr::null(),
            _pin: PhantomPinned,
        });
        let ptr: *const String = &boxed.data;
        // SAFETY: we only assign a field; the value is never moved out of the pin.
        unsafe { boxed.as_mut().get_unchecked_mut().ptr = ptr };
        boxed
    }

    fn via_ptr(self: Pin<&Self>) -> &str {
        // SAFETY: `ptr` points at `self.data`, which cannot move while pinned.
        unsafe { &*self.ptr }
    }
}

fn main() {
    let s = SelfRef::new("pinned");
    println!("{} {}", s.as_ref().via_ptr(), s.data);
    // let moved = *s;           // ❌ cannot move out of a Pin<Box<SelfRef>>
}
```

In practice:

- You meet `Pin` when implementing `Future` or `Stream` by hand, or when storing futures: `Pin<Box<dyn Future<Output = T> + Send>>` (the `BoxFuture` type in the `futures` crate).
- To poll a future in a loop or in `select!`, pin it first: `let mut fut = std::pin::pin!(fut);`.
- For field access through a `Pin`, use the `pin-project` (or `pin-project-lite`) crate instead of writing unsafe code.
- For self-referential structs, prefer storing **indices or offsets** instead of pointers, or use `ouroboros` / `self_cell`.

---

## 45. Performance

### First, measure

1. **Always benchmark with `--release`.** Debug builds can be 10 to 100 times slower.
2. Profile before optimizing: `cargo flamegraph`, `perf`, `samply`, Instruments, or VTune.
3. Benchmark with `criterion` or `divan`; use `std::hint::black_box` so the optimizer cannot delete the work.

```rust
// benches/fib.rs   (Cargo.toml: [[bench]] name = "fib", harness = false)
use criterion::{criterion_group, criterion_main, Criterion};
use std::hint::black_box;

fn fib(n: u64) -> u64 {
    if n < 2 { n } else { fib(n - 1) + fib(n - 2) }
}

fn bench_fib(c: &mut Criterion) {
    c.bench_function("fib 20", |b| b.iter(|| fib(black_box(20))));
}

criterion_group!(benches, bench_fib);
criterion_main!(benches);
```

### Release profile tuning

```toml
[profile.release]
opt-level = 3          # "s" or "z" to optimize for size instead
lto = "fat"            # whole-program optimization ("thin" builds faster)
codegen-units = 1      # better optimization, slower build
panic = "abort"        # no unwinding tables
debug = true           # keep symbols for profiling (does not slow the code)
```

For the last few percent: `RUSTFLAGS="-C target-cpu=native"`, profile-guided optimization (`cargo pgo`), a faster allocator (`mimalloc`, `jemalloc`), and explicit SIMD ([section 41](#41-inline-assembly-and-simd)).

### Allocation

```rust
use std::fmt::Write;

fn main() {
    // 1. Preallocate when the size is known
    let mut v = Vec::with_capacity(1_000);
    for i in 0..1_000 {
        v.push(i);                       // never reallocates
    }

    // 2. Reuse buffers instead of allocating inside loops
    let mut line = String::new();
    let mut total = 0;
    for i in 0..3 {
        line.clear();                    // keeps the capacity
        write!(line, "row {i}").unwrap();
        total += line.len();
    }

    // 3. Borrow instead of cloning; take &str / &[T] parameters
    fn count_a(s: &str) -> usize {
        s.bytes().filter(|&b| b == b'a').count()
    }

    // 4. Move instead of cloning when the original is no longer needed
    let names = vec![String::from("ann"), String::from("bo")];
    let upper: Vec<String> = names.into_iter().map(|s| s.to_uppercase()).collect();

    // 5. Shrink long-lived, immutable data
    let frozen: Box<str> = String::from("constant text").into_boxed_str();

    println!("{} {total} {} {upper:?} {frozen}", v.len(), count_a("banana"));
}
```

Also consider `SmallVec` / `ArrayVec` (inline storage for short lists), `Cow` (clone only when modifying), `Rc<str>` / `Arc<str>` (cheaply shared strings), and arena allocators such as `bumpalo` (many small objects with one lifetime).

### Data layout

```rust
use std::mem::{align_of, size_of};

#[allow(dead_code)]
struct Reordered { a: u8, b: u64, c: u8 }    // Rust reorders fields to reduce padding

#[allow(dead_code)]
#[repr(C)]
struct CLayout { a: u8, b: u64, c: u8 }      // declaration order: more padding

#[allow(dead_code)]
enum Fat { Small(u8), Huge([u8; 1024]) }     // as large as the largest variant

#[allow(dead_code)]
enum Slim { Small(u8), Huge(Box<[u8; 1024]>) }   // box the rare, large variant

fn main() {
    println!("{} {}", size_of::<Reordered>(), size_of::<CLayout>());   // 16 24
    println!("{} {}", size_of::<Fat>(), size_of::<Slim>());            // 1025 16
    println!("{}", align_of::<u64>());                                 // 8
}
```

- Prefer contiguous storage (`Vec<T>`) over pointer-chasing (`Vec<Box<T>>`, linked lists): cache misses dominate modern performance.
- For hot loops over one field of many objects, consider a struct-of-arrays layout.

### Idiomatic code is fast code

| Do | Why |
|---|---|
| Iterators instead of index loops | No bounds checks; vectorizes well |
| `for x in &v` instead of `for i in 0..v.len()` | Same |
| `sort_unstable` when stability does not matter | Faster, no allocation |
| `HashMap::with_capacity`, the entry API | Fewer rehashes and lookups |
| A faster hasher (`rustc-hash`, `ahash`) for trusted keys | The default SipHash is DoS-resistant but slower |
| `BufReader` / `BufWriter` for file and socket I/O | Avoids one system call per read or write |
| Lock `stdout` once when printing a lot | Avoids locking per line |
| `rayon` for CPU-bound loops | Near-linear speedup with `par_iter()` |
| `#[inline]` on tiny cross-crate functions | Enables inlining without LTO |

```rust
use std::io::{self, BufWriter, Write};

fn main() -> io::Result<()> {
    let stdout = io::stdout();
    let mut out = BufWriter::new(stdout.lock());   // one lock, one buffer
    for i in 0..5 {
        writeln!(out, "line {i}")?;
    }
    out.flush()
}
```

### Faster builds

- `cargo check` (or rust-analyzer) while editing; build only when you need to run.
- A faster linker (`lld`, `mold`, or `wild`) and `sccache` for caching.
- `[profile.dev] debug = "line-tables-only"` and optimized dependencies in dev.
- Split large crates into a workspace; trim unused dependency features.
- `cargo build --timings` shows what is slow.

---

## 46. Idioms and Design Patterns

### Builder

For types with many optional settings:

```rust
#[derive(Debug, Clone, PartialEq)]
pub struct Request {
    url: String,
    method: String,
    headers: Vec<(String, String)>,
    timeout_ms: u64,
}

#[derive(Debug)]
pub struct RequestBuilder {
    url: String,
    method: String,
    headers: Vec<(String, String)>,
    timeout_ms: u64,
}

impl Request {
    pub fn builder(url: impl Into<String>) -> RequestBuilder {
        RequestBuilder {
            url: url.into(),
            method: "GET".to_string(),
            headers: Vec::new(),
            timeout_ms: 30_000,
        }
    }
}

impl RequestBuilder {
    pub fn method(mut self, method: &str) -> Self {
        self.method = method.to_uppercase();
        self
    }

    pub fn header(mut self, key: &str, value: &str) -> Self {
        self.headers.push((key.to_string(), value.to_string()));
        self
    }

    pub fn timeout_ms(mut self, ms: u64) -> Self {
        self.timeout_ms = ms;
        self
    }

    pub fn build(self) -> Result<Request, String> {
        if !self.url.starts_with("http") {
            return Err(format!("invalid url: {}", self.url));
        }
        Ok(Request {
            url: self.url,
            method: self.method,
            headers: self.headers,
            timeout_ms: self.timeout_ms,
        })
    }
}

fn main() {
    let req = Request::builder("https://example.com/api")
        .method("post")
        .header("Accept", "application/json")
        .timeout_ms(5_000)
        .build();
    println!("{req:#?}");
    println!("{:?}", Request::builder("ftp://nope").build());
}
```

### Parse, don't validate

Make invalid states unrepresentable: validate **once** at the boundary and carry the proof in the type.

```rust
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct Email(String);            // private field: can only be built via `parse`

impl Email {
    pub fn parse(raw: &str) -> Result<Self, String> {
        let raw = raw.trim();
        match raw.split_once('@') {
            Some((user, domain)) if !user.is_empty() && domain.contains('.') => {
                Ok(Email(raw.to_lowercase()))
            }
            _ => Err(format!("`{raw}` is not a valid email address")),
        }
    }

    pub fn as_str(&self) -> &str {
        &self.0
    }
}

// No need to re-validate: the type guarantees it.
fn send_welcome(to: &Email) -> String {
    format!("Welcome mail sent to {}", to.as_str())
}

fn main() {
    match Email::parse(" Ferris@Example.com ") {
        Ok(email) => println!("{}", send_welcome(&email)),
        Err(e) => println!("{e}"),
    }
    println!("{:?}", Email::parse("not-an-email"));
}
```

### State machines with enums

```rust
#[derive(Debug)]
enum Job {
    Queued { name: String },
    Running { name: String, progress: u8 },
    Finished { name: String, ok: bool },
}

impl Job {
    // Consuming `self` makes it impossible to keep using the old state.
    fn step(self) -> Job {
        match self {
            Job::Queued { name } => Job::Running { name, progress: 0 },
            Job::Running { name, progress } if progress >= 100 => Job::Finished { name, ok: true },
            Job::Running { name, progress } => Job::Running { name, progress: progress + 50 },
            done @ Job::Finished { .. } => done,
        }
    }
}

fn main() {
    let mut job = Job::Queued { name: "build".into() };
    for _ in 0..5 {
        job = job.step();
        println!("{job:?}");
    }
}
```

### `mem::take` and `mem::replace`

Move a value out from behind `&mut` without cloning, by leaving something valid in its place:

```rust
use std::mem;

#[derive(Debug, Default)]
struct Buffer {
    lines: Vec<String>,
    name: String,
}

impl Buffer {
    fn flush(&mut self) -> Vec<String> {
        mem::take(&mut self.lines)                // leaves an empty Vec behind
    }

    fn rename(&mut self, new: &str) -> String {
        mem::replace(&mut self.name, new.to_string())   // returns the old value
    }
}

fn main() {
    let mut b = Buffer { lines: vec!["a".into(), "b".into()], name: "old".into() };
    println!("{:?} {:?} {:?}", b.flush(), b.rename("new"), b);

    let (mut x, mut y) = (1, 2);
    mem::swap(&mut x, &mut y);
    println!("{x} {y}");
}
```

### RAII guards

```rust
use std::time::Instant;

struct Timer<'a> {
    label: &'a str,
    start: Instant,
}

impl<'a> Timer<'a> {
    fn new(label: &'a str) -> Self {
        Timer { label, start: Instant::now() }
    }
}

impl Drop for Timer<'_> {
    fn drop(&mut self) {
        eprintln!("{} took {:?}", self.label, self.start.elapsed());
    }
}

fn main() {
    let _timer = Timer::new("main");          // must be bound to a name, not `_`
    let sum: u64 = (0..1_000_000).sum();
    println!("{sum}");
}   // reported here, even on early return or panic
```

### Strategy with closures or generics

```rust
fn retry<T, E>(attempts: u32, mut op: impl FnMut(u32) -> Result<T, E>) -> Result<T, E> {
    let mut attempt = 1;
    loop {
        match op(attempt) {
            Ok(v) => return Ok(v),
            Err(e) if attempt >= attempts => return Err(e),
            Err(_) => attempt += 1,
        }
    }
}

fn main() {
    let result = retry(5, |n| if n < 3 { Err(format!("try {n} failed")) } else { Ok(n * 10) });
    println!("{result:?}");
}
```

### Naming conventions (Rust API Guidelines)

| Convention | Meaning | Examples |
|---|---|---|
| `as_` | Free, borrowed view | `as_str`, `as_bytes`, `as_ref` |
| `to_` | Expensive conversion, new value | `to_string`, `to_vec`, `to_uppercase` |
| `into_` | Consumes `self` | `into_bytes`, `into_iter`, `into_inner` |
| `iter` / `iter_mut` / `into_iter` | `&T` / `&mut T` / `T` items | |
| `new`, `with_capacity`, `from_*` | Constructors | `Vec::new`, `String::from_utf8` |
| `is_`, `has_` | Boolean queries | `is_empty`, `is_some` |
| `try_` | Fallible version | `try_from`, `try_recv` |
| `_mut`, `_unchecked`, `_or_else` | Variants | `get_mut`, `get_unchecked`, `unwrap_or_else` |
| Getters without `get_` | | `len()`, `name()` (not `get_name()`) |
| Casing | `snake_case` functions and variables, `UpperCamelCase` types and traits, `SCREAMING_SNAKE_CASE` constants | |

### General advice

- Make illegal states unrepresentable: enums over boolean flags, newtypes over raw primitives.
- Accept borrowed, general inputs (`&str`, `&[T]`, `impl AsRef<Path>`, `impl IntoIterator`); return owned, concrete outputs.
- Derive `Debug` on everything; derive `Clone`, `PartialEq`, `Default` where they make sense.
- Do not fight the borrow checker with `clone()` everywhere or `Rc<RefCell<_>>` by default. Restructure ownership: pass data down, return results up, or store indices.
- Run `cargo fmt` and `cargo clippy` continuously. Clippy teaches idiomatic Rust.

---

## 47. `no_std`, Embedded, and WebAssembly

### `no_std`

The standard library has three layers:

| Crate | Needs | Provides |
|---|---|---|
| `core` | Nothing | Primitives, `Option`, `Result`, iterators, traits, atomics, `fmt` |
| `alloc` | A heap allocator | `Box`, `Vec`, `String`, `Rc`, `Arc`, `BTreeMap` |
| `std` | An operating system | Files, networking, threads, `HashMap`, time, processes |

A `#![no_std]` crate uses only `core` (and optionally `alloc`), so it runs on microcontrollers, in kernels, and in bootloaders:

```rust
#![no_std]

/// CRC-8 checksum: works anywhere, needs no allocation.
pub fn crc8(data: &[u8]) -> u8 {
    let mut crc = 0u8;
    for &byte in data {
        crc ^= byte;
        for _ in 0..8 {
            crc = if crc & 0x80 != 0 { (crc << 1) ^ 0x07 } else { crc << 1 };
        }
    }
    crc
}
```

Many crates support both worlds with a default `std` feature: `#![cfg_attr(not(feature = "std"), no_std)]`.

### Embedded

A bare-metal firmware skeleton (ARM Cortex-M):

```rust
#![no_std]
#![no_main]                             // no OS: no standard `main` entry point

use cortex_m_rt::entry;
use panic_halt as _;                    // panic handler: halt the CPU

#[entry]
fn main() -> ! {                        // never returns
    let mut counter: u32 = 0;
    loop {
        counter = counter.wrapping_add(1);
        // toggle an LED, read a sensor, ...
    }
}
```

The embedded ecosystem:

| Piece | Role |
|---|---|
| `embedded-hal` | Traits for GPIO, SPI, I2C, UART: drivers work on any chip |
| HAL crates (`stm32f4xx-hal`, `esp-hal`, `rp235x-hal`, `nrf-hal`) | Chip-specific implementations |
| **Embassy** | Async runtime and HALs for microcontrollers |
| **RTIC** | Interrupt-driven real-time concurrency framework |
| `probe-rs`, `defmt` | Flashing, debugging, and efficient logging |
| `heapless` | `Vec`, `String`, and queues with fixed capacity and no heap |

### WebAssembly

```bash
rustup target add wasm32-unknown-unknown     # browsers
rustup target add wasm32-wasip2              # WASI: server-side and CLI runtimes
```

Exporting Rust functions to JavaScript with `wasm-bindgen`:

```rust
// Cargo.toml:  [lib] crate-type = ["cdylib"]     wasm-bindgen = "0.2"
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
extern "C" {
    #[wasm_bindgen(js_namespace = console)]
    fn log(s: &str);                         // import console.log from JS
}

#[wasm_bindgen]
pub fn greet(name: &str) -> String {         // callable from JS
    log("greet called");
    format!("Hello, {name}!")
}

#[wasm_bindgen]
pub fn fibonacci(n: u32) -> u64 {
    (0..n).fold((0u64, 1u64), |(a, b), _| (b, a + b)).0
}
```

```bash
wasm-pack build --target web                 # produces pkg/ with .wasm + JS glue
```

Tooling and frameworks: `wasm-pack` and `trunk` (build and bundle), `web-sys` / `js-sys` (browser and JS APIs), **Leptos**, **Dioxus**, and **Yew** (web UI frameworks), and `wasmtime` (embed a WASM runtime in a Rust host). GUI libraries such as **egui** also compile to WebAssembly (see [section 49](#49-common-libraries-by-example)).

---

# Part V — Libraries and Reference

## 48. The Ecosystem

Rust's standard library is deliberately small; most functionality lives in crates on [crates.io](https://crates.io). The widely used choices by area:

| Area | Crates |
|---|---|
| Serialization | `serde`, `serde_json`, `toml`, `serde_yaml_ng`, `bincode`, `postcard`, `rmp-serde`, `csv` |
| Error handling | `thiserror` (libraries), `anyhow` / `eyre` (applications), `miette` (pretty diagnostics) |
| Async runtime | `tokio`, `futures`, `tokio-util`, `async-trait`, `smol` |
| HTTP client / server | `reqwest`, `ureq` (blocking) / `axum`, `actix-web`, `rocket`, `hyper`, `tower`, `tonic` (gRPC) |
| Databases | `sqlx`, `diesel`, `sea-orm`, `rusqlite`, `redis`, `mongodb` |
| Command line | `clap`, `argh`, `dialoguer`, `indicatif` (progress bars), `console`, `owo-colors` |
| Terminal UI | `ratatui`, `crossterm` |
| GUI | `egui` / `eframe`, `iced`, `slint`, `tauri`, `dioxus`, `gtk4`, `gpui` |
| Game development and graphics | `bevy`, `macroquad`, `wgpu`, `winit`, `glam`, `rapier` |
| Web front end (WASM) | `leptos`, `dioxus`, `yew`, `wasm-bindgen`, `web-sys` |
| Logging and tracing | `tracing`, `tracing-subscriber`, `log`, `env_logger`, `opentelemetry` |
| Parallelism and concurrency | `rayon`, `crossbeam`, `parking_lot`, `dashmap`, `flume` |
| Text | `regex`, `unicode-segmentation`, `nom` / `winnow` / `chumsky` (parsers), `pulldown-cmark` |
| Date and time | `chrono`, `jiff`, `time` |
| Randomness | `rand`, `fastrand`, `uuid` |
| Collections and iterators | `itertools`, `indexmap`, `smallvec`, `arrayvec`, `hashbrown`, `bytes`, `bitflags` |
| Numerics and data | `num`, `ndarray`, `nalgebra`, `polars`, `arrow` |
| Cryptography and TLS | `rustls`, `ring`, `aws-lc-rs`, `sha2`, `argon2`, `ed25519-dalek` |
| Files and system | `walkdir`, `ignore`, `tempfile`, `notify`, `directories`, `memmap2`, `sysinfo` |
| Configuration | `config`, `figment`, `dotenvy` |
| Testing | `proptest`, `quickcheck`, `insta`, `mockall`, `rstest`, `criterion`, `divan`, `wiremock` |
| Macros | `syn`, `quote`, `proc-macro2`, `paste`, `derive_more`, `strum` |
| FFI and bindings | `bindgen`, `cbindgen`, `cxx`, `pyo3`, `napi`, `uniffi`, `libc` |
| Embedded | `embedded-hal`, `embassy`, `rtic`, `heapless`, `defmt`, `probe-rs` |

### Choosing a crate

- Check recent releases, download counts, and open issues on crates.io and the repository.
- Read the docs on [docs.rs](https://docs.rs): good documentation and examples are a strong quality signal.
- [lib.rs](https://lib.rs) and [blessed.rs](https://blessed.rs) curate recommended crates by category.
- Run `cargo audit` or `cargo deny` to check the dependency tree for known vulnerabilities.
- Many crates are still at `0.x`. That signals an API that may change between minor versions, not poor quality: **pin the version and read the changelog when upgrading.**

---

## 49. Common Libraries by Example

Each example below is complete and was compiled against the crate versions shown in its `Cargo.toml` comment. Libraries evolve, especially those below `1.0`, so check the crate's documentation if your version differs.

### Serde: serialization

`serde` separates *what* your data looks like (derived `Serialize` / `Deserialize`) from *which format* it is stored in (`serde_json`, `toml`, and dozens more).

```rust
// Cargo.toml:
//   serde = { version = "1", features = ["derive"] }
//   serde_json = "1"
//   toml = "1"
use serde::{Deserialize, Serialize};
use std::collections::HashMap;

#[derive(Debug, Serialize, Deserialize, PartialEq)]
#[serde(rename_all = "camelCase")]            // user_name <-> "userName"
struct User {
    user_name: String,
    age: u8,
    #[serde(default)]                         // missing in input -> Vec::new()
    tags: Vec<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    email: Option<String>,
    #[serde(rename = "type")]                 // field named after a keyword
    kind: Kind,
    #[serde(skip)]                            // never serialized; Default on input
    cache: u64,
}

#[derive(Debug, Serialize, Deserialize, PartialEq)]
#[serde(rename_all = "lowercase")]
enum Kind {
    Admin,
    Member,
}

// Internally tagged enum: {"event": "click", "x": 1, "y": 2}
#[derive(Debug, Serialize, Deserialize)]
#[serde(tag = "event", rename_all = "snake_case")]
enum Event {
    Click { x: i32, y: i32 },
    KeyPress { key: String },
    Quit,
}

#[derive(Debug, Deserialize)]
struct Settings {
    title: String,
    server: Server,
    #[serde(default)]
    env: HashMap<String, String>,
}

#[derive(Debug, Deserialize)]
struct Server {
    host: String,
    port: u16,
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // JSON text -> struct
    let input = r#"{ "userName": "ferris", "age": 9, "type": "admin" }"#;
    let user: User = serde_json::from_str(input)?;
    println!("{user:?}");

    // struct -> JSON text
    println!("{}", serde_json::to_string(&user)?);
    println!("{}", serde_json::to_string_pretty(&user)?);

    // Enums
    let events: Vec<Event> = serde_json::from_str(
        r#"[{"event":"click","x":1,"y":2},{"event":"key_press","key":"a"},{"event":"quit"}]"#,
    )?;
    println!("{events:?}");

    // Untyped JSON: serde_json::Value and the json! macro
    let value = serde_json::json!({
        "name": "demo",
        "sizes": [1, 2, 3],
        "nested": { "ok": true }
    });
    println!("{} {}", value["nested"]["ok"], value["sizes"][1]);
    println!("{:?}", value.get("missing").and_then(|v| v.as_str()));

    // The same derive works for every format: here, TOML
    let settings: Settings = toml::from_str(
        r#"
        title = "demo"

        [server]
        host = "127.0.0.1"
        port = 8080

        [env]
        MODE = "dev"
        "#,
    )?;
    println!("{} {}:{} {:?}", settings.title, settings.server.host, settings.server.port, settings.env);

    // Errors carry line and column
    let bad = serde_json::from_str::<User>(r#"{ "userName": 5 }"#);
    println!("{}", bad.unwrap_err());
    Ok(())
}
```

Most used attributes: `rename`, `rename_all`, `default`, `skip`, `skip_serializing_if`, `flatten` (inline a nested struct), `with` (custom conversion module), `tag` / `untagged` (enum representation), and `deny_unknown_fields`.

### Clap: command-line arguments

```rust
// Cargo.toml:  clap = { version = "4", features = ["derive", "env"] }
use clap::{Parser, Subcommand, ValueEnum};
use std::path::PathBuf;

/// A tiny file utility (this doc comment becomes the --help text)
#[derive(Debug, Parser)]
#[command(name = "ftool", version, about)]
struct Cli {
    /// Increase verbosity (-v, -vv, -vvv)
    #[arg(short, long, action = clap::ArgAction::Count, global = true)]
    verbose: u8,

    /// Output format
    #[arg(long, value_enum, default_value_t = Format::Text)]
    format: Format,

    #[command(subcommand)]
    command: Command,
}

#[derive(Debug, Subcommand)]
enum Command {
    /// Count lines in files
    Count {
        /// Files to read
        #[arg(required = true)]
        files: Vec<PathBuf>,

        /// Skip empty lines
        #[arg(short = 'e', long)]
        skip_empty: bool,
    },
    /// Search for a pattern
    Find {
        pattern: String,

        /// Directory to search
        #[arg(short, long, default_value = ".")]
        dir: PathBuf,

        /// Maximum number of results (also read from $FTOOL_LIMIT)
        #[arg(short = 'n', long, env = "FTOOL_LIMIT", default_value_t = 10)]
        limit: usize,
    },
}

#[derive(Debug, Clone, Copy, ValueEnum)]
enum Format {
    Text,
    Json,
}

fn main() {
    // Cli::parse() reads std::env::args(), prints help or errors, and exits on failure.
    // parse_from lets us demonstrate with fixed arguments:
    let cli = Cli::parse_from(["ftool", "-vv", "--format", "json", "find", "TODO", "-n", "5"]);
    println!("{cli:?}");

    match cli.command {
        Command::Count { files, skip_empty } => {
            println!("counting {} files (skip_empty = {skip_empty})", files.len());
        }
        Command::Find { pattern, dir, limit } => {
            println!("finding {pattern:?} in {} (limit {limit}, {:?})", dir.display(), cli.format);
        }
    }
}
```

You get `--help`, `--version`, typo suggestions, and validation for free. Companion crates: `clap_complete` (shell completions), `indicatif` (progress bars), `dialoguer` (prompts).

### Reqwest: HTTP client

```rust
// Cargo.toml:
//   reqwest = { version = "0.13", features = ["json", "query"] }
//   tokio = { version = "1", features = ["full"] }
//   serde = { version = "1", features = ["derive"] }
//   futures = "0.3"
use serde::{Deserialize, Serialize};
use std::time::Duration;

#[derive(Debug, Deserialize)]
struct Repo {
    full_name: String,
    stargazers_count: u64,
    language: Option<String>,
}

#[derive(Debug, Serialize)]
struct NewPost<'a> {
    title: &'a str,
    body: &'a str,
}

#[tokio::main]
async fn main() -> Result<(), reqwest::Error> {
    // Reuse one Client: it holds a connection pool.
    let client = reqwest::Client::builder()
        .user_agent("rust-guide-example/1.0")
        .timeout(Duration::from_secs(10))
        .build()?;

    // GET + JSON decoding
    let repo: Repo = client
        .get("https://api.github.com/repos/rust-lang/rust")
        .send()
        .await?
        .error_for_status()?            // turn 4xx/5xx into Err
        .json()
        .await?;
    println!("{} has {} stars ({:?})", repo.full_name, repo.stargazers_count, repo.language);

    // POST with a JSON body, query parameters, and headers
    let response = client
        .post("https://httpbin.org/post")
        .query(&[("draft", "true")])
        .header("X-Request-Id", "42")
        .json(&NewPost { title: "Hello", body: "From Rust" })
        .send()
        .await?;
    println!("{} {:?}", response.status(), response.headers().get("content-type"));
    let text = response.text().await?;
    println!("{} bytes", text.len());

    // Several requests concurrently
    let urls = ["https://www.rust-lang.org", "https://crates.io", "https://docs.rs"];
    let results = futures::future::join_all(urls.iter().map(|url| client.get(*url).send())).await;
    for (url, result) in urls.iter().zip(results) {
        match result {
            Ok(r) => println!("{url}: {}", r.status()),
            Err(e) => println!("{url}: failed ({e})"),
        }
    }
    Ok(())
}
```

For scripts and small tools that do not need async, enable reqwest's `blocking` feature or use `ureq`.

### Axum: web server

```rust
// Cargo.toml:
//   axum = "0.8"
//   tokio = { version = "1", features = ["full"] }
//   serde = { version = "1", features = ["derive"] }
//   serde_json = "1"
use axum::{
    extract::{Path, Query, State},
    http::StatusCode,
    response::{IntoResponse, Json},
    routing::get,
    Router,
};
use serde::{Deserialize, Serialize};
use std::collections::HashMap;
use std::sync::{Arc, RwLock};

#[derive(Debug, Clone, Serialize, Deserialize)]
struct Todo {
    id: u64,
    title: String,
    done: bool,
}

#[derive(Debug, Deserialize)]
struct NewTodo {
    title: String,
}

#[derive(Debug, Deserialize)]
struct ListParams {
    done: Option<bool>,
}

// Shared application state: cheap to clone, handed to every handler
#[derive(Clone, Default)]
struct AppState {
    todos: Arc<RwLock<HashMap<u64, Todo>>>,
}

// A custom error type that knows how to become an HTTP response
enum ApiError {
    NotFound(u64),
    Invalid(&'static str),
}

impl IntoResponse for ApiError {
    fn into_response(self) -> axum::response::Response {
        let (status, message) = match self {
            ApiError::NotFound(id) => (StatusCode::NOT_FOUND, format!("todo {id} not found")),
            ApiError::Invalid(why) => (StatusCode::BAD_REQUEST, why.to_string()),
        };
        (status, Json(serde_json::json!({ "error": message }))).into_response()
    }
}

// Handlers are plain async functions; their arguments are "extractors".
async fn list(State(state): State<AppState>, Query(params): Query<ListParams>) -> Json<Vec<Todo>> {
    let todos = state.todos.read().unwrap();
    let mut items: Vec<Todo> = todos
        .values()
        .filter(|t| params.done.is_none_or(|d| t.done == d))
        .cloned()
        .collect();
    items.sort_by_key(|t| t.id);
    Json(items)
}

async fn create(
    State(state): State<AppState>,
    Json(input): Json<NewTodo>,
) -> Result<(StatusCode, Json<Todo>), ApiError> {
    if input.title.trim().is_empty() {
        return Err(ApiError::Invalid("title must not be empty"));
    }
    let mut todos = state.todos.write().unwrap();
    let id = todos.keys().max().map_or(1, |max| max + 1);
    let todo = Todo { id, title: input.title, done: false };
    todos.insert(id, todo.clone());
    Ok((StatusCode::CREATED, Json(todo)))
}

async fn get_one(State(state): State<AppState>, Path(id): Path<u64>) -> Result<Json<Todo>, ApiError> {
    let todos = state.todos.read().unwrap();
    todos.get(&id).cloned().map(Json).ok_or(ApiError::NotFound(id))
}

async fn remove(State(state): State<AppState>, Path(id): Path<u64>) -> Result<StatusCode, ApiError> {
    let mut todos = state.todos.write().unwrap();
    todos.remove(&id).map(|_| StatusCode::NO_CONTENT).ok_or(ApiError::NotFound(id))
}

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let app = Router::new()
        .route("/", get(|| async { "todo service" }))
        .route("/todos", get(list).post(create))
        .route("/todos/{id}", get(get_one).delete(remove))
        .with_state(AppState::default());

    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000").await?;
    println!("listening on http://{}", listener.local_addr()?);
    axum::serve(listener, app).await
}
```

```bash
curl -X POST localhost:3000/todos -H 'content-type: application/json' -d '{"title":"write docs"}'
curl 'localhost:3000/todos?done=false'
curl -X DELETE localhost:3000/todos/1
```

Middleware (logging, CORS, compression, timeouts, auth) comes from the `tower` and `tower-http` crates and is attached with `.layer(...)`.

### SQLx: databases

```rust
// Cargo.toml:
//   sqlx = { version = "0.9", features = ["sqlite", "runtime-tokio"] }
//   tokio = { version = "1", features = ["full"] }
use sqlx::sqlite::SqlitePoolOptions;
use sqlx::FromRow;

#[derive(Debug, FromRow)]
struct Book {
    id: i64,
    title: String,
    year: i64,
}

#[tokio::main]
async fn main() -> Result<(), sqlx::Error> {
    // A pool of connections; `sqlite::memory:` is a throwaway in-memory database.
    let pool = SqlitePoolOptions::new()
        .max_connections(1)
        .connect("sqlite::memory:")
        .await?;

    sqlx::query(
        "CREATE TABLE books (
            id    INTEGER PRIMARY KEY AUTOINCREMENT,
            title TEXT NOT NULL,
            year  INTEGER NOT NULL
        )",
    )
    .execute(&pool)
    .await?;

    // Always bind parameters; never build SQL with format!
    for (title, year) in [("The Rust Programming Language", 2018), ("Programming Rust", 2021)] {
        let result = sqlx::query("INSERT INTO books (title, year) VALUES (?, ?)")
            .bind(title)
            .bind(year)
            .execute(&pool)
            .await?;
        println!("inserted row {}", result.last_insert_rowid());
    }

    // Map rows onto a struct
    let books: Vec<Book> = sqlx::query_as("SELECT id, title, year FROM books WHERE year >= ? ORDER BY year")
        .bind(2000)
        .fetch_all(&pool)
        .await?;
    for b in &books {
        println!("{} {} ({})", b.id, b.title, b.year);
    }

    // One row, or none
    let missing: Option<Book> = sqlx::query_as("SELECT id, title, year FROM books WHERE id = ?")
        .bind(999)
        .fetch_optional(&pool)
        .await?;
    println!("{missing:?}");

    // A single scalar value
    let count: i64 = sqlx::query_scalar("SELECT COUNT(*) FROM books").fetch_one(&pool).await?;
    println!("{count} books");

    // Transactions roll back automatically unless committed
    let mut tx = pool.begin().await?;
    sqlx::query("UPDATE books SET year = year + 1 WHERE id = ?")
        .bind(1)
        .execute(&mut *tx)
        .await?;
    tx.commit().await?;
    Ok(())
}
```

The same code works with PostgreSQL and MySQL by changing the feature and the pool type. SQLx's `query!` macros can additionally check your SQL against a real database **at compile time**. Alternatives: `diesel` (typed query builder), `sea-orm` (async ORM), `rusqlite` (synchronous SQLite).

### egui: desktop GUI

**egui** is an *immediate mode* GUI library: there is no widget tree to keep in sync and there are no callbacks. Every frame, your code describes the whole interface from your application state, and each widget call returns a `Response` you can query right away (`.clicked()`, `.changed()`, `.hovered()`). **eframe** is the companion framework that opens the window and runs the event loop on Windows, macOS, Linux, and the web (WebAssembly).

```rust
// Cargo.toml:  eframe = "0.38"
use eframe::egui;

#[derive(Debug, Clone, Copy, PartialEq)]
enum Filter {
    All,
    Open,
    Done,
}

struct Task {
    title: String,
    done: bool,
}

struct TaskApp {
    tasks: Vec<Task>,
    draft: String,
    filter: Filter,
    text_scale: f32,
    dark_mode: bool,
    show_about: bool,
}

impl TaskApp {
    fn new(_cc: &eframe::CreationContext<'_>) -> Self {
        // `cc` gives access to the egui context (fonts, style) and saved state.
        TaskApp {
            tasks: vec![
                Task { title: "Learn ownership".into(), done: true },
                Task { title: "Build a GUI".into(), done: false },
            ],
            draft: String::new(),
            filter: Filter::All,
            text_scale: 1.0,
            dark_mode: true,
            show_about: false,
        }
    }

    fn add_task(&mut self) {
        let title = self.draft.trim();
        if !title.is_empty() {
            self.tasks.push(Task { title: title.to_string(), done: false });
            self.draft.clear();
        }
    }
}

impl eframe::App for TaskApp {
    // Called every frame: describe the whole UI from the current state.
    fn ui(&mut self, ui: &mut egui::Ui, _frame: &mut eframe::Frame) {
        let theme = if self.dark_mode { egui::Theme::Dark } else { egui::Theme::Light };
        ui.ctx().set_theme(theme);
        ui.ctx().set_zoom_factor(self.text_scale);

        // Top bar
        egui::Panel::top("top_bar").show(ui, |ui| {
            ui.horizontal(|ui| {
                ui.heading("Tasks");
                ui.separator();
                ui.selectable_value(&mut self.filter, Filter::All, "All");
                ui.selectable_value(&mut self.filter, Filter::Open, "Open");
                ui.selectable_value(&mut self.filter, Filter::Done, "Done");
                if ui.button("About").clicked() {
                    self.show_about = true;
                }
            });
        });

        // Side panel with settings
        egui::Panel::left("settings").show(ui, |ui| {
            ui.label("Settings");
            ui.checkbox(&mut self.dark_mode, "Dark mode");
            ui.add(egui::Slider::new(&mut self.text_scale, 0.75..=2.0).text("zoom"));

            let done = self.tasks.iter().filter(|t| t.done).count();
            let progress = if self.tasks.is_empty() { 0.0 } else { done as f32 / self.tasks.len() as f32 };
            ui.add(egui::ProgressBar::new(progress).text(format!("{done}/{}", self.tasks.len())));

            if ui.button("Clear finished").clicked() {
                self.tasks.retain(|t| !t.done);
            }
        });

        // Main area
        egui::CentralPanel::default().show(ui, |ui| {
            ui.horizontal(|ui| {
                let input = ui.add(
                    egui::TextEdit::singleline(&mut self.draft).hint_text("What needs doing?"),
                );
                let pressed_enter = input.lost_focus() && ui.input(|i| i.key_pressed(egui::Key::Enter));
                if ui.button("Add").clicked() || pressed_enter {
                    self.add_task();
                    input.request_focus();
                }
            });
            ui.separator();

            let filter = self.filter;
            let mut remove = None;
            egui::ScrollArea::vertical().show(ui, |ui| {
                for (index, task) in self.tasks.iter_mut().enumerate() {
                    let visible = match filter {
                        Filter::All => true,
                        Filter::Open => !task.done,
                        Filter::Done => task.done,
                    };
                    if !visible {
                        continue;
                    }
                    ui.horizontal(|ui| {
                        ui.checkbox(&mut task.done, "");
                        if task.done {
                            ui.label(egui::RichText::new(&task.title).strikethrough().weak());
                        } else {
                            ui.label(&task.title);
                        }
                        if ui.small_button("x").on_hover_text("Delete").clicked() {
                            remove = Some(index);
                        }
                    });
                }
            });
            if let Some(index) = remove {
                self.tasks.remove(index);
            }
        });

        // A floating window; `open` adds a close button bound to the bool
        egui::Window::new("About")
            .open(&mut self.show_about)
            .resizable(false)
            .show(ui.ctx(), |ui| {
                ui.label("A small egui demo.");
                ui.hyperlink_to("egui on GitHub", "https://github.com/emilk/egui");
            });
    }
}

fn main() -> eframe::Result {
    let options = eframe::NativeOptions {
        viewport: egui::ViewportBuilder::default()
            .with_title("Tasks")
            .with_inner_size([520.0, 380.0]),
        ..Default::default()
    };
    eframe::run_native("tasks", options, Box::new(|cc| Ok(Box::new(TaskApp::new(cc)))))
}
```

How to read it:

- **State lives in your struct.** Widgets take `&mut` references to it (`ui.checkbox(&mut self.dark_mode, ..)`) and edit it in place.
- **Layout is code.** `ui.horizontal(|ui| ...)`, `ui.vertical(..)`, `ui.columns(..)`, and `egui::Grid` nest closures; panels (`Panel::top/bottom/left/right`, `CentralPanel`) divide the window; `Window` and `Area` float above it.
- **Events are return values.** `if ui.button("Add").clicked() { ... }`.
- **Do not block in `ui`.** It runs every frame. Run slow work on a thread or async task, send results through a channel, and call `ctx.request_repaint()` when they arrive.

The widgets you will use most:

| Widget | Call |
|---|---|
| Text | `ui.label(..)`, `ui.heading(..)`, `ui.monospace(..)`, `egui::RichText::new(..).strong().color(..)` |
| Buttons | `ui.button(..)`, `ui.small_button(..)`, `ui.toggle_value(&mut bool, ..)` |
| Choices | `ui.checkbox(..)`, `ui.radio_value(..)`, `ui.selectable_value(..)`, `egui::ComboBox` |
| Numbers | `egui::Slider::new(&mut v, 0.0..=1.0)`, `egui::DragValue::new(&mut v)` |
| Text input | `ui.text_edit_singleline(&mut s)`, `ui.text_edit_multiline(&mut s)` |
| Containers | `ui.group(..)`, `ui.collapsing("title", ..)`, `egui::ScrollArea`, `egui::Grid`, `egui::Window` |
| Feedback | `egui::ProgressBar`, `ui.spinner()`, `.on_hover_text(..)`, `ui.colored_label(..)` |
| Custom drawing | `ui.painter()` with lines, rectangles, circles, and text |

Companion crates: `egui_extras` (tables, images, date picker), `egui_plot` (charts), `rfd` (native file dialogs), and eframe's `persistence` feature (save state between runs). The live demo at [egui.rs](https://www.egui.rs) shows every widget with its source.

> **Version note.** egui is still `0.x` and its API changes between releases. This example targets **eframe 0.38**, where `App::ui` receives a `Ui` and panels are shown on that `ui`. Tutorials written for older versions implement `App::update(&mut self, ctx, frame)` and use `TopBottomPanel` / `SidePanel` with `.show(ctx, ..)` instead. If the code does not compile, compare the `eframe` version in your `Cargo.toml` with the examples in the egui repository for that release.

### egui in depth

The example above is enough for a simple tool. Real applications also need forms, custom drawing, background work, saved state, charts, and styling. Each program below is complete and compiles against **eframe 0.38**.

#### Layout and the common widgets

```rust
// Cargo.toml:  eframe = "0.38"
use eframe::egui;

#[derive(Debug, Clone, Copy, PartialEq)]
enum Shape {
    Circle,
    Square,
    Triangle,
}

struct FormApp {
    name: String,
    notes: String,
    shape: Shape,
    size: f32,
    count: u32,
    color: [f32; 3],
    agreed: bool,
    log: Vec<String>,
}

impl eframe::App for FormApp {
    fn ui(&mut self, ui: &mut egui::Ui, _frame: &mut eframe::Frame) {
        egui::CentralPanel::default().show(ui, |ui| {
            ui.heading("Order form");

            // Grid: aligned label/widget rows. Call end_row() after each row.
            egui::Grid::new("form")
                .num_columns(2)
                .spacing([24.0, 8.0])
                .striped(true)
                .show(ui, |ui| {
                    ui.label("Name");
                    ui.text_edit_singleline(&mut self.name);
                    ui.end_row();

                    ui.label("Shape");
                    egui::ComboBox::from_id_salt("shape")
                        .selected_text(format!("{:?}", self.shape))
                        .show_ui(ui, |ui| {
                            for shape in [Shape::Circle, Shape::Square, Shape::Triangle] {
                                ui.selectable_value(&mut self.shape, shape, format!("{shape:?}"));
                            }
                        });
                    ui.end_row();

                    ui.label("Size");
                    ui.add(egui::Slider::new(&mut self.size, 1.0..=100.0).suffix(" px"));
                    ui.end_row();

                    ui.label("Count");
                    ui.add(egui::DragValue::new(&mut self.count).range(0..=99).speed(0.2));
                    ui.end_row();

                    ui.label("Color");
                    ui.color_edit_button_rgb(&mut self.color);
                    ui.end_row();
                });

            ui.separator();

            // The same value edited by a different widget: both stay in sync automatically
            ui.horizontal(|ui| {
                ui.radio_value(&mut self.shape, Shape::Circle, "Circle");
                ui.radio_value(&mut self.shape, Shape::Square, "Square");
                ui.radio_value(&mut self.shape, Shape::Triangle, "Triangle");
            });

            ui.collapsing("Notes", |ui| {
                ui.text_edit_multiline(&mut self.notes);
            });

            ui.checkbox(&mut self.agreed, "I have checked the order");

            // Disable a widget (or a whole region with add_enabled_ui)
            let submit = ui
                .add_enabled(self.agreed, egui::Button::new("Submit"))
                .on_hover_text("Adds the order to the log")
                .on_disabled_hover_text("Tick the box first");
            if submit.clicked() {
                self.log.push(format!("{} x {:?} ({} px) for {}", self.count, self.shape, self.size, self.name));
            }

            // Two equal columns
            ui.columns(2, |columns| {
                columns[0].label("Left column");
                columns[1].label(format!("{} orders", self.log.len()));
            });

            // Right-click menu on any widget
            ui.label("Log (right-click to clear)").context_menu(|ui| {
                if ui.button("Clear log").clicked() {
                    self.log.clear();
                    ui.close();
                }
            });
            egui::ScrollArea::vertical().max_height(120.0).show(ui, |ui| {
                for line in &self.log {
                    ui.monospace(line);
                }
            });

            // Push widgets to the other side of the row
            ui.with_layout(egui::Layout::right_to_left(egui::Align::Center), |ui| {
                if ui.button("Reset").clicked() {
                    self.name.clear();
                    self.count = 1;
                }
            });
        });
    }
}

fn main() -> eframe::Result {
    let app = FormApp {
        name: "Ferris".into(),
        notes: String::new(),
        shape: Shape::Circle,
        size: 24.0,
        count: 1,
        color: [0.9, 0.4, 0.1],
        agreed: false,
        log: Vec::new(),
    };
    eframe::run_native("form", eframe::NativeOptions::default(), Box::new(|_cc| Ok(Box::new(app))))
}
```

Layout tools at a glance:

| Tool | Use |
|---|---|
| `ui.horizontal(..)` / `ui.vertical(..)` | Put widgets in a row or a column |
| `ui.horizontal_wrapped(..)` | A row that wraps onto the next line |
| `egui::Grid` | Aligned rows and columns (forms) |
| `ui.columns(n, ..)` | `n` equal-width columns |
| `ui.with_layout(Layout::right_to_left(..), ..)` | Custom direction and alignment |
| `ui.group(..)`, `ui.collapsing(..)`, `ui.indent(..)` | Visual grouping |
| `egui::ScrollArea` | Scrollable region |
| `ui.add_space(8.0)`, `ui.separator()` | Spacing |
| `Panel`, `CentralPanel`, `Window` | Top-level regions |

Widgets are identified by an `Id` derived from their position and label. When you create interactive widgets in a loop with identical labels, wrap each iteration in `ui.push_id(index, |ui| ...)` so they do not share state.

#### Custom painting

Every `Ui` has a `Painter` for drawing shapes directly. `allocate_painter` reserves an area, tells egui which input it should react to, and returns a painter clipped to that area:

```rust
// Cargo.toml:  eframe = "0.38"
use eframe::egui;

struct Canvas {
    strokes: Vec<Vec<egui::Pos2>>,
    color: egui::Color32,
    width: f32,
}

impl eframe::App for Canvas {
    fn ui(&mut self, ui: &mut egui::Ui, _frame: &mut eframe::Frame) {
        egui::Panel::top("tools").show(ui, |ui| {
            ui.horizontal(|ui| {
                ui.color_edit_button_srgba(&mut self.color);
                ui.add(egui::Slider::new(&mut self.width, 1.0..=12.0).text("width"));
                if ui.button("Clear").clicked() {
                    self.strokes.clear();
                }
                ui.label(format!("{} strokes", self.strokes.len()));
            });
        });

        egui::CentralPanel::default().show(ui, |ui| {
            // Reserve the remaining space and get a painter clipped to it.
            // `Sense` says which interactions the area should react to.
            let (response, painter) = ui.allocate_painter(ui.available_size(), egui::Sense::drag());
            let rect = response.rect;

            // Input: start a stroke on press, extend it while dragging
            if response.drag_started() {
                self.strokes.push(Vec::new());
            }
            if response.dragged()
                && let Some(pos) = response.interact_pointer_pos()
                && let Some(stroke) = self.strokes.last_mut()
            {
                stroke.push(pos);
            }

            // Drawing: everything is repainted every frame
            painter.rect_filled(rect, 6.0, egui::Color32::from_gray(24));
            for points in &self.strokes {
                painter.line(points.clone(), egui::Stroke::new(self.width, self.color));
            }

            // Other primitives
            let center = rect.center();
            painter.circle_stroke(center, 40.0, egui::Stroke::new(1.0, egui::Color32::GRAY));
            painter.line_segment(
                [rect.left_top(), rect.right_bottom()],
                egui::Stroke::new(1.0, egui::Color32::DARK_GRAY),
            );
            painter.text(
                rect.left_top() + egui::vec2(8.0, 8.0),
                egui::Align2::LEFT_TOP,
                "Drag to draw",
                egui::FontId::proportional(14.0),
                egui::Color32::WHITE,
            );
            if let Some(pos) = response.hover_pos() {
                painter.circle_filled(pos, self.width / 2.0, self.color);
            }
        });
    }
}

fn main() -> eframe::Result {
    let app = Canvas { strokes: Vec::new(), color: egui::Color32::LIGHT_BLUE, width: 3.0 };
    eframe::run_native("canvas", eframe::NativeOptions::default(), Box::new(|_cc| Ok(Box::new(app))))
}
```

The same technique builds custom widgets: allocate a rectangle with `ui.allocate_exact_size(size, Sense::click())`, draw into it with `ui.painter()`, and return the `Response`.

#### Background work without freezing the window

`ui` runs on the main thread once per frame, so anything slow (network, disk, heavy computation) must happen elsewhere. The pattern: spawn a thread, send results over a channel, and call `request_repaint()` so the window wakes up to show them.

```rust
// Cargo.toml:  eframe = "0.38"
use eframe::egui;
use std::sync::mpsc::{self, Receiver};
use std::thread;
use std::time::Duration;

enum Message {
    Progress(f32),
    Done(u64),
}

#[derive(Default)]
struct WorkerApp {
    inbox: Option<Receiver<Message>>,
    progress: f32,
    result: Option<u64>,
}

impl WorkerApp {
    fn start(&mut self, ctx: egui::Context) {
        let (tx, rx) = mpsc::channel();
        self.inbox = Some(rx);
        self.progress = 0.0;
        self.result = None;

        // The slow work runs on its own thread, never inside `ui`.
        thread::spawn(move || {
            let mut sum = 0u64;
            for step in 1..=100u64 {
                thread::sleep(Duration::from_millis(20));    // stands in for real work
                sum += step * step;
                let _ = tx.send(Message::Progress(step as f32 / 100.0));
                ctx.request_repaint();                       // wake the UI so it shows the update
            }
            let _ = tx.send(Message::Done(sum));
            ctx.request_repaint();
        });
    }
}

impl eframe::App for WorkerApp {
    fn ui(&mut self, ui: &mut egui::Ui, _frame: &mut eframe::Frame) {
        // Drain messages without blocking
        let mut finished = false;
        if let Some(inbox) = &self.inbox {
            while let Ok(message) = inbox.try_recv() {
                match message {
                    Message::Progress(p) => self.progress = p,
                    Message::Done(value) => {
                        self.result = Some(value);
                        finished = true;
                    }
                }
            }
        }
        if finished {
            self.inbox = None;
        }

        egui::CentralPanel::default().show(ui, |ui| {
            let running = self.inbox.is_some();
            if ui.add_enabled(!running, egui::Button::new("Start job")).clicked() {
                self.start(ui.ctx().clone());                // Context is cheap to clone and Send
            }
            if running {
                ui.horizontal(|ui| {
                    ui.spinner();
                    ui.add(egui::ProgressBar::new(self.progress).show_percentage());
                });
            }
            if let Some(value) = self.result {
                ui.label(format!("Result: {value}"));
            }
        });
    }
}

fn main() -> eframe::Result {
    eframe::run_native(
        "worker",
        eframe::NativeOptions::default(),
        Box::new(|_cc| Ok(Box::new(WorkerApp::default()))),
    )
}
```

egui only repaints when there is input or when asked. For animations or a clock, call `ctx.request_repaint_after(Duration::from_millis(..))`. With an async runtime, create the Tokio runtime before `run_native`, spawn tasks onto it from the UI, and report back through the same channel-plus-repaint mechanism.

#### Saving state between runs

With eframe's `persistence` feature, any `serde`-serializable state can be restored at startup and saved on exit:

```rust
// Cargo.toml:
//   eframe = { version = "0.38", features = ["persistence"] }
//   serde = { version = "1", features = ["derive"] }
use eframe::egui;
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
#[serde(default)]                       // tolerate fields added in later versions
struct NotesApp {
    text: String,
    font_size: f32,
    #[serde(skip)]                      // runtime-only state is not saved
    saves: u32,
}

impl Default for NotesApp {
    fn default() -> Self {
        NotesApp { text: String::new(), font_size: 16.0, saves: 0 }
    }
}

impl NotesApp {
    fn new(cc: &eframe::CreationContext<'_>) -> Self {
        // Restore the previous session if there is one
        cc.storage
            .and_then(|storage| eframe::get_value(storage, eframe::APP_KEY))
            .unwrap_or_default()
    }
}

impl eframe::App for NotesApp {
    fn ui(&mut self, ui: &mut egui::Ui, _frame: &mut eframe::Frame) {
        egui::CentralPanel::default().show(ui, |ui| {
            ui.add(egui::Slider::new(&mut self.font_size, 10.0..=32.0).text("font size"));
            ui.add(
                egui::TextEdit::multiline(&mut self.text)
                    .font(egui::FontId::proportional(self.font_size))
                    .desired_width(f32::INFINITY)
                    .desired_rows(12),
            );
            ui.label(format!("saved {} times this session", self.saves));
        });
    }

    // Called on shutdown and periodically (see auto_save_interval)
    fn save(&mut self, storage: &mut dyn eframe::Storage) {
        eframe::set_value(storage, eframe::APP_KEY, self);
        self.saves += 1;
    }
}

fn main() -> eframe::Result {
    // The app name decides where the state file is stored on disk.
    eframe::run_native(
        "rust-guide-notes",
        eframe::NativeOptions::default(),
        Box::new(|cc| Ok(Box::new(NotesApp::new(cc)))),
    )
}
```

Window size and position, and egui's own memory (open windows, collapsed headers, scroll positions) are stored the same way.

#### Plots and tables

`egui_plot` adds interactive charts (pan, zoom, hover, legend), and `egui_extras` adds a table that only lays out the rows currently visible:

```rust
// Cargo.toml:  eframe = "0.38"   egui_plot = "0.39"   egui_extras = "0.38"
use eframe::egui;
use egui_extras::{Column, TableBuilder};
use egui_plot::{Legend, Line, Plot, PlotPoints, Points};

struct Dashboard {
    frequency: f64,
    samples: Vec<[f64; 2]>,
}

impl eframe::App for Dashboard {
    fn ui(&mut self, ui: &mut egui::Ui, _frame: &mut eframe::Frame) {
        egui::Panel::left("table").show(ui, |ui| {
            ui.heading("Samples");
            TableBuilder::new(ui)
                .striped(true)
                .column(Column::auto().at_least(40.0))
                .column(Column::remainder())
                .header(20.0, |mut header| {
                    header.col(|ui| {
                        ui.strong("x");
                    });
                    header.col(|ui| {
                        ui.strong("y");
                    });
                })
                .body(|body| {
                    // Only the visible rows are laid out: fine for 100,000 rows
                    body.rows(18.0, self.samples.len(), |mut row| {
                        let [x, y] = self.samples[row.index()];
                        row.col(|ui| {
                            ui.label(format!("{x:.1}"));
                        });
                        row.col(|ui| {
                            ui.label(format!("{y:.3}"));
                        });
                    });
                });
        });

        egui::CentralPanel::default().show(ui, |ui| {
            ui.add(egui::Slider::new(&mut self.frequency, 0.2..=5.0).text("frequency"));

            let frequency = self.frequency;
            let wave: PlotPoints<'_> = (0..=400)
                .map(|i| {
                    let x = i as f64 * 0.025;
                    [x, (x * frequency).sin()]
                })
                .collect();

            Plot::new("signal")
                .legend(Legend::default())
                .x_axis_label("time")
                .y_axis_label("amplitude")
                .show(ui, |plot_ui| {
                    plot_ui.line(Line::new("sin(f·x)", wave));
                    plot_ui.points(Points::new("samples", self.samples.clone()).radius(3.0));
                });
        });
    }
}

fn main() -> eframe::Result {
    let samples = (0..=20).map(|i| [i as f64 * 0.5, (i as f64 * 0.5).sin()]).collect();
    let app = Dashboard { frequency: 1.0, samples };
    eframe::run_native("dashboard", eframe::NativeOptions::default(), Box::new(|_cc| Ok(Box::new(app))))
}
```

`egui_plot` also has bar charts, box plots, filled areas, heat maps, arrows, and text. Its version number does not always match egui's, so check which egui release a given `egui_plot` version depends on.

#### Styling, keyboard input, and the short form

For small tools, `run_ui_native` takes a closure instead of a struct and a trait. This example also sets up spacing, text sizes, and colors once at startup:

```rust
// Cargo.toml:  eframe = "0.38"
use eframe::egui;

fn configure(ctx: &egui::Context) {
    // Light or dark, or follow the system
    ctx.set_theme(egui::ThemePreference::System);

    // Adjust spacing and text sizes for every theme
    ctx.all_styles_mut(|style| {
        style.spacing.item_spacing = egui::vec2(10.0, 8.0);
        style.spacing.button_padding = egui::vec2(12.0, 6.0);
        style.text_styles.insert(egui::TextStyle::Body, egui::FontId::proportional(16.0));
        style.text_styles.insert(egui::TextStyle::Heading, egui::FontId::proportional(26.0));
    });

    // Tweak the colors of one theme
    let mut dark = egui::Visuals::dark();
    dark.override_text_color = Some(egui::Color32::from_rgb(230, 230, 230));
    dark.selection.bg_fill = egui::Color32::from_rgb(200, 90, 20);
    ctx.set_visuals_of(egui::Theme::Dark, dark);
}

fn main() -> eframe::Result {
    let mut clicks = 0;
    let mut configured = false;

    // run_ui_native: no struct, no trait; just a closure that owns its state
    eframe::run_ui_native("counter", eframe::NativeOptions::default(), move |ui, _frame| {
        if !configured {
            configure(ui.ctx());
            configured = true;
        }
        egui::CentralPanel::default().show(ui, |ui| {
            ui.heading("Counter");
            if ui.button("Click me").clicked() {
                clicks += 1;
            }
            ui.label(egui::RichText::new(format!("{clicks} clicks")).strong().size(20.0));
            ui.colored_label(egui::Color32::LIGHT_GREEN, "styled once at startup");

            // Keyboard input
            if ui.input(|i| i.key_pressed(egui::Key::Escape)) {
                ui.ctx().send_viewport_cmd(egui::ViewportCommand::Close);
            }
            if ui.input_mut(|i| i.consume_key(egui::Modifiers::COMMAND, egui::Key::R)) {
                clicks = 0;
            }
        });
    })
}
```

Custom fonts are loaded with `ctx.set_fonts(..)` or `ctx.add_font(..)`, usually from bytes embedded with `include_bytes!`. Images are shown with `ui.image(..)` after installing the loaders from `egui_extras` (features `image` or `all_loaders`).

#### Building for the web

The same `App` runs in a browser, compiled to WebAssembly and drawn on a `<canvas>`:

```bash
rustup target add wasm32-unknown-unknown
cargo install --locked trunk
trunk serve                 # development server with live reload
trunk build --release       # static files in dist/, ready to host anywhere
```

On the web the entry point is different: instead of `eframe::run_native`, a small `wasm32`-only block starts an `eframe::WebRunner` on a canvas element from `index.html`. The official [`eframe_template`](https://github.com/emilk/eframe_template) repository has this wiring ready for both native and web; starting from it is the easiest route. Things that differ in the browser: no threads by default (use async tasks via `wasm-bindgen-futures`), no direct file system access (use `rfd`'s async file dialogs), and state is saved in the browser's local storage.

#### Practical advice

- Keep `ui` fast: aim for well under a millisecond of your own code per frame. Cache expensive results in your state instead of recomputing them every frame.
- Structure larger apps as one struct per screen or panel, each with its own `fn ui(&mut self, ui: &mut egui::Ui)` method called from the top-level `ui`.
- Collect actions during the frame (`let mut delete = None;`) and apply them after the loop, as the task list example does, to avoid mutating a collection while iterating over it.
- Native file dialogs come from the `rfd` crate; system notifications from `notify-rust`; a system tray from `tray-icon`.
- egui exposes its widget tree through AccessKit, so screen readers work without extra code.

**Alternatives.** `iced` (Elm-style, retained), `slint` (declarative markup language), `tauri` (web front end with a Rust back end), `dioxus` (React-like; desktop, web, and mobile), `gtk4` (native GTK bindings), and for terminal interfaces, `ratatui`.

### Tracing: structured logging

```rust
// Cargo.toml:  tracing = "0.1"   tracing-subscriber = "0.3"
use tracing::{debug, error, info, instrument, warn, Level};

#[derive(Debug)]
struct Order {
    id: u32,
    items: usize,
}

// #[instrument] opens a span for every call and records the arguments.
#[instrument(skip(order), fields(order_id = order.id))]
fn process(order: &Order, priority: bool) -> Result<u32, String> {
    debug!(items = order.items, "validating");
    if order.items == 0 {
        warn!("empty order");
        return Err("order has no items".to_string());
    }
    let total = order.items as u32 * 10;
    info!(total, "order processed");          // structured field: total=30
    Ok(total)
}

fn main() {
    // Install a subscriber once, at startup. Libraries only emit events.
    tracing_subscriber::fmt()
        .with_max_level(Level::DEBUG)
        .with_target(false)
        .init();

    info!(version = env!("CARGO_PKG_VERSION"), "starting");

    let span = tracing::info_span!("batch", size = 2);
    let _guard = span.enter();                // events below belong to this span

    for order in [Order { id: 1, items: 3 }, Order { id: 2, items: 0 }] {
        if let Err(e) = process(&order, order.id == 1) {
            error!(error = %e, ?order, "processing failed");   // % = Display, ? = Debug
        }
    }
}
```

In async code, do not hold `span.enter()` across an `.await`; attach the span with `.instrument(span)` or `#[instrument]` instead. The simpler `log` + `env_logger` pair is enough for small tools.

### Regex

```rust
// Cargo.toml:  regex = "1"
use regex::Regex;
use std::sync::LazyLock;

// Compile a regex once, reuse it everywhere
static LOG_LINE: LazyLock<Regex> = LazyLock::new(|| {
    Regex::new(r"^(?P<date>\d{4}-\d{2}-\d{2}) \[(?P<level>[A-Z]+)\] (?P<msg>.*)$").unwrap()
});

fn main() {
    let line = "2026-03-01 [ERROR] disk /dev/sda1 is 97% full";
    if let Some(caps) = LOG_LINE.captures(line) {
        println!("{} | {} | {}", &caps["date"], &caps["level"], &caps["msg"]);
    }

    let digits = Regex::new(r"\d+").unwrap();
    println!("{}", digits.is_match(line));
    let numbers: Vec<u32> = digits.find_iter(line).filter_map(|m| m.as_str().parse().ok()).collect();
    println!("{numbers:?}");
    println!("{}", digits.replace_all("a1b22c333", "#"));          // a#b#c#

    let swap = Regex::new(r"(\w+)@(\w+)").unwrap();
    println!("{}", swap.replace("user@host", "$2:$1"));            // host:user
}
```

The `regex` crate guarantees linear-time matching; in exchange it has no look-around or backreferences (use `fancy-regex` for those).

### Rand

```rust
// Cargo.toml:  rand = "0.10"
use rand::prelude::*;

fn main() {
    let mut rng = rand::rng();                         // fast, thread-local generator

    let die: u8 = rng.random_range(1..=6);
    let coin: bool = rng.random();
    let unit: f64 = rng.random();                      // in [0, 1)
    let lucky = rng.random_bool(0.25);                 // true 25% of the time
    println!("{die} {coin} {unit:.3} {lucky}");

    let mut deck: Vec<u32> = (1..=10).collect();
    deck.shuffle(&mut rng);
    println!("{:?} {:?}", &deck[..3], deck.choose(&mut rng));

    let mut seeded = StdRng::seed_from_u64(42);        // reproducible sequence
    println!("{}", seeded.random_range(0..100));
}
```

`rand` has renamed several functions across its `0.x` releases (`thread_rng` became `rng`, `gen_range` became `random_range`), so older snippets may need small edits.

### Chrono: dates and times

```rust
// Cargo.toml:  chrono = "0.4"
use chrono::{DateTime, Datelike, Duration, NaiveDate, Utc};

fn main() {
    let now: DateTime<Utc> = Utc::now();
    let next_week = now + Duration::days(7);
    println!("{} -> {}", now.format("%Y-%m-%d %H:%M"), next_week.to_rfc3339());

    let date = NaiveDate::parse_from_str("2026-12-25", "%Y-%m-%d").unwrap();
    let start = NaiveDate::from_ymd_opt(2026, 1, 1).unwrap();
    println!("{date} is a {:?}, day {} of the year", date.weekday(), (date - start).num_days() + 1);

    let parsed: DateTime<Utc> = "2026-03-01T12:30:00Z".parse().unwrap();
    println!("{} {}", parsed.timestamp(), parsed.year());
}
```

For measuring elapsed time you need no crate at all: use `std::time::Instant`. `jiff` and `time` are the main alternatives to `chrono`.

### Itertools

```rust
// Cargo.toml:  itertools = "0.15"
use itertools::Itertools;

fn main() {
    let words = ["apple", "avocado", "banana", "blueberry", "cherry"];

    println!("{}", words.iter().join(" | "));
    println!("{:?}", [3, 1, 2, 3, 1].iter().unique().sorted().collect_vec());
    println!("{:?}", (1..=4).tuple_windows::<(_, _)>().collect_vec());
    println!("{:?}", (1..=2).cartesian_product("ab".chars()).collect_vec());
    println!("{}", (1..=4).combinations(2).count());
    println!("{:?}", "mississippi".chars().counts().into_iter().sorted().collect_vec());

    // Group consecutive items that share a key
    for (letter, mut group) in &words.iter().chunk_by(|w| w.chars().next().unwrap()) {
        println!("{letter}: {}", group.join(", "));
    }

    // Fixed-size chunks of any iterator
    for chunk in &(1..=7).chunks(3) {
        print!("{:?} ", chunk.collect_vec());
    }
    println!();
}
```

### Putting libraries together

A typical service or tool combines a handful of these:

| You are building | A common stack |
|---|---|
| CLI tool | `clap` + `anyhow` + `serde` + `indicatif` |
| Web API | `tokio` + `axum` + `sqlx` + `serde` + `tracing` + `thiserror` |
| HTTP client or scraper | `tokio` + `reqwest` + `serde_json` + `scraper` |
| Desktop app | `eframe`/`egui` (+ `rfd`, `egui_plot`), or `tauri`, `iced`, `slint` |
| Data processing | `rayon` + `csv` / `polars` + `itertools` |
| Game | `bevy` or `macroquad` |
| Terminal dashboard | `ratatui` + `crossterm` + `tokio` |

---

## 50. More Libraries by Example

The crates from the ecosystem table that deserve a worked example of their own: terminal and desktop interfaces, a game engine, two more ways to talk to a database, gRPC, parsing, data frames, Python extensions, and a set of small utility crates you will reach for constantly.

As in the previous section, each example names the crate versions it was compiled with. The notes say how far each one was verified.

### Ratatui: terminal user interfaces

`ratatui` draws widgets into a terminal; `crossterm` supplies keyboard input and terminal control. Like egui it is immediate mode: every frame is drawn from your state.

```rust
// Cargo.toml:  ratatui = "0.30"   crossterm = "0.29"
use std::time::Duration;

use crossterm::event::{self, Event, KeyCode, KeyEventKind};
use ratatui::{
    layout::{Constraint, Layout},
    style::{Color, Modifier, Style, Stylize},
    text::Line,
    widgets::{Block, Gauge, List, ListItem, ListState, Paragraph},
    DefaultTerminal, Frame,
};

struct App {
    tasks: Vec<(String, bool)>,
    list_state: ListState,
    quit: bool,
}

impl App {
    fn new() -> Self {
        let tasks = ["Learn ownership", "Write a CLI", "Build a TUI", "Ship it"]
            .into_iter()
            .map(|t| (t.to_string(), false))
            .collect();
        let mut list_state = ListState::default();
        list_state.select(Some(0));
        App { tasks, list_state, quit: false }
    }

    fn on_key(&mut self, key: KeyCode) {
        match key {
            KeyCode::Char('q') | KeyCode::Esc => self.quit = true,
            KeyCode::Down | KeyCode::Char('j') => self.list_state.select_next(),
            KeyCode::Up | KeyCode::Char('k') => self.list_state.select_previous(),
            KeyCode::Char(' ') | KeyCode::Enter => {
                if let Some(index) = self.list_state.selected()
                    && let Some(task) = self.tasks.get_mut(index)
                {
                    task.1 = !task.1;
                }
            }
            _ => {}
        }
    }

    // Like egui, ratatui is immediate mode: redraw everything from the state each frame.
    fn draw(&mut self, frame: &mut Frame) {
        let [header, body, progress, footer] = Layout::vertical([
            Constraint::Length(3),
            Constraint::Min(3),
            Constraint::Length(3),
            Constraint::Length(1),
        ])
        .areas(frame.area());

        frame.render_widget(
            Paragraph::new("Tasks".bold().cyan()).centered().block(Block::bordered()),
            header,
        );

        let items: Vec<ListItem> = self
            .tasks
            .iter()
            .map(|(title, done)| {
                let mark = if *done { "[x]" } else { "[ ]" };
                let line = Line::from(format!("{mark} {title}"));
                ListItem::new(if *done { line.dim().crossed_out() } else { line })
            })
            .collect();
        let list = List::new(items)
            .block(Block::bordered().title("To do"))
            .highlight_style(Style::new().fg(Color::Yellow).add_modifier(Modifier::BOLD))
            .highlight_symbol("> ");
        frame.render_stateful_widget(list, body, &mut self.list_state);

        let done = self.tasks.iter().filter(|t| t.1).count();
        let gauge = Gauge::default()
            .block(Block::bordered().title("Progress"))
            .gauge_style(Color::Green)
            .ratio(done as f64 / self.tasks.len() as f64)
            .label(format!("{done}/{}", self.tasks.len()));
        frame.render_widget(gauge, progress);

        frame.render_widget(Line::from("up/down: move   space: toggle   q: quit").dim(), footer);
    }

    fn run(&mut self, terminal: &mut DefaultTerminal) -> std::io::Result<()> {
        while !self.quit {
            terminal.draw(|frame| self.draw(frame))?;
            // Wait briefly for input so the loop can also do periodic work
            if event::poll(Duration::from_millis(100))?
                && let Event::Key(key) = event::read()?
                && key.kind == KeyEventKind::Press
            {
                self.on_key(key.code);
            }
        }
        Ok(())
    }
}

fn main() -> std::io::Result<()> {
    let mut terminal = ratatui::init();        // raw mode + alternate screen + panic hook
    let result = App::new().run(&mut terminal);
    ratatui::restore();                        // always give the terminal back
    result
}

#[cfg(test)]
mod tests {
    use super::*;
    use ratatui::{backend::TestBackend, Terminal};

    // A TUI can be tested without a terminal by rendering into a buffer.
    #[test]
    fn renders_and_toggles() {
        let mut app = App::new();
        app.on_key(KeyCode::Char(' '));        // finish the first task
        app.on_key(KeyCode::Down);

        let mut terminal = Terminal::new(TestBackend::new(44, 13)).unwrap();
        terminal.draw(|frame| app.draw(frame)).unwrap();

        let screen = terminal.backend().to_string();
        println!("{screen}");
        assert!(screen.contains("[x] Learn ownership"));
        assert!(screen.contains("> [ ] Write a CLI"));
        assert!(screen.contains("1/4"));
    }
}
```

The test at the bottom renders the interface into an in-memory buffer; this is what it draws:

```text
┌──────────────────────────────────────────┐
│                   Tasks                  │
└──────────────────────────────────────────┘
┌To do─────────────────────────────────────┐
│  [x] Learn ownership                     │
│> [ ] Write a CLI                         │
│  [ ] Build a TUI                         │
│  [ ] Ship it                             │
└──────────────────────────────────────────┘
┌Progress──────────────────────────────────┐
│███████████        1/4                    │
└──────────────────────────────────────────┘
up/down: move   space: toggle   q: quit
```

More widgets: `Table`, `Tabs`, `Chart`, `BarChart`, `Sparkline`, `Canvas`, `Scrollbar`. For text input use the `tui-input` or `tui-textarea` crates. For async apps, read events with crossterm's `EventStream` inside `tokio::select!`.

### Bevy: a game engine built on an ECS

Bevy organizes everything as an **Entity Component System**: *entities* are IDs, *components* are plain data attached to them, and *systems* are functions that query for the components they need. The engine schedules systems in parallel automatically.

The first example has no window at all, which makes the ECS itself easy to see:

```rust
// Cargo.toml:  bevy = "0.19"
use bevy::{app::ScheduleRunnerPlugin, prelude::*};
use std::time::Duration;

// Components: plain data attached to entities
#[derive(Component)]
struct Creature(&'static str);

#[derive(Component)]
struct Health(i32);

#[derive(Component)]
struct Poisoned {
    per_tick: i32,
}

#[derive(Component)]
struct Regenerates(i32);

// A resource: one global value
#[derive(Resource, Default)]
struct Tick(u32);

// A message: sent by one system, read by others
#[derive(Message)]
struct Died {
    name: &'static str,
    tick: u32,
}

// Systems are ordinary functions. Their parameters say which data they need,
// and Bevy runs systems that do not conflict in parallel.
fn setup(mut commands: Commands) {
    commands.spawn((Creature("knight"), Health(30), Regenerates(2)));
    commands.spawn((Creature("goblin"), Health(12), Poisoned { per_tick: 5 }));
    commands.spawn((Creature("troll"), Health(40), Poisoned { per_tick: 9 }, Regenerates(3)));
}

fn advance(mut tick: ResMut<Tick>) {
    tick.0 += 1;
}

// A query: every entity that has BOTH components
fn poison(mut query: Query<(&mut Health, &Poisoned)>) {
    for (mut health, poison) in &mut query {
        health.0 -= poison.per_tick;
    }
}

fn regenerate(mut query: Query<(&mut Health, &Regenerates)>) {
    for (mut health, regen) in &mut query {
        health.0 += regen.0;
    }
}

fn bury(
    mut commands: Commands,
    tick: Res<Tick>,
    query: Query<(Entity, &Creature, &Health)>,
    mut deaths: MessageWriter<Died>,
) {
    for (entity, creature, health) in &query {
        if health.0 <= 0 {
            commands.entity(entity).despawn();         // structural changes are queued as commands
            deaths.write(Died { name: creature.0, tick: tick.0 });
        }
    }
}

fn report(mut deaths: MessageReader<Died>) {
    for death in deaths.read() {
        println!("tick {}: the {} died", death.tick, death.name);
    }
}

fn finish(
    tick: Res<Tick>,
    survivors: Query<(&Creature, &Health)>,
    poisoned: Query<(), With<Poisoned>>,               // a filter: we only need to know whether any exist
    mut exit: MessageWriter<AppExit>,
) {
    if poisoned.is_empty() || tick.0 >= 20 {
        for (creature, health) in &survivors {
            println!("after {} ticks the {} has {} hp", tick.0, creature.0, health.0);
        }
        exit.write(AppExit::Success);
    }
}

fn main() {
    App::new()
        // MinimalPlugins: the scheduler and time, but no window or renderer
        .add_plugins(MinimalPlugins.set(ScheduleRunnerPlugin::run_loop(Duration::from_millis(1))))
        .init_resource::<Tick>()
        .add_message::<Died>()
        .add_systems(Startup, setup)
        // chain(): run these in order instead of in parallel
        .add_systems(Update, (advance, poison, regenerate, bury, report, finish).chain())
        .run();
}
```

```text
tick 3: the goblin died
tick 7: the troll died
after 7 ticks the knight has 44 hp
```

With `DefaultPlugins` the same structure gets a window, a renderer, input, and assets:

```rust
// Cargo.toml:  bevy = "0.19"
use bevy::prelude::*;

#[derive(Component)]
struct Player {
    speed: f32,
}

#[derive(Component)]
struct Spinner {
    turns_per_second: f32,
}

fn setup(mut commands: Commands) {
    commands.spawn(Camera2d);

    // An entity is created from a tuple of components
    commands.spawn((
        Sprite::from_color(Color::srgb(0.95, 0.45, 0.1), Vec2::splat(48.0)),
        Transform::from_xyz(0.0, 0.0, 0.0),
        Player { speed: 300.0 },
    ));

    for (x, turns_per_second) in [(-200.0, 0.25), (200.0, -0.5)] {
        commands.spawn((
            Sprite::from_color(Color::srgb(0.3, 0.6, 0.9), Vec2::new(80.0, 20.0)),
            Transform::from_xyz(x, 120.0, 0.0),
            Spinner { turns_per_second },
        ));
    }

    commands.spawn((Text2d::new("Arrow keys move, Esc quits"), Transform::from_xyz(0.0, -200.0, 0.0)));
}

// `Single` is a query that must match exactly one entity
fn move_player(
    keys: Res<ButtonInput<KeyCode>>,
    time: Res<Time>,
    player: Single<(&mut Transform, &Player)>,
) {
    let (mut transform, player) = player.into_inner();

    let mut direction = Vec2::ZERO;
    if keys.pressed(KeyCode::ArrowLeft) {
        direction.x -= 1.0;
    }
    if keys.pressed(KeyCode::ArrowRight) {
        direction.x += 1.0;
    }
    if keys.pressed(KeyCode::ArrowUp) {
        direction.y += 1.0;
    }
    if keys.pressed(KeyCode::ArrowDown) {
        direction.y -= 1.0;
    }

    // Multiply by the frame time so the speed does not depend on the frame rate
    let step = direction.normalize_or_zero() * player.speed * time.delta_secs();
    transform.translation += step.extend(0.0);
}

fn spin(time: Res<Time>, mut spinners: Query<(&mut Transform, &Spinner)>) {
    for (mut transform, spinner) in &mut spinners {
        transform.rotate_z(spinner.turns_per_second * std::f32::consts::TAU * time.delta_secs());
    }
}

fn quit_on_escape(keys: Res<ButtonInput<KeyCode>>, mut exit: MessageWriter<AppExit>) {
    if keys.just_pressed(KeyCode::Escape) {
        exit.write(AppExit::Success);
    }
}

fn main() {
    App::new()
        .add_plugins(DefaultPlugins.set(WindowPlugin {
            primary_window: Some(Window {
                title: "Bevy demo".to_string(),
                ..default()
            }),
            ..default()
        }))
        .insert_resource(ClearColor(Color::srgb(0.08, 0.08, 0.12)))
        .add_systems(Startup, setup)
        .add_systems(Update, (move_player, spin, quit_on_escape))
        .run();
}
```

The ideas to keep:

| Concept | In code |
|---|---|
| Entity | `commands.spawn((ComponentA, ComponentB))` |
| Component | `#[derive(Component)] struct Health(i32);` |
| Resource (global singleton) | `#[derive(Resource)]`, accessed with `Res<T>` / `ResMut<T>` |
| System | Any function whose parameters are queries, resources, commands, ... |
| Query | `Query<(&mut Transform, &Player), With<Alive>>`; `Single<..>` for exactly one match |
| Schedule | `Startup` (once), `Update` (every frame), `FixedUpdate` (fixed time step) |
| Message | `MessageWriter<T>` / `MessageReader<T>` for communication between systems |
| Plugin | A bundle of systems and resources: how Bevy itself and third-party crates are packaged |

> **Version note.** Bevy releases a new `0.x` roughly every few months, and most releases rename or reshape parts of the API (for example, buffered events became *messages*). These examples target **0.19**; a newer release exists but needs a newer compiler than the one used for this guide. Each release comes with a migration guide. On Linux, building Bevy with default features needs the ALSA and udev development packages. For much faster rebuilds during development, enable the `dynamic_linking` feature.

Lighter alternatives for simple 2D games: `macroquad` and `ggez`.

### Iced: an Elm-style GUI

Where egui redraws from state every frame, `iced` follows the Elm architecture: **state**, **messages** that describe what happened, an **update** function that changes the state, and a **view** function that turns the state into widgets.

```rust
// Cargo.toml:  iced = "0.14"
use iced::widget::{button, checkbox, column, container, progress_bar, row, scrollable, slider, text, text_input};
use iced::{Element, Fill, Theme};

#[derive(Debug, Clone)]
struct Task {
    title: String,
    done: bool,
}

struct App {
    tasks: Vec<Task>,
    draft: String,
    text_size: f32,
    dark: bool,
}

impl Default for App {
    fn default() -> Self {
        App {
            tasks: vec![
                Task { title: "Learn ownership".into(), done: true },
                Task { title: "Build a GUI".into(), done: false },
            ],
            draft: String::new(),
            text_size: 16.0,
            dark: true,
        }
    }
}

// Every interaction is described by a message...
#[derive(Debug, Clone)]
enum Message {
    DraftChanged(String),
    Add,
    Toggled(usize, bool),
    Delete(usize),
    TextSizeChanged(f32),
    ThemeToggled(bool),
}

impl App {
    // ...`update` is the only place where the state changes...
    fn update(&mut self, message: Message) {
        match message {
            Message::DraftChanged(value) => self.draft = value,
            Message::Add => {
                let title = self.draft.trim();
                if !title.is_empty() {
                    self.tasks.push(Task { title: title.to_string(), done: false });
                    self.draft.clear();
                }
            }
            Message::Toggled(index, done) => {
                if let Some(task) = self.tasks.get_mut(index) {
                    task.done = done;
                }
            }
            Message::Delete(index) => {
                if index < self.tasks.len() {
                    self.tasks.remove(index);
                }
            }
            Message::TextSizeChanged(size) => self.text_size = size,
            Message::ThemeToggled(dark) => self.dark = dark,
        }
    }

    // ...and `view` is a pure function from the state to a widget tree.
    fn view(&self) -> Element<'_, Message> {
        let input = row![
            text_input("What needs doing?", &self.draft)
                .on_input(Message::DraftChanged)
                .on_submit(Message::Add),
            button("Add").on_press(Message::Add),
        ]
        .spacing(8);

        let tasks = column(self.tasks.iter().enumerate().map(|(index, task)| {
            row![
                checkbox(task.done)
                    .label(task.title.as_str())
                    .text_size(self.text_size)
                    .on_toggle(move |done| Message::Toggled(index, done))
                    .width(Fill),
                button("x").on_press(Message::Delete(index)),
            ]
            .spacing(8)
            .into()
        }))
        .spacing(6);

        let done = self.tasks.iter().filter(|t| t.done).count();
        let footer = row![
            text(format!("{done}/{} done", self.tasks.len())),
            progress_bar(0.0..=self.tasks.len().max(1) as f32, done as f32),
        ]
        .spacing(12);

        let settings = row![
            checkbox(self.dark).label("Dark").on_toggle(Message::ThemeToggled),
            slider(12.0..=28.0, self.text_size, Message::TextSizeChanged),
        ]
        .spacing(12);

        container(
            column![text("Tasks").size(28), input, scrollable(tasks).height(Fill), footer, settings]
                .spacing(14),
        )
        .padding(20)
        .into()
    }

    fn theme(&self) -> Theme {
        if self.dark { Theme::Dark } else { Theme::Light }
    }
}

fn main() -> iced::Result {
    iced::application(App::default, App::update, App::view)
        .title("Tasks")
        .theme(App::theme)
        .window_size((480.0, 420.0))
        .run()
}
```

For side effects (HTTP requests, timers, file dialogs), `update` returns a `Task<Message>` and long-running sources are declared as a `Subscription`. iced is also `0.x`: check the version when following tutorials.

### Tauri: web front end, Rust back end

Tauri apps render an HTML/CSS/JavaScript interface in the operating system's web view and call into Rust for everything else. The result is far smaller than an Electron app. A project is created with `npm create tauri-app@latest` and has two halves:

```rust
// src-tauri/src/lib.rs   (Cargo.toml: tauri = "2")
use std::sync::Mutex;

struct AppState {
    notes: Mutex<Vec<String>>,
}

// A command: callable from JavaScript. Arguments and results are (de)serialized with serde.
#[tauri::command]
fn add_note(text: String, state: tauri::State<'_, AppState>) -> Result<usize, String> {
    if text.trim().is_empty() {
        return Err("a note cannot be empty".to_string());     // becomes a rejected promise
    }
    let mut notes = state.notes.lock().unwrap();
    notes.push(text);
    Ok(notes.len())
}

#[tauri::command]
fn list_notes(state: tauri::State<'_, AppState>) -> Vec<String> {
    state.notes.lock().unwrap().clone()
}

pub fn run() {
    tauri::Builder::default()
        .manage(AppState { notes: Mutex::new(Vec::new()) })
        .invoke_handler(tauri::generate_handler![add_note, list_notes])
        .run(tauri::generate_context!())
        .expect("error while running the application");
}
```

```javascript
// src/main.js: the front end calls the commands by name
import { invoke } from "@tauri-apps/api/core";

const count = await invoke("add_note", { text: "Buy milk" });
const notes = await invoke("list_notes");
console.log(count, notes);
```

```bash
npm run tauri dev        # run with hot reload
npm run tauri build      # produce installers for the current platform
```

> This is the one example in the guide that was **not compiled**: Tauri needs the system web view libraries and a generated project around it, which the machine used for checking does not have. It follows the Tauri 2 API. Treat it as a map of how the pieces fit, and start from the generated template.

### Diesel: a type-checked query builder

Where SQLx checks SQL strings, `diesel` builds queries from Rust expressions, so the compiler checks column names and types.

```rust
// Cargo.toml:
//   diesel = { version = "2", features = ["sqlite"] }
//   libsqlite3-sys = { version = "0.40", features = ["bundled"] }   # compile SQLite in
use diesel::prelude::*;
use diesel::sqlite::SqliteConnection;

// The schema as Rust types. In a real project the diesel CLI generates this
// (src/schema.rs) from your SQL migrations.
diesel::table! {
    books (id) {
        id -> Integer,
        title -> Text,
        year -> Integer,
        read -> Bool,
    }
}

#[derive(Debug, Queryable, Selectable)]
#[diesel(table_name = books)]
#[diesel(check_for_backend(diesel::sqlite::Sqlite))]   // clearer errors if fields and columns disagree
struct Book {
    id: i32,
    title: String,
    year: i32,
    read: bool,
}

#[derive(Insertable)]
#[diesel(table_name = books)]
struct NewBook<'a> {
    title: &'a str,
    year: i32,
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut conn = SqliteConnection::establish(":memory:")?;

    diesel::sql_query(
        "CREATE TABLE books (
            id    INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
            title TEXT NOT NULL,
            year  INTEGER NOT NULL,
            read  BOOLEAN NOT NULL DEFAULT 0
        )",
    )
    .execute(&mut conn)?;

    // Insert: the struct's fields are checked against the table at compile time
    let new_books = vec![
        NewBook { title: "The Rust Programming Language", year: 2018 },
        NewBook { title: "Programming Rust", year: 2021 },
        NewBook { title: "The C Programming Language", year: 1978 },
    ];
    let inserted = diesel::insert_into(books::table).values(&new_books).execute(&mut conn)?;
    println!("{inserted} rows inserted");

    // Query: built from typed columns, not strings. A typo or a type mismatch does not compile.
    let recent: Vec<Book> = books::table
        .filter(books::year.ge(2000))
        .order(books::year.desc())
        .select(Book::as_select())
        .load(&mut conn)?;
    for book in &recent {
        println!("{} {} ({}) read={}", book.id, book.title, book.year, book.read);
    }

    // Update
    let updated = diesel::update(books::table.filter(books::title.like("%Rust%")))
        .set(books::read.eq(true))
        .execute(&mut conn)?;
    let read_count: i64 = books::table.filter(books::read.eq(true)).count().get_result(&mut conn)?;
    println!("{updated} updated, {read_count} read");

    // One row or none
    let missing: Option<Book> = books::table.find(99).select(Book::as_select()).first(&mut conn).optional()?;
    println!("{missing:?}");

    // Transaction: commits on Ok, rolls back on Err
    conn.transaction::<_, diesel::result::Error, _>(|conn| {
        diesel::delete(books::table.filter(books::year.lt(2000))).execute(conn)?;
        Ok(())
    })?;
    let titles: Vec<String> = books::table.select(books::title).load(&mut conn)?;
    println!("{titles:?}");
    Ok(())
}
```

Diesel is synchronous; `diesel-async` adds async connections. The `diesel` command-line tool manages migrations and regenerates `schema.rs`. PostgreSQL and MySQL work the same way with their feature flags.

### Rusqlite: SQLite without ceremony

For a local, embedded database in a command-line tool or desktop app, `rusqlite` is the direct route:

```rust
// Cargo.toml:  rusqlite = { version = "0.43", features = ["bundled"] }
use rusqlite::{params, Connection, OptionalExtension};

#[derive(Debug)]
struct Note {
    id: i64,
    title: String,
    pinned: bool,
}

fn main() -> rusqlite::Result<()> {
    let mut conn = Connection::open_in_memory()?;      // or Connection::open("notes.db")

    conn.execute_batch(
        "CREATE TABLE notes (
            id     INTEGER PRIMARY KEY,
            title  TEXT NOT NULL,
            pinned INTEGER NOT NULL DEFAULT 0
        );",
    )?;

    // A transaction: all inserts succeed or none do
    let tx = conn.transaction()?;
    for (title, pinned) in [("Buy milk", false), ("Learn Rust", true), ("Call Ann", false)] {
        tx.execute("INSERT INTO notes (title, pinned) VALUES (?1, ?2)", params![title, pinned])?;
    }
    tx.commit()?;
    println!("last id: {}", conn.last_insert_rowid());

    // Query rows and map each one to a struct
    let mut statement = conn.prepare("SELECT id, title, pinned FROM notes WHERE title LIKE ?1 ORDER BY id")?;
    let notes = statement
        .query_map(["%a%"], |row| {
            Ok(Note { id: row.get(0)?, title: row.get(1)?, pinned: row.get("pinned")? })
        })?
        .collect::<rusqlite::Result<Vec<Note>>>()?;
    for note in &notes {
        println!("{} {} {}", note.id, note.title, if note.pinned { "(pinned)" } else { "" });
    }

    // A single value, or None when there is no row
    let count: i64 = conn.query_row("SELECT COUNT(*) FROM notes", [], |row| row.get(0))?;
    let missing: Option<String> = conn
        .query_row("SELECT title FROM notes WHERE id = ?1", [99], |row| row.get(0))
        .optional()?;
    println!("{count} notes, id 99: {missing:?}");

    let changed = conn.execute("UPDATE notes SET pinned = 1 WHERE id = ?1", [1])?;
    println!("{changed} row updated");
    Ok(())
}
```

### Tonic: gRPC

`tonic` implements gRPC on top of Tokio. The service is defined once in a `.proto` file; Rust types, a client, and a server trait are generated from it at build time.

```protobuf
// proto/greeter.proto
syntax = "proto3";

package greeter;

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
  uint32 length = 2;
}
```

```toml
# Cargo.toml
[dependencies]
tonic = "0.14"
tonic-prost = "0.14"
prost = "0.14"
tokio = { version = "1", features = ["full"] }

[build-dependencies]
tonic-prost-build = "0.14"
```

```rust
// build.rs
fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Generates Rust types and client/server code from the .proto file at build time
    tonic_prost_build::compile_protos("proto/greeter.proto")?;
    Ok(())
}
```

```rust
// src/main.rs
use std::time::Duration;

use tonic::{transport::Server, Request, Response, Status};

// Pull in the code generated by build.rs for the `greeter` package
pub mod greeter {
    tonic::include_proto!("greeter");
}

use greeter::greeter_client::GreeterClient;
use greeter::greeter_server::{Greeter, GreeterServer};
use greeter::{HelloReply, HelloRequest};

#[derive(Debug, Default)]
struct MyGreeter;

// The service trait is generated from the .proto definition
#[tonic::async_trait]
impl Greeter for MyGreeter {
    async fn say_hello(&self, request: Request<HelloRequest>) -> Result<Response<HelloReply>, Status> {
        let name = request.into_inner().name;
        if name.trim().is_empty() {
            return Err(Status::invalid_argument("name must not be empty"));
        }
        let message = format!("Hello, {name}!");
        Ok(Response::new(HelloReply { length: message.len() as u32, message }))
    }
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Server (normally its own program)
    let address = "127.0.0.1:50051".parse()?;
    let server = tokio::spawn(
        Server::builder()
            .add_service(GreeterServer::new(MyGreeter))
            .serve(address),
    );
    tokio::time::sleep(Duration::from_millis(200)).await;   // give it a moment to start listening

    // Client: a typed method per RPC
    let mut client = GreeterClient::connect("http://127.0.0.1:50051").await?;

    let reply = client.say_hello(Request::new(HelloRequest { name: "Ferris".into() })).await?;
    let reply = reply.into_inner();
    println!("{} ({} bytes)", reply.message, reply.length);

    // Errors travel as gRPC status codes
    let error = client.say_hello(HelloRequest { name: String::new() }).await.unwrap_err();
    println!("{:?}: {}", error.code(), error.message());

    server.abort();
    Ok(())
}
```

```text
Hello, Ferris! (14 bytes)
InvalidArgument: name must not be empty
```

The build script needs the Protocol Buffers compiler, `protoc`, on the `PATH` (or pointed to by the `PROTOC` environment variable). gRPC also supports streaming in both directions: a `stream` keyword in the `.proto` turns the request or response into a Rust `Stream`.

### Nom: parser combinators

`nom` builds parsers out of small functions that are combined into larger ones. No separate grammar file, and no regular expressions.

```rust
// Cargo.toml:  nom = "8"
use nom::{
    branch::alt,
    bytes::complete::{take_while1, take_while_m_n},
    character::complete::{char, digit1, multispace0},
    combinator::{map, map_res, opt, recognize},
    multi::separated_list0,
    sequence::{delimited, preceded, separated_pair},
    IResult, Parser,
};

#[derive(Debug, Clone, PartialEq)]
enum Value {
    Int(i64),
    Color(u8, u8, u8),
    Word(String),
    List(Vec<Value>),
}

// Every parser has the same shape: input -> Ok((remaining input, output)) or Err

fn int(input: &str) -> IResult<&str, Value> {
    map_res(recognize((opt(char('-')), digit1)), |digits: &str| {
        digits.parse().map(Value::Int)
    })
    .parse(input)
}

fn hex_byte(input: &str) -> IResult<&str, u8> {
    map_res(take_while_m_n(2, 2, |c: char| c.is_ascii_hexdigit()), |hex| {
        u8::from_str_radix(hex, 16)
    })
    .parse(input)
}

fn color(input: &str) -> IResult<&str, Value> {
    map(preceded(char('#'), (hex_byte, hex_byte, hex_byte)), |(r, g, b)| {
        Value::Color(r, g, b)
    })
    .parse(input)
}

fn identifier(input: &str) -> IResult<&str, &str> {
    take_while1(|c: char| c.is_alphanumeric() || c == '_').parse(input)
}

fn list(input: &str) -> IResult<&str, Value> {
    map(
        delimited(
            char('['),
            separated_list0(char(','), delimited(multispace0, value, multispace0)),
            char(']'),
        ),
        Value::List,
    )
    .parse(input)
}

// alt tries each alternative in order
fn value(input: &str) -> IResult<&str, Value> {
    alt((color, int, list, map(identifier, |w: &str| Value::Word(w.to_string())))).parse(input)
}

// key = value
fn entry(input: &str) -> IResult<&str, (&str, Value)> {
    separated_pair(
        delimited(multispace0, identifier, multispace0),
        char('='),
        delimited(multispace0, value, multispace0),
    )
    .parse(input)
}

fn main() {
    println!("{:?}", int("-42 rest"));                 // Ok((" rest", Int(-42)))
    println!("{:?}", color("#ff8800"));
    println!("{:?}", value("[1, [2, 3], #000000, on]"));

    for line in ["width = 80", "theme=[dark, #1e1e2e]", "retries = -3", "broken ="] {
        match entry(line) {
            Ok((rest, (key, value))) if rest.is_empty() => println!("{key} -> {value:?}"),
            Ok((rest, _)) => println!("unexpected trailing input: {rest:?}"),
            Err(e) => println!("parse error: {e}"),
        }
    }
}
```

```text
Ok((" rest", Int(-42)))
Ok(("", Color(255, 136, 0)))
Ok(("", List([Int(1), List([Int(2), Int(3)]), Color(0, 0, 0), Word("on")])))
width -> Int(80)
theme -> List([Word("dark"), Color(30, 30, 46)])
retries -> Int(-3)
parse error: Parsing Error: Error { input: "", code: TakeWhile1 }
```

`nom` also parses binary formats (`nom::number`, `nom::bits`). Alternatives: `winnow` (a fork focused on ergonomics and error messages), `chumsky` (excellent error recovery, good for programming languages), `pest` and `lalrpop` (grammar files).

### Polars: data frames

`polars` is a fast, column-oriented data-frame library with a query optimizer. It is heavy to compile, and pays for it at runtime.

```rust
// Cargo.toml:  polars = { version = "0.55", features = ["lazy", "csv"] }
use polars::prelude::*;

fn main() -> PolarsResult<()> {
    // A DataFrame is a table of typed columns
    let cities = df!(
        "city" => ["Rome", "Milan", "Lyon", "Paris", "Turin"],
        "country" => ["Italy", "Italy", "France", "France", "Italy"],
        "population" => [2_750_000i64, 1_370_000, 520_000, 2_100_000, 850_000],
        "area_km2" => [1285.0, 181.8, 47.9, 105.4, 130.2],
    )?;
    println!("{cities}");
    println!("shape: {:?}", cities.shape());

    // The lazy API builds a query plan; nothing runs until collect().
    // The optimizer can then reorder filters, drop unused columns, and run in parallel.
    let summary = cities
        .clone()
        .lazy()
        .with_column((col("population").cast(DataType::Float64) / col("area_km2")).alias("density"))
        .filter(col("population").gt(lit(600_000)))
        .group_by([col("country")])
        .agg([
            col("city").count().alias("cities"),
            col("population").sum().alias("total_population"),
            col("density").mean().alias("mean_density"),
        ])
        .sort(["total_population"], SortMultipleOptions::default().with_order_descending(true))
        .collect()?;
    println!("{summary}");

    // Typed access to one column
    let population = cities.column("population")?.i64()?;
    println!("max: {:?}, mean: {:?}", population.max(), population.mean());

    // CSV in, CSV out
    let csv = "name,score\nann,91\nbo,78\ncy,85\n";
    let mut scores = CsvReadOptions::default()
        .with_has_header(true)
        .into_reader_with_file_handle(std::io::Cursor::new(csv))
        .finish()?
        .lazy()
        .filter(col("score").gt_eq(lit(80)))
        .collect()?;

    let mut out = Vec::new();
    CsvWriter::new(&mut out).finish(&mut scores)?;
    print!("{}", String::from_utf8_lossy(&out));
    Ok(())
}
```

```text
shape: (5, 4)
┌───────┬─────────┬────────────┬──────────┐
│ city  ┆ country ┆ population ┆ area_km2 │
│ ---   ┆ ---     ┆ ---        ┆ ---      │
│ str   ┆ str     ┆ i64        ┆ f64      │
╞═══════╪═════════╪════════════╪══════════╡
│ Rome  ┆ Italy   ┆ 2750000    ┆ 1285.0   │
│ Milan ┆ Italy   ┆ 1370000    ┆ 181.8    │
│ Lyon  ┆ France  ┆ 520000     ┆ 47.9     │
│ Paris ┆ France  ┆ 2100000    ┆ 105.4    │
│ Turin ┆ Italy   ┆ 850000     ┆ 130.2    │
└───────┴─────────┴────────────┴──────────┘
shape: (5, 4)
shape: (2, 4)
┌─────────┬────────┬──────────────────┬──────────────┐
│ country ┆ cities ┆ total_population ┆ mean_density │
│ ---     ┆ ---    ┆ ---              ┆ ---          │
│ str     ┆ u32    ┆ i64              ┆ f64          │
╞═════════╪════════╪══════════════════╪══════════════╡
│ Italy   ┆ 3      ┆ 4970000          ┆ 5401.416405  │
│ France  ┆ 1      ┆ 2100000          ┆ 19924.098672 │
└─────────┴────────┴──────────────────┴──────────────┘
max: Some(2750000), mean: Some(1518000.0)
name,score
ann,91
cy,85
```

Polars reads and writes CSV, Parquet, JSON, and Arrow IPC (each behind a feature flag), and can scan files larger than memory with `LazyCsvReader` or `scan_parquet`. Most functionality is feature-gated, so if a method seems to be missing, look for its feature in the documentation.

### PyO3: Python extensions in Rust

`pyo3` lets you write a native Python module in Rust: functions, classes, and exceptions map across automatically.

```toml
# Cargo.toml
[package]
name = "fastlib"
version = "0.1.0"
edition = "2024"

[lib]
name = "fastlib"
crate-type = ["cdylib"]          # a shared library that Python can import

[dependencies]
pyo3 = { version = "0.30", features = ["extension-module"] }
```

```rust
// src/lib.rs
use std::collections::HashMap;

use pyo3::exceptions::PyValueError;
use pyo3::prelude::*;

/// Sum of the squares of a list of numbers.
#[pyfunction]
fn sum_of_squares(values: Vec<f64>) -> f64 {
    values.iter().map(|v| v * v).sum()
}

/// Count words, ignoring those shorter than `min_length`.
#[pyfunction]
#[pyo3(signature = (text, min_length = 1))]
fn word_count(text: &str, min_length: usize) -> HashMap<String, usize> {
    let mut counts = HashMap::new();
    for word in text.split_whitespace().filter(|w| w.len() >= min_length) {
        *counts.entry(word.to_lowercase()).or_insert(0) += 1;
    }
    counts
}

/// Rust errors become Python exceptions.
#[pyfunction]
fn parse_port(text: &str) -> PyResult<u16> {
    text.parse()
        .map_err(|e| PyValueError::new_err(format!("invalid port {text:?}: {e}")))
}

/// A Rust struct exposed as a Python class.
#[pyclass]
struct Counter {
    #[pyo3(get)]
    count: u64,
    step: u64,
}

#[pymethods]
impl Counter {
    #[new]
    #[pyo3(signature = (step = 1))]
    fn new(step: u64) -> Self {
        Counter { count: 0, step }
    }

    fn increment(&mut self) -> u64 {
        self.count += self.step;
        self.count
    }

    fn __repr__(&self) -> String {
        format!("Counter(count={}, step={})", self.count, self.step)
    }
}

/// The module: `import fastlib` in Python.
#[pymodule]
fn fastlib(module: &Bound<'_, PyModule>) -> PyResult<()> {
    module.add_function(wrap_pyfunction!(sum_of_squares, module)?)?;
    module.add_function(wrap_pyfunction!(word_count, module)?)?;
    module.add_function(wrap_pyfunction!(parse_port, module)?)?;
    module.add_class::<Counter>()?;
    Ok(())
}
```

Build and install it into the current virtual environment with `maturin`:

```bash
pip install maturin
maturin develop --release        # build and install for local use
maturin build --release          # build a wheel to distribute
```

```python
import fastlib

print(fastlib.sum_of_squares([1, 2, 3]))                        # 14.0
print(fastlib.word_count("the cat and the hat", min_length=3))  # {'the': 2, 'cat': 1, 'and': 1, 'hat': 1}

c = fastlib.Counter(step=5)
c.increment()
c.increment()
print(c, c.count)                                               # Counter(count=10, step=5) 10

try:
    fastlib.parse_port("99999")
except ValueError as e:
    print(e)             # invalid port "99999": number too large to fit in target type
```

PyO3 also works in the other direction (embedding Python in a Rust program), and the `numpy` crate shares arrays with NumPy without copying. Release the global interpreter lock around long computations with `py.detach(..)` so other Python threads can run.

### Small crates you will use everywhere

**Files and terminals:** `tempfile`, `walkdir`, `indicatif`.

```rust
// Cargo.toml:  tempfile = "3"   walkdir = "3"   indicatif = "0.18"
use std::fs;
use std::io::Write;
use std::thread;
use std::time::Duration;

use indicatif::{ProgressBar, ProgressIterator, ProgressStyle};
use walkdir::WalkDir;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // tempfile: a directory that deletes itself when dropped
    let dir = tempfile::tempdir()?;
    fs::create_dir_all(dir.path().join("src/util"))?;
    for name in ["Cargo.toml", "src/main.rs", "src/util/mod.rs", "src/util/text.rs"] {
        fs::write(dir.path().join(name), "// demo\n")?;
    }

    // An anonymous temporary file, removed automatically
    let mut scratch = tempfile::NamedTempFile::new()?;
    writeln!(scratch, "scratch data")?;
    println!("temp file exists: {}", scratch.path().exists());

    // walkdir: recursive traversal with depth control and sorting
    let mut rust_files = Vec::new();
    for entry in WalkDir::new(dir.path()).min_depth(1).max_depth(5).sort_by_file_name() {
        let entry = entry?;
        println!("{}{}", "  ".repeat(entry.depth() - 1), entry.file_name().to_string_lossy());
        if entry.file_type().is_file() && entry.path().extension().is_some_and(|e| e == "rs") {
            rust_files.push(entry.into_path());
        }
    }

    // indicatif: a styled progress bar (drawn on stderr, hidden when not a terminal)
    let bar = ProgressBar::new(rust_files.len() as u64);
    bar.set_style(
        ProgressStyle::with_template("{spinner} [{bar:30.cyan/blue}] {pos}/{len} {msg} ({eta})")?
            .progress_chars("=> "),
    );
    let mut total = 0;
    for path in &rust_files {
        bar.set_message(path.file_name().unwrap().to_string_lossy().into_owned());
        total += fs::read(path)?.len();
        thread::sleep(Duration::from_millis(50));
        bar.inc(1);
    }
    bar.finish_with_message("done");

    // Or wrap any iterator
    let sum: u32 = (1..101u32).progress().sum();
    println!("{} files, {total} bytes, sum {sum}", rust_files.len());
    Ok(())
}
```

**Data:** `csv`, `uuid`, `indexmap`, `smallvec`, `bytes`, `bitflags`, `strum`.

```rust
// Cargo.toml:
//   csv = "1"   indexmap = "2"   smallvec = "1"   bytes = "1"   bitflags = "2"
//   uuid = { version = "1", features = ["v4", "v7"] }
//   strum = { version = "0.28", features = ["derive"] }
//   serde = { version = "1", features = ["derive"] }
use std::str::FromStr;

use bitflags::bitflags;
use bytes::{Buf, BufMut, Bytes, BytesMut};
use indexmap::IndexMap;
use serde::{Deserialize, Serialize};
use smallvec::{smallvec, SmallVec};
use strum::{Display, EnumIter, EnumString, IntoEnumIterator};
use uuid::Uuid;

#[derive(Debug, Serialize, Deserialize)]
struct City {
    name: String,
    country: String,
    population: u32,
}

bitflags! {
    #[derive(Debug, Clone, Copy, PartialEq, Eq)]
    struct Permissions: u8 {
        const READ = 0b001;
        const WRITE = 0b010;
        const EXECUTE = 0b100;
        const READ_WRITE = Self::READ.bits() | Self::WRITE.bits();
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Display, EnumString, EnumIter)]
#[strum(serialize_all = "kebab-case")]
enum LogLevel {
    Debug,
    Info,
    VeryLoud,
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // csv: typed reading and writing through serde
    let input = "name,country,population\nRome,Italy,2750000\nLyon,France,520000\n";
    let mut reader = csv::Reader::from_reader(input.as_bytes());
    let cities: Vec<City> = reader.deserialize().collect::<Result<_, _>>()?;
    let mut writer = csv::Writer::from_writer(Vec::new());
    for city in cities.iter().filter(|c| c.population > 1_000_000) {
        writer.serialize(city)?;
    }
    print!("{}", String::from_utf8(writer.into_inner()?)?);

    // uuid: random (v4) and time-ordered (v7) identifiers
    let id = Uuid::new_v4();
    let ordered = Uuid::now_v7();                      // sorts by creation time: good database key
    let parsed = Uuid::parse_str("67e55044-10b1-426f-9247-bb680e5fe0c8")?;
    println!("{} {} {}", id.get_version_num(), ordered.get_version_num(), parsed.simple());

    // indexmap: a hash map that remembers insertion order
    let mut headers = IndexMap::new();
    headers.insert("host", "example.com");
    headers.insert("accept", "*/*");
    headers.insert("agent", "demo");
    println!("{:?} {:?}", headers.keys().collect::<Vec<_>>(), headers.get_index(1));

    // smallvec: stored inline until it outgrows its capacity
    let mut small: SmallVec<[u32; 4]> = smallvec![1, 2, 3];
    small.push(4);
    print!("on the heap: {}", small.spilled());
    small.push(5);
    println!(" -> {}", small.spilled());

    // bytes: cheaply cloneable buffers for network code
    let mut buf = BytesMut::with_capacity(16);
    buf.put_u16(0xCAFE);                               // big-endian by default
    buf.put_u8(3);
    buf.put_slice(b"abc");
    let frame: Bytes = buf.freeze();                   // immutable; clone() only bumps a counter
    let mut cursor = frame.clone();
    let (magic, len) = (cursor.get_u16(), cursor.get_u8() as usize);
    println!("{magic:#x} {:?} {}", cursor.slice(..len), frame.len());

    // bitflags: type-safe flag sets
    let mut perms = Permissions::READ | Permissions::WRITE;
    perms.remove(Permissions::WRITE);
    perms.insert(Permissions::EXECUTE);
    println!("{perms:?} {} {:#05b}", perms.contains(Permissions::READ), perms.bits());

    // strum: strings and iteration for enums
    println!("{} {:?}", LogLevel::VeryLoud, LogLevel::from_str("info")?);
    println!("{:?}", LogLevel::iter().map(|l| l.to_string()).collect::<Vec<_>>());
    Ok(())
}
```

```text
name,country,population
Rome,Italy,2750000
4 7 67e5504410b1426f9247bb680e5fe0c8
["host", "accept", "agent"] Some(("accept", "*/*"))
on the heap: false -> true
0xcafe b"abc" 6
Permissions(READ | EXECUTE) true 0b101
very-loud Info
["debug", "info", "very-loud"]
```

**Concurrency:** `crossbeam`, `parking_lot`, `dashmap`.

```rust
// Cargo.toml:  crossbeam = "0.8"   parking_lot = "0.13"   dashmap = "6"
use std::sync::Arc;
use std::thread;
use std::time::Duration;

use crossbeam::channel::{bounded, select, tick, unbounded};
use dashmap::DashMap;
use parking_lot::{Mutex, RwLock};

fn main() {
    // crossbeam-channel: multi-producer AND multi-consumer, with select!
    let (job_tx, job_rx) = bounded::<u32>(4);
    let (result_tx, result_rx) = unbounded::<(usize, u32)>();

    let workers: Vec<_> = (0..3)
        .map(|id| {
            let jobs = job_rx.clone();                 // several receivers share one queue
            let results = result_tx.clone();
            thread::spawn(move || {
                for job in jobs {
                    results.send((id, job * job)).unwrap();
                }
            })
        })
        .collect();
    drop(result_tx);

    for n in 1..=6 {
        job_tx.send(n).unwrap();
    }
    drop(job_tx);                                      // closing the channel ends the workers

    let ticker = tick(Duration::from_millis(5));
    let mut squares = Vec::new();
    loop {
        select! {
            recv(result_rx) -> message => match message {
                Ok((_worker, square)) => squares.push(square),
                Err(_) => break,                       // all senders are gone
            },
            recv(ticker) -> _ => {},                   // a timer is just another channel
        }
    }
    for worker in workers {
        worker.join().unwrap();
    }
    squares.sort();
    println!("{squares:?}");

    // parking_lot: smaller, faster locks; no poisoning, so no unwrap()
    let counter = Arc::new(Mutex::new(0u32));
    let config = Arc::new(RwLock::new(String::from("v1")));
    thread::scope(|s| {
        for _ in 0..4 {
            s.spawn(|| {
                for _ in 0..1000 {
                    *counter.lock() += 1;
                }
                let _version = config.read().len();
            });
        }
    });
    config.write().push_str("-reloaded");
    println!("{} {}", *counter.lock(), config.read());

    // dashmap: a concurrent HashMap, usable through a shared reference
    let hits: DashMap<&str, u32> = DashMap::new();
    thread::scope(|s| {
        for _ in 0..4 {
            s.spawn(|| {
                for page in ["/home", "/about", "/home"] {
                    *hits.entry(page).or_insert(0) += 1;
                }
            });
        }
    });
    let mut pages: Vec<(&str, u32)> = hits.iter().map(|e| (*e.key(), *e.value())).collect();
    pages.sort();
    println!("{pages:?}");
}
```

```text
[1, 4, 9, 16, 25, 36]
4000 v1-reloaded
[("/about", 4), ("/home", 8)]
```

When to pick which:

| Need | Crate |
|---|---|
| A channel with several consumers, or `select!` over channels in threaded code | `crossbeam-channel` (or `flume`) |
| A faster `Mutex` / `RwLock` without poisoning | `parking_lot` |
| A map shared by many threads | `dashmap` (or a `RwLock<HashMap>` when writes are rare) |
| A map that keeps insertion order | `indexmap` |
| Short lists that should stay off the heap | `smallvec`, `arrayvec` |
| Byte buffers passed between network layers | `bytes` |
| A set of boolean options in one integer | `bitflags` |
| Enum ↔ string conversions and iteration | `strum` |
| Unique identifiers | `uuid` (`v7` when they should sort by time) |
| Scratch files and directories, especially in tests | `tempfile` |

---

## 51. Common Compiler Errors and How to Fix Them

The compiler's messages are unusually good: read them fully, including the `help:` lines. `rustc --explain E0382` prints a long explanation of any error code.

### E0382: use of moved value

```rust
fn consume(v: Vec<i32>) -> usize {
    v.len()
}

fn inspect(v: &[i32]) -> usize {
    v.len()
}

fn main() {
    let v = vec![1, 2, 3];
    // consume(v);
    // println!("{v:?}");        // ❌ E0382: borrow of moved value: `v`

    // Fix 1: borrow instead of moving
    println!("{}", inspect(&v));
    // Fix 2: clone when you really need two owners
    println!("{}", consume(v.clone()));
    // Fix 3: move last
    println!("{}", consume(v));
}
```

A frequent variant is moving inside a loop; borrow (`for x in &items`) or clone per iteration.

### E0502 / E0499: conflicting borrows

```rust
fn main() {
    let mut scores = vec![10, 20, 30];

    // ❌ E0502: `first` (shared) is still alive when `push` needs `&mut`
    // let first = &scores[0];
    // scores.push(*first);

    // Fix: copy the value out so the borrow ends
    let first = scores[0];
    scores.push(first);

    // ❌ E0499: two mutable borrows at once
    // let a = &mut scores[0];
    // let b = &mut scores[1];
    // std::mem::swap(a, b);

    // Fix: use an API designed for it
    scores.swap(0, 1);
    let (left, right) = scores.split_at_mut(2);
    left[0] += right[0];
    println!("{scores:?}");
}
```

### E0597 / E0515: value does not live long enough

```rust
// ❌ E0515: cannot return reference to local variable
// fn make() -> &str {
//     let s = String::from("hi");
//     &s
// }

// Fix: return the owned value
fn make() -> String {
    String::from("hi")
}

fn main() {
    // ❌ E0597: `inner` dropped while still borrowed
    // let r;
    // {
    //     let inner = 5;
    //     r = &inner;
    // }
    // println!("{r}");

    // Fix: make the owner live as long as the reference
    let inner = 5;
    let r = &inner;
    println!("{r} {}", make());
}
```

### E0106: missing lifetime specifier

Returning a reference from a function with two or more reference parameters needs an explicit lifetime ([section 19](#19-lifetimes)); a struct holding a reference needs `struct Name<'a>`. Often the simplest fix is to own the data (`String` instead of `&str`).

### E0308: mismatched types

```rust
fn main() {
    let n: i64 = 5;
    let m: i32 = 7;
    // let sum = n + m;              // ❌ E0308: expected `i64`, found `i32`
    let sum = n + i64::from(m);      // convert explicitly

    let name = String::from("x");
    // let s: &str = name;           // ❌ expected `&str`, found `String`
    let s: &str = &name;             // borrow

    // let len: usize = if s.is_empty() { 0 } else { "many" };   // ❌ branches differ
    let len: usize = if s.is_empty() { 0 } else { s.len() };

    fn returns_unit() -> i32 {
        // 5;                        // ❌ a trailing `;` makes the body return ()
        5
    }
    println!("{sum} {len} {}", returns_unit());
}
```

### E0277: trait bound not satisfied

```rust
use std::collections::HashMap;

#[derive(Debug, PartialEq, Eq, Hash, Clone)]   // the fix: derive what the API requires
struct Key(String);

fn main() {
    let mut map = HashMap::new();
    map.insert(Key("a".into()), 1);     // needs Eq + Hash
    println!("{map:?}");                // needs Debug

    // ❌ E0277: `?` in a function that does not return Result/Option
    // let n: i32 = "5".parse()?;
    let n: i32 = "5".parse().unwrap_or(0);

    // ❌ E0277: the size of `str` cannot be known at compile time
    // let s: str = *"hi";
    let s: &str = "hi";
    println!("{n} {s}");
}
```

### E0373: closure may outlive the current function

```rust
use std::thread;

fn main() {
    let name = String::from("worker");
    // let h = thread::spawn(|| println!("{name}"));     // ❌ E0373: borrows `name`
    let h = thread::spawn(move || println!("{name}"));   // fix: `move`
    h.join().unwrap();
}
```

### E0507: cannot move out of borrowed content

```rust
struct Config {
    name: String,
    tags: Option<Vec<String>>,
}

fn main() {
    let mut cfg = Config { name: "a".into(), tags: Some(vec!["x".into()]) };
    let r = &mut cfg;

    // let name = r.name;                 // ❌ E0507: cannot move out of `r.name`
    let name_ref = &r.name;               // borrow,
    let name_copy = r.name.clone();       // clone,
    let tags = r.tags.take();             // or take (leaves None behind)
    println!("{name_ref} {name_copy} {tags:?} {:?}", r.tags);
}
```

### E0716: temporary value dropped while borrowed

```rust
fn main() {
    // let trimmed = String::from("  hi  ").trim();   // ❌ the String is dropped at the `;`
    let owned = String::from("  hi  ");               // fix: bind the temporary to a name
    let trimmed = owned.trim();
    println!("{trimmed}");
}
```

### Async: "future cannot be sent between threads safely"

A spawned task must be `Send`, so it must not hold a non-`Send` value (`Rc`, `RefCell` borrow, `std::sync::MutexGuard`) across an `.await`. Drop the value in an inner block before awaiting, or switch to `Arc` / `tokio::sync::Mutex`.

### When you are stuck with the borrow checker

1. Read the full message: it shows where the borrow starts, where it is used, and where the conflict is.
2. Shorten the borrow: copy or clone small values out, or end the borrow in an inner `{ }` block.
3. Split the data: borrow separate fields, or separate structs, instead of the whole object.
4. Use indices or keys into a `Vec` / `HashMap` instead of holding references.
5. Change ownership: pass by value and return, or use `Rc` / `Arc` when sharing is truly required.
6. Reach for interior mutability (`RefCell`, `Mutex`) last, not first.

---

## 52. Cheat Sheet

### Syntax at a glance

```rust
use std::collections::HashMap;
use std::fmt::Display;

const LIMIT: u32 = 10;                               // constant
static NAME: &str = "app";                           // static

#[derive(Debug, Clone, PartialEq)]
struct Point { x: f64, y: f64 }                      // struct
struct Pair(i32, i32);                               // tuple struct

#[derive(Debug)]
enum Shape { Circle(f64), Rect { w: f64, h: f64 } }  // enum

trait Area { fn area(&self) -> f64; }                // trait

impl Area for Shape {                                // trait impl
    fn area(&self) -> f64 {
        match self {
            Shape::Circle(r) => 3.14159 * r * r,
            Shape::Rect { w, h } => w * h,
        }
    }
}

impl Point {                                         // inherent impl
    fn new(x: f64, y: f64) -> Self { Self { x, y } }
    fn norm(&self) -> f64 { self.x.hypot(self.y) }
}

fn largest<T: PartialOrd + Copy>(xs: &[T]) -> Option<T> {   // generic function
    xs.iter().copied().reduce(|a, b| if b > a { b } else { a })
}

fn show(items: &[impl Display]) -> String {          // impl Trait
    items.iter().map(|i| i.to_string()).collect::<Vec<_>>().join(",")
}

fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {  // lifetimes
    if a.len() >= b.len() { a } else { b }
}

fn parse(s: &str) -> Result<i32, std::num::ParseIntError> {  // Result and ?
    let n = s.trim().parse::<i32>()?;
    Ok(n * 2)
}

fn main() {
    let x = 5;                                       // immutable
    let mut y = 10;                                  // mutable
    y += x;
    let t = (1, "two", 3.0);                         // tuple
    let arr = [1, 2, 3];                             // array
    let v = vec![1, 2, 3];                           // Vec
    let s = String::from("hi");                      // String
    let slice = &v[1..];                             // slice
    let mut map = HashMap::new();                    // HashMap
    map.insert("k", 1);

    let add = |a: i32, b: i32| a + b;                // closure
    let doubled: Vec<i32> = v.iter().map(|n| n * 2).collect();   // iterator chain

    if y > LIMIT { println!("big") } else { println!("small") }
    for (i, n) in arr.iter().enumerate() { print!("{i}:{n} "); }
    let mut k = 0;
    while k < 2 { k += 1; }
    let found = loop { k += 1; if k > 4 { break k; } };

    let opt: Option<i32> = v.first().copied();
    if let Some(n) = opt { println!("first {n}"); }
    let Some(last) = v.last() else { return };
    match parse("21") {
        Ok(n) if n > 40 => println!("large {n}"),
        Ok(n) => println!("{n}"),
        Err(e) => println!("error: {e}"),
    }

    let p = Point::new(3.0, 4.0);
    let shapes = [Shape::Circle(1.0), Shape::Rect { w: 2.0, h: 3.0 }];
    let boxed: Box<dyn Area> = Box::new(Shape::Circle(2.0));     // trait object
    let pair = Pair(1, 2);

    println!("{t:?} {s} {slice:?} {map:?} {} {doubled:?} {found} {last}", add(1, 2));
    println!("{} {:?} {} {:.1}", p.norm(), largest(&arr), show(&v), boxed.area());
    println!("{} {NAME} {} {:?}", longest("ab", "c"), pair.0 + pair.1, shapes[1]);
    println!("{:.2}", shapes.iter().map(Area::area).sum::<f64>());
}
```

### Ownership and borrowing

| You write | Meaning | After the call, the caller... |
|---|---|---|
| `f(x)` where `x: T` (not `Copy`) | Move | can no longer use `x` |
| `f(x)` where `x: T` (`Copy`) | Copy | still has `x` |
| `f(x.clone())` | Explicit deep copy | still has `x` |
| `f(&x)` | Shared borrow | still has `x`; may hold many `&` at once |
| `f(&mut x)` | Exclusive borrow | still has `x`; only one `&mut` at a time |

### String conversions

| From → To | How |
|---|---|
| `&str` → `String` | `.to_string()`, `.to_owned()`, `String::from(s)`, `.into()` |
| `String` → `&str` | `&s`, `s.as_str()` |
| number → `String` | `n.to_string()`, `format!("{n}")` |
| `&str` → number | `s.parse::<i32>()` (returns `Result`) |
| `String` → `Vec<u8>` / `&[u8]` | `s.into_bytes()` / `s.as_bytes()` |
| `Vec<u8>` → `String` | `String::from_utf8(v)` (returns `Result`), `String::from_utf8_lossy(&v)` |
| `&[char]` / chars → `String` | `chars.iter().collect::<String>()` |
| `Vec<String>` → `String` | `v.join(", ")`, `v.concat()` |
| `&str` → `Vec<&str>` | `s.split(',').collect()` |
| `&Path` ↔ `&str` | `path.to_str()` (Option), `Path::new(s)` |

### `Option` and `Result`

| Goal | `Option<T>` | `Result<T, E>` |
|---|---|---|
| Value or panic | `.unwrap()`, `.expect("msg")` | same |
| Value or default | `.unwrap_or(d)`, `.unwrap_or_default()`, `.unwrap_or_else(f)` | same |
| Transform the value | `.map(f)` | `.map(f)` |
| Transform the error | — | `.map_err(f)` |
| Chain a fallible step | `.and_then(f)` | `.and_then(f)` |
| Propagate | `?` | `?` |
| Convert | `.ok_or(e)` → `Result` | `.ok()` → `Option` |
| Test | `.is_some()`, `.is_none()` | `.is_ok()`, `.is_err()` |
| Borrow contents | `.as_ref()`, `.as_deref()`, `.as_mut()` | `.as_ref()`, `.as_mut()` |
| Pattern match | `if let Some(x) = o`, `let Some(x) = o else {..}` | `if let Ok(x) = r`, `match r { Ok(v) => .., Err(e) => .. }` |

### Smart pointers and wrappers

| Need | Use |
|---|---|
| Heap allocation, single owner | `Box<T>` |
| Shared ownership, one thread | `Rc<T>` |
| Shared ownership, many threads | `Arc<T>` |
| Shared + mutable, one thread | `Rc<RefCell<T>>` |
| Shared + mutable, many threads | `Arc<Mutex<T>>` or `Arc<RwLock<T>>` |
| Mutate a `Copy` value through `&self` | `Cell<T>` |
| Back-reference without a cycle | `Weak<T>` |
| Maybe borrowed, maybe owned | `Cow<'a, T>` |
| Global, initialized on first use | `static X: LazyLock<T>` |
| Shared counter or flag | `AtomicUsize`, `AtomicBool` |

### Formatting

| Spec | Result |
|---|---|
| `{}` / `{:?}` / `{:#?}` | Display / Debug / pretty Debug |
| `{name}` / `{0}` | Captured variable / positional argument |
| `{:5}` / `{:<5}` / `{:>5}` / `{:^5}` | Width; left, right, center alignment |
| `{:05}` / `{:+}` | Zero padding / always show the sign |
| `{:.2}` / `{:8.2}` | Precision / width and precision |
| `{:x}` / `{:#x}` / `{:b}` / `{:o}` / `{:e}` | Hex / hex with `0x` / binary / octal / scientific |
| `{:p}` | Pointer address |
| `{{` / `}}` | Literal braces |

### Cargo

| Task | Command |
|---|---|
| New project | `cargo new app` / `cargo new --lib mylib` / `cargo init` |
| Build and run | `cargo run` / `cargo run --release` / `cargo run -- args` |
| Fast type check | `cargo check` |
| Test | `cargo test` / `cargo test name` / `cargo test -- --nocapture` |
| Format and lint | `cargo fmt` / `cargo clippy` |
| Dependencies | `cargo add name` / `cargo remove name` / `cargo update` / `cargo tree` |
| Docs | `cargo doc --open` |
| Clean | `cargo clean` |
| Publish | `cargo publish` |

---

## 53. Where to Go Next

### Official, free resources

| Resource | What it is |
|---|---|
| [The Rust Programming Language](https://doc.rust-lang.org/book/) ("the Book") | The standard introduction |
| [Rust by Example](https://doc.rust-lang.org/rust-by-example/) | Runnable examples for each feature |
| [Rustlings](https://github.com/rust-lang/rustlings) | Small exercises to fix in your editor |
| [Standard library docs](https://doc.rust-lang.org/std/) | Reference for every std type and trait |
| [The Rust Reference](https://doc.rust-lang.org/reference/) | The precise language reference |
| [The Cargo Book](https://doc.rust-lang.org/cargo/) | Everything about Cargo |
| [The Rustonomicon](https://doc.rust-lang.org/nomicon/) | Unsafe Rust in depth |
| [Asynchronous Programming in Rust](https://rust-lang.github.io/async-book/) | The async book |
| [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/) | How to design idiomatic APIs |
| [The Rust Performance Book](https://nnethercote.github.io/perf-book/) | Practical optimization techniques |
| [Rust Playground](https://play.rust-lang.org/) | Run Rust in the browser |
| [Tokio tutorial](https://tokio.rs/tokio/tutorial) | Async, hands-on |

### Books

- *Programming Rust* (Blandy, Orendorff, Tindall): thorough and precise
- *Rust for Rustaceans* (Jon Gjengset): intermediate to advanced
- *Rust Atomics and Locks* (Mara Bos): concurrency primitives from the ground up
- *Zero To Production in Rust* (Luca Palmieri): building a real web service
- *Effective Rust* (David Drysdale): 35 specific ways to improve your code

### Community

- [users.rust-lang.org](https://users.rust-lang.org/): the help forum
- [This Week in Rust](https://this-week-in-rust.org/): weekly newsletter
- The Rust Discord and Zulip servers, and the `r/rust` subreddit

### A learning path

1. **Foundations** (sections 1 to 16): write small CLI programs; do Rustlings.
2. **Abstraction and tooling** (17 to 28): build a library with traits, generics, tests, and docs.
3. **Real projects:** a CLI with `clap`, a web API with `axum`, or a desktop tool with `egui`.
4. **Concurrency and async** (29 to 32): add threads with `rayon`, or a `tokio` service.
5. **Advanced** (33 to 47): read the standard library's source, try a `macro_rules!` DSL, write a small unsafe data structure and run it under Miri.

The fastest way to learn Rust is to write it: pick a project slightly beyond your comfort zone, let the compiler teach you, and read its error messages carefully.

