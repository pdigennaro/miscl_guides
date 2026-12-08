# Concurrency and async

Rust promises *fearless concurrency*: the same ownership and borrowing rules that prevent memory bugs also prevent **data races**, at compile time. This guide covers both models of concurrent programming that Rust offers. The first half is about **threads**: spawning and joining, scoped threads, thread-locals, the `Send` and `Sync` traits that make thread safety a type-system property, channels, locks, condition variables, atomics and memory ordering, deadlocks, and data parallelism with Rayon. The second half is about **async**: what a future is, how polling and wakers work, a small executor written by hand, how `async`/`await` is compiled, `Pin` and `Unpin` in depth, then Tokio in depth (runtimes, tasks, `select!`, timeouts, cancellation safety, synchronization, channels, blocking work, a TCP server and client, graceful shutdown), streams, async functions in traits, async closures, the common pitfalls, and a comparison with Go, C# and Java.

Ownership, borrowing, closures and traits are assumed ([guide 01](01-language-basics-and-ownership.md), [guide 02](02-traits-generics-lifetimes.md)). `Rc`, `RefCell` and `Cell` are introduced in [guide 03](03-std-collections-errors-io.md); here we look at what they mean for threads. Writing `unsafe impl Send`, raw pointers and the memory model from the unsafe side are in [guide 06](06-unsafe-ffi-macros.md). Web services built on Tokio (Axum, Tonic, SQLx) are in [guide 08](08-web-and-services.md), and `std::net` plus signals in command-line tools in [guide 09](09-cli-and-systems-programming.md).

> **Every example was run.** Each source file starts with a `// file:` (or `# file:`) comment. The `console` blocks show the real commands and their real output, produced with Rust 1.100.1 (edition 2024) on x86-64 Linux with 12 hardware threads. Concurrent programs are not always deterministic, so most examples are written to print the same thing on every run (results are collected and sorted, or threads are ordered with a barrier). Where output really changes from run to run (timings, thread interleavings, addresses), the changing part is shown as `<any>`, and a line `...` stands for lines left out.

Versions (December 2026): Rust 1.100.1; crates tokio 1.54.1, tokio-util 0.7.20, tokio-stream 0.1.19, futures 0.3.34, rayon 1.12.0, crossbeam-channel 0.5.17, parking_lot 0.13.0, dashmap 6.2.1, pin-project-lite 0.2.19, trait-variant 0.1.3, async-trait 0.1.92, async-stream 0.3.6.

## Table of Contents

