# Cargo, tooling and testing

Rust's tooling is one of its strengths: one official build tool and package manager (Cargo), one toolchain installer (rustup), one formatter (rustfmt), one linter (Clippy), one documentation generator (rustdoc) and a test runner built into the compiler. Because everybody uses the same tools, any Rust project looks familiar: `cargo build`, `cargo test`, `cargo doc` work everywhere. This guide covers those tools in depth, for setting up a new project or fixing an existing one: Cargo's manifest, dependency resolution, the lock file, workspaces, features, profiles, build scripts and configuration; rustup, rustfmt and Clippy; every kind of test (unit, integration, doc, property-based, snapshot, with mocks) plus nextest, benchmarks and coverage; documentation; debugging; cross-compilation including a static musl binary and an ARM64 build run under QEMU; CI; publishing; and supply-chain checks.

The language itself is in guides [01](01-language-basics-and-ownership.md) and [02](02-traits-generics-lifetimes.md), the standard library in [guide 03](03-std-collections-errors-io.md). Profiling and performance work (flame graphs, `cargo bloat`, PGO) is in [guide 07](07-performance-and-low-level.md); Miri and sanitizers for `unsafe` code in [guide 06](06-unsafe-ffi-macros.md); testing web services and containers in [guide 08](08-web-and-services.md).

> **Every example was run.** Each file starts with a `// file:` or `# file:` comment. The `console` blocks show the real commands and their real output, produced with Rust **1.100.1** (Cargo 1.100.1, edition 2024) on x86-64 Linux. A line `...` in an output stands for lines that were left out, and `<any>` marks a part that changes from run to run or from machine to machine (timings, hashes in file names, absolute paths). Cargo prints its progress lines (`Compiling`, `Finished`, `Running`) to stderr; the blocks show them where they matter and use `-q` elsewhere.

Versions used (the latest stable releases in December 2026): crates `semver` 1.0.28, `serde` 1.0.230, `serde_json` 1.0.157, `itoa` 1.0.19, `tempfile` 3.27.0, `rstest` 0.29.1, `proptest` 1.12.0, `insta` 1.49.0, `mockall` 0.15.0, `criterion` 0.8.2; tools `cargo-nextest` 0.9.152, `cargo-llvm-cov` 0.9.4, `cargo-insta` 1.49.0, `cargo-deny` 0.22.3.

## Table of Contents

