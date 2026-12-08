# Standard library: collections, errors and I/O

The Rust standard library (`std`) is small compared with Java's or .NET's, but what it has is carefully designed and used everywhere: growable arrays and hash maps, UTF-8 strings, the `Result` type and the `Error` trait, smart pointers, files, processes and clocks. This guide covers that toolbox in depth: how each collection works and what it costs, how text works in a UTF-8 world (and why `s[0]` does not compile), how to design and propagate errors (with the `thiserror` and `anyhow` crates as well), when to reach for `Box`, `Rc`, `Arc`, `Cow`, `Cell` and `RefCell`, and how to talk to the operating system: files, directories, standard input and output, child processes, environment variables and time. It ends with a small program from the orders domain that uses most of it.

It assumes you know the language basics from [guide 01](01-language-basics-and-ownership.md) (ownership, borrowing, structs, enums, pattern matching) and the abstractions from [guide 02](02-traits-generics-lifetimes.md) (traits, generics, closures, iterators). Threads, `Mutex`, `Arc` in concurrent code and async I/O are in [guide 05](05-concurrency-and-async.md); `Cargo.toml`, tests and tooling in [guide 04](04-cargo-tooling-testing.md); sockets, signals and command-line parsing with Clap in [guide 09](09-cli-and-systems-programming.md).

> **Every example was run.** Each source file starts with a `// file:` comment (or `# file:` for `Cargo.toml`). The `console` blocks show the real commands and their real output, produced with Rust **1.100.1** (edition 2024) on x86-64 Linux. A line `...` in an output stands for lines that were left out, and `<any>` marks a part that changes from run to run (thread ids, timings, temporary paths). Most examples are small binaries in `src/bin/` of one package per topic, so a block such as `cargo run -q --bin vec_basics` builds and runs just that file. `-q` hides Cargo's own progress lines; compiler warnings and errors are still shown.

Crate versions used (the latest stable releases in December 2026): `thiserror` 2.0.21, `anyhow` 1.0.105, `unicode-segmentation` 1.13.3, `rustc-hash` 2.1.4, `jiff` 1.1.0, `chrono` 0.4.45.

## Table of Contents

