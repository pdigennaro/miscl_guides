# Traits, generics and lifetimes

This guide is about building abstractions in Rust. **Generics** let one piece of code work for many types; **traits** say what those types must be able to do; **trait objects** pick the implementation at run time; **lifetimes** let the compiler check code that stores and returns references; **closures** and **iterators** are the everyday tools built on top of all three. The guide ends with advanced trait and type features (associated types, GATs, `PhantomData`, the never type, dynamically sized types, const generics, `impl Trait` in traits) and a worked example that designs a small generic library.

It assumes [guide 01](01-language-basics-and-ownership.md): ownership, borrowing, structs, enums and pattern matching. Collections and error handling with `Result`, `?` and custom error types are in [guide 03](03-std-collections-errors-io.md); `Send`, `Sync`, threads and async traits in [guide 05](05-concurrency-and-async.md); macros, including writing your own `derive`, in [guide 06](06-unsafe-ffi-macros.md); API design guidelines in [guide 10](10-idioms-design-troubleshooting.md).

> **Every example was run.** Each source file starts with a `// file:` comment (or `# file:` for TOML). The `console` blocks show the real commands and their real output, produced with Rust 1.100.1 (edition 2024) on x86-64 Linux. Most examples are programs in one Cargo package called `traits`, one file per program in `src/bin/`, run with `cargo run -q --bin NAME`. Code that is wrong on purpose is marked `// ❌` and lives in a second package, `errors`, together with the real compiler message. In outputs, `<any>` marks text that changes from machine to machine (addresses, paths), and a line `...` stands for lines left out.

Versions (December 2026): Rust 1.100.1, edition 2024. No external crates are needed.

## Table of Contents

