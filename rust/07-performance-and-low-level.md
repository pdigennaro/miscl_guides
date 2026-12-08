# Performance and low-level Rust

Rust gives you the speed of C and C++ by default: no garbage collector, no runtime, values stored inline, generics compiled to specialized code. But "fast by default" is not "fastest possible". This guide is about the next step: **measuring** where the time goes (timers, Criterion benchmarks, profilers, the generated assembly), **tuning the build** (profiles, LTO, codegen units, `target-cpu`, profile-guided optimization), **controlling memory** (layout, padding, niches, fewer allocations), **helping the optimizer** (iterators, bounds-check elimination, inlining, SIMD) and finally **leaving the operating system behind**: `no_std` libraries, a freestanding Linux binary with its own `_start`, firmware for an ARM Cortex-M microcontroller (run in QEMU) and WebAssembly modules (run in Node.js and Wasmtime).

Related guides: Cargo profiles and workspaces in general are in [guide 04](04-cargo-tooling-testing.md) (this guide covers the performance-relevant settings in depth); threads, Rayon and atomics are in [guide 05](05-concurrency-and-async.md); `unsafe`, inline assembly, FFI and custom allocators are in [guide 06](06-unsafe-ffi-macros.md). Idiomatic design is in [guide 10](10-idioms-design-troubleshooting.md).

> **Every example was run.** Each file starts with a `// file:` or `# file:` comment. The `console` blocks show the real commands and their real output, produced with **Rust 1.100.1** (edition 2024) on Linux x86-64, on an Intel Core i7-9750H (Coffee Lake: SSE4.2, AVX2, FMA, BMI2, **no AVX-512**). Timings change from run to run and from machine to machine, so they are replaced by `<any>`; a line `...` stands for lines that were left out. Everything else (sizes, counts, layouts, assembly) is exact for this compiler version. Where a tool was not available on this machine, the text says so and the block is marked as not run.

Versions used (December 2026): criterion 0.8.2, smallvec 1.16.6, arrayvec 0.7.9, bumpalo 3.20.4, lasso 0.7.3, cargo-show-asm 0.2.65, cortex-m 0.7.10, cortex-m-rt 0.7.7, cortex-m-semihosting 0.6.0, embedded-hal 1.0.0, wasm-bindgen 0.2.130, Wasmtime 51.0.1, QEMU 11.1, Node.js 24.

## Table of Contents