1. [Concurrency in Rust in one page](#1-concurrency-in-rust-in-one-page)
2. [Threads: spawn, join and the thread builder](#2-threads-spawn-join-and-the-thread-builder)
3. [Scoped threads](#3-scoped-threads)
4. [Thread-local storage](#4-thread-local-storage)
5. [Send and Sync in depth](#5-send-and-sync-in-depth)
6. [Message passing with std channels](#6-message-passing-with-std-channels)
7. [crossbeam-channel](#7-crossbeam-channel)
8. [Shared state: Mutex and Arc](#8-shared-state-mutex-and-arc)
9. [RwLock, Condvar, Barrier and one-time initialization](#9-rwlock-condvar-barrier-and-one-time-initialization)
10. [Atomics and memory ordering](#10-atomics-and-memory-ordering)
11. [Deadlocks and other bugs the compiler does not catch](#11-deadlocks-and-other-bugs-the-compiler-does-not-catch)
12. [parking_lot and DashMap](#12-parking_lot-and-dashmap)
13. [Data parallelism with Rayon](#13-data-parallelism-with-rayon)
14. [Async: the model](#14-async-the-model)
15. [Futures by hand: poll, Context and Waker](#15-futures-by-hand-poll-context-and-waker)
16. [A tiny executor written by hand](#16-a-tiny-executor-written-by-hand)
17. [How async/await is compiled](#17-how-asyncawait-is-compiled)
18. [Pin and Unpin in depth](#18-pin-and-unpin-in-depth)
19. [Tokio: runtimes and tasks](#19-tokio-runtimes-and-tasks)
20. [Tokio: join!, select! and timeouts](#20-tokio-join-select-and-timeouts)
21. [Cancellation and cancellation safety](#21-cancellation-and-cancellation-safety)
22. [Tokio synchronization primitives](#22-tokio-synchronization-primitives)
23. [Tokio channels: mpsc, oneshot, broadcast and watch](#23-tokio-channels-mpsc-oneshot-broadcast-and-watch)
24. [Blocking and CPU-heavy work in async code](#24-blocking-and-cpu-heavy-work-in-async-code)
25. [Networking: a TCP echo server and client](#25-networking-a-tcp-echo-server-and-client)
26. [Graceful shutdown with CancellationToken and TaskTracker](#26-graceful-shutdown-with-cancellationtoken-and-tasktracker)
27. [Streams](#27-streams)
28. [Async functions in traits](#28-async-functions-in-traits)
29. [Async closures](#29-async-closures)
30. [Testing async code](#30-testing-async-code)
31. [Common async pitfalls, demonstrated](#31-common-async-pitfalls-demonstrated)
32. [Comparison with Go, C# and Java](#32-comparison-with-go-c-and-java)
33. [Common pitfalls](#33-common-pitfalls)
34. [Cheat sheet](#34-cheat-sheet)
35. [Official references](#35-official-references)

---

## 1. Concurrency in Rust in one page

Two words are often mixed up:

- **Concurrency**: several tasks are *in progress* at the same time. They may take turns on one CPU core. A web server handling 10,000 open connections is concurrent.
- **Parallelism**: several computations *run at the same instant* on different cores. Resizing 1,000 images on 12 cores is parallel.

Rust gives you two tools:

| | Threads (`std::thread`) | Async (`async`/`await` + a runtime such as Tokio) |
|---|---|---|
| Unit of work | An OS thread: its own stack (2 MiB by default for spawned threads), scheduled by the kernel | A *task*: a state machine of a few hundred bytes, scheduled by the runtime |
| Switching | The kernel preempts threads at any instruction | A task gives up the CPU only at an `.await` (cooperative) |
| Good for | CPU-bound work, a moderate number of concurrent jobs, blocking APIs | Many I/O-bound jobs: network servers, clients, timers |
| Cost of 10,000 of them | High: memory for stacks, scheduler pressure | Low |
| Needs | Nothing beyond `std` | A runtime crate; the standard library has the `Future` trait but no executor |

What the compiler guarantees, and what it does not:

| Bug | Prevented at compile time? |
|---|---|
| **Data race**: two threads access the same memory at the same time, at least one writes, without synchronization | **Yes**: shared data must be `Sync`, and `&mut` is exclusive |
| Use after free across threads (a thread outlives the data it borrows) | **Yes**: `thread::spawn` needs `'static` data, scoped threads are checked by the borrow checker |
| Sending a non-thread-safe type (`Rc`, `RefCell`) to another thread | **Yes**: `Send` and `Sync` |
| **Deadlock**: two threads wait for each other forever | No ([section 11](#11-deadlocks-and-other-bugs-the-compiler-does-not-catch)) |
| **Race condition** in logic: check-then-act on data that changes between the check and the act | No |
| Blocking an async runtime thread | No (Clippy and Tokio help a little) |

### The project used in this guide

Almost all examples are binaries of one Cargo package, so the dependencies are built only once. Each example is a file in `src/bin/` and is run with `cargo run -q --bin NAME`.

```toml
# file: conc/Cargo.toml
[package]
name = "conc"
version = "0.1.0"
edition = "2024"

[dependencies]
tokio = { version = "1.54.1", features = ["full", "test-util"] }
tokio-util = { version = "0.7.20", features = ["rt"] }
tokio-stream = { version = "0.1.19", features = ["sync", "time"] }
futures = "0.3.34"
rayon = "1.12.0"
crossbeam-channel = "0.5.17"
parking_lot = "0.13.0"
dashmap = "6.2.1"
pin-project-lite = "0.2.19"
trait-variant = "0.1.3"
async-trait = "0.1.92"
async-stream = "0.3.6"
```

Feature flags matter with Tokio: `full` turns on the multi-threaded runtime, timers, networking, `fs`, `sync`, `signal`, `process` and the macros. `test-util` adds the paused clock used in [section 30](#30-testing-async-code). In a real project, list only the features you use (`rt-multi-thread`, `macros`, `net`, `time`, `sync`, ...) to cut compile time.

```rust
// file: conc/src/lib.rs
//! Shared helpers for the examples (nothing yet).
```

---

## 2. Threads: spawn, join and the thread builder

`std::thread::spawn` starts an OS thread that runs a closure. It returns a `JoinHandle<T>`, where `T` is the closure's return value. `join()` waits for the thread to finish and returns `Ok(value)`, or `Err(payload)` if the thread panicked.

```rust
// file: conc/src/bin/spawn_join.rs
use std::thread;
use std::time::Duration;

fn main() {
    let handle = thread::spawn(|| {
        let mut sum = 0u64;
        for i in 1..=3 {
            println!("worker: step {i}");
            sum += i;
            thread::sleep(Duration::from_millis(10));
        }
        sum // the thread's return value
    });

    // The main thread waits here. Without join, `main` could return first,
    // and when `main` returns the whole process exits, killing the worker.
    let sum = handle.join().expect("worker panicked");
    println!("worker returned {sum}");

    // `move` transfers ownership of the captured values into the thread.
    let data = vec![1, 2, 3];
    let total = thread::spawn(move || data.iter().sum::<i32>()).join().unwrap();
    println!("total = {total}");
    // println!("{data:?}");   // error: `data` was moved into the thread
}
```

```console
$ cd conc
$ cargo run -q --bin spawn_join
worker: step 1
worker: step 2
worker: step 3
worker returned 6
total = 6
```

Why does `thread::spawn` need `move`? Its signature is:

```rust
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
where
    F: FnOnce() -> T + Send + 'static,
    T: Send + 'static,
```

`'static` means the closure may not borrow anything that could die before the thread does. The compiler cannot know when a spawned thread ends (it may outlive `main`'s locals), so a borrow of a local variable is rejected:

```rust
// file: conc/errors/borrow_in_spawn.rs
// ❌ does not compile
use std::thread;

fn main() {
    let name = String::from("orders");
    let handle = thread::spawn(|| {
        println!("hello from {name}");
    });
    handle.join().unwrap();
}
```

```console
$ cd conc/errors
$ rustc --edition 2024 borrow_in_spawn.rs
error[E0373]: closure may outlive the current function, but it borrows `name`, which is owned by the current function
 --> borrow_in_spawn.rs:7:32
  |
7 |     let handle = thread::spawn(|| {
  |                                ^^ may outlive borrowed value `name`
8 |         println!("hello from {name}");
  |                               ---- `name` is borrowed here
  |
note: function requires argument type to outlive `'static`
 --> borrow_in_spawn.rs:7:18
  |
7 |       let handle = thread::spawn(|| {
  |  __________________^
8 | |         println!("hello from {name}");
9 | |     });
  | |______^
help: to force the closure to take ownership of `name` (and any other referenced variables), use the `move` keyword
  |
7 |     let handle = thread::spawn(move || {
  |                                ++++

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0373`.
```

The compiler suggests the fix: `move`. Two other fixes exist: share the data through an `Arc` (several threads own it), or use a *scoped* thread ([section 3](#3-scoped-threads)), which may borrow because it is guaranteed to end before the scope does.

### Many threads, and the order of output

Threads run in whatever order the OS scheduler picks. Printing from several threads gives a different interleaving on each run; collecting results through the join handles keeps the output deterministic:

```rust
// file: conc/src/bin/many_threads.rs
use std::thread;

fn is_prime(n: u64) -> bool {
    n >= 2 && (2..).take_while(|d| d * d <= n).all(|d| n % d != 0)
}

fn main() {
    // Split 1..400_000 into 4 ranges, count primes in each range on its own thread.
    let handles: Vec<thread::JoinHandle<(u64, usize)>> = (0..4u64)
        .map(|i| {
            thread::spawn(move || {
                let start = i * 100_000;
                let count = (start..start + 100_000).filter(|&n| is_prime(n)).count();
                (start, count)
            })
        })
        .collect();

    // Joining in spawn order gives the results in a fixed order,
    // no matter which thread finished first.
    let mut total = 0;
    for h in handles {
        let (start, count) = h.join().unwrap();
        println!("primes in {start}..{}: {count}", start + 100_000);
        total += count;
    }
    println!("total: {total}");
}
```

```console
$ cd conc
$ cargo run -q --bin many_threads
primes in 0..100000: 9592
primes in 100000..200000: 8392
primes in 200000..300000: 8013
primes in 300000..400000: 7863
total: 33860
```

### A panic in a thread

A panic ends only the thread that panicked. The parent sees it as `Err` from `join()`; the payload is a `Box<dyn Any + Send>` that usually holds a `&str` or a `String`:

```rust
// file: conc/src/bin/thread_panic.rs
use std::thread;

fn main() {
    let handle = thread::spawn(|| {
        let orders: Vec<u32> = Vec::new();
        orders[0] // index out of bounds: panics
    });

    match handle.join() {
        Ok(v) => println!("got {v}"),
        Err(payload) => {
            let msg = payload
                .downcast_ref::<String>()
                .map(String::as_str)
                .or_else(|| payload.downcast_ref::<&str>().copied())
                .unwrap_or("<unknown payload>");
            println!("worker panicked: {msg}");
        }
    }
    println!("main is still running");
}
```

```console
$ cd conc
$ cargo run -q --bin thread_panic

thread '<unnamed>' (<any>) panicked at src/bin/thread_panic.rs:7:15:
index out of bounds: the len is 0 but the index is 0
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
worker panicked: index out of bounds: the len is 0 but the index is 0
main is still running
```

The first lines are printed to stderr by the default *panic hook* the moment the panic happens (since Rust 1.91 the message includes the OS thread ID in parentheses, shown as `<any>` because it changes on every run); the parent then handles the error. Panics, hooks and `catch_unwind` are covered in depth in [guide 06](06-unsafe-ffi-macros.md). If the **main** thread panics, or `main` returns, the process ends, and other threads are killed without running their destructors.

### The thread builder

`thread::Builder` configures a thread before it starts: its **name** (shown in panic messages, debuggers and `top -H`) and its **stack size**. Unlike `spawn`, `Builder::spawn` returns an `io::Result`, because creating a thread can fail (for example when the process hits its thread limit).

```rust
// file: conc/src/bin/builder.rs
use std::thread;

fn depth(n: u64) -> u64 {
    // A deliberately stack-hungry recursion: 4 KiB of locals per call.
    let buf = [n as u8; 4096];
    if n == 0 { buf[0] as u64 } else { depth(n - 1) + std::hint::black_box(buf)[1] as u64 }
}

fn main() -> std::io::Result<()> {
    let handle = thread::Builder::new()
        .name("order-importer".into())
        .stack_size(64 * 1024 * 1024) // 64 MiB instead of the default 2 MiB
        .spawn(|| {
            let me = thread::current();
            println!("running in thread {:?}", me.name());
            depth(2_000) // at least 8 MiB of stack: would overflow the default 2 MiB
        })?;
    println!("result: {}", handle.join().unwrap());

    println!("main thread name: {:?}", thread::current().name());
    let unnamed = thread::spawn(|| thread::current().name().map(str::to_owned));
    println!("spawned thread name: {:?}", unnamed.join().unwrap());

    // How many threads can really run in parallel on this machine
    // (respects CPU affinity masks and cgroup quotas on Linux).
    println!("available parallelism: {}", thread::available_parallelism()?);
    Ok(())
}
```

```console
$ cd conc
$ cargo run -q --bin builder
running in thread Some("order-importer")
result: 250216
main thread name: Some("main")
spawned thread name: None
available parallelism: 12
```

The default stack size of spawned threads is 2 MiB; the environment variable `RUST_MIN_STACK` changes it for the whole program. The main thread's stack is set by the OS (8 MiB on most Linux systems). A stack overflow is not a panic: the process is killed with `SIGSEGV` after printing `thread '...' has overflowed its stack`.

### Sleeping, yielding, parking

| Function | What it does |
|---|---|
| `thread::sleep(d)` | Blocks the current thread for at least `d` |
| `thread::yield_now()` | Hints to the OS scheduler to run another thread now |
| `thread::park()` | Blocks until another thread calls `unpark()` on this thread's handle (may also wake *spuriously*, so check a condition in a loop) |
| `handle.thread().unpark()` | Wakes a parked thread; if it is not parked yet, its next `park()` returns at once (one stored "token") |
| `thread::park_timeout(d)` | `park` with a time limit |
| `thread::current()` | The `Thread` handle of the calling thread (`name()`, `id()`, `unpark()`) |

`park`/`unpark` is the low-level primitive under many synchronization tools, including the executor in [section 16](#16-a-tiny-executor-written-by-hand):

```rust
// file: conc/src/bin/park.rs
use std::sync::atomic::{AtomicBool, Ordering};
use std::sync::Arc;
use std::thread;
use std::time::Duration;

fn main() {
    let ready = Arc::new(AtomicBool::new(false));

    let waiter = {
        let ready = Arc::clone(&ready);
        thread::spawn(move || {
            // Loop: park may return spuriously, so re-check the condition.
            while !ready.load(Ordering::Acquire) {
                thread::park();
            }
            println!("waiter: the flag is set, continuing");
        })
    };

    thread::sleep(Duration::from_millis(50));
    ready.store(true, Ordering::Release);
    waiter.thread().unpark(); // wake it up
    waiter.join().unwrap();

    // unpark before park: the token is stored, so park returns immediately.
    thread::current().unpark();
    thread::park();
    println!("main: park returned at once because of the stored token");
}
```

```console
$ cd conc
$ cargo run -q --bin park
waiter: the flag is set, continuing
main: park returned at once because of the stored token
```

---

## 3. Scoped threads

`thread::scope` (stable since Rust 1.63) creates a scope in which threads may **borrow** local variables. The scope does not return until every thread spawned in it has finished, so the borrow checker knows the borrowed data outlives the threads. No `Arc`, no `move`, no `'static`:

```rust
// file: conc/src/bin/scoped.rs
use std::thread;

fn main() {
    let mut prices = vec![10, 20, 30, 40, 50, 60];
    let tax_percent = 22; // borrowed by every thread

    // Split the vector into two disjoint mutable halves: each thread gets one.
    let (left, right) = prices.split_at_mut(3);
    thread::scope(|s| {
        s.spawn(|| left.iter_mut().for_each(|p| *p += *p * tax_percent / 100));
        s.spawn(|| right.iter_mut().for_each(|p| *p += *p * tax_percent / 100));
        s.spawn(|| println!("tax rate is {tax_percent}%"));
    }); // <- all three threads are joined here, automatically
    println!("{prices:?}");

    // Scoped threads can return values through their handles.
    let numbers: Vec<u64> = (1..=1_000_000).collect();
    let total: u64 = thread::scope(|s| {
        let handles: Vec<_> = numbers
            .chunks(250_000)
            .map(|chunk| s.spawn(move || chunk.iter().sum::<u64>())) // `move` copies the &[u64]
            .collect();
        handles.into_iter().map(|h| h.join().unwrap()).sum()
    });
    println!("sum = {total}");
}
```

```console
$ cd conc
$ cargo run -q --bin scoped
tax rate is 22%
[12, 24, 36, 48, 61, 73]
sum = 500000500000
```

Notes:

- `s.spawn(move || ...)` inside the scope moves the *reference* `chunk` (a `&[u64]`, which is `Copy`) into the closure. Without `move`, the closure would borrow `chunk`, a local variable of the `map` closure that dies immediately.
- The borrow checker still applies: two threads cannot both get `&mut prices`. `split_at_mut` (and `chunks_mut`) hand out disjoint `&mut` slices; that is how you mutate in parallel safely. ([Guide 06](06-unsafe-ffi-macros.md) implements `split_at_mut` with `unsafe`.)
- If a scoped thread panics and you did not join it yourself, `thread::scope` panics after all threads finished.

Here is what the borrow checker says when two scoped threads try to mutate the same data:

```rust
// file: conc/errors/scoped_two_mut.rs
// ❌ does not compile
use std::thread;

fn main() {
    let mut count = 0;
    thread::scope(|s| {
        s.spawn(|| count += 1);
        s.spawn(|| count += 1);
    });
    println!("{count}");
}
```

```console
$ cd conc/errors
$ rustc --edition 2024 scoped_two_mut.rs
error[E0499]: cannot borrow `count` as mutable more than once at a time
   --> scoped_two_mut.rs:9:17
    |
  7 |     thread::scope(|s| {
    |                    - has type `&'1 Scope<'1, '_>`
  8 |         s.spawn(|| count += 1);
    |         ----------------------
    |         |       |  |
    |         |       |  first borrow occurs due to use of `count` in closure
    |         |       first mutable borrow occurs here
    |         argument requires that `count` is borrowed for `'1`
  9 |         s.spawn(|| count += 1);
    |                 ^^ ----- second borrow occurs due to use of `count` in closure
    |                 |
    |                 second mutable borrow occurs here
    |
note: requirement that the value outlives `'1` introduced here
   --> <any>/library/std/src/thread/scoped.rs:203:35
    |
203 |         F: FnOnce() -> T + Send + 'scope,
    |                                   ^^^^^^

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0499`.
```

The fix is an atomic (`AtomicU32`) or a `Mutex` ([section 8](#8-shared-state-mutex-and-arc)), which give *shared* (`&`) access with synchronized mutation.

---

## 4. Thread-local storage

`thread_local!` declares a static with **one independent copy per thread**. Each thread lazily initializes its copy on first use, and the copy is dropped when the thread exits. Values are accessed through `with` (a closure receiving `&T`), or with the shortcuts `get`, `set`, `take`, `replace` and `update` on `Cell` and `RefCell` thread-locals.

```rust
// file: conc/src/bin/thread_local.rs
use std::cell::{Cell, RefCell};
use std::thread;

thread_local! {
    // `const { ... }` initialization: no lazy-init check on each access (faster).
    static REQUEST_DEPTH: Cell<u32> = const { Cell::new(0) };
    // Lazily initialized on first access in each thread.
    static SCRATCH: RefCell<Vec<String>> = RefCell::new(Vec::with_capacity(16));
}

struct Noisy(&'static str);
impl Drop for Noisy {
    fn drop(&mut self) {
        println!("dropping thread-local of {}", self.0);
    }
}

thread_local! {
    static GUARD: RefCell<Option<Noisy>> = const { RefCell::new(None) };
}

fn log(msg: &str) {
    SCRATCH.with_borrow_mut(|v| v.push(msg.to_owned()));
}

fn main() {
    REQUEST_DEPTH.set(5);
    log("main: first");

    let worker = thread::spawn(|| {
        // A brand-new copy: starts at 0, not 5.
        REQUEST_DEPTH.update(|d| d + 1);
        log("worker: only entry");
        GUARD.set(Some(Noisy("worker")));
        (REQUEST_DEPTH.get(), SCRATCH.with_borrow(|v| v.len()))
    });
    let (depth, entries) = worker.join().unwrap(); // the worker's GUARD was dropped on exit
    println!("worker saw depth {depth} and {entries} log entry");

    log("main: second");
    println!("main sees depth {} and {} log entries", REQUEST_DEPTH.get(), SCRATCH.with_borrow(|v| v.len()));
}
```

```console
$ cd conc
$ cargo run -q --bin thread_local
dropping thread-local of worker
worker saw depth 1 and 1 log entry
main sees depth 5 and 2 log entries
```

Things to know:

- Thread-locals of the **main** thread are not guaranteed to be dropped when the process exits, so do not rely on their destructors for anything important (flushing files, for example).
- A thread-local is `'static` but not `Send`able across threads by reference: `with` gives you a borrow that cannot escape the closure.
- Typical uses: per-thread caches and buffers, a per-thread random number generator (`rand::rng()` is one), a "current request" context in a thread-per-request server. In **async** code, a task can move between threads at every `.await`, so a `thread_local!` is the wrong tool for per-task context; use `tokio::task_local!` instead ([section 19](#19-tokio-runtimes-and-tasks)).

---

## 5. Send and Sync in depth

Thread safety in Rust rests on two **marker traits** (traits without methods) in `std::marker`:

- **`T: Send`**: a value of type `T` can be **moved** to another thread. Ownership can cross threads.
- **`T: Sync`**: a value of type `T` can be **shared** between threads, that is, `&T` can be sent to another thread. Formally: `T: Sync` if and only if `&T: Send`.

They are **auto traits**: the compiler implements them automatically for a struct or enum when all its fields implement them. You never write `impl Send for MyStruct` for normal types. Types that are *not* `Send` or `Sync` are the few building blocks whose implementation is not thread-safe, and every type containing them inherits that.

| Type | `Send` | `Sync` | Why |
|---|---|---|---|
| `i32`, `String`, `Vec<T>` (with `T: Send`/`Sync`) | yes | yes | Plain owned data |
| `Rc<T>` | **no** | **no** | The reference count is a plain integer: two threads cloning at once would corrupt it |
| `Arc<T>` | if `T: Send + Sync` | if `T: Send + Sync` | Atomic reference count; the `T` inside is shared, so it must be `Sync` |
| `Cell<T>`, `RefCell<T>` | if `T: Send` | **no** | Mutation through `&self` without any locking |
| `Mutex<T>` | if `T: Send` | if `T: Send` | The lock makes shared access safe: it turns a `Send` type into a `Sync` one |
| `RwLock<T>` | if `T: Send` | if `T: Send + Sync` | Readers share `&T` at the same time, so `T` must be `Sync` |
| `MutexGuard<'_, T>` | **no** | if `T: Sync` | Some OSes require unlocking on the thread that locked |
| `*const T`, `*mut T` | **no** | **no** | A lint-like safety net: the compiler knows nothing about what they point to |
| `&T` | if `T: Sync` | if `T: Sync` | Sharing a reference is sharing the value |
| `&mut T` | if `T: Send` | if `T: Sync` | Exclusive access is like ownership |
| `AtomicU64`, other atomics | yes | yes | Hardware-synchronized |
| `mpsc::Sender<T>` | if `T: Send` | if `T: Send` | |
| `std::thread::JoinHandle<T>` | yes | yes | |

### Why `Rc` is not `Send`: the compile error

```rust
// file: conc/errors/rc_send.rs
// ❌ does not compile
use std::rc::Rc;
use std::thread;

fn main() {
    let shared = Rc::new(vec![1, 2, 3]);
    let clone = Rc::clone(&shared);
    let handle = thread::spawn(move || {
        println!("{:?}", clone);
    });
    handle.join().unwrap();
}
```

```console
$ cd conc/errors
$ rustc --edition 2024 rc_send.rs
error[E0277]: `Rc<Vec<i32>>` cannot be sent between threads safely
   --> rc_send.rs:9:32
    |
  9 |       let handle = thread::spawn(move || {
    |                    ------------- ^------
    |                    |             |
    |  __________________|_____________within this `{closure@rc_send.rs:9:32: 9:39}`
    | |                  |
    | |                  required by a bound introduced by this call
 10 | |         println!("{:?}", clone);
 11 | |     });
    | |_____^ `Rc<Vec<i32>>` cannot be sent between threads safely
    |
    = help: within `{closure@rc_send.rs:9:32: 9:39}`, the trait `Send` is not implemented for `Rc<Vec<i32>>`
note: required because `clone` is used within this closure
   --> rc_send.rs:10:26
    |
 10 |         println!("{:?}", clone);
    |                          ^^^^^
note: required by a bound in `spawn`
   --> <any>/library/std/src/thread/functions.rs:128:8
    |
125 | pub fn spawn<F, T>(f: F) -> JoinHandle<T>
...
128 |     F: Send + 'static,
    |        ^^^^ required by this bound in `spawn`

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0277`.
```

Read the error from the bottom up: `spawn` requires `F: Send`; the closure is not `Send` because it captures an `Rc`. Why is that the right call? `Rc::clone` does `count += 1` with an ordinary (non-atomic) add. If the main thread and the spawned thread both cloned or dropped their `Rc` at the same time, both could read the count `2`, both write `3` (or `1`), and the allocation would be freed while still in use, or leaked. `Arc` uses an atomic `fetch_add`, which cannot lose updates, and that costs a little more, which is why both types exist.

The fix is to replace `Rc` with `Arc`:

```rust
// file: conc/src/bin/arc_fix.rs
use std::sync::Arc;
use std::thread;

fn main() {
    let shared = Arc::new(vec![1, 2, 3]);
    let handles: Vec<_> = (0..3)
        .map(|i| {
            let shared = Arc::clone(&shared); // a new owner for each thread
            thread::spawn(move || shared.iter().map(|x| x * i).sum::<i32>())
        })
        .collect();
    let sums: Vec<i32> = handles.into_iter().map(|h| h.join().unwrap()).collect();
    println!("sums = {sums:?}");
    println!("strong count after the threads ended: {}", Arc::strong_count(&shared));
}
```

```console
$ cd conc
$ cargo run -q --bin arc_fix
sums = [0, 6, 12]
strong count after the threads ended: 1
```

### `Arc<RefCell<T>>` is still not enough

`Arc` makes *ownership* thread-safe, not *mutation*. `Arc<T>` is only `Send` when `T` is `Sync`, and `RefCell` is not `Sync`:

```rust
// file: conc/errors/arc_refcell.rs
// ❌ does not compile
use std::cell::RefCell;
use std::sync::Arc;
use std::thread;

fn main() {
    let counter = Arc::new(RefCell::new(0));
    let c = Arc::clone(&counter);
    thread::spawn(move || {
        *c.borrow_mut() += 1;
    })
    .join()
    .unwrap();
}
```

```console
$ cd conc/errors
$ rustc --edition 2024 arc_refcell.rs
error[E0277]: `RefCell<i32>` cannot be shared between threads safely
   --> arc_refcell.rs:10:19
    |
 10 |       thread::spawn(move || {
    |  _____-------------_^
    | |     |
    | |     required by a bound introduced by this call
 11 | |         *c.borrow_mut() += 1;
 12 | |     })
    | |_____^ `RefCell<i32>` cannot be shared between threads safely
    |
    = help: the trait `Sync` is not implemented for `RefCell<i32>`
    = note: if you want to do aliasing and mutation between multiple threads, use `std::sync::RwLock` instead
    = note: required for `Arc<RefCell<i32>>` to implement `Send`
note: required because `c` is used within this closure
   --> arc_refcell.rs:11:10
    |
 11 |         *c.borrow_mut() += 1;
    |          ^
note: required by a bound in `spawn`
   --> <any>/library/std/src/thread/functions.rs:128:8
    |
125 | pub fn spawn<F, T>(f: F) -> JoinHandle<T>
...
128 |     F: Send + 'static,
    |        ^^^^ required by this bound in `spawn`

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0277`.
```

`RefCell` tracks borrows with a plain counter, so two threads calling `borrow_mut` at once could both see "not borrowed" and both get a `&mut`. The thread-safe equivalent of `RefCell` is `Mutex` (or `RwLock`), and of `Cell<u64>` is `AtomicU64`.

| Single-threaded | Thread-safe equivalent |
|---|---|
| `Rc<T>` | `Arc<T>` |
| `Weak<T>` (from `rc`) | `Weak<T>` (from `sync`) |
| `Cell<T>` for integers or `bool` | `AtomicU64`, `AtomicBool`, ... |
| `RefCell<T>` | `Mutex<T>`, `RwLock<T>` |
| `OnceCell<T>` | `OnceLock<T>` |
| `LazyCell<T>` | `LazyLock<T>` |

### `Send` without `Sync`, and `Sync` without `Send`

The two traits are independent:

- `Cell<i32>` is **`Send` but not `Sync`**: you may move a `Cell` to another thread (then only that thread uses it), but you may not let two threads hold `&Cell` at the same time.
- `MutexGuard<'_, T>` is **`Sync` but not `Send`**: you may lend `&guard` to a scoped thread (reading through a shared reference is fine), but the guard itself must be dropped (unlocking the mutex) on the thread that created it, because POSIX `pthread_mutex_unlock` from another thread is undefined behavior.

```rust
// file: conc/src/bin/send_not_sync.rs
use std::cell::Cell;
use std::sync::Mutex;
use std::thread;

fn main() {
    // Cell: Send, so it can be moved into a thread...
    let cell = Cell::new(1);
    let moved = thread::spawn(move || {
        cell.set(cell.get() + 41);
        cell.get()
    });
    println!("cell moved to another thread: {}", moved.join().unwrap());

    // MutexGuard: Sync, so a scoped thread may borrow it.
    let m = Mutex::new(String::from("order #1"));
    let guard = m.lock().unwrap();
    thread::scope(|s| {
        s.spawn(|| println!("reading through &MutexGuard: {}", *guard));
    });
    drop(guard); // unlocked on the thread that locked it
}
```

```console
$ cd conc
$ cargo run -q --bin send_not_sync
cell moved to another thread: 42
reading through &MutexGuard: order #1
```

### Checking a type with a helper function

To ask the compiler "is this type `Send`?", write a function with the bound and call it. It is a zero-cost check, often used in tests of libraries:

```rust
// file: conc/src/bin/assert_send.rs
use std::cell::RefCell;
use std::rc::Rc;
use std::sync::{Arc, Mutex};

fn assert_send<T: Send>() {}
fn assert_sync<T: Sync>() {}

#[allow(dead_code)]
struct Order {
    id: u64,
    items: Vec<String>,
}

#[allow(dead_code)]
struct Cache {
    hits: RefCell<u64>, // makes the whole struct !Sync
}

fn main() {
    assert_send::<Order>();
    assert_sync::<Order>();
    assert_send::<Arc<Mutex<Order>>>();
    assert_sync::<Arc<Mutex<Order>>>();
    assert_send::<Cache>(); // RefCell<u64> is Send, so Cache is Send
    // assert_sync::<Cache>();          // error: RefCell<u64> cannot be shared between threads
    // assert_send::<Rc<Order>>();      // error: Rc<Order> cannot be sent between threads
    let _ = Rc::new(0);
    println!("all assertions compiled");
}
```

```console
$ cd conc
$ cargo run -q --bin assert_send
all assertions compiled
```

### Opting out, and opting in with `unsafe impl`

- **Opting out**: a type that must stay on one thread (for example, it wraps a handle of a GUI toolkit that is only valid on the UI thread) adds a field such as `PhantomData<*const ()>`, which makes it neither `Send` nor `Sync`. Negative impls (`impl !Send for T {}`) are not stable.
- **Opting in**: a type holding raw pointers is not `Send` by default even if it is perfectly thread-safe. `unsafe impl Send for MyType {}` tells the compiler "trust me". This is a promise you must prove; it is covered in [guide 06](06-unsafe-ffi-macros.md).

```rust
// file: conc/src/bin/phantom_not_send.rs
use std::marker::PhantomData;

/// A handle that is only valid on the thread that created it.
#[allow(dead_code)]
struct UiHandle {
    id: u32,
    _not_send: PhantomData<*const ()>, // raw pointer: !Send and !Sync, zero bytes
}

fn main() {
    let h = UiHandle { id: 7, _not_send: PhantomData };
    println!("size of UiHandle: {} bytes", size_of::<UiHandle>());
    // std::thread::spawn(move || h.id);   // error: `*const ()` cannot be sent between threads safely
    println!("handle {} stays on this thread", h.id);
}
```

```console
$ cd conc
$ cargo run -q --bin phantom_not_send
size of UiHandle: 4 bytes
handle 7 stays on this thread
```

In async code, `Send` shows up again: a future spawned with `tokio::spawn` may move between worker threads at each `.await`, so everything it holds across an `.await` must be `Send` ([section 31](#31-common-async-pitfalls-demonstrated)).

---

## 6. Message passing with std channels

*"Do not communicate by sharing memory; instead, share memory by communicating."* A **channel** is a queue with a sending side and a receiving side. Sending a value **moves** it: after `tx.send(order)` the sender no longer owns `order`, so there is nothing left to race on.

`std::sync::mpsc` ("multiple producer, single consumer") offers two kinds:

| Constructor | Capacity | `send` when the queue is full |
|---|---|---|
| `mpsc::channel()` | Unbounded | Never blocks (memory grows without limit if the receiver is slow) |
| `mpsc::sync_channel(n)` | `n` messages | Blocks until there is room: **backpressure** |
| `mpsc::sync_channel(0)` | Zero: a *rendezvous* | Blocks until a receiver takes the value |

The receiver ends when **every** `Sender` has been dropped: `recv()` then returns `Err(RecvError)`, and `for msg in rx` ends. This is the normal way to shut a pipeline down.

```rust
// file: conc/src/bin/mpsc_basic.rs
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

#[derive(Debug)]
#[allow(dead_code)] // the fields are only read through Debug, which the lint ignores
struct OrderPlaced {
    order_id: u64,
    worker: usize,
}

fn main() {
    let (tx, rx) = mpsc::channel::<OrderPlaced>();

    for worker in 0..3 {
        let tx = tx.clone(); // each producer gets its own Sender
        thread::spawn(move || {
            for i in 0..2 {
                let order_id = (worker * 10 + i) as u64;
                tx.send(OrderPlaced { order_id, worker }).expect("receiver is gone");
                thread::sleep(Duration::from_millis(5));
            }
        }); // this clone of `tx` is dropped when the thread ends
    }
    drop(tx); // drop the original too, or the loop below never ends

    let mut events: Vec<OrderPlaced> = rx.iter().collect(); // blocks until all senders are gone
    events.sort_by_key(|e| e.order_id); // arrival order varies; sort for stable output
    for e in &events {
        println!("{e:?}");
    }
}
```

```console
$ cd conc
$ cargo run -q --bin mpsc_basic
OrderPlaced { order_id: 0, worker: 0 }
OrderPlaced { order_id: 1, worker: 0 }
OrderPlaced { order_id: 10, worker: 1 }
OrderPlaced { order_id: 11, worker: 1 }
OrderPlaced { order_id: 20, worker: 2 }
OrderPlaced { order_id: 21, worker: 2 }
```

Forgetting `drop(tx)` is the classic bug: the main thread holds a sender itself, so the channel never closes and `rx.iter()` waits forever.

### Bounded channels, timeouts and disconnection

```rust
// file: conc/src/bin/mpsc_bounded.rs
use std::sync::mpsc::{self, RecvTimeoutError, TryRecvError};
use std::thread;
use std::time::{Duration, Instant};

fn main() {
    // Capacity 2: the producer can run at most 2 messages ahead of the consumer.
    let (tx, rx) = mpsc::sync_channel::<u32>(2);
    let start = Instant::now();
    let producer = thread::spawn(move || {
        for i in 0..5 {
            tx.send(i).unwrap(); // blocks while 2 messages are waiting
        }
        "producer done"
    });

    thread::sleep(Duration::from_millis(100));
    for v in rx.iter().take(5) {
        println!("got {v}");
    }
    println!("{} (producer was blocked: {})", producer.join().unwrap(), start.elapsed() >= Duration::from_millis(100));

    // Non-blocking and time-limited receives
    let (tx, rx) = mpsc::channel::<&str>();
    println!("try_recv on empty: {:?}", rx.try_recv());
    tx.send("hello").unwrap();
    println!("try_recv: {:?}", rx.try_recv());
    println!("recv_timeout: {:?}", rx.recv_timeout(Duration::from_millis(20)));
    drop(tx);
    println!("after all senders dropped: {:?}", rx.try_recv());
    assert_eq!(rx.recv_timeout(Duration::from_millis(20)), Err(RecvTimeoutError::Disconnected));
    assert_eq!(rx.try_recv(), Err(TryRecvError::Disconnected));

    // Sending to a dropped receiver fails and gives the value back.
    let (tx, rx) = mpsc::channel::<String>();
    drop(rx);
    let err = tx.send("order 42".to_string()).unwrap_err();
    println!("send failed, value returned: {:?}", err.0);

    // Rendezvous channel: send blocks until the receiver is ready.
    let (tx, rx) = mpsc::sync_channel::<&str>(0);
    let t = thread::spawn(move || {
        tx.send("handed over").unwrap();
        "sender continued only after the hand-over"
    });
    thread::sleep(Duration::from_millis(20));
    println!("{}", rx.recv().unwrap());
    println!("{}", t.join().unwrap());
}
```

```console
$ cd conc
$ cargo run -q --bin mpsc_bounded
got 0
got 1
got 2
got 3
got 4
producer done (producer was blocked: true)
try_recv on empty: Err(Empty)
try_recv: Ok("hello")
recv_timeout: Err(Timeout)
after all senders dropped: Err(Disconnected)
send failed, value returned: "order 42"
handed over
sender continued only after the hand-over
```

### Request and response: a reply channel inside the message

A channel goes one way. For a request that needs an answer, put a `Sender` for the reply *inside the message*. This is the **actor** pattern: one thread owns the state, others talk to it only through messages, so the state needs no lock.

```rust
// file: conc/src/bin/actor_thread.rs
use std::collections::HashMap;
use std::sync::mpsc::{self, Sender};
use std::thread;

#[derive(Debug, Clone, Copy, PartialEq)]
enum OrderStatus {
    New,
    Paid,
    Shipped,
}

enum Command {
    Create { id: u64, reply: Sender<Result<(), String>> },
    Advance { id: u64, reply: Sender<Result<OrderStatus, String>> },
    Snapshot { reply: Sender<Vec<(u64, OrderStatus)>> },
}

/// Starts the actor thread and returns the handle used to talk to it.
fn start_order_actor() -> Sender<Command> {
    let (tx, rx) = mpsc::channel::<Command>();
    thread::spawn(move || {
        let mut orders: HashMap<u64, OrderStatus> = HashMap::new(); // owned by this thread only
        for cmd in rx {
            match cmd {
                Command::Create { id, reply } => {
                    let r = if orders.contains_key(&id) {
                        Err(format!("order {id} already exists"))
                    } else {
                        orders.insert(id, OrderStatus::New);
                        Ok(())
                    };
                    let _ = reply.send(r); // the caller may have given up: ignore
                }
                Command::Advance { id, reply } => {
                    let r = match orders.get_mut(&id) {
                        None => Err(format!("no order {id}")),
                        Some(s) => {
                            *s = match *s {
                                OrderStatus::New => OrderStatus::Paid,
                                OrderStatus::Paid | OrderStatus::Shipped => OrderStatus::Shipped,
                            };
                            Ok(*s)
                        }
                    };
                    let _ = reply.send(r);
                }
                Command::Snapshot { reply } => {
                    let mut all: Vec<_> = orders.iter().map(|(k, v)| (*k, *v)).collect();
                    all.sort_by_key(|(k, _)| *k);
                    let _ = reply.send(all);
                }
            }
        }
        println!("actor: all handles dropped, stopping");
    });
    tx
}

fn main() {
    let actor = start_order_actor();

    let ask = |make: &dyn Fn(Sender<Result<(), String>>) -> Command| {
        let (reply_tx, reply_rx) = mpsc::channel();
        actor.send(make(reply_tx)).unwrap();
        reply_rx.recv().unwrap()
    };
    println!("{:?}", ask(&|reply| Command::Create { id: 1, reply }));
    println!("{:?}", ask(&|reply| Command::Create { id: 1, reply }));

    // Several client threads talk to the same actor concurrently.
    thread::scope(|s| {
        for _ in 0..2 {
            let actor = actor.clone();
            s.spawn(move || {
                let (reply, rx) = mpsc::channel();
                actor.send(Command::Advance { id: 1, reply }).unwrap();
                rx.recv().unwrap()
            });
        }
    });

    let (reply, rx) = mpsc::channel();
    actor.send(Command::Snapshot { reply }).unwrap();
    println!("snapshot: {:?}", rx.recv().unwrap());
    drop(actor);
    thread::sleep(std::time::Duration::from_millis(50)); // let the actor print its goodbye
}
```

```console
$ cd conc
$ cargo run -q --bin actor_thread
Ok(())
Err("order 1 already exists")
snapshot: [(1, Shipped)]
actor: all handles dropped, stopping
```

The same pattern in async code, with Tokio's `mpsc` and `oneshot` channels, is in [section 23](#23-tokio-channels-mpsc-oneshot-broadcast-and-watch).

### A worker pool on std channels

`mpsc::Receiver` cannot be cloned: there is only one consumer. To let several worker threads take jobs from one queue, share the receiver behind a `Mutex` (each worker locks, takes one job, unlocks). It works, but [crossbeam-channel](#7-crossbeam-channel) does it better, without the lock.

```rust
// file: conc/src/bin/worker_pool.rs
use std::sync::mpsc;
use std::sync::{Arc, Mutex};
use std::thread;

type Job = Box<dyn FnOnce() -> String + Send + 'static>;

fn main() {
    let (job_tx, job_rx) = mpsc::channel::<Job>();
    let job_rx = Arc::new(Mutex::new(job_rx));
    let (result_tx, result_rx) = mpsc::channel::<(usize, String)>();

    let workers: Vec<_> = (0..3)
        .map(|id| {
            let job_rx = Arc::clone(&job_rx);
            let result_tx = result_tx.clone();
            thread::spawn(move || loop {
                // The guard is a temporary: the lock is released at the end of this statement,
                // before the job runs, so other workers can take jobs meanwhile.
                let job = job_rx.lock().unwrap().recv();
                match job {
                    Ok(job) => result_tx.send((id, job())).unwrap(),
                    Err(_) => break, // queue closed
                }
            })
        })
        .collect();
    drop(result_tx);

    for n in 1..=6u64 {
        job_tx.send(Box::new(move || format!("order {n}: total {}", n * 25))).unwrap();
    }
    drop(job_tx); // close the queue: workers exit when it is empty

    let mut results: Vec<String> = result_rx.iter().map(|(_worker, r)| r).collect();
    results.sort();
    for r in results {
        println!("{r}");
    }
    for w in workers {
        w.join().unwrap();
    }
}
```

```console
$ cd conc
$ cargo run -q --bin worker_pool
order 1: total 25
order 2: total 50
order 3: total 75
order 4: total 100
order 5: total 125
order 6: total 150
```

A subtle point: `let job = job_rx.lock().unwrap().recv();` releases the lock at the semicolon. Writing `while let Ok(job) = job_rx.lock().unwrap().recv() { job() }` instead keeps the temporary guard alive for the whole loop body, so only one worker at a time would run a job. Temporaries in a `while let` (or `if let`, or `match`) scrutinee live until the end of the statement.

---

## 7. crossbeam-channel

The `crossbeam-channel` crate is the most used alternative to `std::sync::mpsc`. (Since Rust 1.67 the standard library's `mpsc` is in fact based on crossbeam's implementation, but keeps the single-consumer API.) It adds:

- **Multiple consumers**: `Receiver` is `Clone`; each message goes to exactly one receiver. Perfect for worker pools.
- **`select!`**: wait on several channels at once, with an optional timeout or default case.
- **Timer channels**: `after(d)` delivers one message after `d`; `tick(d)` delivers one every `d`.
- `bounded(n)`, `bounded(0)` (rendezvous), `unbounded()`, and `never()`.

The standard library also has `std::sync::mpmc` with a multi-consumer API, but it is still unstable in Rust 1.100.

```rust
// file: conc/src/bin/crossbeam.rs
use crossbeam_channel::{after, bounded, select, tick, unbounded};
use std::thread;
use std::time::Duration;

fn main() {
    // Worker pool: 3 workers share one bounded job queue (no Mutex needed).
    let (job_tx, job_rx) = bounded::<u64>(4);
    let (res_tx, res_rx) = unbounded::<(usize, u64, u64)>();
    let workers: Vec<_> = (0..3)
        .map(|id| {
            let jobs = job_rx.clone();
            let results = res_tx.clone();
            thread::spawn(move || {
                for order_id in jobs {
                    // `for` ends when all senders are dropped and the queue is empty
                    results.send((id, order_id, order_id * 100)).unwrap();
                }
            })
        })
        .collect();
    drop(res_tx);
    for id in 1..=6 {
        job_tx.send(id).unwrap();
    }
    drop(job_tx);
    let mut totals: Vec<(u64, u64)> = res_rx.iter().map(|(_, id, total)| (id, total)).collect();
    totals.sort();
    println!("totals: {totals:?}");
    for w in workers {
        w.join().unwrap();
    }

    // select!: wait for whichever channel is ready first.
    let (fast_tx, fast_rx) = unbounded::<&str>();
    let (slow_tx, slow_rx) = unbounded::<&str>();
    thread::spawn(move || {
        thread::sleep(Duration::from_millis(10));
        fast_tx.send("fast").unwrap();
        thread::sleep(Duration::from_millis(100));
        slow_tx.send("slow").unwrap();
    });
    let ticker = tick(Duration::from_millis(40));
    let deadline = after(Duration::from_millis(300));
    let mut ticks = 0;
    let mut got = Vec::new();
    loop {
        select! {
            recv(fast_rx) -> msg => if let Ok(m) = msg { got.push(m) },
            recv(slow_rx) -> msg => match msg {
                Ok(m) => { got.push(m); break; }
                Err(_) => break,
            },
            recv(ticker) -> _ => ticks += 1,
            recv(deadline) -> _ => { println!("timed out"); break; }
        }
    }
    println!("received {got:?} with at least 2 ticks in between: {}", ticks >= 2);

    // select! with a default: a non-blocking poll of several channels
    let (_tx, rx) = unbounded::<i32>();
    select! {
        recv(rx) -> v => println!("value {v:?}"),
        default => println!("nothing ready"),
    }
}
```

```console
$ cd conc
$ cargo run -q --bin crossbeam
totals: [(1, 100), (2, 200), (3, 300), (4, 400), (5, 500), (6, 600)]
received ["fast", "slow"] with at least 2 ticks in between: true
nothing ready
```

If several branches of `select!` are ready at the same time, crossbeam picks one **at random**, so no channel can starve the others.

| Need | Use |
|---|---|
| One consumer, std only | `std::sync::mpsc` |
| Several consumers, `select!`, timers | `crossbeam-channel` |
| Same as crossbeam, plus `async` send/receive on the same channel | `flume` |
| Channels between async tasks | `tokio::sync::{mpsc, oneshot, broadcast, watch}` ([section 23](#23-tokio-channels-mpsc-oneshot-broadcast-and-watch)) |

---

## 8. Shared state: Mutex and Arc

Sometimes several threads really need to read and change the same data. `Mutex<T>` (mutual exclusion) **owns** the data it protects; the only way to reach it is `lock()`, which blocks until no other thread holds the lock and returns a **guard**. The guard dereferences to `&mut T` and unlocks when dropped. Unlike C or Java, you cannot forget to lock: the data is simply not reachable otherwise.

`Arc<T>` (atomically reference-counted) lets several threads **own** the mutex. Together, `Arc<Mutex<T>>` is the standard shape for shared mutable state.

```rust
// file: conc/src/bin/mutex_counter.rs
use std::collections::HashMap;
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0u64));
    let handles: Vec<_> = (0..8)
        .map(|_| {
            let counter = Arc::clone(&counter);
            thread::spawn(move || {
                for _ in 0..10_000 {
                    *counter.lock().unwrap() += 1; // lock, add, unlock (guard dropped at `;`)
                }
            })
        })
        .collect();
    for h in handles {
        h.join().unwrap();
    }
    println!("counter = {}", *counter.lock().unwrap());

    // Mutex in a static: `Mutex::new` is const, no Arc or lazy init needed.
    static STOCK: Mutex<Vec<(&str, u32)>> = Mutex::new(Vec::new());
    STOCK.lock().unwrap().push(("keyboard", 3));

    // Keep critical sections short: compute outside, lock only to publish.
    let totals = Mutex::new(HashMap::new());
    thread::scope(|s| {
        for customer in ["ada", "bob", "ada", "cy"] {
            let totals = &totals; // scoped threads can borrow the Mutex: no Arc
            s.spawn(move || {
                let amount = customer.len() as u32 * 10; // "expensive" work without the lock
                *totals.lock().unwrap().entry(customer).or_insert(0) += amount;
            });
        }
    });
    let mut totals: Vec<_> = totals.into_inner().unwrap().into_iter().collect(); // no lock needed: we own it
    totals.sort();
    println!("totals = {totals:?}, stock = {:?}", STOCK.lock().unwrap());

    // try_lock: do not wait if the lock is taken
    let m = Mutex::new(1);
    let guard = m.lock().unwrap();
    println!("try_lock while locked: {}", m.try_lock().is_err());
    drop(guard);
    println!("try_lock after unlock: {:?}", m.try_lock().map(|g| *g));

    // get_mut: with &mut Mutex we have exclusive access, so no locking at all
    let mut m = Mutex::new(vec![1]);
    m.get_mut().unwrap().push(2);
    println!("{:?}", m.into_inner().unwrap());
}
```

```console
$ cd conc
$ cargo run -q --bin mutex_counter
counter = 80000
totals = [("ada", 60), ("bob", 30), ("cy", 20)], stock = [("keyboard", 3)]
try_lock while locked: true
try_lock after unlock: Ok(1)
[1, 2]
```

### Poisoning

If a thread **panics while holding a lock**, the mutex is marked *poisoned*: the data may have been left half-updated. Every later `lock()` returns `Err(PoisonError)`. That is why `lock()` returns a `Result`, and why most code calls `.unwrap()` on it: propagating the panic is usually right. When you know how to repair the data, recover the guard from the error.

```rust
// file: conc/src/bin/poison.rs
use std::sync::{Arc, Mutex};
use std::thread;

#[derive(Debug)]
struct Inventory {
    reserved: u32,
    available: u32, // invariant: reserved + available == 10
}

fn main() {
    let inv = Arc::new(Mutex::new(Inventory { reserved: 0, available: 10 }));

    let inv2 = Arc::clone(&inv);
    let r = thread::spawn(move || {
        let mut g = inv2.lock().unwrap();
        g.reserved += 3;
        panic!("crashed between the two updates"); // `available` never decremented
    })
    .join();
    println!("thread panicked: {}", r.is_err());
    println!("poisoned: {}", inv.is_poisoned());

    match inv.lock() {
        Ok(g) => println!("ok: {g:?}"),
        Err(poisoned) => {
            let mut g = poisoned.into_inner(); // take the guard anyway
            println!("recovering from broken state: {g:?}");
            g.available = 10 - g.reserved; // repair the invariant
        }
    }
    inv.clear_poison(); // we repaired it: unmark it
    println!("after repair: {:?}, poisoned: {}", inv.lock().unwrap(), inv.is_poisoned());
}
```

```console
$ cd conc
$ cargo run -q --bin poison

thread '<unnamed>' (<any>) panicked at src/bin/poison.rs:18:9:
crashed between the two updates
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
thread panicked: true
poisoned: true
recovering from broken state: Inventory { reserved: 3, available: 10 }
after repair: Inventory { reserved: 3, available: 7 }, poisoned: false
```

The `parking_lot` crate's locks and Tokio's async locks do **not** poison ([section 12](#12-parking_lot-and-dashmap)). The standard library has non-poisoning variants (`std::sync::nonpoison`) but they are unstable in Rust 1.100.

### `Arc` details

- `Arc::clone(&a)` only increments a counter; the data is not copied. Writing `Arc::clone(&a)` rather than `a.clone()` makes that visible in code review.
- `Arc::strong_count`, `Arc::weak_count`; `Arc::downgrade` gives a `Weak` that does not keep the value alive (for caches and back-pointers).
- `Arc::try_unwrap(a)` and `Arc::into_inner(a)` give back the `T` when you hold the last reference.
- `Arc::make_mut(&mut a)` is copy-on-write: it clones the inner value only if other references exist.
- `Arc<str>` and `Arc<[T]>` are cheap shared immutable strings and slices; immutable shared data needs no lock at all.

```rust
// file: conc/src/bin/arc_details.rs
use std::sync::{Arc, Weak};
use std::thread;

fn main() {
    // Immutable shared configuration: Arc alone, no Mutex.
    let config: Arc<str> = Arc::from("currency=EUR");
    let readers: Vec<_> = (0..3)
        .map(|i| {
            let config = Arc::clone(&config);
            thread::spawn(move || format!("reader {i} sees {config}"))
        })
        .collect();
    for r in readers {
        println!("{}", r.join().unwrap());
    }

    // Weak references do not keep the value alive.
    let strong = Arc::new(String::from("order cache"));
    let weak: Weak<String> = Arc::downgrade(&strong);
    println!("strong={} weak={}", Arc::strong_count(&strong), Arc::weak_count(&strong));
    println!("upgrade while alive: {:?}", weak.upgrade());
    drop(strong);
    println!("upgrade after drop: {:?}", weak.upgrade());

    // Copy-on-write with make_mut
    let mut a = Arc::new(vec![1, 2, 3]);
    let b = Arc::clone(&a);
    Arc::make_mut(&mut a).push(4); // `b` still points at the old vector: clone happens here
    println!("a={a:?} b={b:?} same allocation: {}", Arc::ptr_eq(&a, &b));

    // Getting the value back out
    let only = Arc::new(String::from("last owner"));
    println!("{:?}", Arc::try_unwrap(only));
}
```

```console
$ cd conc
$ cargo run -q --bin arc_details
reader 0 sees currency=EUR
reader 1 sees currency=EUR
reader 2 sees currency=EUR
strong=1 weak=1
upgrade while alive: Some("order cache")
upgrade after drop: None
a=[1, 2, 3, 4] b=[1, 2, 3] same allocation: false
Ok("last owner")
```

---

## 9. RwLock, Condvar, Barrier and one-time initialization

### `RwLock`: many readers or one writer

`RwLock<T>` allows any number of simultaneous readers (`read()` returns a guard giving `&T`), or one writer (`write()` gives `&mut T`). It helps when reads are frequent, long, and writes rare. For short critical sections a `Mutex` is often as fast or faster, because a read lock still writes to a shared counter. On Linux, the standard library's `RwLock` prefers writers: once a writer waits, new readers wait too, so writers do not starve.

```rust
// file: conc/src/bin/rwlock.rs
use std::collections::HashMap;
use std::sync::RwLock;
use std::thread;
use std::time::Duration;

fn main() {
    let prices: RwLock<HashMap<&str, u32>> = RwLock::new(HashMap::from([("keyboard", 4999), ("mouse", 1999)]));

    thread::scope(|s| {
        // Four readers hold the read lock at the same time.
        for i in 0..4 {
            let prices = &prices;
            s.spawn(move || {
                let guard = prices.read().unwrap();
                thread::sleep(Duration::from_millis(50)); // all four sleep in parallel
                let _ = (i, guard.get("mouse"));
            });
        }
    });

    // One writer
    prices.write().unwrap().insert("monitor", 19999);

    // A write guard can be downgraded to a read guard atomically (Rust 1.92+):
    // no other writer can sneak in between.
    let mut w = prices.write().unwrap();
    *w.get_mut("mouse").unwrap() = 1799;
    let r = std::sync::RwLockWriteGuard::downgrade(w);
    let mut items: Vec<_> = r.iter().map(|(k, v)| format!("{k}={v}")).collect();
    items.sort();
    println!("{}", items.join(", "));
    drop(r);

    // Same-thread deadlock trap: read() then write() on the same lock would block forever.
    let lock = RwLock::new(0);
    let r1 = lock.read().unwrap();
    println!("try_write while a reader exists: {}", lock.try_write().is_err());
    drop(r1);
}
```

```console
$ cd conc
$ cargo run -q --bin rwlock
keyboard=4999, monitor=19999, mouse=1799
try_write while a reader exists: true
```

### `Condvar`: wait for a condition without spinning

A **condition variable** lets a thread sleep until another thread says "something changed". It is always used together with a `Mutex` that protects the condition. The waiting thread:

1. locks the mutex,
2. checks the condition; if false, calls `cvar.wait(guard)`, which **atomically** unlocks and sleeps, then re-locks before returning,
3. checks again (the wake-up may be *spurious*, or another thread may have consumed the change).

`wait_while(guard, |state| condition)` does the loop for you. Here is a bounded blocking queue, the core of many producer/consumer systems, built from one `Mutex` and two `Condvar`s:

```rust
// file: conc/src/bin/condvar_queue.rs
use std::collections::VecDeque;
use std::sync::{Condvar, Mutex};
use std::thread;
use std::time::Duration;

struct BoundedQueue<T> {
    items: Mutex<VecDeque<T>>,
    not_empty: Condvar,
    not_full: Condvar,
    capacity: usize,
}

impl<T> BoundedQueue<T> {
    fn new(capacity: usize) -> Self {
        Self { items: Mutex::new(VecDeque::new()), not_empty: Condvar::new(), not_full: Condvar::new(), capacity }
    }

    fn push(&self, item: T) {
        let guard = self.items.lock().unwrap();
        // Sleep (with the lock released) while the queue is full.
        let mut items = self.not_full.wait_while(guard, |q| q.len() == self.capacity).unwrap();
        items.push_back(item);
        self.not_empty.notify_one(); // wake one waiting consumer
    }

    fn pop(&self) -> T {
        let guard = self.items.lock().unwrap();
        let mut items = self.not_empty.wait_while(guard, |q| q.is_empty()).unwrap();
        let item = items.pop_front().unwrap();
        self.not_full.notify_one(); // wake one waiting producer
        item
    }

    fn pop_timeout(&self, d: Duration) -> Option<T> {
        let guard = self.items.lock().unwrap();
        let (mut items, result) = self.not_empty.wait_timeout_while(guard, d, |q| q.is_empty()).unwrap();
        if result.timed_out() { None } else { items.pop_front() }
    }
}

fn main() {
    let q = BoundedQueue::new(2);
    let consumed = thread::scope(|s| {
        s.spawn(|| {
            for i in 1..=5 {
                q.push(i * 100); // blocks when 2 items are waiting
            }
        });
        let consumer = s.spawn(|| (0..5).map(|_| q.pop()).collect::<Vec<_>>());
        consumer.join().unwrap()
    });
    println!("consumed {consumed:?}");
    println!("pop with timeout on empty queue: {:?}", q.pop_timeout(Duration::from_millis(30)));
}
```

```console
$ cd conc
$ cargo run -q --bin condvar_queue
consumed [100, 200, 300, 400, 500]
pop with timeout on empty queue: None
```

Rules for condition variables:

- Always check the condition in a loop (or use `wait_while`). Never assume that being woken means the condition holds.
- Change the condition **while holding the mutex**, then notify. Otherwise a waiter can check, see "false", and go to sleep just after your notification: a *lost wake-up*.
- `notify_one` wakes one waiter, `notify_all` wakes all (use it when waiters wait for different conditions, or when the change matters to everyone, such as "shutting down").

### `Barrier`: wait until everyone arrives

A `Barrier::new(n)` blocks each thread calling `wait()` until `n` threads have called it; then all continue. Exactly one of them gets `is_leader() == true`. Barriers are useful for phases ("all workers loaded their data, now start") and, in this guide, for making race demonstrations deterministic.

```rust
// file: conc/src/bin/barrier.rs
use std::sync::{Barrier, Mutex};
use std::thread;

fn main() {
    let barrier = Barrier::new(3);
    let log = Mutex::new(Vec::new());
    thread::scope(|s| {
        for id in 0..3 {
            let (barrier, log) = (&barrier, &log);
            s.spawn(move || {
                log.lock().unwrap().push(format!("phase 1: worker {id}"));
                let result = barrier.wait(); // nobody starts phase 2 before all finished phase 1
                if result.is_leader() {
                    log.lock().unwrap().push("leader: all workers finished phase 1".into());
                }
                barrier.wait();
                log.lock().unwrap().push(format!("phase 2: worker {id}"));
            });
        }
    });
    let log = log.into_inner().unwrap();
    // Inside a phase the order varies, but no phase-2 line can come before a phase-1 line.
    let last_p1 = log.iter().rposition(|l| l.starts_with("phase 1")).unwrap();
    let first_p2 = log.iter().position(|l| l.starts_with("phase 2")).unwrap();
    println!("{} entries; leader line between the phases: {}", log.len(), log[3].starts_with("leader"));
    println!("phases never overlap: {}", last_p1 < first_p2);
}
```

```console
$ cd conc
$ cargo run -q --bin barrier
7 entries; leader line between the phases: true
phases never overlap: true
```

### One-time initialization: `Once`, `OnceLock`, `LazyLock`

| Type | Use |
|---|---|
| `LazyLock<T>` | A `static` initialized on first access by a closure given at the definition |
| `OnceLock<T>` | A cell written at most once, possibly with a value only known at run time (`get_or_init`, `set`, `get`) |
| `Once` | Run a side effect exactly once (`call_once`); the old building block |

All three are thread-safe: if several threads race to initialize, exactly one runs the initializer and the others **block** until it is done.

```rust
// file: conc/src/bin/once.rs
use std::collections::HashMap;
use std::sync::atomic::{AtomicU32, Ordering};
use std::sync::{LazyLock, OnceLock};
use std::thread;

static INIT_CALLS: AtomicU32 = AtomicU32::new(0);

// Initialized on first use, by whichever thread gets there first.
static TAX_RATES: LazyLock<HashMap<&'static str, u32>> = LazyLock::new(|| {
    INIT_CALLS.fetch_add(1, Ordering::Relaxed);
    thread::sleep(std::time::Duration::from_millis(20)); // slow init: other threads wait
    HashMap::from([("IT", 22), ("DE", 19), ("FR", 20)])
});

// Set once at startup from a value computed at run time.
static SERVICE_NAME: OnceLock<String> = OnceLock::new();

fn main() {
    SERVICE_NAME.set(format!("orders-{}", 1)).unwrap();
    println!("second set fails: {:?}", SERVICE_NAME.set("other".into()));

    let rates: Vec<u32> = thread::scope(|s| {
        let hs: Vec<_> = ["IT", "DE", "FR", "IT"].map(|c| s.spawn(move || TAX_RATES[c])).into();
        hs.into_iter().map(|h| h.join().unwrap()).collect()
    });
    println!("rates {rates:?}, initializer ran {} time(s)", INIT_CALLS.load(Ordering::Relaxed));
    println!("service: {}", SERVICE_NAME.get().unwrap());

    // OnceLock as a lazily computed field
    let cache: OnceLock<u64> = OnceLock::new();
    let v1 = *cache.get_or_init(|| (1..=20).product());
    let v2 = *cache.get_or_init(|| unreachable!("already initialized"));
    println!("20! = {v1} (cached: {})", v1 == v2);
}
```

```console
$ cd conc
$ cargo run -q --bin once
second set fails: Err("other")
rates [22, 19, 20, 22], initializer ran 1 time(s)
service: orders-1
20! = 2432902008176640000 (cached: true)
```

---

## 10. Atomics and memory ordering

Atomic types (`AtomicBool`, `AtomicU8` ... `AtomicU64`, `AtomicUsize`, `AtomicI*`, `AtomicPtr<T>`) are integers that several threads can read and modify **without a lock**, using special CPU instructions. Every operation is *indivisible*: no thread ever sees half of a write, and a read-modify-write such as `fetch_add` can never lose an update.

| Operation | Meaning |
|---|---|
| `load(ord)`, `store(v, ord)` | Read, write |
| `swap(v, ord)` | Write and return the old value |
| `fetch_add`, `fetch_sub`, `fetch_and`, `fetch_or`, `fetch_xor`, `fetch_max`, `fetch_min` | Read-modify-write, returns the old value |
| `compare_exchange(current, new, success_ord, failure_ord)` | Write `new` only if the value is still `current`; returns `Ok(old)` or `Err(actual)` |
| `compare_exchange_weak` | Same, but may fail spuriously; cheaper in a retry loop on ARM |
| `try_update(set_ord, fetch_ord, f)` | A CAS loop around a closure; returns `Ok(old)` or `Err(old)` if `f` returned `None`. Stable since Rust 1.95; the old name `fetch_update` is deprecated (*renamed to `try_update` for consistency*) |
| `update(set_ord, fetch_ord, f)` | Same, for a closure that always returns a new value (Rust 1.95+) |
| `get_mut()`, `into_inner()` | Plain access when you have `&mut` or ownership |

### Why plain `+=` is not enough

A non-atomic increment is three steps: load, add, store. Two threads can both load `5`, both add one, both store `6`: one increment is lost. Rust will not let you write that with ordinary integers (it would be a data race, rejected by the borrow checker), but you can show the effect with atomics by *splitting* the read-modify-write into a separate `load` and `store`:

```rust
// file: conc/src/bin/lost_update.rs
use std::sync::atomic::{AtomicU64, Ordering::Relaxed};
use std::thread;

fn main() {
    let racy = AtomicU64::new(0);
    let correct = AtomicU64::new(0);
    thread::scope(|s| {
        for _ in 0..4 {
            s.spawn(|| {
                for _ in 0..100_000 {
                    // WRONG: each step is atomic, but the sequence is not.
                    let v = racy.load(Relaxed);
                    racy.store(v + 1, Relaxed);
                    // RIGHT: one indivisible read-modify-write.
                    correct.fetch_add(1, Relaxed);
                }
            });
        }
    });
    let lost = 400_000 - racy.load(Relaxed);
    println!("load+store lost updates: {}", lost > 0);
    println!("fetch_add total: {}", correct.load(Relaxed));
}
```

```console
$ cd conc
$ cargo run -q --bin lost_update
load+store lost updates: true
fetch_add total: 400000
```

This is a **race condition** that is not a data race: there is no undefined behavior, every access is atomic, and the result is still wrong. The compiler cannot catch logic like this.

### Memory ordering: what `Ordering` really means

Each atomic operation takes an `Ordering`. It does not affect the atomic operation itself; it controls **what other memory operations around it may be reordered with**, and therefore what *other* threads are guaranteed to see. Both the compiler and the CPU reorder memory accesses freely as long as a single thread cannot notice. Another thread can notice.

| Ordering | Guarantee | Typical use |
|---|---|---|
| `Relaxed` | Only atomicity of this one variable. No ordering with other memory. | Counters, statistics, IDs |
| `Release` (stores) | All memory writes **before** this store become visible to a thread that reads this value with `Acquire` | Publishing data: "the data is ready" flag |
| `Acquire` (loads) | Memory reads **after** this load see everything the releasing thread wrote before its `Release` store | Consuming published data |
| `AcqRel` (read-modify-write) | Both: acquire on the read, release on the write | Locks, reference counts on drop |
| `SeqCst` | Acquire/release, plus **one global order** of all `SeqCst` operations that every thread agrees on | Algorithms where several threads each write one flag and read another's |

The pair **Release store → Acquire load of the same value** creates a *happens-before* relation: when the acquiring thread sees the released value, everything that happened before the release in the other thread has happened before the acquire. This is the foundation of every lock and channel.

#### Example 1: publishing data with Release/Acquire

```rust
// file: conc/src/bin/release_acquire.rs
use std::sync::atomic::{AtomicBool, AtomicU64, Ordering};
use std::thread;

static DATA: AtomicU64 = AtomicU64::new(0); // could be any memory, even non-atomic behind UnsafeCell
static READY: AtomicBool = AtomicBool::new(false);

fn main() {
    thread::scope(|s| {
        s.spawn(|| {
            DATA.store(42, Ordering::Relaxed); // 1. write the payload
            READY.store(true, Ordering::Release); // 2. publish: everything above is visible to an Acquire reader
        });
        s.spawn(|| {
            while !READY.load(Ordering::Acquire) { // 3. wait until published
                std::hint::spin_loop(); // tells the CPU we are spinning (PAUSE on x86)
            }
            // 4. guaranteed to see 42: the Acquire load synchronized with the Release store
            println!("data = {}", DATA.load(Ordering::Relaxed));
        });
    });
}
```

```console
$ cd conc
$ cargo run -q --bin release_acquire
data = 42
```

If both `READY` operations were `Relaxed`, the reader could see `READY == true` and still read `DATA == 0` on a weakly ordered CPU (ARM, POWER, RISC-V), or after a compiler reordering. On x86-64, ordinary loads and stores already behave like acquire and release in hardware, so this particular bug rarely shows up there, but the compiler may still reorder; and the code would break on ARM servers and Apple machines. Always write the ordering the algorithm needs, not what happens to work on your CPU.

#### Example 2: when you need `SeqCst` (store buffering, really observed)

Even x86-64 reorders one thing: a **store followed by a load of a different address**. The store waits in the core's *store buffer* while the load already reads from cache. The classic test ("store buffering"): thread A writes `X = 1` then reads `Y`; thread B writes `Y = 1` then reads `X`. Intuitively at least one of them must see the other's `1`. With `Release`/`Acquire` (or `Relaxed`), **both can read 0**. Only `SeqCst` (which on x86-64 compiles the store to `xchg`, flushing the store buffer) forbids it, because it puts all four operations into one global order.

The following program runs the test 200,000 times with each ordering and counts how often both threads read 0:

```rust
// file: conc/src/bin/store_buffering.rs
use std::sync::atomic::{AtomicBool, AtomicU32, Ordering};
use std::thread;

const ROUNDS: u32 = 200_000;

fn run(store_ord: Ordering, load_ord: Ordering) -> u32 {
    let (x, y) = (AtomicBool::new(false), AtomicBool::new(false));
    let (r1, r2) = (AtomicBool::new(false), AtomicBool::new(false));
    let go = AtomicU32::new(0); // round number the threads may start
    let done = AtomicU32::new(0); // how many threads finished the current round
    let mut both_zero = 0;
    thread::scope(|s| {
        for (me, other, result) in [(&x, &y, &r1), (&y, &x, &r2)] {
            let (go, done) = (&go, &done);
            s.spawn(move || {
                for round in 1..=ROUNDS {
                    while go.load(Ordering::Acquire) != round {
                        std::hint::spin_loop(); // spin, so both threads start at nearly the same instant
                    }
                    me.store(true, store_ord); // the test: write my flag...
                    result.store(other.load(load_ord), Ordering::Relaxed); // ...then read the other one
                    done.fetch_add(1, Ordering::AcqRel);
                }
            });
        }
        for round in 1..=ROUNDS {
            x.store(false, Ordering::Relaxed);
            y.store(false, Ordering::Relaxed);
            done.store(0, Ordering::Relaxed);
            go.store(round, Ordering::Release); // start the round
            while done.load(Ordering::Acquire) != 2 {
                std::hint::spin_loop();
            }
            if !r1.load(Ordering::Relaxed) && !r2.load(Ordering::Relaxed) {
                both_zero += 1;
            }
        }
    });
    both_zero
}

fn main() {
    let weak = run(Ordering::Release, Ordering::Acquire);
    println!("Release/Acquire: both threads read 0 in {weak} of {ROUNDS} rounds");
    let strong = run(Ordering::SeqCst, Ordering::SeqCst);
    println!("SeqCst:          both threads read 0 in {strong} of {ROUNDS} rounds");
}
```

```console
$ cd conc
$ cargo run -q --release --bin store_buffering
Release/Acquire: both threads read 0 in <any> of 200000 rounds
SeqCst:          both threads read 0 in 0 of 200000 rounds
```

The two threads spin on a shared round counter so that they start each round at almost the same instant. The first count changes from run to run; in five runs on this machine it was between about 44,000 and 167,000 of 200,000 rounds, so the "impossible" outcome is in fact common. The second count is always 0. That is real hardware reordering, observed from safe Rust. Algorithms of this shape (Dekker's and Peterson's mutual exclusion, "set my flag, then check yours") need `SeqCst`. Most others do not.

#### Practical rules

1. Use a `Mutex` or a channel unless profiling shows the lock matters. They get the orderings right for you.
2. Independent counters and statistics: `Relaxed`.
3. One thread publishes data, another consumes it: `Release` on the store, `Acquire` on the load that observes it.
4. Read-modify-write that both consumes and publishes (taking a lock, the last `Arc` decrement): `AcqRel` (or `Acquire` on lock, `Release` on unlock).
5. Several flags read and written in a "store then load" pattern: `SeqCst`. If unsure, `SeqCst` is never *less* correct, only sometimes slower.
6. Test lock-free code with the `loom` crate (it explores all interleavings allowed by the memory model) and run it on ARM too.

### A spin lock from atomics

To see how acquire and release build a lock, here is a minimal spin lock: `compare_exchange` with `Acquire` to take it, a `Release` store to free it. It also shows the `UnsafeCell` + `unsafe impl Sync` pattern behind every lock type ([guide 06](06-unsafe-ffi-macros.md) explains the `unsafe` parts).

```rust
// file: conc/src/bin/spinlock.rs
use std::cell::UnsafeCell;
use std::ops::{Deref, DerefMut};
use std::sync::atomic::{AtomicBool, Ordering};
use std::thread;

pub struct SpinLock<T> {
    locked: AtomicBool,
    value: UnsafeCell<T>,
}

// SAFETY: the lock guarantees exclusive access to `value`, so sharing a SpinLock between
// threads is fine as long as T itself may be sent between threads.
unsafe impl<T: Send> Sync for SpinLock<T> {}

pub struct Guard<'a, T> {
    lock: &'a SpinLock<T>,
}

impl<T> SpinLock<T> {
    pub const fn new(value: T) -> Self {
        Self { locked: AtomicBool::new(false), value: UnsafeCell::new(value) }
    }
    pub fn lock(&self) -> Guard<'_, T> {
        // Acquire: everything the previous owner wrote before unlocking is visible to us.
        while self.locked.compare_exchange_weak(false, true, Ordering::Acquire, Ordering::Relaxed).is_err() {
            while self.locked.load(Ordering::Relaxed) {
                std::hint::spin_loop(); // spin on a plain load: cheaper than repeated CAS
            }
        }
        Guard { lock: self }
    }
}

impl<T> Deref for Guard<'_, T> {
    type Target = T;
    fn deref(&self) -> &T {
        // SAFETY: we hold the lock, so no one else has a reference to the value.
        unsafe { &*self.lock.value.get() }
    }
}
impl<T> DerefMut for Guard<'_, T> {
    fn deref_mut(&mut self) -> &mut T {
        // SAFETY: as above, and `&mut self` makes this reference exclusive.
        unsafe { &mut *self.lock.value.get() }
    }
}
impl<T> Drop for Guard<'_, T> {
    fn drop(&mut self) {
        // Release: our writes become visible to the next thread that acquires the lock.
        self.lock.locked.store(false, Ordering::Release);
    }
}

fn main() {
    let orders = SpinLock::new(Vec::new());
    thread::scope(|s| {
        for t in 0..4 {
            let orders = &orders;
            s.spawn(move || {
                for i in 0..1000 {
                    orders.lock().push(t * 1000 + i);
                }
            });
        }
    });
    let v = orders.lock();
    println!("{} orders recorded, all distinct: {}", v.len(), {
        let mut s = v.clone();
        s.sort();
        s.dedup();
        s.len() == 4000
    });
}
```

```console
$ cd conc
$ cargo run -q --bin spinlock
4000 orders recorded, all distinct: true
```

Spin locks waste CPU while waiting and behave badly when the holder is descheduled; real mutexes (`std::sync::Mutex` uses a Linux *futex*) spin briefly, then sleep in the kernel. Use spin locks only in kernels and embedded code without an OS.

### `compare_exchange` and `try_update` in practice

```rust
// file: conc/src/bin/cas.rs
use std::sync::atomic::{AtomicU32, AtomicU64, Ordering};
use std::thread;

/// Reserve `n` units of stock without a lock; never go below zero.
fn reserve(stock: &AtomicU32, n: u32) -> Result<u32, u32> {
    stock.try_update(Ordering::AcqRel, Ordering::Acquire, |cur| cur.checked_sub(n))
}

static NEXT_ID: AtomicU64 = AtomicU64::new(1000);

fn next_order_id() -> u64 {
    NEXT_ID.fetch_add(1, Ordering::Relaxed) // unique IDs only need atomicity
}

fn main() {
    let stock = AtomicU32::new(10);
    let results: Vec<Result<u32, u32>> = thread::scope(|s| {
        let hs: Vec<_> = (0..6).map(|_| s.spawn(|| reserve(&stock, 3))).collect();
        hs.into_iter().map(|h| h.join().unwrap()).collect()
    });
    let ok = results.iter().filter(|r| r.is_ok()).count();
    println!("{ok} reservations succeeded, {} refused, stock left {}", 6 - ok, stock.load(Ordering::Acquire));

    // A hand-written CAS loop: set to the maximum seen value (what fetch_max does).
    let high_water = AtomicU32::new(0);
    for v in [5, 17, 3, 12] {
        let mut cur = high_water.load(Ordering::Relaxed);
        while v > cur {
            match high_water.compare_exchange_weak(cur, v, Ordering::Relaxed, Ordering::Relaxed) {
                Ok(_) => break,
                Err(actual) => cur = actual, // someone else changed it: retry with the new value
            }
        }
    }
    println!("high water mark: {}", high_water.load(Ordering::Relaxed));

    let ids: Vec<u64> = (0..3).map(|_| next_order_id()).collect();
    println!("ids: {ids:?}");
}
```

```console
$ cd conc
$ cargo run -q --bin cas
3 reservations succeeded, 3 refused, stock left 1
high water mark: 17
ids: [1000, 1001, 1002]
```

Two more tools exist for experts: `std::sync::atomic::fence(ord)` (an ordering barrier not tied to one variable) and `compiler_fence` (prevents only compiler reordering, used with signal handlers). The *Rust Atomics and Locks* book by Mara Bos (free online, see the references) is the best deep dive.

---

## 11. Deadlocks and other bugs the compiler does not catch

A **deadlock** happens when threads wait for each other in a cycle. The classic case: thread 1 holds lock A and waits for B; thread 2 holds B and waits for A. Neither can continue, forever. Rust's type system does not prevent it.

Deadlocks are usually timing-dependent and hard to reproduce. The program below makes one **deterministic** with a barrier: both threads take their first lock, wait until the other has its first lock too, then try for the second. The main thread waits with a timeout and reports the deadlock instead of hanging:

```rust
// file: conc/src/bin/deadlock.rs
use std::sync::mpsc;
use std::sync::{Arc, Barrier, Mutex};
use std::thread;
use std::time::Duration;

struct Account {
    id: u32,
    balance: Mutex<i64>,
}

/// Transfer by locking `from` first, then `to`: the order depends on the arguments.
fn transfer_naive(from: &Account, to: &Account, amount: i64, both_hold_first: &Barrier) {
    let mut a = from.balance.lock().unwrap();
    both_hold_first.wait(); // make the bad interleaving certain
    let mut b = to.balance.lock().unwrap(); // waits for the other thread... forever
    *a -= amount;
    *b += amount;
}

/// Fix: always lock in a global order (by account id), whatever the direction.
fn transfer_ordered(from: &Account, to: &Account, amount: i64) {
    let (first, second) = if from.id < to.id { (from, to) } else { (to, from) };
    let mut g1 = first.balance.lock().unwrap();
    let mut g2 = second.balance.lock().unwrap();
    let (fb, tb) = if from.id < to.id { (&mut *g1, &mut *g2) } else { (&mut *g2, &mut *g1) };
    *fb -= amount;
    *tb += amount;
}

fn main() {
    let alice = Arc::new(Account { id: 1, balance: Mutex::new(100) });
    let bob = Arc::new(Account { id: 2, balance: Mutex::new(100) });

    // 1. The deadlock
    let barrier = Arc::new(Barrier::new(2));
    let (done_tx, done_rx) = mpsc::channel();
    for (from, to) in [(Arc::clone(&alice), Arc::clone(&bob)), (Arc::clone(&bob), Arc::clone(&alice))] {
        let (barrier, done_tx) = (Arc::clone(&barrier), done_tx.clone());
        thread::spawn(move || {
            transfer_naive(&from, &to, 10, &barrier);
            done_tx.send(()).unwrap();
        });
    }
    match done_rx.recv_timeout(Duration::from_millis(500)) {
        Ok(()) => println!("naive: finished (lucky timing)"),
        Err(_) => println!("naive: DEADLOCK, no transfer finished within 500 ms"),
    }
    // The two threads are stuck forever, holding both locks. We leave them behind.

    // 2. The fix, on two fresh accounts
    let carol = Account { id: 3, balance: Mutex::new(100) };
    let dave = Account { id: 4, balance: Mutex::new(100) };
    thread::scope(|s| {
        for _ in 0..1000 {
            s.spawn(|| transfer_ordered(&carol, &dave, 1));
            s.spawn(|| transfer_ordered(&dave, &carol, 1));
        }
    });
    println!("ordered: carol={} dave={}", carol.balance.lock().unwrap(), dave.balance.lock().unwrap());

    // 3. try_lock as an escape hatch: give up and retry instead of waiting forever
    let guard = alice.balance.try_lock();
    println!("alice's lock is still held by a stuck thread: {}", guard.is_err());
    std::process::exit(0); // main returning would also end the process; exit makes it explicit
}
```

```console
$ cd conc
$ cargo run -q --bin deadlock
naive: DEADLOCK, no transfer finished within 500 ms
ordered: carol=100 dave=100
alice's lock is still held by a stuck thread: true
```

Ways to avoid deadlocks:

| Technique | How |
|---|---|
| **Lock ordering** | Give every lock a rank (an id, an address) and always acquire in increasing order |
| **One lock** | Protect related data with a single `Mutex<State>` instead of several fine-grained locks |
| **Short critical sections** | Never call unknown code (callbacks, trait methods of user types) while holding a lock: it might lock something else |
| **Do not lock twice in one thread** | `std::sync::Mutex` is not re-entrant: locking it again in the same thread deadlocks (or panics); `ReentrantLock` exists but is unstable |
| **Message passing** | An actor owns the state; no locks to order ([section 6](#6-message-passing-with-std-channels)) |
| **`try_lock` with back-off** | Release everything and retry when a second lock is busy |
| **Detection** | `parking_lot`'s `deadlock_detection` feature reports cycles at run time (debug builds) |

The same-thread double lock is worth seeing, because it happens by accident with temporaries:

```rust
// file: conc/src/bin/double_lock.rs
use std::sync::Mutex;

fn main() {
    let m = Mutex::new(vec![1, 2, 3]);
    // The guard from `m.lock()` in the `if let` scrutinee lives until the end of the
    // whole `if let ... else` statement. Locking again inside would deadlock.
    if let Some(first) = m.lock().unwrap().first().copied() {
        let second_try = m.try_lock(); // a `lock()` here would wait for itself, forever
        println!("first = {first}; lock still held inside the if let: {}", second_try.is_err());
    }
    // Fix: end the guard's life before the block.
    let first = m.lock().unwrap().first().copied();
    if let Some(first) = first {
        m.lock().unwrap().push(first * 10);
    }
    println!("{:?}", m.lock().unwrap());
}
```

```console
$ cd conc
$ cargo run -q --bin double_lock
first = 1; lock still held inside the if let: true
[1, 2, 3, 10]
```

Other bugs the compiler does not catch:

- **Race conditions in logic** (check-then-act): `if map.lock().contains_key(k) { map.lock().insert(k, v) }` takes the lock twice; another thread can insert between the two. Do both under one guard, or use the `entry` API.
- **Livelock**: threads keep reacting to each other (both back off, both retry, forever) without progress. Add randomized back-off.
- **Starvation**: a thread never gets the lock because others always win. `parking_lot`'s locks are *eventually fair* to prevent it.
- **Priority inversion** and **convoys**: performance problems when many threads queue on one hot lock. Shard the data (one lock per bucket), or use `DashMap`.

---

## 12. parking_lot and DashMap

### parking_lot

`parking_lot` provides `Mutex`, `RwLock`, `Condvar`, `Once`, plus `ReentrantMutex`, with these differences from `std`:

- **No poisoning**: `lock()` returns the guard directly, no `Result`, no `unwrap()`.
- `RwLock` supports **upgradable** read locks and **downgrading**.
- Guards can be **mapped** to a part of the data (`MutexGuard::map`).
- **Eventual fairness**: a lock is handed over fairly from time to time, preventing starvation; `unlock_fair` forces it.
- `try_lock_for(duration)`: wait for a lock with a timeout.
- `ReentrantMutex`: the same thread may lock it several times.
- Optional deadlock detection (`deadlock_detection` feature).

Since Rust 1.62 the standard library's own locks are futex-based and fast, so speed alone is rarely the reason to switch today; the API features are.

```rust
// file: conc/src/bin/parking_lot_demo.rs
use parking_lot::{Mutex, MutexGuard, RwLock, RwLockUpgradableReadGuard, ReentrantMutex};
use std::cell::RefCell;
use std::thread;
use std::time::Duration;

struct Order {
    id: u64,
    items: Vec<&'static str>,
}

fn main() {
    // No poisoning, no unwrap
    let m = Mutex::new(Order { id: 1, items: vec!["keyboard"] });
    m.lock().items.push("mouse");

    // Map a guard to one field
    let items: parking_lot::MappedMutexGuard<'_, Vec<&str>> = MutexGuard::map(m.lock(), |o| &mut o.items);
    println!("items of the order: {:?}", *items);
    drop(items);

    // Timed locking
    let g = m.lock();
    let attempt = thread::scope(|s| s.spawn(|| m.try_lock_for(Duration::from_millis(30)).is_some()).join().unwrap());
    println!("got the lock within 30 ms while held elsewhere: {attempt}");
    drop(g);

    // Upgradable read: read, decide, then upgrade to a write lock without releasing
    let cache = RwLock::new(vec![1, 2, 3]);
    let r = cache.upgradable_read(); // other plain readers may still read meanwhile
    if !r.contains(&4) {
        let mut w = RwLockUpgradableReadGuard::upgrade(r);
        w.push(4);
    }
    println!("cache: {:?}", *cache.read());

    // A re-entrant mutex: the same thread may lock it again (it hands out & only).
    let log = ReentrantMutex::new(RefCell::new(Vec::new()));
    let outer = log.lock();
    outer.borrow_mut().push("outer");
    {
        let inner = log.lock(); // would deadlock with a normal Mutex
        inner.borrow_mut().push("inner");
    }
    println!("re-entrant log: {:?}, order id {}", outer.borrow(), m.lock().id);
}
```

```console
$ cd conc
$ cargo run -q --bin parking_lot_demo
items of the order: ["keyboard", "mouse"]
got the lock within 30 ms while held elsewhere: false
cache: [1, 2, 3, 4]
re-entrant log: ["outer", "inner"], order id 1
```

### DashMap: a concurrent hash map

`DashMap<K, V>` is a hash map split into many **shards**, each with its own `RwLock`. Its methods take `&self`, so you share it by reference or in an `Arc` without an outer lock, and threads working on different keys rarely contend.

```rust
// file: conc/src/bin/dashmap_demo.rs
use dashmap::DashMap;
use std::thread;

fn main() {
    let hits: DashMap<&str, u32> = DashMap::new();
    thread::scope(|s| {
        for _ in 0..8 {
            s.spawn(|| {
                for page in ["/orders", "/cart", "/orders", "/login"] {
                    *hits.entry(page).or_insert(0) += 1; // the entry guard locks one shard
                }
            });
        }
    });
    let mut all: Vec<(&str, u32)> = hits.iter().map(|e| (*e.key(), *e.value())).collect();
    all.sort();
    println!("{all:?}");

    // Guards returned by get/get_mut lock a shard: do not hold them while touching
    // the same map again in the same thread, or you can deadlock.
    if let Some(mut v) = hits.get_mut("/login") {
        *v += 100;
    } // guard dropped here
    println!("/login = {}", *hits.get("/login").unwrap());
    hits.retain(|_, v| *v > 8);
    println!("pages with more than 8 hits: {}", hits.len());
}
```

```console
$ cd conc
$ cargo run -q --bin dashmap_demo
[("/cart", 8), ("/login", 8), ("/orders", 16)]
/login = 108
pages with more than 8 hits: 2
```

| Shared map | When |
|---|---|
| `Mutex<HashMap>` | Simple, few threads, short operations |
| `RwLock<HashMap>` | Many reads, rare writes |
| `DashMap` | Many threads updating different keys |
| An actor owning a plain `HashMap` | Complex operations across several keys that must be atomic together |

---

## 13. Data parallelism with Rayon

**Rayon** turns sequential iterator chains into parallel ones. Change `iter()` to `par_iter()` (or `into_iter()` to `into_par_iter()`) and the work is split across a global pool of worker threads, one per CPU core. Rayon uses **work stealing**: idle threads steal pending pieces of work from busy ones, so uneven workloads balance themselves. Because the closures run on several threads, they must be `Send` and `Sync`, and the compiler checks it: a data race is still impossible.

```rust
// file: conc/src/bin/rayon_basics.rs
use rayon::prelude::*;
use std::time::Instant;

#[derive(Debug, Clone)]
struct Order {
    id: u64,
    customer: String,
    cents: u64,
}

fn is_prime(n: u64) -> bool {
    n >= 2 && (2..).take_while(|d| d * d <= n).all(|d| n % d != 0)
}

fn main() {
    // Same chain, sequential vs parallel
    let t = Instant::now();
    let seq = (1..3_000_000u64).filter(|&n| is_prime(n)).count();
    let seq_time = t.elapsed();
    let t = Instant::now();
    let par = (1..3_000_000u64).into_par_iter().filter(|&n| is_prime(n)).count();
    let par_time = t.elapsed();
    println!("{seq} primes sequentially, {par} in parallel; speed-up {:.1}x", seq_time.as_secs_f64() / par_time.as_secs_f64());

    // Parallel map over a slice, results keep their order
    let orders: Vec<Order> = (1..=8)
        .map(|i| Order { id: i, customer: format!("c{}", i % 3), cents: i * 1250 })
        .collect();
    let labels: Vec<String> = orders.par_iter().map(|o| format!("#{}:{}", o.id, o.cents)).collect();
    println!("{labels:?}");

    // Reductions: sum, max_by_key, reduce
    let total: u64 = orders.par_iter().map(|o| o.cents).sum();
    let biggest = orders.par_iter().max_by_key(|o| o.cents).unwrap();
    println!("total {total} cents, biggest order #{}", biggest.id);

    // fold + reduce: per-thread partial results, then merged (no shared lock)
    use std::collections::HashMap;
    let per_customer: HashMap<String, u64> = orders
        .par_iter()
        .fold(HashMap::new, |mut acc: HashMap<String, u64>, o| {
            *acc.entry(o.customer.clone()).or_default() += o.cents;
            acc
        })
        .reduce(HashMap::new, |mut a, b| {
            for (k, v) in b {
                *a.entry(k).or_default() += v;
            }
            a
        });
    let mut pc: Vec<_> = per_customer.into_iter().collect();
    pc.sort();
    println!("per customer: {pc:?}");

    // In-place parallel mutation and sorting
    let mut prices: Vec<u64> = (0..1_000_000).map(|i| (i * 7919) % 100_000).collect();
    prices.par_iter_mut().for_each(|p| *p = *p * 122 / 100);
    prices.par_sort_unstable();
    println!("min {} max {}", prices[0], prices[prices.len() - 1]);

    // Chunks: one task per chunk of a slice
    let sums: Vec<u64> = prices.par_chunks(250_000).map(|c| c.iter().sum()).collect();
    println!("{} chunk sums", sums.len());
}
```

```console
$ cd conc
$ cargo run -q --release --bin rayon_basics
216816 primes sequentially, 216816 in parallel; speed-up <any>x
["#1:1250", "#2:2500", "#3:3750", "#4:5000", "#5:6250", "#6:7500", "#7:8750", "#8:10000"]
total 45000 cents, biggest order #8
per customer: [("c0", 11250), ("c1", 15000), ("c2", 18750)]
min 0 max 121998
4 chunk sums
```

The speed-up varies with the machine and its load (12 logical cores here, 6 physical).

### `rayon::join` and `rayon::scope`

`rayon::join(a, b)` runs two closures, potentially in parallel, and returns both results. It is the primitive under parallel iterators, and the natural way to parallelize **divide-and-conquer** algorithms. It is cheap: if no thread is idle, `b` simply runs after `a` on the same thread.

```rust
// file: conc/src/bin/rayon_join.rs
fn quicksort<T: PartialOrd + Send>(v: &mut [T]) {
    if v.len() <= 1 {
        return;
    }
    let mid = partition(v);
    let (left, right) = v.split_at_mut(mid);
    // The two halves are disjoint &mut slices: safe to sort in parallel.
    rayon::join(|| quicksort(left), || quicksort(&mut right[1..]));
}

fn partition<T: PartialOrd>(v: &mut [T]) -> usize {
    let pivot = v.len() - 1;
    let mut store = 0;
    for i in 0..pivot {
        if v[i] <= v[pivot] {
            v.swap(i, store);
            store += 1;
        }
    }
    v.swap(store, pivot);
    store
}

fn fib(n: u32) -> u64 {
    if n < 20 {
        return (1..=n).fold((0u64, 1u64), |(a, b), _| (b, a + b)).0; // small: no more splitting
    }
    let (a, b) = rayon::join(|| fib(n - 1), || fib(n - 2));
    a + b
}

fn main() {
    let mut v: Vec<u32> = (0..200_000).map(|i| (i * 2_654_435_761u32) >> 7).collect();
    quicksort(&mut v);
    println!("sorted: {}", v.windows(2).all(|w| w[0] <= w[1]));
    println!("fib(32) = {}", fib(32));

    // scope: spawn a dynamic number of tasks that borrow local data
    let words = ["alpha", "beta", "gamma", "delta"];
    let mut lengths = vec![0; words.len()];
    rayon::scope(|s| {
        for (slot, word) in lengths.iter_mut().zip(words) {
            s.spawn(move |_| *slot = word.len());
        }
    });
    println!("lengths: {lengths:?}");
}
```

```console
$ cd conc
$ cargo run -q --release --bin rayon_join
sorted: true
fib(32) = 2178309
lengths: [5, 4, 5, 5]
```

### Thread pools

The global pool has one thread per logical CPU; the `RAYON_NUM_THREADS` environment variable changes that. For control (several pools, named threads, limiting a library's parallelism), build a pool and run work inside it with `install`:

```rust
// file: conc/src/bin/rayon_pool.rs
use rayon::prelude::*;
use rayon::ThreadPoolBuilder;
use std::collections::BTreeSet;
use std::sync::Mutex;

fn main() {
    println!("global pool threads: {}", rayon::current_num_threads());

    let pool = ThreadPoolBuilder::new()
        .num_threads(3)
        .thread_name(|i| format!("report-worker-{i}"))
        .build()
        .unwrap();

    let names = Mutex::new(BTreeSet::new());
    let sum: u64 = pool.install(|| {
        // Everything inside `install` (including nested par_iter) uses this pool.
        println!("threads inside install: {}", rayon::current_num_threads());
        (0..10_000u64)
            .into_par_iter()
            .map(|x| {
                names.lock().unwrap().insert(std::thread::current().name().unwrap().to_owned());
                x
            })
            .sum()
    });
    println!("sum = {sum}");
    println!("worker names seen: at most 3, all from the pool: {}", {
        let n = names.lock().unwrap();
        n.len() <= 3 && n.iter().all(|s| s.starts_with("report-worker-"))
    });

    // spawn: fire-and-forget into the pool; use a channel to get results back
    let (tx, rx) = std::sync::mpsc::channel();
    for i in 0..3 {
        let tx = tx.clone();
        pool.spawn(move || tx.send(i * i).unwrap());
    }
    drop(tx);
    let mut squares: Vec<i32> = rx.iter().collect();
    squares.sort();
    println!("squares: {squares:?}");
}
```

```console
$ cd conc
$ cargo run -q --bin rayon_pool
global pool threads: 12
threads inside install: 3
sum = 49995000
worker names seen: at most 3, all from the pool: true
squares: [0, 1, 4]
$ RAYON_NUM_THREADS=2 cargo run -q --bin rayon_pool
global pool threads: 2
threads inside install: 3
sum = 49995000
worker names seen: at most 3, all from the pool: true
squares: [0, 1, 4]
```

Rayon advice:

- It pays off when each item does real work (microseconds or more) or the collection is large. For 100 additions, the overhead dominates; measure.
- Do not block inside Rayon tasks (no I/O, no `sleep`, no `lock()` held long): a blocked worker cannot steal work, and the pool has a fixed size.
- Do not call Rayon from async code directly: use `tokio::task::spawn_blocking` or send the result back through a `oneshot` channel ([section 24](#24-blocking-and-cpu-heavy-work-in-async-code)).
- Parallel iterators keep the **order** of `collect`ed results; side effects in `for_each` happen in any order.

---

## 14. Async: the model

A thread that waits for the network does nothing useful, yet it costs a stack and a kernel scheduling entity. **Async** lets one thread juggle many waiting operations: each operation is a value (a **future**) that can be *polled*; if it cannot make progress yet, it returns "pending" and the thread does other work until someone signals that progress is possible.

The pieces:

| Piece | What it is | Where it comes from |
|---|---|---|
| `Future` trait | "A value that will be ready later": one method, `poll` | `std::future` |
| `async fn` / `async { }` | Syntax that makes the compiler write a `Future` for you | The language |
| `.await` | "Poll this future; if it is pending, suspend *me* and return pending to my caller" | The language |
| `Waker` | A handle that a future stores so that it can say "poll me again" | `std::task` |
| **Executor** | Calls `poll` on top-level futures (tasks), and again when they are woken | A crate: Tokio, smol, `futures::executor`, embassy |
| **Reactor** | Talks to the OS (epoll, kqueue, IOCP, io_uring) and wakes the futures whose I/O is ready; also timers | Part of the runtime crate |

The standard library has the trait and the syntax, but **no executor and no reactor**. That is deliberate: embedded systems, browsers (WebAssembly) and servers need very different runtimes.

### Futures are lazy

Calling an `async fn` does not run its body. It returns a future; nothing happens until something polls it (with `.await` inside another async function, or with an executor at the top). The compiler warns when a future is created and dropped unused:

```rust
// file: conc/src/bin/lazy.rs
use futures::executor::block_on;

async fn charge(order_id: u64) -> u64 {
    println!("  charging order {order_id}");
    order_id * 100
}

async fn checkout() -> u64 {
    let fut = charge(1); // nothing printed yet: `fut` is just a value
    println!("  future created, not yet awaited");
    let a = fut.await; // now the body runs
    let b = charge(2).await;
    a + b
}

fn main() {
    charge(99); // created and dropped: never runs (and the compiler warns)
    println!("calling checkout()");
    let fut = checkout();
    println!("running it with block_on");
    let total = block_on(fut); // a minimal executor from the `futures` crate
    println!("total = {total}");
}
```

```console
$ cd conc
$ cargo run -q --bin lazy
warning: unused implementer of `futures::Future` that must be used
  --> src/bin/lazy.rs:18:5
   |
18 |     charge(99); // created and dropped: never runs (and the compiler warns)
   |     ^^^^^^^^^^
   |
   = note: futures do nothing unless you `.await` or poll them
   = note: `#[warn(unused_must_use)]` (part of `#[warn(unused)]`) on by default

calling checkout()
running it with block_on
  future created, not yet awaited
  charging order 1
  charging order 2
total = 300
```

This is different from JavaScript promises and C# tasks, which start running as soon as they are created. In Rust, a future that nobody polls never runs, and a future that is dropped half-way simply stops ([section 21](#21-cancellation-and-cancellation-safety)).

### Concurrency without threads

Because futures are values, one task can drive several of them at once. `futures::join!` polls all its futures in turn until all are done; while one waits, the others progress. The program below runs on **one** thread:

```rust
// file: conc/src/bin/join_one_thread.rs
use futures::executor::block_on;
use futures::future::join3;
use std::time::{Duration, Instant};

/// An async sleep that does not block the thread: a tiny timer future (see section 15).
async fn wait(ms: u64) {
    futures_timer_sleep(Duration::from_millis(ms)).await
}

async fn fetch(name: &str, ms: u64) -> String {
    wait(ms).await;
    format!("{name} after {ms} ms")
}

fn main() {
    let start = Instant::now();
    let (a, b, c) = block_on(join3(fetch("stock", 100), fetch("price", 150), fetch("user", 120)));
    let elapsed = start.elapsed().as_millis();
    println!("{a}; {b}; {c}");
    println!("total about 150 ms, not 370 ms: {}", (150..300).contains(&elapsed));
}

// --- a minimal thread-backed timer future, explained in section 15 ---
use std::future::Future;
use std::pin::Pin;
use std::sync::{Arc, Mutex};
use std::task::{Context, Poll, Waker};

struct Sleep {
    state: Arc<Mutex<(bool, Option<Waker>)>>,
}

fn futures_timer_sleep(d: Duration) -> Sleep {
    let state = Arc::new(Mutex::new((false, None::<Waker>)));
    let s2 = Arc::clone(&state);
    std::thread::spawn(move || {
        std::thread::sleep(d);
        let mut st = s2.lock().unwrap();
        st.0 = true;
        if let Some(w) = st.1.take() {
            w.wake();
        }
    });
    Sleep { state }
}

impl Future for Sleep {
    type Output = ();
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        let mut st = self.state.lock().unwrap();
        if st.0 {
            Poll::Ready(())
        } else {
            st.1 = Some(cx.waker().clone());
            Poll::Pending
        }
    }
}
```

```console
$ cd conc
$ cargo run -q --bin join_one_thread
stock after 100 ms; price after 150 ms; user after 120 ms
total about 150 ms, not 370 ms: true
```

(Here each timer still uses a helper thread, to stay dependency-free. Real runtimes keep all timers in one data structure, and wait for all I/O with one system call such as `epoll_wait`.)

### Which runtime?

| Runtime | Use |
|---|---|
| **Tokio** | The default for servers and network clients; the largest ecosystem (Axum, Tonic, Hyper, SQLx, reqwest) |
| `smol` / `async-executor` | Small, modular runtime |
| `futures::executor` | `block_on` and a simple thread pool; good for tests and tools |
| **embassy** | Embedded microcontrollers, no heap ([guide 07](07-performance-and-low-level.md)) |
| `wasm-bindgen-futures` | The browser's event loop in WebAssembly |

Libraries should depend only on `std::future` and the `futures` traits where possible, so they work with any runtime. In practice most networking libraries are tied to Tokio.

---

## 15. Futures by hand: poll, Context and Waker

The whole of async Rust rests on this trait:

```rust
pub trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}

pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

The contract:

1. The executor calls `poll`. The future does as much work as it can **without blocking**.
2. If it finished, it returns `Poll::Ready(value)`. It must not be polled again afterwards.
3. If it must wait, it returns `Poll::Pending`, but **first** it arranges for `cx.waker()` to be woken when progress is possible (it stores a clone of the waker where the event source will find it).
4. When the event happens, the event source calls `waker.wake()`. The executor then polls the future again.

If a future returns `Pending` without arranging a wake-up, it is never polled again: the task hangs silently. That is the most common bug in hand-written futures.

`self: Pin<&mut Self>` means the future is *pinned*: it will not move in memory between polls. [Section 18](#18-pin-and-unpin-in-depth) explains why; for futures that are `Unpin` (most hand-written ones), `Pin<&mut Self>` behaves like `&mut Self`.

### Watching the protocol

This program polls futures by hand with a waker that logs when it is called, so you can see each step:

```rust
// file: conc/src/bin/poll_by_hand.rs
use std::future::Future;
use std::pin::{Pin, pin};
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::task::{Context, Poll, Wake, Waker};

/// Ready after being polled `remaining + 1` times; wakes itself each time.
struct Countdown {
    remaining: u32,
}

impl Future for Countdown {
    type Output = &'static str;
    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<&'static str> {
        if self.remaining == 0 {
            Poll::Ready("liftoff")
        } else {
            self.remaining -= 1;
            cx.waker().wake_by_ref(); // "I can make progress right away: poll me again"
            Poll::Pending
        }
    }
}

/// A waker that only counts how often it was woken.
struct CountingWaker(AtomicUsize);
impl Wake for CountingWaker {
    fn wake(self: Arc<Self>) {
        self.wake_by_ref();
    }
    fn wake_by_ref(self: &Arc<Self>) {
        self.0.fetch_add(1, Ordering::SeqCst);
    }
}

fn main() {
    let counter = Arc::new(CountingWaker(AtomicUsize::new(0)));
    let waker = Waker::from(Arc::clone(&counter)); // any Arc<impl Wake> becomes a Waker
    let mut cx = Context::from_waker(&waker);

    let mut fut = pin!(Countdown { remaining: 2 }); // pin on the stack
    for round in 1.. {
        let result = fut.as_mut().poll(&mut cx);
        println!("poll #{round}: {result:?} (wakes so far: {})", counter.0.load(Ordering::SeqCst));
        if result.is_ready() {
            break;
        }
    }

    // An async block is a future too: polling it runs it up to its first pending point.
    let mut block = pin!(async {
        println!("  async block: started");
        let msg = Countdown { remaining: 1 }.await; // pending once, then ready
        println!("  async block: countdown said {msg}");
        42
    });
    println!("first poll:  {:?}", block.as_mut().poll(&mut cx));
    println!("second poll: {:?}", block.as_mut().poll(&mut cx));

    // Waker::noop(): a waker that does nothing, handy for tests of futures that are ready at once
    let mut noop_cx = Context::from_waker(Waker::noop());
    println!("ready future: {:?}", pin!(std::future::ready(7)).poll(&mut noop_cx));
}
```

```console
$ cd conc
$ cargo run -q --bin poll_by_hand
poll #1: Pending (wakes so far: 1)
poll #2: Pending (wakes so far: 2)
poll #3: Ready("liftoff") (wakes so far: 2)
  async block: started
first poll:  Pending
  async block: countdown said liftoff
second poll: Ready(42)
ready future: Ready(7)
```

Notice how `.await` works: the async block polled `Countdown`, got `Pending`, and itself returned `Pending` to *its* caller. Pending-ness propagates up to the executor; readiness propagates down through the next `poll`.

### A timer future driven by another thread

A realistic leaf future: the event source is a background thread (standing in for the OS). The future and the thread share a state; the waker is stored in it on each poll. Storing the **latest** waker matters, because a future can move to another task or executor between polls, and the waker then changes.

```rust
// file: conc/src/bin/timer_future.rs
use futures::executor::block_on;
use std::future::Future;
use std::pin::Pin;
use std::sync::{Arc, Mutex};
use std::task::{Context, Poll, Waker};
use std::thread;
use std::time::{Duration, Instant};

#[derive(Default)]
struct Shared {
    completed: bool,
    waker: Option<Waker>,
}

pub struct TimerFuture {
    shared: Arc<Mutex<Shared>>,
}

impl TimerFuture {
    pub fn new(duration: Duration) -> Self {
        let shared = Arc::new(Mutex::new(Shared::default()));
        let thread_shared = Arc::clone(&shared);
        thread::spawn(move || {
            thread::sleep(duration);
            let mut s = thread_shared.lock().unwrap();
            s.completed = true;
            if let Some(waker) = s.waker.take() {
                waker.wake(); // tell the executor to poll us again
            }
        });
        TimerFuture { shared }
    }
}

impl Future for TimerFuture {
    type Output = ();
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        let mut s = self.shared.lock().unwrap();
        if s.completed {
            Poll::Ready(())
        } else {
            // Store (or replace) the waker, so the thread wakes the *current* task.
            // `will_wake` avoids a clone when the waker did not change.
            match &s.waker {
                Some(w) if w.will_wake(cx.waker()) => {}
                _ => s.waker = Some(cx.waker().clone()),
            }
            Poll::Pending
        }
    }
}

fn main() {
    let start = Instant::now();
    block_on(async {
        println!("waiting 100 ms...");
        TimerFuture::new(Duration::from_millis(100)).await;
        println!("timer fired after at least 100 ms: {}", start.elapsed() >= Duration::from_millis(100));
    });
}
```

```console
$ cd conc
$ cargo run -q --bin timer_future
waiting 100 ms...
timer fired after at least 100 ms: true
```

### A combinator by hand: `Select`

Combinators are futures that own other futures. This `Select` polls two futures and finishes with whichever is ready first, dropping (cancelling) the other: a tiny version of `select!`. The `F1: Unpin` bound lets it poll the inner futures through `Pin::new(&mut self.a)`; without it, we would need *pin projection* ([section 18](#18-pin-and-unpin-in-depth)).

```rust
// file: conc/src/bin/select_by_hand.rs
use futures::executor::block_on;
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};
use std::time::Duration;

mod timer {
    include!("timer_future.rs.inc");
}
use timer::TimerFuture;

pub enum Either<A, B> {
    Left(A),
    Right(B),
}

pub struct Select<F1, F2> {
    a: Option<F1>,
    b: Option<F2>,
}

pub fn select<F1: Future + Unpin, F2: Future + Unpin>(a: F1, b: F2) -> Select<F1, F2> {
    Select { a: Some(a), b: Some(b) }
}

impl<F1: Future + Unpin, F2: Future + Unpin> Future for Select<F1, F2> {
    type Output = Either<F1::Output, F2::Output>;
    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        // Poll `a`; both inner futures register the same waker, so whichever
        // becomes ready first wakes this whole Select.
        if let Some(a) = self.a.as_mut() {
            if let Poll::Ready(v) = Pin::new(a).poll(cx) {
                self.b = None; // drop the loser: that is cancellation
                return Poll::Ready(Either::Left(v));
            }
        }
        if let Some(b) = self.b.as_mut() {
            if let Poll::Ready(v) = Pin::new(b).poll(cx) {
                self.a = None;
                return Poll::Ready(Either::Right(v));
            }
        }
        Poll::Pending
    }
}

fn main() {
    let fast = TimerFuture::new(Duration::from_millis(30));
    let slow = TimerFuture::new(Duration::from_millis(300));
    match block_on(select(slow, fast)) {
        Either::Left(()) => println!("slow won"),
        Either::Right(()) => println!("fast won; the slow timer future was dropped"),
    }

    // Boxed, pinned async blocks are Unpin, so they work with this Select too.
    let work = Box::pin(async {
        TimerFuture::new(Duration::from_millis(500)).await;
        "work finished"
    });
    let timeout = Box::pin(TimerFuture::new(Duration::from_millis(50)));
    match block_on(select(work, timeout)) {
        Either::Left(v) => println!("{v}"),
        Either::Right(()) => println!("timed out: the work future was cancelled"),
    }
}
```

The `TimerFuture` from the previous example is reused here through `include!`, with its `main` removed:

```rust
// file: conc/src/bin/timer_future.rs.inc
use std::future::Future;
use std::pin::Pin;
use std::sync::{Arc, Mutex};
use std::task::{Context, Poll, Waker};
use std::thread;
use std::time::Duration;

#[derive(Default)]
struct Shared {
    completed: bool,
    waker: Option<Waker>,
}

pub struct TimerFuture {
    shared: Arc<Mutex<Shared>>,
}

impl TimerFuture {
    pub fn new(duration: Duration) -> Self {
        let shared = Arc::new(Mutex::new(Shared::default()));
        let thread_shared = Arc::clone(&shared);
        thread::spawn(move || {
            thread::sleep(duration);
            let mut s = thread_shared.lock().unwrap();
            s.completed = true;
            if let Some(waker) = s.waker.take() {
                waker.wake();
            }
        });
        TimerFuture { shared }
    }
}

impl Future for TimerFuture {
    type Output = ();
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        let mut s = self.shared.lock().unwrap();
        if s.completed {
            Poll::Ready(())
        } else {
            s.waker = Some(cx.waker().clone());
            Poll::Pending
        }
    }
}
```

```console
$ cd conc
$ cargo run -q --bin select_by_hand
fast won; the slow timer future was dropped
timed out: the work future was cancelled
```

---

## 16. A tiny executor written by hand

An executor needs three things: a **queue** of tasks ready to be polled, a **task** type that owns a future, and a **waker** that puts its task back into the queue. The executor below has a `spawn` function and runs until all tasks have finished. It is about 60 lines, and it really works with any future, including `async` blocks that spawn more tasks.

```rust
// file: conc/src/bin/mini_executor.rs
use std::future::Future;
use std::pin::Pin;
use std::sync::mpsc::{Receiver, SyncSender, sync_channel};
use std::sync::{Arc, Mutex};
use std::task::{Context, Poll, Wake, Waker};
use std::time::Duration;

mod timer {
    include!("timer_future.rs.inc");
}
use timer::TimerFuture;

type BoxFuture = Pin<Box<dyn Future<Output = ()> + Send + 'static>>;

/// A task: a future plus a way to re-schedule itself.
struct Task {
    name: String,
    // Mutex: the waker (and thus this task) may be used from other threads.
    // Option: None once the future has completed.
    future: Mutex<Option<BoxFuture>>,
    queue: SyncSender<Arc<Task>>,
}

impl Wake for Task {
    fn wake(self: Arc<Self>) {
        // Being woken = being put back into the ready queue.
        let queue = self.queue.clone();
        queue.send(self).expect("executor stopped");
    }
}

#[derive(Clone)]
struct Spawner {
    queue: SyncSender<Arc<Task>>,
}

impl Spawner {
    fn spawn(&self, name: &str, fut: impl Future<Output = ()> + Send + 'static) {
        let task = Arc::new(Task {
            name: name.to_owned(),
            future: Mutex::new(Some(Box::pin(fut))),
            queue: self.queue.clone(),
        });
        self.queue.send(task).expect("queue full");
    }
}

struct Executor {
    ready: Receiver<Arc<Task>>,
}

fn new_executor() -> (Executor, Spawner) {
    let (queue, ready) = sync_channel(1000);
    (Executor { ready }, Spawner { queue })
}

impl Executor {
    /// Polls ready tasks until every Spawner (and every task holding one) is gone.
    fn run(&self) {
        let mut polls = 0;
        while let Ok(task) = self.ready.recv() {
            let mut slot = task.future.lock().unwrap();
            if let Some(mut fut) = slot.take() {
                let waker = Waker::from(Arc::clone(&task));
                let mut cx = Context::from_waker(&waker);
                polls += 1;
                match fut.as_mut().poll(&mut cx) {
                    Poll::Pending => *slot = Some(fut), // keep it until woken again
                    Poll::Ready(()) => println!("[executor] task '{}' finished", task.name),
                }
            }
        }
        println!("[executor] no more tasks, {polls} polls in total");
    }
}

fn main() {
    let (executor, spawner) = new_executor();

    let inner = spawner.clone();
    spawner.spawn("parent", async move {
        println!("parent: spawning two children");
        inner.spawn("child-200ms", async {
            TimerFuture::new(Duration::from_millis(200)).await;
            println!("child-200ms: done waiting");
        });
        inner.spawn("child-100ms", async {
            TimerFuture::new(Duration::from_millis(100)).await;
            println!("child-100ms: done waiting");
        });
        TimerFuture::new(Duration::from_millis(50)).await;
        println!("parent: my own timer fired");
    });
    drop(spawner); // tasks still hold Spawner/Task queues; run ends when all are dropped

    executor.run(); // a single thread drives all three tasks
}
```

```console
$ cd conc
$ cargo run -q --bin mini_executor
parent: spawning two children
parent: my own timer fired
[executor] task 'parent' finished
child-100ms: done waiting
[executor] task 'child-100ms' finished
child-200ms: done waiting
[executor] task 'child-200ms' finished
[executor] no more tasks, 6 polls in total
```

How it maps to a real runtime like Tokio:

| Our executor | Tokio |
|---|---|
| `sync_channel` of `Arc<Task>` | A local run queue per worker thread plus a global queue, with work stealing |
| `Mutex<Option<BoxFuture>>` | A task cell with an atomic state machine (idle, scheduled, running, complete, cancelled) |
| `Wake for Task` re-sends the task | The same idea, with reference-counted task headers and no allocation per wake |
| One thread for each `TimerFuture` | One timer wheel per runtime |
| Nothing for I/O | A reactor around `epoll`/`kqueue`/IOCP; sockets register their wakers there |
| Loops until no task is left | `block_on` runs until the *main* future completes; other tasks are dropped then |

### `block_on` with thread parking

The simplest executor of all runs one future to completion on the current thread. Its waker unparks the thread:

```rust
// file: conc/src/bin/block_on.rs
use std::future::Future;
use std::pin::pin;
use std::sync::Arc;
use std::task::{Context, Poll, Wake, Waker};
use std::thread::{self, Thread};
use std::time::Duration;

mod timer {
    include!("timer_future.rs.inc");
}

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
    let mut polls = 0;
    loop {
        polls += 1;
        if let Poll::Ready(v) = fut.as_mut().poll(&mut cx) {
            println!("(finished after {polls} polls)");
            return v;
        }
        thread::park(); // sleep until wake() unparks us (or a spurious wake-up: we just poll again)
    }
}

async fn double(x: u32) -> u32 {
    timer::TimerFuture::new(Duration::from_millis(20)).await;
    x * 2
}

fn main() {
    let answer = block_on(async {
        let a = double(10).await;
        let b = double(a).await;
        a + b + 2
    });
    println!("answer = {answer}");
}
```

```console
$ cd conc
$ cargo run -q --bin block_on
(finished after 3 polls)
answer = 62
```

Three polls: the first runs until the first timer is pending, the second until the second timer is pending, the third to the end. Between them, the thread sleeps without using CPU.

---

## 17. How async/await is compiled

The compiler turns every `async fn` and `async` block into an anonymous type that implements `Future`: a **state machine**, usually an enum with one variant per `.await` point. Each variant stores the local variables that are still needed after that point, plus the future being awaited. `poll` is a `match` on the current state.

Here is an `async fn` and, below it, roughly what the compiler generates, written by hand:

```rust
// file: conc/src/bin/desugar.rs
use futures::executor::block_on;
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

/// A leaf future: pending once, then ready with a value (stands in for real I/O).
struct Fetch {
    value: u64,
    polled: bool,
}
impl Future for Fetch {
    type Output = u64;
    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<u64> {
        if self.polled {
            Poll::Ready(self.value)
        } else {
            self.polled = true;
            cx.waker().wake_by_ref();
            Poll::Pending
        }
    }
}
fn fetch_price(id: u64) -> Fetch {
    Fetch { value: id * 100, polled: false }
}

// ---------- What we write ----------
async fn order_total(id: u64, qty: u64) -> u64 {
    let label = format!("order {id}"); // lives across the first await
    let price = fetch_price(id).await;
    let shipping = fetch_price(1).await;
    println!("{label}: {qty} x {price} + {shipping}");
    qty * price + shipping
}

// ---------- Roughly what the compiler generates ----------
enum OrderTotal {
    Start { id: u64, qty: u64 },
    WaitingPrice { qty: u64, label: String, fut: Fetch },
    WaitingShipping { qty: u64, label: String, price: u64, fut: Fetch },
    Done,
}

impl Future for OrderTotal {
    type Output = u64;
    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<u64> {
        // `Fetch` is Unpin, so we may use the Pin like a &mut (the compiler's version
        // does not need that, because it uses unsafe pin projection internally).
        let this = &mut *self;
        loop {
            match std::mem::replace(this, OrderTotal::Done) {
                OrderTotal::Start { id, qty } => {
                    let label = format!("order {id}");
                    *this = OrderTotal::WaitingPrice { qty, label, fut: fetch_price(id) };
                }
                OrderTotal::WaitingPrice { qty, label, mut fut } => match Pin::new(&mut fut).poll(cx) {
                    Poll::Ready(price) => {
                        *this = OrderTotal::WaitingShipping { qty, label, price, fut: fetch_price(1) }
                    }
                    Poll::Pending => {
                        *this = OrderTotal::WaitingPrice { qty, label, fut };
                        return Poll::Pending; // this is what `.await` does when the inner future is pending
                    }
                },
                OrderTotal::WaitingShipping { qty, label, price, mut fut } => match Pin::new(&mut fut).poll(cx) {
                    Poll::Ready(shipping) => {
                        println!("{label}: {qty} x {price} + {shipping}");
                        return Poll::Ready(qty * price + shipping); // stays Done
                    }
                    Poll::Pending => {
                        *this = OrderTotal::WaitingShipping { qty, label, price, fut };
                        return Poll::Pending;
                    }
                },
                OrderTotal::Done => panic!("polled after completion"),
            }
        }
    }
}

fn main() {
    println!("async fn:    {}", block_on(order_total(7, 3)));
    println!("by hand:     {}", block_on(OrderTotal::Start { id: 7, qty: 3 }));
    println!("size of the compiler's future: {} bytes", size_of_val(&order_total(7, 3)));
    println!("size of our hand-written one:  {} bytes", size_of::<OrderTotal>());
}
```

```console
$ cd conc
$ cargo run -q --bin desugar
order 7: 3 x 700 + 100
async fn:    2200
order 7: 3 x 700 + 100
by hand:     2200
size of the compiler's future: 88 bytes
size of our hand-written one:  56 bytes
```

The two sizes differ: the compiler's layout is correct but not always the smallest possible (it keeps some values of earlier states in separate slots). Future layout keeps improving between compiler releases, so measure with `size_of_val` rather than guessing.

Consequences worth knowing:

- **No allocation**: an `async fn` call is a plain value whose size is known at compile time. Futures can live on the stack, in a struct, or in a `Box`.
- **Size**: the future is as large as its largest state. Locals that live across an `.await` are stored in the future, so a 4 KiB buffer held across an `.await` makes the future at least 4 KiB larger. Large futures are expensive to move; `Box::pin` the big ones.
- **`.await` is a loop**: conceptually `loop { match fut.poll(cx) { Ready(v) => break v, Pending => yield Pending } }`.
- **Recursion needs a box**: a recursive `async fn` would contain itself, giving an infinitely large type.

```rust
// file: conc/src/bin/future_sizes.rs
async fn tiny() -> u8 {
    1
}

async fn holds_buffer() -> usize {
    let buf = [0u8; 4096]; // lives across the await: stored inside the future
    tiny().await;
    buf.len()
}

async fn drops_buffer_first() -> usize {
    let n = {
        let buf = [0u8; 4096];
        buf.len()
    }; // buf is gone before the await: not stored
    tiny().await;
    n
}

// Recursion: box the recursive call.
async fn countdown(n: u32) -> u32 {
    if n == 0 { 0 } else { n + Box::pin(countdown(n - 1)).await }
}

fn main() {
    println!("tiny:               {} bytes", size_of_val(&tiny()));
    println!("holds_buffer:       {} bytes", size_of_val(&holds_buffer()));
    println!("drops_buffer_first: {} bytes", size_of_val(&drops_buffer_first()));
    println!("countdown(10) = {}", futures::executor::block_on(countdown(10)));
}
```

```console
$ cd conc
$ cargo run -q --bin future_sizes
tiny:               1 bytes
holds_buffer:       4098 bytes
drops_buffer_first: 16 bytes
countdown(10) = 55
```

Without the `Box::pin`, the compiler stops with an error that explains the cycle:

```rust
// file: conc/errors/async_recursion.rs
// ❌ does not compile
async fn countdown(n: u32) -> u32 {
    if n == 0 { 0 } else { n + countdown(n - 1).await }
}

fn main() {
    let _ = countdown(3);
}
```

```console
$ cd conc/errors
$ rustc --edition 2024 async_recursion.rs
error[E0733]: recursion in an async fn requires boxing
 --> async_recursion.rs:3:1
  |
3 | async fn countdown(n: u32) -> u32 {
  | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
4 |     if n == 0 { 0 } else { n + countdown(n - 1).await }
  |                                ---------------------- recursive call here
  |
  = note: a recursive `async fn` call must introduce indirection such as `Box::pin` to avoid an infinitely sized future

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0733`.
```

---

## 18. Pin and Unpin in depth

### The problem: self-referential values

Moving a value in Rust is a plain `memcpy` to a new address. That is always fine, *unless the value contains a pointer to itself*: after the move the pointer still points to the old address.

The futures generated for `async` code are exactly such values. In

```rust
async fn example() {
    let data = [1u8, 2, 3];
    let slice = &data[..];      // a reference into the future's own storage
    some_io().await;            // the future is suspended here, holding both
    println!("{slice:?}");
}
```

`data` and `slice` are both fields of the generated state machine, and `slice` points into the same struct. If the future were moved after the first poll, `slice` would dangle. Rust's answer is `Pin`.

Here is the problem made visible. We build a self-referential struct, move it, and print where its internal pointer points (without dereferencing it, which would be undefined behavior):

```rust
// file: conc/src/bin/selfref_move.rs
struct SelfRef {
    data: [u8; 4],
    ptr: *const [u8; 4], // meant to point at `self.data`
}

impl SelfRef {
    fn new() -> Self {
        SelfRef { data: [1, 2, 3, 4], ptr: std::ptr::null() }
    }
    fn init(&mut self) {
        self.ptr = &self.data;
    }
    fn points_to_itself(&self) -> bool {
        std::ptr::eq(self.ptr, &self.data)
    }
}

fn main() {
    let mut a = SelfRef::new();
    a.init();
    println!("before the move: points to itself = {}", a.points_to_itself());

    let b = a; // move: the bytes are copied to a new place, `ptr` is copied unchanged
    println!("after the move:  points to itself = {}", b.points_to_itself());

    let boxed = Box::new(b); // moving into a box moves it again
    println!("after boxing:    points to itself = {}", boxed.points_to_itself());
}
```

```console
$ cd conc
$ cargo run -q --bin selfref_move
before the move: points to itself = true
after the move:  points to itself = false
after boxing:    points to itself = false
```

Both copies still point at the original `a.data`. Reading through `ptr` now would be undefined behavior (in the boxed copy it points to a stack slot that may be reused for anything).

### The solution: `Pin<P>`

`Pin<P>` wraps a pointer `P` (such as `&mut T`, `Box<T>`, `Rc<T>`) and promises: **the `T` it points to will never be moved again** (until it is dropped), unless `T: Unpin`.

It does so by *not giving out `&mut T`*. You can only get a `&mut T` from a `Pin<&mut T>` with `Pin::get_mut`, which requires `T: Unpin`, or with the `unsafe` `get_unchecked_mut`, where you promise not to move out of it. Without `&mut T`, safe code cannot call `mem::swap`, `mem::replace` or `mem::take` on the value, which are the ways to move out of a reference.

| Concept | Meaning |
|---|---|
| `Unpin` | An auto trait meaning "moving this value is always fine, even if pinned". Almost every type is `Unpin`: integers, `String`, `Vec`, `Box<T>` (the box moves, not its contents), most hand-written futures |
| `!Unpin` | Types that may be self-referential: futures from `async fn` and `async { }`, and types containing `PhantomPinned` |
| `Pin<&mut T>` for `T: Unpin` | Behaves exactly like `&mut T` (`Pin::new`, `get_mut`, `DerefMut` all work) |
| `Pin<&mut T>` for `T: !Unpin` | Only shared access and the methods that take `self: Pin<&mut Self>` |
| `Box::pin(v)` | Moves `v` to the heap and pins it there: `Pin<Box<T>>`. Easy, costs an allocation |
| `std::pin::pin!(v)` | Pins `v` on the stack: `Pin<&mut T>`, no allocation, cannot be returned from the function |
| `pinned.as_mut()` | Reborrow `Pin<&mut T>` from `&mut Pin<P>`; needed to call `poll` several times |
| `pinned.set(v)` | Replace a pinned value (the old one is dropped in place) |

So pinning is not a property of a value but of a **pointer** to it, plus a promise that lasts until the value is dropped.

### Where you meet `Pin` in practice

The compiler requires a pinned future when you `poll` it, and some APIs need `Unpin` futures because they poll through a plain `&mut`. `futures::FutureExt::poll_unpin`, `Select` from [section 15](#15-futures-by-hand-poll-context-and-waker), and `select!` on a borrowed future (`&mut fut`) are examples. An `async` block is `!Unpin`, so passing one directly fails:

```rust
// file: conc/errors/needs_unpin.rs
// ❌ does not compile
use std::future::Future;

fn needs_unpin<F: Future + Unpin>(_f: F) {}

fn main() {
    let fut = async { 42 };
    needs_unpin(fut);
}
```

```console
$ cd conc/errors
$ rustc --edition 2024 needs_unpin.rs
error[E0277]: `{async block@needs_unpin.rs:8:15: 8:20}` cannot be unpinned
 --> needs_unpin.rs:9:17
  |
9 |     needs_unpin(fut);
  |     ----------- ^^^ the trait `Unpin` is not implemented for `{async block@needs_unpin.rs:8:15: 8:20}`
  |     |
  |     required by a bound introduced by this call
  |
  = note: consider using the `pin!` macro
          consider using `Box::pin` if you need to access the pinned value outside of the current scope
note: required by a bound in `needs_unpin`
 --> needs_unpin.rs:5:28
  |
5 | fn needs_unpin<F: Future + Unpin>(_f: F) {}
  |                            ^^^^^ required by this bound in `needs_unpin`

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0277`.
```

The fixes, as the compiler suggests: pin it on the heap (`Box::pin(fut)`) or on the stack (`pin!(fut)`, which gives a `Pin<&mut F>`; that is a pointer type, and pointers are `Unpin`):

```rust
// file: conc/src/bin/pin_fixes.rs
use std::future::Future;
use std::pin::{Pin, pin};
use std::task::{Context, Poll, Waker};

fn needs_unpin<F: Future + Unpin>(mut f: F) -> Poll<F::Output> {
    // With Unpin we can create a Pin from a plain &mut: Pin::new.
    Pin::new(&mut f).poll(&mut Context::from_waker(Waker::noop()))
}

fn main() {
    // 1. On the heap
    let boxed: Pin<Box<dyn Future<Output = i32>>> = Box::pin(async { 1 });
    println!("boxed:  {:?}", needs_unpin(boxed));

    // 2. On the stack
    let pinned = pin!(async { 2 });
    println!("pin!:   {:?}", needs_unpin(pinned));

    // 3. Unpin futures need nothing: std::future::ready is Unpin
    println!("ready:  {:?}", needs_unpin(std::future::ready(3)));

    // Pin<&mut T> for an Unpin T is just a &mut T:
    let mut n = 5;
    let mut p = Pin::new(&mut n);
    *p += 1; // DerefMut works because i32: Unpin
    println!("Pin<&mut i32> deref_mut: {}", Pin::into_inner(p));

    // Reusing a pinned future across loop iterations: pin once, poll via as_mut()
    let mut fut = pin!(async { "done" });
    let waker = Waker::noop();
    let mut cx = Context::from_waker(waker);
    loop {
        if let Poll::Ready(v) = fut.as_mut().poll(&mut cx) {
            println!("loop:   {v}");
            break;
        }
    }
}
```

```console
$ cd conc
$ cargo run -q --bin pin_fixes
boxed:  Ready(1)
pin!:   Ready(2)
ready:  Ready(3)
Pin<&mut i32> deref_mut: 6
loop:   done
```

### A self-referential type done right

With `Pin` we can make the `SelfRef` from above sound: opt out of `Unpin` with `PhantomPinned`, construct it **already pinned** in a box, then set the self-pointer. Afterwards safe code cannot move it any more:

```rust
// file: conc/src/bin/selfref_pinned.rs
use std::marker::PhantomPinned;
use std::pin::Pin;
use std::ptr::NonNull;

pub struct Parser {
    input: String,
    current_word: Option<NonNull<str>>, // points into `input`
    _pinned: PhantomPinned,             // makes Parser !Unpin
}

impl Parser {
    pub fn new(input: &str) -> Pin<Box<Parser>> {
        let mut boxed = Box::pin(Parser { input: input.to_owned(), current_word: None, _pinned: PhantomPinned });
        // Point at the first word. The String's heap buffer would not move anyway,
        // but in general the pointee could be inside the struct itself, as in a future.
        let first: NonNull<str> = NonNull::from(boxed.input.split(' ').next().unwrap());
        // SAFETY: we only write a field; nothing is moved out of the pinned value.
        unsafe { boxed.as_mut().get_unchecked_mut().current_word = Some(first) };
        boxed
    }

    pub fn current(self: Pin<&Self>) -> &str {
        // SAFETY: the pointer targets `self.input`, which lives as long as self and is never
        // mutated while this pointer exists.
        unsafe { self.get_ref().current_word.unwrap().as_ref() }
    }
}

fn main() {
    let p = Parser::new("orders shipped today");
    println!("current word: {}", p.as_ref().current());
    let moved_box = p; // moving the Box moves the pointer, not the pinned Parser
    println!("after moving the box: {}", moved_box.as_ref().current());
    // let inner: Parser = *Pin::into_inner(moved_box);   // error: into_inner needs Parser: Unpin
}
```

```console
$ cd conc
$ cargo run -q --bin selfref_pinned
current word: orders
after moving the box: orders
```

The compiler refuses to give the value back out of the pin, because `Parser: !Unpin`:

```rust
// file: conc/errors/unpin_move_out.rs
// ❌ does not compile
use std::marker::PhantomPinned;
use std::pin::Pin;

struct Pinned {
    _p: PhantomPinned,
}

fn main() {
    let mut a: Pin<Box<Pinned>> = Box::pin(Pinned { _p: PhantomPinned });
    let mut b = Pinned { _p: PhantomPinned };
    std::mem::swap(a.as_mut().get_mut(), &mut b);
}
```

```console
$ cd conc/errors
$ rustc --edition 2024 unpin_move_out.rs
error[E0277]: `PhantomPinned` cannot be unpinned
    --> unpin_move_out.rs:13:31
     |
  13 |     std::mem::swap(a.as_mut().get_mut(), &mut b);
     |                               ^^^^^^^ within `Pinned`, the trait `Unpin` is not implemented for `PhantomPinned`
     |
     = note: consider using the `pin!` macro
             consider using `Box::pin` if you need to access the pinned value outside of the current scope
note: required because it appears within the type `Pinned`
    --> unpin_move_out.rs:7:5
     |
   6 | struct Pinned {
   7 |     _p: PhantomPinned,
     |     ^^^^^^^^^^^^^^^^^ required by this field
note: required by a bound in `Pin::<&'a mut T>::get_mut`
    --> <any>/library/core/src/pin.rs:1602:12
     |
1577 | impl<'a, T: ?Sized> Pin<&'a mut T> {
...
1600 |     pub const fn get_mut(self) -> &'a mut T
1601 |     where
1602 |         T: Unpin,
     |            ^^^^^ required by this bound in `Pin::<&mut T>::get_mut`

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0277`.
```

In real code, avoid writing self-referential structs: store **indices** instead of pointers (`current_word: Range<usize>`), or use a crate built for it (`self_cell`, `ouroboros`). The pattern above is how futures work internally, and the reason `Pin` exists.

### Pin projection: wrapping a future

When you write a future that *contains* another future (a timeout, a metrics wrapper), its `poll` receives `Pin<&mut Self>` and must poll the inner future, which needs `Pin<&mut Inner>`. Going from a pinned struct to a pinned field is called **pin projection**. It is `unsafe` to do by hand (you must never move that field afterwards, and the struct's `Drop` must not move it either), so use the `pin-project-lite` (or `pin-project`) crate, which generates a safe `project()` method:

```rust
// file: conc/src/bin/pin_project.rs
use futures::executor::block_on;
use pin_project_lite::pin_project;
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};
use std::time::{Duration, Instant};

mod timer {
    include!("timer_future.rs.inc");
}

pin_project! {
    /// Wraps any future and reports how often it was polled and how long it took.
    pub struct Instrumented<F> {
        #[pin]
        inner: F,          // structurally pinned: we get Pin<&mut F>
        name: &'static str, // not pinned: we get &mut &'static str
        polls: u32,
        started: Option<Instant>,
    }
}

impl<F: Future> Future for Instrumented<F> {
    type Output = F::Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<F::Output> {
        let this = self.project(); // the safe pin projection
        *this.polls += 1;
        let started = *this.started.get_or_insert_with(Instant::now);
        match this.inner.poll(cx) {
            Poll::Ready(v) => {
                let ms = started.elapsed().as_millis();
                println!("[{}] ready after {} polls, took at least 40 ms: {}", this.name, this.polls, ms >= 40);
                Poll::Ready(v)
            }
            Poll::Pending => Poll::Pending,
        }
    }
}

fn instrument<F: Future>(name: &'static str, inner: F) -> Instrumented<F> {
    Instrumented { inner, name, polls: 0, started: None }
}

fn main() {
    // The inner future is an async block: !Unpin, so projection is required.
    let fut = instrument("two timers", async {
        timer::TimerFuture::new(Duration::from_millis(20)).await;
        timer::TimerFuture::new(Duration::from_millis(20)).await;
        "order shipped"
    });
    println!("{}", block_on(fut));
}
```

```console
$ cd conc
$ cargo run -q --bin pin_project
[two timers] ready after 3 polls, took at least 40 ms: true
order shipped
```

Summary of the rules:

- You need `Pin` only when you **write** futures or streams by hand, or **store and poll** futures yourself. `async`/`.await` code never mentions it.
- To poll a `!Unpin` future more than once: `let mut f = pin!(f);` then `f.as_mut().poll(cx)`, or `tokio::pin!(f)`, or `Box::pin(f)`.
- Store futures of different types as `Pin<Box<dyn Future<Output = T> + Send>>` (`futures::future::BoxFuture<'a, T>`).
- For wrapper futures, use `pin-project-lite`. Never use `get_unchecked_mut` to reach a field unless you can prove the field is never moved.
- Since Rust 1.97, `pin!(x)` no longer applies deref coercion: `pin!(x)` with `x: &mut T` gives `Pin<&mut &mut T>`, never `Pin<&mut T>` (that coercion was unsound).

---

## 19. Tokio: runtimes and tasks

**Tokio** is the most used async runtime: a multi-threaded, work-stealing task scheduler, a reactor for non-blocking I/O (`epoll` on Linux, `kqueue` on macOS and BSD, IOCP on Windows), timers, and async versions of the standard library's networking, file system, process, signal and synchronization APIs.

### `#[tokio::main]` and what it expands to

`main` cannot be `async` by itself, because something must run the top-level future. `#[tokio::main]` rewrites an `async fn main` into a normal `main` that builds a runtime and calls `block_on`:

```rust
// file: conc/src/bin/tokio_main.rs
// What we write:
//
//     #[tokio::main]
//     async fn main() { run().await }
//
// What the attribute expands to (approximately):
fn main() {
    tokio::runtime::Builder::new_multi_thread()
        .enable_all() // turn on the I/O driver and the timer driver
        .build()
        .expect("failed to build the runtime")
        .block_on(run());
}

async fn run() {
    let handle = tokio::spawn(async { "hello from a task" });
    println!("{}", handle.await.unwrap());
    println!("runtime flavor: {:?}", tokio::runtime::Handle::current().runtime_flavor());
}
```

```console
$ cd conc
$ cargo run -q --bin tokio_main
hello from a task
runtime flavor: MultiThread
```

When `block_on` returns (the main future is done), the runtime is dropped: **every task still running is cancelled**, and blocking threads are waited for. Spawned tasks do not keep the program alive. This is the same rule as for Rust threads and for Go's goroutines (the program ends when `main` returns), and unlike Java's non-daemon threads.

### Runtime flavors

| Flavor | Attribute | Threads | Use |
|---|---|---|---|
| Multi-thread (default) | `#[tokio::main]` or `#[tokio::main(flavor = "multi_thread", worker_threads = 4)]` | One worker per CPU core (or `worker_threads`), tasks are stolen between workers | Servers |
| Current-thread | `#[tokio::main(flavor = "current_thread")]` | Everything on the thread that calls `block_on` | Small tools, tests (`#[tokio::test]` uses it by default), embedding in a GUI thread |

Both also have a separate pool of **blocking threads** (up to 512 by default) used by `spawn_blocking` and by `tokio::fs`.

```rust
// file: conc/src/bin/flavors.rs
use std::collections::HashSet;
use std::sync::{Arc, Mutex};
use tokio::runtime::Builder;

/// Spawns 50 tasks that record which OS threads they run on.
async fn thread_usage() -> usize {
    let names = Arc::new(Mutex::new(HashSet::new()));
    let mut handles = Vec::new();
    for _ in 0..50 {
        let names = Arc::clone(&names);
        handles.push(tokio::spawn(async move {
            for _ in 0..10 {
                names.lock().unwrap().insert(std::thread::current().id()); // ThreadId: unique per thread
                tokio::time::sleep(std::time::Duration::from_millis(1)).await; // may resume on another worker
            }
        }));
    }
    for h in handles {
        h.await.unwrap();
    }
    let n = names.lock().unwrap().len();
    n
}

fn main() {
    let current = Builder::new_current_thread().enable_all().build().unwrap();
    println!("current_thread: tasks ran on {} thread(s)", current.block_on(thread_usage()));

    let multi = Builder::new_multi_thread()
        .worker_threads(4)
        .thread_name("orders-worker")
        .enable_all()
        .build()
        .unwrap();
    let used = multi.block_on(thread_usage());
    println!("multi_thread with 4 workers: tasks ran on more than one thread: {}", used > 1);
    println!("metrics: {} workers", multi.metrics().num_workers());
}
```

```console
$ cd conc
$ cargo run -q --bin flavors
current_thread: tasks ran on 1 thread(s)
multi_thread with 4 workers: tasks ran on more than one thread: true
metrics: 4 workers
```

### Spawning tasks

`tokio::spawn(future)` hands a future to the runtime as a new **task** and returns a `JoinHandle<T>`. The task starts running right away, in parallel with the caller on the multi-thread runtime. Awaiting the handle gives `Result<T, JoinError>`: `Err` if the task panicked or was aborted. A task must be `Send + 'static` (it may move between worker threads, and it may outlive the caller), the same rule as `thread::spawn`.

```rust
// file: conc/src/bin/tasks.rs
use std::time::Duration;
use tokio::time::sleep;

async fn process(order_id: u64) -> u64 {
    sleep(Duration::from_millis(20 * order_id)).await;
    order_id * 100
}

#[tokio::main]
async fn main() {
    // spawn returns immediately; the tasks run concurrently
    let handles: Vec<_> = (1..=3).map(|id| tokio::spawn(process(id))).collect();
    for h in handles {
        println!("result: {}", h.await.unwrap());
    }

    // A panicking task does not bring down the runtime: the JoinHandle reports it.
    let bad = tokio::spawn(async {
        let v: Vec<u64> = Vec::new();
        v[0]
    });
    let err = bad.await.unwrap_err();
    println!("task panicked: {}", err.is_panic());

    // Aborting a task: it is cancelled at its next .await
    let slow = tokio::spawn(async {
        sleep(Duration::from_secs(10)).await;
        "never"
    });
    slow.abort();
    let err = slow.await.unwrap_err();
    println!("task cancelled: {}", err.is_cancelled());

    // Dropping a JoinHandle does NOT cancel the task: it is detached.
    let (tx, rx) = tokio::sync::oneshot::channel();
    drop(tokio::spawn(async move {
        sleep(Duration::from_millis(10)).await;
        tx.send("detached task still ran").unwrap();
    }));
    println!("{}", rx.await.unwrap());

    // is_finished() polls the state without waiting
    let quick = tokio::spawn(async { 1 });
    tokio::task::yield_now().await;
    sleep(Duration::from_millis(5)).await;
    println!("quick task finished: {}", quick.is_finished());
}
```

```console
$ cd conc
$ cargo run -q --bin tasks
result: 100
result: 200
result: 300

thread 'tokio-rt-worker' (<any>) panicked at src/bin/tasks.rs:21:10:
index out of bounds: the len is 0 but the index is 0
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
task panicked: true
task cancelled: true
detached task still ran
quick task finished: true
```

### `JoinSet`: a group of tasks

`JoinSet` owns a set of tasks and yields their results **in completion order**. Dropping the set aborts every task still in it, which makes it the tool for "run these N jobs, cancel the rest if I give up".

```rust
// file: conc/src/bin/joinset.rs
use std::time::Duration;
use tokio::task::JoinSet;
use tokio::time::sleep;

async fn check_stock(sku: &'static str, ms: u64) -> (&'static str, u32) {
    sleep(Duration::from_millis(ms)).await;
    (sku, ms as u32 / 10)
}

#[tokio::main]
async fn main() {
    let mut set = JoinSet::new();
    set.spawn(check_stock("keyboard", 60));
    set.spawn(check_stock("mouse", 20));
    set.spawn(check_stock("monitor", 40));

    // Completion order: fastest first
    while let Some(res) = set.join_next().await {
        let (sku, qty) = res.unwrap();
        println!("{sku}: {qty} in stock");
    }

    // First successful answer wins; the others are aborted.
    let mut mirrors = JoinSet::new();
    for (name, ms) in [("eu", 80), ("us", 30), ("asia", 120)] {
        mirrors.spawn(async move {
            sleep(Duration::from_millis(ms)).await;
            name
        });
    }
    let winner = mirrors.join_next().await.unwrap().unwrap();
    mirrors.abort_all(); // or just drop the set
    println!("fastest mirror: {winner}");
    let mut cancelled = 0;
    while let Some(r) = mirrors.join_next().await {
        if r.unwrap_err().is_cancelled() {
            cancelled += 1;
        }
    }
    println!("{cancelled} slower requests cancelled");

    // join_all: wait for everything (results in completion order)
    let all = JoinSet::from_iter([check_stock("a", 30), check_stock("b", 10)]).join_all().await;
    println!("join_all (completion order): {all:?}");
}
```

```console
$ cd conc
$ cargo run -q --bin joinset
mouse: 2 in stock
monitor: 4 in stock
keyboard: 6 in stock
fastest mirror: us
2 slower requests cancelled
join_all (completion order): [("b", 1), ("a", 3)]
```

`JoinSet::join_all` returns results in completion order too; to keep the spawn order, `await` the `JoinHandle`s in order, or use `futures::future::join_all` on plain futures (no tasks).

### `!Send` futures: `LocalSet` and `spawn_local`

Sometimes a future holds an `Rc` or `RefCell` across an `.await`, so it is not `Send` and `tokio::spawn` refuses it. A `LocalSet` runs such tasks on the current thread:

```rust
// file: conc/src/bin/localset.rs
use std::cell::RefCell;
use std::rc::Rc;
use tokio::task::LocalSet;

#[tokio::main(flavor = "current_thread")]
async fn main() {
    let local = LocalSet::new();
    let log = Rc::new(RefCell::new(Vec::new())); // !Send

    local
        .run_until(async {
            let mut handles = Vec::new();
            for i in 0..3 {
                let log = Rc::clone(&log);
                handles.push(tokio::task::spawn_local(async move {
                    tokio::task::yield_now().await; // Rc held across .await: fine on a LocalSet
                    log.borrow_mut().push(format!("task {i}"));
                }));
            }
            for h in handles {
                h.await.unwrap();
            }
        })
        .await;
    println!("{:?}", log.borrow());
}
```

```console
$ cd conc
$ cargo run -q --bin localset
["task 2", "task 1", "task 0"]
```

### Task-local values

`tokio::task_local!` is the async counterpart of `thread_local!`: a value scoped to one task (or one future), which survives moves between threads. Use it for request IDs in logs, for example (the `tracing` crate's spans do this more completely, see [guide 08](08-web-and-services.md)).

```rust
// file: conc/src/bin/task_local.rs
tokio::task_local! {
    static REQUEST_ID: u64;
}

async fn charge_card() {
    tokio::task::yield_now().await;
    println!("request {}: charging card", REQUEST_ID.get());
}

async fn handle_order() {
    println!("request {}: handling order", REQUEST_ID.get());
    charge_card().await;
}

#[tokio::main]
async fn main() {
    let a = tokio::spawn(REQUEST_ID.scope(1001, handle_order()));
    a.await.unwrap();
    let b = tokio::spawn(REQUEST_ID.scope(1002, handle_order()));
    b.await.unwrap();
    println!("outside any scope: {:?}", REQUEST_ID.try_with(|id| *id).ok());
}
```

```console
$ cd conc
$ cargo run -q --bin task_local
request 1001: handling order
request 1001: charging card
request 1002: handling order
request 1002: charging card
outside any scope: None
```

### Using a runtime from synchronous code

A library or a `main` that is mostly synchronous can create a runtime and call `block_on` where it needs async. Keep one runtime and reuse it; creating a runtime per call is slow. From inside a runtime thread, `block_on` panics ([section 31](#31-common-async-pitfalls-demonstrated)).

```rust
// file: conc/src/bin/sync_bridge.rs
use std::sync::LazyLock;
use tokio::runtime::Runtime;

static RUNTIME: LazyLock<Runtime> = LazyLock::new(|| {
    tokio::runtime::Builder::new_multi_thread().worker_threads(2).enable_all().build().unwrap()
});

/// A synchronous API backed by async code.
fn fetch_order_status(id: u64) -> String {
    RUNTIME.block_on(async move {
        tokio::time::sleep(std::time::Duration::from_millis(5)).await;
        format!("order {id}: Paid")
    })
}

fn main() {
    println!("{}", fetch_order_status(1));
    // From plain threads too: each block_on call is independent.
    let t = std::thread::spawn(|| fetch_order_status(2));
    println!("{}", t.join().unwrap());
    // Spawning onto the runtime from sync code, and waiting for the result
    let h = RUNTIME.spawn(async { 40 + 2 });
    println!("spawned from sync code: {}", RUNTIME.block_on(h).unwrap());
}
```

```console
$ cd conc
$ cargo run -q --bin sync_bridge
order 1: Paid
order 2: Paid
spawned from sync code: 42
```

---

## 20. Tokio: join!, select! and timeouts

### Running futures concurrently in one task: `join!` and `try_join!`

`tokio::join!(a, b, c)` polls all its futures **inside the current task** until all are done. No new task is created, so the futures may borrow local variables and need not be `Send` or `'static`. `try_join!` does the same for futures returning `Result`, and stops (dropping the others) at the first `Err`.

```rust
// file: conc/src/bin/join_macro.rs
use std::time::{Duration, Instant};
use tokio::time::sleep;

async fn price(sku: &str) -> u32 {
    sleep(Duration::from_millis(100)).await;
    sku.len() as u32 * 1000
}

async fn validate(qty: i32) -> Result<i32, String> {
    sleep(Duration::from_millis(50)).await;
    if qty > 0 { Ok(qty) } else { Err(format!("invalid quantity {qty}")) }
}

#[tokio::main]
async fn main() {
    let sku = String::from("keyboard"); // borrowed by both futures below
    let start = Instant::now();
    let a = price(&sku).await;
    let b = price(&sku).await;
    println!("sequential: {a} {b} in ~200 ms: {}", start.elapsed() >= Duration::from_millis(200));

    let start = Instant::now();
    let (a, b) = tokio::join!(price(&sku), price("mouse"));
    let t = start.elapsed();
    println!("join!: {a} {b} in ~100 ms: {}", t >= Duration::from_millis(100) && t < Duration::from_millis(190));

    let ok = tokio::try_join!(validate(1), validate(2));
    let err = tokio::try_join!(validate(1), validate(-5), async {
        sleep(Duration::from_secs(5)).await; // dropped as soon as validate(-5) fails
        Ok(0)
    });
    println!("{ok:?} / {err:?}");

    // For a dynamic number of futures: futures::future::join_all / try_join_all
    let skus = ["a", "bb", "ccc"];
    let prices = futures::future::join_all(skus.iter().map(|s| price(s))).await;
    println!("join_all keeps input order: {prices:?}");
}
```

```console
$ cd conc
$ cargo run -q --bin join_macro
sequential: 8000 8000 in ~200 ms: true
join!: 8000 5000 in ~100 ms: true
Ok((1, 2)) / Err("invalid quantity -5")
join_all keeps input order: [1000, 2000, 3000]
```

`join!` is concurrent but **not parallel**: all its futures run on one thread, taking turns at `.await` points. For CPU work in parallel, spawn tasks (or use Rayon).

### `select!`: the first one wins

`tokio::select!` waits on several futures and runs the branch of the **first** one to complete. The other futures are **dropped**, that is, cancelled ([section 21](#21-cancellation-and-cancellation-safety)). Its syntax:

```rust
tokio::select! {
    pattern = future => handler,
    pattern = future, if precondition => handler,
    else => handler_when_all_branches_are_disabled,
}
```

```rust
// file: conc/src/bin/select_macro.rs
use std::time::Duration;
use tokio::sync::{mpsc, oneshot};
use tokio::time::{interval, sleep};

#[tokio::main]
async fn main() {
    // 1. Race two operations
    tokio::select! {
        v = async { sleep(Duration::from_millis(50)).await; "primary" } => println!("winner: {v}"),
        v = async { sleep(Duration::from_millis(10)).await; "cache" } => println!("winner: {v}"),
    }

    // 2. An event loop: messages, a ticker and a stop signal
    let (tx, mut rx) = mpsc::channel::<u32>(16);
    let (stop_tx, mut stop_rx) = oneshot::channel::<()>();
    tokio::spawn(async move {
        for i in 1..=3 {
            tx.send(i).await.unwrap();
            sleep(Duration::from_millis(30)).await;
        }
        sleep(Duration::from_millis(100)).await;
        stop_tx.send(()).unwrap();
    }); // tx dropped when the task ends... but the task ends only after the stop signal

    let mut ticker = interval(Duration::from_millis(1000));
    ticker.tick().await; // the first tick completes immediately
    let mut received = Vec::new();
    loop {
        tokio::select! {
            Some(n) = rx.recv() => received.push(n), // pattern: a `None` disables this branch
            _ = &mut stop_rx => { println!("stop signal"); break; } // borrow: do not move the receiver
            _ = ticker.tick() => println!("tick (should not happen within 1 s)"),
        }
    }
    println!("received {received:?}");

    // 3. `biased;` polls branches in order instead of randomly; `else` runs when
    //    every branch is disabled by its pattern or precondition.
    let (tx, mut rx) = mpsc::channel::<&str>(4);
    tx.send("urgent").await.unwrap();
    drop(tx);
    let mut fallback_enabled = true;
    for _ in 0..3 {
        tokio::select! {
            biased;
            Some(msg) = rx.recv() => println!("got {msg}"),
            _ = async {}, if fallback_enabled => { println!("fallback ran once"); fallback_enabled = false; }
            else => println!("all branches disabled"),
        }
    }
}
```

```console
$ cd conc
$ cargo run -q --bin select_macro
winner: cache
stop signal
received [1, 2, 3]
got urgent
fallback ran once
all branches disabled
```

Points to remember about `select!`:

- Without `biased;`, Tokio checks the branches in a **random** order each time, so a busy branch cannot starve the others. With `biased;`, the first ready branch in source order wins (use it for "shutdown signal first").
- A branch whose pattern does not match (`Some(n)` when `recv()` returned `None`) is **disabled** for the rest of that `select!` call, and the others keep waiting.
- In a loop, every iteration creates the branch futures again, except those you pass by reference (`&mut fut`). A future that must survive iterations has to be created outside the loop and pinned (`tokio::pin!(fut)` or `std::pin::pin!`).
- All branches run in the **same task**; the handlers can borrow local variables mutably.

### Timeouts, sleeps and intervals

```rust
// file: conc/src/bin/time.rs
use std::time::Duration;
use tokio::time::{self, Instant, MissedTickBehavior, sleep, sleep_until, timeout};

async fn slow_payment() -> &'static str {
    sleep(Duration::from_millis(300)).await;
    "paid"
}

#[tokio::main]
async fn main() {
    // timeout wraps any future; Err(Elapsed) if it did not finish in time (the future is dropped)
    match timeout(Duration::from_millis(50), slow_payment()).await {
        Ok(v) => println!("{v}"),
        Err(e) => println!("timeout: {e}"),
    }
    println!("{:?}", timeout(Duration::from_millis(500), slow_payment()).await);

    // A deadline for several steps: compute it once, use timeout_at / sleep_until
    let deadline = Instant::now() + Duration::from_millis(100);
    let r = time::timeout_at(deadline, async {
        sleep(Duration::from_millis(40)).await;
        sleep(Duration::from_millis(40)).await;
        "both steps done"
    })
    .await;
    println!("{r:?}");
    sleep_until(deadline).await; // sleeps the remaining ~20 ms

    // interval: fixed rate. The first tick is immediate.
    let start = Instant::now();
    let mut every_20ms = time::interval(Duration::from_millis(20));
    every_20ms.set_missed_tick_behavior(MissedTickBehavior::Delay); // default is Burst
    for _ in 0..4 {
        every_20ms.tick().await;
    }
    let ms = start.elapsed().as_millis();
    println!("4 ticks took ~60 ms: {}", (60..120).contains(&ms));
}
```

```console
$ cd conc
$ cargo run -q --bin time
timeout: deadline has elapsed
Ok("paid")
Ok("both steps done")
4 ticks took ~60 ms: true
```

`MissedTickBehavior` decides what happens when the code was too slow and missed ticks: `Burst` (default) fires the missed ticks immediately to catch up, `Delay` restarts the schedule from now, `Skip` jumps to the next multiple of the period.

---

## 21. Cancellation and cancellation safety

In async Rust, **cancelling a future means dropping it**. There is no exception and no signal: the future is simply never polled again, and its destructor runs, dropping every local variable it was holding at the `.await` where it was suspended. This happens when:

- a `select!` branch loses,
- `timeout` expires,
- a `JoinHandle::abort()` is called (the task is dropped at its next suspension point),
- a `JoinSet` is dropped, or the runtime shuts down,
- an HTTP server drops the handler future of a client that disconnected.

Cancellation is cheap and immediate, but it can stop your code **between any two `.await`s**. Code is *cancellation safe* if stopping it at any `.await` loses no data and leaves no broken state.

### Destructors run on cancellation

```rust
// file: conc/src/bin/cancel_drop.rs
use std::time::Duration;
use tokio::time::{sleep, timeout};

struct ReservationGuard(u64);
impl Drop for ReservationGuard {
    fn drop(&mut self) {
        println!("guard: releasing stock reservation for order {}", self.0);
    }
}

async fn place_order(id: u64) -> &'static str {
    let _guard = ReservationGuard(id); // cleanup that must happen even if we are cancelled
    println!("order {id}: stock reserved, calling payment provider...");
    sleep(Duration::from_secs(10)).await; // cancelled here
    println!("order {id}: this line never runs");
    "placed"
}

#[tokio::main]
async fn main() {
    let r = timeout(Duration::from_millis(50), place_order(7)).await;
    println!("result: {r:?}");

    let task = tokio::spawn(place_order(8));
    sleep(Duration::from_millis(20)).await;
    task.abort();
    println!("aborted: {}", task.await.unwrap_err().is_cancelled());
}
```

```console
$ cd conc
$ cargo run -q --bin cancel_drop
order 7: stock reserved, calling payment provider...
guard: releasing stock reservation for order 7
result: Err(Elapsed(()))
order 8: stock reserved, calling payment provider...
guard: releasing stock reservation for order 8
aborted: true
```

There is no `async Drop` in stable Rust: a destructor cannot `.await`. For async cleanup (sending a "cancelled" message, closing a connection politely), prefer explicit shutdown signals ([section 26](#26-graceful-shutdown-with-cancellationtoken-and-tasktracker)) or spawn a cleanup task from `drop`.

### A cancellation-safety bug, demonstrated

This function reads **two** messages and returns them as a pair. It is not cancellation safe: if it is cancelled after the first `recv()` completed but before the second, the first message is lost, because it lived only in the dropped future. Inside a `select!` loop with a timer, that happens all the time:

```rust
// file: conc/src/bin/cancel_unsafe.rs
use std::time::Duration;
use tokio::sync::mpsc;
use tokio::time::{interval, sleep};

/// NOT cancellation safe: holds the first message across an .await.
async fn recv_pair(rx: &mut mpsc::Receiver<u32>) -> Option<(u32, u32)> {
    let a = rx.recv().await?;
    let b = rx.recv().await?;
    Some((a, b))
}

async fn producer(tx: mpsc::Sender<u32>) {
    for i in 1..=6 {
        tx.send(i).await.unwrap();
        sleep(Duration::from_millis(25)).await; // the timer below fires between the two halves of a pair
    }
}

#[tokio::main]
async fn main() {
    // Buggy loop: a new recv_pair future each iteration; the timer branch cancels it.
    let (tx, mut rx) = mpsc::channel(16);
    tokio::spawn(producer(tx));
    let mut ticker = interval(Duration::from_millis(10));
    let mut pairs = Vec::new();
    loop {
        tokio::select! {
            p = recv_pair(&mut rx) => match p { Some(p) => pairs.push(p), None => break },
            _ = ticker.tick() => {} // e.g. a heartbeat
        }
    }
    println!("buggy loop received pairs {pairs:?}: messages were lost");

    // Fix 1: keep the pending future alive across iterations (create it outside the loop).
    let (tx, mut rx) = mpsc::channel(16);
    tokio::spawn(producer(tx));
    let mut pairs = Vec::new();
    let mut ticker = interval(Duration::from_millis(10));
    loop {
        let fut = recv_pair(&mut rx);
        tokio::pin!(fut);
        let done = loop {
            tokio::select! {
                p = &mut fut => break p, // polling by reference does not drop it
                _ = ticker.tick() => {}
            }
        };
        match done {
            Some(p) => pairs.push(p),
            None => break,
        }
    }
    println!("fix 1 (keep the future): {pairs:?}");

    // Fix 2: make the state live outside the future: only cancel-safe calls in select!
    let (tx, mut rx) = mpsc::channel(16);
    tokio::spawn(producer(tx));
    let mut pairs = Vec::new();
    let mut first: Option<u32> = None; // partial progress survives cancellation
    let mut ticker = interval(Duration::from_millis(10));
    loop {
        tokio::select! {
            m = rx.recv() => match (m, first.take()) {   // mpsc::Receiver::recv is cancel safe
                (Some(b), Some(a)) => pairs.push((a, b)),
                (Some(a), None) => first = Some(a),
                (None, _) => break,
            },
            _ = ticker.tick() => {}
        }
    }
    println!("fix 2 (state outside):   {pairs:?}");
}
```

```console
$ cd conc
$ cargo run -q --bin cancel_unsafe
buggy loop received pairs []: messages were lost
fix 1 (keep the future): [(1, 2), (3, 4), (5, 6)]
fix 2 (state outside):   [(1, 2), (3, 4), (5, 6)]
```

Tokio documents cancellation safety for each method. A selection:

| Cancel safe (no data lost if dropped) | Not cancel safe |
|---|---|
| `mpsc::Receiver::recv`, `broadcast::Receiver::recv`, `watch::Receiver::changed` | `AsyncReadExt::read_exact`, `read_to_end`, `read_to_string` (partial data is lost) |
| `oneshot::Receiver` (awaited by reference) | `AsyncBufReadExt::read_line` (the bytes are kept in the buffer, but the line may be incomplete; `lines().next_line()` is cancel safe) |
| `AsyncReadExt::read`, `AsyncWriteExt::write` (one call either happened or did not) | `AsyncWriteExt::write_all` (you do not know how much was written) |
| `TcpListener::accept`, `sleep`, `Interval::tick` | `mpsc::Sender::send` (cancel safe for the channel, but the value is dropped with the future: use `reserve()` then `send`) |
| `tokio::sync::Mutex::lock`, `Semaphore::acquire` (you only lose your place in the queue) | Any `async fn` of your own that does two steps with state in between |

---

## 22. Tokio synchronization primitives

`tokio::sync` has async versions of the classic primitives. Their `lock`/`acquire`/`wait` methods are `async`: a task that must wait yields to the runtime instead of blocking the worker thread.

| Type | Purpose |
|---|---|
| `Mutex<T>` | Lock that can be held **across `.await`** (the guard is `Send`) |
| `RwLock<T>` | Many readers or one writer, fair (FIFO) |
| `Semaphore` | Limit concurrency to N permits (connection pools, rate limits) |
| `Notify` | Wake one or all waiting tasks, without data |
| `Barrier` | Wait until N tasks arrive |
| `OnceCell<T>` | Async one-time initialization |
| `mpsc`, `oneshot`, `broadcast`, `watch` | Channels ([section 23](#23-tokio-channels-mpsc-oneshot-broadcast-and-watch)) |

### Which mutex?

- **`std::sync::Mutex`** (or `parking_lot::Mutex`) when the critical section is short and contains **no `.await`**. It is faster, and it is the right choice most of the time, even in async code. The Tokio documentation recommends it.
- **`tokio::sync::Mutex`** only when you must hold the lock **across an `.await`** (for example, a shared connection that one task at a time uses for a full request/response). Its guard is `Send`, so the future stays `Send`.
- Often neither: an actor task owning the state ([section 23](#23-tokio-channels-mpsc-oneshot-broadcast-and-watch)) removes the lock entirely.

```rust
// file: conc/src/bin/tokio_sync.rs
use std::sync::Arc;
use std::time::{Duration, Instant};
use tokio::sync::{Mutex, Notify, OnceCell, RwLock, Semaphore};
use tokio::time::sleep;

/// A fake connection that must be used by one task at a time, across awaits.
struct Connection {
    requests: u32,
}
impl Connection {
    async fn round_trip(&mut self, q: &str) -> String {
        sleep(Duration::from_millis(5)).await;
        self.requests += 1;
        format!("answer to {q}")
    }
}

static CONFIG: OnceCell<String> = OnceCell::const_new();

async fn load_config() -> String {
    println!("loading config (once)");
    sleep(Duration::from_millis(10)).await;
    "max_items=50".to_string()
}

#[tokio::main]
async fn main() {
    // tokio::sync::Mutex: the guard is held across .await
    let conn = Arc::new(Mutex::new(Connection { requests: 0 }));
    let mut tasks = Vec::new();
    for i in 0..4 {
        let conn = Arc::clone(&conn);
        tasks.push(tokio::spawn(async move {
            let mut c = conn.lock().await; // waits without blocking the thread
            c.round_trip(&format!("q{i}")).await // still holding the lock: allowed
        }));
    }
    for t in tasks {
        t.await.unwrap();
    }
    println!("requests on the shared connection: {}", conn.lock().await.requests);

    // Semaphore: at most 2 "downloads" at once
    let limit = Arc::new(Semaphore::new(2));
    let start = Instant::now();
    let mut tasks = Vec::new();
    for _ in 0..6 {
        let limit = Arc::clone(&limit);
        tasks.push(tokio::spawn(async move {
            let _permit = limit.acquire_owned().await.unwrap(); // released when dropped
            sleep(Duration::from_millis(50)).await;
        }));
    }
    for t in tasks {
        t.await.unwrap();
    }
    let ms = start.elapsed().as_millis();
    println!("6 jobs, 2 at a time, 50 ms each: ~150 ms total: {}", (150..250).contains(&ms));

    // Notify: a doorbell between tasks
    let bell = Arc::new(Notify::new());
    let waiter = {
        let bell = Arc::clone(&bell);
        tokio::spawn(async move {
            bell.notified().await;
            "waiter woke up"
        })
    };
    sleep(Duration::from_millis(10)).await;
    bell.notify_one(); // if nobody waits yet, one permit is stored for the next notified()
    println!("{}", waiter.await.unwrap());

    // RwLock: async readers and writers
    let prices = RwLock::new(vec![100, 200]);
    {
        let (r1, r2) = (prices.read().await, prices.read().await);
        println!("two readers at once: {} {}", r1[0], r2[1]);
    }
    prices.write().await.push(300);

    // OnceCell: async lazy initialization; concurrent callers wait for the one initializer
    let (a, b) = tokio::join!(CONFIG.get_or_init(load_config), CONFIG.get_or_init(load_config));
    println!("{a} {b}");
}
```

```console
$ cd conc
$ cargo run -q --bin tokio_sync
requests on the shared connection: 4
6 jobs, 2 at a time, 50 ms each: ~150 ms total: true
waiter woke up
two readers at once: 100 200
loading config (once)
max_items=50 max_items=50
```

---

## 23. Tokio channels: mpsc, oneshot, broadcast and watch

| Channel | Senders → receivers | Each message goes to | Capacity | Typical use |
|---|---|---|---|---|
| `mpsc::channel(n)` | many → one | the one receiver | bounded: `send().await` waits when full | Work queues, actor mailboxes |
| `mpsc::unbounded_channel()` | many → one | the one receiver | unbounded: `send` is sync and never waits | Only when the producer cannot wait and the rate is bounded elsewhere |
| `oneshot::channel()` | one → one | the receiver, once | one value | The reply to a request |
| `broadcast::channel(n)` | many → many | **every** receiver | ring buffer; slow receivers get `Lagged` | Events, pub/sub, chat rooms |
| `watch::channel(v)` | many → many | receivers see the **latest** value only | one value | Configuration, status, shutdown flags |

All `recv` methods return `None` (or `Err(Closed)`) when every sender is gone, and all `send`s fail when every receiver is gone.

### mpsc and oneshot: an order actor

The actor pattern from [section 6](#6-message-passing-with-std-channels), the async way. One task owns the orders; handlers send it commands with a `oneshot` sender for the reply. A cloneable *handle* struct hides the channels behind normal async methods. This is a very common architecture in Tokio services.

```rust
// file: conc/src/bin/order_actor.rs
use std::collections::BTreeMap;
use tokio::sync::{mpsc, oneshot};

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum OrderStatus {
    New,
    Paid,
    Shipped,
    Cancelled,
}

#[derive(Debug)]
enum Command {
    Place { customer: String, cents: u64, reply: oneshot::Sender<u64> },
    Pay { id: u64, reply: oneshot::Sender<Result<OrderStatus, String>> },
    List { reply: oneshot::Sender<Vec<(u64, String, OrderStatus)>> },
}

/// The public, cloneable API. Cheap to clone: it is just a Sender.
#[derive(Clone)]
pub struct OrderService {
    tx: mpsc::Sender<Command>,
}

impl OrderService {
    pub fn start() -> Self {
        let (tx, rx) = mpsc::channel(64); // bounded: callers slow down if the actor is overloaded
        tokio::spawn(run_actor(rx));
        Self { tx }
    }
    pub async fn place(&self, customer: &str, cents: u64) -> u64 {
        let (reply, rx) = oneshot::channel();
        self.tx.send(Command::Place { customer: customer.into(), cents, reply }).await.expect("actor gone");
        rx.await.expect("actor dropped the reply")
    }
    pub async fn pay(&self, id: u64) -> Result<OrderStatus, String> {
        let (reply, rx) = oneshot::channel();
        self.tx.send(Command::Pay { id, reply }).await.expect("actor gone");
        rx.await.expect("actor dropped the reply")
    }
    pub async fn list(&self) -> Vec<(u64, String, OrderStatus)> {
        let (reply, rx) = oneshot::channel();
        self.tx.send(Command::List { reply }).await.expect("actor gone");
        rx.await.expect("actor dropped the reply")
    }
}

async fn run_actor(mut rx: mpsc::Receiver<Command>) {
    let mut next_id = 1;
    let mut orders: BTreeMap<u64, (String, u64, OrderStatus)> = BTreeMap::new(); // no lock: one owner
    while let Some(cmd) = rx.recv().await {
        match cmd {
            Command::Place { customer, cents, reply } => {
                let id = next_id;
                next_id += 1;
                orders.insert(id, (customer, cents, OrderStatus::New));
                let _ = reply.send(id);
            }
            Command::Pay { id, reply } => {
                let r = match orders.get_mut(&id) {
                    Some((_, _, s @ OrderStatus::New)) => {
                        *s = OrderStatus::Paid;
                        Ok(*s)
                    }
                    Some((_, _, s)) => Err(format!("order {id} is {s:?}, cannot pay")),
                    None => Err(format!("order {id} not found")),
                };
                let _ = reply.send(r);
            }
            Command::List { reply } => {
                let _ = reply.send(orders.iter().map(|(id, (c, _, s))| (*id, c.clone(), *s)).collect());
            }
        }
    }
    println!("actor: all handles dropped, shutting down");
}

#[tokio::main]
async fn main() {
    let service = OrderService::start();

    // Many concurrent clients: which one gets id 1 depends on scheduling.
    let mut handles = Vec::new();
    for customer in ["ada", "bob", "cy"] {
        let service = service.clone();
        handles.push(tokio::spawn(async move { (customer, service.place(customer, 4999).await) }));
    }
    let mut ids = std::collections::HashMap::new();
    for h in handles {
        let (customer, id) = h.await.unwrap();
        ids.insert(customer, id);
    }
    let mut sorted: Vec<u64> = ids.values().copied().collect();
    sorted.sort();
    println!("placed orders {sorted:?}");

    let bob = ids["bob"];
    println!("{:?}", service.pay(bob).await);
    println!("{:?}", service.pay(bob).await.map_err(|e| e.replace(&bob.to_string(), "<bob's>")));
    println!("{:?}", service.pay(99).await);
    let mut listing = service.list().await;
    listing.sort_by(|a, b| a.1.cmp(&b.1));
    for (_id, customer, status) in listing {
        println!("  {customer:<4} {status:?}");
    }
    let _ = OrderStatus::Shipped;
    let _ = OrderStatus::Cancelled;
    drop(service);
    tokio::task::yield_now().await;
    tokio::time::sleep(std::time::Duration::from_millis(10)).await;
}
```

```console
$ cd conc
$ cargo run -q --bin order_actor
placed orders [1, 2, 3]
Ok(Paid)
Err("order <bob's> is Paid, cannot pay")
Err("order 99 not found")
  ada  New
  bob  Paid
  cy   New
actor: all handles dropped, shutting down
```

### Backpressure with bounded mpsc

A bounded channel slows a fast producer down to the speed of the consumer: `send().await` waits for free space. `try_send` fails immediately instead, which lets you shed load ("503 Service Unavailable"). `reserve().await` waits for a slot *before* producing the value, which also makes sending cancellation safe.

```rust
// file: conc/src/bin/backpressure.rs
use std::time::{Duration, Instant};
use tokio::sync::mpsc::{self, error::TrySendError};
use tokio::time::sleep;

#[tokio::main]
async fn main() {
    let (tx, mut rx) = mpsc::channel::<u32>(2);

    let consumer = tokio::spawn(async move {
        let mut got = Vec::new();
        while let Some(v) = rx.recv().await {
            sleep(Duration::from_millis(20)).await; // a slow consumer
            got.push(v);
        }
        got
    });

    let start = Instant::now();
    for i in 0..6 {
        tx.send(i).await.unwrap(); // waits whenever 2 items are queued
    }
    println!("producer had to wait for the consumer: {}", start.elapsed() >= Duration::from_millis(60));

    // Load shedding with try_send
    let mut rejected = 0;
    for i in 100..110 {
        match tx.try_send(i) {
            Ok(()) => {}
            Err(TrySendError::Full(_)) => rejected += 1,
            Err(TrySendError::Closed(_)) => unreachable!(),
        }
    }
    println!("try_send rejected {rejected} of 10 messages (queue full)");

    // reserve: get a slot first, then produce the value
    let permit = tx.reserve().await.unwrap();
    permit.send(999);
    drop(tx);
    let got = consumer.await.unwrap();
    println!("consumer got {} messages, last {:?}", got.len(), got.last());
}
```

```console
$ cd conc
$ cargo run -q --bin backpressure
producer had to wait for the consumer: true
try_send rejected 10 of 10 messages (queue full)
consumer got 7 messages, last Some(999)
```

### broadcast: every subscriber gets every event

`broadcast` keeps the last `n` messages in a ring buffer. Each receiver has its own position. A receiver that falls more than `n` messages behind gets `RecvError::Lagged(k)` (it skipped `k` messages) and continues from the oldest available one. The value type must be `Clone`.

```rust
// file: conc/src/bin/broadcast.rs
use tokio::sync::broadcast::{self, error::RecvError};

#[derive(Debug, Clone)]
struct OrderPlaced {
    order_id: u64,
}

#[tokio::main]
async fn main() {
    let (tx, _) = broadcast::channel::<OrderPlaced>(4); // keep the last 4 events
    let mut email = tx.subscribe();
    let mut analytics = tx.subscribe();
    let mut slow = tx.subscribe();

    for id in 1..=3 {
        tx.send(OrderPlaced { order_id: id }).unwrap(); // returns the number of receivers
    }
    for (name, rx) in [("email", &mut email), ("analytics", &mut analytics)] {
        let mut seen = Vec::new();
        for _ in 0..3 {
            seen.push(rx.recv().await.unwrap().order_id);
        }
        println!("{name} saw {seen:?}");
    }

    // `slow` read nothing yet; 4 more events overflow its buffer of 4
    for id in 4..=7 {
        tx.send(OrderPlaced { order_id: id }).unwrap();
    }
    loop {
        match slow.try_recv() {
            Ok(ev) => println!("slow: order {}", ev.order_id),
            Err(broadcast::error::TryRecvError::Lagged(n)) => println!("slow: lagged, skipped {n} events"),
            Err(broadcast::error::TryRecvError::Empty) => break,
            Err(e) => panic!("{e}"),
        }
    }

    // A subscriber created later sees only events sent after it subscribed
    let mut late = tx.subscribe();
    drop(tx);
    println!("late subscriber: {:?}", matches!(late.recv().await, Err(RecvError::Closed)));
}
```

```console
$ cd conc
$ cargo run -q --bin broadcast
email saw [1, 2, 3]
analytics saw [1, 2, 3]
slow: lagged, skipped 3 events
slow: order 4
slow: order 5
slow: order 6
slow: order 7
late subscriber: true
```

### watch: the latest value

`watch` holds one value. Senders replace it; receivers read the current value with `borrow()` and wait for the next change with `changed().await`. Intermediate values can be skipped: a receiver only ever needs the latest one. This fits configuration reloads, "current status", and shutdown flags.

```rust
// file: conc/src/bin/watch.rs
use std::time::Duration;
use tokio::sync::watch;
use tokio::time::sleep;

#[derive(Debug, Clone, PartialEq)]
struct Config {
    max_items: u32,
    maintenance: bool,
}

#[tokio::main]
async fn main() {
    let (tx, rx) = watch::channel(Config { max_items: 10, maintenance: false });

    let mut worker_rx = rx.clone();
    let worker = tokio::spawn(async move {
        let mut seen = vec![worker_rx.borrow_and_update().max_items]; // mark the current value as seen
        while worker_rx.changed().await.is_ok() {
            let cfg = worker_rx.borrow_and_update().clone(); // clone: do not hold the borrow across .await
            seen.push(cfg.max_items);
            if cfg.maintenance {
                break;
            }
        }
        seen
    });

    sleep(Duration::from_millis(10)).await;
    tx.send_modify(|c| c.max_items = 20); // modify in place, notify receivers
    sleep(Duration::from_millis(10)).await;
    // Two quick updates: the worker may only see the last one
    tx.send_replace(Config { max_items: 30, maintenance: false });
    tx.send_replace(Config { max_items: 40, maintenance: true });

    let seen = worker.await.unwrap();
    println!("worker saw {:?} ... ending with 40: {}", &seen[..2], seen.last() == Some(&40));
    println!("current value: {:?}", *rx.borrow());

    // send_if_modified: notify only when something really changed
    let changed = tx.send_if_modified(|c| {
        if c.max_items == 40 { false } else { c.max_items = 40; true }
    });
    println!("notified for a no-op update: {changed}");
}
```

```console
$ cd conc
$ cargo run -q --bin watch
worker saw [10, 20] ... ending with 40: true
current value: Config { max_items: 40, maintenance: true }
notified for a no-op update: false
```

---

## 24. Blocking and CPU-heavy work in async code

A Tokio worker thread runs many tasks by switching between them at `.await` points. If a task does something that takes long **without** reaching an `.await` (a blocking system call, `std::thread::sleep`, a synchronous file read, a big computation, a `std::sync::Mutex` held for long), the worker is stuck, and every other task scheduled on it waits. With the current-thread runtime, the whole program stops. A rough rule from the Tokio documentation: a task should not run for more than 10 to 100 microseconds between `.await`s.

The program below measures how many times a 10 ms heartbeat task manages to tick while another task does 300 ms of work, in four ways:

```rust
// file: conc/src/bin/blocking.rs
use std::sync::Arc;
use std::sync::atomic::{AtomicU32, Ordering::Relaxed};
use std::time::Duration;
use tokio::time::MissedTickBehavior;

/// Simulated CPU-heavy or blocking work: 300 ms without any .await
fn heavy_work() -> u64 {
    let end = std::time::Instant::now() + Duration::from_millis(300);
    let mut n = 0u64;
    while std::time::Instant::now() < end {
        n = n.wrapping_add(1);
    }
    n
}

/// Round to "~30" so the output is stable: the exact count varies by a tick or two.
fn bucket(n: u32) -> String {
    if (25..=35).contains(&n) { "~30".to_string() } else { n.to_string() }
}

#[tokio::main(flavor = "current_thread")]
async fn main() {
    // A heartbeat task that should tick every 10 ms
    let beats = Arc::new(AtomicU32::new(0));
    let b = Arc::clone(&beats);
    tokio::spawn(async move {
        let mut ticker = tokio::time::interval(Duration::from_millis(10));
        ticker.set_missed_tick_behavior(MissedTickBehavior::Delay); // no catch-up bursts
        loop {
            ticker.tick().await;
            b.fetch_add(1, Relaxed);
        }
    });
    let settle = async || {
        tokio::time::sleep(Duration::from_millis(15)).await; // let the heartbeat run, then reset
        beats.store(0, Relaxed);
    };
    let report = |label: &str| println!("{label:<20} heartbeat ticked {:>3} times in 300 ms", bucket(beats.swap(0, Relaxed)));

    settle().await;
    heavy_work(); // 1. BAD: CPU work directly in the task
    report("inline heavy work:");

    settle().await;
    std::thread::sleep(Duration::from_millis(300)); // 2. BAD: a blocking sleep
    report("std::thread::sleep:");

    settle().await;
    let n = tokio::task::spawn_blocking(heavy_work).await.unwrap(); // 3. GOOD
    report("spawn_blocking:");
    assert!(n > 0);

    settle().await;
    tokio::time::sleep(Duration::from_millis(300)).await; // 4. GOOD
    report("tokio::time::sleep:");
}
```

```console
$ cd conc
$ cargo run -q --bin blocking
inline heavy work:   heartbeat ticked   0 times in 300 ms
std::thread::sleep:  heartbeat ticked   0 times in 300 ms
spawn_blocking:      heartbeat ticked ~30 times in 300 ms
tokio::time::sleep:  heartbeat ticked ~30 times in 300 ms
```

On the current-thread runtime there is only one thread. While the task blocks it, the heartbeat task cannot run at all: zero ticks in 300 ms. On the multi-thread runtime the effect is the same for every task queued on the blocked worker, which shows up as random latency spikes that are hard to diagnose. With `spawn_blocking` and `tokio::time::sleep`, the heartbeat kept ticking every 10 ms.

### The tools

| Situation | Tool |
|---|---|
| A blocking call (synchronous library, `std::fs`, a C library, DNS via libc, compression) | `tokio::task::spawn_blocking(closure).await` |
| A long-running blocking loop (reading a serial port, a GUI event loop) | A dedicated `std::thread::spawn` that talks to async code through channels |
| CPU-heavy parallel work | Rayon, with the result sent back through a `tokio::sync::oneshot` |
| Blocking inside an `async fn` you cannot restructure, on the multi-thread runtime | `tokio::task::block_in_place(closure)`: turns the current worker into a blocking thread for a while (panics on the current-thread runtime) |
| Sleeping | `tokio::time::sleep`, never `std::thread::sleep` |
| Files | `tokio::fs` (which itself uses `spawn_blocking` internally) |
| A lock held only briefly | `std::sync::Mutex` is fine; never hold it across `.await` |

```rust
// file: conc/src/bin/offload.rs
use rayon::prelude::*;
use tokio::sync::oneshot;

/// CPU-heavy: checksum of a large range, in parallel with Rayon.
fn parallel_checksum(n: u64) -> u64 {
    (0..n).into_par_iter().map(|x| x.wrapping_mul(2_654_435_761) >> 3).reduce(|| 0, |a, b| a ^ b)
}

async fn checksum_async(n: u64) -> u64 {
    let (tx, rx) = oneshot::channel();
    // rayon::spawn runs on Rayon's pool; the async task waits without blocking a worker.
    rayon::spawn(move || {
        let _ = tx.send(parallel_checksum(n));
    });
    rx.await.expect("rayon task panicked")
}

#[tokio::main]
async fn main() {
    // spawn_blocking for a blocking call (here: synchronous file I/O)
    let path = std::env::temp_dir().join("orders-guide-05.txt");
    let p = path.clone();
    let len = tokio::task::spawn_blocking(move || {
        std::fs::write(&p, "order 1\norder 2\n").unwrap();
        std::fs::read_to_string(&p).unwrap().lines().count()
    })
    .await
    .unwrap();
    println!("lines written and read back on a blocking thread: {len}");
    tokio::fs::remove_file(&path).await.unwrap(); // tokio::fs does the same internally

    // Rayon + oneshot for CPU-heavy work
    let (a, b) = tokio::join!(checksum_async(5_000_000), checksum_async(1_000));
    println!("checksums computed on the Rayon pool: {}", a != b);

    // block_in_place: only on the multi-thread runtime
    let v = tokio::task::block_in_place(|| {
        std::thread::sleep(std::time::Duration::from_millis(10)); // allowed here
        "block_in_place finished"
    });
    println!("{v}");
}
```

```console
$ cd conc
$ cargo run -q --bin offload
lines written and read back on a blocking thread: 2
checksums computed on the Rayon pool: true
block_in_place finished
```

`spawn_blocking` tasks **cannot be aborted** once they started (there is no `.await` at which to stop them), and the runtime waits for them at shutdown. Give long blocking jobs their own stop flag.

---

## 25. Networking: a TCP echo server and client

Tokio's `net` module mirrors `std::net`: `TcpListener`, `TcpStream`, `UdpSocket`, `UnixListener`, `UnixStream`. Their methods are `async`, and reading and writing go through the `AsyncReadExt` and `AsyncWriteExt` extension traits (`read`, `read_exact`, `write_all`, ...), or through a `BufReader` and `AsyncBufReadExt` (`read_line`, `lines`).

The server accepts connections in a loop and spawns one task per connection. Each task costs a few hundred bytes, so thousands of idle connections are cheap.

```rust
// file: conc/src/bin/echo_server.rs
use std::sync::Arc;
use std::sync::atomic::{AtomicU64, Ordering};
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::{TcpListener, TcpStream};

async fn handle(mut socket: TcpStream, id: u64) -> std::io::Result<u64> {
    let mut buf = vec![0u8; 4096];
    let mut total = 0;
    loop {
        let n = socket.read(&mut buf).await?; // waits without blocking the thread
        if n == 0 {
            return Ok(total); // the client closed its side
        }
        total += n as u64;
        socket.write_all(&buf[..n]).await?; // echo the bytes back
        let _ = id;
    }
}

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:52501").await?;
    println!("echo server listening on {}", listener.local_addr()?);
    let counter = Arc::new(AtomicU64::new(0));

    loop {
        let (socket, peer) = listener.accept().await?;
        let id = counter.fetch_add(1, Ordering::Relaxed) + 1;
        tokio::spawn(async move {
            match handle(socket, id).await {
                Ok(bytes) => println!("connection {id} from {peer}: closed after {bytes} bytes"),
                Err(e) => eprintln!("connection {id} from {peer}: error {e}"),
            }
        });
    }
}
```

The client opens three connections **concurrently**, sends lines, and reads the echoes line by line. Splitting the stream (`into_split`) gives an owned read half and write half, so reading and writing can happen in different tasks or futures at the same time. It retries the connection for a few seconds, because in the test below the server is started in the background just before.

```rust
// file: conc/src/bin/echo_client.rs
use std::time::Duration;
use tokio::io::{AsyncBufReadExt, AsyncWriteExt, BufReader};
use tokio::net::TcpStream;

async fn connect_with_retry(addr: &str) -> std::io::Result<TcpStream> {
    let mut last_err = None;
    for _ in 0..50 {
        match TcpStream::connect(addr).await {
            Ok(s) => return Ok(s),
            Err(e) => {
                last_err = Some(e);
                tokio::time::sleep(Duration::from_millis(100)).await;
            }
        }
    }
    Err(last_err.unwrap())
}

async fn session(name: &str, lines: &[&str]) -> std::io::Result<Vec<String>> {
    let stream = connect_with_retry("127.0.0.1:52501").await?;
    stream.set_nodelay(true)?; // send small writes immediately (disable Nagle's algorithm)
    let (read_half, mut write_half) = stream.into_split();

    let writer = async {
        for line in lines {
            write_half.write_all(format!("{name}: {line}\n").as_bytes()).await?;
        }
        write_half.shutdown().await // half-close: tells the server we are done sending
    };
    let reader = async {
        let mut echoes = Vec::new();
        let mut lines = BufReader::new(read_half).lines();
        while let Some(line) = lines.next_line().await? {
            echoes.push(line);
        }
        Ok::<_, std::io::Error>(echoes)
    };
    let ((), echoes) = tokio::try_join!(writer, reader)?; // write and read at the same time
    Ok(echoes)
}

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let (a, b, c) = tokio::try_join!(
        session("alice", &["PLACE keyboard", "PAY 1"]),
        session("bob", &["PLACE mouse"]),
        session("carol", &["LIST", "PLACE monitor", "QUIT"]),
    )?;
    for echo in a.iter().chain(&b).chain(&c) {
        println!("echoed: {echo}");
    }
    Ok(())
}
```

```console
$ cd conc
$ cargo build -q --bin echo_server --bin echo_client
$ cargo run -q --bin echo_server &
$ cargo run -q --bin echo_client
echoed: alice: PLACE keyboard
echoed: alice: PAY 1
echoed: bob: PLACE mouse
echoed: carol: LIST
echoed: carol: PLACE monitor
echoed: carol: QUIT
```

Things that matter in real servers:

- **Framing**: TCP is a byte stream, not a message stream. One `read` can return half a line or three lines. Use `BufReader::lines`, `read_exact` with a length prefix, or `tokio_util::codec` (`LinesCodec`, `LengthDelimitedCodec`) to get messages.
- **Timeouts**: wrap reads in `tokio::time::timeout` so that a silent client cannot hold a task forever.
- **Limits**: bound the number of connections (a `Semaphore` around `accept`) and the size of each message (`LinesCodec::new_with_max_length`).
- **Errors per connection** are logged and end that connection only; an error from `accept` (for example "too many open files") should be logged and retried after a short pause rather than ending the server.
- HTTP, WebSockets and gRPC are built on the same pieces by Hyper, Axum and Tonic ([guide 08](08-web-and-services.md)).

---

## 26. Graceful shutdown with CancellationToken and TaskTracker

A *graceful* shutdown means: stop accepting new work, let work in progress finish (or tell it to stop), wait for it with a time limit, then exit. Tokio's companion crate `tokio-util` has two tools for this:

- **`CancellationToken`**: a cloneable flag. `cancel()` sets it; `cancelled().await` waits for it. `child_token()` creates tokens that are cancelled with their parent (but can also be cancelled alone).
- **`TaskTracker`**: like a `JoinSet` that does not keep results. `spawn` tasks on it, `close()` it when no more tasks will come, then `wait().await` for all of them.

The signal source is `tokio::signal::ctrl_c()` (SIGINT, also Ctrl+C on Windows) and, on Unix, `tokio::signal::unix::signal(SignalKind::terminate())` (SIGTERM, which `docker stop` and Kubernetes send).

```rust
// file: conc/src/bin/shutdown_server.rs
use std::time::Duration;
use tokio::io::{AsyncBufReadExt, AsyncWriteExt, BufReader};
use tokio::net::{TcpListener, TcpStream};
use tokio::signal::unix::{SignalKind, signal};
use tokio_util::sync::CancellationToken;
use tokio_util::task::TaskTracker;

async fn serve_client(stream: TcpStream, id: u32, token: CancellationToken) -> std::io::Result<()> {
    let (read_half, mut write_half) = stream.into_split();
    let mut lines = BufReader::new(read_half).lines();
    loop {
        tokio::select! {
            line = lines.next_line() => match line? { // next_line is cancel safe
                Some(l) => write_half.write_all(format!("echo {l}\n").as_bytes()).await?,
                None => { println!("connection {id}: client left"); return Ok(()); }
            },
            _ = token.cancelled() => {
                write_half.write_all(b"server shutting down, goodbye\n").await?;
                println!("connection {id}: told the client to go away");
                return Ok(());
            }
        }
    }
}

async fn shutdown_signal() -> &'static str {
    let mut term = signal(SignalKind::terminate()).expect("cannot install SIGTERM handler");
    tokio::select! {
        _ = tokio::signal::ctrl_c() => "SIGINT",
        _ = term.recv() => "SIGTERM",
    }
}

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:52502").await?;
    println!("listening on {}", listener.local_addr()?);
    let token = CancellationToken::new();
    let tracker = TaskTracker::new();

    // Turn the OS signal into a cancellation of the root token.
    {
        let token = token.clone();
        tokio::spawn(async move {
            let which = shutdown_signal().await;
            println!("{which} received: shutting down");
            token.cancel();
        });
    }

    let mut next_id = 0;
    loop {
        tokio::select! {
            accepted = listener.accept() => {
                let (stream, _) = accepted?;
                next_id += 1;
                println!("connection {next_id}: accepted");
                // Each connection gets a child token: cancelling the root cancels them all.
                tracker.spawn(serve_client(stream, next_id, token.child_token()));
            }
            _ = token.cancelled() => break, // stop accepting
        }
    }
    drop(listener); // new connection attempts are refused from now on

    tracker.close(); // no more tasks will be added
    match tokio::time::timeout(Duration::from_secs(5), tracker.wait()).await {
        Ok(()) => println!("all {} connection task(s) finished, exiting", next_id),
        Err(_) => println!("timed out waiting for connections, exiting anyway"),
    }
    Ok(())
}
```

```rust
// file: conc/src/bin/shutdown_client.rs
use std::time::Duration;
use tokio::io::{AsyncBufReadExt, AsyncWriteExt, BufReader};
use tokio::net::TcpStream;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let stream = TcpStream::connect("127.0.0.1:52502").await?;
    let (r, mut w) = stream.into_split();
    let mut lines = BufReader::new(r).lines();
    let mut echoes = 0;
    let mut ticker = tokio::time::interval(Duration::from_millis(200));
    loop {
        tokio::select! {
            _ = ticker.tick() => w.write_all(b"still here\n").await?,
            line = lines.next_line() => match line? {
                Some(l) if l.starts_with("echo") => echoes += 1,
                Some(l) => println!("server said: {l}"),
                None => break,
            }
        }
    }
    println!("got {} echoes before the server closed the connection", if echoes > 3 { "several" } else { "few" });
    Ok(())
}
```

The test starts the client in the background one second after the server, then sends SIGINT to the server after three seconds with `timeout -s INT` (`cargo run` replaces itself with the program on Unix, so the signal reaches the server directly):

```console
$ cd conc
$ cargo build -q --bin shutdown_server --bin shutdown_client
$ (sleep 1; cargo run -q --bin shutdown_client > client.log) &
$ timeout -s INT 3 cargo run -q --bin shutdown_server
listening on 127.0.0.1:52502
connection 1: accepted
SIGINT received: shutting down
connection 1: told the client to go away
all 1 connection task(s) finished, exiting
$ cat client.log
server said: server shutting down, goodbye
got several echoes before the server closed the connection
```

The order of operations is the important part: the accept loop stops first, existing connections are told to finish and do so, the tracker confirms that every task ended, and only then does `main` return. In a web framework the same token is passed to the server's graceful-shutdown hook (Axum's `with_graceful_shutdown`, [guide 08](08-web-and-services.md)).

Other shutdown tools:

- `tokio::sync::watch` or `broadcast` channels as the shutdown signal (the older pattern; `CancellationToken` is simpler).
- `token.run_until_cancelled(fut).await` returns `None` if the token was cancelled first.
- `token.drop_guard()`: cancels the token when the guard is dropped (useful to cancel children if a parent task panics).
- `Runtime::shutdown_timeout(d)`: when you own the runtime, drop all tasks and wait at most `d` for blocking threads.

---

## 27. Streams

A **stream** is the async version of an iterator: it yields many values over time. The trait lives in the `futures` crate (`futures::Stream`, re-exported by `tokio-stream`):

```rust
pub trait Stream {
    type Item;
    fn poll_next(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Option<Self::Item>>;
}
```

`Poll::Ready(Some(item))` is the next item, `Poll::Ready(None)` means the stream ended, `Poll::Pending` means "not yet, I will wake you". Like `Iterator`, the trait has almost no methods; the adapters are in extension traits: `futures::StreamExt` and `tokio_stream::StreamExt` (they overlap; import only one in a module, or call through the full path).

**Status in the standard library (Rust 1.100):** `std::async_iter::AsyncIterator` exists but is **unstable**, as are `gen` blocks and `async gen` blocks; there is no `for await` loop on stable. The ecosystem uses `futures::Stream` and `while let Some(x) = stream.next().await`.

```rust
// file: conc/src/bin/streams.rs
use futures::stream::{self, StreamExt, TryStreamExt};
use std::time::Duration;
use tokio::time::sleep;

async fn fetch_price(sku: u32) -> u32 {
    sleep(Duration::from_millis(10 * (5 - sku as u64))).await; // later items are faster
    sku * 100
}

#[tokio::main]
async fn main() {
    // From an iterator, with the usual adapters
    let evens: Vec<u32> = stream::iter(1..=10).filter(|n| futures::future::ready(n % 2 == 0)).map(|n| n * n).collect().await;
    println!("evens squared: {evens:?}");

    // `then` runs an async function per item, one at a time
    let prices: Vec<u32> = stream::iter(1..=4).then(fetch_price).collect().await;
    println!("then (sequential):        {prices:?}");

    // `buffered(n)`: up to n futures at once, results in input order
    let prices: Vec<u32> = stream::iter(1..=4).map(fetch_price).buffered(4).collect().await;
    println!("buffered(4) (in order):   {prices:?}");

    // `buffer_unordered(n)`: up to n at once, results as they complete
    let prices: Vec<u32> = stream::iter(1..=4).map(fetch_price).buffer_unordered(4).collect().await;
    println!("buffer_unordered(4):      {prices:?}");

    // Consume one by one
    let mut s = stream::iter(["a", "b", "c"]).enumerate();
    while let Some((i, v)) = s.next().await {
        print!("{i}={v} ");
    }
    println!();

    // `unfold`: a stream from state + an async step, e.g. paging through an API
    let pages = stream::unfold(Some(1u32), |page| async move {
        let page = page?; // None: the stream ends
        sleep(Duration::from_millis(1)).await; // "HTTP request"
        let items: Vec<u32> = (0..3).map(|i| page * 10 + i).collect();
        let next = if page < 3 { Some(page + 1) } else { None };
        Some((items, next))
    });
    let all: Vec<u32> = pages.flat_map(stream::iter).collect().await;
    println!("all pages: {all:?}");

    // Streams of Results: try_ adapters stop at the first error
    let parsed: Result<Vec<u32>, String> = stream::iter(["1", "2", "x", "4"])
        .map(|s| s.parse::<u32>().map_err(|e| format!("{s:?}: {e}")))
        .try_collect()
        .await;
    println!("try_collect: {parsed:?}");

    // fold and chunks
    let total = stream::iter(1..=100).fold(0u32, |acc, n| async move { acc + n }).await;
    let batches: Vec<Vec<u32>> = stream::iter(1..=7).chunks(3).collect().await;
    println!("sum {total}, batches {batches:?}");
}
```

```console
$ cd conc
$ cargo run -q --bin streams
evens squared: [4, 16, 36, 64, 100]
then (sequential):        [100, 200, 300, 400]
buffered(4) (in order):   [100, 200, 300, 400]
buffer_unordered(4):      [400, 300, 200, 100]
0=a 1=b 2=c
all pages: [10, 11, 12, 20, 21, 22, 30, 31, 32]
try_collect: Err("\"x\": invalid digit found in string")
sum 5050, batches [[1, 2, 3], [4, 5, 6], [7]]
```

`buffered`/`buffer_unordered` are the stream answer to "run at most N requests at once", without spawning tasks; everything runs inside the current task.

### Tokio streams: channels, intervals, merging and timing

`tokio-stream` adapts Tokio types into streams (`ReceiverStream`, `IntervalStream`, `BroadcastStream`, `LinesStream`, `TcpListenerStream`), and adds time-based adapters (`timeout`, `throttle`, `chunks_timeout`) and `StreamMap` / `merge` to combine streams.

```rust
// file: conc/src/bin/tokio_streams.rs
use std::time::Duration;
use tokio::sync::mpsc;
use tokio_stream::wrappers::{IntervalStream, ReceiverStream};
use tokio_stream::{StreamExt, StreamMap};

#[tokio::main]
async fn main() {
    // A channel receiver as a stream
    let (tx, rx) = mpsc::channel::<u32>(8);
    tokio::spawn(async move {
        for i in 1..=5 {
            tx.send(i).await.unwrap();
        }
    });
    let doubled: Vec<u32> = ReceiverStream::new(rx).map(|n| n * 2).collect().await;
    println!("from a channel: {doubled:?}");

    // An interval as a stream, limited with take
    let ticks = IntervalStream::new(tokio::time::interval(Duration::from_millis(5))).take(3).collect::<Vec<_>>().await;
    println!("{} ticks", ticks.len());

    // merge: interleave two streams as items arrive
    let fast = tokio_stream::iter(vec!["f1", "f2"]);
    let slow = tokio_stream::iter(vec!["s1"]);
    let mut merged: Vec<&str> = fast.merge(slow).collect().await;
    merged.sort();
    println!("merged: {merged:?}");

    // StreamMap: many keyed streams, each item tagged with its key
    let mut map = StreamMap::new();
    map.insert("orders", tokio_stream::iter(vec![1, 2]));
    map.insert("refunds", tokio_stream::iter(vec![9]));
    let mut tagged = Vec::new();
    while let Some((key, v)) = map.next().await {
        tagged.push(format!("{key}:{v}"));
    }
    tagged.sort();
    println!("stream map: {tagged:?}");

    // timeout per item: an Err for every gap longer than the limit
    let (tx, rx) = mpsc::channel::<u32>(8);
    tokio::spawn(async move {
        tx.send(1).await.unwrap();
        tokio::time::sleep(Duration::from_millis(100)).await;
        tx.send(2).await.unwrap();
    });
    let results: Vec<String> = ReceiverStream::new(rx)
        .timeout(Duration::from_millis(30))
        .map(|r| match r {
            Ok(v) => format!("item {v}"),
            Err(_) => "gap".to_string(),
        })
        .collect()
        .await;
    println!("with timeout: {results:?}");
}
```

```console
$ cd conc
$ cargo run -q --bin tokio_streams
from a channel: [2, 4, 6, 8, 10]
3 ticks
merged: ["f1", "f2", "s1"]
stream map: ["orders:1", "orders:2", "refunds:9"]
with timeout: ["item 1", "gap", "item 2"]
```

### Writing streams: `async-stream` and by hand

Writing `poll_next` by hand is like writing `poll`: necessary for low-level types, tedious otherwise. The `async-stream` crate provides a `stream!` macro in which you write ordinary async code and `yield` items (it is the stable-Rust stand-in for the unstable `async gen` blocks):

```rust
// file: conc/src/bin/write_streams.rs
use async_stream::stream;
use futures::stream::{Stream, StreamExt};
use std::pin::Pin;
use std::task::{Context, Poll};
use std::time::Duration;

/// With the macro: async code plus `yield`
fn order_events(count: u32) -> impl Stream<Item = String> {
    stream! {
        for id in 1..=count {
            tokio::time::sleep(Duration::from_millis(5)).await;
            yield format!("OrderPlaced #{id}");
        }
    }
}

/// By hand: Fibonacci numbers below a limit (always ready: no waker needed)
struct Fibonacci {
    a: u64,
    b: u64,
    limit: u64,
}

impl Stream for Fibonacci {
    type Item = u64;
    fn poll_next(mut self: Pin<&mut Self>, _cx: &mut Context<'_>) -> Poll<Option<u64>> {
        if self.a > self.limit {
            return Poll::Ready(None);
        }
        let current = self.a;
        (self.a, self.b) = (self.b, self.a + self.b);
        Poll::Ready(Some(current))
    }
    fn size_hint(&self) -> (usize, Option<usize>) {
        (0, None)
    }
}

#[tokio::main]
async fn main() {
    let events = order_events(3);
    let mut events = std::pin::pin!(events); // stream! streams are !Unpin: pin before calling next()
    while let Some(e) = events.next().await {
        println!("{e}");
    }
    let fib: Vec<u64> = Fibonacci { a: 0, b: 1, limit: 100 }.collect().await;
    println!("{fib:?}");
}
```

```console
$ cd conc
$ cargo run -q --bin write_streams
OrderPlaced #1
OrderPlaced #2
OrderPlaced #3
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89]
```

---

## 28. Async functions in traits

Since Rust 1.75, traits may contain `async fn` (and `-> impl Future` / `-> impl Trait`) methods, with **static dispatch**:

```rust
// file: conc/src/bin/async_trait_static.rs
use std::collections::HashMap;
use std::sync::Mutex;

pub trait OrderStore {
    async fn get(&self, id: u64) -> Option<String>;
    async fn put(&self, id: u64, customer: &str);
}

#[derive(Default)]
pub struct MemoryStore {
    data: Mutex<HashMap<u64, String>>,
}

impl OrderStore for MemoryStore {
    async fn get(&self, id: u64) -> Option<String> {
        self.data.lock().unwrap().get(&id).cloned()
    }
    async fn put(&self, id: u64, customer: &str) {
        self.data.lock().unwrap().insert(id, customer.to_owned());
    }
}

/// Generic code over the trait: monomorphized, no boxing, no allocation.
async fn copy_order(store: &impl OrderStore, from: u64, to: u64) -> bool {
    match store.get(from).await {
        Some(c) => {
            store.put(to, &c).await;
            true
        }
        None => false,
    }
}

#[tokio::main]
async fn main() {
    let store = MemoryStore::default();
    store.put(1, "ada").await;
    println!("copied: {}", copy_order(&store, 1, 2).await);
    println!("order 2: {:?}", store.get(2).await);
}
```

```console
$ cd conc
$ cargo run -q --bin async_trait_static
warning: use of `async fn` in public traits is discouraged as auto trait bounds cannot be specified
 --> src/bin/async_trait_static.rs:6:5
  |
6 |     async fn get(&self, id: u64) -> Option<String>;
  |     ^^^^^
  |
  = note: you can suppress this lint if you plan to use the trait only in your own code, or do not care about auto traits like `Send` on the `Future`
  = note: `#[warn(async_fn_in_trait)]` on by default
help: you can alternatively desugar to a normal `fn` that returns `impl Future` and add any desired bounds such as `Send`, but these cannot be relaxed without a breaking API change
  |
6 -     async fn get(&self, id: u64) -> Option<String>;
6 +     fn get(&self, id: u64) -> impl std::future::Future<Output = Option<String>> + Send;
  |

warning: use of `async fn` in public traits is discouraged as auto trait bounds cannot be specified
 --> src/bin/async_trait_static.rs:7:5
  |
7 |     async fn put(&self, id: u64, customer: &str);
  |     ^^^^^
  |
  = note: you can suppress this lint if you plan to use the trait only in your own code, or do not care about auto traits like `Send` on the `Future`
help: you can alternatively desugar to a normal `fn` that returns `impl Future` and add any desired bounds such as `Send`, but these cannot be relaxed without a breaking API change
  |
7 -     async fn put(&self, id: u64, customer: &str);
7 +     fn put(&self, id: u64, customer: &str) -> impl std::future::Future<Output = ()> + Send;
  |

copied: true
order 2: Some("ada")
```

The compiler warns about this public trait, though, and the warning points at the two real limitations:

1. **`Send` bounds**: the future returned by `get` has an anonymous type, and callers cannot require it to be `Send`. So generic code cannot `tokio::spawn` it.
2. **`dyn` compatibility**: a trait with `async fn` cannot be used as `dyn OrderStore`.

### Limitation 1: the future is not known to be `Send`

The `async_fn_in_trait` warning above is about this error:

```rust
// file: conc/async-errors/src/bin/trait_not_send.rs
// ❌ does not compile
pub trait OrderStore {
    async fn get(&self, id: u64) -> Option<String>;
}

pub fn spawn_lookup<S: OrderStore + Send + Sync + 'static>(store: std::sync::Arc<S>) {
    tokio::spawn(async move {
        let _ = store.get(1).await; // is this future Send? The trait does not say.
    });
}

fn main() {}
```

The examples that must fail to compile, and need Tokio, live in a second small package:

```toml
# file: conc/async-errors/Cargo.toml
[package]
name = "async-errors"
version = "0.1.0"
edition = "2024"

[dependencies]
tokio = { version = "1.54.1", features = ["full", "test-util"] }
```

```console
$ cd conc/async-errors
$ cargo build -q --bin trait_not_send
error: future cannot be sent between threads safely
   --> src/bin/trait_not_send.rs:8:5
    |
  8 | /     tokio::spawn(async move {
  9 | |         let _ = store.get(1).await; // is this future Send? The trait does not say.
 10 | |     });
    | |______^ future created by async block is not `Send`
    |
    = help: within `{async block@src/bin/trait_not_send.rs:8:18: 8:28}`, the trait `Send` is not implemented for `impl Future<Output = Option<String>>`
note: future is not `Send` as it awaits another future which is not `Send`
   --> src/bin/trait_not_send.rs:9:17
    |
  9 |         let _ = store.get(1).await; // is this future Send? The trait does not say.
    |                 ^^^^^^^^^^^^ await occurs here on type `impl Future<Output = Option<String>>`, which is not `Send`
note: required by a bound in `tokio::spawn`
   --> <any>/tokio-1.54.1/src/task/spawn.rs:176:21
    |
174 |     pub fn spawn<F>(future: F) -> JoinHandle<F::Output>
175 |     where
176 |         F: Future + Send + 'static,
    |                     ^^^^ required by this bound in `spawn`
help: `Send` can be made part of the associated future's guarantees for all implementations of `OrderStore::get`
    |
  4 -     async fn get(&self, id: u64) -> Option<String>;
  4 +     fn get(&self, id: u64) -> impl std::future::Future<Output = Option<String>> + Send;
    |

error: could not compile `async-errors` (bin "trait_not_send") due to 1 previous error
```

Three fixes, from most to least common:

- Declare the method with an explicit `Send` future: `fn get(&self, id: u64) -> impl Future<Output = Option<String>> + Send;`. Implementations can still be written as `async fn`.
- Use the `trait-variant` crate (from the Rust language team): `#[trait_variant::make(SendOrderStore: Send)]` generates a second trait whose futures are `Send`.
- Return type notation (`S: OrderStore<get(..): Send>`) would let the *caller* require it, but it is still unstable in Rust 1.100.

```rust
// file: conc/src/bin/async_trait_send.rs
use std::future::Future;
use std::sync::Arc;

// Fix A: spell out the Send bound in the trait
pub trait OrderStore: Send + Sync + 'static {
    fn get(&self, id: u64) -> impl Future<Output = Option<String>> + Send;
}

// Fix B: let trait-variant generate the Send version (`SendPriceList`) of a local trait
#[trait_variant::make(SendPriceList: Send)]
pub trait PriceList {
    async fn price(&self, sku: &str) -> u32;
}

struct Db;
impl OrderStore for Db {
    async fn get(&self, id: u64) -> Option<String> {
        // `async fn` in the impl is fine: the compiler checks this future really is Send
        tokio::task::yield_now().await;
        Some(format!("order {id} from Db"))
    }
}

struct Prices;
impl SendPriceList for Prices {
    async fn price(&self, sku: &str) -> u32 {
        sku.len() as u32 * 100
    }
}

fn spawn_lookup<S: OrderStore>(store: Arc<S>) -> tokio::task::JoinHandle<Option<String>> {
    tokio::spawn(async move { store.get(7).await })
}

fn spawn_price<P: SendPriceList + Sync + 'static>(p: Arc<P>) -> tokio::task::JoinHandle<u32> {
    tokio::spawn(async move { p.price("keyboard").await })
}

#[tokio::main]
async fn main() {
    println!("{:?}", spawn_lookup(Arc::new(Db)).await.unwrap());
    println!("{}", spawn_price(Arc::new(Prices)).await.unwrap());
}
```

```console
$ cd conc
$ cargo run -q --bin async_trait_send
Some("order 7 from Db")
800
```

### Limitation 2: `dyn` and async methods

A trait object needs one concrete return type per method, but each implementation of an `async fn` returns a different anonymous future type, possibly of a different size. So the trait is not *dyn compatible*:

```rust
// file: conc/errors/async_dyn.rs
// ❌ does not compile
trait Notifier {
    async fn notify(&self, order_id: u64);
}

fn all(_list: Vec<Box<dyn Notifier>>) {}

fn main() {}
```

```console
$ cd conc/errors
$ rustc --edition 2024 async_dyn.rs
error[E0038]: the trait `Notifier` is not dyn compatible
 --> async_dyn.rs:7:23
  |
7 | fn all(_list: Vec<Box<dyn Notifier>>) {}
  |                       ^^^^^^^^^^^^ `Notifier` is not dyn compatible
  |
note: for a trait to be dyn compatible it needs to allow building a vtable
      for more information, visit <https://doc.rust-lang.org/reference/items/traits.html#dyn-compatibility>
 --> async_dyn.rs:4:14
  |
3 | trait Notifier {
  |       -------- this trait is not dyn compatible...
4 |     async fn notify(&self, order_id: u64);
  |              ^^^^^^ ...because method `notify` is `async`
  = help: consider moving `notify` to another trait

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0038`.
```

The fix is to **box the future**: return `Pin<Box<dyn Future<Output = T> + Send + '_>>`, which has one type for all implementations. You can write it by hand, or let the `async-trait` crate rewrite `async fn` methods into exactly that:

```rust
// file: conc/src/bin/async_trait_dyn.rs
use std::future::Future;
use std::pin::Pin;

// By hand: a boxed future type
type BoxFuture<'a, T> = Pin<Box<dyn Future<Output = T> + Send + 'a>>;

trait Notifier: Send + Sync {
    fn notify<'a>(&'a self, order_id: u64) -> BoxFuture<'a, String>;
}

struct Email;
impl Notifier for Email {
    fn notify<'a>(&'a self, order_id: u64) -> BoxFuture<'a, String> {
        Box::pin(async move { format!("email sent for order {order_id}") })
    }
}

// With the async-trait crate: write async fn, get the boxed version generated
#[async_trait::async_trait]
trait Auditor: Send + Sync {
    async fn record(&self, event: &str) -> usize;
}

struct Log;
#[async_trait::async_trait]
impl Auditor for Log {
    async fn record(&self, event: &str) -> usize {
        tokio::task::yield_now().await;
        event.len()
    }
}

struct Sms {
    number: &'static str,
}
impl Notifier for Sms {
    fn notify<'a>(&'a self, order_id: u64) -> BoxFuture<'a, String> {
        Box::pin(async move { format!("sms to {} for order {order_id}", self.number) })
    }
}

#[tokio::main]
async fn main() {
    let notifiers: Vec<Box<dyn Notifier>> = vec![Box::new(Email), Box::new(Sms { number: "+39 555 0100" })];
    for n in &notifiers {
        println!("{}", n.notify(42).await);
    }
    let auditors: Vec<Box<dyn Auditor>> = vec![Box::new(Log)];
    println!("recorded {} bytes", auditors[0].record("OrderPlaced #42").await);
}
```

```console
$ cd conc
$ cargo run -q --bin async_trait_dyn
email sent for order 42
sms to +39 555 0100 for order 42
recorded 15 bytes
```

The cost is one heap allocation per call, which is negligible next to any real I/O. Which to choose:

| Need | Use |
|---|---|
| Generic code only (`impl Trait`, `T: Trait`), no spawning | Plain `async fn` in the trait |
| Generic code that spawns the futures | `-> impl Future<Output = T> + Send`, or `trait-variant` |
| `dyn Trait` (plugins, a `Vec` of different implementations, dependency injection) | `async-trait`, or boxed futures by hand; the `dynosaur` crate generates a `dyn`-compatible wrapper for a trait with plain `async fn` |

---

## 29. Async closures

Since Rust 1.85, closures can be `async`: `async |x| { ... }` (and `async move |x| ...`). They implement the new traits `AsyncFn`, `AsyncFnMut` and `AsyncFnOnce`, which you use as bounds just like `Fn`, `FnMut`, `FnOnce`:

```rust
async fn with_retry<F: AsyncFnMut() -> Result<T, E>, T, E>(attempts: u32, mut op: F) -> Result<T, E>
```

Before 1.85 the workaround was a normal closure returning an async block, `|| async { ... }`, with a bound like `F: FnMut() -> Fut, Fut: Future<Output = T>`. That works until the future needs to **borrow from the closure's captured state**: the future returned by `FnMut` cannot borrow from the closure itself. An async closure can, because `AsyncFnMut` lends the closure to the future it returns.

```rust
// file: conc/src/bin/async_closures.rs
use std::time::Duration;

/// Retry an async operation. The operation is an async closure that may mutate its captures.
async fn with_retry<T, E: std::fmt::Display>(attempts: u32, mut op: impl AsyncFnMut() -> Result<T, E>) -> Result<T, E> {
    let mut last = None;
    for attempt in 1..=attempts {
        match op().await {
            Ok(v) => return Ok(v),
            Err(e) => {
                println!("  attempt {attempt} failed: {e}");
                tokio::time::sleep(Duration::from_millis(5 * attempt as u64)).await;
                last = Some(e);
            }
        }
    }
    Err(last.unwrap())
}

/// Call an async callback for each order.
async fn for_each_order(ids: &[u64], f: impl AsyncFn(u64) -> String) -> Vec<String> {
    let mut out = Vec::new();
    for &id in ids {
        out.push(f(id).await);
    }
    out
}

#[tokio::main]
async fn main() {
    // The closure mutably borrows `calls` and the future borrows it across .await.
    let mut calls = 0;
    let result = with_retry(5, async || {
        calls += 1;
        tokio::task::yield_now().await;
        if calls < 3 { Err(format!("gateway timeout #{calls}")) } else { Ok(calls * 100) }
    })
    .await;
    println!("result {result:?} after {calls} calls");

    let prefix = String::from("order");
    let labels = for_each_order(&[1, 2], async |id| format!("{prefix}-{id}")).await;
    println!("{labels:?}");
}
```

```console
$ cd conc
$ cargo run -q --bin async_closures
  attempt 1 failed: gateway timeout #1
  attempt 2 failed: gateway timeout #2
result Ok(300) after 3 calls
["order-1", "order-2"]
```

The same retry written with the old `FnMut() -> Fut` style does not compile, because the returned future would borrow `calls`, which belongs to the closure:

```rust
// file: conc/async-errors/src/bin/old_closure.rs
// ❌ does not compile
use std::future::Future;

async fn with_retry<T, E, F, Fut>(attempts: u32, mut op: F) -> Result<T, E>
where
    F: FnMut() -> Fut,
    Fut: Future<Output = Result<T, E>>,
{
    let mut last = None;
    for _ in 0..attempts {
        match op().await {
            Ok(v) => return Ok(v),
            Err(e) => last = Some(e),
        }
    }
    Err(last.unwrap())
}

#[tokio::main]
async fn main() {
    let mut calls = 0;
    let r: Result<u32, String> = with_retry(3, || async {
        calls += 1;
        if calls < 3 { Err("fail".into()) } else { Ok(calls) }
    })
    .await;
    println!("{r:?}");
}
```

```console
$ cd conc/async-errors
$ cargo build -q --bin old_closure
error: captured variable cannot escape `FnMut` closure body
  --> src/bin/old_closure.rs:23:51
   |
22 |       let mut calls = 0;
   |           --------- variable defined here
23 |       let r: Result<u32, String> = with_retry(3, || async {
   |  _________________________________________________-_^
   | |                                                 |
   | |                                                 inferred to be a `FnMut` closure
24 | |         calls += 1;
   | |         ----- variable captured here
25 | |         if calls < 3 { Err("fail".into()) } else { Ok(calls) }
26 | |     })
   | |_____^ returns an `async` block that contains a reference to a captured variable, which then escapes the closure body
   |
   = note: `FnMut` closures only have access to their captured variables while they are executing...
   = note: ...therefore, they cannot allow references to captured variables to escape

error: could not compile `async-errors` (bin "old_closure") due to 1 previous error
```

---

## 30. Testing async code

`#[tokio::test]` turns an `async fn` test into a normal test with its own **current-thread** runtime (use `#[tokio::test(flavor = "multi_thread", worker_threads = 2)]` to test real parallelism). With the `test-util` feature, `start_paused = true` freezes Tokio's clock: when every task is waiting on a timer, the runtime **jumps** the clock forward to the next timer instead of really sleeping. Tests of timeouts, retries and intervals then run in microseconds and are deterministic. Testing in general is in [guide 04](04-cargo-tooling-testing.md).

```rust
// file: conc/tests/async_tests.rs
use std::time::Duration;
use tokio::time::{self, Instant, timeout};

async fn retry_with_backoff(fail_times: u32) -> (u32, Duration) {
    let start = Instant::now();
    let mut delay = Duration::from_secs(1);
    for attempt in 0.. {
        if attempt >= fail_times {
            return (attempt, start.elapsed());
        }
        time::sleep(delay).await;
        delay *= 2;
    }
    unreachable!()
}

#[tokio::test]
async fn basic_async_test() {
    let v = tokio::spawn(async { 21 * 2 }).await.unwrap();
    assert_eq!(v, 42);
}

#[tokio::test(start_paused = true)]
async fn backoff_takes_15_virtual_seconds() {
    let real = std::time::Instant::now();
    let (attempts, elapsed) = retry_with_backoff(4).await; // sleeps 1 + 2 + 4 + 8 seconds
    assert_eq!(attempts, 4);
    assert_eq!(elapsed, Duration::from_secs(15)); // exact: the clock is virtual
    assert!(real.elapsed() < Duration::from_secs(1)); // but no real waiting happened
}

#[tokio::test(start_paused = true)]
async fn timeout_fires_deterministically() {
    let slow = time::sleep(Duration::from_secs(3600));
    assert!(timeout(Duration::from_secs(30), slow).await.is_err());
}

#[tokio::test(start_paused = true)]
async fn manual_clock_control() {
    let mut ticker = time::interval(Duration::from_secs(10));
    ticker.tick().await; // immediate
    let t = tokio::spawn(async move {
        ticker.tick().await;
        "ticked"
    });
    time::advance(Duration::from_secs(10)).await; // move the clock by hand
    assert_eq!(t.await.unwrap(), "ticked");
}

#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
async fn runs_on_the_multi_thread_runtime() {
    let flavor = tokio::runtime::Handle::current().runtime_flavor();
    assert_eq!(flavor, tokio::runtime::RuntimeFlavor::MultiThread);
}
```

```console
$ cd conc
$ cargo test -q --test async_tests
...
running 5 tests
.....
test result: ok. 5 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
```

---

## 31. Common async pitfalls, demonstrated

### Holding a `std::sync::MutexGuard` across `.await`

`std::sync::MutexGuard` is not `Send`. If a guard is alive at an `.await`, it becomes part of the future's state, the future is not `Send`, and `tokio::spawn` refuses it. The error message explains exactly that:

```rust
// file: conc/async-errors/src/bin/guard_across_await.rs
// ❌ does not compile
use std::sync::{Arc, Mutex};

async fn save(_v: u64) {}

#[tokio::main]
async fn main() {
    let total = Arc::new(Mutex::new(0u64));
    let t = Arc::clone(&total);
    tokio::spawn(async move {
        let mut guard = t.lock().unwrap();
        *guard += 1;
        save(*guard).await; // the guard is still alive here
    });
}
```

```console
$ cd conc/async-errors
$ cargo build -q --bin guard_across_await
error: future cannot be sent between threads safely
   --> src/bin/guard_across_await.rs:11:5
    |
 11 | /     tokio::spawn(async move {
 12 | |         let mut guard = t.lock().unwrap();
 13 | |         *guard += 1;
 14 | |         save(*guard).await; // the guard is still alive here
 15 | |     });
    | |______^ future created by async block is not `Send`
    |
    = help: within `{async block@src/bin/guard_across_await.rs:11:18: 11:28}`, the trait `Send` is not implemented for `std::sync::MutexGuard<'_, u64>`
note: future is not `Send` as this value is used across an await
   --> src/bin/guard_across_await.rs:14:22
    |
 12 |         let mut guard = t.lock().unwrap();
    |             --------- has type `std::sync::MutexGuard<'_, u64>` which is not `Send`
 13 |         *guard += 1;
 14 |         save(*guard).await; // the guard is still alive here
    |                      ^^^^^ await occurs here, with `mut guard` maybe used later
note: required by a bound in `tokio::spawn`
   --> <any>/tokio-1.54.1/src/task/spawn.rs:176:21
    |
174 |     pub fn spawn<F>(future: F) -> JoinHandle<F::Output>
175 |     where
176 |         F: Future + Send + 'static,
    |                     ^^^^ required by this bound in `spawn`

error: could not compile `async-errors` (bin "guard_across_await") due to 1 previous error
```

Even where it compiles (on a `LocalSet`, or with a `Send` guard such as `parking_lot`'s with the `send_guard` feature), holding a blocking lock across `.await` is a bug: another task on the same thread that wants the lock blocks the thread forever, a deadlock. Fixes:

```rust
// file: conc/src/bin/guard_fixed.rs
use std::sync::{Arc, Mutex};

async fn save(v: u64) -> u64 {
    tokio::task::yield_now().await;
    v
}

#[tokio::main]
async fn main() {
    let total = Arc::new(Mutex::new(0u64));

    // Fix 1: end the guard's scope before the .await
    let t = Arc::clone(&total);
    let a = tokio::spawn(async move {
        let value = {
            let mut guard = t.lock().unwrap();
            *guard += 1;
            *guard
        }; // guard dropped here
        save(value).await
    });

    // Fix 2: tokio::sync::Mutex when the lock really must span the .await
    let shared = Arc::new(tokio::sync::Mutex::new(0u64));
    let s = Arc::clone(&shared);
    let b = tokio::spawn(async move {
        let mut guard = s.lock().await;
        *guard += 10;
        save(*guard).await // allowed: tokio's guard is Send and yields while waiting
    });
    println!("{} {}", a.await.unwrap(), b.await.unwrap());
}
```

```console
$ cd conc
$ cargo run -q --bin guard_fixed
1 10
```

`drop(guard)` before the `.await` does **not** always help: the compiler's analysis of which values live across an `.await` is scope-based, so an explicit inner block `{ ... }` is the reliable fix.

### `Rc` (or another `!Send` value) across `.await` in a spawned task

```rust
// file: conc/async-errors/src/bin/rc_across_await.rs
// ❌ does not compile
use std::rc::Rc;

#[tokio::main]
async fn main() {
    tokio::spawn(async {
        let cache = Rc::new(vec![1, 2, 3]);
        tokio::task::yield_now().await;
        println!("{}", cache.len());
    });
}
```

```console
$ cd conc/async-errors
$ cargo build -q --bin rc_across_await
error: future cannot be sent between threads safely
   --> src/bin/rc_across_await.rs:7:5
    |
  7 | /     tokio::spawn(async {
  8 | |         let cache = Rc::new(vec![1, 2, 3]);
  9 | |         tokio::task::yield_now().await;
 10 | |         println!("{}", cache.len());
 11 | |     });
    | |______^ future created by async block is not `Send`
    |
    = help: within `{async block@src/bin/rc_across_await.rs:7:18: 7:23}`, the trait `Send` is not implemented for `Rc<Vec<i32>>`
note: future is not `Send` as this value is used across an await
   --> src/bin/rc_across_await.rs:9:34
    |
  8 |         let cache = Rc::new(vec![1, 2, 3]);
    |             ----- has type `Rc<Vec<i32>>` which is not `Send`
  9 |         tokio::task::yield_now().await;
    |                                  ^^^^^ await occurs here, with `cache` maybe used later
note: required by a bound in `tokio::spawn`
   --> <any>/tokio-1.54.1/src/task/spawn.rs:176:21
    |
174 |     pub fn spawn<F>(future: F) -> JoinHandle<F::Output>
175 |     where
176 |         F: Future + Send + 'static,
    |                     ^^^^ required by this bound in `spawn`

error: could not compile `async-errors` (bin "rc_across_await") due to 1 previous error
```

Fix: `Arc`, or keep the `Rc` out of the `.await` span, or run the task on a `LocalSet` ([section 19](#19-tokio-runtimes-and-tasks)).

### Starting a runtime inside a runtime, and spawning outside one

Calling `Runtime::block_on` (or creating a runtime and dropping it) inside async code panics, because it would block a worker thread. Calling `tokio::spawn` from a plain thread with no runtime panics too:

```rust
// file: conc/src/bin/runtime_panics.rs
fn main() {
    // 1. tokio::spawn with no runtime around
    let r = std::panic::catch_unwind(|| {
        tokio::spawn(async {});
    });
    println!("spawn outside a runtime panicked: {}", r.is_err());

    // 2. block_on inside a runtime
    let rt = tokio::runtime::Runtime::new().unwrap();
    let r = rt.block_on(async {
        tokio::spawn(async {
            let inner = tokio::runtime::Runtime::new().unwrap();
            inner.block_on(async { 1 })
        })
        .await
    });
    println!("nested block_on panicked: {}", r.unwrap_err().is_panic());
}
```

```console
$ cd conc
$ cargo run -q --bin runtime_panics

thread 'main' (<any>) panicked at src/bin/runtime_panics.rs:5:9:
there is no reactor running, must be called from the context of a Tokio 1.x runtime
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
spawn outside a runtime panicked: true

thread 'tokio-rt-worker' (<any>) panicked at <any>/tokio-1.54.1/src/runtime/scheduler/multi_thread/mod.rs:89:9:
Cannot start a runtime from within a runtime. This happens because a function (like `block_on`) attempted to block the current thread while the thread is being used to drive asynchronous tasks. If you are in an async function, use `.await` on the future instead of blocking on it.
nested block_on panicked: true
```

Inside async code, just `.await` the future. In synchronous code called from async code, use `tokio::runtime::Handle::current()` plus `spawn` and a channel, or `block_in_place` + `Handle::block_on` on the multi-thread runtime.

### The rest of the list

- **Blocking the runtime** with CPU work, `std::thread::sleep` or synchronous I/O: measured in [section 24](#24-blocking-and-cpu-heavy-work-in-async-code).
- **Forgetting `.await`**: the future never runs; the `unused_must_use` warning shown in [section 14](#14-async-the-model) catches most cases. Clippy's `let_underscore_future` catches `let _ = fut;`.
- **Non-cancellation-safe code in `select!`**: [section 21](#21-cancellation-and-cancellation-safety).
- **Unbounded concurrency**: spawning one task per input item with no limit (100,000 HTTP requests at once). Bound it with a `Semaphore`, `buffer_unordered(n)`, or a fixed pool of worker tasks reading a bounded channel.
- **Unbounded channels** hide overload until memory runs out; prefer bounded ones.
- **Holding `watch::Ref`, `RefCell` borrows or `DashMap` guards across `.await`**: they block other users (and are often `!Send`). Clone the value out first.
- **`tokio::spawn` for every small thing**: tasks are cheap, but `join!`/`select!` inside one task is cheaper and allows borrowing. Spawn when you need parallelism or a detached lifetime.
- **Expecting a task to stop when its `JoinHandle` is dropped**: it does not; call `abort()` or use a `JoinSet` or a `CancellationToken`.
- **Large futures**: a deeply nested `async fn` with big locals can produce futures of many kilobytes, copied on every move. `Box::pin` the big inner futures (Clippy's `large_futures` lint helps).

---

## 32. Comparison with Go, C# and Java

The four languages solve the same problem (many concurrent operations, few threads) in different ways. The code snippets in this section are for comparison only and were not run.

| | Rust (async + Tokio) | Go | C# / .NET | Java 21+ |
|---|---|---|---|---|
| Unit of concurrency | Task: a future (state machine) polled by a runtime | Goroutine: a green thread with a growable stack (starts at a few KB) | `Task`: a heap-allocated state machine driven by the thread pool | Virtual thread: a JVM-scheduled thread whose stack is moved to the heap when it blocks |
| Syntax | `async fn` / `.await`, explicit | None: every function can block; the runtime parks the goroutine | `async Task<T>` / `await`, explicit | None: ordinary blocking code (`Thread.ofVirtual()`, `Executors.newVirtualThreadPerTaskExecutor()`) |
| "Function coloring" (async and sync functions differ) | Yes | No | Yes | No |
| Runtime | A library you choose (Tokio, smol, embassy); none in `std` | Built into the language | Built into .NET | Built into the JVM |
| Starts running when | First polled (lazy) | `go f()` (immediately) | Called (eager: runs until the first incomplete `await`) | `start()` |
| Cancellation | Drop the future: immediate, at any `.await` | Cooperative via `context.Context` | Cooperative via `CancellationToken` | Cooperative via `interrupt()` / structured concurrency scopes |
| Preemption | None: a task runs until its next `.await` | Yes (asynchronous preemption since Go 1.14) | None inside a task; the OS preempts threads | Virtual threads yield when they block; CPU-bound ones keep their carrier thread |
| Data-race safety | Compile time (`Send`/`Sync`) | Run time only (`-race` detector) | None (runtime checks only for some types) | None (the Java memory model defines races, does not prevent them) |
| Memory per idle task | Exactly the future's size (often hundreds of bytes) | ≥ 2 KB stack (grows) | A few hundred bytes + captured state | Grows with the stack depth at the blocking point |
| Channels | `tokio::sync::mpsc` etc. (library) | Built in: `chan`, `select` | `System.Threading.Channels` | `BlockingQueue` (works with virtual threads) |
| Structured concurrency | `JoinSet`, `TaskTracker`, scoped `join!` | `errgroup`, `WaitGroup` | `Task.WhenAll` | `StructuredTaskScope` (a preview API since Java 21; check your JDK) |

The same "fetch two things concurrently, with a timeout" in each:

```rust
// Rust
let res = tokio::time::timeout(Duration::from_secs(2), async {
    tokio::try_join!(fetch_user(id), fetch_orders(id))
}).await;
```

```go
// Go
ctx, cancel := context.WithTimeout(ctx, 2*time.Second)
defer cancel()
g, ctx := errgroup.WithContext(ctx)
var user User; var orders []Order
g.Go(func() (err error) { user, err = fetchUser(ctx, id); return })
g.Go(func() (err error) { orders, err = fetchOrders(ctx, id); return })
err := g.Wait()
```

```csharp
// C#
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(2));
var userTask = FetchUserAsync(id, cts.Token);
var ordersTask = FetchOrdersAsync(id, cts.Token);
await Task.WhenAll(userTask, ordersTask);
```

```java
// Java 21+ (virtual threads)
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<User> user = executor.submit(() -> fetchUser(id));
    Future<List<Order>> orders = executor.submit(() -> fetchOrders(id));
    var u = user.get(2, TimeUnit.SECONDS);
    var o = orders.get(2, TimeUnit.SECONDS);
}
```

What follows from the design:

- **Rust's cancellation is the strongest and the sharpest**: a timeout really stops the work at the next `.await`, with no cooperation needed, which is also why cancellation safety ([section 21](#21-cancellation-and-cancellation-safety)) is a Rust-specific concern. In Go, C# and Java, code that ignores its context or token keeps running.
- **Blocking is a bug in Rust and C# async code**, and normal in Go and Java virtual threads, whose runtimes park the blocked goroutine or virtual thread. (Java virtual threads can still *pin* their carrier thread inside some native calls; since Java 24, `synchronized` no longer pins.)
- **Rust has no hidden allocations or GC for tasks**, which is why the same model runs on microcontrollers (embassy). The price is `Pin`, `Send` bounds on futures, and function coloring.
- **Coming from C#**: `Task` ≈ a spawned `JoinHandle`, not an `async fn` call; an unawaited Rust future does nothing. `ConfigureAwait` has no equivalent (there is no synchronization context). `CancellationToken` ≈ `tokio_util::sync::CancellationToken`.
- **Coming from Go**: `go f()` ≈ `tokio::spawn(f())`; `chan` ≈ `tokio::sync::mpsc` (or `crossbeam-channel` with threads); `select` ≈ `tokio::select!`; `sync.WaitGroup` ≈ `TaskTracker` or `JoinSet`; `context.Context` ≈ `CancellationToken` + `tokio::time::timeout`.
- **Coming from Java**: platform threads ≈ `std::thread`; `ExecutorService` ≈ a Rayon pool or Tokio runtime; `CompletableFuture` ≈ a spawned task's `JoinHandle`; `ConcurrentHashMap` ≈ `DashMap`; `AtomicLong` ≈ `AtomicU64` (with explicit orderings instead of `volatile` semantics); `synchronized` ≈ `Mutex<T>` owning the data.

---

## 33. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Keeping a `Sender` alive in the receiving thread | `for msg in rx` never ends; program hangs at exit | `drop(tx)` after cloning senders for the producers |
| Capturing a local in `thread::spawn` | E0373 *closure may outlive the current function* | `move`, `Arc`, or `thread::scope` |
| `Rc` / `RefCell` shared with threads | E0277 *cannot be sent / shared between threads safely* | `Arc` / `Mutex`, `RwLock`, atomics |
| Lock taken in a `match`/`if let`/`while let` scrutinee | Second lock in the body deadlocks; workers run one at a time | Bind the result to a variable first so the guard drops at the `;` |
| Two locks taken in different orders | Program hangs under load | Global lock order, one lock, or message passing |
| `lock().unwrap()` after a panic in another thread | `PoisonError` panic cascades | Fix the panic; recover with `into_inner()` where the data can be repaired; or `parking_lot` |
| Wrong atomic ordering (`Relaxed` for a "ready" flag) | Rare wrong values, mostly on ARM | `Release` store + `Acquire` load; `SeqCst` for store-then-load protocols |
| Split read and write of an atomic (`load` then `store`) | Lost updates | `fetch_add`, `compare_exchange`, `try_update` |
| `Condvar::wait` without a loop | Spurious wake-ups, lost notifications | `wait_while`, and change the condition while holding the mutex |
| Rayon for tiny workloads | Parallel version slower than sequential | Measure; increase work per item (`with_min_len`, chunks) |
| Calling an `async fn` without `.await` | Nothing happens; `unused_must_use` warning | `.await` it, or spawn it |
| Blocking in async code (`std::thread::sleep`, sync I/O, heavy CPU) | Other tasks stall; latency spikes | `tokio::time::sleep`, `spawn_blocking`, Rayon + `oneshot` |
| `std::sync::MutexGuard` held across `.await` | *future cannot be sent between threads safely*; or deadlocks | Scope the guard in a block; `tokio::sync::Mutex` if needed |
| Non-cancel-safe future in a `select!` loop | Lost messages or partial reads | Keep the future outside the loop (`pin!`), or use cancel-safe calls only |
| Dropping a `JoinHandle` expecting cancellation | Task keeps running | `abort()`, `JoinSet`, `CancellationToken` |
| `Runtime::block_on` inside async code | Panic *Cannot start a runtime from within a runtime* | `.await` instead; `Handle::current()` from sync code |
| `tokio::spawn` outside a runtime | Panic *there is no reactor running* | Call from inside `#[tokio::main]` / `block_on`, or `Runtime::spawn` |
| Generic code spawning `T::method()` of a trait with `async fn` | *future cannot be sent between threads safely* | `-> impl Future<Output = _> + Send` in the trait, or `trait-variant` |
| `dyn Trait` with `async fn` | E0038 *not dyn compatible* | `async-trait`, boxed futures, `dynosaur` |
| `|| async { ... }` closure mutating its captures | *captured variable cannot escape `FnMut` closure body* | `async || { ... }` with `AsyncFnMut` (Rust 1.85+) |
| `thread_local!` for per-request data in async code | Values leak between requests, or vanish after an `.await` | `tokio::task_local!` or `tracing` spans |
| Unbounded spawning or unbounded channels | Memory grows until the process is killed | `Semaphore`, `buffer_unordered(n)`, bounded `mpsc` |
| Recursive `async fn` | E0733 *recursion in an async fn requires boxing* | `Box::pin(recursive_call(..)).await` |

---

## 34. Cheat sheet

```rust
// ---------- Threads ----------
let h = std::thread::spawn(move || work());           // F: Send + 'static
let v = h.join().unwrap();                            // Err if the thread panicked
std::thread::Builder::new().name("w".into()).stack_size(8 << 20).spawn(f)?;
std::thread::scope(|s| { s.spawn(|| use_borrowed(&data)); });   // borrows allowed
thread_local! { static X: Cell<u32> = const { Cell::new(0) }; }
std::thread::available_parallelism()?;

// ---------- Channels ----------
let (tx, rx) = std::sync::mpsc::channel();            // unbounded, one consumer
let (tx, rx) = std::sync::mpsc::sync_channel(16);     // bounded (0 = rendezvous)
let (tx, rx) = crossbeam_channel::bounded(16);        // many consumers, select!

// ---------- Shared state ----------
let m = Arc::new(Mutex::new(0)); *m.lock().unwrap() += 1;
let rw = RwLock::new(cfg); rw.read().unwrap(); rw.write().unwrap();
let (lock, cv) = (Mutex::new(q), Condvar::new()); cv.wait_while(lock.lock().unwrap(), |q| q.is_empty());
static CACHE: LazyLock<Map> = LazyLock::new(build); static ONCE: OnceLock<T> = OnceLock::new();
COUNTER.fetch_add(1, Ordering::Relaxed);              // counters
READY.store(true, Ordering::Release); READY.load(Ordering::Acquire);   // publish / consume

// ---------- Rayon ----------
v.par_iter().map(f).sum::<u64>(); v.par_sort_unstable(); rayon::join(a, b);
ThreadPoolBuilder::new().num_threads(4).build()?.install(|| ...);

// ---------- Futures by hand ----------
impl Future for F { type Output = T; fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<T> { .. } }
cx.waker().clone() /* store it */; waker.wake();      // "poll me again"
let mut f = std::pin::pin!(fut); f.as_mut().poll(&mut cx); Box::pin(fut);

// ---------- Tokio ----------
#[tokio::main] async fn main() {}                     // multi-thread runtime
#[tokio::main(flavor = "current_thread")]             // one thread
let h = tokio::spawn(fut); h.await?; h.abort();       // Send + 'static
let mut set = JoinSet::new(); set.spawn(fut); while let Some(r) = set.join_next().await {}
let (a, b) = tokio::join!(fa, fb); tokio::try_join!(fa, fb)?;
tokio::select! { v = fa => .., _ = token.cancelled() => .., }
tokio::time::timeout(Duration::from_secs(1), fut).await;     // Err(Elapsed)
tokio::task::spawn_blocking(|| blocking_call()).await?;
let (tx, mut rx) = tokio::sync::mpsc::channel(64); tx.send(v).await?; rx.recv().await;
let (tx, rx) = tokio::sync::oneshot::channel(); tx.send(v); rx.await?;
let (tx, _) = tokio::sync::broadcast::channel(16); let mut rx = tx.subscribe();
let (tx, mut rx) = tokio::sync::watch::channel(init); rx.changed().await?; *rx.borrow();
let sem = Arc::new(Semaphore::new(10)); let _p = sem.acquire_owned().await?;
let token = CancellationToken::new(); token.child_token(); token.cancel();
let tracker = TaskTracker::new(); tracker.spawn(fut); tracker.close(); tracker.wait().await;

// ---------- Streams ----------
use futures::StreamExt; stream::iter(xs).map(f).buffer_unordered(8).collect::<Vec<_>>().await;
while let Some(x) = stream.next().await {}

// ---------- Async traits and closures ----------
trait T { fn get(&self) -> impl Future<Output = u32> + Send; }   // spawn-friendly
#[async_trait::async_trait] trait D { async fn get(&self) -> u32; }   // dyn-friendly
async fn retry(f: impl AsyncFnMut() -> Result<u32, E>) {}
```

| I want to... | Use |
|---|---|
| Run CPU work on all cores | Rayon (`par_iter`, `join`) |
| Run a few long-lived background jobs | `std::thread::spawn` + channels |
| Borrow local data from threads | `thread::scope` |
| Handle thousands of connections | Tokio tasks |
| Call blocking code from async | `spawn_blocking` |
| Call async code from sync code | `Runtime::block_on` (outside any runtime) |
| Limit concurrency | `Semaphore`, `buffer_unordered`, a worker pool on a bounded channel |
| Stop everything cleanly | `CancellationToken` + `TaskTracker` + signal handling |

---

## 35. Official references

- The Rust Book, *Fearless Concurrency*: https://doc.rust-lang.org/book/ch16-00-concurrency.html ; *Async and Await*: https://doc.rust-lang.org/book/ch17-00-async-await.html
- `std::thread`: https://doc.rust-lang.org/std/thread/ ; `std::sync`: https://doc.rust-lang.org/std/sync/ ; `std::sync::atomic`: https://doc.rust-lang.org/std/sync/atomic/
- The Rustonomicon, concurrency and atomics: https://doc.rust-lang.org/nomicon/concurrency.html and https://doc.rust-lang.org/nomicon/atomics.html
- *Rust Atomics and Locks* by Mara Bos (free online): https://marabos.nl/atomics/
- `std::future::Future`: https://doc.rust-lang.org/std/future/trait.Future.html ; `std::pin`: https://doc.rust-lang.org/std/pin/ ; `std::task`: https://doc.rust-lang.org/std/task/
- Asynchronous Programming in Rust (the async book): https://rust-lang.github.io/async-book/
- Tokio tutorial: https://tokio.rs/tokio/tutorial ; API: https://docs.rs/tokio/1.54.1/tokio/ ; topics (bridging with sync code, shutdown, tracing): https://tokio.rs/tokio/topics
- tokio-util (`CancellationToken`, `TaskTracker`, codecs): https://docs.rs/tokio-util/0.7.20/tokio_util/ ; tokio-stream: https://docs.rs/tokio-stream/0.1.19/tokio_stream/
- futures: https://docs.rs/futures/0.3.34/futures/
- Rayon: https://docs.rs/rayon/1.12.0/rayon/ ; crossbeam-channel: https://docs.rs/crossbeam-channel/0.5.17/crossbeam_channel/ ; parking_lot: https://docs.rs/parking_lot/0.13.0/parking_lot/ ; DashMap: https://docs.rs/dashmap/6.2.1/dashmap/
- pin-project-lite: https://docs.rs/pin-project-lite/0.2.19/pin_project_lite/ ; async-stream: https://docs.rs/async-stream/0.3.6/async_stream/
- Async fn in traits (announcement): https://blog.rust-lang.org/2023/12/21/async-fn-rpit-in-traits/ ; trait-variant: https://docs.rs/trait-variant/0.1.3/trait_variant/ ; async-trait: https://docs.rs/async-trait/0.1.92/async_trait/
- Async closures (Rust 1.85 announcement): https://blog.rust-lang.org/2025/02/20/Rust-1.85.0/
- loom (testing concurrent code): https://docs.rs/loom/
- Rust release notes (for version-specific facts in this guide): https://github.com/rust-lang/rust/blob/master/RELEASES.md