1. [Generics](#1-generics)
2. [Traits](#2-traits)
3. [Operator overloading](#3-operator-overloading)
4. [The standard traits tour](#4-the-standard-traits-tour)
5. [Trait objects and dynamic dispatch](#5-trait-objects-and-dynamic-dispatch)
6. [Lifetimes in depth](#6-lifetimes-in-depth)
7. [Closures](#7-closures)
8. [Iterators in depth](#8-iterators-in-depth)
9. [Writing your own iterators](#9-writing-your-own-iterators)
10. [Advanced types](#10-advanced-types)
11. [Advanced traits](#11-advanced-traits)
12. [`impl Trait` in traits and precise capturing](#12-impl-trait-in-traits-and-precise-capturing)
13. [Const generics and compile-time evaluation](#13-const-generics-and-compile-time-evaluation)
14. [Worked example: designing a small generic library](#14-worked-example-designing-a-small-generic-library)
15. [Coming from C++, Java or C#](#15-coming-from-c-java-or-c)
16. [Common pitfalls](#16-common-pitfalls)
17. [Cheat sheet](#17-cheat-sheet)
18. [Official references](#18-official-references)

---

The two packages used throughout:

```toml
# file: traits/Cargo.toml
[package]
name = "traits"
version = "0.1.0"
edition = "2024"

[dependencies]
```

```toml
# file: errors/Cargo.toml
[package]
name = "errors"
version = "0.1.0"
edition = "2024"

[dependencies]
```

## 1. Generics

A **generic** item has **type parameters**: placeholders, written in angle brackets, that are filled in with concrete types where the item is used. You have already used generic types: `Vec<T>`, `Option<T>`, `Result<T, E>`, `HashMap<K, V>`.

### Generic functions

Without generics you would write the same function once per type:

```rust
// file: traits/src/bin/generic_fn.rs
fn largest_i32(xs: &[i32]) -> i32 {
    let mut m = xs[0];
    for &x in xs {
        if x > m {
            m = x;
        }
    }
    m
}

// One generic version. `T: PartialOrd + Copy` is a *trait bound*: T can be
// any type that can be compared with `>` and copied out of the slice.
fn largest<T: PartialOrd + Copy>(xs: &[T]) -> T {
    let mut m = xs[0];
    for &x in xs {
        if x > m {
            m = x;
        }
    }
    m
}

// A version that returns a reference works for non-Copy types too.
fn largest_ref<T: PartialOrd>(xs: &[T]) -> &T {
    let mut m = &xs[0];
    for x in xs {
        if x > m {
            m = x;
        }
    }
    m
}

// Several type parameters
fn pair_up<A, B>(a: A, b: B) -> (A, B) {
    (a, b)
}

fn main() {
    println!("{}", largest_i32(&[3, 7, 2]));
    println!("{}", largest(&[3, 7, 2]));
    println!("{}", largest(&[1.5, -0.5]));
    println!("{}", largest(&['x', 'b', 'q']));
    let words = vec![String::from("pear"), String::from("apple"), String::from("zucchini")];
    println!("{}", largest_ref(&words));
    println!("{:?}", pair_up(1, "one"));
}
```

```console
$ cd traits
$ cargo run -q --bin generic_fn
7
7
1.5
x
zucchini
(1, "one")
```

The bounds are not optional decoration. Inside a generic function, the compiler only lets you do what the bounds promise. Without `PartialOrd`, the `>` comparison is an error, and the compiler suggests the missing bound:

```rust
// file: errors/src/bin/missing_bound.rs
// ❌ does not compile
fn largest<T>(xs: &[T]) -> &T {
    let mut m = &xs[0];
    for x in xs {
        if x > m {
            m = x;
        }
    }
    m
}

fn main() {
    println!("{}", largest(&[1, 2]));
}
```

```console
$ cd errors
$ cargo build -q --bin missing_bound
error[E0369]: binary operation `>` cannot be applied to type `&T`
 --> src/bin/missing_bound.rs:6:14
  |
6 |         if x > m {
  |            - ^ - &T
  |            |
  |            &T
  |
help: consider restricting type parameter `T` with trait `PartialOrd`
  |
3 | fn largest<T: std::cmp::PartialOrd>(xs: &[T]) -> &T {
  |             ++++++++++++++++++++++

For more information about this error, try `rustc --explain E0369`.
error: could not compile `errors` (bin "missing_bound") due to 1 previous error
```

This is the big difference from C++ templates: a C++ template is checked only when it is instantiated, with a concrete type, and the error appears deep inside the template. A Rust generic is checked once, against its bounds, and every caller is checked against the same bounds. (C++20 concepts move C++ in the same direction.)

### Generic structs and enums

```rust
// file: traits/src/bin/generic_types.rs
#[derive(Debug, Clone, Copy, PartialEq)]
struct Point<T> {
    x: T,
    y: T,
}

// Two parameters: x and y can have different types.
#[derive(Debug)]
struct Pair<A, B> {
    first: A,
    second: B,
}

// The standard library's Option and Result are generic enums:
//   enum Option<T> { None, Some(T) }
//   enum Result<T, E> { Ok(T), Err(E) }
#[derive(Debug)]
enum Tree<T> {
    Leaf(T),
    Node(Box<Tree<T>>, Box<Tree<T>>), // Box: a recursive type needs indirection
}

fn count_leaves<T>(t: &Tree<T>) -> usize {
    match t {
        Tree::Leaf(_) => 1,
        Tree::Node(l, r) => count_leaves(l) + count_leaves(r),
    }
}

fn main() {
    let ints = Point { x: 1, y: 2 };
    let floats = Point { x: 1.0, y: 2.5 };
    let p = Pair { first: "id", second: 42_u64 };
    println!("{ints:?} {floats:?} {p:?} {}", p.first.len() as u64 + p.second);

    let tree = Tree::Node(Box::new(Tree::Leaf('a')), Box::new(Tree::Node(Box::new(Tree::Leaf('b')), Box::new(Tree::Leaf('c')))));
    println!("{} leaves", count_leaves(&tree));
}
```

```console
$ cd traits
$ cargo run -q --bin generic_types
Point { x: 1, y: 2 } Point { x: 1.0, y: 2.5 } Pair { first: "id", second: 42 } 44
3 leaves
```

`Point { x: 1, y: 2.5 }` would not compile: both fields have the same type parameter `T`, so they must have the same type.

### `impl` blocks: generic, specific and conditional

```rust
// file: traits/src/bin/generic_impl.rs
use std::fmt::Display;

#[derive(Debug, Clone, Copy)]
struct Point<T> {
    x: T,
    y: T,
}

// Methods for every Point<T>. `impl<T>` declares T; `Point<T>` uses it.
impl<T> Point<T> {
    fn new(x: T, y: T) -> Self {
        Point { x, y }
    }

    fn x(&self) -> &T {
        &self.x
    }

    // A method can have its own type parameters, independent of T.
    fn with_label<L: Display>(&self, label: L) -> String
    where
        T: Display,
    {
        format!("{label}: ({}, {})", self.x, self.y)
    }

    // Converting to a Point of another type
    fn map<U>(self, f: impl Fn(T) -> U) -> Point<U> {
        Point { x: f(self.x), y: f(self.y) }
    }
}

// Methods only for one concrete type.
impl Point<f64> {
    fn distance_from_origin(&self) -> f64 {
        (self.x * self.x + self.y * self.y).sqrt()
    }
}

// Methods only when T meets some bounds ("conditional methods").
impl<T: PartialOrd + Copy> Point<T> {
    fn max_coordinate(&self) -> T {
        if self.x > self.y { self.x } else { self.y }
    }
}

fn main() {
    let p = Point::new(3.0, 4.0);
    println!("{} {} {}", p.x(), p.distance_from_origin(), p.max_coordinate());
    println!("{}", p.with_label("p"));

    let q = Point::new(2, 9);
    println!("{} {}", q.max_coordinate(), q.with_label(String::from("q")));
    let r: Point<String> = q.map(|v| format!("<{v}>"));
    println!("{:?}", r);
    // q.distance_from_origin(); // error[E0599]: no method named `distance_from_origin` found for struct `Point<{integer}>`
}
```

```console
$ cd traits
$ cargo run -q --bin generic_impl
3 5 4
p: (3, 4)
9 q: (2, 9)
Point { x: "<2>", y: "<9>" }
```

Note how `3.0` printed as `3`: `Display` for floats does not print a trailing `.0`, while `Debug` does.

### Type inference, the turbofish and `_`

Usually the compiler infers type parameters from the arguments or from how the result is used. When it cannot, you specify them, either on the binding or with the **turbofish** `::<>` on the function or method:

```rust
// file: traits/src/bin/turbofish.rs
use std::collections::HashSet;

fn main() {
    // The target type of parse() and collect() must be known.
    let a: i32 = "42".parse().unwrap(); // annotate the binding
    let b = "42".parse::<i64>().unwrap(); // or use the turbofish
    let v = (1..=4).collect::<Vec<_>>(); // `_`: "infer this part"
    let set: HashSet<char> = "hello".chars().collect();
    let sum = [1, 2, 3].iter().sum::<i32>();
    let parsed = Vec::<u8>::with_capacity(2); // turbofish on a type in expression position
    println!("{a} {b} {v:?} {} {sum} {}", set.len(), parsed.capacity());

    // Generic functions can be named with explicit parameters too.
    let conv = std::convert::identity::<f32>;
    println!("{}", conv(1.5));

    // Since Rust 1.89, `_` can also stand for a const argument (section 13).
    let zeros: [u8; _] = [0; 4];
    println!("{}", zeros.len());
}
```

```console
$ cd traits
$ cargo run -q --bin turbofish
42 42 [1, 2, 3, 4] 4 6 2
1.5
4
```

When inference fails, the compiler says exactly which parameter it could not determine:

```rust
// file: errors/src/bin/cannot_infer.rs
// ❌ does not compile
fn main() {
    let v = "1,2,3".split(',').map(|s| s.parse().unwrap()).collect();
    println!("{v:?}");
}
```

```console
$ cd errors
$ cargo build -q --bin cannot_infer
error[E0284]: type annotations needed
    --> src/bin/cannot_infer.rs:4:42
     |
   4 |     let v = "1,2,3".split(',').map(|s| s.parse().unwrap()).collect();
     |                                          ^^^^^ cannot infer type of the type parameter `F` declared on the method `parse`
     |
     = note: cannot satisfy `<_ as FromStr>::Err == _`
     = note: the type must also implement `FromStr`
note: required by a bound in `core::str::<impl str>::parse`
    --> <any>/library/core/src/str/mod.rs:2776:21
     |
 131 | impl str {
...
2776 |     pub fn parse<F: FromStr>(&self) -> Result<F, F::Err> {
     |                     ^^^^^^^ required by this bound in `core::str::<impl str>::parse`
help: consider specifying a concrete type for the type parameter `F`
     |
   4 |     let v = "1,2,3".split(',').map(|s| s.parse::</* Type */>().unwrap()).collect();
     |                                               ++++++++++++++

For more information about this error, try `rustc --explain E0284`.
error: could not compile `errors` (bin "cannot_infer") due to 1 previous error
```

The fix is the one the help line suggests, or a type on the binding: `let v: Vec<i32> = ...` lets the compiler work backwards from `collect` to `parse`. (The `note` that points into the standard library source appears only when the `rust-src` component is installed; `<any>` hides the path.)

### Default type parameters

A type parameter can have a default, used when the user does not specify it. The standard library uses this for operator traits (`trait Add<Rhs = Self>`) and for `HashMap<K, V, S = RandomState>`, whose third parameter is the hashing algorithm:

```rust
// file: traits/src/bin/default_type_params.rs
use std::collections::HashMap;
use std::hash::{BuildHasherDefault, DefaultHasher};

// A container whose index type defaults to usize.
#[derive(Debug)]
struct Indexed<T, Idx = usize> {
    items: Vec<(Idx, T)>,
}

impl<T, Idx: Copy + PartialEq> Indexed<T, Idx> {
    fn get(&self, idx: Idx) -> Option<&T> {
        self.items.iter().find(|(i, _)| *i == idx).map(|(_, t)| t)
    }
}

fn main() {
    let a: Indexed<&str> = Indexed { items: vec![(0, "zero"), (1, "one")] }; // Idx = usize
    let b: Indexed<&str, char> = Indexed { items: vec![('a', "alpha")] };
    println!("{:?} {:?}", a.get(1), b.get('a'));

    // HashMap with a non-default hasher (deterministic, not DoS-resistant)
    let mut m: HashMap<&str, i32, BuildHasherDefault<DefaultHasher>> = HashMap::default();
    m.insert("x", 1);
    println!("{m:?}");
}
```

```console
$ cd traits
$ cargo run -q --bin default_type_params
Some("one") Some("alpha")
{"x": 1}
```

### Monomorphization: what generics cost

Rust compiles generics by **monomorphization**: for every set of concrete types a generic function is used with, the compiler generates a separate copy of the machine code, specialized for those types. `largest::<i32>` and `largest::<f64>` are two different functions in the binary, each as fast as if you had written it by hand. This is how generics are *zero-cost* at run time.

```rust
// file: traits/src/bin/mono.rs
#[inline(never)] // keep the functions as separate symbols for this demo
fn largest<T: PartialOrd + Copy>(xs: &[T]) -> T {
    let mut m = xs[0];
    for &x in xs {
        if x > m {
            m = x;
        }
    }
    m
}

fn main() {
    println!("{}", largest(&[1, 5, 2]));
    println!("{}", largest(&[1.5, 0.2]));
    println!("{}", largest(&['a', 'z']));
}
```

```console
$ cd traits
$ cargo build -q --bin mono
$ nm -C ${CARGO_TARGET_DIR:-target}/debug/mono | grep 'mono::largest'
<any> t mono::largest::<char>
<any> t mono::largest::<f64>
<any> t mono::largest::<i32>
```

Three uses with three types gave three functions. (`nm` lists the symbols in a binary; `-C` demangles Rust's symbol names. Rust 1.97 switched the default to the "v0" mangling scheme, which keeps the generic arguments in the name, as shown.)

The costs are at compile time and in binary size: a generic function used with 20 types is compiled 20 times. The alternative is **dynamic dispatch** with trait objects ([section 5](#5-trait-objects-and-dynamic-dispatch)): one copy of the code, with a function-pointer call at run time. Java erases generic types (one copy, everything boxed); C# generates shared code for reference types and specialized code for value types; C++ templates monomorphize like Rust.

A common trick in libraries is to keep the generic part thin and move the body into a non-generic inner function, so only the thin wrapper is duplicated:

```rust
// file: traits/src/bin/thin_generic.rs
use std::path::Path;

// Callers can pass &str, String, PathBuf, &Path... (AsRef<Path>, section 4)
pub fn file_label<P: AsRef<Path>>(path: P) -> String {
    // Non-generic inner function: compiled once.
    fn inner(path: &Path) -> String {
        match path.extension().and_then(|e| e.to_str()) {
            Some(ext) => format!("{} file", ext.to_uppercase()),
            None => "file without extension".to_string(),
        }
    }
    inner(path.as_ref())
}

fn main() {
    println!("{}", file_label("notes.txt"));
    println!("{}", file_label(String::from("photo.jpeg")));
    println!("{}", file_label(std::path::PathBuf::from("Makefile")));
}
```

```console
$ cd traits
$ cargo run -q --bin thin_generic
TXT file
JPEG file
file without extension
```

---

## 2. Traits

A **trait** names a set of methods (and possibly types and constants) that a type can implement. Traits play the role of interfaces in Java and C#, of concepts in C++20 and of type classes in Haskell. They are used in two ways: as **bounds** on generics (static dispatch, resolved at compile time) and as **trait objects** (`dyn Trait`, dynamic dispatch, [section 5](#5-trait-objects-and-dynamic-dispatch)).

### Defining and implementing a trait

```rust
// file: traits/src/bin/trait_basics.rs
trait Summary {
    // Required method: every implementor must provide it.
    fn author(&self) -> String;

    // Provided (default) method: implementors get it for free and may override it.
    // Defaults can call the required methods.
    fn summarize(&self) -> String {
        format!("(Read more from {}...)", self.author())
    }
}

struct Article {
    title: String,
    author: String,
}

struct Post {
    user: String,
    text: String,
}

impl Summary for Article {
    fn author(&self) -> String {
        self.author.clone()
    }
    // Override the default
    fn summarize(&self) -> String {
        format!("{}, by {}", self.title, self.author)
    }
}

impl Summary for Post {
    fn author(&self) -> String {
        format!("@{}", self.user)
    }
    // keeps the default summarize()
}

// You can implement your trait for types you didn't write, even primitives.
impl Summary for i32 {
    fn author(&self) -> String {
        format!("number {self}")
    }
}

fn main() {
    let a = Article { title: "Traits in Rust".into(), author: "Ann".into() };
    let p = Post { user: "bob".into(), text: "hello".into() };
    println!("{}", a.summarize());
    println!("{} [{}]", p.summarize(), p.text);
    println!("{}", 7.summarize());
}
```

```console
$ cd traits
$ cargo run -q --bin trait_basics
Traits in Rust, by Ann
(Read more from @bob...) [hello]
(Read more from number 7...)
```

Trait methods are only callable when the trait is **in scope** (imported with `use`, or defined in the same module). That is why you sometimes need `use std::io::Write;` before calling `write_all`, and why the compiler, when a method is "not found", suggests a `use` line.

Unlike Java interfaces, a trait implementation is a separate block from the type definition: you can add a trait to an existing type later, in another module or crate (within the orphan rule, [below](#the-orphan-rule-and-the-newtype-pattern)).

### Trait bounds and `where` clauses

```rust
// file: traits/src/bin/bounds.rs
use std::collections::HashMap;
use std::fmt::{Debug, Display};
use std::hash::Hash;

// Inline bound
fn show<T: Display>(item: T) -> String {
    format!("<{item}>")
}

// Several bounds with +
fn show_both<T: Display + Debug>(item: &T) -> String {
    format!("{item} / {item:?}")
}

// A where clause: the same thing, easier to read when bounds get long.
fn count_by<T, K, F>(items: &[T], key: F) -> HashMap<K, usize>
where
    K: Eq + Hash,
    F: Fn(&T) -> K,
{
    let mut counts = HashMap::new();
    for item in items {
        *counts.entry(key(item)).or_insert(0) += 1;
    }
    counts
}

// Bounds can be on types that are not type parameters at all
fn print_all<I>(items: I)
where
    I: IntoIterator,
    I::Item: Display,
{
    for x in items {
        print!("{x} ");
    }
    println!();
}

fn main() {
    println!("{} {}", show(5), show("five"));
    println!("{}", show_both(&'c'));
    let words = ["apple", "avocado", "banana", "blueberry", "cherry"];
    let mut by_letter: Vec<(char, usize)> = count_by(&words, |w| w.chars().next().unwrap()).into_iter().collect();
    by_letter.sort();
    println!("{by_letter:?}");
    print_all(vec![1, 2, 3]);
    print_all(["a", "b"]);
}
```

```console
$ cd traits
$ cargo run -q --bin bounds
<5> <five>
c / 'c'
[('a', 2), ('b', 2), ('c', 1)]
1 2 3
a b
```

### `impl Trait` in argument and return position

`impl Trait` is a shorthand for "some type that implements this trait":

- In **argument** position, `fn f(x: impl Display)` is the same as `fn f<T: Display>(x: T)`, except that callers cannot name `T` with a turbofish.
- In **return** position, `fn f() -> impl Iterator<Item = u32>` means "this function returns one specific type that implements `Iterator`, but I won't tell you which". The caller can only use it through the trait. This is how you return closures and iterator chains, whose real types are long or unnameable.

```rust
// file: traits/src/bin/impl_trait.rs
use std::fmt::Display;

fn announce(x: impl Display) -> String {
    format!("** {x} **")
}

// The real return type is something like
// Filter<Map<Range<u32>, {closure}>, {closure}>: impossible to write by hand.
fn even_squares(limit: u32) -> impl Iterator<Item = u32> {
    (1..limit).map(|n| n * n).filter(|n| n % 2 == 0)
}

fn make_greeter(greeting: String) -> impl Fn(&str) -> String {
    move |name| format!("{greeting}, {name}!")
}

fn main() {
    println!("{} {}", announce(3.5), announce("hi"));
    let v: Vec<u32> = even_squares(10).collect();
    println!("{v:?}");
    let hello = make_greeter("Hello".into());
    println!("{}", hello("Ferris"));
}
```

```console
$ cd traits
$ cargo run -q --bin impl_trait
** 3.5 ** ** hi **
[4, 16, 36, 64]
Hello, Ferris!
```

A function returning `impl Trait` must return **one** concrete type on every path. Returning two different types that implement the same trait is an error; use an enum or `Box<dyn Trait>` instead:

```rust
// file: errors/src/bin/impl_trait_two_types.rs
// ❌ does not compile
fn numbers(descending: bool) -> impl Iterator<Item = u32> {
    if descending {
        (1..4).rev()
    } else {
        1..4
    }
}

fn main() {
    println!("{:?}", numbers(true).collect::<Vec<_>>());
}
```

```console
$ cd errors
$ cargo build -q --bin impl_trait_two_types
error[E0308]: `if` and `else` have incompatible types
 --> src/bin/impl_trait_two_types.rs:7:9
  |
4 | /     if descending {
5 | |         (1..4).rev()
  | |         ------------ expected because of this
6 | |     } else {
7 | |         1..4
  | |         ^^^^ expected `Rev<Range<{integer}>>`, found `Range<{integer}>`
8 | |     }
  | |_____- `if` and `else` have incompatible types
  |
  = note: expected struct `Rev<Range<{integer}>>`
             found struct `Range<{integer}>`
help: you could change the return type to be a boxed trait object
  |
3 - fn numbers(descending: bool) -> impl Iterator<Item = u32> {
3 + fn numbers(descending: bool) -> Box<dyn Iterator<Item = u32>> {
  |
help: if you change the return type to expect trait objects, box the returned expressions
  |
5 ~         Box::new((1..4).rev())
6 |     } else {
7 ~         Box::new(1..4)
  |

For more information about this error, try `rustc --explain E0308`.
error: could not compile `errors` (bin "impl_trait_two_types") due to 1 previous error
```

In edition 2024, a returned `impl Trait` **captures** all generic parameters in scope, including lifetimes: the compiler assumes the hidden type may borrow from every argument. [Section 12](#12-impl-trait-in-traits-and-precise-capturing) shows what that means and how `use<..>` narrows it.

### Associated types and associated constants

A trait can declare **associated types**: types that each implementation chooses once. `Iterator` is the classic example: `type Item;` is the type of the elements. Associated **constants** work the same way for values.

```rust
// file: traits/src/bin/assoc_types.rs
trait Shape {
    const SIDES: u32; // associated constant, chosen by each impl
    const NAME: &'static str = "shape"; // with a default
    type Unit; // associated type, chosen by each impl

    fn area(&self) -> f64;
    fn unit(&self) -> Self::Unit;
}

#[derive(Debug, Clone, Copy)]
struct Meters;
#[derive(Debug, Clone, Copy)]
struct Pixels;

struct Square(f64);
struct Triangle(f64, f64);

impl Shape for Square {
    const SIDES: u32 = 4;
    const NAME: &'static str = "square";
    type Unit = Meters;
    fn area(&self) -> f64 {
        self.0 * self.0
    }
    fn unit(&self) -> Meters {
        Meters
    }
}

impl Shape for Triangle {
    const SIDES: u32 = 3;
    type Unit = Pixels;
    fn area(&self) -> f64 {
        0.5 * self.0 * self.1
    }
    fn unit(&self) -> Pixels {
        Pixels
    }
}

// Generic code can name and constrain associated types: S::Unit, S::SIDES
fn describe<S: Shape>(s: &S) -> String
where
    S::Unit: std::fmt::Debug,
{
    format!("{} with {} sides, area {} in {:?}", S::NAME, S::SIDES, s.area(), s.unit())
}

fn main() {
    println!("{}", describe(&Square(2.0)));
    println!("{}", describe(&Triangle(3.0, 4.0)));
}
```

```console
$ cd traits
$ cargo run -q --bin assoc_types
square with 4 sides, area 4 in Meters
shape with 3 sides, area 6 in Pixels
```

When to use an associated type rather than a generic parameter (`trait Shape<Unit>`) is discussed in [section 11](#11-advanced-traits).

### Supertraits

A trait can require that implementors also implement other traits. `trait Pretty: Display` means "to be `Pretty`, a type must also be `Display`", and the default methods of `Pretty` may use `Display`:

```rust
// file: traits/src/bin/supertraits.rs
use std::fmt;

trait Named {
    fn name(&self) -> String;
}

// Entity requires both Named and Debug
trait Entity: Named + fmt::Debug {
    fn id(&self) -> u64;
    fn label(&self) -> String {
        format!("#{} {} {:?}", self.id(), self.name(), self) // uses both supertraits
    }
}

#[derive(Debug)]
struct User {
    id: u64,
    login: String,
}

impl Named for User {
    fn name(&self) -> String {
        self.login.clone()
    }
}

impl Entity for User {
    fn id(&self) -> u64 {
        self.id
    }
}

fn main() {
    let u = User { id: 7, login: "ann".into() };
    println!("{}", u.label());
}
```

```console
$ cd traits
$ cargo run -q --bin supertraits
#7 ann User { id: 7, login: "ann" }
```

Forgetting the supertrait implementation is error E0277 ("the trait bound `User: Named` is not satisfied"). A supertrait is not inheritance: `Entity` does not inherit `Named`'s implementation, it only requires one to exist.

### Blanket implementations and extension traits

A **blanket implementation** implements a trait for every type that satisfies some bound: `impl<T: Display> MyTrait for T`. The standard library is full of them: `impl<T: Display> ToString for T` is why every `Display` type has `.to_string()`, and `impl<T, U: From<T>> Into<U> for T` is why implementing `From` gives you `Into` for free.

An **extension trait** uses this to add methods to types you don't own, including foreign and primitive types:

```rust
// file: traits/src/bin/blanket.rs
use std::fmt::Display;

// An extension trait for all string slices
trait StrExt {
    fn word_count(&self) -> usize;
    fn title_case(&self) -> String;
}

impl StrExt for str {
    fn word_count(&self) -> usize {
        self.split_whitespace().count()
    }
    fn title_case(&self) -> String {
        self.split_whitespace()
            .map(|w| {
                let mut c = w.chars();
                match c.next() {
                    Some(first) => first.to_uppercase().collect::<String>() + c.as_str(),
                    None => String::new(),
                }
            })
            .collect::<Vec<_>>()
            .join(" ")
    }
}

// A blanket impl: every Display type gets `boxed()`
trait Boxed {
    fn boxed(&self) -> String;
}

impl<T: Display + ?Sized> Boxed for T {
    fn boxed(&self) -> String {
        let s = self.to_string(); // to_string comes from another blanket impl
        let line = "─".repeat(s.chars().count() + 2);
        format!("┌{line}┐\n│ {s} │\n└{line}┘")
    }
}

fn main() {
    let text = "the quick brown fox";
    println!("{} words: {}", text.word_count(), text.title_case());
    println!("{}", 42.boxed());
    println!("{}", "hi".boxed());
    println!("{}", 'x'.to_string() + &3.5.to_string());
}
```

```console
$ cd traits
$ cargo run -q --bin blanket
4 words: The Quick Brown Fox
┌────┐
│ 42 │
└────┘
┌────┐
│ hi │
└────┘
x3.5
```

`?Sized` in `impl<T: Display + ?Sized>` lets the impl cover unsized types like `str` too ([section 10](#dynamically-sized-types-and-sized) explains `Sized`). Naming convention: extension traits are called `FooExt` (`StrExt`, `IteratorExt`, Tokio's `AsyncReadExt`).

### The orphan rule and the newtype pattern

You may implement a trait for a type only if **the trait or the type is defined in your crate** (the **orphan rule**, part of what Rust calls *coherence*). It guarantees that there is at most one implementation of a trait for a type in the whole program, so adding a dependency can never make your code ambiguous. You cannot, for example, implement `Display` (from `std`) for `Vec<T>` (from `std`):

```rust
// file: errors/src/bin/orphan.rs
// ❌ does not compile
use std::fmt;

impl fmt::Display for Vec<String> {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "[{}]", self.join(", "))
    }
}

fn main() {
    println!("{}", vec![String::from("a")]);
}
```

```console
$ cd errors
$ cargo build -q --bin orphan
error[E0117]: only traits defined in the current crate can be implemented for types defined outside of the crate
 --> src/bin/orphan.rs:5:1
  |
5 | impl fmt::Display for Vec<String> {
  | ^^^^^^^^^^^^^^^^^^^^^^-----------
  |                       |
  |                       `Vec` is not defined in the current crate
  |
  = note: impl doesn't have any local type before any uncovered type parameters
  = note: for more information see https://doc.rust-lang.org/reference/items/implementations.html#orphan-rules
  = note: define and implement a trait or new type instead

For more information about this error, try `rustc --explain E0117`.
error: could not compile `errors` (bin "orphan") due to 1 previous error
```

The standard workaround is a **newtype**: a one-field tuple struct that wraps the foreign type. The wrapper is your type, so you can implement anything for it. Implementing `Deref` makes the wrapper's methods transparently reach the inner value ([section 4](#4-the-standard-traits-tour)); do that only when the wrapper really is "a kind of pointer to" the inner type, since it hides the distinction.

```rust
// file: traits/src/bin/newtype.rs
use std::fmt;
use std::ops::Deref;

struct List(Vec<String>);

impl fmt::Display for List {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "[{}]", self.0.join(", "))
    }
}

impl Deref for List {
    type Target = Vec<String>;
    fn deref(&self) -> &Vec<String> {
        &self.0
    }
}

fn main() {
    let l = List(vec!["a".into(), "b".into()]);
    println!("{l} has {} items, first = {:?}", l.len(), l.first()); // len/first via Deref
}
```

```console
$ cd traits
$ cargo run -q --bin newtype
[a, b] has 2 items, first = Some("a")
```

### Fully qualified syntax

Two traits may define methods with the same name, and a type may have an inherent method with that name too. A plain method call picks the **inherent** method first. To call a specific trait's version, use the trait name as a path, or the fully qualified form `<Type as Trait>::method`, which is also needed for associated functions without `self`:

```rust
// file: traits/src/bin/qualified.rs
trait Pilot {
    fn fly(&self) -> &'static str;
    fn kind() -> &'static str;
}

trait Wizard {
    fn fly(&self) -> &'static str;
}

struct Human;

impl Pilot for Human {
    fn fly(&self) -> &'static str {
        "This is your captain speaking."
    }
    fn kind() -> &'static str {
        "pilot"
    }
}

impl Wizard for Human {
    fn fly(&self) -> &'static str {
        "Up!"
    }
}

impl Human {
    fn fly(&self) -> &'static str {
        "*waving arms furiously*"
    }
    fn kind() -> &'static str {
        "human"
    }
}

fn main() {
    let h = Human;
    println!("{}", h.fly()); // inherent method wins
    println!("{}", Pilot::fly(&h)); // trait path
    println!("{}", Wizard::fly(&h));
    println!("{}", Human::kind()); // inherent associated function
    println!("{}", <Human as Pilot>::kind()); // fully qualified: no self to infer from
}
```

```console
$ cd traits
$ cargo run -q --bin qualified
*waving arms furiously*
This is your captain speaking.
Up!
human
pilot
```

### Marker traits and sealed traits

A **marker trait** has no methods; it states a property. The standard ones are `Copy`, `Send`, `Sync`, `Sized`, `Unpin` and `Eq` (which adds no methods to `PartialEq`, only a promise). `Send`, `Sync` and `Unpin` are **auto traits**: the compiler implements them automatically for a type when all its fields have them ([guide 05](05-concurrency-and-async.md)).

A **sealed trait** can be used by other crates but not implemented by them. It is a library-design technique: you keep the freedom to add methods later without breaking anyone. The trick is a supertrait that lives in a private module:

```rust
// file: traits/src/bin/sealed.rs
mod shapes {
    mod private {
        pub trait Sealed {} // public trait in a private module: unnameable outside
    }

    pub trait Shape: private::Sealed {
        fn area(&self) -> f64;
    }

    pub struct Circle(pub f64);
    impl private::Sealed for Circle {}
    impl Shape for Circle {
        fn area(&self) -> f64 {
            std::f64::consts::PI * self.0 * self.0
        }
    }
}

use shapes::{Circle, Shape};

// Outside `shapes`, `impl Shape for MyType` is impossible, because
// MyType cannot implement the unnameable `shapes::private::Sealed`.

fn main() {
    println!("{:.3}", Circle(1.0).area());
}
```

```console
$ cd traits
$ cargo run -q --bin sealed
3.142
```

### Generic traits versus associated types

A trait can itself have type parameters: `trait From<T>`, `trait Add<Rhs = Self>`, `trait AsRef<T>`. A generic trait can be implemented **many times** for one type, once per type argument (`String` implements `From<&str>`, `From<char>`, `From<Box<str>>`...). An associated type allows only **one** implementation per type (`Vec<i32>` has exactly one `Iterator::Item` when iterated). [Section 11](#11-advanced-traits) compares the two in detail.

---

## 3. Operator overloading

Rust has no free-form operator overloading. Each operator corresponds to a trait in `std::ops` (or `std::cmp` for comparisons), and implementing the trait gives your type the operator:

| Operator | Trait | Operator | Trait |
|---|---|---|---|
| `a + b` | `Add` | `a += b` | `AddAssign` |
| `a - b` | `Sub` | `a -= b` | `SubAssign` |
| `a * b` | `Mul` | `a *= b` | `MulAssign` |
| `a / b` | `Div` | `a /= b` | `DivAssign` |
| `a % b` | `Rem` | `a %= b` | `RemAssign` |
| `-a` | `Neg` | `!a` | `Not` |
| `a & b`, `a \| b`, `a ^ b` | `BitAnd`, `BitOr`, `BitXor` | `a << b`, `a >> b` | `Shl`, `Shr` |
| `a[i]` | `Index` | `a[i] = v` | `IndexMut` |
| `*a` | `Deref` | `*a = v` | `DerefMut` |
| `a == b`, `a != b` | `PartialEq` | `<`, `<=`, `>`, `>=` | `PartialOrd` |
| `a(b)` | `Fn`, `FnMut`, `FnOnce` (not implementable by hand on stable) | `a..b` | constructs `Range` (not an operator trait) |

`&&`, `||`, `=`, `.` and `?` cannot be overloaded (`?` uses the unstable `Try` trait).

```rust
// file: traits/src/bin/operators.rs
use std::ops::{Add, AddAssign, Index, IndexMut, Mul, Neg, Sub};

#[derive(Debug, Clone, Copy, PartialEq, Default)]
struct Vec2 {
    x: f64,
    y: f64,
}

impl Add for Vec2 {
    type Output = Vec2; // the result type of `+`
    fn add(self, o: Vec2) -> Vec2 {
        Vec2 { x: self.x + o.x, y: self.y + o.y }
    }
}

impl Sub for Vec2 {
    type Output = Vec2;
    fn sub(self, o: Vec2) -> Vec2 {
        Vec2 { x: self.x - o.x, y: self.y - o.y }
    }
}

// Vec2 * f64 (scaling): the right-hand side type is a trait parameter, Mul<Rhs>
impl Mul<f64> for Vec2 {
    type Output = Vec2;
    fn mul(self, k: f64) -> Vec2 {
        Vec2 { x: self.x * k, y: self.y * k }
    }
}

// f64 * Vec2: implemented on f64 (allowed: Vec2 is our type)
impl Mul<Vec2> for f64 {
    type Output = Vec2;
    fn mul(self, v: Vec2) -> Vec2 {
        v * self
    }
}

// Vec2 * Vec2 as the dot product: a different Output type
impl Mul for Vec2 {
    type Output = f64;
    fn mul(self, o: Vec2) -> f64 {
        self.x * o.x + self.y * o.y
    }
}

impl Neg for Vec2 {
    type Output = Vec2;
    fn neg(self) -> Vec2 {
        Vec2 { x: -self.x, y: -self.y }
    }
}

impl AddAssign for Vec2 {
    fn add_assign(&mut self, o: Vec2) {
        self.x += o.x;
        self.y += o.y;
    }
}

// Operators on references, so non-Copy types can avoid moves: &a + &b
impl<'a> Add<&'a Vec2> for &'a Vec2 {
    type Output = Vec2;
    fn add(self, o: &Vec2) -> Vec2 {
        *self + *o
    }
}

// Summing an iterator of Vec2 needs the Sum trait
impl std::iter::Sum for Vec2 {
    fn sum<I: Iterator<Item = Vec2>>(iter: I) -> Vec2 {
        iter.fold(Vec2::default(), |a, b| a + b)
    }
}

// Indexing: grid[(row, col)]
struct Grid {
    w: usize,
    cells: Vec<char>,
}

impl Index<(usize, usize)> for Grid {
    type Output = char;
    fn index(&self, (r, c): (usize, usize)) -> &char {
        &self.cells[r * self.w + c]
    }
}

impl IndexMut<(usize, usize)> for Grid {
    fn index_mut(&mut self, (r, c): (usize, usize)) -> &mut char {
        &mut self.cells[r * self.w + c]
    }
}

fn main() {
    let a = Vec2 { x: 1.0, y: 2.0 };
    let b = Vec2 { x: 3.0, y: -1.0 };
    println!("{:?}", a + b);
    println!("{:?}", a - b);
    println!("{:?} {:?}", a * 2.0, 0.5 * a);
    println!("dot = {}", a * b);
    println!("{:?}", -a);
    let mut c = a;
    c += b;
    c += b;
    println!("{:?} {:?}", c, &a + &b);
    let total: Vec2 = [a, b, c].into_iter().sum();
    println!("sum = {total:?}");

    let mut g = Grid { w: 3, cells: vec!['.'; 6] };
    g[(1, 2)] = '#';
    println!("{} {}", g[(0, 0)], g[(1, 2)]);
}
```

```console
$ cd traits
$ cargo run -q --bin operators
Vec2 { x: 4.0, y: 1.0 }
Vec2 { x: -2.0, y: 3.0 }
Vec2 { x: 2.0, y: 4.0 } Vec2 { x: 0.5, y: 1.0 }
dot = 1
Vec2 { x: -1.0, y: -2.0 }
Vec2 { x: 7.0, y: 0.0 } Vec2 { x: 4.0, y: 1.0 }
sum = Vec2 { x: 11.0, y: 1.0 }
. #
```

Guidelines: overload operators only when the meaning is unsurprising (math types, units, sets, matrices). Keep `+` cheap and side-effect free. Implement the `*Assign` variants too if users will want `+=`. For non-`Copy` types, implement the operators on references (`&a + &b`) so users do not have to clone. Equality and ordering come next.

---

## 4. The standard traits tour

The standard library defines a set of traits that the whole ecosystem relies on. Implementing them (by `derive` or by hand) makes your types work with formatting, collections, conversions and the `?` operator.

| Trait | Purpose | Derive? |
|---|---|---|
| `Debug` | `{:?}`, for programmers | yes |
| `Display` | `{}`, for users; gives `to_string()` | no |
| `Clone`, `Copy` | explicit / implicit duplication | yes |
| `Default` | a default value | yes |
| `PartialEq`, `Eq` | `==`; `Eq` promises reflexivity | yes |
| `PartialOrd`, `Ord` | `<` etc.; `Ord` is a total order (needed by `sort`, `BTreeMap`) | yes |
| `Hash` | hashing for `HashMap`/`HashSet` keys | yes |
| `From` / `Into` | infallible conversions | no |
| `TryFrom` / `TryInto` | fallible conversions | no |
| `FromStr` | `"text".parse::<T>()` | no |
| `AsRef` / `AsMut` | cheap reference-to-reference conversion | no |
| `Borrow` / `BorrowMut` | like `AsRef`, plus a promise that `Eq`/`Hash`/`Ord` agree | no |
| `ToOwned` | `&str → String`, `&[T] → Vec<T>`; used by `Cow` ([guide 03](03-std-collections-errors-io.md)) | no |
| `Deref` / `DerefMut` | `*x`, method lookup through smart pointers | no |
| `Drop` | cleanup when a value goes out of scope ([guide 01](01-language-basics-and-ownership.md)) | no |
| `Iterator`, `IntoIterator`, `FromIterator`, `Extend` | iteration ([section 8](#8-iterators-in-depth)) | no |
| `Fn`, `FnMut`, `FnOnce` | callables ([section 7](#7-closures)) | no |
| `Send`, `Sync` | thread safety ([guide 05](05-concurrency-and-async.md)) | automatic |
| `Error` | error types ([guide 03](03-std-collections-errors-io.md)) | no (crates like `thiserror` derive it) |

### `Display` and `Debug` by hand

```rust
// file: traits/src/bin/display_debug.rs
use std::fmt;

struct Money {
    cents: i64,
    currency: &'static str,
}

impl fmt::Display for Money {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let sign = if self.cents < 0 { "-" } else { "" };
        let abs = self.cents.abs();
        let text = format!("{sign}{}.{:02} {}", abs / 100, abs % 100, self.currency);
        // f.pad respects width, fill and alignment from the format string ({:>12})
        f.pad(&text)
    }
}

// A manual Debug that hides a secret, using the debug_struct builder
struct Login {
    user: String,
    password: String,
}

impl fmt::Debug for Login {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.debug_struct("Login")
            .field("user", &self.user)
            .field("password", &format_args!("<{} chars hidden>", self.password.len()))
            .finish()
    }
}

// Display can react to the alternate flag {:#}
struct Celsius(f64);
impl fmt::Display for Celsius {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        if f.alternate() {
            write!(f, "{:.1}°F", self.0 * 9.0 / 5.0 + 32.0)
        } else if let Some(p) = f.precision() {
            write!(f, "{:.*}°C", p, self.0)
        } else {
            write!(f, "{}°C", self.0)
        }
    }
}

fn main() {
    let m = Money { cents: -123456, currency: "EUR" };
    println!("[{m}] [{m:>16}] [{m:<16}]");
    println!("{}", m.to_string().len()); // to_string() comes from Display
    let l = Login { user: "ann".into(), password: "hunter2".into() };
    println!("{l:?}");
    println!("{l:#?}");
    let t = Celsius(21.456);
    println!("{t} {t:.1} {t:#}");
}
```

```console
$ cd traits
$ cargo run -q --bin display_debug
[-1234.56 EUR] [    -1234.56 EUR] [-1234.56 EUR    ]
12
Login { user: "ann", password: <7 chars hidden> }
Login {
    user: "ann",
    password: <7 chars hidden>,
}
21.456°C 21.5°C 70.6°F
```

Write `Display` for anything a user may see (error messages, CLI output) and derive `Debug` almost everywhere: it makes `dbg!`, `assert_eq!` and `{:?}` work. Clippy's `missing_debug_implementations` lint (allow by default) can enforce it for public types.

### `From`, `Into`, `TryFrom`, `TryInto`, `FromStr`

`From<T> for U` says "a `U` can be built from a `T`, always successfully". Implement `From`; you get `Into` for free from a blanket impl. `?` uses `From` to convert error types ([guide 03](03-std-collections-errors-io.md)). For conversions that can fail, implement `TryFrom` (and get `TryInto`); for parsing text, `FromStr` (and get `str::parse`).

```rust
// file: traits/src/bin/conversions.rs
use std::str::FromStr;

#[derive(Debug, Clone, Copy, PartialEq)]
struct Rgb(u8, u8, u8);

// Infallible: from a tuple, and from a packed u32
impl From<(u8, u8, u8)> for Rgb {
    fn from((r, g, b): (u8, u8, u8)) -> Self {
        Rgb(r, g, b)
    }
}

impl From<Rgb> for u32 {
    fn from(c: Rgb) -> u32 {
        (c.0 as u32) << 16 | (c.1 as u32) << 8 | c.2 as u32
    }
}

// Fallible: from a slice that must have exactly 3 elements
impl TryFrom<&[u8]> for Rgb {
    type Error = String;
    fn try_from(v: &[u8]) -> Result<Self, Self::Error> {
        match v {
            [r, g, b] => Ok(Rgb(*r, *g, *b)),
            _ => Err(format!("expected 3 bytes, got {}", v.len())),
        }
    }
}

// Parsing: "#ff8000"
impl FromStr for Rgb {
    type Err = String;
    fn from_str(s: &str) -> Result<Self, Self::Err> {
        let hex = s.strip_prefix('#').ok_or("missing #")?;
        if hex.len() != 6 {
            return Err(format!("bad length {}", hex.len()));
        }
        let byte = |i: usize| u8::from_str_radix(&hex[i..i + 2], 16).map_err(|e| e.to_string());
        Ok(Rgb(byte(0)?, byte(2)?, byte(4)?))
    }
}

// Accept anything convertible into an Rgb
fn paint(c: impl Into<Rgb>) -> String {
    let c: Rgb = c.into();
    format!("{c:?}")
}

fn main() {
    let orange = Rgb::from((255, 128, 0));
    let packed: u32 = orange.into(); // Into<u32> from From<Rgb> for u32
    println!("{orange:?} {packed:#08x}");
    println!("{}", paint((1, 2, 3)));

    println!("{:?}", Rgb::try_from(&[9u8, 8, 7][..]));
    let bad: Result<Rgb, _> = (&[1u8, 2][..]).try_into();
    println!("{bad:?}");

    println!("{:?}", "#ff8000".parse::<Rgb>());
    println!("{:?}", "ff8000".parse::<Rgb>());
    println!("{:?}", "#ff80zz".parse::<Rgb>());
    // From is reflexive: every T is From<T>
    let same: Rgb = Rgb::from(orange);
    println!("{}", same == orange);
}
```

```console
$ cd traits
$ cargo run -q --bin conversions
Rgb(255, 128, 0) 0xff8000
Rgb(1, 2, 3)
Ok(Rgb(9, 8, 7))
Err("expected 3 bytes, got 2")
Ok(Rgb(255, 128, 0))
Err("missing #")
Err("invalid digit found in string")
true
```

Implement `From` (not `Into`) and let the blanket impl provide `Into`. Use `impl Into<T>` (or `T: Into<String>`) in parameters to make constructors flexible: `fn new(name: impl Into<String>)` accepts both `&str` and `String`.

### `AsRef`, `Borrow` and `Deref`

These three traits all produce a reference from a value, for different purposes:

- `AsRef<T>`: "I can cheaply give you a `&T`". Used to accept many argument types: `fn open<P: AsRef<Path>>(p: P)` takes `&str`, `String`, `PathBuf`, `&Path`.
- `Borrow<T>`: like `AsRef`, plus a promise that `Eq`, `Ord` and `Hash` give the same results on the borrowed form. That promise is what lets a `HashMap<String, V>` be queried with a `&str`.
- `Deref<Target = T>`: makes `*x` and method calls go through to a `T`; it powers smart pointers and **deref coercion** (`&String → &str`, `&Vec<T> → &[T]`, `&Box<T> → &T`).

```rust
// file: traits/src/bin/asref_borrow.rs
use std::borrow::Borrow;
use std::collections::HashMap;
use std::ops::{Deref, DerefMut};

fn shout<S: AsRef<str>>(s: S) -> String {
    s.as_ref().to_uppercase()
}

fn total_len<T: AsRef<[u8]>>(items: &[T]) -> usize {
    items.iter().map(|i| i.as_ref().len()).sum()
}

// A lookup helper generic over how the key is borrowed
fn lookup<'m, K, Q>(map: &'m HashMap<K, i32>, key: &Q) -> Option<&'m i32>
where
    K: Borrow<Q> + std::hash::Hash + Eq,
    Q: std::hash::Hash + Eq + ?Sized,
{
    map.get(key)
}

// A smart-pointer-like wrapper that counts reads
struct Tracked<T> {
    value: T,
    writes: u32,
}

impl<T> Deref for Tracked<T> {
    type Target = T;
    fn deref(&self) -> &T {
        &self.value
    }
}

impl<T> DerefMut for Tracked<T> {
    fn deref_mut(&mut self) -> &mut T {
        self.writes += 1;
        &mut self.value
    }
}

fn takes_str(s: &str) -> usize {
    s.len()
}

fn main() {
    println!("{} {}", shout("abc"), shout(String::from("def")));
    println!("{}", total_len(&["ab", "cde"]));
    println!("{}", total_len(&[vec![1u8, 2], vec![3]]));

    let mut m: HashMap<String, i32> = HashMap::new();
    m.insert("apples".to_string(), 3);
    println!("{:?} {:?}", m.get("apples"), lookup(&m, "pears")); // &str works: String: Borrow<str>

    let mut t = Tracked { value: String::from("hi"), writes: 0 };
    println!("{} {}", t.len(), takes_str(&t)); // &Tracked<String> -> &String -> &str
    t.push('!'); // DerefMut
    t.push('!');
    println!("{} after {} writes", *t, t.writes);
}
```

```console
$ cd traits
$ cargo run -q --bin asref_borrow
ABC DEF
5
3
Some(3) None
2 2
hi!! after 2 writes
```

### Equality, ordering and hashing by hand

Derive these when field-by-field semantics are right. Implement them by hand when equality should ignore some fields, or the order is not the field order. The rules that must hold:

- `Eq` means `a == a` always (not true for floats with NaN).
- `Ord` must be a total order consistent with `PartialOrd` and `Eq`.
- If `a == b`, then `hash(a) == hash(b)`. Implementing `PartialEq` by hand while deriving `Hash` usually breaks this; implement both by hand from the same fields.

```rust
// file: traits/src/bin/eq_ord_hash.rs
use std::cmp::Ordering;
use std::collections::{BTreeSet, HashSet};
use std::hash::{Hash, Hasher};

// Users are identified by email, case-insensitively; `visits` is ignored.
#[derive(Debug, Clone)]
struct User {
    email: String,
    visits: u32,
}

impl PartialEq for User {
    fn eq(&self, other: &Self) -> bool {
        self.email.eq_ignore_ascii_case(&other.email)
    }
}
impl Eq for User {}

impl Hash for User {
    fn hash<H: Hasher>(&self, state: &mut H) {
        self.email.to_ascii_lowercase().hash(state); // consistent with eq
    }
}

// A task ordering: higher priority first, then by name.
#[derive(Debug, PartialEq, Eq)]
struct Task {
    name: String,
    priority: u8,
}

impl Ord for Task {
    fn cmp(&self, other: &Self) -> Ordering {
        other.priority.cmp(&self.priority).then_with(|| self.name.cmp(&other.name))
    }
}
impl PartialOrd for Task {
    fn partial_cmp(&self, other: &Self) -> Option<Ordering> {
        Some(self.cmp(other)) // always delegate to Ord when you have one
    }
}

// Comparing two different types: PartialEq<Rhs>
struct Meters(f64);
struct Centimeters(f64);
impl PartialEq<Centimeters> for Meters {
    fn eq(&self, other: &Centimeters) -> bool {
        (self.0 * 100.0 - other.0).abs() < 1e-9
    }
}

fn main() {
    let a = User { email: "Ann@Example.com".into(), visits: 3 };
    let b = User { email: "ann@example.com".into(), visits: 9 };
    println!("{} visits {}+{}", a == b, a.visits, b.visits);
    let set: HashSet<User> = [a, b].into_iter().collect();
    println!("unique users: {}", set.len());

    let tasks: BTreeSet<Task> = [
        Task { name: "write".into(), priority: 1 },
        Task { name: "deploy".into(), priority: 5 },
        Task { name: "alert".into(), priority: 5 },
    ]
    .into_iter()
    .collect();
    for t in &tasks {
        print!("{}({}) ", t.name, t.priority);
    }
    println!();

    println!("{}", Meters(1.5) == Centimeters(150.0));

    // Ordering helpers: sort by key, reverse, multiple keys
    let mut words = vec!["pear", "Fig", "apple", "kiwi"];
    words.sort_by_key(|w| w.to_lowercase());
    println!("{words:?}");
    words.sort_by(|a, b| b.len().cmp(&a.len()).then(a.cmp(b)));
    println!("{words:?}");
    words.sort_by_key(|w| std::cmp::Reverse(w.len()));
    println!("{words:?} max={:?}", words.iter().max_by_key(|w| w.len()));
}
```

```console
$ cd traits
$ cargo run -q --bin eq_ord_hash
true visits 3+9
unique users: 1
alert(5) deploy(5) write(1)
true
["apple", "Fig", "kiwi", "pear"]
["apple", "kiwi", "pear", "Fig"]
["apple", "kiwi", "pear", "Fig"] max=Some("apple")
```

### `Default`, `Clone`, and the derive list

```rust
// file: traits/src/bin/default_clone.rs
#[derive(Debug, Clone, PartialEq)]
struct Settings {
    name: String,
    retries: u32,
    timeout_ms: u64,
}

// A hand-written Default with non-zero values
impl Default for Settings {
    fn default() -> Self {
        Settings { name: "app".into(), retries: 3, timeout_ms: 5_000 }
    }
}

// Generic code can create default values of any T: Default
fn reset<T: Default>(value: &mut T) {
    *value = T::default();
}

fn main() {
    let s = Settings { retries: 10, ..Default::default() };
    let mut c = s.clone();
    c.name.push_str("-copy");
    println!("{s:?}\n{c:?}");

    let mut n = 42;
    let mut v = vec![1, 2];
    let mut text = String::from("x");
    reset(&mut n);
    reset(&mut v);
    reset(&mut text);
    reset(&mut c);
    println!("{n} {v:?} {text:?} {c:?}");

    // clone_from can reuse the existing allocation of the target
    let mut buf = String::with_capacity(64);
    buf.clone_from(&s.name);
    println!("{buf} capacity kept: {}", buf.capacity() >= 64);
}
```

```console
$ cd traits
$ cargo run -q --bin default_clone
Settings { name: "app", retries: 10, timeout_ms: 5000 }
Settings { name: "app-copy", retries: 10, timeout_ms: 5000 }
0 [] "" Settings { name: "app", retries: 3, timeout_ms: 5000 }
app capacity kept: true
```

`#[derive]` generates impls that add bounds to every type parameter: `#[derive(Clone)] struct Wrapper<T>(Rc<T>)` gets `impl<T: Clone> Clone for Wrapper<T>`, even though cloning an `Rc<T>` never needs `T: Clone`. When that is too strict, write the impl by hand. Writing your own derive macros is covered in [guide 06](06-unsafe-ffi-macros.md).

---

## 5. Trait objects and dynamic dispatch

Generics resolve which code to call at compile time. Sometimes the type is only known at run time: a list of different shapes, a plugin chosen by configuration, a logger passed around as "something that logs". For that Rust has **trait objects**: `dyn Trait`.

### `dyn Trait`, `Box<dyn Trait>`, `&dyn Trait`, `Arc<dyn Trait>`

`dyn Shape` is "some type that implements `Shape`", with the concrete type erased. Its size is not known at compile time, so it always lives behind a pointer: `&dyn Shape`, `&mut dyn Shape`, `Box<dyn Shape>`, `Rc<dyn Shape>` or `Arc<dyn Shape>`.

```rust
// file: traits/src/bin/dyn_basics.rs
use std::sync::Arc;

trait Shape {
    fn area(&self) -> f64;
    fn name(&self) -> String {
        "shape".to_string()
    }
}

struct Circle(f64);
struct Rect(f64, f64);

impl Shape for Circle {
    fn area(&self) -> f64 {
        std::f64::consts::PI * self.0 * self.0
    }
    fn name(&self) -> String {
        format!("circle r={}", self.0)
    }
}

impl Shape for Rect {
    fn area(&self) -> f64 {
        self.0 * self.1
    }
}

// Static dispatch: one copy per T, calls resolved at compile time
fn print_static<T: Shape>(s: &T) {
    println!("static:  {} {:.2}", s.name(), s.area());
}

// Dynamic dispatch: one copy, calls go through the vtable
fn print_dyn(s: &dyn Shape) {
    println!("dynamic: {} {:.2}", s.name(), s.area());
}

fn main() {
    // A heterogeneous collection: different concrete types in one Vec
    let shapes: Vec<Box<dyn Shape>> = vec![Box::new(Circle(1.0)), Box::new(Rect(2.0, 3.0))];
    let total: f64 = shapes.iter().map(|s| s.area()).sum();
    println!("total area {total:.2}");

    for s in &shapes {
        print_dyn(s.as_ref());
    }
    print_static(&Rect(1.0, 1.0));

    // Shared ownership of a trait object
    let shared: Arc<dyn Shape> = Arc::new(Circle(2.0));
    let also = Arc::clone(&shared);
    println!("{} (refs: {})", also.name(), Arc::strong_count(&shared));

    // Choosing the type at run time
    let pick = std::env::args().count() > 5;
    let chosen: Box<dyn Shape> = if pick { Box::new(Circle(9.0)) } else { Box::new(Rect(1.0, 2.0)) };
    println!("chosen: {}", chosen.name());
}
```

```console
$ cd traits
$ cargo run -q --bin dyn_basics
total area 9.14
dynamic: circle r=1 3.14
dynamic: shape 6.00
static:  shape 1.00
circle r=2 (refs: 2)
chosen: shape
```

### Fat pointers and vtables

A reference to a trait object is a **fat pointer**: two words, a pointer to the data and a pointer to a **vtable**, a static table generated by the compiler for each (concrete type, trait) pair. The vtable holds the size and alignment of the concrete type, its destructor, and one function pointer per trait method. Calling `s.area()` loads the function pointer from the vtable and calls it: an indirect call that the optimizer usually cannot inline. That is the cost of dynamic dispatch.

```rust
// file: traits/src/bin/vtables.rs
use std::fmt::Debug;
use std::mem::size_of;

trait Speak {
    fn speak(&self) -> String;
}

#[derive(Debug)]
struct Dog;
#[derive(Debug)]
struct Robot {
    _id: [u64; 4],
}

impl Speak for Dog {
    fn speak(&self) -> String {
        "woof".into()
    }
}
impl Speak for Robot {
    fn speak(&self) -> String {
        "beep".into()
    }
}

fn main() {
    println!("&Dog: {} bytes, &dyn Speak: {} bytes, Box<dyn Speak>: {} bytes",
        size_of::<&Dog>(), size_of::<&dyn Speak>(), size_of::<Box<dyn Speak>>());

    let items: [&dyn Speak; 2] = [&Dog, &Robot { _id: [0; 4] }];
    for it in items {
        // size_of_val reads the size from the vtable at run time
        println!("{} ({} bytes behind the pointer)", it.speak(), std::mem::size_of_val(it));
    }

    let d: &dyn Debug = &Robot { _id: [1, 2, 3, 4] };
    println!("{d:?}");
}
```

```console
$ cd traits
$ cargo run -q --bin vtables
&Dog: 8 bytes, &dyn Speak: 16 bytes, Box<dyn Speak>: 16 bytes
woof (0 bytes behind the pointer)
beep (32 bytes behind the pointer)
Robot { _id: [1, 2, 3, 4] }
```

Unlike C++ and Java, the vtable pointer is not stored inside the object. A `Dog` is zero bytes; the vtable is attached to the *pointer* only when you create a `&dyn Speak`. So the same value can be viewed through different traits, and types that are never used as trait objects pay nothing.

### Static or dynamic dispatch?

| | Generics (`T: Trait`, `impl Trait`) | Trait objects (`dyn Trait`) |
|---|---|---|
| Dispatch | compile time, can inline | run time, through the vtable |
| Code size | one copy per type | one copy |
| Mixed types in one collection | no | yes |
| Type known at compile time | required | not required |
| Works with every trait | yes | only *dyn-compatible* traits |
| Typical use | algorithms, libraries, hot paths | plugins, heterogeneous lists, callbacks stored in structs, reducing compile times |

The default in Rust is generics; reach for `dyn` when you need run-time variety. The cost of one indirect call is small (a few nanoseconds); it matters in tight inner loops, not for a handler called once per request.

### Dyn compatibility (formerly "object safety")

Not every trait can be made into a trait object. A trait is **dyn compatible** (the term used since 2024; older texts and error messages say *object safe*) when the compiler can build a vtable for it. The main rules:

- Methods must not have **generic type parameters** (a vtable has one entry per method, not one per instantiation).
- Methods must not use `Self` by value in arguments or return types (the concrete type, and its size, are unknown behind `dyn`), except through a pointer like `&self` or `Box<Self>`.
- No associated constants, and no associated functions without a receiver (no `fn new() -> Self`).
- The trait must not require `Self: Sized` (for example through the `Clone` supertrait, whose `clone` returns `Self`).

A method that breaks the rules can be excluded from the vtable with `where Self: Sized`; it is then callable on concrete types but not on `dyn Trait`.

```rust
// file: errors/src/bin/dyn_incompatible.rs
// ❌ does not compile
trait Store {
    fn get(&self, key: &str) -> Option<String>;
    fn put<V: ToString>(&mut self, key: &str, value: V); // generic method
    fn duplicate(&self) -> Self; // returns Self by value
}

fn use_store(_s: &dyn Store) {}

fn main() {}
```

```console
$ cd errors
$ cargo build -q --bin dyn_incompatible
error[E0038]: the trait `Store` is not dyn compatible
 --> src/bin/dyn_incompatible.rs:9:19
  |
9 | fn use_store(_s: &dyn Store) {}
  |                   ^^^^^^^^^ `Store` is not dyn compatible
  |
note: for a trait to be dyn compatible it needs to allow building a vtable
      for more information, visit <https://doc.rust-lang.org/reference/items/traits.html#dyn-compatibility>
 --> src/bin/dyn_incompatible.rs:5:8
  |
3 | trait Store {
  |       ----- this trait is not dyn compatible...
4 |     fn get(&self, key: &str) -> Option<String>;
5 |     fn put<V: ToString>(&mut self, key: &str, value: V); // generic method
  |        ^^^ ...because method `put` has generic type parameters
6 |     fn duplicate(&self) -> Self; // returns Self by value
  |                            ^^^^ ...because method `duplicate` references the `Self` type in its return type
  = help: consider moving `put` to another trait
  = help: consider moving `duplicate` to another trait

For more information about this error, try `rustc --explain E0038`.
error: could not compile `errors` (bin "dyn_incompatible") due to 1 previous error
```

The fixed version: make the generic method take a trait object, and opt the `Self`-returning method out of the vtable.

```rust
// file: traits/src/bin/dyn_compatible.rs
use std::collections::HashMap;
use std::fmt::Display;

trait Store {
    fn get(&self, key: &str) -> Option<String>;
    fn put(&mut self, key: &str, value: &dyn Display); // no type parameter
    fn duplicate(&self) -> Self
    where
        Self: Sized; // excluded from the vtable
}

#[derive(Default, Clone)]
struct MemStore(HashMap<String, String>);

impl Store for MemStore {
    fn get(&self, key: &str) -> Option<String> {
        self.0.get(key).cloned()
    }
    fn put(&mut self, key: &str, value: &dyn Display) {
        self.0.insert(key.to_string(), value.to_string());
    }
    fn duplicate(&self) -> Self {
        self.clone()
    }
}

fn fill(s: &mut dyn Store) {
    s.put("answer", &42);
    s.put("name", &"ferris");
}

fn main() {
    let mut m = MemStore::default();
    fill(&mut m);
    let copy = m.duplicate(); // fine on the concrete type
    let d: &dyn Store = &copy;
    println!("{:?} {:?} {:?}", d.get("answer"), d.get("name"), d.get("x"));
}
```

```console
$ cd traits
$ cargo run -q --bin dyn_compatible
Some("42") Some("ferris") None
```

Generic methods in traits are a common reason a trait cannot be used with `dyn`. If you design a trait that users may want as a trait object, keep its methods non-generic (taking `&dyn Trait` or `impl Trait` arguments inside a `where Self: Sized` method).

`async fn` in traits (stable since 1.75) also makes a trait not dyn-compatible today; [guide 05](05-concurrency-and-async.md) shows the workarounds.

### Extra bounds: `dyn Trait + Send + 'static`

A trait object type can add **auto traits** (`Send`, `Sync`, `Unpin`) and a **lifetime bound**: `Box<dyn Fn() + Send + 'static>` is a boxed closure that can be sent to another thread and borrows nothing short-lived. When you write no lifetime, defaults apply: `Box<dyn Trait>` means `Box<dyn Trait + 'static>`, and `&'a dyn Trait` means `&'a (dyn Trait + 'a)`. That is why storing a closure that borrows a local in a `Box<dyn Fn()>` fails with "borrowed value does not live long enough": write `Box<dyn Fn() + 'a>` to allow it.

### Upcasting to a supertrait (Rust 1.86)

Since Rust 1.86, a trait object coerces to a trait object of one of its **supertraits**: `&dyn Entity` → `&dyn Named`, `Box<dyn Entity>` → `Box<dyn Debug>`. The vtable of the subtrait contains pointers to the supertrait vtables. Before 1.86 you had to add a helper method like `fn as_named(&self) -> &dyn Named` to every implementation.

```rust
// file: traits/src/bin/upcasting.rs
use std::any::Any;
use std::fmt::Debug;

trait Named {
    fn name(&self) -> String;
}

trait Entity: Named + Debug + Any {
    fn id(&self) -> u32;
}

#[derive(Debug)]
struct User(u32, &'static str);
#[derive(Debug)]
struct Robot(u32);

impl Named for User {
    fn name(&self) -> String {
        self.1.to_string()
    }
}
impl Entity for User {
    fn id(&self) -> u32 {
        self.0
    }
}
impl Named for Robot {
    fn name(&self) -> String {
        format!("robot-{}", self.0)
    }
}
impl Entity for Robot {
    fn id(&self) -> u32 {
        self.0
    }
}

fn greet(n: &dyn Named) -> String {
    format!("hello {}", n.name())
}

fn main() {
    let all: Vec<Box<dyn Entity>> = vec![Box::new(User(1, "ann")), Box::new(Robot(2))];
    for e in &all {
        let as_named: &dyn Named = e.as_ref(); // upcast &dyn Entity -> &dyn Named
        println!("{} | {}", e.id(), greet(as_named));
    }

    // Upcast a Box, then to Any to recover the concrete type (downcasting)
    for e in all {
        let dbg: &dyn Debug = &*e; // upcast to Debug
        print!("{dbg:?}: ");
        let any: Box<dyn Any> = e; // upcast to Any (Entity: Any)
        match any.downcast::<User>() {
            Ok(user) => println!("a User named {}", user.1),
            Err(_) => println!("not a User"),
        }
    }
}
```

```console
$ cd traits
$ cargo run -q --bin upcasting
1 | hello ann
2 | hello robot-2
User(1, "ann"): a User named ann
Robot(2): not a User
```

`Any` gives run-time type information for `'static` types: `downcast_ref::<T>()`, `downcast_mut`, `Box<dyn Any>::downcast`, and `TypeId`. Use it sparingly (plugin registries, type maps). Needing it often is a sign that an enum would serve better.

### The enum alternative

When the set of types is **closed** (you know all variants and own the code), an enum is often better than a trait object: no allocation, no indirection, exhaustive `match`, and easy pattern matching. Trait objects win when the set is **open** (users or other crates add types) or when variants have very different sizes.

```rust
// file: traits/src/bin/enum_vs_dyn.rs
enum Shape {
    Circle(f64),
    Rect(f64, f64),
}

impl Shape {
    fn area(&self) -> f64 {
        match self {
            Shape::Circle(r) => std::f64::consts::PI * r * r,
            Shape::Rect(w, h) => w * h,
        }
    }
}

fn main() {
    let shapes = vec![Shape::Circle(1.0), Shape::Rect(2.0, 3.0)]; // no Box needed
    let total: f64 = shapes.iter().map(Shape::area).sum();
    println!("{total:.2} ({} bytes per shape)", std::mem::size_of::<Shape>());
}
```

```console
$ cd traits
$ cargo run -q --bin enum_vs_dyn
9.14 (24 bytes per shape)
```

| Closed set, you own all variants | Open set, extensible by others |
|---|---|
| `enum` + `match` | `trait` + `dyn Trait` |
| adding a variant: compiler finds every `match` to update | adding a type: no existing code changes |
| adding an operation: one new `match` | adding an operation: change the trait and every impl |

This is the classic "expression problem"; Rust gives you both tools.

---

## 6. Lifetimes in depth

A **lifetime** is the region of the program during which a reference is valid. Every reference has one. Most of the time the compiler infers lifetimes, as it did in [guide 01](01-language-basics-and-ownership.md). You write lifetime annotations when the compiler cannot infer how the lifetimes of several references relate: typically when a function returns a reference, or a struct stores one.

Lifetime annotations **do not change** how long anything lives. They are a contract that describes relationships ("the result lives no longer than both inputs"), which the borrow checker then verifies at every call site.

### The problem

```rust
// file: errors/src/bin/longest_no_lifetime.rs
// ❌ does not compile
fn longest(x: &str, y: &str) -> &str {
    if x.len() >= y.len() { x } else { y }
}

fn main() {
    println!("{}", longest("abc", "de"));
}
```

```console
$ cd errors
$ cargo build -q --bin longest_no_lifetime
error[E0106]: missing lifetime specifier
 --> src/bin/longest_no_lifetime.rs:3:33
  |
3 | fn longest(x: &str, y: &str) -> &str {
  |               ----     ----     ^ expected named lifetime parameter
  |
  = help: this function's return type contains a borrowed value, but the signature does not say whether it is borrowed from `x` or `y`
help: consider introducing a named lifetime parameter
  |
3 | fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
  |           ++++     ++          ++          ++

For more information about this error, try `rustc --explain E0106`.
error: could not compile `errors` (bin "longest_no_lifetime") due to 1 previous error
```

The returned reference comes from `x` or from `y`, depending on run-time data. To check callers, the compiler needs to know how the result's lifetime relates to the parameters, and the signature does not say.

### Lifetime annotations

A lifetime parameter is written `'a` (an apostrophe and a short name), declared in angle brackets like a type parameter, and used in reference types: `&'a T`, `&'a mut T`.

```rust
// file: traits/src/bin/longest.rs
// For some lifetime 'a, both inputs live at least as long as 'a,
// and the result is valid for 'a. In practice 'a becomes the
// *shorter* of the two input lifetimes at each call site.
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() >= y.len() { x } else { y }
}

// Only x is related to the result; y can have any unrelated lifetime.
fn first_of<'a>(x: &'a str, _y: &str) -> &'a str {
    x
}

fn main() {
    let s1 = String::from("long string");
    let result;
    {
        let s2 = String::from("xyz");
        result = longest(s1.as_str(), s2.as_str());
        println!("inside: {result}"); // fine: s2 still alive
    }

    let kept;
    {
        let temp = String::from("temporary");
        kept = first_of(&s1, &temp); // result tied only to s1
    }
    println!("after the block: {kept}"); // fine: temp's lifetime doesn't matter
}
```

```console
$ cd traits
$ cargo run -q --bin longest
inside: long string
after the block: long string
```

Using `result` of `longest` after the inner block would fail, even though at run time it points to `s1`: the signature promises only "valid as long as both inputs", and the compiler checks against the signature, not against the body.

```rust
// file: errors/src/bin/longest_too_short.rs
// ❌ does not compile
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() >= y.len() { x } else { y }
}

fn main() {
    let s1 = String::from("long string");
    let result;
    {
        let s2 = String::from("xyz");
        result = longest(s1.as_str(), s2.as_str());
    }
    println!("{result}");
}
```

```console
$ cd errors
$ cargo build -q --bin longest_too_short
error[E0597]: `s2` does not live long enough
  --> src/bin/longest_too_short.rs:12:39
   |
11 |         let s2 = String::from("xyz");
   |             -- binding `s2` declared here
12 |         result = longest(s1.as_str(), s2.as_str());
   |                                       ^^ borrowed value does not live long enough
13 |     }
   |     - `s2` dropped here while still borrowed
14 |     println!("{result}");
   |                ------ borrow later used here

For more information about this error, try `rustc --explain E0597`.
error: could not compile `errors` (bin "longest_too_short") due to 1 previous error
```

And the body must keep the promise. Returning something with an unrelated lifetime is rejected:

```rust
// file: errors/src/bin/lifetime_mismatch.rs
// ❌ does not compile
fn first_of<'a>(x: &'a str, y: &str) -> &'a str {
    if x.is_empty() { y } else { x }
}

fn main() {
    println!("{}", first_of("", "b"));
}
```

```console
$ cd errors
$ cargo build -q --bin lifetime_mismatch
error[E0621]: explicit lifetime required in the type of `y`
 --> src/bin/lifetime_mismatch.rs:4:23
  |
4 |     if x.is_empty() { y } else { x }
  |                       ^ lifetime `'a` required
  |
help: add explicit lifetime `'a` to the type of `y`
  |
3 | fn first_of<'a>(x: &'a str, y: &'a str) -> &'a str {
  |                                 ++

For more information about this error, try `rustc --explain E0621`.
error: could not compile `errors` (bin "lifetime_mismatch") due to 1 previous error
```

### Lifetime elision rules

In most functions you write no lifetimes at all, because the compiler applies three **elision rules** to fill them in:

1. Each reference parameter gets its own lifetime: `fn f(x: &str, y: &str)` becomes `fn f<'a, 'b>(x: &'a str, y: &'b str)`.
2. If there is **exactly one** input lifetime, it is assigned to all output references: `fn f(x: &str) -> &str` becomes `fn f<'a>(x: &'a str) -> &'a str`.
3. If there is a `&self` or `&mut self` parameter, the lifetime of `self` is assigned to all output references.

If the rules leave an output lifetime undetermined, you get E0106 and must write it yourself.

| You write | The compiler reads |
|---|---|
| `fn len(s: &str) -> usize` | `fn len<'a>(s: &'a str) -> usize` |
| `fn trim(s: &str) -> &str` | `fn trim<'a>(s: &'a str) -> &'a str` |
| `fn get(&self, key: &str) -> &V` | `fn get<'a, 'b>(&'a self, key: &'b str) -> &'a V` |
| `fn pick(a: &str, b: &str) -> &str` | error E0106: two input lifetimes, no `self` |
| `fn new(s: &str) -> Parser<'_>` | `fn new<'a>(s: &'a str) -> Parser<'a>` |

Rule 3 is usually right, but not always. If a method returns something borrowed from an *argument* rather than from `self`, you must annotate:

```rust
// file: traits/src/bin/elision_method.rs
struct Matcher {
    prefix: String,
}

impl Matcher {
    // Elided: the result borrows from self (rule 3)
    fn prefix(&self) -> &str {
        &self.prefix
    }

    // The result borrows from `text`, not from self: say so explicitly.
    fn rest<'t>(&self, text: &'t str) -> Option<&'t str> {
        text.strip_prefix(self.prefix.as_str())
    }
}

fn main() {
    let rest;
    {
        let m = Matcher { prefix: "cmd:".into() };
        println!("prefix = {}", m.prefix());
        rest = m.rest("cmd:run"); // the matcher can be dropped; the result borrows the literal
    }
    println!("{rest:?}");
}
```

```console
$ cd traits
$ cargo run -q --bin elision_method
prefix = cmd:
Some("run")
```

### The anonymous lifetime `'_` and the `mismatched_lifetime_syntaxes` lint

`'_` means "an elided lifetime here, please infer it". Use it in types that have lifetime parameters, so readers can see that a borrow is involved: `Parser<'_>`, `std::slice::Iter<'_, T>`, `fmt::Formatter<'_>`. Since Rust 1.89 the compiler warns (lint `mismatched_lifetime_syntaxes`) when a signature hides a lifetime in one place and shows it in another, because such signatures hide the fact that the result borrows from an argument:

```rust
// file: traits/src/bin/hidden_lifetime.rs
fn evens(v: &[i32]) -> std::iter::StepBy<std::slice::Iter<i32>> {
    v.iter().step_by(2)
}

fn main() {
    let data = [1, 2, 3, 4, 5];
    println!("{:?}", evens(&data).collect::<Vec<_>>());
}
```

```console
$ cd traits
$ cargo run -q --bin hidden_lifetime
warning: hiding a lifetime that's elided elsewhere is confusing
 --> src/bin/hidden_lifetime.rs:2:13
  |
2 | fn evens(v: &[i32]) -> std::iter::StepBy<std::slice::Iter<i32>> {
  |             ^^^^^^                       ^^^^^^^^^^^^^^^^^^^^^ the same lifetime is hidden here
  |             |
  |             the lifetime is elided here
  |
  = help: the same lifetime is referred to in inconsistent ways, making the signature confusing
  = note: `#[warn(mismatched_lifetime_syntaxes)]` on by default
help: use `'_` for type paths
  |
2 | fn evens(v: &[i32]) -> std::iter::StepBy<std::slice::Iter<'_, i32>> {
  |                                                           +++

[1, 3, 5]
```

### Structs that hold references

A struct that stores a reference needs a lifetime parameter, and an instance of the struct cannot outlive the data it borrows. This is how zero-copy parsers, views and iterators work.

```rust
// file: traits/src/bin/struct_lifetimes.rs
// A tokenizer that hands out slices of the input without copying.
struct Tokens<'src> {
    rest: &'src str,
}

impl<'src> Tokens<'src> {
    fn new(input: &'src str) -> Self {
        Tokens { rest: input }
    }

    // Returns &'src str, NOT tied to &mut self: tokens outlive the tokenizer.
    fn next_token(&mut self) -> Option<&'src str> {
        let s = self.rest.trim_start();
        if s.is_empty() {
            return None;
        }
        let end = s.find(char::is_whitespace).unwrap_or(s.len());
        let (tok, rest) = s.split_at(end);
        self.rest = rest;
        Some(tok)
    }
}

// A struct with two references that may have different lifetimes
struct Highlight<'text, 'style> {
    text: &'text str,
    style: &'style str,
}

impl Highlight<'_, '_> {
    fn render(&self) -> String {
        format!("<{}>{}</{}>", self.style, self.text, self.style)
    }
}

fn main() {
    let input = String::from("let x = 42 ;");
    let all: Vec<&str>;
    {
        let mut t = Tokens::new(&input);
        let mut v = Vec::new();
        while let Some(tok) = t.next_token() {
            v.push(tok);
        }
        all = v;
    } // the tokenizer is gone, the tokens (borrowing `input`) remain
    println!("{all:?}");

    let style = String::from("b");
    let h = Highlight { text: all[1], style: &style };
    println!("{}", h.render());
}
```

```console
$ cd traits
$ cargo run -q --bin struct_lifetimes
["let", "x", "=", "42", ";"]
<b>x</b>
```

If `next_token` were declared `fn next_token(&mut self) -> Option<&str>`, elision rule 3 would tie each token to the `&mut self` borrow: you could not call `next_token` again while holding a token, and the `while let` loop above would not compile. Choosing which lifetime an output borrows from is the main design decision with lifetimes.

A struct holding a reference is the wrong tool when the struct must outlive the place where the data was created (for example, a config object built from a file and passed around the program). Then own the data (`String`), or use `Rc<str>` / `Arc<str>` to share it ([guide 03](03-std-collections-errors-io.md)). The "self-referential struct" (a struct holding both a `String` and a `&str` into it) is not expressible with plain references; store indexes instead, or see `Pin` in [guide 05](05-concurrency-and-async.md).

### `'static`

`'static` is the lifetime of the whole program run. It shows up in two forms, with different meanings:

- `&'static T` is a reference valid until the program ends: string literals (`&'static str`, stored in the binary), references to `static` items, and memory leaked on purpose (`Box::leak`).
- `T: 'static` is a **bound** that means "`T` contains no references shorter than `'static`". Every **owned** type satisfies it: `String`, `Vec<u8>`, `i32`, `Box<dyn Error>`. It does *not* mean "lives forever". `thread::spawn` and `Box<dyn Any>` require it, because they cannot know how long the value will be kept.

```rust
// file: traits/src/bin/static_lifetime.rs
use std::fmt::Debug;

static BANNER: &str = "v1.0"; // a 'static reference to static data

fn keep<T: Debug + 'static>(value: T) -> Box<dyn Debug> {
    Box::new(value) // Box<dyn Debug> means Box<dyn Debug + 'static>
}

fn make_static_str() -> &'static str {
    let s = String::from("leaked on purpose");
    Box::leak(s.into_boxed_str()) // never freed: use for program-lifetime data only
}

fn main() {
    let literal: &'static str = "in the binary";
    let owned = String::from("owned");
    let boxes = vec![keep(owned), keep(42), keep(literal), keep(vec![1, 2])]; // all 'static
    println!("{boxes:?} {BANNER} {}", make_static_str());
}
```

```console
$ cd traits
$ cargo run -q --bin static_lifetime
["owned", 42, "in the binary", [1, 2]] v1.0 leaked on purpose
```

A reference to a local does not satisfy `T: 'static`, and the error says so:

```rust
// file: errors/src/bin/not_static.rs
// ❌ does not compile
use std::fmt::Debug;

fn keep<T: Debug + 'static>(value: T) -> Box<dyn Debug> {
    Box::new(value)
}

fn main() {
    let local = String::from("local");
    let b = keep(&local);
    println!("{b:?}");
}
```

```console
$ cd errors
$ cargo build -q --bin not_static
error[E0597]: `local` does not live long enough
  --> src/bin/not_static.rs:11:18
   |
10 |     let local = String::from("local");
   |         ----- binding `local` declared here
11 |     let b = keep(&local);
   |             -----^^^^^^-
   |             |    |
   |             |    borrowed value does not live long enough
   |             argument requires that `local` is borrowed for `'static`
12 |     println!("{b:?}");
13 | }
   | - `local` dropped here while still borrowed
   |
note: requirement that the value outlives `'static` introduced here
  --> src/bin/not_static.rs:5:20
   |
 5 | fn keep<T: Debug + 'static>(value: T) -> Box<dyn Debug> {
   |                    ^^^^^^^

For more information about this error, try `rustc --explain E0597`.
error: could not compile `errors` (bin "not_static") due to 1 previous error
```

Fix: pass an owned value (`keep(local)` or `keep(local.clone())`), or relax the bound to a named lifetime (`fn keep<'a, T: Debug + 'a>(v: T) -> Box<dyn Debug + 'a>`).

### Lifetime bounds: `T: 'a` and `'a: 'b`

- `'a: 'b` reads "`'a` outlives `'b`": `'a` lasts at least as long as `'b`.
- `T: 'a` means all references inside `T` outlive `'a`. A struct that holds a `&'a T` needs it, and since 2018 the compiler infers it from the fields, so you rarely write it on structs.

```rust
// file: traits/src/bin/lifetime_bounds.rs
// A reference to a reference: the inner data must outlive the outer borrow.
fn first_char<'outer, 'inner: 'outer>(r: &'outer &'inner str) -> &'inner str {
    &r[..1] // the result borrows the inner str, so it can outlive `r`
}

// T: 'a is implied by the field type &'a T
struct Wrapper<'a, T> {
    item: &'a T,
}

impl<'a, T: std::fmt::Debug> Wrapper<'a, T> {
    fn show(&self) -> String {
        format!("{:?}", self.item)
    }
}

fn main() {
    let text: &str = "hello";
    let c;
    {
        let r = &text; // short-lived outer reference
        c = first_char(r);
    }
    println!("{c}");
    let n = vec![1, 2];
    println!("{}", Wrapper { item: &n }.show());
}
```

```console
$ cd traits
$ cargo run -q --bin lifetime_bounds
h
[1, 2]
```

### Variance, briefly

**Subtyping** in Rust exists only for lifetimes: if `'long: 'short`, then `&'long str` can be used where `&'short str` is expected. **Variance** says how that carries through generic types:

| Type | Variance in `'a` | Variance in `T` | Meaning |
|---|---|---|---|
| `&'a T` | covariant | covariant | a longer-lived reference can stand in for a shorter one |
| `&'a mut T` | covariant | **invariant** | `T` must match exactly, because you could write through it |
| `Box<T>`, `Vec<T>`, `Option<T>` | — | covariant | they own `T` |
| `Cell<T>`, `RefCell<T>`, `Mutex<T>`, `UnsafeCell<T>` | — | **invariant** | interior mutability is "writable" |
| `fn(T) -> U` | — | **contravariant** in `T`, covariant in `U` | a function accepting more can stand in for one accepting less |
| `*const T` / `*mut T` | — | covariant / invariant | like `&` / `&mut` |
| `PhantomData<T>` | — | covariant | marks "acts as if it owns a `T`" ([section 10](#10-advanced-types)) |

Why invariance matters: if `&mut &'static str` could be treated as `&mut &'short str`, you could store a short-lived string in a place that promises `'static`:

```rust
// file: errors/src/bin/invariance.rs
// ❌ does not compile
fn store<'a>(slot: &mut &'a str, value: &'a str) {
    *slot = value;
}

fn main() {
    let mut forever: &'static str = "static";
    {
        let local = String::from("short-lived");
        store(&mut forever, &local); // 'a would have to be 'static
    }
    println!("{forever}");
}
```

```console
$ cd errors
$ cargo build -q --bin invariance
error[E0597]: `local` does not live long enough
  --> src/bin/invariance.rs:11:29
   |
 8 |     let mut forever: &'static str = "static";
   |                      ------------ type annotation requires that `local` is borrowed for `'static`
 9 |     {
10 |         let local = String::from("short-lived");
   |             ----- binding `local` declared here
11 |         store(&mut forever, &local); // 'a would have to be 'static
   |                             ^^^^^^ borrowed value does not live long enough
12 |     }
   |     - `local` dropped here while still borrowed

For more information about this error, try `rustc --explain E0597`.
error: could not compile `errors` (bin "invariance") due to 1 previous error
```

Because `&mut &'a str` is invariant in `'a`, the compiler had to pick `'a = 'static`, which `local` cannot provide. You mostly meet variance through errors like this one or "lifetime may not live long enough" around `&mut` and `Cell`. The Rustonomicon (see references) has the full rules.

### Higher-ranked trait bounds: `for<'a>`

Sometimes a bound must hold **for every** lifetime, not for one particular lifetime chosen by the caller. The typical case is a closure parameter that will be called with references to data created *inside* the function: no lifetime the caller could name would fit. The syntax is `for<'a>`, a **higher-ranked trait bound** (HRTB).

```rust
// file: traits/src/bin/hrtb.rs
// F must work for references of ANY lifetime, because we call it with
// references to a local String that the caller cannot name.
fn apply_to_local<F>(f: F) -> usize
where
    F: for<'a> Fn(&'a str) -> &'a str,
{
    let local = String::from("  padded  ");
    f(&local).len()
}

// For Fn traits, elision writes the for<'a> for you: this is the same bound.
fn apply_short<F: Fn(&str) -> &str>(f: F) -> String {
    let local = String::from("hello world");
    f(&local).to_string()
}

// HRTB outside closures: "for every lifetime 'a, &'a C can be iterated
// and yields &'a i32" — lets us iterate a borrowed collection generically.
fn total<C>(c: &C) -> i32
where
    for<'a> &'a C: IntoIterator<Item = &'a i32>,
{
    c.into_iter().sum()
}

fn main() {
    println!("{}", apply_to_local(|s| s.trim()));
    println!("{}", apply_short(|s| s.split(' ').next().unwrap_or("")));
    let v = vec![1, 2, 3];
    let arr = [10, 20];
    println!("{} {}", total(&v), total(&arr));
}
```

```console
$ cd traits
$ cargo run -q --bin hrtb
6
hello
6 30
```

You will rarely write `for<'a>` by hand except in the `IntoIterator`-on-references pattern above and in trait-heavy library code; for `Fn` bounds, elision inserts it.

### Common lifetime errors

| Error | Typical cause | Fix |
|---|---|---|
| E0106 missing lifetime specifier | returning a reference with two or zero input references | add `'a` linking output to the right input; or return owned data |
| E0597 does not live long enough | a reference outlives its value | widen the value's scope; store owned data |
| E0515 cannot return reference to local variable | returning `&local` or `&local[..]` | return the owned value |
| *lifetime may not live long enough* | the body returns a reference with a different lifetime than the signature promises; invariance through `&mut` | fix the signature (`'a` on the right parameter); split lifetimes `'a`, `'b` |
| E0521 borrowed data escapes outside of function / method | storing an argument reference in a longer-lived place (`self`, a `'static` container, a spawned thread) | require the right lifetime (`&'a`, `T: 'static`) or clone into owned data |
| E0716 temporary value dropped while borrowed | reference into a temporary | `let` the temporary first |
| *argument requires that X is borrowed for `'static`* | passing a borrow to something that needs `T: 'static` (threads, `Box<dyn Trait>`) | move owned data in; `Arc`; scoped threads ([guide 05](05-concurrency-and-async.md)) |

---

## 7. Closures

A **closure** is an anonymous function that can **capture** variables from the scope where it is created. Closures are used everywhere: iterator adapters, sorting keys, callbacks, threads, lazy defaults (`unwrap_or_else`).

### Syntax and type inference

```rust
// file: traits/src/bin/closure_syntax.rs
fn main() {
    // Full form and shorter forms
    let add_full = |a: i32, b: i32| -> i32 { a + b };
    let add = |a, b| a + b; // types inferred from the first use
    let square = |x: i64| x * x;
    let answer = || 42; // no parameters
    let shout = |s: &str| {
        let upper = s.to_uppercase(); // block body
        format!("{upper}!")
    };
    println!("{} {} {} {} {}", add_full(1, 2), add(3, 4), square(5), answer(), shout("hi"));

    // Capturing from the environment
    let factor = 3;
    let scale = |x: i32| x * factor; // borrows `factor`
    println!("{:?}", [1, 2, 3].map(scale));

    // Every closure has its own unique, unnameable type, even if two closures
    // look identical. A closure's parameter types are fixed after the first use.
    let id = |x| x;
    let n = id(5);
    // let s = id("text"); // error[E0308]: mismatched types: expected integer, found `&str`
    println!("{n}");

    // A closure that captures nothing coerces to a plain function pointer
    let f: fn(i32) -> i32 = |x| x + 1;
    println!("{}", f(1));
}
```

```console
$ cd traits
$ cargo run -q --bin closure_syntax
3 7 25 42 HI!
[3, 6, 9]
5
2
```

### Capture modes

A closure captures each variable in the least demanding way its body allows:

1. **by shared reference** (`&T`) if it only reads it;
2. **by mutable reference** (`&mut T`) if it modifies it;
3. **by value** (moves it in) if it consumes it (passes it by value, returns it, drops it).

The capture lasts as long as the closure exists, and the normal borrowing rules apply to it:

```rust
// file: traits/src/bin/captures.rs
fn main() {
    // 1. Shared borrow: other shared uses are fine meanwhile
    let list = vec![1, 2, 3];
    let print = || println!("list = {list:?}");
    println!("before: {list:?}");
    print();
    println!("after: {list:?}");

    // 2. Mutable borrow: the closure must be `mut`, and nothing else may
    //    use `count` while the closure is alive
    let mut count = 0;
    let mut inc = || count += 1;
    inc();
    inc();
    // println!("{count}"); // here: E0502, `count` is mutably borrowed by `inc`
    inc();
    println!("count = {count}"); // fine: `inc` is no longer used

    // 3. By value: the body consumes `name` (drop takes ownership)
    let name = String::from("Ferris");
    let consume = || {
        let owned = name; // moves the String into the closure body
        owned.len()
    };
    println!("{}", consume());
    // println!("{name}"); // E0382: value moved into closure

    // Edition 2021+: closures capture individual fields, not the whole struct
    struct Player {
        name: String,
        score: u32,
    }
    let mut p = Player { name: "ann".into(), score: 0 };
    let mut bump = || p.score += 10; // captures only p.score mutably
    println!("name still readable: {}", p.name); // fine: p.name not captured
    bump();
    println!("{} {}", p.name, p.score);
}
```

```console
$ cd traits
$ cargo run -q --bin captures
before: [1, 2, 3]
list = [1, 2, 3]
after: [1, 2, 3]
count = 3
6
name still readable: ann
ann 10
```

Uncommenting the `println!("{count}")` line gives the familiar borrow error, now pointing at the closure:

```rust
// file: errors/src/bin/closure_borrow.rs
// ❌ does not compile
fn main() {
    let mut count = 0;
    let mut inc = || count += 1;
    inc();
    println!("{count}");
    inc();
}
```

```console
$ cd errors
$ cargo build -q --bin closure_borrow
error[E0502]: cannot borrow `count` as immutable because it is also borrowed as mutable
 --> src/bin/closure_borrow.rs:7:16
  |
5 |     let mut inc = || count += 1;
  |                   -- ----- first borrow occurs due to use of `count` in closure
  |                   |
  |                   mutable borrow occurs here
6 |     inc();
7 |     println!("{count}");
  |                ^^^^^ immutable borrow occurs here
8 |     inc();
  |     --- mutable borrow later used here

For more information about this error, try `rustc --explain E0502`.
error: could not compile `errors` (bin "closure_borrow") due to 1 previous error
```

### `move` closures

`move` before the parameter list forces every captured variable to be captured **by value**: moved in (or copied, for `Copy` types). You need it when the closure must outlive the current scope: returned from a function, stored in a struct, sent to another thread.

```rust
// file: traits/src/bin/move_closures.rs
use std::thread;

fn make_counter() -> impl FnMut() -> u32 {
    let mut count = 0; // moved into the closure; lives as long as the closure
    move || {
        count += 1;
        count
    }
}

fn main() {
    let mut c1 = make_counter();
    let mut c2 = make_counter();
    println!("{} {} {} | {}", c1(), c1(), c1(), c2());

    // Threads need `move`: the new thread may outlive this function's locals.
    let data = vec![1, 2, 3];
    let handle = thread::spawn(move || data.iter().sum::<i32>());
    println!("sum from thread: {}", handle.join().unwrap());
    // `data` was moved; it's no longer available here.

    // move copies Copy values: the original stays usable
    let x = 10;
    let add_x = move |y: i32| x + y;
    println!("{} {}", add_x(1), x);

    // To move only SOME things, borrow the others explicitly before the closure
    let config = String::from("cfg");
    let owned = String::from("owned");
    let config_ref = &config;
    let f = move || format!("{config_ref} + {owned}"); // moves the reference and `owned`
    println!("{} | config still here: {config}", f());
}
```

```console
$ cd traits
$ cargo run -q --bin move_closures
1 2 3 | 1
sum from thread: 6
11 10
cfg + owned | config still here: cfg
```

Without `move`, `thread::spawn(|| data.iter().sum())` fails with E0373 "closure may outlive the current function, but it borrows `data`", and the help text suggests `move`. Threads are covered in [guide 05](05-concurrency-and-async.md).

### `Fn`, `FnMut` and `FnOnce`

Every closure implements one or more of three traits, depending on what its body does with captured values (not on how they were captured):

| Trait | Call through | Body may | Can be called |
|---|---|---|---|
| `FnOnce` | `self` (by value) | move captured values out | once |
| `FnMut` | `&mut self` | modify captured values | many times, not concurrently |
| `Fn` | `&self` | only read captured values | many times, also concurrently |

Every closure is `FnOnce`. A closure that does not move captured values out is also `FnMut`. One that also does not mutate them is also `Fn`. So `Fn` is the most capable for the *caller*, and `FnOnce` the most permissive for the *closure*. When you accept a closure, ask for the weakest trait you need: `FnOnce` if you call it once (like `Option::unwrap_or_else`), `FnMut` if you call it repeatedly from one place (like `Iterator::for_each`), `Fn` if you need to call it through a shared reference or from several threads.

```rust
// file: traits/src/bin/fn_traits.rs
fn call_once<F: FnOnce() -> String>(f: F) -> String {
    f() // f is consumed
}

fn call_twice_mut<F: FnMut()>(mut f: F) {
    f();
    f();
}

fn call_twice<F: Fn(i32) -> i32>(f: F) -> (i32, i32) {
    (f(1), f(2))
}

fn main() {
    let greeting = String::from("hello");
    // FnOnce only: returns the captured String by value
    let give_away = move || greeting;
    println!("{}", call_once(give_away));
    // call_once(give_away); // E0382: use of moved value `give_away`

    // FnMut: mutates captured state
    let mut log = Vec::new();
    call_twice_mut(|| log.push("called"));
    println!("{log:?}");

    // Fn: only reads
    let offset = 100;
    println!("{:?}", call_twice(|x| x + offset));

    // An Fn closure can be passed where FnMut or FnOnce is expected...
    println!("{}", call_once(|| "from an Fn closure".to_string()));
    // ...and plain functions implement all three traits.
    fn double(x: i32) -> i32 {
        x * 2
    }
    println!("{:?}", call_twice(double));
}
```

```console
$ cd traits
$ cargo run -q --bin fn_traits
hello
["called", "called"]
(101, 102)
from an Fn closure
(2, 4)
```

Passing an `FnMut` closure where `Fn` is required is rejected, with a message that points at the mutation:

```rust
// file: errors/src/bin/fn_vs_fnmut.rs
// ❌ does not compile
fn call_twice<F: Fn()>(f: F) {
    f();
    f();
}

fn main() {
    let mut n = 0;
    call_twice(|| n += 1);
    println!("{n}");
}
```

```console
$ cd errors
$ cargo build -q --bin fn_vs_fnmut
error[E0594]: cannot assign to `n`, as it is a captured variable in a `Fn` closure
  --> src/bin/fn_vs_fnmut.rs:10:19
   |
 3 | fn call_twice<F: Fn()>(f: F) {
   |                           - change this to accept `FnMut` instead of `Fn`
...
 9 |     let mut n = 0;
   |         ----- `n` declared here, outside the closure
10 |     call_twice(|| n += 1);
   |     ---------- -- ^^^^^^ cannot assign
   |     |          |
   |     |          in this closure
   |     expects `Fn` instead of `FnMut`

For more information about this error, try `rustc --explain E0594`.
error: could not compile `errors` (bin "fn_vs_fnmut") due to 1 previous error
```

### Accepting, storing and returning closures

Each closure has its own type, so to use closures you either make the code generic over it, or erase the type behind `dyn Fn...`:

```rust
// file: traits/src/bin/closure_storage.rs
use std::collections::HashMap;

// 1. Generic parameter (static dispatch, inlined): the default choice
fn apply<F: Fn(i32) -> i32>(f: F, v: i32) -> i32 {
    f(v)
}

// 2. impl Trait in argument position: the same, shorter
fn apply_impl(f: impl Fn(i32) -> i32, v: i32) -> i32 {
    f(v)
}

// 3. Trait object reference: one compiled copy, dynamic call
fn apply_dyn(f: &dyn Fn(i32) -> i32, v: i32) -> i32 {
    f(v)
}

// Returning closures: impl Fn when there is one concrete closure type...
fn adder(n: i32) -> impl Fn(i32) -> i32 {
    move |x| x + n
}

// ...Box<dyn Fn> when different closures may be returned
fn operation(name: &str) -> Box<dyn Fn(i32, i32) -> i32> {
    match name {
        "add" => Box::new(|a, b| a + b),
        "mul" => Box::new(|a, b| a * b),
        other => {
            let msg = other.to_string();
            Box::new(move |_, _| panic!("unknown op {msg}"))
        }
    }
}

// Storing a closure in a struct with a generic parameter: a memoizing cache
struct Cached<F: Fn(u64) -> u64> {
    func: F,
    values: HashMap<u64, u64>,
    calls: u32,
}

impl<F: Fn(u64) -> u64> Cached<F> {
    fn new(func: F) -> Self {
        Cached { func, values: HashMap::new(), calls: 0 }
    }
    fn get(&mut self, arg: u64) -> u64 {
        if let Some(&v) = self.values.get(&arg) {
            return v;
        }
        self.calls += 1;
        let v = (self.func)(arg); // parentheses: call the field, not a method
        self.values.insert(arg, v);
        v
    }
}

// Storing many different closures: Vec<Box<dyn FnMut>>
struct EventBus {
    handlers: Vec<Box<dyn FnMut(&str)>>,
}

impl EventBus {
    fn subscribe(&mut self, h: impl FnMut(&str) + 'static) {
        self.handlers.push(Box::new(h));
    }
    fn emit(&mut self, event: &str) {
        for h in self.handlers.iter_mut() {
            h(event);
        }
    }
}

fn main() {
    let k = 10;
    println!("{} {} {}", apply(|x| x + k, 1), apply_impl(|x| x * k, 2), apply_dyn(&|x| x - k, 3));

    let add5 = adder(5);
    println!("{} {}", add5(1), operation("mul")(6, 7));

    let mut slow_square = Cached::new(|x| x * x);
    let results = [slow_square.get(4), slow_square.get(4), slow_square.get(5)];
    println!("{results:?} computed {} times", slow_square.calls);

    let mut bus = EventBus { handlers: Vec::new() };
    let mut seen = 0;
    bus.subscribe(|e| println!("logger: {e}"));
    bus.subscribe(move |e| {
        seen += 1;
        println!("counter: {e} is event #{seen}");
    });
    bus.emit("start");
    bus.emit("stop");
}
```

```console
$ cd traits
$ cargo run -q --bin closure_storage
11 20 -7
6 42
[16, 16, 25] computed 2 times
logger: start
counter: start is event #1
logger: stop
counter: stop is event #2
```

The `+ 'static` in `subscribe` is the default lifetime of `Box<dyn FnMut(&str)>` made explicit: the stored handlers may not borrow locals. To allow borrowing handlers, give the bus a lifetime: `struct EventBus<'a> { handlers: Vec<Box<dyn FnMut(&str) + 'a>> }`.

### What a closure is, under the hood

The compiler turns each closure into an anonymous struct whose fields are the captured variables (or references to them), plus an implementation of `Fn`/`FnMut`/`FnOnce` whose `call` method is the closure body. So a closure's size is the size of its captures, and a closure that captures nothing is zero-sized:

```rust
// file: traits/src/bin/closure_size.rs
use std::mem::size_of_val;

fn main() {
    let a = 1u8;
    let big = [0u64; 8];
    let nothing = || 1;
    let by_ref = || a + 1; // captures &u8: one pointer
    let by_val = move || a + 1; // captures u8: one byte
    let array = move || big.len(); // captures the whole array by value
    let array_ref = || big.len(); // captures a reference
    println!("{} {} {} {} {}", size_of_val(&nothing), size_of_val(&by_ref), size_of_val(&by_val), size_of_val(&array), size_of_val(&array_ref));
    println!("{} {} {} {} {}", nothing(), by_ref(), by_val(), array(), array_ref());
}
```

```console
$ cd traits
$ cargo run -q --bin closure_size
0 8 1 64 8
1 2 2 8 8
```

That is also why generic closures are zero-cost: calling `f(x)` on a generic `F` is a direct call to a known function, which the optimizer can inline.

### Async closures (Rust 1.85)

Since Rust 1.85, `async |x| { ... }` is an **async closure**: calling it returns a future, and the future may borrow the closure's captured state. The matching traits are `AsyncFn`, `AsyncFnMut` and `AsyncFnOnce` (in the prelude). Before 1.85 people wrote `F: Fn(T) -> Fut, Fut: Future`, which cannot express a future that borrows from the closure.

Futures need an executor to run; real programs use Tokio ([guide 05](05-concurrency-and-async.md)). To keep this example dependency-free, it uses a minimal `block_on` that polls a future in a loop, which is only correct for futures that never actually wait:

```rust
// file: traits/src/bin/async_closures.rs
use std::future::Future;
use std::pin::pin;
use std::task::{Context, Poll, Waker};

// Toy executor: fine for futures that complete without waiting on I/O.
fn block_on<F: Future>(fut: F) -> F::Output {
    let mut fut = pin!(fut);
    let mut cx = Context::from_waker(Waker::noop());
    loop {
        if let Poll::Ready(v) = fut.as_mut().poll(&mut cx) {
            return v;
        }
    }
}

async fn fetch(id: u32) -> String {
    format!("item-{id}")
}

// Accept any async closure taking a u32
async fn fetch_all<F>(ids: &[u32], f: F) -> Vec<String>
where
    F: AsyncFn(u32) -> String,
{
    let mut out = Vec::new();
    for &id in ids {
        out.push(f(id).await);
    }
    out
}

fn main() {
    let prefix = String::from(">> ");
    // The async closure borrows `prefix` in the futures it returns.
    let labeled = async |id: u32| format!("{prefix}{}", fetch(id).await);
    println!("{:?}", block_on(fetch_all(&[1, 2, 3], labeled)));

    // AsyncFnMut: state mutated across calls
    let mut total = 0;
    let mut add = async |n: u32| total += n;
    block_on(async {
        add(5).await;
        add(7).await;
    });
    println!("total = {total}");
}
```

```console
$ cd traits
$ cargo run -q --bin async_closures
[">> item-1", ">> item-2", ">> item-3"]
total = 12
```

---

## 8. Iterators in depth

An **iterator** produces a sequence of values, one at a time. Iterators are how idiomatic Rust loops, transforms and aggregates data, and thanks to generics and closures they compile to the same machine code as a hand-written loop.

### The `Iterator` trait

The whole trait rests on one required method:

```rust
pub trait Iterator {
    type Item; // the type of the elements
    fn next(&mut self) -> Option<Self::Item>; // Some(next value), or None when finished
    // ... about 75 provided methods: map, filter, sum, collect, ...
}
```

A `for` loop is sugar for calling `next` until it returns `None`. `for x in v { body }` becomes, roughly:

```rust
// file: traits/src/bin/for_desugar.rs
fn main() {
    let v = vec!["a", "b", "c"];

    // What `for x in v.iter() { ... }` does:
    let mut it = IntoIterator::into_iter(v.iter());
    while let Some(x) = it.next() {
        print!("{x} ");
    }
    println!();

    // Calling next() by hand
    let mut it = v.iter();
    println!("{:?} {:?} {:?} {:?} {:?}", it.next(), it.next(), it.next(), it.next(), it.next());
}
```

```console
$ cd traits
$ cargo run -q --bin for_desugar
a b c
Some("a") Some("b") Some("c") None None
```

### Three ways to iterate a collection

| Call | `for` form | Yields | The collection afterwards |
|---|---|---|---|
| `v.iter()` | `for x in &v` | `&T` | unchanged, still usable |
| `v.iter_mut()` | `for x in &mut v` | `&mut T` | modified in place |
| `v.into_iter()` | `for x in v` | `T` (owned) | consumed (moved) |

```rust
// file: traits/src/bin/iter_kinds.rs
fn main() {
    let mut names = vec![String::from("ann"), String::from("bob")];

    for n in &names {
        // n: &String
        print!("{} ", n.len());
    }
    println!();

    for n in &mut names {
        // n: &mut String
        n.push('!');
    }
    println!("{names:?}");

    for n in names {
        // n: String, moved out of the vector
        let owned: String = n;
        print!("{} ", owned.to_uppercase());
    }
    println!();
    // `names` is gone here: the for loop consumed it.

    // Arrays iterate by value since edition 2021; slices yield references
    let arr = [1, 2, 3];
    let doubled: Vec<i32> = arr.into_iter().map(|x| x * 2).collect(); // x: i32
    let refs: Vec<&i32> = arr.iter().collect(); // &i32
    println!("{doubled:?} {refs:?}");
}
```

```console
$ cd traits
$ cargo run -q --bin iter_kinds
3 3
["ann!", "bob!"]
ANN! BOB!
[2, 4, 6] [1, 2, 3]
```

### Adapters are lazy, consumers are eager

**Adapters** (`map`, `filter`, `zip`, ...) take an iterator and return a new iterator. They do no work by themselves. **Consumers** (`sum`, `collect`, `count`, `for_each`, `find`, ...) call `next` repeatedly and produce a result. Nothing happens until a consumer runs:

```rust
// file: traits/src/bin/laziness.rs
fn main() {
    let v = vec![1, 2, 3, 4, 5, 6];

    let pipeline = v
        .iter()
        .map(|x| {
            println!("  map {x}");
            x * 10
        })
        .filter(|x| {
            println!("  filter {x}");
            x % 20 == 0
        });
    println!("pipeline built, nothing ran yet");

    // take(2) stops pulling after two results: elements 5 and 6 are never touched
    let first_two: Vec<i32> = pipeline.take(2).collect();
    println!("{first_two:?}");

    // Each element flows through the whole chain before the next one starts.
    // An iterator that is never consumed is flagged by the compiler:
    // `v.iter().map(|x| x * 2);` -> warning: unused `Map` that must be used
}
```

```console
$ cd traits
$ cargo run -q --bin laziness
pipeline built, nothing ran yet
  map 1
  filter 10
  map 2
  filter 20
  map 3
  filter 30
  map 4
  filter 40
[20, 40]
```

Laziness is what makes long chains cheap: no intermediate vectors are built, and consumers like `find`, `any` and `take` stop early. It also means side effects in closures happen in element order, interleaved across the chain, not stage by stage.

### Adapters

```rust
// file: traits/src/bin/adapters.rs
fn main() {
    let nums = [3, 1, 4, 1, 5, 9, 2, 6];
    let words = ["apple", "bob", "kayak", "rust"];

    // map / filter / filter_map
    let squares: Vec<i32> = nums.iter().map(|x| x * x).collect();
    let evens: Vec<&i32> = nums.iter().filter(|x| **x % 2 == 0).collect();
    let parsed: Vec<i32> = ["1", "x", "3"].iter().filter_map(|s| s.parse().ok()).collect();
    println!("{squares:?} {evens:?} {parsed:?}");

    // enumerate / zip / chain / rev
    for (i, w) in words.iter().enumerate().skip(2) {
        print!("{i}={w} ");
    }
    println!();
    let pairs: Vec<(&i32, &str)> = nums.iter().zip(words).collect(); // stops at the shorter
    let joined: Vec<i32> = [1, 2].into_iter().chain([7, 8]).rev().collect();
    println!("{pairs:?} {joined:?}");

    // take / skip / take_while / skip_while / step_by / map_while
    let t: Vec<_> = nums.iter().take_while(|&&x| x < 5).collect();
    let s: Vec<_> = nums.iter().skip_while(|&&x| x < 5).collect();
    let stepped: Vec<_> = (0..20).step_by(7).collect();
    let until_bad: Vec<i32> = ["4", "5", "x", "6"].iter().map_while(|s| s.parse().ok()).collect();
    println!("{t:?} {s:?} {stepped:?} {until_bad:?}");

    // flat_map / flatten
    let chars: String = words.iter().flat_map(|w| w.chars().take(2)).collect();
    let nested = vec![vec![1, 2], vec![], vec![3]];
    let flat: Vec<i32> = nested.into_iter().flatten().collect();
    let somes: Vec<i32> = [Some(1), None, Some(3)].into_iter().flatten().collect();
    println!("{chars} {flat:?} {somes:?}");

    // scan: running state; inspect: peek at values (debugging)
    let running: Vec<i32> = nums.iter().scan(0, |acc, &x| {
        *acc += x;
        Some(*acc)
    }).collect();
    println!("running totals {running:?}");
    let total: i32 = nums.iter().inspect(|x| if **x > 5 { print!("(big {x}) ") }).sum();
    println!("total {total}");

    // peekable: look at the next item without consuming it
    let mut it = [1, 1, 2, 3, 3, 3].into_iter().peekable();
    let mut runs = Vec::new();
    while let Some(x) = it.next() {
        let mut n = 1;
        while it.peek() == Some(&x) {
            it.next();
            n += 1;
        }
        runs.push((x, n));
    }
    println!("run-length: {runs:?}");

    // cycle + take, and slice windows/chunks (slice methods, not adapters)
    let ring: String = "abc".chars().cycle().take(7).collect();
    let sums: Vec<i32> = nums.windows(3).map(|w| w.iter().sum()).collect();
    let palindromes: Vec<&&str> = words.iter().filter(|w| w.chars().eq(w.chars().rev())).collect();
    println!("{ring} {sums:?} {palindromes:?}");

    // copied / cloned: from &T to T
    let max_copy: Option<i32> = nums.iter().copied().max();
    let owned: Vec<String> = ["a", "b"].iter().map(|s| s.to_string()).collect();
    println!("{max_copy:?} {owned:?}");
}
```

```console
$ cd traits
$ cargo run -q --bin adapters
[9, 1, 16, 1, 25, 81, 4, 36] [4, 2, 6] [1, 3]
2=kayak 3=rust
[(3, "apple"), (1, "bob"), (4, "kayak"), (1, "rust")] [8, 7, 2, 1]
[3, 1, 4, 1] [5, 9, 2, 6] [0, 7, 14] [4, 5]
apbokaru [1, 2, 3] [1, 3]
running totals [3, 4, 8, 9, 14, 23, 25, 31]
(big 9) (big 6) total 31
run-length: [(1, 2), (2, 1), (3, 3)]
abcabca [8, 6, 10, 15, 16, 17] ["bob", "kayak"]
Some(9) ["a", "b"]
```

### Consumers

```rust
// file: traits/src/bin/consumers.rs
use std::collections::{BTreeMap, HashMap, HashSet};

fn main() {
    let nums = vec![3, 1, 4, 1, 5, 9, 2, 6];

    // Aggregates
    let sum: i32 = nums.iter().sum();
    let product: i64 = nums.iter().map(|&x| x as i64).product();
    println!("sum {sum} product {product} count {}", nums.iter().count());
    println!("min {:?} max {:?}", nums.iter().min(), nums.iter().max());
    let words = ["pear", "fig", "banana"];
    println!("shortest {:?} longest {:?}", words.iter().min_by_key(|w| w.len()), words.iter().max_by_key(|w| w.len()));
    let floats = [2.5, -1.0, 7.25];
    println!("max float {:?}", floats.iter().copied().max_by(f64::total_cmp));

    // fold and reduce
    let csv = nums.iter().fold(String::new(), |mut acc, n| {
        if !acc.is_empty() {
            acc.push(',');
        }
        acc += &n.to_string();
        acc
    });
    let biggest = nums.iter().copied().reduce(i32::max);
    println!("{csv} {biggest:?}");

    // Searching (all short-circuit)
    println!("any>8 {} all>0 {}", nums.iter().any(|&x| x > 8), nums.iter().all(|&x| x > 0));
    println!("find {:?} position {:?} rposition {:?}", nums.iter().find(|&&x| x > 3), nums.iter().position(|&x| x == 1), nums.iter().rposition(|&x| x == 1));
    println!("find_map {:?}", ["a", "12", "7"].iter().find_map(|s| s.parse::<i32>().ok()));
    println!("nth(2) {:?} last {:?}", nums.iter().nth(2), nums.iter().last());

    // collect: the target type decides what is built
    let v: Vec<i32> = nums.iter().copied().filter(|x| x % 2 == 1).collect();
    let set: HashSet<i32> = nums.iter().copied().collect();
    let text: String = vec!['h', 'i'].into_iter().collect();
    let joined: String = words.iter().map(|w| w.to_uppercase()).collect::<Vec<_>>().join("-");
    let index: HashMap<&str, usize> = words.iter().map(|w| (*w, w.len())).collect();
    let ordered: BTreeMap<usize, &str> = words.iter().map(|w| (w.len(), *w)).collect();
    println!("{v:?} {} {text} {joined} {} {ordered:?}", set.len(), index["fig"]);

    // collect into Result / Option: stops at the first Err / None
    let good: Result<Vec<i32>, _> = ["1", "2", "3"].iter().map(|s| s.parse::<i32>()).collect();
    let bad: Result<Vec<i32>, _> = ["1", "x", "3"].iter().map(|s| s.parse::<i32>()).collect();
    let all_some: Option<Vec<i32>> = [Some(1), Some(2)].into_iter().collect();
    println!("{good:?} {bad:?} {all_some:?}");

    // partition and unzip
    let (even, odd): (Vec<i32>, Vec<i32>) = nums.iter().partition(|&&x| x % 2 == 0);
    let (letters, lengths): (Vec<char>, Vec<usize>) = words.iter().map(|w| (w.chars().next().unwrap(), w.len())).unzip();
    println!("{even:?} {odd:?} {letters:?} {lengths:?}");

    // try_fold: fold that can stop with an error
    let checked_sum = nums.iter().try_fold(0i8, |acc, &x| acc.checked_add(x as i8));
    let overflow = [100i8, 100].iter().try_fold(0i8, |acc, &x| acc.checked_add(x));
    println!("{checked_sum:?} {overflow:?}");

    // Comparing iterators, and for_each
    println!("{}", (1..4).eq([1, 2, 3]));
    (1..=3).for_each(|i| print!("{i} "));
    println!();
}
```

```console
$ cd traits
$ cargo run -q --bin consumers
sum 31 product 6480 count 8
min Some(1) max Some(9)
shortest Some("fig") longest Some("banana")
max float Some(7.25)
3,1,4,1,5,9,2,6 Some(9)
any>8 true all>0 true
find Some(4) position Some(1) rposition Some(3)
find_map Some(12)
nth(2) Some(4) last Some(6)
[3, 1, 1, 5, 9] 7 hi PEAR-FIG-BANANA 3 {3: "fig", 4: "pear", 6: "banana"}
Ok([1, 2, 3]) Err(ParseIntError { kind: InvalidDigit }) Some([1, 2])
[4, 2, 6] [3, 1, 1, 5, 9] ['p', 'f', 'b'] [4, 3, 6]
Some(31) None
true
1 2 3
```

`collect` is powered by the `FromIterator` trait: any type that implements it can be the target. Collecting `Result<Vec<T>, E>` is the idiomatic way to "parse all or fail at the first error".

### Iterators from functions

Several constructors in `std::iter` build iterators without a collection:

```rust
// file: traits/src/bin/iter_sources.rs
use std::iter;

fn main() {
    // from_fn: next() is your closure
    let mut n = 0;
    let counter = iter::from_fn(|| {
        n += 1;
        if n <= 3 { Some(n) } else { None }
    });
    println!("{:?}", counter.collect::<Vec<_>>());

    // successors: each item computed from the previous one
    let powers: Vec<u32> = iter::successors(Some(1u32), |&x| x.checked_mul(10)).collect();
    println!("{powers:?}");

    // repeat, repeat_n, once, empty
    let line: String = iter::repeat('-').take(5).chain(iter::once('>')).collect();
    let three: Vec<&str> = iter::repeat_n("ab", 3).collect();
    let none: Vec<i32> = iter::empty().collect();
    println!("{line} {three:?} {none:?}");

    // Ranges are iterators; chars/bytes/lines/split on strings too
    let text = "one two\nthree";
    println!("{} {:?} {:?}", (1..=5).sum::<i32>(), text.lines().collect::<Vec<_>>(), text.split_whitespace().rev().collect::<Vec<_>>());

    // Vec::from_fn (Rust 1.100): build a Vec from an index function
    let squares: Vec<usize> = Vec::from_fn(5, |i| i * i);
    println!("{squares:?}");
}
```

```console
$ cd traits
$ cargo run -q --bin iter_sources
[1, 2, 3]
[1, 10, 100, 1000, 10000, 100000, 1000000, 10000000, 100000000, 1000000000]
-----> ["ab", "ab", "ab"] []
15 ["one two", "three"] ["three", "two", "one"]
[0, 1, 4, 9, 16]
```

### Performance: zero-cost, with a few rules

Iterator chains are usually as fast as hand-written loops, sometimes faster, because:

- adapters are generic structs, and closures are inlined into them (monomorphization, [section 1](#1-generics));
- iterating with `iter()` lets the compiler drop bounds checks that `v[i]` indexing needs;
- `collect` uses `size_hint` to allocate the right capacity once when the length is known.

A few rules keep them fast:

- Do not `collect` into a `Vec` only to iterate it again; chain the adapters instead.
- Prefer `iter().copied()` over `iter().cloned()` for `Copy` types (same result, clearer intent), and avoid `cloned()` on expensive types when references would do.
- `chain` and `flat_map` can be slower than nested loops in hot code because of their internal state; `for_each` and `try_fold` (internal iteration) sometimes optimize better than a `for` loop over such adapters.
- `chunks_exact` / `array_windows` (stable since 1.94) give the optimizer fixed sizes; they help vectorization.

Measure before optimizing ([guide 07](07-performance-and-low-level.md) shows profiling, benchmarks and inspecting assembly).

---

## 9. Writing your own iterators

### Implementing `Iterator`

Implement `next` and set `Item`; you get every adapter and consumer for free.

```rust
// file: traits/src/bin/custom_iter.rs
// An infinite Fibonacci sequence
struct Fib {
    a: u64,
    b: u64,
}

impl Iterator for Fib {
    type Item = u64;
    fn next(&mut self) -> Option<u64> {
        let out = self.a;
        let next = self.a.checked_add(self.b)?; // stop instead of overflowing
        self.a = self.b;
        self.b = next;
        Some(out)
    }
}

fn fib() -> Fib {
    Fib { a: 0, b: 1 }
}

// A finite iterator that knows its length and can run backwards
struct Countdown {
    from: u32,
    to: u32, // exclusive lower end
}

impl Iterator for Countdown {
    type Item = u32;
    fn next(&mut self) -> Option<u32> {
        if self.from > self.to {
            self.from -= 1;
            Some(self.from + 1)
        } else {
            None
        }
    }
    // An accurate size_hint lets collect() allocate exactly once
    fn size_hint(&self) -> (usize, Option<usize>) {
        let n = (self.from - self.to) as usize;
        (n, Some(n))
    }
}

impl DoubleEndedIterator for Countdown {
    fn next_back(&mut self) -> Option<u32> {
        if self.from > self.to {
            self.to += 1;
            Some(self.to)
        } else {
            None
        }
    }
}

impl ExactSizeIterator for Countdown {} // len() from size_hint

fn main() {
    let first: Vec<u64> = fib().take(10).collect();
    println!("{first:?}");
    println!("even fibs below 100: {:?}", fib().take_while(|&x| x < 100).filter(|x| x % 2 == 0).collect::<Vec<_>>());
    println!("fib terms that fit in u64: {}", fib().count());

    let c = Countdown { from: 5, to: 0 };
    println!("len {}", c.len());
    println!("{:?}", c.collect::<Vec<_>>());
    println!("{:?}", Countdown { from: 5, to: 0 }.rev().collect::<Vec<_>>());
    let mut both = Countdown { from: 5, to: 0 };
    println!("{:?} {:?} {:?}", both.next(), both.next_back(), both.collect::<Vec<_>>());
}
```

```console
$ cd traits
$ cargo run -q --bin custom_iter
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
even fibs below 100: [0, 2, 8, 34]
fib terms that fit in u64: 92
len 5
[5, 4, 3, 2, 1]
[1, 2, 3, 4, 5]
Some(5) Some(1) [4, 3, 2]
```

| Trait | Adds | Implement when |
|---|---|---|
| `Iterator` | `next`, plus all adapters/consumers | always |
| `DoubleEndedIterator` | `next_back`, `rev()`, `rfind`, `rposition` | you can produce items from the back cheaply |
| `ExactSizeIterator` | `len()` | the exact remaining length is known |
| `FusedIterator` | guarantee: after `None`, always `None` | true for your iterator (lets `fuse()` be free) |

### `IntoIterator` for your own collection

`for x in collection` calls `IntoIterator::into_iter(collection)`. To support the three `for` forms on your type, implement `IntoIterator` for the type itself (owned items), for `&Type` (shared references) and for `&mut Type` (mutable references). Delegating to an inner `Vec` keeps this short:

```rust
// file: traits/src/bin/into_iter_impl.rs
#[derive(Debug, Default)]
struct Playlist {
    songs: Vec<String>,
}

impl Playlist {
    fn iter(&self) -> std::slice::Iter<'_, String> {
        self.songs.iter()
    }
}

// for song in playlist        -> String
impl IntoIterator for Playlist {
    type Item = String;
    type IntoIter = std::vec::IntoIter<String>;
    fn into_iter(self) -> Self::IntoIter {
        self.songs.into_iter()
    }
}

// for song in &playlist       -> &String
impl<'a> IntoIterator for &'a Playlist {
    type Item = &'a String;
    type IntoIter = std::slice::Iter<'a, String>;
    fn into_iter(self) -> Self::IntoIter {
        self.songs.iter()
    }
}

// for song in &mut playlist   -> &mut String
impl<'a> IntoIterator for &'a mut Playlist {
    type Item = &'a mut String;
    type IntoIter = std::slice::IterMut<'a, String>;
    fn into_iter(self) -> Self::IntoIter {
        self.songs.iter_mut()
    }
}

// collect() into a Playlist
impl FromIterator<String> for Playlist {
    fn from_iter<I: IntoIterator<Item = String>>(iter: I) -> Self {
        Playlist { songs: iter.into_iter().collect() }
    }
}

// playlist.extend(more_songs)
impl Extend<String> for Playlist {
    fn extend<I: IntoIterator<Item = String>>(&mut self, iter: I) {
        self.songs.extend(iter);
    }
}

fn main() {
    let mut p: Playlist = ["intro", "verse"].iter().map(|s| s.to_string()).collect();
    p.extend(vec!["outro".to_string()]);

    for s in &mut p {
        s.make_ascii_uppercase();
    }
    for s in &p {
        print!("{s} ");
    }
    println!("| {}", p.iter().map(|s| s.len()).sum::<usize>());

    let owned: Vec<String> = p.into_iter().rev().collect();
    println!("{owned:?}");
}
```

```console
$ cd traits
$ cargo run -q --bin into_iter_impl
INTRO VERSE OUTRO | 15
["OUTRO", "VERSE", "INTRO"]
```

### Returning iterators

Return `impl Iterator<Item = T>` from functions and methods; it hides the adapter types and keeps static dispatch. When the iterator borrows from an argument or `self`, the returned type captures that lifetime automatically in edition 2024:

```rust
// file: traits/src/bin/return_iter.rs
struct Inventory {
    items: Vec<(String, u32)>, // (name, quantity)
}

impl Inventory {
    // Borrows self: the iterator cannot outlive the inventory
    fn in_stock(&self) -> impl Iterator<Item = &str> {
        self.items.iter().filter(|(_, q)| *q > 0).map(|(n, _)| n.as_str())
    }

    // Owned output: a boxed iterator, chosen at run time
    fn names(&self, sorted: bool) -> Box<dyn Iterator<Item = String> + '_> {
        let it = self.items.iter().map(|(n, _)| n.clone());
        if sorted {
            let mut v: Vec<String> = it.collect();
            v.sort();
            Box::new(v.into_iter())
        } else {
            Box::new(it)
        }
    }
}

fn main() {
    let inv = Inventory { items: vec![("pears".into(), 0), ("apples".into(), 4), ("figs".into(), 2)] };
    println!("{:?}", inv.in_stock().collect::<Vec<_>>());
    println!("{:?}", inv.names(true).collect::<Vec<_>>());
    println!("{:?}", inv.names(false).collect::<Vec<_>>());
}
```

```console
$ cd traits
$ cargo run -q --bin return_iter
["apples", "figs"]
["apples", "figs", "pears"]
["pears", "apples", "figs"]
```

---

## 10. Advanced types

### Newtypes for meaning and invariants

A newtype (`struct UserId(u64);`) costs nothing at run time (same size and layout as the inner type) and gives you:

- **type safety**: a `UserId` cannot be passed where an `OrderId` is expected, even though both are `u64`;
- **invariants**: if the only constructor validates, every value of the type is valid ("parse, don't validate");
- **a place for trait impls** that the orphan rule would otherwise forbid ([section 2](#the-orphan-rule-and-the-newtype-pattern)).

```rust
// file: traits/src/bin/newtypes.rs
use std::fmt;

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
struct UserId(u64);
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
struct OrderId(u64);

// A validated type: the field is private, so `new` is the only way in.
mod email {
    #[derive(Debug, Clone, PartialEq)]
    pub struct Email(String);

    impl Email {
        pub fn new(s: &str) -> Result<Email, String> {
            match s.split_once('@') {
                Some((user, domain)) if !user.is_empty() && domain.contains('.') => Ok(Email(s.to_lowercase())),
                _ => Err(format!("invalid email: {s:?}")),
            }
        }
        pub fn as_str(&self) -> &str {
            &self.0
        }
    }
}
use email::Email;

impl fmt::Display for UserId {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "user#{}", self.0)
    }
}

fn cancel(order: OrderId, by: UserId) -> String {
    format!("order {} cancelled by {by}", order.0)
}

fn main() {
    let u = UserId(7);
    let o = OrderId(1001);
    println!("{}", cancel(o, u));
    // cancel(u, o); // error[E0308]: expected `OrderId`, found `UserId`
    println!("{}", std::mem::size_of::<UserId>());
    println!("{:?}", Email::new("Ann@Example.com").map(|e| e.as_str().to_string()));
    println!("{:?}", Email::new("not-an-email"));
}
```

```console
$ cd traits
$ cargo run -q --bin newtypes
order 1001 cancelled by user#7
8
Ok("ann@example.com")
Err("invalid email: \"not-an-email\"")
```

### Type aliases

`type Name = ExistingType;` gives another name to a type; it does **not** create a new type (unlike a newtype). Use it to shorten long types and to fix a parameter, as `std::io::Result<T>` does for `Result<T, std::io::Error>`:

```rust
// file: traits/src/bin/aliases.rs
use std::collections::HashMap;

type Callback = Box<dyn Fn(&str) -> usize>;
type Registry = HashMap<String, Callback>;
type ParseResult<T> = Result<T, String>; // a generic alias

fn parse_age(s: &str) -> ParseResult<u8> {
    s.parse().map_err(|e| format!("{s:?}: {e}"))
}

fn main() {
    let mut r: Registry = HashMap::new();
    r.insert("len".into(), Box::new(|s| s.len()));
    println!("{}", r["len"]("hello"));
    println!("{:?} {:?}", parse_age("42"), parse_age("300"));
    type Meters = f64; // an alias does NOT prevent mixing with other f64s
    let m: Meters = 3.0;
    println!("{}", m + 1.0_f64);
}
```

```console
$ cd traits
$ cargo run -q --bin aliases
5
Ok(42) Err("\"300\": number too large to fit in target type")
4
```

### The never type `!`

`!` is the type of expressions that never produce a value: `panic!()`, `loop {}` without `break`, `return`, `break`, `continue`, `std::process::exit()`. Because no value of type `!` can exist, an expression of type `!` coerces to any other type, which is why `match` arms like `Err(e) => return Err(e)` type-check.

**Rust 1.100 stabilized `!` as a full type.** Before, it could only be written as a function return type. Now you can use it anywhere: as a type argument (`Result<T, !>`, `Vec<!>`), in trait impls, in fields. At the same time `std::convert::Infallible` became a type alias for `!`, and the "never type fallback" (what an unconstrained diverging expression's type defaults to) changed from `()` to `!` in all editions.

```rust
// file: traits/src/bin/never_type.rs
use std::convert::Infallible;
use std::str::FromStr;

// A parser that cannot fail
#[derive(Debug)]
struct Name(String);

impl FromStr for Name {
    type Err = !; // previously you had to write Infallible (which is now the same type)
    fn from_str(s: &str) -> Result<Self, !> {
        Ok(Name(s.trim().to_string()))
    }
}

fn unwrap_infallible<T>(r: Result<T, !>) -> T {
    match r {
        Ok(v) => v,
        // No Err arm needed: Err(!) has no possible values
    }
}

fn server_loop(max: u32) -> ! {
    let mut n = 0;
    loop {
        n += 1;
        if n == max {
            println!("stopping after {n} iterations");
            std::process::exit(0);
        }
    }
}

fn main() {
    let Ok(name) = "  Ferris ".parse::<Name>(); // irrefutable
    println!("Name({:?})", name.0);
    println!("{}", unwrap_infallible(Ok::<i32, !>(5)));
    println!("Infallible is !: {}", std::any::type_name::<Infallible>());
    let v: Vec<!> = Vec::new(); // a vector that can never have elements
    println!("{}", v.len());
    server_loop(3);
}
```

```console
$ cd traits
$ cargo run -q --bin never_type
Name("Ferris")
5
Infallible is !: !
0
stopping after 3 iterations
```

### Dynamically sized types and `?Sized`

Most types have a size known at compile time; they implement the auto trait `Sized`. A few do not: `str`, `[T]` and `dyn Trait`. These **dynamically sized types** (DSTs) can only be used behind a pointer, which then carries the missing information: the length for slices and `str`, the vtable for trait objects. That is why `&str` and `&[T]` are two words and `&dyn Trait` is two words.

Every type parameter has an implicit `T: Sized` bound. To accept DSTs, opt out with `T: ?Sized` ("maybe sized"); then you can only use `T` behind a pointer.

```rust
// file: traits/src/bin/dst.rs
use std::fmt::Display;
use std::mem::{size_of, size_of_val};

// T: ?Sized lets this accept &str, &[i32], &dyn Display, as well as sized types.
fn describe<T: ?Sized + Display>(value: &T) -> String {
    format!("{value} ({} bytes behind the reference)", size_of_val(value))
}

fn total<T: ?Sized + AsRef<[i32]>>(v: &T) -> i32 {
    v.as_ref().iter().sum()
}

// A struct whose LAST field is unsized is itself unsized
struct Packet<T: ?Sized> {
    id: u16,
    payload: T,
}

fn main() {
    println!("{}", describe("hello")); // T = str
    println!("{}", describe(&42_u64)); // T = u64
    let d: &dyn Display = &'x';
    println!("{}", describe(d)); // T = dyn Display

    println!("{} {}", total(&[1, 2, 3][..]), total(&vec![4, 5]));

    // Owned DSTs live in boxes and other smart pointers
    let b: Box<str> = "boxed str".into();
    let s: Box<[u8]> = vec![1, 2, 3].into_boxed_slice();
    println!("{b} {s:?} Box<str> is {} bytes, Box<u8> {} bytes", size_of::<Box<str>>(), size_of::<Box<u8>>());

    // Unsizing coercion: Packet<[u8; 3]> -> Packet<[u8]>
    let sized: Box<Packet<[u8; 3]>> = Box::new(Packet { id: 1, payload: [7, 8, 9] });
    let unsized_packet: Box<Packet<[u8]>> = sized;
    println!("packet {} has {} payload bytes", unsized_packet.id, unsized_packet.payload.len());
}
```

```console
$ cd traits
$ cargo run -q --bin dst
hello (5 bytes behind the reference)
42 (8 bytes behind the reference)
x (4 bytes behind the reference)
6 9
boxed str [1, 2, 3] Box<str> is 16 bytes, Box<u8> 8 bytes
packet 1 has 3 payload bytes
```

Traits have the opposite default: inside a trait, `Self` is `?Sized`, so traits can be implemented for `str` and `[T]` (as `StrExt` was in [section 2](#blanket-implementations-and-extension-traits)). That is also why trait methods that return `Self` need `where Self: Sized` to stay dyn compatible.

### `PhantomData`: types that mention a parameter they don't store

A struct must use every type parameter it declares. When a parameter exists only for the type system (a unit, an ID's target, a state, or a raw pointer's pointee), you add a zero-sized `PhantomData<T>` field. It also tells the compiler how the struct relates to `T` for variance and drop checking (`PhantomData<T>` acts as if it owns a `T`; `PhantomData<fn() -> T>` doesn't, and keeps the type `Send`/`Sync` regardless of `T`).

```rust
// file: traits/src/bin/phantom.rs
use std::marker::PhantomData;

// 1. Typed IDs: Id<User> and Id<Order> are different types, both just a u64.
struct Id<T> {
    raw: u64,
    _for: PhantomData<fn() -> T>,
}
impl<T> Id<T> {
    fn new(raw: u64) -> Self {
        Id { raw, _for: PhantomData }
    }
}
// Manual impls: #[derive] would wrongly require T: Clone, T: Copy...
impl<T> Clone for Id<T> {
    fn clone(&self) -> Self {
        *self
    }
}
impl<T> Copy for Id<T> {}

struct User;
struct Order;

fn load_user(id: Id<User>) -> String {
    format!("user {}", id.raw)
}

// 2. Units of measure checked at compile time
#[derive(Debug, Clone, Copy)]
struct Length<U> {
    value: f64,
    _unit: PhantomData<U>,
}
#[derive(Debug, Clone, Copy)]
struct Meters;
#[derive(Debug, Clone, Copy)]
struct Feet;

impl<U> std::ops::Add for Length<U> {
    type Output = Length<U>; // only same units add up
    fn add(self, o: Self) -> Self {
        Length { value: self.value + o.value, _unit: PhantomData }
    }
}
impl Length<Feet> {
    fn to_meters(self) -> Length<Meters> {
        Length { value: self.value * 0.3048, _unit: PhantomData }
    }
}
fn meters(v: f64) -> Length<Meters> {
    Length { value: v, _unit: PhantomData }
}
fn feet(v: f64) -> Length<Feet> {
    Length { value: v, _unit: PhantomData }
}

fn main() {
    let uid: Id<User> = Id::new(42);
    let _oid: Id<Order> = Id::new(42);
    println!("{} (size {})", load_user(uid), std::mem::size_of::<Id<User>>());
    // load_user(_oid); // error[E0308]: expected `Id<User>`, found `Id<Order>`

    let total = meters(1.0) + feet(10.0).to_meters();
    println!("{:.3} m", total.value);
    // meters(1.0) + feet(1.0); // error[E0308]: mismatched types
}
```

```console
$ cd traits
$ cargo run -q --bin phantom
user 42 (size 8)
4.048 m
```

### The typestate pattern

Encoding an object's state in its type makes invalid transitions compile errors. Each state is a type; methods exist only on the states where they make sense, and transitions consume `self` and return the object in the new state:

```rust
// file: traits/src/bin/typestate.rs
use std::marker::PhantomData;

// States (zero-sized marker types)
struct Draft;
struct Submitted;
struct Paid;

struct Order<State> {
    id: u32,
    items: Vec<String>,
    _state: PhantomData<State>,
}

impl Order<Draft> {
    fn new(id: u32) -> Self {
        Order { id, items: Vec::new(), _state: PhantomData }
    }
    fn add(mut self, item: &str) -> Self {
        self.items.push(item.to_string());
        self
    }
    fn submit(self) -> Order<Submitted> {
        Order { id: self.id, items: self.items, _state: PhantomData }
    }
}

impl Order<Submitted> {
    fn pay(self, amount: u32) -> Order<Paid> {
        println!("order {} paid {amount}", self.id);
        Order { id: self.id, items: self.items, _state: PhantomData }
    }
}

impl Order<Paid> {
    fn ship(&self) -> String {
        format!("shipping order {} with {} items", self.id, self.items.len())
    }
}

// Methods for every state
impl<S> Order<S> {
    fn id(&self) -> u32 {
        self.id
    }
}

fn main() {
    let draft = Order::new(7).add("book").add("pen");
    let submitted = draft.submit();
    // submitted.add("cup"); // error[E0599]: no method named `add` found for `Order<Submitted>`
    // submitted.ship();     // error[E0599]: no method named `ship` found
    let paid = submitted.pay(30);
    println!("{} (id {})", paid.ship(), paid.id());
}
```

```console
$ cd traits
$ cargo run -q --bin typestate
order 7 paid 30
shipping order 7 with 2 items (id 7)
```

The cost is more types and some boilerplate; use typestate for protocols where misuse is expensive (builders with required fields, connection handshakes, hardware registers in embedded code).

---

## 11. Advanced traits

### Associated types versus generic parameters

Both let a trait talk about "another type". The difference is how many implementations a type can have:

- **Associated type** (`trait Iterator { type Item; }`): **one** implementation per implementing type. The implementor chooses the type; users don't have to name it, and inference has one answer. Use it when the other type is *determined by* the implementing type.
- **Generic parameter** (`trait From<T>`): **many** implementations per type, one per `T`. Callers or inference choose. Use it when a type can meaningfully relate to several other types.

```rust
// file: traits/src/bin/assoc_vs_generic.rs
// Generic parameter: a Celsius value can be converted *into* several types.
trait ConvertTo<T> {
    fn convert(&self) -> T;
}

struct Celsius(f64);
struct Fahrenheit(f64);
struct Kelvin(f64);

impl ConvertTo<Fahrenheit> for Celsius {
    fn convert(&self) -> Fahrenheit {
        Fahrenheit(self.0 * 9.0 / 5.0 + 32.0)
    }
}
impl ConvertTo<Kelvin> for Celsius {
    fn convert(&self) -> Kelvin {
        Kelvin(self.0 + 273.15)
    }
}

// Associated type: a container has exactly one element type.
trait Container {
    type Item;
    fn first(&self) -> Option<&Self::Item>;
}

struct Stack(Vec<i32>);
impl Container for Stack {
    type Item = i32;
    fn first(&self) -> Option<&i32> {
        self.0.first()
    }
}

// Users name the associated type through the trait: C::Item
fn show_first<C: Container>(c: &C) -> String
where
    C::Item: std::fmt::Debug,
{
    format!("{:?}", c.first())
}

fn main() {
    let c = Celsius(100.0);
    // With a generic trait, the caller must say which impl it wants:
    let f: Fahrenheit = c.convert();
    let k = ConvertTo::<Kelvin>::convert(&c);
    println!("{} {}", f.0, k.0);
    println!("{}", show_first(&Stack(vec![3, 4])));
}
```

```console
$ cd traits
$ cargo run -q --bin assoc_vs_generic
212 373.15
Some(3)
```

Associated types can also be constrained in bounds with `Trait<Assoc = Type>`: `impl Iterator<Item = u32>`, `T: IntoIterator<Item = String>`, `F: Fn(i32) -> i32` (that last one is sugar for `Fn<(i32,), Output = i32>`).

### Generic associated types (GATs)

Since Rust 1.65, an associated type can have its own generic parameters, most often a lifetime. That allows traits whose methods return something that **borrows from `self`**, which plain `Iterator` cannot express (an `Iterator::Item` cannot borrow from the iterator itself). The textbook example is a *lending iterator* that hands out overlapping mutable windows into a buffer:

```rust
// file: traits/src/bin/gats.rs
trait LendingIterator {
    // The item type depends on the lifetime of the borrow of self.
    type Item<'a>
    where
        Self: 'a;
    fn next(&mut self) -> Option<Self::Item<'_>>;
}

// Mutable overlapping windows: impossible with Iterator, because two
// items alive at the same time would alias.
struct WindowsMut<'s, T> {
    slice: &'s mut [T],
    start: usize,
    size: usize,
}

impl<'s, T> LendingIterator for WindowsMut<'s, T> {
    type Item<'a>
        = &'a mut [T]
    where
        Self: 'a;

    fn next(&mut self) -> Option<&mut [T]> {
        let w = self.slice.get_mut(self.start..self.start + self.size)?;
        self.start += 1;
        Some(w)
    }
}

// GATs in a family-of-containers trait: the container type is generic over its element.
trait Family {
    type Member<T>;
    fn wrap<T>(value: T) -> Self::Member<T>;
}
struct OptionFamily;
struct VecFamily;
impl Family for OptionFamily {
    type Member<T> = Option<T>;
    fn wrap<T>(value: T) -> Option<T> {
        Some(value)
    }
}
impl Family for VecFamily {
    type Member<T> = Vec<T>;
    fn wrap<T>(value: T) -> Vec<T> {
        vec![value]
    }
}

fn main() {
    let mut data = [1, 2, 3, 4, 5];
    let mut it = WindowsMut { slice: &mut data, start: 0, size: 2 };
    while let Some(w) = it.next() {
        w[1] += w[0]; // each window can modify the overlap with the next one
    }
    println!("prefix sums: {data:?}");

    println!("{:?} {:?}", OptionFamily::wrap('x'), VecFamily::wrap("y"));
}
```

```console
$ cd traits
$ cargo run -q --bin gats
prefix sums: [1, 3, 6, 10, 15]
Some('x') ["y"]
```

The `where Self: 'a` clause on the GAT is required by the compiler: it says the item can only borrow from `self` for as long as `self` itself is valid. Lending iterators cannot be used with `for` loops (which need `Iterator`); `while let` works.

### Custom error messages with `#[diagnostic::on_unimplemented]`

Library authors can replace the generic "trait bound not satisfied" message with one that explains what to do (stable since 1.78):

```rust
// file: errors/src/bin/on_unimplemented.rs
// ❌ does not compile (on purpose, to show the custom message)
#[diagnostic::on_unimplemented(
    message = "`{Self}` cannot be stored in the cache",
    label = "this type does not implement `Cacheable`",
    note = "derive or implement `Cacheable`, or wrap the value in `Cached<T>`"
)]
trait Cacheable {
    fn key(&self) -> String;
}

impl Cacheable for String {
    fn key(&self) -> String {
        self.clone()
    }
}

fn store<T: Cacheable>(_value: T) {}

fn main() {
    store(String::from("ok"));
    store(3.5_f64);
}
```

```console
$ cd errors
$ cargo build -q --bin on_unimplemented
error[E0277]: `f64` cannot be stored in the cache
  --> src/bin/on_unimplemented.rs:22:11
   |
22 |     store(3.5_f64);
   |     ----- ^^^^^^^ this type does not implement `Cacheable`
   |     |
   |     required by a bound introduced by this call
   |
   = help: the trait `Cacheable` is not implemented for `f64`
   = note: derive or implement `Cacheable`, or wrap the value in `Cached<T>`
help: the trait `Cacheable` is implemented for `String`
  --> src/bin/on_unimplemented.rs:12:1
   |
12 | impl Cacheable for String {
   | ^^^^^^^^^^^^^^^^^^^^^^^^^
note: required by a bound in `store`
  --> src/bin/on_unimplemented.rs:18:13
   |
18 | fn store<T: Cacheable>(_value: T) {}
   |             ^^^^^^^^^ required by this bound in `store`

For more information about this error, try `rustc --explain E0277`.
error: could not compile `errors` (bin "on_unimplemented") due to 1 previous error
```

### Not on stable Rust (as of 1.100)

You will meet these in nightly code, RFCs and blog posts. All of them were checked to still be rejected by stable 1.100:

| Feature | What it would allow | Stable workaround |
|---|---|---|
| specialization | overlapping impls where the more specific one wins | separate traits, or enums |
| trait aliases (`trait Foo = Bar + Baz;`) | a name for a set of bounds | a new trait with a blanket impl: `trait Foo: Bar + Baz {} impl<T: Bar + Baz> Foo for T {}` |
| `impl Trait` in type aliases (TAIT) and in associated types | naming an opaque type | `Box<dyn Trait>`, or a named struct |
| associated type defaults | `type Item = u8;` default in a trait | document the expected type |
| `gen` blocks / generators | writing iterators with `yield` | `iter::from_fn`, a hand-written `Iterator` |
| `const` traits (`const trait`, `impl const`) | calling trait methods in `const fn` | inherent `const fn` methods |
| default field values (`struct S { a: i32 = 5 }`) | per-field defaults | `impl Default` |
| `try` blocks | `?` inside an expression block | a closure or helper function |
| `generic_const_exprs` (`[u8; N + 1]`) | arithmetic on const parameters in types | associated consts, or runtime lengths |
| `adt_const_params` (`const S: &str`) | non-integer const parameters | integer/`char`/`bool` parameters, or marker types |
| `dyn` support for `async fn` / RPITIT | trait objects of traits with `async fn` | the `async-trait` crate, or boxed futures by hand ([guide 05](05-concurrency-and-async.md)) |

---

## 12. `impl Trait` in traits and precise capturing

### Return-position `impl Trait` in traits (RPITIT) and `async fn` in traits

Since Rust 1.75, trait methods can return `impl Trait`, and can be `async fn` (which is sugar for returning `impl Future`). Each implementation picks its own concrete type, just like an associated type, but without having to name it:

```rust
// file: traits/src/bin/rpitit.rs
trait Source {
    // Each implementor returns its own iterator type.
    fn values(&self) -> impl Iterator<Item = u32>;

    // Provided methods can use it like any iterator.
    fn total(&self) -> u32 {
        self.values().sum()
    }
}

struct Range10;
struct Listed(Vec<u32>);

impl Source for Range10 {
    fn values(&self) -> impl Iterator<Item = u32> {
        1..=10
    }
}

impl Source for Listed {
    // The returned iterator borrows &self: captured automatically.
    fn values(&self) -> impl Iterator<Item = u32> {
        self.0.iter().copied().filter(|v| v % 2 == 0)
    }
}

fn report(s: &impl Source) -> String {
    format!("total {}", s.total())
}

fn main() {
    println!("{} {}", report(&Range10), report(&Listed(vec![1, 2, 3, 4])));
}
```

```console
$ cd traits
$ cargo run -q --bin rpitit
total 55 total 6
```

Traits with `impl Trait` return types or `async fn` are not dyn compatible (each implementation's return type is different and unsized). `async fn` in traits, `Send` bounds on the returned futures, and the workarounds for `dyn` are covered in [guide 05](05-concurrency-and-async.md).

### What a returned `impl Trait` captures

A function that returns `impl Trait` hides a concrete type. That hidden type may borrow from the function's arguments. The compiler must know which generic parameters, including lifetimes, the hidden type is allowed to use: it **captures** them.

- **Edition 2024** (and all return-position `impl Trait` in traits): the hidden type captures **all** generic parameters in scope, including all lifetimes. This is usually what you want.
- Editions 2015–2021, for free functions and inherent methods: only type parameters were captured automatically, not lifetimes; you added `+ '_` or the "Captures trick" to say a borrow was involved.

Capturing everything can be too much: if the returned value does not actually borrow an argument, callers are still prevented from dropping or mutating that argument while the result is alive. **Precise capturing** syntax `+ use<...>` (stable since 1.82, in traits since 1.87) lists exactly what is captured:

```rust
// file: traits/src/bin/precise_capturing.rs
// Captures the lifetime of `items` (edition 2024 default): the iterator
// borrows the slice, so this is correct.
fn evens<T: Copy>(items: &[T]) -> impl Iterator<Item = T> {
    items.iter().copied().step_by(2)
}

// Returns an iterator that does NOT borrow `items` (only its length).
// `use<>` says "captures nothing", so callers may drop `items` meanwhile.
fn indices<T>(items: &[T]) -> impl Iterator<Item = usize> + use<T> {
    0..items.len()
}

fn main() {
    let v = vec!['a', 'b', 'c', 'd'];
    println!("{:?}", evens(&v).collect::<String>());

    let idx = {
        let temp = vec![1.5, 2.5, 3.5];
        indices(&temp) // temp is dropped at the end of this block...
    };
    println!("{:?}", idx.collect::<Vec<_>>()); // ...and the iterator is still usable
}
```

```console
$ cd traits
$ cargo run -q --bin precise_capturing
"ac"
[0, 1, 2]
```

Without `+ use<T>`, the second function would capture the anonymous lifetime of `items`, and the block would fail with E0597 (`temp` does not live long enough). `use<..>` must list every type parameter in scope (types cannot be left out today, only lifetimes).

---

## 13. Const generics and compile-time evaluation

### Const generics

A **const generic parameter** is a value, not a type: `struct Buffer<const N: usize>`. Arrays (`[T; N]`) are the built-in example. Since Rust 1.51 your own types and functions can be generic over integers, `bool` and `char`:

```rust
// file: traits/src/bin/const_generics.rs
use std::fmt::Debug;
use std::ops::Mul;

// Works for arrays of any length: no slices, the length is part of the type.
fn sum_array<const N: usize>(a: [i32; N]) -> i32 {
    a.iter().sum()
}

fn first_n<T: Copy + Default, const N: usize>(items: &[T]) -> [T; N] {
    let mut out = [T::default(); N];
    for (slot, item) in out.iter_mut().zip(items) {
        *slot = *item;
    }
    out
}

// A matrix whose dimensions are checked by the type system
#[derive(Debug, Clone, Copy, PartialEq)]
struct Matrix<const R: usize, const C: usize> {
    cells: [[i32; C]; R],
}

impl<const R: usize, const C: usize> Matrix<R, C> {
    fn transpose(&self) -> Matrix<C, R> {
        let mut cells = [[0; R]; C];
        for r in 0..R {
            for c in 0..C {
                cells[c][r] = self.cells[r][c];
            }
        }
        Matrix { cells }
    }
}

// (R x K) * (K x C) = (R x C): mismatched inner dimensions don't compile
impl<const R: usize, const K: usize, const C: usize> Mul<Matrix<K, C>> for Matrix<R, K> {
    type Output = Matrix<R, C>;
    fn mul(self, o: Matrix<K, C>) -> Matrix<R, C> {
        let mut cells = [[0; C]; R];
        for r in 0..R {
            for c in 0..C {
                cells[r][c] = (0..K).map(|k| self.cells[r][k] * o.cells[k][c]).sum();
            }
        }
        Matrix { cells }
    }
}

// A const parameter can also be bool or char, and can have a default
struct Flags<const STRICT: bool = false>;
impl<const STRICT: bool> Flags<STRICT> {
    fn mode(&self) -> &'static str {
        if STRICT { "strict" } else { "lenient" }
    }
}

fn show<T: Debug, const N: usize>(label: &str, v: [T; N]) {
    println!("{label} ({N} items): {v:?}");
}

fn main() {
    println!("{} {}", sum_array([1, 2, 3]), sum_array([10; 5]));
    let head: [i32; 2] = first_n(&[7, 8, 9]);
    let padded = first_n::<char, 4>(&['a', 'b']);
    println!("{head:?} {padded:?}");

    let a = Matrix { cells: [[1, 2, 3], [4, 5, 6]] }; // 2 x 3
    let t = a.transpose(); // 3 x 2
    let p = a * t; // (2x3)*(3x2) = 2x2
    println!("{:?}\n{:?}", t.cells, p.cells);
    // let bad = a * a; // error: expected `Matrix<3, _>`, found `Matrix<2, 3>`

    println!("{} {}", Flags::<true>.mode(), Flags::<false>.mode());
    let default_flags: Flags = Flags; // uses the default STRICT = false
    println!("{}", default_flags.mode());
    show("letters", ['x', 'y']);

    // `_` infers a const argument (Rust 1.89)
    let inferred: [u8; _] = first_n::<u8, _>(&[1, 2, 3]).map(|x| x * 2);
    let fixed: [u8; 3] = inferred;
    println!("{fixed:?}");
}
```

```console
$ cd traits
$ cargo run -q --bin const_generics
6 50
[7, 8] ['a', 'b', '\0', '\0']
[[1, 4], [2, 5], [3, 6]]
[[14, 32], [32, 77]]
strict lenient
lenient
letters (2 items): ['x', 'y']
[2, 4, 6]
```

Current limits on stable: const parameters must be integers, `bool` or `char` (no `&str`, no structs), and inside a generic item you cannot compute new types from them (`[u8; N + 1]` is rejected: "generic parameters may not be used in const operations"). Expressions over *concrete* values are fine (`Matrix<2, { 1 + 2 }>`). Complex arguments must be wrapped in braces: `foo::<{ N * 2 }>()` is only allowed when `N` is not a generic parameter.

### `const fn`, `const` items and `const` blocks

A `const fn` can be evaluated by the compiler when called in a const context (a `const` item, a `static`, an array length, a const generic argument, a `const { }` block) and runs as a normal function otherwise. The set of operations allowed in `const fn` grows with every release: today it includes loops, `if`/`match`, mutable locals, references, many standard library methods, and panics (which become compile errors when evaluated at compile time).

```rust
// file: traits/src/bin/const_eval.rs
const fn factorial(n: u64) -> u64 {
    let mut acc = 1;
    let mut i = 2;
    while i <= n {
        acc *= i;
        i += 1;
    }
    acc
}

// A lookup table computed entirely at compile time
const fn crc_table() -> [u32; 256] {
    let mut table = [0u32; 256];
    let mut i = 0;
    while i < 256 {
        let mut c = i as u32;
        let mut k = 0;
        while k < 8 {
            c = if c & 1 != 0 { 0xEDB8_8320 ^ (c >> 1) } else { c >> 1 };
            k += 1;
        }
        table[i] = c;
        i += 1;
    }
    table
}

static CRC_TABLE: [u32; 256] = crc_table();
const FACT_10: u64 = factorial(10);

fn crc32(bytes: &[u8]) -> u32 {
    let mut c = 0xFFFF_FFFF_u32;
    for &b in bytes {
        c = CRC_TABLE[((c ^ b as u32) & 0xFF) as usize] ^ (c >> 8);
    }
    c ^ 0xFFFF_FFFF
}

struct Buffer<const N: usize>;
impl<const N: usize> Buffer<N> {
    // Associated consts are evaluated per instantiation; a failing assert
    // becomes a compile-time error when the const is used.
    const CHECK: () = assert!(N.is_power_of_two(), "N must be a power of two");
    fn new() -> Self {
        let () = Self::CHECK; // force evaluation
        Buffer
    }
    const fn capacity(&self) -> usize {
        N
    }
}

fn main() {
    println!("10! = {FACT_10}");
    println!("crc32(\"hello\") = {:#010x}", crc32(b"hello"));
    let b = Buffer::<64>::new();
    println!("capacity {}", b.capacity());
    // Buffer::<48>::new(); // compile error: N must be a power of two
    let at_compile_time = const { factorial(5) * 2 };
    println!("{at_compile_time} {}", factorial(4)); // the second call runs at run time
}
```

```console
$ cd traits
$ cargo run -q --bin const_eval
10! = 3628800
crc32("hello") = 0x3610a686
capacity 64
240 24
```

Uncommenting the `Buffer::<48>` line turns the `assert!` into a compile-time error:

```rust
// file: errors/src/bin/const_assert.rs
// ❌ does not compile
struct Buffer<const N: usize>;
impl<const N: usize> Buffer<N> {
    const CHECK: () = assert!(N.is_power_of_two(), "N must be a power of two");
    fn new() -> Self {
        let () = Self::CHECK;
        Buffer
    }
}

fn main() {
    let _ok = Buffer::<64>::new();
    let _bad = Buffer::<48>::new();
}
```

```console
$ cd errors
$ cargo build -q --bin const_assert
error[E0080]: evaluation panicked: N must be a power of two
 --> src/bin/const_assert.rs:5:23
  |
5 |     const CHECK: () = assert!(N.is_power_of_two(), "N must be a power of two");
  |                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ evaluation of `Buffer::<48>::CHECK` failed here

note: erroneous constant encountered
 --> src/bin/const_assert.rs:7:18
  |
7 |         let () = Self::CHECK;
  |                  ^^^^^^^^^^^

note: the above error was encountered while instantiating `fn Buffer::<48>::new`
  --> src/bin/const_assert.rs:14:16
   |
14 |     let _bad = Buffer::<48>::new();
   |                ^^^^^^^^^^^^^^^^^^^

For more information about this error, try `rustc --explain E0080`.
error: could not compile `errors` (bin "const_assert") due to 1 previous error
```

---

## 14. Worked example: designing a small generic library

To finish, we design a small library crate that uses most of this guide: a fixed-capacity **ring buffer** (a circular queue that overwrites its oldest element when full), useful for "the last N measurements", logs and moving averages.

The design questions, and the answers this library gives:

| Question | Decision | Why |
|---|---|---|
| Capacity at compile time or run time? | const generic `N` | no heap allocation; capacity is part of the type, checked at compile time |
| Storage for possibly-empty slots | `[Option<T>; N]` | 100% safe code; `MaybeUninit<T>` would save space but needs `unsafe` ([guide 06](06-unsafe-ffi-macros.md)) |
| What does `push` do when full? | overwrite the oldest, **return it** | the caller decides whether to drop or use it; nothing is lost silently |
| Bounds on the struct? | none: bounds go on the `impl` blocks that need them | `RingBuffer<T, N>` works for every `T`; only `Display`, `mean` etc. need more |
| Iteration | `iter()` borrowing, `into_iter()` owning, `IntoIterator` for both | the three `for` forms, like std collections |
| Standard traits | `Debug`, `Clone`, `Default`, `PartialEq` (across capacities), `Display`, `Index`, `FromIterator`, `Extend` | "implement the common traits" from the Rust API guidelines |
| Statistics | an extension trait over any iterator of numbers | works for the ring buffer, `Vec`, arrays, ranges... |

```toml
# file: ringbuf/Cargo.toml
[package]
name = "ringbuf"
version = "0.1.0"
edition = "2024"

[dependencies]
```

The library (`src/lib.rs`). A package that has both `src/lib.rs` and `src/main.rs` contains a library crate and a binary crate; the binary uses the library by the package name, `ringbuf::...`.

```rust
// file: ringbuf/src/lib.rs
//! A fixed-capacity ring buffer with no heap allocation.

use std::fmt;
use std::iter::FusedIterator;
use std::ops::Index;

pub mod stats;

/// A circular buffer holding at most `N` items. When full, `push`
/// overwrites (and returns) the oldest item.
#[derive(Clone)]
pub struct RingBuffer<T, const N: usize> {
    slots: [Option<T>; N],
    head: usize, // index of the oldest item
    len: usize,
}

impl<T, const N: usize> RingBuffer<T, N> {
    /// Compile-time check: a zero-capacity buffer makes no sense.
    const NONZERO: () = assert!(N > 0, "RingBuffer capacity must be at least 1");

    pub fn new() -> Self {
        let () = Self::NONZERO;
        RingBuffer { slots: std::array::from_fn(|_| None), head: 0, len: 0 }
    }

    pub const fn capacity(&self) -> usize {
        N
    }
    pub fn len(&self) -> usize {
        self.len
    }
    pub fn is_empty(&self) -> bool {
        self.len == 0
    }
    pub fn is_full(&self) -> bool {
        self.len == N
    }

    /// Physical slot of the i-th oldest item.
    fn slot(&self, i: usize) -> usize {
        (self.head + i) % N
    }

    /// Adds an item; returns the evicted oldest item if the buffer was full.
    pub fn push(&mut self, item: T) -> Option<T> {
        if self.is_full() {
            let evicted = self.slots[self.head].replace(item);
            self.head = (self.head + 1) % N;
            evicted
        } else {
            let i = self.slot(self.len);
            self.slots[i] = Some(item);
            self.len += 1;
            None
        }
    }

    /// Removes and returns the oldest item.
    pub fn pop_front(&mut self) -> Option<T> {
        if self.is_empty() {
            return None;
        }
        let item = self.slots[self.head].take();
        self.head = (self.head + 1) % N;
        self.len -= 1;
        item
    }

    /// The i-th oldest item.
    pub fn get(&self, i: usize) -> Option<&T> {
        if i < self.len { self.slots[self.slot(i)].as_ref() } else { None }
    }

    pub fn newest(&self) -> Option<&T> {
        self.len.checked_sub(1).and_then(|i| self.get(i))
    }

    pub fn iter(&self) -> Iter<'_, T, N> {
        Iter { buf: self, front: 0, back: self.len }
    }
}

impl<T, const N: usize> Default for RingBuffer<T, N> {
    fn default() -> Self {
        Self::new()
    }
}

/// Borrowing iterator, oldest to newest.
pub struct Iter<'a, T, const N: usize> {
    buf: &'a RingBuffer<T, N>,
    front: usize,
    back: usize,
}

impl<'a, T, const N: usize> Iterator for Iter<'a, T, N> {
    type Item = &'a T;
    fn next(&mut self) -> Option<&'a T> {
        if self.front == self.back {
            return None;
        }
        let item = self.buf.get(self.front);
        self.front += 1;
        item
    }
    fn size_hint(&self) -> (usize, Option<usize>) {
        let n = self.back - self.front;
        (n, Some(n))
    }
}

impl<T, const N: usize> DoubleEndedIterator for Iter<'_, T, N> {
    fn next_back(&mut self) -> Option<Self::Item> {
        if self.front == self.back {
            return None;
        }
        self.back -= 1;
        self.buf.get(self.back)
    }
}

impl<T, const N: usize> ExactSizeIterator for Iter<'_, T, N> {}
impl<T, const N: usize> FusedIterator for Iter<'_, T, N> {}

/// Owning iterator: drains the buffer from oldest to newest.
pub struct IntoIter<T, const N: usize>(RingBuffer<T, N>);

impl<T, const N: usize> Iterator for IntoIter<T, N> {
    type Item = T;
    fn next(&mut self) -> Option<T> {
        self.0.pop_front()
    }
    fn size_hint(&self) -> (usize, Option<usize>) {
        (self.0.len, Some(self.0.len))
    }
}

impl<T, const N: usize> ExactSizeIterator for IntoIter<T, N> {}

impl<T, const N: usize> IntoIterator for RingBuffer<T, N> {
    type Item = T;
    type IntoIter = IntoIter<T, N>;
    fn into_iter(self) -> IntoIter<T, N> {
        IntoIter(self)
    }
}

impl<'a, T, const N: usize> IntoIterator for &'a RingBuffer<T, N> {
    type Item = &'a T;
    type IntoIter = Iter<'a, T, N>;
    fn into_iter(self) -> Iter<'a, T, N> {
        self.iter()
    }
}

/// Collecting keeps only the last N items.
impl<T, const N: usize> FromIterator<T> for RingBuffer<T, N> {
    fn from_iter<I: IntoIterator<Item = T>>(iter: I) -> Self {
        let mut rb = RingBuffer::new();
        rb.extend(iter);
        rb
    }
}

impl<T, const N: usize> Extend<T> for RingBuffer<T, N> {
    fn extend<I: IntoIterator<Item = T>>(&mut self, iter: I) {
        for item in iter {
            self.push(item);
        }
    }
}

impl<T, const N: usize> Index<usize> for RingBuffer<T, N> {
    type Output = T;
    fn index(&self, i: usize) -> &T {
        match self.get(i) {
            Some(item) => item,
            None => panic!("index {i} out of range for RingBuffer of length {}", self.len),
        }
    }
}

/// Debug shows the logical contents, not the physical slots.
impl<T: fmt::Debug, const N: usize> fmt::Debug for RingBuffer<T, N> {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.debug_list().entries(self.iter()).finish()
    }
}

impl<T: fmt::Display, const N: usize> fmt::Display for RingBuffer<T, N> {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "[")?;
        for (i, item) in self.iter().enumerate() {
            if i > 0 {
                write!(f, " ")?;
            }
            write!(f, "{item}")?;
        }
        write!(f, "] ({}/{N})", self.len)
    }
}

/// Buffers of different capacities compare by contents.
impl<T: PartialEq, const N: usize, const M: usize> PartialEq<RingBuffer<T, M>> for RingBuffer<T, N> {
    fn eq(&self, other: &RingBuffer<T, M>) -> bool {
        self.len == other.len() && self.iter().eq(other.iter())
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn overwrites_oldest() {
        let mut rb: RingBuffer<i32, 3> = RingBuffer::new();
        assert_eq!(rb.push(1), None);
        rb.push(2);
        rb.push(3);
        assert_eq!(rb.push(4), Some(1));
        assert_eq!(rb.iter().copied().collect::<Vec<_>>(), vec![2, 3, 4]);
    }

    #[test]
    fn iterates_both_ways() {
        let rb: RingBuffer<char, 4> = "abcdef".chars().collect();
        assert_eq!(rb.iter().rev().collect::<String>(), "fedc");
        assert_eq!(rb.iter().len(), 4);
    }

    #[test]
    fn compares_across_capacities() {
        let a: RingBuffer<u8, 2> = [1, 2].into_iter().collect();
        let b: RingBuffer<u8, 8> = [1, 2].into_iter().collect();
        assert!(a == b);
    }
}
```

The statistics are an extension trait with a blanket implementation, so they work on anything iterable whose items convert to `f64`, not only on the ring buffer:

```rust
// file: ringbuf/src/stats.rs
//! Summary statistics for any iterable of numbers.

/// Summary of a sequence of numbers.
#[derive(Debug, Clone, Copy, PartialEq)]
pub struct Summary {
    pub count: usize,
    pub min: f64,
    pub max: f64,
    pub mean: f64,
}

/// Extension trait: `.summary()` on any `IntoIterator` of numbers.
pub trait SummaryExt {
    fn summary(self) -> Option<Summary>;
}

impl<I> SummaryExt for I
where
    I: IntoIterator,
    I::Item: Into<f64> + Copy,
{
    fn summary(self) -> Option<Summary> {
        let mut it = self.into_iter().map(Into::into);
        let first: f64 = it.next()?; // None for an empty sequence
        let init = Summary { count: 1, min: first, max: first, mean: first };
        let mut s = it.fold(init, |s, x: f64| Summary {
            count: s.count + 1,
            min: s.min.min(x),
            max: s.max.max(x),
            mean: s.mean + x, // running sum for now
        });
        s.mean /= s.count as f64;
        Some(s)
    }
}
```

`?` inside `summary` returns `None` early for an empty input ([guide 01](01-language-basics-and-ownership.md)). Note that `I::Item: Into<f64> + Copy` lets the same code accept `u8`, `i32`, `f32`, `f64`, and `&T` would not qualify: callers write `.iter().copied()` or pass owned values.

The binary shows the library in use:

```rust
// file: ringbuf/src/main.rs
use ringbuf::RingBuffer;
use ringbuf::stats::SummaryExt;

#[derive(Debug, Clone, PartialEq)]
struct Reading {
    sensor: &'static str,
    celsius: f32,
}

fn main() {
    // Last 4 temperature readings
    let mut temps: RingBuffer<f32, 4> = RingBuffer::new();
    for t in [20.5, 21.0, 22.5, 23.0, 19.5, 18.0] {
        if let Some(old) = temps.push(t) {
            println!("evicted {old}");
        }
    }
    println!("{temps}  newest={:?}  temps[0]={}", temps.newest(), temps[0]);
    println!("{:?}", temps.iter().copied().summary());

    // The same trait works on arrays, Vecs and ranges
    println!("{:?}", [1_u8, 2, 3].summary().map(|s| s.mean));
    println!("{:?}", Vec::<i32>::new().summary());

    // Non-Copy items, owned iteration, Debug
    let mut log: RingBuffer<Reading, 2> = RingBuffer::default();
    log.extend([
        Reading { sensor: "a", celsius: 20.0 },
        Reading { sensor: "b", celsius: 21.5 },
        Reading { sensor: "c", celsius: 19.0 },
    ]);
    println!("{log:?}");
    let celsius: Vec<f32> = log.iter().map(|r| r.celsius).collect();
    for r in log {
        print!("{}:{} ", r.sensor, r.celsius);
    }
    println!("| {celsius:?}");

    // collect() keeps the last N, and capacities can differ in comparisons
    let small: RingBuffer<u32, 3> = (1..=10).collect();
    let big: RingBuffer<u32, 16> = (8..=10).collect();
    println!("{small:?} == {big:?}: {}", small == big);
    println!("capacity {} len {} reversed {:?}", small.capacity(), small.len(), small.iter().rev().collect::<Vec<_>>());
}
```

```console
$ cd ringbuf
$ cargo run -q
evicted 20.5
evicted 21
[22.5 23 19.5 18] (4/4)  newest=Some(18.0)  temps[0]=22.5
Some(Summary { count: 4, min: 18.0, max: 23.0, mean: 20.75 })
Some(2.0)
None
[Reading { sensor: "b", celsius: 21.5 }, Reading { sensor: "c", celsius: 19.0 }]
b:21.5 c:19 | [21.5, 19.0]
[8, 9, 10] == [8, 9, 10]: true
capacity 3 len 3 reversed [10, 9, 8]
```

The unit tests run with `cargo test` (testing is covered in [guide 04](04-cargo-tooling-testing.md)):

```console
$ cd ringbuf
$ cargo test -q
...
running 3 tests
...
test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
...
```

A zero-capacity buffer is caught at compile time by the associated-const assertion:

```rust
// file: ringbuf/examples/zero.rs
use ringbuf::RingBuffer;

fn main() {
    let rb: RingBuffer<u8, 0> = RingBuffer::new();
    println!("{}", rb.len());
}
```

```console
$ cd ringbuf
$ cargo build -q --example zero 2>&1 | grep '^error'
error[E0080]: evaluation panicked: RingBuffer capacity must be at least 1
error: could not compile `ringbuf` (example "zero") due to 1 previous error
```

What this example shows about library design:

- **Generic over data, bounded per feature.** The struct has no bounds; `Display` needs `T: Display`, `PartialEq` needs `T: PartialEq`, `summary` needs `Into<f64> + Copy`. Users only pay for the capabilities they use.
- **Mirror the standard library.** `iter()`, `len()`, `is_empty()`, `push`, `pop_front`, `get` returning `Option`, `Index` panicking with a clear message, `FromIterator`/`Extend`/`IntoIterator`: users already know how to use it.
- **Return information instead of hiding it.** `push` returns the evicted item; `get` returns `Option` instead of panicking.
- **Extension traits with blanket impls** add behavior to many types at once without wrapper types.
- **Push checks to compile time** when it is cheap: the capacity is a const parameter, and an impossible capacity is a compile error.
- **Keep `unsafe` out** until a measurement shows it is needed; `Option<T>` slots cost one tag per slot (often zero, thanks to niches).

The Rust API Guidelines (see references) are a checklist for this kind of work; [guide 10](10-idioms-design-troubleshooting.md) covers API design in more depth, and [guide 04](04-cargo-tooling-testing.md) shows how to document, test and publish such a crate.

---

## 15. Coming from C++, Java or C#

| Concept | C++ | Java | C# | Rust |
|---|---|---|---|---|
| Interface | abstract class / concept (C++20) | `interface` | `interface` | `trait` |
| Implementing it | inheritance | `implements` in the class | `: IFoo` in the class | separate `impl Trait for Type`, even for foreign types (orphan rule) |
| Default methods | virtual with body | `default` methods | default interface methods | provided methods |
| Generics compiled as | templates, monomorphized, checked at instantiation | erased, boxed | reified; shared code for references, specialized for value types | monomorphized, checked at definition against bounds |
| Constraints | concepts / SFINAE | `<T extends Foo>` | `where T : IFoo` | `T: Trait`, `where` clauses |
| Dynamic dispatch | `virtual`, vtable pointer in the object | every non-final method | `virtual` / interfaces | only through `dyn Trait`; vtable pointer in the fat pointer |
| Static ("class") methods in interfaces | static member functions | static methods | static abstract members (C# 11) | associated functions and constants |
| Operator overloading | `operator+` free or member | none | `operator +` static | `impl Add for T` |
| Lambdas | `[&]`, `[=]` capture lists | captures effectively-final variables | captures variables by reference (closures) | `Fn`/`FnMut`/`FnOnce`, borrow or `move` |
| Iterators | begin/end pairs, ranges (C++20) | `Iterator`, `Stream` | `IEnumerable`, LINQ | `Iterator` with lazy adapters |
| Variance | none for templates | wildcards `? extends` | `in`/`out` on interfaces | only for lifetimes, inferred |
| Lifetimes | none (your responsibility) | GC | GC | checked lifetimes |

Notes for each audience:

- **C++**: think of a trait bound as a concept that is checked *inside* the generic too. There is no specialization on stable, no SFINAE, no variadic generics; macros fill some of those gaps. `dyn Trait` is the only `virtual`, and it lives in the pointer, not the object.
- **Java**: there is no type erasure; `Vec<i32>` stores plain `i32`s and `largest::<i32>` is its own compiled function. Generic methods cannot be overridden through `dyn` (dyn compatibility). Streams map to iterators almost one-to-one (`map`, `filter`, `collect`), but Rust's are lazy all the way and cost nothing to create.
- **C#**: LINQ-to-objects maps to iterator adapters (`Select` → `map`, `Where` → `filter`, `SelectMany` → `flat_map`, `Aggregate` → `fold`, `ToList` → `collect`). Extension methods map to extension traits. `IDisposable` + `using` map to `Drop`.

---

## 16. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Missing trait bound in a generic function | E0369 *binary operation cannot be applied* / E0599 *method not found* / E0277 | add the bound the compiler suggests (`T: PartialOrd`) |
| Putting bounds on the struct definition | every `impl` and user must repeat them | put bounds on the `impl` blocks that need them |
| `#[derive(Clone)]` on a generic wrapper of `Rc<T>`/`PhantomData<T>` | `Clone` only available when `T: Clone` | implement `Clone` by hand without the bound |
| Returning different types from `-> impl Trait` | E0308 *`if` and `else` have incompatible types* | an enum, `Box<dyn Trait>`, or `Either`-style wrapper |
| Generic method in a trait you want to use as `dyn` | E0038 *the trait is not dyn compatible* | take `&dyn Trait` arguments; or add `where Self: Sized` to that method |
| `Box<dyn Trait>` storing a borrowing closure | *borrowed value does not live long enough*, *argument requires that X is borrowed for 'static* | `Box<dyn Trait + 'a>`, or move owned data into the closure |
| Implementing a foreign trait for a foreign type | E0117 orphan rule | a newtype wrapper, or your own trait |
| Method name clash between traits | the inherent method is called / E0034 *multiple applicable items* | `Trait::method(&x)` or `<T as Trait>::method(&x)` |
| Lifetime on `&self` methods returning data borrowed from an argument | *lifetime may not live long enough*, callers can't drop `self` | annotate: `fn f<'a>(&self, x: &'a str) -> &'a str` |
| Hidden lifetimes in return types | `mismatched_lifetime_syntaxes` warning | write `'_`: `Iter<'_, T>` |
| `T: 'static` read as "lives forever" | refusing owned values unnecessarily, or confusion with `&'static` | `T: 'static` means "owns its data"; `String` qualifies |
| Struct holding references that must outlive their source | E0597 / E0515 chains, lifetimes everywhere | own the data (`String`, `Vec`), use indexes, `Rc`/`Arc` |
| Accepting `Fn` when `FnMut` would do | callers can't pass closures that mutate (E0594) | accept the weakest trait: `FnOnce` < `FnMut` < `Fn` |
| Forgetting `move` on a closure returned or sent to a thread | E0373 *closure may outlive the current function* | `move |...|` |
| Building an iterator chain without consuming it | warning *unused `Map` that must be used*; nothing happens | call a consumer (`collect`, `for_each`, `sum`) or use a `for` loop |
| `collect()` without a target type | E0282/E0283/E0284 *type annotations needed* | annotate the binding or use `collect::<Vec<_>>()` |
| `iter()` on an array/`Vec` when owned values are needed | items are `&T`, type mismatches | `into_iter()`, `.copied()`, `.cloned()` |
| `sort()` on `Vec<f64>` | E0277 *the trait `Ord` is not implemented for `f64`* | `sort_by(f64::total_cmp)` |
| Implementing `PartialEq` by hand but deriving `Hash` | `HashMap` lookups silently fail | implement `Hash` from the same fields as `eq` |
| Implementing `PartialOrd` inconsistent with `Ord` | strange sort results | `partial_cmp` returns `Some(self.cmp(other))` |
| `+ use<..>` omitted on an `impl Trait` that doesn't borrow (edition 2024) | E0597/E0505 at call sites holding the result | add `+ use<T>` (list only what is really captured) |
| Expecting const generic arithmetic (`[T; N + 1]`) | *generic parameters may not be used in const operations* | associated consts, a second parameter, or runtime lengths |

---

## 17. Cheat sheet

```rust
// Generics
fn f<T: Trait + Other>(x: T) {}                  fn f(x: impl Trait) {}
fn f<T>(x: T) where T: Trait, T::Assoc: Debug {}
struct S<T, const N: usize = 4> { items: [T; N] }
impl<T> S<T> {}   impl S<f64> {}   impl<T: Display> S<T> {}
"5".parse::<i32>()  iter.collect::<Vec<_>>()  let a: [u8; _] = [0; 3];

// Traits
trait Shape: Debug {                             // supertrait
    const SIDES: u32;                            // associated const
    type Unit;                                   // associated type
    fn area(&self) -> f64;                       // required
    fn describe(&self) -> String { format!("{:?}", self) } // provided
    fn make() -> Self where Self: Sized;         // excluded from dyn
}
impl Shape for Circle { const SIDES: u32 = 0; type Unit = Meters; fn area(&self) -> f64 { 1.0 } fn make() -> Self { Circle } }
impl<T: Display + ?Sized> MyExt for T {}         // blanket impl
<Type as Trait>::method(&x);  Trait::method(&x);  // disambiguation
struct Wrapper(Vec<String>);                     // newtype for the orphan rule

// Operators: impl std::ops::{Add, Sub, Mul, Neg, AddAssign, Index, IndexMut} for T
impl Add for V { type Output = V; fn add(self, o: V) -> V { .. } }

// Trait objects
let v: Vec<Box<dyn Shape>>;  fn f(s: &dyn Shape) {}  Arc<dyn Trait + Send + Sync>
let up: &dyn Super = sub_obj;          // upcasting (1.86)
let any: Box<dyn Any> = b; any.downcast::<T>()

// Lifetimes
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {}
struct Parser<'src> { rest: &'src str }   impl<'src> Parser<'src> {}   Parser<'_>
fn f<T: 'static>(t: T) {}   fn g<'a, 'b: 'a>() {}   where F: for<'a> Fn(&'a str) -> &'a str

// Closures
let add = |a, b| a + b;  let c = move || data.len();
fn takes<F: Fn(i32) -> i32>(f: F) {}  FnMut  FnOnce  &dyn Fn()  Box<dyn FnMut(&str) + 'a>
fn adder(n: i32) -> impl Fn(i32) -> i32 { move |x| x + n }
async |x| { .. }   F: AsyncFn(u32) -> String       // 1.85

// Iterators
v.iter() / v.iter_mut() / v.into_iter()
.map .filter .filter_map .flat_map .flatten .enumerate .zip .chain .rev .take .skip
.take_while .skip_while .map_while .step_by .peekable .scan .inspect .cycle .copied .cloned
.collect .sum .product .count .min .max .min_by_key .max_by .fold .reduce .any .all
.find .find_map .position .nth .last .partition .unzip .try_fold .for_each
iter::from_fn  iter::successors  iter::repeat  iter::once  Vec::from_fn
impl Iterator for X { type Item = T; fn next(&mut self) -> Option<T> {} }
impl IntoIterator for &X / &mut X / X;  impl FromIterator<T> for X;  impl Extend<T> for X

// Advanced types
struct UserId(u64);  type Res<T> = Result<T, String>;  fn f() -> ! { loop {} }  Result<T, !>
fn f<T: ?Sized>(x: &T) {}  PhantomData<T>  PhantomData<fn() -> T>
type Item<'a> where Self: 'a;                    // GAT
fn f(&self) -> impl Iterator<Item = u32>;        // RPITIT (in traits)
fn f<T>(x: &[T]) -> impl Iterator<Item = usize> + use<T> {}  // precise capturing
const fn f() {}  const { expr }  const CHECK: () = assert!(N > 0);
```

---

## 18. Official references

- The Rust Programming Language: generics, traits and lifetimes (chapter 10): https://doc.rust-lang.org/book/ch10-00-generics.html ; closures and iterators (chapter 13): https://doc.rust-lang.org/book/ch13-00-functional-features.html ; trait objects (chapter 18): https://doc.rust-lang.org/book/ch18-02-trait-objects.html ; advanced traits and types (chapter 20): https://doc.rust-lang.org/book/ch20-00-advanced-features.html
- The Rust Reference: traits and dyn compatibility: https://doc.rust-lang.org/reference/items/traits.html ; trait objects: https://doc.rust-lang.org/reference/types/trait-object.html ; lifetime elision: https://doc.rust-lang.org/reference/lifetime-elision.html ; subtyping and variance: https://doc.rust-lang.org/reference/subtyping.html ; closure types: https://doc.rust-lang.org/reference/types/closure.html ; `impl Trait`: https://doc.rust-lang.org/reference/types/impl-trait.html ; const generics: https://doc.rust-lang.org/reference/items/generics.html#const-generics ; orphan rules: https://doc.rust-lang.org/reference/items/implementations.html#orphan-rules ; the never type: https://doc.rust-lang.org/reference/types/never.html ; diagnostic attributes: https://doc.rust-lang.org/reference/attributes/diagnostics.html
- Standard library: `std::iter`: https://doc.rust-lang.org/std/iter/ ; `std::ops`: https://doc.rust-lang.org/std/ops/ ; `std::convert`: https://doc.rust-lang.org/std/convert/ ; `std::fmt`: https://doc.rust-lang.org/std/fmt/ ; `std::marker::PhantomData`: https://doc.rust-lang.org/std/marker/struct.PhantomData.html ; `std::any`: https://doc.rust-lang.org/std/any/
- The Rustonomicon (variance, `PhantomData`, drop check, HRTB): https://doc.rust-lang.org/nomicon/
- The Edition Guide, Rust 2024: RPIT lifetime capture rules: https://doc.rust-lang.org/edition-guide/rust-2024/rpit-lifetime-capture.html
- Rust API Guidelines: https://rust-lang.github.io/api-guidelines/
- Release notes (async closures 1.85, trait upcasting 1.86, precise capturing in traits 1.87, inferred const arguments 1.89, never type 1.100): https://github.com/rust-lang/rust/blob/master/RELEASES.md
- RFC 3668 (async closures): https://rust-lang.github.io/rfcs/3668-async-closures.html ; RFC 3617 (precise capturing): https://rust-lang.github.io/rfcs/3617-precise-capturing.html