1. [Performance in one page](#1-performance-in-one-page)
2. [Build profiles: what each setting does](#2-build-profiles-what-each-setting-does)
3. [Measuring time correctly](#3-measuring-time-correctly)
4. [Benchmarking with Criterion](#4-benchmarking-with-criterion)
5. [Profiling: finding the hot spots](#5-profiling-finding-the-hot-spots)
6. [Reading the generated assembly](#6-reading-the-generated-assembly)
7. [Target CPU, target features and PGO](#7-target-cpu-target-features-and-pgo)
8. [Memory layout](#8-memory-layout)
9. [Avoiding allocations](#9-avoiding-allocations)
10. [Iterators, loops and bounds checks](#10-iterators-loops-and-bounds-checks)
11. [Inlining, monomorphization and code size](#11-inlining-monomorphization-and-code-size)
12. [SIMD](#12-simd)
13. [Caches, data-oriented design and hashing](#13-caches-data-oriented-design-and-hashing)
14. [Parallelism](#14-parallelism)
15. [`no_std`: core, alloc and std](#15-no_std-core-alloc-and-std)
16. [A freestanding x86-64 Linux binary](#16-a-freestanding-x86-64-linux-binary)
17. [Embedded Rust](#17-embedded-rust)
18. [WebAssembly](#18-webassembly)
19. [Common pitfalls](#19-common-pitfalls)
20. [Cheat sheet](#20-cheat-sheet)
21. [Official references](#21-official-references)

---

## 1. Performance in one page

The work always follows the same loop:

1. **Build in release mode.** `cargo run` builds the `dev` profile: no optimization, overflow checks on, every small function a real call. It is often 10 to 50 times slower than `cargo run --release`. Never judge speed from a debug build.
2. **Measure, do not guess.** Time the whole program first (`time`, `hyperfine`), then benchmark the suspected parts (Criterion), then profile (`perf`, `samply`, flamegraphs) to see where the time really goes.
3. **Fix the algorithm and the data first.** An O(n log n) algorithm beats a SIMD-tuned O(n²) one. Contiguous data (`Vec<T>`) beats pointer chasing (`Vec<Box<T>>`, linked lists). Fewer allocations beat a faster allocator.
4. **Then help the compiler**: iterators instead of indexing, fewer bounds checks, inlining across crates, `target-cpu`, LTO, PGO, explicit SIMD.
5. **Measure again**, and keep the benchmark so a regression is caught later.

| Lever | Typical gain | Cost |
|---|---|---|
| `--release` instead of debug | 10–50× | none |
| Better algorithm or data structure | anything | thinking |
| Fewer allocations, reused buffers | 1.2–5× in allocation-heavy code | small code changes |
| `lto = "fat"`, `codegen-units = 1` | 0–20% | slower builds |
| `-C target-cpu=native` | 0–30% (more with SIMD-friendly loops) | binary may not run on older CPUs |
| PGO | 5–20% on branchy code | a training run in the build |
| Hand-written SIMD | 2–16× on the right loop | `unsafe`, per-architecture code |
| Parallelism (Rayon) | up to the number of cores | must be data-parallel |

What surprises people coming from other languages:

- **There is no JIT warm-up and no GC pause**, so measurements are stable, but the **optimizer is very aggressive**: if a result is unused, the computation may be deleted entirely, and a benchmark then measures nothing. `std::hint::black_box` exists for this ([section 3](#3-measuring-time-correctly)).
- **Debug builds check integer overflow and release builds do not** (they wrap). That is a semantic difference, not only a speed difference ([section 2](#2-build-profiles-what-each-setting-does)).
- **Abstractions are usually free.** Iterator chains, closures, `Option`, newtypes and generic code compile to the same machine code as hand-written loops. Dynamic dispatch (`dyn Trait`), `Rc`/`Arc` reference counting, `RefCell` borrow flags and allocations are the costs you can see.

---

## 2. Build profiles: what each setting does

A **profile** is a named set of compiler settings in `Cargo.toml`. Cargo has four built in: `dev` (used by `cargo build`/`run`/`test`), `release` (`--release`), `test` (inherits `dev`) and `bench` (inherits `release`). You can add your own with `inherits`.

The settings that matter for performance and size:

| Setting | `dev` default | `release` default | What it does |
|---|---|---|---|
| `opt-level` | `0` | `3` | `0` none, `1` basic, `2` most, `3` all (more inlining and vectorization), `"s"` optimize for size, `"z"` size even more (no loop vectorization) |
| `debug` | `true` (full) | `false` | Debug info. `"line-tables-only"` is enough for backtraces and profilers. It does **not** slow the code down, it only makes the file bigger |
| `strip` | `"none"` | `"none"` (but `"debuginfo"` when `debug` is off) | Remove `"debuginfo"` or all `"symbols"` from the binary |
| `lto` | `false` | `false` | Link-time optimization. `false` = "thin local" (within one crate), `"thin"` = across crates, cheaper, `true`/`"fat"` = whole program, slowest build, `"off"` = none at all |
| `codegen-units` | `256` | `16` | How many pieces a crate is split into for parallel compilation. `1` gives the optimizer the whole crate at once |
| `panic` | `"unwind"` | `"unwind"` | `"abort"` removes unwinding tables and landing pads: smaller and slightly faster, but `catch_unwind` no longer works and `Drop` does not run on panic |
| `overflow-checks` | `true` | `false` | Panic on integer overflow |
| `debug-assertions` | `true` | `false` | Enables `debug_assert!` and `cfg(debug_assertions)` |
| `incremental` | `true` | `false` | Reuse work between builds; fast rebuilds, slower code |

The following program is CPU-bound and prints its own file size, so we can compare profiles without looking inside the target directory.

```toml
# file: profiles/Cargo.toml
[package]
name = "profiles"
version = "0.1.0"
edition = "2024"

# Smallest binary: optimize for size, whole-program LTO, one codegen unit,
# no unwinding, strip all symbols.
[profile.min-size]
inherits = "release"
opt-level = "z"
lto = true
codegen-units = 1
panic = "abort"
strip = true

# Fastest binary: full LTO and one codegen unit.
[profile.max-speed]
inherits = "release"
lto = "fat"
codegen-units = 1

# Release speed with enough debug info for a profiler.
[profile.profiling]
inherits = "release"
debug = "line-tables-only"
```

```rust
// file: profiles/src/main.rs
use std::collections::HashMap;
use std::hint::black_box;
use std::time::Instant;

/// Count words of a generated text: hashing, string slicing, sorting.
fn word_frequencies(text: &str) -> Vec<(&str, usize)> {
    let mut counts: HashMap<&str, usize> = HashMap::new();
    for word in text.split_ascii_whitespace() {
        *counts.entry(word).or_default() += 1;
    }
    let mut v: Vec<_> = counts.into_iter().collect();
    v.sort_unstable_by(|a, b| b.1.cmp(&a.1).then(a.0.cmp(b.0)));
    v
}

/// A simple integer kernel: sum of the Collatz sequence lengths.
fn collatz_total(limit: u64) -> u64 {
    (1..limit)
        .map(|mut n| {
            let mut steps = 0;
            while n != 1 {
                n = if n % 2 == 0 { n / 2 } else { 3 * n + 1 };
                steps += 1;
            }
            steps
        })
        .sum()
}

fn main() {
    let words = ["alpha", "beta", "gamma", "delta", "epsilon", "zeta"];
    let text: String = (0..300_000)
        .map(|i| words[(i * 7 + i / 3) % words.len()])
        .collect::<Vec<_>>()
        .join(" ");

    let start = Instant::now();
    let freq = word_frequencies(black_box(&text));
    let total = collatz_total(black_box(300_000));
    let elapsed = start.elapsed();

    println!("top word: {:?}, collatz total: {total}", freq[0]);
    println!("time: {elapsed:.2?}");
    let exe = std::env::current_exe().unwrap();
    println!("binary size: {} KiB", std::fs::metadata(exe).unwrap().len() / 1024);
}
```

```console
$ cd profiles
$ cargo run -q
top word: ("alpha", 66667), collatz total: 35669673
time: <any>
binary size: <any>
$ cargo run -q --release
top word: ("alpha", 66667), collatz total: 35669673
time: <any>
binary size: 472 KiB
$ cargo run -q --profile max-speed
top word: ("alpha", 66667), collatz total: 35669673
time: <any>
binary size: 388 KiB
$ cargo run -q --profile min-size
top word: ("alpha", 66667), collatz total: 35669673
time: <any>
binary size: 300 KiB
```

Typical numbers from several runs on this machine (timings are noisy; the machine was busy compiling other projects at the same time):

| Profile | Time | Size | Comment |
|---|---|---|---|
| `dev` | 1.8–2.4 s | about 5 MiB | no optimization, full debug info (the size depends on the path of the project, which is stored in the debug info) |
| `release` | 0.32–0.35 s | 472 KiB | 5–7× faster than `dev` |
| `max-speed` | 0.32–0.45 s | 388 KiB | LTO made it smaller; for this program it did not make it measurably faster |
| `min-size` | 0.40–0.58 s | 300 KiB | smallest, but clearly slower: `opt-level = "z"` gives up speed |
| `profiling` | like `release` | about 4.5 MiB | the line tables make the file big, not the code slower |

Two lessons hide in this table. First, LTO is not magic: it helps most when hot code crosses crate boundaries (your code calling small functions of a dependency), and this program spends its time inside one function. Second, even the smallest profile is 300 KiB, because the standard library's formatting, panic and backtrace machinery is linked in. Going much lower needs `no_std` ([section 15](#15-no_std-core-alloc-and-std)) or the nightly-only `-Z build-std` with `panic_immediate_abort`.

Points to remember:

- **Custom profiles** (`--profile NAME`) put their output in `target/NAME/`. They are the clean way to keep a "shipping" configuration (`dist`, `min-size`) without slowing every `--release` build down.
- **`opt-level = "s"`/`"z"` can be slower** than `3`, because they inline less and vectorize less. Measure both if you care about size.
- **`panic = "abort"` changes behavior**: destructors do not run on panic and `std::panic::catch_unwind` cannot catch anything. Libraries cannot choose this; only the final binary's profile counts.
- **Profiles are taken from the workspace root** `Cargo.toml` only; a profile in a dependency's manifest is ignored. You can still override settings for one dependency:

```toml
# Optimize dependencies even in debug builds (useful for image, crypto or
# compression crates that are unbearably slow at opt-level 0):
[profile.dev.package."*"]
opt-level = 2

# Or only one of them:
[profile.dev.package.sha2]
opt-level = 3
```

- `RUSTFLAGS` (environment) and `[build] rustflags` / `[target.<triple>] rustflags` in `.cargo/config.toml` pass raw flags to every `rustc` invocation. Profiles are better for things a profile can express; `RUSTFLAGS` is for the rest (`-C target-cpu`, `-C force-frame-pointers=yes`, linker arguments). Changing `RUSTFLAGS` rebuilds everything.

### Overflow checks: a semantic difference

```rust
// file: overflow/src/main.rs
use std::hint::black_box;

fn main() {
    let x: u8 = black_box(255);
    // Explicit methods say what you mean and behave the same in every profile:
    println!("wrapping:   {}", x.wrapping_add(1));
    println!("checked:    {:?}", x.checked_add(1));
    println!("saturating: {}", x.saturating_add(1));
    println!("overflowing:{:?}", x.overflowing_add(1));
    // The plain operator depends on the profile:
    let y = x + 1;
    println!("plain +:    {y}");
}
```

```toml
# file: overflow/Cargo.toml
[package]
name = "overflow"
version = "0.1.0"
edition = "2024"
```

```console
$ cd overflow
$ cargo run -q --release
wrapping:   0
checked:    None
saturating: 255
overflowing:(0, true)
plain +:    0
$ cargo run -q
wrapping:   0
checked:    None
saturating: 255
overflowing:(0, true)

thread 'main' (<any>) panicked at src/main.rs:12:13:
attempt to add with overflow
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

If your algorithm relies on wrap-around (hashes, checksums, random number generators), use `wrapping_*` or the `std::num::Wrapping<T>` type; then it is correct in every profile. If you want the checks in release too, set `overflow-checks = true` in `[profile.release]`: the cost is usually a few percent.

---

## 3. Measuring time correctly

### `Instant` and the dead-code trap

`std::time::Instant` is a monotonic clock: it never goes backwards, which is what you want for durations. `SystemTime` is wall-clock time and can jump.

The trap: the optimizer removes work whose result is never used, and it computes at compile time anything it can. The following "benchmark" measures nothing.

```rust
// file: timing/src/main.rs
use std::hint::black_box;
use std::time::Instant;

fn sum_of_squares(n: u64) -> u64 {
    (0..n).map(|i| i * i).sum()
}

/// A loop LLVM cannot replace with a formula: each step depends on the last.
fn xorshift_steps(mut x: u64, n: u64) -> u64 {
    for _ in 0..n {
        x ^= x << 13;
        x ^= x >> 7;
        x ^= x << 17;
    }
    x
}

fn main() {
    const N: u64 = 2_000_000;

    // 1. Constant input, result unused: the compiler deletes the call.
    let t = Instant::now();
    let _ = sum_of_squares(N);
    println!("unused result:   {:>10?}", t.elapsed());

    // 2. Constant input, result used: computed at compile time.
    let t = Instant::now();
    let r = sum_of_squares(N);
    println!("constant input:  {:>10?}  result {r}", t.elapsed());

    // 3. black_box on input and output: the call must happen... but LLVM has
    //    turned the loop into the closed formula n(n-1)(2n-1)/6 anyway.
    let t = Instant::now();
    let r = black_box(sum_of_squares(black_box(N)));
    println!("black_box:       {:>10?}  result {r}", t.elapsed());

    // 4. Real, dependent work: now the time grows with N.
    let t = Instant::now();
    let r = black_box(xorshift_steps(black_box(1), black_box(N * 10)));
    println!("dependent loop:  {:>10?}  result {r}", t.elapsed());
}
```

```toml
# file: timing/Cargo.toml
[package]
name = "timing"
version = "0.1.0"
edition = "2024"
```

```console
$ cd timing
$ cargo run -q --release
unused result:   <any>
constant input:  <any>  result 2666664666667000000
black_box:       <any>  result 2666664666667000000
dependent loop:  <any>  result 1988213697293265939
```

In three runs the first three lines took between 30 and 700 **nanoseconds**, which is just the cost of reading the clock: no loop ran at all. The fourth line took about 0.3 s, which is what 20 million dependent steps cost. Two things surprise people here:

- `black_box` on the input was **not enough** to make case 3 do the work, because LLVM recognized the loop as a sum of squares and replaced it with a formula. The function call really happened; the loop just was not there any more. If you benchmark something the compiler can solve symbolically, you measure the formula.
- With `N` much larger (say 100 million), `sum_of_squares` silently **overflows** in release mode and prints a wrong number, while a debug build panics ([section 2](#2-build-profiles-what-each-setting-does)). Benchmarks of wrong code are fast and meaningless; test correctness first.

`std::hint::black_box(x)` returns `x` unchanged, but the optimizer must assume it may have read or changed the value. Wrap **inputs** so they are not constant-folded, and wrap **outputs** (or return them from the benchmark closure) so the work is not deleted. It is a "best effort" hint, not a guarantee, and it has a small cost of its own, so do not put it inside the hottest loop you are measuring.

### Rules for any measurement

- Release build; same machine, same power settings; close other heavy programs. On laptops, CPU frequency scaling and thermal throttling cause ±10% noise easily.
- Run several times and look at the spread, not one number. Report a median or a mean with confidence intervals (Criterion does this for you).
- Warm up: the first run pays for page faults, cache misses and lazy initialization.
- Measure realistic inputs. Branch predictors and caches make tiny inputs look much faster than real ones.
- For whole programs, use `hyperfine` (`hyperfine './old' './new'`), which runs commands many times and compares them statistically. It was not installed on this machine; with `cargo install hyperfine` it is one command away.

---

## 4. Benchmarking with Criterion

[Criterion.rs](https://github.com/bheisler/criterion.rs) is the standard benchmarking library on stable Rust. (The built-in `#[bench]` attribute and `test::Bencher` are still **nightly only**.) Criterion runs each function many times, estimates the time per iteration with statistics, detects outliers, and compares the result with the previous run.

### Setup

Benchmarks live in `benches/`. Each file is its own executable; `harness = false` tells Cargo that the file has its own `main` (generated by `criterion_main!`) instead of the built-in test harness.

```toml
# file: bench/Cargo.toml
[package]
name = "bench"
version = "0.1.0"
edition = "2024"

[dev-dependencies]
criterion = { version = "0.8.2", features = ["html_reports"] }

[[bench]]
name = "strings"
harness = false
```

The code under test lives in the library, so the benchmark (an external crate, like an integration test) can call it:

```rust
// file: bench/src/lib.rs
/// Builds "a, b, c" with a fresh `format!` allocation per word.
pub fn join_with_format(words: &[&str]) -> String {
    let mut out = String::new();
    for (i, w) in words.iter().enumerate() {
        if i > 0 {
            out = format!("{out}, {w}"); // copies the whole string every time: O(n²)
        } else {
            out = w.to_string();
        }
    }
    out
}

/// Same result, one allocation of the right size, appends in place.
pub fn join_with_capacity(words: &[&str]) -> String {
    let len = words.iter().map(|w| w.len()).sum::<usize>() + 2 * words.len().saturating_sub(1);
    let mut out = String::with_capacity(len);
    for (i, w) in words.iter().enumerate() {
        if i > 0 {
            out.push_str(", ");
        }
        out.push_str(w);
    }
    out
}

/// The standard library's version, for comparison.
pub fn join_std(words: &[&str]) -> String {
    words.join(", ")
}
```

```rust
// file: bench/benches/strings.rs
use std::hint::black_box;
use std::time::Duration;

use bench::{join_std, join_with_capacity, join_with_format};
use criterion::{BatchSize, BenchmarkId, Criterion, Throughput, criterion_group, criterion_main};

fn words(n: usize) -> Vec<&'static str> {
    const W: [&str; 4] = ["alpha", "beta", "gamma", "delta"];
    (0..n).map(|i| W[i % 4]).collect()
}

/// The simplest form: one function, one closure.
fn simple(c: &mut Criterion) {
    let w = words(100);
    c.bench_function("join_std 100", |b| b.iter(|| join_std(black_box(&w))));
}

/// A group compares several implementations over several input sizes.
fn compare(c: &mut Criterion) {
    let mut group = c.benchmark_group("join");
    for n in [10, 100, 1000] {
        let w = words(n);
        // Report elements per second as well as time per iteration.
        group.throughput(Throughput::Elements(n as u64));
        group.bench_with_input(BenchmarkId::new("format", n), &w, |b, w| {
            b.iter(|| join_with_format(black_box(w)))
        });
        group.bench_with_input(BenchmarkId::new("capacity", n), &w, |b, w| {
            b.iter(|| join_with_capacity(black_box(w)))
        });
        group.bench_with_input(BenchmarkId::new("std", n), &w, |b, w| {
            b.iter(|| join_std(black_box(w)))
        });
    }
    group.finish();
}

/// When the routine consumes or mutates its input, build a fresh input for
/// every iteration with iter_batched; only the routine is timed.
fn batched(c: &mut Criterion) {
    let data: Vec<u32> = (0..10_000u32).map(|i| i.wrapping_mul(2_654_435_761)).collect();
    c.bench_function("sort_unstable 10k", |b| {
        b.iter_batched(
            || data.clone(),          // setup: not timed
            |mut v| {
                v.sort_unstable();    // timed
                v                     // returned, so it is dropped outside the timing
            },
            BatchSize::SmallInput,
        )
    });
}

criterion_group! {
    name = benches;
    // Shorter runs than the default (3 s warm-up, 5 s measurement) for this guide.
    config = Criterion::default()
        .warm_up_time(Duration::from_millis(500))
        .measurement_time(Duration::from_secs(2));
    targets = simple, compare, batched
}
criterion_main!(benches);
```

`cargo bench` builds with the `bench` profile (which inherits `release`) and runs every benchmark target **and** the library's unit tests in benchmark mode. Pass `--bench NAME` to run one benchmark file. Arguments after `--` go to Criterion; a plain word is a **filter** (a regular expression matched against the benchmark ids).

```console
$ cd bench
$ cargo bench -q --bench strings -- --list
join_std 100: benchmark

join/format/10: benchmark
join/capacity/10: benchmark
join/std/10: benchmark
join/format/100: benchmark
join/capacity/100: benchmark
join/std/100: benchmark
join/format/1000: benchmark
join/capacity/1000: benchmark
join/std/1000: benchmark

sort_unstable 10k: benchmark

$ cargo bench -q --bench strings -- 'join/.*/1000'
...
join/format/1000        time:   [<any>]
                        thrpt:  [<any>]
...
join/capacity/1000      time:   [<any>]
                        thrpt:  [<any>]
...
join/std/1000           time:   [<any>]
                        thrpt:  [<any>]
...
```

How to read a result line: `time: [low  estimate  high]` is a 95% confidence interval for the time of **one iteration**; the middle number is the best estimate. `thrpt` is the same converted to throughput. "Found N outliers" lists measurements far from the others (a background process, an interrupt); a few are normal, many mean a noisy machine.

On this machine one run gave: `format` ≈ 3.8 µs, `capacity` ≈ 0.9 µs and `std` ≈ 0.2 µs for 10 words, but `format` ≈ 2.3 ms against `std` ≈ 20 µs for 1000 words. The quadratic `format!` loop is 20× slower at 10 words and over 100× slower at 1000, and the gap keeps growing with `n`. This is the typical shape of an allocation problem: barely visible in small tests, dominant in production.

### Baselines: comparing before and after

Criterion stores every run in `target/criterion/` and automatically compares with the previous run. For deliberate before/after comparisons, name a **baseline**:

```console
$ cd bench
$ cargo bench -q --bench strings -- --save-baseline before 'join/(capacity|std)/1000'
...
join/capacity/1000      time:   [<any>]
                        thrpt:  [<any>]
...
join/std/1000           time:   [<any>]
                        thrpt:  [<any>]
...
```

Now change the implementation. Here, version 2 forgets the capacity and lets the `String` grow by doubling:

```rust
// file: bench/src/lib.rs
pub fn join_with_format(words: &[&str]) -> String {
    let mut out = String::new();
    for (i, w) in words.iter().enumerate() {
        if i > 0 {
            out = format!("{out}, {w}");
        } else {
            out = w.to_string();
        }
    }
    out
}

/// Version 2: no with_capacity any more, the String reallocates as it grows.
pub fn join_with_capacity(words: &[&str]) -> String {
    let mut out = String::new();
    for (i, w) in words.iter().enumerate() {
        if i > 0 {
            out.push_str(", ");
        }
        out.push_str(w);
    }
    out
}

pub fn join_std(words: &[&str]) -> String {
    words.join(", ")
}
```

```console
$ cd bench
$ cargo bench -q --bench strings -- --baseline before 'join/(capacity|std)/1000'
...
join/capacity/1000      time:   [<any>]
                        thrpt:  [<any>]
                 change:
                        time:   [<any>] (p = <any>)
                        thrpt:  [<any>]
...
join/std/1000           time:   [<any>]
                        thrpt:  [<any>]
                 change:
                        time:   [<any>] (p = <any>)
                        thrpt:  [<any>]
...
```

The `change:` block gives the relative difference with its own confidence interval and a p-value; the line below it says "Performance has regressed", "Performance has improved", "No change in performance detected" or "Change within noise threshold".

The filter also runs `join/std/1000`, whose code did **not** change. It is a **control**: if the control moves, the machine moved. While this guide was written, the machine was busy compiling other projects, and the results were instructive. In one pair of runs, `capacity` "regressed" by +60% (p = 0.00), and the untouched `std` "improved" by −64% (p = 0.00). In the next pair, `capacity` (the same change again) "improved" by −18% and `std` showed "No change". Both "significant" results were noise. Criterion's statistics assume the machine is the same between runs; they cannot detect that a compiler was running in the background. Measure on a quiet machine, repeat the comparison, and always keep a control benchmark. (The true effect of dropping `with_capacity` here is small: doubling reallocation is amortized O(1) per push.)

Criterion's most useful options:

| Command | Effect |
|---|---|
| `cargo bench --bench strings` | run one benchmark file |
| `cargo bench -- FILTER` | run benchmarks whose id matches the regex |
| `-- --list` | list benchmark ids |
| `-- --save-baseline NAME` / `-- --baseline NAME` | save / compare with a named baseline |
| `-- --load-baseline NEW --baseline OLD` | compare two saved baselines without running |
| `-- --warm-up-time 1 --measurement-time 3 --sample-size 50` | shorter or longer runs |
| `-- --profile-time 10` | run the routine for 10 s without analysis (for a profiler) |
| `-- --noplot` | skip plot generation |
| `cargo test --benches` | run each benchmark once as a test (fast; good in CI) |

With the `html_reports` feature, `target/criterion/report/index.html` shows plots of each benchmark's distribution and of the comparison between runs.

Other `Bencher` methods: `iter_with_large_drop` (the output is dropped outside the timing), `iter_custom(|iters| -> Duration)` (you measure yourself, for example a multi-threaded routine or a GPU call), and `to_async(executor)` with the `async_tokio` feature for async code. `BenchmarkGroup` also has `sample_size`, `measurement_time`, `noise_threshold`, `significance_level` and `sampling_mode(SamplingMode::Flat)` for very long routines.

### Pitfalls with `cargo bench`

The most common surprise: options after `--` reach **every** benchmark binary, including the library's unit-test harness, which does not understand Criterion's options:

```console
$ cd bench
$ cargo bench -q -- --warm-up-time 1 'join/std/10$'
error: Unrecognized option: 'warm-up-time'
error: bench failed, to rerun pass `--lib`
```

Fix it with `--bench strings`, or with `bench = false` in the `[lib]` section of `Cargo.toml` so the library's tests are not run as benchmarks.

Other things to know:

- **Benchmarks only see the public API** of your crate, like integration tests. Benchmark private functions through a public wrapper, or make the module `pub` behind a `bench` feature.
- **Do not benchmark in debug.** `cargo bench` already uses the `bench` profile; `cargo test --benches` uses `test` (debug) and is only a smoke test.
- **Divan** (`divan` 0.1.21) is a newer alternative with attribute-based benchmarks (`#[divan::bench(args = [10, 100])]`), allocation counting and a compact table output. **iai-callgrind / gungraun** count instructions with Valgrind instead of measuring time, which is deterministic and well suited to CI. Neither was used here.

---

## 5. Profiling: finding the hot spots

A benchmark tells you *how long*; a **profiler** tells you *where*. A sampling profiler interrupts the program thousands of times per second and records the call stack; functions that appear in many samples are where the time goes.

### Preparing the binary

- Profile a **release** build with debug line tables: the `profiling` profile from [section 2](#2-build-profiles-what-each-setting-does) (`debug = "line-tables-only"`), or `CARGO_PROFILE_RELEASE_DEBUG=line-tables-only cargo build --release`.
- For reliable call stacks, keep frame pointers: `RUSTFLAGS="-C force-frame-pointers=yes"`. (The standard library is pre-built; its frames are walked with DWARF unwind information instead.)
- Symbol names are mangled with the v0 scheme or legacy `_ZN...E`; all current profilers demangle Rust names.

### The tools

| Tool | Platform | Command |
|---|---|---|
| `perf` + flamegraph | Linux | `perf record -g --call-graph dwarf ./prog`, `perf report` |
| `cargo flamegraph` (crate `flamegraph` 0.6.15) | Linux, macOS | `cargo flamegraph --profile profiling --bin prog` → `flamegraph.svg` |
| `samply` | Linux, macOS, Windows | `samply record ./prog` (opens the Firefox Profiler UI) |
| Instruments | macOS | Xcode's Time Profiler, Allocations |
| Visual Studio / WPA, VTune, AMD uProf | Windows, Intel, AMD | GUI |
| `valgrind --tool=callgrind` / `cachegrind` | Linux | instruction counts, cache simulation |
| `heaptrack`, `dhat` crate | Linux / any | allocation profiling |

None of `perf`, `samply` or `valgrind` were installed on this machine (installing them needs root), so this guide shows how they are used but did not run them:

```console
$ # skip-test
$ cargo build --profile profiling
$ perf record -F 4999 -g --call-graph dwarf ./target/profiling/profiles
$ perf report --no-children --sort symbol
$ cargo install flamegraph
$ cargo flamegraph --profile profiling --bin profiles   # writes flamegraph.svg
```

How to read a **flame graph**: the x axis is *not* time; it is the share of samples, sorted alphabetically. Each box is a function; the boxes above it are the functions it called. A **wide box** is where time goes. Look for wide plateaus at the top (functions doing the work themselves) and for unexpected names: `alloc::raw_vec::finish_grow` (growing vectors), `__memmove` (copying), `core::fmt` (formatting), `<SipHasher13 as Hasher>::write` (hashing), `pthread_mutex_lock` (lock contention).

### Profiling without a profiler: counting allocations

Allocation counts are deterministic, need no tools, and often explain a slow program. Wrap the system allocator in a `#[global_allocator]` that counts calls (custom allocators in general are in [guide 06](06-unsafe-ffi-macros.md)):

```rust
// file: allocs/src/counting.rs
use std::alloc::{GlobalAlloc, Layout, System};
use std::sync::atomic::{AtomicUsize, Ordering::Relaxed};

/// Wraps the system allocator and counts allocations and bytes.
pub struct Counting;

static ALLOCS: AtomicUsize = AtomicUsize::new(0);
static BYTES: AtomicUsize = AtomicUsize::new(0);

unsafe impl GlobalAlloc for Counting {
    unsafe fn alloc(&self, layout: Layout) -> *mut u8 {
        ALLOCS.fetch_add(1, Relaxed);
        BYTES.fetch_add(layout.size(), Relaxed);
        // SAFETY: we forward the caller's contract to the system allocator.
        unsafe { System.alloc(layout) }
    }
    unsafe fn dealloc(&self, ptr: *mut u8, layout: Layout) {
        // SAFETY: same contract.
        unsafe { System.dealloc(ptr, layout) }
    }
    unsafe fn realloc(&self, ptr: *mut u8, layout: Layout, new_size: usize) -> *mut u8 {
        ALLOCS.fetch_add(1, Relaxed); // count a reallocation as an allocation
        BYTES.fetch_add(new_size, Relaxed);
        // SAFETY: same contract.
        unsafe { System.realloc(ptr, layout, new_size) }
    }
}

/// Runs `f` and returns its result with (allocations, bytes allocated).
pub fn measure<R>(f: impl FnOnce() -> R) -> (R, usize, usize) {
    let (a0, b0) = (ALLOCS.load(Relaxed), BYTES.load(Relaxed));
    let r = f();
    (r, ALLOCS.load(Relaxed) - a0, BYTES.load(Relaxed) - b0)
}
```

```rust
// file: allocs/src/main.rs
mod counting;

use counting::{Counting, measure};
use std::fmt::Write;

#[global_allocator]
static GLOBAL: Counting = Counting;

fn main() {
    let words: Vec<String> = (0..1000).map(|i| format!("w{i}")).collect();

    let (s, n, bytes) = measure(|| {
        let mut out = String::new();
        for w in &words {
            out = format!("{out}{w} "); // new String every time
        }
        out.len()
    });
    println!("format! in a loop:    len {s}, {n:>4} allocations, {bytes:>7} bytes");

    let (s, n, bytes) = measure(|| {
        let mut out = String::new();
        for w in &words {
            out.push_str(w); // grows by doubling
            out.push(' ');
        }
        out.len()
    });
    println!("push_str:             len {s}, {n:>4} allocations, {bytes:>7} bytes");

    let (s, n, bytes) = measure(|| {
        let mut out = String::with_capacity(6000);
        for w in &words {
            write!(out, "{w} ").unwrap(); // write! into an existing buffer
        }
        out.len()
    });
    println!("with_capacity+write!: len {s}, {n:>4} allocations, {bytes:>7} bytes");

    let (v, n, _) = measure(|| (0..1000).collect::<Vec<u32>>());
    println!("collect from a range: len {}, {n:>4} allocation (exact size_hint)", v.len());

    let (v, n, _) = measure(|| (0..1000).filter(|i| i % 3 == 0).collect::<Vec<u32>>());
    println!("collect after filter: len {}, {n:>4} allocations (unknown length)", v.len());
}
```

```toml
# file: allocs/Cargo.toml
[package]
name = "allocs"
version = "0.1.0"
edition = "2024"
```

```console
$ cd allocs
$ cargo run -q --release
format! in a loop:    len 4890, 1998 allocations, 7177828 bytes
push_str:             len 4890,   11 allocations,   16376 bytes
with_capacity+write!: len 4890,    1 allocations,    6000 bytes
collect from a range: len 1000,    1 allocation (exact size_hint)
collect after filter: len 334,    8 allocations (unknown length)
```

What the numbers say:

- **`format!` in a loop** made about two allocations per word (`format!` guesses a capacity from its literal pieces, then grows once) and allocated **7 MB in total** to build a 4.9 KB string, because every step copies everything built so far.
- **`push_str`** reallocated only 11 times: a `String` or `Vec` doubles its capacity when it is full (8, 16, 32, … 8192 bytes), so `n` pushes cost O(log n) allocations.
- **`with_capacity`** + `write!` made exactly one allocation. `write!` (from `std::fmt::Write`) formats directly into an existing `String`, without a temporary.
- **`collect`** uses the iterator's `size_hint`: a range knows its exact length, so one allocation; after `filter` the length is unknown and the vector grows from capacity 4 by doubling (4 → 8 → … → 512: eight allocations).

The same idea, with call stacks and a JSON report you can open in a viewer, is packaged in the `dhat` crate (`dhat::Alloc` as global allocator plus `dhat::Profiler::new_heap()` at the start of `main`).

### Build-time profiling

Slow *builds* have their own tools: `cargo build --timings` writes an HTML report of how long each crate took and how well the build was parallelized, and `cargo llvm-lines` shows which generic functions produce the most LLVM IR (see [section 11](#11-inlining-monomorphization-and-code-size) and [guide 04](04-cargo-tooling-testing.md)).

The usual remedies for slow builds, in order of effort: use `cargo check` (or rust-analyzer) while editing and build only to run; set `debug = "line-tables-only"` (or `0`) in `[profile.dev]`; optimize only dependencies in dev (`[profile.dev.package."*"] opt-level = 2`, which is rebuilt rarely); use a faster linker (Rust already uses `rust-lld` by default on `x86_64-unknown-linux-gnu`, as the link commands in [section 16](#16-a-freestanding-x86-64-linux-binary) show; `mold` and `wild` are faster still); cache compiled crates across projects with `sccache`; trim dependency features; and split a large crate into a workspace so changes recompile less.

---

## 6. Reading the generated assembly

You do not need to write assembly to profit from reading it. Five minutes with the output answers questions no benchmark can: *Was this function inlined? Is the loop vectorized? Is the bounds check still inside the loop? Did my `#[inline]` do anything?* (For writing assembly, see `asm!` in [guide 06](06-unsafe-ffi-macros.md) and the [x86-64 assembly series](../x86-64-assembly/README.md).)

Three ways to see it:

1. **`cargo rustc ... -- --emit asm`**: no extra tools; writes the whole crate's assembly to a file (AT&T syntax by default; add `-C llvm-args=-x86-asm-syntax=intel` for Intel syntax).
2. **`cargo asm`** from the `cargo-show-asm` crate: one function at a time, with Rust source lines interleaved, Intel syntax, also LLVM IR (`--llvm`) and MIR (`--mir`).
3. **[Compiler Explorer](https://godbolt.org)** (godbolt.org): paste code, choose `rustc`, add `-C opt-level=3` (and `-C target-cpu=x86-64-v3` if you like) to the compiler options. Mark functions `pub` so they are not removed as unused. Best for sharing a snippet with a colleague.

A small library of kernels to look at (we will come back to them in [section 10](#10-iterators-loops-and-bounds-checks)):

```toml
# file: kernels/Cargo.toml
[package]
name = "kernels"
version = "0.1.0"
edition = "2024"
```

```rust
// file: kernels/src/lib.rs
//! Small functions whose machine code we want to inspect.
//! `#[inline(never)]` makes sure each one is compiled as a real function
//! in this crate (see the note below the first listing).

#[inline(never)]
pub fn add_one(x: u32) -> u32 {
    x.wrapping_add(1)
}

/// Indexing with an unrelated bound `n`: each v[i] needs a check.
#[inline(never)]
pub fn sum_first_n(v: &[u32], n: usize) -> u32 {
    let mut s = 0u32;
    for i in 0..n {
        s = s.wrapping_add(v[i]);
    }
    s
}

/// Indexing up to v.len(): the compiler can prove every index is valid.
#[inline(never)]
pub fn sum_index(v: &[u32]) -> u32 {
    let mut s = 0u32;
    for i in 0..v.len() {
        s = s.wrapping_add(v[i]);
    }
    s
}

/// The iterator version: no index, nothing to check.
#[inline(never)]
pub fn sum_iter(v: &[u32]) -> u32 {
    v.iter().fold(0, |acc, &x| acc.wrapping_add(x))
}

/// Writes through `out` while indexing three slices.
#[inline(never)]
pub fn add_index(out: &mut [u32], a: &[u32], b: &[u32]) {
    for i in 0..out.len() {
        out[i] = a[i].wrapping_add(b[i]);
    }
}

/// Same, but re-slice `a` and `b` to `out.len()` first: one check each, up front.
#[inline(never)]
pub fn add_reslice(out: &mut [u32], a: &[u32], b: &[u32]) {
    let n = out.len();
    let (a, b) = (&a[..n], &b[..n]);
    for i in 0..n {
        out[i] = a[i].wrapping_add(b[i]);
    }
}

/// The iterator version: zip stops at the shortest slice.
#[inline(never)]
pub fn add_zip(out: &mut [u32], a: &[u32], b: &[u32]) {
    for ((o, x), y) in out.iter_mut().zip(a).zip(b) {
        *o = x.wrapping_add(*y);
    }
}

/// A gather: the indexes come from data, nothing can be proven.
#[inline(never)]
pub fn gather_sum(v: &[u32], idx: &[usize]) -> u32 {
    idx.iter().fold(0, |acc, &i| acc.wrapping_add(v[i]))
}

/// A float dot product.
#[inline(never)]
pub fn dot(a: &[f32], b: &[f32]) -> f32 {
    a.iter().zip(b).map(|(x, y)| x * y).sum()
}
```

### With `--emit asm`

```console
$ cd kernels
$ cargo rustc -q --release --lib -- --emit asm=kernels.s -C codegen-units=1
$ grep -c . kernels.s
510
$ awk '/kernels7add_one:/,/cfi_endproc/' kernels.s
_RNvCslENQVNu62fE_7kernels7add_one:
	.cfi_startproc
	leal	1(%rdi), %eax
	retq
.Lfunc_end4:
	.size	_RNvCslENQVNu62fE_7kernels7add_one, .Lfunc_end4-_RNvCslENQVNu62fE_7kernels7add_one
	.cfi_endproc
```

`--emit asm=FILE` needs `-C codegen-units=1`, otherwise each codegen unit produces its own file and the name is ignored. Reading the listing:

- The symbol `_RNvCs…_7kernels7add_one` is the function's **mangled name** in the v0 scheme (`_R` prefix): crate `kernels`, item `add_one`, with a hash that distinguishes crate versions. Tools demangle it to `kernels::add_one`.
- `x.wrapping_add(1)` became one `lea` instruction (`leal 1(%rdi), %eax`: "eax = rdi + 1"): the argument arrives in `rdi`/`edi` and the result goes back in `eax`, as the System V calling convention says. No stack frame, no overhead.
- Lines starting with `.cfi_` describe the stack frame for unwinders and debuggers; they are not instructions.

> **Why `#[inline(never)]`?** Without it, this listing would not even contain `add_one`. Since Rust 1.75 the compiler treats very small functions as **cross-crate inlinable** automatically: their code is generated in the crate that *calls* them, not in the library that defines them. Several of the small kernels above disappear from the library's assembly too. When a function is "missing" from the output, that is usually the reason; `#[inline(never)]` (or calling it from a `pub` function that is not inlined) brings it back.

### With `cargo asm`

`cargo-show-asm` (0.2.65 here) was installed with `cargo install cargo-show-asm`. It builds the crate in release mode and prints one function, in Intel syntax, with the corresponding source lines when you pass `--rust`:

```console
$ cd kernels
$ cargo asm -q --lib kernels::sum_iter

.section .text.kernels::sum_iter,"ax",@progbits
	.globl	kernels::sum_iter
	.prefalign	4, .Lfunc_end6, nop
.type	kernels::sum_iter,@function
kernels::sum_iter:
	.cfi_startproc
	test rsi, rsi
	je .LBB6_1
	cmp rsi, 8
	jae .LBB6_5
	xor ecx, ecx
	xor eax, eax
	jmp .LBB6_4
.LBB6_1:
	xor eax, eax
	ret
.LBB6_5:
	movabs rcx, 2305843009213693944
	and rcx, rsi
	lea rax, [4*rsi]
	and rax, -32
	pxor xmm0, xmm0
	xor edx, edx
	pxor xmm1, xmm1
	.p2align	4
.LBB6_6:
	movdqu xmm2, xmmword ptr [rdi + rdx]
	paddd xmm1, xmm2
	movdqu xmm2, xmmword ptr [rdi + rdx + 16]
	paddd xmm0, xmm2
	add rdx, 32
	cmp rax, rdx
	jne .LBB6_6
	paddd xmm0, xmm1
	pshufd xmm1, xmm0, 238
	paddd xmm1, xmm0
	pshufd xmm0, xmm1, 85
	paddd xmm0, xmm1
	movd eax, xmm0
	jmp .LBB6_8
.LBB6_4:
	add eax, dword ptr [rdi + 4*rcx]
	inc rcx
.LBB6_8:
	cmp rsi, rcx
	jne .LBB6_4
	ret
```

(`cargo asm` prints an empty line on stderr first.) This is a textbook **auto-vectorized** loop, and it is worth reading once in detail:

- `test rsi, rsi` / `je`: `rsi` holds the slice length (a `&[u32]` arrives as two registers, pointer in `rdi`, length in `rsi`). Empty slice: return 0.
- `cmp rsi, 8` / `jae`: with 8 or more elements, use the vector loop `.LBB6_6`; otherwise only the scalar loop `.LBB6_4`.
- The vector loop loads 16 bytes at a time (`movdqu`: unaligned load of an `xmm` register = 4 × `u32`) and adds them with `paddd` (packed add of 32-bit integers). It keeps **two** accumulators (`xmm0`, `xmm1`), so it processes 8 elements per iteration and the two additions can run in parallel.
- After the loop, `pshufd` + `paddd` add the lanes of the vector together (a horizontal reduction), and `movd` moves the result to `eax`.
- `.LBB6_4` is the scalar loop for the remaining 0–7 elements.
- No `panic_bounds_check` anywhere: the iterator cannot go out of bounds.

The loop uses SSE2 (`xmm`, 128 bits) because that is all the x86-64 baseline guarantees. [Section 7](#7-target-cpu-target-features-and-pgo) shows the AVX2 version.

Useful `cargo asm` options:

| Option | Shows |
|---|---|
| `cargo asm --lib` | the list of functions it can show |
| `cargo asm --lib PATH::fn` or `cargo asm --lib fn 0` | one function (by path or by index in the list) |
| `--rust` | interleave the Rust source lines |
| `--llvm` / `--mir` / `--mca` | LLVM IR / MIR / llvm-mca throughput analysis |
| `--target-cpu native` | as if built with `-C target-cpu=native` |
| `--bin NAME`, `--example NAME`, `--test NAME` | other targets |

### What to look for

| You see | It means |
|---|---|
| `call ...panic_bounds_check` inside a loop | a bounds check that was not removed |
| `xmm` registers with `ps`/`pd`/`d`/`q` packed instructions (`addps`, `paddd`, `vmulps`) | SIMD, the loop was vectorized; `ymm` = 256-bit AVX |
| `ss`/`sd` scalar instructions (`addss`, `mulsd`) | scalar floating point |
| `call` to a small function you expected inlined | no inlining: cross-crate without LTO or `#[inline]`, or too big |
| `call ...__rust_alloc` / `__rust_dealloc` | heap allocation |
| `call ...memcpy` | a large copy (big structs passed by value, `clone`) |
| `lock` prefixed instructions (`lock xadd`) | atomics: `Arc` clone/drop, atomic counters |
| a loop body repeated 4 or 8 times | loop unrolling |

---

## 7. Target CPU, target features and PGO

### `target-cpu` and target features

By default `rustc` compiles for the **baseline** of the target: for `x86_64-unknown-linux-gnu` that is the original 2003 x86-64 instruction set, with SSE2 as the newest vector extension. The binary runs on every x86-64 CPU, but cannot use AVX2, FMA, BMI2 or POPCNT unless you ask.

```console
$ rustc --print cfg | grep target_feature
target_feature="fxsr"
target_feature="sse"
target_feature="sse2"
$ rustc --print cfg -C target-cpu=native | grep -c target_feature
26
$ rustc --print cfg -C target-cpu=x86-64-v3 | grep target_feature | tr '\n' ' '
target_feature="avx" target_feature="avx2" target_feature="bmi1" target_feature="bmi2" target_feature="cmpxchg16b" target_feature="f16c" target_feature="fma" target_feature="fxsr" target_feature="lzcnt" target_feature="movbe" target_feature="popcnt" target_feature="sse" target_feature="sse2" target_feature="sse3" target_feature="sse4.1" target_feature="sse4.2" target_feature="ssse3" target_feature="xsave"
$ rustc --print target-cpus | grep -E 'native|x86-64-v'
    native                  - Select the CPU of the current host (currently skylake).
    x86-64-v2
    x86-64-v3
    x86-64-v4
```

(LLVM reports this Coffee Lake CPU as `skylake`: same core design.)

| Option | Effect | Runs on |
|---|---|---|
| (nothing) | x86-64 baseline (SSE2) | every x86-64 CPU |
| `-C target-cpu=x86-64-v2` | + SSE3/SSSE3/SSE4.1/4.2, POPCNT | 2009+ (Nehalem, Bulldozer) |
| `-C target-cpu=x86-64-v3` | + AVX, AVX2, BMI1/2, FMA, F16C, LZCNT, MOVBE | 2013+ Intel (Haswell), 2015+ AMD (Excavator); a common choice for servers |
| `-C target-cpu=x86-64-v4` | + AVX-512 F/BW/CD/DQ/VL | AVX-512 CPUs only (not this one) |
| `-C target-cpu=native` | everything this CPU has, tuned for it | this CPU model and newer, only |
| `-C target-feature=+avx2,+fma` | add individual features, keep the baseline tuning | CPUs with those features |

A binary built for a feature the CPU lacks dies with `SIGILL` (illegal instruction) the first time it executes such an instruction: often not at start-up, but in the middle of a run. For software you distribute, either build for a conservative level and use **runtime detection** for hot spots ([section 12](#12-simd)), or ship several builds.

Set it for a project in `.cargo/config.toml` (not in `Cargo.toml`: profiles cannot set `target-cpu`):

```toml
# .cargo/config.toml
[build]
rustflags = ["-C", "target-cpu=native"]

# or per target triple:
[target.x86_64-unknown-linux-gnu]
rustflags = ["-C", "target-cpu=x86-64-v3"]
```

The effect on a vectorizable loop, seen with `cargo asm`:

```console
$ cd kernels
$ cargo asm -q --lib kernels::add_zip 2>/dev/null | grep -c xmm
8
$ cargo asm -q --lib kernels::add_zip --target-cpu native 2>/dev/null | grep -c ymm
12
```

With the baseline the vector loop uses 128-bit `xmm` registers (SSE2: 4 × `u32` per instruction); with `native` it uses 256-bit `ymm` registers (AVX2: 8 × `u32`).

### Profile-guided optimization (PGO)

The optimizer guesses which branches are likely, which functions are hot, and what to inline. **PGO** replaces guesses with facts: you build an instrumented binary, run it on representative input, then rebuild using the recorded profile. Typical gains are 5–20% on branchy code (parsers, interpreters, compilers: `rustc` itself is built with PGO); little on tight numeric loops.

The steps with plain Cargo (the `llvm-profdata` tool comes from the `llvm-tools` rustup component: `rustup component add llvm-tools`):

```rust
// file: pgo/src/main.rs
use std::hint::black_box;
use std::time::Instant;

/// A tiny stack-machine interpreter: a typical PGO beneficiary,
/// because the hot path through the `match` depends on the program it runs.
#[derive(Clone, Copy)]
enum Op {
    Push(i64),
    Add,
    Mul,
    Swap,
    Drop,
    JumpIfNonZero(usize),
    Dec,
    Halt,
}

fn run(program: &[Op]) -> i64 {
    let mut stack: Vec<i64> = Vec::with_capacity(16);
    let mut pc = 0;
    loop {
        match program[pc] {
            Op::Push(v) => stack.push(v),
            Op::Add => {
                let (b, a) = (stack.pop().unwrap(), stack.pop().unwrap());
                stack.push(a.wrapping_add(b));
            }
            Op::Mul => {
                let (b, a) = (stack.pop().unwrap(), stack.pop().unwrap());
                stack.push(a.wrapping_mul(b));
            }
            Op::Swap => {
                let n = stack.len();
                stack.swap(n - 1, n - 2);
            }
            Op::Drop => {
                stack.pop();
            }
            Op::JumpIfNonZero(target) => {
                if *stack.last().unwrap() != 0 {
                    pc = target;
                    continue;
                }
            }
            Op::Dec => *stack.last_mut().unwrap() -= 1,
            Op::Halt => return stack[0],
        }
        pc += 1;
    }
}

fn main() {
    // acc = 1; counter = N; loop { acc = acc * 3 + 1; counter -= 1 } while counter != 0
    let n: i64 = black_box(30_000_000);
    let program = [
        Op::Push(1),             // 0: acc
        Op::Push(n),             // 1: counter
        Op::Swap,                // 2: counter acc
        Op::Push(3),             // 3
        Op::Mul,                 // 4: counter acc*3
        Op::Push(1),             // 5
        Op::Add,                 // 6: counter acc*3+1
        Op::Swap,                // 7: acc counter
        Op::Dec,                 // 8: acc counter-1
        Op::JumpIfNonZero(2),    // 9
        Op::Drop,                // 10: acc
        Op::Halt,                // 11
    ];
    let t = Instant::now();
    let result = run(black_box(&program));
    println!("result {result} in {:.2?}", t.elapsed());
}
```

```toml
# file: pgo/Cargo.toml
[package]
name = "pgo"
version = "0.1.0"
edition = "2024"
```

```console
$ cd pgo
$ cargo run -q --release
result 781483654502318337 in <any>
$ RUSTFLAGS="-Cprofile-generate=$PWD/pgo-data" cargo run -q --release
result 781483654502318337 in <any>
$ ls pgo-data | sed 's/[0-9]\+/N/g'
default_N_N.profraw
$ $(rustc --print sysroot)/lib/rustlib/x86_64-unknown-linux-gnu/bin/llvm-profdata merge -o merged.profdata pgo-data
$ RUSTFLAGS="-Cprofile-use=$PWD/merged.profdata" cargo run -q --release
result 781483654502318337 in <any>
```

What happened: the first build is normal. The second build is **instrumented**: it runs more slowly and, at exit, writes raw counters (how often each branch and function ran) into `pgo-data/*.profraw`. `llvm-profdata merge` combines the raw files into one `.profdata` file. The last build reads it and lays out the code for the measured behavior.

An honest result: for this interpreter the PGO build was **not measurably faster** on this machine. Alternating the two binaries five times each gave about 0.80–0.83 s for both whenever the machine was quiet (and 1.4–1.7 s for both when other builds were running). The loop is small, the `match` compiles to a jump table either way, and the branch predictor learns the 8-instruction program quickly. PGO pays off on **large** programs with many cold paths, where it can move rarely used code away from the hot path and inline the right calls: compilers, databases, parsers, web servers. Measure on your own program before adding the extra build step.

Things to know about PGO:

- The paths in `-Cprofile-generate` and `-Cprofile-use` should be **absolute**, because `rustc` runs in different directories for different crates.
- The profile must match the source: after code changes, regenerate it (stale profiles are partly ignored, with warnings `-Wbackend-plugin`).
- **Training data must be representative.** A profile recorded on toy input optimizes for toy input.
- `cargo pgo` (crate `cargo-pgo` 0.3.0) automates the steps (`cargo pgo build`, `cargo pgo optimize`) and also supports **BOLT**, a post-link optimizer that reorders machine code for better instruction-cache use. BOLT needs `llvm-bolt`, which was not installed here.
- Changing `RUSTFLAGS` invalidates the build cache: everything is recompiled, including dependencies.

---

## 8. Memory layout

Every type has a **size** (bytes it occupies, always a multiple of its alignment) and an **alignment** (its address must be a multiple of this). `std::mem::size_of::<T>()` and `align_of::<T>()` tell you both; `std::mem::offset_of!(Type, field)` gives a field's offset.

Why care? Smaller types mean more values per cache line (64 bytes), fewer cache misses, less memory traffic and smaller `Vec`s. And when talking to C, hardware or a file format, the layout must be exactly right.

### Primitive sizes, pointers and fat pointers

```rust
// file: layout/src/bin/sizes.rs
use std::mem::{align_of, size_of};

macro_rules! show {
    ($($t:ty),* $(,)?) => {
        $( println!("{:<22} size {:>2}  align {}", stringify!($t), size_of::<$t>(), align_of::<$t>()); )*
    };
}

fn main() {
    show!(u8, u16, u32, u64, u128, usize, f32, f64, bool, char, ());
    println!("-- pointers");
    show!(&u8, &[u8], &str, Box<u64>, Box<[u64]>, &dyn std::fmt::Debug, fn(i32) -> i32);
    println!("-- std types");
    show!(String, Vec<u64>, Option<String>, std::rc::Rc<u8>, std::sync::Arc<str>);
    println!("-- arrays and tuples");
    show!([u16; 3], (u8, u32), (u8, u32, u8), [u8; 0]);
}
```

```toml
# file: layout/Cargo.toml
[package]
name = "layout"
version = "0.1.0"
edition = "2024"
```

```console
$ cd layout
$ cargo run -q --bin sizes
u8                     size  1  align 1
u16                    size  2  align 2
u32                    size  4  align 4
u64                    size  8  align 8
u128                   size 16  align 16
usize                  size  8  align 8
f32                    size  4  align 4
f64                    size  8  align 8
bool                   size  1  align 1
char                   size  4  align 4
()                     size  0  align 1
-- pointers
&u8                    size  8  align 8
&[u8]                  size 16  align 8
&str                   size 16  align 8
Box<u64>               size  8  align 8
Box<[u64]>             size 16  align 8
&dyn std::fmt::Debug   size 16  align 8
fn(i32) -> i32         size  8  align 8
-- std types
String                 size 24  align 8
Vec<u64>               size 24  align 8
Option<String>         size 24  align 8
std::rc::Rc<u8>        size  8  align 8
std::sync::Arc<str>    size 16  align 8
-- arrays and tuples
[u16; 3]               size  6  align 2
(u8, u32)              size  8  align 4
(u8, u32, u8)          size  8  align 4
[u8; 0]                size  0  align 1
```

What to notice:

- `bool` is one byte, but only the values 0 and 1 are valid. `char` is 4 bytes, but only valid Unicode scalar values (up to `0x10FFFF`, minus surrogates) are allowed. These "forbidden" bit patterns matter for niches, below.
- `u128` has alignment 16 on x86-64 (since Rust 1.77, matching C's `__int128`).
- References and `Box` to a **sized** type are one pointer (8 bytes). References to **unsized** types are **fat pointers** of two words: `&[u8]` and `&str` carry the length, `&dyn Trait` carries a pointer to the vtable.
- `String` and `Vec<T>` are three words: pointer, capacity, length. `Arc<str>` is two (pointer and length): a good type for shared, immutable strings.
- `()` and `[u8; 0]` are **zero-sized types** (ZSTs): they take no memory at all. A `Vec<()>` never allocates, and a `HashMap<K, ()>` is how `HashSet<K>` is implemented.

### Padding and field reordering

```rust
// file: layout/src/bin/padding.rs
use std::mem::{offset_of, size_of};

#[allow(dead_code)]
struct RustLayout {
    a: u8,
    b: u64,
    c: u8,
    d: u32,
}

#[allow(dead_code)]
#[repr(C)]
struct CLayout {
    a: u8,
    b: u64,
    c: u8,
    d: u32,
}

#[allow(dead_code)]
#[repr(C)]
struct CLayoutSorted {
    b: u64, // largest alignment first: minimal padding even with repr(C)
    d: u32,
    a: u8,
    c: u8,
}

fn main() {
    println!("default (Rust) layout: size {}", size_of::<RustLayout>());
    println!(
        "  offsets: a={} b={} c={} d={}",
        offset_of!(RustLayout, a),
        offset_of!(RustLayout, b),
        offset_of!(RustLayout, c),
        offset_of!(RustLayout, d)
    );
    println!("repr(C) layout:        size {}", size_of::<CLayout>());
    println!(
        "  offsets: a={} b={} c={} d={}",
        offset_of!(CLayout, a),
        offset_of!(CLayout, b),
        offset_of!(CLayout, c),
        offset_of!(CLayout, d)
    );
    println!("repr(C), sorted:       size {}", size_of::<CLayoutSorted>());
}
```

```console
$ cd layout
$ cargo run -q --bin padding
default (Rust) layout: size 16
  offsets: a=12 b=0 c=13 d=8
repr(C) layout:        size 24
  offsets: a=0 b=8 c=16 d=20
repr(C), sorted:       size 16
```

- With the **default representation** (`repr(Rust)`), the compiler may reorder fields. It sorts them to minimize padding, so 14 bytes of data fit in 16. The order is **not guaranteed** and may change between compiler versions; never depend on it (no casting to bytes, no `transmute` between "identical" structs).
- **`#[repr(C)]`** keeps the declaration order and C's rules: each field at the next multiple of its alignment, total size rounded up to the struct's alignment. Here: `a` at 0, 7 bytes of padding, `b` at 8, `c` at 16, 3 bytes of padding, `d` at 20, size 24. Required for FFI ([guide 06](06-unsafe-ffi-macros.md)), memory-mapped hardware and binary file formats.
- With `repr(C)` you can still get the compact size by ordering fields from largest to smallest alignment yourself.

### `repr(packed)`, `repr(align)` and `repr(transparent)`

```rust
// file: layout/src/bin/reprs.rs
use std::mem::{align_of, size_of};

/// No padding at all: fields may be misaligned.
#[repr(C, packed)]
#[derive(Clone, Copy)]
struct PackedHeader {
    tag: u8,
    length: u32,
    checksum: u16,
}

/// Alignment raised to a cache line: two of these never share a line.
#[repr(align(64))]
#[allow(dead_code)]
struct CacheAligned {
    counter: u64,
}

/// Same layout and ABI as the single non-zero-sized field: a free newtype
/// that can also be passed to C in place of a u32.
#[repr(transparent)]
#[derive(Clone, Copy, Debug)]
struct Meters(u32);

fn main() {
    println!("PackedHeader: size {} align {}", size_of::<PackedHeader>(), align_of::<PackedHeader>());
    println!("CacheAligned: size {} align {}", size_of::<CacheAligned>(), align_of::<CacheAligned>());
    println!("Meters:       size {} align {}", size_of::<Meters>(), align_of::<Meters>());

    let h = PackedHeader { tag: 7, length: 1000, checksum: 0xBEEF };
    // Reading a packed field BY VALUE is fine: the compiler emits an unaligned load.
    let len = h.length;
    // Copy into a local before formatting (format! takes references).
    let checksum = h.checksum;
    println!("tag {} length {len} checksum {checksum:#x}", h.tag);
    // A reference to a packed field would be a misaligned reference: refused.
    // let r = &h.length;  // error[E0793]: reference to packed field is unaligned
    let p = &raw const h.length; // a raw pointer is allowed...
    // SAFETY: p points to a valid (possibly unaligned) u32.
    let v = unsafe { p.read_unaligned() }; // ...and must be read with read_unaligned
    println!("via raw pointer: {v}");

    let m = Meters(5);
    let raw: u32 = m.0;
    println!("{m:?} -> {raw}");
}
```

```console
$ cd layout
$ cargo run -q --bin reprs
PackedHeader: size 7 align 1
CacheAligned: size 64 align 64
Meters:       size 4 align 4
tag 7 length 1000 checksum 0xbeef
via raw pointer: 1000
Meters(5) -> 5
```

If you uncomment the reference line, the compiler refuses:

```rust
// file: packed-ref/src/main.rs
#[repr(C, packed)]
struct PackedHeader {
    tag: u8,
    length: u32,
}

fn main() {
    let h = PackedHeader { tag: 7, length: 1000 };
    let r = &h.length; // ❌
    println!("{} {r}", h.tag);
}
```

```toml
# file: packed-ref/Cargo.toml
[package]
name = "packed-ref"
version = "0.1.0"
edition = "2024"
```

```console
$ cd packed-ref
$ cargo build -q
error[E0793]: reference to field of packed struct is unaligned
  --> src/main.rs:10:13
   |
10 |     let r = &h.length; // ❌
   |             ^^^^^^^^^
   |
   = note: this struct is 1-byte aligned, but the type of this field may require higher alignment
   = note: creating a misaligned reference is undefined behavior (even if that reference is never dereferenced)
   = help: copy the field contents to a local variable, or replace the reference with a raw pointer and use `read_unaligned`/`write_unaligned` (loads and stores via `*p` must be properly aligned even when using raw pointers)

For more information about this error, try `rustc --explain E0793`.
error: could not compile `packed-ref` (bin "packed-ref") due to 1 previous error
```

On x86-64 a misaligned load is merely slower; on some architectures it traps; and for the compiler a misaligned reference is **undefined behavior** in every case, because it assumes references are aligned. Use `packed` only for wire formats, and copy fields out by value.

| Attribute | Effect | Typical use |
|---|---|---|
| (none) = `repr(Rust)` | compiler chooses order and padding | everything else |
| `repr(C)` | C layout, declaration order | FFI, hardware, file formats |
| `repr(C, packed)` / `repr(packed(N))` | no padding / at most N alignment | wire formats; avoid references to fields |
| `repr(align(N))` | alignment at least N (power of two) | cache lines (avoid **false sharing**, see [guide 05](05-concurrency-and-async.md)), SIMD buffers, DMA |
| `repr(transparent)` | same layout and ABI as the one non-zero-sized field | newtypes passed through FFI, `#[repr(transparent)] struct Wrapper(T)` casts |
| `repr(u8)`, `repr(i32)`, … on an enum | the discriminant has that integer type | C-compatible enums, compact tags |

### Enum layout and the niche optimization

An enum needs room for its largest variant plus a **tag** (the discriminant) saying which variant is active. But if a payload has bit patterns that can never occur (a **niche**), the compiler stores the tag *inside* them and the enum costs nothing extra.

```rust
// file: layout/src/bin/enums.rs
use std::mem::size_of;
use std::num::NonZeroU32;

#[allow(dead_code)]
enum Direction { North, East, South, West } // fieldless: just a tag

#[allow(dead_code)]
#[repr(u32)]
enum Http { Ok = 200, NotFound = 404 } // explicit discriminant type and values

#[allow(dead_code)]
enum Shape {
    Circle(f32),
    Rect(f32, f32),
}

#[allow(dead_code)]
enum Message {
    Quit,
    Text(String), // the String's pointer is never null: a niche
}

#[allow(dead_code)]
enum Fat {
    Small(u8),
    Huge([u8; 1024]),
}

#[allow(dead_code)]
enum Slim {
    Small(u8),
    Huge(Box<[u8; 1024]>),
}

macro_rules! show {
    ($($t:ty),* $(,)?) => {
        $( println!("{:<26} {:>4} bytes", stringify!($t), size_of::<$t>()); )*
    };
}

fn main() {
    show!(Direction, Option<Direction>, Http);
    show!(Shape, Option<Shape>);
    println!("-- niches: Option is free when the payload has an impossible value");
    show!(&u8, Option<&u8>, Box<u8>, Option<Box<u8>>, Vec<u8>, Option<Vec<u8>>);
    show!(u32, Option<u32>, NonZeroU32, Option<NonZeroU32>);
    show!(bool, Option<bool>, Option<Option<bool>>, char, Option<char>);
    show!(Message, Option<Message>);
    println!("-- one big variant makes every value big");
    show!(Fat, Slim);

    // A fieldless enum converts to its discriminant with `as`:
    println!("Http::NotFound as u32 = {}", Http::NotFound as u32);
    println!("Direction::South as u8 = {}", Direction::South as u8);
}
```

```console
$ cd layout
$ cargo run -q --bin enums
Direction                     1 bytes
Option<Direction>             1 bytes
Http                          4 bytes
Shape                        12 bytes
Option<Shape>                12 bytes
-- niches: Option is free when the payload has an impossible value
&u8                           8 bytes
Option<&u8>                   8 bytes
Box<u8>                       8 bytes
Option<Box<u8>>               8 bytes
Vec<u8>                      24 bytes
Option<Vec<u8>>              24 bytes
u32                           4 bytes
Option<u32>                   8 bytes
NonZeroU32                    4 bytes
Option<NonZeroU32>            4 bytes
bool                          1 bytes
Option<bool>                  1 bytes
Option<Option<bool>>          1 bytes
char                          4 bytes
Option<char>                  4 bytes
Message                      24 bytes
Option<Message>              24 bytes
-- one big variant makes every value big
Fat                        1025 bytes
Slim                         16 bytes
Http::NotFound as u32 = 404
Direction::South as u8 = 2
```

Reading the table:

- A **fieldless enum** with up to 256 variants is one byte. `Option<Direction>` is still one byte: the values 4–255 are unused, so `None` takes one of them.
- `#[repr(u32)]` forces the tag to be a `u32`, with the values you chose: useful for C interop and protocol codes.
- **`Shape` is 12 bytes**: the largest variant (`Rect`, two `f32` = 8 bytes) plus a 4-byte tag (padded to the `f32` alignment). `Option<Shape>` is also 12: the tag only uses 0 and 1, so `None` uses 2.
- **References, `Box`, `Vec`, `String`** contain a pointer that can never be null, so `Option<&T>`, `Option<Box<T>>` and `Option<Vec<T>>` are the same size as the payload. `None` is stored as "null pointer". This is guaranteed for `&T`, `&mut T`, `Box<T>`, `NonNull<T>`, `NonZero*` and function pointers, which is why `Option<&T>` and `Option<extern "C" fn()>` can be passed to C as nullable pointers.
- **`Option<u32>` is 8 bytes**: every `u32` bit pattern is valid, so there is no niche and a separate tag is needed (plus padding). `NonZeroU32` (alias for `NonZero<u32>`) gives up the value 0 and gets the niche back: `Option<NonZeroU32>` is 4 bytes. Use it for ids and indexes that start at 1.
- `bool` uses 2 of 256 values, so even `Option<Option<bool>>` fits in one byte. `char` has 1.1 million valid values out of 4 billion, so `Option<char>` is free too.
- **`Message`** uses the niche in `String`'s pointer for `Quit`.
- **`Fat` is 1025 bytes** even when it holds `Small(3)`: every value of an enum is as big as its largest variant. A `Vec<Fat>` of a million mostly-small values takes 1 GB. **Boxing the rare, large variant** (`Slim`) makes every value 16 bytes and moves the big data to the heap only when it exists.

### Seeing a type's layout

`size_of`, `align_of` and `offset_of!` are the stable tools. The nightly compiler can print the layout of every type in a crate (`cargo +nightly rustc -- -Zprint-type-sizes`), including padding and variant sizes; it is the fastest way to find bloated types in a large program. Clippy's `large_enum_variant` lint warns about enums like `Fat` (default threshold: 200 bytes difference).

A useful guard in performance-sensitive code is a compile-time size check, so the type cannot grow by accident:

```rust
// file: layout/src/bin/assert_size.rs
#[allow(dead_code)]
struct Particle {
    pos: [f32; 3],
    vel: [f32; 3],
    id: u32,
    alive: bool,
}

// Fails to compile if someone adds a field and the struct grows.
const _: () = assert!(size_of::<Particle>() == 32);

fn main() {
    println!("Particle is {} bytes, {} per cache line", size_of::<Particle>(), 64 / size_of::<Particle>());
}
```

```console
$ cd layout
$ cargo run -q --bin assert_size
Particle is 32 bytes, 2 per cache line
```

(`size_of` and `align_of` are in the prelude since Rust 1.80, so no `use` is needed.)

---

## 9. Avoiding allocations

A heap allocation costs tens of nanoseconds (more under contention between threads), the memory it returns is often cold in the cache, and the matching `free` costs again. A program that allocates in its inner loop is usually limited by the allocator, not by its own logic. The techniques below remove allocations; the counting allocator from [section 5](#5-profiling-finding-the-hot-spots) proves that they did.

The examples are extra binaries in the `allocs` project. Version 2 of its manifest adds the crates used below:

```toml
# file: allocs/Cargo.toml
[package]
name = "allocs"
version = "0.1.0"
edition = "2024"

[dependencies]
arrayvec = "0.7.9"
bumpalo = { version = "3.20.4", features = ["collections"] }
lasso = "0.7.3"
smallvec = { version = "1.16.6", features = ["union", "const_generics"] }
```

### Capacity and buffer reuse

```rust
// file: allocs/src/bin/reuse.rs
#[path = "../counting.rs"]
mod counting;

use counting::{Counting, measure};
use std::io::{BufRead, Cursor};

#[global_allocator]
static GLOBAL: Counting = Counting;

fn main() {
    let input: String = (0..1000).map(|i| format!("{i},{},{}\n", i * 2, i * 3)).collect();

    // lines(): a new String for every line.
    let (sum, n, _) = measure(|| {
        let mut sum = 0u64;
        for line in Cursor::new(&input).lines() {
            let line = line.unwrap();
            sum += line.split(',').map(|f| f.parse::<u64>().unwrap()).sum::<u64>();
        }
        sum
    });
    println!("lines():               sum {sum}, {n:>4} allocations");

    // read_line into one reused String: clear() keeps the capacity.
    let (sum, n, _) = measure(|| {
        let mut reader = Cursor::new(&input);
        let mut line = String::new();
        let mut sum = 0u64;
        while reader.read_line(&mut line).unwrap() > 0 {
            sum += line.trim_end().split(',').map(|f| f.parse::<u64>().unwrap()).sum::<u64>();
            line.clear();
        }
        sum
    });
    println!("read_line + clear():   sum {sum}, {n:>4} allocations");

    // No reader at all: borrow lines from the input that is already in memory.
    let (sum, n, _) = measure(|| {
        input
            .lines()
            .flat_map(|l| l.split(','))
            .map(|f| f.parse::<u64>().unwrap())
            .sum::<u64>()
    });
    println!("str::lines (borrowed): sum {sum}, {n:>4} allocations");

    // Collecting a temporary Vec per line, versus reusing one.
    let (_, n, _) = measure(|| {
        let mut longest = 0;
        for l in input.lines() {
            let fields: Vec<&str> = l.split(',').collect(); // allocates each time
            longest = longest.max(fields.len());
        }
        longest
    });
    println!("Vec per line:          {n:>4} allocations");
    let (_, n, _) = measure(|| {
        let mut longest = 0;
        let mut fields: Vec<&str> = Vec::new();
        for l in input.lines() {
            fields.clear();
            fields.extend(l.split(',')); // reuses the same buffer
            longest = longest.max(fields.len());
        }
        longest
    });
    println!("one reused Vec:        {n:>4} allocations");

    // retain() filters in place; filter().collect() builds a new Vec.
    let mut v: Vec<u32> = (0..10_000).collect();
    let (_, n, _) = measure(|| v.retain(|x| x % 2 == 0));
    println!("retain:                {n:>4} allocations, len {}", v.len());
    let (w, n, _) = measure(|| v.iter().copied().filter(|x| x % 4 == 0).collect::<Vec<_>>());
    println!("filter+collect:        {n:>4} allocations, len {}", w.len());
}
```

```console
$ cd allocs
$ cargo run -q --release --bin reuse
lines():               sum 2997000, 1000 allocations
read_line + clear():   sum 2997000,    2 allocations
str::lines (borrowed): sum 2997000,    0 allocations
Vec per line:          1000 allocations
one reused Vec:           1 allocations
retain:                   0 allocations, len 5000
filter+collect:          11 allocations, len 2500
```

The rules that follow from this:

- **Reuse buffers across iterations**: `clear()` (on `String`, `Vec`, `HashMap`, `VecDeque`) drops the contents but keeps the capacity. Declare the buffer outside the loop.
- **`with_capacity(n)`** when you know or can estimate the final size; `reserve(n)` before a burst of pushes. `extend` and `collect` reserve automatically when the iterator reports an exact `size_hint`.
- **Borrow instead of copying**: `&str` slices of data you already have (`str::lines`, `split`) cost nothing. `BufRead::lines()` must return owned `String`s, because the reader's buffer is reused.
- **In-place operations**: `retain`, `dedup`, `truncate`, `sort_unstable` (no allocation; `sort` allocates a buffer of n/2 elements), `drain(..)`, `Vec::extend_from_slice`, `String::push_str`.
- `shrink_to_fit()` (or converting into `Box<[T]>` / `Box<str>`) gives back unused capacity for long-lived data. It reallocates, so do it once, not in a loop.
- `format!` always allocates. To build text, `write!` into a reused `String`; to print, write directly to a locked, buffered stdout ([guide 09](09-cli-and-systems-programming.md)).
- `clone()` of a `String`, `Vec` or `HashMap` allocates. Pass `&T`, or share with `Rc<T>`/`Arc<T>` (a clone is a counter increment).

### Small vectors on the stack: `SmallVec`, `ArrayVec`

Many collections are almost always small: the children of a syntax-tree node, the tags of an item, the digits of a number. `SmallVec<[T; N]>` stores up to `N` elements **inline** (inside the value itself, so on the stack or inside the parent struct) and **spills** to the heap only when it grows beyond `N`. `ArrayVec<T, N>` (crate `arrayvec`) never allocates: it has a fixed capacity and pushing beyond it fails. In `no_std` code, `heapless::Vec<T, N>` plays the same role.

```rust
// file: allocs/src/bin/small.rs
#[path = "../counting.rs"]
mod counting;

use arrayvec::ArrayVec;
use counting::{Counting, measure};
use smallvec::{SmallVec, smallvec};

#[global_allocator]
static GLOBAL: Counting = Counting;

/// Decimal digits of n: at most 20 for a u64.
fn digits_vec(mut n: u64) -> Vec<u8> {
    let mut d = Vec::new();
    loop {
        d.push((n % 10) as u8);
        n /= 10;
        if n == 0 {
            return d;
        }
    }
}

fn digits_small(mut n: u64) -> SmallVec<[u8; 8]> {
    let mut d = SmallVec::new();
    loop {
        d.push((n % 10) as u8);
        n /= 10;
        if n == 0 {
            return d;
        }
    }
}

fn digits_array(mut n: u64) -> ArrayVec<u8, 20> {
    let mut d = ArrayVec::new();
    loop {
        d.push((n % 10) as u8); // panics if full; try_push returns an error instead
        n /= 10;
        if n == 0 {
            return d;
        }
    }
}

fn main() {
    let numbers: Vec<u64> = (0..10_000).map(|i| i * 37).collect();

    let (s, n, _) = measure(|| numbers.iter().map(|&x| digits_vec(x).len()).sum::<usize>());
    println!("Vec<u8>:             {s} digits, {n:>5} allocations");
    let (s, n, _) = measure(|| numbers.iter().map(|&x| digits_small(x).len()).sum::<usize>());
    println!("SmallVec<[u8; 8]>:   {s} digits, {n:>5} allocations");
    let (s, n, _) = measure(|| digits_small(u64::MAX).len());
    println!("SmallVec, 20 digits: {s} digits, {n:>5} allocations (spilled to the heap)");
    let (s, n, _) = measure(|| numbers.iter().map(|&x| digits_array(x).len()).sum::<usize>());
    println!("ArrayVec<u8, 20>:    {s} digits, {n:>5} allocations");

    let mut a: ArrayVec<u8, 2> = ArrayVec::new();
    a.push(1);
    a.push(2);
    println!("try_push on a full ArrayVec: {:?}", a.try_push(3).map_err(|e| e.element()));

    let v: SmallVec<[u32; 4]> = smallvec![1, 2, 3];
    println!("{v:?} spilled = {}", v.spilled());
    println!(
        "sizes: Vec<u8> {}, SmallVec<[u8; 8]> {}, SmallVec<[u64; 4]> {}, ArrayVec<u8, 20> {}",
        size_of::<Vec<u8>>(),
        size_of::<SmallVec<[u8; 8]>>(),
        size_of::<SmallVec<[u64; 4]>>(),
        size_of::<ArrayVec<u8, 20>>()
    );
}
```

```console
$ cd allocs
$ cargo run -q --release --bin small
Vec<u8>:             56994 digits, 10000 allocations
SmallVec<[u8; 8]>:   56994 digits,     0 allocations
SmallVec, 20 digits: 20 digits,     2 allocations (spilled to the heap)
ArrayVec<u8, 20>:    56994 digits,     0 allocations
try_push on a full ArrayVec: Err(3)
[1, 2, 3] spilled = false
sizes: Vec<u8> 24, SmallVec<[u8; 8]> 24, SmallVec<[u64; 4]> 40, ArrayVec<u8, 20> 24
```

- With `Vec<u8>`, each call allocated once (the minimum capacity of a `Vec<u8>` is 8 bytes, which fits every number here). With `SmallVec<[u8; 8]>` and `ArrayVec`, **zero** allocations for 10 000 calls.
- `u64::MAX` has 20 digits: the `SmallVec` spilled, allocating 16 bytes and then 32. A `SmallVec` is only a win if the inline size covers the common case.
- `SmallVec<[u8; 8]>` is the same size as a `Vec` (24 bytes) with the `union` feature, which overlaps the inline buffer and the heap pointer. A large inline array makes every value large (`SmallVec<[u64; 4]>` is 40 bytes) and makes moves more expensive.
- `ArrayVec::push` panics when full; `try_push` returns the rejected element in an error. Use it when there is a hard upper bound.

`smallvec` 2.0 is in alpha at the time of writing; 1.x (with `const_generics` and `union` features) is the stable line.

### Arenas: many objects, one lifetime

An **arena** (or region, or bump allocator) hands out memory from big chunks by bumping a pointer, and frees everything at once when the arena is dropped. Allocation is a few instructions; deallocation of individual objects does not exist. Perfect for objects that live and die together: the AST of one compilation, the nodes of one request, the temporaries of one frame in a game.

Two forms are common in Rust:

1. **Index arenas** (standard library only): store objects in a `Vec<T>` and refer to them by index (`usize` or a newtype). No lifetimes, no `unsafe`, easy to serialize, and it sidesteps the borrow checker's difficulty with graphs and parent pointers.
2. **Reference arenas** like `bumpalo` or `typed-arena`: `arena.alloc(value)` returns `&'arena mut T`. Objects can point to each other with plain references that live as long as the arena.

```rust
// file: allocs/src/bin/arena.rs
#[path = "../counting.rs"]
mod counting;

use bumpalo::Bump;
use counting::{Counting, measure};

#[global_allocator]
static GLOBAL: Counting = Counting;

// ---------- 1. Boxed tree: one allocation per node ----------
#[allow(dead_code)]
enum BoxExpr {
    Num(i64),
    Add(Box<BoxExpr>, Box<BoxExpr>),
}

fn build_boxed(depth: u32) -> BoxExpr {
    if depth == 0 {
        BoxExpr::Num(1)
    } else {
        BoxExpr::Add(Box::new(build_boxed(depth - 1)), Box::new(build_boxed(depth - 1)))
    }
}

fn eval_boxed(e: &BoxExpr) -> i64 {
    match e {
        BoxExpr::Num(n) => *n,
        BoxExpr::Add(a, b) => eval_boxed(a) + eval_boxed(b),
    }
}

// ---------- 2. bumpalo: nodes are &'a references into the arena ----------
enum Expr<'a> {
    Num(i64),
    Add(&'a Expr<'a>, &'a Expr<'a>),
}

fn build_bump(arena: &Bump, depth: u32) -> &Expr<'_> {
    if depth == 0 {
        arena.alloc(Expr::Num(1))
    } else {
        let l = build_bump(arena, depth - 1);
        let r = build_bump(arena, depth - 1);
        arena.alloc(Expr::Add(l, r))
    }
}

fn eval(e: &Expr) -> i64 {
    match e {
        Expr::Num(n) => *n,
        Expr::Add(a, b) => eval(a) + eval(b),
    }
}

// ---------- 3. Index arena: a Vec and u32 ids ----------
#[derive(Clone, Copy)]
struct NodeId(u32);

enum Node {
    Num(i64),
    Add(NodeId, NodeId),
}

struct Ast {
    nodes: Vec<Node>,
}

impl Ast {
    fn push(&mut self, n: Node) -> NodeId {
        self.nodes.push(n);
        NodeId(self.nodes.len() as u32 - 1)
    }
    fn build(&mut self, depth: u32) -> NodeId {
        if depth == 0 {
            self.push(Node::Num(1))
        } else {
            let l = self.build(depth - 1);
            let r = self.build(depth - 1);
            self.push(Node::Add(l, r))
        }
    }
    fn eval(&self, id: NodeId) -> i64 {
        match self.nodes[id.0 as usize] {
            Node::Num(n) => n,
            Node::Add(a, b) => self.eval(a) + self.eval(b),
        }
    }
}

fn main() {
    let depth = 14; // 2^15 - 1 = 32767 nodes

    let (v, n, _) = measure(|| eval_boxed(&build_boxed(depth)));
    println!("Box per node:  value {v}, {n:>5} allocations");

    let (v, n, _) = measure(|| {
        let arena = Bump::new();
        let root = build_bump(&arena, depth);
        let v = eval(root);
        println!("  bumpalo used {} KiB in its chunks", arena.allocated_bytes() / 1024);
        v
    }); // the arena and all nodes are freed here, at once
    println!("bumpalo arena: value {v}, {n:>5} allocations");

    let (v, n, _) = measure(|| {
        let mut ast = Ast { nodes: Vec::with_capacity(1 << (depth + 1)) };
        let root = ast.build(depth);
        ast.eval(root)
    });
    println!("index arena:   value {v}, {n:>5} allocation");

    println!(
        "node sizes: BoxExpr {} B, Expr {} B, Node {} B",
        size_of::<BoxExpr>(),
        size_of::<Expr>(),
        size_of::<Node>()
    );
}
```

```console
$ cd allocs
$ cargo run -q --release --bin arena
Box per node:  value 16384, 32766 allocations
  bumpalo used 1022 KiB in its chunks
bumpalo arena: value 16384,    11 allocations
index arena:   value 16384,     1 allocation
node sizes: BoxExpr 16 B, Expr 16 B, Node 16 B
```

- The boxed tree made one allocation per node (32 766). The `bumpalo` arena made **11**: it allocates chunks that double in size and carves the nodes out of them. The index arena made exactly **one** (`Vec::with_capacity`).
- All three node types are 16 bytes. `Expr<'a>` stores `Num` in the niche of its first reference (a reference is never null), so it needs no separate tag.
- Freeing is also different: dropping the boxed tree walks all 32 767 nodes and frees each; dropping the arena frees 11 chunks.

Things to know about `bumpalo`: values allocated with `arena.alloc` are **not dropped** when the arena is freed (their memory is reclaimed, but `Drop::drop` is not called), so do not put types that own other resources (files, `Vec`s from the global heap) into it, or use `bumpalo::boxed::Box` which does drop. With the `collections` feature, `bumpalo::collections::{Vec, String}` grow inside the arena. `typed-arena` (one type per arena) does run destructors. The index arena has one more advantage: `NodeId(u32)` is 4 bytes instead of an 8-byte pointer.

### `Cow`: allocate only when you must

`Cow<'a, B>` ("clone on write") is either `Borrowed(&'a B)` or `Owned(B::Owned)`. A function that *usually* returns its input unchanged but *sometimes* needs a modified copy can return `Cow<str>` and allocate only in the second case.

```rust
// file: allocs/src/bin/cow.rs
#[path = "../counting.rs"]
mod counting;

use counting::{Counting, measure};
use std::borrow::Cow;

#[global_allocator]
static GLOBAL: Counting = Counting;

/// Escapes &, < and > for HTML. Most inputs contain none of them.
fn escape_html(s: &str) -> Cow<'_, str> {
    if !s.contains(['&', '<', '>']) {
        return Cow::Borrowed(s); // no allocation
    }
    let mut out = String::with_capacity(s.len() + 8);
    for c in s.chars() {
        match c {
            '&' => out.push_str("&amp;"),
            '<' => out.push_str("&lt;"),
            '>' => out.push_str("&gt;"),
            c => out.push(c),
        }
    }
    Cow::Owned(out)
}

/// The always-allocating version, for comparison.
fn escape_html_string(s: &str) -> String {
    s.replace('&', "&amp;").replace('<', "&lt;").replace('>', "&gt;")
}

fn main() {
    let lines: Vec<String> = (0..1000)
        .map(|i| if i % 100 == 0 { format!("x < {i} & y") } else { format!("line {i}") })
        .collect();

    let (total, n, _) = measure(|| lines.iter().map(|l| escape_html(l).len()).sum::<usize>());
    println!("Cow:    total len {total}, {n:>4} allocations");
    let (total, n, _) = measure(|| lines.iter().map(|l| escape_html_string(l).len()).sum::<usize>());
    println!("String: total len {total}, {n:>4} allocations");

    for s in ["plain", "a < b"] {
        match escape_html(s) {
            Cow::Borrowed(b) => println!("{s:?} -> borrowed {b:?}"),
            Cow::Owned(o) => println!("{s:?} -> owned {o:?}"),
        }
    }
    // A Cow derefs to &str, and into_owned() gives a String when you need one.
    let c = escape_html("1 > 0");
    let owned: String = c.into_owned();
    println!("{owned}");
}
```

```console
$ cd allocs
$ cargo run -q --release --bin cow
Cow:    total len 7990,   10 allocations
String: total len 7990, 3020 allocations
"plain" -> borrowed "plain"
"a < b" -> owned "a &lt; b"
1 &gt; 0
```

Only the 10 lines that actually contained `<` or `&` were copied. The `String` version called `replace` three times per line, and each call allocates a new `String` even when nothing is replaced: 3 000 allocations, plus 20 more where the replacement made a string grow. `Cow` also appears in the standard library: `String::from_utf8_lossy` returns `Cow<str>` (borrowed if the bytes were valid UTF-8), and `Path::to_string_lossy` likewise.

### String interning

A program that handles many copies of the same strings (identifiers in a compiler, field names in a log processor, city names in a dataset) can store each distinct string **once** and pass around a small integer key instead. Comparing and hashing keys is O(1), and a `Vec` of keys is 4 bytes per element instead of 24 for a `String`.

```rust
// file: allocs/src/bin/intern.rs
#[path = "../counting.rs"]
mod counting;

use counting::{Counting, measure};
use lasso::{Rodeo, Spur};
use std::collections::HashMap;

#[global_allocator]
static GLOBAL: Counting = Counting;

/// A minimal interner with the standard library: each distinct string is
/// stored once in `names`; `map` finds its id.
#[derive(Default)]
struct Interner {
    map: HashMap<Box<str>, u32>,
    names: Vec<Box<str>>,
}

impl Interner {
    fn intern(&mut self, s: &str) -> u32 {
        if let Some(&id) = self.map.get(s) {
            return id; // already known: no allocation
        }
        let id = self.names.len() as u32;
        self.names.push(s.into());
        self.map.insert(s.into(), id); // stored twice for simplicity
        id
    }
    fn resolve(&self, id: u32) -> &str {
        &self.names[id as usize]
    }
}

fn main() {
    const CITIES: [&str; 5] = ["Lisbon", "Oslo", "Nairobi", "Lima", "Hanoi"];
    let input: Vec<&str> = (0..100_000).map(|i| CITIES[i % 5]).collect();

    let (v, n, bytes) = measure(|| input.iter().map(|s| s.to_string()).collect::<Vec<String>>());
    println!("Vec<String>: {} items, {n:>6} allocations, {:>7} bytes", v.len(), bytes);
    drop(v);

    let (v, n, bytes) = measure(|| {
        let mut interner = Interner::default();
        let ids: Vec<u32> = input.iter().map(|s| interner.intern(s)).collect();
        (interner, ids)
    });
    println!("Interner:    {} items, {n:>6} allocations, {:>7} bytes", v.1.len(), bytes);
    let (interner, ids) = v;
    println!("  id {} -> {}, distinct {}", ids[7], interner.resolve(ids[7]), interner.names.len());

    let (v, n, bytes) = measure(|| {
        let mut rodeo = Rodeo::default();
        let keys: Vec<Spur> = input.iter().map(|s| rodeo.get_or_intern(s)).collect();
        (rodeo, keys)
    });
    println!("lasso Rodeo: {} items, {n:>6} allocations, {:>7} bytes", v.1.len(), bytes);
    let (rodeo, keys) = v;
    println!("  {} == {}: {}", rodeo.resolve(&keys[2]), rodeo.resolve(&keys[7]), keys[2] == keys[7]);
    println!("  size_of::<Spur>() = {}", size_of::<Spur>());
}
```

```console
$ cd allocs
$ cargo run -q --release --bin intern
Vec<String>: 100000 items, 100001 allocations, 2920000 bytes
Interner:    100000 items,     15 allocations,  400576 bytes
  id 2 -> Nairobi, distinct 5
lasso Rodeo: 100000 items,      5 allocations,  405256 bytes
  Nairobi == Nairobi: true
  size_of::<Spur>() = 4
```

100 000 `String`s cost 100 001 allocations and 2.9 MB (24 bytes for each `String` in the `Vec`, plus the text). The interners store five strings and a `Vec` of 4-byte keys: 15 allocations and about 400 KB, nearly all of it the keys. Comparing two keys is an integer comparison instead of a string comparison.

`lasso` also has `ThreadedRodeo` (concurrent interning), and `Rodeo::into_reader()` / `into_resolver()` to freeze the interner into a smaller, read-only form once all strings are known. For shared strings without keys, `Arc<str>` (two words, one allocation, cheap clone) is the simple alternative.

### A faster allocator

When allocations cannot be avoided (many threads allocating at once, servers), replacing the system allocator can help: `mimalloc` (crate `mimalloc` 0.1.52) or `tikv-jemallocator`. Both are one line:

```rust
// #[global_allocator]
// static GLOBAL: mimalloc::MiMalloc = mimalloc::MiMalloc;
```

Gains range from nothing to 2× on allocation-heavy multi-threaded programs; glibc's `malloc` is decent single-threaded. Measure: it is a change of a few lines that is easy to try and easy to revert.

---

## 10. Iterators, loops and bounds checks

Every `v[i]` on a slice is checked: if `i >= v.len()` the program panics instead of reading random memory. The check is a compare and a branch that is almost never taken, so it is cheap by itself. It hurts in two situations: when it stays **inside a hot loop**, and when it **prevents vectorization**, because a loop that may panic halfway must perform its side effects one element at a time, in order.

Modern LLVM removes or hoists many checks by itself. The kernels from [section 6](#6-reading-the-generated-assembly) show which ones survive:

```console
$ cd kernels
$ for f in sum_first_n sum_index sum_iter add_index add_reslice add_zip gather_sum; do a=$(cargo asm -q --lib kernels::$f 2>/dev/null); printf '%-12s %s panic calls, %3s lines, vectorized: %s\n' $f $(grep -cE 'panic_bounds_check|slice_index_fail' <<<"$a") $(wc -l <<<"$a") $(grep -q paddd <<<"$a" && echo yes || echo no); done
sum_first_n  1 panic calls,  55 lines, vectorized: yes
sum_index    0 panic calls,  47 lines, vectorized: yes
sum_iter     0 panic calls,  47 lines, vectorized: yes
add_index    2 panic calls,  79 lines, vectorized: yes
add_reslice  2 panic calls,  61 lines, vectorized: yes
add_zip      0 panic calls,  46 lines, vectorized: yes
gather_sum   1 panic calls,  27 lines, vectorized: no
```

What the table shows (and what surprises people who learned that "bounds checks kill vectorization"):

- **`sum_first_n`** (indexes up to an unrelated `n`) still has one check, but LLVM **hoisted** it: one comparison `n - 1 < v.len()` before the loop, then an unchecked, vectorized loop. Because summing has no side effects, panicking before the loop instead of halfway is not observable.
- **`sum_index`** (`0..v.len()`) and **`sum_iter`** compile to the same 47 lines: the compiler proves every index is valid.
- **`add_index`** writes to `out` while indexing `a` and `b`, so panicking halfway *is* observable (some elements already written). LLVM still vectorizes, by computing how many elements are safe, running a vector loop over them, and finishing with a scalar loop that keeps both checks. Clever, but 79 lines.
- **`add_reslice`** does the check once, explicitly, at the top (`&a[..n]` panics if `a` is too short), and the loop is check-free: the two `slice_index_fail` calls are outside the loop.
- **`add_zip`** is the shortest (46 lines) and has no checks at all. Note the semantic difference: `zip` silently stops at the shortest slice, while the indexed versions panic if `a` or `b` is too short. Decide which behavior you want.
- **`gather_sum`** (`v[idx[i]]`) must check every access, because the indexes come from data. It cannot vectorize either (an x86 gather would need AVX2 and is rarely worth it). Data-dependent indexing is where checks really cost something; if the indexes are validated once when they are created, `get_unchecked` with a documented invariant is a legitimate optimization.

### Patterns that avoid bounds checks

```rust
// file: kernels/src/bin/patterns.rs
//! Idioms that let the compiler drop bounds checks, all with the same result.

/// 1. Iterate instead of indexing.
fn moving_sum_iter(v: &[i32]) -> Vec<i32> {
    v.windows(3).map(|w| w[0] + w[1] + w[2]).collect()
}

/// 2. Index, but assert the length once up front: the checks inside
///    the loop are then provably true and removed.
fn moving_sum_assert(v: &[i32]) -> Vec<i32> {
    if v.len() < 3 {
        return Vec::new();
    }
    let n = v.len() - 2;
    let mut out = Vec::with_capacity(n);
    let v = &v[..n + 2]; // re-slice: tells LLVM the exact length
    for i in 0..n {
        out.push(v[i] + v[i + 1] + v[i + 2]);
    }
    out
}

/// 3. Process fixed-size chunks: `chunks_exact` gives slices whose length
///    is a known constant, and converting to an array removes all checks.
fn sum_of_pairs(v: &[u8]) -> u32 {
    let mut chunks = v.chunks_exact(2);
    let mut total = 0u32;
    for c in &mut chunks {
        let [a, b]: [u8; 2] = c.try_into().unwrap(); // cannot fail: len is 2
        total += a as u32 * 256 + b as u32;
    }
    total + chunks.remainder().iter().map(|&x| x as u32).sum::<u32>()
}

/// 4. split_at / split_first / split_last return sub-slices with known sizes.
fn header_and_body(packet: &[u8]) -> Option<(u8, &[u8])> {
    let (&kind, body) = packet.split_first()?;
    Some((kind, body))
}

/// 5. zip stops at the shorter input: no check for either slice.
fn dot(a: &[i64], b: &[i64]) -> i64 {
    a.iter().zip(b).map(|(x, y)| x * y).sum()
}

/// 6. Last resort: get_unchecked, with the proof written down.
fn sum_even_positions(v: &[u64]) -> u64 {
    let mut s = 0;
    let mut i = 0;
    while i < v.len() {
        // SAFETY: the loop condition guarantees i < v.len().
        s += unsafe { *v.get_unchecked(i) };
        i += 2;
    }
    s
}

fn main() {
    let v = [1, 2, 3, 4, 5, 6];
    assert_eq!(moving_sum_iter(&v), moving_sum_assert(&v));
    println!("moving sums: {:?}", moving_sum_iter(&v));
    println!("pairs: {}", sum_of_pairs(&[1, 2, 3, 4, 5]));
    println!("packet: {:?}", header_and_body(&[7, 1, 2, 3]));
    println!("dot: {}", dot(&[1, 2, 3], &[4, 5, 6, 7]));
    println!("even positions: {}", sum_even_positions(&[10, 1, 20, 1, 30]));
}
```

```console
$ cd kernels
$ cargo run -q --release --bin patterns
moving sums: [6, 9, 12, 15]
pairs: 1035
packet: Some((7, [1, 2, 3]))
dot: 32
even positions: 60
```

The `get_unchecked` version needs `unsafe` and a written proof; it is the right tool only when the assembly shows a check that you cannot remove otherwise *and* a benchmark shows that it matters. `v.iter().step_by(2).sum()` would have been just as fast and safe. The related `std::hint::assert_unchecked(cond)` (stable since 1.81) tells the optimizer a condition is true without checking it: if it is false, the behavior is undefined.

### When iterators are slower

Iterator chains usually compile to the same code as the hand-written loop, but a few adapters complicate the loop structure:

- **`chain`**: a `for` loop over `a.iter().chain(b)` checks "which half am I in" on every step. Internal iteration (`for_each`, `fold`, `sum`, `try_for_each`) is implemented specially for `Chain` and runs two simple loops. Prefer `chain(...).for_each(...)` or two loops in hot code.
- **`flat_map` / `flatten`** with small inner iterators have the same issue; again, `for_each`/`fold` help.
- **`skip(n)` + `step_by`**, `rev()` on some adapters, and `peekable` add state that may block vectorization.
- **Floating-point sums** never vectorize automatically, with or without iterators ([section 12](#12-simd)).

When in doubt: write the clear version, benchmark it, look at the assembly.

---

## 11. Inlining, monomorphization and code size

**Inlining** replaces a call with the body of the called function. It removes the call overhead (small) and, much more importantly, lets the optimizer see through the call: constants propagate, bounds checks disappear, loops vectorize. Almost every abstraction in Rust (iterator adapters, `Option` methods, `Deref`, operator traits) relies on inlining to be free.

### What controls it

| Attribute | Meaning |
|---|---|
| (none) | the compiler decides. Inside one crate it can inline anything. Across crates it can inline only **generic** functions, functions marked `#[inline]`, and very small functions it marks inlinable automatically (since 1.75) |
| `#[inline]` | makes the body available to other crates and suggests inlining. Use on small, hot, non-generic `pub` functions of libraries |
| `#[inline(always)]` | strongly asks for inlining (it can still fail, for example for recursive functions). Rarely better than `#[inline]`; can bloat code and slow compilation |
| `#[inline(never)]` | never inline. For cold paths, for benchmarks, for reading assembly |
| `#[cold]` | this function is rarely called: optimize it for size, move it out of the hot path, and treat branches leading to it as unlikely |
| `#[track_caller]` | panics report the caller's location (used by `unwrap`); a small cost |

`lto = "fat"` or `"thin"` ([section 2](#2-build-profiles-what-each-setting-does)) allows inlining across all crates regardless of attributes, at the cost of build time. That is why `#[inline]` matters most for library authors: their users may not use LTO.

`std::hint::cold_path()` (stable) marks the current branch as unlikely without moving code into a separate function; `likely`/`unlikely` hints are still unstable.

### The cold-path pattern

Keep the hot function small by moving rare, bulky work (error formatting, slow fallback) into a separate `#[cold]` function:

```rust
// file: inlining/src/main.rs
use std::hint::black_box;

#[derive(Debug)]
#[allow(dead_code)]
struct ParseError {
    input: String,
    position: usize,
}

/// The rare error path: allocation and formatting live here, out of the way.
#[cold]
#[inline(never)]
fn parse_error(input: &str, position: usize) -> ParseError {
    ParseError { input: input.to_owned(), position }
}

/// The hot path: small enough to inline into callers.
#[inline]
fn parse_digits(s: &str) -> Result<u64, ParseError> {
    let mut n: u64 = 0;
    for (i, b) in s.bytes().enumerate() {
        if !b.is_ascii_digit() {
            return Err(parse_error(s, i));
        }
        n = n * 10 + (b - b'0') as u64;
    }
    Ok(n)
}

fn main() {
    let inputs = ["12", "345", "6x7"];
    let mut total = 0;
    for s in black_box(inputs) {
        match parse_digits(s) {
            Ok(n) => total += n,
            Err(e) => println!("error: {e:?}"),
        }
    }
    println!("total {total}");
}
```

```toml
# file: inlining/Cargo.toml
[package]
name = "inlining"
version = "0.1.0"
edition = "2024"
```

```console
$ cd inlining
$ cargo run -q --release
error: ParseError { input: "6x7", position: 1 }
total 357
```

The standard library uses this pattern everywhere: `Vec::push` calls a `#[cold]` `grow_one` only when the vector is full; `unwrap` calls a cold `unwrap_failed`.

### Monomorphization and code bloat

A generic function is compiled **once per concrete type** it is used with ("monomorphization"). That is why generics are as fast as hand-written code, and also why heavily generic code makes binaries big and builds slow. `dyn Trait` compiles once and dispatches through a vtable at run time.

```rust
// file: mono/src/main.rs
use std::fmt::Display;
use std::hint::black_box;

/// Generic: one copy per T.
#[inline(never)]
fn describe_generic<T: Display>(items: &[T]) -> usize {
    let mut len = 0;
    for x in items {
        len += x.to_string().len();
    }
    len
}

/// Dynamic: one copy in total; each call goes through the vtable.
#[inline(never)]
fn describe_dyn(items: &[&dyn Display]) -> usize {
    let mut len = 0;
    for x in items {
        len += x.to_string().len();
    }
    len
}

fn main() {
    let a = describe_generic(black_box(&[1u8, 2]));
    let b = describe_generic(black_box(&[1u32, 2]));
    let c = describe_generic(black_box(&[1.5f64, 2.5]));
    let d = describe_generic(black_box(&["x", "yz"]));
    let e = describe_dyn(black_box(&[&1u8, &1u32, &1.5f64, &"x"]));
    println!("{a} {b} {c} {d} {e}");
}
```

```toml
# file: mono/Cargo.toml
[package]
name = "mono"
version = "0.1.0"
edition = "2024"
```

```console
$ cd mono
$ cargo run -q --release
2 2 6 3 6
$ cargo asm -q --bin mono 2>/dev/null | grep describe
10 "mono::describe_dyn" [167]
11 "mono::describe_generic::<&str>" [95]
12 "mono::describe_generic::<f64>" [166]
13 "mono::describe_generic::<u32>" [98]
14 "mono::describe_generic::<u8>" [95]
```

Without arguments, `cargo asm` lists the functions it can show, with their size in lines. There are **four** copies of `describe_generic` (one per type it was called with: `u8`, `u32`, `f64`, `&str`), and **one** `describe_dyn` for all types. Each copy is small here, but in real code a generic function that is 500 lines of machine code, used with 20 types, inside a dependency tree where everyone does the same, is how Rust binaries reach tens of megabytes and builds take minutes. The trade: the generic copies are each fully optimized for their type (`to_string` on a `u8` is inlined and specialized); the `dyn` version makes an indirect call per item.

How to keep generic code small:

- **The inner-function trick**: make the generic part a thin wrapper that converts to a concrete type and calls a non-generic function. The standard library does this: `fs::read<P: AsRef<Path>>(path: P)` immediately calls an inner `fn inner(path: &Path)`.

```rust
pub fn read_config<P: AsRef<std::path::Path>>(path: P) -> std::io::Result<String> {
    fn inner(path: &std::path::Path) -> std::io::Result<String> {
        // all the real work, compiled once
        std::fs::read_to_string(path)
    }
    inner(path.as_ref())
}
```

- Prefer `&dyn Trait` for code that is not hot (configuration, error reporting, plugin registration).
- `cargo llvm-lines` (crate `cargo-llvm-lines`) lists which generic functions generate the most LLVM IR and how many copies each has; `cargo bloat` (crate `cargo-bloat`) lists the biggest functions and crates in the final binary. Neither was installed here.

---

## 12. SIMD

**SIMD** (single instruction, multiple data) instructions operate on vectors of values at once: an SSE register holds 4 `f32`, an AVX2 register 8, an AVX-512 register 16. There are three ways to use them from Rust:

1. **Auto-vectorization**: write simple loops and let LLVM do it (we saw it in [section 6](#6-reading-the-generated-assembly)). Free, portable, but fragile and limited.
2. **`std::arch` intrinsics**: one function per machine instruction (`_mm256_add_ps`), per architecture. Full control, `unsafe` in places, not portable.
3. **Portable SIMD types**: `std::simd` (`f32x8`, `u8x32`, …) is **still unstable** in Rust 1.100 (nightly only, feature `portable_simd`); on stable, the crates `wide` (1.7.1) and `pulp` (0.22.3) offer portable vector types, and `multiversion` (0.9.2) generates runtime dispatch.

The status of `std::simd`, checked with this compiler:

```rust
// file: portable/src/main.rs
use std::simd::f32x4; // ❌ on stable

fn main() {
    let a = f32x4::splat(1.0);
    println!("{:?}", a + a);
}
```

```toml
# file: portable/Cargo.toml
[package]
name = "portable"
version = "0.1.0"
edition = "2024"
```

```console
$ cd portable
$ cargo build -q 2>&1 | head -8
error[E0658]: use of unstable library feature `portable_simd`
 --> src/main.rs:2:5
  |
2 | use std::simd::f32x4; // ❌ on stable
  |     ^^^^^^^^^^^^^^^^
  |
  = note: see issue #86656 <https://github.com/rust-lang/rust/issues/86656> for more information
```

### Floating-point reductions do not auto-vectorize

The `dot` kernel above uses scalar `mulss`/`addss` instructions even though it is a simple loop. The reason: floating-point addition is **not associative** (`(a + b) + c` can differ from `a + (b + c)` in the last bits), and vectorizing a sum changes the order of additions. LLVM may not change your result, so it does not. Integer sums have no such problem.

You can give permission by writing the reordering yourself: keep several independent accumulators.

```rust
// file: simd/src/lib.rs
//! Three versions of a dot product, from simple to explicit SIMD.

/// Simple: one accumulator, scalar, strictly in order.
pub fn dot_simple(a: &[f32], b: &[f32]) -> f32 {
    a.iter().zip(b).map(|(x, y)| x * y).sum()
}

/// Eight independent accumulators: the compiler may now map them to one
/// SIMD register, because we asked for this order of additions.
pub fn dot_lanes(a: &[f32], b: &[f32]) -> f32 {
    let n = a.len().min(b.len());
    let (a, b) = (&a[..n], &b[..n]);
    let mut acc = [0.0f32; 8];
    let (ca, cb) = (a.chunks_exact(8), b.chunks_exact(8));
    let (ra, rb) = (ca.remainder(), cb.remainder());
    for (x, y) in ca.zip(cb) {
        for i in 0..8 {
            acc[i] += x[i] * y[i];
        }
    }
    let tail: f32 = ra.iter().zip(rb).map(|(x, y)| x * y).sum();
    acc.iter().sum::<f32>() + tail
}

/// Explicit AVX2 + FMA intrinsics, chosen at run time.
pub fn dot_dispatch(a: &[f32], b: &[f32]) -> f32 {
    #[cfg(target_arch = "x86_64")]
    {
        if is_x86_feature_detected!("avx2") && is_x86_feature_detected!("fma") {
            // SAFETY: we just checked that the CPU supports AVX2 and FMA.
            return unsafe { avx2::dot(a, b) };
        }
    }
    dot_lanes(a, b) // portable fallback: any CPU, any architecture
}

#[cfg(target_arch = "x86_64")]
mod avx2 {
    use std::arch::x86_64::*;

    /// Inside a `#[target_feature]` function, the intrinsics for those
    /// features are safe to call (since Rust 1.87); only the loads through raw
    /// pointers need `unsafe`. Calling this function is unsafe for callers
    /// that have not enabled the features.
    #[target_feature(enable = "avx2,fma")]
    pub fn dot(a: &[f32], b: &[f32]) -> f32 {
        let n = a.len().min(b.len());
        let (a, b) = (&a[..n], &b[..n]);
        let mut acc0 = _mm256_setzero_ps(); // 8 × 0.0
        let mut acc1 = _mm256_setzero_ps();
        let (ca, cb) = (a.chunks_exact(16), b.chunks_exact(16));
        let (ra, rb) = (ca.remainder(), cb.remainder());
        for (x, y) in ca.zip(cb) {
            // SAFETY: each chunk holds 16 f32, so offsets 0 and 8 are valid
            // for 8-float unaligned loads.
            unsafe {
                let x0 = _mm256_loadu_ps(x.as_ptr());
                let y0 = _mm256_loadu_ps(y.as_ptr());
                let x1 = _mm256_loadu_ps(x.as_ptr().add(8));
                let y1 = _mm256_loadu_ps(y.as_ptr().add(8));
                acc0 = _mm256_fmadd_ps(x0, y0, acc0); // acc += x * y, fused
                acc1 = _mm256_fmadd_ps(x1, y1, acc1);
            }
        }
        // Horizontal sum of the 8 lanes.
        let acc = _mm256_add_ps(acc0, acc1);
        let hi = _mm256_extractf128_ps::<1>(acc);
        let lo = _mm256_castps256_ps128(acc);
        let s = _mm_add_ps(hi, lo); // 4 lanes
        let s = _mm_add_ps(s, _mm_movehl_ps(s, s)); // 2 lanes
        let s = _mm_add_ss(s, _mm_shuffle_ps::<0b01>(s, s)); // 1 lane
        let tail: f32 = ra.iter().zip(rb).map(|(x, y)| x * y).sum();
        _mm_cvtss_f32(s) + tail
    }
}

/// Count occurrences of a byte, 32 bytes per instruction with AVX2.
pub fn count_byte(haystack: &[u8], needle: u8) -> usize {
    #[cfg(target_arch = "x86_64")]
    {
        if is_x86_feature_detected!("avx2") {
            // SAFETY: AVX2 support was just verified.
            return unsafe { count_byte_avx2(haystack, needle) };
        }
    }
    haystack.iter().filter(|&&b| b == needle).count()
}

#[cfg(target_arch = "x86_64")]
#[target_feature(enable = "avx2")]
fn count_byte_avx2(haystack: &[u8], needle: u8) -> usize {
    use std::arch::x86_64::*;
    let target = _mm256_set1_epi8(needle as i8); // 32 copies of the needle
    let chunks = haystack.chunks_exact(32);
    let tail = chunks.remainder();
    let mut count = 0usize;
    for chunk in chunks {
        // SAFETY: chunk holds exactly 32 bytes; loadu accepts any alignment.
        let block = unsafe { _mm256_loadu_si256(chunk.as_ptr().cast()) };
        let eq = _mm256_cmpeq_epi8(block, target); // 0xFF where equal
        let mask = _mm256_movemask_epi8(eq) as u32; // one bit per byte
        count += mask.count_ones() as usize;
    }
    count + tail.iter().filter(|&&b| b == needle).count()
}
```

```rust
// file: simd/src/main.rs
use simd::{count_byte, dot_dispatch, dot_lanes, dot_simple};
use std::hint::black_box;
use std::time::Instant;

fn time<R>(label: &str, reps: u32, mut f: impl FnMut() -> R) -> R {
    let start = Instant::now();
    let mut r = f();
    for _ in 1..reps {
        r = black_box(f());
    }
    println!("{label:<14} {:>9.2?} per call", start.elapsed() / reps);
    r
}

fn main() {
    #[cfg(target_arch = "x86_64")]
    {
        println!("sse4.2:  {}", is_x86_feature_detected!("sse4.2"));
        println!("avx2:    {}", is_x86_feature_detected!("avx2"));
        println!("fma:     {}", is_x86_feature_detected!("fma"));
        println!("avx512f: {}", is_x86_feature_detected!("avx512f"));
    }

    // Values chosen so every partial sum is exact in f32: all versions agree.
    let a: Vec<f32> = (0..1_000_000).map(|i| (i % 7) as f32).collect();
    let b: Vec<f32> = (0..1_000_000).map(|i| (i % 3) as f32 * 0.5).collect();

    let r1 = time("simple", 50, || dot_simple(black_box(&a), black_box(&b)));
    let r2 = time("8 lanes", 50, || dot_lanes(black_box(&a), black_box(&b)));
    let r3 = time("avx2+fma", 50, || dot_dispatch(black_box(&a), black_box(&b)));
    println!("results: {r1} {r2} {r3}");

    let text = "the quick brown fox jumps over the lazy dog ".repeat(100_000);
    let c1 = time("count scalar", 20, || {
        black_box(text.as_bytes()).iter().filter(|&&b| b == b'o').count()
    });
    let c2 = time("count avx2", 20, || count_byte(black_box(text.as_bytes()), b'o'));
    println!("counts: {c1} {c2}");
}
```

```toml
# file: simd/Cargo.toml
[package]
name = "simd"
version = "0.1.0"
edition = "2024"
```

```console
$ cd simd
$ cargo run -q --release
sse4.2:  true
avx2:    true
fma:     true
avx512f: false
simple         <any> per call
8 lanes        <any> per call
avx2+fma       <any> per call
results: 1499998.5 1499998.5 1499998.5
count scalar   <any> per call
count avx2     <any> per call
counts: 400000 400000
```

One run on this machine (the timings change between runs; the ratios are stable):

| Version | Time per call (1 M elements) | Speed-up |
|---|---|---|
| `dot_simple` (scalar, in order) | 1.9 ms | 1× |
| `dot_lanes` (8 accumulators, auto-vectorized SSE) | 0.70 ms | 2.7× |
| `dot_dispatch` → AVX2 + FMA intrinsics | 0.63 ms | 3.0× |
| `count` scalar | 3.6 ms | 1× |
| `count_byte` AVX2 | 0.80 ms | 4.5× |

The `dot_lanes` version, which is plain safe Rust, got most of the gain: once the order of additions allows it, LLVM vectorizes it with SSE. The AVX2 version is only a little faster still, because 2 × 4 MB of input do not fit in the caches, and the loop is limited by **memory bandwidth**, not by arithmetic. SIMD helps most when the data is already in cache or the computation per byte is high. The byte-counting loop shows a bigger gain because the scalar version processes one byte per iteration.

All three dot products return exactly the same value here only because the inputs were chosen so that every partial sum is exactly representable. With arbitrary floats, the three versions return slightly different results, and none of them is "wrong": they add in different orders.

The runtime-dispatch pattern has three parts:

1. A function with **`#[target_feature(enable = "...")]`**. Inside it the compiler may use those instructions, since Rust 1.86 such a function can be a safe `fn` (calling it is safe from code that enables the same features), and since Rust 1.87 the register-only intrinsics of those features are **safe** to call there. Intrinsics that take raw pointers (`_mm256_loadu_ps`) still need `unsafe`.
2. **`is_x86_feature_detected!("avx2")`** at the call site (`is_aarch64_feature_detected!` on ARM). It runs `cpuid` once and caches the answer. Calling a `#[target_feature]` function from code that has not enabled the feature is `unsafe`: running AVX2 instructions on a CPU without AVX2 is undefined behavior (in practice, `SIGILL`).
3. A **portable fallback**, which also handles other architectures (`#[cfg(target_arch = "x86_64")]` keeps the x86 code out of ARM builds).

If the whole program is built with `-C target-cpu=native` or `x86-64-v3`, the features are enabled statically, `cfg!(target_feature = "avx2")` is true, and the detection is unnecessary.

Each architecture has its own module: `std::arch::x86_64` (SSE through AVX-512; the AVX-512 target features and intrinsics are stable since Rust 1.89), `std::arch::aarch64` (NEON), `std::arch::wasm32` (SIMD128), `std::arch::riscv64`. **This CPU has no AVX-512** (`avx512f: false` above), so AVX-512 code paths could not be run here: with runtime detection they are simply skipped, which is exactly what detection is for. The intrinsic names follow Intel's documentation, so the [Intel Intrinsics Guide](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html) is the reference.

Before writing intrinsics, check whether a crate already did it: `memchr` (byte search, used by `regex`), `simdutf8`, `simd-json`, `bytecount`, `aho-corasick`. And always compare against the auto-vectorized version with `-C target-cpu=native`: sometimes it is just as fast.

---

## 13. Caches, data-oriented design and hashing

A modern CPU executes several instructions per nanosecond, but a load that misses all caches takes about 80–100 ns. The memory hierarchy, not the instruction count, decides the speed of most data-heavy programs. A cache line is 64 bytes; the hardware **prefetcher** is good at sequential access and useless for random access.

```rust
// file: caches/src/main.rs
use std::hint::black_box;
use std::time::Instant;

const N: usize = 4096;

fn time(label: &str, f: impl FnOnce() -> u64) {
    let t = Instant::now();
    let r = f();
    println!("{label:<28} {:>9.2?}  (sum {r})", t.elapsed());
}

// Array of structs: the fields of one particle are together.
#[derive(Clone, Copy)]
#[allow(dead_code)]
struct Particle {
    x: f32,
    y: f32,
    z: f32,
    mass: f32,
    vx: f32,
    vy: f32,
    vz: f32,
    alive: u32,
}

// Struct of arrays: each field is its own contiguous array.
struct Particles {
    mass: Vec<f32>,
    // ... the other fields would be here
}

fn main() {
    // 1. Row-major vs column-major traversal of a 4096 x 4096 matrix (64 MiB).
    let m: Vec<u32> = (0..N * N).map(|i| i as u32 & 0xFF).collect();
    let m = black_box(m);
    time("rows (sequential)", || {
        let mut s = 0u64;
        for r in 0..N {
            for c in 0..N {
                s += m[r * N + c] as u64;
            }
        }
        s
    });
    time("columns (stride 16 KiB)", || {
        let mut s = 0u64;
        for c in 0..N {
            for r in 0..N {
                s += m[r * N + c] as u64;
            }
        }
        s
    });

    // 2. AoS vs SoA when only one field is needed.
    let count = 4_000_000;
    let aos: Vec<Particle> = (0..count)
        .map(|i| Particle { x: 0.0, y: 0.0, z: 0.0, mass: (i % 10) as f32, vx: 0.0, vy: 0.0, vz: 0.0, alive: 1 })
        .collect();
    let soa = Particles { mass: aos.iter().map(|p| p.mass).collect() };
    let (aos, soa) = black_box((aos, soa));
    time("AoS: total mass", || aos.iter().map(|p| p.mass as u64).sum());
    time("SoA: total mass", || soa.mass.iter().map(|&m| m as u64).sum());

    // 3. Contiguous Vec vs pointer chasing (Vec of Box).
    let boxed: Vec<Box<u64>> = (0..count as u64).map(Box::new).collect();
    let flat: Vec<u64> = (0..count as u64).collect();
    let (boxed, flat) = black_box((boxed, flat));
    time("Vec<u64>", || flat.iter().sum());
    time("Vec<Box<u64>>", || boxed.iter().map(|b| **b).sum());
}
```

```toml
# file: caches/Cargo.toml
[package]
name = "caches"
version = "0.1.0"
edition = "2024"
```

```console
$ cd caches
$ cargo run -q --release
rows (sequential)            <any>  (sum 2139095040)
columns (stride 16 KiB)      <any>  (sum 2139095040)
AoS: total mass              <any>  (sum 18000000)
SoA: total mass              <any>  (sum 18000000)
Vec<u64>                     <any>  (sum 7999998000000)
Vec<Box<u64>>                <any>  (sum 7999998000000)
```

One run on this machine:

| Test | Time | Why |
|---|---|---|
| rows (sequential) | 17 ms | each cache line (16 values) is loaded once; the prefetcher streams ahead |
| columns (stride 16 KiB) | 267 ms | **16× slower** for the same additions: each access touches a new cache line, and the line is evicted before its neighbors are used |
| AoS: total mass | 31 ms | each 32-byte `Particle` brings 28 bytes the loop does not use |
| SoA: total mass | 16 ms | only the masses are read: 4× less memory traffic (the loop is partly limited by the conversion to `u64`) |
| `Vec<u64>` | 11 ms | sequential, vectorized |
| `Vec<Box<u64>>` | 23 ms | one pointer dereference per element; here the boxes happen to be allocated in order, so the prefetcher still helps. After the heap gets fragmented (allocations and frees interleaved), the gap grows to 5–10× |

The lessons, in order of importance:

- **Access memory sequentially.** Traverse multi-dimensional data in storage order (Rust arrays and `Vec<Vec<T>>` are row-major). Store a matrix in one `Vec<T>` with `r * cols + c` indexing rather than `Vec<Vec<T>>`, which adds a pointer chase per row.
- **Store only what the hot loop needs, contiguously.** Struct-of-arrays (SoA) beats array-of-structs (AoS) when loops touch few fields; AoS is better when they use all fields together. Entity-component systems (Bevy's ECS) are SoA at heart.
- **Avoid pointer chasing.** `Vec<T>` over `Vec<Box<T>>`, `Vec` + indexes over linked lists and trees of `Box`es (see the arenas in [section 9](#9-avoiding-allocations)). `LinkedList` is almost never the right choice.
- **Make hot data small.** Smaller types (`u32` indexes instead of `usize`, `Option<NonZeroU32>` instead of `Option<u32>`, boxed rare enum variants) mean more items per cache line ([section 8](#8-memory-layout)).
- **Avoid false sharing between threads**: two threads writing to different variables in the same cache line slow each other down; pad with `#[repr(align(64))]` or `crossbeam_utils::CachePadded` ([guide 05](05-concurrency-and-async.md)).

### Hashing

`HashMap` and `HashSet` use **SipHash-1-3** with random keys by default. It is resistant to HashDoS attacks (an attacker choosing keys that all collide), but slower than necessary for small keys you control. For trusted input (integers, internal identifiers, compiler symbols), a faster hasher can double the speed of hash-heavy code:

```rust
// file: hashing/src/main.rs
use std::collections::HashMap;
use std::hash::{BuildHasherDefault, DefaultHasher};
use std::hint::black_box;
use std::time::Instant;

use foldhash::fast::RandomState as FoldHash;
use rustc_hash::FxHasher;

fn run<S: std::hash::BuildHasher + Default>(label: &str, keys: &[u64]) {
    let t = Instant::now();
    let mut map: HashMap<u64, u32, S> = HashMap::with_capacity_and_hasher(keys.len(), S::default());
    for &k in keys {
        *map.entry(k).or_insert(0) += 1;
    }
    let hits = keys.iter().filter(|k| map.contains_key(k)).count();
    println!("{label:<10} {:>9.2?}  ({} keys, {hits} hits)", t.elapsed(), map.len());
}

fn main() {
    let keys: Vec<u64> = (0..2_000_000u64).map(|i| i.wrapping_mul(0x9E37_79B9_7F4A_7C15) >> 20).collect();
    let keys = black_box(keys);
    run::<std::hash::RandomState>("SipHash", &keys);
    run::<BuildHasherDefault<DefaultHasher>>("SipHash*", &keys); // same algorithm, fixed keys
    run::<BuildHasherDefault<FxHasher>>("FxHash", &keys);
    run::<FoldHash>("foldhash", &keys);
}
```

```toml
# file: hashing/Cargo.toml
[package]
name = "hashing"
version = "0.1.0"
edition = "2024"

[dependencies]
foldhash = "0.2.0"
rustc-hash = "2.1.4"
```

```console
$ cd hashing
$ cargo run -q --release
SipHash    <any>  (2000000 keys, 2000000 hits)
SipHash*   <any>  (2000000 keys, 2000000 hits)
FxHash     <any>  (2000000 keys, 2000000 hits)
foldhash   <any>  (2000000 keys, 2000000 hits)
```

One run on this machine: SipHash with random keys 0.96 s, SipHash with fixed keys 0.67 s, FxHash 0.29 s, foldhash 0.31 s. The fast hashers are about **3× faster** for integer keys. (The difference between the two SipHash lines is mostly noise and allocation effects; the algorithm is the same.)

- `rustc-hash` (`FxHasher`) is the hasher used inside the Rust compiler: very fast, weak distribution, no protection against crafted keys.
- `foldhash` (0.2.0) is fast and has better quality; it is the default hasher of `hashbrown` (the crate behind `std::collections::HashMap`), whose own `HashMap` type uses it.
- `ahash` is another popular choice.
- **Keep the default SipHash for keys an attacker can choose** (HTTP headers, JSON keys from clients, user names): with a weak hasher, an attacker can make every key collide and turn each lookup into a linear scan.

Other hashing tips: use the **entry API** (`entry(k).or_insert(v)`) instead of `contains_key` + `insert` (one lookup instead of two); `with_capacity` to avoid rehashing; and consider whether you need a map at all: a `Vec` indexed by a small integer id, or a sorted `Vec` with binary search, is often faster for small or dense key sets. `BTreeMap` is ordered and has good cache behavior for iteration, but each lookup is O(log n) comparisons.

---

## 14. Parallelism

After the single-threaded code is efficient, the next multiplier is the number of cores. Everything about threads, `Send`/`Sync`, Rayon's `par_iter()`, channels, atomics and false sharing is in [guide 05](05-concurrency-and-async.md). The performance points to remember:

- Parallelize **coarse** work: each task should take at least tens of microseconds, or the scheduling overhead dominates. Rayon's `par_iter()` splits work adaptively; `with_min_len` sets a lower bound on chunk size.
- **Shared mutable state kills scaling**: a `Mutex` taken in the inner loop serializes the threads. Give each thread its own accumulator and combine at the end (`fold` + `reduce` in Rayon, `thread_local!`, or sharded counters).
- **Memory bandwidth is shared.** A loop limited by memory (like the column traversal above) does not get faster with more cores once bandwidth is saturated.
- Measure scaling: run with 1, 2, 4, … threads (`RAYON_NUM_THREADS=1`) and plot. Sub-linear scaling usually means contention or bandwidth.

---

## 15. `no_std`: core, alloc and std

The standard library is really three libraries stacked on top of each other:

| Crate | Needs | Provides |
|---|---|---|
| `core` | nothing at all | primitive types and their methods, `Option`, `Result`, iterators, slices and `str`, traits (`Copy`, `Clone`, `Iterator`, `Debug`, `Display`…), `core::fmt`, atomics, `Cell`/`RefCell`, `core::arch` (intrinsics, `asm!`), `core::ffi`, `NonZero`, `Duration`, `PhantomData`, `Pin`, `Future` |
| `alloc` | a heap: a `#[global_allocator]` | `Box`, `Vec`, `String`, `Rc`, `Arc`, `BTreeMap`/`BTreeSet`, `VecDeque`, `BinaryHeap`, `format!`, `alloc::collections` |
| `std` | an operating system | everything above (re-exported) plus files, networking, threads, processes, environment, `HashMap` (needs OS randomness for its keys), `Instant`/`SystemTime`, `println!`, panics with unwinding and backtraces |

A crate with `#![no_std]` links only `core` (and optionally `alloc` with `extern crate alloc;`). It can then run where there is no operating system: microcontrollers, bootloaders, kernels, hypervisors, WebAssembly without WASI, and inside other languages' runtimes. Most "pure computation" crates (parsers, encoders, checksums, data structures, math) can and should be `no_std`-compatible, because it costs little and widens their audience.

### Writing a `no_std` library

The common pattern: `no_std` by default, `alloc` and `std` as optional features, and tests that run normally on the host.

```toml
# file: nostd-lib/Cargo.toml
[package]
name = "nostd-lib"
version = "0.1.0"
edition = "2024"

[features]
default = []
alloc = []          # enables the functions that return Vec/String
std = ["alloc"]     # enables std::error::Error and other std-only impls
```

```rust
// file: nostd-lib/src/lib.rs
//! Checksums and a tiny fixed-capacity formatter, usable without an OS.
// no_std unless the `std` feature is on, and always std when testing
// (the test harness itself needs std).
#![cfg_attr(not(any(feature = "std", test)), no_std)]

#[cfg(feature = "alloc")]
extern crate alloc;

use core::fmt;

/// CRC-8 (polynomial 0x07): works anywhere, needs no allocation.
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

/// Fletcher-16 checksum.
pub fn fletcher16(data: &[u8]) -> u16 {
    let (mut a, mut b) = (0u16, 0u16);
    for &x in data {
        a = (a + x as u16) % 255;
        b = (b + a) % 255;
    }
    (b << 8) | a
}

/// An error type that works with and without std.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct BufferFull;

impl fmt::Display for BufferFull {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str("buffer full")
    }
}

// core::error::Error is stable since 1.81, so this works in no_std too.
impl core::error::Error for BufferFull {}

/// Formats into a fixed byte buffer instead of a heap String.
/// `core::fmt::Write` is all `write!` needs.
pub struct StackWriter<const N: usize> {
    buf: [u8; N],
    len: usize,
}

impl<const N: usize> StackWriter<N> {
    pub const fn new() -> Self {
        Self { buf: [0; N], len: 0 }
    }
    pub fn as_str(&self) -> &str {
        // Only whole &str pieces are ever copied in, so this is valid UTF-8.
        core::str::from_utf8(&self.buf[..self.len]).unwrap()
    }
    pub fn clear(&mut self) {
        self.len = 0;
    }
}

impl<const N: usize> Default for StackWriter<N> {
    fn default() -> Self {
        Self::new()
    }
}

impl<const N: usize> fmt::Write for StackWriter<N> {
    fn write_str(&mut self, s: &str) -> fmt::Result {
        let bytes = s.as_bytes();
        if self.len + bytes.len() > N {
            return Err(fmt::Error);
        }
        self.buf[self.len..self.len + bytes.len()].copy_from_slice(bytes);
        self.len += bytes.len();
        Ok(())
    }
}

/// Only with the `alloc` feature: a heap-allocated hex string.
#[cfg(feature = "alloc")]
pub fn to_hex(data: &[u8]) -> alloc::string::String {
    use core::fmt::Write;
    let mut s = alloc::string::String::with_capacity(data.len() * 2);
    for b in data {
        write!(s, "{b:02x}").unwrap();
    }
    s
}

#[cfg(test)]
mod tests {
    use super::*;
    use core::fmt::Write;

    #[test]
    fn crc8_known_value() {
        assert_eq!(crc8(b"123456789"), 0xF4); // the standard check value
    }

    #[test]
    fn fletcher_known_value() {
        assert_eq!(fletcher16(b"abcde"), 0xC8F0);
    }

    #[test]
    fn stack_writer_formats_and_overflows() {
        let mut w = StackWriter::<16>::new();
        write!(w, "x = {}", 42).unwrap();
        assert_eq!(w.as_str(), "x = 42");
        assert!(write!(w, "{}", "a very long string").is_err());
    }
}
```

```console
$ cd nostd-lib
$ cargo test -q

running 3 tests
...
test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>


running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
$ cargo build -q --target thumbv7em-none-eabihf && echo "builds for a microcontroller"
builds for a microcontroller
$ cargo build -q --target thumbv7em-none-eabihf --features alloc && echo "with alloc too"
with alloc too
$ cargo build -q --target thumbv7em-none-eabihf --features std 2>&1 | head -4
error[E0463]: can't find crate for `std`
  |
  = note: the `thumbv7em-none-eabihf` target may not support the standard library
  = note: `std` is required by `nostd_lib` because it does not declare `#![no_std]`
```

Building for `thumbv7em-none-eabihf` (an ARM Cortex-M4F microcontroller target, installed with `rustup target add thumbv7em-none-eabihf`) is the real test: that target has **no `std` at all**, so any accidental use of `std` fails to compile. The last command shows what happens when something does need `std` on such a target. The `--features alloc` build compiles because a library only *uses* `alloc`; the final binary must provide the allocator.

Typical things that do not exist in `no_std` and their replacements:

| In `std` | In `no_std` |
|---|---|
| `std::collections::HashMap` | `hashbrown::HashMap` (with a fixed hasher), `BTreeMap` (in `alloc`), `heapless::FnvIndexMap` |
| `Vec`, `String` without an allocator | `heapless::Vec<T, N>`, `heapless::String<N>`, `arrayvec` |
| `println!` | `core::fmt::Write` into a buffer, a UART, `defmt` (efficient embedded logging) |
| `std::sync::Mutex` | `critical-section`, `spin::Mutex`, `embassy_sync` |
| `f32::sqrt`, `sin`, `powf`, … | the `libm` crate: these methods need a math library, so `core` only has the ones that do not (`abs`, `copysign`, `clamp`, `min`/`max`, …) |
| `std::error::Error` | `core::error::Error` (stable since 1.81) |
| `std::time::Instant` | the platform's timer (`embedded-hal` traits, `fugit`, `embassy_time`) |
| thread-local storage, threads | interrupts, RTIC or Embassy tasks |

Many crates follow the convention shown above: a `std` feature, enabled by default, which you turn off with `default-features = false` to get the `no_std` version (for example `serde = { version = "1", default-features = false, features = ["derive"] }`).

---

## 16. A freestanding x86-64 Linux binary

To see what `std` and the C runtime normally do for you, here is a Linux program with **no libc and no `std`**: it defines its own entry point `_start`, talks to the kernel with raw `syscall` instructions, and provides its own panic handler. The same ingredients make up a kernel, a bootloader or a firmware image. (The x86-64 assembly series covers the system-call interface and the process start-up state in depth: [x86-64 assembly](../x86-64-assembly/README.md).)

```toml
# file: freestanding/Cargo.toml
[package]
name = "freestanding"
version = "0.1.0"
edition = "2024"

# No unwinding: there is nothing to unwind into.
[profile.dev]
panic = "abort"

[profile.release]
panic = "abort"
opt-level = "s"
strip = true
```

```toml
# file: freestanding/.cargo/config.toml
# Link without the C runtime start files and without libc, statically.
[target.x86_64-unknown-linux-gnu]
rustflags = [
    "-C", "link-arg=-nostartfiles",
    "-C", "link-arg=-nostdlib",
    "-C", "link-arg=-static",
    "-C", "relocation-model=static",
]
```

```rust
// file: freestanding/src/main.rs
#![no_std] // only `core`
#![no_main] // no Rust `main`: we provide the ELF entry point ourselves

use core::arch::{asm, naked_asm};
use core::ffi::{CStr, c_char, c_int, c_void};
use core::fmt::{self, Write};
use core::panic::PanicInfo;

// ---------- System calls (Linux x86-64: number in rax, args in rdi, rsi, rdx) ----------

fn sys_write(fd: usize, buf: &[u8]) -> isize {
    let ret: isize;
    // SAFETY: write(2) only reads `len` bytes from `ptr`, which is a valid slice.
    unsafe {
        asm!(
            "syscall",
            inlateout("rax") 1isize => ret,   // SYS_write = 1
            in("rdi") fd,
            in("rsi") buf.as_ptr(),
            in("rdx") buf.len(),
            lateout("rcx") _,                 // the syscall instruction clobbers rcx and r11
            lateout("r11") _,
            options(nostack),
        );
    }
    ret
}

fn sys_exit(code: i32) -> ! {
    // SAFETY: exit_group(2) never returns.
    unsafe {
        asm!("syscall", in("rax") 231, in("rdi") code, options(noreturn, nostack)); // SYS_exit_group
    }
}

/// A `core::fmt::Write` sink for a file descriptor: gives us `write!`.
struct Fd(usize);

impl Write for Fd {
    fn write_str(&mut self, s: &str) -> fmt::Result {
        if sys_write(self.0, s.as_bytes()) < 0 { Err(fmt::Error) } else { Ok(()) }
    }
}

// ---------- Entry point ----------

/// The kernel jumps here with the stack pointer at `argc`, followed by the
/// `argv` pointers, a null, the `envp` pointers and a null.
/// At this point rsp is 16-byte aligned, but a normal function expects
/// rsp + 8 to be aligned (as if a `call` had pushed a return address).
/// So `_start` is a naked function that fixes the stack and calls Rust.
#[unsafe(naked)]
#[unsafe(no_mangle)]
pub extern "C" fn _start() -> ! {
    naked_asm!(
        "xor ebp, ebp",      // mark the outermost frame for debuggers
        "mov rdi, rsp",      // first argument: pointer to argc
        "and rsp, -16",      // align the stack
        "call {main}",       // pushes the return address: now aligned like any call
        "ud2",               // main never returns
        main = sym main,
    )
}

extern "C" fn main(stack: *const usize) -> ! {
    // SAFETY: the kernel guarantees this layout at process start.
    let argc = unsafe { *stack };
    let argv = unsafe { stack.add(1) as *const *const c_char };

    let mut out = Fd(1);
    writeln!(out, "Hello from _start: no libc, no std.").unwrap();
    writeln!(out, "argc = {argc}").unwrap();
    for i in 0..argc {
        // SAFETY: argv has argc valid, NUL-terminated strings.
        let arg = unsafe { CStr::from_ptr(*argv.add(i)) };
        writeln!(out, "argv[{i}] = {}", arg.to_str().unwrap_or("<not UTF-8>")).unwrap();
    }

    let sum: u64 = (1..=100).sum();
    writeln!(out, "core still works: sum(1..=100) = {sum}, {:?}", "abc".find('c')).unwrap();

    if argc > 2 {
        panic!("too many arguments: {}", argc - 1);
    }
    sys_exit(0)
}

// ---------- What std normally provides ----------

#[panic_handler]
fn panic(info: &PanicInfo) -> ! {
    let _ = writeln!(Fd(2), "panic: {}", info.message());
    sys_exit(101)
}

// The compiler emits calls to memcpy/memset/memcmp for copies and
// comparisons, and `core` calls strlen. libc normally provides them; here we must. Volatile accesses
// stop LLVM from "optimizing" these loops back into calls to themselves.
#[unsafe(no_mangle)]
pub unsafe extern "C" fn memcpy(dst: *mut c_void, src: *const c_void, n: usize) -> *mut c_void {
    let (d, s) = (dst as *mut u8, src as *const u8);
    for i in 0..n {
        // SAFETY: the caller guarantees both regions are valid for n bytes.
        unsafe { d.add(i).write_volatile(*s.add(i)) };
    }
    dst
}

#[unsafe(no_mangle)]
pub unsafe extern "C" fn memset(dst: *mut c_void, c: c_int, n: usize) -> *mut c_void {
    let d = dst as *mut u8;
    for i in 0..n {
        // SAFETY: the caller guarantees the region is valid for n bytes.
        unsafe { d.add(i).write_volatile(c as u8) };
    }
    dst
}

#[unsafe(no_mangle)]
pub unsafe extern "C" fn memcmp(a: *const c_void, b: *const c_void, n: usize) -> c_int {
    let (a, b) = (a as *const u8, b as *const u8);
    for i in 0..n {
        // SAFETY: the caller guarantees both regions are valid for n bytes.
        let (x, y) = unsafe { (a.add(i).read_volatile(), b.add(i).read_volatile()) };
        if x != y {
            return x as c_int - y as c_int;
        }
    }
    0
}

#[unsafe(no_mangle)]
pub unsafe extern "C" fn bcmp(a: *const c_void, b: *const c_void, n: usize) -> c_int {
    // SAFETY: same contract as memcmp.
    unsafe { memcmp(a, b, n) }
}

// CStr::from_ptr calls strlen.
#[unsafe(no_mangle)]
pub unsafe extern "C" fn strlen(s: *const c_char) -> usize {
    let mut n = 0;
    // SAFETY: the caller guarantees s is NUL-terminated.
    while unsafe { s.add(n).read_volatile() } != 0 {
        n += 1;
    }
    n
}

// The precompiled `core` refers to this symbol even with panic = "abort";
// in debug builds the linker keeps the reference, so define a stub.
#[unsafe(no_mangle)]
extern "C" fn rust_eh_personality() {}
```

```console
$ cd freestanding
$ cargo run -q --release -- one
Hello from _start: no libc, no std.
argc = 2
argv[0] = <any>
argv[1] = one
core still works: sum(1..=100) = 5050, Some(2)
$ cargo run -q --release -- one two three; echo "exit code $?"
Hello from _start: no libc, no std.
argc = 4
argv[0] = <any>
argv[1] = one
argv[2] = two
argv[3] = three
core still works: sum(1..=100) = 5050, Some(2)
panic: too many arguments: 3
exit code 101
$ cargo build -q --release --target-dir target && ls -l target/release/freestanding | awk '{print $5, "bytes"}'
12160 bytes
$ file target/release/freestanding | cut -d, -f1-4
target/release/freestanding: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked
$ ldd target/release/freestanding
	not a dynamic executable
$ strace ./target/release/freestanding 2>&1 >/dev/null | grep -v '^+++'
execve("./target/release/freestanding", ["./target/release/freestanding"], <any>) = 0
write(1, "Hello from _start: no libc, no s"..., 36) = 36
write(1, "argc = ", 7)                  = 7
write(1, "1", 1)                        = 1
write(1, "\n", 1)                       = 1
write(1, "argv[", 5)                    = 5
write(1, "0", 1)                        = 1
write(1, "] = ", 4)                     = 4
write(1, "./target/release/freestanding", 29) = 29
write(1, "\n", 1)                       = 1
write(1, "core still works: sum(1..=100) ="..., 33) = 33
write(1, "5050", 4)                     = 4
write(1, ", ", 2)                       = 2
write(1, "Some", 4)                     = 4
write(1, "(", 1)                        = 1
write(1, "2", 1)                        = 1
write(1, ")", 1)                        = 1
write(1, "\n", 1)                       = 1
exit_group(0)                           = ?
```

What to notice:

- **12 KB**, statically linked, with **no dynamic dependencies** (`ldd`: "not a dynamic executable"). A `std` "hello world" is 445 KB in release mode (see [section 2](#2-build-profiles-what-each-setting-does)), because it includes formatting, panics with backtraces, I/O buffering, thread-locals and the C library start-up code.
- `strace` shows **exactly** the system calls the program makes: `execve` (the start), our `write` calls, and `exit_group`. A `std` "hello world" built the same way makes 64 system calls in total (the dynamic loader opening and mapping libc, `poll` to check that file descriptors 0–2 are open, signal handlers and an alternate signal stack for stack-overflow detection, thread setup, and finally one `write`).
- **Every `write!` piece became its own `write` system call**, because `Fd` has no buffer. `std`'s `stdout` is line-buffered for exactly this reason: system calls cost around 100 ns to 1 µs each.
- `core::fmt` (`write!`, `{:?}`), iterators, `Option`, `str::find`, `CStr`, and `panic!` with formatted messages all work without `std`. What was missing had to be supplied: the entry point, the panic handler, and the C memory functions (`memcpy`, `memset`, `memcmp`, `bcmp`, `strlen`) the compiler and `core` call.

The pieces you must provide in any `no_std` **binary**:

| Piece | Why | Here |
|---|---|---|
| `#![no_main]` + an entry point | there is no C runtime to call `main` | naked `_start` |
| `#[panic_handler]` | `core` panics must go somewhere | print and exit 101 |
| `panic = "abort"` | there is no unwinder | in both profiles |
| `memcpy`, `memset`, `memcmp`, `bcmp` (and maybe `strlen`) | generated by the compiler / used by `core` | written by hand; on embedded targets `compiler_builtins` provides them |
| link flags | do not link `crt1.o` and libc | `.cargo/config.toml` |
| `#[global_allocator]` | only if you use `alloc` | not needed |

Three problems came up while building this example, and they are typical:

1. The first version had a plain Rust `extern "C" fn _start()` and **crashed with SIGSEGV** in release mode. At `_start`, the kernel leaves `rsp` 16-byte aligned, but the compiler assumes that a function is entered by a `call`, which pushes 8 bytes, so it expects `rsp + 8` to be aligned. Aligned SSE stores to the stack then fault. The fix is the **naked function** (`#[unsafe(naked)]`, stable since Rust 1.88) that aligns the stack and *calls* the Rust function.
2. The debug build failed to link with `undefined symbol: memset` and `undefined symbol: rust_eh_personality`, while the release build linked. Unoptimized code calls `memset` to zero arrays, and the pre-compiled `core` (built with unwinding) references the personality routine, which the release build's dead-code elimination happened to remove.
3. Declaring `memset(dst: *mut u8, ...)` triggered the new warning `suspicious_runtime_symbol_definitions`: the compiler checks that your definitions of runtime symbols have the expected C signature (`*mut c_void`, `c_int`).

---

## 17. Embedded Rust

Embedded Rust means `no_std` programs that run directly on a microcontroller: no operating system, kilobytes of RAM, peripherals controlled by writing to memory-mapped registers. Rust's guarantees matter a lot here: no data races between interrupts and the main loop, no null pointers, no buffer overflows, and zero-cost abstractions over registers.

### The layers

| Layer | Crates | Role |
|---|---|---|
| Architecture support | `cortex-m`, `cortex-m-rt`, `riscv`, `riscv-rt` | CPU registers, interrupts, start-up code, vector table, linker script |
| Peripheral Access Crate (PAC) | `stm32f4`, `nrf52840-pac`, `rp235x-pac` … (generated by `svd2rust` from the vendor's SVD file) | one safe-ish API per register and bit field of one chip |
| Hardware Abstraction Layer (HAL) | `stm32f4xx-hal`, `nrf-hal`, `rp235x-hal`, `esp-hal`, `embassy-stm32` | GPIO pins, UART, SPI, I2C, timers with a friendly API; implements… |
| **`embedded-hal`** traits (1.0) | `embedded-hal`, `embedded-hal-async`, `embedded-hal-nb`, `embedded-io` | `OutputPin`, `InputPin`, `DelayNs`, `SpiDevice`, `I2c`, … the contract between HALs and drivers |
| Drivers | `ssd1306`, `bme280`, `lis3dh`, … | written once against `embedded-hal`, work on every chip |
| Frameworks | **Embassy** (async executor and HALs), **RTIC** (interrupt-driven, compile-time-checked concurrency) | structure for real firmware |
| Tools | `probe-rs` (flash and debug through a debug probe), `defmt` (compact logging), `flip-link` (stack overflow protection), `cargo-binutils` | development workflow |

The key idea is **`embedded-hal`**: a driver for a sensor or display is generic over the traits, so the same driver crate works with an STM32, a Nordic, an RP2040 or an ESP32. And because the traits are plain Rust traits, drivers can be **unit-tested on your PC** with mock pins.

### A driver written against `embedded-hal`

```toml
# file: blinky/Cargo.toml
[package]
name = "blinky"
version = "0.1.0"
edition = "2024"

[dependencies]
embedded-hal = "1.0.0"
```

```rust
// file: blinky/src/lib.rs
//! A hardware-independent LED driver: works with any pin type that
//! implements `OutputPin` and any delay that implements `DelayNs`.
#![cfg_attr(not(test), no_std)]

use embedded_hal::delay::DelayNs;
use embedded_hal::digital::OutputPin;

pub struct Blinker<P, D> {
    led: P,
    delay: D,
}

impl<P: OutputPin, D: DelayNs> Blinker<P, D> {
    pub fn new(led: P, delay: D) -> Self {
        Self { led, delay }
    }

    /// Blink `times` times with the given on/off durations.
    pub fn blink(&mut self, times: u32, on_ms: u32, off_ms: u32) -> Result<(), P::Error> {
        for _ in 0..times {
            self.led.set_high()?;
            self.delay.delay_ms(on_ms);
            self.led.set_low()?;
            self.delay.delay_ms(off_ms);
        }
        Ok(())
    }

    /// Morse code: dot = 1 unit on, dash = 3 units on, 1 unit between symbols.
    pub fn morse(&mut self, code: &str, unit_ms: u32) -> Result<(), P::Error> {
        for symbol in code.chars() {
            let on = if symbol == '-' { 3 * unit_ms } else { unit_ms };
            self.blink(1, on, unit_ms)?;
        }
        Ok(())
    }

    /// Give the pin and the delay back (e.g. to use them elsewhere).
    pub fn release(self) -> (P, D) {
        (self.led, self.delay)
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use core::convert::Infallible;

    /// A fake pin that records every change.
    #[derive(Default)]
    struct MockPin {
        log: Vec<bool>,
    }
    impl embedded_hal::digital::ErrorType for MockPin {
        type Error = Infallible;
    }
    impl OutputPin for MockPin {
        fn set_low(&mut self) -> Result<(), Infallible> {
            self.log.push(false);
            Ok(())
        }
        fn set_high(&mut self) -> Result<(), Infallible> {
            self.log.push(true);
            Ok(())
        }
    }

    /// A fake delay that adds up the requested time instead of waiting.
    #[derive(Default)]
    struct MockDelay {
        total_ns: u64,
    }
    impl DelayNs for MockDelay {
        fn delay_ns(&mut self, ns: u32) {
            self.total_ns += ns as u64;
        }
    }

    #[test]
    fn blinks_the_right_number_of_times() {
        let mut b = Blinker::new(MockPin::default(), MockDelay::default());
        b.blink(3, 100, 50).unwrap();
        let (pin, delay) = b.release();
        assert_eq!(pin.log, [true, false, true, false, true, false]);
        assert_eq!(delay.total_ns, 3 * 150 * 1_000_000);
    }

    #[test]
    fn morse_sos_timing() {
        let mut b = Blinker::new(MockPin::default(), MockDelay::default());
        b.morse("...---...", 10).unwrap();
        let (pin, delay) = b.release();
        assert_eq!(pin.log.len(), 18);
        // 6 dots × (10 + 10) + 3 dashes × (30 + 10) = 240 ms
        assert_eq!(delay.total_ns, 240 * 1_000_000);
    }
}
```

```console
$ cd blinky
$ cargo test -q

running 2 tests
..
test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>


running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
```

The driver never mentions a chip, a register or a clock. `DelayNs` provides `delay_ns`; `delay_us` and `delay_ms` have default implementations in terms of it, which is why the mock only implements one method.

### Firmware for a Cortex-M4F, run in QEMU

Now a complete firmware image for an ARM Cortex-M4 with floating-point unit (`thumbv7em-none-eabihf`: Thumb-2 instructions, ARMv7E-M, hard-float ABI). Without a board on the desk, we run it in **QEMU**'s model of the Arm **MPS2-AN386** development board (`qemu-system-arm -machine mps2-an386`), which has a Cortex-M4, 4 MB of flash-like memory at address 0, 4 MB of RAM at `0x2000_0000`, a UART and an LED register. The firmware uses the two libraries above unchanged.

```toml
# file: firmware/Cargo.toml
[package]
name = "firmware"
version = "0.1.0"
edition = "2024"

[dependencies]
cortex-m = { version = "0.7.10", features = ["critical-section-single-core"] }
cortex-m-rt = "0.7.7"
cortex-m-semihosting = "0.6.0"
embedded-hal = "1.0.0"
blinky = { path = "../blinky" }
nostd-lib = { path = "../nostd-lib" }

[profile.release]
opt-level = "s"     # flash is small: optimize for size
lto = true
codegen-units = 1
debug = true        # debug info is not loaded onto the chip; keep it for gdb
```

`cortex-m-rt` provides the vector table, the reset handler (which initializes `.data` and `.bss` and then calls your `#[entry]` function) and a linker script `link.x`. That script includes a file **`memory.x`**, which describes the chip's memory and must be found on the linker's search path. Project templates (`cortex-m-quickstart`) keep `memory.x` in the project root and copy it into Cargo's `OUT_DIR` with a build script. Here the build script writes it directly, so the memory map is right next to the code:

```rust
// file: firmware/build.rs
use std::{env, fs, path::PathBuf};

// MPS2-AN386 as modeled by QEMU: code memory at 0, SRAM at 0x2000_0000.
const MEMORY_X: &str = "\
MEMORY
{
  FLASH : ORIGIN = 0x00000000, LENGTH = 4M
  RAM   : ORIGIN = 0x20000000, LENGTH = 4M
}
";

fn main() {
    let out = PathBuf::from(env::var_os("OUT_DIR").unwrap());
    fs::write(out.join("memory.x"), MEMORY_X).unwrap();
    // Let the linker find memory.x when link.x includes it.
    println!("cargo:rustc-link-search={}", out.display());
    println!("cargo:rerun-if-changed=build.rs");
}
```

`.cargo/config.toml` selects the target, passes the linker script, and makes `cargo run` start QEMU (the **runner** receives the path of the built ELF file as its last argument):

```toml
# file: firmware/.cargo/config.toml
[build]
target = "thumbv7em-none-eabihf"

[target.thumbv7em-none-eabihf]
runner = "qemu-system-arm -cpu cortex-m4 -machine mps2-an386 -nographic -semihosting-config enable=on,target=native -kernel"
rustflags = ["-C", "link-arg=-Tlink.x"]
```

```rust
// file: firmware/src/main.rs
#![no_std]
#![no_main]

use core::convert::Infallible;
use core::fmt::Write;

use blinky::Blinker;
use cortex_m::delay::Delay;
use cortex_m_rt::entry;
use cortex_m_semihosting::debug;
use embedded_hal::digital::{ErrorType, OutputPin};
use nostd_lib::{StackWriter, crc8};

// ---------- A minimal UART driver (ARM CMSDK APB UART) ----------

const UART0_BASE: usize = 0x4000_4000;
const UART_DATA: *mut u32 = UART0_BASE as *mut u32;
const UART_STATE: *const u32 = (UART0_BASE + 0x04) as *const u32;
const UART_CTRL: *mut u32 = (UART0_BASE + 0x08) as *mut u32;
const UART_BAUDDIV: *mut u32 = (UART0_BASE + 0x10) as *mut u32;

struct Uart;

impl Uart {
    fn init() -> Self {
        // SAFETY: these are the UART's documented registers; we are the only user.
        unsafe {
            UART_BAUDDIV.write_volatile(16);
            UART_CTRL.write_volatile(1); // bit 0: transmitter enable
        }
        Uart
    }
}

impl Write for Uart {
    fn write_str(&mut self, s: &str) -> core::fmt::Result {
        for byte in s.bytes() {
            // SAFETY: memory-mapped UART registers (see above).
            unsafe {
                while UART_STATE.read_volatile() & 1 != 0 {} // bit 0: TX buffer full
                UART_DATA.write_volatile(byte as u32);
            }
        }
        Ok(())
    }
}

// ---------- An embedded-hal OutputPin for one of the board's LEDs ----------

const FPGAIO_LED: *mut u32 = 0x4002_8000 as *mut u32;

struct Led {
    bit: u32,
}

impl ErrorType for Led {
    type Error = Infallible;
}

impl OutputPin for Led {
    fn set_high(&mut self) -> Result<(), Infallible> {
        // SAFETY: LED register of the MPS2 FPGA I/O block.
        unsafe { FPGAIO_LED.write_volatile(FPGAIO_LED.read_volatile() | (1 << self.bit)) };
        Ok(())
    }
    fn set_low(&mut self) -> Result<(), Infallible> {
        // SAFETY: as above.
        unsafe { FPGAIO_LED.write_volatile(FPGAIO_LED.read_volatile() & !(1 << self.bit)) };
        Ok(())
    }
}

/// An OutputPin wrapper that reports every change on the UART.
struct Traced<'a, P> {
    pin: P,
    uart: &'a mut Uart,
}

impl<P: OutputPin> ErrorType for Traced<'_, P> {
    type Error = P::Error;
}

impl<P: OutputPin> OutputPin for Traced<'_, P> {
    fn set_high(&mut self) -> Result<(), P::Error> {
        self.pin.set_high()?;
        // SAFETY: reading the LED register has no side effects.
        let leds = unsafe { FPGAIO_LED.read_volatile() };
        let _ = writeln!(self.uart, "  LED on  (register = {leds:#04b})");
        Ok(())
    }
    fn set_low(&mut self) -> Result<(), P::Error> {
        self.pin.set_low()?;
        let leds = unsafe { FPGAIO_LED.read_volatile() };
        let _ = writeln!(self.uart, "  LED off (register = {leds:#04b})");
        Ok(())
    }
}

#[entry]
fn main() -> ! {
    let mut uart = Uart::init();
    writeln!(uart, "firmware: hello from a Cortex-M4F").unwrap();

    // Library code from section 15 runs unchanged.
    writeln!(uart, "crc8(\"123456789\") = {:#04x}", crc8(b"123456789")).unwrap();
    let mut w = StackWriter::<32>::new();
    write!(w, "{} + {} = {}", 2.5f32, 0.25f32, 2.5f32 + 0.25).unwrap(); // hardware float
    writeln!(uart, "formatted without a heap: {}", w.as_str()).unwrap();

    // The core peripherals (SysTick, NVIC, ...) can be taken exactly once.
    let core = cortex_m::Peripherals::take().unwrap();
    let delay = Delay::new(core.SYST, 25_000_000); // SysTick at the 25 MHz core clock
    let led = Traced { pin: Led { bit: 0 }, uart: &mut uart };

    // The hardware-independent driver from the blinky crate.
    let mut blinker = Blinker::new(led, delay);
    blinker.blink(2, 50, 50).unwrap();
    let (_led, _delay) = blinker.release();

    writeln!(uart, "done, exiting QEMU").unwrap();
    debug::exit(debug::EXIT_SUCCESS); // semihosting: ask the debugger/QEMU to exit
    loop {
        cortex_m::asm::wfi(); // on real hardware: sleep until an interrupt
    }
}

#[panic_handler]
fn panic(info: &core::panic::PanicInfo) -> ! {
    let _ = writeln!(Uart, "PANIC: {info}");
    debug::exit(debug::EXIT_FAILURE);
    loop {}
}
```

```console
$ cd firmware
$ timeout 60 cargo run -q --release
firmware: hello from a Cortex-M4F
crc8("123456789") = 0xf4
formatted without a heap: 2.5 + 0.25 = 2.75
  LED on  (register = 0b01)
  LED off (register = 0b00)
  LED on  (register = 0b01)
  LED off (register = 0b00)
done, exiting QEMU
$ cargo build -q --release --target-dir target && $(rustc --print sysroot)/lib/rustlib/x86_64-unknown-linux-gnu/bin/llvm-size target/thumbv7em-none-eabihf/release/firmware
   text	   data	    bss	    dec	    hex	filename
  <any>	target/thumbv7em-none-eabihf/release/firmware
```

The exact numbers depend on where you build: panic messages embed source file paths, so a project in a directory with a longer name produces a few more bytes. Here it was about 24.9 KB of code (`text`) and 4 bytes of `bss`.


What happened:

- `cargo run` cross-compiled for `thumbv7em-none-eabihf`, linked with `link.x` + `memory.x`, and the **runner** started QEMU with the ELF file. Everything the firmware prints goes through our UART driver to QEMU's serial console (`-nographic` connects it to the terminal).
- The `Blinker` from the `blinky` crate, unit-tested on the PC with mocks, drove the board's LED register. `Delay` from the `cortex-m` crate implements `embedded_hal::delay::DelayNs` with the **SysTick** timer.
- `debug::exit` uses **semihosting** (a debug channel where the target asks the host to do something) to stop QEMU with a success status. Without it, the firmware would sleep in its loop forever, which is what real firmware does. On real hardware without a debugger attached, a semihosting call stops the CPU with a breakpoint fault, so remove such calls from production builds.
- `llvm-size` shows **24.9 KB of code** (`text`), no initialized data, 4 bytes of zero-initialized RAM (`bss`). Most of the code is `core::fmt`, in particular **float formatting**: printing `2.75` pulls in a complete float-to-decimal algorithm. Firmware that only formats integers is typically 5–10 KB; `defmt` avoids most formatting code on the device.
- Peripherals follow the **singleton** pattern: `cortex_m::Peripherals::take()` returns `Some` once and `None` afterwards, so two parts of the program cannot both own the SysTick timer. HALs do the same for every pin and peripheral, which turns "two drivers fighting over one pin" into a compile-time ownership error.

The hand-written register access (`write_volatile` on raw addresses) is what PACs generate for you, with names and bit fields from the vendor's description file: `dp.UART0.ctrl.write(|w| w.txen().set_bit())`. **Volatile** accesses are essential for memory-mapped registers: the compiler must not merge, reorder or remove them, even if it thinks the value is never read.

### From QEMU to a real board

On real hardware the structure stays the same; what changes:

- Use the chip's **HAL** instead of hand-written register code: `let gpioa = dp.GPIOA.split(); let led = gpioa.pa5.into_push_pull_output();` gives an `OutputPin`, which you pass to `Blinker` unchanged.
- Flash and debug with **probe-rs** and a debug probe (ST-Link, J-Link, CMSIS-DAP): set `runner = "probe-rs run --chip STM32F411RETx"` and `cargo run` flashes the chip and streams its logs.
- Log with **`defmt`** instead of formatting on the device: it sends compact indexes and formats on the host, which saves flash and time.
- Use **Embassy** for `async` drivers and timers (`Timer::after_millis(50).await`), or **RTIC** for interrupt-driven designs, instead of busy-wait delays.
- Watch the binary size (`cargo size`, from `cargo-binutils`) and RAM use; enable `flip-link` to turn stack overflows into a clean fault.

None of this was run here (no hardware). The Rust on Embedded book and the Embassy book are the next steps; see [Official references](#21-official-references).

---

## 18. WebAssembly

**WebAssembly** (Wasm) is a portable, sandboxed bytecode format. A Wasm module has no access to anything outside itself (no files, no network, no clock) except the functions its **host** chooses to give it. Hosts include every web browser, Node.js and Deno, and standalone runtimes such as Wasmtime and Wasmer used for plugins, serverless functions and edge computing. Rust is one of the best languages for Wasm: no garbage collector or runtime to ship, small binaries, and first-class targets.

| Target | Host interface | Use for |
|---|---|---|
| `wasm32-unknown-unknown` | none: only what you import explicitly | browsers and JavaScript (with `wasm-bindgen`), plugins with a custom interface |
| `wasm32-wasip1` | WASI preview 1 (POSIX-like: files, clock, args, env, random) | command-line programs and libraries in Wasmtime, Wasmer, Node's `node:wasi` |
| `wasm32-wasip2` | WASI 0.2, the **component model** (typed interfaces in WIT, sockets, HTTP) | modern server-side Wasm: Wasmtime, Spin, wasmCloud |
| `wasm32v1-none` | none, and only Wasm 1.0 features | hosts that support no post-1.0 extensions |

Install targets with `rustup target add wasm32-unknown-unknown wasm32-wasip1 wasm32-wasip2`. The runtimes used here: **Node.js 24** (already installed) for `wasm32-unknown-unknown`, and **Wasmtime 51.0.1**, installed with `cargo install --locked wasmtime-cli` (compiling it, together with `cargo-show-asm` and `wasm-bindgen-cli`, took 19 minutes on this busy machine; prebuilt binaries are available from the Wasmtime releases page).

### Raw exports: Rust functions called from JavaScript

The lowest level: a `cdylib` crate whose `#[unsafe(no_mangle)] pub extern "C"` functions become **exports** of the Wasm module. Only numbers (`i32`, `i64`, `f32`, `f64`) cross the boundary; anything else (strings, arrays) must be passed as a pointer and a length into the module's **linear memory**, a single growable byte array that JavaScript can also read and write.

```toml
# file: wasm-calc/Cargo.toml
[package]
name = "wasm-calc"
version = "0.1.0"
edition = "2024"

[lib]
crate-type = ["cdylib"]   # produce a .wasm module, not a Rust library

[profile.release]
opt-level = "s"
lto = true
codegen-units = 1
panic = "abort"
strip = true
```

```rust
// file: wasm-calc/src/lib.rs
//! Plain exports for any Wasm host. No wasm-bindgen: we do the plumbing by hand.

/// Numbers cross the boundary directly.
#[unsafe(no_mangle)]
pub extern "C" fn add(a: i32, b: i32) -> i32 {
    a.wrapping_add(b)
}

#[unsafe(no_mangle)]
pub extern "C" fn fib(n: u32) -> u64 {
    (0..n).fold((0u64, 1u64), |(a, b), _| (b, a.wrapping_add(b))).0
}

/// The host needs memory inside the module to pass data in:
/// it calls `alloc`, writes the bytes, calls the function, then `dealloc`.
#[unsafe(no_mangle)]
pub extern "C" fn alloc(len: usize) -> *mut u8 {
    let mut buf = Vec::<u8>::with_capacity(len);
    let ptr = buf.as_mut_ptr();
    std::mem::forget(buf); // the host now owns this memory
    ptr
}

/// # Safety
/// `ptr` and `len` must come from a previous `alloc(len)` call.
#[unsafe(no_mangle)]
pub unsafe extern "C" fn dealloc(ptr: *mut u8, len: usize) {
    // SAFETY: rebuilds the Vec that `alloc` forgot, so it is freed.
    drop(unsafe { Vec::from_raw_parts(ptr, 0, len) });
}

/// Sums `len` f64 values that the host wrote at `ptr`.
///
/// # Safety
/// `ptr` must point to `len` valid f64 values in linear memory.
#[unsafe(no_mangle)]
pub unsafe extern "C" fn sum_f64(ptr: *const f64, len: usize) -> f64 {
    // SAFETY: guaranteed by the caller.
    let values = unsafe { std::slice::from_raw_parts(ptr, len) };
    values.iter().sum()
}

/// Upper-cases a UTF-8 string in place; returns the number of bytes changed.
///
/// # Safety
/// `ptr` must point to `len` bytes of valid UTF-8.
#[unsafe(no_mangle)]
pub unsafe extern "C" fn shout(ptr: *mut u8, len: usize) -> usize {
    // SAFETY: guaranteed by the caller.
    let bytes = unsafe { std::slice::from_raw_parts_mut(ptr, len) };
    let mut changed = 0;
    for b in bytes {
        if b.is_ascii_lowercase() {
            b.make_ascii_uppercase();
            changed += 1;
        }
    }
    changed
}
```

```js
// file: wasm-calc/run.mjs
// Load the module with Node's built-in WebAssembly API (the same API browsers have).
import { readFile } from "node:fs/promises";

const bytes = await readFile("target/wasm32-unknown-unknown/release/wasm_calc.wasm");
const { instance } = await WebAssembly.instantiate(bytes, {}); // no imports needed
const { add, fib, alloc, dealloc, sum_f64, shout, memory } = instance.exports;

console.log("exports:", Object.keys(instance.exports).join(", "));
console.log("add(2, 40) =", add(2, 40));
console.log("fib(90) =", fib(90)); // u64 arrives as a JavaScript BigInt

// Pass an array: allocate inside the module, copy in, call, free.
const values = [1.5, 2.5, 3.25];
const ptr = alloc(values.length * 8);
new Float64Array(memory.buffer, ptr, values.length).set(values);
console.log("sum_f64 =", sum_f64(ptr, values.length));
dealloc(ptr, values.length * 8);

// Pass a string: encode to UTF-8 bytes, let Rust modify them in place.
const text = new TextEncoder().encode("hello from wasm");
const sp = alloc(text.length);
new Uint8Array(memory.buffer, sp, text.length).set(text);
const changed = shout(sp, text.length);
const result = new TextDecoder().decode(new Uint8Array(memory.buffer, sp, text.length));
console.log(`shout: "${result}" (${changed} bytes changed)`);
dealloc(sp, text.length);
console.log("linear memory:", memory.buffer.byteLength / 65536, "pages of 64 KiB");
```

```console
$ cd wasm-calc
$ cargo build -q --release --target wasm32-unknown-unknown --target-dir target
$ ls -l target/wasm32-unknown-unknown/release/wasm_calc.wasm | awk '{print $5, "bytes"}'
14006 bytes
$ node run.mjs
exports: memory, add, alloc, dealloc, fib, shout, sum_f64
add(2, 40) = 42
fib(90) = 2880067194370816120n
sum_f64 = 7.25
shout: "HELLO FROM WASM" (13 bytes changed)
linear memory: 18 pages of 64 KiB
```

Things to notice:

- The module is **14 KB**. The exports list contains our functions plus `memory`, the linear memory. Even a module with no explicit imports can only compute and touch its own memory: that is the sandbox.
- `fib(90)` returns a `u64`, which JavaScript receives as a **`BigInt`** (the `n` suffix). `i32`, `f32` and `f64` become ordinary numbers.
- To pass the array and the string, JavaScript called `alloc` (which runs Rust's allocator inside the module), wrote the bytes into `memory.buffer`, and passed the **offset** as a pointer. Wasm pointers are 32-bit offsets into linear memory; out-of-bounds accesses trap instead of corrupting the host.
- Memory grows in **64 KiB pages**; 18 pages (1.1 MiB) is Rust's default initial size (1 MiB of stack plus static data and heap).
- Every detail here (who frees, UTF-8 encoding, lengths) is a contract written by hand. That is what `wasm-bindgen` automates.

### `wasm-bindgen`: rich types between Rust and JavaScript

Doing the memory plumbing by hand for every string is tedious and error-prone. **`wasm-bindgen`** generates it: you annotate Rust items with `#[wasm_bindgen]`, and the `wasm-bindgen` command-line tool produces a JavaScript (and TypeScript) wrapper that converts strings, arrays, structs, closures, `Result`s (as exceptions) and JavaScript objects automatically. `js-sys` exposes JavaScript built-ins and `web-sys` the browser APIs (DOM, `fetch`, canvas, WebGL).

```toml
# file: wasm-greet/Cargo.toml
[package]
name = "wasm-greet"
version = "0.1.0"
edition = "2024"

[lib]
crate-type = ["cdylib"]

[dependencies]
# The wasm-bindgen CLI version must match this version exactly.
wasm-bindgen = "=0.2.130"

[profile.release]
opt-level = "s"
lto = true
```

```rust
// file: wasm-greet/src/lib.rs
use wasm_bindgen::prelude::*;

// Import a JavaScript function into Rust.
#[wasm_bindgen]
extern "C" {
    #[wasm_bindgen(js_namespace = console)]
    fn log(s: &str);
}

/// Strings in, String out: wasm-bindgen handles the encoding and the memory.
#[wasm_bindgen]
pub fn greet(name: &str) -> String {
    log(&format!("greet() called with {name:?}"));
    format!("Hello, {name}! (from Rust)")
}

/// Result<T, JsError> becomes a JavaScript exception on Err.
#[wasm_bindgen]
pub fn parse_port(s: &str) -> Result<u16, JsError> {
    s.trim().parse::<u16>().map_err(|e| JsError::new(&format!("bad port {s:?}: {e}")))
}

/// Slices and Vec of numbers map to typed arrays.
#[wasm_bindgen]
pub fn normalize(values: &[f64]) -> Vec<f64> {
    let max = values.iter().cloned().fold(f64::MIN, f64::max);
    values.iter().map(|v| v / max).collect()
}

/// A Rust struct exported as a JavaScript class.
#[wasm_bindgen]
pub struct Counter {
    count: u32,
    step: u32,
}

#[wasm_bindgen]
impl Counter {
    #[wasm_bindgen(constructor)]
    pub fn new(step: u32) -> Counter {
        Counter { count: 0, step }
    }
    pub fn tick(&mut self) -> u32 {
        self.count += self.step;
        self.count
    }
    #[wasm_bindgen(getter)]
    pub fn count(&self) -> u32 {
        self.count
    }
}
```

```js
// file: wasm-greet/test.cjs
const { greet, parse_port, normalize, Counter } = require("./pkg/wasm_greet.js");

console.log(greet("Wasm"));
console.log("port:", parse_port(" 8080 "));
try {
  parse_port("99999");
} catch (e) {
  console.log("caught:", e.message);
}
console.log("normalized:", Array.from(normalize(new Float64Array([1, 2, 4]))));
const c = new Counter(5);
c.tick();
c.tick();
console.log("counter:", c.count);
c.free(); // Rust memory is not garbage-collected: free explicitly (or use `using`)
```

```console
$ cd wasm-greet
$ cargo build -q --release --target wasm32-unknown-unknown --target-dir target
$ wasm-bindgen --target nodejs --out-dir pkg target/wasm32-unknown-unknown/release/wasm_greet.wasm
$ ls pkg
wasm_greet.d.ts
wasm_greet.js
wasm_greet_bg.wasm
wasm_greet_bg.wasm.d.ts
$ node test.cjs
greet() called with "Wasm"
Hello, Wasm! (from Rust)
port: 8080
caught: bad port "99999": number too large to fit in target type
normalized: [ 0.25, 0.5, 1 ]
counter: 10
$ grep -E '^export (function|class)' pkg/wasm_greet.d.ts
export class Counter {
export function greet(name: string): string;
export function normalize(values: Float64Array | number[]): Float64Array;
export function parse_port(s: string): number;
```

`wasm-bindgen` read the `#[wasm_bindgen]` metadata from the `.wasm` file and generated `wasm_greet.js` (the glue: string encoding, memory management, the `Counter` class) and `wasm_greet.d.ts` (TypeScript types). `--target nodejs` produces CommonJS for Node; `--target web` produces an ES module for browsers, `--target bundler` one for webpack or Vite.

Notice the mapping: `&str` and `String` became `string`, `&[f64]` became `Float64Array | number[]` and `Vec<f64>` became `Float64Array`, `Result<u16, JsError>` became `number` plus a thrown `Error`, and the struct became a class whose memory lives in Rust: call `free()` when done (JavaScript's garbage collector does not know about it; recent versions also register a `FinalizationRegistry` as a safety net). The `wasm-bindgen` CLI version **must equal** the `wasm-bindgen` crate version (both 0.2.130 here), which is why the dependency is pinned with `=`.

For real projects, the build tools wrap these steps: **`wasm-pack`** (0.15.1; `wasm-pack build --target web` builds, runs `wasm-bindgen` and `wasm-opt`, and writes an npm package) and **Trunk** (builds and serves a Rust web app). Web UI frameworks built on `wasm-bindgen` include **Leptos**, **Dioxus** and **Yew**. None of these were used here.

### WASI: command-line programs in a sandbox

With a WASI target, ordinary `std` code works: `println!`, `std::env::args`, `std::fs`, `std::time`. The runtime maps them to the host, **but only what you grant**: a file is visible only inside a directory passed with `--dir`, and environment variables only if passed with `--env`.

```toml
# file: wasi-app/Cargo.toml
[package]
name = "wasi-app"
version = "0.1.0"
edition = "2024"
```

```toml
# file: wasi-app/.cargo/config.toml
# `cargo run --target wasm32-wasip2` runs the module in Wasmtime,
# granting access to the current directory (as "." inside the sandbox).
[target.wasm32-wasip2]
runner = "wasmtime run --dir .::. --env GREETING"

[target.wasm32-wasip1]
runner = "wasmtime run --dir .::."
```

```rust
// file: wasi-app/src/main.rs
use std::fs;
use std::io::Write;

fn main() {
    use std::env::consts::{ARCH, FAMILY, OS};
    println!("ARCH {ARCH:?}, FAMILY {FAMILY:?}, OS {OS:?}, cfg!(target_os = \"wasi\"): {}", cfg!(target_os = "wasi"));
    println!("WASI version: {}", if cfg!(target_env = "p2") { "0.2 (p2)" } else { "preview 1 (p1)" });
    let args: Vec<String> = std::env::args().collect();
    println!("args: {:?}", &args[1..]);
    println!("GREETING = {:?}", std::env::var("GREETING").ok());
    println!("HOME     = {:?}", std::env::var("HOME").ok()); // not granted

    // Files: only inside the directories granted with --dir.
    let mut f = fs::File::create("from-wasm.txt").expect("create");
    writeln!(f, "written inside the sandbox").unwrap();
    println!("read back: {:?}", fs::read_to_string("from-wasm.txt").unwrap().trim());
    match fs::read_to_string("/etc/hostname") {
        Ok(_) => println!("/etc/hostname: readable"),
        Err(e) => println!("/etc/hostname: {e}"),
    }

    let primes = (2..50_000u32).filter(|n| (2..*n).take_while(|d| d * d <= *n).all(|d| n % d != 0)).count();
    println!("{primes} primes below 50000");
}
```

```console
$ cd wasi-app
$ GREETING=hi cargo run -q --release --target wasm32-wasip2 -- one two
ARCH "wasm32", FAMILY "", OS "", cfg!(target_os = "wasi"): true
WASI version: 0.2 (p2)
args: ["one", "two"]
GREETING = Some("hi")
HOME     = None
read back: "written inside the sandbox"
/etc/hostname: No such file or directory (os error 44)
5133 primes below 50000
$ cat from-wasm.txt
written inside the sandbox
$ cargo run -q --release --target wasm32-wasip1 -- p1
ARCH "wasm32", FAMILY "", OS "", cfg!(target_os = "wasi"): true
WASI version: preview 1 (p1)
args: ["p1"]
GREETING = None
HOME     = None
read back: "written inside the sandbox"
/etc/hostname: No such file or directory (os error 44)
5133 primes below 50000
```

What the sandbox did:

- `--dir .::.` granted the current directory (host path `.` mapped to guest path `.`), so the module could create and read `from-wasm.txt`, and the file really appeared on the host. `/etc/hostname` does not exist **for the module**: nothing outside the granted directory is visible. (Error 44 is WASI's `ENOENT`.)
- `--env GREETING` passed one environment variable; `HOME` was not passed, so the module cannot see it. In the `wasip1` run, the runner configuration did not pass `GREETING` either.
- `std` works normally: arguments, environment, files, formatting, `Instant`.
- A surprise: **`std::env::consts::OS` is the empty string** on WASI (and `FAMILY` too), even though `cfg!(target_os = "wasi")` is true and the documentation lists `"wasi"` as a possible value. The standard library defines these constants as empty for all Wasm targets except Emscripten. Use `cfg!(target_os = "wasi")` and `cfg!(target_env = "p2")` to detect WASI at compile time.

`wasm32-wasip2` produces a **component** (a module wrapped with typed WIT interfaces); `wasm32-wasip1` produces a plain core module. Wasmtime runs both. Components can be composed with components written in other languages, and can implement standard interfaces such as `wasi:http/incoming-handler` to become an HTTP server in hosts like Spin or `wasmtime serve`.

To **embed** Wasm in a Rust program (plugins), use the `wasmtime` crate as a library: create an `Engine`, compile a `Module` or `Component`, link host functions, and call exports. That turns untrusted plugin code into sandboxed, resource-limited calls.

### Keeping Wasm small

Download size matters on the web. The usual steps:

- `opt-level = "s"` or `"z"`, `lto = true`, `codegen-units = 1`, `panic = "abort"`, `strip = true` (as in `wasm-calc` above).
- Avoid `format!` and `{:?}` in hot builds (formatting code is the biggest single item, as on microcontrollers), and avoid pulling in large crates for small tasks.
- Run **`wasm-opt -Oz`** from Binaryen (not installed here; `wasm-pack` runs it automatically). It typically saves another 10–20%.
- Serve with Brotli or gzip compression.
- `twiggy` (crate `twiggy`) shows what takes space in a `.wasm` file.

---

## 19. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Measuring a debug build | "Rust is slower than Python" | `cargo run --release`, `cargo bench` |
| Benchmark result unused or input constant | nanosecond timings for heavy work | `std::hint::black_box` on inputs and outputs; check that time grows with input size |
| LLVM solved the benchmark symbolically | constant time regardless of `n` | use work with data dependencies; look at the assembly |
| `cargo bench -- --some-criterion-flag` | `error: Unrecognized option` from the lib's test harness | `cargo bench --bench NAME -- ...` or `bench = false` in `[lib]` |
| Trusting one benchmark run on a busy machine | "significant" regressions and improvements that are noise | quiet machine, repeat, keep a control benchmark |
| Relying on overflow behavior of `+` | panics in debug, silent wrap in release | `wrapping_*`, `checked_*`, `saturating_*`, `Wrapping<T>` |
| `-C target-cpu=native` on a build you distribute | `SIGILL` (illegal instruction) on other machines | a conservative level (`x86-64-v2`/`v3`) plus runtime detection |
| Expecting LTO or `opt-level=3` to fix a slow algorithm | a few percent gain at most | profile; fix the algorithm and the data layout |
| `format!`/`to_string`/`clone` in a hot loop | allocator dominates profiles | reuse buffers, `write!` into a `String`, borrow |
| Quadratic string building (`s = s + &x` / `format!("{s}{x}")`) | fine in tests, very slow on real data | `push_str`, `String::with_capacity`, `join` |
| Enum with one huge variant | `Vec<Enum>` uses far more memory than expected | box the large variant; check `size_of` |
| `Option<u32>` ids | 8 bytes instead of 4 | `Option<NonZeroU32>` |
| Depending on `repr(Rust)` field order | breaks with a compiler update | `#[repr(C)]` when layout matters |
| Reference to a `repr(packed)` field | error E0793 | copy the field by value, or `&raw const` + `read_unaligned` |
| Function "missing" from `--emit asm`/`cargo asm` | the function is not in the listing | it was inlined or is cross-crate-inlinable: `#[inline(never)]` while inspecting |
| Float sum not vectorized | scalar `addss` in the hot loop | several accumulators, `chunks_exact`, or intrinsics |
| Calling a `#[target_feature]` function without detection | `SIGILL`, or undefined behavior | `is_x86_feature_detected!` before the `unsafe` call |
| Using `std::simd` on stable | `error[E0658]: use of unstable library feature portable_simd` | nightly, or `wide`/`pulp`, or `std::arch` |
| Default SipHash in a hot map with trusted keys | hashing dominates the profile | `rustc-hash` / `foldhash`; keep SipHash for attacker-controlled keys |
| `no_std` binary without `memcpy`/`memset` | `undefined symbol: memset` at link time | provide them, or `compiler_builtins` with the `mem` feature on bare-metal targets |
| `_start` as an ordinary function | random `SIGSEGV` at start-up (misaligned stack) | a naked `_start` that aligns `rsp` and calls Rust |
| `//` comments in a linker script (`memory.x`) | `unknown directive: //` from `rust-lld` | use `/* */` comments |
| Semihosting calls left in production firmware | the chip halts when no debugger is attached | remove them, or use `defmt`/RTT |
| `wasm-bindgen` CLI and crate versions differ | the CLI refuses the file with a schema-version mismatch error | pin the crate with `=` and install the same CLI version |
| `std::env::consts::OS` on Wasm | empty string | `cfg!(target_os = "wasi")` |

---

## 20. Cheat sheet

```toml
# Cargo.toml: profiles
[profile.release]
opt-level = 3            # "s"/"z" for size
lto = "fat"              # or "thin"; false = crate-local only
codegen-units = 1
panic = "abort"
strip = true             # or "debuginfo"
debug = "line-tables-only"   # for profilers; does not slow code
overflow-checks = false

[profile.dist]           # cargo build --profile dist
inherits = "release"

[profile.dev.package."*"]
opt-level = 2            # fast dependencies in debug builds
```

```sh
# Measure
cargo run --release
cargo bench --bench NAME -- 'filter' --save-baseline before
cargo bench --bench NAME -- --baseline before
cargo build --timings                                   # slow builds
perf record -g ./target/release/app && perf report      # Linux profiler
cargo flamegraph --bin app                              # flamegraph.svg

# Look at the code
cargo asm --lib crate::function [--rust] [--llvm] [--target-cpu native]
cargo rustc --release --lib -- --emit asm=out.s -C codegen-units=1

# CPU features and PGO
rustc --print cfg -C target-cpu=native | grep target_feature
RUSTFLAGS="-C target-cpu=x86-64-v3" cargo build --release
RUSTFLAGS="-Cprofile-generate=$PWD/pgo" cargo run --release -- <training input>
llvm-profdata merge -o pgo.profdata pgo
RUSTFLAGS="-Cprofile-use=$PWD/pgo.profdata" cargo build --release

# Targets
rustup target add thumbv7em-none-eabihf wasm32-unknown-unknown wasm32-wasip2
cargo build --target wasm32-unknown-unknown --release
wasm-bindgen --target web --out-dir pkg target/wasm32-unknown-unknown/release/x.wasm
wasmtime run --dir . target/wasm32-wasip2/release/app.wasm
```

```rust
// Measuring
use std::hint::black_box;
let t = std::time::Instant::now(); let r = black_box(work(black_box(input))); t.elapsed();

// Layout
size_of::<T>(); align_of::<T>(); std::mem::offset_of!(T, field);
const _: () = assert!(size_of::<T>() == 32);
#[repr(C)] #[repr(C, packed)] #[repr(align(64))] #[repr(transparent)] #[repr(u8)]
Option<NonZeroU32>  // 4 bytes;   Option<&T>, Option<Box<T>>  // pointer-sized

// Fewer allocations
Vec::with_capacity(n); s.clear(); v.retain(..); write!(buf, "..")?;
SmallVec<[T; 8]>; ArrayVec<T, N>; bumpalo::Bump; Cow<'_, str>; Arc<str>; lasso::Rodeo

// Inlining
#[inline] #[inline(always)] #[inline(never)] #[cold] std::hint::cold_path();

// SIMD with runtime detection
#[target_feature(enable = "avx2")] fn fast(..) { /* std::arch::x86_64::* */ }
if is_x86_feature_detected!("avx2") { unsafe { fast(..) } } else { portable(..) }

// no_std
#![cfg_attr(not(any(feature = "std", test)), no_std)]
extern crate alloc;           // Vec, String, Box without std
#[panic_handler] fn panic(_: &core::panic::PanicInfo) -> ! { loop {} }
```

---

## 21. Official references

- The Rust Performance Book: https://nnethercote.github.io/perf-book/
- Cargo profiles: https://doc.rust-lang.org/cargo/reference/profiles.html
- rustc codegen options (`opt-level`, `lto`, `target-cpu`, `profile-generate`…): https://doc.rust-lang.org/rustc/codegen-options/index.html
- Profile-guided optimization in rustc: https://doc.rust-lang.org/rustc/profile-guided-optimization.html
- Criterion.rs user guide: https://bheisler.github.io/criterion.rs/book/
- `std::hint::black_box`: https://doc.rust-lang.org/std/hint/fn.black_box.html
- Type layout (Rust Reference): https://doc.rust-lang.org/reference/type-layout.html
- The Rustonomicon, data representation: https://doc.rust-lang.org/nomicon/data.html
- `std::arch` and `is_x86_feature_detected!`: https://doc.rust-lang.org/std/arch/index.html
- Portable SIMD tracking issue: https://github.com/rust-lang/rust/issues/86656
- Intel Intrinsics Guide: https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html
- cargo-show-asm: https://github.com/pacak/cargo-show-asm
- Compiler Explorer: https://godbolt.org
- `#![no_std]` (Rust Reference): https://doc.rust-lang.org/reference/names/preludes.html#the-no_std-attribute
- The Embedded Rust Book: https://docs.rust-embedded.org/book/
- embedded-hal 1.0: https://docs.rs/embedded-hal/1.0.0/embedded_hal/
- cortex-m-rt: https://docs.rs/cortex-m-rt/
- Embassy: https://embassy.dev/book/
- probe-rs: https://probe.rs/
- Rust and WebAssembly (wasm-bindgen guide): https://rustwasm.github.io/docs/wasm-bindgen/
- rustc platform support for Wasm targets: https://doc.rust-lang.org/rustc/platform-support/wasm32-wasip2.html
- Wasmtime: https://docs.wasmtime.dev/
- WASI: https://wasi.dev/