1. [The standard library at a glance](#1-the-standard-library-at-a-glance)
2. [`Vec<T>` in depth](#2-vect-in-depth)
3. [`VecDeque<T>` and `LinkedList<T>`](#3-vecdequet-and-linkedlistt)
4. [`HashMap` and `HashSet`](#4-hashmap-and-hashset)
5. [`BTreeMap` and `BTreeSet`](#5-btreemap-and-btreeset)
6. [`BinaryHeap<T>`](#6-binaryheapt)
7. [Choosing a collection](#7-choosing-a-collection)
8. [Strings and text](#8-strings-and-text)
9. [Formatting](#9-formatting)
10. [Parsing text](#10-parsing-text)
11. [OS strings, paths and C strings](#11-os-strings-paths-and-c-strings)
12. [Error handling: panic, `Option` and `Result`](#12-error-handling-panic-option-and-result)
13. [Custom error types and the `Error` trait](#13-custom-error-types-and-the-error-trait)
14. [`thiserror` and `anyhow`](#14-thiserror-and-anyhow)
15. [Designing errors; `main`, exit codes and panics](#15-designing-errors-main-exit-codes-and-panics)
16. [Smart pointers](#16-smart-pointers)
17. [Interior mutability](#17-interior-mutability)
18. [Files and I/O](#18-files-and-io)
19. [Directories, metadata and permissions](#19-directories-metadata-and-permissions)
20. [Standard input, output and error](#20-standard-input-output-and-error)
21. [Processes](#21-processes)
22. [Environment and arguments](#22-environment-and-arguments)
23. [Time](#23-time)
24. [Complete example: an orders report tool](#24-complete-example-an-orders-report-tool)
25. [Common pitfalls](#25-common-pitfalls)
26. [Cheat sheet](#26-cheat-sheet)
27. [Official references](#27-official-references)

---

## 1. The standard library at a glance

The standard library is really three crates layered on top of each other:

| Crate | Needs | Contains |
|---|---|---|
| `core` | nothing (no heap, no OS) | primitive types, `Option`, `Result`, iterators, `fmt`, `Cell`, slices and `str` methods |
| `alloc` | a heap allocator | `Box`, `Vec`, `String`, `Rc`, `Arc`, `BTreeMap`, `VecDeque`, `BinaryHeap`, `format!` |
| `std` | an operating system | everything above, re-exported, plus `HashMap`, files, threads, processes, `env`, `net`, `time::Instant` |

A normal program links `std` and never mentions the other two. Embedded and kernel code uses `#![no_std]` and gets only `core` (plus `alloc` if it has a heap); see [guide 07](07-performance-and-low-level.md). That split explains a few surprises: `HashMap` is only in `std` because its default hasher needs random seeds from the OS, while `BTreeMap` needs no randomness and lives in `alloc`.

The modules you will use most:

| Module | What it gives you | Section |
|---|---|---|
| `std::vec`, `std::collections` | `Vec`, `VecDeque`, `LinkedList`, `HashMap`, `HashSet`, `BTreeMap`, `BTreeSet`, `BinaryHeap` | [2](#2-vect-in-depth)–[7](#7-choosing-a-collection) |
| `std::string`, `std::str`, `std::char` | `String`, `&str` methods, `char` | [8](#8-strings-and-text) |
| `std::fmt` | `format!`, `Display`, `Debug`, `Write` | [9](#9-formatting) |
| `std::ffi`, `std::path` | `OsString`, `CString`, `Path`, `PathBuf` | [11](#11-os-strings-paths-and-c-strings) |
| `std::error`, `std::result`, `std::option` | `Error`, `Result`, `Option` | [12](#12-error-handling-panic-option-and-result)–[15](#15-designing-errors-main-exit-codes-and-panics) |
| `std::boxed`, `std::rc`, `std::sync`, `std::borrow` | `Box`, `Rc`, `Weak`, `Arc`, `Cow`, `OnceLock`, `LazyLock` | [16](#16-smart-pointers) |
| `std::cell` | `Cell`, `RefCell`, `OnceCell`, `LazyCell` | [17](#17-interior-mutability) |
| `std::io`, `std::fs` | `Read`, `Write`, `BufRead`, `File`, directories | [18](#18-files-and-io)–[20](#20-standard-input-output-and-error) |
| `std::process`, `std::env` | `Command`, `ExitCode`, arguments, environment | [21](#21-processes), [22](#22-environment-and-arguments) |
| `std::time` | `Instant`, `Duration`, `SystemTime` | [23](#23-time) |
| `std::net`, `std::thread`, `std::sync` | sockets, threads, locks, channels | guides [05](05-concurrency-and-async.md) and [09](09-cli-and-systems-programming.md) |

The **prelude** is the set of names every module imports automatically: `Option`, `Some`, `None`, `Result`, `Ok`, `Err`, `Vec`, `String`, `Box`, `ToString`, `ToOwned`, `Clone`, `Copy`, `Iterator`, `IntoIterator`, `Extend`, `FromIterator`, `TryFrom`, `TryInto`, `Drop`, the `Fn*` traits, and a few more. Anything else, including `HashMap` and `Rc`, needs a `use`.

> **Reading the API docs.** `rustup doc --std` opens the standard library documentation offline. On a type's page, the methods listed under `impl<T> Deref for Vec<T>` (or "Methods from `Deref<Target = [T]>`") are the *slice* methods a `Vec` gets for free: `sort`, `iter`, `contains`, `binary_search`, `chunks`… Many "missing" `Vec` or `String` methods are there.

---

## 2. `Vec<T>` in depth

`Vec<T>` is the default collection: a growable array stored on the heap. A `Vec` value itself is three machine words on the stack: a **pointer** to the heap buffer, a **capacity** (how many elements fit in the buffer) and a **length** (how many are in use). `len <= capacity` always.

```text
stack:  Vec { ptr ─────┐, cap: 4, len: 3 }
                       ▼
heap:   [ 10 | 20 | 30 | (unused) ]
```

### Creating vectors and the basic operations

Set up a package for this guide's collection examples. It has no dependencies except `rustc-hash`, used once in [section 4](#4-hashmap-and-hashset).

```toml
# file: collections/Cargo.toml
[package]
name = "collections"
version = "0.1.0"
edition = "2024"

[dependencies]
rustc-hash = "2.1.4"
```

```rust
// file: collections/src/bin/vec_basics.rs
fn main() {
    // Creating
    let empty: Vec<i32> = Vec::new();        // no allocation yet
    let literal = vec![1, 2, 3];             // the vec! macro
    let zeros = vec![0u8; 5];                // five copies of 0 (needs Clone)
    let from_iter: Vec<u32> = (1..=4).map(|n| n * n).collect();
    let from_array = Vec::from([7, 8, 9]);
    let from_slice = [1.5, 2.5].to_vec();
    println!("{empty:?} {literal:?} {zeros:?} {from_iter:?} {from_array:?} {from_slice:?}");

    // Adding and removing at the end: O(1) (amortized for push)
    let mut v = vec![10, 20, 30];
    v.push(40);
    let last = v.pop();                      // Option<T>: None if empty
    println!("{v:?} popped {last:?}");

    // In the middle: O(n), everything after the index moves
    v.insert(1, 15);                         // [10, 15, 20, 30]
    let removed = v.remove(0);               // 10; [15, 20, 30]
    println!("{v:?} removed {removed}");

    // swap_remove: O(1), moves the LAST element into the hole (order changes)
    let mut w = vec!['a', 'b', 'c', 'd'];
    let gone = w.swap_remove(0);
    println!("{w:?} swap_removed {gone}");

    // Reading: indexing panics when out of bounds, get() returns Option
    println!("{} {:?} {:?}", v[0], v.get(1), v.get(99));
    println!("first {:?} last {:?}", v.first(), v.last());

    // Changing in place
    v[0] = 16;
    if let Some(x) = v.get_mut(1) {
        *x += 1;
    }
    v.swap(0, 2);
    println!("{v:?} len {} contains 21? {}", v.len(), v.contains(&21));

    // Growing from other collections
    v.extend([100, 200]);                    // any IntoIterator
    v.extend_from_slice(&[300]);             // a slice of Clone items
    let mut other = vec![1, 2];
    v.append(&mut other);                    // moves all of `other`; it is now empty
    println!("{v:?} other={other:?}");

    v.truncate(3);                           // drop everything after index 3
    println!("{v:?}");
    v.clear();                               // len 0, capacity unchanged
    println!("{v:?} empty? {}", v.is_empty());
}
```

```console
$ cd collections
$ cargo run -q --bin vec_basics
[] [1, 2, 3] [0, 0, 0, 0, 0] [1, 4, 9, 16] [7, 8, 9] [1.5, 2.5]
[10, 20, 30] popped Some(40)
[15, 20, 30] removed 10
['d', 'b', 'c'] swap_removed a
15 Some(20) None
first Some(15) last Some(30)
[30, 21, 16] len 3 contains 21? true
[30, 21, 16, 100, 200, 300, 1, 2] other=[]
[30, 21, 16]
[] empty? true
```

### Iterating: by reference, by mutable reference, by value

How you write the `for` loop decides whether you borrow the vector or consume it. This is the single most important detail when working with any collection.

```rust
// file: collections/src/bin/vec_iterate.rs
fn main() {
    let mut names = vec![String::from("ann"), String::from("bob")];

    for name in &names {             // &Vec<String> -> yields &String
        print!("{name} ");
    }
    println!();

    for name in &mut names {         // &mut Vec<String> -> yields &mut String
        name.make_ascii_uppercase();
    }
    println!("{names:?}");

    for (i, name) in names.iter().enumerate() {   // same as &names, with an index
        println!("{i}: {name}");
    }

    for name in names {              // Vec<String> -> yields String; `names` is moved
        let owned: String = name;
        print!("[{owned}] ");
    }
    println!();
    // println!("{names:?}");        // error[E0382]: borrow of moved value: `names`

    // Removing while iterating: do not loop over indices; use retain or extract_if
    let mut nums = vec![1, 2, 3, 4, 5, 6];
    nums.retain(|&n| n % 3 != 0);                // keep what matches
    println!("{nums:?}");
    let evens: Vec<i32> = nums.extract_if(.., |n| *n % 2 == 0).collect();
    println!("kept {nums:?}, extracted {evens:?}");

    // retain_mut: change the elements you keep
    let mut scores = vec![50, 85, 99, 30];
    scores.retain_mut(|s| {
        *s += 1;
        *s > 50
    });
    println!("{scores:?}");
}
```

```console
$ cd collections
$ cargo run -q --bin vec_iterate
ann bob
["ANN", "BOB"]
0: ANN
1: BOB
[ANN] [BOB]
[1, 2, 4, 5]
kept [1, 5], extracted [2, 4]
[51, 86, 100]
```

`extract_if(range, predicate)` (stable since Rust 1.87) removes and yields the matching elements in one pass, so you get both halves without cloning. The range argument limits the scan; `..` means the whole vector.

### Capacity and growth

When `push` finds `len == capacity`, the vector allocates a bigger buffer, moves every element into it and frees the old one. To keep `push` O(1) on average, the capacity **grows geometrically**: the current implementation doubles it (starting at 4 for small element types). The exact numbers are an implementation detail that the docs do not promise; this program shows what Rust 1.100 does:

```rust
// file: collections/src/bin/vec_capacity.rs
fn main() {
    let mut v: Vec<u64> = Vec::new();
    println!("new: len {} cap {}", v.len(), v.capacity()); // no allocation yet

    let mut last_cap = v.capacity();
    let mut reallocs = 0;
    let mut moves = 0;
    let mut last_ptr = v.as_ptr();
    for i in 0..1000 {
        v.push(i);
        if v.capacity() != last_cap {
            reallocs += 1;
            if v.as_ptr() != last_ptr {
                moves += 1;
            }
            println!("len {:>4} -> cap {:>4}", v.len(), v.capacity());
            last_cap = v.capacity();
            last_ptr = v.as_ptr();
        }
    }
    println!("{reallocs} capacity changes (the buffer moved {moves} times) for 1000 pushes");

    // Preallocate when you know the size: one allocation, no moves
    let mut exact: Vec<u64> = Vec::with_capacity(1000);
    let p = exact.as_ptr();
    exact.extend(0..1000);
    println!("with_capacity: cap {} same buffer? {}", exact.capacity(), p == exact.as_ptr());

    // reserve(n): room for at least n MORE elements (may over-allocate)
    // reserve_exact(n): room for exactly n more (still "may" round up)
    let mut a: Vec<u8> = vec![1, 2, 3];
    a.reserve(10);
    let mut b: Vec<u8> = vec![1, 2, 3];
    b.reserve_exact(10);
    println!("reserve: cap {}, reserve_exact: cap {}", a.capacity(), b.capacity());

    // clear() keeps the buffer; shrink_to_fit() gives memory back
    v.clear();
    println!("after clear: len {} cap {}", v.len(), v.capacity());
    v.shrink_to_fit();
    println!("after shrink_to_fit: cap {}", v.capacity());

    // collect() from an iterator with a known length allocates once
    let squares: Vec<u64> = (0..100).map(|x| x * x).collect();
    println!("collect: len {} cap {}", squares.len(), squares.capacity());

    // Zero-sized types never allocate: capacity is "infinite"
    let units: Vec<()> = Vec::new();
    println!("Vec<()> cap = {}", units.capacity() == usize::MAX);
}
```

```console
$ cd collections
$ cargo run -q --bin vec_capacity
new: len 0 cap 0
len    1 -> cap    4
len    5 -> cap    8
len    9 -> cap   16
len   17 -> cap   32
len   33 -> cap   64
len   65 -> cap  128
len  129 -> cap  256
len  257 -> cap  512
len  513 -> cap 1024
9 capacity changes (the buffer moved 2 times) for 1000 pushes
with_capacity: cap 1000 same buffer? true
reserve: cap 13, reserve_exact: cap 13
after clear: len 0 cap 1024
after shrink_to_fit: cap 0
collect: len 100 cap 100
Vec<()> cap = true
```

What to take from it:

- Nine capacity changes for a thousand pushes: doubling makes the total copying work proportional to the final length (1 + 2 + 4 + … < 2n), which is why `push` is **amortized** O(1).
- Every reallocation **may move the buffer**. Here the allocator managed to grow the block in place most of the time and moved it only twice, but you cannot know in advance. Any pointer or reference into the old buffer would dangle, and that is exactly what the borrow checker prevents (next example).
- If you know (roughly) how many elements will come, `Vec::with_capacity` or `reserve` avoids all of that. `collect` does it for you when the iterator reports an exact size.
- `clear` and `truncate` never free memory. A long-lived vector that once held a million items keeps that buffer until `shrink_to_fit` or until it is dropped. That is usually what you want (reuse), but it can look like a leak.

### Why you cannot push while holding a reference

```toml
# file: oops/Cargo.toml
[package]
name = "oops"
version = "0.1.0"
edition = "2024"
```

```rust
// file: oops/src/main.rs
// ❌ does not compile: `first` points into the buffer that push may move
fn main() {
    let mut v = vec![1, 2, 3];
    let first = &v[0];
    v.push(4);
    println!("{first}");
}
```

```console
$ cd oops
$ cargo build -q
error[E0502]: cannot borrow `v` as mutable because it is also borrowed as immutable
 --> src/main.rs:6:5
  |
5 |     let first = &v[0];
  |                  - immutable borrow occurs here
6 |     v.push(4);
  |     ^^^^^^^^^ mutable borrow occurs here
7 |     println!("{first}");
  |                ----- immutable borrow later used here

For more information about this error, try `rustc --explain E0502`.
error: could not compile `oops` (bin "oops") due to 1 previous error
```

In C++ the same code compiles and is undefined behavior whenever `push_back` reallocates. Rust rejects it statically. The fix is to finish using the reference before mutating, copy the value out (`let first = v[0];`), or keep an **index** instead of a reference.

### Slices: the methods `Vec` borrows

`&v[..]`, `&v[1..3]` and `v.as_slice()` give a `&[T]`, and a `Vec<T>` derefs to `[T]` automatically, so every slice method works on a vector. Functions should take `&[T]` (or `&mut [T]`) rather than `&Vec<T>`: they then accept arrays, vectors and sub-slices alike.

```rust
// file: collections/src/bin/vec_slices.rs
fn sum(values: &[i64]) -> i64 {          // accepts &Vec<i64>, &[i64; N], &v[a..b]
    values.iter().sum()
}

fn main() {
    let v = vec![5, 3, 8, 1, 9, 2];
    let arr = [1, 2, 3];
    println!("{} {} {}", sum(&v), sum(&arr), sum(&v[1..3]));

    // Splitting without copying
    let (left, right) = v.split_at(2);
    println!("{left:?} {right:?}");
    if let Some((head, tail)) = v.split_first() {
        println!("head {head} tail {tail:?}");
    }

    // Windows and chunks
    let w: Vec<i64> = v.windows(2).map(|p| p[1] - p[0]).collect();   // deltas
    println!("deltas {w:?}");
    for chunk in v.chunks(4) {                                       // last chunk may be short
        print!("{chunk:?} ");
    }
    println!();
    let (pairs, rest) = v.as_chunks::<4>();                           // fixed-size arrays
    println!("as_chunks: {pairs:?} rest {rest:?}");

    // Searching
    println!("{:?} {:?}", v.iter().position(|&x| x == 8), v.iter().max());
    println!("starts_with {}, ends_with {}", v.starts_with(&[5, 3]), v.ends_with(&[2]));

    // Sorting (needs &mut)
    let mut s = v.clone();
    s.sort();                                    // stable merge sort, O(n log n)
    println!("sorted {s:?}");
    println!("binary_search(8) = {:?}, (4) = {:?}", s.binary_search(&8), s.binary_search(&4));
    s.sort_unstable_by(|a, b| b.cmp(a));         // faster, does not keep equal items in order
    println!("descending {s:?}");
    s.reverse();
    s.rotate_left(2);
    println!("rotated {s:?}");

    // Partial selection: k-th smallest in O(n) on average
    let mut t = v.clone();
    let mid = t.len() / 2;
    let (_, median, _) = t.select_nth_unstable(mid);
    println!("median-ish {median}");

    // Joining and concatenating
    let words = vec!["a", "b", "c"];
    println!("{} {:?}", words.join("-"), [[1, 2], [3, 4]].concat());

    // Deduplication works on CONSECUTIVE equal items: sort first
    let mut d = vec![3, 1, 3, 2, 1];
    d.dedup();
    println!("dedup without sort: {d:?}");
    d.sort();
    d.dedup();
    println!("sort + dedup: {d:?}");
}
```

```console
$ cd collections
$ cargo run -q --bin vec_slices
28 6 11
[5, 3] [8, 1, 9, 2]
head 5 tail [3, 8, 1, 9, 2]
deltas [-2, 5, -7, 8, -7]
[5, 3, 8, 1] [9, 2]
as_chunks: [[5, 3, 8, 1]] rest [9, 2]
Some(2) Some(9)
starts_with true, ends_with true
sorted [1, 2, 3, 5, 8, 9]
binary_search(8) = Ok(4), (4) = Err(3)
descending [9, 8, 5, 3, 2, 1]
rotated [3, 5, 8, 9, 1, 2]
median-ish 5
a-b-c [1, 2, 3, 4]
dedup without sort: [3, 1, 3, 2, 1]
sort + dedup: [1, 2, 3]
```

`binary_search` returns `Ok(index)` when it finds the value and `Err(index)` when it does not, where `index` is the position at which the value could be inserted to keep the slice sorted (`s.insert(i, 4)` after `Err(i)`). It only gives correct answers on a sorted slice; on an unsorted one it returns some meaningless position, not an error.

### Sorting by keys, and sorting floats

```rust
// file: collections/src/bin/vec_sorting.rs
use std::cmp::Reverse;

#[derive(Debug, Clone)]
struct Item {
    name: &'static str,
    price_cents: u32,
    rating: f64,
}

fn main() {
    let mut items = vec![
        Item { name: "pen", price_cents: 250, rating: 4.5 },
        Item { name: "ink", price_cents: 900, rating: 4.9 },
        Item { name: "pad", price_cents: 250, rating: 3.8 },
        Item { name: "cap", price_cents: 120, rating: 4.5 },
    ];

    // By one key
    items.sort_by_key(|i| i.price_cents);
    println!("{:?}", items.iter().map(|i| i.name).collect::<Vec<_>>());

    // Descending with Reverse, then by name: tuples compare left to right
    items.sort_by_key(|i| (Reverse(i.price_cents), i.name));
    println!("{:?}", items.iter().map(|i| i.name).collect::<Vec<_>>());

    // A key that allocates (here a String) is recomputed on every comparison
    // with sort_by_key; sort_by_cached_key computes it once per element.
    items.sort_by_cached_key(|i| i.name.to_uppercase());
    println!("{:?}", items.iter().map(|i| i.name).collect::<Vec<_>>());

    // f64 is not Ord (NaN is not comparable), so sort() and sort_by_key() refuse it.
    // total_cmp gives a total order that also places NaN.
    items.sort_by(|a, b| b.rating.total_cmp(&a.rating).then_with(|| a.name.cmp(b.name)));
    println!("{:?}", items.iter().map(|i| (i.name, i.rating)).collect::<Vec<_>>());

    let mut xs = vec![2.5, f64::NAN, -1.0, 0.0];
    xs.sort_by(f64::total_cmp);
    println!("{xs:?}");

    // is_sorted (and is_sorted_by_key) check without sorting
    println!("{}", [1, 2, 2, 5].is_sorted());
}
```

```console
$ cd collections
$ cargo run -q --bin vec_sorting
["cap", "pen", "pad", "ink"]
["ink", "pad", "pen", "cap"]
["cap", "ink", "pad", "pen"]
[("ink", 4.9), ("cap", 4.5), ("pen", 4.5), ("pad", 3.8)]
[-1.0, 0.0, 2.5, NaN]
true
```

### Draining, splicing and splitting

```rust
// file: collections/src/bin/vec_drain.rs
fn main() {
    // drain(range): remove a range and iterate the removed items
    let mut v: Vec<i32> = (1..=10).collect();
    let middle: Vec<i32> = v.drain(3..7).collect();
    println!("{v:?} drained {middle:?}");

    // drain(..) empties the vector but keeps its buffer: reuse it in a loop
    let mut batch = Vec::with_capacity(4);
    let mut sent = Vec::new();
    for n in 1..=9 {
        batch.push(n);
        if batch.len() == 4 {
            sent.push(batch.drain(..).sum::<i32>());
        }
    }
    println!("batch sums {sent:?}, leftover {batch:?}, capacity kept: {}", batch.capacity());

    // splice: replace a range with the items of an iterator (lengths may differ)
    let mut s = vec![1, 2, 3, 4, 5];
    let replaced: Vec<i32> = s.splice(1..3, [20, 30, 40]).collect();
    println!("{s:?} replaced {replaced:?}");

    // split_off(at): keep [..at], return [at..] as a new vector
    let mut head = vec!['a', 'b', 'c', 'd'];
    let tail = head.split_off(2);
    println!("{head:?} {tail:?}");

    // dedup_by_key: collapse runs with the same key
    let mut log = vec!["ok 1", "ok 2", "err 3", "ok 4", "ok 5"];
    log.dedup_by_key(|line| line.split(' ').next().unwrap().to_string());
    println!("{log:?}");

    // Mutable access to two elements at once
    let mut nums = vec![1, 2, 3, 4];
    if let Ok([a, b]) = nums.get_disjoint_mut([0, 3]) {
        std::mem::swap(a, b);
    }
    println!("{nums:?}");
    let (left, right) = nums.split_at_mut(2);     // the classic way
    left[0] += right[1];
    println!("{nums:?}");

    // pop_if: pop the last element only if it matches
    let mut stack = vec![1, 2, 30];
    println!("{:?} {:?} {stack:?}", stack.pop_if(|x| *x > 10), stack.pop_if(|x| *x > 10));
}
```

```console
$ cd collections
$ cargo run -q --bin vec_drain
[1, 2, 3, 8, 9, 10] drained [4, 5, 6, 7]
batch sums [10, 26], leftover [9], capacity kept: 4
[1, 20, 30, 40, 4, 5] replaced [2, 3]
['a', 'b'] ['c', 'd']
["ok 1", "err 3", "ok 4"]
[4, 2, 3, 1]
[5, 2, 3, 1]
Some(30) None [1, 2]
```

### Vectors of vectors, and boxed slices

```rust
// file: collections/src/bin/vec_2d.rs
fn main() {
    // A jagged 2-D structure: each row is its own allocation
    let mut grid = vec![vec![0u8; 4]; 3];        // 3 rows of 4 (vec! clones the row)
    grid[1][2] = 7;
    for row in &grid {
        println!("{row:?}");
    }

    // A dense matrix: one allocation, index arithmetic. Faster and cache-friendly.
    let (rows, cols) = (3, 4);
    let mut flat = vec![0u8; rows * cols];
    flat[cols + 2] = 7;                          // row 1, column 2
    for row in flat.chunks(cols) {
        println!("{row:?}");
    }

    // Box<[T]>: a fixed-size heap slice. Two words (ptr, len) instead of three,
    // and it says "this will not grow".
    let frozen: Box<[u8]> = flat.into_boxed_slice();
    println!("{} bytes in a Box<[u8]>, the box itself is {} bytes",
             frozen.len(), size_of::<Box<[u8]>>());
    let back: Vec<u8> = frozen.into_vec();      // and back, without copying
    println!("{}", back.len());
}
```

```console
$ cd collections
$ cargo run -q --bin vec_2d
[0, 0, 0, 0]
[0, 0, 7, 0]
[0, 0, 0, 0]
[0, 0, 0, 0]
[0, 0, 7, 0]
[0, 0, 0, 0]
12 bytes in a Box<[u8]>, the box itself is 16 bytes
12
```

---

## 3. `VecDeque<T>` and `LinkedList<T>`

### `VecDeque<T>`: a ring buffer

`VecDeque` (double-ended queue) stores its elements in a circular buffer: a `head` index tells where the first element is, and the elements may wrap around the end of the buffer. Pushing or popping at **either** end is O(1); indexing is O(1) too. Use it for queues (FIFO), sliding windows and breadth-first search.

```rust
// file: collections/src/bin/deque.rs
use std::collections::VecDeque;

fn main() {
    let mut q: VecDeque<i32> = VecDeque::with_capacity(4);
    q.push_back(1);
    q.push_back(2);
    q.push_front(0);
    q.push_back(3);
    println!("{q:?} front {:?} back {:?} q[1] = {}", q.front(), q.back(), q[1]);

    // A FIFO queue: push_back + pop_front
    while let Some(x) = q.pop_front() {
        print!("{x} ");
    }
    println!();

    // The storage may wrap: as_slices shows the two physical parts
    let mut ring: VecDeque<char> = VecDeque::with_capacity(4);
    ring.extend(['a', 'b', 'c']);
    ring.pop_front();
    ring.push_back('d');
    ring.push_back('e');
    println!("{ring:?} as_slices {:?}", ring.as_slices());
    // make_contiguous rearranges in place so a single slice can be borrowed (e.g. to sort)
    ring.make_contiguous().sort_by(|a, b| b.cmp(a));
    println!("{ring:?} as_slices {:?}", ring.as_slices());

    // Rotation and conditional pops
    let mut r: VecDeque<i32> = (1..=5).collect();
    r.rotate_left(2);
    println!("{r:?}");
    println!("{:?} {:?}", r.pop_front_if(|x| *x == 3), r.pop_back_if(|x| *x == 3));

    // A sliding window of the last 3 readings (moving average)
    let readings = [10.0, 12.0, 11.0, 15.0, 30.0, 14.0];
    let mut window: VecDeque<f64> = VecDeque::with_capacity(3);
    for r in readings {
        if window.len() == 3 {
            window.pop_front();
        }
        window.push_back(r);
        let avg: f64 = window.iter().sum::<f64>() / window.len() as f64;
        print!("{avg:.1} ");
    }
    println!();

    // Convert to and from Vec (Vec -> VecDeque is O(1); the reverse may move items)
    let v: Vec<i32> = r.into();
    let d: VecDeque<i32> = v.into();
    println!("{d:?}");
}
```

```console
$ cd collections
$ cargo run -q --bin deque
[0, 1, 2, 3] front Some(0) back Some(3) q[1] = 1
0 1 2 3
['b', 'c', 'd', 'e'] as_slices (['b', 'c', 'd'], ['e'])
['e', 'd', 'c', 'b'] as_slices (['e', 'd', 'c', 'b'], [])
[3, 4, 5, 1, 2]
Some(3) None
10.0 11.0 11.0 12.7 18.7 19.7
[4, 5, 1, 2]
```

A typical use is a breadth-first search, where the queue holds the frontier:

```rust
// file: collections/src/bin/bfs.rs
use std::collections::{HashSet, VecDeque};

// Shortest path length in a grid; '#' is a wall.
fn shortest(grid: &[&str], start: (usize, usize), goal: (usize, usize)) -> Option<usize> {
    let cells: Vec<&[u8]> = grid.iter().map(|r| r.as_bytes()).collect();
    let mut queue = VecDeque::from([(start, 0)]);
    let mut seen = HashSet::from([start]);
    while let Some(((r, c), dist)) = queue.pop_front() {
        if (r, c) == goal {
            return Some(dist);
        }
        let moves = [(r.wrapping_sub(1), c), (r + 1, c), (r, c.wrapping_sub(1)), (r, c + 1)];
        for (nr, nc) in moves {
            let open = cells.get(nr).and_then(|row| row.get(nc)).is_some_and(|&b| b != b'#');
            if open && seen.insert((nr, nc)) {
                queue.push_back(((nr, nc), dist + 1));
            }
        }
    }
    None
}

fn main() {
    let maze = ["..#....", ".##.##.", "....#..", "##.##.#", "......."];
    println!("{:?}", shortest(&maze, (0, 0), (4, 6)));
    println!("{:?}", shortest(&maze, (0, 0), (0, 3)));
}
```

```console
$ cd collections
$ cargo run -q --bin bfs
Some(10)
Some(7)
```

### `LinkedList<T>`: almost never

`LinkedList` is a doubly linked list: every element is a separate heap allocation with two pointers. Pushing and popping at the ends is O(1), and `append` joins two lists in O(1). But iterating jumps around memory, so for nearly every workload a `Vec` or `VecDeque` is faster, even for insertions in the middle of a few thousand elements. The docs themselves say: *"It is almost always better to use `Vec` or `VecDeque`."* The cursor API that would make O(1) insertion in the middle possible is still unstable in Rust 1.100.

```rust
// file: collections/src/bin/linked.rs
use std::collections::LinkedList;

fn main() {
    let mut a: LinkedList<&str> = LinkedList::new();
    a.push_back("b");
    a.push_front("a");
    let mut b = LinkedList::from(["c", "d"]);
    a.append(&mut b);                    // O(1): relinks, does not copy
    println!("{a:?} {b:?} len {}", a.len());
    let tail = a.split_off(3);           // O(n) to walk to the split point
    println!("{a:?} {tail:?}");
    println!("contains c? {}", a.contains(&"c"));
    println!("node overhead: each element costs its own allocation of {} bytes or more",
             size_of::<&str>() + 2 * size_of::<usize>());
}
```

```console
$ cd collections
$ cargo run -q --bin linked
["a", "b", "c", "d"] [] len 4
["a", "b", "c"] ["d"]
contains c? true
node overhead: each element costs its own allocation of 32 bytes or more
```

---

## 4. `HashMap` and `HashSet`

`HashMap<K, V>` maps keys to values with average O(1) insert, lookup and removal. Since Rust 1.36 it is a port of Google's SwissTable (the `hashbrown` crate): open addressing, one control byte per slot, SIMD probing. Keys must implement `Eq` and `Hash`.

### The basics and ownership of keys

```rust
// file: collections/src/bin/map_basics.rs
use std::collections::HashMap;

fn main() {
    let mut stock: HashMap<String, u32> = HashMap::new();

    // insert MOVES the key and value into the map; it returns the old value
    let key = String::from("apple");
    println!("{:?}", stock.insert(key, 3));            // None: new key
    // println!("{key}");                              // error: `key` was moved
    println!("{:?}", stock.insert("apple".to_string(), 5)); // Some(3): replaced
    stock.insert("pear".into(), 0);

    // Lookups take a borrowed form of the key: &str works for String keys
    // (because String: Borrow<str>), so no allocation is needed to look up.
    println!("{:?} {:?}", stock.get("apple"), stock.get("kiwi"));
    println!("{}", stock.contains_key("pear"));
    println!("{}", stock["apple"]);                    // panics if missing

    if let Some(n) = stock.get_mut("pear") {
        *n += 10;
    }
    println!("{:?}", stock.remove("pear"));             // Some(10)
    println!("{:?}", stock.remove_entry("apple"));      // Some(("apple", 5))
    println!("len {} empty {}", stock.len(), stock.is_empty());

    // Building maps
    let a: HashMap<&str, i32> = HashMap::from([("x", 1), ("y", 2)]);
    let b: HashMap<char, usize> = "hello".chars().rev().enumerate().map(|(i, c)| (c, i)).collect();
    // duplicate keys while collecting: the LAST one wins
    let mut b_sorted: Vec<_> = b.into_iter().collect();
    b_sorted.sort();
    println!("{} {b_sorted:?}", a["y"]);

    // get_or_insert-style defaults without the entry API
    let missing = a.get("z").copied().unwrap_or_default();
    println!("{missing}");
}
```

```console
$ cd collections
$ cargo run -q --bin map_basics
None
Some(3)
Some(5) None
true
5
Some(10)
Some(("apple", 5))
len 0 empty true
2 [('e', 3), ('h', 4), ('l', 2), ('o', 0)]
0
```

### Iteration order is random, and changes between runs

A `HashMap`'s iteration order depends on the hash values, and the default hasher is seeded randomly **per process** (and per map). The same program prints the same map in a different order from one run to the next. Never depend on it, and in output, tests or snapshots sort first or use a `BTreeMap`:

```rust
// file: collections/src/bin/map_order.rs
use std::collections::{BTreeMap, HashMap};

fn main() {
    let words = ["delta", "alpha", "charlie", "bravo", "echo"];
    let lengths: HashMap<&str, usize> = words.iter().map(|w| (*w, w.len())).collect();

    let unordered: Vec<&str> = lengths.keys().copied().collect();
    println!("hash order (varies): {unordered:?}");

    let mut sorted: Vec<(&str, usize)> = lengths.iter().map(|(k, v)| (*k, *v)).collect();
    sorted.sort();
    println!("sorted: {sorted:?}");

    let tree: BTreeMap<&str, usize> = lengths.into_iter().collect();
    println!("BTreeMap: {tree:?}");
}
```

```console
$ cd collections
$ cargo run -q --bin map_order
hash order (varies): [<any>]
sorted: [("alpha", 5), ("bravo", 5), ("charlie", 7), ("delta", 5), ("echo", 4)]
BTreeMap: {"alpha": 5, "bravo": 5, "charlie": 7, "delta": 5, "echo": 4}
```

### The entry API

`map.entry(key)` looks the key up **once** and returns an `Entry`, either `Occupied` or `Vacant`, which you can then read, insert into or modify. It replaces the "check, then insert" pattern that would hash the key twice and fight the borrow checker.

```rust
// file: collections/src/bin/map_entry.rs
use std::collections::hash_map::{Entry, HashMap};

fn main() {
    // Counting
    let text = "the cat and the hat and the bat";
    let mut freq: HashMap<&str, usize> = HashMap::new();
    for word in text.split_whitespace() {
        *freq.entry(word).or_insert(0) += 1;      // or_insert returns &mut V
    }
    let mut top: Vec<(&str, usize)> = freq.into_iter().collect();
    top.sort_by(|a, b| b.1.cmp(&a.1).then(a.0.cmp(b.0)));
    println!("{top:?}");

    // Grouping: or_default() for any V: Default (here Vec)
    let words = ["apple", "avocado", "banana", "blueberry", "cherry"];
    let mut by_letter: HashMap<char, Vec<&str>> = HashMap::new();
    for w in words {
        by_letter.entry(w.chars().next().unwrap()).or_default().push(w);
    }
    let mut groups: Vec<_> = by_letter.into_iter().collect();
    groups.sort();
    println!("{groups:?}");

    // or_insert_with: compute the default lazily (only when vacant)
    let mut cache: HashMap<u64, u64> = HashMap::new();
    let mut computed = 0;
    for n in [10, 20, 10, 10] {
        cache.entry(n).or_insert_with(|| {
            computed += 1;
            n * n
        });
    }
    println!("{} entries, computed {computed} times", cache.len());

    // or_insert_with_key: the closure receives the key
    let mut labels: HashMap<u32, String> = HashMap::new();
    labels.entry(7).or_insert_with_key(|k| format!("item-{k}"));
    println!("{labels:?}");

    // and_modify + or_insert: update if present, insert if not
    let mut balances: HashMap<&str, i64> = HashMap::from([("ann", 100)]);
    for (who, amount) in [("ann", -30), ("bob", 50), ("bob", 25)] {
        balances.entry(who).and_modify(|b| *b += amount).or_insert(amount);
    }
    let mut b: Vec<_> = balances.iter().collect();
    b.sort();
    println!("{b:?}");

    // Matching on the Entry for full control
    let mut inventory: HashMap<&str, u32> = HashMap::from([("bolt", 2)]);
    for (item, take) in [("bolt", 2), ("nut", 1), ("bolt", 1)] {
        match inventory.entry(item) {
            Entry::Occupied(mut e) => {
                if *e.get() > take {
                    *e.get_mut() -= take;
                } else {
                    let (k, v) = e.remove_entry();     // remove when it reaches zero
                    println!("removed {k} (had {v})");
                }
            }
            Entry::Vacant(e) => {
                println!("{} is out of stock", e.key());
            }
        }
    }
    println!("{inventory:?}");

    // insert_entry: insert and keep an OccupiedEntry to inspect it
    let mut m: HashMap<&str, i32> = HashMap::new();
    let e = m.entry("k").insert_entry(1);
    println!("{} -> {}", e.key(), e.get());
}
```

```console
$ cd collections
$ cargo run -q --bin map_entry
[("the", 3), ("and", 2), ("bat", 1), ("cat", 1), ("hat", 1)]
[('a', ["apple", "avocado"]), ('b', ["banana", "blueberry"]), ('c', ["cherry"])]
2 entries, computed 2 times
{7: "item-7"}
[("ann", 70), ("bob", 75)]
removed bolt (had 2)
nut is out of stock
bolt is out of stock
{}
k -> 1
```

> **The entry API needs an owned key.** `map.entry(key)` takes `K` by value, so with `HashMap<String, V>` you must pass a `String`, which allocates even when the key exists. In hot loops over mostly-existing keys, `if let Some(v) = map.get_mut(word) { … } else { map.insert(word.to_string(), …) }` avoids that allocation.

### Keys: `Hash` and `Eq` must agree

Any type can be a key if it implements `Eq` and `Hash` (deriving both is the usual way). The one rule: if `a == b` then `hash(a) == hash(b)`. Implementing them by hand inconsistently gives a map that "loses" entries. Two more rules: do not change a key while it is in the map (you cannot without interior mutability anyway), and remember that `f64` is not `Eq` or `Hash` because `NaN != NaN`.

```rust
// file: collections/src/bin/map_keys.rs
use std::collections::{HashMap, HashSet};
use std::hash::{Hash, Hasher};

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
struct Point {
    x: i32,
    y: i32,
}

// A case-insensitive key: Eq and Hash both ignore ASCII case, so they agree.
#[derive(Debug, Clone)]
struct NoCase(String);

impl PartialEq for NoCase {
    fn eq(&self, other: &Self) -> bool {
        self.0.eq_ignore_ascii_case(&other.0)
    }
}
impl Eq for NoCase {}

impl Hash for NoCase {
    fn hash<H: Hasher>(&self, state: &mut H) {
        for b in self.0.bytes() {
            state.write_u8(b.to_ascii_lowercase());
        }
    }
}

fn main() {
    let mut visits: HashMap<Point, u32> = HashMap::new();
    *visits.entry(Point { x: 1, y: 2 }).or_default() += 1;
    *visits.entry(Point { x: 1, y: 2 }).or_default() += 1;
    println!("{visits:?}");

    // Tuples and arrays of hashable types are hashable
    let edges: HashSet<(u8, u8)> = [(1, 2), (2, 3), (1, 2)].into_iter().collect();
    println!("{} unique edges", edges.len());

    let mut headers: HashMap<NoCase, &str> = HashMap::new();
    headers.insert(NoCase("Content-Type".into()), "text/plain");
    println!("{:?}", headers.get(&NoCase("content-type".into())));

    // Floats: store the bits (if -0.0 vs 0.0 and NaN payloads are acceptable)
    // or use an ordered wrapper crate such as `ordered-float`.
    let mut by_price: HashMap<u64, &str> = HashMap::new();
    by_price.insert(9.99f64.to_bits(), "book");
    println!("{:?}", by_price.get(&9.99f64.to_bits()));
}
```

```console
$ cd collections
$ cargo run -q --bin map_keys
{Point { x: 1, y: 2 }: 2}
2 unique edges
Some("text/plain")
Some("book")
```

### Hashers: SipHash, `RandomState` and faster alternatives

The `S` in `HashMap<K, V, S = RandomState>` is a `BuildHasher`: a factory for `Hasher`s. The default, `RandomState`, builds a **SipHash-1-3** hasher with random keys. Random keys make **HashDoS** attacks impractical: an attacker who can choose your keys (HTTP headers, JSON object keys) cannot precompute thousands of colliding keys that turn every lookup into a linear scan. The price is speed: SipHash is slower than non-cryptographic hashes, especially for small keys such as integers.

When keys are not attacker-controlled (compiler internals, numeric IDs, in-process caches), a faster hasher can matter:

| Hasher | Crate | Notes |
|---|---|---|
| SipHash-1-3, random keys | `std` (`RandomState`) | default; DoS-resistant |
| FxHash | `rustc-hash` | used inside `rustc`; very fast for integers and short keys; not DoS-resistant |
| foldhash | `foldhash` | fast, good quality, used by `hashbrown` by default |
| aHash | `ahash` | fast, uses AES instructions when available, randomized |

```rust
// file: collections/src/bin/hashers.rs
use std::collections::HashMap;
use std::hash::{BuildHasher, BuildHasherDefault, DefaultHasher, Hash, Hasher, RandomState};
use std::time::Instant;

use rustc_hash::{FxBuildHasher, FxHashMap};

fn main() {
    // Hash one value with the standard hasher
    let mut h = DefaultHasher::new();       // SipHash-1-3 with ZERO keys: deterministic
    "orders".hash(&mut h);
    println!("DefaultHasher::new(): {:x}", h.finish());

    // RandomState: random keys, created once per map (so two maps disagree)
    let s1 = RandomState::new();
    let s2 = RandomState::new();
    println!("same hash from two RandomStates? {}", s1.hash_one("orders") == s2.hash_one("orders"));

    // A map with a different hasher: the third type parameter
    let mut fx: FxHashMap<u64, u64> = FxHashMap::default();   // = HashMap<u64, u64, FxBuildHasher>
    fx.insert(1, 10);
    let mut fx2: HashMap<u64, u64, FxBuildHasher> = HashMap::with_hasher(FxBuildHasher);
    fx2.insert(2, 20);
    // Note: HashMap::new() exists only for RandomState; use default() or with_hasher().
    println!("{fx:?} {fx2:?}");

    // BuildHasherDefault turns any Hasher: Default into a BuildHasher
    let mut det: HashMap<&str, i32, BuildHasherDefault<DefaultHasher>> = HashMap::default();
    det.insert("a", 1);
    println!("{det:?}");

    // A rough timing comparison (numbers vary by machine; run with --release)
    let n = 1_000_000u64;
    let t = Instant::now();
    let mut std_map: HashMap<u64, u64> = HashMap::with_capacity(n as usize);
    for i in 0..n {
        std_map.insert(i, i);
    }
    let std_time = t.elapsed();
    let t = Instant::now();
    let mut fx_map: FxHashMap<u64, u64> = FxHashMap::with_capacity_and_hasher(n as usize, FxBuildHasher);
    for i in 0..n {
        fx_map.insert(i, i);
    }
    let fx_time = t.elapsed();
    println!("SipHash {std_time:?}, FxHash {fx_time:?}, both {} entries", std_map.len().min(fx_map.len()));
}
```

```console
$ cd collections
$ cargo run -q --release --bin hashers
DefaultHasher::new(): <any>
same hash from two RandomStates? false
{1: 10} {2: 20}
{"a": 1}
SipHash <any>, FxHash <any>, both 1000000 entries
```

On the test machine (Core i7-9750H) the release build reported about 13 ms for SipHash and 4 ms for FxHash on this integer workload; measure your own case with a real benchmark ([guide 04](04-cargo-tooling-testing.md) shows Criterion) before switching. The exact `DefaultHasher` output is not guaranteed across Rust versions, so never persist it.

### Capacity, `retain` and `extract_if`

```rust
// file: collections/src/bin/map_more.rs
use std::collections::HashMap;

fn main() {
    let mut m: HashMap<u32, String> = HashMap::with_capacity(100);
    println!("capacity at least 100: {}", m.capacity() >= 100);
    for i in 0..10 {
        m.insert(i, format!("v{i}"));
    }

    m.retain(|k, _| k % 2 == 0);                          // keep even keys
    let mut big: Vec<(u32, String)> = m.extract_if(|k, _| *k >= 6).collect();
    big.sort();
    let mut keys: Vec<_> = m.keys().copied().collect();
    keys.sort();
    println!("kept {keys:?}, extracted {big:?}");

    // values_mut / iter_mut to update in place
    for v in m.values_mut() {
        v.push('!');
    }
    // get_disjoint_mut: two mutable references at once (keys must differ)
    if let [Some(a), Some(b)] = m.get_disjoint_mut([&0, &2]) {
        std::mem::swap(a, b);
    }
    let mut all: Vec<_> = m.into_iter().collect();
    all.sort();
    println!("{all:?}");
}
```

```console
$ cd collections
$ cargo run -q --bin map_more
capacity at least 100: true
kept [0, 2, 4], extracted [(6, "v6"), (8, "v8")]
[(0, "v2!"), (2, "v0!"), (4, "v4!")]
```

### `HashSet<T>` and set algebra

A `HashSet<T>` is a `HashMap<T, ()>`: unique values, O(1) membership. `insert` returns `false` when the value was already there, which makes "seen before?" checks a one-liner.

```rust
// file: collections/src/bin/sets.rs
use std::collections::{BTreeSet, HashSet};

fn sorted<T: Ord + Clone>(it: impl Iterator<Item = T>) -> Vec<T> {
    let mut v: Vec<T> = it.collect();
    v.sort();
    v
}

fn main() {
    let a: HashSet<i32> = [1, 2, 3, 4].into();
    let b: HashSet<i32> = [3, 4, 5].into();

    println!("union        {:?}", sorted(a.union(&b).copied()));
    println!("intersection {:?}", sorted(a.intersection(&b).copied()));
    println!("difference   {:?}", sorted(a.difference(&b).copied()));
    println!("sym. diff    {:?}", sorted(a.symmetric_difference(&b).copied()));

    // Operators on references produce new sets
    let both = &a & &b;
    let either = &a | &b;
    println!("{} {}", both.len(), either.len());

    let small: HashSet<i32> = [3, 4].into();
    println!("subset {} superset {} disjoint {}",
             small.is_subset(&a), a.is_superset(&small), a.is_disjoint(&[9].into()));

    // De-duplicate while keeping the first occurrence order
    let input = ["b", "a", "b", "c", "a"];
    let mut seen = HashSet::new();
    let unique: Vec<&str> = input.into_iter().filter(|x| seen.insert(*x)).collect();
    println!("{unique:?}");

    // replace / take / get: useful when equal values are not identical
    let mut names: HashSet<String> = HashSet::new();
    names.insert("Ann".into());
    println!("{:?}", names.get("Ann"));
    println!("{:?} {}", names.take("Ann"), names.len());

    // A BTreeSet gives the same operations, already sorted
    let x: BTreeSet<char> = "hello world".chars().filter(|c| c.is_alphabetic()).collect();
    println!("{x:?}");
}
```

```console
$ cd collections
$ cargo run -q --bin sets
union        [1, 2, 3, 4, 5]
intersection [3, 4]
difference   [1, 2]
sym. diff    [1, 2, 5]
2 5
subset true superset true disjoint true
["b", "a", "c"]
Some("Ann")
Some("Ann") 0
{'d', 'e', 'h', 'l', 'o', 'r', 'w'}
```

---

## 5. `BTreeMap` and `BTreeSet`

`BTreeMap<K, V>` is a B-tree: a balanced tree whose nodes hold up to 11 keys each, so it is shallow and fairly cache-friendly. Operations are O(log n), keys must implement `Ord`, and iteration is always **in key order**. Choose it over `HashMap` when you need sorted output, range queries, the smallest or largest key, deterministic iteration, or keys that are `Ord` but not `Hash`.

```rust
// file: collections/src/bin/btree.rs
use std::collections::{BTreeMap, BTreeSet};
use std::ops::Bound::{Excluded, Included, Unbounded};

fn main() {
    let mut scores: BTreeMap<&str, u32> = BTreeMap::new();
    for (name, s) in [("dave", 70), ("ann", 92), ("carl", 85), ("bea", 64), ("eve", 99)] {
        scores.insert(name, s);
    }
    println!("{scores:?}");                                   // sorted by key

    // Smallest and largest
    println!("{:?} {:?}", scores.first_key_value(), scores.last_key_value());

    // Range queries: any RangeBounds over the key type
    let b_to_d: Vec<_> = scores.range("b".."e").collect();
    println!("b..e: {b_to_d:?}");
    let after_carl: Vec<_> = scores.range::<&str, _>((Excluded("carl"), Unbounded)).collect();
    println!("after carl: {after_carl:?}");

    // Prefix search on string keys: range from the prefix to the next prefix
    let words: BTreeSet<&str> = ["car", "card", "care", "cat", "dog", "ca"].into();
    let with_car: Vec<_> = words.range("car".."cas").collect();
    println!("prefix car: {with_car:?}");

    // Nearest key at or below / above a value: the "floor" and "ceiling"
    let prices: BTreeMap<u32, &str> = [(100, "basic"), (500, "pro"), (2000, "team")].into();
    let budget = 750;
    println!("best plan for {budget}: {:?}", prices.range(..=budget).next_back());
    println!("next plan up: {:?}", prices.range((Excluded(budget), Unbounded)).next());
    println!("inclusive bounds: {:?}",
             prices.range((Included(100), Included(500))).map(|(_, v)| *v).collect::<Vec<_>>());

    // pop_first / pop_last: a sorted queue
    let mut todo: BTreeMap<u8, &str> = [(3, "deploy"), (1, "build"), (2, "test")].into();
    while let Some((prio, task)) = todo.pop_first() {
        print!("{prio}:{task} ");
    }
    println!();

    // split_off(&key): everything >= key moves to a new map
    let mut low: BTreeMap<u32, char> = (1..=6).zip('a'..).collect();
    let high = low.split_off(&4);
    println!("{low:?} {high:?}");

    // range_mut and the entry API work too
    for (_, v) in scores.range_mut("a".."c") {
        *v += 1;
    }
    *scores.entry("zed").or_insert(0) += 50;
    println!("{scores:?}");

    // BTreeSet: first/last, range, and set algebra in sorted order
    let set: BTreeSet<u32> = [5, 1, 9, 3, 7].into();
    println!("{:?} {:?} {:?}", set.first(), set.last(), set.range(3..=7).collect::<Vec<_>>());
}
```

```console
$ cd collections
$ cargo run -q --bin btree
{"ann": 92, "bea": 64, "carl": 85, "dave": 70, "eve": 99}
Some(("ann", 92)) Some(("eve", 99))
b..e: [("bea", 64), ("carl", 85), ("dave", 70)]
after carl: [("dave", 70), ("eve", 99)]
prefix car: ["car", "card", "care"]
best plan for 750: Some((500, "pro"))
next plan up: Some((2000, "team"))
inclusive bounds: ["basic", "pro"]
1:build 2:test 3:deploy
{1: 'a', 2: 'b', 3: 'c'} {4: 'd', 5: 'e', 6: 'f'}
{"ann": 93, "bea": 65, "carl": 85, "dave": 70, "eve": 99, "zed": 50}
Some(1) Some(9) [3, 5, 7]
```

### Custom ordering for keys

A `BTreeMap` orders by the key's `Ord`. To sort differently, wrap the key in a type with its own `Ord` (or use `Reverse`). `Ord`, `PartialOrd`, `Eq` and `PartialEq` must agree, just as `Hash` and `Eq` must for hash maps.

```rust
// file: collections/src/bin/btree_ord.rs
use std::cmp::{Ordering, Reverse};
use std::collections::BTreeMap;

// Version numbers compare numerically, not as text ("1.10" > "1.9")
#[derive(Debug, PartialEq, Eq)]
struct Version(Vec<u32>);

impl Version {
    fn parse(s: &str) -> Version {
        Version(s.split('.').map(|p| p.parse().unwrap()).collect())
    }
}
impl Ord for Version {
    fn cmp(&self, other: &Self) -> Ordering {
        self.0.cmp(&other.0)               // Vec compares lexicographically, element by element
    }
}
impl PartialOrd for Version {
    fn partial_cmp(&self, other: &Self) -> Option<Ordering> {
        Some(self.cmp(other))
    }
}

fn main() {
    let mut as_text: BTreeMap<&str, &str> = BTreeMap::new();
    let mut as_version: BTreeMap<Version, &str> = BTreeMap::new();
    for (v, note) in [("1.9", "old"), ("1.10", "new"), ("1.2", "ancient")] {
        as_text.insert(v, note);
        as_version.insert(Version::parse(v), note);
    }
    println!("{:?}", as_text.keys().collect::<Vec<_>>());
    println!("{:?}", as_version.values().collect::<Vec<_>>());

    // Descending order with Reverse
    let mut desc: BTreeMap<Reverse<u32>, &str> = BTreeMap::new();
    desc.insert(Reverse(1), "one");
    desc.insert(Reverse(3), "three");
    desc.insert(Reverse(2), "two");
    println!("{:?}", desc.values().collect::<Vec<_>>());
}
```

```console
$ cd collections
$ cargo run -q --bin btree_ord
["1.10", "1.2", "1.9"]
["ancient", "old", "new"]
["three", "two", "one"]
```

---

## 6. `BinaryHeap<T>`

`BinaryHeap<T>` is a priority queue implemented as a binary max-heap inside a `Vec`. `push` and `pop` are O(log n), `peek` is O(1), and `pop` always returns the **largest** element. Iterating with `iter()` gives the elements in an unspecified (heap) order. For a min-heap wrap the values in `std::cmp::Reverse`.

```rust
// file: collections/src/bin/heap.rs
use std::cmp::{Ordering, Reverse};
use std::collections::BinaryHeap;

#[derive(Debug, PartialEq, Eq)]
struct Job {
    priority: u8,
    seq: u32,            // tie-breaker: earlier jobs first
    name: &'static str,
}

impl Ord for Job {
    fn cmp(&self, other: &Self) -> Ordering {
        self.priority
            .cmp(&other.priority)
            .then_with(|| other.seq.cmp(&self.seq))  // smaller seq = "greater" = popped first
    }
}
impl PartialOrd for Job {
    fn partial_cmp(&self, other: &Self) -> Option<Ordering> {
        Some(self.cmp(other))
    }
}

fn main() {
    let mut heap = BinaryHeap::from([3, 1, 4, 1, 5, 9, 2, 6]);
    println!("peek {:?}, len {}", heap.peek(), heap.len());
    let mut out = Vec::new();
    while let Some(x) = heap.pop() {
        out.push(x);
    }
    println!("{out:?}");

    // Min-heap with Reverse
    let mut min = BinaryHeap::new();
    for x in [5, 2, 8] {
        min.push(Reverse(x));
    }
    println!("{:?}", min.pop().map(|Reverse(x)| x));

    // Custom priority
    let mut jobs = BinaryHeap::new();
    for (seq, (priority, name)) in [(1, "log"), (5, "page"), (5, "alert"), (3, "email")].into_iter().enumerate() {
        jobs.push(Job { priority, seq: seq as u32, name });
    }
    while let Some(job) = jobs.pop() {
        print!("{}({}) ", job.name, job.priority);
    }
    println!();

    // Top-k largest in O(n log k): keep a min-heap of size k
    let data = [17, 3, 99, 42, 8, 64, 23, 75];
    let k = 3;
    let mut top = BinaryHeap::with_capacity(k + 1);
    for x in data {
        top.push(Reverse(x));
        if top.len() > k {
            top.pop();                   // drop the smallest of the k+1
        }
    }
    let mut largest: Vec<i32> = top.into_iter().map(|Reverse(x)| x).collect();
    largest.sort_unstable_by(|a, b| b.cmp(a));
    println!("top {k}: {largest:?}");

    // peek_mut: change the top element; the heap re-sifts when the guard drops
    let mut h = BinaryHeap::from([10, 20, 30]);
    if let Some(mut top) = h.peek_mut() {
        *top = 5;
    }
    println!("{:?}", h.into_sorted_vec());   // ascending
}
```

```console
$ cd collections
$ cargo run -q --bin heap
peek Some(9), len 8
[9, 6, 5, 4, 3, 2, 1, 1]
Some(2)
page(5) alert(5) email(3) log(1)
top 3: [99, 75, 64]
[5, 10, 20]
```

### Dijkstra's shortest paths

The classic heap use: always expand the closest unvisited node.

```rust
// file: collections/src/bin/dijkstra.rs
use std::cmp::Reverse;
use std::collections::{BinaryHeap, HashMap};

fn dijkstra(graph: &HashMap<&str, Vec<(&str, u32)>>, start: &str) -> Vec<(String, u32)> {
    let mut dist: HashMap<&str, u32> = HashMap::from([(start, 0)]);
    let mut heap = BinaryHeap::from([Reverse((0u32, start))]);
    while let Some(Reverse((d, node))) = heap.pop() {
        if d > dist[node] {
            continue;                       // a stale entry: a shorter path was found already
        }
        for &(next, w) in graph.get(node).into_iter().flatten() {
            let nd = d + w;
            if dist.get(next).is_none_or(|&old| nd < old) {
                dist.insert(next, nd);
                heap.push(Reverse((nd, next)));
            }
        }
    }
    let mut out: Vec<(String, u32)> = dist.into_iter().map(|(k, v)| (k.to_string(), v)).collect();
    out.sort_by_key(|(k, v)| (*v, k.clone()));
    out
}

fn main() {
    let graph: HashMap<&str, Vec<(&str, u32)>> = HashMap::from([
        ("depot", vec![("a", 4), ("b", 1)]),
        ("b", vec![("a", 2), ("c", 5)]),
        ("a", vec![("c", 1)]),
        ("c", vec![("shop", 3)]),
    ]);
    for (node, d) in dijkstra(&graph, "depot") {
        println!("{node:>5}: {d}");
    }
}
```

```console
$ cd collections
$ cargo run -q --bin dijkstra
depot: 0
    b: 1
    a: 3
    c: 4
 shop: 7
```

---

## 7. Choosing a collection

Start with `Vec`. Switch only when a measured need appears.

| Collection | Access | Insert / remove | Ordered? | Use it for |
|---|---|---|---|---|
| `Vec<T>` | index O(1) | end O(1)*; middle O(n) | insertion order | the default: lists, stacks, buffers, anything iterated |
| `VecDeque<T>` | index O(1) | both ends O(1)*; middle O(n) | insertion order | FIFO queues, sliding windows, BFS |
| `LinkedList<T>` | O(n) | ends O(1); `append` O(1) | insertion order | almost never; splicing huge lists |
| `HashMap<K, V>` | key O(1)~ | O(1)~ | no (random) | lookup by key, counting, grouping, caches |
| `HashSet<T>` | O(1)~ | O(1)~ | no (random) | membership, de-duplication |
| `BTreeMap<K, V>` | key O(log n) | O(log n) | by key | sorted output, ranges, min/max, deterministic order |
| `BTreeSet<T>` | O(log n) | O(log n) | by value | sorted unique values, ranges |
| `BinaryHeap<T>` | max O(1) | push/pop O(log n) | heap order | priority queues, top-k, scheduling, Dijkstra |

\* amortized (an occasional push reallocates). ~ expected (average case; worst case is O(n) with many collisions).

Decision guide:

- **Need to look things up by key?** `HashMap`; if you also need order or ranges, `BTreeMap`.
- **Need insertion order *and* key lookup?** The `indexmap` crate (`IndexMap`, `IndexSet`) keeps insertion order with hash-map speed; it is what `serde_json` uses for ordered objects.
- **Small, usually stack-sized lists?** `smallvec` or `arrayvec` avoid the heap for the first N items; see [guide 07](07-performance-and-low-level.md).
- **Few elements (under a few dozen)?** A `Vec` with a linear search often beats a `HashMap`: no hashing and everything in one cache line or two.
- **Shared between threads?** Put the collection behind a `Mutex`/`RwLock`, or use a concurrent map crate such as `dashmap`; see [guide 05](05-concurrency-and-async.md).

The memory cost of each value on the stack (the heap part comes on top):

```rust
// file: collections/src/bin/sizes.rs
use std::collections::*;

fn main() {
    println!("Vec<u8>        {:>3} bytes", size_of::<Vec<u8>>());
    println!("VecDeque<u8>   {:>3} bytes", size_of::<VecDeque<u8>>());
    println!("LinkedList<u8> {:>3} bytes", size_of::<LinkedList<u8>>());
    println!("HashMap<u8,u8> {:>3} bytes", size_of::<HashMap<u8, u8>>());
    println!("BTreeMap<u8,u8>{:>3} bytes", size_of::<BTreeMap<u8, u8>>());
    println!("BinaryHeap<u8> {:>3} bytes", size_of::<BinaryHeap<u8>>());
    println!("String         {:>3} bytes", size_of::<String>());
    println!("Box<[u8]>      {:>3} bytes", size_of::<Box<[u8]>>());
    println!("Option<Vec<u8>>{:>3} bytes (niche: no extra tag)", size_of::<Option<Vec<u8>>>());
}
```

```console
$ cd collections
$ cargo run -q --bin sizes
Vec<u8>         24 bytes
VecDeque<u8>    32 bytes
LinkedList<u8>  24 bytes
HashMap<u8,u8>  48 bytes
BTreeMap<u8,u8> 24 bytes
BinaryHeap<u8>  24 bytes
String          24 bytes
Box<[u8]>       16 bytes
Option<Vec<u8>> 24 bytes (niche: no extra tag)
```

`HashMap` is bigger because it carries its `RandomState` (two `u64` keys) next to the table pointer, mask and counters.

---

## 8. Strings and text

Rust has one rule for text: a `String` or `&str` is **always valid UTF-8**. Every constructor checks it (or is `unsafe`), so code that receives a `&str` never has to wonder about the encoding. Everything else (bytes that may not be UTF-8, file names, C strings) has its own type.

| Type | Owned? | What it is |
|---|---|---|
| `String` | yes | a growable UTF-8 buffer: a `Vec<u8>` that is guaranteed to hold UTF-8 |
| `&str` | no | a borrowed UTF-8 slice: pointer + length in bytes |
| `&'static str` | no | a `&str` that lives for the whole program, such as a string literal |
| `char` | (value) | one Unicode **scalar value**, always 4 bytes, `U+0000..=U+10FFFF` minus surrogates |
| `Box<str>`, `Rc<str>`, `Arc<str>` | yes / shared | immutable owned text without spare capacity |
| `Cow<'a, str>` | either | borrowed or owned, decided at runtime ([section 16](#16-smart-pointers)) |
| `Vec<u8>`, `&[u8]` | yes / no | raw bytes, no encoding guarantee |
| `OsString`, `&OsStr` | yes / no | the OS's native strings: file names, environment ([section 11](#11-os-strings-paths-and-c-strings)) |
| `PathBuf`, `&Path` | yes / no | file-system paths, built on `OsString` |
| `CString`, `&CStr` | yes / no | NUL-terminated strings for C ([section 11](#11-os-strings-paths-and-c-strings)) |

The pair `String` / `&str` mirrors `Vec<T>` / `&[T]`: the owned buffer and the borrowed view. A function that only reads text takes `&str`; `&String` coerces to it automatically.

```toml
# file: text/Cargo.toml
[package]
name = "text"
version = "0.1.0"
edition = "2024"

[dependencies]
unicode-segmentation = "1.13.3"
```

### Creating and converting

```rust
// file: text/src/bin/str_create.rs
fn shout(s: &str) -> String {           // take &str, return String
    s.to_uppercase()
}

fn main() {
    // Five ways to get a String from a literal; all allocate
    let a = String::from("hi");
    let b = "hi".to_string();            // via Display (works for any Display type)
    let c = "hi".to_owned();             // via ToOwned (the most direct)
    let d: String = "hi".into();         // via From<&str>
    let e = format!("h{}", 'i');         // via formatting
    println!("{}", [&a, &b, &c, &d, &e].iter().all(|s| s.as_str() == "hi"));

    // String -> &str is free: borrow it
    let s: &str = &a;                    // deref coercion
    let t: &str = a.as_str();
    println!("{} {}", shout(s), shout(&a)); // &String coerces to &str
    println!("{t}");

    // Numbers and other Display types
    let n = 42.to_string();
    let f = 2.5f64.to_string();
    let ch = 'x'.to_string();
    println!("{n} {f} {ch}");

    // From bytes: checked
    let ok = String::from_utf8(vec![0x68, 0x69]);
    let bad = String::from_utf8(vec![0x68, 0xff]);
    println!("{ok:?}");
    println!("{bad:?}");
    // ...or lossy: invalid sequences become U+FFFD (returns Cow: borrows if already valid)
    println!("{}", String::from_utf8_lossy(&[0x68, 0xff, 0x69]));
    let as_str = std::str::from_utf8(b"caf\xc3\xa9").unwrap();   // &[u8] -> &str, no copy
    println!("{as_str}");

    // And back to bytes
    println!("{:?} {:?}", "hé".as_bytes(), "hé".to_string().into_bytes());

    // From chars and iterators
    let from_chars: String = ['a', 'b', 'c'].iter().collect();
    let from_strs: String = vec!["ab", "cd"].concat();
    let repeated = "-".repeat(5);
    println!("{from_chars} {from_strs} {repeated}");

    // Immutable shared text: Box<str>, Rc<str>, Arc<str>
    let boxed: Box<str> = "frozen".into();
    let shared: std::rc::Rc<str> = std::rc::Rc::from("shared");
    println!("{boxed} {shared} {} {}", size_of::<String>(), size_of::<Box<str>>());
}
```

```console
$ cd text
$ cargo run -q --bin str_create
true
HI HI
hi
42 2.5 x
Ok("hi")
Err(FromUtf8Error { bytes: [104, 255], error: Utf8Error { valid_up_to: 1, error_len: Some(1) } })
h�i
café
[104, 195, 169] [104, 195, 169]
abc abcd -----
frozen shared 24 16
```

### Building and modifying a `String`

```rust
// file: text/src/bin/str_build.rs
fn main() {
    let mut s = String::with_capacity(16);
    s.push('H');                          // one char
    s.push_str("ello");                   // a &str
    s += ", ";                            // AddAssign<&str>
    s.extend(['w', 'o']);                 // chars
    s.extend(["rl", "d"]);                // strs
    s.insert(0, '>');                     // O(n): shifts the bytes after it
    s.insert_str(1, " ");
    println!("{s:?} len {} cap {}", s.len(), s.capacity());

    // + takes ownership of the LEFT operand and borrows the right one
    let a = String::from("tic");
    let b = String::from("tac");
    let c = a + "-" + &b;                 // `a` is moved into c; `b` is only borrowed
    println!("{c} {b}");
    // For more than two pieces, format! is clearer and does not move anything
    let d = format!("{c}-{b}-toe");
    println!("{d}");

    // Removing
    let mut t = String::from("Hello, World!");
    println!("{:?} {:?}", t.pop(), t.remove(0));      // last char, first char
    t.truncate(4);                                     // byte length; must be a char boundary
    println!("{t:?}");
    let mut u = String::from("one two three");
    let tail = u.split_off(3);                         // u = "one", tail = " two three"
    u.retain(|c| c != 'o');
    println!("{u:?} {tail:?}");
    let mut v = String::from("abcdef");
    let drained: String = v.drain(1..4).collect();
    v.replace_range(0..1, "XY");
    println!("{v:?} {drained:?}");

    // New strings from old ones (these return new Strings)
    let text = "  Mixed Case  ";
    println!("[{}] [{}] [{}]", text.trim(), text.trim_start(), text.trim_end());
    println!("{} {}", text.to_lowercase(), text.to_uppercase());
    println!("{}", "a-b-c".replace('-', "+"));
    println!("{}", "a-b-c".replacen('-', "+", 1));
    println!("{}", "x".repeat(3));

    // In-place ASCII changes avoid allocating
    let mut id = String::from("abc-123");
    id.make_ascii_uppercase();
    println!("{id}");

    // clear keeps the capacity: reuse one String in a loop
    let mut line = String::new();
    for i in 0..3 {
        line.clear();
        line.push_str("row ");
        line.push_str(&i.to_string());
        print!("{line}; ");
    }
    println!();
}
```

```console
$ cd text
$ cargo run -q --bin str_build
"> Hello, world" len 14 cap 16
tic-tac tac
tic-tac-tac-toe
Some('!') 'H'
"ello"
"ne" " two three"
"XYef" "bcd"
[Mixed Case] [Mixed Case  ] [  Mixed Case]
  mixed case     MIXED CASE
a+b+c
a+b-c
xxx
ABC-123
row 0; row 1; row 2;
```

### UTF-8 and the indexing trap

UTF-8 encodes each character in **1 to 4 bytes**: ASCII in one byte, most European and Middle Eastern letters in two, most CJK characters in three, emoji in four. `len()` counts **bytes**. Because a byte offset may fall in the middle of a character, Rust refuses `s[i]` for an integer `i`:

```rust
// file: oops/src/main.rs
// ❌ does not compile: strings cannot be indexed by an integer
fn main() {
    let s = String::from("héllo");
    let c = s[1];
    println!("{c}");
}
```

```console
$ cd oops
$ cargo build -q
error[E0277]: the type `str` cannot be indexed by `{integer}`
   --> src/main.rs:5:15
    |
  5 |     let c = s[1];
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
error: could not compile `oops` (bin "oops") due to 1 previous error
```

Ranges are allowed, but they are **byte** ranges and must fall on character boundaries. A wrong boundary is not a compile error; it is a panic at runtime:

```rust
// file: text/src/bin/str_slice_panic.rs
fn main() {
    let s = "héllo";
    println!("{}", &s[0..1]);          // "h": fine
    println!("{}", &s[0..3]);          // "hé": 'é' is bytes 1..3
    println!("{}", &s[0..2]);          // panics: byte 2 is inside 'é'
}
```

```console
$ cd text
$ cargo run -q --bin str_slice_panic
h
hé

thread 'main' (<any>) panicked at src/bin/str_slice_panic.rs:6:22:
end byte index 2 is not a char boundary; it is inside 'é' (bytes 1..3 of string)
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

The safe tools:

```rust
// file: text/src/bin/str_utf8.rs
fn main() {
    let s = "héllo 🦀!";

    println!("bytes {} chars {}", s.len(), s.chars().count());

    // Non-panicking slicing
    println!("{:?} {:?}", s.get(0..2), s.get(0..3));
    println!("{} {}", s.is_char_boundary(2), s.is_char_boundary(3));

    // Round a byte offset down/up to the nearest boundary (e.g. to truncate safely)
    println!("{} {}", s.floor_char_boundary(2), s.ceil_char_boundary(2));
    let limit = 9;                               // "at most 9 bytes"
    let cut = &s[..s.floor_char_boundary(limit)];
    println!("{cut:?} is {} bytes", cut.len());

    // Characters with their byte offsets
    for (i, c) in s.char_indices() {
        print!("{i}:{c} ");
    }
    println!();

    // The n-th character: O(n), it has to walk the string
    println!("{:?}", s.chars().nth(6));

    // How many bytes each char takes
    for c in ['a', 'é', '€', '🦀'] {
        let mut buf = [0u8; 4];
        let encoded = c.encode_utf8(&mut buf);
        println!("{c} U+{:04X} {} byte(s) {:02x?}", c as u32, c.len_utf8(), encoded.as_bytes());
    }

    // char <-> u32 <-> u8
    println!("{:?} {:?} {}", char::from_u32(0x1F980), char::from_u32(0xD800), 'A' as u8 + 1);
    println!("{:?} {}", char::from_digit(7, 10), ('a'..='e').collect::<String>());
}
```

```console
$ cd text
$ cargo run -q --bin str_utf8
bytes 12 chars 8
None Some("hé")
false true
1 3
"héllo " is 7 bytes
0:h 1:é 3:l 4:l 5:o 6:  7:🦀 11:!
Some('🦀')
a U+0061 1 byte(s) [61]
é U+00E9 2 byte(s) [c3, a9]
€ U+20AC 3 byte(s) [e2, 82, ac]
🦀 U+1F980 4 byte(s) [f0, 9f, a6, 80]
Some('🦀') None 66
Some('7') abcde
```

`char::from_u32(0xD800)` is `None`: U+D800 is a UTF-16 surrogate, not a scalar value, so it can never be a `char`.

### Bytes, chars and graphemes

There are three different answers to "how long is this string?":

- **bytes** (`len()`): what memory and the network care about;
- **chars** (`chars().count()`): Unicode scalar values;
- **grapheme clusters**: what a human calls a character. `é` may be one char (U+00E9) or two (`e` + U+0301 combining acute accent); a family emoji is several chars joined by zero-width joiners; a flag is two "regional indicator" chars.

The standard library stops at chars. For graphemes use the `unicode-segmentation` crate:

```rust
// file: text/src/bin/graphemes.rs
use unicode_segmentation::UnicodeSegmentation;

fn main() {
    let samples = [
        ("plain ASCII", "cafe"),
        ("precomposed é", "café"),             // é as one char U+00E9
        ("e + combining", "cafe\u{301}"),      // e + COMBINING ACUTE ACCENT
        ("family emoji", "👨‍👩‍👧"),              // man ZWJ woman ZWJ girl
        ("flag", "🇮🇹"),                        // regional indicators I + T
    ];
    println!("{:<14} {:>5} {:>5} {:>9}", "sample", "bytes", "chars", "graphemes");
    for (label, s) in samples {
        println!("{label:<14} {:>5} {:>5} {:>9}", s.len(), s.chars().count(),
                 s.graphemes(true).count());
    }

    // Reversing by chars breaks combining marks; reversing by graphemes does not
    let s = "cafe\u{301}!";
    let by_chars: String = s.chars().rev().collect();
    let by_graphemes: String = s.graphemes(true).rev().collect();
    println!("{:?} vs {:?}", by_chars, by_graphemes);

    // Truncating for display: take whole graphemes
    let name = "👨‍👩‍👧 family";
    let short: String = name.graphemes(true).take(1).collect();
    println!("{short:?} ({} bytes)", short.len());

    // Word boundaries per Unicode rules
    let words: Vec<&str> = "Don't stop—it's 3.5 km!".unicode_words().collect();
    println!("{words:?}");
}
```

```console
$ cd text
$ cargo run -q --bin graphemes
sample         bytes chars graphemes
plain ASCII        4     4         4
precomposed é      5     4         4
e + combining      6     5         4
family emoji      18     5         1
flag               8     2         1
"!\u{301}efac" vs "!e\u{301}fac"
"👨\u{200d}👩\u{200d}👧" (18 bytes)
["Don't", "stop", "it's", "3.5", "km"]
```

Two strings that *look* identical (`"café"` and `"cafe\u{301}"`) compare **unequal** with `==`, because `==` compares bytes. If that matters (user names, search), normalize both sides first with the `unicode-normalization` crate (`.nfc()`).

### Case, comparison and character classes

```rust
// file: text/src/bin/str_case.rs
fn main() {
    // Case mapping is Unicode-aware and may change the length
    println!("{} {}", "straße".to_uppercase(), "ὈΔΥΣΣΕΎΣ".to_lowercase());
    println!("{} char -> {} chars", "ß".chars().count(), "ß".to_uppercase().chars().count());

    // Case-insensitive comparison: ASCII-only is cheap and allocation-free
    println!("{}", "Content-Type".eq_ignore_ascii_case("content-type"));
    // For Unicode, compare lowercased copies (allocates; still not perfect for every language)
    println!("{}", "STRASSE".to_lowercase() == "straße".to_uppercase().to_lowercase());

    // Ordering is by bytes (code points), not by dictionary rules
    let mut words = vec!["banana", "apple", "Cherry", "Éclair", "zebra"];
    words.sort();
    println!("{words:?}");
    words.sort_by_key(|w| w.to_lowercase());
    println!("{words:?}");
    // Real locale-aware collation needs a crate such as `icu_collator`.

    // char classification
    for c in ['a', 'Z', '7', ' ', 'é', '٣', '\n', '_'] {
        println!("{c:?}: alpha {} num {} alnum {} ws {} upper {} ascii_digit {} digit(10) {:?}",
                 c.is_alphabetic(), c.is_numeric(), c.is_alphanumeric(), c.is_whitespace(),
                 c.is_uppercase(), c.is_ascii_digit(), c.to_digit(10));
    }
}
```

```console
$ cd text
$ cargo run -q --bin str_case
STRASSE ὀδυσσεύς
1 char -> 2 chars
true
true
["Cherry", "apple", "banana", "zebra", "Éclair"]
["apple", "banana", "Cherry", "zebra", "Éclair"]
'a': alpha true num false alnum true ws false upper false ascii_digit false digit(10) None
'Z': alpha true num false alnum true ws false upper true ascii_digit false digit(10) None
'7': alpha false num true alnum true ws false upper false ascii_digit true digit(10) Some(7)
' ': alpha false num false alnum false ws true upper false ascii_digit false digit(10) None
'é': alpha true num false alnum true ws false upper false ascii_digit false digit(10) None
'٣': alpha false num true alnum true ws false upper false ascii_digit false digit(10) None
'\n': alpha false num false alnum false ws true upper false ascii_digit false digit(10) None
'_': alpha false num false alnum false ws false upper false ascii_digit false digit(10) None
```

Note that `'٣'` (Arabic-Indic digit three) is `is_numeric()` but not `is_ascii_digit()`, and `to_digit(10)` returns `None` for it. When you validate input such as IDs or ports, use the `ascii_` variants: they say exactly what you mean.

### Searching and splitting

Most search methods take a **pattern**: a `char`, a `&str`, a slice or array of `char`s, or a closure `|c: char| -> bool`.

```rust
// file: text/src/bin/str_search.rs
fn main() {
    let s = "key=value; other=thing; flag";

    println!("{} {} {}", s.contains("value"), s.starts_with("key"), s.ends_with('g'));
    println!("{:?} {:?}", s.find('='), s.rfind('='));               // byte offsets
    println!("{:?}", s.find(|c: char| c.is_ascii_punctuation()));
    println!("{:?}", s.find([';', ' ']));                           // any of these chars
    println!("{:?}", s.match_indices('=').collect::<Vec<_>>());
    println!("{}", s.matches("thing").count());

    // split_once / rsplit_once: the most useful pair for "a=b" style input
    println!("{:?} {:?}", s.split_once('='), "a.b.c".rsplit_once('.'));

    // strip_prefix / strip_suffix: Option, unlike trim_start_matches
    println!("{:?} {:?}", "v1.2.3".strip_prefix('v'), "v1.2.3".strip_prefix('x'));
    println!("{}", "xxabcxx".trim_matches('x'));

    // Splitting
    let pairs: Vec<(&str, &str)> = s
        .split(';')
        .map(str::trim)
        .filter_map(|kv| kv.split_once('='))
        .collect();
    println!("{pairs:?}");

    println!("{:?}", "a,b,,c,".split(',').collect::<Vec<_>>());           // keeps empty items
    println!("{:?}", "a,b,,c,".split_terminator(',').collect::<Vec<_>>()); // drops the trailing one
    println!("{:?}", "  a  b\tc\n".split_whitespace().collect::<Vec<_>>());
    println!("{:?}", "a1b22c".split(|c: char| c.is_ascii_digit()).collect::<Vec<_>>());
    println!("{:?}", "1-2-3-4".splitn(2, '-').collect::<Vec<_>>());
    println!("{:?}", "1-2-3-4".rsplitn(2, '-').collect::<Vec<_>>());
    println!("{:?}", "one\ntwo\r\nthree\n".lines().collect::<Vec<_>>());  // handles \r\n too
    println!("{:?}", "a=1;b=2".split_inclusive(';').collect::<Vec<_>>());
    println!("{:?}", "abc".split("").collect::<Vec<_>>());                 // surprise!

    // split_at uses a byte index; split_at_checked returns None instead of panicking
    println!("{:?} {:?}", "héllo".split_at_checked(2), "héllo".split_at_checked(3));
}
```

```console
$ cd text
$ cargo run -q --bin str_search
true true true
Some(3) Some(16)
Some(3)
Some(9)
[(3, "="), (16, "=")]
1
Some(("key", "value; other=thing; flag")) Some(("a.b", "c"))
Some("1.2.3") None
abc
[("key", "value"), ("other", "thing")]
["a", "b", "", "c", ""]
["a", "b", "", "c"]
["a", "b", "c"]
["a", "b", "", "c"]
["1", "2-3-4"]
["4", "1-2-3"]
["one", "two", "three"]
["a=1;", "b=2"]
["", "a", "b", "c", ""]
None Some(("hé", "llo"))
```

`"abc".split("")` yields empty strings at both ends: the empty pattern matches before and after every character. To get characters use `chars()`.

For anything beyond these methods (alternatives, captures, repetition) use the `regex` crate; [guide 09](09-cli-and-systems-programming.md) has examples. For byte strings that are *mostly* UTF-8 (log files, `git` output), the `bstr` crate gives all of these methods on `&[u8]`.

### Literals

```rust
// file: text/src/bin/literals.rs
fn main() {
    let escaped = "tab:\t| quote:\" | backslash:\\ | unicode:\u{1F980} | hex:\x41";
    let raw = r"C:\no\escapes\here";
    let raw_hash = r#"she said "hi""#;             // add #s when the text contains "
    let bytes: &[u8; 5] = b"bytes";                // a byte-string literal: &[u8; N]
    let raw_bytes = br"\d+";
    let byte: u8 = b'A';
    let c_str: &std::ffi::CStr = c"for C";         // NUL-terminated (Rust 1.77+)
    let continued = "one long line \
                     continues here";              // \ at line end eats the newline and indentation
    let multi = "line one
line two";                                         // a literal newline is kept as is
    println!("{escaped}\n{raw}\n{raw_hash}\n{bytes:?}\n{raw_bytes:?} {byte}\n{c_str:?}");
    println!("{continued}\n{multi}");
}
```

```console
$ cd text
$ cargo run -q --bin literals
tab:	| quote:" | backslash:\ | unicode:🦀 | hex:A
C:\no\escapes\here
she said "hi"
[98, 121, 116, 101, 115]
[92, 100, 43] 65
"for C"
one long line continues here
line one
line two
```

---

## 9. Formatting

All formatting goes through the same machinery (`std::fmt`), driven by a format string checked **at compile time**:

| Macro | Writes to | Returns |
|---|---|---|
| `format!` | a new `String` | `String` |
| `print!`, `println!` | stdout | `()`; panics if stdout is closed |
| `eprint!`, `eprintln!` | stderr | `()` |
| `write!`, `writeln!` | any `fmt::Write` (e.g. `String`) or `io::Write` (e.g. `File`) | `Result` |
| `panic!`, `assert!`, `unreachable!`, … | the panic message | `!` |
| `format_args!` | nothing: builds a `fmt::Arguments` without allocating | `Arguments` |

### The format specification

A placeholder is `{argument:spec}`. The spec is `[[fill]align][sign]['#']['0'][width]['.' precision][type]`.

```rust
// file: text/src/bin/fmt_spec.rs
fn main() {
    let name = "Ferris";
    let n = 42;
    let pi = std::f64::consts::PI;

    // Arguments: positional, named, and captured from scope (inline)
    println!("{0} {1} {0}", "a", "b");
    println!("{who} is {age}", who = name, age = 9);
    println!("{name} has {n} claws");                 // inline: identifiers only, not expressions
    println!("{} {}", n + 1, name.len());              // expressions need positional {}

    // Width, alignment, fill
    println!("[{n:5}] [{n:<5}] [{n:^5}] [{n:>5}]");    // numbers right-align by default
    println!("[{name:8}] [{name:>8}] [{name:*^10}]");  // strings left-align by default
    println!("[{n:05}] [{:+}] [{:+05}]", 7, -7);       // zero-pad, always show the sign

    // Precision: digits after the point for floats, max chars for strings
    println!("{pi:.2} {pi:8.3} {pi:<8.1}| {:.3}", "truncated");
    println!("{:.0} {:.0} {:.0}", 0.5, 1.5, 2.5);     // round half to even

    // Width and precision from arguments
    let w = 10;
    let p = 3;
    println!("[{pi:w$.p$}] [{:>width$}] [{:.*}]", "x", 2, pi, width = 4);   // .* takes 2 args

    // Integer bases and the alternate flag #
    println!("{n:b} {n:o} {n:x} {n:X} {n:#b} {n:#x} {n:#010x}");
    println!("{:e} {:E} {:e}", 1234.5, 0.00012, 1e100);

    // Debug {:?}, pretty Debug {:#?}, and hex Debug for collections
    let v = vec![10, 255];
    println!("{v:?} {v:x?} {v:#X?}");
    println!("{:?} {:?} {:?}", "quote\"d", 'c', Some("x"));
    println!("{:#?}", (1, "two"));

    // Literal braces
    println!("{{}} {{{n}}}");

    // Pointers
    let r = &n;
    println!("{}", format!("{r:p}").starts_with("0x"));
}
```

```console
$ cd text
$ cargo run -q --bin fmt_spec
a b a
Ferris is 9
Ferris has 42 claws
43 6
[   42] [42   ] [ 42  ] [   42]
[Ferris  ] [  Ferris] [**Ferris**]
[00042] [+7] [-0007]
3.14    3.142 3.1     | tru
0 2 2
[     3.142] [   x] [3.14]
101010 52 2a 2A 0b101010 0x2a 0x0000002a
1.2345e3 1.2E-4 1e100
[10, 255] [a, ff] [
    0xA,
    0xFF,
]
"quote\"d" 'c' Some("x")
(
    1,
    "two",
)
{} {42}
true
```

### `Display`, `Debug` and implementing them

`{}` uses the `Display` trait (for users), `{:?}` uses `Debug` (for programmers). `Debug` can be derived; `Display` must be written by hand, because only you know how a value should look to a user. Implementing `Display` also gives you `to_string()` for free.

```rust
// file: text/src/bin/fmt_display.rs
use std::fmt;

#[derive(Debug, Clone, Copy)]
enum OrderStatus {
    New,
    Paid,
    Shipped,
    Cancelled,
}

impl fmt::Display for OrderStatus {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let s = match self {
            OrderStatus::New => "new",
            OrderStatus::Paid => "paid",
            OrderStatus::Shipped => "shipped",
            OrderStatus::Cancelled => "cancelled",
        };
        f.pad(s)           // pad() honours width, fill, alignment and precision
    }
}

struct Money {
    cents: i64,
}

impl fmt::Display for Money {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let sign = if self.cents < 0 { "-" } else { "" };
        let abs = self.cents.abs();
        // Build the text, then pad it as a whole so {:>10} works on the result
        let text = format!("{sign}€{}.{:02}", abs / 100, abs % 100);
        f.pad(&text)
    }
}

// Debug by hand: hide secrets, summarize big fields
struct Customer {
    name: String,
    card_number: String,
    history: Vec<u32>,
}

impl fmt::Debug for Customer {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.debug_struct("Customer")
            .field("name", &self.name)
            .field("card_number", &format_args!("****{}", &self.card_number[12..]))
            .field("history_len", &self.history.len())
            .finish_non_exhaustive()
    }
}

fn main() {
    for s in [OrderStatus::New, OrderStatus::Paid, OrderStatus::Shipped, OrderStatus::Cancelled] {
        println!("[{s:>10}] [{s:<10}] [{s:.4}] {s:?}");
    }
    let m = Money { cents: -123456 };
    println!("[{m}] [{m:>12}] {}", Money { cents: 5 });

    let c = Customer { name: "Ann".into(), card_number: "4111111111111111".into(), history: vec![1, 2, 3] };
    println!("{c:?}");
    println!("{c:#?}");

    let label = OrderStatus::Paid.to_string();      // from Display
    println!("{label}");
}
```

```console
$ cd text
$ cargo run -q --bin fmt_display
[       new] [new       ] [new] New
[      paid] [paid      ] [paid] Paid
[   shipped] [shipped   ] [ship] Shipped
[ cancelled] [cancelled ] [canc] Cancelled
[-€1234.56] [   -€1234.56] €0.05
Customer { name: "Ann", card_number: ****1111, history_len: 3, .. }
Customer {
    name: "Ann",
    card_number: ****1111,
    history_len: 3,
    ..
}
paid
```

Points to notice:

- A `Display` impl that calls `write!(f, "{}", s)` ignores the caller's width (`{s:>10}` would print unpadded). `f.pad(s)` applies width, alignment and precision for you. For a value assembled from several pieces, build the text first, then pad it.
- `debug_struct`, `debug_tuple`, `debug_list`, `debug_map` and `debug_set` produce output in the same format as derived `Debug`, including the `{:#?}` pretty version. `finish_non_exhaustive()` prints `..` to show that fields were left out.

### `write!` into a `String` and into files

`write!` works with anything that has a `write_fmt` method: types implementing `std::fmt::Write` (strings) and `std::io::Write` (files, sockets, stdout). Writing into an existing `String` avoids the temporary that `push_str(&format!(…))` creates.

```rust
// file: text/src/bin/fmt_write.rs
use std::fmt::Write as _;            // the trait, for String; `as _` avoids a name clash
use std::io::Write as _;             // the trait, for files and stdout

fn table(rows: &[(&str, u32, f64)]) -> String {
    let mut out = String::new();
    writeln!(out, "{:<8}|{:>5}|{:>9}", "item", "qty", "price").unwrap(); // String writes cannot fail
    writeln!(out, "{:-<8}+{:->5}+{:->9}", "", "", "").unwrap();
    for (name, qty, price) in rows {
        writeln!(out, "{name:<8}|{qty:>5}|{price:>9.2}").unwrap();
    }
    out
}

fn main() -> std::io::Result<()> {
    print!("{}", table(&[("pen", 3, 1.5), ("notebook", 12, 4.25)]));

    // io::Write: errors are real here (disk full, closed pipe), so propagate them
    let mut stdout = std::io::stdout().lock();
    writeln!(stdout, "written with writeln! to {}", "stdout")?;

    // format_args!: format without allocating, pass it on
    log(format_args!("{} + {} = {}", 2, 2, 2 + 2));
    Ok(())
}

fn log(args: std::fmt::Arguments<'_>) {
    eprintln!("[log] {args}");
}
```

```console
$ cd text
$ cargo run -q --bin fmt_write
item    |  qty|    price
--------+-----+---------
pen     |    3|     1.50
notebook|   12|     4.25
written with writeln! to stdout
[log] 2 + 2 = 4
```

> The `use std::fmt::Write as _;` form imports a trait only for its methods without binding its name. You need it because `std::fmt::Write` and `std::io::Write` are both called `Write`.

---

## 10. Parsing text

`str::parse::<T>()` calls `T::from_str`, from the `FromStr` trait. All numeric types, `bool`, `char`, `IpAddr`, `SocketAddr` and more implement it. Each has its own error type, which tells you *why* parsing failed.

```rust
// file: text/src/bin/parse_basics.rs
use std::net::IpAddr;
use std::num::IntErrorKind;

fn main() {
    // The target type comes from a turbofish or from an annotation
    let a = "42".parse::<i32>();
    let b: Result<u8, _> = "300".parse();
    let c: Result<f64, _> = "2.5e3".parse();
    println!("{a:?} {b:?} {c:?}");

    // Errors carry a kind
    for input in ["", "-", "12a", "99999999999", "-1"] {
        match input.parse::<u32>() {
            Ok(n) => println!("{input:?} -> {n}"),
            Err(e) => {
                let why = match e.kind() {
                    IntErrorKind::Empty => "empty",
                    IntErrorKind::InvalidDigit => "invalid digit",
                    IntErrorKind::PosOverflow => "too big",
                    IntErrorKind::NegOverflow => "too small",
                    _ => "other",
                };
                println!("{input:?} -> error: {e} ({why})");
            }
        }
    }

    // parse does NOT trim: whitespace is an invalid digit
    println!("{:?} {:?}", " 7".parse::<i32>(), " 7 ".trim().parse::<i32>());
    // A leading + is accepted; underscores are not
    println!("{:?} {:?}", "+7".parse::<i32>(), "1_000".parse::<i32>());

    // Other radixes
    println!("{:?} {:?} {:?}", i64::from_str_radix("ff", 16), u8::from_str_radix("1010", 2),
             u32::from_str_radix("0xff".trim_start_matches("0x"), 16));

    // Floats accept special values
    for s in ["inf", "-infinity", "NaN", "1e400", "0.1"] {
        print!("{:?} ", s.parse::<f64>());
    }
    println!();

    // bool, char, IP addresses
    println!("{:?} {:?} {:?}", "true".parse::<bool>(), "yes".parse::<bool>(), "x".parse::<char>());
    println!("{:?}", "::1".parse::<IpAddr>().map(|ip| ip.is_loopback()));

    // Many values: collect into Result<Vec<_>, _> stops at the first error
    let good: Result<Vec<i32>, _> = "1 2 3".split(' ').map(str::parse::<i32>).collect();
    let bad: Result<Vec<i32>, _> = "1 x 3".split(' ').map(str::parse::<i32>).collect();
    println!("{good:?} {bad:?}");
    // ...or keep the good ones
    let lenient: Vec<i32> = "1 x 3".split(' ').filter_map(|s| s.parse().ok()).collect();
    println!("{lenient:?}");
}
```

```console
$ cd text
$ cargo run -q --bin parse_basics
Ok(42) Err(ParseIntError { kind: PosOverflow }) Ok(2500.0)
"" -> error: cannot parse integer from empty string (empty)
"-" -> error: invalid digit found in string (invalid digit)
"12a" -> error: invalid digit found in string (invalid digit)
"99999999999" -> error: number too large to fit in target type (too big)
"-1" -> error: invalid digit found in string (invalid digit)
Err(ParseIntError { kind: InvalidDigit }) Ok(7)
Ok(7) Err(ParseIntError { kind: InvalidDigit })
Ok(255) Ok(10) Ok(255)
Ok(inf) Ok(-inf) Ok(NaN) Ok(inf) Ok(0.1)
Ok(true) Err(ParseBoolError) Ok('x')
Ok(true)
Ok([1, 2, 3]) Err(ParseIntError { kind: InvalidDigit })
[1, 3]
```

### Implementing `FromStr` for your own types

Implement `FromStr` and your type works with `parse()`. The orders domain needs to parse a status and a quantity-times-SKU line:

```rust
// file: text/src/bin/parse_fromstr.rs
use std::fmt;
use std::str::FromStr;

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
enum OrderStatus {
    New,
    Paid,
    Shipped,
    Cancelled,
}

#[derive(Debug, PartialEq, Eq)]
struct ParseStatusError(String);

impl fmt::Display for ParseStatusError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "unknown order status {:?} (expected new, paid, shipped or cancelled)", self.0)
    }
}
impl std::error::Error for ParseStatusError {}

impl FromStr for OrderStatus {
    type Err = ParseStatusError;
    fn from_str(s: &str) -> Result<Self, Self::Err> {
        match s.trim().to_ascii_lowercase().as_str() {
            "new" => Ok(OrderStatus::New),
            "paid" => Ok(OrderStatus::Paid),
            "shipped" => Ok(OrderStatus::Shipped),
            "cancelled" | "canceled" => Ok(OrderStatus::Cancelled),
            _ => Err(ParseStatusError(s.to_string())),
        }
    }
}

// "3 x SKU-001 @ 4.50" -> OrderItem
#[derive(Debug)]
struct OrderItem {
    sku: String,
    quantity: u32,
    unit_price_cents: u64,
}

impl FromStr for OrderItem {
    type Err = String;
    fn from_str(s: &str) -> Result<Self, String> {
        let (qty, rest) = s.split_once(" x ").ok_or("missing ' x '")?;
        let (sku, price) = rest.split_once(" @ ").ok_or("missing ' @ '")?;
        let quantity = qty.trim().parse().map_err(|e| format!("bad quantity {qty:?}: {e}"))?;
        let (units, cents) = price.trim().split_once('.').unwrap_or((price.trim(), "0"));
        let units: u64 = units.parse().map_err(|e| format!("bad price {price:?}: {e}"))?;
        let cents: u64 = format!("{cents:0<2}")[..2].parse().map_err(|e| format!("bad cents: {e}"))?;
        Ok(OrderItem { sku: sku.trim().to_string(), quantity, unit_price_cents: units * 100 + cents })
    }
}

fn main() {
    for s in ["paid", " SHIPPED ", "canceled", "lost"] {
        match s.parse::<OrderStatus>() {
            Ok(st) => println!("{s:?} -> {st:?}"),
            Err(e) => println!("{s:?} -> {e}"),
        }
    }
    for line in ["3 x SKU-001 @ 4.50", "1 x SKU-9 @ 12", "two x SKU-1 @ 1.00", "SKU-1"] {
        match line.parse::<OrderItem>() {
            Ok(item) => println!("{} x {} at {} cents = {} cents", item.quantity, item.sku,
                                 item.unit_price_cents, item.quantity as u64 * item.unit_price_cents),
            Err(e) => println!("{line:?}: {e}"),
        }
    }
}
```

```console
$ cd text
$ cargo run -q --bin parse_fromstr
"paid" -> Paid
" SHIPPED " -> Shipped
"canceled" -> Cancelled
"lost" -> unknown order status "lost" (expected new, paid, shipped or cancelled)
3 x SKU-001 at 450 cents = 1350 cents
1 x SKU-9 at 1200 cents = 1200 cents
"two x SKU-1 @ 1.00": bad quantity "two": invalid digit found in string
"SKU-1": missing ' x '
```

> **`FromStr` vs `TryFrom<&str>`.** Both work; `FromStr` is what `parse()` uses and what crates such as Clap and Serde helpers look for, so prefer it for "text to value". Never use floating point for money: store cents in an integer, as above, or use a decimal crate such as `rust_decimal`.

For structured formats (JSON, TOML, CSV) do not write parsers by hand: use Serde ([guide 08](08-web-and-services.md) and [guide 09](09-cli-and-systems-programming.md)).

---

## 11. OS strings, paths and C strings

### `OsString` and `OsStr`

Operating systems do not use UTF-8 strings. On Linux a file name or environment variable is any sequence of bytes except `/` and NUL; on Windows it is a sequence of 16-bit units that may contain unpaired surrogates. `OsString` (owned) and `&OsStr` (borrowed) hold those values losslessly. You meet them in `std::env::args_os`, `std::env::var_os`, `Path::file_name` and `DirEntry::file_name`.

Converting to `&str` can fail, so you choose what to do:

| Method | Returns | When invalid |
|---|---|---|
| `os.to_str()` | `Option<&str>` | `None` |
| `os.to_string_lossy()` | `Cow<str>` | replaces bad parts with U+FFFD |
| `os_string.into_string()` | `Result<String, OsString>` | gives the `OsString` back |
| `os.display()` | something that implements `Display` (Rust 1.87+) | lossy, for printing |
| `os.as_encoded_bytes()` | `&[u8]` | never fails; the bytes are platform-specific |

```rust
// file: text/src/bin/os_strings.rs
use std::ffi::{OsStr, OsString};
use std::os::unix::ffi::OsStrExt;            // Unix only: OsStr <-> bytes

fn main() {
    let good: OsString = OsString::from("report.txt");
    // A Linux file name that is not UTF-8 (byte 0xFF is never valid UTF-8)
    let bad: &OsStr = OsStr::from_bytes(b"caf\xff.txt");

    for name in [good.as_os_str(), bad] {
        println!("to_str: {:?} | lossy: {} | display: {} | bytes: {:?}",
                 name.to_str(), name.to_string_lossy(), name.display(), name.as_encoded_bytes());
    }
    println!("{:?}", bad.to_owned().into_string());

    // Building OsStrings
    let mut s = OsString::from("prefix-");
    s.push("suffix");
    println!("{s:?} len {}", s.len());
    println!("{}", OsStr::new("a.TXT").eq_ignore_ascii_case("A.txt"));
}
```

```console
$ cd text
$ cargo run -q --bin os_strings
to_str: Some("report.txt") | lossy: report.txt | display: report.txt | bytes: [114, 101, 112, 111, 114, 116, 46, 116, 120, 116]
to_str: None | lossy: caf�.txt | display: caf�.txt | bytes: [99, 97, 102, 255, 46, 116, 120, 116]
Err("caf\xFF.txt")
"prefix-suffix" len 13
true
```

### `Path` and `PathBuf`

`Path` (borrowed) and `PathBuf` (owned) wrap an `OsStr`/`OsString` and add path operations. They are to `OsString` what `&str`/`String` are to `Vec<u8>`. Build paths with `join` and `push`, never by concatenating strings with `"/"`.

```rust
// file: text/src/bin/paths.rs
use std::path::{Component, Path, PathBuf};

fn main() {
    let p = Path::new("/srv/orders/2026/report.final.csv");
    println!("file_name  {:?}", p.file_name());
    println!("file_stem  {:?}", p.file_stem());       // up to the LAST dot
    println!("file_prefix {:?}", p.file_prefix());    // up to the FIRST dot
    println!("extension  {:?}", p.extension());
    println!("parent     {:?}", p.parent());
    println!("absolute {} relative {}", p.is_absolute(), p.is_relative());
    println!("starts_with /srv: {}, ends_with 2026/report.final.csv: {}",
             p.starts_with("/srv"), p.ends_with("2026/report.final.csv"));
    println!("{:?}", p.strip_prefix("/srv/orders"));
    for c in p.components() {
        print!("{c:?} ");
    }
    println!();

    // Building
    let mut out = PathBuf::from("target");
    out.push("release");
    out.push("app");
    out.set_extension("exe");
    println!("{}", out.display());
    println!("{}", Path::new("logs").join("2026").join("app.log").display());
    println!("{}", p.with_file_name("summary.txt").display());
    println!("{}", p.with_extension("json").display());

    // TRAP: joining an absolute path REPLACES the base
    println!("{}", Path::new("/data/uploads").join("/etc/passwd").display());
    // Defend against it (and against "..") when a path comes from a user
    let user = "../../etc/passwd";
    let safe = Path::new(user).components().all(|c| matches!(c, Component::Normal(_)));
    println!("{user:?} is safe to join: {safe}");

    // Paths compare by components, not by text
    println!("{}", Path::new("a//b/./c") == Path::new("a/b/c"));
    println!("{:?}", Path::new("a//b/./c").components().collect::<Vec<_>>());
    // ...but ".." is NOT resolved (that needs the file system: fs::canonicalize)
    println!("{}", Path::new("a/../b") == Path::new("b"));

    // Converting
    let as_str: Option<&str> = p.to_str();
    let from_string: PathBuf = String::from("x/y").into();
    println!("{as_str:?} {from_string:?}");
}
```

```console
$ cd text
$ cargo run -q --bin paths
file_name  Some("report.final.csv")
file_stem  Some("report.final")
file_prefix Some("report")
extension  Some("csv")
parent     Some("/srv/orders/2026")
absolute true relative false
starts_with /srv: true, ends_with 2026/report.final.csv: true
Ok("2026/report.final.csv")
RootDir Normal("srv") Normal("orders") Normal("2026") Normal("report.final.csv")
target/release/app.exe
logs/2026/app.log
/srv/orders/2026/summary.txt
/srv/orders/2026/report.final.json
/etc/passwd
"../../etc/passwd" is safe to join: false
true
[Normal("a"), Normal("b"), Normal("c")]
false
Some("/srv/orders/2026/report.final.csv") "x/y"
```

Two things to remember: `Path::display()` exists because a path may not be valid UTF-8, and `{:?}` on a path prints it quoted with escapes. For code that only deals with UTF-8 paths (most web services, build tools), the `camino` crate offers `Utf8Path` and `Utf8PathBuf`, which deref to `str`.

### `CString` and `CStr`

C functions expect a pointer to bytes ending with a NUL (`\0`) and containing no other NUL. `CString` (owned) and `&CStr` (borrowed) guarantee exactly that. They matter for FFI, covered in [guide 06](06-unsafe-ffi-macros.md); here are the conversions:

```rust
// file: text/src/bin/c_strings.rs
use std::ffi::{CStr, CString};

fn main() {
    // From Rust text: fails if it contains an interior NUL
    let ok = CString::new("hello").unwrap();
    let err = CString::new("hel\0lo");
    println!("{ok:?} {:?}", ok.as_bytes_with_nul());
    println!("{err:?}");

    // c"..." literals are &'static CStr (checked at compile time)
    let lit: &CStr = c"literal";
    println!("{lit:?} {} bytes + NUL", lit.count_bytes());

    // From bytes that already end with NUL
    let from_bytes = CStr::from_bytes_with_nul(b"raw\0").unwrap();
    let until_nul = CStr::from_bytes_until_nul(b"stop\0ignored").unwrap();
    println!("{from_bytes:?} {until_nul:?}");

    // Back to Rust strings: C strings need not be UTF-8
    println!("{:?} {}", lit.to_str(), lit.to_string_lossy());
    let owned: String = ok.into_string().unwrap();
    println!("{owned}");
}
```

```console
$ cd text
$ cargo run -q --bin c_strings
"hello" [104, 101, 108, 108, 111, 0]
Err(NulError(3, [104, 101, 108, 0, 108, 111]))
"literal" 7 bytes + NUL
"raw" "stop"
Ok("literal") literal
hello
```

> **The classic `CString` bug**: `let p = CString::new("x").unwrap().as_ptr();` creates a temporary `CString`, takes its pointer and drops the `CString` at the end of the statement, so `p` dangles. Keep the `CString` in a variable for as long as C uses the pointer. Rust warns about this pattern (`dangling_pointers_from_temporaries`).

---

## 12. Error handling: panic, `Option` and `Result`

Rust has no exceptions. It splits failures into two kinds and gives each its own mechanism:

| | Mechanism | Use it for | Caller can… |
|---|---|---|---|
| **Unrecoverable** | `panic!` (and `unwrap`, `expect`, out-of-bounds indexing, integer overflow in debug builds…) | bugs: a broken invariant, "this cannot happen" | not handle it in normal code; the thread unwinds and the program usually ends |
| **Recoverable** | `Result<T, E>` (and `Option<T>` for "no value") | anything a caller may reasonably handle: missing files, bad input, network errors | inspect it, retry, add context, pass it on with `?` |

The rule of thumb: if the failure is caused by the **outside world** (input, files, network, users), return a `Result`. If it can only happen because **your code is wrong**, panic. A function that panics on bad *input* is a bug waiting to be found by a user.

```toml
# file: errors/Cargo.toml
[package]
name = "errors"
version = "0.1.0"
edition = "2024"
```

### Panics

```rust
// file: errors/src/bin/panics.rs
fn main() {
    let v = vec![1, 2, 3];
    let i = v.len() + 7;            // pretend this came from a computation with a bug

    // Every line below panics; uncomment one at a time to see the message
    // panic!("something went badly wrong: {}", 42);
    // None::<i32>.unwrap();
    // "x".parse::<i32>().expect("hard-coded literal must parse");
    // unreachable!("state machine reached an impossible state");
    // todo!("handle refunds");
    // assert!(v.len() > 5, "vector too short: {}", v.len());
    // assert_eq!(v[0], 2, "first element");

    debug_assert!(v.is_sorted());   // checked in debug builds only

    println!("about to index {i}");
    let x = v[i];                   // index out of bounds: the panic we actually get
    println!("never printed {x}");
}
```

```console
$ cd errors
$ cargo run -q --bin panics; echo "exit code $?"
about to index 10

thread 'main' (<any>) panicked at src/bin/panics.rs:18:14:
index out of bounds: the len is 3 but the index is 10
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
exit code 101
```

When a thread panics, Rust prints the message and the location, then **unwinds** the stack: it runs the destructors (`Drop`) of every live value in every frame, so files are closed and locks released, and the thread ends. If that thread is `main`, the process exits with code **101**. `RUST_BACKTRACE=1` adds a backtrace; [section 15](#15-designing-errors-main-exit-codes-and-panics) shows one, and [guide 06](06-unsafe-ffi-macros.md) covers `catch_unwind`, panic hooks and `panic = "abort"` in depth.

The panicking helpers and when they fit:

| Call | Panics when | Good for |
|---|---|---|
| `unwrap()` | `None` / `Err` | tests, examples, prototypes |
| `expect("why it cannot fail")` | `None` / `Err` | invariants: the message documents the assumption |
| `unreachable!()` | reached | a `match` arm that logic rules out |
| `todo!()`, `unimplemented!()` | reached | unfinished code (type-checks as any type) |
| `assert!`, `assert_eq!`, `assert_ne!` | condition false | preconditions, tests |
| `debug_assert!` and friends | condition false, debug builds only | expensive checks |
| `v[i]`, `&s[a..b]`, `a / 0`, `RefCell::borrow_mut` twice | the operation is invalid | (use `get`, `checked_div`, `try_borrow_mut` to avoid them) |

### `Option<T>` and `Result<T, E>` in one page

Both are plain enums from the prelude:

```rust
enum Option<T> { None, Some(T) }
enum Result<T, E> { Ok(T), Err(E) }
```

Both are marked `#[must_use]`: ignoring a `Result` is a warning, so errors are not lost silently.

```rust
// file: errors/src/bin/result_basics.rs
use std::fs;
use std::io;
use std::num::ParseIntError;

fn parse_qty(s: &str) -> Result<u32, ParseIntError> {
    s.trim().parse::<u32>()
}

fn main() {
    // 1. match: handle both cases explicitly
    match parse_qty("42") {
        Ok(n) => println!("quantity {n}"),
        Err(e) => println!("error: {e}"),
    }

    // 2. if let / let-else when you only care about one case
    if let Ok(n) = parse_qty("7") {
        println!("got {n}");
    }
    let Ok(n) = parse_qty("12") else {
        println!("not a number");
        return;
    };
    println!("let-else gave {n}");

    // 3. Matching on the kind of an I/O error
    match fs::read_to_string("/definitely/missing.txt") {
        Ok(text) => println!("{text}"),
        Err(e) if e.kind() == io::ErrorKind::NotFound => println!("no such file ({e})"),
        Err(e) => println!("other error: {e}"),
    }

    // 4. Combinators: transform without matching
    println!("{:?}", parse_qty("21").map(|n| n * 2));                  // Ok(42)
    println!("{:?}", parse_qty("x").map_err(|e| format!("bad qty: {e}")));
    println!("{}", parse_qty("x").unwrap_or(1));                        // default value
    println!("{}", parse_qty("x").unwrap_or_default());                 // 0
    println!("{}", parse_qty("x").unwrap_or_else(|e| e.to_string().len() as u32));
    println!("{:?}", parse_qty("5").and_then(|a| parse_qty("10").map(|b| a + b)));  // chain fallible steps
    println!("{:?}", parse_qty("x").or_else(|_| parse_qty("0")));       // try something else
    println!("{}", parse_qty("3").is_ok_and(|n| n > 2));
    println!("{}", parse_qty("x").is_err_and(|e| e.to_string().contains("invalid")));
    println!("{:?}", parse_qty("9").inspect(|n| println!("  (saw {n})")));

    // 5. Converting between Option and Result
    let maybe: Option<u32> = parse_qty("8").ok();           // Result -> Option (drops the error)
    let err_only: Option<ParseIntError> = parse_qty("x").err();
    let required: Result<u32, &str> = None.ok_or("missing quantity");   // Option -> Result
    let lazy: Result<u32, String> = None.ok_or_else(|| format!("missing at line {}", 3));
    println!("{maybe:?} {err_only:?} {required:?} {lazy:?}");

    // 6. transpose: Option<Result<T, E>> <-> Result<Option<T>, E>
    let optional_field: Option<&str> = Some("15");
    let parsed: Result<Option<u32>, ParseIntError> = optional_field.map(parse_qty).transpose();
    println!("{parsed:?}");

    // 7. flatten nested Results (Rust 1.89+)
    let nested: Result<Result<u32, String>, String> = Ok(Err("inner".into()));
    println!("{:?}", nested.flatten());
}
```

```console
$ cd errors
$ cargo run -q --bin result_basics
quantity 42
got 7
let-else gave 12
no such file (No such file or directory (os error 2))
Ok(42)
Err("bad qty: invalid digit found in string")
1
0
29
Ok(15)
Ok(0)
true
true
  (saw 9)
Ok(9)
Some(8) Some(ParseIntError { kind: InvalidDigit }) Err("missing quantity") Err("missing at line 3")
Ok(Some(15))
Err("inner")
```

### Option combinators worth knowing

```rust
// file: errors/src/bin/option_basics.rs
#[derive(Debug)]
struct Customer {
    name: String,
    email: Option<String>,
    referrer: Option<Box<Customer>>,
}

fn main() {
    let ann = Customer { name: "Ann".into(), email: Some("ann@example.com".into()), referrer: None };
    let bob = Customer { name: "Bob".into(), email: None, referrer: Some(Box::new(ann)) };

    // as_deref: Option<String> -> Option<&str> without moving
    println!("{:?} {:?}", bob.email.as_deref(), bob.email.as_deref().unwrap_or("(no email)"));

    // and_then chains steps that may each be missing
    let ref_email = bob.referrer.as_ref().and_then(|r| r.email.as_deref());
    println!("referrer's email: {ref_email:?}");

    // map, filter, is_some_and, is_none_or
    let domain = ref_email.and_then(|e| e.split_once('@')).map(|(_, d)| d);
    println!("{domain:?} {}", domain.is_some_and(|d| d.ends_with(".com")));
    println!("{}", bob.email.is_none_or(|e| e.contains('@')));
    println!("{:?}", Some(4).filter(|n| n % 2 == 1));

    // zip, xor, or
    println!("{:?} {:?} {:?}", Some(1).zip(Some('a')), Some(1).xor(None::<i32>), None.or(Some(9)));

    // take / replace / get_or_insert_with: change an Option in place
    let mut slot: Option<String> = None;
    slot.get_or_insert_with(|| "default".into()).push('!');
    let old = slot.replace("new".into());
    let taken = slot.take();
    println!("{old:?} {taken:?} {slot:?}");

    // Option<&T> -> Option<T>: copied() / cloned()
    let v = vec![10, 20];
    let first: Option<i32> = v.first().copied();
    println!("{first:?} {}", bob.name);
}
```

```console
$ cd errors
$ cargo run -q --bin option_basics
None "(no email)"
referrer's email: Some("ann@example.com")
Some("example.com") true
true
None
Some((1, 'a')) Some(1) Some(9)
Some("default!") Some("new") None
Some(10) Bob
```

### The `?` operator

`expr?` means: if `expr` is `Ok(v)` (or `Some(v)`), the whole expression is `v`; otherwise **return early** from the current function with the error (or `None`). Before returning, the error is converted with `From::from` into the function's error type. That one conversion step is what makes error handling in Rust scale ([section 13](#13-custom-error-types-and-the-error-trait)).

```rust
// file: errors/src/bin/question_mark.rs
use std::fs::File;
use std::io::{self, BufRead, BufReader};

// Without ?
fn first_line_verbose(path: &str) -> Result<String, io::Error> {
    let file = match File::open(path) {
        Ok(f) => f,
        Err(e) => return Err(e),
    };
    let mut line = String::new();
    match BufReader::new(file).read_line(&mut line) {
        Ok(_) => {}
        Err(e) => return Err(e),
    }
    Ok(line.trim_end().to_string())
}

// With ?: the same function
fn first_line(path: &str) -> Result<String, io::Error> {
    let mut line = String::new();
    BufReader::new(File::open(path)?).read_line(&mut line)?;
    Ok(line.trim_end().to_string())
}

// ? on Option returns None early
fn last_char_of_first_word(s: &str) -> Option<char> {
    s.split_whitespace().next()?.chars().last()
}

// ? also works in closures that return Result/Option, e.g. inside map + collect
fn parse_all(items: &[&str]) -> Result<Vec<i64>, std::num::ParseIntError> {
    items.iter().map(|s| Ok(s.parse::<i64>()? * 10)).collect()
}

fn main() {
    println!("{:?}", first_line_verbose("Cargo.toml"));
    println!("{:?}", first_line("Cargo.toml"));
    println!("{:?}", first_line("nope.toml").map_err(|e| e.kind()));
    println!("{:?} {:?}", last_char_of_first_word("hello world"), last_char_of_first_word("   "));
    println!("{:?} {:?}", parse_all(&["1", "2"]), parse_all(&["1", "zwei"]));
}
```

```console
$ cd errors
$ cargo run -q --bin question_mark
Ok("# file: errors/Cargo.toml")
Ok("# file: errors/Cargo.toml")
Err(NotFound)
Some('o') None
Ok([10, 20]) Err(ParseIntError { kind: InvalidDigit })
```

`?` cannot mix `Option` and `Result` in one function: in a function returning `Result`, convert an `Option` with `.ok_or(...)?` or `.ok_or_else(|| ...)?`. And `?` only works inside a function that returns `Result`, `Option` (or another type implementing the `Try` machinery, such as `ControlFlow`). Using it in a `fn main()` that returns `()` is a compile error:

```rust
// file: oops/src/main.rs
// ❌ does not compile: ? in a function that returns ()
fn main() {
    let n: i32 = "5".parse()?;
    println!("{n}");
}
```

```console
$ cd oops
$ cargo build -q
error[E0277]: the `?` operator can only be used in a function that returns `Result` or `Option` (or another type that implements `FromResidual`)
 --> src/main.rs:4:29
  |
3 | fn main() {
  | --------- this function should return `Result` or `Option` to accept `?`
4 |     let n: i32 = "5".parse()?;
  |                             ^ cannot use the `?` operator in a function that returns `()`
  |
help: consider adding return type
  |
3 ~ fn main() -> Result<(), Box<dyn std::error::Error>> {
4 |     let n: i32 = "5".parse()?;
5 |     println!("{n}");
6 +     Ok(())
  |

For more information about this error, try `rustc --explain E0277`.
error: could not compile `oops` (bin "oops") due to 1 previous error
```

The compiler's suggestion is the fix: make `main` return a `Result` ([section 15](#15-designing-errors-main-exit-codes-and-panics)).

### Collecting many `Result`s

```rust
// file: errors/src/bin/collect_results.rs
fn main() {
    let inputs = ["3", "x", "5", "y"];

    // Stop at the first error
    let all: Result<Vec<i32>, _> = inputs.iter().map(|s| s.parse::<i32>()).collect();
    println!("{all:?}");

    // Keep going and separate successes from failures
    let (oks, errs): (Vec<_>, Vec<_>) = inputs.iter().map(|s| s.parse::<i32>()).partition(Result::is_ok);
    let numbers: Vec<i32> = oks.into_iter().map(Result::unwrap).collect();
    let errors: Vec<String> = errs.into_iter().map(|e| e.unwrap_err().to_string()).collect();
    println!("{numbers:?} {errors:?}");

    // Report which input failed
    for (line, s) in inputs.iter().enumerate() {
        if let Err(e) = s.parse::<i32>() {
            println!("line {}: {s:?}: {e}", line + 1);
        }
    }

    // sum() and product() also short-circuit on Result
    let total: Result<i32, _> = ["1", "2", "3"].iter().map(|s| s.parse::<i32>()).sum();
    println!("{total:?}");

    // Option collects the same way
    let firsts: Option<Vec<char>> = ["ab", "", "cd"].iter().map(|s| s.chars().next()).collect();
    println!("{firsts:?}");
}
```

```console
$ cd errors
$ cargo run -q --bin collect_results
Err(ParseIntError { kind: InvalidDigit })
[3, 5] ["invalid digit found in string", "invalid digit found in string"]
line 2: "x": invalid digit found in string
line 4: "y": invalid digit found in string
Ok(6)
None
```

---

## 13. Custom error types and the `Error` trait

A function's error type is part of its API. `String` errors (`Result<T, String>`) are fine in a script, but callers cannot match on them, and they lose the underlying cause. The idiomatic alternative is an **error enum**: one variant per failure the caller might want to distinguish, implementing `std::error::Error`.

The trait itself is small:

```rust
pub trait Error: Debug + Display {
    fn source(&self) -> Option<&(dyn Error + 'static)> { None }   // the underlying cause
    // description() and cause() are deprecated; provide() is unstable
}
```

So an error type needs `Debug` (usually derived), `Display` (the message for humans, lowercase and without trailing punctuation by convention), and optionally `source()` to expose the error it wraps.

### A hand-written error enum

```rust
// file: errors/src/bin/custom_error.rs
use std::error::Error;
use std::fmt;
use std::num::ParseIntError;

#[derive(Debug)]
enum ConfigError {
    Missing(&'static str),
    Invalid { key: &'static str, source: ParseIntError },
    OutOfRange { key: &'static str, value: i64 },
}

impl fmt::Display for ConfigError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ConfigError::Missing(k) => write!(f, "missing key `{k}`"),
            // Do NOT repeat the source's message here: callers print the chain
            ConfigError::Invalid { key, .. } => write!(f, "key `{key}` is not a number"),
            ConfigError::OutOfRange { key, value } => write!(f, "key `{key}` out of range: {value}"),
        }
    }
}

impl Error for ConfigError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            ConfigError::Invalid { source, .. } => Some(source),
            _ => None,
        }
    }
}

fn read_port(raw: Option<&str>) -> Result<u16, ConfigError> {
    let raw = raw.ok_or(ConfigError::Missing("port"))?;
    let value: i64 = raw.parse().map_err(|source| ConfigError::Invalid { key: "port", source })?;
    u16::try_from(value).map_err(|_| ConfigError::OutOfRange { key: "port", value })
}

// Print an error and all its causes
fn report(e: &dyn Error) -> String {
    let mut s = e.to_string();
    let mut cur = e.source();
    while let Some(cause) = cur {
        s.push_str(&format!(": {cause}"));
        cur = cause.source();
    }
    s
}

fn main() {
    for input in [Some("8080"), Some("http"), Some("99999"), None] {
        match read_port(input) {
            Ok(p) => println!("{input:?}: port {p}"),
            Err(e) => {
                println!("{input:?}: {}", report(&e));
                // Callers can match on the variant
                if let ConfigError::OutOfRange { value, .. } = e {
                    println!("    (hint: ports go up to 65535, not {value})");
                }
            }
        }
    }
}
```

```console
$ cd errors
$ cargo run -q --bin custom_error
Some("8080"): port 8080
Some("http"): key `port` is not a number: invalid digit found in string
Some("99999"): key `port` out of range: 99999
    (hint: ports go up to 65535, not 99999)
None: missing key `port`
```

> **Display or source, not both.** If `Display` for the outer error includes the inner message *and* `source()` returns the inner error, a reporter that walks the chain prints the message twice. The convention (from the Rust API guidelines and the error-handling working group): an error either includes its cause in its message or returns it from `source()`. Prefer `source()`.

### `From` lets `?` convert errors

When the function's error type implements `From<E>` for an inner error `E`, `?` converts automatically:

```rust
// file: errors/src/bin/from_conversions.rs
use std::error::Error;
use std::{fmt, fs, io, num::ParseIntError};

#[derive(Debug)]
enum LoadError {
    Io(io::Error),
    Parse { line: usize, source: ParseIntError },
}

impl fmt::Display for LoadError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            LoadError::Io(_) => write!(f, "could not read the quantities file"),
            LoadError::Parse { line, .. } => write!(f, "line {line} is not a quantity"),
        }
    }
}

impl Error for LoadError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            LoadError::Io(e) => Some(e),
            LoadError::Parse { source, .. } => Some(source),
        }
    }
}

impl From<io::Error> for LoadError {
    fn from(e: io::Error) -> Self {
        LoadError::Io(e)
    }
}

fn total_quantity(path: &str) -> Result<u64, LoadError> {
    let text = fs::read_to_string(path)?;                    // io::Error -> LoadError via From
    let mut total = 0;
    for (i, line) in text.lines().enumerate() {
        // ParseIntError has no From impl here (we want the line number), so map_err
        let n: u64 = line.trim().parse().map_err(|source| LoadError::Parse { line: i + 1, source })?;
        total += n;
    }
    Ok(total)
}

fn main() {
    fs::write("qty-ok.txt", "3\n4\n5\n").unwrap();
    fs::write("qty-bad.txt", "3\nfour\n5\n").unwrap();
    for path in ["qty-ok.txt", "qty-bad.txt", "qty-missing.txt"] {
        match total_quantity(path) {
            Ok(t) => println!("{path}: total {t}"),
            Err(e) => println!("{path}: {e} (cause: {})", e.source().map_or("-".into(), |c| c.to_string())),
        }
    }
}
```

```console
$ cd errors
$ cargo run -q --bin from_conversions
qty-ok.txt: total 12
qty-bad.txt: line 2 is not a quantity (cause: invalid digit found in string)
qty-missing.txt: could not read the quantities file (cause: No such file or directory (os error 2))
```

Implement `From` for an inner error only when the conversion needs no extra information. When it does (a line number, a file name, the key being parsed), use `map_err` at the call site, as above, or add context with `anyhow` ([section 14](#14-thiserror-and-anyhow)).

### `Box<dyn Error>`: any error at all

`Box<dyn Error>` holds any type that implements `Error`. The standard library provides `From<E> for Box<dyn Error>` for every such `E`, and also `From<&str>` and `From<String>`, so `?` converts anything into it. It is the quick way to write applications and examples; the cost is that callers can no longer `match` on variants (they can still **downcast**).

Add `+ Send + Sync` if the error may cross threads (it usually should: async runtimes and thread pools require it).

```rust
// file: errors/src/bin/box_dyn.rs
use std::error::Error;
use std::fmt;

type BoxError = Box<dyn Error + Send + Sync + 'static>;

#[derive(Debug)]
struct QuotaExceeded {
    used: u32,
}
impl fmt::Display for QuotaExceeded {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "quota exceeded ({} requests)", self.used)
    }
}
impl Error for QuotaExceeded {}

fn step(n: u32) -> Result<u32, BoxError> {
    match n {
        0 => Err("zero is not allowed".into()),                  // &str -> Box<dyn Error>
        1 => Err(format!("one is {} too", "odd").into()),         // String -> Box<dyn Error>
        2 => Ok("x".parse::<u32>()?),                             // ParseIntError -> Box
        3 => Err(Box::new(QuotaExceeded { used: 1000 })),         // our own type
        4 => Err(std::io::Error::other("disk on fire").into()),  // io::Error::other wraps anything
        n => Ok(n * 10),
    }
}

fn main() {
    for n in 0..=5 {
        match step(n) {
            Ok(v) => println!("{n}: ok {v}"),
            Err(e) => {
                // Downcasting: ask "is it really a QuotaExceeded?"
                if let Some(q) = e.downcast_ref::<QuotaExceeded>() {
                    println!("{n}: quota error, used = {}", q.used);
                } else if let Some(io) = e.downcast_ref::<std::io::Error>() {
                    println!("{n}: I/O error of kind {:?}: {io}", io.kind());
                } else {
                    println!("{n}: {e}  [Debug: {e:?}]");
                }
            }
        }
    }
}
```

```console
$ cd errors
$ cargo run -q --bin box_dyn
0: zero is not allowed  [Debug: "zero is not allowed"]
1: one is odd too  [Debug: "one is odd too"]
2: invalid digit found in string  [Debug: ParseIntError { kind: InvalidDigit }]
3: quota error, used = 1000
4: I/O error of kind Other: disk on fire
5: ok 50
```

Note the `Debug` forms: a string converted into `Box<dyn Error>` prints as a quoted string, and a `ParseIntError` as its struct. That matters because `fn main() -> Result<(), Box<dyn Error>>` reports errors with `Debug` ([section 15](#15-designing-errors-main-exit-codes-and-panics)).

### `io::Error` in detail

`std::io::Error` is the error of every I/O function. It carries an `ErrorKind` (portable categories such as `NotFound`, `PermissionDenied`, `AlreadyExists`, `InvalidData`, `TimedOut`, `UnexpectedEof`), sometimes the raw OS error code, and optionally a wrapped custom error. Note what it does **not** carry: the path. `File::open("x")` failing prints `No such file or directory (os error 2)` without saying which file; adding that context is your job.

```rust
// file: errors/src/bin/io_errors.rs
use std::fs::File;
use std::io::{self, ErrorKind};

fn open_with_path(path: &str) -> io::Result<File> {
    File::open(path).map_err(|e| io::Error::new(e.kind(), format!("{path}: {e}")))
}

fn main() {
    let e = File::open("/no/such/file").unwrap_err();
    println!("Display: {e}");
    println!("Debug:   {e:?}");
    println!("kind {:?}, raw OS error {:?}", e.kind(), e.raw_os_error());

    let e = File::open("/root/secret").unwrap_err();
    println!("{:?}: {e}", e.kind());

    // Creating io::Errors for your own failures
    let custom = io::Error::new(ErrorKind::InvalidData, "header checksum mismatch");
    let other = io::Error::other("something else");      // kind = Other
    println!("{custom} / {:?} / {other} / {:?}", custom.kind(), other.kind());

    // Context with the path
    println!("{}", open_with_path("orders.csv").unwrap_err());

    // Wrapping another error keeps it reachable through get_ref / into_inner
    let wrapped = io::Error::new(ErrorKind::InvalidInput, "x".parse::<u8>().unwrap_err());
    println!("{wrapped} | inner is ParseIntError? {}",
             wrapped.get_ref().is_some_and(|i| i.is::<std::num::ParseIntError>()));
}
```

```console
$ cd errors
$ cargo run -q --bin io_errors
Display: No such file or directory (os error 2)
Debug:   Os { code: 2, kind: NotFound, message: "No such file or directory" }
kind NotFound, raw OS error Some(2)
PermissionDenied: Permission denied (os error 13)
header checksum mismatch / InvalidData / something else / Other
orders.csv: No such file or directory (os error 2)
invalid digit found in string | inner is ParseIntError? true
```

---

## 14. `thiserror` and `anyhow`

Writing `Display`, `Error::source` and `From` by hand for every error enum is repetitive. Two crates by David Tolnay are the de facto standard:

| Crate (version) | For | Gives you |
|---|---|---|
| `thiserror` 2.0.21 | **libraries** and modules whose callers match on errors | `#[derive(Error)]`: generates `Display`, `Error` (with `source`) and `From` from attributes. Nothing of `thiserror` appears in your public API. |
| `anyhow` 1.0.105 | **applications** (binaries, tests, scripts) | `anyhow::Error`: one type that holds any error, plus `.context(...)`, `bail!`, `ensure!`, backtraces and pretty reports |

```toml
# file: errors-crates/Cargo.toml
[package]
name = "errors-crates"
version = "0.1.0"
edition = "2024"

[dependencies]
anyhow = "1.0.105"
thiserror = "2.0.21"
```

### `thiserror`: deriving error enums

```rust
// file: errors-crates/src/bin/thiserror_demo.rs
use std::num::ParseIntError;
use thiserror::Error;

#[derive(Debug, Error)]
pub enum OrderError {
    // #[error] is the Display message; fields are interpolated like format!
    #[error("order {0} not found")]
    NotFound(u64),

    #[error("invalid quantity {qty} for item {sku:?}")]
    InvalidQuantity { sku: String, qty: i64 },

    // A field named `source` (or marked #[source]) becomes Error::source()
    #[error("could not parse order id {input:?}")]
    BadId { input: String, source: ParseIntError },

    // #[from] = #[source] + an impl From<std::io::Error> for OrderError
    #[error("order storage failed")]
    Storage(#[from] std::io::Error),

    // transparent: forward Display and source() to the inner error entirely
    #[error(transparent)]
    Other(#[from] Box<dyn std::error::Error + Send + Sync>),
}

fn parse_id(input: &str) -> Result<u64, OrderError> {
    input.parse().map_err(|source| OrderError::BadId { input: input.to_string(), source })
}

fn load(id: u64) -> Result<String, OrderError> {
    match id {
        1 => Ok("order #1: 3 x pen".into()),
        2 => Err(OrderError::InvalidQuantity { sku: "SKU-9".into(), qty: -2 }),
        3 => {
            let text = std::fs::read_to_string("/no/orders/3.json")?;   // io::Error -> Storage via #[from]
            Ok(text)
        }
        4 => Err(Box::<dyn std::error::Error + Send + Sync>::from("legacy backend timed out"))?,
        _ => Err(OrderError::NotFound(id)),
    }
}

fn main() {
    for input in ["1", "2", "3", "4", "5", "five"] {
        let result = parse_id(input).and_then(load);
        match result {
            Ok(o) => println!("{input}: {o}"),
            Err(e) => {
                let cause = std::error::Error::source(&e).map(|c| c.to_string());
                println!("{input}: {e} | source: {cause:?}");
                if matches!(e, OrderError::NotFound(_)) {
                    println!("   -> callers can match on variants: 404");
                }
            }
        }
    }
}
```

```console
$ cd errors-crates
$ cargo run -q --bin thiserror_demo
1: order #1: 3 x pen
2: invalid quantity -2 for item "SKU-9" | source: None
3: order storage failed | source: Some("No such file or directory (os error 2)")
4: legacy backend timed out | source: None
5: order 5 not found | source: None
   -> callers can match on variants: 404
five: could not parse order id "five" | source: Some("invalid digit found in string")
```

What `thiserror` generates is exactly the hand-written code from [section 13](#13-custom-error-types-and-the-error-trait), so there is no runtime cost and no `thiserror` type in your API: you could replace the derive with hand-written impls later without breaking anyone. More attributes:

- `#[error("{var}")]` can also call methods and format specs: `#[error("limit is {}", .max)]`, `#[error("{0:?}")]`.
- `#[error(transparent)]` on a single-field variant or struct: useful for an opaque public error type that wraps a private enum (`pub struct Error(#[from] ErrorKind);`), so you can change the variants without a breaking change.
- `#[backtrace]` and a field of type `std::backtrace::Backtrace` capture a backtrace on nightly only (it uses the unstable `provide` API); on stable, capture one yourself in a field if you need it.
- Structs work too: `#[derive(Error, Debug)] #[error("…")] pub struct ParseError { … }`.

### `anyhow`: one error type for applications

```rust
// file: errors-crates/src/bin/anyhow_demo.rs
use anyhow::{Context, Result, anyhow, bail, ensure};
use std::fs;

#[derive(Debug)]
struct Config {
    port: u16,
    workers: u32,
}

fn parse_config(text: &str) -> Result<Config> {          // anyhow::Result<T> = Result<T, anyhow::Error>
    let mut port = None;
    let mut workers = 4;
    for (n, line) in text.lines().enumerate() {
        let Some((key, value)) = line.split_once('=') else {
            bail!("line {}: expected key=value, got {line:?}", n + 1);   // return Err(anyhow!(...))
        };
        match key.trim() {
            "port" => port = Some(value.trim().parse::<u16>()
                .with_context(|| format!("line {}: invalid port {:?}", n + 1, value.trim()))?),
            "workers" => workers = value.trim().parse().context("invalid workers")?,
            other => return Err(anyhow!("line {}: unknown key {other:?}", n + 1)),
        }
    }
    let port = port.context("missing key `port`")?;      // context works on Option too
    ensure!(workers > 0, "workers must be at least 1, got {workers}");
    Ok(Config { port, workers })
}

fn load_config(path: &str) -> Result<Config> {
    let text = fs::read_to_string(path).with_context(|| format!("failed to read config {path}"))?;
    let cfg = parse_config(&text).with_context(|| format!("invalid config {path}"))?;
    Ok(cfg)
}

fn main() {
    fs::write("good.conf", "port = 8080\nworkers = 8\n").unwrap();
    fs::write("bad-port.conf", "port = 80800\n").unwrap();
    fs::write("zero.conf", "port = 1\nworkers = 0\n").unwrap();
    for path in ["good.conf", "bad-port.conf", "zero.conf", "missing.conf"] {
        match load_config(path) {
            Ok(cfg) => println!("{path}: port {} with {} workers", cfg.port, cfg.workers),
            Err(e) => {
                println!("--- {path}");
                println!("{{}}:   {e}");          // outermost context only
                println!("{{:#}}:  {e:#}");       // the whole chain on one line
                println!("{{:?}}:\n{e:?}");      // multi-line report (with backtrace if enabled)
                println!("root cause: {}", e.root_cause());
                // Downcast to a concrete error anywhere in the chain
                if let Some(io) = e.downcast_ref::<std::io::Error>() {
                    println!("it was an I/O error of kind {:?}", io.kind());
                }
                for (i, cause) in e.chain().enumerate() {
                    println!("  chain[{i}]: {cause}");
                }
            }
        }
    }
}
```

```console
$ cd errors-crates
$ cargo run -q --bin anyhow_demo
good.conf: port 8080 with 8 workers
--- bad-port.conf
{}:   invalid config bad-port.conf
{:#}:  invalid config bad-port.conf: line 1: invalid port "80800": number too large to fit in target type
{:?}:
invalid config bad-port.conf

Caused by:
    0: line 1: invalid port "80800"
    1: number too large to fit in target type
root cause: number too large to fit in target type
  chain[0]: invalid config bad-port.conf
  chain[1]: line 1: invalid port "80800"
  chain[2]: number too large to fit in target type
--- zero.conf
{}:   invalid config zero.conf
{:#}:  invalid config zero.conf: workers must be at least 1, got 0
{:?}:
invalid config zero.conf

Caused by:
    workers must be at least 1, got 0
root cause: workers must be at least 1, got 0
  chain[0]: invalid config zero.conf
  chain[1]: workers must be at least 1, got 0
--- missing.conf
{}:   failed to read config missing.conf
{:#}:  failed to read config missing.conf: No such file or directory (os error 2)
{:?}:
failed to read config missing.conf

Caused by:
    No such file or directory (os error 2)
root cause: No such file or directory (os error 2)
it was an I/O error of kind NotFound
  chain[0]: failed to read config missing.conf
  chain[1]: No such file or directory (os error 2)
```

How to read this:

- `context` / `with_context` wrap the error in a new layer with a message. They exist for `Result<T, E>` where `E: std::error::Error + Send + Sync + 'static` and for `Option<T>`. Use `with_context(|| format!(...))` when the message needs formatting, so it is only built on failure.
- `{}` prints only the outermost message, `{:#}` joins the chain with `: ` (good for one-line logs), `{:?}` prints the full report with a `Caused by:` list, plus a backtrace when `RUST_BACKTRACE=1` or `RUST_LIB_BACKTRACE=1` is set.
- `downcast_ref::<E>()` finds the original error even under context layers: the typed information is not lost.
- `anyhow::Error` is one pointer wide (8 bytes), so `Result<T, anyhow::Error>` stays small.

### Using both together

The common architecture: library crates (or the domain modules of an application) define precise `thiserror` enums; the binary's `main`, request handlers and CLI commands use `anyhow` to add context and report. `?` converts any `std::error::Error + Send + Sync + 'static` into `anyhow::Error`, so the two meet without glue code:

```rust
// file: errors-crates/src/bin/both.rs
use anyhow::Context;

mod inventory {
    #[derive(Debug, thiserror::Error)]
    pub enum StockError {
        #[error("unknown sku {0:?}")]
        UnknownSku(String),
        #[error("only {available} of {sku:?} left, {wanted} requested")]
        Insufficient { sku: String, available: u32, wanted: u32 },
    }

    pub fn reserve(sku: &str, wanted: u32) -> Result<u32, StockError> {
        let available = match sku {
            "SKU-1" => 10,
            "SKU-2" => 1,
            _ => return Err(StockError::UnknownSku(sku.to_string())),
        };
        if wanted > available {
            return Err(StockError::Insufficient { sku: sku.into(), available, wanted });
        }
        Ok(available - wanted)
    }
}

fn place_order(order_id: u64, lines: &[(&str, u32)]) -> anyhow::Result<()> {
    for (sku, qty) in lines {
        let left = inventory::reserve(sku, *qty)
            .with_context(|| format!("order {order_id}: cannot reserve {qty} x {sku}"))?;
        println!("order {order_id}: reserved {qty} x {sku}, {left} left");
    }
    Ok(())
}

fn main() -> anyhow::Result<()> {
    place_order(1, &[("SKU-1", 3)])?;
    if let Err(e) = place_order(2, &[("SKU-1", 1), ("SKU-2", 5)]) {
        // Typed handling is still possible at the top
        match e.downcast_ref::<inventory::StockError>() {
            Some(inventory::StockError::Insufficient { available, .. }) => {
                println!("{e:#}\n  -> offer the {available} that are left");
            }
            _ => return Err(e),
        }
    }
    place_order(3, &[("SKU-404", 1)])?;     // propagates out of main
    Ok(())
}
```

```console
$ cd errors-crates
$ cargo run -q --bin both; echo "exit code $?"
order 1: reserved 3 x SKU-1, 7 left
order 2: reserved 1 x SKU-1, 9 left
order 2: cannot reserve 5 x SKU-2: only 1 of "SKU-2" left, 5 requested
  -> offer the 1 that are left
Error: order 3: cannot reserve 1 x SKU-404

Caused by:
    unknown sku "SKU-404"
exit code 1
```

When `main` returns `Err(anyhow::Error)`, Rust prints `Error: ` followed by the error's `Debug` form, which for `anyhow` is the full report, and exits with code 1.

---

## 15. Designing errors; `main`, exit codes and panics

### Libraries versus applications

| Question | Library (others call it) | Application (you are at the top) |
|---|---|---|
| Error type | a public enum (or an opaque struct wrapping one) per module or per crate; `thiserror` | `anyhow::Error` (or `Box<dyn Error + Send + Sync>`); add `.context()` at every layer |
| Can callers match on it? | yes: that is the point | rarely needed; `downcast_ref` when it is |
| Future changes | mark enums `#[non_exhaustive]` so new variants are not breaking | free to change |
| Panics | never for bad input; document any in a `# Panics` doc section | only for bugs |
| Messages | lowercase, no trailing period, no cause repeated in `Display` | the final report, formatted for the user |
| Printing/logging | never print; return the error | log or print once, at the top |

More guidelines that pay off:

- **One error enum per *operation family*, not one giant enum per crate.** A `parse_order` function that cannot fail with `Timeout` should not return an enum that has a `Timeout` variant.
- **Include what the caller needs to act**: the key, the line number, the id. Do not include data the caller already has (the argument they passed), except for messages read by humans.
- **Keep error types `Send + Sync + 'static`** (no borrowed data, no `Rc`), so they can be boxed, sent to other threads, and wrapped by `anyhow`.
- **Do not log and return.** Either handle an error (log it and continue) or return it; doing both produces the same error several times in the logs.
- **Make invalid states unrepresentable** so that fewer errors are possible at all: parse input into validated types (`Quantity(NonZeroU32)`, `Email(String)` with a checked constructor) at the edge, then work with them inside.

### `main` returning `Result`

`main` may return any type that implements `std::process::Termination`: `()`, `ExitCode`, `Result<T, E>` where `T: Termination` and `E: Debug`, and `!`. When it returns `Err(e)`, Rust prints `Error: {e:?}` to stderr and exits with code 1. Note **Debug**, not Display:

```rust
// file: errors/src/bin/main_result.rs
use std::error::Error;

fn main() -> Result<(), Box<dyn Error>> {
    let raw = std::env::args().nth(1).unwrap_or_else(|| "12".to_string());
    let n: u8 = raw.parse()?;
    println!("parsed {n}");
    if n > 100 {
        return Err(format!("{n} is more than 100").into());
    }
    Ok(())
}
```

```console
$ cd errors
$ cargo run -q --bin main_result; echo "exit code $?"
parsed 12
exit code 0
$ cargo run -q --bin main_result -- 300; echo "exit code $?"
Error: ParseIntError { kind: PosOverflow }
exit code 1
$ cargo run -q --bin main_result -- 200; echo "exit code $?"
parsed 200
Error: "200 is more than 100"
exit code 1
```

`Error: ParseIntError { kind: PosOverflow }` is fine for a developer, poor for a user. Two fixes: use `anyhow` (its `Debug` is the human-readable report), or keep `main` tiny and print the error yourself.

### `ExitCode` and custom exit statuses

```rust
// file: errors/src/bin/exit_codes.rs
use std::process::ExitCode;

fn run(args: &[String]) -> Result<u32, String> {
    let name = args.first().ok_or("usage: exit_codes NAME")?;
    if name == "bad" {
        return Err(format!("{name:?} is not acceptable"));
    }
    Ok(name.len() as u32)
}

fn main() -> ExitCode {
    let args: Vec<String> = std::env::args().skip(1).collect();
    match run(&args) {
        Ok(len) => {
            println!("name has {len} bytes");
            ExitCode::SUCCESS
        }
        Err(msg) if msg.starts_with("usage") => {
            eprintln!("{msg}");
            ExitCode::from(2)              // conventional "bad usage" status
        }
        Err(msg) => {
            eprintln!("error: {msg}");
            ExitCode::FAILURE              // 1
        }
    }
}
```

```console
$ cd errors
$ cargo run -q --bin exit_codes -- ferris; echo "exit code $?"
name has 6 bytes
exit code 0
$ cargo run -q --bin exit_codes; echo "exit code $?"
usage: exit_codes NAME
exit code 2
$ cargo run -q --bin exit_codes -- bad; echo "exit code $?"
error: "bad" is not acceptable
exit code 1
```

You can also implement `Termination` for your own type to map each error to an exit code in one place:

```rust
// file: errors/src/bin/termination.rs
use std::process::{ExitCode, Termination};

enum Outcome {
    Ok,
    NothingToDo,
    Failed(String),
}

impl Termination for Outcome {
    fn report(self) -> ExitCode {
        match self {
            Outcome::Ok => ExitCode::SUCCESS,
            Outcome::NothingToDo => {
                eprintln!("nothing to do");
                ExitCode::from(3)
            }
            Outcome::Failed(why) => {
                eprintln!("failed: {why}");
                ExitCode::FAILURE
            }
        }
    }
}

fn main() -> Outcome {
    match std::env::args().nth(1).as_deref() {
        None => Outcome::NothingToDo,
        Some("ok") => Outcome::Ok,
        Some(other) => Outcome::Failed(format!("unknown command {other:?}")),
    }
}
```

```console
$ cd errors
$ cargo run -q --bin termination; echo "exit code $?"
nothing to do
exit code 3
$ cargo run -q --bin termination -- launch; echo "exit code $?"
failed: unknown command "launch"
exit code 1
```

### `process::exit` skips destructors

`std::process::exit(code)` ends the process **immediately**: no destructors run for values on the stack, so a `BufWriter` is not flushed and temporary files are not removed. Return an `ExitCode` from `main` instead, which runs all destructors first.

```rust
// file: errors/src/bin/exit_skips_drop.rs
use std::io::{BufWriter, Write};

struct Guard(&'static str);
impl Drop for Guard {
    fn drop(&mut self) {
        println!("drop {}", self.0);
    }
}

fn main() {
    let _g = Guard("cleanup");
    let mut out = BufWriter::new(std::io::stdout());
    writeln!(out, "buffered line that never reaches stdout").unwrap();
    if std::env::args().nth(1).as_deref() == Some("exit") {
        std::process::exit(0);          // neither the Guard nor the BufWriter is dropped
    }
    println!("normal end");
}
```

```console
$ cd errors
$ cargo run -q --bin exit_skips_drop
normal end
buffered line that never reaches stdout
drop cleanup
$ cargo run -q --bin exit_skips_drop -- exit; echo "exit code $?"
exit code 0
```

In the normal run, notice the order: `normal end` is printed directly, then at the end of `main` the locals are dropped in reverse order of declaration: first `out` (which flushes its buffered line), then `_g`.

### Backtraces

Set `RUST_BACKTRACE=1` to get a backtrace with a panic. Debug builds have the symbols needed for file names and line numbers.

```rust
// file: errors/src/bin/backtrace.rs
fn parse_quantity(s: &str) -> u32 {
    s.parse().expect("quantity must be a number")
}

fn load_line(line: &str) -> u32 {
    let (_, qty) = line.split_once(',').unwrap();
    parse_quantity(qty)
}

fn main() {
    println!("{}", load_line("SKU-1,3"));
    println!("{}", load_line("SKU-2,three"));
}
```

```console
$ cd errors
$ RUST_BACKTRACE=1 cargo run -q --bin backtrace
3

thread 'main' (<any>) panicked at src/bin/backtrace.rs:3:15:
quantity must be a number: ParseIntError { kind: InvalidDigit }
stack backtrace:
   0: __rustc::rust_begin_unwind
             at /rustc/<any>/library/std/src/panicking.rs:676:5
   1: core::panicking::panic_fmt
             at /rustc/<any>/library/core/src/panicking.rs:80:14
   2: core::result::unwrap_failed
             at /rustc/<any>/library/core/src/result.rs:1870:5
   3: <core::result::Result<u32, core::num::error::ParseIntError>>::expect
             at <any>/library/core/src/result.rs:1184:23
   4: backtrace::parse_quantity
             at ./src/bin/backtrace.rs:3:15
   5: backtrace::load_line
             at ./src/bin/backtrace.rs:8:5
   6: backtrace::main
             at ./src/bin/backtrace.rs:13:20
   7: <fn() as core::ops::function::FnOnce<()>>::call_once
             at <any>/library/core/src/ops/function.rs:250:5
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
```

Read a backtrace from the top and look for the **first frame in your own code** (here frame 4, `backtrace::parse_quantity` at `src/bin/backtrace.rs:3`); the frames above it are the standard library's panic machinery. `RUST_BACKTRACE=full` shows every frame including addresses. You can also capture a backtrace yourself with `std::backtrace::Backtrace::capture()` (honours the environment variables) or `force_capture()` (always), for example to store it in an error type. [Guide 04](04-cargo-tooling-testing.md) covers debugging with `rust-gdb`.

---

## 16. Smart pointers

A **smart pointer** is a type that acts like a reference (it implements `Deref`) but also **owns** what it points to and adds some behavior: heap allocation, reference counting, clone-on-write. `Vec` and `String` are smart pointers too, in this sense.

| Type | Owners | Thread-safe | Mutation through it | Use for |
|---|---|---|---|---|
| `Box<T>` | one | if `T` is | yes (`&mut`) | heap allocation, recursive types, trait objects, large values |
| `Rc<T>` | many (counted) | no | no: shared `&T` only | shared ownership in one thread: graphs, caches, shared config |
| `Arc<T>` | many (atomic count) | yes | no: shared `&T` only | shared ownership across threads |
| `Weak<T>` | none (observer) | like its `Rc`/`Arc` | via `upgrade()` | back-references, caches, breaking cycles |
| `Cow<'a, B>` | borrowed *or* owned | if `B` is | clones on first write | avoid allocating when nothing changes |

Mutation through shared pointers needs **interior mutability** (`RefCell`, `Mutex`…), covered in [section 17](#17-interior-mutability).

```toml
# file: pointers/Cargo.toml
[package]
name = "pointers"
version = "0.1.0"
edition = "2024"
```

### `Box<T>`

`Box::new(value)` moves the value to the heap; the `Box` itself is one pointer on the stack. When the `Box` is dropped, the value is dropped and the memory freed. Use it for three things: values whose size is not known at compile time (trait objects, slices), recursive types, and large values that you want to move cheaply.

```rust
// file: pointers/src/bin/boxes.rs
use std::fmt::Display;

// 1. Recursive types: without Box, Expr would contain itself and have infinite size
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
        Expr::Add(a, b) => eval(a) + eval(b),       // &Box<Expr> auto-derefs to &Expr
        Expr::Mul(a, b) => eval(a) * eval(b),
        Expr::Neg(a) => -eval(a),
    }
}

// 2. Trait objects: a Vec of different types behind one interface
trait Shape {
    fn area(&self) -> f64;
    fn name(&self) -> String;
}
struct Circle(f64);
struct Square(f64);
impl Shape for Circle {
    fn area(&self) -> f64 { std::f64::consts::PI * self.0 * self.0 }
    fn name(&self) -> String { format!("circle r={}", self.0) }
}
impl Shape for Square {
    fn area(&self) -> f64 { self.0 * self.0 }
    fn name(&self) -> String { format!("square s={}", self.0) }
}

// Returning "some Display" chosen at runtime needs a Box too
fn describe(n: i32) -> Box<dyn Display> {
    if n < 0 { Box::new("negative") } else { Box::new(n) }
}

fn main() {
    let b = Box::new(5);
    println!("{} {}", *b + 1, b);          // deref explicitly, or let Display see through it

    // (1 + 2) * -4
    let e = Expr::Mul(
        Box::new(Expr::Add(Box::new(Expr::Num(1.0)), Box::new(Expr::Num(2.0)))),
        Box::new(Expr::Neg(Box::new(Expr::Num(4.0)))),
    );
    println!("{} = {e:?}", eval(&e));

    let shapes: Vec<Box<dyn Shape>> = vec![Box::new(Circle(1.0)), Box::new(Square(2.0))];
    for s in &shapes {
        println!("{:<12} area {:.2}", s.name(), s.area());
    }
    println!("{} {}", describe(-3), describe(7));

    // 3. Large values: moving a Box moves 8 bytes, not the whole array
    let big: Box<[u8; 1 << 20]> = vec![0u8; 1 << 20].into_boxed_slice().try_into().unwrap();
    let moved = big;                        // cheap move
    println!("{} bytes on the heap, Box is {} bytes", moved.len(), size_of_val(&moved));

    // Sizes: a Box of a sized type is one pointer; of a slice or trait object, two
    println!("Box<i32> {} | Box<[u8]> {} | Box<dyn Shape> {}",
             size_of::<Box<i32>>(), size_of::<Box<[u8]>>(), size_of::<Box<dyn Shape>>());

    // Box::leak: give up ownership and get a &'static (for data that lives forever)
    let config: &'static str = Box::leak(String::from("loaded once").into_boxed_str());
    println!("{config}");

    // Moving out of a Box with *
    let inner: String = *Box::new(String::from("unboxed"));
    println!("{inner}");
}
```

```console
$ cd pointers
$ cargo run -q --bin boxes
6 5
-12 = Mul(Add(Num(1.0), Num(2.0)), Neg(Num(4.0)))
circle r=1   area 3.14
square s=2   area 4.00
negative 7
1048576 bytes on the heap, Box is 8 bytes
Box<i32> 8 | Box<[u8]> 16 | Box<dyn Shape> 16
loaded once
unboxed
```

> `Box::new([0u8; 1 << 20])` may build the array on the **stack** first and then copy it, which can overflow the stack for big arrays in debug builds. Creating it through a `Vec` (as above) allocates directly on the heap.

### A singly linked stack with `Option<Box<T>>`

The classic exercise in ownership: each node owns the next one.

```rust
// file: pointers/src/bin/stack.rs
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

// The default (recursive) drop would recurse once per node and can overflow
// the stack for very long lists; an iterative Drop avoids that.
impl<T> Drop for Stack<T> {
    fn drop(&mut self) {
        let mut cur = self.head.take();
        while let Some(mut node) = cur {
            cur = node.next.take();
        }
    }
}

fn main() {
    let mut s = Stack::new();
    for x in 1..=3 {
        s.push(x);
    }
    println!("peek {:?} all {:?}", s.peek(), s.iter().collect::<Vec<_>>());
    println!("{:?} {:?} len={}", s.pop(), s.pop(), s.len);

    let mut long = Stack::new();
    for x in 0..1_000_000 {
        long.push(x);
    }
    println!("built a stack of {} nodes", long.len);
}   // dropped iteratively: no stack overflow
```

```console
$ cd pointers
$ cargo run -q --bin stack
peek Some(3) all [3, 2, 1]
Some(3) Some(2) len=1
built a stack of 1000000 nodes
```

### `Deref` and deref coercion

Implementing `Deref` makes `*x` work and, more importantly, enables **deref coercion**: when you pass `&X` where `&Target` is expected, the compiler inserts the `deref` calls. Method calls also look through `Deref`, so the methods of the target are available on the wrapper.

```rust
// file: pointers/src/bin/deref.rs
use std::ops::{Deref, DerefMut};

// A Vec that is never empty: a "newtype" with Deref to the slice
struct NonEmpty<T>(Vec<T>);

impl<T> NonEmpty<T> {
    fn new(first: T) -> Self {
        NonEmpty(vec![first])
    }
    fn push(&mut self, x: T) {
        self.0.push(x);
    }
    fn first(&self) -> &T {           // no Option needed: never empty
        &self.0[0]
    }
}

impl<T> Deref for NonEmpty<T> {
    type Target = [T];               // expose the slice, not the Vec (no pop() to break the rule)
    fn deref(&self) -> &[T] {
        &self.0
    }
}

impl<T> DerefMut for NonEmpty<T> {
    fn deref_mut(&mut self) -> &mut [T] {
        &mut self.0
    }
}

fn total(xs: &[u32]) -> u32 {
    xs.iter().sum()
}

fn greet(name: &str) {
    println!("hello {name}");
}

fn main() {
    let mut n = NonEmpty::new(3);
    n.push(1);
    n.push(2);
    println!("len {} first {} total {}", n.len(), n.first(), total(&n)); // &NonEmpty -> &[u32]
    n.sort();                                                          // via DerefMut
    println!("{:?} contains 2? {}", &*n, n.contains(&2));

    // The coercion chain: &Box<String> -> &String -> &str
    let boxed = Box::new(String::from("Ferris"));
    greet(&boxed);
}
```

```console
$ cd pointers
$ cargo run -q --bin deref
len 3 first 3 total 6
[1, 2, 3] contains 2? true
hello Ferris
```

`NonEmpty::first` shadows the slice method `first` (which returns `Option<&T>`): inherent methods win over methods found through `Deref`. Implement `Deref` only for pointer-like or "transparent wrapper" types; using it to imitate inheritance makes APIs confusing.

### `Drop` and the order of destruction

`Drop::drop` runs when a value goes out of scope. That is how `Vec` frees its buffer, `File` closes its descriptor and `MutexGuard` unlocks. The rules for the order are fixed:

- local variables are dropped in **reverse** order of declaration;
- struct fields, tuple elements and `Vec`/array elements in **declaration / index order**;
- a value that was moved away is not dropped by the original owner;
- temporaries at the end of the statement that created them (with some extensions).

```rust
// file: pointers/src/bin/drop_order.rs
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

fn consume(n: Noisy) {
    println!("  consume got {}", n.0);
}   // n dropped here, at the end of consume

fn main() {
    println!("locals:");
    {
        let _a = Noisy("a");
        let _b = Noisy("b");
        let _c = Noisy("c");
    }

    println!("fields and vectors:");
    {
        let _p = Pair { _first: Noisy("field 1"), _second: Noisy("field 2") };
        let _v = vec![Noisy("v[0]"), Noisy("v[1]")];
    }

    println!("moves:");
    {
        let m = Noisy("moved");
        consume(m);
        println!("  back in main");
    }

    println!("early drop with drop():");
    {
        let x = Noisy("x");
        let _y = Noisy("y");
        drop(x);                   // std::mem::drop: takes ownership, so x is dropped now
        println!("  after drop(x)");
    }

    println!("`let _ =` drops immediately, `let _name =` does not:");
    {
        let _ = Noisy("underscore");
        let _kept = Noisy("named");
        println!("  end of block");
    }

    println!("mem::forget: never dropped (a leak, but safe):");
    std::mem::forget(Noisy("forgotten"));
    println!("end of main");
}
```

```console
$ cd pointers
$ cargo run -q --bin drop_order
locals:
  drop c
  drop b
  drop a
fields and vectors:
  drop v[0]
  drop v[1]
  drop field 1
  drop field 2
moves:
  consume got moved
  drop moved
  back in main
early drop with drop():
  drop x
  after drop(x)
  drop y
`let _ =` drops immediately, `let _name =` does not:
  drop underscore
  end of block
  drop named
mem::forget: never dropped (a leak, but safe):
end of main
```

In the second block, `_v` is dropped before `_p` because it was declared later; inside each, the order is field order and index order.

The `let _ = expr;` line is a well-known trap: `_` is not a variable, so nothing holds the value and it is dropped at once. With a lock guard (`let _ = mutex.lock();`) that means the lock is released immediately. Use `let _guard = …` to keep it.

You cannot call `drop` as a method yourself, because the compiler would drop the value again at the end of scope:

```rust
// file: oops/src/main.rs
// ❌ does not compile: explicit destructor calls are not allowed
struct Noisy;
impl Drop for Noisy {
    fn drop(&mut self) {}
}

fn main() {
    let n = Noisy;
    n.drop();
}
```

```console
$ cd oops
$ cargo build -q
error[E0040]: explicit use of destructor method
  --> src/main.rs:10:7
   |
10 |     n.drop();
   |       ^^^^ explicit destructor calls not allowed
   |
help: consider using `drop` function
   |
10 -     n.drop();
10 +     drop(n);
   |

For more information about this error, try `rustc --explain E0040`.
error: could not compile `oops` (bin "oops") due to 1 previous error
```

Two more rules about `Drop`: a type that implements `Drop` cannot be `Copy`, and you cannot move a field out of it (`let f = value.field;` fails with E0509), because `drop` needs the whole value. Use `std::mem::take` or `Option::take` to move a field out and leave something behind. And never panic inside `drop`: a panic while another panic is unwinding aborts the process.

### `Rc<T>`: shared ownership

`Rc<T>` (reference counted) puts the value on the heap next to two counters: **strong** (owners) and **weak** (observers). `Rc::clone(&rc)` copies the pointer and increments the strong count; it does not clone the value. When the last strong `Rc` is dropped, the value is dropped. `Rc` gives only shared (`&T`) access.

```rust
// file: pointers/src/bin/rc.rs
use std::rc::Rc;

#[derive(Debug)]
struct Texture {
    name: String,
}

impl Drop for Texture {
    fn drop(&mut self) {
        println!("  texture {} freed", self.name);
    }
}

struct Sprite {
    texture: Rc<Texture>,
}

fn main() {
    let tex = Rc::new(Texture { name: "grass".into() });
    println!("count = {}", Rc::strong_count(&tex));

    let a = Sprite { texture: Rc::clone(&tex) };   // Rc::clone(&x) is the idiom: clearly cheap
    let b = Sprite { texture: tex.clone() };       // same thing
    println!("count = {} same allocation? {}", Rc::strong_count(&tex), Rc::ptr_eq(&a.texture, &b.texture));

    drop(a);
    println!("count = {}", Rc::strong_count(&tex));
    drop(tex);
    println!("count = {} (only b is left), name = {}", Rc::strong_count(&b.texture), b.texture.name);
    drop(b);
    println!("after the last owner");

    // make_mut: clone-on-write. Mutates in place if this is the only owner,
    // otherwise clones the value first so the other owners are not affected.
    let mut v1 = Rc::new(vec![1, 2, 3]);
    let v2 = Rc::clone(&v1);
    Rc::make_mut(&mut v1).push(4);                 // shared -> clones
    println!("v1 {v1:?} v2 {v2:?} counts {} {}", Rc::strong_count(&v1), Rc::strong_count(&v2));
    Rc::make_mut(&mut v1).push(5);                 // unique now -> no clone
    println!("v1 {v1:?}");

    // Getting the value back out
    let only = Rc::new(String::from("mine"));
    println!("{:?}", Rc::try_unwrap(only));       // Ok: we were the only owner
    let shared = Rc::new(String::from("ours"));
    let _other = Rc::clone(&shared);
    println!("{:?}", Rc::try_unwrap(shared));     // Err(rc): still shared

    // Rc<str> / Rc<[T]>: shared immutable text without the extra String indirection
    let name: Rc<str> = Rc::from("shared name");
    let copies: Vec<Rc<str>> = (0..3).map(|_| Rc::clone(&name)).collect();
    println!("{} owners of {:?}", Rc::strong_count(&name), copies[0]);
}
```

```console
$ cd pointers
$ cargo run -q --bin rc
count = 1
count = 3 same allocation? true
count = 2
count = 1 (only b is left), name = grass
  texture grass freed
after the last owner
v1 [1, 2, 3, 4] v2 [1, 2, 3] counts 1 1
v1 [1, 2, 3, 4, 5]
Ok("mine")
Err("ours")
4 owners of "shared name"
```

`Rc` is not `Send`: the counter is a plain integer, so two threads updating it could corrupt it. The compiler rejects sending an `Rc` to another thread; use `Arc` there.

### `Weak<T>` and a tree with parent pointers

If two `Rc`s point at each other, neither count ever reaches zero, and both values leak. Trees with parent links are the typical case: children own their parent and the parent owns its children. The fix is to make one direction **weak**: `Weak<T>` does not keep the value alive; `upgrade()` returns `Some(Rc<T>)` if the value still exists and `None` otherwise.

```rust
// file: pointers/src/bin/tree.rs
use std::cell::RefCell;
use std::rc::{Rc, Weak};

#[derive(Debug)]
struct Node {
    name: String,
    parent: RefCell<Weak<Node>>,          // child -> parent: weak, does not own
    children: RefCell<Vec<Rc<Node>>>,     // parent -> child: strong, owns
}

impl Node {
    fn new(name: &str) -> Rc<Node> {
        Rc::new(Node {
            name: name.to_string(),
            parent: RefCell::new(Weak::new()),   // a Weak that points to nothing
            children: RefCell::new(Vec::new()),
        })
    }

    fn add_child(parent: &Rc<Node>, child: Rc<Node>) {
        *child.parent.borrow_mut() = Rc::downgrade(parent);
        parent.children.borrow_mut().push(child);
    }

    // Walk up through the weak links
    fn path(&self) -> String {
        match self.parent.borrow().upgrade() {
            Some(p) => format!("{}/{}", p.path(), self.name),
            None => self.name.clone(),
        }
    }

    fn print(&self, depth: usize) {
        println!("{}{}", "  ".repeat(depth), self.name);
        for c in self.children.borrow().iter() {
            c.print(depth + 1);
        }
    }
}

impl Drop for Node {
    fn drop(&mut self) {
        println!("drop {}", self.name);
    }
}

fn main() {
    let leaf_handle;
    {
        let root = Node::new("root");
        let src = Node::new("src");
        let main_rs = Node::new("main.rs");
        Node::add_child(&root, Rc::clone(&src));
        Node::add_child(&src, Rc::clone(&main_rs));
        Node::add_child(&root, Node::new("Cargo.toml"));

        root.print(0);
        println!("path: {}", main_rs.path());
        println!("root: strong {} weak {}", Rc::strong_count(&root), Rc::weak_count(&root));
        println!("src:  strong {} weak {}", Rc::strong_count(&src), Rc::weak_count(&src));

        leaf_handle = Rc::downgrade(&main_rs);       // keep only a weak handle outside
        println!("leaf alive? {}", leaf_handle.upgrade().is_some());
        println!("-- leaving the scope");
    }
    // root dropped -> its children -> their children: no leak, despite the parent links
    println!("leaf alive? {}", leaf_handle.upgrade().is_some());
}
```

```console
$ cd pointers
$ cargo run -q --bin tree
root
  src
    main.rs
  Cargo.toml
path: root/src/main.rs
root: strong 1 weak 2
src:  strong 2 weak 1
leaf alive? true
-- leaving the scope
drop root
drop src
drop main.rs
drop Cargo.toml
leaf alive? false
```

Follow the drop order. Locals are dropped in reverse order: first `main_rs`, then `src`; each of those only decrements a strong count from 2 to 1, because the tree still owns them. Then `root` goes from 1 to 0 and is dropped; dropping its `children` vector drops `src` (now 0), which drops `main.rs`, and then `Cargo.toml`. The weak parent links never kept anything alive, so nothing leaks, and the outside `Weak` handle now upgrades to `None`.

To see the leak that `Weak` prevents, make the parent link strong:

```rust
// file: pointers/src/bin/cycle_leak.rs
use std::cell::RefCell;
use std::rc::Rc;

struct Node {
    name: &'static str,
    next: RefCell<Option<Rc<Node>>>,
}

impl Drop for Node {
    fn drop(&mut self) {
        println!("drop {}", self.name);
    }
}

fn main() {
    {
        let a = Rc::new(Node { name: "a", next: RefCell::new(None) });
        let b = Rc::new(Node { name: "b", next: RefCell::new(Some(Rc::clone(&a))) });
        *a.next.borrow_mut() = Some(Rc::clone(&b));       // a -> b -> a: a cycle
        println!("a strong = {}, b strong = {}", Rc::strong_count(&a), Rc::strong_count(&b));
    }
    println!("end of scope: no drop messages above means a and b leaked");

    // Breaking the cycle by hand before the scope ends also works
    {
        let a = Rc::new(Node { name: "c", next: RefCell::new(None) });
        let b = Rc::new(Node { name: "d", next: RefCell::new(Some(Rc::clone(&a))) });
        *a.next.borrow_mut() = Some(Rc::clone(&b));
        a.next.borrow_mut().take();                       // cut a -> b
    }
}
```

```console
$ cd pointers
$ cargo run -q --bin cycle_leak
a strong = 2, b strong = 2
end of scope: no drop messages above means a and b leaked
drop d
drop c
```

Leaking memory is *safe* in Rust (no undefined behavior), so the compiler does not prevent cycles. Avoid them by design: ownership should form a tree (or a DAG), and every "back" or "sideways" reference should be `Weak`, an index into a `Vec` (an "arena"), or an ID looked up in a map. For graphs with many cycles, an arena with indices is usually the simplest and fastest design.

### `Arc<T>`: shared ownership across threads

`Arc<T>` (atomically reference counted) is `Rc<T>` with an atomic counter, so it is `Send` and `Sync` when `T` is `Send + Sync`. The API is the same (`Arc::clone`, `strong_count`, `make_mut`, `try_unwrap`, `downgrade` to `sync::Weak`). Atomic operations cost a little more, which is the only reason `Rc` exists.

```rust
// file: pointers/src/bin/arc.rs
use std::sync::Arc;
use std::thread;

fn main() {
    let prices: Arc<Vec<u32>> = Arc::new(vec![450, 1200, 99]);
    let mut handles = Vec::new();
    for worker in 0..3 {
        let prices = Arc::clone(&prices);            // each thread gets its own owner
        handles.push(thread::spawn(move || {
            let p = prices[worker];
            (worker, p, Arc::strong_count(&prices) > 1)
        }));
    }
    let mut results: Vec<_> = handles.into_iter().map(|h| h.join().unwrap()).collect();
    results.sort();
    println!("{results:?}");
    println!("back to one owner: {}", Arc::strong_count(&prices));
}
```

```console
$ cd pointers
$ cargo run -q --bin arc
[(0, 450, true), (1, 1200, true), (2, 99, true)]
back to one owner: 1
```

To *mutate* shared data across threads, combine `Arc` with `Mutex`, `RwLock` or atomics: `Arc<Mutex<T>>`. That is the subject of [guide 05](05-concurrency-and-async.md).

### `Cow<'a, B>`: clone on write

`Cow` (from `std::borrow`) is an enum: `Borrowed(&'a B)` or `Owned(<B as ToOwned>::Owned)`. For text, `Cow<'a, str>` is either a `&str` or a `String`. Return it from functions that *usually* return their input unchanged and only sometimes need to allocate.

```rust
// file: pointers/src/bin/cow.rs
use std::borrow::Cow;

// Allocates only when the input actually needs changing
fn normalize_sku(input: &str) -> Cow<'_, str> {
    let trimmed = input.trim();
    if trimmed.chars().all(|c| c.is_ascii_uppercase() || c.is_ascii_digit() || c == '-') {
        Cow::Borrowed(trimmed)
    } else {
        Cow::Owned(trimmed.to_ascii_uppercase().replace(' ', "-"))
    }
}

fn escape_html(s: &str) -> Cow<'_, str> {
    if !s.contains(['<', '>', '&']) {
        return Cow::Borrowed(s);
    }
    let mut out = String::with_capacity(s.len() + 8);
    for c in s.chars() {
        match c {
            '<' => out.push_str("&lt;"),
            '>' => out.push_str("&gt;"),
            '&' => out.push_str("&amp;"),
            c => out.push(c),
        }
    }
    Cow::Owned(out)
}

// Cow in a struct: borrowed from a static table or built at runtime
struct Label {
    text: Cow<'static, str>,
}

fn main() {
    for s in ["SKU-001", " sku 42 ", "AB-7"] {
        let n = normalize_sku(s);
        let kind = match &n {
            Cow::Borrowed(_) => "borrowed",
            Cow::Owned(_) => "owned",
        };
        println!("{s:?} -> {n:?} ({kind})");
    }
    println!("{} | {}", escape_html("plain"), escape_html("a < b & c"));

    // Cow derefs to &str, so it can be used like one
    let c = normalize_sku("x-1");
    println!("len {} upper? {}", c.len(), c.starts_with('X'));

    // to_mut: get &mut String, cloning first if borrowed
    let mut greeting: Cow<str> = Cow::Borrowed("hello");
    greeting.to_mut().push_str(", world");
    println!("{greeting} owned? {}", matches!(greeting, Cow::Owned(_)));
    let s: String = greeting.into_owned();          // no copy if already owned
    println!("{s}");

    let labels = [Label { text: Cow::Borrowed("static") }, Label { text: Cow::Owned(format!("order #{}", 7)) }];
    for l in &labels {
        println!("{}", l.text);
    }

    // The standard library returns Cow too: from_utf8_lossy borrows when valid
    let valid = String::from_utf8_lossy(b"ok");
    let invalid = String::from_utf8_lossy(b"o\xffk");
    println!("{} {}", matches!(valid, Cow::Borrowed(_)), matches!(invalid, Cow::Owned(_)));

    // Cow<[T]> works the same for slices / Vec
    let base = [1, 2, 3];
    let mut nums: Cow<[i32]> = Cow::Borrowed(&base);
    nums.to_mut().push(4);
    println!("{nums:?} base unchanged {base:?}");
}
```

```console
$ cd pointers
$ cargo run -q --bin cow
"SKU-001" -> "SKU-001" (borrowed)
" sku 42 " -> "SKU-42" (owned)
"AB-7" -> "AB-7" (borrowed)
plain | a &lt; b &amp; c
len 3 upper? true
hello, world owned? true
hello, world
static
order #7
true true
[1, 2, 3, 4] base unchanged [1, 2, 3]
```

---

## 17. Interior mutability

Rust's borrowing rule is "many `&T` **or** one `&mut T`". It is checked at compile time and covers most code. Sometimes you need to mutate something that is reachable only through a shared reference: a cache inside an object with a `&self` API, a counter shared by several `Rc` owners, a value that is initialized lazily. **Interior mutability** types allow that, by moving the check to runtime or by restricting what you can do.

| Type | Thread-safe | How it stays sound | Access |
|---|---|---|---|
| `Cell<T>` | no | never hands out references: you copy or swap whole values | `get` (for `Copy`), `set`, `replace`, `take` |
| `RefCell<T>` | no | counts borrows at runtime; **panics** on a conflict | `borrow()`, `borrow_mut()` return guards |
| `OnceCell<T>` | no | can be written once | `get`, `set`, `get_or_init` |
| `LazyCell<T, F>` | no | runs `F` on first access | deref |
| `OnceLock<T>` / `LazyLock<T, F>` | yes | as above, with synchronization | as above |
| `Mutex<T>` / `RwLock<T>` | yes | blocks other threads | `lock()`, `read()`, `write()` guards |
| `AtomicUsize`, `AtomicBool`, … | yes | hardware atomic instructions | `load`, `store`, `fetch_add`, … |

`Mutex`, `RwLock` and atomics are covered in [guide 05](05-concurrency-and-async.md). All of these are built on `UnsafeCell<T>`, the one primitive that tells the compiler "this memory may change behind a shared reference"; [guide 06](06-unsafe-ffi-macros.md) shows it.

### `Cell<T>`

`Cell` is the cheapest: no runtime bookkeeping at all. It never gives out a reference to its content, so there is nothing to check. You `get` a copy (only for `Copy` types), `set` a new value, or `replace`/`take` the value out.

```rust
// file: pointers/src/bin/cell.rs
use std::cell::Cell;

struct Request {
    path: String,
    reads: Cell<u32>,                 // statistics updated through &self
}

impl Request {
    fn path(&self) -> &str {
        self.reads.set(self.reads.get() + 1);
        &self.path
    }
}

fn main() {
    let r = Request { path: "/orders".into(), reads: Cell::new(0) };
    let (a, b) = (r.path(), r.path());              // two shared borrows at once: fine
    println!("{a} {b} read {} times", r.reads.get());

    // Non-Copy content: use replace / take instead of get
    let names: Cell<Vec<String>> = Cell::new(vec!["ann".into()]);
    let mut v = names.take();                       // leaves Vec::default() inside
    v.push("bob".into());
    names.set(v);
    println!("{:?}", names.into_inner());

    // Cell::update (get + set in one call)
    let c = Cell::new(10);
    c.update(|x| x * 2);
    let old = c.replace(1);
    println!("old {old} now {}", c.get());

    // Cell<T> has no overhead: same size as T
    println!("{} {}", size_of::<Cell<u32>>(), size_of::<u32>());
}
```

```console
$ cd pointers
$ cargo run -q --bin cell
/orders /orders read 2 times
["ann", "bob"]
old 20 now 1
4 4
```

### `RefCell<T>`: borrow checking at runtime

`RefCell` keeps a borrow counter. `borrow()` returns a `Ref<T>` guard (shared), `borrow_mut()` a `RefMut<T>` guard (exclusive); the counter is updated when the guards are created and dropped. The same rules as at compile time apply (many readers or one writer), but a violation is a **panic** instead of a compile error.

```rust
// file: pointers/src/bin/refcell.rs
use std::cell::RefCell;
use std::collections::HashMap;

// Memoization behind a &self API
struct PriceList {
    cache: RefCell<HashMap<String, u64>>,
    lookups: RefCell<u32>,
}

impl PriceList {
    fn price(&self, sku: &str) -> u64 {
        *self.lookups.borrow_mut() += 1;
        if let Some(&p) = self.cache.borrow().get(sku) {
            return p;                                  // the Ref guard ends with this statement
        }
        let p = sku.bytes().map(u64::from).sum::<u64>() * 10;   // pretend this is expensive
        self.cache.borrow_mut().insert(sku.to_string(), p);
        p
    }
}

fn main() {
    let list = PriceList { cache: RefCell::new(HashMap::new()), lookups: RefCell::new(0) };
    println!("{} {} {}", list.price("SKU-1"), list.price("SKU-1"), list.price("SKU-2"));
    println!("{} lookups, {} cached", list.lookups.borrow(), list.cache.borrow().len());

    // try_borrow / try_borrow_mut report conflicts instead of panicking
    let cell = RefCell::new(vec![1]);
    {
        let reader = cell.borrow();
        println!("while reading: try_borrow_mut is_err = {}", cell.try_borrow_mut().is_err());
        println!("two readers are fine: {:?} {:?}", reader, cell.borrow());
    }
    cell.borrow_mut().push(2);
    println!("{:?}", cell.borrow());

    // Ref::map narrows a guard to a part of the value
    let pair = RefCell::new((String::from("left"), 2));
    let left = std::cell::Ref::map(pair.borrow(), |p| &p.0);
    println!("{}", *left);
}
```

```console
$ cd pointers
$ cargo run -q --bin refcell
3370 3370 3380
3 lookups, 2 cached
while reading: try_borrow_mut is_err = true
two readers are fine: [1] [1]
[1, 2]
left
```

### A runtime borrow panic

The danger with `RefCell` is a guard that lives longer than you think. Here a shared guard is still alive in a variable when another part of the code asks for a mutable borrow:

```rust
// file: pointers/src/bin/refcell_panic.rs
use std::cell::RefCell;

struct Cart {
    items: RefCell<Vec<String>>,
}

impl Cart {
    fn add(&self, item: &str) {
        self.items.borrow_mut().push(item.to_string());
    }
}

fn main() {
    let cart = Cart { items: RefCell::new(vec!["pen".into()]) };
    let items = cart.items.borrow();            // a Ref guard, alive until the end of main
    for item in items.iter() {
        println!("in cart: {item}");
        if item == "pen" {
            cart.add("ink");                    // borrow_mut while `items` is borrowed: panic
        }
    }
}
```

```console
$ cd pointers
$ cargo run -q --bin refcell_panic; echo "exit code $?"
in cart: pen

thread 'main' (<any>) panicked at src/bin/refcell_panic.rs:10:20:
RefCell already borrowed
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
exit code 101
```

The compiler cannot see this conflict, because both borrows go through `&self`. Fixes: keep guards in the smallest possible scope (`{ let items = cart.items.borrow(); … }`), collect what you need and drop the guard before mutating (`let to_add: Vec<_> = …; drop(items);`), or use `try_borrow_mut` where a conflict is possible. If you find yourself fighting `RefCell` panics often, the design probably wants plain `&mut` access, or message passing.

### `Rc<RefCell<T>>`: shared and mutable

`Rc` gives several owners, `RefCell` gives mutation. Together they model shared mutable state in single-threaded code: observers, GUI widgets, graph nodes, a shared ledger.

```rust
// file: pointers/src/bin/rc_refcell.rs
use std::cell::RefCell;
use std::rc::Rc;

#[derive(Debug, Default)]
struct Ledger {
    entries: Vec<(String, i64)>,
}

impl Ledger {
    fn balance(&self) -> i64 {
        self.entries.iter().map(|(_, amount)| amount).sum()
    }
}

struct Shop {
    name: &'static str,
    ledger: Rc<RefCell<Ledger>>,           // shared with other components
}

impl Shop {
    fn sell(&self, what: &str, cents: i64) {
        self.ledger.borrow_mut().entries.push((format!("{}: {what}", self.name), cents));
    }
}

fn main() {
    let ledger = Rc::new(RefCell::new(Ledger::default()));
    let web = Shop { name: "web", ledger: Rc::clone(&ledger) };
    let store = Shop { name: "store", ledger: Rc::clone(&ledger) };

    web.sell("pen", 450);
    store.sell("ink", 1200);
    web.sell("refund", -450);

    let l = ledger.borrow();
    for (what, cents) in &l.entries {
        println!("{what:<14} {cents:>6}");
    }
    println!("balance {} with {} owners", l.balance(), Rc::strong_count(&ledger));
}
```

```console
$ cd pointers
$ cargo run -q --bin rc_refcell
web: pen          450
store: ink       1200
web: refund      -450
balance 1200 with 3 owners
```

The multi-threaded equivalent is `Arc<Mutex<T>>` (or `Arc<RwLock<T>>`).

### One-time and lazy initialization

Four types cover "compute this once":

| | Single thread | Thread-safe |
|---|---|---|
| set explicitly once, read many times | `std::cell::OnceCell<T>` | `std::sync::OnceLock<T>` |
| computed by a closure on first access | `std::cell::LazyCell<T, F>` | `std::sync::LazyLock<T, F>` |

`OnceLock` and `LazyLock` (stable since Rust 1.70 and 1.80) replace the old `lazy_static!` macro and the `once_cell` crate.

```rust
// file: pointers/src/bin/lazy.rs
use std::cell::{LazyCell, OnceCell};
use std::collections::HashMap;
use std::sync::{LazyLock, OnceLock};

// A global table built on first use, thread-safe
static TAX_RATES: LazyLock<HashMap<&'static str, u32>> = LazyLock::new(|| {
    println!("  (building tax table)");
    HashMap::from([("IT", 22), ("DE", 19), ("FR", 20)])
});

// A global value set once at startup (for example from configuration)
static INSTANCE_NAME: OnceLock<String> = OnceLock::new();

fn instance_name() -> &'static str {
    INSTANCE_NAME.get_or_init(|| "default-instance".to_string())
}

// OnceCell inside a struct: a field computed lazily through &self
struct Report {
    lines: Vec<u64>,
    total: OnceCell<u64>,
}

impl Report {
    fn total(&self) -> u64 {
        *self.total.get_or_init(|| {
            println!("  (summing {} lines)", self.lines.len());
            self.lines.iter().sum()
        })
    }
}

fn main() {
    println!("before first use");
    println!("IT {:?}", TAX_RATES.get("IT"));
    println!("DE {:?}", TAX_RATES.get("DE"));     // no rebuild

    println!("set: {:?}", INSTANCE_NAME.set("orders-eu-1".to_string()));
    println!("set again: {:?}", INSTANCE_NAME.set("other".to_string()));   // Err: already set
    println!("{}", instance_name());

    let r = Report { lines: vec![450, 1200, 99], total: OnceCell::new() };
    println!("{} {}", r.total(), r.total());

    let lazy = LazyCell::new(|| {
        println!("  (computing lazily)");
        6 * 7
    });
    println!("before deref");
    println!("{} {}", *lazy, *lazy);
}
```

```console
$ cd pointers
$ cargo run -q --bin lazy
before first use
  (building tax table)
IT Some(22)
DE Some(19)
set: Ok(())
set again: Err("other")
orders-eu-1
  (summing 3 lines)
1749 1749
before deref
  (computing lazily)
42 42
```

### `thread_local!`

A `static` is shared by all threads, so it must be thread-safe. `thread_local!` gives each thread its own copy, which may use `Cell` or `RefCell`, with no locking:

```rust
// file: pointers/src/bin/thread_local.rs
use std::cell::{Cell, RefCell};
use std::thread;

thread_local! {
    static REQUEST_COUNT: Cell<u32> = const { Cell::new(0) };
    static SCRATCH: RefCell<String> = RefCell::new(String::with_capacity(64));
}

fn handle(n: u32) -> String {
    REQUEST_COUNT.with(|c| c.set(c.get() + 1));
    SCRATCH.with_borrow_mut(|buf| {           // reuse a per-thread buffer
        buf.clear();
        buf.push_str("request ");
        buf.push_str(&n.to_string());
        buf.clone()
    })
}

fn main() {
    handle(1);
    handle(2);
    let worker = thread::spawn(|| {
        handle(3);
        REQUEST_COUNT.get()                    // this thread's own counter
    });
    println!("worker handled {}", worker.join().unwrap());
    println!("main handled {}, last: {}", REQUEST_COUNT.get(), handle(4));
}
```

```console
$ cd pointers
$ cargo run -q --bin thread_local
worker handled 1
main handled 2, last: request 4
```

---

## 18. Files and I/O

All I/O in `std` is **blocking** and built on a few traits in `std::io`. Almost every function returns `io::Result<T>` (an alias for `Result<T, io::Error>`), so I/O code is full of `?`. For async I/O (Tokio), the same ideas reappear as `AsyncRead`/`AsyncWrite` in [guide 05](05-concurrency-and-async.md).

| Trait | Key methods | Implemented by |
|---|---|---|
| `Read` | `read`, `read_exact`, `read_to_end`, `read_to_string`, `bytes`, `take`, `chain` | `File`, `TcpStream`, `Stdin`, `&[u8]`, `Cursor<T>`, `ChildStdout`, … |
| `BufRead` (a `Read` with an internal buffer) | `read_line`, `lines`, `read_until`, `split`, `fill_buf`/`consume` | `BufReader<R>`, `StdinLock`, `&[u8]`, `Cursor<T>` |
| `Write` | `write`, `write_all`, `flush`, `write_fmt` (used by `write!`) | `File`, `TcpStream`, `Stdout`, `Vec<u8>`, `BufWriter<W>`, `ChildStdin`, … |
| `Seek` | `seek`, `rewind`, `stream_position` | `File`, `Cursor<T>`, `BufReader<R: Seek>` |

The most important design advice in this section: **write your functions against these traits, not against `File`.** A function that takes `impl Read` works with files, sockets, standard input, byte slices and compressed streams, and is trivial to test with an in-memory buffer.

```toml
# file: fileio/Cargo.toml
[package]
name = "fileio"
version = "0.1.0"
edition = "2024"
```

### Whole-file helpers

For small files, `std::fs` has one-call functions that open, read or write, and close:

```rust
// file: fileio/src/bin/fs_helpers.rs
use std::fs;
use std::io;

fn main() -> io::Result<()> {
    fs::create_dir_all("data")?;                             // like mkdir -p; Ok if it exists

    fs::write("data/notes.txt", "first line\nsecond line\n")?;   // create or TRUNCATE
    let text: String = fs::read_to_string("data/notes.txt")?;     // fails if not UTF-8
    let bytes: Vec<u8> = fs::read("data/notes.txt")?;
    println!("{} lines, {} bytes", text.lines().count(), bytes.len());

    // Non-UTF-8 content: read_to_string returns an InvalidData error
    fs::write("data/latin1.txt", b"caf\xe9")?;
    match fs::read_to_string("data/latin1.txt") {
        Ok(_) => println!("unexpected"),
        Err(e) => println!("{:?}: {e}", e.kind()),
    }
    println!("lossy: {}", String::from_utf8_lossy(&fs::read("data/latin1.txt")?));

    // Copy, rename, remove
    let copied = fs::copy("data/notes.txt", "data/copy.txt")?;   // returns bytes copied
    fs::rename("data/copy.txt", "data/renamed.txt")?;            // atomic on the same file system
    println!("copied {copied} bytes; renamed exists: {}", fs::exists("data/renamed.txt")?);
    fs::remove_file("data/renamed.txt")?;
    println!("after remove: {}", fs::exists("data/renamed.txt")?);

    // Errors you will meet
    println!("{:?}", fs::remove_file("data/nope.txt").map_err(|e| e.kind()));
    println!("{:?}", fs::create_dir("data").map_err(|e| e.kind()));
    println!("{:?}", fs::read_to_string("data").map_err(|e| e.kind()));
    Ok(())
}
```

```console
$ cd fileio
$ cargo run -q --bin fs_helpers
2 lines, 23 bytes
InvalidData: stream did not contain valid UTF-8
lossy: caf�
copied 23 bytes; renamed exists: true
after remove: false
Err(NotFound)
Err(AlreadyExists)
Err(IsADirectory)
```

`fs::exists` (Rust 1.81+) returns `io::Result<bool>`, so a permission error is reported instead of being read as "does not exist", unlike the older `Path::exists`, which returns plain `bool`.

### `File` and `OpenOptions`

`File::open` opens read-only; `File::create` opens write-only, creating or **truncating**. Anything else goes through `OpenOptions`:

| Option | Meaning |
|---|---|
| `read(true)` | allow reading |
| `write(true)` | allow writing (from the start, overwriting in place) |
| `append(true)` | every write goes to the end (implies write) |
| `truncate(true)` | empty the file on open (needs write) |
| `create(true)` | create if missing |
| `create_new(true)` | create, and **fail** with `AlreadyExists` if it exists (atomic: safe against races) |

```rust
// file: fileio/src/bin/open_options.rs
use std::fs::{self, File, OpenOptions};
use std::io::{self, Read, Write};

fn main() -> io::Result<()> {
    fs::create_dir_all("data")?;
    let path = "data/log.txt";
    let _ = fs::remove_file(path);

    // Append: create if needed, always write at the end
    for line in ["boot", "ready"] {
        let mut f = OpenOptions::new().append(true).create(true).open(path)?;
        writeln!(f, "{line}")?;
    }                                                   // the file is closed when `f` is dropped
    print!("{}", fs::read_to_string(path)?);

    // create_new: refuse to overwrite
    match OpenOptions::new().write(true).create_new(true).open(path) {
        Ok(_) => println!("created"),
        Err(e) => println!("create_new: {:?}", e.kind()),
    }

    // write without truncate overwrites bytes in place
    let mut f = OpenOptions::new().write(true).open(path)?;
    f.write_all(b"BOOT")?;
    drop(f);
    print!("{}", fs::read_to_string(path)?);

    // Reading into a buffer you own
    let mut f = File::open(path)?;
    let mut buf = String::new();
    let n = f.read_to_string(&mut buf)?;
    println!("read {n} bytes");

    // Writing to a read-only handle fails at write time
    let mut ro = File::open(path)?;
    println!("{:?}", ro.write_all(b"x").map_err(|e| e.raw_os_error()));

    // sync_all: ask the OS to put the data on disk (durability), not just in its cache
    let f = File::create("data/important.txt")?;
    f.sync_all()?;
    Ok(())
}
```

```console
$ cd fileio
$ cargo run -q --bin open_options
boot
ready
create_new: AlreadyExists
BOOT
ready
read 11 bytes
Err(Some(9))
```

Error 9 is `EBADF` ("bad file descriptor"): the descriptor was opened read-only.

### Buffering: `BufReader` and `BufWriter`

Each `read` or `write` call on a `File` is a **system call**: a switch into the kernel that costs far more than copying a few bytes. `BufReader` reads big blocks (8 KiB by default) and serves small reads from memory; `BufWriter` collects small writes and sends them in big blocks. This program counts what happens by wrapping a writer in a counter of `write` calls:

```rust
// file: fileio/src/bin/buffering.rs
use std::fs::File;
use std::io::{self, BufWriter, Write};

// A Write adapter that counts how many write() calls reach the inner writer
struct CountWrites<W> {
    inner: W,
    calls: usize,
}

impl<W: Write> Write for CountWrites<W> {
    fn write(&mut self, buf: &[u8]) -> io::Result<usize> {
        self.calls += 1;
        self.inner.write(buf)
    }
    fn flush(&mut self) -> io::Result<()> {
        self.inner.flush()
    }
}

fn main() -> io::Result<()> {
    std::fs::create_dir_all("data")?;

    let mut raw = CountWrites { inner: File::create("data/raw.csv")?, calls: 0 };
    for n in 0..10_000 {
        writeln!(raw, "{n},{}", n * n)?;
    }
    println!("unbuffered: {} write calls", raw.calls);

    let mut buffered = BufWriter::new(CountWrites { inner: File::create("data/buf.csv")?, calls: 0 });
    for n in 0..10_000 {
        writeln!(buffered, "{n},{}", n * n)?;
    }
    buffered.flush()?;                                  // push out the last partial buffer
    let inner = buffered.into_inner().map_err(|e| e.into_error())?;
    println!("buffered:   {} write calls", inner.calls);
    Ok(())
}
```

```console
$ cd fileio
$ cargo run -q --bin buffering
unbuffered: 40000 write calls
buffered:   17 write calls
```

Each `writeln!` makes several `write` calls (one per formatted piece), (the number, a comma, the square, the newline), so the unbuffered version makes 40,000 system calls. The buffered version sends the same 134 KB in 17 calls of up to 8 KiB each.

> **Always `flush()` a `BufWriter` explicitly** before it is dropped. `Drop` flushes too, but it cannot report errors (a full disk, a closed pipe), so it silently ignores them. `flush()?` turns them into an error you see. `into_inner()` also flushes and returns the inner writer.

### Reading line by line

```rust
// file: fileio/src/bin/read_lines.rs
use std::fs::{self, File};
use std::io::{self, BufRead, BufReader};

fn main() -> io::Result<()> {
    fs::create_dir_all("data")?;
    fs::write("data/orders.txt", "1001,paid\n1002,new\r\n\n1003,shipped")?;

    // lines(): convenient; allocates a new String per line; strips \n and \r\n
    let reader = BufReader::new(File::open("data/orders.txt")?);
    for (i, line) in reader.lines().enumerate() {
        let line = line?;                           // each line is an io::Result<String>
        println!("{:>2}: {line:?}", i + 1);
    }

    // read_line(): reuse ONE buffer; keeps the line ending; returns 0 at end of file
    let mut reader = BufReader::new(File::open("data/orders.txt")?);
    let mut line = String::new();
    let mut count = 0;
    loop {
        line.clear();                               // read_line APPENDS, so clear first
        let n = reader.read_line(&mut line)?;
        if n == 0 {
            break;
        }
        count += 1;
        print!("[{n} bytes: {:?}] ", line);
    }
    println!("\n{count} lines");

    // split(b','): any delimiter, as bytes
    let reader = BufReader::new(File::open("data/orders.txt")?);
    let fields: Vec<String> = reader
        .split(b',')
        .map(|chunk| chunk.map(|b| String::from_utf8_lossy(&b).trim().to_string()))
        .collect::<io::Result<_>>()?;
    println!("{fields:?}");
    Ok(())
}
```

```console
$ cd fileio
$ cargo run -q --bin read_lines
 1: "1001,paid"
 2: "1002,new"
 3: ""
 4: "1003,shipped"
[10 bytes: "1001,paid\n"] [10 bytes: "1002,new\r\n"] [1 bytes: "\n"] [12 bytes: "1003,shipped"]
4 lines
["1001", "paid\n1002", "new\r\n\n1003", "shipped"]
```

`lines()` is the right default. Switch to `read_line` with a reused buffer when profiling shows the per-line allocation matters, or when you need the exact line endings.

### Writing functions against `Read` and `Write`

```rust
// file: fileio/src/bin/generic_io.rs
use std::io::{self, BufRead, BufReader, Cursor, Read, Write};

// Works with a File, stdin, a socket, a byte slice...
fn count_words(reader: impl Read) -> io::Result<usize> {
    let mut words = 0;
    for line in BufReader::new(reader).lines() {
        words += line?.split_whitespace().count();
    }
    Ok(words)
}

// Works with a File, stdout, a socket, a Vec<u8>...
fn write_report(mut out: impl Write, items: &[(&str, u32)]) -> io::Result<()> {
    for (name, qty) in items {
        writeln!(out, "{name:<10}{qty:>5}")?;
    }
    out.flush()
}

fn main() -> io::Result<()> {
    println!("{}", count_words("one two three\nfour".as_bytes())?);   // &[u8] implements Read
    println!("{}", count_words(Cursor::new(String::from("five six")))?);

    let items = [("pens", 3), ("ink", 12)];
    write_report(io::stdout().lock(), &items)?;        // to the terminal
    let mut buffer: Vec<u8> = Vec::new();
    write_report(&mut buffer, &items)?;                // into memory (&mut W: Write too)
    println!("{} bytes captured: {:?}", buffer.len(), String::from_utf8_lossy(&buffer));

    // Adapters on Read
    let mut limited = "abcdefgh".as_bytes().take(3);   // at most 3 bytes
    let mut s = String::new();
    limited.read_to_string(&mut s)?;
    let mut chained = "head-".as_bytes().chain("tail".as_bytes());
    let mut t = String::new();
    chained.read_to_string(&mut t)?;
    println!("{s} {t}");

    // io::copy moves everything from a reader to a writer
    let mut sink = Vec::new();
    let copied = io::copy(&mut "streamed".as_bytes(), &mut sink)?;
    println!("{copied} bytes copied; io::sink and io::empty are the /dev/null equivalents: {}",
             io::copy(&mut io::empty(), &mut io::sink())?);

    // read() may return FEWER bytes than asked for; 0 means end of stream
    let mut reader = Cursor::new(vec![7u8; 10]);
    let mut chunk = [0u8; 4];
    loop {
        let n = reader.read(&mut chunk)?;
        if n == 0 {
            break;
        }
        print!("{n} ");
    }
    println!();
    // read_exact either fills the whole buffer or fails with UnexpectedEof
    let mut two = [0u8; 2];
    println!("{:?}", Cursor::new([1u8]).read_exact(&mut two).map_err(|e| e.kind()));
    Ok(())
}
```

```console
$ cd fileio
$ cargo run -q --bin generic_io
4
2
pens          3
ink          12
32 bytes captured: "pens          3\nink          12\n"
abc head-tail
8 bytes copied; io::sink and io::empty are the /dev/null equivalents: 0
4 4 2
Err(UnexpectedEof)
```

> The `write` method of `Write` may also write only part of the buffer. Use `write_all` (and `write!`, which calls it) unless you handle partial writes yourself.

### Implementing `Read` yourself

Implementing the traits is just as easy, and it lets you build adapters: here a reader that counts bytes and lines as they pass through, usable with any code that accepts a reader.

```rust
// file: fileio/src/bin/custom_read.rs
use std::io::{self, BufRead, BufReader, Read};

struct Counting<R> {
    inner: R,
    bytes: u64,
    newlines: u64,
}

impl<R: Read> Read for Counting<R> {
    fn read(&mut self, buf: &mut [u8]) -> io::Result<usize> {
        let n = self.inner.read(buf)?;
        self.bytes += n as u64;
        self.newlines += buf[..n].iter().filter(|&&b| b == b'\n').count() as u64;
        Ok(n)
    }
}

fn main() -> io::Result<()> {
    let data = "order 1\norder 2\norder 3\n".repeat(1000);
    let mut counting = Counting { inner: data.as_bytes(), bytes: 0, newlines: 0 };
    let last = BufReader::new(&mut counting).lines().last().transpose()?;   // &mut R: Read too
    println!("last line {last:?}; {} bytes, {} newlines", counting.bytes, counting.newlines);
    Ok(())
}
```

```console
$ cd fileio
$ cargo run -q --bin custom_read
last line Some("order 3"); 24000 bytes, 3000 newlines
```

### Binary data and `Seek`

```rust
// file: fileio/src/bin/binary_seek.rs
use std::fs::OpenOptions;
use std::io::{self, Read, Seek, SeekFrom, Write};

// A fixed-size record: order id (u32) + amount in cents (i64) = 12 bytes, little-endian
const RECORD: u64 = 12;

fn write_record(w: &mut impl Write, id: u32, cents: i64) -> io::Result<()> {
    w.write_all(&id.to_le_bytes())?;
    w.write_all(&cents.to_le_bytes())
}

fn read_record(r: &mut impl Read) -> io::Result<(u32, i64)> {
    let mut buf = [0u8; RECORD as usize];
    r.read_exact(&mut buf)?;
    let id = u32::from_le_bytes(buf[0..4].try_into().unwrap());
    let cents = i64::from_le_bytes(buf[4..12].try_into().unwrap());
    Ok((id, cents))
}

fn main() -> io::Result<()> {
    std::fs::create_dir_all("data")?;
    let mut f = OpenOptions::new().read(true).write(true).create(true).truncate(true)
        .open("data/orders.bin")?;
    for (id, cents) in [(1001, 450), (1002, 12_000), (1003, -450)] {
        write_record(&mut f, id, cents)?;
    }
    println!("file length {} bytes, position {}", f.metadata()?.len(), f.stream_position()?);

    // Jump straight to the third record
    f.seek(SeekFrom::Start(2 * RECORD))?;
    println!("record 3: {:?}", read_record(&mut f)?);

    // Relative seeks
    f.seek(SeekFrom::End(-(RECORD as i64) * 2))?;
    println!("second to last: {:?}", read_record(&mut f)?);

    // Overwrite record 1 in place, then read everything from the start
    f.seek(SeekFrom::Start(0))?;
    write_record(&mut f, 1001, 500)?;
    f.rewind()?;
    for _ in 0..3 {
        print!("{:?} ", read_record(&mut f)?);
    }
    println!();
    println!("{:?}", read_record(&mut f).map_err(|e| e.kind()));   // past the end
    Ok(())
}
```

```console
$ cd fileio
$ cargo run -q --bin binary_seek
file length 36 bytes, position 36
record 3: (1003, -450)
second to last: (1002, 12000)
(1001, 500) (1002, 12000) (1003, -450)
Err(UnexpectedEof)
```

`to_le_bytes` / `from_le_bytes` (and `be` for big-endian, `ne` for native) convert integers and floats to fixed byte arrays. Choose an explicit endianness for anything stored or sent over a network. For larger binary formats, crates like `byteorder`, `bincode`, `postcard` or `zerocopy` help; see [guide 09](09-cli-and-systems-programming.md).

### Writing a file safely: temp file + rename

`fs::write("config.json", data)` truncates the file first. If the program crashes halfway, the file is left half written. The standard fix: write to a temporary file in the **same directory**, flush and `sync_all`, then `rename` it over the old one. On POSIX file systems `rename` replaces the target atomically: readers see the old file or the new one, never a mix.

```rust
// file: fileio/src/bin/atomic_write.rs
use std::fs::{self, File};
use std::io::{self, BufWriter, Write};
use std::path::Path;

fn write_atomically(path: &Path, contents: &[u8]) -> io::Result<()> {
    let dir = path.parent().unwrap_or(Path::new("."));
    let tmp = dir.join(format!(".{}.tmp", path.file_name().unwrap().to_string_lossy()));
    let mut w = BufWriter::new(File::create(&tmp)?);
    w.write_all(contents)?;
    let file = w.into_inner().map_err(|e| e.into_error())?;   // flush
    file.sync_all()?;                                          // durable on disk
    fs::rename(&tmp, path)?;                                   // atomic replace
    Ok(())
}

fn main() -> io::Result<()> {
    fs::create_dir_all("data")?;
    let path = Path::new("data/settings.json");
    write_atomically(path, br#"{"currency":"EUR"}"#)?;
    write_atomically(path, br#"{"currency":"USD"}"#)?;
    println!("{}", fs::read_to_string(path)?);
    let leftovers = fs::read_dir("data")?.filter(|e| {
        e.as_ref().is_ok_and(|e| e.file_name().to_string_lossy().ends_with(".tmp"))
    }).count();
    println!("temporary files left: {leftovers}");
    Ok(())
}
```

```console
$ cd fileio
$ cargo run -q --bin atomic_write
{"currency":"USD"}
temporary files left: 0
```

The `tempfile` crate provides `NamedTempFile::persist` for the same pattern, with unique names so two processes cannot collide.

### File locks

Since Rust 1.89, `File` has advisory locks: `lock()` (exclusive, blocking), `lock_shared()`, `try_lock()`, `try_lock_shared()` and `unlock()`. They use `flock` on Unix and `LockFileEx` on Windows. *Advisory* means they only coordinate processes that also take the lock; they do not stop a program that just opens and writes the file.

```rust
// file: fileio/src/bin/file_lock.rs
use std::fs::{File, TryLockError};
use std::io;

fn main() -> io::Result<()> {
    std::fs::create_dir_all("data")?;
    let a = File::create("data/app.lock")?;
    let b = File::open("data/app.lock")?;          // a second, independent handle

    a.lock()?;                                     // exclusive
    match b.try_lock() {
        Ok(()) => println!("b got the lock"),
        Err(TryLockError::WouldBlock) => println!("b: would block, someone holds the lock"),
        Err(TryLockError::Error(e)) => return Err(e),
    }
    a.unlock()?;
    println!("after unlock, b.try_lock() = {:?}", b.try_lock().is_ok());

    // Shared locks can be held by several handles at once
    b.unlock()?;
    a.lock_shared()?;
    println!("second shared lock: {:?}", b.try_lock_shared().is_ok());
    Ok(())                                          // locks are released when the files close
}
```

```console
$ cd fileio
$ cargo run -q --bin file_lock
b: would block, someone holds the lock
after unlock, b.try_lock() = true
second shared lock: true
```

---

## 19. Directories, metadata and permissions

### Listing and walking directories

`fs::read_dir` lists one directory, in **no particular order** (whatever the file system returns). Each entry is an `io::Result<DirEntry>`. Walking a tree means recursing yourself, or using the `walkdir` crate (which handles symlink loops, depth limits and sorting) or `ignore` (which also respects `.gitignore`, used by ripgrep).

```rust
// file: fileio/src/bin/walk.rs
use std::fs;
use std::io;
use std::path::{Path, PathBuf};

// Recursive walk, collecting files with their sizes
fn walk(dir: &Path, out: &mut Vec<(PathBuf, u64)>) -> io::Result<()> {
    for entry in fs::read_dir(dir)? {
        let entry = entry?;
        let ft = entry.file_type()?;               // does NOT follow symlinks
        if ft.is_dir() {
            walk(&entry.path(), out)?;
        } else if ft.is_file() {
            out.push((entry.path(), entry.metadata()?.len()));
        }
        // symlinks are skipped: following them blindly can loop forever
    }
    Ok(())
}

fn main() -> io::Result<()> {
    let root = Path::new("tree");
    let _ = fs::remove_dir_all(root);
    fs::create_dir_all(root.join("src/bin"))?;
    fs::create_dir_all(root.join("docs"))?;
    fs::write(root.join("Cargo.toml"), "[package]\n")?;
    fs::write(root.join("src/lib.rs"), "pub fn f() {}\n")?;
    fs::write(root.join("src/bin/tool.rs"), "fn main() {}\n")?;
    fs::write(root.join("docs/guide.md"), "# Guide\n")?;
    std::os::unix::fs::symlink("../src", root.join("docs/src-link"))?;

    // One level, sorted by name for stable output
    let mut names: Vec<String> = fs::read_dir(root)?
        .map(|e| e.map(|e| e.file_name().to_string_lossy().into_owned()))
        .collect::<io::Result<_>>()?;
    names.sort();
    println!("top level: {names:?}");

    // Recursive
    let mut files = Vec::new();
    walk(root, &mut files)?;
    files.sort();
    for (path, size) in &files {
        println!("{:>4}  {}", size, path.strip_prefix(root).unwrap().display());
    }
    let rs = files.iter().filter(|(p, _)| p.extension().is_some_and(|e| e == "rs")).count();
    println!("{rs} .rs files, {} bytes total", files.iter().map(|(_, s)| s).sum::<u64>());

    // Symlinks: symlink_metadata does not follow, metadata does
    let link = root.join("docs/src-link");
    println!("link is_symlink {}, target is_dir {}, read_link {:?}",
             fs::symlink_metadata(&link)?.file_type().is_symlink(),
             fs::metadata(&link)?.is_dir(),
             fs::read_link(&link)?);
    // canonicalize resolves symlinks and "..": the result is absolute
    let canon = fs::canonicalize(root.join("docs/../src/./lib.rs"))?;
    println!("canonical ends with tree/src/lib.rs: {}", canon.ends_with("tree/src/lib.rs"));

    // Removing: remove_dir needs an empty directory; remove_dir_all deletes the tree
    println!("{:?}", fs::remove_dir(root.join("src")).map_err(|e| e.kind()));
    fs::remove_dir_all(root)?;
    println!("removed: {}", !root.exists());
    Ok(())
}
```

```console
$ cd fileio
$ cargo run -q --bin walk
top level: ["Cargo.toml", "docs", "src"]
  10  Cargo.toml
   8  docs/guide.md
  13  src/bin/tool.rs
  14  src/lib.rs
2 .rs files, 45 bytes total
link is_symlink true, target is_dir true, read_link "../src"
canonical ends with tree/src/lib.rs: true
Err(DirectoryNotEmpty)
removed: true
```

### Metadata and permissions

`fs::metadata(path)` (or `file.metadata()`) returns size, type, timestamps and permissions. The portable `Permissions` type only knows "read-only or not"; on Unix, the `PermissionsExt` and `MetadataExt` extension traits expose the full mode bits, owner, inode and so on.

```rust
// file: fileio/src/bin/metadata.rs
use std::fs::{self, OpenOptions};
use std::io::{self, Write};
use std::os::unix::fs::{MetadataExt, OpenOptionsExt, PermissionsExt};
use std::time::SystemTime;

fn main() -> io::Result<()> {
    fs::create_dir_all("data")?;
    let path = "data/secret.txt";
    let _ = fs::remove_file(path);

    // Create with explicit Unix permissions (still masked by the process umask)
    let mut f = OpenOptions::new().write(true).create_new(true).mode(0o600).open(path)?;
    f.write_all(b"api-key=123")?;

    let meta = fs::metadata(path)?;
    println!("len {} is_file {} is_dir {}", meta.len(), meta.is_file(), meta.is_dir());
    println!("mode {:o} readonly {}", meta.permissions().mode() & 0o777, meta.permissions().readonly());
    println!("uid matches the current user: {}", meta.uid() == fs::metadata(".")?.uid());
    let age = SystemTime::now().duration_since(meta.modified()?).unwrap_or_default();
    println!("modified less than a minute ago: {}", age.as_secs() < 60);

    // Make it read-only (portable way)
    let mut perms = meta.permissions();
    perms.set_readonly(true);
    fs::set_permissions(path, perms)?;
    println!("mode now {:o}", fs::metadata(path)?.permissions().mode() & 0o777);
    println!("open for writing: {:?}",
             OpenOptions::new().write(true).open(path).map_err(|e| e.kind()));

    // Set exact mode bits (Unix)
    fs::set_permissions(path, fs::Permissions::from_mode(0o640))?;
    println!("mode now {:o}", fs::metadata(path)?.permissions().mode() & 0o777);

    // Executable script
    fs::write("data/hello.sh", "#!/bin/sh\necho hello from a script\n")?;
    fs::set_permissions("data/hello.sh", fs::Permissions::from_mode(0o755))?;
    let out = std::process::Command::new("./data/hello.sh").output()?;
    print!("{}", String::from_utf8_lossy(&out.stdout));
    Ok(())
}
```

```console
$ cd fileio
$ cargo run -q --bin metadata
len 11 is_file true is_dir false
mode 600 readonly false
uid matches the current user: true
modified less than a minute ago: true
mode now 400
open for writing: Err(PermissionDenied)
mode now 640
hello from a script
```

> **Portability**: `set_readonly(false)` on Unix makes the file **world-writable** (it sets all three write bits; the documentation warns about this), which is rarely what you want; prefer `from_mode` on Unix. And `readonly()` only looks at the permission bits, not at whether *you* can write (that depends on the owner and your user).

---

## 20. Standard input, output and error

`io::stdin()`, `io::stdout()` and `io::stderr()` return handles to process-wide streams protected by a lock. `println!` takes the stdout lock for every call. When you write many lines, take the lock **once** with `.lock()` and write through it: it is faster and keeps your lines together when several threads print.

Buffering facts worth knowing:

- `stdout` is **line-buffered** in Rust, even when it is a pipe or a file: each `\n` flushes. So `print!("prompt: ")` without a newline stays in the buffer until you call `flush()`.
- `stderr` is **unbuffered**.
- For big outputs, wrap the lock in a `BufWriter`: then a newline no longer forces a system call.

```rust
// file: fileio/src/bin/stdio.rs
use std::io::{self, BufRead, BufWriter, IsTerminal, Read, Write};

fn main() -> io::Result<()> {
    // Prompting: print! does not flush by itself
    print!("Your name: ");
    io::stdout().flush()?;
    let mut name = String::new();
    let n = io::stdin().read_line(&mut name)?;          // keeps the '\n'; 0 = end of input
    println!();
    println!("Hello, {}! ({n} bytes read)", name.trim());

    // Then: numbers, one per line, until a blank line
    let stdin = io::stdin();
    let mut total = 0i64;
    for line in stdin.lock().lines() {
        let line = line?;
        let text = line.trim();
        if text.is_empty() {
            break;
        }
        match text.parse::<i64>() {
            Ok(v) => total += v,
            Err(e) => eprintln!("skipping {text:?}: {e}"),    // errors go to stderr
        }
    }
    println!("total = {total}");

    // Finally: everything that is left
    let mut rest = String::new();
    io::stdin().read_to_string(&mut rest)?;
    println!("{} more bytes: {:?}", rest.len(), rest);

    // Fast output: lock once, buffer
    let mut out = BufWriter::new(io::stdout().lock());
    for i in 1..=3 {
        writeln!(out, "line {i}")?;
    }
    out.flush()?;

    // Is a human watching? (colors, progress bars, prompts)
    eprintln!("stdin is a terminal: {}, stdout is a terminal: {}",
              io::stdin().is_terminal(), io::stdout().is_terminal());
    Ok(())
}
```

```console
$ cd fileio
$ printf 'Ferris\n10\nx\n32\n\nleft over\n' | cargo run -q --bin stdio
Your name:
Hello, Ferris! (7 bytes read)
skipping "x": invalid digit found in string
total = 42
10 more bytes: "left over\n"
line 1
line 2
line 3
stdin is a terminal: false, stdout is a terminal: false
```

When both streams go to the same place, the order of stdout and stderr lines depends on buffering; here `skipping …` appears exactly where it happened because stdout is flushed at each newline. Under the harness both streams are pipes, so `is_terminal()` is false; in an interactive shell it would be true.

### A filter: reading stdin, writing stdout

Many Unix tools are filters: read lines from stdin, write results to stdout, report problems on stderr, signal failure with the exit code. A complete small one, which totals order amounts per status:

```rust
// file: fileio/src/bin/totals.rs
use std::collections::BTreeMap;
use std::io::{self, BufRead, BufWriter, Write};
use std::process::ExitCode;

fn main() -> ExitCode {
    let mut totals: BTreeMap<String, i64> = BTreeMap::new();
    let mut bad = 0;
    for (n, line) in io::stdin().lock().lines().enumerate() {
        let Ok(line) = line else {
            eprintln!("totals: line {}: not valid UTF-8", n + 1);
            bad += 1;
            continue;
        };
        let mut parts = line.split(',');
        match (parts.next(), parts.next().map(str::parse::<i64>)) {
            (Some(status), Some(Ok(cents))) => *totals.entry(status.trim().to_string()).or_default() += cents,
            _ => {
                eprintln!("totals: line {}: cannot parse {line:?}", n + 1);
                bad += 1;
            }
        }
    }
    let mut out = BufWriter::new(io::stdout().lock());
    for (status, cents) in &totals {
        // An error here usually means the reader went away (e.g. `| head`): stop quietly
        if writeln!(out, "{status:<10}{:>10.2}", *cents as f64 / 100.0).is_err() {
            return ExitCode::FAILURE;
        }
    }
    if out.flush().is_err() || bad > 0 { ExitCode::FAILURE } else { ExitCode::SUCCESS }
}
```

```console
$ cd fileio
$ printf 'paid,450\nnew,1200\npaid,99\nbroken\nshipped,5000\n' | cargo run -q --bin totals; echo "exit $?"
totals: line 4: cannot parse "broken"
new            12.00
paid            5.49
shipped        50.00
exit 1
$ printf 'paid,450\nnew,1200\n' | cargo run -q --bin totals 2>/dev/null | sort -r
paid            4.50
new            12.00
```

> **Broken pipes.** If the reader of your output exits early (`mytool | head -1`), the next write fails with `BrokenPipe`. `println!` *panics* on that error; `writeln!` returns it. Command-line tools that may be piped should write with `writeln!` and stop on error, as above. [Guide 09](09-cli-and-systems-programming.md) discusses this and signal handling.

---

## 21. Processes

`std::process::Command` starts other programs. It is a builder: set the program, arguments, environment, working directory and what to do with the three standard streams, then run it in one of three ways:

| Method | Waits? | Standard streams by default | Returns |
|---|---|---|---|
| `output()` | yes | stdout and stderr **captured**, stdin empty | `io::Result<Output>` (status + both byte buffers) |
| `status()` | yes | **inherited** from your process | `io::Result<ExitStatus>` |
| `spawn()` | no | inherited | `io::Result<Child>`; you `wait()` later |

Arguments go straight to the program through `execve`, **not through a shell**: there is no quoting, no globbing and no shell injection. A string with spaces is one argument. If you do want shell features (pipes, `*`, `&&`), run `sh -c "..."` explicitly, and never paste untrusted input into that string.

```toml
# file: osdemo/Cargo.toml
[package]
name = "osdemo"
version = "0.1.0"
edition = "2024"
```

### Running a command and reading its output

```rust
// file: osdemo/src/bin/command.rs
use std::process::{Command, Stdio};

fn main() -> std::io::Result<()> {
    // output(): capture everything
    let out = Command::new("echo").args(["hello", "two words"]).output()?;
    println!("status {} success {}", out.status, out.status.success());
    println!("stdout {:?}", String::from_utf8_lossy(&out.stdout));

    // Non-zero exit codes are NOT an Err: check the status yourself
    let out = Command::new("sh").arg("-c").arg("echo to-out; echo to-err >&2; exit 3").output()?;
    println!("code {:?} success {}", out.status.code(), out.status.success());
    println!("stdout {:?} stderr {:?}", String::from_utf8_lossy(&out.stdout), String::from_utf8_lossy(&out.stderr));

    // A missing program IS an Err (spawning failed)
    match Command::new("definitely-not-installed").output() {
        Ok(_) => println!("?"),
        Err(e) => println!("spawn failed: {:?}: {e}", e.kind()),
    }

    // status(): the child writes directly to our stdout
    let status = Command::new("printf").arg("inherited output\n").status()?;
    println!("printf exited with {status}");

    // Environment and working directory
    let out = Command::new("sh")
        .arg("-c")
        .arg("echo \"$GREETING from $(basename \"$PWD\") (HOME set: ${HOME:+yes})\"")
        .env("GREETING", "hi")
        .current_dir("src")
        .output()?;
    print!("{}", String::from_utf8_lossy(&out.stdout));
    let out = Command::new("env").env_clear().env("ONLY", "this").output()?;
    print!("env_clear: {}", String::from_utf8_lossy(&out.stdout));

    // Silence a stream
    let status = Command::new("ls").arg("/does/not/exist").stderr(Stdio::null()).status()?;
    println!("ls exit code {:?}", status.code());

    // Inspect a command before running it (useful for logging)
    let mut cmd = Command::new("git");
    cmd.args(["log", "--oneline"]).env("PAGER", "cat");
    println!("{:?} args {:?}", cmd.get_program(), cmd.get_args().collect::<Vec<_>>());
    Ok(())
}
```

```console
$ cd osdemo
$ cargo run -q --bin command
status exit status: 0 success true
stdout "hello two words\n"
code Some(3) success false
stdout "to-out\n" stderr "to-err\n"
spawn failed: NotFound: No such file or directory (os error 2)
inherited output
printf exited with exit status: 0
hi from src (HOME set: yes)
env_clear: ONLY=this
ls exit code Some(2)
"git" args ["log", "--oneline"]
```

> A helper that turns a failed status into an error is often useful: `if !out.status.success() { return Err(format!("{cmd:?} failed with {}: {}", out.status, String::from_utf8_lossy(&out.stderr)).into()) }`.

### Pipes: writing to stdin, chaining children

With `Stdio::piped()`, the `Child` gets `stdin`, `stdout` and `stderr` fields (`Option<ChildStdin>` etc.) that implement `Write`/`Read`. Two rules prevent hangs:

1. **Close stdin when you are done** (drop the `ChildStdin`, typically by `take()`-ing it out of the `Child`). Programs like `sort` wait for end-of-input before they print anything.
2. **Do not write a large input and only then read the output** from the same thread: if the child fills its output pipe (64 KiB on Linux) while you are still writing, both sides wait forever. Write from a separate thread, or let `wait_with_output()` read while you write.

```rust
// file: osdemo/src/bin/pipes.rs
use std::io::{Read, Write};
use std::process::{Command, Stdio};
use std::thread;

fn main() -> std::io::Result<()> {
    // Feed stdin, read stdout
    let mut child = Command::new("sort").stdin(Stdio::piped()).stdout(Stdio::piped()).spawn()?;
    {
        let mut stdin = child.stdin.take().expect("stdin was piped");
        stdin.write_all(b"pear\napple\nfig\n")?;
    }                                                  // stdin dropped here: sort sees EOF
    let out = child.wait_with_output()?;
    println!("{:?}", String::from_utf8_lossy(&out.stdout).lines().collect::<Vec<_>>());

    // Large input: write from another thread so reading and writing overlap
    let mut child = Command::new("wc").arg("-c").stdin(Stdio::piped()).stdout(Stdio::piped()).spawn()?;
    let mut stdin = child.stdin.take().unwrap();
    let writer = thread::spawn(move || stdin.write_all(&vec![b'x'; 1 << 20]));   // 1 MiB
    let out = child.wait_with_output()?;
    writer.join().unwrap()?;
    println!("wc counted {} bytes", String::from_utf8_lossy(&out.stdout).trim());

    // Chain two processes like `printf ... | tr a-z A-Z`
    let mut producer = Command::new("printf").arg("order-1\norder-2\n").stdout(Stdio::piped()).spawn()?;
    let producer_out = producer.stdout.take().unwrap();
    let consumer = Command::new("tr").args(["a-z", "A-Z"])
        .stdin(Stdio::from(producer_out))              // ChildStdout -> Stdio
        .stdout(Stdio::piped())
        .spawn()?;
    let result = consumer.wait_with_output()?;
    producer.wait()?;                                  // reap the first child too
    print!("{}", String::from_utf8_lossy(&result.stdout));

    // Stream a child's output line by line as it arrives
    let mut child = Command::new("sh").arg("-c").arg("for i in 1 2 3; do echo tick $i; done")
        .stdout(Stdio::piped()).spawn()?;
    let mut text = String::new();
    child.stdout.take().unwrap().read_to_string(&mut text)?;
    println!("{} lines streamed, exit {}", text.lines().count(), child.wait()?);
    Ok(())
}
```

```console
$ cd osdemo
$ cargo run -q --bin pipes
["apple", "fig", "pear"]
wc counted 1048576 bytes
ORDER-1
ORDER-2
3 lines streamed, exit exit status: 0
```

### stdout and stderr in one stream with `io::pipe`

To capture both streams **interleaved in the order they were written** (like `2>&1`), give the child the same pipe for both. `std::io::pipe()` (Rust 1.87+) creates an anonymous pipe. The catch: the `Command` keeps its copies of the write end, and the reader only sees end-of-file when *every* write end is closed, so drop the `Command` before reading.

```rust
// file: osdemo/src/bin/merged.rs
use std::io::{self, Read};
use std::process::Command;

fn main() -> io::Result<()> {
    let (mut reader, writer) = io::pipe()?;
    let mut cmd = Command::new("sh");
    cmd.arg("-c")
        .arg("echo out 1; echo err 1 >&2; echo out 2; echo err 2 >&2")
        .stdout(writer.try_clone()?)
        .stderr(writer);
    let mut child = cmd.spawn()?;
    drop(cmd);                         // closes the Command's write ends; otherwise read blocks forever
    let mut all = String::new();
    reader.read_to_string(&mut all)?;
    child.wait()?;
    print!("{all}");
    Ok(())
}
```

```console
$ cd osdemo
$ cargo run -q --bin merged
out 1
err 1
out 2
err 2
```

### Waiting, timeouts, killing and exit statuses

`Child::wait()` blocks; `try_wait()` checks without blocking; `kill()` sends `SIGKILL` on Unix. On Unix a process ends either with an exit **code** or because of a **signal**; `ExitStatus::code()` is `None` in the second case, and the Unix extension trait `ExitStatusExt` gives the signal number.

```rust
// file: osdemo/src/bin/wait_kill.rs
use std::os::unix::process::ExitStatusExt;
use std::process::Command;
use std::thread;
use std::time::{Duration, Instant};

fn main() -> std::io::Result<()> {
    // A timeout by polling try_wait
    let mut child = Command::new("sleep").arg("30").spawn()?;
    let deadline = Instant::now() + Duration::from_millis(300);
    let status = loop {
        if let Some(status) = child.try_wait()? {
            break status;
        }
        if Instant::now() >= deadline {
            println!("timed out after 300 ms, killing the child");
            child.kill()?;
            break child.wait()?;           // always wait after kill, to reap the zombie
        }
        thread::sleep(Duration::from_millis(50));
    };
    println!("status: {status} | code {:?} | signal {:?}", status.code(), status.signal());

    // A normal exit with a code
    let status = Command::new("sh").arg("-c").arg("exit 7").status()?;
    println!("status: {status} | code {:?} | signal {:?}", status.code(), status.signal());

    // A process that kills itself with SIGTERM
    let status = Command::new("sh").arg("-c").arg("kill -TERM $$").status()?;
    println!("status: {status} | code {:?} | signal {:?}", status.code(), status.signal());
    Ok(())
}
```

```console
$ cd osdemo
$ cargo run -q --bin wait_kill
timed out after 300 ms, killing the child
status: signal: 9 (SIGKILL) | code None | signal Some(9)
status: exit status: 7 | code Some(7) | signal None
status: signal: 15 (SIGTERM) | code None | signal Some(15)
```

Not reaping (never calling `wait`) leaves a **zombie** process until your program exits; dropping a `Child` does **not** wait for it or kill it. For timeouts in real code, the `wait-timeout` crate or an async runtime (`tokio::process`, [guide 05](05-concurrency-and-async.md)) is more convenient. Handling signals sent *to your own* process (Ctrl-C, `SIGTERM`) is in [guide 09](09-cli-and-systems-programming.md).

---

## 22. Environment and arguments

### Command-line arguments

`std::env::args()` yields the arguments as `String`s; the first one is (usually) the program path. It **panics** if an argument is not valid UTF-8; `args_os()` yields `OsString`s and never panics. For real command-line interfaces use Clap ([guide 09](09-cli-and-systems-programming.md)); hand-rolled parsing is fine for tiny tools:

```rust
// file: osdemo/src/bin/args.rs
use std::env;
use std::path::PathBuf;
use std::process::ExitCode;

fn main() -> ExitCode {
    let mut verbose = false;
    let mut limit: usize = 10;
    let mut files: Vec<PathBuf> = Vec::new();

    let mut args = env::args_os().skip(1);           // skip the program name
    while let Some(arg) = args.next() {
        match arg.to_str() {
            Some("-v" | "--verbose") => verbose = true,
            Some("-n") => {
                let Some(value) = args.next() else {
                    eprintln!("-n needs a value");
                    return ExitCode::from(2);
                };
                match value.to_str().and_then(|v| v.parse().ok()) {
                    Some(n) => limit = n,
                    None => {
                        eprintln!("-n: not a number: {}", value.display());
                        return ExitCode::from(2);
                    }
                }
            }
            Some("--") => {                           // everything after -- is a file
                files.extend(args.by_ref().map(PathBuf::from));
            }
            Some(s) if s.starts_with('-') => {
                eprintln!("unknown option {s}");
                return ExitCode::from(2);
            }
            _ => files.push(PathBuf::from(arg)),      // keep non-UTF-8 file names intact
        }
    }
    println!("verbose={verbose} limit={limit} files={files:?}");
    ExitCode::SUCCESS
}
```

```console
$ cd osdemo
$ cargo run -q --bin args -- -v -n 5 orders.csv "two words.csv" -- -strange-name
verbose=true limit=5 files=["orders.csv", "two words.csv", "-strange-name"]
$ cargo run -q --bin args -- -n five; echo "exit $?"
-n: not a number: five
exit 2
$ cargo run -q --bin args -- $'caf\xff.csv'
verbose=false limit=10 files=["caf\xFF.csv"]
```

The `--` after `cargo run` separates Cargo's own options from your program's. The last run passes a file name that is not UTF-8; `args_os` keeps it intact (`PathBuf`'s `Debug` shows the invalid byte as `\xFF`). With `env::args()` the same input would panic:

```rust
// file: osdemo/src/bin/args_panic.rs
fn main() {
    let args: Vec<String> = std::env::args().collect();
    println!("{args:?}");
}
```

```console
$ cd osdemo
$ cargo run -q --bin args_panic -- $'caf\xff.csv' 2>&1 | grep -v RUST_BACKTRACE

thread 'main' (<any>) panicked at /rustc/<any>/library/std/src/env.rs:877:51:
called `Result::unwrap()` on an `Err` value: "caf\xFF.csv"
```

### Environment variables

```rust
// file: osdemo/src/bin/env_vars.rs
use std::env::{self, VarError};

fn main() {
    // var: Result<String, VarError>
    match env::var("ORDERS_MODE") {
        Ok(v) => println!("ORDERS_MODE = {v}"),
        Err(VarError::NotPresent) => println!("ORDERS_MODE is not set"),
        Err(VarError::NotUnicode(raw)) => println!("ORDERS_MODE is not UTF-8: {raw:?}"),
    }
    match env::var("ORDERS_BAD") {
        Ok(v) => println!("ORDERS_BAD = {v}"),
        Err(e) => println!("ORDERS_BAD: {e}"),
    }

    // Defaults and parsing
    let workers: usize = env::var("ORDERS_WORKERS").ok().and_then(|v| v.parse().ok()).unwrap_or(4);
    let debug = env::var_os("ORDERS_DEBUG").is_some();     // presence only, any bytes
    println!("workers {workers} debug {debug}");

    // All variables (sorted, filtered to ours)
    let mut ours: Vec<(String, String)> = env::vars_os()
        .filter_map(|(k, v)| Some((k.into_string().ok()?, v.to_string_lossy().into_owned())))
        .filter(|(k, _)| k.starts_with("ORDERS_"))
        .collect();
    ours.sort();
    println!("{ours:?}");
}
```

```console
$ cd osdemo
$ cargo run -q --bin env_vars
ORDERS_MODE is not set
ORDERS_BAD: environment variable not found
workers 4 debug false
[]
$ ORDERS_MODE=test ORDERS_WORKERS=8 ORDERS_DEBUG= ORDERS_BAD=$'\xff' cargo run -q --bin env_vars
ORDERS_MODE = test
ORDERS_BAD: environment variable was not valid unicode: "\xFF"
workers 8 debug true
[("ORDERS_BAD", "�"), ("ORDERS_DEBUG", ""), ("ORDERS_MODE", "test"), ("ORDERS_WORKERS", "8")]
```

`ORDERS_DEBUG=` (set to the empty string) counts as present. `env::vars()` (the `String` version) panics on a non-UTF-8 variable, which is why the example uses `vars_os()`.

### `set_var` is `unsafe`

Changing the environment of the running process with `env::set_var` or `env::remove_var` is `unsafe` since edition 2024. The C library's `getenv` is not thread-safe against `setenv`: if any other thread (including one inside a C library you call) reads the environment at the same time, the result is undefined behavior. Rust cannot check that, so the call needs `unsafe`:

```rust
// file: oops/src/main.rs
// ❌ does not compile in edition 2024: set_var is an unsafe function
fn main() {
    std::env::set_var("ORDERS_MODE", "test");
    println!("{:?}", std::env::var("ORDERS_MODE"));
}
```

```console
$ cd oops
$ cargo build -q
error[E0133]: call to unsafe function `set_var` is unsafe and requires unsafe block
 --> src/main.rs:4:5
  |
4 |     std::env::set_var("ORDERS_MODE", "test");
  |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ call to unsafe function
  |
  = note: consult the function's documentation for information on how to avoid undefined behavior

For more information about this error, try `rustc --explain E0133`.
error: could not compile `oops` (bin "oops") due to 1 previous error
```

The better fix is usually not `unsafe` at all: pass configuration explicitly instead of through the environment, or set variables only for **child processes** with `Command::env`, which is safe. If you really must, call it at the very start of `main` before any threads exist, inside `unsafe { … }` with a `// SAFETY:` comment explaining that.

### Where am I?

```rust
// file: osdemo/src/bin/whereami.rs
use std::env;

fn main() -> std::io::Result<()> {
    println!("os {} family {} arch {}", env::consts::OS, env::consts::FAMILY, env::consts::ARCH);
    println!("exe suffix {:?} dll extension {:?}", env::consts::EXE_SUFFIX, env::consts::DLL_EXTENSION);

    let cwd = env::current_dir()?;
    println!("cwd ends with osdemo: {}", cwd.ends_with("osdemo"));
    env::set_current_dir("src")?;                  // safe, but process-wide: affects all threads
    println!("now in {:?}", env::current_dir()?.file_name().unwrap());

    println!("exe file name {:?}", env::current_exe()?.file_name().unwrap());
    println!("temp dir {}", env::temp_dir().display());     // honours TMPDIR on Unix
    println!("home dir {:?}", env::home_dir().is_some());   // no longer deprecated in 1.100
    println!("CPUs available to this process: {}", std::thread::available_parallelism()?);
    Ok(())
}
```

```console
$ cd osdemo
$ cargo run -q --bin whereami
os linux family unix arch x86_64
exe suffix "" dll extension "so"
cwd ends with osdemo: true
now in "src"
exe file name "whereami"
temp dir <any>
home dir true
CPUs available to this process: <any>
```

`env::home_dir` was deprecated for years because of wrong results on Windows; the behavior was fixed and the deprecation removed (it compiles without a warning on 1.100). For per-platform configuration and cache directories, the `directories` or `etcetera` crates know the conventions (XDG on Linux, `~/Library` on macOS, `%APPDATA%` on Windows).

---

## 23. Time

`std::time` has three types and no calendar:

| Type | What it is | Use for |
|---|---|---|
| `Duration` | a span of time: seconds + nanoseconds, never negative | timeouts, sleeps, measured intervals |
| `Instant` | a point on a **monotonic** clock (never goes backwards, unrelated to the date) | measuring elapsed time, deadlines |
| `SystemTime` | a point on the **wall clock** (can jump when the clock is adjusted) | timestamps, file times, "now" for storage |

### `Duration`

```rust
// file: osdemo/src/bin/durations.rs
use std::time::Duration;

fn main() {
    let d = Duration::from_secs(90) + Duration::from_millis(500);
    println!("{d:?} = {} s + {} ms = {} ms total = {:.3} s",
             d.as_secs(), d.subsec_millis(), d.as_millis(), d.as_secs_f64());
    println!("{} min {} s", d.as_secs() / 60, d.as_secs() % 60);

    // Constructors and Debug formatting (picks a readable unit)
    for d in [Duration::from_nanos(1500), Duration::from_micros(250), Duration::from_millis(12),
              Duration::from_secs_f64(2.5), Duration::from_mins(3), Duration::ZERO] {
        print!("{d:?}  ");
    }
    println!();

    // Arithmetic
    let timeout = Duration::from_secs(5);
    println!("{:?} {:?} {:?}", timeout * 3, timeout / 4, timeout.mul_f64(1.5));

    // Duration cannot be negative: plain subtraction panics on underflow
    let a = Duration::from_secs(1);
    let b = Duration::from_secs(2);
    println!("{:?} {:?} {:?}", a.checked_sub(b), a.saturating_sub(b), b.abs_diff(a));
    println!("{:?}", Duration::try_from_secs_f64(-1.0).map_err(|e| e.to_string()));

    // Comparisons and constants
    println!("{} {:?}", Duration::from_millis(1500) > Duration::from_secs(1), Duration::MAX);
}
```

```console
$ cd osdemo
$ cargo run -q --bin durations
90.5s = 90 s + 500 ms = 90500 ms total = 90.500 s
1 min 30 s
1.5µs  250µs  12ms  2.5s  180s  0ns
15s 1.25s 7.5s
None 0ns 1s
Err("cannot convert float seconds to Duration: value is negative")
true 18446744073709551615.999999999s
```

### `Instant`: measuring and deadlines

```rust
// file: osdemo/src/bin/instants.rs
use std::thread;
use std::time::{Duration, Instant};

fn slow_sum(n: u64) -> u64 {
    (0..n).map(|x| x % 7).sum()
}

fn main() {
    // Measure elapsed time
    let start = Instant::now();
    thread::sleep(Duration::from_millis(50));
    let slept = start.elapsed();
    println!("slept {slept:?}; at least 50 ms: {}", slept >= Duration::from_millis(50));

    let t = Instant::now();
    let s = std::hint::black_box(slow_sum(std::hint::black_box(10_000_000)));
    println!("sum {s} took {:.1?}", t.elapsed());

    // Deadlines: compute once, compare often
    let deadline = Instant::now() + Duration::from_millis(30);
    let mut rounds = 0u32;
    while Instant::now() < deadline {
        rounds += 1;
        thread::sleep(Duration::from_millis(5));
    }
    println!("rounds before the deadline: between 1 and 6: {}", (1..=6).contains(&rounds));

    // Differences between instants
    let a = Instant::now();
    let b = Instant::now();
    println!("{:?} {:?}", b.checked_duration_since(a).is_some(), a.saturating_duration_since(b));
}
```

```console
$ cd osdemo
$ cargo run -q --bin instants
slept <any>; at least 50 ms: true
sum 29999994 took <any>
rounds before the deadline: between 1 and 6: true
true 0ns
```

`thread::sleep` sleeps **at least** the requested time; the OS scheduler may add some. For benchmarking, a single `Instant` measurement is noisy: use Criterion ([guide 04](04-cargo-tooling-testing.md)). `std::hint::black_box` keeps the optimizer from computing the result at compile time or removing the work.

### `SystemTime` and Unix timestamps

```rust
// file: osdemo/src/bin/system_time.rs
use std::time::{Duration, SystemTime, UNIX_EPOCH};

fn main() {
    let now = SystemTime::now();
    let since_epoch = now.duration_since(UNIX_EPOCH).expect("clock before 1970?");
    println!("unix time is after 2026-01-01: {}", since_epoch.as_secs() > 1_767_225_600);

    // A fixed timestamp: 2026-12-08T10:30:00Z
    let placed_at = UNIX_EPOCH + Duration::from_secs(1_796_725_800);
    println!("{placed_at:?}");

    // duration_since fails if the argument is LATER (the wall clock can go backwards)
    let earlier = placed_at - Duration::from_secs(60);
    println!("{:?}", placed_at.duration_since(earlier));
    println!("{:?}", earlier.duration_since(placed_at).map_err(|e| e.duration()));

    // elapsed() on a SystemTime can fail for the same reason
    println!("{}", placed_at.elapsed().is_ok());

    // File modification times are SystemTimes
    let modified = std::fs::metadata("Cargo.toml").and_then(|m| m.modified()).unwrap();
    println!("Cargo.toml modified in the last day: {}",
             modified.elapsed().is_ok_and(|age| age < Duration::from_secs(86_400)));
}
```

```console
$ cd osdemo
$ cargo run -q --bin system_time
unix time is after 2026-01-01: true
SystemTime { tv_sec: 1796725800, tv_nsec: 0 }
Ok(60s)
Err(60s)
true
Cargo.toml modified in the last day: true
```

### Dates, time zones and formatting: `jiff` and `chrono`

The standard library deliberately stops here: no calendar, no time zones, no formatting of dates. Two crates fill the gap:

- **`jiff`** (1.1.0; 1.0 was released in 2026): a newer design by Andrew Gallant (the author of `regex` and ripgrep), modeled on JavaScript's Temporal. Time-zone aware by default (`ZonedDateTime`), handles daylight saving time correctly in arithmetic, uses the system's time-zone database (or a bundled one), and has a `Span` type for calendar durations ("1 month 3 days"). In jiff 1.0 the `Zoned` type of the 0.x releases was renamed `ZonedDateTime`.
- **`chrono`** (0.4.45): the long-established crate, used by most of the ecosystem (Diesel, SQLx, Serde integrations). `DateTime<Utc>`, `NaiveDate`, `strftime` formatting.

A small taste of both, with fixed inputs so the output is stable:

```toml
# file: timecrates/Cargo.toml
[package]
name = "timecrates"
version = "0.1.0"
edition = "2024"

[dependencies]
chrono = "0.4.45"
jiff = "1.1.0"
```

```rust
// file: timecrates/src/main.rs
use jiff::civil::date;
use jiff::{Timestamp, ToSpan, Unit};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // --- jiff ---
    let placed: Timestamp = "2026-12-08T10:30:00Z".parse()?;
    let rome = placed.in_tz("Europe/Rome")?;              // a ZonedDateTime
    println!("jiff:   {placed} -> {rome}");
    println!("jiff:   {}", rome.strftime("%A %d %B %Y, %H:%M %Z"));
    println!("jiff:   ships by {}", rome.checked_add(3.days())?.date());

    // Calendar arithmetic respects DST: 2026-03-29 02:30 does not exist in Rome
    let before_dst = date(2026, 3, 28).at(2, 30, 0, 0).in_tz("Europe/Rome")?;
    println!("jiff:   {before_dst} + 1 day = {}", before_dst.checked_add(1.day())?);

    // Spans between dates, in the units you ask for
    let span = date(2026, 1, 1).until((Unit::Month, date(2026, 12, 25)))?;
    println!("jiff:   2026-01-01 until Christmas: {span:#} ({span})");

    // --- chrono ---
    use chrono::{DateTime, Datelike, NaiveDate, Utc};
    let c: DateTime<Utc> = "2026-12-08T10:30:00Z".parse()?;
    println!("chrono: {} | unix {} | weekday {:?}", c.format("%Y-%m-%d %H:%M"), c.timestamp(), c.weekday());
    let d = NaiveDate::parse_from_str("25/12/2026", "%d/%m/%Y")?;
    println!("chrono: {d} is day {} of the year", d.ordinal());
    Ok(())
}
```

```console
$ cd timecrates
$ cargo run -q
jiff:   2026-12-08T10:30:00Z -> 2026-12-08T11:30:00+01:00[Europe/Rome]
jiff:   Tuesday 08 December 2026, 11:30 CET
jiff:   ships by 2026-12-11
jiff:   2026-03-28T02:30:00+01:00[Europe/Rome] + 1 day = 2026-03-29T03:30:00+02:00[Europe/Rome]
jiff:   2026-01-01 until Christmas: 11mo 24d (P11M24D)
chrono: 2026-12-08 10:30 | unix 1796725800 | weekday Tue
chrono: 2026-12-25 is day 359 of the year
```

`2026-03-28 02:30` plus one day would be `2026-03-29 02:30`, a time that does not exist in Rome (clocks jump from 02:00 to 03:00 that night); jiff resolves it to `03:30+02:00` instead of producing an invalid time. For new code, `jiff` is a good default; use `chrono` when the libraries you depend on expect its types. `time` (0.3) is the third option, popular for its small size. [Guide 08](08-web-and-services.md) shows timestamps with Serde and databases.

---

## 24. Complete example: an orders report tool

This program puts the guide together in the orders domain shared by the whole series. It reads order lines from a CSV-like file, validates them into `Order`, `OrderItem` and `OrderStatus` values, reports bad lines with precise errors, aggregates totals with the right collection for each job, writes a report atomically, and appends an `OrderPlaced` event per new order to a log. It uses `thiserror` for the parsing layer and `anyhow` at the top, as recommended in [section 15](#15-designing-errors-main-exit-codes-and-panics).

The input format: one line per order item, `order_id,customer,status,sku,quantity,unit_price_cents,placed_at_unix`. Several lines with the same id form one order. Lines starting with `#` are comments.

```toml
# file: orders-report/Cargo.toml
[package]
name = "orders-report"
version = "0.1.0"
edition = "2024"

[dependencies]
anyhow = "1.0.105"
thiserror = "2.0.21"
```

### The domain

```rust
// file: orders-report/src/domain.rs
use std::fmt;
use std::num::NonZeroU32;
use std::str::FromStr;
use std::time::{Duration, SystemTime, UNIX_EPOCH};

/// Ord is derived so the status can be a BTreeMap key (declaration order = sort order).
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub enum OrderStatus {
    New,
    Paid,
    Shipped,
    Cancelled,
}

#[derive(Debug, thiserror::Error)]
#[error("unknown order status {0:?}")]
pub struct ParseStatusError(pub String);

impl FromStr for OrderStatus {
    type Err = ParseStatusError;
    fn from_str(s: &str) -> Result<Self, Self::Err> {
        match s.trim().to_ascii_lowercase().as_str() {
            "new" => Ok(OrderStatus::New),
            "paid" => Ok(OrderStatus::Paid),
            "shipped" => Ok(OrderStatus::Shipped),
            "cancelled" | "canceled" => Ok(OrderStatus::Cancelled),
            _ => Err(ParseStatusError(s.trim().to_string())),
        }
    }
}

impl fmt::Display for OrderStatus {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.pad(match self {
            OrderStatus::New => "new",
            OrderStatus::Paid => "paid",
            OrderStatus::Shipped => "shipped",
            OrderStatus::Cancelled => "cancelled",
        })
    }
}

#[derive(Debug, Clone)]
pub struct OrderItem {
    pub sku: String,
    pub quantity: NonZeroU32,          // a zero quantity cannot even be represented
    pub unit_price_cents: u64,
}

impl OrderItem {
    pub fn total_cents(&self) -> u64 {
        u64::from(self.quantity.get()) * self.unit_price_cents
    }
}

#[derive(Debug, Clone)]
pub struct Order {
    pub id: u64,
    pub customer: String,
    pub status: OrderStatus,
    pub items: Vec<OrderItem>,
    pub placed_at: SystemTime,
}

impl Order {
    pub fn total_cents(&self) -> u64 {
        self.items.iter().map(OrderItem::total_cents).sum()
    }
}

/// The event emitted for every new order.
#[derive(Debug)]
pub struct OrderPlaced {
    pub order_id: u64,
    pub customer: String,
    pub total_cents: u64,
    pub placed_at: SystemTime,
}

impl fmt::Display for OrderPlaced {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let secs = self.placed_at.duration_since(UNIX_EPOCH).unwrap_or(Duration::ZERO).as_secs();
        write!(f, "OrderPlaced order_id={} customer={} total_cents={} placed_at={secs}",
               self.order_id, self.customer, self.total_cents)
    }
}

/// Money for humans: 123456 -> "1,234.56"
pub fn money(cents: u64) -> String {
    let units = (cents / 100).to_string();
    let mut grouped = String::with_capacity(units.len() + units.len() / 3);
    for (i, c) in units.chars().enumerate() {
        if i > 0 && (units.len() - i) % 3 == 0 {
            grouped.push(',');
        }
        grouped.push(c);
    }
    format!("{grouped}.{:02}", cents % 100)
}
```

### Parsing, with line-precise errors

```rust
// file: orders-report/src/parse.rs
use std::collections::HashMap;
use std::collections::hash_map::Entry;
use std::io::{self, BufRead};
use std::num::{NonZeroU32, ParseIntError};
use std::time::{Duration, UNIX_EPOCH};

use crate::domain::{Order, OrderItem, OrderStatus, ParseStatusError};

/// What can be wrong with one record. Callers can match on it.
#[derive(Debug, thiserror::Error)]
pub enum RecordError {
    #[error("expected 7 fields, found {0}")]
    FieldCount(usize),
    #[error("field `{field}` is not a valid number")]
    Number { field: &'static str, source: ParseIntError },
    #[error("invalid status")]
    Status(#[from] ParseStatusError),
    #[error("quantity must be at least 1")]
    ZeroQuantity,
    #[error("order {id} has customer {found:?}, but an earlier line said {expected:?}")]
    CustomerMismatch { id: u64, expected: String, found: String },
}

/// A RecordError plus where it happened.
#[derive(Debug, thiserror::Error)]
#[error("line {line}")]
pub struct LineError {
    pub line: usize,
    #[source]
    pub kind: RecordError,
}

fn number<T: std::str::FromStr<Err = ParseIntError>>(field: &'static str, s: &str) -> Result<T, RecordError> {
    s.trim().parse().map_err(|source| RecordError::Number { field, source })
}

fn parse_record(line: &str) -> Result<(u64, String, OrderStatus, OrderItem, u64), RecordError> {
    let fields: Vec<&str> = line.split(',').map(str::trim).collect();
    let [id, customer, status, sku, qty, price, placed] = fields[..] else {
        return Err(RecordError::FieldCount(fields.len()));
    };
    let quantity = NonZeroU32::new(number("quantity", qty)?).ok_or(RecordError::ZeroQuantity)?;
    let item = OrderItem { sku: sku.to_string(), quantity, unit_price_cents: number("unit_price_cents", price)? };
    Ok((number("order_id", id)?, customer.to_string(), status.parse()?, item, number("placed_at", placed)?))
}

/// Parses every line; good orders and bad lines are both returned, so one typo
/// does not hide the rest of the report. I/O errors abort (they are not the data's fault).
pub fn parse_orders(reader: impl BufRead) -> io::Result<(Vec<Order>, Vec<LineError>)> {
    let mut orders: HashMap<u64, Order> = HashMap::new();
    let mut errors = Vec::new();
    for (i, line) in reader.lines().enumerate() {
        let line = line?;
        if line.trim().is_empty() || line.starts_with('#') {
            continue;
        }
        let result = parse_record(&line).and_then(|(id, customer, status, item, placed)| {
            match orders.entry(id) {
                Entry::Vacant(e) => {
                    e.insert(Order {
                        id,
                        customer,
                        status,
                        items: vec![item],
                        placed_at: UNIX_EPOCH + Duration::from_secs(placed),
                    });
                }
                Entry::Occupied(mut e) => {
                    let order = e.get_mut();
                    if order.customer != customer {
                        return Err(RecordError::CustomerMismatch { id, expected: order.customer.clone(), found: customer });
                    }
                    order.items.push(item);
                }
            }
            Ok(())
        });
        if let Err(kind) = result {
            errors.push(LineError { line: i + 1, kind });
        }
    }
    let mut orders: Vec<Order> = orders.into_values().collect();
    orders.sort_by_key(|o| o.id);                    // HashMap order is random: sort for output
    Ok((orders, errors))
}
```

### The report

```rust
// file: orders-report/src/report.rs
use std::cmp::Reverse;
use std::collections::{BTreeMap, BinaryHeap, HashMap};
use std::io::{self, Write};

use crate::domain::{Order, OrderStatus, money};

pub fn write_report(out: &mut impl Write, orders: &[Order]) -> io::Result<()> {
    // Totals per status, in status order: BTreeMap
    let mut by_status: BTreeMap<OrderStatus, (usize, u64)> = BTreeMap::new();
    for o in orders {
        let entry = by_status.entry(o.status).or_default();
        entry.0 += 1;
        entry.1 += o.total_cents();
    }
    writeln!(out, "{:<10} {:>6} {:>12}", "status", "orders", "total")?;
    for (status, (count, cents)) in &by_status {
        writeln!(out, "{status:<10} {count:>6} {:>12}", money(*cents))?;
    }

    // Revenue counts everything that is not cancelled
    let revenue: u64 = orders.iter().filter(|o| o.status != OrderStatus::Cancelled).map(Order::total_cents).sum();
    writeln!(out, "{:<10} {:>6} {:>12}", "revenue", "", money(revenue))?;

    // Spend per customer: HashMap for counting, then a min-heap of size 3 for the top 3
    let mut spend: HashMap<&str, u64> = HashMap::new();
    for o in orders.iter().filter(|o| o.status != OrderStatus::Cancelled) {
        *spend.entry(&o.customer).or_default() += o.total_cents();
    }
    let mut top = BinaryHeap::new();
    for (customer, cents) in spend {
        top.push(Reverse((cents, Reverse(customer))));   // ties: alphabetical
        if top.len() > 3 {
            top.pop();
        }
    }
    let mut top: Vec<(u64, &str)> = top.into_iter().map(|Reverse((c, Reverse(n)))| (c, n)).collect();
    top.sort_by(|a, b| b.0.cmp(&a.0).then(a.1.cmp(b.1)));
    writeln!(out, "\ntop customers:")?;
    for (rank, (cents, customer)) in top.iter().enumerate() {
        writeln!(out, "  {}. {customer:<8} {:>10}", rank + 1, money(*cents))?;
    }

    // Units sold per SKU, sorted by units then SKU
    let mut units: HashMap<&str, u32> = HashMap::new();
    for item in orders.iter().filter(|o| o.status != OrderStatus::Cancelled).flat_map(|o| &o.items) {
        *units.entry(item.sku.as_str()).or_default() += item.quantity.get();
    }
    let mut units: Vec<(&str, u32)> = units.into_iter().collect();
    units.sort_by(|a, b| b.1.cmp(&a.1).then(a.0.cmp(b.0)));
    let line: Vec<String> = units.iter().map(|(sku, n)| format!("{sku} x{n}")).collect();
    writeln!(out, "\nunits sold: {}", line.join(", "))?;
    Ok(())
}
```

### `main`: arguments, errors, files and events

```rust
// file: orders-report/src/main.rs
mod domain;
mod parse;
mod report;

use std::fs::{self, File, OpenOptions};
use std::io::{self, BufReader, BufWriter, Write};
use std::path::{Path, PathBuf};
use std::process::ExitCode;

use anyhow::{Context, Result, bail};

use domain::{OrderPlaced, OrderStatus};

struct Args {
    input: PathBuf,
    output: Option<PathBuf>,
}

fn parse_args() -> Result<Args> {
    let mut input = None;
    let mut output = None;
    let mut args = std::env::args_os().skip(1);
    while let Some(arg) = args.next() {
        if arg == "--out" {
            output = Some(PathBuf::from(args.next().context("--out needs a path")?));
        } else if input.is_none() {
            input = Some(PathBuf::from(arg));
        } else {
            bail!("unexpected argument {}", arg.display());
        }
    }
    Ok(Args { input: input.context("usage: orders-report INPUT [--out REPORT]")?, output })
}

/// "outer: cause: root cause", like anyhow's {:#}
fn chain(e: &dyn std::error::Error) -> String {
    let mut s = e.to_string();
    let mut cur = e.source();
    while let Some(cause) = cur {
        s.push_str(": ");
        s.push_str(&cause.to_string());
        cur = cause.source();
    }
    s
}

/// Write to a temporary file next to `path`, then rename it into place.
fn write_atomically(path: &Path, f: impl FnOnce(&mut BufWriter<File>) -> io::Result<()>) -> io::Result<()> {
    let tmp = path.with_extension("tmp");
    let mut w = BufWriter::new(File::create(&tmp)?);
    f(&mut w)?;
    w.into_inner().map_err(|e| e.into_error())?.sync_all()?;
    fs::rename(&tmp, path)
}

fn main() -> Result<ExitCode> {
    let args = parse_args()?;
    let file = File::open(&args.input)
        .with_context(|| format!("cannot open orders file {}", args.input.display()))?;
    let (orders, errors) = parse::parse_orders(BufReader::new(file))
        .with_context(|| format!("cannot read {}", args.input.display()))?;

    for e in &errors {
        eprintln!("warning: {}", chain(e));
    }

    match &args.output {
        None => report::write_report(&mut io::stdout().lock(), &orders)?,
        Some(path) => {
            write_atomically(path, |w| report::write_report(w, &orders))
                .with_context(|| format!("cannot write report {}", path.display()))?;
            println!("report written to {}", path.display());
        }
    }

    // One OrderPlaced event per new order, appended to the event log
    let mut log = OpenOptions::new().create(true).append(true).open("events.log")
        .context("cannot open events.log")?;
    let mut placed = 0;
    for o in orders.iter().filter(|o| o.status == OrderStatus::New) {
        let event = OrderPlaced { order_id: o.id, customer: o.customer.clone(), total_cents: o.total_cents(), placed_at: o.placed_at };
        writeln!(log, "{event}")?;
        placed += 1;
    }
    eprintln!("{} orders, {placed} OrderPlaced events, {} bad lines", orders.len(), errors.len());

    Ok(if errors.is_empty() { ExitCode::SUCCESS } else { ExitCode::from(2) })
}
```

The input, with a few deliberate mistakes:

```text
# file: orders-report/orders.csv
# order_id,customer,status,sku,quantity,unit_price_cents,placed_at
1001,ann,paid,SKU-PEN,3,450,1796725800
1001,ann,paid,SKU-INK,1,1200,1796725800
1002,bob,new,SKU-PAD,2,325,1796729400
1003,cy,shipped,SKU-PEN,10,450,1796733000
1004,ann,cancelled,SKU-INK,5,1200,1796736600
1005,dee,new,SKU-INK,2,1200,1796740200
1005,dee,new,SKU-PEN,1,450,1796740200
1006,eve,lost,SKU-PEN,1,450,1796743800
1007,bob,paid,SKU-PAD,0,325,1796747400
1008,cy,paid,SKU-PAD,two,325,1796751000
1009,fay,paid,SKU-PEN
1003,zed,shipped,SKU-INK,1,1200,1796733000
1010,bob,paid,SKU-PAD,400,325,1796754600
```

```console
$ cd orders-report
$ cargo run -q -- orders.csv; echo "exit $?"
warning: line 10: invalid status: unknown order status "lost"
warning: line 11: quantity must be at least 1
warning: line 12: field `quantity` is not a valid number: invalid digit found in string
warning: line 13: expected 7 fields, found 4
warning: line 14: order 1003 has customer "zed", but an earlier line said "cy"
status     orders        total
new             2        35.00
paid            2     1,325.50
shipped         1        45.00
cancelled       1        60.00
revenue               1,405.50

top customers:
  1. bob        1,306.50
  2. cy            45.00
  3. dee           28.50

units sold: SKU-PAD x402, SKU-PEN x14, SKU-INK x3
6 orders, 2 OrderPlaced events, 5 bad lines
exit 2
$ cat events.log
OrderPlaced order_id=1002 customer=bob total_cents=650 placed_at=1796729400
OrderPlaced order_id=1005 customer=dee total_cents=2850 placed_at=1796740200
$ cargo run -q -- orders.csv --out report.txt 2>/dev/null; cat report.txt
report written to report.txt
status     orders        total
new             2        35.00
paid            2     1,325.50
shipped         1        45.00
cancelled       1        60.00
revenue               1,405.50

top customers:
  1. bob        1,306.50
  2. cy            45.00
  3. dee           28.50

units sold: SKU-PAD x402, SKU-PEN x14, SKU-INK x3
$ cargo run -q -- missing.csv; echo "exit $?"
Error: cannot open orders file missing.csv

Caused by:
    No such file or directory (os error 2)
exit 1
$ cargo run -q; echo "exit $?"
Error: usage: orders-report INPUT [--out REPORT]
exit 1
```

What each part demonstrates:

| Feature | Where |
|---|---|
| `FromStr`, `Display` with `f.pad`, derived `Ord` for a map key | `domain.rs` |
| `NonZeroU32`: an invalid quantity cannot exist after parsing | `OrderItem` |
| slice patterns to destructure a split line | `parse_record` |
| a `thiserror` enum with `#[from]` and named `source`, plus a wrapper with `#[source]` | `RecordError`, `LineError` |
| the entry API to merge lines into orders | `parse_orders` |
| collecting good results and errors separately instead of stopping at the first | `parse_orders` |
| `BTreeMap` for ordered output, `HashMap` for counting, `BinaryHeap` for top-k | `report.rs` |
| writing against `impl Write` so the report goes to stdout or a file | `write_report` |
| `anyhow` with `context`, `bail!`, and `main` returning `Result<ExitCode>` | `main.rs` |
| `args_os`, `BufReader`, `BufWriter`, temp-file-and-rename, append-mode log | `main.rs` |

Run it twice and `events.log` grows, because it is opened in append mode: that is the expected behavior for an event log. The orders service in [guide 08](08-web-and-services.md) turns this domain into an HTTP API with a database.

---

## 25. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Indexing a `String` with an integer (`s[0]`) | E0277: "the type `str` cannot be indexed by `{integer}`" | `s.chars().nth(i)`, `s.as_bytes()[i]`, or a byte range `&s[a..b]` on char boundaries |
| Slicing a string in the middle of a character | panic: "byte index N is not a char boundary" | `s.get(a..b)`, `is_char_boundary`, `floor_char_boundary`, or iterate with `char_indices` |
| `len()` used as "number of characters" | wrong widths, truncation in the middle of words | `chars().count()` for scalar values; `unicode-segmentation` for what users see |
| Holding a reference into a `Vec` while pushing | E0502: cannot borrow as mutable because it is also borrowed | keep an index, copy the value, or finish with the reference first |
| Relying on `HashMap` iteration order | output changes from run to run; flaky tests | sort, or use `BTreeMap` / `IndexMap` |
| `dedup()` on unsorted data | duplicates remain | `sort()` first, or use a `HashSet` |
| `binary_search` on unsorted data | wrong `Ok`/`Err` positions, no error | sort first |
| Sorting floats with `sort()` | E0277: `f64: Ord` is not satisfied | `sort_by(f64::total_cmp)` |
| `Vec::remove(0)` in a loop | quadratic time on big vectors | `VecDeque::pop_front`, `drain(..n)`, or `retain` |
| A `clear()`ed `Vec`/`String`/`HashMap` still uses memory | memory not returned after processing a big batch | `shrink_to_fit()`, or drop and recreate |
| `entry(key.to_string())` in a hot loop | allocation per lookup, even for existing keys | `get_mut` first, `entry` only when missing |
| `Result` ignored with `let _ = …` | errors silently lost | handle it, `?` it, or log it deliberately |
| `unwrap()` on input from users or files | panic with a confusing message in production | return `Result`; `expect("reason")` only for real invariants |
| `Display` of an error repeats its `source` | "error: X: X" in reports | put the cause in `source()` only |
| `main` returning `Box<dyn Error>` | users see `Error: ParseIntError { kind: InvalidDigit }` | `anyhow` in `main`, or print the error yourself and return `ExitCode` |
| `std::process::exit` | buffered output lost, `Drop` cleanup skipped | return `ExitCode` from `main` |
| Forgetting to flush a `BufWriter` | missing tail of the output; write errors never reported | `flush()?` or `into_inner()?` before dropping |
| `print!` prompt does not appear | prompt shows after the input is typed | `io::stdout().flush()?` after `print!` |
| `println!` into a closed pipe | panic "failed printing to stdout: Broken pipe" | write with `writeln!` and handle the error |
| `read_line` into the same `String` without `clear()` | lines pile up in the buffer | `line.clear()` before each call |
| `Path::join` with an absolute path | the base directory is silently replaced | validate components (`Component::Normal` only) for user input |
| `env::args()` with non-UTF-8 arguments | panic at startup | `args_os()` |
| `env::set_var` in edition 2024 | E0133: requires unsafe block | pass configuration explicitly, or `Command::env` for children |
| Reading a child's output only after writing all of its input | the program hangs forever | write stdin from another thread; `wait_with_output` |
| Never `wait()`ing for a child | zombie processes accumulate | always `wait`, also after `kill` |
| `Rc` cycles | memory never freed, `Drop` never runs | `Weak` for back-references, or indices into an arena |
| Long-lived `RefCell` guard | panic "RefCell already borrowed" | shorter scopes, `try_borrow_mut`, or redesign with `&mut` |
| `let _ = mutex.lock()` / `let _ = guard_returning_fn()` | the guard is dropped immediately | `let _guard = …` |
| `CString::new(s).unwrap().as_ptr()` | dangling pointer, garbage in C | keep the `CString` in a variable while the pointer is used |
| `SystemTime` used to measure durations | negative or huge durations when the clock changes | `Instant` for elapsed time |
| Money in `f64` | `0.1 + 0.2 != 0.3`, cents drift | integer cents, or a decimal crate |

---

## 26. Cheat sheet

```rust
// Vec
let mut v = Vec::with_capacity(n);  v.push(x);  v.pop();  v.extend(it);  v.insert(i, x);  v.remove(i);
v.swap_remove(i);  v.retain(|x| keep);  v.extract_if(.., |x| take).collect::<Vec<_>>();
v.drain(a..b);  v.splice(a..b, it);  v.split_off(i);  v.truncate(n);  v.dedup();  v.get(i);
v.sort();  v.sort_unstable_by_key(|x| k);  v.sort_by(f64::total_cmp);  v.binary_search(&x);
v.windows(2);  v.chunks(n);  v.as_chunks::<N>();  v.iter().position(|x| p);  v.contains(&x);

// VecDeque / BinaryHeap
q.push_back(x);  q.pop_front();  q.make_contiguous();  heap.push(Reverse(x));  heap.pop();  heap.peek();

// HashMap / BTreeMap
*m.entry(k).or_insert(0) += 1;  m.entry(k).or_default().push(x);  m.entry(k).and_modify(f).or_insert(v);
m.get(&k);  m.get_mut(&k);  m.remove(&k);  m.contains_key(&k);  m.retain(|k, v| keep);
tree.range(a..b);  tree.first_key_value();  tree.pop_first();  tree.range(..=x).next_back();
a.union(&b);  a.intersection(&b);  a.difference(&b);  set.insert(x) /* false if present */;

// Strings
s.len() /* bytes */;  s.chars().count();  s.char_indices();  s.get(a..b);  s.is_char_boundary(i);
s.split_once('=');  s.strip_prefix("v");  s.trim();  s.split(',');  s.lines();  s.split_whitespace();
s.parse::<T>();  format!("{x:>8.2} {y:#x} {z:?}");  write!(string, "…")?;  String::from_utf8_lossy(b);
os.to_str();  os.to_string_lossy();  path.join("x");  path.extension();  path.display();  c"literal";

// Errors
fn f() -> Result<T, E>    x?    .map_err(|e| …)?    .ok_or(err)?    .context("…")?  (anyhow)
#[derive(Debug, thiserror::Error)] enum E { #[error("…")] A, #[error("…")] B(#[from] io::Error) }
fn main() -> anyhow::Result<()>        fn main() -> ExitCode        e.source()    e.downcast_ref::<T>()

// Smart pointers and cells
Box::new(x)  Rc::clone(&rc)  Rc::downgrade(&rc)  weak.upgrade()  Arc::clone(&a)  Rc::make_mut(&mut rc)
Cow::Borrowed(s) / Cow::Owned(s)  cow.to_mut()  cow.into_owned()
Cell::new(x).get()/.set()/.take()   RefCell::new(x).borrow()/.borrow_mut()/.try_borrow_mut()
static T: LazyLock<X> = LazyLock::new(|| …);   static C: OnceLock<X> = OnceLock::new(); C.get_or_init(|| …)

// I/O
fs::read_to_string(p)?  fs::write(p, data)?  fs::create_dir_all(p)?  fs::read_dir(p)?  fs::exists(p)?
BufReader::new(File::open(p)?).lines()   BufWriter::new(File::create(p)?)  …  w.flush()?
OpenOptions::new().append(true).create(true).open(p)?    io::stdout().lock()    io::stdin().lock().lines()
Command::new("x").args([..]).output()?   .status()?   .spawn()?   Stdio::piped()   child.wait()?
env::args_os()  env::var("K")  env::var_os("K")  env::current_dir()?
Instant::now()  t.elapsed()  Duration::from_millis(n)  SystemTime::now().duration_since(UNIX_EPOCH)?
```

| I need… | Use |
|---|---|
| a list | `Vec<T>` |
| a queue | `VecDeque<T>` |
| lookup by key | `HashMap<K, V>` |
| sorted keys or ranges | `BTreeMap<K, V>` |
| the largest/smallest repeatedly | `BinaryHeap<T>` (with `Reverse` for min) |
| text I own / text I borrow | `String` / `&str` |
| file names, env values | `OsString` / `&OsStr`, `PathBuf` / `&Path` |
| an error type for a library | an enum with `thiserror` |
| error handling in an application | `anyhow::Result` + `.context()` |
| heap allocation / recursion / `dyn Trait` | `Box<T>` |
| shared ownership, one thread / many threads | `Rc<T>` / `Arc<T>` |
| a back-reference | `Weak<T>` |
| maybe-borrowed, maybe-owned | `Cow<'a, T>` |
| mutation through `&self`, one thread | `Cell<T>` (Copy values), `RefCell<T>` |
| a global computed once | `LazyLock<T>` / `OnceLock<T>` |
| elapsed time / timestamps / dates | `Instant` / `SystemTime` / `jiff` or `chrono` |

---

## 27. Official references

- The standard library documentation: <https://doc.rust-lang.org/std/> (offline: `rustup doc --std`)
- `std::collections` overview, with the performance table: <https://doc.rust-lang.org/std/collections/index.html>
- The Rust Book, chapters 8 (collections), 9 (error handling), 15 (smart pointers), 12 (an I/O project): <https://doc.rust-lang.org/book/>
- `std::fmt` format string syntax: <https://doc.rust-lang.org/std/fmt/index.html>
- `std::error::Error`: <https://doc.rust-lang.org/std/error/trait.Error.html>
- Rust API Guidelines (naming, error types, interoperability): <https://rust-lang.github.io/api-guidelines/>
- `thiserror`: <https://docs.rs/thiserror/2.0.21/thiserror/>
- `anyhow`: <https://docs.rs/anyhow/1.0.105/anyhow/>
- `unicode-segmentation`: <https://docs.rs/unicode-segmentation/1.13.3/unicode_segmentation/>
- `jiff`: <https://docs.rs/jiff/1.1.0/jiff/> and its comparison with other crates: <https://docs.rs/jiff/1.1.0/jiff/_documentation/comparison/index.html>
- `chrono`: <https://docs.rs/chrono/0.4.45/chrono/>
- The Rustonomicon (for how `Vec`, `Rc` and `RefCell` are implemented): <https://doc.rust-lang.org/nomicon/>
- Edition 2024 changes (including `unsafe` `set_var`): <https://doc.rust-lang.org/edition-guide/rust-2024/index.html>