1. [The toolchain at a glance](#1-the-toolchain-at-a-glance)
2. [Packages, crates and targets](#2-packages-crates-and-targets)
3. [The manifest: `[package]` and friends](#3-the-manifest-package-and-friends)
4. [Dependencies and version requirements](#4-dependencies-and-version-requirements)
5. [`Cargo.lock`, updating and inspecting the graph](#5-cargolock-updating-and-inspecting-the-graph)
6. [Workspaces](#6-workspaces)
7. [Features](#7-features)
8. [Profiles](#8-profiles)
9. [Build scripts](#9-build-scripts)
10. [Cargo configuration and aliases](#10-cargo-configuration-and-aliases)
11. [Vendoring, offline builds and private registries](#11-vendoring-offline-builds-and-private-registries)
12. [MSRV and `rust-version`](#12-msrv-and-rust-version)
13. [rustup, toolchains and components](#13-rustup-toolchains-and-components)
14. [rustfmt](#14-rustfmt)
15. [Clippy and lints](#15-clippy-and-lints)
16. [Unit tests](#16-unit-tests)
17. [Integration tests and testing binaries](#17-integration-tests-and-testing-binaries)
18. [Doc tests](#18-doc-tests)
19. [Organizing tests: helpers, fixtures and temporary files](#19-organizing-tests-helpers-fixtures-and-temporary-files)
20. [cargo-nextest](#20-cargo-nextest)
21. [Property-based testing with proptest](#21-property-based-testing-with-proptest)
22. [Snapshot testing with insta](#22-snapshot-testing-with-insta)
23. [Mocking with mockall](#23-mocking-with-mockall)
24. [Benchmarks with Criterion](#24-benchmarks-with-criterion)
25. [Code coverage with cargo-llvm-cov](#25-code-coverage-with-cargo-llvm-cov)
26. [Documentation with rustdoc](#26-documentation-with-rustdoc)
27. [Debugging](#27-debugging)
28. [Cross-compilation](#28-cross-compilation)
29. [Continuous integration](#29-continuous-integration)
30. [Publishing to crates.io](#30-publishing-to-cratesio)
31. [Supply-chain checks: cargo-deny, cargo-audit, cargo-semver-checks](#31-supply-chain-checks-cargo-deny-cargo-audit-cargo-semver-checks)
32. [Common pitfalls](#32-common-pitfalls)
33. [Cheat sheet](#33-cheat-sheet)
34. [Official references](#34-official-references)

---

## 1. The toolchain at a glance

| Tool | What it does | Installed by |
|---|---|---|
| `rustup` | installs and updates toolchains (stable, beta, nightly, specific versions), components and targets; picks the right one per project | the installer from <https://rustup.rs> |
| `rustc` | the compiler | rustup (component `rustc`) |
| `cargo` | build tool and package manager: builds, runs, tests, documents, publishes; resolves dependencies from crates.io | rustup (component `cargo`) |
| `rustfmt` / `cargo fmt` | formats code in the one standard style | rustup (component `rustfmt`) |
| `clippy` / `cargo clippy` | over 800 extra lints | rustup (component `clippy`) |
| `rustdoc` / `cargo doc` | HTML documentation from doc comments; runs doc tests | rustup (with `rustc`) |
| `rust-analyzer` | the language server behind editor support | rustup (component `rust-analyzer`) or the editor extension |
| `rust-gdb`, `rust-lldb` | debugger wrappers with Rust pretty-printers | rustup (with `rustc`) |
| `llvm-tools` | `llvm-cov`, `llvm-profdata`, `llvm-objdump`… matching rustc's LLVM | rustup (component `llvm-tools`) |
| `cargo-*` plugins | any program named `cargo-foo` on `PATH` becomes `cargo foo` | `cargo install` |

The everyday Cargo commands:

| Command | Does |
|---|---|
| `cargo new NAME` / `cargo init` | create a package (binary by default, `--lib` for a library) |
| `cargo check` | type-check without generating code: the fastest feedback loop |
| `cargo build` / `cargo build --release` | compile into `target/debug` / `target/release` |
| `cargo run [-- ARGS]` | build and run a binary; arguments after `--` go to your program |
| `cargo test` | build and run unit, integration and doc tests |
| `cargo bench` | build with optimizations and run benchmarks |
| `cargo doc --open` | build HTML docs for your package and its dependencies |
| `cargo fmt`, `cargo clippy` | format, lint |
| `cargo add`, `cargo remove`, `cargo update`, `cargo tree`, `cargo info` | manage and inspect dependencies |
| `cargo install CRATE` | build and install a binary crate into `~/.cargo/bin` |
| `cargo publish`, `cargo package` | upload to / prepare for crates.io |
| `cargo clean` | delete `target/` |
| `cargo fix` | apply compiler suggestions automatically (also `--edition` migrations) |

---

## 2. Packages, crates and targets

Vocabulary first, because Cargo uses it precisely:

| Term | Meaning |
|---|---|
| **crate** | one compilation unit: what `rustc` compiles in one go. A **library crate** (`lib.rs`) or a **binary crate** (a `main` function). |
| **package** | a directory with a `Cargo.toml`. It contains **at most one** library crate and any number of binary crates, plus examples, tests and benchmarks. |
| **target** | each crate Cargo can build from a package: `lib`, `bin`, `example`, `test`, `bench`. |
| **workspace** | several packages sharing one `Cargo.lock` and one `target/` directory ([section 6](#6-workspaces)). |
| **module** | a namespace inside a crate (`mod`), covered in [guide 01](01-language-basics-and-ownership.md). |

```console
$ cargo new hello
    Creating binary (application) `hello` package
note: see more `Cargo.toml` keys and their definitions at https://doc.rust-lang.org/cargo/reference/manifest.html
$ cd hello
$ cat Cargo.toml
[package]
name = "hello"
version = "0.1.0"
edition = "2024"

[dependencies]
$ cargo run
   Compiling hello v0.1.0 (<any>/hello)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in <any>
     Running `<any>/debug/hello`
Hello, world!
```

`cargo new` also runs `git init` (unless the directory is already inside a repository) and writes a `.gitignore` containing `/target`.

### Target auto-discovery

Cargo finds targets from the file layout, so most packages need no target configuration at all:

```text
layout/
├── Cargo.toml
├── build.rs               build script (section 9), run before compiling
├── src/
│   ├── lib.rs             the library crate, named after the package
│   ├── main.rs            the default binary, named after the package
│   └── bin/
│       ├── admin.rs       another binary: `cargo run --bin admin`
│       └── report/        a multi-file binary: src/bin/report/main.rs + modules
│           └── main.rs
├── examples/demo.rs       `cargo run --example demo`
├── tests/smoke.rs         an integration test crate (section 17)
└── benches/speed.rs       a benchmark crate (section 24)
```

Here is that layout as a real package. The binaries use the library through its crate name (the package name with `-` replaced by `_`):

```toml
# file: layout/Cargo.toml
[package]
name = "layout"
version = "0.1.0"
edition = "2024"
default-run = "layout"     # which binary `cargo run` picks when there are several
```

```rust
// file: layout/src/lib.rs
pub fn greeting(who: &str) -> String {
    format!("hello, {who}")
}
```

```rust
// file: layout/src/main.rs
fn main() {
    println!("{} (from the default binary)", layout::greeting("main"));
}
```

```rust
// file: layout/src/bin/admin.rs
fn main() {
    println!("{} (from src/bin/admin.rs)", layout::greeting("admin"));
}
```

```rust
// file: layout/src/bin/report/main.rs
mod format;

fn main() {
    println!("{}", format::boxed(&layout::greeting("report")));
}
```

```rust
// file: layout/src/bin/report/format.rs
pub fn boxed(s: &str) -> String {
    format!("[ {s} ] (from src/bin/report/)")
}
```

```rust
// file: layout/examples/demo.rs
fn main() {
    println!("{} (from examples/demo.rs)", layout::greeting("example"));
}
```

```rust
// file: layout/tests/smoke.rs
#[test]
fn greets() {
    assert_eq!(layout::greeting("x"), "hello, x");
}
```

```console
$ cd layout
$ cargo run -q
hello, main (from the default binary)
$ cargo run -q --bin admin
hello, admin (from src/bin/admin.rs)
$ cargo run -q --bin report
[ hello, report ] (from src/bin/report/)
$ cargo run -q --example demo
hello, example (from examples/demo.rs)
$ cargo metadata --no-deps --format-version 1 | jq -r '.packages[0].targets[] | "\(.kind[0])\t\(.name)\t\(.src_path | sub(".*/layout/"; ""))"'
lib	layout	src/lib.rs
bin	admin	src/bin/admin.rs
bin	layout	src/main.rs
bin	report	src/bin/report/main.rs
example	demo	examples/demo.rs
test	smoke	tests/smoke.rs
```

`cargo metadata` prints the whole package model as JSON; tools such as rust-analyzer and cargo plugins read it instead of parsing `Cargo.toml` themselves.

### What `target/` contains

Build outputs go to `target/<profile>/`. This block passes `--target-dir target` explicitly, which is the default anyway (the `CARGO_TARGET_DIR` environment variable or the `build.target-dir` setting would move it elsewhere; [section 10](#10-cargo-configuration-and-aliases)):

```console
$ cd layout
$ cargo build -q --target-dir target --all-targets
$ ls target/debug
admin
admin.d
build
examples
incremental
layout
layout.d
liblayout.d
liblayout.rlib
report
report.d
$ ls target/debug/examples | grep -v '\.d$' | sed 's/-[0-9a-f]\{16\}/-HASH/'
demo
$ ls target/debug/build/layout | wc -l
10
$ ls target/debug/build/layout/*/ | grep -v -e : -e '^$' | sort | uniq -c
     10 fingerprint
     10 out
$ ls -d target/debug/build/layout/*/out/* | sed 's/[0-9a-f]\{16\}/HASH/g' | sort
target/debug/build/layout/HASH/out/admin
target/debug/build/layout/HASH/out/admin-HASH
target/debug/build/layout/HASH/out/admin-HASH.d
target/debug/build/layout/HASH/out/admin.d
target/debug/build/layout/HASH/out/demo
target/debug/build/layout/HASH/out/demo.d
target/debug/build/layout/HASH/out/layout
target/debug/build/layout/HASH/out/layout-HASH
target/debug/build/layout/HASH/out/layout-HASH
target/debug/build/layout/HASH/out/layout-HASH.d
target/debug/build/layout/HASH/out/layout-HASH.d
target/debug/build/layout/HASH/out/layout-HASH.d
target/debug/build/layout/HASH/out/layout.d
target/debug/build/layout/HASH/out/liblayout-HASH.rlib
target/debug/build/layout/HASH/out/liblayout-HASH.rmeta
target/debug/build/layout/HASH/out/report
target/debug/build/layout/HASH/out/report-HASH
target/debug/build/layout/HASH/out/report-HASH.d
target/debug/build/layout/HASH/out/report.d
target/debug/build/layout/HASH/out/smoke-HASH
target/debug/build/layout/HASH/out/smoke-HASH.d
```

- `target/debug/` holds the **final artifacts** you are meant to use: the binaries (`layout`, `admin`, `report`), the library (`liblayout.rlib`) and `examples/demo`. The `*.d` files are dependency lists for other build systems.
- `build/<package>/<hash>/` holds the **intermediate artifacts**, one directory per compilation unit (here 10: the library and binaries, each once normally and once as a test, the example, the integration test…). Each has `out/` (what `rustc` produced, including the test executables `layout-HASH`, `smoke-HASH`) and `fingerprint/` (what Cargo uses to decide whether to rebuild). `incremental/` is the incremental-compilation cache.
- This per-unit layout is new in **Cargo 1.100**. Older Cargo versions (and most blog posts) show a flat `target/debug/deps/` directory plus `.fingerprint/` and `build/` for build scripts. The layout of intermediate files is explicitly *not* a stable interface: tools should ask Cargo where things are (`cargo build --message-format=json`, or the path printed by `cargo test --no-run`) instead of guessing. The `build.build-dir` setting (stable since 1.91) can move intermediates elsewhere while final artifacts stay in `target/`.
- `target/` is a cache: delete it (`cargo clean`) whenever you like. It grows quickly, by gigabytes for big projects; `cargo clean` on old projects is the first thing to try when a disk fills up.

### Explicit targets

When the layout does not fit, declare targets in the manifest. Each `[[bin]]`, `[[example]]`, `[[test]]` or `[[bench]]` entry is an array-of-tables item:

```toml
[lib]
name = "orders"            # crate name differs from the package name
path = "src/orders.rs"
crate-type = ["lib", "cdylib"]   # also build a C-compatible shared library (guide 06)
doctest = false

[[bin]]
name = "orders-admin"
path = "tools/admin.rs"
required-features = ["admin"]    # only built when the feature is on

[[bench]]
name = "parse"
harness = false          # use Criterion's main instead of libtest (section 24)
```

Set `autobins = false` (or `autoexamples`, `autotests`, `autobenches`) to switch off discovery for one kind.

---

## 3. The manifest: `[package]` and friends

A fully annotated `Cargo.toml`. Every key here is real and the package builds; the program prints some of the values, which Cargo passes to the compiler as `CARGO_PKG_*` environment variables.

```toml
# file: manifest-demo/Cargo.toml
[package]
name = "manifest-demo"           # crate name; [a-zA-Z0-9_-], must be unique on crates.io
version = "1.4.0-beta.2"         # SemVer: MAJOR.MINOR.PATCH, optional -prerelease and +build
edition = "2024"                 # language edition: 2015, 2018, 2021, 2024
rust-version = "1.85"            # minimum supported Rust version (section 12)
authors = ["Ferris <ferris@example.com>"]   # optional since 2021; not shown on crates.io anymore
description = "Shows every common manifest field"
documentation = "https://docs.rs/manifest-demo"
homepage = "https://example.com/manifest-demo"
repository = "https://github.com/example/manifest-demo"
readme = "README.md"             # shown on crates.io
license = "MIT OR Apache-2.0"    # an SPDX expression; or license-file = "LICENSE.txt"
keywords = ["demo", "manifest"]  # at most 5, for crates.io search
categories = ["development-tools::cargo-plugins"]   # from the fixed list at crates.io/category_slugs
include = ["src/**/*", "README.md", "LICENSE-*"]    # what goes into the published package...
# exclude = ["tests/fixtures/big/*"]                # ...or what stays out (use one of the two)
publish = false                  # never publish (or a list of allowed registries)
build = "build.rs"               # the default; `build = false` disables auto-detection
default-run = "manifest-demo"
links = "demo"                   # declares a native library this package links (one package per name)

[package.metadata.anything]      # ignored by Cargo; for other tools (docs.rs, cargo-deb, ...)
note = "free-form"

[dependencies]                   # section 4

[dev-dependencies]               # only for tests, examples, benchmarks

[build-dependencies]             # only for build.rs

[target.'cfg(unix)'.dependencies]   # platform-specific

[features]                       # section 7

[lints.rust]                     # section 15
unsafe_code = "forbid"

[profile.release]                # section 8 (only honoured in the workspace root)
lto = "thin"
```

```rust
// file: manifest-demo/build.rs
fn main() {
    // A package with `links = "..."` must have a build script; this one does nothing.
    println!("cargo::rerun-if-changed=build.rs");
}
```

```rust
// file: manifest-demo/src/main.rs
fn main() {
    // Cargo sets these for every crate it compiles; env! reads them at compile time.
    println!("{} {} ({})", env!("CARGO_PKG_NAME"), env!("CARGO_PKG_VERSION"), env!("CARGO_PKG_DESCRIPTION"));
    println!("major {} minor {} patch {} pre {:?}",
             env!("CARGO_PKG_VERSION_MAJOR"), env!("CARGO_PKG_VERSION_MINOR"),
             env!("CARGO_PKG_VERSION_PATCH"), env!("CARGO_PKG_VERSION_PRE"));
    println!("license {} | rust-version {} | crate name {}",
             env!("CARGO_PKG_LICENSE"), env!("CARGO_PKG_RUST_VERSION"), env!("CARGO_CRATE_NAME"));
    println!("manifest dir ends with manifest-demo: {}", env!("CARGO_MANIFEST_DIR").ends_with("manifest-demo"));
}
```

```console
$ cd manifest-demo
$ cargo run -q
manifest-demo 1.4.0-beta.2 (Shows every common manifest field)
major 1 minor 4 patch 0 pre "beta.2"
license MIT OR Apache-2.0 | rust-version 1.85 | crate name manifest_demo
manifest dir ends with manifest-demo: true
```

`--version` output of command-line tools is usually built from `env!("CARGO_PKG_VERSION")`, so it can never disagree with the manifest. `CARGO_MANIFEST_DIR` is the absolute path of the package directory, handy for locating test data ([section 19](#19-organizing-tests-helpers-fixtures-and-temporary-files)).

### Editions

An **edition** is an opt-in set of language changes that would otherwise break code (new keywords, changed defaults). Crates of different editions link together freely, and the compiler supports every old edition forever. Edition 2024 (stable since Rust 1.85) made, among other things, `unsafe extern` blocks and `unsafe` attributes mandatory, made `env::set_var` unsafe ([guide 03](03-std-collections-errors-io.md)), changed `impl Trait` lifetime capture rules, tightened temporaries in `if let` and tail expressions, reserved the `gen` keyword, and switched the default dependency resolver to version 3. To migrate: `cargo fix --edition`, then change `edition = "2024"`, then build and test. [Guide 10](10-idioms-design-troubleshooting.md) lists the changes edition by edition.

---

## 4. Dependencies and version requirements

### Version requirements

A dependency line gives a **version requirement**, not a version. Cargo picks the newest version that satisfies every requirement in the dependency graph, and records the choice in `Cargo.lock`.

| Requirement | Means | Matches |
|---|---|---|
| `"1.2.3"` or `"^1.2.3"` | caret (the default): compatible updates | `>=1.2.3, <2.0.0` |
| `"0.2.3"` | caret with a 0 major: the **minor** is the breaking part | `>=0.2.3, <0.3.0` |
| `"0.0.3"` | caret with 0.0: only this patch | `>=0.0.3, <0.0.4` |
| `"1.2"` / `"1"` | caret, missing parts are 0 | `>=1.2.0, <2.0.0` / `>=1.0.0, <2.0.0` |
| `"~1.2.3"` | tilde: patch updates only | `>=1.2.3, <1.3.0` |
| `"1.*"` | wildcard | `>=1.0.0, <2.0.0` |
| `"=1.2.3"` | exactly this version | `1.2.3` |
| `">=1.2, <1.5"` | comparison operators, comma = AND | `1.2.0` … `1.4.x` |

This is Semantic Versioning (SemVer) with Cargo's convention for `0.x` versions: while a crate is below 1.0, a minor bump (0.2 → 0.3) is a breaking change and a patch bump (0.2.3 → 0.2.4) is a compatible one. Pre-release versions (`1.4.0-beta.2`) are only selected when the requirement itself mentions a pre-release.

Cargo's own resolution logic lives in the `semver` crate, so you can check requirements in code:

```toml
# file: semver-demo/Cargo.toml
[package]
name = "semver-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
semver = "1.0.28"
```

```rust
// file: semver-demo/src/main.rs
use semver::{Version, VersionReq};

fn main() {
    let versions = ["0.2.2", "0.2.3", "0.2.9", "0.3.0", "1.2.3", "1.2.9", "1.3.0", "1.9.0", "2.0.0", "1.4.0-beta.1"];
    let reqs = ["0.2.3", "1.2.3", "~1.2.3", "=1.2.3", ">=1.2, <1.5", "1.*", ">=1.4.0-beta.1, <1.5"];
    print!("{:<16}", "");
    for v in versions {
        print!("{v:>13}");
    }
    println!();
    for r in reqs {
        let req = VersionReq::parse(r).unwrap();
        print!("{r:<16}");
        for v in versions {
            let ok = req.matches(&Version::parse(v).unwrap());
            print!("{:>13}", if ok { "yes" } else { "." });
        }
        println!();
    }
}
```

```console
$ cd semver-demo
$ cargo run -q
                        0.2.2        0.2.3        0.2.9        0.3.0        1.2.3        1.2.9        1.3.0        1.9.0        2.0.0 1.4.0-beta.1
0.2.3                       .          yes          yes            .            .            .            .            .            .            .
1.2.3                       .            .            .            .          yes          yes          yes          yes            .            .
~1.2.3                      .            .            .            .          yes          yes            .            .            .            .
=1.2.3                      .            .            .            .          yes            .            .            .            .            .
>=1.2, <1.5                 .            .            .            .          yes          yes          yes            .            .            .
1.*                         .            .            .            .          yes          yes          yes          yes            .            .
>=1.4.0-beta.1, <1.5            .            .            .            .            .            .            .            .            .          yes
```

Notice that `1.4.0-beta.1` matches only the requirement that names a pre-release of the same `1.4.0`.

### `cargo add`, `cargo remove`, `cargo info`

Edit dependencies from the command line instead of by hand (built into Cargo since 1.62). In the outputs below, `grep -v Blocking` removes a "Blocking waiting for file lock on package cache" line that Cargo prints when another Cargo process is using the download cache at the same moment; it is harmless.

```console
$ cd semver-demo
$ cargo add itoa@1.0.19 2>&1 | grep -v Blocking
    Updating crates.io index
      Adding itoa v1.0.19 to dependencies
             Features:
             - no-panic
    Updating crates.io index
     Locking 1 package to highest Rust 1.100.1 compatible version
      Adding itoa v1.0.19
$ cargo add serde@1.0.230 --features derive 2>&1 | grep -v Blocking
    Updating crates.io index
      Adding serde v1.0.230 to dependencies
             Features:
             + derive
             + serde_derive
             + std
             - alloc
             - rc
             - unstable
    Updating crates.io index
     Locking 7 packages to highest Rust 1.100.1 compatible versions
      Adding proc-macro2 v1.0.107
      Adding quote v1.0.47
      Adding serde v1.0.230
      Adding serde_core v1.0.230
      Adding serde_derive v1.0.230
      Adding syn v3.0.10
      Adding unicode-ident v1.0.27
$ cargo add --dev tempfile@3.27.0 -q
$ cargo add serde_json@1.0.157 --rename json -q
$ sed -n '/\[dependencies\]/,$p' Cargo.toml
[dependencies]
itoa = "1.0.19"
json = { version = "1.0.157", package = "serde_json" }
semver = "1.0.28"
serde = { version = "1.0.230", features = ["derive"] }

[dev-dependencies]
tempfile = "3.27.0"
```

`cargo add` writes a caret requirement for the version you name (or for the latest version if you name none), lists the crate's features (`+` on, `-` off), keeps the file's formatting, and updates `Cargo.lock` right away ("Locking … Adding …"). `--rename` uses the crate under another name in your code (`json::to_string`), through the `package` key. `--dev`, `--build` and `--target 'cfg(...)'` choose the table; `--optional` makes an optional dependency ([section 7](#7-features)).

`cargo info CRATE` (Cargo 1.82+) shows a crate's description, versions, features and links without opening a browser:

```console
$ cd semver-demo
$ cargo info semver@1.0.28 2>/dev/null | head -8
semver #cargo
Parser and evaluator for Cargo's flavor of Semantic Versioning
version: 1.0.28
license: MIT OR Apache-2.0
rust-version: 1.68
documentation: https://docs.rs/semver
repository: https://github.com/dtolnay/semver
crates.io: https://crates.io/crates/semver/1.0.28
```

### Where dependencies come from

```toml
[dependencies]
# crates.io (the default registry)
serde = { version = "1.0.230", features = ["derive"] }
rand = { version = "0.10", default-features = false, features = ["std"] }

# a local path (workspaces, monorepos). A version may be added for publishing:
# crates.io uses the version, local builds use the path.
orders-core = { path = "../orders-core", version = "0.3" }

# a git repository: a branch, a tag, or (best) an exact commit
fancy = { git = "https://github.com/example/fancy", rev = "4c59b707" }
# fancy = { git = "...", tag = "v2.1.0" }   or   branch = "main"

# another registry configured in .cargo/config.toml (section 11)
billing = { version = "2", registry = "company" }

# renamed: the code says `json::...`
json = { package = "serde_json", version = "1.0.157" }

# optional: only compiled when a feature enables it (section 7)
tracing = { version = "0.1", optional = true }

[dev-dependencies]        # tests, examples, benches; never seen by your users
proptest = "1.12.0"

[build-dependencies]      # build.rs only
cc = "1"

[target.'cfg(windows)'.dependencies]
windows-sys = { version = "0.61", features = ["Win32_Foundation"] }

[target.'cfg(target_os = "linux")'.dependencies]
libc = "0.2"
```

Git and path dependencies cannot be published to crates.io unless they also carry a `version` (crates.io then uses the registry version). A git dependency is pinned in `Cargo.lock` to a commit; `cargo update` moves a `branch` dependency to the branch's latest commit.

### Overriding a dependency: `[patch]`

To test a fix in a dependency (yours or a transitive one) before it is released, patch the source for the whole graph:

```toml
[patch.crates-io]
semver = { path = "../semver" }                                   # a local checkout
itoa = { git = "https://github.com/dtolnay/itoa", rev = "abc1234" }   # a fork or a commit
```

Every crate in the graph that depends on `semver` now gets your local copy, as long as its version satisfies their requirements. `[patch]` only works in the workspace root and is not published. (The older `[replace]` section is deprecated.)

---

## 5. `Cargo.lock`, updating and inspecting the graph

`Cargo.lock` records the exact version (and checksum, or git commit) of every package in the graph. Cargo writes it on the first build and then uses it, so later builds get the same versions until you run `cargo update`.

**Commit `Cargo.lock`.** For applications this has always been the advice. Since 2023 the Cargo team recommends it for libraries too ("do what is best for your project"; the default `cargo new` no longer ignores it): reproducible CI and `git bisect` matter more than the old worry about not testing the latest dependency versions. A library's lock file is **not** used by its dependents; they resolve their own graph. To also test against the newest versions, add a CI job that runs `cargo update` first.

```console
$ cd semver-demo
$ grep -A3 'name = "semver"' Cargo.lock
name = "semver"
version = "1.0.28"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "8a7852d02fc848982e0c167ef163aaff9cd91dc640ba85e263cb1ce46fae51cd"
$ cargo update -p semver --precise 1.0.20 2>&1 | grep -v Blocking
    Updating crates.io index
error: failed to select a version for the requirement `semver = "^1.0.28"`
candidate versions found which didn't match: 1.0.20
location searched: crates.io index
required by package `semver-demo v0.1.0 (<any>/semver-demo)`
```

`--precise` cannot leave the range of the requirement: `semver = "1.0.28"` means `>=1.0.28, <2.0.0`, so 1.0.20 is out. Loosen the requirement first:

```console
$ cd semver-demo
$ cargo add semver@1.0 -q
$ cargo update -p semver --precise 1.0.20 2>&1 | grep -v Blocking
    Updating crates.io index
 Downgrading semver v1.0.28 -> v1.0.20
$ cargo update --dry-run 2>&1 | grep -v Blocking
    Updating crates.io index
     Locking 1 package to highest Rust 1.100.1 compatible version
    Updating semver v1.0.20 -> v1.0.28
warning: not updating lockfile due to dry run
$ cargo update 2>&1 | grep -v Blocking
    Updating crates.io index
     Locking 1 package to highest Rust 1.100.1 compatible version
    Updating semver v1.0.20 -> v1.0.28
```

`cargo update` with no arguments updates everything to the newest versions allowed by the requirements; `-p NAME` updates one package (and what it needs); `--precise VERSION` picks an exact version, which is how you downgrade. The "highest Rust 1.100.1 compatible version" wording comes from the MSRV-aware resolver (Cargo 1.84+): it prefers versions whose `rust-version` your toolchain satisfies; see [section 12](#12-msrv-and-rust-version).

### `--locked`, `--frozen`, `--offline`

| Flag | Effect |
|---|---|
| `--locked` | fail if `Cargo.lock` is missing or would change: use it in CI and with `cargo install --locked` |
| `--offline` | never touch the network; resolve only from what is already downloaded |
| `--frozen` | both |

Editing `Cargo.toml` by hand (here: appending a dev-dependency) leaves the lock file out of date:

```console
$ cd semver-demo
$ echo 'fastrand = "2"' >> Cargo.toml
$ cargo build -q --locked 2>&1 | grep -v Blocking
error: cannot update the lock file <any>/semver-demo/Cargo.lock because --locked was passed to prevent this
help: to generate the lock file without accessing the network, remove the --locked flag and use --offline instead.
$ cargo build -q 2>&1 | grep -v Blocking | grep -c warning
2
$ cargo build -q --locked 2>/dev/null && echo "lock file is in sync"
lock file is in sync
```

### Unused dependencies

The second build above printed warnings. Cargo 1.100 has its own lints (configured in a `[lints.cargo]` table), and `unused_dependencies` is on by default: it reports dependencies that no target of the package uses. Our program uses only `semver`:

```console
$ cd semver-demo
$ cargo build -q 2>&1 | grep 'unused dependency'
warning: unused dependency `json`
warning: unused dependency `serde`
$ cargo build -q 2>&1 | grep -A3 'unused dependency `json`'
warning: unused dependency `json`
 --> Cargo.toml:9:1
  |
9 | json = { version = "1.0.157", package = "serde_json" }
$ cargo remove itoa serde json -q
$ cargo remove tempfile 2>&1 | grep -v Blocking
    Removing tempfile from dependencies
error: the dependency `tempfile` could not be found in `dependencies`

help: pass `--dev` to remove `tempfile` from `dev-dependencies`
$ cargo remove --dev tempfile fastrand 2>&1 | grep -v Blocking
    Removing tempfile from dev-dependencies
    Removing fastrand from dev-dependencies
$ cargo build -q && echo clean
clean
```

The lint does not catch everything: here it reported `json` and `serde`, but not the equally unused `itoa` or the two dev-dependencies, so review the list yourself now and then. `cargo remove` looks in `[dependencies]` unless told otherwise; the error points to `--dev` when the name is in another table. (Before Cargo had this lint, the third-party tools `cargo-machete` and `cargo-udeps` were the way to find unused dependencies; they still find a few cases the lint does not.)

### `cargo tree`

```console
$ cd semver-demo
$ cargo add serde@1.0.230 --features derive -q
$ cargo add serde_json@1.0.157 -q
$ cargo tree 2>&1 | grep -v Blocking
semver-demo v0.1.0 (<any>/semver-demo)
├── semver v1.0.28
├── serde v1.0.230
│   ├── serde_core v1.0.230
│   └── serde_derive v1.0.230 (proc-macro)
│       ├── proc-macro2 v1.0.107
│       │   └── unicode-ident v1.0.27
│       ├── quote v1.0.47
│       │   └── proc-macro2 v1.0.107 (*)
│       └── syn v3.0.10
│           ├── proc-macro2 v1.0.107 (*)
│           ├── quote v1.0.47 (*)
│           └── unicode-ident v1.0.27
└── serde_json v1.0.157
    ├── itoa v1.0.19
    ├── memchr v2.8.4
    ├── serde_core v1.0.230
    └── zmij v1.0.23
$ cargo tree -e features -i serde_core
serde_core v1.0.230
└── serde_json v1.0.157
    ├── serde_json feature "default"
    │   └── semver-demo v0.1.0 (<any>/semver-demo)
    │       └── semver-demo feature "default" (command-line)
    └── serde_json feature "std"
        └── serde_json feature "default" (*)
├── serde_core feature "result"
│   └── serde v1.0.230
│       ├── serde feature "default"
│       │   └── semver-demo v0.1.0 (<any>/semver-demo) (*)
│       ├── serde feature "derive"
│       │   └── semver-demo v0.1.0 (<any>/semver-demo) (*)
│       ├── serde feature "serde_derive"
│       │   └── serde feature "derive" (*)
│       └── serde feature "std"
│           └── serde feature "default" (*)
└── serde_core feature "std"
    ├── serde feature "std" (*)
    └── serde_json feature "std" (*)
$ cargo tree -e normal --prefix none --format '{p} | {l}' --no-dedupe | sed 's/ (.*demo)//' | sort -u
itoa v1.0.19 | MIT OR Apache-2.0
memchr v2.8.4 | Unlicense OR MIT
proc-macro2 v1.0.107 | MIT OR Apache-2.0
quote v1.0.47 | MIT OR Apache-2.0
semver v1.0.28 | MIT OR Apache-2.0
semver-demo v0.1.0 |
serde v1.0.230 | MIT OR Apache-2.0
serde_core v1.0.230 | MIT OR Apache-2.0
serde_derive v1.0.230 (proc-macro) | MIT OR Apache-2.0
serde_json v1.0.157 | MIT OR Apache-2.0
syn v3.0.10 | MIT OR Apache-2.0
unicode-ident v1.0.27 | (MIT OR Apache-2.0) AND Unicode-3.0
zmij v1.0.23 | MIT
```

Useful options:

| Command | Shows |
|---|---|
| `cargo tree -d` | crates present in **several versions** (bloat, and types that do not match across versions) |
| `cargo tree -i CRATE` | the inverted tree: who depends on `CRATE`, and why it is in your build |
| `cargo tree -e features` | which features are enabled, and by whom |
| `cargo tree -e normal` / `-e dev` / `-e build` | only one kind of dependency edge |
| `cargo tree --target x86_64-pc-windows-msvc` | the graph for another platform |
| `cargo tree --format '{p} {l}'` | custom output: `{p}` package, `{l}` license, `{r}` repository, `{f}` features |

`(*)` marks a subtree already printed above; `(proc-macro)` a crate that runs inside the compiler.

### Finding outdated dependencies

`cargo update --dry-run` shows the *compatible* updates. Versions that would need a requirement change (a new major version, or a new minor of a `0.x` crate) are listed by `cargo update --verbose`. The third-party `cargo-outdated` (0.20.0) prints a table of both kinds, and `cargo-edit` (0.13.14) adds `cargo upgrade`, which rewrites the requirements in `Cargo.toml`:

```console
$ cd semver-demo
$ cargo add itoa@0.4 -q
$ cargo update --dry-run --verbose 2>&1 | grep -v -e Blocking -e 'Updating crates.io'
     Locking 0 packages to highest Rust 1.100.1 compatible versions
   Unchanged itoa v0.4.8 (available: v1.0.19)
note: to see how you depend on a package, run `cargo tree --invert <dep>@<ver>`
warning: not updating lockfile due to dry run
$ cargo remove itoa -q
```

---

## 6. Workspaces

A **workspace** is a set of packages developed together. They share one `Cargo.lock` (so every member uses the same dependency versions), one `target/` directory (so shared dependencies compile once) and one set of profiles. Commands run at the root apply to all members (or to the `default-members`). Use a workspace as soon as a project has more than one package: a library plus a CLI, a server plus shared types, a proc-macro crate plus its runtime.

The root here is a **virtual manifest**: a `Cargo.toml` with a `[workspace]` table and no `[package]`. Shared settings are declared once under `[workspace.package]`, `[workspace.dependencies]` and `[workspace.lints]`, and members **inherit** them with `key.workspace = true`.

```toml
# file: orders-ws/Cargo.toml
[workspace]
resolver = "3"                       # virtual manifests have no edition, so set the resolver explicitly
members = ["crates/*"]               # globs are allowed
default-members = ["crates/orders-cli"]   # what plain `cargo build`/`run` at the root builds

[workspace.package]                  # metadata members may inherit
version = "0.3.0"
edition = "2024"
rust-version = "1.85"
license = "MIT OR Apache-2.0"
repository = "https://github.com/example/orders"

[workspace.dependencies]             # versions decided in one place
serde = { version = "1.0.230", features = ["derive"] }
serde_json = "1.0.157"
orders-core = { path = "crates/orders-core", version = "0.3.0" }

[workspace.lints.rust]
unsafe_code = "forbid"
missing_docs = "warn"

[workspace.lints.clippy]
unwrap_used = "warn"

[profile.release]                    # profiles live in the workspace root only
lto = "thin"
```

```toml
# file: orders-ws/crates/orders-core/Cargo.toml
[package]
name = "orders-core"
version.workspace = true
edition.workspace = true
rust-version.workspace = true
license.workspace = true
repository.workspace = true
description = "Domain types for the orders service"

[dependencies]
serde = { workspace = true, optional = true }        # inherit, and add member-specific keys
serde_json = { workspace = true, optional = true }

[features]
default = []
json = ["dep:serde", "dep:serde_json"]

[lints]
workspace = true                     # inherit [workspace.lints]
```

```rust
// file: orders-ws/crates/orders-core/src/lib.rs
//! Domain types for the orders service.

/// The lifecycle state of an order.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
#[cfg_attr(feature = "json", derive(serde::Serialize, serde::Deserialize))]
#[cfg_attr(feature = "json", serde(rename_all = "lowercase"))]
pub enum OrderStatus {
    /// Created, not paid yet.
    New,
    /// Paid by the customer.
    Paid,
    /// Handed to the carrier.
    Shipped,
    /// Cancelled before shipping.
    Cancelled,
}

/// One line of an order.
#[derive(Debug, Clone)]
#[cfg_attr(feature = "json", derive(serde::Serialize))]
pub struct OrderItem {
    /// Stock-keeping unit.
    pub sku: String,
    /// How many.
    pub quantity: u32,
    /// Price of one unit, in cents.
    pub unit_price_cents: u64,
}

/// An order.
#[derive(Debug, Clone)]
#[cfg_attr(feature = "json", derive(serde::Serialize))]
pub struct Order {
    /// Order number.
    pub id: u64,
    /// Current state.
    pub status: OrderStatus,
    /// The items.
    pub items: Vec<OrderItem>,
}

impl Order {
    /// Sum of all items, in cents.
    pub fn total_cents(&self) -> u64 {
        self.items.iter().map(|i| u64::from(i.quantity) * i.unit_price_cents).sum()
    }

    /// The order as JSON (only with the `json` feature).
    #[cfg(feature = "json")]
    pub fn to_json(&self) -> String {
        serde_json::to_string(self).unwrap_or_default()
    }
}
```

```toml
# file: orders-ws/crates/orders-cli/Cargo.toml
[package]
name = "orders-cli"
version.workspace = true
edition.workspace = true
license.workspace = true

[dependencies]
orders-core.workspace = true

[features]
json = ["orders-core/json"]          # forward a feature to a dependency

[lints]
workspace = true
```

```rust
// file: orders-ws/crates/orders-cli/src/main.rs
//! Command-line front end.
use orders_core::{Order, OrderItem, OrderStatus};

fn main() {
    let order = Order {
        id: 1001,
        status: OrderStatus::Paid,
        items: vec![
            OrderItem { sku: "SKU-PEN".into(), quantity: 3, unit_price_cents: 450 },
            OrderItem { sku: "SKU-INK".into(), quantity: 1, unit_price_cents: 1200 },
        ],
    };
    println!("order {} is {:?}, total {} cents", order.id, order.status, order.total_cents());
    #[cfg(feature = "json")]
    println!("{}", order.to_json());
}
```

```console
$ cd orders-ws
$ cargo run -q
order 1001 is Paid, total 2550 cents
$ cargo run -q -p orders-cli --features json
order 1001 is Paid, total 2550 cents
{"id":1001,"status":"paid","items":[{"sku":"SKU-PEN","quantity":3,"unit_price_cents":450},{"sku":"SKU-INK","quantity":1,"unit_price_cents":1200}]}
$ cargo build -q --workspace && echo "built all members"
built all members
$ ls
Cargo.lock
Cargo.toml
crates
$ cargo metadata --format-version 1 --no-deps | jq -r '.workspace_members[]' | sed 's/^path+file:\/\/.*\/crates\///'
orders-cli#0.3.0
orders-core#0.3.0
$ cargo tree --workspace --depth 1 -e normal 2>&1 | sed 's/ (\/.*)//'
orders-cli v0.3.0
└── orders-core v0.3.0

orders-core v0.3.0
```

There is one `Cargo.lock` at the root and no lock file in the members. Selecting packages:

| Flag | Selects |
|---|---|
| (none, at the root) | `default-members`, or all members if not set |
| (none, inside a member's directory) | that member |
| `-p NAME` / `--package NAME` (repeatable) | the named packages; also works for dependencies (`cargo doc -p serde`) |
| `--workspace` | every member |
| `--exclude NAME` | with `--workspace`: all but these |

Inheritance rules worth knowing:

- Inheritable `[package]` keys: `version`, `edition`, `rust-version`, `authors`, `description`, `documentation`, `readme`, `homepage`, `repository`, `license`, `license-file`, `keywords`, `categories`, `exclude`, `include`, `publish`.
- `dep.workspace = true` takes version, source and features from `[workspace.dependencies]`; the member may **add** `features` and set `optional`. Since Cargo 1.99, members on edition 2024 can also override `default-features`.
- Profiles, `[patch]` and `[replace]` are honoured **only** in the workspace root; in a member they produce a warning and are ignored.
- A package can be excluded from a workspace that would otherwise contain it with `exclude = ["examples/standalone"]`.

---

## 7. Features

**Features** are named flags, declared in `[features]`, that turn on optional code (`#[cfg(feature = "…")]`) and optional dependencies. Users choose them in their dependency line (`orders-core = { version = "0.3", features = ["json"] }`) or on the command line (`--features`, `--all-features`, `--no-default-features`).

```toml
[features]
default = ["std"]                  # enabled unless the user says default-features = false
std = []                           # a plain flag
json = ["dep:serde_json", "serde"] # enables an optional dependency and another feature
serde = ["dep:serde", "chrono?/serde"]   # `?`: enable chrono's serde feature only if chrono is on
full = ["json", "std"]             # a convenience bundle

[dependencies]
serde = { version = "1.0.230", optional = true }
serde_json = { version = "1.0.157", optional = true }
chrono = { version = "0.4.45", optional = true }   # no `dep:` mention: an implicit feature `chrono` exists
```

- `dep:name` refers to an optional dependency **without** creating a feature of the same name. Without any `dep:` reference, every optional dependency implicitly becomes a feature named after it (an old behavior that leaks implementation details into your public API).
- `crate/feature` enables a feature of a dependency (and turns the dependency on if it is optional); `crate?/feature` enables it only if the dependency is on for another reason (a "weak" dependency feature).
- In code, `#[cfg(feature = "json")]` includes an item, `#[cfg_attr(feature = "json", derive(Serialize))]` adds an attribute conditionally, and `cfg!(feature = "json")` is a `bool` expression (both branches must compile).

### Feature unification and the additive rule

Cargo builds each dependency **once** per target platform, with the **union** of all features any package in the graph asked for. If your library has feature `json` and some other crate in the user's build enables it, your library is compiled with `json` for everyone. That has one consequence for design:

> **Features must be additive.** Enabling a feature may add items or behavior, never remove or change them. Code must compile and work with any combination of features, including all of them at once.

This is what goes wrong with mutually exclusive features:

```toml
# file: features-demo/Cargo.toml
[package]
name = "features-demo"
version = "0.1.0"
edition = "2024"

[features]
default = ["std"]
std = []
fast-hash = []
# ❌ two "backends" that cannot both be on: not additive
backend-memory = []
backend-file = []
```

```rust
// file: features-demo/src/main.rs
#[cfg(all(feature = "backend-memory", feature = "backend-file"))]
compile_error!("features `backend-memory` and `backend-file` are mutually exclusive");

fn backend() -> &'static str {
    if cfg!(feature = "backend-file") {
        "file"
    } else {
        "memory"            // the default when no backend feature is set
    }
}

fn main() {
    println!("std: {}, fast-hash: {}, backend: {}",
             cfg!(feature = "std"), cfg!(feature = "fast-hash"), backend());
    #[cfg(feature = "fast_hash")]                // a typo: the feature is called fast-hash
    println!("never printed");
}
```

```console
$ cd features-demo
$ cargo run -q
warning: unexpected `cfg` condition value: `fast_hash`
  --> src/main.rs:16:11
   |
16 |     #[cfg(feature = "fast_hash")]                // a typo: the feature is called fast-hash
   |           ^^^^^^^^^^-----------
   |                     |
   |                     help: there is a expected value with a similar name: `"fast-hash"`
   |
   = note: expected values for `feature` are: `backend-file`, `backend-memory`, `default`, `fast-hash`, and `std`
   = help: consider adding `fast_hash` as a feature in `Cargo.toml`
   = note: see <https://doc.rust-lang.org/nightly/rustc/check-cfg/cargo-specifics.html> for more information about checking conditional configuration
   = note: `#[warn(unexpected_cfgs)]` on by default

std: true, fast-hash: false, backend: memory
$ cargo run -q --no-default-features --features fast-hash,backend-file 2>/dev/null
std: false, fast-hash: true, backend: file
$ cargo build -q --all-features 2>&1 | head -5
error: features `backend-memory` and `backend-file` are mutually exclusive
 --> src/main.rs:3:1
  |
3 | compile_error!("features `backend-memory` and `backend-file` are mutually exclusive");
  | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

The first build already shows another safety net: since Rust 1.80 the compiler knows the declared feature names (Cargo passes them with `--check-cfg`) and the `unexpected_cfgs` lint flags `#[cfg(feature = "fast_hash")]` as a typo instead of silently compiling the code out. The last command shows why exclusive features hurt: `--all-features` (which CI and docs.rs commonly use) cannot build, and in a real dependency graph two unrelated crates might enable one backend each. Prefer runtime configuration (an enum chosen at startup), separate crates, or a design where both backends can coexist.

Other feature guidelines:

- Keep `default` small; users can only turn default features off all at once (`default-features = false`) and then must re-enable what they need.
- `std` as a default feature is the convention for crates that can also work in `no_std` mode ([guide 07](07-performance-and-low-level.md)).
- Document features in the crate docs; docs.rs can show "available on crate feature X only" badges ([section 26](#26-documentation-with-rustdoc)).
- Test feature combinations in CI: at least default, `--no-default-features` and `--all-features`. The `cargo-hack` tool runs `cargo hack check --each-feature` or `--feature-powerset`.
- `cargo tree -e features` shows who turned a feature on ([section 5](#5-cargolock-updating-and-inspecting-the-graph)).

### Resolver versions

The **resolver** decides how features are unified. Resolver `"2"` (the default since edition 2021) stopped unifying features across contexts that do not end up in the same binary: dev-dependencies are not unified into normal builds, build-dependencies and proc-macros get their own feature set, and target-specific dependencies for other platforms are ignored. Resolver `"3"` (the default since edition 2024) keeps those rules and adds **MSRV-aware version selection** ([section 12](#12-msrv-and-rust-version)). Set it with `edition = "2024"` in a package, or `resolver = "3"` in a virtual workspace.

---

## 8. Profiles

A **profile** is a set of compiler settings. Cargo has five built-in ones: `dev` (used by `cargo build`, `run`, `check`), `release` (`--release`), `test` (inherits `dev`), `bench` (inherits `release`), and since Cargo 1.99 `debug` (inherits `dev`; meant for builds you run under a debugger, `--profile debug`). You can define your own with `inherits`.

| Setting | `dev` | `release` | Meaning |
|---|---|---|---|
| `opt-level` | `0` | `3` | `0`–`3`; `"s"`/`"z"` optimize for size |
| `debug` | `true` (full) | `false` | debug info: `false`, `"line-tables-only"`, `"limited"`, `true` |
| `strip` | `"none"` | `"none"` | `"debuginfo"` or `"symbols"` removes them from the binary |
| `debug-assertions` | `true` | `false` | enables `debug_assert!` and `cfg(debug_assertions)` |
| `overflow-checks` | `true` | `false` | integer overflow panics (on) or wraps (off) |
| `lto` | `false` | `false` | link-time optimization: `"thin"`, `"fat"`/`true`, `"off"` |
| `codegen-units` | `256` | `16` | fewer units = better optimization, slower builds |
| `panic` | `"unwind"` | `"unwind"` | `"abort"`: smaller, no unwinding ([guide 06](06-unsafe-ffi-macros.md)) |
| `incremental` | `true` | `false` | incremental compilation (disabled automatically when the `CI` variable is set, since Cargo 1.99) |

### Overflow checks: debug and release behave differently

```toml
# file: profiles-demo/Cargo.toml
[package]
name = "profiles-demo"
version = "0.1.0"
edition = "2024"

[profile.release-small]             # a custom profile
inherits = "release"
opt-level = "z"
lto = true
codegen-units = 1
panic = "abort"
strip = true

[profile.release-checked]           # release speed, but keep overflow checks
inherits = "release"
overflow-checks = true

[profile.dev.package."*"]           # optimize all DEPENDENCIES even in dev builds
opt-level = 2
```

```rust
// file: profiles-demo/src/main.rs
fn main() {
    let stock: u8 = 250;
    let incoming: u8 = std::env::args().nth(1).and_then(|a| a.parse().ok()).unwrap_or(10);
    println!("debug_assertions: {}", cfg!(debug_assertions));
    let total = stock + incoming;              // 260 does not fit in a u8
    println!("total = {total}");
    println!("checked: {:?}, wrapping: {}, saturating: {}",
             stock.checked_add(incoming), stock.wrapping_add(incoming), stock.saturating_add(incoming));
}
```

```console
$ cd profiles-demo
$ cargo run -q 2>&1 | grep -v RUST_BACKTRACE
debug_assertions: true

thread 'main' (<any>) panicked at src/main.rs:6:17:
attempt to add with overflow
$ cargo run -q --release
debug_assertions: false
total = 4
checked: None, wrapping: 4, saturating: 255
$ cargo run -q --profile release-checked 2>&1 | grep -v RUST_BACKTRACE
debug_assertions: false

thread 'main' (<any>) panicked at src/main.rs:6:17:
attempt to add with overflow
```

Release builds **wrap** on overflow (no check, no panic) unless you ask for `overflow-checks = true`. Code must not rely on either: when overflow is possible, say what you want with `checked_*`, `wrapping_*`, `saturating_*` or `overflowing_*`.

### Binary size

The same program in three profiles (`--target-dir target` keeps the outputs in this directory):

```console
$ cd profiles-demo
$ cargo build -q --target-dir target
$ cargo build -q --target-dir target --release
$ cargo build -q --target-dir target --profile release-small
$ stat -c '%n %s' target/debug/profiles-demo target/release/profiles-demo target/release-small/profiles-demo
target/debug/profiles-demo 4570424
target/release/profiles-demo 449864
target/release-small/profiles-demo 286464
```

Custom profiles get their own directory (`target/release-small/`). Most of a debug binary is debug information; `strip = true` and `panic = "abort"` account for much of the remaining difference. [Guide 07](07-performance-and-low-level.md) goes further (PGO, `opt-level` trade-offs, `cargo bloat`).

Other useful profile tricks:

- `[profile.dev.package."*"] opt-level = 2` (shown above) speeds up debug builds that spend their time in dependencies (image processing, crypto, games), while your own code stays unoptimized and debuggable.
- `[profile.release] debug = "line-tables-only"` keeps file and line numbers in release backtraces and profilers for a modest size cost.
- `[profile.dev] debug = "line-tables-only"` or `debug = false` makes debug builds and linking faster when you do not use a debugger.
- Profile settings can be overridden from the environment: `CARGO_PROFILE_RELEASE_LTO=true cargo build --release`.

---

## 9. Build scripts

A file named `build.rs` in the package root is compiled and **run before** the package itself. It communicates with Cargo by printing `cargo::KEY=VALUE` lines on stdout. Typical jobs: generating Rust code from data or schemas (protobuf, SQL, tables), compiling bundled C code (`cc` crate, [guide 06](06-unsafe-ffi-macros.md)), finding system libraries (`pkg-config`), and passing build information to the code.

| Instruction | Effect |
|---|---|
| `cargo::rerun-if-changed=PATH` | rerun only when this file (or directory) changes; without any, the script reruns when *any* file in the package changes |
| `cargo::rerun-if-env-changed=VAR` | rerun when an environment variable changes |
| `cargo::rustc-env=VAR=VALUE` | set an environment variable for the crate's compilation (read with `env!`) |
| `cargo::rustc-cfg=NAME` | enable `#[cfg(NAME)]` in the crate |
| `cargo::rustc-check-cfg=cfg(NAME)` | declare that cfg so `unexpected_cfgs` does not warn |
| `cargo::rustc-link-lib=NAME`, `cargo::rustc-link-search=PATH` | link a native library ([guide 06](06-unsafe-ffi-macros.md)) |
| `cargo::warning=MESSAGE` | show a warning to the user |
| `cargo::error=MESSAGE` | fail the build with a message |
| `cargo::metadata=KEY=VALUE` | pass data to the build scripts of dependent packages (with `links`) |

Cargo gives the script information through environment variables: `OUT_DIR` (the only place it may write), `TARGET`, `HOST`, `PROFILE`, `OPT_LEVEL`, `CARGO_MANIFEST_DIR`, `CARGO_PKG_*`, `CARGO_CFG_TARGET_OS` and friends (the **target**'s cfg values; remember that the script runs on the host), and `CARGO_FEATURE_<NAME>` for each enabled feature. (The older single-colon syntax `cargo:KEY=VALUE` still works; `cargo::` needs Rust 1.77+.)

### A real code generator

The data: a CSV of currencies. The build script turns it into Rust source in `OUT_DIR`; the crate `include!`s it. Any change to the CSV regenerates the code, and the generated table is checked by the compiler like hand-written code.

```toml
# file: codegen/Cargo.toml
[package]
name = "codegen"
version = "0.1.0"
edition = "2024"
build = "build.rs"
```

```text
# file: codegen/data/currencies.csv
# code,name,minor_units,symbol
EUR,Euro,2,€
USD,US Dollar,2,$
JPY,Japanese Yen,0,¥
KWD,Kuwaiti Dinar,3,KD
```

```rust
// file: codegen/build.rs
use std::env;
use std::fmt::Write as _;
use std::fs;
use std::path::PathBuf;

fn main() {
    let input = "data/currencies.csv";
    println!("cargo::rerun-if-changed={input}");
    println!("cargo::rerun-if-env-changed=CODEGEN_EXTRA_CURRENCY");

    let mut rows: Vec<Vec<String>> = fs::read_to_string(input)
        .expect("read currencies.csv")
        .lines()
        .filter(|l| !l.starts_with('#') && !l.trim().is_empty())
        .map(|l| l.split(',').map(|f| f.trim().to_string()).collect())
        .collect();
    if let Ok(extra) = env::var("CODEGEN_EXTRA_CURRENCY") {
        rows.push(extra.split(',').map(str::to_string).collect());
    }

    let mut code = String::from("// @generated by build.rs from data/currencies.csv. Do not edit.\n\n");
    writeln!(code, "pub const ALL: [Currency; {}] = [", rows.len()).unwrap();
    for r in &rows {
        if r.len() != 4 {
            println!("cargo::error=bad row in {input}: {r:?}");
            return;
        }
        writeln!(code, "    Currency {{ code: {:?}, name: {:?}, minor_units: {}, symbol: {:?} }},",
                 r[0], r[1], r[2], r[3]).unwrap();
    }
    code.push_str("];\n\npub fn lookup(code: &str) -> Option<&'static Currency> {\n    match code {\n");
    for (i, r) in rows.iter().enumerate() {
        writeln!(code, "        {:?} => Some(&ALL[{i}]),", r[0]).unwrap();
    }
    code.push_str("        _ => None,\n    }\n}\n");

    let out = PathBuf::from(env::var("OUT_DIR").unwrap()).join("currencies.rs");
    fs::write(&out, code).unwrap();

    // Information for the crate
    println!("cargo::rustc-env=BUILD_TARGET={}", env::var("TARGET").unwrap());
    println!("cargo::rustc-env=BUILD_PROFILE={}", env::var("PROFILE").unwrap());
    println!("cargo::rustc-check-cfg=cfg(has_three_decimal_currency)");
    if rows.iter().any(|r| r[2] == "3") {
        println!("cargo::rustc-cfg=has_three_decimal_currency");
    }
    println!("cargo::warning=generated {} currencies", rows.len());
}
```

```rust
// file: codegen/src/main.rs
#[derive(Debug)]
pub struct Currency {
    pub code: &'static str,
    pub name: &'static str,
    pub minor_units: u32,
    pub symbol: &'static str,
}

include!(concat!(env!("OUT_DIR"), "/currencies.rs"));

fn format_amount(minor: i64, cur: &Currency) -> String {
    let scale = 10i64.pow(cur.minor_units);
    if cur.minor_units == 0 {
        format!("{}{}", cur.symbol, minor)
    } else {
        format!("{}{}.{:0width$}", cur.symbol, minor / scale, minor % scale, width = cur.minor_units as usize)
    }
}

fn main() {
    println!("built for {} ({} profile)", env!("BUILD_TARGET"), env!("BUILD_PROFILE"));
    for c in &ALL {
        println!("{} {:<14} {}", c.code, c.name, format_amount(123456, c));
    }
    println!("lookup(\"JPY\") = {:?}", lookup("JPY").map(|c| c.name));
    if cfg!(has_three_decimal_currency) {
        println!("a currency with 3 decimals is configured");
    }
    let generated = include_str!(concat!(env!("OUT_DIR"), "/currencies.rs"));
    println!("--- generated code, first lines ---");
    for line in generated.lines().take(4) {
        println!("{line}");
    }
}
```

```console
$ cd codegen
$ cargo run 2>&1 | grep -v -e Finished -e Running
   Compiling codegen v0.1.0 (<any>/codegen)
warning: codegen@0.1.0: generated 4 currencies
built for x86_64-unknown-linux-gnu (debug profile)
EUR Euro           €1234.56
USD US Dollar      $1234.56
JPY Japanese Yen   ¥123456
KWD Kuwaiti Dinar  KD123.456
lookup("JPY") = Some("Japanese Yen")
a currency with 3 decimals is configured
--- generated code, first lines ---
// @generated by build.rs from data/currencies.csv. Do not edit.

pub const ALL: [Currency; 4] = [
    Currency { code: "EUR", name: "Euro", minor_units: 2, symbol: "€" },
$ cargo run -q
built for x86_64-unknown-linux-gnu (debug profile)
EUR Euro           €1234.56
USD US Dollar      $1234.56
JPY Japanese Yen   ¥123456
KWD Kuwaiti Dinar  KD123.456
lookup("JPY") = Some("Japanese Yen")
a currency with 3 decimals is configured
--- generated code, first lines ---
// @generated by build.rs from data/currencies.csv. Do not edit.

pub const ALL: [Currency; 4] = [
    Currency { code: "EUR", name: "Euro", minor_units: 2, symbol: "€" },
$ echo 'CHF,Swiss Franc,2,CHF ' >> data/currencies.csv
$ cargo run 2>&1 | grep -e warning -e Compiling -e CHF
   Compiling codegen v0.1.0 (<any>/codegen)
warning: codegen@0.1.0: generated 5 currencies
CHF Swiss Franc    CHF1234.56
$ CODEGEN_EXTRA_CURRENCY='GBP,Pound Sterling,2,£' cargo run -q | grep GBP
GBP Pound Sterling £1234.56
```

Points to notice:

- `cargo::warning` lines are shown only when the package itself is compiled (and, for dependencies, only with `-vv`): the second `cargo run -q` reused the cached build, so the script did not run and printed nothing.
- Changing the CSV triggered the script again because of `rerun-if-changed`; so did changing `CODEGEN_EXTRA_CURRENCY` because of `rerun-if-env-changed`.
- The build script runs on the **host**. When cross-compiling, use `CARGO_CFG_TARGET_OS`/`TARGET`, never `cfg!(target_os = …)` inside `build.rs`, to make decisions about the target.
- Build scripts slow down builds (they are compiled and run first) and are arbitrary code (a supply-chain risk). Keep them small, and do not use them for things `cfg` attributes can do.
- For larger generators, a separate `xtask` binary in the workspace that writes generated files **into the repository** is an alternative: the generated code is then reviewed and versioned, and normal builds do not run the generator.

---

## 10. Cargo configuration and aliases

`Cargo.toml` describes a package; **`.cargo/config.toml`** configures Cargo itself: aliases, environment variables, build flags, linkers, registries, network settings. Cargo reads every `config.toml` from the current directory upward to the root, then `$CARGO_HOME/config.toml` (usually `~/.cargo/config.toml`), merging them with the closest one winning. Environment variables `CARGO_<SECTION>_<KEY>` and the `--config KEY=VALUE` command-line flag override files.

```toml
# file: config-demo/Cargo.toml
[package]
name = "config-demo"
version = "0.1.0"
edition = "2024"
```

```toml
# file: config-demo/.cargo/config.toml
[alias]
# `cargo hello` runs the binary quietly; aliases may contain any cargo arguments
hello = "run -q --bin config-demo"
# a list form avoids quoting problems
lint = ["clippy", "--all-targets", "--", "-D", "warnings"]
# aliases can use other aliases
greet-us = ["hello", "--", "--formal"]

[env]
ORDERS_REGION = "eu"                                   # set for builds, runs and tests
ORDERS_DATA = { value = "data", relative = true }      # made absolute, relative to this config's parent dir
APP_LOG = { value = "info", force = false }            # does not override an existing environment value

[build]
# target-dir = "/fast-disk/target"     # move target/
# jobs = 4
# rustflags = ["-C", "target-cpu=native"]   # flags for every crate (see the caveat below)

[term]
color = "auto"

# [target.x86_64-unknown-linux-gnu]
# linker = "clang"
# rustflags = ["-C", "link-arg=-fuse-ld=mold"]     # a faster linker
# runner = "valgrind"                               # `cargo run`/`test` run binaries through this

# [net]
# offline = true
# git-fetch-with-cli = true
```

```rust
// file: config-demo/src/main.rs
fn main() {
    let formal = std::env::args().any(|a| a == "--formal");
    let region = std::env::var("ORDERS_REGION").unwrap_or_else(|_| "unset".into());
    let data = std::env::var("ORDERS_DATA").unwrap_or_default();
    let log = std::env::var("APP_LOG").unwrap_or_default();
    println!("{} region={region} data ends with config-demo/data: {} log={log}",
             if formal { "Good day." } else { "hi!" }, data.ends_with("config-demo/data"));
}
```

```console
$ cd config-demo
$ cargo hello
hi! region=eu data ends with config-demo/data: true log=info
$ cargo greet-us
Good day. region=eu data ends with config-demo/data: true log=info
$ APP_LOG=debug cargo hello
hi! region=eu data ends with config-demo/data: true log=debug
$ cargo --config 'env.ORDERS_REGION="us"' hello
hi! region=us data ends with config-demo/data: true log=info
$ CARGO_ALIAS_HI='run -q' cargo hi
hi! region=eu data ends with config-demo/data: true log=info
```

A few configuration facts that save time:

- **`rustflags` replace, they do not add.** `RUSTFLAGS` (environment), `build.rustflags` and `target.<triple>.rustflags` are alternatives: the first one found wins, the others are ignored. Changing them rebuilds everything, including dependencies.
- `[env]` values are given to the compiler, build scripts, and to the programs that `cargo run` and `cargo test` start; they do not change your shell.
- Keep **project** settings (aliases, `[env]`, target linkers) in the repository's `.cargo/config.toml`. Keep **personal** settings (a faster linker, a shared `target-dir`, credentials) in `~/.cargo/config.toml`. Credentials themselves go into `~/.cargo/credentials.toml` (written by `cargo login`) or a credential provider, never into a committed file.
- `cargo config get` exists but is still unstable (nightly only) in Cargo 1.100; the [configuration reference](https://doc.rust-lang.org/cargo/reference/config.html) lists every key.

---

## 11. Vendoring, offline builds and private registries

### Vendoring

`cargo vendor` copies the source of every dependency into a `vendor/` directory and prints the configuration that tells Cargo to use it instead of crates.io. Use it for air-gapped builds, for distribution packaging (Debian, Fedora), or to audit exactly what gets compiled.

```toml
# file: vendor-demo/Cargo.toml
[package]
name = "vendor-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
itoa = "1.0.19"
```

```rust
// file: vendor-demo/src/main.rs
fn main() {
    let mut buf = itoa::Buffer::new();
    println!("itoa formatted: {}", buf.format(1_796_725_800u64));
}
```

```console
$ cd vendor-demo
$ cargo vendor 2>&1 | grep -v -e Blocking -e 'Updating crates.io' -e Locking -e Adding
   Vendoring itoa v1.0.19 (<any>) to vendor/itoa
To use vendored sources, add this to your .cargo/config.toml for this project:

[source.crates-io]
replace-with = "vendored-sources"

[source.vendored-sources]
directory = "vendor"
$ ls vendor vendor/itoa | head -12
vendor:
itoa

vendor/itoa:
Cargo.lock
Cargo.toml
Cargo.toml.orig
LICENSE-APACHE
LICENSE-MIT
README.md
benches
src
$ mkdir -p .cargo && cargo vendor -q > .cargo/config.toml
$ cargo run -q --offline
itoa formatted: 1796725800
$ cargo tree --offline
vendor-demo v0.1.0 (<any>/vendor-demo)
└── itoa v1.0.19
```

With the source replacement in place, Cargo resolves `crates-io` packages from `vendor/` and verifies them against the checksums in `vendor/*/.cargo-checksum.json`, so a vendored file cannot be edited without Cargo noticing (use `[patch]` to change a dependency instead). Commit `vendor/` and `.cargo/config.toml` together, and rerun `cargo vendor` after every dependency change.

`--offline` also works **without** vendoring, as long as everything needed is already in Cargo's download cache (`~/.cargo/registry`); `cargo fetch` fills the cache ahead of time (for example in a Docker layer before copying the source).

### Private registries (not run here)

Companies publish internal crates to a private registry: a hosted service (Cloudsmith, JFrog Artifactory, Kellnr, Shipyard), or a self-hosted index. Since Cargo 1.68 the **sparse** protocol (plain HTTPS) is the simplest way to serve one. Configuration (shown, not run: it needs a registry server):

```toml
# .cargo/config.toml (in the repository, or ~/.cargo/config.toml)
[registries.company]
index = "sparse+https://crates.example.com/api/v1/crates/"
credential-provider = "cargo:token"      # or "cargo:libsecret", "cargo:macos-keychain", "cargo:wincred"

[registry]
global-credential-providers = ["cargo:libsecret", "cargo:token"]

# Optional: redirect crates.io itself to an internal mirror
# [source.crates-io]
# replace-with = "company-mirror"
# [source.company-mirror]
# registry = "sparse+https://mirror.example.com/index/"
```

```toml
# Cargo.toml of a crate that uses and publishes to it
[package]
publish = ["company"]                 # refuse to publish anywhere else (protects against leaks to crates.io)

[dependencies]
billing = { version = "2.1", registry = "company" }
```

```sh
cargo login --registry company           # stores a token with the configured provider
cargo publish --registry company
CARGO_REGISTRIES_COMPANY_TOKEN=... cargo publish --registry company   # in CI
```

---

## 12. MSRV and `rust-version`

The **minimum supported Rust version** (MSRV) is the oldest compiler a package promises to build with. Declare it with `rust-version` in `[package]` (or `[workspace.package]`). Cargo then:

1. refuses to build the package with an older toolchain, with a clear message instead of obscure compile errors;
2. with resolver `"3"` (the default in edition 2024), **prefers dependency versions whose own `rust-version` is compatible** when it resolves the lock file;
3. lets `cargo add` pick a compatible version.

What happens when the toolchain is too old (simulated with a future version):

```toml
# file: msrv-demo/Cargo.toml
[package]
name = "msrv-demo"
version = "0.1.0"
edition = "2024"
rust-version = "1.200"
```

```rust
// file: msrv-demo/src/main.rs
fn main() {
    println!("needs a very new compiler");
}
```

```console
$ cd msrv-demo
$ cargo build -q
error: rustc 1.100.1 is not supported by the following package:
  msrv-demo@0.1.0 requires rustc 1.200
$ cargo build -q --ignore-rust-version && echo "built anyway"
built anyway
```

### The MSRV-aware resolver

An old MSRV meets new dependencies. Here a package declares Rust 1.60 and depends on `semver = "1"`. The newest `semver` (1.0.28) requires Rust 1.68, so the resolver picks the newest one that does not:

```toml
# file: msrv-old/Cargo.toml
[package]
name = "msrv-old"
version = "0.1.0"
edition = "2021"
rust-version = "1.60"
resolver = "3"           # edition 2021 defaults to resolver 2; opt in to MSRV-aware resolution

[dependencies]
semver = "1"
```

```rust
// file: msrv-old/src/main.rs
fn main() {
    println!("{}", semver::Version::parse("1.2.3").unwrap());
}
```

```console
$ cd msrv-old
$ cargo generate-lockfile 2>&1 | grep -v -e Blocking -e 'Updating crates.io'
     Locking 1 package to highest Rust 1.60 compatible version
      Adding semver v1.0.26 (available: v1.0.28, requires Rust 1.68)
$ cargo run -q
1.2.3
```

The preference can be changed in `.cargo/config.toml` with `[resolver] incompatible-rust-versions = "allow"` (ignore `rust-version`, the resolver-2 behavior) or `"fallback"` (the default with resolver 3).

How to choose and keep an MSRV:

- Applications usually track the latest stable and need no MSRV. Libraries choose a policy: "latest stable", "N releases back" (common: the last 6 to 12 months), or "what Debian stable ships".
- **Test it in CI**: a job that installs exactly that version (`rustup toolchain install 1.85`, then `cargo +1.85 check --all-targets`). Declaring an MSRV you never test is worse than declaring none. [Section 29](#29-continuous-integration) has the job.
- `cargo-msrv` (0.19.6) finds the actual minimum by bisecting toolchains: `cargo msrv find`, and checks it: `cargo msrv verify`.
- Clippy reads `rust-version` and does not suggest APIs newer than it ([section 15](#15-clippy-and-lints)).
- Raising the MSRV is a change your users notice; many libraries treat it as a minor (not patch) release.

---

## 13. rustup, toolchains and components

`rustup` manages **toolchains**: a toolchain is a channel or a version (`stable`, `beta`, `nightly`, `1.85.0`, `nightly-2026-11-01`) for a host triple, with its **components** (`rustc`, `cargo`, `rust-std`, `clippy`, `rustfmt`, `rust-docs`, `rust-src`, `rust-analyzer`, `llvm-tools`, `miri`…) and its **targets** (the precompiled standard libraries for other platforms, [section 28](#28-cross-compilation)).

```console
$ rustup --version 2>&1 | head -1
rustup 1.29.3 (edbc831ce 2026-11-02)
$ rustc --version
rustc 1.100.1 (20ddd0171 2026-11-25)
$ cargo --version
cargo 1.100.1 (3acc79c0c 2026-11-05)
$ rustup toolchain list | grep default
stable-x86_64-unknown-linux-gnu (active, default)
$ rustup component list --installed | grep -E '^(cargo|clippy|rustc|rustfmt|rust-docs|rust-src|rust-analyzer|llvm-tools)'
cargo-x86_64-unknown-linux-gnu
clippy-x86_64-unknown-linux-gnu
llvm-tools-x86_64-unknown-linux-gnu
rust-analyzer-x86_64-unknown-linux-gnu
rust-docs-x86_64-unknown-linux-gnu
rust-src
rustc-x86_64-unknown-linux-gnu
rustfmt-x86_64-unknown-linux-gnu
$ rustup which cargo
<any>/toolchains/stable-x86_64-unknown-linux-gnu/bin/cargo
```

The commands that change the installation (not run here, because they modify the machine):

```console
$ # skip-test: these commands change the installed toolchains
$ rustup update                              # update every installed toolchain (and rustup itself)

   stable-x86_64-unknown-linux-gnu unchanged - rustc 1.100.1 (20ddd0171 2026-11-25)
  nightly-x86_64-unknown-linux-gnu unchanged - rustc 1.102.0-nightly (0d885462f 2026-12-07)
     1.85-x86_64-unknown-linux-gnu unchanged - rustc 1.85.1 (4eb161250 2025-03-15)

info: checking for self-update (current version: 1.29.3)
info: cleaning up downloads & tmp directories
$ rustup toolchain install 1.85              # an exact version, e.g. your MSRV
info: syncing channel updates for 1.85-x86_64-unknown-linux-gnu

  1.85-x86_64-unknown-linux-gnu unchanged - rustc 1.85.1 (4eb161250 2025-03-15)

info: checking for self-update (current version: 1.29.3)
$ rustup toolchain install nightly --profile minimal --component miri,rust-src
info: syncing channel updates for nightly-x86_64-unknown-linux-gnu
info: latest update on 2026-12-08 for version 1.102.0-nightly (0d885462f 2026-12-07)
info: component miri is up to date
info: component rust-src is up to date

  nightly-x86_64-unknown-linux-gnu unchanged - rustc 1.102.0-nightly (0d885462f 2026-12-07)

info: checking for self-update (current version: 1.29.3)
$ rustup default stable                      # the toolchain used outside any override
info: using existing install for stable-x86_64-unknown-linux-gnu
info: default toolchain set to stable-x86_64-unknown-linux-gnu

  stable-x86_64-unknown-linux-gnu unchanged - rustc 1.100.1 (20ddd0171 2026-11-25)
$ rustup component add clippy rustfmt llvm-tools rust-src
info: component clippy is up to date
info: component rustfmt is up to date
info: component llvm-tools is up to date
info: component rust-src is up to date
$ rustup target add x86_64-unknown-linux-musl aarch64-unknown-linux-gnu
info: component rust-std for target x86_64-unknown-linux-musl is up to date
info: component rust-std for target aarch64-unknown-linux-gnu is up to date
$ rustup self uninstall


Thanks for hacking in Rust!

This will uninstall all Rust toolchains and data, and remove
$HOME/.cargo/bin from your PATH environment variable.

Continue? (y/N) error: unable to read from stdin for confirmation: no lines found from stdin
```

Installation **profiles** decide which components come by default: `minimal` (rustc, cargo, rust-std), `default` (plus rustfmt, clippy, rust-docs), `complete`. CI jobs usually use `--profile minimal` and add what they need.

### Choosing the toolchain per command and per project

Which toolchain runs is decided in this order (first match wins):

1. `cargo +nightly test`, `rustc +1.85 --version`: the `+toolchain` shorthand on the command line;
2. the `RUSTUP_TOOLCHAIN` environment variable;
3. a directory override set with `rustup override set nightly` (stored in rustup's settings, not in the project);
4. a **`rust-toolchain.toml`** file in the current directory or a parent;
5. the default toolchain.

```console
$ cargo +nightly --version | cut -d' ' -f1-2
cargo 1.102.0-nightly
$ RUSTUP_TOOLCHAIN=stable rustc --version
rustc 1.100.1 (20ddd0171 2026-11-25)
```

A `rust-toolchain.toml` committed to the repository makes everybody, including CI, use the same toolchain and components. rustup installs a missing toolchain or component automatically the first time a command runs in that directory.

```toml
# file: pinned/rust-toolchain.toml
[toolchain]
channel = "stable"                 # or "1.100.1", "nightly-2026-11-20", "beta"
components = ["rustfmt", "clippy"]
targets = ["x86_64-unknown-linux-musl"]
profile = "minimal"
```

```toml
# file: pinned/Cargo.toml
[package]
name = "pinned"
version = "0.1.0"
edition = "2024"
```

```rust
// file: pinned/src/main.rs
fn main() {
    println!("built with the pinned toolchain");
}
```

```console
$ cd pinned
$ rustup show active-toolchain
stable-x86_64-unknown-linux-gnu (overridden by '<any>/pinned/rust-toolchain.toml')
$ cargo run -q
built with the pinned toolchain
```

Pinning to an exact version (`channel = "1.100.1"`) gives fully reproducible builds but must be bumped by hand; pinning to `stable` gives "the latest stable" with the listed components. Projects that need nightly features pin a dated nightly (`nightly-2026-11-20`) so that a broken nightly does not break them. Other rustup commands worth knowing: `rustup doc --std` (offline documentation), `rustup doc --book`, `rustup check` (are updates available?), `rustup run nightly cargo build`.

---

## 14. rustfmt

`rustfmt` formats code in the **one** official style (the Rust Style Guide). Almost every Rust project runs it, which is why Rust code looks the same everywhere and why style never comes up in reviews. `cargo fmt` formats every target of the package (or `--all` for the workspace); `cargo fmt --check` only reports, for CI.

```toml
# file: fmt-demo/Cargo.toml
[package]
name = "fmt-demo"
version = "0.1.0"
edition = "2024"
```

```rust
// file: fmt-demo/src/main.rs
use std::collections::{HashMap,BTreeMap};
fn total(items:&[(  &str,u32,u64)])->u64{items.iter().map(|(_,q,p)|*q as u64**p).sum()}
fn main(){
    let items=vec![("pen",3,450),("ink",1,1200)];
  let mut by_sku:HashMap<&str,u64>=HashMap::new();
    for (sku,q,p) in &items { by_sku.insert(sku, *q as u64 * p); }
    let sorted: BTreeMap<_,_> = by_sku.into_iter().collect();
    println!("{} {:?}",total(&items),sorted);
    #[rustfmt::skip]
    let matrix = [
        1, 0, 0,
        0, 1, 0,
        0, 0, 1,
    ];
    println!("{}", matrix.len());
}
```

```console
$ cd fmt-demo
$ cargo fmt --check
Diff in <any>/fmt-demo/src/main.rs:1:
 // file: fmt-demo/src/main.rs
-use std::collections::{HashMap,BTreeMap};
-fn total(items:&[(  &str,u32,u64)])->u64{items.iter().map(|(_,q,p)|*q as u64**p).sum()}
-fn main(){
-    let items=vec![("pen",3,450),("ink",1,1200)];
-  let mut by_sku:HashMap<&str,u64>=HashMap::new();
-    for (sku,q,p) in &items { by_sku.insert(sku, *q as u64 * p); }
-    let sorted: BTreeMap<_,_> = by_sku.into_iter().collect();
-    println!("{} {:?}",total(&items),sorted);
+use std::collections::{BTreeMap, HashMap};
+fn total(items: &[(&str, u32, u64)]) -> u64 {
+    items.iter().map(|(_, q, p)| *q as u64 * *p).sum()
+}
+fn main() {
+    let items = vec![("pen", 3, 450), ("ink", 1, 1200)];
+    let mut by_sku: HashMap<&str, u64> = HashMap::new();
+    for (sku, q, p) in &items {
+        by_sku.insert(sku, *q as u64 * p);
+    }
+    let sorted: BTreeMap<_, _> = by_sku.into_iter().collect();
+    println!("{} {:?}", total(&items), sorted);
     #[rustfmt::skip]
     let matrix = [
         1, 0, 0,
$ echo "exit code $?"
exit code 0
$ cargo fmt
$ cat src/main.rs
// file: fmt-demo/src/main.rs
use std::collections::{BTreeMap, HashMap};
fn total(items: &[(&str, u32, u64)]) -> u64 {
    items.iter().map(|(_, q, p)| *q as u64 * *p).sum()
}
fn main() {
    let items = vec![("pen", 3, 450), ("ink", 1, 1200)];
    let mut by_sku: HashMap<&str, u64> = HashMap::new();
    for (sku, q, p) in &items {
        by_sku.insert(sku, *q as u64 * p);
    }
    let sorted: BTreeMap<_, _> = by_sku.into_iter().collect();
    println!("{} {:?}", total(&items), sorted);
    #[rustfmt::skip]
    let matrix = [
        1, 0, 0,
        0, 1, 0,
        0, 0, 1,
    ];
    println!("{}", matrix.len());
}
$ cargo fmt --check && echo "formatted"
formatted
```

`#[rustfmt::skip]` keeps hand-aligned code (tables, matrices) as written. Configuration lives in `rustfmt.toml` (or `.rustfmt.toml`) in the project root. Only a few options are stable; keep the file small, because the point of rustfmt is that everybody uses the same style:

```toml
# rustfmt.toml
edition = "2024"               # normally taken from Cargo.toml by cargo fmt
max_width = 100                # the default is 100
use_small_heuristics = "Max"   # put more on one line when it fits
newline_style = "Unix"
# Unstable options (imports_granularity, group_imports, wrap_comments...) need
# a nightly rustfmt: cargo +nightly fmt
```

The `style_edition` key (or the package's edition) selects the style version: edition 2024 brought the "2024 style edition", which, among smaller changes, sorts names "version-sort" style (`u8` before `u16`). Editors run rustfmt on save through rust-analyzer; configure that once and you rarely need the command.

---

## 15. Clippy and lints

A **lint** is a check with a configurable **level**. The compiler has about a hundred lints (`unused_variables`, `dead_code`, `unused_must_use`, `unexpected_cfgs`…); Clippy adds over 800, grouped by purpose:

| Clippy group | Default level | Catches |
|---|---|---|
| `clippy::correctness` | deny | code that is outright wrong |
| `clippy::suspicious` | warn | code that is most likely wrong |
| `clippy::style` | warn | non-idiomatic code |
| `clippy::complexity` | warn | needlessly complicated code |
| `clippy::perf` | warn | needlessly slow code |
| `clippy::pedantic` | allow | stricter checks with some false positives |
| `clippy::nursery` | allow | new lints still being tuned |
| `clippy::restriction` | allow | rules you opt into one by one (`unwrap_used`, `print_stdout`…); never enable the whole group |
| `clippy::cargo` | allow | manifest problems (missing metadata, duplicate versions) |

| Level | Effect |
|---|---|
| `allow` | silence the lint |
| `expect` | silence it, **and warn if it never fires** (so stale suppressions get noticed); Rust 1.81+ |
| `warn` | print a warning |
| `deny` | make it a compile error |
| `forbid` | like `deny`, and inner code cannot lower it again |

### Running Clippy

```toml
# file: lint-demo/Cargo.toml
[package]
name = "lint-demo"
version = "0.1.0"
edition = "2024"

[lints.rust]
unsafe_code = "forbid"
missing_debug_implementations = "warn"

[lints.clippy]
pedantic = { level = "warn", priority = -1 }   # the whole group, at a LOWER priority...
must_use_candidate = "allow"                    # ...so single lints can override it
unwrap_used = "warn"                            # from the restriction group
```

```rust
// file: lint-demo/src/main.rs
pub struct Inventory {
    pub items: Vec<(String, u32)>,
}

fn total(inv: &Inventory) -> u32 {
    let mut sum = 0;
    for i in 0..inv.items.len() {
        sum += inv.items[i].1;
    }
    sum
}

fn find(inv: &Inventory, name: &String) -> Option<u32> {
    match inv.items.iter().find(|(n, _)| n == name) {
        Some((_, q)) => Some(*q),
        None => None,
    }
}

fn main() {
    let inv = Inventory { items: vec![("pen".to_string(), 3), ("ink".to_string(), 1)] };
    if inv.items.len() == 0 {
        return;
    }
    let name = "pen".to_string();
    println!("{} {}", total(&inv), find(&inv, &name.clone()).unwrap());
}
```

```console
$ cd lint-demo
$ cargo clippy -q 2>&1 | grep -E '^(warning|error)'
warning: the loop variable `i` is only used to index `inv.items`
warning: manual implementation of `Option::map`
warning: length comparison to zero
warning: used `unwrap()` on an `Option` value
warning: type does not implement `std::fmt::Debug`; consider adding `#[derive(Debug)]` or a manual implementation
```

Each warning comes with an explanation and a link to the lint's documentation. Let Clippy fix what it can:

```console
$ cd lint-demo
$ cargo clippy --fix --allow-no-vcs -q 2>&1 | grep -E '^(warning|error)'
warning: the loop variable `i` is only used to index `inv.items`
warning: used `unwrap()` on an `Option` value
warning: type does not implement `std::fmt::Debug`; consider adding `#[derive(Debug)]` or a manual implementation
$ sed -n '5,25p' src/main.rs

fn total(inv: &Inventory) -> u32 {
    let mut sum = 0;
    for i in 0..inv.items.len() {
        sum += inv.items[i].1;
    }
    sum
}

fn find(inv: &Inventory, name: &String) -> Option<u32> {
    inv.items.iter().find(|(n, _)| n == name).map(|(_, q)| *q)
}

fn main() {
    let inv = Inventory { items: vec![("pen".to_string(), 3), ("ink".to_string(), 1)] };
    if inv.items.is_empty() {
        return;
    }
    let name = "pen".to_string();
    println!("{} {}", total(&inv), find(&inv, &name.clone()).unwrap());
}
```

`--fix` applied the suggestions marked as machine-applicable: the `match` became `.map(...)` and `len() == 0` became `is_empty()`. It left the rest for a human: rewriting the index loop as `inv.items.iter().map(|(_, q)| q).sum()`, deciding what to do instead of `unwrap()`, and adding `#[derive(Debug)]` (asked for by the rustc lint `missing_debug_implementations` that the manifest enabled). Clippy did not flag `&String` (`ptr_arg`) or the needless `clone()` here; no linter finds everything. (`--allow-no-vcs` is needed only because this directory is not a git repository; normally Clippy refuses to fix files with uncommitted changes.)

### `#[expect]`, scoped levels and reasons

```rust
// file: lint-demo/src/bin/levels.rs
// Crate-wide levels: inner attributes at the top of main.rs / lib.rs
#![warn(clippy::print_stdout)]

#[expect(dead_code, reason = "kept for the v2 API")]
fn legacy() -> u32 {
    1
}

#[expect(clippy::needless_return, reason = "demo: this expectation is never fulfilled")]
fn fine() -> u32 {
    2
}

#[allow(clippy::print_stdout)]      // narrowest scope possible
fn main() {
    println!("{}", fine());
}
```

```console
$ cd lint-demo
$ touch src/bin/levels.rs
$ cargo clippy -q --bin levels 2>&1 | grep -A3 -E '^warning'
warning: this lint expectation is unfulfilled
  --> src/bin/levels.rs:10:10
   |
10 | #[expect(clippy::needless_return, reason = "demo: this expectation is never fulfilled")]
```

The unfulfilled `#[expect]` is itself reported (`unfulfilled_lint_expectations`): that is the advantage over `#[allow]`, which silently stays forever.

### Where to configure lints

- **`[lints]` in `Cargo.toml`** (Cargo 1.74+), as above, for the whole package; `[workspace.lints]` plus `[lints] workspace = true` for a workspace ([section 6](#6-workspaces)). Groups need `priority = -1` so that individual entries override them.
- **Attributes** for a module, function or statement: `#[allow(...)]`, `#[expect(..., reason = "...")]`; crate-wide with `#![warn(...)]` at the top of `lib.rs`/`main.rs`.
- **`clippy.toml`** (or `.clippy.toml`) for lint *parameters*:

```toml
# clippy.toml
msrv = "1.85"                          # normally read from rust-version
too-many-arguments-threshold = 8
cognitive-complexity-threshold = 30
disallowed-methods = [
    { path = "std::env::set_var", reason = "configuration is passed explicitly" },
    { path = "std::thread::sleep", reason = "use tokio::time::sleep in async code" },
]
disallowed-types = [{ path = "std::collections::HashMap", reason = "use FxHashMap in this crate" }]
```

- **On the command line**, for CI: `cargo clippy --all-targets --all-features -- -D warnings` turns every warning into an error. Keep warnings as warnings locally, and fail only in CI. (Cargo 1.97 also stabilized `build.warnings = "deny"` in `.cargo/config.toml`, or `CARGO_BUILD_WARNINGS=deny`, which does the same for local packages without touching `RUSTFLAGS`.)

Lints worth knowing (rustc and Clippy):

| Lint | Catches |
|---|---|
| `unused_must_use` (rustc, warn) | ignored `Result`s and other `#[must_use]` values |
| `unsafe_code` (rustc, allow) | any `unsafe`; `forbid` it in crates that need none |
| `missing_docs` (rustc, allow) | undocumented public items |
| `unreachable_pub` (rustc, allow) | `pub` items not reachable from outside the crate |
| `unexpected_cfgs` (rustc, warn) | `#[cfg]` names or values that do not exist (typos in features) |
| `clippy::unwrap_used`, `clippy::expect_used` | panicking shortcuts in production code |
| `clippy::dbg_macro`, `clippy::todo`, `clippy::print_stdout` | debugging leftovers |
| `clippy::needless_pass_by_value`, `clippy::redundant_clone`, `clippy::large_enum_variant` | needless copies and memory |
| `clippy::await_holding_lock` | a `MutexGuard` held across `.await` (deadlock risk, [guide 05](05-concurrency-and-async.md)) |
| `clippy::undocumented_unsafe_blocks` | `unsafe` without a `// SAFETY:` comment ([guide 06](06-unsafe-ffi-macros.md)) |
| `clippy::cast_possible_truncation`, `clippy::cast_sign_loss` (pedantic) | lossy `as` casts |

The full list with examples is at <https://rust-lang.github.io/rust-clippy/stable/>. Other attributes that shape APIs and warnings (`#[must_use]`, `#[deprecated]`, `#[non_exhaustive]`, `#[track_caller]`, `#[diagnostic::on_unimplemented]`) are covered in [guide 10](10-idioms-design-troubleshooting.md).

---

## 16. Unit tests

Rust's test framework (`libtest`) is built in. A **test** is a function marked `#[test]`; it passes if it returns without panicking (or returns `Ok`). **Unit tests** live next to the code, usually in a `tests` module compiled only for testing (`#[cfg(test)]`), so they can also test private functions.

```toml
# file: calc/Cargo.toml
[package]
name = "calc"
version = "0.1.0"
edition = "2024"
```

```rust
// file: calc/src/lib.rs
//! Order arithmetic used by the examples in this guide.

/// Total of `quantity` items at `unit_cents` each, or `None` on overflow.
pub fn line_total(quantity: u32, unit_cents: u64) -> Option<u64> {
    unit_cents.checked_mul(u64::from(quantity))
}

/// Applies a percentage discount, rounding half up to the cent.
pub fn discount(cents: u64, percent: u8) -> u64 {
    assert!(percent <= 100, "discount over 100%: {percent}");
    let off = (cents * u64::from(percent) + 50) / 100;
    cents - off
}

/// Splits `cents` into `parts` amounts that differ by at most one cent.
pub fn split(cents: u64, parts: u64) -> Result<Vec<u64>, String> {
    if parts == 0 {
        return Err("cannot split into 0 parts".to_string());
    }
    let base = cents / parts;
    let extra = cents % parts;
    Ok((0..parts).map(|i| base + u64::from(i < extra)).collect())
}

/// "12.00" style amounts print without cents on receipts.
pub fn receipt_label(cents: u64) -> String {
    if is_round(cents) { format!("{}", cents / 100) } else { format!("{}.{:02}", cents / 100, cents % 100) }
}

fn is_round(cents: u64) -> bool {          // private: callers outside cannot use it, unit tests can
    cents % 100 == 0
}

#[cfg(test)]                                // compiled only for `cargo test`
mod tests {
    use super::*;                           // the parent module's items, private ones included

    #[test]
    fn line_total_multiplies() {
        assert_eq!(line_total(3, 450), Some(1350));
    }

    #[test]
    fn line_total_detects_overflow() {
        assert_eq!(line_total(2, u64::MAX), None);
    }

    #[test]
    fn discount_rounds_half_up() {
        assert_eq!(discount(1000, 15), 850);
        assert_eq!(discount(999, 50), 499, "999 minus 499.5 rounded up is 499");
    }

    #[test]
    fn split_spreads_the_remainder() {
        let parts = split(1000, 3).unwrap();
        assert_eq!(parts, vec![334, 333, 333]);
        assert_eq!(parts.iter().sum::<u64>(), 1000);
    }

    #[test]
    fn private_helpers_are_testable() {
        assert!(is_round(1200));
        assert!(!is_round(1250), "1250 cents is not a whole amount");
    }

    // A test may return Result: `?` then works inside it, and Err fails the test
    #[test]
    fn split_with_question_mark() -> Result<(), String> {
        let parts = split(10, 2)?;
        assert_eq!(parts, [5, 5]);
        Ok(())
    }

    #[test]
    fn split_rejects_zero_parts() {
        let err = split(10, 0).unwrap_err();
        assert!(err.contains("0 parts"), "unexpected message: {err}");
        assert!(matches!(split(10, 0), Err(msg) if msg.starts_with("cannot")));
    }

    #[test]
    #[should_panic(expected = "over 100%")]   // passes only if it panics with this text
    fn discount_over_100_panics() {
        discount(100, 101);
    }

    #[test]
    #[ignore = "slow: run with --ignored"]
    fn exhaustive_split_check() {
        for cents in 0..20_000 {
            for parts in 1..50 {
                assert_eq!(split(cents, parts).unwrap().iter().sum::<u64>(), cents);
            }
        }
    }
}
```

```console
$ cd calc
$ cargo test -- --test-threads=1
   Compiling calc v0.1.0 (<any>)
    Finished `test` profile [unoptimized + debuginfo] target(s) in <any>
     Running unittests src/lib.rs (<any>)

running 9 tests
test tests::discount_over_100_panics - should panic ... ok
test tests::discount_rounds_half_up ... ok
test tests::exhaustive_split_check ... ignored, slow: run with --ignored
test tests::line_total_detects_overflow ... ok
test tests::line_total_multiplies ... ok
test tests::private_helpers_are_testable ... ok
test tests::split_rejects_zero_parts ... ok
test tests::split_spreads_the_remainder ... ok
test tests::split_with_question_mark ... ok

test result: ok. 8 passed; 0 failed; 1 ignored; 0 measured; 0 filtered out; finished in <any>

   Doc-tests calc

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
```

Tests normally run **in parallel** on several threads, so their result lines come in an unpredictable order; `--test-threads=1` (used here to get a stable listing) runs them one by one, in alphabetical order. The binary for unit tests is run first, then each integration test, then the doc tests. The **assertion macros**:

| Macro | Fails when | Notes |
|---|---|---|
| `assert!(cond)` | `cond` is false | optional message: `assert!(x > 0, "x = {x}")` |
| `assert_eq!(a, b)` / `assert_ne!(a, b)` | not equal / equal | prints both values with `Debug`; both must be `PartialEq` + `Debug` |
| `assert!(matches!(value, Pattern if guard))` | the pattern does not match | for enums and errors |
| `debug_assert!` and friends | as above, debug builds only | not for tests |
| `#[should_panic(expected = "text")]` | no panic, or a message without `text` | always give `expected`, or any panic passes |

### What a failure looks like

```rust
// file: calc/tests/failing.rs
#[test]
fn a_test_that_fails() {
    let parts = calc::split(1000, 3).unwrap();
    println!("debug output from the test: {parts:?}");     // shown only for failing tests
    assert_eq!(parts, vec![333, 333, 334], "remainder should go to the last part");
}
```

```console
$ cd calc
$ cargo test -q --test failing 2>&1 | grep -v -e '^$' -e RUST_BACKTRACE
running 1 test
a_test_that_fails --- FAILED
failures:
---- a_test_that_fails stdout ----
debug output from the test: [334, 333, 333]
thread 'a_test_that_fails' (<any>) panicked at tests/failing.rs:6:5:
assertion `left == right` failed: remainder should go to the last part
  left: [334, 333, 333]
 right: [333, 333, 334]
failures:
    a_test_that_fails
test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
error: test failed, to rerun pass `--test failing`
```

Output printed by a test (`println!`) is **captured** and shown only if the test fails. `assert_eq!` prints `left` (the first argument) and `right`; the message after the comma is added. Delete the file before going on:

```console
$ cd calc
$ rm tests/failing.rs
```

### Selecting and controlling tests

Arguments before `--` go to Cargo, arguments after `--` go to the test binary:

```console
$ cd calc
$ cargo test -q split

running 4 tests
i...
test result: ok. 3 passed; 0 failed; 1 ignored; 0 measured; 5 filtered out; finished in <any>
$ cargo test -q -- --list
tests::discount_over_100_panics: test
tests::discount_rounds_half_up: test
tests::exhaustive_split_check: test
tests::line_total_detects_overflow: test
tests::line_total_multiplies: test
tests::private_helpers_are_testable: test
tests::split_rejects_zero_parts: test
tests::split_spreads_the_remainder: test
tests::split_with_question_mark: test
$ cargo test -q -- --ignored

running 1 test
.
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 8 filtered out; finished in <any>


running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
$ cargo test -q tests::line_total_multiplies -- --exact

running 1 test
.
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 8 filtered out; finished in <any>
```

| Command | Effect |
|---|---|
| `cargo test NAME` | run tests whose path contains `NAME` |
| `cargo test -- --exact NAME` | only the test with exactly this path |
| `cargo test -- --skip NAME` | skip matching tests (repeatable) |
| `cargo test -- --ignored` / `--include-ignored` | only ignored tests / all tests |
| `cargo test -- --nocapture` | show `println!` output of passing tests as it happens |
| `cargo test -- --show-output` | show captured output of passing tests at the end |
| `cargo test -- --test-threads=1` | run serially (tests that share global state, files, ports) |
| `cargo test -- --list` | list tests without running them |
| `cargo test --lib` / `--bins` / `--tests` / `--test NAME` / `--doc` / `--examples` | only some targets |
| `cargo test --no-run` | build, print the test executables' paths, do not run |
| `cargo test --release` | test optimized code (catches some overflow/timing assumptions) |
| `cargo test --no-fail-fast` | keep running other test binaries after one fails |

> Tests in one binary run on parallel threads **of the same process**. Anything process-wide is shared: the current directory, environment variables (and `set_var` is `unsafe`), global state, files with fixed names, TCP ports. Give each test its own temporary directory and port 0, or serialize such tests (`--test-threads=1`, or a crate such as `serial_test`). `cargo nextest` runs each test in its own process ([section 20](#20-cargo-nextest)).

---

## 17. Integration tests and testing binaries

Each file in `tests/` is compiled as a **separate crate** that links your library like any user would: only the public API is visible. That makes integration tests the place to check the API as a whole. Code shared by several test files goes in `tests/common/mod.rs` (a subdirectory, so Cargo does not treat it as a test crate itself).

```rust
// file: calc/tests/common/mod.rs
// Shared helpers for integration tests. Not a test crate itself (it is in a subdirectory).

pub struct Cart {
    pub lines: Vec<(u32, u64)>,
}

pub fn sample_cart() -> Cart {
    Cart { lines: vec![(3, 450), (1, 1200), (10, 99)] }
}

#[allow(dead_code)]        // each test crate compiles this module and may not use everything
pub fn empty_cart() -> Cart {
    Cart { lines: Vec::new() }
}
```

```rust
// file: calc/tests/checkout.rs
mod common;

use calc::{discount, line_total, split};

#[test]
fn cart_total_with_discount() {
    let cart = common::sample_cart();
    let total: u64 = cart.lines.iter().map(|&(q, p)| line_total(q, p).unwrap()).sum();
    assert_eq!(total, 3540);
    assert_eq!(discount(total, 10), 3186);
}

#[test]
fn split_the_bill() {
    let parts = split(3540, 4).unwrap();
    assert_eq!(parts, [885, 885, 885, 885]);
}
```

A **binary** cannot be imported by tests, but Cargo builds it before running integration tests and tells them its path in the `CARGO_BIN_EXE_<name>` environment variable. So tests can run it as a process and check its output and exit code, with nothing but the standard library:

```rust
// file: calc/src/main.rs
use std::process::ExitCode;

fn main() -> ExitCode {
    let args: Vec<String> = std::env::args().skip(1).collect();
    let [cents, parts] = args.as_slice() else {
        eprintln!("usage: calc CENTS PARTS");
        return ExitCode::from(2);
    };
    let (Ok(cents), Ok(parts)) = (cents.parse(), parts.parse()) else {
        eprintln!("calc: arguments must be whole numbers");
        return ExitCode::from(2);
    };
    match calc::split(cents, parts) {
        Ok(v) => {
            println!("{}", v.iter().map(u64::to_string).collect::<Vec<_>>().join(" "));
            ExitCode::SUCCESS
        }
        Err(e) => {
            eprintln!("calc: {e}");
            ExitCode::FAILURE
        }
    }
}
```

```rust
// file: calc/tests/cli.rs
use std::process::Command;

fn calc(args: &[&str]) -> (i32, String, String) {
    let out = Command::new(env!("CARGO_BIN_EXE_calc")).args(args).output().expect("run calc");
    (out.status.code().unwrap_or(-1),
     String::from_utf8_lossy(&out.stdout).into_owned(),
     String::from_utf8_lossy(&out.stderr).into_owned())
}

#[test]
fn splits_on_the_command_line() {
    assert_eq!(calc(&["1000", "3"]), (0, "334 333 333\n".into(), String::new()));
}

#[test]
fn usage_error_exits_with_2() {
    let (code, stdout, stderr) = calc(&[]);
    assert_eq!(code, 2);
    assert!(stdout.is_empty());
    assert!(stderr.contains("usage"));
}

#[test]
fn zero_parts_is_an_error() {
    let (code, _, stderr) = calc(&["10", "0"]);
    assert_eq!((code, stderr.as_str()), (1, "calc: cannot split into 0 parts\n"));
}
```

```console
$ cd calc
$ cargo test 2>&1 | grep -E '^(     Running|   Doc-tests|test result|running)'
     Running unittests src/lib.rs (<any>)
running 9 tests
test result: ok. 8 passed; 0 failed; 1 ignored; 0 measured; 0 filtered out; finished in <any>
     Running unittests src/main.rs (<any>)
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
     Running tests/checkout.rs (<any>)
running 2 tests
test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
     Running tests/cli.rs (<any>)
running 3 tests
test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
   Doc-tests calc
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
```

Every test crate is a separate binary that must be linked, which costs build time. Large projects often put all integration tests in **one** crate: `tests/it/main.rs` with `mod checkout; mod cli;` next to it. For richer CLI testing, the `assert_cmd` and `predicates` crates add assertions on output, and `trycmd`/`snapbox` test whole command transcripts ([guide 09](09-cli-and-systems-programming.md)).

---

## 18. Doc tests

Code blocks in documentation comments are **compiled and run** by `cargo test` (for library crates). Each block becomes a small program that uses your crate from outside, so examples in the docs cannot go out of date.

```toml
# file: money/Cargo.toml
[package]
name = "money"
version = "0.1.0"
edition = "2024"
```

```rust
// file: money/src/lib.rs
//! Formatting amounts of money.
//!
//! ```
//! assert_eq!(money::format_cents(123456), "1,234.56");
//! ```

/// Formats cents as a decimal amount with thousands separators.
///
/// # Examples
///
/// ```
/// use money::format_cents;
///
/// assert_eq!(format_cents(5), "0.05");
/// assert_eq!(format_cents(100_000_00), "100,000.00");
/// ```
///
/// Lines starting with `#` are compiled but hidden in the rendered docs:
///
/// ```
/// # use money::format_cents;
/// # fn main() -> Result<(), std::num::ParseIntError> {
/// let cents: u64 = "250".parse()?;
/// assert_eq!(format_cents(cents), "2.50");
/// # Ok(())
/// # }
/// ```
pub fn format_cents(cents: u64) -> String {
    let units = (cents / 100).to_string();
    let mut out = String::new();
    for (i, c) in units.chars().enumerate() {
        if i > 0 && (units.len() - i) % 3 == 0 {
            out.push(',');
        }
        out.push(c);
    }
    format!("{out}.{:02}", cents % 100)
}

/// Parses "12.34" into cents.
///
/// # Errors
///
/// Returns `None` for anything that is not `units.cc`.
///
/// ```
/// assert_eq!(money::parse_cents("12.34"), Some(1234));
/// assert_eq!(money::parse_cents("12.3"), None);
/// ```
///
/// This example must fail to compile: cents are unsigned.
///
/// ```compile_fail
/// let negative: u64 = money::parse_cents("1.00").unwrap() - 2.0;
/// ```
///
/// This one is compiled but not run (it would need a network):
///
/// ```no_run
/// let price = std::net::TcpStream::connect("prices.example.com:80");
/// ```
///
/// And this one must panic:
///
/// ```should_panic
/// money::parse_cents("abc").expect("a valid amount");
/// ```
///
/// ```text
/// Plain text, not tested.
/// ```
pub fn parse_cents(s: &str) -> Option<u64> {
    let (units, cents) = s.split_once('.')?;
    if cents.len() != 2 {
        return None;
    }
    Some(units.parse::<u64>().ok()? * 100 + cents.parse::<u64>().ok()?)
}

/// A deliberately wrong example, to show a failing doc test.
///
/// ```
/// assert_eq!(money::format_cents(99), "0.99 EUR");
/// ```
pub fn wrong_docs() {}
```

```console
$ cd money
$ cargo test --doc -- --test-threads=1 2>&1 | grep -v -e '^$' -e RUST_BACKTRACE -e 'finished in' -e Finished -e Compiling
   Doc-tests money
running 7 tests
test src/lib.rs - (line 4) ... ok
test src/lib.rs - format_cents (line 12) ... ok
test src/lib.rs - format_cents (line 21) ... ok
test src/lib.rs - parse_cents (line 47) ... ok
test src/lib.rs - parse_cents (line 60) - compile ... ok
test src/lib.rs - parse_cents (line 66) - should panic ... ok
test src/lib.rs - wrong_docs (line 83) ... FAILED
failures:
---- src/lib.rs - wrong_docs (line 83) stdout ----
Test executable failed (exit status: 101).
stderr:
thread 'main' (<any>) panicked at <any>/doctest_bundle_2024.rs:61:1:
assertion `left == right` failed
  left: "0.99"
 right: "0.99 EUR"
failures:
    src/lib.rs - wrong_docs (line 83)
running 1 test
test src/lib.rs - parse_cents (line 54) - compile fail ... ok
all doctests ran in <any>
error: doctest failed, to rerun pass `--doc`
```

The test names give the file and the line of each code block. Doc-test attributes:

| Fence | Effect |
|---|---|
| ` ``` ` (or ` ```rust `) | compiled and run |
| ` ```no_run ` | compiled, not run |
| ` ```should_panic ` | must panic |
| ` ```compile_fail ` | must **fail** to compile (proves that misuse is rejected) |
| ` ```ignore ` | not even compiled (shown as ignored); prefer `no_run` or `text` |
| ` ```edition2021 ` | compile with another edition |
| ` ```text ` (or any non-Rust language) | not a test |

Each doc test is a separate tiny crate. Rust 1.86+ (edition 2024) **merges** doc tests into one binary where possible, which made running them much faster; tests that need their own process (e.g. with `#![...]` attributes) still run separately. `cargo test --doc` runs only doc tests; binaries have no doc tests (only libraries do). Writing good documentation is in [section 26](#26-documentation-with-rustdoc).

---

## 19. Organizing tests: helpers, fixtures and temporary files

Guidelines that keep a test suite fast and readable:

- **One behavior per test**, named after it (`split_rejects_zero_parts`), structured *arrange / act / assert*.
- **Builders and helper functions** for test data, in `#[cfg(test)]` modules or `tests/common/`. A `fn order(id: u64) -> Order` with sensible defaults beats twenty lines of struct literals in every test.
- **Fixtures** (setup shared by tests) are plain functions; teardown is `Drop`. A temporary directory that deletes itself when the test ends needs no `afterEach`.
- **Test data files** go in `tests/data/` and are found with `env!("CARGO_MANIFEST_DIR")`, because tests run with the package directory as working directory but helpers may change it.
- **Never share mutable state** between tests, except deliberately and with a lock.

```toml
# file: fixtures/Cargo.toml
[package]
name = "fixtures"
version = "0.1.0"
edition = "2024"

[dev-dependencies]
rstest = "0.29.1"
tempfile = "3.27.0"
```

```text
# file: fixtures/tests/data/orders.csv
1001,paid,1350
1002,new,650
1003,cancelled,6000
```

```rust
// file: fixtures/src/lib.rs
use std::fs;
use std::io;
use std::path::Path;

/// Sums the third column of non-cancelled lines.
pub fn revenue(path: &Path) -> io::Result<u64> {
    let text = fs::read_to_string(path)?;
    Ok(text
        .lines()
        .filter(|l| !l.starts_with('#'))
        .filter_map(|l| {
            let f: Vec<&str> = l.split(',').collect();
            (f.len() == 3 && f[1] != "cancelled").then(|| f[2].parse::<u64>().ok()).flatten()
        })
        .sum())
}

/// Writes a summary next to the input.
pub fn write_summary(dir: &Path, revenue: u64) -> io::Result<()> {
    fs::write(dir.join("summary.txt"), format!("revenue={revenue}\n"))
}

pub fn vat(cents: u64, country: &str) -> Option<u64> {
    let rate = match country {
        "IT" => 22,
        "DE" => 19,
        "FR" => 20,
        _ => return None,
    };
    Some(cents * rate / 100)
}
```

```rust
// file: fixtures/tests/files.rs
use std::fs;
use std::path::PathBuf;

use rstest::{fixture, rstest};
use tempfile::TempDir;

// Test data that lives in the repository
fn data(name: &str) -> PathBuf {
    PathBuf::from(env!("CARGO_MANIFEST_DIR")).join("tests/data").join(name)
}

#[test]
fn revenue_from_checked_in_data() {
    assert_eq!(fixtures::revenue(&data("orders.csv")).unwrap(), 2000);
}

// A fixture: rstest injects it into any test with a parameter of this name
#[fixture]
fn workdir() -> TempDir {
    let dir = tempfile::tempdir().expect("create temp dir");
    fs::write(dir.path().join("orders.csv"), "1,paid,100\n2,cancelled,999\n").unwrap();
    dir                                    // deleted when the test drops it
}

#[rstest]
fn summary_is_written(workdir: TempDir) {
    let revenue = fixtures::revenue(&workdir.path().join("orders.csv")).unwrap();
    fixtures::write_summary(workdir.path(), revenue).unwrap();
    assert_eq!(fs::read_to_string(workdir.path().join("summary.txt")).unwrap(), "revenue=100\n");
}

#[rstest]
fn missing_file_is_an_error(workdir: TempDir) {
    let err = fixtures::revenue(&workdir.path().join("nope.csv")).unwrap_err();
    assert_eq!(err.kind(), std::io::ErrorKind::NotFound);
}

// Parametrized tests: one test per #[case]
#[rstest]
#[case::italy("IT", Some(220))]
#[case::germany("DE", Some(190))]
#[case::france("FR", Some(200))]
#[case::unknown("XX", None)]
fn vat_per_country(#[case] country: &str, #[case] expected: Option<u64>) {
    assert_eq!(fixtures::vat(1000, country), expected);
}

// Value lists: the cartesian product of the inputs
#[rstest]
fn vat_never_exceeds_amount(#[values(0, 1, 999, 1_000_000)] cents: u64, #[values("IT", "DE")] country: &str) {
    assert!(fixtures::vat(cents, country).unwrap() <= cents);
}
```

```console
$ cd fixtures
$ cargo test -q 2>&1 | grep -E '^test result'
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
test result: ok. 15 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
$ cargo test -q --test files -- --list 2>/dev/null | sort
missing_file_is_an_error: test
revenue_from_checked_in_data: test
summary_is_written: test
vat_never_exceeds_amount::cents_1_0::country_1___IT__: test
vat_never_exceeds_amount::cents_1_0::country_2___DE__: test
vat_never_exceeds_amount::cents_2_1::country_1___IT__: test
vat_never_exceeds_amount::cents_2_1::country_2___DE__: test
vat_never_exceeds_amount::cents_3_999::country_1___IT__: test
vat_never_exceeds_amount::cents_3_999::country_2___DE__: test
vat_never_exceeds_amount::cents_4_1_000_000::country_1___IT__: test
vat_never_exceeds_amount::cents_4_1_000_000::country_2___DE__: test
vat_per_country::case_1_italy: test
vat_per_country::case_2_germany: test
vat_per_country::case_3_france: test
vat_per_country::case_4_unknown: test
```

`rstest` (0.29.1) generates one ordinary `#[test]` per case, with readable names, so filters and `--list` work as usual. The `tempfile` crate (3.27.0) creates directories and files with unique names in the system temp directory and removes them on drop, which keeps parallel tests from interfering. Other test helpers often met: `pretty_assertions` (colored diffs for `assert_eq!`), `test-case` (an alternative to `#[case]`), `serial_test` (serialize tests that share global state), `fake` (random realistic data), `wiremock`/`httpmock` (HTTP servers, [guide 08](08-web-and-services.md)), `testcontainers` (databases in Docker).

---

## 20. cargo-nextest

`cargo-nextest` is a test runner that replaces `cargo test` for unit and integration tests (not doc tests). It runs **every test in its own process**, in parallel across all test binaries, which brings:

- isolation: global state, environment variables and the current directory are per test, and a test that crashes or calls `process::exit` only fails itself;
- speed on large suites, because the slowest binary no longer holds up the others;
- **retries** for flaky tests, **timeouts** for hanging ones, test **partitioning** across CI machines, JUnit XML output;
- clearer output: one line per test with its duration, and failures repeated at the end.

It is installed as a Cargo plugin (here into a private directory, which is then added to `PATH`):

```console
$ # skip-test: installs a tool (version 0.9.152 was installed this way for this guide)
$ cargo install --locked cargo-nextest
$ cargo nextest --version
```

```toml
# file: shop/Cargo.toml
[package]
name = "shop"
version = "0.1.0"
edition = "2024"
```

```rust
// file: shop/src/lib.rs
pub fn price_with_vat(cents: u64, rate_percent: u64) -> u64 {
    cents + (cents * rate_percent + 50) / 100
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn italy() {
        assert_eq!(price_with_vat(1000, 22), 1220);
    }

    #[test]
    fn germany() {
        assert_eq!(price_with_vat(1000, 19), 1190);
    }

    #[test]
    fn rounds_half_up() {
        assert_eq!(price_with_vat(5, 10), 6);
    }

    // Each nextest test is its own process, so this does not leak into other tests.
    #[test]
    fn changes_the_environment() {
        unsafe { std::env::set_var("SHOP_MODE", "test") };   // fine in a single-test process
        assert_eq!(std::env::var("SHOP_MODE").unwrap(), "test");
    }
}
```

```rust
// file: shop/tests/flaky.rs
// Fails on its first attempt under nextest, passes on a retry: a stand-in for a
// test that depends on timing or on an external service. nextest tells each test
// which attempt it is in the NEXTEST_ATTEMPT environment variable.
#[test]
fn sometimes_fails() {
    if std::env::var("NEXTEST_ATTEMPT").as_deref() == Ok("1") {
        panic!("first attempt fails");
    }
}
```

```console
$ cd shop
$ cargo nextest run --no-fail-fast 2>&1 | grep -E '^ *(PASS|FAIL|Summary|Starting)' | sed -E 's/\[ *[0-9.]+s\]/[TIME]/; s/ \([^)]*\) / /' | sort -u
        FAIL [TIME] shop::flaky sometimes_fails
        PASS [TIME] shop tests::changes_the_environment
        PASS [TIME] shop tests::germany
        PASS [TIME] shop tests::italy
        PASS [TIME] shop tests::rounds_half_up
     Summary [TIME] 5 tests run: 4 passed, 1 failed, 0 skipped
    Starting 5 tests across 2 binaries
$ cargo nextest run --retries 2 2>&1 | grep -E '^ *(PASS|FAIL|TRY|FLAKY|Summary)' | sed -E 's/\[ *[0-9.]+s\]/[TIME]/; s/ \([^)]*\) / /' | sort
        PASS [TIME] shop tests::changes_the_environment
        PASS [TIME] shop tests::germany
        PASS [TIME] shop tests::italy
        PASS [TIME] shop tests::rounds_half_up
     Summary [TIME] 5 tests run: 5 passed (1 flaky), 0 skipped
   FLAKY 2/3 [TIME] shop::flaky sometimes_fails
  TRY 1 FAIL [TIME] shop::flaky sometimes_fails
  TRY 2 PASS [TIME] shop::flaky sometimes_fails
```

(The `sed` replaces durations and removes the `(3/5)` progress counters, which differ from run to run, and `sort` gives a stable order: tests run in parallel and finish in any order.) With `--retries 2`, the flaky test failed once, passed on the second try, and is reported as `FLAKY`: the run succeeds, but you know which test to fix.

Configuration lives in `.config/nextest.toml`, with named **profiles**:

```toml
# file: shop/.config/nextest.toml
[profile.default]
retries = 0
slow-timeout = { period = "30s", terminate-after = 4 }   # warn at 30 s, kill at 2 min
fail-fast = true

[profile.ci]
retries = 2
fail-fast = false
failure-output = "immediate-final"

[profile.ci.junit]
path = "junit.xml"            # written under target/nextest/ci/

[[profile.default.overrides]]
filter = "test(/^integration::db_/)"
threads-required = 2          # heavy tests take two slots
test-group = "serial-db"

[test-groups]
serial-db = { max-threads = 1 }   # never run two database tests at once
```

```console
$ cd shop
$ cargo nextest run --profile ci 2>&1 | grep -E 'Summary' | sed -E 's/\[ *[0-9.]+s\]/[TIME]/'
     Summary [TIME] 5 tests run: 5 passed (1 flaky), 0 skipped
$ ls target/nextest/ci
junit.xml
$ cargo nextest list 2>/dev/null | sed 's/^ *//'
shop tests::changes_the_environment
shop tests::germany
shop tests::italy
shop tests::rounds_half_up
shop::flaky sometimes_fails
```

Other useful commands: `cargo nextest run -E 'test(italy) | test(germany)'` (filter expressions), `cargo nextest run --partition count:1/3` (split a suite over three CI jobs), `cargo nextest archive` (build once, run on another machine). Doc tests still need `cargo test --doc`.

---

## 21. Property-based testing with proptest

Example-based tests check the cases you thought of. **Property-based** tests state a property that must hold for *all* inputs ("parsing what we formatted gives the original value back", "the parts of a split always add up to the total"), and the framework generates hundreds of random inputs to try to break it. When it finds a failing input, it **shrinks** it to a minimal one, which usually makes the bug obvious.

```toml
# file: props/Cargo.toml
[package]
name = "props"
version = "0.1.0"
edition = "2024"

[dev-dependencies]
proptest = "1.12.0"
```

The code under test has a bug that example tests easily miss:

```rust
// file: props/src/lib.rs
/// Formats cents as "1,234.56".
pub fn format_cents(cents: u64) -> String {
    let units = cents / 100;
    let text = if units >= 1000 {
        format!("{},{:03}", units / 1000, units % 1000)   // BUG: only one separator
    } else {
        units.to_string()
    };
    format!("{text}.{:02}", cents % 100)
}

/// Parses "1,234.56" back into cents.
pub fn parse_cents(s: &str) -> Option<u64> {
    let (units, cents) = s.split_once('.')?;
    let groups: Vec<&str> = units.split(',').collect();
    let first_ok = (1..=3).contains(&groups[0].len());
    if !first_ok || groups.iter().skip(1).any(|g| g.len() != 3) || cents.len() != 2 {
        return None;
    }
    let units: u64 = groups.concat().parse().ok()?;
    Some(units * 100 + cents.parse::<u64>().ok()?)
}

/// Splits an amount into `parts` amounts that differ by at most one.
pub fn split(cents: u64, parts: u64) -> Vec<u64> {
    let (base, extra) = (cents / parts, cents % parts);
    (0..parts).map(|i| base + u64::from(i < extra)).collect()
}
```

```rust
// file: props/tests/properties.rs
use proptest::prelude::*;
use proptest::test_runner::FileFailurePersistence;
use props::{format_cents, parse_cents, split};

// Plain example tests pass:
#[test]
fn examples() {
    assert_eq!(format_cents(123456), "1,234.56");
    assert_eq!(parse_cents("1,234.56"), Some(123456));
}

proptest! {
    // Where to save failing cases. Tests under src/ get this automatically
    // (proptest-regressions/ next to the source); integration tests must say so.
    #![proptest_config(ProptestConfig {
        failure_persistence: Some(Box::new(FileFailurePersistence::Direct("proptest-regressions/properties.txt"))),
        ..ProptestConfig::default()
    })]

    // Inputs come from strategies: ranges, any::<T>(), regexes, collections...
    #[test]
    fn format_then_parse_roundtrips(cents in 0u64..10_000_000_000) {
        let text = format_cents(cents);
        prop_assert_eq!(parse_cents(&text), Some(cents), "text was {:?}", text);
    }

    #[test]
    fn split_adds_up(cents in any::<u32>(), parts in 1u64..100) {
        let v = split(u64::from(cents), parts);
        prop_assert_eq!(v.len() as u64, parts);
        prop_assert_eq!(v.iter().sum::<u64>(), u64::from(cents));
        let (min, max) = (v.iter().min().unwrap(), v.iter().max().unwrap());
        prop_assert!(max - min <= 1);
    }

    // Strategies for structured data: a list of (sku, quantity) lines
    #[test]
    fn parse_never_panics(s in "[0-9,.]{0,12}") {
        let _ = parse_cents(&s);          // any result is fine; panicking is not
    }
}
```

```console
$ cd props
$ cargo test -q --test properties 2>&1 | grep -E 'minimal failing input|^test result|right:|left:'
  left: `None`,
 right: `Some(100000000)`: text was "1000,000.00" at tests/properties.rs:25.
minimal failing input: cents = 100000000
test result: FAILED. 3 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
$ grep -v '^#' proptest-regressions/properties.txt | sed 's/^cc [0-9a-f]* //'
# shrinks to cents = 100000000
```

Proptest found that one million units (`100000000` cents) is formatted as `"1000,000.00"`, with a single separator, which the parser rightly rejects. It shrank the large random number that failed first down to the **smallest** failing value, which points straight at the bug. It also saved the failing case in `proptest-regressions/properties.txt` (the `cc` line holds the seed that reproduces it): commit that file, and every future run tries the saved cases first, so the bug cannot quietly come back.

Fix the formatter:

```rust
// file: props/src/lib.rs
/// Formats cents as "1,234.56".
pub fn format_cents(cents: u64) -> String {
    let digits = (cents / 100).to_string();
    let mut text = String::new();
    for (i, c) in digits.chars().enumerate() {
        if i > 0 && (digits.len() - i) % 3 == 0 {
            text.push(',');
        }
        text.push(c);
    }
    format!("{text}.{:02}", cents % 100)
}

/// Parses "1,234.56" back into cents.
pub fn parse_cents(s: &str) -> Option<u64> {
    let (units, cents) = s.split_once('.')?;
    let groups: Vec<&str> = units.split(',').collect();
    let first_ok = (1..=3).contains(&groups[0].len());
    if !first_ok || groups.iter().skip(1).any(|g| g.len() != 3) || cents.len() != 2 {
        return None;
    }
    let units: u64 = groups.concat().parse().ok()?;
    Some(units * 100 + cents.parse::<u64>().ok()?)
}

/// Splits an amount into `parts` amounts that differ by at most one.
pub fn split(cents: u64, parts: u64) -> Vec<u64> {
    let (base, extra) = (cents / parts, cents % parts);
    (0..parts).map(|i| base + u64::from(i < extra)).collect()
}
```

```console
$ cd props
$ cargo test -q --test properties 2>&1 | grep -E '^test result'
test result: ok. 4 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
```

### Strategies for your own types

```rust
// file: props/tests/orders.rs
use proptest::prelude::*;

#[derive(Debug, Clone)]
struct Line {
    sku: String,
    quantity: u32,
    unit_cents: u64,
}

// prop_compose! builds a strategy from other strategies
prop_compose! {
    fn line()(sku in "SKU-[0-9]{3}", quantity in 1u32..50, unit_cents in 1u64..100_000) -> Line {
        Line { sku, quantity, unit_cents }
    }
}

fn total(lines: &[Line]) -> u64 {
    lines.iter().map(|l| u64::from(l.quantity) * l.unit_cents).sum()
}

proptest! {
    #![proptest_config(ProptestConfig::with_cases(500))]   // default is 256

    #[test]
    fn total_is_order_independent(mut lines in prop::collection::vec(line(), 0..20)) {
        let before = total(&lines);
        lines.reverse();
        prop_assert_eq!(total(&lines), before);
    }

    #[test]
    fn merging_lines_keeps_the_total(lines in prop::collection::vec(line(), 1..20)) {
        let mut merged: std::collections::BTreeMap<(String, u64), u32> = Default::default();
        for l in &lines {
            *merged.entry((l.sku.clone(), l.unit_cents)).or_default() += l.quantity;
        }
        let merged_total: u64 = merged.iter().map(|((_, p), q)| u64::from(*q) * p).sum();
        prop_assert_eq!(merged_total, total(&lines));
    }
}
```

```console
$ cd props
$ cargo test -q --test orders 2>&1 | grep -E '^test result'
test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
```

Good properties to look for: **round trips** (encode/decode, format/parse, serialize/deserialize), **invariants** (sums preserved, outputs sorted, lengths equal), **equivalence** with a simple reference implementation (a fast algorithm against a naive one), and "**never panics**" on arbitrary input (parsers, protocol handlers). For input that must be byte-for-byte hostile, coverage-guided **fuzzing** with `cargo-fuzz` (nightly, libFuzzer) goes further; [guide 06](06-unsafe-ffi-macros.md) mentions it for unsafe code. `quickcheck` is an older, simpler alternative to proptest; `bolero` unifies property tests and fuzzing.

---

## 22. Snapshot testing with insta

A **snapshot test** compares a value with a stored reference ("snapshot") instead of an expected value written in the test. It is ideal for output that is long or tedious to write by hand: rendered reports, error messages, JSON, generated code, CLI output. On the first run the snapshot is created for you to review; later runs fail when the output changes, showing a diff, and you either fix the code or accept the new snapshot.

```toml
# file: snaps/Cargo.toml
[package]
name = "snaps"
version = "0.1.0"
edition = "2024"

[dev-dependencies]
insta = "1.49.0"
```

```rust
// file: snaps/src/lib.rs
pub struct Line<'a> {
    pub sku: &'a str,
    pub quantity: u32,
    pub unit_cents: u64,
}

pub fn receipt(order_id: u64, lines: &[Line]) -> String {
    let mut out = format!("ORDER #{order_id}\n");
    let mut total = 0;
    for l in lines {
        let line_total = u64::from(l.quantity) * l.unit_cents;
        total += line_total;
        out.push_str(&format!("{:<10}{:>4} x {:>7.2}{:>10.2}\n",
                              l.sku, l.quantity, l.unit_cents as f64 / 100.0, line_total as f64 / 100.0));
    }
    out.push_str(&format!("{:<24}{:>10.2}\n", "TOTAL", total as f64 / 100.0));
    out
}
```

```rust
// file: snaps/tests/receipt.rs
use snaps::{Line, receipt};

#[test]
fn receipt_layout() {
    let lines = [
        Line { sku: "SKU-PEN", quantity: 3, unit_cents: 450 },
        Line { sku: "SKU-INK", quantity: 1, unit_cents: 1200 },
    ];
    insta::assert_snapshot!(receipt(1001, &lines));
}

#[test]
fn empty_receipt() {
    insta::assert_snapshot!("empty", receipt(1002, &[]));      // a named snapshot
}

#[test]
fn debug_snapshot() {
    let parts: Vec<u64> = vec![334, 333, 333];
    insta::assert_debug_snapshot!(parts);                         // uses {:#?}
}
```

The first run fails, because no snapshots exist yet, and writes the candidates as `.snap.new` files:

```console
$ cd snaps
$ cargo test -q 2>&1 | grep -E '^(test result|stored new snapshot)' | sort
stored new snapshot <any>/snaps/tests/snapshots/receipt__debug_snapshot.snap.new
stored new snapshot <any>/snaps/tests/snapshots/receipt__empty.snap.new
stored new snapshot <any>/snaps/tests/snapshots/receipt__receipt_layout.snap.new
test result: FAILED. 0 passed; 3 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
$ ls tests/snapshots
receipt__debug_snapshot.snap.new
receipt__empty.snap.new
receipt__receipt_layout.snap.new
```

Review them interactively with `cargo insta review` (it shows each one and asks accept/reject), or accept all after reading them:

```console
$ cd snaps
$ cargo insta accept 2>&1 | grep -v -e Blocking -e Compiling -e Finished
insta review finished
accepted:
  tests/receipt.rs (debug_snapshot.snap)
  tests/receipt.rs (empty.snap)
  tests/receipt.rs (receipt_layout.snap)
$ cat tests/snapshots/receipt__receipt_layout.snap
---
source: tests/receipt.rs
expression: "receipt(1001, &lines)"
---
ORDER #1001
SKU-PEN      3 x    4.50     13.50
SKU-INK      1 x   12.00     12.00
TOTAL                        25.50
$ cargo test -q 2>&1 | grep '^test result'
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
```

Now change the code (right-align the SKU) and the test shows exactly what moved:

```console
$ cd snaps
$ sed -i 's/{:<10}{:>4} x/{:>10}{:>4} x/' src/lib.rs
$ cargo test -q --test receipt receipt_layout 2>&1 | grep -E '^ *[0-9]+ *[0-9]* *│' | head -8
    1     1 │ ORDER #1001
    2       │-SKU-PEN      3 x    4.50     13.50
    3       │-SKU-INK      1 x   12.00     12.00
          2 │+   SKU-PEN   3 x    4.50     13.50
          3 │+   SKU-INK   1 x   12.00     12.00
    4     4 │ TOTAL                        25.50
```

If the change is intended, `cargo insta accept`; if not, fix the code. Snapshots are plain files: commit them, and review their diffs in pull requests like code. Useful settings:

- `INSTA_UPDATE=no` (never write `.snap.new`) and `CI=true` are what CI should use; in CI, insta never accepts or writes snapshots, it only fails.
- `assert_json_snapshot!`, `assert_yaml_snapshot!` (with insta's `json`/`yaml` features and Serde) for structured data, with **redactions** for values that change every run (`".id" => "[uuid]"`, timestamps).
- `insta::with_settings!({ filters => vec![(r"\d+ms", "[duration]")] }, { ... })` replaces volatile text with regexes (`filters` feature).
- Inline snapshots: `assert_snapshot!(value, @"expected")`; `cargo insta accept` writes the value into your source file.

`expect-test` (used inside rust-analyzer) is a lighter alternative that keeps only inline snapshots.

---

## 23. Mocking with mockall

To unit-test code that talks to the outside world (a payment provider, a database, the clock), put the dependency behind a **trait** and give the code under test a fake implementation. Often a small hand-written fake is all you need. When you need to check *how* a dependency was called (which arguments, how many times, in which order), `mockall` (0.15.0) generates mock implementations from the trait.

```toml
# file: mocks/Cargo.toml
[package]
name = "mocks"
version = "0.1.0"
edition = "2024"

[dev-dependencies]
mockall = "0.15.0"
```

```rust
// file: mocks/src/lib.rs
#[cfg(test)]
use mockall::{automock, predicate::*};

#[derive(Debug, Clone, PartialEq)]
pub enum PaymentError {
    Declined(String),
    Unavailable,
}

/// The dependency: some payment provider.
#[cfg_attr(test, automock)]          // generates MockPaymentGateway in test builds only
pub trait PaymentGateway {
    fn charge(&self, customer: &str, cents: u64) -> Result<String, PaymentError>;
    fn refund(&self, payment_id: &str) -> Result<(), PaymentError>;
}

/// The code under test.
pub struct Checkout<G: PaymentGateway> {
    gateway: G,
    max_retries: u32,
}

impl<G: PaymentGateway> Checkout<G> {
    pub fn new(gateway: G) -> Self {
        Checkout { gateway, max_retries: 2 }
    }

    /// Charges the customer; retries when the provider is unavailable,
    /// never when the card is declined. Free orders are not charged at all.
    pub fn pay(&self, customer: &str, cents: u64) -> Result<Option<String>, PaymentError> {
        if cents == 0 {
            return Ok(None);
        }
        let mut attempt = 0;
        loop {
            match self.gateway.charge(customer, cents) {
                Ok(id) => return Ok(Some(id)),
                Err(PaymentError::Unavailable) if attempt < self.max_retries => attempt += 1,
                Err(e) => return Err(e),
            }
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use mockall::Sequence;

    #[test]
    fn charges_once_on_success() {
        let mut gw = MockPaymentGateway::new();
        gw.expect_charge()
            .with(eq("ann"), eq(1350))              // argument matchers
            .times(1)                               // exactly once
            .returning(|_, _| Ok("pay_1".to_string()));
        gw.expect_refund().never();
        assert_eq!(Checkout::new(gw).pay("ann", 1350), Ok(Some("pay_1".into())));
    }   // expectations are verified when the mock is dropped

    #[test]
    fn free_orders_are_not_charged() {
        let mut gw = MockPaymentGateway::new();
        gw.expect_charge().never();
        assert_eq!(Checkout::new(gw).pay("bob", 0), Ok(None));
    }

    #[test]
    fn retries_while_unavailable() {
        let mut gw = MockPaymentGateway::new();
        let mut seq = Sequence::new();
        gw.expect_charge().times(2).in_sequence(&mut seq).returning(|_, _| Err(PaymentError::Unavailable));
        gw.expect_charge().times(1).in_sequence(&mut seq).returning(|_, _| Ok("pay_2".into()));
        assert_eq!(Checkout::new(gw).pay("cy", 500), Ok(Some("pay_2".into())));
    }

    #[test]
    fn gives_up_after_the_retries() {
        let mut gw = MockPaymentGateway::new();
        gw.expect_charge().times(3).returning(|_, _| Err(PaymentError::Unavailable));
        assert_eq!(Checkout::new(gw).pay("dee", 500), Err(PaymentError::Unavailable));
    }

    #[test]
    fn does_not_retry_a_declined_card() {
        let mut gw = MockPaymentGateway::new();
        gw.expect_charge()
            .withf(|customer, cents| customer.starts_with('e') && *cents > 100)   // closure matcher
            .times(1)
            .returning(|_, _| Err(PaymentError::Declined("insufficient funds".into())));
        let err = Checkout::new(gw).pay("eve", 999).unwrap_err();
        assert_eq!(err, PaymentError::Declined("insufficient funds".into()));
    }

    // A deliberately wrong expectation, to show mockall's message
    #[test]
    #[should_panic(expected = "MockPaymentGateway::charge")]
    fn wrong_expectation_panics() {
        let mut gw = MockPaymentGateway::new();
        gw.expect_charge().with(eq("ann"), eq(1)).returning(|_, _| Ok("x".into()));
        let _ = Checkout::new(gw).pay("ann", 2);     // no expectation matches these arguments
    }

    // A hand-written fake: often simpler and enough
    struct AlwaysOk;
    impl PaymentGateway for AlwaysOk {
        fn charge(&self, customer: &str, cents: u64) -> Result<String, PaymentError> {
            Ok(format!("fake_{customer}_{cents}"))
        }
        fn refund(&self, _: &str) -> Result<(), PaymentError> {
            Ok(())
        }
    }

    #[test]
    fn with_a_hand_written_fake() {
        assert_eq!(Checkout::new(AlwaysOk).pay("fay", 10), Ok(Some("fake_fay_10".into())));
    }
}
```

```console
$ cd mocks
$ cargo test -q -- --test-threads=1 2>&1 | grep -E '^test result'
test result: ok. 7 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
$ cargo test -q wrong_expectation -- --nocapture 2>&1 | grep -o 'MockPaymentGateway::charge([^)]*): No matching expectation found'
MockPaymentGateway::charge("ann", 2): No matching expectation found
```

Advice on mocking:

- Mock **at the boundary** of your system (network, storage, time, randomness), not between your own types. Over-mocked tests break on every refactoring and prove little.
- Prefer passing the dependency as a **generic parameter** (as here) or `&dyn Trait`/`Box<dyn Trait>`; both work with mockall.
- `#[cfg_attr(test, automock)]` keeps mocks out of normal builds. To use mocks from integration tests or other crates, enable them through a feature instead.
- `mockall` also mocks structs (`mock!`), generic and async traits (with `#[async_trait]` or native `async fn` in traits), and static methods. For HTTP dependencies, a real fake server (`wiremock`, [guide 08](08-web-and-services.md)) often tests more than a mocked trait.

---

## 24. Benchmarks with Criterion

A benchmark measures how long code takes. Doing that well is hard: the optimizer may delete code whose result is unused, the first runs are slower (cold caches, CPU frequency), and timings are noisy. **Criterion.rs** (0.8.2) handles warm-up, runs enough iterations for a statistically sound estimate, reports confidence intervals, and compares each run with the previous one ("change: −12%, performance has improved"). Benchmarks live in `benches/`, run with `cargo bench`, and are compiled with the `bench` profile (which inherits `release`).

```toml
# file: bench-demo/Cargo.toml
[package]
name = "bench-demo"
version = "0.1.0"
edition = "2024"

[dev-dependencies]
criterion = "0.8.2"

[[bench]]
name = "parse"
harness = false          # Criterion provides main(); turn off libtest's harness
```

```rust
// file: bench-demo/src/lib.rs
/// Parses "1,234.56" into cents by building a String first.
pub fn parse_alloc(s: &str) -> Option<u64> {
    let cleaned: String = s.chars().filter(|c| *c != ',').collect();
    let (units, cents) = cleaned.split_once('.')?;
    Some(units.parse::<u64>().ok()? * 100 + cents.parse::<u64>().ok()?)
}

/// The same, byte by byte, without allocating.
pub fn parse_bytes(s: &str) -> Option<u64> {
    let mut value: u64 = 0;
    let mut decimals = None;
    for &b in s.as_bytes() {
        match b {
            b'0'..=b'9' => {
                value = value.checked_mul(10)?.checked_add(u64::from(b - b'0'))?;
                if let Some(d) = decimals.as_mut() {
                    *d += 1;
                }
            }
            b',' if decimals.is_none() => {}
            b'.' if decimals.is_none() => decimals = Some(0),
            _ => return None,
        }
    }
    (decimals == Some(2)).then_some(value)
}
```

```rust
// file: bench-demo/benches/parse.rs
use std::hint::black_box;

use bench_demo::{parse_alloc, parse_bytes};
use criterion::{BenchmarkId, Criterion, criterion_group, criterion_main};

fn compare(c: &mut Criterion) {
    let mut group = c.benchmark_group("parse");
    for input in ["9.99", "1,234,567.89"] {
        group.bench_with_input(BenchmarkId::new("alloc", input), input, |b, s| {
            b.iter(|| parse_alloc(black_box(s)))       // black_box: hide the input from the optimizer
        });
        group.bench_with_input(BenchmarkId::new("bytes", input), input, |b, s| {
            b.iter(|| parse_bytes(black_box(s)))
        });
    }
    group.finish();
}

criterion_group!(benches, compare);
criterion_main!(benches);
```

```console
$ cd bench-demo
$ cargo bench -q --bench parse -- --list 2>/dev/null
parse/alloc/9.99: benchmark
parse/bytes/9.99: benchmark
parse/alloc/1,234,567.89: benchmark
parse/bytes/1,234,567.89: benchmark
$ cargo bench -q --bench parse -- --warm-up-time 1 --measurement-time 2 2>/dev/null | grep -E '^parse/|time:'
parse/alloc/9.99        time:   [<any>]
parse/bytes/9.99        time:   [<any>]
parse/alloc/1,234,567.89
                        time:   [<any>]
parse/bytes/1,234,567.89
                        time:   [<any>]
```

Each `time:` line shows the lower bound, the estimate and the upper bound of a 95% confidence interval. On the test machine (Core i7-9750H, busy with other work) the byte-by-byte parser was 4 to 5 times faster than the allocating one in every run, although the absolute numbers moved by up to 2x between runs: the allocation dominates. Your numbers will differ; the ratio is what to look at. Criterion also writes HTML reports with plots to `target/criterion/report/index.html`, and on the next run prints the change relative to the saved baseline. Useful options after `--`: a filter (`cargo bench -- bytes`), `--save-baseline main` and `--baseline main` to compare branches, `--quick` for a fast rough run.

Benchmarking advice: benchmark release builds only (`cargo bench` does), on a quiet machine with a fixed CPU frequency if you can; feed inputs through `black_box`; benchmark realistic inputs; and confirm improvements with a profiler before and after ([guide 07](07-performance-and-low-level.md)). **Divan** (0.1.21) is a newer alternative with an attribute-based API (`#[divan::bench]`) and allocation counting; **iai-callgrind** counts instructions under Valgrind, which gives stable numbers in noisy CI environments.

### The built-in `#[bench]` is unstable

libtest has its own benchmark harness (`#[bench]` with `test::Bencher`), but it is still **nightly-only**, which is why the ecosystem uses Criterion or Divan:

```rust
// file: nightly-bench/src/lib.rs
#![feature(test)]
extern crate test;

pub fn sum_to(n: u64) -> u64 {
    (1..=n).sum()
}

#[cfg(test)]
mod benches {
    #[bench]
    fn bench_sum(b: &mut test::Bencher) {
        b.iter(|| super::sum_to(test::black_box(1000)));
    }
}
```

```toml
# file: nightly-bench/Cargo.toml
[package]
name = "nightly-bench"
version = "0.1.0"
edition = "2024"
```

```console
$ cd nightly-bench
$ cargo bench -q 2>&1 | head -4
error[E0554]: `#![feature]` may not be used on the stable release channel
 --> src/lib.rs:2:1
  |
2 | #![feature(test)]
$ cargo +nightly bench -q 2>&1 | grep 'bench:'
test benches::bench_sum ... bench: <any> ns/iter (+/- <any>)
```

---

## 25. Code coverage with cargo-llvm-cov

Coverage tells you which lines and branches your tests executed. It does not tell you whether the tests check the right things, but uncovered code is certainly untested. Rust has source-based coverage built into the compiler (`-C instrument-coverage`, using LLVM's coverage tools); **cargo-llvm-cov** (0.9.4) wraps the whole workflow: it builds instrumented code, runs the tests, merges the profiles and prints a report. It needs the `llvm-tools` component.

```console
$ # skip-test: installs a rustup component and a tool (both were installed this way for this guide)
$ rustup component add llvm-tools
$ cargo install --locked cargo-llvm-cov
```

Coverage of the `calc` package from [section 16](#16-unit-tests):

```console
$ cd calc
$ cargo llvm-cov --summary-only 2>/dev/null | sed 's/  */ /g'
Filename Regions Missed Regions Cover Functions Missed Functions Executed Lines Missed Lines Cover Branches Missed Branches Cover
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
lib.rs 106 17 83.96% 15 2 86.67% 60 8 86.67% 0 0 -
main.rs 19 3 84.21% 1 0 100.00% 14 2 85.71% 0 0 -
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
TOTAL 125 20 84.00% 16 2 87.50% 74 10 86.49% 0 0 -
$ cargo llvm-cov --text 2>/dev/null | grep -B1 -A3 'fn receipt_label'
   26|       |/// "12.00" style amounts print without cents on receipts.
   27|      0|pub fn receipt_label(cents: u64) -> String {
   28|      0|    if is_round(cents) { format!("{}", cents / 100) } else { format!("{}.{:02}", cents / 100, cents % 100) }
   29|      0|}
   30|       |
```

The `--text` report shows how often each line ran; lines with count `0` were never executed (here `receipt_label`, which no test calls). Report formats: `--html` (browse `target/llvm-cov/html/index.html`), `--lcov --output-path lcov.info` and `--codecov`/`--cobertura` for CI services, `--json`. Useful flags: `--workspace`, `--all-features`, `--ignore-filename-regex 'tests/'`, `--fail-under-lines 80` (fail CI below a threshold), and `cargo llvm-cov nextest` to collect coverage while running under nextest. Branch coverage (`--branch`) still requires nightly.

`cargo-tarpaulin` is the other common tool (Linux-focused, ptrace- or LLVM-based). Use coverage to find untested code, not as a target to maximize: 100% line coverage with weak assertions proves little.

---

## 26. Documentation with rustdoc

`rustdoc` turns doc comments into HTML documentation, the same kind you read for the standard library and on docs.rs. Doc comments are Markdown:

- `///` documents the item that follows (function, type, field, variant, module declaration…);
- `//!` documents the item that **contains** it: at the top of `lib.rs` the whole crate, at the top of a module file that module.

Conventional sections, as headings inside the comment: `# Examples` (always), `# Errors` (when it returns `Result`: which errors, when), `# Panics` (when it can panic), `# Safety` (for `unsafe fn`: what the caller must guarantee). The first paragraph is the summary shown in lists, so keep it to one sentence.

**Intra-doc links** link to other items by their Rust path, checked by rustdoc: ``[`Order`]``, ``[`Order::total_cents`]``, ``[`std::collections::BTreeMap`]``, ``[the status type](OrderStatus)``, ``[`crate::Order`]``. Broken links are warnings.

```toml
# file: docs-demo/Cargo.toml
[package]
name = "docs-demo"
version = "0.2.0"
edition = "2024"
description = "Documentation example"
license = "MIT"

[features]
json = []

[package.metadata.docs.rs]
all-features = true                     # document feature-gated items too
rustdoc-args = ["--cfg", "docsrs"]      # lets the code mark them (see below)
```

```markdown
<!-- file: docs-demo/README.md -->
# docs-demo

Orders, documented. This README is also the crate's front page on docs.rs.
```

```rust
// file: docs-demo/src/lib.rs
#![doc = include_str!("../README.md")]   // the README becomes the crate docs (code blocks in it become doc tests)
#![warn(missing_docs)]                    // every public item must be documented
#![cfg_attr(docsrs, feature(doc_cfg))]    // docs.rs builds with nightly and --cfg docsrs

/// The lifecycle of an [`Order`].
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum OrderStatus {
    /// Created; see [`Order::new`].
    New,
    /// Paid by the customer.
    Paid,
}

/// An order with its items.
///
/// Totals are computed by [`Order::total_cents`]; items are [`OrderItem`]s.
/// The ordering of items is kept, unlike a [`std::collections::HashMap`].
#[derive(Debug)]
pub struct Order {
    /// The order number.
    pub id: u64,
    /// Current state, see [the status type](OrderStatus).
    pub status: OrderStatus,
    /// The lines of the order.
    pub items: Vec<OrderItem>,
}

/// One line of an [`Order`].
#[derive(Debug)]
pub struct OrderItem {
    /// Stock-keeping unit.
    pub sku: String,
    /// Units ordered.
    pub quantity: u32,
    /// Price per unit, in cents.
    pub unit_cents: u64,
}

impl Order {
    /// Creates an empty order in the [`OrderStatus::New`] state.
    ///
    /// # Examples
    ///
    /// ```
    /// let order = docs_demo::Order::new(1001);
    /// assert_eq!(order.status, docs_demo::OrderStatus::New);
    /// ```
    pub fn new(id: u64) -> Self {
        Order { id, status: OrderStatus::New, items: Vec::new() }
    }

    /// Sum of all items, in cents. See also [`Order::recompute`], which does not exist.
    pub fn total_cents(&self) -> u64 {
        self.items.iter().map(|i| u64::from(i.quantity) * i.unit_cents).sum()
    }

    /// Serializes the order (only with the `json` feature).
    #[cfg(feature = "json")]
    #[cfg_attr(docsrs, doc(cfg(feature = "json")))]   // "Available on crate feature json only"
    pub fn to_json(&self) -> String {
        format!("{{\"id\":{}}}", self.id)
    }

    /// Internal helper that must be public for a macro, but is not part of the API.
    #[doc(hidden)]
    pub fn __private_reset(&mut self) {
        self.items.clear();
    }

    /// Searchable under "sum" and "amount" too.
    #[doc(alias = "sum")]
    #[doc(alias = "amount")]
    pub fn total(&self) -> u64 {
        self.total_cents()
    }
}

pub fn undocumented() {}
```

```console
$ cd docs-demo
$ cargo doc --no-deps --target-dir target 2>&1 | grep -v -e Blocking -e Documenting -e Finished -e Generated
warning: missing documentation for a function
  --> src/lib.rs:79:1
   |
79 | pub fn undocumented() {}
   | ^^^^^^^^^^^^^^^^^^^^^
   |
note: the lint level is defined here
  --> src/lib.rs:3:9
   |
 3 | #![warn(missing_docs)]                    // every public item must be documented
   |         ^^^^^^^^^^^^

warning: unresolved link to `Order::recompute`
  --> src/lib.rs:53:48
   |
53 |     /// Sum of all items, in cents. See also [`Order::recompute`], which does not exist.
   |                                                ^^^^^^^^^^^^^^^^ the struct `Order` has no field or associated item named `recompute`
   |
   = note: `#[warn(rustdoc::broken_intra_doc_links)]` on by default

warning: `docs-demo` (lib doc) generated 2 warnings
$ ls target/doc/docs_demo/
all.html
enum.OrderStatus.html
fn.undocumented.html
index.html
sidebar-items.js
struct.Order.html
struct.OrderItem.html
$ RUSTDOCFLAGS="-D warnings" cargo doc --no-deps -q --target-dir target 2>&1 | grep -E '^error' | head -3
error: missing documentation for a function
error: unresolved link to `Order::recompute`
error: could not document `docs-demo`
$ cargo test -q --doc 2>&1 | grep 'test result'
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
```

rustdoc reported the broken link (`Order::recompute`) and `missing_docs` reported the undocumented function. In CI, build docs with `RUSTDOCFLAGS="-D warnings"` so such problems fail the build. More commands and options:

| Command / attribute | Effect |
|---|---|
| `cargo doc --open` | build and open in a browser (docs for all dependencies too, unless `--no-deps`) |
| `cargo doc --document-private-items` | include private items (internal documentation for the team) |
| `#![warn(missing_docs)]`, `#![warn(rustdoc::broken_intra_doc_links)]` | lints for documentation (the second is on by default) |
| `#[doc(hidden)]` | hide a public item (macro support code) |
| `#[doc(alias = "...")]` | extra search terms |
| `#![doc = include_str!("../README.md")]` | use the README as crate docs; its examples become doc tests |
| `#[deprecated(since = "0.2.0", note = "use `total_cents`")]` | shown in docs, warns users |
| `[package.metadata.docs.rs]` | how docs.rs builds the crate: `all-features`, `features`, `targets`, `rustdoc-args` |

**docs.rs** builds documentation for every version of every crate published on crates.io, automatically, with a nightly compiler; `doc_cfg` (the feature badges) is still unstable, which is why the `cfg_attr(docsrs, …)` pattern above enables it only there. Good documentation habits: an example for every public function, an overview with a short tutorial in the crate docs, and linking related items so readers can navigate.

---

## 27. Debugging

### `dbg!`, `Debug` and backtraces

`dbg!(expr)` prints the file, line, expression and its value (pretty `{:#?}`) to **stderr** and returns the value, so it can wrap any expression without changing the code's behavior. Pass a reference (`dbg!(&x)`) if you still need `x` afterwards.

```toml
# file: dbgdemo/Cargo.toml
[package]
name = "dbgdemo"
version = "0.1.0"
edition = "2024"
```

```rust
// file: dbgdemo/src/main.rs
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
    let amounts = [50, -500, -20];
    let applied = dbg!(apply(&mut account, &amounts));
    dbg!(&account, applied * 2);
    println!("{applied} applied for {}: {account:?}", account.owner);
}
```

```console
$ cd dbgdemo
$ cargo run -q
[src/main.rs:23:19] apply(&mut account, &amounts) = 2
[src/main.rs:24:5] &account = Account {
    owner: "ferris",
    balance: 130,
}
[src/main.rs:24:5] applied * 2 = 4
2 applied for ferris: Account { owner: "ferris", balance: 130 }
$ cargo run -q 2>/dev/null
2 applied for ferris: Account { owner: "ferris", balance: 130 }
```

`dbg!` is for local debugging: Clippy's `dbg_macro` lint (restriction group) catches leftovers, and for permanent diagnostics use logging with `tracing` ([guide 08](08-web-and-services.md)). For panics, `RUST_BACKTRACE=1` prints a backtrace ([guide 03](03-std-collections-errors-io.md) shows one); release builds need `debug = "line-tables-only"` (or more) in the profile to show file names and lines.

### rust-gdb

`rust-gdb` and `rust-lldb` are wrappers installed by rustup that load Rust pretty-printers into GDB and LLDB, so `String`, `Vec`, `Option`, enums and slices display readably. Debug the `dev` profile (or the new `debug` profile): in optimized code, variables are "optimized out" and lines run out of order. The session below is real, run non-interactively with `-batch` so the commands are visible:

```console
$ cd dbgdemo
$ cargo build -q --target-dir target
$ rust-gdb -q -batch -iex 'set debuginfod enabled off' -ex 'break dbgdemo::apply' -ex 'run' -ex 'next' -ex 'next' -ex 'next' -ex 'info locals' -ex 'print *account' -ex 'print amounts' -ex 'print account.owner' -ex 'break 13 if amount < 0' -ex 'continue' -ex 'print amount' -ex 'bt' -ex 'finish' target/debug/dbgdemo 2>&1 | grep -v -e '^\[Thread' -e '^\[Inferior' -e 'libthread_db' -e '^Using host' -e '^\[Infer'
Breakpoint 1 at <any>: file src/main.rs, line 9.

Breakpoint 1, dbgdemo::apply (account=<any>, amounts=&[i64](size=3) = {...}) at src/main.rs:9
9	    let mut applied = 0;
10	    for &amount in amounts {
11	        if account.balance + amount < 0 {
11	        if account.balance + amount < 0 {
amount = 50
iter = core::slice::iter::Iter<i64> {ptr: core::ptr::non_null::NonNull<i64> {pointer: <any>}, end_or_len: <any>, _marker: core::marker::PhantomData<&i64>}
applied = 0
$1 = dbgdemo::Account {owner: "ferris", balance: 100}
$2 = &[i64](size=3) = {50, -500, -20}
$3 = "ferris"
Breakpoint 2 at <any>: file src/main.rs, line 14.

Breakpoint 2, dbgdemo::apply (account=<any>, amounts=&[i64](size=3) = {...}) at src/main.rs:14
14	        account.balance += amount;
$4 = -20
#0  dbgdemo::apply (account=<any>, amounts=&[i64](size=3) = {...}) at src/main.rs:14
#1  <any> in dbgdemo::main () at src/main.rs:23
<any> in dbgdemo::main () at src/main.rs:23
23	    let applied = dbg!(apply(&mut account, &amounts));
Value returned is $5 = 2
```

The commands you need most:

| Action | GDB | LLDB |
|---|---|---|
| break at a function | `break crate::module::function` | `breakpoint set --name function` |
| break at a line | `break src/main.rs:13` | `breakpoint set --file main.rs --line 13` |
| conditional breakpoint | `break src/main.rs:13 if amount < 0` | `breakpoint set -f main.rs -l 13 -c 'amount < 0'` |
| break on any panic | `break rust_panic` | `breakpoint set --name rust_panic` |
| run / continue | `run` / `continue` | `run` / `continue` |
| step over / into / out | `next` / `step` / `finish` | `next` / `step` / `finish` |
| call stack | `bt` | `bt` |
| local variables | `info locals` | `frame variable` |
| evaluate | `print expr` | `expression expr` (or `p expr`) |
| stop when a value changes | `watch account.balance` | `watchpoint set variable account.balance` |
| all threads' stacks | `thread apply all bt` | `thread backtrace all` |

LLDB is not installed on the test machine, so the LLDB column was not run. Practical notes:

- **Tests under a debugger**: `cargo test --no-run` prints the path of each test executable; run `rust-gdb --args <path> test_name --exact --nocapture`.
- **Editors**: VS Code with rust-analyzer and the CodeLLDB extension, or RustRover, put "Debug" buttons above `main` and every test.
- **Hangs and deadlocks**: attach to the running process (`rust-gdb -p <pid>`) and print all thread stacks.
- **Crashes after the fact**: enable core dumps (`ulimit -c unlimited`, or `coredumpctl` on systemd) and open the core with `rust-gdb target/debug/app core`.
- Specialized tools: Miri and sanitizers for undefined behavior ([guide 06](06-unsafe-ffi-macros.md)); `perf`, `samply`, `cargo flamegraph`, `heaptrack`, `dhat` for performance and memory ([guide 07](07-performance-and-low-level.md)); `tokio-console` for async tasks ([guide 05](05-concurrency-and-async.md)); `cargo expand` to see macro output ([guide 06](06-unsafe-ffi-macros.md)); `strace` for system calls; `git bisect run cargo test name` to find the commit that broke a test.

A debugging routine that works: reproduce the bug with the smallest input, ideally as a failing test; read the panic message and the backtrace and find the first frame in your code; inspect values there with `dbg!` or a breakpoint; write the violated assumption down as an assertion; fix; keep the test.

---

## 28. Cross-compilation

A **target triple** names a platform: architecture, vendor, operating system, ABI. `rustc` is a cross-compiler for every target it supports; what you need per target is the **standard library** for it (`rustup target add`) and a **linker** (plus a C library and C toolchain if dependencies compile C code).

| Target | Platform |
|---|---|
| `x86_64-unknown-linux-gnu` | 64-bit Linux with glibc (the host here) |
| `x86_64-unknown-linux-musl` | 64-bit Linux, **statically linked** with musl: one file that runs on any Linux |
| `aarch64-unknown-linux-gnu` | 64-bit ARM Linux (Raspberry Pi 4/5, Graviton, Ampere) |
| `x86_64-pc-windows-msvc` / `x86_64-pc-windows-gnu` | Windows with MSVC / MinGW |
| `aarch64-apple-darwin` | macOS on Apple silicon |
| `wasm32-unknown-unknown`, `wasm32-wasip2` | WebAssembly for browsers / WASI ([guide 07](07-performance-and-low-level.md)) |
| `thumbv7em-none-eabihf` | bare-metal ARM Cortex-M4F/M7F microcontrollers ([guide 07](07-performance-and-low-level.md)) |

`rustup target list` shows all of them (around 100 with prebuilt standard libraries); `rustc --print target-list` shows every target the compiler knows. For this section the two Linux targets were added:

```console
$ # skip-test: changes the installed toolchain (already done on the test machine)
$ rustup target add x86_64-unknown-linux-musl aarch64-unknown-linux-gnu
```

```toml
# file: hello-cross/Cargo.toml
[package]
name = "hello-cross"
version = "0.1.0"
edition = "2024"

[profile.release]
strip = true
```

```rust
// file: hello-cross/src/main.rs
fn main() {
    println!("hello from {} on {} ({}-bit, {} endian)",
             std::env::consts::ARCH, std::env::consts::OS,
             usize::BITS, if cfg!(target_endian = "little") { "little" } else { "big" });
    println!("target env: {}", if cfg!(target_env = "musl") { "musl" } else if cfg!(target_env = "gnu") { "gnu" } else { "other" });
}
```

### A static musl binary

The musl target links everything statically by default: Rust's standard library, the musl C library and the startup code all go into the executable. Rust ships the musl libraries with the target, and links with the host's `cc`, so nothing else needs installing:

```console
$ cd hello-cross
$ cargo build -q --release --target-dir target
$ cargo build -q --release --target-dir target --target x86_64-unknown-linux-musl
$ file target/release/hello-cross | sed 's/, BuildID[^,]*//'
target/release/hello-cross: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 4.3.0, stripped
$ file target/x86_64-unknown-linux-musl/release/hello-cross | sed 's/, BuildID[^,]*//'
target/x86_64-unknown-linux-musl/release/hello-cross: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), static-pie linked, stripped
$ ldd target/release/hello-cross | sed 's/ (0x[0-9a-f]*)//'
	linux-vdso.so.1
	libgcc_s.so.1 => /lib64/libgcc_s.so.1
	libc.so.6 => /lib64/libc.so.6
	/lib64/ld-linux-x86-64.so.2
$ ldd target/x86_64-unknown-linux-musl/release/hello-cross
	statically linked
$ ./target/x86_64-unknown-linux-musl/release/hello-cross
hello from x86_64 on linux (64-bit, little endian)
target env: musl
$ stat -c '%n %s' target/release/hello-cross target/x86_64-unknown-linux-musl/release/hello-cross
target/release/hello-cross 338232
target/x86_64-unknown-linux-musl/release/hello-cross 435016
```

Outputs for another target go to `target/<triple>/<profile>/`. The musl binary is a little bigger (the C library is inside it) but has no dynamic dependencies at all, so it runs on any x86-64 Linux, including `FROM scratch` container images ([guide 08](08-web-and-services.md)). Two caveats: musl's memory allocator is slower than glibc's for allocation-heavy multithreaded programs (switch the global allocator to `mimalloc` or `jemalloc` if that matters, [guide 06](06-unsafe-ffi-macros.md)), and crates that link C libraries (OpenSSL…) need those libraries built for musl too (prefer pure-Rust alternatives such as `rustls`).

### ARM64 with a cross linker, run under QEMU

For `aarch64-unknown-linux-gnu`, Cargo needs a linker that produces ARM64 executables against an ARM64 glibc. The test machine (openSUSE) has the GCC cross-compiler `aarch64-suse-linux-gcc` and an ARM64 sysroot (on Debian/Ubuntu: `apt install gcc-aarch64-linux-gnu`, linker `aarch64-linux-gnu-gcc`). The **runner** setting makes `cargo run` and `cargo test` start target binaries through QEMU user-mode emulation, as in the [ARM64 assembly guide](../arm64-assembly-guide.md):

```toml
# file: hello-cross/.cargo/config.toml
[target.aarch64-unknown-linux-gnu]
linker = "aarch64-suse-linux-gcc"
runner = "qemu-aarch64 -L /usr/aarch64-suse-linux/sys-root"
```

```console
$ cd hello-cross
$ cargo run -q --release --target-dir target --target aarch64-unknown-linux-gnu
hello from aarch64 on linux (64-bit, little endian)
target env: gnu
$ file target/aarch64-unknown-linux-gnu/release/hello-cross | sed 's/, BuildID[^,]*//'
target/aarch64-unknown-linux-gnu/release/hello-cross: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 4.3.0, stripped
```

The same works for tests (`cargo test --target aarch64-unknown-linux-gnu` runs every test under QEMU), which is a cheap way to catch endianness or pointer-width assumptions... on a little-endian 64-bit target, at least; `powerpc64-unknown-linux-gnu` or `s390x-unknown-linux-gnu` exercise big-endian code the same way.

### Tools that do the setup for you (not run here)

| Tool | How it works |
|---|---|
| `cross` | runs the build inside a Docker image with the right linker and C libraries for the target: `cross build --target aarch64-unknown-linux-gnu`. Configured in `Cross.toml`. |
| `cargo-zigbuild` (0.24.1) | uses Zig's `cc` as a universal linker; can also target an **old glibc** for compatibility: `cargo zigbuild --target x86_64-unknown-linux-gnu.2.17` |
| `cargo-xwin` | builds for Windows MSVC from Linux/macOS, downloading the MSVC CRT and SDK |
| CI runners | the most reliable route for macOS and Windows binaries: build natively on a runner of that OS |

Neither `cross` nor `cargo-zigbuild` was run for this guide (Zig is not installed; `cross` would pull large Docker images). Platform-specific code stays manageable with `cfg`: `#[cfg(unix)]`, `#[cfg(windows)]`, `#[cfg(target_os = "macos")]`, `#[cfg(target_arch = "aarch64")]`, `#[cfg(target_pointer_width = "64")]`, and `[target.'cfg(windows)'.dependencies]` in the manifest.

---

## 29. Continuous integration

A typical GitHub Actions workflow: formatting, Clippy and docs once; tests on Linux, macOS and Windows; the MSRV; and a dependency audit. It is shown here **without** a `# file:` header because it was not run (it needs GitHub's runners). Action versions were checked against their repositories in December 2026 (`actions/checkout` v7, `Swatinem/rust-cache` v2, `taiki-e/install-action` v2, `EmbarkStudios/cargo-deny-action` v2); pin them, and let Dependabot or Renovate update them.

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:

env:
  CARGO_TERM_COLOR: always
  CARGO_INCREMENTAL: 0              # Cargo 1.99+ already disables it when CI is set; explicit is clearer

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: rustup toolchain install stable --profile minimal --component rustfmt,clippy && rustup default stable
      - uses: Swatinem/rust-cache@v2          # caches ~/.cargo and target/ between runs
      - run: cargo fmt --all --check
      - run: cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
      - run: cargo doc --workspace --no-deps --all-features --locked
        env:
          RUSTDOCFLAGS: -D warnings

  test:
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v7
      - run: rustup toolchain install stable --profile minimal && rustup default stable
      - uses: Swatinem/rust-cache@v2
      - uses: taiki-e/install-action@v2       # prebuilt binaries: much faster than cargo install
        with:
          tool: cargo-nextest
      - run: cargo nextest run --workspace --all-features --locked --profile ci
      - run: cargo test --workspace --doc --all-features --locked

  msrv:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: rustup toolchain install 1.85 --profile minimal && rustup default 1.85   # = rust-version
      - uses: Swatinem/rust-cache@v2
      - run: cargo check --workspace --all-targets --locked

  features:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: rustup toolchain install stable --profile minimal && rustup default stable
      - uses: taiki-e/install-action@v2
        with:
          tool: cargo-hack
      - run: cargo hack check --workspace --each-feature --no-dev-deps

  coverage:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: rustup toolchain install stable --profile minimal --component llvm-tools && rustup default stable
      - uses: taiki-e/install-action@v2
        with:
          tool: cargo-llvm-cov
      - run: cargo llvm-cov --workspace --all-features --lcov --output-path lcov.info
      # upload lcov.info to your coverage service here

  deny:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: EmbarkStudios/cargo-deny-action@v2
```

Notes:

- GitHub's hosted runners come with rustup preinstalled, so plain `rustup` commands are enough; a `rust-toolchain.toml` in the repository is picked up automatically. `dtolnay/rust-toolchain` is a popular action that does the same in one step.
- `--locked` everywhere: CI builds exactly what `Cargo.lock` says, and fails if the lock file is out of date.
- Add a scheduled job (`on: schedule`) that runs `cargo update` then the tests, to learn early when a new dependency version breaks you, and a scheduled `cargo deny check advisories`, because new vulnerabilities are published for old code.
- For releases: build binaries per target on tag pushes (`cargo build --release --locked --target …`) and attach them to a GitHub release; tools such as `dist` (formerly cargo-dist), `release-plz` and `cargo-release` automate versioning, changelogs, tags and publishing. [Guide 08](08-web-and-services.md) covers container images.

---

## 30. Publishing to crates.io

Publishing makes a library available to everybody with `cargo add`. Before the first upload:

1. Fill in the metadata: `description` and `license` (or `license-file`) are required; `repository`, `readme`, `keywords` (at most 5), `categories`, `documentation`, `rust-version` make the crate findable and trustworthy.
2. Check what goes into the package: `cargo package --list`.
3. Check that it builds **from the packaged files alone**: `cargo publish --dry-run` packages it, unpacks it into `target/package/`, and compiles it there, which catches files missing from `include` or ignored by git.
4. `cargo login` with an API token from <https://crates.io/settings/tokens>, then `cargo publish`.

```toml
# file: orders-money/Cargo.toml
[package]
name = "orders-money"
version = "0.1.0"
edition = "2024"
rust-version = "1.85"
description = "Formats and parses money amounts in cents (example crate)"
license = "MIT OR Apache-2.0"
repository = "https://github.com/example/orders-money"
readme = "README.md"
keywords = ["money", "currency", "format"]
categories = ["value-formatting"]
exclude = ["/.github", "/benches/data"]
```

```markdown
<!-- file: orders-money/README.md -->
# orders-money

Formats cents as `1,234.56`.
```

```rust
// file: orders-money/src/lib.rs
//! Formats amounts of money given in cents.

/// Formats cents as `1,234.56`.
///
/// ```
/// assert_eq!(orders_money::format_cents(123456), "1,234.56");
/// ```
pub fn format_cents(cents: u64) -> String {
    let digits = (cents / 100).to_string();
    let mut out = String::new();
    for (i, c) in digits.chars().enumerate() {
        if i > 0 && (digits.len() - i) % 3 == 0 {
            out.push(',');
        }
        out.push(c);
    }
    format!("{out}.{:02}", cents % 100)
}
```

```console
$ cd orders-money
$ cargo package --list --allow-dirty 2>&1 | grep -v Blocking
Cargo.lock
Cargo.toml
Cargo.toml.orig
README.md
src/lib.rs
$ cargo publish --dry-run --allow-dirty 2>&1 | grep -v -e Blocking -e 'Updating crates.io' | sed -E 's/in [0-9.]+s/in <time>/'
   Packaging orders-money v0.1.0 (<any>)
    Packaged 5 files, 2.2KiB (1.2KiB compressed)
   Verifying orders-money v0.1.0 (<any>)
   Compiling orders-money v0.1.0 (<any>)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in <time>
   Uploading orders-money v0.1.0 (<any>)
warning: aborting upload due to dry run
```

`Cargo.toml.orig` is your original manifest; the packaged `Cargo.toml` is a normalized version (workspace inheritance resolved, paths removed). `.cargo_vcs_info.json` records the git commit when there is a repository (`--allow-dirty` was needed here because this directory is not a git checkout).

Facts to know before you press Enter:

- **Publishing is permanent.** A version can never be overwritten or deleted. `cargo yank --version 0.1.0` stops *new* lock files from selecting it; existing lock files keep working. (Crates.io can delete a crate only in narrow cases, e.g. within 72 hours of publishing and without dependents.)

  A real example happened while this series was being finalized: on 8 December 2026 `serde` 1.0.229 was yanked when 1.0.230 came out. Projects with a normal requirement (`serde = "1.0.229"`, which means `^1.0.229`) simply resolved to 1.0.230 on their next update. A project that pinned it exactly (`serde = "=1.0.229"`) and had no lock file failed with `failed to select a version for the requirement serde = "=1.0.229"` / `version 1.0.229 is yanked`. That is one more reason to use exact `=` pins only when you really must.
- Names are first come, first served; all code on crates.io is public.
- docs.rs builds and hosts documentation for every published version automatically ([section 26](#26-documentation-with-rustdoc)).
- In a workspace, `cargo publish --workspace` (Cargo 1.90+) publishes all members in dependency order. Path dependencies must also carry a `version`.
- Add co-owners with `cargo owner --add github:org:team` so that publishing does not depend on one person.
- From CI, use crates.io **trusted publishing** (an OIDC token from GitHub Actions, available since 2025) instead of storing a long-lived API token as a secret.

### Versioning: SemVer for Rust

| Change | Bump at `1.x.y` | Bump at `0.x.y` |
|---|---|---|
| bug fix, internal change, documentation | patch: `1.2.3` → `1.2.4` | patch: `0.2.3` → `0.2.4` |
| new public item, new optional feature, deprecation | minor: `1.2.3` → `1.3.0` | patch (or minor) |
| removed/renamed item, changed signature, new required trait method, new variant in a non-`#[non_exhaustive]` enum, new field in a struct with public fields, raised MSRV (by many projects' policy) | major: `1.2.3` → `2.0.0` | minor: `0.2.3` → `0.3.0` |

The Cargo book's "SemVer compatibility" chapter lists dozens of subtle cases (adding a blanket impl, changing a type's auto traits by adding a non-`Send` field…). `cargo-semver-checks` finds most of them automatically ([section 31](#31-supply-chain-checks-cargo-deny-cargo-audit-cargo-semver-checks)). `#[non_exhaustive]` on public enums and structs and sealed traits ([guide 10](10-idioms-design-troubleshooting.md)) leave room to grow without breaking changes.

---

## 31. Supply-chain checks: cargo-deny, cargo-audit, cargo-semver-checks

Every dependency is code you run. Three tools keep that under control:

| Tool | Checks | Typical use |
|---|---|---|
| **cargo-deny** (0.22.3) | **advisories** (RustSec vulnerability database, unmaintained and yanked crates), **licenses** (allow-list), **bans** (forbidden crates, duplicate versions), **sources** (only crates.io / allowed git hosts) | in CI on every pull request, plus a nightly advisory run |
| **cargo-audit** (0.23.0) | advisories only, from the same RustSec database; `cargo audit fix` can update vulnerable dependencies | a quick local check; scanning built binaries (`cargo auditable` embeds the dependency list into a binary) |
| **cargo-semver-checks** (0.52.0) | compares your crate's public API with the last published version and reports breaking changes that the version number does not reflect | in CI for libraries, before every release |

`cargo-deny` is configured by `deny.toml` (`cargo deny init` writes a commented template). A minimal one for the `semver-demo` package of [section 4](#4-dependencies-and-version-requirements):

```toml
# file: semver-demo/deny.toml
[graph]
all-features = true

[licenses]
allow = ["MIT", "Apache-2.0", "Unicode-3.0", "Unlicense"]
confidence-threshold = 0.9

[bans]
multiple-versions = "warn"        # the same crate in two versions
wildcards = "deny"                # dependencies with version = "*"
deny = [
    { crate = "openssl", reason = "use rustls" },
]

[sources]
unknown-registry = "deny"
unknown-git = "deny"

[advisories]
# the RustSec database is fetched into ~/.cargo/advisory-dbs
ignore = []
```

```console
$ cd semver-demo
$ cargo deny check licenses bans sources 2>&1 | grep -E '^(licenses|bans|sources|error)'
error[unlicensed]: semver-demo = 0.1.0 is unlicensed
bans ok, licenses FAILED, sources ok
$ sed -i 's/^edition = "2024"/edition = "2024"\nlicense = "MIT"/' Cargo.toml
$ cargo deny check licenses bans sources 2>&1 | grep -E '^(licenses|bans|sources|error)'
bans ok, licenses ok, sources ok
$ cargo deny check advisories 2>&1 | grep -E '^advisories'
advisories ok
```

The first run failed on our *own* package, which declared no license; with `license = "MIT"` added, everything passes. Now a failing check on dependencies: allow only MIT. Crates licensed `MIT OR Apache-2.0` still pass (MIT is one of the choices), but `unicode-ident` is `(MIT OR Apache-2.0) AND Unicode-3.0`, and the `AND` part is not allowed. cargo-deny shows the license expression, what was rejected, and the dependency path that pulled the crate in:

```console
$ cd semver-demo
$ sed -i 's/^allow = .*/allow = ["MIT"]/' deny.toml
$ cargo deny check licenses 2>&1 | sed 's|─ /.*/unicode-ident|─ ~/.cargo/registry/src/.../unicode-ident|'
error[rejected]: failed to satisfy license requirements
   ┌─ ~/.cargo/registry/src/.../unicode-ident-1.0.27/Cargo.toml:36:20
   │
36 │ license = "(MIT OR Apache-2.0) AND Unicode-3.0"
   │            ────────━━━━━━━━━━──────━━━━━━━━━━━
   │                    │               │
   │                    │               rejected: license is not explicitly allowed
   │                    rejected: license is not explicitly allowed
   │
   ├ Apache-2.0 - Apache License 2.0:
   ├   - OSI approved
   ├   - FSF Free/Libre
   ├ Unicode-3.0 - Unicode License v3:
   ├   - OSI approved
   ├ unicode-ident v1.0.27
     ├── proc-macro2 v1.0.107
     │   ├── quote v1.0.47
     │   │   ├── serde_derive v1.0.230
     │   │   │   └── serde v1.0.230
     │   │   │       └── semver-demo v0.1.0
     │   │   └── syn v3.0.10
     │   │       └── serde_derive v1.0.230 (*)
     │   ├── serde_derive v1.0.230 (*)
     │   └── syn v3.0.10 (*)
     └── syn v3.0.10 (*)

licenses FAILED
```

`cargo-audit` and `cargo-semver-checks` were not installed on the test machine (their checks overlap with cargo-deny for advisories, and semver-checks needs a published baseline). Their typical invocations:

```console
$ # skip-test: tools not installed here
$ cargo install --locked cargo-audit cargo-semver-checks
$ cargo audit                                  # advisories for Cargo.lock
$ cargo semver-checks                          # current code vs the latest version on crates.io
$ cargo semver-checks --baseline-rev v0.3.0    # vs a git tag
```

Other supply-chain practices: keep dependencies few and well known (`cargo tree` regularly), prefer crates with many users and active maintenance, review what a new dependency pulls in (`cargo tree -i`, `cargo deny`), treat build scripts and proc macros as code that runs on your machine, use `cargo vet` or `cargo crev` for shared audits in larger organizations, and commit `Cargo.lock`.

---

## 32. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| `cargo add foo` writes the latest major version | build breaks after adding a crate that your other dependencies use in an older major | check `cargo tree -d`; pin `cargo add foo@1` to match the ecosystem |
| Assuming `"1.2.3"` means exactly 1.2.3 | a newer 1.x is selected | it is `^1.2.3`; use `=1.2.3` only when necessary (it blocks compatible updates for everyone) |
| Treating `0.x` versions like `1.x` | `cargo update` never moves `0.2.x` to `0.3`; surprise when a 0.x minor release breaks your code after you changed the requirement | for `0.x`, the minor number is the breaking one: read the changelog before raising `0.2` to `0.3` |
| Not committing `Cargo.lock` | "works on my machine", CI picks newer versions | commit it; build with `--locked` in CI |
| `--locked` fails in CI | "cannot update the lock file … because --locked was passed" | run `cargo build`/`cargo update` locally and commit the new lock file |
| Non-additive features | `--all-features` fails; mysterious breakage in big graphs | make features additive; use runtime configuration for alternatives |
| Typo in a feature name in `#[cfg]` | the code silently compiled out | heed `unexpected_cfgs` warnings; `cargo tree -e features` |
| `[profile.*]` in a workspace member | warning "profiles for the non root package will be ignored" | move profiles to the workspace root |
| Debug and release behave differently on overflow | panic in tests, silent wrap in production | `checked_*`/`wrapping_*`/`saturating_*`, or `overflow-checks = true` in release |
| Build script without `rerun-if-changed` | it reruns on every change of any file, slowing builds | always declare what it depends on |
| `RUSTFLAGS` in the environment and `build.rustflags` in config | flags from the config silently ignored | only one source of rustflags applies; pick one |
| Tests share global state | flaky tests when run in parallel | per-test temp dirs and ports, `serial_test`, or nextest's process-per-test |
| `println!` debugging in tests shows nothing | output is captured | `cargo test -- --nocapture`, or look at the failure output |
| `#[should_panic]` without `expected` | the test passes for the wrong panic | `#[should_panic(expected = "...")]` |
| Integration tests cannot see a binary's functions | `use my_bin::…` does not compile | move logic into `lib.rs`; test the binary through `CARGO_BIN_EXE_<name>` |
| `tests/common.rs` shows up as a test crate with 0 tests | noise in test output | use `tests/common/mod.rs` |
| Doc example drifts from the code | docs show code that no longer compiles | doc tests run in `cargo test`; avoid `ignore` fences |
| proptest failures not saved for integration tests | "failed to find lib.rs or main.rs" | configure `FileFailurePersistence::Direct(...)` |
| Snapshot tests updated blindly | wrong output accepted as correct | review `.snap.new` diffs like code; CI never accepts |
| Benchmarks of code the optimizer removed | impossibly fast results (picoseconds) | pass inputs and outputs through `std::hint::black_box` |
| Debugging an optimized build | "value optimized out", jumping lines | debug the dev (or `debug`) profile |
| Cross-compiling without a linker for the target | "linker `cc` not found" or wrong-architecture link errors | configure `target.<triple>.linker`, or use `cross`/`cargo-zigbuild` |
| `cargo publish` from a dirty tree or with missing files | refused, or a broken package on crates.io | `cargo package --list`, `cargo publish --dry-run` |
| Declaring an MSRV you never test | users on that version get build errors | a CI job with exactly that toolchain |
| `cargo install` without `--locked` | tool fails to build because of a new dependency version | `cargo install --locked` |

---

## 33. Cheat sheet

```sh
# Projects and building
cargo new app / cargo new --lib lib      cargo check      cargo build [--release] [--profile NAME]
cargo run [-p PKG] [--bin NAME] [--example NAME] [--features F] [--no-default-features] [-- ARGS]
cargo clean                              cargo metadata --format-version 1 --no-deps

# Dependencies
cargo add serde@1 --features derive      cargo add --dev proptest      cargo remove foo
cargo update [-p foo [--precise 1.2.3]] [--dry-run --verbose]          cargo info foo
cargo tree [-d] [-i foo] [-e features]   cargo vendor      cargo fetch     cargo build --locked/--offline

# Quality
cargo fmt [--check]                      cargo clippy --all-targets --all-features -- -D warnings
cargo clippy --fix                       cargo doc --no-deps --open        RUSTDOCFLAGS="-D warnings" cargo doc

# Tests
cargo test [NAME] [-- --exact --nocapture --test-threads=1 --ignored --list]
cargo test --lib / --test NAME / --doc / --no-run
cargo nextest run [--retries 2] [--profile ci]     cargo llvm-cov [--html|--summary-only]
cargo bench [-- FILTER]                  cargo insta review / accept

# Toolchains and targets
rustup update   rustup toolchain install 1.85   cargo +nightly …   rustup target add TRIPLE
cargo build --target x86_64-unknown-linux-musl     rustup component add clippy rustfmt llvm-tools

# Publishing and supply chain
cargo package --list   cargo publish --dry-run   cargo publish   cargo yank --version X
cargo deny check   cargo audit   cargo semver-checks
```

```toml
# Cargo.toml essentials
[package]   name, version, edition = "2024", rust-version, description, license, repository
[dependencies]       foo = "1.2"   bar = { version = "1", features = ["x"], optional = true }
[dev-dependencies]   [build-dependencies]   [target.'cfg(unix)'.dependencies]
[features]           default = ["std"]   json = ["dep:serde_json"]   serde = ["dep:serde", "chrono?/serde"]
[profile.release]    lto = "thin"  codegen-units = 1  strip = true  debug = "line-tables-only"
[lints.rust]         unsafe_code = "forbid"
[lints.clippy]       pedantic = { level = "warn", priority = -1 }
[workspace]          members = ["crates/*"]  resolver = "3"
[workspace.dependencies] / [workspace.package] / [workspace.lints]   →   x.workspace = true
[patch.crates-io]    foo = { path = "../foo" }
```

| I want to… | Use |
|---|---|
| fast feedback while editing | `cargo check` (and rust-analyzer) |
| one version of every dependency across crates | a workspace with `[workspace.dependencies]` |
| optional functionality | additive features, `dep:` for optional dependencies |
| code generated at build time | `build.rs` writing to `OUT_DIR`, `include!` |
| project-wide aliases or env vars | `.cargo/config.toml` |
| air-gapped builds | `cargo vendor` + `--offline` |
| the same toolchain for everyone | `rust-toolchain.toml` |
| test many inputs automatically | proptest |
| check long outputs | insta snapshots |
| isolate a dependency in tests | a trait + a fake, or mockall |
| measure speed | Criterion (or Divan) |
| see untested code | cargo-llvm-cov |
| one static Linux binary | `--target x86_64-unknown-linux-musl` |
| catch vulnerable or badly licensed dependencies | cargo-deny |
| catch accidental breaking changes | cargo-semver-checks |

---

## 34. Official references

- The Cargo Book: <https://doc.rust-lang.org/cargo/> (manifest, dependencies, features, profiles, workspaces, build scripts, configuration, registries, SemVer compatibility, lints)
- rustup book: <https://rust-lang.github.io/rustup/>
- rustc book (targets, lints, `-C` options, check-cfg): <https://doc.rust-lang.org/rustc/>
- rustdoc book: <https://doc.rust-lang.org/rustdoc/>
- The Rust Book, chapter 11 (tests) and 14 (Cargo and crates.io): <https://doc.rust-lang.org/book/>
- Clippy lint list: <https://rust-lang.github.io/rust-clippy/stable/>
- rustfmt configuration: <https://rust-lang.github.io/rustfmt/>
- Rust Style Guide: <https://doc.rust-lang.org/style-guide/>
- Platform support (target tiers): <https://doc.rust-lang.org/rustc/platform-support.html>
- cargo-nextest: <https://nexte.st/>
- proptest book: <https://proptest-rs.github.io/proptest/>
- insta: <https://insta.rs/>
- mockall: <https://docs.rs/mockall/0.15.0/mockall/>
- Criterion.rs user guide: <https://bheisler.github.io/criterion.rs/book/>
- cargo-llvm-cov: <https://github.com/taiki-e/cargo-llvm-cov>
- cargo-deny book: <https://embarkstudios.github.io/cargo-deny/>
- RustSec advisory database: <https://rustsec.org/>
- cargo-semver-checks: <https://github.com/obi1kenobi/cargo-semver-checks>
- crates.io publishing policies and trusted publishing: <https://crates.io/policies>, <https://crates.io/docs/trusted-publishing>
- docs.rs builds: <https://docs.rs/about/builds>
