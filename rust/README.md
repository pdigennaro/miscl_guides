# Rust Reference

A reference series for Rust: the language from first principles to its advanced corners, the standard library, Cargo and testing, concurrency and async, unsafe code and macros, performance and low-level work, web services, command-line and systems tools, and idiomatic design.
It replaces the earlier single-file *Complete Rust Guide*: everything that guide covered is here, explained in more depth, with more examples, and with every example compiled and run.

## Reading order

| # | Guide | Read it when you… |
|---|---|---|
| 01 | [Language basics and ownership](01-language-basics-and-ownership.md) | start with Rust: installing it, Cargo basics, variables, types, functions, control flow, and the heart of the language: ownership, borrowing, slices, structs, enums and pattern matching, modules |
| 02 | [Traits, generics and lifetimes](02-traits-generics-lifetimes.md) | build abstractions: generics, traits (default methods, associated types, blanket impls, operator overloading), trait objects and dynamic dispatch, lifetimes in depth, closures, iterators, advanced types, const generics |
| 03 | [Standard library: collections, errors and I/O](03-std-collections-errors-io.md) | use `std` well: collections, strings and text, error handling (`Result`, `?`, custom errors, `thiserror`, `anyhow`), smart pointers and interior mutability, files and I/O, processes, environment, time |
| 04 | [Cargo, tooling and testing](04-cargo-tooling-testing.md) | set up or fix a project: Cargo in depth (workspaces, features, profiles, build scripts), Clippy and rustfmt, unit/integration/doc tests, property and snapshot tests, benchmarks, documentation, debugging, CI, cross-compilation, publishing |
| 05 | [Concurrency and async](05-concurrency-and-async.md) | run work in parallel or concurrently: threads, `Send`/`Sync`, channels, locks and atomics, Rayon, async/await and futures, `Pin`, Tokio in depth, cancellation, streams, async traits |
| 06 | [Unsafe Rust, FFI and macros](06-unsafe-ffi-macros.md) | leave the safe subset or extend the language: `unsafe` and undefined behavior, Miri, raw pointers, FFI with C (both directions, bindgen, cbindgen), inline assembly, declarative and procedural macros, allocators, panics |
| 07 | [Performance and low-level Rust](07-performance-and-low-level.md) | make code fast or small: profiling and benchmarking, memory layout, SIMD, avoiding allocations, `no_std`, embedded Rust, WebAssembly |
| 08 | [Web and services](08-web-and-services.md) | build back ends: Serde, Axum and Tower, request handling and errors, `tracing`, configuration, SQLx with PostgreSQL, HTTP clients (`reqwest`), gRPC with Tonic, testing services, containers; ends with the orders service |
| 09 | [CLI and systems programming](09-cli-and-systems-programming.md) | build command-line and systems tools: Clap, file-system work, processes and signals, terminal UIs (Ratatui), networking with `std::net` and Tokio, serialization formats, cross-platform concerns |
| 10 | [Idioms, design and troubleshooting](10-idioms-design-troubleshooting.md) | write idiomatic, maintainable Rust: design patterns, API guidelines, structuring larger programs, the most common compiler errors and how to fix them, editions and what changed release by release, the ecosystem map with a tour of more libraries (GUI with egui and Iced, Bevy's ECS, PyO3, Polars, nom, rusqlite and more) |

Suggested paths:

- **New to Rust**: 01 → 02 → 03 → 04, then pick by need.
- **Back-end developer**: 01 → 02 → 03 → 05 → 08.
- **Systems or embedded**: 01 → 02 → 06 → 07 → 09.
- **Coming from C++, Java, C# or Go**: 01 (ownership) → 02 → 10; the guides note equivalents where they help.

## Conventions used in every guide

- **Baseline (snapshot, December 2026)**: stable Rust **1.100** (examples were run with 1.100.1), **edition 2024**. Crate versions are pinned in every `Cargo.toml` and were the latest stable releases in December 2026.
- **Every example was run.** Every source block with a `// file:` or `# file:` header was built with Cargo and run, and the `console` blocks show the real output. Code that is intentionally broken (to show a compiler error) is marked `// ❌` and its real compiler message is shown.
- **Structure**: each guide has a table of contents, numbered sections, *Common pitfalls* (pitfall / symptom / fix), a *Cheat sheet* and *Official references*.
- **Running example**: from guide 03 onwards, larger examples use a small **orders service**: `Order`, `OrderItem`, `OrderStatus` (`New`, `Paid`, `Shipped`, `Cancelled`), `CreateOrderRequest`, `OrderResponse` and an `OrderPlaced` event, the same domain as the [Java](../java/README.md) and [.NET](../dotnet/README.md) series.

## Quick start

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh   # installs rustup, cargo, rustc
cargo new hello && cd hello
cargo run
```
